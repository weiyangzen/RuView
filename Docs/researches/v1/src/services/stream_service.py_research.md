# StreamService 深度研究文档

## 1. 场景与职责

### 1.1 定位

`StreamService` 是 WiFi-DensePose API v1 的核心实时数据流服务，负责管理 WebSocket 连接、广播姿态/CSI数据、维护数据缓冲区以及提供流式传输的基础设施。它是连接后端处理逻辑与前端实时展示的关键桥梁。

### 1.2 核心职责

| 职责领域 | 具体说明 |
|---------|---------|
| WebSocket 连接管理 | 维护客户端连接集合，处理连接的添加/移除 |
| 实时数据广播 | 广播姿态数据(pose)、CSI数据、系统状态 |
| 数据缓冲 | 维护姿态和CSI数据的循环缓冲区，支持历史数据回放 |
| 心跳保活 | 定期发送心跳消息维持连接活性 |
| 统计监控 | 收集连接数、消息发送成功率等关键指标 |
| 生命周期管理 | 支持服务的启动、停止、重置操作 |

### 1.3 使用场景

1. **实时监控界面**: 前端通过 WebSocket 连接接收实时姿态数据流
2. **CSI 数据可视化**: 将原始 CSI 数据流推送给分析工具
3. **系统状态监控**: 广播服务健康状态给管理界面
4. **历史数据回放**: 新连接接入时推送近期历史数据

---

## 2. 功能点目的

### 2.1 功能清单

| 功能方法 | 目的 | 调用场景 |
|---------|------|---------|
| `initialize()` | 初始化服务状态 | 服务启动时由 Orchestrator 调用 |
| `start()` | 启动服务，开启后台流循环 | 应用启动或手动启动流服务 |
| `stop()` | 停止服务，清理资源 | 应用关闭或手动停止 |
| `add_connection()` | 接受新的 WebSocket 连接 | 有新的客户端连接时 |
| `remove_connection()` | 移除断开的连接 | 客户端断开或发送失败时 |
| `broadcast_pose_data()` | 广播姿态估计结果 | PoseService 产生新数据时 |
| `broadcast_csi_data()` | 广播 CSI 原始数据 | HardwareService 采集到新数据时 |
| `broadcast_system_status()` | 广播系统状态更新 | 系统状态变化时 |
| `send_to_connection()` | 向特定连接发送消息 | 需要定向通信时 |
| `get_status()` | 获取服务运行状态 | 健康检查、监控接口 |
| `get_metrics()` | 获取详细指标 | 性能监控、数据分析 |
| `reset()` | 重置服务状态 | 开发调试、故障恢复 |
| `health_check()` | 执行健康检查 | 定期健康检查 |

### 2.2 数据流类型

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  PoseService    │────▶│  StreamService  │────▶│  WebSocket      │
│  (姿态估计)      │     │  (数据流管理)    │     │  Clients        │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                               │
                               ▼
┌─────────────────┐     ┌─────────────────┐
│ HardwareService │────▶│  Data Buffers   │
│  (CSI采集)       │     │  (pose/csi)     │
└─────────────────┘     └─────────────────┘
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 类属性定义 (stream_service.py:24-53)

```python
class StreamService:
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        self.settings = settings                    # 配置对象
        self.domain_config = domain_config          # 域配置
        self.logger = logging.getLogger(__name__)
        
        # WebSocket 连接管理
        self.connections: Set[WebSocket] = set()                    # 活跃连接集合
        self.connection_metadata: Dict[WebSocket, Dict[str, Any]] = {}  # 连接元数据
        
        # 数据缓冲区 - 使用 deque 实现循环缓冲区
        self.pose_buffer = deque(maxlen=self.settings.stream_buffer_size)  # 姿态数据缓冲
        self.csi_buffer = deque(maxlen=self.settings.stream_buffer_size)   # CSI数据缓冲
        
        # 服务状态
        self.is_running = False
        self.last_error = None
        
        # 统计信息
        self.stats = {
            "active_connections": 0,
            "total_connections": 0,
            "messages_sent": 0,
            "messages_failed": 0,
            "data_points_streamed": 0,
            "average_latency_ms": 0.0
        }
        
        # 后台任务
        self.streaming_task = None
```

#### 3.1.2 缓冲区设计

- **类型**: `collections.deque` 循环双端队列
- **容量**: 由 `settings.stream_buffer_size` 控制（默认100）
- **行为**: 自动淘汰旧数据，保持固定大小
- **用途**: 
  - 新连接接入时发送历史数据
  - 数据流中断时的短暂缓冲

