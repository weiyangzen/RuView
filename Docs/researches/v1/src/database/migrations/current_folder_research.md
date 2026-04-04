# v1/src/database/migrations 深度研究文档

**研究范围**: `v1/src/database/migrations/` 目录及其上下文依赖  
**研究对象**: WiFi-DensePose API 数据库迁移系统  
**执行器**: kimi (k2p5)  
**日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 系统定位

`v1/src/database/migrations/` 是 WiFi-DensePose API 的数据库迁移管理模块，基于 **Alembic** 框架实现。该模块负责：

- **数据库 Schema 版本控制**: 管理从空数据库到完整业务 Schema 的演进过程
- **多环境部署支持**: 支持开发、测试、生产环境的数据库初始化
- **回滚能力**: 提供降级(downgrade)机制以应对部署失败场景
- **数据种子**: 在初始化时插入必要的系统数据和示例数据

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| **首次部署** | 新环境安装时，通过 `upgrade()` 创建完整的数据库结构 |
| **版本升级** | 应用更新时，通过 Alembic 命令应用新的迁移脚本 |
| **故障回滚** | 部署失败时，通过 `downgrade()` 恢复到之前版本 |
| **开发测试** | 使用 SQLite 作为 PostgreSQL 的降级方案，支持离线开发 |
| **CI/CD 集成** | 自动化流水线中执行数据库迁移验证 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                        CLI Layer                            │
│  (wifi-densepose db init / migrate / rollback)             │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                    Alembic Engine                           │
│  (alembic.config.Config / command.upgrade/downgrade)       │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│              v1/src/database/migrations/                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  env.py     │  │001_initial.py│  │ script.py.mako     │  │
│  │(环境配置)   │  │(迁移脚本)    │  │(模板文件)           │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│              v1/src/database/connection.py                  │
│         (DatabaseManager - 连接池与引擎管理)                │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                   PostgreSQL / SQLite                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 迁移脚本 (001_initial.py)

**目的**: 定义初始数据库 Schema，包含完整的表结构、索引、约束和触发器。

**创建的表结构**:

| 表名 | 业务含义 | 核心字段 |
|------|----------|----------|
| `devices` | WiFi 设备管理 | mac_address(唯一), device_type, status, location |
| `sessions` | 数据采集会话 | device_id(FK), status, total_frames, config |
| `csi_data` | CSI 原始数据 | amplitude[], phase[], sequence_number, timestamp_ns |
| `pose_detections` | 姿态检测结果 | keypoints(JSON), bounding_boxes, confidence |
| `system_metrics` | 系统监控指标 | metric_name, value, labels, source |
| `audit_logs` | 审计日志 | event_type, user_id, before/after_state |

**技术特性**:
- 使用 PostgreSQL 特有的 `UUID` 和 `ARRAY` 类型
- 外键约束确保数据完整性（devices → sessions → csi_data/pose_detections）
- 复合唯一约束 `uq_csi_device_seq_time` 防止 CSI 数据重复
- Check 约束验证状态枚举值和数据范围

#### 2.1.2 环境配置 (env.py)

**目的**: 配置 Alembic 运行环境，支持同步和异步两种模式。

**关键能力**:
- **离线模式**: `run_migrations_offline()` 生成 SQL 脚本而不连接数据库
- **在线模式**: `run_migrations_online()` 使用 asyncpg 异步执行迁移
- **模型元数据**: 从 `src.database.models.Base` 自动加载模型定义
- **动态 URL**: 通过 `get_database_url()` 从应用配置获取连接字符串

#### 2.1.3 模板文件 (script.py.mako)

**目的**: 为 `alembic revision --autogenerate` 提供新迁移脚本模板。

**模板变量**:
- `${message}`: 迁移描述
- `${up_revision}` / `${down_revision}`: 版本链指针
- `${upgrades}` / `${downgrades}`: 自动生成的 DDL 操作

### 2.2 数据初始化策略

迁移脚本在 `upgrade()` 末尾调用 `_insert_initial_data()` 插入种子数据：

