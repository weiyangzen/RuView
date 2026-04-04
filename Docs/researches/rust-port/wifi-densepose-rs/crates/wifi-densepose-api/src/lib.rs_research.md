# WiFi-DensePose API Crate 研究文档

## 文件信息

- **目标文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs`
- **Crate名称**: `wifi-densepose-api`
- **版本**: 0.3.0
- **研究日期**: 2026-04-05
- **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与架构角色

`wifi-densepose-api` crate 在 WiFi-DensePose 项目中扮演**HTTP/WebSocket 服务边界**的角色，是系统对外暴露 REST API 和实时数据流的入口点。根据项目架构文档 ADR-001，该 crate 属于**Streaming Bounded Context**（流式处理有界上下文）。

从 workspace 结构来看：
```
wifi-densepose-rs/
├── crates/
│   ├── wifi-densepose-core/      # 核心类型与 trait
│   ├── wifi-densepose-signal/    # 信号处理
│   ├── wifi-densepose-nn/        # 神经网络推理
│   ├── wifi-densepose-api/       # REST API (当前研究对象)
│   ├── wifi-densepose-mat/       # MAT (Mass Casualty Assessment Tool)
│   └── ...
```

### 1.2 当前实现状态

**关键发现**: 当前 `wifi-densepose-api/src/lib.rs` 仅包含一个占位注释：

```rust
//! WiFi-DensePose REST API (stub)
```

这表明该 crate 目前处于**未实现/占位状态**。

### 1.3 实际 API 实现位置

经过代码依赖分析，**实际的 REST API 实现**位于 `wifi-densepose-mat` crate 中：

- **文件路径**: `crates/wifi-densepose-mat/src/api/`
- **模块结构**:
  - `mod.rs` - API 路由定义与聚合
  - `handlers.rs` - HTTP 请求处理器
  - `dto.rs` - 数据传输对象 (Data Transfer Objects)
  - `state.rs` - 应用状态管理
  - `websocket.rs` - WebSocket 实时流处理
  - `error.rs` - API 错误类型与处理

### 1.4 职责边界

| 层级 | Crate | 职责 |
|------|-------|------|
| API 边界 | `wifi-densepose-api` (stub) | 预留的 REST API 接口定义 |
| 实际实现 | `wifi-densepose-mat` | 完整的 HTTP/WebSocket 服务实现 |
| 业务逻辑 | `wifi-densepose-mat` | 灾难响应、幸存者检测、警报生成 |
| 信号处理 | `wifi-densepose-signal` | CSI 数据处理、生命体征检测 |

---

## 2. 功能点目的

### 2.1 设计目标

根据 Cargo.toml 中的描述和关键词，该 crate 的设计目标包括：

1. **REST API 服务**: 提供 HTTP 接口用于灾难事件管理
2. **WebSocket 实时流**: 支持幸存者检测和警报的实时推送
3. **CSI 数据接入**: 接收 WiFi Channel State Information 数据
4. **与 wifi-densepose-mat 集成**: 为 MAT (Mass Casualty Assessment Tool) 提供 API 层

### 2.2 功能矩阵

| 功能模块 | 目标实现 | 实际实现位置 | 状态 |
|----------|----------|--------------|------|
| 灾难事件 CRUD | REST API | `wifi-densepose-mat/src/api/handlers.rs` | ✅ 已实现 |
| 扫描区域管理 | REST API | `wifi-densepose-mat/src/api/handlers.rs` | ✅ 已实现 |
| 幸存者列表查询 | REST API | `wifi-densepose-mat/src/api/handlers.rs` | ✅ 已实现 |
| 警报管理 | REST API | `wifi-densepose-mat/src/api/handlers.rs` | ✅ 已实现 |
| CSI 数据推送 | REST API | `wifi-densepose-mat/src/api/handlers.rs` | ✅ 已实现 |
| 扫描控制 | REST API | `wifi-densepose-mat/src/api/handlers.rs` | ✅ 已实现 |
| 实时数据流 | WebSocket | `wifi-densepose-mat/src/api/websocket.rs` | ✅ 已实现 |

---

## 3. 具体技术实现

### 3.1 依赖分析

**Cargo.toml 依赖配置**:

```toml
[package]
name = "wifi-densepose-api"
version.workspace = true
edition.workspace = true
description = "REST API for WiFi-DensePose"
keywords = ["wifi", "api", "rest", "densepose", "websocket"]
categories = ["web-programming::http-server", "science"]

