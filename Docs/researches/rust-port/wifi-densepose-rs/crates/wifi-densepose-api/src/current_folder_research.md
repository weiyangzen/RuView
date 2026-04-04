# WiFi-DensePose API Crate 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src`  
**研究执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 定位与现状

`wifi-densepose-api` crate 是 WiFi-DensePose Rust 工作空间中的一个**占位/存根 crate (Stub Crate)**。当前实现仅包含一个空的 lib.rs 文件，其唯一内容为模块级文档注释：

```rust
//! WiFi-DensePose REST API (stub)
```

该 crate 被设计为将来实现 **REST API + WebSocket 服务层** 的专用 crate，但目前功能尚未实现。

### 1.2 架构位置

在整体架构中，该 crate 处于**应用层边界**位置：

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
wifi-densepose-train    wifi-densepose-mat
(training pipeline)     (disaster response)
                              |
              +-----------------+-----------------+
              |                 |                 |
    wifi-densepose-api  wifi-densepose-wasm  wifi-densepose-cli
    (REST/WS - STUB)    (browser WASM)       (CLI tool)
```

### 1.3 设计意图

根据 README.md 和架构文档，该 crate 的设计目标包括：

| 功能 | 状态 | 说明 |
|------|------|------|
| REST API 端点 | 规划中 | 用于姿态查询、CSI 帧摄取、模型管理 |
| WebSocket 流 | 规划中 | 实时姿态流式传输到前端客户端 |
| 认证中间件 | 规划中 | 基于 Token 的认证 (tower 层) |
| 速率限制 | 规划中 | 保护硬件受限部署 |
| OpenAPI 规范 | 规划中 | 通过 utoipa 自动生成文档 |
| CORS 支持 | 规划中 | 浏览器仪表盘的跨域支持 |
| 优雅关闭 | 规划中 | SIGTERM 时的连接清理 |

---

## 2. 功能点目的

### 2.1 计划中的 API 端点

根据 README.md，计划实现的端点包括：

| 方法 | 路径 | 描述 |
|------|------|------|
| `GET` | `/api/v1/health` | 存活和就绪探针 |
| `GET` | `/api/v1/poses` | 最新姿态估计 |
| `POST` | `/api/v1/csi` | 摄取原始 CSI 帧 |
| `GET` | `/api/v1/zones` | 列出扫描区域 |
| `POST` | `/api/v1/zones` | 创建扫描区域 |
| `WS` | `/ws/poses` | 实时姿态流 |
| `WS` | `/ws/vitals` | 实时生命体征流 |

### 2.2 与相关 Crate 的功能对比

| Crate | 功能 | 状态 | 关系 |
|-------|------|------|------|
| `wifi-densepose-api` | 通用 REST/WebSocket API | 存根 | 本研究对象 |
| `wifi-densepose-mat::api` | 灾难响应专用 API | **已实现** | 功能重叠参考 |
| `wifi-densepose-sensing-server` | 感知服务器 + WebSocket | **已实现** | 功能参考实现 |
| `wifi-densepose-cli` | 命令行接口 | **已实现** | 客户端参考 |

**关键发现**: `wifi-densepose-mat` 和 `wifi-densepose-sensing-server` 已经实现了类似的 API 功能，可以作为本 crate 实现的参考。

---

## 3. 具体技术实现

### 3.1 当前代码结构

```
wifi-densepose-api/
├── Cargo.toml          # 包配置，无依赖
├── README.md           # 详细设计文档
└── src/
    └── lib.rs          # 仅包含存根注释
```

### 3.2 Cargo.toml 分析

```toml
[package]
name = "wifi-densepose-api"
version.workspace = true      # 继承工作空间版本 0.3.0
edition.workspace = true      # 继承 2021 edition
description = "REST API for WiFi-DensePose"
license.workspace = true
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true
documentation.workspace = true
keywords = ["wifi", "api", "rest", "densepose", "websocket"]
categories = ["web-programming::http-server", "science"]
readme = "README.md"

[dependencies]
# 当前无依赖
```

**注意**: 该 crate 目前**零依赖**，所有 Web 框架依赖（axum、tower 等）仅在工作空间级别定义，尚未实际引入。

### 3.3 工作空间依赖准备

工作空间 Cargo.toml 已为该 crate 准备了以下依赖：

```toml
# Web framework (planned for api crate)
axum = { version = "0.7", features = ["ws", "macros"] }
tower = { version = "0.4", features = ["full"] }
tower-http = { version = "0.5", features = ["cors", "trace", "compression-gzip"] }
hyper = { version = "1.1", features = ["full"] }

# Internal crate reference
wifi-densepose-api = { version = "0.3.0", path = "crates/wifi-densepose-api" }
```

### 3.4 参考实现：wifi-densepose-mat::api

`wifi-densepose-mat` crate 中的 `api` 模块提供了完整的参考实现：

**模块结构** (`src/api/mod.rs`):
```rust
pub mod dto;        // 数据传输对象
pub mod handlers;   // Axum 请求处理器
pub mod error;      // API 错误类型
pub mod state;      // 应用状态管理
pub mod websocket;  // WebSocket 处理器

