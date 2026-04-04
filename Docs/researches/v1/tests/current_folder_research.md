# v1/tests 目录深度研究报告

## 1. 场景与职责

### 1.1 目录定位

`v1/tests` 是 WiFi-DensePose 项目 v1 版本的**核心测试基础设施**，负责验证从 CSI 数据采集到姿态估计的全链路功能正确性、性能指标和系统集成质量。该目录采用 **London School TDD（测试驱动开发）** 方法论，测试用例设计遵循"先失败再实现"的原则。

### 1.2 核心职责

| 职责领域 | 具体描述 |
|---------|---------|
| **功能验证** | 验证 CSI 提取器、处理器、相位消毒器、姿态估计器等核心组件的正确性 |
| **集成测试** | 验证多组件协作（CSI Pipeline、Pose Pipeline、Streaming Pipeline）的端到端流程 |
| **性能基准** | 建立 API 吞吐量、推理速度、内存使用的性能基线 |
| **契约测试** | 验证 API 端点、WebSocket 协议、认证授权的行为契约 |
| **故障注入** | 模拟硬件故障、网络分区、速率限制等异常场景 |

### 1.3 测试层级架构

```
v1/tests/
├── unit/           # 单元测试：单一组件，隔离依赖（Mock）
├── integration/    # 集成测试：多组件协作，真实/模拟混合依赖
├── e2e/            # 端到端测试：完整业务流程（如医疗跌倒检测）
├── performance/    # 性能测试：吞吐量、延迟、资源使用
├── fixtures/       # 测试夹具：共享的测试数据和客户端
└── mocks/          # 模拟对象：硬件和外部服务的 Mock 实现
```

---

## 2. 功能点目的

### 2.1 单元测试（unit/）

| 测试文件 | 测试目标 | 核心功能点 |
|---------|---------|-----------|
| `test_csi_extractor.py` | CSIExtractor | 初始化配置、监控模式启停、CSI 数据提取、Tensor 转换、缓冲区管理 |
| `test_csi_processor.py` | CSIProcessor | 数据预处理（去噪/加窗/归一化）、特征提取（幅度/相位/相关/多普勒）、人体检测 |
| `test_phase_sanitizer.py` | PhaseSanitizer | 相位解缠绕（unwrap）、异常值移除、平滑处理、噪声过滤 |
| `test_router_interface.py` | RouterInterface | SSH 连接管理、命令执行、CSI 监控配置、连接重试机制 |
| `test_densepose_head.py` | DensePoseHead | 分割头/UV回归头前向传播、损失计算、FPN集成、训练/评估模式 |
| `test_sensing.py` | 商品感知模块 | RingBuffer、SimulatedCollector、RssiFeatureExtractor、PresenceClassifier、CommodityBackend |

### 2.2 集成测试（integration/）

| 测试文件 | 测试目标 | 核心功能点 |
|---------|---------|-----------|
| `test_csi_pipeline.py` | CSI 处理管道 | 端到端 CSI 数据流、硬件连接失败处理、数据一致性、实时性能要求 |
| `test_pose_pipeline.py` | 姿态估计管道 | CSI 处理→姿态估计→区域分配、置信度过滤、并发帧处理 |
| `test_streaming_pipeline.py` | 实时流管道 | 流缓冲区、帧处理、WebSocket 广播、延迟控制、错误恢复 |
| `test_api_endpoints.py` | REST API | 健康检查、姿态检测、区域占用、流控制端点的契约验证 |
| `test_authentication.py` | 认证授权 | JWT 令牌生命周期、用户认证、权限检查、区域/路由器访问控制 |
| `test_websocket_streaming.py` | WebSocket 流 | 连接管理、消息处理、事件流、并发连接、消息吞吐量 |
| `test_rate_limiting.py` | 速率限制 | 每分钟/每小时配额、滑动窗口、令牌桶、中间件集成 |
| `test_full_system_integration.py` | 全系统集成 | 应用启动/关闭、数据库集成、后台任务、错误处理、监控指标 |

### 2.3 端到端测试（e2e/）

