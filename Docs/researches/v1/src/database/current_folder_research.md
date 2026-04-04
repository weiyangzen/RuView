# v1/src/database 深度研究文档

> 研究范围：`v1/src/database/` 目录及其调用方、被调用方、配置、测试、脚本。
> 研究时间：2026-04-05
> 执行器：kimi (model=k2p5)

---

## 1. 场景与职责

### 1.1 模块定位
`v1/src/database/` 是 WiFi-DensePose API 的**数据持久化核心层**，负责：
- 管理 PostgreSQL（主库）与 SQLite（降级库）双数据库连接
- 管理 Redis 缓存/限流连接
- 定义全量 SQLAlchemy ORM 数据模型
- 提供数据库会话工厂与依赖注入接口
- 提供数据库健康检查、连接统计、故障降级能力
- 集成 Alembic 数据库迁移框架

### 1.2 业务场景
该模块服务于以下业务场景：
1. **CSI 数据采集与存储**：从 WiFi 路由器采集 Channel State Information (CSI) 数据并持久化
2. **姿态检测结果存储**：存储 DensePose 神经网络推理出的姿态关键点、边界框等结果
3. **设备管理**：管理 WiFi 路由器/传感器的注册、状态、配置
4. **会话跟踪**：跟踪数据采集会话的生命周期
5. **系统监控**：记录系统指标（CPU、内存、API 请求数等）
6. **审计日志**：记录系统操作事件用于合规追溯

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│  API Layer (FastAPI Routers)                                │
│  - src/api/routers/health.py                                │
│  - src/api/dependencies.py                                  │
├─────────────────────────────────────────────────────────────┤
│  Service Layer                                              │
│  - src/services/health_check.py                             │
│  - src/services/orchestrator.py                             │
├─────────────────────────────────────────────────────────────┤
│  Command/CLI Layer                                          │
│  - src/cli.py (db init, migrate, validate, failsafe)        │
│  - src/commands/start.py (startup validation)               │
│  - src/commands/status.py (db status query)                 │
│  - src/commands/stop.py (cleanup)                           │
├─────────────────────────────────────────────────────────────┤
│  Background Tasks                                           │
│  - src/tasks/monitoring.py (metrics → SystemMetric)         │
│  - src/tasks/cleanup.py (data retention cleanup)            │
│  - src/tasks/backup.py (database backup)                    │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐   │
│  │  DATABASE LAYER (v1/src/database/)                  │   │
│  │  - connection.py  (连接管理、会话工厂)               │   │
│  │  - models.py      (ORM 模型定义)                    │   │
│  │  - model_types.py (跨数据库类型兼容)                 │   │
│  │  - migrations/    (Alembic 迁移脚本)                │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  External Dependencies                                      │
│  - PostgreSQL (asyncpg/sync driver)                         │
│  - SQLite (aiosqlite)                                       │
│  - Redis (redis.asyncio)                                    │
│  - SQLAlchemy 2.x                                           │
│  - Alembic                                                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能点 | 目的 | 关键文件 |
|--------|------|----------|
| **双数据库连接管理** | 优先连接 PostgreSQL，失败时自动降级到 SQLite，保证服务可用性 | `connection.py` |
| **异步/同步双引擎** | 异步引擎 (`asyncpg`/`aiosqlite`) 服务 API 请求，同步引擎 (`psycopg2`/`sqlite3`) 服务 Alembic 迁移 | `connection.py` |
| **连接池管理** | 配置 pool_size/max_overflow/pool_recycle/pool_pre_ping，防止连接泄漏和超时 | `connection.py` |
| **Redis 连接管理** | 可选缓存层，支持失败降级（非必需时可继续运行） | `connection.py` |
| **会话工厂与依赖注入** | 提供 `get_async_session()` 上下文管理器，自动 commit/rollback/close | `connection.py` |
| **健康检查** | 检测数据库和 Redis 连通性，返回响应时间、连接池状态、Redis info | `connection.py` |
| **ORM 模型定义** | 6 张核心表：Device/Session/CSIData/PoseDetection/SystemMetric/AuditLog | `models.py` |
| **跨数据库类型兼容** | 自定义 `ArrayType`，PostgreSQL 用 `ARRAY`，SQLite 用 `JSON` | `model_types.py` |
| **数据库迁移** | Alembic 管理 schema 版本，初始迁移创建 6 张表 + 触发器 + 种子数据 | `migrations/` |
| **全局单例管理** | `get_database_manager()` 保证整个进程只有一个 DatabaseManager 实例 | `connection.py` |

