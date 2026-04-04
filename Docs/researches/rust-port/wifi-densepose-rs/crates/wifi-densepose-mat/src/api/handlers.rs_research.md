# handlers.rs 深度研究文档

## 场景与职责

`handlers.rs` 是 WiFi-DensePose MAT REST API 的核心请求处理模块，包含所有 HTTP 端点的处理函数。该文件的核心职责是：

1. **HTTP 端点实现**：实现所有 REST API 端点的处理逻辑
2. **请求处理流程**：解析请求参数、验证输入、调用领域逻辑、格式化响应
3. **OpenAPI 文档**：通过 YAML 格式的文档注释提供 API 规范
4. **实时通知**：通过 WebSocket 广播状态变更事件
5. **错误处理**：统一处理验证错误、资源不存在等异常情况

该模块是 API 层的入口点，直接处理客户端 HTTP 请求并与领域层交互。

## 功能点目的

### 1. Event Handlers（灾难事件管理）

| 处理函数 | 端点 | 方法 | 功能 |
|----------|------|------|------|
| `list_events` | `/api/v1/mat/events` | GET | 分页列出灾难事件，支持按状态/类型过滤 |
| `create_event` | `/api/v1/mat/events` | POST | 创建新灾难事件，验证坐标范围 |
| `get_event` | `/api/v1/mat/events/{event_id}` | GET | 获取指定事件详情 |

**关键逻辑**：
- 坐标验证：latitude ∈ [-90, 90], longitude ∈ [-180, 180]
- 创建后广播 `EventStatusChanged` WebSocket 消息
- 使用 `geo::Point` 表示地理位置

### 2. Zone Handlers（扫描区域管理）

| 处理函数 | 端点 | 方法 | 功能 |
|----------|------|------|------|
| `list_zones` | `/api/v1/mat/events/{event_id}/zones` | GET | 列出事件的所有扫描区域 |
| `add_zone` | `/api/v1/mat/events/{event_id}/zones` | POST | 添加新扫描区域，验证边界参数 |

**边界验证逻辑**：
- Rectangle: `max_x > min_x && max_y > min_y`
- Circle: `radius > 0`
- Polygon: `vertices.len() >= 3`
- 参数转换：sensitivity clamp 到 [0, 1]，max_depth 取非负值

### 3. Survivor Handlers（幸存者查询）

| 处理函数 | 端点 | 方法 | 功能 |
|----------|------|------|------|
| `list_survivors` | `/api/v1/mat/events/{event_id}/survivors` | GET | 列出幸存者，支持多维度过滤 |

**过滤条件**：
- `triage_status`: 按检伤分类过滤
- `zone_id`: 按区域过滤
- `min_confidence`: 按最小置信度过滤
- `deteriorating_only`: 仅显示状态恶化的幸存者

**统计功能**：自动计算 triage_summary 汇总

### 4. Alert Handlers（警报管理）

| 处理函数 | 端点 | 方法 | 功能 |
|----------|------|------|------|
| `list_alerts` | `/api/v1/mat/events/{event_id}/alerts` | GET | 列出警报，支持优先级/状态过滤 |
| `acknowledge_alert` | `/api/v1/mat/alerts/{alert_id}/acknowledge` | POST | 确认警报，广播更新事件 |

**状态检查**：
- 仅 `Pending` 状态的警报可被确认
- 确认后广播 `AlertUpdated` WebSocket 消息

### 5. Scan Control Handlers（扫描控制）

| 处理函数 | 端点 | 方法 | 功能 |
|----------|------|------|------|
| `push_csi_data` | `/api/v1/mat/scan/csi` | POST | 推送 CSI 数据到检测管道 |
| `scan_control` | `/api/v1/mat/scan/control` | POST | 控制扫描状态（开始/停止/暂停/恢复/清除） |
| `pipeline_status` | `/api/v1/mat/scan/status` | GET | 获取检测管道状态 |

**扫描动作映射**：
| 动作 | 效果 |
|------|------|
| `Start` | `set_scanning(true)` |
| `Stop` | `set_scanning(false) + clear_buffer()` |
| `Pause` | `set_scanning(false)`（保留缓冲区） |
| `Resume` | `set_scanning(true)` |
| `ClearBuffer` | `clear_buffer()` |

### 6. Domain Event Handlers（领域事件查询）

| 处理函数 | 端点 | 方法 | 功能 |
|----------|------|------|------|
| `list_domain_events` | `/api/v1/mat/events/domain` | GET | 从事件存储获取领域事件列表 |

