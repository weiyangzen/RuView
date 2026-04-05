# error_handler.py 深度研究报告

## 1. 场景与职责

### 1.1 核心场景
`error_handler.py` 是 WiFi-DensePose API 的**全局错误处理中间件**，负责捕获、处理和标准化应用程序中的所有异常。它确保 API 在任何情况下都能返回一致、安全且信息丰富的错误响应。

### 1.2 主要职责
- **全局异常捕获**: 捕获所有未处理的异常
- **错误标准化**: 将不同类型的异常转换为统一的错误响应格式
- **安全信息控制**: 在生产环境中隐藏敏感错误详情
- **请求上下文关联**: 将错误与请求 ID 关联便于调试
- **分类错误处理**: 针对数据库、外部服务等特定错误类型的处理

### 1.3 在架构中的位置
```
HTTP Request → RateLimitMiddleware → AuthMiddleware → CORS → API Routers
                                                              ↓
                                                    异常抛出
                                                              ↓
                                                    ErrorHandlingMiddleware
                                                              ↓
                                                    标准化错误响应
```

## 2. 功能点目的

### 2.1 ErrorResponse 类
| 功能 | 目的 |
|------|------|
| `to_dict()` | 将错误转换为字典格式 |
| `to_response()` | 转换为 FastAPI JSONResponse |

**标准化错误格式**:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "timestamp": "2024-01-15T10:30:00.000000",
    "details": { ... },
    "request_id": "uuid-string"
  }
}
```

### 2.2 ErrorHandler 类
| 方法 | 处理的异常类型 | 返回状态码 |
|------|----------------|------------|
| `handle_http_exception()` | FastAPI HTTPException | 按异常指定 |
| `handle_validation_error()` | RequestValidationError | 422 |
| `handle_pydantic_error()` | Pydantic ValidationError | 400 |
| `handle_generic_exception()` | 通用 Exception | 500 |
| `handle_database_error()` | 数据库相关异常 | 503 |
| `handle_external_service_error()` | 外部服务异常 | 502 |

### 2.3 ErrorHandlingMiddleware 类
| 功能 | 目的 |
|------|------|
| `__call__()` | ASGI 中间件入口，捕获所有异常 |
| `_is_database_error()` | 通过模块/类名识别数据库异常 |
| `_is_external_service_error()` | 识别外部 HTTP 客户端异常 |

### 2.4 自定义异常类
| 异常类 | 用途 | 状态码 |
|--------|------|--------|
| `CustomHTTPException` | 带错误码和上下文的 HTTP 异常 | 可配置 |
| `BusinessLogicError` | 业务逻辑错误 | 400 |
| `ResourceNotFoundError` | 资源不存在 | 404 |
| `ConflictError` | 资源冲突 | 409 |
| `ServiceUnavailableError` | 服务不可用 | 503 |

## 3. 具体技术实现

### 3.1 异常分类识别

```python
def _is_database_error(self, exc: Exception) -> bool:
    """通过异常模块和类名识别数据库异常"""
    database_exceptions = [
        "sqlalchemy",      # SQLAlchemy ORM
        "psycopg2",        # PostgreSQL 驱动
        "pymongo",         # MongoDB 驱动
        "redis",           # Redis 客户端
        "ConnectionError", # 连接错误
        "OperationalError", # 操作错误
        "IntegrityError",  # 完整性错误
    ]
    
    exc_module = getattr(type(exc), "__module__", "")
    exc_name = type(exc).__name__
    
    return any(
        db_exc in exc_module or db_exc in exc_name
        for db_exc in database_exceptions
    )

def _is_external_service_error(self, exc: Exception) -> bool:
    """识别外部 HTTP 服务异常"""
    external_exceptions = [
        "requests",      # requests 库
        "httpx",         # httpx 库
        "aiohttp",       # aiohttp 库
        "urllib",        # urllib 库
        "ConnectionError",
        "TimeoutError",
        "ConnectTimeout",
        "ReadTimeout",
    ]
    # ... 类似实现
