# v1/src/api 目录深度研究文档

**研究范围**: `v1/src/api` 及其依赖上下文  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 一、场景与职责

### 1.1 模块定位

`v1/src/api` 是 WiFi-DensePose 系统的 **REST API 与 WebSocket 实时流服务层**，基于 FastAPI 框架构建。该模块作为系统的统一对外接口层，负责：

1. **HTTP REST API 服务**: 提供姿态估计、区域监控、历史数据查询等端点
2. **WebSocket 实时流**: 支持姿态数据、系统事件的实时推送
3. **认证与授权**: JWT Token 验证、用户权限检查、区域/路由器访问控制
4. **限流与防护**: 基于滑动窗口算法的速率限制、安全防护头
5. **服务编排**: 协调 PoseService、StreamService、HardwareService 三大核心服务

### 1.2 典型使用场景

| 场景 | 描述 | 涉及组件 |
|------|------|----------|
| 实时姿态监控 | 客户端通过 WebSocket 订阅特定区域的姿态数据流 | `stream.py`, `pose_stream.py`, `connection_manager.py` |
| 姿态分析请求 | 用户触发一次性的姿态估计分析 | `pose.py`, `PoseService` |
| 系统健康检查 | 负载均衡器或监控探针检查服务状态 | `health.py`, 各 Service health_check |
| 历史数据查询 | 查询指定时间范围内的姿态检测记录 | `pose.py`, 历史数据接口 |
| 系统管理操作 | 管理员启动/停止流服务、断开客户端连接 | `stream.py`, `require_auth` |

---

## 二、功能点目的

### 2.1 核心功能模块

```
v1/src/api/
├── main.py                    # FastAPI 应用入口、生命周期管理
├── dependencies.py            # 依赖注入容器（服务实例、认证、分页等）
├── middleware/
│   ├── auth.py               # JWT 认证中间件
│   └── rate_limit.py         # 速率限制中间件（滑动窗口算法）
├── routers/
│   ├── health.py             # 健康检查、就绪检查、系统指标
│   ├── pose.py               # 姿态估计 API（当前/分析/历史/校准）
│   └── stream.py             # 流管理 API + WebSocket 端点
└── websocket/
    ├── connection_manager.py # WebSocket 连接管理（多索引、广播）
    └── pose_stream.py        # 姿态数据流处理器（30fps 循环）
```

### 2.2 各功能点详细说明

#### 2.2.1 认证与授权 (`middleware/auth.py`, `dependencies.py`)

**目的**: 保护敏感端点，实现基于角色的访问控制

**功能特性**:
- **JWT Token 验证**: 从 Header/Query/Cookie 提取 Token，使用 `python-jose` 库验证
- **公开路径白名单**: `/health`, `/docs`, `/api/v1/pose/current` 等允许匿名访问
- **受保护路径**: `/api/v1/pose/analyze`, `/api/v1/stream/start` 等需要认证
- **用户角色**: 普通用户、管理员（拥有所有权限）
- **区域/路由器级权限**: 用户只能访问被授权的区域或路由器

**关键类/函数**:
```python
# middleware/auth.py
AuthMiddleware.dispatch()          # 主入口，处理所有请求
AuthMiddleware._verify_token()     # JWT 验证逻辑
AuthMiddleware._is_public_path()   # 公开路径判断
AuthMiddleware._is_protected_path() # 受保护路径判断

# dependencies.py
get_current_user()                 # 获取当前用户（可选认证）
get_current_active_user()          # 获取活跃用户（强制认证）
get_admin_user()                   # 获取管理员用户
validate_zone_access()             # 区域访问验证
validate_router_access()           # 路由器访问验证
require_permission()               # 权限检查工厂函数
```

#### 2.2.2 速率限制 (`middleware/rate_limit.py`)

**目的**: 防止 API 滥用，保护后端服务

**算法**: 滑动窗口计数器（Sliding Window Counter）

**限流策略**:
| 用户类型 | 请求配额 | 突发容量 |
|----------|----------|----------|
| 匿名用户 | 100/小时 | 10 |
| 认证用户 | 1000/小时 | 50 |
| 管理员 | 10000/小时 | 100 |

**路径特定限制**:
- `/api/v1/pose/current`: 60/分钟（1秒1次）
- `/api/v1/pose/analyze`: 10/分钟
- `/api/v1/pose/calibrate`: 1/5分钟
- `/api/v1/stream/start`, `/stop`: 5/分钟

