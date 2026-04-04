# v1/src/api/routers 深度研究文档

> **研究范围**: `v1/src/api/routers/` 目录及其直接依赖上下文  
> **研究目标**: WiFi-DensePose API 路由层实现  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 架构定位

`v1/src/api/routers/` 是 WiFi-DensePose 系统的 **API 网关层**，基于 FastAPI 框架实现，负责：

- **HTTP REST API 端点暴露**: 提供姿态估计、健康检查、流管理等核心功能
- **WebSocket 实时通信**: 支持姿态数据的实时流式传输
- **请求路由与分发**: 将外部请求路由到对应的服务层
- **协议转换**: 将 HTTP/WebSocket 请求转换为内部服务调用

### 1.2 业务场景

| 场景 | 描述 | 对应 Router |
|------|------|-------------|
| 姿态估计查询 | 获取当前/历史姿态估计数据 | `pose.py` |
| 实时数据流 | WebSocket 实时姿态数据推送 | `stream.py` |
| 系统健康监控 | 健康检查、就绪检查、指标收集 | `health.py` |
| 系统管理 | 服务启停、客户端管理、广播 | `stream.py` |

### 1.3 核心职责边界

```
┌─────────────────────────────────────────────────────────────┐
│                    API Routers Layer                        │
├─────────────────────────────────────────────────────────────┤
│  ✅ 请求验证 (Pydantic Models)                               │
│  ✅ 认证/授权检查 (依赖注入)                                  │
│  ✅ 路由分发到 Service 层                                    │
│  ✅ 响应序列化 (JSON/WebSocket)                              │
│  ✅ 错误处理与 HTTP 状态码映射                                │
├─────────────────────────────────────────────────────────────┤
│  ❌ 业务逻辑处理 (由 Service 层负责)                          │
│  ❌ 数据持久化 (由 Repository 层负责)                         │
│  ❌ CSI 信号处理 (由 Core 层负责)                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 health.py - 健康检查路由

**文件路径**: `v1/src/api/routers/health.py` (421 行)

| 端点 | 方法 | 功能目的 | 认证要求 |
|------|------|----------|----------|
| `/health` | GET | 综合系统健康检查，返回各组件状态 | 公开 |
| `/ready` | GET | 系统就绪检查，用于 K8s 就绪探针 | 公开 |
| `/live` | GET | 存活检查，用于 K8s 存活探针 | 公开 |
| `/metrics` | GET | 详细系统指标（CPU/内存/磁盘/网络） | 可选认证 |
| `/version` | GET | 应用版本信息 | 公开 |

**关键数据结构**:

```python
# ComponentHealth - 组件健康状态
{
    "name": str,              # 组件名称
    "status": str,            # healthy/degraded/unhealthy
    "message": Optional[str], # 状态消息
    "last_check": datetime,   # 最后检查时间
    "uptime_seconds": float,  # 运行时间
    "metrics": Dict[str, Any] # 组件指标
}

