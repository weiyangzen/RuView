# WiFi-DensePose API Crate 深度研究报告

## 研究对象

**目标目录**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api`

**研究范围**: 该 crate 是 WiFi-DensePose 系统的 REST API 层，目前处于 stub 状态，但设计意图明确，作为整个系统的 HTTP 服务接口层。

---

## 1. 场景与职责

### 1.1 架构定位

`wifi-densepose-api` crate 在 WiFi-DensePose Rust 重构项目中承担**系统级 REST API 网关**的角色，位于整体架构的应用层（Application Layer）。其设计目标是为外部客户端提供统一的 HTTP/RESTful 接口，用于：

- **CSI 数据注入**: 接收来自 ESP32 或其他数据源的原始 CSI（Channel State Information）帧数据
- **姿态估计查询**: 获取 WiFi 感知计算出的姿态估计结果
- **系统状态监控**: 查询处理管道状态、模型加载状态、性能指标
- **配置管理**: 动态调整信号处理参数和推理配置

### 1.2 与 Python 原版的对应关系

在 Python 原版代码库中，API 功能分散在以下模块：
- `wifi_densepose/server/` - Flask/FastAPI 实现的 REST 服务器
- `wifi_densepose/websocket/` - WebSocket 实时数据流
- `wifi_densepose/mat/api/` - 灾难响应监控 API

Rust 版本通过 crate 拆分实现了更清晰的关注点分离：
- `wifi-densepose-api`: 通用 REST API（本 crate，当前 stub）
- `wifi-densepose-mat`: 包含完整的 MAT（灾难响应）API 实现
- `wifi-densepose-sensing-server`: 独立的传感服务器，集成 HTTP + WebSocket + UDP

### 1.3 当前状态

该 crate **目前仅为 stub 实现**，仅包含：
```rust
//! WiFi-DensePose REST API (stub)
```

实际 API 功能已在以下 crate 中实现：
1. **`wifi-densepose-mat`** - 完整的 MAT REST API（ADR-001 实现）
2. **`wifi-densepose-sensing-server`** - 传感服务器（含训练 API）
3. **`wifi-densepose-desktop`** - Tauri 命令封装

---

## 2. 功能点目的

### 2.1 设计目标功能（基于 Cargo.toml 和架构推断）

根据 `Cargo.toml` 配置和 workspace 依赖分析，该 crate 计划实现：

| 功能类别 | 具体功能 | 优先级 | 依赖 crate |
|---------|---------|--------|-----------|
| **核心 REST API** | CSI 帧接收端点 (`POST /api/v1/csi/frames`) | P0 | wifi-densepose-core |
| | 姿态估计查询 (`GET /api/v1/poses`) | P0 | wifi-densepose-nn |
| | 处理信号查询 (`GET /api/v1/signals`) | P1 | wifi-densepose-signal |
| **WebSocket 流** | 实时姿态流 (`WS /ws/poses`) | P0 | tokio, axum |
| | CSI 数据流 (`WS /ws/csi`) | P1 | - |
| **系统管理** | 健康检查 (`GET /health`) | P0 | - |
| | 指标端点 (`GET /metrics`) | P1 | - |
| | 配置热更新 (`POST /config`) | P2 | wifi-densepose-config |
| **模型管理** | 模型加载/卸载 | P1 | wifi-densepose-nn |
| | 推理统计查询 | P1 | - |

### 2.2 与 MAT API 的功能区分

`wifi-densepose-mat` 已实现的功能（作为参考）：

```rust
// MAT API 端点（已完整实现）
GET    /api/v1/mat/events              // 灾难事件列表
POST   /api/v1/mat/events              // 创建事件
GET    /api/v1/mat/events/{id}         // 事件详情
GET    /api/v1/mat/events/{id}/zones   // 扫描区域
POST   /api/v1/mat/events/{id}/zones   // 添加区域
GET    /api/v1/mat/events/{id}/survivors // 幸存者列表
GET    /api/v1/mat/events/{id}/alerts  // 警报列表
POST   /api/v1/mat/scan/csi            // CSI 数据注入
POST   /api/v1/mat/scan/control        // 扫描控制
GET    /api/v1/mat/scan/status         // 管道状态
WS     /ws/mat/stream                  // 实时流
```

`wifi-densepose-api` 应提供更底层的通用 API，不绑定于 MAT（灾难响应）领域语义。

---

## 3. 具体技术实现

### 3.1 当前实现状态

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs`

