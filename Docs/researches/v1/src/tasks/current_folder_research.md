# v1/src/tasks 目录深度研究文档

**研究范围**: `v1/src/tasks/` 目录下的所有 Python 模块  
**研究对象**: `backup.py`, `cleanup.py`, `monitoring.py`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 整体定位

`v1/src/tasks/` 目录是 WiFi-DensePose API 的**后台任务管理模块**，负责系统运行期间的周期性维护工作。该模块独立于主业务逻辑，通过异步任务方式在后台执行数据清理、系统监控和数据备份三大核心功能。

### 1.2 三大任务类别

| 任务类别 | 核心职责 | 执行频率 | 主要目标 |
|---------|---------|---------|---------|
| **Cleanup (清理)** | 删除过期/无效数据，回收存储空间 | 默认 3600 秒 (1小时) | 控制数据库规模，防止磁盘溢出 |
| **Monitoring (监控)** | 收集系统和应用指标 | 默认 60 秒 (1分钟) | 实时掌握系统健康状态 |
| **Backup (备份)** | 数据、配置、日志的定期备份 | 默认 86400 秒 (1天) | 灾难恢复，数据保护 |

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────┐
│                     WiFi-DensePose API                      │
├─────────────────────────────────────────────────────────────┤
│  HTTP API Layer  │  WebSocket Layer  │  Background Tasks   │
│  (FastAPI)       │  (Real-time)      │  (v1/src/tasks/)    │
├──────────────────┴───────────────────┴─────────────────────┤
│                    Service Orchestrator                      │
│                   (v1/src/services/)                         │
├─────────────────────────────────────────────────────────────┤
│              Database (PostgreSQL/SQLite)                    │
│              Redis (Optional Cache)                          │
└─────────────────────────────────────────────────────────────┘
```

Background Tasks 层通过 `commands/start.py` 在服务器启动时被初始化为独立的 asyncio Task，与主服务并行运行。

---

## 2. 功能点目的

### 2.1 Cleanup 模块 (cleanup.py)

#### 2.1.1 功能概述
负责定期清理过期数据和无效数据，防止数据库无限增长。

#### 2.1.2 具体清理任务

| 任务类 | 任务名称 | 清理目标 | 保留策略 |
|-------|---------|---------|---------|
| `OldCSIDataCleanup` | old_csi_data_cleanup | 过期 CSI 数据 | `csi_data_retention_days` (默认30天) |
| `OldPoseDetectionCleanup` | old_pose_detection_cleanup | 过期姿态检测结果 | `pose_detection_retention_days` (默认30天) |
| `OldMetricsCleanup` | old_metrics_cleanup | 过期系统指标 | `metrics_retention_days` (默认7天) |
| `OldAuditLogCleanup` | old_audit_log_cleanup | 过期审计日志 | `audit_log_retention_days` (默认90天) |
| `OrphanedSessionCleanup` | orphaned_session_cleanup | 孤立会话 (无关联数据) | `orphaned_session_threshold_days` (默认7天) |
| `InvalidDataCleanup` | invalid_data_cleanup | 无效/损坏数据 | 无条件清理 |

#### 2.1.3 清理策略细节

**孤立会话判定条件** (`OrphanedSessionCleanup`):
```python
# 同时满足以下条件:
1. Session.created_at < cutoff_date (超过阈值天数)
2. Session.status IN ["completed", "failed", "cancelled"]
3. Session.id NOT IN (SELECT session_id FROM CSIData WHERE session_id IS NOT NULL)
4. Session.id NOT IN (SELECT session_id FROM PoseDetection)
```

**无效数据判定条件** (`InvalidDataCleanup`):

CSI 数据无效条件:
- `is_valid == False`
- `amplitude IS NULL`
- `phase IS NULL`
- `frequency <= 0`
- `bandwidth <= 0`
- `num_subcarriers <= 0`

姿态检测无效条件:
- `is_valid == False`
- `person_count < 0`
- `detection_confidence < 0 OR detection_confidence > 1`

### 2.2 Monitoring 模块 (monitoring.py)

#### 2.2.1 功能概述
负责收集系统和应用层面的各项指标，存储到 `SystemMetric` 表中供后续分析。

#### 2.2.2 监控任务分类

| 任务类 | 监控范围 | 采集指标示例 |
|-------|---------|-------------|
| `SystemResourceMonitoring` | 系统资源 | CPU、内存、磁盘、网络 I/O |
| `DatabaseMonitoring` | 数据库性能 | 连接池状态、表行数、Redis 状态 |
| `ApplicationMonitoring` | 应用指标 | 运行时长、活跃会话数、处理状态统计 |
| `PerformanceMonitoring` | 性能指标 | 数据库查询响应时间、API 响应时间 |

#### 2.2.3 指标数据结构

所有指标统一存储为 `SystemMetric` 模型:
```python
{
    "metric_name": str,        # 指标名称 (如 "system_cpu_usage_percent")
    "metric_type": str,        # 类型: counter, gauge, histogram
    "value": float,            # 指标值
    "unit": str,               # 单位 (percent, bytes, count, seconds, mhz, milliseconds)
    "labels": dict,            # 标签 (JSON)
    "tags": list,              # 标签列表
    "source": str,             # 来源任务名
    "component": str,          # 组件 (cpu, memory, disk, network, postgresql, redis, application, api)
    "description": str,        # 描述
    "meta_data": dict,         # 元数据 (包含 timestamp)
}
```

#### 2.2.4 关键指标清单

**系统资源指标** (SystemResourceMonitoring):
- `system_cpu_usage_percent` - CPU 使用率
- `system_cpu_count` - CPU 核心数
- `system_cpu_frequency_mhz` - CPU 频率
- `system_memory_*_bytes` - 内存总量/使用/可用
- `system_memory_usage_percent` - 内存使用率
- `system_swap_*_bytes` - Swap 内存
- `system_disk_*_bytes` - 磁盘总量/使用/空闲
- `system_disk_usage_percent` - 磁盘使用率
- `system_disk_*_bytes_total` - 磁盘读写总量 (counter)
- `system_network_*_total` - 网络收发字节/包数 (counter)

**数据库指标** (DatabaseMonitoring):
- `database_connections_total/active/available` - 连接池状态
- `redis_connections_active/blocked` - Redis 连接状态
- `database_table_rows_*` - 各表行数 (devices, sessions, csi_data, pose_detections, system_metrics)

**应用指标** (ApplicationMonitoring):
- `application_uptime_seconds` - 应用运行时长
- `application_active_sessions` - 活跃会话数
- `application_active_devices` - 活跃设备数
- `application_csi_data_hourly` - 最近1小时 CSI 数据量
- `application_pose_detections_hourly` - 最近1小时姿态检测量
- `application_csi_processing_*` - 各处理状态计数 (pending/processing/completed/failed)

**性能指标** (PerformanceMonitoring):
- `performance_database_query_time_ms` - 数据库查询响应时间
- `performance_avg_response_time_ms` - API 平均响应时间
- `performance_errors_*_total` - 各类错误计数

### 2.3 Backup 模块 (backup.py)

#### 2.3.1 功能概述
负责定期备份数据库、配置文件、业务数据和日志文件，支持灾难恢复。

#### 2.3.2 备份任务分类

| 任务类 | 备份内容 | 输出格式 | 保留策略 |
|-------|---------|---------|---------|
| `DatabaseBackup` | 完整数据库 | `.sql.gz` (pg_dump custom format) | `database_backup_retention_days` |
| `ConfigurationBackup` | 配置文件 | `.tar.gz` | `config_backup_retention_days` |
| `DataExportBackup` | 业务数据导出 | `.json.gz` | `data_export_retention_days` |
| `LogsBackup` | 应用日志 | `.tar.gz` | `logs_backup_retention_days` |

#### 2.3.3 备份内容详情

**DatabaseBackup**:
- 使用 `pg_dump` 命令行工具
- 格式: custom format (`--format=custom`)
- 压缩级别: 9 (最高压缩)
- 支持通过 `database_url` 或独立连接参数连接

**ConfigurationBackup**:
备份文件列表:
- `src/config/settings.py`
- `.env`
- `pyproject.toml`
- `docker-compose.yml`
- `Dockerfile`

同时包含 `settings_dump.json`，记录关键配置项（不含敏感信息如密码）。

**DataExportBackup**:
导出数据范围:
- `devices` - 所有设备
- `sessions` - 所有会话
- `csi_data_recent` - 最近7天 CSI 数据
- `pose_detections_recent` - 最近7天姿态检测

导出格式为 JSON，使用 `gzip` 压缩。

**LogsBackup**:
- 备份整个日志目录 (`settings.log_directory`)
- 使用 `tar` 命令打包

---

## 3. 具体技术实现

### 3.1 类层次结构

三个模块采用统一的**模板方法模式**设计:

```
┌─────────────────────────────────────────────────────────────┐
│                      Base Task Class                        │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────┐ │
│  │   BackupTask    │  │   CleanupTask    │  │MonitoringTask│
│  │   (backup.py)   │  │   (cleanup.py)   │  │(monitoring.py)│
│  └────────┬────────┘  └────────┬─────────┘  └─────┬──────┘ │
└───────────┼────────────────────┼──────────────────┼────────┘
            │                    │                  │
    ┌───────┴───────┐   ┌────────┴────────┐  ┌──────┴──────┐
    │ DatabaseBackup│   │OldCSIDataCleanup│  │SystemResource│
    │Configuration  │   │OldPoseDetection │  │Monitoring    │
    │  Backup       │   │   Cleanup       │  │              │
    │DataExport     │   │OldMetricsCleanup│  │DatabaseMonitoring│
    │  Backup       │   │OldAuditLog      │  │              │
    │LogsBackup     │   │  Cleanup        │  │Application   │
    │               │   │OrphanedSession  │  │Monitoring    │
    │               │   │  Cleanup        │  │              │
    │               │   │InvalidData      │  │Performance   │
    │               │   │  Cleanup        │  │Monitoring    │
    └───────────────┘   └─────────────────┘  └──────────────┘
