# WiFi-DensePose Signal Processing Tests 研究文档

## 研究范围

本文档研究 `rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/tests` 目录下的验证测试代码及其相关依赖上下文。

**目标文件**: `validation_test.rs` (407行)

---

## 一、场景与职责

### 1.1 测试目录定位

`wifi-densepose-signal/tests` 目录包含集成验证测试，用于证明 WiFi CSI (Channel State Information) 信号处理算法的数学正确性。这些测试不同于单元测试（位于 `src/` 各模块的 `#[cfg(test)]` 中），而是跨模块的集成验证测试。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 算法正确性验证 | 对比实现结果与已知数学期望值的偏差 |
| 物理模型验证 | 验证多普勒频移、相位解卷绕等物理计算 |
| 特征提取验证 | 验证振幅、相位、相关性、PSD 等特征计算 |
| 运动检测验证 | 验证人体存在检测算法的灵敏度 |

### 1.3 测试执行上下文

```rust
// 测试入口依赖
use wifi_densepose_signal::{
    CsiData,                                    // CSI 数据结构
    PhaseSanitizer, PhaseSanitizerConfig, UnwrappingMethod,  // 相位处理
    FeatureExtractor, FeatureExtractorConfig,   // 特征提取
    MotionDetector, MotionDetectorConfig,       // 运动检测
    CsiFeatures,                                // 特征集合
};
```

---

## 二、功能点目的

### 2.1 测试函数清单

| 测试函数 | 行号 | 目的 | 验证指标 |
|----------|------|------|----------|
| `validate_phase_unwrapping_correctness` | 16-54 | 验证相位解卷绕算法正确性 | 最大误差 < 0.1 rad |
| `validate_amplitude_rms` | 57-85 | 验证振幅 RMS 计算 | 恒定信号 RMS = 常数值 |
| `validate_doppler_calculation` | 88-133 | 验证多普勒频移计算 | 测量值与理论值误差 < 1Hz |
| `validate_spectral_analysis` | 136-168 | 验证 FFT 频谱分析 | 峰值频率、总功率、质心 |
| `validate_complex_conversion` | 171-213 | 验证复数转换 | 振幅/相位 ↔ 复数 双向转换精度 < 1e-10 |
| `validate_motion_detection_sensitivity` | 216-242 | 验证运动检测灵敏度 | 运动分数、置信度有效性 |
| `validate_correlation_features` | 245-273 | 验证天线间相关性 | 相同信号相关性 > 0.9 |
| `validate_phase_coherence` | 276-303 | 验证相位相干性 | 相干相位相干性 > 0.5 |
| `validate_feature_extraction_complete` | 306-326 | 验证特征提取完整性 | 所有字段有限且有效 |
| `validate_dynamic_range` | 329-358 | 验证动态范围计算 | 测量值与期望值误差 < 0.01 |

### 2.2 辅助函数

| 辅助函数 | 行号 | 用途 |
|----------|------|------|
| `create_test_csi` | 362-378 | 生成测试 CSI 数据 (4天线 x 64子载波) |
| `create_static_features` | 380-389 | 生成静态特征（用于基线） |
| `create_motion_features` | 391-407 | 生成运动特征（带变化量） |

---

## 三、具体技术实现

### 3.1 相位解卷绕验证

**数学原理**: 将包裹在 `[-π, π)` 范围内的相位恢复为连续无跳变的真实相位。

```rust
// 测试代码核心逻辑 (L16-54)
let expected_unwrapped: Vec<f64> = (0..n)
    .map(|i| (i as f64 / (n - 1) as f64) * 4.0 * PI)  // 0 到 4π 线性递增
    .collect();

// 包裹到 [-π, π)
let wrapped = ((val + PI) % (2.0 * PI)) - PI;

// 使用 Standard 方法解卷绕
let config = PhaseSanitizerConfig::builder()
    .unwrapping_method(UnwrappingMethod::Standard)
    .build();
let sanitizer = PhaseSanitizer::new(config).unwrap();
let unwrapped = sanitizer.unwrap_phase(&wrapped_phase).unwrap();
```

