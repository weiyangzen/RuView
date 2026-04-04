# WiFi-DensePose MAT (Mass Casualty Assessment Tool) - 深度研究文档

**目标文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/lib.rs`  
**Crate版本**: 0.3.0  
**研究执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 核心定位

`wifi-densepose-mat` 是 WiFi-DensePose 系统的 **灾难响应扩展模块**，专门用于通过 WiFi Channel State Information (CSI) 分析实现：

- **受困人员检测**: 在瓦砾、废墟或倒塌结构中检测人类幸存者
- **生命体征监测**: 呼吸模式、心跳特征、运动检测
- **幸存者定位**: 3D 位置估计，穿透障碍物
- **伤情分类**: 符合 START 协议的自动分诊
- **实时告警**: 基于优先级的告警生成和分发

### 1.2 应用场景

| 场景类型 | 典型环境 | 技术挑战 |
|---------|---------|---------|
| 地震搜救 | 倒塌建筑、混凝土废墟 | 深层穿透、金属干扰 |
| 建筑坍塌 | 爆炸、结构失效现场 | 混合材料、空洞分布 |
| 雪崩救援 | 积雪覆盖区域 | 高湿度信号衰减 |
| 矿难救援 | 地下隧道、土壤覆盖 | 深度估计、空气供应 |
| 洪水救援 | 淹没区域 | 饱和介质、多径效应 |

### 1.3 架构角色

在整体系统中，MAT crate 位于应用层，协调以下子系统：

```
┌─────────────────────────────────────────────────────────────┐
│                    wifi-densepose-mat                        │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ Detection│  │ Localization │  │      Alerting       │   │
│  │ Context  │  │   Context    │  │     Context         │   │
│  └────┬─────┘  └──────┬───────┘  └──────────┬──────────┘   │
│       └───────────────┼─────────────────────┘              │
│                       │                                     │
│            ┌──────────▼──────────┐                         │
│            │   Integration Layer │ ← 硬件适配、信号转换     │
│            │  (Anti-Corruption)  │                         │
│            └──────────┬──────────┘                         │
└───────────────────────┼─────────────────────────────────────┘
                        │
    ┌───────────────────┼───────────────────┐
    ▼                   ▼                   ▼
┌─────────┐      ┌────────────┐      ┌──────────┐
│-signal  │      │    -nn     │      │  -core   │
│ CSI处理  │      │ ONNX推理    │      │ 核心类型  │
└─────────┘      └────────────┘      └──────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 灾难事件管理 (`DisasterResponse`)

**目的**: 作为协调器管理整个灾难响应生命周期。

**关键能力**:
- 多扫描区域 (ScanZone) 管理
- CSI 数据摄取和缓冲 (`push_csi_data`)
- 连续扫描循环 (`start_scanning` / `scan_cycle`)
- 事件溯源 (Event Sourcing) 集成

**代码位置**: `lib.rs` 第 291-557 行

```rust
pub struct DisasterResponse {
    config: DisasterConfig,
    event: Option<DisasterEvent>,
    detection_pipeline: DetectionPipeline,
    localization_service: LocalizationService,
    alert_dispatcher: AlertDispatcher,
    event_store: Arc<dyn EventStore>,
    ensemble_classifier: EnsembleClassifier,
    tracker: SurvivorTracker,
    running: AtomicBool,
}
```

#### 2.1.2 生命体征检测管道 (`DetectionPipeline`)

**目的**: 从原始 CSI 数据中提取生命体征信号。

**检测维度**:

| 检测器 | 信号源 | 频率范围 | 用途 |
|-------|-------|---------|------|
| `BreathingDetector` | 幅度变化 | 0.1-0.5 Hz (6-30 BPM) | 呼吸率、模式 |
| `HeartbeatDetector` | 相位变化 | 1-3 Hz (60-180 BPM) | 心率、变异性 |
| `MovementClassifier` | 幅度/相位 | 0.5-10 Hz | 运动类型、意识状态 |

