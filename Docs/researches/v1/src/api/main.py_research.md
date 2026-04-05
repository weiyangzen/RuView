# v1/src/api/main.py 研究文档

## 场景与职责

`v1/src/api/main.py` 是 WiFi-DensePose FastAPI 应用程序的核心入口文件，承担以下关键职责：

1. **应用生命周期管理**: 使用 `@asynccontextmanager` 实现应用的启动和关闭生命周期
2. **服务初始化与协调**: 初始化并启动 HardwareService、PoseService、StreamService 三大核心服务
3. **中间件配置**: 配置 CORS、认证、速率限制、可信主机等中间件
4. **异常处理**: 统一处理 HTTP 异常、验证错误和通用异常
5. **路由注册**: 注册健康检查、姿态估计、流处理等 API 路由
6. **后台任务管理**: 启动和停止后台流处理任务
7. **开发/生产环境适配**: 根据环境配置不同的文档端点和调试端点

## 功能点目的

### 1. 应用生命周期管理 (`lifespan`)
- **启动阶段**: 初始化所有服务 → 启动后台任务 → 记录启动成功
- **运行阶段**: 处理 API 请求
- **关闭阶段**: 停止流处理 → 关闭连接管理器 → 停止服务 → 记录关闭完成

### 2. 服务初始化 (`initialize_services`)
- 按顺序初始化硬件服务、姿态服务、流服务
- 创建 `PoseStreamHandler` 处理 WebSocket 流
- 将服务实例存储在 `app.state` 中供路由访问

### 3. 后台任务管理 (`start_background_tasks`)
- 启动姿态服务处理
- 根据配置启动实时姿态流处理

### 4. 中间件栈配置
- **速率限制中间件**: 可选启用，防止 API 滥用
- **认证中间件**: 可选启用，JWT 认证
- **CORS 中间件**: 跨域资源共享支持
- **可信主机中间件**: 生产环境限制访问主机

### 5. 异常处理体系
- **HTTP 异常**: 返回标准错误 JSON 格式
- **验证错误**: 返回详细的验证错误信息
- **通用异常**: 记录日志并返回 500 错误

### 6. 请求日志中间件
- 记录请求方法、路径、状态码、处理时间
- 添加 `X-Process-Time` 响应头

## 具体技术实现

### 关键流程

#### 1. 应用启动流程
```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # 1. 初始化服务
    await initialize_services(app)
    # 2. 启动后台任务
    await start_background_tasks(app)
    yield  # 应用运行期间
    # 3. 清理服务
    await cleanup_services(app)
```

#### 2. 服务初始化流程
```python
async def initialize_services(app: FastAPI):
    # 1. 硬件服务（CSI 数据采集）
    hardware_service = get_hardware_service()
    await hardware_service.initialize()
    
    # 2. 姿态服务（姿态估计算法）
    pose_service = get_pose_service()
    await pose_service.initialize()
    
    # 3. 流服务（WebSocket 数据流）
    stream_service = get_stream_service()
    await stream_service.initialize()
    
    # 4. 姿态流处理器
    pose_stream_handler = PoseStreamHandler(...)
    
    # 5. 存储到 app.state
    app.state.hardware_service = hardware_service
    app.state.pose_service = pose_service
    app.state.stream_service = stream_service
    app.state.pose_stream_handler = pose_stream_handler
```

#### 3. 中间件配置顺序
```python
# 1. 速率限制（最先处理，防止滥用）
if settings.enable_rate_limiting:
    app.add_middleware(RateLimitMiddleware)

# 2. 认证（在速率限制之后，确保认证前已限流）
if settings.enable_authentication:
    app.add_middleware(AuthMiddleware)

# 3. CORS（处理跨域）
app.add_middleware(CORSMiddleware, **cors_config)

# 4. 可信主机（生产环境）
if settings.is_production:
    app.add_middleware(TrustedHostMiddleware, allowed_hosts=settings.allowed_hosts)
```

### 数据结构

#### 应用状态 (app.state)
```python
app.state.hardware_service      # HardwareService 实例
app.state.pose_service          # PoseService 实例
app.state.stream_service        # StreamService 实例
app.state.pose_stream_handler   # PoseStreamHandler 实例
```

#### 错误响应格式
```python
{
    "error": {
        "code": int,           # HTTP 状态码
        "message": str,        # 错误消息
        "type": str,           # 错误类型
        "details": [...]       # 验证错误的详细信息（可选）
    }
}
```

### 关键配置项

| 配置项 | 类型 | 默认值 | 说明 |
|-------|------|-------|------|
| `enable_rate_limiting` | bool | True | 启用速率限制中间件 |
| `enable_authentication` | bool | True | 启用认证中间件 |
| `enable_real_time_processing` | bool | True | 启用实时姿态流处理 |
| `is_production` | bool | False | 生产环境模式 |
| `api_prefix` | str | "/api/v1" | API 路由前缀 |
| `docs_url` | str | "/docs" | Swagger UI 路径 |
| `metrics_enabled` | bool | True | 启用指标端点 |
| `enable_test_endpoints` | bool | False | 启用开发测试端点 |

## 关键代码路径与文件引用

### 模块依赖图

```
main.py (核心入口)
    ├── 配置层
    │   ├── src.config.settings.get_settings
    │   └── src.config.domains.get_domain_config
    │
    ├── 依赖注入层
    │   └── src.api.dependencies (get_*_service)
    │
    ├── 路由层
    │   ├── src.api.routers.pose
    │   ├── src.api.routers.stream
    │   └── src.api.routers.health
    │
    ├── 中间件层
    │   ├── src.api.middleware.auth.AuthMiddleware
    │   └── src.api.middleware.rate_limit.RateLimitMiddleware
    │
    └── WebSocket 层
        ├── src.api.websocket.connection_manager
        └── src.api.websocket.pose_stream.PoseStreamHandler
```

