# Research Document: v1/src/api/routers/__init__.py

## 1. 场景与职责

### 1.1 文件定位

`v1/src/api/routers/__init__.py` 是 WiFi-DensePose 项目 API 路由包的初始化文件，位于 FastAPI 应用的路由层核心位置。该文件采用极简设计模式，仅暴露三个核心路由模块，是整个 REST API 和 WebSocket 端点的统一入口。

### 1.2 架构角色

在整体架构中，该文件承担以下职责：

```
应用层 (app.py / main.py)
    ↓ 导入并使用
API 路由包 (src/api/routers/__init__.py)
    ↓ 聚合暴露
├── pose.py    (姿态估计端点)
├── stream.py  (流式/WebSocket 端点)
└── health.py  (健康检查端点)
```

### 1.3 业务场景

该文件服务于以下业务场景：

1. **WiFi 信号人体姿态估计**：通过 `/api/v1/pose/*` 端点提供基于 WiFi CSI (Channel State Information) 数据的人体姿态检测
2. **实时数据流推送**：通过 WebSocket 端点 `/api/v1/stream/*` 提供实时姿态数据流
3. **系统健康监控**：通过 `/health/*` 端点提供服务健康状态、就绪性检查和系统指标

### 1.4 运行环境

- **框架**: FastAPI
- **Python 版本**: 3.9+
- **部署模式**: 支持 development/staging/production 三种环境
- **服务依赖**: PoseService、StreamService、HardwareService

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 对应模块 |
|------|------|----------|
| 路由聚合 | 将分散的路由模块统一暴露给应用层 | `__init__.py` |
| 姿态估计 API | 提供人体姿态检测、区域占用统计、历史数据查询 | `pose.py` |
| 实时流服务 | 提供 WebSocket 连接管理、数据广播、客户端管理 | `stream.py` |
| 健康监控 | 提供系统健康检查、就绪性探针、存活探针 | `health.py` |

### 2.2 端点分类

#### 2.2.1 Pose 端点 (`pose.py`)

| 端点 | 方法 | 认证 | 功能描述 |
|------|------|------|----------|
| `/api/v1/pose/current` | GET | 可选 | 获取当前姿态估计结果 |
| `/api/v1/pose/analyze` | POST | 必需 | 触发自定义参数的姿态分析 |
| `/api/v1/pose/zones/{zone_id}/occupancy` | GET | 可选 | 获取指定区域占用情况 |
| `/api/v1/pose/zones/summary` | GET | 可选 | 获取所有区域汇总信息 |
| `/api/v1/pose/historical` | POST | 必需 | 查询历史姿态数据 |
| `/api/v1/pose/activities` | GET | 可选 | 获取最近检测到的活动 |
| `/api/v1/pose/calibrate` | POST | 必需 | 启动系统校准 |
| `/api/v1/pose/calibration/status` | GET | 必需 | 获取校准状态 |
| `/api/v1/pose/stats` | GET | 可选 | 获取姿态估计统计信息 |

#### 2.2.2 Stream 端点 (`stream.py`)

| 端点 | 类型 | 认证 | 功能描述 |
|------|------|------|----------|
| `/api/v1/stream/pose` | WebSocket | 可选 | 实时姿态数据流 |
| `/api/v1/stream/events` | WebSocket | 可选 | 实时事件流 |
| `/api/v1/stream/status` | HTTP GET | 无 | 获取流服务状态 |
| `/api/v1/stream/start` | HTTP POST | 必需 | 启动流服务 |
| `/api/v1/stream/stop` | HTTP POST | 必需 | 停止流服务 |
| `/api/v1/stream/clients` | HTTP GET | 必需 | 获取已连接客户端列表 |
| `/api/v1/stream/clients/{client_id}` | HTTP DELETE | 必需 | 断开指定客户端 |
| `/api/v1/stream/broadcast` | HTTP POST | 必需 | 广播消息到客户端 |
| `/api/v1/stream/metrics` | HTTP GET | 无 | 获取流性能指标 |

