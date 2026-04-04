# wifi-densepose-api 研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api`  
**执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05  
**文档类型**: 代码实现研究

---

## 1. 场景与职责

### 1.1 定位与角色

`wifi-densepose-api` crate 是 WiFi-DensePose Rust 项目中的一个**占位/存根 (stub) crate**，其设计目标是为 WiFi-DensePose 系统提供 REST API 接口，但目前**尚未实现任何实际功能**。

从 workspace 架构来看：
- 该 crate 位于 workspace 成员列表中 (`Cargo.toml` line 7)
- 当前版本为 0.3.0 (继承 workspace 版本)
- 被设计为独立的 HTTP API 服务层

### 1.2 与相邻 crate 的职责对比

| Crate | 职责 | 状态 |
|-------|------|------|
| `wifi-densepose-sensing-server` | 提供完整的 Axum HTTP/WebSocket 服务，包括 CSI 数据处理、姿态估计、模型管理等 | **已实现** |
| `wifi-densepose-cli` | 命令行工具入口，提供 mat 模块执行等功能 | **已实现** |
| `wifi-densepose-api` | 设计目标为 REST API 服务，但目前仅为 stub | **未实现** |
| `wifi-densepose-core` | 核心类型定义、traits、错误处理 | **已实现** |

### 1.3 实际功能承担者

当前项目中，REST API 功能实际上由 **`wifi-densepose-sensing-server`** crate 承担：
- HTTP 服务器 (Axum)
- WebSocket 实时数据流
- RESTful API 端点 (`/api/v1/*`)
- 模型管理 API
- 训练 API
- 录制管理 API

---

## 2. 功能点目的

### 2.1 设计目标功能 (根据 Cargo.toml 和 lib.rs 推断)

根据 `Cargo.toml` 中的元数据：

```toml
description = "REST API for WiFi-DensePose"
keywords = ["wifi", "api", "rest", "densepose", "websocket"]
categories = ["web-programming::http-server", "science"]
```

该 crate 的设计目标包括：

1. **REST API 服务**: 提供 HTTP 端点供外部客户端访问 WiFi-DensePose 功能
2. **WebSocket 支持**: 实时推送感知数据流
3. **姿态估计查询**: 获取当前检测到的姿态数据
4. **系统状态监控**: 健康检查、指标收集

### 2.2 实际实现状态

当前 `src/lib.rs` 仅包含一行文档注释：

```rust
//! WiFi-DensePose REST API (stub)
```

**无任何实际代码实现**。

---

## 3. 具体技术实现

### 3.1 当前实现

**无实现**。该 crate 是一个纯粹的占位符。

### 3.2 预期技术架构 (基于项目上下文推断)

如果完整实现，该 crate 可能会包含以下技术组件：

#### 3.2.1 Web 框架
基于 workspace 依赖配置，预期使用：
- **Axum** (`axum = { version = "0.7", features = ["ws", "macros"] }`)
- **Tower** (`tower = { version = "0.4", features = ["full"] }`)
- **Tower-HTTP** (`tower-http = { version = "0.5", features = ["cors", "trace", "compression-gzip"] }`)

#### 3.2.2 依赖的核心类型
从 `wifi-densepose-core` 导入：
- `CsiFrame` - CSI 帧数据
- `PoseEstimate` - 姿态估计结果
- `PersonPose` - 单人姿态
- `Keypoint` - 关键点
- `CoreError` - 错误类型

#### 3.2.3 预期的 API 端点设计
参考 `wifi-densepose-sensing-server` 的实现，预期的 API 可能包括：

**健康检查端点**:
- `GET /health/live` - 存活检查
- `GET /health/ready` - 就绪检查
- `GET /health/system` - 系统健康状态

**姿态估计端点**:
- `GET /api/v1/pose/current` - 获取当前姿态
- `GET /api/v1/pose/stats` - 姿态统计信息
- `GET /api/v1/pose/zones` - 区域状态

**模型管理端点**:
- `GET /api/v1/models` - 列出模型
- `POST /api/v1/models/load` - 加载模型
- `POST /api/v1/models/unload` - 卸载模型

**WebSocket 端点**:
- `WS /ws/sensing` - 感知数据流
- `WS /ws/pose` - 姿态数据流

---

## 4. 关键代码路径与文件引用

### 4.1 本 crate 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-api/
├── Cargo.toml          # 包配置，无依赖
├── README.md           # 文档
└── src/
    └── lib.rs          # 仅包含 stub 注释 (1 行)
```

### 4.2 相关文件引用

由于本 crate 为 stub，实际 API 功能请参考以下文件：

| 功能 | 实际实现位置 |
|------|-------------|
| HTTP 服务器 | `wifi-densepose-sensing-server/src/main.rs` |
| REST API 端点 | `wifi-densepose-sensing-server/src/main.rs` lines 2037-2722 |
| 训练 API | `wifi-densepose-sensing-server/src/training_api.rs` |
| WebSocket 处理 | `wifi-densepose-sensing-server/src/main.rs` lines 1865-2035 |
| 核心类型 | `wifi-densepose-core/src/types.rs` |
| 错误类型 | `wifi-densepose-core/src/error.rs` |

### 4.3 关键类型定义引用

**姿态相关类型** (`wifi-densepose-core/src/types.rs`):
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
    pub keypoints: [Option<Keypoint>; MAX_KEYPOINTS],  // 17 keypoints (COCO format)
    pub bounding_box: Option<BoundingBox>,
    pub confidence: Confidence,
}

pub struct Keypoint {
    pub keypoint_type: KeypointType,  // Nose, LeftEye, RightEye, etc.
    pub x: f32,
    pub y: f32,
    pub z: Option<f32>,
    pub confidence: Confidence,
}
```