## 具体技术实现

### 请求处理模式

```rust
#[tracing::instrument(skip(state))]
pub async fn handler(
    State(state): State<AppState>,           // 提取应用状态
    Path(event_id): Path<Uuid>,              // 提取路径参数
    Query(query): Query<ListEventsQuery>,    // 提取查询参数
    Json(request): Json<CreateEventRequest>, // 提取请求体
) -> ApiResult<Json<ResponseType>> {         // 返回统一结果类型
    // 1. 验证输入
    // 2. 调用领域逻辑
    // 3. 格式化响应
    // 4. 广播事件（如需要）
}
```

### DTO 转换函数

```rust
// Event → EventResponse
fn event_to_response(event: DisasterEvent) -> EventResponse {
    let triage_counts = event.triage_counts();
    EventResponse {
        id: *event.id().as_uuid(),
        event_type: event.event_type().clone().into(),
        status: event.status().clone().into(),
        // ... 其他字段
        triage_summary: TriageSummary { ... },
        metadata: Some(EventMetadataDto { ... }),
    }
}

// &ScanZone → ZoneResponse
fn zone_to_response(zone: &ScanZone) -> ZoneResponse {
    let bounds = match zone.bounds() { ... };  // 模式匹配转换边界类型
    let parameters = ScanParametersDto { ... }; // 转换扫描参数
    ZoneResponse { ... }
}

// &Survivor → SurvivorResponse
fn survivor_to_response(survivor: &Survivor) -> SurvivorResponse {
    let location = survivor.location().map(|loc| LocationDto { ... });
    let latest_vitals = survivor.vital_signs().latest();
    let vital_signs = VitalSignsSummaryDto { ... };
    SurvivorResponse { ... }
}

// &Alert → AlertResponse
fn alert_to_response(alert: &Alert) -> AlertResponse {
    let location = alert.payload().location.as_ref().map(|loc| LocationDto { ... });
    AlertResponse { ... }
}
```

### 枚举匹配辅助函数

```rust
// 避免在 DTO 上实现 PartialEq，使用 discriminant 比较
fn matches_status(a: &EventStatusDto, b: &EventStatusDto) -> bool {
    std::mem::discriminant(a) == std::mem::discriminant(b)
}

fn matches_triage_status(a: &TriageStatusDto, b: &TriageStatusDto) -> bool {
    std::mem::discriminant(a) == std::mem::discriminant(b)
}

fn matches_priority(a: &PriorityDto, b: &PriorityDto) -> bool {
    std::mem::discriminant(a) == std::mem::discriminant(b)
}

fn matches_alert_status(a: &AlertStatusDto, b: &AlertStatusDto) -> bool {
    std::mem::discriminant(a) == std::mem::discriminant(b)
}
```

### 分页实现

```rust
let page_size = query.page_size.min(100).max(1);  // 限制 1-100
let start = query.page * page_size;
let events: Vec<_> = filtered
    .into_iter()
    .skip(start)
    .take(page_size)
    .map(event_to_response)
    .collect();
```

### WebSocket 广播

```rust
// 创建事件后广播
state.broadcast(WebSocketMessage::EventStatusChanged {
    event_id,
    old_status: EventStatusDto::Initializing,
    new_status: response.status,
});

// 确认警报后广播
state.broadcast(WebSocketMessage::AlertUpdated {
    event_id,
    alert: response.clone(),
});
```

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/handlers.rs
```

### 依赖关系

```
handlers.rs
├── 依赖：
│   ├── axum::{extract::{Path, Query, State}, http::StatusCode, Json} - Web 框架
│   ├── geo::Point - 地理位置
│   ├── uuid::Uuid - UUID 处理
│   ├── super::dto::* - DTO 类型
│   ├── super::error::{ApiError, ApiResult} - 错误处理
│   ├── super::state::AppState - 应用状态
│   └── crate::domain::* - 领域类型
├── 被依赖：
│   └── mod.rs - 通过 create_router() 注册路由
```

### 路由注册（mod.rs）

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

### 数据流

```
HTTP Request
    ↓
Axum Router (mod.rs)
    ↓
Handler Function (handlers.rs)
    ↓
Input Validation
    ↓
AppState Operation (state.rs)
    ↓
