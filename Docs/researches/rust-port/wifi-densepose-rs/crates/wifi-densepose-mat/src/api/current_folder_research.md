# WiFi-DensePose MAT API 模块深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`api` 模块是 **WiFi-DensePose MAT (Mass Casualty Assessment Tool)** 的 REST API 与 WebSocket 实时通信层，基于 Axum Web 框架构建。该模块为灾难救援场景提供外部 HTTP/WebSocket 接口，支持以下核心场景：

| 场景 | 描述 |
|------|------|
| **灾难事件管理** | 创建、查询、管理地震/建筑倒塌等灾难事件 |
| **扫描区域控制** | 定义矩形/圆形/多边形扫描区域，配置检测参数 |
| **幸存者监测** | 实时获取检测到的幸存者位置、生命体征、分诊状态 |
| **警报管理** | 接收、确认、跟踪高优先级救援警报 |
| **CSI 数据注入** | 通过 API 推送原始 CSI (Channel State Information) 数据到检测管道 |
| **实时数据流** | WebSocket 推送幸存者检测、状态更新、警报生成等事件 |

### 1.2 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                        API Layer (api/)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   handlers  │  │    dto      │  │     websocket       │  │
│  │  (REST API) │  │ (Data Transfer)│  │  (Real-time Stream) │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
│         └─────────────────┼────────────────────┘             │
│                           ▼                                  │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    state (AppState)                     │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │ │
│  │  │   events    │  │   alerts    │  │ detection_pipeline│ │ │
│  │  │  (RwLock)   │  │  (RwLock)   │  │    (Arc)        │ │ │
│  │  └─────────────┘  └─────────────┘  └─────────────────┘ │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Domain Layer (domain/)                   │
│         DisasterEvent, Survivor, Alert, ScanZone            │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

1. **HTTP 端点暴露**: 提供 RESTful API 供前端/外部系统调用
2. **数据序列化**: DTO (Data Transfer Object) 负责领域模型与 API 契约的转换
3. **状态管理**: 共享的 `AppState` 提供线程安全的数据访问
4. **实时通信**: WebSocket 实现双向实时数据流
5. **错误处理**: 统一的 API 错误类型与 HTTP 状态码映射
6. **CSI 数据接入**: 外部 CSI 数据推送入口 (ADR-001)

---

## 2. 功能点目的

### 2.1 REST API 端点清单

| 端点 | 方法 | 功能 | 对应 Handler |
|------|------|------|--------------|
| `/api/v1/mat/events` | GET | 分页列出灾难事件 | `list_events` |
| `/api/v1/mat/events` | POST | 创建新灾难事件 | `create_event` |
| `/api/v1/mat/events/:id` | GET | 获取事件详情 | `get_event` |
| `/api/v1/mat/events/:id/zones` | GET | 列出事件的所有扫描区域 | `list_zones` |
| `/api/v1/mat/events/:id/zones` | POST | 向事件添加扫描区域 | `add_zone` |
| `/api/v1/mat/events/:id/survivors` | GET | 列出事件检测到的幸存者 | `list_survivors` |
| `/api/v1/mat/events/:id/alerts` | GET | 列出事件的警报 | `list_alerts` |
| `/api/v1/mat/alerts/:id/acknowledge` | POST | 确认警报 | `acknowledge_alert` |
| `/api/v1/mat/scan/csi` | POST | 推送 CSI 数据到检测管道 | `push_csi_data` |
| `/api/v1/mat/scan/control` | POST | 控制扫描 (开始/停止/暂停/恢复) | `scan_control` |
| `/api/v1/mat/scan/status` | GET | 获取检测管道状态 | `pipeline_status` |
| `/api/v1/mat/events/domain` | GET | 获取领域事件存储 | `list_domain_events` |
| `/ws/mat/stream` | WS | WebSocket 实时数据流 | `ws_handler` |

### 2.2 功能模块目的详解

#### 2.2.1 DTO 模块 (`dto.rs`)

**目的**: 实现领域模型与 API 契约的解耦，提供序列化/反序列化支持。

