# v1/src/database/migrations 深度研究文档

**研究范围**: `v1/src/database/migrations/` 目录及其上下文依赖  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/database/migrations/` 是 WiFi-DensePose API 项目的数据库迁移管理模块，基于 **Alembic** 框架实现。该模块负责：

- **数据库 Schema 版本控制**: 管理数据库结构的演进历史
- **跨环境一致性**: 确保开发、测试、生产环境的数据库结构一致
- **回滚支持**: 提供数据库升级(upgrade)和降级(downgrade)能力
- **初始数据注入**: 在迁移过程中插入种子数据

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| 项目初始化 | 首次部署时创建完整的数据库 Schema |
| 版本升级 | 应用新的数据库结构变更 |
| 故障回滚 | 在升级失败时恢复到之前的版本 |
| 多数据库支持 | 支持 PostgreSQL(主) 和 SQLite(降级) |

### 1.3 目录结构

```
v1/src/database/migrations/
├── env.py              # Alembic 环境配置 (109行)
├── script.py.mako      # 迁移脚本模板 (26行)
└── 001_initial.py      # 初始迁移脚本 (413行)
```

---

## 2. 功能点目的

### 2.1 核心功能

#### 2.1.1 数据库 Schema 定义 (`001_initial.py`)

初始迁移脚本定义了 6 个核心数据表：

| 表名 | 用途 | 关键字段 |
|------|------|----------|
| `devices` | WiFi 设备管理 | mac_address(唯一), status, capabilities |
| `sessions` | 数据采集会话 | device_id(外键), status, total_frames |
| `csi_data` | CSI 原始数据 | amplitude, phase, sequence_number |
| `pose_detections` | 姿态检测结果 | keypoints, bounding_boxes, confidence |
| `system_metrics` | 系统监控指标 | metric_name, value, metric_type |
| `audit_logs` | 审计日志 | event_type, user_id, before/after_state |

#### 2.1.2 自动化时间戳管理

通过 PostgreSQL 触发器实现 `updated_at` 自动更新：

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ language 'plpgsql';
```

#### 2.1.3 初始数据注入

迁移脚本包含 `_insert_initial_data()` 函数，自动插入：
- 示例设备 (Demo Router)
- 示例会话 (Demo Session)
- 系统指标初始值 (5个监控指标)
- 审计日志条目 (migration 事件)

### 2.2 环境配置功能 (`env.py`)

| 功能 | 实现 |
|------|------|
| 离线迁移 | `run_migrations_offline()` - 生成 SQL 脚本 |
| 在线迁移 | `run_migrations_online()` - 异步执行 |
| 模型元数据 | 从 `src.database.models.Base` 自动获取 |
| 数据库 URL | 从 `settings.get_database_url()` 动态获取 |

### 2.3 模板系统 (`script.py.mako`)

提供迁移脚本生成模板，包含：
- 修订版本标识 (revision, down_revision)
- 升级/降级函数骨架
- 标准导入语句

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 迁移执行流程

```
CLI Command (db init/migrate/rollback)
    ↓
alembic.config.Config 加载配置
    ↓
env.py 获取数据库 URL
    ↓
async_engine_from_config 创建引擎
    ↓
do_run_migrations() 执行迁移
    ↓
context.run_migrations() 应用变更
```

#### 3.1.2 数据库初始化流程 (`src/cli.py`)

```python
# db init 命令执行流程
1. 加载 settings
2. 初始化 DatabaseManager
3. 检测 alembic.ini 存在性
4. 执行 alembic.command.upgrade(alembic_cfg, "head")
5. 错误处理（警告但不中断）
```

### 3.2 数据结构

#### 3.2.1 迁移脚本元数据

```python
# 001_initial.py
revision = '001_initial'        # 当前版本标识
down_revision = None            # 父版本（None表示初始）
branch_labels = None            # 分支标签
depends_on = None               # 依赖的其他修订
```

