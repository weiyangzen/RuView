# 001_initial.py 研究文档

## 场景与职责

`001_initial.py` 是 WiFi-DensePose API 项目的**初始数据库迁移脚本**，基于 Alembic 迁移框架实现。该文件负责：

1. **数据库 Schema 初始化**：创建项目所需的全部核心数据表
2. **Schema 版本管理**：作为迁移链的起点（`down_revision = None`），为后续增量迁移奠定基础
3. **约束与索引定义**：建立数据完整性约束和查询优化索引
4. **初始数据填充**：插入演示设备和会话数据，以及系统指标和审计日志的初始记录
5. **自动化触发器**：实现 `updated_at` 字段的自动更新机制

该迁移文件在以下场景被调用：
- 新环境首次部署时执行 `alembic upgrade head` 或 `cli db init`
- 开发环境数据库重建
- 测试环境初始化
- CI/CD 流水线中的数据库准备阶段

---

## 功能点目的

### 1. 核心数据表创建（6个表）

| 表名 | 业务目的 | 关键特征 |
|------|----------|----------|
| `devices` | WiFi 设备（路由器/传感器）管理 | MAC 地址唯一约束、3D 坐标支持、能力标签数组 |
| `sessions` | 数据采集会话追踪 | 外键关联设备、帧处理统计、会话生命周期管理 |
| `csi_data` | CSI（信道状态信息）原始数据存储 | 纳秒级时间戳、振幅/相位数组、处理状态机 |
| `pose_detections` | 人体姿态检测结果 | 关键点 JSON、置信度评分、处理性能指标 |
| `system_metrics` | 系统监控指标 | 指标类型分类（counter/gauge/histogram）、标签系统 |
| `audit_logs` | 审计日志追踪 | 状态变更前后快照、用户行为追踪、合规支持 |

### 2. 索引策略

每个表都配置了针对性索引以优化查询性能：
- **devices**: `mac_address`, `status`, `device_type` - 支持设备查找和状态筛选
- **sessions**: `device_id`, `status`, `started_at` - 支持会话查询和时间范围筛选
- **csi_data**: `device_id`, `session_id`, `timestamp_ns`, `sequence_number`, `processing_status` - 支持时间序列数据查询和处理状态跟踪
- **pose_detections**: `session_id`, `timestamp_ns`, `frame_number`, `person_count` - 支持视频帧查询和人员统计
- **system_metrics**: `metric_name`, `metric_type`, `created_at`, `source`, `component` - 支持指标聚合和来源分析
- **audit_logs**: `event_type`, `user_id`, `(resource_type, resource_id)`, `created_at`, `success` - 支持审计查询和合规报告

### 3. 数据完整性约束

**Check 约束**确保业务规则：
- 状态枚举约束：`status IN ('active', 'inactive', ...)`
- 数值范围约束：`confidence >= 0 AND confidence <= 1`
- 正数约束：`total_frames >= 0`, `frequency > 0`
- 唯一性约束：`(device_id, sequence_number, timestamp_ns)` 防止 CSI 数据重复

### 4. 自动化机制

