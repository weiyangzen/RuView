# env.py 研究文档

## 场景与职责

`env.py` 是 Alembic 数据库迁移框架的核心环境配置文件，负责配置迁移运行时的数据库连接、元数据绑定和执行模式。该文件在每次运行 `alembic` 命令时被加载，是连接 Alembic 工具与应用程序数据库模型的桥梁。

**核心职责：**
1. **Python 路径配置**：将项目根目录添加到 Python 路径，确保模型和配置可被导入
2. **数据库连接配置**：从应用程序设置动态获取数据库 URL
3. **元数据绑定**：将 SQLAlchemy 模型元数据与 Alembic 关联，支持 `autogenerate` 功能
4. **迁移执行模式**：支持离线（offline）和在线（online）两种迁移模式
5. **异步支持**：实现异步数据库连接，适配现代 Python 异步应用架构

**业务场景：**
- 开发环境：开发者运行 `alembic revision --autogenerate` 生成新迁移
- 部署流程：CI/CD 运行 `alembic upgrade head` 更新生产数据库
- 回滚操作：紧急情况下运行 `alembic downgrade` 回滚 Schema
- 多环境支持：通过配置区分开发、测试、生产环境的数据库连接

---

## 功能点目的

### 1. 项目路径配置

**目的：** 确保 Alembic 能够导入应用程序的模型和配置模块

**实现：**
```python
project_root = Path(__file__).parent.parent.parent.parent
sys.path.insert(0, str(project_root))
```

**路径解析：**
- `env.py` 位于 `v1/src/database/migrations/env.py`
- `parent.parent.parent.parent` 指向 `v1/` 目录
- 将项目根目录加入 `sys.path` 后，可使用绝对导入 `from src.database.models import Base`

### 2. 数据库 URL 获取

**目的：** 动态获取数据库连接字符串，支持多种配置方式

**实现逻辑：**
```python
def get_database_url():
    try:
        settings = get_settings()
        return settings.get_database_url()
    except Exception:
        # Fallback to SQLite if settings can't be loaded
        return "sqlite:///./data/wifi_densepose_fallback.db"
```

**配置优先级：**
1. 环境变量 `DATABASE_URL`
2. 分体式配置（DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD）
3. SQLite 回退（开发环境默认）

### 3. 离线迁移模式（Offline Mode）

**目的：** 无需实际数据库连接即可生成 SQL 脚本

**适用场景：**
- DBA 审核迁移脚本
- 生成 SQL 文件供手动执行
- 目标环境无法直接连接的场景

**技术实现：**
```python
def run_migrations_offline() -> None:
    url = get_database_url()
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,  # 将参数绑定为字面量
        dialect_opts={"paramstyle": "named"},
    )
    with context.begin_transaction():
        context.run_migrations()
```

### 4. 在线迁移模式（Online Mode）

**目的：** 直接连接数据库执行迁移

**异步实现：**
```python
async def run_async_migrations() -> None:
    configuration = config.get_section(config.config_ini_section)
    configuration["sqlalchemy.url"] = get_database_url()
    
    connectable = async_engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,  # 迁移使用短连接
    )
    
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)
    
    await connectable.dispose()
```

**同步包装：**
```python
def run_migrations_online() -> None:
    """Run migrations in 'online' mode."""
    asyncio.run(run_async_migrations())
```

---

## 具体技术实现

### 1. 导入结构

```python
# 标准库
import asyncio
import os
import sys
from logging.config import fileConfig
from pathlib import Path

# 第三方库
from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config
from alembic import context

# 应用程序模块（依赖路径配置）
from src.database.models import Base
from src.config.settings import get_settings
```

### 2. 配置对象

```python
# Alembic Config 对象，访问 .ini 文件中的值
config = context.config

# 配置日志（如果配置文件存在）
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# 目标元数据（用于 autogenerate）
target_metadata = Base.metadata
```

### 3. 离线模式详细流程

```
run_migrations_offline()
    ├── get_database_url()          # 获取数据库 URL
    ├── context.configure()          # 配置上下文
    │   ├── url=url                 # 数据库连接字符串
    │   ├── target_metadata         # 模型元数据
    │   ├── literal_binds=True      # 参数转字面量
    │   └── dialect_opts            # 方言选项
    ├── context.begin_transaction()  # 开始事务
    └── context.run_migrations()     # 执行迁移
```

**输出：** 生成可执行的 SQL 脚本（不实际连接数据库）

### 4. 在线模式详细流程