#### 3.2.2 约束定义

| 表 | 约束类型 | 约束名 | 定义 |
|----|---------|--------|------|
| devices | CHECK | check_device_status | status IN ('active', 'inactive', 'maintenance', 'error') |
| sessions | CHECK | check_session_status | status IN ('active', 'completed', 'failed', 'cancelled') |
| csi_data | UNIQUE | uq_csi_device_seq_time | (device_id, sequence_number, timestamp_ns) |
| pose_detections | CHECK | check_detection_confidence_range | detection_confidence >= 0 AND <= 1 |

#### 3.2.3 索引策略

每个表都有针对性的索引设计：

```python
# devices 表索引
idx_device_mac_address  # MAC地址查询
idx_device_status       # 状态过滤
idx_device_type         # 类型过滤

# csi_data 表索引（高频写入场景）
idx_csi_device_id       # 设备数据查询
idx_csi_session_id      # 会话数据查询
idx_csi_timestamp       # 时间范围查询
idx_csi_sequence        # 序列号查询
idx_csi_processing_status # 处理状态过滤
```

### 3.3 协议与命令

#### 3.3.1 CLI 命令接口

```bash
# 数据库初始化（含迁移）
python -m src.cli db init [--url DATABASE_URL]

# 执行迁移
python -m src.cli db migrate [--revision head]

# 回滚迁移
python -m src.cli db rollback [--steps 1]
```

#### 3.3.2 Alembic 配置协议

```python
# env.py 中的配置协议
config = context.config  # Alembic Config 对象
target_metadata = Base.metadata  # SQLAlchemy 元数据

# 离线模式配置
context.configure(
    url=url,
    target_metadata=target_metadata,
    literal_binds=True,
    dialect_opts={"paramstyle": "named"},
)

# 在线模式配置
context.configure(
    connection=connection,
    target_metadata=target_metadata
)
```

### 3.4 安全实现

#### 3.4.1 SQL 注入防护

```python
# 白名单验证防止表名注入
allowed_tables = set(tables_with_updated_at)
for table in tables_with_updated_at:
    if table not in allowed_tables:
        continue
    # 仅对白名单内的表名执行 DDL
```

#### 3.4.2 参数化查询

```python
# 使用 SQLAlchemy text() + bindparams
op.execute(
    sa.text("""
        INSERT INTO system_metrics (...)
        VALUES (...)
    """).bindparams(
        metric_name=safe_metric_name,
        metric_type=safe_metric_type,
        ...
    )
)
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `v1/src/database/migrations/001_initial.py` | 413 | 初始 Schema 定义和种子数据 |
| `v1/src/database/migrations/env.py` | 109 | Alembic 环境配置 |
| `v1/src/database/migrations/script.py.mako` | 26 | 迁移脚本模板 |

### 4.2 调用方代码

| 文件 | 函数/方法 | 用途 |
|------|-----------|------|
| `v1/src/cli.py:207-247` | `db.init()` | CLI 数据库初始化命令 |
| `v1/src/cli.py:257-271` | `db.migrate()` | CLI 迁移执行命令 |
| `v1/src/cli.py:282-296` | `db.rollback()` | CLI 回滚命令 |
| `v1/src/commands/start.py:131-146` | `_initialize_database()` | 服务启动时初始化 |

### 4.3 依赖文件

| 文件 | 依赖关系 | 说明 |
|------|----------|------|
| `v1/src/database/models.py` | 被 `env.py` 导入 | SQLAlchemy 模型定义 |
| `v1/src/database/connection.py` | 被 `cli.py` 导入 | 数据库连接管理 |
| `v1/src/config/settings.py` | 被 `env.py` 导入 | 配置管理 |
| `v1/src/database/model_types.py` | 被 `models.py` 导入 | 自定义类型兼容层 |

### 4.4 关键代码片段

#### 4.4.1 迁移执行入口

```python
# v1/src/cli.py:231-243
alembic_ini_path = "alembic.ini"
if os.path.exists(alembic_ini_path):
    try:
        alembic_cfg = Config(alembic_ini_path)
        alembic_cfg.set_main_option("sqlalchemy.url", settings.get_database_url())
        command.upgrade(alembic_cfg, "head")
        logger.info("Database migrations applied successfully")
    except Exception as migration_error:
        logger.warning(f"Migration failed, but database is initialized: {migration_error}")
