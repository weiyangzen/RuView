# v1/src/api/routers 深度研究文档

**研究范围**: `v1/src/api/routers/` 目录及其上下文依赖  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/api/routers/` 是 WiFi-DensePose API 的**核心路由层**，负责定义和实现所有 REST API 端点。该模块位于 FastAPI 应用架构的控制器层，承上启下：

- **向上**: 暴露 HTTP/WebSocket 接口供客户端调用
- **向下**: 调用 Service 层完成业务逻辑
- **横向**: 与中间件、依赖注入系统协作实现横切关注点

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **API 端点定义** | 使用 FastAPI 的 `APIRouter` 定义 RESTful 端点 |
| **请求/响应模型** | 使用 Pydantic 定义数据验证和序列化模型 |
| **依赖注入集成** | 通过 `Depends` 注入服务和认证依赖 |
| **WebSocket 支持** | 提供实时数据流的 WebSocket 端点 |
| **错误处理** | 统一处理业务异常并返回标准错误响应 |

### 1.3 业务场景

该模块服务于以下业务场景：

1. **姿态估计查询**: 客户端获取当前 WiFi 信号分析出的人体姿态数据
2. **区域 occupancy 监控**: 查询特定区域的人员数量和分布
3. **实时数据流**: WebSocket 连接推送实时姿态检测数据
4. **系统健康监控**: 提供健康检查、就绪检查、指标收集等运维端点
5. **系统管理**: 启停流服务、校准系统、管理客户端连接

---

## 2. 功能点目的

### 2.1 模块文件结构

```
v1/src/api/routers/
├── __init__.py      # 包初始化，导出三个路由模块
├── health.py        # 健康检查与系统监控端点 (421行)
├── pose.py          # 姿态估计相关端点 (420行)
└── stream.py        # 流服务与 WebSocket 端点 (465行)
```

### 2.2 各文件功能详解

#### 2.2.1 `__init__.py`

**目的**: 包入口，统一导出路由模块供上层导入。

```python
from . import pose, stream, health
__all__ = ["pose", "stream", "health"]
```

**被引用位置**:
- `v1/src/api/main.py`: `from src.api.routers import pose, stream, health`
- `v1/src/app.py`: `from src.api.routers import pose, stream, health`
- `v1/tests/integration/test_api_endpoints.py`: 直接导入各 router

#### 2.2.2 `health.py` - 健康监控路由

**端点清单**:

| 端点 | 方法 | 路径 | 认证 | 功能 |
|------|------|------|------|------|
| `health_check` | GET | `/health` | 可选 | 综合系统健康检查，返回各组件状态 |
| `readiness_check` | GET | `/ready` | 可选 | 就绪检查，判断系统是否可接收请求 |
| `liveness_check` | GET | `/live` | 否 | 存活检查，供负载均衡器使用 |
| `get_health_metrics` | GET | `/metrics` | 可选 | 详细系统指标，认证用户获取更多信息 |
| `get_version_info` | GET | `/version` | 否 | 应用版本信息 |

**核心数据结构**:

```python
# ComponentHealth: 单个组件健康状态
{
    "name": str,              # 组件名称
    "status": str,            # healthy/degraded/unhealthy
    "message": Optional[str], # 状态消息
    "last_check": datetime,   # 最后检查时间
    "uptime_seconds": float,  # 运行时间
    "metrics": Dict[str, Any] # 组件指标
}

