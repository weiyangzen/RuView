# error.rs 深度研究文档

## 场景与职责

`error.rs` 是 WiFi-DensePose MAT REST API 的统一错误处理模块。该文件的核心职责是：

1. **统一错误类型**：定义 API 层使用的统一错误枚举 `ApiError`，封装所有可能的错误情况
2. **HTTP 状态码映射**：将领域错误转换为标准的 HTTP 状态码（404, 400, 422, 500 等）
3. **错误响应格式化**：生成结构化的 JSON 错误响应，包含机器可读的错误码和人工可读的消息
4. **错误日志记录**：根据错误级别自动记录警告或错误日志
5. **与 Axum 集成**：实现 `IntoResponse` trait，使错误类型可直接作为 HTTP 响应返回

该模块位于 API 层的错误处理核心，确保所有错误都以一致的方式返回给客户端。

## 功能点目的

### 1. 错误类型定义

| 错误变体 | HTTP 状态码 | 使用场景 | 错误码 |
|----------|-------------|----------|--------|
| `NotFound` | 404 | 资源不存在（事件、区域、幸存者、警报） | `NOT_FOUND` |
| `BadRequest` | 400 | 请求数据无效 | `BAD_REQUEST` |
| `ValidationError` | 422 | 字段验证失败 | `VALIDATION_ERROR` |
| `Conflict` | 409 | 资源冲突 | `CONFLICT` |
| `InvalidState` | 409 | 资源状态不允许操作 | `INVALID_STATE` |
| `Internal` | 500 | 内部服务器错误 | `INTERNAL_ERROR` |
| `ServiceUnavailable` | 503 | 服务不可用 | `SERVICE_UNAVAILABLE` |
| `Domain` | 400 | 领域逻辑错误（来自 MatError） | `DOMAIN_ERROR` |

### 2. 便捷构造函数

| 方法 | 用途 | 示例 |
|------|------|------|
| `event_not_found(id)` | 创建事件未找到错误 | `ApiError::event_not_found(uuid)` |
| `zone_not_found(id)` | 创建区域未找到错误 | `ApiError::zone_not_found(uuid)` |
| `survivor_not_found(id)` | 创建幸存者未找到错误 | `ApiError::survivor_not_found(uuid)` |
| `alert_not_found(id)` | 创建警报未找到错误 | `ApiError::alert_not_found(uuid)` |
| `bad_request(msg)` | 创建通用错误请求错误 | `ApiError::bad_request("invalid input")` |
| `validation(msg, field)` | 创建字段验证错误 | `ApiError::validation("too long", Some("name"))` |
| `internal(msg)` | 创建内部错误 | `ApiError::internal("database error")` |

### 3. 错误响应结构

```rust
pub struct ErrorResponse {
    pub code: String,           // 机器可读的错误码
    pub message: String,        // 人工可读的错误消息
    pub details: Option<ErrorDetails>,  // 额外详情
    pub request_id: Option<String>,     // 请求追踪 ID
}

pub struct ErrorDetails {
    pub resource_type: Option<String>,  // 资源类型
    pub resource_id: Option<String>,    // 资源 ID
    pub field: Option<String>,          // 错误字段
    pub current_state: Option<String>,  // 当前状态（用于状态错误）
}
```

### 4. 日志记录策略

| 错误类型 | 日志级别 | 说明 |
|----------|----------|------|
| `Internal` | ERROR | 包含源错误信息 |
| `BadRequest` | ERROR | 包含源错误信息（如果有） |
| 其他 | WARN | 一般性 API 错误 |

## 具体技术实现

### 核心错误枚举

```rust
#[derive(Debug, Error)]
pub enum ApiError {
    #[error("Resource not found: {resource_type} with id {id}")]
    NotFound { resource_type: String, id: String },

    #[error("Bad request: {message}")]
    BadRequest {
        message: String,
        #[source]
        source: Option<Box<dyn std::error::Error + Send + Sync>>,
    },

    #[error("Validation failed: {message}")]
    ValidationError { message: String, field: Option<String> },

    #[error("Conflict: {message}")]
    Conflict { message: String },

    #[error("Invalid state: {message}")]
    InvalidState { message: String, current_state: String },

    #[error("Internal error: {message}")]
    Internal {
        message: String,
        #[source]
        source: Option<Box<dyn std::error::Error + Send + Sync>>,
    },

    #[error("Service unavailable: {message}")]
    ServiceUnavailable { message: String },

    #[error("Domain error: {0}")]
    Domain(#[from] crate::MatError),
}
```

### IntoResponse 实现

```rust
impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        let status = self.status_code();
        let code = self.error_code().to_string();
        let message = self.to_string();

        // 根据错误类型提取额外详情
        let details = match &self {
            ApiError::NotFound { resource_type, id } => Some(ErrorDetails { ... }),
            ApiError::ValidationError { field, .. } => Some(ErrorDetails { ... }),
            ApiError::InvalidState { current_state, .. } => Some(ErrorDetails { ... }),
            _ => None,
        };

        // 日志记录
        match &self {
            ApiError::Internal { source, .. } | ApiError::BadRequest { source, .. } => {
                if let Some(src) = source {
                    tracing::error!(error = %self, source = %src, "API error");
                } else {
                    tracing::error!(error = %self, "API error");
                }
            }
            _ => {
                tracing::warn!(error = %self, "API error");
            }
        }

        let body = ErrorResponse { code, message, details, request_id: None };
        (status, Json(body)).into_response()
    }
}
```

### 类型别名

```rust
pub type ApiResult<T> = Result<T, ApiError>;
```

该别名简化了处理函数的返回类型签名。

## 关键代码路径与文件引用

