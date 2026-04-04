# v1/tests/fixtures 深度研究文档

**研究范围**: `v1/tests/fixtures/` 目录及其上下文依赖  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/fixtures/` 是 WiFi-DensePose 项目 v1 版本的测试基础设施核心组件，提供**可复用的测试数据生成器和 Mock 客户端**，用于支持单元测试、集成测试和端到端测试。

### 1.2 核心职责

| 职责维度 | 说明 |
|---------|------|
| **测试数据生成** | 生成符合真实 CSI (Channel State Information) 数据格式的测试样本 |
| **Mock 客户端** | 提供 HTTP/WebSocket API 的 Mock 实现，支持离线测试 |
| **场景模拟** | 模拟多种物理场景（单人/多人/跌倒检测/噪声环境） |
| **硬件模拟** | 模拟 ESP32 和 Router 硬件的 CSI 数据输出 |

### 1.3 调用关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                        Test Files                                │
├─────────────────┬─────────────────┬─────────────────────────────┤
│  Unit Tests     │ Integration     │  E2E Tests                  │
│  (test_*.py)    │ Tests           │  (test_healthcare_*)        │
│                 │ (test_*_pipeline.py)                          │
└────────┬────────┴────────┬────────┴──────────────┬──────────────┘
         │                 │                       │
         ▼                 ▼                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    v1/tests/fixtures/                            │
├──────────────────────────────┬──────────────────────────────────┤
│     api_client.py            │         csi_data.py              │
│  ┌────────────────────┐      │  ┌──────────────────────────┐    │
│  │ MockAPIClient      │      │  │ CSIDataGenerator         │    │
│  │ MockWebSocketClient│      │  │ - generate_empty_room    │    │
│  │ APITestClient      │      │  │ - generate_single_person │    │
│  └────────────────────┘      │  │ - generate_multi_person  │    │
│                              │  │ - generate_time_series   │    │
└──────────────┬───────────────┴──────────────┬───────────────────┘
               │                              │
               ▼                              ▼
┌──────────────────────────┐    ┌──────────────────────────────┐
│   v1/tests/mocks/        │    │   v1/src/hardware/           │
│   hardware_mocks.py      │    │   csi_extractor.py           │
│                          │    │                              │
│   - MockWiFiRouter       │◄───┤   - CSIData (dataclass)      │
│   - MockRouterNetwork    │    │   - ESP32CSIParser           │
│   - MockSensorArray      │    │   - RouterCSIParser          │
└──────────────────────────┘    └──────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 api_client.py - API 测试客户端

#### 目的
提供完整的 HTTP/WebSocket API Mock 实现，使测试能够在**不依赖真实后端服务**的情况下验证 API 客户端逻辑。

#### 核心功能点

| 类名 | 功能目的 | 使用场景 |
|------|---------|---------|
| `MockAPIClient` | 模拟 HTTP API 调用，支持延迟/错误/限流模拟 | 单元测试 API 调用逻辑 |
| `MockWebSocketClient` | 模拟 WebSocket 连接和消息收发 | 测试实时数据流 |
| `APITestClient` | 组合 HTTP + WebSocket 的高阶测试客户端 | 集成测试、性能测试 |

#### 支持的 Mock 端点

```python
# MockAPIClient 内置端点
GET  /health           → 返回服务健康状态
POST /auth/login       → 返回 JWT Token (PyJWT 生成)
POST /auth/refresh     → 刷新 Access Token
POST /pose/detect      → 返回姿态检测结果
GET  /config           → 返回模型配置
```

### 2.2 csi_data.py - CSI 测试数据生成器

#### 目的
生成**物理上合理**的 CSI 数据样本，用于测试姿态估计算法对不同类型输入的处理能力。

#### 核心功能点

| 功能 | 目的 | 技术特点 |
|------|------|---------|
| `CSIDataGenerator` | 生成符合物理规律的 CSI 数据 | 基于真实 WiFi 信号传播模型 |
| 单人场景生成 | 模拟不同活动状态 | standing/walking/sitting/fallen |
| 多人场景生成 | 模拟多目标干扰 | 2-4人，支持活动组合 |
| 时序生成 | 生成连续时间序列 | 支持 1000Hz 采样率 |
| 噪声注入 | 测试算法鲁棒性 | 可控 SNR 级别 |
| 硬件伪影模拟 | 测试硬件补偿算法 | 天线耦合、相位漂移 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 API 响应结构 (api_client.py)

```python
@dataclass
class APIResponse:
    """API 响应包装器"""
    status_code: int
    data: Dict[str, Any]
    headers: Dict[str, str]
    response_time_ms: float      # 性能测试关键指标
    timestamp: datetime
