# mod.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/ml/mod.rs`
- **大小**: 22,238 bytes
- **所属模块**: `wifi-densepose-mat` crate 的 ML 模块入口
- **主要功能**: 机器学习子系统的模块组织和核心类型定义

---

## 一、场景与职责

### 1.1 模块定位

`ml/mod.rs` 是 `wifi-densepose-mat` crate 中机器学习子系统的根模块，承担以下职责：

1. **模块组织**: 组织和管理 `debris_model` 和 `vital_signs_classifier` 两个子模块
2. **类型定义**: 定义 ML 子系统通用的核心类型（错误类型、特征结构、配置等）
3. **特征提取**: 实现从 CSI 数据到 ML 特征的转换逻辑
4. **管道编排**: 提供 `MlDetectionPipeline` 统一协调废墟分类和生命体征分类
5. **接口抽象**: 定义 `DebrisPenetrationModel` trait 供外部使用

### 1.2 应用场景

该模块服务于灾难救援场景中的智能信号分析：

- **废墟穿透分析**: 分析 WiFi 信号穿透障碍物时的特征变化
- **生命体征检测**: 从 CSI 信号中提取呼吸、心跳、运动信息
- **ML 增强检测**: 结合传统信号处理和深度学习提高检测精度

---

## 二、功能点目的

### 2.1 错误类型 (`MlError`)

```rust
pub enum MlError {
    ModelLoad(String),        // 模型加载失败
    Inference(String),        // 推理失败
    FeatureExtraction(String),// 特征提取失败
    InvalidInput(String),     // 无效输入
    NotInitialized(String),   // 模型未初始化
    Config(String),           // 配置错误
    NeuralNetwork(#[from] wifi_densepose_nn::NnError), // NN crate 错误转换
}
```

**设计目的**:
- 统一 ML 子系统的错误处理
- 提供清晰的错误分类便于调试
- 通过 `#[from]` 自动转换底层错误

### 2.2 废墟特征 (`DebrisFeatures`)

**功能**: 从 CSI 数据中提取用于废墟分析的 8 维特征：

| 特征 | 类型 | 说明 |
|------|------|------|
| `amplitude_attenuation` | `Vec<f32>` | 各子载波幅度衰减 |
| `phase_shifts` | `Vec<f32>` | 相位偏移模式 |
| `fading_profile` | `Vec<f32>` | 频率选择性衰落特性 |
| `coherence_bandwidth` | `f32` | 相干带宽估计 |
| `delay_spread` | `f32` | RMS 延迟扩展 |
| `snr_db` | `f32` | 信噪比估计 (dB) |
| `multipath_richness` | `f32` | 多径丰富度指标 |
| `temporal_stability` | `f32` | 时间稳定性指标 |

### 2.3 特征提取算法

#### 2.3.1 幅度特征计算

```rust
fn compute_amplitude_features(amplitudes: &[f64]) -> Vec<f32> {
    // 计算均值和方差
    let mean = amplitudes.iter().sum::<f64>() / amplitudes.len() as f64;
    let variance = amplitudes.iter()
        .map(|a| (a - mean).powi(2))
        .sum::<f64>() / amplitudes.len() as f64;
    let std_dev = variance.sqrt();
    
    // Z-score 归一化
    amplitudes.iter()
        .map(|a| ((a - mean) / (std_dev + 1e-8)) as f32)
        .collect()
}
```

#### 2.3.2 相位特征计算

```rust
fn compute_phase_features(phases: &[f64]) -> Vec<f32> {
    // 计算相位差分并解卷绕
    phases.windows(2)
        .map(|w| {
            let diff = w[1] - w[0];
            // 相位解卷绕: 将相位差映射到 [-π, π]
            let unwrapped = if diff > std::f64::consts::PI {
                diff - 2.0 * std::f64::consts::PI
            } else if diff < -std::f64::consts::PI {
                diff + 2.0 * std::f64::consts::PI
            } else {
                diff
            };
            unwrapped as f32
        })
        .collect()
}
```

#### 2.3.3 衰落轮廓计算

使用 FFT 计算功率谱密度：

