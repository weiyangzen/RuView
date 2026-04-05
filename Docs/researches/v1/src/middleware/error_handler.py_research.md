# error_handler.py 研究文档

## 场景与职责

`error_handler.py` 是 WiFi-DensePose API 的全局错误处理中间件，负责统一捕获、处理和格式化应用程序中的所有异常。该模块确保 API 对外提供一致的错误响应格式，同时内部保留详细的错误信息用于调试。

**核心职责：**
1. 统一错误响应格式（JSON 标准化）
2. 异常分类处理（HTTP、验证、数据库、外部服务）
3. 错误日志记录与追踪
4. 生产环境敏感信息过滤
5. 请求上下文关联（request_id）

**适用场景：**
- API 端点异常处理
- 请求验证失败处理
- 数据库连接错误处理
- 外部服务调用失败
- 未预期异常兜底

---

## 功能点目的

### 1. ErrorResponse - 错误响应模型
- **目的**：标准化的错误响应数据结构
- **字段**：
  - `error_code`: 机器可读的错误代码
  - `message`: 人类可读的错误信息
  - `details`: 详细错误信息（可选）
  - `timestamp`: ISO 格式时间戳
  - `request_id`: 请求追踪 ID

### 2. ErrorHandler - 错误处理器
- **目的**：分类处理不同类型的异常
- **处理器**：
  - `handle_http_exception`: FastAPI HTTPException
  - `handle_validation_error`: 请求验证错误（422）
  - `handle_pydantic_error`: Pydantic 模型验证错误
  - `handle_database_error`: 数据库相关错误（503）
  - `handle_external_service_error`: 外部服务错误（502）
  - `handle_generic_exception`: 兜底异常处理（500）

### 3. ErrorHandlingMiddleware - 错误处理中间件
- **目的**：ASGI 级别的异常捕获
- **功能**：
  - 捕获所有下游异常
  - 异常类型自动识别
  - 转换为标准错误响应

### 4. setup_error_handling - 异常处理器注册
- **目的**：向 FastAPI 应用注册异常处理器
- **方式**：使用 `@app.exception_handler` 装饰器

### 5. 自定义异常类
- **目的**：提供语义化的业务异常
- **类型**：
  - `CustomHTTPException`: 基础自定义异常
  - `BusinessLogicError`: 业务逻辑错误（400）
  - `ResourceNotFoundError`: 资源不存在（404）
  - `ConflictError`: 资源冲突（409）
  - `ServiceUnavailableError`: 服务不可用（503）

---

## 具体技术实现

### 错误响应格式

#### 标准错误响应结构
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "timestamp": "2024-01-15T10:30:00.000000",
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "details": {
      "validation_errors": [
        {
          "field": "body.username",
          "message": "field required",
          "type": "missing",
          "input": null
        }
      ],
      "error_count": 1
    }
  }
}
```

### 异常分类处理流程

#### 1. HTTP 异常处理（`handle_http_exception`）
```python
# 输入: HTTPException(status_code=404, detail="User not found")
# 输出: ErrorResponse(
#   error_code="NOT_FOUND",
#   message="User not found",
#   status_code=404
# )

处理步骤:
1. 提取状态码和详细信息
2. 映射状态码到错误代码（_get_error_code_for_status）
3. 记录警告日志（包含请求方法和路径）
4. 调试模式下包含 traceback
5. 返回 ErrorResponse
```

#### 2. 验证错误处理（`handle_validation_error`）
```python
# FastAPI RequestValidationError 处理
# 格式化 Pydantic 验证错误为结构化数据

validation_details = [
    {
        "field": ".".join(str(loc) for loc in error["loc"]),  # "body.username"
        "message": error["msg"],                              # "field required"
        "type": error["type"],                                # "missing"
        "input": error.get("input")                          # 原始输入值
    }
    for error in exc.errors()
]
```

#### 3. 数据库错误处理（`handle_database_error`）
```python
# 异常类型检测（_is_database_error）
database_exceptions = [
    "sqlalchemy", "psycopg2", "pymongo", "redis",
    "ConnectionError", "OperationalError", "IntegrityError"
]

