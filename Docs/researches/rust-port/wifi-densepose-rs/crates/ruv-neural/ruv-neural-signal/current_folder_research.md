# ruv-neural-signal 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal`  
> **研究时间**: 2026-04-05  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与作用

`ruv-neural-signal` 是 rUv Neural 脑拓扑分析系统的**数字信号处理核心 crate**，专门负责处理多通道神经磁信号数据（MEG、OPM、EEG）。它位于数据流的**预处理层**，承接传感器原始数据，为后续的图构建、最小割分析、嵌入生成等高级功能提供干净、标准化的信号。

### 1.2 核心职责

| 职责领域 | 具体功能 |
|---------|---------|
| **滤波处理** | Butterworth IIR 滤波器（带通、陷波、高通、低通），零相位失真 |
| **频谱分析** | Welch 法 PSD、STFT、频带功率、谱熵、峰值频率检测 |
| **时频分析** | Hilbert 变换提取瞬时相位和幅度包络 |
| **伪迹处理** | 眼动、肌电、心电伪迹检测与线性插值剔除 |
| **连通性分析** | PLV（相位锁定值）、相干、虚部相干、幅度包络相关 |
| **预处理管道** | 可配置的多阶段预处理流水线 |

### 1.3 在系统中的位置

```
传感器层 (ruv-neural-sensor)
    ↓ 原始 MultiChannelTimeSeries
信号处理层 (ruv-neural-signal) ← 本 crate
    ↓ 清洗后的信号 / 连通性矩阵
图构建层 (ruv-neural-graph)
    ↓ BrainGraph
分析层 (ruv-neural-mincut, ruv-neural-embed)
    ↓ 嵌入向量
解码层 (ruv-neural-decoder)
```

---

## 2. 功能点目的

### 2.1 滤波模块 (`filter.rs`)

**目的**: 去除噪声、提取目标频带信号，同时保持零相位失真（避免信号时域偏移）。

**关键设计决策**:
- 使用 **SOS (Second-Order Sections)** 形式实现 IIR 滤波器，数值稳定性优于直接形式
- **forward-backward (filtfilt)** 滤波实现零相位响应
- 双线性变换 + 频率预扭曲 (prewarp) 确保数字滤波器响应准确

### 2.2 频谱分析模块 (`spectral.rs`)

**目的**: 量化信号的频域特征，支持神经科学标准频带分析（Delta/Alpha/Beta/Gamma）。

**关键算法**:
- **Welch 法 PSD**: 分段平均降低方差，50% 重叠 + Hann 窗减少频谱泄漏
- **STFT**: 短时傅里叶变换提供时频表示
- **谱熵**: 衡量信号复杂度（高熵=噪声样，低熵=节律样）

### 2.3 Hilbert 变换模块 (`hilbert.rs`)

**目的**: 提取解析信号，获取瞬时相位和幅度包络，是 PLV 和 AEC 计算的基础。

**实现特点**:
- FFT-based 实现，O(N log N) 复杂度
- 线程本地缓存 `FftPlanner` 避免重复创建 FFT 计划

### 2.4 伪迹检测模块 (`artifact.rs`)

**目的**: 自动识别并剔除生理/环境伪迹，提高数据质量。

| 伪迹类型 | 检测方法 | 处理策略 |
|---------|---------|---------|
| 眼动 | 5Hz 低通 + 幅度阈值 (mean+3σ) | 线性插值 |
| 肌电 | 30Hz 高通 + 滑动窗 RMS | 线性插值 |
| 心电 | Pan-Tompkins 简化版 (5-15Hz 带通 + 微分+平方+移动积分) | 峰值标记 |

### 2.5 连通性模块 (`connectivity.rs`)

**目的**: 量化多通道信号间的功能连接，构建脑网络边权重。

| 指标 | 数学定义 | 用途 |
|-----|---------|-----|
| PLV | \|mean(exp(j·Δφ))\| | 相位同步强度 |
| 相干 | \|S_ab\|²/(S_aa·S_bb) | 线性相关性 |
| 虚部相干 | Im(S_ab)/√(S_aa·S_bb) | 抗体积传导伪迹 |
| AEC | corr(\|analytic_a\|, \|analytic_b\|) | 幅度耦合 |

