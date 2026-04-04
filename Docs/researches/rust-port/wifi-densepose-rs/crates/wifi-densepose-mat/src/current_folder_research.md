# WiFi-DensePose MAT (Mass Casualty Assessment Tool) - 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src`  
**版本**: 0.3.0  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 系统定位

`wifi-densepose-mat` 是一个基于 WiFi Channel State Information (CSI) 的灾难幸存者检测与定位系统。它是 WiFi-DensePose 项目的核心扩展模块，专门用于大规模伤亡事件（Mass Casualty Incidents）的搜救场景。

### 1.2 核心使用场景

| 场景类型 | 描述 | 典型环境 |
|---------|------|---------|
| 地震搜救 | 检测被埋在瓦砾下的幸存者 | 倒塌建筑物内部 |
| 建筑坍塌 | 定位被困人员 | 多层建筑废墟 |
| 雪崩救援 | 探测被雪掩埋的受害者 | 积雪层下 |
| 矿难救援 | 检测矿井坍塌后的幸存者 | 地下矿井 |
| 洪水救援 | 定位被困在淹没建筑中的人员 | 水下/半水下环境 |

### 1.3 核心职责

1. **生命体征检测**: 通过 WiFi CSI 信号分析检测呼吸、心跳和微动
2. **幸存者定位**: 3D 位置估计（包括深度/掩埋深度）
3. **伤情分类**: 基于 START 协议的自动分诊（Triage）
4. **实时告警**: 优先级驱动的告警生成与分发
5. **多目标跟踪**: 持续跟踪多个幸存者的状态变化

---

## 2. 功能点目的

### 2.1 模块架构概览

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-mat                           │
├─────────────┬─────────────┬─────────────┬───────────────────────┤
│   Domain    │  Detection  │ Localization│      Alerting         │
│  (领域模型)  │  (检测引擎)  │  (定位服务)  │      (告警系统)        │
├─────────────┴─────────────┴─────────────┴───────────────────────┤
│                        Integration Layer                         │
│              (CSI接收器 / 硬件适配器 / NN适配器)                   │
├─────────────────────────────────────────────────────────────────┤
│                         ML Module                                │
│              (碎片模型 / 生命体征分类器 / 不确定性估计)             │
├─────────────────────────────────────────────────────────────────┤
│                        Tracking Module                           │
│              (Kalman滤波 / CSI指纹 / 生命周期管理)                │
├─────────────────────────────────────────────────────────────────┤
│                         API Layer                                │
│              (REST API / WebSocket / DTOs)                      │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 功能模块详解

#### 2.2.1 Domain 模块 (`src/domain/`)

| 文件 | 核心类型 | 功能目的 |
|-----|---------|---------|
| `survivor.rs` | `Survivor`, `SurvivorId` | 幸存者实体，管理生命体征历史、分诊状态 |
| `disaster_event.rs` | `DisasterEvent`, `DisasterType` | 灾难事件聚合根，管理扫描区域和幸存者集合 |
| `vital_signs.rs` | `VitalSignsReading`, `BreathingPattern`, `HeartbeatSignature` | 生命体征值对象，置信度计算 |
| `triage.rs` | `TriageStatus`, `TriageCalculator` | START 协议分诊逻辑 |
| `scan_zone.rs` | `ScanZone`, `ZoneBounds` | 扫描区域定义（矩形/圆形/多边形） |
| `alert.rs` | `Alert`, `Priority`, `AlertPayload` | 告警实体，生命周期管理 |
| `coordinates.rs` | `Coordinates3D`, `LocationUncertainty`, `DebrisProfile` | 3D坐标系统，不确定性模型，碎片材料属性 |
| `events.rs` | `DomainEvent`, `EventStore` | 领域事件溯源（检测/告警/区域/系统/跟踪事件） |

#### 2.2.2 Detection 模块 (`src/detection/`)