### 2.2 各功能点详细说明

#### 2.2.1 数据库故障降级 (Database Failsafe)
- **触发条件**：PostgreSQL 连接失败且 `settings.enable_database_failsafe=True`
- **降级行为**：自动切换到 SQLite 文件数据库（路径由 `settings.sqlite_fallback_path` 指定）
- **恢复机制**：需重启服务或调用 `reset_connections()` 重新尝试 PostgreSQL
- **健康状态**：降级模式下 `health_check()` 返回 `overall: "degraded"`

#### 2.2.2 Redis 故障降级 (Redis Failsafe)
- **触发条件**：Redis 连接失败
- **行为分支**：
  - `redis_required=True` → 抛出异常，服务启动失败
  - `enable_redis_failsafe=True` → 记录警告，继续运行（Redis 功能不可用）
  - 两者皆为 False → 记录警告，继续运行

#### 2.2.3 会话生命周期管理
- `get_async_session()`：异步上下文管理器，自动 `commit`/`rollback`/`close`
- `get_sync_session()`：同步上下文管理器，用于 CLI/迁移脚本
- 异常时自动回滚，避免脏数据

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 数据库初始化流程 (`DatabaseManager.initialize()`)
```
initialize()
  ├─ _initialize_postgresql()
  │   ├─ 尝试 _initialize_postgresql_primary()
  │   │   ├─ 构建 db_url / async_db_url（从 settings.database_url 或分段配置）
  │   │   ├─ create_async_engine(async_db_url, pool_size=..., pool_pre_ping=True)
  │   │   ├─ create_engine(db_url, poolclass=QueuePool, ...)
  │   │   ├─ async_sessionmaker(async_engine, expire_on_commit=False)
  │   │   ├─ sessionmaker(sync_engine, expire_on_commit=False)
  │   │   ├─ _setup_connection_events()  # 注册 connect/checkout/checkin/invalidate 监听器
  │   │   └─ _test_postgresql_connection()  # SELECT 1 验证
  │   └─ 失败时若 enable_database_failsafe=True → _initialize_sqlite_fallback()
  │       ├─ 创建目录 → sqlite:///{path}
  │       ├─ create_async_engine(sqlite+aiosqlite://)
  │       ├─ create_engine(sqlite://, poolclass=NullPool)
  │       ├─ 创建 session factories
  │       ├─ _setup_connection_events()  # SQLite PRAGMA foreign_keys=ON
  │       └─ _test_sqlite_connection()
  └─ _initialize_redis()
      ├─ 构建 redis_url
      ├─ redis.from_url(redis_url, ...)
      └─ _test_redis_connection()  # PING
```

#### 3.1.2 会话获取流程 (`get_async_session()`)
```python
@asynccontextmanager
async def get_async_session(self) -> AsyncGenerator[AsyncSession, None]:
    if not self._initialized:
        await self.initialize()  # 懒加载
    session = self._async_session_factory()
    try:
        yield session
        await session.commit()
    except Exception:
        await session.rollback()
        raise
    finally:
        await session.close()
```

