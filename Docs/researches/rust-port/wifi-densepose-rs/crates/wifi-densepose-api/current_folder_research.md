# wifi-densepose-api 深度研究文档

> **研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api`  
> **研究时间**: 2026-04-05  
> **执行器**: kimi (k2p5)  
> **仓库根目录**: `/home/sansha/Github/RuView`

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-api` 是 WiFi-DensePose 系统的 **REST API 边界层**，设计目标是为整个姿态估计系统提供 HTTP/WebSocket 服务接口。根据架构设计文档 ADR-001，该 crate 属于 workspace 中的 **API 服务层**，负责：

- 对外暴露 RESTful HTTP 端点，供客户端查询姿态估计结果
- 提供 WebSocket 实时数据流，支持前端实时展示
- 接收并处理原始 CSI (Channel State Information) 帧数据
- 管理扫描区域 (scan zones) 和模型配置

### 1.2 当前状态

**关键发现**: 该 crate 目前处于 **Stub 状态**（空壳实现），尚未实现具体功能。

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs
//! WiFi-DensePose REST API (stub)
```

整个 crate 仅包含一个空的 lib.rs 文件，没有任何实际代码实现。这是一个 **占位符 crate**，用于预留 API 层的接口位置。

### 1.3 与相关 crate 的关系

```
Workspace 结构:
├── wifi-densepose-core          # 核心类型和 trait (已实现)
├── wifi-densepose-signal        # 信号处理 (已实现，含 RuVector 集成)
├── wifi-densepose-nn            # 神经网络推理 (部分实现)
├── wifi-densepose-api           # REST API (本 crate，Stub 状态) ⭐
├── wifi-densepose-db            # 数据库层 (Stub 状态)
├── wifi-densepose-config        # 配置管理 (Stub 状态)
├── wifi-densepose-sensing-server # 感知服务器 (已实现，实际承载 API 功能)
└── ...
```

**重要观察**: 实际的 API 功能目前由 `wifi-densepose-sensing-server` crate 承担，该服务器使用 Axum 框架实现了完整的 HTTP/WebSocket 服务。

---

## 2. 功能点目的

### 2.1 设计目标功能

根据 README.md 和 ADR-001，该 crate 计划实现以下功能：

| 功能类别 | 具体功能 | 优先级 |
|---------|---------|--------|
| **REST API** | 健康检查 (`/api/v1/health`) | P0 |
| | 姿态查询 (`/api/v1/poses`) | P0 |
| | CSI 数据接收 (`/api/v1/csi`) | P0 |
| | 扫描区域管理 (`/api/v1/zones`) | P1 |
| **WebSocket** | 实时姿态流 (`/ws/poses`) | P0 |
| | 实时生命体征流 (`/ws/vitals`) | P1 |
| **中间件** | Token 认证 | P1 |
| | 速率限制 | P2 |
| | CORS 支持 | P1 |
| **文档** | OpenAPI 自动生成 | P2 |

### 2.2 技术选型

根据 `Cargo.toml` 和 workspace 依赖：

- **Web 框架**: Axum (v0.7) - Tokio 生态的异步 Web 框架
- **中间件**: Tower (v0.4) - 服务组合和中间件
- **HTTP 工具**: Tower-HTTP (v0.5) - CORS、压缩、追踪等
- **序列化**: Serde (v1.0) - JSON 序列化
- **运行时**: Tokio (v1.35) - 异步运行时

---

## 3. 具体技术实现

### 3.1 当前实现状态

**完全未实现**。代码库仅包含：

```rust
// src/lib.rs - 唯一源文件
//! WiFi-DensePose REST API (stub)
```

**Cargo.toml 配置**:

```toml
[package]
name = "wifi-densepose-api"
version.workspace = true      # 继承: 0.3.0
edition.workspace = true      # 继承: 2021
description = "REST API for WiFi-DensePose"
license.workspace = true
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true
documentation.workspace = true
keywords = ["wifi", "api", "rest", "densepose", "websocket"]
categories = ["web-programming::http-server", "science"]
readme = "README.md"

