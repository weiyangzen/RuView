# wifi-densepose-api 深度研究报告

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  
**项目**: WiFi-DensePose - WiFi-based human pose estimation system

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-api` 是 WiFi-DensePose 系统的 **REST + WebSocket API 层**，设计目标是为外部客户端提供 HTTP 服务边界，用于：

- **姿态查询**: 获取最新的姿态估计结果
- **CSI 帧注入**: 接收原始 CSI (Channel State Information) 数据
- **模型管理**: 管理神经网络模型配置
- **实时流**: 通过 WebSocket 向前端客户端广播实时姿态流

### 1.2 架构位置

```
                          wifi-densepose-core
                         (types, traits, errors)
                                  |
              +-------------------+-------------------+
              |                   |                   |
    wifi-densepose-signal   wifi-densepose-nn   wifi-densepose-hardware
    (CSI processing)        (inference)         (ESP32, Intel 5300)
              |                  |             wifi-densepose-vitals
              +--------+---------+            (breathing, heart rate)
                       |
          +------------+------------+
          |                         |
wifi-densepose-api      wifi-densepose-mat
(REST/WS - STUB)        (Full API Implementation)
          |
wifi-densepose-sensing-server
(Axum + WebSocket - Active)
```

### 1.3 当前状态

**该 crate 目前是一个 STUB（占位符）**，实际 API 功能由 `wifi-densepose-mat` 和 `wifi-densepose-sensing-server` 提供。

---

## 2. 功能点目的

### 2.1 规划功能（根据 README.md）

| 功能类别 | 具体功能 | 目的 |
|---------|---------|------|
| **REST Endpoints** | CRUD for scan zones | 管理扫描区域 |
| | Pose queries | 查询姿态估计结果 |
| | Model configuration | 配置神经网络模型 |
| | Health checks | 服务健康检查 |
| **WebSocket** | Real-time pose streaming | 实时姿态流广播 |
| | Per-client subscription filters | 客户端订阅过滤 |
| **Middleware** | Token-based auth | 基于令牌的认证 |
| | Rate limiting | 速率限制保护 |
| | CORS support | 跨域支持 |
| **Documentation** | OpenAPI spec (utoipa) | 自动生成 API 文档 |
| **Operations** | Graceful shutdown | SIGTERM 优雅关闭 |

### 2.2 规划端点

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/health` | Liveness and readiness probes |
| `GET` | `/api/v1/poses` | Latest pose estimates |
| `POST` | `/api/v1/csi` | Ingest raw CSI frames |
| `GET` | `/api/v1/zones` | List scan zones |
| `POST` | `/api/v1/zones` | Create a scan zone |
| `WS` | `/ws/poses` | Real-time pose stream |
| `WS` | `/ws/vitals` | Real-time vital sign stream |

---

## 3. 具体技术实现

### 3.1 代码结构

```
wifi-densepose-api/
├── Cargo.toml          # 包配置（无实际依赖）
├── README.md           # 文档（规划性质）
└── src/
    └── lib.rs          # 仅包含占位注释
```

### 3.2 当前实现状态

**`src/lib.rs`** (35 字节):
```rust
//! WiFi-DensePose REST API (stub)
```

这是一个完全空的实现，仅包含模块级文档注释。

### 3.3 依赖配置

**`Cargo.toml`**:
```toml
[package]
name = "wifi-densepose-api"
version.workspace = true      # 0.3.0
edition.workspace = true      # 2021
description = "REST API for WiFi-DensePose"
license.workspace = true      # MIT OR Apache-2.0
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true
documentation.workspace = true
keywords = ["wifi", "api", "rest", "densepose", "websocket"]
categories = ["web-programming::http-server", "science"]
readme = "README.md"

[dependencies]
# 空 - 无实际依赖
```

### 3.4 设计意图（根据 README）

```rust
// 预期使用方式（尚未实现）
use wifi_densepose_api::Server;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let server = Server::builder()
        .bind("0.0.0.0:3000")
        .with_websocket("/ws/poses")
        .build()
        .await?;

    server.run().await
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 crate 文件

| 文件 | 行数 | 内容 |
|------|------|------|
| `src/lib.rs` | 1 | 占位文档注释 |
| `Cargo.toml` | 14 | 包元数据，无依赖 |
| `README.md` | 71 | 规划文档 |

### 4.2 相关实现参考

由于本 crate 是 stub，实际 API 实现分布在：

#### 4.2.1 `wifi-densepose-mat` (MAT 灾难响应 API)

**文件**: `crates/wifi-densepose-mat/src/api/`

| 文件 | 行数 | 职责 |
|------|------|------|
| `mod.rs` | 85 | 路由定义 (`create_router`) |
| `handlers.rs` | 1000+ | HTTP 处理器实现 |
| `dto.rs` | 1000+ | 数据传输对象 (DTO) |
| `state.rs` | 291 | 应用状态管理 |
| `websocket.rs` | 330 | WebSocket 实时流 |
| `error.rs` | 200+ | API 错误类型 |

**关键路由** (`wifi-densepose-mat/src/api/mod.rs`):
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

#### 4.2.2 `wifi-densepose-sensing-server` (感知服务器)

**文件**: `crates/wifi-densepose-sensing-server/src/main.rs` (196160 行)

- Axum 服务器实现
- UDP CSI 帧接收 (端口 5005)
- WebSocket 广播 (端口 8765)
- 静态 UI 文件服务 (端口 8080)

---

## 5. 依赖与外部交互

### 5.1 直接依赖

本 crate **无任何依赖**（stub 状态）。

### 5.2 工作空间依赖关系

```toml
# workspace/Cargo.toml
[workspace.dependencies]
wifi-densepose-api = { version = "0.3.0", path = "crates/wifi-densepose-api" }
```

### 5.3 反向依赖（谁依赖本 crate）

```bash
$ grep -r "wifi-densepose-api" crates/ --include="Cargo.toml"
# 无结果 - 没有其他 crate 依赖此 stub
```

### 5.4 相关 crate 的依赖关系

#### `wifi-densepose-mat` 依赖：
```toml
[dependencies]
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }

# Web framework
axum = { version = "0.7", features = ["ws"] }
tokio = { version = "1.35", features = ["rt", "sync", "time"] }
futures-util = "0.3"

# Error handling
thiserror = "1.0"
anyhow = "1.0"

# Serialization
serde = { version = "1.0", features = ["derive"], optional = true }
serde_json = "1.0"
```

#### `wifi-densepose-core` 提供类型：
- `CsiFrame`, `CsiMetadata` - CSI 数据类型
- `PoseEstimate`, `PersonPose`, `Keypoint` - 姿态估计类型
- `SignalProcessor`, `NeuralInference`, `DataStore` - 核心 trait
- `CoreError`, `SignalError`, `InferenceError`, `StorageError` - 错误类型

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险类别 | 描述 | 严重程度 |
|---------|------|---------|
| **功能缺失** | 完全是 stub，无任何实际功能 | 🔴 高 |
| **重复实现** | `wifi-densepose-mat` 和 `wifi-densepose-sensing-server` 各自实现了 API 层 | 🟡 中 |
| **架构混乱** | API 职责分散在多个 crate 中 | 🟡 中 |
| **维护负担** | 空 crate 仍需要版本管理和发布 | 🟢 低 |

### 6.2 边界与限制

1. **无代码实现**: 仅有文档和元数据
2. **无测试**: 无单元测试、集成测试或示例
3. **无 CI/CD 集成**: 虽然在工作空间中，但无实际构建产物
4. **文档与实现脱节**: README 描述的功能不存在

### 6.3 改进建议

#### 方案 A: 实现规划功能（推荐）

将 `wifi-densepose-api` 实现为通用的 REST API 层：

```rust
// 建议的模块结构
src/
├── lib.rs           # 公共导出
├── server.rs        # Server builder 和主循环
├── router.rs        # 路由定义
├── middleware/
│   ├── auth.rs      # Token 认证
│   ├── cors.rs      # CORS 支持
│   └── rate_limit.rs # 速率限制
├── handlers/
│   ├── health.rs    # 健康检查
│   ├── poses.rs     # 姿态查询
│   ├── csi.rs       # CSI 数据注入
│   └── zones.rs     # 扫描区域管理
├── websocket/
│   ├── handler.rs   # WebSocket 连接处理
│   └── broadcast.rs # 广播机制
└── error.rs         # API 错误类型
```

#### 方案 B: 合并到 `wifi-densepose-mat`

将本 crate 废弃，将其功能完全合并到 `wifi-densepose-mat`：

```rust
// wifi-densepose-mat 可以导出通用 API
pub use api::{create_router, AppState};
```

#### 方案 C: 作为 `wifi-densepose-sensing-server` 的抽象

将 sensing-server 的核心逻辑提取为库：

```rust
// wifi-densepose-api 提供 trait 定义
pub trait SensingApi {
    async fn ingest_csi(&self, frame: CsiFrame) -> Result<()>;
    async fn subscribe_poses(&self) -> Stream<PoseEstimate>;
}

// wifi-densepose-sensing-server 提供实现
```

### 6.4 具体实施步骤

1. **短期**: 添加 `#[deprecated]` 属性，引导用户使用 `wifi-densepose-mat`
2. **中期**: 实现基础 Server builder 和 health endpoint
3. **长期**: 完整实现规划功能，统一 API 层

### 6.5 相关代码参考

**MAT API 实现模式** (`wifi-densepose-mat/src/api/handlers.rs`):

```rust
/// Push CSI data into the detection pipeline.
#[tracing::instrument(skip(state, request))]
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    if request.amplitudes.len() != request.phases.len() {
        return Err(ApiError::validation(
            "Amplitudes and phases arrays must have equal length",
            Some("amplitudes/phases".to_string()),
        ));
    }
    
    let pipeline = state.detection_pipeline();
    pipeline.add_data(&request.amplitudes, &request.phases);
    
    Ok(Json(PushCsiDataResponse {
        accepted: true,
        samples_ingested: request.amplitudes.len(),
        buffer_duration_secs: approx_duration,
    }))
}
```

---

## 7. 总结

`wifi-densepose-api` 是一个 **占位符 crate**，代表了 WiFi-DensePose 系统的 REST API 层规划。当前状态：

- ✅ 有清晰的架构设计文档
- ✅ 定义了完整的 API 端点规划
- ❌ 无任何实际代码实现
- ❌ 功能由其他 crate (`wifi-densepose-mat`, `wifi-densepose-sensing-server`) 分散实现

**建议**: 要么完全实现本 crate 以统一 API 层，要么将其废弃并合并功能到 `wifi-densepose-mat`。

---

*文档生成时间: 2026-04-05*  
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-api*  
*包含文件: Cargo.toml, src/lib.rs, README.md + 相关依赖上下文*