| 文件 | 核心组件 | 算法/技术 |
|-----|---------|----------|
| `pipeline.rs` | `DetectionPipeline` | CSI数据缓冲、多检测器协调、ML增强融合 |
| `breathing.rs` | `BreathingDetector` | FFT频谱分析，0.1-0.67 Hz 频段检测，16 BPM 典型值 |
| `heartbeat.rs` | `HeartbeatDetector` | 微多普勒分析，0.8-3.3 Hz 频段，呼吸谐波抑制 |
| `movement.rs` | `MovementClassifier` | 信号方差分析，周期性检测，运动类型分类 |
| `ensemble.rs` | `EnsembleClassifier` | 加权投票融合（呼吸50%/心跳30%/运动20%） |

**检测算法流程**:
```
CSI Data (amplitude + phase)
    ↓
┌─────────────────────────────────────┐
│ 1. Breathing Detection (FFT)        │ → BreathingPattern {rate_bpm, amplitude, regularity}
│ 2. Heartbeat Detection (micro-Doppler) │ → HeartbeatSignature {rate_bpm, variability}
│ 3. Movement Classification          │ → MovementProfile {type, intensity, is_voluntary}
└─────────────────────────────────────┘
    ↓
Ensemble Classification (weighted voting)
    ↓
Triage Status (START Protocol)
```

#### 2.2.3 Localization 模块 (`src/localization/`)

| 文件 | 核心组件 | 算法/技术 |
|-----|---------|----------|
| `triangulation.rs` | `Triangulator` | RSSI对数距离模型，最小二乘三边测量，TDoA支持 |
| `depth.rs` | `DepthEstimator` | 信号衰减模型，碎片材料穿透估计 |
| `fusion.rs` | `PositionFuser`, `LocalizationService` | 多源位置融合，时序平滑（指数加权移动平均） |

**定位算法**:
- **2D定位**: 基于 RSSI 的对数距离路径损耗模型 + 线性最小二乘
- **深度估计**: 信号衰减 = 总衰减 - 自由空间损耗，考虑碎片材料衰减系数
- **不确定性**: GDOP（几何精度因子）+ 残差 RMSE

#### 2.2.4 Tracking 模块 (`src/tracking/`)

| 文件 | 核心组件 | 算法/技术 |
|-----|---------|----------|
| `tracker.rs` | `SurvivorTracker` | 多目标跟踪主控制器，匈牙利算法/贪心分配 |
| `kalman.rs` | `KalmanState` | 6维状态（位置+速度）常速模型，Mahalanobis门控 |
| `fingerprint.rs` | `CsiFingerprint` | 生物特征指纹（呼吸率/幅度/心跳/位置），加权距离匹配 |
| `lifecycle.rs` | `TrackLifecycle` | 状态机：Tentative → Active → Lost → Terminated/Rescued |

**跟踪流程**:
```
Observations (from Detection)
    ↓
1. Kalman Predict (for all non-terminal tracks)
    ↓
2. Mahalanobis Gating (position-based association)
    ↓
3. Hungarian/Greedy Assignment
    ↓
4. Re-identification (fingerprint matching for Lost tracks)
    ↓
5. Birth (new tracks for unmatched observations)
    ↓
6. Kalman Update + Vitals Update
    ↓
7. Lifecycle Transitions (hit/miss/expire)
```

#### 2.2.5 ML 模块 (`src/ml/`)

| 文件 | 核心组件 | 功能 |
|-----|---------|------|
| `debris_model.rs` | `DebrisModel`, `DebrisFeatures` | 碎片材料分类（混凝土/木材/金属等），信号衰减预测，深度估计 |
| `vital_signs_classifier.rs` | `VitalSignsClassifier` | 基于NN的生命体征分类，Monte Carlo Dropout不确定性估计 |

**特征提取** (`DebrisFeatures`):
- 幅度衰减（64维）
- 相移模式（64维）
- 衰落轮廓（16维）
- 标量特征：相干带宽、延迟扩展、SNR、多径丰富度、时序稳定性

#### 2.2.6 Alerting 模块 (`src/alerting/`)

