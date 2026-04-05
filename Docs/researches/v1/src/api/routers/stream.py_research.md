# v1/src/api/routers/stream.py 研究文档

## 场景与职责

该文件实现 WiFi-DensePose API 的实时数据流功能，提供 WebSocket 连接用于姿态数据和事件的实时推送，以及 HTTP 端点用于流服务管理。

**核心职责：**
- WebSocket 实时姿态数据流（/pose）
- WebSocket 实时事件流（/events）
- 流服务状态管理（/status, /start, /stop）
- 客户端连接管理（/clients, /clients/{client_id}）
- 消息广播（/broadcast）
- 流性能指标（/metrics）

## 功能点目的

| 端点 | 方法 | 类型 | 认证 | 目的 |
|------|------|------|------|------|
| `/pose` | WebSocket | WS | 可选(token) | 实时姿态数据流 |
| `/events` | WebSocket | WS | 可选(token) | 实时事件流 |
| `/status` | GET | HTTP | 无 | 获取流服务状态 |
| `/start` | POST | HTTP | 必需 | 启动流服务 |
| `/stop` | POST | HTTP | 必需 | 停止流服务 |
| `/clients` | GET | HTTP | 必需 | 获取已连接客户端列表 |
| `/clients/{client_id}` | DELETE | HTTP | 必需 | 断开指定客户端 |
| `/broadcast` | POST | HTTP | 必需 | 广播消息到客户端 |
| `/metrics` | GET | HTTP | 无 | 获取流性能指标 |

## 具体技术实现

### 关键流程

#### 1. WebSocket 姿态数据流 (/pose)

```python
@router.websocket("/pose")
async def websocket_pose_stream(
    websocket: WebSocket,
    zone_ids: Optional[str] = Query(None),  # 逗号分隔
    min_confidence: float = Query(0.5, ge=0.0, le=1.0),
    max_fps: int = Query(30, ge=1, le=60),
    token: Optional[str] = Query(None)
):
    # 1. 接受 WebSocket 连接
    await websocket.accept()
    
    # 2. 认证检查（如启用）
    if settings.enable_authentication and not token:
        await websocket.send_json({"type": "error", "message": "Authentication token required"})
        await websocket.close(code=1008)
        return
    
    # 3. 解析 zone_ids 参数
    zone_list = [zone.strip() for zone in zone_ids.split(",") if zone.strip()]
    
    # 4. 注册到连接管理器
    client_id = await connection_manager.connect(
        websocket=websocket,
        stream_type="pose",
        zone_ids=zone_list,
        min_confidence=min_confidence,
        max_fps=max_fps
    )
    
    # 5. 发送连接确认
    await websocket.send_json({
        "type": "connection_established",
        "client_id": client_id,
        "timestamp": datetime.utcnow().isoformat(),
        "config": {...}
    })
    
    # 6. 消息循环处理客户端消息
    while True:
        message = await websocket.receive_text()
        data = json.loads(message)
        await handle_websocket_message(client_id, data, websocket)
```

#### 2. WebSocket 消息处理

```python
async def handle_websocket_message(client_id: str, data: Dict[str, Any], websocket: WebSocket):
    message_type = data.get("type")
    
    if message_type == "ping":
        # 心跳响应
        await websocket.send_json({"type": "pong", "timestamp": ...})
    
    elif message_type == "update_config":
        # 更新客户端配置
        config = data.get("config", {})
        await connection_manager.update_client_config(client_id, config)
        await websocket.send_json({"type": "config_updated", ...})
    
    elif message_type == "get_status":
        # 获取当前状态
        status = await connection_manager.get_client_status(client_id)
        await websocket.send_json({"type": "status", ...})
    
    else:
        await websocket.send_json({"type": "error", "message": "Unknown message type"})
```

#### 3. 流服务管理

```python
@router.post("/start")
async def start_streaming(
    stream_service: StreamService = Depends(get_stream_service),
    current_user: Dict = Depends(require_auth)
):
    # 1. 检查是否已在运行
    if await stream_service.is_active():
        return {"message": "Streaming service is already active"}
    
    # 2. 启动服务
    await stream_service.start()

@router.post("/stop")
async def stop_streaming(...):
    # 1. 停止流服务
    await stream_service.stop()
    # 2. 断开所有 WebSocket 连接
    await connection_manager.disconnect_all()
```

