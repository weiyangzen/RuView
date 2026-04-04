# ind_confined_space.rs 研究文档

## 场景与职责

本模块实现**密闭空间作业监控**，属于 ADR-041 Category 5 Industrial（工业与专业应用）模块。主要用于监控工人在密闭空间（如储罐、人孔、 vessels）内的安全状态，满足 OSHA 密闭空间监控要求。

### 核心应用场景
- **石油化工**：储罐、反应釜内部作业监控
- **市政工程**：下水道、隧道、人孔作业安全
- **船舶维修**：油舱、压载舱内部作业
- **矿业**：矿井、巷道人员安全监控

### 合规标准
- 满足 OSHA 29 CFR 1910.146 密闭空间标准
- 符合工业安全监控的"proof of life"（生命确认）要求

---

## 功能点目的

### 1. 进出检测（Entry/Exit Detection）
- **目的**：通过存在状态转换检测工人进入/离开密闭空间
- **机制**：10 帧防抖确认，防止误触发

### 2. 持续呼吸确认（Continuous Breathing Confirmation）
- **目的**：确认工人生命体征正常
- **阈值**：最低 4 BPM（breaths per minute）
- **报告频率**：每 100 帧（约 5 秒）发送一次确认

### 3. 紧急救援告警（Emergency Extraction Alert）
- **目的**：呼吸停止超过 15 秒时触发救援警报
- **触发条件**：300 帧（@20Hz）无有效呼吸检测
- **安全等级**：最高优先级告警

### 4. 静止告警（Immobile Alert）
- **目的**：检测工人完全静止超过 60 秒（可能昏迷或失去意识）
- **触发条件**：1200 帧（@20Hz）无运动检测
- **区分**：与呼吸停止告警独立，但可能同时触发

---

## 具体技术实现

### 关键常量定义

```rust
const BREATHING_CEASE_FRAMES: u32 = 300;    // 15秒 = 300帧 @ 20Hz
const IMMOBILE_FRAMES: u32 = 1200;          // 60秒 = 1200帧 @ 20Hz
const MIN_BREATHING_BPM: f32 = 4.0;         // 最低有效呼吸频率
const MIN_MOTION_ENERGY: f32 = 0.02;        // 最小运动能量阈值
const ENTRY_EXIT_DEBOUNCE: u8 = 10;         // 进出检测防抖帧数
const BREATHING_REPORT_INTERVAL: u32 = 100; // 呼吸确认报告间隔（~5秒）
const MIN_PRESENCE_VAR: f32 = 0.005;        // 最小存在方差（排除噪声）
```

### Event ID 分配（510-514 系列）

| Event ID | 常量名 | 含义 | 触发条件 |
|----------|--------|------|----------|
| 510 | `EVENT_WORKER_ENTRY` | 工人进入 | 存在状态从 false → true |
| 511 | `EVENT_WORKER_EXIT` | 工人离开 | 存在状态从 true → false |
| 512 | `EVENT_BREATHING_OK` | 呼吸正常 | 周期性确认（每 5 秒） |
| 513 | `EVENT_EXTRACTION_ALERT` | 紧急救援 | 呼吸停止 > 15 秒 |
| 514 | `EVENT_IMMOBILE_ALERT` | 静止告警 | 无运动 > 60 秒 |

### 核心数据结构

#### WorkerState 枚举
```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum WorkerState {
    Empty,            // 空间内无工人
    Present,          // 工人在内，生命体征正常
    BreathingCeased,  // 工人在内，呼吸停止（危险）
    Immobile,         // 工人在内，完全静止（危险）
}
```

#### ConfinedSpaceMonitor 结构
```rust
pub struct ConfinedSpaceMonitor {
    state: WorkerState,              // 当前工人状态
    present_count: u8,               // 连续存在帧计数
    absent_count: u8,                // 连续缺席帧计数
    worker_inside: bool,             // 防抖后的存在状态
    no_breathing_frames: u32,        // 无呼吸帧计数
    no_motion_frames: u32,           // 无运动帧计数
    frame_count: u32,                // 帧计数器
    last_breathing_bpm: f32,         // 上次报告的呼吸频率
    extraction_alerted: bool,        // 救援告警已触发标志（防重复）
    immobile_alerted: bool,          // 静止告警已触发标志（防重复）
}
```

### 关键处理流程

#### `process_frame()` 主处理流程

