# wifi-densepose-api 源码研究文档

> 研究范围：`rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src`
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`wifi-densepose-api` crate 是 WiFi-DensePose Rust 移植项目的 **REST API 边界服务** crate，设计目标是为 WiFi-DensePose 系统提供 HTTP/WebSocket 服务接口。

根据项目架构文档 (ADR-001)，该 crate 在 workspace 中的定位是：
- **所属域**：Streaming bounded context (流式数据上下文)
- **技术栈**：Axum Web 框架
- **通信协议**：HTTP REST + WebSocket

### 1.2 当前实现状态

**重要发现**：该 crate 目前处于 **STUB (占位) 状态**，仅包含最小化代码：

```rust
//! WiFi-DensePose REST API (stub)
```

这意味着 `wifi-densepose-api` crate 本身尚未实现实际功能，但项目中的 API 功能实际上由 **`wifi-densepose-mat`** crate 的 `api` 模块承担。

### 1.3 实际 API 实现位置

项目的 REST API 功能实际位于：
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/
├── mod.rs       # API 路由定义
├── handlers.rs  # HTTP 请求处理器
├── dto.rs       # 数据传输对象
├── error.rs     # API 错误处理
├── state.rs     # 应用状态管理
└── websocket.rs # WebSocket 实时通信
```

---

## 2. 功能点目的

### 2.1 MAT (Mass Casualty Assessment Tool) API 功能

由于 `wifi-densepose-api` 为 stub，本章节详细分析实际承担 API 功能的 `wifi-densepose-mat::api` 模块。

#### 2.1.1 核心功能域

| 功能域 | 描述 | 对应端点 |
|--------|------|----------|
| 灾难事件管理 | 创建、查询、管理灾难事件 | `/api/v1/mat/events/*` |
| 扫描区域管理 | 定义和监控扫描区域 | `/api/v1/mat/events/{id}/zones` |
| 幸存者检测 | 查询检测到的幸存者信息 | `/api/v1/mat/events/{id}/survivors` |
| 警报系统 | 生成和管理救援警报 | `/api/v1/mat/events/{id}/alerts` |
| CSI 数据推送 | 接收原始 CSI 数据进行分析 | `/api/v1/mat/scan/csi` |
| 扫描控制 | 启动/停止/暂停扫描流程 | `/api/v1/mat/scan/control` |
| 实时流 | WebSocket 实时数据推送 | `/ws/mat/stream` |

#### 2.1.2 API 端点详细清单

**事件管理端点** (`handlers.rs:64-84`):
```rust
GET    /api/v1/mat/events              # 列出所有灾难事件
POST   /api/v1/mat/events              # 创建新灾难事件
GET    /api/v1/mat/events/:event_id    # 获取事件详情
```

**区域管理端点**:
```rust
GET    /api/v1/mat/events/:event_id/zones   # 列出事件的所有扫描区域
POST   /api/v1/mat/events/:event_id/zones   # 向事件添加扫描区域
```

**幸存者端点**:
```rust
GET    /api/v1/mat/events/:event_id/survivors  # 列出事件中的幸存者
```

**警报端点**:
```rust
GET    /api/v1/mat/events/:event_id/alerts           # 列出事件警报
POST   /api/v1/mat/alerts/:alert_id/acknowledge      # 确认警报
```

**扫描控制端点** (`handlers.rs:888-1037`):
```rust
POST   /api/v1/mat/scan/csi       # 推送 CSI 数据到检测管道
POST   /api/v1/mat/scan/control   # 控制扫描 (start/stop/pause/resume/clear)
GET    /api/v1/mat/scan/status    # 获取检测管道状态
```

**WebSocket 端点** (`websocket.rs:78-84`):
```rust
GET    /ws/mat/stream             # 实时 survivor/alert 数据流
```

---

## 3. 具体技术实现

### 3.1 架构设计

#### 3.1.1 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                        HTTP Client                           │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTP/WebSocket
┌───────────────────────────▼─────────────────────────────────┐
│                      Axum Router                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐   │
│  │   Events    │ │   Zones     │ │   Scan Control      │   │
│  │   Routes    │ │   Routes    │ │   Routes            │   │
│  └──────┬──────┘ └──────┬──────┘ └──────────┬──────────┘   │
│         └───────────────┼─────────────────────┘              │
│                         │                                    │
│              ┌──────────▼──────────┐                         │
│              │   Request Handlers  │                         │
│              │   (handlers.rs)     │                         │
│              └──────────┬──────────┘                         │
└─────────────────────────┼───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                    AppState (state.rs)                       │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐ │
│  │ Event Store  │ │ Alert Store  │ │ Detection Pipeline   │ │
│  │ (HashMap)    │ │ (HashMap)    │ │ (Arc<RwLock<>>)      │ │
│  └──────────────┘ └──────────────┘ └──────────────────────┘ │
│  ┌──────────────┐ ┌──────────────┐                          │
│  │ Broadcast Tx │ │ Event Store  │                          │
│  │ (tokio::sync)│ │ (Domain)     │                          │
│  └──────────────┘ └──────────────┘                          │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 应用状态 (`state.rs:20-45`)

```rust
#[derive(Clone)]
pub struct AppState {
    inner: Arc<AppStateInner>,
}

struct AppStateInner {
    /// 内存中的事件仓库
    events: RwLock<HashMap<Uuid, DisasterEvent>>,
    /// 内存中的警报仓库
    alerts: RwLock<HashMap<Uuid, AlertWithEventId>>,
    /// 实时更新广播通道
    broadcast_tx: broadcast::Sender<WebSocketMessage>,
    /// API 配置
    config: ApiConfig,
    /// 共享检测管道
    detection_pipeline: Arc<DetectionPipeline>,
    /// 领域事件存储
    event_store: Arc<dyn EventStore>,
    /// 扫描状态标志
    scanning: std::sync::atomic::AtomicBool,
}
```

#### 3.2.2 DTO 类型 (`dto.rs`)

**事件相关 DTO**:
```rust
// 创建事件请求
pub struct CreateEventRequest {
    pub event_type: DisasterTypeDto,
    pub latitude: f64,
    pub longitude: f64,
    pub description: String,
    pub estimated_occupancy: Option<u32>,
    pub lead_agency: Option<String>,
}

// 事件响应
pub struct EventResponse {
    pub id: Uuid,
    pub event_type: DisasterTypeDto,
    pub status: EventStatusDto,
    pub start_time: DateTime<Utc>,
    pub latitude: f64,
    pub longitude: f64,
    pub description: String,
    pub zone_count: usize,
    pub survivor_count: usize,
    pub triage_summary: TriageSummary,
    pub metadata: Option<EventMetadataDto>,
}
```

**扫描控制 DTO**:
```rust
pub struct PushCsiDataRequest {
    pub amplitudes: Vec<f64>,
    pub phases: Vec<f64>,
    pub sample_rate: Option<f64>,
}

pub struct ScanControlRequest {
    pub action: ScanAction,  // Start, Stop, Pause, Resume, ClearBuffer
}

pub struct PipelineStatusResponse {
    pub scanning: bool,
    pub buffer_duration_secs: f64,
    pub ml_enabled: bool,
    pub ml_ready: bool,
    pub sample_rate: f64,
    pub heartbeat_enabled: bool,
    pub min_confidence: f64,
}
```

**WebSocket 消息 DTO**:
```rust
#[derive(Debug, Clone, Serialize)]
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

### 3.3 关键流程实现

#### 3.3.1 CSI 数据推送流程 (`handlers.rs:914-945`)

```rust
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 1. 验证数据长度一致性
    if request.amplitudes.len() != request.phases.len() {
        return Err(ApiError::validation(...));
    }
    
    // 2. 验证非空数据
    if request.amplitudes.is_empty() {
        return Err(ApiError::validation(...));
    }
    
    // 3. 获取检测管道并推送数据
    let pipeline = state.detection_pipeline();
    pipeline.add_data(&request.amplitudes, &request.phases);
    
    // 4. 计算缓冲区持续时间
    let approx_duration = sample_count as f64 / pipeline.config().sample_rate;
    
    Ok(Json(PushCsiDataResponse { ... }))
}
```

#### 3.3.2 扫描控制流程 (`handlers.rs:967-1005`)

```rust
pub async fn scan_control(
    State(state): State<AppState>,
    Json(request): Json<ScanControlRequest>,
) -> ApiResult<Json<ScanControlResponse>> {
    match request.action {
        ScanAction::Start => {
            state.set_scanning(true);
            ("scanning", "Scanning started")
        }
        ScanAction::Stop => {
            state.set_scanning(false);
            state.detection_pipeline().clear_buffer();
            ("stopped", "Scanning stopped and buffer cleared")
        }
        ScanAction::Pause => {
            state.set_scanning(false);
            ("paused", "Scanning paused (buffer retained)")
        }
        ScanAction::Resume => {
            state.set_scanning(true);
            ("scanning", "Scanning resumed")
        }
        ScanAction::ClearBuffer => {
            state.detection_pipeline().clear_buffer();
            ("buffer_cleared", "CSI data buffer cleared")
        }
    }
}
```

#### 3.3.3 WebSocket 实时通信流程 (`websocket.rs:86-180`)

```rust
async fn handle_socket(socket: WebSocket, state: AppState) {
    let (mut sender, mut receiver) = socket.split();
    let subscriptions = Arc::new(Mutex::new(SubscriptionState::new()));
    let mut broadcast_rx = state.subscribe();
    
    // 转发任务：广播消息到客户端
    let forward_task = tokio::spawn(async move {
        loop {
            tokio::select! {
                // 接收广播消息
                result = broadcast_rx.recv() => {
                    match result {
                        Ok(msg) => {
                            if subs_clone.lock().should_receive(&msg) {
                                sender.send(Message::Text(json)).await?;
                            }
                        }
                        Err(Lagged(n)) => { /* 处理滞后 */ }
                        Err(Closed) => break,
                    }
                }
                // 30秒心跳
                _ = tokio::time::sleep(Duration::from_secs(30)) => {
                    sender.send(Message::Ping(...)).await?;
                }
            }
        }
    });
    
    // 处理客户端命令
    while let Some(Ok(msg)) = receiver.next().await {
        match msg {
            Message::Text(text) => handle_client_message(&text, &subs, &state).await,
            Message::Close(_) => break,
            // ...
        }
    }
}
```

### 3.4 错误处理机制

#### 3.4.1 API 错误类型 (`error.rs:16-76`)

```rust
#[derive(Debug, Error)]
pub enum ApiError {
    #[error("Resource not found: {resource_type} with id {id}")]
    NotFound { resource_type: String, id: String },
    