# SystemHealth - 整体系统健康
{
    "status": str,            # 整体状态
    "timestamp": datetime,
    "uptime_seconds": float,
    "components": Dict[str, ComponentHealth],
    "system_metrics": Dict[str, Any]
}
```

**健康检查流程**:
```
1. 从 app.state 获取服务实例 (hardware_service, pose_service, stream_service)
2. 并行执行各服务的 health_check() 方法
3. 聚合状态：任一服务 unhealthy → 整体 degraded/unhealthy
4. 收集系统级指标 (psutil)
5. 返回结构化响应
```

### 2.2 pose.py - 姿态估计路由

**文件路径**: `v1/src/api/routers/pose.py` (420 行)

| 端点 | 方法 | 功能目的 | 认证要求 |
|------|------|----------|----------|
| `/current` | GET | 获取当前姿态估计数据 | 可选 |
| `/analyze` | POST | 触发自定义参数的姿态分析 | 必需 |
| `/zones/{zone_id}/occupancy` | GET | 获取指定区域 occupancy | 可选 |
| `/zones/summary` | GET | 获取所有区域汇总信息 | 可选 |
| `/historical` | POST | 查询历史姿态数据（最多7天） | 必需 |
| `/activities` | GET | 获取最近检测到的活动 | 可选 |
| `/calibrate` | POST | 启动系统校准流程 | 必需 |
| `/calibration/status` | GET | 获取校准状态 | 必需 |
| `/stats` | GET | 获取姿态估计统计信息 | 可选 |

**核心请求/响应模型**:

```python
# PoseEstimationRequest - 姿态估计请求
{
    "zone_ids": Optional[List[str]],           # 指定区域
    "confidence_threshold": Optional[float],   # 置信度阈值 (0.0-1.0)
    "max_persons": Optional[int],              # 最大检测人数 (1-50)
    "include_keypoints": bool,                 # 是否包含关键点
    "include_segmentation": bool               # 是否包含分割掩码
}

# PersonPose - 单个人物姿态
{
    "person_id": str,
    "confidence": float,
    "bounding_box": {"x": float, "y": float, "width": float, "height": float},
    "keypoints": Optional[List[{"name": str, "x": float, "y": float, "confidence": float}]],
    "segmentation": Optional[Dict],
    "zone_id": Optional[str],
    "activity": Optional[str],
    "timestamp": datetime
}

# PoseEstimationResponse - 姿态估计响应
{
    "timestamp": datetime,
    "frame_id": str,
    "persons": List[PersonPose],
    "zone_summary": Dict[str, int],  # 区域人数统计
    "processing_time_ms": float,
    "metadata": Dict[str, Any]
}
```

**历史数据查询限制**:
- 时间范围限制：最多 7 天 (`timedelta(days=7)`)
- 聚合间隔：60-3600 秒
- 认证要求：必须认证

### 2.3 stream.py - 流管理路由

**文件路径**: `v1/src/api/routers/stream.py` (465 行)

| 端点 | 方法 | 类型 | 功能目的 | 认证要求 |
|------|------|------|----------|----------|
| `/pose` | WebSocket | WS | 实时姿态数据流 | Token 查询参数 |
| `/events` | WebSocket | WS | 实时事件流 | Token 查询参数 |
| `/status` | GET | HTTP | 获取流服务状态 | 公开 |
| `/start` | POST | HTTP | 启动流服务 | 必需 |
| `/stop` | POST | HTTP | 停止流服务 | 必需 |
| `/clients` | GET | HTTP | 获取已连接客户端列表 | 必需 |
| `/clients/{client_id}` | DELETE | HTTP | 断开指定客户端 | 必需 |
| `/broadcast` | POST | HTTP | 广播消息到客户端 | 必需 |
| `/metrics` | GET | HTTP | 获取流性能指标 | 公开 |

**WebSocket 连接流程**:
```
1. 客户端发起 WebSocket 连接 (/api/v1/stream/pose?zone_ids=...&token=...)
2. 服务端 accept 连接
3. 认证检查（如果启用）
4. 注册到 ConnectionManager
5. 发送 connection_established 确认
6. 进入消息循环：
   - 接收客户端消息（ping, update_config, get_status）
   - 发送姿态数据流
7. 断开时清理连接
```

**WebSocket 消息协议**:

```python
# 客户端 → 服务端
{
    "type": "ping" | "update_config" | "get_status",
    "config": Optional[Dict]  # 用于 update_config
}

# 服务端 → 客户端
{
    "type": "pong" | "config_updated" | "status" | "pose_data" | "error",
    "timestamp": str,
    ...
}
```

---

## 3. 具体技术实现

### 3.1 依赖注入系统

**文件**: `v1/src/api/dependencies.py` (467 行)

依赖注入使用 FastAPI 的 `Depends` 机制，实现服务解耦：

```python
# 服务依赖（带 LRU 缓存）
@lru_cache()
def get_pose_service() -> PoseService:
    return PoseService(settings=settings, domain_config=domain_config)

