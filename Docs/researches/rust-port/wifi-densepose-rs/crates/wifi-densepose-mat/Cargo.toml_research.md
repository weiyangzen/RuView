# wifi-densepose-mat Crate 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/Cargo.toml`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位

`wifi-densepose-mat` 是 WiFi-DensePose 系统的 **Mass Casualty Assessment Tool (MAT)** 组件，专门用于灾难救援场景下的幸存者检测与定位。该 crate 属于 workspace 中的核心应用层 crate，版本号为 `0.3.0`。

### 1.2 核心职责

| 职责领域 | 描述 |
|---------|------|
| **生命体征检测** | 通过 WiFi CSI (Channel State Information) 数据分析呼吸模式、心跳特征和运动状态 |
| **幸存者定位** | 3D 位置估计，支持穿透瓦砾碎片的深度检测 |
| **分类与分级** | 自动 START 协议兼容的分诊 (Triage) 分类 |
| **实时警报** | 基于优先级的警报生成与分发 |
| **REST API** | 提供完整的 HTTP API 和 WebSocket 实时数据流 |

### 1.3 应用场景

- 地震搜救
- 建筑物倒塌响应
- 雪崩受害者定位
- 洪水救援行动
- 矿井坍塌检测

---

## 2. 功能点目的

### 2.1 Feature Flags 设计

```toml
[features]
default = ["std", "api", "ruvector"]
ruvector = ["dep:ruvector-solver", "dep:ruvector-temporal-tensor"]
std = []
api = ["dep:serde", "chrono/serde", "geo/use-serde"]
portable = ["low-power"]
low-power = []
distributed = ["tokio/sync"]
drone = ["distributed"]
serde = ["dep:serde", "chrono/serde", "geo/use-serde"]
```

| Feature | 目的 |
|---------|------|
| `ruvector` | 启用 ruvector 求解器和张量运算，用于高级定位算法 |
| `api` | 启用 REST API 序列化支持 |
| `portable` | 低功耗模式，适用于嵌入式设备 |
| `distributed` | 分布式扫描支持，多设备协调 |
| `drone` | 无人机挂载模式，依赖 distributed |
| `serde` | 数据序列化/反序列化支持 |

### 2.2 模块功能矩阵

| 模块 | 功能目的 | 关键能力 |
|------|---------|---------|
| `detection` | 生命体征检测 | 呼吸/心跳/运动检测管道 |
| `localization` | 3D定位 | 三角测量、深度估计、位置融合 |
| `tracking` | 幸存者跟踪 | Kalman滤波、CSI指纹、生命周期管理 |
| `alerting` | 警报系统 | 优先级计算、分发、升级 |
| `ml` | 机器学习增强 | 碎片穿透模型、生命体征分类器 |
| `api` | REST接口 | Axum Web服务、WebSocket流 |
| `integration` | 硬件适配 | CSI接收器、硬件抽象层 |
| `domain` | 领域模型 | DDD实体、值对象、领域事件 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 检测管道流程 (Detection Pipeline)

```
CSI Data Ingestion → Buffer (30s sliding window) → 
├─ BreathingDetector (FFT-based, 0.1-0.5 Hz)
├─ HeartbeatDetector (micro-Doppler, 1-3 Hz, optional)
├─ MovementClassifier (variance + periodicity)
└─ EnsembleClassifier (confidence fusion)
    ↓
VitalSignsReading → TriageCalculator → Survivor Entity
```

**关键代码路径**: `src/detection/pipeline.rs:195-224`

```rust
pub async fn process_zone(&self, zone: &ScanZone) -> Result<Option<VitalSignsReading>, MatError> {
    let buffer = self.data_buffer.read();
    if !buffer.has_sufficient_data(5.0) {  // 至少需要5秒数据
        return Ok(None);
    }
    let reading = self.detect_from_buffer(&buffer, zone)?;
    let enhanced_reading = if self.config.enable_ml && self.ml_ready() {
        self.enhance_with_ml(reading, &buffer).await?
    } else { reading };
    Ok(enhanced_reading)
}
```

#### 3.1.2 跟踪器更新流程 (SurvivorTracker)

**算法步骤** (`src/tracking/tracker.rs:171-449`):

