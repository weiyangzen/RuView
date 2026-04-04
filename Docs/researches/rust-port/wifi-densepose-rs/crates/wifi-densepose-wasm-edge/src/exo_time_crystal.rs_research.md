# exo_time_crystal.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_time_crystal.rs`
- **大小**: 15,781 bytes
- **所属模块**: WiFi-DensePose WASM Edge (Exotic/Research 类别)
- **ADR 参考**: ADR-041
- **事件 ID 范围**: 680-682

---

## 一、场景与职责

### 1.1 功能定位
`exo_time_crystal` 是一个**时间晶体检测器** (Temporal Symmetry Breaking Detector)，属于前沿物理概念在 WiFi 感知领域的创新应用。该模块通过分析运动能量的时间自相关来检测：
- **周期倍增** (Period Doubling): 离散时间平移对称性破缺特征
- **多人时间协调** (Multi-person Coordination): 非谐波比的多个自相关峰值
- **稳定性评分** (Stability): 模式在 10 秒窗口内的持续性

### 1.2 核心应用场景
- **群体行为分析**: 检测多人活动的协调程度
- **舞蹈/健身监测**: 分析动作与音乐节拍的同步
- **会议/课堂分析**: 检测参与者注意力集中度
- **物理实验**: 验证离散时间晶体理论在经典系统中的类比

### 1.3 设计原理
**时间晶体** (Time Crystal) 是物理学中的概念，指在时间上呈现周期性结构但不消耗能量的系统。本模块借鉴其核心思想：
- **Floquet 时间晶体判据**: 系统在驱动频率的亚谐波处振荡
- **周期倍增**: 当自相关在滞后 L 和 2L 处都有强峰值时，表明周期倍增
- **多人协调**: 非谐波比的多个峰值表示独立但协调的周期性运动

---

## 二、功能点目的

### 2.1 主要功能点

| 功能点 | 目的 | 输出事件 | 事件 ID |
|--------|------|----------|---------|
| 时间晶体检测 | 检测周期倍增模式 | CRYSTAL_DETECTED | 680 |
| 稳定性评分 | 评估模式持续性 | CRYSTAL_STABILITY | 681 |
| 协调指数 | 统计独立非谐波峰值数 | COORDINATION_INDEX | 682 |

### 2.2 事件定义
```rust
pub const EVENT_CRYSTAL_DETECTED: i32 = 680;    // 周期倍增数 (2=经典倍增)
pub const EVENT_CRYSTAL_STABILITY: i32 = 681;   // 稳定性评分 [0, 1]
pub const EVENT_COORDINATION_INDEX: i32 = 682;  // 非谐波峰值数
```

---

## 三、具体技术实现

### 3.1 核心数据结构

```rust
pub struct TimeCrystalDetector {
    motion_buf: CircularBuffer<BUF_LEN>,    // 运动能量缓冲区 (256点)
    autocorr: [f32; MAX_LAG],               // 自相关值 (128点)
    last_multiplier: u8,                    // 上次检测的倍增数
    stability_counter: u32,                 // 稳定性窗口计数器
    stability_persist: u32,                 // 持续检测计数
    stability_ema: Ema,                     // 稳定性 EMA 平滑
    coordination: u8,                       // 协调指数
    frame_count: u32,                       // 总帧数
    detected: bool,                         // 当前检测状态
    buf_mean: f32,                          // 缓冲区均值
    buf_var: f32,                           // 缓冲区方差
}
```

### 3.2 关键常量定义

```rust
const BUF_LEN: usize = 256;          // 缓冲区长度 (12.8s @ 20Hz)
const MAX_LAG: usize = 128;          // 最大滞后
const PEAK_THRESHOLD: f32 = 0.5;     // 峰值阈值
const MIN_FILL: usize = 64;          // 最小填充量
const HARMONIC_TOLERANCE: f32 = 0.05; // 谐波容差 (5%)
const MAX_PEAKS: usize = 8;          // 最大跟踪峰值数
const STABILITY_WINDOW: u32 = 200;   // 稳定性窗口 (10s @ 20Hz)
const STABILITY_ALPHA: f32 = 0.05;   // 稳定性 EMA
```