### 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/api/error.rs
```

### 依赖关系

```
error.rs
├── 依赖：
│   ├── axum::{http::StatusCode, response::{IntoResponse, Response}, Json} - Web 框架集成
│   ├── serde::Serialize - 错误响应序列化
│   ├── thiserror::Error - 错误派生宏
│   └── uuid::Uuid - 资源 ID 处理
│   └── crate::MatError - 领域错误类型
├── 被依赖：
│   ├── handlers.rs - 所有处理函数返回 ApiResult<T>
│   ├── websocket.rs - WebSocket 错误处理
│   └── mod.rs - 重新导出 ApiError
```

### 错误传播路径

```
领域错误 (MatError)
    ↓
自动转换 (#[from] MatError) → ApiError::Domain
    ↓
IntoResponse::into_response()
    ↓
JSON 错误响应 + HTTP 状态码
```

### 使用示例（来自 handlers.rs）

```rust
// 资源未找到
pub async fn get_event(
    State(state): State<AppState>,
    Path(event_id): Path<Uuid>,
) -> ApiResult<Json<EventResponse>> {
    let event = state
        .get_event(event_id)
        .ok_or_else(|| ApiError::event_not_found(event_id))?;
    Ok(Json(event_to_response(event)))
}

// 验证错误
if request.latitude < -90.0 || request.latitude > 90.0 {
    return Err(ApiError::validation(
        "Latitude must be between -90 and 90",
        Some("latitude".to_string()),
    ));
}

// 状态错误
if !alert_data.alert.is_pending() {
    return Err(ApiError::InvalidState {
        message: "Alert is not in pending state".to_string(),
        current_state: format!("{:?}", alert_data.alert.status()),
    });
}
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `axum` | Web 框架，提供 `IntoResponse`, `StatusCode`, `Json` |
| `serde` | 错误响应结构体序列化 |
| `thiserror` | 错误类型派生宏，自动生成 `std::error::Error` 实现 |
| `uuid` | UUID 类型处理 |

### 内部模块依赖

| 模块 | 用途 |
|------|------|
| `crate::MatError` | 领域层错误类型，通过 `#[from]` 实现自动转换 |

### 与 Axum 的集成

Axum 的处理函数可以返回 `Result<T, E>`，其中 `E: IntoResponse`。`ApiError` 实现 `IntoResponse` 后，可以直接作为处理函数的返回错误类型：

```rust
pub async fn handler() -> ApiResult<Json<SomeResponse>> {
    // 如果返回 Err，Axum 会自动调用 into_response()
}
```

## 风险、边界与改进建议

### 当前风险

1. **request_id 未实现**：`ErrorResponse.request_id` 字段始终为 `None`，无法用于分布式追踪
2. **源错误信息可能泄露**：`Internal` 和 `BadRequest` 错误包含源错误，可能泄露内部实现细节
3. **日志级别不一致**：`BadRequest` 被记录为 ERROR 级别，但通常是客户端错误
4. **缺乏错误链**：没有保留完整的错误链信息，调试困难
5. **Domain 错误映射过于简单**：所有 `MatError` 都映射为 400，不够精确

### 边界情况

1. **源错误生命周期**：`source: Option<Box<dyn std::error::Error + Send + Sync>>` 需要确保错误对象生命周期足够长
2. **序列化失败**：如果 `ErrorResponse` 序列化失败，会导致 panic（虽然概率极低）
3. **UUID 格式**：资源 ID 使用 `to_string()` 转换，确保为标准的 UUID 字符串格式

### 改进建议

1. **实现 request_id 生成**：
   ```rust
   use axum::extract::Request;
   
   pub async fn middleware(req: Request, next: Next) -> Response {
       let request_id = generate_request_id();
       // 将 request_id 存入 request extensions
       // 在 IntoResponse 中从 extensions 取出
   }
   ```

2. **细化 MatError 映射**：
   ```rust
   impl From<MatError> for ApiError {
       fn from(err: MatError) -> Self {
           match err {
               MatError::Detection(msg) => ApiError::bad_request(msg),
               MatError::Localization(msg) => ApiError::internal(msg),
               MatError::Repository(msg) => ApiError::internal(msg),
               MatError::Domain(msg) => ApiError::ValidationError { message: msg, field: None },
               // ... 其他映射
           }
       }
   }
   ```

3. **添加错误链支持**：
   ```rust
   #[derive(Debug, Serialize)]
   pub struct ErrorResponse {
       // ... 现有字段
       pub cause: Option<Box<ErrorResponse>>, // 错误链
   }
   ```

4. **区分客户端/服务器错误日志级别**：
   ```rust
   // 4xx 错误记录为 WARN
   // 5xx 错误记录为 ERROR
   match status.as_u16() {
       400..=499 => tracing::warn!(...),
       500..=599 => tracing::error!(...),
       _ => tracing::info!(...),
   }
   ```

5. **添加错误分类**：
   ```rust
   pub enum ErrorCategory {
       Client,      // 客户端错误，不需要告警
       Server,      // 服务器错误，需要告警
       Security,    // 安全相关，需要审计
   }
   ```

6. **敏感信息过滤**：
   ```rust
   impl IntoResponse for ApiError {
       fn into_response(self) -> Response {
           // 在生产环境中，过滤掉内部错误详情
           let message = if is_production() && matches!(self, ApiError::Internal { .. }) {
               "Internal server error".to_string()
           } else {
               self.to_string()
           };
           // ...
       }
   }
   ```

### 测试覆盖

当前模块包含基础单元测试：
- `test_error_status_codes`：验证错误类型到 HTTP 状态码的映射
- `test_error_codes`：验证错误码字符串

建议增加：
- `IntoResponse` 实现测试
- 错误序列化测试
- 源错误链测试
- 日志记录测试（使用 `tracing_mock`）
- 边界情况测试（如超长错误消息）
