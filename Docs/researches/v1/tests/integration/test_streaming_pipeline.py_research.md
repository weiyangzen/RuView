# test_streaming_pipeline.py 深度研究文档

## 场景与职责

`test_streaming_pipeline.py` 是 WiFi-DensePose 系统的实时流媒体管道集成测试模块，负责验证从 CSI 数据采集到客户端实时推送的完整数据流。该测试确保系统能够高效、稳定地将姿态估计结果通过 WebSocket 实时传输给多个客户端。

### 核心职责
1. **流缓冲区测试**：验证帧数据的缓冲、溢出处理和统计功能
2. **流处理器测试**：验证帧数据的异步处理和转换
3. **WebSocket 管理测试**：验证客户端连接管理和消息广播
4. **端到端管道测试**：验证完整的数据流管道
5. **性能测试**：验证吞吐量、延迟和并发处理能力
6. **弹性测试**：验证错误恢复、客户端断开和内存压力处理

### 系统定位
该测试位于 `v1/tests/integration/` 目录，与实际的 WebSocket 实现 (`v1/src/api/websocket/`) 对应。测试模拟真实的流媒体场景，包括多客户端并发、帧丢失、网络抖动等。

---

## 功能点目的

### 1. 缓冲区帧操作测试 (`test_buffer_frame_operations_should_fail_initially`)
**目的**：验证流缓冲区的基本读写操作

**验证点**：
- 帧能成功放入缓冲区
- 能从缓冲区取出帧且数据完整
- 空缓冲区返回 None

### 2. 缓冲区溢出处理测试 (`test_buffer_overflow_handling_should_fail_initially`)
**目的**：验证缓冲区满时的处理策略

**验证点**：
- 缓冲区满时新帧被丢弃
- 统计信息正确记录总帧数和丢弃帧数
- 丢帧率计算正确

### 3. 流处理测试 (`test_stream_processing_should_fail_initially`)
**目的**：验证帧数据的异步处理流程

**验证点**：
- 处理器能正确消费输入缓冲区
- 处理后的帧包含处理时间戳和处理器 ID
- 处理后的帧进入输出缓冲区

### 4. WebSocket 客户端管理测试 (`test_websocket_client_management_should_fail_initially`)
**目的**：验证客户端连接的添加和移除

**验证点**：
- 客户端能成功添加
- 重复添加返回失败
- 客户端能成功移除

### 5. 帧广播测试 (`test_frame_broadcasting_should_fail_initially`)
**目的**：验证帧数据的多客户端广播

**验证点**：
- 帧能广播给所有连接的客户端
- 广播结果包含每个客户端的发送状态
- 统计信息正确更新

### 6. 端到端流测试 (`test_end_to_end_streaming_should_fail_initially`)
**目的**：验证完整的流管道流程

**验证点**：
- 管道能正确启动和停止
- 多客户端能同时接收数据
- 输入帧被正确处理和广播

### 7. 管道性能测试 (`test_pipeline_performance_should_fail_initially`)
**目的**：验证流管道的性能指标

**验证点**：
- 吞吐量 > 10 FPS
- 丢帧率 < 10%
- 多客户端 (10个) 场景下稳定运行

### 8. 错误恢复测试 (`test_pipeline_error_recovery_should_fail_initially`)
**目的**：验证管道在错误情况下的恢复能力

**验证点**：
- 50% 错误率下管道继续运行
- 部分帧仍能被成功处理
- 输入帧总数保持不变

### 9. 端到端延迟测试 (`test_end_to_end_latency_should_fail_initially`)
**目的**：验证流数据的处理延迟

**验证点**：
- 单帧延迟 < 200ms
- 平均延迟 < 100ms
- 延迟测量准确

### 10. 并发流处理测试 (`test_concurrent_stream_handling_should_fail_initially`)
**目的**：验证多路并发流的处理能力

**验证点**：
- 能同时处理 3 路独立流
- 每路流的帧都被正确处理
- 流之间互不干扰

