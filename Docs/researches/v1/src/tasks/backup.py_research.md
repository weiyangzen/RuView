# backup.py 深度研究报告

## 文件基本信息

- **文件路径**: `v1/src/tasks/backup.py`
- **文件大小**: 610 行
- **所属模块**: WiFi-DensePose API 后台任务系统
- **核心职责**: 数据备份管理与执行

---

## 一、场景与职责

### 1.1 业务场景

backup.py 是 WiFi-DensePose API 的核心数据保护组件，负责在系统运行期间定期执行多层次备份策略。该模块应对以下业务需求：

1. **灾难恢复**: 当系统发生故障时，能够从备份快速恢复数据
2. **数据归档**: 长期保存历史数据以满足合规性要求
3. **配置保护**: 备份系统配置以便快速重建环境
4. **审计追踪**: 保留日志数据用于安全审计

### 1.2 核心职责

| 职责领域 | 具体描述 |
|---------|---------|
| 数据库备份 | 使用 pg_dump 执行 PostgreSQL 全量备份 |
| 配置备份 | 打包关键配置文件和运行时设置 |
| 数据导出 | 将核心数据表导出为 JSON 格式 |
| 日志备份 | 归档应用程序日志文件 |
| 备份生命周期 | 自动清理过期备份文件 |

### 1.3 在架构中的位置

```
┌─────────────────────────────────────────────────────────┐
│                    WiFi-DensePose API                    │
├─────────────────────────────────────────────────────────┤
│  CLI (cli.py)  │  Web API  │  Background Tasks          │
│       │        │     │     │        │                   │
│       └────────┴─────┴─────┴────────┘                   │
│                         │                               │
│              ┌──────────┼──────────┐                    │
│              ▼          ▼          ▼                    │
│        ┌─────────┐ ┌─────────┐ ┌─────────┐              │
│        │ cleanup │ │monitoring│ │ backup  │ ◄───────────┤
│        │  .py    │ │  .py    │ │  .py    │              │
│        └─────────┘ └─────────┘ └─────────┘              │
│              │          │          │                    │
│              └──────────┼──────────┘                    │
│                         ▼                               │
│              ┌─────────────────────┐                    │
│              │   DatabaseManager   │                    │
│              │   (connection.py)   │                    │
│              └─────────────────────┘                    │
└─────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能模块概览

| 功能模块 | 类名 | 目的 |
|---------|------|------|
| 基础备份框架 | `BackupTask` | 提供所有备份任务的抽象基类 |
| 数据库备份 | `DatabaseBackup` | 执行 PostgreSQL 物理备份 |
| 配置备份 | `ConfigurationBackup` | 备份配置文件和环境设置 |
| 数据导出 | `DataExportBackup` | 导出业务数据为 JSON |
| 日志备份 | `LogsBackup` | 归档应用日志 |
| 备份管理 | `BackupManager` | 协调所有备份任务的执行 |

### 2.2 各功能点详细说明

#### 2.2.1 BackupTask 基类

**目的**: 定义备份任务的标准接口和通用行为

**核心功能**:
- 统一的备份执行接口 (`execute_backup`)
- 错误处理和统计追踪
- 备份文件命名规范
- 旧备份自动清理

**设计模式**: 模板方法模式 (Template Method Pattern)

#### 2.2.2 DatabaseBackup

**目的**: 创建数据库的完整物理备份

**技术选择**:
- 使用 `pg_dump` 命令行工具而非 SQLAlchemy
- 采用 custom 格式 + 最大压缩 (compress=9)
- 支持通过 URL 或独立参数连接

**安全考虑**:
- 通过环境变量 `PGPASSWORD` 传递密码，避免命令行泄露
- 使用 `--no-password` 强制环境变量认证

#### 2.2.3 ConfigurationBackup

**目的**: 备份系统配置以便快速恢复环境

**备份内容**:
- Python 源代码配置 (`src/config/settings.py`)
- 环境变量文件 (`.env`)
- 项目元数据 (`pyproject.toml`)
- 容器配置 (`docker-compose.yml`, `Dockerfile`)
- 运行时设置快照 (JSON 格式)

**实现细节**:
- 创建临时目录收集文件
- 使用 `tar -czf` 创建压缩归档
- 自动清理临时目录

#### 2.2.4 DataExportBackup

**目的**: 导出可读的业务数据，便于分析和迁移

**导出数据**:
- 设备信息 (全量)
- 会话信息 (全量)
- 最近 7 天的 CSI 数据
- 最近 7 天的姿态检测结果

**数据格式**:
- JSON 格式，gzip 压缩
- 使用 `to_dict()` 方法或反射序列化
- 自动处理 datetime 类型转换

#### 2.2.5 LogsBackup

**目的**: 归档日志文件用于审计和故障排查

**特点**:
- 处理日志目录不存在的情况
- 统计日志文件数量
- 使用 tar.gz 归档

#### 2.2.6 BackupManager

**目的**: 统一管理所有备份任务

**核心功能**:
- 任务初始化和调度
- 防止并发执行
- 统计信息收集
- 备份文件列表查询

---

## 三、具体技术实现

### 3.1 关键流程

#### 3.1.1 备份执行流程

```
┌─────────────────────────────────────────────────────────────┐
│                     Backup Task Execution                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐                                           │
│  │   run()      │ ◄─────────────────────────────────────┐   │
│  └──────┬───────┘                                     │   │
│         │                                             │   │
│         ▼                                             │   │
│  ┌─────────────────┐                                  │   │
│  │ Record start    │                                  │   │
│  │ time            │                                  │   │
│  └────────┬────────┘                                  │   │
│           │                                           │   │
│           ▼                                           │   │
│  ┌─────────────────┐    ┌─────────────┐              │   │
│  │ execute_backup()│───►│   Error     │──────────────┘   │
│  │ (abstract)      │    └─────────────┘                  │
│  └────────┬────────┘                                    │
│           │ Success                                      │
│           ▼                                              │
│  ┌─────────────────┐                                     │
│  │ Update stats    │                                     │
│  │ (last_run,      │                                     │
│  │  run_count)     │                                     │
│  └────────┬────────┘                                     │
│           │                                              │
│           ▼                                              │
│  ┌─────────────────┐                                     │
│  │ Return result   │                                     │
│  │ dict            │                                     │
│  └─────────────────┘                                     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

