# wifi-densepose-signal Crate 深度研究文档

**研究目标**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/Cargo.toml`  
**研究范围**: 代码、配置、测试、脚本及实现上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-signal` 是 WiFi-DensePose 系统的**信号处理核心 crate**，负责将原始 WiFi CSI (Channel State Information) 数据转换为可用于人体姿态估计的结构化特征。该 crate 位于整个处理流水线的最前端，直接处理从硬件采集的原始信号。

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **CSI 预处理** | 噪声过滤、加窗、归一化、异常值检测 |
| **相位处理** | 相位解缠绕(unwrap)、平滑、去噪、线性趋势消除 |
| **特征提取** | 幅度/相位/相关性/多普勒/功率谱密度特征 |
| **运动检测** | 人体存在检测、运动评分、置信度计算 |
| **硬件抽象** | 跨硬件标准化(ESP32/Intel 5300/Atheros) |
| **高级信号处理** | BVP(Body Velocity Profile)、Fresnel 模型、频谱图 |
| **多静态融合** | RuvSense 多节点感知管道(ADR-029) |

### 1.3 架构位置

```
硬件层 (ESP32/Intel 5300/Atheros)
    ↓
wifi-densepose-hardware (CSI采集)
    ↓
wifi-densepose-signal (本crate) ← 信号处理核心
    ↓
wifi-densepose-nn (神经网络推理)
    ↓
wifi-densepose-api (姿态输出)
```

---

## 2. 功能点目的

### 2.1 功能模块总览

该 crate 包含 14 个主要模块，按功能分为四层：

```
┌─────────────────────────────────────────────────────────────┐
│ 应用层: RuvSense 多静态感知 (ruvsense/)                      │
│  - 多频段融合、相位对齐、多静态融合、一致性门控、姿态跟踪      │
├─────────────────────────────────────────────────────────────┤
│ 算法层: 高级信号处理                                         │
│  - BVP提取、Fresnel模型、频谱图、子载波选择、CSI比率          │
├─────────────────────────────────────────────────────────────┤
│ 核心层: 基础信号处理                                         │
│  - CSI处理器、相位消毒器、特征提取器、运动检测器              │
├─────────────────────────────────────────────────────────────┤
│ 工具层: 辅助工具                                             │
│  - 硬件归一化、Hampel滤波器                                  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点详细目的

#### 2.2.1 CSI 处理器 (`csi_processor.rs`)

**目的**: 提供 CSI 数据的完整预处理管道

**关键功能**:
- `CsiData`: 核心数据结构，存储幅度/相位/频率/带宽/SNR
- `CsiPreprocessor`: 噪声移除、Hamming 窗、幅度归一化
- `CsiProcessor`: 状态管理、历史缓冲、时序平滑

**设计决策**:
- 使用 Builder 模式构建 `CsiData` 和配置
- 历史队列使用 `VecDeque` 实现滑动窗口
- 指数移动平均用于时序平滑

#### 2.2.2 相位消毒器 (`phase_sanitizer.rs`)

**目的**: 解决 CSI 相位数据中的 2π 跳变、异常值和噪声问题

**四种解缠绕方法**:
| 方法 | 算法 | 适用场景 |
|-----|------|---------|
| `Standard` | 逐行 numpy 风格解缠绕 | 一般情况 |
| `Custom` | 带容差(0.9π)的自定义解缠绕 | 噪声环境 |
| `Itoh` | 2D Itoh 方法(先行后列) | 2D 相位数据 |
| `QualityGuided` | 基于质量图的引导解缠绕 | 高质量要求 |

**处理管道**: 验证 → 解缠绕 → 异常值移除(Z-score) → 平滑(移动平均) → 噪声过滤

#### 2.2.3 特征提取器 (`features.rs`)

**目的**: 从 CSI 数据中提取多维度特征向量

**五类特征**:

1. **幅度特征** (`AmplitudeFeatures`):
   - 每子载波跨天线的均值/方差
   - 全局峰值、RMS、动态范围

2. **相位特征** (`PhaseFeatures`):
   - 相邻子载波相位差
   - 相位方差、梯度、相干性(天线间相关)

3. **相关性特征** (`CorrelationFeatures`):
   - 天线间相关矩阵
   - 非对角线均值/最大/标准差

4. **多普勒特征** (`DopplerFeatures`):
   - 需要时序历史数据
   - 基于 FFT 的频移估计
   - 峰值频率、平均幅度、扩展

5. **功率谱密度** (`PowerSpectralDensity`):
   - FFT 计算 PSD
   - 总功率、峰值功率、谱质心、带宽

#### 2.2.4 运动检测器 (`motion.rs`)

**目的**: 基于提取的特征检测人体存在和运动

**核心组件**:
- `MotionScore`: 四分量的加权组合(方差/相关/相位/多普勒)
- `MotionAnalysis`: 时序/空间方差、速度估计、方向估计
- `HumanDetectionResult`: 检测结果封装

**检测逻辑**:
```
原始置信度 = amplitude_weight × amp_indicator +
             phase_weight × phase_indicator +
             motion_weight × motion_indicator