| 测试文件 | 业务场景 | 核心功能点 |
|---------|---------|-----------|
| `test_healthcare_scenario.py` | 医疗跌倒检测 | 患者监控、跌倒检测、长时间静止检测、运动不稳定检测、多患者并发监控、告警分级通知 |

### 2.4 性能测试（performance/）

| 测试文件 | 性能维度 | 核心功能点 |
|---------|---------|-----------|
| `test_api_throughput.py` | API 吞吐量 | 单请求性能、并发处理、持续负载、不同端点性能、速率限制行为、缓存效果、连接池、请求批处理 |
| `test_inference_speed.py` | 模型推理 | 单推理速度、模型复杂度对比、批处理性能、持续推理性能、模型预热、并发推理、内存使用、输入尺寸扩展 |

---

## 3. 具体技术实现

### 3.1 测试框架与工具链

```python
# 核心依赖（从测试文件提取）
pytest                    # 测试框架
pytest-asyncio            # 异步测试支持
unittest.mock             # Mock/Spy/Stub
fastapi.testclient        # API 测试客户端
httpx                     # 异步 HTTP 客户端
websockets                # WebSocket 测试
numpy / torch             # 数值/张量断言
scipy                     # 信号处理验证
psutil                    # 资源监控
jwt                       # 令牌生成/验证
asyncssh / paramiko       # SSH 模拟
```

### 3.2 关键测试模式

#### 3.2.1 London School TDD 模式

```python
# 典型测试结构（来自 test_csi_extractor.py）
def test_start_extraction_configures_monitor_mode(self, csi_extractor, mock_router_interface):
    """Test that start_extraction configures monitor mode"""
    # Arrange
    mock_router_interface.enable_monitor_mode.return_value = True
    mock_router_interface.execute_command.return_value = "CSI extraction started"
    
    # Act
    result = csi_extractor.start_extraction()
    
    # Assert
    assert result is True
    assert csi_extractor.is_extracting is True
    mock_router_interface.enable_monitor_mode.assert_called_once_with(csi_extractor.interface)
```

#### 3.2.2 参数化配置验证

```python
# 配置验证模式（来自 test_csi_pipeline.py）
@pytest.fixture
def mock_processor_config(self):
    return {
        'window_size': 100,
        'overlap': 0.5,
        'filter_type': 'butterworth',
        'filter_order': 4,
        'cutoff_frequency': 50,
        'normalization': 'minmax',
        'outlier_threshold': 3.0
    }
```

#### 3.2.3 异步测试模式

```python
# 异步测试（来自 test_pose_pipeline.py）
@pytest.mark.asyncio
async def test_end_to_end_pose_estimation_should_fail_initially(self, pose_pipeline, sample_csi_data):
    result = await pose_pipeline.process_frame(sample_csi_data)
    assert isinstance(result, PoseResult)
    assert result.timestamp is not None
```

### 3.3 核心数据结构

#### 3.3.1 CSI 数据流

```python
# CSIData（v1/src/hardware/csi_extractor.py）
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray          # 形状: (num_antennas, num_subcarriers)
    phase: np.ndarray              # 形状: (num_antennas, num_subcarriers)
    frequency: float               # Hz
    bandwidth: float               # Hz
    num_subcarriers: int
    num_antennas: int
    snr: float
    metadata: Dict[str, Any]

# CSIFeatures（v1/src/core/csi_processor.py）
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray
    amplitude_variance: np.ndarray
    phase_difference: np.ndarray
    correlation_matrix: np.ndarray
    doppler_shift: np.ndarray
    power_spectral_density: np.ndarray
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.3.2 姿态估计结果

```python
# PoseResult（test_pose_pipeline.py）
@dataclass
class PoseResult:
    timestamp: datetime
    frame_id: str
    persons: List[Dict[str, Any]]  # 包含 person_id, confidence, bounding_box, keypoints
    zone_summary: Dict[str, int]   # 区域ID -> 人数
    processing_time_ms: float
    confidence_scores: List[float]
    metadata: Dict[str, Any]
