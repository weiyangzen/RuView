# WebSocket 模块深度研究文档

> **研究范围**: `v1/src/api/websocket/`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

WebSocket 模块是 WiFi-DensePose API 的**实时数据流核心组件**，负责：

1. **双向实时通信**: 在服务器与客户端之间建立持久连接，实现低延迟的姿态数据推送
2. **多客户端管理**: 支持多区域、多类型的并发流订阅
3. **流数据分发**: 将 Pose 估计结果广播给订阅的客户端
4. **连接生命周期管理**: 处理连接建立、保活、断开清理

### 1.2 业务场景

| 场景 | 描述 | 涉及组件 |
|------|------|----------|
| 实时监控 | 用户通过 Web UI 查看各区域的实时人体姿态 | `PoseStreamHandler` + `ConnectionManager` |
| 事件订阅 | 订阅特定事件（如跌倒检测、入侵警报） | `websocket_events_stream` |
| 历史数据回放 | 按需获取指定时间段的历史姿态数据 | `send_historical_data` |
| 系统监控 | 管理员查看连接状态、性能指标 | `/api/v1/stream/status` |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                        客户端 (Browser/App)                   │
└──────────────────────┬──────────────────────────────────────┘
                       │ WebSocket (ws://)
┌──────────────────────▼──────────────────────────────────────┐
│  v1/src/api/routers/stream.py                                │
│  ├── websocket_pose_stream()    # /api/v1/stream/pose        │
│  └── websocket_events_stream()  # /api/v1/stream/events      │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│  v1/src/api/websocket/                                       │
│  ├── connection_manager.py  ← 连接状态管理                   │
│  └── pose_stream.py         ← 业务流逻辑                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│  v1/src/services/                                            │
│  ├── pose_service.py        ← 姿态估计服务                   │
│  └── stream_service.py      ← 流管理服务                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 ConnectionManager - 连接管理器

**核心职责**: 统一管理所有 WebSocket 连接的生命周期

| 功能点 | 目的 | 关键方法 |
|--------|------|----------|
| 连接注册 | 为新客户端分配唯一 ID 并建立索引 | `connect()` |
| 多维度索引 | 支持按 stream_type 和 zone_id 快速过滤 | `connections_by_type`, `connections_by_zone` |
| 定向广播 | 根据过滤条件精准推送数据 | `broadcast()` |
| 连接保活 | 定期 ping 检测，清理死连接 | `ping_clients()`, `cleanup_inactive_connections()` |
| 优雅关闭 | 应用关闭时清理所有连接 | `shutdown()` |

### 2.2 PoseStreamHandler - 姿态流处理器

**核心职责**: 将 Pose 服务的数据转换为流式推送

| 功能点 | 目的 | 关键方法 |
|--------|------|----------|
| 流控制 | 启动/停止数据流循环 | `start_streaming()`, `stop_streaming()` |
| 数据转换 | 将原始 Pose 数据转换为 WebSocket 消息格式 | `_process_and_broadcast_pose_data()` |
| 订阅管理 | 处理客户端的个性化订阅配置 | `handle_client_subscription()` |
| 历史数据 | 支持按需查询历史数据 | `send_historical_data()` |
| 配置热更新 | 运行时调整流参数（FPS、置信度阈值） | `update_stream_config()` |

### 2.3 Stream Router - 流路由端点

**核心职责**: 暴露 WebSocket 端点和 HTTP 管理接口

| 端点 | 类型 | 功能 |
|------|------|------|
| `/api/v1/stream/pose` | WebSocket | 实时姿态数据流 |
| `/api/v1/stream/events` | WebSocket | 实时事件流 |
| `/api/v1/stream/status` | HTTP GET | 获取流服务状态 |
| `/api/v1/stream/start` | HTTP POST | 启动流服务（需认证） |
| `/api/v1/stream/stop` | HTTP POST | 停止流服务（需认证） |
| `/api/v1/stream/clients` | HTTP GET | 获取连接客户端列表 |
| `/api/v1/stream/broadcast` | HTTP POST | 向客户端广播消息 |

---

## 3. 具体技术实现

### 3.1 关键数据结构与协议

#### 3.1.1 WebSocketConnection 连接对象

```python
class WebSocketConnection:
    """单个 WebSocket 连接的元数据封装"""
    
    # 核心属性
    websocket: WebSocket          # FastAPI WebSocket 对象
    client_id: str                # UUID 生成的唯一标识
    stream_type: str              # "pose" | "events"
    zone_ids: List[str]           # 订阅的区域列表（空表示全部）
    config: Dict[str, Any]        # 客户端配置（FPS、置信度等）
    
    # 状态追踪
    connected_at: datetime        # 连接建立时间
    last_ping: datetime           # 最后心跳时间
    message_count: int            # 已发送消息计数
    is_active: bool               # 连接活跃状态
```

#### 3.1.2 ConnectionManager 索引结构

```python
class ConnectionManager:
    """使用多重索引实现高效查询"""
    
    connections: Dict[str, WebSocketConnection]           # client_id → connection
    connections_by_type: Dict[str, Set[str]]              # stream_type → client_ids
    connections_by_zone: Dict[str, Set[str]]              # zone_id → client_ids
    
    metrics: Dict[str, Any]                               # 全局统计信息
    _cleanup_task: Optional[asyncio.Task]                 # 后台清理任务
```

#### 3.1.3 消息协议格式

**客户端 → 服务器**:

| 消息类型 | 格式 | 说明 |
|----------|------|------|
| ping | `{"type": "ping"}` | 心跳请求 |
| update_config | `{"type": "update_config", "config": {...}}` | 更新订阅配置 |
| get_status | `{"type": "get_status"}` | 查询连接状态 |

**服务器 → 客户端**:

| 消息类型 | 格式 | 说明 |
|----------|------|------|
| connection_established | `{"type": "connection_established", "client_id": "...", "config": {...}}` | 连接确认 |
| pose_data | `{"type": "pose_data", "timestamp": "...", "zone_id": "...", "data": {...}}` | 姿态数据 |
| pong | `{"type": "pong", "timestamp": "..."}` | 心跳响应 |
| config_updated | `{"type": "config_updated", "config": {...}}` | 配置更新确认 |
| error | `{"type": "error", "message": "..."}` | 错误通知 |

### 3.2 关键流程实现

#### 3.2.1 连接建立流程

```
┌─────────────┐     ┌─────────────────────┐     ┌──────────────────┐
│   Client    │────▶│ websocket_pose_stream│────▶│ connection_manager│
└─────────────┘     └─────────────────────┘     └──────────────────┘
       │                      │                          │
       │  1. WebSocket Upgrade │                          │
       │─────────────────────▶│                          │
       │                      │                          │
       │                      │  2. await websocket.accept()         │
       │                      │──────────────────────────▶│
       │                      │                          │
       │                      │  3. Parse zone_ids, min_confidence   │
       │                      │  4. await connection_manager.connect()│
       │                      │──────────────────────────▶│
       │                      │                          │
       │                      │  5. Create WebSocketConnection       │
       │                      │  6. Update indexes (by_type, by_zone)│
       │                      │  7. Return client_id                 │
       │                      │◀─────────────────────────│
       │                      │                          │
       │  8. Send connection_established                    │
       │◀─────────────────────│                          │
       │                      │                          │
       │  9. Enter message loop                             │
       │                      │                          │
```

**代码路径**: `v1/src/api/routers/stream.py:68-153`

#### 3.2.2 数据广播流程

```python
# v1/src/api/websocket/pose_stream.py:140-173
async def _broadcast_pose_data(self, pose_data: PoseStreamData):
    """广播姿态数据到匹配的客户端"""
    
    # 1. 构造广播消息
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
    
    # 2. 调用 ConnectionManager 广播
    sent_count = await self.connection_manager.broadcast(
        data=broadcast_data,
        stream_type="pose",                    # 过滤 stream_type
        zone_ids=[pose_data.zone_id]           # 过滤 zone_id
    )
```

#### 3.2.3 连接匹配算法

```python
# v1/src/api/websocket/connection_manager.py:332-368
def _get_matching_clients(
    self,
    stream_type: Optional[str] = None,
    zone_ids: Optional[List[str]] = None,
    **filters
) -> List[str]:
    """高效的多维度过滤算法"""
    
    candidates = set(self.connections.keys())
    
    # 1. 按 stream_type 过滤（使用预建索引）
    if stream_type:
        type_clients = self.connections_by_type.get(stream_type, set())
        candidates &= type_clients
    
    # 2. 按 zone_ids 过滤（使用预建索引）
    if zone_ids:
        zone_clients = set()
        for zone_id in zone_ids:
            zone_clients.update(self.connections_by_zone.get(zone_id, set()))
        
        # 包含监听所有区域的客户端（zone_ids 为空）
        all_zone_clients = {
            client_id for client_id, conn in self.connections.items()
            if not conn.zone_ids
        }
        zone_clients.update(all_zone_clients)
        candidates &= zone_clients
    
    # 3. 按其他过滤条件过滤
    matching_clients = []
    for client_id in candidates:
        connection = self.connections[client_id]
        if connection.is_active and connection.matches_filter(**filters):
            matching_clients.append(client_id)
    
    return matching_clients
```

#### 3.2.4 流循环实现

```python
# v1/src/api/websocket/pose_stream.py:80-110
async def _stream_loop(self):
    """主数据流循环 - 固定频率轮询 Pose 服务"""
    
    try:
        while self.is_streaming:
            # 1. 获取当前姿态数据
            pose_data = await self.pose_service.get_current_pose_data()
            
            if pose_data:
                # 2. 处理并广播
                await self._process_and_broadcast_pose_data(pose_data)
            
            # 3. 控制流速率（基于配置的 FPS）
            await asyncio.sleep(1.0 / self.stream_config["fps"])
            
    except asyncio.CancelledError:
        logger.info("Pose streaming loop cancelled")
    except Exception as e:
        logger.error(f"Fatal error in pose streaming loop: {e}")
    finally:
        self.is_streaming = False
```

#### 3.2.5 后台清理任务

```python
# v1/src/api/websocket/connection_manager.py:423-442
def _start_cleanup_task(self):
    """启动后台清理任务"""
    
    async def cleanup_loop():
        while True:
            try:
                await asyncio.sleep(60)  # 每分钟执行
                
                # 1. 清理不活跃连接（5分钟无 ping）
                await self.cleanup_inactive_connections()
                
                # 2. 每2分钟发送一次 ping
                if datetime.utcnow().minute % 2 == 0:
                    await self.ping_clients()
                    
            except Exception as e:
                logger.error(f"Error in cleanup task: {e}")
    
    self._cleanup_task = asyncio.create_task(cleanup_loop())
```

### 3.3 配置参数

| 参数 | 默认值 | 范围 | 说明 |
|------|--------|------|------|
| `fps` | 30 | 1-60 | 数据流帧率 |
| `min_confidence` | 0.5 | 0.0-1.0 | 最小置信度阈值 |
| `buffer_size` | 100 | 10-1000 | 历史数据缓冲区大小 |
| `include_metadata` | True | bool | 是否包含元数据 |
| `websocket_ping_interval` | 60 | >0 | Ping 间隔（秒）|
| `websocket_timeout` | 300 | >0 | 连接超时（秒）|

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 核心类/函数 | 职责 |
|------|------|-------------|------|
| `v1/src/api/websocket/__init__.py` | 8 | `ConnectionManager`, `PoseStreamHandler` | 模块导出 |
| `v1/src/api/websocket/connection_manager.py` | 461 | `WebSocketConnection`, `ConnectionManager` | 连接管理 |
| `v1/src/api/websocket/pose_stream.py` | 384 | `PoseStreamHandler`, `PoseStreamData` | 流处理 |
| `v1/src/api/routers/stream.py` | 465 | `websocket_pose_stream()`, `websocket_events_stream()` | 端点定义 |

### 4.2 依赖文件

| 文件 | 与 WebSocket 关系 |
|------|-------------------|
| `v1/src/api/main.py` | 初始化 `PoseStreamHandler`，生命周期管理 |
| `v1/src/api/dependencies.py` | WebSocket 认证依赖 `get_websocket_user()` |
| `v1/src/services/pose_service.py` | 提供 `get_current_pose_data()` 数据源 |
| `v1/src/services/stream_service.py` | 备用流服务实现 |
| `v1/src/config/settings.py` | WebSocket 配置参数 |
| `v1/src/config/domains.py` | 区域配置 `StreamingConfig` |

### 4.3 测试文件

| 文件 | 测试范围 |
|------|----------|
| `v1/tests/integration/test_websocket_streaming.py` | WebSocket 集成测试（419行）|
| `v1/tests/fixtures/api_client.py` | MockWebSocketClient 测试工具 |
| `v1/scripts/test_websocket_streaming.py` | 手动测试脚本 |

### 4.4 关键代码行号索引

```
v1/src/api/websocket/connection_manager.py
├── WebSocketConnection .......................... L18-105
│   ├── __init__ ................................. L21-37
│   ├── send_json/send_text ...................... L39-57
│   └── matches_filter ........................... L67-91
│
├── ConnectionManager ............................ L108-458
│   ├── __init__ ................................. L111-123
│   ├── connect .................................. L125-164
│   ├── disconnect ............................... L166-199
│   ├── broadcast ................................ L230-264
│   ├── _get_matching_clients .................... L332-368
│   ├── ping_clients ............................. L370-389
│   ├── cleanup_inactive_connections ............. L391-414
│   └── shutdown ................................. L444-457
│
└── connection_manager (全局实例) ................. L461

v1/src/api/websocket/pose_stream.py
├── PoseStreamData (Pydantic Model) .............. L21-29
├── PoseStreamHandler ............................ L32-383
│   ├── __init__ ................................. L35-52
│   ├── start_streaming/stop_streaming ........... L54-78
│   ├── _stream_loop ............................. L80-110
│   ├── _process_and_broadcast_pose_data ......... L112-138
│   ├── _broadcast_pose_data ..................... L140-173
│   ├── handle_client_subscription ............... L175-205
│   ├── send_historical_data ..................... L213-270
│   └── update_stream_config ..................... L311-338

v1/src/api/routers/stream.py
├── websocket_pose_stream ........................ L68-153
├── websocket_events_stream ...................... L155-228
├── handle_websocket_message ..................... L230-264
└── HTTP endpoints ............................... L267-465
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
┌────────────────────────────────────────────────────────────────┐
│                    WebSocket 模块依赖图                          │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌─────────────────┐     ┌─────────────────┐                   │
│  │  stream.py      │────▶│  ConnectionManager                    │
│  │  (WebSocket     │     │  (连接管理)      │                   │
│  │   endpoints)    │     └────────┬────────┘                   │
│  └─────────────────┘              │                            │
│           │                       ▼                            │
│           │              ┌─────────────────┐                   │
│           │              │  PoseStreamHandler                    │
│           │              │  (流处理)        │                   │
│           │              └────────┬────────┘                   │
│           │                       │                            │
│           ▼                       ▼                            │
│  ┌─────────────────┐     ┌─────────────────┐                   │
│  │  Auth Middleware │     │  PoseService    │                   │
│  │  (Token验证)     │     │  (姿态数据源)     │                   │
│  └─────────────────┘     └─────────────────┘                   │
│           │                       │                            │
│           ▼                       ▼                            │
│  ┌─────────────────┐     ┌─────────────────┐                   │
│  │  Settings       │     │  DomainConfig   │                   │
│  │  (配置参数)      │     │  (区域配置)      │                   │
│  └─────────────────┘     └─────────────────┘                   │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### 5.2 FastAPI 集成

**应用生命周期集成** (`v1/src/api/main.py`):

```python
# L74-85: 初始化时创建 PoseStreamHandler
pose_stream_handler = PoseStreamHandler(
    connection_manager=connection_manager,
    pose_service=pose_service,
    stream_service=stream_service
)
app.state.pose_stream_handler = pose_stream_handler

# L103-105: 启动时开启流
if settings.enable_real_time_processing:
    await pose_stream_handler.start_streaming()

# L118-122: 关闭时清理
if hasattr(app.state, 'pose_stream_handler'):
    await app.state.pose_stream_handler.shutdown()
await connection_manager.shutdown()
```

### 5.3 认证集成

**WebSocket Token 验证** (`v1/src/api/dependencies.py:409-438`):

```python
async def get_websocket_user(websocket_token: Optional[str] = None):
    """WebSocket 连接专用认证"""
    settings = get_settings()
    
    if not settings.enable_authentication:
        return None
    
    if not websocket_token:
        return None
    
    # 生产环境需要配置 JWT_SECRET_KEY 和 JWT_ALGORITHM
    # 当前实现：未配置时拒绝所有 token（安全默认）
    logger.warning("WebSocket token validation requires JWT configuration. Rejecting token.")
    return None
```

**注意**: WebSocket 认证当前为**占位实现**，需要配置 JWT 环境变量后才能正常工作。

### 5.4 与 Sensing 模块的关系

项目存在**两个独立的 WebSocket 实现**：

| 模块 | 路径 | 用途 | 端口 |
|------|------|------|------|
| API WebSocket | `v1/src/api/websocket/` | 姿态数据流（DensePose） | 8000 (HTTP服务器) |
| Sensing WebSocket | `v1/src/sensing/ws_server.py` | RSSI/CSI 原始数据流 | 8765 (独立服务器) |

**区别**:
- API WebSocket 处理**高层姿态估计结果**（人体关键点、活动识别）
- Sensing WebSocket 处理**底层信号数据**（RSSI、CSI 子载波幅度）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证缺失风险

**风险等级**: 🔴 **高**

**问题**: WebSocket 认证为占位实现，任何提供 token 的客户端都会被拒绝（开发模式）或未验证（生产模式）。

**代码位置**: `v1/src/api/dependencies.py:424-438`

```python
if settings.is_development:
    logger.warning("...Rejecting...")  # 直接拒绝
    return None

# 生产环境同样拒绝
logger.warning("WebSocket token validation requires JWT configuration. Rejecting token.")
return None
```

**影响**: 攻击者可轻易建立 WebSocket 连接，消耗服务器资源。

**缓解措施**:
1. 立即配置 `JWT_SECRET_KEY` 和 `JWT_ALGORITHM` 环境变量
2. 实现完整的 JWT 验证逻辑
3. 添加连接数限制（已由 `max_connections` 配置支持）

#### 6.1.2 内存泄漏风险

**风险等级**: 🟡 **中**

**问题**: `ConnectionManager` 使用内存存储连接状态，无持久化：

```python
# v1/src/api/websocket/connection_manager.py:112-114
self.connections: Dict[str, WebSocketConnection] = {}
self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)
self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)
```

**场景**: 大量客户端同时连接（>1000）可能导致内存压力。

**缓解措施**:
- 配置 `max_connections` 限制（`v1/src/config/domains.py:205` 默认 100）
- 定期清理任务已实施（每 60 秒）

#### 6.1.3 异常客户端阻塞风险

**风险等级**: 🟡 **中**

**问题**: `broadcast()` 中的顺序发送可能阻塞：

```python
# v1/src/api/websocket/connection_manager.py:249-262
for client_id in matching_clients:
    try:
        success = await self.send_to_client(client_id, data)  # 顺序执行
        # 如果某个客户端网络延迟高，会阻塞后续客户端