**核心 DTO 类型**:
- **Event DTOs**: `CreateEventRequest`, `EventResponse`, `EventListResponse`
- **Zone DTOs**: `CreateZoneRequest`, `ZoneBoundsDto`, `ScanParametersDto`, `ZoneResponse`
- **Survivor DTOs**: `SurvivorResponse`, `LocationDto`, `VitalSignsSummaryDto`
- **Alert DTOs**: `AlertResponse`, `AcknowledgeAlertRequest`, `AlertListResponse`
- **Scan Control DTOs**: `PushCsiDataRequest`, `ScanControlRequest`, `PipelineStatusResponse`
- **WebSocket DTOs**: `WebSocketMessage`, `WebSocketRequest`
- **Enum DTOs**: 领域枚举的 API 版本 (`DisasterTypeDto`, `EventStatusDto` 等)

#### 2.2.2 Handlers 模块 (`handlers.rs`)

**目的**: 实现所有 HTTP 端点的业务逻辑处理。

**关键功能**:
- 请求参数验证 (坐标范围、区域边界有效性等)
- 领域模型转换 (DTO ↔ Domain)
- 分页与过滤实现
- WebSocket 广播触发
- OpenAPI 风格文档注释

#### 2.2.3 State 模块 (`state.rs`)

**目的**: 提供线程安全的共享状态管理。

**核心组件**:
```rust
pub struct AppStateInner {
    events: RwLock<HashMap<Uuid, DisasterEvent>>,     // 事件存储
    alerts: RwLock<HashMap<Uuid, AlertWithEventId>>,  // 警报存储
    broadcast_tx: broadcast::Sender<WebSocketMessage>, // WebSocket 广播
    config: ApiConfig,                                // API 配置
    detection_pipeline: Arc<DetectionPipeline>,       // 检测管道
    event_store: Arc<dyn EventStore>,                 // 领域事件存储
    scanning: AtomicBool,                             // 扫描状态标志
}
```

#### 2.2.4 WebSocket 模块 (`websocket.rs`)

**目的**: 实现实时双向通信，推送幸存者检测、警报等事件。

**消息类型**:
- `SurvivorDetected` / `SurvivorUpdated` / `SurvivorLost`
- `AlertCreated` / `AlertUpdated`
- `ZoneScanComplete` / `EventStatusChanged`
- `Heartbeat` (保活) / `Error`

**订阅机制**: 支持按事件 ID 订阅或订阅全部事件

#### 2.2.5 Error 模块 (`error.rs`)

**目的**: 统一的 API 错误处理与 HTTP 响应映射。

**错误类型**:
- `NotFound` → 404
- `BadRequest` → 400
- `ValidationError` → 422
- `Conflict` / `InvalidState` → 409
- `Internal` → 500
- `ServiceUnavailable` → 503
- `Domain` (MatError) → 400

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据推送与处理流程

```rust
// 1. 客户端推送 CSI 数据
POST /api/v1/mat/scan/csi
{
    "amplitudes": [0.5, 0.6, 0.4, ...],
    "phases": [0.1, -0.2, 0.15, ...],
    "sample_rate": 1000.0
}

// 2. Handler 验证数据
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 验证: amplitudes.len() == phases.len()
    // 验证: 非空数据
}

// 3. 数据进入检测管道
pipeline.add_data(&request.amplitudes, &request.phases);

// 4. 缓冲区管理 (30秒滑动窗口)
let max_samples = (30.0 * self.config.sample_rate) as usize;
if buffer.amplitudes.len() > max_samples {
    // 丢弃旧数据
}
```

#### 3.1.2 检测管道处理流程

