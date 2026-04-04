# v1/src/tasks 目录深度研究报告

## 1. 场景与职责

### 1.1 模块定位

`v1/src/tasks` 是 WiFi-DensePose API 的后台任务管理模块，负责系统运行时的**维护性工作**，包括：
- **数据清理 (Cleanup)**：定期清理过期数据，防止数据库无限增长
- **系统监控 (Monitoring)**：收集系统和应用指标，用于运维和告警
- **数据备份 (Backup)**：定期备份数据库、配置和日志

### 1.2 业务场景

该模块服务于以下业务场景：

| 场景 | 说明 |
|------|------|
| CSI 数据生命周期管理 | WiFi CSI 数据量大，需要自动清理过期数据 |
| 姿态检测记录归档 | 姿态检测结果需要定期清理或备份 |
| 系统健康监控 | 监控 CPU、内存、磁盘、数据库连接池等 |
| 灾难恢复 | 定期备份数据库和配置，支持故障恢复 |
| 审计合规 | 审计日志保留策略管理 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose API                        │
├─────────────────────────────────────────────────────────────┤
│  CLI Layer        │  src/cli.py, src/commands/*.py           │
├───────────────────┼──────────────────────────────────────────┤
│  Task Layer       │  src/tasks/backup.py                     │
│  (Background)     │  src/tasks/cleanup.py                    │
│                   │  src/tasks/monitoring.py                 │
├───────────────────┼──────────────────────────────────────────┤
│  Service Layer    │  src/services/orchestrator.py            │
├───────────────────┼──────────────────────────────────────────┤
│  Data Layer       │  src/database/models.py                  │
│                   │  src/database/connection.py              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 backup.py - 数据备份

**核心功能**：
1. **DatabaseBackup** - 使用 `pg_dump` 进行 PostgreSQL 全量备份
2. **ConfigurationBackup** - 备份配置文件（settings.py, .env, docker-compose.yml 等）
3. **DataExportBackup** - 导出核心数据表为 JSON 格式（近7天数据）
4. **LogsBackup** - 打包日志目录

**备份策略**：
- 支持保留策略（retention_days）自动清理旧备份
- 备份文件命名规范：`{prefix}_{timestamp}.{extension}`
- 支持压缩（gzip、tar.gz）

### 2.2 cleanup.py - 数据清理

**核心功能**：
1. **OldCSIDataCleanup** - 清理过期 CSI 数据（默认30天）
2. **OldPoseDetectionCleanup** - 清理过期姿态检测记录
3. **OldMetricsCleanup** - 清理过期系统指标
4. **OldAuditLogCleanup** - 清理过期审计日志
5. **OrphanedSessionCleanup** - 清理孤立会话（无关联数据的会话）
6. **InvalidDataCleanup** - 清理无效/损坏数据记录

**清理策略**：
- 分批删除（batch_size=1000），避免数据库锁表
- 每次批次间延迟 0.1 秒，降低数据库压力
- 支持通过配置完全禁用某类清理

### 2.3 monitoring.py - 系统监控

**核心功能**：
1. **SystemResourceMonitoring** - 系统资源监控（CPU、内存、磁盘、网络）
2. **DatabaseMonitoring** - 数据库连接池和表行数监控
3. **ApplicationMonitoring** - 应用级指标（活跃会话、设备数、处理状态）
4. **PerformanceMonitoring** - 性能指标（查询响应时间、错误率）

**监控数据模型**：
所有指标存储到 `SystemMetric` 表，支持 Prometheus 格式导出。

---

## 3. 具体技术实现

### 3.1 类层次结构

三个模块采用统一的**模板方法模式**设计：

```python
# 基类定义（以 CleanupTask 为例）
class CleanupTask:
    def __init__(self, name: str, settings: Settings)
    async def execute(self, session: AsyncSession) -> Dict[str, Any]  # 子类实现
    async def run(self, session: AsyncSession) -> Dict[str, Any]      # 模板方法
    def get_stats(self) -> Dict[str, Any]

# 具体任务类
class OldCSIDataCleanup(CleanupTask):
    async def execute(self, session: AsyncSession) -> Dict[str, Any]

# 管理器类
class CleanupManager:
    def __init__(self, settings: Settings)
    def _initialize_tasks(self) -> List[CleanupTask]
    async def run_all_tasks(self) -> Dict[str, Any]
    async def run_task(self, task_name: str) -> Dict[str, Any]
    def get_stats(self) -> Dict[str, Any]
```

### 3.2 关键流程

#### 3.2.1 任务执行流程

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Manager    │────▶│  Task.run()  │────▶│Task.execute()│
│ run_all_tasks│     │(error handle)│     │(business logic)
└──────────────┘     └──────────────┘     └──────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │  Record Stats│
                    │  Log Result  │
                    └──────────────┘
```

#### 3.2.2 周期性执行流程

```python
# 以 cleanup 为例
async def run_periodic_cleanup(settings: Settings):
    cleanup_manager = get_cleanup_manager(settings)
    while True:
        try:
            await cleanup_manager.run_all_tasks()
            await asyncio.sleep(settings.cleanup_interval_seconds)
        except asyncio.CancelledError:
            break
        except Exception as e:
            logger.error(f"Periodic cleanup error: {e}")
            await asyncio.sleep(60)  # 错误后等待1分钟重试
```

#### 3.2.3 批量删除流程（cleanup.py）

```python
# 分批删除实现细节
cleaned_count = 0
while cleaned_count < total_count:
    # 1. 查询一批 ID
    id_query = select(CSIData.id).where(
        CSIData.created_at < cutoff_date
    ).limit(self.batch_size)
    
    result = await session.execute(id_query)
    ids_to_delete = [row[0] for row in result.fetchall()]
    
    if not ids_to_delete:
        break
    
    # 2. 执行删除
    delete_query = delete(CSIData).where(CSIData.id.in_(ids_to_delete))
    await session.execute(delete_query)
    await session.commit()
    
    # 3. 延迟避免数据库压力
    await asyncio.sleep(0.1)
```

### 3.3 数据结构

#### 3.3.1 任务执行结果结构

```python
# Cleanup 任务结果
{
    "task": "old_csi_data_cleanup",
    "status": "success",  # 或 "error"
    "start_time": "2024-01-15T10:30:00",
    "duration_ms": 1500,
    "cleaned_count": 5000,
    "retention_days": 30,
    "cutoff_date": "2023-12-16T10:30:00"
}

# Monitoring 任务结果
{
    "task": "system_resources",
    "status": "success",
    "start_time": "2024-01-15T10:30:00",
    "duration_ms": 500,
    "metrics_collected": 15
}

# Backup 任务结果
{
    "task": "database_backup",
    "status": "success",
    "start_time": "2024-01-15T10:30:00",
    "duration_ms": 5000,
    "backup_file": "database_full_20240115_103000.sql.gz",
    "backup_path": "/app/backups/database_full_20240115_103000.sql.gz",
    "backup_size_mb": 150.5,
    "retention_days": 7
}
```

#### 3.3.2 Manager 统计信息结构

```python
# CleanupManager.get_stats()
{
    "manager": {
        "running": False,
        "last_run": "2024-01-15T10:30:00",
        "run_count": 100,
        "total_cleaned": 500000
    },
    "tasks": [
        {
            "name": "old_csi_data_cleanup",
            "enabled": True,
            "last_run": "2024-01-15T10:30:00",
            "run_count": 100,
            "error_count": 0,
            "total_cleaned": 300000
        },
        # ... 其他任务
    ]
}
```

### 3.4 配置参数

所有任务参数通过 `Settings` 类配置：

```python
# 时间间隔配置
monitoring_interval_seconds: int = 60      # 监控间隔
cleanup_interval_seconds: int = 3600       # 清理间隔（1小时）
backup_interval_seconds: int = 86400       # 备份间隔（1天）

# 保留策略配置
csi_data_retention_days: int = 30
pose_detection_retention_days: int = 30
metrics_retention_days: int = 7
audit_log_retention_days: int = 90
orphaned_session_threshold_days: int = 7

# 性能配置
cleanup_batch_size: int = 1000
backup_directory: str = "./backups"
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `v1/src/tasks/backup.py` | 610 | 备份任务实现 |
| `v1/src/tasks/cleanup.py` | 598 | 清理任务实现 |
| `v1/src/tasks/monitoring.py` | 772 | 监控任务实现 |

### 4.2 调用方文件

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `v1/src/cli.py` | `from src.tasks.cleanup import get_cleanup_manager` | CLI 任务管理命令 |
| `v1/src/commands/start.py` | `from src.tasks.cleanup import run_periodic_cleanup` | 启动后台任务 |
| `v1/src/commands/status.py` | `from src.tasks.cleanup import get_cleanup_manager` | 状态查询 |
| `v1/tests/integration/test_full_system_integration.py` | 同上 | 集成测试 |
| `v1/scripts/validate-integration.sh` | Python 内联脚本 | 集成验证 |

### 4.3 依赖文件

| 文件 | 依赖内容 |
|------|----------|
| `v1/src/config/settings.py` | `Settings` 类，所有配置参数 |
| `v1/src/database/connection.py` | `get_database_manager`, `DatabaseManager` |
| `v1/src/database/models.py` | `Device`, `Session`, `CSIData`, `PoseDetection`, `SystemMetric`, `AuditLog` |
| `v1/src/logger.py` | `get_logger` |

### 4.4 关键代码引用

**backup.py 关键行**：
- L26-117: `BackupTask` 基类
- L119-181: `DatabaseBackup` - pg_dump 调用
- L184-282: `ConfigurationBackup` - 配置文件打包
- L284-374: `DataExportBackup` - JSON 数据导出
- L377-431: `LogsBackup` - 日志打包
- L434-579: `BackupManager` - 管理器实现

**cleanup.py 关键行**：
- L24-92: `CleanupTask` 基类
- L94-149: `OldCSIDataCleanup` - CSI 数据清理
- L326-368: `OrphanedSessionCleanup` - 孤立会话清理
- L371-433: `InvalidDataCleanup` - 无效数据清理
- L436-567: `CleanupManager` - 管理器实现

**monitoring.py 关键行**：
- L23-102: `MonitoringTask` 基类
- L104-322: `SystemResourceMonitoring` - 系统资源监控（psutil）
- L325-437: `DatabaseMonitoring` - 数据库监控
- L440-555: `ApplicationMonitoring` - 应用监控
- L558-625: `PerformanceMonitoring` - 性能监控
- L627-741: `MonitoringManager` - 管理器实现

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本要求 |
|------|------|----------|
| `psutil` | 系统资源监控（CPU、内存、磁盘、网络） | monitoring.py |
| `sqlalchemy` | 数据库 ORM 和查询 | 所有模块 |
| `asyncpg` / `aiosqlite` | 异步数据库驱动 | 所有模块 |
| `pg_dump` | PostgreSQL 备份命令 | backup.py |
| `tar` | 文件打包命令 | backup.py |

### 5.2 数据库交互

**涉及的数据表**：

```sql
-- cleanup.py 操作
delete from csi_data where created_at < cutoff_date;
delete from pose_detections where created_at < cutoff_date;
delete from system_metrics where created_at < cutoff_date;
delete from audit_logs where created_at < cutoff_date;
delete from sessions where status in ('completed', 'failed', 'cancelled') 
  and id not in (select session_id from csi_data)
  and id not in (select session_id from pose_detections);

-- monitoring.py 操作
insert into system_metrics (metric_name, metric_type, value, unit, ...);
select count(*) from devices/sessions/csi_data/pose_detections/system_metrics;

-- backup.py 操作
select * from devices/sessions where ...;
```

### 5.3 文件系统交互

**backup.py**：
- 读取：`src/config/settings.py`, `.env`, `pyproject.toml`, `docker-compose.yml`, `Dockerfile`
- 写入：`{backup_directory}/{prefix}_{timestamp}.{extension}`
- 目录：`./backups`（默认）

**cleanup.py**：
- 无直接文件系统交互

**monitoring.py**：
- 无直接文件系统交互（仅通过 psutil 读取系统信息）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发执行风险

**问题**：`BackupManager.run_all_tasks()` 使用 `self.running` 标志防止并发执行，但这是**非线程安全**的实现：

```python
async def run_all_tasks(self) -> Dict[str, Any]:
    if self.running:  # 非原子检查
        return {"status": "already_running", ...}
    self.running = True  # 可能产生竞态条件
```

**影响**：在极高并发场景下可能产生竞态条件。

**建议**：使用 `asyncio.Lock` 保护：
```python
self._lock = asyncio.Lock()

async def run_all_tasks(self):
    async with self._lock:
        if self.running:
            return {"status": "already_running"}
        self.running = True
```

#### 6.1.2 数据库连接泄漏风险

**问题**：`run_periodic_*` 函数在异常时可能不释放数据库连接：

```python
async def run_periodic_cleanup(settings: Settings):
    cleanup_manager = get_cleanup_manager(settings)
    while True:
        try:
            await cleanup_manager.run_all_tasks()  # 内部获取 session
        except Exception as e:
            # 异常时 session 可能未正确关闭
            await asyncio.sleep(60)
```

**建议**：确保 session 使用 `asynccontextmanager` 模式。

#### 6.1.3 pg_dump 密码暴露风险

**问题**：`DatabaseBackup` 通过环境变量传递密码：

```python
env = os.environ.copy()
if self.settings.db_password:
    env["PGPASSWORD"] = self.settings.db_password  # 环境变量可见
```

**影响**：密码可能在进程列表中可见。

**建议**：使用 `.pgpass` 文件或连接字符串认证。

#### 6.1.4 批量删除性能风险

**问题**：`cleanup.py` 的批量删除使用 `id.in_(ids_to_delete)`，当数据量极大时：

```python
delete_query = delete(CSIData).where(CSIData.id.in_(ids_to_delete))
```

**影响**：IN 子句有长度限制（PostgreSQL 约 32767），超大数据集可能失败。

**建议**：使用分批 COMMIT 或 `DELETE ... LIMIT`（如果数据库支持）。

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| retention_days = 0 | 禁用该类清理 | 配置明确，符合预期 |
| batch_size > 实际数据量 | 正常处理 | 无问题 |
| 备份时磁盘满 | pg_dump/tar 失败，抛出异常 | 需要磁盘空间预检查 |
| 数据库连接断开 | 任务失败，记录错误 | 需要重试机制 |
| 并发调用 run_all_tasks() | 返回 "already_running" | 可能丢失任务执行 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **添加任务调度持久化**
   - 当前：任务调度完全依赖内存中的 asyncio loop
   - 建议：使用 APScheduler 或 Celery 支持持久化任务状态

2. **备份完整性校验**
   - 当前：备份完成后仅检查文件大小
   - 建议：添加校验和（checksum）验证备份完整性

3. **清理任务分片执行**
   - 当前：一次性清理所有符合条件的数据
   - 建议：支持按时间段分片，避免单次执行时间过长

#### 6.3.2 中优先级

4. **监控指标导出**
   - 当前：监控数据存储在数据库中
   - 建议：增加 Prometheus /stats 端点直接导出

5. **备份云存储支持**
   - 当前：仅支持本地文件系统备份
   - 建议：支持 S3、GCS 等云存储后端

6. **任务执行历史**
   - 当前：仅保留最后一次执行时间
   - 建议：添加 TaskExecutionHistory 表记录详细历史

#### 6.3.3 低优先级

7. **配置热重载**
   - 当前：配置变更需要重启服务
   - 建议：支持配置热重载（watchdog 或信号触发）

8. **任务执行通知**
   - 当前：仅通过日志记录任务结果
   - 建议：支持 Webhook、Email 等通知方式

### 6.4 测试覆盖建议

当前测试覆盖（从 `test_full_system_integration.py` 可见）：
- 基础功能测试：✓ 已覆盖
- 错误处理测试：✗ 需要补充
- 并发安全测试：✗ 需要补充
- 大数据量测试：✗ 需要补充

建议添加的测试：
```python
# test_cleanup_stress.py - 压力测试
async def test_cleanup_large_dataset():
    """测试清理百万级数据"""
    
# test_backup_recovery.py - 备份恢复测试
async def test_backup_restore_roundtrip():
    """测试备份-恢复完整流程"""
    
# test_monitoring_accuracy.py - 监控准确性测试
async def test_system_metrics_accuracy():
    """验证监控指标与实际系统状态一致"""
```

---

## 7. 总结

`v1/src/tasks` 模块是 WiFi-DensePose API 的运维基础设施，采用统一的**模板方法模式**实现了三类后台任务：

1. **Backup** - 数据库、配置、日志的定期备份
2. **Cleanup** - 过期数据和无效数据的定期清理
3. **Monitoring** - 系统、数据库、应用指标的持续收集

模块设计良好的方面：
- 统一的基类和管理器模式，易于扩展新任务
- 完善的错误处理和统计信息收集
- 与 Settings 配置系统深度集成
- 支持任务启用/禁用控制

需要关注的方面：
- 并发安全（`self.running` 标志的非原子操作）
- 大数据量清理的性能（IN 子句限制）
- 备份安全性（密码传递方式）
- 缺乏任务持久化机制（服务重启丢失调度状态）

---

*文档生成时间：2026-04-05*
*研究范围：v1/src/tasks/*.py 及其直接依赖*
*执行器：kimi (k2p5)*
