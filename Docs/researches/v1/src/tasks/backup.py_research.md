# backup.py 深度研究文档

## 1. 场景与职责

### 1.1 定位
`backup.py` 是 WiFi-DensePose API 的**数据备份任务模块**，负责系统数据的定期备份与归档。作为后台任务的核心组件之一，它与 `cleanup.py`（清理任务）和 `monitoring.py`（监控任务）共同构成系统的维护任务体系。

### 1.2 核心职责
- **数据库备份**：使用 `pg_dump` 执行 PostgreSQL 数据库的完整备份
- **配置备份**：备份应用程序配置文件和运行时设置
- **数据导出**：将关键业务数据导出为 JSON 格式（支持选择性导出）
- **日志备份**：归档应用程序日志文件
- **备份生命周期管理**：自动清理过期备份文件，管理存储空间

### 1.3 业务价值
- **灾难恢复**：在数据丢失或系统故障时提供恢复点
- **合规审计**：保留历史数据以满足审计要求
- **数据迁移**：支持数据导出以便迁移到其他环境
- **配置版本控制**：跟踪配置变更历史

---

## 2. 功能点目的

### 2.1 备份类型对比

| 备份类型 | 类名 | 目的 | 输出格式 | 保留策略 |
|---------|------|------|---------|---------|
| 数据库全量备份 | `DatabaseBackup` | 完整数据库快照，用于灾难恢复 | `.sql.gz` (pg_dump custom format) | `database_backup_retention_days` |
| 配置备份 | `ConfigurationBackup` | 备份配置文件和运行时设置 | `.tar.gz` | `config_backup_retention_days` |
| 数据导出 | `DataExportBackup` | 导出业务数据用于分析/迁移 | `.json.gz` | `data_export_retention_days` |
| 日志备份 | `LogsBackup` | 归档日志文件 | `.tar.gz` | `logs_backup_retention_days` |

### 2.2 各功能点详细说明

#### 2.2.1 DatabaseBackup（数据库全量备份）
- **目的**：创建数据库的完整时间点快照
- **技术选型**：使用 PostgreSQL 官方工具 `pg_dump`，支持自定义格式和压缩
- **安全考虑**：通过环境变量 `PGPASSWORD` 传递密码，避免命令行暴露
- **连接方式**：支持完整 URL 或分项配置（host/port/user/password）

#### 2.2.2 ConfigurationBackup（配置备份）
- **目的**：捕获系统配置状态，支持快速恢复环境
- **备份内容**：
  - 源代码配置文件：`src/config/settings.py`
  - 环境变量文件：`.env`
  - 项目配置：`pyproject.toml`
  - 部署配置：`docker-compose.yml`, `Dockerfile`
  - 运行时设置快照：数据库、Redis、监控配置等（脱敏后）

#### 2.2.3 DataExportBackup（数据导出备份）
- **目的**：提供结构化的业务数据导出，支持数据分析和迁移
- **导出范围**：
  - 设备表（全量）
  - 会话表（全量）
  - CSI 数据（最近 7 天）
  - 姿态检测结果（最近 7 天）
- **格式**：JSON，支持 `to_dict()` 方法或反射式序列化

#### 2.2.4 LogsBackup（日志备份）
- **目的**：归档日志文件，支持离线分析和审计
- **实现**：使用 `tar` 命令打包日志目录

---

## 3. 具体技术实现

### 3.1 类层次结构

```
BackupTask (抽象基类)
├── DatabaseBackup
├── ConfigurationBackup
├── DataExportBackup
└── LogsBackup

BackupManager (任务管理器)
```

### 3.2 核心数据结构与状态

#### 3.2.1 BackupTask 基类状态
```python
{
    "name": str,                    # 任务名称
    "enabled": bool,                # 是否启用
    "last_run": datetime | None,    # 上次运行时间
    "run_count": int,               # 运行次数
    "error_count": int,             # 错误次数
    "backup_dir": Path              # 备份存储目录
}
```

#### 3.2.2 执行结果结构
```python
{
    "task": str,                    # 任务名称
    "status": "success" | "error",  # 执行状态
    "start_time": str (ISO8601),    # 开始时间
    "duration_ms": float,           # 执行耗时
    "backup_file": str,             # 备份文件名
    "backup_path": str,             # 完整路径
    "backup_size_mb": float,        # 备份大小
    # 任务特定字段...
}
```

### 3.3 关键流程

#### 3.3.1 备份执行流程
```
run(session)
├── 记录开始时间
├── 调用 execute_backup(session) [子类实现]
├── 更新统计信息 (last_run, run_count)
├── 记录成功日志
└── 返回结果字典
    └── 异常处理：记录错误，增加 error_count
```

#### 3.3.2 数据库备份流程
```
DatabaseBackup.execute_backup()
├── 生成备份文件名 (timestamp-based)
├── 构建 pg_dump 命令
│   ├── 基础参数：--verbose, --no-password, --format=custom, --compress=9
│   └── 连接参数：URL 或 host/port/user/dbname
├── 设置环境变量 PGPASSWORD
├── 执行异步子进程
├── 检查返回码
├── 计算文件大小
├── 清理旧备份
└── 返回结果
```