#### 2.2.3 Health 端点 (`health.py`)

| 端点 | 方法 | 认证 | 功能描述 |
|------|------|------|----------|
| `/health/health` | GET | 无 | 综合系统健康检查 |
| `/health/ready` | GET | 无 | 就绪性检查 (K8s probe) |
| `/health/live` | GET | 无 | 存活检查 (K8s liveness) |
| `/health/metrics` | GET | 可选 | 详细系统指标 |
| `/health/version` | GET | 无 | 应用版本信息 |

---

## 3. 具体技术实现

### 3.1 代码结构

```python
"""
API routers package
"""

from . import pose, stream, health

__all__ = ["pose", "stream", "health"]
```

### 3.2 关键流程

#### 3.2.1 路由注册流程

```
1. app.py / main.py 导入 routers 包
   from src.api.routers import pose, stream, health

2. 创建 FastAPI 应用实例
   app = FastAPI(...)

3. 注册各路由模块
   app.include_router(health.router, prefix="/health", tags=["Health"])
   app.include_router(pose.router, prefix="/api/v1/pose", tags=["Pose Estimation"])
   app.include_router(stream.router, prefix="/api/v1/stream", tags=["Streaming"])
```

#### 3.2.2 请求处理流程 (以姿态估计为例)

```
Client Request
    ↓
FastAPI Router (pose.router)
    ↓
Dependency Injection (get_pose_service, get_current_user)
    ↓
PoseService.estimate_poses()
    ↓
CSIProcessor.process_csi_data()
    ↓
ModalityTranslationNetwork (PyTorch)
    ↓
DensePoseHead (PyTorch)
    ↓
Response Serialization (Pydantic)
    ↓
Client Response
```

#### 3.2.3 WebSocket 连接流程

```
Client WebSocket Connect
    ↓
stream.websocket_pose_stream()
    ↓
connection_manager.connect()
    ↓
WebSocketConnection 对象创建
    ↓
连接索引更新 (connections_by_type, connections_by_zone)
    ↓
发送连接确认消息
    ↓
进入消息接收循环
    ↓
handle_websocket_message() 处理 ping/config update
```

### 3.3 数据结构

#### 3.3.1 核心 Pydantic 模型

**PoseEstimationRequest** (`pose.py`):
```python
class PoseEstimationRequest(BaseModel):
    zone_ids: Optional[List[str]]              # 指定分析区域
    confidence_threshold: Optional[float]      # 置信度阈值 (0.0-1.0)
    max_persons: Optional[int]                 # 最大检测人数 (1-50)
    include_keypoints: bool = True             # 包含关键点数据
    include_segmentation: bool = False         # 包含 DensePose 分割掩码
```

**PersonPose** (`pose.py`):
```python
class PersonPose(BaseModel):
    person_id: str
    confidence: float
    bounding_box: Dict[str, float]
    keypoints: Optional[List[Dict[str, Any]]]
    segmentation: Optional[Dict[str, Any]]
    zone_id: Optional[str]
    activity: Optional[str]
    timestamp: datetime
```

**SystemHealth** (`health.py`):
```python
class SystemHealth(BaseModel):
    status: str                                # healthy/degraded/unhealthy
    timestamp: datetime
    uptime_seconds: float
    components: Dict[str, ComponentHealth]
    system_metrics: Dict[str, Any]
```

**StreamStatus** (`stream.py`):
```python
class StreamStatus(BaseModel):
    is_active: bool
    connected_clients: int
    streams: List[Dict[str, Any]]
    uptime_seconds: float
```

#### 3.3.2 WebSocket 连接管理数据结构

```python
class ConnectionManager:
    connections: Dict[str, WebSocketConnection]           # client_id -> connection
    connections_by_type: Dict[str, Set[str]]              # stream_type -> client_ids
    connections_by_zone: Dict[str, Set[str]]              # zone_id -> client_ids
    metrics: Dict[str, Any]                               # 连接统计指标
```

