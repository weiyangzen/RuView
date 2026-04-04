# v1/src/database 深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/src/database`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/database` 是 WiFi-DensePose API 项目的**核心数据持久化层**，负责管理 CSI (Channel State Information) 数据、姿态检测结果、设备信息、会话追踪以及系统监控数据的存储与访问。该模块采用 SQLAlchemy ORM 框架构建，支持 PostgreSQL 作为主数据库，并提供 SQLite 降级方案以确保高可用性。

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| **CSI 数据存储** | 存储从 WiFi 路由器采集的原始 CSI 数据，包括幅度、相位、频率、RSSI 等信号特征 |
| **姿态检测持久化** | 保存 DensePose 模型输出的姿态检测结果，包含关键点、边界框、置信度等 |
| **设备管理** | 管理 WiFi 路由器/传感器的注册信息、状态监控、固件版本等 |
| **会话追踪** | 记录数据采集会话的生命周期、配置参数、处理统计 |
| **系统监控** | 收集和存储系统资源指标（CPU、内存、磁盘、网络） |
| **审计日志** | 记录关键系统事件和用户操作，支持合规性要求 |

### 1.3 核心职责

1. **数据库连接管理**: 双引擎架构（PostgreSQL + SQLite 降级）
2. **ORM 模型定义**: 6 个核心实体模型，涵盖完整业务领域
3. **数据迁移支持**: Alembic 迁移框架集成
4. **连接池管理**: 异步/同步双模式连接池
5. **缓存集成**: Redis 支持（可选）
6. **健康监控**: 数据库连接健康检查和统计信息

---

## 2. 功能点目的

### 2.1 功能模块划分

```
v1/src/database/
├── connection.py       # 数据库连接管理（640 行）
├── models.py           # SQLAlchemy ORM 模型定义（498 行）
├── model_types.py      # 自定义数据库类型（60 行）
└── migrations/         # Alembic 迁移脚本
    ├── env.py          # 迁移环境配置（109 行）
    ├── 001_initial.py  # 初始迁移脚本（413 行）
    └── script.py.mako  # 迁移模板（26 行）
```

### 2.2 各功能点详细说明

#### 2.2.1 DatabaseManager - 连接管理器

**文件**: `connection.py` (行 30-541)

**核心功能**:
- **双数据库支持**: 优先 PostgreSQL，失败时自动降级到 SQLite
- **双引擎架构**: 异步引擎（asyncpg/aiosqlite）+ 同步引擎（psycopg2/sqlite3）
- **连接池配置**: 可配置的池大小、溢出限制、超时、回收时间
- **Redis 集成**: 可选的 Redis 缓存层，支持失败降级
- **健康检查**: 全面的连接健康检查和统计信息

**关键配置参数**:
```python
pool_size = 10              # 连接池大小
max_overflow = 20           # 最大溢出连接
pool_timeout = 30           # 连接获取超时（秒）
pool_recycle = 3600         # 连接回收时间（秒）
enable_database_failsafe = True  # 启用 SQLite 降级
```

#### 2.2.2 ORM 模型层

**文件**: `models.py` (行 60-498)

| 模型 | 表名 | 核心字段 | 用途 |
|------|------|----------|------|
| **Device** | devices | mac_address, ip_address, status, location | WiFi 设备管理 |
| **Session** | sessions | device_id, status, total_frames, config | 数据采集会话 |
| **CSIData** | csi_data | amplitude, phase, frequency, rssi, snr | CSI 原始数据 |
| **PoseDetection** | pose_detections | keypoints, bounding_boxes, confidence | 姿态检测结果 |
| **SystemMetric** | system_metrics | metric_name, value, labels | 系统监控指标 |
| **AuditLog** | audit_logs | event_type, user_id, before/after_state | 审计日志 |

**模型关系图**:
```
Device (1) ----< (*) Session (1) ----< (*) CSIData
                    |
                    +----< (*) PoseDetection
```

#### 2.2.3 自定义类型系统

**文件**: `model_types.py`

**ArrayType**: 跨数据库数组类型适配器
- PostgreSQL: 使用 `postgresql.ARRAY`
- SQLite: 降级为 JSON 存储
- 自动序列化/反序列化