# 生产环境返回通用消息
message = "Database operation failed" if is_production else str(exc)
status_code = 503  # Service Unavailable
```

#### 4. 外部服务错误处理（`handle_external_service_error`）
```python
# 检测 HTTP 客户端异常
external_exceptions = [
    "requests", "httpx", "aiohttp", "urllib",
    "ConnectionError", "TimeoutError", "ConnectTimeout", "ReadTimeout"
]

status_code = 502  # Bad Gateway
message = "External service unavailable" if is_production else str(exc)
```

### 状态码到错误代码映射
```python
error_codes = {
    400: "BAD_REQUEST",
    401: "UNAUTHORIZED",
    403: "FORBIDDEN",
    404: "NOT_FOUND",
    405: "METHOD_NOT_ALLOWED",
    409: "CONFLICT",
    422: "UNPROCESSABLE_ENTITY",
    429: "TOO_MANY_REQUESTS",
    500: "INTERNAL_SERVER_ERROR",
    502: "BAD_GATEWAY",
    503: "SERVICE_UNAVAILABLE",
    504: "GATEWAY_TIMEOUT",
}
```

### 中间件异常捕获流程
```
1. 包装下游应用调用
2. 捕获所有异常
3. 创建 Request 对象用于错误处理
4. 异常类型识别:
   ├─ HTTPException → handle_http_exception
   ├─ RequestValidationError → handle_validation_error
   ├─ ValidationError → handle_pydantic_error
   └─ 其他异常:
       ├─ _is_database_error → handle_database_error
       ├─ _is_external_service_error → handle_external_service_error
       └─ handle_generic_exception
5. 转换为 JSONResponse
6. 发送响应
```

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `v1/src/middleware/error_handler.py` (505 行)

### 依赖文件
| 文件路径 | 用途 |
|---------|------|
| `v1/src/config/settings.py` | Settings 配置类，提供 debug, is_development, is_production |
| `v1/src/logger.py` | get_request_context 函数，获取请求上下文（request_id） |

### 被依赖文件
| 文件路径 | 用途 |
|---------|------|
| `v1/src/app.py` | 调用 setup_error_handling 注册异常处理器 |

### 配置项（来自 settings.py）
```python
debug: bool = False           # 调试模式（控制 traceback 显示）
is_development: bool         # 开发环境标志
is_production: bool          # 生产环境标志（控制错误详情暴露）
```

---

## 依赖与外部交互

### 外部库依赖
| 库 | 用途 |
|---|------|
| `fastapi` | HTTPException, Request, Response, status, JSONResponse, RequestValidationError |
| `starlette` | HTTPException as StarletteHTTPException |
| `pydantic` | ValidationError |

### 内部模块依赖
```python
from src.config.settings import Settings      # 配置管理
from src.logger import get_request_context    # 请求上下文获取
```

### 与 FastAPI 集成
- 通过 `setup_error_handling(app, settings)` 注册异常处理器
- 支持两种模式：
  1. 异常处理器模式（当前使用）：`@app.exception_handler`
  2. 中间件模式（保留参考）：`ErrorHandlingMiddleware`

### 与日志系统集成
- 使用 `logger.warning()` 记录客户端错误（4xx）
- 使用 `logger.error()` 记录服务器错误（5xx）
- 包含 `exc_info=True` 记录完整异常堆栈

---

## 风险、边界与改进建议

### 已知风险

#### 1. **信息泄露风险（中危）**
- **问题**：`include_traceback = settings.debug and settings.is_development` 逻辑
- **风险**：如果 `debug=True` 但 `is_development=False`（如测试环境），可能暴露 traceback
- **建议**：简化为 `include_traceback = settings.is_development`

#### 2. **异常识别局限**
- **问题**：`_is_database_error` 和 `_is_external_service_error` 基于字符串匹配
- **风险**：可能误判或漏判某些异常类型
- **示例**：自定义数据库异常类可能不包含 "sqlalchemy" 字符串

#### 3. **中间件模式未使用**
- **问题**：`ErrorHandlingMiddleware` 类已实现但未实际使用
- **注释说明**："We use exception handlers instead of custom middleware to avoid ASGI conflicts"
- **风险**：代码维护负担，可能过时

#### 4. **请求上下文依赖**
- **问题**：依赖 `get_request_context()` 获取 request_id
- **风险**：如果日志上下文未正确设置，request_id 可能为 None

### 边界情况

#### 1. **生产环境信息过滤**
```python
# 生产环境只返回通用消息
if self.settings.is_production:
    message = "An internal server error occurred"
