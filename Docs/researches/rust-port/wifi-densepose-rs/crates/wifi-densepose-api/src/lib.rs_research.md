# WiFi-DensePose API Crate 研究文档

## 文件信息
- **目标文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs`
- **研究范围**: 代码、配置、测试、依赖关系及架构上下文
- **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与现状

`wifi-densepose-api` crate 是 WiFi-DensePose 项目的 **REST API 边界层**，根据 ADR-001 架构决策记录，其设计职责包括：

- 提供 HTTP/WebSocket 服务端点用于姿态查询、CSI 帧摄取、模型管理
- 基于 Axum 框架构建，支持实时姿态流推送到前端客户端
- 计划支持 Token 认证、速率限制、OpenAPI 文档生成、CORS、优雅关闭

**当前状态**: **STUB（占位实现）**
- 仅包含单行文档注释 `//! WiFi-DensePose REST API (stub)`
- 无实际实现代码、无导出模块、无服务端逻辑
- Cargo.toml 中依赖列表为空（仅保留 `[dependencies]` 节标题）

### 1.2 架构角色

在 Workspace 架构中的位置：

```
wifi-densepose-rs/
├── crates/
│   ├── wifi-densepose-core/      # 共享类型与 trait（被 api 依赖）
│   ├── wifi-densepose-signal/    # CSI 信号处理
│   ├── wifi-densepose-nn/        # 神经网络推理
│   ├── wifi-densepose-api/       # ← 本 crate（STUB）
│   ├── wifi-densepose-mat/       # 实际 API 实现存在于此 crate
│   └── ...
```

**关键观察**: 实际的 REST API 实现并未位于 `wifi-densepose-api` crate，而是完整实现在 `wifi-densepose-mat` crate 的 `src/api/` 模块中。这构成了架构设计与实际实现之间的显著偏差。

---

## 2. 功能点目的

### 2.1 计划功能（根据 README 与 ADR-001）

| 功能类别 | 计划端点/功能 | 状态 |
|---------|-------------|------|
| 健康检查 | `GET /api/v1/health` | 未实现 |
| 姿态查询 | `GET /api/v1/poses` | 未实现 |
| CSI 摄取 | `POST /api/v1/csi` | 未实现 |
| 扫描区域 | `GET/POST /api/v1/zones` | 未实现 |
| WebSocket | `/ws/poses`, `/ws/vitals` | 未实现 |
| 认证 | Token-based middleware | 未实现 |
| 限流 | 可配置 per-route 限制 | 未实现 |

### 2.2 实际功能实现位置

所有上述功能实际在 `wifi-densepose-mat` crate 中实现：

| 功能 | 实际实现位置 | 说明 |
|-----|------------|------|
| REST API 路由 | `wifi-densepose-mat/src/api/mod.rs` | `create_router()` 函数创建完整 Axum Router |
| 请求处理器 | `wifi-densepose-mat/src/api/handlers.rs` | 事件、区域、幸存者、告警、扫描控制端点 |
| DTO/序列化 | `wifi-densepose-mat/src/api/dto.rs` | 请求/响应数据结构，OpenAPI 风格文档 |
| WebSocket | `wifi-densepose-mat/src/api/websocket.rs` | 实时 survivor/alert 流，订阅过滤 |
| 应用状态 | `wifi-densepose-mat/src/api/state.rs` | `AppState` 共享状态管理 |
| 错误处理 | `wifi-densepose-mat/src/api/error.rs` | `ApiError` 枚举，HTTP 状态码映射 |

---

## 3. 具体技术实现

### 3.1 目标 Crate 实际内容

`wifi-densepose-api/src/lib.rs`:
```rust
//! WiFi-DensePose REST API (stub)
```

**技术分析**:
- 无模块导出 (`pub mod` 缺失)
- 无公共类型/函数
- 无依赖注入配置
- 编译后产生空 rlib

### 3.2 实际 API 实现技术细节（MAT crate）

#### 3.2.1 路由结构 (`wifi-densepose-mat/src/api/mod.rs`)

