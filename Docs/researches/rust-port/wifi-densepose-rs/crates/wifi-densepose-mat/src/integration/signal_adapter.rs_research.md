# SignalAdapter 深度研究文档

> 文件路径: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/integration/signal_adapter.rs`
> 研究执行器: kimi (k2p5)
> 研究日期: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与架构角色

`SignalAdapter` 是 **WiFi-DensePose MAT (Mass Casualty Assessment Tool)** 系统中 **Integration Layer (Anti-Corruption Layer)** 的核心组件之一。该层负责在以下边界之间进行类型转换和数据适配：

- 上游 `wifi-densepose-signal` crate 的类型 → `wifi-densepose-mat` 领域类型
- 原始 CSI (Channel State Information) 数据 → 生命体征特征
- 信号处理结果 → 呼吸/心跳/运动检测输入

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-mat                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │
│  │  Detection  │    │ Localization│    │     Alerting        │ │
│  │   Context   │    │   Context   │    │     Context         │ │
│  └──────┬──────┘    └──────┬──────┘    └──────────┬──────────┘ │
│         │                  │                      │            │
│         └──────────────────┼──────────────────────┘            │
│                            │                                   │
│                 ┌──────────▼──────────┐                        │
│                 │   Integration Layer │ ← SignalAdapter 所在层 │
│                 │  ┌───────────────┐  │                        │
│                 │  │ SignalAdapter │  │ 生命体征特征提取与转换  │
│                 │  │ NeuralAdapter │  │ 神经网络推理适配       │
│                 │  │HardwareAdapter│  │ 硬件抽象适配           │
│                 │  └───────────────┘  │                        │
│                 └──────────┬──────────┘                        │
│                            │                                   │
│         ┌──────────────────┼──────────────────┐                │
│         ▼                  ▼                  ▼                │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐          │
│  │wifi-densepose│   │wifi-densepose│   │   Hardware   │          │
│  │   -signal   │   │    -nn      │   │   (ESP32,    │          │
│  │             │   │             │   │ Intel 5300)  │          │
│  └─────────────┘   └─────────────┘   └─────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **生命体征特征提取** | 从 CSI 数据缓冲区提取呼吸、心跳、运动相关频域特征 |
| **频带分析** | 使用 FFT 在特定频率范围内（呼吸 0.1-0.5 Hz，心跳 0.8-2.0 Hz）提取峰值频率和功率比 |
| **信号质量评估** | 计算信噪比估计值，评估信号可靠性 |
| **特征到领域对象转换** | 将提取的 `VitalFeatures` 转换为 `BreathingPattern` 领域对象 |
| **呼吸模式分类** | 基于频率和规律性对呼吸类型进行分类（正常、浅表、费力、不规则、濒死） |

### 1.3 使用场景

1. **灾难救援现场扫描**: 从 ESP32/Intel 5300 等硬件接收 CSI 数据流，实时提取生命体征
2. **离线数据分析**: 处理预录制的 CSI 数据文件进行事后分析
3. **ML 增强检测**: 为 `NeuralAdapter` 提供预处理后的特征输入

---

## 2. 功能点目的

### 2.1 VitalFeatures - 生命体征特征结构

```rust
#[derive(Debug, Clone, Default)]
pub struct VitalFeatures {
    pub breathing_features: Vec<f64>,   // 呼吸频带特征 [峰值频率, 峰值功率比, 频带功率比]
    pub heartbeat_features: Vec<f64>,   // 心跳频带特征 [峰值频率, 峰值功率比, 频带功率比]
    pub movement_features: Vec<f64>,    // 运动特征 [方差, 最大变化, 过零率]
    pub signal_quality: f64,            // 整体信号质量 [0.0-1.0]
}
```

**设计目的**:
- 将复杂的 CSI 信号压缩为可解释的低维特征向量
- 作为传统信号处理与机器学习模型之间的通用接口
- 支持序列化/反序列化以便持久化和传输

### 2.2 SignalAdapter - 信号适配器

```rust
pub struct SignalAdapter {
    window_size: usize,     // FFT 窗口大小 (默认 512)
    overlap: f64,           // 窗口重叠比例 (默认 0.5)
    sample_rate: f64,       // 采样率 (默认 1000 Hz)
}
```

**设计目的**:
- 封装信号处理参数，提供可配置的频域分析能力
- 隔离 `rustfft` 等底层 FFT 库的实现细节
- 提供统一错误处理接口 (`AdapterError`)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 输入数据: CsiDataBuffer

```rust
// 位于 detection/pipeline.rs
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,   // 幅度样本序列
    pub phases: Vec<f64>,       // 相位样本序列（解卷绕后）
    pub timestamps: Vec<f64>,   // 时间戳序列
    pub sample_rate: f64,       // 采样率
}
```

**关键约束**:
- `amplitudes.len() >= window_size` (默认 512) 才能进行特征提取
- 幅度用于呼吸检测（胸部运动引起幅度调制）
- 相位用于心跳检测（微小位移引起相位变化）

#### 3.1.2 输出数据: BreathingPattern

```rust
// 位于 domain/vital_signs.rs
pub struct BreathingPattern {
    pub rate_bpm: f32,           // 呼吸频率 (次/分钟)
    pub amplitude: f32,          // 信号幅度
    pub regularity: f32,         // 规律性 [0.0-1.0]
    pub pattern_type: BreathingType, // 呼吸类型分类
}