平滑置信度 = smoothing_factor × prev_confidence +
             (1 - smoothing_factor) × raw_confidence

检测 = 平滑置信度 >= threshold
```

**自适应阈值**: 基于历史分数的均值+标准差动态调整

#### 2.2.5 BVP 提取器 (`bvp.rs`)

**目的**: 提取与域无关的 Body Velocity Profile，实现跨环境泛化

**算法流程**:
1. 对每个子载波应用 STFT
2. 通过 `v = f_doppler × λ / 2` 映射频 bin 到速度
3. 跨子载波聚合 |STFT| 形成 BVP

**注意力加权 BVP**:
- 使用 `ruvector_attention::ScaledDotProductAttention`
- 根据子载波敏感度自动加权
- 多径零点处的子载波自动获得低权重

#### 2.2.6 硬件归一化器 (`hardware_norm.rs`)

**目的**: 实现跨硬件 CSI 标准化(ADR-027 MERIDIAN Phase 1)

**支持的硬件**:
| 硬件 | 子载波数 | MIMO流数 |
|-----|---------|---------|
| ESP32-S3 | 64 | 1 |
| Intel 5300 | 30 | 3 |
| Atheros | 56 | 3 |
| Generic | 56 | 1 |

**处理流程**:
1. Catmull-Rom 三次插值重采样到标准 56 子载波
2. Z-score 幅度归一化(均值=0, 标准差=1)
3. 相位消毒(解缠绕 + 线性趋势消除)

#### 2.2.7 Fresnel 模型 (`fresnel.rs`)

**目的**: 基于 Fresnel 区理论建模 WiFi 信号与人体呼吸的交互

**核心公式**:
- 波长: `λ = c / f`
- Fresnel 区半径: `F_n = sqrt(n × λ × d1 × d2 / (d1 + d2))`
- 位移引起的相位变化: `ΔΦ = 2π × 2Δd / λ`
- 幅度变化: `|sin(ΔΦ/2)|`

**应用**: 呼吸率估计、距离求解(使用 NeumannSolver)

#### 2.2.8 频谱图 (`spectrogram.rs`)

**目的**: 生成 CNN 输入格式的时频表示

**特性**:
- 支持四种窗函数: Rectangular/Hann/Hamming/Blackman
- 多子载波批量处理
- 注意力门控(使用 `ruvector_attn_mincut`)

#### 2.2.9 子载波选择 (`subcarrier_selection.rs`)

**目的**: 选择对运动最敏感的子载波，提升 SNR 6-10dB

**方法**:
1. **方差比法**: `sensitivity = var(motion) / (var(static) + ε)`
2. **纯方差法**: 在线选择高方差子载波
3. **MinCut 分割**: 使用 `ruvector_mincut` 将子载波分为敏感/不敏感两组

#### 2.2.10 CSI 比率 (`csi_ratio.rs`)

**目的**: 消除 CFO/SFO/PDD 等硬件相位偏移

**算法**: `H_i[k] × conj(H_j[k])`

**效果**: 共有的硬件相位偏移被抵消，保留环境引起的路径差相位

#### 2.2.11 Hampel 滤波器 (`hampel.rs`)

**目的**: 鲁棒的异常值检测(抵抗高达 50% 的污染)

**机制**: 使用中位数和 MAD(中位数绝对偏差)而非均值/标准差

**公式**: `MAD = median(|x_i - median(x)|)`，`σ_est = 1.4826 × MAD`

### 2.3 RuvSense 多静态感知 (ruvsense/)

**ADR-029 实现**: Sensing-First RF Mode for Multistatic WiFi DensePose

**六阶段管道**:

| 阶段 | 模块 | 功能 | 依赖 |
|-----|------|------|------|
| 1 | `multiband` | 多通道 CSI 聚合 | - |
| 2 | `phase_align` | LO 相位旋转校正 | `ruvector-solver::NeumannSolver` |
| 3 | `multistatic` | 多节点融合 | `ruvector-attn-mincut` |
| 4 | `coherence` | 一致性评分 | - |
| 5 | `coherence_gate` | 门控决策 | - |
| 6 | `pose_tracker` | 17 关键点 Kalman 跟踪 | AETHER re-ID |

**COCO-17 关键点定义**: nose, eyes(2), ears(2), shoulders(2), elbows(2), wrists(2), hips(2), knees(2), ankles(2)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CsiData (csi_processor.rs:39-68)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiData {
    pub timestamp: DateTime<Utc>,
    pub amplitude: Array2<f64>,      // (num_antennas × num_subcarriers)
    pub phase: Array2<f64>,          // (num_antennas × num_subcarriers)
    pub frequency: f64,              // 中心频率 (Hz)
    pub bandwidth: f64,              // 带宽 (Hz)
    pub num_subcarriers: usize,
    pub num_antennas: usize,
    pub snr: f64,                    // dB
    pub metadata: CsiMetadata,
}
```