[dependencies]
# 当前无任何依赖声明
```

**注意**: `[dependencies]` 节为空，没有声明任何依赖项。

### 3.2 参考实现：wifi-densepose-sensing-server

由于本 crate 为 stub，实际 API 功能由 `wifi-densepose-sensing-server` 实现。以下是该实现的关键技术细节，可作为本 crate 开发的参考：

#### 3.2.1 服务器架构

```rust
// wifi-densepose-sensing-server/src/main.rs

// 核心依赖
use axum::{
    extract::{
        ws::{Message, WebSocket, WebSocketUpgrade},
        Path, State,
    },
    response::{Html, IntoResponse, Json},
    routing::{delete, get, post},
    Router,
};
use tokio::net::UdpSocket;
use tokio::sync::{broadcast, RwLock};
use tower_http::services::ServeDir;
```

#### 3.2.2 数据流架构

```
ESP32/Windows WiFi → UDP/TCP → sensing-server → WebSocket → Frontend
                           ↓
                    Signal Processing (wifi-densepose-signal)
                           ↓
                    Pose Estimation / Vital Signs
```

#### 3.2.3 核心数据结构

**感知更新消息** (WebSocket 广播格式):

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
struct SensingUpdate {
    #[serde(rename = "type")]
    msg_type: String,           // "sensing_update"
    timestamp: f64,
    source: String,             // 数据来源标识
    tick: u64,
    nodes: Vec<NodeInfo>,
    features: FeatureInfo,      // CSI 特征
    classification: ClassificationInfo,  // 分类结果
    signal_field: SignalField,  // 信号场可视化
    vital_signs: Option<VitalSigns>,     // 生命体征
    enhanced_motion: Option<serde_json::Value>,
    enhanced_breathing: Option<serde_json::Value>,
    posture: Option<String>,    // 姿态分类
    signal_quality_score: Option<f64>,
    quality_verdict: Option<String>,
    bssid_count: Option<usize>,
    pose_keypoints: Option<Vec<[f64; 4]>>,  // 姿态关键点
    model_status: Option<serde_json::Value>,
    persons: Option<Vec<PersonDetection>>,  // 多人体检测
    estimated_persons: Option<usize>,
    node_features: Option<Vec<PerNodeFeatureInfo>>,
}
```

**特征信息**:

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
struct FeatureInfo {
    mean_rssi: f64,
    variance: f64,
    motion_band_power: f64,
    breathing_band_power: f64,
    dominant_freq_hz: f64,
    change_points: usize,
    spectral_power: f64,
}
```

**分类信息**:

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
struct ClassificationInfo {
    motion_level: String,       // "absent" | "present_still" | "present_moving" | "active"
    presence: bool,
    confidence: f64,
}
```

#### 3.2.4 WebSocket 处理流程

```rust
// WebSocket 升级处理
async fn ws_sensing_handler(
    ws: WebSocketUpgrade,
    State(state): State<SharedState>,
) -> impl IntoResponse {
    ws.on_upgrade(|socket| handle_ws_client(socket, state))
}

// 客户端连接处理
async fn handle_ws_client(mut socket: WebSocket, state: SharedState) {
    let mut rx = {
        let s = state.read().await;
        s.tx.subscribe()  // 订阅广播通道
    };

    loop {
        tokio::select! {
            msg = rx.recv() => {
                match msg {
                    Ok(json) => {
                        if socket.send(Message::Text(json.into())).await.is_err() {
                            break;
                        }
                    }
                    Err(_) => break,
                }
            }
            msg = socket.recv() => {
                match msg {
                    Some(Ok(Message::Close(_))) | None => break,
                    _ => {}
                }
            }
        }
    }
}
```

#### 3.2.5 特征提取算法

**子载波重要性加权** (RuVector Phase 1):

```rust
fn compute_subcarrier_importance_weights(sensitivity: &[f64]) -> Vec<f64> {
    let max_sens = sensitivity.iter().cloned().fold(f64::NEG_INFINITY, f64::max).max(1e-9);
    
    // 计算中位数
    let mut sorted = sensitivity.to_vec();
    sorted.sort_by(|a, b| a.partial_cmp(b).unwrap_or(std::cmp::Ordering::Equal));
    let median = sorted[sorted.len() / 2];

    sensitivity
        .iter()
        .map(|&s| {
            if s >= median {
                1.0 + (s / max_sens).min(1.0)  // 敏感子载波: 1.0-2.0
            } else {
                0.5  // 不敏感子载波: 0.5
            }
        })
        .collect()
}
```

