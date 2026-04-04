# WiFi-DensePose Core Crate 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-core`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与角色

`wifi-densepose-core` 是 **WiFi-DensePose 系统的基础核心 crate**，在整个 15+ crate 的工作空间中承担**类型系统、错误处理和核心 trait 定义**的职责。它是所有其他 crate 的依赖基础，采用**无 STD 兼容设计**（`#![cfg_attr(not(feature = "std"), no_std)]`），支持嵌入式部署。

### 1.2 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Workspace                      │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              wifi-densepose-core (本 crate)              │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │   │
│  │  │  types  │  │  error  │  │ traits  │  │  utils  │    │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘    │   │
│  │       └─────────────┴─────────────┴─────────────┘       │   │
│  └──────────────────────┬──────────────────────────────────┘   │
│                         │ 被依赖                                │
│  ┌──────────────────────┼──────────────────────────────────┐   │
│  │  wifi-densepose-signal │  wifi-densepose-nn              │   │
│  │  wifi-densepose-mat    │  wifi-densepose-hardware        │   │
│  │  wifi-densepose-api    │  wifi-densepose-db              │   │
│  │  wifi-densepose-cli    │  ... (其他 10+ crates)          │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

| 职责 | 说明 |
|------|------|
| **类型定义** | CSI 帧、处理信号、姿态估计等核心数据结构 |
| **错误体系** | 统一的错误类型层次结构（Signal/Inference/Storage） |
| **Trait 契约** | 信号处理器、神经网络推理、数据存储的抽象接口 |
| **工具函数** | 相位展开、归一化、SNR 计算等通用算法 |
| **常量定义** | MAX_KEYPOINTS (17)、MAX_SUBCARRIERS (256) 等系统常量 |

---

## 2. 功能点目的

### 2.1 模块功能矩阵

| 模块 | 功能目的 | 关键特性 |
|------|----------|----------|
| `types` | 定义 CSI 数据流和姿态估计的全类型系统 | 支持 COCO 格式 17 关键点、3D 坐标、时序数据 |
| `error` | 提供结构化错误处理，区分可恢复/不可恢复错误 | `is_recoverable()` 方法、thiserror 宏 |
| `traits` | 定义三大核心抽象：信号处理、神经网络推理、数据存储 | 支持 async trait、可 mock 测试 |
| `utils` | 信号处理常用算法（相位展开、归一化、滤波） | ndarray 集成、数值稳定性处理 |

### 2.2 数据流生命周期

```
┌─────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────┐
│  CsiFrame   │───▶│ ProcessedSignal │───▶│  PoseEstimate   │───▶│  DataStore  │
│  (原始CSI)   │    │  (处理后信号)    │    │  (姿态估计结果)  │    │  (持久化)    │
└─────────────┘    └─────────────────┘    └─────────────────┘    └─────────────┘
       │                    │                     │
       ▼                    ▼                     ▼
  CsiMetadata          SignalFeatures        PersonPose[]
  AntennaConfig        amplitude_tensor      Keypoint[]
  Complex64[][]        phase_tensor          BoundingBox
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 CSI 数据类型 (`types.rs`)

```rust
/// CSI 帧 - 原始信道状态信息
pub struct CsiFrame {
    pub id: FrameId,                    // UUID v4 唯一标识
    pub metadata: CsiMetadata,          // 时间戳、设备ID、频段等
    pub data: Array2<Complex64>,        // [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,         // 幅度（从复数计算）
    pub phase: Array2<f64>,             // 相位（从复数计算）
}

/// 处理后的信号 - 神经网络输入格式
pub struct ProcessedSignal {
    pub source_frame_ids: Vec<FrameId>, // 溯源信息
    pub timestamp: Timestamp,
    pub amplitude_tensor: Array3<f32>,  // [time_steps, streams, subcarriers]
    pub phase_tensor: Array3<f32>,
    pub features: SignalFeatures,
    pub device_id: DeviceId,
}

