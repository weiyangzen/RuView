# Alerting Module Research Document

## Executive Summary

The `alerting` module in `wifi-densepose-mat` is a critical component of the Mass Casualty Assessment Tool (MAT) responsible for emergency notification generation, dispatch, and triage-based priority management. It bridges survivor detection and rescue team coordination, implementing a multi-channel alert system with automatic escalation capabilities.

---

## 1. 场景与职责 (Scenarios & Responsibilities)

### 1.1 核心场景

| 场景 | 描述 | 触发条件 |
|------|------|----------|
| **Survivor Detection Alert** | 新检测到幸存者时生成初始警报 | 检测管道确认生命体征且置信度≥阈值 |
| **Status Change Alert** | 幸存者分诊状态变化时通知 | 生命体征更新导致分诊级别变化 |
| **Escalation Alert** | 未确认警报超时自动升级 | 警报挂起时间超过配置阈值 |
| **Mass Casualty Assessment** | 大规模伤亡事件资源评估 | 多幸存者场景下的整体严重性评估 |

### 1.2 模块职责

1. **Alert Generation**: 基于幸存者数据生成结构化警报载荷
2. **Priority Management**: 将分诊状态映射为警报优先级，支持动态升级
3. **Multi-channel Dispatch**: 支持控制台、音频等多种通知渠道
4. **Lifecycle Management**: 管理警报从生成到解决的完整生命周期
5. **Triage Integration**: 集成 START 协议分诊计算

### 1.3 在系统架构中的位置

```
┌─────────────────────────────────────────────────────────────┐
│                    DisasterResponse                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Detection  │→│ Localization │→│    Alerting      │  │
│  │   Pipeline   │  │   Service    │  │    Module        │  │
│  └──────────────┘  └──────────────┘  └────────┬─────────┘  │
│                                               ↓             │
│                                    ┌──────────────────┐    │
│                                    │  Rescue Teams    │    │
│                                    │  (Console/Audio) │    │
│                                    └──────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的 (Feature Purposes)

### 2.1 AlertGenerator - 警报生成器

**目的**: 将原始幸存者检测数据转换为人类可读的、可操作的警报信息

**核心功能**:
- 基于幸存者分诊状态自动生成警报优先级
- 格式化生命体征数据（呼吸、心跳、运动）
- 生成针对救援场景的建议操作
- 支持区域名称映射以提供地理位置上下文

**生成内容结构**:
```
AlertPayload {
    title: "{TriageStatus} Survivor Detected - {ZoneName}",
    message: "Survivor ID, Zone, Triage, Confidence, Vital Signs, Location",
    recommended_action: 根据分诊状态的建议操作,
    metadata: {zone_id, confidence}
}
```

### 2.2 AlertDispatcher - 警报调度器

**目的**: 管理警报的分发、确认、升级和解决

**核心功能**:
- 多处理器并行分发（Console、Audio等）
- 挂起警报的容量管理（默认最大50个）
- 自动升级机制（超时或容量达到阈值）
- 警报生命周期状态机管理

**状态机**:
```
Pending → Acknowledged → InProgress → Resolved
   ↓           ↓              ↓
Cancelled   Escalated      Expired
```

### 2.3 TriageService - 分诊服务

**目的**: 提供基于 START 协议的标准化分诊计算

**核心功能**:
- 从生命体征计算分诊状态（Immediate/Delayed/Minor/Deceased/Unknown）
- 大规模伤亡事件评估（MCI Assessment）
- 资源需求计算
- 优先级计算器（支持多因素加权）

---

## 3. 具体技术实现 (Technical Implementation)

### 3.1 关键数据结构

#### 3.1.1 Alert 领域模型

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/alert.rs

pub struct Alert {
    id: AlertId,                    // UUID v4
    survivor_id: SurvivorId,        // 关联幸存者
    priority: Priority,             // Critical/High/Medium/Low
    payload: AlertPayload,          // 警报内容
    status: AlertStatus,            // 生命周期状态
    created_at: DateTime<Utc>,
    acknowledged_at: Option<DateTime<Utc>>,
    acknowledged_by: Option<String>,
    resolution: Option<AlertResolution>,
    escalation_count: u32,          // 升级次数追踪
}

pub enum Priority {
    Critical = 1,   // Immediate 分诊
    High = 2,       // Delayed 分诊
    Medium = 3,     // Minor/Unknown 分诊
    Low = 4,        // Deceased
}

pub struct AlertPayload {
    pub title: String,
    pub message: String,
    pub triage_status: TriageStatus,
    pub location: Option<Coordinates3D>,
    pub recommended_action: String,
    pub deadline: Option<DateTime<Utc>>,
    pub metadata: HashMap<String, String>,
}
```