```rust
//! WiFi-DensePose REST API (stub)
```

当前为完全空的 stub，仅包含模块级文档注释。

### 3.2 预期的技术架构

基于 workspace 中其他 crate 的实现模式，该 crate 预期采用以下技术栈：

#### 3.2.1 Web 框架

```toml
# 来自 workspace Cargo.toml
axum = { version = "0.7", features = ["ws", "macros"] }
tower = { version = "0.4", features = ["full"] }
tower-http = { version = "0.5", features = ["cors", "trace", "compression-gzip"] }
hyper = { version = "1.1", features = ["full"] }
```

**技术选型理由**:
- `axum`: Rust 生态中最成熟的异步 Web 框架，与 Tokio 生态深度集成
- WebSocket 支持: 内置 `ws` feature，用于实时姿态流
- CORS 支持: 前端 UI 跨域访问必需
- 压缩: gzip 压缩减少 CSI 数据传输量

#### 3.2.2 核心数据结构

基于 `wifi-densepose-core` 的类型系统：

```rust
// 来自 wifi-densepose-core/src/types.rs

/// CSI 帧 - API 接收的核心数据单元
pub struct CsiFrame {
    pub id: FrameId,                    // UUID v4
    pub metadata: CsiMetadata,          // 时间戳、设备ID、频段等
    pub data: Array2<Complex64>,        // 原始复数 CSI 数据 [空间流, 子载波]
    pub amplitude: Array2<f64>,         // 幅度（预计算）
    pub phase: Array2<f64>,             // 相位（预计算）
}

/// 姿态估计结果 - API 返回的核心数据
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,       // 多个人体姿态
    pub confidence: Confidence,
    pub latency_ms: f32,                // 推理延迟
    pub model_version: String,
}

/// 单人体姿态
pub struct PersonPose {
    pub id: Option<u32>,                // 跟踪ID
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS], // 17个COCO关键点
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}
```

#### 3.2.3 预期的 API 端点设计

基于 MAT API 的实现模式和系统需求，预期的端点结构：

```rust
// 预期的 router 结构（参考 MAT API 实现）
pub fn create_router(state: AppState) -> Router {
    Router::new()
        // CSI 数据端点
        .route("/api/v1/csi/frames", post(push_csi_frame))
        .route("/api/v1/csi/frames/:id", get(get_csi_frame))
        .route("/api/v1/csi/frames", get(query_csi_frames))
        
        // 姿态估计端点
        .route("/api/v1/poses", get(query_poses))
        .route("/api/v1/poses/:id", get(get_pose))
        .route("/api/v1/poses/latest", get(get_latest_pose))
        
        // 处理信号端点
        .route("/api/v1/signals", get(query_signals))
        .route("/api/v1/signals/:id", get(get_signal))
        
        // 系统管理
        .route("/health", get(health_check))
        .route("/metrics", get(get_metrics))
        .route("/config", get(get_config).post(update_config))
        
        // WebSocket
        .route("/ws/poses", get(pose_stream_handler))
        .route("/ws/csi", get(csi_stream_handler))
        
        .with_state(state)
}
```

### 3.4 关键流程（基于参考实现推断）

#### 3.4.1 CSI 数据注入流程

参考 `wifi-densepose-mat/src/api/handlers.rs` 的实现：

```rust
/// Push CSI data into the detection pipeline.
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 1. 验证数据完整性
    if request.amplitudes.len() != request.phases.len() {
        return Err(ApiError::validation(
            "Amplitudes and phases arrays must have equal length",
            Some("amplitudes/phases".to_string()),
        ));
    }
    if request.amplitudes.is_empty() {
        return Err(ApiError::validation(
            "CSI data cannot be empty",
            Some("amplitudes".to_string()),
        ));
    }

    // 2. 获取检测管道并注入数据
    let pipeline = state.detection_pipeline();
    let sample_count = request.amplitudes.len();
    pipeline.add_data(&request.amplitudes, &request.phases);

    // 3. 计算缓冲时长
    let approx_duration = sample_count as f64 / pipeline.config().sample_rate;

    tracing::debug!(samples = sample_count, "Ingested CSI data");

    // 4. 返回确认
    Ok(Json(PushCsiDataResponse {
        accepted: true,
        samples_ingested: sample_count,
        buffer_duration_secs: approx_duration,
    }))
}
```

#### 3.4.2 预期的 AppState 结构

