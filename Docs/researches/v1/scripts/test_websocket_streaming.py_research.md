# WebSocket Streaming Test Script 研究文档

## 文件信息
- **文件路径**: `v1/scripts/test_websocket_streaming.py`
- **文件大小**: 5,894 bytes
- **文件类型**: Python 测试脚本
- **主要用途**: WiFi-DensePose 实时姿态数据流 WebSocket 测试工具

---

## 1. 场景与职责

### 1.1 使用场景
该脚本是一个独立的 WebSocket 客户端测试工具，用于验证 WiFi-DensePose API 的实时数据流功能：

1. **开发调试**: 开发人员在本地开发环境中测试 WebSocket 连接和数据流
2. **集成测试**: 验证姿态估计数据流是否正确传输
3. **事件流测试**: 测试实时事件（如运动检测、存在检测）的推送
4. **错误处理验证**: 验证 WebSocket 错误处理机制

### 1.2 核心职责
- 建立与 WiFi-DensePose API 的 WebSocket 连接
- 测试姿态数据流 (`/api/v1/stream/pose`) 的实时传输
- 测试事件流 (`/api/v1/stream/events`) 的实时推送
- 验证 WebSocket 协议的错误处理机制
- 提供连接状态和数据接收的实时反馈

---

## 2. 功能点目的

### 2.1 姿态数据流测试 (`test_pose_streaming`)
**目的**: 验证姿态估计数据的实时流传输

**测试参数**:
- 连接端点: `ws://localhost:8000/api/v1/stream/pose`
- 查询参数:
  - `zone_ids=zone_1,zone_2`: 订阅特定区域
  - `min_confidence=0.3`: 最小置信度阈值
  - `max_fps=10`: 最大帧率限制

**测试流程**:
1. 建立 WebSocket 连接
2. 接收连接确认消息
3. 发送 ping 消息测试双向通信
4. 监听姿态更新消息 10 秒
5. 统计接收消息数量
6. 发送断开连接消息

**消息类型处理**:
- `pose_update`: 姿态更新数据（帧ID、检测到的人数、区域摘要）
- `pong`: ping 响应
- 其他类型: 通用消息处理

### 2.2 事件流测试 (`test_event_streaming`)
**目的**: 验证实时事件推送功能

**测试参数**:
- 连接端点: `ws://localhost:8000/api/v1/stream/events`
- 查询参数:
  - `event_types=motion,presence`: 订阅运动检测和存在检测事件
  - `zone_ids=zone_1`: 订阅特定区域

**测试流程**:
1. 建立 WebSocket 连接
2. 接收连接确认
3. 发送状态请求消息
4. 监听最多 5 条事件消息（2秒超时）

### 2.3 错误处理测试 (`test_websocket_errors`)
**目的**: 验证 WebSocket 错误处理机制

**测试场景**:
1. **无效端点测试**: 连接不存在的端点 `/api/v1/stream/invalid`，验证错误响应
2. **无效 JSON 测试**: 发送格式错误的 JSON 数据，验证服务器错误处理

---

## 3. 具体技术实现

### 3.1 关键技术栈
- **`websockets` 库**: 提供异步 WebSocket 客户端功能
- **`asyncio`**: 异步编程框架
- **`json`**: JSON 数据序列化/反序列化
- **`datetime`**: 时间戳记录

### 3.2 核心数据结构

#### WebSocket 连接配置
```python
uri = "ws://localhost:8000/api/v1/stream/pose?zone_ids=zone_1,zone_2&min_confidence=0.3&max_fps=10"
```

#### 消息协议
**客户端发送消息**:
```json
{"type": "ping"}
{"type": "disconnect"}
{"type": "get_status"}
```

**服务器响应消息**:
```json
// 连接确认
{
  "type": "connection_established",
  "client_id": "uuid",
  "timestamp": "2024-01-01T00:00:00Z",
  "config": {...}
}

// 姿态更新
{
  "type": "pose_update",
  "frame_id": "frame-001",
  "persons": [...],
  "zone_summary": {...}
}

// Pong 响应
{
  "type": "pong",
  "timestamp": "2024-01-01T00:00:00Z"
}
```

### 3.3 关键流程

#### 主测试流程
```
main()
├── test_pose_streaming()      # 测试姿态数据流
├── test_event_streaming()     # 测试事件流
└── test_websocket_errors()    # 测试错误处理
```

#### 姿态流测试流程
```
test_pose_streaming()
├── websockets.connect(uri)     # 建立连接
├── websocket.recv()            # 接收连接确认
├── websocket.send(ping_msg)    # 发送 ping
├── 循环监听 (10秒)
│   ├── asyncio.wait_for(websocket.recv(), timeout=1.0)
│   ├── json.loads(message)
│   └── 根据 type 处理消息
└── websocket.send(disconnect_msg)  # 发送断开
```

### 3.4 超时与容错机制
- **消息接收超时**: 1.0 秒（姿态流）、2.0 秒（事件流）
- **测试时长**: 姿态流测试持续 10 秒
- **异常处理**: 捕获 `asyncio.TimeoutError` 和通用 `Exception`

---

## 4. 关键代码路径与文件引用

### 4.1 被测系统代码路径

