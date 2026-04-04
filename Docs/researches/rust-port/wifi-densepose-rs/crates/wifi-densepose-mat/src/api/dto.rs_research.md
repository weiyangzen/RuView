# dto.rs 深度研究文档

## 场景与职责

`dto.rs` 是 WiFi-DensePose MAT (Mass Casualty Assessment Tool) REST API 的数据传输对象（DTO）定义模块。该文件的核心职责是：

1. **API 契约定义**：定义所有 REST API 请求和响应的数据结构，实现领域模型与 API 契约的清晰分离
2. **序列化/反序列化**：通过 `serde` 提供 JSON 与 Rust 结构体之间的双向转换
3. **类型安全**：将领域枚举转换为 API 友好的 DTO 枚举，避免直接暴露内部实现
4. **文档化**：通过结构化的 Rust 文档和 JSON 示例，为 API 消费者提供清晰的接口说明

该模块位于 API 层的核心位置，是外部客户端与内部领域模型之间的数据桥梁。

## 功能点目的

### 1. Event DTOs（灾难事件数据传输）

| DTO | 用途 | 关键字段 |
|-----|------|----------|
| `CreateEventRequest` | 创建新灾难事件的请求体 | event_type, latitude, longitude, description, estimated_occupancy, lead_agency |
| `EventResponse` | 事件详情响应 | id, event_type, status, start_time, zone_count, survivor_count, triage_summary |
| `EventListResponse` | 事件列表分页响应 | events, total, page, page_size |
| `EventMetadataDto` | 事件元数据 | estimated_occupancy, confirmed_rescued, confirmed_deceased, weather, lead_agency |
| `TriageSummary` | 检伤分类汇总 | immediate, delayed, minor, deceased, unknown |

### 2. Zone DTOs（扫描区域数据传输）

| DTO | 用途 | 关键字段 |
|-----|------|----------|
| `CreateZoneRequest` | 添加扫描区域请求 | name, bounds, parameters |
| `ZoneBoundsDto` | 区域边界定义（支持矩形/圆形/多边形） | 使用 `#[serde(tag = "type")]` 实现多态序列化 |
| `ScanParametersDto` | 扫描参数 | sensitivity, max_depth, resolution, enhanced_breathing, heartbeat_detection |
| `ScanResolutionDto` | 扫描分辨率级别 | Quick, Standard, High, Maximum |
| `ZoneResponse` | 区域详情响应 | id, name, status, bounds, area, parameters, last_scan, scan_count, detections_count |

### 3. Survivor DTOs（幸存者数据传输）

| DTO | 用途 | 关键字段 |
|-----|------|----------|
| `SurvivorResponse` | 幸存者详情响应 | id, zone_id, status, triage_status, location, vital_signs, confidence, is_deteriorating |
| `LocationDto` | 3D 位置信息 | x, y, z, depth, uncertainty_radius, confidence |
| `VitalSignsSummaryDto` | 生命体征摘要 | breathing_rate, heart_rate, has_heartbeat, has_movement, timestamp |
| `SurvivorMetadataDto` | 幸存者元数据 | estimated_age_category, assigned_team, notes, tags |
| `SurvivorListResponse` | 幸存者列表响应 | survivors, total, triage_summary |

### 4. Alert DTOs（警报数据传输）

| DTO | 用途 | 关键字段 |
|-----|------|----------|
| `AlertResponse` | 警报详情响应 | id, survivor_id, priority, status, title, message, triage_status, location, escalation_count |
| `AcknowledgeAlertRequest` | 确认警报请求 | acknowledged_by, notes |
| `AcknowledgeAlertResponse` | 确认警报响应 | success, alert |
| `AlertListResponse` | 警报列表响应 | alerts, total, priority_counts |
| `PriorityCounts` | 优先级统计 | critical, high, medium, low |

### 5. WebSocket DTOs（实时通信）

| DTO | 用途 | 消息类型 |
|-----|------|----------|
| `WebSocketMessage` | WebSocket 消息枚举（Server → Client） | SurvivorDetected, SurvivorUpdated, SurvivorLost, AlertCreated, AlertUpdated, ZoneScanComplete, EventStatusChanged, Heartbeat, Error |
| `WebSocketRequest` | WebSocket 请求枚举（Client → Server） | Subscribe, Unsubscribe, SubscribeAll, GetState |

### 6. 枚举 DTOs（领域枚举映射）

