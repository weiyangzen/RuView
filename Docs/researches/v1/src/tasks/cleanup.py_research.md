# cleanup.py 深度研究文档

## 1. 场景与职责

### 1.1 定位
`cleanup.py` 是 WiFi-DensePose API 的**数据清理任务模块**，负责系统数据的周期性清理和存储空间管理。作为后台任务体系的核心组件，它与 `backup.py`（备份任务）和 `monitoring.py`（监控任务）协同工作，确保系统长期稳定运行。

### 1.2 核心职责
- **过期数据清理**：按保留策略清理超期的 CSI 数据、姿态检测结果、系统指标和审计日志
- **孤立会话清理**：删除已完成但无关联数据的会话记录
- **无效数据清理**：识别并清理损坏或不符合约束的数据记录
- **存储空间管理**：通过批量删除控制存储增长，防止磁盘耗尽

### 1.3 业务价值
- **存储成本控制**：自动清理过期数据，控制存储成本
- **性能优化**：减少大表数据量，提升查询性能
- **合规性**：支持 GDPR 等法规的数据保留要求
- **数据质量**：清理无效数据，提高数据质量

---

## 2. 功能点目的

### 2.1 清理任务对比

| 清理任务 | 类名 | 清理目标 | 触发条件 | 批次处理 |
|---------|------|---------|---------|---------|
| CSI 数据清理 | `OldCSIDataCleanup` | 超期 CSI 数据记录 | `created_at < cutoff_date` | ✅ 批次删除 |
| 姿态检测清理 | `OldPoseDetectionCleanup` | 超期姿态检测结果 | `created_at < cutoff_date` | ✅ 批次删除 |
| 系统指标清理 | `OldMetricsCleanup` | 超期系统监控指标 | `created_at < cutoff_date` | ✅ 批次删除 |
| 审计日志清理 | `OldAuditLogCleanup` | 超期审计日志 | `created_at < cutoff_date` | ✅ 批次删除 |
| 孤立会话清理 | `OrphanedSessionCleanup` | 无关联数据的会话 | 状态为 completed/failed/cancelled 且无 CSI/姿态数据 | ❌ 一次性删除 |
| 无效数据清理 | `InvalidDataCleanup` | 不符合约束的数据 | `is_valid=False` 或字段越界 | ❌ 分类删除 |

### 2.2 各功能点详细说明

#### 2.2.1 OldCSIDataCleanup（CSI 数据过期清理）
- **目的**：清理超过保留期的 CSI（Channel State Information）原始数据
- **数据特点**：高频采集，数据量大，是存储主要消耗者
- **策略**：基于 `csi_data_retention_days` 配置，默认 30 天
- **批次处理**：使用 `cleanup_batch_size`（默认 1000）分批删除，避免长事务

#### 2.2.2 OldPoseDetectionCleanup（姿态检测结果清理）
- **目的**：清理超过保留期的姿态检测结果数据
- **数据特点**：关联会话，包含关键点坐标等结构化数据
- **策略**：基于 `pose_detection_retention_days` 配置，默认 30 天

#### 2.2.3 OldMetricsCleanup（系统指标清理）
- **目的**：清理过期的系统监控指标数据
- **数据特点**：高频写入，用于监控图表展示
- **策略**：基于 `metrics_retention_days` 配置，默认 7 天（较短）

#### 2.2.4 OldAuditLogCleanup（审计日志清理）
- **目的**：清理过期的审计日志记录
- **数据特点**：合规性要求高，需要较长保留期
- **策略**：基于 `audit_log_retention_days` 配置，默认 90 天

#### 2.2.5 OrphanedSessionCleanup（孤立会话清理）
- **目的**：删除已完成但无实际数据关联的会话记录
- **识别逻辑**：
  ```sql
  status IN ('completed', 'failed', 'cancelled')
  AND session_id NOT IN (SELECT session_id FROM csi_data)
  AND session_id NOT IN (SELECT session_id FROM pose_detections)
  AND created_at < cutoff_date
  ```
- **阈值**：`orphaned_session_threshold_days`，默认 7 天

#### 2.2.6 InvalidDataCleanup（无效数据清理）
- **目的**：清理损坏或不符合业务约束的数据
- **CSI 数据无效条件**：
  - `is_valid == False`
  - `amplitude IS NULL` 或 `phase IS NULL`
  - `frequency <= 0`
  - `bandwidth <= 0`
  - `num_subcarriers <= 0`
