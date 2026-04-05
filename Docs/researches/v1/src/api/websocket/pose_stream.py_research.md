# Pose Stream Handler (`pose_stream.py`) 研究文档

## 场景与职责

`v1/src/api/websocket/pose_stream.py` 是 WiFi-DensePose API 的 **姿态数据流处理器**，负责将 PoseService 生成的姿态估计数据实时推送给 WebSocket 客户端。该模块在系统架构中扮演**数据流转换器**角色：

- **数据获取**：从 PoseService 获取当前姿态数据
- **数据处理**：格式化、过滤、增强姿态数据
- **数据分发**：通过 ConnectionManager 将数据广播给订阅客户端
- **订阅管理**：维护客户端订阅配置，支持个性化数据流
- **历史数据**：提供历史数据查询和分块传输功能

### 典型使用场景
1. **实时监控**：前端界面显示当前区域内的人体姿态和位置
2. **活动检测**：监控系统检测特定活动（如跌倒）并推送告警
3. **数据分析**：客户端请求历史数据进行行为分析
4. **区域统计**：获取特定区域的 occupancy 统计信息

## 功能点目的

### 1. PoseStreamData 数据模型（行 21-29）
**目的**：定义姿态数据流的标准数据结构

```python
class PoseStreamData(BaseModel):
    timestamp: datetime      # 数据时间戳
    zone_id: str            # 区域标识
    pose_data: Dict         # 姿态估计数据（关键点、边界框等）
    confidence: float       # 置信度分数 (0.0-1.0)
    activity: Optional[str] # 检测到的活动类型
    metadata: Optional[Dict] # 附加元数据
```

**设计价值**：
- 使用 Pydantic 进行运行时数据验证
- 确保数据格式一致性，便于客户端解析
- 支持 FastAPI 的自动文档生成

### 2. PoseStreamHandler 类（行 32-384）
**目的**：管理姿态数据流的完整生命周期

#### 核心功能矩阵

| 功能类别 | 方法 | 说明 |
|----------|------|------|
| 流控制 | `start_streaming()` | 启动数据流循环 |
| | `stop_streaming()` | 停止数据流循环 |
| | `_stream_loop()` | 主循环：获取数据→处理→广播 |
| 数据处理 | `_process_and_broadcast_pose_data()` | 按区域处理原始数据 |
| | `_broadcast_pose_data()` | 格式化并广播单个区域数据 |
| 订阅管理 | `handle_client_subscription()` | 处理客户端订阅配置 |
| | `handle_client_disconnect()` | 清理断开客户端的订阅 |
| 历史数据 | `send_historical_data()` | 分块发送历史数据 |
| 统计查询 | `send_zone_statistics()` | 发送区域统计信息 |
| 系统事件 | `broadcast_system_event()` | 广播系统级事件 |
| 配置管理 | `update_stream_config()` | 更新流配置参数 |
| 状态查询 | `get_stream_status()` | 获取流状态信息 |
| | `get_performance_metrics()` | 获取性能指标 |
| 生命周期 | `shutdown()` | 关闭处理器 |

### 3. 流配置参数（行 47-52）
```python
self.stream_config = {
    "fps": 30,              # 目标帧率
    "min_confidence": 0.5,  # 最小置信度阈值
    "include_metadata": True,  # 是否包含元数据
    "buffer_size": 100      # 缓冲区大小
}
```

## 具体技术实现

### 关键数据结构

#### 1. 订阅者字典（行 46）
```python
self.subscribers = {}  # client_id -> subscription_config
```

订阅配置结构：
```python
{
    "zone_ids": ["zone_1"],           # 订阅的区域
    "min_confidence": 0.5,            # 最小置信度
    "max_fps": 30,                    # 最大帧率
    "include_metadata": True,         # 是否包含元数据
    "stream_types": ["pose_data"],    # 订阅的数据类型
    "subscribed_at": datetime         # 订阅时间
}
```

#### 2. 流状态标志（行 44-45）
```python
self.is_streaming = False    # 是否正在流式传输
self.stream_task = None      # asyncio Task 对象
```

