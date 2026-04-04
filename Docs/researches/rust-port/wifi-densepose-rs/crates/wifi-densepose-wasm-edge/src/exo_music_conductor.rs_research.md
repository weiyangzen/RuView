# exo_music_conductor.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_music_conductor.rs`
- **大小**: 17,531 bytes
- **所属模块**: WiFi-DensePose WASM Edge (Exotic/Research 类别)
- **ADR 参考**: ADR-041
- **事件 ID 范围**: 630-634

---

## 一、场景与职责

### 1.1 功能定位
`exo_music_conductor` 是一个**音乐指挥手势检测器**，通过分析 WiFi CSI 运动特征来提取音乐指挥参数。该模块能够从人体手臂的周期性运动中检测：
- 节拍速度 (BPM - Beats Per Minute)
- 节拍位置 (Beat Position 1-4)
- 动态级别 (Dynamic Level / MIDI Velocity)
- 特殊手势 (Cutoff 终止、Fermata 延音)

### 1.2 核心应用场景
- **智能家居音乐控制**: 通过空中手势控制音乐播放
- **无障碍交互**: 为行动不便者提供非接触式音乐控制
- **音乐教育**: 分析学生指挥手势的准确性
- **沉浸式体验**: 结合环境音乐响应用户动作

### 1.3 设计原理
音乐指挥动作具有以下可检测特征：
- **周期性**: 指挥动作通常是规律的节拍运动
- **幅度变化**: 强弱拍通过动作幅度表达
- **特殊手势**: Cutoff (突然停止)、Fermata (保持) 有独特运动特征

通过自相关分析 (Autocorrelation) 从运动能量中提取主导周期，实现节拍检测。

---

## 二、功能点目的

### 2.1 主要功能点

| 功能点 | 目的 | 输出事件 | 事件 ID |
|--------|------|----------|---------|
| 节拍检测 (Tempo) | 从周期性运动中提取 BPM | CONDUCTOR_BPM | 630 |
| 节拍位置 | 跟踪 4/4 拍中的当前拍 (1-4) | BEAT_POSITION | 631 |
| 动态级别 | 映射动作幅度到 MIDI 力度 (0-127) | DYNAMIC_LEVEL | 632 |
| 终止手势 | 检测突然停止动作 | GESTURE_CUTOFF | 633 |
| 延音手势 | 检测保持/暂停动作 | GESTURE_FERMATA | 634 |

### 2.2 事件定义
```rust
pub const EVENT_CONDUCTOR_BPM: i32 = 630;      // 检测到的速度 (BPM)
pub const EVENT_BEAT_POSITION: i32 = 631;      // 当前拍位置 1-4
pub const EVENT_DYNAMIC_LEVEL: i32 = 632;      // 动态级别 [0, 127]
pub const EVENT_GESTURE_CUTOFF: i32 = 633;     // 终止手势检测 (1.0)
pub const EVENT_GESTURE_FERMATA: i32 = 634;    // 延音手势检测 (1.0)
```

---

## 三、具体技术实现

### 3.1 核心数据结构

```rust
pub struct MusicConductorDetector {
    motion_buf: CircularBuffer<BUF_LEN>,    // 运动能量环形缓冲区 (128)
    autocorr: [f32; MAX_LAG],               // 自相关值 (64)
    tempo_ema: Ema,                         // BPM EMA 平滑
    dynamic_ema: Ema,                       // 动态级别 EMA
    peak_ema: Ema,                          // 运动峰值跟踪
    period_frames: u32,                     // 检测到的周期 (帧)
    beat_counter: u32,                      // 节拍计数器
    fermata_counter: u32,                   // 延音检测计数器
    fermata_active: bool,                   // 延音状态
    cutoff_detected: bool,                  // 终止检测状态
    prev_motion: f32,                       // 上一帧运动能量
    frame_count: u32,                       // 总帧数
    buf_mean: f32,                          // 缓冲区均值缓存
    buf_var: f32,                           // 缓冲区方差缓存
}
```

### 3.2 关键常量定义