pub enum BreathingType {
    Normal,     // 正常 (12-20 BPM)
    Shallow,    // 浅表 (< 10 BPM 或微弱)
    Labored,    // 费力 (> 30 BPM)
    Irregular,  // 不规则 (规律性 < 0.4)
    Agonal,     // 濒死 (< 6 BPM 且不规律)
    Apnea,      // 呼吸暂停
}
```

### 3.2 关键处理流程

#### 3.2.1 特征提取流程 (extract_vital_features)

```
┌─────────────────┐
│  CsiDataBuffer  │
│  (amplitudes,   │
│   phases)       │
└────────┬────────┘
         │
         ▼
┌─────────────────────────┐
│ 数据长度检查            │
│ len >= window_size?     │
└────────┬────────────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌────────┐
│ 幅度数据 │ │ 相位数据 │
│(呼吸)   │ │(心跳)   │
└───┬────┘ └───┬────┘
    │          │
    ▼          ▼
┌─────────────────────────┐
│ extract_frequency_band  │
│ - 应用 Hanning 窗       │
│ - FFT 变换              │
│ - 频带功率分析          │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ breathing_features      │
│ [freq, power_ratio,     │
│  band_ratio]            │
└─────────────────────────┘

┌─────────────────────────┐
│ extract_movement_features│
│ - 计算方差              │
│ - 计算最大变化          │
│ - 计算过零率            │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ calculate_signal_quality│
│ - SNR 估计              │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│     VitalFeatures       │
└─────────────────────────┘
```

#### 3.2.2 FFT 频带提取算法 (extract_frequency_band)

```rust
fn extract_frequency_band(
    &self,
    signal: &[f64],
    low_freq: f64,      // 频带下限 (Hz)
    high_freq: f64,     // 频带上限 (Hz)
) -> Result<Vec<f64>, AdapterError> {
    use rustfft::{FftPlanner, num_complex::Complex};

    // 1. 确定 FFT 大小（取 2 的幂）
    let fft_size = n.next_power_of_two();
    
    // 2. 创建 FFT 规划器并获取正向变换
    let mut planner = FftPlanner::new();
    let fft = planner.plan_fft_forward(fft_size);

    // 3. 应用 Hanning 窗并准备复数缓冲区
    let mut buffer: Vec<Complex<f64>> = signal.iter()
        .take(n)
        .enumerate()
        .map(|(i, &x)| {
            // Hanning 窗: 0.5 * (1 - cos(2πi/n))
            let window = 0.5 * (1.0 - (2.0 * PI * i as f64 / n as f64).cos());
            Complex::new(x * window, 0.0)
        })
        .collect();
    buffer.resize(fft_size, Complex::new(0.0, 0.0)); // 零填充

    // 4. 执行 FFT
    fft.process(&mut buffer);

    // 5. 计算频率分辨率并确定频带 bin 范围
    let freq_resolution = self.sample_rate / fft_size as f64;
    let low_bin = (low_freq / freq_resolution).ceil() as usize;
    let high_bin = (high_freq / freq_resolution).floor() as usize;

    // 6. 在频带内寻找峰值
    let mut max_mag = 0.0;
    let mut peak_bin = low_bin;
    for i in low_bin..=high_bin {
        let mag = buffer[i].norm();
        if mag > max_mag {
            max_mag = mag;
            peak_bin = i;
        }
    }

    // 7. 提取特征向量
    // [峰值频率, 峰值功率/总功率, 频带功率/总功率]
    features.push(peak_bin as f64 * freq_resolution);
    features.push(max_mag * max_mag / total_power);
    features.push(band_power / total_power);
}
```

**技术细节**:
- **窗函数**: 使用 Hanning 窗减少频谱泄漏
- **零填充**: 将信号长度补至 2 的幂以优化 FFT 性能
- **频带定义**:
  - 呼吸: 0.1-0.5 Hz (6-30 次/分钟)
  - 心跳: 0.8-2.0 Hz (48-120 次/分钟)

#### 3.2.3 运动特征提取 (extract_movement_features)

```rust
fn extract_movement_features(&self, signal: &[f64]) -> Result<Vec<f64>, AdapterError> {
    // 1. 方差 - 衡量信号波动程度
    let mean = signal.iter().sum::<f64>() / signal.len() as f64;
    let variance = signal.iter()
        .map(|x| (x - mean).powi(2))
        .sum::<f64>() / signal.len() as f64;

    // 2. 最大绝对变化 - 检测突发运动
    let max_change = signal.windows(2)
        .map(|w| (w[1] - w[0]).abs())
        .fold(0.0, f64::max);

    // 3. 过零率 - 检测周期性运动
    let centered: Vec<f64> = signal.iter().map(|x| x - mean).collect();
    let zero_crossings: usize = centered.windows(2)
        .filter(|w| (w[0] >= 0.0) != (w[1] >= 0.0))
        .count();
    let zcr = zero_crossings as f64 / signal.len() as f64;

    Ok(vec![variance, max_change, zcr])
}
```

#### 3.2.4 信号质量评估 (calculate_signal_quality)

```rust
fn calculate_signal_quality(&self, signal: &[f64]) -> f64 {
    // 基于信号统计的 SNR 估计
    let mean = signal.iter().sum::<f64>() / signal.len() as f64;
    let variance = signal.iter()
        .map(|x| (x - mean).powi(2))
        .sum::<f64>() / signal.len() as f64;

    // 方差相对于均值的比例作为 SNR 代理
    let snr_estimate = if mean.abs() > 1e-10 {
        (variance.sqrt() / mean.abs()).min(10.0) / 10.0
    } else {
        0.5
    };

    snr_estimate.clamp(0.0, 1.0)
}
```

#### 3.2.5 呼吸模式分类 (classify_breathing_type)

```rust
fn classify_breathing_type(&self, rate_bpm: f32, regularity: f64) -> BreathingType {
    if rate_bpm < 6.0 {
        if regularity < 0.3 {
            BreathingType::Agonal      // 濒死呼吸: 极慢且不规律
        } else {
            BreathingType::Shallow     // 浅表呼吸: 极慢但规律
        }
    } else if rate_bpm < 10.0 {
        BreathingType::Shallow         // 浅表呼吸: 过慢
    } else if rate_bpm > 30.0 {
        BreathingType::Labored         // 费力呼吸: 过快
    } else if regularity < 0.4 {
        BreathingType::Irregular       // 不规则呼吸
    } else {
        BreathingType::Normal          // 正常呼吸: 12-30 BPM 且规律
    }
}
```

### 3.3 协议与接口

#### 3.3.1 错误处理协议

```rust
// 位于 integration/mod.rs
#[derive(Debug, thiserror::Error)]
pub enum AdapterError {
    #[error("Signal adapter error: {0}")]
    Signal(String),
    #[error("Neural adapter error: {0}")]
    Neural(String),
    #[error("Hardware adapter error: {0}")]
    Hardware(String),
    #[error("Configuration error: {0}")]
    Config(String),
    #[error("Data format error: {0}")]
    DataFormat(String),
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
    #[error("Timeout error: {0}")]
    Timeout(String),
}
```

**SignalAdapter 使用的错误类型**:
- `AdapterError::Signal(String)`: 信号处理错误（如数据不足、FFT 失败）

#### 3.3.2 与 NeuralAdapter 的协作

```rust
// NeuralAdapter 使用 VitalFeatures 作为输入
pub fn classify_breathing(
    &self,
    features: &VitalFeatures,  // 来自 SignalAdapter
) -> Result<Option<BreathingPattern>, AdapterError> {
    if !self.models_loaded {
        return Ok(self.classify_breathing_rules(features)); // 回退到规则
    }
    // 否则运行 ONNX 推理
}
```

**协作流程**:
```
CsiDataBuffer → SignalAdapter::extract_vital_features() → VitalFeatures
                                                       ↓
                                              NeuralAdapter::classify_vitals()
                                                       ↓
                                            BreathingPattern + HeartbeatSignature
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件依赖图

