# v1/tests/fixtures 目录深度研究报告

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/fixtures` 是 WiFi-DensePose 项目的测试基础设施核心目录，专门提供**可复用的测试夹具（test fixtures）**，用于支持单元测试、集成测试、性能测试和端到端测试。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **API测试客户端模拟** | 提供 Mock API Client 和 WebSocket Client，用于HTTP/WebSocket接口测试 |
| **CSI测试数据生成** | 生成逼真的CSI（Channel State Information）数据，模拟不同场景（空房间、单人活动、多人活动） |
| **测试数据验证** | 提供CSI数据结构验证和特征提取工具 |
| **测试场景构建** | 支持跌倒检测、多人监控等复杂测试场景的构建 |

### 1.3 与项目架构的关系

```
v1/tests/
├── fixtures/          # 本目录 - 测试夹具
│   ├── api_client.py  # API测试客户端
│   └── csi_data.py    # CSI数据生成器
├── unit/              # 单元测试 - 使用fixtures
├── integration/       # 集成测试 - 使用fixtures
├── performance/       # 性能测试 - 使用fixtures
├── e2e/              # 端到端测试 - 使用fixtures
└── mocks/            # 硬件模拟 - 与fixtures互补
```

---

## 2. 功能点目的

### 2.1 api_client.py 功能详解

#### 2.1.1 MockAPIClient 类

**目的**：模拟HTTP API客户端，用于REST API测试而无需启动真实服务器。

**核心功能**：
- **请求模拟**：支持 GET/POST/PUT/DELETE 方法
- **响应延迟模拟**：可配置端点级别的延迟（`set_response_delay`）
- **错误注入**：支持模拟超时、连接错误、服务器错误（`simulate_error`）
- **速率限制测试**：内置令牌桶算法实现（`enable_rate_limiting`）
- **JWT认证模拟**：生成和刷新访问令牌

**支持的模拟端点**：
| 端点 | 方法 | 用途 |
|------|------|------|
| `/health` | GET | 健康检查 |
| `/auth/login` | POST | 用户认证 |
| `/auth/refresh` | POST | 令牌刷新 |
| `/pose/detect` | POST | 姿态检测 |
| `/config` | GET | 配置获取 |

#### 2.1.2 MockWebSocketClient 类

**目的**：模拟WebSocket客户端，用于实时数据流测试。

**核心功能**：
- **连接管理**：模拟连接/断开
- **消息收发**：支持JSON消息的发送和接收
- **自动响应**：根据消息类型自动生成响应（subscribe/pose_request/ping）
- **消息注入**：支持模拟服务器推送消息（`inject_message`）

**自动响应映射**：
```python
"subscribe"      -> "subscription_confirmed"
"pose_request"   -> "pose_data"
"ping"          -> "pong"
```

#### 2.1.3 APITestClient 类

**目的**：高级测试客户端，组合HTTP和WebSocket能力，提供一站式API测试解决方案。

**高级功能**：
- **并发请求测试**：`simulate_concurrent_requests()`
- **WebSocket负载测试**：`simulate_websocket_load()`
- **性能指标收集**：响应时间、吞吐量统计

### 2.2 csi_data.py 功能详解

#### 2.2.1 CSIDataGenerator 类

**目的**：生成逼真的CSI数据，模拟WiFi信号在不同人体活动场景下的特征。

**物理参数模型**：
```python
frequency: float = 5.8e9        # 5.8 GHz WiFi
bandwidth: float = 80e6         # 80 MHz 带宽
num_antennas: int = 4           # 4天线MIMO
num_subcarriers: int = 64       # 64子载波
sample_rate: int = 1000         # 1kHz采样率
```

**场景模式**：

| 场景 | 描述 | 关键特征 |
|------|------|----------|
| `empty_room` | 空房间基线 | 低振幅(0.3±0.05)，高时间稳定性(0.95) |
| `single_person_standing` | 单人站立 | 中等振幅(0.5±0.08)，低移动频率(0.1Hz) |
| `single_person_walking` | 单人行走 | 高振幅(0.6±0.15)，高移动频率(2.0Hz) |
| `single_person_sitting` | 单人就坐 | 低振幅(0.4±0.06)，高稳定性(0.9) |
| `single_person_fallen` | 跌倒状态 | 最低振幅(0.35±0.04)，极高稳定性(0.95) |
| `multi_person_2/3/4` | 多人场景 | 振幅叠加，相位复杂度增加 |

#### 2.2.2 数据增强功能

- **噪声注入**（`add_noise`）：添加高斯噪声模拟环境干扰
- **硬件伪影模拟**（`simulate_hardware_artifacts`）：模拟天线耦合、频率响应、相位漂移

#### 2.2.3 测试场景生成器

| 函数 | 用途 |
|------|------|
| `generate_fall_detection_sequence()` | 生成跌倒检测完整时间序列（站立->行走->跌倒） |
| `generate_multi_person_scenario()` | 生成多人进入场景的渐进式数据 |
| `generate_noisy_environment_data()` | 生成不同噪声级别的测试数据 |
| `generate_hardware_test_data()` | 生成带硬件伪影的测试数据 |

#### 2.2.4 数据验证与特征提取

- `validate_csi_sample()`：验证CSI数据结构完整性
- `extract_features_from_csi()`：提取10维统计特征（振幅均值/方差/范围、相位方差/相干性等）

---

## 3. 具体技术实现

### 3.1 关键数据流

#### 3.1.1 API测试数据流

```
测试用例 -> APITestClient -> MockAPIClient -> _generate_mock_response()
                                    |
                                    v
                              APIResponse (dataclass)
                              - status_code
                              - data (Dict)
                              - headers
                              - response_time_ms
                              - timestamp