```

### 3.2 关键流程

#### 3.2.1 任务执行通用流程

```python
# 1. 任务初始化
manager = CleanupManager(settings)  # 或 BackupManager/MonitoringManager

# 2. 初始化任务列表
self.tasks = self._initialize_tasks()  # 创建所有具体任务实例

# 3. 执行所有任务
result = await manager.run_all_tasks()

# 内部执行流程:
for task in self.tasks:
    if task.enabled:
        async with db_manager.get_async_session() as session:
            result = await task.run(session)  # 带错误处理的执行
```

#### 3.2.2 单个任务执行流程 (以 CleanupTask 为例)

```python
async def run(self, session: AsyncSession) -> Dict[str, Any]:
    start_time = datetime.utcnow()
    try:
        # 1. 执行实际业务逻辑
        result = await self.execute(session)
        
        # 2. 更新统计信息
        self.last_run = start_time
        self.run_count += 1
        
        # 3. 返回成功结果
        return {"task": self.name, "status": "success", ...}
    except Exception as e:
        # 4. 错误处理
        self.error_count += 1
        return {"task": self.name, "status": "error", "error": str(e), ...}
```

#### 3.2.3 批量删除流程 (Cleanup 特有)

```python
# 分批删除防止内存溢出和锁表
batch_size = settings.cleanup_batch_size  # 默认 1000