```

### 3.2 验证错误格式化

```python
def handle_validation_error(self, request: Request, exc: RequestValidationError) -> ErrorResponse:
    # 将 Pydantic 验证错误转换为可读格式
    validation_details = []
    for error in exc.errors():
        validation_details.append({
            "field": ".".join(str(loc) for loc in error["loc"]),  # 字段路径
            "message": error["msg"],                              # 错误消息
            "type": error["type"],                                # 错误类型
            "input": error.get("input"),                          # 输入值
        })
    
    details = {
        "validation_errors": validation_details,
        "error_count": len(validation_details)
    }
    
    return ErrorResponse(
        error_code="VALIDATION_ERROR",
        message="Request validation failed",
        details=details,
        status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
        request_id=request_id
    )
```

**示例输出**:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "timestamp": "2024-01-15T10:30:00.000000",
    "details": {
      "validation_errors": [
        {
          "field": "body.username",
          "message": "Field required",
          "type": "missing",
          "input": null
        },
        {
          "field": "body.age",
          "message": "Input should be a valid integer",
          "type": "type_error",
          "input": "not_a_number"
        }
      ],
      "error_count": 2
    },
    "request_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

### 3.3 生产环境安全控制

```python
def handle_generic_exception(self, request: Request, exc: Exception) -> ErrorResponse:
    # ... 日志记录 ...
    
    # 生产环境隐藏内部错误详情
    if self.settings.is_production:
        message = "An internal server error occurred"
    else:
        message = str(exc) or "An unexpected error occurred"
    
    # 生产环境不返回堆栈跟踪
    details = {"exception_type": type(exc).__name__}
    if self.include_traceback:  # 仅在开发环境启用
        details["traceback"] = traceback.format_exception(...)
    
    return ErrorResponse(
        error_code="INTERNAL_SERVER_ERROR",
        message=message,
        details=details,
        status_code=500,
        request_id=request_id
    )
```

### 3.4 状态码到错误码映射

```python
def _get_error_code_for_status(self, status_code: int) -> str:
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
    return error_codes.get(status_code, "HTTP_ERROR")
```

### 3.5 请求上下文关联

```python
# 从日志上下文获取请求 ID
request_context = get_request_context()
request_id = request_context.get("request_id")

# 添加到错误响应
error_response = ErrorResponse(
    ...,
    request_id=request_id
)

# 同时在响应头中返回
headers = {}
if request_id:
    headers["X-Request-ID"] = request_id

return JSONResponse(
    status_code=status_code,
    content=error_response.to_dict(),
    headers=headers
)
```

### 3.6 中间件异常处理流程

```python
async def __call__(self, scope, receive, send):
    if scope["type"] != "http":
        await self.app(scope, receive, send)
        return
    
    try:
        await self.app(scope, receive, send)
    except Exception as exc:
        # 创建请求对象用于错误处理
        request = Request(scope, receive)
        
        # 根据异常类型选择处理器
        if isinstance(exc, HTTPException):
            error_response = self.error_handler.handle_http_exception(request, exc)
        elif isinstance(exc, RequestValidationError):
            error_response = self.error_handler.handle_validation_error(request, exc)
        elif isinstance(exc, ValidationError):
            error_response = self.error_handler.handle_pydantic_error(request, exc)
        else:
            # 检查特定错误类型
            if self._is_database_error(exc):
                error_response = self.error_handler.handle_database_error(request, exc)
            elif self._is_external_service_error(exc):
                error_response = self.error_handler.handle_external_service_error(request, exc)
            else:
                error_response = self.error_handler.handle_generic_exception(request, exc)
        
        # 发送错误响应
        response = error_response.to_response()
        await response(scope, receive, send)
```

## 4. 关键代码路径与文件引用

### 4.1 核心文件
| 文件 | 作用 |
|------|------|
| `v1/src/middleware/error_handler.py` | 错误处理中间件实现 (505 行) |
| `v1/src/config/settings.py` | 配置设置 (debug, is_development, is_production) |
| `v1/src/logger.py` | 请求上下文获取 (`get_request_context`) |
| `v1/src/app.py` | 异常处理器注册 |

### 4.2 配置依赖

```python
# settings.py 中的相关配置
debug: bool = False
environment: str = "development"  # 影响 is_production/is_development

