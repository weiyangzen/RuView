# v1/tests/fixtures 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/tests/fixtures`  
**研究对象**: `api_client.py`, `csi_data.py`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/fixtures` 是 WiFi-DensePose 项目的测试基础设施核心目录，专门提供**可复用的测试夹具（Test Fixtures）**。该目录位于测试体系的底层支撑层，为上层各类测试（单元测试、集成测试、性能测试、E2E测试）提供标准化的测试数据和模拟客户端。

### 1.2 核心职责

| 职责维度 | 说明 |
|---------|------|
| **API测试支持** | 提供 Mock API Client 和 WebSocket Client，支持 HTTP/WS 双协议测试 |
| **CSI数据生成** | 生成逼真的信道状态信息（CSI）测试数据，模拟不同人体活动场景 |
| **测试场景模拟** | 支持空房间、单人活动、多人交互等复杂场景的数据生成 |
| **硬件行为模拟** | 模拟路由器硬件的CSI数据流、信号质量变化、硬件伪影等 |

### 1.3 在项目架构中的位置

```
v1/tests/
├── fixtures/          <-- 本目录：测试夹具基础设施
│   ├── api_client.py  # HTTP/WebSocket 模拟客户端
│   └── csi_data.py    # CSI 测试数据生成器
├── unit/              # 单元测试（依赖 fixtures）
├── integration/       # 集成测试（依赖 fixtures）
├── e2e/               # 端到端测试
├── performance/       # 性能测试
└── mocks/             # 硬件模拟（与 fixtures 配合使用）
```

---

## 2. 功能点目的

### 2.1 api_client.py 功能目的

该模块提供**完整的API测试客户端栈**，设计目标是让测试代码能够脱离真实服务端运行，实现真正的单元测试隔离。

#### 2.1.1 MockAPIClient - HTTP API 模拟客户端

**核心功能**:
- 模拟完整的 HTTP 请求生命周期（GET/POST/PUT/DELETE）
- JWT 认证流程模拟（登录、Token刷新、认证状态检查）
- 速率限制模拟（可配置的请求频率限制）
- 网络延迟模拟（支持按端点配置延迟）
- 错误场景模拟（超时、连接错误、服务端错误）
- 请求历史追踪（用于测试断言）

**预置端点响应**:
| 端点 | 方法 | 响应内容 |
|------|------|---------|
| `/health` | GET | 健康状态、时间戳、版本 |
| `/auth/login` | POST | JWT access/refresh token |
| `/auth/refresh` | POST | 新 access token |
| `/pose/detect` | POST | 人体姿态检测结果 |
| `/config` | GET | 模型和处理配置 |

#### 2.1.2 MockWebSocketClient - WebSocket 模拟客户端

**核心功能**:
- WebSocket 连接生命周期模拟
- 消息收发模拟（支持自动响应）
- 消息历史追踪
- 服务端消息注入（模拟服务端推送）

**自动响应类型**:
- `subscribe` → `subscription_confirmed`
- `pose_request` → `pose_data`（含17个关键点）
- `ping` → `pong`

#### 2.1.3 APITestClient - 高级测试客户端

**组合功能**:
- 同时管理 HTTP + WebSocket 连接
- 并发请求模拟（支持指定并发数）
- WebSocket 负载测试（多连接、持续消息）
- 性能指标收集（响应时间、消息吞吐量）

### 2.2 csi_data.py 功能目的

该模块是**CSI测试数据的核心生成引擎**，基于物理模型生成逼真的WiFi信道状态信息数据。

#### 2.2.1 CSIDataGenerator - CSI数据生成器

**物理参数模型**:
```python
frequency: float = 5.8e9      # 5.8 GHz 载波频率
bandwidth: float = 80e6       # 80 MHz 带宽
num_antennas: int = 4         # 4天线MIMO
num_subcarriers: int = 64     # 64子载波OFDM
sample_rate: int = 1000       # 1kHz采样率
```

**场景模式**:

| 场景 | 描述 | 应用场景 |
|------|------|---------|
| `empty_room` | 空房间基线模式 | 环境噪声校准 |
| `single_person_standing` | 单人站立 | 静态人体检测测试 |
| `single_person_walking` | 单人行走 | 动态追踪测试 |
| `single_person_sitting` | 单人就坐 | 姿态分类测试 |
| `single_person_fallen` | 单人跌倒 | 跌倒检测测试 |
| `multi_person_2/3/4` | 多人场景 | 多人追踪测试 |

**信号特征模型**:
- **幅度特征**: 基于活动类型的均值/标准差（standing: 0.5±0.08, walking: 0.6±0.15）
- **相位特征**: 活动相关的相位方差（walking相位变化更大）
- **时间稳定性**: 不同活动的时间相关系数（sitting: 0.9, walking: 0.6）
- **运动调制**: 正弦波模拟人体运动引起的CSI波动

#### 2.2.2 数据增强功能

| 功能 | 描述 |
|------|------|
| `add_noise()` | 添加高斯噪声，可调节噪声级别 |
| `simulate_hardware_artifacts()` | 模拟天线耦合、频率响应、相位漂移 |
| `generate_time_series()` | 生成连续时间序列数据 |

#### 2.2.3 便利函数

- `generate_fall_detection_sequence()` - 跌倒检测完整时序（站立→行走→跌倒→躺卧）
- `generate_multi_person_scenario()` - 多人进入场景时序
- `generate_noisy_environment_data()` - 不同噪声级别测试数据
- `generate_hardware_test_data()` - 硬件伪影测试数据

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 API请求处理流程（MockAPIClient）

```python
async def _make_request(method, endpoint, **kwargs) -> APIResponse:
    1. 检查速率限制 (_check_rate_limit)
    2. 模拟网络延迟 (_simulate_network_delay)
    3. 检查错误模拟 (_check_error_simulation)
    4. 记录请求历史
    5. 生成模拟响应 (_generate_mock_response)
    6. 计算响应时间
    7. 返回 APIResponse 对象
