# WiFi-DensePose API Crate 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src`  
> **研究日期**: 2026-04-05  
> **执行器**: kimi (k2p5)  
> **文档类型**: 代码实现研究

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-api` crate 是 WiFi-DensePose 系统的 **REST API 层边界服务**，负责提供 HTTP/WebSocket 接口供外部客户端与 WiFi-DensePose 系统进行交互。

**当前状态**: 该 crate 目前是一个 **Stub（占位实现）**，仅包含模块级文档注释，未实现实际功能。

### 1.2 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                        外部客户端                                │
│         (Web Dashboard / CLI / 移动端 / 第三方系统)              │
└───────────────────────┬─────────────────────────────────────────┘
                        │ HTTP/WebSocket
┌───────────────────────▼─────────────────────────────────────────┐
│              wifi-densepose-api (本 crate)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ REST API    │  │ WebSocket   │  │ 认证/限流中间件          │  │
│  │ Endpoints   │  │ Streaming   │  │ (计划中)                │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└───────────────────────┬─────────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────────┐
│              wifi-densepose-mat (实际 API 实现)                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ api::mod    │  │ api::handlers│  │ api::websocket          │  │
│  │ api::dto    │  │ api::state   │  │ api::error              │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 设计意图

根据代码注释和 README，该 crate 的设计目标包括：

1. **REST API 服务**: 基于 Axum 框架提供 HTTP 端点
2. **WebSocket 实时流**: 支持实时姿态估计数据流推送
3. **认证与授权**: Token-based 认证中间件（通过 tower 层实现）
4. **限流保护**: 针对硬件受限部署的可配置限流
5. **OpenAPI 文档**: 通过 utoipa 自动生成 API 文档
6. **跨域支持**: 浏览器仪表板的 CORS 配置
7. **优雅关闭**: SIGTERM 信号下的连接优雅关闭

---

## 2. 功能点目的

### 2.1 计划中的功能端点

| 方法 | 路径 | 描述 |
|------|------|------|
| `GET` | `/api/v1/health` | 存活性和就绪性探针 |
| `GET` | `/api/v1/poses` | 获取最新姿态估计 |
| `POST` | `/api/v1/csi` | 摄入原始 CSI 帧数据 |
| `GET` | `/api/v1/zones` | 列出扫描区域 |
| `POST` | `/api/v1/zones` | 创建扫描区域 |
| `WS` | `/ws/poses` | 实时姿态流 |
| `WS` | `/ws/vitals` | 实时生命体征流 |

### 2.2 实际功能实现位置

由于 `wifi-densepose-api` 是 stub，**实际 API 功能在 `wifi-densepose-mat` crate 中实现**：

- **MAT (Mass Casualty Assessment Tool)**: 大规模伤亡评估工具
- **灾害响应场景**: 地震、建筑倒塌、雪崩、洪水等场景下的幸存者检测

---

## 3. 具体技术实现

### 3.1 当前实现状态

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/src/lib.rs`

```rust
//! WiFi-DensePose REST API (stub)
```

当前仅包含一行文档注释，**无任何实际代码实现**。

### 3.2 依赖配置分析

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-api/Cargo.toml`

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
# 空依赖列表 - 未实现
```

**关键发现**: Cargo.toml 中 `[dependencies]` 部分为空，表明该 crate 尚未引入任何实际依赖。

### 3.3 实际 API 实现（mat crate）

由于 api crate 是 stub，以下分析 `wifi-densepose-mat` crate 中的实际 API 实现，这代表了 api crate 未来需要提供的功能。

