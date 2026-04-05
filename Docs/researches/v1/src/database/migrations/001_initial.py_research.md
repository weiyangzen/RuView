# 001_initial.py 研究文档

## 场景与职责

`001_initial.py` 是 WiFi-DensePose API 项目的初始数据库迁移脚本，基于 Alembic 迁移框架实现。该文件负责创建项目所需的完整数据库 Schema，包括 6 个核心数据表、索引、约束、触发器以及初始种子数据。

**核心职责：**
1. 定义并创建所有数据库表结构（devices, sessions, csi_data, pose_detections, system_metrics, audit_logs）
2. 建立表之间的外键关系和参照完整性约束
3. 创建性能优化索引
4. 设置数据库级触发器（自动更新 updated_at 字段）
5. 插入初始演示数据（Demo Router、Demo Session、系统指标、审计日志）
6. 提供 downgrade 能力用于回滚迁移

**业务场景：**
- 新项目首次部署时初始化数据库
- 开发环境快速搭建
- 测试环境数据重置
- CI/CD 流水线中的数据库准备

---

## 功能点目的

### 1. 设备管理表（devices）

**目的：** 存储 WiFi 路由器和传感器设备信息

**核心字段：**
- `id`: UUID 主键，使用 PostgreSQL 的 `gen_random_uuid()` 生成
- `mac_address`: 设备 MAC 地址，唯一约束，格式验证
- `device_type`: 设备类型（router, sensor 等）
- `status`: 设备状态（active/inactive/maintenance/error），Check 约束
- `coordinates_x/y/z`: 3D 空间坐标，支持位置追踪
- `capabilities`: 设备能力数组（如 wifi6, csi, beamforming）
- `config`: JSON 配置存储，灵活扩展

### 2. 会话表（sessions）

**目的：** 跟踪数据采集会话的生命周期

**核心字段：**
- `device_id`: 外键关联 devices 表
- `started_at/ended_at`: 会话起止时间
- `duration_seconds`: 会话持续时间
- `status`: 会话状态（active/completed/failed/cancelled）
- `total_frames/processed_frames/error_count`: 帧处理统计

### 3. CSI 数据表（csi_data）

**目的：** 存储 Channel State Information（信道状态信息）原始数据

**核心字段：**
- `sequence_number`: 数据包序列号，用于排序和去重
- `timestamp_ns`: 纳秒级时间戳，高精度时序分析
- `amplitude/phase`: CSI 幅度和相位数据数组
- `frequency/bandwidth`: 频率和带宽（MHz）
- `rssi/snr/noise_floor`: 信号质量指标
- `tx_antenna/rx_antenna`: 天线配置
- `num_subcarriers`: 子载波数量
- `processing_status`: 处理状态（pending/processing/completed/failed）
- `quality_score/is_valid`: 数据质量评估

**唯一约束：** `uq_csi_device_seq_time` - 确保同一设备同一时间戳只有一个 CSI 记录

### 4. 姿态检测结果表（pose_detections）

**目的：** 存储 DensePose 姿态估计结果

**核心字段：**
- `frame_number/timestamp_ns`: 帧编号和时间戳
- `session_id`: 外键关联 sessions 表
- `person_count`: 检测到的人数
- `keypoints`: JSON 格式关键点数据（人体骨骼关键点）
- `bounding_boxes`: JSON 格式边界框
- `detection_confidence/pose_confidence/overall_confidence`: 多级置信度评分（0-1 范围）
- `processing_time_ms`: 处理耗时
- `model_version/algorithm`: 模型版本和算法标识

### 5. 系统指标表（system_metrics）

**目的：** 存储运行时监控指标

**核心字段：**
- `metric_name/metric_type`: 指标名称和类型（counter/gauge/histogram）
- `value/unit`: 指标值和单位
- `labels/tags`: 标签和分类
- `source/component`: 指标来源和组件

### 6. 审计日志表（audit_logs）

**目的：** 记录系统事件和用户操作

**核心字段：**
- `event_type/event_name`: 事件类型和名称
- `user_id/session_id`: 用户和会话标识
- `ip_address/user_agent`: 客户端信息
- `resource_type/resource_id`: 被操作资源
- `before_state/after_state/changes`: 状态变更追踪
- `success/error_message`: 操作结果

---

## 具体技术实现

### 1. 数据库方言与类型

```python
from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql
```

**PostgreSQL 特定类型使用：**
- `postgresql.UUID(as_uuid=True)`: UUID 主键
- `postgresql.ARRAY(sa.String())`: PostgreSQL 原生数组类型
- `postgresql.ARRAY(sa.Float())`: 浮点数数组（用于 CSI 数据）

### 2. 升级流程（upgrade 函数）