#### 3.3.3 配置备份流程
```
ConfigurationBackup.execute_backup()
├── 创建临时目录
├── 复制配置文件
├── 生成 settings_dump.json（脱敏配置）
├── 执行 tar -czf 打包
├── 清理临时目录
├── 清理旧备份
└── 返回结果
```

#### 3.3.4 数据导出流程
```
DataExportBackup.execute_backup()
├── 查询设备表 → 序列化为 dict
├── 查询会话表 → 序列化为 dict
├── 查询最近 7 天 CSI 数据 → 序列化为 dict
├── 查询最近 7 天姿态检测 → 序列化为 dict
├── 写入 gzip 压缩的 JSON
├── 清理旧备份
└── 返回结果
```

### 3.4 关键代码路径

#### 3.4.1 文件命名生成（行 92-95）
```python
def _get_backup_filename(self, prefix: str, extension: str = ".gz") -> str:
    timestamp = datetime.utcnow().strftime("%Y%m%d_%H%M%S")
    return f"{prefix}_{timestamp}{extension}"
```
- 使用 UTC 时间戳确保全局一致性
- 格式：`{prefix}_YYYYMMDD_HHMMSS.{ext}`

#### 3.4.2 旧备份清理（行 103-116）
```python
def _cleanup_old_backups(self, pattern: str, retention_days: int):
    if retention_days <= 0:
        return
    cutoff_date = datetime.utcnow() - timedelta(days=retention_days)
    for backup_file in self.backup_dir.glob(pattern):
        if backup_file.stat().st_mtime < cutoff_date.timestamp():
            try:
                backup_file.unlink()
            except Exception as e:
                logger.warning(f"Failed to delete old backup {backup_file}: {e}")
```
- 基于文件修改时间判断
- 静默处理删除失败，避免中断备份流程

#### 3.4.3 数据序列化（行 345-374）
```python
async def _export_query_data(self, session, query, table_name: str):
    result = await session.execute(query)
    records = result.scalars().all()
    exported_records = []
    for record in records:
        if hasattr(record, 'to_dict'):
            exported_records.append(record.to_dict())
        else:
            # 反射式序列化
            record_dict = {}
            for column in record.__table__.columns:
                value = getattr(record, column.name)
                if isinstance(value, datetime):
                    value = value.isoformat()
                record_dict[column.name] = value
            exported_records.append(record_dict)
```
- 优先使用模型的 `to_dict()` 方法
- 回退到 SQLAlchemy 反射获取列值
- 自动处理 datetime 序列化

### 3.5 协议与命令

#### 3.5.1 pg_dump 命令参数
```bash
pg_dump \
    --verbose \
    --no-password \
    --format=custom \
    --compress=9 \
    --file {backup_path} \
    {connection_string}
```

#### 3.5.2 tar 命令参数
```bash
tar -czf {backup_path} -C {source_dir} .
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|---------|------|------|
| Settings | `src/config/settings.py` | 配置参数（备份目录、保留策略、连接信息） |
| DatabaseManager | `src/database/connection.py` | 数据库会话管理 |
| Models | `src/database/models.py` | 数据模型（Device, Session, CSIData, PoseDetection, SystemMetric, AuditLog） |
| Logger | `src/logger.py` | 结构化日志记录 |

### 4.2 配置项映射

```python
# 来自 Settings 的关键配置
backup_directory: str                    # 备份存储目录
backup_interval_seconds: int             # 备份执行间隔

# 各类型备份保留策略
database_backup_retention_days: int     # 数据库备份保留天数
config_backup_retention_days: int       # 配置备份保留天数
data_export_retention_days: int         # 数据导出保留天数
logs_backup_retention_days: int         # 日志备份保留天数

# 数据库连接配置
database_url: Optional[str]             # 完整数据库 URL
db_host, db_port, db_name, db_user, db_password  # 分项配置

# 日志目录
log_directory: str                      # 日志文件位置
```

### 4.3 调用关系

```
调用方：
├── src/commands/start.py
│   └── _start_background_tasks() → run_periodic_backup()
│
├── src/commands/status.py
│   └── _get_background_tasks_status() → get_backup_manager()
│
└── src/cli.py
    └── 可能的 CLI 命令调用

被调用：
└── 外部工具：pg_dump, tar
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 依赖 | 类型 | 用途 | 失败处理 |
|------|------|------|---------|
| PostgreSQL | 数据库 | 数据源和备份目标 | 依赖 connection.py 的 failsafe |
| pg_dump | 系统命令 | 数据库备份 | 抛出异常，记录错误 |
| tar | 系统命令 | 文件归档 | 抛出异常，记录错误 |
| 文件系统 | 系统 | 备份存储 | 异常传播 |

### 5.2 Python 依赖