```rust
pub async fn process_zone(&self, zone: &ScanZone) -> Result<Option<VitalSignsReading>, MatError> {
    // 1. 检查数据充足性 (至少5秒)
    if !buffer.has_sufficient_data(5.0) {
        return Ok(None);
    }
    
    // 2. 传统信号处理检测
    let reading = self.detect_from_buffer(&buffer, zone)?;
    
    // 3. ML 增强 (如启用)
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

#### 3.1.3 幸存者检测与警报生成流程

```rust
// 1. 扫描周期执行
async fn scan_cycle(&mut self) -> Result<()> {
    for zone in event.zones() {
        // 处理 CSI 数据
        let detection_result = self.detection_pipeline.process_zone(zone).await?;
        
        if let Some(vital_signs) = detection_result {
            // 集成分类器评估
            let ensemble_result = self.ensemble_classifier.classify(&vital_signs);
            
            if ensemble_result.confidence >= self.config.confidence_threshold {
                // 定位估算
                let location = self.localization_service.estimate_position(&vital_signs, zone);
                
                // 记录检测
                let survivor = event.record_detection(zone_id, vital_signs, location)?;
                
                // 生成领域事件
                self.event_store.append(DomainEvent::Detection(...));
                
                // 生成并分发警报
                if survivor.should_alert() {
                    let alert = self.alert_dispatcher.generate_alert(survivor)?;
                    self.alert_dispatcher.dispatch(alert).await?;
                }
            }
        }
    }
}
```

#### 3.1.4 WebSocket 实时通信流程

```rust
// 1. 客户端连接
ws.on_upgrade(move |socket| handle_socket(socket, state))

// 2. 双工通信建立
let (mut sender, mut receiver) = socket.split();

// 3. 广播消息转发任务
tokio::spawn(async move {
    loop {
        tokio::select! {
            // 接收广播消息
            result = broadcast_rx.recv() => {
                if subs_clone.lock().should_receive(&msg) {
                    sender.send(Message::Text(json)).await?;
                }
            }
            // 30秒心跳
            _ = tokio::time::sleep(Duration::from_secs(30)) => {
                sender.send(Message::Ping(...)).await?;
            }
        }
    }
});