```rust
pub fn create_router(state: AppState) -> Router {
    Router::new()
        // 事件端点
        .route("/api/v1/mat/events", get(handlers::list_events).post(handlers::create_event))
        .route("/api/v1/mat/events/:event_id", get(handlers::get_event))
        // 区域端点
        .route("/api/v1/mat/events/:event_id/zones", get(handlers::list_zones).post(handlers::add_zone))
        // 幸存者端点
        .route("/api/v1/mat/events/:event_id/survivors", get(handlers::list_survivors))
        // 告警端点
        .route("/api/v1/mat/events/:event_id/alerts", get(handlers::list_alerts))
        .route("/api/v1/mat/alerts/:alert_id/acknowledge", post(handlers::acknowledge_alert))
        // 扫描控制端点 (ADR-001 CSI 数据摄取)
        .route("/api/v1/mat/scan/csi", post(handlers::push_csi_data))
        .route("/api/v1/mat/scan/control", post(handlers::scan_control))
        .route("/api/v1/mat/scan/status", get(handlers::pipeline_status))
        // 域事件存储端点
        .route("/api/v1/mat/events/domain", get(handlers::list_domain_events))
        // WebSocket 端点
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

#### 3.2.2 核心数据结构

**AppState** (`state.rs`):
```rust
pub struct AppState {
    inner: Arc<AppStateInner>,
}

struct AppStateInner {
    events: RwLock<HashMap<Uuid, DisasterEvent>>,      // 灾难事件存储
    alerts: RwLock<HashMap<Uuid, AlertWithEventId>>,   // 告警存储
    broadcast_tx: broadcast::Sender<WebSocketMessage>, // WebSocket 广播通道
    config: ApiConfig,
    detection_pipeline: Arc<DetectionPipeline>,        // CSI 检测管道
    event_store: Arc<dyn EventStore>,                  // 域事件存储
    scanning: AtomicBool,                              // 扫描状态标志
}
```

**CSI 数据摄取** (`handlers.rs` `push_csi_data`):
```rust
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 验证：amplitudes 与 phases 长度必须一致
    if request.amplitudes.len() != request.phases.len() { ... }
    if request.amplitudes.is_empty() { ... }
    
    let pipeline = state.detection_pipeline();
    pipeline.add_data(&request.amplitudes, &request.phases);
    // ...
}
```

**检测管道** (`detection/pipeline.rs`):
```rust
pub struct DetectionPipeline {
    config: DetectionConfig,
    breathing_detector: BreathingDetector,
    heartbeat_detector: HeartbeatDetector,
    movement_classifier: MovementClassifier,
    data_buffer: parking_lot::RwLock<CsiDataBuffer>,
    ml_pipeline: Option<MlDetectionPipeline>,
}

pub struct CsiDataBuffer {
    amplitudes: Vec<f64>,
    phases: Vec<f64>,
    timestamps: Vec<f64>,
    sample_rate: f64,
}
```

#### 3.2.3 WebSocket 协议

**消息类型** (`dto.rs`):
```rust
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

**客户端命令**:
```rust
pub enum WebSocketRequest {
    Subscribe { event_id: Uuid },
    Unsubscribe { event_id: Uuid },
    SubscribeAll,
    GetState { event_id: Uuid },
}
```

**订阅过滤机制** (`websocket.rs`):
- 默认订阅所有事件 (`all_events: true`)
- 支持按 `event_id` 过滤
- 心跳消息 (30s) 和错误消息始终推送

#### 3.2.4 错误处理体系

**ApiError 枚举** (`error.rs`):
```rust
pub enum ApiError {
    NotFound { resource_type: String, id: String },           // 404
    BadRequest { message: String, source: Option<...> },      // 400
    ValidationError { message: String, field: Option<String> }, // 422
    Conflict { message: String },                             // 409
    InvalidState { message: String, current_state: String },  // 409
    Internal { message: String, source: Option<...> },        // 500
    ServiceUnavailable { message: String },                   // 503
    Domain(crate::MatError),                                  // 400
}
```

实现了 `IntoResponse` trait，自动转换为 JSON 错误响应：
```rust
impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        let status = self.status_code();
        let body = ErrorResponse { code, message, details, request_id };
        (status, Json(body)).into_response()
    }
}
```

### 3.3 域模型集成

