# v1/src/database 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`v1/src/database` 是 WiFi-DensePose API 的数据库核心模块，负责整个系统的数据持久化、连接管理和数据库迁移。该模块采用 SQLAlchemy ORM 框架，支持 PostgreSQL 主数据库和 SQLite 降级方案，同时集成 Redis 作为缓存和速率限制后端。

### 1.2 核心职责
- **数据库连接管理**：双引擎架构（异步 + 同步），支持连接池管理
- **ORM 模型定义**：6 个核心数据实体，覆盖设备、会话、CSI 数据、姿态检测、系统指标和审计日志
- **数据库迁移**：基于 Alembic 的迁移框架，支持版本控制和自动升级
- **故障转移机制**：PostgreSQL 不可用时自动降级到 SQLite
- **健康监控**：提供数据库连接状态、连接池统计和健康检查接口

### 1.3 业务场景
| 场景 | 说明 |
|------|------|
| 实时 CSI 数据存储 | 高频写入 CSI (Channel State Information) 数据，支持纳秒级时间戳 |
| 姿态检测记录 | 存储 DensePose 模型输出的关键点、边界框和置信度 |
| 设备管理 | WiFi 路由器/传感器的注册、配置和状态跟踪 |
| 会话管理 | 数据采集会话的生命周期管理 |
| 系统监控 | 收集系统资源指标（CPU、内存、磁盘、网络） |
| 审计追踪 | 记录系统事件和用户操作 |

---

## 2. 功能点目的

### 2.1 连接管理 (`connection.py`)

#### DatabaseManager 类
| 功能 | 目的 |
|------|------|
| `initialize()` | 初始化 PostgreSQL 和 Redis 连接，支持故障转移 |
| `_initialize_postgresql_primary()` | 创建主数据库连接（asyncpg + psycopg2） |
| `_initialize_sqlite_fallback()` | SQLite 降级方案，用于开发和故障恢复 |
| `_initialize_redis()` | Redis 连接初始化，支持可选模式和故障转移 |
| `get_async_session()` | 提供异步数据库会话上下文管理器 |
| `get_sync_session()` | 提供同步数据库会话（用于迁移和管理任务） |
| `health_check()` | 综合健康检查，返回数据库和 Redis 状态 |
| `get_connection_stats()` | 获取连接池统计信息 |

#### 故障转移策略
```python
# 优先级：PostgreSQL > SQLite (当 enable_database_failsafe=True)
# Redis：可选组件，失败时可继续运行（当 redis_required=False）
```

### 2.2 数据模型 (`models.py`)

#### 核心实体

| 模型 | 表名 | 主要职责 |
|------|------|----------|
| `Device` | `devices` | WiFi 设备管理（路由器/传感器） |
| `Session` | `sessions` | 数据采集会话跟踪 |
| `CSIData` | `csi_data` | CSI 原始数据存储（幅度、相位、RSSI） |
| `PoseDetection` | `pose_detections` | 姿态检测结果（关键点、边界框） |
| `SystemMetric` | `system_metrics` | 系统监控指标 |
| `AuditLog` | `audit_logs` | 审计日志记录 |

#### 状态枚举
```python
DeviceStatus: active | inactive | maintenance | error
SessionStatus: active | completed | failed | cancelled
ProcessingStatus: pending | processing | completed | failed
```

### 2.3 类型兼容 (`model_types.py`)

#### ArrayType 类
- **目的**：解决 PostgreSQL ARRAY 与 SQLite 不兼容问题
- **实现**：PostgreSQL 使用原生 ARRAY，SQLite 使用 JSON 存储
- **支持类型**：StringArray、FloatArray

### 2.4 数据库迁移 (`migrations/`)

#### 迁移文件结构
| 文件 | 作用 |
|------|------|
| `env.py` | Alembic 环境配置，支持异步迁移 |
| `001_initial.py` | 初始迁移：创建 6 张表 + 索引 + 触发器 |
| `script.py.mako` | 迁移脚本模板 |