[dependencies]
# 当前无具体依赖声明
```

**工作空间依赖** (workspace 级别):
- `axum` - Web 框架 (0.7, features: ["ws", "macros"])
- `tokio` - 异步运行时 (1.35, features: ["full"])
- `serde` - 序列化 (1.0)
- `serde_json` - JSON 处理
- `tower` - 中间件框架
- `tower-http` - HTTP 中间件 (CORS, trace, compression)

### 3.2 实际 API 实现技术细节

#### 3.2.1 路由结构 (`wifi-densepose-mat/src/api/mod.rs`)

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
        // Scan control endpoints (ADR-001: CSI data ingestion + pipeline control)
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

#### 3.2.2 核心数据结构

**DTO (Data Transfer Objects)** 定义于 `dto.rs`:

```rust
// 事件相关
pub struct CreateEventRequest {
    pub event_type: DisasterTypeDto,
    pub latitude: f64,
    pub longitude: f64,
    pub description: String,
    pub estimated_occupancy: Option<u32>,
    pub lead_agency: Option<String>,
}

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

// CSI 数据推送
pub struct PushCsiDataRequest {
    pub amplitudes: Vec<f64>,
    pub phases: Vec<f64>,
    pub sample_rate: Option<f64>,
}

pub struct PushCsiDataResponse {
    pub accepted: bool,
    pub samples_ingested: usize,
    pub buffer_duration_secs: f64,
}

// WebSocket 消息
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

#### 3.2.3 应用状态管理 (`state.rs`)

```rust
pub struct AppState {
    inner: Arc<AppStateInner>,
}

struct AppStateInner {
    events: RwLock<HashMap<Uuid, DisasterEvent>>,
    alerts: RwLock<HashMap<Uuid, AlertWithEventId>>,
    broadcast_tx: broadcast::Sender<WebSocketMessage>,
    config: ApiConfig,
    detection_pipeline: Arc<DetectionPipeline>,
    event_store: Arc<dyn EventStore>,
    scanning: std::sync::atomic::AtomicBool,
}
```

#### 3.2.4 WebSocket 协议实现

**连接处理流程** (`websocket.rs`):

1. **连接建立**: `ws_handler` 处理 WebSocket 升级
2. **订阅管理**: 支持按事件 ID 订阅或订阅全部
3. **消息广播**: 使用 `tokio::sync::broadcast` 实现多播
4. **心跳机制**: 30 秒间隔 Ping/Pong
5. **消息过滤**: 根据订阅状态过滤事件

**客户端命令**:
```rust
pub enum WebSocketRequest {
    Subscribe { event_id: Uuid },
    Unsubscribe { event_id: Uuid },
    SubscribeAll,
    GetState { event_id: Uuid },
}
```

### 3.3 检测流水线集成

**CSI 数据处理流程**:

```
HTTP POST /api/v1/mat/scan/csi
    ↓
handlers::push_csi_data()
    ↓
DetectionPipeline::add_data()
    ↓
CsiDataBuffer (30秒滑动窗口)
    ↓
process_zone() -> 呼吸/心跳/运动检测
    ↓
EnsembleClassifier -> 分类结果
    ↓
EventStore 记录 / WebSocket 广播
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前 crate (wifi-densepose-api)

| 文件 | 行数 | 内容 |
|------|------|------|
| `src/lib.rs` | 1 | 占位注释 |
| `Cargo.toml` | 14 | 包配置，无实际依赖 |

### 4.2 实际实现 (wifi-densepose-mat)

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/api/mod.rs` | 85 | 路由定义、模块导出 |
| `src/api/handlers.rs` | 1077 | HTTP 处理器实现 |
| `src/api/dto.rs` | 1000+ | 数据传输对象定义 |
| `src/api/state.rs` | 291 | 应用状态、存储、广播 |
| `src/api/websocket.rs` | 330 | WebSocket 处理 |
| `src/api/error.rs` | 276 | 错误类型与响应 |

