# wifi-densepose-api Cargo.toml 研究文档

> **研究目标**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/Cargo.toml`
> **研究范围**: 代码、配置、依赖关系、架构上下文
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与架构角色

`wifi-densepose-api` 是 WiFi-DensePose Rust 移植项目的 **REST API 边界层 crate**，负责提供 HTTP/WebSocket 服务接口。根据项目架构设计（ADR-001），它属于 **Streaming Bounded Context** 的一部分。

在整体架构中的位置：
```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Workspace                      │
├─────────────────────────────────────────────────────────────────┤
│  wifi-densepose-cli (CLI入口)                                    │
│         │                                                        │
│         ▼                                                        │
│  ┌─────────────────┐    ┌─────────────────┐    ┌──────────────┐ │
│  │ wifi-densepose- │◄──►│ wifi-densepose- │◄──►│ wifi-dense-  │ │
│  │ sensing-server  │    │      api        │    │ pose-desktop │ │
│  │  (实际API实现)   │    │   (API边界层)    │    │ (Tauri桌面)   │ │
│  └─────────────────┘    └─────────────────┘    └──────────────┘ │
│           │                      │                               │
│           ▼                      ▼                               │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              wifi-densepose-mat (MAT API实现)              │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐         │  │
│  │  │Detection│ │Localization│ │ Alerting│ │   API   │         │  │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘         │  │
│  └──────────────────────────────────────────────────────────┘  │
│                              │                                   │
│           ┌──────────────────┼──────────────────┐               │
│           ▼                  ▼                  ▼               │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │   -core     │    │   -signal   │    │    -nn      │         │
│  │ (核心类型)   │    │ (信号处理)   │    │ (神经网络)   │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 当前状态与职责边界

**关键发现**: `wifi-densepose-api` 目前是一个 **Stub Crate（占位实现）**，其职责被邻近 crate 分担：

| 职责 | 实际实现位置 | 状态 |
|------|-------------|------|
| REST API 端点 | `wifi-densepose-mat::api` | 已实现 |
| WebSocket 流 | `wifi-densepose-sensing-server` | 已实现 |
| CSI 数据接收 | `wifi-densepose-sensing-server` | 已实现 |
| 姿态查询 | `wifi-densepose-mat::api::handlers` | 已实现 |

### 1.3 设计意图

根据 `README.md` 和架构文档，该 crate 的规划职责包括：

1. **REST 端点**: 扫描区域 CRUD、姿态查询、模型管理、健康检查
2. **WebSocket 流**: 实时姿态广播、订阅过滤
3. **认证中间件**: Token-based auth via `tower`
4. **速率限制**: 硬件受限部署的保护
5. **OpenAPI 规范**: 通过 `utoipa` 自动生成文档

---

## 2. 功能点目的

### 2.1 Cargo.toml 配置分析

```toml
[package]
name = "wifi-densepose-api"
version.workspace = true      # 继承 workspace 版本 (0.3.0)
edition.workspace = true      # 继承 workspace edition (2021)
description = "REST API for WiFi-DensePose"
license.workspace = true      # MIT OR Apache-2.0
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true
documentation.workspace = true
keywords = ["wifi", "api", "rest", "densepose", "websocket"]
categories = ["web-programming::http-server", "science"]
readme = "README.md"

[dependencies]
# 当前为空 - 依赖项尚未添加
```

### 2.2 功能点映射

| 功能点 | 目的 | 预期依赖（基于设计） |
|--------|------|---------------------|
| HTTP 服务 | 提供 REST API 端点 | `axum`, `tower`, `tower-http` |
| WebSocket | 实时数据流 | `axum` (ws feature) |
| 序列化 | 请求/响应 JSON 处理 | `serde`, `serde_json` |
| 异步运行时 | 非阻塞 I/O | `tokio` |
| 配置加载 | 服务器配置管理 | `wifi-densepose-config` |
| 核心类型 | CSI/姿态数据类型 | `wifi-densepose-core` |
| 数据库 | 数据持久化 | `wifi-densepose-db` |
| 日志 | 结构化日志 | `tracing` |