```

#### 3.1.2 CSI 数据结构 (csi_data.py)

```python
# 生成的 CSI 样本字典结构
{
    "timestamp": "2026-04-05T05:38:00.000000",  # ISO 8601
    "router_id": "router_001",
    "amplitude": [[0.5, 0.6, ...], ...],        # (n_antennas, n_subcarriers)
    "phase": [[0.1, -0.5, ...], ...],           # 弧度值，范围 [-π, π]
    "frequency": 5800000000.0,                   # 5.8 GHz (Hz)
    "bandwidth": 80000000.0,                     # 80 MHz (Hz)
    "num_antennas": 4,
    "num_subcarriers": 64,
    "sample_rate": 1000,                         # Hz
    "scenario": "single_person_walking",
    "signal_quality": 0.85                       # 0-1 范围
}
```

### 3.2 关键流程实现

#### 3.2.1 速率限制模拟流程 (MockAPIClient)

```python
async def _check_rate_limit(self):
    """滑动窗口速率限制实现"""
    if not self.rate_limit_config["enabled"]:
        return
    
    current_time = time.time()
    window_duration = 60  # 1分钟窗口
    
    # 窗口重置检查
    if current_time - self.rate_limit_config["window_start"] > window_duration:
        self.rate_limit_config["current_count"] = 0
        self.rate_limit_config["window_start"] = current_time
    
    # 限流检查
    if self.rate_limit_config["current_count"] >= self.rate_limit_config["requests_per_minute"]:
        raise RateLimitError("Rate limit exceeded")
    
    self.rate_limit_config["current_count"] += 1
```

#### 3.2.2 CSI 数据生成流程 (CSIDataGenerator)

```python
def generate_single_person_sample(self, activity: str = "standing"):
    """单人 CSI 生成流程"""
    
    # 1. 获取活动模式参数
    pattern = self.single_person_patterns[activity]
    # {
    #     "amplitude_mean": 0.5,
    #     "amplitude_std": 0.08,
    #     "phase_variance": 0.2,
    #     "temporal_stability": 0.85,
    #     "movement_frequency": 0.1  # Hz
    # }
    
    # 2. 生成基础幅度矩阵
    amplitude = np.random.normal(
        pattern["amplitude_mean"],
        pattern["amplitude_std"],
        (self.num_antennas, self.num_subcarriers)
    )
    
    # 3. 添加运动调制 (模拟人体运动对信号的影响)
    movement_freq = pattern["movement_frequency"]
    time_factor = timestamp.timestamp()
    movement_modulation = 0.1 * np.sin(2 * np.pi * movement_freq * time_factor)
    amplitude += movement_modulation
    
    # 4. 时序稳定性处理 (模拟信号的时间相关性)
    if hasattr(self, f'_last_{activity}_sample'):
        stability = pattern["temporal_stability"]
        last_sample = getattr(self, f'_last_{activity}_sample')
        amplitude = stability * last_sample["amplitude"] + (1 - stability) * amplitude
    
    # 5. 生成相位矩阵
    phase_base = np.random.uniform(-np.pi, np.pi, (self.num_antennas, self.num_subcarriers))
    phase_noise = np.random.normal(0, pattern["phase_variance"], ...)
    phase = phase_base + phase_noise
    phase = np.mod(phase + np.pi, 2 * np.pi) - np.pi  # 归一化到 [-π, π]
