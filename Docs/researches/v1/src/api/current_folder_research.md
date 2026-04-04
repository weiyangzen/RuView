# WiFi-DensePose API 模块研究文档

## 1. 场景与职责

### 1.1 定位
`v1/src/api` 是 WiFi-DensePose 系统的 FastAPI REST API 和 WebSocket 实时流服务端点实现。该模块作为系统的对外接口层，负责：

- 提供 RESTful API 供客户端查询姿态估计数据、系统状态和配置
- 通过 WebSocket 提供实时姿态数据流
- 实现身份验证和授权控制
- 实施速率限制以保护系统资源
- 提供健康检查和监控端点

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| 姿态数据查询 | 客户端通过 REST API 获取当前或历史的姿态估计数据 |
| 实时数据流 | 客户端通过 WebSocket 订阅实时姿态数据流 |
| 系统监控 | 运维人员通过健康检查端点监控系统状态 |
| 区域管理 | 查询和管理监控区域的占用情况和统计信息 |
| 系统校准 | 触发和执行姿态估计系统的校准流程 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                        客户端层                              │
│         (Web UI / Mobile App / Third-party Integration)      │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTP / WebSocket
┌───────────────────────────▼─────────────────────────────────┐
│                      API 层 (本模块)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Routers    │  │  Middleware  │  │  WebSocket Handlers│  │
│  │  (REST API)  │  │(Auth/RateLimit)│  │  (Streaming)     │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                     Service 层                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ PoseService  │  │ StreamService│  │ HardwareService  │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 REST API 端点

| 端点 | 方法 | 功能 | 认证要求 |
|------|------|------|----------|
| `/` | GET | API 根信息 | 公开 |
| `/api/v1/info` | GET | 详细 API 信息 | 公开 |
| `/api/v1/status` | GET | 系统状态 | 公开 |
| `/api/v1/metrics` | GET | 性能指标 | 公开 |
| `/health/health` | GET | 全面健康检查 | 公开 |
| `/health/ready` | GET | 就绪检查 | 公开 |
| `/health/live` | GET | 存活检查 | 公开 |
| `/health/version` | GET | 版本信息 | 公开 |
| `/api/v1/pose/current` | GET | 当前姿态估计 | 可选 |
| `/api/v1/pose/analyze` | POST | 自定义姿态分析 | 必需 |
| `/api/v1/pose/zones/{id}/occupancy` | GET | 区域占用情况 | 可选 |
| `/api/v1/pose/zones/summary` | GET | 所有区域摘要 | 可选 |
| `/api/v1/pose/historical` | POST | 历史数据查询 | 必需 |
| `/api/v1/pose/activities` | GET | 最近活动 | 可选 |
| `/api/v1/pose/calibrate` | POST | 触发校准 | 必需 |
| `/api/v1/pose/calibration/status` | GET | 校准状态 | 必需 |
| `/api/v1/pose/stats` | GET | 统计信息 | 可选 |
| `/api/v1/stream/status` | GET | 流状态 | 公开 |
| `/api/v1/stream/start` | POST | 启动流服务 | 必需 |
| `/api/v1/stream/stop` | POST | 停止流服务 | 必需 |
| `/api/v1/stream/clients` | GET | 连接客户端列表 | 必需 |
| `/api/v1/stream/broadcast` | POST | 广播消息 | 必需 |

### 2.2 WebSocket 端点

| 端点 | 功能 | 协议 |
|------|------|------|
| `/api/v1/stream/pose` | 实时姿态数据流 | WebSocket |
| `/api/v1/stream/events` | 实时事件流 | WebSocket |

### 2.3 中间件功能

| 中间件 | 功能 |
|--------|------|
| AuthMiddleware | JWT 令牌验证、用户身份识别 |
| RateLimitMiddleware | 滑动窗口速率限制、客户端阻断 |
| CORSMiddleware | 跨域资源共享处理 |
| TrustedHostMiddleware | 生产环境主机验证 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 Pydantic 请求/响应模型

**PoseEstimationRequest** (`v1/src/api/routers/pose.py:28-54`)
```python
class PoseEstimationRequest(BaseModel):
    zone_ids: Optional[List[str]]          # 指定分析区域
    confidence_threshold: Optional[float]  # 置信度阈值 (0.0-1.0)
    max_persons: Optional[int]             # 最大检测人数 (1-50)
    include_keypoints: bool = True         # 是否包含关键点
    include_segmentation: bool = False     # 是否包含分割掩码
```

**PersonPose** (`v1/src/api/routers/pose.py:57-79`)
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

**PoseEstimationResponse** (`v1/src/api/routers/pose.py:82-90`)
```python
class PoseEstimationResponse(BaseModel):
    timestamp: datetime
    frame_id: str
    persons: List[PersonPose]
    zone_summary: Dict[str, int]
    processing_time_ms: float
    metadata: Dict[str, Any]
```