#### 3.1.2 CsiFeatures (features.rs:537-559)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,
    pub phase: PhaseFeatures,
    pub correlation: CorrelationFeatures,
    pub doppler: Option<DopplerFeatures>,  // 需要历史数据
    pub psd: PowerSpectralDensity,
    pub timestamp: DateTime<Utc>,
    pub metadata: FeatureMetadata,
}
```

#### 3.1.3 HumanDetectionResult (motion.rs:86-112)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct HumanDetectionResult {
    pub human_detected: bool,
    pub confidence: f64,           // 平滑后的置信度
    pub motion_score: f64,
    pub raw_confidence: f64,       // 未平滑
    pub timestamp: DateTime<Utc>,
    pub threshold: f64,
    pub motion_analysis: MotionAnalysis,
    pub metadata: DetectionMetadata,
}
```

### 3.2 关键算法流程

#### 3.2.1 相位解缠绕算法 (phase_sanitizer.rs:420-442)

```rust
fn unwrap_1d(data: &mut [f64]) {
    let mut correction = 0.0;
    let mut prev_wrapped = data[0];
    
    for i in 1..data.len() {
        let diff = data[i] - prev_wrapped;
        if diff > PI { correction -= 2.0 * PI; }
        else if diff < -PI { correction += 2.0 * PI; }
        data[i] = data[i] + correction;
        prev_wrapped = data[i] - correction;  // 原始包裹值
    }
}
```

#### 3.2.2 BVP 提取算法 (bvp.rs:70-163)