```

#### 4.4.2 异步迁移执行

```python
# v1/src/database/migrations/env.py:84-98
async def run_async_migrations() -> None:
    configuration = config.get_section(config.config_ini_section)
    configuration["sqlalchemy.url"] = get_database_url()
    
    connectable = async_engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)
    
    await connectable.dispose()
```

#### 4.4.3 降级函数实现

```python
# v1/src/database/migrations/001_initial.py:264-295
def downgrade():
    """Drop all tables and functions."""
    # Drop triggers first
    for table in tables_with_updated_at:
        op.execute(
            sa.text(f"DROP TRIGGER IF EXISTS update_{table}_updated_at ON {table};")
        )
    # Drop function
    op.execute("DROP FUNCTION IF EXISTS update_updated_at_column();")
    # Drop tables in reverse order
    op.drop_table('audit_logs')
    op.drop_table('system_metrics')
    op.drop_table('pose_detections')
    op.drop_table('csi_data')
    op.drop_table('sessions')
    op.drop_table('devices')
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖包 | 版本 | 用途 |
|--------|------|------|
| `alembic` | >=1.13.0 | 数据库迁移框架 |
| `sqlalchemy` | >=2.0.0 | ORM 和 SQL 工具 |
| `asyncpg` | >=0.29.0 | PostgreSQL 异步驱动 |
| `psycopg2-binary` | >=2.9.0 | PostgreSQL 同步驱动 |
| `aiosqlite` | (隐含) | SQLite 异步驱动 |

### 5.2 内部模块依赖图

```
migrations/
├── env.py
│   ├── src.database.models (Base.metadata)
│   └── src.config.settings (get_database_url)
├── 001_initial.py
│   └── alembic.op + sqlalchemy
└── script.py.mako
    └── (模板文件，无运行时依赖)
```

### 5.3 调用链

```
用户 CLI 命令
    ↓
src/cli.py
    ↓
alembic.config.Config
    ↓
src/database/migrations/env.py
    ↓
src/database/models.py (metadata)
src/config/settings.py (URL)
    ↓
数据库 (PostgreSQL/SQLite)
```

### 5.4 配置依赖

迁移模块依赖以下配置项（来自 `settings.py`）：

