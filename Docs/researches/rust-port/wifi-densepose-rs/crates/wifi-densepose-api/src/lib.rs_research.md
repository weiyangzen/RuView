# wifi-densepose-api/src/lib.rs 深度研究文档

**研究执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  
**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs`  
**文档状态**: 实质研究完成

---

## 1. 场景与职责

### 1.1 定位与角色

`wifi-densepose-api` crate 是 WiFi-DensePose 项目的 **REST API 占位模块（Stub）**。根据代码分析，该 crate 目前处于**未实现状态**，仅包含一个文档注释占位符：

```rust
//! WiFi-DensePose REST API (stub)
```

### 1.2 架构位置

在整体项目架构中，该 crate 位于服务边界层：

```
┌─────────────────────────────────────────────────────────────────┐
│                     WiFi-DensePose 架构                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   Desktop   │  │    CLI      │  │    Sensing Server       │ │
│  │   (Tauri)   │  │             │  │                         │ │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘ │
│         │                │                      │               │
│         └────────────────┼──────────────────────┘               │
│                          │                                      │
│              ┌───────────▼────────────┐                         │
│              │  wifi-densepose-api    │  ← 本研究目标 (Stub)    │
│              │  (REST/WebSocket API)  │                         │
│              └───────────┬────────────┘                         │
│                          │                                      │
│         ┌────────────────┼────────────────┐                     │
│         │                │                │                     │
│  ┌──────▼──────┐ ┌──────▼──────┐ ┌───────▼──────┐              │
│  │     MAT     │ │   Signal    │ │      NN      │              │
│  │   (MAT)     │ │  Processing │ │  Inference   │              │
│  └─────────────┘ └─────────────┘ └──────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 设计意图

根据 README.md 和项目架构文档，该 crate 的设计意图是：

1. **HTTP 服务边界**: 提供基于 Axum 的 REST API 和 WebSocket 服务
2. **实时数据流**: WebSocket 端点用于实时姿态估计广播
3. **CSI 数据接收**: 接收原始 CSI 帧数据
4. **扫描区域管理**: CRUD 操作管理扫描区域

---

## 2. 功能点目的

### 2.1 计划功能（根据 README）

| 功能类别 | 具体功能 | 状态 |
|---------|---------|------|
| REST API | 健康检查端点 (`/api/v1/health`) | 未实现 |
| REST API | 姿态估计查询 (`/api/v1/poses`) | 未实现 |
| REST API | CSI 数据接收 (`/api/v1/csi`) | 未实现 |
| REST API | 扫描区域管理 (`/api/v1/zones`) | 未实现 |
| WebSocket | 实时姿态流 (`/ws/poses`) | 未实现 |
| WebSocket | 实时生命体征流 (`/ws/vitals`) | 未实现 |
| 中间件 | Token 认证 | 未实现 |
| 中间件 | 速率限制 | 未实现 |
| 中间件 | CORS 支持 | 未实现 |
| 文档 | OpenAPI 规范生成 | 未实现 |

### 2.2 实际功能实现

当前 `lib.rs` **仅包含**:
- 模块级文档注释: `//! WiFi-DensePose REST API (stub)`
- 无实际代码实现
- 无导出类型或函数

---

## 3. 具体技术实现

### 3.1 当前实现状态

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs
//! WiFi-DensePose REST API (stub)
```

**代码统计**:
- 总行数: 1 行
- 实现代码: 0 行
- 文档行: 1 行

### 3.2 依赖配置 (Cargo.toml)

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
# 当前无依赖项
```

**关键观察**: 
- 依赖项列表为空 `[dependencies]`
- 未声明 Axum、Tokio 等 Web 框架依赖
- 未声明任何内部 crate 依赖

### 3.3 计划技术栈（根据 README）

| 组件 | 计划使用 | 用途 |
|------|---------|------|
| axum | Web 框架 | REST API 和 WebSocket 路由 |
| tower | 中间件 | 认证、速率限制、CORS |
| tokio | 异步运行时 | 异步 I/O |
| utoipa | OpenAPI | API 文档生成 |

---

## 4. 关键代码路径与文件引用

### 4.1 本 Crate 文件结构

```
wifi-densepose-api/
├── Cargo.toml          # 包配置（无依赖）
├── README.md           # 功能规划文档
└── src/
    └── lib.rs          # 仅包含占位注释 (1行)
```

### 4.2 相关代码路径

由于本 crate 为 Stub，实际 API 功能分散在其他 crate 中实现：