# SystemHealth: 整体系统健康状态
{
    "status": str,            # 整体状态
    "timestamp": datetime,    # 检查时间戳
    "uptime_seconds": float,  # 系统运行时间
    "components": Dict[str, ComponentHealth],  # 各组件状态
    "system_metrics": Dict[str, Any]  # 系统级指标(CPU/内存/磁盘/网络)
}
```

**系统指标采集** (使用 `psutil` 库):
- CPU: 使用率百分比、核心数
- 内存: 总量/可用/已用(GB)、使用百分比
- 磁盘: 总量/可用/已用(GB)、使用百分比
- 网络: 收发字节数、收发数据包数

#### 2.2.3 `pose.py` - 姿态估计路由

**端点清单**:

| 端点 | 方法 | 路径 | 认证 | 功能 |
|------|------|------|------|------|
| `get_current_pose_estimation` | GET | `/current` | 可选 | 获取当前姿态估计数据 |
| `analyze_pose_data` | POST | `/analyze` | 必需 | 自定义参数触发姿态分析 |
| `get_zone_occupancy` | GET | `/zones/{zone_id}/occupancy` | 可选 | 获取指定区域 occupancy |
| `get_zones_summary` | GET | `/zones/summary` | 可选 | 获取所有区域汇总 |
| `get_historical_data` | POST | `/historical` | 必需 | 查询历史姿态数据 |
| `get_detected_activities` | GET | `/activities` | 可选 | 获取最近检测到的活动 |
| `calibrate_pose_system` | POST | `/calibrate` | 必需 | 启动系统校准 |
| `get_calibration_status` | GET | `/calibration/status` | 必需 | 获取校准状态 |
| `get_pose_statistics` | GET | `/stats` | 可选 | 获取姿态估计统计 |

**核心请求/响应模型**:

```python
# PoseEstimationRequest: 姿态估计请求
{
    "zone_ids": Optional[List[str]],      # 指定分析区域
    "confidence_threshold": Optional[float],  # 置信度阈值(0-1)
    "max_persons": Optional[int],         # 最大检测人数(1-50)
    "include_keypoints": bool,            # 是否包含关键点
    "include_segmentation": bool          # 是否包含分割掩码
}

# PersonPose: 单个人体姿态
{
    "person_id": str,                     # 人员唯一标识
    "confidence": float,                  # 检测置信度
    "bounding_box": Dict[str, float],     # 边界框(x,y,width,height)
    "keypoints": Optional[List[Dict]],    # 关键点列表
    "segmentation": Optional[Dict],       # DensePose 分割数据
    "zone_id": Optional[str],             # 所在区域
    "activity": Optional[str],            # 检测到的活动
    "timestamp": datetime                 # 检测时间戳
}

# PoseEstimationResponse: 姿态估计响应
{
    "timestamp": datetime,                # 分析时间戳
    "frame_id": str,                      # 帧唯一标识
    "persons": List[PersonPose],          # 检测到的人员列表
    "zone_summary": Dict[str, int],       # 各区域人数统计
    "processing_time_ms": float,          # 处理耗时(ms)
    "metadata": Dict[str, Any]            # 额外元数据
}
```

**关键约束**:
- 历史数据查询时间范围限制: 最大 7 天
- 聚合间隔: 60-3600 秒
- 统计查询时间范围: 1-168 小时

#### 2.2.4 `stream.py` - 流服务路由

**端点清单**:

| 端点 | 方法 | 路径 | 类型 | 认证 | 功能 |
|------|------|------|------|------|------|
| `websocket_pose_stream` | WebSocket | `/pose` | WS | 可选(token) | 实时姿态数据流 |
| `websocket_events_stream` | WebSocket | `/events` | WS | 可选(token) | 实时事件流 |
| `get_stream_status` | GET | `/status` | HTTP | 否 | 获取流服务状态 |
| `start_streaming` | POST | `/start` | HTTP | 必需 | 启动流服务 |
| `stop_streaming` | POST | `/stop` | HTTP | 必需 | 停止流服务 |
| `get_connected_clients` | GET | `/clients` | HTTP | 必需 | 获取已连接客户端列表 |
| `disconnect_client` | DELETE | `/clients/{client_id}` | HTTP | 必需 | 断开指定客户端 |
| `broadcast_message` | POST | `/broadcast` | HTTP | 必需 | 广播消息到客户端 |
| `get_streaming_metrics` | GET | `/metrics` | HTTP | 否 | 获取流性能指标 |

**WebSocket 消息协议**:

```python
# 客户端 -> 服务器
{
    "type": "ping" | "update_config" | "get_status",
    "config": Dict[str, Any]  # 仅 update_config 时
}

