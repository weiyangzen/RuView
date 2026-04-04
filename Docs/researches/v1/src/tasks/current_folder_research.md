# v1/src/tasks 目录深度研究报告

## 1. 场景与职责

### 1.1 模块定位

`v1/src/tasks` 是 WiFi-DensePose API 的后台任务管理模块，负责系统运维相关的三大核心功能：

1. **数据清理 (Cleanup)** - 自动清理过期数据，维护数据库健康
2. **系统监控 (Monitoring)** - 收集系统和应用指标，存储到数据库
3. **数据备份 (Backup)** - 定期备份数据库、配置和日志

### 1.2 业务场景

| 场景 | 说明 |
|------|------|
| 数据生命周期管理 | CSI数据、姿态检测结果按保留策略自动清理 |
| 系统可观测性 | 实时收集CPU、内存、磁盘、网络、数据库连接池等指标 |
| 灾难恢复 | 定期全量备份+增量导出，支持配置和日志备份 |
| 运维自动化 | 无需人工干预的周期性维护任务 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   CLI       │  │    API      │  │  ServiceOrchestrator │  │
│  │  (cli.py)   │  │   (app.py)  │  │  (orchestrator.py)   │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
│         │                │                    │             │
│         └────────────────┴────────────────────┘             │
│                          │                                  │
│                    ┌─────┴─────┐                           │
│                    │  Tasks    │                           │
│                    │  Module   │                           │
│                    └─────┬─────┘                           │
│                          │                                  │
│         ┌────────────────┼────────────────┐                │
│         ▼                ▼                ▼                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   cleanup   │  │  monitoring │  │   backup    │        │
│  │   .py       │  │    .py      │  │    .py      │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Infrastructure Layer                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Database   │  │    Redis    │  │  Filesystem │         │
│  │ (PostgreSQL/│  │   (Cache)   │  │             │         │
│  │  SQLite)    │  │             │  │             │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 Cleanup 模块 (`cleanup.py`)

#### 核心任务

| 任务类 | 目的 | 默认保留期 |
|--------|------|-----------|
| `OldCSIDataCleanup` | 清理过期CSI数据 | 30天 |
| `OldPoseDetectionCleanup` | 清理过期姿态检测结果 | 30天 |
| `OldMetricsCleanup` | 清理过期系统指标 | 7天 |
| `OldAuditLogCleanup` | 清理过期审计日志 | 90天 |
| `OrphanedSessionCleanup` | 清理孤立会话 | 7天 |
| `InvalidDataCleanup` | 清理无效/损坏数据 | 即时 |

#### 关键设计
- **分批删除**: 使用 `batch_size` (默认1000) 避免大事务锁定
- **延迟策略**: 每批删除后 `await asyncio.sleep(0.1)` 降低数据库压力
- **事务控制**: 每批独立commit，失败不影响其他批次

### 2.2 Monitoring 模块 (`monitoring.py`)

#### 监控维度

| 任务类 | 监控维度 | 采集指标 |
|--------|----------|----------|
| `SystemResourceMonitoring` | 系统资源 | CPU、内存、磁盘、网络IO |
| `DatabaseMonitoring` | 数据库 | 连接池状态、表行数、Redis连接 |
| `ApplicationMonitoring` | 应用指标 | 活跃会话数、设备数、处理状态分布 |
| `PerformanceMonitoring` | 性能指标 | 查询延迟、API响应时间、错误率 |

#### 指标存储结构
```python
{
    "name": "system_cpu_usage_percent",
    "type": "gauge",  # counter/gauge/histogram
    "value": 45.2,
    "unit": "percent",
    "component": "cpu",
    "description": "CPU usage percentage",
    "metadata": {"timestamp": "2026-01-01T00:00:00Z"}
}
```

### 2.3 Backup 模块 (`backup.py`)

#### 备份策略

