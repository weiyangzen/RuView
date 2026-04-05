# v1/src/database/connection.py 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标

`connection.py` 是 WiFi-DensePose API 的数据库连接管理核心模块，负责：
- **多数据库支持**：PostgreSQL（主数据库）与 SQLite（降级备用）双模式
- **连接池管理**：异步/同步双引擎连接池的初始化与生命周期管理
- **Redis 缓存**：可选的 Redis 连接管理，支持缓存和限流
- **故障转移**：当 PostgreSQL 不可用时自动降级到 SQLite
- **健康监控**：完整的连接健康检查和统计信息收集

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 生产环境 | PostgreSQL + Redis，高并发、持久化存储 |
| 开发环境 | SQLite 或 PostgreSQL，快速启动 |
| 降级模式 | PostgreSQL 故障时自动切换到 SQLite |
| 测试环境 | 内存 SQLite，隔离测试数据 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   CLI Cmds  │  │   API End   │  │  Background Tasks   │  │
│  │  start/stop │  │   points    │  │  backup/monitoring  │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
└─────────┼────────────────┼────────────────────┼─────────────┘
          │                │                    │
          └────────────────┴────────────────────┘
                           │
                    ┌──────▼──────┐
                    │  Database   │
                    │   Manager   │
                    │ (this file) │
                    └──────┬──────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
    ┌─────▼─────┐   ┌─────▼─────┐   ┌─────▼─────┐
    │PostgreSQL │   │  SQLite   │   │   Redis   │
    │  (async)  │   │ (fallback)│   │  (cache)  │
    └───────────┘   └───────────┘   └───────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能清单

| 功能 | 目的 | 关键类/方法 |
|------|------|-------------|
| 连接初始化 | 建立数据库连接池 | `DatabaseManager.initialize()` |
| PostgreSQL 连接 | 主数据库支持 | `_initialize_postgresql_primary()` |
| SQLite 降级 | 故障时自动切换 | `_initialize_sqlite_fallback()` |
| Redis 连接 | 缓存和限流支持 | `_initialize_redis()` |
| 会话管理 | 提供 ORM 会话 | `get_async_session()`, `get_sync_session()` |
| 健康检查 | 监控连接状态 | `health_check()`, `test_connection()` |
| 连接统计 | 性能监控数据 | `get_connection_stats()` |
| 连接重置 | 故障恢复 | `reset_connections()` |

### 2.2 设计决策

1. **双引擎设计**：同时维护异步引擎（FastAPI 使用）和同步引擎（Alembic 迁移使用）
2. **连接池配置**：可配置的池大小、溢出连接、超时和回收时间
3. **故障安全**：`enable_database_failsafe` 配置允许 PostgreSQL 故障时降级到 SQLite
4. **懒加载**：会话在首次使用时才初始化连接

---

## 3. 具体技术实现

### 3.1 核心类结构

```python
class DatabaseManager:
    """数据库连接管理器 - 单例模式"""
    
    # 核心属性
    _async_engine: AsyncEngine          # 异步 SQLAlchemy 引擎
    _sync_engine: Engine                # 同步 SQLAlchemy 引擎  
    _async_session_factory: async_sessionmaker  # 异步会话工厂
    _sync_session_factory: sessionmaker         # 同步会话工厂
    _redis_client: redis.Redis | None   # Redis 客户端
    _initialized: bool                  # 初始化状态标志
```

### 3.2 连接初始化流程

```
initialize()
    ├── _initialize_postgresql()
    │   ├── _initialize_postgresql_primary()  [成功则返回]
    │   └── _initialize_sqlite_fallback()     [失败且启用 failsafe]
    └── _initialize_redis()                   [可选]
```

### 3.3 PostgreSQL 连接配置

```python
# 异步引擎配置（FastAPI 使用）
self._async_engine = create_async_engine(
    async_db_url,                    # postgresql+asyncpg://...
    pool_size=10,                    # 基础连接池大小
    max_overflow=20,                 # 溢出连接数
    pool_timeout=30,                 # 获取连接超时（秒）
    pool_recycle=3600,               # 连接回收时间（秒）
    pool_pre_ping=True,              # 使用前检查连接有效性
    echo=False,                      # SQL 日志开关
    future=True,                     # 使用 2.0 风格 API
)

# 同步引擎配置（Alembic 迁移使用）
self._sync_engine = create_engine(
    db_url,                          # postgresql://...
    poolclass=QueuePool,
    pool_size=5,                     # 同步池大小为异步的一半
    max_overflow=10,
    # ... 其他配置相同
)
```