```rust
pub fn process_frame(
    &mut self,
    presence: i32,           // 主机报告的存在标志
    breathing_bpm: f32,      // 主机报告的呼吸频率
    motion_energy: f32,     // 主机报告的运动能量
    variance: f32,          // CSI 平均方差
) -> &[(i32, f32)]
```

**处理步骤详解：**

##### Step 1: 防抖存在检测
```rust
let raw_present = presence > 0 && variance > MIN_PRESENCE_VAR;

if raw_present {
    self.present_count = self.present_count.saturating_add(1);
    self.absent_count = 0;
} else {
    self.absent_count = self.absent_count.saturating_add(1);
    self.present_count = 0;
}

// 状态转换（带防抖）
if self.present_count >= ENTRY_EXIT_DEBOUNCE {
    self.worker_inside = true;
}
if self.absent_count >= ENTRY_EXIT_DEBOUNCE {
    self.worker_inside = false;
}
```

##### Step 2: 进出事件检测
```rust
// 进入事件
if self.worker_inside && !was_inside {
    self.state = WorkerState::Present;
    self.no_breathing_frames = 0;
    self.no_motion_frames = 0;
    self.extraction_alerted = false;
    self.immobile_alerted = false;
    emit EVENT_WORKER_ENTRY;
}

// 离开事件
if !self.worker_inside && was_inside {
    self.state = WorkerState::Empty;
    emit EVENT_WORKER_EXIT;
}
```

##### Step 3: 生命体征监控（仅当工人在内时）

**呼吸监控：**
```rust
if breathing_bpm >= MIN_BREATHING_BPM {
    self.no_breathing_frames = 0;
    self.last_breathing_bpm = breathing_bpm;
    self.extraction_alerted = false;
    
    // 从 BreathingCeased 状态恢复
    if self.state == WorkerState::BreathingCeased {
        self.state = WorkerState::Present;
    }
    
    // 周期性呼吸确认报告
    if self.frame_count % BREATHING_REPORT_INTERVAL == 0 {
        emit EVENT_BREATHING_OK(breathing_bpm);
    }
} else {
    self.no_breathing_frames += 1;
}
```

**运动监控：**
```rust
if motion_energy > MIN_MOTION_ENERGY {
    self.no_motion_frames = 0;
    self.immobile_alerted = false;
    
    // 从 Immobile 状态恢复
    if self.state == WorkerState::Immobile {
        self.state = WorkerState::Present;
    }
} else {
    self.no_motion_frames += 1;
}
```

##### Step 4: 紧急告警

**救援告警（呼吸停止）：**
```rust
if self.no_breathing_frames >= BREATHING_CEASE_FRAMES
    && !self.extraction_alerted
{
    self.state = WorkerState::BreathingCeased;
    self.extraction_alerted = true;
    let seconds = self.no_breathing_frames as f32 / 20.0;
    emit EVENT_EXTRACTION_ALERT(seconds);
}
```

**静止告警：**
```rust
if self.no_motion_frames >= IMMOBILE_FRAMES
    && !self.immobile_alerted
{
    self.state = WorkerState::Immobile;
    self.immobile_alerted = true;
    let seconds = self.no_motion_frames as f32 / 20.0;
    emit EVENT_IMMOBILE_ALERT(seconds);
}
```

### 状态机转换图

```
                    ┌─────────────┐
                    │   Empty     │
                    └──────┬──────┘
                           │ worker_inside = true
                           ▼
                    ┌─────────────┐
         ┌─────────│   Present   │◄─────────┐
         │         └──────┬──────┘          │
         │                │                 │
breathing│         motion │ stopped         │breathing
resumes  │                ▼                 │resumes
         │    motion  ┌─────────────┐       │
         └────────────│  Immobile   │       │
                      └─────────────┘       │
                                            │
                      ┌─────────────────────┘
                      │
         breathing    ▼
         stopped  ┌─────────────┐
        ┌────────│BreathingCeased│
        │        └─────────────┘
        │
        │worker_inside = false
        ▼
   ┌─────────────┐
   │   Empty     │
   └─────────────┘
```

