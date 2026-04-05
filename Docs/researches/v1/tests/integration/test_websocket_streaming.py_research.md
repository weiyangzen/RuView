# WebSocket Streaming Integration Test Research

## 文件信息
- **文件路径**: `v1/tests/integration/test_websocket_streaming.py`
- **文件大小**: 15,873 bytes
- **测试类型**: 集成测试 (Integration Test)
- **测试目标**: WebSocket 实时流功能

---

## 1. 场景与职责

### 1.1 测试场景

该测试文件针对 WiFi-DensePose 系统的 **WebSocket 实时数据流功能**进行集成测试，主要覆盖以下场景：

1. **姿态数据流 (Pose Streaming)**: 实时传输人体姿态估计数据
2. **事件流 (Events Streaming)**: 实时传输系统事件（如跌倒检测、入侵检测）
3. **连接管理 (Connection Management)**: 多客户端连接的生命周期管理
4. **消息处理 (Message Handling)**: 客户端-服务器双向消息通信
5. **性能测试 (Performance Testing)**: 并发连接和消息吞吐量

### 1.2 测试职责

| 职责 | 说明 |
|------|------|
| 连接建立验证 | 验证 WebSocket 连接握手和参数传递 |
| 消息协议测试 | 验证 ping/pong、配置更新等消息类型 |
| 并发性能验证 | 验证多客户端并发连接能力 |
| 断开处理测试 | 验证连接断开时的资源清理 |
| 广播机制测试 | 验证数据向多客户端广播的正确性 |

---

## 2. 功能点目的

### 2.1 被测功能概述

```
┌─────────────────────────────────────────────────────────────────┐
│                    WebSocket Streaming System                   │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Client 1   │◄──►│              │◄──►│   Pose Data  │      │
│  └──────────────┘    │   Connection │    └──────────────┘      │
│  ┌──────────────┐    │   Manager    │    ┌──────────────┐      │
│  │   Client 2   │◄──►│              │◄──►│  Event Data  │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│         ▲                   │                                   │
│         └───────────────────┘                                   │
│              Broadcast/Filter                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 核心功能点

#### 2.2.1 Pose Stream Endpoint (`/ws/pose`)
- **目的**: 提供实时人体姿态数据流
- **参数**: 
  - `zone_ids`: 监控区域ID列表（逗号分隔）
  - `min_confidence`: 最小置信度阈值 (0.0-1.0)
  - `max_fps`: 最大帧率 (1-60)
- **数据格式**: JSON 格式的姿态数据，包含关键点、置信度、活动类型

#### 2.2.2 Events Stream Endpoint (`/ws/events`)
- **目的**: 提供系统事件实时通知
- **事件类型**: 
  - `fall_detection`: 跌倒检测
  - `intrusion`: 入侵检测
  - `system_event`: 系统级事件
- **过滤**: 支持按事件类型和区域ID过滤

#### 2.2.3 Connection Manager
- **职责**: 
  - 客户端连接注册与索引
  - 按流类型和区域ID管理订阅
  - 消息广播与过滤
  - 连接健康检查与清理

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 WebSocket 连接建立流程

```python
# 测试模拟的连接建立流程 (test_websocket_pose_connection_should_fail_initially)
async def mock_websocket_handler(websocket, zone_ids, min_confidence, max_fps):
    await websocket.accept()  # 1. 接受连接
    
    # 2. 解析区域ID
    zone_list = [zone.strip() for zone in zone_ids.split(",") if zone.strip()]
    
    # 3. 注册到 Connection Manager
    client_id = await mock_connection_manager.connect(
        websocket=websocket,
        stream_type="pose",
        zone_ids=zone_list,
        min_confidence=min_confidence,
        max_fps=max_fps
    )
    
    # 4. 发送连接确认
    await websocket.send_json({
        "type": "connection_established",
        "client_id": client_id,
        "timestamp": datetime.utcnow().isoformat(),
        "config": { ... }
    })
    return client_id