# 服务器 -> 客户端
{
    "type": "connection_established" | "pong" | "config_updated" | 
            "status" | "error" | "pose_data",
    "timestamp": str,  # ISO format
    "data": Any       # 根据 type 变化
}
```

**WebSocket 连接参数**:
- `zone_ids`: 逗号分隔的区域 ID 列表
- `min_confidence`: 最小置信度阈值(0-1)
- `max_fps`: 最大帧率(1-60)
- `token`: 认证令牌(如启用认证)

---

## 3. 具体技术实现

### 3.1 依赖注入系统

路由层通过 `src/api/dependencies.py` 获取依赖:

```python
# 服务依赖 (使用 @lru_cache() 缓存)
get_pose_service() -> PoseService
get_stream_service() -> StreamService
get_hardware_service() -> HardwareService

# 认证依赖
get_current_user() -> Optional[Dict]  # 可选认证
get_current_active_user() -> Dict     # 必需认证
require_auth() -> Dict                # 强制认证

# 权限依赖
require_permission(permission: str) -> Callable
validate_zone_access(zone_id: str) -> str
validate_router_access(router_id: str) -> str
```

### 3.2 服务调用流程

#### 3.2.1 姿态估计流程 (`/pose/current`)

```
Client Request
    ↓
FastAPI Router (pose.py)
    ↓
Depends(get_pose_service) → PoseService (cached)
    ↓
Depends(get_current_user) → Optional[User]
    ↓
pose_service.estimate_poses(
    zone_ids, confidence_threshold, max_persons, ...
)
    ↓
返回 PoseEstimationResponse
```

#### 3.2.2 健康检查流程 (`/health`)

```
Client Request
    ↓
health_check(request: Request)
    ↓
request.app.state.{hardware_service, pose_service, stream_service}
    ↓
并行调用各服务的 health_check() 方法
    ↓
聚合结果 → SystemHealth
```

#### 3.2.3 WebSocket 连接流程 (`/stream/pose`)

```
Client WebSocket Connect
    ↓
websocket_pose_stream(websocket, zone_ids, min_confidence, max_fps, token)
    ↓
1. websocket.accept()
2. 认证检查 (如启用)
3. connection_manager.connect(...) → client_id
    ↓
发送 connection_established 消息
    ↓
进入消息循环:
    - receive_text() → 处理 ping/update_config/get_status
    - WebSocketDisconnect → 断开连接
    ↓
connection_manager.disconnect(client_id)
```

### 3.3 关键数据结构

#### 3.3.1 路由注册表 (在 `main.py` 和 `app.py` 中)

```python
# main.py 中的路由注册
app.include_router(health.router, prefix="/health", tags=["Health"])
app.include_router(pose.router, prefix="/api/v1/pose", tags=["Pose Estimation"])
app.include_router(stream.router, prefix="/api/v1/stream", tags=["Streaming"])
```

#### 3.3.2 中间件集成

```python
# 中间件执行顺序 (后添加的先执行)
1. CORS Middleware
2. TrustedHost Middleware (production)
3. Auth Middleware (如启用)
4. RateLimit Middleware (如启用)
5. Request Logging Middleware
```

### 3.4 认证与授权协议

#### 3.4.1 JWT 认证流程

```python
# 1. 从请求中提取 token
token = _extract_token(request)
#    - Authorization: Bearer <token> 头
#    - URL query param: ?token=<token>
#    - Cookie: access_token

# 2. 验证 token
payload = jwt.decode(token, secret_key, algorithms=[jwt_algorithm])

# 3. 构建用户对象
user_data = {
    "id": payload["sub"],
    "username": payload.get("username"),
    "email": payload.get("email"),
    "is_admin": payload.get("is_admin", False),
    "permissions": payload.get("permissions", []),
    "accessible_zones": payload.get("accessible_zones", [])
}
```

#### 3.4.2 权限控制矩阵

| 端点 | 匿名 | 普通用户 | 管理员 |
|------|------|----------|--------|
| GET /health/* | ✓ | ✓ | ✓ |
| GET /pose/current | ✓ | ✓ | ✓ |
| POST /pose/analyze | ✗ | ✓ | ✓ |
| POST /pose/calibrate | ✗ | ✗ | ✓ |
| POST /stream/start | ✗ | ✗ | ✓ |
| DELETE /stream/clients/{id} | ✗ | ✗ | ✓ |

### 3.5 限流算法

使用**滑动窗口算法**实现速率限制:

```python
# 限流配置
rate_limits = {
    "anonymous": {"requests": 100, "window": 3600, "burst": 10},
    "authenticated": {"requests": 1000, "window": 3600, "burst": 50},
    "admin": {"requests": 10000, "window": 3600, "burst": 100}
}