```

**响应生成逻辑**:
```python
# 以 /pose/detect 为例
{
    "status_code": 200,
    "data": {
        "persons": [{
            "person_id": "person_1",
            "confidence": 0.85,
            "bounding_box": {"x": 100, "y": 150, "width": 80, "height": 180},
            "keypoints": [[x, y, 0.9] for x, y in zip(range(17), range(17))],  # 17个COCO关键点
            "activity": "standing"
        }],
        "processing_time_ms": 45.2,
        "model_version": "v1.0",
        "timestamp": datetime.utcnow().isoformat()
    }
}
```

#### 3.1.2 CSI数据生成流程（CSIDataGenerator）

**单人活动数据生成**:
```python
def generate_single_person_sample(activity: str, timestamp: datetime) -> Dict:
    1. 获取活动模式参数 (amplitude_mean, amplitude_std, phase_variance, temporal_stability)
    2. 生成基础幅度矩阵 (正态分布)
    3. 添加运动调制 (基于movement_frequency的正弦波)
    4. 生成相位矩阵 (均匀分布 + 活动相关方差)
    5. 应用时间相关性 (与上一帧混合，基于temporal_stability)
    6. 返回结构化CSI样本
```

**多人数据生成**:
```python
def generate_multi_person_sample(num_persons: int, activities: List[str]) -> Dict:
    1. 以空房间模式为基线
    2. 为每个人叠加个人贡献（带空间偏移）
    3. 应用多人复杂度乘数 (amplitude_multiplier, phase_complexity)
    4. 归一化和裁剪
```

### 3.2 数据结构

#### 3.2.1 APIResponse（API响应包装器）

```python
@dataclass
class APIResponse:
    status_code: int           # HTTP状态码
    data: Dict[str, Any]       # 响应体数据
    headers: Dict[str, str]    # 响应头
    response_time_ms: float    # 响应时间（毫秒）
    timestamp: datetime        # 时间戳
