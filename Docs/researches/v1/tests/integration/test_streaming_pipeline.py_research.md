# test_streaming_pipeline.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`test_streaming_pipeline.py` 是 WiFi-DensePose 系统 v1 版本的实时流式管道集成测试文件，专注于验证从 CSI 数据采集到客户端实时推送的完整数据流。该测试文件实现了流式缓冲区、流处理器、WebSocket 管理器等核心组件的 Mock，并测试了高并发、低延迟、高可用的实时数据流场景。

### 1.2 核心职责
- **端到端流式验证**: 验证从 CSI 数据到客户端推送的实时流
- **缓冲区管理测试**: 测试流式缓冲区的溢出处理、丢弃策略
- **WebSocket 管理测试**: 验证客户端连接管理、广播机制
- **性能基准测试**: 验证吞吐量 (>10 FPS)、延迟 (<100ms)
- **容错恢复测试**: 验证错误恢复、客户端断开重连
- **并发流测试**: 验证多路流并发处理能力

### 1.3 测试架构概览
```
TestStreamingPipelineBasic (基础功能测试)
├── MockStreamBuffer (流式缓冲区)
├── MockStreamProcessor (流处理器)
└── MockWebSocketManager (WebSocket 管理器)

TestStreamingPipelineIntegration (集成测试)
└── StreamingPipeline (完整管道)

TestStreamingLatency (延迟测试)
├── LatencyTracker (延迟追踪器)
└── Concurrent Stream Handling (并发流处理)

TestStreamingResilience (容错测试)
├── Client Disconnection (客户端断开)
└── Memory Pressure (内存压力)
```

---

## 2. 功能点目的

### 2.1 测试用例功能矩阵

| 测试方法 | 所属类 | 目的 | 关键断言 |
|---------|-------|------|---------|
| `test_buffer_frame_operations_should_fail_initially` | TestStreamingPipelineBasic | 验证缓冲区基本操作 | 帧存取一致性 |
| `test_buffer_overflow_handling_should_fail_initially` | TestStreamingPipelineBasic | 验证缓冲区溢出处理 | 丢帧统计正确 |
| `test_stream_processing_should_fail_initially` | TestStreamingPipelineBasic | 验证流处理 | 处理后的帧格式 |
| `test_websocket_client_management_should_fail_initially` | TestStreamingPipelineBasic | 验证客户端管理 | 连接/断开正确 |
| `test_frame_broadcasting_should_fail_initially` | TestStreamingPipelineBasic | 验证帧广播 | 广播到所有客户端 |
| `test_end_to_end_streaming_should_fail_initially` | TestStreamingPipelineIntegration | 验证端到端流式 | 管道状态正确 |
| `test_pipeline_performance_should_fail_initially` | TestStreamingPipelineIntegration | 验证性能 | 吞吐量 > 10 FPS |
| `test_pipeline_error_recovery_should_fail_initially` | TestStreamingPipelineIntegration | 验证错误恢复 | 错误后继续运行 |
| `test_end_to_end_latency_should_fail_initially` | TestStreamingLatency | 验证端到端延迟 | 延迟 < 100ms |
| `test_concurrent_stream_handling_should_fail_initially` | TestStreamingLatency | 验证并发流 | 多流独立处理 |
| `test_client_disconnection_handling_should_fail_initially` | TestStreamingResilience | 验证断开处理 | 断开后正常广播 |
| `test_memory_pressure_handling_should_fail_initially` | TestStreamingResilience | 验证内存压力 | 缓冲区限制生效 |

### 2.2 Mock 组件功能

#### 2.2.1 MockStreamBuffer (流式缓冲区)
```python
class MockStreamBuffer:
    - max_size: int                    # 缓冲区最大容量
    - buffer: asyncio.Queue            # 异步队列
    - dropped_frames: int              # 丢弃帧计数
    - total_frames: int                # 总帧计数
    
    + put_frame(frame) -> bool         # 添加帧，满时丢弃
    + get_frame(timeout) -> StreamFrame # 获取帧
    + get_stats() -> Dict              # 获取统计信息
```

**缓冲区策略**:
- 使用 `asyncio.Queue` 实现异步缓冲区
- 满时丢弃新帧 (drop-tail 策略)
- 记录丢弃率和总帧数

