# spectral.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/spectral.rs`
- **大小**: 8,896 bytes
- **所属 crate**: `ruv-neural-signal`
- **模块角色**: 神经时间序列频谱分析

---

## 1. 场景与职责

### 1.1 核心职责
`spectral.rs` 实现神经信号的频谱分析功能，包括：
- **功率谱密度 (PSD)**: Welch 方法估计
- **短时傅里叶变换 (STFT)**: 时频表示
- **频带功率**: 特定频段功率提取
- **谱熵**: 信号复杂度度量
- **峰值频率**: 主导频率检测

### 1.2 应用场景
- **神经振荡分析**: Delta, Theta, Alpha, Beta, Gamma 频段功率
- **时频分析**: 非平稳信号的时间演化
- **信号质量评估**: 谱熵用于噪声/信号区分
- **特征提取**: 用于机器学习分类器

### 1.3 在系统架构中的位置
```
预处理信号 → [spectral.rs] → 频谱特征 → 认知状态解码 / 可视化
                ↑
    被 benchmarks.rs 调用
```

---

## 2. 功能点目的

### 2.1 Welch 功率谱密度 (`compute_psd`)
**目的**: 估计信号的功率谱密度

**方法**: Welch 方法
1. 信号分重叠段（50% 重叠）
2. 每段加 Hann 窗
3. 计算每段周期图
4. 跨段平均

**输出**: (频率向量, PSD 向量)，单位 signal_units²/Hz

### 2.2 短时傅里叶变换 (`compute_stft`)
**目的**: 获取时频表示（频谱图）

**参数**:
- `window_size`: FFT 窗口长度
- `hop_size`: 帧移（决定时间分辨率）

**输出**: `TimeFrequencyMap` 结构

### 2.3 频带功率 (`band_power`)
**目的**: 提取特定频段的积分功率

**实现**: 梯形法数值积分
```rust
psd.iter()
    .zip(freqs.iter())
    .filter(|(_, f)| **f >= low && **f <= high)
    .map(|(p, _)| p * df)
    .sum()
```

### 2.4 谱熵 (`spectral_entropy`)
**目的**: 度量频谱的均匀程度

**数学定义**:
```
H = -sum(p_i * log2(p_i))
```
其中 p_i 是归一化 PSD

**解释**:
- 高熵 = 频谱均匀（噪声样）
- 低熵 = 频谱集中（音调样）

### 2.5 峰值频率 (`peak_frequency`)
**目的**: 检测 PSD 中的主导频率

**实现**: 简单最大值搜索

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// FFT 规划器线程本地缓存
thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}