#### 001_initial.py 关键操作
1. 创建 6 张核心表（devices, sessions, csi_data, pose_detections, system_metrics, audit_logs）
2. 创建 20+ 个索引优化查询性能
3. 添加 CHECK 约束确保数据完整性
4. 创建 `update_updated_at_column()` 触发器函数
5. 为每张表添加自动更新时间戳触发器
6. 插入初始演示数据

---

## 3. 具体技术实现

### 3.1 关键流程

#### 数据库初始化流程
```
DatabaseManager.initialize()
├── _initialize_postgresql()
│   ├── _initialize_postgresql_primary()  # 尝试 PostgreSQL
│   │   ├── 构建连接 URL（支持多种配置方式）
│   │   ├── create_async_engine()         # 异步引擎
│   │   ├── create_engine()               # 同步引擎
│   │   ├── 创建 session factory
│   │   ├── _setup_connection_events()    # 连接事件监听
│   │   └── _test_postgresql_connection() # 连接测试
│   └── _initialize_sqlite_fallback()     # 降级到 SQLite
│       ├── 创建数据目录
│       ├── create_async_engine(sqlite+aiosqlite)
│       └── _test_sqlite_connection()
├── _initialize_redis()
│   ├── 构建 Redis URL
│   ├── redis.from_url()
│   └── _test_redis_connection()
└── _initialized = True
```

#### 会话获取流程
```python
# 异步会话
async with db_manager.get_async_session() as session:
    # 自动提交（无异常时）
    # 自动回滚（异常时）
    # 自动关闭
    
# 同步会话（用于 Alembic 迁移）
with db_manager.get_sync_session() as session:
    # 同步操作
```

#### 健康检查流程
```
health_check()
├── 数据库检查
│   ├── 执行 SELECT 1 测试连接
│   ├── 检测数据库类型（PostgreSQL/SQLite）
│   ├── 收集连接池统计
│   └── 返回响应时间和状态
├── Redis 检查（如启用）
│   ├── ping 测试
│   └── 收集连接信息
└── 综合状态判定
    ├── healthy: 全部正常
    ├── degraded: 使用降级模式
    └── unhealthy: 数据库不可用
```

### 3.2 数据结构

#### DatabaseManager 内部状态
```python
class DatabaseManager:
    _async_engine: AsyncEngine          # 异步 SQLAlchemy 引擎
    _sync_engine: Engine                # 同步 SQLAlchemy 引擎
    _async_session_factory: async_sessionmaker
    _sync_session_factory: sessionmaker
    _redis_client: Optional[redis.Redis]
    _initialized: bool
    _connection_pool_size: int
    _max_overflow: int
    _pool_timeout: int
    _pool_recycle: int
```

#### 连接池配置
```python
# PostgreSQL 异步连接池
create_async_engine(
    async_db_url,
    pool_size=settings.db_pool_size,           # 默认 10
    max_overflow=settings.db_max_overflow,     # 默认 20
    pool_timeout=settings.db_pool_timeout,     # 默认 30s
    pool_recycle=settings.db_pool_recycle,     # 默认 3600s
    pool_pre_ping=True,                        # 连接前健康检查
    echo=settings.db_echo,                     # SQL 日志
)

# 同步引擎（用于迁移）
create_engine(
    db_url,
    poolclass=QueuePool,
    pool_size=max(2, pool_size // 2),          # 同步连接数减半
    max_overflow=max_overflow // 2,
)
```