| 文件 | 核心组件 | 功能 |
|-----|---------|------|
| `generator.rs` | `AlertGenerator` | 告警内容生成，推荐救援行动 |
| `dispatcher.rs` | `AlertDispatcher` | 告警分发，超时升级，处理器链（Console/Audio） |
| `triage_service.rs` | `TriageService`, `PriorityCalculator` | 大规模伤亡评估，资源需求计算 |

#### 2.2.7 API 模块 (`src/api/`)

| 文件 | 核心组件 | 功能 |
|-----|---------|------|
| `handlers.rs` | REST handlers | 事件/区域/幸存者/告警/扫描控制端点 |
| `dto.rs` | Request/Response DTOs | 序列化/反序列化，OpenAPI风格文档 |
| `state.rs` | `AppState` | 共享状态（事件存储、告警存储、广播通道、检测管道） |
| `websocket.rs` | WebSocket handler | 实时 survivor/alert 流，订阅管理 |
| `error.rs` | `ApiError` | 统一错误处理，HTTP状态码映射 |

**API 端点**:
```
GET  /api/v1/mat/events              # 列出灾难事件
POST /api/v1/mat/events              # 创建事件
GET  /api/v1/mat/events/{id}         # 获取事件详情
GET  /api/v1/mat/events/{id}/zones   # 列出区域
POST /api/v1/mat/events/{id}/zones   # 添加区域
GET  /api/v1/mat/events/{id}/survivors # 列出幸存者
GET  /api/v1/mat/events/{id}/alerts  # 列出告警
POST /api/v1/mat/alerts/{id}/acknowledge # 确认告警
POST /api/v1/mat/scan/csi            # 推送CSI数据
POST /api/v1/mat/scan/control        # 扫描控制
GET  /api/v1/mat/scan/status         # 管道状态
WS   /ws/mat/stream                  # WebSocket实时流
```

---

## 3. 具体技术实现

### 3.1 关键数据流

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Data Flow Architecture                           │
└─────────────────────────────────────────────────────────────────────────┘

Hardware (ESP32/Intel 5300/Atheros)
    ↓ CSI Packets
CSI Receiver (UDP/Serial/PCAP)
    ↓ Parsed CSI {amplitudes[], phases[]}
DetectionPipeline::add_data()
    ↓ Buffered (30s window)
DetectionPipeline::process_zone()
    ↓
┌─────────────────────────────────────────────────────────────────────┐
│ DetectionPipeline::detect_from_buffer()                             │
│ ├── BreathingDetector::detect()  → FFT → dominant frequency         │
│ ├── HeartbeatDetector::detect()  → notch filter → micro-Doppler     │
│ └── MovementClassifier::classify() → variance + periodicity         │
└─────────────────────────────────────────────────────────────────────┘
    ↓ VitalSignsReading
EnsembleClassifier::classify()
    ↓ EnsembleResult {confidence, recommended_triage}
SurvivorTracker::update()
    ↓
┌─────────────────────────────────────────────────────────────────────┐
│ Tracker Update Cycle                                                │
│ ├── Kalman predict                                                  │
│ ├── Mahalanobis gating                                              │
│ ├── Hungarian assignment                                            │
│ ├── Fingerprint re-identification                                   │
│ └── Lifecycle state machine                                         │
└─────────────────────────────────────────────────────────────────────┘
    ↓ TrackedSurvivor
LocalizationService::estimate_position()
    ↓ Coordinates3D (x, y, z with uncertainty)
AlertGenerator::generate()
    ↓ Alert
AlertDispatcher::dispatch()
    ↓ WebSocket broadcast / Console / Audio
```

### 3.2 关键数据结构

#### 3.2.1 CSI 数据缓冲
```rust
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,    // 幅度样本
    pub phases: Vec<f64>,        // 相位样本（已解卷绕）
    pub timestamps: Vec<f64>,    // 时间戳
    pub sample_rate: f64,        // 采样率（典型 1000 Hz）
}
```

#### 3.2.2 生命体征读取
```rust
pub struct VitalSignsReading {
    pub breathing: Option<BreathingPattern>,    // 呼吸模式
    pub heartbeat: Option<HeartbeatSignature>,  // 心跳特征
    pub movement: MovementProfile,              // 运动轮廓
    pub timestamp: DateTime<Utc>,
    pub confidence: ConfidenceScore,            // 0.0-1.0
}

