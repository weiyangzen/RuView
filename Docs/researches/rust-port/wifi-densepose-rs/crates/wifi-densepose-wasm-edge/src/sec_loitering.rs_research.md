# sec_loitering.rs 深度研究文档

## 1. 场景与职责

### 1.1 业务场景
`sec_loitering.rs` 实现**徘徊检测**模块，属于 ADR-041 Category 2 Security（安全与防护）类别。该模块用于检测人员在特定区域长时间停留的行为，适用于以下场景：
- 安全禁区监控（如机房、仓库、限制区域）
- 公共场所异常行为检测（如车站、商场）
- 周界防护（检测试图接近围栏的人员）

### 1.2 核心职责
- **徘徊行为检测**: 识别人员在区域内长时间静止停留
- **状态追踪**: 四状态机管理人员从进入到徘徊的完整流程
- **防抖处理**: 防止因短暂遮挡或检测噪声导致的误报
- **周期性报告**: 在徘徊持续期间定期上报状态

### 1.3 事件定义（240系列）
| 事件ID | 事件名称 | 说明 | 值含义 |
|--------|----------|------|--------|
| 240 | LOITERING_START | 开始徘徊 | 已停留秒数 |
| 241 | LOITERING_ONGOING | 持续徘徊 | 总停留秒数 |
| 242 | LOITERING_END | 徘徊结束 | 总停留秒数 |

### 1.4 性能预算
- **预算类别**: L (<2ms)
- **实际复杂度**: O(1) 每帧，无堆分配

---

## 2. 功能点目的

### 2.1 状态机设计

```
Absent ──(presence 检测)──> Entering ──(确认 debounce)──> Present
  ^                                                            │
  │                                                            │
  └──(离开 cooldown)──────── Loitering <──(停留阈值)───────────┘
```

**状态说明**：
- **Absent**: 区域内无人
- **Entering**: 检测到 presence，正在确认（防抖）
- **Present**: 确认有人，开始计时停留
- **Loitering**: 停留时间超过阈值，触发徘徊告警

### 2.2 关键阈值参数

| 参数 | 帧数 | 时间（@20Hz）| 用途 |
|------|------|--------------|------|
| ENTER_CONFIRM_FRAMES | 60 | 3秒 | 进入确认防抖 |
| DWELL_THRESHOLD | 6000 | 5分钟 | 徘徊判定阈值 |
| EXIT_COOLDOWN | 600 | 30秒 | 离开冷却（防止闪烁）|
| ONGOING_REPORT_INTERVAL | 600 | 30秒 | 持续报告间隔 |
| POST_END_COOLDOWN | 200 | 10秒 | 结束后再检测冷却 |
| STATIONARY_MOTION_THRESH | 0.5 | - | 静止判定阈值（低于此值为静止）|

### 2.3 静止判定逻辑
徘徊检测不仅基于时间，还基于运动状态：
```rust
let is_stationary = motion_energy < STATIONARY_MOTION_THRESH;
```
- 只有**静止状态**的帧才计入停留时间
- 运动中的 presence 不计入徘徊计时
- 这避免了将正常行走人员误判为徘徊

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 徘徊检测状态枚举
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum LoiterState {
    Absent,     // 无人
    Entering,   // 正在进入（确认中）
    Present,    // 有人（计时中）
    Loitering,  // 正在徘徊
}