#### Device 模型结构
```python
class Device(Base, UUIDMixin, TimestampMixin):
    __tablename__ = "devices"
    
    # 主键和基础信息
    id: UUID (PK)
    name: String(255)
    device_type: String(50)      # router, sensor, etc.
    mac_address: String(17)      # 唯一约束
    ip_address: String(45)       # IPv4/IPv6
    
    # 状态与版本
    status: String(20)           # active/inactive/maintenance/error
    firmware_version: String(50)
    hardware_version: String(50)
    
    # 位置信息
    location_name: String(255)
    room_id: String(100)
    coordinates_x/y/z: Float
    
    # 配置与能力
    config: JSON
    capabilities: StringArray    # 如 ['wifi6', 'csi', 'beamforming']
    
    # 关系
    sessions: relationship("Session", cascade="all, delete-orphan")
    csi_data: relationship("CSIData", cascade="all, delete-orphan")
```

#### CSIData 模型结构（核心数据表）
```python
class CSIData(Base, UUIDMixin, TimestampMixin):
    __tablename__ = "csi_data"
    
    # 数据标识
    sequence_number: Integer     # 序列号
    timestamp_ns: BigInteger     # 纳秒时间戳
    
    # 外键关系
    device_id: UUID (FK -> devices.id)
    session_id: UUID (FK -> sessions.id, nullable)
    
    # CSI 核心数据
    amplitude: FloatArray        # 幅度数组
    phase: FloatArray            # 相位数组
    frequency: Float             # MHz
    bandwidth: Float             # MHz
    
    # 信号特征
    rssi: Float                  # dBm
    snr: Float                   # dB
    noise_floor: Float           # dBm
    
    # 天线信息
    tx_antenna: Integer
    rx_antenna: Integer
    num_subcarriers: Integer
    
    # 处理状态
    processing_status: String(20) # pending/processing/completed/failed
    processed_at: DateTime
    
    # 质量指标
    quality_score: Float
    is_valid: Boolean
    
    # 约束
    __table_args__ = (
        UniqueConstraint("device_id", "sequence_number", "timestamp_ns"),
        Index("idx_csi_device_id"),
        Index("idx_csi_timestamp"),
        CheckConstraint("frequency > 0"),
        CheckConstraint("bandwidth > 0"),
    )
```

### 3.3 协议与命令

#### 数据库 URL 构建协议
```python
# 方式 1：完整 URL
postgresql://user:pass@host:port/dbname
postgresql+asyncpg://user:pass@host:port/dbname  # 异步

# 方式 2：分段配置
db_host + db_port + db_name + db_user + db_password

# 方式 3：SQLite（开发/降级）
sqlite:///path/to/db.sqlite
sqlite+aiosqlite:///path/to/db.sqlite  # 异步
```

#### Redis URL 构建协议
```python
# 方式 1：完整 URL
redis://host:port/db
redis://:password@host:port/db

# 方式 2：分段配置
redis_host + redis_port + redis_db + redis_password
```

#### Alembic 迁移命令
```python
# 通过 CLI 调用
alembic upgrade head      # 升级到最新
alembic downgrade -1      # 回退 1 步
alembic revision --autogenerate -m "message"  # 创建迁移

# 程序化调用（connection.py 中使用）
from alembic.config import Config
from alembic import command
alembic_cfg = Config("alembic.ini")
command.upgrade(alembic_cfg, "head")
```

#### 连接事件监听
```python
# 设置 SQLite PRAGMA
@event.listens_for(engine, "connect")
def set_sqlite_pragma(dbapi_connection, connection_record):
    if "sqlite" in str(engine.url):
        cursor = dbapi_connection.cursor()
        cursor.execute("PRAGMA foreign_keys=ON")
        cursor.close()

# 连接池事件
@event.listens_for(engine, "checkout")  # 连接检出
@event.listens_for(engine, "checkin")   # 连接归还
@event.listens_for(engine, "invalidate") # 连接失效
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块文件结构
```
v1/src/database/
├── __init__.py              # 模块导出（无额外逻辑）
├── connection.py            # 640 行 - 连接管理核心
├── models.py                # 498 行 - ORM 模型定义
├── model_types.py           # 60 行 - 类型兼容层
└── migrations/
    ├── env.py               # 109 行 - Alembic 环境配置
    ├── 001_initial.py       # 413 行 - 初始迁移脚本
    └── script.py.mako       # 26 行 - 迁移模板
