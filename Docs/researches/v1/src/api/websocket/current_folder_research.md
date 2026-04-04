# WebSocket 模块深度研究报告

> **研究范围**: `v1/src/api/websocket/` 及其直接依赖上下文  
> **研究目标**: WiFi-DensePose 系统的实时 WebSocket 流处理架构  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 业务场景

WebSocket 模块是 WiFi-DensePose API 的核心实时通信组件，服务于以下场景：

| 场景 | 描述 | 数据流向 |
|------|------|----------|
| **姿态数据实时流** | 将 CSI 数据处理后的人体姿态估计结果实时推送给客户端 | Server → Client |
| **事件实时通知** | 跌倒检测、入侵检测等安全事件的即时推送 | Server → Client |
| **系统状态监控** | 连接状态、服务健康度、性能指标的实时反馈 | Bidirectional |
| **历史数据回放** | 按需查询和流式传输历史姿态数据 | Client → Server → Client |
| **多区域订阅** | 支持客户端按区域(zone)订阅特定数据流 | Client → Server |

### 1.2 模块职责

```
┌─────────────────────────────────────────────────────────────────┐
│                    WebSocket 模块职责架构                         │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │  Connection     │  │  Pose Stream    │  │  Stream Router  │  │
│  │  Manager        │  │  Handler        │  │  (stream.py)    │  │
│  │                 │  │                 │  │                 │  │
│  │ • 连接生命周期   │  │ • 姿态数据流     │  │ • WS 端点定义    │  │
│  │ • 客户端索引     │  │ • 数据过滤      │  │ • HTTP 管理端点  │  │
│  │ • 广播路由      │  │ • 订阅管理      │  │ • 消息协议处理   │  │
│  │ • 连接清理      │  │ • 性能指标      │  │ • 认证集成      │  │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘  │
│           │                    │                    │           │
│           └────────────────────┼────────────────────┘           │
│                                ▼                                │
│                    ┌─────────────────────┐                      │
│                    │   Pose Service      │                      │
│                    │   (姿态估计核心)     │                      │
│                    └─────────────────────┘                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能清单

| 功能点 | 目的 | 优先级 |
|--------|------|--------|
| **WebSocket 连接管理** | 维护客户端连接状态，支持多路并发 | P0 |
| **姿态数据流式传输** | 30fps 实时推送姿态估计结果 | P0 |
| **区域过滤订阅** | 允许客户端只接收指定 zone 的数据 | P1 |
| **事件流推送** | 实时推送安全事件(跌倒/入侵) | P1 |
| **连接保活机制** | 自动 ping/pong 和超时清理 | P1 |
| **历史数据查询** | 支持按时间段查询历史姿态数据 | P2 |
| **流控与背压** | 防止慢消费者拖垮系统 | P2 |
| **客户端管理 API** | HTTP 端点管理活跃连接 | P2 |

### 2.2 消息类型协议

```python
# 客户端 → 服务器
{
    "type": "ping" | "update_config" | "get_status" | "subscribe" | "disconnect",
    ...
}

# 服务器 → 客户端
{
    "type": "pose_data" | "pong" | "config_updated" | "status" | 
           "historical_data" | "system_event" | "error",
    "timestamp": "2026-04-05T05:19:55.503Z",
    ...
}
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 WebSocketConnection (连接元数据)

```python
# v1/src/api/websocket/connection_manager.py:18-105
class WebSocketConnection:
    """
    单个 WebSocket 连接的完整状态封装
    
    关键属性:
    - client_id: UUID 生成的唯一标识
    - stream_type: "pose" | "events" 流类型
    - zone_ids: 订阅的区域列表，空列表表示订阅所有区域
    - config: 客户端特定配置(min_confidence, max_fps等)
    - connected_at: 连接建立时间(UTC)
    - last_ping: 最后一次心跳时间
    - message_count: 已发送消息计数
    - is_active: 连接活跃状态标记
    """
```

#### 3.1.2 ConnectionManager 索引结构

```python
# v1/src/api/websocket/connection_manager.py:108-123
class ConnectionManager:
    """
    多维度索引设计实现高效广播过滤
    
    索引结构:
    - connections: Dict[client_id, WebSocketConnection]  # 主存储
    - connections_by_type: Dict[stream_type, Set[client_id]]  # 类型索引
    - connections_by_zone: Dict[zone_id, Set[client_id]]      # 区域索引
    
    广播过滤算法复杂度: O(1) 索引查找 + O(n) 匹配检查
    """
```

#### 3.1.3 PoseStreamData (流数据模型)