---

## 3. 具体技术实现

### 3.1 当前实现状态

**src/lib.rs** (当前状态):
```rust
//! WiFi-DensePose REST API (stub)
```

这是一个 **空实现**，仅包含模块级文档注释。

### 3.2 相关实现参考

由于 `wifi-densepose-api` 是 stub，实际 API 实现分布在以下 crate：

#### A. wifi-densepose-mat/src/api/mod.rs (MAT API 实现)

```rust
//! REST API endpoints for WiFi-DensePose MAT disaster response monitoring.

pub mod dto;
pub mod handlers;
pub mod error;
pub mod state;
pub mod websocket;

use axum::{
    Router,
    routing::{get, post},
};

/// Create the MAT API router with all endpoints.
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
        // Domain event store endpoint
        .route("/api/v1/mat/events/domain", get(handlers::list_domain_events))
        // WebSocket endpoint
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

#### B. wifi-densepose-sensing-server/src/main.rs ( sensing 服务器)

关键数据结构 **SensingUpdate**:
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
    enhanced_motion: Option<serde_json::Value>,
    enhanced_breathing: Option<serde_json::Value>,
    posture: Option<String>,
    signal_quality_score: Option<f64>,
    quality_verdict: Option<String>,
    bssid_count: Option<usize>,
    pose_keypoints: Option<Vec<[f64; 4]>>,
    model_status: Option<serde_json::Value>,
    persons: Option<Vec<PersonDetection>>,
    estimated_persons: Option<usize>,
    node_features: Option<Vec<PerNodeFeatureInfo>>,
}
```

### 3.3 关键流程

#### CSI 数据流流程

```
┌─────────────┐    UDP 5005     ┌─────────────────────┐
│   ESP32     │ ───────────────►│ sensing-server      │
│  CSI帧      │                 │ - parse_esp32_frame │
└─────────────┘                 │ - vital_signs       │
                                │ - feature_extract   │
                                └──────────┬──────────┘
                                           │
                    ┌──────────────────────┼──────────────────────┐
                    ▼                      ▼                      ▼
            ┌─────────────┐      ┌─────────────────┐    ┌─────────────┐
            │  WebSocket  │      │  REST API (MAT) │    │  训练管道   │
            │  ws://:8765 │      │  /api/v1/mat/*  │    │  --train    │
            └─────────────┘      └─────────────────┘    └─────────────┘
```

#### 协议格式

**ESP32 CSI 帧格式** (ADR-018, 20字节头):
```
[0..3]   magic (u32 LE)         = 0xC511_0001
[4]      node_id (u8)
[5]      n_antennas (u8)
[6]      n_subcarriers (u8)
[8..9]   freq_mhz (u16 LE)
[10..13] sequence (u32 LE)
[14]     rssi (i8)
[15]     noise_floor (i8)
[16..19] reserved
[20..]   I/Q data (pairs of i8)
```

**ESP32 Edge Vitals 包** (ADR-039, magic 0xC511_0002):
```rust
struct Esp32VitalsPacket {
    node_id: u8,
    presence: bool,
    fall_detected: bool,
    motion: bool,
    breathing_rate_bpm: f64,
    heartrate_bpm: f64,
    rssi: i8,
    n_persons: u8,
    motion_energy: f32,
    presence_score: f32,
    timestamp_ms: u32,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 目标文件

| 文件 | 行数 | 内容 |
|------|------|------|
| `Cargo.toml` | 14 | 包元数据，无依赖 |
| `src/lib.rs` | 1 | Stub 文档注释 |
| `README.md` | 71 | 设计文档 |

### 4.2 相关实现文件

#### API 实现 (MAT)
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/
├── mod.rs           # 路由定义 (85行)
├── dto.rs           # 数据传输对象
├── handlers.rs      # HTTP处理器
├── error.rs         # API错误类型
├── state.rs         # 应用状态
└── websocket.rs     # WebSocket处理器
```