### 11. 客户端断开处理测试 (`test_client_disconnection_handling_should_fail_initially`)
**目的**：验证客户端断开连接的优雅处理

**验证点**：
- 断开客户端后广播范围自动调整
- 剩余客户端继续接收数据
- 统计信息正确更新

### 12. 内存压力处理测试 (`test_memory_pressure_handling_should_fail_initially`)
**目的**：验证系统在内存压力下的行为

**验证点**：
- 小缓冲区场景下帧被正确丢弃
- 接受的帧数不超过缓冲区容量
- 丢帧率 > 50% (小缓冲区场景)

---

## 具体技术实现

### 关键流程

#### 流管道数据流
```
CSI/Pose Data → StreamFrame
    ↓
MockStreamBuffer.put_frame()
    - 检查缓冲区容量
    - 满则丢弃并记录统计
    - 否则放入 asyncio.Queue
    ↓
MockStreamProcessor.start_processing()
    - 从输入缓冲区获取帧
    - 模拟处理 (添加元数据)
    - 处理错误模拟 (基于 error_rate)
    - 放入输出缓冲区
    - 控制处理速率 (FPS)
    ↓
MockWebSocketManager.broadcast_frame()
    - 序列化帧数据为 JSON
    - 遍历所有连接客户端
    - 模拟网络发送 (5% 失败率)
    - 更新发送统计
    ↓
WebSocket Clients
```

#### 完整管道启动流程
```python
class StreamingPipeline:
    async def start(self):
        # 1. 设置运行标志
        self.is_running = True
        
        # 2. 启动处理任务
        self.processing_task = asyncio.create_task(
            self.processor.start_processing(self.input_buffer, self.output_buffer)
        )
        
        # 3. 启动广播任务
        self.broadcasting_task = asyncio.create_task(
            self._broadcast_loop()
        )
    
    async def _broadcast_loop(self):
        while self.is_running:
            frame = await self.output_buffer.get_frame(timeout=0.1)
            if frame:
                await self.websocket_manager.broadcast_frame(frame)
```

### 数据结构

#### StreamFrame (流帧数据)
```python
@dataclass
class StreamFrame:
    frame_id: str              # 帧标识
    timestamp: datetime        # 时间戳
    router_id: str            # 路由器标识
    pose_data: Dict[str, Any]  # 姿态数据
    processing_time_ms: float  # 处理耗时
    quality_score: float       # 质量分数
```

#### PoseData 结构
```python
{
    "persons": [
        {
            "person_id": str,
            "confidence": float,
            "bounding_box": {"x": float, "y": float, "width": float, "height": float},
            "activity": str  # "standing" | "sitting"
        }
    ],
    "zone_summary": {"zone1": int, "zone2": int}
}
```

#### MockStreamBuffer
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
            self.buffer.put_nowait(frame)
            return True
        except asyncio.QueueFull:
            self.dropped_frames += 1
            return False
    
    def get_stats(self) -> Dict[str, Any]:
        return {
            "buffer_size": self.buffer.qsize(),
            "max_size": self.max_size,
            "total_frames": self.total_frames,
            "dropped_frames": self.dropped_frames,
            "drop_rate": self.dropped_frames / max(self.total_frames, 1)
        }
```

#### MockStreamProcessor
```python
class MockStreamProcessor:
    def __init__(self):
        self.is_running = False
        self.processing_rate = 30  # FPS
        self.frame_counter = 0
        self.error_rate = 0.0
    
    async def start_processing(self, input_buffer, output_buffer):
        self.is_running = True
        while self.is_running:
            frame = await input_buffer.get_frame(timeout=0.1)
            if frame is None:
                continue
            
            # 模拟处理错误
            if np.random.random() < self.error_rate:
                continue
            
            # 处理帧
            processed_frame = await self._process_frame(frame)
            await output_buffer.put_frame(processed_frame)
            
            # 控制处理速率
            await asyncio.sleep(1.0 / self.processing_rate)