### 3.4 SQLite 降级配置

```python
# SQLite 使用 NullPool（不需要连接池）
self._sync_engine = create_engine(
    db_url,                          # sqlite:///...
    poolclass=NullPool,              # SQLite 禁用连接池
    # ...
)

# 启用外键约束（SQLite 默认关闭）
@event.listens_for(self._sync_engine, "connect")
def set_sqlite_pragma(dbapi_connection, connection_record):
    cursor = dbapi_connection.cursor()
    cursor.execute("PRAGMA foreign_keys=ON")  # 关键：启用外键
    cursor.close()
```

### 3.5 Redis 连接配置

```python
self._redis_client = redis.from_url(
    redis_url,                       # redis://host:port/db
    password=...,                    # 认证密码
    encoding="utf-8",
    decode_responses=True,           # 自动解码响应
    max_connections=10,              # 最大连接数
    retry_on_timeout=True,           # 超时重试
    socket_timeout=5,                # 套接字超时
    socket_connect_timeout=5,        # 连接超时
)
```

### 3.6 会话管理实现

```python
@asynccontextmanager
async def get_async_session() -> AsyncGenerator[AsyncSession, None]:
    """异步会话上下文管理器"""
    session = self._async_session_factory()
    try:
        yield session
        await session.commit()       # 自动提交
    except Exception:
        await session.rollback()     # 异常回滚
        raise
    finally:
        await session.close()        # 确保关闭
```

### 3.7 健康检查逻辑

```python
async def health_check(self) -> Dict[str, Any]:
    """
    健康状态判定逻辑：
    - healthy:    PostgreSQL + Redis 都正常
    - degraded:   数据库正常但使用 SQLite 降级，或 Redis 不可用
    - unhealthy:  数据库连接失败
    """
    # 1. 测试数据库连接（PostgreSQL 或 SQLite）
    # 2. 测试 Redis 连接（如启用）
    # 3. 收集连接池统计信息
    # 4. 返回综合状态
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用关系

```
connection.py
├── 依赖导入
│   ├── src.config.settings.Settings      [配置来源]
│   └── src.logger.get_logger             [日志记录]
│
├── 被调用方（入口点）
│   ├── src.__init__                      [包初始化导出]
│   ├── src.commands.start                [启动时初始化]
│   ├── src.commands.stop                 [关闭时清理]
│   ├── src.commands.status               [状态检查]
│   ├── src.cli                           [CLI 数据库测试]
│   ├── src.services.health_check         [健康检查服务]
│   ├── src.tasks.backup                  [备份任务]
│   ├── src.tasks.monitoring              [监控任务]
│   └── src.tasks.cleanup                 [清理任务]
│
└── 调用外部
    ├── sqlalchemy.*                      [ORM 核心]
    ├── redis.asyncio                     [Redis 客户端]
    └── alembic (via migrations/env.py)   [数据库迁移]
```

### 4.2 关键代码路径

| 路径 | 行号 | 说明 |
|------|------|------|
| `DatabaseManager.__init__` | 33-44 | 初始化配置参数 |
| `DatabaseManager.initialize` | 46-65 | 主初始化入口 |
| `_initialize_postgresql` | 67-89 | PostgreSQL 初始化（含降级逻辑） |
| `_initialize_postgresql_primary` | 90-149 | 主 PostgreSQL 连接 |
| `_initialize_sqlite_fallback` | 151-194 | SQLite 降级连接 |
| `_initialize_redis` | 207-250 | Redis 连接初始化 |
| `get_async_session` | 302-320 | 异步会话上下文管理器 |
| `get_sync_session` | 322-340 | 同步会话上下文管理器 |
| `health_check` | 349-448 | 综合健康检查 |
| `get_connection_stats` | 450-482 | 连接统计信息 |

### 4.3 全局实例管理

```python
# 模块级单例实例
_db_manager: Optional[DatabaseManager] = None

def get_database_manager(settings: Settings) -> DatabaseManager:
    """获取数据库管理器单例"""
    global _db_manager
    if _db_manager is None:
        _db_manager = DatabaseManager(settings)
    return _db_manager

# FastAPI 依赖注入函数
async def get_async_session(settings: Settings) -> AsyncGenerator[AsyncSession, None]:
    """FastAPI Depends 使用的依赖函数"""
    db_manager = get_database_manager(settings)
    async with db_manager.get_async_session() as session:
        yield session
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖包 | 用途 | 版本要求 |
|--------|------|----------|
| `sqlalchemy[asyncio]` | ORM 核心和异步支持 | >=2.0 |
| `asyncpg` | PostgreSQL 异步驱动 | - |
| `aiosqlite` | SQLite 异步驱动 | - |
| `redis` | Redis 客户端 | >=4.0 |
| `pydantic-settings` | 配置管理 | - |