#### 4.2.1 MAT Crate 中的完整 API 实现

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/mod.rs`

该文件实现了完整的 REST API 和 WebSocket 接口：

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
        // Scan control endpoints
        .route("/api/v1/mat/scan/csi", post(handlers::push_csi_data))
        .route("/api/v1/mat/scan/control", post(handlers::scan_control))
        .route("/api/v1/mat/scan/status", get(handlers::pipeline_status))
        // WebSocket endpoint
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

**API 端点详细说明**:

| 方法 | 路径 | 处理器 | 功能 |
|------|------|--------|------|
| GET | `/api/v1/mat/events` | `list_events` | 列出所有灾难事件 |
| POST | `/api/v1/mat/events` | `create_event` | 创建新灾难事件 |
| GET | `/api/v1/mat/events/:event_id` | `get_event` | 获取事件详情 |
| GET | `/api/v1/mat/events/:event_id/zones` | `list_zones` | 列出事件区域 |
| POST | `/api/v1/mat/events/:event_id/zones` | `add_zone` | 添加扫描区域 |
| GET | `/api/v1/mat/events/:event_id/survivors` | `list_survivors` | 列出幸存者 |
| GET | `/api/v1/mat/events/:event_id/alerts` | `list_alerts` | 列出警报 |
| POST | `/api/v1/mat/alerts/:alert_id/acknowledge` | `acknowledge_alert` | 确认警报 |
| POST | `/api/v1/mat/scan/csi` | `push_csi_data` | 推送 CSI 数据 |
| POST | `/api/v1/mat/scan/control` | `scan_control` | 扫描控制 |
| GET | `/api/v1/mat/scan/status` | `pipeline_status` | 获取管道状态 |
| WS | `/ws/mat/stream` | `ws_handler` | WebSocket 实时流 |

#### 4.2.2 API 处理器实现

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/handlers.rs`

关键处理器功能：

1. **CSI 数据接收** (`push_csi_data`):
```rust
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 验证振幅和相位数组长度
    if request.amplitudes.len() != request.phases.len() {
        return Err(ApiError::validation(...));
    }
    // 推送到检测管道
    pipeline.add_data(&request.amplitudes, &request.phases);
    ...
}
```

2. **扫描控制** (`scan_control`):
```rust
pub async fn scan_control(
    State(state): State<AppState>,
    Json(request): Json<ScanControlRequest>,
) -> ApiResult<Json<ScanControlResponse>> {
    match request.action {
        ScanAction::Start => { state.set_scanning(true); ... }
        ScanAction::Stop => { state.set_scanning(false); ... }
        ScanAction::Pause => { state.set_scanning(false); ... }
        ScanAction::Resume => { state.set_scanning(true); ... }
        ScanAction::ClearBuffer => { ... }
    }
}
```

#### 4.2.3 WebSocket 实现

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/websocket.rs`

WebSocket 消息类型：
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

#### 4.2.4 DTO 定义

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/dto.rs`

关键 DTO 类型：
- `CreateEventRequest` / `EventResponse`: 事件管理
- `CreateZoneRequest` / `ZoneResponse`: 区域管理
- `SurvivorResponse`: 幸存者信息
- `AlertResponse`: 警报信息
- `PushCsiDataRequest`: CSI 数据推送
- `ScanControlRequest` / `ScanControlResponse`: 扫描控制
- `WebSocketMessage`: WebSocket 消息

#### 4.2.5 应用状态管理

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/state.rs`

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
    scanning: AtomicBool,
}
```

### 4.3 Desktop 应用中的服务器管理

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/server.rs`

Desktop 应用通过 Tauri 命令管理 sensing-server：

```rust
#[tauri::command]
pub async fn start_server(
    app: AppHandle,
    config: ServerConfig,
    state: State<'_, AppState>,
) -> Result<ServerStartResult, String> { ... }