**CSI 相关类型**:
```rust
pub struct CsiFrame {
    pub id: FrameId,
    pub metadata: CsiMetadata,
    pub data: Array2<Complex64>,
    pub amplitude: Array2<f64>,
    pub phase: Array2<f64>,
}
```

---

## 5. 依赖与外部交互

### 5.1 当前依赖

`Cargo.toml` 中 `[dependencies]` 部分**完全为空**，无任何依赖声明。

### 5.2 预期依赖 (基于设计目标推断)

如果完整实现，预期依赖包括：

| 依赖 | 用途 | Workspace 中版本 |
|------|------|-----------------|
| `axum` | Web 框架 | 0.7 |
| `tokio` | 异步运行时 | 1.35 |
| `serde` | 序列化 | 1.0 |
| `serde_json` | JSON 处理 | 1.0 |
| `tracing` | 日志追踪 | 0.1 |
| `wifi-densepose-core` | 核心类型 | 0.3.0 (path) |
| `wifi-densepose-signal` | 信号处理 | 0.3.0 (path) |
| `wifi-densepose-nn` | 神经网络推理 | 0.3.0 (path) |

### 5.3 外部交互

当前无外部交互。

预期设计中的外部交互：
1. **HTTP 客户端** - 接收 REST API 请求
2. **WebSocket 客户端** - 推送实时数据流
3. **内部 crates** - 通过 `wifi-densepose-core` 类型进行数据交换

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 功能缺失风险
- **风险**: 该 crate 完全未实现，任何依赖它的代码都会失败
- **影响**: 中等 (有 `wifi-densepose-sensing-server` 作为替代)

#### 6.1.2 架构重复风险
- **风险**: `wifi-densepose-sensing-server` 已经实现了完整的 API 功能，单独维护 `wifi-densepose-api` 可能导致代码重复
- **影响**: 维护成本增加

#### 6.1.3 依赖悬空风险
- **风险**: 该 crate 在 workspace 中被引用，但无实际功能
- **影响**: 构建时间略微增加，造成困惑

### 6.2 边界条件

1. **无输入验证** - 当前无代码，自然无验证
2. **无错误处理** - 当前无代码，自然无错误处理
3. **无性能边界** - 未实现任何处理逻辑

### 6.3 改进建议

#### 6.3.1 方案 A: 删除该 crate
如果 `wifi-densepose-sensing-server` 已经满足所有 API 需求，建议：
1. 从 workspace `Cargo.toml` 中移除该成员
2. 删除整个 `wifi-densepose-api` 目录
3. 更新相关文档

**优点**:
- 减少维护负担
- 消除架构混淆
- 减少构建时间

#### 6.3.2 方案 B: 实现为独立 API 服务
如果需要独立的 API 层 (例如，sensing-server 专注于数据采集，api 专注于对外服务)：

1. **实现基础 HTTP 服务**:
```rust
use axum::{Router, routing::get};

pub async fn serve() -> anyhow::Result<()> {
    let app = Router::new()
        .route("/health", get(health_handler));
    
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
    axum::serve(listener, app).await?;
    Ok(())
}
```

2. **添加必要依赖**:
```toml
[dependencies]
axum = { workspace = true }
tokio = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
tracing = { workspace = true }
wifi-densepose-core = { version = "0.3.0", path = "../wifi-densepose-core" }
anyhow = { workspace = true }
```

3. **实现核心 API 端点** (参考 sensing-server)

#### 6.3.3 方案 C: 合并到 sensing-server
将 `wifi-densepose-api` 作为 `wifi-densepose-sensing-server` 的 lib 模块：

1. 将 api 功能移到 sensing-server 的 `src/api/` 目录
2. 删除独立的 `wifi-densepose-api` crate
3. 在 sensing-server 的 `Cargo.toml` 中添加 lib 目标

### 6.4 推荐行动

**短期**:
1. 在 `README.md` 中明确标注该 crate 为 "STUB - 未实现"
2. 指引用户参考 `wifi-densepose-sensing-server` 获取 API 功能

**中期**:
1. 评估是否真的需要独立的 API crate
2. 如果不需要，执行方案 A (删除)
3. 如果需要，执行方案 B (实现) 或方案 C (合并)

---

## 7. 附录

### 7.1 相关 ADR 参考

根据代码中的 ADR 注释，相关架构决策包括：
- ADR-018: ESP32 CSI 二进制帧格式
- ADR-022: Multi-BSSID pipeline
- ADR-039: ESP32 Edge Vitals
- ADR-040: WASM edge crate
- ADR-047: Motion smoothing & adaptive baseline
- ADR-050: 路径遍历防护

### 7.2 测试状态

该 crate **无任何测试**。

### 7.3 文档状态

- `README.md`: 存在，但内容可能未反映 stub 状态
- `lib.rs`: 仅有一行注释
- 内联文档: 无

---

*文档结束*