- **姿态检测无效条件**：
  - `is_valid == False`
  - `person_count < 0`
  - `detection_confidence < 0 OR > 1`

---

## 3. 具体技术实现

### 3.1 类层次结构

```
CleanupTask (抽象基类)
├── OldCSIDataCleanup
├── OldPoseDetectionCleanup
├── OldMetricsCleanup
├── OldAuditLogCleanup
├── OrphanedSessionCleanup
└── InvalidDataCleanup

CleanupManager (任务管理器)
```

### 3.2 核心数据结构与状态

#### 3.2.1 CleanupTask 基类状态
```python
{
    "name": str,                    # 任务名称
    "enabled": bool,                # 是否启用（默认可通过配置控制）
    "last_run": datetime | None,    # 上次运行时间
    "run_count": int,               # 运行次数
    "error_count": int,             # 错误次数
    "total_cleaned": int            # 累计清理记录数
}
```

#### 3.2.2 执行结果结构
```python
{
    "task": str,                    # 任务名称
    "status": "success" | "error",  # 执行状态
    "start_time": str (ISO8601),    # 开始时间
    "duration_ms": float,           # 执行耗时（毫秒）
    "cleaned_count": int,           # 本次清理记录数
    # 任务特定字段...
}
```

### 3.3 关键流程

#### 3.3.1 通用清理流程（批次删除模式）
```
execute(session)
├── 检查 retention_days > 0（否则跳过）
├── 计算 cutoff_date = now - retention_days
├── 统计待清理记录总数
│   └── SELECT COUNT(*) WHERE created_at < cutoff_date
├── 如果总数为 0，返回 "无数据可清理"
├── 循环批次删除：
│   ├── 查询批次 ID：SELECT id WHERE created_at < cutoff_date LIMIT batch_size
│   ├── 如果无 ID，跳出循环
│   ├── 执行删除：DELETE WHERE id IN (batch_ids)
│   ├── 提交事务：await session.commit()
│   ├── 累计计数
│   └── 延迟 0.1 秒（避免数据库过载）
└── 返回清理统计
```

#### 3.3.2 孤立会话清理流程
```
OrphanedSessionCleanup.execute()
├── 检查 orphan_threshold_days > 0
├── 计算 cutoff_date
├── 查询孤立会话 ID：
│   SELECT id FROM sessions
│   WHERE created_at < cutoff_date
│     AND status IN ('completed', 'failed', 'cancelled')
│     AND id NOT IN (SELECT session_id FROM csi_data WHERE session_id IS NOT NULL)
│     AND id NOT IN (SELECT session_id FROM pose_detections)
├── 如果无孤立会话，返回
├── 执行删除：DELETE WHERE id IN (orphaned_ids)
├── 提交事务
└── 返回清理统计
```

#### 3.3.3 无效数据清理流程
```
InvalidDataCleanup.execute()
├── 查询无效 CSI 数据 ID
│   └── SELECT id WHERE is_valid=False OR amplitude IS NULL OR ...
├── 如果存在，删除并累计计数
├── 查询无效姿态检测 ID
│   └── SELECT id WHERE is_valid=False OR person_count < 0 OR ...
├── 如果存在，删除并累计计数
├── 提交事务
└── 返回分类统计
```

### 3.4 关键代码路径

#### 3.4.1 批次删除实现（行 118-144）
```python
# 以 OldCSIDataCleanup 为例
cleaned_count = 0
while cleaned_count < total_count:
    # 获取批次 ID
    id_query = select(CSIData.id).where(
        CSIData.created_at < cutoff_date
    ).limit(self.batch_size)
    
    result = await session.execute(id_query)
    ids_to_delete = [row[0] for row in result.fetchall()]
    
    if not ids_to_delete:
        break
    
    # 删除批次
    delete_query = delete(CSIData).where(CSIData.id.in_(ids_to_delete))
    await session.execute(delete_query)
    await session.commit()
    
    batch_size = len(ids_to_delete)
    cleaned_count += batch_size
    
    logger.debug(f"Deleted {batch_size} CSI data records (total: {cleaned_count})")
    
    # 小延迟避免数据库过载
    await asyncio.sleep(0.1)
```

