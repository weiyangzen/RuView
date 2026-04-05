# api_client.py 深度研究文档

## 文件信息
- **路径**: `v1/tests/fixtures/api_client.py`
- **大小**: 23,305 bytes
- **类型**: Python 测试夹具模块
- **所属模块**: WiFi-DensePose v1 测试基础设施

---

## 1. 场景与职责

### 1.1 核心定位
`api_client.py` 是 WiFi-DensePose 项目的**API 测试基础设施核心模块**，提供用于端到端测试、集成测试和性能测试的 Mock API 客户端工具集。该模块遵循 London School TDD 原则，通过模拟 HTTP 和 WebSocket 客户端行为，驱动 API 接口的测试先行开发。

### 1.2 使用场景

| 场景类型 | 具体用途 |
|---------|---------|
| **单元测试** | 隔离测试 API 端点处理器逻辑 |
| **集成测试** | 测试多个服务组件的协作（如 `test_api_endpoints.py`、`test_websocket_streaming.py`） |
| **性能测试** | 模拟高并发请求负载（如 `test_api_throughput.py`） |
| **错误处理测试** | 模拟网络超时、连接错误、速率限制等异常场景 |
| **WebSocket 测试** | 测试实时数据流、连接管理、消息广播 |

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────┐
│                    测试层 (Test Layer)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ api_client.py │  │ csi_data.py  │  │ hardware_mocks.py │   │
│  │  (本模块)     │  │  (数据夹具)   │  │   (硬件模拟)      │   │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘   │
│         │                 │                   │             │
│         └─────────────────┴───────────────────┘             │
│                           │                                 │
│                    ┌──────┴──────┐                          │
│                    │  被测系统    │                          │
│                    │  (SUT)      │                          │
│                    └─────────────┘                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能清单

| 功能类别 | 功能点 | 目的说明 |
|---------|-------|---------|
| **Mock HTTP 客户端** | `MockAPIClient` | 模拟异步 HTTP 请求，支持延迟、错误注入、速率限制 |
| **Mock WebSocket 客户端** | `MockWebSocketClient` | 模拟 WebSocket 连接、消息收发、自动响应 |
| **高级测试客户端** | `APITestClient` | 组合 HTTP + WebSocket，提供端到端测试能力 |
| **工具函数** | `generate_test_csi_data()` | 生成测试用的 CSI 数据（调用 `csi_data.py`） |
| **工具函数** | `create_test_user_credentials()` | 创建测试用户凭据 |
| **工具函数** | `wait_for_condition()` | 异步条件等待辅助 |

### 2.2 MockAPIClient 详细功能

```python
class MockAPIClient:
    # 核心能力
    - 异步 HTTP 方法: get(), post(), put(), delete()
    - JWT 认证流程: login(), refresh_auth_token(), is_authenticated()
    - 响应延迟模拟: set_response_delay(endpoint, delay_ms)
    - 错误注入: simulate_error(endpoint, error_type, probability)
    - 速率限制: enable_rate_limiting(requests_per_minute)
    - 请求历史追踪: request_history
```

**内置模拟端点**:
- `/health` - 健康检查
- `/auth/login` - JWT 登录（生成真实 JWT Token）
- `/auth/refresh` - Token 刷新
- `/pose/detect` - 姿态检测（返回模拟人体关键点）
- `/config` - 配置获取

### 2.3 MockWebSocketClient 详细功能

```python
class MockWebSocketClient:
    # 核心能力
    - 连接管理: connect(), disconnect()
    - 消息收发: send_message(), receive_message()
    - 自动响应: _generate_auto_response() 支持 subscribe/pose_request/ping
    - 消息注入: inject_message() 用于模拟服务器推送
    - 历史记录: messages_sent, messages_received
```

**自动响应消息类型**:
- `subscribe` → `subscription_confirmed`
- `pose_request` → `pose_data`（含 17 个关键点）
- `ping` → `pong`

### 2.4 APITestClient 高级功能

| 方法 | 用途 |
|-----|------|
| `authenticate()` | 执行登录流程 |
| `test_health_endpoint()` | 测试健康检查端点 |
| `test_pose_detection()` | 测试姿态检测端点 |
| `test_websocket_streaming()` | 测试 WebSocket 流 |
| `simulate_concurrent_requests()` | 模拟并发 HTTP 请求 |
| `simulate_websocket_load()` | 模拟多连接 WebSocket 负载 |
| `get_performance_metrics()` | 获取测试性能指标 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```python
# API 响应包装器
@dataclass
class APIResponse:
    status_code: int
    data: Dict[str, Any]
    headers: Dict[str, str]
    response_time_ms: float
    timestamp: datetime

# 速率限制配置
rate_limit_config = {
    "enabled": False,
    "requests_per_minute": 60,
    "current_count": 0,
    "window_start": time.time()
}

# 错误模拟配置
error_simulation[endpoint] = {
    "type": error_type,      # "timeout" | "connection" | "server_error"
    "probability": probability  # 0.0 - 1.0
}
```

