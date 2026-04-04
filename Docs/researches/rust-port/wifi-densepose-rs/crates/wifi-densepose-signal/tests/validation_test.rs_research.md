# validation_test.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`validation_test.rs` 是 `wifi-densepose-signal` crate 的集成测试文件，位于测试目录 `tests/` 下。该文件承担**算法正确性验证**的核心职责，通过对比数学预期结果与实际实现输出，确保信号处理算法的数值准确性。

### 1.2 测试目标范围
该测试文件覆盖以下关键信号处理算法的验证：

| 测试函数 | 验证目标 | 数学基准 |
|---------|---------|---------|
| `validate_phase_unwrapping_correctness` | 相位解卷绕算法 | 线性递增相位 0→4π |
| `validate_amplitude_rms` | 幅度 RMS 计算 | 恒定信号 RMS = 常数 |
| `validate_doppler_calculation` | 多普勒频移估计 | f_d = 2vf/c |
| `validate_spectral_analysis` | 频谱分析 (PSD) | 已知频率成分检测 |
| `validate_complex_conversion` | 复数转换 | \|z\| = amp, arg(z) = phase |
| `validate_motion_detection_sensitivity` | 运动检测灵敏度 | 阈值行为验证 |
| `validate_correlation_features` | 天线间相关性 | 完全相关信号 → 相关系数≈1 |
| `validate_phase_coherence` | 相位相干性 | 相干相位 → 高相干值 |
| `validate_feature_extraction_complete` | 特征提取完整性 | 所有字段有限且有效 |
| `validate_dynamic_range` | 动态范围计算 | max - min |

### 1.3 在项目架构中的角色
```
wifi-densepose-rs/
├── crates/wifi-densepose-signal/
│   ├── src/
│   │   ├── lib.rs                 # 库入口，导出公共 API
│   │   ├── phase_sanitizer.rs     # 相位清洗（被测试）
│   │   ├── features.rs            # 特征提取（被测试）
│   │   ├── motion.rs              # 运动检测（被测试）
│   │   └── csi_processor.rs       # CSI 处理器（被测试）
│   └── tests/
│       └── validation_test.rs     # <-- 本研究目标（集成测试）
└── Cargo.toml                     # 工作空间配置
```

该测试文件作为**回归测试防线**，确保以下核心算法的数学正确性：
- 相位解卷绕（Phase Unwrapping）
- 特征提取（Feature Extraction）
- 运动检测（Motion Detection）
- CSI 数据处理（CSI Processing）

---

## 2. 功能点目的

### 2.1 相位解卷绕验证 (`validate_phase_unwrapping_correctness`)

**目的**：验证 `PhaseSanitizer::unwrap_phase` 能够正确恢复被包裹（wrapped）到 `[-π, π)` 范围内的相位值。

**测试策略**：
1. 构造线性递增的真实相位（0 到 4π）
2. 使用模运算将相位包裹到 `[-π, π)`
3. 调用 `PhaseSanitizer` 进行解卷绕
4. 验证相邻采样点之间的差值小于 π（无跳变）
5. 验证最大误差小于 0.1 弧度

**数学基础**：
```
wrapped = ((true_phase + π) % (2π)) - π
unwrapped = unwrap(wrapped)
|unwrapped[i] - unwrapped[i-1]| < π  (连续性约束)
```

### 2.2 幅度 RMS 验证 (`validate_amplitude_rms`)

**目的**：验证 `FeatureExtractor::extract_amplitude` 对恒定幅度信号的 RMS 计算准确。

**测试策略**：
1. 创建恒定幅度值（2.0）的 4×64 CSI 数据
2. 提取幅度特征
3. 验证 RMS = 2.0, Peak = 2.0, Dynamic Range = 0

**数学基础**：
```
RMS = √(Σx²/n) = √(n×2.0²/n) = 2.0
Dynamic Range = max - min = 2.0 - 2.0 = 0
```

### 2.3 多普勒频移验证 (`validate_doppler_calculation`)

**目的**：验证从相位历史估计多普勒频移的物理正确性。

**测试策略**：
1. 模拟 1 m/s 移动目标在 5 GHz WiFi 下的多普勒效应
2. 理论预期：f_d = 2×v×f/c ≈ 33.3 Hz
3. 构造相位序列模拟多普勒引起的相位变化
4. 通过相位差分估计频率并与理论值对比