@property
def is_development(self) -> bool:
    return self.environment == "development"

@property
def is_production(self) -> bool:
    return self.environment == "production"
```

### 4.3 异常处理器注册

```python
# app.py - 使用异常处理器而非中间件
def setup_exception_handlers(app: FastAPI):
    error_handler = ErrorHandler(settings)
    
    @app.exception_handler(HTTPException)
    async def http_exception_handler(request: Request, exc: HTTPException):
        error_response = error_handler.handle_http_exception(request, exc)
        return error_response.to_response()
    
    @app.exception_handler(StarletteHTTPException)
    async def starlette_http_exception_handler(request: Request, exc: StarletteHTTPException):
        fastapi_exc = HTTPException(status_code=exc.status_code, detail=exc.detail)
        error_response = error_handler.handle_http_exception(request, fastapi_exc)
        return error_response.to_response()
    
    @app.exception_handler(RequestValidationError)
    async def validation_exception_handler(request: Request, exc: RequestValidationError):
        error_response = error_handler.handle_validation_error(request, exc)
        return error_response.to_response()
    
    @app.exception_handler(ValidationError)
    async def pydantic_exception_handler(request: Request, exc: ValidationError):
        error_response = error_handler.handle_pydantic_error(request, exc)
        return error_response.to_response()
    
    @app.exception_handler(Exception)
    async def generic_exception_handler(request: Request, exc: Exception):
        error_response = error_handler.handle_generic_exception(request, exc)
        return error_response.to_response()
```

**注意**: 代码注释说明使用异常处理器而非中间件是为了 "避免 ASGI 冲突"。

### 4.4 错误处理流程

```
异常抛出
    ↓
FastAPI 异常处理器捕获
    ↓
ErrorHandler.handle_*_error()
    ↓
ErrorResponse 对象创建
    ↓
to_response() → JSONResponse
    ↓
返回给客户端
```

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `fastapi` | HTTPException, Request, Response, JSONResponse, status, RequestValidationError |
| `starlette.exceptions` | StarletteHTTPException |
| `pydantic` | ValidationError |
| `src.config.settings.Settings` | 配置访问 |
| `src.logger.get_request_context` | 获取请求上下文 |

### 5.2 与日志系统的交互

```python
# 所有错误处理器都记录日志
logger.warning(f"HTTP {exc.status_code}: {exc.detail} ...")  # HTTP 异常
logger.warning(f"Validation error: {exc.errors()} ...")      # 验证错误
logger.error(f"Unhandled exception: ...", exc_info=True)     # 未处理异常
```

### 5.3 与监控系统的潜在集成

```python
# 可在错误处理器中添加监控
async def handle_generic_exception(self, request: Request, exc: Exception):
    # 现有日志记录...
    
    # 建议: 添加到监控系统
    metrics.increment("errors.total", tags={
        "type": type(exc).__name__,
        "path": request.url.path,
    })
    
    # 建议: 严重错误发送告警
    if status_code >= 500:
        await alert_service.send_alert(f"Server error: {exc}")
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 异常类型识别不准确 | **中** | 通过字符串匹配识别数据库/外部服务异常，可能误判 |
| 中间件未实际使用 | **低** | ErrorHandlingMiddleware 类定义但未在 app.py 中使用 |
| 缺少错误聚合 | **中** | 没有按错误类型、端点聚合统计 |
| 堆栈跟踪信息泄露 | **低** | 虽然生产环境禁用，但配置错误可能导致泄露 |

### 6.2 边界情况

1. **异步异常处理**:
   - 中间件中的异常处理器是同步的
   - 如果错误处理器需要异步操作 (如发送告警)，需要特殊处理

2. **ASGI 非 HTTP 请求**:
   - 中间件会跳过 WebSocket 等非 HTTP 请求
   - WebSocket 错误需要单独处理

3. **非常大的验证错误**:
   - 如果请求体有大量验证错误，响应可能非常大
   - 建议限制返回的错误数量