**处理流程**:
1. CSI 数据缓冲 (`CsiDataBuffer`) - 最少需要 5 秒数据
2. 并行信号处理 (呼吸 + 心跳 + 运动)
3. ML 增强 (可选) - 使用 ONNX 模型提升检测精度
4. 置信度阈值过滤

**代码位置**: `src/detection/pipeline.rs`

#### 2.1.3 集成分类器 (`EnsembleClassifier`)

**目的**: 综合多个检测器输出，生成统一的分诊建议。

**权重配置** (默认):
- 呼吸信号: 50% (最强生命指标)
- 心跳信号: 30% (高置信度确认)
- 运动信号: 20% (区分活动/被困)

**分诊逻辑**:
- **Immediate (红色)**: 濒死呼吸、呼吸暂停、过快/过慢呼吸率
- **Delayed (黄色)**: 正常呼吸 + 有限运动
- **Minor (绿色)**: 正常呼吸 + 主动运动
- **Deceased (黑色)**: 无生命体征

**代码位置**: `src/detection/ensemble.rs`

#### 2.1.4 幸存者追踪 (`SurvivorTracker`)

**目的**: 跨时间帧关联检测，维护稳定的幸存者身份。

**核心组件**:
- **KalmanState**: 3D 位置滤波 (恒速模型)
- **CsiFingerprint**: 生物特征重识别 (跨信号间隙)
- **TrackLifecycle**: 状态机 (Tentative → Active → Lost → Terminated)

**数据关联算法**:
- Mahalanobis 门控 (默认阈值: 9.0)
- 匈牙利算法 (≤10 轨道) / 贪心算法 (>10 轨道)
- 指纹重识别 (CSI 特征匹配)

**代码位置**: `src/tracking/tracker.rs`

#### 2.1.5 定位服务 (`LocalizationService`)

**目的**: 估计幸存者的 3D 位置。

**技术方法**:
- **RSSI 三角测量**: 基于信号强度的距离估计
- **ToA 定位**: 到达时间测量 (纳秒级精度)
- **TDoA 解算**: 多 AP 时间差定位 (使用 NeumannSolver)
- **深度估计**: 基于信号衰减的埋深估计

**代码位置**: `src/localization/triangulation.rs`

#### 2.1.6 告警系统 (`AlertDispatcher`)

**目的**: 向救援队伍分发紧急通知。

**告警生命周期**:
```
Pending → Acknowledged → InProgress → Resolved
   ↓
Escalated (超时升级)
```

**处理器类型**:
- `ConsoleAlertHandler`: 控制台/日志输出
- `AudioAlertHandler`: 音频警报 (支持模式编码)
- 可扩展的自定义处理器接口

**代码位置**: `src/alerting/dispatcher.rs`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 领域实体

```rust
// 幸存者实体 (src/domain/survivor.rs)
pub struct Survivor {
    id: SurvivorId,                    // UUID v4
    zone_id: ScanZoneId,
    first_detected: DateTime<Utc>,
    last_updated: DateTime<Utc>,
    location: Option<Coordinates3D>,
    vital_signs: VitalSignsHistory,    // 最多 100 条记录
    triage_status: TriageStatus,
    status: SurvivorStatus,            // Active/Rescued/Lost/Deceased
    confidence: f64,
    metadata: SurvivorMetadata,
    alert_sent: bool,
}

// 生命体征读数 (src/domain/vital_signs.rs)
pub struct VitalSignsReading {
    pub breathing: Option<BreathingPattern>,      // 呼吸模式
    pub heartbeat: Option<HeartbeatSignature>,    // 心跳特征
    pub movement: MovementProfile,                // 运动档案
    pub timestamp: DateTime<Utc>,
    pub confidence: ConfidenceScore,              // 0.0-1.0 钳制
}

// 呼吸模式
pub struct BreathingPattern {
    pub rate_bpm: f32,           // 呼吸率 (正常: 12-20)
    pub amplitude: f32,          // 信号幅度
    pub regularity: f32,         // 规律性 (0.0-1.0)
    pub pattern_type: BreathingType,  // Normal/Shallow/Labored/Irregular/Agonal/Apnea
}
```

#### 3.1.2 CSI 数据缓冲

