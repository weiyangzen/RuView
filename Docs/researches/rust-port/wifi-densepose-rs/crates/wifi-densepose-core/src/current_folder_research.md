# WiFi-DensePose Core Crate 深度研究文档

## 研究范围

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src`

**研究文件**:
- `lib.rs` - 库入口与模块组织
- `types.rs` - 核心数据类型定义
- `traits.rs` - 核心抽象 trait 定义
- `error.rs` - 错误类型体系
- `utils.rs` - 工具函数
- `Cargo.toml` - 包配置与依赖

---

## 1. 场景与职责

### 1.1 系统定位

`wifi-densepose-core` 是整个 WiFi-DensePose 生态系统的**基础核心 crate**，采用 Rust 的 workspace 架构设计。它位于依赖链的最底层，被以下关键 crate 直接依赖：

```
wifi-densepose-core
├── wifi-densepose-signal (信号处理)
├── wifi-densepose-nn (神经网络推理)
├── wifi-densepose-hardware (硬件抽象)
├── wifi-densepose-db (数据持久化)
├── wifi-densepose-mat (多智能体追踪)
└── ... (其他业务 crate)
```

### 1.2 核心职责

| 职责领域 | 具体功能 | 对应模块 |
|---------|---------|---------|
| **数据建模** | CSI 帧、处理信号、姿态估计结果的类型定义 | `types.rs` |
| **错误处理** | 统一错误类型体系，支持可恢复性判断 | `error.rs` |
| **抽象接口** | 信号处理器、神经网络推理、数据存储的 trait 定义 | `traits.rs` |
| **工具函数** | 信号处理常用算法（相位展开、归一化、SNR 计算等） | `utils.rs` |
| **模块组织** | 统一导出、prelude 模式、feature gate 管理 | `lib.rs` |

### 1.3 应用场景

1. **WiFi CSI 数据采集**: 从 ESP32/Intel 5300 等硬件接收原始 CSI 帧数据
2. **信号预处理**: 相位展开、噪声过滤、归一化等预处理流程
3. **姿态估计推理**: 将处理后的信号输入神经网络，输出人体关键点
4. **多目标追踪**: 跨帧关联人体姿态，实现连续追踪
5. **数据持久化**: 存储 CSI 帧和姿态估计结果用于后续分析

---

## 2. 功能点目的

### 2.1 数据类型体系 (`types.rs`)

#### 2.1.1 CSI 数据类型

**`CsiFrame`** - 原始 CSI 数据帧
```rust
pub struct CsiFrame {
    pub id: FrameId,                    // UUID 唯一标识
    pub metadata: CsiMetadata,          // 时间戳、设备、频段等元数据
    pub data: Array2<Complex64>,        // 复数 CSI 数据 [空间流, 子载波]
    pub amplitude: Array2<f64>,         // 幅度（从复数计算）
    pub phase: Array2<f64>,            // 相位（从复数计算）
}
```

**设计目的**: 
- 封装从 WiFi 硬件接收的原始信道状态信息
- 同时存储复数数据及其派生的幅度/相位，避免重复计算
- 使用 `ndarray::Array2` 支持高效的矩阵运算

**`CsiMetadata`** - 帧元数据
```rust
pub struct CsiMetadata {
    pub timestamp: Timestamp,           // 高精度时间戳
    pub device_id: DeviceId,            // 采集设备标识
    pub frequency_band: FrequencyBand,  // 2.4GHz/5GHz/6GHz
    pub channel: u8,                    // 信道号
    pub bandwidth_mhz: u16,             // 带宽
    pub antenna_config: AntennaConfig,  // MIMO 天线配置
    pub rssi_dbm: i8,                   // 信号强度
    pub noise_floor_dbm: i8,           // 噪声基底
    pub sequence_number: u32,          // 帧序列号
}
```

**`FrequencyBand`** - 支持的 WiFi 频段
```rust
pub enum FrequencyBand {
    Band2_4GHz,  // 802.11b/g/n, 典型 56 子载波
    Band5GHz,    // 802.11a/n/ac, 典型 114 子载波
    Band6GHz,    // 802.11ax/WiFi 6E, 典型 234 子载波
}
```

**`AntennaConfig`** - MIMO 天线配置
```rust
pub struct AntennaConfig {
    pub tx_antennas: u8,        // 发射天线数
    pub rx_antennas: u8,        // 接收天线数
    pub spacing_mm: Option<f32>, // 天线间距（毫米）
}
```

#### 2.1.2 信号处理类型

**`ProcessedSignal`** - 处理后信号（神经网络输入）
```rust
pub struct ProcessedSignal {
    pub source_frame_ids: Vec<FrameId>,  // 源帧 ID 列表
    pub timestamp: Timestamp,            // 时间戳
    pub amplitude_tensor: Array3<f32>,   // [时间步, 空间流, 子载波]
    pub phase_tensor: Array3<f32>,       // [时间步, 空间流, 子载波]
    pub features: SignalFeatures,        // 提取特征
    pub device_id: DeviceId,             // 设备标识
}
```

**设计目的**:
- 将多个 CSI 帧聚合成时序张量，适合神经网络输入
- 3D 张量结构: [time_steps, spatial_streams, subcarriers]
- 与原始 CSI 帧分离，支持不同的采样率和处理窗口

**`SignalFeatures`** - 信号特征
```rust
pub struct SignalFeatures {
    pub doppler_velocities: Vec<f64>,    // 多普勒速度估计 (m/s)
    pub time_of_flight: Vec<f64>,        // 飞行时间估计 (ns)
    pub angle_of_arrival: Vec<f64>,      // 到达角估计 (弧度)
    pub motion_confidence: Confidence,   // 运动检测置信度
    pub presence_confidence: Confidence, // 存在检测置信度
    pub body_count: u8,                  // 检测到的人体数量
}
```

#### 2.1.3 姿态估计类型

**`KeypointType`** - COCO 格式关键点类型
```rust
#[repr(u8)]
pub enum KeypointType {
    Nose = 0,
    LeftEye = 1,
    RightEye = 2,
    // ... 共 17 个关键点
    RightAnkle = 16,
}
```

**`Keypoint`** - 单关键点
```rust
pub struct Keypoint {
    pub keypoint_type: KeypointType,  // 关键点类型
    pub x: f32,                       // X 坐标
    pub y: f32,                       // Y 坐标
    pub z: Option<f32>,              // Z 坐标（深度，可选）
    pub confidence: Confidence,       // 检测置信度
}
```

**`PersonPose`** - 单人姿态
```rust
pub struct PersonPose {
    pub id: Option<u32>,                        // 追踪 ID
    pub keypoints: [Option<Keypoint>; 17],      // 17 个关键点
    pub bounding_box: Option<BoundingBox>,      // 边界框
    pub confidence: Confidence,                 // 整体置信度
}
```

**`PoseEstimate`** - 单帧姿态估计结果
```rust
pub struct PoseEstimate {
    pub id: FrameId,                    // 估计结果 ID
    pub timestamp: Timestamp,           // 时间戳
    pub source_signal_ids: Vec<FrameId>, // 源信号 ID
    pub persons: Vec<PersonPose>,       // 检测到的人体列表
    pub confidence: Confidence,         // 整体置信度
    pub latency_ms: f32,               // 推理延迟
    pub model_version: String,         // 模型版本
}
```

#### 2.1.4 通用类型

**`FrameId`** - 基于 UUID 的帧标识
- 使用 `uuid::Uuid::new_v4()` 生成
- 实现 `Display` trait 便于日志输出

**`Timestamp`** - 高精度时间戳
```rust
pub struct Timestamp {
    pub seconds: i64,      // Unix 秒
    pub nanos: u32,        // 纳秒偏移
}
```
- 支持从 `chrono::DateTime<Utc>` 转换
- 提供 `duration_since()` 计算时间差
- 纳秒级精度满足实时处理需求

**`Confidence`** - 置信度包装类型
```rust
pub struct Confidence(f32);  // 范围 [0.0, 1.0]
```
- 构造函数验证范围，无效值返回 `CoreError::Validation`
- 提供 `is_high()` 方法判断可见性（阈值 0.5）
- 定义 `MAX` 和 `MIN` 常量

### 2.2 错误处理体系 (`error.rs`)

#### 2.2.1 错误层次结构

```
CoreError (顶层)
├── Signal (SignalError)
│   ├── InvalidSubcarrierCount
│   ├── InvalidAntennaConfig
│   ├── AmplitudeOutOfRange
│   ├── PhaseUnwrapFailed
│   ├── FftFailed
│   ├── FilterError
│   ├── InsufficientSamples
│   ├── LowSignalQuality
│   ├── TimestampSync
│   └── InvalidFrequencyBand
├── Inference (InferenceError)
│   ├── ModelLoadFailed
│   ├── InputShapeMismatch
│   ├── OutputShapeMismatch
│   ├── GpuError
│   ├── InferenceFailed
│   ├── ModelNotInitialized
│   ├── UnsupportedFormat
│   ├── QuantizationError
│   └── InvalidBatchSize
├── Storage (StorageError)
│   ├── ConnectionFailed
│   ├── QueryFailed
│   ├── RecordNotFound
│   ├── DuplicateKey
│   ├── TransactionError
│   ├── SerializationError
│   ├── CacheError
│   ├── MigrationError
│   └── CapacityExceeded
├── Configuration
├── Validation
├── NotFound
├── Timeout
├── InvalidState
└── Internal
```

#### 2.2.2 可恢复性设计

每个错误类型实现 `is_recoverable()` 方法：

| 错误类型 | 可恢复 | 说明 |
|---------|-------|------|
| `LowSignalQuality` | ✓ | 可等待信号改善 |
| `InsufficientSamples` | ✓ | 可继续采集数据 |
| `GpuError` | ✓ | 可回退到 CPU |
| `InferenceFailed` | ✓ | 可重试推理 |
| `ConnectionFailed` | ✓ | 可重连 |
| `InvalidSubcarrierCount` | ✗ | 配置错误，需修复 |
| `ModelLoadFailed` | ✗ | 模型文件问题 |
| `InputShapeMismatch` | ✗ | 输入数据不匹配 |

**设计价值**: 允许上层代码根据错误可恢复性决定重试策略或终止流程。

### 2.3 核心 Trait 抽象 (`traits.rs`)

#### 2.3.1 `SignalProcessor` - 信号处理器

```rust
pub trait SignalProcessor: Send + Sync {
    fn config(&self) -> &SignalProcessorConfig;
    fn set_config(&mut self, config: SignalProcessorConfig) -> Result<(), SignalError>;
    fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    fn force_process(&mut self) -> Result<ProcessedSignal, SignalError>;
    fn buffered_frame_count(&self) -> usize;
    fn clear_buffer(&mut self);
    fn reset(&mut self);
}
```

**设计模式**: 
- **缓冲累积**: `push_frame` 累积帧，`try_process` 在条件满足时处理
- **强制处理**: `force_process` 用于刷新缓冲区（如流结束）
- **状态重置**: `reset` 支持处理器复用

**配置结构**:
```rust
pub struct SignalProcessorConfig {
    pub buffer_size: usize,          // 默认 64 帧
    pub sample_rate_hz: f64,         // 默认 1000Hz
    pub apply_noise_filter: bool,    // 默认启用
    pub filter_cutoff_hz: f64,       // 默认 50Hz
    pub normalize_amplitude: bool,   // 默认启用
    pub unwrap_phase: bool,          // 默认启用
    pub window_function: WindowFunction, // 默认 Hann
}
```

#### 2.3.2 `NeuralInference` - 神经网络推理

```rust
pub trait NeuralInference: Send + Sync {
    fn config(&self) -> &InferenceConfig;
    fn is_ready(&self) -> bool;
    fn model_version(&self) -> &str;
    fn load_model(&mut self) -> Result<(), InferenceError>;
    fn unload_model(&mut self);
    fn infer(&self, signal: &ProcessedSignal) -> Result<PoseEstimate, InferenceError>;
    fn infer_batch(&self, signals: &[ProcessedSignal]) -> Result<Vec<PoseEstimate>, InferenceError>;
    fn warmup(&mut self) -> Result<(), InferenceError>;
    fn stats(&self) -> InferenceStats;
}
```

**设计模式**:
- **延迟加载**: `load_model` 显式控制模型加载时机
- **批量推理**: `infer_batch` 支持批处理优化
- **预热机制**: `warmup` 用于消除首次推理延迟
- **性能统计**: `stats` 返回延迟、吞吐量等指标

**支持的推理设备**:
```rust
pub enum InferenceDevice {
    Cpu,
    Cuda { device_id: usize },
    TensorRt { device_id: usize },
    CoreMl,      // Apple Silicon
    WebGpu,      // 浏览器环境
}
```

#### 2.3.3 `DataStore` - 数据存储

```rust
pub trait DataStore: Send + Sync {
    fn is_connected(&self) -> bool;
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    fn query_csi_frames(&self, options: &QueryOptions) -> Result<Vec<CsiFrame>, StorageError>;
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    fn get_pose_estimate(&self, id: &FrameId) -> Result<PoseEstimate, StorageError>;
    fn query_pose_estimates(&self, options: &QueryOptions) -> Result<Vec<PoseEstimate>, StorageError>;
    fn get_recent_estimates(&self, count: usize) -> Result<Vec<PoseEstimate>, StorageError>;
    fn delete_csi_frames_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    fn delete_pose_estimates_before(&self, timestamp: &Timestamp) -> Result<u64, StorageError>;
    fn stats(&self) -> StorageStats;
}
```

**查询选项**:
```rust
pub struct QueryOptions {
    pub limit: Option<usize>,
    pub offset: Option<usize>,
    pub start_time: Option<Timestamp>,
    pub end_time: Option<Timestamp>,
    pub device_id: Option<String>,
    pub sort_order: SortOrder,  // Ascending/Descending
}
```

#### 2.3.4 Async Trait 变体

启用 `async` feature 时，提供异步版本：
- `AsyncSignalProcessor`
- `AsyncNeuralInference`
- `AsyncDataStore`

使用 `async-trait` crate 实现，支持 `Send` bound。

### 2.4 工具函数 (`utils.rs`)

| 函数 | 用途 | 算法说明 |
|-----|------|---------|
| `complex_magnitude` | 计算复数幅度 | `Complex::norm()` |
| `complex_phase` | 计算复数相位 | `Complex::arg()` |
| `unwrap_phase` | 相位展开 | 检测 2π 跳变并修正 |
| `normalize_min_max` | 最小最大归一化 | 映射到 [0, 1] |
| `normalize_zscore` | Z-score 归一化 | (x - μ) / σ |
| `calculate_snr_db` | 计算 SNR | 10 * log10(P_signal / P_noise) |
| `moving_average` | 移动平均滤波 | 滑动窗口平均 |
| `clamp` | 数值截断 | 限制在 [min, max] |
| `lerp` | 线性插值 | a + t * (b - a) |
| `deg_to_rad` / `rad_to_deg` | 角度转换 | 标准转换公式 |
| `euclidean_distance` | 欧氏距离 | 2D/3D 距离计算 |

**相位展开算法详解**:
```rust
pub fn unwrap_phase(phase: &Array1<f64>) -> Array1<f64> {
    let mut unwrapped = phase.clone();
    for i in 1..unwrapped.len() {
        let diff = unwrapped[i] - unwrapped[i - 1];
        if diff > PI {        // 检测到 -2π 跳变
            for j in i..len { unwrapped[j] -= 2*PI; }
        } else if diff < -PI { // 检测到 +2π 跳变
            for j in i..len { unwrapped[j] += 2*PI; }
        }
    }
    unwrapped
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 帧创建流程

```rust
// 1. 创建元数据
let metadata = CsiMetadata::new(device_id, FrequencyBand::Band5GHz, 36);

// 2. 准备复数数据（从硬件接收）
let data: Array2<Complex64> = Array2::from_shape_vec(
    (spatial_streams, subcarriers),
    raw_complex_data
).unwrap();

// 3. 创建 CSI 帧（自动计算幅度和相位）
let frame = CsiFrame::new(metadata, data);
// 内部实现:
// - amplitude = data.mapv(Complex::norm)
// - phase = data.mapv(Complex::arg)
```

#### 3.1.2 信号处理流程

```rust
// 1. 配置处理器
let config = SignalProcessorConfig {
    buffer_size: 64,
    sample_rate_hz: 1000.0,
    apply_noise_filter: true,
    filter_cutoff_hz: 50.0,
    normalize_amplitude: true,
    unwrap_phase: true,
    window_function: WindowFunction::Hann,
};

// 2. 推送帧到缓冲区
processor.push_frame(frame)?;

// 3. 尝试处理（当缓冲区满时返回 Some）
if let Some(signal) = processor.try_process()? {
    // signal.amplitude_tensor: [time_steps, streams, subcarriers]
    // signal.phase_tensor: [time_steps, streams, subcarriers]
}
```

#### 3.1.3 姿态估计流程

```rust
// 1. 加载模型
inference_engine.load_model()?;
inference_engine.warmup()?;  // 预热

// 2. 单帧推理
let estimate = inference_engine.infer(&processed_signal)?;

// 3. 或批量推理
let estimates = inference_engine.infer_batch(&signals)?;

// 4. 处理结果
for person in &estimate.persons {
    let visible_count = person.visible_keypoint_count();
    let bbox = person.compute_bounding_box();
}
```

### 3.2 数据结构关系

```
CsiFrame (原始数据)
    │
    ▼ (SignalProcessor)
ProcessedSignal (时序张量)
    │
    ▼ (NeuralInference)
PoseEstimate (姿态结果)
    │
    ├── PersonPose (单人)
    │       └── Keypoint[17] (关键点)
    │               └── Confidence
    └── PersonPose
            └── Keypoint[17]
```

### 3.3 协议与约定

#### 3.3.1 关键点格式 (COCO)

遵循 MS COCO 人体姿态估计格式：
- 17 个关键点，按特定顺序排列
- 坐标可表示归一化值 (0.0-1.0) 或绝对像素值
- 可选 Z 坐标支持 3D 姿态

关键点索引映射:
```
0: Nose          9: LeftWrist
1: LeftEye      10: RightWrist
2: RightEye     11: LeftHip
3: LeftEar      12: RightHip
4: RightEar     13: LeftKnee
5: LeftShoulder 14: RightKnee
6: RightShoulder 15: LeftAnkle
7: LeftElbow    16: RightAnkle
8: RightElbow
```

#### 3.3.2 张量布局约定

**CSI 帧数据**: `[spatial_streams, subcarriers]`
- spatial_streams = tx_antennas × rx_antennas
- 子载波数量取决于频段（56/114/234）

**处理后信号**: `[time_steps, spatial_streams, subcarriers]`
- time_steps 由 buffer_size 和采样率决定
- 适合作为 CNN/LSTM 的输入

#### 3.3.3 坐标系约定

- **2D 姿态**: X/Y 坐标，原点在左上角或中心（取决于下游处理）
- **3D 姿态**: 增加 Z 深度坐标
- **置信度**: 0.0-1.0，默认阈值 0.5 判定可见

### 3.4 常量定义

```rust
// lib.rs
pub const VERSION: &str = env!("CARGO_PKG_VERSION");
pub const MAX_KEYPOINTS: usize = 17;           // COCO 格式
pub const MAX_SUBCARRIERS: usize = 256;        // 最大子载波数
pub const DEFAULT_CONFIDENCE_THRESHOLD: f32 = 0.5;
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
lib.rs
├── error.rs ───────┐
├── traits.rs ──────┼──► 被所有模块使用
├── types.rs ───────┤
└── utils.rs ───────┘
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号范围 |
|-----|------|---------|
| 错误类型定义 | `error.rs` | 1-506 |
| `CoreError` 枚举 | `error.rs` | 33-95 |
| `SignalError` 枚举 | `error.rs` | 167-268 |
| `InferenceError` 枚举 | `error.rs` | 271-361 |
| `StorageError` 枚举 | `error.rs` | 364-455 |
| Trait 定义 | `traits.rs` | 1-626 |
| `SignalProcessor` trait | `traits.rs` | 100-143 |
| `NeuralInference` trait | `traits.rs` | 221-265 |
| `DataStore` trait | `traits.rs` | 335-407 |
| 类型定义 | `types.rs` | 1-1095 |
| `CsiFrame` 结构体 | `types.rs` | 357-417 |
| `ProcessedSignal` 结构体 | `types.rs` | 454-506 |
| `PoseEstimate` 结构体 | `types.rs` | 944-1009 |
| `PersonPose` 结构体 | `types.rs` | 841-942 |
| `Keypoint` 结构体 | `types.rs` | 669-747 |
| `KeypointType` 枚举 | `types.rs` | 512-638 |
| 工具函数 | `utils.rs` | 1-253 |
| `unwrap_phase` 函数 | `utils.rs` | 25-44 |
| `normalize_min_max` 函数 | `utils.rs` | 47-57 |
| `calculate_snr_db` 函数 | `utils.rs` | 72-84 |
| `moving_average` 函数 | `utils.rs` | 86-115 |

### 4.3 测试覆盖

每个模块包含内联测试：
- `lib.rs`: 版本验证、常量检查
- `error.rs`: 错误显示、可恢复性、类型转换
- `traits.rs`: 配置默认值、枚举变体
- `types.rs`: 置信度验证、关键点距离、边界框 IoU、时间戳计算
- `utils.rs`: 归一化、移动平均、相位展开、SNR 计算

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `thiserror` | 错误派生宏 | workspace |
| `serde` | 序列化（可选） | workspace |
| `ndarray` | N 维数组 | workspace |
| `num-complex` | 复数类型 | workspace |
| `num-traits` | 数值 trait | workspace |
| `async-trait` | 异步 trait（可选） | 0.1 |
| `chrono` | 时间处理 | 0.4 |
| `uuid` | UUID 生成 | 1.6 |

### 5.2 Feature Flags

```toml
[features]
default = ["std"]
std = []                    # 标准库支持
serde = ["dep:serde", "ndarray/serde"]  # 序列化
async = ["dep:async-trait"] # 异步 trait
```

**使用场景**:
- `no_std` 环境（如嵌入式）: 禁用默认 features
- WASM 目标: 启用 `serde` 用于 JS 交互
- 异步运行时: 启用 `async`

### 5.3 下游调用方

| Crate | 使用方式 | 主要使用类型 |
|-------|---------|-------------|
| `wifi-densepose-signal` | 实现 `SignalProcessor` trait | `CsiFrame`, `ProcessedSignal`, `SignalError` |
| `wifi-densepose-nn` | 实现 `NeuralInference` trait | `ProcessedSignal`, `PoseEstimate`, `InferenceError` |
| `wifi-densepose-hardware` | 创建 `CsiFrame` 实例 | `CsiFrame`, `CsiMetadata`, `FrameId` |
| `wifi-densepose-db` | 实现 `DataStore` trait | `CsiFrame`, `PoseEstimate`, `StorageError` |
| `wifi-densepose-mat` | 多目标追踪 | `PoseEstimate`, `PersonPose`, `Keypoint` |

### 5.4 被调用方（上游依赖）

本 crate 位于依赖链底层，无内部 crate 被调用方。

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

#### 6.1.1 内存安全

| 风险点 | 说明 | 缓解措施 |
|-------|------|---------|
| `ndarray` 操作 | 张量形状不匹配可能导致 panic | 使用 `Result` 返回形状错误 |
| 相位展开 | 大数据集可能导致栈溢出 | 迭代实现而非递归 |
| 缓冲区累积 | 无界缓冲区可能导致内存耗尽 | `buffer_size` 配置限制 |

#### 6.1.2 数值稳定性

```rust
// utils.rs:79 - 除零检查
if noise_power.abs() < f64::EPSILON {
    return f64::INFINITY;
}

// utils.rs:52 - 常数检查
if (max - min).abs() < f64::EPSILON {
    return Array1::zeros(data.len());
}
```

**风险**: 浮点精度问题在极端情况下仍可能导致异常。

#### 6.1.3 并发安全

所有 trait 要求 `Send + Sync`，但实现者需确保：
- 内部状态修改的互斥
- 模型加载/卸载的原子性
- 数据库连接池的线程安全

### 6.2 边界条件

| 边界 | 处理 | 代码位置 |
|-----|------|---------|
| 空缓冲区处理 | `force_process` 返回错误 | `traits.rs:133` |
| 无效置信度 | 构造函数返回 `Err` | `types.rs:164-170` |
| 无效关键点索引 | `TryFrom` 返回 `Err` | `types.rs:643-665` |
| 时间戳越界 | `to_datetime` 返回 `Option` | `types.rs:129-131` |
| 张量形状不匹配 | 推理错误 | `error.rs:284-299` |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **零拷贝设计**: 当前 `CsiFrame` 存储 `data`、`amplitude`、`phase` 三份数据
   ```rust
   // 建议: 使用视图或延迟计算
   pub struct CsiFrame {
       data: Array2<Complex64>,
       // amplitude/phase 改为方法而非字段
   }
   ```

2. **SIMD 优化**: 工具函数可利用 `ndarray` 的 SIMD 特性
   - `normalize_min_max`
   - `moving_average`
   - `unwrap_phase`

3. **内存池**: 高频创建的 `CsiFrame` 可使用对象池减少分配

#### 6.3.2 API 改进

1. **Builder 模式**: 复杂结构体提供 builder
   ```rust
   let frame = CsiFrame::builder()
       .metadata(metadata)
       .data(data)
       .build()?;
   ```

2. **类型状态模式**: 防止未初始化模型调用推理
   ```rust
   // 当前: 运行时检查 is_ready()
   // 建议: 类型系统保证
   UnloadedModel -> load_model() -> LoadedModel
   ```

3. **更多 From/TryFrom 实现**: 简化类型转换

#### 6.3.3 可观测性

1. **结构化日志**: 集成 `tracing` 记录关键操作
2. **指标导出**: 内置 Prometheus/OpenTelemetry 指标
3. **性能剖析**: 内置火焰图支持

#### 6.3.4 扩展性

1. **插件系统**: 支持自定义 `SignalProcessor` 实现动态加载
2. **更多关键点格式**: 支持 MPII、OpenPose 等格式
3. **多模态融合**: 扩展 `ProcessedSignal` 支持视觉/雷达数据

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|-----|------|------|
| 文档完整性 | ★★★★★ | 所有公共 API 有详细文档 |
| 测试覆盖 | ★★★★☆ | 基础测试完整，需增加边界测试 |
| 错误处理 | ★★★★★ | 完善的错误层次和可恢复性 |
| 类型安全 | ★★★★★ | 大量使用类型系统保证正确性 |
| 性能 | ★★★★☆ | 有优化空间（零拷贝、SIMD） |
| 可维护性 | ★★★★★ | 清晰的模块划分和 trait 抽象 |

---

## 7. 总结

`wifi-densepose-core` 是一个设计精良的基础 crate，为 WiFi-DensePose 系统提供了：

1. **稳固的类型基础**: 完整覆盖 CSI 数据、信号处理、姿态估计的数据模型
2. **清晰的抽象接口**: Trait 设计遵循单一职责原则，便于测试和扩展
3. **健壮的错误处理**: 层次化的错误类型和可恢复性判断
4. **灵活的特性系统**: 支持 std/no_std、同步/异步、序列化等场景

该 crate 作为整个系统的基石，其设计质量直接影响上层代码的可维护性和可靠性。当前实现已达到生产可用水平，在性能和扩展性方面仍有优化空间。

---

*研究文档版本: 1.0*
*研究日期: 2026-04-05*
*研究者: kimi (k2p5)*
