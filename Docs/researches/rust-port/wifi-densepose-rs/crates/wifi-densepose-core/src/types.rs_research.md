# types.rs 深度研究报告

## 1. 场景与职责

`types.rs` 是 WiFi-DensePose 核心系统的数据类型定义模块，负责定义整个系统使用的基础数据结构。作为系统的"数据语言"，它提供了从原始 CSI（Channel State Information）数据到最终人体姿态估计结果的完整类型体系。

**核心职责：**
- 定义标识类型：`FrameId`、`DeviceId` 等唯一标识符
- 定义时间类型：`Timestamp` 高精度时间戳
- 定义 CSI 数据类型：`CsiFrame`、`CsiMetadata`、`AntennaConfig` 等
- 定义信号处理类型：`ProcessedSignal`、`SignalFeatures`
- 定义姿态估计类型：`Keypoint`、`PersonPose`、`PoseEstimate`
- 定义辅助类型：`Confidence`、`BoundingBox`

**架构定位：**
该模块位于架构的数据层，被 `traits.rs`（定义 trait 接口）、`utils.rs`（实现工具函数）以及所有业务实现 crate 依赖。它是系统数据流动的载体。

---

## 2. 功能点目的

### 2.1 标识类型系统

**FrameId：**
```rust
pub struct FrameId(Uuid);
```
**目的：** 为每个 CSI 帧和姿态估计结果提供全局唯一标识。

**设计决策：**
- 使用 UUID v4 确保分布式环境下的唯一性
- 包装类型（newtype pattern）提供类型安全
- 实现 `Display` 便于日志输出

**DeviceId：**
```rust
pub struct DeviceId(String);
```
**目的：** 标识 WiFi 设备（路由器、网卡等）。

**设计决策：**
- 使用 `String` 支持灵活的设备标识格式（MAC 地址、序列号等）
- 提供 `as_str()` 方法访问内部字符串

### 2.2 时间类型

**Timestamp：**
```rust
pub struct Timestamp {
    pub seconds: i64,
    pub nanos: u32,
}
```
**目的：** 提供纳秒级精度的时间戳，满足 CSI 数据的高频采样需求。

**关键功能：**
- `now()`：从系统时钟创建当前时间
- `from_datetime()`/`to_datetime()`：与 chrono 库互操作
- `as_nanos()`：转换为纳秒（用于计算）
- `duration_since()`：计算时间差（秒）

**设计考量：**
- 分离秒和纳秒避免浮点精度问题
- 使用 `i64` 支持 Unix 时间戳范围

### 2.3 CSI 数据类型

**FrequencyBand：**
```rust
pub enum FrequencyBand {
    Band2_4GHz,  // 802.11b/g/n
    Band5GHz,    // 802.11a/n/ac
    Band6GHz,    // 802.11ax/WiFi 6E
}
```
**目的：** 表示 WiFi 频段，影响子载波数量和中心频率。

**关联方法：**
- `center_frequency_mhz()`：返回中心频率（MHz）
- `typical_subcarriers()`：返回典型子载波数量

**AntennaConfig：**
```rust
pub struct AntennaConfig {
    pub tx_antennas: u8,
    pub rx_antennas: u8,
    pub spacing_mm: Option<f32>,
}
```
**目的：** 描述 MIMO 系统的天线配置。

**预定义常量：**
- `SIMO_1X3`：单发三收（常见配置）
- `MIMO_2X2`：2x2 MIMO
- `MIMO_3X3`：3x3 MIMO

**CsiMetadata：**
```rust
pub struct CsiMetadata {
    pub timestamp: Timestamp,
    pub device_id: DeviceId,
    pub frequency_band: FrequencyBand,
    pub channel: u8,
    pub bandwidth_mhz: u16,
    pub antenna_config: AntennaConfig,
    pub rssi_dbm: i8,
    pub noise_floor_dbm: i8,
    pub sequence_number: u32,
}
```
**目的：** 封装 CSI 帧的元数据信息。

