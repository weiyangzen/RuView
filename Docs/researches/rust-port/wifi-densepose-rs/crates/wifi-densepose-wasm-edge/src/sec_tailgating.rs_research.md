# sec_tailgating.rs 深度研究文档

## 1. 场景与职责

### 1.1 业务场景
`sec_tailgating.rs` 实现**尾随检测**模块，属于 ADR-041 Category 2 Security（安全与防护）类别。该模块专门用于检测门禁系统中的尾随行为：
- **办公楼门禁**: 防止未授权人员跟随员工进入
- **地铁站闸机**: 检测逃票行为
- **机场安检**: 防止人员绕过安检流程
- **高安全区域**: 数据中心、实验室等敏感区域

### 1.2 核心职责
- **尾随检测**: 识别两人或多人快速连续通过门禁
- **单人通行确认**: 区分正常单人通行和尾随
- **多人通行检测**: 检测三人及以上的群体尾随
- **噪声过滤**: 排除短暂干扰和传感器噪声

### 1.3 事件定义（230系列）
| 事件ID | 事件名称 | 说明 | 值含义 |
|--------|----------|------|--------|
| 230 | TAILGATE_DETECTED | 尾随检测 | 检测到的峰值数 |
| 231 | SINGLE_PASSAGE | 单人通行 | 峰值能量值 |
| 232 | MULTI_PASSAGE | 多人通行 | 检测到的峰值数 |

### 1.4 性能预算
- **预算类别**: L (<2ms)
- **实际复杂度**: O(1) 每帧，固定缓冲区

---

## 2. 功能点目的

### 2.1 检测原理

尾随检测基于**运动能量峰值聚类**原理：
- **单人通行**: 产生一个平滑的能量峰值
- **尾随行为**: 产生两个（或更多）紧密间隔的峰值
- **检测窗口**: 在第一个峰值后的时间窗口内寻找后续峰值

### 2.2 状态机设计

```
Idle ──(energy > threshold)──> InPeak ──(energy drops)──> Watching
  ^                                                            │
  │                                                            │
  └──(window expired)──────────────────────────────────────────┘
```

**状态说明**：
- **Idle**: 等待运动能量上升
- **InPeak**: 正在追踪一个能量峰值
- **Watching**: 峰值结束，观察窗口期内是否有新峰值

### 2.3 峰值检测逻辑

**峰值开始**: `motion_energy > threshold`
**峰值结束**: `motion_energy < peak_max × ENERGY_VALLEY_FRAC` (30%)
**有效峰值**: 
- 持续时间 ≥ MIN_PEAK_FRAMES (3帧)
- 最大能量 ≥ MIN_PEAK_ENERGY (1.5)

### 2.4 关键阈值参数

| 参数 | 值 | 说明 |
|------|-----|------|
| ENERGY_PEAK_THRESH | 2.0 | 峰值检测阈值 |
| ENERGY_VALLEY_FRAC | 0.3 | 峰值结束判定比例 |
| TAILGATE_WINDOW | 60 帧 (3秒@20Hz) | 尾随检测窗口 |
| MIN_PEAK_ENERGY | 1.5 | 最小峰值能量 |
| MIN_PEAK_FRAMES | 3 | 最小峰值持续帧数 |
| COOLDOWN | 100 帧 (5秒) | 事件冷却期 |
| MAX_PEAKS | 8 | 最大追踪峰值数 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 峰值检测状态枚举
#[derive(Clone, Copy, PartialEq)]
enum PeakState {
    Idle,       // 等待峰值
    InPeak,     // 正在峰值中
    Watching,   // 观察窗口期
}

/// 尾随检测器
pub struct TailgateDetector {
    state: PeakState,              // 当前状态
    peak_max: f32,                 // 当前峰值最大能量
    peak_frames: u8,               // 当前峰值持续帧数
    peaks_in_window: u8,           // 窗口内峰值计数
    peak_energies: [f32; 8],       // 峰值能量记录
    frames_since_peak: u32,        // 距上一峰值帧数
    single_passages: u32,          // 单人通行总数
    tailgate_count: u32,           // 尾随事件总数
    cd_tailgate: u16,              // 尾随事件冷却
    cd_passage: u16,               // 通行事件冷却
    frame_count: u32,              // 总帧计数
    prev_energy: f32,              // 上一帧能量
    var_accum: f32,                // 方差累积（噪声估计）
    var_count: u32,                // 方差样本数
    noise_floor: f32,              // 噪声基底估计
}
```

### 3.2 关键流程

#### 3.2.1 主处理流程（process_frame）
```rust
pub fn process_frame(
    &mut self,
    motion_energy: f32,
    _presence: i32,        // 预留
    _n_persons: i32,       // 预留
    variance: f32,         // 用于噪声估计
) -> &[(i32, f32)]
```

**处理步骤**：
1. 更新帧计数器和冷却计数器
2. 更新噪声基底估计（20帧滑动窗口）
3. 计算动态阈值: `max(ENERGY_PEAK_THRESH, noise_floor × 3.0)`
4. 根据当前状态执行状态机逻辑
5. 返回事件数组

#### 3.2.2 噪声基底估计

```rust
self.var_accum += variance;
self.var_count += 1;
if self.var_count >= 20 {
    self.noise_floor = (self.var_accum / self.var_count as f32).max(0.1);
    self.var_accum = 0.0;
    self.var_count = 0;
}

