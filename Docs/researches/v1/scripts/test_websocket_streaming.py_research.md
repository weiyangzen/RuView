# WebSocket Streaming Test Script 研究文档

## 文件信息
- **文件路径**: `v1/scripts/test_websocket_streaming.py`
- **文件大小**: 5,894 bytes
- **文件类型**: Python 测试脚本
- **所属模块**: WiFi-DensePose WebSocket 流式传输测试

---

## 1. 场景与职责

### 1.1 使用场景
该脚本用于测试 WiFi-DensePose 系统的 WebSocket 实时数据流功能，主要验证以下场景：
- **姿态数据实时流**: 通过 WebSocket 接收实时人体姿态估计数据
- **事件流订阅**: 接收系统事件（如运动检测、存在检测）
- **错误处理验证**: 测试无效端点和无效 JSON 的处理

### 1.2 核心职责
- 作为**客户端测试工具**，验证 WebSocket 服务端实现
- 测试连接建立、消息收发、心跳机制
- 验证查询参数传递（zone_ids, min_confidence, max_fps）
- 提供 10 秒持续监听模式，统计消息吞吐量

### 1.3 执行环境
- **目标服务**: `ws://localhost:8000/api/v1/stream/`
- **依赖库**: `websockets`, `asyncio`, `json`
- **运行方式**: 独立 Python 脚本，直接执行

---

## 2. 功能点目的

### 2.1 姿态数据流测试 (`test_pose_streaming`)

**目的**: 验证姿态数据 WebSocket 端点的完整功能

**测试内容**:
| 测试项 | 验证点 |
|--------|--------|
| 连接建立 | WebSocket 握手成功，接收连接确认消息 |
| 参数传递 | zone_ids, min_confidence, max_fps 正确解析 |
| 心跳机制 | 发送 ping 消息，接收 pong 响应 |
| 数据接收 | 解析 pose_update 类型消息 |
| 数据完整性 | 验证 frame_id, persons 数组, zone_summary |
| 超时处理 | 1 秒超时机制，无消息时继续监听 |
| 优雅断开 | 发送 disconnect 消息关闭连接 |

**消息协议**:
```python
# 连接端点
uri = "ws://localhost:8000/api/v1/stream/pose?zone_ids=zone_1,zone_2&min_confidence=0.3&max_fps=10"

# 心跳消息
ping_msg = {"type": "ping"}

# 断开消息
disconnect_msg = {"type": "disconnect"}

# 预期响应 - pose_update
{
    "type": "pose_update",
    "frame_id": "...",
    "persons": [...],
    "zone_summary": {...}
}
```

### 2.2 事件流测试 (`test_event_streaming`)

**目的**: 验证事件订阅 WebSocket 端点

**测试内容**:
- 事件类型过滤（motion, presence）
- 区域过滤（zone_1）
- 状态查询消息（get_status）
- 最多接收 5 条消息或超时

**消息协议**:
```python
# 连接端点
uri = "ws://localhost:8000/api/v1/stream/events?event_types=motion,presence&zone_ids=zone_1"

# 状态查询
status_msg = {"type": "get_status"}
```

### 2.3 错误处理测试 (`test_websocket_errors`)

**目的**: 验证服务端错误处理机制

**测试场景**:
| 场景 | 预期行为 |
|------|----------|
| 无效端点 (`/api/v1/stream/invalid`) | 连接异常，捕获异常 |
| 无效 JSON 发送 | 服务端返回 error 类型消息 |

---

## 3. 具体技术实现

### 3.1 核心流程

```
┌─────────────────────────────────────────────────────────────┐
│                     main()                                  │
│  1. 打印测试标题                                            │
│  2. 顺序执行三个测试函数                                    │
└──────────────────────┬──────────────────────────────────────┘
                       │
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
┌────────────┐  ┌────────────┐  ┌────────────┐
│ test_pose  │  │ test_event │  │ test_error │
│ _streaming │  │ _streaming │  │ _handling  │
└────────────┘  └────────────┘  └────────────┘
```

### 3.2 姿态流测试流程