**关键指标：**
- `snr_db()`：计算信噪比（RSSI - Noise Floor）

**CsiFrame：**
```rust
pub struct CsiFrame {
    pub id: FrameId,
    pub metadata: CsiMetadata,
    pub data: Array2<Complex64>,      // [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,
    pub phase: Array2<f64>,
}
```
**目的：** 表示单帧 CSI 数据，包含复数信道响应。

**设计决策：**
- 同时存储复数数据、幅度和相位，避免重复计算
- 使用 `ndarray::Array2` 提供高效的矩阵运算
- `#[cfg_attr(feature = "serde", serde(skip))]` 跳过 ndarray 的序列化（需特殊处理）

### 2.4 信号处理类型

**SignalFeatures：**
```rust
pub struct SignalFeatures {
    pub doppler_velocities: Vec<f64>,  // m/s
    pub time_of_flight: Vec<f64>,      // ns
    pub angle_of_arrival: Vec<f64>,    // radians
    pub motion_confidence: Confidence,
    pub presence_confidence: Confidence,
    pub body_count: u8,
}
```
**目的：** 从 CSI 数据提取的高级特征，用于辅助姿态估计。

**ProcessedSignal：**
```rust
pub struct ProcessedSignal {
    pub source_frame_ids: Vec<FrameId>,
    pub timestamp: Timestamp,
    pub amplitude_tensor: Array3<f32>,  // [time_steps, streams, subcarriers]
    pub phase_tensor: Array3<f32>,
    pub features: SignalFeatures,
    pub device_id: DeviceId,
}
```
**目的：** 神经网络输入的预处理信号张量。

**维度说明：**
- `time_steps`：时间维度（历史帧数）
- `spatial_streams`：空间流数（TX × RX）
- `subcarriers`：子载波数

### 2.5 姿态估计类型

**KeypointType：**
```rust
#[repr(u8)]
pub enum KeypointType {
    Nose = 0,
    LeftEye = 1,
    RightEye = 2,
    // ... 共 17 个关键点（COCO 格式）
}
```
**目的：** 定义人体关键点的语义类型。

**分类方法：**
- `is_face()`：面部关键点（鼻、眼、耳）
- `is_upper_body()`：上半身（肩、肘、腕）
- `is_lower_body()`：下半身（髋、膝、踝）

**Keypoint：**
```rust
pub struct Keypoint {
    pub keypoint_type: KeypointType,
    pub x: f32,
    pub y: f32,
    pub z: Option<f32>,  // 深度（可选）
    pub confidence: Confidence,
}
```
**目的：** 表示单个人体关键点的位置和置信度。

**设计决策：**
- 支持 2D 和 3D 坐标（z 为 Option）
- 使用 `f32` 平衡精度和内存占用
- `is_visible()` 基于置信度阈值判断可见性

**BoundingBox：**
```rust
pub struct BoundingBox {
    pub x_min: f32,
    pub y_min: f32,
    pub x_max: f32,
    pub y_max: f32,
}
```
**目的：** 轴对齐边界框，用于人体检测和跟踪。

**关键方法：**
- `iou()`：计算交并比（用于 NMS 和跟踪）
- `contains()`：点包含测试
- `from_center()`：从中心点和宽高创建

**PersonPose：**
```rust
pub struct PersonPose {
    pub id: Option<u32>,  // 跟踪 ID
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS],
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}
```
**目的：** 表示单个人的完整姿态。

**设计决策：**
- 使用固定大小数组 `[Option<Keypoint>; 17]` 存储关键点
- `Option` 表示关键点可能未被检测到
- 支持跟踪 ID（多目标跟踪）

**PoseEstimate：**
```rust
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,
    pub confidence: Confidence,
    pub latency_ms: f32,
    pub model_version: String,
}
```
**目的：** 单帧的完整姿态估计结果。

**元数据：**
- `latency_ms`：推理延迟（性能监控）
- `model_version`：模型版本（A/B 测试、回滚）