**关键实现**:
```python
RateLimitMiddleware._check_limit()      # 滑动窗口检查
RateLimitMiddleware._record_request()   # 记录请求时间戳
RateLimitMiddleware._block_client()     # 临时封禁（5分钟）
RateLimitMiddleware.cleanup_old_data()  # 定期清理过期数据
```

#### 2.2.3 姿态估计 API (`routers/pose.py`)

**目的**: 提供姿态检测相关的 REST 接口

**端点列表**:

| 方法 | 路径 | 认证 | 功能 |
|------|------|------|------|
| GET | `/current` | 可选 | 获取当前姿态估计 |
| POST | `/analyze` | 必需 | 触发自定义参数的姿态分析 |
| GET | `/zones/{zone_id}/occupancy` | 可选 | 获取特定区域 occupancy |
| GET | `/zones/summary` | 可选 | 获取所有区域汇总 |
| POST | `/historical` | 必需 | 查询历史数据（最长7天） |
| GET | `/activities` | 可选 | 获取最近检测到的活动 |
| POST | `/calibrate` | 必需 | 启动系统校准（5分钟） |
| GET | `/calibration/status` | 必需 | 获取校准状态 |
| GET | `/stats` | 可选 | 获取姿态统计信息 |

**请求/响应模型**:
```python
PoseEstimationRequest:      # zone_ids, confidence_threshold, max_persons, include_keypoints, include_segmentation
PersonPose:                 # person_id, confidence, bounding_box, keypoints, activity, timestamp
PoseEstimationResponse:     # timestamp, frame_id, persons[], zone_summary, processing_time_ms
HistoricalDataRequest:      # start_time, end_time, zone_ids, aggregation_interval, include_raw_data
```

#### 2.2.4 流管理 API (`routers/stream.py`)

**目的**: 管理 WebSocket 流服务，提供实时数据推送

**HTTP 端点**:

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/status` | 获取流服务状态 |
| POST | `/start` | 启动流服务 |
| POST | `/stop` | 停止流服务 |
| GET | `/clients` | 获取已连接客户端列表 |
| DELETE | `/clients/{client_id}` | 断开指定客户端 |
| POST | `/broadcast` | 向客户端广播消息 |
| GET | `/metrics` | 获取流性能指标 |

**WebSocket 端点**:

| 路径 | 功能 |
|------|------|
| `/ws/pose` | 实时姿态数据流（支持 zone_ids, min_confidence, max_fps 参数） |
| `/ws/events` | 系统事件流（支持 event_types, zone_ids 参数） |

**WebSocket 消息协议**:
```json
// 客户端 -> 服务器
{"type": "ping"}
{"type": "update_config", "config": {"min_confidence": 0.8}}
{"type": "get_status"}

// 服务器 -> 客户端
{"type": "pong", "timestamp": "2026-04-05T05:00:00Z"}
{"type": "pose_data", "zone_id": "zone1", "data": {...}}
{"type": "system_event", "event_type": "calibration_complete"}
```

#### 2.2.5 健康检查 (`routers/health.py`)

**目的**: 提供 Kubernetes/Docker 友好的健康探针

**端点**:

| 路径 | 用途 | 响应内容 |
|------|------|----------|
| `/health` | 综合健康检查 | 各组件状态、系统指标（CPU/内存/磁盘/网络） |
| `/ready` | 就绪检查 | ready 布尔值、各服务就绪状态 |
| `/live` | 存活检查 | 简单存活状态（负载均衡器用） |
| `/metrics` | 系统指标 | psutil 采集的详细指标 |
| `/version` | 版本信息 | 应用名称、版本、环境 |

**健康状态计算**:
- 检查 HardwareService、PoseService、StreamService 状态
- 任一服务不健康 → 整体状态 degraded/unhealthy
- 包含系统资源检查（内存 < 90%，磁盘 > 1GB 空闲）

#### 2.2.6 WebSocket 连接管理 (`websocket/connection_manager.py`)

**目的**: 高效管理大量并发 WebSocket 连接，支持精准广播

**核心数据结构**:
```python
connections: Dict[str, WebSocketConnection]           # client_id -> 连接对象
connections_by_type: Dict[str, Set[str]]              # stream_type -> client_ids
connections_by_zone: Dict[str, Set[str]]              # zone_id -> client_ids
```

**功能特性**:
- **多索引管理**: 按类型、区域索引，加速广播过滤
- **自动清理**: 每 60 秒清理不活跃连接（5 分钟无 ping）
- **心跳检测**: 每 2 分钟发送 ping 消息
- **连接统计**: 实时统计连接数、消息发送量、错误率

**关键方法**:
```python
ConnectionManager.connect()           # 注册新连接，返回 client_id (UUID)
ConnectionManager.disconnect()        # 断开连接，清理索引
ConnectionManager.broadcast()         # 按类型/区域过滤广播
ConnectionManager.send_to_client()    # 单播消息
ConnectionManager.get_matching_clients()  # 多维度过滤匹配客户端
```

#### 2.2.7 姿态流处理器 (`websocket/pose_stream.py`)

**目的**: 持续从 PoseService 获取姿态数据并广播给 WebSocket 客户端

**工作流程**:
```
start_streaming() 
  └─> _stream_loop() @ 30fps
       ├─> pose_service.get_current_pose_data()
       ├─> _process_and_broadcast_pose_data()
       │    └─> _broadcast_pose_data() per zone
       │         └─> connection_manager.broadcast()
       └─> asyncio.sleep(1/fps)