```rust
pub fn extract_bvp(
    csi_temporal: &Array2<f64>,  // (n_samples × n_subcarriers)
    sample_rate: f64,
    config: &BvpConfig,
) -> Result<BodyVelocityProfile, BvpError> {
    // 1. 计算波长
    let wavelength = 2.998e8 / config.carrier_frequency;
    
    // 2. 生成 Hann 窗
    let window: Vec<f64> = (0..config.window_size)
        .map(|i| 0.5 * (1.0 - (2.0 * PI * i as f64 / (config.window_size - 1) as f64).cos()))
        .collect();
    
    // 3. 对每个子载波计算 STFT 并聚合
    for sc in 0..n_sc {
        let col = csi_temporal.column(sc).to_vec();
        let mean = col.iter().sum::<f64>() / col.len() as f64;
        
        for frame in 0..n_frames {
            // 应用窗函数并去直流
            let mut buffer: Vec<Complex64> = col[start..end]
                .iter()
                .zip(window.iter())
                .map(|(&s, &w)| Complex64::new((s - mean) * w, 0.0))
                .collect();
            
            fft.process(&mut buffer);
            
            // 累加幅度
            for bin in 0..n_fft_bins {
                aggregated[[bin, frame]] += buffer[bin].norm();
            }
        }
    }
    
    // 4. 映射到速度 bin: v = f_doppler × λ / 2
    for (v_idx, &velocity) in velocity_bins.iter().enumerate() {
        let doppler_freq = 2.0 * velocity / wavelength;
        let fft_bin = (doppler_freq.abs() / freq_resolution).round() as usize;
        // ...
    }
}
```

#### 3.2.3 运动评分计算 (motion.rs:30-55)

```rust
impl MotionScore {
    pub fn new(
        variance_component: f64,
        correlation_component: f64,
        phase_component: f64,
        doppler_component: Option<f64>,
    ) -> Self {
        let total = if let Some(doppler) = doppler_component {
            0.3 * variance_component
                + 0.2 * correlation_component
                + 0.2 * phase_component
                + 0.3 * doppler
        } else {
            0.4 * variance_component 
                + 0.3 * correlation_component 
                + 0.3 * phase_component
        };
        
        Self {
            total: total.clamp(0.0, 1.0),
            // ...
        }
    }
}
```

### 3.3 外部依赖协议

#### 3.3.1 依赖 crate 及用途

| Crate | 用途 | 版本 |
|-------|------|------|
| `ndarray` | N 维数组操作 | workspace |
| `ndarray-linalg` | BLAS 线性代数(可选 feature) | workspace |
| `rustfft` | FFT 计算 | workspace |
| `num-complex` | 复数运算 | workspace |
| `ruvector-mincut` | 图割算法(子载波选择) | 2.0.4 |
| `ruvector-attn-mincut` | 注意力门控 | 2.0.4 |
| `ruvector-attention` | 注意力机制(BVP) | 2.0.4 |
| `ruvector-solver` | Neumann 求解器(相位对齐) | 2.0.4 |
| `midstreamer-temporal-compare` | 时序比较(ADR-032a) | 0.1.0 |
| `midstreamer-attractor` | 吸引子分析 | 0.1.0 |
| `wifi-densepose-core` | 核心类型定义 | 0.3.0 |

#### 3.3.2 Feature 配置

```toml
[features]
default = ["eigenvalue"]
eigenvalue = ["ndarray-linalg"]  # 启用基于特征值的人数统计
```

- 启用 `eigenvalue`: 使用 BLAS 进行高级线性代数运算
- 禁用 `eigenvalue`: 使用对角线回退方案，减少依赖

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
src/
├── lib.rs                    # 库入口，模块声明，错误类型
├── csi_processor.rs          # CSI 处理核心 (789 lines)
├── phase_sanitizer.rs        # 相位处理 (900 lines)
├── features.rs               # 特征提取 (877 lines)
├── motion.rs                 # 运动检测 (834 lines)
├── bvp.rs                    # BVP 提取 (381 lines)
├── hardware_norm.rs          # 硬件归一化 (399 lines)
├── fresnel.rs                # Fresnel 模型 (448 lines)
├── spectrogram.rs            # 频谱图 (367 lines)
├── subcarrier_selection.rs   # 子载波选择 (388 lines)
├── csi_ratio.rs              # CSI 比率 (198 lines)
├── hampel.rs                 # Hampel 滤波器 (240 lines)
└── ruvsense/                 # RuvSense 多静态感知
    ├── mod.rs                # 模块入口，管道协调 (327 lines)
    ├── multiband.rs          # 多频段融合 (14K)
    ├── phase_align.rs        # 相位对齐 (14K)
    ├── multistatic.rs        # 多静态融合 (18K)
    ├── coherence.rs          # 一致性计算 (14K)
    ├── coherence_gate.rs     # 门控决策 (12K)
    ├── pose_tracker.rs       # 姿态跟踪 (51K)
    ├── gesture.rs            # 手势识别 (18K)
    ├── tomography.rs         # 层析成像 (22K)
    └── ...                   # 其他高级功能