# 1. 先统计待删除总数
count_query = select(func.count(Model.id)).where(condition)
total_count = await session.scalar(count_query)

# 2. 循环分批删除
cleaned_count = 0
while cleaned_count < total_count:
    # 2.1 获取一批 ID
    id_query = select(Model.id).where(condition).limit(batch_size)
    ids_to_delete = [row[0] for row in result.fetchall()]
    
    # 2.2 执行删除
    delete_query = delete(Model).where(Model.id.in_(ids_to_delete))
    await session.execute(delete_query)
    await session.commit()
    
    # 2.3 短暂休眠避免数据库压力过大
    await asyncio.sleep(0.1)
```

#### 3.2.4 指标收集流程 (Monitoring 特有)

```python
async def run(self, session: AsyncSession) -> Dict[str, Any]:
    # 1. 收集指标列表
    metrics = await self.collect_metrics(session)
    
    # 2. 批量写入数据库
    for metric_data in metrics:
        metric = SystemMetric(
            metric_name=metric_data["name"],
            metric_type=metric_data["type"],
            value=metric_data["value"],
            ...
        )
        session.add(metric)
    
    await session.commit()
    return {"metrics_collected": len(metrics), ...}
```

#### 3.2.5 备份文件清理流程 (Backup 特有)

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

### 3.3 数据结构

#### 3.3.1 任务统计信息结构

```python
# CleanupTask / BackupTask / MonitoringTask.get_stats()
{
    "name": str,              # 任务名称
    "enabled": bool,          # 是否启用
    "last_run": str | None,   # 上次运行时间 (ISO format)
    "run_count": int,         # 运行次数
    "error_count": int,       # 错误次数
    # CleanupTask 特有:
    "total_cleaned": int,     # 总清理数
    # MonitoringTask 特有:
    "interval_seconds": int,  # 执行间隔
}

