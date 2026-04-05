# v1/src/database/connection.py 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`connection.py` 是 WiFi-DensePose API 的数据库连接管理层，负责：
- **双数据库支持**：PostgreSQL（主数据库）+ SQLite（降级备用）
- **缓存层管理**：Redis 连接与故障转移
- **连接池管理**：异步/同步双引擎连接池
- **健康监控**：数据库健康状态检查与统计

### 1.2 使用场景
| 场景 | 说明 |
|------|------|
| 生产环境 | PostgreSQL + Redis 高性能组合 |
| 开发环境 | SQLite 简化部署 |
| 故障转移 | PostgreSQL 不可用时自动降级到 SQLite |
| 维护操作 | 同步引擎用于 Alembic 迁移等管理任务 |

### 1.3 架构位置
```
API Layer (FastAPI)
    ↓
Service Layer (Orchestrator)
    ↓
Database Manager (connection.py) ← 本文件
    ↓
PostgreSQL / SQLite / Redis
```

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键类/方法 |
|---------|------|------------|
| 连接初始化 | 建立数据库和缓存连接 | `DatabaseManager.initialize()` |
| 双引擎管理 | 同时支持异步(asyncpg)和同步(psycopg2)引擎 | `_async_engine`, `_sync_engine` |
| 故障转移 | PostgreSQL 失败时自动切换到 SQLite | `_initialize_postgresql()`, `_initialize_sqlite_fallback()` |
| 会话管理 | 提供异步/同步会话上下文管理器 | `get_async_session()`, `get_sync_session()` |
| 健康检查 | 监控数据库和 Redis 健康状态 | `health_check()`, `DatabaseHealthCheck` |
| 连接统计 | 获取连接池使用统计 | `get_connection_stats()` |

### 2.2 配置驱动的连接参数

```python
# 连接池配置（来自 Settings）
db_pool_size: int = 10          # 基础连接池大小
db_max_overflow: int = 20       # 溢出连接数
db_pool_timeout: int = 30       # 获取连接超时（秒）
db_pool_recycle: int = 3600     # 连接回收时间（秒）

# Redis 配置
redis_enabled: bool = True
redis_required: bool = False    # Redis 是否为必需
redis_max_connections: int = 10
```

---

## 3. 具体技术实现

### 3.1 数据库引擎初始化流程

```
initialize()
├── _initialize_postgresql()
│   ├── _initialize_postgresql_primary()  # 尝试 PostgreSQL
│   │   ├── 构建 database_url / async_db_url
│   │   ├── create_async_engine()         # asyncpg
│   │   ├── create_engine()               # psycopg2
│   │   ├── 创建 session factories
│   │   ├── _setup_connection_events()    # 事件监听
│   │   └── _test_postgresql_connection()
│   └── _initialize_sqlite_fallback()     # 失败时降级
│       ├── 构建 sqlite:// URL
│       ├── create_async_engine()         # aiosqlite
│       └── _test_sqlite_connection()
└── _initialize_redis()
    ├── 构建 redis_url
    ├── redis.from_url()
    └── _test_redis_connection()
```

### 3.2 关键代码路径

#### 3.2.1 PostgreSQL 引擎创建（行 109-131）
```python
# 异步引擎（用于 API 请求）
self._async_engine = create_async_engine(
    async_db_url,                    # postgresql+asyncpg://
    pool_size=self._connection_pool_size,
    max_overflow=self._max_overflow,
    pool_timeout=self._pool_timeout,
    pool_recycle=self._pool_recycle,
    pool_pre_ping=True,              # 连接前 ping 检测
    echo=self.settings.db_echo,      # SQL 日志
    future=True,
)

# 同步引擎（用于迁移/管理）
self._sync_engine = create_engine(
    db_url,                          # postgresql://
    poolclass=QueuePool,
    pool_size=max(2, self._connection_pool_size // 2),
    ...
)
```

#### 3.2.2 SQLite 降级机制（行 151-195）
```python
async def _initialize_sqlite_fallback(self):
    # SQLite 使用 NullPool（不需要连接池）
    self._sync_engine = create_engine(
        db_url,
        poolclass=NullPool,          # SQLite 专用
        ...
    )
```

#### 3.2.3 异步会话上下文管理器（行 302-320）
```python
@asynccontextmanager
async def get_async_session(self) -> AsyncGenerator[AsyncSession, None]:
    session = self._async_session_factory()
    try:
        yield session
        await session.commit()       # 自动提交
    except Exception as e:
        await session.rollback()     # 异常回滚
        raise
    finally:
        await session.close()        # 确保关闭
```

