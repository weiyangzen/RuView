# cleanup.py 深度研究报告

## 文件基本信息

- **文件路径**: `v1/src/tasks/cleanup.py`
- **文件大小**: 598 行
- **所属模块**: WiFi-DensePose API 后台任务系统
- **核心职责**: 数据清理与存储管理

---

## 一、场景与职责

### 1.1 业务场景

cleanup.py 是 WiFi-DensePose API 的数据生命周期管理组件，负责维护系统存储健康和性能。该模块应对以下业务需求：

1. **存储成本控制**: 自动清理过期数据，控制存储成本
2. **性能优化**: 删除无用数据以提升查询性能
3. **合规性要求**: 按法规要求保留和清理数据
4. **数据质量**: 清理无效或损坏的数据记录
5. **会话管理**: 清理孤立会话，维护数据完整性

### 1.2 核心职责

| 职责领域 | 具体描述 |
|---------|---------|
| 过期数据清理 | 按保留策略清理 CSI 数据、姿态检测结果 |
| 指标数据清理 | 清理过期的系统监控指标 |
| 审计日志清理 | 按合规要求清理审计日志 |
| 孤立数据清理 | 清理无关联的会话和数据 |
| 无效数据清理 | 清理损坏或不符合规范的数据 |

### 1.3 在架构中的位置

```
┌─────────────────────────────────────────────────────────┐
│                    WiFi-DensePose API                    │
├─────────────────────────────────────────────────────────┤
│                                                          │
│   Data Flow:                                             │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐             │
│   │ Devices │───►│ Sessions│───►│CSI Data │             │
│   └─────────┘    └────┬────┘    └────┬────┘             │
│                       │              │                   │
│                       ▼              ▼                   │
│                  ┌─────────────────────┐                 │
│                  │   Pose Detections   │                 │
│                  └─────────────────────┘                 │
│                           │                              │
│                           ▼                              │
│                  ┌─────────────────────┐                 │
│                  │   Cleanup Tasks     │                 │
│                  │   (cleanup.py)      │                 │
│                  └─────────────────────┘                 │
│                           │                              │
│                           ▼                              │
│                  ┌─────────────────────┐                 │
│                  │   Expired/Orphaned  │                 │
│                  │   Data Removed      │                 │
│                  └─────────────────────┘                 │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能模块概览

| 功能模块 | 类名 | 目的 |
|---------|------|------|
| 基础清理框架 | `CleanupTask` | 提供所有清理任务的抽象基类 |
| CSI 数据清理 | `OldCSIDataCleanup` | 清理过期的 CSI 原始数据 |
| 姿态检测清理 | `OldPoseDetectionCleanup` | 清理过期的检测结果 |
| 指标清理 | `OldMetricsCleanup` | 清理过期的系统指标 |
| 审计日志清理 | `OldAuditLogCleanup` | 清理过期的审计日志 |
| 孤立会话清理 | `OrphanedSessionCleanup` | 清理无数据的孤立会话 |
| 无效数据清理 | `InvalidDataCleanup` | 清理损坏的数据记录 |
| 清理管理 | `CleanupManager` | 协调所有清理任务的执行 |

### 2.2 各功能点详细说明

#### 2.2.1 CleanupTask 基类

**目的**: 定义清理任务的标准接口和通用行为

**核心功能**:
- 统一的清理执行接口 (`execute`)
- 错误处理和统计追踪
- 执行结果标准化

**设计模式**: 模板方法模式 (Template Method Pattern)

#### 2.2.2 OldCSIDataCleanup

**目的**: 清理超过保留期限的 CSI 原始数据

**特点**:
- 分批删除避免长事务
- 可配置的保留天数和批大小
- 支持禁用清理 (retention_days <= 0)

**数据量考虑**: CSI 数据是系统中数据量最大的表，需要特别注意删除性能

#### 2.2.3 OldPoseDetectionCleanup

**目的**: 清理过期的姿态检测结果

**与 CSI 清理的区别**:
- 姿态检测数据量相对较小
- 可能包含重要的分析结果，保留策略可能不同

#### 2.2.4 OldMetricsCleanup

**目的**: 清理过期的系统监控指标

**特点**:
- 指标数据通常保留时间较短 (默认 7 天)
- 数据量增长快，需要频繁清理

#### 2.2.5 OldAuditLogCleanup

**目的**: 按合规要求清理审计日志

**合规考虑**:
- 审计日志通常需要保留更长时间 (默认 90 天)
- 可能受法规约束，不可随意缩短保留期

#### 2.2.6 OrphanedSessionCleanup

**目的**: 清理没有关联数据的孤立会话

**孤立会话定义**:
- 会话状态为 completed/failed/cancelled
- 没有关联的 CSI 数据
- 没有关联的姿态检测结果
- 超过孤立阈值天数 (默认 7 天)

**SQL 逻辑**:
```sql
SELECT session_id FROM sessions
WHERE status IN ('completed', 'failed', 'cancelled')
  AND created_at < cutoff_date
  AND session_id NOT IN (SELECT session_id FROM csi_data)
  AND session_id NOT IN (SELECT session_id FROM pose_detections)