```rust
fn compute_fading_profile(amplitudes: &[f64]) -> Vec<f32> {
    use rustfft::{FftPlanner, num_complex::Complex};
    
    // 准备 FFT 缓冲区（补零到 64 点）
    let mut buffer: Vec<Complex<f64>> = amplitudes.iter()
        .take(64)
        .map(|&a| Complex::new(a, 0.0))
        .collect();
    buffer.resize(64, Complex::new(0.0, 0.0));
    
    // 执行 FFT
    let mut planner = FftPlanner::new();
    let fft = planner.plan_fft_forward(64);
    fft.process(&mut buffer);
    
    // 提取前 8 个频率分量的功率谱
    buffer.iter()
        .take(8)
        .map(|c| (c.norm() / 64.0) as f32)
        .collect()
}
```

#### 2.3.4 相干带宽估计

```rust
fn estimate_coherence_bandwidth(amplitudes: &[f64]) -> f32 {
    // 计算自相关函数
    // 找到相关系数低于 0.5 的延迟点
    for lag in 1..n/2 {
        let correlation = /* 计算相关系数 */;
        if correlation < 0.5 {
            coherence_lag = lag;
            break;
        }
    }
    
    // 假设 20MHz 信道带宽，转换为相干带宽
    (20.0 / coherence_lag as f32).min(20.0)
}
```

#### 2.3.5 延迟扩展估计

```rust
fn estimate_delay_spread(amplitudes: &[f64]) -> f32 {
    // 计算功率延迟剖面
    let power: Vec<f64> = amplitudes.iter().map(|a| a.powi(2)).collect();
    
    // 计算平均延迟
    let mean_delay = power.iter().enumerate()
        .map(|(i, p)| i as f64 * p)
        .sum::<f64>() / total_power;
    
    // 计算 RMS 延迟扩展
    let variance = power.iter().enumerate()
        .map(|(i, p)| (i as f64 - mean_delay).powi(2) * p)
        .sum::<f64>() / total_power;
    
    // 转换为纳秒（假设 50ns/采样点）
    (variance.sqrt() * 50.0) as f32
}
```

### 2.4 深度估计 (`DepthEstimate`)

**功能**: 提供带不确定性的深度估计结果

```rust
pub struct DepthEstimate {
    pub depth_meters: f32,        // 估计深度（米）
    pub uncertainty_meters: f32,  // 不确定性（标准差）
    pub confidence: f32,          // 置信度 [0, 1]
    pub lower_bound: f32,         // 95% 置信区间下限
    pub upper_bound: f32,         // 95% 置信区间上限
}
```

**可靠性判断**:
```rust
pub fn is_reliable(&self) -> bool {
    self.confidence > 0.7 && self.uncertainty_meters < self.depth_meters * 0.3
}
```

### 2.5 ML 检测配置 (`MlDetectionConfig`)

**功能**: Builder 模式配置 ML 检测管道

```rust
pub struct MlDetectionConfig {
    pub enable_debris_classification: bool,  // 启用废墟分类
    pub enable_vital_classification: bool,   // 启用生命体征分类
    pub debris_model_path: Option<String>,   // 废墟模型路径
    pub vital_model_path: Option<String>,    // 生命体征模型路径
    pub min_confidence: f32,                 // 最小置信度阈值
    pub use_gpu: bool,                       // 使用 GPU
    pub num_threads: usize,                  // 推理线程数
}
```

**Builder API**:
```rust
let config = MlDetectionConfig::cpu()
    .with_debris_model("models/debris.onnx")
    .with_vital_model("models/vitals.onnx")
    .with_min_confidence(0.7);
```

### 2.6 ML 检测管道 (`MlDetectionPipeline`)

**核心功能**:

1. **延迟初始化**:
```rust
pub async fn initialize(&mut self) -> MlResult<()> {
    if self.config.enable_debris_classification {
        self.debris_model = Some(DebrisModel::from_onnx(path, config)?);
    }
    if self.config.enable_vital_classification {
        self.vital_classifier = Some(VitalSignsClassifier::from_onnx(path, config)?);
    }
    Ok(())
}
```