```

#### 3.2.3 多人场景信号叠加

```python
def generate_multi_person_sample(self, num_persons: int = 2):
    """多人 CSI 生成 - 信号叠加模型"""
    
    # 1. 空房间基线
    amplitude = np.random.normal(
        self.empty_room_pattern["amplitude_mean"],
        self.empty_room_pattern["amplitude_std"],
        (self.num_antennas, self.num_subcarriers)
    )
    
    # 2. 叠加每个人的信号贡献
    for i, activity in enumerate(activities):
        person_pattern = self.single_person_patterns[activity]
        
        # 生成个人信号 (幅度降低 30%，模拟多路径衰减)
        person_amplitude = np.random.normal(
            person_pattern["amplitude_mean"] * 0.7,
            person_pattern["amplitude_std"],
            (self.num_antennas, self.num_subcarriers)
        )
        
        # 空间偏移 (模拟不同位置)
        spatial_offset = i * self.num_subcarriers // num_persons
        person_amplitude = np.roll(person_amplitude, spatial_offset, axis=1)
        
        amplitude += person_amplitude
    
    # 3. 应用多人复杂度乘数
    pattern = self.multi_person_patterns[num_persons]
    amplitude *= pattern["amplitude_multiplier"]      # 1.4x for 2 persons
    phase *= pattern["phase_complexity"]              # 1.6x for 2 persons
```

### 3.3 协议与格式

#### 3.3.1 JWT Token 生成 (用于 Mock 认证)

```python
# api_client.py: MockAPIClient.login()
payload = {
    "user_id": "test_user",
    "exp": datetime.utcnow() + timedelta(hours=1)
}
access_token = jwt.encode(payload, "secret", algorithm="HS256")
```

#### 3.3.2 WebSocket 消息协议

```python
# MockWebSocketClient 自动响应映射
{
    "subscribe": {
        "type": "subscription_confirmed",
        "channel": <request.channel>,
        "timestamp": <iso_timestamp>
    },
    "pose_request": {
        "type": "pose_data",
        "data": {
            "persons": [...],
            "timestamp": <iso_timestamp>
        },
        "request_id": <request.request_id>
    },
    "ping": {
        "type": "pong",
        "timestamp": <iso_timestamp>
    }
}
```

### 3.4 测试工具函数

#### 3.4.1 跌倒检测序列生成

```python
def generate_fall_detection_sequence() -> List[Dict[str, Any]]:
    """生成跌倒检测测试序列"""
    generator = CSIDataGenerator()
    sequence = []
    
    # 正常站立 (5秒)
    sequence.extend(generator.generate_time_series(5, "single_person_standing"))
    
    # 行走 (3秒)
    sequence.extend(generator.generate_time_series(3, "single_person_walking"))
    
    # 跌倒事件 (1秒过渡)
    sequence.extend(generator.generate_time_series(1, "single_person_fallen"))
    
    # 倒地状态 (3秒)
    sequence.extend(generator.generate_time_series(3, "single_person_fallen"))
    
    return sequence  # 共 12000 个样本 (12秒 × 1000Hz)
```

#### 3.4.2 CSI 数据验证

```python
def validate_csi_sample(sample: Dict[str, Any]) -> bool:
    """验证 CSI 样本结构和数值范围"""
    required_fields = [
        "timestamp", "router_id", "amplitude", "phase",
        "frequency", "bandwidth", "num_antennas", "num_subcarriers"
    ]
    
    # 字段存在性检查
    for field in required_fields:
        if field not in sample:
            return False
    
    # 形状检查
    amplitude = np.array(sample["amplitude"])
    phase = np.array(sample["phase"])
    expected_shape = (sample["num_antennas"], sample["num_subcarriers"])
    
    if amplitude.shape != expected_shape or phase.shape != expected_shape:
        return False
    
    # 数值范围检查
    if not (0 <= amplitude.min() and amplitude.max() <= 1):
        return False
    if not (-np.pi <= phase.min() and phase.max() <= np.pi):
        return False
    
    return True
```

---

## 4. 关键代码路径与文件引用

### 4.1  Fixtures 内部依赖

```
v1/tests/fixtures/
├── api_client.py (23KB)
│   ├── 类: MockAPIClient (行 45-333)
│   ├── 类: MockWebSocketClient (行 335-460)
│   ├── 类: APITestClient (行 463-623)
│   └── 工具函数: generate_test_csi_data, create_test_user_credentials (行 627-661)
│
└── csi_data.py (18KB)
    ├── 类: CSIDataGenerator (行 14-354)
    ├── 函数: generate_fall_detection_sequence (行 358-376)
    ├── 函数: generate_multi_person_scenario (行 379-399)
    ├── 函数: generate_noisy_environment_data (行 402-418)
    ├── 函数: generate_hardware_test_data (行 421-434)
    ├── 函数: validate_csi_sample (行 438-466)
    └── 函数: extract_features_from_csi (行 469-487)