```

#### MockWebSocketManager
```python
class MockWebSocketManager:
    def __init__(self):
        self.connected_clients = {}      # {client_id: client_info}
        self.message_queue = asyncio.Queue()
        self.total_messages_sent = 0
        self.failed_sends = 0
    
    async def broadcast_frame(self, frame: StreamFrame) -> Dict[str, bool]:
        message = {
            "type": "pose_update",
            "frame_id": frame.frame_id,
            "timestamp": frame.timestamp.isoformat(),
            "router_id": frame.router_id,
            "pose_data": frame.pose_data,
            "processing_time_ms": frame.processing_time_ms,
            "quality_score": frame.quality_score
        }
        
        results = {}
        for client_id in self.connected_clients:
            success = await self._send_to_client(client_id, message)
            results[client_id] = success
        
        return results
    
    async def _send_to_client(self, client_id: str, message: Dict) -> bool:
        # 模拟 5% 网络失败率
        if np.random.random() < 0.05:
            return False
        await asyncio.sleep(0.001)  # 模拟网络延迟
        return True
```

### 配置参数

#### 流处理配置
```python
stream_config = {
    "fps": 30,                  # 目标帧率
    "min_confidence": 0.5,      # 最小置信度
    "include_metadata": True,   # 包含元数据
    "buffer_size": 100          # 缓冲区大小
}
```

#### 缓冲区配置
```python
# 标准缓冲区
MockStreamBuffer(max_size=100)

# 小缓冲区 (压力测试)
MockStreamBuffer(max_size=5)

# 中等缓冲区
MockStreamBuffer(max_size=50)
```

#### 处理器配置
```python
processor = MockStreamProcessor()
processor.processing_rate = 30  # FPS
processor.error_rate = 0.0      # 正常模式
processor.error_rate = 0.5      # 错误恢复测试模式
```

---

## 关键代码路径与文件引用

### 测试文件
- **主文件**: `v1/tests/integration/test_streaming_pipeline.py` (729 lines)

### 生产代码对应
- **WebSocket 连接管理器**: `v1/src/api/websocket/connection_manager.py` (461 lines)
- **姿态流处理器**: `v1/src/api/websocket/pose_stream.py` (384 lines)

### Mock 组件定义
- `StreamFrame` (行 19-28)
- `MockStreamBuffer` (行 30-65)
- `MockStreamProcessor` (行 68-131)
- `MockWebSocketManager` (行 133-217)

### 测试类结构
```python
class TestStreamingPipelineBasic:
    """基础流管道测试"""
    - test_buffer_frame_operations_should_fail_initially
    - test_buffer_overflow_handling_should_fail_initially
    - test_stream_processing_should_fail_initially
    - test_websocket_client_management_should_fail_initially
    - test_frame_broadcasting_should_fail_initially

class TestStreamingPipelineIntegration:
    """集成测试"""
    - test_end_to_end_streaming_should_fail_initially
    - test_pipeline_performance_should_fail_initially
    - test_pipeline_error_recovery_should_fail_initially

class TestStreamingLatency:
    """延迟测试"""
    - test_end_to_end_latency_should_fail_initially
    - test_concurrent_stream_handling_should_fail_initially

class TestStreamingResilience:
    """弹性测试"""
    - test_client_disconnection_handling_should_fail_initially
    - test_memory_pressure_handling_should_fail_initially
```

### 关键 fixture
```python
@pytest.fixture
def streaming_pipeline():
    """创建完整的流管道"""
    class StreamingPipeline:
        def __init__(self):
            self.input_buffer = MockStreamBuffer(max_size=100)
            self.output_buffer = MockStreamBuffer(max_size=100)
            self.processor = MockStreamProcessor()
            self.websocket_manager = MockWebSocketManager()
            self.is_running = False
        
        async def start(self):
            self.is_running = True
            self.processing_task = asyncio.create_task(
                self.processor.start_processing(self.input_buffer, self.output_buffer)
            )
            self.broadcasting_task = asyncio.create_task(
                self._broadcast_loop()
            )
        
        async def stop(self):
            self.is_running = False
            self.processor.stop_processing()
            if self.processing_task:
                self.processing_task.cancel()
            if self.broadcasting_task:
                self.broadcasting_task.cancel()
    
    return StreamingPipeline()