# Manager.get_stats()
{
    "manager": {
        "running": bool,           # 是否正在运行
        "last_run": str | None,    # 上次运行时间
        "run_count": int,          # 运行次数
        "total_cleaned": int,      # CleanupManager 特有
        "total_backup_size_mb": float,  # BackupManager 特有
    },
    "tasks": [task_stats, ...]     # 各任务统计
}
```

#### 3.3.2 任务执行结果结构

```python
# 成功结果 (CleanupTask)
{
    "task": str,
    "status": "success",
    "start_time": str,        # ISO format
    "duration_ms": float,
    "cleaned_count": int,
    "retention_days": int,    # 清理任务特有
    "cutoff_date": str,       # ISO format
}

# 成功结果 (BackupTask)
{
    "task": str,
    "status": "success",
    "start_time": str,
    "duration_ms": float,
    "backup_file": str,
    "backup_path": str,
    "backup_size_mb": float,
    "retention_days": int,
    # DataExportBackup 特有:
    "total_records": int,
    "tables_exported": list,
}

# 成功结果 (MonitoringTask)
{
    "task": str,
    "status": "success",
    "start_time": str,
    "duration_ms": float,
    "metrics_collected": int,
}

# 错误结果 (通用)
{
    "task": str,
    "status": "error",
    "start_time": str,
    "duration_ms": float,
    "error": str,
    # 任务特有字段 (如 cleaned_count=0, backup_size_mb=0)
}
```

### 3.4 协议与命令

#### 3.4.1 外部命令调用

**Backup 模块调用的系统命令**:

```python
# DatabaseBackup - pg_dump
pg_dump_cmd = [
    "pg_dump",
    "--verbose",
    "--no-password",
    "--format=custom",
    "--compress=9",
    "--file", str(backup_path),
    # 连接参数 (二选一):
    # 方式1: 完整 database_url
    settings.database_url
    # 方式2: 独立参数
    "--host", settings.db_host,
    "--port", str(settings.db_port),
    "--username", settings.db_user,
    "--dbname", settings.db_name,
]

# 环境变量
env = os.environ.copy()
env["PGPASSWORD"] = settings.db_password

# 异步执行
process = await asyncio.create_subprocess_exec(
    *pg_dump_cmd,
    env=env,
    stdout=asyncio.subprocess.PIPE,
    stderr=asyncio.subprocess.PIPE
)
```

```python
# ConfigurationBackup / LogsBackup - tar
tar_cmd = [
    "tar", "-czf", str(backup_path),
    "-C", str(parent_directory),
    directory_name
]

process = await asyncio.create_subprocess_exec(
    *tar_cmd,
    stdout=asyncio.subprocess.PIPE,
    stderr=asyncio.subprocess.PIPE
)
```

#### 3.4.2 数据库操作协议

**Cleanup 使用的 SQLAlchemy 操作**:
```python
# 计数查询
select(func.count(Model.id)).where(condition)

# 批量查询 ID
select(Model.id).where(condition).limit(batch_size)

# 批量删除
delete(Model).where(Model.id.in_(ids_to_delete))

# 孤立会话查询 (复杂条件)
select(Session.id).where(
    and_(
        Session.created_at < cutoff_date,
        Session.status.in_(["completed", "failed", "cancelled"]),
        ~Session.id.in_(select(CSIData.session_id).where(CSIData.session_id.isnot(None))),
        ~Session.id.in_(select(PoseDetection.session_id))
    )
)
```

**Monitoring 使用的数据库操作**:
```python
# 表行数统计
select(func.count(Model.id))

# 活跃会话/设备计数
select(func.count(Session.id)).where(Session.status == "active")

# 最近数据处理量统计
select(func.count(CSIData.id)).where(CSIData.created_at >= one_hour_ago)

# 处理状态分布
select(func.count(CSIData.id)).where(CSIData.processing_status == status)
```

#### 3.4.3 psutil 系统调用

```python
# CPU
psutil.cpu_percent(interval=1)
psutil.cpu_count()
psutil.cpu_freq()

# Memory
psutil.virtual_memory()
psutil.swap_memory()

# Disk
psutil.disk_usage('/')
psutil.disk_io_counters()

