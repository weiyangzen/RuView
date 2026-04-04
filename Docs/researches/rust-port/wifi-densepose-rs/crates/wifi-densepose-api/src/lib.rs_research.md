# wifi-densepose-api/src/lib.rs 深度研究报告

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs`  
**研究执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05  
**项目版本**: 0.3.0

---

## 1. 场景与职责

### 1.1 定位与角色

`wifi-densepose-api` crate 是 WiFi-DensePose 项目的 **REST API 占位模块（Stub）**。当前实现仅包含一个文档注释，表示这是一个待实现的 API 层。

```rust
//! WiFi-DensePose REST API (stub)
```

### 1.2 设计意图

根据 `README.md` 和 Workspace 配置，该 crate 的设计目标是为 WiFi-DensePose 系统提供 **HTTP 服务边界**：

| 目标特性 | 说明 |
|---------|------|
| REST 端点 | 姿态查询、CSI 帧摄入、扫描区域管理、健康检查 |
| WebSocket 流 | 实时姿态估计广播，支持每客户端订阅过滤 |
| 认证中间件 | 基于 Token 的认证，通过 `tower` 层实现 |
| 速率限制 | 针对硬件受限部署的可配置路由限制 |
| OpenAPI 规范 | 通过 `utoipa` 自动生成文档 |
| CORS 支持 | 为浏览器仪表板配置跨域支持 |
| 优雅关闭 | SIGTERM 信号时的连接优雅断开 |

### 1.3 与相关 Crate 的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 架构                           │
├─────────────────────────────────────────────────────────────────┤
│  wifi-densepose-api (STUB)                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Planned: REST API / WebSocket / Auth / Rate Limiting     │  │
│  │  Current: Placeholder only                                │  │
│  └───────────────────────────────────────────────────────────┘  │
│                           │                                      │
│         ┌─────────────────┼─────────────────┐                    │
│         ▼                 ▼                 ▼                    │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐            │
│  │    -core    │   │  -sensing-  │   │    -mat     │            │
│  │  共享类型   │   │   server    │   │  灾难响应    │            │
│  │  和 trait   │   │ (已实现API) │   │  (已实现API) │            │
│  └─────────────┘   └─────────────┘   └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

**关键观察**: 
- `wifi-densepose-api` 是 **Stub 状态**，未实现实际功能
- 实际 API 功能分散在 `wifi-densepose-sensing-server` 和 `wifi-densepose-mat` crate 中
- 这种架构反映了项目从 Python 原型向 Rust 迁移过程中的过渡状态

---

## 2. 功能点目的

### 2.1 计划功能（根据 README.md）

| HTTP 方法 | 路径 | 描述 |
|----------|------|------|
| GET | `/api/v1/health` | 存活性和就绪性探针 |
| GET | `/api/v1/poses` | 最新姿态估计 |
| POST | `/api/v1/csi` | 摄入原始 CSI 帧 |
| GET | `/api/v1/zones` | 列出扫描区域 |
| POST | `/api/v1/zones` | 创建扫描区域 |
| WS | `/ws/poses` | 实时姿态流 |
| WS | `/ws/vitals` | 实时生命体征流 |

### 2.2 当前状态

当前 `lib.rs` **仅包含文档注释**，无实际代码实现：

- 无模块导出
- 无结构体/枚举定义
- 无函数实现
- 无 trait 定义
- Cargo.toml 中 `[dependencies]` 为空

---

## 3. 具体技术实现

### 3.1 关键流程（计划中）

根据相关 crate 的实现，API 层应遵循以下数据流：

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────┐
│   Client    │────▶│  API Layer  │────▶│  CSI Ingestion  │
│  (HTTP/WS)  │◄────│  (Axum)     │◄────│  Pipeline       │
└─────────────┘     └─────────────┘     └─────────────────┘
                                               │
                                               ▼
                                        ┌─────────────────┐
                                        │  Detection      │
                                        │  Pipeline       │
                                        │  (Breathing/    │
                                        │   Heartbeat/    │
                                        │   Movement)     │
                                        └─────────────────┘
                                               │
                                               ▼
                                        ┌─────────────────┐
                                        │  WebSocket      │
                                        │  Broadcast      │
                                        └─────────────────┘
```

### 3.2 参考实现：wifi-densepose-mat API

`wifi-densepose-mat` crate 已实现完整的 REST API，可作为 `wifi-densepose-api` 的参考实现：

#### 3.2.1 路由结构 (`src/api/mod.rs`)