1. **示例设备**: `Demo Router` (MAC: 00:11:22:33:44:55)
2. **示例会话**: 关联到示例设备的活跃会话
3. **系统指标**: 5 类基础监控指标（startup, connections, requests, memory, cpu）
4. **审计记录**: 记录迁移执行事件

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 数据库初始化流程 (CLI: `db init`)

```python
# v1/src/cli.py:207-248

def init(ctx, url: Optional[str]):
    # 1. 获取配置
    settings = get_settings_with_config(ctx.obj.get('config_file'))
    if url:
        settings.database_url = url
    
    # 2. 初始化数据库连接
    db_manager = get_database_manager(settings)
    await db_manager.initialize()  # 创建引擎和连接池
    
    # 3. 执行 Alembic 迁移
    if os.path.exists("alembic.ini"):
        alembic_cfg = Config("alembic.ini")
        alembic_cfg.set_main_option("sqlalchemy.url", settings.get_database_url())
        command.upgrade(alembic_cfg, "head")  # 升级到最新版本
```

#### 3.1.2 迁移执行流程 (env.py)

```python
# v1/src/database/migrations/env.py:84-109

async def run_async_migrations() -> None:
    # 1. 加载配置
    configuration = config.get_section(config.config_ini_section)
    configuration["sqlalchemy.url"] = get_database_url()
    
    # 2. 创建异步引擎
    connectable = async_engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    
    # 3. 在连接上运行迁移
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

def do_run_migrations(connection: Connection) -> None:
    # 4. 配置 Alembic 上下文
    context.configure(connection=connection, target_metadata=target_metadata)
    
    # 5. 执行迁移
    with context.begin_transaction():
        context.run_migrations()
```

#### 3.1.3 降级流程

```python
# v1/src/database/migrations/001_initial.py:264-296

def downgrade():
    # 1. 删除触发器（按表名白名单）
    for table in tables_with_updated_at:
        op.execute(f"DROP TRIGGER IF EXISTS update_{table}_updated_at ON {table};")
    
    # 2. 删除函数
    op.execute("DROP FUNCTION IF EXISTS update_updated_at_column();")
    
    # 3. 按依赖顺序删除表（先子表后父表）
    op.drop_table('audit_logs')
    op.drop_table('system_metrics')
    op.drop_table('pose_detections')
    op.drop_table('csi_data')
    op.drop_table('sessions')
    op.drop_table('devices')
```

### 3.2 数据结构

#### 3.2.1 迁移脚本元数据

```python
# 001_initial.py:13-17
revision = '001_initial'      # 当前迁移唯一标识
down_revision = None          # 父迁移（None 表示根）
branch_labels = None          # 分支标签（用于分支迁移）
depends_on = None             # 依赖的其他迁移
```

#### 3.2.2 表结构定义示例

```python
# devices 表（核心设备表）
op.create_table(
    'devices',
    sa.Column('id', postgresql.UUID(as_uuid=True), nullable=False),
    sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
    sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
    sa.Column('name', sa.String(length=255), nullable=False),
    sa.Column('device_type', sa.String(length=50), nullable=False),
    sa.Column('mac_address', sa.String(length=17), nullable=False),
    sa.Column('ip_address', sa.String(length=45), nullable=True),
    sa.Column('status', sa.String(length=20), nullable=False),
    sa.Column('config', sa.JSON(), nullable=True),
    sa.Column('capabilities', postgresql.ARRAY(sa.String()), nullable=True),
    sa.CheckConstraint("status IN ('active', 'inactive', 'maintenance', 'error')", name='check_device_status'),
    sa.PrimaryKeyConstraint('id'),
    sa.UniqueConstraint('mac_address')
)
```

#### 3.2.3 自动更新时间戳触发器

```python
# 001_initial.py:223-258

# 创建触发器函数
op.execute("""
    CREATE OR REPLACE FUNCTION update_updated_at_column()
    RETURNS TRIGGER AS $$
    BEGIN
        NEW.updated_at = now();
        RETURN NEW;
    END;
    $$ language 'plpgsql';
""")

# 为每个表创建触发器
tables_with_updated_at = [
    'devices', 'sessions', 'csi_data', 'pose_detections', 
    'system_metrics', 'audit_logs'
]

for table in tables_with_updated_at:
    op.execute(f"""
        CREATE TRIGGER update_{table}_updated_at
            BEFORE UPDATE ON {table}
            FOR EACH ROW
            EXECUTE FUNCTION update_updated_at_column();
    """)
```

