# wifi-densepose-mat 代码研究报告

> **研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat`  
> **研究时间**: 2026-04-05  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-mat` (Mass Casualty Assessment Tool) 是一个基于 WiFi CSI (Channel State Information) 的灾难幸存者检测与定位系统。它是 `wifi-densepose-rs` Rust 项目中的核心 crate，负责将 WiFi 信号处理结果转化为实际的搜救决策支持。

### 1.2 核心使用场景

| 场景 | 描述 |
|------|------|
| **地震搜救** | 检测建筑物倒塌后被困人员的生命体征 |
| **建筑坍塌** | 定位爆炸或结构失效导致的受困者 |
| **雪崩救援** | 穿透积雪层探测被埋人员的呼吸/心跳 |
| **矿难救援** | 在地下复杂环境中追踪幸存者位置 |
| **洪水救援** | 检测淹没区域内的生命迹象 |

### 1.3 系统边界

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-mat                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   Domain    │  │  Detection  │  │      Localization       │ │
│  │  (Entities) │  │  (Pipeline) │  │   (Triangulation/Depth) │ │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘ │
│         │                │                      │               │
│  ┌──────┴──────┐  ┌──────┴──────┐  ┌───────────┴─────────────┐ │
│  │  Tracking   │  │   Alerting  │  │      API (REST/WS)      │ │
│  │  (Kalman)   │  │  (Dispatch) │  │                         │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
         ▲                                    ▲
         │                                    │
    ┌────┴────┐                        ┌─────┴──────┐
    │  CSI    │                        │   HTTP     │
    │  Data   │                        │  Clients   │
    └─────────┘                        └────────────┘
```

**输入边界**: 
- CSI 振幅/相位数据 (来自 `wifi-densepose-signal` 或硬件适配器)
- 搜救区域配置 (扫描区域、传感器位置)
- 灾害事件元数据

**输出边界**:
- 幸存者检测结果 (位置、生命体征、分诊等级)
- 实时警报 (REST API / WebSocket)
- 搜救决策建议

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 功能目的 | 关键能力 |
|------|----------|----------|
| **Domain** | 定义核心业务实体 | 幸存者、灾害事件、扫描区域、分诊状态 |
| **Detection** | 从 CSI 数据检测生命体征 | 呼吸检测、心跳检测、运动分类、集成分类器 |
| **Localization** | 估计幸存者 3D 位置 | RSSI 三角测量、深度估计、位置融合 |
| **Tracking** | 持续追踪幸存者状态 | Kalman 滤波、指纹重识别、生命周期管理 |
| **Alerting** | 生成并分发救援警报 | 警报生成、优先级计算、多渠道分发 |
| **API** | 提供外部接口 | REST API、WebSocket 实时流 |
| **Integration** | 对接底层系统 | 硬件适配、信号适配、神经网络适配 |
| **ML** | 机器学习增强 | 废墟穿透模型、生命体征分类器 |

### 2.2 功能流程

```
CSI Data Ingestion → Signal Processing → Vital Signs Detection 
                                                        ↓
Alert Dispatch ← Triage Classification ← Ensemble Classification
                                                        ↓
    WebSocket ← Survivor Tracking ← Position Fusion ← Localization
```

---

## 3. 具体技术实现

### 3.1 领域模型 (Domain)

#### 3.1.1 核心实体

**Survivor (幸存者)**
```rust
// src/domain/survivor.rs
pub struct Survivor {
    id: SurvivorId,                    // UUID 唯一标识
    zone_id: ScanZoneId,               // 所属扫描区域
    first_detected: DateTime<Utc>,     // 首次检测时间
    last_updated: DateTime<Utc>,       // 最后更新时间
    location: Option<Coordinates3D>,   // 3D 位置估计
    vital_signs: VitalSignsHistory,    // 生命体征历史 (最多100条)
    triage_status: TriageStatus,       // START 分诊状态
    status: SurvivorStatus,            // Active/Rescued/Lost/Deceased
    confidence: f64,                   // 检测置信度
    metadata: SurvivorMetadata,        // 附加元数据
    alert_sent: bool,                  // 是否已发送警报
}
```

**DisasterEvent (灾害事件)**
```rust
// src/domain/disaster_event.rs
pub struct DisasterEvent {
    id: DisasterEventId,
    event_type: DisasterType,          // 地震/坍塌/雪崩等9种类型
    start_time: DateTime<Utc>,
    location: Point<f64>,              // 地理坐标 (geo 库)
    description: String,
    scan_zones: Vec<ScanZone>,         // 扫描区域列表
    survivors: Vec<Survivor>,          // 检测到的幸存者
    status: EventStatus,               // Initializing/Active/Suspended/...
    metadata: EventMetadata,           // 预估人数、已救援数等
}
```

**ScanZone (扫描区域)**
```rust
// src/domain/scan_zone.rs
pub struct ScanZone {
    id: ScanZoneId,
    name: String,
    bounds: ZoneBounds,                // Rectangle/Circle/Polygon
    sensor_positions: Vec<SensorPosition>,  // 传感器位置 (至少3个用于定位)
    parameters: ScanParameters,        // 扫描参数
    status: ZoneStatus,
    // ... 统计信息
}
```

#### 3.1.2 值对象

**VitalSignsReading (生命体征读数)**
```rust
// src/domain/vital_signs.rs
pub struct VitalSignsReading {
    pub breathing: Option<BreathingPattern>,    // 呼吸模式
    pub heartbeat: Option<HeartbeatSignature>,  // 心跳特征
    pub movement: MovementProfile,              // 运动特征
    pub timestamp: DateTime<Utc>,
    pub confidence: ConfidenceScore,            // 0.0-1.0 置信度
}