**执行顺序：**
1. 创建 devices 表（无依赖）
2. 创建 sessions 表（依赖 devices）
3. 创建 csi_data 表（依赖 devices, sessions）
4. 创建 pose_detections 表（依赖 sessions）
5. 创建 system_metrics 表（无依赖）
6. 创建 audit_logs 表（无依赖）
7. 创建触发器函数和触发器
8. 插入初始数据

**索引策略：**
```python
# 设备表索引
op.create_index('idx_device_mac_address', 'devices', ['mac_address'])
op.create_index('idx_device_status', 'devices', ['status'])
op.create_index('idx_device_type', 'devices', ['device_type'])

# CSI 数据表索引（高频查询优化）
op.create_index('idx_csi_device_id', 'csi_data', ['device_id'])
op.create_index('idx_csi_session_id', 'csi_data', ['session_id'])
op.create_index('idx_csi_timestamp', 'csi_data', ['timestamp_ns'])
op.create_index('idx_csi_sequence', 'csi_data', ['sequence_number'])
op.create_index('idx_csi_processing_status', 'csi_data', ['processing_status'])
```

### 3. 触发器实现

**自动更新时间戳：**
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
```

**白名单验证防止 SQL 注入：**
```python
tables_with_updated_at = ['devices', 'sessions', 'csi_data', 'pose_detections', 'system_metrics', 'audit_logs']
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

### 4. 降级流程（downgrade 函数）

**执行顺序（与升级相反）：**
1. 删除所有触发器
2. 删除触发器函数
3. 按依赖顺序删除表（先删子表，后删父表）

```python
# 删除顺序：audit_logs -> system_metrics -> pose_detections -> csi_data -> sessions -> devices
op.drop_table('audit_logs')
op.drop_table('system_metrics')
op.drop_table('pose_detections')
op.drop_table('csi_data')
op.drop_table('sessions')
op.drop_table('devices')
```

### 5. 初始数据插入

**Demo Router 设备：**
```python
op.execute("""
    INSERT INTO devices (
        id, name, device_type, mac_address, ip_address, status,
        firmware_version, hardware_version, location_name, room_id,
        coordinates_x, coordinates_y, coordinates_z,
        config, capabilities, description, tags
    ) VALUES (
        gen_random_uuid(),
        'Demo Router',
        'router',
        '00:11:22:33:44:55',
        '192.168.1.1',
        'active',
        '1.0.0',
        'v1.0',
        'Living Room',
        'room_001',
        0.0, 0.0, 2.5,
        '{"channel": 6, "power": 20, "bandwidth": 80}',
        ARRAY['wifi6', 'csi', 'beamforming'],
        'Demo WiFi router for testing',
        ARRAY['demo', 'testing']
    );
""")
```

**系统指标初始化（使用参数化查询防注入）：**
```python
metrics_data = [
    ('system_startup', 'counter', 1.0, 'count', 'system', 'application'),
    ('database_connections', 'gauge', 0.0, 'count', 'database', 'postgresql'),
    ('api_requests_total', 'counter', 0.0, 'count', 'api', 'http'),
    ('memory_usage', 'gauge', 0.0, 'bytes', 'system', 'memory'),
    ('cpu_usage', 'gauge', 0.0, 'percent', 'system', 'cpu'),
]

for metric_name, metric_type, value, unit, source, component in metrics_data:
    # 字符串转义防注入
    safe_metric_name = metric_name.replace("'", "''")
    # 使用 SQLAlchemy text() 和 bindparams 参数化
    op.execute(sa.text("...").bindparams(...))
```

---

## 关键代码路径与文件引用

### 直接依赖

| 文件路径 | 依赖类型 | 说明 |
|---------|---------|------|
| `alembic` | 第三方库 | 数据库迁移框架 |
| `sqlalchemy` | 第三方库 | ORM 和 SQL 工具 |
| `sqlalchemy.dialects.postgresql` | 第三方库 | PostgreSQL 特定类型 |

### 被调用方

| 文件路径 | 调用方式 | 说明 |
|---------|---------|------|
| `v1/src/cli.py` | `alembic.config.Config` + `command.upgrade()` | CLI 数据库初始化命令 |
| `v1/src/commands/start.py` | 间接调用 | 服务启动时初始化数据库 |
| `v1/setup.py` | 依赖声明 | 安装时依赖 alembic>=1.13.0 |

### 相关模型定义

| 文件路径 | 关联关系 | 说明 |
|---------|---------|------|
| `v1/src/database/models.py` | Schema 定义源 | SQLAlchemy 模型类，迁移基于此生成 |
| `v1/src/database/model_types.py` | 类型辅助 | 数组类型兼容性处理 |
| `v1/src/database/connection.py` | 连接管理 | 数据库连接池和会话管理 |

### 迁移配置