```

---

## 依赖与外部交互

### 直接依赖
```python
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

### 外部库依赖
| 库 | 用途 |
|----|------|
| pytest | 测试框架 |
| pytest-asyncio | 异步测试支持 |
| numpy | 随机数生成和数值计算 |
| asyncio | 异步编程和队列 |

### 生产代码接口对应
测试中的 Mock 组件与生产代码保持接口一致：

#### 与 ConnectionManager 的对应
```python
# 生产代码
class ConnectionManager:
    async def broadcast(self, data, stream_type=None, zone_ids=None)
    async def add_client(self, client_id, websocket)
    async def remove_client(self, client_id)

# 测试 Mock
class MockWebSocketManager:
    async def broadcast_frame(self, frame)
    async def add_client(self, client_id, websocket_mock)
    async def remove_client(self, client_id)
```

#### 与 PoseStreamHandler 的对应
```python
# 生产代码
class PoseStreamHandler:
    async def start_streaming(self)
    async def stop_streaming(self)
    async def _stream_loop(self)

# 测试中的 StreamingPipeline 实现了类似的控制流程
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 网络延迟模拟不足
- **问题**: Mock 使用固定延迟 (0.001s)，无法模拟真实网络抖动
- **影响**: 测试通过但生产环境可能出现超时
- **缓解**: 使用随机延迟分布模拟真实网络

#### 2. 内存使用监控不足
- **问题**: 仅测试了缓冲区溢出，未监控整体内存使用
- **影响**: 可能存在内存泄漏
- **缓解**: 添加内存使用监控和限制

#### 3. 并发场景简化
- **问题**: 测试使用 asyncio 模拟并发，与真实多线程/多进程环境不同
- **影响**: 竞态条件可能在生产环境暴露
- **缓解**: 添加压力测试和混沌测试

### 边界情况

#### 1. 数据边界
- 空 pose_data (无人员检测)
- 极大帧数据 (高分辨率)
- 异常时间戳 (未来时间、过去时间)

#### 2. 并发边界
- 100+ 客户端同时连接
- 极高帧率 (100+ FPS)
- 处理器和广播器的速度不匹配

#### 3. 网络边界
- 客户端接收缓慢 (背压)
- 网络分区
- WebSocket 连接异常断开

### 改进建议

#### 1. 真实 WebSocket 测试
```python
# 建议：使用测试 WebSocket 服务器
@pytest.fixture
async def websocket_server():
    """启动测试 WebSocket 服务器"""
    server = await websockets.serve(handler, "localhost", 8765)
    yield server
    server.close()
```

#### 2. 混沌测试
```python
# 建议：添加故障注入
def test_streaming_with_chaos():
    """测试随机故障场景"""
    # 随机断开客户端
    # 随机延迟增加
    # 随机帧丢失
    pass
```

#### 3. 性能基准
```python
# 建议：添加性能基准测试
@pytest.mark.benchmark
def test_streaming_throughput_benchmark(benchmark):
    """基准测试"""
    result = benchmark(run_streaming_pipeline)
    assert result.throughput > 30  # FPS
```

#### 4. 监控集成
```python
# 建议：集成 Prometheus 指标
class StreamingPipeline:
    def __init__(self):
        self.frames_processed = Counter('frames_processed_total')
        self.frame_latency = Histogram('frame_latency_seconds')
```

### 维护注意事项
1. **Mock 同步**: 当生产代码接口变更时，同步更新 Mock
2. **性能阈值**: 根据实际部署环境调整性能阈值
3. **测试稳定性**: 监控 flaky tests，特别是涉及随机数的测试
4. **资源清理**: 确保所有异步任务和连接在测试后正确清理