**updated_at 触发器**：
```sql
CREATE TRIGGER update_{table}_updated_at
    BEFORE UPDATE ON {table}
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

该触发器确保所有表的 `updated_at` 字段在记录更新时自动刷新为当前时间。

### 5. 初始数据种子

- **演示设备**: `Demo Router` (MAC: 00:11:22:33:44:55)，包含完整配置示例
- **演示会话**: 关联到演示设备，展示会话数据结构
- **系统指标**: 5 类基础指标（系统启动计数、数据库连接数、API 请求数、内存/CPU 使用率）
- **审计记录**: 记录迁移本身作为系统事件

---

## 具体技术实现

### 关键流程

#### 1. Upgrade 流程（升级/初始化）

```
upgrade()
├── 创建 devices 表
│   ├── 定义列（UUID 主键、时间戳、设备信息、坐标、配置 JSON）
│   ├── 创建索引（mac_address, status, device_type）
│   └── 添加约束（状态枚举、MAC 唯一性）
├── 创建 sessions 表
│   ├── 定义列（含外键 device_id）
│   ├── 创建索引
│   └── 添加约束（状态枚举、正数约束）
├── 创建 csi_data 表
│   ├── 定义列（含外键 device_id, session_id）
│   ├── 创建索引（含时间戳和序列号）
│   └── 添加约束（含复合唯一约束）
├── 创建 pose_detections 表
│   ├── 定义列（含外键 session_id）
│   ├── 创建索引
│   └── 添加约束（置信度范围 0-1）
├── 创建 system_metrics 表
│   ├── 定义列
│   └── 创建索引
├── 创建 audit_logs 表
│   ├── 定义列
│   └── 创建索引
├── 创建触发器函数 update_updated_at_column()
├── 为 6 个表添加 updated_at 触发器（带白名单验证）
└── 调用 _insert_initial_data() 插入种子数据
```

#### 2. Downgrade 流程（回滚）

```
downgrade()
├── 按相反顺序删除触发器（6 个表）
├── 删除触发器函数
└── 按依赖顺序删除表（先删子表）
    ├── audit_logs
    ├── system_metrics
    ├── pose_detections
    ├── csi_data
    ├── sessions
    └── devices
```

### 数据结构

#### devices 表结构
```python
{
    'id': UUID (主键),
    'created_at': DateTime (服务器默认 now()),
    'updated_at': DateTime (触发器自动更新),
    'name': String(255),
    'device_type': String(50),  # router, sensor, etc.
    'mac_address': String(17),  # 唯一约束
    'ip_address': String(45),   # 支持 IPv6
    'status': String(20),       # active/inactive/maintenance/error
    'firmware_version': String(50),
    'hardware_version': String(50),
    'location_name': String(255),
    'room_id': String(100),
    'coordinates_x/y/z': Float,  # 3D 定位
    'config': JSON,              # 灵活配置存储
    'capabilities': ARRAY(String),  # 能力标签
    'description': Text,
    'tags': ARRAY(String)
}
```

#### csi_data 表结构（核心业务表）
```python
{
    'id': UUID (主键),
    'sequence_number': Integer,     # 数据包序列号
    'timestamp_ns': BigInteger,     # 纳秒级时间戳
    'device_id': UUID (外键 → devices),
    'session_id': UUID (外键 → sessions, 可选),
    'amplitude': ARRAY(Float),      # 振幅数据（子载波级别）
    'phase': ARRAY(Float),          # 相位数据
    'frequency': Float,             # MHz
    'bandwidth': Float,             # MHz
    'rssi': Float,                  # dBm
    'snr': Float,                   # dB
    'noise_floor': Float,           # dBm
    'tx_antenna': Integer,
    'rx_antenna': Integer,
    'num_subcarriers': Integer,
    'processing_status': String,    # pending/processing/completed/failed
    'processed_at': DateTime,
    'quality_score': Float,
    'is_valid': Boolean,
    'metadata': JSON
}
```

### 安全实现

#### SQL 注入防护

**白名单验证模式**：
```python
# 表名白名单验证
allowed_tables = set(tables_with_updated_at)
for table in tables_with_updated_at:
    if table not in allowed_tables:
        continue
    # 只有白名单中的表名才会被用于 SQL 构建
    op.execute(sa.text(f"CREATE TRIGGER ... ON {table} ..."))
```

**参数化查询**：
```python
# 使用 SQLAlchemy text() 配合 bindparams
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

**字符串转义**：
```python
# 单引号转义防止注入
safe_metric_name = metric_name.replace("'", "''")
```

---

## 关键代码路径与文件引用

### 文件引用关系