2. **统一处理**:
```rust
pub async fn process(&self, buffer: &CsiDataBuffer) -> MlResult<MlDetectionResult> {
    // 提取废墟特征并分类
    if let Some(ref model) = self.debris_model {
        let features = DebrisFeatures::from_csi(buffer)?;
        result.debris_classification = Some(model.classify(&features).await?);
        result.depth_estimate = Some(model.estimate_depth(&features).await?);
    }
    
    // 生命体征分类
    if let Some(ref classifier) = self.vital_classifier {
        let features = classifier.extract_features(buffer)?;
        result.vital_classification = Some(classifier.classify(&features).await?);
    }
    
    Ok(result)
}
```

### 2.7 废墟穿透模型 Trait

```rust
#[async_trait]
pub trait DebrisPenetrationModel: Send + Sync {
    async fn classify_material(&self, features: &DebrisFeatures) -> MlResult<MaterialType>;
    async fn predict_attenuation(&self, features: &DebrisFeatures) -> MlResult<AttenuationPrediction>;
    async fn estimate_depth(&self, features: &DebrisFeatures) -> MlResult<DepthEstimate>;
    fn model_confidence(&self) -> f32;
    fn is_ready(&self) -> bool;
}
```

---

## 三、具体技术实现

### 3.1 特征向量构建

`DebrisFeatures::to_feature_vector()` 将多维特征展平为固定 256 维向量：

```
[0..63]    : 幅度衰减特征（补零到 64）
[64..127]  : 相位偏移特征（补零到 64）
[128..143] : 衰落轮廓（补零到 16）
[144]      : 相干带宽
[145]      : 延迟扩展
[146]      : SNR (dB)
[147]      : 多径丰富度
[148]      : 时间稳定性
[149..255] : 补零
```

### 3.2 特征提取流程

```
CsiDataBuffer
    │
    ├── amplitudes ──┬──> compute_amplitude_features() ──> amplitude_attenuation
    │                ├──> compute_fading_profile() ──────> fading_profile
    │                ├──> estimate_coherence_bandwidth() ─> coherence_bandwidth
    │                ├──> estimate_delay_spread() ────────> delay_spread
    │                ├──> estimate_snr() ─────────────────> snr_db
    │                ├──> compute_multipath_richness() ───> multipath_richness
    │                └──> compute_temporal_stability() ───> temporal_stability
    │
    └── phases ──────> compute_phase_features() ──────────> phase_shifts
```

### 3.3 信号质量估计

```rust
fn estimate_snr(amplitudes: &[f64]) -> f32 {
    let mean = /* 计算均值 */;
    let variance = /* 计算方差 */;
    
    if variance < 1e-10 {
        return 30.0;  // 方差极小，假设高 SNR
    }
    
    let signal_power = mean.powi(2);
    let snr_linear = signal_power / variance;
    
    (10.0 * snr_linear.log10()) as f32  // 转换为 dB
}
```

### 3.4 多径丰富度计算

```rust
fn compute_multipath_richness(amplitudes: &[f64]) -> f32 {
    // 使用幅度方差作为多径指标
    // 多径环境导致信号幅度快速变化
    let normalized = std_dev / (mean.abs() + 1e-8);
    normalized.min(1.0) as f32
}
```

### 3.5 时间稳定性计算

```rust
fn compute_temporal_stability(amplitudes: &[f64]) -> f32 {
    // 计算相邻样本的差分
    let differences: Vec<f64> = amplitudes.windows(2)
        .map(|w| (w[1] - w[0]).abs())
        .collect();
    
    // 稳定性 = 1 - 相对变化率
    let variation = mean_diff / (mean_amp.abs() + 1e-8);
    (1.0 - variation.min(1.0)) as f32
}
```

---

## 四、关键代码路径与文件引用

### 4.1 模块结构

```
ml/
├── mod.rs                    # 本文件 - 模块根
├── debris_model.rs           # 废墟模型实现
└── vital_signs_classifier.rs # 生命体征分类器
```

### 4.2 内部依赖

| 引用 | 路径 | 用途 |
|------|------|------|
| `CsiDataBuffer` | `detection/pipeline.rs` | CSI 数据输入 |
| `BreathingPattern`, `HeartbeatSignature` | `domain/vital_signs.rs` | 领域模型 |
| `MovementProfile`, `MovementType` | `domain/vital_signs.rs` | 领域模型 |
| `VitalSignsReading` | `domain/vital_signs.rs` | 领域模型 |
| `SignalStrength` | `domain/vital_signs.rs` | 信号强度枚举 |