| 任务类 | 备份类型 | 格式 | 保留期 |
|--------|----------|------|--------|
| `DatabaseBackup` | 全量数据库 | pg_dump + gzip | 30天 |
| `ConfigurationBackup` | 配置文件 | tar.gz | 30天 |
| `DataExportBackup` | 数据表导出 | JSON + gzip | 7天 |
| `LogsBackup` | 应用日志 | tar.gz | 30天 |

#### 备份文件命名规范
```
database_full_YYYYMMDD_HHMMSS.sql.gz
configuration_YYYYMMDD_HHMMSS.tar.gz
data_export_YYYYMMDD_HHMMSS.json.gz
logs_YYYYMMDD_HHMMSS.tar.gz
```

---

## 3. 具体技术实现

### 3.1 类层次结构

```
┌─────────────────────────────────────────────────────────────┐
│                     Base Classes                            │
├─────────────────────────────────────────────────────────────┤
│  CleanupTask        MonitoringTask        BackupTask        │
│  ─────────────────  ────────────────      ──────────        │
│  + name             + name                + name            │
│  + enabled          + enabled             + enabled         │
│  + last_run         + last_run            + last_run        │
│  + run_count        + run_count           + run_count       │
│  + error_count      + error_count         + error_count     │
│  ─────────────────  ────────────────      ──────────        │
│  + run()            + run()               + run()           │
│  + get_stats()      + get_stats()         + get_stats()     │
│  # execute()        # collect_metrics()   # execute_backup()│
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ Concrete Tasks  │  │ Concrete Tasks  │  │ Concrete Tasks  │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ OldCSIData      │  │ SystemResource  │  │ DatabaseBackup  │
│ Cleanup         │  │ Monitoring      │  │                 │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ OldPoseDetection│  │ Database        │  │ Configuration   │
│ Cleanup         │  │ Monitoring      │  │ Backup          │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ OldMetrics      │  │ Application     │  │ DataExport      │
│ Cleanup         │  │ Monitoring      │  │ Backup          │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ ...             │  │ Performance     │  │ LogsBackup      │
│                 │  │ Monitoring      │  │                 │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

### 3.2 关键流程

#### 3.2.1 清理任务执行流程

```python
# cleanup.py: OldCSIDataCleanup.execute()
async def execute(self, session: AsyncSession) -> Dict[str, Any]:
    # 1. 计算截止时间
    cutoff_date = datetime.utcnow() - timedelta(days=self.retention_days)
    
    # 2. 统计待删除记录数
    count_query = select(func.count(CSIData.id)).where(
        CSIData.created_at < cutoff_date
    )
    total_count = await session.scalar(count_query)
    
    # 3. 分批删除
    cleaned_count = 0
    while cleaned_count < total_count:
        # 3.1 获取一批ID
        id_query = select(CSIData.id).where(
            CSIData.created_at < cutoff_date
        ).limit(self.batch_size)
        
        result = await session.execute(id_query)
        ids_to_delete = [row[0] for row in result.fetchall()]
        
        # 3.2 执行删除
        delete_query = delete(CSIData).where(CSIData.id.in_(ids_to_delete))
        await session.execute(delete_query)
        await session.commit()  # 每批独立提交
        
        cleaned_count += len(ids_to_delete)
        await asyncio.sleep(0.1)  # 压力缓解
```

#### 3.2.2 监控指标采集流程

```python
# monitoring.py: SystemResourceMonitoring.collect_metrics()
async def collect_metrics(self, session: AsyncSession) -> List[Dict[str, Any]]:
    metrics = []
    timestamp = datetime.utcnow()
    
    # CPU指标 (使用psutil)
    cpu_percent = psutil.cpu_percent(interval=1)
    metrics.append({
        "name": "system_cpu_usage_percent",
        "type": "gauge",
        "value": cpu_percent,
        "unit": "percent",
        "component": "cpu",
        "description": "CPU usage percentage",
        "metadata": {"timestamp": timestamp.isoformat()}
    })
    
    # 内存指标
    memory = psutil.virtual_memory()
    metrics.extend([...])
    
    # 磁盘指标
    disk_usage = psutil.disk_usage('/')
    metrics.extend([...])
    
    # 网络指标
    network_io = psutil.net_io_counters()
    metrics.extend([...])
    
    return metrics
