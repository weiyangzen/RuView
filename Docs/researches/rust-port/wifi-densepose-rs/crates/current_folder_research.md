# rust-port/wifi-densepose-rs/crates 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates` 目录下的所有 Rust crate
> **研究执行器**: kimi (k2p5)
> **文档生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-rs` 是一个基于 WiFi 信道状态信息 (CSI) 的人体姿态估计与感知系统，使用 Rust 语言实现。该项目实现了从 WiFi 信号中提取人体姿态、生命体征（呼吸、心率）、运动检测等功能，支持 ESP32 硬件平台和边缘计算部署。

### 1.2 核心场景

| 场景 | 描述 | 主要 Crate |
|------|------|-----------|
| **姿态估计** | 通过 WiFi CSI 数据估计人体 17 个关键点 (COCO 格式) | `wifi-densepose-nn`, `wifi-densepose-core` |
| **生命体征监测** | 提取呼吸率、心率等生理信号 | `wifi-densepose-vitals`, `wifi-densepose-signal` |
| **灾难救援 (MAT)** | 检测废墟下幸存者的生命体征并定位 | `wifi-densepose-mat` |
| **边缘计算** | 在 ESP32-S3 上运行 WASM 感知模块 | `wifi-densepose-wasm-edge` |
| **神经科学分析** | 脑拓扑结构分析、min-cut 算法 | `ruv-neural-*` 系列 |
| **桌面管理** | Tauri 桌面应用管理 ESP32 节点网络 | `wifi-densepose-desktop` |

### 1.3 架构分层

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           应用层 (Applications)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│  wifi-densepose-desktop    │  Tauri GUI 管理工具                             │
│  wifi-densepose-cli        │  命令行工具                                     │
│  wifi-densepose-sensing-server │  Axum WebSocket 服务器                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                           业务层 (Domain)                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  wifi-densepose-mat        │  灾难救援幸存者检测                              │
│  wifi-densepose-train      │  模型训练管道                                   │
│  wifi-densepose-wasm       │  WASM 浏览器支持                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                           核心层 (Core)                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│  wifi-densepose-nn         │  神经网络推理 (ONNX/PyTorch/Candle)             │
│  wifi-densepose-signal     │  信号处理 (CSI 处理、特征提取)                   │
│  wifi-densepose-hardware   │  硬件抽象 (ESP32 CSI 解析)                      │
│  wifi-densepose-vitals     │  生命体征提取                                   │
│  wifi-densepose-ruvector   │  RuVector 向量计算                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                           基础层 (Foundation)                                │
├─────────────────────────────────────────────────────────────────────────────┤
│  wifi-densepose-core       │  核心类型、Trait、错误定义                       │
│  wifi-densepose-api        │  REST API 定义 (stub)                          │
│  wifi-densepose-db         │  数据持久化 (stub)                              │
│  wifi-densepose-config     │  配置管理                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                           神经科学子系统 (ruv-neural)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│  ruv-neural-core           │  脑拓扑核心类型                                 │
│  ruv-neural-signal         │  神经信号处理                                   │
│  ruv-neural-graph          │  脑图构建与分析                                 │
│  ruv-neural-mincut         │  图 min-cut 算法                                │
│  ruv-neural-memory         │  HNSW 向量存储                                  │
│  ruv-neural-embed          │  神经嵌入生成                                   │
│  ruv-neural-decoder        │  状态解码器                                     │
│  ruv-neural-esp32          │  ESP32 嵌入式支持                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 wifi-densepose-core (核心基础)

**目的**: 提供整个系统的基础类型系统和 Trait 契约

**关键功能**:
- **CSI 数据类型**: `CsiFrame`, `CsiMetadata`, `AntennaConfig` - 表示 WiFi 信道状态信息
- **信号类型**: `ProcessedSignal`, `SignalFeatures` - 处理后的信号数据
- **姿态类型**: `PoseEstimate`, `PersonPose`, `Keypoint` - 人体姿态估计结果 (17 个 COCO 关键点)
- **核心 Trait**: 
  - `SignalProcessor`: 信号处理流水线契约
  - `NeuralInference`: 神经网络推理契约
  - `DataStore`: 数据持久化契约
- **错误体系**: `CoreError`, `SignalError`, `InferenceError`, `StorageError` - 结构化错误处理

### 2.2 wifi-densepose-signal (信号处理)

**目的**: CSI 数据的预处理、特征提取和运动检测

**关键功能**:
- **CSI 处理器**: `CsiProcessor` - 原始 CSI 数据预处理流水线
- **相位消毒**: `PhaseSanitizer` - 相位解缠绕、异常值去除
- **特征提取**: `FeatureExtractor` - 提取幅度、相位、相关性、多普勒特征
- **运动检测**: `MotionDetector` - 人体存在检测与置信度评分
- **RuVector 集成**: `ruvsense` 模块 - 姿态追踪、多静态融合、场模型

### 2.3 wifi-densepose-nn (神经网络)

**目的**: 多后端神经网络推理引擎

**关键功能**:
- **DensePose 头**: `DensePoseHead` - 身体部位分割和 UV 坐标回归
- **模态转换器**: `ModalityTranslator` - CSI 到视觉特征空间转换
- **多后端支持**: ONNX Runtime (默认)、PyTorch (tch)、Candle
- **推理优化**: 批处理、GPU 加速、模型缓存

### 2.4 wifi-densepose-hardware (硬件抽象)

**目的**: 平台无关的 WiFi CSI 硬件接口

**关键功能**:
- **ESP32 解析器**: `Esp32CsiParser` - 解析 ADR-018 二进制 CSI 帧
- **CSI 帧**: `CsiFrame` - 统一 CSI 数据表示
- **UDP 聚合器**: 接收多 ESP32 节点数据 (ADR-018 Layer 2)
- **桥接层**: `CsiData` - 转换到检测流水线 (ADR-018 Layer 3)
- **QUIC 传输**: 基于 midstreamer-quic 的安全传输

### 2.5 wifi-densepose-mat (灾难救援)

**目的**: 大规模伤亡评估工具 - 检测废墟下的幸存者

**关键功能**:
- **生命体征检测**: 呼吸模式、心跳特征、运动检测
- **幸存者定位**: 3D 位置估计、深度估计
- **分类分级**: 自动 START 协议兼容的分诊
- **实时警报**: 基于优先级的警报生成和分发
- **领域事件**: 事件溯源架构 (`DomainEvent`, `EventStore`)

### 2.6 wifi-densepose-sensing-server (感知服务器)

**目的**: 轻量级 Axum 服务器，提供 WebSocket 实时感知数据流

**关键功能**:
- **UDP 接收**: 端口 5005 接收 ESP32 CSI 帧
- **WebSocket 广播**: 端口 8765 实时推送感知更新
- **多数据源**: auto/wifi/esp32/simulate 模式
- **RVF 容器**: 模型权重二进制格式支持
- **多节点支持**: 每个 ESP32 节点独立状态管理

### 2.7 wifi-densepose-wasm-edge (边缘 WASM)

**目的**: ESP32-S3 上热加载的感知算法 (ADR-040 Tier 3)

**关键功能**:
- **手势识别**: 自定义手势检测
- **一致性检测**: 信号一致性门控
- **对抗检测**: 对抗性攻击检测
- **占用检测**: 房间占用状态
- **生命体征趋势**: 长期趋势分析
- **入侵检测**: 安全边界检测
- **50+ 模块**: 医疗、安全、建筑、零售、工业等场景

### 2.8 wifi-densepose-train (训练管道)

**目的**: 完整的 WiFi-DensePose 模型训练基础设施

**关键功能**:
- **配置管理**: `TrainingConfig` - 训练参数配置
- **数据集加载**: `MmFiDataset`, `SyntheticCsiDataset` - MM-Fi 和合成数据
- **子载波插值**: `interpolate_subcarriers` - 子载波插值
- **损失函数**: 训练损失计算
- **评估指标**: 模型性能评估
- **MERIDIAN**: 跨域自适应 (ADR-027)

### 2.9 ruv-neural-* (神经科学子系统)

**目的**: 脑拓扑结构分析和神经信号处理

**关键功能**:
- **脑图构建**: `BrainGraph` - 脑区连接图
- **Min-Cut 算法**: 图分割、社区检测
- **神经嵌入**: `NeuralEmbedding` - 脑状态嵌入
- **HNSW 存储**: 高效向量检索
- **状态解码**: 认知状态解码器

---

## 3. 具体技术实现

### 3.1 CSI 数据处理流程

```rust
// 关键代码路径: rust-port/wifi-densepose-rs/crates/wifi-densepose-signal/src/csi_processor.rs