参考 `wifi-densepose-mat/src/api/state.rs`：

```rust
/// Shared application state for the API
#[derive(Clone)]
pub struct AppState {
    inner: Arc<AppStateInner>,
}

struct AppStateInner {
    /// CSI 帧存储（内存或 DB 句柄）
    csi_frames: RwLock<HashMap<Uuid, CsiFrame>>,
    
    /// 姿态估计结果存储
    poses: RwLock<HashMap<Uuid, PoseEstimate>>,
    
    /// 广播通道（WebSocket 实时推送）
    broadcast_tx: broadcast::Sender<WebSocketMessage>,
    
    /// 检测管道（来自 wifi-densepose-signal）
    detection_pipeline: Arc<DetectionPipeline>,
    
    /// 推理引擎（来自 wifi-densepose-nn）
    inference_engine: Arc<dyn NeuralInference>,
    
    /// 数据存储（来自 wifi-densepose-db）
    data_store: Arc<dyn DataStore>,
    
    /// 扫描状态
    scanning: AtomicBool,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 crate 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-api/
├── Cargo.toml          # 包配置（无实际依赖声明）
├── README.md           # 文档
└── src/
    └── lib.rs          # 当前仅为 stub
```

### 4.2 依赖 crate 的关键实现参考

由于本 crate 为 stub，实际 API 功能分布在以下 crate：

#### 4.2.1 MAT API（完整实现参考）

| 文件 | 功能 | 关键代码行数 |
|-----|------|------------|
| `wifi-densepose-mat/src/api/mod.rs` | Router 定义和端点注册 | 85 |
| `wifi-densepose-mat/src/api/handlers.rs` | HTTP 处理器实现 | 1000+ |
| `wifi-densepose-mat/src/api/state.rs` | AppState 和共享状态 | 291 |
| `wifi-densepose-mat/src/api/dto.rs` | 请求/响应 DTO | 1000+ |
| `wifi-densepose-mat/src/api/error.rs` | 错误类型和响应 | 276 |
| `wifi-densepose-mat/src/api/websocket.rs` | WebSocket 处理器 | - |

#### 4.2.2 Sensing Server（生产级实现）

| 文件 | 功能 | 说明 |
|-----|------|------|
| `wifi-densepose-sensing-server/src/main.rs` | 独立服务器 | 1000+ 行，含 UDP + HTTP + WebSocket |
| `wifi-densepose-sensing-server/src/training_api.rs` | 训练 API | 1000+ 行，含实时训练进度流 |

#### 4.2.3 Core Types（数据模型）

| 文件 | 功能 |
|-----|------|
| `wifi-densepose-core/src/types.rs` | CsiFrame, PoseEstimate, PersonPose, Keypoint |
| `wifi-densepose-core/src/traits.rs` | SignalProcessor, NeuralInference, DataStore |
| `wifi-densepose-core/src/error.rs` | CoreError, SignalError, InferenceError |

### 4.3 关键 trait 定义

来自 `wifi-densepose-core/src/traits.rs`：

```rust
/// Signal processor for converting raw CSI frames into processed signals
pub trait SignalProcessor: Send + Sync {
    fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    fn force_process(&mut self) -> Result<ProcessedSignal, SignalError>;
    // ...
}

/// Neural network inference engine for pose estimation
pub trait NeuralInference: Send + Sync {
    fn is_ready(&self) -> bool;
    fn infer(&self, signal: &ProcessedSignal) -> Result<PoseEstimate, InferenceError>;
    fn infer_batch(&self, signals: &[ProcessedSignal]) 
        -> Result<Vec<PoseEstimate>, InferenceError>;
    // ...
}

/// Data storage trait for persisting CSI data and pose estimates
pub trait DataStore: Send + Sync {
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_csi_frame(&self, id: &FrameId) -> Result<CsiFrame, StorageError>;
    fn query_csi_frames(&self, options: &QueryOptions) -> Result<Vec<CsiFrame>, StorageError>;
    fn store_pose_estimate(&self, estimate: &PoseEstimate) -> Result<(), StorageError>;
    // ...
}
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[package]
name = "wifi-densepose-api"
version.workspace = true      # 0.3.0
edition.workspace = true      # 2021
description = "REST API for WiFi-DensePose"
license.workspace = true      # MIT OR Apache-2.0

[dependencies]
# 当前无显式依赖声明
```

**注意**: 当前 `Cargo.toml` 的 `[dependencies]` 节为空，这是 stub 状态的体现。