### 2.6 预处理管道 (`preprocessing.rs`)

**目的**: 提供可配置、可复用的多阶段处理流程。

**默认管道**:
1. 50Hz 陷波滤波（去除工频干扰）
2. 1-200Hz 带通滤波（神经信号典型频带）
3. 伪迹剔除（眼动+肌电）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SecondOrderSection (SOS)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SecondOrderSection {
    pub b0: f64,  // 分子系数
    pub b1: f64,
    pub b2: f64,
    pub a1: f64,  // 分母系数 (a0=1 归一化)
    pub a2: f64,
}
```

传递函数: `H(z) = (b0 + b1·z⁻¹ + b2·z⁻²) / (1 + a1·z⁻¹ + a2·z⁻²)`

#### 3.1.2 滤波器类型

```rust
pub struct BandpassFilter {
    pub order: usize,
    pub low_hz: f64,
    pub high_hz: f64,
    pub sample_rate: f64,
    hp_sections: Vec<SecondOrderSection>,  // 高通级联
    lp_sections: Vec<SecondOrderSection>,  // 低通级联
}

pub struct NotchFilter {
    pub center_hz: f64,
    pub bandwidth_hz: f64,
    pub sample_rate: f64,
    section: SecondOrderSection,  // 单级二阶陷波
}
```

#### 3.1.3 连通性指标枚举

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum ConnectivityMetric {
    Plv,  // Phase Locking Value
    Aec,  // Amplitude Envelope Correlation
}
```

### 3.2 关键算法流程

#### 3.2.1 零相位滤波 (filtfilt)

```
输入信号 x[n]
    ↓
正向通过 SOS 级联 → y1[n]
    ↓
反转 y1[n] → y1_reversed[n]
    ↓
反向通过 SOS 级联 → y2[n]
    ↓
反转 y2[n] → 输出（零相位）
```

**代码路径**: `filter.rs:52-75` (`apply_sos_filtfilt`)

#### 3.2.2 Butterworth 滤波器设计

1. **模拟原型极点**: 在 s 平面左半圆均匀分布
   ```rust
   theta = π * (2k + N + 1) / (2N), k=0..N-1
   poles[k] = (cos(theta), sin(theta))
   ```

2. **频率预扭曲**: 补偿双线性变换的非线性频率映射
   ```rust
   wc = 2 * fs * tan(π * fc / fs)
   ```

3. **双线性变换**: 将模拟滤波器转换为数字滤波器
   ```rust
   s = (2/T) * (1 - z⁻¹) / (1 + z⁻¹)
   ```

**代码路径**: `filter.rs:77-201`

#### 3.2.3 Welch PSD 计算

```
输入信号 x[n], 采样率 fs, 窗长 N
    ↓
Hann 窗生成 w[n]
    ↓
分段: 50% 重叠, 每段加窗
    ↓
FFT 每段 → |X[k]|²
    ↓
累加所有段 → 平均
    ↓
归一化: P[k] /= (segments × fs × Σw²)
    ↓
输出 (frequencies, psd)
```

**代码路径**: `spectral.rs:38-85` (`compute_psd`)

#### 3.2.4 Hilbert 变换

```
实信号 x[n]
    ↓
FFT → X[k]
    ↓
频域处理:
  - DC (k=0): ×1
  - 正频 (1..N/2-1): ×2
  - 奈奎斯特 (N/2): ×1 (if N even)
  - 负频 (N/2+1..N-1): ×0
    ↓
IFFT → 解析信号 z[n] = x[n] + j·H[x][n]
    ↓
瞬时幅度: |z[n]|
瞬时相位: atan2(im, re)
```

**代码路径**: `hilbert.rs:25-68` (`hilbert_transform`)

#### 3.2.5 PLV 计算流程

```
信号 a, b, 采样率 fs, 频带 band
    ↓
带通滤波 (band.low_hz ~ band.high_hz)
    ↓
Hilbert 变换 → 解析信号 za, zb
    ↓
提取瞬时相位 φa, φb
    ↓
相位差 Δφ = φa - φb
    ↓
PLV = |mean(exp(j·Δφ))|
```

