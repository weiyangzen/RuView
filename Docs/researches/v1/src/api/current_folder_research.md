# WiFi-DensePose v1/src/api 深度研究文档

**研究范围**: `v1/src/api` 目录及其依赖上下文  
**研究执行器**: kimi (k2p5)  
**文档版本**: 1.0  
**最后更新**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/api` 是 WiFi-DensePose 系统的 **REST API 与 WebSocket 实时流服务层**，承担以下核心职责：

| 职责维度 | 具体描述 |
|---------|---------|
| **HTTP API 服务** | 提供基于 FastAPI 的 RESTful API，支持姿态估计查询、区域管理、历史数据检索 |
| **WebSocket 实时流** | 通过 WebSocket 协议向客户端推送实时姿态检测数据 |
| **服务编排入口** | 作为外部系统与内部服务层（Pose/Stream/Hardware Service）的统一交互入口 |
| **安全与限流** | 实现 JWT 认证、速率限制、CORS 等安全机制 |
| **健康监控** | 暴露健康检查、就绪性检查、系统指标等运维端点 |

### 1.2 应用场景

```
┌─────────────────────────────────────────────────────────────────┐
│                        外部客户端                                │
│  (Web Dashboard / Mobile App / 第三方系统)                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTP / WebSocket
┌───────────────────────────▼─────────────────────────────────────┐
│                    v1/src/api (本模块)                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Routers   │  │  Middleware │  │    WebSocket Handlers   │  │
│  │  (REST API) │  │(Auth/Rate)  │  │   (Real-time Stream)    │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
│         └─────────────────┴─────────────────────┘                │
│                              │                                   │
│                    Dependencies (依赖注入)                        │
│                              │                                   │
└──────────────────────────────┼───────────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Services 服务层                             │
│   PoseService / StreamService / HardwareService                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能模块 | 源文件 | 功能目的 | 访问控制 |
|---------|--------|---------|---------|
| **健康检查** | `routers/health.py` | 系统健康状态、就绪性、存活检查 | 公开 |
| **姿态估计 API** | `routers/pose.py` | 实时姿态检测、区域占用、历史数据 | 部分需认证 |
| **流管理 API** | `routers/stream.py` | WebSocket 流控制、客户端管理 | 部分需认证 |
| **JWT 认证** | `middleware/auth.py` | Bearer Token 验证、用户状态注入 | 全局中间件 |
| **速率限制** | `middleware/rate_limit.py` | 滑动窗口限流、分级配额 | 全局中间件 |
| **连接管理** | `websocket/connection_manager.py` | WebSocket 连接生命周期管理 | 内部 |
| **姿态流处理** | `websocket/pose_stream.py` | 实时姿态数据推送 | 内部 |
| **依赖注入** | `dependencies.py` | 服务实例、认证、分页、过滤 | 内部 |

### 2.2 端点清单

#### Health Router (`/health`)
| 端点 | 方法 | 描述 |
|-----|------|------|
| `/health` | GET | 综合健康检查，返回各组件状态 |
| `/ready` | GET | 就绪性检查，用于 K8s readinessProbe |
| `/live` | GET | 存活检查，用于 K8s livenessProbe |
| `/metrics` | GET | 系统指标（CPU/内存/磁盘/网络）|
| `/version` | GET | 应用版本信息 |

#### Pose Router (`/api/v1/pose`)
| 端点 | 方法 | 认证 | 描述 |
|-----|------|------|------|
| `/current` | GET | 可选 | 获取当前姿态估计 |
| `/analyze` | POST | 必需 | 触发姿态分析（支持后台任务）|
| `/zones/{zone_id}/occupancy` | GET | 可选 | 特定区域占用情况 |
| `/zones/summary` | GET | 可选 | 所有区域汇总 |
| `/historical` | POST | 必需 | 历史数据查询（最长7天）|
| `/activities` | GET | 可选 | 最近检测到的活动 |
| `/calibrate` | POST | 必需 | 启动系统校准（后台任务）|
| `/calibration/status` | GET | 必需 | 校准状态查询 |
| `/stats` | GET | 可选 | 姿态估计统计 |