#### 3.1.3 健康检查流程 (`health_check()`)
```
health_check()
  ├─ Database Check
  │   ├─ get_async_session() → SELECT 1
  │   ├─ 计算 response_time_ms
  │   ├─ 判断 is_sqlite_fallback
  │   ├─ PostgreSQL 时附加 pool_size/checked_out/overflow
  │   └─ SQLite 时附加 failsafe_active/fallback_path
  ├─ Redis Check
  │   ├─ PING → response_time_ms
  │   └─ INFO → connected_clients/used_memory/uptime
  └─ Overall Status 判定
      ├─ healthy: 两者皆 healthy，且无降级
      ├─ degraded: 数据库 healthy 但 Redis 异常，或使用了 SQLite 降级
      └─ unhealthy: 数据库异常
```

### 3.2 数据结构

#### 3.2.1 DatabaseManager 状态
```python
class DatabaseManager:
    _async_engine: AsyncEngine          # 异步 SQLAlchemy 引擎
    _sync_engine: Engine                # 同步 SQLAlchemy 引擎
    _async_session_factory: async_sessionmaker  # 异步会话工厂
    _sync_session_factory: sessionmaker         # 同步会话工厂
    _redis_client: Optional[redis.Redis]        # Redis 客户端
    _initialized: bool                  # 是否已初始化
    _connection_pool_size: int
    _max_overflow: int
    _pool_timeout: int
    _pool_recycle: int
```

#### 3.2.2 ORM 模型概览

| 模型 | 表名 | 核心字段 | 关系 |
|------|------|----------|------|
| `Device` | `devices` | name, device_type, mac_address(UK), ip_address, status, location(x,y,z), config(JSON), capabilities(StringArray) | `sessions` (1:N), `csi_data` (1:N) |
| `Session` | `sessions` | name, started_at, ended_at, duration_seconds, status, config(JSON), device_id(FK), total_frames, processed_frames, error_count | `device` (N:1), `csi_data` (1:N), `pose_detections` (1:N) |
| `CSIData` | `csi_data` | sequence_number, timestamp_ns, device_id(FK), session_id(FK), amplitude(FloatArray), phase(FloatArray), frequency, bandwidth, rssi, snr, tx_antenna, rx_antenna, num_subcarriers, processing_status, quality_score | `device` (N:1), `session` (N:1) |
| `PoseDetection` | `pose_detections` | frame_number, timestamp_ns, session_id(FK), person_count, keypoints(JSON), bounding_boxes(JSON), detection_confidence, pose_confidence, overall_confidence, processing_time_ms, model_version | `session` (N:1) |
| `SystemMetric` | `system_metrics` | metric_name, metric_type, value, unit, labels(JSON), tags(StringArray), source, component | 无 |
| `AuditLog` | `audit_logs` | event_type, event_name, user_id, session_id, ip_address, resource_type, resource_id, before_state(JSON), after_state(JSON), changes(JSON), success | 无 |

#### 3.2.3 枚举类型
```python
DeviceStatus: ACTIVE | INACTIVE | MAINTENANCE | ERROR
SessionStatus: ACTIVE | COMPLETED | FAILED | CANCELLED
ProcessingStatus: PENDING | PROCESSING | COMPLETED | FAILED
```

#### 3.2.4 自定义类型兼容层 (`model_types.py`)
```python
class ArrayType(sqltypes.TypeDecorator):
    impl = Text
    cache_ok = True
    
    def load_dialect_impl(self, dialect):
        if dialect.name == 'postgresql':
            return PostgreSQL_ARRAY(self.item_type)
        else:
            return JSON  # SQLite fallback
    
    def process_bind_param(self, value, dialect):
        # PostgreSQL: 直接传值
        # SQLite: 确保是 list 类型
    
    def process_result_value(self, value, dialect):
        # PostgreSQL: 直接返回值
        # SQLite: JSON 已解析为 list
```

### 3.3 协议与命令