**代码路径**: `connectivity.rs:64-99` (`phase_locking_value`)

#### 3.2.6 全对连通性矩阵优化

关键优化: **预计算避免重复 FFT**

```rust
// 传统方法: O(N²) 次 Hilbert 变换
for i in 0..N {
    for j in (i+1)..N {
        plv = compute_plv(&data[i], &data[j]); // 每次都要 Hilbert
    }
}

// 优化方法: O(N) 次 Hilbert 变换
let analytic_signals: Vec<_> = data.iter()
    .map(|ch| hilbert_transform(&bandpass(ch)))
    .collect();
for i in 0..N {
    for j in (i+1)..N {
        plv = compute_plv_from_analytic(&analytic_signals[i], &analytic_signals[j]);
    }
}
```

**代码路径**: `connectivity.rs:296-369` (`compute_all_pairs`)

### 3.3 伪迹检测算法

#### 3.3.1 眼动检测

```
信号 x[n]
    ↓
5Hz 低通滤波 → 慢变分量
    ↓
取绝对值 |x_lp[n]|
    ↓
计算 mean + 3σ 阈值
    ↓
检测连续超阈值区域
    ↓
向两侧扩展 50ms
    ↓
合并重叠区域
```

**代码路径**: `artifact.rs:28-75` (`detect_eye_blinks`)

#### 3.3.2 肌电检测

```
信号 x[n]
    ↓
30Hz 高通滤波 → 高频分量
    ↓
滑动窗 RMS (50ms 窗)
    ↓
计算 mean + 3σ 阈值
    ↓
检测连续超阈值区域
    ↓
向两侧扩展 25ms
```

**代码路径**: `artifact.rs:87-142` (`detect_muscle_artifact`)

#### 3.3.3 伪迹剔除（线性插值）

```
对于每个伪迹区域 [start, end]:
    val_before = x[start-1] (或 0 if start==0)
    val_after = x[end] (或 0 if end==n)
    span = end - start
    for i in start..end:
        frac = (i - start + 1) / (span + 1)
        x[i] = val_before * (1 - frac) + val_after * frac
```

**代码路径**: `artifact.rs:231-268` (`reject_artifacts`)

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-signal/
├── Cargo.toml              # 依赖配置
├── src/
│   ├── lib.rs              # 模块导出、公共接口
│   ├── filter.rs           # IIR 滤波器实现 (511 lines)
│   ├── spectral.rs         # 频谱分析 (303 lines)
│   ├── hilbert.rs          # Hilbert 变换 (146 lines)
│   ├── artifact.rs         # 伪迹检测/剔除 (391 lines)
│   ├── connectivity.rs     # 连通性指标 (523 lines)
│   └── preprocessing.rs    # 预处理管道 (252 lines)
└── benches/
    └── benchmarks.rs       # Criterion 性能基准 (105 lines)
```

### 4.2 关键函数索引

| 功能 | 函数 | 文件 | 行号 |
|-----|------|-----|-----|
| 带通滤波 | `BandpassFilter::new/apply` | filter.rs | 222-254 |
| 陷波滤波 | `NotchFilter::new/apply` | filter.rs | 271-311 |
| SOS 应用 | `apply_sos_filtfilt` | filter.rs | 52-75 |
| PSD 计算 | `compute_psd` | spectral.rs | 38-85 |
| STFT 计算 | `compute_stft` | spectral.rs | 97-147 |
| 谱熵 | `spectral_entropy` | spectral.rs | 174-189 |
| Hilbert 变换 | `hilbert_transform` | hilbert.rs | 25-68 |
| 瞬时相位 | `instantaneous_phase` | hilbert.rs | 73-78 |
| 瞬时幅度 | `instantaneous_amplitude` | hilbert.rs | 83-88 |
| PLV | `phase_locking_value` | connectivity.rs | 64-99 |
| 相干 | `coherence` | connectivity.rs | 109-171 |
| 虚部相干 | `imaginary_coherence` | connectivity.rs | 182-244 |
| AEC | `amplitude_envelope_correlation` | connectivity.rs | 254-280 |
| 全对连通性 | `compute_all_pairs` | connectivity.rs | 296-369 |
| 眼动检测 | `detect_eye_blinks` | artifact.rs | 28-75 |
| 肌电检测 | `detect_muscle_artifact` | artifact.rs | 87-142 |
| 心电检测 | `detect_cardiac` | artifact.rs | 154-218 |
| 伪迹剔除 | `reject_artifacts` | artifact.rs | 231-268 |
| 默认管道 | `PreprocessingPipeline::default_pipeline` | preprocessing.rs | 52-58 |
| 管道处理 | `PreprocessingPipeline::process` | preprocessing.rs | 93-146 |

### 4.3 公共接口 (lib.rs 导出)

```rust
// 伪迹处理
pub use artifact::{detect_cardiac, detect_eye_blinks, detect_muscle_artifact, reject_artifacts};

