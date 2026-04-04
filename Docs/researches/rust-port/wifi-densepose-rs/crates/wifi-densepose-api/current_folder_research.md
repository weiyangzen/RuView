# wifi-densepose-api Crate 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  
**版本**: 0.3.0 (workspace)

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-api` 是 WiFi-DensePose Rust 工作空间的 **REST API 层 crate**，设计目标是为基于 WiFi CSI (Channel State Information) 的人体姿态估计系统提供 HTTP/WebSocket 服务边界。

### 1.2 当前状态

**⚠️ 重要发现**: 该 crate 目前处于 **Stub（占位）状态**，尚未实现实际功能。

- `src/lib.rs` 仅包含单行文档注释：`//! WiFi-DensePose REST API (stub)`
- `Cargo.toml` 未声明任何 dependencies
- 无测试代码、无示例、无实际 API 实现

### 1.3 架构定位

根据工作空间架构设计 (ADR-001)，该 crate 的预期职责：

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 架构                       │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-sensing-server  (已实现 - Axum + WebSocket) │
│     └── 实际运行中的 HTTP/WebSocket 服务 (端口 8080/8765)   │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-api  (本 crate - 规划中)                     │
│     └── 预期提供标准化 REST API 边界                        │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-core  (依赖方)                              │
│     └── 核心类型: CsiFrame, PoseEstimate, Keypoint          │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-signal  (依赖方)                            │
│     └── 信号处理: CSI 处理、特征提取                        │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-nn  (依赖方)                                │
│     └── 神经网络推理                                        │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 设计意图

根据 README.md，该 crate 计划提供：

| 功能类别 | 描述 |
|---------|------|
| REST 端点 | 姿态查询、CSI 帧摄入、模型配置、健康检查 |
| WebSocket 流 | 实时姿态估计广播、客户端订阅过滤 |
| 认证 | 基于 Token 的认证中间件 (tower 层) |
| 限流 | 针对硬件受限部署的每路由限流 |
| OpenAPI | 通过 utoipa 自动生成文档 |
| CORS | 浏览器仪表盘的跨域支持 |
| 优雅关闭 | SIGTERM 信号下的连接清理 |

---

## 2. 功能点目的

### 2.1 计划中的 API 端点

| 方法 | 路径 | 目的 |
|------|------|------|
| GET | `/api/v1/health` | 存活性和就绪性探针 |
| GET | `/api/v1/poses` | 获取最新姿态估计 |
| POST | `/api/v1/csi` | 摄入原始 CSI 帧数据 |
| GET | `/api/v1/zones` | 列出扫描区域 |
| POST | `/api/v1/zones` | 创建扫描区域 |
| WS | `/ws/poses` | 实时姿态流 |
| WS | `/ws/vitals` | 实时生命体征流 |

### 2.2 预期使用模式

