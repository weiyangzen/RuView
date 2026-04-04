# v1/src/tasks 目录深度研究文档

**研究范围**: `v1/src/tasks/*`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 整体定位

`v1/src/tasks` 目录是 WiFi-DensePose API 的**后台任务管理模块**，负责系统的自动化运维、数据生命周期管理和系统监控。该模块采用**策略模式（Strategy Pattern）**和**管理器模式（Manager Pattern）**设计，提供可扩展、可配置的后台任务执行框架。

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **数据清理** | 自动化清理过期 CSI 数据、姿态检测结果、系统指标、审计日志和孤立会话 |
| **系统监控** | 收集系统资源（CPU/内存/磁盘/网络）、数据库性能、应用状态和性能指标 |
| **数据备份** | 执行数据库备份、配置备份、数据导出和日志备份，支持自动保留策略 |
| **任务调度** | 提供周期性任务执行框架，支持异步并发和优雅关闭 |

### 1.3 运行场景

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose API 系统                      │
├─────────────────────────────────────────────────────────────────┤
│  主服务进程                                                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  API Server │  │  WebSocket  │  │   Services  │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
│         └─────────────────┴─────────────────┘                   │
│                           │                                     │
│                    ┌──────┴──────┐                             │
│                    │ Orchestrator │                             │
│                    └──────┬──────┘                             │
│                           │                                     │
│         ┌─────────────────┼─────────────────┐                   │
│         ▼                 ▼                 ▼                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   Cleanup   │  │  Monitoring │  │    Backup   │             │
│  │   Task      │  │    Task     │  │    Task     │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│         │                 │                 │                   │
│         ▼                 ▼                 ▼                   │
│  ┌─────────────────────────────────────────────────┐           │
│  │              PostgreSQL / SQLite                 │           │
│  └─────────────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 清理任务 (cleanup.py)

#### 目的
防止数据库无限增长，通过可配置的数据保留策略自动清理过期数据，确保系统长期稳定运行。

#### 功能清单

| 任务类 | 目的 | 清理对象 |
|-------|------|---------|
| `OldCSIDataCleanup` | 清理过期 CSI 数据 | `CSIData` 表中超过 `csi_data_retention_days` 的记录 |
| `OldPoseDetectionCleanup` | 清理过期姿态检测结果 | `PoseDetection` 表中超过 `pose_detection_retention_days` 的记录 |
| `OldMetricsCleanup` | 清理过期系统指标 | `SystemMetric` 表中超过 `metrics_retention_days` 的记录 |
| `OldAuditLogCleanup` | 清理过期审计日志 | `AuditLog` 表中超过 `audit_log_retention_days` 的记录 |
| `OrphanedSessionCleanup` | 清理孤立会话 | 无关联 CSI 数据或姿态检测的已完成/失败/取消会话 |
| `InvalidDataCleanup` | 清理无效数据 | `is_valid=false` 或字段值异常的 CSI/Pose 记录 |

### 2.2 监控任务 (monitoring.py)

#### 目的
实时收集系统和应用指标，支持性能分析、容量规划和故障预警。

#### 功能清单

| 任务类 | 目的 | 收集指标 |
|-------|------|---------|
| `SystemResourceMonitoring` | 监控系统资源 | CPU 使用率/频率、内存使用、磁盘使用/IO、网络 IO |
| `DatabaseMonitoring` | 监控数据库性能 | 连接池状态、Redis 连接状态、表行数统计 |
| `ApplicationMonitoring` | 监控应用状态 | 运行时间、活跃会话数、活跃设备数、每小时数据处理量 |
| `PerformanceMonitoring` | 监控性能指标 | 数据库查询响应时间、API 响应时间、错误率统计 |

### 2.3 备份任务 (backup.py)

#### 目的
确保数据安全性和可恢复性，支持灾难恢复和合规审计需求。

#### 功能清单

