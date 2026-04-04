# rust-port 深度研究文档

> 研究范围：`rust-port/wifi-densepose-rs` 目录下的完整 Rust 代码库
> 研究时间：2026-04-05
> 执行器：kimi (model=k2p5)

---

## 一、场景与职责

### 1.1 项目定位

`rust-port` 是 WiFi-DensePose 系统的 **Rust 语言重构实现**，将原本基于 Python 的 WiFi 人体姿态估计系统迁移到 Rust 生态，实现以下核心目标：

| 目标 | 说明 |
|------|------|
| **性能提升** | Rust 的零成本抽象 + 无 GC 特性，实现亚毫秒级 CSI 处理延迟 |
| **边缘部署** | 支持 ESP32-S3 等嵌入式设备，通过 WASM 运行时热加载算法模块 |
| **生产就绪** | 提供完整的训练-推理-部署流水线，支持模型版本管理和渐进式加载 |
| **跨平台** | 支持 Windows/Linux/macOS 桌面端 + Web 端 (WASM) + 嵌入式 |

### 1.2 核心应用场景

1. **WiFi 人体感知**：利用 WiFi CSI (Channel State Information) 信号检测人体存在、姿态、生命体征
2. **灾难救援 (MAT)**：通过墙体/瓦砾检测幸存者的心跳、呼吸、运动
3. **智能家居**：无摄像头的人体存在检测、姿态识别、入侵检测
4. **医疗健康**：睡眠监测、跌倒检测、呼吸/心率监测
5. **工业安全**：叉车接近预警、密闭空间人员监测

### 1.3 系统架构概览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           WiFi-DensePose Rust Stack                         │
├─────────────────────────────────────────────────────────────────────────────┤
│  Application Layer                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐ │
│  │ Sensing      │  │ MAT          │  │ Desktop      │  │ Training        │ │
│  │ Server       │  │ (Disaster)   │  │ (Tauri)      │  │ Pipeline        │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────────┬────────┘ │
├─────────┼─────────────────┼─────────────────┼───────────────────┼──────────┤
│  Domain │  Logic Layer    │                 │                   │          │
│  ┌──────┴───────┐  ┌──────┴───────┐  ┌──────┴───────┐  ┌────────┴────────┐ │
│  │ Vital Signs  │  │ Survivor     │  │ Neural       │  │ Dataset         │ │
│  │ Detection    │  │ Localization │  │ Inference    │  │ Management      │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────────┬────────┘ │
├─────────┼─────────────────┼─────────────────┼───────────────────┼──────────┤
│  Core   │  Processing     │                 │                   │          │
│  ┌──────┴───────┐  ┌──────┴───────┐  ┌──────┴───────┐  ┌────────┴────────┐ │
│  │ Signal       │  │ CSI          │  │ RVF Model    │  │ Progressive     │ │
│  │ Processing   │  │ Preprocessor │  │ Container    │  │ Loader          │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────────┬────────┘ │
├─────────┼─────────────────┼─────────────────┼───────────────────┼──────────┤
│  Infra  │  Layer          │                 │                   │          │
│  ┌──────┴───────┐  ┌──────┴───────┐  ┌──────┴───────┐  ┌────────┴────────┐ │
│  │ Hardware     │  │ WebSocket    │  │ REST API     │  │ Model           │ │
│  │ Abstraction  │  │ Streaming    │  │ (Axum)       │  │ Training        │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └─────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 核心 Crate 功能矩阵

