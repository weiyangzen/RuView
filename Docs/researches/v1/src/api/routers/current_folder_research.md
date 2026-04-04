# v1/src/api/routers 深度研究文档

**研究范围**: `v1/src/api/routers/` 目录及其直接依赖上下文  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/api/routers/` 是 WiFi-DensePose API 的核心路由层，负责定义和实现所有 REST API 端点以及 WebSocket 实时流端点。该模块位于 FastAPI 应用架构的入口层，承接 HTTP/WebSocket 请求并将其分发至底层服务。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **HTTP API 路由** | 提供健康检查、姿态估计、区域管理、历史数据查询等 REST 端点 |
| **WebSocket 流** | 实现实时姿态数据流和事件流的 WebSocket 端点 |
| **请求验证** | 通过 Pydantic 模型进行请求/响应数据验证 |
| **依赖注入** | 集成 FastAPI Depends 机制，实现服务、认证、权限的依赖管理 |
| **错误处理** | 统一异常捕获和标准化错误响应 |

### 1.3 业务场景

- **健康监控**: 系统健康检查、就绪探针、存活探针（用于 K8s 部署）
- **姿态估计**: 基于 WiFi CSI 数据的实时人体姿态检测与分析
- **区域管理**: 多区域（Zone）的 occupancy 监控和统计
- **实时流**: WebSocket 低延迟姿态数据推送（30 FPS）
- **历史数据**: 7 天内历史姿态数据查询与分析

---

## 2. 功能点目的

### 2.1 路由模块总览

```
v1/src/api/routers/
├── __init__.py      # 路由包导出
├── health.py        # 健康检查端点 (6 endpoints)
├── pose.py          # 姿态估计端点 (10 endpoints)
└── stream.py        # 流管理端点 (8 endpoints + 2 WebSocket)
```

### 2.2 health.py - 健康检查路由

**文件路径**: `v1/src/api/routers/health.py` (421 行)

| 端点 | 方法 | 目的 | 认证 |
|------|------|------|------|
| `/health` | GET | 综合系统健康检查，返回各组件状态 | 可选 |
| `/ready` | GET | 就绪探针，检查服务是否可接受流量 | 可选 |
| `/live` | GET | 存活探针，简单存活确认 | 公开 |
| `/metrics` | GET | 系统指标（CPU/内存/磁盘/网络） | 可选 |
| `/version` | GET | 应用版本信息 | 公开 |

**核心数据结构**:
- `ComponentHealth`: 单个组件健康状态（name, status, message, last_check, uptime_seconds, metrics）
- `SystemHealth`: 整体系统健康（status, timestamp, uptime_seconds, components, system_metrics）
- `ReadinessCheck`: 就绪检查结果（ready, timestamp, checks, message）

### 2.3 pose.py - 姿态估计路由

**文件路径**: `v1/src/api/routers/pose.py` (420 行)

| 端点 | 方法 | 目的 | 认证 |
|------|------|------|------|
| `/current` | GET | 获取当前姿态估计结果 | 可选 |
| `/analyze` | POST | 触发自定义参数的姿态分析 | 必需 |
| `/zones/{zone_id}/occupancy` | GET | 特定区域 occupancy | 可选 |
| `/zones/summary` | GET | 所有区域汇总 | 可选 |
| `/historical` | POST | 历史数据查询（最多7天） | 必需 |
| `/activities` | GET | 最近检测到的活动 | 可选 |
| `/calibrate` | POST | 启动系统校准 | 必需 |
| `/calibration/status` | GET | 校准状态查询 | 必需 |
| `/stats` | GET | 姿态估计统计 | 可选 |

**核心数据结构**:
- `PoseEstimationRequest`: 请求参数（zone_ids, confidence_threshold, max_persons, include_keypoints, include_segmentation）
- `PersonPose`: 单人姿态数据（person_id, confidence, bounding_box, keypoints, segmentation, activity）
- `PoseEstimationResponse`: 响应结构（timestamp, frame_id, persons, zone_summary, processing_time_ms）
- `HistoricalDataRequest`: 历史查询（start_time, end_time, zone_ids, aggregation_interval, include_raw_data）

**关键业务规则**:
- 历史查询时间范围限制：最多 7 天 (`max_range = timedelta(days=7)`)
- 置信度阈值范围：0.0 - 1.0
- max_persons 范围：1 - 50
- 校准过程耗时约 5 分钟

### 2.4 stream.py - 流管理路由

**文件路径**: `v1/src/api/routers/stream.py` (465 行)

| 端点 | 方法 | 类型 | 目的 | 认证 |
|------|------|------|------|------|
| `/pose` | WebSocket | WS | 实时姿态数据流 | Token 查询参数 |
| `/events` | WebSocket | WS | 实时事件流 | Token 查询参数 |
| `/status` | GET | HTTP | 流服务状态 | 可选 |
| `/start` | POST | HTTP | 启动流服务 | 必需 |
| `/stop` | POST | HTTP | 停止流服务 | 必需 |
| `/clients` | GET | HTTP | 已连接客户端列表 | 必需 |
| `/clients/{client_id}` | DELETE | HTTP | 断开指定客户端 | 必需 |
| `/broadcast` | POST | HTTP | 广播消息到客户端 | 必需 |
| `/metrics` | GET | HTTP | 流性能指标 | 可选 |

**核心数据结构**:
- `StreamSubscriptionRequest`: 订阅配置（zone_ids, stream_types, min_confidence, max_fps, include_metadata）
- `StreamStatus`: 流状态（is_active, connected_clients, streams, uptime_seconds）

**WebSocket 消息协议**:
- 客户端 → 服务器: `{"type": "ping"}` / `{"type": "update_config", "config": {...}}` / `{"type": "get_status"}`
- 服务器 → 客户端: `{"type": "pong", "timestamp": "..."}` / `{"type": "pose_data", ...}` / `{"type": "system_event", ...}`

---

## 3. 具体技术实现

### 3.1 路由注册机制

**主应用注册** (`v1/src/api/main.py` 248-264):

```python
# Include routers
app.include_router(health.router, prefix="/health", tags=["Health"])
app.include_router(pose.router, prefix=f"{settings.api_prefix}/pose", tags=["Pose Estimation"])
app.include_router(stream.router, prefix=f"{settings.api_prefix}/stream", tags=["Streaming"])
```

**路由前缀规则**:
- Health: `/health`
- Pose: `/api/v1/pose`
- Stream: `/api/v1/stream`

### 3.2 依赖注入系统

**依赖定义** (`v1/src/api/dependencies.py`):

| 依赖函数 | 用途 | 缓存 |
|----------|------|------|
| `get_pose_service()` | 获取 PoseService 实例 | `@lru_cache()` |
| `get_stream_service()` | 获取 StreamService 实例 | `@lru_cache()` |
| `get_hardware_service()` | 获取 HardwareService 实例 | `@lru_cache()` |
| `get_current_user()` | 获取当前认证用户 | 无 |
| `require_auth()` | 强制认证依赖 | 无 |
| `validate_zone_access()` | 区域访问权限验证 | 无 |

**依赖使用示例** (pose.py):
```python
@router.get("/current", response_model=PoseEstimationResponse)
async def get_current_pose_estimation(
    request: PoseEstimationRequest = Depends(),
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Optional[Dict] = Depends(get_current_user)
):
```

### 3.3 WebSocket 连接管理

**连接管理器** (`v1/src/api/websocket/connection_manager.py`):

```python
class ConnectionManager:
    def __init__(self):
        self.connections: Dict[str, WebSocketConnection] = {}
        self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)
        self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)