**预定义类型**:
```python
StringArray = ArrayType(String)    # 字符串数组
FloatArray = ArrayType(Float)      # 浮点数数组
```

#### 2.2.4 数据库迁移

**文件**: `migrations/001_initial.py`

**迁移内容**:
- 6 张核心表的创建（含约束和索引）
- 17 个索引优化查询性能
- 11 个 CHECK 约束确保数据完整性
- `updated_at` 自动更新触发器
- 初始数据种子（演示设备、会话、指标）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 数据库初始化流程

```
DatabaseManager.initialize()
├── _initialize_postgresql()
│   ├── _initialize_postgresql_primary()
│   │   ├── 构建数据库 URL
│   │   ├── 创建异步引擎 (asyncpg)
│   │   ├── 创建同步引擎 (psycopg2)
│   │   ├── 创建会话工厂
│   │   ├── 设置连接事件监听
│   │   └── 测试连接
│   └── 失败时 → _initialize_sqlite_fallback()
│       ├── 创建 SQLite 目录
│       ├── 创建异步引擎 (aiosqlite)
│       └── 测试连接
├── _initialize_redis()
│   ├── 构建 Redis URL
│   ├── 创建 Redis 客户端
│   └── 测试连接（可选失败）
└── _initialized = True
```

**代码路径**: `connection.py:46-66`

#### 3.1.2 会话获取流程

```python
# 异步会话（推荐用于 API 处理）
async with db_manager.get_async_session() as session:
    # 自动提交/回滚
    # 自动关闭连接

# 同步会话（用于管理任务）
async with db_manager.get_sync_session() as session:
    # 同步操作支持
```

**代码路径**: `connection.py:302-340`

#### 3.1.3 健康检查流程

```
health_check()
├── 数据库检查
│   ├── 执行 SELECT 1
│   ├── 检测数据库类型（PostgreSQL/SQLite）
│   ├── 获取连接池统计
│   └── 构建健康状态
├── Redis 检查（如启用）
│   ├── ping 测试
│   ├── 获取 INFO 统计
│   └── 构建健康状态
└── 综合状态判断
    ├── healthy: 全部正常
    ├── degraded: 可用但降级（SQLite/Redis 失败）
    └── unhealthy: 数据库不可用
```

**代码路径**: `connection.py:349-448`

### 3.2 数据结构

#### 3.2.1 核心表结构

**devices 表**:
```sql
CREATE TABLE devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
    name VARCHAR(255) NOT NULL,
    device_type VARCHAR(50) NOT NULL,
    mac_address VARCHAR(17) UNIQUE NOT NULL,
    ip_address VARCHAR(45),
    status VARCHAR(20) DEFAULT 'inactive',
    firmware_version VARCHAR(50),
    hardware_version VARCHAR(50),
    location_name VARCHAR(255),
    room_id VARCHAR(100),
    coordinates_x FLOAT,
    coordinates_y FLOAT,
    coordinates_z FLOAT,
    config JSON,
    capabilities VARCHAR[],
    description TEXT,
    tags VARCHAR[]
);
```

**csi_data 表**:
```sql
CREATE TABLE csi_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sequence_number INTEGER NOT NULL,
    timestamp_ns BIGINT NOT NULL,
    device_id UUID NOT NULL REFERENCES devices(id),
    session_id UUID REFERENCES sessions(id),
    amplitude FLOAT[] NOT NULL,
    phase FLOAT[] NOT NULL,
    frequency FLOAT NOT NULL CHECK (frequency > 0),
    bandwidth FLOAT NOT NULL CHECK (bandwidth > 0),
    rssi FLOAT,
    snr FLOAT,
    noise_floor FLOAT,
    tx_antenna INTEGER,
    rx_antenna INTEGER,
    num_subcarriers INTEGER NOT NULL CHECK (num_subcarriers > 0),
    processing_status VARCHAR(20) DEFAULT 'pending',
    quality_score FLOAT,
    is_valid BOOLEAN DEFAULT true,
    UNIQUE(device_id, sequence_number, timestamp_ns)
);
```

#### 3.2.2 索引策略