| 任务类 | 目的 | 备份内容 |
|-------|------|---------|
| `DatabaseBackup` | 数据库全量备份 | 使用 `pg_dump` 创建 PostgreSQL 压缩备份 |
| `ConfigurationBackup` | 配置备份 | 备份 `settings.py`、`.env`、`pyproject.toml` 等配置文件 |
| `DataExportBackup` | 数据导出 | 导出最近 7 天的设备和会话数据为 JSON 格式 |
| `LogsBackup` | 日志备份 | 打包备份应用日志目录 |

---

## 3. 具体技术实现

### 3.1 架构设计

#### 3.1.1 类层次结构

```
┌─────────────────────────────────────────────────────────────────┐
│                      Base Task Class                            │
├─────────────────────────────────────────────────────────────────┤
│  CleanupTask (cleanup.py)                                       │
│  ├── OldCSIDataCleanup                                          │
│  ├── OldPoseDetectionCleanup                                    │
│  ├── OldMetricsCleanup                                          │
│  ├── OldAuditLogCleanup                                         │
│  ├── OrphanedSessionCleanup                                     │
│  └── InvalidDataCleanup                                         │
├─────────────────────────────────────────────────────────────────┤
│  MonitoringTask (monitoring.py)                                 │
│  ├── SystemResourceMonitoring                                   │
│  ├── DatabaseMonitoring                                         │
│  ├── ApplicationMonitoring                                      │
│  └── PerformanceMonitoring                                      │
├─────────────────────────────────────────────────────────────────┤
│  BackupTask (backup.py)                                         │
│  ├── DatabaseBackup                                             │
│  ├── ConfigurationBackup                                        │
│  ├── DataExportBackup                                           │
│  └── LogsBackup                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 管理器模式

每个任务模块都包含一个对应的管理器类：

- `CleanupManager`: 管理所有清理任务的执行、状态跟踪和启停控制
- `MonitoringManager`: 管理所有监控任务的执行和指标收集
- `BackupManager`: 管理所有备份任务的执行和备份文件管理

### 3.2 关键流程

#### 3.2.1 任务执行流程

```python
# 通用任务执行流程（以 CleanupTask 为例）
async def run(self, session: AsyncSession) -> Dict[str, Any]:
    start_time = datetime.utcnow()
    
    try:
        # 1. 记录开始日志
        logger.info(f"Starting cleanup task: {self.name}")
        
        # 2. 执行具体任务逻辑
        result = await self.execute(session)
        
        # 3. 更新统计信息
        self.last_run = start_time
        self.run_count += 1
        
        # 4. 记录成功日志
        logger.info(f"Cleanup task {self.name} completed")
        
        # 5. 返回标准化结果
        return {
            "task": self.name,
            "status": "success",
            "start_time": start_time.isoformat(),
            "duration_ms": ...,
            **result
        }
        
    except Exception as e:
        # 6. 错误处理
        self.error_count += 1
        logger.error(f"Cleanup task {self.name} failed: {e}", exc_info=True)
        
        return {
            "task": self.name,
            "status": "error",
            "error": str(e),
            ...
        }
```

#### 3.2.2 批量删除流程（cleanup.py）

```python
# 批量删除防止内存溢出
async def execute(self, session: AsyncSession) -> Dict[str, Any]:
    # 1. 计算截止日期
    cutoff_date = datetime.utcnow() - timedelta(days=self.retention_days)
    
    # 2. 统计待删除记录数
    count_query = select(func.count(CSIData.id)).where(
        CSIData.created_at < cutoff_date
    )
    total_count = await session.scalar(count_query)
    
    # 3. 分批删除
    cleaned_count = 0
    while cleaned_count < total_count:
        # 3.1 获取一批 ID
        id_query = select(CSIData.id).where(
            CSIData.created_at < cutoff_date
        ).limit(self.batch_size)
        
        result = await session.execute(id_query)
        ids_to_delete = [row[0] for row in result.fetchall()]
        
        # 3.2 执行删除
        delete_query = delete(CSIData).where(CSIData.id.in_(ids_to_delete))
        await session.execute(delete_query)
        await session.commit()
        
        cleaned_count += len(ids_to_delete)
        
        # 3.3 短暂休眠避免数据库过载
        await asyncio.sleep(0.1)