### 3.2 关键流程实现

#### 3.2.1 服务启动流程 (lines 59-69)

```python
async def start(self):
    if self.is_running:
        return
    
    self.is_running = True
    self.logger.info("Stream service started")
    
    # 启动后台流循环（如果启用实时处理）
    if self.settings.enable_real_time_processing:
        self.streaming_task = asyncio.create_task(self._streaming_loop())
```

**关键点**:
- 幂等性检查防止重复启动
- 依赖 `enable_real_time_processing` 配置决定是否启动后台任务

#### 3.2.2 后台流循环 (lines 243-262)

```python
async def _streaming_loop(self):
    try:
        while self.is_running:
            # 发送周期性心跳
            if self.connections:
                await self._broadcast_message({
                    "type": "heartbeat",
                    "timestamp": datetime.now().isoformat(),
                    "active_connections": len(self.connections)
                })
            
            # 等待下一次迭代
            await asyncio.sleep(self.settings.websocket_ping_interval)
            
    except asyncio.CancelledError:
        self.logger.info("Streaming loop cancelled")
    except Exception as e:
        self.logger.error(f"Error in streaming loop: {e}")
        self.last_error = str(e)
```

**设计特点**:
- 心跳间隔由 `websocket_ping_interval` 配置（默认60秒）
- 优雅处理取消异常
- 错误记录到 `last_error` 供监控使用

#### 3.2.3 姿态数据广播 (lines 121-138)

```python
async def broadcast_pose_data(self, pose_data: Dict[str, Any]):
    if not self.is_running:
        return
    
    # 添加到缓冲区
    self.pose_buffer.append({
        "type": "pose_data",
        "timestamp": datetime.now().isoformat(),
        "data": pose_data
    })
    
    # 广播给所有连接
    await self._broadcast_message({
        "type": "pose_update",
        "timestamp": datetime.now().isoformat(),
        "data": pose_data
    })
```

**数据流向**:
1. PoseService 调用 `broadcast_pose_data()`
2. 数据存入 `pose_buffer`
3. 消息广播给所有 WebSocket 连接

#### 3.2.4 CSI 数据广播 (lines 140-162)

```python
async def broadcast_csi_data(self, csi_data: np.ndarray, metadata: Dict[str, Any]):
    if not self.is_running:
        return
    
    # NumPy 数组转列表以便 JSON 序列化
    csi_list = csi_data.tolist() if isinstance(csi_data, np.ndarray) else csi_data
    
    # 添加到缓冲区
    self.csi_buffer.append({
        "type": "csi_data",
        "timestamp": datetime.now().isoformat(),
        "data": csi_list,
        "metadata": metadata
    })
    
    # 广播
    await self._broadcast_message({
        "type": "csi_update",
        "timestamp": datetime.now().isoformat(),
        "data": csi_list,
        "metadata": metadata
    })
```

**关键处理**:
- NumPy 数组转换为 Python 列表以支持 JSON 序列化
- 保留元数据用于后续分析

#### 3.2.5 消息广播核心逻辑 (lines 187-209)

```python
async def _broadcast_message(self, message: Dict[str, Any]):
    if not self.connections:
        return
    
    disconnected = set()
    
    for websocket in self.connections.copy():  # 复制集合避免修改迭代
        try:
            await websocket.send_text(json.dumps(message))
            self.stats["messages_sent"] += 1
            
        except Exception as e:
            self.logger.warning(f"Failed to send message to connection: {e}")
            self.stats["messages_failed"] += 1
            disconnected.add(websocket)
    
    # 清理断开连接
    for websocket in disconnected:
        await self.remove_connection(websocket)
    
    # 更新数据点统计
    if message.get("type") in ["pose_update", "csi_update"]:
        self.stats["data_points_streamed"] += 1
```

**容错设计**:
- 复制连接集合避免迭代时修改异常
- 批量收集失败连接后统一清理
- 区分消息类型统计流数据点

#### 3.2.6 初始数据推送 (lines 211-241)

