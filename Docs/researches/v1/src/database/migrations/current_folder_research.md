# v1/src/database/migrations 深度研究文档

**研究对象**: WiFi-DensePose API 数据库迁移模块  
**研究范围**: v1/src/database/migrations/ 目录及其上下文依赖  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 模块定位

数据库迁移模块位于 `v1/src/database/migrations/`，是 WiFi-DensePose API 的数据库架构版本控制系统的核心组件。该模块基于 **Alembic**（SQLAlchemy 的官方迁移工具）实现，负责：

- **数据库 Schema 版本管理**: 追踪数据库结构的变更历史
- **自动化迁移执行**: 支持升级（upgrade）和回滚（downgrade）操作
- **多环境适配**: 支持 PostgreSQL 主数据库和 SQLite 降级数据库
- **初始数据填充**: 在首次部署时插入示例数据和系统指标

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| **首次部署** | 执行 `001_initial.py` 创建完整的数据库 Schema，插入示例设备和会话数据 |
| **版本升级** | 通过 Alembic 命令应用新的迁移脚本，更新数据库结构 |
| **故障回滚** | 在升级失败时执行 downgrade 恢复之前的数据库状态 |
| **开发测试** | 使用 SQLite 降级数据库进行本地开发和单元测试 |
| **CI/CD 集成** | 在部署流水线中自动执行迁移命令 |

### 1.3 架构位置

```
v1/src/database/
├── connection.py          # 数据库连接管理（被迁移模块依赖）
├── models.py              # SQLAlchemy 模型定义（迁移的目标结构）
├── model_types.py         # 自定义数据库类型（Array 兼容性处理）
└── migrations/
    ├── env.py             # Alembic 环境配置（核心配置文件）
    ├── 001_initial.py     # 初始迁移脚本（创建所有表）
    └── script.py.mako     # 迁移脚本模板（生成新迁移）
```

---

## 2. 功能点目的

### 2.1 核心功能清单

| 功能点 | 目的 | 实现文件 |
|--------|------|----------|
| **Schema 创建** | 创建 6 张核心表：devices, sessions, csi_data, pose_detections, system_metrics, audit_logs | `001_initial.py` |
| **索引优化** | 为高频查询字段创建索引，提升查询性能 | `001_initial.py` |
| **约束保证** | 通过 CHECK 约束确保数据完整性（如状态枚举、数值范围） | `001_initial.py` |
| **触发器自动更新** | 自动更新 `updated_at` 时间戳 | `001_initial.py` |
| **初始数据** | 插入示例设备、会话、系统指标和审计日志 | `001_initial.py` |
| **离线迁移** | 支持无数据库连接的 SQL 生成模式 | `env.py` |
| **在线迁移** | 支持异步数据库连接的迁移执行 | `env.py` |
| **脚本模板** | 提供标准化的迁移脚本生成模板 | `script.py.mako` |

### 2.2 数据库表结构

#### 2.2.1 devices（设备表）
- **用途**: 存储 WiFi 路由器和传感器设备信息
- **核心字段**: mac_address（唯一）、device_type、status、coordinates（3D 位置）
- **索引**: mac_address, status, device_type
- **约束**: status ∈ ('active', 'inactive', 'maintenance', 'error')

#### 2.2.2 sessions（会话表）
- **用途**: 追踪数据收集会话
- **核心字段**: device_id（外键）、started_at/ended_at、total_frames、processed_frames
- **索引**: device_id, status, started_at
- **约束**: 帧数统计字段必须 ≥ 0

#### 2.2.3 csi_data（CSI 数据表）
- **用途**: 存储 Channel State Information 原始数据
- **核心字段**: sequence_number、timestamp_ns、amplitude（数组）、phase（数组）、rssi、snr
- **索引**: device_id, session_id, timestamp_ns, sequence_number, processing_status
- **约束**: frequency > 0, bandwidth > 0, num_subcarriers > 0
- **唯一约束**: (device_id, sequence_number, timestamp_ns)

#### 2.2.4 pose_detections（姿态检测结果表）
- **用途**: 存储 DensePose 姿态估计结果
- **核心字段**: frame_number、timestamp_ns、person_count、keypoints（JSON）、confidence 分数
- **索引**: session_id, timestamp_ns, frame_number, person_count
- **约束**: confidence ∈ [0, 1], person_count ≥ 0