#### Sensing Server
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/
├── main.rs          # 服务器主逻辑 (1000+行)
├── lib.rs           # 库导出
├── vital_signs.rs   # 生命体征检测
├── rvf_container.rs # RuVector格式容器
├── rvf_pipeline.rs  # 渐进加载管道
└── ...
```

#### Core 类型
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/
├── types.rs         # CSI/Pose核心类型
├── traits.rs        # 核心trait定义
├── error.rs         # 错误类型
└── utils.rs         # 工具函数
```

### 4.3 关键数据结构

**CsiFrame** (core/src/types.rs):
```rust
pub struct CsiFrame {
    pub id: FrameId,
    pub metadata: CsiMetadata,
    pub data: Array2<Complex64>,
    pub amplitude: Array2<f64>,
    pub phase: Array2<f64>,
}
```

**PoseEstimate** (core/src/types.rs):
```rust
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,
    pub confidence: Confidence,
    pub latency_ms: f32,
    pub model_version: String,
}
```

---

## 5. 依赖与外部交互

### 5.1 工作空间依赖图

```
wifi-densepose-api (stub)
│
├─► (planned) axum = { version = "0.7", features = ["ws", "macros"] }
├─► (planned) tower = { version = "0.4", features = ["full"] }
├─► (planned) tower-http = { version = "0.5", features = ["cors", "trace", "compression-gzip"] }
├─► (planned) tokio = { version = "1.35", features = ["full"] }
├─► (planned) serde = { version = "1.0", features = ["derive"] }
├─► (planned) serde_json = "1.0"
├─► (planned) tracing = "0.1"
├─► (planned) wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
├─► (planned) wifi-densepose-config = { version = "0.3.0", path = "../wifi-densepose-config" }
└─► (planned) wifi-densepose-db = { version = "0.3.0", path = "../wifi-densepose-db" }
```

### 5.2 实际依赖实现 (MAT crate)

```toml
[dependencies]
# Web framework (REST API)
axum = { version = "0.7", features = ["ws"] }
futures-util = "0.3"

# Error handling
thiserror = "1.0"
anyhow = "1.0"

# Serialization
serde = { version = "1.0", features = ["derive"], optional = true }
serde_json = "1.0"

# Async runtime
tokio = { version = "1.35", features = ["rt", "sync", "time"] }
async-trait = "0.1"

# Internal crates
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }
```

### 5.3 外部 crate 交互

| Crate | 用途 | 版本 |
|-------|------|------|
| axum | Web框架，REST API + WebSocket | 0.7 |
| tower | 中间件层 | 0.4 |
| tower-http | CORS、压缩、静态文件 | 0.5 |
| tokio | 异步运行时 | 1.35 |
| serde | 序列化 | 1.0 |
| tracing | 结构化日志 | 0.1 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 高风险
1. **Stub 状态**: `wifi-densepose-api` 是空实现，API 功能分散在 `mat` 和 `sensing-server`，导致：
   - 职责边界模糊
   - 重复实现风险
   - 维护困难

2. **依赖缺失**: Cargo.toml 中 `[dependencies]` 为空，无法独立构建

#### 中风险
3. **命名冲突**: `wifi-densepose-api` 和 `wifi-densepose-mat::api` 都声称提供 API，易造成混淆

4. **版本同步**: 工作空间版本 (0.3.0) 与实际 API 实现可能不同步

### 6.2 架构边界