**关键实现** (`src/phase_sanitizer.rs` L419-442):
```rust
fn unwrap_1d(data: &mut [f64]) {
    let mut correction = 0.0;
    let mut prev_wrapped = data[0];
    for i in 1..data.len() {
        let diff = data[i] - prev_wrapped;
        if diff > PI { correction -= 2.0 * PI; }
        else if diff < -PI { correction += 2.0 * PI; }
        data[i] = data[i] + correction;
        prev_wrapped = data[i] - correction;  // 保存原始包裹值
    }
}
```

### 3.2 多普勒频移验证

**物理模型**: 
- 目标速度: 1 m/s
- WiFi 频率: 5 GHz
- 光速: 3×10⁸ m/s
- 理论多普勒频移: `2 * v * f / c ≈ 33.3 Hz`

```rust
// 测试代码 (L88-133)
let expected_doppler = 2.0 * velocity * freq / c;  // ≈ 33.3 Hz

// 生成带多普勒相位的模拟数据
let doppler_phase = 2.0 * PI * expected_doppler * (t as f64 / sample_rate);

// 从相位差估算频率
let avg_diff = diff.iter().sum::<f64>() / (4 * subcarriers) as f64;
let freq_estimate = avg_diff * sample_rate / (2.0 * PI);
```

### 3.3 振幅 RMS 验证

**数学定义**: `RMS = sqrt(mean(x²))`

```rust
// 恒定振幅信号 RMS 应等于该常数
let amplitude_value = 2.0;
let amplitude = Array2::from_elem((4, n), amplitude_value);

// 验证
assert!((features.rms - amplitude_value).abs() < 0.01);
assert!((features.peak - amplitude_value).abs() < 0.01);
assert!(features.dynamic_range.abs() < 0.01);  // 恒定信号动态范围为0
```

**实现** (`src/features.rs` L58-64):
```rust
let flat: Vec<f64> = amplitude.iter().copied().collect();
let peak = flat.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
let min_val = flat.iter().cloned().fold(f64::INFINITY, f64::min);
let dynamic_range = peak - min_val;
let rms = (flat.iter().map(|x| x * x).sum::<f64>() / flat.len() as f64).sqrt();
```

### 3.4 复数转换验证

**转换公式**: `z = amplitude * e^(j*phase)`

```rust
// 正向转换 (src/csi_processor.rs L185-191)
pub fn to_complex(&self) -> Array2<Complex64> {
    let mut complex = Array2::zeros(self.amplitude.dim());
    for ((i, j), amp) in self.amplitude.indexed_iter() {
        let phase = self.phase[[i, j]];
        complex[[i, j]] = Complex64::from_polar(*amp, phase);
    }
    complex
}

// 反向验证
let recovered_amp = z.norm();      // |z|
let recovered_phase = z.arg();      // arg(z)
assert!(amp_error < 1e-10);
assert!(phase_error < 1e-10);
```

### 3.5 特征提取完整性验证

**验证数据结构** (`src/features.rs` L536-559):
```rust
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,      // RMS, Peak, Dynamic Range
    pub phase: PhaseFeatures,              // Coherence, Difference, Variance
    pub correlation: CorrelationFeatures,  // Matrix, Mean, Max
    pub doppler: Option<DopplerFeatures>,  // Shifts, Peak Frequency
    pub psd: PowerSpectralDensity,         // Power, Centroid, Bandwidth
    pub timestamp: DateTime<Utc>,
    pub metadata: FeatureMetadata,
}
```

**验证逻辑**:
```rust
assert!(features.amplitude.rms.is_finite());
assert!(features.amplitude.peak.is_finite());
assert!(features.phase.coherence.is_finite());
assert!(features.correlation.mean_correlation.is_finite());
assert!(features.psd.total_power.is_finite());
```

### 3.6 运动检测验证

**运动分数计算** (`src/motion.rs` L31-55):
```rust
impl MotionScore {
    pub fn new(variance: f64, correlation: f64, phase: f64, doppler: Option<f64>) -> Self {
        let total = if let Some(d) = doppler {
            0.3 * variance + 0.2 * correlation + 0.2 * phase + 0.3 * d
        } else {
            0.4 * variance + 0.3 * correlation + 0.3 * phase
        };
        Self {
            total: total.clamp(0.0, 1.0),
            variance_component: variance,
            correlation_component: correlation,
            phase_component: phase,
            doppler_component: doppler,
        }
    }
}
```