#### 2.2.2 MockStreamProcessor (流处理器)
```python
class MockStreamProcessor:
    - is_running: bool                 # 运行状态
    - processing_rate: int             # 处理帧率 (FPS)
    - frame_counter: int               # 帧计数器
    - error_rate: float                # 模拟错误率
    
    + start_processing(input, output)  # 启动处理循环
    + stop_processing()                # 停止处理
    + set_error_rate(rate)             # 设置错误率
```

**处理流程**:
```python
async def start_processing(self, input_buffer, output_buffer):
    while self.is_running:
        frame = await input_buffer.get_frame(timeout=0.1)
        if frame is None:
            continue
        
        # 模拟处理错误
        if np.random.random() < self.error_rate:
            continue  # 跳过错误帧
        
        # 处理帧
        processed_frame = await self._process_frame(frame)
        await output_buffer.put_frame(processed_frame)
        
        # 控制处理速率
        await asyncio.sleep(1.0 / self.processing_rate)
```

#### 2.2.3 MockWebSocketManager (WebSocket 管理器)
```python
class MockWebSocketManager:
    - connected_clients: Dict          # 已连接客户端
    - message_queue: asyncio.Queue     # 消息队列
    - total_messages_sent: int         # 发送消息总数
    - failed_sends: int                # 发送失败数
    
    + add_client(client_id, websocket) -> bool
    + remove_client(client_id) -> bool
    + broadcast_frame(frame) -> Dict[str, bool]
    + get_client_stats() -> Dict
```

**广播消息格式**:
```python
{
    "type": "pose_update",
    "frame_id": frame.frame_id,
    "timestamp": frame.timestamp.isoformat(),
    "router_id": frame.router_id,
    "pose_data": frame.pose_data,
    "processing_time_ms": frame.processing_time_ms,
    "quality_score": frame.quality_score
}
```

---

## 3. 具体技术实现

### 3.1 数据类定义

#### StreamFrame (流帧数据结构)
```python
@dataclass
class StreamFrame:
    frame_id: str                      # 帧 ID
    timestamp: datetime                # 时间戳
    router_id: str                     # 路由器 ID
    pose_data: Dict[str, Any]          # 姿态数据
    processing_time_ms: float          # 处理时间 (ms)
    quality_score: float               # 质量分数 (0-1)
```

**示例数据**:
```python
StreamFrame(
    frame_id="frame_001",
    timestamp=datetime.utcnow(),
    router_id="router_001",
    pose_data={
        "persons": [
            {
                "person_id": "person_1",
                "confidence": 0.85,
                "bounding_box": {"x": 100, "y": 150, "width": 80, "height": 180},
                "activity": "standing"
            }
        ],
        "zone_summary": {"zone1": 1, "zone2": 0}
    },
    processing_time_ms=45.2,
    quality_score=0.92
)
```

### 3.2 流式管道架构

```python
class StreamingPipeline:
    def __init__(self):
        self.input_buffer = MockStreamBuffer(max_size=100)
        self.output_buffer = MockStreamBuffer(max_size=100)
        self.processor = MockStreamProcessor()
        self.websocket_manager = MockWebSocketManager()
        self.is_running = False
    
    async def start(self):
        """启动流式管道"""
        self.is_running = True
        
        # 启动处理任务
        self.processing_task = asyncio.create_task(
            self.processor.start_processing(self.input_buffer, self.output_buffer)
        )
        
        # 启动广播任务
        self.broadcasting_task = asyncio.create_task(
            self._broadcast_loop()
        )
    
    async def _broadcast_loop(self):
        """广播循环"""
        while self.is_running:
            try:
                frame = await self.output_buffer.get_frame(timeout=0.1)
                if frame:
                    await self.websocket_manager.broadcast_frame(frame)
            except asyncio.TimeoutError:
                continue
    
    async def add_frame(self, frame: StreamFrame) -> bool:
        """添加帧到管道"""
        return await self.input_buffer.put_frame(frame)
```

### 3.3 关键测试实现