@lru_cache()
def get_stream_service() -> StreamService:
    return StreamService(settings=settings, domain_config=domain_config)

@lru_cache()
def get_hardware_service() -> HardwareService:
    return HardwareService(settings=settings, domain_config=domain_config)

# 认证依赖
async def get_current_user(
    credentials: Optional[HTTPAuthorizationCredentials] = Depends(security)
) -> Optional[Dict[str, Any]]:
    # JWT 验证逻辑
    ...

async def require_auth(
    current_user: Dict = Depends(get_current_active_user)
) -> Dict[str, Any]:
    # 强制认证
    ...
```

**依赖关系图**:
```
Router Endpoint
    ├── Depends(get_pose_service) → PoseService
    ├── Depends(get_stream_service) → StreamService
    ├── Depends(get_hardware_service) → HardwareService
    ├── Depends(get_current_user) → Optional[Dict] (可选认证)
    └── Depends(require_auth) → Dict (强制认证)
```

### 3.2 WebSocket 连接管理

**文件**: `v1/src/api/websocket/connection_manager.py` (461 行)

`ConnectionManager` 类管理所有 WebSocket 连接：

```python
class ConnectionManager:
    def __init__(self):
        self.connections: Dict[str, WebSocketConnection] = {}
        self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)
        self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)
        self.metrics = {...}
```

**核心方法**:

| 方法 | 功能 | 复杂度 |
|------|------|--------|
| `connect()` | 注册新连接，生成 UUID | O(1) |
| `disconnect()` | 断开连接，清理索引 | O(z) z=zone数量 |
| `broadcast()` | 按类型/区域广播消息 | O(n) n=连接数 |
| `send_to_client()` | 单客户端发送 | O(1) |
| `update_client_config()` | 更新客户端配置 | O(z) |

**连接索引策略**:
- 主索引：`connections[client_id] → WebSocketConnection`
- 类型索引：`connections_by_type[stream_type] → Set[client_id]`
- 区域索引：`connections_by_zone[zone_id] → Set[client_id]`

### 3.3 姿态流处理器

**文件**: `v1/src/api/websocket/pose_stream.py` (384 行)

`PoseStreamHandler` 负责姿态数据的实时流式传输：

```python
class PoseStreamHandler:
    def __init__(self, connection_manager, pose_service, stream_service):
        self.stream_config = {
            "fps": 30,
            "min_confidence": 0.5,
            "include_metadata": True,
            "buffer_size": 100
        }
```

**流循环实现**:
```python
async def _stream_loop(self):
    while self.is_streaming:
        # 1. 获取当前姿态数据
        pose_data = await self.pose_service.get_current_pose_data()
        
        # 2. 处理并广播
        if pose_data:
            await self._process_and_broadcast_pose_data(pose_data)
        
        # 3. 控制帧率
        await asyncio.sleep(1.0 / self.stream_config["fps"])
```

### 3.4 认证中间件集成

**文件**: `v1/src/api/middleware/auth.py` (303 行)

AuthMiddleware 处理 JWT 认证：

```python
class AuthMiddleware(BaseHTTPMiddleware):
    def __init__(self, app):
        self.public_paths = {"/", "/docs", "/health", "/ready", "/live", ...}
        self.protected_paths = {
            "/api/v1/pose/analyze",
            "/api/v1/pose/calibrate",
            "/api/v1/stream/start",
            ...
        }