```

### 4.2 关键类型导出 (lib.rs:47-64)

```rust
// CSI 处理
pub use csi_processor::{
    CsiData, CsiDataBuilder, CsiPreprocessor, CsiProcessor, 
    CsiProcessorConfig, CsiProcessorConfigBuilder, CsiProcessorError,
};

// 特征提取
pub use features::{
    AmplitudeFeatures, CsiFeatures, CorrelationFeatures, 
    DopplerFeatures, FeatureExtractor, FeatureExtractorConfig, 
    PhaseFeatures, PowerSpectralDensity,
};

// 运动检测
pub use motion::{
    HumanDetectionResult, MotionAnalysis, MotionDetector, 
    MotionDetectorConfig, MotionScore,
};

// 硬件归一化
pub use hardware_norm::{
    AmplitudeStats, CanonicalCsiFrame, HardwareNormError, 
    HardwareNormalizer, HardwareType,
};

// 相位消毒
pub use phase_sanitizer::{
    PhaseSanitizationError, PhaseSanitizer, PhaseSanitizerConfig, 
    UnwrappingMethod,
};
```

### 4.3 测试覆盖

| 测试文件 | 测试类型 | 覆盖内容 |
|---------|---------|---------|
| `lib.rs` (mod tests) | 单元测试 | 版本验证 |
| `csi_processor.rs` (mod tests) | 单元测试 | 配置验证、预处理、历史管理、复数转换 |
| `phase_sanitizer.rs` (mod tests) | 单元测试 | 解缠绕、异常值移除、平滑、完整管道 |
| `features.rs` (mod tests) | 单元测试 | 各类特征提取、Doppler、提取器 |
| `motion.rs` (mod tests) | 单元测试 | 运动评分、检测、校准、自适应阈值 |
| `bvp.rs` (mod tests) | 单元测试 | 维度、速度范围、静态场景、移动检测 |
| `hardware_norm.rs` (mod tests) | 单元测试 | 硬件检测、重采样、Z-score、相位消毒 |
| `fresnel.rs` (mod tests) | 单元测试 | 波长、Fresnel半径、相位变化、呼吸率 |
| `csi_ratio.rs` (mod tests) | 单元测试 | 共轭乘法、比率矩阵、路径差保留 |
| `hampel.rs` (mod tests) | 单元测试 | 清洁信号、尖峰检测、Z-score抗性 |
| `spectrogram.rs` (mod tests) | 单元测试 | 维度、单频峰值、窗函数对称性 |
| `subcarrier_selection.rs` (mod tests) | 单元测试 | 敏感度排序、top-k、MinCut分割 |
| `tests/validation_test.rs` | 验证测试 | 数学正确性验证(相位、RMS、Doppler、FFT等) |
| `benches/signal_bench.rs` | 基准测试 | 预处理、相位消毒、特征提取、运动检测性能 |

### 4.4 基准测试配置

```toml
[[bench]]
name = "signal_bench"
harness = false
```

基准测试覆盖:
- CSI 预处理: 4×64, 4×128, 8×256 配置
- 相位消毒: 64/128/256/512 样本
- 特征提取: 64/128/256 子载波
- 完整管道: 端到端性能

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
wifi-densepose-signal
    ↓ (依赖)
wifi-densepose-core
    - 提供: CsiFrame, ProcessedSignal, PoseEstimate, Keypoint 等类型
    - 提供: CoreError, SignalProcessor trait
```

### 5.2 外部 RuVector 生态

```
ruvector-mincut          ← subcarrier_selection.rs (mincut_subcarrier_partition)
ruvector-attn-mincut     ← spectrogram.rs (gate_spectrogram)
ruvector-attention       ← bvp.rs (attention_weighted_bvp)
ruvector-solver          ← fresnel.rs (NeumannSolver), phase_align.rs
```

### 5.3 Midstreamer 集成 (ADR-032a)