```

#### 3.3.3 流数据帧

```python
# StreamFrame（test_streaming_pipeline.py）
@dataclass
class StreamFrame:
    frame_id: str
    timestamp: datetime
    router_id: str
    pose_data: Dict[str, Any]
    processing_time_ms: float
    quality_score: float
```

### 3.4 协议与接口

#### 3.4.1 REST API 端点

| 端点 | 方法 | 功能 | 测试文件 |
|-----|------|------|---------|
| `/health/health` | GET | 系统健康检查 | test_api_endpoints.py |
| `/health/ready` | GET | 就绪探针 | test_api_endpoints.py |
| `/health/live` | GET | 存活探针 | test_api_endpoints.py |
| `/pose/current` | GET | 当前姿态估计 | test_api_endpoints.py |
| `/pose/analyze` | POST | 姿态分析（带配置） | test_api_endpoints.py |
| `/pose/zones/{zone_id}/occupancy` | GET | 区域占用查询 | test_api_endpoints.py |
| `/stream/status` | GET | 流状态查询 | test_api_endpoints.py |
| `/stream/start` | POST | 启动流 | test_api_endpoints.py |
| `/stream/stop` | POST | 停止流 | test_api_endpoints.py |

#### 3.4.2 WebSocket 消息协议

```python
# 连接建立（test_websocket_streaming.py）
{
    "type": "connection_established",
    "client_id": "client-001",
    "timestamp": "2024-01-01T00:00:00Z",
    "config": {
        "zone_ids": ["zone1", "zone2"],
        "min_confidence": 0.7,
        "max_fps": 30
    }
}

# 姿态数据推送
{
    "type": "pose_update",
    "frame_id": "frame_001",
    "timestamp": "2024-01-01T00:00:00Z",
    "router_id": "router_001",
    "pose_data": {...},
    "processing_time_ms": 45.2,
    "quality_score": 0.92
}

# 心跳 ping/pong
{"type": "ping"} -> {"type": "pong", "timestamp": "..."}
```

#### 3.4.3 速率限制头

```python
# 响应头（test_rate_limiting.py）
X-RateLimit-Limit: 60          # 每分钟限制
X-RateLimit-Remaining: 59     # 剩余请求数
X-RateLimit-Reset: 1704067200 # 重置时间戳
Retry-After: 60               # 429 响应中
```

### 3.5 Mock 实现细节

#### 3.5.1 硬件 Mock（hardware_mocks.py）

```python
# MockWiFiRouter - 模拟 WiFi 路由器的 CSI 能力
class MockWiFiRouter:
    def __init__(self, config: RouterConfig):
        self.status = RouterStatus.OFFLINE
        self.csi_data_buffer = []
        self.error_rate = 0.01
        self._streaming_task = None
    
    async def start_csi_streaming(self, sample_rate: int = 1000) -> bool:
        self.is_streaming = True
        self._streaming_task = asyncio.create_task(
            self._csi_streaming_loop(sample_rate)
        )
    
    def _generate_csi_sample(self) -> Dict[str, Any]:
        # 生成带噪声的 CSI 数据
        amplitude = np.random.uniform(0.2, 0.8, (n_ant, n_sc))
        phase = np.random.uniform(-np.pi, np.pi, (n_ant, n_sc))
        # 根据信号质量添加噪声...
```

#### 3.5.2 CSI 数据生成器（csi_data.py）

```python
class CSIDataGenerator:
    """生成逼真的 CSI 数据用于测试"""
    
    def generate_single_person_sample(self, activity: str = "standing"):
        pattern = self.single_person_patterns[activity]
        # 基于活动类型生成不同的幅度/相位模式
        # standing: 低方差, 低运动频率
        # walking: 高方差, 高运动频率 (2.0 Hz)
        # fallen: 极低方差, 接近地面反射模式
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试执行路径

```
测试入口
  │
  ├── pytest 收集测试
  │     ├── conftest.py（项目级固件，如果存在）
  │     └── 各测试文件中的 @pytest.fixture
  │
  ├── 测试执行
  │     ├── 单元测试：直接调用被测类
  │     ├── 集成测试：组合多个真实/Mock组件
  │     └── 性能测试：计时 + 资源监控
  │
  └── 断言验证
        ├── 数值断言（np.allclose, torch.allclose）
        ├── 行为断言（mock.assert_called_once）
        └── 性能断言（elapsed < threshold）
```