# Network
psutil.net_io_counters()
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
v1/src/tasks/
├── backup.py       # 610 lines - 备份任务实现
├── cleanup.py      # 598 lines - 清理任务实现
└── monitoring.py   # 772 lines - 监控任务实现
```

### 4.2 关键类与方法索引

#### backup.py

| 类/函数 | 行号 | 职责 |
|--------|------|------|
| `BackupTask` (base) | 26-117 | 备份任务基类，定义通用接口 |
| `BackupTask.execute_backup` | 39-41 | 抽象方法，子类必须实现 |
| `BackupTask.run` | 43-79 | 带错误处理的执行包装 |
| `BackupTask._cleanup_old_backups` | 103-116 | 过期备份清理 |
| `DatabaseBackup` | 119-181 | 数据库备份 (pg_dump) |
| `ConfigurationBackup` | 184-281 | 配置文件备份 |
| `DataExportBackup` | 284-374 | 业务数据导出 |
| `DataExportBackup._export_table_data` | 345-348 | 全表导出 |
| `DataExportBackup._export_query_data` | 350-374 | 条件查询导出 |
| `LogsBackup` | 377-431 | 日志备份 |
| `BackupManager` | 434-578 | 备份任务管理器 |
| `BackupManager._initialize_tasks` | 446-459 | 初始化4个备份任务 |
| `BackupManager.run_all_tasks` | 461-514 | 串行执行所有备份 |
| `BackupManager.list_backups` | 548-577 | 列出所有备份文件 |
| `get_backup_manager` | 585-590 | 全局单例获取 |
| `run_periodic_backup` | 593-610 | 周期性备份入口 |

#### cleanup.py

| 类/函数 | 行号 | 职责 |
|--------|------|------|
| `CleanupTask` (base) | 24-91 | 清理任务基类 |
| `CleanupTask.execute` | 36-38 | 抽象方法 |
| `CleanupTask.run` | 40-80 | 带错误处理的执行包装 |
| `OldCSIDataCleanup` | 94-149 | 过期 CSI 数据清理 |
| `OldPoseDetectionCleanup` | 152-207 | 过期姿态检测清理 |
| `OldMetricsCleanup` | 210-265 | 过期指标清理 |
| `OldAuditLogCleanup` | 268-323 | 过期审计日志清理 |
| `OrphanedSessionCleanup` | 326-368 | 孤立会话清理 |
| `InvalidDataCleanup` | 371-433 | 无效数据清理 |
| `CleanupManager` | 436-566 | 清理任务管理器 |
| `CleanupManager._initialize_tasks` | 448-463 | 初始化6个清理任务 |
| `CleanupManager.run_all_tasks` | 465-518 | 串行执行所有清理 |
| `CleanupManager.enable_task` | 552-557 | 启用指定任务 |
| `CleanupManager.disable_task` | 560-566 | 禁用指定任务 |
| `get_cleanup_manager` | 573-578 | 全局单例获取 |
| `run_periodic_cleanup` | 581-598 | 周期性清理入口 |

#### monitoring.py

| 类/函数 | 行号 | 职责 |
|--------|------|------|
| `MonitoringTask` (base) | 23-101 | 监控任务基类 |
| `MonitoringTask.collect_metrics` | 35-37 | 抽象方法，返回指标列表 |
| `MonitoringTask.run` | 39-90 | 收集并存储指标 |
| `SystemResourceMonitoring` | 104-322 | 系统资源监控 |
| `SystemResourceMonitoring.collect_metrics` | 111-322 | 收集 CPU/内存/磁盘/网络指标 |
| `DatabaseMonitoring` | 325-437 | 数据库监控 |
| `DatabaseMonitoring._get_table_counts` | 413-437 | 获取各表行数 |
| `ApplicationMonitoring` | 440-555 | 应用指标监控 |
| `PerformanceMonitoring` | 558-624 | 性能监控 |
| `PerformanceMonitoring.record_response_time` | 618-620 | 记录 API 响应时间 (供外部调用) |
| `PerformanceMonitoring.record_error` | 622-624 | 记录错误 (供外部调用) |
| `MonitoringManager` | 627-740 | 监控任务管理器 |
| `MonitoringManager._initialize_tasks` | 638-651 | 初始化4个监控任务 |
| `MonitoringManager.get_performance_task` | 738-740 | 获取性能监控任务 (供外部记录) |
| `get_monitoring_manager` | 747-752 | 全局单例获取 |
| `run_periodic_monitoring` | 755-772 | 周期性监控入口 |

### 4.3 调用链分析

#### 启动时调用链

```
src/commands/start.py:start_command
└── _start_background_tasks (line 149)
    ├── run_periodic_cleanup (line 159) ──→ src/tasks/cleanup.py
    ├── run_periodic_monitoring (line 167) ──→ src/tasks/monitoring.py
    └── run_periodic_backup (line 175) ──→ src/tasks/backup.py
