# StreamService 研究文档

## 文件信息
- **目标文件**: `v1/src/services/stream_service.py`
- **文件大小**: 397 行
- **研究执行器**: kimi (k2p5)
- **研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 业务场景

`StreamService` 是 WiFi-DensePose API 的**实时数据流服务**，负责处理以下核心业务场景：

1. **实时姿态数据流**: 将 WiFi CSI (Channel State Information) 数据处理后的人体姿态估计结果，通过 WebSocket 实时推送给客户端
2. **CSI 原始数据流**: 向订阅客户端广播原始 CSI 数据，用于调试和分析
3. **系统状态广播**: 向所有连接客户端广播系统健康状态和事件通知
4. **多客户端管理**: 支持多个 WebSocket 客户端同时连接，维护连接生命周期

### 1.2 服务定位

在系统架构中，`StreamService` 位于**服务层**，作为**数据流中枢**：

```
┌─────────────────────────────────────────────────────────────┐
│                      客户端层 (Web/Mobile)                    │
└───────────────────────┬─────────────────────────────────────┘
                        │ WebSocket
┌───────────────────────▼─────────────────────────────────────┐
│                   API 层 (FastAPI)                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ stream.py   │  │ pose.py     │  │ health.py           │  │
│  │ (WebSocket) │  │ (REST API)  │  │ (Health Check)      │  │
│  └──────┬──────┘  └─────────────┘  └─────────────────────┘  │
└─────────┼─────────────────────────────────────────────────────┘
          │ Depends(get_stream_service)
┌─────────▼─────────────────────────────────────────────────────┐
│                   服务层 (Services)                            │
│  ┌─────────────────┐  ┌─────────────┐  ┌─────────────────┐   │
│  │ StreamService   │  │ PoseService │  │ HardwareService │   │
│  │ ← 本研究目标     │  │ (姿态估计)   │  │ (硬件接口)       │   │
│  └────────┬────────┘  └─────────────┘  └─────────────────┘   │
└───────────┼─────────────────────────────────────────────────────┘
            │
┌───────────▼─────────────────────────────────────────────────────┐
│              WebSocket 连接管理层 (ConnectionManager)            │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

| 职责类别 | 具体职责 | 对应方法 |
|---------|---------|---------|
| 连接管理 | WebSocket 连接的生命周期管理 | `add_connection()`, `remove_connection()` |
| 数据广播 | 向所有连接客户端广播数据 | `broadcast_pose_data()`, `broadcast_csi_data()`, `_broadcast_message()` |
| 数据缓冲 | 维护姿态和 CSI 数据的循环缓冲区 | `pose_buffer`, `csi_buffer` |
| 心跳维护 | 定期发送心跳包检测连接活性 | `_streaming_loop()` |
| 状态监控 | 提供服务状态和性能指标 | `get_status()`, `get_metrics()`, `health_check()` |
| 服务控制 | 启动/停止流服务 | `start()`, `stop()` |

---

## 2. 功能点目的

### 2.1 功能点清单

| 功能点 | 目的 | 优先级 |
|-------|------|-------|
| WebSocket 连接管理 | 维护客户端连接集合，处理连接建立和断开 | P0 |
| 姿态数据广播 | 将姿态估计结果实时推送给订阅客户端 | P0 |
| CSI 数据广播 | 广播原始 CSI 数据用于调试 | P1 |
| 心跳机制 | 保持连接活性，检测死连接 | P0 |
| 数据缓冲 | 为新连接提供历史数据回放 | P1 |
| 系统状态广播 | 广播系统事件和状态变更 | P1 |
| 统计监控 | 收集流服务性能指标 | P2 |

### 2.2 功能详细说明

#### 2.2.1 WebSocket 连接管理

**目的**: 管理多个客户端的 WebSocket 连接，确保数据能够可靠地推送到所有订阅者。

**关键设计**:
- 使用 `Set[WebSocket]` 存储活跃连接，保证唯一性
- 使用 `Dict[WebSocket, Dict]` 存储连接元数据（连接时间、User-Agent、IP 等）
- 新连接建立时自动发送历史数据（最近 10 条姿态数据 + 最近 5 条 CSI 数据）

#### 2.2.2 姿态数据广播

**目的**: 将 `PoseService` 处理后的姿态估计结果实时分发给客户端。

**数据格式**:
```python
{
    "type": "pose_update",
    "timestamp": "2026-04-05T08:23:28.694943",
    "data": {
        "persons": [...],
        "confidence": 0.85,
        "zone_id": "living_room"
    }
}
```

#### 2.2.3 心跳机制

**目的**: 检测死连接，及时清理无效客户端，释放资源。

**实现方式**:
- 后台任务 `_streaming_loop()` 定期执行
- 间隔由 `settings.websocket_ping_interval` 控制（默认 60 秒）
- 发送心跳消息包含当前活跃连接数

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 服务启动流程

```python
async def start(self):
    """Start the stream service."""
    if self.is_running:
        return
    
    self.is_running = True
    self.logger.info("Stream service started")
    
    # Start background streaming task
    if self.settings.enable_real_time_processing:
        self.streaming_task = asyncio.create_task(self._streaming_loop())