```

**配置参数**:
```python
stream_config = {
    "fps": 30,                    # 帧率（1-60 可调）
    "min_confidence": 0.5,        # 最低置信度过滤
    "include_metadata": True,     # 包含元数据
    "buffer_size": 100            # 缓冲区大小
}
```

**扩展功能**:
- 历史数据分块传输（避免客户端拥塞）
- 区域统计信息推送
- 系统事件广播（校准完成等）

---

## 三、具体技术实现

### 3.1 依赖注入系统 (`dependencies.py`)

使用 FastAPI 的依赖注入系统实现服务解耦：

```python
# 服务单例（@lru_cache 缓存）
@lru_cache()
def get_pose_service() -> PoseService:
    return PoseService(settings=get_settings(), domain_config=get_domain_config())

# 路由中使用依赖
@router.get("/current")
async def get_current_pose(
    pose_service: PoseService = Depends(get_pose_service),
    current_user: Optional[Dict] = Depends(get_current_user)
):
    ...
```

**依赖类型**:
1. **服务依赖**: `get_pose_service`, `get_stream_service`, `get_hardware_service`
2. **认证依赖**: `get_current_user`, `get_current_active_user`, `get_admin_user`
3. **验证依赖**: `validate_zone_access`, `validate_router_access`
4. **工具依赖**: `get_pagination_params`, `get_query_filters`

### 3.2 应用生命周期 (`main.py`)

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # 启动阶段
    await initialize_services(app)      # 初始化三大服务
    await start_background_tasks(app)   # 启动后台任务（含流推送）
    yield
    # 关闭阶段
    await cleanup_services(app)         # 优雅关闭

app = FastAPI(lifespan=lifespan)
```

**启动顺序**:
1. HardwareService.initialize() → 连接路由器
2. PoseService.initialize() → 加载模型（或 mock）
3. StreamService.initialize() → 准备缓冲
4. PoseStreamHandler.start_streaming() → 启动 30fps 循环（如果启用实时处理）

**关闭顺序**:
1. PoseStreamHandler.stop_streaming()
2. ConnectionManager.shutdown() → 断开所有 WebSocket
3. StreamService.shutdown()
4. PoseService.stop()
5. HardwareService.shutdown()

### 3.3 异常处理 (`main.py`)

统一异常处理机制：

```python
@app.exception_handler(StarletteHTTPException)
async def http_exception_handler(request: Request, exc: StarletteHTTPException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": {"code": exc.status_code, "message": exc.detail, "type": "http_error"}}
    )

@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    return JSONResponse(status_code=422, content={"error": {..."details": exc.errors()}})

@app.exception_handler(Exception)
async def general_exception_handler(request: Request, exc: Exception):
    logger.error(f"Unhandled exception: {exc}", exc_info=True)
    return JSONResponse(status_code=500, content={"error": {...}})
```

### 3.4 中间件栈

```python
# 顺序：越后添加越靠近应用
app.add_middleware(RateLimitMiddleware)      # 最外层
app.add_middleware(AuthMiddleware)
app.add_middleware(CORSMiddleware)           # FastAPI 内置
app.add_middleware(TrustedHostMiddleware)    # 生产环境

# 请求日志中间件（装饰器形式）
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = asyncio.get_event_loop().time()
    response = await call_next(request)
    process_time = asyncio.get_event_loop().time() - start_time
    logger.info(f"{request.method} {request.url.path} - Status: {response.status_code} - Time: {process_time:.3f}s")
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

### 3.5 配置集成

从 `src.config` 获取配置：

```python
from src.config.settings import get_settings
from src.config.domains import get_domain_config

