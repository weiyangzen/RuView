# WiFi-DensePose API 模块深度研究文档

**研究范围**: `v1/src/api` 及其依赖上下文  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/api` 是 WiFi-DensePose 系统的 **REST API 与 WebSocket 实时数据网关层**，承担以下核心职责：

| 职责维度 | 具体说明 |
|---------|---------|
| **HTTP API 服务** | 提供姿态估计、区域监控、历史数据查询等 RESTful 接口 |
| **WebSocket 流服务** | 实时推送姿态数据、事件通知给订阅客户端 |
| **服务编排入口** | 作为外部系统与内部 PoseService/StreamService/HardwareService 的统一交互入口 |
| **安全控制** | JWT 认证、速率限制、区域/设备访问权限控制 |
| **健康监控** | 系统健康检查、就绪性探针、性能指标暴露 |

### 1.2 典型使用场景

```
场景1: 实时姿态监控
  前端/移动端 ←WebSocket→ /api/v1/stream/pose ←→ PoseStreamHandler → 实时CSI处理流水线

场景2: 姿态分析请求
  客户端 ←HTTP POST→ /api/v1/pose/analyze ←→ PoseService.estimate_poses() → DensePose模型推理

场景3: 系统健康监控
  负载均衡器/K8s ←HTTP GET→ /health/ready ←→ 各Service健康状态聚合

场景4: 区域 occupancy 查询
  楼宇管理系统 ←HTTP GET→ /api/v1/pose/zones/{zone_id}/occupancy ←→ 区域人数统计