#### 3.1.2 WebSocket 连接管理

**WebSocketConnection** (`v1/src/api/websocket/connection_manager.py:18-105`)
```python
class WebSocketConnection:
    websocket: WebSocket          # FastAPI WebSocket 对象
    client_id: str                # UUID 生成的客户端标识
    stream_type: str              # "pose" 或 "events"
    zone_ids: List[str]           # 订阅的区域列表
    config: Dict[str, Any]        # 客户端配置
    connected_at: datetime        # 连接时间
    last_ping: datetime           # 最后心跳时间
    message_count: int            # 发送消息计数
    is_active: bool               # 连接状态
```

**ConnectionManager** (`v1/src/api/websocket/connection_manager.py:108-461`)
```python
class ConnectionManager:
    connections: Dict[str, WebSocketConnection]
    connections_by_type: Dict[str, Set[str]]   # 按类型索引
    connections_by_zone: Dict[str, Set[str]]   # 按区域索引
    metrics: Dict[str, Any]                    # 连接指标
```

### 3.2 关键流程

#### 3.2.1 认证流程

```
┌─────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Client  │────▶│ AuthMiddleware   │────▶│ _extract_token  │
└─────────┘     └──────────────────┘     └─────────────────┘
                                                    │
                       ┌────────────────────────────┘
                       ▼
              ┌─────────────────┐
              │ _verify_token   │
              │ (JWT decode)    │
              └─────────────────┘
                       │
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ public_paths│ │protected_paths│ │  continue   │
│   (skip)    │ │  (require)   │ │  with user  │
└─────────────┘ └─────────────┘ └─────────────┘
```

**代码位置**: `v1/src/api/middleware/auth.py:50-116`

关键实现:
- 令牌提取支持: Authorization Header、Query Param、Cookie
- JWT 验证使用 `python-jose` 库
- 令牌黑名单机制 (`TokenBlacklist` 类)

#### 3.2.2 速率限制流程

```
┌─────────┐     ┌─────────────────────┐
│ Client  │────▶│ RateLimitMiddleware │
└─────────┘     └─────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│_is_exempt_path│ │_is_client_    │ │_check_rate_   │
│   (skip)      │ │  blocked      │ │  limits       │
└───────────────┘ └───────────────┘ └───────────────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    ▼                     ▼                     ▼
              ┌───────────┐        ┌───────────┐          ┌───────────┐
              │ general   │        │ path-     │          │  block    │
              │  limit    │        │ specific  │          │  client   │
              └───────────┘        └───────────┘          └───────────┘
```

**代码位置**: `v1/src/api/middleware/rate_limit.py:68-116`

关键实现:
- 滑动窗口算法 (`_check_limit`)
- 三级用户类型: anonymous、authenticated、admin
- 路径特定限制 (如 `/api/v1/pose/calibrate`: 1/5min)
- 违规超过 5 次自动阻断 5 分钟

#### 3.2.3 WebSocket 连接流程

```
Client          Server (websocket_pose_stream)
  │                       │
  │──── WebSocket ───────▶│
  │     Connection        │
  │                       │
  │◀──── accept() ────────│
  │                       │
  │◀── connection_estab ──│  ┌────────────────────────┐
  │     lished msg        │──│ connection_manager.    │
  │                       │  │ connect()              │
  │──── ping (loop) ────▶ │  └────────────────────────┘
  │                       │
  │◀── pose_data (stream) │  ┌────────────────────────┐
  │                       │──│ pose_stream_handler.   │
  │                       │  │ _stream_loop()         │
  │──── disconnect ─────▶ │  └────────────────────────┘
  │                       │
  │                       │── connection_manager.disconnect()
```

**代码位置**: `v1/src/api/routers/stream.py:68-153`

#### 3.2.4 依赖注入系统

**代码位置**: `v1/src/api/dependencies.py`

| 依赖函数 | 用途 | 缓存 |
|----------|------|------|
| `get_pose_service()` | 获取姿态估计服务 | `@lru_cache()` |
| `get_stream_service()` | 获取流服务 | `@lru_cache()` |
| `get_hardware_service()` | 获取硬件服务 | `@lru_cache()` |
| `get_current_user()` | 获取当前用户 | 无 |
| `get_current_active_user()` | 获取活跃用户 | 无 |
| `get_admin_user()` | 获取管理员用户 | 无 |
| `require_permission()` | 权限检查工厂 | 无 |
| `validate_zone_access()` | 区域访问验证 | 无 |
| `validate_router_access()` | 路由器访问验证 | 无 |

### 3.3 协议与接口

#### 3.3.1 REST API 协议

- **框架**: FastAPI
- **数据格式**: JSON
- **认证**: Bearer Token (JWT)
- **文档**: OpenAPI 3.0 (自动生成的 `/docs`, `/redoc`)