pub struct BreathingPattern {
    pub rate_bpm: f32,           // 呼吸率（典型 12-20 BPM）
    pub amplitude: f32,          // 信号幅度
    pub regularity: f32,         // 规律性 0.0-1.0
    pub pattern_type: BreathingType, // Normal/Shallow/Labored/Irregular/Agonal/Apnea
}
```

#### 3.2.3 跟踪状态
```rust
pub enum TrackState {
    Tentative { hits: u32 },     // 新检测，需确认
    Active,                      // 已确认，正常跟踪
    Lost { miss_count: u32, lost_since: Instant }, // 信号丢失
    Terminated,                  // 终止（无法恢复）
    Rescued,                     // 已救援
}

pub struct TrackerConfig {
    pub birth_hits_required: u32,      // 默认 2
    pub max_active_misses: u32,        // 默认 3
    pub max_lost_age_secs: f64,        // 默认 30.0
    pub reid_threshold: f32,           // 默认 0.35
    pub gate_mahalanobis_sq: f64,      // 默认 9.0 (3σ)
    pub obs_noise_var: f64,            // 默认 2.25
    pub process_noise_var: f64,        // 默认 0.01
}
```

### 3.3 关键算法实现

#### 3.3.1 呼吸检测（FFT 方法）
```rust
// 1. 计算频谱
let spectrum = compute_spectrum(csi_amplitudes);

// 2. 在呼吸频段 (0.1-0.67 Hz) 找主导频率
let min_freq = 4.0 / 60.0;  // 4 BPM
let max_freq = 40.0 / 60.0; // 40 BPM
let (dominant_freq, amplitude) = find_dominant_frequency(&spectrum, sample_rate, min_freq, max_freq);

// 3. 计算规律性（频谱峰值集中度）
let regularity = calculate_regularity(&spectrum, dominant_freq, sample_rate);

// 4. 分类呼吸类型
let pattern_type = classify_pattern(rate_bpm, regularity);
```

#### 3.3.2 Kalman 滤波（6维常速模型）
```rust
// 状态向量: [px, py, pz, vx, vy, vz]
// 预测: x = F * x, 其中 F = I + dt * [[0, I], [0, 0]]
// 更新: K = P * H^T * (H * P * H^T + R)^-1
//       x = x + K * (z - H * x)
//       P = (I - K * H) * P
```

#### 3.3.3 指纹距离计算
```rust
// 加权归一化欧氏距离
const W_BREATHING_RATE: f32 = 0.40;
const W_BREATHING_AMP: f32 = 0.25;
const W_HEARTBEAT: f32 = 0.20;
const W_LOCATION: f32 = 0.15;

// 特征归一化范围
const BREATHING_RATE_RANGE: f32 = 30.0;
const BREATHING_AMP_RANGE: f32 = 1.0;
const HEARTBEAT_RANGE: f32 = 80.0;
const LOCATION_RANGE: f32 = 20.0;