```rust
const BUF_LEN: usize = 128;          // 环形缓冲区长度 (6.4s @ 20Hz)
const MAX_LAG: usize = 64;           // 最大自相关滞后 (60-600 BPM 范围)
const MIN_LAG: usize = 4;            // 最小滞后 (最大 300 BPM)
const MIN_FILL: usize = 32;          // 最小填充量才开始分析
const PEAK_THRESHOLD: f32 = 0.3;     // 自相关峰值阈值
const FRAME_RATE: f32 = 20.0;        // 帧率 (Hz)

// EMA 平滑参数
const DYNAMIC_ALPHA: f32 = 0.15;     // 动态级别平滑
const TEMPO_ALPHA: f32 = 0.1;        // 速度平滑
const PEAK_ALPHA: f32 = 0.2;         // 峰值跟踪

// 手势检测阈值
const CUTOFF_RATIO: f32 = 0.2;       // 终止: 当前/峰值 < 0.2
const FERMATA_MOTION_THRESH: f32 = 0.05;  // 延音: 运动 < 0.05
const FERMATA_MIN_FRAMES: u32 = 10;  // 延音: 最小持续帧数

// BPM 有效范围
const MIN_BPM: f32 = 30.0;
const MAX_BPM: f32 = 240.0;
```

### 3.3 处理流程

#### Step 1: 运动能量缓冲
```rust
self.motion_buf.push(motion_energy);
self.frame_count += 1;
```

#### Step 2: 峰值跟踪 (用于动态和终止检测)
```rust
if motion_energy > self.peak_ema.value {
    self.peak_ema.update(motion_energy);
} else {
    // 慢速衰减
    self.peak_ema.update(self.peak_ema.value * 0.995);
}
```

#### Step 3: 终止手势检测 (Cutoff)
```rust
self.cutoff_detected = false;
if self.peak_ema.value > 0.1 && self.prev_motion > 0.1 {
    let ratio = motion_energy / self.peak_ema.value;
    // 当前运动骤降到峰值 20% 以下，且之前运动超过峰值 50%
    if ratio < CUTOFF_RATIO && self.prev_motion / self.peak_ema.value > 0.5 {
        self.cutoff_detected = true;
    }
}
```

#### Step 4: 延音手势检测 (Fermata)
```rust
if motion_energy < FERMATA_MOTION_THRESH {
    self.fermata_counter += 1;
} else {
    self.fermata_counter = 0;
    self.fermata_active = false;
}
if self.fermata_counter >= FERMATA_MIN_FRAMES {
    self.fermata_active = true;
}
```

#### Step 5: 缓冲区统计计算
```rust
fn compute_stats(&mut self, fill: usize) {
    let n = fill as f32;
    let mut sum = 0.0f32;
    let mut sum_sq = 0.0f32;
    for i in 0..fill {
        let v = self.motion_buf.get(i);
        sum += v;
        sum_sq += v * v;
    }
    self.buf_mean = sum / n;
    self.buf_var = sum_sq / n - self.buf_mean * self.buf_mean;
}
```

#### Step 6: 自相关计算
```rust
fn compute_autocorrelation(&mut self, fill: usize) {
    let max_lag = min(fill / 2, MAX_LAG);
    let inv_var = 1.0 / self.buf_var;
    
    // 预线性化: 减去均值
    let mut linear = [0.0f32; BUF_LEN];
    for t in 0..fill {
        linear[t] = self.motion_buf.get(t) - self.buf_mean;
    }
    
    // 计算归一化自相关
    for k in 0..max_lag {
        let lag = k + 1;
        let pairs = fill - lag;
        let mut sum = 0.0f32;
        for t in 0..pairs {
            sum += linear[t] * linear[t + lag];
        }
        self.autocorr[k] = (sum / pairs as f32) * inv_var;
    }
}
```

#### Step 7: 主导周期检测
```rust
let max_lag = min(fill / 2, MAX_LAG);
let mut best_lag = 0usize;
let mut best_val = 0.0f32;

let mut i = MIN_LAG;
while i < max_lag.saturating_sub(1) {
    let prev = self.autocorr[i - 1];
    let curr = self.autocorr[i];
    let next = self.autocorr[i + 1];
    // 局部峰值检测
    if curr > prev && curr > next && curr > PEAK_THRESHOLD && curr > best_val {
        best_val = curr;
        best_lag = i + 1;  // 滞后是 1-indexed
    }
    i += 1;
}
```

#### Step 8: BPM 计算与平滑
```rust
if best_lag > 0 {
    let bpm = 60.0 * FRAME_RATE / best_lag as f32;  // BPM = 60 * Hz / lag
    if bpm >= MIN_BPM && bpm <= MAX_BPM {
        self.tempo_ema.update(bpm);
        self.period_frames = best_lag as u32;
    }
}
```

