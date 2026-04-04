# WiFi-DensePose Rust Port 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 项目定位

WiFi-DensePose Rust Port 是一个基于WiFi信道状态信息(CSI)的人体姿态估计与感知系统，将原始的Python实现迁移到Rust生态系统，以获得更好的性能、内存安全和部署灵活性。

### 1.2 核心场景

| 场景 | 描述 | 关键能力 |
|------|------|----------|
| **人体姿态估计** | 通过WiFi CSI信号推断人体17个关键点的2D/3D坐标 | DensePose神经网络推理 |
| **灾难救援(MAT)** | 检测废墟中幸存者的生命体征(呼吸、心跳、运动) | 多传感器融合、三角定位 |
| **实时感知服务** | 接收ESP32 CSI数据流，实时广播感知结果 | WebSocket、UDP、信号处理 |
| **边缘计算** | 在ESP32-S3上运行WASM模块进行本地推理 | WASM3运行时、no_std |
| **模型训练** | 在MM-Fi/Wi-Pose数据集上训练姿态估计模型 | PyTorch(tch-rs)、数据增强 |

### 1.3 架构分层

```
┌─────────────────────────────────────────────────────────────────┐
│                      应用层 (Applications)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ sensing-server│  │ wifi-densepose-cli│  │ wifi-densepose-desktop│   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                      领域层 (Domain)                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ wifi-densepose-mat│  │ wifi-densepose-train│  │ wifi-densepose-vitals │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                      基础设施层 (Infrastructure)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ wifi-densepose-signal│  │ wifi-densepose-nn   │  │ wifi-densepose-hardware│  │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ wifi-densepose-wifiscan│  │ wifi-densepose-wasm │  │ wifi-densepose-wasm-edge│ │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
├─────────────────────────────────────────────────────────────────┤
│                      核心层 (Core)                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ wifi-densepose-core  │  │ wifi-densepose-ruvector│  │ wifi-densepose-db    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
├─────────────────────────────────────────────────────────────────┤
│                      神经网络层 (Neural)                         │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ ruv-neural (15个子crate: core, graph, mincut, memory等)   │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 CSI信号处理 (wifi-densepose-signal)

**目的**: 将原始WiFi CSI数据转换为可用于神经网络输入的特征表示

**关键功能**:
- **CSI预处理**: 噪声过滤、Hamming窗、幅度归一化 (`csi_processor.rs`)
- **相位消毒**: 相位展开、异常值移除、平滑处理 (`phase_sanitizer.rs`)
- **特征提取**: 幅度特征、相位特征、相关性特征、多普勒特征、功率谱密度 (`features.rs`)
- **运动检测**: 基于方差和能量阈值的人体存在检测 (`motion.rs`)
- **RuVector集成**: 高级信号处理算法，包括Fresnel模型、BVP(血容量脉搏)提取、频谱图分析

**数据流**:
```
Raw CSI (I/Q samples) → Amplitude/Phase extraction → Preprocessing → 
Feature extraction → ProcessedSignal → Neural Network Input
```

#### 2.1.2 神经网络推理 (wifi-densepose-nn)

**目的**: 从处理后的CSI信号中估计人体姿态

**关键功能**:
- **多后端支持**: ONNX Runtime、PyTorch(tch-rs)、Candle
- **DensePose头部**: 身体部位分割(24个部位) + UV坐标回归
- **模态转换器**: CSI特征空间到视觉特征空间的映射
- **推理引擎**: 批处理、GPU加速、模型缓存

**模型结构**:
```
Input: [batch, time_steps, spatial_streams, subcarriers]
  ↓
Modality Translator (CSI → Visual features)
  ↓
DensePose Head
  ├─ Segmentation Branch: [batch, 25, H, W] (24 parts + background)
  └─ UV Regression Branch: [batch, 2, H, W]
  ↓
Output: Body part labels + UV coordinates per pixel
```

#### 2.1.3 灾难救援MAT (wifi-densepose-mat)

**目的**: 在灾难场景下检测和定位幸存者

**关键功能**:
- **生命体征检测**: 呼吸检测(0.1-0.5Hz)、心跳检测、运动分类
- **幸存者定位**: 三角测量、深度估计、位置融合
- **分类分级**: START协议兼容的分诊系统(Immediate/Delayed/Minor/Deceased)
- **警报系统**: 基于优先级的警报生成和分发
- **跟踪系统**: 基于Kalman滤波和CSI指纹的幸存者跟踪

**检测管道**:
```
CSI Data Buffer (30s window)
  ↓