```
run_migrations_online()
    └── asyncio.run(run_async_migrations())
        ├── config.get_section()     # 读取配置
        ├── async_engine_from_config()  # 创建异步引擎
        ├── connectable.connect()    # 建立连接
        ├── connection.run_sync(do_run_migrations)
        │   └── do_run_migrations(connection)
        │       ├── context.configure(connection=connection)
        │       ├── context.begin_transaction()
        │       └── context.run_migrations()
        └── connectable.dispose()    # 释放连接
```

### 5. 引擎配置参数

**异步引擎：**
```python
connectable = async_engine_from_config(
    configuration,
    prefix="sqlalchemy.",      # 配置键前缀
    poolclass=pool.NullPool,   # 不使用连接池
)
```

**NullPool 选择原因：**
- 迁移通常是短期操作
- 避免连接池在进程退出时产生警告
- 减少资源占用

---

## 关键代码路径与文件引用

### 直接依赖

| 文件路径 | 依赖类型 | 说明 |
|---------|---------|------|
| `src.database.models.Base` | 模型元数据 | SQLAlchemy 声明基类，包含所有表定义 |
| `src.config.settings.get_settings` | 配置获取 | 获取应用配置，包括数据库连接信息 |
| `alembic.ini` | 配置文件 | Alembic 主配置文件（通常存在） |

### 被调用方

| 文件路径 | 调用方式 | 说明 |
|---------|---------|------|
| `alembic` CLI | 自动加载 | 运行任何 alembic 命令时自动加载 env.py |
| `src/cli.py` | 间接调用 | `wifi-densepose db init` 命令内部调用 alembic |

### 相关迁移文件

| 文件路径 | 关联关系 | 说明 |
|---------|---------|------|
| `001_initial.py` | 使用此环境 | 初始迁移脚本，依赖 env.py 配置 |
| `script.py.mako` | 模板 | 生成新迁移文件的 Mako 模板 |

### 配置体系

| 文件路径 | 用途 | 说明 |
|---------|------|------|
| `src/config/settings.py` | 配置定义 | Pydantic Settings，数据库 URL 来源 |
| `alembic.ini`（如果存在） | Alembic 配置 | 日志配置、脚本位置等 |

---

## 依赖与外部交互

### 1. Alembic Context 对象

**核心属性：**
- `context.config`: Alembic Config 对象
- `context.is_offline_mode()`: 判断是否离线模式
- `context.configure()`: 配置迁移上下文
- `context.begin_transaction()`: 开始事务
- `context.run_migrations()`: 执行迁移脚本

### 2. SQLAlchemy 引擎

**异步引擎创建：**
```python
from sqlalchemy.ext.asyncio import async_engine_from_config
```

**支持的异步驱动：**
- `asyncpg`（PostgreSQL）
- `aiosqlite`（SQLite）
- `aiomysql`（MySQL）

### 3. 配置优先级

**数据库 URL 获取优先级：**
1. `settings.database_url`（完整 URL）
2. 分体式配置构建的 URL
3. SQLite 回退路径

**代码路径：**
```python
# src/config/settings.py
class Settings:
    def get_database_url(self) -> str:
        if self.database_url:
            return self.database_url
        if self.db_host and self.db_name and self.db_user:
            return f"postgresql://..."
        if self.is_development:
            return f"sqlite:///..."
        raise ValueError("Database URL must be configured")
```

### 4. 环境变量依赖

**必需环境变量（生产环境）：**
- `DATABASE_URL` 或 `DB_HOST`/`DB_PORT`/`DB_NAME`/`DB_USER`/`DB_PASSWORD`
- `SECRET_KEY`（应用启动需要）

**可选环境变量：**
- `ENVIRONMENT`: development/staging/production
- `DEBUG`: 调试模式开关

---

## 风险、边界与改进建议

### 1. 已知风险

**风险 1：循环导入风险**
- **位置：** `from src.database.models import Base`
- **问题：** 如果 models.py 导入其他模块，可能产生循环导入
- **现状：** 当前实现通过路径配置后导入，风险较低
- **建议：** 使用延迟导入或重构模型模块

**风险 2：配置加载失败回退过于宽松**
- **位置：** `get_database_url()` 的 except 块
- **问题：** 静默回退到 SQLite 可能掩盖配置错误
- **代码：**
  ```python
  except Exception:
      return "sqlite:///./data/wifi_densepose_fallback.db"
  ```
- **建议：** 区分配置错误和连接错误，至少记录警告日志