#### 4. 消息广播

```python
@router.post("/broadcast")
async def broadcast_message(
    message: Dict[str, Any],
    stream_type: Optional[str] = Query(None),
    zone_ids: Optional[List[str]] = Query(None),
    current_user: Dict = Depends(require_auth)
):
    # 添加元数据
    broadcast_data = {
        **message,
        "broadcast_timestamp": datetime.utcnow().isoformat(),
        "sender": current_user["id"]
    }
    
    # 广播到匹配客户端
    sent_count = await connection_manager.broadcast(
        data=broadcast_data,
        stream_type=stream_type,
        zone_ids=zone_ids
    )
```

### 数据结构

#### StreamSubscriptionRequest (Pydantic Model)
```python
class StreamSubscriptionRequest(BaseModel):
    zone_ids: Optional[List[str]] = None
    stream_types: List[str] = ["pose_data"]
    min_confidence: float = Field(0.5, ge=0.0, le=1.0)
    max_fps: int = Field(30, ge=1, le=60)
    include_metadata: bool = True
```

#### StreamStatus (Pydantic Model)
```python
class StreamStatus(BaseModel):
    is_active: bool
    connected_clients: int
    streams: List[Dict[str, Any]]
    uptime_seconds: float
```

### WebSocket 消息协议

**客户端 → 服务器：**
```json
{"type": "ping"}
{"type": "update_config", "config": {"min_confidence": 0.8}}
{"type": "get_status"}
```

**服务器 → 客户端：**
```json
{"type": "connection_established", "client_id": "...", "timestamp": "...", "config": {...}}
{"type": "pong", "timestamp": "..."}
{"type": "config_updated", "timestamp": "...", "config": {...}}
{"type": "status", "timestamp": "...", "status": {...}}
{"type": "error", "message": "..."}
```

### WebSocket 关闭码

| 码 | 含义 | 使用场景 |
|----|------|----------|
| 1008 | Policy Violation | 认证失败 |

## 关键代码路径与文件引用

### 依赖注入

```python
from src.api.dependencies import (
    get_stream_service,
    get_pose_service,
    get_current_user_ws,
    require_auth
)
from src.api.websocket.connection_manager import connection_manager
from src.services.stream_service import StreamService
from src.services.pose_service import PoseService
```

### 调用关系图

```
stream.py
├── WebSocket /pose
│   ├── connection_manager.connect()
│   ├── connection_manager.update_client_config()
│   ├── connection_manager.get_client_status()
│   └── connection_manager.disconnect()
├── WebSocket /events
│   └── connection_manager.connect()
├── HTTP /status
│   ├── stream_service.get_status()
│   └── connection_manager.get_connection_stats()
├── HTTP /start
│   └── stream_service.start()
├── HTTP /stop
│   ├── stream_service.stop()
│   └── connection_manager.disconnect_all()
├── HTTP /clients
│   └── connection_manager.get_connected_clients()
├── HTTP /clients/{client_id}
│   └── connection_manager.disconnect()
├── HTTP /broadcast
│   └── connection_manager.broadcast()
└── HTTP /metrics
    └── connection_manager.get_metrics()
```

### ConnectionManager 交互

```python
# 全局连接管理器实例
from src.api.websocket.connection_manager import connection_manager

# 主要方法
await connection_manager.connect(websocket, stream_type, zone_ids, **config)
await connection_manager.disconnect(client_id)
await connection_manager.disconnect_all()
await connection_manager.broadcast(data, stream_type, zone_ids)
await connection_manager.update_client_config(client_id, config)
await connection_manager.get_client_status(client_id)
await connection_manager.get_connected_clients()
await connection_manager.get_connection_stats()
await connection_manager.get_metrics()
```

### 测试引用

- `v1/tests/integration/test_websocket_streaming.py`: WebSocket 流测试
- `v1/tests/integration/test_streaming_pipeline.py`: 流管道测试

## 依赖与外部交互

### 外部库依赖

| 库 | 用途 |
|----|------|
| `fastapi` | APIRouter、WebSocket、WebSocketDisconnect、Depends、HTTPException、Query |
| `pydantic` | BaseModel、Field 用于请求验证 |

### 项目内部依赖

