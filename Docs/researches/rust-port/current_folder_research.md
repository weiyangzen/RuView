# rust-port 研究文档

> 研究范围：`/home/sansha/Github/RuView/rust-port/wifi-densepose-rs`
> 执行器：kimi (k2p5)
> 研究日期：2026-04-05

---

## 1. 场景与职责

### 1.1 项目定位

`rust-port` 是 WiFi-DensePose 系统的 Rust 语言移植实现，是一个基于 WiFi 信道状态信息 (CSI) 的人体姿态估计和生命体征检测系统。该项目将原本基于 Python 的实现迁移到 Rust，以获得更好的性能、内存安全性和部署灵活性。

### 1.2 核心应用场景

1. **人体姿态估计 (DensePose)**：通过 WiFi CSI 数据推断人体 17 个关键点 (COCO 格式) 的 2D/3D 位置
2. **灾难救援 (MAT - Mass Casualty Assessment Tool)**：检测废墟下幸存者的呼吸、心跳和移动
3. **实时感知服务器**：接收 ESP32 硬件的 CSI 数据流，提供 WebSocket 实时更新
4. **生命体征监测**：持续监测呼吸率 (6-30 BPM) 和心率 (40-120 BPM)

### 1.3 架构职责分层

```
┌─────────────────────────────────────────────────────────────────┐
│                    应用层 (Applications)                         │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────────┐ │
│  │ sensing-server│ │ MAT API      │  │ Desktop App (Tauri)     │ │
│  │ (实时感知)    │  │ (灾难救援)    │  │ (桌面应用)              │ │
│  └──────┬──────┘  └──────┬───────┘  └───────────┬─────────────┘ │
├─────────┼────────────────┼──────────────────────┼───────────────┤
│         │     领域层 (Domain Layer)              │               │
│  ┌──────┴──────┐  ┌──────┴──────┐  ┌────────────┴────────────┐  │
│  │ wifi-densepose-mat          │  │ wifi-densepose-wifiscan │  │
│  │ - 幸存者检测                │  │ - 多 BSSID WiFi 扫描    │  │
│  │ - 三角定位                  │  │ - 增强感知管道          │  │
│  │ - 分类警报                  │  │ - BSSID 注册表          │  │
│  └──────┬──────┘  └─────────────┘  └─────────────────────────┘  │
├─────────┼──────────────────────────────────────────────────────┤
│         │     处理层 (Processing Layer)                        │
│  ┌──────┴──────────────────────────────────────────────────┐   │
│  │ wifi-densepose-signal                                    │   │
│  │ - CSI 信号处理 (Fresnel 模型、相位解卷绕)                  │   │
│  │ - 特征提取 (多普勒、到达角)                               │   │
│  │ - 运动检测与呼吸提取                                      │   │
│  │ - RuvSense 扩展 (姿态追踪、多静态融合、场模型)             │   │
│  └──────┬──────────────────────────────────────────────────┘   │
├─────────┼──────────────────────────────────────────────────────┤
│         │     基础设施层 (Infrastructure)                      │
│  ┌──────┴──────┐  ┌─────────────┐  ┌─────────────┐  ┌────────┐ │
│  │ wifi-densepose│ │ wifi-densepose│ │ wifi-densepose│ │ wifi-  │ │
│  │ -core        │  │ -nn          │  │ -hardware    │  │ -train │ │
│  │ (核心类型)   │  │ (神经网络)    │  │ (硬件接口)    │  │ (训练) │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 功能目的 | 关键技术 |
|------|---------|---------|
| `wifi-densepose-core` | 提供系统基础类型和 trait 定义 | CSI 帧结构、姿态估计结果、信号处理 trait |
| `wifi-densepose-signal` | CSI 信号处理与特征提取 | FFT、Fresnel 模型、相位解卷绕、Hampel 滤波 |
| `wifi-densepose-mat` | 灾难救援场景的生命体征检测 | 呼吸/心跳检测、三角定位、分类器集成 |
| `wifi-densepose-sensing-server` | 实时感知服务器 | Axum Web 框架、WebSocket、UDP CSI 接收 |
| `wifi-densepose-nn` | 神经网络推理 | ONNX Runtime、PyTorch (tch)、Candle 后端 |
| `wifi-densepose-train` | 模型训练管道 | 损失函数、评估指标、数据集加载 |
| `wifi-densepose-wifiscan` | 多 BSSID WiFi 扫描 | 平台适配器 (Windows/macOS/Linux) |
| `wifi-densepose-vitals` | 生命体征提取 | 带通滤波、零交叉分析、自相关检测 |
| `wifi-densepose-hardware` | 硬件抽象层 | ESP32 CSI 解析器、UDP 聚合器 |
| `wifi-densepose-wasm` | WebAssembly 支持 | wasm-bindgen、浏览器兼容 |
| `wifi-densepose-wasm-edge` | 边缘 WASM 模块 | 60+ 应用场景 (安全、医疗、零售等) |
| `ruv-neural` | 神经网络核心库 | RVF 格式、图神经网络、信号处理 |

### 2.2 关键算法实现

#### 2.2.1 Fresnel 呼吸模型 (`wifi-densepose-signal/src/fresnel.rs`)

基于 Fresnel 区理论建模人体胸部位移对 WiFi 信号的影响：

```rust
/// 第 n 个 Fresnel 区半径计算
/// F_n = sqrt(n * λ * d1 * d2 / (d1 + d2))
pub fn fresnel_radius(&self, n: u32) -> f64 {
    let lambda = self.wavelength(); // λ = c / f
    let d1 = self.d_tx_body;        // TX 到人体距离
    let d2 = self.d_body_rx;        // 人体到 RX 距离
    (n as f64 * lambda * d1 * d2 / (d1 + d2)).sqrt()
}

