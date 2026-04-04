# v1/src/database 深度研究文档

## 研究范围

本研究覆盖 `/home/sansha/Github/RuView/v1/src/database` 目录及其直接依赖关系，包括：
- 数据库连接管理 (`connection.py`)
- 数据模型定义 (`models.py`, `model_types.py`)
- 数据库迁移 (`migrations/`)
- 调用方模块 (CLI命令、后台任务、健康检查服务)
- 配置依赖 (`settings.py`)

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/database` 是 WiFi-DensePose API 的数据持久化层，负责：
- **双数据库支持**: PostgreSQL (主) + SQLite (降级备选)
- **缓存层集成**: Redis 连接管理（可选但推荐）
- **ORM 模型**: 6 个核心实体的数据建模
- **连接池管理**: 异步/同步双引擎连接池
- **数据库迁移**: Alembic 迁移框架集成

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| CSI 数据存储 | 存储从 WiFi 路由器采集的 Channel State Information |
| 姿态检测结果 | 存储 DensePose 模型推理输出的人体姿态数据 |
| 设备管理 | 管理 WiFi 路由器/传感器的元数据 |
| 会话追踪 | 追踪数据采集会话的生命周期 |
| 系统监控 | 存储性能指标和审计日志 |
| 故障降级 | PostgreSQL 不可用时自动切换 SQLite |

---

## 2. 功能点目的

### 2.1 数据库连接管理 (`connection.py`)

**核心类**: `DatabaseManager`

| 功能点 | 目的 | 关键配置项 |
|--------|------|-----------|
| 双引擎初始化 | 同时支持 async (asyncpg/aiosqlite) 和 sync (psycopg2/sqlite3) | `db_pool_size`, `db_echo` |
| PostgreSQL 主连接 | 生产环境高性能数据库访问 | `database_url` 或 `db_host/db_name/db_user` |
| SQLite 降级 | PostgreSQL 故障时的自动回退 | `enable_database_failsafe`, `sqlite_fallback_path` |
| Redis 缓存 | 高速缓存和速率限制支持 | `redis_enabled`, `redis_url` |
| 连接池监控 | 实时追踪连接使用情况 | `pool.size()`, `pool.checkedout()` |
| 健康检查 | 综合数据库和 Redis 健康状态 | `health_check()` |

### 2.2 数据模型 (`models.py`)

**6 个核心实体**:

```
Device (设备)
├── Session (会话) [1:N]
├── CSIData (CSI数据) [1:N]
└── 属性: mac_address, status, location, config

Session (会话)
├── CSIData [1:N]
├── PoseDetection (姿态检测) [1:N]
└── 属性: started_at, ended_at, total_frames, status

CSIData (CSI原始数据)
├── 属性: sequence_number, timestamp_ns, amplitude[], phase[]
├── 信号特征: rssi, snr, noise_floor
└── 处理状态: processing_status

PoseDetection (姿态检测结果)
├── 属性: frame_number, person_count, keypoints[], bounding_boxes[]
├── 置信度: detection_confidence, pose_confidence
└── 质量指标: image_quality, pose_quality

SystemMetric (系统指标)
└── 属性: metric_name, metric_type, value, labels

AuditLog (审计日志)
└── 属性: event_type, user_id, resource_type, before/after_state
```

### 2.3 类型兼容性 (`model_types.py`)

**问题**: PostgreSQL 的 `ARRAY` 类型与 SQLite 不兼容

**解决方案**: `ArrayType` 类型装饰器
- PostgreSQL: 使用 `postgresql.ARRAY`
- SQLite: 使用 `JSON` 类型存储数组

### 2.4 数据库迁移 (`migrations/`)

| 文件 | 用途 |
|------|------|
| `env.py` | Alembic 环境配置，支持异步迁移 |
| `001_initial.py` | 初始 schema：6 张表 + 索引 + 触发器 + 初始数据 |
| `script.py.mako` | 迁移脚本模板 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 数据库初始化流程

```python
DatabaseManager.initialize()
├── _initialize_postgresql()
│   ├── _initialize_postgresql_primary()  # 尝试 PostgreSQL
│   │   ├── 构建连接 URL
│   │   ├── create_async_engine()         # asyncpg
│   │   ├── create_engine()               # psycopg2
│   │   ├── _setup_connection_events()    # 连接事件监听
│   │   └── _test_postgresql_connection()
│   └── _initialize_sqlite_fallback()     # 降级到 SQLite
│       ├── 构建 sqlite+aiosqlite URL
│       ├── create_async_engine()
│       └── _test_sqlite_connection()
└── _initialize_redis()
    ├── redis.from_url()
    └── _test_redis_connection()
```

#### 3.1.2 会话获取流程

```python
# 异步会话
async with db_manager.get_async_session() as session:
    yield session
    await session.commit()  # 自动提交
# 异常时自动 rollback

# 同步会话 (用于迁移/管理任务)
with db_manager.get_sync_session() as session:
    yield session
    session.commit()