```

### 4.2 上游调用方 (谁使用 Fixtures)

| 调用方 | 文件路径 | 使用方式 |
|--------|---------|---------|
| 单元测试 | `v1/tests/unit/test_csi_*.py` | 直接导入 `CSIDataGenerator` 生成测试数据 |
| 集成测试 | `v1/tests/integration/test_*_pipeline.py` | 使用 `MockAPIClient` 测试 API 端点 |
| E2E 测试 | `v1/tests/e2e/test_healthcare_scenario.py` | 使用 `APITestClient` 进行端到端测试 |
| Mock 层 | `v1/tests/mocks/hardware_mocks.py` | 使用 CSI 数据结构生成模拟硬件数据 |

### 4.3 下游依赖 (Fixtures 依赖谁)

| 依赖项 | 文件路径 | 用途 |
|--------|---------|------|
| CSI 数据定义 | `v1/src/hardware/csi_extractor.py` | `CSIData` dataclass |
| NumPy | 外部依赖 | 矩阵运算 |
| PyJWT | 外部依赖 | JWT Token 生成 |
| aiohttp | 外部依赖 | HTTP 客户端基类 |
| websockets | 外部依赖 | WebSocket 客户端 |

### 4.4 关键代码引用

#### 4.4.1 Fixtures 被引用点

```python
# v1/tests/integration/test_csi_pipeline.py
# 行 79-100: 使用 mock_raw_csi_data fixture 生成测试数据
@pytest.fixture
def mock_raw_csi_data(self):
    """Generate mock raw CSI data"""
    batch_size = 10
    antennas = 3
    subcarriers = 56
    time_samples = 100
    
    real_part = np.random.randn(batch_size, antennas, subcarriers, time_samples)
    imag_part = np.random.randn(batch_size, antennas, subcarriers, time_samples)
    
    return {
        'csi_data': real_part + 1j * imag_part,
        'timestamps': np.linspace(0, 1, time_samples),
        'metadata': {...}
    }

# v1/tests/unit/test_csi_standalone.py
# 行 72-84: 使用 CSIData 结构
@pytest.fixture
def sample_csi_data(self):
    """Sample CSI data for testing."""
    return CSIData(
        timestamp=datetime.now(timezone.utc),
        amplitude=np.random.rand(3, 56),
        phase=np.random.rand(3, 56),
        frequency=2.4e9,
        bandwidth=20e6,
        num_subcarriers=56,
        num_antennas=3,
        snr=15.5,
        metadata={'source': 'esp32', 'channel': 6}
    )
```

#### 4.4.2 Fixtures 引用实现代码

```python
# v1/tests/fixtures/api_client.py
# 行 627-640: generate_test_csi_data 函数
# 直接引用 CSI 数据格式定义
def generate_test_csi_data() -> Dict[str, Any]:
    """Generate test CSI data for API testing."""
    import numpy as np
    
    return {
        "timestamp": datetime.utcnow().isoformat(),
        "router_id": "test_router_001",
        "amplitude": np.random.uniform(0, 1, (4, 64)).tolist(),
        "phase": np.random.uniform(-np.pi, np.pi, (4, 64)).tolist(),
        "frequency": 5.8e9,
        "bandwidth": 80e6,
        "num_antennas": 4,
        "num_subcarriers": 64
    }
```

---

## 5. 依赖与外部交互

### 5.1 依赖矩阵

| 依赖类型 | 模块 | 版本要求 | 用途 |
|---------|------|---------|------|
| 外部库 | numpy | >=1.20 | CSI 矩阵运算 |
| 外部库 | pyjwt | >=2.0 | JWT Token 生成 |
| 外部库 | aiohttp | >=3.8 | HTTP Mock 基类 |
| 外部库 | websockets | >=10.0 | WebSocket Mock |
| 项目内 | v1/src/hardware/csi_extractor.py | - | CSIData 定义 |
| 项目内 | v1/tests/mocks/hardware_mocks.py | - | MockWiFiRouter |

### 5.2 外部交互接口

#### 5.2.1 MockAPIClient 对外接口

```python
class MockAPIClient:
    # 配置接口
    def set_response_delay(self, endpoint: str, delay_ms: float)
    def simulate_error(self, endpoint: str, error_type: str, probability: float)
    def enable_rate_limiting(self, requests_per_minute: int)
    
    # HTTP 方法
    async def get(self, endpoint: str, **kwargs) -> APIResponse
    async def post(self, endpoint: str, **kwargs) -> APIResponse
    async def put(self, endpoint: str, **kwargs) -> APIResponse
    async def delete(self, endpoint: str, **kwargs) -> APIResponse
    
    # 认证接口
    async def login(self, username: str, password: str) -> bool
    async def refresh_auth_token(self) -> bool
    def is_authenticated(self) -> bool
    
    # 监控接口
    def get_request_history(self) -> List[Dict[str, Any]]
    def clear_request_history(self)
