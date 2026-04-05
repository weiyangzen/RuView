# Pose Stream Handler - 研究文档

## 场景与职责

`v1/src/api/websocket/pose_stream.py` 是 WiFi-DensePose API 的姿态数据流处理模块。该模块负责从姿态估计服务获取实时数据，并通过 WebSocket 连接管理器将数据广播给订阅的客户端。

**核心职责：**
1. **实时数据流管理**：持续从 PoseService 获取姿态数据并推送给客户端
2. **数据过滤与格式化**：根据客户端订阅配置过滤数据，格式化为标准消息格式
3. **订阅管理**：管理客户端的订阅配置（区域、置信度阈值、帧率等）
4. **历史数据查询**：支持按需查询和发送历史姿态数据
5. **系统事件广播**：向所有客户端广播系统级事件（配置更新、服务状态等）

**应用场景：**
- 实时监控大屏展示多区域人员姿态
- 移动端应用接收实时姿态推送
- 数据分析系统订阅特定区域的高置信度姿态数据
- 历史数据回放和统计分析

## 功能点目的

### 1. PoseStreamData 数据模型

Pydantic 模型定义姿态数据流的标准格式：
- **timestamp**: 数据时间戳
- **zone_id**: 区域标识符
- **pose_data**: 姿态估计数据（关键点、边界框等）
- **confidence**: 置信度分数（0.0-1.0）
- **activity**: 检测到的活动类型（行走、站立等）
- **metadata**: 附加元数据（帧 ID、处理时间等）

### 2. PoseStreamHandler 类

核心处理器，实现以下功能：

| 方法 | 功能 | 调用场景 |
|------|------|----------|
| `start_streaming()` | 启动数据流循环 | 应用启动、服务恢复 |
| `stop_streaming()` | 停止数据流循环 | 应用关闭、配置变更 |
| `_stream_loop()` | 主循环，定期获取和广播数据 | 后台任务 |
| `_process_and_broadcast_pose_data()` | 处理原始数据并广播 | 每帧数据处理 |
| `handle_client_subscription()` | 处理客户端订阅配置 | 客户端连接时 |
| `send_historical_data()` | 发送历史数据（分块） | 客户端请求时 |
| `broadcast_system_event()` | 广播系统事件 | 配置更新、异常等 |

## 具体技术实现

### 关键数据结构

```python
# 流配置
self.stream_config = {
    "fps": 30,                    # 目标帧率
    "min_confidence": 0.5,        # 最小置信度阈值
    "include_metadata": True,     # 是否包含元数据
    "buffer_size": 100            # 缓冲区大小
}

# 客户端订阅配置
self.subscribers = {
    client_id: {
        "zone_ids": [],           # 订阅的区域列表
        "min_confidence": 0.5,    # 客户端自定义置信度阈值
        "max_fps": 30,            # 客户端最大帧率限制
        "include_metadata": True, # 客户端元数据偏好
        "stream_types": ["pose_data"],  # 订阅的流类型
        "subscribed_at": datetime # 订阅时间
    }
}
```

### 核心流程

#### 1. 数据流循环
```
_stream_loop()
    ├── while is_streaming:
    │   ├── pose_service.get_current_pose_data()  # 获取数据
    │   ├── _process_and_broadcast_pose_data()    # 处理并广播
    │   └── asyncio.sleep(1.0 / fps)              # 帧率控制
    └── 异常处理：
        ├── 取消异常：正常退出
        └── 其他异常：日志记录，1秒后重试
```

#### 2. 数据处理与广播
```
_process_and_broadcast_pose_data(raw_pose_data)
    ├── 遍历每个区域的数据
    │   ├── 创建 PoseStreamData 实例
    │   ├── 过滤：confidence < min_confidence 跳过
    │   └── _broadcast_pose_data()  # 广播该区域数据
    └── 异常捕获和日志记录
```

#### 3. 广播消息格式
```python
{
    "type": "pose_data",
    "timestamp": "2024-01-15T10:30:00.000Z",
    "zone_id": "zone_1",
    "data": {
        "pose": {
            "persons": [...],
            "count": 2
        },
        "confidence": 0.85,
        "activity": "walking"
    },
    "metadata": {  # 可选
        "frame_id": "frame_1234567890",
        "processing_time_ms": 45.2
    }
}
```

### 关键算法

#### 帧率控制
```python
# 使用 asyncio.sleep 实现简单帧率控制
await asyncio.sleep(1.0 / self.stream_config["fps"])

# 注意：这是目标帧率，实际帧率受 pose_service 性能影响
```

#### 历史数据分块发送
```python
chunk_size = 10
for i in range(0, len(historical_data), chunk_size):
    chunk = historical_data[i:i + chunk_size]
    await connection_manager.send_to_client(client_id, message)
    await asyncio.sleep(0.1)  # 避免客户端过载
```