```
midstreamer-temporal-compare  ← ruvsense/temporal_gesture.rs
midstreamer-attractor         ← ruvsense/attractor_drift.rs
```

### 5.4 调用方分析

该 crate 被以下内部 crate 依赖:
- `wifi-densepose-nn`: 神经网络输入预处理
- `wifi-densepose-api`: API 层信号处理
- `wifi-densepose-sensing-server`: 感知服务器
- `wifi-densepose-desktop`: 桌面应用
- `wifi-densepose-ruvector`: RuVector 集成

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| **BLAS 依赖** | `ndarray-linalg` 需要 OpenBLAS，编译复杂 | feature 可选，提供回退方案 |
| **时序数据依赖** | Doppler 特征需要足够历史数据 | `min_doppler_history` 配置，优雅降级 |
| **相位跳变** | 大运动可能导致相位解缠绕失败 | 多种解缠绕方法，质量图引导 |
| **硬件差异** | 不同芯片组的 CSI 格式差异 | HardwareNormalizer 统一处理 |
| **实时性** | 复杂算法可能影响实时性能 | 基准测试监控，可配置处理级别 |

### 6.2 边界条件

1. **最小数据要求**:
   - BVP 提取: `n_samples >= window_size` (默认 128)
   - Doppler 特征: `history.len() >= min_doppler_history` (默认 10)
   - 相位消毒: `ncols >= 18` (噪声过滤)
   - Fresnel 几何求解: `observations.len() >= 3`

2. **数值稳定性**:
   - 标准差计算: `std + 1e-12` 防止除零
   - MAD 为零时: 任何非零偏差视为异常值
   - 常数信号: Z-score 归一化返回全零

3. **配置约束**:
   - `overlap`: 必须在 [0.0, 1.0) 范围内
   - `smoothing_factor`: 0.0-1.0
   - `noise_threshold`: 0.0-1.0 (归一化频率)

### 6.3 改进建议

#### 6.3.1 性能优化

1. **并行化**:
   - 子载波级并行处理(使用 `rayon`)
   - FFT 批处理优化
   - 多天线特征提取并行

2. **内存优化**:
   - 使用 `ArrayView` 减少拷贝
   - 预分配缓冲区避免重复分配
   - 考虑使用 `ndarray` 的 `azip!` 宏进行元素级操作

#### 6.3.2 功能扩展

1. **更多相位解缠绕方法**:
   - 实现 Goldstein 分支切割法
   - 最小不连续法(Minimum Discontinuity)

2. **自适应特征选择**:
   - 基于互信息的特征重要性评估
   - 在线特征选择适应不同环境

3. **深度学习预处理**:
   - 集成轻量级神经网络进行端到端去噪
   - 可学习的相位解缠绕

#### 6.3.3 代码质量

1. **错误处理**:
   - 统一错误类型，减少字符串错误
   - 添加更多上下文信息

2. **文档**:
   - 添加更多算法引用论文链接
   - 提供可视化示例

3. **测试**:
   - 添加模糊测试(fuzzing)
   - 真实 CSI 数据集测试
   - 跨硬件兼容性测试

#### 6.3.4 架构改进

1. **流式处理**:
   - 实现 `Stream` trait 支持异步流
   - 背压处理机制

2. **插件化**:
   - 特征提取器插件接口
   - 可插拔的运动检测算法

---

## 7. 总结

`wifi-densepose-signal` crate 是 WiFi-DensePose 系统的信号处理核心，实现了从原始 CSI 到结构化特征的完整转换管道。其设计亮点包括:

1. **模块化架构**: 清晰的四层结构，职责分离明确
2. **算法丰富**: 涵盖从基础信号处理到高级多静态感知的完整算法集
3. **硬件抽象**: HardwareNormalizer 实现跨平台兼容
4. **生态集成**: 与 RuVector 和 Midstreamer 生态深度集成
5. **可配置性**: 丰富的配置选项和 feature 开关
6. **测试完善**: 单元测试、验证测试、基准测试三层覆盖

该 crate 的质量和完整性直接影响整个 WiFi-DensePose 系统的性能，是项目的关键技术资产。

---

*文档结束*