#### 3.3.1 模块结构

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/mod.rs`

```rust
pub mod dto;      // 数据传输对象
pub mod handlers; // HTTP 处理器
pub mod error;    // 错误处理
pub mod state;    // 应用状态
pub mod websocket;// WebSocket 处理
```

#### 3.3.2 路由定义

```rust
pub fn create_router(state: AppState) -> Router {
    Router::new()
        // 事件端点
        .route("/api/v1/mat/events", get(handlers::list_events).post(handlers::create_event))
        .route("/api/v1/mat/events/:event_id", get(handlers::get_event))
        // 区域端点
        .route("/api/v1/mat/events/:event_id/zones", get(handlers::list_zones).post(handlers::add_zone))
        // 幸存者端点
        .route("/api/v1/mat/events/:event_id/survivors", get(handlers::list_survivors))
        // 告警端点
        .route("/api/v1/mat/events/:event_id/alerts", get(handlers::list_alerts))
        .route("/api/v1/mat/alerts/:alert_id/acknowledge", post(handlers::acknowledge_alert))
        // 扫描控制端点 (ADR-001)
        .route("/api/v1/mat/scan/csi", post(handlers::push_csi_data))
        .route("/api/v1/mat/scan/control", post(handlers::scan_control))
        .route("/api/v1/mat/scan/status", get(handlers::pipeline_status))
        // 领域事件端点
        .route("/api/v1/mat/events/domain", get(handlers::list_domain_events))
        // WebSocket 端点
        .route("/ws/mat/stream", get(websocket::ws_handler))
        .with_state(state)
}
```

### 3.4 关键数据结构

#### 3.4.1 DTO (Data Transfer Objects)

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/dto.rs`

**核心 DTO 类型**:

| DTO | 用途 |
|-----|------|
| `CreateEventRequest` | 创建灾害事件请求 |
| `EventResponse` | 灾害事件响应 |
| `CreateZoneRequest` | 创建扫描区域请求 |
| `ZoneResponse` | 扫描区域响应 |
| `SurvivorResponse` | 幸存者信息响应 |
| `AlertResponse` | 告警响应 |
| `PushCsiDataRequest` | 推送 CSI 数据请求 |
| `WebSocketMessage` | WebSocket 消息枚举 |

**示例 - CSI 数据推送请求**:

```rust
#[derive(Debug, Clone, Deserialize)]
#[serde(rename_all = "snake_case")]
pub struct PushCsiDataRequest {
    /// CSI 幅度样本
    pub amplitudes: Vec<f64>,
    /// CSI 相位样本（必须与幅度等长）
    pub phases: Vec<f64>,
    /// 采样率 (Hz，可选)
    #[serde(default)]
    pub sample_rate: Option<f64>,
}
```

**示例 - WebSocket 消息类型**:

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
    EventStatusChanged { event_id: Uuid, old_status: EventStatusDto, new_status: EventStatusDto },
    Heartbeat { timestamp: DateTime<Utc> },
    Error { code: String, message: String },
}
```

#### 3.4.2 应用状态

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/state.rs`

```rust
#[derive(Clone)]
pub struct AppState {
    inner: Arc<AppStateInner>,
}

struct AppStateInner {
    /// 内存中的事件仓库
    events: RwLock<HashMap<Uuid, DisasterEvent>>,
    /// 内存中的告警仓库
    alerts: RwLock<HashMap<Uuid, AlertWithEventId>>,
    /// 实时更新广播通道
    broadcast_tx: broadcast::Sender<WebSocketMessage>,
    /// 配置
    config: ApiConfig,
    /// 检测管道（CSI 数据推送）
    detection_pipeline: Arc<DetectionPipeline>,
    /// 领域事件存储
    event_store: Arc<dyn EventStore>,
    /// 扫描状态标志
    scanning: std::sync::atomic::AtomicBool,
}
```