```

#### 5.2.2 CSIDataGenerator 对外接口

```python
class CSIDataGenerator:
    # 场景生成
    def generate_empty_room_sample(self) -> Dict[str, Any]
    def generate_single_person_sample(self, activity: str) -> Dict[str, Any]
    def generate_multi_person_sample(self, num_persons: int, activities: List[str]) -> Dict[str, Any]
    
    # 时序生成
    def generate_time_series(self, duration_seconds: int, scenario: str) -> List[Dict[str, Any]]
    
    # 数据增强
    def add_noise(self, sample: Dict[str, Any], noise_level: float) -> Dict[str, Any]
    def simulate_hardware_artifacts(self, sample: Dict[str, Any]) -> Dict[str, Any]
```

### 5.3 配置参数

#### 5.3.1 CSIDataGenerator 默认配置

```python
{
    "frequency": 5.8e9,        # 5.8 GHz (WiFi 5/6)
    "bandwidth": 80e6,          # 80 MHz
    "num_antennas": 4,          # 4x4 MIMO
    "num_subcarriers": 64,      # 64 subcarriers
    "sample_rate": 1000,        # 1000 Hz
    "noise_level": 0.1          # 10% 噪声水平
}
```

#### 5.3.2 活动模式参数

```python
# 单人活动模式
single_person_patterns = {
    "standing": {
        "amplitude_mean": 0.5,
        "amplitude_std": 0.08,
        "phase_variance": 0.2,
        "temporal_stability": 0.85,
        "movement_frequency": 0.1    # 0.1 Hz (缓慢移动)
    },
    "walking": {
        "amplitude_mean": 0.6,
        "amplitude_std": 0.15,
        "phase_variance": 0.4,
        "temporal_stability": 0.6,
        "movement_frequency": 2.0     # 2 Hz (步频)
    },
    "sitting": {
        "amplitude_mean": 0.4,
        "amplitude_std": 0.06,
        "phase_variance": 0.15,
        "temporal_stability": 0.9,
        "movement_frequency": 0.05
    },
    "fallen": {
        "amplitude_mean": 0.35,
        "amplitude_std": 0.04,
        "phase_variance": 0.08,
        "temporal_stability": 0.95,
        "movement_frequency": 0.02
    }
}