pub struct BreathingPattern {
    pub rate_bpm: f32,                 // 呼吸频率 (正常: 12-20 BPM)
    pub amplitude: f32,                // 信号幅度
    pub regularity: f32,               // 规律性 0.0-1.0
    pub pattern_type: BreathingType,   // Normal/Shallow/Labored/Agonal/Apnea
}

pub struct HeartbeatSignature {
    pub rate_bpm: f32,                 // 心率 (正常: 60-100 BPM)
    pub variability: f32,              // 心率变异性
    pub strength: SignalStrength,      // Strong/Moderate/Weak/VeryWeak
}
```

#### 3.1.3 分诊系统 (START Protocol)

```rust
// src/domain/triage.rs
pub enum TriageStatus {
    Immediate,   // 红色 - 生命威胁，需立即干预 (呼吸>30或<10，无脉搏)
    Delayed,     // 黄色 - 严重但稳定，可等待治疗
    Minor,       // 绿色 - 轻伤，可行走
    Deceased,    // 黑色 - 无生命体征
    Unknown,     // 未知 - 数据不足
}

// 分诊计算逻辑
impl TriageCalculator {
    pub fn calculate(vitals: &VitalSignsReading) -> TriageStatus {
        // 1. 检查呼吸
        // 2. 检查运动/反应性
        // 3. 综合评估
        // Agonal呼吸、Apnea、极端呼吸频率 → Immediate
    }
}
```

#### 3.1.4 领域事件 (Event Sourcing)

```rust
// src/domain/events.rs
pub enum DomainEvent {
    Detection(DetectionEvent),    // SurvivorDetected, VitalsUpdated, TriageStatusChanged
    Alert(AlertEvent),            // AlertGenerated, AlertAcknowledged, AlertEscalated
    Zone(ZoneEvent),              // ZoneActivated, ZoneScanCompleted
    System(SystemEvent),          // SystemStarted, SensorConnected
    Tracking(TrackingEvent),      // TrackBorn, TrackLost, TrackReidentified
}

// 事件存储接口
pub trait EventStore: Send + Sync {
    fn append(&self, event: DomainEvent) -> Result<(), MatError>;
    fn all(&self) -> Result<Vec<DomainEvent>, MatError>;
    fn since(&self, timestamp: DateTime<Utc>) -> Result<Vec<DomainEvent>, MatError>;
    fn for_survivor(&self, survivor_id: &SurvivorId) -> Result<Vec<DomainEvent>, MatError>;
}
```

### 3.2 检测管道 (Detection Pipeline)

#### 3.2.1 架构设计

```rust
// src/detection/pipeline.rs
pub struct DetectionPipeline {
    config: DetectionConfig,
    breathing_detector: BreathingDetector,
    heartbeat_detector: HeartbeatDetector,
    movement_classifier: MovementClassifier,
    data_buffer: parking_lot::RwLock<CsiDataBuffer>,
    ml_pipeline: Option<MlDetectionPipeline>,  // 可选 ML 增强
}