```

### 4.2 关键代码路径

#### 连接初始化路径
```
connection.py:46-66    # DatabaseManager.initialize()
connection.py:67-89    # _initialize_postgresql() - 主/备切换逻辑
connection.py:90-150   # _initialize_postgresql_primary()
connection.py:151-195  # _initialize_sqlite_fallback()
connection.py:207-251  # _initialize_redis()
```

#### 会话管理路径
```
connection.py:302-321  # get_async_session() - 异步会话上下文
connection.py:322-341  # get_sync_session() - 同步会话上下文
connection.py:343-348  # get_redis_client()
```

#### 健康检查路径
```
connection.py:349-449  # health_check() - 综合健康检查
connection.py:450-483  # get_connection_stats()
connection.py:568-640  # DatabaseHealthCheck 类
```

#### 模型定义路径
```
models.py:25-34        # Mixin 类（TimestampMixin, UUIDMixin）
models.py:60-137       # Device 模型
models.py:139-204      # Session 模型
models.py:206-288      # CSIData 模型
models.py:290-360      # PoseDetection 模型
models.py:362-412      # SystemMetric 模型
models.py:414-478      # AuditLog 模型
models.py:480-498      # MODEL_REGISTRY
```

#### 迁移路径
```
migrations/001_initial.py:20-262    # upgrade() - 创建表结构
migrations/001_initial.py:264-296   # downgrade() - 删除表
migrations/001_initial.py:298-413   # _insert_initial_data()
migrations/env.py:42-50             # get_database_url()
migrations/env.py:52-74             # run_migrations_offline()
migrations/env.py:76-109            # run_migrations_online()
```

### 4.3 调用方文件引用

| 调用方 | 引用内容 | 用途 |
|--------|----------|------|
| `v1/src/__init__.py:65-69` | `get_database_manager`, 模型类 | 包级导出 |
| `v1/src/cli.py:211,445,518` | `get_database_manager` | CLI 数据库命令 |
| `v1/src/commands/start.py:95,137` | `get_database_manager` | 启动时初始化 |
| `v1/src/services/health_check.py:168` | `get_database_manager` | 健康检查服务 |
| `v1/src/tasks/monitoring.py:16-17` | `get_database_manager`, 模型 | 监控任务 |
| `v1/src/tasks/backup.py:19-20` | `get_database_manager`, 模型 | 备份任务 |
| `v1/src/tasks/cleanup.py:15-18` | `get_database_manager`, 模型 | 清理任务 |
| `v1/tests/integration/test_full_system_integration.py:17-18` | `get_database_manager` | 集成测试 |

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 依赖包 | 版本要求 | 用途 |
|--------|----------|------|
| `sqlalchemy` | >=2.0 | ORM 核心 |
| `asyncpg` | - | PostgreSQL 异步驱动 |
| `aiosqlite` | - | SQLite 异步驱动 |
| `psycopg2-binary` | - | PostgreSQL 同步驱动 |
| `alembic` | - | 数据库迁移 |
| `redis` | - | Redis 客户端 |
| `pydantic-settings` | - | 配置管理 |

### 5.2 内部依赖

| 被依赖模块 | 用途 |
|------------|------|
| `src.config.settings` | 数据库配置参数 |
| `src.logger` | 日志记录 |

### 5.3 配置参数（Settings）

#### 数据库配置
```python
database_url: Optional[str]              # 完整连接 URL
db_host: Optional[str]                   # 主机
db_port: int = 5432                      # 端口
db_name: Optional[str]                   # 数据库名
db_user: Optional[str]                   # 用户名
db_password: Optional[str]               # 密码
db_pool_size: int = 10                   # 连接池大小
db_max_overflow: int = 20                # 溢出连接数
db_pool_timeout: int = 30                # 连接超时
db_pool_recycle: int = 3600              # 连接回收时间
db_echo: bool = False                    # SQL 日志
```

#### Redis 配置
```python
redis_enabled: bool = True                # 是否启用
redis_required: bool = False              # 是否必需
redis_host: str = "localhost"
redis_port: int = 6379
redis_db: int = 0
redis_password: Optional[str]
redis_max_connections: int = 10
redis_socket_timeout: int = 5
redis_connect_timeout: int = 5
```

#### 故障转移配置
```python
enable_database_failsafe: bool = True     # 启用 SQLite 降级
enable_redis_failsafe: bool = True        # Redis 失败时继续
sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
```

### 5.4 外部交互

#### 与 PostgreSQL 交互
- 协议：PostgreSQL wire protocol
- 驱动：asyncpg（异步）、psycopg2（同步）
- 连接池：SQLAlchemy QueuePool
- 特性：UUID、ARRAY、JSON、触发器

#### 与 SQLite 交互
- 协议：SQLite 文件 API
- 驱动：aiosqlite（异步）、sqlite3（同步）
- 特性：JSON 存储（替代 ARRAY）、外键约束

#### 与 Redis 交互
- 协议：Redis RESP
- 驱动：redis-py（异步）
- 用途：缓存、速率限制、会话存储

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：健康检查服务接口不匹配
**位置**：`v1/src/services/health_check.py:170-186`

**问题**：HealthCheckService 调用 DatabaseManager 的方法不存在：
```python
# health_check.py 调用
if not db_manager.is_connected():          # ❌ 方法不存在
    ...