```python
database_url: Optional[str]
db_host: Optional[str]
db_port: int = 5432
db_name: Optional[str]
db_user: Optional[str]
db_password: Optional[str]
enable_database_failsafe: bool = True
sqlite_fallback_path: str = "./data/wifi_densepose_fallback.db"
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 配置缺失风险

**风险**: `alembic.ini` 文件不存在时迁移被跳过  
**代码位置**: `v1/src/cli.py:232-243`  
**影响**: 数据库表结构可能未创建，导致应用运行错误  
**缓解**: 应用启动时会调用 `db_manager.initialize()` 创建表

#### 6.1.2 降级数据丢失风险

**风险**: `downgrade()` 会删除所有表，导致数据完全丢失  
**代码位置**: `v1/src/database/migrations/001_initial.py:264-295`  
**影响**: 生产环境误操作将导致不可逆数据丢失  
**建议**: 生产环境禁用 downgrade 或添加额外确认机制

#### 6.1.3 并发迁移风险

**风险**: 多实例同时启动时可能并发执行迁移  
**现状**: 无分布式锁机制  
**建议**: 添加迁移锁表或使用分布式锁

### 6.2 边界情况

| 边界情况 | 行为 | 评估 |
|----------|------|------|
| PostgreSQL 不可用 | 自动降级到 SQLite | 需开启 `enable_database_failsafe` |
| 迁移脚本冲突 | Alembic 会检测并报错 | 需要手动解决 |
| 部分迁移失败 | 已执行的变更不会回滚 | 需要手动修复 |
| 空数据库 | 正常执行所有迁移 | 符合预期 |
| 已迁移数据库 | 重复执行无影响 | 幂等性良好 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **添加迁移状态检查**
   ```python
   # 建议添加
   def check_migration_status():
       """检查当前数据库是否与代码模型一致"""
       # 使用 Alembic autogenerate 检测差异
   ```

2. **生产环境保护**
   ```python
   # 在 downgrade 前添加环境检查
   if settings.is_production:
       raise RuntimeError("Downgrade is not allowed in production")
   ```

3. **迁移锁机制**
   ```python
   # 添加分布式锁防止并发迁移
   async with migration_lock:
       await run_migrations()
   ```

#### 6.3.2 中优先级

4. **完善测试覆盖**
   - 当前无专门的 migration 测试
   - 建议添加 `tests/unit/test_migrations.py`

5. **迁移日志记录**
   - 将迁移执行记录到 audit_logs 表
   - 便于审计和故障排查

6. **健康检查扩展**
   - 在 `/health` 端点添加迁移状态检查
   - 返回当前数据库版本信息

#### 6.3.3 低优先级

7. **多租户支持**
   - 当前 Schema 假设单租户
   - 如需多租户，需添加 tenant_id 字段

8. **迁移性能优化**
   - 大数据量表添加分批处理
   - 避免长时间锁表

### 6.4 技术债务

| 问题 | 位置 | 建议 |
|------|------|------|
| 硬编码 alembic.ini 路径 | `cli.py:232` | 使用配置项或自动搜索 |
| 字符串替换构建 SQL | `001_initial.py:252` | 使用 Alembic 的 `op.create_check_constraint` |
| 缺少版本号管理 | `001_initial.py` | 添加 `__version__` 到模型文件 |

---

## 7. 附录

### 7.1 相关文件清单

**核心文件**:
- `/home/sansha/Github/RuView/v1/src/database/migrations/001_initial.py`
- `/home/sansha/Github/RuView/v1/src/database/migrations/env.py`
- `/home/sansha/Github/RuView/v1/src/database/migrations/script.py.mako`

**依赖文件**:
- `/home/sansha/Github/RuView/v1/src/database/models.py`
- `/home/sansha/Github/RuView/v1/src/database/connection.py`
- `/home/sansha/Github/RuView/v1/src/database/model_types.py`
- `/home/sansha/Github/RuView/v1/src/config/settings.py`
- `/home/sansha/Github/RuView/v1/src/cli.py`
- `/home/sansha/Github/RuView/v1/src/commands/start.py`

**测试文件**:
- `/home/sansha/Github/RuView/v1/tests/integration/test_full_system_integration.py`
- `/home/sansha/Github/RuView/v1/test_application.py`

### 7.2 数据库 Schema 概览

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   devices   │◄────┤  sessions   │◄────┤  csi_data   │
└─────────────┘     └─────────────┘     └─────────────┘
                            │
                            ▼
                     ┌─────────────┐
                     │pose_detections
                     └─────────────┘

┌─────────────┐     ┌─────────────┐
system_metrics     audit_logs
└─────────────┘     └─────────────┘
```

### 7.3 执行命令参考

```bash
# 进入 v1 目录
cd /home/sansha/Github/RuView/v1

# 执行迁移
python -m src.cli db migrate

# 查看迁移状态（需安装 alembic CLI）
alembic -c alembic.ini current

# 生成新的迁移脚本（需配置 alembic.ini）
alembic -c alembic.ini revision --autogenerate -m "description"
```

---

*文档结束*