Breathing Detector → BreathingPattern (rate, depth, confidence)
Heartbeat Detector → HeartbeatSignature (rate, confidence)
Movement Classifier → MovementProfile (type, intensity)
  ↓
Ensemble Classifier → VitalSignsReading
  ↓
Localization Service → Coordinates3D
  ↓
Triage Calculator → TriageStatus
  ↓
Alert Dispatcher → Alert
```

#### 2.1.4 感知服务器 (wifi-densepose-sensing-server)

**目的**: 提供实时CSI数据接收、处理和广播服务

**关键功能**:
- **多数据源**: ESP32 UDP流、WiFi扫描、模拟数据
- **实时处理**: 信号场生成、呼吸率估计、运动检测
- **WebSocket广播**: 10fps感知更新推送
- **多节点支持**: 每个ESP32节点独立状态管理
- **RVF容器**: 模型加载/保存、渐进式加载
- **现场模型**: SVD特征值计数、多静态融合

**协议支持**:
- ESP32 CSI帧格式 (magic: 0xC511_0001)
- ESP32生命体征包 (magic: 0xC511_0002)
- ESP32 WASM输出包 (magic: 0xC511_0004)

#### 2.1.5 边缘WASM模块 (wifi-densepose-wasm-edge)

**目的**: 在ESP32-S3上运行轻量级感知算法

**关键功能**:
- **手势检测**: 基于DTW模板匹配的手势识别
- **相干性监控**: 相位相干性评分
- **异常检测**: 信号一致性检查
- **50+专业模块**: 医疗、安全、智能建筑、零售、工业等场景

**Host API** (从CSI命名空间导入):
```rust
// 数据获取
fn csi_get_phase(subcarrier: i32) -> f32;
fn csi_get_amplitude(subcarrier: i32) -> f32;
fn csi_get_bpm_breathing() -> f32;
fn csi_get_bpm_heartrate() -> f32;
fn csi_get_presence() -> i32;
fn csi_get_motion_energy() -> f32;

// 事件输出
fn csi_emit_event(event_type: i32, value: f32);
fn csi_log(ptr: i32, len: i32);
```

#### 2.1.6 训练基础设施 (wifi-densepose-train)

**目的**: 在真实数据集上训练WiFi-DensePose模型

**关键功能**:
- **数据集支持**: MM-Fi、Wi-Pose、合成数据
- **子载波插值**: 处理不同硬件的子载波数量差异
- **MERIDIAN域适应**: 跨环境迁移学习
- **损失函数**: 关键点损失、DensePose损失、迁移损失
- **评估指标**: PCK@0.2、OKS、mAP

**训练流程**:
```
TrainingConfig → Trainer
  ↓
DataLoader → CsiDataset (MmFiDataset | SyntheticCsiDataset)
  ↓
Subcarrier Interpolation → [B, T*n_tx*n_rx, n_sub]
  ↓
Model Forward (tch-rs) → Keypoint Heatmaps
  ↓
Loss Computation → AdamW Optimizer
  ↓
Validation (PCK/OKS) → Checkpoint Saving
```

#### 2.1.7 RuVector神经网络 (ruv-neural)

**目的**: 提供大脑拓扑分析和神经信号处理的基础设施

**核心子crate**:
- **ruv-neural-core**: 基础类型(Atlas、BrainRegion、BrainGraph、NeuralEmbedding)
- **ruv-neural-graph**: 图构造、谱分析、PageRank影响分析
- **ruv-neural-mincut**: 动态最小割、多路分割、Stoer-Wagner算法
- **ruv-neural-memory**: HNSW索引、纵向记忆、会话存储
- **ruv-neural-embed**: Node2Vec、谱嵌入、时序嵌入
- **ruv-neural-signal**: 滤波、希尔伯特变换、频谱分析、连通性度量
- **ruv-neural-decoder**: KNN解码器、阈值解码器、临床状态解码
- **ruv-neural-wasm**: WASM绑定用于浏览器可视化

---

## 3. 具体技术实现

### 3.1 关键数据类型

#### 3.1.1 CSI数据类型 (wifi-densepose-core)

```rust
/// CSI帧 - 原始信道测量
pub struct CsiFrame {
    pub id: FrameId,                    // UUID
    pub metadata: CsiMetadata,          // 时间戳、设备ID、频段等
    pub data: Array2<Complex64>,        // [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,         // 幅度
    pub phase: Array2<f64>,             // 相位(弧度)
}