// 连通性
pub use connectivity::{
    amplitude_envelope_correlation, coherence, compute_all_pairs,
    imaginary_coherence, phase_locking_value, ConnectivityMetric,
};

// 滤波器
pub use filter::{BandpassFilter, HighpassFilter, LowpassFilter, NotchFilter, SignalProcessor};

// Hilbert 变换
pub use hilbert::{hilbert_transform, instantaneous_amplitude, instantaneous_phase};

// 预处理管道
pub use preprocessing::PreprocessingPipeline;

// 频谱分析
pub use spectral::{band_power, compute_psd, compute_stft, peak_frequency, spectral_entropy};
```

---

## 5. 依赖与外部交互

### 5.1 依赖配置 (Cargo.toml)

```toml
[dependencies]
ruv-neural-core = { workspace = true }  # 核心类型 (MultiChannelTimeSeries, FrequencyBand)
ndarray = { workspace = true }           # 多维数组（当前未直接使用）
rustfft = { workspace = true }           # FFT 实现
num-complex = { workspace = true }       # 复数类型
num-traits = { workspace = true }        # 数值 trait
serde = { workspace = true }             # 序列化
tracing = { workspace = true }           # 日志追踪

[dev-dependencies]
approx = { workspace = true }            # 浮点数近似比较测试
rand = { workspace = true }              # 随机数生成（benchmark）
criterion = { workspace = true }         # 性能基准测试
```

### 5.2 上游依赖 (被调用方)

| 调用方 | 使用功能 | 代码位置 |
|-------|---------|---------|
| `ruv-neural-cli` | `BandpassFilter`, `phase_locking_value` | `commands/pipeline.rs:13-14, 37, 169` |
| `ruv-neural-decoder` | `PreprocessingPipeline` (通过 pipeline) | `pipeline.rs` (间接) |
| 集成测试 | 全功能测试 | `tests/integration.rs:91-100, 107-137, 335-399` |

### 5.3 下游依赖 (调用方)

| 被调用 crate | 使用目的 |
|-------------|---------|
| `ruv-neural-core` | `MultiChannelTimeSeries`, `FrequencyBand`, `RuvNeuralError` |

### 5.4 跨 crate 类型依赖

```rust
// 来自 ruv-neural-core::signal
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,        // data[channel][sample]
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,
}

pub enum FrequencyBand {
    Delta, Theta, Alpha, Beta, Gamma, HighGamma,
    Custom { low_hz: f64, high_hz: f64 },
}