```rust
// src/detection/pipeline.rs
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,     // 幅度样本
    pub phases: Vec<f64>,         // 相位样本 (已解卷绕)
    pub timestamps: Vec<f64>,     // 时间戳
    pub sample_rate: f64,         // 采样率 (Hz)
}

// 自动滑动窗口 (30 秒最大)
fn add_data(&self, amplitudes: &[f64], phases: &[f64]) {
    let mut buffer = self.data_buffer.write();
    buffer.add_samples(amplitudes, phases);
    
    // 保留最近 30 秒
    let max_samples = (30.0 * self.config.sample_rate) as usize;
    if buffer.amplitudes.len() > max_samples {
        let drain_count = buffer.amplitudes.len() - max_samples;
        buffer.amplitudes.drain(0..drain_count);
        // ... 同样处理 phases, timestamps
    }
}
```

### 3.2 关键流程

#### 3.2.1 扫描周期流程 (`scan_cycle`)

```rust
// lib.rs 第 451-536 行
async fn scan_cycle(&mut self) -> Result<()> {
    let scan_start = Instant::now();
    let mut detections = Vec::new();

    // 1. 遍历所有活动区域
    for zone in event.zones() {
        if zone.status() != &ZoneStatus::Active { continue; }

        // 2. 处理 CSI 数据
        let detection_result = self.detection_pipeline.process_zone(zone).await?;
        
        if let Some(vital_signs) = detection_result {
            // 3. 集成分类
            let ensemble_result = self.ensemble_classifier.classify(&vital_signs);
            
            if ensemble_result.confidence >= self.config.confidence_threshold {
                // 4. 定位估计
                let location = self.localization_service
                    .estimate_position(&vital_signs, zone);
                
                detections.push((zone_id, zone_name, vital_signs, location, ensemble_result));
            }
        }
        
        // 5. 记录区域扫描事件
        self.event_store.append(DomainEvent::Zone(...));
    }

    // 6. 处理检测 (创建/更新幸存者)
    for detection in detections {
        let survivor = event.record_detection(zone_id, vitals, location)?;
        
        // 7. 发出检测事件
        self.event_store.append(DomainEvent::Detection(SurvivorDetected {...}));
        
        // 8. 生成告警
        if survivor.should_alert() {
            let alert = self.alert_dispatcher.generate_alert(survivor)?;
            self.event_store.append(DomainEvent::Alert(AlertGenerated {...}));
            self.alert_dispatcher.dispatch(alert).await?;
        }
    }
    
    Ok(())
}
```

#### 3.2.2 三角测量算法

```rust
// src/localization/triangulation.rs
fn trilaterate(&self, distances: &[(SensorPosition, f64)]) -> Option<Coordinates3D> {
    // 使用线性化最小二乘法
    // 参考: https://en.wikipedia.org/wiki/Trilateration
    
    // 1. 以第一个传感器为参考点
    let (ref_sensor, ref_dist) = &distances[0];
    
    // 2. 构建线性方程组: A * [x, y]^T = b
    let n = distances.len() - 1;
    let mut a_matrix = vec![vec![0.0; 2]; n];
    let mut b_vector = vec![0.0; n];
    
    for (i, (sensor, dist)) in distances.iter().skip(1).enumerate() {
        // 平方距离差线性化
        a_matrix[i][0] = 2.0 * (sensor.x - ref_sensor.x);
        a_matrix[i][1] = 2.0 * (sensor.y - ref_sensor.y);
        b_vector[i] = ref_dist*ref_dist - dist*dist 
                    - ref_sensor.x*ref_sensor.x + sensor.x*sensor.x
                    - ref_sensor.y*ref_sensor.y + sensor.y*sensor.y;
    }
    
    // 3. 最小二乘求解: (A^T * A)^-1 * A^T * b
    let solution = self.solve_least_squares(&a_matrix, &b_vector)?;
    
    // 4. 计算不确定性 (GDOP)
    let uncertainty = self.calculate_uncertainty(&solution, distances);
    
    Some(Coordinates3D::new(solution[0], solution[1], 0.0, uncertainty))
}
```

