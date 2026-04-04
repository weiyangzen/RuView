# v1/tests/fixtures 目录深度研究报告

> **研究范围**: `v1/tests/fixtures/` 目录下的测试夹具代码
> **研究对象**: `api_client.py`, `csi_data.py`
> **执行器**: kimi (k2p5)
> **时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`v1/tests/fixtures/` 目录是 WiFi-DensePose 项目 v1 版本的测试基础设施核心组成部分，专门提供**可复用的测试夹具（Test Fixtures）**，用于支持全栈测试策略：

- **单元测试**: 为 CSI 处理器、相位消毒器等核心组件提供 mock 数据
- **集成测试**: 提供 API 客户端和 WebSocket 模拟器，测试端到端流程
- **性能测试**: 生成大规模 CSI 数据集，用于负载和吞吐量测试
- **E2E 测试**: 模拟真实场景（如医疗跌倒检测）的完整数据流

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **数据生成** | 生成符合物理特性的合成 CSI（Channel State Information）数据 |
| **客户端模拟** | 提供 HTTP/WebSocket  mock 客户端，模拟真实 API 调用 |
| **场景构造** | 构建特定测试场景（空房间、单人活动、多人交互、跌倒事件等） |
| **硬件抽象** | 模拟 ESP32/路由器硬件的 CSI 数据输出格式 |

---

## 2. 功能点目的

### 2.1 api_client.py - API 测试客户端

**设计目标**: 在不依赖真实后端服务的情况下，全面测试 API 层的行为和性能。

**核心功能模块**:

1. **MockAPIClient** (行 45-333)
   - 模拟完整的 HTTP 请求生命周期
   - 支持 JWT 认证流程（登录、刷新、验证）
   - 可配置的响应延迟和错误注入
   - 速率限制模拟（基于滑动窗口算法）

2. **MockWebSocketClient** (行 335-461)
   - 模拟 WebSocket 连接管理
   - 自动响应机制（subscribe/ping/pose_request）
   - 消息历史记录和注入功能

3. **APITestClient** (行 463-624)
   - 组合 HTTP + WebSocket 的高阶测试客户端
   - 并发请求模拟
   - 性能指标收集（响应时间、吞吐量）

### 2.2 csi_data.py - CSI 数据生成器

**设计目标**: 生成物理上可信的 CSI 数据，用于测试姿态估计算法对各种场景的响应。

**核心功能模块**:

1. **CSIDataGenerator** (行 14-355)
   - 基于物理模型的 CSI 数据合成
   - 支持多种场景模式：空房间、单人（站立/行走/坐/跌倒）、多人
   - 时序数据生成（支持 1000Hz 采样率）
   - 噪声注入和硬件伪影模拟

2. **场景构造工具函数** (行 357-434)
   - `generate_fall_detection_sequence()`: 跌倒检测完整时间线
   - `generate_multi_person_scenario()`: 多人进入/离开场景
   - `generate_noisy_environment_data()`: 各种噪声级别数据
   - `generate_hardware_test_data()`: 带硬件伪影的测试数据

3. **数据验证与特征提取** (行 437-487)
   - CSI 样本结构验证
   - 特征提取（幅度统计、相位相干性、多普勒频移等）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 Mock API 请求处理流程

```python
# api_client.py:140-174
async def _make_request(self, method: str, endpoint: str, **kwargs) -> APIResponse:
    start_time = time.time()
    
    # 1. 速率限制检查（滑动窗口）
    await self._check_rate_limit()
    
    # 2. 网络延迟模拟
    await self._simulate_network_delay(endpoint)
    
    # 3. 错误注入检查
    await self._check_error_simulation(endpoint)
    
    # 4. 请求记录
    self.request_history.append(request_record)
    
    # 5. 生成 mock 响应
    response_data = await self._generate_mock_response(method, endpoint, kwargs)
    
    return APIResponse(...)
```

**速率限制算法** (行 102-119):
- 使用 60 秒滑动窗口
- 基于时间戳重置计数器
- 超过阈值抛出 `RateLimitError`