// 路由创建函数
pub fn create_router(state: AppState) -> Router {
    Router::new()
        .route("/api/v1/mat/events", get(handlers::list_events).post(handlers::create_event))
        .route("/api/v1/mat/events/:event_id", get(handlers::get_event))
        // ... 更多路由
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

**关键数据结构** (`src/api/state.rs`):
- `AppState`: 共享应用状态，包含事件存储、扫描状态、WebSocket 广播通道
- 使用 `Arc<RwLock<...>>` 实现线程安全的状态共享

**WebSocket 实现** (`src/api/websocket.rs`):
- 使用 `axum::extract::ws::WebSocketUpgrade`
- 支持实时 survivor 和 alert 流
- 使用 `tokio::sync::broadcast` 进行消息广播

### 3.5 参考实现：wifi-densepose-sensing-server

该 crate 提供了更底层的感知服务器实现：

**主要组件**:
- UDP 套接字接收 ESP32 CSI 帧 (端口 5005)
- WebSocket 广播感知更新 (端口 8765)
- HTTP 服务静态 UI 文件 (端口 8080)
- RuVector 信号处理集成

**关键数据结构** (`src/main.rs`):
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
struct SensingUpdate {
    #[serde(rename = "type")]
    msg_type: String,
    timestamp: f64,
    source: String,
    tick: u64,
    nodes: Vec<NodeInfo>,
    features: FeatureInfo,
    classification: ClassificationInfo,
    signal_field: SignalField,
    vital_signs: Option<VitalSigns>,
    // ... 更多字段
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 Crate 文件

| 文件 | 行数 | 内容 | 状态 |
|------|------|------|------|
| `src/lib.rs` | 1 | 存根注释 | 占位 |
| `Cargo.toml` | 14 | 包配置 | 基础 |
| `README.md` | 71 | 设计文档 | 完整 |

### 4.2 依赖 Crate 关键文件

**核心类型定义**:
- `wifi-densepose-core/src/types.rs`: CSI 帧、姿态估计、关键点类型定义
- `wifi-densepose-core/src/traits.rs`: SignalProcessor、NeuralInference、DataStore trait
- `wifi-densepose-core/src/error.rs`: CoreError、SignalError、InferenceError、StorageError

**API 参考实现**:
- `wifi-densepose-mat/src/api/mod.rs`: 路由定义 (85 行)
- `wifi-densepose-mat/src/api/handlers.rs`: HTTP 处理器 (800+ 行)
- `wifi-densepose-mat/src/api/dto.rs`: 数据传输对象 (700+ 行)
- `wifi-densepose-mat/src/api/state.rs`: 应用状态 (200+ 行)
- `wifi-densepose-mat/src/api/websocket.rs`: WebSocket 实现 (300+ 行)
- `wifi-densepose-mat/src/api/error.rs`: 错误处理 (200+ 行)

**服务器参考实现**:
- `wifi-densepose-sensing-server/src/main.rs`: 完整服务器实现 (5000+ 行)
- `wifi-densepose-sensing-server/src/lib.rs`: 库导出 (15 行)

**信号处理**:
- `wifi-densepose-signal/src/lib.rs`: 信号处理库导出 (117 行)
- `wifi-densepose-signal/src/csi_processor.rs`: CSI 处理器
- `wifi-densepose-signal/src/features.rs`: 特征提取

### 4.3 工作空间配置

- `rust-port/wifi-densepose-rs/Cargo.toml`: 工作空间根配置，定义所有 crate 依赖关系

---

## 5. 依赖与外部交互

### 5.1 当前依赖状态

| 依赖类型 | 数量 | 说明 |
|----------|------|------|
| 直接依赖 | 0 | 当前无任何依赖 |
| 工作空间依赖 | 准备中 | axum、tower 等已定义 |
| 内部 crate | 准备中 | core、signal、nn 等 |

### 5.2 计划依赖（根据 README 和工作空间配置）

**Web 框架**:
- `axum` v0.7: 主要 Web 框架，支持 WebSocket
- `tower` v0.4: 中间件框架
- `tower-http` v0.5: HTTP 中间件 (CORS、压缩等)
- `hyper` v1.1: HTTP 底层实现

**异步运行时**:
- `tokio` v1.35: 异步运行时

**序列化**:
- `serde` v1.0: 序列化框架
- `serde_json` v1.0: JSON 支持

**内部依赖**:
- `wifi-densepose-core`: 核心类型和 trait
- `wifi-densepose-signal`: 信号处理
- `wifi-densepose-nn`: 神经网络推理
- `wifi-densepose-db`: 数据持久化
- `wifi-densepose-config`: 配置管理

### 5.3 与相关 Crate 的交互关系

```
                    ┌─────────────────────┐
                    │  wifi-densepose-api │
                    │     (STUB/PLANNED)  │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌─────────────────┐    ┌───────────────┐
│     core      │    │  sensing-server │    │      mat      │
│  (types/traits)│    │ (参考实现)       │    │ (api 模块)     │
└───────────────┘    └─────────────────┘    └───────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 问题 | 影响 |
|----------|------|------|
| **高** | 功能完全缺失 | 无法提供任何 API 服务 |
| **高** | 与 mat::api 功能重叠 | 可能导致代码重复和维护负担 |
| **中** | 与 sensing-server 边界不清 | 职责划分不明确 |
| **中** | 零测试覆盖 | 无法验证实现正确性 |

### 6.2 架构边界问题

**问题 1: 与 wifi-densepose-mat::api 的关系**

`wifi-densepose-mat` 已经实现了完整的 REST API 和 WebSocket 功能：
- 灾难事件管理
- 扫描区域管理
- 幸存者检测
- 实时警报流

**建议**: 
- 方案 A: 将 `wifi-densepose-api` 作为 `mat::api` 的通用化抽象
- 方案 B: 合并两个 API 层，避免重复
- 方案 C: 明确区分职责（api = 通用查询接口，mat::api = 灾难响应专用）

**问题 2: 与 wifi-densepose-sensing-server 的关系**

`sensing-server` 已经实现了：
- ESP32 CSI 数据摄取
- 实时 WebSocket 流
- 静态文件服务

**建议**:
- 明确 `api` crate 专注于**查询接口**，`sensing-server` 专注于**数据摄取**
- 或合并为一个统一的 API 服务器

### 6.3 改进建议

#### 6.3.1 短期（立即实施）

1. **明确 crate 职责**
   ```rust
   // 在 lib.rs 中添加明确的模块文档
   //! # WiFi-DensePose API
   //!
   //! This crate provides:
   //! - REST API for pose estimation queries
   //! - WebSocket streaming for real-time updates
   //! - Model management endpoints
   //! - CSI data ingestion endpoints
   //!
   //! ## Architecture Decision
   //! This crate is distinct from:
   //! - `wifi-densepose-mat::api`: MAT-specific disaster response API
   //! - `wifi-densepose-sensing-server`: Low-level sensing data ingestion
   ```

2. **添加基础依赖**
   ```toml
   [dependencies]
   axum = { workspace = true }
   tokio = { workspace = true }
   serde = { workspace = true }
   wifi-densepose-core = { workspace = true }
   ```

3. **创建基础模块结构**
   ```
   src/
   ├── lib.rs
   ├── server.rs      # 服务器启动和配置
   ├── routes/
   │   ├── mod.rs     # 路由聚合
   │   ├── health.rs  # 健康检查端点
   │   ├── poses.rs   # 姿态查询端点
   │   └── csi.rs     # CSI 摄取端点
   ├── websocket.rs   # WebSocket 处理
   └── state.rs       # 应用状态
   ```

#### 6.3.2 中期（1-2 周）

1. **实现核心端点**
   - `GET /api/v1/health`: 健康检查
   - `GET /api/v1/poses`: 姿态查询（从 db crate 读取）
   - `POST /api/v1/csi`: CSI 摄取（转发到 signal crate）

2. **WebSocket 实现**
   - 实时姿态流
   - 使用 `tokio::sync::broadcast` 进行消息分发

3. **集成测试**
   - 使用 `wiremock` 进行 HTTP 测试
   - 使用 `tokio::test` 进行异步测试

#### 6.3.3 长期（1 个月）

1. **功能完整实现**
   - 完整的 REST API 端点
   - OpenAPI 文档生成 (utoipa)
   - 认证和授权中间件
   - 速率限制

2. **性能优化**
   - 连接池
   - 请求批处理
   - 缓存层集成

### 6.4 代码示例建议

基于 `wifi-densepose-mat::api` 的参考实现，建议的初始代码结构：

```rust
// src/lib.rs
//! WiFi-DensePose REST API

use axum::Router;

pub mod error;
pub mod routes;
pub mod state;
pub mod websocket;

pub use state::AppState;

/// Create the API router with all endpoints
pub fn create_router(state: AppState) -> Router {
    Router::new()
        .merge(routes::health::router())
        .merge(routes::poses::router())
        .merge(routes::csi::router())
        .with_state(state)
}

/// Server configuration
#[derive(Debug, Clone)]
pub struct ServerConfig {
    pub bind_addr: String,
    pub port: u16,
}

impl Default for ServerConfig {
    fn default() -> Self {
        Self {
            bind_addr: "0.0.0.0".to_string(),
            port: 3000,
        }
    }
}
```

---

## 7. 总结

`wifi-densepose-api` crate 目前是一个**功能存根**，但具有重要的架构意义。它代表了 WiFi-DensePose 系统向完整 REST API 服务演进的设计意图。

**关键发现**:
1. 当前实现为空，仅包含文档注释
2. 相关 crate（mat、sensing-server）已提供参考实现
3. 存在功能重叠风险，需要明确职责边界
4. 工作空间已准备所需依赖

**建议优先级**:
1. **P0**: 明确 crate 职责，避免与 mat::api 重复
2. **P1**: 实现基础模块结构和健康检查端点
3. **P2**: 实现核心 REST 端点和 WebSocket
4. **P3**: 添加认证、速率限制、OpenAPI 文档

---

*文档结束*