### 5.2 配置依赖（Settings）

```python
# 数据库连接配置
database_url: Optional[str]              # 完整连接 URL
db_host, db_port, db_name, db_user, db_password  # 分段配置
db_pool_size: int = 10                  # 连接池大小
db_max_overflow: int = 20               # 溢出连接
db_pool_timeout: int = 30               # 超时（秒）
db_pool_recycle: int = 3600             # 回收时间（秒）
db_echo: bool = False                   # SQL 日志

# Redis 配置
redis_enabled: bool = True
redis_host: str = "localhost"
redis_port: int = 6379
redis_required: bool = False            # 是否强制要求 Redis

# 故障安全配置
enable_database_failsafe: bool = True   # 启用 SQLite 降级
enable_redis_failsafe: bool = True      # Redis 失败时继续
sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
```

### 5.3 数据库 URL 格式

```python
# PostgreSQL 异步
postgresql+asyncpg://user:pass@host:port/dbname

# PostgreSQL 同步
postgresql://user:pass@host:port/dbname

# SQLite 异步
sqlite+aiosqlite:///path/to/db.sqlite

# SQLite 同步
sqlite:///path/to/db.sqlite
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| SQLite 外键约束 | 中 | SQLite 默认禁用外键，需手动启用 | 已处理：通过事件监听器启用 |
| 连接泄漏 | 中 | 异常情况下可能未正确关闭连接 | 使用上下文管理器确保关闭 |
| 降级数据丢失 | 高 | SQLite 是本地文件，多实例不共享 | 明确文档说明，尽快恢复 PostgreSQL |
| Redis 单点故障 | 低 | Redis 故障影响缓存和限流 | 配置 `redis_required=False` |
| 连接池耗尽 | 中 | 高并发下连接池可能耗尽 | 监控 `checked_out` 指标，调整池大小 |

### 6.2 边界情况

1. **并发初始化**：多线程/协程同时调用 `initialize()`
   - 当前：依赖 `_initialized` 标志，但非线程安全
   - 建议：添加 asyncio.Lock 保护

2. **PostgreSQL 恢复**：降级到 SQLite 后 PostgreSQL 恢复
   - 当前：需手动重启服务切换回 PostgreSQL
   - 建议：添加自动检测和恢复机制

3. **长事务**：连接池被长事务占用
   - 当前：依赖 `pool_recycle` 回收
   - 建议：添加事务超时配置

### 6.3 改进建议

#### 高优先级

1. **连接池监控告警**
```python
# 建议添加
async def check_pool_health(self) -> bool:
    """检查连接池是否健康"""
    if self._async_engine:
        pool = self._async_engine.pool
        usage_ratio = pool.checkedout() / pool.size()
        if usage_ratio > 0.8:
            logger.warning(f"Connection pool usage high: {usage_ratio:.1%}")
            return False
    return True
```

2. **自动故障恢复**
```python
# 建议添加定期检测
async def attempt_postgresql_recovery(self) -> bool:
    """尝试恢复 PostgreSQL 连接"""
    if self.is_using_sqlite_fallback():
        try:
            await self._initialize_postgresql_primary()
            logger.info("PostgreSQL connection restored")
            return True
        except Exception:
            return False
```

#### 中优先级

3. **连接池预热**
```python
# 启动时预热连接
async def warmup_pool(self, num_connections: int = 5):
    """预热连接池"""
    connections = []
    for _ in range(num_connections):
        conn = await self._async_engine.connect()
        connections.append(conn)
    for conn in connections:
        await conn.close()
```

4. **更细粒度的健康检查**
```python
# 分离读写检查
async def health_check_read(self) -> bool:
    """检查读连接"""
    
async def health_check_write(self) -> bool:
    """检查写连接"""
```

#### 低优先级

5. **连接池动态调整**
6. **SQL 查询性能监控集成**
7. **数据库迁移状态检查**

### 6.4 测试建议

| 测试类型 | 覆盖点 |
|----------|--------|
| 单元测试 | 连接池配置、URL 构建、降级逻辑 |
| 集成测试 | PostgreSQL/SQLite 切换、Redis 连接 |
| 压力测试 | 高并发连接获取、连接池耗尽场景 |
| 故障测试 | 网络断开、数据库重启、降级恢复 |