pub struct DetectionConfig {
    pub breathing: BreathingDetectorConfig,
    pub heartbeat: HeartbeatDetectorConfig,
    pub movement: MovementClassifierConfig,
    pub sample_rate: f64,              // 默认 1000 Hz
    pub enable_heartbeat: bool,        // 高灵敏度时启用
    pub min_confidence: f64,
    pub enable_ml: bool,               // 是否启用 ML
    pub ml_config: Option<MlDetectionConfig>,
}
```

#### 3.2.2 呼吸检测算法

```rust
// src/detection/breathing.rs
impl BreathingDetector {
    pub fn detect(&self, csi_amplitudes: &[f64], sample_rate: f64) -> Option<BreathingPattern> {
        // 1. FFT 计算频谱
        let spectrum = self.compute_spectrum(csi_amplitudes);
        
        // 2. 在呼吸频率范围内 (0.1-0.67 Hz = 6-40 BPM) 寻找主导频率
        let min_freq = self.config.min_rate_bpm as f64 / 60.0;
        let max_freq = self.config.max_rate_bpm as f64 / 60.0;
        let (dominant_freq, amplitude) = self.find_dominant_frequency(&spectrum, ...)?;
        
        // 3. 计算规律性 (频谱峰值集中度)
        let regularity = self.calculate_regularity(&spectrum, dominant_freq, sample_rate);
        
        // 4. 分类呼吸模式
        let pattern_type = self.classify_pattern(rate_bpm, regularity);
        
        // 5. 计算置信度
        let confidence = self.calculate_confidence(amplitude, regularity);
        
        Some(BreathingPattern { ... })
    }
    
    fn compute_spectrum(&self, signal: &[f64]) -> Vec<f64> {
        // 使用 rustfft 进行 FFT
        // 应用 Hanning 窗函数
        // 返回幅度频谱
    }
}
```

#### 3.2.3 心跳检测算法 (Micro-Doppler)

```rust
// src/detection/heartbeat.rs
impl HeartbeatDetector {
    pub fn detect(&self, csi_phase: &[f64], sample_rate: f64, breathing_rate: Option<f64>) 
        -> Option<HeartbeatSignature> {
        // 1. 如果已知呼吸频率，使用陷波滤波器去除呼吸成分
        let filtered = if let Some(br) = breathing_rate {
            self.remove_breathing_component(csi_phase, sample_rate, br)
        } else {
            self.highpass_filter(csi_phase, sample_rate, 0.8)
        };
        
        // 2. 计算微多普勒频谱
        let spectrum = self.compute_micro_doppler_spectrum(&filtered, sample_rate);
        
        // 3. 在心跳频率范围内 (0.8-3.3 Hz = 48-200 BPM) 寻找峰值
        let (heart_freq, strength) = self.find_heartbeat_frequency(&spectrum, ...)?;
        
        // 4. 估计心率变异性 (HRV)
        let variability = self.estimate_hrv(&spectrum, heart_freq, sample_rate);
        
        Some(HeartbeatSignature { ... })
    }
    
    fn remove_breathing_component(&self, signal: &[f64], sample_rate: f64, breathing_rate: f64) 
        -> Vec<f64> {
        // 二阶 IIR 陷波滤波器，在呼吸频率及其谐波处陷波
    }
}
```

#### 3.2.4 运动分类器

```rust
// src/detection/movement.rs
impl MovementClassifier {
    pub fn classify(&self, csi_signal: &[f64], sample_rate: f64) -> MovementProfile {
        // 计算信号统计特征
        let variance = self.calculate_variance(csi_signal);
        let max_change = self.calculate_max_change(csi_signal);
        let periodicity = self.calculate_periodicity(csi_signal, sample_rate);
        
        // 根据阈值确定运动类型
        let (movement_type, is_voluntary) = self.determine_movement_type(
            variance, max_change, periodicity
        );
        
        MovementProfile { ... }
    }
}
```

#### 3.2.5 集成分类器

```rust
// src/detection/ensemble.rs
pub struct EnsembleClassifier {
    config: EnsembleConfig,
}

pub struct EnsembleConfig {
    pub breathing_weight: f64,    // 0.50 - 呼吸权重最高
    pub heartbeat_weight: f64,    // 0.30
    pub movement_weight: f64,     // 0.20
    pub min_ensemble_confidence: f64,  // 0.3
}

impl EnsembleClassifier {
    pub fn classify(&self, reading: &VitalSignsReading) -> EnsembleResult {
        // 加权投票计算综合置信度
        let ensemble_confidence = 
            breathing_conf * self.config.breathing_weight +
            heartbeat_conf * self.config.heartbeat_weight +
            movement_conf * self.config.movement_weight;
        
        // 根据生命体征确定分诊等级
        let recommended_triage = self.determine_triage(reading, ensemble_confidence);
        
        EnsembleResult { confidence, recommended_triage, ... }
    }
}
```

### 3.3 定位系统 (Localization)

#### 3.3.1 三角测量

```rust
// src/localization/triangulation.rs
impl Triangulator {
    /// RSSI 定位
    pub fn estimate_position(&self, sensors: &[SensorPosition], rssi_values: &[(String, f64)]) 
        -> Option<Coordinates3D> {
        // 1. RSSI 转距离 (对数距离路径损耗模型)
        // RSSI = RSSI_0 - 10 * n * log10(d / d_0)
        // d = d_0 * 10^((RSSI_0 - RSSI) / (10 * n))
        
        // 2. 线性化最小二乘求解
        self.trilaterate(&distances)
    }
    