# 路径特定限流
path_limits = {
    "/api/v1/pose/current": {"requests": 60, "window": 60},
    "/api/v1/pose/analyze": {"requests": 10, "window": 60},
    "/api/v1/pose/calibrate": {"requests": 1, "window": 300}
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 完整调用链

#### 4.1.1 姿态估计请求处理链

```
v1/src/api/routers/pose.py:115-141
    @router.get("/current", response_model=PoseEstimationResponse)
    async def get_current_pose_estimation(
        request: PoseEstimationRequest = Depends(),
        pose_service: PoseService = Depends(get_pose_service),
        current_user: Optional[Dict] = Depends(get_current_user)
    )
    ↓
v1/src/api/dependencies.py:25-34
    @lru_cache()
    def get_pose_service() -> PoseService:
        return PoseService(settings=settings, domain_config=domain_config)
    ↓
v1/src/services/pose_service.py:491-581
    async def estimate_poses(self, zone_ids=None, confidence_threshold=None, ...)
    ↓
v1/src/services/pose_service.py:151-181 (if real CSI data)
    async def process_csi_data(self, csi_data: np.ndarray, metadata: Dict)
    ↓
v1/src/core/csi_processor.py (CSI 处理)
v1/src/models/densepose_head.py (姿态估计模型)
```

#### 4.1.2 WebSocket 流处理链

```
v1/src/api/routers/stream.py:68-153
    @router.websocket("/pose")
    async def websocket_pose_stream(websocket, zone_ids, min_confidence, max_fps, token)
    ↓
v1/src/api/websocket/connection_manager.py:125-164
    async def connect(self, websocket, stream_type, zone_ids, **config) -> str
    ↓
v1/src/api/websocket/pose_stream.py:54-62
    async def start_streaming(self)
    ↓
v1/src/api/websocket/pose_stream.py:80-110
    async def _stream_loop(self)
    ↓
v1/src/services/pose_service.py:783-827
    async def get_current_pose_data(self)
    ↓
connection_manager.broadcast(data, stream_type="pose", zone_ids=[...])
```

### 4.2 核心文件依赖图

```
v1/src/api/routers/
├── __init__.py
│   └── (exports pose, stream, health)
│
├── health.py
│   ├── src.api.dependencies:get_current_user
│   └── src.config.settings:get_settings
│
├── pose.py
│   ├── src.api.dependencies:
│   │   ├── get_pose_service → src.services.pose_service:PoseService
│   │   ├── get_hardware_service → src.services.hardware_service:HardwareService
│   │   ├── get_current_user
│   │   └── require_auth
│   └── src.config.settings:get_settings
│
└── stream.py
    ├── src.api.dependencies:
    │   ├── get_stream_service → src.services.stream_service:StreamService
    │   ├── get_pose_service
    │   ├── get_current_user_ws
    │   └── require_auth
    └── src.api.websocket.connection_manager:connection_manager
        └── src.api.websocket.pose_stream:PoseStreamHandler
```

### 4.3 配置依赖

```
src.config.settings:Settings
├── 环境变量加载 (.env)
├── 验证器 (field_validator)
│   ├── environment: development/staging/production
│   ├── log_level: DEBUG/INFO/WARNING/ERROR/CRITICAL
│   ├── pose_confidence_threshold: 0.0-1.0
│   └── stream_fps: 1-60
└── 派生属性
    ├── is_development/is_production
    ├── get_database_url()
    ├── get_redis_url()
    ├── get_cors_config()
    └── get_logging_config()

src.config.domains:DomainConfig
├── ZoneConfig: 区域配置
├── RouterConfig: 路由器配置
├── PoseModelConfig: 姿态模型配置
├── StreamingConfig: 流配置
└── AlertConfig: 告警配置
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `fastapi` | PyPI | Web 框架，提供 APIRouter、WebSocket、Depends |
| `pydantic` | PyPI | 数据验证和序列化 (BaseModel, Field) |
| `psutil` | PyPI | 系统指标采集 (CPU/内存/磁盘/网络) |
| `python-jose` | PyPI | JWT 令牌验证 |
| `numpy` | PyPI | CSI 数据处理 |
| `torch` | PyPI | 神经网络模型推理 |

### 5.2 内部模块依赖

```
上游调用方:
├── v1/src/api/main.py         # FastAPI 应用主入口
├── v1/src/app.py              # 应用工厂 (create_app)
└── v1/tests/integration/test_api_endpoints.py  # 集成测试

下游被调用方:
├── v1/src/api/dependencies.py    # 依赖注入容器
├── v1/src/api/middleware/auth.py # 认证中间件
├── v1/src/api/middleware/rate_limit.py # 限流中间件
├── v1/src/api/websocket/connection_manager.py # WebSocket 连接管理
├── v1/src/api/websocket/pose_stream.py        # 姿态流处理器
├── v1/src/services/pose_service.py    # 姿态估计业务逻辑
├── v1/src/services/stream_service.py  # 流服务业务逻辑
├── v1/src/services/hardware_service.py # 硬件接口服务
├── v1/src/config/settings.py    # 应用配置
└── v1/src/config/domains.py     # 域配置
```

### 5.3 外部服务交互

| 服务 | 交互方式 | 用途 |
|------|----------|------|
| WiFi 路由器 | SSH/自定义协议 | 采集 CSI 数据 |
| PostgreSQL/SQLite | SQLAlchemy | 历史数据存储 |
| Redis | redis-py | 缓存、限流、会话 |
| WebSocket 客户端 | WebSocket | 实时数据推送 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证实现不完整

**风险描述**: 
`src/api/dependencies.py:82-109` 中 `get_current_user` 函数在开发模式下直接拒绝所有 JWT 令牌:

```python
if settings.is_development:
    raise HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="JWT authentication is not configured..."
    )