1. **Kalman预测**: 对所有非终止状态轨迹进行状态预测
2. **代价矩阵构建**: Mahalanobis距离门控，构建[n_tracks × n_obs]代价矩阵
3. **数据关联**: 
   - ≤10个目标: 匈牙利算法 (O(n³))
   - >10个目标: 贪心最近邻
4. **重识别**: 未匹配观测 vs Lost轨迹通过CSI指纹匹配
5. **轨迹出生**: 仍未匹配的观测 → 新Tentative轨迹
6. **状态更新**: Kalman更新 + 生命体征更新
7. **生命周期转换**: hit/miss/expiry状态机
8. **清理**: 终止超过60秒的轨迹

#### 3.1.3 扫描周期流程 (DisasterResponse::scan_cycle)

**代码位置**: `src/lib.rs:451-536`

```rust
async fn scan_cycle(&mut self) -> Result<()> {
    // 1. 遍历所有活跃区域
    for zone in event.zones() {
        // 2. 处理缓冲区CSI数据
        let detection_result = self.detection_pipeline.process_zone(zone).await?;
        
        // 3. 集成分类器融合
        let ensemble_result = self.ensemble_classifier.classify(&vital_signs);
        
        // 4. 定位服务
        let location = self.localization_service.estimate_position(&vital_signs, zone);
        
        // 5. 记录检测到的事件
        let survivor = event.record_detection(zone_id, vital_signs, location)?;
        
        // 6. 生成并分发警报
        if survivor.should_alert() {
            let alert = self.alert_dispatcher.generate_alert(survivor)?;
            self.alert_dispatcher.dispatch(alert).await?;
        }
    }
}
```

### 3.2 关键数据结构

#### 3.2.1 CSI数据缓冲区

**文件**: `src/detection/pipeline.rs:88-141`

```rust
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,    // 幅度样本
    pub phases: Vec<f64>,        // 相位样本（已解卷）
    pub timestamps: Vec<f64>,    // 时间戳
    pub sample_rate: f64,        // 采样率 (Hz)
}
```

- 滑动窗口保留最近30秒数据
- 最小分析窗口：5秒

#### 3.2.2 幸存者实体

**文件**: `src/domain/survivor.rs:172-187`

```rust
pub struct Survivor {
    id: SurvivorId,                    // UUID v4
    zone_id: ScanZoneId,
    first_detected: DateTime<Utc>,
    last_updated: DateTime<Utc>,
    location: Option<Coordinates3D>,
    vital_signs: VitalSignsHistory,    // 最多100条历史记录
    triage_status: TriageStatus,       // Immediate/Delayed/Minor/Deceased
    status: SurvivorStatus,            // Active/Rescued/Lost/Deceased
    confidence: f64,
    metadata: SurvivorMetadata,
    alert_sent: bool,
}
```

#### 3.2.3 轨迹生命周期状态机

**文件**: `src/tracking/lifecycle.rs` (通过mod.rs引用)

```
Tentative ──(连续hits)──→ Active ──(misses超过阈值)──→ Lost
    │                        │                           │
    │                        │←────(指纹重识别)──────────┘
    │                        ↓
    └──(连续misses)──→ Terminated ←──(人工标记)── Rescued
```

### 3.3 协议与接口

#### 3.3.1 REST API 端点

**文件**: `src/api/mod.rs:64-85`

| 方法 | 路径 | 功能 |
|------|------|------|
| GET/POST | `/api/v1/mat/events` | 事件列表/创建 |
| GET | `/api/v1/mat/events/{id}` | 事件详情 |
| GET/POST | `/api/v1/mat/events/{id}/zones` | 区域列表/添加 |
| GET | `/api/v1/mat/events/{id}/survivors` | 幸存者列表 |
| GET | `/api/v1/mat/events/{id}/alerts` | 警报列表 |
| POST | `/api/v1/mat/alerts/{id}/acknowledge` | 确认警报 |
| POST | `/api/v1/mat/scan/csi` | 推送CSI数据 |
| POST | `/api/v1/mat/scan/control` | 扫描控制 |
| GET | `/api/v1/mat/scan/status` | 管道状态 |
| WS | `/ws/mat/stream` | 实时数据流 |

#### 3.3.2 CSI数据推送格式

**文件**: `src/api/handlers.rs:915-945`