```

**连接生命周期**:
1. 客户端连接 → `connection_manager.connect()` → 返回 client_id
2. 消息循环 → `handle_websocket_message()` 处理 ping/config 消息
3. 客户端断开 → `connection_manager.disconnect()` 清理资源

**广播机制**:
```python
await connection_manager.broadcast(
    data=broadcast_data,
    stream_type="pose",
    zone_ids=[pose_data.zone_id]
)
```

### 3.4 认证与授权流程

**认证中间件** (`v1/src/api/middleware/auth.py`):

```python
class AuthMiddleware(BaseHTTPMiddleware):
    # 公开路径（无需认证）
    public_paths = {"/", "/docs", "/health", "/ready", "/live", ...}
    
    # 受保护路径（必需认证）
    protected_paths = {
        "/api/v1/pose/analyze",
        "/api/v1/pose/calibrate",
        "/api/v1/stream/start",
        ...
    }
```

**JWT 验证流程**:
1. 从 Header/Cookie/Query 提取 token
2. `jwt.decode(token, secret_key, algorithms=[jwt_algorithm])`
3. 验证过期时间、用户权限
4. 将用户信息存入 `request.state.user`

### 3.5 限流实现

**限流中间件** (`v1/src/api/middleware/rate_limit.py`):

**限流策略**:
| 用户类型 | 请求限制 | 窗口 | Burst |
|----------|----------|------|-------|
| anonymous | 100 | 3600s | 10 |
| authenticated | 1000 | 3600s | 50 |
| admin | 10000 | 3600s | 100 |

**路径特定限制**:
- `/api/v1/pose/current`: 60 req/min
- `/api/v1/pose/analyze`: 10 req/min
- `/api/v1/pose/calibrate`: 1 req/5min

**滑动窗口算法**:
```python
def _check_limit(self, client_id, limit_type, max_requests, window, now):
    key = f"{client_id}:{limit_type}"
    requests = self.request_counts[key]
    
    # 移除窗口外请求
    cutoff = now - window
    while requests and requests[0] <= cutoff:
        requests.popleft()
    
    # 检查限制
    if len(requests) >= max_requests:
        return {"allowed": False, "retry_after": ...}