```rust
pub fn create_router(state: AppState) -> Router {
    Router::new()
        // Event endpoints
        .route("/api/v1/mat/events", get(handlers::list_events).post(handlers::create_event))
        .route("/api/v1/mat/events/:event_id", get(handlers::get_event))
        // Zone endpoints
        .route("/api/v1/mat/events/:event_id/zones", get(handlers::list_zones).post(handlers::add_zone))
        // Survivor endpoints
        .route("/api/v1/mat/events/:event_id/survivors", get(handlers::list_survivors))
        // Alert endpoints
        .route("/api/v1/mat/events/:event_id/alerts", get(handlers::list_alerts))
        .route("/api/v1/mat/alerts/:alert_id/acknowledge", post(handlers::acknowledge_alert))
        // Scan control endpoints (ADR-001)
        .route("/api/v1/mat/scan/csi", post(handlers::push_csi_data))
        .route("/api/v1/mat/scan/control", post(handlers::scan_control))
        .route("/api/v1/mat/scan/status", get(handlers::pipeline_status))
        // Domain event store endpoint
        .route("/api/v1/mat/events/domain", get(handlers::list_domain_events))
        // WebSocket endpoint
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

#### 3.2.2 CSI 数据摄入流程 (`src/api/handlers.rs`)

```rust
#[tracing::instrument(skip(state, request))]
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 验证数据完整性
    if request.amplitudes.len() != request.phases.len() {
        return Err(ApiError::validation(
            "Amplitudes and phases arrays must have equal length",
            Some("amplitudes/phases".to_string()),
        ));
    }
    if request.amplitudes.is_empty() {
        return Err(ApiError::validation(
            "CSI data cannot be empty",
            Some("amplitudes".to_string()),
        ));
    }

    let pipeline = state.detection_pipeline();
    let sample_count = request.amplitudes.len();
    
    // 将数据加入检测管道
    pipeline.add_data(&request.amplitudes, &request.phases);

    let approx_duration = sample_count as f64 / pipeline.config().sample_rate;

    Ok(Json(PushCsiDataResponse {
        accepted: true,
        samples_ingested: sample_count,
        buffer_duration_secs: approx_duration,
    }))
}
```

#### 3.2.3 WebSocket 实时流 (`src/api/websocket.rs`)

```rust
pub async fn ws_handler(
    State(state): State<AppState>,
    ws: WebSocketUpgrade,
) -> Response {
    ws.on_upgrade(move |socket| handle_socket(socket, state))
}

async fn handle_socket(socket: WebSocket, state: AppState) {
    let (mut sender, mut receiver) = socket.split();
    let subscriptions: Arc<Mutex<SubscriptionState>> = 
        Arc::new(Mutex::new(SubscriptionState::new()));
    let mut broadcast_rx = state.subscribe();

    // 转发广播消息到客户端
    let forward_task = tokio::spawn(async move {
        loop {
            tokio::select! {
                result = broadcast_rx.recv() => {
                    match result {
                        Ok(msg) => {
                            if subs_clone.lock().should_receive(&msg) {
                                if let Ok(json) = serde_json::to_string(&msg) {
                                    if sender.send(Message::Text(json)).await.is_err() {
                                        break;
                                    }
                                }
                            }
                        }
                        Err(broadcast::error::RecvError::Lagged(n)) => {
                            // 客户端滞后处理
                        }
                        Err(broadcast::error::RecvError::Closed) => break,
                    }
                }
                // 30秒心跳
                _ = tokio::time::sleep(Duration::from_secs(30)) => {
                    // 发送心跳
                }
            }
        }
    });
    // ...
}
```

### 3.3 数据结构

#### 3.3.1 CSI 数据请求 DTO (`src/api/dto.rs`)

```rust
#[derive(Debug, Clone, Deserialize)]
#[serde(rename_all = "snake_case")]
pub struct PushCsiDataRequest {
    /// CSI 幅度样本
    pub amplitudes: Vec<f64>,
    /// CSI 相位样本（必须与幅度等长）
    pub phases: Vec<f64>,
    /// 采样率 Hz（可选，默认使用管道配置）
    #[serde(default)]
    pub sample_rate: Option<f64>,
}