// 4. 客户端命令处理
while let Some(Ok(msg)) = receiver.next().await {
    match msg {
        Message::Text(text) => {
            let request: WebSocketRequest = serde_json::from_str(&text)?;
            match request {
                Subscribe { event_id } => subscriptions.lock().subscribe(event_id),
                Unsubscribe { event_id } => subscriptions.lock().unsubscribe(&event_id),
                SubscribeAll => subscriptions.lock().subscribe_all(),
                ...
            }
        }
    }
}
```

### 3.2 关键数据结构

#### 3.2.1 区域边界 (`ZoneBounds`)

```rust
pub enum ZoneBounds {
    Rectangle { min_x: f64, min_y: f64, max_x: f64, max_y: f64 },
    Circle { center_x: f64, center_y: f64, radius: f64 },
    Polygon { vertices: Vec<(f64, f64)> },
}
```

**算法实现**:
- 矩形/圆形: 基础几何计算
- 多边形面积: **Shoelace 公式** (鞋带公式)
- 多边形包含检测: **Ray Casting 算法** (射线投射)

#### 3.2.2 CSI 数据缓冲区 (`CsiDataBuffer`)

```rust
pub struct CsiDataBuffer {
    pub amplitudes: Vec<f64>,  // 幅度样本
    pub phases: Vec<f64>,      // 相位样本 (解卷绕)
    pub timestamps: Vec<f64>,  // 时间戳
    pub sample_rate: f64,      // 采样率 (Hz)
}
```

**特性**:
- 滑动窗口: 保留最近 30 秒数据
- 数据充足性检查: 最少 5 秒数据才进行处理
- 自动时间戳生成

#### 3.2.3 扫描参数 (`ScanParameters`)

```rust
pub struct ScanParameters {
    pub sensitivity: f64,           // 检测灵敏度 (0.0-1.0)
    pub max_depth: f64,             // 最大扫描深度 (米)
    pub resolution: ScanResolution, // 扫描分辨率
    pub enhanced_breathing: bool,   // 增强呼吸检测
    pub heartbeat_detection: bool,  // 心跳检测 (更慢但更精确)
}
```

#### 3.2.4 WebSocket 消息 (`WebSocketMessage`)

```rust
#[serde(tag = "type", rename_all = "snake_case")]
pub enum WebSocketMessage {
    SurvivorDetected { event_id: Uuid, survivor: SurvivorResponse },
    SurvivorUpdated { event_id: Uuid, survivor: SurvivorResponse },
    SurvivorLost { event_id: Uuid, survivor_id: Uuid },
    AlertCreated { event_id: Uuid, alert: AlertResponse },
    AlertUpdated { event_id: Uuid, alert: AlertResponse },
    ZoneScanComplete { event_id: Uuid, zone_id: Uuid, detections: u32 },
    EventStatusChanged { event_id: Uuid, old_status: EventStatusDto, new_status: EventStatusDto },
    Heartbeat { timestamp: DateTime<Utc> },
    Error { code: String, message: String },
}
```

### 3.3 协议与接口

#### 3.3.1 REST API 协议

- **框架**: Axum 0.7
- **序列化**: JSON (serde)
- **内容类型**: `application/json`
- **分页**: 基于页码 (0-indexed), 默认 20 条/页, 最大 100 条
- **过滤**: 查询参数 (Query Parameters)

#### 3.3.2 WebSocket 协议

- **路径**: `/ws/mat/stream`
- **消息格式**: JSON
- **心跳**: 30 秒 Ping/Pong
- **订阅模式**: 
  - 默认订阅所有事件
  - 支持按 `event_id` 精确订阅
  - 支持取消订阅

#### 3.3.3 CSI 数据格式

```json
{
    "amplitudes": [0.5, 0.6, 0.4, 0.7, 0.3, ...],
    "phases": [0.1, -0.2, 0.15, -0.1, 0.05, ...],
    "sample_rate": 1000.0
}
```

**约束**:
- `amplitudes` 和 `phases` 长度必须相等
- 数组不能为空
- `sample_rate` 可选，默认使用管道配置

### 3.4 命令与控制

#### 3.4.1 扫描控制命令

```rust
pub enum ScanAction {
    Start,        // 开始扫描
    Stop,         // 停止扫描并清空缓冲区
    Pause,        // 暂停扫描 (保留缓冲区)
    Resume,       // 恢复扫描
    ClearBuffer,  // 清空 CSI 数据缓冲区
}
```

#### 3.4.2 分诊状态 (TriageStatus)

| 状态 | 颜色 | 优先级 | 描述 |
|------|------|--------|------|
| Immediate | 红 | Critical | 生命威胁，需立即处理 |
| Delayed | 黄 | High | 严重但稳定 |
| Minor | 绿 | Medium | 可行走伤员 |
| Deceased | 黑 | Low | 已确认死亡 |
| Unknown | - | - | 状态未知 |

---

## 4. 关键代码路径与文件引用

### 4.1 API 模块文件结构

```
api/
├── mod.rs           # 模块入口，路由定义 (85 lines)
├── dto.rs           # 数据传输对象 (1015 lines)
├── handlers.rs      # HTTP 处理函数 (1077 lines)
├── state.rs         # 应用状态管理 (291 lines)
├── websocket.rs     # WebSocket 处理 (330 lines)
└── error.rs         # 错误类型定义 (276 lines)
```

### 4.2 关键代码路径

#### 4.2.1 路由注册路径

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/mod.rs`

```rust
pub fn create_router(state: AppState) -> Router {
    Router::new()
        .route("/api/v1/mat/events", get(handlers::list_events).post(handlers::create_event))
        .route("/api/v1/mat/events/:event_id", get(handlers::get_event))
        .route("/api/v1/mat/events/:event_id/zones", get(handlers::list_zones).post(handlers::add_zone))
        .route("/api/v1/mat/events/:event_id/survivors", get(handlers::list_survivors))
        .route("/api/v1/mat/events/:event_id/alerts", get(handlers::list_alerts))
        .route("/api/v1/mat/alerts/:alert_id/acknowledge", post(handlers::acknowledge_alert))
        .route("/api/v1/mat/scan/csi", post(handlers::push_csi_data))
        .route("/api/v1/mat/scan/control", post(handlers::scan_control))
        .route("/api/v1/mat/scan/status", get(handlers::pipeline_status))
        .route("/api/v1/mat/events/domain", get(handlers::list_domain_events))
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

#### 4.2.2 状态管理关键路径

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/state.rs`