#### Stream Router (`/api/v1/stream`)
| 端点 | 方法 | 认证 | 描述 |
|-----|------|------|------|
| `/pose` | WebSocket | 可选 | 实时姿态数据流 |
| `/events` | WebSocket | 可选 | 实时事件流 |
| `/status` | GET | 可选 | 流服务状态 |
| `/start` | POST | 必需 | 启动流服务 |
| `/stop` | POST | 必需 | 停止流服务 |
| `/clients` | GET | 必需 | 已连接客户端列表 |
| `/clients/{client_id}` | DELETE | 必需 | 断开指定客户端 |
| `/broadcast` | POST | 必需 | 向客户端广播消息 |
| `/metrics` | GET | 可选 | 流性能指标 |

---

## 3. 具体技术实现

### 3.1 核心数据结构与协议

#### 3.1.1 Pydantic 请求/响应模型

```python
# routers/pose.py - 姿态估计请求
class PoseEstimationRequest(BaseModel):
    zone_ids: Optional[List[str]] = None          # 指定区域，默认全部
    confidence_threshold: Optional[float] = None  # 置信度阈值 [0.0, 1.0]
    max_persons: Optional[int] = None             # 最大检测人数 [1, 50]
    include_keypoints: bool = True                # 包含关键点数据
    include_segmentation: bool = False            # 包含 DensePose 分割掩码

# 姿态估计响应
class PoseEstimationResponse(BaseModel):
    timestamp: datetime
    frame_id: str
    persons: List[PersonPose]                     # 检测到的人
    zone_summary: Dict[str, int]                  # 各区域人数
    processing_time_ms: float
    metadata: Dict[str, Any]

# 单人姿态数据
class PersonPose(BaseModel):
    person_id: str
    confidence: float
    bounding_box: Dict[str, float]                # {x, y, width, height}
    keypoints: Optional[List[Dict[str, Any]]]     # 17个关键点
    segmentation: Optional[Dict[str, Any]]        # DensePose 分割
    zone_id: Optional[str]
    activity: Optional[str]                       # 活动分类
    timestamp: datetime
```

#### 3.1.2 WebSocket 消息协议

```python
# 连接建立响应
{
    "type": "connection_established",
    "client_id": "uuid-string",
    "timestamp": "2026-04-05T05:00:00Z",
    "config": {
        "zone_ids": ["zone1", "zone2"],
        "min_confidence": 0.5,
        "max_fps": 30
    }
}

# 姿态数据推送
{
    "type": "pose_data",
    "timestamp": "2026-04-05T05:00:00Z",
    "zone_id": "zone1",
    "data": {
        "pose": {"persons": [...], "count": 2},
        "confidence": 0.85,
        "activity": "walking"
    },
    "metadata": {...}  # 可选
}

# 客户端消息类型
{"type": "ping"}                                   # 心跳
{"type": "update_config", "config": {...}}        # 更新配置
{"type": "get_status"}                            # 获取状态
```

### 3.2 关键流程

#### 3.2.1 应用生命周期管理 (`main.py`)

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    # 启动阶段
    logger.info("Starting WiFi-DensePose API...")
    await initialize_services(app)        # 初始化 Hardware/Pose/Stream Service
    await start_background_tasks(app)     # 启动后台任务
    yield
    # 关闭阶段
    logger.info("Shutting down WiFi-DensePose API...")
    await cleanup_services(app)           # 清理资源
```

服务初始化顺序：
1. `HardwareService.initialize()` - 初始化路由器接口
2. `PoseService.initialize()` - 加载模型（CSIProcessor, DensePoseHead）
3. `StreamService.initialize()` - 初始化流缓冲区
4. `PoseStreamHandler` - 创建流处理器实例
5. `connection_manager.start()` - 启动 WebSocket 清理任务

#### 3.2.2 依赖注入机制 (`dependencies.py`)

```python
# 服务单例（带 LRU 缓存）
@lru_cache()
def get_pose_service() -> PoseService:
    return PoseService(settings=get_settings(), domain_config=get_domain_config())