#[tauri::command]
pub async fn stop_server(state: State<'_, AppState>) -> Result<(), String> { ... }

#[tauri::command]
pub async fn server_status(state: State<'_, AppState>) -> Result<ServerStatusResponse, String> { ... }
```

---

## 5. 依赖与外部交互

### 5.1 本 Crate 依赖

当前 `wifi-densepose-api` **无任何依赖**。

### 5.2 实际 API 实现的依赖 (MAT Crate)

**运行时依赖**:

| Crate | 用途 | 版本 |
|-------|------|------|
| axum | Web 框架 | 0.7 |
| tokio | 异步运行时 | 1.35 |
| futures-util | 异步工具 | 0.3 |
| serde | 序列化 | 1.0 |
| chrono | 时间处理 | 0.4 |
| uuid | UUID 生成 | 1.6 |
| parking_lot | 同步原语 | 0.12 |
| geo | 地理计算 | 0.27 |
| tracing | 日志追踪 | 0.1 |

**内部依赖**:

| Crate | 用途 |
|-------|------|
| wifi-densepose-core | 共享类型和 trait |
| wifi-densepose-signal | CSI 信号处理 |
| wifi-densepose-nn | 神经网络推理 |

### 5.3 调用方分析

**谁依赖 wifi-densepose-api?**

通过代码搜索，发现以下引用：

1. **Workspace 声明** (`Cargo.toml`): 作为 workspace member
2. **文档引用**: 多个 README.md 提到该 crate
3. **无实际代码依赖**: 没有其他 crate 实际导入 `wifi-densepose-api`

**实际 API 使用方**:

| 调用方 | 使用方式 | 说明 |
|--------|---------|------|
| wifi-densepose-mat | 自身实现 API | 不依赖本 crate |
| wifi-densepose-desktop | 启动 sensing-server | 通过进程管理 |
| wifi-densepose-sensing-server | 独立二进制 | 提供 HTTP 服务 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 架构风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| 重复实现 | 高 | MAT crate 已实现完整 API，本 crate 为冗余占位 |
| 命名混淆 | 中 | crate 名称暗示 API 实现，实际为空 |
| 维护负担 | 中 | 需要保持两个 API 相关 crate 的同步 |

#### 6.1.2 技术风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| 空 crate 发布 | 低 | 发布到 crates.io 会包含无功能代码 |
| 编译警告 | 低 | 空 lib 可能触发 dead_code 警告 |

### 6.2 边界情况

#### 6.2.1 当前边界

- **零功能边界**: crate 完全无实现
- **零依赖边界**: 不依赖任何其他 crate
- **零导出边界**: 不导出任何类型或函数

#### 6.2.2 计划功能边界（根据 README）

```rust
// 计划中的 API 边界（未实现）
let server = Server::builder()
    .bind("0.0.0.0:3000")
    .with_websocket("/ws/poses")
    .build()
    .await?;
```

### 6.3 改进建议

#### 6.3.1 短期建议（立即执行）

1. **合并或删除**:
   ```
   建议: 删除 wifi-densepose-api crate，将功能完全迁移到 wifi-densepose-mat
   理由: MAT crate 已实现更完整的 API 功能
   ```

2. **重命名**:
   ```
   建议: 如果保留，重命名为 wifi-densepose-api-stub 或类似名称
   理由: 避免与 mat/api 模块的功能混淆
   ```

3. **添加弃用警告**:
   ```rust
   //! WiFi-DensePose REST API (stub)
   //! 
   //! ⚠️ DEPRECATED: This crate is a placeholder. 
   //! Please use `wifi-densepose-mat::api` for actual API functionality.
   ```

#### 6.3.2 中期建议（架构重构）

1. **API 统一**:
   - 将 MAT crate 的 API 模块提取到本 crate
   - 定义清晰的 crate 边界：
     - `wifi-densepose-api`: HTTP/WebSocket 协议层
     - `wifi-densepose-mat`: 业务逻辑层

2. **依赖注入**:
   ```rust
   // 建议的 API crate 设计
   pub trait MatService {
       async fn list_events(&self) -> Result<Vec<Event>, Error>;
       async fn push_csi(&self, data: CsiData) -> Result<(), Error>;
   }
   
   pub struct ApiServer<S: MatService> {
       service: S,
   }
   ```

#### 6.3.3 长期建议（功能完善）

1. **实现计划功能**:
   - REST 端点: `/health`, `/poses`, `/csi`, `/zones`
   - WebSocket: `/ws/poses`, `/ws/vitals`
   - 中间件: 认证、速率限制、CORS

2. **OpenAPI 集成**:
   ```rust
   use utoipa::OpenApi;
   
   #[derive(OpenApi)]
   #[openapi(paths(list_events, push_csi))]
   struct ApiDoc;
   ```

3. **测试覆盖**:
   - 单元测试
   - 集成测试
   - API 契约测试

### 6.4 决策矩阵

| 方案 | 工作量 | 风险 | 收益 | 推荐度 |
|------|--------|------|------|--------|
| 删除 crate | 低 | 低 | 中 | ⭐⭐⭐⭐⭐ |
| 重命名 | 低 | 低 | 低 | ⭐⭐⭐ |
| 提取 MAT API | 高 | 中 | 高 | ⭐⭐⭐⭐ |
| 重新实现 | 很高 | 高 | 中 | ⭐⭐ |

---

## 7. 附录

### 7.1 相关 ADR

- **ADR-001**: Workspace Structure - 定义 crate 组织结构
- **ADR-040**: WASM Edge - 排除 wasm32 目标的 crate

### 7.2 相关文件索引

| 文件路径 | 说明 |
|---------|------|
| `crates/wifi-densepose-api/src/lib.rs` | 本研究目标 (Stub) |
| `crates/wifi-densepose-api/Cargo.toml` | 包配置 |
| `crates/wifi-densepose-api/README.md` | 功能规划 |
| `crates/wifi-densepose-mat/src/api/mod.rs` | 实际 API 实现 |
| `crates/wifi-densepose-mat/src/api/handlers.rs` | HTTP 处理器 |
| `crates/wifi-densepose-mat/src/api/websocket.rs` | WebSocket 实现 |
| `crates/wifi-densepose-mat/src/api/dto.rs` | 数据传输对象 |
| `crates/wifi-densepose-mat/src/api/state.rs` | 应用状态管理 |
| `crates/wifi-densepose-desktop/src/commands/server.rs` | 服务器管理 |

### 7.3 测试覆盖

当前 `wifi-densepose-api` crate:
- 单元测试: 0
- 集成测试: 0
- 文档测试: 0

实际 API 实现 (MAT crate):
- 单元测试: 覆盖 dto, state, error 模块
- 集成测试: `tests/integration_adr001.rs`

---

**研究结论**: `wifi-densepose-api` 是一个占位 crate，实际 API 功能已在 `wifi-densepose-mat` crate 中完整实现。建议进行架构清理，合并或删除该 crate 以避免维护负担和命名混淆。