#### 3.3.1 缓冲区溢出测试
```python
@pytest.mark.asyncio
async def test_buffer_overflow_handling_should_fail_initially(self, sample_frame):
    small_buffer = MockStreamBuffer(max_size=2)
    
    # 填满缓冲区
    result1 = await small_buffer.put_frame(sample_frame)
    result2 = await small_buffer.put_frame(sample_frame)
    assert result1 is True
    assert result2 is True
    
    # 下一帧应该被丢弃
    result3 = await small_buffer.put_frame(sample_frame)
    assert result3 is False
    
    # 验证统计
    stats = small_buffer.get_stats()
    assert stats["total_frames"] == 3
    assert stats["dropped_frames"] == 1
    assert stats["drop_rate"] > 0
```

#### 3.3.2 端到端流式测试
```python
@pytest.mark.asyncio
async def test_end_to_end_streaming_should_fail_initially(self, streaming_pipeline):
    # 启动管道
    result = await streaming_pipeline.start()
    assert result is True
    assert streaming_pipeline.is_running is True
    
    # 添加客户端
    for i in range(2):
        await streaming_pipeline.add_client(f"client_{i}", MagicMock())
    
    # 添加帧
    for i in range(5):
        frame = StreamFrame(...)
        await streaming_pipeline.add_frame(frame)
    
    # 等待处理
    await asyncio.sleep(0.5)
    
    # 停止管道
    await streaming_pipeline.stop()
    
    # 验证统计
    stats = streaming_pipeline.get_pipeline_stats()
    assert stats["input_buffer"]["total_frames"] == 5
    assert stats["websocket_clients"]["connected_clients"] == 2
```

#### 3.3.3 性能测试
```python
@pytest.mark.asyncio
async def test_pipeline_performance_should_fail_initially(self, streaming_pipeline):
    await streaming_pipeline.start()
    
    # 添加多个客户端
    for i in range(10):
        await streaming_pipeline.add_client(f"client_{i:03d}", MagicMock())
    
    # 测量吞吐量
    start_time = datetime.utcnow()
    frame_count = 50
    
    for i in range(frame_count):
        frame = StreamFrame(...)
        await streaming_pipeline.add_frame(frame)
    
    await asyncio.sleep(2.0)
    
    end_time = datetime.utcnow()
    duration = (end_time - start_time).total_seconds()
    
    await streaming_pipeline.stop()
    
    # 性能断言
    stats = streaming_pipeline.get_pipeline_stats()
    throughput = frame_count / duration
    assert throughput > 10  # > 10 FPS
    assert stats["input_buffer"]["drop_rate"] < 0.1  # < 10% 丢帧率
```

#### 3.3.4 延迟测试
```python
@pytest.mark.asyncio
async def test_end_to_end_latency_should_fail_initially(self):
    class LatencyTracker:
        def __init__(self):
            self.latencies = []
        
        async def measure_latency(self, frame: StreamFrame) -> float:
            start_time = datetime.utcnow()
            
            # 模拟处理管道
            await asyncio.sleep(0.05)  # 50ms 处理时间
            
            end_time = datetime.utcnow()
            latency = (end_time - start_time).total_seconds() * 1000
            
            self.latencies.append(latency)
            return latency
    
    tracker = LatencyTracker()
    
    # 测量多帧延迟
    for i in range(10):
        frame = StreamFrame(...)
        latency = await tracker.measure_latency(frame)
        assert latency > 0
        assert latency < 200  # < 200ms
    
    # 平均延迟
    avg_latency = sum(tracker.latencies) / len(tracker.latencies)
    assert avg_latency < 100  # 平均 < 100ms
```

#### 3.3.5 错误恢复测试
```python
@pytest.mark.asyncio
async def test_pipeline_error_recovery_should_fail_initially(self, streaming_pipeline):
    await streaming_pipeline.start()
    
    # 设置高错误率
    streaming_pipeline.processor.set_error_rate(0.5)  # 50% 错误率
    
    # 添加帧
    for i in range(20):
        frame = StreamFrame(...)
        await streaming_pipeline.add_frame(frame)
    
    await asyncio.sleep(1.0)
    await streaming_pipeline.stop()
    
    # 验证管道继续运行
    stats = streaming_pipeline.get_pipeline_stats()
    assert stats["input_buffer"]["total_frames"] == 20
    assert stats["output_buffer"]["total_frames"] > 0  # 部分帧被处理
```