let threshold = ENERGY_PEAK_THRESH.max(self.noise_floor * 3.0);
```

**目的**: 自适应调整阈值，适应不同环境噪声水平

#### 3.2.3 状态机逻辑

**Idle → InPeak**：
```rust
PeakState::Idle => {
    if motion_energy > threshold {
        self.state = PeakState::InPeak;
        self.peak_max = motion_energy;
        self.peak_frames = 1;
        self.peaks_in_window = 0;  // 重置窗口计数
    }
}
```

**InPeak → Watching**：
```rust
PeakState::InPeak => {
    if motion_energy > self.peak_max {
        self.peak_max = motion_energy;
    }
    self.peak_frames += 1;
    
    // 峰值结束判定
    if motion_energy < self.peak_max * ENERGY_VALLEY_FRAC {
        if self.peak_frames >= MIN_PEAK_FRAMES 
           && self.peak_max >= MIN_PEAK_ENERGY {
            // 有效峰值
            self.peak_energies[peaks_in_window] = self.peak_max;
            self.peaks_in_window += 1;
            self.state = PeakState::Watching;
            self.frames_since_peak = 0;
        } else {
            // 噪声峰值，重置
            self.state = PeakState::Idle;
        }
    }
}
```

**Watching → InPeak（新峰值）**：
```rust
PeakState::Watching => {
    self.frames_since_peak += 1;
    
    // 窗口期内检测到新峰值
    if motion_energy > threshold {
        self.state = PeakState::InPeak;
        self.peak_max = motion_energy;
        self.peak_frames = 1;
        return &[];  // 继续观察
    }
    
    // 窗口过期，评估结果
    if self.frames_since_peak >= TAILGATE_WINDOW {
        self.evaluate_passage();
    }
}
```

#### 3.2.4 通行评估

```rust
fn evaluate_passage(&mut self) {
    if self.peaks_in_window >= 2 {
        // 尾随检测
        if self.cd_tailgate == 0 {
            EVENTS[ne] = (EVENT_TAILGATE_DETECTED, peaks_in_window as f32);
            self.cd_tailgate = COOLDOWN;
            self.tailgate_count += 1;
        }
        
        // 同时报告多人通行
        if self.cd_passage == 0 {
            EVENTS[ne] = (EVENT_MULTI_PASSAGE, peaks_in_window as f32);
            self.cd_passage = COOLDOWN;
        }
    } else if self.peaks_in_window == 1 {
        // 单人通行
        if self.cd_passage == 0 {
            EVENTS[ne] = (EVENT_SINGLE_PASSAGE, self.peak_energies[0]);
            self.cd_passage = COOLDOWN;
            self.single_passages += 1;
        }
    }
    
    // 重置状态
    self.state = PeakState::Idle;
    self.peaks_in_window = 0;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── sec_tailgating.rs           # 本文件
├── lib.rs                      # 事件类型常量定义
└── vendor_common.rs            # 共享工具
```

### 4.2 关键代码片段

**事件定义**（行36-38）：
```rust
pub const EVENT_TAILGATE_DETECTED: i32 = 230;
pub const EVENT_SINGLE_PASSAGE: i32 = 231;
pub const EVENT_MULTI_PASSAGE: i32 = 232;
```

**阈值常量**（行22-34）：
```rust
const ENERGY_PEAK_THRESH: f32 = 2.0;
const ENERGY_VALLEY_FRAC: f32 = 0.3;
const TAILGATE_WINDOW: u32 = 60;
const MIN_PEAK_ENERGY: f32 = 1.5;
const COOLDOWN: u16 = 100;
const MIN_PEAK_FRAMES: u8 = 3;
const MAX_PEAKS: usize = 8;
```

**噪声估计**（行116-123）：
```rust
self.var_accum += variance;
self.var_count += 1;
if self.var_count >= 20 {
    self.noise_floor = (self.var_accum / self.var_count as f32).max(0.1);
    self.var_accum = 0.0;
    self.var_count = 0;
}
```

**动态阈值**（行125）：
```rust
let threshold = ENERGY_PEAK_THRESH.max(self.noise_floor * 3.0);
```

### 4.3 测试覆盖
测试模块（行223-410）包含8个测试用例：
- `test_init`: 初始化测试
- `test_single_passage`: 单人通行检测
- `test_tailgate_detection`: 尾随检测（两人）
- `test_widely_spaced_peaks_no_tailgate`: 间隔过大不触发
- `test_noise_spike_ignored`: 噪声峰值过滤
- `test_multi_passage_event`: 多人通行（三人）
- `test_low_energy_ignored`: 低能量过滤

**测试辅助函数**（行228-243）：
```rust
fn simulate_peak(det: &mut TailgateDetector, peak_energy: f32) -> Vec<(i32, f32)> {
    // 模拟上升沿和下降沿
    for i in 1..=5 { /* ramp up */ }
    for i in (0..5).rev() { /* ramp down */ }
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 条件 |
|------|------|------|
| libm::fabsf | 绝对值（预留）| no_std |

### 5.2 外部输入（Host API）
模块期望从 ESP32 主机接收：
- `motion_energy`: 运动能量值（主要输入）
- `variance`: 方差值（用于噪声估计）
- `presence`: 人员存在标志（预留）
- `n_persons`: 估计人数（预留）

### 5.3 预留参数说明
```rust
_presence: i32,
_n_persons: i32,
```
- 当前未使用，为未来多传感器融合预留
- 可用于增强检测准确性（如 presence 确认）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 紧密跟随检测
- **风险**: 两人几乎同时通过（无间隔）可能被识别为单峰值
- **场景**: 快速奔跑的尾随者
- **影响**: 漏检

#### 6.1.2 携带大件物品
- **风险**: 单人携带大行李箱可能产生双峰
- **场景**: 机场、酒店
- **影响**: 误报

#### 6.1.3 阈值敏感性
- **风险**: 固定阈值可能不适用于所有门禁类型
- **场景**: 旋转门 vs 平开门 vs 闸机

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 峰值数 > 8 | 超出部分不记录，但计数继续 |
| 窗口期内无新峰值 | 评估当前峰值数，发送对应事件 |
| 冷却期内 | 事件被抑制，计数器递减 |
| 噪声基底 > 0.67 | 阈值 = noise_floor × 3 > 2.0 |
| 峰值持续 < 3 帧 | 判定为噪声，丢弃 |

### 6.3 改进建议

#### 6.3.1 形状分析
```rust
// 分析峰值形状特征，区分人和物品
pub struct PeakFeatures {
    pub width: f32,      // 峰值宽度
    pub asymmetry: f32,  // 不对称度
    pub rise_rate: f32,  // 上升速率
}
```

#### 6.3.2 多传感器融合
```rust
// 利用预留的 presence 和 n_persons 参数
if presence > 0 && n_persons >= 2 {
    // 增强尾随检测置信度
}
```

#### 6.3.3 自适应窗口
```rust
// 根据历史数据调整窗口大小
pub fn adapt_window(&mut self, avg_passage_time: f32) {
    self.tailgate_window = (avg_passage_time * 1.5) as u32;
}
```

#### 6.3.4 方向感知
```rust
// 结合方向检测，区分进入和离开
pub fn set_direction(&mut self, direction: Direction) { ... }
```

#### 6.3.5 置信度评分
```rust
// 为检测结果增加置信度
let confidence = calculate_confidence(&self.peak_energies[..peaks_in_window]);
if confidence > CONFIDENCE_THRESH {
    emit_event(EVENT_TAILGATE_DETECTED, peaks_in_window as f32, confidence);
}
```

#### 6.3.6 学习模式
```rust
// 学习正常通行模式
pub fn learn_normal_patterns(&mut self, samples: &[PassagePattern]) { ... }
```

### 6.4 性能特征
- **时间复杂度**: O(1) 每帧
- **空间复杂度**: 固定 ~200B
- **检测延迟**: 3秒（窗口期）+ 峰值持续时间
- **预算符合性**: L (<2ms)，符合要求

---

## 7. 相关文档与参考

- **ADR-041**: Category 2 Security 模块规范
- **lib.rs**: 事件类型常量（TAILGATE_DETECTED = 230 等）
- **sec_perimeter_breach.rs**: 相关安全模块（周界入侵）
- **sec_loitering.rs**: 相关安全模块（徘徊检测）
- **信号处理**: 峰值检测算法
- **门禁系统**: 物理部署场景参考