### 2.6 辅助类型

**Confidence：**
```rust
pub struct Confidence(f32);
```
**目的：** 限制在 [0.0, 1.0] 范围内的置信度值。

**设计决策：**
- 私有字段防止非法值创建
- `new()` 返回 `CoreResult<Self>` 进行验证
- 提供 `MIN` 和 `MAX` 常量

---

## 3. 具体技术实现

### 3.1 newtype 模式应用

```rust
pub struct FrameId(Uuid);
pub struct DeviceId(String);
pub struct Confidence(f32);
```

**优势：**
- 编译期类型安全，防止混淆不同类型的标识符
- 可自定义 trait 实现（如 `Display`、`Hash`）
- 隐藏内部表示，允许未来变更

### 3.2 零成本抽象

```rust
impl KeypointType {
    pub fn all() -> &'static [Self; MAX_KEYPOINTS] {
        &[Self::Nose, Self::LeftEye, ...]
    }
}
```

**优化：**
- `all()` 返回静态数组引用，无运行时分配
- `#[repr(u8)]` 确保枚举底层为 u8，内存高效

### 3.3 序列化处理

```rust
#[cfg_attr(feature = "serde", derive(Serialize, Deserialize))]
pub struct CsiFrame {
    pub id: FrameId,
    pub metadata: CsiMetadata,
    #[cfg_attr(feature = "serde", serde(skip))]
    pub data: Array2<Complex64>,
    // ...
}
```

**策略：**
- ndarray 数组跳过序列化（需自定义序列化逻辑）
- 其他类型使用派生的 serde 实现

### 3.4 数值计算优化

**距离计算使用 FMA：**
```rust
pub fn distance_to(&self, other: &Self) -> f32 {
    let dx = self.x - other.x;
    let dy = self.y - other.y;
    match (self.z, other.z) {
        (Some(z1), Some(z2)) => {
            let dz = z1 - z2;
            dz.mul_add(dz, dx.mul_add(dx, dy * dy)).sqrt()  // FMA 优化
        }
        _ => (dx * dx + dy * dy).sqrt(),
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 类型依赖图

```
types.rs
├── 依赖 error.rs: CoreError, CoreResult
├── 依赖 lib.rs: MAX_KEYPOINTS, DEFAULT_CONFIDENCE_THRESHOLD
├── 外部依赖: chrono, ndarray, num_complex, uuid, serde(optional)
│
├── FrameId ─────→ CsiFrame.id, PoseEstimate.id
├── DeviceId ────→ CsiMetadata.device_id, ProcessedSignal.device_id
├── Timestamp ───→ CsiMetadata.timestamp, ProcessedSignal.timestamp
├── CsiFrame ────→ SignalProcessor::push_frame() 输入
├── ProcessedSignal → NeuralInference::infer() 输入
├── Keypoint ────→ PersonPose.keypoints
├── PersonPose ──→ PoseEstimate.persons
└── Confidence ──→ Keypoint.confidence, PersonPose.confidence
```

### 4.2 数据流动路径

**路径 1：CSI 数据采集到处理**
```
硬件 CSI 数据
    ↓ 解析
CsiFrame { id, metadata, data, amplitude, phase }
    ↓ SignalProcessor::push_frame()
缓冲聚合
    ↓ SignalProcessor::try_process()
ProcessedSignal { amplitude_tensor, phase_tensor, features }
```

**路径 2：推理到姿态输出**
```
ProcessedSignal
    ↓ NeuralInference::infer()
神经网络推理
    ↓ 后处理
PoseEstimate {
    persons: [
        PersonPose {
            keypoints: [Keypoint { keypoint_type, x, y, confidence }, ...],
            bounding_box,
            confidence
        }
    ],
    latency_ms,
    model_version
}
```

**路径 3：关键点访问**
```
PersonPose
    ↓ get_keypoint(KeypointType::Nose)