| Crate | 功能目的 | 关键特性 |
|-------|----------|----------|
| `wifi-densepose-core` | 提供核心类型和 trait 定义 | CSI 帧、姿态估计、信号处理 trait |
| `wifi-densepose-signal` | CSI 信号处理与特征提取 | 相位解缠绕、频谱分析、运动检测 |
| `wifi-densepose-sensing-server` | 主服务器，整合所有功能 | UDP CSI 接收、WebSocket 广播、REST API |
| `wifi-densepose-mat` | 灾难救援场景 (Mass Casualty) | 幸存者检测、三角定位、分级预警 |
| `wifi-densepose-train` | 模型训练基础设施 | 数据集加载、损失函数、训练循环 |
| `wifi-densepose-wasm-edge` | ESP32 边缘 WASM 模块 | 60+ 种感知算法，热加载 |
| `wifi-densepose-nn` | 神经网络推理 | ONNX/tch/Candle 多后端支持 |
| `ruv-neural-*` | 神经科学分析工具链 | 大脑拓扑分析、min-cut 分割、嵌入 |

### 2.2 关键功能详解

#### 2.2.1 生命体征检测 (Vital Signs Detection)

**目的**：从 WiFi CSI 信号中提取呼吸率和心率

**技术实现**：
- 呼吸频带：0.1-0.5 Hz (6-30 BPM)
- 心跳频带：0.667-2.0 Hz (40-120 BPM)
- 使用 Goertzel 算法在目标频带内进行功率谱估计
- 自定义 FFT 实现（radix-2 DIT），零外部依赖
- 带通滤波器：窗函数 sinc FIR 设计

**代码路径**：
- `crates/wifi-densepose-sensing-server/src/vital_signs.rs`
- `crates/wifi-densepose-vitals/src/`

#### 2.2.2 RVF 模型容器 (RuVector Format)

**目的**：统一的模型打包格式，支持渐进式加载

**技术实现**：
- 二进制格式：64-byte 段头 + payload + 对齐填充
- 段类型：VEC(权重)、MANIFEST(元数据)、QUANT(量化)、PROFILE(配置)、WITNESS(训练证明)
- 渐进加载三层架构：
  - Layer A: 即时启动 (<5ms) - manifest + 索引
  - Layer B: 热神经元权重子集
  - Layer C: 完整模型 + HNSW 索引 + SONA 配置

**代码路径**：
- `crates/wifi-densepose-sensing-server/src/rvf_container.rs`
- `crates/wifi-densepose-sensing-server/src/rvf_pipeline.rs`

#### 2.2.3 WASM 边缘模块

**目的**：在 ESP32-S3 上热加载感知算法

**技术实现**：
- 编译目标：`wasm32-unknown-unknown`
- 运行时：WASM3 解释器
- 60+ 种算法模块，按领域分类：
  - 医疗健康 (100-199)：睡眠呼吸暂停、心律失常、跌倒检测
  - 安全 (200-299)：入侵检测、武器检测、尾随检测
  - 智能建筑 (300-399)：HVAC 控制、照明分区、电梯计数
  - 零售 (400-499)：排队长度、顾客流动、货架参与度
  - 工业 (500-599)：叉车接近、密闭空间、牲畜监测
  - 研究 (600-699)：梦境阶段、情绪检测、手势语言

**代码路径**：
- `crates/wifi-densepose-wasm-edge/src/`

---

## 三、具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 帧结构

```rust
// crates/wifi-densepose-core/src/types.rs
pub struct CsiFrame {
    pub id: FrameId,                    // UUID v4
    pub metadata: CsiMetadata,          // 时间戳、设备ID、频段、RSSI
    pub data: Array2<Complex64>,        // [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,         // 幅度 (复数模)
    pub phase: Array2<f64>,            // 相位 (复数辐角)
}

pub struct CsiMetadata {
    pub timestamp: Timestamp,           // 纳秒精度 Unix 时间戳
    pub device_id: DeviceId,            // 设备标识
    pub frequency_band: FrequencyBand,  // 2.4/5/6 GHz
    pub channel: u8,                    // WiFi 信道号
    pub bandwidth_mhz: u16,             // 带宽 (20/40/80/160 MHz)
    pub antenna_config: AntennaConfig,  // TX/RX 天线配置
    pub rssi_dbm: i8,                   // 接收信号强度
    pub noise_floor_dbm: i8,           // 噪声基底
}
```