| 模块 | 用途 |
|------|------|
| `src.api.dependencies` | 依赖注入（服务获取、认证） |
| `src.api.websocket.connection_manager` | WebSocket 连接管理 |
| `src.services.stream_service` | StreamService 类型提示 |
| `src.services.pose_service` | PoseService 类型提示 |

### 服务依赖（运行时）

- `StreamService`: 流服务状态管理
- `PoseService`: 姿态数据获取（WebSocket 流推送时）
- `ConnectionManager`: WebSocket 连接生命周期管理

## 风险、边界与改进建议

### 当前风险

1. **WebSocket 认证绕过**: token 通过 Query 参数传递，可能出现在日志中
   ```python
   token: Optional[str] = Query(None)  # 可能泄露在 URL 中
   ```

2. **无连接数限制**: 未限制最大并发 WebSocket 连接数

3. **消息大小无限制**: 未设置 WebSocket 消息大小限制

4. **广播性能问题**: 广播循环为串行执行，客户端多时延迟增加
   ```python
   for client_id in matching_clients:
       await self.send_to_client(client_id, data)  # 串行
   ```

5. **zone_ids 解析重复**: 每个 WebSocket 连接都重新解析 zone_ids 字符串

6. **无心跳超时**: 依赖客户端发送 ping，无服务端主动检测

### 边界情况

1. **重复启动**: /start 检查 `is_active()` 避免重复启动
2. **客户端不存在**: /clients/{client_id} 返回 404
3. **空广播**: 无匹配客户端时返回 sent_count=0
4. **WebSocket 断开**: WebSocketDisconnect 异常处理连接清理

### 改进建议

1. **安全认证改进**:
   ```python
   # 使用子协议传递 token
   @router.websocket("/pose")
   async def websocket_pose_stream(
       websocket: WebSocket,
       subprotocols: List[str] = Query(None)  # 从子协议解析 token
   ):
       token = extract_token_from_subprotocol(subprotocols)
   ```

2. **连接数限制**:
   ```python
   MAX_WS_CONNECTIONS = 1000
   
   async def connect(...):
       if len(self.connections) >= MAX_WS_CONNECTIONS:
           await websocket.close(code=1013)  # Try Again Later
           return
   ```

3. **并行广播**:
   ```python
   import asyncio
   
   async def broadcast_parallel(self, data, clients):
       tasks = [
           self.send_to_client(client_id, data)
           for client_id in clients
       ]
       results = await asyncio.gather(*tasks, return_exceptions=True)
       return sum(1 for r in results if r is True)
   ```

4. **服务端心跳**:
   ```python
   async def heartbeat_loop(self):
       while True:
           await asyncio.sleep(30)
           await self.ping_clients()
           # 检测超时客户端并断开
   ```

5. **消息压缩**:
   ```python
   # 启用 WebSocket 压缩
   await websocket.accept(
       subprotocol=None,
       headers=None,
       compress=True  # 启用 per-message deflate
   )
   ```

6. **流控机制**:
   ```python
   # 基于客户端 FPS 设置的自适应流控
   async def send_with_throttling(self, client_id, data, target_fps):
       min_interval = 1.0 / target_fps
       # 记录上次发送时间，控制发送频率
   ```

7. **连接分片**:
   ```python
   # 多实例部署时，使用 Redis Pub/Sub 实现跨实例广播
   class DistributedConnectionManager:
       async def broadcast(self, data, ...):
           # 本地广播
           await self.local_broadcast(data, ...)
           # 发布到 Redis 通道
           await redis.publish("ws:broadcast", json.dumps(data))
   ```

8. **监控增强**:
   ```python
   # 添加更多流指标
   metrics = {
       "bytes_sent": 0,
       "bytes_received": 0,
       "connection_duration_avg": 0.0,
       "messages_dropped": 0,  # 因客户端缓冲区满丢弃
   }
   ```

9. **优雅关闭**:
   ```python
   @router.on_event("shutdown")
   async def shutdown_event():
       # 发送关闭通知给所有客户端
       await connection_manager.broadcast(
           {"type": "server_shutdown", "message": "Server is restarting"}
       )
       await connection_manager.disconnect_all()
   ```

10. **区域订阅优化**:
    ```python
    # 支持动态区域订阅变更
    {"type": "subscribe_zones", "zone_ids": ["zone1", "zone2"]}
    {"type": "unsubscribe_zones", "zone_ids": ["zone3"]}
    ```