// 来自 ruv-neural-core::error
pub enum RuvNeuralError {
    Signal(String),
    DimensionMismatch { expected: usize, got: usize },
    // ...
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性风险

| 风险点 | 描述 | 缓解措施 |
|-------|------|---------|
| IIR 滤波器溢出 | 高阶 IIR 可能数值不稳定 | 使用 SOS 形式，限制阶数 2-6 |
| 除零 | 相干计算分母可能为零 | 检查 denom > 1e-30 |
| NaN/Inf 传播 | 输入信号异常值 | 入口检查 `contains_non_finite` |

**代码示例** (connectivity.rs:76-78):
```rust
if contains_non_finite(&signal_a[..n]) || contains_non_finite(&signal_b[..n]) {
    return 0.0;
}
```

#### 6.1.2 性能瓶颈

| 操作 | 复杂度 | 风险 |
|-----|-------|-----|
| Hilbert 变换 | O(N log N) | 大样本时耗时 |
| 全对 PLV | O(C² × N log N) | 通道数多时指数增长 |
| filtfilt | 2 × 滤波阶数 × N | 实时处理延迟 |

**当前优化**:
- 线程本地 FFT 计划缓存 (`thread_local!`)
- 全对连通性预计算解析信号

#### 6.1.3 边界条件处理

```rust
// 空信号处理
if signal.is_empty() { return Vec::new(); }

// 最小样本数检查
if n < 4 { return 0.0; }  // PLV 计算

// 窗口大小自适应
let win_size = window_size.min(n);  // PSD 计算
```

### 6.2 测试覆盖

| 模块 | 测试数量 | 覆盖要点 |
|-----|---------|---------|
| filter.rs | 6 个 | 带通/陷波/高低通滤波器功能、空信号处理 |
| spectral.rs | 5 个 | PSD 峰值检测、谱熵、STFT 维度、频带功率 |
| hilbert.rs | 3 个 | cos→sin 变换、恒定幅度、空信号 |
| artifact.rs | 3 个 | 眼动检测、插值验证、心电检测 |
| connectivity.rs | 4 个 | PLV 自相关、非相关信号、相干、矩阵对称性 |
| preprocessing.rs | 3 个 | 管道处理、空数据错误、自定义管道 |

**测试缺口**:
- 大样本 (>1M) 性能测试
- 多线程并发测试
- 数值稳定性边界测试（极端值、极大/极小信号）

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 加速**
   ```toml
   [features]
   simd = []  # 已预留，待实现
   ```
   - 使用 `packed_simd` 或 `std::simd` 加速 SOS 滤波循环
   - FFT 已用 rustfft（内部有优化），但可考虑 GPU 加速

2. **并行化**
   ```rust
   // 多通道滤波可并行
   let filtered: Vec<_> = data.par_iter()
       .map(|ch| filter.process(ch))
       .collect();
   ```

3. **增量处理**
   - 当前实现假设整段数据在内存
   - 流式/增量处理支持实时场景

#### 6.3.2 功能扩展

1. **更多伪迹类型**
   - ICA-based 伪迹分离
   - 运动传感器辅助检测

2. **自适应滤波**
   - 工频干扰自适应陷波（跟踪 50/60Hz 漂移）
   - 基于参考通道的自适应噪声消除

3. **连通性指标**
   - 传递熵 (Transfer Entropy)
   - 格兰杰因果 (Granger Causality)
   - 相干性相位延迟

#### 6.3.3 代码质量

1. **错误处理细化**
   - 当前部分错误返回默认值（如 PLV=0）
   - 建议区分"计算错误"和"无连接"

2. **配置化**
   ```rust
   pub struct FilterConfig {
       pub order: usize,
       pub ripple_db: Option<f64>,  // Chebyshev 支持
       pub filter_type: FilterType, // Butterworth, Chebyshev, Elliptic
   }
   ```

3. **文档示例**
   - 增加更多 doctest 示例
   - 提供 Jupyter notebook 风格教程

### 6.4 架构建议

```
当前: 单线程 + 全内存处理
目标: 流式处理架构

┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  数据流输入  │ → │  环形缓冲区  │ → │  分块处理   │
└─────────────┘    └─────────────┘    └─────────────┘
                                             ↓
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  结果输出   │ ← │  结果合并   │ ← │  并行处理池 │
└─────────────┘    └─────────────┘    └─────────────┘
```

---

## 7. 总结

`ruv-neural-signal` 是一个设计精良的神经信号处理 crate，具有以下特点：

**优势**:
- 算法实现严谨（SOS 滤波、Welch PSD、FFT-based Hilbert）
- 零相位滤波保证时域对齐
- 预计算优化减少冗余 FFT
- 完整的伪迹检测与处理流程
- 良好的测试覆盖

**适用场景**:
- 离线批处理分析（当前主要场景）
- 中小规模数据（<100 通道，样本数 <1M）
- 需要标准神经信号处理流程的研究应用

**限制**:
- 实时流式处理需额外封装
- 超大规模数据需并行优化
- SIMD 加速未实现

---

*文档生成时间: 2026-04-05*  
*基于代码版本: git HEAD*  
*研究执行器: kimi (k2p5)*