```

#### CLI 调用链

```
src/cli.py:cli
├── tasks run (line 312)
│   ├── get_cleanup_manager ──→ run_all_tasks
│   ├── get_monitoring_manager ──→ run_all_tasks
│   └── get_backup_manager ──→ run_all_tasks
└── tasks status (line 348)
    ├── get_cleanup_manager ──→ get_stats
    ├── get_monitoring_manager ──→ get_stats
    └── get_backup_manager ──→ get_stats
```

#### Status 命令调用链

```
src/commands/status.py:status_command
└── _get_background_tasks_status (line 193)
    ├── get_cleanup_manager ──→ get_stats (line 200)
    ├── get_monitoring_manager ──→ get_stats (line 209)
    └── get_backup_manager ──→ get_stats (line 218)
```

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
┌─────────────────────────────────────────────────────────────────┐
│                      v1/src/tasks/                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │  backup.py  │  │ cleanup.py  │  │     monitoring.py       │ │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘ │
└─────────┼────────────────┼─────────────────────┼───────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                      内部依赖 (src.*)                            │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │config.settings  │  │database.models  │  │database.connection│
│  │  Settings       │  │  Device         │  │  get_database_manager│
│  │                 │  │  Session        │  │                 │ │
│  │                 │  │  CSIData        │  │                 │ │
│  │                 │  │  PoseDetection  │  │                 │ │
│  │                 │  │  SystemMetric   │  │                 │ │
│  │                 │  │  AuditLog       │  │                 │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
│  ┌─────────────────┐                                            │
│  │  logger         │  get_logger                                 │
│  └─────────────────┘                                            │
└─────────────────────────────────────────────────────────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                      外部依赖 (第三方库)                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │  asyncio    │  │  sqlalchemy │  │        psutil           │ │
│  │  subprocess │  │  AsyncSession│  │  cpu_percent            │ │
│  │  datetime   │  │  select     │  │  virtual_memory         │ │
│  │  pathlib    │  │  delete     │  │  disk_usage             │ │
│  │  gzip       │  │  func.count │  │  net_io_counters        │ │
│  │  json       │  │  and_, or_  │  │                         │ │
│  │  shutil     │  │  text       │  │                         │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 配置依赖

**Settings 中任务相关配置项**:

```python
# 间隔配置
monitoring_interval_seconds: int = 60      # monitoring.py
cleanup_interval_seconds: int = 3600       # cleanup.py
backup_interval_seconds: int = 86400       # backup.py

# 清理保留策略
csi_data_retention_days: int = 30
pose_detection_retention_days: int = 30
metrics_retention_days: int = 7
audit_log_retention_days: int = 90
orphaned_session_threshold_days: int = 7
cleanup_batch_size: int = 1000

# 备份保留策略 (通过 @field_validator 推断)
# database_backup_retention_days
# config_backup_retention_days
# data_export_retention_days
# logs_backup_retention_days

# 监控间隔 (独立配置)
system_monitoring_interval: int            # SystemResourceMonitoring
database_monitoring_interval: int          # DatabaseMonitoring
application_monitoring_interval: int       # ApplicationMonitoring
performance_monitoring_interval: int       # PerformanceMonitoring

# 存储路径
backup_directory: str = "./backups"
log_directory: str = "./logs"