#### 3.1.2 姿态估计结果

```rust
// crates/wifi-densepose-core/src/types.rs
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,       // 支持多人检测
    pub confidence: Confidence,         // [0.0, 1.0]
    pub latency_ms: f32,               // 推理延迟
    pub model_version: String,         // 模型版本追踪
}

pub struct PersonPose {
    pub id: Option<u32>,               // 跟踪ID
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS], // 17 COCO 关键点
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}

pub struct Keypoint {
    pub keypoint_type: KeypointType,   // Nose, LeftEye, RightShoulder, etc.
    pub x: f32,                        // 归一化坐标 [0,1]
    pub y: f32,
    pub z: Option<f32>,               // 深度 (可选)
    pub confidence: Confidence,
}
```

#### 3.1.3 RVF 段头结构

```rust
// crates/wifi-densepose-sensing-server/src/rvf_container.rs
pub struct SegmentHeader {
    pub magic: u32,           // 0x52564653 ("RVFS")
    pub version: u8,          // 当前版本 1
    pub seg_type: u8,         // 段类型 (SEG_VEC=0x01, SEG_MANIFEST=0x05, ...)
    pub flags: u16,           // 标志位 (COMPRESSED=0x01, SEALED=0x08)
    pub segment_id: u64,      // 唯一段标识
    pub payload_length: u64,  // payload 字节数
    pub timestamp_ns: u64,    // 创建时间戳
    pub checksum_algo: u8,    // 0=CRC32
    pub compression: u8,      // 0=None, 1=Zstd
    pub content_hash: [u8; 16], // CRC32 + 填充
    pub uncompressed_len: u32,
    pub alignment_pad: u32,   // 对齐到 64-byte 边界
}
```

### 3.2 关键流程

#### 3.2.1 CSI 数据处理流水线

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  UDP 接收   │───▶│  帧解析     │───▶│  信号处理   │───▶│  特征提取   │
│  (ESP32)    │    │  (Binary)   │    │  (Filter)   │    │  (FFT/Goertzel)│
└─────────────┘    └─────────────┘    └─────────────┘    └──────┬──────┘
                                                                  │
┌─────────────┐    ┌─────────────┐    ┌─────────────┐            │
│  WebSocket  │◀───│  状态更新   │◀───│  分类/检测  │◀───────────┘
│  广播       │    │  (JSON)     │    │  (ML/Heuristic)│
└─────────────┘    └─────────────┘    └─────────────┘
```

**关键代码**：`crates/wifi-densepose-sensing-server/src/main.rs`

```rust
// ESP32 二进制帧解析 (ADR-018)
fn parse_esp32_frame(buf: &[u8]) -> Option<Esp32Frame> {
    let magic = u32::from_le_bytes([buf[0], buf[1], buf[2], buf[3]]);
    if magic != 0xC511_0001 { return None; }
    
    let node_id = buf[4];
    let n_antennas = buf[5];
    let n_subcarriers = buf[6];
    // ... 解析 I/Q 数据
}

// 特征提取流程
fn extract_features(frame_history: &VecDeque<Vec<f64>>) -> FeatureInfo {
    let variances = compute_subcarrier_variances(frame_history, n_sub);
    let breathing_rate = estimate_breathing_rate_hz(frame_history, sample_rate);
    // ... 频谱分析、运动评分
}
```

#### 3.2.2 渐进式模型加载

```rust
// crates/wifi-densepose-sensing-server/src/rvf_pipeline.rs
pub struct ProgressiveLoader {
    reader: RvfReader,
    layer_a_loaded: bool,
    layer_b_loaded: bool,
    layer_c_loaded: bool,
}

impl ProgressiveLoader {
    /// Layer A: 即时启动 (<5ms)
    pub fn load_layer_a(&mut self) -> Result<LayerAData, String> {
        let manifest = self.reader.manifest()?;
        // 仅加载元数据，UI 可立即显示模型信息
    }
    
