# WiFi-DensePose API Crate 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05  
> **版本**: 0.3.0 (workspace)

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-api` crate 是 WiFi-DensePose 系统的 **REST API 服务边界层**，负责提供 HTTP/WebSocket 接口供外部客户端与系统交互。根据 ADR-001 工作区架构设计，该 crate 是 9 个核心模块之一，专门负责网络服务暴露。

**核心定位**:
- **服务边界**: 作为系统对外的 HTTP 服务入口
- **协议转换**: 将内部领域模型转换为 REST/WebSocket 协议
- **实时流**: 提供 WebSocket 实时姿态估计数据流

### 1.2 当前状态

**⚠️ 重要**: 该 crate 目前处于 **Stub（占位）状态**，尚未实现具体功能。

- `src/lib.rs` 仅包含单行文档注释：`//! WiFi-DensePose REST API (stub)`
- `Cargo.toml` 中 `[dependencies]` 为空，未声明任何依赖
- 无测试代码、无 CI 配置、无构建脚本

### 1.3 预期职责（根据 README 和架构设计）

根据 `README.md` 和 ADR-001，该 crate 预期承担以下职责：

| 职责领域 | 具体功能 |
|---------|---------|
| REST 端点 | 姿态查询、CSI 帧摄取、模型管理、健康检查 |
| WebSocket | 实时姿态估计广播、客户端订阅过滤 |
| 中间件 | Token 认证、速率限制、CORS 支持 |
| 文档 | OpenAPI 规范自动生成 (utoipa) |
| 运维 | 优雅关闭 (SIGTERM 信号处理) |

---

## 2. 功能点目的

### 2.1 计划功能清单

根据 `README.md`，计划实现以下功能模块：

#### 2.1.1 REST 端点

| 方法 | 路径 | 目的 |
|------|------|------|
| GET | `/api/v1/health` | 存活和就绪探针 |
| GET | `/api/v1/poses` | 获取最新姿态估计 |
| POST | `/api/v1/csi` | 摄取原始 CSI 帧 |
| GET | `/api/v1/zones` | 列出扫描区域 |
| POST | `/api/v1/zones` | 创建扫描区域 |

#### 2.1.2 WebSocket 端点

| 路径 | 目的 |
|------|------|
| `/ws/poses` | 实时姿态流 |
| `/ws/vitals` | 实时生命体征流 |

#### 2.1.3 中间件功能

| 功能 | 目的 | 技术选型 |
|------|------|---------|
| 认证 | Token 鉴权 | `tower` layers |
| 速率限制 | 保护硬件受限部署 | 可配置 per-route |
| CORS | 浏览器跨域支持 | 可配置 |
| 压缩 | 减少传输大小 | Gzip |

### 2.2 与相关 Crate 的功能对比

**注意**: `wifi-densepose-mat` crate 已实现了一套完整的 REST API（参考实现），而 `wifi-densepose-api` 是计划中的通用 API。

| 特性 | wifi-densepose-api (计划) | wifi-densepose-mat (已实现) |
|------|--------------------------|---------------------------|
| 目标场景 | 通用 WiFi-DensePose 服务 | 灾难响应监测 (MAT) |
| 端点前缀 | `/api/v1/` | `/api/v1/mat/` |
| 领域模型 | PoseEstimate, CsiFrame | DisasterEvent, Survivor, Alert |
| WebSocket | `/ws/poses`, `/ws/vitals` | `/ws/mat/stream` |
| 状态 | Stub | 完整实现 |

---

## 3. 具体技术实现

### 3.1 当前实现状态

#### 3.1.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-api/
├── Cargo.toml          # 包配置，依赖为空
├── README.md           # 文档（描述计划功能）
└── src/
    └── lib.rs          # 仅包含 stub 注释
```

#### 3.1.2 代码内容

**lib.rs** (1 行):
```rust
//! WiFi-DensePose REST API (stub)
```

**Cargo.toml**:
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
# 空 - 未声明任何依赖
```

### 3.2 预期技术架构

根据 README 和工作区配置，预期技术栈：

#### 3.2.1 Web 框架