settings = get_settings()           # Pydantic Settings，支持 env 文件
domain_config = get_domain_config() # 区域/路由器/模型配置
```

**关键配置项**:
```python
# 功能开关
enable_authentication: bool = True
enable_rate_limiting: bool = True
enable_websockets: bool = True
enable_real_time_processing: bool = True

# 限流设置
rate_limit_requests: int = 100
rate_limit_authenticated_requests: int = 1000
rate_limit_window: int = 3600

# 开发设置
mock_hardware: bool = False
mock_pose_data: bool = False
enable_test_endpoints: bool = False
```

---

## 四、关键代码路径与文件引用

### 4.1 请求处理流程

```
HTTP Request
    ↓
TrustedHostMiddleware (生产环境)
    ↓
CORSMiddleware
    ↓
AuthMiddleware
    ├─> _is_public_path() → 公开路径直接放行
    └─> _extract_token() → _verify_token() → request.state.user
    ↓
RateLimitMiddleware
    ├─> _get_client_id() → user_id 或 ip+ua_hash
    └─> _check_rate_limits() → 滑动窗口检查
    ↓
log_requests middleware
    ↓
Router Endpoint
    ↓
Dependencies (Depends)
    ├─> get_current_user() / require_auth
    ├─> get_pose_service() (lru_cache 单例)
    └─> validate_zone_access()
    ↓
Service Method
    ↓
Response
```

### 4.2 WebSocket 连接流程

```
WebSocket Handshake
    ↓
websocket_pose_stream()
    ├─> websocket.accept()
    ├─> 检查 authentication token
    └─> connection_manager.connect() → 返回 client_id (UUID)
    ↓
发送 connection_established 消息
    ↓
while True:
    receive_text() → handle_websocket_message()
        ├─> ping → pong
        ├─> update_config → connection_manager.update_client_config()
        └─> get_status → 返回客户端状态
    ↓
WebSocketDisconnect → finally: connection_manager.disconnect(client_id)
```

### 4.3 姿态流推送流程

```
PoseStreamHandler.start_streaming()
    ↓
_stream_loop() @ 30fps
    ├─> pose_service.get_current_pose_data()
    │    └─> estimate_poses() → 按 zone 分组
    ├─> _process_and_broadcast_pose_data()
    │    └─> per zone: _broadcast_pose_data()
    │         └─> connection_manager.broadcast(
    │               stream_type="pose", zone_ids=[zone_id])
    └─> asyncio.sleep(1/30)
```

### 4.4 关键文件引用矩阵

| 当前文件 | 依赖文件 | 依赖类型 |
|----------|----------|----------|
| `main.py` | `src.config.settings`, `src.config.domains` | 配置 |
| `main.py` | `src.api.routers.pose`, `stream`, `health` | 路由注册 |
| `main.py` | `src.api.middleware.auth`, `rate_limit` | 中间件 |
| `main.py` | `src.api.dependencies` | 服务初始化 |
| `main.py` | `src.api.websocket.connection_manager`, `pose_stream` | WebSocket |
| `dependencies.py` | `src.services.pose_service`, `stream_service`, `hardware_service` | 服务层 |
| `dependencies.py` | `src.config.settings`, `domains` | 配置 |
| `middleware/auth.py` | `src.config.settings` | 配置 |
| `middleware/rate_limit.py` | `src.config.settings` | 配置 |
| `routers/pose.py` | `src.api.dependencies` | 依赖注入 |
| `routers/pose.py` | `src.services.pose_service` | 业务服务 |
| `routers/stream.py` | `src.api.websocket.connection_manager` | WebSocket |
| `routers/stream.py` | `src.services.stream_service` | 业务服务 |
| `websocket/pose_stream.py` | `src.services.pose_service`, `stream_service` | 业务服务 |
| `websocket/connection_manager.py` | 无外部 src 依赖 | 独立模块 |

---

## 五、依赖与外部交互

### 5.1 内部依赖（v1/src/ 内）

```
v1/src/api/
    ├── config/           # 配置系统
    │   ├── settings.py   # Pydantic Settings（env 支持）
    │   └── domains.py    # 区域/路由器/模型配置
    ├── services/         # 业务服务层
    │   ├── pose_service.py      # 姿态估计服务
    │   ├── stream_service.py    # 流服务
    │   └── hardware_service.py  # 硬件接口服务
    ├── core/             # 核心处理
    │   ├── csi_processor.py     # CSI 数据处理
    │   ├── phase_sanitizer.py   # 相位数据清洗
    │   └── router_interface.py  # 路由器接口
    ├── models/           # 神经网络模型
    │   ├── densepose_head.py    # DensePose 模型头
    │   └── modality_translation.py  # 模态转换网络
    └── testing/          # 测试数据生成（mock 模式用）
        ├── mock_csi_generator.py
        └── mock_pose_generator.py