**运动分数计算**:

```rust
let temporal_motion_score = if let Some(prev_frame) = frame_history.back() {
    let diff_energy: f64 = (0..n_cmp)
        .map(|k| (frame.amplitudes[k] - prev_frame[k]).powi(2))
        .sum::<f64>() / n_cmp as f64;
    let ref_energy = mean_amp * mean_amp + 1e-9;
    (diff_energy / ref_energy).sqrt().clamp(0.0, 1.0)
} else { 0.0 };

// 综合运动分数
let motion_score = (
    temporal_motion_score * 0.4 
    + variance_motion * 0.2 
    + mbp_motion * 0.25 
    + cp_motion * 0.15
).clamp(0.0, 1.0);
```

#### 3.2.6 状态平滑与分类

**EMA 平滑**:

```rust
const MOTION_EMA_ALPHA: f64 = 0.15;  // ~1s 时间常数 @ 10 FPS
const BASELINE_EMA_ALPHA: f64 = 0.003;  // ~30s 时间常数

// 自适应基线跟踪
if raw_motion < smoothed_motion + 0.05 {
    baseline_motion = baseline_motion * (1.0 - BASELINE_EMA_ALPHA)
                    + raw_motion * BASELINE_EMA_ALPHA;
}

// 基线减法 + EMA 平滑
let adjusted = (raw_motion - baseline_motion * 0.7).max(0.0);
smoothed_motion = smoothed_motion * (1.0 - MOTION_EMA_ALPHA)
                + adjusted * MOTION_EMA_ALPHA;
```

**滞后防抖**:

```rust
const DEBOUNCE_FRAMES: u32 = 4;  // ~0.4s @ 10 FPS

if candidate == current_motion_level {
    debounce_counter = 0;
} else if candidate == debounce_candidate {
    debounce_counter += 1;
    if debounce_counter >= DEBOUNCE_FRAMES {
        current_motion_level = candidate;  // 状态转换确认
        debounce_counter = 0;
    }
} else {
    debounce_candidate = candidate;
    debounce_counter = 1;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 crate 文件结构

```
wifi-densepose-api/
├── Cargo.toml          # 包配置 (无依赖)
├── README.md           # 文档 (描述计划功能)
└── src/
    └── lib.rs          # 仅包含 stub 注释
```

### 4.2 相关核心类型定义

**位置**: `wifi-densepose-core/src/types.rs`

```rust
// CSI 帧数据
pub struct CsiFrame {
    pub id: FrameId,
    pub metadata: CsiMetadata,
    pub data: Array2<Complex64>,      // [spatial_streams, subcarriers]
    pub amplitude: Array2<f64>,
    pub phase: Array2<f64>,
}

// 姿态估计结果
pub struct PoseEstimate {
    pub id: FrameId,
    pub timestamp: Timestamp,
    pub source_signal_ids: Vec<FrameId>,
    pub persons: Vec<PersonPose>,
    pub confidence: Confidence,
    pub latency_ms: f32,
    pub model_version: String,
}

// 人体姿态
pub struct PersonPose {
    pub id: Option<u32>,
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS],  // 17 COCO 关键点
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}

// 关键点
pub struct Keypoint {
    pub keypoint_type: KeypointType,  // Nose, LeftEye, RightShoulder, etc.
    pub x: f32,
    pub y: f32,
    pub z: Option<f32>,
    pub confidence: Confidence,
}
```

### 4.3 核心 Trait 定义

**位置**: `wifi-densepose-core/src/traits.rs`

```rust
// 信号处理器
pub trait SignalProcessor: Send + Sync {
    fn config(&self) -> &SignalProcessorConfig;
    fn set_config(&mut self, config: SignalProcessorConfig) -> Result<(), SignalError>;
    fn push_frame(&mut self, frame: CsiFrame) -> Result<(), SignalError>;
    fn try_process(&mut self) -> Result<Option<ProcessedSignal>, SignalError>;
    fn force_process(&mut self) -> Result<ProcessedSignal, SignalError>;
}

