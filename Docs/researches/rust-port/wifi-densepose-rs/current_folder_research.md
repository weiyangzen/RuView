# WiFi-DensePose Rust Port 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 项目定位

WiFi-DensePose Rust Port 是一个基于 WiFi 信道状态信息 (CSI) 的人体姿态估计系统的 Rust 实现。该系统利用 WiFi 信号在 2.4GHz/5GHz/6GHz 频段的信道状态变化来推断人体位置、姿态和生命体征，无需专用摄像头或传感器。

### 1.2 核心职责

| 职责域 | 描述 |
|--------|------|
| **信号处理** | CSI 数据预处理、噪声过滤、相位解缠绕、特征提取 |
| **姿态估计** | 基于神经网络的 DensePose 风格人体姿态推断 |
| **生命体征** | 呼吸率、心率检测，异常状况识别 |
| **多节点融合** | 多 ESP32 节点的 CSI 数据融合与定位 |
| **边缘计算** | ESP32-S3 上的 WASM 边缘推理支持 |
| **灾难救援** | MAT (Mass Casualty Assessment Tool) 幸存者检测 |

### 1.3 架构层级

```
┌─────────────────────────────────────────────────────────────────┐
│                    Application Layer                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ Sensing     │  │ Desktop App │  │ Training Pipeline       │  │
│  │ Server      │  │ (Tauri)     │  │ (PyTorch/tch)           │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
├─────────┼────────────────┼─────────────────────┼────────────────┤
│         │                │                     │                │
│  ┌──────▼────────────────▼─────────────────────▼────────────┐   │
│  │                 Domain Layer (MAT/Detection)              │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │   │
│  │  │ Survivor │  │ Triage   │  │ Alerting │  │ Tracking │  │   │
│  │  │ Detection│  │ Service  │  │ Dispatcher│  │ (Kalman) │  │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                    Inference Layer                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ ONNX Runtime│  │ Candle      │  │ tch (PyTorch)           │  │
│  │ Backend     │  │ Backend     │  │ Backend                 │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                    Signal Processing Layer                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ CSI         │  │ Feature     │  │ Motion Detection        │  │
│  │ Processor   │  │ Extractor   │  │ (Human Presence)        │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                    Hardware Interface Layer                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ ESP32 Parser│  │ UDP Aggregator│  │ WiFi Scanner (BSSID)  │  │
│  │ (ADR-018)   │  │ (TDM/QUIC)   │  │ Pipeline               │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 CSI 信号处理 (`wifi-densepose-signal`)

| 功能 | 目的 | 关键算法 |
|------|------|----------|
| `CsiProcessor` | 原始 CSI 数据预处理 | 噪声过滤、Hamming 窗、归一化 |
| `PhaseSanitizer` | 相位数据清洗 | 相位解缠绕、异常值移除 |
| `FeatureExtractor` | 特征提取 | 振幅/相位/相关性/多普勒/PSD |
| `MotionDetector` | 人体存在检测 | 方差/相关性/相位多维度评分 |
| `subcarrier_selection` | 子载波选择 | 基于方差的敏感子载波筛选 |

#### 2.1.2 神经网络推理 (`wifi-densepose-nn`)

| 功能 | 目的 | 技术要点 |
|------|------|----------|
| `InferenceEngine` | 统一推理引擎 | 支持 ONNX/Candle/tch 多后端 |
| `DensePoseHead` | 身体部位分割 | UV 坐标回归 (24 个身体部位) |
| `ModalityTranslator` | CSI 到视觉特征转换 | 跨模态特征映射 |
| `Tensor` | 张量抽象 | 多后端张量统一接口 |

#### 2.1.3 生命体征检测 (`wifi-densepose-vitals`)

| 功能 | 目的 | 技术要点 |
|------|------|----------|
| `CsiVitalPreprocessor` | 静态成分抑制 | EMA 滤波 |
| `BreathingExtractor` | 呼吸率提取 | 0.1-0.5 Hz 带通滤波 + 过零检测 |
| `HeartRateExtractor` | 心率提取 | 0.8-2.0 Hz 带通 + 自相关峰值检测 |
| `VitalAnomalyDetector` | 异常检测 | Z-score + Welford 运行统计 |

#### 2.1.4 灾难救援 MAT (`wifi-densepose-mat`)

| 功能 | 目的 | 技术要点 |
|------|------|----------|
| `DisasterResponse` | 灾难响应协调 | 多区域扫描、事件存储 |
| `VitalSignsDetector` | 生命体征检测 | 呼吸/心跳/运动集成检测 |
| `Triangulator` | 幸存者定位 | 三角测量 + 深度估计 |
| `AlertDispatcher` | 告警分发 | 优先级计算、多渠道通知 |
| `SurvivorTracker` | 幸存者跟踪 | Kalman 滤波、CSI 指纹 |

#### 2.1.5 感知服务器 (`wifi-densepose-sensing-server`)

| 功能 | 目的 | 技术要点 |
|------|------|----------|
| UDP 接收器 | ESP32 CSI 数据接收 | 端口 5005，ADR-018 二进制协议 |
| WebSocket 广播 | 实时数据推送 | 端口 8765，JSON 格式 |
| HTTP API | RESTful 接口 | 端口 8080，UI 静态文件服务 |
| `VitalSignDetector` | 实时生命体征 | Goertzel 算法呼吸检测 |
| `PoseTracker` | 姿态跟踪 | Kalman 滤波多节点融合 |

#### 2.1.6 WASM 边缘计算 (`wifi-densepose-wasm-edge`)

| 功能 | 目的 | 技术要点 |
|------|------|----------|
| 手势检测 | 边缘手势识别 | DTW 模板匹配 |
| 一致性监控 | 信号质量评估 | 相位相量分析 |
| 异常检测 | 信号一致性检查 | 实时异常识别 |
| 医疗模块 | 健康监测 | 睡眠呼吸暂停、心律失常检测 |
| 安全模块 | 安防监控 | 入侵检测、尾随检测 |

---

## 3. 具体技术实现

### 3.1 关键数据流

#### 3.1.1 CSI 数据处理流程

```
ESP32 CSI Frame (UDP)
    │
    ▼