```
001_initial.py
├── 被调用方
│   ├── alembic.ini (配置迁移环境)
│   ├── v1/src/database/migrations/env.py (迁移执行环境)
│   └── v1/src/cli.py:db init/migrate/rollback (CLI 命令)
├── 依赖的模型定义
│   └── v1/src/database/models.py (SQLAlchemy ORM 模型)
├── 依赖的类型系统
│   └── v1/src/database/model_types.py (数组类型兼容层)
├── 依赖的配置
│   └── v1/src/config/settings.py (数据库连接配置)
└── 模板文件
    └── v1/src/database/migrations/script.py.mako (迁移生成模板)
```

### 调用路径

#### CLI 初始化路径
```
cli.py:db init
├── get_database_manager(settings)
│   └── db_manager.initialize()
└── alembic.config.Config("alembic.ini")
    └── alembic.command.upgrade(cfg, "head")
        └── env.py:run_migrations_online()
            └── 001_initial.py:upgrade()
```

#### 应用启动路径
```
start.py:start_command
├── _initialize_database(settings)
│   └── db_manager.initialize()
│       └── 自动建表（如使用 SQLAlchemy create_all）
└── 背景任务启动
```

### 关键代码段

**表创建示例**（devices）：
```python
op.create_table(
    'devices',
    sa.Column('id', postgresql.UUID(as_uuid=True), nullable=False),
    sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
    # ... 其他列
    sa.CheckConstraint("status IN ('active', 'inactive', 'maintenance', 'error')", name='check_device_status'),
    sa.PrimaryKeyConstraint('id'),
    sa.UniqueConstraint('mac_address')
)
```

**复合唯一约束**（csi_data）：
```python
sa.UniqueConstraint('device_id', 'sequence_number', 'timestamp_ns', name='uq_csi_device_seq_time')
```

**触发器创建**（带白名单）：
```python
op.execute("""
    CREATE OR REPLACE FUNCTION update_updated_at_column()
    RETURNS TRIGGER AS $$
    BEGIN
        NEW.updated_at = now();
        RETURN NEW;
    END;
    $$ language 'plpgsql';
""")

# 白名单保护
allowed_tables = set(tables_with_updated_at)
for table in tables_with_updated_at:
    if table not in allowed_tables:
        continue
    op.execute(sa.text(f"""
        CREATE TRIGGER update_{table}_updated_at
            BEFORE UPDATE ON {table}
            FOR EACH ROW
            EXECUTE FUNCTION update_updated_at_column();
    """))
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 用途 | 版本要求 |
|------|------|----------|
| `alembic` | 数据库迁移框架 | >=1.12.0 |
| `sqlalchemy` | SQL 工具包和 ORM | >=2.0.0 |
| `postgresql` | 目标数据库（主要） | >=13 |
| `psycopg2` / `asyncpg` | PostgreSQL 驱动 | - |

### 数据库方言特性

**PostgreSQL 特有类型**：
- `postgresql.UUID(as_uuid=True)` - 原生 UUID 支持
- `postgresql.ARRAY(sa.String())` - 数组类型
- `sa.text('now()')` - 服务器端时间戳
- `gen_random_uuid()` - PostgreSQL 13+ 内置 UUID 生成

**SQLite 兼容性**：
- 通过 `model_types.py` 的 `ArrayType` 实现数组类型的跨数据库兼容
- 在 SQLite 环境下，数组会被序列化为 JSON

### 配置依赖

迁移脚本依赖以下配置（来自 `settings.py`）：
```python
# 数据库连接
database_url: Optional[str]
db_host, db_port, db_name, db_user, db_password: 连接参数

# 失败安全
enable_database_failsafe: bool
sqlite_fallback_path: str
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 数据类型兼容性风险
**风险**：`postgresql.ARRAY` 类型在 SQLite 中不可用
- **影响**：如果迁移在 SQLite 上运行，数组类型会失败
- **缓解**：项目通过 `model_types.py` 的 `ArrayType` 提供兼容层，但迁移脚本直接使用 `postgresql.ARRAY`
- **建议**：考虑在迁移中也使用兼容类型，或明确禁止 SQLite 作为迁移目标