#### 3.1.2 DatabaseBackup 执行流程

```python
# 伪代码表示
async def execute_backup(session):
    # 1. 生成备份文件名 (带时间戳)
    filename = f"database_full_{timestamp}.sql.gz"
    
    # 2. 构建 pg_dump 命令
    cmd = [
        "pg_dump",
        "--verbose",
        "--no-password",        # 强制使用环境变量
        "--format=custom",      # 自定义格式，支持压缩
        "--compress=9",         # 最大压缩级别
        "--file", backup_path,
    ]
    
    # 3. 添加连接参数
    if settings.database_url:
        cmd.append(database_url)
    else:
        cmd.extend(["--host", host, "--port", port, ...])
    
    # 4. 设置环境变量 (安全传递密码)
    env = os.environ.copy()
    env["PGPASSWORD"] = settings.db_password
    
    # 5. 执行备份
    process = await asyncio.create_subprocess_exec(*cmd, env=env, ...)
    stdout, stderr = await process.communicate()
    
    # 6. 验证结果
    if process.returncode != 0:
        raise Exception(f"pg_dump failed: {stderr}")
    
    # 7. 清理旧备份
    cleanup_old_backups("database_full_*.sql.gz", retention_days)
    
    # 8. 返回统计信息
    return {"backup_file": filename, "backup_size_mb": size, ...}
```

#### 3.1.3 BackupManager 调度流程

```
┌────────────────────────────────────────────────────────────┐
│                   BackupManager.run_all_tasks()             │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐                                        │
│  │ Check if        │────Yes───► Return "already_running"    │
│  │ already running │                                        │
│  └────────┬────────┘                                        │
│           │ No                                              │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ Set running=True│                                        │
│  │ Record start    │                                        │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ Get DB session  │                                        │
│  │ (context mgr)   │                                        │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐     ┌──────────────┐                  │
│  │ For each task:  │────►│ task.run()   │                  │
│  │ if enabled      │     │ (async)      │                  │
│  └─────────────────┘     └──────┬───────┘                  │
│                                 │                           │
│                                 ▼                           │
│                        ┌─────────────────┐                  │
│                        │ Collect results │                  │
│                        │ Sum total size  │                  │
│                        └────────┬────────┘                  │
│                                 │                           │
│           ┌─────────────────────┘                           │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ Update manager  │                                        │
│  │ stats           │                                        │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ Log completion  │                                        │
│  │ Return results  │                                        │
│  └─────────────────┘                                        │
│                                                             │
│  [Finally block: Set running=False]                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 数据结构

#### 3.2.1 BackupTask 统计结构

```python
{
    "name": str,              # 任务名称
    "enabled": bool,          # 是否启用
    "last_run": str | None,   # ISO 格式时间戳
    "run_count": int,         # 总执行次数
    "error_count": int,       # 错误次数
    "backup_directory": str,  # 备份存储路径
}
```

#### 3.2.2 备份结果结构

```python
# 成功结果
{
    "task": str,              # 任务名称
    "status": "success",
    "start_time": str,        # ISO 格式
    "duration_ms": float,
    "backup_file": str,       # 文件名
    "backup_path": str,       # 完整路径
    "backup_size_mb": float,
    # 任务特定字段...
}