```

**流程说明**:
1. 检查服务是否已在运行，避免重复启动
2. 设置 `is_running` 标志
3. 如果启用实时处理，创建后台任务运行心跳循环

#### 3.1.2 客户端连接建立流程

```python
async def add_connection(self, websocket: WebSocket, metadata: Dict[str, Any] = None):
    """Add a new WebSocket connection."""
    try:
        await websocket.accept()                    # 1. 接受 WebSocket 连接
        self.connections.add(websocket)             # 2. 添加到连接集合
        self.connection_metadata[websocket] = metadata or {}  # 3. 存储元数据
        
        self.stats["active_connections"] = len(self.connections)
        self.stats["total_connections"] += 1
        
        # Send initial data if available
        await self._send_initial_data(websocket)    # 4. 发送历史数据
        
    except Exception as e:
        self.logger.error(f"Error adding WebSocket connection: {e}")
        raise
```

#### 3.1.3 数据广播流程

```python
async def _broadcast_message(self, message: Dict[str, Any]):
    """Broadcast message to all connected clients."""
    if not self.connections:
        return
    
    disconnected = set()
    
    for websocket in self.connections.copy():       # 1. 遍历所有连接（复制避免修改迭代）
        try:
            await websocket.send_text(json.dumps(message))  # 2. 发送 JSON 消息
            self.stats["messages_sent"] += 1
            
        except Exception as e:
            self.logger.warning(f"Failed to send message to connection: {e}")
            self.stats["messages_failed"] += 1
            disconnected.add(websocket)             # 3. 记录失效连接
    
    # Remove disconnected clients
    for websocket in disconnected:
        await self.remove_connection(websocket)     # 4. 清理失效连接
```

#### 3.1.4 心跳循环流程

```python
async def _streaming_loop(self):
    """Background streaming loop for periodic updates."""
    try:
        while self.is_running:
            # Send periodic heartbeat
            if self.connections:
                await self._broadcast_message({
                    "type": "heartbeat",
                    "timestamp": datetime.now().isoformat(),
                    "active_connections": len(self.connections)
                })
            
            # Wait for next iteration
            await asyncio.sleep(self.settings.websocket_ping_interval)
            
    except asyncio.CancelledError:
        self.logger.info("Streaming loop cancelled")
    except Exception as e:
        self.logger.error(f"Error in streaming loop: {e}")
        self.last_error = str(e)