```python
# v1/src/api/websocket/pose_stream.py:21-29
class PoseStreamData(BaseModel):
    """
    Pydantic 验证的姿态流数据模型
    
    Fields:
    - timestamp: 数据生成时间(UTC)
    - zone_id: 区域标识符
    - pose_data: 姿态估计结果(关键点、边界框等)
    - confidence: 0.0-1.0 置信度分数
    - activity: 检测到的活动类型(可选)
    - metadata: 附加元数据(可选)
    """
```

### 3.2 关键流程实现

#### 3.2.1 连接建立流程

```
┌──────────┐     ┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Client  │────▶│  stream.py   │────▶│ ConnectionManager│────▶│   PoseStream    │
│          │     │ /ws/pose     │     │    .connect()    │     │   Handler       │
└──────────┘     └──────────────┘     └──────────────────┘     └─────────────────┘
       │                │                      │                       │
       │  1. WS 握手     │                      │                       │
       │───────────────▶│                      │                       │
       │                │  2. 解析 zone_ids    │                       │
       │                │     min_confidence   │                       │
       │                │     max_fps          │                       │
       │                │                      │                       │
       │                │  3. 注册连接         │                       │
       │                │─────────────────────▶│                       │
       │                │                      │  4. 索引更新          │
       │                │                      │  - connections        │
       │                │                      │  - connections_by_type│
       │                │                      │  - connections_by_zone│
       │                │                      │                       │
       │  5. 发送确认    │                      │                       │
       │◀───────────────│                      │                       │
       │  connection_   │                      │                       │
       │  established   │                      │                       │
```

**代码路径**: `v1/src/api/routers/stream.py:68-153`

#### 3.2.2 数据广播流程

```python
# v1/src/api/websocket/connection_manager.py:230-264
async def broadcast(
    self,
    data: Dict[str, Any],
    stream_type: Optional[str] = None,
    zone_ids: Optional[List[str]] = None,
    **filters
) -> int:
    """
    广播算法实现:
    
    1. 获取候选客户端集合:
       - 如指定 stream_type: 取 connections_by_type[stream_type]
       - 如指定 zone_ids: 取 connections_by_zone[zone] 的并集
       - 同时监听所有区域的客户端(zone_ids=[])也包含在内
    
    2. 应用额外过滤器:
       - 检查 connection.matches_filter(**filters)
       - 验证 connection.is_active
    
    3. 发送并清理:
       - 成功: 增加 message_count
       - 失败: 加入 failed_clients 列表，后续统一 disconnect
    
    返回: 成功发送的客户端数量
    """
```

#### 3.2.3 姿态数据流循环

```python
# v1/src/api/websocket/pose_stream.py:80-110
async def _stream_loop(self):
    """
    主循环实现细节:
    
    while is_streaming:
        1. 调用 pose_service.get_current_pose_data() 获取当前数据
        2. 遍历每个 zone_id 的数据:
           - 构建 PoseStreamData 对象
           - 过滤低于 min_confidence 的数据
           - 调用 _broadcast_pose_data()
        3. 按配置的 fps 计算 sleep 时间: 1.0 / stream_config["fps"]
        4. 异常时 sleep 1秒防止忙等
    
    默认配置:
    - fps: 30
    - min_confidence: 0.5
    - buffer_size: 100
    """
```

#### 3.2.4 连接清理机制

```python
# v1/src/api/websocket/connection_manager.py:391-414
async def cleanup_inactive_connections(self):
    """
    清理策略:
    
    1. 标记为 inactive 的连接 (is_active = False)
    2. 超过 5 分钟未响应 ping 的连接:
       - last_ping 与当前时间差 > stale_threshold(5分钟)
    
    执行周期: 每分钟一次 (cleanup_loop 中设置)
    
    代码路径: _start_cleanup_task() 创建后台任务
    """
```

### 3.3 WebSocket 消息协议

#### 3.3.1 客户端消息处理

```python
# v1/src/api/routers/stream.py:230-264
async def handle_websocket_message(client_id: str, data: Dict[str, Any], websocket: WebSocket):
    """
    消息路由表:
    
    | 消息类型       | 处理逻辑                              | 响应类型           |
    |---------------|--------------------------------------|-------------------|
    | ping          | 返回 pong 带时间戳                     | pong              |
    | update_config | 调用 connection_manager.update_       | config_updated    |
    |               | client_config() 更新配置               |                   |
    | get_status    | 获取客户端状态信息                      | status            |
    | (其他)        | 返回错误信息                           | error             |
    """
```

#### 3.3.2 数据包格式