#### 3.2.3 TDoA 定位 (ruvector 集成)

```rust
// src/localization/triangulation.rs (第 402-470 行)
#[cfg(feature = "ruvector")]
pub fn solve_tdoa_triangulation(
    tdoa_measurements: &[(usize, usize, f32)],  // (ap_i, ap_j, tdoa_seconds)
    ap_positions: &[(f32, f32)],
) -> Option<(f32, f32)> {
    const C: f32 = 3e8; // 光速 m/s
    
    // 累积法方程 (A^T A) 和 (A^T b)
    let mut ata = [[0.0_f32; 2]; 2];
    let mut atb = [0.0_f32; 2];
    
    for &(i, j, tdoa) in tdoa_measurements {
        let (xi, yi) = ap_positions[i];
        let (xj, yj) = ap_positions[j];
        
        // 线性化 TDoA: [xi - xj, yi - yj] * [x, y] = C * tdoa / 2 + ...
        let ai0 = xi - xj;
        let ai1 = yi - yj;
        let bi = C * tdoa / 2.0 + ((xi*xi - xj*xj) + (yi*yi - yj*yj)) / 2.0;
        
        // 累积到法方程
        ata[0][0] += ai0 * ai0;
        ata[0][1] += ai0 * ai1;
        ata[1][1] += ai1 * ai1;
        atb[0] += ai0 * bi;
        atb[1] += ai1 * bi;
    }
    
    // Tikhonov 正则化
    let lambda = 0.01;
    ata[0][0] += lambda;
    ata[1][1] += lambda;
    
    // 使用 NeumannSolver 或 Cramer 法则求解
    // ...
}
```

### 3.3 协议与接口

#### 3.3.1 REST API 端点

| 端点 | 方法 | 功能 |
|-----|------|------|
| `/api/v1/mat/events` | GET/POST | 事件列表/创建 |
| `/api/v1/mat/events/{id}` | GET | 事件详情 |
| `/api/v1/mat/events/{id}/zones` | GET/POST | 区域管理 |
| `/api/v1/mat/events/{id}/survivors` | GET | 幸存者列表 |
| `/api/v1/mat/events/{id}/alerts` | GET | 告警列表 |
| `/api/v1/mat/scan/csi` | POST | CSI 数据摄取 |
| `/api/v1/mat/scan/control` | POST | 扫描控制 |
| `/api/v1/mat/scan/status` | GET | 管道状态 |
| `/ws/mat/stream` | WebSocket | 实时数据流 |

#### 3.3.2 事件存储接口

```rust
// src/domain/events.rs
pub trait EventStore: Send + Sync {
    fn append(&self, event: DomainEvent) -> Result<(), MatError>;
    fn all(&self) -> Result<Vec<DomainEvent>, MatError>;
    fn since(&self, timestamp: DateTime<Utc>) -> Result<Vec<DomainEvent>, MatError>;
    fn for_survivor(&self, survivor_id: &SurvivorId) -> Result<Vec<DomainEvent>, MatError>;
}

// 内存实现 (默认)
pub struct InMemoryEventStore {
    events: parking_lot::RwLock<Vec<DomainEvent>>,
}
```

### 3.4 配置系统

#### 3.4.1 灾难配置 (`DisasterConfig`)

```rust
pub struct DisasterConfig {
    pub disaster_type: DisasterType,       // 灾难类型
    pub sensitivity: f64,                   // 检测灵敏度 (0.0-1.0)
    pub confidence_threshold: f64,          // 最小置信度
    pub max_depth: f64,                     // 最大扫描深度 (米)
    pub scan_interval_ms: u64,              // 扫描间隔 (毫秒)
    pub continuous_monitoring: bool,        // 连续监测
    pub alert_config: AlertConfig,          // 告警配置
}

// Builder 模式
let config = DisasterConfig::builder()
    .disaster_type(DisasterType::Earthquake)
    .sensitivity(0.8)
    .confidence_threshold(0.6)
    .max_depth(10.0)
    .build();
```

#### 3.4.2 检测配置 (`DetectionConfig`)