#### 3.4.3 错误处理

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/error.rs`

```rust
#[derive(Debug, Error)]
pub enum ApiError {
    NotFound { resource_type: String, id: String },
    BadRequest { message: String, source: Option<Box<dyn std::error::Error + Send + Sync>> },
    ValidationError { message: String, field: Option<String> },
    Conflict { message: String },
    InvalidState { message: String, current_state: String },
    Internal { message: String, source: Option<Box<dyn std::error::Error + Send + Sync>> },
    ServiceUnavailable { message: String },
    Domain(#[from] crate::MatError),
}
```

**HTTP 状态码映射**:

| 错误类型 | HTTP 状态码 |
|---------|------------|
| NotFound | 404 |
| BadRequest | 400 |
| ValidationError | 422 |
| Conflict | 409 |
| InvalidState | 409 |
| Internal | 500 |
| ServiceUnavailable | 503 |
| Domain | 400 |

### 3.5 WebSocket 实现

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/websocket.rs`

**核心功能**:

1. **连接处理**: `ws_handler` - 处理 WebSocket 升级请求
2. **消息转发**: 广播通道消息转发到客户端
3. **订阅管理**: 支持按事件 ID 过滤消息
4. **心跳机制**: 30 秒间隔心跳检测
5. **客户端命令**: 支持 subscribe/unsubscribe/get_state

**订阅状态管理**:

```rust
struct SubscriptionState {
    /// 订阅的事件 ID（空 = 所有事件）
    event_ids: HashSet<Uuid>,
    /// 是否订阅所有事件
    all_events: bool,
}
```

### 3.6 关键处理器实现

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/handlers.rs`

#### CSI 数据推送处理器

```rust
pub async fn push_csi_data(
    State(state): State<AppState>,
    Json(request): Json<PushCsiDataRequest>,
) -> ApiResult<Json<PushCsiDataResponse>> {
    // 验证数据长度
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

    let pipeline = state.detection_pipeline();
    let sample_count = request.amplitudes.len();
    pipeline.add_data(&request.amplitudes, &request.phases);

    let approx_duration = sample_count as f64 / pipeline.config().sample_rate;

    Ok(Json(PushCsiDataResponse {
        accepted: true,
        samples_ingested: sample_count,
        buffer_duration_secs: approx_duration,
    }))
}
```

#### 扫描控制处理器

```rust
pub async fn scan_control(
    State(state): State<AppState>,
    Json(request): Json<ScanControlRequest>,
) -> ApiResult<Json<ScanControlResponse>> {
    let (state_str, message) = match request.action {
        ScanAction::Start => {
            state.set_scanning(true);
            ("scanning", "Scanning started")
        }
        ScanAction::Stop => {
            state.set_scanning(false);
            state.detection_pipeline().clear_buffer();
            ("stopped", "Scanning stopped and buffer cleared")
        }
        ScanAction::Pause => {
            state.set_scanning(false);
            ("paused", "Scanning paused (buffer retained)")
        }
        ScanAction::Resume => {
            state.set_scanning(true);
            ("scanning", "Scanning resumed")
        }
        ScanAction::ClearBuffer => {
            state.detection_pipeline().clear_buffer();
            ("buffer_cleared", "CSI data buffer cleared")
        }
    };

    Ok(Json(ScanControlResponse {
        success: true,
        state: state_str.to_string(),
        message: message.to_string(),
    }))
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 Crate 文件

| 文件路径 | 状态 | 说明 |
|---------|------|------|
| `src/lib.rs` | Stub | 仅包含文档注释 |
| `Cargo.toml` | 配置 | 空依赖列表 |
| `README.md` | 文档 | 功能规划说明 |

### 4.2 实际实现文件（mat crate）

| 文件路径 | 功能 |
|---------|------|
| `crates/wifi-densepose-mat/src/api/mod.rs` | API 模块定义、路由配置 |
| `crates/wifi-densepose-mat/src/api/handlers.rs` | HTTP 请求处理器 |
| `crates/wifi-densepose-mat/src/api/dto.rs` | 数据传输对象定义 |
| `crates/wifi-densepose-mat/src/api/state.rs` | 应用状态管理 |
| `crates/wifi-densepose-mat/src/api/error.rs` | 错误类型定义 |
| `crates/wifi-densepose-mat/src/api/websocket.rs` | WebSocket 处理 |

### 4.3 领域模型文件

| 文件路径 | 功能 |
|---------|------|
| `crates/wifi-densepose-mat/src/domain/mod.rs` | 领域模块导出 |
| `crates/wifi-densepose-mat/src/domain/disaster_event.rs` | 灾害事件聚合根 |
| `crates/wifi-densepose-mat/src/domain/scan_zone.rs` | 扫描区域实体 |
| `crates/wifi-densepose-mat/src/domain/survivor.rs` | 幸存者实体 |
| `crates/wifi-densepose-mat/src/domain/alert.rs` | 告警实体 |
| `crates/wifi-densepose-mat/src/domain/events.rs` | 领域事件定义 |

### 4.4 检测管道文件

| 文件路径 | 功能 |
|---------|------|
| `crates/wifi-densepose-mat/src/detection/pipeline.rs` | 检测管道实现 |
| `crates/wifi-densepose-mat/src/detection/breathing.rs` | 呼吸检测器 |
| `crates/wifi-densepose-mat/src/detection/heartbeat.rs` | 心跳检测器 |
| `crates/wifi-densepose-mat/src/detection/movement.rs` | 运动分类器 |

---

## 5. 依赖与外部交互

### 5.1 本 Crate 依赖

当前 `wifi-densepose-api` 无任何依赖（Stub 状态）。

### 5.2 实际 API 实现依赖

**文件**: `crates/wifi-densepose-mat/Cargo.toml`

#### 核心依赖

| 依赖 | 版本 | 用途 |
|-----|------|------|
| `axum` | 0.7 | Web 框架（支持 WebSocket） |
| `tokio` | 1.35 | 异步运行时 |
| `serde` | 1.0 | 序列化/反序列化 |
| `chrono` | 0.4 | 时间处理 |
| `uuid` | 1.6 | UUID 生成 |
| `geo` | 0.27 | 地理计算 |
| `parking_lot` | 0.12 | 同步原语 |
| `futures-util` | 0.3 | 异步工具 |

#### 内部依赖

| 依赖 | 路径 | 用途 |
|-----|------|------|
| `wifi-densepose-core` | `../wifi-densepose-core` | 核心类型 |
| `wifi-densepose-signal` | `../wifi-densepose-signal` | 信号处理 |
| `wifi-densepose-nn` | `../wifi-densepose-nn` | 神经网络推理 |

### 5.3 外部系统交互

```
┌─────────────────────────────────────────────────────────────────┐
│                     外部交互关系                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    HTTP/WebSocket    ┌─────────────────────┐ │
│  │   客户端      │◄────────────────────►│  wifi-densepose-api │ │
│  │  (Dashboard) │                      │  (planned)          │ │
│  └──────────────┘                      └──────────┬──────────┘ │
│                                                   │            │
│                      ┌────────────────────────────┘            │
│                      │ 内部调用                               │
│                      ▼                                        │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              wifi-densepose-mat (实际实现)               │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │  │
│  │  │ Detection   │  │ Localization│  │   Alerting      │  │  │
│  │  │ Pipeline    │  │ Service     │  │   Dispatcher    │  │  │
│  │  └──────┬──────┘  └──────┬──────┘  └────────┬────────┘  │  │
│  │         └─────────────────┼──────────────────┘           │  │
│  │                           │                              │  │
│  │              ┌────────────┴────────────┐                 │  │
│  │              ▼                         ▼                 │  │
│  │  ┌─────────────────────┐  ┌─────────────────────┐       │  │
│  │  │ wifi-densepose-signal│  │ wifi-densepose-nn   │       │  │
│  │  │ (CSI 处理)           │  │ (神经网络推理)       │       │  │
│  │  └─────────────────────┘  └─────────────────────┘       │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  硬件层: ESP32 / Intel 5300 / 其他 CSI 采集设备                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 高风险

1. **Stub 实现风险**
   - **问题**: `wifi-densepose-api` 目前无任何实际代码
   - **影响**: 无法独立运行 API 服务
   - **缓解**: 需要依赖 `wifi-densepose-mat` 的 API 实现

2. **内存存储限制**
   - **问题**: `AppState` 使用内存 HashMap 存储事件和告警
   - **影响**: 服务重启数据丢失，无法水平扩展
   - **代码位置**: `crates/wifi-densepose-mat/src/api/state.rs:32-34`

3. **无持久化层**
   - **问题**: 虽然依赖 `wifi-densepose-db`，但 API 层未集成数据库
   - **影响**: 数据无法长期保存

#### 中风险

4. **WebSocket 广播容量限制**
   - **问题**: 广播通道容量固定为 1024，可能丢消息
   - **代码**: `ApiConfig::default().broadcast_capacity = 1024`

5. **CSI 数据缓冲区限制**
   - **问题**: 仅保留最近 30 秒数据
   - **代码**: `pipeline.rs:274` - `let max_samples = (30.0 * self.config.sample_rate) as usize;`

6. **缺乏认证授权**
   - **问题**: API 端点完全开放，无身份验证
   - **影响**: 生产环境安全风险

### 6.2 边界条件

#### 输入边界

| 边界项 | 限制 | 代码位置 |
|-------|------|---------|
| CSI 数据长度 | 幅度和相位必须等长 | `handlers.rs:919-924` |
| CSI 数据非空 | 不能为空数组 | `handlers.rs:925-930` |
| 分页大小 | 最大 100 条 | `handlers.rs:98` |
| 坐标范围 | 纬度 [-90, 90], 经度 [-180, 180] | `handlers.rs:151-162` |
| 灵敏度范围 | [0.0, 1.0] | `dto.rs:220` |

#### 性能边界

| 边界项 | 限制 | 说明 |
|-------|------|------|
| 最大事件数 | 1000 | `ApiConfig::max_events` |
| 每事件最大幸存者 | 10000 | `ApiConfig::max_survivors_per_event` |
| 广播通道容量 | 1024 | 超出后旧消息被丢弃 |
| CSI 缓冲区 | 30 秒 | 采样率 1000Hz 时约 30000 样本 |

### 6.3 改进建议

#### 短期改进（高优先级）

1. **实现 api crate 实际功能**
   ```rust
   // 建议: 将 mat crate 的 api 模块迁移到 api crate
   // 或者: 在 api crate 中重新导出 mat::api
   
   pub use wifi_densepose_mat::api::*;
   ```

2. **添加基础中间件**
   - CORS 支持
   - 请求日志
   - 错误处理统一

3. **健康检查端点**
   ```rust
   pub async fn health_check() -> impl IntoResponse {
       Json(json!({
           "status": "healthy",
           "version": env!("CARGO_PKG_VERSION"),
           "timestamp": Utc::now().to_rfc3339()
       }))
   }
   ```

#### 中期改进

4. **数据库集成**
   - 集成 `wifi-densepose-db` 实现数据持久化
   - 使用 sqlx 进行异步数据库操作

5. **认证授权**
   - 实现 JWT token 验证
   - 基于角色的访问控制 (RBAC)

6. **配置管理**
   - 集成 `wifi-densepose-config`
   - 支持环境变量和配置文件

#### 长期改进

7. **OpenAPI 文档**
   - 集成 `utoipa` 生成 OpenAPI spec
   - 提供 Swagger UI

8. **限流和熔断**
   - 基于 tower-governor 实现限流
   - 添加断路器模式

9. **可观测性**
   - 集成 tracing 进行分布式追踪
   - 添加 Prometheus metrics
   - 结构化日志输出

10. **测试覆盖**
    - 单元测试（当前已有部分）
    - 集成测试
    - API 契约测试

### 6.4 代码质量建议

1. **文档完善**
   - 添加更多内联文档示例
   - 完善错误消息

2. **类型安全**
   - 使用 newtype 模式包装原始类型
   - 添加更多编译期约束

3. **性能优化**
   - 考虑使用 `dashmap` 替代 `RwLock<HashMap>>`
   - CSI 数据缓冲区使用环形缓冲区

4. **安全加固**
   - 输入验证增强
   - 防止 DoS 攻击（请求体大小限制）

---

## 7. 附录

### 7.1 术语表

| 术语 | 说明 |
|-----|------|
| CSI | Channel State Information，信道状态信息 |
| MAT | Mass Casualty Assessment Tool，大规模伤亡评估工具 |
| DTO | Data Transfer Object，数据传输对象 |
| ADR | Architecture Decision Record，架构决策记录 |
| Triage | 伤员分类（医疗急救术语） |

### 7.2 参考文档

- [Axum 文档](https://docs.rs/axum/latest/axum/)
- [WiFi-DensePose Core 类型](crates/wifi-densepose-core/src/types.rs)
- [MAT 领域模型](crates/wifi-densepose-mat/src/domain/)

### 7.3 相关 ADR

- ADR-001: CSI Data Ingestion + Pipeline Control
- ADR-040: WASM Edge Crate 架构决策

---

*文档结束*