// 距离 = weighted_sum(normalized_deltas)
// 阈值 ~0.35 表示匹配
```

### 3.4 协议与配置

#### 3.4.1 Cargo.toml 特性
```toml
[features]
default = ["std", "api", "ruvector"]
ruvector = ["dep:ruvector-solver", "dep:ruvector-temporal-tensor"]
api = ["dep:serde", "chrono/serde", "geo/use-serde"]
portable = ["low-power"]
low-power = []
distributed = ["tokio/sync"]
drone = ["distributed"]
```

#### 3.4.2 分诊协议（START）
| 分诊状态 | 条件 | 优先级 | 颜色 |
|---------|------|-------|------|
| Immediate | 呼吸>30或<10 BPM，或无呼吸但有运动，或濒死呼吸 | 1 | 红 |
| Delayed | 正常呼吸 + 有限运动 | 2 | 黄 |
| Minor | 正常呼吸 + 主动运动 | 3 | 绿 |
| Deceased | 无生命体征 | 4 | 黑 |
| Unknown | 数据不足 | 5 | 灰 |

---

## 4. 关键代码路径与文件引用

### 4.1 主入口点

| 入口 | 文件路径 | 描述 |
|-----|---------|------|
| 库入口 | `src/lib.rs` | `DisasterResponse` 主协调器，`DisasterConfig` 配置 |
| 模块声明 | `src/*/mod.rs` | 各模块的公共接口定义 |

### 4.2 核心业务流程

**初始化流程**:
```
lib.rs:DisasterResponse::new()
  ├── DetectionPipeline::new()
  ├── LocalizationService::new()
  ├── AlertDispatcher::new()
  └── SurvivorTracker::with_defaults()
```

**扫描周期流程**:
```
lib.rs:DisasterResponse::scan_cycle()
  ├── detection_pipeline.process_zone(zone)
  │   ├── detect_from_buffer() → VitalSignsReading
  │   └── enhance_with_ml() [optional]
  ├── ensemble_classifier.classify() → EnsembleResult
  ├── localization_service.estimate_position() → Coordinates3D
  ├── event.record_detection() → Survivor
  └── alert_dispatcher.dispatch() → Alert
```

**API CSI 数据推送**:
```
api/handlers.rs:push_csi_data()
  ├── 验证输入数据
  ├── state.detection_pipeline().add_data()
  └── 返回 PushCsiDataResponse
```

### 4.3 关键算法文件

| 算法 | 文件 | 关键函数 |
|-----|------|---------|
| FFT 呼吸检测 | `detection/breathing.rs` | `detect()`, `compute_spectrum()`, `find_dominant_frequency()` |
| 微多普勒心跳检测 | `detection/heartbeat.rs` | `detect()`, `remove_breathing_component()`, `compute_micro_doppler_spectrum()` |
| 运动分类 | `detection/movement.rs` | `classify()`, `calculate_variance()`, `calculate_periodicity()` |
| 集成分类 | `detection/ensemble.rs` | `classify()`, `determine_triage()` |
| Kalman 滤波 | `tracking/kalman.rs` | `predict()`, `update()`, `mahalanobis_distance_sq()` |
| 指纹匹配 | `tracking/fingerprint.rs` | `from_vitals()`, `distance()`, `matches()` |
| 生命周期管理 | `tracking/lifecycle.rs` | `hit()`, `miss()`, `check_lost_expiry()` |
| 三边测量 | `localization/triangulation.rs` | `estimate_position()`, `trilaterate()`, `rssi_to_distance()` |
| 深度估计 | `localization/depth.rs` | `estimate_depth()`, `free_space_path_loss()` |

### 4.4 测试文件

| 测试文件 | 覆盖范围 |
|---------|---------|
| `tests/integration_adr001.rs` | ADR-001 集成测试：确定性合成 CSI 数据的全流程验证 |

---

## 5. 依赖与外部交互

### 5.1 Workspace 依赖

| Crate | 路径 | 用途 |
|-------|------|------|
| `wifi-densepose-core` | `../wifi-densepose-core` | 核心类型和工具 |
| `wifi-densepose-signal` | `../wifi-densepose-signal` | 信号处理原语 |
| `wifi-densepose-nn` | `../wifi-densepose-nn` | ONNX 推理后端 |
| `ruvector-solver` | workspace | TDoA 三角测量求解器（可选） |
| `ruvector-temporal-tensor` | workspace | 时序张量压缩（可选） |

### 5.2 外部 crates

| Crate | 用途 |
|-------|------|
| `tokio` | 异步运行时 |
| `axum` | Web 框架（REST + WebSocket） |
| `chrono` | 时间处理 |
| `uuid` | UUID 生成 |
| `geo` | 地理坐标计算 |
| `ndarray` | N维数组（ML输入） |
| `rustfft` | FFT 计算 |
| `parking_lot` | 高性能同步原语 |
| `tracing` | 结构化日志 |
| `thiserror` / `anyhow` | 错误处理 |
| `serde` | 序列化（可选，api特性） |

### 5.3 硬件接口

| 硬件类型 | 接口 | 配置方法 |
|---------|------|---------|
| ESP32 | 串口 | `HardwareConfig::esp32(port, baud)` |
| Intel 5300 | 网络接口 + Linux CSI Tool | `HardwareConfig::intel_5300(interface)` |
| Atheros (ath9k/10k/11k) | 网络接口 | `HardwareConfig::atheros(interface, driver)` |
| UDP 接收器 | 网络 | `HardwareConfig::udp_receiver(addr, port)` |
| PCAP 回放 | 文件 | `PcapCsiReader` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 技术风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|-----|---------|------|---------|
| 心跳检测可靠性 | 中 | 心跳信号幅度小 (~0.5mm 胸壁运动)，易被呼吸谐波淹没 | 使用陷波滤波器抑制呼吸谐波，多采样平均 |
| 金属碎片干扰 | 高 | 金属结构会反射/吸收 WiFi 信号，导致检测盲区 | 多 AP 部署，材料分类模型 |
| 深度估计精度 | 中 | 深度估计依赖衰减模型，实际环境复杂 | 结合多径分析，ML 增强 |
| 实时性保证 | 中 | 扫描周期涉及多个计算密集型步骤 | 并行处理，GPU 加速（可选特性） |

#### 6.1.2 实现风险

| 风险 | 位置 | 描述 |
|-----|------|------|
| 模拟 RSSI | `localization/fusion.rs:81` | `simulate_rssi_measurements()` 返回空，实际 RSSI 需要 ESP32 mesh 或 Linux WiFi 接口 |
| ONNX 可选依赖 | `ml/` | ML 模型在 `onnx` 特性未启用时回退到基于规则的分类 |
| 内存使用 | `detection/pipeline.rs` | CSI 缓冲保留 30 秒数据，高采样率时内存占用大 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|-----|-------|------|
| 最小检测时长 | 5 秒 | `DetectionPipeline::process_zone()` 要求至少 5 秒数据 |
| 最大缓冲时长 | 30 秒 | 自动丢弃旧数据 |
| 最大深度估计 | 10 米 | `DepthEstimatorConfig::max_depth` |
| 跟踪丢失超时 | 30 秒 | `TrackerConfig::max_lost_age_secs` |
| 终端状态清理 | 60 秒 | Terminated 轨道在 60 秒后移除 |
| 呼吸检测范围 | 4-40 BPM | `BreathingDetectorConfig` |
| 心跳检测范围 | 30-200 BPM | `HeartbeatDetectorConfig` |
| 最大事件数 | 1000 | `ApiConfig::max_events` |
| 每事件最大幸存者 | 10000 | `ApiConfig::max_survivors_per_event` |

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **RSSI 采集实现**
   - 当前 `simulate_rssi_measurements()` 返回空向量
   - 建议：实现 ESP32 mesh 网络 RSSI 采集或集成 Linux WiFi 驱动接口

2. **持久化存储**
   - 当前使用 `InMemoryEventStore`，重启后数据丢失
   - 建议：添加磁盘/数据库持久化实现

3. **配置热重载**
   - 当前配置在初始化后固定
   - 建议：支持运行时配置更新

#### 6.3.2 中期改进

4. **多传感器融合**
   - 当前仅支持 WiFi CSI
   - 建议：集成雷达、红外、声音等多模态传感器

5. **自适应检测阈值**
   - 当前阈值固定或基于简单启发式
   - 建议：基于环境噪声自适应调整检测阈值

6. **分布式部署**
   - `distributed` 特性已定义但未完全实现
   - 建议：多节点协调，中心汇聚

#### 6.3.3 长期改进

7. **在线学习**
   - 当前 ML 模型静态
   - 建议：现场数据持续学习，模型自适应

8. **数字孪生集成**
   - 与建筑信息模型 (BIM) 集成
   - 可视化幸存者位置在 3D 建筑模型中

9. **预测性分析**
   - 基于生命体征趋势预测幸存者状态恶化
   - 提前告警救援优先级变化

### 6.4 代码质量观察

| 方面 | 评估 | 备注 |
|-----|------|------|
| 文档 | 优秀 | 详细的 rustdoc，OpenAPI 风格端点文档 |
| 测试 | 良好 | 单元测试覆盖主要组件，集成测试验证 ADR-001 |
| 错误处理 | 良好 | 使用 `thiserror`，明确的错误类型层次 |
| 并发安全 | 良好 | 使用 `parking_lot::RwLock`，原子操作 |
| 性能 | 中等 | 存在内存分配优化空间（如预分配缓冲区） |
| 可配置性 | 良好 | Builder 模式，特性标志控制功能 |

---

## 7. 附录

### 7.1 文件清单

```
src/
├── lib.rs                      # 库入口，DisasterResponse 主协调器
├── alerting/
│   ├── mod.rs                  # 告警模块公共接口
│   ├── dispatcher.rs           # AlertDispatcher，告警分发
│   ├── generator.rs            # AlertGenerator，告警生成
│   └── triage_service.rs       # TriageService，分诊服务
├── api/
│   ├── mod.rs                  # API 模块，路由定义
│   ├── dto.rs                  # 数据传输对象
│   ├── error.rs                # API 错误类型
│   ├── handlers.rs             # HTTP 请求处理器
│   ├── state.rs                # 应用状态管理
│   └── websocket.rs            # WebSocket 处理器
├── detection/
│   ├── mod.rs                  # 检测模块公共接口
│   ├── breathing.rs            # 呼吸检测器
│   ├── ensemble.rs             # 集成分类器
│   ├── heartbeat.rs            # 心跳检测器
│   ├── movement.rs             # 运动分类器
│   └── pipeline.rs             # 检测管道
├── domain/
│   ├── mod.rs                  # 领域模块公共接口
│   ├── alert.rs                # Alert 实体
│   ├── coordinates.rs          # 坐标和位置不确定性
│   ├── disaster_event.rs       # DisasterEvent 聚合根
│   ├── events.rs               # 领域事件和 EventStore
│   ├── scan_zone.rs            # ScanZone 实体
│   ├── survivor.rs             # Survivor 实体
│   ├── triage.rs               # TriageStatus 和计算器
│   └── vital_signs.rs          # 生命体征值对象
├── integration/
│   ├── mod.rs                  # 集成层公共接口
│   ├── csi_receiver.rs         # CSI 接收器（UDP/串口/PCAP）
│   ├── hardware_adapter.rs     # 硬件适配器
│   ├── neural_adapter.rs       # NN 适配器
│   └── signal_adapter.rs       # 信号适配器
├── localization/
│   ├── mod.rs                  # 定位模块公共接口
│   ├── depth.rs                # 深度估计器
│   ├── fusion.rs               # 位置融合服务
│   └── triangulation.rs        # 三角测量
├── ml/
│   ├── mod.rs                  # ML 模块公共接口
│   ├── debris_model.rs         # 碎片穿透模型
│   └── vital_signs_classifier.rs # 生命体征分类器
└── tracking/
    ├── mod.rs                  # 跟踪模块公共接口
    ├── fingerprint.rs          # CSI 指纹
    ├── kalman.rs               # Kalman 滤波器
    ├── lifecycle.rs            # 轨道生命周期
    └── tracker.rs              # 幸存者跟踪器

tests/
└── integration_adr001.rs       # ADR-001 集成测试
```

### 7.2 关键常数参考

| 常数 | 值 | 位置 |
|-----|---|------|
| 典型呼吸率 | 12-20 BPM | `vital_signs.rs` |
| 典型心率 | 60-100 BPM | `vital_signs.rs` |
| 呼吸频段 | 0.1-0.67 Hz | `breathing.rs` |
| 心跳频段 | 0.8-3.3 Hz | `heartbeat.rs` |
| 最小传感器数 | 3 | `triangulation.rs` |
| 路径损耗指数 | 3.0 (室内) | `triangulation.rs` |
| 混凝土衰减 | 25 dB/m | `debris_model.rs` |
| 金属衰减 | 50 dB/m | `debris_model.rs` |

---

*文档结束*
