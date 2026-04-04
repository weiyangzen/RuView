# utils.rs 深度研究报告

## 1. 场景与职责

`utils.rs` 是 WiFi-DensePose 核心系统的工具函数模块，提供信号处理、数值计算和几何运算的基础功能。作为系统的"工具箱"，它封装了 CSI 数据预处理和通用数学运算的常用算法。

**核心职责：**
- 复数信号处理：幅度/相位计算、相位解包裹
- 数值归一化：Min-Max、Z-Score 标准化
- 信号质量评估：SNR 计算
- 信号滤波：移动平均滤波
- 通用数学：插值、距离计算、角度转换

**架构定位：**
该模块位于架构的工具层，被信号处理实现（`wifi-densepose-processor` crate）和潜在的其他业务模块依赖。它提供纯函数（无副作用），便于测试和复用。

---

## 2. 功能点目的

### 2.1 复数信号处理

**complex_magnitude：**
```rust
pub fn complex_magnitude(data: &Array2<Complex64>) -> Array2<f64>
```
**目的：** 计算复数数组的幅值（模）。

**数学定义：** `|z| = sqrt(re² + im²)`

**使用场景：** 从 CSI 复数数据提取信号强度。

**complex_phase：**
```rust
pub fn complex_phase(data: &Array2<Complex64>) -> Array2<f64>
```
**目的：** 计算复数数组的相位角（弧度）。

**数学定义：** `arg(z) = atan2(im, re)`

**使用场景：** 提取信号相位用于角度估计和运动检测。

### 2.2 相位解包裹

**unwrap_phase：**
```rust
pub fn unwrap_phase(phase: &Array1<f64>) -> Array1<f64>
```
**目的：** 消除相位跳变（2π 跳变），恢复连续相位。

**算法原理：**
1. 遍历相位序列
2. 检测相邻点的差值是否超过 π
3. 如差值 > π，后续所有点减 2π
4. 如差值 < -π，后续所有点加 2π

**使用场景：** CSI 相位数据通常被限制在 [-π, π]，解包裹后可进行差分和趋势分析。

### 2.3 数值归一化

**normalize_min_max：**
```rust
pub fn normalize_min_max(data: &Array1<f64>) -> Array1<f64>
```
**目的：** 将数据线性映射到 [0, 1] 范围。

**数学公式：** `x_norm = (x - min) / (max - min)`

**边界处理：** 当 max ≈ min 时返回零数组，避免除零错误。

**使用场景：** 神经网络输入预处理、特征缩放。

**normalize_zscore：**
```rust
pub fn normalize_zscore(data: &Array1<f64>) -> Array1<f64>
```
**目的：** Z-Score 标准化，均值为 0，标准差为 1。

**数学公式：** `z = (x - μ) / σ`

**边界处理：** 当 σ ≈ 0 时返回零数组。

**使用场景：** 去除信号直流分量、异常值检测。

### 2.4 信号质量评估

**calculate_snr_db：**
```rust
pub fn calculate_snr_db(signal: &Array1<f64>, noise: &Array1<f64>) -> f64
```
**目的：** 计算信噪比（dB）。

**数学公式：** `SNR_dB = 10 * log10(P_signal / P_noise)`

**边界处理：** 当噪声功率 ≈ 0 时返回 `f64::INFINITY`。

**使用场景：** 评估 CSI 数据质量，决定是否进行姿态估计。

### 2.5 信号滤波

**moving_average：**
```rust
pub fn moving_average(data: &Array1<f64>, window_size: usize) -> Array1<f64>
```
**目的：** 应用移动平均滤波平滑信号。

**算法特点：**
- 中心对称窗口
- 边界使用饱和处理（saturating_sub）
- 非连续数组时返回克隆

**复杂度：** O(n × w)，其中 n 为数据长度，w 为窗口大小。

**使用场景：** 去除高频噪声、平滑 CSI 幅度/相位序列。

### 2.6 通用数学工具

**clamp：**
```rust
pub fn clamp<T: PartialOrd>(value: T, min: T, max: T) -> T
```
**目的：** 将值限制在 [min, max] 范围内。