#[derive(Debug, Clone, Serialize)]
#[serde(rename_all = "snake_case")]
pub struct PushCsiDataResponse {
    /// 数据是否被接受
    pub accepted: bool,
    /// 摄入的样本数
    pub samples_ingested: usize,
    /// 当前缓冲区持续时间（秒）
    pub buffer_duration_secs: f64,
}
```

#### 3.3.2 WebSocket 消息类型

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

### 3.4 错误处理协议

```rust
#[derive(Debug, Error)]
pub enum ApiError {
    #[error("Resource not found: {resource_type} with id {id}")]
    NotFound { resource_type: String, id: String },
    
    #[error("Bad request: {message}")]
    BadRequest { message: String, source: Option<Box<dyn std::error::Error + Send + Sync>> },
    
    #[error("Validation failed: {message}")]
    ValidationError { message: String, field: Option<String> },
    
    #[error("Invalid state: {message}")]
    InvalidState { message: String, current_state: String },
    
    #[error("Internal error: {message}")]
    Internal { message: String, source: Option<Box<dyn std::error::Error + Send + Sync>> },
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 目标文件

| 文件 | 行数 | 说明 |
|------|------|------|
| `wifi-densepose-api/src/lib.rs` | 1 | **研究目标，当前为 Stub** |
| `wifi-densepose-api/Cargo.toml` | 14 | 依赖配置（当前为空） |
| `wifi-densepose-api/README.md` | 71 | 设计文档和功能规划 |

### 4.2 参考实现文件

| 文件 | 行数 | 说明 |
|------|------|------|
| `wifi-densepose-mat/src/api/mod.rs` | 85 | 完整 REST API 路由定义 |
| `wifi-densepose-mat/src/api/handlers.rs` | 1077 | HTTP 处理器实现 |
| `wifi-densepose-mat/src/api/dto.rs` | 1000+ | 请求/响应 DTO 定义 |
| `wifi-densepose-mat/src/api/state.rs` | 291 | 应用状态管理 |
| `wifi-densepose-mat/src/api/error.rs` | 276 | 错误类型和处理 |
| `wifi-densepose-mat/src/api/websocket.rs` | 330 | WebSocket 实时流 |
| `wifi-densepose-sensing-server/src/main.rs` | 1000+ | 感知服务器（独立实现） |

### 4.3 依赖文件

| 文件 | 说明 |
|------|------|
| `Cargo.toml` (workspace) | Workspace 依赖配置，定义 axum/tower 等 |
| `wifi-densepose-mat/src/detection/pipeline.rs` | 检测管道实现 |
| `wifi-densepose-mat/src/domain/*.rs` | 领域模型定义 |

---

## 5. 依赖与外部交互

### 5.1 计划依赖（Cargo.toml）

```toml
[package]
name = "wifi-densepose-api"
version.workspace = true
edition.workspace = true
description = "REST API for WiFi-DensePose"
license.workspace = true
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true
documentation.workspace = true
keywords = ["wifi", "api", "rest", "densepose", "websocket"]
categories = ["web-programming::http-server", "science"]
readme = "README.md"

[dependencies]
# 当前为空，计划添加：
# - axum (Web 框架)
# - tower (中间件)
# - tokio (异步运行时)
# - serde (序列化)
# - wifi-densepose-core (共享类型)
```

### 5.2 Workspace 共享依赖

```toml
# 来自 workspace Cargo.toml
axum = { version = "0.7", features = ["ws", "macros"] }
tower = { version = "0.4", features = ["full"] }
tower-http = { version = "0.5", features = ["cors", "trace", "compression-gzip"] }
hyper = { version = "1.1", features = ["full"] }
tokio = { version = "1.35", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
tracing = "0.1"
```

### 5.3 内部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `wifi-densepose-core` | 共享类型和 trait |
| `wifi-densepose-config` | 配置加载 |
| `wifi-densepose-db` | 数据库持久化 |
| `wifi-densepose-nn` | 神经网络推理 |
| `wifi-densepose-signal` | CSI 信号处理 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **功能缺失** | 🔴 高 | 完全为 Stub，无实际 API 功能 |
| **架构分裂** | 🟡 中 | API 功能分散在多个 crate 中（mat/sensing-server） |
| **重复实现** | 🟡 中 | mat 和 sensing-server 各自实现了类似功能 |
| **文档过时** | 🟡 中 | README 描述的功能未实现 |

### 6.2 技术边界

1. **检测管道限制** (`DetectionConfig`):
   - 默认采样率: 1000 Hz
   - 最小数据需求: 5 秒
   - 缓冲区上限: 30 秒
   - 置信度阈值: 0.3

2. **WebSocket 限制**:
   - 广播通道容量: 1024 消息
   - 心跳间隔: 30 秒
   - 客户端滞后处理: 发送 MESSAGES_DROPPED 错误

3. **状态管理边界**:
   - 最大事件数: 1000
   - 每事件最大幸存者: 10000

### 6.3 改进建议

#### 6.3.1 短期（立即实施）

1. **统一 API 实现**
   ```rust
   // 建议：将 mat 和 sensing-server 的 API 功能迁移到 api crate
   pub mod server {
       pub use wifi_densepose_mat::api::{create_router, AppState};
       // 或重新实现统一的 API 层
   }
   ```

2. **添加基础依赖**
   ```toml
   [dependencies]
   axum = { workspace = true }
   tokio = { workspace = true }
   serde = { workspace = true }
   wifi-densepose-core = { workspace = true }
   ```

#### 6.3.2 中期（1-2 周）

1. **实现核心端点**
   - `/api/v1/health` - 健康检查
   - `/api/v1/csi` - CSI 数据摄入
   - `/ws/stream` - WebSocket 实时流

2. **添加中间件**
   ```rust
   // 速率限制
   .layer(tower::limit::RateLimitLayer::new(
       100, Duration::from_secs(60)
   ))
   // CORS
   .layer(tower_http::cors::CorsLayer::permissive())
   // 追踪
   .layer(tower_http::trace::TraceLayer::new_for_http())
   ```

#### 6.3.3 长期（1 月+）

1. **OpenAPI 集成**
   - 使用 `utoipa` 生成 OpenAPI 规范
   - 集成 Swagger UI

2. **认证授权**
   - JWT Token 验证
   - API Key 管理

3. **性能优化**
   - 连接池
   - 请求批处理
   - 压缩 (gzip/brotli)

### 6.4 代码示例：建议实现

```rust
//! WiFi-DensePose REST API
//! 
//! 建议实现结构：

use axum::{
    routing::{get, post},
    Router,
    extract::State,
    response::Json,
};
use std::sync::Arc;
use tokio::sync::RwLock;

/// 应用状态
pub struct ApiState {
    /// 检测管道引用
    pipeline: Arc<RwLock<DetectionPipeline>>,
    /// 广播发送器
    broadcast_tx: tokio::sync::broadcast::Sender<SensingUpdate>,
    /// 配置
    config: ApiConfig,
}

/// 创建 API 路由
pub fn create_router(state: Arc<ApiState>) -> Router {
    Router::new()
        .route("/api/v1/health", get(health_check))
        .route("/api/v1/csi", post(ingest_csi))
        .route("/ws/stream", get(websocket_handler))
        .with_state(state)
        .layer(tower_http::cors::CorsLayer::permissive())
        .layer(tower_http::trace::TraceLayer::new_for_http())
}

/// 健康检查
async fn health_check() -> Json<HealthResponse> {
    Json(HealthResponse {
        status: "healthy".to_string(),
        version: env!("CARGO_PKG_VERSION").to_string(),
    })
}

/// CSI 数据摄入
async fn ingest_csi(
    State(state): State<Arc<ApiState>>,
    Json(payload): Json<CsiPayload>,
) -> Result<Json<IngestResponse>, ApiError> {
    // 验证数据
    if payload.amplitudes.len() != payload.phases.len() {
        return Err(ApiError::validation(
            "amplitudes and phases must have equal length"
        ));
    }
    
    // 加入检测管道
    let mut pipeline = state.pipeline.write().await;
    pipeline.add_data(&payload.amplitudes, &payload.phases);
    
    Ok(Json(IngestResponse {
        accepted: true,
        samples: payload.amplitudes.len(),
    }))
}
```

---

## 7. 总结

`wifi-densepose-api` crate 当前处于 **Stub 状态**，仅包含文档注释而无实际实现。项目的 API 功能目前分散在：

1. **`wifi-densepose-mat`** - 完整的 MAT（大规模伤亡评估工具）REST API
2. **`wifi-densepose-sensing-server`** - 轻量级感知服务器

**关键发现**:
- 该 crate 的设计意图是成为统一的 API 层
- 参考实现（mat crate）提供了完整的 Axum-based API 实现模式
- 需要决策：是迁移现有实现还是重新设计统一 API

**建议优先级**:
1. 🔴 高：统一 API 架构决策
2. 🔴 高：实现基础端点（health, csi, websocket）
3. 🟡 中：添加中间件（CORS, 速率限制, 追踪）
4. 🟢 低：OpenAPI 和认证

---

*研究文档结束*