```

### 3.2 数据结构

#### 3.2.1 核心数据结构

```python
class StreamService:
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        # WebSocket 连接管理
        self.connections: Set[WebSocket] = set()
        self.connection_metadata: Dict[WebSocket, Dict[str, Any]] = {}
        
        # 循环缓冲区（自动丢弃旧数据）
        self.pose_buffer = deque(maxlen=self.settings.stream_buffer_size)  # 姿态数据缓冲
        self.csi_buffer = deque(maxlen=self.settings.stream_buffer_size)   # CSI 数据缓冲
        
        # 服务状态
        self.is_running = False
        self.last_error = None
        
        # 统计信息
        self.stats = {
            "active_connections": 0,      # 当前活跃连接数
            "total_connections": 0,       # 历史总连接数
            "messages_sent": 0,           # 成功发送消息数
            "messages_failed": 0,         # 发送失败消息数
            "data_points_streamed": 0,    # 数据点流计数
            "average_latency_ms": 0.0     # 平均延迟（当前未实际计算）
        }
        
        # 后台任务引用
        self.streaming_task = None
```

#### 3.2.2 缓冲区数据格式

```python
# 姿态数据缓冲区条目
{
    "type": "pose_data",
    "timestamp": "2026-04-05T08:23:28.694943",
    "data": {
        "persons": [...],
        "confidence": 0.85
    }
}

# CSI 数据缓冲区条目
{
    "type": "csi_data",
    "timestamp": "2026-04-05T08:23:28.694943",
    "data": [...],  # numpy array converted to list
    "metadata": {
        "router_id": "main_router",
        "frequency": 5.0
    }
}
```

### 3.3 协议与消息格式

#### 3.3.1 WebSocket 消息类型

| 消息类型 | 方向 | 用途 |
|---------|------|------|
| `pose_update` | Server → Client | 姿态数据更新 |
| `csi_update` | Server → Client | CSI 数据更新 |
| `system_status` | Server → Client | 系统状态通知 |
| `heartbeat` | Server → Client | 心跳包 |
| `initial_poses` | Server → Client | 新连接初始姿态数据 |
| `initial_csi` | Server → Client | 新连接初始 CSI 数据 |
| `service_status` | Server → Client | 服务状态信息 |
| `ping` | Client → Server | 客户端心跳 |
| `pong` | Server → Client | 心跳响应 |
| `update_config` | Client → Server | 更新订阅配置 |

#### 3.3.2 消息格式示例

**姿态更新消息**:
```json
{
    "type": "pose_update",
    "timestamp": "2026-04-05T08:23:28.694943",
    "data": {
        "persons": [
            {
                "person_id": 0,
                "confidence": 0.85,
                "keypoints": [...],
                "bounding_box": {...},
                "activity": "standing"
            }
        ],
        "zone_summary": {"living_room": 1}
    }
}
```

**心跳消息**:
```json
{
    "type": "heartbeat",
    "timestamp": "2026-04-05T08:23:28.694943",
    "active_connections": 5
}
```

### 3.4 配置参数

`StreamService` 依赖以下配置项（来自 `Settings` 类）：

| 配置项 | 默认值 | 说明 |
|-------|-------|------|
| `stream_buffer_size` | 100 | 循环缓冲区大小 |
| `stream_fps` | 30 | 目标流帧率 |
| `websocket_ping_interval` | 60 | 心跳间隔（秒） |
| `websocket_timeout` | 300 | WebSocket 超时（秒） |
| `enable_real_time_processing` | True | 是否启用实时处理 |

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
stream_service.py
    │
    ├── 被调用方 (调用 StreamService)
    │   ├── src/api/dependencies.py:38
    │   │   └── get_stream_service() → StreamService
    │   ├── src/api/routers/stream.py:270, 303, 333
    │   │   ├── get_stream_status() → stream_service.get_status()
    │   │   ├── start_streaming() → stream_service.start()
    │   │   └── stop_streaming() → stream_service.stop()
    │   ├── src/api/routers/health.py:139
    │   │   └── health_check() → stream_service.health_check()
    │   ├── src/services/orchestrator.py:93-94, 151-152, 253-254, 308-309
    │   │   ├── _initialize_application_services()
    │   │   ├── _start_application_services()
    │   │   ├── _shutdown_application_services()
    │   │   └── reset_services()
    │   └── src/api/websocket/pose_stream.py:39, 43
    │       └── PoseStreamHandler.__init__() 接收 stream_service
    │
    ├── 调用方 (StreamService 调用)
    │   └── FastAPI WebSocket (外部库)
    │       └── websocket.send_text(), websocket.accept(), websocket.close()
    │
    └── 依赖配置
        ├── src/config/settings.py:99-102
        │   └── stream_fps, stream_buffer_size, websocket_ping_interval, websocket_timeout
        └── src/config/domains.py:186-224
            └── StreamingConfig (fps, buffer_size, ping_interval, timeout)
```