/// 处理后的信号 - 神经网络输入
pub struct ProcessedSignal {
    pub source_frame_ids: Vec<FrameId>,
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
    pub persons: Vec<PersonPose>,       // 多个人体
    pub confidence: Confidence,
    pub latency_ms: f32,
    pub model_version: String,
}

/// 人体姿态 (COCO格式: 17个关键点)
pub struct PersonPose {
    pub id: Option<u32>,
    pub keypoints: [Option<Keypoint>; 17],  // Nose, Eyes, Ears, Shoulders...
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}
```

#### 3.1.2 MAT领域类型 (wifi-densepose-mat)

```rust
/// 幸存者实体
pub struct Survivor {
    id: SurvivorId,
    metadata: SurvivorMetadata,
    status: SurvivorStatus,
    vital_signs_history: Vec<VitalSignsReading>,
    location_history: Vec<(Coordinates3D, LocationUncertainty)>,
    triage_status: TriageStatus,
}

/// 生命体征读数
pub struct VitalSignsReading {
    timestamp: Timestamp,
    breathing: Option<BreathingPattern>,    // 呼吸模式
    heartbeat: Option<HeartbeatSignature>,  // 心跳特征
    movement: MovementProfile,              // 运动特征
    confidence: Confidence,
}

/// 灾难事件聚合根
pub struct DisasterEvent {
    id: DisasterEventId,
    disaster_type: DisasterType,  // Earthquake, Flood, Collapse...
    location: geo::Point<f64>,
    zones: Vec<ScanZone>,
    survivors: Vec<Survivor>,
    status: EventStatus,
}
```

#### 3.1.3 神经网络类型 (wifi-densepose-nn)

```rust
/// 推理引擎
pub struct InferenceEngine<B: Backend> {
    backend: B,
    options: InferenceOptions,
    stats: Arc<RwLock<InferenceStats>>,
}

/// DensePose输出
pub struct DensePoseOutput {
    pub segmentation: Tensor,      // [batch, 25, H, W]
    pub uv_coordinates: Tensor,    // [batch, 2, H, W]
    pub confidence: Option<ConfidenceScores>,
}