```

#### 3.1.2 CSI数据生成流

```
CSIDataGenerator
    |
    ├── _initialize_patterns()  # 预定义场景模式
    |
    ├── generate_empty_room_sample()
    │   └── 基于 empty_room_pattern 生成基线数据
    |
    ├── generate_single_person_sample(activity)
    │   └── 基于 single_person_patterns[activity] 生成
    │   └── 添加移动调制：sin(2π * movement_freq * time)
    │   └── 时间相关性：stability * last_sample + (1-stability) * new
    |
    └── generate_multi_person_sample(n, activities)
        └── 叠加多个人员的CSI贡献
        └── 空间偏移：np.roll() 模拟不同位置
```

### 3.2 核心数据结构

#### 3.2.1 APIResponse (api_client.py:35-42)

```python
@dataclass
class APIResponse:
    status_code: int
    data: Dict[str, Any]
    headers: Dict[str, str]
    response_time_ms: float
    timestamp: datetime
```

#### 3.2.2 CSI Sample (csi_data.py 生成格式)

```python
{
    "timestamp": "2024-01-01T00:00:00",  # ISO格式时间戳
    "router_id": "router_001",
    "amplitude": [[...], [...], [...], [...]],  # (n_antennas, n_subcarriers)
    "phase": [[...], [...], [...], [...]],      # (n_antennas, n_subcarriers)
    "frequency": 5800000000.0,   # 5.8 GHz
    "bandwidth": 80000000.0,     # 80 MHz
    "num_antennas": 4,
    "num_subcarriers": 64,
    "sample_rate": 1000,
    "scenario": "single_person_walking",
    "signal_quality": 0.85,      # 0-1范围
    "activity": "walking"        # 可选
}
```

### 3.3 关键算法实现

#### 3.3.1 速率限制算法（令牌桶）

```python
# api_client.py:102-119
async def _check_rate_limit(self):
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

#### 3.3.2 移动调制算法

```python
# csi_data.py:148-153
movement_freq = pattern["movement_frequency"]
time_factor = timestamp.timestamp()
movement_modulation = 0.1 * np.sin(2 * np.pi * movement_freq * time_factor)
amplitude += movement_modulation
```

#### 3.3.3 时间相关性保持