### 3.3 协议与接口

#### 3.3.1 Alembic 配置协议

```python
# env.py 期望的 alembic.ini 配置结构（虽然文件不存在）
[alembic]
script_location = v1/src/database/migrations
prepend_sys_path = .
version_locations = v1/src/database/migrations

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

#### 3.3.2 CLI 命令接口

| 命令 | 功能 | 实现位置 |
|------|------|----------|
| `wifi-densepose db init [--url URL]` | 初始化数据库并应用迁移 | cli.py:207-248 |
| `wifi-densepose db migrate [--revision REV]` | 执行迁移到指定版本 | cli.py:257-272 |
| `wifi-densepose db rollback [--steps N]` | 回滚 N 个版本 | cli.py:282-297 |

### 3.4 命令执行路径

#### 3.4.1 启动时的数据库初始化

```
start_command (commands/start.py:19)
    └── _initialize_database (commands/start.py:131-146)
            └── db_manager.initialize() (database/connection.py:46-65)
                    └── _initialize_postgresql (database/connection.py:67-88)
                            └── _initialize_postgresql_primary (database/connection.py:90-149)
                                    └── 创建引擎和会话工厂
```

**注意**: 启动命令 `start` 并不直接调用 Alembic 迁移，而是依赖 `DatabaseManager.initialize()` 建立连接。迁移需要通过 `db init` 或 `db migrate` 显式执行。

#### 3.4.2 独立迁移执行

```
cli db migrate
    └── alembic.config.Config (加载配置)
            └── alembic.command.upgrade (执行升级)
                    └── migrations/env.py:run_migrations_online
                            └── migrations/env.py:run_async_migrations
                                    └── migrations/env.py:do_run_migrations
                                            └── migrations/001_initial.py:upgrade
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 类型 | 行数 | 职责 |
|----------|------|------|------|
| `v1/src/database/migrations/001_initial.py` | Migration Script | 413 | 初始 Schema 定义和种子数据 |
| `v1/src/database/migrations/env.py` | Environment Config | 109 | Alembic 运行环境配置 |
| `v1/src/database/migrations/script.py.mako` | Template | 26 | 新迁移脚本模板 |
| `v1/src/database/connection.py` | Database Manager | 640 | 连接池和引擎管理 |
| `v1/src/database/models.py` | ORM Models | 498 | SQLAlchemy 模型定义 |
| `v1/src/database/model_types.py` | Type Helpers | 60 | 数据库类型兼容性处理 |
| `v1/src/cli.py` | CLI Interface | 620 | 数据库命令行接口 |
| `v1/src/commands/start.py` | Start Command | 359 | 服务启动和初始化 |
| `v1/src/config/settings.py` | Configuration | 437 | 应用配置管理 |

### 4.2 关键代码片段

#### 4.2.1 迁移脚本中的白名单验证（安全机制）

```python
# v1/src/database/migrations/001_initial.py:240-258

# Whitelist validation to prevent SQL injection
allowed_tables = set(tables_with_updated_at)

for table in tables_with_updated_at:
    # Validate table name against whitelist
    if table not in allowed_tables:
        continue
    
    # Use parameterized query with SQLAlchemy's text() and bindparam
    # Note: For table names in DDL, we validate against whitelist
    # SQLAlchemy's op.execute with text() is safe when table names are whitelisted
    op.execute(
        sa.text(f"""
            CREATE TRIGGER update_{table}_updated_at
                BEFORE UPDATE ON {table}
                FOR EACH ROW
                EXECUTE FUNCTION update_updated_at_column();
        """)
    )
```

#### 4.2.2 参数化查询防止 SQL 注入（种子数据）