```

### 5.2 外部依赖（第三方库）

| 库 | 用途 | 关键使用位置 |
|----|------|--------------|
| `fastapi` | Web 框架 | 全模块 |
| `uvicorn` | ASGI 服务器 | `main.py` 直接运行 |
| `pydantic` | 数据验证/Settings | `dependencies.py`, routers |
| `python-jose` | JWT 编解码 | `middleware/auth.py` |
| `psutil` | 系统指标采集 | `routers/health.py` |
| `numpy` | 数值计算 | `websocket/pose_stream.py` (数据格式化) |
| `torch` | 模型推理 | 通过 PoseService 间接使用 |

### 5.3 服务间交互

```
┌─────────────────────────────────────────────────────────────┐
│                         API Layer                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   routers   │  │  middleware │  │  websocket handlers │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
│         └─────────────────┴────────────────────┘            │
│                           │                                  │
│                    dependencies.py                          │
│                           │                                  │
└───────────────────────────┼──────────────────────────────────┘
                            │ 依赖注入
┌───────────────────────────┼──────────────────────────────────┐
│                      Service Layer                           │
│  ┌──────────────┐  ┌─────────────┐  ┌──────────────────┐    │
│  │ PoseService  │  │StreamService│  │ HardwareService  │    │
│  └──────┬───────┘  └──────┬──────┘  └────────┬─────────┘    │
└─────────┼─────────────────┼──────────────────┼──────────────┘
          │                 │                  │
          ▼                 ▼                  ▼
    ┌──────────┐      ┌──────────┐      ┌──────────────┐
    │  models  │      │  buffers │      │router_interface
    │(PyTorch) │      │(deque)   │      │(SSH/CSI)     │
    └──────────┘      └──────────┘      └──────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证系统未完全实现

**风险位置**: `dependencies.py:get_current_user()` (lines 82-109)

**问题描述**:
```python
# 当前实现：开发模式直接拒绝，生产模式提示未配置
if settings.is_development:
    raise HTTPException(... "JWT authentication is not configured ...")
# In production, implement proper JWT validation
raise HTTPException(... "JWT authentication is not configured ...")
```

**影响**: 认证功能实际上不可用，任何需要 `require_auth` 的端点都会返回 401。

**缓解措施**: 
- 开发环境设置 `enable_authentication=False`
- 生产环境必须实现完整的 JWT 验证逻辑

#### 6.1.2 内存存储的限流器

**风险位置**: `middleware/rate_limit.py`

**问题描述**: 速率限制数据存储在进程内存中：
```python
self.request_counts = defaultdict(lambda: deque())  # 内存存储
self.blocked_clients = {}                           # 内存存储
```

**影响**: 
- 多 worker 部署时，限流状态不共享
- 进程重启后限流状态丢失
- 高并发下内存持续增长（虽然有 cleanup）

**缓解措施**:
- 生产环境应使用 Redis 等外部存储
- 定期调用 `cleanup_old_data()`

#### 6.1.3 WebSocket 连接数无硬限制

**风险位置**: `websocket/connection_manager.py:connect()`

**问题描述**: 没有最大连接数限制，可能耗尽文件描述符。

**建议**: 添加连接数上限检查：
```python
MAX_CONNECTIONS = 1000  # 可配置
if len(self.connections) >= MAX_CONNECTIONS:
    raise HTTPException(status_code=503, detail="Connection limit reached")
```

#### 6.1.4 CSI 真实数据采集未实现

**风险位置**: `src/core/router_interface.py:_collect_real_csi_data()`

**问题描述**:
```python
async def _collect_real_csi_data(self) -> Optional[np.ndarray]:
    raise RuntimeError("Real CSI data collection ... requires hardware setup ...")
```

**影响**: 生产环境必须配置 `mock_mode=True` 才能运行，无法获取真实 CSI 数据。

### 6.2 边界条件