```rust
// README.md 中描述的意图用法 (尚未实现)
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

### 2.3 与现有 sensing-server 的关系

**关键发现**: `wifi-densepose-sensing-server` crate 已经实现了类似功能：

- **HTTP 服务**: 端口 8080，静态文件服务
- **WebSocket**: 端口 8765，实时感知数据流
- **UDP 接收**: 端口 5005，ESP32 CSI 帧
- **REST API**: `/api/v1/train/*` 训练端点

这表明 `wifi-densepose-api` 可能是：
1. 未来替换/重构 sensing-server 的计划
2. 更标准化、模块化的 API 层提取
3. 或者已废弃的设计（需要进一步确认）

---

## 3. 具体技术实现

### 3.1 当前实现状态

**文件结构**:
```
wifi-densepose-api/
├── Cargo.toml          # 基础配置，无依赖
├── README.md           # 详细设计文档
└── src/
    └── lib.rs          # 单行占位注释
```

**Cargo.toml 内容**:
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
# 空 - 未实现
```

### 3.2 计划中的技术栈

根据 workspace Cargo.toml 的依赖配置，该 crate 预期使用：

| 技术 | 版本 | 用途 |
|------|------|------|
| axum | 0.7 | Web 框架 (HTTP + WebSocket) |
| tower | 0.4 | 中间件层 (认证、限流) |
| tower-http | 0.5 | CORS、压缩、静态文件 |
| hyper | 1.1 | HTTP 底层 |
| tokio | 1.35 | 异步运行时 |
| serde | 1.0 | 序列化/反序列化 |
| tracing | 0.1 | 日志/追踪 |

### 3.3 核心数据类型（来自依赖 crate）

该 crate 预期依赖的核心类型定义在 `wifi-densepose-core`：

**CSI 相关**:
```rust
// types.rs
pub struct CsiFrame {
    pub id: FrameId,
    pub metadata: CsiMetadata,
    pub data: Array2<Complex64>,      // [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,
    pub phase: Array2<f64>,
}

pub struct CsiMetadata {
    pub timestamp: Timestamp,
    pub device_id: DeviceId,
    pub frequency_band: FrequencyBand,  // 2.4GHz / 5GHz / 6GHz
    pub channel: u8,
    pub bandwidth_mhz: u16,
    pub antenna_config: AntennaConfig,
    pub rssi_dbm: i8,
    pub noise_floor_dbm: i8,
    pub sequence_number: u32,
}
```

**姿态估计相关**:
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

pub struct PersonPose {
    pub id: Option<u32>,
    pub keypoints: [Option<Keypoint>; 17],  // COCO 格式
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}

pub struct Keypoint {
    pub keypoint_type: KeypointType,  // Nose, LeftEye, RightShoulder, etc.
    pub x: f32,
    pub y: f32,
    pub z: Option<f32>,
    pub confidence: Confidence,
}
```

**核心 Trait（来自 traits.rs）**:
```rust
pub trait SignalProcessor: Send + Sync {
    fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    // ...
}

pub trait NeuralInference: Send + Sync {
    fn infer(&self, signal: &ProcessedSignal) -> Result<PoseEstimate, InferenceError>;
    fn infer_batch(&self, signals: &[ProcessedSignal]) -> Result<Vec<PoseEstimate>, InferenceError>;
    // ...
}

pub trait DataStore: Send + Sync {
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    fn query_pose_estimates(&self, options: &QueryOptions) -> Result<Vec<PoseEstimate>, StorageError>;
    // ...
}
```

### 3.4 错误处理体系

来自 `wifi-densepose-core::error`：

```rust
pub enum CoreError {
    Signal(#[from] SignalError),
    Inference(#[from] InferenceError),
    Storage(#[from] StorageError),
    Configuration { message: String },
    Validation { message: String },
    NotFound { resource_type: &'static str, id: String },
    Timeout { operation: String, duration_ms: u64 },
    InvalidState { expected: String, actual: String },
    Internal { message: String },
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前代码路径

由于 crate 为 stub 状态，实际代码路径为空：

| 文件 | 行数 | 内容 |
|------|------|------|
| `src/lib.rs` | 1 | `//! WiFi-DensePose REST API (stub)` |
| `Cargo.toml` | 14 | 基础元数据，无依赖 |
| `README.md` | 71 | 设计文档和计划功能 |

### 4.2 相关实现参考

实际 API 实现位于 `wifi-densepose-sensing-server`，可作为设计参考：

**文件**: `crates/wifi-densepose-sensing-server/src/main.rs`

关键实现模式：
```rust
// Axum 路由设置
let app = Router::new()
    .route("/", get(index_handler))
    .route("/ws/sensing", get(ws_sensing_handler))
    .route("/api/v1/train/start", post(start_training))
    .route("/api/v1/train/status", get(training_status))
    .nest_service("/static", ServeDir::new(&args.ui_path))
    .layer(SetResponseHeaderLayer::if_not_present(...))
    .with_state(state.clone());

// WebSocket 处理
async fn ws_sensing_handler(
    ws: WebSocketUpgrade,
    State(state): State<SharedState>,
) -> impl IntoResponse {
    ws.on_upgrade(|socket| handle_socket(socket, state))
}

// UDP CSI 帧接收
async fn udp_listener(state: SharedState, port: u16) {
    let socket = UdpSocket::bind(format!("0.0.0.0:{}", port)).await.unwrap();
    let mut buf = vec![0u8; 2048];
    loop {
        let (len, _addr) = socket.recv_from(&mut buf).await.unwrap();
        if let Some(frame) = parse_esp32_frame(&buf[..len]) {
            // 处理 CSI 帧...
        }
    }
}
```

### 4.3 训练 API 实现参考

**文件**: `crates/wifi-densepose-sensing-server/src/training_api.rs`

已实现功能：
- `POST /api/v1/train/start` - 启动训练
- `POST /api/v1/train/stop` - 停止训练
- `GET /api/v1/train/status` - 获取状态
- `POST /api/v1/train/pretrain` - 对比预训练
- `POST /api/v1/train/lora` - LoRA 微调
- `WS /ws/train/progress` - 训练进度流

---

## 5. 依赖与外部交互

### 5.1 Workspace 依赖关系

```
wifi-densepose-api (本 crate)
    ├── wifi-densepose-core (预期依赖)
    │       └── 核心类型: CsiFrame, PoseEstimate, Keypoint, Traits
    ├── wifi-densepose-config (预期依赖)
    │       └── 配置加载
    ├── wifi-densepose-db (预期依赖)
    │       └── 数据持久化
    ├── wifi-densepose-nn (预期依赖)
    │       └── 神经网络推理
    └── wifi-densepose-signal (预期依赖)
            └── CSI 信号处理
```

### 5.2 外部 crate 依赖（计划中）

| Crate | 版本 | 用途 |
|-------|------|------|
| axum | 0.7 | Web 框架 |
| tower | 0.4 | 中间件抽象 |
| tower-http | 0.5 | HTTP 中间件 |
| tokio | 1.35 | 异步运行时 |
| serde | 1.0 | JSON 序列化 |
| tracing | 0.1 | 日志记录 |
| utoipa | - | OpenAPI 文档生成 (计划中) |

### 5.3 与 sensing-server 的潜在关系

```
当前架构:
┌────────────────────────────────────────┐
│   wifi-densepose-sensing-server        │
│   ├── HTTP server (8080)               │
│   ├── WebSocket server (8765)          │
│   ├── UDP listener (5005)              │
│   └── Training API                     │
└────────────────────────────────────────┘

未来可能架构:
┌────────────────────────────────────────┐
│   wifi-densepose-api                   │
│   ├── REST API (标准化)                │
│   └── WebSocket streaming              │
└────────────────────────────────────────┘
            │
            ▼
┌────────────────────────────────────────┐
│   wifi-densepose-sensing-server        │
│   └── 简化为 CSI 采集 + 信号处理       │
└────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险类别 | 严重程度 | 描述 |
|---------|---------|------|
| 实现缺失 | 🔴 高 | Crate 为纯 stub，无任何实际功能 |
| 架构重复 | 🟡 中 | sensing-server 已实现类似功能，存在重复设计风险 |
| 依赖未声明 | 🟡 中 | Cargo.toml 未声明任何依赖，无法编译使用 |
| 测试缺失 | 🔴 高 | 无任何测试代码 |
| 文档脱节 | 🟡 中 | README 描述的功能与实际代码严重不符 |

### 6.2 边界条件

**当前边界**:
- 代码行数: 1 (仅文档注释)
- 公开 API: 0
- 测试覆盖率: 0%
- 可编译性: 无法作为独立库使用

**计划中的边界** (根据 README):
- REST 端点: 6+ 端点
- WebSocket 路径: 2+ 路径
- 并发连接: 未指定 (需要限流设计)
- 数据格式: JSON + WebSocket 二进制帧

### 6.3 改进建议

#### 短期 (立即执行)

1. **明确 crate 定位**
   - 决定是废弃该 crate，还是将 sensing-server 的 API 层迁移至此
   - 更新 README 以反映当前状态

2. **添加基础依赖**
   ```toml
   [dependencies]
   wifi-densepose-core = { workspace = true }
   axum = { workspace = true }
   tokio = { workspace = true }
   serde = { workspace = true }
   tracing = { workspace = true }
   ```

3. **添加基础结构**
   ```rust
   // src/lib.rs
   pub mod error;
   pub mod routes;
   pub mod server;
   pub mod websocket;
   
   pub use server::Server;
   ```

#### 中期 (1-2 周)

4. **实现核心 Server 结构**
   ```rust
   pub struct Server {
       config: ServerConfig,
       router: Router,
   }
   
   impl Server {
       pub fn builder() -> ServerBuilder { ... }
       pub async fn run(self) -> Result<()> { ... }
   }
   ```

5. **实现健康检查端点**
   ```rust
   async fn health_check() -> impl IntoResponse {
       Json(json!({
           "status": "healthy",
           "version": env!("CARGO_PKG_VERSION"),
       }))
   }
   ```

6. **集成测试框架**
   ```rust
   #[cfg(test)]
   mod tests {
       use super::*;
       
       #[tokio::test]
       async fn test_health_endpoint() {
           let app = create_test_app();
           let response = app
               .oneshot(Request::builder().uri("/api/v1/health").body(Body::empty()).unwrap())
               .await
               .unwrap();
           assert_eq!(response.status(), StatusCode::OK);
       }
   }
   ```

#### 长期 (1 个月+)

7. **与 sensing-server 整合或替换**
   - 评估是否将 sensing-server 的 API 功能迁移至此
   - 统一 REST API 设计
   - 保持 WebSocket 协议兼容性

8. **OpenAPI 文档**
   - 集成 utoipa 生成 OpenAPI spec
   - 提供 Swagger UI 端点

9. **认证与授权**
   - 实现 JWT token 认证中间件
   - 添加基于角色的访问控制

10. **性能优化**
    - 添加连接池支持
    - 实现请求限流
    - 添加 Prometheus metrics 端点

### 6.4 替代方案考虑

如果决定不实现该 crate，建议：

1. **废弃并归档**
   - 在 README 中明确标记为废弃
   - 从 workspace 中移除
   - 将功能合并到 sensing-server

2. **重命名/重构**
   - 将 sensing-server 重命名为 wifi-densepose-api
   - 保持现有功能不变

---

## 7. 附录

### 7.1 相关文件清单

| 路径 | 类型 | 描述 |
|------|------|------|
| `crates/wifi-densepose-api/Cargo.toml` | 配置 | Crate 元数据 |
| `crates/wifi-densepose-api/src/lib.rs` | 源码 | Stub 实现 |
| `crates/wifi-densepose-api/README.md` | 文档 | 设计文档 |
| `crates/wifi-densepose-core/src/types.rs` | 源码 | 核心数据类型 |
| `crates/wifi-densepose-core/src/traits.rs` | 源码 | 核心 Trait |
| `crates/wifi-densepose-sensing-server/src/main.rs` | 源码 | 参考实现 |
| `crates/wifi-densepose-sensing-server/src/training_api.rs` | 源码 | 训练 API 参考 |
| `Cargo.toml` | 配置 | Workspace 依赖定义 |

### 7.2 术语表

| 术语 | 解释 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| DensePose | Facebook 的人体密集姿态估计方法 |
| COCO | Common Objects in Context，包含 17 个关键点的姿态格式 |
| Axum | Rust 的异步 Web 框架 |
| WebSocket | 全双工通信协议 |
| Stub | 占位实现，仅用于接口定义 |

---

*文档结束*