### 3.3 处理流程

#### Step 1: 数据缓冲
```rust
self.motion_buf.push(motion_energy);
self.frame_count += 1;
```

#### Step 2: 数据充足性检查
```rust
if fill < MIN_FILL { return &[]; }
```

#### Step 3: 缓冲区统计计算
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
    let var = sum_sq / n - self.buf_mean * self.buf_mean;
    self.buf_var = max(var, 0.0);  // 防止浮点误差
}
```

#### Step 4: 信号变化检查
```rust
if self.buf_var < 1e-8 { return &[]; }  // 恒定信号无晶体
```

#### Step 5: 自相关计算 (优化版本)
```rust
fn compute_autocorrelation(&mut self, fill: usize) {
    let max_lag = min(fill / 2, MAX_LAG);
    let inv_var = 1.0 / self.buf_var;
    
    // 预线性化: 减去均值，避免内循环减法
    let mut linear = [0.0f32; BUF_LEN];
    for t in 0..fill {
        linear[t] = self.motion_buf.get(t) - self.buf_mean;
    }
    
    // 计算归一化自相关
    for k in 0..max_lag {
        let lag = k + 1;
        let pairs = fill - lag;
        let mut sum = 0.0f32;
        let mut t = 0;
        while t < pairs {
            sum += linear[t] * linear[t + lag];
            t += 1;
        }
        self.autocorr[k] = (sum / pairs as f32) * inv_var;
    }
}
```

#### Step 6: 峰值检测
```rust
let max_lag = min(fill / 2, MAX_LAG);
let mut peak_lags = [0u16; MAX_PEAKS];
let mut peak_vals = [0.0f32; MAX_PEAKS];
let mut n_peaks = 0usize;

let mut i = 4;  // 跳过近零滞后
while i < max_lag.saturating_sub(1) {
    let prev = self.autocorr[i - 1];
    let curr = self.autocorr[i];
    let next = self.autocorr[i + 1];
    // 局部峰值检测
    if curr > prev && curr > next && curr > PEAK_THRESHOLD {
        if n_peaks < MAX_PEAKS {
            peak_lags[n_peaks] = (i + 1) as u16;
            peak_vals[n_peaks] = curr;
            n_peaks += 1;
        }
    }
    i += 1;
}
```

#### Step 7: 周期倍增检测
```rust
let mut detected_multiplier: u8 = 0;
'outer: for p in 0..n_peaks {
    let lag_l = peak_lags[p] as usize;
    let lag_2l = lag_l * 2;
    if lag_2l > max_lag { continue; }
    
    // 检查 lag 2L 附近是否有峰值 (+/- 2 容差)
    for q in 0..n_peaks {
        let lag_q = peak_lags[q] as usize;
        let diff = abs_diff(lag_q, lag_2l);
        if diff <= 2 && peak_vals[q] > PEAK_THRESHOLD {
            detected_multiplier = 2;  // 发现周期倍增
            break 'outer;
        }
    }
}
```

#### Step 8: 协调指数计算
```rust
fn count_non_harmonic_peaks(&self, lags: &[u16]) -> u8 {
    if lags.is_empty() { return 0; }
    if lags.len() == 1 { return 1; }
    
    let fundamental = lags[0] as f32;
    let mut independent = 1u8;  // 基频本身算一个
    
    for i in 1..lags.len() {
        let ratio = lags[i] as f32 / fundamental;
        let nearest_int = (ratio + 0.5) as u32;
        if nearest_int == 0 {
            independent += 1;
            continue;
        }
        let deviation = fabsf(ratio - nearest_int as f32) / nearest_int as f32;
        if deviation > HARMONIC_TOLERANCE {
            independent += 1;  // 非谐波峰值
        }
    }
    independent
}
```

#### Step 9: 稳定性跟踪
```rust
self.stability_counter += 1;
if detected_multiplier > 0 && detected_multiplier == self.last_multiplier {
    self.stability_persist += 1;
} else if detected_multiplier > 0 {
    self.stability_persist = 1;
}