```rust
pub struct PushCsiDataRequest {
    pub amplitudes: Vec<f64>,  // 幅度数组
    pub phases: Vec<f64>,      // 相位数组（必须等长）
}

pub struct PushCsiDataResponse {
    pub accepted: bool,
    pub samples_ingested: usize,
    pub buffer_duration_secs: f64,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心模块文件树

```
src/
├── lib.rs                    #  crate根，DisasterResponse协调器
├── domain/                   #  DDD领域层
│   ├── mod.rs
│   ├── survivor.rs           #  Survivor实体，VitalSignsHistory
│   ├── disaster_event.rs     #  DisasterEvent聚合根
│   ├── scan_zone.rs          #  ScanZone，ZoneBounds
│   ├── vital_signs.rs        #  生命体征值对象
│   ├── triage.rs             #  TriageCalculator
│   ├── coordinates.rs        #  Coordinates3D
│   ├── alert.rs              #  Alert实体
│   └── events.rs             #  领域事件，EventStore
├── detection/                #  检测管道
│   ├── mod.rs
│   ├── pipeline.rs           #  DetectionPipeline，CsiDataBuffer
│   ├── breathing.rs          #  BreathingDetector (FFT)
│   ├── heartbeat.rs          #  HeartbeatDetector
│   ├── movement.rs           #  MovementClassifier
│   └── ensemble.rs           #  EnsembleClassifier
├── tracking/                 #  跟踪系统
│   ├── mod.rs
│   ├── tracker.rs            #  SurvivorTracker，数据关联
│   ├── kalman.rs             #  KalmanState (3D CV模型)
│   ├── fingerprint.rs        #  CsiFingerprint (重识别)
│   └── lifecycle.rs          #  TrackLifecycle状态机
├── localization/             #  定位服务
│   ├── mod.rs
│   ├── triangulation.rs      #  Triangulator (RSS/ToA)
│   ├── depth.rs              #  DepthEstimator
│   └── fusion.rs             #  PositionFuser
├── alerting/                 #  警报系统
│   ├── mod.rs
│   ├── dispatcher.rs         #  AlertDispatcher
│   ├── generator.rs          #  AlertGenerator
│   └── triage_service.rs     #  TriageService
├── ml/                       #  机器学习
│   ├── mod.rs
│   ├── debris_model.rs       #  DebrisPenetrationModel
│   └── vital_signs_classifier.rs
├── api/                      #  REST API
│   ├── mod.rs                #  路由定义
│   ├── handlers.rs           #  HTTP处理器
│   ├── state.rs              #  AppState (共享状态)
│   ├── dto.rs                #  数据传输对象
│   ├── websocket.rs          #  WebSocket处理器
│   └── error.rs              #  API错误类型
└── integration/              #  硬件集成层
    ├── mod.rs
    ├── signal_adapter.rs     #  SignalAdapter
    ├── neural_adapter.rs     #  NeuralAdapter
    ├── hardware_adapter.rs   #  HardwareAdapter
    └── csi_receiver.rs       #  CSI接收器实现
