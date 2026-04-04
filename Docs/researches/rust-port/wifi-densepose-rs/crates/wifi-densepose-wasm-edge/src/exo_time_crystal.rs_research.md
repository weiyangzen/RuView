# exo_time_crystal.rs 研究文档

## 场景与职责

本模块实现**时间晶体检测器（Temporal Symmetry Breaking Detector）**，检测运动能量中的时间平移对称性破缺模式。作为 ADR-041 规范下的"异域/研究"类别模块（事件 ID 680-682），它基于Floquet时间晶体理论，检测周期加倍现象（period doubling）和多人时间协调模式，用于分析复杂人体运动的时序结构。

### 核心应用场景
- **群体行为分析**：检测多人运动的协调性和独立性
- **异常行为检测**：识别不符合正常周期模式的运动
- **智能监控**：检测潜在的协同行为或冲突模式
- **人机交互**：分析用户与设备的交互节奏

---

## 功能点目的

### 1. 周期加倍检测（Period Doubling）
- **目的**：检测离散时间平移对称性破缺 signatures
- **理论背景**：Floquet时间晶体在驱动频率的亚谐波处振荡
- **检测方法**：
  - 计算运动能量的自相关函数
  - 寻找滞后L处的强峰值（>0.5）
  - 验证滞后2L处也存在强峰值
  - 满足条件则报告周期加倍（multiplier=2）

### 2. 多人时间协调检测（Multi-Person Coordination）
- **目的**：检测多个独立周期性运动的共存
- **方法**：
  - 找到自相关中的所有局部峰值
  - 计算非谐波峰值数量（排除整数倍关系的峰值）
  - 输出协调指数（独立周期成分数量）
- **意义**：
  - 协调指数=1：单人周期性运动
  - 协调指数≥2：多人以不同节奏运动

### 3. 稳定性跟踪（Stability Tracking）
- **目的**：确保检测到的模式持续存在
- **方法**：
  - 10秒窗口（200帧@20Hz）跟踪
  - 计算窗口内检测到相同周期乘数的帧比例
  - EMA平滑稳定性分数
- **输出**：[0, 1]范围的稳定性分数

---

## 具体技术实现

### 关键数据结构

```rust
pub struct TimeCrystalDetector {
    motion_buf: CircularBuffer<BUF_LEN>,    // 256点运动能量缓冲区
    autocorr: [f32; MAX_LAG],               // 128点自相关值
    last_multiplier: u8,                    // 上次检测的周期乘数
    stability_counter: u32,                 // 稳定性窗口计数器
    stability_persist: u32,                 // 持续检测计数
    stability_ema: Ema,                     // 稳定性EMA平滑
    coordination: u8,                       // 协调指数
    frame_count: u32,                       // 总帧计数
    detected: bool,                         // 当前检测状态
    buf_mean: f32,                          // 缓冲区均值
    buf_var: f32,                           // 缓冲区方差
}
```

### 核心算法流程

#### 1. 数据入队与填充检查 [line 121-134]
```rust
self.motion_buf.push(motion_energy);
self.frame_count += 1;

let fill = self.motion_buf.len();
if fill < MIN_FILL {  // MIN_FILL = 64
    return &[];
}
```

#### 2. 缓冲区统计计算 [line 245-258]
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
    self.buf_var = if var > 0.0 { var } else { 0.0 };
}
```

#### 3. 归一化自相关计算 [line 267-296]
```rust
fn compute_autocorrelation(&mut self, fill: usize) {
    let max_lag = min(fill / 2, MAX_LAG);  // MAX_LAG = 128
    let inv_var = 1.0 / self.buf_var;
    
    // 预线性化：去均值并复制到连续数组
    let mut linear = [0.0f32; BUF_LEN];
    for t in 0..fill {
        linear[t] = self.motion_buf.get(t) - self.buf_mean;
    }
    
    // 计算自相关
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
    
    // 清零未使用的滞后
    for k in max_lag..MAX_LAG {
        self.autocorr[k] = 0.0;
    }
}
```

#### 4. 峰值检测 [line 147-168]
```rust
let max_lag = min(fill / 2, MAX_LAG);
let mut peak_lags = [0u16; MAX_PEAKS];   // MAX_PEAKS = 8
let mut peak_vals = [0.0f32; MAX_PEAKS];
let mut n_peaks = 0usize;