    /// ToA 定位
    pub fn estimate_from_toa(&self, sensors: &[SensorPosition], toa_values: &[(String, f64)]) 
        -> Option<Coordinates3D> {
        // 时间转距离: distance = (toa * 1e-9) * c / 2
        self.trilaterate(&distances)
    }
    
    fn trilaterate(&self, distances: &[(SensorPosition, f64)]) -> Option<Coordinates3D> {
        // 使用第一个传感器作为参考点
        // 构建线性方程组 A * [x, y]^T = b
        // 最小二乘求解: (A^T * A)^-1 * A^T * b
        // 计算 GDOP (几何精度因子) 评估定位质量
    }
}
```

#### 3.3.2 深度估计

```rust
// src/localization/depth.rs
impl DepthEstimator {
    pub fn estimate_depth(&self, signal_attenuation: f64, distance_2d: f64, debris_profile: &DebrisProfile) 
        -> Option<DepthEstimate> {
        // 1. 计算自由空间路径损耗
        let fspl = self.free_space_path_loss(distance_2d);
        
        // 2. 废墟衰减 = 总衰减 - 自由空间损耗
        let debris_attenuation = (signal_attenuation - fspl).max(0.0);
        
        // 3. 根据废墟材料类型获取衰减系数
        let attenuation_per_meter = debris_profile.attenuation_factor();
        
        // 4. 深度 = 废墟衰减 / 衰减系数
        let depth = debris_attenuation / attenuation_per_meter;
        
        Some(DepthEstimate { depth, uncertainty, ... })
    }
}

// 不同材料的衰减系数 (dB/meter)
impl DebrisMaterial {
    pub fn attenuation_coefficient(&self) -> f64 {
        match self {
            DebrisMaterial::Snow => 0.5,
            DebrisMaterial::Wood => 1.5,
            DebrisMaterial::LightConcrete => 3.0,
            DebrisMaterial::Soil => 4.0,
            DebrisMaterial::Mixed => 4.5,
            DebrisMaterial::HeavyConcrete => 6.0,
            DebrisMaterial::Metal => 20.0,
        }
    }
}
```

#### 3.3.3 位置融合

```rust
// src/localization/fusion.rs
pub struct PositionFuser {
    history: parking_lot::RwLock<Vec<PositionEstimate>>,
    max_history: usize,  // 20
}

impl PositionFuser {
    /// 加权融合多个位置估计
    pub fn fuse(&self, estimates: &[PositionEstimate]) -> Option<Coordinates3D> {
        // 根据信息源可靠性和不确定性计算权重
        // ToA > AoA > CSI指纹 > RSSI > 深度估计
        let source_weight = match estimate.source {
            EstimateSource::TimeOfArrival => 1.0,
            EstimateSource::AngleOfArrival => 0.9,
            EstimateSource::CsiFingerprint => 0.8,
            EstimateSource::RssiTriangulation => 0.7,
            EstimateSource::DepthEstimation => 0.6,
        };
        
        // 加权平均
        // 融合后不确定性降低: reduction = 1/sqrt(n)
    }
    
    /// 时序平滑 (指数加权移动平均)
    pub fn fuse_with_history(&self, current: &PositionEstimate) -> Option<Coordinates3D> {
        let alpha = 0.3;  // 平滑因子
        // 应用 EWMA 平滑位置估计
    }
}
```

### 3.4 追踪系统 (Tracking)

#### 3.4.1 Kalman 滤波器

```rust
// src/tracking/kalman.rs
pub struct KalmanState {
    pub x: Vec6,  // 状态向量 [px, py, pz, vx, vy, vz]
    pub p: Mat6,  // 状态协方差矩阵 (6x6)
    process_noise_var: f64,  // 过程噪声 σ²_a
    obs_noise_var: f64,      // 观测噪声 σ²_obs
}

impl KalmanState {
    /// 预测步骤 (恒定速度模型)
    pub fn predict(&mut self, dt_secs: f64) {
        // 状态转移: x ← F · x
        // 协方差更新: P ← F · P · F^T + Q
        // Q 是离散时间过程噪声矩阵 (分段恒定加速度模型)
    }
    