/// CSI 数据结构
pub struct CsiData {
    pub timestamp: DateTime<Utc>,
    pub amplitude: Array2<f64>,  // [天线数, 子载波数]
    pub phase: Array2<f64>,      // [天线数, 子载波数]
    pub frequency: f64,          // 中心频率 (Hz)
    pub bandwidth: f64,          // 带宽 (Hz)
    pub num_subcarriers: usize,
    pub num_antennas: usize,
    pub snr: f64,
}

/// CSI 处理配置
pub struct CsiProcessorConfig {
    pub sampling_rate: f64,      // 采样率 (Hz)
    pub window_size: usize,      // 窗口大小
    pub overlap: f64,            // 重叠比例 (0.0-1.0)
    pub noise_threshold: f64,    // 噪声阈值 (dB)
    pub human_detection_threshold: f64,  // 人体检测阈值
}
```

**处理流水线**:
1. **原始数据接收**: 从 ESP32 通过 UDP 接收二进制 CSI 帧 (magic: 0xC511_0001)
2. **解析**: 提取幅度、相位、RSSI、噪声底等元数据
3. **预处理**: EMA 静态分量抑制、噪声过滤
4. **特征提取**: 计算方差、多普勒频移、到达角
5. **运动检测**: 基于阈值和机器学习的存在检测
6. **生命体征**: 带通滤波提取呼吸 (0.1-0.5 Hz) 和心率 (0.8-2.0 Hz)

### 3.2 ESP32 帧格式 (ADR-018)

```rust
// 关键代码路径: rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs

/// ADR-018 ESP32 CSI 二进制帧头 (20 字节)
struct Esp32Frame {
    magic: u32,              // 0xC511_0001
    node_id: u8,             // 节点 ID
    n_antennas: u8,          // 天线数量
    n_subcarriers: u8,       // 子载波数量
    freq_mhz: u16,           // 频率 (MHz)
    sequence: u32,           // 序列号
    rssi: i8,                // 信号强度 (dBm)
    noise_floor: i8,         // 噪声底 (dBm)
    amplitudes: Vec<f64>,    // 幅度值
    phases: Vec<f64>,        // 相位值
}

/// 边缘生命体征包 (magic: 0xC511_0002)
struct Esp32VitalsPacket {
    node_id: u8,
    presence: bool,
    fall_detected: bool,
    motion: bool,
    breathing_rate_bpm: f64,
    heartrate_bpm: f64,
    rssi: i8,
    n_persons: u8,
    motion_energy: f32,
    presence_score: f32,
}

/// WASM 输出包 (magic: 0xC511_0004)
struct WasmOutputPacket {
    node_id: u8,
    module_id: u8,
    events: Vec<WasmEvent>,  // 事件类型 + 值
}
```

### 3.3 姿态估计数据流

```rust
// 关键代码路径: rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/types.rs

/// COCO 格式 17 个关键点
pub enum KeypointType {
    Nose = 0,
    LeftEye = 1, RightEye = 2,
    LeftEar = 3, RightEar = 4,
    LeftShoulder = 5, RightShoulder = 6,
    LeftElbow = 7, RightElbow = 8,
    LeftWrist = 9, RightWrist = 10,
    LeftHip = 11, RightHip = 12,
    LeftKnee = 13, RightKnee = 14,
    LeftAnkle = 15, RightAnkle = 16,
}

/// 单个人体姿态
pub struct PersonPose {
    pub id: Option<u32>,
    pub keypoints: [Option<Keypoint>; 17],  // COCO 17 关键点
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}

/// 姿态估计结果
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

### 3.4 Min-Cut 图算法

```rust
// 关键代码路径: rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/src/lib.rs

/// Min-Cut 结果
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}

/// 多分区结果
pub struct MultiPartition {
    pub partitions: Vec<Vec<usize>>,
    pub cut_value: f64,
    pub modularity: f64,
}
```

### 3.5 WASM 边缘模块生命周期

```rust
// 关键代码路径: rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/lib.rs

// 主机 API (从 "csi" 命名空间导入)
extern "C" {
    pub fn host_get_phase(subcarrier: i32) -> f32;
    pub fn host_get_amplitude(subcarrier: i32) -> f32;
    pub fn host_get_bpm_breathing() -> f32;
    pub fn host_get_bpm_heartrate() -> f32;
    pub fn host_get_presence() -> i32;
    pub fn host_emit_event(event_type: i32, value: f32);
}

// 导出到主机的生命周期函数
pub fn on_init();           // 模块加载时调用
pub fn on_frame(n_subcarriers: i32);  // 每 CSI 帧调用 (~20 Hz)
pub fn on_timer();          // 定时调用 (默认 1s)

// 事件类型注册表 (ADR-041)
// 0-99:    核心 (手势、一致性、异常)
// 100-199: 医疗 (生命体征、呼吸暂停)
// 200-299: 安全 (入侵、边界)
// 300-399: 智能建筑 (占用、HVAC)
// 400-499: 零售 (客流、停留时间)
// 500-599: 工业 (振动、接近)
// 600-699: 研究 (梦境、情绪)
```