提供领域枚举与 API 枚举之间的双向转换：
- `DisasterTypeDto` ↔ `DisasterType`（9 种灾难类型）
- `EventStatusDto` ↔ `EventStatus`（5 种事件状态）
- `ZoneStatusDto` ↔ `ZoneStatus`（5 种区域状态）
- `TriageStatusDto` ↔ `TriageStatus`（5 种检伤分类）
- `PriorityDto` ↔ `Priority`（4 种优先级）
- `AlertStatusDto` ↔ `AlertStatus`（6 种警报状态）
- `SurvivorStatusDto` ↔ `SurvivorStatus`（5 种幸存者状态）

### 7. 查询参数 DTOs

| DTO | 用途 | 过滤条件 |
|-----|------|----------|
| `ListEventsQuery` | 事件列表查询 | status, event_type, page, page_size |
| `ListSurvivorsQuery` | 幸存者列表查询 | triage_status, zone_id, min_confidence, deteriorating_only |
| `ListAlertsQuery` | 警报列表查询 | priority, status, pending_only, active_only |

### 8. 扫描控制 DTOs

| DTO | 用途 | 说明 |
|-----|------|------|
| `PushCsiDataRequest` | 推送 CSI 数据请求 | amplitudes, phases, sample_rate |
| `PushCsiDataResponse` | 推送 CSI 数据响应 | accepted, samples_ingested, buffer_duration_secs |
| `ScanControlRequest` | 扫描控制请求 | action (Start/Stop/Pause/Resume/ClearBuffer) |
| `ScanControlResponse` | 扫描控制响应 | success, state, message |
| `PipelineStatusResponse` | 管道状态响应 | scanning, buffer_duration_secs, ml_enabled, ml_ready, sample_rate, heartbeat_enabled, min_confidence |
| `DomainEventsResponse` | 领域事件列表 | events, total |
| `DomainEventDto` | 领域事件详情 | event_type, timestamp, details |

## 具体技术实现

### 关键数据结构

```rust
// 带标签的多态枚举序列化（用于 ZoneBoundsDto）
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ZoneBoundsDto {
    Rectangle { min_x: f64, min_y: f64, max_x: f64, max_y: f64 },
    Circle { center_x: f64, center_y: f64, radius: f64 },
    Polygon { vertices: Vec<(f64, f64)> },
}

// WebSocket 消息枚举（带类型标签）
#[derive(Debug, Clone, Serialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum WebSocketMessage {
    SurvivorDetected { event_id: Uuid, survivor: SurvivorResponse },
    // ... 其他变体
}
```

### 序列化命名策略

- **snake_case**：用于所有请求/响应结构体字段（`#[serde(rename_all = "snake_case")]`）
- **PascalCase**：用于枚举变体名称（`#[serde(rename_all = "PascalCase")]`）

### 默认值处理

```rust
fn default_sensitivity() -> f64 { 0.8 }
fn default_max_depth() -> f64 { 5.0 }
fn default_true() -> bool { true }
fn default_page_size() -> usize { 20 }

impl Default for ScanParametersDto {
    fn default() -> Self {
        Self {
            sensitivity: default_sensitivity(),
            max_depth: default_max_depth(),
            resolution: ScanResolutionDto::default(),
            enhanced_breathing: default_true(),
            heartbeat_detection: false,
        }
    }
}
```

### 领域枚举转换实现