**DisasterEvent** 聚合根 (`domain/disaster_event.rs`):
- 管理 ScanZone 集合
- 记录 Survivor 检测
- 支持元数据（估计人数、救援机构等）

**检测流程**:
1. CSI 数据通过 `push_csi_data` 进入 `DetectionPipeline`
2. 缓冲至少 5 秒数据后触发分析
3. `BreathingDetector` 分析幅度变化
4. `HeartbeatDetector` 分析相位变化（如启用）
5. `MovementClassifier` 分类运动类型
6. `EnsembleClassifier` 综合评分，推荐分诊级别
7. 生成 `Survivor` 实体，触发 `Alert` 生成
8. 域事件写入 `EventStore`，WebSocket 广播更新

---

## 4. 关键代码路径与文件引用

### 4.1 目标文件

| 路径 | 描述 |
|-----|------|
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs` | **STUB** - 仅文档注释 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/Cargo.toml` | 空依赖列表 |
| `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/README.md` | 计划功能文档 |

### 4.2 实际实现文件（MAT crate）

| 路径 | 描述 | 行数 |
|-----|------|-----|
| `crates/wifi-densepose-mat/src/api/mod.rs` | 路由定义与模块组织 | 85 |
| `crates/wifi-densepose-mat/src/api/handlers.rs` | HTTP 处理器实现 | 1077 |
| `crates/wifi-densepose-mat/src/api/dto.rs` | DTO 与序列化 | 1000+ |
| `crates/wifi-densepose-mat/src/api/state.rs` | 应用状态管理 | 291 |
| `crates/wifi-densepose-mat/src/api/error.rs` | 错误类型与响应 | 276 |
| `crates/wifi-densepose-mat/src/api/websocket.rs` | WebSocket 实时流 | 330 |
| `crates/wifi-densepose-mat/src/detection/pipeline.rs` | CSI 检测管道 | 471 |
| `crates/wifi-densepose-mat/src/lib.rs` | MAT crate 根，DisasterResponse 协调器 | 626 |

### 4.3 测试文件

| 路径 | 描述 |
|-----|------|
| `crates/wifi-densepose-mat/tests/integration_adr001.rs` | ADR-001 集成测试，确定性信号验证 |
| `crates/wifi-densepose-mat/src/api/dto.rs` (mod tests) | DTO 序列化单元测试 |
| `crates/wifi-densepose-mat/src/api/state.rs` (mod tests) | 状态管理单元测试 |
| `crates/wifi-densepose-mat/src/api/error.rs` (mod tests) | 错误处理单元测试 |
| `crates/wifi-densepose-mat/src/api/websocket.rs` (mod tests) | WebSocket 订阅逻辑测试 |
| `crates/wifi-densepose-mat/src/detection/pipeline.rs` (mod tests) | 检测管道单元测试 |

---

## 5. 依赖与外部交互

### 5.1 目标 Crate 依赖

`wifi-densepose-api/Cargo.toml`:
```toml
[package]
name = "wifi-densepose-api"
version.workspace = true
edition.workspace = true
description = "REST API for WiFi-DensePose"
# ...

[dependencies]
# 空列表 - 无实际依赖
```

### 5.2 实际 API 实现依赖（MAT crate）

**核心依赖**:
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