    /// Layer B: 热神经元权重
    pub fn load_layer_b(&mut self) -> Result<LayerBData, String> {
        let hnsw = self.reader.find_segment(SEG_INDEX)?;
        let hot_ids = extract_hot_neurons(&hnsw);
        // 加载高频使用的神经元子集
    }
    
    /// Layer C: 完整模型
    pub fn load_layer_c(&mut self) -> Result<LayerCData, String> {
        let all_weights = self.reader.weights()?;
        let overlay = self.reader.find_segment(SEG_OVERLAY)?;
        // 加载完整权重和图结构
    }
}
```

#### 3.2.3 多节点状态管理

```rust
// crates/wifi-densepose-sensing-server/src/main.rs
struct NodeState {
    frame_history: VecDeque<Vec<f64>>,  // 帧历史 (100帧)
    smoothed_person_score: f64,         // EMA 平滑的人员评分
    smoothed_motion: f64,              // EMA 平滑的运动评分
    vital_detector: VitalSignDetector, // 每个节点独立的生命体征检测器
    coherence_score: f64,              // 信号一致性评分
    prev_keypoints: Option<Vec<[f64; 3]>>, // 时序关键点平滑
    motion_energy_history: VecDeque<f64>, // 运动能量历史 (一致性计算)
}

// 一致性更新算法
fn update_coherence(&mut self, motion_energy: f64) {
    self.motion_energy_history.push_back(motion_energy);
    let mean = self.motion_energy_history.iter().sum::<f64>() / n;
    let variance = self.motion_energy_history.iter()
        .map(|v| (v - mean).powi(2)).sum::<f64>() / (n - 1);
    // 低方差 = 高一致性
    self.coherence_score = (1.0 / (1.0 + variance)).clamp(0.0, 1.0);
}
```

### 3.3 协议与通信

#### 3.3.1 ESP32 CSI 二进制协议 (ADR-018)

| 偏移 | 大小 | 字段 | 说明 |
|------|------|------|------|
| 0x00 | 4 | magic | 0xC511_0001 |
| 0x04 | 1 | node_id | 节点标识 |
| 0x05 | 1 | n_antennas | 天线数量 |
| 0x06 | 1 | n_subcarriers | 子载波数量 |
| 0x08 | 2 | freq_mhz | 频率 (MHz) |
| 0x0A | 4 | sequence | 帧序列号 |
| 0x0E | 1 | rssi | 信号强度 (dBm) |
| 0x0F | 1 | noise_floor | 噪声基底 |
| 0x14 | N | I/Q data | 交错 I/Q 样本 |

#### 3.3.2 ESP32 Edge Vitals 协议 (ADR-039)

| 偏移 | 大小 | 字段 | 说明 |
|------|------|------|------|
| 0x00 | 4 | magic | 0xC511_0002 |
| 0x04 | 1 | node_id | 节点标识 |
| 0x05 | 1 | flags | presence/fall/motion 标志 |
| 0x06 | 2 | breathing_raw | 呼吸率 × 100 |
| 0x08 | 4 | heartrate_raw | 心率 × 10000 |
| 0x0C | 1 | rssi | 信号强度 |
| 0x0D | 1 | n_persons | 检测到的人数 |
| 0x10 | 4 | motion_energy | 运动能量 |
| 0x14 | 4 | presence_score | 存在评分 |
| 0x18 | 4 | timestamp_ms | 时间戳 |

#### 3.3.3 WebSocket 感知更新协议

```json
{
  "type": "sensing_update",
  "timestamp": 1712345678.901,
  "source": "esp32",
  "tick": 1234,
  "nodes": [{
    "node_id": 1,
    "rssi_dbm": -45.5,
    "position": [0.0, 0.0, 0.0],
    "amplitude": [12.3, 11.8, ...],
    "subcarrier_count": 56
  }],
  "features": {
    "mean_rssi": -46.2,
    "variance": 0.15,
    "motion_band_power": 0.23,
    "breathing_band_power": 0.45,
    "dominant_freq_hz": 0.25,
    "change_points": 3,
    "spectral_power": 1.82
  },
  "classification": {
    "motion_level": "low",
    "presence": true,
    "confidence": 0.87
  },
  "vital_signs": {
    "breathing_rate_bpm": 15.2,
    "heart_rate_bpm": 72.5,
    "breathing_confidence": 0.92,
    "heartbeat_confidence": 0.78,
    "signal_quality": 0.85
  }
}
```

### 3.4 命令行接口

#### 3.4.1 sensing-server CLI

```bash
# 基础启动
sensing-server --http-port 8080 --ws-port 8765 --udp-port 5005