### 4.3 外部依赖

| 引用 | Crate | 用途 |
|------|-------|------|
| `async_trait` | `async-trait` | 异步 trait 支持 |
| `thiserror::Error` | `thiserror` | 错误派生宏 |
| `rustfft` | `rustfft` | FFT 计算 |
| `wifi_densepose_nn::NnError` | `wifi-densepose-nn` | NN 错误类型 |

### 4.4 调用关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                     DetectionPipeline                           │
│                     (detection/pipeline.rs)                     │
└───────────────────────────┬─────────────────────────────────────┘
                            │ uses
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     MlDetectionPipeline                         │
│                        (ml/mod.rs)                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────┐      ┌──────────────────────────────┐ │
│  │   DebrisModel        │      │   VitalSignsClassifier       │ │
│  │ (ml/debris_model.rs) │      │(ml/vital_signs_classifier.rs)│ │
│  └──────────┬───────────┘      └──────────────┬───────────────┘ │
│             │                                 │                 │
│             ▼                                 ▼                 │
│  ┌──────────────────────┐      ┌──────────────────────────────┐ │
│  │   DebrisFeatures     │      │   VitalSignsFeatures         │ │
│  │    (from_csi)        │      │   (extract_features)         │ │
│  └──────────┬───────────┘      └──────────────┬───────────────┘ │
│             │                                 │                 │
│             └────────────────┬────────────────┘                 │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   CsiDataBuffer                           │  │
│  │              (detection/pipeline.rs)                      │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 五、依赖与外部交互

### 5.1 Cargo.toml 依赖

```toml
[dependencies]
async-trait = "0.1"
thiserror = "1.0"
chrono = "0.4"
tracing = "0.1"
ndarray = "0.15"
rustfft = "6.0"
wifi-densepose-nn = { path = "../wifi-densepose-nn" }

[dev-dependencies]
tokio = { version = "1", features = ["rt", "macros"] }
```

### 5.2 与 detection 模块的交互

```rust
// detection/pipeline.rs 中使用 ML 管道
pub struct DetectionPipeline {
    // ...
    ml_pipeline: Option<MlDetectionPipeline>,
}

async fn enhance_with_ml(&self, traditional_reading: Option<VitalSignsReading>, ...)
    -> Result<Option<VitalSignsReading>, MatError> 
{
    let ml_result = ml_pipeline.process(buffer).await?;
    // 融合传统检测和 ML 检测结果
}
```

### 5.3 与 domain 模块的交互

```rust
// 将 ML 输出转换为领域模型
impl ClassifierOutput {
    pub fn to_vital_signs_reading(&self) -> Option<VitalSignsReading> {
        let breathing = self.breathing.as_ref()
            .and_then(|b| b.to_breathing_pattern());
        let heartbeat = self.heartbeat.as_ref()
            .and_then(|h| h.to_heartbeat_signature());
        let movement = self.movement.as_ref()
            .map(|m| m.to_movement_profile())
            .unwrap_or_default();
        
        Some(VitalSignsReading::new(breathing, heartbeat, movement))
    }
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知问题

#### 6.1.1 FFT 计算效率

**问题**: `compute_fading_profile` 每次调用都创建新的 `FftPlanner`

```rust
// 当前实现
let mut planner = FftPlanner::new();  // 每次调用都创建
let fft = planner.plan_fft_forward(64);
```

**影响**: 高频调用时性能开销较大

#### 6.1.2 特征提取硬编码参数

```rust
// 硬编码的 FFT 大小
let n = 64.min(amplitudes.len());

// 硬编码的采样周期（50ns）
(variance.sqrt() * 50.0) as f32