**姿态数据广播格式**:
```json
{
    "type": "pose_data",
    "timestamp": "2026-04-05T05:19:55.503Z",
    "zone_id": "living_room",
    "data": {
        "pose": {
            "persons": [...],
            "count": 2
        },
        "confidence": 0.85,
        "activity": "standing"
    },
    "metadata": {
        "frame_id": "frame_1712362795",
        "processing_time_ms": 45.2
    }
}
```

**历史数据分块传输**:
```json
{
    "type": "historical_data",
    "zone_id": "living_room",
    "chunk_index": 0,
    "total_chunks": 5,
    "data": [...],
    "timestamp": "2026-04-05T05:19:55.503Z"
}
// 最后发送:
{
    "type": "historical_data_complete",
    "zone_id": "living_room",
    "total_records": 50
}
```

### 3.4 配置参数

#### 3.4.1 流配置 (Settings)

```python
# v1/src/config/settings.py:98-102
stream_fps: int = 30                    # 流帧率
stream_buffer_size: int = 100           # 缓冲区大小
websocket_ping_interval: int = 60       # ping 间隔(秒)
websocket_timeout: int = 300            # 连接超时(秒)
```

#### 3.4.2 流配置 (DomainConfig)

```python
# v1/src/config/domains.py:186-224
class StreamingConfig(BaseModel):
    fps: int = 30
    max_latency_ms: int = 100
    max_connections: int = 100            # 最大并发连接数
    ping_interval: int = 60
    timeout: int = 300
    min_confidence: float = 0.5
    compression_enabled: bool = True
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
v1/src/api/websocket/
├── __init__.py                    # 包导出: ConnectionManager, PoseStreamHandler
├── connection_manager.py          # 连接管理器 (461 lines)
│   ├── WebSocketConnection        # 连接元数据类
│   └── ConnectionManager          # 连接管理主类
└── pose_stream.py                 # 姿态流处理器 (384 lines)
    ├── PoseStreamData             # 数据模型
    └── PoseStreamHandler          # 流处理主类

v1/src/api/routers/
└── stream.py                      # WebSocket 端点定义 (465 lines)
    ├── websocket_pose_stream()    # /api/v1/stream/pose
    ├── websocket_events_stream()  # /api/v1/stream/events
    └── handle_websocket_message() # 消息路由
```

### 4.2 关键方法索引

| 方法 | 文件 | 行号 | 用途 |
|------|------|------|------|
| `ConnectionManager.connect()` | connection_manager.py | 125-164 | 注册新连接 |
| `ConnectionManager.disconnect()` | connection_manager.py | 166-199 | 断开连接 |
| `ConnectionManager.broadcast()` | connection_manager.py | 230-264 | 广播数据 |
| `ConnectionManager._get_matching_clients()` | connection_manager.py | 332-368 | 过滤目标客户端 |
| `ConnectionManager.cleanup_inactive_connections()` | connection_manager.py | 391-414 | 清理失效连接 |
| `PoseStreamHandler.start_streaming()` | pose_stream.py | 54-62 | 启动流 |
| `PoseStreamHandler._stream_loop()` | pose_stream.py | 80-110 | 主循环 |
| `PoseStreamHandler._broadcast_pose_data()` | pose_stream.py | 140-173 | 广播姿态数据 |
| `PoseStreamHandler.send_historical_data()` | pose_stream.py | 213-270 | 历史数据查询 |
| `websocket_pose_stream()` | stream.py | 68-153 | WebSocket 端点 |
| `handle_websocket_message()` | stream.py | 230-264 | 消息处理 |

### 4.3 生命周期集成

```python
# v1/src/api/main.py:34-137

# 启动流程:
async def lifespan(app: FastAPI):
    # 1. 初始化服务
    await initialize_services(app)
    #    - 创建 PoseStreamHandler 实例
    #    - 注入 connection_manager, pose_service, stream_service
    
    # 2. 启动后台任务
    await start_background_tasks(app)
    #    - 如 enable_real_time_processing=True:
    #      调用 pose_stream_handler.start_streaming()
    
    yield
    
    # 关闭流程:
    # 1. 停止 pose_stream_handler
    # 2. 关闭 connection_manager (disconnect_all)
    # 3. 关闭其他服务
```

---

## 5. 依赖与外部交互

### 5.1 依赖关系图