```

#### 3.2.3 备份任务执行流程

```python
# backup.py: DatabaseBackup.execute_backup()
async def execute_backup(self, session: AsyncSession) -> Dict[str, Any]:
    # 1. 生成备份文件名
    backup_filename = self._get_backup_filename("database_full", ".sql.gz")
    backup_path = self.backup_dir / backup_filename
    
    # 2. 构建pg_dump命令
    pg_dump_cmd = [
        "pg_dump",
        "--verbose",
        "--no-password",
        "--format=custom",
        "--compress=9",
        "--file", str(backup_path),
    ]
    
    # 3. 添加连接参数
    if self.settings.database_url:
        pg_dump_cmd.append(self.settings.database_url)
    else:
        pg_dump_cmd.extend([
            "--host", self.settings.db_host,
            "--port", str(self.settings.db_port),
            "--username", self.settings.db_user,
            "--dbname", self.settings.db_name,
        ])
    
    # 4. 设置环境变量 (密码)
    env = os.environ.copy()
    if self.settings.db_password:
        env["PGPASSWORD"] = self.settings.db_password
    
    # 5. 执行备份
    process = await asyncio.create_subprocess_exec(
        *pg_dump_cmd,
        env=env,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE
    )
    
    stdout, stderr = await process.communicate()
    
    if process.returncode != 0:
        raise Exception(f"pg_dump failed: {stderr.decode()}")
    
    # 6. 清理旧备份
    self._cleanup_old_backups("database_full_*.sql.gz", self.retention_days)
```

### 3.3 数据结构

#### 3.3.1 任务统计信息结构

```python
# 各Manager返回的统一统计格式
{
    "manager": {
        "running": bool,           # 是否正在运行
        "last_run": str | None,    # ISO格式时间戳
        "run_count": int,          # 总运行次数
        "total_cleaned": int,      # cleanup专用
        "total_backup_size_mb": float,  # backup专用
    },
    "tasks": [
        {
            "name": str,
            "enabled": bool,
            "last_run": str | None,
            "run_count": int,
            "error_count": int,
            # 任务特定字段
            "total_cleaned": int,          # cleanup
            "interval_seconds": int,       # monitoring
            "backup_directory": str,       # backup
        }
    ]
}
```

#### 3.3.2 任务执行结果结构

```python
# 单次任务执行结果
{
    "task": str,           # 任务名称
    "status": str,         # "success" | "error"
    "start_time": str,     # ISO格式
    "duration_ms": float,
    # 成功时
    "cleaned_count": int,           # cleanup
    "metrics_collected": int,       # monitoring
    "backup_size_mb": float,        # backup
    # 失败时
    "error": str | None
}
```

### 3.4 配置协议

#### 3.4.1 Settings 配置项

```python
# settings.py 中与tasks相关的配置

# 监控间隔
monitoring_interval_seconds: int = 60      # 默认60秒
cleanup_interval_seconds: int = 3600       # 默认1小时
backup_interval_seconds: int = 86400       # 默认1天

# 数据保留期
csi_data_retention_days: int = 30
pose_detection_retention_days: int = 30
metrics_retention_days: int = 7
audit_log_retention_days: int = 90
orphaned_session_threshold_days: int = 7

# 清理批次大小
cleanup_batch_size: int = 1000

# 备份保留期
database_backup_retention_days: int = 30
config_backup_retention_days: int = 30
data_export_retention_days: int = 7
logs_backup_retention_days: int = 30

# 存储路径
backup_directory: str = "./backups"
log_directory: str = "./logs"
```

#### 3.4.2 任务间隔配置

```python
# monitoring.py 中各监控任务的间隔
SystemResourceMonitoring:  settings.system_monitoring_interval
DatabaseMonitoring:        settings.database_monitoring_interval
ApplicationMonitoring:     settings.application_monitoring_interval
PerformanceMonitoring:     settings.performance_monitoring_interval
```

### 3.5 命令接口

#### 3.5.1 CLI 命令

```bash
# 运行所有任务
python -m src.cli tasks run

