# wifi-densepose-api Cargo.toml 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/Cargo.toml`  
**研究范围**: 代码、配置、依赖关系、调用方、被调用方、测试、脚本  
**执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与上下文

`wifi-densepose-api` crate 是 WiFi-DensePose Rust 移植项目的 **REST API 层组件**，位于 workspace 架构中的 `crates/wifi-densepose-api/` 目录。

**Workspace 架构中的位置**:
```
wifi-densepose-rs/
├── Cargo.toml (workspace root)
└── crates/
    ├── wifi-densepose-api/          <-- 研究目标 (STUB)
    ├── wifi-densepose-mat/          <-- 实际 API 实现
    ├── wifi-densepose-sensing-server/ <-- 另一个 HTTP server
    ├── wifi-densepose-core/
    ├── wifi-densepose-signal/
    ├── wifi-densepose-nn/
    └── ...
```

### 1.2 当前状态分析

**关键发现**: `wifi-densepose-api` crate 目前是一个 **STUB（占位符）** 实现：

- `Cargo.toml` 仅包含 `[package]` 元数据，**无 `[dependencies]` 内容**
- `src/lib.rs` 仅有一行文档注释：`//! WiFi-DensePose REST API (stub)`
- 无实际代码实现

**实际 API 功能由 `wifi-densepose-mat` crate 提供**:
- `wifi-densepose-mat` 包含完整的 REST API 实现 (`src/api/` 模块)
- 提供 WebSocket 实时流、HTTP endpoints、DTOs、错误处理

### 1.3 设计意图

根据代码结构分析，`wifi-densepose-api` 的设计意图可能是：

1. **未来独立 API 服务**: 将 API 层从 `wifi-densepose-mat` 中分离出来
2. **接口契约定义**: 作为纯接口 crate，供其他组件依赖
3. **模块化演进**: 遵循 workspace 架构的渐进式拆分策略

---

## 2. 功能点目的

### 2.1 声明式功能

根据 `Cargo.toml` 中的元数据：

| 元数据字段 | 值 | 目的 |
|-----------|-----|------|
| `name` | `wifi-densepose-api` | crate 标识符 |
| `description` | `REST API for WiFi-DensePose` | 声明提供 REST API 功能 |
| `keywords` | `wifi`, `api`, `rest`, `densepose`, `websocket` | 标记支持 WebSocket 和 REST |
| `categories` | `web-programming::http-server`, `science` | 分类为 Web 服务器和科学计算 |

### 2.2 与 wifi-densepose-mat 的功能对比

| 功能维度 | wifi-densepose-api (STUB) | wifi-densepose-mat (实际实现) |
|---------|---------------------------|------------------------------|
| REST API | ❌ 未实现 | ✅ 完整实现 (Axum) |
| WebSocket | ❌ 未实现 | ✅ 实时流支持 |
| HTTP Endpoints | ❌ 无 | ✅ 15+ endpoints |
| DTOs/序列化 | ❌ 无 | ✅ 完整 DTO 体系 |
| 错误处理 | ❌ 无 | ✅ ApiError 类型 |
| 状态管理 | ❌ 无 | ✅ AppState |

### 2.3 实际 API 功能清单 (由 mat crate 提供)

参考 `wifi-densepose-mat/src/api/mod.rs`：

**Events 端点**:
- `GET /api/v1/mat/events` - 列出所有灾难事件
- `POST /api/v1/mat/events` - 创建新事件
- `GET /api/v1/mat/events/{id}` - 获取事件详情

**Zones 端点**:
- `GET /api/v1/mat/events/{id}/zones` - 列出区域
- `POST /api/v1/mat/events/{id}/zones` - 添加扫描区域

**Survivors 端点**:
- `GET /api/v1/mat/events/{id}/survivors` - 列出幸存者

**Alerts 端点**:
- `GET /api/v1/mat/events/{id}/alerts` - 列出警报
- `POST /api/v1/mat/alerts/{id}/acknowledge` - 确认警报