```rust
// 事件存储与检索
pub fn store_event(&self, event: DisasterEvent) -> Uuid
pub fn get_event(&self, id: Uuid) -> Option<DisasterEvent>
pub fn update_event<F, R>(&self, id: Uuid, f: F) -> Option<R>

// 警报管理
pub fn store_alert(&self, alert: Alert, event_id: Uuid) -> Uuid
pub fn get_alert(&self, id: Uuid) -> Option<AlertWithEventId>
pub fn update_alert<F, R>(&self, id: Uuid, f: F) -> Option<R>

// WebSocket 广播
pub fn subscribe(&self) -> broadcast::Receiver<WebSocketMessage>
pub fn broadcast(&self, message: WebSocketMessage)
```

#### 4.2.3 WebSocket 处理关键路径

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/websocket.rs`

```rust
// 连接处理
pub async fn ws_handler(State(state): State<AppState>, ws: WebSocketUpgrade) -> Response

// 消息转发 (广播 → 客户端)
async fn handle_socket(socket: WebSocket, state: AppState)

// 订阅状态管理
struct SubscriptionState {
    event_ids: HashSet<Uuid>,  // 订阅的特定事件
    all_events: bool,          // 是否订阅全部
}
```

#### 4.2.4 CSI 数据处理路径

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/handlers.rs` (lines 914-945)

```rust
#[tracing::instrument(skip(state, request))]
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 验证数据长度匹配
    if request.amplitudes.len() != request.phases.len() { ... }
    if request.amplitudes.is_empty() { ... }
    
    // 推送到检测管道
    let pipeline = state.detection_pipeline();
    pipeline.add_data(&request.amplitudes, &request.phases);
    
    // 返回响应
    Ok(Json(PushCsiDataResponse { ... }))
}
```

#### 4.2.5 检测管道实现路径

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/detection/pipeline.rs`

```rust
pub struct DetectionPipeline {
    config: DetectionConfig,
    breathing_detector: BreathingDetector,
    heartbeat_detector: HeartbeatDetector,
    movement_classifier: MovementClassifier,
    data_buffer: parking_lot::RwLock<CsiDataBuffer>,
    ml_pipeline: Option<MlDetectionPipeline>,
}

impl DetectionPipeline {
    pub fn add_data(&self, amplitudes: &[f64], phases: &[f64])
    pub async fn process_zone(&self, zone: &ScanZone) -> Result<Option<VitalSignsReading>, MatError>
    pub fn clear_buffer(&self)
}
```

### 4.3 领域模型依赖路径

| 领域类型 | 定义文件 | API 使用位置 |
|----------|----------|--------------|
| `DisasterEvent` | `domain/disaster_event.rs` | `handlers.rs`, `state.rs` |
| `Survivor` | `domain/survivor.rs` | `handlers.rs` (转换) |
| `Alert` | `domain/alert.rs` | `handlers.rs`, `state.rs` |
| `ScanZone` | `domain/scan_zone.rs` | `handlers.rs` |
| `VitalSignsReading` | `domain/vital_signs.rs` | `detection/` |
| `DomainEvent` | `domain/events.rs` | `handlers.rs` |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `axum` | Web 框架 (REST + WebSocket) | 0.7 |
| `tokio` | 异步运行时 | 1.35 |
| `serde` / `serde_json` | JSON 序列化 | 1.0 |
| `chrono` | 日期时间处理 | 0.4 |
| `uuid` | 唯一标识符 | 1.6 |
| `parking_lot` | 高性能同步原语 | 0.12 |
| `futures-util` | 异步工具 | 0.3 |
| `geo` | 地理计算 | 0.27 |
| `tracing` | 结构化日志 | 0.1 |
| `thiserror` / `anyhow` | 错误处理 | 1.0 |

### 5.2 Workspace 依赖

| Crate | 用途 |
|-------|------|
| `wifi-densepose-core` | 核心类型与工具 |
| `wifi-densepose-signal` | 信号处理 |
| `wifi-densepose-nn` | 神经网络/ML |

### 5.3 内部模块依赖

```
api/
├── mod.rs
│   ├── domain/          # 领域模型 (DisasterEvent, Survivor, Alert, etc.)
│   ├── detection/       # 检测管道 (DetectionPipeline)
│   └── alerting/        # 警报生成与分发
├── state.rs
│   ├── domain/events.rs # EventStore trait
│   └── detection/       # DetectionPipeline
├── websocket.rs
│   └── dto.rs           # WebSocketMessage
└── handlers.rs
    ├── dto.rs           # 所有 DTO 类型
    └── domain/          # 领域类型转换