| 文件路径 | 用途 | 说明 |
|---------|------|------|
| `v1/src/database/migrations/env.py` | Alembic 环境配置 | 配置数据库连接和元数据 |
| `v1/src/database/migrations/script.py.mako` | 迁移脚本模板 | 生成新迁移文件的模板 |

---

## 依赖与外部交互

### 1. Alembic 框架集成

**版本标识：**
```python
revision = '001_initial'
down_revision = None  # 初始迁移，无父版本
branch_labels = None
depends_on = None
```

**函数契约：**
- `upgrade()`: 执行升级操作，创建所有表结构
- `downgrade()`: 执行降级操作，删除所有表

### 2. 数据库方言兼容性

**PostgreSQL 特定功能：**
- `gen_random_uuid()`: 生成 UUID
- `ARRAY` 类型：原生数组支持
- `plpgsql`: 触发器函数语言
- `now()`: 当前时间戳

**降级兼容性考虑：**
- 如果迁移到 SQLite，ARRAY 类型需要特殊处理（参见 `model_types.py` 的 `ArrayType`）
- 触发器是 PostgreSQL 特有，SQLite 不支持

### 3. 配置依赖

**运行时配置（通过 env.py）：**
```python
from src.config.settings import get_settings
# 获取数据库连接 URL
settings.get_database_url()
```

**环境变量：**
- `DATABASE_URL`: 数据库连接字符串
- `DB_HOST/DB_PORT/DB_NAME/DB_USER/DB_PASSWORD`: 分体式配置

---

## 风险、边界与改进建议

### 1. 已知风险

**风险 1：SQL 注入可能性**
- **位置：** 触发器创建循环中的 f-string 格式化
- **现状：** 虽有白名单验证，但仍使用 f-string 拼接 SQL
- **建议：** 完全避免动态 SQL，或改用存储过程

**风险 2：硬编码初始数据**
- **位置：** `_insert_initial_data()` 函数
- **问题：** MAC 地址 `00:11:22:33:44:55` 和 IP `192.168.1.1` 硬编码
- **建议：** 通过环境变量或配置文件注入初始数据

**风险 3：PostgreSQL 强依赖**
- **问题：** 大量使用 PostgreSQL 特有类型和函数
- **影响：** 无法直接迁移到 MySQL 或 SQLite
- **建议：** 使用 SQLAlchemy 通用类型，通过 `model_types.py` 的兼容层处理差异

**风险 4：触发器与 SQLite 不兼容**
- **问题：** `update_updated_at_column` 触发器使用 plpgsql
- **影响：** SQLite 回退模式无法自动更新时间戳
- **建议：** 在应用层处理 updated_at 更新，或针对 SQLite 使用不同机制

### 2. 边界情况

**边界 1：降级数据丢失**
- `downgrade()` 会无条件删除所有表
- 生产环境执行 downgrade 将导致数据丢失
- **缓解：** 添加确认提示或备份检查

**边界 2：并发迁移**
- Alembic 默认无分布式锁
- 多实例同时启动可能导致重复迁移
- **缓解：** 使用 `alembic lock` 或应用层协调

**边界 3：大表索引创建**
- 生产环境已有数据时创建索引可能阻塞
- **建议：** 使用 `CONCURRENTLY` 选项（PostgreSQL）

### 3. 改进建议

**建议 1：分阶段迁移**
```python
# 将大迁移拆分为多个小迁移
# 001_create_devices.py
# 002_create_sessions.py
# 003_create_csi_data.py
# ...
```

**建议 2：数据迁移分离**
- 将 `_insert_initial_data()` 移到独立的 data migration
- 参考 Django 的 `RunPython` 模式

**建议 3：添加迁移测试**
```python
# test_migration.py
def test_upgrade_downgrade():
    # 测试升级
    upgrade()
    # 验证表存在
    # 测试降级
    downgrade()
    # 验证表已删除
```

**建议 4：Schema 版本检查**
```python
# 在应用启动时验证 Schema 版本
from alembic.runtime import migration
from alembic.script import ScriptDirectory

def check_schema_version():
    # 验证当前数据库 Schema 与代码期望一致
    pass
```

**建议 5：索引优化**
- 根据实际查询模式调整索引
- 考虑部分索引（如 `WHERE is_valid = true`）
- 添加复合索引覆盖常见查询

### 4. 监控与运维

**建议添加的监控指标：**
- 迁移执行时间
- 迁移失败率
- Schema 版本分布（多实例环境）

**运维检查清单：**
- [ ] 迁移前备份数据库
- [ ] 验证迁移脚本在测试环境通过
- [ ] 检查磁盘空间（索引创建需要额外空间）
- [ ] 监控迁移期间的锁等待
- [ ] 验证降级脚本可用性