#### 3.1.2 CSI 数据生成流程

```python
# csi_data.py:276-300
def generate_time_series(self, duration_seconds: int, scenario: str, **kwargs) -> List[Dict]:
    samples = []
    for i in range(duration_seconds * self.sample_rate):  # 1000Hz
        timestamp = start_time + timedelta(seconds=i / self.sample_rate)
        
        if scenario == "empty_room":
            sample = self.generate_empty_room_sample(timestamp)
        elif scenario.startswith("single_person_"):
            sample = self.generate_single_person_sample(activity, timestamp)
        # ...
```

**物理模型** (行 32-79):
- 空房间基线模式（幅度均值 0.3，相位方差 0.1）
- 单人活动模式（站立/行走/坐/跌倒各有不同参数）
- 多人叠加模式（幅度乘数、相位复杂度调整）

#### 3.1.3 多普勒特征提取优化

```python
# csi_data.py:397-437 (对应 csi_processor.py)
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    # 使用预缓存的相位均值，避免重复计算
    if len(self._phase_cache) >= 2:
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 时域相位差分
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 获取多普勒频谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=64)) ** 2
```

**优化点**:
- O(1) 相位缓存访问（vs O(N) 重新计算）
- 限制窗口大小（默认 64 帧）保证计算时间有界
- 归一化处理避免数值溢出

### 3.2 关键数据结构

#### 3.2.1 API 响应结构

```python
# api_client.py:35-42
@dataclass
class APIResponse:
    status_code: int
    data: Dict[str, Any]
    headers: Dict[str, str]
    response_time_ms: float
    timestamp: datetime
```

#### 3.2.2 CSI 数据结构

```python
# csi_data.py 生成的样本结构
{
    "timestamp": "2026-04-05T05:36:00.000000",  # ISO 格式
    "router_id": "router_001",
    "amplitude": [[0.5, 0.6, ...], ...],  # (n_antennas, n_subcarriers)
    "phase": [[0.1, -0.5, ...], ...],     # (n_antennas, n_subcarriers), 范围 [-π, π]
    "frequency": 5800000000.0,             # 5.8GHz
    "bandwidth": 80000000.0,               # 80MHz
    "num_antennas": 4,
    "num_subcarriers": 64,
    "sample_rate": 1000,
    "scenario": "single_person_walking",
    "signal_quality": 0.85
}
```

#### 3.2.3 场景模式配置

```python
# csi_data.py:43-72
single_person_patterns = {
    "standing": {
        "amplitude_mean": 0.5,
        "amplitude_std": 0.08,
        "phase_variance": 0.2,
        "temporal_stability": 0.85,
        "movement_frequency": 0.1  # Hz
    },
    "walking": {
        "amplitude_mean": 0.6,
        "amplitude_std": 0.15,
        "phase_variance": 0.4,
        "temporal_stability": 0.6,
        "movement_frequency": 2.0  # 典型步行频率
    },
    # ...
}
```

### 3.3 协议支持

#### 3.3.1 JWT 认证协议

```python
# api_client.py:188-231
# 支持标准 JWT 流程
- POST /auth/login: 获取 access_token + refresh_token
- POST /auth/refresh: 使用 refresh_token 获取新的 access_token
- Token 结构: {"user_id": "...", "exp": datetime, ...}
- 算法: HS256
```

#### 3.3.2 WebSocket 消息协议

```python
# api_client.py:401-435
# 支持的 message_type
- "subscribe" -> "subscription_confirmed"
- "pose_request" -> "pose_data" (包含 17 个关键点)
- "ping" -> "pong"
```

#### 3.3.3 CSI 数据格式协议

支持两种硬件格式:

1. **ESP32 文本格式**: `CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amp],[phase]`
2. **ESP32 二进制格式 (ADR-018)**: Magic(4B) + NodeID(1B) + N_Ant(1B) + N_SC(2B) + Freq(4B) + Seq(4B) + RSSI(1B) + Noise(1B) + I/Q pairs

---