```
signal_adapter.rs
├── 依赖输入
│   ├── super::AdapterError                    [integration/mod.rs:149]
│   ├── crate::domain::{BreathingPattern,      [domain/vital_signs.rs:132]
│   │                BreathingType}             [domain/vital_signs.rs:169]
│   └── crate::detection::CsiDataBuffer        [detection/pipeline.rs:89]
│
├── 外部 crate 依赖
│   └── rustfft::{FftPlanner, num_complex::Complex}  [Cargo.toml:55]
│
├── 被依赖（调用方）
│   ├── integration/mod.rs                     [integration/mod.rs:44] pub use
│   ├── integration/neural_adapter.rs          [neural_adapter.rs:5] VitalFeatures
│   └── lib.rs                                 [lib.rs:123] 公共 API 导出
│
└── 测试模块
    └── mod tests                              [signal_adapter.rs:262]
```

### 4.2 关键代码路径索引

| 功能 | 文件路径 | 行号范围 |
|------|----------|----------|
| `VitalFeatures` 结构定义 | `src/integration/signal_adapter.rs` | 7-18 |
| `SignalAdapter` 结构定义 | `src/integration/signal_adapter.rs` | 20-28 |
| `new()` 构造函数 | `src/integration/signal_adapter.rs` | 30-38 |
| `extract_vital_features()` | `src/integration/signal_adapter.rs` | 45-82 |
| `to_breathing_pattern()` | `src/integration/signal_adapter.rs` | 84-115 |
| `extract_frequency_band()` | `src/integration/signal_adapter.rs` | 117-185 |
| `extract_movement_features()` | `src/integration/signal_adapter.rs` | 187-212 |
| `calculate_signal_quality()` | `src/integration/signal_adapter.rs` | 214-234 |
| `classify_breathing_type()` | `src/integration/signal_adapter.rs` | 236-254 |
| `Default` 实现 | `src/integration/signal_adapter.rs` | 256-260 |
| 单元测试 | `src/integration/signal_adapter.rs` | 262-337 |