```

#### 3.2.3 指标收集流程（monitoring.py）

```python
# 系统资源监控实现
async def collect_metrics(self, session: AsyncSession) -> List[Dict[str, Any]]:
    metrics = []
    timestamp = datetime.utcnow()
    
    # CPU 指标
    cpu_percent = psutil.cpu_percent(interval=1)
    metrics.append({
        "name": "system_cpu_usage_percent",
        "type": "gauge",
        "value": cpu_percent,
        "unit": "percent",
        "component": "cpu",
        "metadata": {"timestamp": timestamp.isoformat()}
    })
    
    # 内存指标
    memory = psutil.virtual_memory()
    metrics.extend([...])
    
    # 存储到数据库
    for metric_data in metrics:
        metric = SystemMetric(...)
        session.add(metric)
    
    await session.commit()
    return metrics
```

#### 3.2.4 备份执行流程（backup.py）

```python
# 数据库备份实现
async def execute_backup(self, session: AsyncSession) -> Dict[str, Any]:
    # 1. 生成备份文件名
    backup_filename = self._get_backup_filename("database_full", ".sql.gz")
    backup_path = self.backup_dir / backup_filename
    
    # 2. 构建 pg_dump 命令
    pg_dump_cmd = [
        "pg_dump",
        "--verbose",
        "--no-password",
        "--format=custom",
        "--compress=9",
        "--file", str(backup_path),
        self.settings.database_url or f"postgresql://..."
    ]
    
    # 3. 设置环境变量（密码）
    env = os.environ.copy()
    if self.settings.db_password:
        env["PGPASSWORD"] = self.settings.db_password
    
    # 4. 异步执行备份
    process = await asyncio.create_subprocess_exec(
        *pg_dump_cmd,
        env=env,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE
    )
    
    stdout, stderr = await process.communicate()
    
    # 5. 验证结果
    if process.returncode != 0:
        raise Exception(f"pg_dump failed: {stderr.decode()}")
    
    # 6. 清理旧备份
    self._cleanup_old_backups("database_full_*.sql.gz", self.retention_days)
    
    return {"backup_file": backup_filename, "backup_size_mb": ...}
```

### 3.3 数据结构

#### 3.3.1 任务基类属性

```python
class CleanupTask:
    def __init__(self, name: str, settings: Settings):
        self.name = str                    # 任务唯一标识
        self.settings = Settings           # 应用配置
        self.enabled = True                # 是否启用
        self.last_run = datetime/None      # 上次执行时间
        self.run_count = int               # 执行次数
        self.error_count = int             # 错误次数
        self.total_cleaned = int           # 清理总数（仅 CleanupTask）
```

#### 3.3.2 任务执行结果格式

```python
# 成功结果
{
    "task": "old_csi_data_cleanup",
    "status": "success",
    "start_time": "2026-04-05T05:23:25.738311",
    "duration_ms": 1250.5,
    "cleaned_count": 10000,
    "retention_days": 30,
    "cutoff_date": "2026-03-06T05:23:25.738311"
}