```

#### 3.1.3 健康检查流程

```python
health_check()
├── 数据库检查 (PostgreSQL/SQLite)
│   ├── SELECT 1 测试
│   ├── 响应时间计算
│   ├── 连接池状态
│   └── 降级模式检测
├── Redis 检查
│   ├── ping 测试
│   └── info 统计
└── 整体状态判定
    ├── healthy: 全部正常
    ├── degraded: 可用但降级模式
    └── unhealthy: 数据库不可用
```

### 3.2 数据结构

#### 3.2.1 DatabaseManager 状态

```python
class DatabaseManager:
    _async_engine: AsyncEngine          # SQLAlchemy 异步引擎
    _sync_engine: Engine                # SQLAlchemy 同步引擎
    _async_session_factory: async_sessionmaker
    _sync_session_factory: sessionmaker
    _redis_client: Optional[redis.Redis]
    _initialized: bool
    _connection_pool_size: int
    _max_overflow: int
```

#### 3.2.2 模型 Mixin

```python
class TimestampMixin:
    created_at: DateTime(server_default=func.now())
    updated_at: DateTime(server_default=func.now(), onupdate=func.now())

class UUIDMixin:
    id: UUID(primary_key=True, default=uuid.uuid4)
```

### 3.3 协议与命令

#### 3.3.1 数据库 URL 格式

```
# PostgreSQL
postgresql+asyncpg://user:pass@host:port/dbname
postgresql://user:pass@host:port/dbname

# SQLite
sqlite+aiosqlite:///path/to/db.sqlite
sqlite:///path/to/db.sqlite
```

#### 3.3.2 连接池配置

```python
# 异步引擎配置
create_async_engine(
    url,
    pool_size=10,           # 基础连接数
    max_overflow=20,        # 超额连接数
    pool_timeout=30,        # 获取连接超时
    pool_recycle=3600,      # 连接回收时间
    pool_pre_ping=True,     # 连接前 ping 检测
)

# 同步引擎配置
create_engine(
    url,
    poolclass=QueuePool,
    pool_size=5,            # 同步引擎使用较小池
    max_overflow=10,
)
```

#### 3.3.3 Redis 配置

```python
redis.from_url(
    url,
    password=settings.redis_password,
    encoding="utf-8",
    decode_responses=True,
    max_connections=10,
    retry_on_timeout=True,
    socket_timeout=5,
    socket_connect_timeout=5,
)
```

---

## 4. 关键代码路径与文件引用

### 4.1 本模块文件

| 文件 | 行数 | 核心职责 |
|------|------|---------|
| `connection.py` | 640 | 数据库连接管理、连接池、健康检查 |
| `models.py` | 498 | SQLAlchemy ORM 模型定义 |
| `model_types.py` | 60 | 跨数据库类型兼容性处理 |
| `migrations/env.py` | 109 | Alembic 迁移环境配置 |
| `migrations/001_initial.py` | 413 | 初始数据库 schema |
| `migrations/script.py.mako` | 26 | 迁移脚本模板 |

### 4.2 调用方文件

| 文件 | 引用方式 | 用途 |
|------|---------|------|
| `src/__init__.py:65-69` | `from src.database.connection import get_database_manager` | 包级导出 |
| `src/cli.py:211,445,518` | 局部导入 | 数据库 CLI 命令 (init/migrate/rollback) |
| `src/commands/start.py:95,137` | 局部导入 | 启动时验证和初始化数据库 |
| `src/commands/status.py:141,157,287` | 局部导入 | 状态查询时获取数据库状态 |
| `src/commands/stop.py:189` | 局部导入 | 停止时关闭连接 |
| `src/tasks/cleanup.py:15-17` | 模块级导入 | 数据清理任务 |
| `src/tasks/monitoring.py:16-17` | 模块级导入 | 监控指标收集 |
| `src/tasks/backup.py:19-20` | 模块级导入 | 数据备份任务 |
| `src/services/health_check.py:168` | 局部导入 | 健康检查服务 |
| `tests/integration/test_full_system_integration.py:17` | 模块级导入 | 集成测试 |

### 4.3 被依赖配置

| 文件 | 配置项 | 说明 |
|------|--------|------|
| `src/config/settings.py:40-74` | 数据库相关配置 | database_url, db_pool_size, redis_enabled 等 |
| `src/logger.py:220` | `get_logger(__name__)` | 日志记录器 |

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 包名 | 版本要求 | 用途 |
|------|---------|------|
| `sqlalchemy` | >=2.0 | ORM 和连接池 |
| `asyncpg` | - | PostgreSQL 异步驱动 |
| `aiosqlite` | - | SQLite 异步驱动 |
| `psycopg2-binary` | - | PostgreSQL 同步驱动 |
| `redis` | - | Redis 客户端 |
| `alembic` | - | 数据库迁移 |
| `pydantic-settings` | - | 配置管理 |

### 5.2 内部依赖图

```
src/database/
├── connection.py
│   ├── src.config.settings.Settings
│   ├── src.logger.get_logger
│   └── sqlalchemy, redis.asyncio
├── models.py
│   ├── src.database.model_types.StringArray/FloatArray
│   └── sqlalchemy
├── model_types.py
│   └── sqlalchemy
└── migrations/env.py
    ├── src.database.models.Base
    └── src.config.settings.get_settings