# 加载预训练模型
sensing-server --model ./data/models/trained.rvf --progressive

# 训练模式
sensing-server --train --dataset ./data/mmfi --dataset-type mmfi --epochs 100

# 自监督预训练 (ADR-024)
sensing-server --pretrain --pretrain-epochs 50

# 提取嵌入向量
sensing-server --embed --model ./data/models/trained.rvf

# 字段模型校准
sensing-server --calibrate

# 多节点位置配置
sensing-server --node-positions "0,0,0;5,0,0;0,5,0"
```

---

## 四、关键代码路径与文件引用

### 4.1 核心类型定义

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-core/src/types.rs` | CSI 帧、姿态估计、关键点类型 |
| `crates/wifi-densepose-core/src/traits.rs` | SignalProcessor、NeuralInference、DataStore trait |
| `crates/wifi-densepose-core/src/error.rs` | CoreError、SignalError、InferenceError、StorageError |

### 4.2 信号处理

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-signal/src/csi_processor.rs` | CSI 预处理、去噪、归一化 |
| `crates/wifi-densepose-signal/src/phase_sanitizer.rs` | 相位解缠绕、异常值移除 |
| `crates/wifi-densepose-signal/src/features.rs` | 特征提取 (幅度、相位、相关性) |
| `crates/wifi-densepose-signal/src/motion.rs` | 运动检测算法 |

### 4.3 服务器与 API

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-sensing-server/src/main.rs` | 主服务器、UDP 接收、WebSocket 广播 |
| `crates/wifi-densepose-sensing-server/src/vital_signs.rs` | 生命体征检测实现 |
| `crates/wifi-densepose-sensing-server/src/rvf_container.rs` | RVF 容器读写 |
| `crates/wifi-densepose-sensing-server/src/rvf_pipeline.rs` | 渐进式加载、HNSW 索引 |

### 4.4 MAT (灾难救援)

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-mat/src/lib.rs` | DisasterResponse 协调器 |
| `crates/wifi-densepose-mat/src/detection/` | 呼吸、心跳、运动检测器 |
| `crates/wifi-densepose-mat/src/localization/` | 三角定位、深度估计 |
| `crates/wifi-densepose-mat/src/alerting/` | 预警生成与分发 |

### 4.5 训练基础设施

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-train/src/trainer.rs` | 训练循环 (tch-backend) |
| `crates/wifi-densepose-train/src/dataset.rs` | MM-Fi / Wi-Pose 数据集加载 |
| `crates/wifi-densepose-train/src/losses.rs` | 姿态估计损失函数 |
| `crates/wifi-densepose-train/src/subcarrier.rs` | 子载波插值与选择 |