```

#### 3.1.2 消息处理流程

```python
# 测试模拟的消息处理 (test_websocket_message_handling_should_fail_initially)
async def handle_websocket_message(client_id: str, data: Dict[str, Any], websocket):
    message_type = data.get("type")
    
    if message_type == "ping":
        # 心跳响应
        await websocket.send_json({
            "type": "pong",
            "timestamp": datetime.utcnow().isoformat()
        })
    elif message_type == "update_config":
        # 配置更新
        config = data.get("config", {})
        await websocket.send_json({
            "type": "config_updated",
            "timestamp": datetime.utcnow().isoformat(),
            "config": config
        })
    else:
        # 错误处理
        await websocket.send_json({
            "type": "error",
            "message": f"Unknown message type: {message_type}"
        })
```

#### 3.1.3 广播流程

```python
# ConnectionManager.broadcast 实现逻辑
async def broadcast(self, data, stream_type=None, zone_ids=None):
    # 1. 获取匹配的客户端
    matching_clients = self._get_matching_clients(
        stream_type=stream_type,
        zone_ids=zone_ids
    )
    
    # 2. 发送给所有匹配客户端
    for client_id in matching_clients:
        success = await self.send_to_client(client_id, data)
        ...
    
    # 3. 清理失败连接
    for client_id in failed_clients:
        await self.disconnect(client_id)
```

### 3.2 数据结构

#### 3.2.1 WebSocketConnection 数据类

```python
class WebSocketConnection:
    """Represents a WebSocket connection with metadata."""
    
    def __init__(self, websocket, client_id, stream_type, zone_ids=None, **config):
        self.websocket = websocket      # FastAPI WebSocket 对象
        self.client_id = client_id      # UUID 生成的客户端ID
        self.stream_type = stream_type  # "pose" 或 "events"
        self.zone_ids = zone_ids or []  # 订阅的区域列表
        self.config = config            # 额外配置（如 min_confidence, max_fps）
        self.connected_at = datetime.utcnow()
        self.last_ping = datetime.utcnow()
        self.message_count = 0
        self.is_active = True
```

#### 3.2.2 Connection Manager 索引结构

```python
class ConnectionManager:
    def __init__(self):
        self.connections: Dict[str, WebSocketConnection] = {}  # client_id -> connection
        self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)  # stream_type -> client_ids
        self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)  # zone_id -> client_ids
        self.metrics = { ... }
```

#### 3.2.3 Pose Stream Data 模型

```python
class PoseStreamData(BaseModel):
    timestamp: datetime           # 数据时间戳
    zone_id: str                  # 区域标识
    pose_data: Dict[str, Any]     # 姿态估计数据
    confidence: float             # 置信度 (0.0-1.0)
    activity: Optional[str]       # 检测到的活动
    metadata: Optional[Dict]      # 额外元数据
```

### 3.3 协议定义

#### 3.3.1 客户端 → 服务器 消息类型

| 消息类型 | 格式 | 说明 |
|---------|------|------|
| ping | `{"type": "ping"}` | 心跳请求 |
| update_config | `{"type": "update_config", "config": {...}}` | 更新配置 |
| get_status | `{"type": "get_status"}` | 获取状态 |

#### 3.3.2 服务器 → 客户端 消息类型

| 消息类型 | 格式 | 说明 |
|---------|------|------|
| connection_established | `{"type": "connection_established", "client_id": "...", ...}` | 连接确认 |
| pong | `{"type": "pong", "timestamp": "..."}` | 心跳响应 |
| config_updated | `{"type": "config_updated", "config": {...}}` | 配置更新确认 |
| pose_data | `{"type": "pose_data", "zone_id": "...", "data": {...}}` | 姿态数据 |
| error | `{"type": "error", "message": "..."}` | 错误消息 |

### 3.4 测试命令

```bash
# 运行 WebSocket 流测试
python -m pytest v1/tests/integration/test_websocket_streaming.py -v

# 运行特定测试类
python -m pytest v1/tests/integration/test_websocket_streaming.py::TestWebSocketStreaming -v

# 运行连接管理测试
python -m pytest v1/tests/integration/test_websocket_streaming.py::TestWebSocketConnectionManager -v