// 从滞后4开始（跳过近零滞后）
let mut i = 4;
while i < max_lag.saturating_sub(1) {
    let prev = self.autocorr[i - 1];
    let curr = self.autocorr[i];
    let next = self.autocorr[i + 1];
    if curr > prev && curr > next && curr > PEAK_THRESHOLD {  // PEAK_THRESHOLD = 0.5
        if n_peaks < MAX_PEAKS {
            peak_lags[n_peaks] = (i + 1) as u16;
            peak_vals[n_peaks] = curr;
            n_peaks += 1;
        }
    }
    i += 1;
}
```

#### 5. 周期加倍检测 [line 170-191]
```rust
let mut detected_multiplier: u8 = 0;
'outer: for p in 0..n_peaks {
    let lag_l = peak_lags[p] as usize;
    let lag_2l = lag_l * 2;
    if lag_2l > max_lag {
        continue;
    }
    // 检查滞后2L附近是否有峰值（±2容差）
    for q in 0..n_peaks {
        let lag_q = peak_lags[q] as usize;
        let diff = abs_diff(lag_q, lag_2l);
        if diff <= 2 && peak_vals[q] > PEAK_THRESHOLD {
            detected_multiplier = 2;
            break 'outer;
        }
    }
}
```

#### 6. 非谐波峰值计数 [line 298-327]
```rust
fn count_non_harmonic_peaks(&self, lags: &[u16]) -> u8 {
    if lags.is_empty() { return 0; }
    if lags.len() == 1 { return 1; }
    
    let fundamental = lags[0] as f32;
    if fundamental < 1.0 {
        return lags.len() as u8;
    }
    let mut independent = 1u8;  // 基频本身算一个
    
    for i in 1..lags.len() {
        let ratio = lags[i] as f32 / fundamental;
        let nearest_int = (ratio + 0.5) as u32;
        if nearest_int == 0 {
            independent += 1;
            continue;
        }
        let deviation = fabsf(ratio - nearest_int as f32) / nearest_int as f32;
        if deviation > HARMONIC_TOLERANCE {  // HARMONIC_TOLERANCE = 0.05
            independent += 1;
        }
    }
    independent
}
```

#### 7. 稳定性更新 [line 200-215]
```rust
self.stability_counter += 1;
if detected_multiplier > 0 && detected_multiplier == self.last_multiplier {
    self.stability_persist += 1;
} else if detected_multiplier > 0 {
    self.stability_persist = 1;
}

if self.stability_counter >= STABILITY_WINDOW {  // STABILITY_WINDOW = 200
    let raw = self.stability_persist as f32 / STABILITY_WINDOW as f32;
    self.stability_ema.update(raw);
    self.stability_counter = 0;
    self.stability_persist = 0;
}
```

### 事件输出

| 事件ID | 名称 | 值范围 | 说明 |
|--------|------|--------|------|
| 680 | CRYSTAL_DETECTED | 0或2 | 周期加倍检测（2=检测到） |
| 681 | CRYSTAL_STABILITY | [0, 1] | 稳定性分数 |
| 682 | COORDINATION_INDEX | 0-8 | 独立周期成分数量 |

---

## 关键代码路径与文件引用

### 文件内关键路径

```
process_frame() [line 121]
├── 数据入队 [line 126]
├── 填充检查 [line 129-134]
├── 统计计算 [line 137] → compute_stats() [line 245]
├── 方差检查 [line 140-142]
├── 自相关计算 [line 145] → compute_autocorrelation() [line 267]
├── 峰值检测 [line 147-168]
├── 周期加倍检测 [line 170-191]
├── 协调指数计算 [line 194-197] → count_non_harmonic_peaks() [line 300]
├── 稳定性更新 [line 200-215]
└── 事件发射 [line 217-237]