#### 2.2.5 system_metrics（系统指标表）
- **用途**: 存储监控指标数据
- **核心字段**: metric_name、metric_type（counter/gauge/histogram）、value、unit
- **索引**: metric_name, metric_type, created_at, source, component

#### 2.2.6 audit_logs（审计日志表）
- **用途**: 记录系统事件和用户操作
- **核心字段**: event_type、event_name、user_id、before_state/after_state（JSON）、success
- **索引**: event_type, user_id, resource_type+resource_id, created_at, success

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 迁移执行流程

```
┌─────────────────┐
│   CLI 命令调用   │
│  db init/migrate│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  cli.py 处理    │
│  解析参数并调用  │
│  alembic 命令   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  env.py 加载    │
│  - 配置数据库URL │
│  - 导入 Models  │
│  - 设置元数据    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 判断执行模式    │
│ offline/online  │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐  ┌────────┐
│Offline │  │Online  │
│模式    │  │模式    │
│(生成SQL)│  │(直接执行)│
└────────┘  └────────┘
         │
         ▼
┌─────────────────┐
│ 执行迁移脚本     │
│ 001_initial.py  │
│ - upgrade()     │
│ - downgrade()   │
└─────────────────┘
```

#### 3.1.2 数据库初始化流程（`commands/start.py`）

```python
async def _initialize_database(settings: Settings) -> None:
    # 1. 获取 DatabaseManager 实例
    db_manager = get_database_manager(settings)
    
    # 2. 初始化连接（支持 PostgreSQL → SQLite 降级）
    await db_manager.initialize()
    
    # 3. 如果是首次启动，自动创建表结构
    # 注意：实际表创建通过 cli.py db init 显式执行
```

### 3.2 数据结构

#### 3.2.1 Alembic 配置结构（env.py）

```python
# 核心配置对象
config = context.config  # Alembic Config 对象

# 目标元数据（用于 autogenerate）
target_metadata = Base.metadata  # 从 models.py 导入

# 数据库 URL 获取逻辑
def get_database_url():
    settings = get_settings()
    return settings.get_database_url()
    # 降级 fallback: sqlite:///./data/wifi_densepose_fallback.db
```

#### 3.2.2 迁移脚本结构（001_initial.py）

```python
# 版本标识
revision = '001_initial'      # 当前版本ID
down_revision = None          # 上一个版本（None表示初始版本）
branch_labels = None          # 分支标签
depends_on = None             # 依赖的其他版本

def upgrade():
    """升级操作：创建表、索引、触发器、插入初始数据"""
    # 1. 创建 6 张表
    op.create_table('devices', ...)
    op.create_table('sessions', ...)
    # ...
    
    # 2. 创建索引
    op.create_index('idx_device_mac_address', 'devices', ['mac_address'])
    # ...
    
    # 3. 创建触发器（自动更新 updated_at）
    op.execute("CREATE TRIGGER ...")
    
    # 4. 插入初始数据
    _insert_initial_data()

def downgrade():
    """降级操作：删除触发器、删除表"""
    # 1. 删除触发器
    # 2. 删除函数
    # 3. 按依赖顺序删除表
```

### 3.3 协议与命令

#### 3.3.1 CLI 命令接口

| 命令 | 功能 | 实现位置 |
|------|------|----------|
| `wifi-densepose db init` | 初始化数据库并执行迁移 | `cli.py:207-247` |
| `wifi-densepose db migrate` | 执行数据库迁移 | `cli.py:257-271` |
| `wifi-densepose db rollback` | 回滚数据库迁移 | `cli.py:282-296` |

#### 3.3.2 Alembic 命令调用

```python
from alembic.config import Config
from alembic import command

# 加载配置
alembic_cfg = Config("alembic.ini")
alembic_cfg.set_main_option("sqlalchemy.url", database_url)

# 执行升级到最新版本
command.upgrade(alembic_cfg, "head")

# 执行降级
command.downgrade(alembic_cfg, "-1")  # 回滚1步
```

#### 3.3.3 触发器实现（PostgreSQL）