```python
async def _send_initial_data(self, websocket: WebSocket):
    try:
        # 发送最近10个姿态数据
        if self.pose_buffer:
            recent_poses = list(self.pose_buffer)[-10:]
            await self.send_to_connection(websocket, {
                "type": "initial_poses",
                "timestamp": datetime.now().isoformat(),
                "data": recent_poses
            })
        
        # 发送最近5个CSI数据
        if self.csi_buffer:
            recent_csi = list(self.csi_buffer)[-5:]
            await self.send_to_connection(websocket, {
                "type": "initial_csi",
                "timestamp": datetime.now().isoformat(),
                "data": recent_csi
            })
        
        # 发送服务状态
        status = await self.get_status()
        await self.send_to_connection(websocket, {
            "type": "service_status",
            "timestamp": datetime.now().isoformat(),
            "data": status
        })
        
    except Exception as e:
        self.logger.error(f"Error sending initial data: {e}")
```

**设计意图**:
- 新连接立即获得上下文数据
- 限制历史数据量避免 overwhelming
- 包含服务状态帮助客户端初始化

### 3.3 协议与消息格式

#### 3.3.1 WebSocket 消息类型

| 消息类型 | 方向 | 说明 |
|---------|------|------|
| `pose_update` | Server→Client | 姿态数据更新 |
| `csi_update` | Server→Client | CSI数据更新 |
| `system_status` | Server→Client | 系统状态通知 |
| `heartbeat` | Server→Client | 心跳保活 |
| `initial_poses` | Server→Client | 初始姿态历史 |
| `initial_csi` | Server→Client | 初始CSI历史 |
| `service_status` | Server→Client | 服务状态 |

#### 3.3.2 消息格式示例

```json
{
  "type": "pose_update",
  "timestamp": "2026-04-05T08:27:13.688630",
  "data": {
    "persons": [...],
    "confidence": 0.85
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
stream_service.py
│
├── 被调用方 (上游)
│   ├── orchestrator.py:92-95       # ServiceOrchestrator 初始化
│   ├── orchestrator.py:150-152     # ServiceOrchestrator 启动
│   ├── api/main.py:71-72           # FastAPI 服务初始化
│   ├── api/main.py:125-126         # FastAPI 启动流服务
│   ├── api/routers/stream.py:302-328 # HTTP API 控制接口
│   └── api/websocket/pose_stream.py:38-43 # PoseStreamHandler 依赖
│
├── 调用方 (下游)
│   ├── broadcast_pose_data() ◄── pose_service.py (姿态数据产出)
│   ├── broadcast_csi_data() ◄── hardware_service.py (CSI数据产出)
│   └── WebSocket.send_text() ──▶ 客户端浏览器/应用
│
└── 依赖
    ├── Settings (settings.py:98-102)        # 流配置
    ├── DomainConfig (domains.py:186-224)    # 域配置
    └── WebSocket (fastapi)                  # WebSocket 对象
```

### 4.2 核心文件路径

| 文件 | 路径 | 关联说明 |
|------|------|---------|
| 目标文件 | `v1/src/services/stream_service.py` | 本研究对象 |
| 依赖注入 | `v1/src/api/dependencies.py:37-46` | `get_stream_service()` 工厂函数 |
| 服务编排 | `v1/src/services/orchestrator.py` | 服务生命周期管理 |
| HTTP 路由 | `v1/src/api/routers/stream.py` | REST API 控制接口 |
| WebSocket 路由 | `v1/src/api/websocket/pose_stream.py` | 流处理器 |
| 连接管理器 | `v1/src/api/websocket/connection_manager.py` | 替代连接管理方案 |
| 配置定义 | `v1/src/config/settings.py` | 流相关配置 |
| 域配置 | `v1/src/config/domains.py` | 区域/设备配置 |

### 4.3 配置项关联

```python
# settings.py 中与 StreamService 相关的配置
stream_fps: int = Field(default=30)                    # 流帧率
stream_buffer_size: int = Field(default=100)           # 缓冲区大小
websocket_ping_interval: int = Field(default=60)       # 心跳间隔
websocket_timeout: int = Field(default=300)            # 连接超时（当前未直接使用）
enable_real_time_processing: bool = Field(default=True) # 启用实时处理
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| `Settings` | 配置类 | 获取流配置参数 |
| `DomainConfig` | 配置类 | 获取区域/设备配置 |
| `WebSocket` (FastAPI) | 第三方类 | WebSocket 连接对象 |
| `deque` (collections) | 标准库 | 循环缓冲区实现 |
| `numpy` | 第三方库 | CSI 数据处理 |

### 5.2 服务间交互

#### 5.2.1 与 PoseService 的交互

```
PoseService.process_csi_data() 
    └── 产出姿态数据
        └── StreamService.broadcast_pose_data() 
            └── 推送给 WebSocket 客户端