```rust
// 从领域类型到 DTO 的转换
impl From<DisasterType> for DisasterTypeDto {
    fn from(dt: DisasterType) -> Self {
        match dt {
            DisasterType::BuildingCollapse => DisasterTypeDto::BuildingCollapse,
            // ... 其他变体
        }
    }
}

// 从 DTO 到领域类型的转换
impl From<DisasterTypeDto> for DisasterType {
    fn from(dt: DisasterTypeDto) -> Self {
        match dt {
            DisasterTypeDto::BuildingCollapse => DisasterType::BuildingCollapse,
            // ... 其他变体
        }
    }
}
```

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/dto.rs
```

### 依赖关系

```
dto.rs
├── 依赖：
│   ├── chrono::{DateTime, Utc} - 时间戳处理
│   ├── serde::{Deserialize, Serialize} - 序列化
│   ├── uuid::Uuid - 唯一标识符
│   └── crate::domain::* - 领域类型（DisasterType, EventStatus, ZoneStatus, TriageStatus, Priority, AlertStatus, SurvivorStatus）
├── 被依赖：
│   ├── handlers.rs - 所有 API 处理函数使用 DTO 进行请求/响应
│   ├── websocket.rs - WebSocket 消息使用 WebSocketMessage/WebSocketRequest
│   └── state.rs - AppState 操作返回 DTO 类型
```

### 关键 API 端点映射

| 端点 | 请求 DTO | 响应 DTO |
|------|----------|----------|
| POST /api/v1/mat/events | `CreateEventRequest` | `EventResponse` |
| GET /api/v1/mat/events | `ListEventsQuery` | `EventListResponse` |
| POST /api/v1/mat/events/{id}/zones | `CreateZoneRequest` | `ZoneResponse` |
| GET /api/v1/mat/events/{id}/survivors | `ListSurvivorsQuery` | `SurvivorListResponse` |
| GET /api/v1/mat/events/{id}/alerts | `ListAlertsQuery` | `AlertListResponse` |
| POST /api/v1/mat/alerts/{id}/acknowledge | `AcknowledgeAlertRequest` | `AcknowledgeAlertResponse` |
| POST /api/v1/mat/scan/csi | `PushCsiDataRequest` | `PushCsiDataResponse` |
| POST /api/v1/mat/scan/control | `ScanControlRequest` | `ScanControlResponse` |
| GET /api/v1/mat/scan/status | - | `PipelineStatusResponse` |
| WS /ws/mat/stream | `WebSocketRequest` | `WebSocketMessage` |

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 日期时间类型（DateTime<Utc>） |
| `serde` | JSON 序列化/反序列化 |
| `uuid` | UUID 类型处理 |

### 内部模块依赖

| 模块 | 用途 |
|------|------|
| `crate::domain` | 领域枚举类型（DisasterType, EventStatus 等） |

### API 契约依赖

- 该模块定义了前端/客户端与后端之间的 API 契约
- JSON 示例嵌入在文档注释中，作为 OpenAPI 规范的参考
- WebSocket 协议定义了实时通信的消息格式

## 风险、边界与改进建议

### 当前风险

1. **重复代码**：领域枚举与 DTO 枚举之间存在大量重复的 match 转换代码，维护成本高
2. **无版本控制**：API DTO 没有版本号字段，未来 API 演进可能导致兼容性问题
3. **验证逻辑分散**：DTO 本身没有验证逻辑，验证分散在 handlers.rs 中
4. **序列化错误处理**：serde 反序列化错误直接传播，可能暴露内部实现细节

### 边界情况

1. **坐标验证**：latitude (-90~90) 和 longitude (-180~180) 的验证在 handlers.rs 中进行，不在 DTO 层
2. **分页限制**：page_size 最大 100 的限制在 handlers.rs 中实现
3. **默认值**：部分字段使用 serde 默认值，部分使用结构体默认值，存在不一致
4. **可选字段**：大量使用 `Option<T>` 和 `#[serde(skip_serializing_if = "Option::is_none")]`，客户端需要处理缺失字段

### 改进建议

1. **使用宏减少重复代码**：
   ```rust
   // 建议：使用宏自动生成 From 实现
   macro_rules! impl_dto_conversion {
       ($dto:ty, $domain:ty, { $($variant:ident),* }) => { ... }
   }
   ```

2. **添加 API 版本字段**：
   ```rust
   #[derive(Serialize)]
   pub struct ApiResponse<T> {
       pub api_version: &'static str, // "v1"
       pub data: T,
   }
   ```

3. **在 DTO 层实现验证**：
   ```rust
   use validator::{Validate, ValidationError};
   
   #[derive(Deserialize, Validate)]
   pub struct CreateEventRequest {
       #[validate(range(min = -90.0, max = 90.0))]
       pub latitude: f64,
       // ...
   }
   ```

4. **统一默认值处理**：
   - 所有默认值应通过 `Default` trait 或 serde 的 `default` 属性统一处理
   - 避免在代码中硬编码默认值

5. **添加字段级文档**：
   - 为复杂字段添加更多示例和约束说明
   - 明确标注必填字段和可选字段

6. **考虑使用 OpenAPI 生成**：
   - 可以使用 `utoipa` 等 crate 从代码生成 OpenAPI 规范
   - 避免在注释中维护 YAML 格式的 OpenAPI 文档

### 测试覆盖

当前模块包含基础单元测试：
- `test_create_event_request_deserialize`：验证事件请求反序列化
- `test_zone_bounds_dto_deserialize`：验证区域边界多态反序列化
- `test_websocket_message_serialize`：验证 WebSocket 消息序列化

建议增加：
- 所有 DTO 的序列化/反序列化测试
- 默认值测试
- 边界值测试（如最大/最小坐标）
- 无效数据错误处理测试