    /// 更新步骤
    pub fn update(&mut self, observation: Vec3) {
        // 观测模型: H = [I₃ | 0₃]
        // 创新: y = z - H·x
        // 创新协方差: S = H·P·H^T + R
        // Kalman 增益: K = P·H^T · S⁻¹
        // 状态更新: x ← x + K·y
        // 协方差更新: P ← (I₆ - K·H)·P
    }
    
    /// Mahalanobis 距离 (用于数据关联门控)
    pub fn mahalanobis_distance_sq(&self, observation: Vec3) -> f64 {
        // d² = (z - H·x)^T · S⁻¹ · (z - H·x)
    }
}
```

#### 3.4.2 CSI 指纹识别

```rust
// src/tracking/fingerprint.rs
pub struct CsiFingerprint {
    pub breathing_rate_bpm: f32,      // 主要重识别特征
    pub breathing_amplitude: f32,
    pub heartbeat_rate_bpm: Option<f32>,
    pub location_hint: [f32; 3],
    pub sample_count: u32,
}

impl CsiFingerprint {
    /// 加权归一化欧氏距离
    pub fn distance(&self, other: &CsiFingerprint) -> f32 {
        // 权重: 呼吸频率 0.40, 呼吸幅度 0.25, 心跳 0.20, 位置 0.15
        // 如果缺少心跳数据，权重重新分配
        // 距离 < 0.35 认为是同一目标
    }
    
    /// 指数移动平均更新
    pub fn update_from_vitals(&mut self, vitals: &VitalSignsReading, location: Option<&Coordinates3D>) {
        const ALPHA: f32 = 0.3;  // 新观测权重
        // 混合新观测到指纹
    }
}
```

#### 3.4.3 生命周期状态机

```rust
// src/tracking/lifecycle.rs
pub enum TrackState {
    Tentative { hits: u32 },     // 新检测，等待确认
    Active,                       // 已确认，正常追踪
    Lost { miss_count: u32, lost_since: Instant },  // 信号丢失
    Terminated,                   // 终止 (无法恢复)
    Rescued,                      // 已救援
}

pub struct TrackerConfig {
    pub birth_hits_required: u32,      // 2 - Tentative → Active 所需命中次数
    pub max_active_misses: u32,        // 3 - Active → Lost 允许的最大丢失次数
    pub max_lost_age_secs: f64,        // 30.0 - Lost 状态可重识别时间窗口
    pub reid_threshold: f32,           // 0.35 - 指纹匹配阈值
    pub gate_mahalanobis_sq: f64,      // 9.0 - Mahalanobis 门控 (3σ in 3D)
    pub obs_noise_var: f64,            // 2.25 - 观测噪声 (1.5m²)
    pub process_noise_var: f64,        // 0.01 - 过程噪声
}
```

#### 3.4.4 追踪器主循环

```rust
// src/tracking/tracker.rs
impl SurvivorTracker {
    pub fn update(&mut self, observations: Vec<DetectionObservation>, dt_secs: f64) 
        -> AssociationResult {
        // Step 1: 对所有非终止轨道预测 Kalman
        // Step 2: 构建门控代价矩阵 (Mahalanobis 距离)
        // Step 3: 匈牙利算法 / 贪婪最近邻分配
        // Step 4: 指纹重识别 (未匹配观测 vs Lost 轨道)
        // Step 5: 新生轨道 (未匹配观测 → Tentative)
        // Step 6: Kalman 更新 + 生命体征更新
        // Step 7: 生命周期转换 (hit/miss/expiry)
        // Step 8: 清理终止轨道 (60秒后移除)
    }
}
```

### 3.5 警报系统 (Alerting)

#### 3.5.1 警报生成

```rust
// src/alerting/generator.rs
impl AlertGenerator {
    pub fn generate(&self, survivor: &Survivor) -> Result<Alert, MatError> {
        let priority = Priority::from_triage(survivor.triage_status());
        let payload = self.create_payload(survivor);
        
        // 根据分诊状态生成推荐行动
        let recommended_action = match survivor.triage_status() {
            TriageStatus::Immediate => "IMMEDIATE RESCUE REQUIRED...",
            TriageStatus::Delayed => "Rescue team required...",
            TriageStatus::Minor => "Lower priority...",
            // ...
        };
        
        Ok(Alert::new(survivor.id().clone(), priority, payload))
    }
}
```

#### 3.5.2 警报分发

```rust
// src/alerting/dispatcher.rs
pub struct AlertDispatcher {
    config: AlertConfig,
    pending_alerts: parking_lot::RwLock<HashMap<AlertId, Alert>>,
    handlers: Vec<Box<dyn AlertHandler>>,
}