# 运行特定任务
python -m src.cli tasks run --task cleanup
python -m src.cli tasks run --task monitoring
python -m src.cli tasks run --task backup

# 查看任务状态
python -m src.cli tasks status
```

#### 3.5.2 程序化调用

```python
# 获取Manager实例
from src.tasks.cleanup import get_cleanup_manager
from src.tasks.monitoring import get_monitoring_manager
from src.tasks.backup import get_backup_manager

cleanup_manager = get_cleanup_manager(settings)
monitoring_manager = get_monitoring_manager(settings)
backup_manager = get_backup_manager(settings)

# 运行所有任务
result = await cleanup_manager.run_all_tasks()
result = await monitoring_manager.run_all_tasks()
result = await backup_manager.run_all_tasks()

# 运行单个任务
result = await cleanup_manager.run_task("old_csi_data_cleanup")
result = await monitoring_manager.run_task("system_resources")
result = await backup_manager.run_task("database_backup")

# 获取统计信息
stats = cleanup_manager.get_stats()
stats = monitoring_manager.get_stats()
stats = backup_manager.get_stats()

# 启停任务 (cleanup专用)
cleanup_manager.enable_task("old_csi_data_cleanup")
cleanup_manager.disable_task("old_csi_data_cleanup")
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `v1/src/tasks/cleanup.py` | 598 | 数据清理任务实现 |
| `v1/src/tasks/monitoring.py` | 772 | 系统监控任务实现 |
| `v1/src/tasks/backup.py` | 610 | 数据备份任务实现 |

### 4.2 依赖文件

| 文件路径 | 职责 |
|----------|------|
| `v1/src/config/settings.py` | 配置管理，包含所有任务相关配置项 |
| `v1/src/database/models.py` | 数据库模型定义 (Device, Session, CSIData, PoseDetection, SystemMetric, AuditLog) |
| `v1/src/database/connection.py` | 数据库连接管理，提供AsyncSession |
| `v1/src/logger.py` | 日志配置，提供get_logger |

### 4.3 调用方文件

| 文件路径 | 调用方式 | 用途 |
|----------|----------|------|
| `v1/src/commands/start.py` | `run_periodic_*` | 启动后台周期性任务 |
| `v1/src/commands/status.py` | `get_*_manager` | 获取任务状态 |
| `v1/src/cli.py` | `get_*_manager` | CLI任务管理命令 |

### 4.4 测试文件

| 文件路径 | 测试范围 |
|----------|----------|
| `v1/tests/integration/test_full_system_integration.py` | 集成测试，验证任务管理器初始化 |
| `v1/scripts/test_monitoring.py` | 监控端点测试 |

### 4.5 关键代码行引用