```

### 4.2 测试与基准测试

| 文件 | 类型 | 覆盖内容 |
|------|------|---------|
| `tests/integration_adr001.rs` | 集成测试 | ADR-001完整管道验证 |
| `benches/detection_bench.rs` | 基准测试 | 呼吸/心跳/运动检测性能 |

---

## 5. 依赖与外部交互

### 5.1 Workspace 内部依赖

```toml
[dependencies]
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }
```

| 依赖 Crate | 用途 |
|------------|------|
| `wifi-densepose-core` | 核心类型 (CsiFrame, PoseEstimate, Confidence) |
| `wifi-densepose-signal` | 信号处理 (CsiProcessor, PhaseSanitizer, FeatureExtractor) |
| `wifi-densepose-nn` | 神经网络推理 (ONNX模型加载) |

### 5.2 外部依赖分析

#### 5.2.1 异步运行时与Web框架

```toml
tokio = { version = "1.35", features = ["rt", "sync", "time"] }
async-trait = "0.1"
axum = { version = "0.7", features = ["ws"] }
futures-util = "0.3"
```

- **Tokio**: 异步运行时，使用 `rt` + `sync` + `time` features
- **Axum**: REST API框架，启用WebSocket支持

#### 5.2.2 信号处理与数学

```toml
num-complex = "0.4"
ndarray = "0.15"
rustfft = "6.1"
```

- **rustfft**: FFT实现，用于呼吸/心跳频率分析
- **ndarray**: N维数组，信号数据存储

#### 5.2.3 序列化与时间

```toml
serde = { version = "1.0", features = ["derive"], optional = true }
serde_json = "1.0"
chrono = { version = "0.4", features = ["serde"] }
```

- **chrono**: UTC时间戳，serde集成用于API序列化

#### 5.2.4 地理计算

```toml
geo = "0.27"
```

- 用于灾难事件地理位置 (Point) 计算

#### 5.2.5 并发与同步

```toml
parking_lot = "0.12"
```

- 高性能读写锁，用于 `CsiDataBuffer` 和 `AppState`

### 5.3 可选依赖 (Workspace)

```toml
ruvector-solver = { workspace = true, optional = true }
ruvector-temporal-tensor = { workspace = true, optional = true }
```

- **ruvector-solver**: TDOA三角测量求解器
- **ruvector-temporal-tensor**: 时序张量运算

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 描述 | 影响 |
|---------|------|------|
| **内存增长** | CSI缓冲区保留30秒数据，高频采样时内存占用大 | 嵌入式设备可能OOM |
| **实时性** | `scan_cycle` 是同步顺序处理，区域多时延迟累积 | 高负载下响应延迟 |
| **指纹冲突** | CSI指纹重识别阈值固定，复杂场景可能误匹配 | 幸存者身份混淆 |
| **ML依赖** | ONNX模型加载失败时ML增强功能完全失效 | 降级 gracefully 但精度下降 |

### 6.2 边界条件

1. **数据长度验证**: `push_csi_data` 强制要求幅度/相位等长且非空
   - 代码: `src/lib.rs:358-366`
   
2. **缓冲区滑动窗口**: 超过30秒数据自动丢弃
   - 代码: `src/detection/pipeline.rs:269-280`

3. **轨迹终止清理**: 终止状态轨迹保留60秒后删除
   - 代码: `src/tracking/tracker.rs:438-446`

4. **API容量限制**: 默认最多1000个事件，10000幸存者/事件
   - 代码: `src/api/state.rs:66-72`

### 6.3 改进建议

#### 6.3.1 性能优化

```rust
// 当前: 顺序处理所有区域
for zone in event.zones() {
    let result = self.detection_pipeline.process_zone(zone).await?;
}

// 建议: 并行处理独立区域 (使用 tokio::spawn)
let futures: Vec<_> = event.zones()
    .map(|zone| tokio::spawn(process_zone(zone)))
    .collect();
let results = futures::future::join_all(futures).await;
```

#### 6.3.2 内存优化

- 实现环形缓冲区替代 `Vec` 的 `drain` 操作
- 考虑使用 `ruvector-temporal-tensor` 的压缩存储

#### 6.3.3 可观测性增强

当前仅使用 `tracing` 进行日志记录，建议：

- 添加 Prometheus metrics 端点
- 关键路径延迟直方图 (scan_cycle 耗时)
- 检测成功率/误报率统计

#### 6.3.4 配置热更新

当前 `DisasterConfig` 在创建后不可变，建议：

```rust
// 使用 Arc<RwLock<DisasterConfig>> 支持运行时重载
pub struct DisasterResponse {
    config: Arc<RwLock<DisasterConfig>>,  // 替代原生的 config: DisasterConfig
    // ...
}
```

#### 6.3.5 持久化事件存储

当前仅提供 `InMemoryEventStore`，建议：

- 实现 `SqliteEventStore` 或 `PostgresEventStore`
- 支持事件回放和审计日志

### 6.4 安全考虑

1. **输入验证**: CSI数据数组长度检查已存在，但需防范极端大数组导致OOM
2. **API限流**: 当前无速率限制，建议添加 `tower::limit::RateLimitLayer`
3. **WebSocket认证**: `/ws/mat/stream` 端点当前无认证

---

## 7. 总结

`wifi-densepose-mat` 是一个功能完整的灾难救援幸存者检测系统，采用 Rust 实现，具备：

- **DDD架构**: 清晰的领域边界和聚合根设计
- **模块化检测**: 呼吸/心跳/运动多信号融合
- **智能跟踪**: Kalman滤波 + CSI指纹重识别
- **实时API**: Axum + WebSocket 提供完整接口
- **ML增强**: 可选的ONNX模型推理支持

该 crate 是 workspace 中面向应用的核心组件，依赖上游 `signal` 和 `nn` crates 提供底层能力，同时通过 `api` 模块向外部系统暴露服务能力。