### 4.2 关键代码路径

#### 路径 1: 服务初始化
```
src/api/main.py:71
    → get_stream_service() [src/api/dependencies.py:38]
        → StreamService.__init__() [src/services/stream_service.py:24]
            → StreamService.initialize() [src/services/stream_service.py:55]
```

#### 路径 2: WebSocket 连接建立
```
src/api/routers/stream.py:68-153 (websocket_pose_stream)
    → connection_manager.connect() [src/api/websocket/connection_manager.py:125]
    → 同时 StreamService.add_connection() 未被直接调用，由 ConnectionManager 管理
```

**注意**: 当前代码存在设计不一致 - `StreamService` 提供了 `add_connection()` 方法但未被使用，实际连接管理由 `ConnectionManager` 处理。

#### 路径 3: 数据广播
```
src/api/websocket/pose_stream.py:140-173 (_broadcast_pose_data)
    → connection_manager.broadcast() [src/api/websocket/connection_manager.py:230]
    
# 或内部广播
src/services/stream_service.py:121-138 (broadcast_pose_data)
    → _broadcast_message() [src/services/stream_service.py:187-209]
```

#### 路径 4: 健康检查
```
src/api/routers/health.py:55-188 (health_check)
    → stream_service.health_check() [src/services/stream_service.py:373-393]
```

### 4.3 相关文件清单

| 文件路径 | 与 StreamService 的关系 |
|---------|------------------------|
| `v1/src/api/dependencies.py` | 依赖注入，创建 StreamService 实例 |
| `v1/src/api/routers/stream.py` | HTTP API 路由，控制流服务启停 |
| `v1/src/api/routers/health.py` | 健康检查端点，调用 health_check() |
| `v1/src/api/websocket/connection_manager.py` | WebSocket 连接管理（实际使用） |
| `v1/src/api/websocket/pose_stream.py` | 姿态流处理器，使用 stream_service |
| `v1/src/services/orchestrator.py` | 服务编排器，管理 StreamService 生命周期 |
| `v1/src/config/settings.py` | 配置定义（stream_buffer_size, websocket_ping_interval 等） |
| `v1/src/config/domains.py` | 域配置（StreamingConfig） |
| `v1/tests/integration/test_websocket_streaming.py` | WebSocket 流测试 |
| `v1/tests/integration/test_streaming_pipeline.py` | 流管道集成测试 |

---

## 5. 依赖与外部交互

### 5.1 依赖清单

#### 5.1.1 内部依赖

| 依赖模块 | 用途 | 导入位置 |
|---------|------|---------|
| `src.config.settings.Settings` | 配置访问 | 行 15 |
| `src.config.domains.DomainConfig` | 域配置 | 行 16 |

#### 5.1.2 外部依赖

| 依赖包 | 用途 | 版本要求 |
|-------|------|---------|
| `fastapi.WebSocket` | WebSocket 连接类型 | FastAPI >= 0.100.0 |
| `numpy` | CSI 数据处理 | >=1.24.0 |
| `asyncio` | 异步任务管理 | 标准库 |

### 5.2 外部交互

#### 5.2.1 与 ConnectionManager 的关系

当前架构中存在**职责重叠**问题：

- `StreamService` 提供了连接管理方法（`add_connection`, `remove_connection`）
- 但实际 WebSocket 连接管理由 `ConnectionManager` 处理
- `PoseStreamHandler` 使用 `ConnectionManager` 进行广播