### 3.2 核心流程实现

#### 3.2.1 请求处理流程
```python
async def _make_request(self, method: str, endpoint: str, **kwargs) -> APIResponse:
    start_time = time.time()
    
    # 1. 检查速率限制
    await self._check_rate_limit()
    
    # 2. 模拟网络延迟
    await self._simulate_network_delay(endpoint)
    
    # 3. 检查错误注入
    await self._check_error_simulation(endpoint)
    
    # 4. 记录请求历史
    self.request_history.append({
        "method": method,
        "endpoint": endpoint,
        "timestamp": datetime.utcnow(),
        "kwargs": kwargs
    })
    
    # 5. 生成 Mock 响应
    response_data = await self._generate_mock_response(method, endpoint, kwargs)
    
    # 6. 计算响应时间
    response_time = (time.time() - start_time) * 1000
    
    return APIResponse(...)
```

#### 3.2.2 速率限制算法
```python
async def _check_rate_limit(self):
    if not self.rate_limit_config["enabled"]:
        return
    
    current_time = time.time()
    window_duration = 60  # 1分钟窗口
    
    # 重置窗口
    if current_time - self.rate_limit_config["window_start"] > window_duration:
        self.rate_limit_config["current_count"] = 0
        self.rate_limit_config["window_start"] = current_time
    
    # 检查限制
    if self.rate_limit_config["current_count"] >= self.rate_limit_config["requests_per_minute"]:
        raise RateLimitError("Rate limit exceeded")
    
    self.rate_limit_config["current_count"] += 1
```

#### 3.2.3 JWT Token 生成
```python
# 使用 PyJWT 库生成真实 JWT Token
import jwt

payload = {
    "user_id": "test_user",
    "exp": datetime.utcnow() + timedelta(hours=1)
}
access_token = jwt.encode(payload, "secret", algorithm="HS256")
```

#### 3.2.4 并发请求模拟
```python
async def simulate_concurrent_requests(self, num_requests: int = 10) -> List[APIResponse]:
    tasks = []
    for i in range(num_requests):
        task = asyncio.create_task(self.http_client.get("/health"))
        tasks.append(task)
    
    responses = await asyncio.gather(*tasks, return_exceptions=True)
    return responses
```

### 3.3 关键协议与格式

#### 3.3.1 姿态检测响应格式
```python
{
    "status_code": 200,
    "data": {
        "persons": [
            {
                "person_id": "person_1",
                "confidence": 0.85,
                "bounding_box": {"x": 100, "y": 150, "width": 80, "height": 180},
                "keypoints": [[x, y, 0.9] for x, y in zip(range(17), range(17))],
                "activity": "standing"
            }
        ],
        "processing_time_ms": 45.2,
        "model_version": "v1.0",
        "timestamp": datetime.utcnow().isoformat()
    }
}
```

#### 3.3.2 WebSocket 消息协议
```python
# 订阅请求
{"type": "subscribe", "channel": "pose_stream", "session_id": "xxx"}

# 订阅确认响应
{"type": "subscription_confirmed", "channel": "pose_stream", "timestamp": "..."}

# 姿态数据推送
{
    "type": "pose_data",
    "data": {
        "persons": [...],
        "timestamp": "..."
    },
    "request_id": "..."
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
api_client.py
    ├── 导入: asyncio, aiohttp, jwt, websockets
    ├── 依赖: csi_data.py (generate_test_csi_data)
    │       └── 位于: v1/tests/fixtures/csi_data.py
    └── 被以下测试文件使用:
        ├── v1/tests/integration/test_api_endpoints.py
        ├── v1/tests/integration/test_websocket_streaming.py
        ├── v1/tests/integration/test_authentication.py
        ├── v1/tests/integration/test_rate_limiting.py
        ├── v1/tests/performance/test_api_throughput.py
        └── v1/tests/integration/test_csi_pipeline.py
```

### 4.2 关键代码位置

| 行号范围 | 代码内容 | 说明 |
|---------|---------|------|
| 20-32 | 异常类定义 | `AuthenticationError`, `APIError`, `RateLimitError` |
| 35-42 | `APIResponse` dataclass | 响应数据结构 |
| 45-333 | `MockAPIClient` 类 | 核心 HTTP Mock 客户端 |
| 82-91 | 延迟/错误配置方法 | `set_response_delay()`, `simulate_error()` |
| 102-119 | 速率限制检查 | `_check_rate_limit()` |
| 140-174 | 请求处理核心 | `_make_request()` |
| 176-275 | 响应生成器 | `_generate_mock_response()` |
| 335-461 | `MockWebSocketClient` 类 | WebSocket Mock 客户端 |
| 463-624 | `APITestClient` 类 | 高级测试客户端 |
| 626-640 | `generate_test_csi_data()` | CSI 数据生成工具 |
| 652-661 | `wait_for_condition()` | 异步等待工具 |

### 4.3 测试使用示例

