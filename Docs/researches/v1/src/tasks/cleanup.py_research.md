# cleanup.py 深度研究文档

## 1. 场景与职责

### 1.1 定位
`cleanup.py` 是 WiFi-DensePose API 的**数据清理任务模块**，负责系统数据的过期删除、孤儿数据清理和无效数据修复。作为系统数据生命周期管理的核心组件，确保数据库性能和存储效率。

### 1.2 核心职责
- **过期数据清理**：按保留策略删除历史 CSI 数据、姿态检测结果、系统指标和审计日志
- **孤儿会话清理**：删除已完成但无关联数据的空会话
- **无效数据清理**：识别并删除损坏或不符合约束的数据记录
- **批量处理**：使用分页批量删除避免数据库锁表

### 1.3 业务价值
- 控制数据库存储增长
- 维持查询性能
- 满足数据合规要求（GDPR 等）
- 数据质量维护

---

## 2. 功能点目的

### 2.1 清理任务类型对比

| 清理任务 | 类名 | 目标表 | 清理条件 | 配置项 |
|---------|------|-------|---------|--------|
| CSI 数据清理 | `OldCSIDataCleanup` | `csi_data` | `created_at < cutoff_date` | `csi_data_retention_days` |
| 姿态检测清理 | `OldPoseDetectionCleanup` | `pose_detections` | `created_at < cutoff_date` | `pose_detection_retention_days` |
| 系统指标清理 | `OldMetricsCleanup` | `system_metrics` | `created_at < cutoff_date` | `metrics_retention_days` |
| 审计日志清理 | `OldAuditLogCleanup` | `audit_logs` | `created_at < cutoff_date` | `audit_log_retention_days` |
| 孤儿会话清理 | `OrphanedSessionCleanup` | `sessions` | 无关联 CSI/Pose 数据且已完成 | `orphaned_session_threshold_days` |
| 无效数据清理 | `InvalidDataCleanup` | `csi_data`, `pose_detections` | 数据校验失败 | - |

### 2.2 各功能点详细说明

#### 2.2.1 OldCSIDataCleanup (CSI 数据过期清理)
- **保留策略**：基于 `csi_data_retention_days` 配置
- **清理逻辑**：
  1. 计算截止时间 `cutoff_date = now - retention_days`
  2. 统计待删除记录数
  3. 分批删除（每批 `cleanup_batch_size`）
  4. 批次间延迟 100ms 避免锁竞争
- **边界处理**：`retention_days <= 0` 时跳过清理

#### 2.2.2 OldPoseDetectionCleanup (姿态检测过期清理)
- 与 CSI 数据清理逻辑相同
- 目标表：`pose_detections`
- 配置项：`pose_detection_retention_days`

#### 2.2.3 OldMetricsCleanup (系统指标过期清理)
- 目标表：`system_metrics`
- 配置项：`metrics_retention_days`（默认 7 天）
- 注意：系统指标数据量大，清理频率应较高

#### 2.2.4 OldAuditLogCleanup (审计日志过期清理)
- 目标表：`audit_logs`
- 配置项：`audit_log_retention_days`（默认 90 天）
- 合规性考虑：审计日志保留期通常较长

#### 2.2.5 OrphanedSessionCleanup (孤儿会话清理)
- **定义**：状态为 `completed`/`failed`/`cancelled` 且无任何 CSI 数据或姿态检测关联的会话
- **查询条件**：使用 SQL `NOT IN` 子查询检查关联数据
- **特点**：一次性删除所有符合条件的记录（非批量）

#### 2.2.6 InvalidDataCleanup (无效数据清理)
- **CSI 数据无效条件**：
  - `is_valid = False`
  - `amplitude IS NULL`
  - `phase IS NULL`
  - `frequency <= 0`
  - `bandwidth <= 0`
  - `num_subcarriers <= 0`
- **姿态检测无效条件**：
  - `is_valid = False`
  - `person_count < 0`
  - `detection_confidence < 0 OR detection_confidence > 1`
- **执行方式**：先查询所有无效 ID，再批量删除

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
```

### 3.2 核心流程

#### 3.2.1 标准过期清理流程（以 CSI 数据为例）

```python
async def execute(self, session: AsyncSession) -> Dict[str, Any]:
    # 1. 检查保留策略
    if self.retention_days <= 0:
        return {"cleaned_count": 0, "message": "Retention disabled"}
    
    # 2. 计算截止时间
    cutoff_date = datetime.utcnow() - timedelta(days=self.retention_days)
    
    # 3. 统计待删除记录
    count_query = select(func.count(CSIData.id)).where(
        CSIData.created_at < cutoff_date
    )
    total_count = await session.scalar(count_query)
    
    if total_count == 0:
        return {"cleaned_count": 0, "message": "No data to clean"}
    
    # 4. 分批删除
    cleaned_count = 0
    while cleaned_count < total_count:
        # 4.1 查询一批 ID
        id_query = select(CSIData.id).where(
            CSIData.created_at < cutoff_date
        ).limit(self.batch_size)
        
        result = await session.execute(id_query)
        ids_to_delete = [row[0] for row in result.fetchall()]
        
        if not ids_to_delete:
            break
        
        # 4.2 执行删除
        delete_query = delete(CSIData).where(CSIData.id.in_(ids_to_delete))
        await session.execute(delete_query)
        await session.commit()
        
        cleaned_count += len(ids_to_delete)
        
        # 4.3 延迟避免锁竞争
        await asyncio.sleep(0.1)
    
    return {
        "cleaned_count": cleaned_count,
        "retention_days": self.retention_days,
        "cutoff_date": cutoff_date.isoformat()
    }