**物理公式**：
```
f_doppler = 2 × v × f_carrier / c
          = 2 × 1.0 m/s × 5×10⁹ Hz / 3×10⁸ m/s
          ≈ 33.3 Hz
```

### 2.4 频谱分析验证 (`validate_spectral_analysis`)

**目的**：验证 FFT -based PSD（功率谱密度）计算能够检测已知频率成分。

**测试策略**：
1. 构造包含 50 Hz 正弦分量的幅度信号
2. 提取 PSD 特征
3. 验证总功率为正，频谱质心合理

### 2.5 复数转换验证 (`validate_complex_conversion`)

**目的**：验证 `CsiData::to_complex` 正确执行极坐标到复数的转换。

**测试策略**：
1. 构造已知的幅度和相位矩阵
2. 调用 `to_complex()` 转换为复数
3. 验证 `norm()` 恢复原始幅度，`arg()` 恢复原始相位
4. 误差容限：1e-10

### 2.6 运动检测灵敏度验证 (`validate_motion_detection_sensitivity`)

**目的**：验证 `MotionDetector` 的阈值行为和置信度计算。

**测试策略**：
1. 配置检测器（threshold=0.1, history_size=5）
2. 先输入静态特征建立基线
3. 输入运动特征（variation=0.5）
4. 验证返回有效的分数和置信度

### 2.7 相关性特征验证 (`validate_correlation_features`)

**目的**：验证天线间相关性计算对完全相关信号返回高相关系数。

**测试策略**：
1. 构造 4 个天线接收完全相同信号模式的数据
2. 提取相关性特征
3. 验证平均相关系数 > 0.9

### 2.8 相位相干性验证 (`validate_phase_coherence`)

**目的**：验证 `PhaseFeatures::coherence` 对相干相位模式返回高相干值。

**测试策略**：
1. 构造所有天线具有相同线性相位模式的数据
2. 提取相位特征
3. 验证相干性 > 0.5

### 2.9 特征提取完整性验证 (`validate_feature_extraction_complete`)

**目的**：验证 `FeatureExtractor::extract` 返回的所有字段均为有限值且已填充。

**验证字段**：
- `amplitude.rms`, `amplitude.peak` - 有限
- `phase.coherence` - 有限
- `correlation.mean_correlation` - 有限
- `psd.total_power` - 有限

### 2.10 动态范围验证 (`validate_dynamic_range`)

**目的**：验证动态范围计算等于 max - min。

**测试策略**：
1. 构造线性变化的幅度（0.5 到 2.5）
2. 预期动态范围 = 2.0
3. 验证提取值与预期误差 < 0.01

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 测试执行流程
```
┌─────────────────────────────────────────────────────────────┐
│  validation_test.rs 执行流程                                │
├─────────────────────────────────────────────────────────────┤
│  1. 构造测试数据 (ndarray::Array2)                          │
│     ├── 使用 Array2::zeros() 或 from_elem() 初始化          │
│     ├── 填充已知数学模式的值                                 │
│     └── 使用 CsiData::builder() 构建 CSI 数据               │
│                                                             │
│  2. 配置被测组件                                             │
│     ├── PhaseSanitizerConfig::builder()                     │
│     ├── FeatureExtractorConfig::default()                   │
│     └── MotionDetectorConfig::builder()                     │
│                                                             │
│  3. 执行被测操作                                             │
│     ├── sanitizer.unwrap_phase()                            │
│     ├── extractor.extract*()                                │
│     └── detector.analyze_motion()                           │
│                                                             │
│  4. 验证结果                                                 │
│     ├── assert!() 宏进行布尔断言                             │
│     ├── 数值误差容限比较 (< 0.01, < 0.1, < 1e-10)           │
│     └── println!() 输出诊断信息                              │
└─────────────────────────────────────────────────────────────┘
```

#### 3.1.2 相位解卷绕算法实现
```rust
// phase_sanitizer.rs:420-442
fn unwrap_1d(data: &mut [f64]) {
    let mut correction = 0.0;
    let mut prev_wrapped = data[0];

    for i in 1..data.len() {
        let current_wrapped = data[i];
        let diff = current_wrapped - prev_wrapped;

        if diff > PI {
            correction -= 2.0 * PI;  // 向下跳变，加 2π 修正
        } else if diff < -PI {
            correction += 2.0 * PI;  // 向上跳变，减 2π 修正
        }

        data[i] = current_wrapped + correction;
        prev_wrapped = current_wrapped;
    }
}
```