```python
# csi_data.py:163-167
stability = pattern["temporal_stability"]
last_sample = getattr(self, f'_last_{activity}_sample')
amplitude = stability * last_sample["amplitude"] + (1 - stability) * amplitude
phase = stability * last_sample["phase"] + (1 - stability) * phase
```

---

## 4. 关键代码路径与文件引用

### 4.1 fixtures目录文件

| 文件 | 行数 | 核心类/函数 |
|------|------|-------------|
| `api_client.py` | 661 | MockAPIClient, MockWebSocketClient, APITestClient |
| `csi_data.py` | 487 | CSIDataGenerator, 场景生成函数, 验证函数 |

### 4.2 调用方文件（测试文件）

| 测试文件 | 用途 | 使用的fixtures |
|----------|------|----------------|
| `v1/tests/integration/test_api_endpoints.py` | API端点集成测试 | 内联fixtures（与api_client.py功能重叠） |
| `v1/tests/integration/test_csi_pipeline.py` | CSI处理管道测试 | mock_raw_csi_data fixture |
| `v1/tests/integration/test_websocket_streaming.py` | WebSocket流测试 | MockWebSocket（内联） |
| `v1/tests/performance/test_api_throughput.py` | API性能测试 | MockAPIServer（内联，与api_client.py类似） |
| `v1/tests/e2e/test_healthcare_scenario.py` | 医疗跌倒检测E2E测试 | 生成pose_data fixtures |
| `v1/tests/unit/test_csi_processor.py` | CSI处理器单元测试 | make_csi_data helper |
| `v1/tests/unit/test_csi_extractor.py` | CSI提取器单元测试 | mock_csi_data fixture |

### 4.3 被调用方文件（源代码）

| 源文件 | 职责 | 与fixtures关系 |
|--------|------|----------------|
| `v1/src/hardware/csi_extractor.py` | CSI数据提取 | CSIDataGenerator生成类似结构的数据 |
| `v1/src/core/csi_processor.py` | CSI数据处理 | 处理fixtures生成的测试数据 |
| `v1/src/testing/mock_csi_generator.py` | 开发用CSI生成器 | 与csi_data.py功能互补，用于非测试场景 |

### 4.4 相关mocks文件

| 文件 | 用途 | 与fixtures协作 |
|------|------|----------------|
| `v1/tests/mocks/hardware_mocks.py` | 硬件模拟（路由器、传感器） | 与csi_data.py共同构建完整测试环境 |

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 依赖包 | 用途 | 文件 |
|--------|------|------|
| `aiohttp` | 异步HTTP客户端模拟 | api_client.py |
| `websockets` | WebSocket客户端模拟 | api_client.py |
| `jwt` (PyJWT) | JWT令牌生成/验证 | api_client.py |
| `numpy` | CSI数据矩阵运算 | csi_data.py |
| `random` | 随机数生成 | csi_data.py |

### 5.2 项目内部依赖

```
fixtures/api_client.py
    └── 无内部依赖（纯外部库）

fixtures/csi_data.py
    └── 无内部依赖（纯外部库）

测试文件使用fixtures的方式：
    - 目前fixtures目录**未被直接import**使用
    - 测试文件多采用内联fixtures或从其他模块导入
    - 存在fixtures代码与实际测试代码重复的情况
```

### 5.3 配置交互

fixtures不直接读取配置文件，但通过以下方式与配置关联：

| 配置项 | 默认值 | 相关fixture |
|--------|--------|-------------|
| `frequency` | 5.8e9 | CSIDataGenerator |
| `bandwidth` | 80e6 | CSIDataGenerator |
| `num_antennas` | 4 | CSIDataGenerator |
| `num_subcarriers` | 64 | CSIDataGenerator |
| `sample_rate` | 1000 | CSIDataGenerator |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码重复风险（高）

**问题**：fixtures目录中的代码未被充分利用，测试文件中存在大量重复实现。

**证据**：
- `test_api_endpoints.py` 内联了Mock服务，未使用`api_client.py`
- `test_websocket_streaming.py` 内联了`MockWebSocket`类
- `test_api_throughput.py` 内联了`MockAPIServer`类

**影响**：维护困难，一处修改需要多处同步。