```

### 5.4 配置与特性

**Cargo.toml 特性**:
```toml
[features]
default = ["std", "api", "ruvector"]
api = ["dep:serde", "chrono/serde", "geo/use-serde"]
serde = ["dep:serde", "chrono/serde", "geo/use-serde"]
```

**API 配置结构**:
```rust
pub struct ApiConfig {
    pub max_events: usize,              // 最大事件数 (默认 1000)
    pub max_survivors_per_event: usize, // 每事件最大幸存者 (默认 10000)
    pub broadcast_capacity: usize,      // 广播通道容量 (默认 1024)
}
```

### 5.5 测试依赖

| 文件 | 测试类型 | 依赖 |
|------|----------|------|
| `tests/integration_adr001.rs` | 集成测试 | 确定性 CSI 信号生成 |
| `benches/detection_bench.rs` | 性能基准 | Criterion |
| 各模块 `#[cfg(test)]` | 单元测试 | tokio-test, proptest, approx |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存管理风险

| 风险 | 描述 | 位置 |
|------|------|------|
| **无界缓冲区增长** | CSI 数据缓冲区理论上可能无限增长 | `pipeline.rs:274-280` |
| **事件存储膨胀** | InMemoryEventStore 无持久化，内存持续增长 | `state.rs:42` |
| **WebSocket 消息积压** | 慢客户端可能导致广播通道积压 | `websocket.rs:114-126` |

**缓解措施**:
- CSI 缓冲区已实现 30 秒滑动窗口 (`max_samples = 30s * sample_rate`)
- 事件存储容量限制与 LRU 淘汰策略 (`max_events = 1000`)
- 广播通道容量限制 (`broadcast_capacity = 1024`)，慢客户端会收到 `MESSAGES_DROPPED` 错误

#### 6.1.2 并发安全风险

| 风险 | 描述 | 缓解 |
|------|------|------|
| RwLock 死锁 | 多个写操作可能死锁 | 使用 `parking_lot::RwLock` (无中毒) |
| 原子操作顺序 | `scanning` 标志使用 `SeqCst` | 确保全局顺序一致性 |

#### 6.1.3 数据验证风险

| 风险 | 描述 | 位置 |
|------|------|------|
| 坐标范围验证 | 纬度/经度范围检查 | `handlers.rs:151-162` |
| 区域边界验证 | 矩形/圆形/多边形有效性 | `handlers.rs:320-348` |
| CSI 数据验证 | 长度匹配、非空检查 | `handlers.rs:919-930` |

### 6.2 边界条件

#### 6.2.1 性能边界

| 指标 | 当前值 | 限制因素 |
|------|--------|----------|
| 最大事件数 | 1000 | `ApiConfig::max_events` |
| 每事件最大幸存者 | 10000 | `ApiConfig::max_survivors_per_event` |
| CSI 缓冲区时长 | 30 秒 | 硬编码滑动窗口 |
| 最小处理数据 | 5 秒 | `process_zone()` 检查 |
| WebSocket 广播容量 | 1024 | `broadcast::channel()` |
| 心跳间隔 | 30 秒 | `websocket.rs:133` |

#### 6.2.2 功能边界

- **无持久化**: 所有数据存储在内存，重启丢失
- **单节点**: 无分布式支持 (尽管有 `distributed` 特性标记)
- **无认证**: API 端点无身份验证/授权机制
- **无速率限制**: CSI 数据推送无速率限制

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **持久化存储**
   ```rust
   // 建议: 添加持久化 EventStore 实现
   pub struct PersistentEventStore {
       db: Arc<dyn Database>,
       cache: RwLock<Vec<DomainEvent>>,
   }
   ```

2. **API 认证与授权**
   - 添加 JWT/OAuth2 认证中间件
   - 基于角色的访问控制 (RBAC)

3. **速率限制**
   ```rust
   // 建议: CSI 数据推送速率限制
   .route("/api/v1/mat/scan/csi", post(handlers::push_csi_data))
       .layer(RateLimitLayer::new(100, Duration::from_secs(1)))
   ```

