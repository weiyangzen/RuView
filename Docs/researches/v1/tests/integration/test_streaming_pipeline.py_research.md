# test_streaming_pipeline.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
- **路径**: `v1/tests/integration/test_streaming_pipeline.py`
- **类型**: 集成测试文件
- **测试框架**: pytest + asyncio
- **代码行数**: 729 行

### 1.2 核心职责
本测试文件负责验证 WiFi-DensePose 系统的实时流式管道（Streaming Pipeline）的完整性和性能。该管道实现了从 CSI/姿态数据收集到 WebSocket 客户端分发的实时数据流，支持多客户端并发、缓冲管理、错误恢复等关键功能。

### 1.3 业务场景
- **实时监控**: 将姿态估计结果实时推送到多个监控客户端
- **多路流处理**: 支持多个路由器/区域的并发数据流
- **低延迟传输**: 确保端到端延迟 < 200ms
- **高可用性**: 客户端断线重连、错误恢复
- **背压处理**: 缓冲区溢出时的帧丢弃策略

---

## 2. 功能点目的

### 2.1 测试覆盖功能

| 测试类 | 测试方法 | 功能目的 | 关键验证点 |
|-------|---------|---------|-----------|
| TestStreamingPipelineBasic | `test_buffer_frame_operations_should_fail_initially` | 缓冲区帧操作 | put/get 操作、FIFO 顺序 |
| TestStreamingPipelineBasic | `test_buffer_overflow_handling_should_fail_initially` | 缓冲区溢出处理 | 帧丢弃、丢帧率统计 |
| TestStreamingPipelineBasic | `test_stream_processing_should_fail_initially` | 流处理链 | 帧处理、元数据传递 |
| TestStreamingPipelineBasic | `test_websocket_client_management_should_fail_initially` | 客户端管理 | 连接/断开、重复连接 |
| TestStreamingPipelineBasic | `test_frame_broadcasting_should_fail_initially` | 帧广播 | 多客户端分发 |
| TestStreamingPipelineIntegration | `test_end_to_end_streaming_should_fail_initially` | 端到端流 | 完整管道启动/停止 |
| TestStreamingPipelineIntegration | `test_pipeline_performance_should_fail_initially` | 性能基准 | 吞吐量 > 10 FPS |
| TestStreamingPipelineIntegration | `test_pipeline_error_recovery_should_fail_initially` | 错误恢复 | 高错误率下持续运行 |
| TestStreamingLatency | `test_end_to_end_latency_should_fail_initially` | 端到端延迟 | 平均延迟 < 100ms |
| TestStreamingLatency | `test_concurrent_stream_handling_should_fail_initially` | 并发流处理 | 多路流独立处理 |
| TestStreamingResilience | `test_client_disconnection_handling_should_fail_initially` | 客户端断线 | 优雅处理断开连接 |
| TestStreamingResilience | `test_memory_pressure_handling_should_fail_initially` | 内存压力 | 小缓冲区高吞吐 |

### 2.2 管道架构

```
输入帧 (StreamFrame)
    ↓
MockStreamBuffer (输入缓冲)
    ↓
MockStreamProcessor (帧处理)
    ↓
MockStreamBuffer (输出缓冲)
    ↓
MockWebSocketManager (广播分发)
    ↓
WebSocket 客户端
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 端到端流处理流程
```python
# 阶段1: 帧入缓冲
frame = StreamFrame(
    frame_id="frame_001",
    timestamp=datetime.utcnow(),
    router_id="router_001",
    pose_data={"persons": [...], "zone_summary": {...}},
    processing_time_ms=45.2,
    quality_score=0.92
)
success = await input_buffer.put_frame(frame)  # 可能因满缓冲失败

# 阶段2: 帧处理
async def start_processing(input_buffer, output_buffer):
    while self.is_running:
        frame = await input_buffer.get_frame(timeout=0.1)
        if frame is None:
            continue
        
        # 模拟处理错误
        if np.random.random() < self.error_rate:
            continue  # 丢弃帧
        
        # 处理帧
        processed = await _process_frame(frame)
        await output_buffer.put_frame(processed)
        await asyncio.sleep(1.0 / self.processing_rate)  # 30 FPS 控制

# 阶段3: 广播分发
async def broadcast_frame(frame: StreamFrame):
    message = {
        "type": "pose_update",
        "frame_id": frame.frame_id,
        "timestamp": frame.timestamp.isoformat(),
        "pose_data": frame.pose_data,
        "quality_score": frame.quality_score
    }
    
    for client_id, client_info in self.connected_clients.items():
        success = await _send_to_client(client_id, message)
        # 统计发送成功/失败