```

#### 5.2.2 与 HardwareService 的交互

```
HardwareService._process_collected_data()
    └── 产出 CSI 数据
        └── (潜在调用) StreamService.broadcast_csi_data()
```

**注意**: 当前代码中 HardwareService 并未直接调用 StreamService，而是通过 PoseStreamHandler 间接使用。

#### 5.2.3 与 PoseStreamHandler 的关系

`PoseStreamHandler` (`v1/src/api/websocket/pose_stream.py`) 是更高层的流处理器：

```python
# pose_stream.py:35-43
class PoseStreamHandler:
    def __init__(
        self,
        connection_manager: ConnectionManager,  # 使用 ConnectionManager
        pose_service: PoseService,
        stream_service: StreamService           # 保留 StreamService 依赖
    ):
```

**设计观察**: 存在两个并行的连接管理方案：
1. `StreamService` - 内置简单连接管理
2. `ConnectionManager` - 更复杂的专用管理器

### 5.3 配置依赖详解

```python
# 来自 settings.py

# 流性能配置
stream_fps = 30                    # 控制 PoseStreamHandler 的拉取频率
stream_buffer_size = 100           # pose_buffer 和 csi_buffer 的容量

# WebSocket 保活配置
websocket_ping_interval = 60       # _streaming_loop 的睡眠间隔
websocket_timeout = 300            # 连接超时（当前未直接使用）

# 功能开关
enable_real_time_processing = True # 是否启动 _streaming_loop
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发安全风险

**问题**: `_broadcast_message()` 中遍历 `self.connections` 时存在并发修改风险

```python
# 当前实现 (line 194)
for websocket in self.connections.copy():  # 复制集合
```

虽然使用了 `.copy()`，但在高并发场景下：
- 连接在迭代过程中可能被其他任务修改
- `disconnected` 集合清理是异步的，可能延迟

**风险等级**: 中

#### 6.1.2 内存泄漏风险

**问题**: `connection_metadata` 字典在连接异常断开时可能未清理

```python
# remove_connection (lines 107-119)
async def remove_connection(self, websocket: WebSocket):
    if websocket in self.connections:
        self.connections.remove(websocket)
        self.connection_metadata.pop(websocket, None)  # 尝试清理
```

如果 `remove_connection` 未被调用（如异常中断），元数据将残留。

**风险等级**: 低

#### 6.1.3 消息丢失风险

**问题**: 缓冲区满时旧数据自动丢弃，无持久化机制

```python
self.pose_buffer = deque(maxlen=self.settings.stream_buffer_size)
```

对于关键应用，缓冲区溢出导致的数据丢失不可接受。

**风险等级**: 中（取决于应用场景）

#### 6.1.4 单点故障风险

**问题**: 所有连接共享同一个广播循环，一个慢客户端可能阻塞整体

```python
# _broadcast_message 中是顺序发送
for websocket in self.connections.copy():
    await websocket.send_text(...)  # 阻塞直到发送完成
```

**风险等级**: 高（高并发场景）

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 0 个连接 | 心跳和广播直接返回 | 资源浪费（空循环） |
| 1000+ 连接 | 顺序遍历发送 | 延迟累积，尾部客户端体验差 |
| 消息序列化失败 | 记录日志，标记断开 | 单个消息失败影响其他客户端 |
| 缓冲区满 | 自动丢弃旧数据 | 历史数据不完整 |
| 后台任务取消 | 捕获 CancelledError | 无优雅关闭保证 |

### 6.3 改进建议

#### 6.3.1 架构层面

**建议 1: 统一连接管理方案**

当前存在两个并行的连接管理实现：
- `StreamService` 内置的简单管理
- `ConnectionManager` 的复杂管理

建议：
```python
# 方案 A: StreamService 委托给 ConnectionManager
class StreamService:
    def __init__(self, settings, domain_config, connection_manager):
        self.connection_manager = connection_manager
        
    async def broadcast_pose_data(self, pose_data):
        await self.connection_manager.broadcast(...)
```

**建议 2: 引入消息队列解耦**

```python
# 使用 asyncio.Queue 解耦生产和消费
class StreamService:
    def __init__(self, ...):
        self.message_queue = asyncio.Queue(maxsize=1000)
        self.dispatch_task = None
    
    async def start(self):
        self.dispatch_task = asyncio.create_task(self._dispatch_loop())
    
    async def broadcast_pose_data(self, pose_data):
        await self.message_queue.put({"type": "pose", "data": pose_data})
    
    async def _dispatch_loop(self):
        while self.is_running:
            message = await self.message_queue.get()
            await self._broadcast_to_all(message)
```