Option<&Keypoint>
    ↓ is_visible()
bool (基于 Confidence >= 0.5)
```

### 4.3 测试覆盖

**测试分类：**
- `test_confidence_validation`：置信度范围验证
- `test_confidence_threshold`：阈值判断
- `test_keypoint_distance`：欧氏距离计算
- `test_bounding_box_iou`：IoU 计算
- `test_person_pose`：姿态操作
- `test_timestamp_duration`：时间差计算
- `test_keypoint_type_conversion`：枚举转换
- `test_frequency_band`：频段属性

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| crate | 用途 | 特性控制 |
|-------|------|----------|
| `chrono` | 时间戳处理 | 始终 |
| `ndarray` | 多维数组 | 始终 |
| `num-complex` | 复数类型 | 始终 |
| `uuid` | 唯一标识符 | 始终 |
| `serde` | 序列化 | `serde` feature |

### 5.2 内部模块依赖

| 依赖 | 用途 |
|------|------|
| `error.rs` | `CoreError`, `CoreResult` 用于错误处理 |
| `lib.rs` | `MAX_KEYPOINTS`, `DEFAULT_CONFIDENCE_THRESHOLD` 常量 |

### 5.3 下游使用者

| 模块 | 使用方式 |
|------|----------|
| `traits.rs` | 作为 trait 方法的参数和返回类型 |
| `utils.rs` | 操作 `CsiFrame` 中的 ndarray 数据 |
| `error.rs` | `Confidence::new()` 返回 `CoreResult` |
| 业务实现 crate | 创建、处理和存储这些类型 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| ndarray 序列化缺失 | 高 | CSI 数据无法直接序列化，需自定义实现 |
| 坐标系未明确 | 中 | x,y 坐标系原点和方向未文档化 |
| 内存占用 | 中 | `CsiFrame` 同时存储 data/amplitude/phase，内存三倍 |
| 精度损失 | 低 | `CsiFrame` 使用 `f64`，`ProcessedSignal` 使用 `f32` |
| 数组越界 | 低 | `set_keypoint` 使用 `as usize` 转换，可能溢出 |

### 6.2 边界条件

**已处理的边界：**
- `Confidence::new()` 验证范围 [0.0, 1.0]
- `KeypointType::try_from(u8)` 验证有效值
- `Timestamp::to_datetime()` 返回 `Option` 处理无效时间

**未处理的边界：**
- `CsiFrame::new()` 未验证 data 数组维度
- `BoundingBox` 未验证 x_min < x_max
- `PersonPose::set_keypoint` 未验证索引范围

### 6.3 改进建议

#### 建议 1：ndarray 序列化实现（优先级：高）
```rust
#[cfg(feature = "serde")]
mod serde_impl {
    use serde::{Serialize, Deserialize};
    use ndarray::{Array2, Array3};
    
    pub fn serialize_array2<S, T>(arr: &Array2<T>, serializer: S) -> Result<S::Ok, S::Error>
    where S: Serializer, T: Serialize { ... }
    
    pub fn deserialize_array2<'de, D, T>(deserializer: D) -> Result<Array2<T>, D::Error>
    where D: Deserializer<'de>, T: Deserialize<'de> { ... }
}
```
**收益：** 支持 CSI 数据的完整序列化。

#### 建议 2：坐标系文档化（优先级：高）
```rust
/// Keypoint coordinates in normalized image space.
/// - x: horizontal position, 0.0 = left, 1.0 = right
/// - y: vertical position, 0.0 = top, 1.0 = bottom
/// - z: depth in meters from camera (positive = forward)
pub struct Keypoint {
    pub x: f32,
    pub y: f32,
    pub z: Option<f32>,
}
```
**收益：** 明确坐标约定，避免实现不一致。

#### 建议 3：延迟计算幅度/相位（优先级：中）
```rust
pub struct CsiFrame {
    pub data: Array2<Complex64>,
    // 移除 amplitude/phase 字段，使用 lazy 计算
}