```

#### 3.2.2 CSI样本数据结构

```python
{
    "timestamp": "2026-04-05T05:43:11.087105",  # ISO格式时间戳
    "router_id": "router_001",                  # 路由器标识
    "amplitude": [[0.5, 0.6, ...], ...],        # (n_antennas, n_subcarriers) 幅度矩阵
    "phase": [[0.1, -0.5, ...], ...],           # (n_antennas, n_subcarriers) 相位矩阵（弧度）
    "frequency": 5800000000.0,                  # 载波频率（Hz）
    "bandwidth": 80000000.0,                    # 带宽（Hz）
    "num_antennas": 4,
    "num_subcarriers": 64,
    "sample_rate": 1000,
    "scenario": "single_person_walking",        # 场景标识
    "signal_quality": 0.85,                     # 信号质量（0-1）
    "activity": "walking"                       # 活动类型（可选）
}
```

#### 3.2.3 活动模式配置

```python
single_person_patterns = {
    "standing": {
        "amplitude_mean": 0.5,
        "amplitude_std": 0.08,
        "phase_variance": 0.2,
        "temporal_stability": 0.85,    # 高稳定性
        "movement_frequency": 0.1      # 低频微动
    },
    "walking": {
        "amplitude_mean": 0.6,
        "amplitude_std": 0.15,
        "phase_variance": 0.4,         # 高相位变化
        "temporal_stability": 0.6,     # 低稳定性
        "movement_frequency": 2.0      # 高频运动
    },
    "fallen": {
        "amplitude_mean": 0.35,
        "amplitude_std": 0.04,
        "phase_variance": 0.08,        # 极低变化
        "temporal_stability": 0.95,    # 接近静态
        "movement_frequency": 0.02     # 几乎无运动
    }
}
```

### 3.3 协议与接口

#### 3.3.1 MockAPIClient 公共接口

```python
# 连接管理
async def connect() -> None
async def disconnect() -> None

# HTTP 方法
async def get(endpoint: str, **kwargs) -> APIResponse
async def post(endpoint: str, **kwargs) -> APIResponse
async def put(endpoint: str, **kwargs) -> APIResponse
async def delete(endpoint: str, **kwargs) -> APIResponse

# 认证
async def login(username: str, password: str) -> bool
async def refresh_auth_token() -> bool
def is_authenticated() -> bool

# 测试配置
def set_response_delay(endpoint: str, delay_ms: float)
def simulate_error(endpoint: str, error_type: str, probability: float)
def enable_rate_limiting(requests_per_minute: int)

# 历史追踪
def get_request_history() -> List[Dict]
def clear_request_history()
```

#### 3.3.2 MockWebSocketClient 公共接口

```python
# 连接管理
async def connect() -> bool
async def disconnect()

# 消息处理
async def send_message(message: Dict[str, Any]) -> bool
async def receive_message(timeout: float = 1.0) -> Optional[Dict]

# 测试配置
def set_auto_respond(enabled: bool, delay_ms: float = 10)
def inject_message(message: Dict[str, Any])  # 模拟服务端推送

# 历史追踪
def get_sent_messages() -> List[Dict]
def get_received_messages() -> List[Dict]
```

#### 3.3.3 CSIDataGenerator 公共接口

```python
# 场景生成
def generate_empty_room_sample(timestamp=None) -> Dict
def generate_single_person_sample(activity: str, timestamp=None) -> Dict
def generate_multi_person_sample(num_persons: int, activities=None, timestamp=None) -> Dict

# 时序生成
def generate_time_series(duration_seconds: int, scenario: str, **kwargs) -> List[Dict]

# 数据增强
def add_noise(sample: Dict, noise_level: float = None) -> Dict
def simulate_hardware_artifacts(sample: Dict) -> Dict
```

---

## 4. 关键代码路径与文件引用

### 4.1 fixtures 内部依赖

```
api_client.py
    ├── 依赖: aiohttp (真实HTTP客户端基类)
    ├── 依赖: websockets (WebSocket支持)
    ├── 依赖: jwt (JWT Token生成)
    └── 依赖: numpy (测试数据生成中的随机数)

csi_data.py
    └── 依赖: numpy (核心矩阵运算)
```

### 4.2 被调用方（测试文件引用）

通过 grep 分析，fixtures 目录的模块**未被直接 import**，而是通过以下路径间接使用：

#### 4.2.1 通过 src.testing 模块使用

```
v1/src/testing/mock_csi_generator.py
    └── 功能与 csi_data.py 类似，但更专注于开发环境

v1/src/testing/mock_pose_generator.py
    └── 生成姿态数据，与 CSI 数据配合使用
```

#### 4.2.2 通过 tests/mocks/ 使用

```
v1/tests/mocks/hardware_mocks.py
    ├── MockWiFiRouter - 模拟路由器硬件
    ├── MockRouterNetwork - 模拟多路由器网络
    └── MockSensorArray - 模拟环境传感器