```python
# cleanup.py 关键行
Line 24-91:   CleanupTask 基类定义
Line 94-149:  OldCSIDataCleanup 实现
Line 152-207: OldPoseDetectionCleanup 实现
Line 210-265: OldMetricsCleanup 实现
Line 268-323: OldAuditLogCleanup 实现
Line 326-368: OrphanedSessionCleanup 实现
Line 371-433: InvalidDataCleanup 实现
Line 436-567: CleanupManager 管理器
Line 573-598: get_cleanup_manager 工厂函数

# monitoring.py 关键行
Line 23-101:  MonitoringTask 基类定义
Line 104-322: SystemResourceMonitoring 实现
Line 325-437: DatabaseMonitoring 实现
Line 440-555: ApplicationMonitoring 实现
Line 558-624: PerformanceMonitoring 实现
Line 627-741: MonitoringManager 管理器
Line 747-772: get_monitoring_manager 工厂函数

# backup.py 关键行
Line 26-117:  BackupTask 基类定义
Line 119-181: DatabaseBackup 实现
Line 184-281: ConfigurationBackup 实现
Line 284-374: DataExportBackup 实现
Line 377-431: LogsBackup 实现
Line 434-579: BackupManager 管理器
Line 585-610: get_backup_manager 工厂函数
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 用途 | 版本要求 |
|------|------|----------|
| `psutil` | 系统资源采集 | >=5.9.0 |
| `sqlalchemy` | 数据库ORM | >=2.0.0 |
| `asyncpg` | PostgreSQL异步驱动 | >=0.28.0 |
| `aiosqlite` | SQLite异步驱动 | >=0.19.0 |
| `redis` | Redis客户端 | >=4.6.0 |

### 5.2 系统命令依赖

| 命令 | 用途 | 所在模块 |
|------|------|----------|
| `pg_dump` | PostgreSQL备份 | backup.py |
| `tar` | 归档压缩 | backup.py |

### 5.3 数据库交互

```python
# 依赖的数据库模型 (from src.database.models)
Device          # cleanup, monitoring
Session         # cleanup, monitoring
CSIData         # cleanup, monitoring, backup
PoseDetection   # cleanup, monitoring, backup
SystemMetric    # cleanup, monitoring (写入)
AuditLog        # cleanup
```

### 5.4 数据库连接池交互

```python
# 通过 DatabaseManager 获取连接
from src.database.connection import get_database_manager

db_manager = get_database_manager(settings)

# 获取异步会话
async with db_manager.get_async_session() as session:
    # 执行数据库操作
    ...

# 获取连接统计
stats = await db_manager.get_connection_stats()
# 返回: {"postgresql": {...}, "redis": {...}}
```

### 5.5 配置依赖

```python
# settings.py 中的关键配置依赖关系

# cleanup 依赖
_cleanup_settings = [
    "csi_data_retention_days",
    "pose_detection_retention_days",
    "metrics_retention_days",
    "audit_log_retention_days",
    "orphaned_session_threshold_days",
    "cleanup_batch_size",
]

# monitoring 依赖
_monitoring_settings = [
    "monitoring_interval_seconds",
    "system_monitoring_interval",
    "database_monitoring_interval",
    "application_monitoring_interval",
    "performance_monitoring_interval",
]

# backup 依赖
_backup_settings = [
    "backup_interval_seconds",
    "backup_directory",
    "database_backup_retention_days",
    "config_backup_retention_days",
    "data_export_retention_days",
    "logs_backup_retention_days",
    "log_directory",
    "database_url",  # 或 db_host, db_port, db_name, db_user, db_password
]
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发执行风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| 重复执行 | `running` 标志检查非原子操作 | 极端情况下可能并发执行同一任务 |
| 竞态条件 | 多worker部署时Manager单例可能失效 | 任务重复执行 |

**缓解措施**:
```python
# 当前实现使用简单标志检查
if self.running:
    return {"status": "already_running", ...}
self.running = True  # 非原子操作

# 建议: 使用数据库级锁或分布式锁
```

#### 6.1.2 数据库压力风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| 大表清理 | 首次清理时可能删除大量数据 | 长时间锁定表，影响在线服务 |
| 监控查询 | 表行数统计可能缓慢 | 大表时影响性能 |

**缓解措施**:
- 已实施分批删除 (batch_size=1000)
- 已实施延迟策略 (sleep 0.1s)
- 建议: 添加索引优化，考虑分区表

#### 6.1.3 备份失败风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| pg_dump不可用 | 生产环境未安装PostgreSQL客户端 | 数据库备份失败 |
| 磁盘空间不足 | 备份文件占用大量空间 | 备份失败或系统崩溃 |

**缓解措施**:
- 建议: 添加备份前磁盘空间检查
- 建议: 添加pg_dump可用性检查

### 6.2 边界情况

#### 6.2.1 配置边界

```python
# retention_days <= 0 时禁用清理
if self.retention_days <= 0:
    return {"cleaned_count": 0, "message": "Retention disabled"}

# interval_seconds <= 0 时禁用后台任务
if settings.cleanup_interval_seconds > 0:
    task = asyncio.create_task(run_periodic_cleanup(settings))
```