#### 3.2.4 连接事件监听（行 252-276）
```python
def _setup_connection_events(self):
    @event.listens_for(self._sync_engine, "connect")
    def set_sqlite_pragma(dbapi_connection, connection_record):
        if "sqlite" in str(self._sync_engine.url):
            cursor = dbapi_connection.cursor()
            cursor.execute("PRAGMA foreign_keys=ON")  # 启用外键
            cursor.close()
```

### 3.3 数据结构

#### 3.3.1 DatabaseManager 状态
```python
class DatabaseManager:
    _async_engine: Optional[AsyncEngine] = None
    _sync_engine: Optional[Engine] = None
    _async_session_factory: Optional[async_sessionmaker] = None
    _sync_session_factory: Optional[sessionmaker] = None
    _redis_client: Optional[redis.Redis] = None
    _initialized: bool = False
```

#### 3.3.2 健康检查返回结构
```python
health_status = {
    "database": {
        "status": "healthy|unhealthy",
        "details": {
            "type": "postgresql|sqlite_fallback",
            "response_time_ms": float,
            "pool_size": int,           # PostgreSQL only
            "checked_out": int,         # PostgreSQL only
            "failsafe_active": bool,    # SQLite only
        }
    },
    "redis": {
        "status": "healthy|unhealthy|disabled",
        "details": {...}
    },
    "overall": "healthy|degraded|unhealthy"
}
```

### 3.4 故障转移策略

| 条件 | 行为 | 配置项 |
|------|------|--------|
| PostgreSQL 连接失败 | 抛出异常 | `enable_database_failsafe=False` |
| PostgreSQL 连接失败 | 降级到 SQLite | `enable_database_failsafe=True` |
| Redis 连接失败 | 抛出异常 | `redis_required=True` |
| Redis 连接失败 | 继续无 Redis 模式 | `redis_required=False` |

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

```
connection.py
├── src.config.settings.Settings      # 配置读取
│   └── database_url, db_host, db_port, db_name, db_user, db_password
│   └── redis_url, redis_host, redis_port, redis_password
│   └── enable_database_failsafe, sqlite_fallback_path
│   └── db_pool_size, db_max_overflow, db_pool_timeout, db_pool_recycle
├── src.logger.get_logger             # 日志记录
└── src.database.models.Base          # ORM 基类（迁移时使用）
```

### 4.2 被调用方（调用 connection.py 的模块）

| 调用方 | 用途 | 代码示例 |
|--------|------|----------|
| `src/__init__.py` | 导出 get_database_manager | `from src.database.connection import get_database_manager` |
| `src/tasks/cleanup.py` | 清理任务数据库操作 | `db_manager = get_database_manager(settings)` |
| `src/tasks/monitoring.py` | 监控指标存储 | `async with self.db_manager.get_async_session()` |
| `src/tasks/backup.py` | 数据备份 | `async with self.db_manager.get_async_session()` |
| `src/services/health_check.py` | 健康检查服务 | `db_manager = get_database_manager()` |
| `src/database/migrations/env.py` | Alembic 迁移 | `from src.database.models import Base` |
| `tests/integration/test_full_system_integration.py` | 集成测试 | `manager = get_database_manager(settings)` |

### 4.3 全局实例管理
```python
# 行 544-552：单例模式管理
_db_manager: Optional[DatabaseManager] = None

def get_database_manager(settings: Settings) -> DatabaseManager:
    global _db_manager
    if _db_manager is None:
        _db_manager = DatabaseManager(settings)
    return _db_manager
```

---

## 5. 依赖与外部交互

### 5.1 第三方库依赖

| 库 | 版本要求 | 用途 |
|----|---------|------|
| SQLAlchemy | >=2.0 | ORM 和连接池 |
| asyncpg | >=0.28 | PostgreSQL 异步驱动 |
| psycopg2-binary | >=2.9 | PostgreSQL 同步驱动 |
| aiosqlite | >=0.19 | SQLite 异步驱动 |
| redis-py | >=5.0 | Redis 客户端 |

### 5.2 数据库方言支持

```python
# PostgreSQL 异步
"postgresql+asyncpg://user:pass@host:port/db"

# PostgreSQL 同步
"postgresql://user:pass@host:port/db"

# SQLite 异步
"sqlite+aiosqlite:///path/to/db"

# SQLite 同步
"sqlite:///path/to/db"
```

### 5.3 环境变量配置