| 组件 | 文件路径 | 职责 |
|------|----------|------|
| WebSocket 路由 | `v1/src/api/routers/stream.py` | 定义 WebSocket 端点 |
| 连接管理器 | `v1/src/api/websocket/connection_manager.py` | 管理 WebSocket 连接生命周期 |
| 姿态流处理器 | `v1/src/api/websocket/pose_stream.py` | 处理姿态数据流逻辑 |
| 流服务 | `v1/src/services/stream_service.py` | 流数据业务逻辑 |
| 应用工厂 | `v1/src/app.py` | FastAPI 应用创建和 WebSocket 注册 |

### 4.2 测试脚本代码结构

```
v1/scripts/test_websocket_streaming.py
├── 导入依赖 (asyncio, json, websockets, datetime)
├── test_pose_streaming()           # 行 13-73
│   ├── 连接建立
│   ├── 消息监听循环
│   └── 连接关闭
├── test_event_streaming()          # 行 76-108
│   ├── 连接建立
│   └── 事件监听
├── test_websocket_errors()         # 行 111-133
│   ├── 无效端点测试
│   └── 无效 JSON 测试
└── main()                          # 行 136-157
    └── 执行所有测试
```

### 4.3 相关测试文件
- `v1/tests/integration/test_websocket_streaming.py`: 集成测试套件，包含更详细的测试用例

---

## 5. 依赖与外部交互

### 5.1 Python 依赖
```python
# 标准库
import asyncio
import json
from datetime import datetime

# 第三方库
import websockets  # websockets>=12.0
```

### 5.2 外部服务依赖

| 服务 | 地址 | 用途 |
|------|------|------|
| WiFi-DensePose API | `ws://localhost:8000` | WebSocket 服务器 |
| 姿态流端点 | `/api/v1/stream/pose` | 姿态数据流 |
| 事件流端点 | `/api/v1/stream/events` | 事件数据流 |

### 5.3 交互协议

#### WebSocket 连接建立
```
Client                                      Server
  |                                           |
  |---- GET /api/v1/stream/pose?... --------->|
  |                                           |
  |<--- 101 Switching Protocols --------------|
  |                                           |
  |<--- {"type": "connection_established"} ---|
  |                                           |
  |---- {"type": "ping"} -------------------->|
  |                                           |
  |<--- {"type": "pong"} ---------------------|
  |                                           |
  |<--- {"type": "pose_update", ...} ---------|
  |         [持续推送]                         |
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: 硬编码配置
**问题**: 服务器地址 `localhost:8000` 硬编码，无法测试远程服务器
```python
uri = "ws://localhost:8000/api/v1/stream/pose?..."
```
**建议**: 支持环境变量或命令行参数配置目标服务器

#### 风险 2: 缺乏认证支持
**问题**: 脚本未实现 token 认证，无法测试启用认证的端点
**建议**: 添加 `--token` 参数支持 JWT 认证

#### 风险 3: 有限的错误诊断
**问题**: 错误信息仅打印到控制台，缺乏详细诊断
**建议**: 添加日志级别控制和详细诊断输出

#### 风险 4: 无性能指标收集
**问题**: 仅统计消息数量，缺乏延迟、抖动等指标
**建议**: 添加消息延迟测量和吞吐量统计

### 6.2 边界条件

| 边界条件 | 当前处理 | 潜在问题 |
|----------|----------|----------|
| 服务器未启动 | 抛出异常 | 错误信息不够友好 |
| 网络中断 | 抛出异常 | 无重连机制 |
| 大量消息 | 顺序处理 | 可能阻塞 |
| 无效 JSON | 捕获异常 | 仅打印错误 |

### 6.3 改进建议

#### 高优先级
1. **参数化配置**
   ```python
   import argparse
   parser.add_argument('--host', default='localhost')
   parser.add_argument('--port', type=int, default=8000)
   parser.add_argument('--token', help='Authentication token')
   ```

2. **重连机制**
   ```python
   async def connect_with_retry(uri, max_retries=3):
       for attempt in range(max_retries):
           try:
               return await websockets.connect(uri)
           except Exception as e:
               if attempt == max_retries - 1:
                   raise
               await asyncio.sleep(2 ** attempt)
   ```

3. **性能指标收集**
   ```python
   latencies = []
   start_time = time.time()
   # ... 接收消息
   latency = time.time() - start_time
   latencies.append(latency)
   ```

#### 中优先级
4. **并发连接测试**: 支持模拟多个并发客户端
5. **消息持久化**: 将接收的数据保存到文件供分析
6. **可视化输出**: 使用 Rich 库美化输出

#### 低优先级
7. **WebSocket SSL/TLS 支持**: 支持 `wss://` 协议
8. **自动发现**: 自动发现本地运行的服务器实例

### 6.4 与生产环境的差异

| 方面 | 测试脚本 | 生产环境 |
|------|----------|----------|
| 认证 | 不支持 | JWT Token 必需 |
| 连接数 | 单连接 | 数千并发 |
| 错误处理 | 简单打印 | 完整日志+监控 |
| 配置 | 硬编码 | 环境变量+配置中心 |

---

## 7. 总结

`test_websocket_streaming.py` 是一个功能完整的 WebSocket 测试工具，用于验证 WiFi-DensePose API 的实时数据流功能。它覆盖了姿态数据流、事件流和错误处理三个核心场景，采用异步编程模型确保高效的消息处理。

**主要优点**:
- 代码简洁，易于理解和使用
- 覆盖主要 WebSocket 功能场景
- 提供实时反馈和统计信息

**主要限制**:
- 配置灵活性不足
- 缺乏认证支持
- 性能分析能力有限

**建议**: 在将其用于生产环境测试前，应实现参数化配置和认证支持。