```sql
-- 创建自动更新时间戳的函数
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ language 'plpgsql';

-- 为每张表创建触发器
CREATE TRIGGER update_{table}_updated_at
    BEFORE UPDATE ON {table}
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 3.4 关键代码实现细节

#### 3.4.1 白名单验证（SQL 注入防护）

```python
# 在 001_initial.py 中，表名通过白名单验证
tables_with_updated_at = [
    'devices', 'sessions', 'csi_data', 'pose_detections', 
    'system_metrics', 'audit_logs'
]
allowed_tables = set(tables_with_updated_at)

for table in tables_with_updated_at:
    if table not in allowed_tables:  # 白名单检查
        continue
    # 使用 f-string 拼接 SQL（此时表名已验证安全）
    op.execute(sa.text(f"""
        CREATE TRIGGER update_{table}_updated_at
            BEFORE UPDATE ON {table}
            FOR EACH ROW
            EXECUTE FUNCTION update_updated_at_column();
    """))
```

#### 3.4.2 参数化查询（初始数据插入）

```python
# 使用 SQLAlchemy text() 的 bindparams 防止 SQL 注入
op.execute(
    sa.text("""
        INSERT INTO system_metrics (
            id, metric_name, metric_type, value, unit, source, component,
            description, metadata
        ) VALUES (
            gen_random_uuid(),
            :metric_name,
            :metric_type,
            :value,
            ...
        )
    """).bindparams(
        metric_name=safe_metric_name,
        metric_type=safe_metric_type,
        value=value,
        ...
    )
)
```

#### 3.4.3 异步迁移执行（env.py）

```python
async def run_async_migrations() -> None:
    """异步执行迁移"""
    configuration = config.get_section(config.config_ini_section)
    configuration["sqlalchemy.url"] = get_database_url()
    
    # 创建异步引擎
    connectable = async_engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    
    async with connectable.connect() as connection:
        # 在同步上下文中运行迁移
        await connection.run_sync(do_run_migrations)
    
    await connectable.dispose()
```

---

## 4. 关键代码路径与文件引用

### 4.1 迁移模块内部依赖

```
v1/src/database/migrations/
├── env.py
│   └── 导入: src.database.models.Base
│   └── 导入: src.config.settings.get_settings
│   └── 被调用: alembic 命令行工具
│
├── 001_initial.py
│   └── 导入: alembic.op
│   └── 导入: sqlalchemy as sa
│   └── 导入: sqlalchemy.dialects.postgresql
│   └── 引用: 所有模型表结构定义
│
└── script.py.mako
    └── 模板: 生成新迁移脚本的结构
```

### 4.2 外部调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| `v1/src/cli.py:207-247` | `command.upgrade(alembic_cfg, "head")` | db init 命令 |
| `v1/src/cli.py:266` | `command.upgrade(alembic_cfg, revision)` | db migrate 命令 |
| `v1/src/cli.py:291` | `command.downgrade(alembic_cfg, f"-{steps}")` | db rollback 命令 |
| `v1/src/commands/start.py:131-146` | `db_manager.initialize()` | 服务启动时初始化 |
| `v1/src/database/connection.py:120` | 注释说明 | 同步引擎用于迁移 |

### 4.3 被依赖方

| 被依赖模块 | 依赖关系 | 说明 |
|------------|----------|------|
| `v1/src/database/models.py` | `env.py` 导入 `Base` | 获取模型元数据 |
| `v1/src/config/settings.py` | `env.py` 导入 `get_settings` | 获取数据库配置 |
| `v1/src/database/connection.py` | 独立但相关 | 管理实际的数据库连接 |

### 4.4 关键代码行引用

| 功能 | 文件路径 | 行号 |
|------|----------|------|
| Alembic 环境配置 | `v1/src/database/migrations/env.py` | 1-109 |
| 离线迁移执行 | `v1/src/database/migrations/env.py` | 52-73 |
| 在线迁移执行 | `v1/src/database/migrations/env.py` | 76-103 |
| 数据库 URL 获取 | `v1/src/database/migrations/env.py` | 42-49 |
| 初始迁移升级函数 | `v1/src/database/migrations/001_initial.py` | 20-261 |
| 初始迁移降级函数 | `v1/src/database/migrations/001_initial.py` | 264-295 |
| 触发器创建 | `v1/src/database/migrations/001_initial.py` | 224-258 |
| 初始数据插入 | `v1/src/database/migrations/001_initial.py` | 298-413 |
| CLI db init 命令 | `v1/src/cli.py` | 207-247 |
| CLI db migrate 命令 | `v1/src/cli.py` | 257-271 |
| CLI db rollback 命令 | `v1/src/cli.py` | 282-296 |

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 依赖包 | 版本要求 | 用途 |
|--------|----------|------|
| `alembic` | >=1.13.0 | 数据库迁移框架 |
| `sqlalchemy` | >=2.0.0 | ORM 和数据库抽象 |
| `asyncpg` | >=0.29.0 | PostgreSQL 异步驱动 |
| `psycopg2-binary` | >=2.9.0 | PostgreSQL 同步驱动 |
| `aiosqlite` | (隐含) | SQLite 异步驱动 |

### 5.2 数据库兼容性

| 数据库 | 支持状态 | 说明 |
|--------|----------|------|
| PostgreSQL | ✅ 主要支持 | 完整功能，包括数组类型、触发器 |
| SQLite | ⚠️ 降级支持 | 通过 `model_types.py` 的 ArrayType 适配数组 |
| 其他 | ❓ 未测试 | 理论上 SQLAlchemy 支持的数据库可能兼容 |

### 5.3 配置交互

```python
# settings.py 中与迁移相关的配置
database_url: Optional[str] = None  # 优先使用
db_host: Optional[str] = None      # 组件方式配置
db_port: int = 5432
db_name: Optional[str] = None
db_user: Optional[str] = None
db_password: Optional[str] = None