// 硬编码的信道带宽（20MHz）
(20.0 / coherence_lag as f32).min(20.0)
```

#### 6.1.3 特征向量维度固定

```rust
pub fn to_feature_vector(&self) -> Vec<f32> {
    let mut features = Vec::with_capacity(256);
    // ...
    features.resize(256, 0.0);  // 固定 256 维
}
```

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 空 CSI 缓冲区 | 错误返回 | `FeatureExtractionFailed` |
| 幅度长度 < 16 | 返回零向量 | `vec![0.0; 8]` |
| 相位长度 < 2 | 返回空向量 | `vec![]` |
| 方差 < 1e-10 | 返回默认值 | SNR=30dB, 相干带宽=0 |

### 6.3 改进建议

#### 6.3.1 优化 FFT 性能

```rust
use std::cell::RefCell;

thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}

fn compute_fading_profile(amplitudes: &[f64]) -> Vec<f32> {
    FFT_PLANNER.with(|planner| {
        let mut planner = planner.borrow_mut();
        let fft = planner.plan_fft_forward(64);
        // ...
    })
}
```

#### 6.3.2 参数化配置

```rust
pub struct FeatureExtractionConfig {
    pub fft_size: usize,
    pub sample_period_ns: f32,
    pub channel_bandwidth_mhz: f32,
    pub feature_vector_size: usize,
}

impl DebrisFeatures {
    pub fn from_csi_with_config(buffer: &CsiDataBuffer, config: &FeatureExtractionConfig) 
        -> MlResult<Self> {
        // 使用配置参数
    }
}
```

#### 6.3.3 添加特征缓存

```rust
pub struct DebrisFeatures {
    // ... 现有字段
    cached_vector: Option<Vec<f32>>,  // 缓存特征向量
}

impl DebrisFeatures {
    pub fn to_feature_vector(&mut self) -> Vec<f32> {
        if let Some(ref cached) = self.cached_vector {
            return cached.clone();
        }
        let vector = /* 计算 */;
        self.cached_vector = Some(vector.clone());
        vector
    }
}
```

#### 6.3.4 增强错误上下文

```rust
#[derive(Debug, Error)]
pub enum MlError {
    #[error("Feature extraction failed at step '{step}': {message}")]
    FeatureExtraction { step: String, message: String },
    // ...
}

// 使用
return Err(MlError::FeatureExtraction {
    step: "coherence_bandwidth".to_string(),
    message: "Insufficient samples".to_string(),
});
```

#### 6.3.5 添加特征验证

```rust
impl DebrisFeatures {
    pub fn validate(&self) -> Result<(), Vec<String>> {
        let mut errors = Vec::new();
        
        if self.snr_db.is_nan() || self.snr_db.is_infinite() {
            errors.push("Invalid SNR value".to_string());
        }
        
        if self.coherence_bandwidth < 0.0 {
            errors.push("Negative coherence bandwidth".to_string());
        }
        
        // ... 更多验证
        
        if errors.is_empty() { Ok(()) } else { Err(errors) }
    }
}
```

#### 6.3.6 支持增量特征更新

```rust
impl DebrisFeatures {
    /// 增量更新特征（用于流式处理）
    pub fn update_with_new_samples(&mut self, new_amplitudes: &[f64], new_phases: &[f64]) {
        // 更新滑动窗口统计
        // 避免重新计算所有特征
    }
}
```

#### 6.3.7 添加特征可视化支持

```rust
#[cfg(feature = "serde")]
impl DebrisFeatures {
    pub fn to_json(&self) -> String {
        serde_json::to_string_pretty(self).unwrap()
    }
}
```

---

## 七、总结

`ml/mod.rs` 是 `wifi-densepose-mat` crate ML 子系统的核心组织模块，主要贡献：

1. **类型系统**: 定义了完整的 ML 错误类型、特征结构、配置和结果类型
2. **特征工程**: 实现了从原始 CSI 数据到 ML 可用特征的完整转换流程
3. **管道编排**: 提供统一的 `MlDetectionPipeline` 协调多个 ML 模型
4. **接口抽象**: 通过 trait 定义标准化接口，便于扩展和测试

**关键特点**:
- 使用 FFT 进行频域特征提取
- 实现了多种 RF 指标计算（相干带宽、延迟扩展等）
- Builder 模式配置 API
- 与领域模型无缝集成

**改进方向**:
- 优化 FFT 性能（使用线程本地存储或对象池）
- 参数化硬编码值
- 添加特征验证和缓存机制
- 支持增量更新以适应流式处理