```

**影响**: 开发环境下无法测试认证流程，生产环境需要完整实现 JWT 验证。

**缓解措施**: 
- 开发环境可设置 `enable_authentication=False` 绕过认证
- 生产环境必须配置 `JWT_SECRET` 和 `JWT_ALGORITHM`

#### 6.1.2 WebSocket 认证绕过风险

**风险描述**:
`stream.py:84-93` 中 WebSocket 认证检查在 `settings.enable_authentication=True` 且 `token=None` 时直接关闭连接，但未验证 token 有效性。

```python
if settings.enable_authentication and not token:
    await websocket.send_json({"type": "error", "message": "Authentication token required"})
    await websocket.close(code=1008)
    return
```

**影响**: 即使提供了 token，也仅在 `get_websocket_user` 中检查，而该函数同样未实现完整验证。

#### 6.1.3 内存泄漏风险

**风险描述**:
`connection_manager.py` 使用内存存储连接状态，无持久化:

```python
self.connections: Dict[str, WebSocketConnection] = {}
self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)
self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)
```

**影响**: 大量并发连接可能导致内存耗尽。

**缓解措施**: 
- 已实现 `_cleanup_task` 定期清理不活跃连接 (每 60 秒)
- 连接 5 分钟无 ping 响应会被断开

#### 6.1.4 限流仅内存实现

**风险描述**:
`rate_limit.py:28-29` 使用内存字典存储限流状态:

```python
self.request_counts = defaultdict(lambda: deque())
self.blocked_clients = {}
```

**影响**: 多实例部署时，限流状态无法在实例间共享。

**缓解措施**: 生产环境应使用 Redis 实现分布式限流。

### 6.2 边界条件

#### 6.2.1 请求大小限制

- Pydantic 模型自动验证，但大请求体可能导致内存问题
- 历史数据查询限制最大 7 天，防止返回数据过大

#### 6.2.2 并发连接限制

- WebSocket 最大连接数: `StreamingConfig.max_connections = 100`
- 数据库连接池: `db_pool_size = 10`, `db_max_overflow = 20`

#### 6.2.3 硬件依赖边界

- `mock_hardware=True` 时，CSI 数据为模拟数据
- `mock_pose_data=True` 时，姿态数据为随机生成
- 生产环境必须关闭 mock 模式并连接真实硬件

### 6.3 改进建议

#### 6.3.1 高优先级

1. **完善 JWT 认证实现**
   - 实现完整的 JWT 验证逻辑
   - 支持密钥轮换
   - 添加 token 黑名单持久化

2. **WebSocket 安全加固**
   - 实现完整的 WebSocket token 验证
   - 添加连接数限制和 IP 白名单
   - 实现心跳超时自动断开

3. **分布式限流**
   - 使用 Redis 实现跨实例限流
   - 添加限流事件监控和告警

#### 6.3.2 中优先级

4. **API 版本管理**
   - 当前仅 `/api/v1` 前缀，需规划 v2 迁移策略
   - 添加版本弃用警告头

5. **请求/响应缓存**
   - 对 `/pose/current` 等高频接口添加缓存
   - 使用 Redis 缓存热点数据

6. **OpenAPI 文档完善**
   - 补充更多示例和描述
   - 添加错误响应模型

#### 6.3.3 低优先级

7. **GraphQL 支持**
   - 考虑添加 GraphQL 端点减少过度获取

8. **gRPC 接口**
   - 内部服务间通信使用 gRPC 提升性能

9. **API 网关集成**
   - 支持 Kong/AWS API Gateway 等
   - 实现统一认证和限流

### 6.4 测试覆盖建议

当前测试文件 `v1/tests/integration/test_api_endpoints.py` 包含基础集成测试，建议补充:

1. **单元测试**: 各端点的独立测试
2. **负载测试**: WebSocket 并发连接测试
3. **安全测试**: 认证绕过、SQL 注入、XSS
4. **混沌测试**: 服务故障时的降级行为

---

## 7. 附录

### 7.1 端点汇总表

| 路径 | 方法 | 认证 | 所属路由 | 功能 |
|------|------|------|----------|------|
| `/health` | GET | 可选 | health | 健康检查 |
| `/ready` | GET | 可选 | health | 就绪检查 |
| `/live` | GET | 否 | health | 存活检查 |
| `/metrics` | GET | 可选 | health | 系统指标 |
| `/version` | GET | 否 | health | 版本信息 |
| `/api/v1/pose/current` | GET | 可选 | pose | 当前姿态 |
| `/api/v1/pose/analyze` | POST | 必需 | pose | 分析姿态 |
| `/api/v1/pose/zones/{id}/occupancy` | GET | 可选 | pose | 区域 occupancy |
| `/api/v1/pose/zones/summary` | GET | 可选 | pose | 区域汇总 |
| `/api/v1/pose/historical` | POST | 必需 | pose | 历史数据 |
| `/api/v1/pose/activities` | GET | 可选 | pose | 活动列表 |
| `/api/v1/pose/calibrate` | POST | 必需 | pose | 启动校准 |
| `/api/v1/pose/calibration/status` | GET | 必需 | pose | 校准状态 |
| `/api/v1/pose/stats` | GET | 可选 | pose | 统计信息 |
| `/api/v1/stream/pose` | WS | 可选 | stream | 姿态流 |
| `/api/v1/stream/events` | WS | 可选 | stream | 事件流 |
| `/api/v1/stream/status` | GET | 否 | stream | 流状态 |
| `/api/v1/stream/start` | POST | 必需 | stream | 启动流 |
| `/api/v1/stream/stop` | POST | 必需 | stream | 停止流 |
| `/api/v1/stream/clients` | GET | 必需 | stream | 客户端列表 |
| `/api/v1/stream/clients/{id}` | DELETE | 必需 | stream | 断开客户端 |
| `/api/v1/stream/broadcast` | POST | 必需 | stream | 广播消息 |
| `/api/v1/stream/metrics` | GET | 否 | stream | 流指标 |

### 7.2 相关文档索引

- `v1/src/api/main.py`: FastAPI 应用主入口
- `v1/src/app.py`: 应用工厂和配置
- `v1/src/api/dependencies.py`: 依赖注入容器
- `v1/src/api/middleware/`: 中间件实现
- `v1/src/api/websocket/`: WebSocket 处理
- `v1/src/services/`: 业务服务层
- `v1/src/config/`: 配置管理
- `v1/tests/integration/test_api_endpoints.py`: 集成测试

---

*文档结束*