### 4.6 WASM 边缘模块

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-wasm-edge/src/lib.rs` | FFI 绑定、事件类型定义 |
| `crates/wifi-densepose-wasm-edge/src/gesture.rs` | 手势检测 (DTW) |
| `crates/wifi-densepose-wasm-edge/src/coherence.rs` | 信号一致性监测 |
| `crates/wifi-densepose-wasm-edge/src/med_*.rs` | 医疗检测模块 |
| `crates/wifi-densepose-wasm-edge/src/sec_*.rs` | 安全检测模块 |

### 4.7 ruv-neural 神经科学工具链

| 文件 | 内容 |
|------|------|
| `crates/ruv-neural/ruv-neural-core/src/brain.rs` | 大脑图谱、脑区定义 |
| `crates/ruv-neural/ruv-neural-core/src/graph.rs` | 脑图结构、连接度量 |
| `crates/ruv-neural/ruv-neural-core/src/topology.rs` | min-cut 结果、拓扑度量 |
| `crates/ruv-neural/ruv-neural-mincut/src/` | Stoer-Wagner、谱分割、多路分割 |

---

## 五、依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `tokio` | 异步运行时 | 1.35 |
| `axum` | Web 框架 (HTTP/WebSocket) | 0.7 |
| `ndarray` | 多维数组计算 | 0.15 |
| `rustfft` | FFT 变换 | 6.1 |
| `tch` | PyTorch Rust 绑定 | 0.14 |
| `ort` | ONNX Runtime | 2.0.0-rc.11 |
| `candle-core` | HuggingFace Candle 推理 | 0.4 |
| `sqlx` | 数据库访问 (PostgreSQL/SQLite) | 0.7 |
| `redis` | 缓存 | 0.24 |
| `serde` | 序列化 | 1.0 |
| `petgraph` | 图算法 | 0.6 |
| `ruvector-*` | RuVector 算法库 | 2.0.x |
| `midstreamer-*` | QUIC 流传输 | 0.1.0 |

### 5.2 硬件交互

| 硬件 | 接口 | 协议 |
|------|------|------|
| ESP32-S3 | UDP Socket | 二进制 CSI 帧 (ADR-018) |
| ESP32-S3 (Edge) | UART/SPI | Edge Vitals (ADR-039) |
| ESP32-S3 (WASM) | FFI | WASM3 运行时 |
| Intel 5300 | PCAP | CSI 工具固件 |
| Nexmon (Broadcom) | PCAP | 自定义固件 |

### 5.3 数据集支持

| 数据集 | 格式 | 用途 |
|--------|------|------|
| MM-Fi | 自定义 HDF5 | 多模态 WiFi 数据集 |
| Wi-Pose | 自定义 | WiFi 姿态估计 |
| Widar3.0 | 自定义 | 人员识别与跟踪 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **unsafe 代码** | `tch` 依赖包含 unsafe FFI | 已隔离在 `tch-backend` feature 后 |
| **WASM 栈溢出** | ESP32 内存有限 (512KB) | 限制递归深度，使用固定大小数组 |
| **浮点精度** | f32/f64 混合使用可能导致误差 | 统一使用 f64 进行内部计算 |
| **CRC32 碰撞** | 内容校验使用 CRC32，非加密安全 | 敏感场景应额外使用 SHA-256 |
| **时序攻击** | 渐进式加载可能泄露模型结构 | 添加随机延迟，统一加载路径 |

### 6.2 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 最大子载波数 | 256 | `MAX_SUBCARRIERS` 常量定义 |
| 最大关键点数 | 17 | COCO 格式 |
| 帧历史容量 | 100 帧 | `FRAME_HISTORY_CAPACITY` |
| 呼吸检测最小样本 | 40 帧 (~2s @ 20Hz) | `MIN_BREATHING_SAMPLES` |
| 心跳检测最小样本 | 30 帧 (~1.5s @ 20Hz) | `MIN_HEARTBEAT_SAMPLES` |
| RVF 段对齐 | 64 字节 | `SEGMENT_ALIGNMENT` |
| HNSW 最大层数 | 无硬性限制 | 受内存限制 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 加速**：当前 FFT 实现为纯 Rust，可考虑使用 `packed_simd` 或 `std::simd` 加速
2. **零拷贝解析**：ESP32 帧解析目前存在多次内存拷贝，可使用 `bytes` crate 实现零拷贝
3. **批处理推理**：当前为单帧推理，应支持批量推理以提升 GPU 利用率

#### 6.3.2 可靠性增强

1. **断线重连**：当前 ESP32 离线检测仅标记状态，应实现自动重连机制
2. **数据校验**：CSI 帧应添加校验和，防止传输错误导致异常值
3. **降级模式**：模型加载失败时应回退到启发式算法，而非完全失效

#### 6.3.3 可观测性

1. **Metrics 导出**：当前仅支持日志，应添加 Prometheus metrics 端点
2. **分布式追踪**：多节点场景应支持 OpenTelemetry 追踪
3. **性能分析**：添加 `pprof` 支持，便于生产环境性能分析

#### 6.3.4 安全加固

1. **输入验证**：ESP32 帧解析应更严格验证边界条件
2. **WASM 沙箱**：WASM 模块应使用 `wasmtime` 的 capability-based 安全模型
3. **模型签名**：RVF 容器应支持 ECDSA 签名，防止模型篡改

#### 6.3.5 代码质量

1. **文档覆盖率**：部分模块缺少文档 (`#![warn(missing_docs)]` 未完全启用)
2. **测试覆盖率**：核心算法测试充分，但边界条件测试不足
3. **错误处理**：部分地方使用 `unwrap()`，应改用 `?` 或显式错误处理