| 表 | 索引名 | 字段 | 用途 |
|----|--------|------|------|
| devices | idx_device_mac_address | mac_address | 设备查找 |
| devices | idx_device_status | status | 状态过滤 |
| sessions | idx_session_device_id | device_id | 设备会话关联 |
| sessions | idx_session_status | status | 活跃会话查询 |
| csi_data | idx_csi_timestamp | timestamp_ns | 时间范围查询 |
| csi_data | idx_csi_processing_status | processing_status | 待处理数据查询 |
| pose_detections | idx_pose_session_id | session_id | 会话姿态查询 |

### 3.3 协议与接口

#### 3.3.1 数据库 URL 协议

```
# PostgreSQL 异步
postgresql+asyncpg://user:pass@host:port/dbname

# PostgreSQL 同步
postgresql://user:pass@host:port/dbname

# SQLite 异步
sqlite+aiosqlite:///path/to/db.sqlite

# SQLite 同步
sqlite:///path/to/db.sqlite
```

#### 3.3.2 公共 API 接口

```python
# 获取数据库管理器
get_database_manager(settings: Settings) -> DatabaseManager

# 获取异步会话（依赖注入）
get_async_session(settings: Settings) -> AsyncGenerator[AsyncSession, None]

# 获取 Redis 客户端
get_redis_client(settings: Settings) -> Optional[redis.Redis]

# 获取模型类
get_model_by_name(name: str) -> Type[Base]
get_all_models() -> List[Type[Base]]
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `connection.py` | 640 | 连接管理、会话工厂、健康检查 |
| `models.py` | 498 | ORM 模型定义、关系映射、序列化 |
| `model_types.py` | 60 | 跨数据库类型适配 |
| `migrations/001_initial.py` | 413 | 初始 schema 迁移 |
| `migrations/env.py` | 109 | Alembic 环境配置 |

### 4.2 关键代码位置

#### 4.2.1 连接初始化

```python
# 异步引擎创建
# connection.py:109-118
self._async_engine = create_async_engine(
    async_db_url,
    pool_size=self._connection_pool_size,
    max_overflow=self._max_overflow,
    pool_timeout=self._pool_timeout,
    pool_recycle=self._pool_recycle,
    pool_pre_ping=True,
    echo=self.settings.db_echo,
    future=True,
)
```

#### 4.2.2 模型定义示例

```python
# Device 模型验证器
# models.py:102-110
@validates('mac_address')
def validate_mac_address(self, key, address):
    if address and len(address) == 17:
        parts = address.split(':')
        if len(parts) == 6 and all(len(part) == 2 for part in parts):
            return address.lower()
    raise ValueError("Invalid MAC address format")
```

#### 4.2.3 降级机制

```python
# SQLite 降级初始化
# connection.py:151-194
async def _initialize_sqlite_fallback(self):
    sqlite_path = self.settings.sqlite_fallback_path
    os.makedirs(os.path.dirname(sqlite_path), exist_ok=True)
    
    db_url = f"sqlite:///{sqlite_path}"
    async_db_url = f"sqlite+aiosqlite:///{sqlite_path}"
    
    self._async_engine = create_async_engine(async_db_url, ...)
    self._sync_engine = create_engine(db_url, poolclass=NullPool, ...)
```

### 4.3 调用关系图

```
调用方（上游）
│
├── src/__init__.py          # 包级导出
├── src/cli.py               # CLI 命令
├── src/commands/start.py    # 启动命令
├── src/commands/status.py   # 状态检查
├── src/commands/stop.py     # 停止命令
├── src/services/health_check.py  # 健康检查服务
├── src/tasks/monitoring.py  # 监控任务
├── src/tasks/backup.py      # 备份任务
├── src/tasks/cleanup.py     # 清理任务
└── tests/integration/test_full_system_integration.py  # 集成测试

被调用方（下游）
│
├── src/config/settings.py   # 配置管理
│   └── Settings.get_database_url()
├── src/logger.py            # 日志记录
└── alembic (外部)           # 数据库迁移
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖包 | 版本要求 | 用途 |
|--------|----------|------|
| `sqlalchemy[asyncio]` | >=2.0 | ORM 核心和异步支持 |
| `asyncpg` | - | PostgreSQL 异步驱动 |
| `aiosqlite` | - | SQLite 异步驱动 |
| `redis` | - | Redis 缓存客户端 |
| `psycopg2-binary` | - | PostgreSQL 同步驱动 |
| `alembic` | - | 数据库迁移工具 |