## 4. 关键代码路径与文件引用

### 4.1  fixtures 内部依赖

```
api_client.py
├── 依赖: aiohttp, websockets, jwt (PyJWT)
├── 异常定义: AuthenticationError, APIError, RateLimitError (行 20-32)
├── MockAPIClient (行 45-333)
├── MockWebSocketClient (行 335-461)
└── APITestClient (行 463-624)

csi_data.py
├── 依赖: numpy
├── CSIDataGenerator (行 14-355)
├── 场景工具函数 (行 357-434)
└── 验证/特征函数 (行 437-487)
```

### 4.2 被调用方（测试文件）

| 测试文件 | 使用的 Fixtures | 用途 |
|---------|----------------|------|
| `v1/tests/integration/test_api_endpoints.py` | Mock API 客户端模式 | 测试 REST API 端点 |
| `v1/tests/integration/test_websocket_streaming.py` | MockWebSocket 模式 | 测试 WebSocket 流 |
| `v1/tests/integration/test_authentication.py` | JWT 模拟 | 测试认证流程 |
| `v1/tests/integration/test_csi_pipeline.py` | CSI 数据 mock | 测试 CSI 处理管道 |
| `v1/tests/performance/test_api_throughput.py` | MockAPIServer | 负载测试 |
| `v1/tests/e2e/test_healthcare_scenario.py` | 场景数据构造 | 医疗跌倒检测 E2E |
| `v1/tests/unit/test_csi_processor.py` | 合成 CSI 数据 | 单元测试 |
| `v1/tests/unit/test_csi_standalone.py` | CSIData 结构 | CSI 提取器测试 |

### 4.3 调用方（被测系统）

```
fixtures 模拟的对象:
├── v1/src/api/routers/health.py      <- MockAPIClient(/health)
├── v1/src/api/routers/pose.py        <- MockAPIClient(/pose/detect)
├── v1/src/api/routers/stream.py      <- MockWebSocketClient
├── v1/src/core/csi_processor.py      <- CSIDataGenerator
├── v1/src/hardware/csi_extractor.py  <- CSIData 结构
└── v1/src/services/pose_service.py   <- 综合模拟
```

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 依赖包 | 用途 | 版本约束 |
|-------|------|---------|
| `numpy` | CSI 数据矩阵运算 | >=1.20 |
| `aiohttp` | 异步 HTTP 客户端模拟 | >=3.8 |
| `websockets` | WebSocket 客户端模拟 | >=10.0 |
| `PyJWT` | JWT token 生成/验证 | >=2.0 |
| `scipy` | 信号处理（在 CSI 处理中） | >=1.7 |

### 5.2 项目内部依赖

```python
# fixtures 不直接依赖 src，但生成的数据结构需兼容:
- src.hardware.csi_extractor.CSIData (dataclass)
- src.core.csi_processor.CSIFeatures (dataclass)
- src.api.dependencies 中的认证结构
```

### 5.3 配置依赖