### 4.3 相关领域类型定义

| 类型 | 文件路径 | 行号 |
|------|----------|------|
| `BreathingPattern` | `src/domain/vital_signs.rs` | 132-144 |
| `BreathingType` | `src/domain/vital_signs.rs` | 169-184 |
| `HeartbeatSignature` | `src/domain/vital_signs.rs` | 186-196 |
| `MovementProfile` | `src/domain/vital_signs.rs` | 239-251 |
| `CsiDataBuffer` | `src/detection/pipeline.rs` | 89-99 |

### 4.4 相关检测器实现

| 检测器 | 文件路径 | 职责 |
|--------|----------|------|
| `BreathingDetector` | `src/detection/breathing.rs` | 独立呼吸检测（供 pipeline 使用） |
| `HeartbeatDetector` | `src/detection/heartbeat.rs` | 心跳检测（使用相位数据） |
| `MovementClassifier` | `src/detection/movement.rs` | 运动类型分类 |

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖

```toml
# Cargo.toml 相关依赖
[dependencies]
# Workspace dependencies
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }

# Math and signal processing
rustfft = "6.1"          # FFT 实现
num-complex = "0.4"      # 复数运算
ndarray = "0.15"         # 多维数组
```

### 5.2 外部 Crate 交互

#### 5.2.1 rustfft