#### 配置验证与边界处理
```python
async def update_stream_config(self, config: Dict[str, Any]):
    # FPS: 限制在 1-60 范围
    fps = max(1, min(60, config["fps"]))
    
    # 置信度: 限制在 0.0-1.0 范围
    confidence = max(0.0, min(1.0, config["min_confidence"]))
    
    # 缓冲区大小: 限制在 10-1000 范围
    buffer_size = max(10, min(1000, config["buffer_size"]))
```

## 关键代码路径与文件引用

### 当前文件
- **路径**: `v1/src/api/websocket/pose_stream.py`
- **大小**: 14,841 bytes
- **行数**: 384 行
- **类**: `PoseStreamData` (行 21-29), `PoseStreamHandler` (行 32-384)

### 依赖文件

| 文件/模块 | 类型 | 说明 |
|-----------|------|------|
| `fastapi.WebSocket` | 外部库 | WebSocket 类型提示 |
| `pydantic.BaseModel` | 外部库 | 数据模型基类 |
| `pydantic.Field` | 外部库 | 字段定义 |
| `ConnectionManager` | 内部模块 | WebSocket 连接管理 |
| `PoseService` | 内部服务 | 姿态数据获取 |
| `StreamService` | 内部服务 | 流服务状态管理 |

### 调用方文件

| 文件路径 | 使用方式 | 具体用途 |
|----------|----------|----------|
| `v1/src/api/main.py` | `PoseStreamHandler(connection_manager, pose_service, stream_service)` | FastAPI 应用初始化，存储在 app.state |
| `v1/src/services/orchestrator.py` | 同上 | 服务编排器统一管理 |
| `v1/src/api/routers/stream.py` | 间接通过 connection_manager | WebSocket 端点处理订阅 |

### 被调用服务

| 服务 | 方法 | 用途 |
|------|------|------|
| `PoseService` | `get_current_pose_data()` | 获取当前姿态数据 |
| `PoseService` | `get_historical_data()` | 获取历史数据 |
| `PoseService` | `get_zone_statistics()` | 获取区域统计 |
| `PoseService` | `get_performance_metrics()` | 获取性能指标 |
| `ConnectionManager` | `broadcast()` | 广播姿态数据 |
| `ConnectionManager` | `send_to_client()` | 单播消息 |
| `ConnectionManager` | `get_metrics()` | 获取连接指标 |

## 依赖与外部交互

### 外部库依赖

```python
from fastapi import WebSocket
from pydantic import BaseModel, Field
```

### 运行时交互图

```
PoseStreamHandler
├── PoseService
│   ├── get_current_pose_data()  <-- 每帧调用
│   ├── get_historical_data()    <-- 历史查询时
│   └── get_performance_metrics() <-- 指标收集时
├── ConnectionManager
│   ├── broadcast()              <-- 数据广播
│   └── send_to_client()         <-- 单播确认/错误
├── StreamService
│   └── (通过构造函数，但代码中未直接使用)
└── WebSocket Clients
    ├── 接收: pose_data, historical_data, system_event
    └── 配置: zone_ids, min_confidence, max_fps
```

### 配置依赖

通过 `stream_config` 和订阅配置动态调整：
- `fps`: 目标帧率（默认 30）
- `min_confidence`: 全局置信度阈值（默认 0.5）
- `include_metadata`: 是否包含元数据（默认 True）
- `buffer_size`: 缓冲区大小（默认 100）

## 风险、边界与改进建议

### 当前风险

#### 1. 单点故障风险
- **问题**: `_stream_loop()` 中的异常会导致整个流停止
- **代码位置**: 行 80-110
- **场景**: `pose_service.get_current_pose_data()` 持续失败
- **影响**: 所有客户端都无法接收数据

#### 2. 内存泄漏风险
- **问题**: `subscribers` 字典在客户端断开时可能未清理
- **代码位置**: 行 46，`handle_client_disconnect()` 需要被显式调用
- **风险**: 如果连接管理器直接断开连接而不通知 handler，订阅数据残留

#### 3. 广播风暴风险
- **问题**: 每个区域的数据都触发一次 `broadcast()` 调用
- **代码位置**: 行 112-138
- **场景**: 多区域（10+）同时有数据时，短时间内大量广播
- **影响**: 连接管理器压力增大，可能丢消息

#### 4. 帧率漂移
- **问题**: `asyncio.sleep(1.0 / fps)` 不考虑处理时间
- **代码位置**: 行 98
- **实际帧率**: `fps_actual = 1 / (sleep_time + processing_time)`
- **示例**: 目标 30fps，处理耗时 20ms，实际约 24fps

#### 5. 历史数据查询阻塞
- **问题**: `send_historical_data()` 是同步阻塞发送
- **代码位置**: 行 213-270
- **风险**: 大数据量时（limit=100）可能阻塞事件循环 10+ 秒

### 边界情况

#### 1. 空数据场景
- **场景**: `pose_data` 为 None 或空字典
- **处理**: 行 91-95，记录 debug 日志后继续
- **问题**: 连续空数据时，循环空转消耗 CPU

#### 2. 高置信度过滤
- **场景**: `min_confidence` 设置过高（如 0.99）
- **处理**: 行 131-132，过滤后 `continue`
- **影响**: 客户端可能长时间收不到数据，误以为连接断开