```python
# v1/src/database/migrations/001_initial.py:370-396

op.execute(
    sa.text(f"""
        INSERT INTO system_metrics (
            id, metric_name, metric_type, value, unit, source, component,
            description, metadata
        ) VALUES (
            gen_random_uuid(),
            :metric_name,
            :metric_type,
            :value,
            :unit,
            :source,
            :component,
            :description,
            :metadata
        )
    """).bindparams(
        metric_name=safe_metric_name,
        metric_type=safe_metric_type,
        value=value,
        unit=safe_unit,
        source=safe_source,
        component=safe_component,
        description=safe_description,
        metadata='{"initial": true, "version": "1.0.0"}'
    )
)
```

#### 4.2.3 动态数据库 URL 获取

```python
# v1/src/database/migrations/env.py:42-49

def get_database_url():
    """Get the database URL from settings."""
    try:
        settings = get_settings()
        return settings.get_database_url()
    except Exception:
        # Fallback to SQLite if settings can't be loaded
        return "sqlite:///./data/wifi_densepose_fallback.db"
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```python
# 001_initial.py
from alembic import op                    # Alembic 操作接口
import sqlalchemy as sa                   # SQLAlchemy 核心
from sqlalchemy.dialects import postgresql # PostgreSQL 特有类型

# env.py
from sqlalchemy import pool               # 连接池
from sqlalchemy.engine import Connection  # 连接类型
from sqlalchemy.ext.asyncio import async_engine_from_config  # 异步引擎
from alembic import context               # Alembic 上下文
from src.database.models import Base      # 模型元数据
from src.config.settings import get_settings  # 配置获取
```

### 5.2 依赖关系图

```
v1/src/database/migrations/
│
├── 001_initial.py
│   ├── alembic (op, sa, postgresql)
│   └── (无内部依赖)
│
├── env.py
│   ├── sqlalchemy (pool, Connection, async_engine_from_config)
│   ├── alembic (context)
│   ├── src.database.models (Base)
│   └── src.config.settings (get_settings)
│
└── script.py.mako
    └── alembic (op)

调用方:
├── v1/src/cli.py
│   ├── alembic.config (Config)
│   ├── alembic.command (upgrade, downgrade)
│   └── src.database.connection (get_database_manager)
│
└── v1/src/commands/start.py
    └── src.database.connection (get_database_manager)

被调用方:
└── v1/src/database/models.py
    ├── sqlalchemy (Column, String, Integer, ...)
    ├── sqlalchemy.ext.declarative (declarative_base)
    ├── sqlalchemy.orm (relationship, validates)
    ├── sqlalchemy.dialects.postgresql (UUID)
    └── src.database.model_types (StringArray, FloatArray)
```

### 5.3 外部系统交互

| 外部系统 | 交互方式 | 用途 |
|----------|----------|------|
| PostgreSQL | asyncpg / psycopg2 | 主数据库，支持完整功能 |
| SQLite | aiosqlite | 降级数据库，开发/故障恢复 |
| Alembic CLI | 命令行调用 | 独立的迁移管理工具 |
| 应用配置 | `get_settings()` | 动态获取数据库连接参数 |

### 5.4 配置依赖

迁移系统依赖以下配置项（来自 `v1/src/config/settings.py`）：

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

# 降级配置
enable_database_failsafe: bool = True
sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高风险

| 风险 | 描述 | 影响 | 缓解措施 |
|------|------|------|----------|
| **缺少 alembic.ini** | 项目不存在 `alembic.ini` 配置文件 | CLI 的 `db init` 会跳过迁移，仅初始化连接 | 创建标准 alembic.ini 或使用程序化配置 |
| **SQLite 兼容性** | 迁移脚本使用 PostgreSQL 特有类型（ARRAY, UUID） | SQLite 环境下迁移会失败 | `model_types.py` 提供类型映射，但迁移脚本未使用 |
| **硬编码种子数据** | MAC 地址、IP 等示例数据硬编码 | 可能与真实设备冲突 | 添加环境变量控制是否插入种子数据 |

#### 6.1.2 中风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **单点迁移脚本** | 只有 `001_initial.py`，所有变更都在一个文件 | 难以追踪 Schema 演进历史 |
| **无迁移测试** | 没有专门的迁移测试覆盖 | 迁移脚本可能在某些环境失效 |
| **触发器白名单绕过** | 白名单检查在循环内部，但表名来自同一列表 | 逻辑冗余，可能误导代码审查 |

### 6.2 边界条件

#### 6.2.1 数据库类型边界

```python
# PostgreSQL 特有类型在 SQLite 中的行为