// 神经网络推理
pub trait NeuralInference: Send + Sync {
    fn is_ready(&self) -> bool;
    fn load_model(&mut self) -> Result<(), InferenceError>;
    fn infer(&self, signal: &ProcessedSignal) -> Result<PoseEstimate, InferenceError>;
    fn infer_batch(&self, signals: &[ProcessedSignal]) 
        -> Result<Vec<PoseEstimate>, InferenceError>;
}

// 数据存储
pub trait DataStore: Send + Sync {
    fn store_csi_frame(&self, frame: &CsiFrame) -> Result<(), StorageError>;
    fn get_pose_estimate(&self, id: &FrameId) -> Result<PoseEstimate, StorageError>;
    fn query_pose_estimates(&self, options: &QueryOptions) 
        -> Result<Vec<PoseEstimate>, StorageError>;
}
```

### 4.4 参考实现文件

**实际 API 服务器实现**:

- `wifi-densepose-sensing-server/src/main.rs` - 完整的服务器实现 (2000+ 行)
- `wifi-densepose-sensing-server/src/lib.rs` - 库导出 (vital_signs, rvf_container 等)

**信号处理实现**:

- `wifi-densepose-signal/src/lib.rs` - 信号处理库入口
- `wifi-densepose-signal/src/csi_processor.rs` - CSI 处理器
- `wifi-densepose-signal/src/features.rs` - 特征提取
- `wifi-densepose-signal/src/ruvsense/` - RuVector 集成 (pose_tracker, multistatic, field_model)

---

## 5. 依赖与外部交互

### 5.1 Workspace 依赖图

```
wifi-densepose-api (stub)
│
├─► wifi-densepose-core (计划依赖)
│   ├─► ndarray
│   ├─► num-complex
│   ├─► chrono
│   └─► uuid
│
├─► wifi-densepose-config (计划依赖, stub)
├─► wifi-densepose-db (计划依赖, stub)
├─► wifi-densepose-nn (计划依赖)
│   ├─► ort (ONNX Runtime)
│   ├─► tch (PyTorch, optional)
│   └─► candle-core (optional)
│
└─► wifi-densepose-signal (计划依赖)
    ├─► ruvector-mincut
    ├─► ruvector-attn-mincut
    ├─► ruvector-attention
    ├─► ruvector-solver
    ├─► midstreamer-temporal-compare
    └─► midstreamer-attractor
```

### 5.2 外部系统集成

**硬件接口**:
- ESP32 CSI 数据流 (UDP 端口 5005)
- Windows WiFi API (netsh wlan)

**前端交互**:
- WebSocket 端口 8765 (`/ws/sensing`, `/ws/pose`)
- HTTP 端口 8080 (静态文件服务)

**模型格式**:
- RVF (RuVector Format) - 自定义模型容器格式
- ONNX - 标准神经网络格式

### 5.3 RuVector 生态集成

```
ruvector-mincut          # 图割算法
ruvector-attn-mincut     # 注意力加权图割
ruvector-temporal-tensor # 时序张量处理
ruvector-solver          # 求解器
ruvector-attention       # 注意力机制
ruvector-gnn             # 图神经网络
ruvector-crv             # 条件随机场

midstreamer-quic         # QUIC 传输
midstreamer-scheduler    # 调度器
midstreamer-temporal-compare # 时序比较
midstreamer-attractor    # 吸引子模型
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 描述 | 影响 |
|---------|------|------|
| **高** | Crate 完全未实现，仅作为占位符 | 无法直接使用，功能由 sensing-server 临时承担 |
| **中** | 与 sensing-server 功能重叠 | 架构不清晰，可能导致维护困难 |
| **中** | 缺乏依赖声明 | 无法独立编译使用 |
| **低** | 文档与实现不同步 | README 描述的是计划功能而非实际功能 |

### 6.2 架构边界

**当前边界**:
- `wifi-densepose-sensing-server` 实际承担了 API 层职责
- 该 crate 与 sensing-server 存在功能重叠风险

**建议边界划分**:

```
wifi-densepose-api          # 通用 REST API (面向外部客户端)
├── 姿态查询 API
├── CSI 数据接收 API
├── 系统管理 API
└── 通用 WebSocket 流

wifi-densepose-sensing-server  # 专用感知服务器 (面向前端 UI)
├── 实时感知数据流
├── 模型训练/推理接口
├── 设备管理 (ESP32)
└── 静态 UI 文件服务
```

### 6.3 改进建议

#### 6.3.1 短期 (立即执行)

1. **明确 crate 定位**
   - 在 README 中明确说明当前为 stub 状态
   - 添加指向 sensing-server 的参考链接

2. **添加基础依赖**
   ```toml
   [dependencies]
   wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
   axum = { workspace = true }
   tokio = { workspace = true }
   serde = { workspace = true }
   serde_json = { workspace = true }
   tower = { workspace = true }
   tower-http = { workspace = true }
   tracing = { workspace = true }
   ```

3. **定义公共接口**
   - 提取 sensing-server 中的通用类型到本 crate
   - 定义 API 路由配置 trait

#### 6.3.2 中期 (1-2 迭代)

1. **实现基础 REST API**
   ```rust
   // 建议的模块结构
   pub mod routes;      // 路由定义
   pub mod handlers;    // 请求处理器
   pub mod middleware;  // 认证、限流等
   pub mod state;       // 应用状态管理
   pub mod error;       // 错误类型
   ```

2. **实现 WebSocket 支持**
   - 姿态流 (`/ws/poses`)
   - 生命体征流 (`/ws/vitals`)
   - 支持订阅过滤

3. **集成中间件**
   - CORS 配置
   - Token 认证
   - 速率限制

#### 6.3.3 长期 (3+ 迭代)

1. **OpenAPI 文档**
   - 使用 `utoipa` 自动生成 OpenAPI spec
   - 提供 Swagger UI

2. **高级功能**
   - GraphQL 接口 (可选)
   - gRPC 接口 (高性能场景)
   - API 版本管理 (v1, v2)

3. **与 sensing-server 的关系梳理**
   - 将 sensing-server 重构为使用本 crate 的特定实现
   - 或明确划分两者的职责边界

### 6.4 实现参考代码

**建议的 lib.rs 结构**:

```rust
//! WiFi-DensePose REST API
//! 
//! 提供 HTTP REST API 和 WebSocket 实时数据流

#![forbid(unsafe_code)]
#![warn(missing_docs)]

pub mod config;
pub mod error;
pub mod middleware;
pub mod routes;
pub mod server;
pub mod state;
pub mod websocket;

pub use config::ApiConfig;
pub use error::{ApiError, ApiResult};
pub use server::ApiServer;

use wifi_densepose_core::{
    CsiFrame, PoseEstimate, SignalProcessor, NeuralInference, DataStore
};

/// API 服务器构建器
pub struct ServerBuilder {
    config: ApiConfig,
}

impl ServerBuilder {
    pub fn new() -> Self {
        Self { config: ApiConfig::default() }
    }

    pub fn bind(mut self, addr: &str) -> Self {
        self.config.bind_addr = addr.parse().unwrap();
        self
    }

    pub fn with_websocket(mut self, path: &str) -> Self {
        self.config.ws_paths.push(path.to_string());
        self
    }

    pub async fn build(self) -> ApiResult<ApiServer> {
        ApiServer::new(self.config).await
    }
}
```

---

## 7. 总结

`wifi-densepose-api` 是一个 **设计中的 crate**，目前仅包含空壳实现。其设计目标是成为 WiFi-DensePose 系统的 REST API 边界层，但实际功能目前由 `wifi-densepose-sensing-server` 承担。

**关键结论**:
1. 当前状态: Stub/占位符
2. 实际功能位置: `wifi-densepose-sensing-server`
3. 技术栈: Axum + Tower + Tokio
4. 主要依赖: wifi-densepose-core, wifi-densepose-signal
5. 风险: 功能重叠、架构不清晰

**建议行动**:
1. 明确 crate 定位，与 sensing-server 划分职责
2. 逐步从 sensing-server 提取通用 API 功能
3. 完善依赖声明和基础接口定义