### 5.2 配置依赖

**Settings 配置项**（来自 `src/config/settings.py`）:

```python
# 数据库连接
database_url: Optional[str]
db_host: Optional[str]
db_port: int = 5432
db_name: Optional[str]
db_user: Optional[str]
db_password: Optional[str]

# 连接池
db_pool_size: int = 10
db_max_overflow: int = 20
db_pool_timeout: int = 30
db_pool_recycle: int = 3600
db_echo: bool = False

# Redis
redis_enabled: bool = True
redis_host: str = "localhost"
redis_port: int = 6379
redis_password: Optional[str]
redis_db: int = 0
redis_required: bool = False

# 降级
enable_database_failsafe: bool = True
enable_redis_failsafe: bool = True
sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
```

### 5.3 环境变量

```bash
# 数据库连接
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname
DB_HOST=localhost
DB_PORT=5432
DB_NAME=wifi_densepose
DB_USER=postgres
DB_PASSWORD=secret

# Redis
REDIS_URL=redis://localhost:6379/0
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 降级开关
ENABLE_DATABASE_FAILSAFE=true
ENABLE_REDIS_FAILSAFE=true
SQLITE_FALLBACK_PATH=./data/wifi_densepose_fallback.db
```

### 5.4 外部服务交互

```
┌─────────────────┐
│  WiFi-DensePose │
│     API         │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐  ┌────────┐
│PostgreSQL│  │ Redis  │
│(主数据库)│  │(缓存)  │
└────┬───┘  └───┬────┘
     │          │
     ▼          ▼
┌────────┐  ┌────────┐
│ SQLite │  │ 降级失败 │
│(降级)  │  │(无缓存) │
└────────┘  └────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险

| 风险 | 影响 | 代码位置 | 缓解措施 |
|------|------|----------|----------|
| **SQL 注入（迁移脚本）** | 高 | `001_initial.py:251-258` | 已使用表名白名单验证，但 DDL 中仍使用 f-string |
| **连接泄漏** | 高 | `connection.py` | 依赖上下文管理器，异常时可能未正确关闭 |
| **SQLite 并发写入** | 中 | 降级场景 | SQLite 仅支持单写入者，高并发会失败 |

#### 6.1.2 代码质量问题

```python
# 问题 1: 迁移脚本中的 SQL 注入风险
# 001_initial.py:251-258
op.execute(
    sa.text(f"""
        CREATE TRIGGER update_{table}_updated_at  # f-string 使用
            BEFORE UPDATE ON {table}              # 表名直接拼接
            FOR EACH ROW
            EXECUTE FUNCTION update_updated_at_column();
    """)
)
# 缓解: 已使用白名单验证，但应使用参数化查询

# 问题 2: 重复代码
# connection.py:278-287 和 196-205 测试连接逻辑重复
# 建议: 提取为通用方法

# 问题 3: 硬编码值
# models.py:102-110 MAC 地址验证硬编码格式
# 建议: 使用正则表达式库
```

### 6.2 边界条件

#### 6.2.1 数据库降级边界

```python
# 触发条件
if postgresql_failed and self.settings.enable_database_failsafe:
    await self._initialize_sqlite_fallback()