```

#### 3.2.2 孤儿会话清理流程

```python
async def execute(self, session: AsyncSession) -> Dict[str, Any]:
    # 1. 构建子查询条件
    orphaned_sessions_query = select(Session.id).where(
        and_(
            Session.created_at < cutoff_date,
            Session.status.in_(["completed", "failed", "cancelled"]),
            ~Session.id.in_(select(CSIData.session_id).where(...)),
            ~Session.id.in_(select(PoseDetection.session_id))
        )
    )
    
    # 2. 查询所有孤儿会话 ID
    result = await session.execute(orphaned_sessions_query)
    orphaned_ids = [row[0] for row in result.fetchall()]
    
    if not orphaned_ids:
        return {"cleaned_count": 0, "message": "No orphaned sessions"}
    
    # 3. 一次性删除（非批量）
    delete_query = delete(Session).where(Session.id.in_(orphaned_ids))
    await session.execute(delete_query)
    await session.commit()
    
    return {"cleaned_count": len(orphaned_ids), ...}
```

#### 3.2.3 无效数据清理流程

```python
async def execute(self, session: AsyncSession) -> Dict[str, Any]:
    total_cleaned = 0
    
    # 1. 清理无效 CSI 数据
    invalid_csi_query = select(CSIData.id).where(
        or_(
            CSIData.is_valid == False,
            CSIData.amplitude == None,
            # ... 其他条件
        )
    )
    result = await session.execute(invalid_csi_query)
    invalid_csi_ids = [row[0] for row in result.fetchall()]
    
    if invalid_csi_ids:
        delete_query = delete(CSIData).where(CSIData.id.in_(invalid_csi_ids))
        await session.execute(delete_query)
        total_cleaned += len(invalid_csi_ids)
    
    # 2. 清理无效姿态检测（类似逻辑）
    # ...
    
    await session.commit()
    return {"cleaned_count": total_cleaned, ...}
```

### 3.3 关键数据结构

#### 3.3.1 清理任务统计
```python
{
    "name": str,           # 任务名称
    "enabled": bool,       # 是否启用
    "last_run": str,       # ISO 格式时间戳
    "run_count": int,      # 执行次数
    "error_count": int,    # 错误次数
    "total_cleaned": int,  # 累计清理记录数
}
```

#### 3.3.2 清理结果
```python
{
    "task": str,
    "status": "success" | "error",
    "start_time": str,
    "duration_ms": float,
    "cleaned_count": int,
    # 任务特定字段：
    "retention_days": int,      # 过期清理任务
    "cutoff_date": str,         # 过期清理任务
    "orphan_threshold_days": int,  # 孤儿清理任务
    "invalid_csi_count": int,   # 无效数据清理任务
    "invalid_pose_count": int,  # 无效数据清理任务
}
```

### 3.4 批量删除策略

| 任务类型 | 批量大小 | 批次延迟 | 说明 |
|---------|---------|---------|------|
| 过期数据清理 | `cleanup_batch_size` (默认 1000) | 100ms | 避免长事务和锁竞争 |
| 孤儿会话清理 | 无（一次性） | 无 | 数据量通常较小 |
| 无效数据清理 | 无（一次性） | 无 | 先查询再删除 |

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
cleanup.py
├── src.config.settings.Settings
├── src.database.connection.get_database_manager
├── src.database.models
│   ├── CSIData
│   ├── PoseDetection
│   ├── SystemMetric
│   ├── AuditLog
│   ├── Session
│   └── Device
└── src.logger.get_logger
```

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|-----|---------|------|
| CleanupTask 基类 | 24-91 | 抽象基类定义 |
| OldCSIDataCleanup | 94-149 | CSI 数据过期清理 |
| OldPoseDetectionCleanup | 152-207 | 姿态检测过期清理 |
| OldMetricsCleanup | 210-265 | 系统指标过期清理 |
| OldAuditLogCleanup | 268-323 | 审计日志过期清理 |
| OrphanedSessionCleanup | 326-368 | 孤儿会话清理 |
| InvalidDataCleanup | 371-433 | 无效数据清理 |
| CleanupManager | 436-566 | 清理管理器 |
| 全局实例管理 | 569-578 | 单例模式实现 |
| 周期执行入口 | 581-598 | run_periodic_cleanup |