#### Step 9: 节拍位置跟踪
```rust
if self.period_frames > 0 {
    self.beat_counter += 1;
    if self.beat_counter >= self.period_frames {
        self.beat_counter = 0;
    }
}

let frames_per_beat = self.period_frames / BEATS_PER_MEASURE;  // 4/4 拍
let beat_position = (self.beat_counter / frames_per_beat) % BEATS_PER_MEASURE + 1;
```

#### Step 10: 动态级别计算 (MIDI Velocity)
```rust
let raw_dynamic = if self.peak_ema.value > 0.01 {
    (motion_energy / self.peak_ema.value) * 127.0
} else {
    0.0
};
let dynamic_level = self.dynamic_ema.update(clamp_f32(raw_dynamic, 0.0, 127.0));
```

#### Step 11: 事件发射
```rust
if self.tempo_ema.is_initialized() {
    EVENTS[n_ev++] = (EVENT_CONDUCTOR_BPM, self.tempo_ema.value);
    EVENTS[n_ev++] = (EVENT_BEAT_POSITION, beat_position as f32);
}
EVENTS[n_ev++] = (EVENT_DYNAMIC_LEVEL, dynamic_level);
if self.cutoff_detected {
    EVENTS[n_ev++] = (EVENT_GESTURE_CUTOFF, 1.0);
}
if self.fermata_active {
    EVENTS[n_ev++] = (EVENT_GESTURE_FERMATA, 1.0);
}
```

### 3.4 BPM 检测范围计算

| 滞后 (lag) | BPM | 说明 |
|------------|-----|------|
| 4 | 300 | MIN_LAG 限制 |
| 10 | 120 | 常见快板 |
| 20 | 60 | 常见行板 |
| 40 | 30 | MIN_BPM 限制 |
| 64 | 18.75 | MAX_LAG 限制 (低于 MIN_BPM 忽略) |

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| CircularBuffer | `vendor_common.rs` | 运动能量历史存储 |
| Ema | `vendor_common.rs` | BPM/动态/峰值平滑 |

### 4.2 代码调用图
```
process_frame(phase, amplitude, motion_energy, variance)
├── 运动能量缓冲 (motion_buf.push)
├── 峰值跟踪 (peak_ema)
├── 终止检测 (cutoff_detected)
├── 延音检测 (fermata_counter)
├── 数据充足性检查 (fill >= MIN_FILL)
├── 缓冲区统计 (compute_stats)
├── 自相关计算 (compute_autocorrelation)
├── 主导周期检测 (峰值搜索)
├── BPM 计算与 EMA 平滑
├── 节拍位置跟踪
├── 动态级别计算
└── 事件发射 (0-5 个事件)
```

### 4.3 关键函数清单

| 函数 | 行号 | 复杂度 | 说明 |
|------|------|--------|------|
| `new()` | 133 | O(1) | const 构造函数 |
| `process_frame()` | 161 | O(BUF_LEN × MAX_LAG) | 主处理流程 |
| `compute_stats()` | 314 | O(BUF_LEN) | 单遍均值方差 |
| `compute_autocorrelation()` | 329 | O(BUF_LEN × max_lag) | 核心算法 |
| `clamp_f32()` | 393 | O(1) | 工具函数 |
| `reset()` | 387 | O(1) | 状态重置 |

---

## 五、依赖与外部交互

### 5.1 外部依赖
```toml
[dependencies]
libm = "0.2"  # 测试中使用 fabsf, sinf
```

### 5.2 与 vendor_common 的交互
- **CircularBuffer<128>**: 存储 6.4 秒运动能量历史
  - `push()`: 添加新样本
  - `get(i)`: 获取第 i 个历史样本
  - `len()`: 当前填充量
  
- **Ema**: 三路平滑
  - `tempo_ema`: BPM 平滑 (α=0.1)
  - `dynamic_ema`: 动态级别平滑 (α=0.15)
  - `peak_ema`: 运动峰值跟踪 (α=0.2)

### 5.3 宿主环境交互
输入参数由宿主提供：
- `_phase`: 代表性子载波相位 (未使用)
- `_amplitude`: 代表性子载波幅度 (未使用)
- `motion_energy`: Tier 2 DSP 提供的运动能量 (核心输入)
- `_variance`: 代表性子载波方差 (未使用)

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 风险 1: 自相关计算复杂度
```rust
// O(BUF_LEN × max_lag) = 128 × 32 = 4096 乘加/帧
for k in 0..max_lag {
    for t in 0..pairs {
        sum += linear[t] * linear[t + lag];
    }
}
```
- **问题**: 每帧 4K 次乘加，在 ESP32-S3 WASM3 上可能接近预算上限
- **影响**: 可能超过 5ms S 级预算
- **缓解**: 可降采样至 64 点缓冲区