# 失败结果
{
    "task": str,
    "status": "error",
    "start_time": str,
    "duration_ms": float,
    "error": str,             # 错误信息
    "backup_size_mb": 0,
}
```

#### 3.2.3 BackupManager 统计结构

```python
{
    "manager": {
        "running": bool,
        "last_run": str | None,
        "run_count": int,
        "total_backup_size_mb": float,
    },
    "tasks": [task_stats, ...]  # 各任务统计
}
```

### 3.3 协议与命令

#### 3.3.1 pg_dump 命令参数

| 参数 | 值 | 说明 |
|-----|-----|------|
| `--verbose` | - | 详细输出 |
| `--no-password` | - | 拒绝密码提示，强制使用环境变量 |
| `--format=custom` | - | PostgreSQL 自定义格式 |
| `--compress=9` | - | 最高压缩级别 |
| `--file` | path | 输出文件路径 |
| `--host` | hostname | 数据库主机 |
| `--port` | port | 数据库端口 |
| `--username` | user | 数据库用户 |
| `--dbname` | dbname | 数据库名称 |

#### 3.3.2 tar 命令参数

| 参数 | 说明 |
|-----|------|
| `-c` | 创建归档 |
| `-z` | gzip 压缩 |
| `-f` | 指定文件名 |
| `-C` | 切换目录 |

### 3.4 关键代码路径

#### 3.4.1 文件组织

```
v1/src/tasks/backup.py
├── 导入依赖 (lines 1-23)
├── BackupTask 基类 (lines 26-117)
│   ├── __init__ (lines 29-37)
│   ├── execute_backup (lines 39-41) [抽象方法]
│   ├── run (lines 43-79) [模板方法]
│   ├── get_stats (lines 81-90)
│   ├── _get_backup_filename (lines 92-95)
│   ├── _get_file_size_mb (lines 97-101)
│   └── _cleanup_old_backups (lines 103-116)
├── DatabaseBackup (lines 119-181)
│   └── execute_backup (lines 126-181)
├── ConfigurationBackup (lines 184-281)
│   └── execute_backup (lines 198-281)
├── DataExportBackup (lines 284-374)
│   ├── execute_backup (lines 292-343)
│   ├── _export_table_data (lines 345-348)
│   └── _export_query_data (lines 350-374)
├── LogsBackup (lines 377-431)
│   └── execute_backup (lines 385-431)
├── BackupManager (lines 434-578)
│   ├── __init__ (lines 437-444)
│   ├── _initialize_tasks (lines 446-459)
│   ├── run_all_tasks (lines 461-514)
│   ├── run_task (lines 516-534)
│   ├── get_stats (lines 536-546)
│   └── list_backups (lines 548-577)
└── 全局函数 (lines 581-610)
    ├── get_backup_manager (lines 585-590)
    └── run_periodic_backup (lines 593-610)
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖

| 被依赖文件 | 用途 |
|-----------|------|
| `src.config.settings.Settings` | 获取备份配置参数 |
| `src.database.connection.get_database_manager` | 获取数据库连接管理器 |
| `src.database.models.*` | 数据模型用于导出 |
| `src.logger.get_logger` | 日志记录 |

### 4.2 配置参数映射

| 配置项 | 用途 | 默认值 |
|-------|------|--------|
| `backup_directory` | 备份存储路径 | `./backups` |
| `database_backup_retention_days` | 数据库备份保留天数 | - |
| `config_backup_retention_days` | 配置备份保留天数 | - |
| `data_export_retention_days` | 数据导出保留天数 | - |
| `logs_backup_retention_days` | 日志备份保留天数 | - |
| `backup_interval_seconds` | 备份执行间隔 | `86400` (1天) |
| `database_url` / `db_*` | 数据库连接信息 | - |
| `log_directory` | 日志目录路径 | `./logs` |

### 4.3 调用方引用

| 调用方文件 | 调用方式 | 用途 |
|-----------|---------|------|
| `src/cli.py` (line 318) | `get_backup_manager()` | CLI 任务执行 |
| `src/commands/start.py` (line 175) | `run_periodic_backup()` | 启动后台备份任务 |
| `tests/integration/test_full_system_integration.py` (line 21) | `get_backup_manager()` | 集成测试 |

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 名称 | 用途 |
|---------|------|------|
| 系统命令 | `pg_dump` | PostgreSQL 备份 |
| 系统命令 | `tar` | 文件归档 |
| Python 标准库 | `asyncio` | 异步执行 |
| Python 标准库 | `gzip` | 压缩 |
| Python 标准库 | `shutil` | 文件操作 |
| Python 标准库 | `pathlib.Path` | 路径处理 |
| 第三方库 | `sqlalchemy` | 数据库查询 |