/// 徘徊检测器
pub struct LoiteringDetector {
    state: LoiterState,           // 当前状态
    presence_frames: u32,         // 连续 presence 帧数
    dwell_frames: u32,           // 总停留帧数（仅静止时递增）
    absent_frames: u32,          // 连续 absence 帧数
    ongoing_timer: u32,          // 持续报告计时器
    post_end_cd: u32,            // 结束后冷却计数器
    frame_count: u32,            // 总帧计数
    loiter_count: u32,           // 徘徊事件总数
}
```

### 3.2 关键流程

#### 3.2.1 主处理流程（process_frame）
```rust
pub fn process_frame(&mut self, presence: i32, motion_energy: f32) -> &[(i32, f32)]
```

**输入参数**：
- `presence`: 人员存在标志（0=无人，1+=有人）
- `motion_energy`: 运动能量值

**处理步骤**：
1. 帧计数器递增
2. 递减 post_end_cd（结束后冷却）
3. 计算 presence 和 stationary 状态
4. 根据当前状态执行状态机逻辑
5. 返回事件数组

#### 3.2.2 状态转换逻辑

**Absent → Entering**：
```rust
LoiterState::Absent => {
    if is_present && self.post_end_cd == 0 {
        self.state = LoiterState::Entering;
        self.presence_frames = 1;
        self.absent_frames = 0;
    }
}
```
- 需要 presence 且不在结束后冷却期

**Entering → Absent（取消）**：
```rust
if is_present {
    self.presence_frames += 1;
    if self.presence_frames >= ENTER_CONFIRM_FRAMES {
        self.state = LoiterState::Present;
        self.dwell_frames = 0;
    }
} else {
    // 人在确认前离开
    self.state = LoiterState::Absent;
    self.presence_frames = 0;
}
```

**Present → Loitering**：
```rust
LoiterState::Present => {
    if is_present {
        self.absent_frames = 0;
        // 只有静止帧才计入停留
        if is_stationary {
            self.dwell_frames += 1;
        }
        
        if self.dwell_frames >= DWELL_THRESHOLD {
            self.state = LoiterState::Loitering;
            self.loiter_count += 1;
            // 发送 LOITERING_START 事件
        }
    } else {
        // 处理离开...
    }
}
```

**Loitering → Absent**：
```rust
LoiterState::Loitering => {
    if is_present {
        // 持续计时和报告
    } else {
        self.absent_frames += 1;
        if self.absent_frames >= EXIT_COOLDOWN {
            self.state = LoiterState::Absent;
            self.post_end_cd = POST_END_COOLDOWN;
            // 发送 LOITERING_END 事件
        }
    }
}
```

#### 3.2.3 持续报告机制
```rust
if self.ongoing_timer >= ONGOING_REPORT_INTERVAL {
    self.ongoing_timer = 0;
    // 发送 LOITERING_ONGOING 事件
    EVENTS[ne] = (EVENT_LOITERING_ONGOING, total_seconds);
}
```

### 3.3 事件生成

使用静态事件数组避免堆分配：
```rust
static mut EVENTS: [(i32, f32); 2] = [(0, 0.0); 2];
```

**事件触发条件**：
- **LOITERING_START**: 首次达到 DWELL_THRESHOLD
- **LOITERING_ONGOING**: 每 ONGOING_REPORT_INTERVAL 帧触发一次
- **LOITERING_END**: 离开冷却期结束后触发

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── sec_loitering.rs            # 本文件
├── lib.rs                      # 事件类型常量定义
└── vendor_common.rs            # 共享工具（本模块未直接使用）
```

### 4.2 关键代码片段

**事件定义**（行30-32）：
```rust
pub const EVENT_LOITERING_START: i32 = 240;
pub const EVENT_LOITERING_ONGOING: i32 = 241;
pub const EVENT_LOITERING_END: i32 = 242;
```

**阈值常量**（行17-28）：
```rust
const ENTER_CONFIRM_FRAMES: u32 = 60;      // 3秒 @ 20Hz
const DWELL_THRESHOLD: u32 = 6000;         // 5分钟 @ 20Hz
const EXIT_COOLDOWN: u32 = 600;            // 30秒 @ 20Hz
const STATIONARY_MOTION_THRESH: f32 = 0.5;
const ONGOING_REPORT_INTERVAL: u32 = 600;  // 30秒
const POST_END_COOLDOWN: u32 = 200;        // 10秒
```

**状态机核心**（行98-192）：
- 使用 `match self.state` 实现四状态分发
- 每个状态处理进入条件、退出条件和事件生成