### API 端点注册

| 路由 | 前缀 | 标签 | 功能 |
|------|------|------|------|
| health.router | "/health" | Health | 健康检查 |
| pose.router | "/api/v1/pose" | Pose Estimation | 姿态估计 |
| stream.router | "/api/v1/stream" | Streaming | 流处理 |

### 动态端点（条件注册）

| 端点 | 条件 | 功能 |
|------|------|------|
| `/api/v1/metrics` | `settings.metrics_enabled` | 性能指标 |
| `/api/v1/dev/config` | `is_development && enable_test_endpoints` | 配置查看（开发）|
| `/api/v1/dev/reset` | `is_development && enable_test_endpoints` | 服务重置（开发）|

## 依赖与外部交互

### 外部库依赖

| 库 | 用途 |
|---|------|
| `fastapi.FastAPI` | Web 框架核心 |
| `fastapi.middleware.cors.CORSMiddleware` | 跨域处理 |
| `fastapi.middleware.trustedhost.TrustedHostMiddleware` | 主机验证 |
| `fastapi.responses.JSONResponse` | JSON 响应 |
| `starlette.exceptions.HTTPException` | HTTP 异常 |
| `uvicorn` | ASGI 服务器（主程序运行时）|

### 内部模块依赖

```python
# 配置
from src.config.settings import get_settings
from src.config.domains import get_domain_config

# 路由
from src.api.routers import pose, stream, health

# 中间件
from src.api.middleware.auth import AuthMiddleware
from src.api.middleware.rate_limit import RateLimitMiddleware

# 依赖注入
from src.api.dependencies import get_pose_service, get_stream_service, get_hardware_service

# WebSocket
from src.api.websocket.connection_manager import connection_manager
from src.api.websocket.pose_stream import PoseStreamHandler
```

## 风险、边界与改进建议

### 潜在风险

1. **服务启动失败处理**
   - 当前实现：任一服务初始化失败会导致整个应用启动失败
   - **风险等级**: 中
   - **建议**: 实现服务降级机制，非核心服务失败时继续启动
   ```python
   async def initialize_services(app: FastAPI):
       services = []
       for service_name, init_func in service_init_map.items():
           try:
               service = await init_func()
               services.append((service_name, service))
           except Exception as e:
               logger.error(f"{service_name} init failed: {e}")
               if service_name in CRITICAL_SERVICES:
                   raise
   ```

2. **后台任务异常处理**
   - 后台任务异常可能导致流处理停止
   - **风险等级**: 高
   - **建议**: 添加任务重启机制和异常恢复

3. **内存泄漏风险**
   - `pose_buffer` 和 `csi_buffer` 使用 `deque` 但大小未严格限制
   - **风险等级**: 低
   - **建议**: 定期清理缓冲区并监控内存使用

4. **中间件顺序依赖**
   - 认证中间件依赖速率限制中间件先执行
   - **风险等级**: 低
   - **建议**: 添加中间件顺序验证或文档说明

### 边界条件

1. **服务状态访问**
   - 路由通过 `request.app.state` 访问服务
   - 需要确保服务初始化完成后再处理请求
   - `/ready` 端点用于检查服务就绪状态

2. **开发/生产环境差异**
   - 开发环境：启用文档端点、测试端点、详细错误信息
   - 生产环境：禁用文档、限制主机、简化错误信息

3. **WebSocket 连接管理**
   - `connection_manager` 是全局单例
   - 应用关闭时需要正确清理所有连接

### 改进建议

1. **添加优雅关闭超时**
   ```python
   async def cleanup_services(app: FastAPI, timeout: float = 30.0):
       try:
           await asyncio.wait_for(_do_cleanup(app), timeout=timeout)
       except asyncio.TimeoutError:
           logger.warning("Service cleanup timed out, forcing exit")
   ```

2. **实现健康检查端点增强**
   ```python
   @app.get("/health/detailed")
   async def detailed_health(request: Request):
       checks = {}
       for service_name in ["hardware", "pose", "stream"]:
           service = getattr(request.app.state, f"{service_name}_service", None)
           checks[service_name] = await service.health_check() if service else {"status": "unavailable"}
       return {"status": "healthy" if all(c["status"] == "healthy" for c in checks.values()) else "degraded", "checks": checks}
   ```

3. **添加启动配置验证**
   ```python
   def validate_startup_config(settings):
       issues = []
       if settings.is_production:
           if settings.secret_key == "change-me":
               issues.append("Production requires custom secret_key")
           if "*" in settings.allowed_hosts:
               issues.append("Production should restrict allowed_hosts")
       return issues
   ```

4. **实现配置热重载**
   ```python
   @app.post("/admin/reload-config")
   async def reload_config(request: Request, current_user: Dict = Depends(get_admin_user)):
       # 重新加载配置并更新服务
       new_settings = get_settings(force_reload=True)
       for service in [request.app.state.pose_service, ...]:
           await service.update_config(new_settings)
   ```

5. **添加 Prometheus 指标导出**
   ```python
   from prometheus_client import Counter, Histogram
   
   request_count = Counter("api_requests_total", "Total requests", ["method", "endpoint"])
   request_duration = Histogram("api_request_duration_seconds", "Request duration")
   ```

6. **优化日志配置**
   - 添加结构化日志（JSON 格式）
   - 实现日志级别动态调整
   - 集成分布式追踪（OpenTelemetry）