autocorrelation() [line 330]       // 自相关值查询
stability() [line 335]             // 稳定性查询
multiplier() [line 340]            // 周期乘数查询
is_detected() [line 345]           // 检测状态查询
coordination_index() [line 350]    // 协调指数查询
reset() [line 360]                 // 状态重置
```

### 关键常量定义 [line 37-63]

```rust
const BUF_LEN: usize = 256;           // 12.8秒缓冲区@20Hz
const MAX_LAG: usize = 128;           // 最大自相关滞后
const PEAK_THRESHOLD: f32 = 0.5;      // 峰值检测阈值
const MIN_FILL: usize = 64;           // 最小填充量（3.2秒）
const HARMONIC_TOLERANCE: f32 = 0.05; // 谐波判定容差（5%）
const MAX_PEAKS: usize = 8;           // 最大跟踪峰值数
const STABILITY_WINDOW: u32 = 200;    // 稳定性窗口（10秒）
const STABILITY_ALPHA: f32 = 0.05;    // 稳定性EMA因子
```

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `CircularBuffer` | `crate::vendor_common::CircularBuffer` | 256点运动能量环形缓冲区 |
| `Ema` | `crate::vendor_common::Ema` | 稳定性分数EMA平滑 |
| `fabsf` | `libm` | 浮点绝对值计算 |

### 外部输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `motion_energy` | `f32` | Tier 2 DSP | 运动能量值（核心输入） |

### 外部输出

通过返回值 `&[(i32, f32)]` 返回事件元组数组。

---

## 风险、边界与改进建议

### 已知风险

1. **静态缓冲区不安全使用** [line 122]
   - 使用 `static mut EVENTS` 存储事件结果
   - **建议**：使用线程局部存储或调用方提供缓冲区

2. **高计算复杂度** [line 267-296]
   - 自相关计算为O(n²)，256×128=32K次乘加
   - 虽然文档声称ESP32-S3可处理，但接近性能边界
   - **建议**：
     - 使用FFT加速自相关计算（O(n log n)）
     - 或降低缓冲区大小/滞后范围

3. **峰值检测窗口限制** [line 155]
   - 从滞后4开始，可能错过某些快速周期
   - **建议**：根据应用场景调整起始滞后

4. **谐波判定容差固定** [line 53]
   - `HARMONIC_TOLERANCE = 0.05` 为固定值
   - 对于非整数周期比可能误判
   - **建议**：自适应容差或配置接口

### 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 缓冲区填充不足 | 返回空数组 | line 132-134 |
| 信号无变化（方差<1e-8） | 返回空数组 | line 140-142 |
| 无显著峰值 | 不发射CRYSTAL_DETECTED | line 218-223 |
| 协调指数为0 | 不发射COORDINATION_INDEX | line 230-235 |

### 性能特征

- **时间复杂度**：O(BUF_LEN × MAX_LAG) ≈ O(32K) 每帧
- **空间复杂度**：O(BUF_LEN + MAX_LAG) ≈ 384 floats
- **预算等级**：H（重负载，< 10ms）
- **实际性能**：256×128 = 32,768次乘加运算

### 改进建议

1. **FFT加速**
   - 使用FFT将自相关从O(n²)降到O(n log n)
   - 对于256点缓冲区，FFT方法约快3-4倍

2. **多尺度分析**
   - 当前仅检测周期加倍（×2）
   - 可扩展检测其他周期乘数（×3, ×4等）

3. **自适应阈值**
   - `PEAK_THRESHOLD = 0.5` 为固定值
   - 可根据信号噪声比自适应调整

4. **相位信息利用**
   - 当前仅使用运动能量幅值
   - 结合相位信息可提高检测精度

5. **历史模式存储**
   - 存储检测到的周期模式历史
   - 支持长期行为分析和异常检测

6. **实时可视化**
   - 输出自相关函数供外部可视化
   - 帮助调试和理解检测结果

### 测试覆盖

模块包含10个单元测试，覆盖：
- 构造函数和初始状态
- 数据不足时的行为
- 恒定信号不产生误报
- 周期性信号产生自相关峰值
- 协调指数计算（单峰值、谐波峰值、非谐波峰值）
- 重置功能

测试文件位置：内联测试模块 `[line 367-451]`