#### 3.3.6 客户端断开测试
```python
@pytest.mark.asyncio
async def test_client_disconnection_handling_should_fail_initially(self):
    websocket_manager = MockWebSocketManager()
    
    # 添加客户端
    for i in range(5):
        await websocket_manager.add_client(f"client_{i:03d}", MagicMock())
    
    # 广播帧
    frame = StreamFrame(...)
    results = await websocket_manager.broadcast_frame(frame)
    assert len(results) == 5
    
    # 模拟断开
    await websocket_manager.remove_client("client_001")
    await websocket_manager.remove_client("client_003")
    
    # 再次广播
    results = await websocket_manager.broadcast_frame(frame)
    assert len(results) == 3  # 只剩 3 个客户端
    
    stats = websocket_manager.get_client_stats()
    assert stats["connected_clients"] == 3
```

### 3.4 并发流处理

```python
@pytest.mark.asyncio
async def test_concurrent_stream_handling_should_fail_initially(self):
    async def process_stream(stream_id: str, frame_count: int):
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
            await asyncio.sleep(0.01)
        
        return {
            "stream_id": stream_id,
            "processed_frames": processed_frames,
            "total_frames": frame_count
        }
    
    # 并发处理多路流
    streams = ["router_001", "router_002", "router_003"]
    tasks = [process_stream(sid, 20) for sid in streams]
    results = await asyncio.gather(*tasks)
    
    assert len(results) == 3
    for result in results:
        assert result["processed_frames"] == result["total_frames"]
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件结构
```
v1/tests/integration/test_streaming_pipeline.py (729 lines)
├── Imports (line 1-17)
├── StreamFrame (line 19-27)
├── MockStreamBuffer (line 30-66)
├── MockStreamProcessor (line 68-131)
├── MockWebSocketManager (line 133-218)
├── TestStreamingPipelineBasic (line 220-371)
│   ├── Fixtures (line 223-258)
│   └── Test Methods (line 260-371)
├── TestStreamingPipelineIntegration (line 373-562)
│   ├── streaming_pipeline Fixture (line 376-453)
│   └── Test Methods (line 455-562)
├── TestStreamingLatency (line 565-652)
│   └── Latency Tests (line 568-652)
└── TestStreamingResilience (line 655-729)
    └── Resilience Tests (line 658-729)
```

### 4.2 测试类层次

```
TestStreamingPipelineBasic (line 220-371)
├── Fixtures
│   ├── stream_buffer (line 223-226)
│   ├── stream_processor (line 228-231)
│   ├── websocket_manager (line 233-236)
│   └── sample_frame (line 238-258)
└── Test Methods
    ├── test_buffer_frame_operations_should_fail_initially (line 260-277)
    ├── test_buffer_overflow_handling_should_fail_initially (line 279-301)
    ├── test_stream_processing_should_fail_initially (line 303-330)
    ├── test_websocket_client_management_should_fail_initially (line 332-351)
    └── test_frame_broadcasting_should_fail_initially (line 353-371)

TestStreamingPipelineIntegration (line 373-562)
├── streaming_pipeline Fixture (line 376-453)
└── Test Methods
    ├── test_end_to_end_streaming_should_fail_initially (line 455-490)
    ├── test_pipeline_performance_should_fail_initially (line 492-530)
    └── test_pipeline_error_recovery_should_fail_initially (line 532-562)

TestStreamingLatency (line 565-652)
├── test_end_to_end_latency_should_fail_initially (line 568-609)
└── test_concurrent_stream_handling_should_fail_initially (line 611-652)

TestStreamingResilience (line 655-729)
├── test_client_disconnection_handling_should_fail_initially (line 658-694)
└── test_memory_pressure_handling_should_fail_initially (line 696-729)
```

### 4.3 依赖导入
```python
# 标准库
import pytest
import asyncio
import numpy as np
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional, AsyncGenerator
from unittest.mock import AsyncMock, MagicMock, patch
import json
import queue
import threading
from dataclasses import dataclass
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖项 | 用途 |
|-------|------|
| pytest | 测试框架 |
| pytest-asyncio | 异步测试支持 |
| numpy | 随机数生成 |

### 5.2 内部依赖