```

### 3.6 请求/响应验证

**Pydantic 模型验证** (pose.py):

```python
class PoseEstimationRequest(BaseModel):
    zone_ids: Optional[List[str]] = Field(default=None)
    confidence_threshold: Optional[float] = Field(default=None, ge=0.0, le=1.0)
    max_persons: Optional[int] = Field(default=None, ge=1, le=50)
    include_keypoints: bool = Field(default=True)
    include_segmentation: bool = Field(default=False)
```

**验证规则**:
- `confidence_threshold`: 0.0 - 1.0
- `max_persons`: 1 - 50
- `aggregation_interval`: 60 - 3600 秒

### 3.7 异常处理

**全局异常处理器** (main.py 174-219):

```python
@app.exception_handler(StarletteHTTPException)
async def http_exception_handler(request: Request, exc: StarletteHTTPException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": {"code": exc.status_code, "message": exc.detail, "type": "http_error"}}
    )

@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    return JSONResponse(
        status_code=422,
        content={"error": {"code": 422, "message": "Validation error", "details": exc.errors()}}
    )
```

---

## 4. 关键代码路径与文件引用

### 4.1 请求处理流程

```
HTTP Request
    ↓
RateLimitMiddleware (src/api/middleware/rate_limit.py:68)
    ↓
AuthMiddleware (src/api/middleware/rate_limit.py:50)
    ↓