```

**认证流程**:
```
1. 检查是否为公开路径 → 直接通过
2. 从 Header/Query/Cookie 提取 Token
3. JWT 解码与验证
4. 将用户信息写入 request.state.user
5. 继续处理或返回 401
```

### 3.5 限流中间件集成

**文件**: `v1/src/api/middleware/rate_limit.py` (325 行)

RateLimitMiddleware 实现滑动窗口限流：

```python
class RateLimitMiddleware(BaseHTTPMiddleware):
    def __init__(self, app):
        self.rate_limits = {
            "anonymous": {"requests": 100, "window": 3600, "burst": 10},
            "authenticated": {"requests": 1000, "window": 3600, "burst": 50},
            "admin": {"requests": 10000, "window": 3600, "burst": 100}
        }
```

**限流策略**:
- 匿名用户：100 请求/小时
- 认证用户：1000 请求/小时
- 管理员：10000 请求/小时
- 特定端点额外限制（如 `/calibrate`: 1 请求/5分钟）

---

## 4. 关键代码路径与文件引用

### 4.1 请求处理流程

```
HTTP Request
    ↓
v1/src/api/main.py:app (FastAPI 实例)
    ↓
Middleware Chain:
    - RateLimitMiddleware (v1/src/api/middleware/rate_limit.py:20)
    - AuthMiddleware (v1/src/api/middleware/auth.py:19)
    - CORS Middleware
    ↓
Router Dispatch:
    - health.router (v1/src/api/routers/health.py:17)
    - pose.router (v1/src/api/routers/pose.py:24)
    - stream.router (v1/src/api/routers/stream.py:25)
    ↓
Dependency Injection (v1/src/api/dependencies.py)
    ↓
Service Layer (v1/src/services/)
    - pose_service.py:PoseService
    - stream_service.py:StreamService
    - hardware_service.py:HardwareService
```

### 4.2 WebSocket 处理流程

```
WebSocket Connection
    ↓
v1/src/api/routers/stream.py:websocket_pose_stream (line 68)
    ↓
ConnectionManager.connect() (v1/src/api/websocket/connection_manager.py:125)
    ↓
Message Loop:
    - handle_websocket_message() (stream.py:230)
    - ping/pong, update_config, get_status
    ↓
PoseStreamHandler._stream_loop() (v1/src/api/websocket/pose_stream.py:80)
    ↓
ConnectionManager.broadcast() (connection_manager.py:230)
```

### 4.3 健康检查流程

```
GET /health/health
    ↓
health.py:health_check() (line 55)
    ↓
从 request.app.state 获取服务:
    - hardware_service (line 60)
    - pose_service (line 61)
    - stream_service (line 62)
    ↓
并行健康检查:
    - hardware_service.health_check()
    - pose_service.health_check()
    - stream_service.health_check()
    ↓
聚合状态并返回 SystemHealth
```

### 4.4 关键文件索引

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `v1/src/api/routers/__init__.py` | 7 | 路由包导出 |
| `v1/src/api/routers/health.py` | 421 | 健康检查端点 |
| `v1/src/api/routers/pose.py` | 420 | 姿态估计端点 |
| `v1/src/api/routers/stream.py` | 465 | 流管理/WebSocket 端点 |
| `v1/src/api/dependencies.py` | 467 | 依赖注入定义 |
| `v1/src/api/main.py` | 430 | FastAPI 应用主入口 |
| `v1/src/api/websocket/connection_manager.py` | 461 | WebSocket 连接管理 |
| `v1/src/api/websocket/pose_stream.py` | 384 | 姿态流处理器 |
| `v1/src/api/middleware/auth.py` | 303 | JWT 认证中间件 |
| `v1/src/api/middleware/rate_limit.py` | 325 | 限流中间件 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
v1/src/api/routers/
    ├── health.py
    │   ├── src.api.dependencies:get_current_user
    │   └── src.config.settings:get_settings
    ├── pose.py
    │   ├── src.api.dependencies:get_pose_service, get_hardware_service, require_auth
    │   ├── src.services.pose_service:PoseService
    │   └── src.services.hardware_service:HardwareService
    └── stream.py
        ├── src.api.dependencies:get_stream_service, get_pose_service, require_auth
        ├── src.api.websocket.connection_manager:connection_manager
        ├── src.services.stream_service:StreamService
        └── src.services.pose_service:PoseService
```