**测试流程**:
1. 建立基线：连续输入静态特征 (L228-230)
2. 输入运动特征：带变化量的振幅模式 (L233-234)
3. 验证输出：运动分数和置信度有效 (L240-241)

---

## 四、关键代码路径与文件引用

### 4.1 测试文件结构

```
wifi-densepose-signal/
├── tests/
│   └── validation_test.rs          # 本研究目标文件 (407行)
├── benches/
│   └── signal_bench.rs             # 性能基准测试 (208行)
├── src/
│   ├── lib.rs                      # 库入口，类型重导出 (117行)
│   ├── csi_processor.rs            # CSI 数据处理 (789行)
│   ├── phase_sanitizer.rs          # 相位清洗 (900行)
│   ├── features.rs                 # 特征提取 (877行)
│   ├── motion.rs                   # 运动检测 (834行)
│   ├── bvp.rs                      # 呼吸/心跳检测 (12246行)
│   ├── csi_ratio.rs                # CSI 比率处理 (6838行)
│   ├── fresnel.rs                  # 菲涅尔区模型 (26300行)
│   ├── hampel.rs                   # Hampel 滤波器 (7355行)
│   ├── hardware_norm.rs            # 硬件归一化 (14641行)
│   ├── spectrogram.rs              # 时频分析 (11321行)
│   ├── subcarrier_selection.rs     # 子载波选择 (12956行)
│   └── ruvsense/                   # RuvSense 集成模块
├── Cargo.toml                      # 包配置
└── README.md                       # 文档
```

### 4.2 关键依赖关系

```
validation_test.rs
    ├── wifi-densepose-signal (crate)
    │   ├── CsiData ← csi_processor.rs
    │   ├── PhaseSanitizer, UnwrappingMethod ← phase_sanitizer.rs
    │   ├── FeatureExtractor, CsiFeatures ← features.rs
    │   └── MotionDetector ← motion.rs
    └── ndarray (外部依赖)
```

### 4.3 核心类型定义路径

| 类型 | 定义位置 | 说明 |
|------|----------|------|
| `CsiData` | `src/csi_processor.rs` L39-68 | CSI 数据结构 |
| `CsiDataBuilder` | `src/csi_processor.rs` L88-176 | 构建器模式 |
| `PhaseSanitizer` | `src/phase_sanitizer.rs` L240-254 | 相位清洗器 |
| `PhaseSanitizerConfig` | `src/phase_sanitizer.rs` L66-106 | 配置结构 |
| `UnwrappingMethod` | `src/phase_sanitizer.rs` L44-57 | 解卷绕方法枚举 |
| `FeatureExtractor` | `src/features.rs` L608-700 | 特征提取器 |
| `CsiFeatures` | `src/features.rs` L537-559 | 特征集合 |
| `MotionDetector` | `src/motion.rs` L260-591 | 运动检测器 |
| `MotionScore` | `src/motion.rs` L12-61 | 运动分数 |

---

## 五、依赖与外部交互

### 5.1 Cargo.toml 依赖配置

```toml
[dependencies]
# Core utilities
thiserror.workspace = true
serde = { workspace = true }
serde_json.workspace = true
chrono = { version = "0.4", features = ["serde"] }

# Signal processing
ndarray = { workspace = true }
ndarray-linalg = { workspace = true, optional = true }
rustfft.workspace = true
num-complex.workspace = true
num-traits.workspace = true

# Graph algorithms
ruvector-mincut = { workspace = true }
ruvector-attn-mincut = { workspace = true }

# Attention and solver integrations
ruvector-attention = { workspace = true }
ruvector-solver = { workspace = true }

# Midstreamer integrations
midstreamer-temporal-compare = { workspace = true }
midstreamer-attractor = { workspace = true }

# Internal
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }

[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
proptest.workspace = true
```

### 5.2 外部 crate 用途

| Crate | 用途 |
|-------|------|
| `ndarray` | N 维数组操作，CSI 数据存储 |
| `rustfft` | FFT 变换，用于 PSD 和多普勒计算 |
| `num-complex` | 复数运算 |
| `chrono` | 时间戳处理 |
| `serde` | 序列化/反序列化 |
| `criterion` | 基准测试框架 |
| `proptest` | 属性测试 (未在 validation_test.rs 中使用) |