| 组件 | Crate | 版本 | 用途 |
|------|-------|------|------|
| Web 框架 | `axum` | 0.7 | HTTP 路由、处理 |
| 中间件 | `tower` | 0.4 | 认证、限流层 |
| HTTP 工具 | `tower-http` | 0.5 | CORS、压缩、追踪 |
| HTTP 实现 | `hyper` | 1.1 | 底层 HTTP |

#### 3.2.2 序列化

| 组件 | Crate | 用途 |
|------|-------|------|
| JSON | `serde_json` | 请求/响应序列化 |
| 派生宏 | `serde` | 结构体派生 |

#### 3.2.3 异步运行时

| 组件 | Crate | 用途 |
|------|-------|------|
| 运行时 | `tokio` | 异步任务调度 |

#### 3.2.4 内部依赖

| Crate | 路径 | 用途 |
|-------|------|------|
| wifi-densepose-core | `crates/wifi-densepose-core` | 核心类型、错误、 traits |
| wifi-densepose-config | `crates/wifi-densepose-config` | 配置加载 |
| wifi-densepose-db | `crates/wifi-densepose-db` | 数据持久化 |

### 3.3 参考实现分析 (wifi-densepose-mat)

`wifi-densepose-mat` crate 提供了一套完整的 API 实现，可作为 `wifi-densepose-api` 的参考：

#### 3.3.1 模块结构

```
src/api/
├── mod.rs          # 路由聚合
├── dto.rs          # 数据传输对象 (974 行)
├── handlers.rs     # 请求处理器 (1000+ 行)
├── state.rs        # 应用状态 (291 行)
├── error.rs        # 错误处理 (276 行)
└── websocket.rs    # WebSocket 实现 (330 行)
```

#### 3.3.2 核心类型设计

**AppState** (参考实现):
```rust
#[derive(Clone)]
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

**ApiError** (参考实现):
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

#### 3.3.3 WebSocket 协议设计

**消息类型** (参考实现):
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
    EventStatusChanged { event_id: Uuid, old_status: ..., new_status: ... },
    Heartbeat { timestamp: DateTime<Utc> },
    Error { code: String, message: String },
}
```

**客户端命令**:
```rust
#[derive(Debug, Clone, Deserialize)]
#[serde(tag = "action", rename_all = "snake_case")]
pub enum WebSocketRequest {
    Subscribe { event_id: Uuid },
    Unsubscribe { event_id: Uuid },
    SubscribeAll,
    GetState { event_id: Uuid },
}
```

### 3.4 核心领域类型 (来自 wifi-densepose-core)

`wifi-densepose-api` 将依赖的核心类型：

#### 3.4.1 CSI 数据类型

```rust
// CsiFrame - 信道状态信息帧
pub struct CsiFrame {
    pub id: FrameId,                    // UUID
    pub metadata: CsiMetadata,          // 时间戳、设备、频段等
    pub data: Array2<Complex64>,        // 复数 CSI 数据 [空间流, 子载波]
    pub amplitude: Array2<f64>,         // 幅度
    pub phase: Array2<f64>,             // 相位
}

// CsiMetadata
pub struct CsiMetadata {
    pub timestamp: Timestamp,
    pub device_id: DeviceId,
    pub frequency_band: FrequencyBand,  // 2.4/5/6 GHz
    pub channel: u8,
    pub bandwidth_mhz: u16,
    pub antenna_config: AntennaConfig,
    pub rssi_dbm: i8,
    pub noise_floor_dbm: i8,
    pub sequence_number: u32,
}
```

#### 3.4.2 姿态估计类型

```rust
// PoseEstimate - 姿态估计结果
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,
    pub confidence: Confidence,
    pub latency_ms: f32,
    pub model_version: String,
}

// PersonPose - 单人姿态
pub struct PersonPose {
    pub id: Option<u32>,
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS],  // 17 个关键点 (COCO)
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}

// Keypoint - 关键点
pub struct Keypoint {
    pub keypoint_type: KeypointType,  // Nose, LeftEye, RightShoulder 等
    pub x: f32,
    pub y: f32,
    pub z: Option<f32>,
    pub confidence: Confidence,
}
```