```

#### 2.2.7 InvalidDataCleanup

**目的**: 清理损坏或不符合规范的数据

**无效 CSI 数据判定**:
- `is_valid = False`
- `amplitude IS NULL`
- `phase IS NULL`
- `frequency <= 0`
- `bandwidth <= 0`
- `num_subcarriers <= 0`

**无效姿态检测判定**:
- `is_valid = False`
- `person_count < 0`
- `detection_confidence < 0 OR > 1`

#### 2.2.8 CleanupManager

**目的**: 统一管理所有清理任务

**核心功能**:
- 任务初始化和调度
- 防止并发执行
- 启用/禁用特定任务
- 统计信息收集

---

## 三、具体技术实现

### 3.1 关键流程

#### 3.1.1 清理执行流程

```
┌─────────────────────────────────────────────────────────────┐
│                    Cleanup Task Execution                    │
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
│  │ execute()       │───►│   Error     │──────────────┘   │
│  │ (abstract)      │    └─────────────┘                  │
│  └────────┬────────┘                                    │
│           │ Success                                      │
│           ▼                                              │
│  ┌─────────────────┐                                     │
│  │ Update stats    │                                     │
│  │ (total_cleaned) │                                     │
│  └────────┬────────┘                                     │
│           │                                              │
│           ▼                                              │
│  ┌─────────────────┐                                     │
│  │ Return result   │                                     │
│  │ with count      │                                     │
│  └─────────────────┘                                     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

#### 3.1.2 分批删除流程 (OldCSIDataCleanup)

```
┌─────────────────────────────────────────────────────────────┐
│              Batch Delete Process (OldCSIDataCleanup)        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐                                        │
│  │ Check retention │────Yes───► Return "disabled"           │
│  │ days > 0        │                                        │
│  └────────┬────────┘                                        │
│           │ No                                               │
│           ▼                                                  │
│  ┌─────────────────┐                                         │
│  │ Calculate       │                                         │
│  │ cutoff_date     │                                         │
│  └────────┬────────┘                                         │
│           │                                                  │
│           ▼                                                  │
│  ┌─────────────────┐                                         │
│  │ Count records   │                                         │
│  │ to delete       │                                         │
│  └────────┬────────┘                                         │
│           │                                                  │
│           ▼                                                  │
│  ┌─────────────────┐    ┌──────────────┐                    │
│  │ While cleaned   │───►│ Select batch │                    │
│  │ < total_count   │    │ of IDs       │                    │
│  └─────────────────┘    └──────┬───────┘                    │
│           ▲                    │                             │
│           │                    ▼                             │
│           │         ┌─────────────────┐                      │
│           │         │ DELETE WHERE    │                      │
│           │         │ id IN (batch)   │                      │
│           │         └────────┬────────┘                      │
│           │                  │                               │
│           │                  ▼                               │
│           │         ┌─────────────────┐                      │
│           │         │ COMMIT          │                      │
│           │         └────────┬────────┘                      │
│           │                  │                               │
│           │                  ▼                               │
│           │         ┌─────────────────┐                      │
│           └─────────┤ Sleep 0.1s      │                      │
│                     │ (throttle)      │                      │
│                     └─────────────────┘                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### 3.1.3 CleanupManager 调度流程

```
┌────────────────────────────────────────────────────────────┐
│                  CleanupManager.run_all_tasks()             │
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
│                        │ Sum cleaned     │                  │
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