# 数据库连接 (Backup 使用 pg_dump)
database_url: Optional[str]
db_host, db_port, db_name, db_user, db_password
```

### 5.3 数据库模型依赖

**Cleanup 依赖的模型**:
- `CSIData` - 清理过期/无效 CSI 数据
- `PoseDetection` - 清理过期/无效姿态检测
- `SystemMetric` - 清理过期指标
- `AuditLog` - 清理过期审计日志
- `Session` - 清理孤立会话

**Monitoring 依赖的模型**:
- `SystemMetric` - 存储收集的指标
- `Device` - 统计活跃设备数
- `Session` - 统计活跃会话数
- `CSIData` - 统计处理状态
- `PoseDetection` - 统计检测数量

**Backup 依赖的模型**:
- `Device` - 导出设备数据
- `Session` - 导出会话数据
- `CSIData` - 导出近期 CSI 数据
- `PoseDetection` - 导出近期姿态检测

### 5.4 外部系统交互

#### 5.4.1 系统命令调用

| 命令 | 用途 | 调用位置 |
|-----|------|---------|
| `pg_dump` | 数据库备份 | `DatabaseBackup.execute_backup` |
| `tar` | 文件打包 | `ConfigurationBackup.execute_backup` |
| `tar` | 日志打包 | `LogsBackup.execute_backup` |

#### 5.4.2 系统 API 调用 (psutil)

| API | 用途 | 调用位置 |
|-----|------|---------|
| `psutil.cpu_*` | CPU 监控 | `SystemResourceMonitoring.collect_metrics` |
| `psutil.virtual_memory()` | 内存监控 | `SystemResourceMonitoring.collect_metrics` |
| `psutil.disk_*` | 磁盘监控 | `SystemResourceMonitoring.collect_metrics` |
| `psutil.net_io_counters()` | 网络监控 | `SystemResourceMonitoring.collect_metrics` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发执行风险

**问题**: `run_all_tasks()` 方法使用 `self.running` 标志防止并发执行，但这不是原子操作:

```python
# cleanup.py line 465-467
if self.running:
    return {"status": "already_running", "message": "Cleanup already in progress"}
self.running = True  # 非原子操作，存在竞态条件
```

**影响**: 极端情况下可能同时执行多个清理任务，导致资源竞争。

**建议**: 使用 `asyncio.Lock` 保护:
```python
class CleanupManager:
    def __init__(self, settings: Settings):
        self._lock = asyncio.Lock()
    
    async def run_all_tasks(self):
        async with self._lock:
            if self.running:
                return {"status": "already_running"}
            self.running = True
```

#### 6.1.2 批量删除事务风险

**问题**: Cleanup 任务每批删除后都提交事务并休眠 0.1 秒:

```python
# cleanup.py line 133-143
await session.execute(delete_query)
await session.commit()  # 每批都提交
await asyncio.sleep(0.1)  # 固定休眠
```

**影响**: 
- 大量数据时清理过程缓慢
- 中间提交可能导致数据不一致（如孤立数据残留）

**建议**: 
- 增大批次大小或采用流式删除
- 考虑使用数据库级联删除替代应用层清理

#### 6.1.3 pg_dump 密码暴露风险

**问题**: `DatabaseBackup` 通过环境变量传递密码:

```python
# backup.py line 153-155
env = os.environ.copy()
if self.settings.db_password:
    env["PGPASSWORD"] = self.settings.db_password
```

**影响**: 密码可能通过 `/proc/<pid>/environ` 被其他进程读取。

**建议**: 
- 使用 `.pgpass` 文件
- 或使用 PostgreSQL 证书认证

#### 6.1.4 备份文件权限风险

**问题**: 备份文件创建后未设置权限，默认使用 umask:

```python
# backup.py 中没有 chmod 操作
```

**影响**: 备份文件可能被系统其他用户读取，包含敏感数据。

**建议**: 
```python
import stat
backup_path.chmod(stat.S_IRUSR | stat.S_IWUSR)  # 仅所有者可读写
```

#### 6.1.5 无限循环风险

**问题**: `run_periodic_*` 函数使用 `while True` 循环，异常后仅休眠固定时间:

```python
# backup.py line 593-610
while True:
    try:
        await backup_manager.run_all_tasks()
        await asyncio.sleep(settings.backup_interval_seconds)
    except Exception as e:
        logger.error(f"Periodic backup error: {e}", exc_info=True)
        await asyncio.sleep(300)  # 固定5分钟
```

**影响**: 如果任务持续失败，将无限重试，可能填满日志。

**建议**: 增加指数退避和最大重试次数:
```python
retry_count = 0
max_retries = 5
while True:
    try:
        await backup_manager.run_all_tasks()
        retry_count = 0  # 成功后重置
        await asyncio.sleep(settings.backup_interval_seconds)
    except Exception as e:
        retry_count += 1
        if retry_count >= max_retries:
            logger.critical("Max retries exceeded, stopping periodic backup")
            break
        sleep_time = min(300 * (2 ** retry_count), 3600)
        logger.error(f"Periodic backup error (retry {retry_count}): {e}")
        await asyncio.sleep(sleep_time)