#### 3.3.2 WebSocket 协议

**客户端消息格式**:
```json
{
  "type": "ping" | "update_config" | "get_status",
  "config": {...},  // for update_config
  "timestamp": "2024-01-01T00:00:00Z"
}
```

**服务器消息格式**:
```json
{
  "type": "pose_data" | "pong" | "config_updated" | "error",
  "timestamp": "2024-01-01T00:00:00Z",
  "zone_id": "zone_1",
  "data": {
    "pose": {...},
    "confidence": 0.85,
    "activity": "standing"
  },
  "metadata": {...}
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
v1/src/api/
├── __init__.py                    # 包初始化
├── dependencies.py                # 依赖注入定义 (467 lines)
├── main.py                        # 应用主入口 (430 lines)
├── middleware/
│   ├── __init__.py
│   ├── auth.py                    # JWT 认证中间件 (303 lines)
│   └── rate_limit.py              # 速率限制中间件 (325 lines)
├── routers/
│   ├── __init__.py
│   ├── health.py                  # 健康检查端点 (421 lines)
│   ├── pose.py                    # 姿态估计端点 (420 lines)
│   └── stream.py                  # 流管理端点 (465 lines)
└── websocket/
    ├── __init__.py
    ├── connection_manager.py      # WebSocket 连接管理 (461 lines)
    └── pose_stream.py             # 姿态数据流处理 (384 lines)
```

### 4.2 关键代码路径

#### 4.2.1 应用启动流程

1. **入口**: `v1/src/api/main.py:421-430`
   ```python
   if __name__ == "__main__":
       uvicorn.run("src.api.main:app", ...)
   ```

2. **生命周期管理**: `v1/src/api/main.py:33-56`
   ```python
   @asynccontextmanager
   async def lifespan(app: FastAPI):
       # 初始化服务
       await initialize_services(app)
       # 启动后台任务
       await start_background_tasks(app)
       yield
       # 清理
       await cleanup_services(app)
   ```

3. **服务初始化**: `v1/src/api/main.py:59-91`
   - 初始化 HardwareService
   - 初始化 PoseService
   - 初始化 StreamService
   - 初始化 PoseStreamHandler

#### 4.2.2 请求处理流程

1. **中间件链** (按添加顺序逆序执行):
   - `log_requests` (`main.py:223-244`)
   - `RateLimitMiddleware` (`main.py:152-153`)
   - `AuthMiddleware` (`main.py:155-156`)
   - `CORSMiddleware` (`main.py:159-163`)

2. **路由分发**:
   - Health: `/health/*` (`main.py:248-252`)
   - Pose: `/api/v1/pose/*` (`main.py:254-258`)
   - Stream: `/api/v1/stream/*` (`main.py:260-264`)

3. **依赖解析**:
   - 服务依赖 → `dependencies.py:25-58`
   - 用户认证 → `dependencies.py:62-109`

#### 4.2.3 流处理流程

1. **流循环**: `v1/src/api/websocket/pose_stream.py:80-110`
   ```python
   async def _stream_loop(self):
       while self.is_streaming:
           pose_data = await self.pose_service.get_current_pose_data()
           await self._process_and_broadcast_pose_data(pose_data)
           await asyncio.sleep(1.0 / self.stream_config["fps"])
   ```

2. **数据广播**: `v1/src/api/websocket/pose_stream.py:140-173`
   - 准备广播数据
   - 调用 `connection_manager.broadcast()`
   - 按 stream_type 和 zone_ids 过滤

3. **连接管理**: `v1/src/api/websocket/connection_manager.py:230-264`
   - 获取匹配客户端
   - 发送数据
   - 清理失败连接

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|----------|------|------|
| Settings | `src.config.settings` | 配置管理 |
| DomainConfig | `src.config.domains` | 域配置 (Zone/Router) |
| PoseService | `src.services.pose_service` | 姿态估计业务逻辑 |
| StreamService | `src.services.stream_service` | 流服务业务逻辑 |
| HardwareService | `src.services.hardware_service` | 硬件接口服务 |

### 5.2 外部依赖

| 包 | 版本要求 | 用途 |
|----|----------|------|
| fastapi | >=0.100.0 | Web 框架 |
| uvicorn | >=0.23.0 | ASGI 服务器 |
| pydantic | >=2.0.0 | 数据验证 |
| python-jose | >=3.3.0 | JWT 处理 |
| python-multipart | >=0.0.6 | 表单解析 |
| websockets | >=11.0 | WebSocket 支持 |
| psutil | >=5.9.0 | 系统指标采集 |

### 5.3 配置依赖

**环境变量** (来自 `src/config/settings.py`):