# 错误结果
{
    "task": "old_csi_data_cleanup",
    "status": "error",
    "start_time": "2026-04-05T05:23:25.738311",
    "duration_ms": 150.2,
    "error": "Database connection timeout",
    "cleaned_count": 0
}
```

#### 3.3.3 管理器统计信息

```python
# CleanupManager.get_stats() 返回格式
{
    "manager": {
        "running": False,
        "last_run": "2026-04-05T05:00:00",
        "run_count": 100,
        "total_cleaned": 500000
    },
    "tasks": [
        {
            "name": "old_csi_data_cleanup",
            "enabled": True,
            "last_run": "2026-04-05T05:00:00",
            "run_count": 100,
            "error_count": 2,
            "total_cleaned": 300000
        },
        ...
    ]
}
```

### 3.4 配置协议

#### 3.4.1 相关配置项（来自 settings.py）

```python
# 清理配置
class Settings(BaseSettings):
    csi_data_retention_days: int = 30           # CSI 数据保留天数
    pose_detection_retention_days: int = 30     # 姿态检测保留天数
    metrics_retention_days: int = 7             # 指标保留天数
    audit_log_retention_days: int = 90          # 审计日志保留天数
    orphaned_session_threshold_days: int = 7    # 孤立会话阈值
    cleanup_batch_size: int = 1000              # 清理批大小
    cleanup_interval_seconds: int = 3600        # 清理间隔（1小时）
    
    # 监控配置
    monitoring_interval_seconds: int = 60       # 监控间隔（1分钟）
    system_monitoring_interval: int = 60
    database_monitoring_interval: int = 60
    application_monitoring_interval: int = 60
    performance_monitoring_interval: int = 60
    
    # 备份配置
    backup_interval_seconds: int = 86400        # 备份间隔（24小时）
    backup_directory: str = "./backups"
    database_backup_retention_days: int = 30
    config_backup_retention_days: int = 90
    data_export_retention_days: int = 30
    logs_backup_retention_days: int = 30
```

### 3.5 命令接口

#### 3.5.1 CLI 命令（来自 cli.py）

```bash
# 运行后台任务
python -m src.cli tasks run              # 运行所有任务
python -m src.cli tasks run --task cleanup     # 仅运行清理任务
python -m src.cli tasks run --task monitoring  # 仅运行监控任务
python -m src.cli tasks run --task backup      # 仅运行备份任务

# 查看任务状态
python -m src.cli tasks status
```

#### 3.5.2 程序化调用

```python
# 获取管理器实例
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
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 说明 |
|---------|------|------|
| `v1/src/tasks/cleanup.py` | 598 | 清理任务实现 |
| `v1/src/tasks/monitoring.py` | 772 | 监控任务实现 |
| `v1/src/tasks/backup.py` | 610 | 备份任务实现 |

### 4.2 配置文件

| 文件路径 | 相关配置 |
|---------|---------|
| `v1/src/config/settings.py` | 所有任务相关的配置项定义（清理/监控/备份间隔、保留天数等） |

### 4.3 调用方文件

| 文件路径 | 调用方式 | 说明 |
|---------|---------|------|
| `v1/src/commands/start.py` | `run_periodic_*` | 服务启动时创建后台任务（L159-177） |
| `v1/src/cli.py` | `get_*_manager` | CLI 命令调用任务（L316-377） |
| `v1/src/commands/status.py` | `get_*_manager` | 状态命令获取任务统计（L200-224） |

### 4.4 依赖文件

| 文件路径 | 依赖关系 |
|---------|---------|
| `v1/src/database/models.py` | 操作 `CSIData`, `PoseDetection`, `SystemMetric`, `AuditLog`, `Session`, `Device` 模型 |
| `v1/src/database/connection.py` | 通过 `get_database_manager` 获取数据库连接 |
| `v1/src/config/settings.py` | 通过 `Settings` 类获取配置 |
| `v1/src/logger.py` | 通过 `get_logger` 获取日志记录器 |

### 4.5 测试文件

| 文件路径 | 测试内容 |
|---------|---------|
| `v1/tests/integration/test_full_system_integration.py` | 集成测试背景任务（L19-21, L205-233） |
| `v1/scripts/test_monitoring.py` | 监控功能测试脚本 |

### 4.6 关键代码行引用