### 5.3 内部 crate 依赖

**wifi-densepose-core** (`../wifi-densepose-core`):
- 提供基础类型：`CsiFrame`, `ProcessedSignal`, `PoseEstimate`
- 核心常量：`MAX_KEYPOINTS`, `MAX_SUBCARRIERS`
- 置信度类型：`Confidence`

---

## 六、风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖率风险

| 风险点 | 说明 | 严重程度 |
|--------|------|----------|
| 仅验证理想数据 | 测试使用模拟的干净数据，未覆盖真实噪声环境 | 中 |
| 单一天线配置 | 主要测试 4×64 配置，未覆盖其他 MIMO 配置 | 低 |
| 缺少边界测试 | 未测试空数据、NaN、Inf 等边界情况 | 中 |
| 硬编码阈值 | 误差阈值 (0.1, 1e-10 等) 缺乏理论依据 | 低 |

#### 6.1.2 算法风险

```rust
// phase_sanitizer.rs L600-631 - 噪声滤波的最小长度检查
let min_filter_length = 18;
if ncols < min_filter_length {
    return Ok(phase_data.clone());  // 静默跳过
}
```
**风险**: 当子载波数 < 18 时，滤波器静默跳过，可能导致未预期的行为。

#### 6.1.3 数值稳定性

```rust
// features.rs L186-187
let std_prod = (var_i * var_k).sqrt();
if std_prod > 1e-10 {  // 硬编码阈值
    coherence_sum += cov / std_prod;
}
```
**风险**: 1e-10 阈值在极端数据条件下可能不足。

### 6.2 边界条件

| 边界 | 当前处理 | 建议 |
|------|----------|------|
| 空数组 | 返回错误 | 良好 |
| 单个子载波 | 可能 panic | 需添加保护 |
| 极大值 (>1e308) | 未处理 | 需溢出检查 |
| 相位范围外 | 返回错误 | 良好 |

### 6.3 改进建议

#### 6.3.1 测试增强

```rust
// 建议添加的测试
#[test]
fn validate_with_noisy_data() {
    // 添加高斯噪声的真实模拟数据
}

#[test]
fn validate_boundary_conditions() {
    // 测试空数据、单元素、极大/极小值
}

#[test]
fn validate_different_antenna_configs() {
    // 测试 1x3, 2x2, 3x3, 8x8 等配置
}
```

#### 6.3.2 算法改进

1. **自适应阈值**: 当前使用固定阈值，建议基于数据分布动态调整
   ```rust
   // 建议
   let threshold = calculate_adaptive_threshold(&data, confidence_level);
   ```

2. **数值稳定性**: 使用更鲁棒的统计方法
   ```rust
   // 使用 Welford 算法计算方差，避免数值溢出
   ```

3. **配置验证**: 添加更多运行时检查
   ```rust
   impl FeatureExtractorConfig {
       pub fn validate(&self) -> Result<(), String> {
           if self.fft_size < self.min_doppler_history {
               return Err("FFT size must be >= min_doppler_history".into());
           }
           Ok(())
       }
   }
   ```

#### 6.3.3 文档改进

1. 添加测试数据生成原理说明
2. 明确误差阈值的理论依据
3. 添加失败测试的诊断指南

### 6.4 性能考虑

当前测试未涉及性能验证。建议添加：

```rust
#[test]
fn validate_processing_time() {
    let start = Instant::now();
    // ... 处理大量数据
    assert!(start.elapsed() < Duration::from_millis(100));
}
```

---

## 七、总结

`validation_test.rs` 是 WiFi-DensePose 信号处理 crate 的核心验证测试文件，通过 10 个测试函数验证了：

1. **相位处理**: 解卷绕算法正确性
2. **振幅特征**: RMS、峰值、动态范围
3. **频域分析**: 多普勒频移、功率谱密度
4. **数据转换**: 振幅/相位 ↔ 复数
5. **运动检测**: 灵敏度、置信度
6. **特征完整性**: 所有字段有效性

测试采用 Builder 模式构建配置，使用 `ndarray` 处理多维数组，依赖 `rustfft` 进行频域分析。整体架构清晰，但需增强边界测试和噪声环境下的验证。

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