### 5.2 预期的完整依赖（基于架构设计）

基于 workspace 配置和参考实现，完整实现时需要以下依赖：

```toml
[dependencies]
# Core dependencies (from workspace)
wifi-densepose-core = { workspace = true }
wifi-densepose-signal = { workspace = true }
wifi-densepose-nn = { workspace = true }
wifi-densepose-config = { workspace = true }
wifi-densepose-db = { workspace = true }

# Web framework (from workspace)
axum = { workspace = true, features = ["ws"] }
tokio = { workspace = true, features = ["full"] }
tower = { workspace = true }
tower-http = { workspace = true, features = ["cors", "trace"] }

# Serialization (from workspace)
serde = { workspace = true }
serde_json = { workspace = true }

# Error handling (from workspace)
thiserror = { workspace = true }
anyhow = { workspace = true }

# Observability (from workspace)
tracing = { workspace = true }

# Utilities
uuid = { version = "1.6", features = ["serde", "v4"] }
chrono = { version = "0.4", features = ["serde"] }
```

### 5.3 外部交互图

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-api                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  REST API   │  │  WebSocket  │  │      Health/Metrics     │  │
│  │   (axum)    │  │   (axum)    │  │       (tower-http)      │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
└─────────┼────────────────┼─────────────────────┼────────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                      AppState (Shared)                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Detection   │  │   Neural     │  │      DataStore       │  │
│  │   Pipeline   │  │  Inference   │  │   (wifi-densepose-db)│  │
│  │(densepose-  │  │ (densepose-nn)│  │                      │  │
│  │   signal)    │  │              │  │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
          │                │                     │
          ▼                ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                     External Systems                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   ESP32      │  │  PostgreSQL  │  │    Prometheus        │  │
│  │  (UDP/CSI)   │  │   / SQLite   │  │    (metrics)         │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 5.4 与 Desktop 应用的交互

`wifi-densepose-desktop` 通过 Tauri 命令管理 sensing-server 进程：