#### 3.3.1 连接事件监听协议
```python
@event.listens_for(self._sync_engine, "connect")
def set_sqlite_pragma(dbapi_connection, connection_record):
    if "sqlite" in str(self._sync_engine.url):
        cursor = dbapi_connection.cursor()
        cursor.execute("PRAGMA foreign_keys=ON")
        cursor.close()

@event.listens_for(self._sync_engine, "checkout")
def receive_checkout(...): logger.debug("Database connection checked out")

@event.listens_for(self._sync_engine, "checkin")
def receive_checkin(...): logger.debug("Database connection checked in")

@event.listens_for(self._sync_engine, "invalidate")
def receive_invalidate(...): logger.warning(f"Connection invalidated: {exception}")
```

#### 3.3.2 Alembic 迁移协议
- **离线模式**：`run_migrations_offline()` → 仅使用 URL，无需 DBAPI
- **在线模式**：`run_migrations_online()` → `asyncio.run(run_async_migrations())`
- **引擎创建**：`async_engine_from_config(configuration, prefix="sqlalchemy.", poolclass=NullPool)`
- **同步执行**：`connection.run_sync(do_run_migrations)`

#### 3.3.3 初始迁移 (`001_initial.py`) 执行的 DDL
1. 创建 6 张表（含 CheckConstraint、UniqueConstraint、ForeignKey）
2. 创建 21 个索引（每张表 2-5 个）
3. 创建 `update_updated_at_column()` 触发器函数
4. 为 6 张表创建 `BEFORE UPDATE` 触发器（自动更新 `updated_at`）
5. 插入种子数据：
   - 1 条 Demo Device 记录
   - 1 条 Demo Session 记录
   - 5 条初始 SystemMetric 记录
   - 1 条 AuditLog 记录（migration 事件）

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `connection.py` | ~640 | 连接管理、会话工厂、健康检查、统计信息 |
| `models.py` | ~498 | 6 个 ORM 模型定义、Mixin、枚举、Model Registry |
| `model_types.py` | ~60 | 跨数据库 ArrayType 兼容实现 |
| `migrations/001_initial.py` | ~413 | Alembic 初始迁移：建表、索引、触发器、种子数据 |
| `migrations/env.py` | ~109 | Alembic 环境配置：离线/在线迁移执行 |
| `migrations/script.py.mako` | ~26 | 新迁移脚本模板 |

### 4.2 调用方（谁在使用 database 模块）

#### 4.2.1 直接导入 `get_database_manager`

| 文件 | 使用场景 |
|------|----------|
| `v1/src/__init__.py:65` | 包级导出，暴露给外部使用 |
| `v1/src/cli.py:211,445,518` | CLI 命令：`db init`、`config validate`、`system failsafe` |
| `v1/src/commands/start.py:95,137` | 启动时验证数据库连接、初始化数据库 |
| `v1/src/commands/status.py:141,287` | 状态查询：数据库连接状态、健康检查 |
| `v1/src/commands/stop.py:189` | 停止时关闭数据库连接 |
| `v1/src/services/health_check.py:168` | 健康检查服务检测数据库状态 |
| `v1/src/tasks/monitoring.py:338,632` | 监控任务：写入 SystemMetric，获取连接统计 |
| `v1/src/tasks/cleanup.py:441` | 清理任务：删除过期数据 |
| `v1/src/tasks/backup.py:439` | 备份任务：导出数据库数据 |

#### 4.2.2 直接导入 ORM 模型

| 文件 | 导入的模型 |
|------|------------|
| `v1/src/__init__.py:66` | Device, Session, CSIData, PoseDetection, SystemMetric, AuditLog |
| `v1/src/tasks/monitoring.py:17` | SystemMetric, Device, Session, CSIData, PoseDetection |
| `v1/src/tasks/cleanup.py:16` | CSIData, PoseDetection, SystemMetric, AuditLog, Session, Device |
| `v1/src/tasks/backup.py:20` | Device, Session, CSIData, PoseDetection, SystemMetric, AuditLog |
| `v1/src/commands/status.py:157` | Device, Session, CSIData, PoseDetection, SystemMetric, AuditLog |
| `v1/tests/integration/test_full_system_integration.py:17` | get_database_manager |