impl CsiFrame {
    pub fn amplitude(&self) -> Array2<f64> {
        self.data.mapv(num_complex::Complex::norm)
    }
    
    pub fn phase(&self) -> Array2<f64> {
        self.data.mapv(num_complex::Complex::arg)
    }
}
```
**收益：** 减少内存占用（约 66%），适合内存受限环境。

#### 建议 4：添加构造验证（优先级：中）
```rust
impl CsiFrame {
    pub fn new(metadata: CsiMetadata, data: Array2<Complex64>) -> CoreResult<Self> {
        if data.is_empty() {
            return Err(CoreError::validation("CSI data cannot be empty"));
        }
        // 验证维度与 metadata 一致
        let expected_streams = metadata.antenna_config.spatial_streams();
        if data.nrows() != expected_streams {
            return Err(CoreError::validation(format!(
                "Expected {} spatial streams, got {}", expected_streams, data.nrows()
            )));
        }
        Ok(Self { ... })
    }
}
```
**收益：** 尽早捕获数据不一致错误。

#### 建议 5：添加空间索引（优先级：低）
```rust
pub struct PersonPose {
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS],
    pub bounding_box: Option<BoundingBox>,
    pub spatial_index: Option<RTree<Keypoint>>,  // 用于快速近邻查询
}
```
**收益：** 加速关键点关系计算（如骨骼角度）。

#### 建议 6：支持更多关键点格式（优先级：低）
```rust
pub enum KeypointFormat {
    Coco,      // 17 keypoints
    Mpii,      // 16 keypoints
    OpenPose,  // 25/135 keypoints
    Custom(u8), // 用户定义
}
```
**收益：** 支持更多预训练模型。

### 6.4 性能优化建议

| 优化点 | 预期收益 | 实现方式 |
|--------|----------|----------|
| 使用 `smallvec` 存储关键点 | 减少小数组分配 | `pub keypoints: SmallVec<[Keypoint; 17]>` |
| 缓存 IoU 计算 | 加速 NMS | 使用 LRU 缓存 |
| SIMD 张量运算 | 2-4x 加速 | 使用 `ndarray` 的 SIMD 特性 |
| 零拷贝反序列化 | 减少数据拷贝 | 使用 `rkyv` 或 `flatbuffers` |

---

## 附录：类型快速参考

### 标识类型

| 类型 | 内部表示 | 特点 |
|------|----------|------|
| `FrameId` | `Uuid` | 全局唯一 |
| `DeviceId` | `String` | 灵活格式 |

### 时间类型

| 类型 | 精度 | 范围 |
|------|------|------|
| `Timestamp` | 纳秒 | Unix 时间戳 |

### CSI 类型

| 类型 | 主要字段 | 用途 |
|------|----------|------|
| `FrequencyBand` | 枚举变体 | WiFi 频段 |
| `AntennaConfig` | tx/rx 数量 | MIMO 配置 |
| `CsiMetadata` | 时间、设备、信号质量 | 帧元数据 |
| `CsiFrame` | data, amplitude, phase | 原始 CSI |

### 信号类型

| 类型 | 主要字段 | 用途 |
|------|----------|------|
| `SignalFeatures` | 多普勒、ToF、AoA | 高级特征 |
| `ProcessedSignal` | 3D 张量 | 神经网络输入 |

### 姿态类型

| 类型 | 主要字段 | 用途 |
|------|----------|------|
| `KeypointType` | 17 个枚举变体 | 关键点语义 |
| `Keypoint` | x, y, z, confidence | 单点位置 |
| `BoundingBox` | x/y min/max | 检测框 |
| `PersonPose` | 关键点数组 | 单人姿态 |
| `PoseEstimate` | 多人姿态列表 | 帧级结果 |

### 辅助类型

| 类型 | 范围 | 验证 |
|------|------|------|
| `Confidence` | [0.0, 1.0] | `new()` 时验证 |