### 3.6 感知服务器状态管理

```rust
// 关键代码路径: rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs

/// 应用状态内部结构
struct AppStateInner {
    latest_update: Option<SensingUpdate>,
    frame_history: VecDeque<Vec<f64>>,  // 帧历史 (容量: 100)
    tick: u64,
    source: String,
    vital_detector: VitalSignDetector,
    // 多节点支持
    node_states: HashMap<u8, NodeState>,
    // 姿态追踪
    pose_tracker: PoseTracker,
    multistatic_fuser: MultistaticFuser,
    field_model: Option<FieldModel>,
}

/// 节点状态 (每 ESP32 节点)
struct NodeState {
    frame_history: VecDeque<Vec<f64>>,
    smoothed_person_score: f64,
    smoothed_motion: f64,
    current_motion_level: String,
    vital_detector: VitalSignDetector,
    latest_vitals: VitalSigns,
    // RuVector Phase 2: 时间平滑
    prev_keypoints: Option<Vec<[f64; 3]>>,
    motion_energy_history: VecDeque<f64>,
    coherence_score: f64,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心类型定义

| 文件 | 职责 |
|------|------|
| `wifi-densepose-core/src/types.rs` | `CsiFrame`, `PoseEstimate`, `Keypoint`, `PersonPose` |
| `wifi-densepose-core/src/traits.rs` | `SignalProcessor`, `NeuralInference`, `DataStore` |
| `wifi-densepose-core/src/error.rs` | `CoreError`, `SignalError`, `InferenceError` |

### 4.2 信号处理

| 文件 | 职责 |
|------|------|
| `wifi-densepose-signal/src/csi_processor.rs` | CSI 数据结构和处理器 |
| `wifi-densepose-signal/src/phase_sanitizer.rs` | 相位解缠绕和消毒 |
| `wifi-densepose-signal/src/features.rs` | 特征提取 |
| `wifi-densepose-signal/src/motion.rs` | 运动检测 |
| `wifi-densepose-signal/src/ruvsense/pose_tracker.rs` | 姿态追踪 |
| `wifi-densepose-signal/src/ruvsense/multistatic.rs` | 多静态融合 |

### 4.3 硬件接口

| 文件 | 职责 |
|------|------|
| `wifi-densepose-hardware/src/csi_frame.rs` | CSI 帧定义 |
| `wifi-densepose-hardware/src/esp32_parser.rs` | ESP32 CSI 解析 |
| `wifi-densepose-hardware/src/aggregator/mod.rs` | UDP 聚合器 |
| `wifi-densepose-hardware/src/esp32/quic_transport.rs` | QUIC 传输 |

### 4.4 感知服务器

| 文件 | 职责 |
|------|------|
| `wifi-densepose-sensing-server/src/main.rs` | 主服务器、UDP 接收、WebSocket |
| `wifi-densepose-sensing-server/src/vital_signs.rs` | 生命体征检测 |
| `wifi-densepose-sensing-server/src/rvf_container.rs` | RVF 模型容器 |

### 4.5 MAT 灾难救援

| 文件 | 职责 |
|------|------|
| `wifi-densepose-mat/src/lib.rs` | `DisasterResponse` 协调器 |
| `wifi-densepose-mat/src/detection/pipeline.rs` | 检测流水线 |
| `wifi-densepose-mat/src/localization/triangulation.rs` | 三角定位 |
| `wifi-densepose-mat/src/alerting/dispatcher.rs` | 警报分发 |

### 4.6 WASM 边缘

| 文件 | 职责 |
|------|------|
| `wifi-densepose-wasm-edge/src/lib.rs` | 主机 API FFI、模块注册表 |
| `wifi-densepose-wasm-edge/src/gesture.rs` | 手势识别 |
| `wifi-densepose-wasm-edge/src/coherence.rs` | 一致性检测 |
| `wifi-densepose-wasm-edge/src/med_*.rs` | 医疗模块 (5个) |
| `wifi-densepose-wasm-edge/src/sec_*.rs` | 安全模块 (5个) |

### 4.7 神经科学子系统

| 文件 | 职责 |
|------|------|
| `ruv-neural/ruv-neural-core/src/brain.rs` | `BrainRegion`, `Atlas`, `Parcellation` |
| `ruv-neural/ruv-neural-core/src/graph.rs` | `BrainGraph`, `BrainEdge` |
| `ruv-neural/ruv-neural-core/src/topology.rs` | `MincutResult`, `TopologyMetrics` |
| `ruv-neural/ruv-neural-mincut/src/stoer_wagner.rs` | Stoer-Wagner min-cut 算法 |
| `ruv-neural/ruv-neural-memory/src/hnsw.rs` | HNSW 向量索引 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖 (Workspace 级别)

```toml
# 核心工具
thiserror = "1.0"          # 错误处理
anyhow = "1.0"             # 便捷错误
serde = "1.0"              # 序列化
tokio = "1.35"             # 异步运行时
tracing = "0.1"            # 日志追踪