```python
# 安全
secret_key: str                    # JWT 密钥
jwt_algorithm: str = "HS256"       # JWT 算法

# 速率限制
rate_limit_requests: int = 100
rate_limit_authenticated_requests: int = 1000
rate_limit_window: int = 3600

# 功能开关
enable_authentication: bool = True
enable_rate_limiting: bool = True
enable_websockets: bool = True
enable_real_time_processing: bool = True

# API 配置
api_prefix: str = "/api/v1"
host: str = "0.0.0.0"
port: int = 8000
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证实现不完整

**问题**: `dependencies.py:82-109` 中的 JWT 验证在生产环境抛出异常而非实际验证

```python
# 当前实现 (v1/src/api/dependencies.py:100-109)
if settings.is_development:
    raise HTTPException(...)

# 生产环境同样抛出异常
raise HTTPException(
    status_code=status.HTTP_401_UNAUTHORIZED,
    detail="JWT authentication is not configured..."
)
```

**风险**: 生产环境无法完成 JWT 认证
**建议**: 实现完整的 JWT 验证逻辑，集成外部身份提供商

#### 6.1.2 速率限制内存存储

**问题**: `rate_limit.py:28-29` 使用内存存储请求计数

```python
self.request_counts = defaultdict(lambda: deque())
self.blocked_clients = {}
```

**风险**: 
- 多实例部署时无法共享状态
- 内存无限增长 (虽有清理但非实时)

**建议**: 使用 Redis 等外部存储

#### 6.1.3 WebSocket 无身份验证

**问题**: `stream.py:84-93` WebSocket 连接仅检查 token 存在性，无实际验证

```python
if settings.enable_authentication and not token:
    await websocket.close(code=1008)
    return
```

**风险**: 攻击者可绕过认证
**建议**: 实现 WebSocket 握手时的完整 JWT 验证

### 6.2 边界条件

| 边界 | 限制 | 代码位置 |
|------|------|----------|
| 最大并发 WebSocket 连接 | 100 (配置) | `domains.py:205` |
| 历史数据查询范围 | 7 天 | `pose.py:255-260` |
| 置信度阈值范围 | 0.0 - 1.0 | `dependencies.py:386-391` |
| 分页大小上限 | 100 | `dependencies.py:335` |
| 流 FPS 范围 | 1 - 60 | `pose_stream.py:48` |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **完成 JWT 认证实现**
   - 实现 `dependencies.py:get_current_user()` 的完整 JWT 验证
   - 添加 Token 刷新机制
   - 集成外部身份提供商 (OAuth2/OIDC)

2. **生产就绪的速率限制**
   - 使用 Redis 存储请求计数
   - 实现分布式速率限制
   - 添加自适应速率限制策略

3. **WebSocket 安全加固**
   - 实现握手阶段的完整认证
   - 添加连接数限制 per-user
   - 实现心跳超时检测

#### 6.3.2 中优先级

4. **API 版本管理**
   - 当前仅支持 v1，需规划 v2 迁移策略
   - 添加版本弃用警告机制

5. **监控和可观测性**
   - 添加 OpenTelemetry 集成
   - 实现结构化日志 (JSON)
   - 添加分布式追踪

6. **性能优化**
   - WebSocket 消息批量发送
   - 姿态数据压缩传输
   - 连接池优化

#### 6.3.3 低优先级

7. **API 文档增强**
   - 添加更多使用示例
   - 实现交互式 API 控制台
   - 添加错误代码文档

8. **测试覆盖**
   - 当前测试多为 "should fail initially" 占位
   - 需要实现完整的集成测试

### 6.4 技术债务

| 位置 | 问题 | 严重程度 |
|------|------|----------|
| `auth.py:223-224` | TODO: 认证事件日志未实现 | 中 |
| `pose_service.py:387-404` | Mock 数据生成在生产代码中 | 中 |
| `stream.py:278-280` | 运行时间硬编码 | 低 |
| `health.py:226` | 就绪检查逻辑过于简单 | 中 |

---

## 7. 附录

### 7.1 测试文件映射

| 测试文件 | 覆盖范围 |
|----------|----------|
| `v1/tests/integration/test_api_endpoints.py` | REST API 端点测试 |
| `v1/tests/integration/test_authentication.py` | JWT 认证测试 |
| `v1/tests/integration/test_rate_limiting.py` | 速率限制测试 |
| `v1/tests/integration/test_websocket_streaming.py` | WebSocket 测试 |
| `v1/tests/fixtures/api_client.py` | 测试客户端工具 |

### 7.2 相关文档

- 配置文档: `v1/src/config/settings.py`, `v1/src/config/domains.py`
- 服务实现: `v1/src/services/pose_service.py`, `v1/src/services/stream_service.py`
- 应用工厂: `v1/src/app.py`

---

*文档生成时间: 2026-04-05*
*研究范围: v1/src/api 目录及其直接依赖*
*执行器: kimi (k2p5)*