**算法原理**：
- 检测相邻采样点间的差值是否超过 π
- 若差值 > π，说明发生 -2π 跳变，需加 2π 修正
- 若差值 < -π，说明发生 +2π 跳变，需减 2π 修正
- 累积修正量应用于后续所有采样点

#### 3.1.3 特征提取流程
```rust
// features.rs:630-653
pub fn extract(&self, csi_data: &CsiData) -> CsiFeatures {
    let amplitude = AmplitudeFeatures::from_csi_data(csi_data);      // 幅度特征
    let phase = PhaseFeatures::from_csi_data(csi_data);              // 相位特征
    let correlation = CorrelationFeatures::from_csi_data(csi_data);  // 相关性特征
    let psd = PowerSpectralDensity::from_csi_data(csi_data, self.config.fft_size);  // PSD

    CsiFeatures {
        amplitude,
        phase,
        correlation,
        doppler: None,  // 单帧数据无法计算多普勒
        psd,
        timestamp: Utc::now(),
        metadata: FeatureMetadata { ... },
    }
}
```

### 3.2 数据结构

#### 3.2.1 CsiData - 核心数据结构
```rust
// csi_processor.rs:39-68
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiData {
    pub timestamp: DateTime<Utc>,           // UTC 时间戳
    pub amplitude: Array2<f64>,             // 幅度 (antennas × subcarriers)
    pub phase: Array2<f64>,                 // 相位 (antennas × subcarriers)
    pub frequency: f64,                     // 中心频率 (Hz)
    pub bandwidth: f64,                     // 带宽 (Hz)
    pub num_subcarriers: usize,             // 子载波数量
    pub num_antennas: usize,                // 天线数量
    pub snr: f64,                           // 信噪比 (dB)
    pub metadata: CsiMetadata,              // 元数据
}
```

#### 3.2.2 CsiFeatures - 特征集合
```rust
// features.rs:537-559
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,       // 幅度统计特征
    pub phase: PhaseFeatures,               // 相位特征
    pub correlation: CorrelationFeatures,   // 天线间相关性
    pub doppler: Option<DopplerFeatures>,   // 多普勒特征 (需时序数据)
    pub psd: PowerSpectralDensity,          // 功率谱密度
    pub timestamp: DateTime<Utc>,
    pub metadata: FeatureMetadata,
}
```

#### 3.2.3 幅度特征结构
```rust
// features.rs:14-30
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AmplitudeFeatures {
    pub mean: Array1<f64>,          // 每子载波跨天线平均
    pub variance: Array1<f64>,      // 每子载波跨天线方差
    pub peak: f64,                  // 全局峰值
    pub rms: f64,                   // 全局 RMS
    pub dynamic_range: f64,         // 动态范围 (max - min)
}
```

#### 3.2.4 运动分析结果
```rust
// motion.rs:64-83
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MotionAnalysis {
    pub score: MotionScore,             // 运动分数
    pub temporal_variance: f64,         // 时序方差
    pub spatial_variance: f64,          // 空间方差
    pub estimated_velocity: f64,        // 估计速度
    pub motion_direction: Option<f64>,  // 运动方向 (弧度)
    pub confidence: f64,                // 置信度
}
```

### 3.3 核心算法协议

#### 3.3.1 相位解卷绕协议
支持四种解卷绕方法：
```rust
// phase_sanitizer.rs:44-57
pub enum UnwrappingMethod {
    Standard,       // 标准 1D 解卷绕（numpy 风格）
    Custom,         // 自定义容差解卷绕 (0.9π)
    Itoh,           // Itoh 2D 解卷绕（先行后列）
    QualityGuided,  // 质量引导解卷绕
}
```

#### 3.3.2 运动评分算法
```rust
// motion.rs:38-55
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

#### 3.3.3 PSD 计算协议
```rust
// features.rs:444-462
pub fn from_csi_data(csi_data: &CsiData, fft_size: usize) -> Self {
    // 1. 展平幅度数据
    let flat: Vec<f64> = amplitude.iter().copied().collect();
    
    // 2. 构造复数输入（零虚部）
    let mut input: Vec<Complex64> = flat.iter()
        .map(|&x| Complex64::new(x, 0.0))
        .collect();
    
    // 3. 执行 FFT
    let mut fft_planner = FftPlanner::new();
    let fft = fft_planner.plan_fft_forward(fft_size);
    fft.process(&mut input);
    
    // 4. 计算功率谱
    for (i, val) in input.iter().enumerate() {
        psd[i] = val.norm_sqr() / fft_size as f64;
    }
    
    // 5. 计算统计量（总功率、峰值频率、质心、带宽）
    ...
}
```

### 3.4 测试辅助函数

```rust
// validation_test.rs:362-407

