# v1/src/api/routers/stream.py 研究文档

## 场景与职责

`stream.py` 是 WiFi-DensePose API 的实时流式数据路由模块，提供 WebSocket 实时数据流和 HTTP 流管理功能。该模块支持低延迟的姿态数据推送、事件流和系统广播，是构建实时监控和交互应用的核心组件。

**核心职责：**
- WebSocket 实时姿态数据流 (`/ws/pose`)
- WebSocket 事件流 (`/ws/events`)
- 流服务管理（启动/停止/状态查询）
- 客户端连接管理
- 消息广播
- 流性能指标

## 功能点目的

| 端点 | 方法 | 协议 | 功能目的 |
|------|------|------|----------|
| `/ws/pose` | WebSocket | WS | 实时姿态数据流，支持区域过滤和置信度阈值 |
| `/ws/events` | WebSocket | WS | 实时事件流（跌倒检测、入侵等） |
| `/status` | GET | HTTP | 获取流服务状态 |
| `/start` | POST | HTTP | 启动流服务 |
| `/stop` | POST | HTTP | 停止流服务并断开所有客户端 |
| `/clients` | GET | HTTP | 获取已连接客户端列表 |
| `/clients/{client_id}` | DELETE | HTTP | 强制断开指定客户端 |
| `/broadcast` | POST | HTTP | 向客户端广播消息 |
| `/metrics` | GET | HTTP | 获取流性能指标 |

## 具体技术实现

### 关键数据结构

#### 订阅请求模型

```python
class StreamSubscriptionRequest(BaseModel):
    """流订阅请求模型"""
    zone_ids: Optional[List[str]] = None    # 订阅区域（None=全部）
    stream_types: List[str] = ["pose_data"] # 数据流类型
    min_confidence: float = 0.5             # 最小置信度 (0.0-1.0)
    max_fps: int = 30                       # 最大帧率 (1-60)
    include_metadata: bool = True           # 是否包含元数据

class StreamStatus(BaseModel):
    """流状态模型"""
    is_active: bool                         # 是否活跃
    connected_clients: int                  # 连接客户端数
    streams: List[Dict[str, Any]]           # 活跃流列表
    uptime_seconds: float                   # 运行时长
```

### WebSocket 通信协议

#### 客户端 → 服务器消息

```json
{
    "type": "ping" | "update_config" | "get_status",
    "config": {                              // update_config 时
        "zone_ids": ["zone1", "zone2"],
        "min_confidence": 0.7
    }
}
```

#### 服务器 → 客户端消息

```json
{
    "type": "connection_established" | "pong" | "config_updated" | "status" | "error",
    "client_id": "uuid-string",
    "timestamp": "2024-01-01T00:00:00Z",
    "config": {...},        // connection_established/config_updated 时
    "status": {...},        // status 响应时
    "message": "..."        // error 时
}
```

### 核心流程

#### 1. WebSocket 姿态流连接流程

```
WebSocket /ws/pose
    │
    ├── 连接建立
    │   ├── await websocket.accept()
    │   └── 检查认证（如果启用）
    │
    ├── 参数解析
    │   ├── zone_ids: "zone1,zone2" → ["zone1", "zone2"]
    │   ├── min_confidence: 0.5 (默认)
    │   └── max_fps: 30 (默认)
    │
    ├── 注册客户端
    │   └── connection_manager.connect(
    │       websocket=websocket,
    │       stream_type="pose",
    │       zone_ids=zone_list,
    │       min_confidence=min_confidence,
    │       max_fps=max_fps
    │   )
    │
    ├── 发送连接确认
    │   └── {"type": "connection_established", "client_id": ..., "config": ...}
    │
    ├── 消息循环
    │   ├── receive_text() → 解析 JSON
    │   ├── handle_websocket_message()
    │   │   ├── ping → pong
    │   │   ├── update_config → 更新配置
    │   │   └── get_status → 返回状态
    │   └── 处理 WebSocketDisconnect
    │
    └── 清理
        └── connection_manager.disconnect(client_id)
```

#### 2. 消息处理流程

```python
async def handle_websocket_message(client_id: str, data: Dict[str, Any], websocket: WebSocket):
    message_type = data.get("type")
    
    if message_type == "ping":
        # 心跳响应
        await websocket.send_json({"type": "pong", "timestamp": ...})
    
    elif message_type == "update_config":
        # 动态更新订阅配置
        config = data.get("config", {})
        await connection_manager.update_client_config(client_id, config)
        await websocket.send_json({"type": "config_updated", "config": config})
    
    elif message_type == "get_status":
        # 查询连接状态
        status = await connection_manager.get_client_status(client_id)
        await websocket.send_json({"type": "status", "status": status})
```

#### 3. HTTP 广播流程

```
POST /broadcast
    │
    ├── 认证检查 (require_auth)
    │
    ├── 构建广播消息
    │   └── broadcast_data = {
    │       **message,                    # 用户消息
    │       "broadcast_timestamp": ...,   # 服务器时间戳
    │       "sender": current_user["id"]  # 发送者
    │   }
    │
    ├── 调用 connection_manager.broadcast()
    │   ├── stream_type: 过滤流类型
    │   └── zone_ids: 过滤区域
    │
    └── 返回 {"recipients": sent_count}
```