### 3.4 协议与接口

#### 3.4.1 REST API 协议

- **框架**: FastAPI
- **数据格式**: JSON
- **认证方式**: JWT Bearer Token (可选，通过 `enable_authentication` 控制)
- **文档**: OpenAPI 3.0 (自动生成的 `/docs`, `/redoc`)

#### 3.4.2 WebSocket 协议

- **路径**: `/api/v1/stream/pose`, `/api/v1/stream/events`
- **消息格式**: JSON
- **心跳机制**: 客户端发送 `{"type": "ping"}`，服务端响应 `{"type": "pong"}`
- **配置更新**: 客户端发送 `{"type": "update_config", "config": {...}}`

#### 3.4.3 服务端 WebSocket 消息类型

```python
{
    "type": "connection_established",
    "client_id": str,
    "timestamp": str,
    "config": Dict
}

{
    "type": "pose_update",
    "timestamp": str,
    "data": Dict
}

{
    "type": "pong",
    "timestamp": str
}

{
    "type": "error",
    "message": str
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖文件

| 文件路径 | 用途 |
|----------|------|
| `v1/src/api/routers/pose.py` | 姿态估计端点实现 (420 行) |
| `v1/src/api/routers/stream.py` | 流式/WebSocket 端点实现 (465 行) |
| `v1/src/api/routers/health.py` | 健康检查端点实现 (421 行) |

### 4.2 调用方文件

| 文件路径 | 调用方式 |
|----------|----------|
| `v1/src/api/main.py` | `from src.api.routers import pose, stream, health` |
| `v1/src/app.py` | `from src.api.routers import pose, stream, health` |
| `v1/tests/integration/test_api_endpoints.py` | `from src.api.routers.health import router as health_router` |

### 4.3 被调用方/依赖项

| 文件路径 | 用途 |
|----------|------|
| `v1/src/api/dependencies.py` | 依赖注入：服务实例、认证、权限检查 |
| `v1/src/api/websocket/connection_manager.py` | WebSocket 连接管理器 |
| `v1/src/services/pose_service.py` | 姿态估计业务逻辑 (856 行) |
| `v1/src/services/stream_service.py` | 流服务业务逻辑 (397 行) |
| `v1/src/services/hardware_service.py` | 硬件服务业务逻辑 |
| `v1/src/config/settings.py` | 应用配置 (437 行) |
| `v1/src/config/domains.py` | 域配置 |

### 4.4 代码调用关系图

```
v1/src/api/routers/__init__.py
├── pose.py
│   ├── src.api.dependencies.get_pose_service
│   ├── src.api.dependencies.get_hardware_service
│   ├── src.api.dependencies.get_current_user
│   ├── src.api.dependencies.require_auth
│   ├── src.services.pose_service.PoseService
│   └── src.config.settings.get_settings
├── stream.py
│   ├── src.api.dependencies.get_stream_service
│   ├── src.api.dependencies.get_pose_service
│   ├── src.api.dependencies.get_current_user_ws
│   ├── src.api.dependencies.require_auth
│   ├── src.api.websocket.connection_manager.connection_manager
│   └── src.services.stream_service.StreamService
└── health.py
    ├── src.api.dependencies.get_current_user
    └── src.config.settings.get_settings
```

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 包名 | 版本要求 | 用途 |
|------|----------|------|
| fastapi | >=0.100.0 | Web 框架 |
| pydantic | >=2.0.0 | 数据验证和序列化 |
| uvicorn | >=0.23.0 | ASGI 服务器 |
| psutil | >=5.9.0 | 系统指标采集 (health.py) |
| torch | >=2.0.0 | 姿态估计模型推理 |
| numpy | >=1.24.0 | 数值计算 |

### 5.2 内部服务依赖

```python
# PoseService 依赖
- CSIProcessor (CSI 数据处理)
- PhaseSanitizer (相位数据清洗)
- DensePoseHead (DensePose 模型头)
- ModalityTranslationNetwork (模态转换网络)