```rust
pub struct DetectionConfig {
    pub breathing: BreathingDetectorConfig,
    pub heartbeat: HeartbeatDetectorConfig,
    pub movement: MovementClassifierConfig,
    pub sample_rate: f64,
    pub enable_heartbeat: bool,
    pub min_confidence: f64,
    pub enable_ml: bool,                    // ML 增强开关
    pub ml_config: Option<MlDetectionConfig>,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
src/
├── lib.rs                    # Crate 根，DisasterResponse 协调器
├── domain/                   # 领域模型 (DDD)
│   ├── mod.rs               # 领域模块导出
│   ├── survivor.rs          # Survivor 实体 (424 行)
│   ├── vital_signs.rs       # 生命体征值对象 (375 行)
│   ├── disaster_event.rs    # 灾难事件聚合根 (495 行)
│   ├── scan_zone.rs         # 扫描区域 (494 行)
│   ├── events.rs            # 领域事件存储 (564 行)
│   ├── alert.rs             # 告警实体 (459 行)
│   ├── triage.rs            # START 分诊 (350 行)
│   └── coordinates.rs       # 3D 坐标系统 (371 行)
├── detection/               # 检测管道
│   ├── mod.rs               # 检测模块导出
│   ├── pipeline.rs          # DetectionPipeline (471 行)
│   ├── ensemble.rs          # 集成分类器 (327 行)
│   ├── breathing.rs         # 呼吸检测器
│   ├── heartbeat.rs         # 心跳检测器
│   └── movement.rs          # 运动分类器
├── localization/            # 定位服务
│   ├── mod.rs               # 定位模块导出
│   ├── triangulation.rs     # 三角测量 (498 行)
│   ├── depth.rs             # 深度估计
│   └── fusion.rs            # 位置融合
├── alerting/                # 告警系统
│   ├── mod.rs               # 告警模块导出
│   ├── dispatcher.rs        # AlertDispatcher (376 行)
│   ├── generator.rs         # 告警生成器
│   └── triage_service.rs    # 分诊服务
├── tracking/                # 目标追踪
│   ├── mod.rs               # 追踪模块导出
│   ├── tracker.rs           # SurvivorTracker (815 行)
│   ├── kalman.rs            # Kalman 滤波
│   ├── fingerprint.rs       # CSI 指纹
│   └── lifecycle.rs         # 轨道生命周期
├── ml/                      # 机器学习
│   ├── mod.rs               # ML 模块导出 (690 行)
│   ├── debris_model.rs      # 废墟穿透模型
│   └── vital_signs_classifier.rs  # 生命体征分类器
├── integration/             # 集成层 (ACL)
│   ├── mod.rs               # 集成模块导出 (235 行)
│   ├── signal_adapter.rs    # 信号适配器
│   ├── neural_adapter.rs    # 神经网络适配器
│   ├── hardware_adapter.rs  # 硬件适配器
│   └── csi_receiver.rs      # CSI 接收器
└── api/                     # REST API
    ├── mod.rs               # API 模块导出 (85 行)
    ├── handlers.rs          # HTTP 处理器 (1000+ 行)
    ├── dto.rs               # 数据传输对象
    ├── state.rs             # 应用状态
    ├── error.rs             # API 错误
    └── websocket.rs         # WebSocket 处理
```

### 4.2 关键 trait 和类型

| 类型/Trait | 文件 | 用途 |
|-----------|------|------|
`DisasterResponse` | `lib.rs:292` | 主协调器
`DetectionPipeline` | `detection/pipeline.rs:144` | 检测管道
`VitalSignsDetector` | `detection/pipeline.rs:83` | 检测器接口
`EnsembleClassifier` | `detection/ensemble.rs:69` | 集成分类
`SurvivorTracker` | `tracking/tracker.rs:141` | 目标追踪
`EventStore` | `domain/events.rs:483` | 事件存储接口
`AlertHandler` | `alerting/dispatcher.rs:222` | 告警处理器接口
`DebrisPenetrationModel` | `ml/mod.rs:81` | 废墟模型接口

### 4.3 测试覆盖