    #[error("Bad request: {message}")]
    BadRequest { message: String, source: Option<...> },
    
    #[error("Validation failed: {message}")]
    ValidationError { message: String, field: Option<String> },
    
    #[error("Conflict: {message}")]
    Conflict { message: String },
    
    #[error("Invalid state: {message}")]
    InvalidState { message: String, current_state: String },
    
    #[error("Internal error: {message}")]
    Internal { message: String, source: Option<...> },
    
    #[error("Service unavailable: {message}")]
    ServiceUnavailable { message: String },
    
    #[error("Domain error: {0}")]
    Domain(#[from] crate::MatError),
}
```

#### 3.4.2 HTTP 状态码映射

| 错误类型 | HTTP 状态码 |
|----------|-------------|
| NotFound | 404 |
| BadRequest | 400 |
| ValidationError | 422 |
| Conflict/InvalidState | 409 |
| Internal | 500 |
| ServiceUnavailable | 503 |
| Domain | 400 |

---

## 4. 关键代码路径与文件引用

### 4.1 目标目录文件

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/
└── lib.rs    # STUB: 仅包含文档注释 "WiFi-DensePose REST API (stub)"
```

### 4.2 实际 API 实现文件

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/
├── mod.rs           # 路由定义和模块导出
├── handlers.rs      # HTTP 处理器实现 (1077 lines)
├── dto.rs           # 数据传输对象 (1015 lines)
├── error.rs         # 错误类型和处理 (276 lines)
├── state.rs         # 应用状态管理 (291 lines)
└── websocket.rs     # WebSocket 处理 (330 lines)
```

### 4.3 核心依赖文件

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/
├── lib.rs                    # MAT crate 主入口
├── detection/
│   └── pipeline.rs           # 检测管道 (DetectionPipeline)
├── domain/
│   ├── mod.rs                # 领域模块导出
│   ├── disaster_event.rs     # 灾难事件聚合根
│   ├── events.rs             # 领域事件定义
│   ├── survivor.rs           # 幸存者实体
│   ├── alert.rs              # 警报实体
│   └── ...
└── alerting/                 # 警报系统
```

### 4.4 关键代码行引用

| 功能 | 文件路径 | 行号范围 |
|------|----------|----------|
| 路由定义 | `mat/src/api/mod.rs` | 64-84 |
| 事件列表处理器 | `mat/src/api/handlers.rs` | 68-113 |
| CSI 数据推送 | `mat/src/api/handlers.rs` | 914-945 |
| 扫描控制 | `mat/src/api/handlers.rs` | 967-1005 |
| 管道状态查询 | `mat/src/api/handlers.rs` | 1022-1037 |
| WebSocket 处理器 | `mat/src/api/websocket.rs` | 78-180 |
| 订阅状态管理 | `mat/src/api/websocket.rs` | 215-271 |
| AppState 定义 | `mat/src/api/state.rs` | 20-98 |
| DTO 定义 | `mat/src/api/dto.rs` | 1-1015 |
| 错误类型 | `mat/src/api/error.rs` | 16-276 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

#### 5.1.1 wifi-densepose-api (STUB)

```toml
[package]
name = "wifi-densepose-api"
version.workspace = true
edition.workspace = true
description = "REST API for WiFi-DensePose"

[dependencies]
# 当前无实际依赖 (STUB 状态)
```

#### 5.1.2 wifi-densepose-mat (实际 API 实现)

```toml
[dependencies]
# Workspace 内部依赖
wifi-densepose-core = { path = "../wifi-densepose-core" }
wifi-densepose-signal = { path = "../wifi-densepose-signal" }
wifi-densepose-nn = { path = "../wifi-densepose-nn" }

# Web 框架
axum = { version = "0.7", features = ["ws"] }
futures-util = "0.3"

# 异步运行时
tokio = { version = "1.35", features = ["rt", "sync", "time"] }
async-trait = "0.1"

# 序列化
serde = { version = "1.0", features = ["derive"], optional = true }
serde_json = "1.0"

# 时间和地理
chrono = { version = "0.4", features = ["serde"] }
geo = "0.27"

# 工具库
uuid = { version = "1.6", features = ["v4", "serde"] }
tracing = "0.1"
parking_lot = "0.12"
```

### 5.2 外部交互接口

#### 5.2.1 上游调用方

| 调用方 | 交互方式 | 用途 |
|--------|----------|------|
| 前端 Web UI | HTTP/WebSocket | 实时显示幸存者/警报信息 |
| CLI 工具 | HTTP API | 程序化控制扫描流程 |
| 外部救援系统 | HTTP API | 集成第三方救援平台 |
| 硬件适配器 | CSI Push API | 接收 ESP32/Intel 5300 CSI 数据 |

#### 5.2.2 下游被调用方

| 被调用模块 | 交互方式 | 用途 |
|------------|----------|------|
| `DetectionPipeline` | 方法调用 | CSI 数据处理 |
| `DisasterEvent` | 方法调用 | 领域模型操作 |
| `EventStore` | Trait 接口 | 领域事件持久化 |
| `AlertDispatcher` | 方法调用 | 警报分发 |

### 5.3 数据流

```
┌──────────────┐     HTTP/WS      ┌──────────────────┐
│   Client     │◄────────────────►│   MAT API        │
└──────────────┘                  │   (axum router)  │
                                  └────────┬─────────┘
                                           │
                    ┌──────────────────────┼──────────────────────┐
                    │                      │                      │
                    ▼                      ▼                      ▼
           ┌────────────────┐    ┌────────────────┐    ┌────────────────┐
           │ DetectionPipeline│   │ DisasterEvent  │    │   EventStore   │
           │                │    │   (Aggregate)  │    │                │
           └────────┬───────┘    └────────┬───────┘    └────────────────┘
                    │                     │
                    ▼                     ▼
           ┌────────────────┐    ┌────────────────┐
           │  CSI Processor │    │   Survivor     │
           │  (wifi-densepose│    │   Entity       │
           │   -signal)     │    │                │
           └────────────────┘    └────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 架构层面

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| API crate 为空 | **高** | `wifi-densepose-api` 为 stub，实际 API 功能散落在 `mat` crate 中，违反单一职责原则 |
| 内存存储限制 | 中 | `AppState` 使用内存 HashMap，重启后数据丢失，不适合生产环境 |
| 无持久化事件存储 | 中 | `InMemoryEventStore` 仅内存存储，无法满足审计需求 |
| 广播通道容量限制 | 中 | `broadcast::channel(1024)` 可能在高并发下丢消息 |

#### 6.1.2 代码层面

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| 缺乏认证授权 | **高** | API 端点无任何身份验证机制 |
| 输入验证不完整 | 中 | 部分 DTO 缺少严格的边界验证 |
| WebSocket 无速率限制 | 中 | 可能遭受 DoS 攻击 |
| 错误信息泄露 | 低 | 部分内部错误可能泄露实现细节 |

### 6.2 边界与限制

#### 6.2.1 容量限制

```rust
// ApiConfig 默认值 (state.rs:66-73)
pub struct ApiConfig {
    pub max_events: usize = 1000,           // 最大事件数
    pub max_survivors_per_event: usize = 10000,  // 每事件最大幸存者
    pub broadcast_capacity: usize = 1024,   // 广播通道容量
}
```

#### 6.2.2 数据限制

- CSI 缓冲区：最大 30 秒数据 (`pipeline.rs:274`)
- 幸存者历史：最大 100 条读数 (`survivor.rs:200`)
- WebSocket 心跳：30 秒间隔 (`websocket.rs:133`)

### 6.3 改进建议

#### 6.3.1 短期改进 (1-2 周)

1. **统一 API 实现位置**
   - 将 `wifi-densepose-mat::api` 迁移到 `wifi-densepose-api` crate
   - 或重命名 crate 以反映实际职责

2. **添加基础安全**
   ```rust
   // 建议添加
   .layer(axum::middleware::from_fn(auth_middleware))
   ```

3. **配置外部化**
   - 支持从配置文件/环境变量读取 `ApiConfig`

#### 6.3.2 中期改进 (1-2 月)

1. **持久化存储**
   - 实现基于 `sqlx` 的持久化 EventStore
   - 添加幸存者/事件的数据库存储

2. **API 文档**
   - 集成 `utoipa` 生成 OpenAPI 规范
   - 添加 Swagger UI 端点

3. **监控与可观测性**
   ```rust
   // 建议添加
   .layer(tower_http::trace::TraceLayer::new_for_http())
   .layer(tower_http::metrics::MetricLayer::new())
   ```

#### 6.3.3 长期改进 (3-6 月)

1. **微服务拆分**
   - 将检测服务与 API 服务分离
   - 使用消息队列 (如 NATS/Kafka) 解耦

2. **高可用架构**
   - 支持多实例部署
   - 实现分布式会话管理

3. **GraphQL 支持**
   - 添加 `async-graphql` 支持灵活查询

### 6.4 测试建议

当前测试覆盖情况：
- `handlers.rs`: 无集成测试
- `websocket.rs`: 单元测试 (lines 273-329)
- `state.rs`: 单元测试 (lines 235-291)
- `dto.rs`: 单元测试 (lines 975-1015)

建议添加：
1. API 集成测试 (使用 `tower::ServiceExt`)
2. WebSocket 端到端测试
3. 负载测试 (使用 `k6` 或 `locust`)
4. 模糊测试 (使用 `proptest`)

---

## 7. 总结

`wifi-densepose-api` crate 目前处于 **STUB 状态**，实际 API 功能由 `wifi-densepose-mat::api` 模块实现。该实现基于 Axum 框架，提供了完整的 REST API 和 WebSocket 实时通信能力，支持灾难事件管理、幸存者检测、CSI 数据推送等核心功能。

**关键发现**：
1. API 功能与 MAT 业务逻辑耦合，需要架构重构
2. 当前为内存存储，不适合生产部署
3. 缺乏安全机制，需要紧急补充
4. 代码质量较高，文档完善，测试覆盖基础功能

**建议优先级**：
1. 🔴 高：迁移 API 实现到正确 crate / 添加认证
2. 🟡 中：实现持久化存储 / 添加 API 文档
3. 🟢 低：GraphQL 支持 / 微服务拆分