### 关键流程

#### 1. 主循环流程（`_stream_loop()`，行 80-110）
```python
async def _stream_loop(self):
    while self.is_streaming:
        # 1. 获取当前姿态数据
        pose_data = await self.pose_service.get_current_pose_data()
        
        # 2. 处理并广播数据
        if pose_data:
            await self._process_and_broadcast_pose_data(pose_data)
        
        # 3. 控制帧率
        await asyncio.sleep(1.0 / self.stream_config["fps"])
```

**异常处理策略**：
- 循环内异常：记录错误，暂停 1 秒后继续
- 任务取消：正常退出，标记 `is_streaming = False`
- 致命异常：记录错误，确保 `is_streaming = False`

#### 2. 数据处理流程（`_process_and_broadcast_pose_data()`，行 112-138）
```
1. 遍历每个区域的原始数据
2. 创建 PoseStreamData 对象（数据验证）
3. 过滤低置信度数据（< min_confidence）
4. 调用 _broadcast_pose_data() 广播数据
```

#### 3. 广播数据格式（`_broadcast_pose_data()`，行 140-173）
```json
{
    "type": "pose_data",
    "timestamp": "2026-04-05T08:13:15.083855",
    "zone_id": "zone_1",
    "data": {
        "pose": {...},
        "confidence": 0.85,
        "activity": "standing"
    },
    "metadata": {...}  // 可选
}
```

#### 4. 历史数据分块传输（`send_historical_data()`，行 213-270）
```
1. 从 pose_service 获取历史数据
2. 将数据分块（chunk_size = 10）
3. 逐块发送，每块间隔 0.1 秒
4. 发送完成消息
5. 错误时发送错误消息
```

### 协议与消息格式

#### WebSocket 消息类型

| 消息类型 | 方向 | 说明 |
|----------|------|------|
| `pose_data` | Server → Client | 实时姿态数据 |
| `historical_data` | Server → Client | 历史数据分块 |
| `historical_data_complete` | Server → Client | 历史数据发送完成 |
| `zone_statistics` | Server → Client | 区域统计信息 |
| `system_event` | Server → Client | 系统事件通知 |
| `subscription_updated` | Server → Client | 订阅确认 |
| `error` | Server → Client | 错误消息 |

#### 订阅更新消息格式
```json
{
    "type": "subscription_updated",
    "client_id": "uuid-string",
    "config": {
        "zone_ids": ["zone_1"],
        "min_confidence": 0.5,
        "max_fps": 30,
        "include_metadata": true,
        "stream_types": ["pose_data"],
        "subscribed_at": "2026-04-05T08:13:15.083855"
    },
    "timestamp": "2026-04-05T08:13:15.083855"
}
```

## 关键代码路径与文件引用

### 内部调用关系

```
pose_stream.py
├── PoseStreamData (Pydantic Model)
└── PoseStreamHandler
    ├── __init__() ← 注入 ConnectionManager, PoseService, StreamService
    ├── start_streaming() ← 被 main.py / orchestrator.py 调用
    │   └── _stream_loop()
    │       ├── pose_service.get_current_pose_data()
    │       └── _process_and_broadcast_pose_data()
    │           └── _broadcast_pose_data()
    │               └── connection_manager.broadcast()
    ├── handle_client_subscription() ← 被 stream.py 调用
    ├── send_historical_data() ← 被 stream.py 调用
    ├── send_zone_statistics() ← 被 stream.py 调用
    ├── broadcast_system_event() ← 内部使用
    ├── update_stream_config() ← 被管理接口调用
    ├── get_stream_status() ← 被 main.py 调用
    ├── get_performance_metrics() ← 被 main.py 调用
    └── shutdown() ← 被 main.py / orchestrator.py 调用
```

### 外部调用方