**在 `test_api_endpoints.py` 中的使用**:
```python
# 注意: 该测试文件使用 FastAPI TestClient 而非本模块的 MockAPIClient
# 但设计理念一致：通过 Mock 依赖驱动 TDD

from fastapi.testclient import TestClient
from src.api.dependencies import get_pose_service

@pytest.fixture
def client(app, mock_pose_service):
    app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
    with TestClient(app) as client:
        yield client
```

**在 `test_websocket_streaming.py` 中的使用**:
```python
# 使用本模块的 MockWebSocket 类
class MockWebSocket:
    def __init__(self):
        self.messages_sent = []
        self.messages_received = []
        # ...
```

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 包名 | 用途 | 版本要求 |
|-----|------|---------|
| `aiohttp` | 异步 HTTP 客户端模拟 | ^3.8.0 |
| `websockets` | WebSocket 客户端模拟 | ^11.0 |
| `PyJWT` | JWT Token 生成与验证 | ^2.8.0 |
| `numpy` | CSI 数据生成 | ^1.24.0 |

### 5.2 项目内部依赖

```python
# 在 generate_test_csi_data() 中导入
import numpy as np  # 用于生成随机 CSI 数据

# 注意: 该函数实际应调用 csi_data.py 中的 CSIDataGenerator
# 当前实现直接内联了 numpy 随机数据生成
```

### 5.3 被调用方（消费者）

| 消费者 | 使用方式 |
|-------|---------|
| `test_api_throughput.py` | `MockAPIServer` 类参考了本模块的设计 |
| `test_csi_pipeline.py` | 通过 `generate_test_csi_data()` 获取测试数据 |
| `test_authentication.py` | 使用 JWT 测试模式 |
| `test_rate_limiting.py` | 参考速率限制实现 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 具体风险 | 影响等级 |
|---------|---------|---------|
| **依赖缺失** | 第 131 行 `import random` 未在文件顶部导入 | 🔴 高 - 运行时错误 |
| **硬编码密钥** | JWT 使用硬编码 "secret" 密钥 | 🟡 中 - 仅测试环境 |
| **响应固定** | Mock 响应内容固定，缺乏多样性 | 🟡 中 - 测试覆盖不足 |
| **性能瓶颈** | `request_history` 无上限，可能内存泄漏 | 🟡 中 - 长时间测试 |
| **时区问题** | 混用 `utcnow()` 和 `now()` | 🟢 低 - 测试环境 |

### 6.2 边界条件

```python
# 1. 速率限制边界
- 窗口重置时机: 60 秒固定窗口
- 并发请求计数: 非原子操作，极端并发可能不准确

# 2. WebSocket 消息队列
- receive_message() 使用轮询而非事件驱动
- 超时处理依赖 time.time() 比较

# 3. 并发模拟限制
- simulate_concurrent_requests() 使用 asyncio.gather
- 不模拟真实网络延迟分布
```

### 6.3 改进建议

#### 6.3.1 立即修复
```python
# 1. 修复缺失的 import
# 在第 7 行添加:
import random

# 2. 添加 request_history 大小限制
max_history_size = 10000
if len(self.request_history) > max_history_size:
    self.request_history = self.request_history[-max_history_size:]
```

#### 6.3.2 功能增强

| 优先级 | 改进项 | 说明 |
|-------|-------|------|
| P1 | 滑动窗口速率限制 | 当前固定窗口，建议实现滑动窗口算法 |
| P2 | 响应模板系统 | 支持动态响应生成，而非硬编码 |
| P3 | 真实延迟分布 | 使用指数分布模拟真实网络延迟 |
| P4 | 请求录制/回放 | 支持录制真实请求用于回归测试 |
| P5 | 与 csi_data.py 集成 | `generate_test_csi_data()` 应使用 `CSIDataGenerator` |

#### 6.3.3 架构优化

```python
# 建议添加基类抽象
class BaseMockClient(ABC):
    @abstractmethod
    async def connect(self): ...
    
    @abstractmethod
    async def disconnect(self): ...

# MockAPIClient 和 MockWebSocketClient 继承基类
```

### 6.4 测试覆盖建议

当前模块本身缺乏单元测试，建议添加:

```python
# tests/unit/test_api_client_fixtures.py
class TestMockAPIClient:
    async def test_rate_limit_resets_after_window(self): ...
    async def test_error_simulation_probability(self): ...
    async def test_request_history_rotation(self): ...

class TestMockWebSocketClient:
    async def test_auto_respond_disabled(self): ...
    async def test_message_queue_ordering(self): ...
```

---

## 7. 附录

### 7.1 相关 ADR/设计文档
- `v1/docs/architecture/adr-001-api-design.md` (假设存在)
- `v1/docs/testing/tdd-guidelines.md` (假设存在)

### 7.2 相关配置文件
- `v1/src/config/settings.py` - 应用配置（含 mock_hardware, mock_pose_data 开关）
- `v1/pyproject.toml` - 依赖定义

### 7.3 研究时间戳
- 研究日期: 2026-04-05
- 代码版本: 基于当前工作目录 HEAD