**使用场景：** 限制坐标范围、防止数值溢出。

**lerp：**
```rust
pub fn lerp(a: f64, b: f64, t: f64) -> f64
```
**目的：** 线性插值。

**数学公式：** `result = a + t * (b - a)`（使用 FMA 优化）

**使用场景：** 关键点插值、动画过渡。

**deg_to_rad / rad_to_deg：**
```rust
pub fn deg_to_rad(degrees: f64) -> f64
pub fn rad_to_deg(radians: f64) -> f64
```
**目的：** 角度与弧度互转。

**使用场景：** 天线角度计算、坐标系转换。

**euclidean_distance / euclidean_distance_3d：**
```rust
pub fn euclidean_distance(p1: (f64, f64), p2: (f64, f64)) -> f64
pub fn euclidean_distance_3d(p1: (f64, f64, f64), p2: (f64, f64, f64)) -> f64
```
**目的：** 计算欧氏距离。

**优化：** 2D 版本使用 `hypot`（防溢出），3D 版本使用 FMA。

**使用场景：** 关键点距离计算、运动幅度估计。

---

## 3. 具体技术实现

### 3.1 ndarray 集成

所有信号处理函数基于 `ndarray` crate：

```rust
use ndarray::{Array1, Array2};
use num_complex::Complex64;
```

**设计决策：**
- 使用 `Array1`/`Array2` 提供多维数组支持
- 利用 `mapv` 进行向量化运算
- 复数类型使用 `num_complex::Complex64`

### 3.2 数值稳定性

**除零保护：**
```rust
if (max - min).abs() < f64::EPSILON {
    return Array1::zeros(data.len());
}
```

**无穷大处理：**
```rust
if noise_power.abs() < f64::EPSILON {
    return f64::INFINITY;
}
```

### 3.3 FMA 优化

多处使用 `mul_add` 进行乘加融合运算：

```rust
// lerp 函数
(b - a).mul_add(t, a)  // 等价于 a + t * (b - a)，但更快更精确

// 3D 距离
dx.mul_add(dx, dy.mul_add(dy, dz * dz)).sqrt()
```

**性能收益：** 现代 CPU 上 FMA 为单指令，减少舍入误差。

### 3.4 内存安全

**数组连续性检查：**
```rust
let slice = match data.as_slice() {
    Some(s) => s,
    None => return data.clone(),  // 非连续时安全回退
};
```

**窗口边界处理：**
```rust
let start = i.saturating_sub(half_window);
let end = (i + half_window + 1).min(data.len());
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖

```
utils.rs
├── 依赖 ndarray: Array1, Array2
├── 依赖 num_complex: Complex64
└── 被依赖:
    ├── traits.rs (SignalProcessor 实现可能使用)
    └── wifi-densepose-processor crate (主要使用者)
```

### 4.2 典型使用路径

**路径 1：CSI 帧预处理**
```
CsiFrame.data (Array2<Complex64>)
    ↓ complex_magnitude()
幅度数组 (Array2<f64>)
    ↓ normalize_min_max() 或 normalize_zscore()
归一化幅度
    ↓ 构造 ProcessedSignal
```

**路径 2：相位处理**
```
CsiFrame.data
    ↓ complex_phase()
相位数组 (Array2<f64>)
    ↓ 按行 unwrap_phase()
解包裹相位
    ↓ 用于角度估计或运动检测
```

**路径 3：信号质量评估**
```
信号样本
    ↓ calculate_snr_db(signal, noise)
SNR (dB)
    ↓ 与阈值比较
决定是否丢弃低质量帧
```

**路径 4：滤波处理**
```
原始 CSI 序列
    ↓ moving_average(window_size=5)
平滑序列
    ↓ 用于趋势分析