#### 3.1.2 AlertConfig 配置

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/dispatcher.rs

pub struct AlertConfig {
    pub audio_enabled: bool,              // 启用音频警报
    pub visual_enabled: bool,             // 启用视觉警报
    pub escalation_timeout_secs: u64,     // 升级超时（默认300秒）
    pub max_pending_alerts: usize,        // 最大挂起警报数（默认50）
    pub auto_ack_secs: u64,               // 自动确认时间（0=禁用）
}
```

#### 3.1.3 MassCasualtyAssessment 大规模伤亡评估

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/triage_service.rs

pub struct MassCasualtyAssessment {
    pub total: u32,
    pub immediate: u32,
    pub delayed: u32,
    pub minor: u32,
    pub deceased: u32,
    pub unknown: u32,
    pub severity: SeverityLevel,      // Minimal/Moderate/Major/Critical
    pub resource_level: ResourceLevel, // Minimal/Standard/Enhanced/MultiAgency/MutualAid
}
```

### 3.2 关键流程

#### 3.2.1 警报生成流程

```
Survivor Detected
       ↓
AlertGenerator::generate()
       ↓
├─ Priority::from_triage(survivor.triage_status())
├─ create_payload(survivor)
│   ├─ format_vital_signs()    // 呼吸、心跳、运动
│   ├─ format_location()       // 3D坐标、深度
│   └─ recommend_action()      // 基于分诊的建议
       ↓
Alert::new(survivor_id, priority, payload)
```

**代码路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/generator.rs:28-33`

#### 3.2.2 警报分发流程

```
AlertDispatcher::dispatch(alert)
       ↓
├─ Store in pending_alerts (RwLock<HashMap>)
├─ tracing::info!()  // 结构化日志
├─ For each handler in handlers:
│   └─ handler.handle(&alert).await
│       ├─ ConsoleAlertHandler: 打印格式化警报
│       └─ AudioAlertHandler: 播放优先级对应音频模式
├─ Check capacity: pending_count >= max_pending_alerts?
│   └─ Yes: escalate_oldest()  // 升级最旧的10%
       ↓
Ok(())
```

**代码路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/dispatcher.rs:65-104`

#### 3.2.3 分诊计算流程（START协议）

```
VitalSignsReading
       ↓
TriageCalculator::calculate()
       ↓
├─ has_vitals()? → No → Unknown
├─ assess_breathing()
│   ├─ Agonal → Immediate
│   ├─ TooFast (>30 BPM) → Immediate
│   ├─ TooSlow (<10 BPM) → Immediate
│   └─ Normal → Continue
├─ assess_movement()
│   ├─ Responsive + Normal breathing → Minor
│   ├─ Moving + Normal breathing → Delayed
│   ├─ Unresponsive + Normal breathing → Immediate
│   └─ ...
       ↓
TriageStatus
```

**代码路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/triage.rs:93-108`

#### 3.2.4 优先级计算（多因素）

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/triage_service.rs:115-150

pub fn calculate_with_factors(
    status: &TriageStatus,
    deteriorating: bool,           // 生命体征恶化
    time_since_detection_mins: u64, // 检测后时间
    depth_meters: Option<f64>,     // 埋藏深度
) -> Priority {
    // 1. 基础优先级
    let base = Priority::from_triage(status);
    
    // 2. 恶化升级
    if deteriorating { upgrade_one_level(base) }
    
    // 3. 时间因素（>30分钟且Medium→High）
    if time_since_detection_mins > 30 && priority == Medium { High }
    
    // 4. 深度因素（>3米且High→Critical）
    if depth > 3.0 && priority == High { Critical }
}
```

### 3.3 协议与接口

#### 3.3.1 AlertHandler Trait

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/dispatcher.rs:222-229

#[async_trait::async_trait]
pub trait AlertHandler: Send + Sync {
    fn name(&self) -> &str;
    async fn handle(&self, alert: &Alert) -> Result<(), MatError>;
}
```

**内置实现**:
- `ConsoleAlertHandler`: 格式化打印到控制台，带优先级图标（🔴🟠🟡🔵）
- `AudioAlertHandler`: 音频模式播放，支持硬件检测（DISPLAY/PULSE_SERVER环境变量）

#### 3.3.2 音频模式映射

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/alert.rs:79-86

pub fn audio_pattern(&self) -> &'static str {
    match self {
        Priority::Critical => "rapid_beep",    // 连续快速
        Priority::High => "double_beep",       // 双响
        Priority::Medium => "single_beep",     // 单响
        Priority::Low => "soft_tone",          // 柔和
    }
}
```

---