### 5.2 外部交互

#### 5.2.1 与 PostgreSQL 的交互

```
backup.py ──► pg_dump (子进程)
                │
                ▼
            PostgreSQL Server
                │
                ▼
            backup_file.sql.gz
```

#### 5.2.2 与文件系统的交互

```
backup.py ──► Path.mkdir() ──► 创建备份目录
     │
     ├──► shutil.copy2() ──► 复制配置文件
     │
     ├──► tar (子进程) ──► 创建归档
     │
     └──► gzip.open() ──► 压缩 JSON 数据
```

### 5.3 数据库模型依赖

```python
from src.database.models import (
    Device,        # 设备信息
    Session,       # 会话信息
    CSIData,       # CSI 数据
    PoseDetection, # 姿态检测结果
    SystemMetric,  # 系统指标
    AuditLog,      # 审计日志
)
```

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 6.1.1 高风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| pg_dump 不可用 | 系统未安装 PostgreSQL 客户端工具 | 数据库备份完全失败 |
| 磁盘空间不足 | 备份文件占用大量空间 | 备份失败，可能影响系统运行 |
| 并发执行 | 多个备份任务同时运行 | 资源竞争，可能导致系统卡顿 |

#### 6.1.2 中风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 密码泄露 | PGPASSWORD 环境变量可能在某些系统可见 | 安全风险 |
| 大表导出 | DataExportBackup 加载全表数据到内存 | 内存溢出风险 |
| 网络分区 | 数据库连接中断 | 备份任务失败 |

#### 6.1.3 低风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 时区问题 | 使用 utcnow() 可能与不同时区系统不一致 | 备份文件名时间戳歧义 |
| 临时目录清理 | 异常情况下临时目录可能未清理 | 磁盘空间浪费 |

### 6.2 边界情况

#### 6.2.1 已处理的边界

- **空表导出**: `_export_query_data` 返回空记录列表
- **日志目录不存在**: `LogsBackup` 检查目录存在性
- **保留天数为 0**: `_cleanup_old_backups` 跳过清理
- **并发执行**: `BackupManager.running` 标志防止并发

#### 6.2.2 未处理的边界

- **备份过程中磁盘满**: 未检测和处理
- **pg_dump 版本不兼容**: 未检查版本
- **超大表 (>1GB)**: 无流式处理
- **备份文件权限**: 未设置文件权限

### 6.3 改进建议

#### 6.3.1 高优先级

1. **磁盘空间检查**
   ```python
   def _check_disk_space(self, required_mb: int) -> bool:
       stat = shutil.disk_usage(self.backup_dir)
       available_mb = stat.free / (1024 * 1024)
       return available_mb > required_mb * 1.5  # 50% 缓冲
   ```

2. **流式导出大表**
   ```python
   # 使用 yield_per 分批处理
   result = await session.execute(query.execution_options(yield_per=batch_size))
   ```

3. **备份验证**
   ```python
   async def verify_backup(self, backup_path: Path) -> bool:
       # 检查文件完整性、尝试恢复测试
   ```

#### 6.3.2 中优先级

1. **增量备份支持**: 仅备份变更数据，减少存储和带宽
2. **备份加密**: 敏感数据加密存储
3. **远程备份**: 支持 S3、SFTP 等远程存储
4. **备份通知**: 失败时发送告警通知

#### 6.3.3 低优先级

1. **备份压缩算法选择**: 支持 zstd、lz4 等更高效的算法
2. **备份进度报告**: 大备份的实时进度反馈
3. **备份标签**: 支持自定义标签便于管理

### 6.4 测试建议

```python
# 建议增加的测试用例

async def test_backup_disk_space_check():
    """测试磁盘空间不足时的处理"""
    pass

async def test_backup_large_table_streaming():
    """测试大表流式导出"""
    pass

async def test_backup_concurrent_protection():
    """测试并发执行保护"""
    pass

async def test_backup_verification():
    """测试备份完整性验证"""
    pass

async def test_backup_retention_cleanup():
    """测试过期备份清理"""
    pass
```

---

## 七、总结

backup.py 实现了 WiFi-DensePose API 的完整备份解决方案，涵盖数据库、配置、业务数据和日志四个维度。其设计特点包括：

1. **模块化架构**: 基类 + 具体实现的继承结构，易于扩展
2. **异步执行**: 使用 asyncio 避免阻塞主线程
3. **错误处理**: 完善的异常捕获和统计追踪
4. **生命周期管理**: 自动清理过期备份

主要改进方向应关注磁盘空间管理、大表流式处理和备份验证机制。