### 5.2 服务层交互

| 服务 | 文件路径 | 核心方法 | 用途 |
|------|----------|----------|------|
| PoseService | `v1/src/services/pose_service.py` | `estimate_poses()`, `get_zone_occupancy()`, `health_check()` | 姿态估计业务逻辑 |
| StreamService | `v1/src/services/stream_service.py` | `start()`, `stop()`, `get_status()`, `health_check()` | 流服务管理 |
| HardwareService | `v1/src/services/hardware_service.py` | `health_check()`, `is_ready()` | 硬件接口状态 |

### 5.3 配置依赖

| 配置 | 文件路径 | 用途 |
|------|----------|------|
| Settings | `v1/src/config/settings.py` | 应用配置（API 前缀、认证开关等） |
| DomainConfig | `v1/src/config/domains.py` | 领域配置（区域、路由器、模型） |

### 5.4 第三方依赖

```python
# FastAPI 核心
from fastapi import APIRouter, Depends, HTTPException, WebSocket, BackgroundTasks
from fastapi.responses import JSONResponse
from pydantic import BaseModel, Field

# 认证
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import JWTError, jwt

# 系统监控
import psutil

# 异步
import asyncio
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: JWT 认证未完整实现

**位置**: `v1/src/api/dependencies.py:82-109`

**问题代码**:
```python
async def get_current_user(...):
    if settings.is_development:
        logger.warning("...JWT validation is not configured...")
        raise HTTPException(status_code=401, detail="JWT authentication is not configured...")
```

**风险**: 开发模式下所有带认证的请求都会失败，没有 mock 用户机制。

**建议**: 添加开发模式下的 mock 用户支持（可选开启）。

#### 风险 2: WebSocket 认证绕过

**位置**: `v1/src/api/routers/stream.py:84-93`

**问题**: WebSocket 认证仅检查 token 是否存在，没有完整 JWT 验证逻辑。

**建议**: 实现完整的 WebSocket Token 验证流程。

#### 风险 3: 内存中的限流存储

**位置**: `v1/src/api/middleware/rate_limit.py:28`

**问题**: 限流数据存储在进程内存中，多实例部署时不共享。

**建议**: 生产环境使用 Redis 作为限流存储后端。

#### 风险 4: 历史数据查询无持久化

**位置**: `v1/src/services/pose_service.py:644-668`

**问题**: 生产模式下历史数据查询返回空结果，没有持久化实现。

**建议**: 集成数据库持久化层。

### 6.2 边界情况

#### 边界 1: 大规模并发连接

**场景**: 1000+ WebSocket 客户端同时连接

**潜在问题**:
- `ConnectionManager.connections` 字典内存占用
- `broadcast()` 循环阻塞事件循环

**当前限制**: `DomainConfig.streaming.max_connections = 100`

#### 边界 2: 大数据量历史查询

**场景**: 查询 7 天全量原始数据

**限制**:
- 时间范围硬限制：`timedelta(days=7)` (pose.py:255-260)
- 无分页机制，可能返回大量数据

#### 边界 3: CSI 数据处理延迟

**场景**: 高频率 CSI 数据流（1000Hz）

**潜在问题**:
- `pose_stream.py:_stream_loop()` 固定 30fps，可能丢失数据
- 无背压机制

### 6.3 改进建议

#### 建议 1: 添加 API 版本控制

```python
# 当前
app.include_router(pose.router, prefix="/api/v1/pose")

# 建议：支持多版本
app.include_router(pose_v1.router, prefix="/api/v1/pose")
app.include_router(pose_v2.router, prefix="/api/v2/pose")
```

#### 建议 2: 实现请求 ID 追踪

```python
@app.middleware("http")
async def add_request_id(request: Request, call_next):
    request_id = str(uuid.uuid4())
    request.state.request_id = request_id
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    return response
```

#### 建议 3: 添加响应缓存

```python
from fastapi_cache import FastAPICache
from fastapi_cache.decorator import cache