**设计要点**：
- 使用 `LIMIT` 控制批次大小
- 先查 ID 再删除，避免 DELETE 带复杂 WHERE 条件
- 每批次独立事务，减少锁持有时间
- 0.1 秒延迟给数据库喘息时间

#### 3.4.2 孤立会话查询（行 341-349）
```python
orphaned_sessions_query = select(Session.id).where(
    and_(
        Session.created_at < cutoff_date,
        Session.status.in_(["completed", "failed", "cancelled"]),
        ~Session.id.in_(select(CSIData.session_id).where(CSIData.session_id.isnot(None))),
        ~Session.id.in_(select(PoseDetection.session_id))
    )
)
```

**设计要点**：
- 使用 `~` 操作符实现 NOT IN
- 子查询检查 CSI 数据和姿态检测表
- `isnot(None)` 处理 NULL 值（NULL 不参与 IN 比较）

#### 3.4.3 无效数据条件（行 383-416）
```python
# CSI 数据无效条件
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

# 姿态检测无效条件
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

### 3.5 SQL 操作模式

| 操作类型 | SQLAlchemy 方法 | 用途 |
|---------|----------------|------|
| 统计计数 | `select(func.count(Model.id))` | 计算待清理记录数 |
| 查询 ID | `select(Model.id).where(...).limit(n)` | 获取批次待删除 ID |
| 批量删除 | `delete(Model).where(Model.id.in_(ids))` | 执行删除 |
| 子查询排除 | `~Model.id.in_(select(...))` | 孤立数据检测 |
| 复合条件 | `and_()`, `or_()` | 复杂过滤条件 |

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|---------|------|------|
| Settings | `src/config/settings.py` | 保留策略配置、批次大小 |
| DatabaseManager | `src/database/connection.py` | 数据库会话管理 |
| Models | `src/database/models.py` | 数据模型操作 |
| Logger | `src/logger.py` | 结构化日志 |

### 4.2 配置项映射

```python
# 保留策略配置
csi_data_retention_days: int = 30           # CSI 数据保留天数
pose_detection_retention_days: int = 30     # 姿态检测保留天数
metrics_retention_days: int = 7             # 系统指标保留天数
audit_log_retention_days: int = 90          # 审计日志保留天数
orphaned_session_threshold_days: int = 7    # 孤立会话阈值天数

# 清理执行配置
cleanup_interval_seconds: int = 3600        # 清理任务执行间隔（1小时）
cleanup_batch_size: int = 1000              # 批次删除大小
```

### 4.3 调用关系

```
调用方：
├── src/commands/start.py
│   └── _start_background_tasks() → run_periodic_cleanup()
│
├── src/commands/status.py
│   └── _get_background_tasks_status() → get_cleanup_manager()
│
└── src/cli.py
    └── 可能的 CLI 命令调用

数据流向：
CleanupTask → SQL DELETE → PostgreSQL → 物理存储释放（VACUUM）
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 依赖 | 类型 | 用途 | 失败处理 |
|------|------|------|---------|
| PostgreSQL | 数据库 | 数据存储和删除 | 异常传播，记录错误 |
| SQLAlchemy | ORM | 数据库操作抽象 | 依赖连接池管理 |

### 5.2 Python 依赖

```python
# 标准库
import asyncio       # 异步延迟
from datetime import datetime, timedelta
from typing import Dict, Any, Optional, List
from contextlib import asynccontextmanager

# 第三方库
from sqlalchemy import delete, select, func, and_, or_
from sqlalchemy.ext.asyncio import AsyncSession

# 项目内部
from src.config.settings import Settings
from src.database.connection import get_database_manager
from src.database.models import CSIData, PoseDetection, SystemMetric, AuditLog, Session, Device
from src.logger import get_logger
```

### 5.3 事务管理

- 每个批次独立事务（`await session.commit()`）
- 失败时由调用方 `run()` 方法捕获异常
- 不实现自动重试机制

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险 | 描述 | 影响 | 缓解措施 |
|------|------|------|---------|
| 大表删除锁 | 大批量删除可能导致表锁 | 查询阻塞 | 批次删除 + 小延迟 |
| 子查询性能 | NOT IN 子查询在大表上慢 | 孤立会话检测超时 | 考虑使用 LEFT JOIN + IS NULL |
| 事务堆积 | 高频清理与业务写入冲突 | 死锁 | 独立事务 + 短事务 |
| VACUUM 延迟 | 删除后空间未立即释放 | 磁盘空间未减少 | 依赖 PostgreSQL 自动 VACUUM |