# 1. UUID 类型
# PostgreSQL: postgresql.UUID(as_uuid=True)
# SQLite: 需要映射为 String 或 BLOB

# 2. ARRAY 类型
# PostgreSQL: postgresql.ARRAY(sa.String())
# SQLite: 需要映射为 JSON (通过 model_types.ArrayType)

# 3. 触发器
# PostgreSQL: 支持 CREATE TRIGGER with plpgsql
# SQLite: 需要不同的触发器语法
```

#### 6.2.2 并发边界

- **迁移执行**: Alembic 使用 `context.begin_transaction()`，默认是串行执行
- **多实例部署**: 如果多个实例同时启动并尝试迁移，可能产生竞争条件
- **建议**: 在编排层确保只有一个实例执行迁移

### 6.3 改进建议

#### 6.3.1 立即改进（高优先级）

1. **创建 alembic.ini 配置文件**

```ini
; v1/alembic.ini
[alembic]
script_location = %(here)s/src/database/migrations
prepend_sys_path = %(here)s
version_locations = %(here)s/src/database/migrations

[post_write_hooks]
hooks = black
black.type = console_scripts
black.entrypoint = black
black.options = -l 79 REVISION_SCRIPT_FILENAME

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

2. **修复 SQLite 兼容性**

修改 `001_initial.py` 使用兼容性类型：

```python
from src.database.model_types import StringArray, FloatArray
from sqlalchemy import String

# 替换 PostgreSQL 特有类型
def upgrade():
    # 检测数据库类型
    conn = op.get_bind()
    dialect = conn.dialect.name
    
    if dialect == 'postgresql':
        uuid_type = postgresql.UUID(as_uuid=True)
        array_type = postgresql.ARRAY
    else:
        uuid_type = String(36)  # SQLite 使用字符串存储 UUID
        array_type = lambda x: JSON  # SQLite 使用 JSON 存储数组
    
    # 使用动态类型创建表...
```

#### 6.3.2 中期改进

3. **拆分迁移脚本**

将 `001_initial.py` 按功能域拆分：

```
migrations/
├── 001_create_devices_table.py
├── 002_create_sessions_table.py
├── 003_create_csi_data_table.py
├── 004_create_pose_detections_table.py
├── 005_create_system_metrics_table.py
├── 006_create_audit_logs_table.py
└── 007_add_updated_at_triggers.py
```

4. **添加迁移测试**

```python
# v1/tests/integration/test_migrations.py

import pytest
from alembic.config import Config
from alembic import command
from sqlalchemy import inspect

class TestMigrations:
    def test_upgrade_downgrade_cycle(self, db_engine):
        """Test that upgrade followed by downgrade returns to empty state."""
        alembic_cfg = Config("alembic.ini")
        
        # Upgrade
        command.upgrade(alembic_cfg, "head")
        
        # Verify tables exist
        inspector = inspect(db_engine)
        tables = inspector.get_table_names()
        assert "devices" in tables
        assert "sessions" in tables
        
        # Downgrade
        command.downgrade(alembic_cfg, "base")
        
        # Verify tables removed
        tables = inspector.get_table_names()
        assert "devices" not in tables
    
    def test_idempotent_migration(self, db_engine):
        """Test that running migration twice doesn't fail."""
        alembic_cfg = Config("alembic.ini")
        
        command.upgrade(alembic_cfg, "head")
        command.downgrade(alembic_cfg, "-1")
        command.upgrade(alembic_cfg, "+1")
```

5. **程序化配置替代 alembic.ini**

```python
# v1/src/database/migrations/config.py

from alembic.config import Config
from pathlib import Path

def get_alembic_config(settings) -> Config:
    """Create Alembic config programmatically."""
    config = Config()
    config.set_main_option("script_location", str(Path(__file__).parent))
    config.set_main_option("version_locations", str(Path(__file__).parent))
    config.set_main_option("sqlalchemy.url", settings.get_database_url())
    return config
```