```

#### 3.1.2 缓冲区管理
```python
class MockStreamBuffer:
    def __init__(self, max_size: int = 100):
        self.max_size = max_size
        self.buffer = asyncio.Queue(maxsize=max_size)
        self.dropped_frames = 0
        self.total_frames = 0
    
    async def put_frame(self, frame: StreamFrame) -> bool:
        self.total_frames += 1
        try:
            self.buffer.put_nowait(frame)  # 非阻塞放入
            return True
        except asyncio.QueueFull:
            self.dropped_frames += 1
            return False  # 帧被丢弃
    
    async def get_frame(self, timeout: float = 1.0) -> Optional[StreamFrame]:
        try:
            return await asyncio.wait_for(self.buffer.get(), timeout=timeout)
        except asyncio.TimeoutError:
            return None
    
    def get_stats(self) -> Dict[str, Any]:
        return {
            "buffer_size": self.buffer.qsize(),
            "max_size": self.max_size,
            "total_frames": self.total_frames,
            "dropped_frames": self.dropped_frames,
            "drop_rate": self.dropped_frames / max(self.total_frames, 1)
        }
```

#### 3.1.3 WebSocket 客户端管理
```python
class MockWebSocketManager:
    async def add_client(self, client_id: str, websocket_mock) -> bool:
        if client_id in self.connected_clients:
            return False  # 重复连接拒绝
        
        self.connected_clients[client_id] = {
            "websocket": websocket_mock,
            "connected_at": datetime.utcnow(),
            "messages_sent": 0,
            "last_ping": datetime.utcnow()
        }
        return True
    
    async def broadcast_frame(self, frame: StreamFrame) -> Dict[str, bool]:
        results = {}
        message = {...}  # 序列化帧数据
        
        for client_id, client_info in self.connected_clients.items():
            try:
                # 模拟 5% 网络失败率
                if np.random.random() < 0.05:
                    results[client_id] = False
                    self.failed_sends += 1
                else:
                    await asyncio.sleep(0.001)  # 模拟网络延迟
                    results[client_id] = True
                    client_info["messages_sent"] += 1
                    self.total_messages_sent += 1
            except Exception:
                results[client_id] = False
                self.failed_sends += 1
        
        return results
```

### 3.2 数据结构

#### 3.2.1 流帧结构
```python
@dataclass
class StreamFrame:
    frame_id: str              # 唯一帧标识 (e.g., "frame_001")
    timestamp: datetime        # 帧生成时间戳
    router_id: str            # 数据源路由器 ID
    pose_data: Dict[str, Any]  # 姿态数据 {
                               #   "persons": [...],
                               #   "zone_summary": {...}
                               # }
    processing_time_ms: float  # 处理耗时
    quality_score: float      # 质量评分 [0, 1]
```

#### 3.2.2 姿态数据结构
```python
pose_data = {
    "persons": [
        {
            "person_id": "person_1",
            "confidence": 0.85,
            "bounding_box": {"x": 100, "y": 150, "width": 80, "height": 180},
            "activity": "standing"
        }
    ],
    "zone_summary": {"zone1": 1, "zone2": 0, "zone3": 0}
}
```

#### 3.2.3 客户端统计
```python
client_stats = {
    "connected_clients": 3,
    "total_messages_sent": 150,
    "failed_sends": 5,
    "clients": {
        "client_001": {
            "messages_sent": 50,
            "connected_duration": 120.5  # 秒
        }
    }
}
```

### 3.3 性能指标

| 指标 | 目标值 | 测试方法 |
|-----|-------|---------|
| 吞吐量 | > 10 FPS | 50 帧 / 5 秒 |
| 端到端延迟 | < 100ms (平均) | LatencyTracker |
| 丢帧率 | < 10% | buffer.get_stats()["drop_rate"] |
| 内存增长 | < 200MB/50帧 | psutil.Process.memory_info() |
| 错误恢复 | 50% 错误率持续运行 | set_error_rate(0.5) |

### 3.4 并发处理

```python
# 多路并发流处理
async def process_stream(stream_id: str, frame_count: int) -> Dict[str, Any]:
    buffer = MockStreamBuffer()
    processed_frames = 0
    
    for i in range(frame_count):
        frame = StreamFrame(
            frame_id=f"{stream_id}_frame_{i}",
            router_id=stream_id,
            ...
        )
        success = await buffer.put_frame(frame)
        if success:
            processed_frames += 1
        await asyncio.sleep(0.01)  # 100 FPS 输入
    
    return {
        "stream_id": stream_id,
        "processed_frames": processed_frames,
        "total_frames": frame_count
    }