```

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能模块 | 文件路径 | 核心目的 | 认证要求 |
|---------|---------|---------|---------|
| **应用生命周期管理** | `main.py` | FastAPI 应用初始化、服务启动/关闭编排 | 无 |
| **依赖注入系统** | `dependencies.py` | 服务实例缓存、认证依赖、权限校验、分页/过滤参数处理 | 部分 |
| **JWT 认证中间件** | `middleware/auth.py` | 请求级 JWT 验证、Token 黑名单、安全响应头 | 全局 |
| **速率限制中间件** | `middleware/rate_limit.py` | 滑动窗口限流、路径级限流策略、客户端封禁 | 全局 |
| **健康检查端点** | `routers/health.py` | 系统健康、就绪性、存活探针、系统指标 | 部分公开 |
| **姿态估计端点** | `routers/pose.py` | 实时姿态获取、区域 occupancy、历史数据、校准 | 部分需认证 |
| **流管理端点** | `routers/stream.py` | WebSocket 管理、流启停、客户端管理、广播 | 部分需认证 |
| **WebSocket 连接管理** | `websocket/connection_manager.py` | 连接生命周期、订阅过滤、消息广播、连接清理 | 需认证 |
| **姿态流处理器** | `websocket/pose_stream.py` | 实时姿态数据流循环、数据格式化、性能指标 | 内部 |

### 2.2 端点权限分级

```python
# 公开端点 (无需认证)
/                           # API 信息
/health/*                   # 健康检查系列
/api/v1/pose/current        # 当前姿态 (可配置)
/api/v1/pose/zones/*        # 区域数据 (可配置)
/api/v1/stream/status       # 流状态

# 需认证端点
/api/v1/pose/analyze        # 姿态分析
/api/v1/pose/calibrate      # 系统校准
/api/v1/pose/historical     # 历史数据
/api/v1/stream/start        # 启动流
/api/v1/stream/stop         # 停止流
/api/v1/stream/clients      # 客户端管理
/api/v1/stream/broadcast    # 消息广播
```

---

## 3. 具体技术实现

### 3.1 应用启动流程

```python
# v1/src/api/main.py - lifespan 上下文管理器

async def lifespan(app: FastAPI):
    # 1. 初始化服务 (按依赖顺序)
    await initialize_services(app)
        - HardwareService.initialize()      # 路由器连接
        - PoseService.initialize()          # CSI处理器、模型加载
        - StreamService.initialize()        # 流缓冲区初始化
        - PoseStreamHandler 实例化         # WebSocket流处理器
    
    # 2. 启动后台任务
    await start_background_tasks(app)
        - PoseService.start()               # 开始姿态处理
        - PoseStreamHandler.start_streaming()  # 启动30fps流循环
    
    yield  # 应用运行期
    
    # 3. 优雅关闭
    await cleanup_services(app)
        - PoseStreamHandler.shutdown()
        - ConnectionManager.shutdown()
        - StreamService.shutdown()
        - PoseService.stop()
        - HardwareService.shutdown()
```

### 3.2 依赖注入实现

```python
# v1/src/api/dependencies.py

# 服务单例缓存 (lru_cache 保证全局唯一实例)
@lru_cache()
def get_pose_service() -> PoseService:
    return PoseService(settings=get_settings(), domain_config=get_domain_config())

# 认证依赖链
get_current_user → get_current_active_user → get_admin_user
                ↓
        require_permission(permission: str)  # 权限工厂函数

# 区域/设备访问验证
validate_zone_access(zone_id) → 检查zone存在性、启用状态、用户权限
validate_router_access(router_id) → 检查router存在性、启用状态

# 分页与过滤
PaginationParams: page/size 校验、offset/limit 计算
QueryFilters: start_time/end_time/min_confidence/activity 校验
```

### 3.3 JWT 认证流程

```python
# v1/src/api/middleware/auth.py - AuthMiddleware

async def dispatch(self, request, call_next):
    # 1. 公开路径白名单检查
    if self._is_public_path(request.url.path):
        return await call_next(request)
    
    # 2. Token 提取 (优先级: Header > Query Param > Cookie)
    token = self._extract_token(request)
    
    # 3. Token 验证
    if token:
        user_data = await self._verify_token(token)  # JWT decode + 过期检查
        request.state.user = user_data
        request.state.authenticated = True
    
    # 4. 受保护路径权限检查
    if self._is_protected_path(request.url.path) and not request.state.authenticated:
        return JSONResponse(status_code=401, ...)
    
    # 5. 响应头注入认证状态
    response.headers["X-Authenticated"] = "true/false"
    response.headers["X-User-ID"] = user_id
```

### 3.4 速率限制算法

```python
# v1/src/api/middleware/rate_limit.py - 滑动窗口实现

class RateLimitMiddleware:
    def __init__(self):
        self.request_counts = defaultdict(lambda: deque())  # client_id → [timestamp, ...]
        self.blocked_clients = {}  # client_id → unblock_time
        
    def _check_limit(self, client_id, limit_type, max_requests, window, now):
        key = f"{client_id}:{limit_type}"
        requests = self.request_counts[key]
        
        # 滑动窗口: 移除过期请求记录
        cutoff = now - window
        while requests and requests[0] <= cutoff:
            requests.popleft()
        
        # 检查限流
        if len(requests) >= max_requests:
            retry_after = int(requests[0] + window - now) + 1
            return {"allowed": False, "retry_after": retry_after}
        
        return {"allowed": True}

# 多级限流策略
rate_limits = {
    "anonymous": {"requests": 100, "window": 3600, "burst": 10},
    "authenticated": {"requests": 1000, "window": 3600, "burst": 50},
    "admin": {"requests": 10000, "window": 3600, "burst": 100}
}

# 路径级特殊限流
path_limits = {
    "/api/v1/pose/analyze": {"requests": 10, "window": 60},      # 10/分钟
    "/api/v1/pose/calibrate": {"requests": 1, "window": 300},   # 1/5分钟
}
```

### 3.5 WebSocket 连接管理

```python
# v1/src/api/websocket/connection_manager.py

class ConnectionManager:
    def __init__(self):
        self.connections: Dict[str, WebSocketConnection] = {}
        self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)
        self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)
        
    async def connect(self, websocket, stream_type, zone_ids=None, **config) -> str:
        client_id = str(uuid.uuid4())
        connection = WebSocketConnection(...)
        
        # 多维度索引
        self.connections[client_id] = connection
        self.connections_by_type[stream_type].add(client_id)
        for zone_id in zone_ids:
            self.connections_by_zone[zone_id].add(client_id)
        
        return client_id
    
    async def broadcast(self, data, stream_type=None, zone_ids=None, **filters) -> int:
        # 多维度过滤匹配
        candidates = set(self.connections.keys())
        if stream_type:
            candidates &= self.connections_by_type.get(stream_type, set())
        if zone_ids:
            zone_clients = union(connections_by_zone[z] for z in zone_ids)
            candidates &= zone_clients
        
        # 发送并清理失效连接
        for client_id in candidates:
            success = await self.send_to_client(client_id, data)
            if not success:
                await self.disconnect(client_id)
```

### 3.6 姿态流处理循环

```python
# v1/src/api/websocket/pose_stream.py - PoseStreamHandler

async def _stream_loop(self):
    while self.is_streaming:
        # 1. 获取当前姿态数据
        pose_data = await self.pose_service.get_current_pose_data()
        
        # 2. 按区域处理并广播
        for zone_id, zone_data in pose_data.items():
            if zone_data.confidence >= self.stream_config["min_confidence"]:
                await self._broadcast_pose_data(zone_data)
        
        # 3. 帧率控制 (默认30fps)
        await asyncio.sleep(1.0 / self.stream_config["fps"])

async def _broadcast_pose_data(self, pose_data: PoseStreamData):
    broadcast_data = {
        "type": "pose_data",
        "timestamp": pose_data.timestamp.isoformat(),
        "zone_id": pose_data.zone_id,
        "data": {
            "pose": pose_data.pose_data,
            "confidence": pose_data.confidence,
            "activity": pose_data.activity
        }
    }
    
    sent_count = await self.connection_manager.broadcast(
        data=broadcast_data,
        stream_type="pose",
        zone_ids=[pose_data.zone_id]
    )
```

### 3.7 关键数据结构

```python
# 请求/响应模型 (Pydantic)

# v1/src/api/routers/pose.py
class PoseEstimationRequest(BaseModel):
    zone_ids: Optional[List[str]]
    confidence_threshold: Optional[float]  # 0.0-1.0
    max_persons: Optional[int]             # 1-50
    include_keypoints: bool = True
    include_segmentation: bool = False

class PoseEstimationResponse(BaseModel):
    timestamp: datetime
    frame_id: str
    persons: List[PersonPose]
    zone_summary: Dict[str, int]
    processing_time_ms: float

class PersonPose(BaseModel):
    person_id: str
    confidence: float
    bounding_box: Dict[str, float]
    keypoints: Optional[List[Dict[str, Any]]]  # 17个关键点
    segmentation: Optional[Dict[str, Any]]
    zone_id: Optional[str]
    activity: Optional[str]

# v1/src/api/websocket/pose_stream.py
class PoseStreamData(BaseModel):
    timestamp: datetime
    zone_id: str
    pose_data: Dict[str, Any]
    confidence: float  # 0.0-1.0
    activity: Optional[str]
    metadata: Optional[Dict[str, Any]]
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
v1/src/api/
├── __init__.py                    # 包声明
├── main.py                        # FastAPI 应用主入口 (430行)
├── dependencies.py                # 依赖注入定义 (467行)
├── middleware/
│   ├── __init__.py
│   ├── auth.py                    # JWT 认证中间件 (303行)
│   └── rate_limit.py              # 速率限制中间件 (325行)
├── routers/
│   ├── __init__.py
│   ├── health.py                  # 健康检查端点 (421行)
│   ├── pose.py                    # 姿态估计端点 (420行)
│   └── stream.py                  # 流管理端点 (465行)
└── websocket/
    ├── __init__.py
    ├── connection_manager.py      # WebSocket 连接管理 (461行)
    └── pose_stream.py             # 姿态流处理器 (384行)
```

### 4.2 关键代码引用

| 功能 | 文件 | 行号范围 | 关键函数/类 |
|-----|------|---------|------------|
| 应用创建 | `main.py` | 140-149 | `app = FastAPI(...)` |
| 服务初始化 | `main.py` | 59-91 | `initialize_services()` |
| 生命周期管理 | `main.py` | 33-56 | `lifespan()` |
| 服务依赖 | `dependencies.py` | 25-58 | `get_pose/service/hardware_service()` |
| 认证依赖 | `dependencies.py` | 62-143 | `get_current_user()` |
| 权限检查 | `dependencies.py` | 147-169 | `require_permission()` |
| JWT 验证 | `middleware/auth.py` | 183-221 | `_verify_token()` |
| Token 黑名单 | `middleware/auth.py` | 227-256 | `TokenBlacklist` |
| 限流检查 | `middleware/rate_limit.py` | 145-210 | `_check_rate_limits()` |
| 健康检查 | `routers/health.py` | 55-188 | `health_check()` |
| 就绪检查 | `routers/health.py` | 191-247 | `readiness_check()` |
| 姿态估计 | `routers/pose.py` | 115-141 | `get_current_pose_estimation()` |
| 姿态分析 | `routers/pose.py` | 144-178 | `analyze_pose_data()` |
| 历史数据 | `routers/pose.py` | 239-289 | `get_historical_data()` |
| WebSocket 姿态流 | `routers/stream.py` | 68-153 | `websocket_pose_stream()` |
| 连接注册 | `websocket/connection_manager.py` | 125-164 | `connect()` |
| 消息广播 | `websocket/connection_manager.py` | 230-264 | `broadcast()` |
| 流循环 | `websocket/pose_stream.py` | 80-109 | `_stream_loop()` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
v1/src/api/
├── 依赖 → v1/src/config/settings.py
│         └── Settings (Pydantic) - 全局配置
├── 依赖 → v1/src/config/domains.py
│         └── DomainConfig - 区域/路由器/模型配置
├── 依赖 → v1/src/services/pose_service.py
│         └── PoseService - 姿态估计业务逻辑
├── 依赖 → v1/src/services/stream_service.py
│         └── StreamService - 流管理业务逻辑
├── 依赖 → v1/src/services/hardware_service.py
│         └── HardwareService - 硬件接口服务
├── 依赖 → v1/src/core/csi_processor.py
│         └── CSIProcessor - CSI数据处理
├── 依赖 → v1/src/models/densepose_head.py
│         └── DensePoseHead - 神经网络模型
└── 依赖 → v1/src/testing/mock_pose_generator.py (开发模式)
```

### 5.2 外部依赖包

| 包名 | 用途 | 关键使用位置 |
|-----|------|------------|
| `fastapi` | Web 框架 | 全模块 |
| `pydantic` | 数据验证 | 请求/响应模型 |
| `python-jose` | JWT 处理 | `middleware/auth.py` |
| `python-socketio` | WebSocket 支持 | `websocket/` |
| `psutil` | 系统指标 | `routers/health.py` |
| `numpy` | 数值计算 | 数据转换 |
| `torch` | 模型推理 | 通过 PoseService |

### 5.3 配置依赖

```python
# 关键配置项 (v1/src/config/settings.py)

# 功能开关
enable_authentication: bool = True
enable_rate_limiting: bool = True
enable_websockets: bool = True
enable_real_time_processing: bool = True

# 安全设置
secret_key: str                          # JWT 签名密钥
jwt_algorithm: str = "HS256"
jwt_expire_hours: int = 24

# 速率限制
rate_limit_requests: int = 100           # 匿名用户
rate_limit_authenticated_requests: int = 1000
rate_limit_window: int = 3600

# 流设置
stream_fps: int = 30
stream_buffer_size: int = 100
websocket_ping_interval: int = 60
websocket_timeout: int = 300

# 开发设置
mock_hardware: bool = False
mock_pose_data: bool = False
enable_test_endpoints: bool = False
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体描述 | 影响等级 | 代码位置 |
|---------|---------|---------|---------|
| **认证绕过** | 开发模式下 JWT 验证未配置时直接拒绝而非模拟用户 | 中 | `dependencies.py:82-98` |
| **内存泄漏** | WebSocket 连接异常断开时可能未正确清理索引 | 中 | `connection_manager.py:166-199` |
| **限流绕过** | 基于内存的限流在分布式部署时不共享状态 | 高 | `rate_limit.py:28` |
| **Token 黑名单** | 内存存储，重启后失效，无持久化 | 中 | `auth.py:227-256` |
| **并发安全** | `request_counts` 等共享数据结构无显式锁保护 | 中 | `rate_limit.py:28` |
| **历史数据** | 生产模式无持久化实现，返回空数据 | 低 | `pose_service.py:644-668` |

### 6.2 边界条件

```python
# 1. WebSocket 连接数上限
max_connections = domain_config.streaming.max_connections  # 默认100

# 2. 请求体大小限制 (FastAPI/Starlette 默认)
# 未显式配置，使用默认 1MB

# 3. 历史数据查询范围限制
max_range = timedelta(days=7)  # pose.py:255

# 4. 分页限制
max_size = 100  # PaginationParams

# 5. 校准过程并发限制
if await pose_service.is_calibrating():  # pose.py:332
    raise HTTPException(status_code=409, detail="Calibration already in progress")

# 6. 流循环异常恢复
# _stream_loop 中捕获异常后 sleep(1.0) 继续，可能累积错误
```

### 6.3 改进建议

#### 高优先级

1. **分布式限流实现**
   ```python
   # 当前: 内存 defaultdict
   # 建议: Redis  backed 限流
   from redis import Redis
   
   class DistributedRateLimiter:
       def __init__(self, redis: Redis):
           self.redis = redis
       
       def is_allowed(self, client_id: str, limit: int, window: int) -> bool:
           key = f"rate_limit:{client_id}"
           pipe = self.redis.pipeline()
           now = time.time()
           pipe.zremrangebyscore(key, 0, now - window)
           pipe.zcard(key)
           pipe.zadd(key, {str(now): now})
           pipe.expire(key, window)
           _, current_count, _, _ = pipe.execute()
           return current_count <= limit
   ```

2. **Token 黑名单持久化**
   ```python
   # 当前: 内存 set
   # 建议: Redis Set + TTL
   class PersistentTokenBlacklist:
       def add_token(self, token: str, expires_at: datetime):
           ttl = (expires_at - datetime.utcnow()).seconds
           self.redis.setex(f"blacklist:{token}", ttl, "1")
       
       def is_blacklisted(self, token: str) -> bool:
           return self.redis.exists(f"blacklist:{token}")
   ```

3. **WebSocket 连接池监控**
   ```python
   # 增加连接池指标暴露
   class ConnectionManager:
       async def get_metrics(self) -> Dict:
           return {
               "total_connections": len(self.connections),
               "connections_by_type": {...},
               "connection_duration_avg": ...,  # 新增
               "message_queue_depth": ...,      # 新增
               "error_rate": ...                # 新增
           }
   ```

#### 中优先级

4. **请求体大小限制**
   ```python
   # main.py
   app = FastAPI(
       ...
   )
   # 增加中间件限制大请求
   @app.middleware("http")
   async def limit_request_size(request: Request, call_next):
       content_length = request.headers.get("content-length")
       if content_length and int(content_length) > 10 * 1024 * 1024:  # 10MB
           return JSONResponse(status_code=413, content={"error": "Payload too large"})
       return await call_next(request)
   ```

5. **流循环健康检查**
   ```python
   # pose_stream.py
   class PoseStreamHandler:
       def __init__(self):
           self._last_successful_broadcast = datetime.utcnow()
           self._consecutive_errors = 0
       
       async def _stream_loop(self):
           while self.is_streaming:
               try:
                   ...
                   self._last_successful_broadcast = datetime.utcnow()
                   self._consecutive_errors = 0
               except Exception as e:
                   self._consecutive_errors += 1
                   if self._consecutive_errors > 10:
                       logger.error("Stream loop consecutive errors exceeded threshold, stopping")
                       self.is_streaming = False
                       raise
   ```

6. **API 版本兼容性**
   ```python
   # 当前: 硬编码 /api/v1
   # 建议: 版本协商中间件
   @app.middleware("http")
   async def api_version_middleware(request: Request, call_next):
       requested_version = request.headers.get("X-API-Version", "v1")
       if requested_version not in ["v1", "v2"]:
           return JSONResponse(status_code=400, content={"error": "Unsupported API version"})
       return await call_next(request)
   ```

#### 低优先级

7. **请求 ID 追踪**
   ```python
   # 增加全链路请求 ID
   import uuid
   
   @app.middleware("http")
   async def request_id_middleware(request: Request, call_next):
       request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
       request.state.request_id = request_id
       response = await call_next(request)
       response.headers["X-Request-ID"] = request_id
       return response
   ```

8. **OpenAPI 安全方案完善**
   ```python
   # main.py - 增加安全定义
   app = FastAPI(
       ...
       openapi_tags=[...],
   )
   
   # 配置 OAuth2 安全方案
   from fastapi.security import OAuth2PasswordBearer
   oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")
   ```

### 6.4 测试覆盖建议

```python
# 当前测试: v1/tests/integration/test_api_endpoints.py
# 建议增加:

1. 压力测试 - 1000+ 并发 WebSocket 连接
2. 混沌测试 - 模拟网络分区、服务降级
3. 安全测试 - JWT 签名绕过、重放攻击
4. 边界测试 - 超大请求体、畸形 JSON
5. 故障恢复测试 - 服务重启后状态恢复
```

---

## 7. 附录

### 7.1 术语表

| 术语 | 说明 |
|-----|------|
| CSI | Channel State Information，信道状态信息 |
| DensePose | Facebook 研发的密集人体姿态估计技术 |
| WebSocket | 全双工通信协议，用于实时数据流 |
| JWT | JSON Web Token，认证令牌格式 |
| Zone | 监控区域，如房间、走廊等 |
| Occupancy | 区域人员 occupancy 统计 |

### 7.2 相关文档索引

- 配置文档: `v1/src/config/settings.py`, `v1/src/config/domains.py`
- 服务实现: `v1/src/services/pose_service.py`, `v1/src/services/stream_service.py`
- 测试用例: `v1/tests/integration/test_api_endpoints.py`, `v1/tests/integration/test_websocket_streaming.py`
- 应用入口: `v1/src/main.py`, `v1/src/app.py`