pool_size = db_manager.get_pool_size()     # ❌ 方法不存在
active_connections = db_manager.get_active_connections()  # ❌ 方法不存在
```

**影响**：健康检查服务在检查数据库时会抛出 AttributeError

**修复建议**：
```python
# 在 connection.py 中添加缺失的方法
class DatabaseManager:
    def is_connected(self) -> bool:
        return self._initialized and self._async_engine is not None
    
    def get_pool_size(self) -> int:
        if self._async_engine and hasattr(self._async_engine, 'pool'):
            return self._async_engine.pool.size()
        return 0
    
    def get_active_connections(self) -> int:
        if self._async_engine and hasattr(self._async_engine, 'pool'):
            return self._async_engine.pool.checkedout()
        return 0
```

#### 风险 2：SQLite 降级时 Alembic 迁移失败
**位置**：`v1/src/cli.py:231-243`

**问题**：当使用 SQLite 降级模式时，Alembic 迁移脚本（001_initial.py）使用 PostgreSQL 特有的语法（`gen_random_uuid()`、`ARRAY` 类型），会导致迁移失败。

**影响**：SQLite 降级模式下无法运行迁移

**修复建议**：
1. 为 SQLite 创建单独的迁移脚本
2. 或在迁移脚本中添加数据库类型检测逻辑

#### 风险 3：连接池配置参数重复
**位置**：`v1/src/config/settings.py:42-49`

**问题**：存在两组相同的配置参数：
```python
database_pool_size / database_max_overflow  # 旧命名
db_pool_size / db_max_overflow              # 新命名
```

**影响**：配置混乱，可能导致意外行为

**修复建议**：统一使用 `db_*` 命名，废弃 `database_*` 命名

#### 风险 4：并发会话竞争
**位置**：`v1/src/database/connection.py:302-321`

**问题**：全局单例 `_db_manager` 在并发场景下可能存在竞态条件

**影响**：极端情况下可能创建多个 DatabaseManager 实例

**修复建议**：
```python
import asyncio
_lock = asyncio.Lock()

async def get_database_manager_async(settings: Settings) -> DatabaseManager:
    global _db_manager
    async with _lock:
        if _db_manager is None:
            _db_manager = DatabaseManager(settings)
        return _db_manager