```rust
// wifi-densepose-desktop/src/commands/server.rs
#[tauri::command]
pub async fn start_server(
    app: AppHandle,
    config: ServerConfig,
    state: State<'_, AppState>,
) -> Result<ServerStartResult, String> {
    // 1. 查找服务器二进制文件
    let server_path = find_server_binary(&app, config.server_path.as_deref())?;
    
    // 2. 构建命令行参数
    let mut cmd = Command::new(&server_path);
    if let Some(port) = config.http_port {
        cmd.args(["--http-port", &port.to_string()]);
    }
    // ...
    
    // 3. 启动子进程
    let child = cmd.spawn()?;
    // ...
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 实现缺失风险（高）

| 风险项 | 严重程度 | 说明 |
|-------|---------|------|
| 完全 stub 实现 | 高 | crate 无法独立使用，功能分散在其他 crate |
| 无单元测试 | 高 | 无法验证 API 契约 |
| 无集成测试 | 中 | 无法验证端到端流程 |
| 文档不完整 | 中 | 仅模块级文档，无 API 文档 |

#### 6.1.2 架构风险（中）

| 风险项 | 严重程度 | 说明 |
|-------|---------|------|
| 功能重复 | 中 | MAT API 和 sensing-server 已实现类似功能 |
| 职责不清 | 中 | 与 wifi-densepose-mat 的 API 边界模糊 |
| 依赖循环风险 | 低 | 需避免与高层 crate 形成循环依赖 |

### 6.2 边界条件

#### 6.2.1 性能边界

基于参考实现分析：

| 指标 | 边界值 | 说明 |
|-----|-------|------|
| CSI 帧大小 | MAX_SUBCARRIERS = 256 | 来自 core 常量定义 |
| 关键点数量 | MAX_KEYPOINTS = 17 | COCO 格式标准 |
| WebSocket 广播 | broadcast_capacity = 1024 | 参考 MAT 配置 |
| 最大事件数 | max_events = 1000 | 参考 MAT 配置 |
| 单事件幸存者 | max_survivors_per_event = 10000 | 参考 MAT 配置 |

#### 6.2.2 数据验证边界

```rust
// 来自 MAT API 的验证模式
if request.latitude < -90.0 || request.latitude > 90.0 {
    return Err(ApiError::validation("Latitude must be between -90 and 90", ...));
}
if request.longitude < -180.0 || request.longitude > 180.0 {
    return Err(ApiError::validation("Longitude must be between -180 and 180", ...));
}
```

### 6.3 改进建议

#### 6.3.1 短期（立即实施）

1. **明确 crate 定位**
   - 决策：该 crate 是提供通用 API 还是专注于特定领域？
   - 建议：如果 MAT API 已满足需求，可考虑废弃或重命名为 `wifi-densepose-api-common`

2. **提取公共组件**
   ```rust
   // 建议：将 MAT API 中的通用组件提取到本 crate
   pub mod dto;        // 公共 DTO
   pub mod error;      // 公共错误类型
   pub mod state;      // 公共 AppState trait
   pub mod websocket;  // WebSocket 基础设施
   ```

3. **添加基础依赖**
   ```toml
   [dependencies]
   wifi-densepose-core = { workspace = true }
   axum = { workspace = true, features = ["ws"] }
   tokio = { workspace = true }
   serde = { workspace = true }
   ```

#### 6.3.2 中期（1-2 周）

1. **实现核心端点**
   - `POST /api/v1/csi/frames` - CSI 数据接收
   - `GET /api/v1/poses` - 姿态查询
   - `GET /health` - 健康检查
   - `WS /ws/poses` - 实时姿态流

2. **统一错误处理**
   ```rust
   // 参考 MAT API 的错误设计
   pub enum ApiError {
       NotFound { resource_type: String, id: String },
       ValidationError { message: String, field: Option<String> },
       InvalidState { message: String, current_state: String },
       // ...
   }
   ```

3. **添加 OpenAPI 文档**
   ```rust
   /// List all disaster events.
   ///
   /// # OpenAPI Specification
   ///
   /// ```yaml
   /// /api/v1/mat/events:
   ///   get:
   ///     summary: List disaster events
   ///     tags: [Events]
   /// ```
   ```

#### 6.3.3 长期（1 个月）

1. **与 sensing-server 整合**
   - 将 sensing-server 的 HTTP 功能迁移到本 crate
   - sensing-server 专注于 UDP 数据接收和实时处理

2. **API 网关模式**
   ```
   Client -> wifi-densepose-api (网关)
                ├── /mat/* -> wifi-densepose-mat
                ├── /sensing/* -> wifi-densepose-sensing-server
                └── /train/* -> wifi-densepose-train
   ```

3. **性能优化**
   - 添加请求批处理（batching）
   - 实现 CSI 数据流压缩
   - 添加 Redis 缓存层

### 6.4 测试策略建议

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    // 1. 单元测试：DTO 序列化/反序列化
    #[test]
    fn test_csi_frame_request_deserialize() {
        let json = r#"{"amplitudes": [0.5, 0.6], "phases": [0.1, -0.2]}"#;
        let req: PushCsiDataRequest = serde_json::from_str(json).unwrap();
        assert_eq!(req.amplitudes.len(), 2);
    }
    
    // 2. 集成测试：端到端 API 调用
    #[tokio::test]
    async fn test_push_csi_data() {
        let app = create_test_app();
        let response = app
            .oneshot(Request::builder()
                .method("POST")
                .uri("/api/v1/csi/frames")
                .body(Body::from(json!({"amplitudes": [], "phases": []}).to_string()))
                .unwrap())
            .await
            .unwrap();
        assert_eq!(response.status(), StatusCode::BAD_REQUEST);
    }
}
```

---

## 7. 总结

`wifi-densepose-api` crate 目前处于 **stub 状态**，其设计目标是为 WiFi-DensePose 系统提供 REST API 接口。然而，实际 API 功能已在以下 crate 中实现：

1. **`wifi-densepose-mat`** - 完整的 MAT（灾难响应）REST API
2. **`wifi-densepose-sensing-server`** - 传感服务器（含训练 API）
3. **`wifi-densepose-desktop`** - Tauri 命令封装

**关键发现**:
- 该 crate 的 Cargo.toml 仅包含元数据，无实际依赖
- 唯一的源文件 `src/lib.rs` 仅包含文档注释
- 参考实现（MAT API）提供了完整的设计模式
- 存在功能重复和职责不清的架构风险

**建议行动**:
1. 明确 crate 定位：通用 API 网关 vs 领域特定 API
2. 如决定继续开发，参考 MAT API 的实现模式
3. 考虑与 sensing-server 的功能整合
4. 优先实现核心端点：CSI 注入、姿态查询、健康检查

---

*研究完成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