| 调用方文件 | 调用方法 | 用途 |
|------------|----------|------|
| `v1/src/api/main.py:75-79` | `__init__()` | 初始化 PoseStreamHandler |
| `v1/src/api/main.py:104-105` | `start_streaming()` | 启动实时处理 |
| `v1/src/api/main.py:119` | `shutdown()` | 应用关闭清理 |
| `v1/src/api/main.py:342` | `get_stream_status()` | API 状态查询 |
| `v1/src/api/main.py:369` | `get_performance_metrics()` | 指标查询 |
| `v1/src/services/orchestrator.py:98-102` | `__init__()` | 服务初始化 |
| `v1/src/services/orchestrator.py:175` | `start_streaming()` | 启动后台任务 |
| `v1/src/services/orchestrator.py:229` | `shutdown()` | 服务关闭 |

### 依赖的服务

```python
from src.api.websocket.connection_manager import ConnectionManager
from src.services.pose_service import PoseService
from src.services.stream_service import StreamService
```

## 依赖与外部交互

### 上游依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `asyncio` | Python 标准库 | 异步任务管理 |
| `json` | Python 标准库 | 数据处理 |
| `logging` | Python 标准库 | 日志记录 |
| `datetime` | Python 标准库 | 时间戳管理 |
| `fastapi.WebSocket` | FastAPI | WebSocket 类型提示 |
| `pydantic.BaseModel` | Pydantic | 数据模型定义 |
| `ConnectionManager` | 内部模块 | WebSocket 连接管理 |
| `PoseService` | 内部模块 | 姿态数据获取 |
| `StreamService` | 内部模块 | 流服务状态查询 |

### PoseService 交互接口

| 方法 | 用途 |
|------|------|
| `get_current_pose_data()` | 获取当前姿态数据（用于流式传输） |
| `get_historical_data()` | 获取历史数据 |
| `get_zone_statistics()` | 获取区域统计 |
| `get_performance_metrics()` | 获取性能指标 |

### ConnectionManager 交互接口

| 方法 | 用途 |
|------|------|
| `broadcast(data, stream_type, zone_ids)` | 广播姿态数据 |
| `send_to_client(client_id, data)` | 单播确认消息 |

## 风险、边界与改进建议

### 当前风险

#### 1. **帧率控制精度问题**
```python
await asyncio.sleep(1.0 / self.stream_config["fps"])
```
- 使用 `asyncio.sleep()` 控制帧率，未考虑数据处理时间
- 实际帧率 = sleep 时间 + 数据处理时间 + 广播时间
- 30 FPS 目标下，若处理耗时 50ms，实际帧率约 22 FPS

#### 2. **无背压机制**
- 当客户端处理速度慢于数据产生速度时，可能导致：
  - 客户端消息队列堆积
  - 内存持续增长
  - 最终 OOM

#### 3. **订阅过滤在客户端侧**
```python
# 当前实现：所有数据都广播，客户端自行过滤
await self.connection_manager.broadcast(
    data=broadcast_data,
    stream_type="pose",
    zone_ids=[pose_data.zone_id]  # 仅按 zone 过滤
)
```
- 未根据每个客户端的 `min_confidence` 和 `stream_types` 进行服务端过滤
- 高并发场景下，大量无效数据被发送

#### 4. **历史数据查询阻塞**
```python
historical_data = await self.pose_service.get_historical_data(...)
```
- 历史数据查询在主循环外，但仍是同步阻塞调用
- 大数据量查询可能影响实时流性能

#### 5. **配置更新竞态条件**
```python
async def update_stream_config(self, config: Dict[str, Any]):
    # ... 更新 self.stream_config ...
    await self.broadcast_system_event("stream_config_updated", ...)
```
- 配置更新和广播之间可能存在竞态
- 客户端可能收到新配置前的旧数据

### 边界情况

#### 1. **Zone 数据为空**
```python
for zone_id, zone_data in raw_pose_data.items():
    if not zone_data:
        continue  # 跳过空数据
```
- 正确处理了空数据情况

#### 2. **置信度计算**
```python
# 平均置信度计算
zone_data[zone_id]["confidence"] = (current_confidence + person_confidence) / 2
```
- 使用简单平均，未考虑人数权重
- 多人场景下置信度可能不够准确