```
┌────────────────────────────────────────────────────────────────────┐
│                        WebSocket 模块依赖图                          │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌─────────────────┐                                               │
│  │   websocket/    │◀─────────────────────────────────────┐        │
│  │   __init__.py   │                                      │        │
│  └────────┬────────┘                                      │        │
│           │                                               │        │
│     ┌─────┴─────┐                                         │        │
│     ▼           ▼                                         │        │
│ ┌────────┐  ┌────────┐                                    │        │
│ │connection│  │pose_   │                                    │        │
│ │_manager │  │stream  │                                    │        │
│ └────┬───┘  └───┬────┘                                    │        │
│      │          │                                         │        │
│      │    ┌─────┴─────┐                                   │        │
│      │    ▼           ▼                                   │        │
│      │ ┌────────┐  ┌────────┐                             │        │
│      │ │pose_   │  │stream_ │                             │        │
│      │ │service │  │service │                             │        │
│      │ └────┬───┘  └───┬────┘                             │        │
│      │      │          │                                  │        │
│      └──────┼──────────┘                                  │        │
│             ▼                                             │        │
│      ┌─────────────┐                                      │        │
│      │  FastAPI    │◀─────────────────────────────────────┘        │
│      │  WebSocket  │                                               │
│      └─────────────┘                                               │
│                                                                    │
│  外部依赖:                                                          │
│  ├── fastapi.WebSocket, WebSocketDisconnect                         │
│  ├── pydantic.BaseModel (数据验证)                                  │
│  ├── asyncio (异步循环)                                             │
│  └── uuid (client_id 生成)                                          │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### 5.2 被调用方 (上游服务)

| 服务 | 调用方式 | 用途 |
|------|----------|------|
| **PoseService** | 构造函数注入 | 获取姿态估计数据 |
| **StreamService** | 构造函数注入 | 获取流服务状态 |
| **ConnectionManager** | 全局单例 | 管理 WebSocket 连接 |

### 5.3 调用方 (下游消费者)

| 消费者 | 调用方式 | 用途 |
|--------|----------|------|
| **stream.py 路由** | FastAPI WebSocket | 暴露 WebSocket 端点 |
| **main.py 生命周期** | app.state 存储 | 应用启动/关闭管理 |
| **测试脚本** | websockets 库 | 功能测试和性能测试 |

### 5.4 配置依赖

```python
# 从 settings.py 读取的关键配置
ENABLE_WEBSOCKETS = settings.enable_websockets           # 功能开关
ENABLE_REAL_TIME_PROCESSING = settings.enable_real_time_processing  # 实时处理开关
STREAM_FPS = settings.stream_fps                         # 流帧率
WEBSOCKET_PING_INTERVAL = settings.websocket_ping_interval
WEBSOCKET_TIMEOUT = settings.websocket_timeout
MAX_CONNECTIONS = domain_config.streaming.max_connections  # 最大连接数
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险

| 风险 | 影响 | 位置 | 缓解措施 |
|------|------|------|----------|
| **内存泄漏** | 连接未正确清理导致内存增长 | connection_manager.py:188 | 已实现 cleanup_inactive_connections，但需监控 |
| **无背压机制** | 慢消费者导致内存积压 | pose_stream.py:80-110 | 建议添加发送队列上限 |
| **单线程广播** | 大量连接时广播阻塞 | connection_manager.py:249-258 | 考虑分批发送或异步并行 |
| **JWT 未实现** | WebSocket 认证依赖 query token，但验证逻辑未完整实现 | dependencies.py:409-438 | 需完成 JWT 验证实现 |

#### 6.1.2 代码级问题

```python
# 问题 1: 异常处理过于宽泛
# connection_manager.py:44-46
except Exception as e:  # 过于宽泛，应区分具体异常类型
    logger.error(f"Error sending to client {self.client_id}: {e}")
    self.is_active = False
    raise

# 问题 2: 全局单例模式在测试时可能产生状态污染
# connection_manager.py:460-461
connection_manager = ConnectionManager()  # 全局实例

# 问题 3: 历史数据分块发送的固定延迟可能不适合高并发
# pose_stream.py:248
await asyncio.sleep(0.1)  # 硬编码延迟
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| 连接数达到上限 (100) | 继续接受连接，无限制 | 实现连接数限制和排队机制 |
| 客户端订阅所有区域 (zone_ids=[]) | 接收所有区域数据 | 正确实现，但需文档说明 |
| 消息大小超过 MTU | 依赖底层 WebSocket 分片 | 考虑应用层分片机制 |
| 网络分区导致半开连接 | 5分钟后清理 | 考虑更激进的 TCP keepalive |
| 高频数据生产 (fps > 60) | 配置验证限制为 60fps | 正确实现 |

### 6.3 改进建议

#### 6.3.1 架构改进

```python
# 建议 1: 引入发送队列实现背压
class PoseStreamHandler:
    def __init__(self, ...):
        self.send_queue = asyncio.Queue(maxsize=1000)  # 有界队列
        self.drop_count = 0  # 丢包计数
    
    async def _broadcast_pose_data(self, pose_data: PoseStreamData):
        try:
            self.send_queue.put_nowait(pose_data)
        except asyncio.QueueFull:
            self.drop_count += 1
            logger.warning(f"Queue full, dropped message. Total drops: {self.drop_count}")