### 4.3 调用方引用

| 调用方 | 路径 | 用途 |
|-------|------|------|
| CLI 任务命令 | `src/cli.py:316` | 手动触发清理 |
| CLI 状态命令 | `src/cli.py:361` | 获取清理状态 |
| 启动命令 | `src/commands/start.py:158-163` | 启动周期清理任务 |

---

## 5. 依赖与外部交互

### 5.1 Python 标准库
- `asyncio` - 异步执行
- `datetime` - 时间计算
- `typing` - 类型注解
- `contextlib` - 上下文管理器

### 5.2 第三方依赖
- `sqlalchemy` - 数据库操作
  - `select`, `delete`, `func` - SQL 构造
  - `and_`, `or_` - 逻辑操作符

### 5.3 数据库操作详情

#### 5.3.1 过期数据删除模式
```python
# 1. 统计查询
select(func.count(Model.id)).where(Model.created_at < cutoff_date)

# 2. 分批查询 ID
select(Model.id).where(Model.created_at < cutoff_date).limit(batch_size)

# 3. 批量删除
delete(Model).where(Model.id.in_(ids_to_delete))
```

#### 5.3.2 孤儿会话查询模式
```python
select(Session.id).where(
    and_(
        Session.created_at < cutoff_date,
        Session.status.in_(["completed", "failed", "cancelled"]),
        ~Session.id.in_(select(CSIData.session_id).where(CSIData.session_id.isnot(None))),
        ~Session.id.in_(select(PoseDetection.session_id))
    )
)
```

### 5.4 配置依赖

```python
# 来自 Settings
cleanup_interval_seconds: int = 3600  # 1小时
cleanup_batch_size: int = 1000

# 保留策略
csi_data_retention_days: int = 30
pose_detection_retention_days: int = 30
metrics_retention_days: int = 7
audit_log_retention_days: int = 90
orphaned_session_threshold_days: int = 7
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险
1. **大批量删除锁竞争**
   - 风险：虽然使用了批量删除，但高并发场景下仍可能产生锁等待
   - 影响：影响在线业务写入性能
   - 建议：考虑使用 `SKIP LOCKED` 或分区表按分区删除

2. **NOT IN 子查询性能问题**
   - 位置：`OrphanedSessionCleanup` 第 346-347 行
   - 风险：子查询返回大量数据时性能极差
   - 建议：改为 `NOT EXISTS` 或 `LEFT JOIN` 方式

3. **长时间事务**
   - 风险：无效数据清理可能涉及大量记录，形成长事务
   - 影响：阻塞 VACUUM，导致表膨胀
   - 建议：对无效数据清理也采用分批策略

#### 6.1.2 中优先级风险
1. **级联删除风险**
   - 模型定义中使用了 `cascade="all, delete-orphan"`
   - 风险：误删关联数据
   - 缓解：当前清理逻辑已避开有数据关联的会话

2. **时区问题**
   - 使用 `datetime.utcnow()` 计算截止时间
   - 风险：如果数据库使用非 UTC 时区，可能产生偏差
   - 建议：统一使用数据库的 `NOW()` 函数

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|-----|---------|------|
| retention_days = 0 | 跳过清理 | 文档化此行为 |
| 单批次删除失败 | 已删除部分提交，后续继续 | 考虑整体事务 |
| 清理过程中新数据写入 | 新数据不会被清理（正确） | - |
| 孤儿会话关联数据正在写入 | 可能误删 | 增加时间窗口检查 |

### 6.3 改进建议

#### 6.3.1 性能优化
1. **NOT IN 改为 NOT EXISTS**
   ```python
   # 当前（低效）
   ~Session.id.in_(select(CSIData.session_id)...)
   
   # 建议（高效）
   ~exists().where(CSIData.session_id == Session.id)
   ```

2. **添加清理进度记录**
   - 记录每批删除的进度，支持断点续传

3. **分区表支持**
   - 对时间序列数据（CSI、Metrics）使用分区表
   - 清理时直接删除分区而非逐行删除

#### 6.3.2 功能增强
1. **软删除支持**
   - 添加 `deleted_at` 字段，先标记后物理删除
   - 支持数据恢复

2. **清理预览模式**
   - 添加 `dry_run` 选项，预览将要清理的数据

3. **清理策略配置化**
   - 支持按表配置不同的批量大小和延迟

#### 6.3.3 监控增强
1. **清理指标上报**
   - 将清理统计写入 `SystemMetric` 表

2. **慢清理告警**
   - 单表清理超过阈值时触发告警

### 6.4 配置建议

```python
# 生产环境推荐配置
cleanup_interval_seconds = 3600  # 每小时执行
cleanup_batch_size = 5000        # 根据数据库性能调整

# 保留策略（根据合规要求调整）
csi_data_retention_days = 90
pose_detection_retention_days = 90
metrics_retention_days = 30
audit_log_retention_days = 365
orphaned_session_threshold_days = 1  # 尽快清理孤儿会话
```