```rust
use rustfft::{FftPlanner, num_complex::Complex};

let fft_size = n.next_power_of_two();
let mut planner = FftPlanner::new();
let fft = planner.plan_fft_forward(fft_size);

let mut buffer: Vec<Complex<f64>> = ...;
fft.process(&mut buffer);
```

**交互模式**:
- 使用 `FftPlanner` 缓存 FFT 计划以提高性能
- 使用 `num_complex::Complex<f64>` 作为复数表示
- 仅使用正向 FFT（时域 → 频域）

### 5.3 内部模块交互

```
┌─────────────────────────────────────────────────────────────┐
│                      SignalAdapter                          │
├─────────────────────────────────────────────────────────────┤
│  Input: CsiDataBuffer                                       │
│  Output: VitalFeatures / BreathingPattern                   │
└──────────────┬──────────────────────────────────────────────┘
               │
       ┌───────┴───────┐
       ▼               ▼
┌─────────────┐  ┌─────────────┐
│NeuralAdapter│  │DetectionPipeline
│             │  │             │
│ classify_*  │  │ detect()    │
└─────────────┘  └─────────────┘
       │               │
       ▼               ▼
┌─────────────────────────────┐
│     DisasterResponse        │
│  (主协调器)                  │
│  - scan_cycle()             │
│  - push_csi_data()          │
└─────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性风险

| 风险点 | 位置 | 描述 | 严重程度 |
|--------|------|------|----------|
| 除零风险 | `extract_frequency_band` L174 | `total_power` 可能为 0 | 中 |
| 均值接近零 | `calculate_signal_quality` L227 | `mean.abs() > 1e-10` 检查 | 低 |
| FFT bin 越界 | `extract_frequency_band` L155 | `high_bin < buffer.len() / 2` 检查 | 低 |

**当前缓解措施**:
```rust
// L174: 除零保护
features.push(if total_power > 0.0 { max_mag * max_mag / total_power } else { 0.0 });

// L227: 均值接近零保护
let snr_estimate = if mean.abs() > 1e-10 { ... } else { 0.5 };
```

#### 6.1.2 性能风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| 每次调用创建 FFT Planner | `extract_frequency_band` 中 `FftPlanner::new()` | 频繁调用时性能下降 |
| 内存分配 | 每次调用分配 `Vec<Complex<f64>>` | GC 压力 |
| 无并行化 | 单线程处理 | 高采样率时延迟增加 |

### 6.2 边界条件

#### 6.2.1 输入边界

```rust
// 最小数据长度检查 (L50-54)
if csi_data.amplitudes.len() < self.window_size {
    return Err(AdapterError::Signal(
        "Insufficient data for feature extraction".into()
    ));
}

// 频带提取最小长度 (L127-129)
if n < 32 {
    return Err(AdapterError::Signal("Signal too short".into()));
}

// 运动特征最小长度 (L189-191)
if signal.len() < 10 {
    return Err(AdapterError::Signal("Signal too short".into()));
}
```

#### 6.2.2 输出边界

```rust
// 信号质量钳制 (L233)
snr_estimate.clamp(0.0, 1.0)

// 呼吸频率有效性检查 (L102-104)
if rate_bpm < 4.0 || rate_bpm > 60.0 {
    return None;
}
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **FFT Planner 缓存**
```rust
// 建议: 在 SignalAdapter 中缓存 planner
pub struct SignalAdapter {
    window_size: usize,
    overlap: f64,
    sample_rate: f64,
    fft_planner: RefCell<FftPlanner<f64>>, // 缓存规划器
}
```

2. **复用缓冲区**
```rust
// 建议: 使用对象池或预分配缓冲区
thread_local! {
    static FFT_BUFFER: RefCell<Vec<Complex<f64>>> = RefCell::new(Vec::with_capacity(1024));
}
```

3. **SIMD 优化**
- 考虑使用 `packed_simd` 或 `std::simd` 加速窗函数应用
- 利用 `ndarray` 的 BLAS 特性加速矩阵运算