@router.get("/current")
@cache(expire=1)  # 1秒缓存
async def get_current_pose_estimation(...):
    ...
```

#### 建议 4: WebSocket 连接池优化

```python
# 当前：同步广播
for client_id in matching_clients:
    await self.send_to_client(client_id, data)

# 建议：并发广播
await asyncio.gather(*[
    self.send_to_client(client_id, data)
    for client_id in matching_clients
], return_exceptions=True)
```

#### 建议 5: 添加 OpenAPI 安全方案

```python
# 在 main.py 中添加
app = FastAPI(
    ...
    openapi_tags=[...],
    openapi_security=[{"bearerAuth": []}]
)

app.openapi_schema = {
    "components": {
        "securitySchemes": {
            "bearerAuth": {
                "type": "http",
                "scheme": "bearer",
                "bearerFormat": "JWT"
            }
        }
    }
}
```

### 6.4 测试覆盖建议

当前测试文件: `v1/tests/integration/test_api_endpoints.py` (338 行)

**建议补充**:
1. WebSocket 连接测试
2. 限流中间件测试
3. 认证中间件测试
4. 并发连接压力测试
5. 错误恢复测试

---

## 附录 A: 路由端点汇总

### Health Router (`/health`)

| 端点 | 方法 | 响应模型 | 认证 |
|------|------|----------|------|
| `/health` | GET | SystemHealth | 公开 |
| `/ready` | GET | ReadinessCheck | 公开 |
| `/live` | GET | Dict | 公开 |
| `/metrics` | GET | Dict | 可选 |
| `/version` | GET | Dict | 公开 |

### Pose Router (`/api/v1/pose`)

| 端点 | 方法 | 响应模型 | 认证 |
|------|------|----------|------|
| `/current` | GET | PoseEstimationResponse | 可选 |
| `/analyze` | POST | PoseEstimationResponse | 必需 |
| `/zones/{zone_id}/occupancy` | GET | Dict | 可选 |
| `/zones/summary` | GET | Dict | 可选 |
| `/historical` | POST | Dict | 必需 |
| `/activities` | GET | Dict | 可选 |
| `/calibrate` | POST | Dict | 必需 |
| `/calibration/status` | GET | Dict | 必需 |
| `/stats` | GET | Dict | 可选 |

### Stream Router (`/api/v1/stream`)

| 端点 | 方法 | 类型 | 认证 |
|------|------|------|------|
| `/pose` | WebSocket | WS | Token |
| `/events` | WebSocket | WS | Token |
| `/status` | GET | HTTP | 公开 |
| `/start` | POST | HTTP | 必需 |
| `/stop` | POST | HTTP | 必需 |
| `/clients` | GET | HTTP | 必需 |
| `/clients/{client_id}` | DELETE | HTTP | 必需 |
| `/broadcast` | POST | HTTP | 必需 |
| `/metrics` | GET | HTTP | 公开 |

---

## 附录 B: 配置参数映射

| 配置项 | 默认值 | 用途 | 路由影响 |
|--------|--------|------|----------|
| `api_prefix` | `/api/v1` | API 前缀 | 所有路由 |
| `enable_authentication` | `True` | 认证开关 | 受保护端点 |
| `enable_rate_limiting` | `True` | 限流开关 | 所有端点 |
| `enable_websockets` | `True` | WebSocket 开关 | `/stream/*` |
| `pose_confidence_threshold` | `0.5` | 姿态置信度阈值 | `/pose/*` |
| `pose_max_persons` | `10` | 最大检测人数 | `/pose/*` |
| `stream_fps` | `30` | 流帧率 | WebSocket |
| `websocket_ping_interval` | `60` | WebSocket ping 间隔 | WebSocket |

---

*文档结束*