### 4.3 被调用方（database 模块依赖谁）

| 依赖模块 | 用途 |
|----------|------|
| `src.config.settings.Settings` | 数据库连接参数、降级开关、Redis 配置 |
| `src.logger.get_logger` | 日志记录 |
| `sqlalchemy` | ORM、连接池、引擎、会话 |
| `sqlalchemy.ext.asyncio` | 异步引擎和会话 |
| `redis.asyncio` | Redis 异步客户端 |
| `alembic` | 数据库迁移（仅在 CLI 和 migrations 中使用） |

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

```
sqlalchemy>=2.0.0          # ORM 核心
asyncpg                    # PostgreSQL 异步驱动
aiosqlite                  # SQLite 异步驱动
redis>=5.0.0               # Redis 异步客户端
alembic>=1.13.0            # 数据库迁移
pydantic-settings          # 配置管理（通过 src.config.settings）
psutil                     # 系统监控（health_check 使用）
```

### 5.2 配置依赖 (`src.config.settings.Settings`)

数据库相关配置项（共 20+ 项）：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `database_url` | None | 完整数据库 URL |
| `db_host` | None | PostgreSQL 主机 |
| `db_port` | 5432 | PostgreSQL 端口 |
| `db_name` | None | PostgreSQL 数据库名 |
| `db_user` | None | PostgreSQL 用户名 |
| `db_password` | None | PostgreSQL 密码 |
| `db_pool_size` | 10 | 连接池大小 |
| `db_max_overflow` | 20 | 溢出连接数 |
| `db_pool_timeout` | 30 | 连接池超时（秒） |
| `db_pool_recycle` | 3600 | 连接回收时间（秒） |
| `db_echo` | False | SQL 日志开关 |
| `redis_enabled` | True | Redis 启用开关 |
| `redis_required` | False | Redis 是否必需 |
| `redis_host` | localhost | Redis 主机 |
| `redis_port` | 6379 | Redis 端口 |
| `redis_password` | None | Redis 密码 |
| `redis_max_connections` | 10 | Redis 最大连接数 |
| `enable_database_failsafe` | True | 数据库故障降级开关 |
| `enable_redis_failsafe` | True | Redis 故障降级开关 |
| `sqlite_fallback_path` | ./data/wifi_densepose_fallback.db | SQLite 降级路径 |

### 5.3 运行时交互图