/// 姿态估计结果
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,       // 支持多人体检测
    pub confidence: Confidence,
    pub latency_ms: f32,                // 推理延迟监控
    pub model_version: String,
}
```

#### 3.1.2 COCO 格式关键点系统

```rust
#[repr(u8)]
pub enum KeypointType {
    Nose = 0,           // 面部关键点 (0-4)
    LeftEye = 1,
    RightEye = 2,
    LeftEar = 3,
    RightEar = 4,
    LeftShoulder = 5,   // 上半身 (5-10)
    RightShoulder = 6,
    LeftElbow = 7,
    RightElbow = 8,
    LeftWrist = 9,
    RightWrist = 10,
    LeftHip = 11,       // 下半身 (11-16)
    RightHip = 12,
    LeftKnee = 13,
    RightKnee = 14,
    LeftAnkle = 15,
    RightAnkle = 16,
}

pub const MAX_KEYPOINTS: usize = 17;
```

#### 3.1.3 置信度类型（数值安全）

```rust
pub struct Confidence(f32);

impl Confidence {
    pub fn new(value: f32) -> CoreResult<Self> {
        if !(0.0..=1.0).contains(&value) {
            return Err(CoreError::validation(...));
        }
        Ok(Self(value))
    }
    
    pub const MAX: Self = Self(1.0);
    pub const MIN: Self = Self(0.0);
    
    pub fn is_high(&self) -> bool {
        self.0 >= DEFAULT_CONFIDENCE_THRESHOLD  // 0.5
    }
}
```

### 3.2 错误处理体系 (`error.rs`)

#### 3.2.1 错误层次结构

```
CoreError (顶层)
├── SignalError (信号处理错误)
│   ├── InvalidSubcarrierCount { expected, actual }
│   ├── InvalidAntennaConfig { message }
│   ├── AmplitudeOutOfRange { value, min, max }
│   ├── PhaseUnwrapFailed { reason }
│   ├── FftFailed { message }
│   ├── FilterError { message }
│   ├── InsufficientSamples { required, available }
│   ├── LowSignalQuality { snr_db, threshold_db }
│   ├── TimestampSync { message }
│   └── InvalidFrequencyBand { band }
│
├── InferenceError (神经网络错误)
│   ├── ModelLoadFailed { path, reason }
│   ├── InputShapeMismatch { expected, actual }
│   ├── OutputShapeMismatch { expected, actual }
│   ├── GpuError { message }
│   ├── InferenceFailed { message }
│   ├── ModelNotInitialized { name }
│   ├── UnsupportedFormat { format }
│   ├── QuantizationError { message }
│   └── InvalidBatchSize { size, max_size }
│
└── StorageError (数据存储错误)
    ├── ConnectionFailed { message }
    ├── QueryFailed { query_type, message }
    ├── RecordNotFound { table, id }
    ├── DuplicateKey { table, key }
    ├── TransactionError { message }
    ├── SerializationError { message }
    ├── CacheError { message }
    ├── MigrationError { message }
    └── CapacityExceeded { current, limit }
```

#### 3.2.2 错误恢复策略

```rust
impl SignalError {
    pub const fn is_recoverable(&self) -> bool {
        match self {
            // 可恢复：可重试或降级处理
            Self::LowSignalQuality { .. }
            | Self::InsufficientSamples { .. }
            | Self::TimestampSync { .. }
            | Self::PhaseUnwrapFailed { .. }
            | Self::FftFailed { .. } => true,
            // 不可恢复：配置错误或数据损坏
            Self::InvalidSubcarrierCount { .. }
            | Self::InvalidAntennaConfig { .. }
            | Self::AmplitudeOutOfRange { .. }
            | Self::FilterError { .. }
            | Self::InvalidFrequencyBand { .. } => false,
        }
    }
}
```

### 3.3 核心 Trait 契约 (`traits.rs`)

#### 3.3.1 SignalProcessor - 信号处理流水线

```rust
pub trait SignalProcessor: Send + Sync {
    fn config(&self) -> &SignalProcessorConfig;
    fn set_config(&mut self, config: SignalProcessorConfig) -> Result<(), SignalError>;
    