#### 3.4.3 核心 Traits

```rust
// 信号处理器
pub trait SignalProcessor: Send + Sync {
    fn config(&self) -> &SignalProcessorConfig;
    fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    fn force_process(&mut self) -> Result<ProcessedSignal, SignalError>;
}

// 神经网络推理
pub trait NeuralInference: Send + Sync {
    fn is_ready(&self) -> bool;
    fn model_version(&self) -> &str;
    fn load_model(&mut self) -> Result<(), InferenceError>;
    fn infer(&self, signal: &ProcessedSignal) -> Result<PoseEstimate, InferenceError>;
    fn infer_batch(&self, signals: &[ProcessedSignal]) -> Result<Vec<PoseEstimate>, InferenceError>;
}

// 数据存储
pub trait DataStore: Send + Sync {
    fn is_connected(&self) -> bool;
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    fn query_pose_estimates(&self, options: &QueryOptions) -> Result<Vec<PoseEstimate>, StorageError>;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 Crate 文件

| 文件 | 行数 | 内容 | 状态 |
|------|------|------|------|
| `src/lib.rs` | 1 | 占位注释 | Stub |
| `Cargo.toml` | 14 | 包配置，无依赖 | Stub |
| `README.md` | 71 | 功能规划文档 | 文档 |

### 4.2 依赖 Crate 关键文件

#### 4.2.1 wifi-densepose-core (核心类型)

| 文件 | 行数 | 内容 |
|------|------|------|
| `src/lib.rs` | 116 | 模块导出、常量定义 |
| `src/types.rs` | 1000+ | CsiFrame, PoseEstimate, Keypoint 等 |
| `src/traits.rs` | 626 | SignalProcessor, NeuralInference, DataStore |
| `src/error.rs` | 506 | CoreError, SignalError, InferenceError, StorageError |
| `src/utils.rs` | - | 工具函数 |

#### 4.2.2 wifi-densepose-mat (参考实现)

| 文件 | 行数 | 内容 |
|------|------|------|
| `src/api/mod.rs` | 85 | 路由定义、端点聚合 |
| `src/api/dto.rs` | 1000+ | 请求/响应 DTO |
| `src/api/handlers.rs` | 1000+ | HTTP 处理器 |
| `src/api/state.rs` | 291 | AppState、共享状态 |
| `src/api/error.rs` | 276 | ApiError、错误映射 |
| `src/api/websocket.rs` | 330 | WebSocket 处理 |

#### 4.2.3 wifi-densepose-config (配置)

| 文件 | 行数 | 内容 |
|------|------|------|
| `src/lib.rs` | 1 | 占位注释 |

#### 4.2.4 wifi-densepose-db (数据库)

| 文件 | 行数 | 内容 |
|------|------|------|
| `src/lib.rs` | 1 | 占位注释 |

### 4.3 工作区配置

| 文件 | 内容 |
|------|------|
| `Cargo.toml` (workspace root) | 工作区成员定义、共享依赖版本 |
| `docs/adr/ADR-001-workspace-structure.md` | 架构决策记录 |

---

## 5. 依赖与外部交互

### 5.1 当前依赖状态

**wifi-densepose-api 当前依赖**: 无 (`[dependencies]` 为空)

### 5.2 工作区共享依赖 (预期使用)

根据根 `Cargo.toml` `[workspace.dependencies]`：

#### 5.2.1 Web 框架依赖

```toml
axum = { version = "0.7", features = ["ws", "macros"] }
tower = { version = "0.4", features = ["full"] }
tower-http = { version = "0.5", features = ["cors", "trace", "compression-gzip"] }
hyper = { version = "1.1", features = ["full"] }
```

#### 5.2.2 序列化依赖

```toml
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

#### 5.2.3 异步运行时

```toml
tokio = { version = "1.35", features = ["full"] }
```

#### 5.2.4 工具依赖

```toml
tracing = "0.1"                    # 日志追踪
uuid = "1.0"                       # UUID (需添加)
chrono = "0.4"                     # 时间处理 (需添加)
thiserror = "1.0"                  # 错误派生
anyhow = "1.0"                     # 错误处理
```

