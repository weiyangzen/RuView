# alert.rs 深度研究文档

## 场景与职责

`alert.rs` 是 WiFi-DensePose MAT (Mass Casualty Assessment Tool) 系统的**紧急警报核心模块**，负责定义和管理向救援团队发送的紧急通知。在灾难救援场景中，当系统检测到幸存者时，需要立即生成优先级排序的警报，确保救援资源能够高效分配。

该模块在整体架构中的位置：
- **所属 crate**: `wifi-densepose-mat`
- **所属模块**: `domain` (领域层)
- **上下游关系**: 
  - 上游：由 `alerting/dispatcher.rs` 和 `DisasterResponse::scan_cycle()` 调用生成警报
  - 下游：依赖 `TriageStatus` (来自 `triage.rs`)、`SurvivorId` (来自 `survivor.rs`)、`Coordinates3D` (来自 `coordinates.rs`)

## 功能点目的

### 1. 警报身份标识 (`AlertId`)
- **目的**: 为每个警报提供全局唯一标识符
- **实现**: 基于 UUID v4 的 newtype 模式封装
- **特性**: 支持 Display trait 用于日志输出，支持 serde 序列化

### 2. 优先级系统 (`Priority`)
- **目的**: 实现四级优先级分类，确保关键警报优先处理
- **级别定义**:
  - `Critical` (1): 需立即行动
  - `High` (2): 需紧急关注
  - `Medium` (3): 重要但不紧急
  - `Low` (4): 信息性
- **与分诊状态映射**: `Priority::from_triage()` 将 `TriageStatus` 转换为对应优先级
- **视觉/听觉提示**: 提供颜色编码和音频模式用于多模态警报

### 3. 警报负载 (`AlertPayload`)
- **目的**: 封装警报的完整信息内容
- **字段设计**:
  - `title`: 人类可读的标题
  - `message`: 详细消息
  - `triage_status`: 关联的分诊状态
  - `location`: 可选的 3D 坐标位置
  - `recommended_action`: 建议采取的行动
  - `deadline`: 时间关键截止日期
  - `metadata`: 可扩展的键值对元数据
- **构建器模式**: 支持链式调用构建复杂负载

### 4. 警报状态机 (`AlertStatus`)
- **目的**: 跟踪警报从生成到解决的完整生命周期
- **状态流转**:
  ```
  Pending → Acknowledged → InProgress → Resolved
     ↓           ↓              ↓
  Cancelled   (可取消)      (可取消)
     ↓
  Expired
  ```

### 5. 解决记录 (`AlertResolution` / `ResolutionType`)
- **目的**: 记录警报的最终处理结果
- **解决类型**:
  - `Rescued`: 幸存者被成功救援
  - `FalsePositive`: 误报
  - `Deceased`: 幸存者在救援前死亡
  - `Superseded`: 被新信息取代
  - `TimedOut`: 超时
  - `Other`: 其他

### 6. 警报实体 (`Alert`)
- **目的**: 完整的警报领域对象，封装所有警报相关数据和业务逻辑
- **核心功能**:
  - 生命周期管理：acknowledge, start_work, resolve, cancel
  - 自动升级：escalate() 实现优先级递增
  - 状态查询：is_pending(), is_active()
  - 时间追踪：age(), time_since_ack()
  - 升级判断：needs_escalation() 基于等待时间自动判断

## 具体技术实现

### 关键数据结构

```rust
// 警报ID - UUID 封装
pub struct AlertId(Uuid);

// 四级优先级枚举
pub enum Priority {
    Critical = 1,
    High = 2,
    Medium = 3,
    Low = 4,
}

// 警报负载 - 使用构建器模式
pub struct AlertPayload {
    pub title: String,
    pub message: String,
    pub triage_status: TriageStatus,
    pub location: Option<Coordinates3D>,
    pub recommended_action: String,
    pub deadline: Option<DateTime<Utc>>,
    pub metadata: HashMap<String, String>,
}

// 警报状态机
pub enum AlertStatus {
    Pending,
    Acknowledged,
    InProgress,
    Resolved,
    Cancelled,
    Expired,
}

// 完整警报实体
pub struct Alert {
    id: AlertId,
    survivor_id: SurvivorId,
    priority: Priority,
    payload: AlertPayload,
    status: AlertStatus,
    created_at: DateTime<Utc>,
    acknowledged_at: Option<DateTime<Utc>>,
    acknowledged_by: Option<String>,
    resolution: Option<AlertResolution>,
    escalation_count: u32,
}
```

### 关键流程

#### 1. 警报创建流程
```rust
// 1. 创建负载
let payload = AlertPayload::new(title, message, triage_status)
    .with_location(coords)
    .with_action("Deploy rescue team immediately");

// 2. 创建警报
let alert = Alert::new(survivor_id, priority, payload);
```

#### 2. 优先级升级流程
```rust
pub fn escalate(&mut self) {
    self.escalation_count += 1;
    if self.priority != Priority::Critical {
        self.priority = match self.priority {
            Priority::Low => Priority::Medium,
            Priority::Medium => Priority::High,
            Priority::High => Priority::Critical,
            Priority::Critical => Priority::Critical,
        };
    }
}
```