### 连接管理架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    ConnectionManager                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  connections: Dict[str, WebSocketConnection]            │   │
│  │  {                                                      │   │
│  │    "client-uuid-1": WebSocketConnection(...),           │   │
│  │    "client-uuid-2": WebSocketConnection(...)            │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  connections_by_type: Dict[str, Set[str]]               │   │
│  │  {                                                      │   │
│  │    "pose": {"client-uuid-1", ...},                      │   │
│  │    "events": {"client-uuid-2", ...}                     │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  connections_by_zone: Dict[str, Set[str]]               │   │
│  │  {                                                      │   │
│  │    "zone1": {"client-uuid-1", "client-uuid-3"},         │   │
│  │    "zone2": {"client-uuid-2"}                           │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 关键代码路径与文件引用

### 内部依赖

```
stream.py
    ├── src.api.dependencies
    │   ├── get_stream_service         # 获取流服务
    │   ├── get_pose_service           # 获取姿态服务
    │   ├── get_current_user_ws        # WebSocket 认证
    │   └── require_auth               # HTTP 强制认证
    ├── src.api.websocket.connection_manager
    │   └── connection_manager         # 全局连接管理器实例
    ├── src.services.stream_service
    │   └── StreamService              # 流业务服务
    └── src.services.pose_service
        └── PoseService                # 姿态服务
```

### WebSocket 架构

```
stream.py (Router Layer)
    │
    ├──▶ WebSocketConnection (连接层)
    │       ├── send_json()            # 发送 JSON 消息
    │       ├── send_text()            # 发送文本消息
    │       ├── update_config()        # 更新配置
    │       └── matches_filter()       # 过滤匹配
    │
    └──▶ ConnectionManager (管理层)
            ├── connect()              # 注册连接
            ├── disconnect()           # 断开连接
            ├── broadcast()            # 广播消息
            ├── update_client_config() # 更新配置
            └── get_connection_stats() # 获取统计
```

### 被引用路径

```
v1/src/api/main.py
    └── from src.api.routers import stream
        └── app.include_router(
            stream.router,
            prefix=f"{settings.api_prefix}/stream",
            tags=["Streaming"]
        )

v1/src/api/websocket/pose_stream.py
    └── 使用 connection_manager 进行姿态数据广播
```

## 依赖与外部交互

### 第三方依赖

| 依赖 | 用途 |
|------|------|
| fastapi | APIRouter, WebSocket, WebSocketDisconnect, Depends |
| pydantic | BaseModel, Field 数据验证 |
| json | JSON 序列化/反序列化 |
| datetime | 时间戳处理 |

### 数据流

```
┌─────────────────────────────────────────────────────────────────────┐
│                           stream.py                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  WebSocket Client                                                    │
│      │                                                               │
│      ▼                                                               │
│  ┌─────────────┐    ┌─────────────────┐    ┌─────────────────────┐  │
│  │  WebSocket  │───▶│  Connection     │───▶│  ConnectionManager  │  │
│  │  Endpoint   │    │  Handler        │    │  (全局单例)          │  │
│  └─────────────┘    └─────────────────┘    └─────────────────────┘  │
│                                                       │              │
│  HTTP Client                                          ▼              │
│      │                                    ┌─────────────────────┐   │
│      ▼                                    │   StreamService     │   │
│  ┌─────────────┐                          │   PoseService       │   │
│  │   HTTP      │                          └─────────────────────┘   │
│  │  Endpoints  │                                                     │
│  └─────────────┘                                                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 认证流程

```python
# WebSocket 认证（查询参数传递 token）
@router.websocket("/pose")
async def websocket_pose_stream(
    websocket: WebSocket,
    token: Optional[str] = Query(None, description="Authentication token")
):
    settings = get_settings()
    if settings.enable_authentication and not token:
        await websocket.send_json({"type": "error", "message": "Authentication required"})
        await websocket.close(code=1008)  # Policy Violation
        return

# HTTP 认证（使用依赖注入）
@router.post("/broadcast")
async def broadcast_message(
    current_user: Dict = Depends(require_auth)  # 强制认证
):
    ...
```

## 风险、边界与改进建议

### 潜在风险

1. **WebSocket 认证安全风险**
   - 问题：token 通过 URL 查询参数传递，可能被记录在日志中
   - 位置：第 74 行
   - 建议：使用 WebSocket 子协议或首次消息传递 token

2. **无连接保活机制**
   - 问题：没有定期 ping/pong 检测死连接
   - 建议：在 ConnectionManager 中添加心跳检测

3. **广播性能瓶颈**
   - 问题：`broadcast()` 是顺序发送，客户端多时延迟高
   - 位置：依赖 connection_manager.broadcast()
   - 建议：使用 asyncio.gather 并行发送

4. **JSON 解析异常处理不完整**
   - 问题：仅捕获 JSONDecodeError，其他异常处理较笼统
   - 位置：第 134-144 行
   - 建议：细化异常分类处理

5. **无速率限制**
   - 问题：客户端可高频发送消息，可能导致 DoS
   - 建议：添加消息速率限制

### 边界条件

| 场景 | 处理行为 |
|------|----------|
| 认证失败 | 发送 error 消息后关闭连接 (code=1008) |
| JSON 解析失败 | 返回 error 消息，保持连接 |
| 未知消息类型 | 返回 error 消息，保持连接 |
| 客户端断开 | 调用 disconnect() 清理资源 |
| 服务停止 | 调用 disconnect_all() 断开所有客户端 |
| 广播无匹配客户端 | 返回 recipients=0 |

### 改进建议

1. **安全认证增强**

```python
@router.websocket("/pose")
async def websocket_pose_stream(websocket: WebSocket):
    await websocket.accept()
    
    # 首次消息获取 token
    try:
        auth_msg = await asyncio.wait_for(
            websocket.receive_json(),
            timeout=5.0
        )
        token = auth_msg.get("token")
        user = await validate_token(token)
        if not user:
            await websocket.close(code=1008)
            return
    except asyncio.TimeoutError:
        await websocket.close(code=1008)
        return
```

2. **心跳保活机制**

```python
async def websocket_pose_stream(websocket: WebSocket, ...):
    client_id = await connection_manager.connect(...)
    
    # 启动心跳检测任务
    heartbeat_task = asyncio.create_task(
        _heartbeat_checker(client_id, websocket)
    )
    
    try:
        while True:
            message = await websocket.receive_text()
            # 更新最后活跃时间
            connection_manager.update_last_ping(client_id)
            ...
    finally:
        heartbeat_task.cancel()
        await connection_manager.disconnect(client_id)

async def _heartbeat_checker(client_id: str, websocket: WebSocket):
    """30 秒无响应则关闭连接"""
    while True:
        await asyncio.sleep(30)
        if not connection_manager.is_alive(client_id):
            await websocket.close()
            break
```

3. **并行广播优化**

```python
async def broadcast_parallel(
    self,
    data: Dict[str, Any],
    stream_type: Optional[str] = None,
    zone_ids: Optional[List[str]] = None
) -> int:
    """并行广播消息"""
    matching_clients = self._get_matching_clients(stream_type, zone_ids)
    
    # 并行发送
    results = await asyncio.gather(
        *[self._send_to_client_safe(cid, data) for cid in matching_clients],
        return_exceptions=True
    )
    
    # 清理失败连接
    for client_id, result in zip(matching_clients, results):
        if isinstance(result, Exception):
            await self.disconnect(client_id)
    
    return sum(1 for r in results if not isinstance(r, Exception))
```

4. **消息速率限制**

```python
from collections import defaultdict
import time

class RateLimiter:
    def __init__(self, max_messages: int = 60, window: int = 60):
        self.max_messages = max_messages
        self.window = window
        self.clients: Dict[str, List[float]] = defaultdict(list)
    
    def is_allowed(self, client_id: str) -> bool:
        now = time.time()
        # 清理过期记录
        self.clients[client_id] = [
            t for t in self.clients[client_id]
            if now - t < self.window
        ]
        # 检查限制
        if len(self.clients[client_id]) >= self.max_messages:
            return False
        self.clients[client_id].append(now)
        return True

# 在消息处理中使用
rate_limiter = RateLimiter()

async def handle_websocket_message(client_id: str, data: Dict, websocket: WebSocket):
    if not rate_limiter.is_allowed(client_id):
        await websocket.send_json({
            "type": "error",
            "message": "Rate limit exceeded"
        })
        return
    ...
```

5. **二进制数据支持**

```python
# 支持 Protobuf 或 MessagePack 减少带宽
@router.websocket("/pose/binary")
async def websocket_pose_binary(websocket: WebSocket):
    await websocket.accept()
    while True:
        data = await websocket.receive_bytes()
        # 解析 protobuf 消息
        msg = PoseUpdate.FromString(data)
        ...
```

6. **连接质量指标**

```python
class WebSocketConnection:
    def __init__(self, ...):
        ...
        self.latency_history = deque(maxlen=100)
        self.packet_loss = 0.0
    
    def record_latency(self, latency_ms: float):
        self.latency_history.append(latency_ms)
    
    def get_quality_score(self) -> float:
        """返回 0-1 的连接质量分数"""
        if not self.latency_history:
            return 1.0
        avg_latency = sum(self.latency_history) / len(self.latency_history)
        # 延迟越低分数越高
        return max(0, 1 - avg_latency / 1000)
```

7. **优雅关闭**

```python
@router.on_event("shutdown")
async def shutdown_event():
    """应用关闭时优雅断开所有 WebSocket"""
    # 发送关闭通知
    await connection_manager.broadcast({
        "type": "server_shutdown",
        "message": "Server is shutting down"
    })
    # 等待客户端断开或超时
    await asyncio.wait_for(
        connection_manager.disconnect_all(),
        timeout=5.0
    )
```