else:
    message = str(exc) or "An unexpected error occurred"
```

#### 2. **验证错误字段路径**
- 支持嵌套字段：`body.user.address.zipcode`
- 支持数组索引：`body.items.0.name`

#### 3. **自定义异常上下文**
```python
# CustomHTTPException 支持附加上下文
raise ResourceNotFoundError(
    resource="User",
    identifier="user-123"
)
# 响应包含: context: {"resource": "User", "identifier": "user-123"}
```

### 改进建议

#### 1. **异常类型注册机制**
```python
class ErrorHandler:
    def __init__(self, settings: Settings):
        self.exception_handlers: Dict[Type[Exception], Callable] = {}
    
    def register(self, exc_type: Type[Exception], handler: Callable):
        self.exception_handlers[exc_type] = handler
    
    def handle(self, exc: Exception) -> ErrorResponse:
        for exc_type, handler in self.exception_handlers.items():
            if isinstance(exc, exc_type):
                return handler(exc)
        return self.handle_generic_exception(exc)
```

#### 2. **错误代码枚举**
```python
from enum import Enum

class ErrorCode(str, Enum):
    VALIDATION_ERROR = "VALIDATION_ERROR"
    RESOURCE_NOT_FOUND = "RESOURCE_NOT_FOUND"
    DATABASE_ERROR = "DATABASE_ERROR"
    # ...
```

#### 3. **错误报告Webhook**
```python
async def send_error_notification(error_response: ErrorResponse):
    """发送错误通知到监控服务"""
    if error_response.status_code >= 500:
        await webhook_client.send({
            "error": error_response.to_dict(),
            "severity": "high" if status_code >= 500 else "medium"
        })
```

#### 4. **错误率监控**
```python
class ErrorMetrics:
    """跟踪错误率指标"""
    def __init__(self):
        self.error_counts: Dict[str, int] = defaultdict(int)
    
    def record_error(self, error_code: str):
        self.error_counts[error_code] += 1
        # 超过阈值时触发告警
        if self.error_counts[error_code] > THRESHOLD:
            self.trigger_alert(error_code)
```

#### 5. **用户友好错误消息**
```python
# 添加用户友好消息映射
user_friendly_messages = {
    "DATABASE_ERROR": "系统暂时不可用，请稍后重试",
    "VALIDATION_ERROR": "输入数据格式不正确，请检查后重试",
    # ...
}

def get_user_message(self, error_code: str) -> str:
    return user_friendly_messages.get(error_code, self.message)
```

#### 6. **请求重试建议**
```python
# 在错误响应中添加重试建议
if error_code in ["DATABASE_ERROR", "EXTERNAL_SERVICE_ERROR"]:
    details["retryable"] = True
    details["suggested_retry_after"] = 5  # 秒
```

### 测试建议

1. **异常覆盖测试**：确保所有异常类型都有测试用例
2. **生产环境模拟**：测试 `is_production=True` 时的信息过滤
3. **并发异常处理**：验证高并发下的错误处理性能
4. **内存泄漏检查**：确保异常对象被正确回收

### 监控指标建议

- 错误率（按错误代码分类）
- 5xx 错误占比
- 平均错误响应时间
- 最频繁的错误类型