```
# 周期性任务入口函数
v1/src/tasks/cleanup.py:581     async def run_periodic_cleanup(settings: Settings)
v1/src/tasks/monitoring.py:755  async def run_periodic_monitoring(settings: Settings)
v1/src/tasks/backup.py:593      async def run_periodic_backup(settings: Settings)

# 管理器单例获取
v1/src/tasks/cleanup.py:573     def get_cleanup_manager(settings: Settings)
v1/src/tasks/monitoring.py:747  def get_monitoring_manager(settings: Settings)
v1/src/tasks/backup.py:585      def get_backup_manager(settings: Settings)

# 启动命令中的任务初始化
v1/src/commands/start.py:159    from src.tasks.cleanup import run_periodic_cleanup
v1/src/commands/start.py:167    from src.tasks.monitoring import run_periodic_monitoring
v1/src/commands/start.py:175    from src.tasks.backup import run_periodic_backup
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 模块/库 | 用途 |
|---------|--------|------|
| 系统监控 | `psutil` | CPU、内存、磁盘、网络指标收集 |
| 数据库 | `sqlalchemy` | ORM 操作和原始 SQL 执行 |
| 异步 | `asyncio` | 异步任务执行和并发控制 |
| 压缩 | `gzip` | 备份文件压缩 |
| 归档 | `tar` (系统命令) | 配置和日志打包 |
| 数据库备份 | `pg_dump` (系统命令) | PostgreSQL 备份 |

### 5.2 数据库交互

#### 5.2.1 涉及的表

```sql
-- 清理任务操作
DELETE FROM csi_data WHERE created_at < cutoff_date;
DELETE FROM pose_detections WHERE created_at < cutoff_date;
DELETE FROM system_metrics WHERE created_at < cutoff_date;
DELETE FROM audit_logs WHERE created_at < cutoff_date;
DELETE FROM sessions WHERE status IN ('completed', 'failed', 'cancelled') 
  AND id NOT IN (SELECT session_id FROM csi_data)
  AND id NOT IN (SELECT session_id FROM pose_detections);

-- 监控任务操作
INSERT INTO system_metrics (metric_name, metric_type, value, unit, ...);
SELECT COUNT(*) FROM devices/sessions/csi_data/pose_detections/system_metrics;

-- 备份任务操作
-- 使用 pg_dump 导出整个数据库
-- 或 SELECT * 导出特定表数据到 JSON
```

#### 5.2.2 事务处理

```python
# 每个批处理使用独立事务
await session.execute(delete_query)
await session.commit()

# 监控任务批量提交
for metric_data in metrics:
    metric = SystemMetric(...)
    session.add(metric)
await session.commit()
```

### 5.3 文件系统交互

```python
# 备份目录结构
./backups/
├── database_full_20260405_052325.sql.gz
├── configuration_20260405_052330.tar.gz
├── data_export_20260405_052335.json.gz
└── logs_20260405_052340.tar.gz
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体风险 | 影响 | 当前缓解措施 |
|---------|---------|------|-------------|
| **并发安全** | 多任务同时执行可能导致数据库连接池耗尽 | 高 | 使用单例管理器，`_running` 标志防止并发执行 |
| **内存溢出** | 大量数据一次性加载到内存 | 高 | 批量删除（batch_size=1000），每次处理后休眠 0.1s |
| **磁盘空间** | 备份文件无限增长 | 中 | 自动清理旧备份（retention_days 配置） |
| **数据库锁** | 长时间删除操作可能锁定表 | 中 | 小批量删除，频繁提交 |
| **密码泄露** | pg_dump 通过环境变量传递密码 | 中 | 使用 PGPASSWORD 环境变量，避免命令行暴露 |
| **任务堆积** | 任务执行时间超过间隔时间 | 中 | `_running` 标志跳过重叠执行 |

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| `retention_days <= 0` | 禁用该类清理（直接返回 cleaned_count=0） |
| 数据库连接失败 | 记录错误，返回 error 状态，不中断其他任务 |
| 备份目录不存在 | 自动创建（`mkdir(parents=True, exist_ok=True)`） |
| 无数据可清理 | 正常返回，cleaned_count=0 |
| 任务已在运行 | 返回 `{"status": "already_running"}` |
| 进程信号中断 | 通过 `asyncio.CancelledError` 捕获，优雅退出 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **添加任务超时机制**
   ```python
   # 建议实现
   async with asyncio.timeout(300):  # 5分钟超时
       result = await task.run(session)
   ```