**结束后冷却**（行89）：
```rust
self.post_end_cd = self.post_end_cd.saturating_sub(1);
```
- 使用 `saturating_sub` 防止下溢

### 4.3 测试覆盖
测试模块（行203-365）包含8个测试用例：
- `test_init`: 初始状态验证
- `test_entering_confirmation`: 进入确认防抖测试
- `test_entering_cancelled_on_absence`: 确认前离开测试
- `test_loitering_start_event`: 徘徊开始事件测试
- `test_loitering_ongoing_report`: 持续报告测试
- `test_loitering_end_with_cooldown`: 离开冷却测试
- `test_brief_absence_does_not_end_loitering`: 短暂离开不结束徘徊
- `test_moving_person_does_not_accumulate_dwell`: 运动中不计入停留

---

## 5. 依赖与外部交互

### 5.1 内部依赖
本模块相对独立，仅使用标准库（或 libm）的数学函数：
```rust
#[cfg(not(feature = "std"))]
use libm::{fabsf, sqrtf};
```

**注意**: 当前实现中未实际使用这些导入，可能是为后续扩展预留。

### 5.2 外部输入（Host API）
模块期望从 ESP32 主机接收：
- `presence`: 人员存在检测标志
- `motion_energy`: 运动能量值（用于静止判定）

### 5.3 事件输出
通过返回值的事件数组与主机交互：
```rust
-> &[(i32, f32)]  // (event_id, value) 对
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 静态变量使用（Unsafe）
```rust
static mut EVENTS: [(i32, f32); 2] = [(0, 0.0); 2];
```
- **风险**: 使用 `static mut` 和 `unsafe`
- **缓解**: WASM 单线程环境安全

#### 6.1.2 阈值硬编码
- **风险**: 5分钟阈值对所有场景可能不合适
- **场景**: 不同区域（大厅 vs 走廊）需要不同阈值

#### 6.1.3 单人假设
- **风险**: 状态机假设区域内最多一人
- **场景**: 多人同时徘徊时，状态可能混乱

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| motion_energy 恰好等于 0.5 | 判定为静止（< 阈值）|
| 恰好在阈值边界 presence | 需要连续帧确认 |
| 长时间运行 | frame_count 约 2.3 年后溢出 |
| 负 presence 值 | `presence > 0` 检查，负值视为无人 |

### 6.3 改进建议

#### 6.3.1 可配置阈值
```rust
pub struct LoiteringConfig {
    pub dwell_threshold_sec: u32,
    pub stationary_motion_thresh: f32,
    pub exit_cooldown_sec: u32,
}
```

#### 6.3.2 多人支持
```rust
pub struct LoiteringDetector<const MAX_PERSONS: usize> {
    person_states: [PersonState; MAX_PERSONS],
    // ...
}
```

#### 6.3.3 自适应阈值
```rust
// 基于历史数据自动调整 stationary 阈值
pub fn adapt_threshold(&mut self, history: &[f32]) { ... }
```

#### 6.3.4 区域分级
```rust
pub enum ZoneSensitivity {
    Low,      // 10分钟
    Medium,   // 5分钟（默认）
    High,     // 2分钟
}
```

#### 6.3.5 时间调度
```rust
// 不同时间段不同阈值（工作时间 vs 非工作时间）
pub fn set_schedule(&mut self, schedule: &TimeSchedule) { ... }
```

### 6.4 性能特征
- **时间复杂度**: O(1) 每帧
- **空间复杂度**: 固定 ~50 字节
- **无堆分配**: 符合嵌入式要求
- **预算符合性**: L (<2ms)，实际远低于预算

---

## 7. 相关文档与参考

- **ADR-041**: Category 2 Security 模块规范
- **lib.rs**: 事件类型常量（LOITERING_START = 240 等）
- **sec_perimeter_breach.rs**: 相关安全模块（周界入侵检测）
- **sec_panic_motion.rs**: 相关安全模块（恐慌运动检测）