```
                    ┌─────────────────┐
                    │   FastAPI App   │
                    │  (src/app.py)   │
                    └────────┬────────┘
                             │ lifespan startup/shutdown
                             ▼
              ┌──────────────────────────────┐
              │   ServiceOrchestrator          │
              │   (src/services/orchestrator)  │
              └────────┬───────────────────────┘
                       │ initialize/start/shutdown
                       ▼
        ┌─────────────────────────────┐
        │   DatabaseManager             │
        │   (src/database/connection)   │
        │   ┌─────────────────────┐     │
        │   │  _async_engine      │─────┼──► PostgreSQL (asyncpg)
        │   │  _sync_engine       │─────┼──► PostgreSQL (psycopg2)
        │   │  _async_session     │     │
        │   │  _sync_session      │     │
        │   │  _redis_client      │─────┼──► Redis
        │   └─────────────────────┘     │
        └─────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
   ┌─────────┐  ┌────────────┐  ┌──────────┐
   │models.py│  │monitoring  │  │ cleanup  │
   │6 tables │  │  tasks     │  │  tasks   │
   └─────────┘  └────────────┘  └──────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险

| 风险 | 影响 | 代码位置 | 缓解措施 |
|------|------|----------|----------|
| **全局单例竞争条件** | 多线程/多进程环境下 `_db_manager` 可能重复初始化 | `connection.py:544-552` | 当前无锁保护，建议添加 `asyncio.Lock` 或 `threading.Lock` |
| **SQLite 外键约束** | SQLite 默认不启用外键，降级时可能丢失级联删除 | `connection.py:256-261` | 已在 `connect` 事件中启用 `PRAGMA foreign_keys=ON`，但仅对 sync 引擎生效 |
| **Alembic 与 SQLite 降级冲突** | 降级到 SQLite 后 Alembic 迁移可能失败（PostgreSQL 特有语法） | `migrations/001_initial.py` | 迁移脚本大量使用 `postgresql.UUID`、`postgresql.ARRAY`，SQLite 不兼容 |
| **Redis 客户端未判空** | 部分调用方未检查 Redis 是否可用直接操作 | 调用方代码 | 需确保调用前检查 `is_redis_available()` |

#### 6.1.2 中优先级风险

| 风险 | 影响 | 说明 |
|------|------|------|
| **连接池配置硬编码比例** | sync 引擎 pool_size = max(2, async // 2)，可能不适合高并发 | `connection.py:123-124` |
| **测试连接不释放** | `_test_postgresql_connection()` 使用 `begin()` 但不显式关闭 | `connection.py:278-287` |
| **health_check 中 fetchone() 不 await** | 注释说明 "Don't await"，但 SQLAlchemy 2.x 中 `fetchone()` 在 async 上下文中行为需确认 | `connection.py:282,361` |
| **Model Registry 硬编码** | `MODEL_REGISTRY` 字典手动维护，新增模型易遗漏 | `models.py:481-488` |

### 6.2 边界条件

| 边界场景 | 行为 |
|----------|------|
| PostgreSQL 完全不可用 + failsafe 关闭 | 抛出 `DatabaseConnectionError`，服务启动失败 |
| PostgreSQL 不可用 + failsafe 开启 | 静默降级到 SQLite，日志记录 warning，health_check 返回 degraded |
| Redis 不可用 + required=True | 抛出 `DatabaseConnectionError`，服务启动失败 |
| Redis 不可用 + required=False | 继续运行，`_redis_client = None` |
| 重复调用 `initialize()` | 直接返回（`_initialized` 检查） |
| 未初始化调用 `get_async_session()` | 自动触发 `initialize()`（懒加载） |
| SQLite 文件目录不存在 | 自动创建目录（`os.makedirs(..., exist_ok=True)`） |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **添加连接池监控指标暴露**
   - 当前 `get_connection_stats()` 仅在内存中返回，建议集成 Prometheus 指标导出
   - 文件：`connection.py:450-482`

2. **SQLite 迁移兼容性**
   - 为 SQLite 创建独立的 Alembic 迁移分支，或检测数据库类型动态调整 DDL
   - 文件：`migrations/001_initial.py`

3. **读写分离支持**
   - 当前仅支持单主库，未来可考虑添加只读副本连接
   - 影响文件：`connection.py`（新增 `_async_read_engine`）

#### 6.3.2 代码层面

1. **单例初始化加锁**
   ```python
   _db_manager_lock = asyncio.Lock()
   
   async def get_database_manager(settings: Settings) -> DatabaseManager:
       global _db_manager
       if _db_manager is None:
           async with _db_manager_lock:
               if _db_manager is None:  # 双重检查
                   _db_manager = DatabaseManager(settings)
       return _db_manager
   ```

2. **添加数据库操作超时配置**
   - 当前无查询超时控制，长时间查询可能阻塞连接池
   - 建议：`create_async_engine(..., connect_args={"timeout": 30})`

3. **模型字段验证增强**
   - `Device.validate_mac_address()` 仅检查格式，未验证是否为真实 OUI
   - `CSIData.amplitude/phase` 为数组类型，未验证长度与 `num_subcarriers` 一致性

4. **审计日志自动记录**
   - 当前 AuditLog 模型定义完善，但无自动记录机制
   - 建议在关键操作（设备创建、会话开始/结束）处自动写入 AuditLog

#### 6.3.3 测试层面

1. **当前测试覆盖不足**
   - 无专门针对 database 模块的单元测试
   - 仅 `test_full_system_integration.py` 间接测试数据库连接
   - 建议添加：
     - 连接池行为测试
     - PostgreSQL ↔ SQLite 降级切换测试
     - 各模型 CRUD 测试
     - 并发会话测试

2. **添加数据库迁移测试**
   - 测试 `upgrade()` 和 `downgrade()` 的幂等性
   - 测试不同数据库（PostgreSQL/SQLite）上的迁移兼容性

---

## 7. 附录

### 7.1 文件引用速查

```
v1/src/database/
├── connection.py          # 核心：连接管理、会话、健康检查
├── models.py              # 核心：ORM 模型定义
├── model_types.py         # 核心：跨数据库类型兼容
└── migrations/
    ├── 001_initial.py     # 初始迁移脚本
    ├── env.py             # Alembic 环境配置
    └── script.py.mako     # 迁移模板