```

### 4.3 测试覆盖

**测试函数清单：**

| 测试函数 | 测试内容 | 关键断言 |
|----------|----------|----------|
| `test_normalize_min_max` | Min-Max 归一化 | [0, 5, 10] → [0, 0.5, 1] |
| `test_normalize_zscore` | Z-Score 归一化 | 均值 ≈ 0 |
| `test_moving_average` | 移动平均 | 中间值 = 3.0 |
| `test_clamp` | 数值钳制 | 边界值正确 |
| `test_lerp` | 线性插值 | t=0.5 时结果为中间值 |
| `test_deg_rad_conversion` | 角度转换 | 180° = π rad |
| `test_euclidean_distance` | 2D 距离 | (0,0)-(3,4) = 5 |
| `test_unwrap_phase` | 相位解包裹 | 单调递增 |
| `test_snr_calculation` | SNR 计算 | 理论值 20 dB |

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| crate | 用途 | 版本约束 |
|-------|------|----------|
| `ndarray` | N 维数组 | ^0.15 |
| `num-complex` | 复数运算 | ^0.4 |

### 5.2 内部模块依赖

该模块无内部模块依赖，为纯工具模块。

### 5.3 下游使用者

| 使用者 | 使用方式 |
|--------|----------|
| `wifi-densepose-processor` | 实现 `SignalProcessor` trait 时调用 |
| `types.rs` | `CsiFrame::new()` 中计算 amplitude/phase |
| 测试代码 | 验证信号处理算法 |

### 5.4 与 types.rs 的关系

```rust
// types.rs 中的 CsiFrame::new()
pub fn new(metadata: CsiMetadata, data: Array2<Complex64>) -> Self {
    let amplitude = data.mapv(num_complex::Complex::norm);  // 同 utils::complex_magnitude
    let phase = data.mapv(num_complex::Complex::arg);       // 同 utils::complex_phase
    // ...
}
```

**注意：** `types.rs` 中内联实现了幅度/相位计算，而非调用 `utils.rs` 的函数。这是为了：
- 避免循环依赖（`utils.rs` 可能依赖 `types.rs`）
- 减少函数调用开销

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| 算法效率 | 中 | `unwrap_phase` 使用 O(n²) 算法，大数据集慢 |
| 缺乏频域滤波 | 中 | 仅有时域移动平均，无 FFT 滤波 |
| 无 SIMD 优化 | 低 | 未使用 `ndarray` 的 SIMD 特性 |
| 浮点精度 | 低 | 大量运算可能累积舍入误差 |

### 6.2 边界条件

**已处理的边界：**
- 归一化时的除零保护
- SNR 计算的除零保护
- 移动平均的窗口边界处理
- 非连续数组的安全回退

**未处理的边界：**
- `unwrap_phase` 在极端噪声下可能失效
- `moving_average` 窗口大小为 0 时返回原数组（可能非预期）
- 未处理 NaN/Inf 输入

### 6.3 改进建议

#### 建议 1：优化相位解包裹算法（优先级：高）
```rust
pub fn unwrap_phase_fast(phase: &Array1<f64>) -> Array1<f64> {
    // 使用累积和替代嵌套循环
    let diffs = phase.windows(2)
        .map(|w| {
            let diff = w[1] - w[0];
            if diff > PI { diff - 2.0 * PI }
            else if diff < -PI { diff + 2.0 * PI }
            else { diff }
        })
        .collect::<Array1<_>>();
    
    let mut unwrapped = Array1::zeros(phase.len());
    unwrapped[0] = phase[0];
    for i in 1..phase.len() {
        unwrapped[i] = unwrapped[i-1] + diffs[i-1];
    }
    unwrapped
}
```
**收益：** 时间复杂度从 O(n²) 降至 O(n)。

#### 建议 2：添加频域滤波（优先级：高）
```rust
pub fn butterworth_filter(
    data: &Array1<f64>,
    cutoff_hz: f64,
    sample_rate_hz: f64,
    order: usize
) -> Array1<f64> {
    // 实现 Butterworth 低通滤波器
}