```

### 6.2 边界条件

| 边界条件 | 行为 | 说明 |
|----------|------|------|
| PostgreSQL 连接失败 | 降级到 SQLite | 需 `enable_database_failsafe=True` |
| Redis 连接失败 | 继续运行 | 需 `redis_required=False` |
| 连接池耗尽 | 等待或溢出 | 受 `max_overflow` 控制 |
| 会话未提交 | 自动回滚 | 上下文管理器保证 |
| SQLite 并发写入 | 串行执行 | SQLite 文件锁机制 |
| 大数据量查询 | 内存风险 | 需使用分页查询 |

### 6.3 改进建议

#### 建议 1：添加连接重试机制
```python
# 在 _initialize_postgresql_primary 中添加指数退避重试
async def _initialize_postgresql_primary(self, max_retries=3):
    for attempt in range(max_retries):
        try:
            # 连接逻辑
            return
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            await asyncio.sleep(2 ** attempt)  # 指数退避
```

#### 建议 2：添加查询超时控制
```python
# 在引擎配置中添加执行选项
self._async_engine = create_async_engine(
    async_db_url,
    connect_args={"timeout": 30},  # 连接超时
    execution_options={"timeout": 60},  # 查询超时
)
```

#### 建议 3：优化 SQLite 降级检测
```python
# 添加显式的降级原因记录
async def _initialize_postgresql(self):
    try:
        await self._initialize_postgresql_primary()
        self._fallback_reason = None
    except Exception as e:
        self._fallback_reason = str(e)
        logger.warning(f"Falling back to SQLite: {e}")
        await self._initialize_sqlite_fallback()
```

#### 建议 4：添加数据库指标收集
```python
# 集成 prometheus-client 收集指标
from prometheus_client import Counter, Histogram, Gauge

db_query_count = Counter('db_queries_total', 'Total queries', ['table', 'operation'])
db_query_duration = Histogram('db_query_duration_seconds', 'Query duration')
db_pool_size_gauge = Gauge('db_pool_size', 'Current pool size')
```

#### 建议 5：迁移脚本数据库无关化
```python
# 在 001_initial.py 中使用 SQLAlchemy 通用类型
from sqlalchemy import String, Integer, JSON
from sqlalchemy.dialects.postgresql import UUID as PG_UUID

def upgrade():
    # 检测数据库类型
    dialect = op.get_context().dialect.name
    
    if dialect == 'postgresql':
        uuid_type = PG_UUID(as_uuid=True)
        array_type = postgresql.ARRAY(String())
    else:
        uuid_type = String(36)  # SQLite 使用字符串存储 UUID
        array_type = JSON       # SQLite 使用 JSON 存储数组
```

### 6.4 测试覆盖建议

| 测试场景 | 优先级 | 说明 |
|----------|--------|------|
| PostgreSQL 主连接 | P0 | 正常初始化流程 |
| SQLite 降级 | P0 | 故障转移场景 |
| 连接池耗尽 | P1 | 高并发场景 |
| 会话回滚 | P1 | 异常处理 |
| 健康检查 | P1 | 修复接口不匹配问题后 |
| 迁移回滚 | P2 | downgrade 测试 |
| Redis 故障 | P2 | 可选组件故障 |

---

## 7. 总结

`v1/src/database` 模块是 WiFi-DensePose API 的数据基础设施，设计实现了：

1. **双引擎架构**：异步（FastAPI）+ 同步（Alembic）支持
2. **故障转移**：PostgreSQL 到 SQLite 的自动降级
3. **完整 ORM**：6 个核心实体覆盖主要业务场景
4. **迁移框架**：基于 Alembic 的版本控制
5. **健康监控**：综合状态检查和统计信息

**主要问题**：
- HealthCheckService 调用不存在的方法（需修复）
- SQLite 降级时迁移脚本不兼容（需适配）
- 配置参数命名重复（需统一）

**架构亮点**：
- 类型兼容层（model_types.py）解决 PostgreSQL/SQLite 差异
- 上下文管理器确保会话正确关闭
- 全局单例 + 懒加载模式管理 DatabaseManager