```python
async def test_pose_streaming():
    # 1. 构建带查询参数的 URI
    uri = "ws://localhost:8000/api/v1/stream/pose?zone_ids=zone_1,zone_2&min_confidence=0.3&max_fps=10"
    
    # 2. 建立 WebSocket 连接（async with 自动管理）
    async with websockets.connect(uri) as websocket:
        
        # 3. 等待连接确认（首条消息）
        response = await websocket.recv()
        data = json.loads(response)
        
        # 4. 发送心跳测试
        await websocket.send(json.dumps({"type": "ping"}))
        
        # 5. 持续监听 10 秒
        start_time = asyncio.get_event_loop().time()
        while asyncio.get_event_loop().time() - start_time < 10:
            try:
                # 带超时的消息接收
                message = await asyncio.wait_for(websocket.recv(), timeout=1.0)
                data = json.loads(message)
                
                # 根据消息类型处理
                if data.get("type") == "pose_update":
                    # 打印姿态数据摘要
                    print(f"Frame ID: {data.get('frame_id')}")
                    print(f"Persons detected: {len(data.get('persons', []))}")
                elif data.get("type") == "pong":
                    print("Pong received")
                    
            except asyncio.TimeoutError:
                continue  # 无消息，继续监听
        
        # 6. 发送断开消息
        await websocket.send(json.dumps({"type": "disconnect"}))
```

### 3.3 关键数据结构

**查询参数**:
| 参数名 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| zone_ids | string | - | 逗号分隔的区域 ID |
| min_confidence | float | 0.5 | 最小置信度阈值 (0.0-1.0) |
| max_fps | int | 30 | 最大帧率 (1-60) |
| token | string | - | 认证令牌（如启用认证） |

**消息类型**:
| 消息类型 | 方向 | 说明 |
|----------|------|------|
| ping | Client→Server | 心跳请求 |
| pong | Server→Client | 心跳响应 |
| pose_update | Server→Client | 姿态数据更新 |
| disconnect | Client→Server | 断开连接通知 |
| get_status | Client→Server | 请求状态信息 |

### 3.4 依赖库

```python
import asyncio    # 异步 I/O 和事件循环
import json       # JSON 序列化/反序列化
import websockets # WebSocket 客户端实现
from datetime import datetime  # 时间戳记录
```

---

## 4. 关键代码路径与文件引用

### 4.1 服务端对应实现

| 本脚本测试点 | 服务端实现文件 | 关键函数/类 |
|--------------|----------------|-------------|
| WebSocket 连接管理 | `v1/src/api/websocket/connection_manager.py` | `ConnectionManager.connect()` |
| 姿态流端点 | `v1/src/api/routers/stream.py` | `websocket_pose_stream()` |
| 事件流端点 | `v1/src/api/routers/stream.py` | `websocket_events_stream()` |
| 消息处理 | `v1/src/api/routers/stream.py` | `handle_websocket_message()` |
| 姿态数据处理 | `v1/src/api/websocket/pose_stream.py` | `PoseStreamHandler` |
| 流服务 | `v1/src/services/stream_service.py` | `StreamService` |

### 4.2 路由注册

```python
# v1/src/api/routers/stream.py
@router.websocket("/pose")
async def websocket_pose_stream(...)

@router.websocket("/events")
async def websocket_events_stream(...)
```

### 4.3 应用集成

```python
# v1/src/app.py
from src.api.routers import pose, stream, health

app.include_router(
    stream.router,
    prefix=f"{settings.api_prefix}/stream",
    tags=["Streaming"]
)
```

### 4.4 相关测试文件

| 文件路径 | 说明 |
|----------|------|
| `v1/tests/integration/test_websocket_streaming.py` | WebSocket 集成测试（pytest） |
| `v1/tests/integration/test_streaming_pipeline.py` | 流管道集成测试 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖项 | 用途 | 安装方式 |
|--------|------|----------|
| websockets | WebSocket 客户端 | `pip install websockets` |
| asyncio | 异步编程（Python 标准库） | 内置 |
| json | JSON 处理（Python 标准库） | 内置 |

### 5.2 服务端依赖

测试脚本要求服务端已启动并监听 `localhost:8000`:

```bash
# 启动服务端（uvicorn）
python -m uvicorn src.app:app --host 0.0.0.0 --port 8000

# 或使用 CLI
wifi-densepose start
```

### 5.3 配置依赖

服务端配置（`v1/src/config/settings.py`）:
```python
# WebSocket 相关设置
websocket_ping_interval: int = 60  # 心跳间隔
websocket_timeout: int = 300       # 超时时间
enable_websockets: bool = True     # 启用 WebSocket

# 流设置
stream_fps: int = 30
stream_buffer_size: int = 100
```

### 5.4 交互时序图