if self.stability_counter >= STABILITY_WINDOW {
    let raw = self.stability_persist as f32 / STABILITY_WINDOW as f32;
    self.stability_ema.update(raw);
    self.stability_counter = 0;
    self.stability_persist = 0;
}
```

#### Step 10: 事件发射
```rust
if detected_multiplier > 0 {
    EVENTS[n_ev++] = (EVENT_CRYSTAL_DETECTED, detected_multiplier as f32);
}
EVENTS[n_ev++] = (EVENT_CRYSTAL_STABILITY, self.stability_ema.value);
if coordination > 0 {
    EVENTS[n_ev++] = (EVENT_COORDINATION_INDEX, coordination as f32);
}
```

### 3.4 计算复杂度分析

| 步骤 | 复杂度 | 操作数 (满缓冲) |
|------|--------|-----------------|
| compute_stats | O(BUF_LEN) | 256 |
| compute_autocorr | O(BUF_LEN × max_lag) | 256 × 128 = 32,768 |
| 峰值检测 | O(MAX_LAG) | 128 |
| 倍增检测 | O(MAX_PEAKS²) | 64 |
| **总计** | **O(32K)** | **~33K 操作/帧** |

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| CircularBuffer | `vendor_common.rs` | 运动能量历史存储 |
| Ema | `vendor_common.rs` | 稳定性平滑 |
| libm::fabsf | 外部 crate | 浮点绝对值 |

### 4.2 代码调用图
```
process_frame(motion_energy)
├── 数据缓冲 (motion_buf.push)
├── 数据充足性检查 (fill >= 64)
├── 缓冲区统计 (compute_stats)
├── 信号变化检查 (var > 1e-8)
├── 自相关计算 (compute_autocorrelation) [核心]
├── 峰值检测 (局部最大值)
├── 周期倍增检测 (L 和 2L 峰值)
├── 协调指数计算 (非谐波计数)
├── 稳定性更新 (200帧窗口)
└── 事件发射 (1-3 个事件)
```

### 4.3 关键函数清单

| 函数 | 行号 | 复杂度 | 说明 |
|------|------|--------|------|
| `new()` | 102 | O(1) | const 构造函数 |
| `process_frame()` | 121 | O(32K) | 主处理流程 |
| `compute_stats()` | 245 | O(BUF_LEN) | 单遍统计 |
| `compute_autocorrelation()` | 267 | O(BUF_LEN × max_lag) | 核心算法 |
| `count_non_harmonic_peaks()` | 300 | O(MAX_PEAKS²) | 协调指数 |
| `reset()` | 360 | O(1) | 状态重置 |

---

## 五、依赖与外部交互

### 5.1 外部依赖
```toml
[dependencies]
libm = "0.2"  # fabsf 函数
```

### 5.2 与 vendor_common 的交互
- **CircularBuffer<256>**: 存储 12.8 秒运动能量历史
- **Ema**: 稳定性评分平滑 (α=0.05)

### 5.3 宿主环境交互
输入：
- `motion_energy`: Tier 2 DSP 提供的运动能量值

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 风险 1: 高计算复杂度
```rust
// 32,768 次乘加/帧 @ 20Hz = 655K 操作/秒
for k in 0..max_lag {      // 128
    for t in 0..pairs {    // ~256
        sum += linear[t] * linear[t + lag];
    }
}
```
- **问题**: 在 ESP32-S3 WASM3 上可能超过 10ms 预算
- **影响**: 帧率下降或系统不稳定
- **缓解**: 
  - 降采样至 128 点缓冲区
  - 使用 FFT 加速自相关
  - 隔帧计算

#### 风险 2: 预线性化栈分配
```rust
let mut linear = [0.0f32; BUF_LEN];  // 256 × 4 = 1KB 栈空间
```
- **问题**: 大数组栈分配可能导致栈溢出
- **影响**: 未定义行为
- **缓解**: WASM 线性内存较大，当前可接受

#### 风险 3: 峰值阈值固定
```rust
const PEAK_THRESHOLD: f32 = 0.5;
```
- **问题**: 不同环境最优阈值可能不同
- **影响**: 噪声环境可能漏检，安静环境可能误检
- **缓解**: 自适应阈值或置信度输出

#### 风险 4: 仅检测 2× 倍增
```rust
detected_multiplier = 2;  // 硬编码
```
- **问题**: 无法检测更高阶倍增 (4×, 8×)
- **影响**: 限制应用范围
- **缓解**: 递归检查 4L, 8L 等

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| fill < 64 | 返回空事件 |
| buf_var < 1e-8 | 返回空事件 (无运动) |
| 无峰值 > 0.5 | 不发射 CRYSTAL_DETECTED |
| 无谐波关系 | coordination = n_peaks |

### 6.3 性能特征
- **时间复杂度**: O(BUF_LEN × MAX_LAG) = 32,768 操作/帧
- **空间复杂度**: 
  - CircularBuffer: 256 × 4 = 1KB
  - linear buffer: 256 × 4 = 1KB
  - autocorr: 128 × 4 = 512 bytes
  - 总计: ~2.5KB 栈空间
- **预算等级**: H (heavy, < 10ms)
- **实际估算**: ESP32-S3 @ 240MHz，WASM3 解释执行约 5-8ms

### 6.4 改进建议

#### 建议 1: FFT 加速自相关
```rust
// 使用 FFT 将 O(n²) 降至 O(n log n)
pub fn compute_autocorr_fft(&mut self) {
    // FFT(linear) → 点乘 → IFFT
    // 大幅降低计算量
}
```

#### 建议 2: 降采样模式
```rust
pub enum Resolution {
    High,    // 256 点
    Medium,  // 128 点 (4× 加速)
    Low,     // 64 点 (16× 加速)
}
```

#### 建议 3: 隔帧计算
```rust
// 每 2 帧计算一次，稳定性窗口相应调整
if self.frame_count % 2 == 0 {
    self.compute_autocorrelation(fill);
}
```

#### 建议 4: 自适应阈值
```rust
pub fn adapt_threshold(&mut self) {
    // 基于噪声 floor 自适应调整
    let noise_level = self.autocorr.iter().filter(|&&x| x < 0.3).mean();
    self.peak_threshold = noise_level + 0.3;
}
```

#### 建议 5: 高阶倍增检测
```rust
// 检测 2×, 4×, 8× 倍增
pub fn detect_higher_order_multipliers(&self, peaks: &[u16]) -> u8 {
    for order in [2, 4, 8] {
        if self.has_peak_at_multiple(peaks, order) {
            return order;
        }
    }
    0
}
```

#### 建议 6: 频域协调分析
```rust
// 使用 FFT 峰值而非自相关峰值
pub fn coordination_from_spectrum(&self, spectrum: &[f32]) -> u8 {
    // 更准确的频率分离检测
}
```

### 6.5 测试覆盖分析

现有测试覆盖：
- ✅ const 构造函数
- ✅ 数据不足时不发射事件
- ✅ 恒定信号无晶体
- ✅ 周期性信号产生自相关峰值
- ✅ 协调指数 (单峰值)
- ✅ 协调指数 (谐波峰值)
- ✅ 协调指数 (非谐波峰值)
- ✅ reset 功能

缺失测试：
- ❌ 周期倍增检测 (2L 峰值)
- ❌ 稳定性评分计算
- ❌ 长时间稳定性跟踪
- ❌ 多峰值场景
- ❌ 性能基准测试

---

## 七、总结

`exo_time_crystal` 是 WiFi 感知领域最具理论深度的模块之一，将量子物理概念引入经典信号处理。其核心创新：

1. **理论前沿**: 基于 Floquet 时间晶体和离散对称性破缺
2. **群体感知**: 能够检测多人协调程度
3. **稳定性量化**: 提供模式持续性的数值度量
4. **计算密集**: 32K 操作/帧是模块中最高的之一

主要限制在于计算复杂度较高，在资源受限设备上可能需要优化。FFT 加速或降采样是实用的改进方向。
