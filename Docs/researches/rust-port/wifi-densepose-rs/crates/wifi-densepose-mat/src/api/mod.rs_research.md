# mod.rs 深度研究文档

## 场景与职责

`mod.rs` 是 WiFi-DensePose MAT REST API 模块的入口文件和路由配置中心。该文件的核心职责是：

1. **模块组织**：声明 API 子模块（dto, handlers, error, state, websocket）
2. **路由配置**：定义所有 REST API 端点的路由映射
3. **公共导出**：重新导出关键类型供外部使用
4. **文档入口**：提供模块级文档，描述 API 整体结构和端点列表

该模块是 API 层的门面，为库的使用者提供统一的 API 访问入口。

## 功能点目的

### 1. 子模块声明

| 模块 | 文件 | 职责 |
|------|------|------|
| `dto` | `dto.rs` | 数据传输对象定义（请求/响应结构） |
| `handlers` | `handlers.rs` | HTTP 请求处理函数 |
| `error` | `error.rs` | 错误类型和错误处理 |
| `state` | `state.rs` | 应用状态管理 |
| `websocket` | `websocket.rs` | WebSocket 实时通信处理 |

### 2. 公共导出

```rust
pub use dto::*;           // 导出所有 DTO 类型
pub use error::ApiError;  // 导出错误类型
pub use state::AppState;  // 导出应用状态
```

这些导出使外部代码可以简化导入：
```rust
use wifi_densepose_mat::api::{create_router, AppState, ApiError};
```

### 3. 路由配置

| 端点 | 方法 | 处理函数 | 说明 |
|------|------|----------|------|
| `/api/v1/mat/events` | GET | `handlers::list_events` | 列出事件 |
| `/api/v1/mat/events` | POST | `handlers::create_event` | 创建事件 |
| `/api/v1/mat/events/:event_id` | GET | `handlers::get_event` | 获取事件详情 |
| `/api/v1/mat/events/:event_id/zones` | GET | `handlers::list_zones` | 列出区域 |
| `/api/v1/mat/events/:event_id/zones` | POST | `handlers::add_zone` | 添加区域 |
| `/api/v1/mat/events/:event_id/survivors` | GET | `handlers::list_survivors` | 列出幸存者 |
| `/api/v1/mat/events/:event_id/alerts` | GET | `handlers::list_alerts` | 列出警报 |
| `/api/v1/mat/alerts/:alert_id/acknowledge` | POST | `handlers::acknowledge_alert` | 确认警报 |
| `/api/v1/mat/scan/csi` | POST | `handlers::push_csi_data` | 推送 CSI 数据 |
| `/api/v1/mat/scan/control` | POST | `handlers::scan_control` | 扫描控制 |
| `/api/v1/mat/scan/status` | GET | `handlers::pipeline_status` | 管道状态 |
| `/api/v1/mat/events/domain` | GET | `handlers::list_domain_events` | 领域事件 |
| `/ws/mat/stream` | GET | `websocket::ws_handler` | WebSocket 流 |

### 4. API 版本控制

当前 API 使用路径版本控制（`/api/v1/`），为未来版本升级预留空间。

## 具体技术实现

### 模块声明

```rust
pub mod dto;
pub mod handlers;
pub mod error;
pub mod state;
pub mod websocket;
```

使用 `pub mod` 使子模块可以从外部访问。

### 路由创建函数

```rust
use axum::{
    Router,
    routing::{get, post},
};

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

### 路由组合模式

Axum 的路由组合使用链式调用：
- `.route(path, method(handler))`：单方法路由
- `.route(path, get(handler1).post(handler2))`：多方法路由
- `.with_state(state)`：注入共享状态

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/mod.rs
```

### 依赖关系

```
api/mod.rs
├── 依赖：
│   ├── axum::{Router, routing::{get, post}} - 路由框架
│   ├── handlers - HTTP 处理函数
│   └── websocket - WebSocket 处理
├── 被依赖：
│   └── crate/lib.rs - 重新导出 create_router 和 AppState
```

### 库导出（lib.rs）

```rust
pub mod api;

pub use api::{
    create_router, AppState,
};
```

### 使用示例