```
Client (test script)                    Server (FastAPI)
        │                                      │
        │────── WebSocket Handshake ──────────▶│
        │                                      │
        │◀──────── Connection Established ─────│
        │     {"type": "connection_established"}│
        │                                      │
        │────── {"type": "ping"} ─────────────▶│
        │                                      │
        │◀──────── {"type": "pong"} ───────────│
        │                                      │
        │◀────── {"type": "pose_update"} ──────│ (streaming)
        │◀────── {"type": "pose_update"} ──────│
        │              ...                     │
        │                                      │
        │────── {"type": "disconnect"} ───────▶│
        │                                      │
        │────────── Connection Closed ────────▶│
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 硬编码 URI | 中 | `localhost:8000` 无法测试远程服务 |
| 无认证支持 | 中 | 当 `enable_authentication=True` 时测试会失败 |
| 固定测试时长 | 低 | 10 秒监听时间不可配置 |
| 无重连机制 | 低 | 连接断开后直接失败 |
| 异常处理简单 | 低 | 仅打印错误，无详细日志 |

### 6.2 边界情况

| 场景 | 当前行为 | 期望行为 |
|------|----------|----------|
| 服务端未启动 | 抛出异常并退出 | 应提供友好的错误提示 |
| 认证启用 | 连接被拒绝（1008） | 应支持 token 参数传递 |
| 高并发测试 | 单连接顺序测试 | 应支持并发连接测试 |
| 大数据量 | 消息统计仅计数 | 应统计字节数和延迟 |

### 6.3 改进建议

#### 6.3.1 配置化改进
```python
# 建议添加环境变量支持
import os

WEBSOCKET_TEST_URI = os.getenv("WEBSOCKET_TEST_URI", "ws://localhost:8000")
TEST_DURATION = int(os.getenv("TEST_DURATION", "10"))
AUTH_TOKEN = os.getenv("AUTH_TOKEN")
```

#### 6.3.2 认证支持
```python
# 在 URI 中添加 token 参数
uri = f"ws://localhost:8000/api/v1/stream/pose?token={auth_token}&zone_ids=..."
```

#### 6.3.3 性能测试增强
```python
# 添加延迟统计
latencies = []
start = time.time()
message = await websocket.recv()
latency = time.time() - start
latencies.append(latency)

# 计算 P50, P95, P99
print(f"P50 latency: {statistics.median(latencies)*1000:.2f}ms")
```

#### 6.3.4 并发测试
```python
# 添加并发连接测试
async def test_concurrent_connections(num_connections=10):
    tasks = [test_pose_streaming() for _ in range(num_connections)]
    await asyncio.gather(*tasks, return_exceptions=True)
```

#### 6.3.5 测试报告生成
```python
# 生成 JSON/HTML 测试报告
report = {
    "timestamp": datetime.now().isoformat(),
    "tests": {
        "pose_streaming": {"passed": True, "messages_received": 42},
        "event_streaming": {"passed": True, "events_received": 5},
        "error_handling": {"passed": True}
    }
}
```

### 6.4 与集成测试的关系

该脚本与 `v1/tests/integration/test_websocket_streaming.py` 的关系：
- **本脚本**: 手动测试工具，用于开发调试和演示
- **集成测试**: 自动化测试，使用 pytest 和 FastAPI TestClient
- **建议**: 将本脚本的核心逻辑抽取为可复用的测试库，供集成测试调用

---

## 7. 执行示例

```bash
# 1. 确保服务端已启动
cd /home/sansha/Github/RuView/v1
python -m uvicorn src.app:app --host 0.0.0.0 --port 8000

# 2. 运行测试脚本（另一个终端）
cd /home/sansha/Github/RuView/v1
python scripts/test_websocket_streaming.py

# 预期输出:
# ============================================================
# WiFi-DensePose WebSocket Streaming Tests
# ============================================================
# [2024-01-15 10:30:00.123456] Connecting to WebSocket...
# [2024-01-15 10:30:00.234567] Connected successfully!
# [2024-01-15 10:30:00.345678] Connection confirmed:
# {
#   "type": "connection_established",
#   "client_id": "...",
#   ...
# }
# ...
```

---

## 8. 总结

`test_websocket_streaming.py` 是一个实用的手动测试脚本，用于验证 WiFi-DensePose 系统的 WebSocket 流式传输功能。它覆盖了连接建立、心跳机制、数据接收和错误处理等核心场景，但存在硬编码配置和缺乏认证支持等局限。建议将其与自动化测试框架整合，并添加性能统计和并发测试能力。