# 并发执行多路流
streams = ["router_001", "router_002", "router_003"]
tasks = [process_stream(sid, 20) for sid in streams]
results = await asyncio.gather(*tasks)
```

---

## 4. 关键代码路径与文件引用

### 4.1 Mock 组件实现

#### 4.1.1 MockStreamBuffer
```python
class MockStreamBuffer:
    """基于 asyncio.Queue 的流缓冲区"""
    
    def __init__(self, max_size: int = 100):
        self.buffer = asyncio.Queue(maxsize=max_size)
        # 统计指标
        self.dropped_frames = 0
        self.total_frames = 0
```

#### 4.1.2 MockStreamProcessor
```python
class MockStreamProcessor:
    """流处理器 - 模拟帧处理延迟和错误"""
    
    def __init__(self):
        self.processing_rate = 30  # FPS
        self.error_rate = 0.0      # 可配置错误率
    
    async def _process_frame(self, frame: StreamFrame) -> StreamFrame:
        await asyncio.sleep(0.01)  # 10ms 处理延迟
        return StreamFrame(
            frame_id=f"processed_{frame.frame_id}",
            processing_time_ms=frame.processing_time_ms + 10,
            quality_score=frame.quality_score * 0.95  # 质量衰减
        )
```

### 4.2 生产环境对应组件

| Mock 组件 | 生产环境对应 | 文件路径 |
|----------|-------------|---------|
| MockStreamBuffer | StreamBuffer | `v1/src/services/stream_service.py` |
| MockStreamProcessor | StreamProcessor | (待确认) |
| MockWebSocketManager | ConnectionManager | `v1/src/api/websocket/connection_manager.py` |
| StreamingPipeline | Orchestrator | `v1/src/services/orchestrator.py` |

### 4.3 生产 WebSocket 管理器 (v1/src/api/websocket/connection_manager.py)

```python
class ConnectionManager:
    """生产环境 WebSocket 连接管理器"""
    
    def __init__(self):
        self.connections: Dict[str, WebSocketConnection] = {}
        self.connections_by_type: Dict[str, Set[str]] = defaultdict(set)
        self.connections_by_zone: Dict[str, Set[str]] = defaultdict(set)
    
    async def broadcast(self, data: Dict, stream_type: Optional[str] = None, 
                       zone_ids: Optional[List[str]] = None) -> int:
        """广播数据到匹配的客户端"""
        matching_clients = self._get_matching_clients(stream_type, zone_ids)
        for client_id in matching_clients:
            await self.send_to_client(client_id, data)
```

### 4.4 生产流服务 (v1/src/services/stream_service.py)

```python
class StreamService:
    """生产环境流服务"""
    
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        self.connections: Set[WebSocket] = set()
        self.pose_buffer = deque(maxlen=self.settings.stream_buffer_size)
        self.csi_buffer = deque(maxlen=self.settings.stream_buffer_size)
    
    async def broadcast_pose_data(self, pose_data: Dict[str, Any]):
        """广播姿态数据到所有连接"""
        self.pose_buffer.append({...})
        await self._broadcast_message({
            "type": "pose_update",
            "timestamp": datetime.now().isoformat(),
            "data": pose_data
        })
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```python
import pytest          # 测试框架
import asyncio         # 异步编程
import numpy as np     # 数值计算
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional, AsyncGenerator
from unittest.mock import AsyncMock, MagicMock, patch
import json
import queue
import threading
from dataclasses import dataclass
```

### 5.2 WebSocket 协议

```python
# WebSocket 消息格式
{
    "type": "pose_update",           # 消息类型
    "frame_id": "frame_001",         # 帧标识
    "timestamp": "2024-01-01T00:00:00",  # ISO 格式时间
    "router_id": "router_001",       # 数据源
    "pose_data": {...},              # 姿态数据
    "processing_time_ms": 45.2,      # 处理耗时
    "quality_score": 0.92            # 质量评分
}

# 心跳消息
{
    "type": "heartbeat",
    "timestamp": "2024-01-01T00:00:00",
    "active_connections": 5
}
```

### 5.3 配置参数

```python
# 流服务配置 (v1/src/config/settings.py)
class Settings:
    stream_fps: int = 30                    # 流帧率
    stream_buffer_size: int = 100           # 缓冲区大小
    websocket_ping_interval: int = 60       # 心跳间隔 (秒)
    websocket_timeout: int = 300            # 超时时间 (秒)
    enable_real_time_processing: bool = True
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 缓冲区溢出风险
```python
# 当输入速率 > 处理速率时，缓冲区会满
small_buffer = MockStreamBuffer(max_size=5)
# 20 帧快速输入，15 帧会被丢弃
drop_rate > 0.5  # 超过 50% 丢帧