#### 5.2.5 内部 Crate 依赖

```toml
wifi-densepose-core = { version = "0.3.0", path = "crates/wifi-densepose-core" }
wifi-densepose-config = { version = "0.3.0", path = "crates/wifi-densepose-config" }
wifi-densepose-db = { version = "0.3.0", path = "crates/wifi-densepose-db" }
```

### 5.3 外部系统交互

#### 5.3.1 客户端交互

| 协议 | 用途 | 数据格式 |
|------|------|---------|
| HTTP REST | 查询、控制 | JSON |
| WebSocket | 实时数据流 | JSON (tagged enum) |

#### 5.3.2 内部 Crate 交互

```
┌─────────────────────────────────────────────────────────────┐
│                    wifi-densepose-api                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   REST API   │  │  WebSocket   │  │  Middleware  │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼─────────────────┼─────────────────┼──────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│                   wifi-densepose-core                       │
│         (CsiFrame, PoseEstimate, Traits, Errors)            │
└─────────────────────────────────────────────────────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────┐    ┌──────────────┐    ┌──────────────┐
│   Signal    │    │     NN       │    │     DB       │
│ Processing  │    │  Inference   │    │  Persistence │
└─────────────┘    └──────────────┘    └──────────────┘
```

### 5.4 运行时交互流程

#### 5.4.1 CSI 数据摄取流程

```
Client          API Layer              Core              Signal
  │                │                    │                │
  │ POST /api/v1/csi                   │                │
  │───────────────>│                   │                │
  │                │  CsiFrame         │                │
  │                │──────────────────>│                │
  │                │                   │  push_frame()  │
  │                │                   │───────────────>│
  │                │                   │                │
  │  200 OK        │                   │                │
  │<───────────────│                   │                │
```

#### 5.4.2 姿态查询流程

```
Client          API Layer              Core              DB
  │                │                    │                │
  │ GET /api/v1/poses                   │                │
  │───────────────>│                   │                │
  │                │  query_pose_estimates()             │
  │                │────────────────────────────────────>│
  │                │                   │                │
  │                │  Vec<PoseEstimate>                 │
  │                │<────────────────────────────────────│
  │                │                   │                │
  │  JSON Response │                   │                │
  │<───────────────│                   │                │
```

#### 5.4.3 WebSocket 实时流