#### 3. 区域 ID 不匹配
- **场景**: 客户端订阅的区域与实际数据区域不一致
- **处理**: 依赖 `connection_manager.broadcast()` 的过滤
- **问题**: 数据已处理但未广播，资源浪费

#### 4. 快速配置变更
- **场景**: 客户端频繁修改订阅配置
- **处理**: `update_stream_config()` 行 311-338
- **边界**: 无配置版本控制，可能应用部分更新

### 改进建议

#### 1. 流循环健壮性
```python
async def _stream_loop(self):
    consecutive_errors = 0
    max_consecutive_errors = 10
    
    while self.is_streaming:
        try:
            start_time = asyncio.get_event_loop().time()
            
            pose_data = await self.pose_service.get_current_pose_data()
            if pose_data:
                await self._process_and_broadcast_pose_data(pose_data)
                consecutive_errors = 0  # 重置错误计数
            
            # 精确帧率控制
            elapsed = asyncio.get_event_loop().time() - start_time
            sleep_time = max(0, 1.0 / self.stream_config["fps"] - elapsed)
            await asyncio.sleep(sleep_time)
            
        except Exception as e:
            consecutive_errors += 1
            logger.error(f"Stream loop error ({consecutive_errors}): {e}")
            
            if consecutive_errors >= max_consecutive_errors:
                logger.critical("Max consecutive errors reached, stopping stream")
                await self.broadcast_system_event("stream_error", {"reason": "max_errors"})
                break
            
            await asyncio.sleep(1.0)
```

#### 2. 批量广播优化
```python
async def _process_and_broadcast_pose_data(self, raw_pose_data: Dict[str, Any]):
    """批量处理所有区域数据后统一广播"""
    messages_by_zone = {}
    
    for zone_id, zone_data in raw_pose_data.items():
        if not zone_data:
            continue
        
        pose_stream_data = PoseStreamData(...)
        if pose_stream_data.confidence < self.stream_config["min_confidence"]:
            continue
        
        messages_by_zone[zone_id] = self._create_broadcast_message(pose_stream_data)
    
    # 批量广播，减少连接管理器调用次数
    if messages_by_zone:
        await self.connection_manager.broadcast_batch(messages_by_zone)
```

#### 3. 历史数据异步流式发送
```python
async def send_historical_data(self, ...):
    """使用异步生成器避免阻塞"""
    chunk_size = 10
    
    async for chunk in self._get_historical_chunks(zone_id, start_time, end_time, chunk_size):
        await self.connection_manager.send_to_client(client_id, {
            "type": "historical_data_chunk",
            "data": chunk,
            "is_last": chunk.is_last
        })
        # 每块之间让出事件循环
        await asyncio.sleep(0)
```

#### 4. 订阅自动清理机制
```python
def __init__(self, ...):
    # 添加定期清理任务
    self._cleanup_task = None

async def start_streaming(self):
    # ...
    self._cleanup_task = asyncio.create_task(self._cleanup_subscribers_loop())

async def _cleanup_subscribers_loop(self):
    """定期清理无效订阅"""
    while self.is_streaming:
        await asyncio.sleep(60)
        
        active_client_ids = set(self.connection_manager.connections.keys())
        stale_subscribers = [
            client_id for client_id in self.subscribers
            if client_id not in active_client_ids
        ]
        
        for client_id in stale_subscribers:
            del self.subscribers[client_id]
            logger.info(f"Cleaned up stale subscriber: {client_id}")
```

#### 5. 自适应帧率
```python
async def _stream_loop(self):
    target_fps = self.stream_config["fps"]
    
    while self.is_streaming:
        start_time = time.monotonic()
        
        # ... 获取和处理数据 ...
        
        elapsed = time.monotonic() - start_time
        current_fps = 1.0 / elapsed if elapsed > 0 else float('inf')
        
        # 如果持续无法达到目标帧率，降低目标
        if current_fps < target_fps * 0.8:
            target_fps = max(5, int(current_fps))
            logger.warning(f"Reducing target FPS to {target_fps}")
        
        sleep_time = max(0, 1.0 / target_fps - elapsed)
        await asyncio.sleep(sleep_time)
```

#### 6. 结构化日志
```python
import structlog

logger = structlog.get_logger()

async def _broadcast_pose_data(self, pose_data: PoseStreamData):
    logger.info(
        "broadcasting_pose_data",
        zone_id=pose_data.zone_id,
        confidence=pose_data.confidence,
        person_count=len(pose_data.pose_data.get("persons", [])),
        timestamp=pose_data.timestamp.isoformat()
    )
```

### 测试覆盖建议

1. **流循环测试**: 模拟 pose_service 异常，验证重试和恢复机制
2. **性能测试**: 100+ 区域同时广播，测量延迟和吞吐量
3. **边界测试**: 空数据、超高置信度阈值、超大历史数据查询
4. **并发测试**: 多个客户端同时订阅/取消订阅
5. **故障注入**: 连接管理器广播失败时的错误处理