#### 6.2.2 数据边界

```python
# 孤立会话清理的边界条件
orphaned_sessions_query = select(Session.id).where(
    and_(
        Session.created_at < cutoff_date,
        Session.status.in_("completed", "failed", "cancelled"),
        ~Session.id.in_(select(CSIData.session_id)),
        ~Session.id.in_(select(PoseDetection.session_id))
    )
)
```

#### 6.2.3 错误边界

```python
# 异常处理模式
try:
    result = await task.run(session)
except Exception as e:
    logger.error(f"Task failed: {e}", exc_info=True)
    return {
        "status": "error",
        "error": str(e),
        # 确保返回结构一致
    }
```

### 6.3 改进建议

#### 6.3.1 高优先级

| 建议 | 理由 | 实现复杂度 |
|------|------|-----------|
| 添加任务执行锁 | 防止多实例重复执行 | 中 |
| 备份前磁盘检查 | 避免磁盘耗尽 | 低 |
| 监控指标采样优化 | 大表COUNT(*)性能差 | 中 |

#### 6.3.2 中优先级

| 建议 | 理由 | 实现复杂度 |
|------|------|-----------|
| 任务执行历史记录 | 便于审计和故障排查 | 中 |
| 备份文件校验 | 确保备份完整性 | 中 |
| 清理任务进度报告 | 大清理操作时可见进度 | 低 |

#### 6.3.3 低优先级

| 建议 | 理由 | 实现复杂度 |
|------|------|-----------|
| 增量备份支持 | 减少备份时间和空间 | 高 |
| 监控指标聚合 | 减少历史数据量 | 中 |
| 任务配置热更新 | 无需重启修改配置 | 中 |

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ⭐⭐⭐⭐⭐ | 清晰的类结构，良好的注释 |
| 可维护性 | ⭐⭐⭐⭐ | 统一的基类设计，易于扩展 |
| 健壮性 | ⭐⭐⭐⭐ | 完善的异常处理，但有并发隐患 |
| 性能 | ⭐⭐⭐ | 分批处理良好，但监控查询可优化 |
| 测试覆盖 | ⭐⭐ | 缺乏单元测试，仅有集成测试 |

---

## 7. 附录

### 7.1 任务执行时序图

```
┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌──────────┐
│  CLI    │     │   Manager   │     │    Task     │     │ Database │
└────┬────┘     └──────┬──────┘     └──────┬──────┘     └────┬─────┘
     │                 │                   │                 │
     │ run_all_tasks() │                   │                 │
     │────────────────>│                   │                 │
     │                 │                   │                 │
     │                 │──┐                │                 │
     │                 │  │ for each task  │                 │
     │                 │<─┘                │                 │
     │                 │                   │                 │
     │                 │ run(session)      │                 │
     │                 │──────────────────>│                 │
     │                 │                   │                 │
     │                 │                   │ execute()       │
     │                 │                   │────────────────>│
     │                 │                   │                 │
     │                 │                   │<────────────────│
     │                 │                   │                 │
     │                 │<──────────────────│                 │
     │                 │                   │                 │
     │<────────────────│                   │                 │
     │                 │                   │                 │
```

### 7.2 文件引用索引

```
v1/src/tasks/
├── cleanup.py          # 598 lines, 数据清理
├── monitoring.py       # 772 lines, 系统监控
└── backup.py           # 610 lines, 数据备份

Dependencies:
v1/src/config/settings.py       # 配置
v1/src/database/models.py       # 模型
v1/src/database/connection.py   # 连接
v1/src/logger.py                # 日志

Callers:
v1/src/commands/start.py        # 启动后台任务
v1/src/commands/status.py       # 获取任务状态
v1/src/cli.py                   # CLI命令
```

---

*文档生成时间: 2026-04-05*
*研究范围: v1/src/tasks/*
*不包含: README, docs, Docs 等文档目录*