#### 风险 2: 静态事件缓冲区
```rust
static mut EVENTS: [(i32, f32); 5] = [(0, 0.0); 5];
```
- **问题**: mutable static 的线程安全问题
- **影响**: 单线程 WASM 环境可接受

#### 风险 3: 固定 4/4 拍假设
```rust
const BEATS_PER_MEASURE: u32 = 4;
```
- **问题**: 不支持 3/4、6/8 等其他拍号
- **影响**: 限制音乐类型适用性

#### 风险 4: 相位参数未使用
```rust
pub fn process_frame(&mut self, _phase: f32, _amplitude: f32, ...)
```
- **问题**: 多输入参数被忽略，可能错失信息
- **影响**: 仅依赖 motion_energy 可能不够鲁棒

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| fill < MIN_FILL (32) | 返回空事件 |
| buf_var < 1e-8 | 返回空事件 (无运动变化) |
| 无自相关峰值 | 不发射 BPM/BEAT 事件 |
| BPM 超出 [30, 240] | 忽略该检测结果 |
| peak_ema < 0.01 | 动态级别强制为 0 |

### 6.3 性能特征
- **时间复杂度**: O(BUF_LEN × MAX_LAG/2) ≈ 4K 操作/帧
- **空间复杂度**: 
  - CircularBuffer: 128 × 4 = 512 bytes
  - autocorr: 64 × 4 = 256 bytes
  - linear buffer: 128 × 4 = 512 bytes
  - 总计: ~1.3KB 栈空间
- **预算等级**: S (standard, < 5ms)
- **实际估算**: ESP32-S3 @ 240MHz，WASM3 解释执行约 2-3ms

### 6.4 改进建议

#### 建议 1: 多拍号支持
```rust
pub enum TimeSignature {
    TwoFour,    // 2/4
    ThreeFour,  // 3/4
    FourFour,   // 4/4 (default)
    SixEight,   // 6/8
}

pub fn set_time_signature(&mut self, ts: TimeSignature) {
    self.beats_per_measure = match ts { ... };
}
```

#### 建议 2: 降采样优化
```rust
// 每 2 帧计算一次自相关，降低 50% 计算量
if self.frame_count % 2 == 0 {
    self.compute_autocorrelation(fill);
}
```

#### 建议 3: 多特征融合
```rust
// 结合相位变化检测，提高鲁棒性
let phase_variance = compute_phase_variance(phases);
let combined_motion = motion_energy * (1.0 + phase_variance);
```

#### 建议 4: 自适应阈值
```rust
// 根据历史数据自适应调整 PEAK_THRESHOLD
pub fn adapt_threshold(&mut self) {
    let mean_peak = self.autocorr_history.mean();
    self.adaptive_threshold = mean_peak * 0.7;
}
```

#### 建议 5: 节拍预测
```rust
// 当检测稳定后，使用预测而非持续计算
if self.stability_ema.value > 0.9 {
    self.beat_counter = (self.frame_count % self.period_frames) as u32;
}
```

### 6.5 测试覆盖分析

现有测试覆盖：
- ✅ const 构造函数
- ✅ 数据不足时不发射事件
- ✅ 周期性运动 BPM 检测 (~120 BPM)
- ✅ 恒定运动无节拍
- ✅ 延音检测
- ✅ 终止检测
- ✅ 动态级别范围 [0, 127]
- ✅ 节拍位置范围 [1, 4]
- ✅ clamp_f32 工具函数
- ✅ reset 功能

缺失测试：
- ❌ 边界 BPM (30, 240)
- ❌ 快速拍号切换
- ❌ 噪声环境下的鲁棒性
- ❌ 多用户干扰场景

---

## 七、总结

`exo_music_conductor` 是一个创新的音乐控制接口模块，将 WiFi 感知从简单的存在检测扩展到细粒度的音乐交互。其核心优势：

1. **算法成熟**: 基于自相关的周期检测是信号处理经典方法
2. **MIDI 兼容**: 输出直接映射到标准音乐控制参数
3. **实时性**: 128 点缓冲区提供 6.4 秒历史，平衡延迟与精度
4. **手势丰富**: 支持速度、力度、特殊手势多维控制

主要限制在于固定 4/4 拍号和仅依赖运动能量单一特征。扩展拍号支持和多特征融合是主要改进方向。