```
┌────────────────────────────────────────────────────────────┐
│                    架构边界分析                              │
├────────────────────────────────────────────────────────────┤
│                                                            │
│   wifi-densepose-api (规划)                                 │
│   ┌─────────────────────────────────────────────────┐     │
│   │  • 通用 REST API 层                              │     │
│   │  • 与业务逻辑解耦                                │     │
│   │  • 支持多种前端 (Web/桌面/CLI)                    │     │
│   └─────────────────────────────────────────────────┘     │
│                         │                                  │
│                         ▼                                  │
│   wifi-densepose-mat::api (当前实现)                        │
│   ┌─────────────────────────────────────────────────┐     │
│   │  • MAT 特定 API (灾难响应场景)                    │     │
│   │  • 紧密耦合业务逻辑                               │     │
│   │  • 领域事件驱动                                  │     │
│   └─────────────────────────────────────────────────┘     │
│                         │                                  │
│                         ▼                                  │
│   wifi-densepose-sensing-server                            │
│   ┌─────────────────────────────────────────────────┐     │
│   │  • 实时 sensing 流                               │     │
│   │  • WebSocket 广播                                │     │
│   │  • ESP32 UDP 接收                                │     │
│   └─────────────────────────────────────────────────┘     │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### 6.3 改进建议

#### 短期 (立即执行)

1. **明确 crate 职责**
   ```rust
   // 建议: 在 lib.rs 添加明确注释
   //! # ⚠️ 当前状态: Stub/占位实现
   //! 
   //! 实际 API 实现位置:
   //! - MAT API: `wifi-densepose-mat::api`
   //! - Sensing Server: `wifi-densepose-sensing-server`
   //! 
   //! 本 crate 计划提供通用 REST API 抽象层
   ```

2. **添加基础依赖**
   ```toml
   [dependencies]
   # 基础依赖，使 crate 可编译
   wifi-densepose-core = { workspace = true }
   axum = { workspace = true }
   tokio = { workspace = true }
   serde = { workspace = true }
   tracing = { workspace = true }
   ```

#### 中期 (1-2 迭代)

3. **重构策略选择**

   **方案 A: 合并到 MAT** (推荐)
   - 将 `wifi-densepose-api` 标记为 deprecated
   - 将通用 API 功能提取到 `wifi-densepose-mat::api::common`
   - 优势: 减少 crate 数量，简化维护

   **方案 B: 完整实现**
   - 实现通用 API 层
   - MAT 和 sensing-server 作为特定后端
   - 优势: 架构清晰，支持多场景

4. **API 统一**
   ```rust
   // 建议的通用 trait
   pub trait ApiHandler {
       type Request;
       type Response;
       type Error;
       
       async fn handle(&self, req: Self::Request) -> Result<Self::Response, Self::Error>;
   }
   ```

#### 长期 (架构演进)

5. **OpenAPI 集成**
   ```toml
   [dependencies]
   utoipa = "4.0"  # OpenAPI 文档生成
   utoipa-swagger-ui = "4.0"
   ```

6. **认证授权**
   ```toml
   [dependencies]
   jsonwebtoken = "9.0"  # JWT
   tower-http = { workspace = true, features = ["auth"] }
   ```

### 6.4 测试建议

```rust
// 建议的测试结构
#[cfg(test)]
mod tests {
    use super::*;
    
    #[tokio::test]
    async fn test_health_endpoint() {
        let app = create_test_app();
        let response = app
            .oneshot(Request::builder().uri("/health").body(Body::empty()).unwrap())
            .await
            .unwrap();
        assert_eq!(response.status(), StatusCode::OK);
    }
}
```

---

## 7. 总结

`wifi-densepose-api` 是 WiFi-DensePose Rust 项目中的一个 **占位 crate**，当前处于 stub 状态。其设计意图是提供通用的 REST API 边界层，但实际功能已在 `wifi-densepose-mat::api` 和 `wifi-densepose-sensing-server` 中实现。

**关键结论**:
1. 该 crate 目前无法独立使用
2. 需要明确与 `mat::api` 和 `sensing-server` 的边界
3. 建议要么废弃合并，要么完整实现通用 API 层
4. 工作空间依赖配置完善，可支持快速开发

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-api/*