┌─────────────────┐
│ parse_esp32_frame│  解析 ADR-018 二进制协议 (magic: 0xC511_0001)
│ (20 bytes header)│  node_id, n_antennas, n_subcarriers, I/Q data
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ CsiPreprocessor │  1. 噪声过滤 (dB 阈值)
│                 │  2. Hamming 窗应用
│                 │  3. 振幅归一化 (单位方差)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ FeatureExtractor│  提取 5 类特征:
│                 │  - AmplitudeFeatures: mean, variance, peak, RMS
│                 │  - PhaseFeatures: difference, variance, gradient, coherence
│                 │  - CorrelationFeatures: 天线间相关矩阵
│                 │  - DopplerFeatures: FFT 频移分析
│                 │  - PSD: 功率谱密度
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ MotionDetector  │  运动评分计算:
│                 │  score = 0.4*variance + 0.3*correlation + 0.3*phase
│                 │  (带多普勒时: 0.3*var + 0.2*corr + 0.2*phase + 0.3*doppler)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ HumanDetection  │  人体存在判定 + 时序平滑 (EMA)
└─────────────────┘
```

#### 3.1.2 生命体征检测流程

```
CSI Frame History (100 frames)
    │
    ▼
┌─────────────────────┐
│ CsiVitalPreprocessor │  EMA 静态抑制: residual = raw - ema_mean
│ (α = 0.05)          │
└──────────┬──────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌──────────┐ ┌──────────┐
│ Breathing│ │ HeartRate│
│ Extractor│ │ Extractor│
│          │ │          │
│ 0.1-0.5Hz│ │ 0.8-2.0Hz│
│ 带通滤波  │ │ 带通滤波  │
│ 过零检测  │ │ 自相关峰值│
└────┬─────┘ └────┬─────┘
     │            │
     ▼            ▼