# 建议 2: 分批广播优化
async def broadcast_batch(self, data_list: List[Dict], batch_size: int = 10):
    """分批发送减少事件循环阻塞"""
    for i in range(0, len(data_list), batch_size):
        batch = data_list[i:i + batch_size]
        await asyncio.gather(*[
            self._send_to_client(client_id, data)
            for client_id, data in batch
        ], return_exceptions=True)
```

#### 6.3.2 性能优化

| 优化点 | 当前实现 | 建议方案 | 预期收益 |
|--------|----------|----------|----------|
| 序列化 | 每次 JSON 编码 | 使用 orjson 或 msgpack | 2-5x 速度提升 |
| 连接索引 | Python dict + set | 考虑使用 sortedcontainers | 大规模连接时更优 |
| 数据压缩 | 未实现 | 启用 WebSocket per-message deflate | 减少带宽 50-80% |
| 批处理 | 单条发送 | 累积 16ms 数据批量发送 | 减少系统调用 |

#### 6.3.3 可观测性增强

```python
# 建议添加结构化日志和指标
class ConnectionManager:
    async def broadcast(self, ...):
        with tracer.start_span("websocket.broadcast") as span:
            span.set_attribute("stream_type", stream_type)
            span.set_attribute("target_zones", zone_ids)
            span.set_attribute("client_count", len(matching_clients))
            
            # 记录详细指标
            metrics.histogram("websocket.broadcast.clients", len(matching_clients))
            metrics.counter("websocket.messages.sent", sent_count)
            metrics.counter("websocket.messages.failed", len(failed_clients))
```

#### 6.3.4 安全加固

```python
# WebSocket 认证强化
async def websocket_pose_stream(websocket: WebSocket, token: Optional[str] = Query(None)):
    # 当前: 仅检查 token 是否存在
    # 建议: 完整 JWT 验证 + 权限检查
    
    user = await verify_jwt_token(token)
    if not user:
        await websocket.close(code=1008, reason="Invalid token")
        return
    
    # 检查 zone 访问权限
    for zone_id in zone_list:
        if not await check_zone_permission(user, zone_id):
            await websocket.close(code=1008, reason="Zone access denied")
            return
```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖点 | 优先级 |
|----------|--------|--------|
| 单元测试 | ConnectionManager 的索引操作 | P0 |
| 集成测试 | WebSocket 连接生命周期 | P0 |
| 压力测试 | 100+ 并发连接，1000 msg/s | P1 |
| 混沌测试 | 网络分区、消息丢失恢复 | P2 |
| 安全测试 | 认证绕过、越权访问 | P1 |

---

## 7. 附录

### 7.1 相关文件完整列表

**核心实现**:
- `v1/src/api/websocket/__init__.py` - 包导出
- `v1/src/api/websocket/connection_manager.py` - 连接管理器
- `v1/src/api/websocket/pose_stream.py` - 姿态流处理器

**路由与集成**:
- `v1/src/api/routers/stream.py` - WebSocket 端点定义
- `v1/src/api/main.py` - 应用生命周期集成
- `v1/src/api/dependencies.py` - 依赖注入

**配置**:
- `v1/src/config/settings.py` - 应用配置
- `v1/src/config/domains.py` - 域配置

**测试**:
- `v1/tests/integration/test_websocket_streaming.py` - 集成测试
- `v1/tests/fixtures/api_client.py` - 测试客户端
- `v1/scripts/test_websocket_streaming.py` - 手动测试脚本

**依赖服务**:
- `v1/src/services/pose_service.py` - 姿态估计服务
- `v1/src/services/stream_service.py` - 流服务

### 7.2 快速参考

```bash
# 启动 WebSocket 服务
cd v1 && python -m src.api.main

# 运行 WebSocket 测试
python v1/scripts/test_websocket_streaming.py

# WebSocket 连接 URL 格式
ws://localhost:8000/api/v1/stream/pose?zone_ids=zone1,zone2&min_confidence=0.5&max_fps=30&token=<jwt>
ws://localhost:8000/api/v1/stream/events?event_types=motion,presence&zone_ids=zone1
```

---

*文档结束*