#### 3. 分诊到优先级映射
```rust
pub fn from_triage(status: &TriageStatus) -> Self {
    match status {
        TriageStatus::Immediate => Priority::Critical,
        TriageStatus::Delayed => Priority::High,
        TriageStatus::Minor => Priority::Medium,
        TriageStatus::Deceased => Priority::Low,
        TriageStatus::Unknown => Priority::Medium,
    }
}
```

#### 4. 自动升级判断
```rust
pub fn needs_escalation(&self, max_pending_seconds: i64) -> bool {
    if !self.is_pending() {
        return false;
    }
    self.age().num_seconds() > max_pending_seconds
}
```

### 协议与序列化

- **Serde 支持**: 所有核心类型都支持 `serde` feature 门控的序列化/反序列化
- **格式**: JSON (通过 serde_json)
- **用途**: 警报持久化、网络传输、事件日志

## 关键代码路径与文件引用

### 当前文件内关键路径

| 行号 | 代码元素 | 说明 |
|------|----------|------|
| 9-35 | `AlertId` | UUID 封装的唯一标识符 |
| 37-98 | `Priority` | 四级优先级枚举及转换逻辑 |
| 100-161 | `AlertPayload` | 警报负载及构建器模式 |
| 163-211 | `AlertStatus`/`AlertResolution` | 状态机和解决类型 |
| 213-370 | `Alert` | 完整警报实体及业务逻辑 |
| 372-459 | Tests | 单元测试覆盖 |

### 外部依赖文件

| 文件路径 | 依赖内容 | 用途 |
|----------|----------|------|
| `domain/triage.rs` | `TriageStatus` | 分诊状态映射到优先级 |
| `domain/survivor.rs` | `SurvivorId` | 关联到幸存者 |
| `domain/coordinates.rs` | `Coordinates3D` | 位置信息 |
| `alerting/dispatcher.rs` | `AlertDispatcher` | 实际分发警报 |
| `lib.rs` | `DisasterResponse::scan_cycle()` | 生成警报的调用点 |

### 调用链

```
DisasterResponse::scan_cycle() (lib.rs:451)
  → AlertDispatcher::generate_alert() (alerting/dispatcher.rs)
    → Alert::new() (alert.rs:231)
      → AlertId::new()
      → Priority::from_triage()
  → AlertDispatcher::dispatch()
    → 通过网络/消息队列发送
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 时间戳处理 (`DateTime<Utc>`) |
| `uuid` | UUID 生成 |
| `serde` (optional) | 序列化支持 |

### 内部模块依赖

```rust
use super::{SurvivorId, TriageStatus, Coordinates3D};  // 来自 domain 子模块
```

### 特征实现

- `Debug`: 所有类型的调试输出
- `Clone`: 所有类型的深拷贝
- `PartialEq`/`Eq`: 用于比较和集合
- `Hash`: `AlertId` 和 `Priority` 支持哈希
- `Display`: 用户友好的字符串表示
- `Default`: 合理的默认值

## 风险、边界与改进建议

### 当前风险

1. **时间精度问题**
   - `age()` 和 `time_since_ack()` 使用 `Utc::now()` 在调用时计算
   - 风险：在分布式系统中时钟不同步可能导致错误判断
   - 建议：考虑使用单调时钟或显式时间源注入

2. **升级次数溢出**
   - `escalation_count` 是 `u32`，理论上可能溢出
   - 风险：极低（需要 40 亿次升级）
   - 建议：添加 saturating_add 或明确限制

3. **状态转换验证不足**
   - `start_work()` 仅检查 `Acknowledged` 状态
   - 风险：可能从非法状态转换
   - 建议：添加更严格的状态机验证

### 边界情况

1. **Critical 优先级无法再升级**
   - 已实现保护：升级逻辑检查 `!= Priority::Critical`
   - 测试覆盖：test_alert_escalation 验证此边界

2. **取消警报的解决记录**
   - `cancel()` 方法自动创建 `ResolutionType::Other` 记录
   - 边界：`resolved_by` 字段为 None

3. **元数据 HashMap 增长**
   - 无大小限制，可能被滥用
   - 建议：添加最大条目数或大小限制

### 改进建议

1. **添加过期机制**
   ```rust
   // 建议添加
   pub fn expire_if_needed(&mut self, max_age: Duration) {
       if self.is_pending() && self.age() > max_age {
           self.status = AlertStatus::Expired;
       }
   }
   ```

2. **优先级权重系统**
   - 当前：离散四级
   - 建议：支持浮点权重或子优先级，用于更细粒度的排序

3. **警报合并逻辑**
   - 同一幸存者的多个警报可能需要合并
   - 建议：添加 `Alert::should_merge_with(&self, other: &Alert) -> bool`

4. **持久化支持**
   - 当前仅内存存储
   - 建议：集成 EventStore 实现警报历史持久化

5. **批量升级接口**
   ```rust
   // 建议添加
   pub fn escalate_all(pending_alerts: &mut [Alert], max_age: Duration) {
       for alert in pending_alerts {
           if alert.needs_escalation(max_age.as_secs() as i64) {
               alert.escalate();
           }
       }
   }
   ```

6. **增强测试覆盖**
   - 当前：基本生命周期、升级、优先级映射
   - 缺失：并发场景、边界条件（如极长 deadline）、序列化/反序列化测试