| 边界 | 当前行为 | 注意事项 |
|------|----------|----------|
| 历史查询最大范围 | 7 天（硬编码） | `pose.py:256` timedelta(days=7) |
| 分页最大 size | 100（硬编码） | `dependencies.py:335` max_size=100 |
| WebSocket FPS | 1-60（可配置） | 默认 30，过高会增加 CPU 负载 |
| 校准时长 | 5 分钟（固定） | `pose_service.py:710` await asyncio.sleep(5) |
| 连接清理阈值 | 5 分钟无 ping | `connection_manager.py:394` stale_threshold |
| 限流封禁时长 | 5 分钟 | `rate_limit.py:100` duration=300 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现完整 JWT 验证**
   - 集成身份提供商或实现本地用户数据库
   - 添加 Token 刷新机制
   - 实现安全的密码哈希存储

2. **添加 Redis 支持**
   - 限流状态持久化
   - WebSocket 连接跨进程共享（支持多 worker）
   - 会话状态存储

3. **WebSocket 连接限制**
   - 添加最大连接数配置
   - 实现连接数监控告警
   - 添加 IP 级连接数限制

#### 6.3.2 中优先级

4. **API 文档增强**
   - 添加更多使用示例
   - 完善错误码说明
   - 添加 WebSocket 协议详细文档

5. **性能优化**
   - PoseStreamHandler 使用批量广播减少锁竞争
   - 添加请求/响应压缩（gzip）
   - 实现 API 响应缓存（Redis/Memcached）

6. **监控增强**
   - 添加 Prometheus 指标导出
   - 实现分布式链路追踪（OpenTelemetry）
   - 添加业务指标（检测成功率、延迟分布）

#### 6.3.3 低优先级

7. **代码结构优化**
   - 将 `dependencies.py` 拆分为多个文件（auth_deps.py, service_deps.py, query_deps.py）
   - 提取公共响应模型到单独模块
   - 添加更多类型注解

8. **测试覆盖**
   - 添加单元测试（当前主要是集成测试）
   - 添加性能基准测试
   - 添加混沌测试（模拟网络分区、服务故障）

---

## 七、附录

### 7.1 API 端点汇总

**健康检查** (`/health`):
- `GET /health` - 综合健康状态
- `GET /ready` - 就绪检查
- `GET /live` - 存活检查
- `GET /metrics` - 系统指标
- `GET /version` - 版本信息

**姿态估计** (`/api/v1/pose`):
- `GET /current` - 当前姿态
- `POST /analyze` - 分析姿态
- `GET /zones/{zone_id}/occupancy` - 区域 occupancy
- `GET /zones/summary` - 区域汇总
- `POST /historical` - 历史数据
- `GET /activities` - 最近活动
- `POST /calibrate` - 启动校准
- `GET /calibration/status` - 校准状态
- `GET /stats` - 统计信息

**流管理** (`/api/v1/stream`):
- `GET /status` - 流状态
- `POST /start` - 启动流
- `POST /stop` - 停止流
- `GET /clients` - 客户端列表
- `DELETE /clients/{client_id}` - 断开客户端
- `POST /broadcast` - 广播消息
- `GET /metrics` - 流指标

**WebSocket**:
- `WS /api/v1/stream/pose` - 姿态数据流
- `WS /api/v1/stream/events` - 事件流

**开发端点** (`/api/v1/dev`，仅开发环境）:
- `GET /config` - 查看配置
- `POST /reset` - 重置服务

### 7.2 配置文件关联

| 配置项 | 环境变量 | 默认值 | 影响模块 |
|--------|----------|--------|----------|
| `enable_authentication` | `ENABLE_AUTHENTICATION` | `true` | `auth.py`, `dependencies.py` |
| `enable_rate_limiting` | `ENABLE_RATE_LIMITING` | `true` | `rate_limit.py` |
| `rate_limit_requests` | `RATE_LIMIT_REQUESTS` | `100` | `rate_limit.py` |
| `secret_key` | `SECRET_KEY` | 必填 | `auth.py` |
| `mock_pose_data` | `MOCK_POSE_DATA` | `false` | `pose_service.py` |
| `enable_real_time_processing` | `ENABLE_REAL_TIME_PROCESSING` | `true` | `main.py`, `pose_stream.py` |

### 7.3 测试覆盖

测试文件位置: `v1/tests/`

| 测试文件 | 测试内容 |
|----------|----------|
| `integration/test_api_endpoints.py` | API 端点集成测试 |
| `integration/test_authentication.py` | 认证授权测试 |
| `integration/test_websocket_streaming.py` | WebSocket 流测试 |
| `integration/test_rate_limiting.py` | 速率限制测试 |
| `fixtures/api_client.py` | 测试客户端工具 |

---

**文档结束**
