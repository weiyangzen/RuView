# v1/tests/fixtures 目录深度研究文档

**研究范围**: `v1/tests/fixtures` 及其上下文依赖  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/fixtures` 是 WiFi-DensePose 项目的测试基础设施核心目录，专门提供**可复用的测试夹具(Test Fixtures)**，用于支持整个 v1 模块的单元测试、集成测试、性能测试和 E2E 测试。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **API 测试客户端模拟** | 提供 Mock HTTP/WebSocket 客户端，支持 API 端点测试 |
| **CSI 数据生成** | 生成逼真的合成 CSI (Channel State Information) 数据用于测试 |
| **测试数据标准化** | 统一测试数据格式，确保跨测试模块的一致性 |
| **边界条件模拟** | 支持噪声、硬件伪影、多用户场景等复杂测试条件 |

### 1.3 在测试架构中的位置

```
v1/tests/
├── fixtures/           # 本目录 - 测试夹具
│   ├── api_client.py   # API 测试客户端
│   └── csi_data.py     # CSI 数据生成器
├── unit/               # 单元测试 (使用 fixtures)
├── integration/        # 集成测试 (使用 fixtures)
├── performance/        # 性能测试 (使用 fixtures)
├── e2e/               # E2E 测试
└── mocks/             # 硬件模拟 (与 fixtures 配合使用)
```

---

## 2. 功能点目的

### 2.1 api_client.py - API 测试客户端

#### 目的
为 REST API 和 WebSocket 测试提供完整的模拟客户端，支持：
- 无需启动真实服务器即可测试 API 逻辑
- 模拟网络延迟、错误、速率限制等边界条件
- 收集请求/响应历史用于断言验证

#### 功能模块

| 类/函数 | 功能 |
|---------|------|
| `MockAPIClient` | HTTP API 模拟客户端，支持 GET/POST/PUT/DELETE |
| `MockWebSocketClient` | WebSocket 模拟客户端，支持消息收发 |
| `APITestClient` | 高级测试客户端，组合 HTTP + WebSocket |
| `generate_test_csi_data()` | 生成测试用的 CSI 数据 |
| `create_test_user_credentials()` | 生成测试用户凭证 |
| `wait_for_condition()` | 异步条件等待工具 |

### 2.2 csi_data.py - CSI 数据生成器

#### 目的
为 CSI 处理管道测试提供**物理上合理的合成数据**，支持：
- 空房间、单人、多人场景模拟
- 不同活动模式（站立、行走、坐下、跌倒）
- 噪声和硬件伪影注入
- 时间序列生成用于时序分析测试

#### 功能模块

| 类/函数 | 功能 |
|---------|------|
| `CSIDataGenerator` | 核心 CSI 数据生成器类 |
| `generate_fall_detection_sequence()` | 跌倒检测场景序列 |
| `generate_multi_person_scenario()` | 多人场景序列 |
| `generate_noisy_environment_data()` | 噪声环境数据 |
| `generate_hardware_test_data()` | 带硬件伪影的数据 |
| `validate_csi_sample()` | CSI 样本结构验证 |
| `extract_features_from_csi()` | 特征提取工具 |

---

## 3. 具体技术实现

### 3.1 MockAPIClient 技术实现

#### 关键数据结构

```python
@dataclass
class APIResponse:
    status_code: int
    data: Dict[str, Any]
    headers: Dict[str, str]
    response_time_ms: float
    timestamp: datetime