```bash
# 数据库连接（优先级最高）
DATABASE_URL=postgresql://user:pass@localhost:5432/wifi_densepose

# 或分项配置
DB_HOST=localhost
DB_PORT=5432
DB_NAME=wifi_densepose
DB_USER=postgres
DB_PASSWORD=secret

# Redis 连接
REDIS_URL=redis://localhost:6379/0
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=secret

# 故障转移
ENABLE_DATABASE_FAILSAFE=true
SQLITE_FALLBACK_PATH=./data/wifi_densepose_fallback.db
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **SQLite 外键约束** | 中 | SQLite 默认不启用外键，已通过事件监听修复 |
| **连接池耗尽** | 高 | 高并发时可能耗尽连接池，需监控 `checked_out` |
| **Redis 单点故障** | 中 | Redis 故障时缓存失效，但不影响核心功能 |
| **全局单例竞争** | 低 | `_db_manager` 全局变量在多进程环境下可能重复创建 |

### 6.2 边界条件

```python
# 1. 连接池边界
pool_size=10, max_overflow=20  # 最大 30 连接

# 2. 超时边界
pool_timeout=30  # 获取连接最多等待 30 秒

# 3. 连接回收
pool_recycle=3600  # 连接 1 小时后强制回收

# 4. 降级边界
# - PostgreSQL 完全不可用时才降级
# - 降级后不会自动恢复，需重启服务
```

### 6.3 代码缺陷与改进建议

#### 缺陷 1：health_check 服务方法调用错误（行 172-186）
```python
# 当前代码（health_check.py）引用不存在的方法：
db_manager.is_connected()      # ❌ 不存在
db_manager.get_pool_size()     # ❌ 不存在
db_manager.get_active_connections()  # ❌ 不存在

# 应使用：
async with db_manager.get_async_session() as session:
    await session.execute(text("SELECT 1"))  # ✅ 正确方式
```

#### 缺陷 2：同步会话类型注解错误（行 322-323）
```python
# 当前：
async def get_sync_session(self) -> Session:
    
# 应为：
@contextmanager
def get_sync_session(self) -> Generator[Session, None, None]:
    # 同步会话不应使用 async def
```

#### 改进建议 1：添加连接池监控告警
```python
async def check_pool_health(self) -> Dict[str, Any]:
    """检查连接池健康状态，超过阈值时告警"""
    stats = await self.get_connection_stats()
    pg_stats = stats.get("postgresql", {})
    
    total = pg_stats.get("total_connections", 0)
    available = pg_stats.get("available_connections", 0)
    
    if available / total < 0.2:  # 可用连接 < 20%
        logger.warning("Database connection pool nearly exhausted!")
```

#### 改进建议 2：自动故障恢复
```python
async def attempt_postgresql_recovery(self) -> bool:
    """尝试从 SQLite 降级模式恢复到 PostgreSQL"""
    if not self.is_using_sqlite_fallback():
        return True
    
    try:
        await self._initialize_postgresql_primary()
        logger.info("Successfully recovered to PostgreSQL")
        return True
    except Exception as e:
        logger.warning(f"PostgreSQL recovery failed: {e}")
        return False
```

#### 改进建议 3：连接池动态调整
```python
async def adjust_pool_size(self, new_size: int):
    """动态调整连接池大小"""
    if self._async_engine:
        # SQLAlchemy 2.0+ 支持动态调整
        self._async_engine.pool.size = new_size
```

### 6.4 性能优化建议

| 优化点 | 当前实现 | 建议 |
|--------|---------|------|
| 连接预热 | 按需创建 | 启动时预热最小连接数 |
| 连接复用 | 标准池 | 考虑使用持久化连接 |
| 读写分离 | 无 | 主从架构支持 |
| 连接池分片 | 单一池 | 按业务分片隔离 |

### 6.5 测试覆盖建议

```python
# 需要补充的测试场景：
1. PostgreSQL → SQLite 故障转移测试
2. 连接池耗尽恢复测试
3. Redis 故障无感切换测试
4. 高并发连接竞争测试
5. 长连接稳定性测试（>24小时）
```

---

## 7. 附录

### 7.1 文件元数据

| 属性 | 值 |
|------|-----|
| 文件路径 | `v1/src/database/connection.py` |
| 文件大小 | 24,153 bytes |
| 代码行数 | 640 行 |
| 类数量 | 2 个（DatabaseManager, DatabaseHealthCheck） |
| 函数数量 | 15+ 个 |

### 7.2 变更历史

| 版本 | 变更内容 |
|------|---------|
| v1.0 | 初始实现，支持 PostgreSQL + SQLite 降级 |
| v1.1 | 添加 Redis 支持 |
| v1.2 | 添加健康检查和连接统计 |

### 7.3 相关文档

- `v1/src/database/models.py` - 数据库模型定义
- `v1/src/database/model_types.py` - 自定义类型
- `v1/src/database/migrations/env.py` - Alembic 迁移配置
- `v1/src/config/settings.py` - 配置管理