### 4.3 调用链分析

**API 请求处理链**:

```
axum::Router
    → handlers::list_events()
        → AppState::list_events()
            → RwLock<HashMap<Uuid, DisasterEvent>>::read()
        → event_to_response() (DTO 转换)
    → Json<EventListResponse>

axum::Router
    → handlers::push_csi_data()
        → 验证 (amplitudes/phases 长度匹配)
        → AppState::detection_pipeline()
            → DetectionPipeline::add_data()
        → Json<PushCsiDataResponse>

axum::Router
    → websocket::ws_handler()
        → handle_socket()
            → broadcast::channel 订阅
            → 消息转发任务 (tokio::spawn)
            → 客户端命令处理
```

### 4.4 下游依赖

**被调用方** (通过 `wifi-densepose-mat`):
- `wifi-densepose-signal` - CSI 信号处理
- `wifi-densepose-core` - 核心类型定义
- `wifi-densepose-nn` - 神经网络推理

---

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
wifi-densepose-api (stub)
    │ (预留接口)
    ▼
wifi-densepose-mat (实际实现)
    ├── wifi-densepose-core
    ├── wifi-densepose-signal
    ├── wifi-densepose-nn
    └── wifi-densepose-ruvector (optional)
```

### 5.2 外部系统交互

| 交互方 | 协议 | 用途 |
|--------|------|------|
| 客户端/前端 | HTTP/REST | 灾难事件管理、查询 |
| 客户端/前端 | WebSocket | 实时幸存者/警报流 |
| ESP32 硬件 | UDP/QUIC | CSI 数据接收 (通过 sensing-server) |
| 数据库 | SQL | 事件持久化 (通过 EventStore trait) |

### 5.3 配置依赖

**从 `wifi-densepose-desktop` 的 server 命令分析**:

```rust
pub struct ServerConfig {
    pub http_port: Option<u16>,      // 默认 8080
    pub ws_port: Option<u16>,        // 默认 8765
    pub udp_port: Option<u16>,       // 默认 5005
    pub log_level: Option<String>,
    pub bind_address: Option<String>,
    pub server_path: Option<String>,
    pub source: Option<String>,      // "auto", "wifi", "esp32", "simulate"
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 架构层面

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| 职责错位 | 中 | `wifi-densepose-api` 为 stub，实际实现在 `wifi-densepose-mat`，造成概念混淆 |
| 循环依赖风险 | 低 | MAT 模块同时包含业务逻辑和 API 层，可能难以拆分 |
| 内存存储限制 | 中 | `AppState` 使用 `HashMap` + `RwLock`，无持久化，重启数据丢失 |

#### 6.1.2 实现层面

**代码片段分析** (`state.rs`):
```rust
// 容量限制逻辑 - 可能丢弃活跃事件
if events.len() >= self.inner.config.max_events {
    let oldest_closed = events
        .iter()
        .filter(|(_, e)| matches!(e.status(), crate::EventStatus::Closed))
        .min_by_key(|(_, e)| e.start_time())
        .map(|(id, _)| *id);
    
    if let Some(old_id) = oldest_closed {
        events.remove(&old_id);
    }
}
```

**问题**:
- 如果没有 Closed 状态的事件，新事件无法存储
- 无告警机制，静默丢弃

**代码片段分析** (`handlers.rs`):
```rust
// 分页实现 - 全量加载后过滤
let all_events = state.list_events();
let filtered: Vec<_> = all_events.into_iter().filter(...).collect();
```

**问题**:
- 大数据量时性能问题 (O(n) 过滤)
- 无数据库索引支持

### 6.2 边界条件

| 边界 | 当前限制 | 触发行为 |
|------|----------|----------|
| 最大事件数 | 1000 (ApiConfig::max_events) | 尝试移除最老的 Closed 事件，失败则静默忽略 |
| 每事件最大幸存者 | 10000 | 未明确限制，可能内存溢出 |
| 广播通道容量 | 1024 | 慢客户端消息丢失 (Lagged) |
| CSI 缓冲区 | 30秒数据 | 自动滑动窗口，旧数据丢弃 |
| 单次 CSI 推送 | 无限制 | 可能内存暴涨 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **合并或重命名 crate**
   - 方案 A: 将 `wifi-densepose-mat/src/api/` 迁移到 `wifi-densepose-api`
   - 方案 B: 删除 `wifi-densepose-api`，将功能明确归属于 `wifi-densepose-mat`

2. **添加持久化存储**
   ```rust
   // 建议: 使用 sqlx 实现 EventStore
   pub struct SqliteEventStore {
       pool: sqlx::SqlitePool,
   }
   ```

3. **分页优化**
   ```rust
   // 建议: 使用游标分页替代偏移分页
   pub struct ListEventsQuery {
       pub cursor: Option<Uuid>,
       pub limit: usize,
   }
   ```

#### 6.3.2 中期改进

1. **API 版本管理**
   - 当前路径: `/api/v1/mat/...`
   - 建议添加版本协商机制 (header-based)

2. **认证授权**
   - 当前: 无认证
   - 建议: JWT token + Role-based access control (救援团队、管理员)

3. **限流与背压**
   ```rust
   // 建议: 使用 tower::limit::RateLimitLayer
   let rate_limited = ServiceBuilder::new()
       .layer(RateLimitLayer::new(100, Duration::from_secs(60)))
       .service(router);
   ```

#### 6.3.3 长期架构

1. **服务拆分**
   ```
   api-gateway/           # 独立网关
   ├── auth-service/      # 认证服务
   ├── mat-api/           # 灾难响应 API
   ├── sensing-server/    # CSI 数据接收 (已存在)
   └── websocket-hub/     # 实时消息中心
   ```

2. **事件溯源增强**
   - 当前: `InMemoryEventStore`
   - 目标: 持久化事件流 (Kafka/RabbitMQ)，支持重放

### 6.4 测试覆盖分析

**现有测试** (`integration_adr001.rs`):
- ✅ 检测流水线接受确定性数据
- ✅ 集成分类器分类逻辑
- ✅ 事件存储追加与查询
- ✅ CSI 数据推送验证

**缺失测试**:
- ❌ WebSocket 并发连接测试
- ❌ API 端点压力测试
- ❌ 内存溢出边界测试
- ❌ 网络分区恢复测试

---

## 7. 附录

### 7.1 相关 ADR 文档

- ADR-001: Workspace Structure - 定义 crate 组织结构
- ADR-040: WASM Edge Crate - 说明 `wifi-densepose-wasm-edge` 排除在 workspace 外的原因

### 7.2 关键 trait 定义

```rust
// EventStore trait (domain/events.rs)
pub trait EventStore: Send + Sync {
    fn append(&self, event: DomainEvent) -> Result<(), EventStoreError>;
    fn all(&self) -> Result<Vec<DomainEvent>, EventStoreError>;
    fn events_by_type(&self, event_type: &str) -> Result<Vec<DomainEvent>, EventStoreError>;
    fn events_since(&self, timestamp: DateTime<Utc>) -> Result<Vec<DomainEvent>, EventStoreError>;
}
```

### 7.3 性能基准

根据 `detection_bench.rs`:
- 呼吸检测: ~50μs/sample
- 心跳检测: ~120μs/sample (启用时)
- 运动分类: ~30μs/sample

---

## 8. 总结

`wifi-densepose-api` crate 当前为**占位实现**，实际的 REST API 和 WebSocket 功能完整实现在 `wifi-densepose-mat` crate 中。该架构决策可能是为了快速迭代 MAT 功能，但长期来看存在以下问题：

1. **命名混淆**: 开发者可能误以为 API 功能在 `wifi-densepose-api`
2. **职责混合**: MAT 同时包含业务逻辑和 API 层
3. **复用限制**: 其他 crate 无法独立使用 API 功能

**建议优先级**:
1. 🔴 高: 明确 crate 职责，合并或重命名
2. 🟡 中: 添加持久化存储，解决内存限制
3. 🟢 低: 服务拆分，独立部署