```

#### 核心流程

1. **请求拦截与模拟**
   ```python
   async def _make_request(self, method: str, endpoint: str, **kwargs) -> APIResponse:
       # 1. 检查速率限制
       await self._check_rate_limit()
       # 2. 模拟网络延迟
       await self._simulate_network_delay(endpoint)
       # 3. 检查错误模拟配置
       await self._check_error_simulation(endpoint)
       # 4. 生成模拟响应
       response_data = await self._generate_mock_response(method, endpoint, kwargs)
       return APIResponse(...)
   ```

2. **响应生成策略**
   - `/health` → 返回系统健康状态
   - `/auth/login` → 生成 JWT token 对
   - `/auth/refresh` → 刷新 access token
   - `/pose/detect` → 返回模拟人体姿态检测结果
   - `/config` → 返回模型和处理配置

3. **速率限制模拟**
   ```python
   async def _check_rate_limit(self):
       if not self.rate_limit_config["enabled"]:
           return
       # 滑动窗口算法，60秒窗口
       if current_time - window_start > 60:
           reset counter
       if counter >= limit:
           raise RateLimitError
   ```

### 3.2 MockWebSocketClient 技术实现

#### 关键特性

- **自动响应模式**: 根据消息类型自动生成响应
- **消息注入**: 支持模拟服务器主动推送
- **延迟模拟**: 可配置响应延迟

#### 消息处理协议

| 消息类型 | 响应类型 | 说明 |
|---------|---------|------|
| `subscribe` | `subscription_confirmed` | 订阅确认 |
| `pose_request` | `pose_data` | 姿态数据响应 |
| `ping` | `pong` | 心跳响应 |

### 3.3 CSIDataGenerator 技术实现

#### 核心算法

1. **空房间模式生成**
   ```python
   def generate_empty_room_sample(self):
       # 基础幅度: 正态分布 N(0.3, 0.05)
       amplitude = np.random.normal(0.3, 0.05, (n_ant, n_sc))
       # 相位: 均匀分布 [-π, π]
       phase = np.random.uniform(-np.pi, np.pi, (n_ant, n_sc))
       # 时序稳定性: 95% 自相关
       amplitude = 0.95 * last_amplitude + 0.05 * new_amplitude
   ```

2. **单人活动模式**
   ```python
   def generate_single_person_sample(self, activity):
       patterns = {
           "standing": {"amplitude_mean": 0.5, "movement_freq": 0.1},
           "walking": {"amplitude_mean": 0.6, "movement_freq": 2.0},
           "sitting": {"amplitude_mean": 0.4, "movement_freq": 0.05},
           "fallen": {"amplitude_mean": 0.35, "movement_freq": 0.02}
       }
       # 添加运动调制: A * sin(2πft)
       movement_modulation = 0.1 * np.sin(2π * freq * timestamp)
   ```

3. **多人场景合成**
   ```python
   def generate_multi_person_sample(self, num_persons):
       # 从空房间基线开始
       base = generate_empty_room()
       # 叠加每个人的贡献（空间偏移避免重叠）
       for i, person in enumerate(persons):
           spatial_offset = i * n_sc // num_persons
           person_amplitude = np.roll(person_amplitude, spatial_offset)
           base += person_contribution
       # 应用多人复杂度乘数
       amplitude *= multipliers[num_persons]["amplitude_multiplier"]
   ```

#### 数据验证规则

```python
def validate_csi_sample(sample):
    required_fields = [
        "timestamp", "router_id", "amplitude", "phase",
        "frequency", "bandwidth", "num_antennas", "num_subcarriers"
    ]
    # 幅度范围: [0, 1]
    # 相位范围: [-π, π]
    # 形状检查: (num_antennas, num_subcarriers)
```

### 3.4 特征提取实现

```python
def extract_features_from_csi(sample):
    return {
        "amplitude_mean": float(np.mean(amplitude)),
        "amplitude_std": float(np.std(amplitude)),
        "phase_variance": float(np.var(phase)),
        "phase_coherence": float(np.abs(np.mean(np.exp(1j * phase)))),
        "signal_energy": float(np.sum(amplitude ** 2)),
        "spatial_correlation": float(np.mean(np.corrcoef(amplitude))),
        "frequency_diversity": float(np.std(np.mean(amplitude, axis=0)))
    }
```

---

## 4. 关键代码路径与文件引用

### 4.1 fixtures 内部依赖

```
api_client.py
    ├── 依赖: aiohttp, websockets, jwt
    └── 被引用: 所有 API 相关测试

csi_data.py
    ├── 依赖: numpy
    └── 被引用: CSI 处理单元测试、集成测试
```

### 4.2 调用方分析

| 调用方 | 引用方式 | 用途 |
|--------|---------|------|
| `v1/tests/unit/test_csi_*.py` | 直接导入 | CSI 处理器单元测试 |
| `v1/tests/integration/test_csi_pipeline.py` | 直接导入 | CSI 管道集成测试 |
| `v1/tests/integration/test_pose_pipeline.py` | 直接导入 | 姿态估计管道测试 |
| `v1/tests/performance/test_api_*.py` | 直接导入 | API 性能测试 |
| `v1/tests/mocks/hardware_mocks.py` | 概念复用 | 硬件模拟 |
| `v1/src/testing/mock_csi_generator.py` | 类似实现 | 生产环境测试数据 |

### 4.3 与生产代码的关系

```
fixtures/csi_data.py  ──→  src/testing/mock_csi_generator.py
      (测试专用)              (开发/测试共用)
      