┌─────────────────────┐
│ VitalAnomalyDetector│  Z-score 异常检测
│                     │  - 呼吸暂停 (apnea)
│                     │  - 心动过速/过缓 (tachycardia/bradycardia)
└─────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 核心类型定义 (`wifi-densepose-core/src/types.rs`)

```rust
/// CSI 帧数据
pub struct CsiFrame {
    pub id: FrameId,                    // UUID v4
    pub metadata: CsiMetadata,          // 时间戳、设备ID、频段等
    pub data: Array2<Complex64>,        // 复数 CSI 数据 [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,         // 振幅 (data.norm())
    pub phase: Array2<f64>,            // 相位 (data.arg())
}

/// 处理后的信号 (神经网络输入)
pub struct ProcessedSignal {
    pub source_frame_ids: Vec<FrameId>,
    pub timestamp: Timestamp,
    pub amplitude_tensor: Array3<f32>,  // [time_steps, spatial_streams, subcarriers]
    pub phase_tensor: Array3<f32>,
    pub features: SignalFeatures,
    pub device_id: DeviceId,
}

/// 姿态估计结果
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub persons: Vec<PersonPose>,       // 多人支持
    pub confidence: Confidence,         // [0.0, 1.0]
    pub latency_ms: f32,
    pub model_version: String,
}

/// 人体姿态 (COCO 17 关键点)
pub struct PersonPose {
    pub id: Option<u32>,
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS],  // MAX_KEYPOINTS = 17
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}

/// 关键点类型 (COCO 格式)
pub enum KeypointType {
    Nose = 0, LeftEye = 1, RightEye = 2, LeftEar = 3, RightEar = 4,
    LeftShoulder = 5, RightShoulder = 6, LeftElbow = 7, RightElbow = 8,
    LeftWrist = 9, RightWrist = 10, LeftHip = 11, RightHip = 12,
    LeftKnee = 13, RightKnee = 14, LeftAnkle = 15, RightAnkle = 16,
}
```

#### 3.2.2 信号特征结构 (`wifi-densepose-signal/src/features.rs`)

```rust
/// 完整 CSI 特征集合
pub struct CsiFeatures {
    pub amplitude: AmplitudeFeatures,       // 振幅特征
    pub phase: PhaseFeatures,              // 相位特征
    pub correlation: CorrelationFeatures,  // 相关性特征
    pub doppler: Option<DopplerFeatures>,  // 多普勒特征 (需时序数据)
    pub psd: PowerSpectralDensity,         // 功率谱密度
    pub timestamp: DateTime<Utc>,
    pub metadata: FeatureMetadata,
}

/// 振幅特征
pub struct AmplitudeFeatures {
    pub mean: Array1<f64>,         // 每子载波均值
    pub variance: Array1<f64>,     // 每子载波方差
    pub peak: f64,                 // 全局峰值
    pub rms: f64,                  // 均方根
    pub dynamic_range: f64,        // 动态范围 (max - min)
}

/// 运动评分
pub struct MotionScore {
    pub total: f64,                // 综合评分 [0, 1]
    pub variance_component: f64,   // 方差分量
    pub correlation_component: f64,// 相关性分量
    pub phase_component: f64,      // 相位分量
    pub doppler_component: Option<f64>, // 多普勒分量
}
```

### 3.3 关键算法实现

#### 3.3.1 呼吸率检测 (Goertzel 算法)

```rust
// wifi-densepose-sensing-server/src/main.rs
fn estimate_breathing_rate_hz(frame_history: &VecDeque<Vec<f64>>, sample_rate_hz: f64) -> f64 {
    // 构建标量时间序列: 每帧振幅均值
    let series: Vec<f64> = frame_history.iter()
        .map(|amps| amps.iter().sum::<f64>() / amps.len() as f64)
        .collect();
    
    // 去均值
    let mean_s = series.iter().sum::<f64>() / n as f64;
    let detrended: Vec<f64> = series.iter().map(|x| x - mean_s).collect();
    
    // Goertzel 算法在 0.1-0.5 Hz 频段搜索峰值
    let f_low = 0.1f64;  // 6  breaths/min
    let f_high = 0.5f64; // 30 breaths/min
    
    for candidate_freq in f_low..f_high {
        let omega = 2.0 * PI * freq / sample_rate_hz;
        let coeff = 2.0 * omega.cos();
        
        // Goertzel 递归
        let mut s_prev2 = 0.0f64;
        let mut s_prev1 = 0.0f64;
        for &x in &detrended {
            let s = x + coeff * s_prev1 - s_prev2;
            s_prev2 = s_prev1;
            s_prev1 = s;
        }
        
        // 功率 = s_prev2² + s_prev1² - coeff*s_prev1*s_prev2
        let power = s_prev2 * s_prev2 + s_prev1 * s_prev1 - coeff * s_prev1 * s_prev2;
        // 选择最大功率频率
    }
}
```