### 4.2 核心文件依赖图

```
v1/tests/
│
├── fixtures/
│   ├── api_client.py          # MockAPIClient, MockWebSocketClient, APITestClient
│   └── csi_data.py            # CSIDataGenerator, 场景生成函数
│
├── mocks/
│   └── hardware_mocks.py      # MockWiFiRouter, MockRouterNetwork, MockSensorArray
│
├── unit/
│   ├── test_csi_extractor.py  # -> src/hardware/csi_extractor.py
│   ├── test_csi_processor.py  # -> src/core/csi_processor.py
│   ├── test_phase_sanitizer.py # -> src/core/phase_sanitizer.py
│   ├── test_router_interface.py # -> src/hardware/router_interface.py
│   ├── test_densepose_head.py # -> src/models/densepose_head.py
│   └── test_sensing.py        # -> src/sensing/*.py
│
├── integration/
│   ├── test_csi_pipeline.py   # -> CSIExtractor + CSIProcessor + PhaseSanitizer
│   ├── test_pose_pipeline.py  # -> CSIProcessor + PoseEstimator + ZoneManager
│   ├── test_streaming_pipeline.py # -> StreamBuffer + StreamProcessor + WebSocketManager
│   ├── test_api_endpoints.py  # -> FastAPI routers + services
│   ├── test_authentication.py # -> JWT service + auth middleware
│   ├── test_websocket_streaming.py # -> WebSocket connection manager
│   ├── test_rate_limiting.py  # -> Rate limiter + middleware
│   └── test_full_system_integration.py # -> 全应用栈
│
├── e2e/
│   └── test_healthcare_scenario.py # -> 完整业务流程
│
└── performance/
    ├── test_api_throughput.py # -> API 性能基准
    └── test_inference_speed.py # -> 模型推理性能
```

### 4.3 关键被测源码文件

| 测试文件 | 被测源码文件 | 关键类/函数 |
|---------|------------|------------|
| test_csi_extractor.py | `v1/src/hardware/csi_extractor.py` | CSIExtractor, ESP32CSIParser, ESP32BinaryParser |
| test_csi_processor.py | `v1/src/core/csi_processor.py` | CSIProcessor, CSIFeatures, HumanDetectionResult |
| test_phase_sanitizer.py | `v1/src/core/phase_sanitizer.py` | PhaseSanitizer, unwrap_phase, remove_outliers |
| test_router_interface.py | `v1/src/hardware/router_interface.py` | RouterInterface, RouterConnectionError |
| test_densepose_head.py | `v1/src/models/densepose_head.py` | DensePoseHead, segmentation_head, uv_regression_head |
| test_sensing.py | `v1/src/sensing/*.py` | RingBuffer, SimulatedCollector, RssiFeatureExtractor, PresenceClassifier, CommodityBackend |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```python
# 被测系统（SUT）依赖关系
src/hardware/csi_extractor.py
    ├── CSIData (dataclass)
    ├── ESP32CSIParser (ADR-018 二进制格式)
    └── ESP32BinaryParser (MAGIC=0xC5110001)

src/core/csi_processor.py
    ├── CSIData (from hardware)
    ├── CSIFeatures (dataclass)
    └── scipy.signal (信号处理)

src/core/phase_sanitizer.py
    └── scipy.signal (butterworth 滤波)

src/hardware/router_interface.py
    └── asyncssh (SSH 连接)

src/models/densepose_head.py
    └── torch.nn (PyTorch 模块)

src/sensing/*.py
    ├── numpy (数值计算)
    ├── scipy.fft (频域分析)
    └── platform/os (系统检测)
```

### 5.2 外部依赖