```

**缓解措施**:
- 考虑使用 `asyncio.gather()` 并行发送
- 添加发送超时控制

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| 客户端同时订阅多个 zone | 支持，通过 zone_ids 列表 | 已实现 |
| 客户端 zone_ids 为空 | 视为订阅所有区域 | 已实现 |
| 流 FPS 设置为 0 | 会导致 ZeroDivisionError | 应添加参数校验 |
| 连接突然断开 | 下次广播时清理 | 依赖异常捕获，可优化 |
| 历史数据查询范围过大 | 未在 WebSocket 层限制 | 应添加 limit 校验 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **完成 WebSocket 认证实现**
   ```python
   # 建议实现 (v1/src/api/dependencies.py)
   async def get_websocket_user(websocket_token: Optional[str] = None):
       if not settings.enable_authentication:
           return None
       if not websocket_token:
           return None
       
       try:
           payload = jwt.decode(
               websocket_token,
               settings.secret_key,
               algorithms=[settings.jwt_algorithm]
           )
           return {"id": payload["sub"], ...}
       except JWTError:
           return None
   ```

2. **添加广播超时控制**
   ```python
   # v1/src/api/websocket/connection_manager.py
   async def send_to_client(self, client_id: str, data: Dict[str, Any], timeout: float = 5.0) -> bool:
       try:
           await asyncio.wait_for(
               connection.send_json(data),
               timeout=timeout
           )
           return True
       except asyncio.TimeoutError:
           connection.is_active = False
           return False
   ```

3. **实现连接数软限制**
   ```python
   # 在 connect() 中添加
   if len(self.connections) >= self.max_connections:
       raise HTTPException(status_code=503, detail="Connection limit reached")
   ```

#### 6.3.2 中优先级

4. **支持二进制消息帧**
   - 当前仅支持 JSON 文本消息
   - 姿态数据量大时，二进制帧（MessagePack）可减少 50%+ 带宽

5. **添加流控机制**
   - 实现背压（backpressure）处理
   - 客户端处理慢时自动降速或丢弃帧

6. **持久化订阅状态**
   - 使用 Redis 存储连接状态，支持多实例部署

#### 6.3.3 低优先级

7. **协议升级**: 考虑迁移到 Socket.IO 或 gRPC Streaming 以获得更完善的实时通信特性

8. **监控增强**: 添加 WebSocket 专用指标（连接建立时延、消息队列深度等）

### 6.4 测试覆盖建议

当前测试主要使用 Mock，建议增加：

1. **端到端测试**: 使用真实 WebSocket 客户端连接测试服务器
2. **压力测试**: 模拟 1000+ 并发连接
3. **故障注入测试**: 模拟网络分区、客户端异常断开
4. **长时间稳定性测试**: 验证 7x24 小时运行的稳定性

---

## 附录：相关配置参考

### 环境变量

```bash
# WebSocket 配置
WEBSOCKET_PING_INTERVAL=60
WEBSOCKET_TIMEOUT=300
MAX_WEBSOCKET_CONNECTIONS=100

# 流配置
STREAM_FPS=30
STREAM_BUFFER_SIZE=100

# 认证配置（必须设置才能启用 WebSocket 认证）
JWT_SECRET_KEY=your-secret-key
JWT_ALGORITHM=HS256
```

### 配置类映射

| 配置项 | Settings 类 | DomainConfig 类 |
|--------|-------------|-----------------|
| websocket_ping_interval | `v1/src/config/settings.py:101` | - |
| websocket_timeout | `v1/src/config/settings.py:102` | - |
| stream_fps | `v1/src/config/settings.py:99` | - |
| streaming.max_connections | - | `v1/src/config/domains.py:205` |
| streaming.fps | - | `v1/src/config/domains.py:190` |
| streaming.buffer_size | - | `v1/src/config/domains.py:195` |

---

*文档结束*