#### 3.3.2 时序平滑 (EMA)

```rust
// wifi-densepose-sensing-server/src/main.rs
const TEMPORAL_EMA_ALPHA_DEFAULT: f64 = 0.15;
const TEMPORAL_EMA_ALPHA_LOW_COHERENCE: f64 = 0.05;

fn apply_temporal_smoothing(&mut self, raw_confidence: f64) -> f64 {
    let smoothed = self.config.smoothing_factor * self.previous_confidence
        + (1.0 - self.config.smoothing_factor) * raw_confidence;
    self.previous_confidence = smoothed;
    smoothed
}
```

#### 3.3.3 一致性评分 (Coherence Score)

```rust
// 基于 motion_energy 方差计算信号一致性
fn update_coherence(&mut self, motion_energy: f64) {
    if self.motion_energy_history.len() >= COHERENCE_WINDOW {
        self.motion_energy_history.pop_front();
    }
    self.motion_energy_history.push_back(motion_energy);
    
    let mean: f64 = self.motion_energy_history.iter().sum::<f64>() / n as f64;
    let variance: f64 = self.motion_energy_history.iter()
        .map(|v| (v - mean) * (v - mean))
        .sum::<f64>() / (n - 1) as f64;
    
    // 高方差 = 低一致性
    self.coherence_score = (1.0 / (1.0 + variance)).clamp(0.0, 1.0);
}
```

### 3.4 协议与通信

#### 3.4.1 ADR-018 ESP32 CSI 二进制协议

```
Frame Layout (20 bytes header + I/Q data):
┌──────────┬────────┬─────────────────────────────────────┐
│ Offset   │ Type   │ Description                         │
├──────────┼────────┼─────────────────────────────────────┤
│ 0-3      │ u32 LE │ Magic: 0xC511_0001                  │
│ 4        │ u8     │ node_id                             │
│ 5        │ u8     │ n_antennas                          │
│ 6        │ u8     │ n_subcarriers                       │
│ 8-9      │ u16 LE │ freq_mhz                            │
│ 10-13    │ u32 LE │ sequence                            │
│ 14       │ i8     │ rssi (dBm)                          │
│ 15       │ i8     │ noise_floor (dBm)                   │
│ 16-19    │ u8[4]  │ reserved                            │
│ 20+      │ i8[]   │ I/Q pairs (n_antennas * n_subcarriers * 2) │
└──────────┴────────┴─────────────────────────────────────┘
```

#### 3.4.2 ADR-039 ESP32 边缘生命体征协议

```
Edge Vitals Packet (32 bytes, magic: 0xC511_0002):
┌──────────┬────────┬─────────────────────────────────────┐
│ Offset   │ Type   │ Description                         │
├──────────┼────────┼─────────────────────────────────────┤
│ 0-3      │ u32 LE │ Magic: 0xC511_0002                  │
│ 4        │ u8     │ node_id                             │
│ 5        │ u8     │ flags (presence, fall, motion)      │
│ 6-7      │ u16 LE │ breathing_raw (BPM * 100)           │
│ 8-11     │ u32 LE │ heartrate_raw (BPM * 10000)         │
│ 12       │ i8     │ rssi                                │
│ 13       │ u8     │ n_persons                           │
│ 16-19    │ f32 LE │ motion_energy                       │
│ 20-23    │ f32 LE │ presence_score                      │
│ 24-27    │ u32 LE │ timestamp_ms                        │
└──────────┴────────┴─────────────────────────────────────┘
```