```

**hardware_mocks.py 与 fixtures 的关系**:
- `hardware_mocks.py` 的 `_generate_csi_sample()` 方法生成的CSI数据结构
- 与 `csi_data.py` 生成的数据结构**完全兼容**
- 两者都遵循 `v1/src/hardware/csi_extractor.py` 中定义的 `CSIData` dataclass 规范

### 4.3 核心实现文件引用

| fixtures 功能 | 对应生产代码 | 说明 |
|--------------|-------------|------|
| MockAPIClient 的 pose/detect 响应 | `v1/src/api/routers/pose.py` | API端点定义 |
| MockAPIClient 的 auth 响应 | `v1/src/api/middleware/auth.py` | 认证中间件 |
| CSI 数据结构 | `v1/src/hardware/csi_extractor.py` | CSIData dataclass |
| CSI 处理流程 | `v1/src/core/csi_processor.py` | CSI处理管道 |
| 姿态估计结果格式 | `v1/src/services/pose_service.py` | 姿态服务输出格式 |

### 4.4 测试文件使用模式

#### 4.4.1 集成测试中的使用（test_csi_pipeline.py）

```python
# 测试使用本地 fixture 生成 mock 数据
@pytest.fixture
def mock_raw_csi_data(self):
    batch_size = 10
    antennas = 3
    subcarriers = 56
    time_samples = 100
    
    # 生成复数CSI数据
    real_part = np.random.randn(batch_size, antennas, subcarriers, time_samples)
    imag_part = np.random.randn(batch_size, antennas, subcarriers, time_samples)
    
    return {
        'csi_data': real_part + 1j * imag_part,
        'timestamps': np.linspace(0, 1, time_samples),
        'metadata': {...}
    }
```

#### 4.4.2 单元测试中的使用（test_csi_processor.py）

```python
# 使用本地 helper 函数生成测试数据
def make_csi_data(amplitude=None, phase=None, n_ant=3, n_sub=56):
    if amplitude is None:
        amplitude = np.random.uniform(0.1, 2.0, (n_ant, n_sub))
    if phase is None:
        phase = np.random.uniform(-np.pi, np.pi, (n_ant, n_sub))
    return CSIData(...)
```

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 依赖包 | 用途 | 版本要求 |
|--------|------|---------|
| `aiohttp` | 异步HTTP客户端基类 | >=3.8.0 |
| `websockets` | WebSocket协议支持 | >=10.0 |
| `PyJWT` | JWT Token生成与验证 | >=2.0.0 |
| `numpy` | 数值计算与矩阵运算 | >=1.20.0 |

### 5.2 与生产代码的契约

#### 5.2.1 CSI 数据契约

fixtures 生成的CSI数据必须与生产代码的 `CSIData` dataclass 兼容：

```python
# v1/src/hardware/csi_extractor.py
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray       # shape: (num_antennas, num_subcarriers)
    phase: np.ndarray           # shape: (num_antennas, num_subcarriers)
    frequency: float            # Hz
    bandwidth: float            # Hz
    num_subcarriers: int
    num_antennas: int
    snr: float                  # dB
    metadata: Dict[str, Any]
```

#### 5.2.2 API 响应契约

fixtures 的API响应与 FastAPI 路由定义保持一致：

```python
# v1/src/api/routers/pose.py 中的响应模型
class PoseEstimationResponse(BaseModel):
    timestamp: datetime
    frame_id: str
    persons: List[PersonPose]
    zone_summary: Dict[str, int]
    processing_time_ms: float
    metadata: Dict[str, Any]
```

### 5.3 与测试框架的集成

```python
# pytest fixture 使用示例（假设从 fixtures 导入）
import pytest
from tests.fixtures.csi_data import CSIDataGenerator

@pytest.fixture
def csi_generator():
    return CSIDataGenerator(
        frequency=5.8e9,
        bandwidth=80e6,
        num_antennas=4,
        num_subcarriers=64
    )

@pytest.fixture
def walking_csi_sample(csi_generator):
    return csi_generator.generate_single_person_sample("walking")
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| `random` 模块使用 | **高** | `api_client.py` 第131行使用 `random.random()` 但未导入 `random` 模块，会导致运行时错误 |
| 硬编码密钥 | 中 | JWT Token 使用硬编码密钥 `"secret"`，存在安全风险 |
| 无真实网络I/O | 低 | Mock客户端完全不进行真实网络请求，可能遗漏网络相关bug |

**具体代码问题**:
```python
# api_client.py 第127-139行
async def _check_error_simulation(self, endpoint: str):
    if endpoint in self.error_simulation:
        config = self.error_simulation[endpoint]
        if random.random() < config["probability"]:  # <-- NameError: random 未定义
            error_type = config["type"]
            ...
```

#### 6.1.2 数据保真度风险