# StreamService 依赖
- ConnectionManager (WebSocket 连接管理)
- PoseStreamHandler (姿态数据流处理)

# HardwareService 依赖
- CSI 数据提取器
- 路由器 SSH 连接管理
```

### 5.3 配置依赖

```python
# 关键配置项 (src.config.settings.Settings)
- api_prefix: str = "/api/v1"
- enable_authentication: bool = True
- enable_rate_limiting: bool = True
- enable_websockets: bool = True
- enable_real_time_processing: bool = True
- mock_pose_data: bool = False  # 开发模式使用模拟数据
- pose_confidence_threshold: float = 0.5
- pose_max_persons: int = 10
- stream_fps: int = 30
- websocket_ping_interval: int = 60
```

### 5.4 外部系统交互

| 系统 | 交互方式 | 用途 |
|------|----------|------|
| WiFi 路由器 | SSH/自定义协议 | 采集 CSI 数据 |
| PostgreSQL/SQLite | SQLAlchemy | 历史数据存储 |
| Redis | redis-py | 缓存、速率限制 |
| Kubernetes | HTTP 探针 | 健康检查、就绪检查 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 等级 | 描述 |
|------|------|------|
| JWT 认证未配置 | 高 | 开发模式下 JWT 验证未实现，仅返回错误提示 |
| WebSocket 认证绕过 | 中 | WebSocket 端点 token 验证依赖查询参数，存在泄露风险 |
| 敏感信息泄露 | 低 | health/version 端点暴露应用版本信息 |

#### 6.1.2 性能风险

| 风险 | 等级 | 描述 |
|------|------|------|
| WebSocket 广播阻塞 | 中 | `broadcast()` 方法顺序发送，单个慢客户端会阻塞其他客户端 |
| 内存泄漏 | 中 | `pose_buffer` 和 `csi_buffer` 使用 deque，但连接元数据可能累积 |
| CSI 数据处理延迟 | 高 | 姿态估计涉及 PyTorch 推理，可能产生数百毫秒延迟 |

#### 6.1.3 稳定性风险

| 风险 | 等级 | 描述 |
|------|------|------|
| 服务未就绪处理 | 中 | 部分端点未检查服务初始化状态，可能返回 500 |
| 校准状态竞争 | 低 | `_calibration_in_progress` 标志无锁保护，存在竞态条件 |
| 历史数据查询范围 | 低 | 7 天查询限制硬编码，无法配置 |

### 6.2 边界条件

#### 6.2.1 输入边界

```python
# confidence_threshold: 0.0 <= value <= 1.0
# max_persons: 1 <= value <= 50
# max_fps: 1 <= value <= 60
# historical query range: <= 7 days
# aggregation_interval: 60 <= value <= 3600 seconds
```

#### 6.2.2 容量边界

```python
# WebSocket 最大连接数: domain_config.streaming.max_connections
# 流缓冲区大小: settings.stream_buffer_size (默认 100)
# CSI 缓冲区大小: settings.csi_buffer_size (默认 1000)
# 速率限制: settings.rate_limit_requests (默认 100/小时)
```

#### 6.2.3 超时边界

```python
# WebSocket ping 间隔: settings.websocket_ping_interval (默认 60s)
# WebSocket 超时: settings.websocket_timeout (默认 300s)
# 连接清理间隔: 5 分钟无响应视为 stale
# 校准过程: 固定 5 秒
```

### 6.3 改进建议

#### 6.3.1 架构改进

1. **路由版本控制**
   ```python
   # 建议实现 API 版本控制
   app.include_router(
       pose.router,
       prefix=f"{settings.api_prefix}/pose",
       tags=["Pose Estimation"],
       responses={404: {"description": "Not found"}}
   )
   ```

2. **WebSocket 广播优化**
   ```python
   # 建议使用 asyncio.gather 并行发送
   async def broadcast_parallel(self, data, ...):
       tasks = [
           self.send_to_client(client_id, data)
           for client_id in matching_clients
       ]
       results = await asyncio.gather(*tasks, return_exceptions=True)
   ```

3. **依赖注入缓存优化**
   ```python
   # 当前使用 @lru_cache()，建议添加 maxsize 限制
   @lru_cache(maxsize=1)
   def get_pose_service() -> PoseService:
       ...
   ```

#### 6.3.2 安全改进

1. **JWT 实现完善**
   ```python
   # 建议实现完整的 JWT 验证
   import jwt
   
   async def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
       try:
           payload = jwt.decode(credentials.credentials, SECRET_KEY, algorithms=[ALGORITHM])
           return payload
       except jwt.PyJWTError:
           raise HTTPException(status_code=401, detail="Invalid token")
   ```

2. **WebSocket 认证强化**
   ```python
   # 建议在 WebSocket 握手时验证 token
   async def websocket_pose_stream(websocket: WebSocket, token: Optional[str] = Query(None)):
       if settings.enable_authentication:
           user = await validate_websocket_token(token)
           if not user:
               await websocket.close(code=1008)
               return
   ```

#### 6.3.3 监控改进

1. **端点级指标**
   ```python
   # 建议添加端点调用统计
   from prometheus_client import Counter, Histogram
   
   pose_requests = Counter('pose_requests_total', 'Total pose requests')
   pose_latency = Histogram('pose_request_duration_seconds', 'Pose request latency')
   ```

2. **健康检查细化**
   ```python
   # 建议添加依赖服务健康检查超时
   async def health_check():
       try:
           await asyncio.wait_for(hw_health_check(), timeout=5.0)
       except asyncio.TimeoutError:
           return {"status": "degraded", "reason": "hardware check timeout"}
   ```

#### 6.3.4 测试改进

1. **当前测试文件**: `v1/tests/integration/test_api_endpoints.py`
   - 使用 "should_fail_initially" 命名模式，表明是 TDD 风格测试
   - 建议补充单元测试覆盖依赖注入和异常处理

2. **建议补充测试**
   ```python
   # WebSocket 连接测试
   async def test_websocket_connection():
       async with client.websocket_connect("/api/v1/stream/pose") as ws:
           await ws.send_json({"type": "ping"})
           response = await ws.receive_json()
           assert response["type"] == "pong"
   
   # 速率限制测试
   def test_rate_limiting():
       for _ in range(101):
           response = client.get("/api/v1/pose/current")
       assert response.status_code == 429
   ```

### 6.4 技术债务

| 项目 | 优先级 | 描述 |
|------|--------|------|
| mock_pose_data 条件分支 | 中 | 生产代码包含大量开发模式分支，建议分离到测试模块 |
| 硬编码配置 | 低 | 校准时间 (5秒)、清理阈值 (5分钟) 等应可配置 |
| 异常处理重复 | 低 | 各端点异常处理模式重复，建议统一异常处理器 |
| 文档字符串不完整 | 低 | 部分复杂函数缺少参数说明 |

---

## 7. 总结

`v1/src/api/routers/__init__.py` 是一个设计简洁但功能关键的模块，采用 Python 包初始化模式聚合三个核心路由模块。该文件本身代码量极少 (7 行)，但通过它所暴露的模块承载了 WiFi-DensePose 系统的全部 API 功能：

- **1306 行** 路由实现代码 (pose + stream + health)
- **18 个** HTTP 端点
- **2 个** WebSocket 端点
- **3 个** 核心服务依赖

该设计符合 FastAPI 最佳实践，保持了关注点分离，但在认证实现、WebSocket 性能和监控方面存在改进空间。