#### 6.3.3 长期改进

6. **迁移版本校验**

在应用启动时校验数据库版本：

```python
# v1/src/database/connection.py

async def verify_migration_version(self):
    """Verify database is at expected migration version."""
    from alembic.migration import MigrationContext
    
    async with self._async_engine.connect() as conn:
        def get_current_rev(connection):
            context = MigrationContext.configure(connection)
            return context.get_current_revision()
        
        current = await conn.run_sync(get_current_rev)
        expected = "001_initial"  # 从配置或代码获取
        
        if current != expected:
            raise DatabaseConnectionError(
                f"Database version mismatch: expected {expected}, got {current}"
            )
```

7. **在线迁移支持**

对于零停机部署，考虑使用 `alembic-op` 的在线迁移策略：

```python
# 示例：添加列的在线迁移（PostgreSQL）
def upgrade():
    # 1. 添加可为空的列
    op.add_column('devices', sa.Column('new_field', sa.String(), nullable=True))
    
    # 2. 后台填充数据（应用层处理）
    
    # 3. 后续迁移改为非空
    # op.alter_column('devices', 'new_field', nullable=False)
```

### 6.4 监控与告警建议

| 指标 | 采集方式 | 告警阈值 |
|------|----------|----------|
| 迁移执行时间 | 日志 / 指标 | > 30s |
| 迁移失败次数 | 错误日志 | > 0 |
| 数据库版本 | 查询 alembic_version 表 | 与预期不符 |
| Schema 漂移 | 定期比对 models.py 与实际表结构 | 发现差异 |

---

## 7. 附录

### 7.1 表结构详细定义

#### devices 表

```sql
CREATE TABLE devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    name VARCHAR(255) NOT NULL,
    device_type VARCHAR(50) NOT NULL,
    mac_address VARCHAR(17) NOT NULL UNIQUE,
    ip_address VARCHAR(45),
    status VARCHAR(20) NOT NULL CHECK (status IN ('active', 'inactive', 'maintenance', 'error')),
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

CREATE INDEX idx_device_mac_address ON devices(mac_address);
CREATE INDEX idx_device_status ON devices(status);
CREATE INDEX idx_device_type ON devices(device_type);
```

#### csi_data 表

```sql
CREATE TABLE csi_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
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
    processing_status VARCHAR(20) NOT NULL CHECK (processing_status IN ('pending', 'processing', 'completed', 'failed')),
    processed_at TIMESTAMPTZ,
    quality_score FLOAT,
    is_valid BOOLEAN NOT NULL DEFAULT true,
    metadata JSON,
    UNIQUE(device_id, sequence_number, timestamp_ns)
);

CREATE INDEX idx_csi_device_id ON csi_data(device_id);
CREATE INDEX idx_csi_session_id ON csi_data(session_id);
CREATE INDEX idx_csi_timestamp ON csi_data(timestamp_ns);
CREATE INDEX idx_csi_sequence ON csi_data(sequence_number);
CREATE INDEX idx_csi_processing_status ON csi_data(processing_status);
```

### 7.2 相关文档引用

- **Alembic 官方文档**: https://alembic.sqlalchemy.org/
- **SQLAlchemy 2.0 文档**: https://docs.sqlalchemy.org/
- **PostgreSQL 触发器文档**: https://www.postgresql.org/docs/current/triggers.html

### 7.3 测试验证命令

```bash
# 进入 v1 目录
cd v1

# 安装依赖
pip install -e ".[dev]"

# 运行迁移
python -m src.cli db init

# 验证表结构
python -c "
from src.database.connection import get_database_manager
from src.config.settings import get_settings
import asyncio

async def check():
    settings = get_settings()
    db = get_database_manager(settings)
    await db.initialize()
    
    async with db.get_async_session() as session:
        from sqlalchemy import text
        result = await session.execute(text('SELECT table_name FROM information_schema.tables WHERE table_schema = \"public\"'))
        tables = [r[0] for r in result.fetchall()]
        print('Tables:', tables)

asyncio.run(check())
"

# 回滚测试
python -m src.cli db rollback --steps 1
```

---

*文档结束*