4. **循环引用错误**:
   - 某些异常可能在处理过程中引发新的异常
   - 可能导致无限循环

### 6.3 改进建议

#### 高优先级

1. **增强异常识别**
```python
# 建议: 使用异常继承而非字符串匹配
class DatabaseError(Exception):
    """数据库错误基类"""
    pass

class ExternalServiceError(Exception):
    """外部服务错误基类"""
    pass

# 在错误处理器中
if isinstance(exc, DatabaseError):
    return self.handle_database_error(request, exc)
```

2. **错误聚合和监控**
```python
class ErrorHandler:
    def __init__(self, settings: Settings):
        self.error_counts = defaultdict(int)
        self.error_window = deque(maxlen=1000)  # 最近 1000 个错误
    
    def handle_generic_exception(self, request: Request, exc: Exception):
        # 记录错误统计
        error_key = f"{type(exc).__name__}:{request.url.path}"
        self.error_counts[error_key] += 1
        self.error_window.append({
            "time": time.time(),
            "type": type(exc).__name__,
            "path": request.url.path,
        })
        
        # 检查错误率阈值
        if self._is_error_rate_high(error_key):
            self._trigger_circuit_breaker(error_key)
```

3. **添加错误采样**
```python
def handle_generic_exception(self, request: Request, exc: Exception):
    # 只记录部分错误详情 (避免日志过大)
    if random.random() < 0.1:  # 10% 采样
        logger.error(f"Error sample: {exc}", exc_info=True)
    else:
        logger.error(f"Error occurred: {type(exc).__name__}")
```

#### 中优先级

4. **用户友好的错误消息**
```python
# 建议: 为常见错误提供用户友好的消息
ERROR_MESSAGES = {
    "DATABASE_ERROR": "服务暂时不可用，请稍后重试",
    "VALIDATION_ERROR": "请求参数有误，请检查输入",
    "RATE_LIMIT_EXCEEDED": "请求过于频繁，请稍后再试",
}

def handle_database_error(self, request: Request, exc: Exception):
    message = ERROR_MESSAGES.get("DATABASE_ERROR") if self.settings.is_production else str(exc)
    # ...
```

5. **错误报告 API**
```python
# 建议: 添加错误报告端点
@app.post("/api/v1/report-error")
async def report_client_error(error_report: ClientErrorReport):
    """接收客户端错误报告"""
    logger.error(f"Client error: {error_report.message}", extra={
        "user_agent": error_report.user_agent,
        "url": error_report.url,
        "stack": error_report.stack_trace,
    })
```

6. **集成 Sentry**
```python
# 建议: 集成 Sentry 进行错误追踪
import sentry_sdk

class ErrorHandler:
    def handle_generic_exception(self, request: Request, exc: Exception):
        # 发送到 Sentry
        sentry_sdk.capture_exception(exc)
        # ...
```

#### 低优先级

7. **错误恢复建议**:
   - 在错误响应中添加恢复建议
   - 例如: "请检查数据库连接配置" 或 "联系系统管理员"

8. **多语言错误消息**:
   - 根据请求的语言头返回本地化错误消息

### 6.4 测试建议

```python
# tests/integration/test_error_handling.py

async def test_validation_error_format():
    """测试验证错误格式"""
    response = await client.post("/api/pose", json={"invalid": "data"})
    assert response.status_code == 422
    data = response.json()
    assert "error" in data
    assert "code" in data["error"]
    assert "validation_errors" in data["error"]["details"]

async def test_production_error_masking():
    """测试生产环境错误信息隐藏"""
    # 模拟生产环境
    with patch("src.config.settings.Settings.is_production", True):
        response = await client.get("/api/trigger-error")
        assert response.status_code == 500
        data = response.json()
        assert "internal server error" in data["error"]["message"].lower()
        assert "traceback" not in data["error"].get("details", {})
```

### 6.5 配置建议

```python
# 开发环境
DEBUG=true
LOG_LEVEL=DEBUG

# 生产环境
DEBUG=false
LOG_LEVEL=WARNING
# 确保不泄露敏感信息
```