```python
# 标准库
import asyncio       # 异步子进程执行
import gzip          # 数据压缩
import json          # 数据序列化
import os            # 环境变量
import shutil        # 文件操作
from datetime import datetime, timedelta
from pathlib import Path
from typing import Dict, Any, Optional, List

# 第三方库
from sqlalchemy import select, text
from sqlalchemy.ext.asyncio import AsyncSession

# 项目内部
from src.config.settings import Settings
from src.database.connection import get_database_manager
from src.database.models import Device, Session, CSIData, PoseDetection, SystemMetric, AuditLog
from src.logger import get_logger
```

### 5.3 异步模式

- 所有备份操作使用 `async/await` 模式
- 子进程执行使用 `asyncio.create_subprocess_exec()`
- 数据库操作通过 `AsyncSession` 进行
- 支持并发执行（在 BackupManager 中顺序执行）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
| 风险 | 位置 | 描述 | 缓解措施 |
|------|------|------|---------|
| 密码泄露 | DatabaseBackup | PGPASSWORD 通过环境变量传递 | 使用 `.pgpass` 文件或受限权限 |
| 备份文件权限 | 文件系统 | 备份文件可能具有宽松权限 | 需要 umask 设置或后续 chmod |
| 敏感数据导出 | DataExportBackup | 配置导出包含数据库连接信息 | 已脱敏处理（见 settings_dump） |

#### 6.1.2 性能风险
| 风险 | 描述 | 影响 |
|------|------|------|
| 大数据量导出 | CSI 数据表可能非常庞大 | 仅导出最近 7 天数据 |
| pg_dump 阻塞 | 长时间备份可能影响性能 | 建议在低峰期执行 |
| 并发备份 | 多个备份同时执行可能耗尽资源 | BackupManager 顺序执行 |
| 磁盘空间 | 备份文件可能占满磁盘 | 保留策略自动清理 |

#### 6.1.3 可靠性风险
| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| pg_dump 不可用 | 系统未安装 PostgreSQL 客户端 | 部署文档应包含依赖说明 |
| 备份中途失败 | 可能产生不完整备份文件 | 使用临时文件，完成后重命名 |
| 存储不可写 | 备份目录权限问题 | 启动时验证目录可写性 |

### 6.2 边界条件

#### 6.2.1 配置边界
```python
# 保留天数 <= 0 时禁用自动清理
if retention_days <= 0:
    return

# 日志目录不存在时的处理
if not self.logs_directory.exists():
    return {"message": "Logs directory does not exist", ...}
```

#### 6.2.2 数据边界
- **DataExportBackup** 仅导出最近 7 天的 CSI 和姿态检测数据
- 批次大小：数据导出使用 `export_batch_size = 1000`
- 大数据集可能导致内存问题（所有记录加载到内存）

### 6.3 改进建议

#### 6.3.1 高优先级
1. **增量备份支持**
   - 当前仅支持全量备份
   - 建议添加基于时间戳的增量备份机制

2. **备份验证**
   - 增加备份文件完整性校验（checksum）
   - 定期执行恢复测试

3. **加密支持**
   - 敏感备份文件应支持加密存储
   - 使用 GPG 或 AES 加密

#### 6.3.2 中优先级
4. **流式导出**
   - DataExportBackup 当前加载所有数据到内存
   - 建议改为流式写入，支持超大表导出

5. **备份通知**
   - 备份失败时发送告警通知
   - 支持邮件/Slack/Webhook

6. **备份元数据**
   - 记录备份校验和、数据源版本等信息
   - 支持备份链管理

#### 6.3.3 低优先级
7. **云存储支持**
   - 支持 S3、GCS、Azure Blob 等云存储
   - 本地备份作为缓存

8. **备份压缩优化**
   - 支持 zstd 等更高效的压缩算法
   - 压缩级别可配置

### 6.4 测试建议

```python
# 建议添加的测试用例
- test_database_backup_success          # 正常备份流程
- test_database_backup_pg_dump_failure  # pg_dump 失败处理
- test_configuration_backup             # 配置备份完整性
- test_data_export_json_format          # JSON 导出格式验证
- test_backup_retention_cleanup         # 保留策略清理验证
- test_concurrent_backup_prevention     # 并发执行防护
- test_backup_manager_stats             # 统计信息准确性
```

---

## 7. 总结

`backup.py` 实现了 WiFi-DensePose API 的完整备份解决方案，涵盖数据库、配置、业务数据和日志四个维度。其设计特点包括：

1. **模块化架构**：基于抽象基类的任务设计，易于扩展新备份类型
2. **异步执行**：充分利用 asyncio 避免阻塞主线程
3. **自动清理**：内置保留策略管理，防止存储无限增长
4. **统计追踪**：完整的执行统计，支持监控和审计

主要关注点：
- 生产环境需确保 pg_dump 可用性和备份目录权限
- 大数据量场景下 DataExportBackup 的内存使用
- 备份文件的安全存储和传输