#### 3.4.3 WebSocket 更新消息格式

```json
{
  "type": "sensing_update",
  "timestamp": 1712345678.9,
  "source": "esp32",
  "tick": 1234,
  "nodes": [{
    "node_id": 1,
    "rssi_dbm": -45.5,
    "position": [0.0, 1.0, 0.0],
    "amplitude": [...],
    "subcarrier_count": 56
  }],
  "features": {
    "mean_rssi": -46.2,
    "variance": 0.15,
    "motion_band_power": 0.32,
    "breathing_band_power": 0.18,
    "dominant_freq_hz": 0.25,
    "change_points": 3,
    "spectral_power": 12.5
  },
  "classification": {
    "motion_level": "moderate",
    "presence": true,
    "confidence": 0.87
  },
  "signal_field": {
    "grid_size": [20, 1, 20],
    "values": [0.0, 0.12, 0.35, ...]
  },
  "vital_signs": {
    "breathing_rate_bpm": 15.2,
    "heart_rate_bpm": 72.5,
    "confidence": 0.82
  },
  "pose_keypoints": [[x, y, z, conf], ...],
  "persons": [...]
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 Workspace 结构

```
rust-port/wifi-densepose-rs/
├── Cargo.toml                    # Workspace 定义
├── Cargo.lock                    # 依赖锁定
├── crates/
│   ├── wifi-densepose-core/      # 核心类型与 trait
│   │   ├── src/
│   │   │   ├── lib.rs           #  crate 入口
│   │   │   ├── types.rs         # CsiFrame, PoseEstimate, PersonPose, Keypoint
│   │   │   ├── traits.rs        # SignalProcessor, NeuralInference, DataStore
│   │   │   ├── error.rs         # CoreError, SignalError, InferenceError
│   │   │   └── utils.rs         # 工具函数 (unwrap_phase, normalize)
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-signal/    # 信号处理
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── csi_processor.rs # CsiData, CsiPreprocessor, CsiProcessor
│   │   │   ├── features.rs      # FeatureExtractor, CsiFeatures
│   │   │   ├── motion.rs        # MotionDetector, MotionScore
│   │   │   ├── phase_sanitizer.rs
│   │   │   ├── subcarrier_selection.rs
│   │   │   └── ruvsense/        # RuVector 感知模块
│   │   │       ├── mod.rs
│   │   │       ├── pose_tracker.rs
│   │   │       ├── multistatic.rs
│   │   │       ├── field_model.rs
│   │   │       └── coherence_gate.rs
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-nn/        # 神经网络推理
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── inference.rs     # InferenceEngine, Backend trait
│   │   │   ├── densepose.rs     # DensePoseHead, DensePoseOutput
│   │   │   ├── translator.rs    # ModalityTranslator
│   │   │   ├── tensor.rs        # Tensor, TensorShape
│   │   │   ├── onnx.rs          # OnnxBackend (feature-gated)
│   │   │   └── error.rs         # NnError
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-mat/       # 灾难救援 MAT
│   │   ├── src/
│   │   │   ├── lib.rs           # DisasterResponse, DisasterConfig
│   │   │   ├── domain/          # DDD 领域层
│   │   │   │   ├── survivor.rs
│   │   │   │   ├── vital_signs.rs
│   │   │   │   ├── triage.rs
│   │   │   │   ├── alert.rs
│   │   │   │   └── events.rs
│   │   │   ├── detection/       # 检测管道
│   │   │   │   ├── pipeline.rs
│   │   │   │   ├── breathing.rs
│   │   │   │   ├── heartbeat.rs
│   │   │   │   └── movement.rs
│   │   │   ├── localization/    # 定位
│   │   │   │   ├── triangulation.rs
│   │   │   │   ├── depth.rs
│   │   │   │   └── fusion.rs
│   │   │   ├── tracking/        # 跟踪
│   │   │   │   ├── tracker.rs
│   │   │   │   ├── kalman.rs
│   │   │   │   └── fingerprint.rs
│   │   │   └── api/             # REST API
│   │   │       ├── handlers.rs
│   │   │       ├── websocket.rs
│   │   │       └── state.rs
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-sensing-server/  # 感知服务器
│   │   ├── src/
│   │   │   ├── main.rs          # 主入口 (Axum server)
│   │   │   ├── lib.rs           # 库导出
│   │   │   ├── vital_signs.rs   # VitalSignDetector
│   │   │   ├── rvf_container.rs # RVF 模型容器
│   │   │   ├── rvf_pipeline.rs  # 渐进式加载
│   │   │   ├── tracker_bridge.rs
│   │   │   ├── field_bridge.rs
│   │   │   ├── multistatic_bridge.rs
│   │   │   └── adaptive_classifier.rs
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-vitals/    # 生命体征 (ESP32 级)
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── preprocessor.rs  # CsiVitalPreprocessor
│   │   │   ├── breathing.rs     # BreathingExtractor
│   │   │   ├── heartrate.rs     # HeartRateExtractor
│   │   │   ├── anomaly.rs       # VitalAnomalyDetector
│   │   │   ├── store.rs         # VitalSignStore
│   │   │   └── types.rs         # CsiFrame, VitalReading
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-wasm-edge/ # WASM 边缘模块
│   │   ├── src/
│   │   │   ├── lib.rs           # WASM 模块入口
│   │   │   ├── gesture.rs       # 手势检测
│   │   │   ├── coherence.rs     # 一致性监控
│   │   │   ├── adversarial.rs   # 异常检测
│   │   │   ├── rvf.rs           # RVF 推理
│   │   │   ├── occupancy.rs     #  occupancy 检测
│   │   │   ├── med_*.rs         # 医疗模块
│   │   │   ├── sec_*.rs         # 安全模块
│   │   │   ├── bld_*.rs         # 智能建筑模块
│   │   │   ├── ret_*.rs         # 零售模块
│   │   │   ├── ind_*.rs         # 工业模块
│   │   │   ├── exo_*.rs         # 实验性模块
│   │   │   └── sig_*.rs         # 信号处理模块
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-train/     # 训练管道
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── config.rs        # TrainingConfig
│   │   │   ├── dataset.rs       # MmFiDataset, SyntheticCsiDataset
│   │   │   ├── trainer.rs       # Trainer (tch-backend)
│   │   │   ├── losses.rs        # 损失函数
│   │   │   ├── metrics.rs       # 评估指标
│   │   │   ├── subcarrier.rs    # 子载波插值
│   │   │   ├── geometry.rs      # 几何编码 (MERIDIAN)
│   │   │   └── domain.rs        # 域适应
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-hardware/  # 硬件接口
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── csi_frame.rs     # CsiFrame 定义
│   │   │   ├── esp32_parser.rs  # ESP32 CSI 解析
│   │   │   ├── esp32/           # ESP32 特定
│   │   │   │   ├── quic_transport.rs
│   │   │   │   ├── tdm.rs       # TDM 调度
│   │   │   │   └── secure_tdm.rs
│   │   │   ├── aggregator/      # UDP 聚合器
│   │   │   └── bridge.rs        # CsiData 桥接
│   │   └── Cargo.toml
│   │
│   ├── wifi-densepose-wifiscan/  # WiFi 扫描 (多 BSSID)
│   │   ├── src/
│   │   │   ├── lib.rs
│   │   │   ├── adapter/         # 平台适配器
│   │   │   │   ├── windows_scanner.rs
│   │   │   │   ├── linux_scanner.rs
│   │   │   │   ├── macos_scanner.rs
│   │   │   │   └── netsh_scanner.rs
│   │   │   ├── pipeline/        # 处理管道
│   │   │   │   ├── orchestrator.rs
│   │   │   │   ├── quality_gate.rs
│   │   │   │   ├── correlator.rs
│   │   │   │   └── motion_estimator.rs
│   │   │   └── domain/          # 领域模型
│   │   │       ├── bssid.rs
│   │   │       ├── frame.rs
│   │   │       └── registry.rs
│   │   └── Cargo.toml
│   │
│   └── ... (其他 crates)
│
├── patches/                      # 本地补丁
│   └── ruvector-crv/            # ruvector-crv 覆盖
│
└── data/                         # 数据目录
    ├── models/                  # RVF 模型
    └── recordings/              # CSI 记录