该测试文件为纯 Mock 测试，不依赖实际的项目流式组件实现。所有组件均为内嵌的 Mock 类。

### 5.3 生产环境对应组件

| Mock 组件 | 生产环境对应 | 技术栈 |
|----------|-------------|-------|
| MockStreamBuffer | Redis Streams / Kafka | 消息队列 |
| MockStreamProcessor | Celery / Ray | 分布式处理 |
| MockWebSocketManager | Socket.io / WebSocket | 实时通信 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试设计风险
| 风险项 | 严重程度 | 描述 |
|-------|---------|------|
| Mock 行为简化 | 高 | 未模拟真实网络延迟、丢包 |
| 时间依赖 | 中 | 测试依赖 `asyncio.sleep` |
| 单节点假设 | 中 | 未测试分布式场景 |
| 无持久化测试 | 低 | 未测试数据持久化 |

#### 6.1.2 性能测试局限
```python
# 当前性能测试使用固定 sleep，未反映真实计算开销
await asyncio.sleep(0.05)  # 模拟 50ms 处理时间
```

### 6.2 边界情况

#### 6.2.1 已覆盖边界
- 缓冲区满时的丢帧
- 50% 错误率下的错误恢复
- 客户端动态连接/断开
- 多路流并发处理

#### 6.2.2 未覆盖边界
- 网络分区
- 时钟漂移
- 消息顺序错乱
- 数据序列化错误
- 背压 (backpressure) 处理

### 6.3 改进建议

#### 6.3.1 真实环境测试
```python
# 建议: 使用 TestContainers 进行集成测试
@pytest.fixture
def kafka_container():
    from testcontainers.kafka import KafkaContainer
    with KafkaContainer() as kafka:
        yield kafka.get_bootstrap_server()

@pytest.mark.integration
async def test_with_real_kafka(kafka_container):
    # 使用真实 Kafka 进行测试
    ...
```

#### 6.3.2 混沌测试
```python
# 建议: 引入混沌测试
class ChaosInjector:
    async def inject_latency(self, duration_ms: int):
        await asyncio.sleep(duration_ms / 1000)
    
    async def inject_error(self, error_rate: float):
        if np.random.random() < error_rate:
            raise ConnectionError("Simulated network error")

@pytest.mark.chaos
async def test_streaming_under_chaos():
    chaos = ChaosInjector()
    # 在混沌条件下测试流式管道
    ...
```

#### 6.3.3 性能基准
```python
# 建议: 使用 pytest-benchmark
import pytest_benchmark

@pytest.mark.benchmark
async def test_streaming_throughput(benchmark):
    def run_streaming():
        # 同步包装
        asyncio.run(streaming_pipeline.process_frames(1000))
    
    result = benchmark(run_streaming)
    assert result.stats['mean'] < 1.0  # 平均 < 1s
```

### 6.4 生产环境建议

| 场景 | 建议方案 |
|-----|---------|
| 高吞吐 | Kafka + 消费者组 |
| 低延迟 | Redis Streams + 内存处理 |
| 可靠性 | 至少一次交付 + 幂等处理 |
| 扩展性 | 无状态处理器 + 负载均衡 |

---

## 7. 附录

### 7.1 术语表
| 术语 | 解释 |
|-----|------|
| Streaming | 流式处理，实时数据流 |
| WebSocket | 全双工通信协议 |
| Backpressure | 背压，下游控制上游速率 |
| Drop-tail | 尾部丢弃，缓冲区满时丢弃新数据 |
| FPS | Frames Per Second，每秒帧数 |

### 7.2 数据流图

```
CSI 数据源
    │
    ▼
┌─────────────────┐
│  Input Buffer   │  (asyncio.Queue)
│  (max_size=100) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Processor     │  (30 FPS)
│  (error_rate)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Output Buffer  │  (asyncio.Queue)
│  (max_size=100) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ WebSocket Manager│
│  (broadcast)    │
└────────┬────────┘
         │
    ┌────┼────┐
    ▼    ▼    ▼
Client1 Client2 Client3
```

### 7.3 相关文件
- `v1/tests/integration/test_websocket_streaming.py` - WebSocket 流式测试
- `v1/tests/integration/test_pose_pipeline.py` - 姿态估计管道测试