```

### 6.2 边界条件

#### 6.2.1 数据量边界

| 场景 | 当前行为 | 潜在问题 |
|-----|---------|---------|
| CSI 数据超过 1 亿条 | 分批删除，每批 1000 条 | 清理可能需要数小时 |
| 备份文件超过磁盘空间 | pg_dump 失败，抛出异常 | 临时文件可能残留 |
| 指标数据每秒插入数百条 | SystemMetric 表快速增长 | 7 天保留期可能仍过大 |

#### 6.2.2 时间边界

| 场景 | 当前行为 | 潜在问题 |
|-----|---------|---------|
| 系统时间回拨 | 基于 `datetime.utcnow()` 的计算出错 | 可能误删/保留错误数据 |
| 夏令时切换 | UTC 时间不受影响 | 无问题 |
| 闰秒 | 未处理 | 理论上无影响 |

#### 6.2.3 配置边界

| 配置值 | 当前行为 | 建议 |
|-------|---------|------|
| `retention_days = 0` | 跳过清理 (正确) | 文档需明确说明 |
| `retention_days = -1` | 立即清理所有数据 | 应添加校验拒绝负值 |
| `cleanup_batch_size = 0` | 除零错误 | 应添加最小值校验 |
| `backup_interval_seconds = 0` | 无限循环备份 | 应禁用备份功能 |

### 6.3 改进建议

#### 6.3.1 架构改进

1. **任务调度框架化**
   - 当前: 自定义 `while True` 循环
   - 建议: 使用 `APScheduler` 或 `celery beat` 支持更灵活的调度（如定时执行、错过补偿）

2. **任务持久化**
   - 当前: 任务状态仅存内存
   - 建议: 将任务执行记录存入数据库，支持跨重启恢复

3. **分布式锁**
   - 当前: 单机运行
   - 建议: 多实例部署时使用 Redis 分布式锁防止重复执行

#### 6.3.2 功能改进

1. **Cleanup 增强**
   - 添加清理前数据量预估
   - 支持软删除 (添加 `deleted_at` 字段) 替代硬删除
   - 添加清理报告邮件通知

2. **Monitoring 增强**
   - 添加指标阈值告警
   - 支持 Prometheus 格式导出 (`/metrics` 端点)
   - 添加业务指标（如姿态检测准确率趋势）

3. **Backup 增强**
   - 支持增量备份
   - 添加备份校验 (checksum)
   - 支持远程备份 (S3, SFTP)
   - 添加备份加密

#### 6.3.3 代码质量改进

1. **类型注解完善**
   - 部分函数返回 `Dict[str, Any]` 过于宽泛
   - 建议使用 `TypedDict` 定义具体返回类型

2. **测试覆盖**
   - 当前无单元测试
   - 建议添加:
     - 模拟数据库的单元测试
     - 临时目录的备份/清理集成测试
     - 长时间运行的压力测试

3. **日志增强**
   - 添加结构化日志 (JSON 格式)
   - 关键操作添加审计日志

### 6.4 配置建议

**生产环境推荐配置**:

```python
# 缩短监控间隔，及时发现问题
monitoring_interval_seconds = 30

# 保留策略根据存储容量调整
csi_data_retention_days = 7        # CSI 数据量大，保留7天
pose_detection_retention_days = 30  # 结果数据保留30天
metrics_retention_days = 30        # 指标数据用于趋势分析，保留30天
audit_log_retention_days = 365     # 审计日志保留1年

# 增大批次提高清理效率
cleanup_batch_size = 5000

# 备份策略
backup_interval_seconds = 43200    # 12小时一次
```

---

## 7. 总结

`v1/src/tasks/` 模块是 WiFi-DensePose API 的运维核心，通过 Cleanup、Monitoring、Backup 三大子系统保障系统长期稳定运行。模块设计采用统一的模板方法模式，代码结构清晰，易于扩展。

**核心优势**:
- 异步架构，不阻塞主业务
- 完善的错误处理和统计
- 灵活的配置驱动

**主要短板**:
- 缺乏持久化状态管理
- 并发控制存在竞态条件
- 无单元测试覆盖
- 备份功能较为基础

**生产部署建议**:
1. 根据实际数据量调整保留策略和批次大小
2. 监控任务执行时间和错误率
3. 定期验证备份文件可恢复性
4. 考虑引入专业任务调度框架替代简单循环