# 认证依赖链
get_current_user -> get_current_active_user -> get_admin_user

# 权限检查工厂
def require_permission(permission: str):
    async def check_permission(current_user: Dict = Depends(get_current_active_user)):
        if permission not in current_user.get("permissions", []):
            raise HTTPException(status_code=403, detail=f"Permission '{permission}' required")
        return current_user
    return check_permission

# 区域/路由器访问验证
async def validate_zone_access(zone_id: str, current_user: Optional[Dict] = Depends(get_current_user)) -> str:
    domain_config = get_domain_config()
    zone = domain_config.get_zone(zone_id)
    if not zone:
        raise HTTPException(status_code=404, detail=f"Zone '{zone_id}' not found")
    # 检查用户权限...
    return zone_id
```

#### 3.2.3 JWT 认证中间件流程 (`middleware/auth.py`)

```
请求进入
    │
    ▼
检查是否为公开路径 (public_paths)
    │
    ├── 是 → 跳过认证，继续处理
    │
    └── 否 → 提取 Token
                │
                ├── 无 Token + 受保护路径 → 返回 401
                │
                └── 有 Token → 验证 JWT
                                    │
                                    ├── 验证失败 + 受保护路径 → 返回 401
                                    │
                                    └── 验证成功 → 注入 request.state.user
                                                    添加响应头 X-User-ID, X-Authenticated
```

Token 提取优先级：
1. `Authorization: Bearer <token>` Header
2. URL Query Parameter `?token=<token>`
3. Cookie `access_token`

#### 3.2.4 速率限制算法 (`middleware/rate_limit.py`)

采用**滑动窗口计数器**算法：

```python
def _check_limit(self, client_id: str, limit_type: str, max_requests: int, window: int, now: float) -> Dict:
    key = f"{client_id}:{limit_type}"
    requests = self.request_counts[key]  # deque 存储时间戳
    
    # 移除窗口外的旧请求
    cutoff = now - window
    while requests and requests[0] <= cutoff:
        requests.popleft()
    
    # 检查是否超限
    if len(requests) >= max_requests:
        retry_after = int(requests[0] + window - now) + 1
        return {"allowed": False, "retry_after": retry_after, ...}
    
    return {"allowed": True, ...}
```

分级配额：
| 用户类型 | 请求配额 | 突发配额 |
|---------|---------|---------|
| anonymous | 100/小时 | 10 |
| authenticated | 1000/小时 | 50 |
| admin | 10000/小时 | 100 |

路径特定限制：
- `/api/v1/pose/current`: 60/分钟
- `/api/v1/pose/analyze`: 10/分钟
- `/api/v1/pose/calibrate`: 1/5分钟

#### 3.2.5 WebSocket 连接管理 (`websocket/connection_manager.py`)

```python
class ConnectionManager:
    def __init__(self):
        self.connections: Dict[str, WebSocketConnection] = {}           # client_id -> connection
        self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)  # stream_type -> client_ids
        self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)  # zone_id -> client_ids
    
    async def connect(self, websocket, stream_type, zone_ids=None, **config) -> str:
        client_id = str(uuid.uuid4())
        # 创建 WebSocketConnection 对象
        # 存储到 connections
        # 按类型和区域索引
        return client_id
    
    async def broadcast(self, data, stream_type=None, zone_ids=None, **filters) -> int:
        # 获取匹配的客户端
        matching_clients = self._get_matching_clients(stream_type, zone_ids, **filters)
        # 发送数据，清理失败连接
        return sent_count