#### 3. **历史数据分块边界**
```python
for i in range(0, len(historical_data), chunk_size):
    chunk = historical_data[i:i + chunk_size]
```
- 正确处理了非整除情况
- 但 `total_chunks` 计算使用了整数除法，可能差 1：
  ```python
  "total_chunks": (len(historical_data) + chunk_size - 1) // chunk_size  # 正确
  ```

### 改进建议

#### 1. **精确帧率控制**
```python
import time

async def _stream_loop(self):
    frame_interval = 1.0 / self.stream_config["fps"]
    next_frame_time = time.monotonic()
    
    while self.is_streaming:
        # 处理帧
        await self._process_frame()
        
        # 精确等待
        next_frame_time += frame_interval
        sleep_time = next_frame_time - time.monotonic()
        if sleep_time > 0:
            await asyncio.sleep(sleep_time)
```

#### 2. **服务端订阅过滤**
```python
async def _broadcast_pose_data(self, pose_data: PoseStreamData):
    # 根据每个订阅者的配置进行过滤
    for client_id, subscription in self.subscribers.items():
        # 检查 zone_ids
        if subscription["zone_ids"] and pose_data.zone_id not in subscription["zone_ids"]:
            continue
        
        # 检查置信度
        if pose_data.confidence < subscription["min_confidence"]:
            continue
        
        # 检查 stream_types
        if "pose_data" not in subscription["stream_types"]:
            continue
        
        # 发送给该客户端
        await self.connection_manager.send_to_client(client_id, broadcast_data)
```

#### 3. **背压机制**
```python
async def _broadcast_pose_data(self, pose_data: PoseStreamData):
    # 检查连接管理器的队列深度
    conn_metrics = await self.connection_manager.get_metrics()
    if conn_metrics.get("queue_depth", 0) > self.max_queue_depth:
        logger.warning("Backpressure: skipping frame")
        return
    # ...
```

#### 4. **历史数据异步加载**
```python
async def send_historical_data(self, ...):
    # 使用生成器逐批加载，避免一次性加载大量数据
    async for chunk in self.pose_service.get_historical_data_iter(...):
        await self.connection_manager.send_to_client(client_id, chunk)
```

#### 5. **配置版本控制**
```python
class PoseStreamHandler:
    def __init__(self, ...):
        self.config_version = 0
    
    async def update_stream_config(self, config: Dict[str, Any]):
        self.config_version += 1
        # 在广播数据中包含配置版本
        broadcast_data["config_version"] = self.config_version
```

### 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 功能完整性 | ⭐⭐⭐⭐⭐ | 覆盖数据流全生命周期 |
| 代码可读性 | ⭐⭐⭐⭐⭐ | 结构清晰，注释充分 |
| 异常处理 | ⭐⭐⭐⭐ | 基本覆盖，但部分异常处理较简单 |
| 性能优化 | ⭐⭐⭐ | 缺乏背压、精确帧率控制 |
| 可配置性 | ⭐⭐⭐⭐ | 流参数可配置，但过滤逻辑不够灵活 |
| 日志记录 | ⭐⭐⭐⭐⭐ | 详细的 emoji 日志，便于调试 |

### 日志记录特点

代码中使用了丰富的 emoji 图标增强日志可读性：
- `🚀` 启动/停止事件
- `📡` 数据获取
- `📊` 数据接收
- `📤` 数据发送
- `✅` 成功操作
- `⚠️` 警告
- `🛑` 停止事件

### 测试覆盖

相关测试文件：`v1/tests/integration/test_websocket_streaming.py`

**注意**：当前测试主要关注 WebSocket 连接层面，对 PoseStreamHandler 的业务逻辑覆盖有限。建议增加：
- 数据流循环的单元测试
- 订阅过滤逻辑的测试
- 历史数据分块传输的测试
- 性能压力测试

---

**研究完成时间**: 2026-04-05  
**文件大小**: 14,841 bytes  
**代码行数**: 384 行