| 依赖包 | 用途 | 测试文件 |
|-------|------|---------|
| `pytest` | 测试框架 | 所有测试文件 |
| `pytest-asyncio` | 异步测试 | test_pose_pipeline.py, test_streaming_pipeline.py |
| `fastapi` | API 测试客户端 | test_api_endpoints.py |
| `httpx` | 异步 HTTP | test_full_system_integration.py |
| `websockets` | WebSocket 测试 | test_websocket_streaming.py |
| `numpy` | 数值断言 | 所有 CSI/感知测试 |
| `torch` | 张量断言 | test_densepose_head.py |
| `scipy` | 信号处理验证 | test_csi_processor.py, test_phase_sanitizer.py |
| `jwt` | 令牌生成/验证 | test_authentication.py |
| `psutil` | 资源监控 | test_inference_speed.py, test_api_throughput.py |
| `asyncssh` / `paramiko` | SSH Mock | test_router_interface.py |

### 5.3 测试固件共享

```python
# fixtures/api_client.py 提供的共享固件
- MockAPIClient: 模拟 HTTP API 客户端，支持延迟模拟、错误注入、速率限制
- MockWebSocketClient: 模拟 WebSocket 客户端，支持自动响应、消息注入
- APITestClient: 组合 HTTP + WebSocket 的高级测试客户端
- generate_test_csi_data(): 生成测试 CSI 数据
- create_test_user_credentials(): 生成测试用户凭证

# fixtures/csi_data.py 提供的共享固件
- CSIDataGenerator: 基于场景的 CSI 数据生成器
- generate_fall_detection_sequence(): 跌倒检测场景序列
- generate_multi_person_scenario(): 多人场景序列
- validate_csi_sample(): CSI 数据结构验证
- extract_features_from_csi(): 特征提取验证
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖率风险

| 风险点 | 描述 | 影响 |
|-------|------|------|
| Atheros CSI 未实现 | `RouterCSIParser._parse_atheros_format()` 始终抛出 `CSIExtractionError` | 无法测试基于 Atheros 的路由器 |
| 真实硬件依赖 | 部分测试依赖 Mock 而非真实硬件 | 生产环境可能出现未覆盖的硬件问题 |
| Windows 感知支持 | `create_collector()` 在 Windows 上回退到 SimulatedCollector | Windows 生产环境功能受限 |

#### 6.1.2 测试稳定性风险

```python
# 来自 test_inference_speed.py 的潜在不稳定测试
@pytest.mark.asyncio
async def test_single_inference_speed_should_fail_initially(self, standard_model, sample_features):
    await standard_model.load_model()
    start_time = time.time()
    result = await standard_model.predict(sample_features)
    end_time = time.time()
    inference_time = (end_time - start_time) * 1000
    assert inference_time < 100  # 依赖机器性能，可能不稳定
```

#### 6.1.3 并发测试风险

- `test_concurrent_frame_processing` 等并发测试依赖 `asyncio.gather`，可能无法发现竞态条件
- 缺乏对真实多线程/多进程并发的测试

### 6.2 边界条件

#### 6.2.1 已处理的边界

| 边界条件 | 处理位置 | 处理方式 |
|---------|---------|---------|
| CSI 缓冲区溢出 | CSIExtractor | 循环缓冲区，保留最近 1000 个样本 |
| 相位数据为空 | PhaseSanitizer | 抛出 `PhaseSanitizationError` |
| 速率限制触发 | MockRateLimiter | 返回 429 状态码，带 Retry-After 头 |
| WebSocket 断开 | MockWebSocket | 抛出 `WebSocketDisconnect` |
| 内存压力 | MockStreamBuffer | 丢弃帧，记录丢帧率 |

#### 6.2.2 未覆盖的边界

- 极端大输入（>1000 个子载波）
- 长时间运行（>24 小时）的内存泄漏
- 网络分区恢复后的数据同步

### 6.3 改进建议

#### 6.3.1 测试基础设施改进

```python
# 建议 1: 添加性能测试基线记录
# 当前：硬编码阈值（如 < 100ms）
# 建议：基于历史运行的自适应阈值