---

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/ind_confined_space.rs
```

### 模块导出
在 `lib.rs` 中导出：
```rust
// Category 5: Industrial & Specialized (ADR-041, event IDs 500-599)
pub mod ind_confined_space;
```

### Event Type 注册
在 `lib.rs` 的 `event_types` 模块中：
```rust
// ind_confined_space (510-514)
pub const WORKER_ENTRY: i32 = 510;
pub const WORKER_EXIT: i32 = 511;
pub const BREATHING_OK: i32 = 512;
pub const EXTRACTION_ALERT: i32 = 513;
pub const IMMOBILE_ALERT: i32 = 514;
```

---

## 依赖与外部交互

### 外部依赖
- **libm**: 无（本模块仅使用基本数值运算）

### 主机 API 输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `presence` | `i32` | 主机存在检测 | 0/1 存在标志 |
| `breathing_bpm` | `f32` | 主机呼吸检测算法 | 呼吸频率（次/分钟） |
| `motion_energy` | `f32` | 主机运动分析 | 归一化运动能量 |
| `variance` | `f32` | 主机 CSI 处理 | 平均 CSI 方差 |

### 输入数据质量要求
- **呼吸检测精度**：需要能够检测 4-30 BPM 范围内的呼吸
- **运动检测灵敏度**：需要能够区分微动（如呼吸引起的胸部运动）和大幅度运动
- **存在检测可靠性**：方差阈值 `MIN_PRESENCE_VAR` 用于过滤噪声

### 输出事件
通过 `process_frame()` 返回的事件数组，由主机通过 `csi_emit_event()` 发送。

### 模块间依赖
- **无直接依赖**：本模块为独立监控器
- **与主机关系**：依赖主机提供准确的呼吸和运动检测数据

---

## 风险、边界与改进建议

### 潜在风险

#### 1. 呼吸检测依赖主机算法
- **风险**：如果主机的呼吸检测算法在特定环境（高噪声、多径）下失效，可能导致误告警或漏告警
- **影响**：生命安全关键应用，误报可能导致不必要的救援行动，漏报可能危及生命

#### 2. 硬编码的时间阈值
- **风险**：15 秒呼吸停止和 60 秒静止的阈值可能不适合所有应用场景
- **影响**：某些高危环境可能需要更短的响应时间

#### 3. 状态恢复机制
- **风险**：`extraction_alerted` 和 `immobile_alerted` 标志只在进入事件时重置
- **影响**：如果工人短暂离开后立即返回，告警标志被重置，但可能错过某些边界情况

#### 4. 使用 `unsafe` 的静态事件数组
```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```
- **风险**：与 `ind_clean_room.rs` 相同的未定义行为隐患

### 边界条件

| 场景 | 行为 |
|------|------|
| `presence > 0` 但 `variance < MIN_PRESENCE_VAR` | 视为不存在（过滤噪声） |
| `breathing_bpm = 0` | 立即开始无呼吸帧计数 |
| `motion_energy = 0` | 立即开始无运动帧计数 |
| 呼吸和运动同时停止 | 两个独立告警都可能触发 |
| 工人在告警后恢复 | 状态自动恢复为 `Present` |
| 空间为空时 | 不监控生命体征，不触发告警 |

### 性能预算
- **目标**：< 2ms 每帧（ADR-041 Category 5 要求）
- **实际**：纯数值运算，无复杂循环，预计 < 0.1ms

### 改进建议

#### 1. 可配置的时间阈值
```rust
pub struct ConfinedSpaceConfig {
    pub extraction_timeout_seconds: u32,  // 默认 15
    pub immobile_timeout_seconds: u32,    // 默认 60
    pub min_breathing_bpm: f32,           // 默认 4.0
}
```

#### 2. 分级告警机制
- **预警**：呼吸频率异常但未达到停止阈值
- **紧急告警**：当前的最高级别告警

#### 3. 环境自适应阈值
- 基于历史数据自动调整 `MIN_MOTION_ENERGY`
- 适应不同工人的活动基线

#### 4. 多工人支持
- 当前设计假设单工人场景
- 扩展支持多工人独立监控

#### 5. 消除 `unsafe` 代码
使用返回固定数组的方式替代静态可变变量。

#### 6. 增强诊断信息
- 在告警事件中包含更多上下文（如最后已知的呼吸频率）
- 添加调试日志输出选项

### 测试覆盖
当前测试包含：
- 初始化状态验证
- 工人进入检测
- 工人离开检测
- 周期性呼吸确认
- 救援告警（无呼吸场景）
- 静止告警
- 空空间无告警验证

**建议补充**：
- 状态恢复测试（从 BreathingCeased/Immobile 恢复）
- 防抖边界测试（恰好 10 帧存在/缺席）
- 并发事件测试（多个事件同时触发）
- 长时间运行稳定性测试