| 测试文件 | 内容 |
|---------|------|
| `tests/integration_adr001.rs` | ADR-001 集成测试 (201 行) |
| `benches/detection_bench.rs` | 性能基准测试 (906 行) |
| 各模块 `#[cfg(test)]` | 单元测试遍布各文件 |

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖

```toml
[dependencies]
# Workspace 依赖
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }

# 可选: ruvector 求解器
ruvector-solver = { workspace = true, optional = true }
ruvector-temporal-tensor = { workspace = true, optional = true }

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

# 数学和信号处理
num-complex = "0.4"
ndarray = "0.15"
rustfft = "6.1"

# 工具
uuid = { version = "1.6", features = ["v4", "serde"] }
tracing = "0.1"
parking_lot = "0.12"
geo = "0.27"
```

### 5.2 硬件支持 (通过 integration 模块)

| 硬件平台 | 接口类型 | 说明 |
|---------|---------|------|
| ESP32 | 串口 (UART) | ESP-CSI 固件 |
| Intel 5300 NIC | 网络接口 | Linux CSI Tool |
| Atheros NICs | 网络接口 | ath9k/ath10k/ath11k 补丁 |
| Nexmon | 网络接口 | Broadcom CSI 固件 |

### 5.3 上游 Crate 交互

```
wifi-densepose-mat
    │
    ├──► wifi-densepose-signal  (CSI 信号处理)
    │      └── 原始 CSI → 滤波/预处理
    │
    ├──► wifi-densepose-nn      (ONNX 推理)
    │      └── 特征提取 → 模型推理
    │
    ├──► wifi-densepose-core    (核心类型)
    │      └── 共享数据结构
    │
    └──► ruvector-solver (可选)  (TDoA 求解)
           └── NeumannSolver 线性求解
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 检测精度风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| 金属废墟信号屏蔽 | 深层检测失败 | 多传感器部署、低频段使用 |
| 多径干扰 | 位置估计偏差 | 多天线阵列、时间分集 |
| 低信噪比 | 误检/漏检 | ML 增强、长时间积分 |
| 多人重叠信号 | 无法区分个体 | 空间分离、独立成分分析 |

#### 6.1.2 系统风险

| 风险 | 位置 | 说明 |
|-----|------|------|
| 内存泄漏 | `CsiDataBuffer` | 30 秒滑动窗口可能累积大量数据 |
| 死锁 | `parking_lot::RwLock` | 多处使用读写锁，需注意锁顺序 |
| 事件存储无限增长 | `InMemoryEventStore` | 长期运行需持久化或清理 |
| 异步阻塞 | `scan_cycle` | 检测管道可能阻塞扫描循环 |

### 6.2 边界条件

#### 6.2.1 输入边界

```rust
// CSI 数据验证 (lib.rs:358-369)
pub fn push_csi_data(&self, amplitudes: &[f64], phases: &[f64]) -> Result<()> {
    if amplitudes.len() != phases.len() {
        return Err(MatError::Detection("长度不匹配".into()));
    }
    if amplitudes.is_empty() {
        return Err(MatError::Detection("空数据".into()));
    }
    // ...
}