**建议**: 统一连接管理职责，或明确分工。

#### 5.2.2 与 PoseService 的交互

```
PoseService (姿态估计)
    ↓ 生成姿态数据
PoseStreamHandler (流处理器)
    ↓ 调用 broadcast
ConnectionManager (连接管理)
    ↓ 分发到各客户端
WebSocket Clients
```

`StreamService` 的 `broadcast_pose_data()` 方法目前**未被直接调用**，实际广播由 `PoseStreamHandler` 通过 `ConnectionManager` 完成。

### 5.3 配置依赖

```python
# 来自 Settings 类的配置项
self.settings.stream_buffer_size      # 缓冲区大小
self.settings.websocket_ping_interval # 心跳间隔
self.settings.websocket_timeout       # 超时时间
self.settings.stream_fps              # 流帧率
self.settings.enable_real_time_processing  # 启用实时处理
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 代码级风险

| 风险 | 严重程度 | 描述 | 位置 |
|------|---------|------|------|
| 方法未实现 | 中 | `shutdown()` 方法被调用但不存在 | orchestrator.py:253-254 |
| 职责重叠 | 中 | `StreamService` 和 `ConnectionManager` 都管理连接 | 全局 |
| 死代码 | 低 | `add_connection()`/`remove_connection()` 未被使用 | 行 88-119 |
| 延迟计算缺失 | 低 | `average_latency_ms` 始终为 0 | 行 49 |
| 异常处理粗糙 | 低 | 广播异常仅记录警告，无重试机制 | 行 199-202 |

#### 6.1.2 运行时风险

| 风险 | 严重程度 | 描述 |
|------|---------|------|
| 内存泄漏 | 中 | `connection_metadata` 字典在连接断开时可能未清理 |
| 广播阻塞 | 高 | 同步遍历所有连接发送，单个慢连接会阻塞其他连接 |
| 无连接限流 | 中 | 无最大连接数限制，可能导致资源耗尽 |
| 心跳间隔固定 | 低 | 无法根据网络状况动态调整心跳频率 |

### 6.2 边界条件

#### 6.2.1 已处理的边界

- **空连接列表**: `_broadcast_message()` 在 `self.connections` 为空时直接返回
- **服务未启动**: 广播方法检查 `is_running` 标志
- **连接异常**: 发送失败时记录并标记为断开
- **取消任务**: `_streaming_loop()` 正确处理 `CancelledError`

#### 6.2.2 未处理的边界

- **消息大小限制**: 无单条消息大小限制
- **广播超时**: 无单客户端发送超时控制
- **缓冲区溢出**: `deque` 自动丢弃旧数据，但无告警机制
- **并发广播**: 无广播队列，可能并发执行导致资源竞争

### 6.3 改进建议

#### 6.3.1 架构改进

```python
# 建议 1: 统一连接管理职责
# 方案 A: StreamService 委托给 ConnectionManager
class StreamService:
    async def add_connection(self, websocket, metadata=None):
        # 委托给 ConnectionManager
        return await connection_manager.connect(websocket, "stream", **metadata)

# 方案 B: 移除 StreamService 的连接管理，专注于数据流
class StreamService:
    # 移除 connections, connection_metadata 相关代码
    # 专注于数据缓冲和广播逻辑
```

#### 6.3.2 性能改进

```python
# 建议 2: 异步广播优化
async def _broadcast_message(self, message: Dict[str, Any]):
    """优化后的广播方法 - 使用 gather 并发发送"""
    if not self.connections:
        return
    
    message_json = json.dumps(message)
    
    # 创建发送任务
    async def send_to(websocket):
        try:
            await websocket.send_text(message_json)
            return (websocket, True, None)
        except Exception as e:
            return (websocket, False, e)
    
    # 并发发送，设置超时
    tasks = [send_to(ws) for ws in self.connections.copy()]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    # 处理结果
    for websocket, success, error in results:
        if success:
            self.stats["messages_sent"] += 1
        else:
            self.stats["messages_failed"] += 1
            await self.remove_connection(websocket)