## 4. 关键代码路径与文件引用 (Key Code Paths)

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/
├── mod.rs                 # 模块导出
├── generator.rs           # 警报生成 (288 lines)
├── dispatcher.rs          # 警报调度 (376 lines)
└── triage_service.rs      # 分诊服务 (317 lines)
```

### 4.2 关键文件引用

| 功能 | 文件路径 | 关键行号 |
|------|----------|----------|
| Alert 领域模型 | `src/domain/alert.rs` | 1-459 |
| Triage 计算 | `src/domain/triage.rs` | 1-350 |
| Survivor 实体 | `src/domain/survivor.rs` | 1-424 |
| 主库集成 | `src/lib.rs` | 118-121, 297, 311-337, 516-532 |
| API 状态管理 | `src/api/state.rs` | 175-206 |
| API 处理器 | `src/api/handlers.rs` | 543-678 |
| 领域事件 | `src/domain/events.rs` | 171-247 |

### 4.3 核心函数索引

**AlertGenerator** (`src/alerting/generator.rs`):
- `generate()` - L28: 生成标准警报
- `generate_escalation()` - L36: 生成升级警报
- `generate_status_change()` - L58: 生成状态变更警报
- `create_payload()` - L99: 创建载荷
- `recommend_action()` - L196: 建议操作

**AlertDispatcher** (`src/alerting/dispatcher.rs`):
- `dispatch()` - L65: 分发警报
- `acknowledge()` - L107: 确认警报
- `resolve()` - L124: 解决警报
- `check_escalations()` - L161: 检查升级
- `escalate_oldest()` - L193: 升级最旧警报

**TriageService** (`src/alerting/triage_service.rs`):
- `calculate_triage()` - L13: 计算分诊
- `evaluate_mass_casualty()` - L31: 大规模伤亡评估
- `calculate_with_factors()` - L115: 多因素优先级

---

## 5. 依赖与外部交互 (Dependencies & External Interactions)

### 5.1 内部依赖

```rust
// alerting/mod.rs 依赖关系
use crate::domain::{Alert, AlertId, Priority, Survivor};  // 领域模型
use crate::MatError;                                      // 错误类型
use super::AlertGenerator;                                // 内部模块
```

### 5.2 外部 Crate 依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `parking_lot` | `RwLock` 用于并发警报存储 | 0.12 |
| `async-trait` | `AlertHandler` trait 异步方法 | 0.1 |
| `tracing` | 结构化日志记录 | 0.1 |
| `chrono` | 时间戳处理 | 0.4 |
| `uuid` | AlertId/SurvivorId 生成 | 1.6 |

### 5.3 调用方分析

**直接调用方**:

1. **DisasterResponse** (`src/lib.rs`):
   - L311: `AlertDispatcher::new(config.alert_config.clone())`
   - L516: `self.alert_dispatcher.generate_alert(survivor)?`
   - L531: `self.alert_dispatcher.dispatch(alert).await`

2. **API Handlers** (`src/api/handlers.rs`):
   - L651: `state.update_alert(alert_id, |a| a.acknowledge(...))`

3. **Survivor** (`src/domain/survivor.rs`):
   - L325-335: `should_alert()` 决定是否生成警报

### 5.4 事件集成

警报模块与领域事件系统紧密集成：

```rust
// src/domain/events.rs:171-211