**Scan Control 端点**:
- `POST /api/v1/mat/scan/csi` - 推送 CSI 数据
- `POST /api/v1/mat/scan/control` - 扫描控制 (start/stop/pause/resume)
- `GET /api/v1/mat/scan/status` - 获取管道状态

**WebSocket**:
- `WS /ws/mat/stream` - 实时幸存者/警报流

---

## 3. 具体技术实现

### 3.1 Cargo.toml 结构分析

```toml
[package]
name = "wifi-densepose-api"
version.workspace = true      # 继承 workspace: 0.3.0
edition.workspace = true      # 继承 workspace: 2021
description = "REST API for WiFi-DensePose"
license.workspace = true      # 继承: MIT OR Apache-2.0
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true   # 继承: https://github.com/ruvnet/wifi-densepose
documentation.workspace = true
keywords = ["wifi", "api", "rest", "densepose", "websocket"]
categories = ["web-programming::http-server", "science"]
readme = "README.md"

[dependencies]
# <-- 空，无依赖声明
```

### 3.2 Workspace 继承机制

**关键配置继承自 workspace root** (`rust-port/wifi-densepose-rs/Cargo.toml`):

```toml
[workspace.package]
version = "0.3.0"
edition = "2021"
license = "MIT OR Apache-2.0"
repository = "https://github.com/ruvnet/wifi-densepose"
documentation = "https://docs.rs/wifi-densepose"
```

**潜在依赖引用** (workspace 中已定义，可供 api crate 使用):

| 依赖 | 版本 | 用途 |
|------|------|------|
| `axum` | 0.7 | Web 框架 (ws, macros) |
| `tokio` | 1.35 | 异步运行时 |
| `serde` | 1.0 | 序列化 |
| `serde_json` | 1.0 | JSON 处理 |
| `tower` | 0.4 | 中间件 |
| `tower-http` | 0.5 | CORS, trace, compression |
| `hyper` | 1.1 | HTTP 底层 |
| `sqlx` | 0.7 | 数据库 (postgres, sqlite) |
| `redis` | 0.24 | 缓存 |

### 3.3 实际 API 实现技术 (mat crate)

**Web 框架栈**:
```rust
// Axum-based REST API
use axum::{
    Router,
    routing::{get, post},
    extract::{Path, Query, State},
    http::StatusCode,
    Json,
};
```

**核心数据结构** (DTOs):
```rust
// Event DTOs
pub struct EventResponse { id: Uuid, event_type: DisasterTypeDto, ... }
pub struct CreateEventRequest { event_type: DisasterTypeDto, latitude: f64, ... }

// Zone DTOs  
pub struct ZoneResponse { id: Uuid, bounds: ZoneBoundsDto, ... }
pub enum ZoneBoundsDto { Rectangle { ... }, Circle { ... }, Polygon { ... } }

// WebSocket Messages
pub enum WebSocketMessage {
    SurvivorDetected { event_id: Uuid, survivor: SurvivorResponse },
    AlertCreated { event_id: Uuid, alert: AlertResponse },
    ...
}
```

**状态管理**:
```rust
pub struct AppState {
    inner: Arc<AppStateInner>,
}

struct AppStateInner {
    events: RwLock<HashMap<Uuid, DisasterEvent>>,
    alerts: RwLock<HashMap<Uuid, AlertWithEventId>>,
    broadcast_tx: broadcast::Sender<WebSocketMessage>,
    detection_pipeline: Arc<DetectionPipeline>,
    event_store: Arc<dyn EventStore>,
    scanning: AtomicBool,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 目标 crate 文件结构

```
crates/wifi-densepose-api/
├── Cargo.toml          # 研究目标 (STUB 配置)
├── README.md           # 文档
└── src/
    └── lib.rs          # 仅一行 stub 注释