# 运行性能测试
python -m pytest v1/tests/integration/test_websocket_streaming.py::TestWebSocketPerformance -v
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 职责 | 关键类/函数 |
|---------|------|------------|
| `v1/src/api/websocket/connection_manager.py` | 连接管理 | `ConnectionManager`, `WebSocketConnection` |
| `v1/src/api/websocket/pose_stream.py` | 姿态流处理 | `PoseStreamHandler`, `PoseStreamData` |
| `v1/src/api/routers/stream.py` | WebSocket 端点 | `websocket_pose_stream`, `websocket_events_stream` |
| `v1/src/services/stream_service.py` | 流服务 | `StreamService` |
| `v1/src/services/pose_service.py` | 姿态服务 | `PoseService` |

### 4.2 调用关系图

```
test_websocket_streaming.py
    ├── MockWebSocket (测试模拟)
    ├── TestWebSocketStreaming
    │   ├── test_websocket_pose_connection_should_fail_initially
    │   ├── test_websocket_message_handling_should_fail_initially
    │   ├── test_websocket_events_stream_should_fail_initially
    │   └── test_websocket_disconnect_handling_should_fail_initially
    ├── TestWebSocketConnectionManager
    │   ├── test_connection_manager_connect_should_fail_initially
    │   ├── test_connection_manager_disconnect_should_fail_initially
    │   └── test_connection_manager_broadcast_should_fail_initially
    └── TestWebSocketPerformance
        ├── test_multiple_concurrent_connections_should_fail_initially
        └── test_websocket_message_throughput_should_fail_initially

实际实现依赖:
    v1/src/api/routers/stream.py
        ├── websocket_pose_stream() ──► connection_manager.connect()
        ├── websocket_events_stream() ──► connection_manager.connect()
        └── handle_websocket_message()
    
    v1/src/api/websocket/connection_manager.py
        ├── ConnectionManager.connect()
        ├── ConnectionManager.disconnect()
        ├── ConnectionManager.broadcast()
        └── ConnectionManager._get_matching_clients()
    
    v1/src/api/websocket/pose_stream.py
        └── PoseStreamHandler
            ├── start_streaming()
            ├── _stream_loop()
            └── _broadcast_pose_data()
```

### 4.3 关键代码片段

#### 4.3.1 ConnectionManager 连接注册

```python
# v1/src/api/websocket/connection_manager.py:125-164
async def connect(self, websocket, stream_type, zone_ids=None, **config) -> str:
    client_id = str(uuid.uuid4())
    
    connection = WebSocketConnection(
        websocket=websocket,
        client_id=client_id,
        stream_type=stream_type,
        zone_ids=zone_ids,
        **config
    )
    
    self.connections[client_id] = connection
    self.connections_by_type[stream_type].add(client_id)
    
    if zone_ids:
        for zone_id in zone_ids:
            self.connections_by_zone[zone_id].add(client_id)
    
    return client_id
```

#### 4.3.2 广播过滤逻辑

```python
# v1/src/api/websocket/connection_manager.py:332-368
def _get_matching_clients(self, stream_type=None, zone_ids=None, **filters):
    candidates = set(self.connections.keys())
    
    # Filter by stream type
    if stream_type:
        type_clients = self.connections_by_type.get(stream_type, set())
        candidates &= type_clients
    
    # Filter by zones
    if zone_ids:
        zone_clients = set()
        for zone_id in zone_ids:
            zone_clients.update(self.connections_by_zone.get(zone_id, set()))
        
        # Include clients listening to all zones
        all_zone_clients = {
            client_id for client_id, conn in self.connections.items()
            if not conn.zone_ids
        }
        zone_clients.update(all_zone_clients)
        candidates &= zone_clients
    
    return [cid for cid in candidates if self.connections[cid].is_active]
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| fastapi | - | WebSocket 服务端实现 |
| websockets | - | WebSocket 客户端（测试用） |
| pytest | - | 测试框架 |
| pytest-asyncio | - | 异步测试支持 |

### 5.2 内部依赖

| 模块 | 导入路径 | 用途 |
|------|---------|------|
| ConnectionManager | `src.api.websocket.connection_manager` | 连接管理 |
| StreamService | `src.services.stream_service` | 流服务状态 |
| PoseService | `src.services.pose_service` | 姿态数据获取 |

### 5.3 测试 Mock 对象

```python
# MockWebSocket - 测试用 WebSocket 模拟
class MockWebSocket:
    def __init__(self):
        self.messages_sent = []      # 记录发送的消息
        self.messages_received = []  # 待接收的消息队列
        self.closed = False
        self.accept_called = False
    
    async def accept(self): ...
    async def send_json(self, data): ...
    async def receive_text(self): ...
    async def close(self): ...
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试设计风险