# 多人信号叠加乘数
multi_person_patterns = {
    2: {"amplitude_multiplier": 1.4, "phase_complexity": 1.6},
    3: {"amplitude_multiplier": 1.7, "phase_complexity": 2.1},
    4: {"amplitude_multiplier": 2.0, "phase_complexity": 2.8}
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 代码级风险

| 风险点 | 位置 | 严重程度 | 描述 |
|--------|------|---------|------|
| 缺少 `random` 导入 | api_client.py:131 | **高** | `_check_error_simulation` 使用 `random.random()` 但未导入 `random` 模块 |
| 硬编码 JWT Secret | api_client.py:195 | 中 | Mock 使用硬编码 "secret"，可能误导生产代码 |
| 无限历史记录 | api_client.py:54 | 低 | `request_history` 无上限，长时测试可能 OOM |
| 时序稳定性内存泄漏 | csi_data.py:122-125 | 低 | `_last_*_sample` 属性动态创建，可能累积 |

#### 6.1.2 设计级风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 物理模型简化 | CSI 生成使用简化的信号模型，可能与真实硬件差异较大 | 算法在真实环境表现可能不同 |
| 固定随机种子 | 未提供随机种子设置，测试结果不可复现 | 难以调试 flaky tests |
| 单路由器假设 | 多人生成仅模拟单路由器视角 | 多路由器融合算法测试受限 |

### 6.2 边界条件

#### 6.2.1 数值边界

```python
# CSIDataGenerator 边界检查
def generate_multi_person_sample(self, num_persons: int, ...):
    if num_persons < 2 or num_persons > 4:
        raise ValueError("Number of persons must be between 2 and 4")

# CSI 数据验证边界
def validate_csi_sample(sample):
    # 幅度范围: [0, 1]
    # 相位范围: [-π, π]
    # SNR 范围: [-50, 50] (csi_extractor.py)
```

#### 6.2.2 性能边界

| 指标 | 边界值 | 说明 |
|------|-------|------|
| 采样率 | 1000 Hz | 生成器默认上限 |
| 时序长度 | 无限制 | 但内存消耗随时间线性增长 |
| 天线数 | 4 | 生成器默认，但代码支持任意 |
| 子载波数 | 64 | 生成器默认，但代码支持任意 |

### 6.3 改进建议

#### 6.3.1 代码修复 (高优先级)

```python
# 1. 修复 missing import (api_client.py)
import random  # 添加到文件顶部

# 2. 添加历史记录上限 (api_client.py)
self.request_history = deque(maxlen=10000)  # 使用 deque 替代 list

# 3. 添加随机种子支持 (csi_data.py)
class CSIDataGenerator:
    def __init__(self, ..., random_seed: Optional[int] = None):
        if random_seed is not None:
            np.random.seed(random_seed)
            random.seed(random_seed)
```

#### 6.3.2 功能增强 (中优先级)

| 建议 | 描述 | 预期收益 |
|------|------|---------|
| 真实数据拟合 | 使用真实 CSI 数据统计参数校准生成器 | 提高测试数据真实性 |
| 多路由器支持 | 添加多视角 CSI 生成 | 支持多路由器融合测试 |
| 环境干扰模拟 | 添加墙壁反射、多径效应模拟 | 测试算法鲁棒性 |
| 异步生成器 | 将 generate_time_series 改为异步 | 支持大规模数据流测试 |

#### 6.3.3 架构改进 (低优先级)

```python
# 建议: 将 fixtures 拆分为独立包
v1/tests/fixtures/
├── __init__.py
├── base/                    # 基础数据类型
│   ├── __init__.py
│   └── csi_types.py        # CSIData dataclass
├── generators/              # 数据生成器
│   ├── __init__.py
│   ├── csi_generator.py
│   └── scenario_generator.py
├── clients/                 # Mock 客户端
│   ├── __init__.py
│   ├── http_client.py
│   └── websocket_client.py
└── utils/                   # 工具函数
    ├── __init__.py
    ├── validators.py
    └── feature_extractors.py
```

### 6.4 测试覆盖建议

当前 Fixtures 本身缺乏单元测试，建议添加:

```python
# tests/test_fixtures/test_csi_data_generator.py
def test_csi_generator_temporal_stability():
    """验证时序稳定性参数正确应用"""
    generator = CSIDataGenerator()
    sample1 = generator.generate_single_person_sample("standing")
    sample2 = generator.generate_single_person_sample("standing")
    
    # 相同活动连续样本应有一定相关性
    correlation = np.corrcoef(
        sample1["amplitude"].flatten(),
        sample2["amplitude"].flatten()
    )[0, 1]
    assert correlation > 0.5  # 高稳定性应产生高相关

def test_csi_generator_activity_distinction():
    """验证不同活动产生可区分的 CSI 模式"""
    generator = CSIDataGenerator()
    
    standing = generator.generate_single_person_sample("standing")
    walking = generator.generate_single_person_sample("walking")
    
    # 行走应有更高的幅度方差
    assert np.std(walking["amplitude"]) > np.std(standing["amplitude"])
```

---

## 7. 附录

### 7.1 文件清单

| 文件 | 大小 | 行数 | 类/函数数量 |
|------|------|------|------------|
| `v1/tests/fixtures/api_client.py` | 23KB | 661 | 3 类, 4 函数 |
| `v1/tests/fixtures/csi_data.py` | 18KB | 487 | 1 类, 7 函数 |

### 7.2 相关文档

- CSI 数据格式: `v1/src/hardware/csi_extractor.py`
- Mock 硬件: `v1/tests/mocks/hardware_mocks.py`
- 集成测试: `v1/tests/integration/test_csi_pipeline.py`
- 姿态管道: `v1/tests/integration/test_pose_pipeline.py`

### 7.3 变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2026-04-05 | 创建研究文档 | kimi (k2p5) |

---

*文档结束*