2. **实现任务重试机制**
   ```python
   # 建议实现指数退避重试
   for attempt in range(max_retries):
       try:
           return await self.execute(session)
       except Exception as e:
           if attempt < max_retries - 1:
               await asyncio.sleep(2 ** attempt)
           else:
               raise
   ```

3. **添加任务执行锁（分布式）**
   - 当前仅进程内 `_running` 标志
   - 建议添加 Redis 分布式锁，支持多实例部署

#### 6.3.2 中优先级

4. **优化批量删除性能**
   - 当前使用 `id IN (...)` 方式
   - 建议考虑使用 `DELETE ... LIMIT`（如果数据库支持）
   - 或考虑分区表按时间分区，直接删除分区

5. **备份文件校验**
   ```python
   # 建议添加备份完整性校验
   def verify_backup(backup_path: Path) -> bool:
       # 计算校验和、测试解压/恢复等
       pass
   ```

6. **监控指标持久化优化**
   - 当前每条指标一个 INSERT
   - 建议批量插入或使用 COPY 命令

#### 6.3.3 低优先级

7. **支持更多备份存储后端**
   - 当前仅本地文件系统
   - 建议支持 S3、GCS、Azure Blob 等云存储

8. **任务执行历史记录**
   - 当前仅内存中的 `run_count` 和 `last_run`
   - 建议持久化到数据库，支持历史查询

9. **动态配置更新**
   - 当前配置仅在启动时加载
   - 建议支持运行时热更新（如通过信号或配置中心）

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★☆ | 结构清晰，命名规范，有详细注释 |
| 可维护性 | ★★★★☆ | 策略模式设计良好，易于扩展新任务 |
| 健壮性 | ★★★☆☆ | 基本错误处理完善，但缺少超时和重试 |
| 性能 | ★★★☆☆ | 批量处理合理，但监控任务每次全量 INSERT |
| 测试覆盖 | ★★☆☆☆ | 依赖集成测试，缺少单元测试 |

---

## 7. 附录

### 7.1 任务执行时序图

```
┌─────────┐     ┌─────────────────┐     ┌─────────────┐     ┌──────────┐
│  Start  │     │ CleanupManager  │     │ CleanupTask │     │ Database │
└────┬────┘     └────────┬────────┘     └──────┬──────┘     └────┬─────┘
     │                   │                     │                 │
     │ run_all_tasks()   │                     │                 │
     │──────────────────>│                     │                 │
     │                   │                     │                 │
     │                   │────┐                │                 │
     │                   │    │ check running  │                 │
     │                   │<───┘                │                 │
     │                   │                     │                 │
     │                   │ run(session)        │                 │
     │                   │────────────────────>│                 │
     │                   │                     │                 │
     │                   │                     │────┐            │
     │                   │                     │    │ execute()  │
     │                   │                     │<───┘            │
     │                   │                     │                 │
     │                   │                     │ SQL operations  │
     │                   │                     │────────────────>│
     │                   │                     │                 │
     │                   │                     │ results         │
     │                   │                     │<────────────────│
     │                   │                     │                 │
     │                   │ result              │                 │
     │                   │<────────────────────│                 │
     │                   │                     │                 │
     │ final result      │                     │                 │
     │<──────────────────│                     │                 │
     │                   │                     │                 │
```

### 7.2 配置示例

```python
# .env 文件示例
# 清理配置
CSI_DATA_RETENTION_DAYS=30
POSE_DETECTION_RETENTION_DAYS=30
METRICS_RETENTION_DAYS=7
AUDIT_LOG_RETENTION_DAYS=90
CLEANUP_INTERVAL_SECONDS=3600
CLEANUP_BATCH_SIZE=1000

# 监控配置
MONITORING_INTERVAL_SECONDS=60

# 备份配置
BACKUP_INTERVAL_SECONDS=86400
BACKUP_DIRECTORY=./backups
DATABASE_BACKUP_RETENTION_DAYS=30
```

---

*文档结束*