```rust
use wifi_densepose_mat::api::{create_router, AppState};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() {
    let state = AppState::new();
    let app = create_router(state);
    
    let listener = TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `axum` | Web 框架，提供 `Router` 和路由方法 |

### 内部模块依赖

| 模块 | 用途 |
|------|------|
| `handlers` | HTTP 处理函数 |
| `websocket` | WebSocket 升级处理 |

### 路由设计原则

1. **RESTful 设计**：
   - 资源路径使用名词（events, zones, survivors, alerts）
   - 使用 HTTP 方法表示操作（GET, POST）
   - 嵌套路径表示资源关系（/events/{id}/zones）

2. **版本控制**：
   - URL 路径中包含版本号（/api/v1/）
   - 便于未来 API 演进和向后兼容

3. **一致性**：
   - 所有列表端点使用复数名词
   - 所有操作端点使用动词或动作名词

## 风险、边界与改进建议

### 当前风险

1. **路由分散**：所有路由定义在一个函数中，随着 API 增长可能变得难以维护
2. **无中间件配置**：没有配置 CORS、日志、认证等中间件
3. **硬编码路径**：路径字符串分散在代码中，容易出错
4. **无健康检查端点**：缺少 `/health` 或 `/ready` 端点用于容器编排
5. **WebSocket 路径不一致**：WebSocket 使用 `/ws/` 前缀，与 REST API 路径风格不一致

### 边界情况

1. **路径参数冲突**：`:event_id` 和 `:alert_id` 等参数在不同路径中定义，Axum 会正确解析
2. **状态共享**：`with_state(state)` 将状态注入所有路由，确保处理函数可以访问
3. **路由顺序**：Axum 按注册顺序匹配，更具体的路径应放在前面

### 改进建议

1. **模块化路由配置**：
   ```rust
   // 按资源分组路由
   fn events_routes() -> Router<AppState> {
       Router::new()
           .route("/events", get(list_events).post(create_event))
           .route("/events/:id", get(get_event))
   }
   
   fn zones_routes() -> Router<AppState> {
       Router::new()
           .route("/events/:event_id/zones", get(list_zones).post(add_zone))
   }
   
   pub fn create_router(state: AppState) -> Router {
       Router::new()
           .nest("/api/v1/mat", events_routes().merge(zones_routes()))
           .with_state(state)
   }
   ```

2. **添加中间件**：
   ```rust
   use tower_http::cors::CorsLayer;
   use tower_http::trace::TraceLayer;
   
   pub fn create_router(state: AppState) -> Router {
       Router::new()
           // ... 路由定义
           .layer(CorsLayer::permissive())
           .layer(TraceLayer::new_for_http())
           .with_state(state)
   }
   ```

3. **路径常量定义**：
   ```rust
   pub mod paths {
       pub const EVENTS: &str = "/api/v1/mat/events";
       pub const EVENT_DETAIL: &str = "/api/v1/mat/events/:event_id";
       pub const ZONES: &str = "/api/v1/mat/events/:event_id/zones";
       // ...
   }
   ```

4. **添加健康检查端点**：
   ```rust
   async fn health_check() -> Json<serde_json::Value> {
       Json(json!({
           "status": "healthy",
           "version": env!("CARGO_PKG_VERSION"),
           "timestamp": chrono::Utc::now().to_rfc3339(),
       }))
   }
   
   pub fn create_router(state: AppState) -> Router {
       Router::new()
           .route("/health", get(health_check))
           // ... 其他路由
   }
   ```

5. **统一 WebSocket 路径**：
   ```rust
   // 建议改为与 REST API 一致的版本化路径
   .route("/api/v1/mat/stream", get(websocket::ws_handler))
   ```

6. **添加 OpenAPI 文档生成**：
   ```rust
   use utoipa::OpenApi;
   
   #[derive(OpenApi)]
   #[openapi(
       paths(
           handlers::list_events,
           handlers::create_event,
           // ...
       ),
       components(schemas(dto::EventResponse, dto::CreateEventRequest))
   )]
   struct ApiDoc;
   
   pub fn create_router(state: AppState) -> Router {
       Router::new()
           .route("/api-docs/openapi.json", get(|| async { Json(ApiDoc::openapi()) }))
           // ... 其他路由
   }
   ```

7. **添加 API 限流**：
   ```rust
   use tower::limit::RateLimitLayer;
   use std::time::Duration;
   
   pub fn create_router(state: AppState) -> Router {
       Router::new()
           // ... 路由定义
           .layer(RateLimitLayer::new(100, Duration::from_secs(1)))
           .with_state(state)
   }
   ```

### 测试覆盖

当前模块没有直接的单元测试。建议增加：

1. **路由存在性测试**：
   ```rust
   #[test]
   fn test_router_creation() {
       let state = AppState::new();
       let router = create_router(state);
       // 验证路由可以创建且不 panic
   }
   ```

2. **集成测试**：
   ```rust
   #[tokio::test]
   async fn test_list_events_endpoint() {
       let state = AppState::new();
       let app = create_router(state);
       
       let response = app
           .oneshot(Request::builder()
               .uri("/api/v1/mat/events")
               .body(Body::empty())
               .unwrap())
           .await
           .unwrap();
       
       assert_eq!(response.status(), StatusCode::OK);
   }
   ```