**风险 3：异步事件循环冲突**
- **位置：** `asyncio.run(run_async_migrations())`
- **问题：** 如果 Alembic 在已有事件循环的上下文中运行（如 Jupyter），会报错
- **错误：** `RuntimeError: asyncio.run() cannot be called from a running event loop`
- **建议：** 检测现有事件循环，使用 `nest_asyncio` 或适配方案

**风险 4：日志配置依赖文件存在性**
- **位置：** `if config.config_file_name is not None:`
- **问题：** 如果 alembic.ini 不存在，日志可能未配置
- **影响：** 迁移执行时缺少日志输出
- **建议：** 添加默认日志配置

### 2. 边界情况

**边界 1：无 alembic.ini 运行**
- Alembic 支持无配置文件运行（使用默认配置）
- `config.config_file_name` 为 None
- 日志配置被跳过
- **建议：** 添加显式日志配置，不依赖配置文件

**边界 2：Windows 路径处理**
- `Path(__file__)` 在 Windows 上返回反斜杠路径
- `sys.path` 需要正斜杠或原始字符串
- **现状：** `str(project_root)` 应该正确处理
- **建议：** 在 Windows CI 环境中测试

**边界 3：多数据库支持**
- 当前配置仅支持单数据库
- 如果应用需要读写分离或多数据库绑定，需要扩展
- **建议：** 参考 Alembic 多数据库配置文档

**边界 4：连接池配置**
- 使用 `NullPool` 意味着每次迁移都新建连接
- 大批量迁移可能因连接开销变慢
- **建议：** 对于大批量迁移，考虑使用 `QueuePool` 并调大容量

### 3. 改进建议

**建议 1：增强错误处理**
```python
def get_database_url():
    try:
        settings = get_settings()
        url = settings.get_database_url()
        logger.info(f"Using database: {url.split('@')[-1]}")  # 脱敏日志
        return url
    except Exception as e:
        logger.warning(f"Failed to load settings: {e}, falling back to SQLite")
        return "sqlite:///./data/wifi_densepose_fallback.db"
```

**建议 2：支持嵌套事件循环**
```python
def run_migrations_online():
    """Run migrations in 'online' mode with nested loop support."""
    try:
        asyncio.run(run_async_migrations())
    except RuntimeError as e:
        if "cannot be called from a running event loop" in str(e):
            import nest_asyncio
            nest_asyncio.apply()
            asyncio.run(run_async_migrations())
        else:
            raise
```

**建议 3：添加迁移钩子**
```python
def do_run_migrations(connection: Connection) -> None:
    """Run migrations with pre/post hooks."""
    # 前置钩子：备份、检查
    run_pre_migration_hooks()
    
    context.configure(connection=connection, target_metadata=target_metadata)
    with context.begin_transaction():
        context.run_migrations()
    
    # 后置钩子：验证、通知
    run_post_migration_hooks()
```

**建议 4：Schema 验证**
```python
def verify_schema():
    """Verify that migrations match models."""
    from alembic.autogenerate import compare_metadata
    # 比较数据库 Schema 与模型定义
    # 如果不一致，发出警告
```

**建议 5：连接参数优化**
```python
connectable = async_engine_from_config(
    configuration,
    prefix="sqlalchemy.",
    poolclass=pool.NullPool,
    # 添加连接超时
    connect_args={
        "timeout": 30,
        "command_timeout": 60,
    }
)
```

### 4. 监控与运维

**建议添加的日志：**
```python
logger.info(f"Running migrations in {'offline' if context.is_offline_mode() else 'online'} mode")
logger.info(f"Database URL: {get_database_url().split('@')[-1]}")  # 脱敏
logger.info(f"Target metadata tables: {list(target_metadata.tables.keys())}")
```

**运维检查清单：**
- [ ] 验证 `PYTHONPATH` 配置正确
- [ ] 确认数据库连接参数可访问
- [ ] 检查 alembic.ini 存在且配置正确
- [ ] 验证模型模块可导入
- [ ] 测试离线模式生成 SQL
- [ ] 测试在线模式连接数据库

### 5. 测试建议

**单元测试：**
```python
# test_env_py.py
async def test_get_database_url():
    url = get_database_url()
    assert url.startswith("postgresql://") or url.startswith("sqlite://")

async def test_run_migrations_offline():
    # 验证离线模式不抛出异常
    run_migrations_offline()
```

**集成测试：**
```python
# test_migration_integration.py
def test_migration_roundtrip():
    """Test upgrade and downgrade."""
    # upgrade to head
    # verify tables exist
    # downgrade to base
    # verify tables removed
```