/// Hann 窗生成
fn hann_window(length: usize) -> Vec<f64> {
    (0..length)
        .map(|i| 0.5 * (1.0 - (2.0 * PI * i as f64 / (length - 1).max(1) as f64).cos()))
        .collect()
}
```

### 3.2 Welch PSD 实现

```rust
pub fn compute_psd(
    signal: &[f64], 
    sample_rate: f64, 
    window_size: usize
) -> (Vec<f64>, Vec<f64>) {
    let n = signal.len();
    if n == 0 || window_size == 0 {
        return (Vec::new(), Vec::new());
    }
    
    let win_size = window_size.min(n);
    let overlap = win_size / 2;  // 50% 重叠
    let hop = win_size - overlap;
    let window = hann_window(win_size);
    let window_power: f64 = window.iter().map(|w| w * w).sum();
    
    let fft = FFT_PLANNER.with(|p| p.borrow_mut().plan_fft_forward(win_size));
    let num_freqs = win_size / 2 + 1;
    let mut psd_accum = vec![0.0; num_freqs];
    let mut num_segments = 0;
    
    let mut start = 0;
    while start + win_size <= n {
        // 加窗
        let mut windowed: Vec<Complex<f64>> = (0..win_size)
            .map(|i| Complex::new(signal[start + i] * window[i], 0.0))
            .collect();
        
        // FFT
        fft.process(&mut windowed);
        
        // 累积功率（单边谱）
        for k in 0..num_freqs {
            let power = windowed[k].norm_sqr();
            let scale = if k == 0 || k == win_size / 2 { 1.0 } else { 2.0 };
            psd_accum[k] += power * scale;
        }
        num_segments += 1;
        start += hop;
    }
    
    if num_segments == 0 {
        return (Vec::new(), Vec::new());
    }
    
    // 归一化
    let norm = num_segments as f64 * sample_rate * window_power;
    let psd: Vec<f64> = psd_accum.iter().map(|p| p / norm).collect();
    
    let freq_resolution = sample_rate / win_size as f64;
    let freqs: Vec<f64> = (0..num_freqs).map(|k| k as f64 * freq_resolution).collect();
    
    (freqs, psd)
}
```

### 3.3 STFT 实现

```rust
pub fn compute_stft(
    signal: &[f64],
    sample_rate: f64,
    window_size: usize,
    hop_size: usize,
) -> TimeFrequencyMap {
    let n = signal.len();
    if n == 0 || window_size == 0 || hop_size == 0 {
        return TimeFrequencyMap {
            data: Vec::new(),
            time_points: Vec::new(),
            frequency_bins: Vec::new(),
        };
    }
    
    let win_size = window_size.min(n);
    let window = hann_window(win_size);
    let fft = FFT_PLANNER.with(|p| p.borrow_mut().plan_fft_forward(win_size));
    
    let num_freqs = win_size / 2 + 1;
    let freq_resolution = sample_rate / win_size as f64;
    let frequency_bins: Vec<f64> = (0..num_freqs).map(|k| k as f64 * freq_resolution).collect();
    
    let mut data = Vec::new();
    let mut time_points = Vec::new();
    
    let mut start = 0;
    while start + win_size <= n {
        // 加窗
        let mut windowed: Vec<Complex<f64>> = (0..win_size)
            .map(|i| Complex::new(signal[start + i] * window[i], 0.0))
            .collect();
        
        // FFT
        fft.process(&mut windowed);
        
        // 幅度谱
        let magnitudes: Vec<f64> = windowed[..num_freqs]
            .iter()
            .map(|c| c.norm() / win_size as f64)
            .collect();
        
        data.push(magnitudes);
        // 窗口中心时间
        time_points.push((start as f64 + win_size as f64 / 2.0) / sample_rate);
        start += hop_size;
    }
    
    TimeFrequencyMap { data, time_points, frequency_bins }
}
```

### 3.4 谱熵计算

```rust
pub fn spectral_entropy(psd: &[f64]) -> f64 {
    let total: f64 = psd.iter().sum();
    if total <= 0.0 || psd.is_empty() {
        return 0.0;
    }
    
    let mut entropy = 0.0;
    for &p in psd {
        let prob = p / total;
        if prob > 1e-30 {
            entropy -= prob * prob.log2();
        }
    }
    
    entropy
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| 无 | - | 本模块无内部模块依赖 |

### 4.2 外部依赖
| 依赖项 | crate | 用途 |
|--------|-------|------|
| `FftPlanner` | `rustfft` | FFT 计算 |
| `Complex` | `num-complex` | 复数类型 |
| `FrequencyBand` | `ruv-neural-core` | 频带定义 |
| `TimeFrequencyMap` | `ruv-neural-core` | STFT 输出类型 |

### 4.3 调用方
| 调用方 | 路径 | 用途 |
|--------|------|------|
| `benchmarks.rs` | `benches/benchmarks.rs` | `compute_psd` 性能测试 |
| 潜在调用 | `connectivity.rs` | 可能用于频域分析 |

### 4.4 关键代码行

**单边谱缩放** (行 66-68):
```rust
let scale = if k == 0 || k == win_size / 2 { 1.0 } else { 2.0 };
psd_accum[k] += power * scale;
```

**PSD 归一化** (行 78-79):
```rust
let norm = num_segments as f64 * sample_rate * window_power;
let psd: Vec<f64> = psd_accum.iter().map(|p| p / norm).collect();
```

**STFT 时间中心** (行 138):
```rust
time_points.push((start as f64 + win_size as f64 / 2.0) / sample_rate);
```

---

## 5. 依赖与外部交互

### 5.1 公共 API
```rust
// 功率谱密度
pub fn compute_psd(signal: &[f64], sample_rate: f64, window_size: usize) -> (Vec<f64>, Vec<f64>);

// 短时傅里叶变换
pub fn compute_stft(
    signal: &[f64],
    sample_rate: f64,
    window_size: usize,
    hop_size: usize,
) -> TimeFrequencyMap;

// 频带功率
pub fn band_power(psd: &[f64], freqs: &[f64], band: FrequencyBand) -> f64;

// 谱熵
pub fn spectral_entropy(psd: &[f64]) -> f64;

// 峰值频率
pub fn peak_frequency(psd: &[f64], freqs: &[f64]) -> f64;
```

### 5.2 使用示例
```rust
use ruv_neural_signal::{compute_psd, compute_stft, band_power, spectral_entropy};
use ruv_neural_core::signal::FrequencyBand;

// PSD 计算
let (freqs, psd) = compute_psd(&signal, 1000.0, 256);

// 频带功率
let alpha_power = band_power(&psd, &freqs, FrequencyBand::Alpha);

// 谱熵
let entropy = spectral_entropy(&psd);

// STFT
let stft = compute_stft(&signal, 1000.0, 256, 128);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 影响 |
|------|------|------|
| FFT 规划器竞争 | `RefCell` 在并发访问时可能 panic | 多线程环境下崩溃 |
| 固定重叠比例 | Welch 方法固定 50% 重叠 | 无法调整方差-分辨率权衡 |
| 无窗函数选择 | 仅支持 Hann 窗 | 某些场景需要其他窗函数 |
| 峰值检测简单 | 仅取最大值，无插值精化 | 频率估计精度受限 |

### 6.2 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 空信号 | 返回空 Vec 或空 TimeFrequencyMap |
| 零窗口大小 | 同上 |
| 单点信号 | 正常处理（FFT 长度为 1）|
| 零功率 PSD | `spectral_entropy` 返回 0.0 |

### 6.3 改进建议

#### 高优先级
1. **线程安全**: 修复 FFT 规划器并发问题
   ```rust
   // 使用 Mutex 或每线程缓存
   ```

2. **窗函数可选**: 支持多种窗函数
   ```rust
   pub enum WindowType {
       Hann,
       Hamming,
       Blackman,
       Rectangular,
   }
   
   pub fn compute_psd_with_window(signal: &[f64], sr: f64, win_size: usize, window: WindowType) -> ...;
   ```

3. **峰值插值**: 使用抛物线插值提高频率精度
   ```rust
   fn parabolic_interpolation(psd: &[f64], max_idx: usize) -> f64 {
       let alpha = psd[max_idx - 1];
       let beta = psd[max_idx];
       let gamma = psd[max_idx + 1];
       let p = 0.5 * (alpha - gamma) / (alpha - 2.0 * beta + gamma);
       max_idx as f64 + p
   }
   ```

#### 中优先级
4. **重叠比例参数**: 允许自定义重叠比例
   ```rust
   pub fn compute_psd(signal: &[f64], sr: f64, win_size: usize, overlap: f64) -> ...;
   ```

5. **多 taper 方法**: 实现 Thomson multitaper 方法
   ```rust
   pub fn compute_psd_multitaper(signal: &[f64], sr: f64, nw: f64, num_tapers: usize) -> ...;
   ```

6. **频带功率改进**: 支持更精确的积分方法
   ```rust
   pub fn band_power_with_method(psd: &[f64], freqs: &[f64], band: FrequencyBand, method: IntegrationMethod) -> f64;
   ```

#### 低优先级
7. **Chirp-Z 变换**: 支持任意频率分辨率
8. **小波变换**: 作为 STFT 的替代
9. **GPU 加速**: CUDA FFT 支持

### 6.4 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| `compute_psd` | O((N/W) * W log W) | O(W) | N=信号长, W=窗口长 |
| `compute_stft` | O((N/H) * W log W) | O((N/H) * W) | H=hop_size |
| `band_power` | O(F) | O(1) | F=频率点数 |
| `spectral_entropy` | O(F) | O(1) | |
| `peak_frequency` | O(F) | O(1) | |

### 6.5 测试覆盖

当前测试 (行 206-303):
- `psd_of_sinusoid_peaks_at_correct_frequency`: PSD 峰值准确性
- `spectral_entropy_white_noise_gt_pure_tone`: 谱熵区分噪声/音调
- `stft_produces_correct_dimensions`: STFT 输出维度
- `band_power_extracts_correct_band`: 频带功率提取
- `empty_signal_psd`: 空信号处理

**测试缺口**:
- 不同窗函数比较
- 重叠比例影响
- 多频率信号分辨率
- 数值稳定性（极长/极短信号）

---

## 7. 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 算法步骤清晰，注释充分 |
| 可维护性 | ★★★★☆ | 结构良好，但扩展性受限 |
| 性能 | ★★★★☆ | FFT 高效，但规划器有并发问题 |
| 健壮性 | ★★★★☆ | 边界检查完善 |
| 测试覆盖 | ★★★★☆ | 功能测试较全面 |

---

## 8. 数学参考

### 8.1 Welch PSD 估计
```
PSD(f) = (1 / (K * U * fs)) * sum(|FFT(x_k * w)|^2)
```
- K: 段数
- U: 窗功率 (sum(w^2))
- fs: 采样率
- x_k: 第 k 段信号
- w: 窗函数

### 8.2 谱熵
```
p_i = PSD(f_i) / sum(PSD)
H = -sum(p_i * log2(p_i))
```

### 8.3 STFT
```
STFT(t, f) = sum(x[τ] * w[τ-t] * e^(-j2πfτ))
```

---

*文档生成时间: 2026-04-05*
*分析器: executor=kimi; model=k2p5*