#### 3.2.1 CleanupTask 统计结构

```python
{
    "name": str,              # 任务名称
    "enabled": bool,          # 是否启用
    "last_run": str | None,   # ISO 格式时间戳
    "run_count": int,         # 总执行次数
    "error_count": int,       # 错误次数
    "total_cleaned": int,     # 累计清理记录数
}
```

#### 3.2.2 清理结果结构

```python
# 成功结果
{
    "task": str,              # 任务名称
    "status": "success",
    "start_time": str,        # ISO 格式
    "duration_ms": float,
    "cleaned_count": int,     # 本次清理记录数
    # 任务特定字段...
    "retention_days": int,
    "cutoff_date": str,
}

# 失败结果
{
    "task": str,
    "status": "error",
    "start_time": str,
    "duration_ms": float,
    "error": str,
    "cleaned_count": 0,
}
```

#### 3.2.3 CleanupManager 统计结构

```python
{
    "manager": {
        "running": bool,
        "last_run": str | None,
        "run_count": int,
        "total_cleaned": int,
    },
    "tasks": [task_stats, ...]  # 各任务统计
}
```

### 3.3 关键 SQL 操作

#### 3.3.1 过期数据删除 (OldCSIDataCleanup)

```python
# 1. 统计待删除记录数
count_query = select(func.count(CSIData.id)).where(
    CSIData.created_at < cutoff_date
)

# 2. 分批查询 ID
id_query = select(CSIData.id).where(
    CSIData.created_at < cutoff_date
).limit(self.batch_size)

# 3. 批量删除
delete_query = delete(CSIData).where(CSIData.id.in_(ids_to_delete))
await session.execute(delete_query)
await session.commit()
```

#### 3.3.2 孤立会话查询 (OrphanedSessionCleanup)

```python
orphaned_sessions_query = select(Session.id).where(
    and_(
        Session.created_at < cutoff_date,
        Session.status.in_(["completed", "failed", "cancelled"]),
        ~Session.id.in_(
            select(CSIData.session_id).where(CSIData.session_id.isnot(None))
        ),
        ~Session.id.in_(select(PoseDetection.session_id))
    )
)
```

#### 3.3.3 无效数据查询 (InvalidDataCleanup)

```python
# 无效 CSI 数据
invalid_csi_query = select(CSIData.id).where(
    or_(
        CSIData.is_valid == False,
        CSIData.amplitude == None,
        CSIData.phase == None,
        CSIData.frequency <= 0,
        CSIData.bandwidth <= 0,
        CSIData.num_subcarriers <= 0
    )
)

# 无效姿态检测
invalid_pose_query = select(PoseDetection.id).where(
    or_(
        PoseDetection.is_valid == False,
        PoseDetection.person_count < 0,
        and_(
            PoseDetection.detection_confidence.isnot(None),
            or_(
                PoseDetection.detection_confidence < 0,
                PoseDetection.detection_confidence > 1
            )
        )
    )
)
```

### 3.4 关键代码路径

#### 3.4.1 文件组织