```

### 4.2 实际 API 实现路径 (mat crate)

```
crates/wifi-densepose-mat/src/api/
├── mod.rs              # API 模块入口，create_router()
├── handlers.rs         # HTTP 请求处理器 (1000+ lines)
├── dto.rs              # 数据传输对象 (1000+ lines)
├── error.rs            # ApiError 类型 (276 lines)
├── state.rs            # AppState 状态管理 (291 lines)
└── websocket.rs        # WebSocket 处理器 (330 lines)
```

### 4.3 关键代码引用

**Router 定义** (`mat/src/api/mod.rs:64-85`):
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

**错误处理** (`mat/src/api/error.rs`):
```rust
#[derive(Debug, Error)]
pub enum ApiError {
    NotFound { resource_type: String, id: String },
    BadRequest { message: String, source: Option<...> },
    ValidationError { message: String, field: Option<String> },
    Conflict { message: String },
    InvalidState { message: String, current_state: String },
    Internal { message: String, source: Option<...> },
    ServiceUnavailable { message: String },
    Domain(#[from] crate::MatError),
}
```

### 4.4 相关 crate 依赖图

```
wifi-densepose-api (STUB)
└── (无依赖，无实现)

wifi-densepose-mat (实际 API 实现)
├── wifi-densepose-core
├── wifi-densepose-signal
├── wifi-densepose-nn
├── axum (web 框架)
├── tokio (异步运行时)
├── serde (序列化)
├── chrono (时间处理)
├── uuid (标识符)
├── geo (地理计算)
└── parking_lot (并发)

wifi-densepose-sensing-server (另一个 HTTP 服务)
├── wifi-densepose-wifiscan
├── wifi-densepose-signal
├── axum
└── tokio
```

---

## 5. 依赖与外部交互

### 5.1 目标 crate 依赖状态

**当前状态**: `wifi-densepose-api` 的 `[dependencies]` 为空

**预期依赖** (基于 mat crate 的实现):

| 依赖 | 版本 | 用途 | 当前状态 |
|------|------|------|---------|
| `axum` | 0.7 | Web 框架 | ❌ 未声明 |
| `tokio` | 1.35 | 异步运行时 | ❌ 未声明 |
| `serde` | 1.0 | 序列化 | ❌ 未声明 |
| `serde_json` | 1.0 | JSON 处理 | ❌ 未声明 |
| `tower-http` | 0.5 | HTTP 中间件 | ❌ 未声明 |
| `chrono` | 0.4 | 时间处理 | ❌ 未声明 |
| `uuid` | 1.6 | UUID 生成 | ❌ 未声明 |
| `thiserror` | 1.0 | 错误定义 | ❌ 未声明 |
| `anyhow` | 1.0 | 错误处理 | ❌ 未声明 |
| `tracing` | 0.1 | 日志追踪 | ❌ 未声明 |

### 5.2 内部 crate 依赖关系

**Workspace 成员依赖** (在 workspace root 中定义):

```toml
[workspace.dependencies]
wifi-densepose-api = { version = "0.3.0", path = "crates/wifi-densepose-api" }
wifi-densepose-mat = { version = "0.3.0", path = "crates/wifi-densepose-mat" }
wifi-densepose-core = { version = "0.3.0", path = "crates/wifi-densepose-core" }
...
```

**调用方分析**:
- 目前无 crate 直接依赖 `wifi-densepose-api`
- `wifi-densepose-cli` 依赖 `wifi-densepose-mat` 而非 api crate
- `wifi-densepose-desktop` 使用 Tauri，不直接依赖 api crate

### 5.3 外部服务交互

**实际 API 实现 (mat crate) 的外部交互**:

1. **CSI 数据接收**: 通过 `POST /api/v1/mat/scan/csi` 接收硬件 CSI 数据
2. **检测管道**: 与 `DetectionPipeline` 交互进行生命体征检测
3. **事件存储**: 通过 `EventStore` trait 持久化领域事件
4. **实时推送**: WebSocket 向客户端推送幸存者/警报更新

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 问题 | 影响 |
|---------|------|------|
| 🔴 **高** | STUB 实现与声明功能不符 | 用户/开发者混淆，期望落差 |
| 🔴 **高** | 功能重复：mat crate 已实现完整 API | 架构冗余，维护成本 |
| 🟡 **中** | 无依赖声明导致无法独立构建 | 无法作为独立 crate 使用 |
| 🟡 **中** | 版本号继承但无实际代码 | 语义化版本混乱 |
| 🟢 **低** | README.md 可能包含过时信息 | 文档不一致 |

### 6.2 架构边界问题

**当前架构**:
```
┌─────────────────────────────────────┐
│      wifi-densepose-mat             │
│  ┌─────────────────────────────┐    │
│  │  Domain Logic (DisasterEvent)│   │
│  ├─────────────────────────────┤    │
│  │  Detection Pipeline          │   │
│  ├─────────────────────────────┤    │
│  │  REST API (axum)    <-- 实际实现 │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
         
┌─────────────────────────────────────┐
│    wifi-densepose-api (STUB)        │
│         <-- 空实现                  │
└─────────────────────────────────────┘
```

**问题**: 职责边界不清晰，两个 crate 都声称提供 API 功能。

### 6.3 改进建议

#### 方案 A: 删除 STUB crate (推荐)

**理由**:
- `wifi-densepose-mat` 已提供完整 API 实现
- 删除可减少维护负担
- 避免用户混淆

**操作**:
1. 删除 `crates/wifi-densepose-api/` 目录
2. 从 workspace `members` 中移除
3. 更新相关文档

#### 方案 B: 提取 API 到独立 crate

**实施步骤**:

1. **迁移代码** 从 mat crate:
```bash
# 移动 API 模块
mv crates/wifi-densepose-mat/src/api/* crates/wifi-densepose-api/src/
```

2. **更新 Cargo.toml**:
```toml
[dependencies]
axum = { workspace = true }
tokio = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
chrono = { workspace = true }
uuid = { workspace = true }
thiserror = { workspace = true }
tracing = { workspace = true }

# Internal
wifi-densepose-core = { workspace = true }
wifi-densepose-mat = { workspace = true }  # 需要 domain 类型
```

3. **重构 mat crate**:
```rust
// mat/src/lib.rs
// 移除 api 模块，改为依赖 api crate
pub use wifi_densepose_api::{create_router, AppState};
```

#### 方案 C: 重命名为接口契约 crate

将 `wifi-densepose-api` 转变为纯 trait/接口定义：

```rust
// api/src/lib.rs
pub trait ApiHandler {
    async fn list_events(&self) -> Result<EventListResponse, ApiError>;
    async fn create_event(&self, req: CreateEventRequest) -> Result<EventResponse, ApiError>;
    // ...
}

pub trait WebSocketHandler {
    async fn handle_connection(&self, socket: WebSocket);
}
```

### 6.4 测试覆盖建议

当前 `wifi-densepose-api` 无测试。若实施改进，需添加：

1. **单元测试**: DTO 序列化/反序列化
2. **集成测试**: HTTP endpoint 测试 (使用 `tower::ServiceExt`)
3. **WebSocket 测试**: 连接、订阅、消息推送
4. **契约测试**: API 版本兼容性

参考 `mat/src/api/` 中的现有测试模式：
```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_error_status_codes() {
        let not_found = ApiError::event_not_found(Uuid::new_v4());
        assert_eq!(not_found.status_code(), StatusCode::NOT_FOUND);
    }
}
```

### 6.5 文档改进

1. **README.md**: 明确标注当前为 STUB 状态
2. **架构文档**: 说明 API 功能实际位于 mat crate
3. **迁移指南**: 若未来拆分，提供迁移说明

---

## 7. 总结

`wifi-densepose-api/Cargo.toml` 是一个 **未完成的 STUB 配置**，其声明的 REST API 功能实际上由 `wifi-densepose-mat` crate 提供。该 crate 当前：

- **无实际代码实现**
- **无依赖声明**
- **无调用方引用**

**建议采取的行动**:
1. 短期：在 README 中明确标注 STUB 状态，避免用户混淆
2. 中期：决定是删除该 crate 还是实施提取重构
3. 长期：统一 API 架构，消除职责重叠

---

*文档结束*