// 灵敏度钳制 (lib.rs:256-258)
pub fn sensitivity(mut self, sensitivity: f64) -> Self {
    self.config.sensitivity = sensitivity.clamp(0.0, 1.0);
    self
}
```

#### 6.2.2 性能边界

| 指标 | 当前值 | 限制因素 |
|-----|-------|---------|
| 最小检测时间 | 5 秒 | 呼吸周期检测需要 |
| CSI 缓冲区 | 30 秒 | 内存限制 |
| 扫描间隔 | ≥100ms | 配置限制 |
| 最大深度 | 5 米 (默认) | 信号衰减 |
| 并发轨道 | 无硬性限制 | 匈牙利算法 O(n³) |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **持久化事件存储**
   ```rust
   // 当前: 仅内存存储
   // 建议: 添加 SQLite/PostgreSQL 实现
   pub struct SqliteEventStore { ... }
   impl EventStore for SqliteEventStore { ... }
   ```

2. **配置热更新**
   ```rust
   // 当前: 静态配置
   // 建议: 支持运行时配置更新
   pub async fn update_config(&mut self, config: DisasterConfig) { ... }
   ```

3. **批量 CSI 处理**
   ```rust
   // 当前: 单条推送
   // 建议: 支持批量数据摄取
   pub fn push_csi_batch(&self, batches: &[CsiBatch]) -> Result<()> { ... }
   ```

#### 6.3.2 中期改进

1. **分布式部署支持**
   - 多节点协调扫描
   - 分布式事件存储
   - 主备切换机制

2. **自适应检测参数**
   ```rust
   // 根据环境噪声自动调整阈值
   pub struct AdaptiveDetector { ... }
   ```

3. **可视化集成**
   - 3D 位置可视化
   - 热力图生成
   - 时间序列分析

#### 6.3.3 长期改进

1. **联邦学习集成**
   - 跨设备模型训练
   - 隐私保护推理

2. **多模态融合**
   - 结合热成像
   - 声波探测融合
   - 雷达数据融合

3. **预测性分析**
   - 生存时间预测
   - 结构稳定性评估
   - 最优救援路径

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|-----|------|------|
| 文档完整性 | ⭐⭐⭐⭐⭐ | 详尽的 rustdoc 注释 |
| 测试覆盖 | ⭐⭐⭐⭐ | 单元测试 + 集成测试 + 基准测试 |
| 错误处理 | ⭐⭐⭐⭐⭐ | 使用 thiserror 定义清晰错误类型 |
| 并发安全 | ⭐⭐⭐⭐ | parking_lot + Arc 模式 |
| 性能优化 | ⭐⭐⭐⭐ | 匈牙利算法阈值、滑动窗口 |
| 可扩展性 | ⭐⭐⭐⭐⭐ | trait-based 设计、模块化 |

---

## 7. 附录

### 7.1 关键常量

```rust
// 默认配置值
const DEFAULT_SENSITIVITY: f64 = 0.8;
const DEFAULT_CONFIDENCE_THRESHOLD: f64 = 0.5;
const DEFAULT_MAX_DEPTH: f64 = 5.0;
const DEFAULT_SCAN_INTERVAL_MS: u64 = 500;
const CSI_BUFFER_MAX_SECONDS: f64 = 30.0;
const MIN_DETECTION_DURATION: f64 = 5.0;

// 追踪参数
const DEFAULT_GATE_MAHALANOBIS_SQ: f64 = 9.0;
const DEFAULT_BIRTH_HITS_REQUIRED: u32 = 2;
const DEFAULT_MAX_ACTIVE_MISSES: u32 = 3;
const DEFAULT_MAX_LOST_AGE_SECS: f64 = 60.0;
const TERMINATED_TRACK_RETENTION_SECS: u64 = 60;

// 分诊阈值
const BREATHING_NORMAL_MIN: f32 = 12.0;
const BREATHING_NORMAL_MAX: f32 = 20.0;
const BREATHING_CRITICAL_MIN: f32 = 10.0;
const BREATHING_CRITICAL_MAX: f32 = 30.0;
```

### 7.2 Feature Flags

| Feature | 说明 | 依赖 |
|--------|------|------|
| `default` | 标准功能 | `std`, `api`, `ruvector` |
| `std` | 标准库支持 | - |
| `api` | REST API | `serde`, `chrono/serde` |
| `ruvector` | TDoA 求解器 | `ruvector-solver`, `ruvector-temporal-tensor` |
| `portable` | 便携模式 | `low-power` |
| `low-power` | 低功耗优化 | - |
| `distributed` | 分布式支持 | `tokio/sync` |
| `drone` | 无人机部署 | `distributed` |
| `serde` | 序列化支持 | `serde`, `chrono/serde` |

### 7.3 参考文献

- START Triage Protocol: https://www.cms.gov/
- WiFi CSI for Human Sensing: https://arxiv.org/
- Trilateration Algorithms: https://en.wikipedia.org/wiki/Trilateration
- Kalman Filtering: https://www.cs.unc.edu/~welch/kalman/

---

*文档结束*