```python
# 默认 CSI 硬件配置
frequency = 5.8e9      # 5.8GHz 频段
bandwidth = 80e6       # 80MHz 带宽
num_antennas = 4       # 4 天线 MIMO
num_subcarriers = 64   # 64 子载波
sample_rate = 1000     # 1kHz 采样率
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码级风险

| 风险 | 位置 | 影响 | 缓解措施 |
|------|------|------|---------|
| **未定义变量 `random`** | api_client.py:131 | 错误模拟时崩溃 | 添加 `import random` |
| **JWT 硬编码密钥** | api_client.py:195 | 测试环境安全风险 | 使用环境变量或测试专用密钥 |
| **浮点精度问题** | csi_data.py:160 | 相位值可能超出 [-π, π] | 使用 `np.mod` 正确归一化 |
| **内存泄漏** | csi_data.py:282-306 | 长时间序列生成占用大量内存 | 使用生成器模式 |

#### 6.1.2 架构级风险

1. **与实现不同步**: fixtures 中的 mock 响应（如 `/pose/detect` 返回格式）可能与真实 API 实现不一致，导致测试通过但生产失败。

2. **物理模型简化**: CSI 生成器使用简化物理模型（正弦调制 + 高斯噪声），可能无法捕捉真实多径效应。

3. **并发测试局限**: `MockAPIClient` 的速率限制使用单进程计数器，无法测试分布式场景。

### 6.2 边界情况

#### 6.2.1 已处理边界

- 空 CSI 数据验证 (`validate_csi_sample`)
- 相位缠绕处理 (`np.mod(phase + np.pi, 2 * np.pi) - np.pi`)
- 幅度裁剪到 [0, 1] 范围
- 多普勒窗口大小限制（默认 64 帧）

#### 6.2.2 未处理边界

- 超大时间序列（>1小时@1kHz = 360万样本）可能导致内存溢出
- 极端 SNR 值（<-50dB 或 >50dB）未在生成器中限制
- 非法天线/子载波组合（如 0 天线）依赖调用方验证

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **修复未定义变量**
   ```python
   # api_client.py 头部添加
   import random
   ```

2. **添加类型注解**
   ```python
   def generate_time_series(self, duration_seconds: int, scenario: str, **kwargs) -> List[Dict[str, Any]]:
   ```

3. **增加配置验证**
   ```python
   def __init__(self, frequency: float = 5.8e9, ...):
       assert 2.4e9 <= frequency <= 6e9, "WiFi 频段范围 2.4-6GHz"
   ```

#### 6.3.2 中期改进

1. **物理模型增强**
   - 引入射线追踪模型模拟多径效应
   - 添加人体遮挡模型（基于人体姿态的关键点位置）
   - 支持不同房间布局（LOS/NLOS 场景）

2. **性能优化**
   ```python
   # 使用生成器替代列表返回
   def generate_time_series_iter(self, duration_seconds: int, ...):
       for i in range(duration_seconds * self.sample_rate):
           yield self.generate_single_person_sample(...)
   ```

3. **与真实数据对齐**
   - 添加从真实 CSI  recording 学习参数的功能
   - 实现统计分布拟合（而非硬编码参数）

#### 6.3.3 长期改进

1. **契约测试**: 使用 Pact 等工具确保 fixtures 与真实 API 契约一致
2. **模糊测试**: 对 CSI 生成器添加边界值模糊测试
3. **硬件在环**: 支持可选的真实硬件模式（而非纯模拟）

### 6.4 测试覆盖建议

当前 fixtures 本身缺乏测试，建议添加:

```python
# tests/test_fixtures/test_csi_data_generator.py
def test_csi_generator_produces_valid_range():
    gen = CSIDataGenerator()
    sample = gen.generate_single_person_sample("standing")
    amplitude = np.array(sample["amplitude"])
    assert 0 <= amplitude.min() and amplitude.max() <= 1
    assert sample["num_antennas"] == 4  # 默认配置
```

---

## 7. 附录

### 7.1 文件清单

```
v1/tests/fixtures/
├── api_client.py      # 661 行 - API/WebSocket 模拟客户端
└── csi_data.py        # 487 行 - CSI 数据生成器
```

### 7.2 关键常数参考

| 常数 | 值 | 说明 |
|------|-----|------|
| `SAMPLE_RATE` | 1000 Hz | CSI 采样率 |
| `DEFAULT_FREQUENCY` | 5.8 GHz | 默认 WiFi 频段 |
| `DEFAULT_BANDWIDTH` | 80 MHz | 默认信道带宽 |
| `MAX_HISTORY_SIZE` | 500 | CSI 历史缓存大小 |
| `DOPPLER_WINDOW` | 64 | 多普勒特征提取窗口 |
| `RATE_LIMIT_WINDOW` | 60 秒 | 速率限制滑动窗口 |

### 7.3 相关 ADR

- ADR-018: ESP32 Binary CSI Frame Format（影响 `csi_data.py` 的二进制格式支持）
- ADR-001: Deep Integration Architecture（影响 fixtures 与主系统的接口设计）