#### 6.1.2 未使用导入风险（中）

**问题**：`api_client.py`第131行导入`random`模块但未使用（代码中引用了random.random()，但模块未导入）。

```python
# api_client.py:131
if random.random() < config["probability"]:  # random未导入
```

#### 6.1.3 硬编码密钥风险（中）

**问题**：JWT签名使用硬编码密钥"secret"。

```python
# api_client.py:195-196
access_token = jwt.encode(payload, "secret", algorithm="HS256")
refresh_token = jwt.encode({"user_id": "test_user"}, "secret", algorithm="HS256")
```

### 6.2 边界情况

#### 6.2.1 CSI数据生成边界

| 边界条件 | 行为 |
|----------|------|
| `num_persons < 2` 或 `> 4` | 抛出ValueError |
| 活动类型不存在 | 抛出ValueError |
| 振幅超出[0,1]范围 | 自动clip到边界 |
| 相位超出[-π,π]范围 | 自动wrap到边界 |

#### 6.2.2 API客户端边界

| 边界条件 | 行为 |
|----------|------|
| 未定义的端点 | 返回404响应 |
| 速率限制触发 | 抛出RateLimitError |
| 模拟错误概率=1.0 | 必定触发错误 |

### 6.3 改进建议

#### 6.3.1 架构改进

1. **统一fixtures使用**
   ```python
   # 建议在所有测试文件中统一使用
   from v1.tests.fixtures.api_client import APITestClient
   from v1.tests.fixtures.csi_data import CSIDataGenerator
   ```

2. **添加conftest.py**
   ```python
   # v1/tests/conftest.py
   import pytest
   from v1.tests.fixtures.api_client import MockAPIClient, MockWebSocketClient
   from v1.tests.fixtures.csi_data import CSIDataGenerator
   
   @pytest.fixture
   def api_client():
       return MockAPIClient()
   
   @pytest.fixture
   def csi_generator():
       return CSIDataGenerator()
   ```

3. **消除代码重复**
   - 将`test_api_throughput.py`中的`MockAPIServer`合并到`api_client.py`
   - 将`test_websocket_streaming.py`中的`MockWebSocket`替换为`api_client.py`中的实现

#### 6.3.2 功能增强

1. **添加更多CSI场景**
   - 多径干扰场景
   - 不同房间布局（开放空间、走廊、多房间）
   - 不同人体体型和姿势

2. **增强API模拟**
   - 支持自定义响应回调
   - 添加请求/响应验证
   - 支持OpenAPI规范验证

3. **添加性能基准**
   ```python
   # 建议添加
   class CSIGenerationBenchmark:
       """CSI数据生成性能基准"""
       def benchmark_generation_speed(self):
           # 确保生成1000个样本 < 1秒
           pass
   ```

#### 6.3.3 安全改进

1. **修复硬编码密钥**
   ```python
   import os
   JWT_SECRET = os.environ.get('TEST_JWT_SECRET', 'test-secret-' + os.urandom(16).hex())
   ```

2. **添加导入修复**
   ```python
   import random  # 添加到api_client.py顶部
   ```

### 6.4 测试覆盖建议

| 模块 | 当前状态 | 建议 |
|------|----------|------|
| `api_client.py` | 无直接测试 | 添加单元测试验证Mock行为 |
| `csi_data.py` | 无直接测试 | 添加验证和生成测试 |
| fixtures集成 | 未使用 | 重构测试文件使用统一fixtures |

---

## 7. 总结

`v1/tests/fixtures`目录提供了功能完善的测试基础设施，包括：

1. **api_client.py**：661行代码，提供完整的API/WebSocket模拟客户端
2. **csi_data.py**：487行代码，提供物理精确的CSI数据生成器

然而，当前存在**代码重复**和**利用率低**的问题，建议通过添加`conftest.py`和重构测试文件来统一使用fixtures，提高代码可维护性。

---

*文档生成时间：2026-04-05*  
*研究范围：v1/tests/fixtures/*  
*关联文件：v1/tests/**/*.py, v1/src/**/*.py*