#### 6.3.2 功能增强

1. **自适应窗大小**
```rust
// 根据信号特性动态调整窗口大小
pub fn with_adaptive_window(mut self, min_size: usize, max_size: usize) -> Self {
    self.adaptive_window = Some((min_size, max_size));
    self
}
```

2. **多分辨率分析**
```rust
// 添加小波变换或 STFT 支持
pub fn extract_wavelet_features(&self, signal: &[f64]) -> Result<Vec<f64>, AdapterError> {
    // 实现多分辨率时频分析
}
```

3. **置信度校准**
```rust
// 添加基于历史数据的置信度校准
pub fn calibrate_confidence(&mut self, ground_truth: &[f64]) {
    // 使用历史真值校准 confidence 计算
}
```

#### 6.3.3 可观测性增强

1. **详细指标输出**
```rust
pub struct VitalFeaturesDetailed {
    pub basic: VitalFeatures,
    pub spectrum_stats: SpectrumStats,    // 频谱统计信息
    pub processing_metadata: ProcessingMetadata, // 处理元数据
}
```

2. **tracing 集成**
```rust
#[tracing::instrument(skip(self, csi_data))]
pub fn extract_vital_features(&self, csi_data: &CsiDataBuffer) -> Result<VitalFeatures, AdapterError> {
    tracing::debug!(amplitude_len = csi_data.amplitudes.len(), "Extracting vital features");
    // ...
}
```

#### 6.3.4 测试增强

1. **边界条件测试**
```rust
#[test]
fn test_empty_signal() {
    let adapter = SignalAdapter::with_defaults();
    let buffer = CsiDataBuffer::new(100.0); // 空缓冲区
    assert!(adapter.extract_vital_features(&buffer).is_err());
}

#[test]
fn test_constant_signal() {
    let adapter = SignalAdapter::with_defaults();
    let buffer = create_constant_buffer(1000, 0.5); // 恒定信号
    let features = adapter.extract_vital_features(&buffer).unwrap();
    assert!(features.signal_quality < 0.1); // 低质量信号
}
```

2. **性能基准测试**
```rust
#[bench]
fn bench_extract_vital_features(b: &mut Bencher) {
    let adapter = SignalAdapter::with_defaults();
    let buffer = create_large_buffer(10000);
    b.iter(|| adapter.extract_vital_features(&buffer));
}
```

### 6.4 与相关组件的集成建议

#### 6.4.1 与 ruvector 特性集成

当前 `signal_adapter.rs` 未使用 `ruvector` 特性，但 `breathing.rs` 和 `heartbeat.rs` 已集成：

```rust
// 建议: 添加压缩特征提取支持
#[cfg(feature = "ruvector")]
pub fn extract_from_compressed(
    &self,
    compressed: &CompressedBreathingBuffer,
) -> Result<VitalFeatures, AdapterError> {
    let flat = compressed.to_flat_vec();
    // 转换为 f64 并提取特征
}
```

#### 6.4.2 与 ML Pipeline 集成

```rust
// 建议: 添加特征归一化和标准化
pub fn normalize_features(&self, features: &mut VitalFeatures) {
    // Z-score 归一化
    // Min-Max 标准化
}
```

---

## 7. 总结

`SignalAdapter` 是 WiFi-DensePose MAT 系统中连接底层 CSI 信号处理与高层生命体征检测的关键桥梁。它通过 FFT 频域分析提取呼吸、心跳和运动特征，并将这些特征转换为领域模型可理解的 `BreathingPattern` 等对象。

**核心优势**:
- 清晰的职责分离，遵循 DDD 架构原则
- 使用成熟的 `rustfft` 库进行频域分析
- 完善的错误处理和边界检查
- 与 `NeuralAdapter` 的无缝协作支持 ML 增强检测

**主要限制**:
- 每次调用创建 FFT Planner 存在性能开销
- 缺乏自适应参数调整能力
- 未充分利用 `ruvector` 压缩特性

**生产环境建议**:
1. 实施 FFT Planner 缓存优化
2. 添加详细的性能监控和 tracing
3. 考虑多线程并行处理多通道 CSI 数据
4. 集成校准机制以提高检测精度