```

### 5.3 调用依赖图

```
src/cli.py
└── src.database.connection.get_database_manager

src/commands/start.py
└── src.database.connection.get_database_manager

src/tasks/cleanup.py
├── src.database.connection.get_database_manager
└── src.database.models.*

src/tasks/monitoring.py
├── src.database.connection.get_database_manager
└── src.database.models.SystemMetric, Device, Session, ...

src/tasks/backup.py
├── src.database.connection.get_database_manager
└── src.database.models.*
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 代码级风险

| 风险点 | 位置 | 影响 | 建议 |
|--------|------|------|------|
| 全局单例模式 | `connection.py:544-552` | 测试隔离困难，状态污染 | 使用依赖注入替代全局状态 |
| SQLite 外键约束 | `connection.py:256-261` | SQLite 默认不强制外键 | PRAGMA 已启用，但需注意测试 |
| 迁移脚本 SQL 注入 | `001_initial.py:243-258` | 表名白名单验证但仍有风险 | 使用 SQLAlchemy DDL API 替代 raw SQL |
| 连接池配置硬编码 | `connection.py:124-125` | 同步引擎池大小固定为一半 | 添加独立配置项 |

#### 6.1.2 架构级风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| 自动降级隐藏故障 | PostgreSQL 故障时静默切换到 SQLite | 健康检查标记 degraded 状态 |
| Redis 可选依赖 | 缓存失效可能导致性能问题 | 监控 Redis 可用性 |
| 长时间事务 | CSI 数据批量插入可能持有连接过久 | 使用批量提交和连接超时 |

### 6.2 边界条件

#### 6.2.1 连接池边界

```python
# 最大连接数计算
max_connections = pool_size + max_overflow  # 10 + 20 = 30

# 边界场景
- 所有连接被占用时新请求等待 (pool_timeout=30s)
- 连接超过 pool_recycle 时间后强制回收
- 连接失效检测通过 pool_pre_ping 实现
```

#### 6.2.2 数据保留边界

| 数据类型 | 默认保留期 | 清理批次大小 |
|---------|-----------|-------------|
| CSI 数据 | 30 天 | 1000 条 |
| 姿态检测 | 30 天 | 1000 条 |
| 系统指标 | 7 天 | 1000 条 |
| 审计日志 | 90 天 | 1000 条 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **连接池监控增强**
   ```python
   # 建议添加连接等待时间指标
   pool_wait_time_histogram = Histogram(
       'db_pool_wait_seconds',
       'Time spent waiting for connection'
   )
   ```

2. **数据库迁移版本校验**
   ```python
   # 启动时校验 schema 版本
   async def check_migration_version():
       current = await get_current_revision()
       expected = get_expected_revision()
       if current != expected:
           raise MigrationError(f"Schema mismatch: {current} != {expected}")
   ```

3. **连接泄露检测**
   ```python
   # 添加上下文管理器追踪
   @asynccontextmanager
   async def get_async_session():
       session = self._async_session_factory()
       try:
           yield session
       finally:
           await session.close()
           # 记录会话生命周期
   ```

#### 6.3.2 中优先级

1. **读写分离支持**
   - 配置只读副本连接池
   - 查询自动路由到只读副本

2. **分库分表准备**
   - CSI 数据按时间分区
   - 设备数据按地域分片

3. **缓存策略优化**
   - 热点数据 Redis 缓存
   - 查询结果缓存失效策略

#### 6.3.3 低优先级

1. **异步迁移支持完善**
   - Alembic 异步执行优化
   - 迁移事务管理

2. **多租户支持**
   - Schema 隔离
   - 行级安全策略

---

## 7. 测试覆盖

### 7.1 集成测试

| 测试文件 | 覆盖场景 |
|---------|---------|
| `tests/integration/test_full_system_integration.py` | 数据库初始化、连接测试、服务集成 |

### 7.2 测试配置

```python
# 测试使用内存 SQLite
settings.database_url = "sqlite+aiosqlite:///test_integration.db"
settings.redis_enabled = False
```

---

## 8. 配置参考

### 8.1 环境变量

```bash
# 数据库连接
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/wifi_densepose
DB_POOL_SIZE=10
DB_MAX_OVERFLOW=20
DB_POOL_TIMEOUT=30
DB_POOL_RECYCLE=3600

# 或者分项配置
DB_HOST=localhost
DB_PORT=5432
DB_NAME=wifi_densepose
DB_USER=postgres
DB_PASSWORD=secret

# 降级配置
ENABLE_DATABASE_FAILSAFE=true
SQLITE_FALLBACK_PATH=./data/wifi_densepose_fallback.db

# Redis
REDIS_ENABLED=true
REDIS_URL=redis://localhost:6379/0
REDIS_REQUIRED=false
```

---

*文档生成时间: 2026-04-05*
*研究范围: v1/src/database 及其直接依赖*
*代码版本: 基于当前工作目录状态*