# 信号处理
ndarray = "0.15"           # N 维数组
ndarray-linalg = "0.16"    # 线性代数 (BLAS)
rustfft = "6.1"            # FFT
num-complex = "0.4"        # 复数

# 神经网络
tch = "0.14"               # PyTorch 绑定
ort = "2.0.0-rc.11"        # ONNX Runtime
candle-core = "0.4"        # Candle ML 框架

# Web 框架
axum = "0.7"               # Web 框架
tower = "0.4"              # 中间件

# 数据库
sqlx = "0.7"               # 异步 SQL
redis = "0.24"             # 缓存

# 图算法
petgraph = "0.6"           # 图数据结构

# ruvector 生态
ruvector-mincut = "2.0.4"
ruvector-attention = "2.0.4"
ruvector-temporal-tensor = "2.0.4"

# midstreamer 生态 (QUIC 传输)
midstreamer-quic = "0.1.0"
midstreamer-scheduler = "0.1.0"
```

### 5.2 Crate 间依赖关系

```
wifi-densepose-core (基础层)
    ↑
    ├── wifi-densepose-signal ← ruvector-mincut, midstreamer-attractor
    ├── wifi-densepose-nn ← ort/tch/candle
    ├── wifi-densepose-hardware ← midstreamer-quic
    └── wifi-densepose-vitals
    ↑
    ├── wifi-densepose-mat ← axum, geo
    ├── wifi-densepose-sensing-server ← axum, wifi-densepose-wifiscan
    ├── wifi-densepose-train ← tch, petgraph
    └── wifi-densepose-desktop ← tauri

ruv-neural-core (神经科学基础)
    ↑
    ├── ruv-neural-signal
    ├── ruv-neural-graph ← petgraph
    ├── ruv-neural-mincut ← petgraph
    ├── ruv-neural-memory
    ├── ruv-neural-embed
    └── ruv-neural-decoder