class PerformanceBenchmark:
    def __init__(self, test_name: str):
        self.baseline = self._load_baseline(test_name)
    
    def assert_performance(self, actual_time: float):
        # 允许 20% 的回归
        assert actual_time < self.baseline * 1.2, f"Performance regression: {actual_time}ms > {self.baseline * 1.2}ms"
```

#### 6.3.2 测试覆盖率改进

| 优先级 | 改进项 | 建议方法 |
|-------|--------|---------|
| P0 | Atheros CSI 解析器 | 实现二进制格式解析器，添加单元测试 |
| P1 | 真实硬件集成测试 | 添加硬件在环（HIL）测试套件 |
| P1 | 长时间运行测试 | 添加 24 小时稳定性测试 |
| P2 | 模糊测试 | 对 CSI 解析器添加随机输入测试 |
| P2 | 混沌测试 | 模拟网络分区、服务崩溃 |

#### 6.3.3 测试可维护性改进

```python
# 建议 2: 统一测试数据工厂
# 当前：各测试文件自行生成数据
# 建议：使用 factory_boy 或类似工具

class CSIDataFactory:
    @staticmethod
    def create(scenario: str = "empty_room", **overrides):
        generators = {
            "empty_room": _empty_room_generator,
            "single_person_standing": _standing_generator,
            "single_person_walking": _walking_generator,
            "fall_event": _fall_generator,
        }
        return generators[scenario](**overrides)
```

#### 6.3.4 CI/CD 集成建议

```yaml
# 建议 3: 分层测试执行策略
# .github/workflows/test.yml

test:
  strategy:
    matrix:
      tier: [unit, integration, e2e, performance]
  steps:
    - name: Unit Tests
      if: matrix.tier == 'unit'
      run: pytest v1/tests/unit/ --cov=src --cov-fail-under=80
    
    - name: Integration Tests
      if: matrix.tier == 'integration'
      run: pytest v1/tests/integration/ --timeout=300
    
    - name: Performance Tests
      if: matrix.tier == 'performance'
      run: pytest v1/tests/performance/ --benchmark-only --benchmark-compare
```

### 6.4 技术债务追踪

| 债务项 | 位置 | 严重程度 | 计划修复 |
|-------|------|---------|---------|
| `should_fail_initially` 测试命名 | 多个文件 | 低 | 实现功能后重命名为 `should_succeed` |
| ESP32 二进制格式 Magic 硬编码 | test_esp32_binary_parser.py | 低 | 从配置读取 |
| 模拟数据与真实数据分布差异 | fixtures/csi_data.py | 中 | 基于真实采集数据校准 |
| 缺乏测试并行化 | 整个目录 | 中 | 添加 pytest-xdist 配置 |

---

## 7. 附录

### 7.1 测试执行命令参考

```bash
# 运行所有测试
cd v1 && pytest tests/ -v

# 运行特定层级
pytest tests/unit/ -v
pytest tests/integration/ -v --timeout=60
pytest tests/e2e/ -v --timeout=300
pytest tests/performance/ -v --benchmark-only

# 运行特定测试
pytest tests/unit/test_csi_extractor.py::TestCSIExtractor::test_extractor_initialization -v

# 带覆盖率
pytest tests/unit/ --cov=src --cov-report=html --cov-fail-under=80

# 并行执行
pytest tests/unit/ -n auto
```

### 7.2 关键配置参数

```python
# CSI 处理器默认配置（_PROCESSOR_CONFIG）
{
    "sampling_rate": 100,           # Hz
    "window_size": 56,              # 样本数
    "overlap": 0.5,                 # 窗口重叠率
    "noise_threshold": -60,         # dBm
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
}

# 相位消毒器默认配置（_SANITIZER_CONFIG）
{
    "unwrapping_method": "numpy",   # numpy/scipy/custom
    "outlier_threshold": 3.0,       # Z-score 阈值
    "smoothing_window": 5,
    "enable_outlier_removal": True,
    "enable_smoothing": True,
    "enable_noise_filtering": True,
    "noise_threshold": 0.1,
}
```

---

*文档生成时间: 2026-04-05*  
*研究范围: v1/tests 目录及其直接依赖的源码文件*  
*方法论: London School TDD, 基于代码静态分析*