4. **输入数据验证增强**
   - CSI 数据范围检查 (幅度/相位合理范围)
   - 采样率有效性验证
   - 批量数据大小限制

#### 6.3.2 中优先级改进

5. **分页游标支持**
   - 当前基于页码的分页在数据变化时可能跳过/重复
   - 建议实现基于游标 (cursor) 的分页

6. **WebSocket 增强**
   - 消息确认机制 (ACK)
   - 断线重连支持 (resume token)
   - 二进制消息支持 (减少 JSON 开销)

7. **监控与可观测性**
   - Prometheus 指标导出
   - 分布式追踪 (OpenTelemetry)
   - 健康检查端点 (`/health`, `/ready`)

#### 6.3.3 低优先级改进

8. **API 版本管理**
   - 当前 `/api/v1/` 硬编码
   - 建议支持多版本并存

9. **GraphQL 支持**
   - 复杂查询场景下 REST 可能效率低下
   - 考虑添加 GraphQL 层

10. **OpenAPI 规范生成**
    - 从代码注释自动生成 OpenAPI/Swagger 文档
    - 使用 `utoipa` 等 crate

### 6.4 代码质量观察

#### 6.4.1 优点

- **清晰的模块划分**: dto/handlers/state/websocket/error 职责明确
- **完善的文档**: 每个 handler 都有 OpenAPI 风格的文档注释
- **类型安全**: 大量使用强类型，DTO 与领域模型分离
- **错误处理**: 统一的 ApiError 类型，完整的 HTTP 状态码映射
- **测试覆盖**: 单元测试、集成测试、基准测试齐全

#### 6.4.2 潜在问题

| 问题 | 位置 | 建议 |
|------|------|------|
| `unwrap()` 使用 | `websocket.rs:107` | 使用 `?` 或 `match` 处理错误 |
| 硬编码常量 | 多处 (30s, 5s, 1000) | 提取到配置文件 |
| 日志级别不一致 | `error.rs:225-236` | 统一日志策略 |
| 缺少 API 文档生成 | - | 集成 Swagger/OpenAPI |

---

## 7. 附录

### 7.1 文件引用汇总

| 文件路径 | 行数 | 描述 |
|----------|------|------|
| `src/api/mod.rs` | 85 | 模块入口，路由定义 |
| `src/api/dto.rs` | 1015 | 数据传输对象定义 |
| `src/api/handlers.rs` | 1077 | HTTP 处理函数 |
| `src/api/state.rs` | 291 | 应用状态管理 |
| `src/api/websocket.rs` | 330 | WebSocket 处理 |
| `src/api/error.rs` | 276 | 错误类型定义 |
| `src/lib.rs` | 626 | Crate 根模块 |
| `src/detection/pipeline.rs` | 471 | 检测管道实现 |
| `src/domain/disaster_event.rs` | 495 | 灾难事件领域模型 |
| `src/domain/events.rs` | 564 | 领域事件定义 |
| `src/domain/alert.rs` | 459 | 警报领域模型 |
| `src/domain/survivor.rs` | 424 | 幸存者领域模型 |
| `src/domain/scan_zone.rs` | 494 | 扫描区域领域模型 |
| `tests/integration_adr001.rs` | 201 | ADR-001 集成测试 |
| `benches/detection_bench.rs` | 906 | 性能基准测试 |
| `Cargo.toml` | 77 | 包配置 |

### 7.2 关键算法引用

| 算法 | 用途 | 位置 |
|------|------|------|
| Shoelace Formula | 多边形面积计算 | `domain/scan_zone.rs:93-104` |
| Ray Casting | 多边形包含检测 | `domain/scan_zone.rs:119-139` |
| Sliding Window | CSI 数据缓冲区管理 | `detection/pipeline.rs:274-280` |

### 7.3 研究限制说明

- 本研究基于代码静态分析，未包含运行时行为验证
- 未涉及硬件交互层 (`integration/`) 的详细分析
- ML 模块 (`ml/`) 仅作为检测管道的依赖引用，未深入分析
- 信号处理算法 (`detection/`) 的具体实现未详细展开

---

*文档结束*