pub enum AlertEvent {
    AlertGenerated { alert_id, survivor_id, priority, timestamp },
    AlertAcknowledged { alert_id, acknowledged_by, timestamp },
    AlertEscalated { alert_id, previous_priority, new_priority, reason, timestamp },
    AlertResolved { alert_id, resolution, timestamp },
    AlertCancelled { alert_id, reason, timestamp },
}
```

事件由 `DisasterResponse::scan_cycle()` 在警报生成时发出（`src/lib.rs:L522-529`）。

---

## 6. 风险、边界与改进建议 (Risks, Boundaries & Improvements)

### 6.1 已知风险

#### 6.1.1 内存管理风险

**风险**: 挂起警报使用无界 `HashMap` 存储，虽然配置了 `max_pending_alerts`，但在高并发场景下仍可能消耗大量内存。

**代码位置**: `src/alerting/dispatcher.rs:39`
```rust
pending_alerts: parking_lot::RwLock<HashMap<AlertId, Alert>>,
```

**缓解**: 容量检查在 `dispatch()` 中执行，但非原子操作，存在竞态条件窗口。

#### 6.1.2 音频处理风险

**风险**: `AudioAlertHandler` 仅模拟音频输出，实际平台集成是空实现。

**代码位置**: `src/alerting/dispatcher.rs:298-317`
```rust
async fn handle(&self, alert: &Alert) -> Result<(), MatError> {
    if self.audio_available {
        // Platform audio integration point.  // TODO: 未实现
        tracing::info!(...);
    }
}
```

#### 6.1.3 持久化缺失

**风险**: 警报仅存储在内存中，服务重启会丢失所有挂起警报。

**影响**: 灾难恢复场景下可能导致救援任务中断。

### 6.2 边界条件

| 边界 | 当前行为 | 限制 |
|------|----------|------|
| 最大挂起警报 | 50（可配置） | 超过时升级最旧10% |
| 升级超时 | 300秒（可配置） | 仅对 Pending 状态警报 |
| 优先级上限 | Critical | 无法继续升级 |
| 音频硬件检测 | 环境变量检查 | 可能误报/漏报 |

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **持久化存储支持**
   ```rust
   // 建议: 添加 AlertRepository trait
   pub trait AlertRepository: Send + Sync {
       async fn save(&self, alert: &Alert) -> Result<(), MatError>;
       async fn load_pending(&self) -> Result<Vec<Alert>, MatError>;
       async fn update_status(&self, id: &AlertId, status: AlertStatus) -> Result<(), MatError>;
   }
   ```

2. **音频子系统实现**
   - 集成平台特定音频 API（Linux: ALSA/PulseAudio, Windows: WASAPI, macOS: CoreAudio）
   - 或集成第三方 crate 如 `rodio`

3. **原子性容量控制**
   ```rust
   // 使用 semaphore 或原子计数器替代事后检查
   pending_semaphore: tokio::sync::Semaphore,
   ```

#### 6.3.2 中优先级改进

4. **警报去重机制**
   - 同一幸存者在短时间内的重复检测应合并/更新现有警报
   - 添加 `survivor_id` 索引到 `pending_alerts`

5. **批量分发优化**
   ```rust
   // 当前: 顺序调用每个 handler
   for handler in &self.handlers {
       handler.handle(&alert).await;  // 顺序执行
   }
   
   // 建议: 并行分发
   futures::future::join_all(
       self.handlers.iter().map(|h| h.handle(&alert))
   ).await;
   ```

6. **可配置的分诊阈值**
   - 当前呼吸频率阈值（10-30 BPM）硬编码
   - 应支持按年龄组（儿童/成人/老人）配置

#### 6.3.3 低优先级改进

7. **警报模板系统**
   - 支持多语言警报消息
   - 可自定义的消息模板

8. **指标与监控**
   ```rust
   // 添加 Prometheus 指标
   alerts_generated_total: Counter,
   alerts_pending_duration: Histogram,
   escalation_total: Counter,
   ```

9. **WebSocket 实时推送**
   - 当前 API 状态支持广播，但 alerting 模块未直接集成
   - 建议 `AlertDispatcher` 接受 `broadcast_tx` 发送实时更新

### 6.4 测试覆盖分析

当前测试状况：
- ✅ `generator.rs`: 3 个单元测试（生成、升级、状态变更）
- ✅ `dispatcher.rs`: 3 个单元测试（分发、确认、解决）
- ✅ `triage_service.rs`: 4 个单元测试（分诊计算、优先级、MCI评估）

**测试缺口**:
- ❌ 并发场景测试（多线程 dispatch）
- ❌ 容量边界测试（max_pending_alerts 触发）
- ❌ 升级超时测试（时间敏感逻辑）
- ❌ Handler 错误恢复测试（部分 handler 失败场景）

---

## 7. 附录

### 7.1 配置示例

```rust
use wifi_densepose_mat::AlertConfig;

let config = AlertConfig {
    audio_enabled: true,
    visual_enabled: true,
    escalation_timeout_secs: 300,  // 5分钟
    max_pending_alerts: 50,
    auto_ack_secs: 0,              // 禁用自动确认
};
```

### 7.2 警报生命周期时序图

```
Time →
─────────────────────────────────────────────────────────>
[Detection]    [Dispatch]      [Ack]        [Resolve]
   │               │              │              │
   ▼               ▼              ▼              ▼
┌──────┐      ┌────────┐     ┌──────┐      ┌────────┐
│Detect│─────→│Pending │────→│Ack'd │─────→│Resolved│
│      │      │        │     │      │      │        │
└──────┘      │ 300s   │     └──────┘      └────────┘
              │ timeout│
              ▼        │
         ┌────────┐    │
         │Escalate│────┘
         │High→Crit
         └────────┘
```

### 7.3 相关文档索引

- START Protocol: https://www.fema.gov/pdf/emergency/usr/start.pdf
- 项目 README: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/README.md`
- API 文档: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/`

---

*Research completed by: kimi (k2p5)*
*Date: 2026-04-05*
*Scope: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/*