/// 推理选项
pub struct InferenceOptions {
    pub batch_size: usize,
    pub use_gpu: bool,
    pub gpu_device_id: usize,
    pub num_threads: usize,
    pub optimize: bool,
    pub memory_limit: usize,
    pub profiling: bool,
}
```

### 3.2 关键算法实现

#### 3.2.1 呼吸率估计 (Goertzel算法)

```rust
/// 从CSI帧历史估计呼吸率(0.1-0.5Hz)
fn estimate_breathing_rate_hz(
    frame_history: &VecDeque<Vec<f64>>, 
    sample_rate_hz: f64
) -> f64 {
    // 1. 构建标量时间序列: 每帧的平均幅度
    let series: Vec<f64> = frame_history.iter()
        .map(|amps| amps.iter().sum::<f64>() / amps.len() as f64)
        .collect();
    
    // 2. 去均值
    let mean_s = series.iter().sum::<f64>() / series.len() as f64;
    let detrended: Vec<f64> = series.iter().map(|x| x - mean_s).collect();
    
    // 3. Goertzel算法在9个候选频率上计算功率
    let n_candidates = 9;
    let f_low = 0.1f64;  // 6 breaths/min
    let f_high = 0.5f64; // 30 breaths/min
    
    for i in 0..n_candidates {
        let freq = f_low + (f_high - f_low) * i as f64 / (n_candidates - 1) as f64;
        let omega = 2.0 * PI * freq / sample_rate_hz;
        let coeff = 2.0 * omega.cos();
        
        // Goertzel递归
        let mut s_prev2 = 0.0f64;
        let mut s_prev1 = 0.0f64;
        for &x in &detrended {
            let s = x + coeff * s_prev1 - s_prev2;
            s_prev2 = s_prev1;
            s_prev1 = s;
        }
        
        // 计算功率
        let power = s_prev2 * s_prev2 + s_prev1 * s_prev1 - coeff * s_prev1 * s_prev2;
        // 选择最大功率的频率...
    }
}
```

#### 3.2.2 多普勒特征提取

```rust
impl DopplerFeatures {
    pub fn from_csi_history(history: &[CsiData], sampling_rate: f64) -> Self {
        let num_samples = history.len();
        let num_subcarriers = history[0].num_subcarriers;
        
        let mut fft_planner = FftPlanner::new();
        let fft = fft_planner.plan_fft_forward(num_samples);
        
        // 对每个子载波计算FFT
        for j in 0..num_subcarriers {
            let mut buffer: Vec<Complex64> = history
                .iter()
                .map(|csi| Complex64::new(csi.amplitude[[0, j]], 0.0))
                .collect();
            
            fft.process(&mut buffer);
            
            // 寻找峰值频率(跳过DC分量)
            let (max_idx, max_mag) = find_peak_except_dc(&buffer);
            
            // 转换为频率
            let freq_resolution = sampling_rate / num_samples as f64;
            let doppler_freq = if max_idx <= num_samples / 2 {
                max_idx as f64 * freq_resolution
            } else {
                (max_idx as i64 - num_samples as i64) as f64 * freq_resolution
            };
            
            shifts[j] = doppler_freq;
        }
        
        // 计算统计量...
    }
}
```

#### 3.2.3 信号场生成

```rust
/// 生成反映运动和信号变化的信号场
fn generate_signal_field(
    motion_score: f64,
    breathing_rate_hz: f64,
    signal_quality: f64,
    subcarrier_variances: &[f64],
) -> SignalField {
    let grid = 20usize;
    let mut values = vec![0.0f64; grid * grid];
    let center = (grid as f64 - 1.0) / 2.0;
    
    // 1. 归一化子载波方差
    let max_var = subcarrier_variances.iter().cloned().fold(0.0f64, f64::max);
    let norm_factor = if max_var > 1e-9 { max_var } else { 1.0 };
    
    // 2. 每个子载波对网格的贡献
    let n_sub = subcarrier_variances.len();
    for (k, &var) in subcarrier_variances.iter().enumerate() {
        let weight = (var / norm_factor) * motion_score;
        
        // 子载波索引映射到角度
        let angle = (k as f64 / n_sub as f64) * 2.0 * PI;
        let radius = center * 0.8 * weight.sqrt();
        let hx = center + radius * angle.cos();
        let hz = center + radius * angle.sin();
        
        // 高斯斑点贡献
        for z in 0..grid {
            for x in 0..grid {
                let dist2 = (x as f64 - hx).powi(2) + (z as f64 - hz).powi(2);
                let spread = (0.5 + weight * 2.0).max(0.5);
                values[z * grid + x] += weight * (-dist2 / (2.0 * spread.powi(2))).exp();
            }
        }
    }
    
    // 3. 添加呼吸环
    if breathing_rate_hz > 0.05 {
        let ring_r = center * 0.55;
        // ...
    }
    
    // 4. 归一化到[0, 1]
    let field_max = values.iter().cloned().fold(0.0f64, f64::max);
    for v in &mut values {
        *v = (*v / field_max).clamp(0.0, 1.0);
    }
    
    SignalField { grid_size: [grid, 1, grid], values }
}
```

### 3.3 协议与通信

#### 3.3.1 ESP32 CSI帧格式 (ADR-018)

```
[0..3]   magic (u32 LE)          = 0xC511_0001
[4]      node_id (u8)
[5]      n_antennas (u8)
[6]      n_subcarriers (u8)
[8..9]   freq_mhz (u16 LE)
[10..13] sequence (u32 LE)
[14]     rssi (i8)
[15]     noise_floor (i8)
[16..19] reserved
[20..]   I/Q data (i8 pairs)
```

#### 3.3.2 QUIC传输层 (ADR-032a)

```rust
/// 流映射
const STREAM_BEACON: u64 = 0;    // 同步信标 (Coordinator -> Nodes)
const STREAM_CSI: u64 = 1;       // CSI帧 (Nodes -> Aggregator)
const STREAM_CONTROL: u64 = 2;   // 控制平面 (双向)

/// 安全模式
enum SecurityMode {
    ManualCrypto,      // UDP + HMAC-SHA256 + SipHash-2-4
    QuicTransport,     // QUIC + TLS 1.3
}

/// 消息类型
enum MessageType {
    Beacon = 0x01,
    CsiFrame = 0x02,
    Control = 0x03,
    Heartbeat = 0x04,
    KeyRotation = 0x05,
}