pub fn notch_filter(
    data: &Array1<f64>,
    notch_freq_hz: f64,
    bandwidth_hz: f64,
    sample_rate_hz: f64
) -> Array1<f64> {
    // 实现陷波滤波器（去除特定频率干扰）
}
```
**收益：** 更好的噪声抑制能力。

#### 建议 3：添加异常值处理（优先级：中）
```rust
pub fn remove_outliers_iqr(data: &Array1<f64>, factor: f64) -> Array1<f64> {
    // 使用 IQR 方法检测和移除异常值
}

pub fn median_filter(data: &Array1<f64>, window_size: usize) -> Array1<f64> {
    // 中值滤波（对脉冲噪声更鲁棒）
}
```
**收益：** 提高信号质量，减少异常值影响。

#### 建议 4：添加协方差/相关计算（优先级：中）
```rust
pub fn covariance(a: &Array1<f64>, b: &Array1<f64>) -> f64 {
    // 计算协方差
}

pub fn cross_correlation(a: &Array1<f64>, b: &Array1<f64>) -> Array1<f64> {
    // 计算互相关（用于时延估计）
}
```
**收益：** 支持更高级的信号处理算法。

#### 建议 5：SIMD 优化（优先级：低）
```rust
#[cfg(target_arch = "x86_64")]
pub fn complex_magnitude_simd(data: &Array2<Complex64>) -> Array2<f64> {
    // 使用 AVX2/FMA 加速
}
```
**收益：** 2-4x 性能提升（大数据集）。

#### 建议 6：添加数值稳定性检查（优先级：低）
```rust
pub fn validate_finite(data: &Array1<f64>) -> Result<(), CoreError> {
    if data.iter().any(|&x| x.is_nan() || x.is_infinite()) {
        return Err(CoreError::validation("Data contains NaN or Inf"));
    }
    Ok(())
}
```
**收益：** 尽早捕获数值异常。

### 6.4 与 Python 实现的对比

原 Python 实现可能使用 NumPy/SciPy 的函数：

| Python | Rust (当前) | 建议 |
|--------|-------------|------|
| `np.abs(csi)` | `complex_magnitude` | 已对齐 |
| `np.angle(csi)` | `complex_phase` | 已对齐 |
| `np.unwrap(phase)` | `unwrap_phase` | 需优化算法 |
| `scipy.signal.savgol_filter` | `moving_average` | 添加 Savitzky-Golay |
| `scipy.signal.butter` | 无 | 添加 Butterworth |

---

## 附录：函数快速参考

### 复数处理

| 函数 | 输入 | 输出 | 复杂度 |
|------|------|------|--------|
| `complex_magnitude` | `Array2<Complex64>` | `Array2<f64>` | O(n) |
| `complex_phase` | `Array2<Complex64>` | `Array2<f64>` | O(n) |

### 相位处理

| 函数 | 输入 | 输出 | 复杂度 |
|------|------|------|--------|
| `unwrap_phase` | `Array1<f64>` | `Array1<f64>` | O(n²) |

### 归一化

| 函数 | 输入 | 输出 | 特点 |
|------|------|------|------|
| `normalize_min_max` | `Array1<f64>` | `Array1<f64>` | 映射到 [0,1] |
| `normalize_zscore` | `Array1<f64>` | `Array1<f64>` | 均值为 0，方差为 1 |

### 滤波

| 函数 | 输入 | 输出 | 特点 |
|------|------|------|------|
| `moving_average` | `Array1<f64>`, window | `Array1<f64>` | 简单平滑 |

### 质量评估

| 函数 | 输入 | 输出 | 单位 |
|------|------|------|------|
| `calculate_snr_db` | signal, noise | `f64` | dB |

### 通用数学

| 函数 | 输入 | 输出 | 说明 |
|------|------|------|------|
| `clamp` | value, min, max | T | 限幅 |
| `lerp` | a, b, t | `f64` | 线性插值 |
| `deg_to_rad` | degrees | `f64` | 角度转弧度 |
| `rad_to_deg` | radians | `f64` | 弧度转角度 |
| `euclidean_distance` | (x1,y1), (x2,y2) | `f64` | 2D 距离 |
| `euclidean_distance_3d` | (x1,y1,z1), (x2,y2,z2) | `f64` | 3D 距离 |