| 风险点 | 说明 |
|--------|------|
| 简化物理模型 | CSI生成使用简化的高斯模型，与真实WiFi信道特性存在差距 |
| 无多径效应 | 未模拟真实环境中的多径传播效应 |
| 静态参数 | 天线耦合、频率响应等参数固定，不支持动态变化 |

### 6.2 边界情况

#### 6.2.1 API Client 边界

```python
# 速率限制边界
rate_limit_config = {
    "enabled": False,
    "requests_per_minute": 60,  # 硬编码上限
    "current_count": 0,
    "window_start": time.time()
}

# 时间窗口重置逻辑（60秒固定窗口，非滑动窗口）
if current_time - self.rate_limit_config["window_start"] > 60:
    self.rate_limit_config["current_count"] = 0
```

**边界问题**: 固定窗口可能导致窗口边界处的突发流量。

#### 6.2.2 CSI Generator 边界

```python
# 多人场景限制
if num_persons < 2 or num_persons > 4:
    raise ValueError("Number of persons must be between 2 and 4")

# 活动类型限制
if activity not in self.single_person_patterns:
    raise ValueError(f"Unknown activity: {activity}")
```

**边界问题**: 不支持超过4人的场景，活动类型扩展需要修改源码。

### 6.3 改进建议

#### 6.3.1 立即修复

1. **修复未导入模块错误**:
```python
# api_client.py 头部添加
import random
```

2. **JWT密钥外部化**:
```python
# 从环境变量读取
import os
JWT_SECRET = os.environ.get("TEST_JWT_SECRET", "test-secret-do-not-use-in-production")
```

#### 6.3.2 功能增强

| 优先级 | 建议 | 预期收益 |
|--------|------|---------|
| 高 | 添加基于真实CSI数据的统计模型 | 提高测试数据保真度 |
| 中 | 支持自定义活动模式配置 | 提高测试灵活性 |
| 中 | 添加WebSocket重连模拟 | 增强异常场景覆盖 |
| 低 | 添加gRPC协议支持 | 支持未来协议扩展 |

#### 6.3.3 架构改进

```python
# 建议：抽象基类便于扩展
from abc import ABC, abstractmethod

class BaseCSIProvider(ABC):
    @abstractmethod
    def generate_sample(self, scenario: str) -> Dict:
        pass

class SyntheticCSIProvider(BaseCSIProvider):
    """当前实现"""
    pass

class RecordedCSIProvider(BaseCSIProvider):
    """基于真实录制数据"""
    pass
```

#### 6.3.4 文档改进

1. 添加 fixtures 使用示例到 `v1/tests/README.md`
2. 添加 CSI 数据格式规范文档
3. 添加 MockAPIClient 配置参数说明

### 6.4 测试覆盖率建议

当前 fixtures 代码**缺乏自测**，建议添加：

```python
# tests/unit/test_fixtures_api_client.py
def test_mock_api_client_rate_limiting():
    client = MockAPIClient()
    client.enable_rate_limiting(requests_per_minute=2)
    
    # 前2次应成功
    assert client.get("/health").status_code == 200
    assert client.get("/health").status_code == 200
    
    # 第3次应触发RateLimitError
    with pytest.raises(RateLimitError):
        client.get("/health")

# tests/unit/test_fixtures_csi_data.py
def test_csi_generator_temporal_stability():
    gen = CSIDataGenerator()
    
    # 生成连续两帧
    sample1 = gen.generate_single_person_sample("standing")
    sample2 = gen.generate_single_person_sample("standing")
    
    # 验证时间相关性（幅度变化应在合理范围内）
    amp1 = np.array(sample1["amplitude"])
    amp2 = np.array(sample2["amplitude"])
    diff = np.abs(amp1 - amp2).mean()
    
    assert diff < 0.2  # 基于temporal_stability=0.85的预期
```

---

## 7. 总结

`v1/tests/fixtures` 是 WiFi-DensePose 项目测试基础设施的核心组成部分，提供了：

1. **完整的API测试客户端栈**（HTTP + WebSocket）
2. **物理模型驱动的CSI数据生成器**
3. **多场景测试数据支持**（单人/多人/跌倒检测等）

**关键发现**:
- 代码存在 `random` 模块未导入的明显bug
- 与生产代码的数据契约保持一致
- 当前未被发现测试代码直接引用，可能通过其他路径使用

**建议优先级**:
1. 立即修复 `random` 导入错误
2. 添加 fixtures 自测
3. 考虑基于真实CSI数据改进生成模型

---

*文档结束*