#### 6.1.2 数据风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 误删数据 | 保留天数配置错误导致过早删除 | 数据丢失 |
| 孤立会话误判 | 数据不一致导致有效会话被删 | 业务数据丢失 |
| 级联删除 | 外键约束可能导致意外删除 | 关联数据丢失 |

#### 6.1.3 并发风险

```python
# 当前实现：无全局并发控制
cleanup_manager = get_cleanup_manager(settings)
# 多个实例可能同时执行清理
```

### 6.2 边界条件

#### 6.2.1 配置边界
```python
# retention_days <= 0 禁用清理
if self.retention_days <= 0:
    return {"cleaned_count": 0, "message": "Retention disabled"}

# 无数据时快速返回
if total_count == 0:
    return {"cleaned_count": 0, "message": "No data to clean"}
```

#### 6.2.2 数据边界
- 批次大小默认 1000，可通过 `cleanup_batch_size` 调整
- 孤立会话检测包含 NULL 值处理
- 无效数据检测使用 OR 条件组合

### 6.3 改进建议

#### 6.3.1 高优先级

1. **分区表支持**
   ```python
   # 建议：按时间分区，清理时直接 DROP PARTITION
   # 当前：DELETE 操作，需要后续 VACUUM
   ```

2. **软删除机制**
   ```python
   # 建议：添加 deleted_at 字段，延迟物理删除
   # 优势：支持数据恢复，减少误删风险
   ```

3. **并发控制优化**
   ```python
   # 建议：添加分布式锁，防止多实例并发清理
   # 实现：使用 Redis 或 PostgreSQL advisory locks
   ```

#### 6.3.2 中优先级

4. **清理策略可配置化**
   ```python
   # 建议：支持更复杂的保留策略
   # 例如：保留最近 N 天 + 每月保留一份
   ```

5. **清理前备份**
   ```python
   # 建议：清理前自动备份即将删除的数据
   # 实现：与 backup.py 集成
   ```

6. **性能监控**
   ```python
   # 建议：记录清理操作的性能指标
   # 指标：删除速率、锁等待时间、事务持续时间
   ```

#### 6.3.3 低优先级

7. **异步清理队列**
   ```python
   # 建议：使用 Celery/RQ 实现异步清理任务
   # 优势：更好的任务调度和重试机制
   ```

8. **清理报告生成**
   ```python
   # 建议：生成详细的清理报告
   # 内容：清理记录详情、空间释放统计
   ```

### 6.4 代码优化建议

#### 6.4.1 孤立会话查询优化
```python
# 当前实现（NOT IN）
~Session.id.in_(select(CSIData.session_id)...)

# 建议优化（NOT EXISTS 或 LEFT JOIN）
# NOT EXISTS 通常比 NOT IN 性能更好，尤其是 NULL 值处理
~exists().where(CSIData.session_id == Session.id)
```

#### 6.4.2 无效数据清理增强
```python
# 建议：添加更多无效条件检查
# - 外键引用不存在的记录
# - 数值字段的 NaN/Inf 值
# - JSON 字段的格式验证
```

### 6.5 测试建议

```python
# 建议添加的测试用例
- test_csi_cleanup_retention_boundary    # 保留边界测试
- test_cleanup_batch_processing          # 批次处理验证
- test_orphaned_session_detection        # 孤立会话识别
- test_invalid_data_detection            # 无效数据检测
- test_cleanup_zero_retention            # 禁用清理配置
- test_cleanup_concurrent_protection     # 并发保护
- test_cleanup_large_dataset             # 大数据集性能
```

---

## 7. 总结

`cleanup.py` 实现了 WiFi-DensePose API 的数据生命周期管理，通过六种清理任务覆盖过期数据、孤立数据和无效数据的清理需求。其设计特点包括：

1. **批次处理**：使用小批次 + 延迟策略避免数据库过载
2. **可配置保留策略**：不同数据类型支持独立保留配置
3. **数据质量保障**：主动清理无效数据，维护数据完整性
4. **统计追踪**：完整的清理统计，支持运营监控

主要关注点：
- 大表 DELETE 操作的性能影响
- NOT IN 子查询在数据量大时的性能问题
- 多实例部署时的并发清理冲突
- 误删数据的风险控制