/// 创建测试 CSI 数据（正弦模式）
fn create_test_csi(antennas: usize, subcarriers: usize) -> CsiData {
    let mut amplitude = Array2::zeros((antennas, subcarriers));
    let mut phase = Array2::zeros((antennas, subcarriers));

    for i in 0..antennas {
        for j in 0..subcarriers {
            amplitude[[i, j]] = 1.0 + 0.2 * ((j as f64 * 0.1).sin());
            phase[[i, j]] = (j as f64 / subcarriers as f64) * PI;
        }
    }

    CsiData::builder()
        .amplitude(amplitude)
        .phase(phase)
        .build()
        .unwrap()
}

/// 创建静态特征（恒定信号）
fn create_static_features() -> CsiFeatures {
    let csi = CsiData::builder()
        .amplitude(Array2::from_elem((4, 64), 1.0))
        .phase(Array2::zeros((4, 64)))
        .build()
        .unwrap();
    FeatureExtractor::default_config().extract(&csi)
}

/// 创建运动特征（变化信号）
fn create_motion_features(variation: f64) -> CsiFeatures {
    let mut amplitude = Array2::zeros((4, 64));
    for i in 0..4 {
        for j in 0..64 {
            amplitude[[i, j]] = 1.0 + variation * ((i * 7 + j * 13) as f64 * 0.5).sin();
        }
    }
    // ...
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 被测代码路径映射

| 测试函数 | 被测代码路径 | 关键实现文件 |
|---------|-------------|-------------|
| `validate_phase_unwrapping_correctness` | `PhaseSanitizer::unwrap_phase` | `src/phase_sanitizer.rs:285-314` |
| `validate_amplitude_rms` | `FeatureExtractor::extract_amplitude` | `src/features.rs:670-672` |
| `validate_doppler_calculation` | 相位差分频率估计 | 测试内联实现 |
| `validate_spectral_analysis` | `FeatureExtractor::extract_psd` | `src/features.rs:685-687` |
| `validate_complex_conversion` | `CsiData::to_complex` | `src/csi_processor.rs:185-192` |
| `validate_motion_detection_sensitivity` | `MotionDetector::analyze_motion` | `src/motion.rs:294-344` |
| `validate_correlation_features` | `FeatureExtractor::extract_correlation` | `src/features.rs:680-682` |
| `validate_phase_coherence` | `FeatureExtractor::extract_phase` | `src/features.rs:675-677` |
| `validate_feature_extraction_complete` | `FeatureExtractor::extract` | `src/features.rs:630-653` |
| `validate_dynamic_range` | `AmplitudeFeatures::from_csi_data` | `src/features.rs:34-73` |

### 4.2 核心算法实现文件

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/
├── lib.rs                    # 库入口，模块导出
├── csi_processor.rs          # CSI 数据结构与处理器
│   ├── CsiData               # 核心数据结构
│   ├── CsiDataBuilder        # 构建器模式
│   ├── CsiPreprocessor       # 预处理（去噪、加窗、归一化）
│   └── CsiProcessor          # 主处理器
├── phase_sanitizer.rs        # 相位清洗
│   ├── PhaseSanitizer        # 主清洗器
│   ├── unwrap_phase          # 解卷绕分发
│   ├── unwrap_standard       # 标准解卷绕
│   ├── unwrap_itoh           # Itoh 2D 解卷绕
│   ├── remove_outliers       # 异常值移除
│   └── smooth_phase          # 平滑滤波
├── features.rs               # 特征提取
│   ├── FeatureExtractor      # 主提取器
│   ├── AmplitudeFeatures     # 幅度特征
│   ├── PhaseFeatures         # 相位特征
│   ├── CorrelationFeatures   # 相关性特征
│   ├── DopplerFeatures       # 多普勒特征
│   └── PowerSpectralDensity  # PSD 特征
└── motion.rs                 # 运动检测
    ├── MotionDetector        # 检测器
    ├── MotionScore           # 运动分数
    ├── MotionAnalysis        # 运动分析
    └── HumanDetectionResult  # 检测结果
```

### 4.3 配置与构建设置

**Cargo.toml 关键配置** (`crates/wifi-densepose-signal/Cargo.toml`):
```toml
[features]
default = ["eigenvalue"]
eigenvalue = ["ndarray-linalg"]  # 特征值人计数（需 BLAS）

[dependencies]
ndarray = { workspace = true }           # 多维数组
rustfft = { workspace = true }           # FFT 实现
num-complex = { workspace = true }       # 复数运算
chrono = { version = "0.4", features = ["serde"] }  # 时间戳
serde = { workspace = true }             # 序列化
thiserror = { workspace = true }         # 错误处理
```

**工作空间依赖** (`rust-port/wifi-densepose-rs/Cargo.toml`):
```toml
[workspace.dependencies]
ndarray = { version = "0.15", features = ["serde"] }
ndarray-linalg = { version = "0.16", features = ["openblas-static"] }
rustfft = "6.1"
num-complex = "0.4"
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `ndarray` | 0.15 | 多维数组操作，CSI 数据存储 |
| `rustfft` | 6.1 | FFT 实现，用于 PSD 和多普勒计算 |
| `num-complex` | 0.4 | 复数类型 `Complex64` |
| `chrono` | 0.4 | UTC 时间戳处理 |
| `serde` | 1.0 | 数据结构序列化/反序列化 |
| `thiserror` | 1.0 | 错误类型定义 |

### 5.2 内部 Crate 依赖

```
wifi-densepose-signal
└── wifi-densepose-core (path: ../wifi-densepose-core)
    └── 共享核心类型和错误定义
```

### 5.3 测试依赖

```toml
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }  # 基准测试
proptest = { workspace = true }    # 属性测试
```

### 5.4 无外部系统交互

该测试文件为**纯单元/集成测试**，不涉及：
- 文件系统 I/O
- 网络通信
- 硬件设备访问
- 数据库交互
- 外部进程调用

所有测试数据均在内存中构造，使用 `ndarray::Array2` 存储。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖盲区

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| 异常输入处理 | 中 | 测试未覆盖空数组、NaN、Inf 等异常输入 |
| 大规模数据 | 低 | 测试数据规模固定为 4×64，未测试更大规模 |
| 并发安全 | 低 | `PhaseSanitizer` 和 `MotionDetector` 未测试并发访问 |
| 时序依赖 | 中 | 多普勒测试依赖相位历史，但未测试边界条件 |

#### 6.1.2 数值精度风险

```rust
// 当前误差容限设置
assert!(max_error < 0.1, "...");           // 相位解卷绕
assert!((features.rms - amplitude_value).abs() < 0.01, "...");  // RMS
assert!((avg_doppler - expected_doppler).abs() < 1.0, "...");   // 多普勒
```

- 多普勒容限 1.0 Hz 可能过于宽松（相对于 33.3 Hz 预期值约 3% 误差）
- 未考虑浮点累积误差对大规模数据的影响

#### 6.1.3 硬编码参数风险

```rust
// 测试中的硬编码值
let sample_rate = 1000.0;  // 1 kHz
let freq = 5.0e9;          // 5 GHz
let c = 3.0e8;             // 光速
```

这些参数与实际硬件配置可能不匹配，测试通过不代表实际场景正确。

### 6.2 边界条件

#### 6.2.1 已处理的边界

| 边界条件 | 处理方式 |
|---------|---------|
| 空数据 | `phase_sanitizer.rs:286-290` 返回错误 |
| 单元素数组 | `unwrap_1d:421-423` 提前返回 |
| 奇偶窗口大小 | `smooth_phase:580-583` 强制转奇数 |

#### 6.2.2 未测试的边界

- `subcarriers = 0` 或 `antennas = 0`
- 相位值恰好等于 π 或 -π
- FFT 大小不是 2 的幂次
- 历史数据长度为 1（多普勒计算）

### 6.3 改进建议

#### 6.3.1 测试增强

```rust
// 建议添加的测试用例

/// 测试异常输入处理
#[test]
fn test_empty_csi_data() {
    let empty = Array2::<f64>::zeros((0, 0));
    let result = CsiData::builder()
        .amplitude(empty.clone())
        .phase(empty)
        .build();
    assert!(result.is_err());
}

/// 测试 NaN/Inf 处理
#[test]
fn test_nan_handling() {
    let mut amp = Array2::from_elem((4, 64), 1.0);
    amp[[0, 0]] = f64::NAN;
    // 验证组件返回错误或有定义行为
}

/// 参数化测试不同数据规模
#[test_case(2, 32)]
#[test_case(4, 64)]
#[test_case(8, 128)]
#[test_case(16, 256)]
fn test_scale_invariance(antennas: usize, subcarriers: usize) {
    let csi = create_test_csi(antennas, subcarriers);
    let extractor = FeatureExtractor::default_config();
    let features = extractor.extract(&csi);
    assert!(features.amplitude.rms.is_finite());
}
```

#### 6.3.2 精度改进

```rust
// 使用相对误差而非绝对误差
fn assert_relative_eq(actual: f64, expected: f64, epsilon: f64) {
    let rel_error = (actual - expected).abs() / expected.abs();
    assert!(rel_error < epsilon, "Relative error {} exceeds {}", rel_error, epsilon);
}

// 多普勒测试使用相对容限
assert_relative_eq(avg_doppler, expected_doppler, 0.05);  // 5% 相对误差
```

#### 6.3.3 性能基准

当前基准测试位于 `benches/signal_bench.rs`，建议：

```rust
// 添加验证测试的性能监控
#[test]
fn test_phase_unwrap_performance() {
    let start = Instant::now();
    for _ in 0..1000 {
        validate_phase_unwrapping_correctness();
    }
    let elapsed = start.elapsed();
    assert!(elapsed < Duration::from_secs(1), "Performance regression detected");
}
```

#### 6.3.4 文档与注释

建议为测试添加更详细的文档：

```rust
/// Validate phase unwrapping against known mathematical result
/// 
/// # Mathematical Basis
/// Phase wrapping occurs because phase is measured modulo 2π. When the true
/// phase exceeds π or falls below -π, it wraps around. This test verifies
/// that the unwrapping algorithm correctly reconstructs the original linear
/// phase from wrapped measurements.
/// 
/// # Test Data
/// - True phase: linear ramp from 0 to 4π
/// - Wrapped phase: ((true + π) % 2π) - π
/// 
/// # Expected Behavior
/// - Adjacent sample differences should be < π (no discontinuities)
/// - Maximum reconstruction error < 0.1 radians
#[test]
fn validate_phase_unwrapping_correctness() { ... }
```

### 6.4 架构建议

#### 6.4.1 测试组织

建议将测试按功能域拆分：

```
tests/
├── validation/
│   ├── phase_tests.rs      # 相位相关测试
│   ├── feature_tests.rs    # 特征提取测试
│   ├── motion_tests.rs     # 运动检测测试
│   └── mod.rs              # 共享辅助函数
└── validation_test.rs      # 保留为入口或删除
```

#### 6.4.2 属性测试集成

利用已配置的 `proptest` 进行模糊测试：

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn proptest_phase_unwrap_invertible(
        phases in prop::collection::vec(-PI..PI, 64..256)
    ) {
        let phase_arr = Array2::from_shape_vec((1, phases.len()), phases).unwrap();
        let config = PhaseSanitizerConfig::default();
        let sanitizer = PhaseSanitizer::new(config).unwrap();
        
        let unwrapped = sanitizer.unwrap_phase(&phase_arr).unwrap();
        
        // 验证连续性
        for i in 1..unwrapped.ncols() {
            let diff = (unwrapped[[0, i]] - unwrapped[[0, i-1]]).abs();
            prop_assert!(diff < PI * 1.5, "Discontinuity detected");
        }
    }
}
```

---

## 7. 总结

`validation_test.rs` 是 `wifi-densepose-signal` crate 的核心验证测试文件，通过 10 个测试函数覆盖了相位解卷绕、特征提取、运动检测等关键算法的数学正确性。测试采用**已知输入-预期输出**的验证策略，确保实现与数学理论一致。

**关键发现**：
1. 测试设计良好，覆盖了核心算法的典型使用场景
2. 误差容限设置合理，但多普勒测试容限可能过于宽松
3. 缺乏对异常输入和边界条件的系统性测试
4. 辅助函数设计良好，便于构造测试数据

**建议优先级**：
1. [高] 添加异常输入处理测试
2. [中] 引入属性测试（proptest）进行模糊测试
3. [中] 使用相对误差替代绝对误差进行数值比较
4. [低] 拆分测试文件，按功能域组织

---

*研究执行器: kimi (k2p5)*
*研究范围: 代码、配置、测试实现*
*文档版本: 1.0*