    // 数据输入
    fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    
    // 处理控制
    fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    fn force_process(&mut self) -> Result<ProcessedSignal, SignalError>;
    
    // 状态查询
    fn buffered_frame_count(&self) -> usize;
    fn clear_buffer(&mut self);
    fn reset(&mut self);
}

pub struct SignalProcessorConfig {
    pub buffer_size: usize,          // 默认 64 帧
    pub sample_rate_hz: f64,         // 默认 1000 Hz
    pub apply_noise_filter: bool,    // 默认 true
    pub filter_cutoff_hz: f64,       // 默认 50 Hz
    pub normalize_amplitude: bool,   // 默认 true
    pub unwrap_phase: bool,          // 默认 true
    pub window_function: WindowFunction, // Hann 窗
}
```

#### 3.3.2 NeuralInference - 神经网络推理

```rust
pub trait NeuralInference: Send + Sync {
    fn config(&self) -> &InferenceConfig;
    fn is_ready(&self) -> bool;
    fn model_version(&self) -> &str;
    
    // 模型生命周期
    fn load_model(&mut self) -> Result<(), InferenceError>;
    fn unload_model(&mut self);
    
    // 推理接口
    fn infer(&self, signal: &ProcessedSignal) -> Result<PoseEstimate, InferenceError>;
    fn infer_batch(&self, signals: &[ProcessedSignal]) 
        -> Result<Vec<PoseEstimate>, InferenceError>;
    
    // 性能优化
    fn warmup(&mut self) -> Result<(), InferenceError>;
    fn stats(&self) -> InferenceStats;
}

pub struct InferenceConfig {
    pub model_path: String,
    pub device: InferenceDevice,     // Cpu/Cuda/TensorRt/CoreMl/WebGpu
    pub max_batch_size: usize,       // 默认 8
    pub num_threads: usize,          // 默认 4
    pub confidence_threshold: f32,   // 默认 0.5
    pub nms_threshold: f32,          // 默认 0.45
    pub use_fp16: bool,              // 默认 false
}
```

#### 3.3.3 DataStore - 数据持久化

```rust
pub trait DataStore: Send + Sync {
    fn is_connected(&self) -> bool;
    
    // CSI 帧存储
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    fn query_csi_frames(&self, options: &QueryOptions) -> Result<Vec<CsiFrame>, StorageError>;
    
    // 姿态估计存储
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    fn get_pose_estimate(&self, id: &FrameId) -> Result<PoseEstimate, StorageError>;
    fn query_pose_estimates(&self, options: &QueryOptions) 
        -> Result<Vec<PoseEstimate>, StorageError>;
    fn get_recent_estimates(&self, count: usize) -> Result<Vec<PoseEstimate>, StorageError>;
    
    // 数据清理
    fn delete_csi_frames_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    fn delete_pose_estimates_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    
    fn stats(&self) -> StorageStats;
}
```

#### 3.3.4 Async Trait 支持

通过 `async-trait` crate 和 `async` feature flag 提供异步版本：

```rust
#[cfg(feature = "async")]
#[async_trait]
pub trait AsyncSignalProcessor: Send + Sync {
    async fn set_config(&mut self, config: SignalProcessorConfig) -> Result<(), SignalError>;
    async fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    async fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    // ...
}
```

### 3.4 信号处理工具函数 (`utils.rs`)

#### 3.4.1 相位展开算法

```rust
/// 相位展开 - 消除 2π 跳变
pub fn unwrap_phase(phase: &Array1<f64>) -> Array1<f64> {
    let mut unwrapped = phase.clone();
    let pi = std::f64::consts::PI;
    let two_pi = 2.0 * pi;

    for i in 1..unwrapped.len() {
        let diff = unwrapped[i] - unwrapped[i - 1];
        if diff > pi {
            for j in i..unwrapped.len() {
                unwrapped[j] -= two_pi;
            }
        } else if diff < -pi {
            for j in i..unwrapped.len() {
                unwrapped[j] += two_pi;
            }
        }
    }
    unwrapped
}
```

#### 3.4.2 归一化方法

```rust
/// Min-Max 归一化到 [0, 1]
pub fn normalize_min_max(data: &Array1<f64>) -> Array1<f64> {
    let min = data.iter().copied().fold(f64::INFINITY, f64::min);
    let max = data.iter().copied().fold(f64::NEG_INFINITY, f64::max);
    
    if (max - min).abs() < f64::EPSILON {
        return Array1::zeros(data.len());
    }
    data.mapv(|x| (x - min) / (max - min))
}