#[async_trait]
pub trait AlertHandler: Send + Sync {
    fn name(&self) -> &str;
    async fn handle(&self, alert: &Alert) -> Result<(), MatError>;
}

// 内置处理器
pub struct ConsoleAlertHandler;    // 控制台输出
pub struct AudioAlertHandler;      // 音频警报 (如果硬件可用)
```

### 3.6 REST API

#### 3.6.1 路由定义

```rust
// src/api/mod.rs
pub fn create_router(state: AppState) -> Router {
    Router::new()
        // 事件管理
        .route("/api/v1/mat/events", get(list_events).post(create_event))
        .route("/api/v1/mat/events/:event_id", get(get_event))
        // 区域管理
        .route("/api/v1/mat/events/:event_id/zones", get(list_zones).post(add_zone))
        // 幸存者查询
        .route("/api/v1/mat/events/:event_id/survivors", get(list_survivors))
        // 警报管理
        .route("/api/v1/mat/events/:event_id/alerts", get(list_alerts))
        .route("/api/v1/mat/alerts/:alert_id/acknowledge", post(acknowledge_alert))
        // 扫描控制 (ADR-001)
        .route("/api/v1/mat/scan/csi", post(push_csi_data))
        .route("/api/v1/mat/scan/control", post(scan_control))
        .route("/api/v1/mat/scan/status", get(pipeline_status))
        // WebSocket
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

#### 3.6.2 CSI 数据推送

```rust
// src/api/handlers.rs
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 验证: amplitudes 和 phases 长度必须相等
    if request.amplitudes.len() != request.phases.len() {
        return Err(ApiError::validation(...));
    }
    
    // 推送到检测管道
    let pipeline = state.detection_pipeline();
    pipeline.add_data(&request.amplitudes, &request.phases);
    
    Ok(Json(PushCsiDataResponse { ... }))
}
```

#### 3.6.3 WebSocket 实时流

```rust
// src/api/websocket.rs
pub async fn handle_socket(socket: WebSocket, state: AppState) {
    // 订阅广播频道
    let mut broadcast_rx = state.subscribe();
    
    // 转发任务: 将广播消息发送到客户端
    let forward_task = tokio::spawn(async move {
        loop {
            tokio::select! {
                result = broadcast_rx.recv() => {
                    // 检查订阅过滤器
                    if subs_clone.lock().should_receive(&msg) {
                        sender.send(Message::Text(json)).await;
                    }
                }
                // 30秒心跳
                _ = tokio::time::sleep(Duration::from_secs(30)) => {
                    sender.send(Message::Ping(...)).await;
                }
            }
        }
    });
    
    // 处理客户端命令 (subscribe/unsubscribe/get_state)
}
```

### 3.7 机器学习模块

#### 3.7.1 废墟特征提取

```rust
// src/ml/mod.rs
pub struct DebrisFeatures {
    pub amplitude_attenuation: Vec<f32>,  // 子载波幅度衰减
    pub phase_shifts: Vec<f32>,          // 相移模式
    pub fading_profile: Vec<f32>,        // 频率选择性衰落特征
    pub coherence_bandwidth: f32,        // 相干带宽估计
    pub delay_spread: f32,               // RMS 时延扩展
    pub snr_db: f32,                     // 信噪比估计
    pub multipath_richness: f32,         // 多径丰富度
    pub temporal_stability: f32,         // 时间稳定性
}

impl DebrisFeatures {
    pub fn to_feature_vector(&self) -> Vec<f32> {
        // 生成 256 维特征向量用于模型输入
        // 64 (幅度) + 64 (相位) + 16 (衰落) + 5 (标量) + 填充
    }
}
```

#### 3.7.2 ML 检测管道

```rust
pub struct MlDetectionPipeline {
    config: MlDetectionConfig,
    debris_model: Option<DebrisModel>,           // ONNX 模型
    vital_classifier: Option<VitalSignsClassifier>,  // ONNX 模型
}

impl MlDetectionPipeline {
    pub async fn process(&self, buffer: &CsiDataBuffer) -> MlResult<MlDetectionResult> {
        let mut result = MlDetectionResult::default();
        
        // 废墟分类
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
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/
├── lib.rs                    # Crate 根，DisasterResponse 主协调器
├── domain/                   # 领域模型 (DDD)
│   ├── mod.rs
│   ├── survivor.rs           # Survivor 实体
│   ├── disaster_event.rs     # DisasterEvent 聚合根
│   ├── scan_zone.rs          # ScanZone 实体
│   ├── vital_signs.rs        # 生命体征值对象
│   ├── triage.rs             # START 分诊协议
│   ├── alert.rs              # Alert 实体
│   ├── coordinates.rs        # 3D 坐标与废墟剖面
│   └── events.rs             # 领域事件与 EventStore
├── detection/                # 检测管道
│   ├── mod.rs
│   ├── pipeline.rs           # DetectionPipeline 主流程
│   ├── breathing.rs          # 呼吸检测 (FFT)
│   ├── heartbeat.rs          # 心跳检测 (Micro-Doppler)
│   ├── movement.rs           # 运动分类
│   └── ensemble.rs           # 集成分类器
├── localization/             # 定位系统
│   ├── mod.rs
│   ├── triangulation.rs      # RSSI/ToA 三角测量
│   ├── depth.rs              # 深度估计
│   └── fusion.rs             # 位置融合服务
├── tracking/                 # 追踪系统
│   ├── mod.rs
│   ├── tracker.rs            # SurvivorTracker 聚合根
│   ├── kalman.rs             # 6维 Kalman 滤波器
│   ├── fingerprint.rs        # CSI 指纹识别
│   └── lifecycle.rs          # 轨道生命周期状态机
├── alerting/                 # 警报系统
│   ├── mod.rs
│   ├── dispatcher.rs         # AlertDispatcher
│   ├── generator.rs          # AlertGenerator
│   └── triage_service.rs     # TriageService
├── api/                      # REST API
│   ├── mod.rs                # 路由定义
│   ├── handlers.rs           # HTTP 处理器
│   ├── state.rs              # AppState
│   ├── dto.rs                # 数据传输对象
│   ├── error.rs              # API 错误处理
│   └── websocket.rs          # WebSocket 处理器
├── integration/              # 防腐层
│   ├── mod.rs
│   ├── signal_adapter.rs
│   ├── neural_adapter.rs
│   ├── hardware_adapter.rs
│   └── csi_receiver.rs
└── ml/                       # 机器学习
    ├── mod.rs
    ├── debris_model.rs
    └── vital_signs_classifier.rs
```

### 4.2 关键数据流

```
1. CSI 数据摄入流程:
   API (push_csi_data) → DetectionPipeline.add_data() → CsiDataBuffer

2. 检测流程:
   scan_cycle() → DetectionPipeline.process_zone() 
   → BreathingDetector.detect() 
   → HeartbeatDetector.detect()
   → MovementClassifier.classify()
   → EnsembleClassifier.classify()

3. 定位流程:
   LocalizationService.estimate_position()
   → Triangulator.estimate_position() [RSSI→距离→最小二乘]
   → DepthEstimator.estimate_depth() [衰减→深度]
   → PositionFuser.fuse() [加权融合]

4. 追踪流程:
   SurvivorTracker.update()
   → KalmanState.predict() [所有非终止轨道]
   → hungarian_assign() / greedy_assign() [数据关联]
   → CsiFingerprint.distance() [重识别]
   → TrackLifecycle.hit()/miss() [生命周期]
   → KalmanState.update() [匹配轨道]

5. 警报流程:
   survivor.should_alert() → AlertGenerator.generate()
   → AlertDispatcher.dispatch() → AlertHandler.handle()
```

---

## 5. 依赖与外部交互

### 5.1 Cargo 依赖

```toml
[dependencies]
# Workspace 依赖
wifi-densepose-core = { path = "../wifi-densepose-core" }
wifi-densepose-signal = { path = "../wifi-densepose-signal" }
wifi-densepose-nn = { path = "../wifi-densepose-nn" }
ruvector-solver = { workspace = true, optional = true }       # TDoA 求解
ruvector-temporal-tensor = { workspace = true, optional = true }  # 压缩

# 异步运行时
tokio = { version = "1.35", features = ["rt", "sync", "time"] }
async-trait = "0.1"

# Web 框架
axum = { version = "0.7", features = ["ws"] }
futures-util = "0.3"

# 错误处理
thiserror = "1.0"
anyhow = "1.0"

# 序列化
serde = { version = "1.0", features = ["derive"], optional = true }
serde_json = "1.0"

# 时间处理
chrono = { version = "0.4", features = ["serde"] }

# 数学与信号处理
num-complex = "0.4"
ndarray = "0.15"
rustfft = "6.1"          # FFT 实现

# 工具
uuid = { version = "1.6", features = ["v4", "serde"] }
tracing = "0.1"
parking_lot = "0.12"     # 高性能同步原语

# 地理计算
geo = "0.27"
```

### 5.2 Feature 标志

| Feature | 描述 | 依赖 |
|---------|------|------|
| `default` | 标准功能 | `std`, `api`, `ruvector` |
| `std` | 标准库支持 | - |
| `api` | REST API 支持 | `serde`, `chrono/serde`, `geo/use-serde` |
| `ruvector` | ruvector 集成 | `ruvector-solver`, `ruvector-temporal-tensor` |
| `portable` | 便携模式 | `low-power` |
| `low-power` | 低功耗模式 | - |
| `distributed` | 分布式支持 | `tokio/sync` |
| `drone` | 无人机模式 | `distributed` |
| `serde` | 序列化支持 | `serde`, `chrono/serde`, `geo/use-serde` |

### 5.3 外部 crate 交互

| Crate | 用途 |
|-------|------|
| `wifi-densepose-core` | 核心类型与工具 |
| `wifi-densepose-signal` | CSI 信号处理 |
| `wifi-densepose-nn` | ONNX 神经网络推理 |
| `ruvector-solver` | TDoA 三角测量求解 (NeumannSolver) |
| `ruvector-temporal-tensor` | 时序数据压缩 (ADR-017) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| **硬件依赖** | 高 | `LocalizationService.simulate_rssi_measurements()` 当前返回空，实际 RSSI 需要 ESP32 mesh (ADR-012) 或 Linux WiFi 接口 (ADR-013) |
| **ML 模型缺失** | 中 | ML 管道需要外部 ONNX 模型文件，当前为可选功能 |
| **内存使用** | 中 | `CsiDataBuffer` 保留 30 秒数据，高采样率下内存占用大 |
| **单节点限制** | 中 | `distributed` feature 预留但未完全实现分布式协调 |
| **浮点精度** | 低 | Kalman 滤波器使用 f64，但在嵌入式设备可能需要 f32 |

### 6.2 边界条件

| 边界 | 限制 |
|------|------|
| 最小传感器数量 | 三角测量需要 ≥3 个传感器 |
| 检测延迟 | 需要 ≥5 秒 CSI 数据才能进行检测 |
| 重识别窗口 | Lost 轨道 30 秒内可重识别 |
| 轨道历史 | Kalman 状态保留最近 20 个估计 |
| 事件存储 | 最大 1000 个事件，幸存者/事件无硬性限制 |
| 警报容量 | 最大 50 个待处理警报 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **硬件适配器实现**
   - 完成 ESP32 串口通信适配器
   - 实现 Intel 5300/Atheros 网卡 CSI 提取

2. **性能优化**
   - 使用 `ruvector` feature 的压缩缓冲区减少内存占用
   - 实现 CSI 数据流式处理，避免全量缓冲

3. **测试覆盖**
   - 添加更多集成测试 (当前仅有 `integration_adr001.rs`)
   - 添加性能基准测试 (已有 `detection_bench.rs`)

#### 6.3.2 中期改进

1. **分布式支持**
   - 实现多节点协调协议
   -  survivors 跨节点同步

2. **ML 模型集成**
   - 提供预训练 ONNX 模型
   - 实现模型热更新机制

3. **配置管理**
   - 支持运行时配置热加载
   - 添加配置验证

#### 6.3.3 长期改进

1. **持久化**
   - 实现磁盘持久化 EventStore
   - 支持事件回放

2. **安全性**
   - API 认证/授权
   - CSI 数据加密传输

3. **可观测性**
   - 添加 Prometheus 指标
   - 分布式追踪支持

---

## 7. 附录

### 7.1 关键算法复杂度

| 算法 | 复杂度 | 说明 |
|------|--------|------|
| FFT (呼吸检测) | O(n log n) | n = 样本数 |
| Kalman 预测 | O(1) | 固定 6x6 矩阵运算 |
| Kalman 更新 | O(1) | 固定 6x3 矩阵运算 |
| 匈牙利算法 | O(n³) | n = min(轨道数, 观测数)，n≤10 使用 |
| 贪婪分配 | O(n²) | n > 10 时回退 |
| TDoA 求解 | O(1) | 2x2 系统，与 AP 数量无关 |

### 7.2 配置参数默认值

```rust
// 检测配置
DetectionConfig {
    sample_rate: 1000.0,        // Hz
    enable_heartbeat: false,    // 高灵敏度时启用
    min_confidence: 0.3,
}

// 追踪配置
TrackerConfig {
    birth_hits_required: 2,
    max_active_misses: 3,
    max_lost_age_secs: 30.0,
    reid_threshold: 0.35,
    gate_mahalanobis_sq: 9.0,   // 3σ in 3D
    obs_noise_var: 2.25,        // 1.5m²
    process_noise_var: 0.01,    // (m/s²)²
}

// 警报配置
AlertConfig {
    escalation_timeout_secs: 300,  // 5分钟
    max_pending_alerts: 50,
}
```

---

*文档结束*