```

#### 6.3.3 功能增强

```python
# 建议 3: 添加消息队列和背压控制
class StreamService:
    def __init__(self, settings, domain_config):
        # ... 现有初始化 ...
        self.message_queue = asyncio.Queue(maxsize=1000)
        self._broadcast_task = None
    
    async def start(self):
        # ... 现有启动逻辑 ...
        self._broadcast_task = asyncio.create_task(self._broadcast_worker())
    
    async def _broadcast_worker(self):
        """独立广播工作线程"""
        while self.is_running:
            try:
                message = await asyncio.wait_for(
                    self.message_queue.get(), 
                    timeout=1.0
                )
                await self._broadcast_message(message)
            except asyncio.TimeoutError:
                continue
            except asyncio.CancelledError:
                break
    
    async def broadcast_pose_data(self, pose_data: Dict[str, Any]):
        """非阻塞广播 - 放入队列"""
        try:
            self.message_queue.put_nowait({
                "type": "pose_update",
                "timestamp": datetime.now().isoformat(),
                "data": pose_data
            })
        except asyncio.QueueFull:
            self.logger.warning("Broadcast queue full, dropping message")
            self.stats["messages_dropped"] += 1
```

#### 6.3.4 监控增强

```python
# 建议 4: 实现真实的延迟计算
async def _broadcast_message(self, message: Dict[str, Any]):
    """带延迟统计的广播"""
    if not self.connections:
        return
    
    start_time = time.time()
    disconnected = set()
    
    for websocket in self.connections.copy():
        send_start = time.time()
        try:
            await websocket.send_text(json.dumps(message))
            send_latency = (time.time() - send_start) * 1000
            self._update_latency_stats(send_latency)
            self.stats["messages_sent"] += 1
        except Exception as e:
            disconnected.add(websocket)
    
    # 清理和更新统计...

def _update_latency_stats(self, latency_ms: float):
    """更新延迟统计 - 使用滑动窗口平均"""
    alpha = 0.1  # 平滑因子
    self.stats["average_latency_ms"] = (
        alpha * latency_ms + 
        (1 - alpha) * self.stats["average_latency_ms"]
    )
```

### 6.4 测试覆盖建议

基于对测试文件的分析，建议增加以下测试：

1. **并发广播测试**: 验证多客户端并发接收
2. **内存压力测试**: 验证长时间运行的内存稳定性
3. **断网恢复测试**: 验证连接异常后的恢复行为
4. **大消息测试**: 验证大数据包的传输行为
5. **背压测试**: 验证生产速度超过消费速度时的行为

---

## 7. 总结

`StreamService` 是 WiFi-DensePose API 中负责实时数据流的核心服务，提供了 WebSocket 连接管理、数据广播、心跳维护等基础功能。

### 7.1 当前状态评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 功能完整性 | 7/10 | 基础功能完备，但部分方法未被使用 |
| 代码质量 | 6/10 | 结构清晰，但存在职责重叠和死代码 |
| 性能优化 | 5/10 | 同步广播可能成为瓶颈 |
| 错误处理 | 6/10 | 基本异常捕获，但无重试机制 |
| 可维护性 | 7/10 | 文档和类型注解良好 |

### 7.2 关键发现

1. **架构不一致**: `StreamService` 和 `ConnectionManager` 存在职责重叠
2. **死代码**: `add_connection()`/`remove_connection()` 未被实际调用
3. **性能隐患**: 同步遍历广播可能成为高并发瓶颈
4. **监控缺失**: `average_latency_ms` 统计未实际实现

### 7.3 优先级建议

1. **P0**: 解决 `shutdown()` 方法缺失问题（orchestrator 调用但不存在）
2. **P1**: 明确 `StreamService` 和 `ConnectionManager` 的职责边界
3. **P2**: 优化广播性能，考虑异步并发发送
4. **P3**: 实现真实的延迟统计和监控指标