```
Client          API Layer              State           Broadcast
  │                │                    │                │
  │ WS /ws/poses   │                   │                │
  │───────────────>│                   │                │
  │                │  subscribe()      │                │
  │                │──────────────────>│                │
  │                │                   │                │
  │                │<──────────────────│  broadcast()   │
  │                │                   │<───────────────│
  │  WebSocketMessage                   │                │
  │<───────────────│                   │                │
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 实现风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| 完全未实现 | 🔴 高 | crate 处于 stub 状态，无实际代码 |
| 依赖缺失 | 🔴 高 | Cargo.toml 未声明任何依赖 |
| 无测试覆盖 | 🟡 中 | 无任何单元测试或集成测试 |
| 文档过时 | 🟡 中 | README 描述的是计划功能，非实际状态 |

#### 6.1.2 架构风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| 与 mat API 重复 | 🟡 中 | `wifi-densepose-mat` 已实现类似功能，需明确区分职责 |
| 依赖 crate 未实现 | 🟡 中 | `wifi-densepose-config` 和 `wifi-densepose-db` 也是 stub |
| 配置/DB 耦合 | 🟡 中 | 需要 config 和 db crate 就绪才能完整运行 |

### 6.2 边界条件

#### 6.2.1 预期边界

根据参考实现和架构设计，API 应处理以下边界：

| 边界条件 | 预期行为 |
|---------|---------|
| 高并发连接 | 使用 `tower` 限流，防止资源耗尽 |
| 大 CSI 数据 | 流式处理或分块上传 |
| WebSocket 慢客户端 | 使用 `broadcast::channel`，支持 lag 检测 |
| 模型未加载 | 返回 503 Service Unavailable |
| 无效 CSI 数据 | 返回 400 Bad Request，带验证错误详情 |

#### 6.2.2 当前边界

当前 crate 无任何边界处理（stub 状态）。

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **实现基础框架**
   ```rust
   // 建议首先实现的基础结构
   pub struct ApiServer {
       config: ApiConfig,
       state: Arc<AppState>,
   }
   
   impl ApiServer {
       pub async fn run(self) -> anyhow::Result<()> {
           let app = Router::new()
               .route("/api/v1/health", get(health_handler))
               .route("/api/v1/poses", get(poses_handler))
               .with_state(self.state);
           
           axum::serve(listener, app).await?;
           Ok(())
       }
   }
   ```

2. **添加依赖声明**
   ```toml
   [dependencies]
   axum = { workspace = true, features = ["ws", "macros"] }
   tokio = { workspace = true }
   serde = { workspace = true }
   serde_json = { workspace = true }
   tracing = { workspace = true }
   wifi-densepose-core = { workspace = true }
   ```

3. **实现健康检查端点**
   - 作为最小可用功能 (MVP)
   - 验证服务启动和依赖连接

#### 6.3.2 中期改进（中优先级）

1. **参考 mat API 提取通用代码**
   - 将 `wifi-densepose-mat/src/api/` 中的通用模式提取到本 crate
   - 如：错误处理、WebSocket 订阅管理、DTO 模式

2. **实现核心端点**
   - `GET /api/v1/health` - 健康检查
   - `GET /api/v1/poses` - 姿态查询
   - `POST /api/v1/csi` - CSI 摄取

3. **添加中间件**
   - CORS 支持
   - 请求日志 (tracing)
   - 基础速率限制

#### 6.3.3 长期改进（低优先级）

1. **WebSocket 实时流**
   - 实现 `/ws/poses` 端点
   - 客户端订阅过滤
   - 心跳机制

2. **OpenAPI 文档**
   - 集成 `utoipa` 自动生成 OpenAPI 规范
   - Swagger UI 端点

3. **认证授权**
   - Token-based 认证中间件
   - API 密钥管理

4. **性能优化**
   - 连接池
   - 响应压缩
   - 缓存策略

### 6.4 与 wifi-densepose-mat 的协作建议

考虑到 `wifi-densepose-mat` 已实现完整 API，建议：

| 方案 | 描述 | 优缺点 |
|------|------|--------|
| **A: 提取通用库** | 将 mat API 的通用部分提取到本 crate，mat 依赖本 crate | 复用代码，需重构 mat |
| **B: mat 作为参考** | 本 crate 独立实现，参考 mat 的设计模式 | 独立演进，可能重复代码 |
| **C: 合并职责** | 取消本 crate，将 API 功能完全由 mat 承担 | 简化架构，但 mat 变臃肿 |

**推荐方案 A**：提取通用 HTTP 基础设施（错误处理、WebSocket 管理、DTO 模式）到 `wifi-densepose-api`，让 `wifi-densepose-mat` 专注于 MAT 领域逻辑。

---

## 7. 总结

### 7.1 当前状态

`wifi-densepose-api` crate 目前是一个 **占位 stub**，仅包含文档注释和包配置，未实现任何实际功能。其 `[dependencies]` 为空，无法编译出可用代码。

### 7.2 预期价值

根据架构设计，该 crate 应成为 WiFi-DensePose 系统的 **通用 HTTP 服务边界**，提供：
- REST API 用于查询和控制
- WebSocket 用于实时数据流
- 可复用的 HTTP 基础设施

### 7.3 关键依赖

| 依赖项 | 状态 | 阻塞程度 |
|--------|------|---------|
| `wifi-densepose-core` | ✅ 已实现 | 无阻塞 |
| `wifi-densepose-config` | ❌ Stub | 配置加载需实现 |
| `wifi-densepose-db` | ❌ Stub | 数据持久化需实现 |

### 7.4 下一步行动建议

1. **立即**: 添加基础依赖到 `Cargo.toml`
2. **本周**: 实现健康检查端点作为 MVP
3. **本月**: 参考 `wifi-densepose-mat` 实现核心 REST 端点
4. **下月**: 实现 WebSocket 实时流

---

*文档结束*