Router Endpoint (src/api/routers/*.py)
    ↓
Dependency Injection (src/api/dependencies.py)
    ↓
Service Layer (src/services/*.py)
    ↓
Response (JSON/WebSocket)
```

### 4.2 WebSocket 流处理流程

```
WebSocket Connect
    ↓
stream.py:websocket_pose_stream (line 68)
    ↓
connection_manager.connect() (src/api/websocket/connection_manager.py:125)
    ↓
Message Loop (while True)
    ↓
handle_websocket_message() (stream.py:230)
    ↓
PoseStreamHandler._stream_loop() (src/api/websocket/pose_stream.py:80)
    ↓
pose_service.get_current_pose_data() (src/services/pose_service.py:783)
    ↓
connection_manager.broadcast() (connection_manager.py:230)
```

### 4.3 关键文件引用矩阵

| 路由文件 | 依赖文件 | 依赖类型 |
|----------|----------|----------|
| `routers/health.py` | `dependencies.py`, `config/settings.py` | 依赖注入、配置 |
| `routers/pose.py` | `dependencies.py`, `services/pose_service.py`, `services/hardware_service.py` | 服务调用 |
| `routers/stream.py` | `dependencies.py`, `websocket/connection_manager.py`, `websocket/pose_stream.py` | WebSocket |
| `main.py` | `routers/*`, `middleware/*`, `dependencies.py` | 应用组装 |

### 4.4 代码行数统计

| 文件 | 行数 | 核心功能 |
|------|------|----------|
| `routers/health.py` | 421 | 健康检查 5 端点 |
| `routers/pose.py` | 420 | 姿态估计 10 端点 |
| `routers/stream.py` | 465 | 流管理 8+2 端点 |
| `dependencies.py` | 467 | 依赖注入、认证 |
| `main.py` | 430 | 应用生命周期 |
| `middleware/auth.py` | 303 | JWT 认证 |
| `middleware/rate_limit.py` | 325 | 限流 |
| `websocket/connection_manager.py` | 461 | WebSocket 连接管理 |
| `websocket/pose_stream.py` | 384 | 姿态流处理 |

---

## 5. 依赖与外部交互

### 5.1 内部服务依赖

```
routers/
├── pose.py
│   ├── PoseService (src/services/pose_service.py)
│   └── HardwareService (src/services/hardware_service.py)
├── stream.py
│   ├── StreamService (src/services/stream_service.py)
│   ├── PoseService (src/services/pose_service.py)
│   └── ConnectionManager (src/api/websocket/connection_manager.py)
└── health.py
    ├── hardware_service (app.state)
    ├── pose_service (app.state)
    └── stream_service (app.state)
```

### 5.2 核心服务接口

**PoseService** 关键方法 (`src/services/pose_service.py`):
```python
async def estimate_poses(...) -> Dict[str, Any]
async def get_zone_occupancy(zone_id: str) -> Dict[str, Any]
async def get_historical_data(...) -> Dict[str, Any]
async def get_recent_activities(...) -> List[Dict]
async def start_calibration() -> str
async def health_check() -> Dict[str, Any]
async def get_current_pose_data() -> Dict[str, Any]  # WebSocket 使用
```

**StreamService** 关键方法 (`src/services/stream_service.py`):
```python
async def start()
async def stop()
async def get_status() -> Dict[str, Any]
async def health_check() -> Dict[str, Any]
async def is_active() -> bool
```

**HardwareService** 关键方法 (`src/services/hardware_service.py`):
```python
async def initialize()
async def health_check() -> Dict[str, Any]
async def get_status() -> Dict[str, Any]
```

### 5.3 配置依赖

**Settings** (`src/config/settings.py`):
```python
app_name: str
version: str
api_prefix: str = "/api/v1"
enable_authentication: bool
enable_rate_limiting: bool
enable_websockets: bool
enable_real_time_processing: bool
mock_pose_data: bool
mock_hardware: bool
```

### 5.4 第三方依赖

| 包 | 用途 |
|----|------|
| `fastapi` | Web 框架、路由、依赖注入 |
| `pydantic` | 数据模型、验证 |
| `python-jose` | JWT 认证 |
| `psutil` | 系统指标采集 |
| `numpy` | CSI 数据处理 |
| `torch` | 姿态估计模型推理 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 位置 | 说明 |
|------|----------|------|------|
| **JWT 未配置回退** | 高 | `dependencies.py:82-109` | 开发环境未配置 JWT 时直接拒绝请求，无 mock 用户机制 |
| **内存存储限制** | 中 | `middleware/rate_limit.py` | 限流数据存储在内存，多实例部署时不共享 |
| **WebSocket 无心跳** | 中 | `stream.py:124-144` | 长连接无自动心跳检测，依赖客户端 ping |
| **历史查询无分页** | 中 | `pose.py:239-289` | 历史数据查询返回全部数据，大数据量时可能 OOM |
| **校准无取消机制** | 低 | `pose.py:320-361` | 校准启动后无法中途取消 |

### 6.2 边界条件

**请求限制边界**:
- `max_persons`: 1-50（超出返回 422）
- `confidence_threshold`: 0.0-1.0（超出返回 422）
- 历史查询时间范围: 最多 7 天（超出返回 400）
- WebSocket FPS: 1-60（URL 参数验证）

**资源边界**:
- 内存检查: `< 90%` 视为就绪 (`health.py:403-410`)
- 磁盘检查: `> 1GB` 视为就绪 (`health.py:413-420`)
- WebSocket 连接数: 受 `domain_config.streaming.max_connections` 限制

**并发边界**:
- 校准过程: 单实例，并发请求返回 409 Conflict
- 流服务启动/停止: 无锁保护，并发操作可能产生竞态

### 6.3 改进建议

#### 6.3.1 高优先级

1. **JWT 开发模式优化**
   ```python
   # 建议: 开发环境提供明确的 mock 用户开关
   if settings.enable_authentication:
       if settings.is_development and settings.allow_mock_auth:
           return {"id": "dev-user", "is_admin": True}
   ```

2. **限流持久化**
   - 使用 Redis 替代内存存储，支持多实例共享
   - 添加限流数据定期持久化机制

3. **WebSocket 心跳优化**
   ```python
   # 建议: 服务器端主动心跳检测
   async def _heartbeat_loop(self):
       while self.is_active:
           await asyncio.sleep(30)
           await self.ping_clients()
   ```

#### 6.3.2 中优先级

4. **历史查询分页**
   ```python
   # 建议: 添加分页参数
   class HistoricalDataRequest(BaseModel):
       page: int = Field(default=1, ge=1)
       page_size: int = Field(default=100, ge=1, le=1000)
   ```

5. **校准取消机制**
   ```python
   @router.post("/calibrate/cancel")
   async def cancel_calibration(...):
       await pose_service.cancel_calibration()
   ```

6. **API 版本控制增强**
   - 当前仅支持 `/api/v1`，建议添加版本协商机制
   - 考虑 Header 版本声明: `Accept: application/vnd.api.v1+json`

#### 6.3.3 低优先级

7. **OpenAPI 文档优化**
   - 添加更多示例值
   - 完善错误响应 schema

8. **性能监控增强**
   - 添加端点级延迟 histogram
   - 集成 Prometheus metrics 端点

9. **测试覆盖**
   - 当前测试为 TDD 风格（`test_*_should_fail_initially`），需补充完整测试用例
   - 添加 WebSocket 集成测试

### 6.4 技术债务

| 位置 | 问题 | 建议 |
|------|------|------|
| `stream.py:280` | uptime 硬编码为 3600s | 从服务启动时间计算 |
| `health.py:226` | readiness 始终返回 ready=True | 实现真正的依赖检查 |
| `dependencies.py:420-438` | WebSocket token 验证未实现 | 完成 JWT 验证逻辑 |
| `middleware/auth.py:223-224` | 认证事件日志 TODO | 实现安全审计日志 |

---

## 7. 附录

### 7.1 端点汇总表

| 路由 | 端点 | 方法 | 认证 | 限流 |
|------|------|------|------|------|
| health | `/health` | GET | 可选 | 豁免 |
| health | `/ready` | GET | 可选 | 豁免 |
| health | `/live` | GET | 公开 | 豁免 |
| health | `/metrics` | GET | 可选 | 豁免 |
| health | `/version` | GET | 公开 | 豁免 |
| pose | `/current` | GET | 可选 | 60/min |
| pose | `/analyze` | POST | 必需 | 10/min |
| pose | `/zones/{id}/occupancy` | GET | 可选 | 默认 |
| pose | `/zones/summary` | GET | 可选 | 默认 |
| pose | `/historical` | POST | 必需 | 默认 |
| pose | `/activities` | GET | 可选 | 默认 |
| pose | `/calibrate` | POST | 必需 | 1/5min |
| pose | `/calibration/status` | GET | 必需 | 默认 |
| pose | `/stats` | GET | 可选 | 默认 |
| stream | `/pose` | WS | Token | N/A |
| stream | `/events` | WS | Token | N/A |
| stream | `/status` | GET | 可选 | 默认 |
| stream | `/start` | POST | 必需 | 5/min |
| stream | `/stop` | POST | 必需 | 5/min |
| stream | `/clients` | GET | 必需 | 默认 |
| stream | `/clients/{id}` | DELETE | 必需 | 默认 |
| stream | `/broadcast` | POST | 必需 | 默认 |
| stream | `/metrics` | GET | 可选 | 默认 |

### 7.2 状态码定义

| 状态码 | 使用场景 |
|--------|----------|
| 200 | 成功响应 |
| 401 | 认证失败/缺失 |
| 403 | 权限不足 |
| 404 | 资源不存在（Zone/Router/Client） |
| 409 | 冲突（校准进行中） |
| 422 | 请求验证失败 |
| 429 | 限流触发 |
| 500 | 内部服务器错误 |
| 503 | 服务不可用 |

---

*文档结束*