| 风险 | 说明 | 影响 |
|------|------|------|
| 测试名称误导 | 测试函数名包含 `should_fail_initially` 但实际断言期望成功 | 可能导致开发者困惑 |
| 缺少真实集成 | 测试完全依赖 Mock，未测试真实 WebSocket 连接 | 无法发现实际网络问题 |
| 缺少错误场景 | 未测试网络中断、消息格式错误等异常场景 | 异常处理覆盖不足 |

#### 6.1.2 实现风险

| 风险 | 说明 | 位置 |
|------|------|------|
| 内存泄漏 | 连接断开时可能未清理所有索引 | `disconnect()` 方法 |
| 并发竞争 | `_get_matching_clients` 非原子操作 | 高并发场景 |
| 无流量控制 | 缺少背压机制，可能内存溢出 | 广播逻辑 |

### 6.2 边界条件

```python
# 测试覆盖的边界条件

# 1. 空 zone_ids（监听所有区域）
zone_list = None  # 或 []

# 2. 最大 FPS 限制
max_fps = 60  # 上限

# 3. 置信度边界
min_confidence = 0.0  # 下限
min_confidence = 1.0  # 上限

# 4. 并发连接
connection_count = 10  # 测试并发

# 5. 消息吞吐量
message_count = 100    # 100条消息/秒
```

### 6.3 改进建议

#### 6.3.1 测试改进

1. **添加真实 WebSocket 测试**
```python
@pytest.mark.asyncio
async def test_real_websocket_connection():
    """使用真实 WebSocket 服务器进行测试"""
    from fastapi.testclient import TestClient
    from src.api.main import app
    
    client = TestClient(app)
    with client.websocket_connect("/ws/pose?zone_ids=zone1") as ws:
        data = ws.receive_json()
        assert data["type"] == "connection_established"
```

2. **添加异常场景测试**
```python
@pytest.mark.asyncio
async def test_websocket_invalid_json():
    """测试无效 JSON 消息处理"""
    ...

@pytest.mark.asyncio
async def test_websocket_connection_timeout():
    """测试连接超时处理"""
    ...
```

3. **重命名测试函数**
```python
# 从
test_websocket_pose_connection_should_fail_initially
# 改为
test_websocket_pose_connection_establishes_successfully
```

#### 6.3.2 实现改进

1. **添加背压机制**
```python
async def broadcast(self, data, ...):
    for client_id in matching_clients:
        connection = self.connections[client_id]
        # 检查消息队列长度
        if connection.message_count > self.max_pending_messages:
            logger.warning(f"Client {client_id} overloaded, skipping")
            continue
        ...
```

2. **优化并发处理**
```python
async def broadcast(self, data, ...):
    # 使用 gather 并行发送
    tasks = [
        self._send_to_client_safe(client_id, data)
        for client_id in matching_clients
    ]
    results = await asyncio.gather(*tasks, return_exceptions=True)
```

3. **添加连接限流**
```python
async def connect(self, ...):
    if len(self.connections) >= self.max_connections:
        raise HTTPException(503, "Connection limit reached")
    ...
```

### 6.4 性能基准

| 指标 | 当前测试 | 建议目标 |
|------|---------|---------|
| 并发连接数 | 10 | 1000+ |
| 消息吞吐量 | 100 msg/s | 10,000 msg/s |
| 连接建立延迟 | 未测试 | < 50ms |
| 广播延迟 | 未测试 | < 10ms |

---

## 7. 总结

`test_websocket_streaming.py` 是 WiFi-DensePose 系统 WebSocket 流功能的集成测试文件，主要验证：

1. **连接管理**: 客户端连接的注册、索引和断开
2. **消息协议**: ping/pong、配置更新等双向通信
3. **广播机制**: 按流类型和区域ID过滤广播
4. **性能基准**: 并发连接和消息吞吐量

测试采用纯 Mock 方式实现，虽然隔离性好但缺乏真实集成验证。建议后续补充真实 WebSocket 服务器测试和异常场景覆盖。