# 边界行为:
# - PostgreSQL 连接超时（默认 30 秒）
# - 连接拒绝
# - 认证失败
# - 数据库不存在
```

#### 6.2.2 连接池边界

```python
# 最大连接数 = pool_size + max_overflow = 10 + 20 = 30
# 超过 30 个并发请求将等待 pool_timeout（30 秒）
# 超时后抛出 TimeoutError
```

#### 6.2.3 数据保留边界

| 数据类型 | 默认保留期 | 配置项 |
|----------|-----------|--------|
| CSI 数据 | 30 天 | `csi_data_retention_days` |
| 姿态检测 | 30 天 | `pose_detection_retention_days` |
| 系统指标 | 7 天 | `metrics_retention_days` |
| 审计日志 | 90 天 | `audit_log_retention_days` |

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **加强 SQL 注入防护**
   ```python
   # 建议: 使用 Alembic 的 operations API 而非原始 SQL
   from alembic import op
   # 使用 op.create_trigger() 如果可用
   ```

2. **添加连接池监控指标**
   ```python
   # 建议: 暴露连接池使用率的 Prometheus 指标
   pool_usage_percent = checked_out / (pool_size + overflow) * 100
   ```

3. **实现连接重试机制**
   ```python
   # 建议: 添加指数退避重试
   @retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
   async def _test_connection():
       ...
   ```

#### 6.3.2 中期改进

1. **读写分离支持**
   - 主库处理写入
   - 只读副本处理查询
   - 自动路由决策

2. **分片支持**
   - 按时间范围分片 CSI 数据
   - 自动归档历史数据

3. **缓存策略优化**
   ```python
   # 建议: 添加查询结果缓存装饰器
   @cached(ttl=300, key_prefix="device_count")
   async def get_device_count(session: AsyncSession) -> int:
       ...
   ```

#### 6.3.3 长期架构改进

1. **事件溯源模式**
   - CSI 数据作为不可变事件流
   - 支持时间旅行查询

2. **CQRS 架构**
   - 命令模型（写入）与查询模型分离
   - 物化视图优化读取

3. **多租户支持**
   - 行级安全（RLS）
   - 租户隔离的数据库连接池

### 6.4 测试覆盖建议

```python
# 建议添加的测试用例

# 1. 降级场景测试
async def test_postgresql_to_sqlite_fallback():
    # 模拟 PostgreSQL 失败，验证 SQLite 接管
    pass

# 2. 连接池耗尽测试
async def test_connection_pool_exhaustion():
    # 模拟 100+ 并发连接请求
    pass

# 3. 长时间运行稳定性测试
async def test_connection_pool_leak():
    # 运行 24 小时，监控连接数
    pass

# 4. 数据迁移回滚测试
def test_migration_downgrade():
    # 验证 downgrade() 正确删除所有对象
    pass
```

---

## 7. 附录

### 7.1 模型关系 ER 图

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│   devices   │       │   sessions  │       │  csi_data   │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ id (PK)     │◄──────┤ id (PK)     │◄──────┤ id (PK)     │
│ mac_address │       │ device_id   │       │ session_id  │
│ status      │       │ status      │       │ device_id   │
│ location    │       │ config      │       │ amplitude   │
└─────────────┘       │ total_frames│       │ phase       │
                      └─────────────┘       │ timestamp_ns│
                            │               └─────────────┘
                            │
                            ▼
                      ┌─────────────┐
                      │pose_detection│
                      ├─────────────┤
                      │ id (PK)     │
                      │ session_id  │
                      │ keypoints   │
                      │ confidence  │
                      └─────────────┘
```

### 7.2 配置速查表

| 配置项 | 环境变量 | 默认值 | 说明 |
|--------|----------|--------|------|
| 数据库 URL | `DATABASE_URL` | - | 完整连接字符串 |
| 数据库主机 | `DB_HOST` | - | PostgreSQL 主机 |
| 数据库端口 | `DB_PORT` | 5432 | PostgreSQL 端口 |
| 连接池大小 | `DB_POOL_SIZE` | 10 | 基础连接数 |
| 最大溢出 | `DB_MAX_OVERFLOW` | 20 | 额外连接数 |
| 降级启用 | `ENABLE_DATABASE_FAILSAFE` | true | SQLite 降级开关 |
| Redis 启用 | `REDIS_ENABLED` | true | Redis 缓存开关 |

### 7.3 故障排查指南

| 症状 | 可能原因 | 排查命令 |
|------|----------|----------|
| 连接超时 | 连接池耗尽 | 检查 `pool_size` 和并发量 |
| 降级到 SQLite | PostgreSQL 不可用 | 检查 PostgreSQL 日志 |
| 慢查询 | 缺少索引 | 使用 `EXPLAIN ANALYZE` |
| 内存泄漏 | 会话未关闭 | 检查 `get_async_session` 使用 |

---

**文档结束**