# 其他
chrono = { version = "0.4", features = ["serde"] }
uuid = { version = "1.6", features = ["v4", "serde"] }
tracing = "0.1"
parking_lot = "0.12"
geo = "0.27"
ndarray = "0.15"
rustfft = "6.1"
num-complex = "0.4"
```

### 5.3 外部系统交互

**WebSocket 客户端**:
- 浏览器前端（实时 survivor/alert 仪表盘）
- 移动端救援应用
- 第三方监控系统

**CSI 数据源**:
- ESP32 硬件（通过 `wifi-densepose-hardware` crate）
- Intel 5300 NIC
- 模拟数据（测试场景）

**事件存储**:
- `InMemoryEventStore`（当前实现）
- 可替换为持久化实现（PostgreSQL/SQLite）

---

## 6. 风险、边界与改进建议

### 6.1 架构风险

| 风险 | 严重程度 | 描述 |
|-----|---------|------|
| **Crate 职责错位** | 高 | `wifi-densepose-api` 作为 STUB 存在，实际 API 实现在 `wifi-densepose-mat`，违反单一职责原则 |
| **命名混淆** | 中 | 开发者可能误用 `wifi-densepose-api` crate，期望获得完整 API 功能 |
| **依赖循环风险** | 中 | MAT crate 已包含 API 实现，若未来 `wifi-densepose-api` 尝试引用 MAT 将产生循环依赖 |

### 6.2 技术边界

**当前实现限制**:
1. **内存存储**: `AppState` 使用 `HashMap` + `RwLock`，无持久化
2. **单机部署**: WebSocket 广播基于 `tokio::sync::broadcast`，不支持分布式
3. **无认证**: 所有端点公开访问
4. **无速率限制**: 存在 DoS 风险
5. **ML 可选**: `ml_pipeline` 为 `Option`，未启用时回退到传统信号处理

**性能边界**:
- CSI 缓冲区限制：30 秒数据（`max_samples = 30.0 * sample_rate`）
- 广播通道容量：1024 消息（可配置）
- 事件存储上限：1000 事件（LRU 淘汰 Closed 状态事件）

### 6.3 改进建议

#### 短期（维护性）

1. **文档更新**
   - 在 `wifi-densepose-api/README.md` 中明确标注 STUB 状态
   - 添加指向 `wifi-densepose-mat/src/api/` 的链接
   - 更新 Workspace 架构图，反映实际实现位置

2. **Deprecate 或迁移**
   - 方案 A：删除 `wifi-densepose-api` crate，将功能完全合并到 MAT
   - 方案 B：将 MAT 的 API 模块迁移到 `wifi-densepose-api`，MAT 依赖 API crate
   - 方案 C：重命名 `wifi-densepose-api` 为 `wifi-densepose-api-stub`，避免误用

#### 中期（功能性）

3. **认证与授权**
   ```rust
   // 建议添加 tower-http auth 中间件
   use tower_http::auth::RequireAuthorization;
   
   let app = create_router(state)
       .layer(RequireAuthorization::bearer(&token));
   ```

4. **持久化存储**
   - 实现 `PersistentEventStore` trait
   - 添加 SQLx 依赖，支持 PostgreSQL/SQLite

5. **分布式支持**
   - 使用 Redis Pub/Sub 替代本地 broadcast channel
   - 或引入 NATS/RabbitMQ 作为消息总线

#### 长期（架构性）

6. **API 版本管理**
   - 当前路径 `/api/v1/mat/*` 已预留版本空间
   - 建议提取 `v1` 模块，为未来 `v2` 做准备

7. **OpenAPI 生成**
   - 集成 `utoipa` crate，从代码生成 OpenAPI spec
   - 当前 DTO 注释已使用 OpenAPI 风格 YAML，迁移成本低

8. **GraphQL 支持**
   - 考虑添加 `async-graphql` 端点，支持灵活查询 survivor/alert 数据

### 6.4 代码质量观察

**优点**:
- 完善的错误处理体系，HTTP 状态码映射清晰
- WebSocket 订阅过滤机制设计合理
- DTO 与域模型分离，API 契约稳定
- 集成测试使用确定性信号，可重复验证

**待改进**:
- `handlers.rs` 超过 1000 行，可按资源拆分为子模块
- `dto.rs` 测试覆盖不完整（仅基础反序列化测试）
- 缺少端到端 API 测试（使用 `axum::TestClient`）

---

## 7. 结论

`wifi-densepose-api` crate 当前为 **STUB 状态**，不具备实际功能。完整的 REST API 和 WebSocket 实现位于 `wifi-densepose-mat` crate 中，这是一个架构设计与实现之间的显著偏差。

建议项目维护者：
1. 明确该 crate 的未来定位（废弃、迁移或重新实现）
2. 更新相关文档，避免开发者困惑
3. 若保留，应添加 `#[deprecated]` 属性或明确 STUB 警告

MAT crate 的 API 实现质量较高，具备完整的 CRUD、实时流、错误处理机制，可作为生产系统的基础。

---

*研究完成时间: 2026-04-05*
*研究范围: 代码、配置、测试、架构文档*