# 降级配置
enable_database_failsafe: bool = True
sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
```

### 5.4 与 connection.py 的协作

```python
# connection.py 中的同步引擎（用于迁移）
self._sync_engine = create_engine(
    db_url,
    poolclass=QueuePool,
    pool_size=max(2, self._connection_pool_size // 2),
    # ...
)

# 说明：虽然迁移通过 Alembic 独立执行，但 connection.py 保留同步引擎
# 用于管理任务和行政操作
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高优先级风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **alembic.ini 缺失** | 代码中硬编码依赖 `alembic.ini` 文件，但仓库中不存在 | `db init` 命令会跳过迁移，仅初始化连接 |
| **无版本控制表** | 若 Alembic 版本表（alembic_version）丢失，无法追踪迁移状态 | 可能导致重复执行或跳过迁移 |
| **触发器重复创建** | downgrade 后 upgrade 可能因触发器已存在而失败 | 需要手动清理或添加 IF NOT EXISTS |

#### 6.1.2 中优先级风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **SQLite 数组兼容性** | ArrayType 在 SQLite 中使用 JSON 存储，可能丢失类型信息 | 数据类型不一致 |
| **初始数据硬编码** | 示例设备 MAC 地址和 IP 硬编码 | 生产环境需要清理 |
| **无迁移测试** | 缺少针对迁移脚本的单元测试 | 变更可能破坏现有部署 |

### 6.2 边界条件

#### 6.2.1 已处理的边界

- **空数据库**: `upgrade()` 从头创建所有表
- **降级顺序**: `downgrade()` 按外键依赖反向删除表
- **SQL 注入防护**: 表名白名单验证 + 参数化查询
- **连接失败降级**: `env.py` 中捕获异常并提供 SQLite fallback

#### 6.2.2 未处理的边界

- **并发迁移**: 无分布式锁，多实例同时启动可能冲突
- **大表迁移**: 无在线 DDL 策略，大表变更可能锁表
- **部分失败**: 迁移中途失败时，已执行的操作不会自动回滚

### 6.3 改进建议

#### 6.3.1 立即改进（高优先级）

1. **添加 alembic.ini 配置文件**
   ```ini
   [alembic]
   script_location = v1/src/database/migrations
   prepend_sys_path = .
   version_path_separator = os
   
   [post_write_hooks]
   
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

2. **修复触发器重复创建问题**
   ```python
   # 在 001_initial.py 中修改触发器创建逻辑
   op.execute(sa.text(f"""
       DROP TRIGGER IF EXISTS update_{table}_updated_at ON {table};
       CREATE TRIGGER update_{table}_updated_at
           BEFORE UPDATE ON {table}
           FOR EACH ROW
           EXECUTE FUNCTION update_updated_at_column();
   """))
   ```

3. **添加迁移状态检查命令**
   ```python
   @db.command()
   def status(ctx):
       """Show migration status."""
       from alembic.config import Config
       from alembic import command
       
       alembic_cfg = Config("alembic.ini")
       command.current(alembic_cfg)  # 显示当前版本
       command.history(alembic_cfg)  # 显示历史
   ```

#### 6.3.2 中期改进

1. **迁移测试框架**
   - 创建 `tests/unit/test_migrations.py`
   - 测试 upgrade/downgrade 的幂等性
   - 测试 SQLite 和 PostgreSQL 的兼容性

2. **在线迁移策略**
   - 对于大表，使用 `op.batch_alter_table` 减少锁表时间
   - 考虑使用 `pg-online-schema-change` 等工具

3. **迁移文档化**
   - 每个迁移脚本添加详细的变更说明
   - 记录回滚时间和影响评估

#### 6.3.3 长期改进

1. **分布式迁移锁**
   ```python
   # 使用 Redis 或数据库 advisory lock
   async with distributed_lock("db_migration"):
       command.upgrade(alembic_cfg, "head")
   ```

2. **迁移性能监控**
   - 记录每个迁移的执行时间
   - 监控长时间运行的迁移并告警

3. **自动降级测试**
   - 在 CI 中自动测试 downgrade 是否成功
   - 验证 downgrade 后数据一致性

---

## 7. 附录

### 7.1 迁移脚本执行示例

```bash
# 进入 v1 目录
cd v1

# 初始化数据库（创建表并执行迁移）
python -m src.cli db init

# 查看当前迁移版本
python -m src.cli db status

# 执行迁移到最新版本
python -m src.cli db migrate

# 回滚 1 步
python -m src.cli db rollback --steps 1

# 验证数据库连接
python -m src.cli config validate
```

### 7.2 模型与迁移对应关系

| 模型类 | 迁移表名 | 核心字段 |
|--------|----------|----------|
| `Device` | `devices` | mac_address, device_type, status, coordinates |
| `Session` | `sessions` | device_id, started_at, total_frames, processed_frames |
| `CSIData` | `csi_data` | device_id, session_id, amplitude, phase, timestamp_ns |
| `PoseDetection` | `pose_detections` | session_id, frame_number, keypoints, confidence |
| `SystemMetric` | `system_metrics` | metric_name, metric_type, value |
| `AuditLog` | `audit_logs` | event_type, user_id, before_state, after_state |

### 7.3 索引清单

| 表名 | 索引名 | 字段 | 用途 |
|------|--------|------|------|
| devices | idx_device_mac_address | mac_address | 设备查找 |
| devices | idx_device_status | status | 状态筛选 |
| devices | idx_device_type | device_type | 类型筛选 |
| sessions | idx_session_device_id | device_id | 设备会话关联 |
| sessions | idx_session_status | status | 状态筛选 |
| sessions | idx_session_started_at | started_at | 时间范围查询 |
| csi_data | idx_csi_device_id | device_id | 设备数据查询 |
| csi_data | idx_csi_session_id | session_id | 会话数据查询 |
| csi_data | idx_csi_timestamp | timestamp_ns | 时间序列查询 |
| csi_data | idx_csi_sequence | sequence_number | 序列号查询 |
| csi_data | idx_csi_processing_status | processing_status | 处理状态筛选 |
| pose_detections | idx_pose_session_id | session_id | 会话姿态查询 |
| pose_detections | idx_pose_timestamp | timestamp_ns | 时间序列查询 |
| pose_detections | idx_pose_frame | frame_number | 帧号查询 |
| pose_detections | idx_pose_person_count | person_count | 人数统计 |
| system_metrics | idx_metric_name | metric_name | 指标名称查询 |
| system_metrics | idx_metric_type | metric_type | 类型筛选 |
| system_metrics | idx_metric_created_at | created_at | 时间范围查询 |
| system_metrics | idx_metric_source | source | 来源筛选 |
| system_metrics | idx_metric_component | component | 组件筛选 |
| audit_logs | idx_audit_event_type | event_type | 事件类型筛选 |
| audit_logs | idx_audit_user_id | user_id | 用户审计查询 |
| audit_logs | idx_audit_resource | resource_type, resource_id | 资源审计查询 |
| audit_logs | idx_audit_created_at | created_at | 时间范围查询 |
| audit_logs | idx_audit_success | success | 成功状态筛选 |

---

*文档结束*