```

### 5.3 硬件交互

| 硬件 | 接口 | 协议 | 相关 Crate |
|------|------|------|-----------|
| ESP32-S3 | UDP | ADR-018 二进制帧 | `wifi-densepose-hardware`, `wifi-densepose-sensing-server` |
| ESP32-S3 | UART | 固件刷写 | `wifi-densepose-desktop` (flash 命令) |
| ESP32-S3 | OTA | 固件更新 | `wifi-densepose-desktop` (ota 命令) |
| ESP32-S3 | WASM3 | 模块加载 | `wifi-densepose-wasm-edge` |
| WiFi 网卡 | 系统 API | 扫描/CSI | `wifi-densepose-wifiscan` |

### 5.4 网络协议

| 协议 | 端口 | 用途 | 实现位置 |
|------|------|------|---------|
| UDP | 5005 | ESP32 CSI 数据接收 | `sensing-server/src/main.rs` |
| WebSocket | 8765 | 实时感知数据流 | `sensing-server/src/main.rs` |
| HTTP | 8080 | REST API + 静态 UI | `sensing-server/src/main.rs` |
| QUIC | 可变 | 安全 CSI 传输 | `wifi-densepose-hardware/src/esp32/quic_transport.rs` |

---

## 6. 风险、边界与改进建议

### 6.1 技术风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|---------|------|---------|
| ** unsafe 代码依赖** | 中 | `tch` (PyTorch) 内部使用 unsafe FFI | 已隔离在 `wifi-densepose-train` crate，核心库禁止 unsafe |
| **浮点精度** | 中 | CSI 信号处理涉及大量浮点运算 | 使用 `f64` 进行中间计算，仅在必要时转换为 `f32` |
| **实时性** | 高 | 生命体征检测需要低延迟 | 使用 Tokio 异步运行时，避免阻塞操作 |
| **内存使用** | 中 | 帧历史缓冲区可能占用大量内存 | 固定容量 (100 帧)，定期清理 |
| **WASM 兼容性** | 中 | `no_std` 环境限制 | 使用 `libm` 替代标准库数学函数 |

### 6.2 架构边界

| 边界 | 当前限制 | 潜在扩展 |
|------|---------|---------|
| **子载波数量** | 最大 256 (WiFi 标准) | 支持 802.11be (4096 子载波) |
| **关键点数量** | 17 (COCO 格式) | 支持 DensePose 的 24 身体部位 |
| **并发节点** | 未明确限制 | 建议 < 100 节点以保持实时性 |
| **模型格式** | ONNX, PyTorch, Candle | TensorFlow Lite, CoreML |
| **平台支持** | Linux, macOS, Windows (桌面) | 嵌入式 Linux, Android |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 加速**: 在 `wifi-densepose-signal` 中使用 `packed_simd` 或 `std::simd` 加速 FFT 和矩阵运算
2. **零拷贝解析**: ESP32 帧解析使用 `bytes::Bytes` 避免内存复制
3. **批处理推理**: `wifi-densepose-nn` 支持动态批处理大小
4. **内存池**: 为 CSI 帧实现对象池，减少分配开销

#### 6.3.2 可观测性

1. **Metrics**: 集成 `metrics` crate 暴露关键指标 (延迟、吞吐量、错误率)
2. **分布式追踪**: 使用 `opentelemetry` 追踪跨 crate 调用链
3. **健康检查**: 实现 `HealthCheck` trait 的所有方法

#### 6.3.3 安全性

1. **输入验证**: 加强 ESP32 帧解析的边界检查
2. **加密传输**: QUIC 传输启用证书验证
3. **WASM 沙箱**: 限制 WASM 模块的资源使用 (内存、CPU 时间)

#### 6.3.4 测试覆盖

1. **模糊测试**: 对 ESP32 解析器使用 `cargo-fuzz`
2. **属性测试**: 扩展 `proptest` 使用到更多模块
3. **集成测试**: 添加多节点部署的端到端测试

#### 6.3.5 文档

1. **架构决策记录 (ADR)**: 维护 ADR-001 到 ADR-050+ 的索引
2. **API 文档**: 完善 `wifi-densepose-api` stub 模块
3. **部署指南**: 添加 Docker 和 Kubernetes 部署示例

### 6.4 已知问题

| 问题 | 位置 | 状态 |
|------|------|------|
| `wifi-densepose-api` 为 stub 实现 | `wifi-densepose-api/src/lib.rs` | 待实现 |
| `wifi-densepose-db` 为 stub 实现 | `wifi-densepose-db/src/lib.rs` | 待实现 |
| `wifi-densepose-wasm-edge` 被排除在 workspace 外 | 根 `Cargo.toml` | 设计决策 (ADR-040) |
| `ruv-neural-wasm` 被排除在 workspace 外 | `ruv-neural/Cargo.toml` | 设计决策 |

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| **CSI** | Channel State Information - 信道状态信息 |
| **DensePose** | Facebook 的人体密集姿态估计方法 |
| **COCO** | Common Objects in Context - 17 关键点人体姿态格式 |
| **RVF** | RuVector Format - 项目自定义模型权重格式 |
| **MAT** | Mass Casualty Assessment Tool - 大规模伤亡评估工具 |
| **ADR** | Architecture Decision Record - 架构决策记录 |
| **HNSW** | Hierarchical Navigable Small World - 向量索引算法 |
| **Min-Cut** | 图论中的最小割算法 |
| **QUIC** | Quick UDP Internet Connections - 基于 UDP 的传输协议 |
| **WASM** | WebAssembly - 浏览器/嵌入式字节码格式 |

### 7.2 文件统计

```
总计: 389 个 Rust 源文件
- wifi-densepose-*: ~200 个文件
- ruv-neural/*: ~150 个文件
- patches/: ~10 个文件
```

### 7.3 构建配置

```toml
# 发布配置优化
[profile.release]
lto = true               # 链接时优化
codegen-units = 1        # 单代码生成单元
panic = "abort"          #  panic 时直接中止
strip = true             # 剥离符号
opt-level = 3            # 最高优化级别
```

---

*文档结束*