/// 帧格式
/// [0]      message_type (u8)
/// [1..5]   payload_len  (LE u32)
/// [5..5+N] payload      (N bytes)
```

#### 3.3.3 WebSocket感知更新

```rust
#[derive(Serialize, Deserialize)]
struct SensingUpdate {
    msg_type: String,           // "sensing"
    timestamp: f64,
    source: String,             // "esp32", "wifi", "simulate"
    tick: u64,
    nodes: Vec<NodeInfo>,
    features: FeatureInfo,      // mean_rssi, variance, motion_band_power...
    classification: ClassificationInfo,  // motion_level, presence, confidence
    signal_field: SignalField,
    vital_signs: Option<VitalSigns>,     // breathing_rate, heart_rate
    persons: Option<Vec<PersonDetection>>, // 多人检测
    estimated_persons: Option<usize>,
}
```

### 3.4 训练配置

```rust
pub struct TrainingConfig {
    // 数据参数
    pub num_subcarriers: usize,      // 子载波数量 (默认: 64)
    pub window_frames: usize,        // 时间窗口 (默认: 10)
    pub num_antennas_tx: usize,      // 发射天线数
    pub num_antennas_rx: usize,      // 接收天线数
    
    // 模型参数
    pub backbone_channels: usize,    // 主干通道数 (默认: 256)
    pub heatmap_size: usize,         // 热力图尺寸 (默认: 64)
    
    // 训练参数
    pub num_epochs: usize,           // 训练轮数 (默认: 100)
    pub batch_size: usize,           // 批大小 (默认: 16)
    pub learning_rate: f64,          // 学习率 (默认: 1e-3)
    pub weight_decay: f64,           // 权重衰减 (默认: 1e-4)
    pub grad_clip_norm: f64,         // 梯度裁剪 (默认: 1.0)
    
    // 损失权重
    pub lambda_kp: f32,              // 关键点损失权重
    pub lambda_dp: f32,              // DensePose损失权重
    pub lambda_tr: f32,              // 迁移损失权重
    
    // 调度参数
    pub warmup_epochs: usize,        // 预热轮数
    pub lr_milestones: Vec<usize>,   // 学习率衰减点
    pub lr_gamma: f64,               // 学习率衰减因子
    pub early_stopping_patience: usize, // 早停耐心值
    