```
v1/src/tasks/cleanup.py
├── 导入依赖 (lines 1-21)
├── CleanupTask 基类 (lines 24-91)
│   ├── __init__ (lines 27-34)
│   ├── execute (lines 36-38) [抽象方法]
│   ├── run (lines 40-80) [模板方法]
│   └── get_stats (lines 82-91)
├── OldCSIDataCleanup (lines 94-149)
│   └── execute (lines 102-149)
├── OldPoseDetectionCleanup (lines 152-207)
│   └── execute (lines 160-207)
├── OldMetricsCleanup (lines 210-265)
│   └── execute (lines 218-265)
├── OldAuditLogCleanup (lines 268-323)
│   └── execute (lines 276-323)
├── OrphanedSessionCleanup (lines 326-368)
│   └── execute (lines 334-368)
├── InvalidDataCleanup (lines 371-433)
│   └── execute (lines 378-433)
├── CleanupManager (lines 436-566)
│   ├── __init__ (lines 439-446)
│   ├── _initialize_tasks (lines 448-463)
│   ├── run_all_tasks (lines 465-518)
│   ├── run_task (lines 520-538)
│   ├── get_stats (lines 540-550)
│   ├── enable_task (lines 552-558)
│   └── disable_task (lines 560-566)
└── 全局函数 (lines 569-598)
    ├── get_cleanup_manager (lines 573-578)
    └── run_periodic_cleanup (lines 581-598)
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖

| 被依赖文件 | 用途 |
|-----------|------|
| `src.config.settings.Settings` | 获取清理配置参数 |
| `src.database.connection.get_database_manager` | 获取数据库连接管理器 |
| `src.database.models.*` | 数据模型用于查询和删除 |
| `src.logger.get_logger` | 日志记录 |

### 4.2 配置参数映射

| 配置项 | 用途 | 默认值 |
|-------|------|--------|
| `csi_data_retention_days` | CSI 数据保留天数 | `30` |
| `pose_detection_retention_days` | 姿态检测保留天数 | `30` |
| `metrics_retention_days` | 系统指标保留天数 | `7` |
| `audit_log_retention_days` | 审计日志保留天数 | `90` |
| `orphaned_session_threshold_days` | 孤立会话阈值天数 | `7` |
| `cleanup_batch_size` | 删除批大小 | `1000` |
| `cleanup_interval_seconds` | 清理执行间隔 | `3600` (1小时) |

### 4.3 调用方引用

| 调用方文件 | 调用方式 | 用途 |
|-----------|---------|------|
| `src/cli.py` (line 316) | `get_cleanup_manager()` | CLI 任务执行 |
| `src/commands/start.py` (line 159) | `run_periodic_cleanup()` | 启动后台清理任务 |
| `tests/integration/test_full_system_integration.py` (line 19) | `get_cleanup_manager()` | 集成测试 |

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 名称 | 用途 |
|---------|------|------|
| Python 标准库 | `asyncio` | 异步执行、延迟控制 |
| Python 标准库 | `datetime` | 时间计算 |
| Python 标准库 | `contextlib` | 上下文管理器 |
| 第三方库 | `sqlalchemy` | 数据库查询和删除 |

### 5.2 数据库模型依赖

```python
from src.database.models import (
    CSIData,        # CSI 数据 (最大数据量)
    PoseDetection,  # 姿态检测结果
    SystemMetric,   # 系统指标
    AuditLog,       # 审计日志
    Session,        # 会话信息
    Device,         # 设备信息
)
```

### 5.3 SQLAlchemy 操作类型

| 操作 | 方法 | 用途 |
|-----|------|------|
| 统计 | `func.count()` | 计算待删除记录数 |
| 查询 | `select().where().limit()` | 分批获取 ID |
| 删除 | `delete().where()` | 批量删除 |
| 提交 | `session.commit()` | 确认删除 |

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 6.1.1 高风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 误删数据 | 保留天数配置错误或时区问题 | 丢失重要数据 |
| 长事务 | 大批量删除导致锁表 | 系统性能下降 |
| 级联删除 | 外键约束导致意外删除 | 数据不一致 |

#### 6.1.2 中风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 清理中断 | 服务重启导致清理任务中断 | 部分数据未清理 |
| 并发冲突 | 清理时数据被修改 | 删除失败或数据不一致 |
| 存储估算不准 | 无法准确预估释放空间 | 存储规划困难 |

#### 6.1.3 低风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 日志膨胀 | 大量删除操作产生大量日志 | 日志存储增加 |
| 索引碎片 | 频繁删除导致索引碎片 | 查询性能下降 |

### 6.2 边界情况

#### 6.2.1 已处理的边界

- **保留天数为 0**: 任务返回 "disabled" 状态，不执行删除
- **无数据可清理**: 返回 `cleaned_count: 0`
- **并发执行**: `CleanupManager.running` 标志防止并发
- **分批删除**: 避免单次删除大量数据

#### 6.2.2 未处理的边界

- **删除过程中服务重启**: 当前批次可能部分提交
- **外键约束冲突**: 未处理删除时的外键错误
- **超大表 (>100M 记录)**: 分批删除可能需要极长时间
- **活跃会话被清理**: 未检查会话是否仍有活动

### 6.3 改进建议

#### 6.3.1 高优先级

1. **软删除机制**
   ```python
   # 添加 deleted_at 字段，先标记后物理删除
   async def soft_delete(self, session, ids):
       update_query = update(CSIData).where(
           CSIData.id.in_(ids)
       ).set(deleted_at=datetime.utcnow())
   
   # 定期物理删除已标记记录
   async def physical_delete_soft_deleted(self, session, cutoff_date):
       delete_query = delete(CSIData).where(
           CSIData.deleted_at < cutoff_date
       )
   ```

2. **删除前备份**
   ```python
   async def cleanup_with_backup(self, session):
       # 1. 导出待删除数据到归档表
       # 2. 确认导出成功后再删除
       # 3. 支持数据恢复
   ```

3. **进度报告**
   ```python
   async def execute_with_progress(self, session):
       total = await self.count_to_delete(session)
       cleaned = 0
       while cleaned < total:
           batch = await self.delete_batch(session)
           cleaned += batch
           await self.report_progress(cleaned, total)
   ```

#### 6.3.2 中优先级

1. **分区表支持**: 对 CSI 数据使用时间分区，快速清理整个分区
2. **清理调度优化**: 支持业务低峰期执行、渐进式清理
3. **数据归档**: 将过期数据归档到冷存储而非直接删除
4. **清理影响监控**: 监控清理操作对系统性能的影响

#### 6.3.3 低优先级

1. **智能保留策略**: 基于数据价值而非仅时间
2. **清理预览**: 执行前预览将要删除的数据
3. **按条件清理**: 支持更复杂的清理条件

### 6.4 测试建议

```python
# 建议增加的测试用例

async def test_cleanup_respects_retention_days():
    """测试清理严格遵守保留天数"""
    pass

async def test_cleanup_batch_processing():
    """测试分批删除正确性"""
    pass

async def test_cleanup_no_active_sessions():
    """测试不会清理活跃会话"""
    pass

async def test_cleanup_foreign_key_handling():
    """测试外键约束处理"""
    pass

async def test_cleanup_recovery_after_interrupt():
    """测试中断后恢复"""
    pass

async def test_cleanup_performance_large_table():
    """测试大表清理性能"""
    pass
```

---

## 七、总结

cleanup.py 实现了 WiFi-DensePose API 的完整数据生命周期管理，通过多种清理策略维护系统存储健康。其设计特点包括：

1. **分层清理策略**: 按数据类型和保留需求分别处理
2. **分批处理**: 避免长事务和锁表
3. **数据完整性**: 孤立会话清理维护数据一致性
4. **数据质量**: 无效数据清理提升数据质量

主要改进方向应关注软删除机制、删除前备份和分区表支持，以提升数据安全性和清理效率。