#### 2. 初始数据硬编码
**风险**：演示设备 MAC 地址和 IP 硬编码
```python
mac_address='00:11:22:33:44:55'
ip_address='192.168.1.1'
```
- **影响**：可能与真实网络环境冲突
- **建议**：使用环境变量或配置注入演示数据

#### 3. 触发器函数重复创建
**风险**：`update_updated_at_column()` 函数在每次升级时都被重新创建
- **影响**：无功能影响，但增加了不必要的 DDL 操作
- **建议**：使用 `CREATE OR REPLACE` 是正确做法，但可考虑条件创建

#### 4. 外键约束顺序依赖
**风险**：`downgrade()` 中表删除顺序必须严格遵循外键依赖
- **影响**：顺序错误会导致外键约束违反错误
- **缓解**：当前实现已按正确顺序排列
- **建议**：添加注释说明依赖关系，或考虑使用 `CASCADE`

### 边界条件

#### 1. 大规模数据迁移
- **边界**：初始数据插入使用简单 `INSERT`，无批量优化
- **影响**：如果初始数据量增大，可能导致性能问题
- **建议**：对于大量种子数据，考虑使用 `COPY` 或分批插入

#### 2. 并发执行
- **边界**：迁移脚本未考虑并发执行场景
- **影响**：如果多个实例同时运行迁移，可能出现竞争条件
- **建议**：使用 Alembic 的锁定机制或外部协调

#### 3. 版本回滚限制
- **边界**：`downgrade()` 会删除所有数据
- **影响**：生产环境回滚将导致数据丢失
- **建议**：添加警告日志，或实现数据备份机制

### 改进建议

#### 高优先级

1. **添加迁移幂等性检查**
```python
def upgrade():
    # 检查表是否已存在
    if not op.get_bind().has_table('devices'):
        op.create_table('devices', ...)
```

2. **分离种子数据**
将 `_insert_initial_data()` 移至独立的种子脚本，避免生产环境插入测试数据：
```python
# 添加环境检查
if os.getenv('ENVIRONMENT') == 'development':
    _insert_initial_data()
```

3. **增强日志记录**
```python
import logging
logger = logging.getLogger('alembic.env')

def upgrade():
    logger.info("Creating devices table...")
    # ...
    logger.info("Devices table created successfully")
```

#### 中优先级

4. **索引命名规范化**
当前索引命名混合使用 `idx_` 和 `ix_` 前缀，建议统一：
```python
# 建议统一为 idx_{table}_{column}
op.create_index('idx_devices_mac_address', 'devices', ['mac_address'])
```

5. **添加表注释**
为表和列添加数据库注释，便于 DBA 理解：
```python
op.create_table(
    'csi_data',
    sa.Column('id', postgresql.UUID(as_uuid=True), nullable=False, comment='唯一标识符'),
    # ...
    comment='CSI 信道状态信息数据表'
)
```

#### 低优先级

6. **分区支持准备**
对于 `csi_data` 等时间序列表，可添加分区准备：
```python
# 为未来分区做准备
sa.Column('created_date', sa.Date, nullable=False, server_default=sa.text('CURRENT_DATE'))
```

7. **迁移测试自动化**
建议添加迁移测试：
```python
# tests/test_migrations.py
def test_upgrade_downgrade():
    # 测试升级
    alembic.command.upgrade(alembic_cfg, "head")
    # 验证表存在
    # 测试降级
    alembic.command.downgrade(alembic_cfg, "base")
    # 验证表已删除
```

### 监控与运维建议

1. **迁移执行监控**
```python
# 在 env.py 中添加
import time
start_time = time.time()
context.run_migrations()
duration = time.time() - start_time
logger.info(f"Migration completed in {duration:.2f}s")
```

2. **迁移版本追踪**
确保 `alembic_version` 表被监控，以便追踪部署状态。

3. **备份策略**
在生产环境执行迁移前，强制要求数据库备份：
```python
def upgrade():
    if os.getenv('REQUIRE_BACKUP'):
        confirm_backup()
    # ... 迁移逻辑
```