Domain Logic (domain/*.rs)
    ↓
DTO Conversion (handler internal)
    ↓
JSON Response / WebSocket Broadcast
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `axum` | Web 框架，提供路由、提取器、响应类型 |
| `geo` | 地理位置类型（Point） |
| `uuid` | UUID 类型处理 |
| `tracing` | 结构化日志记录（`#[tracing::instrument]`） |

### 内部模块依赖

| 模块 | 用途 |
|------|------|
| `crate::domain` | 领域实体（DisasterEvent, ScanZone, Survivor, Alert） |
| `super::dto` | 请求/响应 DTO |
| `super::error` | 错误类型和结果别名 |
| `super::state` | 应用状态（AppState） |

### 与 DetectionPipeline 的交互

```rust
// 推送 CSI 数据
let pipeline = state.detection_pipeline();
pipeline.add_data(&request.amplitudes, &request.phases);

// 获取状态
let config = pipeline.config();
let ml_ready = pipeline.ml_ready();
```

## 风险、边界与改进建议

### 当前风险

1. **重复过滤逻辑**：`list_events`, `list_survivors`, `list_alerts` 都有类似的过滤逻辑，存在重复代码
2. **无事务保证**：`update_event` 和 `broadcast` 不是原子操作，可能出现状态不一致
3. **硬编码分页限制**：`page_size.min(100).max(1)` 是魔法数字
4. **无速率限制**：`push_csi_data` 可能被滥用，导致缓冲区溢出
5. **日志敏感信息**：`push_csi_data` 的 tracing 可能记录大量数据

### 边界情况

1. **空列表处理**：所有列表端点正确返回空数组和 total=0
2. **大数处理**：分页参数使用 usize，在极端情况下可能溢出
3. **并发修改**：`update_event` 使用乐观锁模式，可能丢失更新
4. **WebSocket 广播失败**：广播错误被忽略（`let _ = ...`），客户端可能收不到通知

### 改进建议

1. **提取通用过滤逻辑**：
   ```rust
   pub trait Filterable {
       fn matches(&self, query: &dyn Query) -> bool;
   }
   
   fn apply_pagination<T>(items: Vec<T>, page: usize, page_size: usize) -> Vec<T> {
       const MAX_PAGE_SIZE: usize = 100;
       let page_size = page_size.min(MAX_PAGE_SIZE).max(1);
       // ...
   }
   ```

2. **添加事务支持**：
   ```rust
   // 使用原子操作确保状态和广播一致
   pub fn update_event_and_broadcast<F>(
       &self,
       id: Uuid,
       update: F,
       message: WebSocketMessage,
   ) -> Option<()>
   where
       F: FnOnce(&mut DisasterEvent),
   {
       let result = self.update_event(id, update);
       if result.is_some() {
           self.broadcast(message);
       }
       result
   }
   ```

3. **添加速率限制**：
   ```rust
   use tower::limit::RateLimitLayer;
   
   Router::new()
       .route("/api/v1/mat/scan/csi", post(handlers::push_csi_data))
       .layer(RateLimitLayer::new(100, Duration::from_secs(1)))
   ```

4. **配置化分页限制**：
   ```rust
   pub struct ApiConfig {
       pub max_page_size: usize,
       pub default_page_size: usize,
       // ...
   }
   ```

5. **改进日志记录**：
   ```rust
   #[tracing::instrument(skip(state, request), fields(samples = request.amplitudes.len()))]
   pub async fn push_csi_data(...) {
       // 不记录实际数据，只记录元数据
   }
   ```

6. **添加批量操作支持**：
   ```rust
   // 当前只支持单个 CSI 数据推送
   // 建议支持批量推送以减少网络开销
   pub struct PushCsiDataBatchRequest {
       pub batches: Vec<PushCsiDataRequest>,
   }
   ```

7. **添加缓存控制头**：
   ```rust
   impl IntoResponse for EventListResponse {
       fn into_response(self) -> Response {
           let mut response = Json(self).into_response();
           response.headers_mut().insert(
               header::CACHE_CONTROL,
               HeaderValue::from_static("no-cache"),
           );
           response
       }
   }
   ```

### 测试覆盖

当前模块没有直接的单元测试（测试在 state.rs 和 dto.rs 中）。建议增加：

1. **处理函数单元测试**：使用 `axum::extract::State` 的测试辅助函数
2. **集成测试**：使用 `axum::Server` 和 `reqwest` 进行端到端测试
3. **边界测试**：验证分页、过滤、验证逻辑的边界情况
4. **并发测试**：验证并发更新和广播的正确性