/// 位移引起的相位变化
/// ΔΦ = 2π * 2Δd / λ  (往返路径变化)
pub fn phase_change(&self, displacement_m: f64) -> f64 {
    2.0 * PI * 2.0 * displacement_m / self.wavelength()
}
```

#### 2.2.2 生命体征检测管道 (`wifi-densepose-vitals`)

四阶段处理管道：
1. **预处理**：EMA 静态分量抑制
2. **呼吸提取**：0.1-0.5 Hz 带通滤波 + 零交叉分析
3. **心率提取**：0.8-2.0 Hz 带通滤波 + 自相关峰值检测
4. **异常检测**：Z-score 分析 + Welford 运行统计

#### 2.2.3 多节点感知融合 (`sensing-server/src/main.rs`)

```rust
/// 每节点状态管理 (issue #249)
struct NodeState {
    frame_history: VecDeque<Vec<f64>>,  // 帧历史
    smoothed_person_score: f64,          // EMA 平滑人员评分
    coherence_score: f64,                // 相干性评分 [0.0, 1.0]
    vital_detector: VitalSignDetector,   // 生命体征检测器
    prev_keypoints: Option<Vec<[f64; 3]>>, // 前一帧关键点 (时序平滑)
    motion_energy_history: VecDeque<f64>, // 运动能量历史
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 帧结构 (`wifi-densepose-core/src/types.rs`)

```rust
/// CSI 数据帧
pub struct CsiFrame {
    pub id: FrameId,                    // UUID 唯一标识
    pub metadata: CsiMetadata,          // 元数据 (时间戳、设备、频段)
    pub data: Array2<Complex64>,        // 复数 CSI 数据 [空间流, 子载波]
    pub amplitude: Array2<f64>,         // 幅度 (复数模)
    pub phase: Array2<f64>,            // 相位 (复数辐角)
}

/// 处理后的信号 (神经网络输入)
pub struct ProcessedSignal {
    pub source_frame_ids: Vec<FrameId>,
    pub timestamp: Timestamp,
    pub amplitude_tensor: Array3<f32>,  // [时间步, 空间流, 子载波]
    pub phase_tensor: Array3<f32>,
    pub features: SignalFeatures,
    pub device_id: DeviceId,
}

/// 姿态估计结果 (COCO 17 关键点)
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub persons: Vec<PersonPose>,       // 多人体支持
    pub confidence: Confidence,
    pub latency_ms: f32,
    pub model_version: String,
}
```

#### 3.1.2 MAT 领域模型 (`wifi-densepose-mat/src/domain/`)

```rust
/// 幸存者实体
pub struct Survivor {
    id: SurvivorId,
    zone_id: ScanZoneId,
    status: SurvivorStatus,
    triage_status: TriageStatus,        // START 协议分类
    vital_signs: VitalSignsHistory,
    location: Option<Coordinates3D>,
    confidence: f64,
}

/// 生命体征读数
pub struct VitalSignsReading {
    pub breathing: Option<BreathingPattern>,    // 呼吸模式
    pub heartbeat: Option<HeartbeatSignature>,  // 心跳特征
    pub movement: MovementProfile,              // 移动特征
    pub confidence: Confidence,
    pub timestamp: DateTime<Utc>,
}

/// 分类结果 (START 协议)
pub enum TriageStatus {
    Immediate,   // 红色 - 立即救治
    Delayed,     // 黄色 - 延迟救治
    Minor,       // 绿色 - 轻伤
    Deceased,    // 黑色 - 死亡
    Unknown,     // 未知
}
```

### 3.2 关键流程

#### 3.2.1 ESP32 CSI 数据接收流程

```
ESP32 设备 → UDP (端口 5005) → parse_esp32_frame() → 
NodeState 更新 → 特征提取 → WebSocket 广播
```

帧格式 (ADR-018，20 字节头部)：
```
[0..3]   magic (0xC511_0001, u32 LE)
[4]      node_id (u8)
[5]      n_antennas (u8)
[6]      n_subcarriers (u8)
[8..9]   freq_mhz (u16 LE)
[10..13] sequence (u32 LE)
[14]     rssi (i8)
[15]     noise_floor (i8)
[16..19] reserved
[20..]   I/Q 数据 (每个子载波 2 字节)
```

#### 3.2.2 检测管道流程 (`wifi-densepose-mat/src/detection/pipeline.rs`)

```rust
pub async fn process_zone(&self, zone: &ScanZone) -> Result<Option<VitalSignsReading>, MatError> {
    // 1. 检查缓冲区数据充足性 (至少 5 秒)
    if !buffer.has_sufficient_data(5.0) {
        return Ok(None);
    }

    // 2. 传统信号处理检测
    let reading = self.detect_from_buffer(&buffer, zone)?;

    // 3. ML 增强 (如果启用)
    let enhanced_reading = if self.config.enable_ml && self.ml_ready() {
        self.enhance_with_ml(reading, &buffer).await?
    } else {
        reading
    };

    // 4. 置信度阈值检查
    if let Some(ref r) = enhanced_reading {
        if r.confidence.value() < self.config.min_confidence {
            return Ok(None);
        }
    }

    Ok(enhanced_reading)
}
```

#### 3.2.3 扫描周期流程 (`DisasterResponse::scan_cycle`)

```rust
async fn scan_cycle(&mut self) -> Result<()> {
    // 1. 遍历所有活动区域
    for zone in event.zones() {
        if zone.status() != &ZoneStatus::Active { continue; }

        // 2. 处理 CSI 数据
        let detection_result = self.detection_pipeline.process_zone(zone).await?;

        if let Some(vital_signs) = detection_result {
            // 3. 集成分类器
            let ensemble_result = self.ensemble_classifier.classify(&vital_signs);

            if ensemble_result.confidence >= self.config.confidence_threshold {
                // 4. 定位估计
                let location = self.localization_service
                    .estimate_position(&vital_signs, zone);

                // 5. 记录检测并发出警报
                let survivor = event.record_detection(zone_id, vital_signs, location)?;
                if survivor.should_alert() {
                    let alert = self.alert_dispatcher.generate_alert(survivor)?;
                    self.alert_dispatcher.dispatch(alert).await?;
                }
            }
        }
    }
    Ok(())
}
```

### 3.3 协议与接口

#### 3.3.1 REST API 端点 (`wifi-densepose-mat/src/api/handlers.rs`)

| 端点 | 方法 | 功能 |
|------|------|------|
| `/api/v1/mat/events` | GET/POST | 灾难事件列表/创建 |
| `/api/v1/mat/events/{id}` | GET | 获取事件详情 |
| `/api/v1/mat/events/{id}/zones` | GET/POST | 扫描区域管理 |
| `/api/v1/mat/events/{id}/survivors` | GET | 幸存者列表 |
| `/api/v1/mat/events/{id}/alerts` | GET | 警报列表 |
| `/api/v1/mat/alerts/{id}/acknowledge` | POST | 确认警报 |
| `/api/v1/mat/scan/csi` | POST | 推送 CSI 数据 |
| `/api/v1/mat/scan/control` | POST | 扫描控制 (启动/停止/暂停) |

#### 3.3.2 WebSocket 消息格式

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
struct SensingUpdate {
    msg_type: String,           // "sensing"
    timestamp: f64,
    source: String,             // "esp32" | "wifi" | "simulate"
    tick: u64,
    nodes: Vec<NodeInfo>,       // 节点信息
    features: FeatureInfo,      // 特征统计
    classification: ClassificationInfo, // 分类结果
    signal_field: SignalField,  // 信号场 (20x20 网格)
    vital_signs: Option<VitalSigns>,    // 生命体征
    persons: Option<Vec<PersonDetection>>, // 多人体检测
    estimated_persons: Option<usize>,   // 估计人数
}
```

### 3.4 核心 Trait 定义

```rust
/// 信号处理器 trait
pub trait SignalProcessor: Send + Sync {
    fn config(&self) -> &SignalProcessorConfig;
    fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    fn force_process(&mut self) -> Result<ProcessedSignal, SignalError>;
}

/// 神经网络推理 trait
pub trait NeuralInference: Send + Sync {
    fn is_ready(&self) -> bool;
    fn load_model(&mut self) -> Result<(), InferenceError>;
    fn infer(&self, signal: &ProcessedSignal) -> Result<PoseEstimate, InferenceError>;
    fn infer_batch(&self, signals: &[ProcessedSignal]) 
        -> Result<Vec<PoseEstimate>, InferenceError>;
}

/// 数据存储 trait
pub trait DataStore: Send + Sync {
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    fn query_csi_frames(&self, options: &QueryOptions) -> Result<Vec<CsiFrame>, StorageError>;
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心类型定义

| 文件路径 | 内容 |
|---------|------|
| `crates/wifi-densepose-core/src/types.rs` | CSI 帧、姿态估计、关键点类型 |
| `crates/wifi-densepose-core/src/traits.rs` | SignalProcessor、NeuralInference、DataStore |
| `crates/wifi-densepose-core/src/error.rs` | CoreError、SignalError、InferenceError、StorageError |

### 4.2 信号处理

| 文件路径 | 内容 |
|---------|------|
| `crates/wifi-densepose-signal/src/csi_processor.rs` | CSI 数据结构和预处理器 |
| `crates/wifi-densepose-signal/src/fresnel.rs` | Fresnel 区呼吸模型 |
| `crates/wifi-densepose-signal/src/phase_sanitizer.rs` | 相位清洗和解卷绕 |
| `crates/wifi-densepose-signal/src/motion.rs` | 运动检测器 |
| `crates/wifi-densepose-signal/src/ruvsense/` | RuvSense 扩展 (姿态追踪、多静态融合) |

### 4.3 MAT (灾难救援)

| 文件路径 | 内容 |
|---------|------|
| `crates/wifi-densepose-mat/src/lib.rs` | DisasterResponse 主协调器 |
| `crates/wifi-densepose-mat/src/detection/pipeline.rs` | 检测管道 |
| `crates/wifi-densepose-mat/src/detection/breathing.rs` | 呼吸检测器 |
| `crates/wifi-densepose-mat/src/detection/heartbeat.rs` | 心跳检测器 |
| `crates/wifi-densepose-mat/src/localization/triangulation.rs` | 三角定位 |
| `crates/wifi-densepose-mat/src/api/handlers.rs` | REST API 处理器 |

### 4.4 感知服务器

| 文件路径 | 内容 |
|---------|------|
| `crates/wifi-densepose-sensing-server/src/main.rs` | Axum 服务器主入口 |
| `crates/wifi-densepose-sensing-server/src/vital_signs.rs` | 生命体征检测器 |
| `crates/wifi-densepose-sensing-server/src/rvf_container.rs` | RVF 模型容器 |

### 4.5 训练基础设施

| 文件路径 | 内容 |
|---------|------|
| `crates/wifi-densepose-train/src/trainer.rs` | 训练循环协调器 |
| `crates/wifi-densepose-train/src/losses.rs` | 损失函数 |
| `crates/wifi-densepose-train/src/metrics.rs` | 评估指标 |
| `crates/wifi-densepose-train/src/dataset.rs` | 数据集加载器 |

### 4.6 测试文件

| 文件路径 | 内容 |
|---------|------|
| `crates/wifi-densepose-mat/tests/integration_adr001.rs` | ADR-001 集成测试 |
| `crates/wifi-densepose-sensing-server/tests/vital_signs_test.rs` | 生命体征检测测试 |
| `crates/wifi-densepose-signal/tests/validation_test.rs` | 信号处理验证测试 |

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `axum` | Web 框架和 WebSocket | 0.7 |
| `tokio` | 异步运行时 | 1.35 |
| `ndarray` | 多维数组和矩阵运算 | 0.15 |
| `ndarray-linalg` | 线性代数 (BLAS) | 0.16 |
| `rustfft` | FFT 变换 | 6.1 |
| `num-complex` | 复数运算 | 0.4 |
| `tch` | PyTorch Rust 绑定 | 0.14 |
| `ort` | ONNX Runtime | 2.0.0-rc.11 |
| `candle-core` | HuggingFace Candle | 0.4 |
| `serde` | 序列化 | 1.0 |
| `chrono` | 时间处理 | 0.4 |
| `uuid` | UUID 生成 | 1.6 |
| `thiserror` | 错误处理 | 1.0 |
| `tracing` | 日志和追踪 | 0.1 |
| `clap` | CLI 解析 | 4.4 |
| `sqlx` | 数据库访问 | 0.7 |
| `redis` | 缓存 | 0.24 |
| `petgraph` | 图算法 | 0.6 |

### 5.2 RuVector 生态依赖

| Crate | 用途 |
|-------|------|
| `ruvector-mincut` | 最小割图算法 |
| `ruvector-attn-mincut` | 注意力加权最小割 |
| `ruvector-temporal-tensor` | 时序张量处理 |
| `ruvector-solver` | 数值求解器 (Neumann) |
| `ruvector-attention` | 注意力机制 |
| `ruvector-crv` | 条件随向量 |
| `ruvector-gnn` | 图神经网络 |

### 5.3 Midstreamer 生态依赖

| Crate | 用途 |
|-------|------|
| `midstreamer-quic` | QUIC 传输 |
| `midstreamer-scheduler` | 任务调度 |
| `midstreamer-temporal-compare` | 时序比较 |
| `midstreamer-attractor` | 吸引子模型 |

### 5.4 硬件接口

| 硬件 | 接口方式 | 协议 |
|------|---------|------|
| ESP32 | UDP 端口 5005 | ADR-018 二进制帧 |
| ESP32-S3 | UDP 端口 5005 | ADR-018 二进制帧 |
| Intel 5300 | 内核模块 | CSI Tool |
| Nexmon | 固件补丁 | Broadcom CSI |

### 5.5 外部系统交互

```
┌─────────────────┐     UDP 5005      ┌─────────────────┐
│   ESP32 设备     │ ────────────────→ │  sensing-server │
│  (CSI 采集)      │                   │  (Rust/Axum)    │
└─────────────────┘                   └────────┬────────┘
                                               │
                         WebSocket 8765        │ HTTP 8080
                                               ↓
┌─────────────────┐                   ┌─────────────────┐
│   Web UI        │ ←──────────────── │   REST API      │
│  (React/Vue)    │                   │   /api/v1/*     │
└─────────────────┘                   └─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 技术风险

| 风险 | 描述 | 影响 | 缓解措施 |
|------|------|------|---------|
| 相位解卷绕失败 | 高噪声环境下相位跳变可能导致解卷绕错误 | 心率检测精度下降 | 使用 Hampel 滤波器预处理 |
| 多径干扰 | 室内环境多径效应可能产生虚假信号 | 误检/漏检 | Fresnel 模型验证 |
| 采样率不匹配 | 不同硬件采样率差异 (100Hz vs 1kHz) | 特征提取失效 | 重采样和标准化处理 |
| 模型漂移 | 环境变化导致预训练模型性能下降 | 检测准确率降低 | 自适应分类器 (ADR-047) |

#### 6.1.2 代码风险

| 风险 | 位置 | 描述 |
|------|------|------|
| `unsafe_code` 使用 | `wifi-densepose-train` | `tch` 依赖需要 FFI，但 crate 本身标记为 `#![forbid(unsafe_code)]` 冲突 |
| 空实现 stub | `wifi-densepose-config/src/lib.rs` | 仅包含 `//! WiFi-DensePose configuration (stub)` |
| 空实现 stub | `wifi-densepose-db/src/lib.rs` | 仅包含 `//! WiFi-DensePose database layer (stub)` |
| 平台适配不完整 | `wifi-densepose-wifiscan` | macOS/Linux 扫描器可能有条件编译问题 |

### 6.2 边界条件

#### 6.2.1 输入边界

```rust
// 呼吸率检测范围: 6-30 BPM (0.1-0.5 Hz)
const BREATHING_MIN_BPM: f64 = 6.0;
const BREATHING_MAX_BPM: f64 = 30.0;

// 心率检测范围: 40-120 BPM (0.67-2.0 Hz)
const HEARTBEAT_MIN_BPM: f64 = 40.0;
const HEARTBEAT_MAX_BPM: f64 = 120.0;

// 最小样本要求
const MIN_BREATHING_SAMPLES: usize = 40;  // 2秒 @ 20Hz
const MIN_HEARTBEAT_SAMPLES: usize = 120; // 6秒 @ 20Hz

// CSI 帧历史容量
const FRAME_HISTORY_CAPACITY: usize = 100; // 约 10-50 秒
```

#### 6.2.2 性能边界

- **目标帧率**: 100 FPS 处理 (sensing-server)
- **WebSocket 广播**: 10 FPS (100ms tick)
- **检测延迟**: 5 秒数据缓冲 (minimum)
- **最大节点数**: 未明确限制，但 HashMap<u8, NodeState> 暗示最多 256 节点

### 6.3 改进建议

#### 6.3.1 架构改进

1. **完成 stub 模块**
   - `wifi-densepose-config`: 实现基于 `config` crate 的配置管理
   - `wifi-densepose-db`: 实现基于 `sqlx` 的数据库持久化

2. **统一错误处理**
   - 当前各 crate 有自己的 Error 类型，建议统一使用 `thiserror` 派生
   - 添加错误链追踪支持

3. **配置热重载**
   - 实现文件监听，支持配置变更无需重启服务

#### 6.3.2 性能优化

1. **SIMD 优化**
   - 信号处理核心循环使用 `packed_simd` 或 `std::simd`
   - FFT 考虑使用 `rustfft` 的 SIMD 特性

2. **内存池**
   - CSI 帧缓冲区使用对象池，减少分配开销

3. **批处理**
   - 神经网络推理支持动态批处理

#### 6.3.3 可靠性增强

1. **健康检查端点**
   ```rust
   // 建议添加
   GET /health
   {
     "status": "healthy",
     "components": {
       "udp_receiver": "ok",
       "websocket": "ok",
       "detection_pipeline": "ok"
     }
   }
   ```

2. **指标导出**
   - 集成 `metrics` crate，支持 Prometheus 导出

3. **优雅关闭**
   - 实现 `tokio::signal` 处理，确保数据持久化

#### 6.3.4 测试增强

1. **模糊测试**
   - 对 CSI 帧解析器使用 `proptest` 进行模糊测试

2. **集成测试覆盖**
   - 当前测试主要基于合成数据，建议添加真实 CSI 数据集测试

3. **性能基准**
   - 建立 CI 性能基准，防止回归

---

## 7. 附录

### 7.1 项目结构概览

```
rust-port/wifi-densepose-rs/
├── Cargo.toml                    # Workspace 定义
├── Cargo.lock                    # 锁定依赖版本
├── crates/
│   ├── wifi-densepose-core/      # 核心类型和 trait
│   ├── wifi-densepose-signal/    # 信号处理
│   ├── wifi-densepose-nn/        # 神经网络推理
│   ├── wifi-densepose-api/       # API 定义 (stub)
│   ├── wifi-densepose-db/        # 数据库层 (stub)
│   ├── wifi-densepose-config/    # 配置管理 (stub)
│   ├── wifi-densepose-hardware/  # 硬件接口
│   ├── wifi-densepose-wasm/      # WASM 支持
│   ├── wifi-densepose-wasm-edge/ # 边缘 WASM 模块
│   ├── wifi-densepose-cli/       # CLI 工具
│   ├── wifi-densepose-mat/       # 灾难救援 MAT
│   ├── wifi-densepose-train/     # 训练基础设施
│   ├── wifi-densepose-sensing-server/  # 感知服务器
│   ├── wifi-densepose-wifiscan/  # WiFi 扫描
│   ├── wifi-densepose-vitals/    # 生命体征提取
│   ├── wifi-densepose-ruvector/  # RuVector 集成
│   ├── wifi-densepose-desktop/   # Tauri 桌面应用
│   └── ruv-neural/               # 神经网络核心库
├── data/
│   ├── models/                   # 训练好的模型 (.rvf)
│   └── recordings/               # CSI 录制数据
├── docs/
│   ├── adr/                      # 架构决策记录
│   └── ddd/                      # DDD 文档
├── examples/                     # 示例代码
└── patches/                      # 补丁目录
```

### 7.2 关键常量汇总

| 常量 | 值 | 位置 | 说明 |
|------|-----|------|------|
| `MAX_KEYPOINTS` | 17 | `wifi-densepose-core/src/lib.rs:74` | COCO 关键点数 |
| `MAX_SUBCARRIERS` | 256 | `wifi-densepose-core/src/lib.rs:77` | 最大子载波数 |
| `DEFAULT_CONFIDENCE_THRESHOLD` | 0.5 | `wifi-densepose-core/src/lib.rs:80` | 默认置信度阈值 |
| `SPEED_OF_LIGHT` | 2.998e8 | `wifi-densepose-signal/src/fresnel.rs:17` | 光速 (m/s) |
| `ESP32_OFFLINE_TIMEOUT` | 5s | `sensing-server/src/main.rs:528` | ESP32 离线超时 |
| `FRAME_HISTORY_CAPACITY` | 100 | `sensing-server/src/main.rs:573` | 帧历史容量 |
| `TEMPORAL_EMA_ALPHA_DEFAULT` | 0.15 | `sensing-server/src/main.rs:336` | EMA 平滑系数 |
| `COHERENCE_LOW_THRESHOLD` | 0.3 | `sensing-server/src/main.rs:340` | 低相干性阈值 |

### 7.3 版本信息

- **Workspace Version**: 0.3.0
- **Rust Edition**: 2021
- **License**: MIT OR Apache-2.0
- **Repository**: https://github.com/ruvnet/wifi-densepose

---

*文档结束*