#### 6.3.2 性能优化

**建议 3: 并发发送优化**

```python
async def _broadcast_message(self, message: Dict[str, Any]):
    if not self.connections:
        return
    
    # 并发发送，设置超时
    async def send_with_timeout(ws):
        try:
            await asyncio.wait_for(
                ws.send_text(json.dumps(message)),
                timeout=5.0
            )
            return True, None
        except Exception as e:
            return False, ws
    
    # 并发执行所有发送
    results = await asyncio.gather(
        *[send_with_timeout(ws) for ws in self.connections.copy()],
        return_exceptions=True
    )
    
    # 批量清理失败连接
    failed = [ws for success, ws in results if not success and ws]
    for ws in failed:
        await self.remove_connection(ws)
```

**建议 4: 分级广播策略**

```python
async def broadcast_pose_data(self, pose_data: Dict[str, Any], priority: str = "normal"):
    """支持优先级的广播"""
    message = {
        "type": "pose_update",
        "timestamp": datetime.now().isoformat(),
        "data": pose_data,
        "priority": priority
    }
    
    if priority == "high":
        # 高优先级：立即发送，使用独立任务
        asyncio.create_task(self._broadcast_message(message))
    else:
        # 普通优先级：加入队列批量处理
        await self.message_buffer.put(message)
```

#### 6.3.3 可靠性增强

**建议 5: 添加持久化缓冲区**

```python
class PersistentBuffer:
    """支持持久化的缓冲区"""
    
    def __init__(self, maxlen: int, persist_path: Optional[str] = None):
        self.memory_buffer = deque(maxlen=maxlen)
        self.persist_path = persist_path
        self.wal = []  # Write-ahead log
    
    def append(self, item):
        self.memory_buffer.append(item)
        if self.persist_path:
            self.wal.append(item)
            if len(self.wal) >= 10:
                self._flush_wal()
    
    def _flush_wal(self):
        # 异步写入磁盘
        pass
```

**建议 6: 连接健康检查增强**

```python
async def _connection_health_loop(self):
    """定期检测连接健康状态"""
    while self.is_running:
        stale_connections = []
        
        for ws, meta in self.connection_metadata.items():
            last_pong = meta.get("last_pong")
            if last_pong and (datetime.now() - last_pong).seconds > self.settings.websocket_timeout:
                stale_connections.append(ws)
        
        for ws in stale_connections:
            await self.remove_connection(ws)
        
        await asyncio.sleep(30)
```

#### 6.3.4 可观测性增强

**建议 7: 详细指标收集**

```python
self.stats = {
    # 现有指标
    "active_connections": 0,
    "total_connections": 0,
    "messages_sent": 0,
    "messages_failed": 0,
    
    # 建议新增
    "bytes_sent": 0,                    # 总发送字节
    "broadcast_latency_ms": [],         # 广播延迟分布
    "connection_duration": {},          # 连接时长统计
    "message_types": defaultdict(int),  # 各类型消息计数
    "peak_connections": 0,              # 峰值连接数
}
```

### 6.4 测试覆盖建议

基于对测试文件的分析 (`test_websocket_streaming.py`, `test_streaming_pipeline.py`)，建议补充：

1. **压力测试**: 1000+ 并发连接场景
2. **故障注入测试**: 网络分区、客户端异常断开
3. **长连接稳定性测试**: 7x24 小时运行
4. **内存泄漏测试**: 连接频繁创建/销毁场景

---

## 7. 总结

`StreamService` 是 WiFi-DensePose API 的核心实时数据流组件，提供了基础的 WebSocket 连接管理和数据广播功能。其设计简洁，适用于中等规模的实时数据流场景。

**核心优势**:
- 代码结构清晰，职责单一
- 内置缓冲机制支持历史数据回放
- 完善的统计和监控接口

**主要局限**:
- 顺序广播可能成为性能瓶颈
- 缺乏消息持久化机制
- 与 `ConnectionManager` 存在功能重叠

**演进方向**:
- 与 `ConnectionManager` 合并统一
- 引入消息队列解耦
- 添加持久化层保障数据可靠性
- 实现分级广播策略优化延迟

---

*文档生成时间: 2026-04-05*
*研究对象: v1/src/services/stream_service.py (397 lines)*
*代码版本: WiFi-DensePose v1.0.0*