fixtures/api_client.py ──→  src/api/routers/*.py
      (模拟客户端)             (真实端点实现)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖包 | 用途 | 最小版本 |
|--------|------|---------|
| `numpy` | CSI 矩阵运算 | 1.20+ |
| `aiohttp` | HTTP 客户端模拟 | 3.8+ |
| `websockets` | WebSocket 模拟 | 10.0+ |
| `PyJWT` | JWT token 生成 | 2.0+ |
| `pytest` | 测试框架 | 7.0+ |
| `pytest-asyncio` | 异步测试支持 | 0.21+ |

### 5.2 内部依赖

```python
# api_client.py 内部依赖
import asyncio
import aiohttp
import jwt
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional, Union, AsyncGenerator
from unittest.mock import AsyncMock, MagicMock
import websockets

# csi_data.py 内部依赖
import numpy as np
from datetime import datetime, timedelta
from typing import Dict, Any, List, Optional, Tuple
import json
import random
```

### 5.3 配置依赖

fixtures 不直接依赖配置文件，但通过参数接受配置：

```python
# CSIDataGenerator 配置参数
generator = CSIDataGenerator(
    frequency=5.8e9,      # 5.8 GHz
    bandwidth=80e6,       # 80 MHz
    num_antennas=4,
    num_subcarriers=64
)

# MockAPIClient 配置参数
client = MockAPIClient(base_url="http://localhost:8000")
client.enable_rate_limiting(requests_per_minute=60)
client.simulate_error("/pose/detect", "timeout", probability=0.1)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **随机数种子未固定** | 中 | `csi_data.py` 使用 `np.random` 和 `random`，可能导致测试不稳定 |
| **缺少 `random` 导入** | 高 | `api_client.py` 第 131 行使用 `random.random()` 但未导入 `random` 模块 |
| **JWT 密钥硬编码** | 低 | 测试代码中使用 `"secret"` 作为 JWT 密钥，仅用于测试 |
| **响应时间精度** | 低 | `time.time()` 在不同平台精度不同，可能影响性能测试 |

### 6.2 边界条件

1. **CSI 数据生成边界**
   - 支持天线数: 1-4
   - 支持子载波数: 56-242 (对应 20/40/80/160 MHz 带宽)
   - 时间序列长度: 受内存限制，建议 < 10000 帧

2. **API 客户端边界**
   - 速率限制窗口: 60 秒固定
   - 请求历史: 无上限，长测试可能内存泄漏
   - WebSocket 消息队列: 无界，可能 OOM

3. **并发测试边界**
   - `simulate_concurrent_requests()` 使用 `asyncio.gather`，可能受事件循环限制
   - 无真实连接池模拟

### 6.3 改进建议

#### 高优先级

1. **修复缺失导入**
   ```python
   # api_client.py 需要添加
   import random
   ```

2. **添加随机数种子控制**
   ```python
   class CSIDataGenerator:
       def __init__(self, ..., seed: Optional[int] = None):
           if seed is not None:
               np.random.seed(seed)
               random.seed(seed)
   ```

3. **添加内存限制**
   ```python
   class MockAPIClient:
       def __init__(self, ...):
           self.max_request_history = 10000  # 限制历史记录
   ```

#### 中优先级

4. **支持更多 CSI 格式**
   - 当前仅支持通用格式
   - 建议添加 ESP32 二进制格式、Atheros 格式支持

5. **增强 API 响应模板**
   ```python
   # 支持动态响应生成
   def register_endpoint(self, endpoint: str, handler: Callable):
       self.custom_handlers[endpoint] = handler
   ```

6. **性能监控集成**
   ```python
   # 添加性能指标收集
   def get_performance_metrics(self) -> Dict[str, Any]:
       return {
           "avg_response_time": ...,
           "p99_response_time": ...,
           "requests_per_second": ...
       }
   ```

#### 低优先级

7. **文档和示例**
   - 添加使用示例代码
   - 添加 CSI 数据格式说明文档

8. **类型注解完善**
   - 部分函数返回类型为 `Dict[str, Any]`，可进一步细化

### 6.4 测试覆盖建议

| 测试类型 | 建议 |
|---------|------|
| 单元测试 | 为 fixtures 本身添加单元测试 |
| 边界测试 | 测试 CSI 生成器的参数边界 |
| 性能测试 | 测试大规模时间序列生成性能 |
| 稳定性测试 | 长时间运行测试检查内存泄漏 |

---

## 7. 附录

### 7.1 文件清单

```
v1/tests/fixtures/
├── api_client.py      # 661 行 - API 测试客户端
└── csi_data.py        # 487 行 - CSI 数据生成器
```

### 7.2 关键类继承关系

```
MockAPIClient
├── 组合: MockWebSocketClient (通过 APITestClient)
└── 数据: APIResponse

CSIDataGenerator
└── 生成: Dict[str, Any] (CSI sample)

APITestClient
├── 组合: MockAPIClient
└── 组合: MockWebSocketClient
```

### 7.3 与 ADR 的关系

- **ADR-018**: ESP32 二进制 CSI 格式 - `csi_data.py` 生成的数据格式与 ADR-018 兼容
- **ADR-006**: 统一内存服务 - fixtures 中的数据格式与内存服务接口一致

---

*文档结束*