    // 硬件参数
    pub use_gpu: bool,
    pub gpu_device_id: u32,
    pub seed: u64,                   // 随机种子
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心类型定义

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-core/src/types.rs` | CsiFrame, ProcessedSignal, PoseEstimate, PersonPose, Keypoint |
| `crates/wifi-densepose-core/src/traits.rs` | SignalProcessor, NeuralInference, DataStore traits |
| `crates/wifi-densepose-core/src/error.rs` | CoreError, SignalError, InferenceError, StorageError |

### 4.2 信号处理

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-signal/src/csi_processor.rs` | CsiData, CsiProcessor, CsiPreprocessor |
| `crates/wifi-densepose-signal/src/features.rs` | AmplitudeFeatures, PhaseFeatures, DopplerFeatures, PowerSpectralDensity |
| `crates/wifi-densepose-signal/src/motion.rs` | MotionDetector, HumanDetectionResult |
| `crates/wifi-densepose-signal/src/phase_sanitizer.rs` | PhaseSanitizer, UnwrappingMethod |

### 4.3 神经网络

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-nn/src/inference.rs` | InferenceEngine, Backend trait, InferenceOptions |
| `crates/wifi-densepose-nn/src/densepose.rs` | DensePoseHead, DensePoseConfig, DensePoseOutput |
| `crates/wifi-densepose-nn/src/translator.rs` | ModalityTranslator, TranslatorConfig |
| `crates/wifi-densepose-nn/src/tensor.rs` | Tensor, TensorShape |

### 4.4 MAT灾难救援

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-mat/src/lib.rs` | DisasterResponse, DisasterConfig, MatError |
| `crates/wifi-densepose-mat/src/detection/pipeline.rs` | DetectionPipeline, VitalSignsDetector |
| `crates/wifi-densepose-mat/src/detection/breathing.rs` | BreathingDetector |
| `crates/wifi-densepose-mat/src/detection/heartbeat.rs` | HeartbeatDetector |
| `crates/wifi-densepose-mat/src/domain/survivor.rs` | Survivor, SurvivorId, SurvivorStatus |
| `crates/wifi-densepose-mat/src/domain/vital_signs.rs` | VitalSignsReading, BreathingPattern, HeartbeatSignature |
| `crates/wifi-densepose-mat/src/tracking/tracker.rs` | SurvivorTracker, TrackId |

### 4.5 感知服务器

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-sensing-server/src/main.rs` | Axum服务器、UDP接收、WebSocket广播 |
| `crates/wifi-densepose-sensing-server/src/vital_signs.rs` | VitalSignDetector, VitalSigns |
| `crates/wifi-densepose-sensing-server/src/rvf_container.rs` | RvfBuilder, RvfReader, RvfContainerInfo |

### 4.6 硬件接口

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-hardware/src/lib.rs` | CsiFrame, CsiMetadata, Esp32CsiParser |
| `crates/wifi-densepose-hardware/src/esp32/quic_transport.rs` | QuicTransportHandle, QuicTransportConfig |
| `crates/wifi-densepose-hardware/src/esp32/tdm.rs` | TdmSchedule, TdmCoordinator |

### 4.7 WASM边缘

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-wasm-edge/src/lib.rs` | Host API FFI、事件类型常量、默认入口点 |
| `crates/wifi-densepose-wasm-edge/src/gesture.rs` | GestureDetector |
| `crates/wifi-densepose-wasm-edge/src/coherence.rs` | CoherenceMonitor |

### 4.8 训练

| 文件 | 内容 |
|------|------|
| `crates/wifi-densepose-train/src/trainer.rs` | Trainer, TrainResult, EpochLog |
| `crates/wifi-densepose-train/src/config.rs` | TrainingConfig |
| `crates/wifi-densepose-train/src/dataset.rs` | CsiDataset, MmFiDataset, SyntheticCsiDataset |
| `crates/wifi-densepose-train/src/subcarrier.rs` | interpolate_subcarriers, select_subcarriers_by_variance |
| `crates/wifi-densepose-train/src/losses.rs` | WiFiDensePoseLoss, LossWeights |
| `crates/wifi-densepose-train/src/metrics.rs` | MetricsAccumulator, MetricsResult |

### 4.9 RuVector神经网络

| 文件 | 内容 |
|------|------|
| `crates/ruv-neural/ruv-neural-core/src/lib.rs` | 核心类型导出 |
| `crates/ruv-neural/ruv-neural-core/src/brain.rs` | Atlas, BrainRegion, Parcellation |
| `crates/ruv-neural/ruv-neural-core/src/graph.rs` | BrainGraph, BrainEdge, ConnectivityMetric |
| `crates/ruv-neural/ruv-neural-core/src/topology.rs` | MincutResult, CognitiveState, TopologyMetrics |
| `crates/ruv-neural/ruv-neural-mincut/src/lib.rs` | DynamicMinCut, multiway_partition |
| `crates/ruv-neural/ruv-neural-memory/src/hnsw.rs` | HnswIndex, 近似最近邻搜索 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| Crate | 用途 |
|-------|------|
| `ndarray` | 多维数组、矩阵运算 |
| `ndarray-linalg` | 线性代数运算(OpenBLAS后端) |
| `rustfft` | 快速傅里叶变换 |
| `num-complex` | 复数运算 |
| `tch` | PyTorch Rust绑定(训练) |
| `ort` | ONNX Runtime推理 |
| `candle-core` | HuggingFace Candle推理框架 |
| `axum` | HTTP/WebSocket服务器 |
| `tokio` | 异步运行时 |
| `serde`/`serde_json` | 序列化/反序列化 |
| `sqlx` | 数据库访问(PostgreSQL/SQLite) |
| `redis` | 缓存 |
| `petgraph` | 图算法 |
| `midstreamer-quic` | QUIC传输层 |
| `ruvector-*` | RuVector神经网络库 |

### 5.2 内部依赖关系

```
wifi-densepose-core (基础类型)
  ↑
  ├── wifi-densepose-signal (信号处理)
  ├── wifi-densepose-nn (神经网络)
  ├── wifi-densepose-hardware (硬件接口)
  ├── wifi-densepose-db (数据存储)
  └── wifi-densepose-config (配置)
        ↑
        ├── wifi-densepose-mat (MAT救援)
        ├── wifi-densepose-vitals (生命体征)
        ├── wifi-densepose-train (训练)
        ├── wifi-densepose-sensing-server (感知服务)
        ├── wifi-densepose-wasm (WASM绑定)
        └── wifi-densepose-cli (CLI工具)

ruv-neural-core (神经网络基础)
  ↑
  ├── ruv-neural-graph (图算法)
  ├── ruv-neural-mincut (最小割)
  ├── ruv-neural-memory (记忆存储)
  ├── ruv-neural-embed (嵌入学习)
  ├── ruv-neural-signal (信号处理)
  └── ...
```

### 5.3 硬件交互

| 硬件 | 接口 | 协议 |
|------|------|------|
| ESP32/ESP32-S3 | UDP (port 5005) | ADR-018二进制帧 |
| ESP32-S3 (WASM) | WASM3运行时 | ADR-040 Tier 3 |
| Intel 5300 | pcap/libpcap | 自定义CSI头 |
| WiFi网卡(Windows) | netsh wlan | 文本解析 |
| WiFi网卡(macOS) | CoreWLAN | Swift桥接 |
| WiFi网卡(Linux) | iw/iwlist | 文本解析 |

### 5.4 数据流

```
┌─────────────┐    UDP/QUIC    ┌──────────────────┐    WebSocket    ┌─────────┐
│ ESP32 Nodes │ ─────────────→ │ sensing-server   │ ──────────────→ │   UI    │
└─────────────┘                └──────────────────┘                 └─────────┘
                                      │
                                      ↓
                              ┌───────────────┐
                              │ Signal Proc.  │
                              │ (breathing,   │
                              │  motion, HR)  │
                              └───────────────┘
                                      │
                                      ↓
                              ┌───────────────┐
                              │ Model Infer.  │
                              │ (if loaded)   │
                              └───────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 技术风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| **内存安全** | tch-rs依赖内部使用unsafe FFI | 隔离在独立crate，使用feature gate |
| **实时性** | 信号处理延迟可能影响响应 | 使用tokio::time，设置deadline |
| **模型兼容性** | ONNX模型版本不匹配 | 使用ort 2.0+，验证模型版本 |
| **硬件多样性** | 不同WiFi芯片CSI格式差异 | 子载波插值，硬件抽象层 |
| **WASM限制** | no_std环境功能受限 | 条件编译，host API扩展 |

### 6.2 边界条件

| 边界 | 限制 | 处理策略 |
|------|------|----------|
| **最小数据量** | 呼吸检测需至少5秒数据 | 返回None，等待累积 |
| **最大深度** | 废墟穿透深度有限(<10m) | 多节点部署，信号增强 |
| **多人检测** | 单ESP32最多3人 | 多节点融合，Eigenvalue计数 |
| **帧率** | ESP32约20Hz | 时间戳同步，插值补偿 |
| **子载波数** | 不同芯片差异大(52-256) | 插值到统一维度 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD加速**: 对信号处理中的FFT、卷积使用SIMD指令
2. **批处理推理**: 积累多帧后批量推理，提高GPU利用率
3. **内存池**: 避免CSI帧频繁分配/释放
4. **零拷贝**: UDP接收后直接解析，减少数据拷贝

#### 6.3.2 功能扩展

1. **多模态融合**: 集成雷达、红外传感器数据
2. **联邦学习**: 边缘设备本地训练，聚合更新
3. **数字孪生**: 3D场景重建，可视化信号传播
4. **自适应阈值**: 根据环境噪声自动调整检测阈值

#### 6.3.3 代码质量

1. **测试覆盖**: 当前测试主要集中在单元测试，需增加集成测试
2. **文档完善**: 部分模块缺少示例代码
3. **错误处理**: 统一错误类型，提供更好的上下文
4. **性能基准**: 建立持续的性能基准测试

#### 6.3.4 部署优化

1. **容器化**: 提供Docker镜像，简化部署
2. **配置管理**: 支持热更新配置，无需重启
3. **监控指标**: 集成Prometheus指标导出
4. **日志聚合**: 结构化日志，支持ELK/Loki

---

## 7. 总结

WiFi-DensePose Rust Port是一个功能完善的CSI-based感知系统，涵盖了从硬件接口、信号处理、神经网络推理到应用层的完整技术栈。其核心优势包括：

1. **性能**: Rust的零成本抽象和内存安全保证
2. **模块化**: 清晰的crate分层，便于维护和扩展
3. **多平台**: 支持桌面、服务器、边缘设备(ESP32)
4. **多场景**: 姿态估计、灾难救援、智能建筑等
5. **生态集成**: 与PyTorch、ONNX、RuVector等生态无缝集成

关键改进方向应聚焦于性能优化、测试覆盖和部署便利性。