# 缓解策略: 背压通知、动态缓冲区扩展、优先级丢弃
```

#### 6.1.2 WebSocket 连接风暴
```python
# 大量客户端同时连接可能导致资源耗尽
# 当前测试: 10 客户端并发
# 生产风险: 1000+ 客户端可能超出文件描述符限制
```

#### 6.1.3 内存泄漏风险
```python
# 断开的客户端可能未正确清理
# 当前: remove_client 清理连接
# 风险: 异常情况下可能残留引用
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 风险等级 |
|---------|---------|---------|
| 缓冲区满 | 新帧丢弃 | 中 |
| 客户端突然断开 | 下次广播时清理 | 低 |
| 处理错误率高 (50%) | 继续运行，跳过错误帧 | 中 |
| 单客户端接收慢 | 可能阻塞广播 | 高 |
| 多路流并发 (>10) | 未测试 | 高 |
| 帧大小异常 (>1MB) | 未处理 | 中 |

### 6.3 改进建议

#### 6.3.1 背压机制
```python
# 建议: 实现背压通知
class StreamBuffer:
    def put_frame(self, frame) -> bool:
        if self.buffer.qsize() > self.high_watermark:
            # 通知生产者降低速率
            self.backpressure_event.set()
        return self.buffer.put_nowait(frame)
```

#### 6.3.2 分级丢弃策略
```python
# 建议: 基于质量的智能丢弃
class SmartStreamBuffer:
    def put_frame(self, frame: StreamFrame) -> bool:
        if self.buffer.full():
            # 丢弃质量最低的帧
            lowest_quality = min(self.buffer, key=lambda f: f.quality_score)
            if frame.quality_score > lowest_quality.quality_score:
                self.buffer.remove(lowest_quality)
                self.buffer.put(frame)
```

#### 6.3.3 客户端隔离
```python
# 建议: 慢客户端不阻塞快客户端
async def broadcast_frame(self, frame):
    # 使用 gather 并发发送，设置超时
    tasks = [
        asyncio.wait_for(self._send_to_client(c, frame), timeout=0.1)
        for c in self.clients
    ]
    results = await asyncio.gather(*tasks, return_exceptions=True)
```

#### 6.3.4 流控协议
```python
# 建议: 实现客户端流控确认
{
    "type": "flow_control",
    "action": "pause",      # 或 "resume"
    "reason": "buffer_full"
}
```

#### 6.3.5 监控增强
```python
# 建议: 详细的流指标
streaming_metrics = {
    "frames_produced": Counter(),
    "frames_consumed": Counter(),
    "frames_dropped": Counter(),
    "bytes_sent": Counter(),
    "client_latency_ms": Histogram(),
    "buffer_utilization": Gauge()
}
```

### 6.4 生产环境检查清单

- [ ] 配置合理的缓冲区大小（基于内存和延迟权衡）
- [ ] 启用 WebSocket 压缩减少带宽
- [ ] 实现客户端认证防止未授权连接
- [ ] 配置连接数上限和单 IP 连接限制
- [ ] 设置流数据保留策略（GDPR 合规）
- [ ] 实现优雅关闭（等待缓冲区排空）
- [ ] 配置 CDN/边缘节点减少延迟

---

## 7. 附录

### 7.1 WebSocket 消息类型

| 类型 | 方向 | 说明 |
|-----|-----|-----|
| pose_update | Server → Client | 姿态数据更新 |
| csi_update | Server → Client | CSI 数据更新 |
| system_status | Server → Client | 系统状态 |
| heartbeat | Server → Client | 心跳保活 |
| subscribe | Client → Server | 订阅特定区域 |
| unsubscribe | Client → Server | 取消订阅 |

### 7.2 测试执行命令

```bash
# 运行所有流式测试
cd v1 && python -m pytest tests/integration/test_streaming_pipeline.py -v

# 运行特定测试类
python -m pytest tests/integration/test_streaming_pipeline.py::TestStreamingPipelineIntegration -v

# 运行延迟测试
python -m pytest tests/integration/test_streaming_pipeline.py::TestStreamingLatency -v

# 运行弹性测试
python -m pytest tests/integration/test_streaming_pipeline.py::TestStreamingResilience -v

# 带性能分析
python -m pytest tests/integration/test_streaming_pipeline.py -v --profile
```

### 7.3 性能调优参数

```python
# 低延迟配置
LOW_LATENCY_CONFIG = {
    "stream_buffer_size": 10,      # 小缓冲区减少延迟
    "processing_rate": 60,          # 60 FPS 处理
    "websocket_ping_interval": 30   # 30 秒心跳
}

# 高吞吐配置
HIGH_THROUGHPUT_CONFIG = {
    "stream_buffer_size": 1000,     # 大缓冲区抗抖动
    "processing_rate": 30,          # 30 FPS 处理
    "max_connections": 1000         # 最大连接数
}
```

### 7.4 相关 ADR

- ADR-XXX: Real-time Streaming Architecture (待确认)
- ADR-XXX: WebSocket Connection Management (待确认)
- ADR-018: ESP32 Binary CSI Frame Format