```

连接清理机制：
- 每分钟运行一次 `cleanup_inactive_connections()`
- 每2分钟发送一次 ping
- 5分钟无响应标记为 stale 并断开

#### 3.2.6 姿态数据流处理 (`websocket/pose_stream.py`)

```python
class PoseStreamHandler:
    async def _stream_loop(self):
        while self.is_streaming:
            # 获取当前姿态数据
            pose_data = await self.pose_service.get_current_pose_data()
            if pose_data:
                await self._process_and_broadcast_pose_data(pose_data)
            # 控制帧率
            await asyncio.sleep(1.0 / self.stream_config["fps"])
    
    async def _process_and_broadcast_pose_data(self, raw_pose_data: Dict[str, Any]):
        for zone_id, zone_data in raw_pose_data.items():
            pose_stream_data = PoseStreamData(...)
            if pose_stream_data.confidence >= self.stream_config["min_confidence"]:
                await self._broadcast_pose_data(pose_stream_data)
```

### 3.3 配置与初始化

#### 3.3.1 FastAPI 应用配置 (`main.py`)

```python
app = FastAPI(
    title=settings.app_name,                    # "WiFi-DensePose API"
    version=settings.version,                   # "1.0.0"
    description="WiFi-based human pose estimation...",
    docs_url=settings.docs_url if not settings.is_production else None,    # /docs
    redoc_url=settings.redoc_url if not settings.is_production else None,  # /redoc
    openapi_url=settings.openapi_url if not settings.is_production else None,
    lifespan=lifespan
)

# 中间件顺序（后添加的先执行）
app.add_middleware(RateLimitMiddleware)      # 最外层
app.add_middleware(AuthMiddleware)
app.add_middleware(CORSMiddleware)           # 最内层
```

#### 3.3.2 路由注册

```python
app.include_router(health.router, prefix="/health", tags=["Health"])
app.include_router(pose.router, prefix=f"{settings.api_prefix}/pose", tags=["Pose Estimation"])
app.include_router(stream.router, prefix=f"{settings.api_prefix}/stream", tags=["Streaming"])
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
v1/src/api/
├── __init__.py                      # 包初始化（空）
├── main.py                          # FastAPI 应用主入口 (430行)
├── dependencies.py                  # 依赖注入定义 (467行)
├── middleware/
│   ├── __init__.py                  # 导出 AuthMiddleware, RateLimitMiddleware
│   ├── auth.py                      # JWT 认证中间件 (303行)
│   └── rate_limit.py                # 速率限制中间件 (325行)
├── routers/
│   ├── __init__.py                  # 导出 pose, stream, health
│   ├── health.py                    # 健康检查端点 (421行)
│   ├── pose.py                      # 姿态估计端点 (420行)
│   └── stream.py                    # 流管理端点 (465行)
└── websocket/
    ├── __init__.py                  # 导出 ConnectionManager, PoseStreamHandler
    ├── connection_manager.py        # WebSocket 连接管理 (461行)
    └── pose_stream.py               # 姿态数据流处理 (384行)
```

### 4.2 关键代码引用

| 功能 | 文件 | 行号范围 | 关键函数/类 |
|-----|------|---------|------------|
| 应用创建 | `main.py` | 140-149 | `app = FastAPI(...)` |
| 生命周期 | `main.py` | 33-56 | `lifespan()` |
| 服务初始化 | `main.py` | 59-91 | `initialize_services()` |
| 异常处理 | `main.py` | 174-219 | `@app.exception_handler` |
| 服务依赖 | `dependencies.py` | 25-58 | `get_pose_service()`, `get_stream_service()`, `get_hardware_service()` |
| 认证依赖 | `dependencies.py` | 62-109 | `get_current_user()` |
| 权限检查 | `dependencies.py` | 147-169 | `require_permission()` |
| JWT 验证 | `middleware/auth.py` | 183-221 | `_verify_token()` |
| 限流检查 | `middleware/rate_limit.py` | 145-210 | `_check_rate_limits()`, `_check_limit()` |
| 健康检查 | `routers/health.py` | 55-188 | `health_check()` |
| 就绪检查 | `routers/health.py` | 191-247 | `readiness_check()` |
| 姿态估计 | `routers/pose.py` | 115-141 | `get_current_pose_estimation()` |
| 姿态分析 | `routers/pose.py` | 144-178 | `analyze_pose_data()` |
| 历史数据 | `routers/pose.py` | 239-289 | `get_historical_data()` |
| WebSocket 姿态流 | `routers/stream.py` | 68-153 | `websocket_pose_stream()` |
| WebSocket 事件流 | `routers/stream.py` | 155-227 | `websocket_events_stream()` |
| 连接注册 | `websocket/connection_manager.py` | 125-164 | `connect()` |
| 广播消息 | `websocket/connection_manager.py` | 230-264 | `broadcast()` |
| 流循环 | `websocket/pose_stream.py` | 80-110 | `_stream_loop()` |
| 数据处理 | `websocket/pose_stream.py` | 112-138 | `_process_and_broadcast_pose_data()` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
v1/src/api
    ├── src.config.settings          # Settings 配置类
    ├── src.config.domains           # DomainConfig 领域配置
    ├── src.services.pose_service    # PoseService 姿态服务
    ├── src.services.stream_service  # StreamService 流服务
    ├── src.services.hardware_service # HardwareService 硬件服务
    ├── src.core.csi_processor       # CSIProcessor CSI处理
    ├── src.core.phase_sanitizer     # PhaseSanitizer 相位处理
    ├── src.models.densepose_head    # DensePoseHead 模型
    └── src.models.modality_translation # ModalityTranslationNetwork
```