---

## 七、附录

### 7.1 目录结构

```
rust-port/wifi-densepose-rs/
├── Cargo.toml                    # Workspace 定义
├── crates/
│   ├── wifi-densepose-core/      # 核心类型与 trait
│   ├── wifi-densepose-signal/    # 信号处理
│   ├── wifi-densepose-nn/        # 神经网络推理
│   ├── wifi-densepose-sensing-server/  # 主服务器
│   ├── wifi-densepose-mat/       # 灾难救援
│   ├── wifi-densepose-train/     # 训练基础设施
│   ├── wifi-densepose-wasm-edge/ # WASM 边缘模块
│   ├── wifi-densepose-desktop/   # Tauri 桌面应用
│   ├── wifi-densepose-vitals/    # 生命体征检测
│   ├── wifi-densepose-ruvector/  # RuVector 集成
│   └── ruv-neural/               # 神经科学工具链
│       ├── ruv-neural-core/
│       ├── ruv-neural-graph/
│       ├── ruv-neural-mincut/
│       ├── ruv-neural-memory/
│       └── ...
├── data/
│   ├── models/                   # 预训练模型 (.rvf)
│   └── recordings/               # CSI 录制数据
└── docs/
    ├── adr/                      # 架构决策记录
    └── ddd/                      # 领域驱动设计文档
```

### 7.2 关键常量参考

| 常量 | 值 | 位置 |
|------|-----|------|
| `MAX_KEYPOINTS` | 17 | `wifi-densepose-core/src/lib.rs` |
| `MAX_SUBCARRIERS` | 256 | `wifi-densepose-core/src/lib.rs` |
| `DEFAULT_CONFIDENCE_THRESHOLD` | 0.5 | `wifi-densepose-core/src/lib.rs` |
| `SEGMENT_ALIGNMENT` | 64 | `wifi-densepose-sensing-server/src/rvf_container.rs` |
| `SEGMENT_MAGIC` | 0x52564653 | `wifi-densepose-sensing-server/src/rvf_container.rs` |
| `FRAME_HISTORY_CAPACITY` | 100 | `wifi-densepose-sensing-server/src/main.rs` |
| `ESP32_OFFLINE_TIMEOUT` | 5s | `wifi-densepose-sensing-server/src/main.rs` |
| `BREATHING_MIN_HZ` | 0.1 | `wifi-densepose-sensing-server/src/vital_signs.rs` |
| `HEARTBEAT_MAX_HZ` | 2.0 | `wifi-densepose-sensing-server/src/vital_signs.rs` |

---

*文档结束*