调用方：
v1/src/__init__.py
v1/src/cli.py
v1/src/commands/start.py
v1/src/commands/status.py
v1/src/commands/stop.py
v1/src/services/health_check.py
v1/src/tasks/monitoring.py
v1/src/tasks/cleanup.py
v1/src/tasks/backup.py
v1/tests/integration/test_full_system_integration.py
```

### 7.2 关键类/函数索引

| 名称 | 类型 | 文件 | 行号 | 说明 |
|------|------|------|------|------|
| `DatabaseConnectionError` | Exception | connection.py | 25 | 数据库连接异常 |
| `DatabaseManager` | Class | connection.py | 30 | 核心连接管理器 |
| `DatabaseManager.initialize` | Method | connection.py | 46 | 初始化数据库连接 |
| `DatabaseManager.get_async_session` | Method | connection.py | 302 | 获取异步会话（上下文管理器） |
| `DatabaseManager.get_sync_session` | Method | connection.py | 322 | 获取同步会话（上下文管理器） |
| `DatabaseManager.health_check` | Method | connection.py | 349 | 健康检查 |
| `DatabaseManager.get_connection_stats` | Method | connection.py | 450 | 连接统计 |
| `DatabaseManager.close_connections` | Method | connection.py | 484 | 关闭所有连接 |
| `DatabaseManager.is_using_sqlite_fallback` | Method | connection.py | 505 | 是否使用 SQLite 降级 |
| `get_database_manager` | Function | connection.py | 547 | 获取单例管理器 |
| `get_async_session` | Function | connection.py | 555 | 依赖注入函数 |
| `get_redis_client` | Function | connection.py | 562 | 依赖注入函数 |
| `DatabaseHealthCheck` | Class | connection.py | 568 | 健康检查工具类 |
| `Device` | Model | models.py | 60 | 设备模型 |
| `Session` | Model | models.py | 139 | 会话模型 |
| `CSIData` | Model | models.py | 206 | CSI 数据模型 |
| `PoseDetection` | Model | models.py | 290 | 姿态检测结果模型 |
| `SystemMetric` | Model | models.py | 362 | 系统指标模型 |
| `AuditLog` | Model | models.py | 414 | 审计日志模型 |
| `ArrayType` | Class | model_types.py | 12 | 跨数据库数组类型 |
| `StringArray` | Type | model_types.py | 59 | 字符串数组类型 |
| `FloatArray` | Type | model_types.py | 60 | 浮点数组类型 |
| `MODEL_REGISTRY` | Dict | models.py | 481 | 模型注册表 |
| `get_model_by_name` | Function | models.py | 491 | 按名获取模型 |
| `get_all_models` | Function | models.py | 496 | 获取所有模型 |