### 5.2 外部依赖（第三方库）

| 库 | 用途 | 关键使用位置 |
|---|------|------------|
| `fastapi` | Web 框架 | 全部路由文件 |
| `pydantic` | 数据验证 | 请求/响应模型定义 |
| `python-jose` | JWT 处理 | `middleware/auth.py` |
| `psutil` | 系统指标 | `routers/health.py` |
| `torch` | 模型推理 | 通过 PoseService 间接使用 |
| `numpy` | 数值计算 | 通过服务层间接使用 |

### 5.3 配置依赖

```python
# 关键配置项（来自 src.config.settings.Settings）
enable_authentication: bool = True          # 是否启用认证
enable_rate_limiting: bool = True           # 是否启用限流
enable_websockets: bool = True              # 是否启用 WebSocket
enable_real_time_processing: bool = True    # 是否启用实时处理
api_prefix: str = "/api/v1"                 # API 前缀
rate_limit_requests: int = 100              # 匿名用户限流
rate_limit_authenticated_requests: int = 1000  # 认证用户限流
secret_key: str                             # JWT 密钥
jwt_algorithm: str = "HS256"                # JWT 算法
```

### 5.4 服务层交互

```python
# PoseService 接口（API 层调用）
await pose_service.estimate_poses(zone_ids, confidence_threshold, max_persons, ...)
await pose_service.get_zone_occupancy(zone_id)
await pose_service.get_historical_data(start_time, end_time, zone_ids, ...)
await pose_service.start_calibration()
await pose_service.get_current_pose_data()  # WebSocket 流使用

# StreamService 接口
await stream_service.start()
await stream_service.stop()
await stream_service.get_status()
await stream_service.is_active()

# HardwareService 接口
await hardware_service.initialize()
await hardware_service.get_status()
await hardware_service.health_check()
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体描述 | 影响 | 缓解措施 |
|---------|---------|------|---------|
| **认证绕过** | JWT 验证依赖 `settings.secret_key`，若使用默认值易被破解 | 高 | 生产环境强制要求配置强密钥 |
| **内存泄漏** | `RateLimitMiddleware.request_counts` 使用内存存储，长期运行可能累积 | 中 | 已实现 `cleanup_old_data()`，但需定期调用 |
| **WebSocket 连接耗尽** | 无全局最大连接数限制，可能被 DoS 攻击 | 中 | 建议添加 `max_connections` 限制 |
| **历史数据查询超限** | 虽然限制了7天范围，但未限制返回记录数 | 中 | 建议添加 `max_records` 限制 |
| **Token 黑名单** | `TokenBlacklist` 使用内存存储，重启后失效 | 低 | 生产环境应使用 Redis 等持久化存储 |
| **并发校准** | 校准状态检查与启动非原子操作，可能并发启动多个校准 | 中 | 使用锁机制保护校准状态 |

### 6.2 边界条件

| 边界 | 当前处理 | 潜在问题 |
|-----|---------|---------|
| **最大 WebSocket 连接数** | 配置中 `max_connections: int = 100` 但未在 ConnectionManager 中强制执行 | 实际连接数可能超过配置 |
| **最大检测人数** | `pose_max_persons: int = 10` | 高密度场景可能不足 |
| **历史数据时间范围** | 限制7天 | 长期分析需要导出功能 |
| **CSI 缓冲区大小** | `csi_buffer_size: int = 1000` | 高频采样可能溢出 |
| **流缓冲区大小** | `stream_buffer_size: int = 100` | 高延迟客户端可能丢帧 |

### 6.3 改进建议

#### 高优先级

1. **添加 Redis 后端支持**
   ```python
   # 建议：将 RateLimitMiddleware 和 TokenBlacklist 改为 Redis 存储
   # 支持分布式部署和持久化
   ```

2. **WebSocket 连接数限制**
   ```python
   # connection_manager.py
   async def connect(self, ...):
       if len(self.connections) >= self.max_connections:
           raise HTTPException(status_code=503, detail="Max connections reached")
   ```

3. **API 响应缓存**
   ```python
   # 对 /current 等高频端点添加短周期缓存（如 100ms）
   # 减少重复计算压力
   ```

#### 中优先级

4. **请求 ID 追踪**
   ```python
   # 在中间件中添加 X-Request-ID，便于日志追踪
   request.state.request_id = str(uuid.uuid4())
   response.headers["X-Request-ID"] = request.state.request_id
   ```

5. **批量历史数据导出**
   ```python
   # 添加异步导出任务，支持大时间范围数据导出到文件
   @router.post("/historical/export")
   async def export_historical_data(...)
   ```

6. **WebSocket 消息压缩**
   ```python
   # 对大数据量姿态数据启用 per-message deflate
   # 减少带宽占用
   ```

#### 低优先级

7. **OpenAPI 文档优化**
   ```python
   # 为所有端点添加更详细的示例和描述
   # 添加错误响应示例
   ```

8. **指标暴露格式**
   ```python
   # /metrics 端点支持 Prometheus 格式
   # 便于监控系统集成
   ```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖范围 | 优先级 |
|---------|---------|--------|
| 单元测试 | `dependencies.py` 中的权限检查逻辑 | 高 |
| 单元测试 | `RateLimitMiddleware` 的滑动窗口算法 | 高 |
| 集成测试 | WebSocket 重连和断线恢复 | 高 |
| 集成测试 | 认证中间件的 Token 过期处理 | 中 |
| 性能测试 | 100+ 并发 WebSocket 连接 | 中 |
| 压力测试 | 持续高频率 API 调用下的限流行为 | 中 |

---

## 7. 附录

### 7.1 环境变量清单

| 变量名 | 默认值 | 说明 |
|-------|-------|------|
| `SECRET_KEY` | 无 | JWT 签名密钥（生产必需）|
| `JWT_ALGORITHM` | HS256 | JWT 算法 |
| `ENABLE_AUTHENTICATION` | true | 启用认证 |
| `ENABLE_RATE_LIMITING` | true | 启用限流 |
| `RATE_LIMIT_REQUESTS` | 100 | 匿名用户请求配额 |
| `RATE_LIMIT_AUTHENTICATED_REQUESTS` | 1000 | 认证用户请求配额 |
| `API_PREFIX` | /api/v1 | API 路径前缀 |
| `MOCK_POSE_DATA` | false | 使用模拟姿态数据 |
| `MOCK_HARDWARE` | false | 使用模拟硬件 |

### 7.2 相关文档

- 项目 README: `/home/sansha/Github/RuView/README.md`
- 技能文档: `/home/sansha/Github/RuView/.claude/skills/` (如需要)
- 测试文件: `v1/tests/integration/test_api_endpoints.py`
- 测试文件: `v1/tests/integration/test_websocket_streaming.py`

---

*文档结束*