/// Z-Score 标准化
pub fn normalize_zscore(data: &Array1<f64>) -> Array1<f64> {
    let mean = data.mean().unwrap_or(0.0);
    let std = data.std(0.0);
    
    if std.abs() < f64::EPSILON {
        return Array1::zeros(data.len());
    }
    data.mapv(|x| (x - mean) / std)
}
```

#### 3.4.3 SNR 计算

```rust
pub fn calculate_snr_db(signal: &Array1<f64>, noise: &Array1<f64>) -> f64 {
    let signal_power = signal.iter().map(|x| x * x).sum::<f64>() / signal.len() as f64;
    let noise_power = noise.iter().map(|x| x * x).sum::<f64>() / noise.len() as f64;
    
    if noise_power.abs() < f64::EPSILON {
        return f64::INFINITY;
    }
    10.0 * (signal_power / noise_power).log10()
}
```

#### 3.4.4 移动平均滤波

```rust
pub fn moving_average(data: &Array1<f64>, window_size: usize) -> Array1<f64> {
    if window_size == 0 || window_size > data.len() {
        return data.clone();
    }

    let mut result = Array1::zeros(data.len());
    let half_window = window_size / 2;
    let slice = data.as_slice().unwrap_or(return data.clone());

    for i in 0..data.len() {
        let start = i.saturating_sub(half_window);
        let end = (i + half_window + 1).min(data.len());
        let window = &slice[start..end];
        result[i] = window.iter().sum::<f64>() / window.len() as f64;
    }
    result
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
wifi-densepose-core/
├── Cargo.toml              # 包配置
├── src/
│   ├── lib.rs              # 库入口，模块导出，常量定义
│   ├── types.rs            # 核心数据结构 (~1100 行)
│   ├── error.rs            # 错误类型定义 (~506 行)
│   ├── traits.rs           # Trait 契约定义 (~626 行)
│   └── utils.rs            # 工具函数 (~253 行)
└── README.md               # 文档
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号范围 | 关键函数/结构 |
|------|------|----------|---------------|
| CSI 帧创建 | `types.rs` | 379-417 | `CsiFrame::new()` |
| 关键点距离计算 | `types.rs` | 734-746 | `Keypoint::distance_to()` |
| 边界框 IoU | `types.rs` | 812-832 | `BoundingBox::iou()` |
| 姿态展平 | `types.rs` | 923-935 | `PersonPose::to_flat_array()` |
| 错误恢复判断 | `error.rs` | 149-163 | `CoreError::is_recoverable()` |
| Trait 配置默认 | `traits.rs` | 44-56 | `SignalProcessorConfig::default()` |
| 推理设备枚举 | `traits.rs` | 179-200 | `InferenceDevice` |
| 相位展开 | `utils.rs` | 25-44 | `unwrap_phase()` |
| SNR 计算 | `utils.rs` | 72-84 | `calculate_snr_db()` |

### 4.3 常量定义 (`lib.rs`)

```rust
pub const VERSION: &str = env!("CARGO_PKG_VERSION");
pub const MAX_KEYPOINTS: usize = 17;                    // COCO 格式
pub const MAX_SUBCARRIERS: usize = 256;                 // WiFi CSI 最大子载波
pub const DEFAULT_CONFIDENCE_THRESHOLD: f32 = 0.5;      // 默认置信度阈值
```

---

## 5. 依赖与外部交互

### 5.1 依赖分析

```toml
[dependencies]
# 错误处理
thiserror.workspace = true

# 序列化 (可选 feature: serde)
serde = { workspace = true, optional = true }

# 数值计算
ndarray.workspace = true          # N 维数组
num-complex.workspace = true      # 复数类型
num-traits.workspace = true       # 数值 trait

# 异步 (可选 feature: async)
async-trait = { version = "0.1", optional = true }

# 时间处理
chrono = { version = "0.4", features = ["serde"] }

# 唯一标识
uuid = { version = "1.6", features = ["v4", "serde"] }
```

### 5.2 调用方依赖关系

| 调用方 Crate | 依赖方式 | 使用场景 |
|--------------|----------|----------|
| `wifi-densepose-signal` | `path = "../wifi-densepose-core"` | CSI 处理使用 `CsiFrame`, `ProcessedSignal` |
| `wifi-densepose-nn` | workspace 依赖 | 推理使用 `PoseEstimate`, `NeuralInference` trait |
| `wifi-densepose-mat` | workspace 依赖 | 灾害检测使用核心类型和错误处理 |
| `wifi-densepose-hardware` | workspace 依赖 | 硬件适配使用 `CsiFrame`, `CsiMetadata` |
| `wifi-densepose-api` | workspace 依赖 | API 序列化使用 serde 特性类型 |
| `wifi-densepose-db` | workspace 依赖 | 存储使用 `DataStore` trait |

### 5.3 Feature Flags

| Feature | 默认 | 说明 |
|---------|------|------|
| `std` | ✓ | 标准库支持 |
| `serde` | ✗ | 序列化/反序列化支持 |
| `async` | ✗ | 异步 trait 支持 |

### 5.4 外部系统交互

本 crate 作为纯类型/接口层，**不直接与外部系统交互**。实际交互由实现 crate 完成：

- **硬件交互**: `wifi-densepose-hardware` 实现 CSI 数据采集
- **神经网络**: `wifi-densepose-nn` 实现 `NeuralInference` trait
- **数据存储**: `wifi-densepose-db` 实现 `DataStore` trait
- **信号处理**: `wifi-densepose-signal` 实现 `SignalProcessor` trait

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **ndarray serde 跳过** | 中 | `CsiFrame.data/amplitude/phase` 标记 `#[serde(skip)]`，序列化时丢失核心数据 |
| **相位展开 O(n²)** | 低 | `unwrap_phase` 使用嵌套循环，大数据量时性能下降 |
| **Confidence 越界** | 低 | 虽有校验，但 `Confidence::value()` 返回原始 f32 可能被误用 |
| **Timestamp 溢出** | 低 | `as_nanos()` 返回 i128，极端时间戳可能溢出 |
| **无 SIMD 优化** | 低 | 工具函数未使用 SIMD 加速 |

### 6.2 边界条件

```rust
// 1. CSI 帧维度边界
CsiFrame::num_spatial_streams()  // 依赖 data.nrows()
CsiFrame::num_subcarriers()      // 依赖 data.ncols()
// 边界: 空数组时返回 0，需调用方处理

// 2. 关键点索引边界
PersonPose::set_keypoint() {
    let idx = keypoint.keypoint_type as usize;
    if idx < MAX_KEYPOINTS { ... }  // 有边界检查
}

// 3. 归一化除零保护
normalize_min_max() {
    if (max - min).abs() < f64::EPSILON {
        return Array1::zeros(data.len());  // 返回零数组而非 panic
    }
}

// 4. 移动平均窗口边界
moving_average() {
    if window_size == 0 || window_size > data.len() {
        return data.clone();  // 退化处理
    }
}
```

### 6.3 改进建议

#### 6.3.1 短期改进

1. **序列化完整性**
   ```rust
   // 当前: serde(skip) 导致数据丢失
   // 建议: 提供自定义序列化或明确文档说明
   #[cfg(feature = "serde")]
   impl Serialize for CsiFrame {
       fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
       where S: Serializer {
           // 将 ndarray 序列化为 Vec 或 base64 二进制
       }
   }
   ```

2. **相位展开优化**
   ```rust
   // 当前 O(n²) 算法
   // 建议: 使用累积和优化到 O(n)
   pub fn unwrap_phase_optimized(phase: &Array1<f64>) -> Array1<f64> {
       let diffs = phase.windows(2).map(|w| {
           let diff = w[1] - w[0];
           if diff > PI { diff - 2.0 * PI }
           else if diff < -PI { diff + 2.0 * PI }
           else { diff }
       });
       // 累积和...
   }
   ```

3. **常量文档化**
   ```rust
   /// Maximum keypoints following COCO format (17 points)
   /// See: https://cocodataset.org/#keypoints-eval
   pub const MAX_KEYPOINTS: usize = 17;
   ```

#### 6.3.2 中期改进

1. **添加 no_std 测试**
   - 当前仅通过 `#[cfg(not(feature = "std"))]` 控制
   - 建议在 CI 中添加 `cargo test --no-default-features` 验证

2. **SIMD 优化工具函数**
   ```rust
   #[cfg(target_arch = "x86_64")]
   use std::arch::x86_64::*;
   
   pub fn normalize_min_max_simd(data: &Array1<f64>) -> Array1<f64> {
       // 使用 AVX2 加速
   }
   ```

3. **类型安全增强**
   ```rust
   // 当前: 原始 f32 坐标
   pub x: f32,
   pub y: f32,
   
   // 建议: 新类型模式
   pub struct NormalizedCoord(f32);  // 0.0-1.0
   pub struct PixelCoord(f32);       // 绝对像素
   ```

#### 6.3.3 长期改进

1. **零拷贝设计**
   - `CsiFrame` 当前存储 `data`, `amplitude`, `phase` 三份数据
   - 考虑使用视图或延迟计算减少内存占用

2. **异步流支持**
   ```rust
   use futures::Stream;
   
   pub trait StreamingSignalProcessor {
       type OutputStream: Stream<Item = Result<ProcessedSignal, SignalError>>;
       fn process_stream(self, input: impl Stream<Item = CsiFrame>) -> Self::OutputStream;
   }
   ```

3. **WASM 兼容性优化**
   - 当前依赖 `chrono`, `uuid` 等 crate
   - 验证并优化 WASM 目标下的二进制大小

### 6.4 测试覆盖分析

| 模块 | 测试类型 | 覆盖情况 |
|------|----------|----------|
| `lib.rs` | 单元测试 | 常量验证 ✓ |
| `types.rs` | 单元测试 | Confidence、Keypoint、BoundingBox、PersonPose、Timestamp ✓ |
| `error.rs` | 单元测试 | Display、recoverable、conversion ✓ |
| `traits.rs` | 单元测试 | Config default、Device variants ✓ |
| `utils.rs` | 单元测试 | normalize、moving_average、clamp、lerp、deg/rad、distance、unwrap_phase、SNR ✓ |

**测试缺口**:
- 无 property-based testing（虽有 proptest 依赖但未使用）
- 无 no_std 环境测试
- 无性能基准测试

---

## 7. 总结

`wifi-densepose-core` 作为 WiFi-DensePose 系统的**基石 crate**，通过精心设计的类型系统、错误处理和 trait 契约，为整个 15+ crate 的生态系统提供了稳定的基础。其设计亮点包括：

1. **无 STD 兼容**: 支持嵌入式和 WASM 部署
2. **类型安全**: `Confidence` 等新类型防止无效状态
3. **错误可恢复性**: 明确的 recoverable 分类指导错误处理策略
4. **模块化 trait 设计**: 信号处理/神经网络/数据存储三大抽象清晰分离
5. **COCO 兼容**: 17 关键点格式与计算机视觉标准对齐

该 crate 代码质量高，文档完善，测试覆盖良好，是 Rust 嵌入式/科学计算领域的优秀示例。

---

*文档结束*