```

### 4.2 关键 Trait 定义

```rust
// wifi-densepose-core/src/traits.rs

/// 信号处理器 trait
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

/// 神经网络推理 trait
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

/// 数据存储 trait
pub trait DataStore: Send + Sync {
    fn is_connected(&self) -> bool;
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    fn query_csi_frames(&self, options: &QueryOptions) -> Result<Vec<CsiFrame>, StorageError>;
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    fn get_recent_estimates(&self, count: usize) -> Result<Vec<PoseEstimate>, StorageError>;
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖分析

| 依赖 | 版本 | 用途 | 关键特性 |
|------|------|------|----------|
| `ndarray` | 0.15 | 多维数组 | CSI 数据存储、矩阵运算 |
| `ndarray-linalg` | 0.16 | 线性代数 | SVD、特征值分解 (可选) |
| `rustfft` | 6.1 | FFT 变换 | 多普勒分析、PSD 计算 |
| `num-complex` | 0.4 | 复数运算 | CSI 复数数据处理 |
| `ort` | 2.0.0-rc.11 | ONNX Runtime | 神经网络推理 (可选) |
| `tch` | 0.14 | PyTorch Rust | 训练与推理 (可选) |
| `candle-core` | 0.4 | Candle ML | 轻量级推理 (可选) |
| `axum` | 0.7 | Web 框架 | HTTP API、WebSocket |
| `tokio` | 1.35 | 异步运行时 | UDP 接收、并发处理 |
| `serde` | 1.0 | 序列化 | JSON 配置、协议解析 |
| `chrono` | 0.4 | 时间处理 | 时间戳、持续时间 |
| `uuid` | 1.6 | UUID 生成 | FrameId、唯一标识 |
| `ruvector-*` | 2.0.x | 图算法 | mincut、注意力、求解器 |
| `midstreamer-*` | 0.1.0 | QUIC/TDM | 实时流传输 |
| `petgraph` | 0.6 | 图数据结构 | 拓扑分析 |
| `geo` | 0.27 | 地理计算 | MAT 位置计算 |

### 5.2 硬件交互

| 硬件 | 接口 | 协议 | 数据格式 |
|------|------|------|----------|
| ESP32/ESP32-S3 | UDP | ADR-018 | 二进制 CSI 帧 |
| ESP32-S3 (Tier 3) | WASM3 | ADR-040 | WASM 模块调用 |
| Intel 5300 | 文件解析 | CSI Tool | 日志文件 |
| Atheros | 内核接口 | Linux CSI | Netlink |
| 通用 WiFi | 系统 API | Netsh/iwlist | 扫描结果 |

### 5.3 跨 Crate 依赖图

```
wifi-densepose-core (基础类型)
    │
    ├──► wifi-densepose-signal (信号处理)
    │       └──► ruvector-mincut, ruvector-attention
    │       └──► midstreamer-temporal-compare
    │
    ├──► wifi-densepose-nn (神经网络)
    │       └──► ort (ONNX), tch, candle-core
    │
    ├──► wifi-densepose-vitals (生命体征)
    │
    ├──► wifi-densepose-hardware (硬件接口)
    │       └──► midstreamer-quic, midstreamer-scheduler
    │
    └──► wifi-densepose-mat (灾难救援)
            └──► wifi-densepose-signal
            └──► wifi-densepose-nn
            └──► geo

wifi-densepose-sensing-server (主服务器)
    ├──► wifi-densepose-signal
    ├──► wifi-densepose-wifiscan
    ├──► axum, tokio
    └──► ruvector-mincut

wifi-densepose-wasm-edge (WASM 模块)
    └──► no_std (独立编译)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体风险 | 影响 | 缓解措施 |
|----------|----------|------|----------|
| **数值稳定性** | 相位解缠绕在噪声环境下可能产生 2π 跳跃 | 姿态估计漂移 | Hampel 滤波器、异常值检测 |
| **实时性** | 多节点数据同步延迟可能导致融合误差 | 定位精度下降 | TDM 调度、时间戳对齐 |
| **内存安全** | `tch` 依赖包含 unsafe FFI 代码 | 潜在内存问题 | 隔离在独立 crate，feature-gated |
| **模型兼容性** | ONNX 模型版本与 `ort` 运行时版本不匹配 | 推理失败 | 版本锁定、模型验证 |
| **硬件依赖** | ESP32 CSI 数据格式因固件版本变化 | 解析失败 | 协议版本检查、向后兼容 |
| **WASM 限制** | `no_std` 环境缺少标准库功能 | 开发受限 |  careful alloc 使用、自定义 panic handler |

### 6.2 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 最大子载波数 | 256 | `MAX_SUBCARRIERS` 常量定义 |
| 关键点数量 | 17 | COCO 格式人体姿态 |
| CSI 帧历史 | 100 帧 | `FRAME_HISTORY_CAPACITY` |
| 呼吸率范围 | 6-30 BPM | 0.1-0.5 Hz 频段限制 |
| 心率范围 | 48-120 BPM | 0.8-2.0 Hz 频段限制 |
| 多人检测 | 1-3 人 | 单 ESP32 硬件限制 |
| 最大批次大小 | 8 | 推理配置默认值 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 加速**: 当前信号处理使用纯 Rust 实现，可考虑 `packed_simd` 或 `std::simd` 加速 FFT 和矩阵运算
2. **零拷贝解析**: ESP32 CSI 帧解析目前涉及多次内存拷贝，可实现 `zerocopy` 解析
3. **批处理优化**: 当前 `infer_batch` 是顺序执行，可实现真正的并行批处理
4. **内存池**: 高频 CSI 帧处理可受益于对象池，减少分配开销

#### 6.3.2 可靠性增强

1. **协议版本协商**: ADR-018 协议应增加版本字段，支持向后兼容
2. **数据校验**: CSI 帧应包含 CRC 或校验和，检测传输错误
3. **降级策略**: 当神经网络推理失败时，应回退到基于规则的检测
4. **监控指标**: 增加 Prometheus 风格的指标导出，便于运维监控

#### 6.3.3 功能扩展

1. **多模态融合**: 当前 CSI 与视觉特征转换较简单，可引入注意力机制
2. **在线学习**: 支持运行时模型微调，适应特定环境
3. **联邦学习**: 多节点间共享模型更新，保护隐私
4. **3D 姿态**: 当前主要是 2D 姿态，可扩展完整 3D 骨架

#### 6.3.4 代码质量

1. **unsafe 代码审计**: `tch` 依赖外的 unsafe 代码应最小化并审计
2. **文档完善**: 部分模块缺少文档示例，需补充
3. **测试覆盖**: 增加集成测试，特别是硬件交互部分
4. **错误处理**: 统一错误类型，减少 `String` 错误消息

### 6.4 技术债务

| 位置 | 问题 | 优先级 |
|------|------|--------|
| `wifi-densepose-api` | 仅为 stub 实现 | 高 |
| `wifi-densepose-db` | 未完整实现 | 中 |
| `wifi-densepose-desktop` | UI 未完成 | 中 |
| `wifi-densepose-nn/src/onnx.rs` | 条件编译复杂 | 低 |
| `wifi-densepose-wasm-edge` | 部分模块未实现 | 中 |

---

## 7. 总结

WiFi-DensePose Rust Port 是一个架构清晰、模块化的 WiFi 感知系统。其核心优势包括：

1. **多后端支持**: ONNX/Candle/tch 灵活切换
2. **边缘-云协同**: ESP32 WASM 边缘计算 + 服务器端融合
3. **领域驱动设计**: MAT 模块清晰的 DDD 分层
4. **实时处理**: 基于 Tokio 的异步架构，支持高吞吐 CSI 数据

主要改进空间在于完善测试覆盖、优化数值稳定性、以及完成部分 stub 模块的实现。

---

*文档结束*
