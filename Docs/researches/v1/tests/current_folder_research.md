# v1/tests 目录深度研究报告

## 1. 场景与职责

### 1.1 目录定位
`v1/tests` 是 WiFi-DensePose 项目的核心测试目录，负责对整个 v1 版本系统进行全面的自动化测试。该目录采用分层测试架构，覆盖从单元测试到端到端测试的完整测试金字塔。

### 1.2 核心职责

| 职责维度 | 说明 |
|---------|------|
| **质量保障** | 确保 CSI 数据处理、姿态估计、API 服务等核心功能的正确性 |
| **回归防护** | 防止代码变更引入新的缺陷，特别是硬件抽象层和核心算法 |
| **文档化** | 测试用例作为系统行为的可执行文档 |
| **驱动开发** | 大量测试采用 TDD（测试驱动开发）模式，测试先于实现 |
| **性能基准** | 建立性能基线，监控推理速度、API 吞吐量等关键指标 |

### 1.3 测试层级架构

```
v1/tests/
├── unit/           # 单元测试 - 最小可测试单元
├── integration/    # 集成测试 - 组件间交互
├── e2e/           # 端到端测试 - 完整业务流程
├── performance/    # 性能测试 - 吞吐量和延迟
├── fixtures/       # 测试夹具 - 共享测试数据
└── mocks/         # 模拟对象 - 硬件/外部依赖
```

---

## 2. 功能点目的

### 2.1 单元测试 (unit/)

| 测试文件 | 测试目标 | 核心功能点 |
|---------|---------|-----------|
| `test_csi_extractor.py` | CSI 数据提取器 | 初始化配置、监控模式、数据解析、缓冲区管理 |
| `test_csi_processor.py` | CSI 数据处理器 | 预处理流水线、特征提取、人类检测 |
| `test_phase_sanitizer.py` | 相位数据清洗 | 相位展开、异常值移除、平滑滤波 |
| `test_router_interface.py` | 路由器接口 | SSH 连接、命令执行、监控模式配置 |
| `test_densepose_head.py` | DensePose 头部网络 | 前向传播、分割预测、UV 坐标回归 |
| `test_modality_translation.py` | 模态转换网络 | CSI 到视觉特征转换、注意力机制 |
| `test_sensing.py` | 商品级感知模块 | RSSI 特征提取、运动检测、存在分类 |
| `test_esp32_binary_parser.py` | ESP32 二进制解析 | ADR-018 帧格式解析、UDP 数据读取 |
| `test_csi_standalone.py` | CSI 提取器独立测试 | 完整配置验证、数据验证、流式处理 |

### 2.2 集成测试 (integration/)

| 测试文件 | 测试目标 | 核心功能点 |
|---------|---------|-----------|
| `test_api_endpoints.py` | REST API 端点 | 健康检查、姿态检测、流控制、参数验证 |
| `test_csi_pipeline.py` | CSI 处理流水线 | 端到端数据流、错误恢复、并发处理 |
| `test_pose_pipeline.py` | 姿态估计流水线 | 多帧处理、区域管理、置信度过滤 |
| `test_websocket_streaming.py` | WebSocket 流 | 连接管理、消息处理、广播机制 |
| `test_authentication.py` | 认证授权 | JWT 令牌、用户认证、权限检查、区域访问控制 |
| `test_rate_limiting.py` | 速率限制 | 限流策略、滑动窗口、令牌桶、中间件 |
| `test_full_system_integration.py` | 完整系统集成 | 启动/关闭序列、数据库迁移、后台任务 |
| `test_hardware_integration.py` | 硬件集成 | 路由器连接、CSI 采集、配置管理 |

### 2.3 端到端测试 (e2e/)

| 测试文件 | 测试目标 | 核心功能点 |
|---------|---------|-----------|
| `test_healthcare_scenario.py` | 医疗跌倒检测场景 | 患者监控、跌倒检测、告警生成、通知系统 |

### 2.4 性能测试 (performance/)

| 测试文件 | 测试目标 | 核心功能点 |
|---------|---------|-----------|
| `test_api_throughput.py` | API 吞吐量 | 并发请求、持续负载、压力测试、缓存优化 |
| `test_inference_speed.py` | 模型推理速度 | 单帧推理、批量处理、模型复杂度对比、内存使用 |

---

## 3. 具体技术实现

### 3.1 测试框架与工具

```python
# 核心依赖
pytest           # 测试框架
pytest-asyncio  # 异步测试支持
unittest.mock   # 模拟对象（Mock, AsyncMock, MagicMock, patch）
numpy           # 数值计算验证
torch           # 神经网络测试
```

### 3.2 CSI 数据生成器 (fixtures/csi_data.py)

**CSIDataGenerator 类** - 生成逼真的 CSI 测试数据：

```python
class CSIDataGenerator:
    def __init__(self, 
                 frequency: float = 5.8e9,    # 5.8 GHz
                 bandwidth: float = 80e6,      # 80 MHz
                 num_antennas: int = 4,
                 num_subcarriers: int = 64):
        
    # 场景模式
    - generate_empty_room_sample()      # 空房间基线
    - generate_single_person_sample()   # 单人活动（站立/行走/坐下/跌倒）
    - generate_multi_person_sample()    # 多人场景（2-4人）
    - generate_time_series()            # 时间序列数据
```

**数据特征模式**：
- 空房间：低幅度变化（mean=0.3, std=0.05）
- 站立：中等幅度（mean=0.5, std=0.08）
- 行走：高幅度+运动调制（mean=0.6, std=0.15, freq=2.0Hz）
- 跌倒：低幅度+稳定（mean=0.35, std=0.04）

### 3.3 硬件模拟 (mocks/hardware_mocks.py)

**MockWiFiRouter 类** - 模拟 WiFi 路由器行为：

```python
class MockWiFiRouter:
    STATES = [OFFLINE, CONNECTING, ONLINE, ERROR, MAINTENANCE]
    
    # 核心方法
    async def connect() -> bool          # 5% 失败率模拟
    async def start_csi_streaming()      # 异步数据流生成
    def _generate_csi_sample()           # 真实 CSI 数据模拟
    
    # 故障模拟
    def simulate_interference()          # 信号干扰
    def set_signal_quality()             # 信号质量调整
    def set_error_rate()                 # 错误率配置
```

**MockRouterNetwork 类** - 多路由器网络模拟：
- 网络拓扑管理
- 批量连接/断开
- 干扰源模拟
- 网络分区测试

### 3.4 API 测试客户端 (fixtures/api_client.py)

**MockAPIClient 类** - HTTP API 模拟：

```python
class MockAPIClient:
    # 认证
    async def login() -> bool
    async def refresh_auth_token() -> bool
    
    # 端点模拟
    async def get("/health") -> APIResponse
    async def post("/pose/detect") -> APIResponse
    
    # 故障注入
    def simulate_error(endpoint, error_type, probability)
    def enable_rate_limiting(requests_per_minute)
    def set_response_delay(endpoint, delay_ms)
```

**MockWebSocketClient 类** - WebSocket 模拟：
- 自动响应机制
- 消息注入
- 连接状态管理

### 3.5 关键测试模式

#### 3.5.1 London School TDD 模式

```python
# 测试命名规范：test_<方法>_<行为>_<结果>
def test_start_extraction_configures_monitor_mode(self):
    """测试启动提取时配置监控模式"""
    # Arrange - 准备
    mock_router_interface.enable_monitor_mode.return_value = True
    
    # Act - 执行
    result = csi_extractor.start_extraction()
    
    # Assert - 验证
    assert result is True
    mock_router_interface.enable_monitor_mode.assert_called_once()
```

#### 3.5.2 参数化配置测试

```python
_PROCESSOR_CONFIG = {
    "sampling_rate": 100,
    "window_size": 56,
    "overlap": 0.5,
    "noise_threshold": -60,
    "human_detection_threshold": 0.8,
    "smoothing_factor": 0.9,
    "max_history_size": 500,
}
```

#### 3.5.3 异步测试模式

```python
@pytest.mark.asyncio
async def test_pipeline_initialization(self):
    """测试流水线初始化"""
    pipeline = PosePipeline(csi_processor, pose_estimator, zone_manager)
    await pipeline.initialize()
    assert pipeline.is_initialized is True
```

### 3.6 性能测试实现

**推理速度测试**：
```python
# 目标：单帧推理 < 100ms
start_time = time.time()
result = await model.predict(features)
inference_time = (time.time() - start_time) * 1000
assert inference_time < 100

# 批量处理效率测试
batch_sizes = [1, 4, 8, 16]
for batch_size in batch_sizes:
    batch_features = np.random.rand(batch_size, 64, 32)
    result = await model.predict(batch_features)
    per_sample_time = total_time / batch_size
```

**API 吞吐量测试**：
```python
# 目标：RPS > 100, 错误率 < 5%
async def sustained_load():
    target_rps = 50
    interval = 1.0 / target_rps
    end_time = time.time() + duration_seconds
    
    while time.time() < end_time:
        await api_server.handle_request("/health")
        await asyncio.sleep(interval)
```

---

## 4. 关键代码路径与文件引用

### 4.1 被测系统代码路径

| 测试目录 | 被测代码路径 | 关键类/函数 |
|---------|-------------|------------|
| `test_csi_*.py` | `v1/src/hardware/csi_extractor.py` | `CSIExtractor`, `ESP32CSIParser`, `ESP32BinaryParser` |
| `test_csi_processor*.py` | `v1/src/core/csi_processor.py` | `CSIProcessor`, `CSIFeatures`, `HumanDetectionResult` |
| `test_phase_sanitizer*.py` | `v1/src/core/phase_sanitizer.py` | `PhaseSanitizer`, `PhaseSanitizationError` |
| `test_router_interface*.py` | `v1/src/hardware/router_interface.py` | `RouterInterface`, `RouterConnectionError` |
| `test_densepose_head.py` | `v1/src/models/densepose_head.py` | `DensePoseHead`, `DensePoseError` |
| `test_modality_translation.py` | `v1/src/models/modality_translation.py` | `ModalityTranslationNetwork` |
| `test_sensing.py` | `v1/src/sensing/*.py` | `RssiFeatureExtractor`, `PresenceClassifier`, `CommodityBackend` |
| `test_api_*.py` | `v1/src/api/**/*.py` | FastAPI routers, middleware, dependencies |
| `test_websocket_*.py` | `v1/src/api/websocket/*.py` | `ConnectionManager`, `pose_stream` |

### 4.2 测试支持代码路径

```
v1/tests/
├── fixtures/
│   ├── api_client.py       # MockAPIClient, MockWebSocketClient, APITestClient
│   └── csi_data.py         # CSIDataGenerator, 场景生成函数
├── mocks/
│   └── hardware_mocks.py   # MockWiFiRouter, MockRouterNetwork, MockSensorArray
└── integration/
    ├── live_sense_monitor.py    # 实时监控测试工具
    └── test_windows_live_sensing.py  # Windows 实时感知测试
```

### 4.3 关键测试数据流

```
# CSI 数据流测试路径
Raw CSI (ESP32/Router) 
    -> CSIExtractor.parse() 
    -> CSIData (amplitude, phase, metadata)
    -> CSIProcessor.preprocess_csi_data()
    -> CSIProcessor.extract_features() 
    -> CSIFeatures
    -> PhaseSanitizer.sanitize_phase()
    -> DensePoseHead / ModalityTranslationNetwork
    -> Pose Estimation Result

# API 请求流测试路径
HTTP Request
    -> Rate Limit Middleware
    -> Auth Middleware (JWT validation)
    -> FastAPI Router
    -> Service Dependencies (get_pose_service)
    -> PoseService
    -> CSI Pipeline
    -> JSON Response
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 | 测试中的处理方式 |
|---------|------|----------------|
| `v1/src/hardware/csi_extractor.py` | CSI 数据提取 | Mock 硬件连接，使用 fixtures 生成数据 |
| `v1/src/core/csi_processor.py` | CSI 数据处理 | 直接测试，使用合成数据 |
| `v1/src/core/phase_sanitizer.py` | 相位清洗 | 直接测试，numpy 数组输入 |
| `v1/src/models/*.py` | 神经网络模型 | Mock 或轻量级模型 |
| `v1/src/api/*.py` | API 服务 | FastAPI TestClient |
| `v1/src/sensing/*.py` | 商品级感知 | SimulatedCollector |

### 5.2 外部依赖

| 依赖 | 用途 | 测试中的处理方式 |
|-----|------|----------------|
| `paramiko` | SSH 连接路由器 | Mock SSHClient |
| `numpy` | 数值计算 | 合成数据生成 |
| `torch` | 神经网络 | CPU 模式，轻量级模型 |
| `scipy` | 信号处理 | 直接使用 |
| `jwt` | 令牌处理 | 测试密钥，短过期时间 |
| `fastapi` | Web 框架 | TestClient |
| `websockets` | 实时通信 | MockWebSocket |

### 5.3 硬件依赖抽象

```python
# 硬件抽象层测试模式
class MockRouterInterface:
    """模拟路由器接口，消除对真实硬件的依赖"""
    
    async def connect(self) -> bool:
        # 模拟连接延迟和失败
        await asyncio.sleep(0.1)
        return random.random() > 0.05  # 5% 失败率
    
    async def start_csi_streaming(self, config: Dict) -> bool:
        # 模拟 CSI 数据流
        self._streaming_task = asyncio.create_task(
            self._csi_streaming_loop(config['sample_rate'])
        )
        return True
```

### 5.4 平台兼容性测试

```python
# ADR-049: 跨平台收集器工厂测试
class TestCreateCollector:
    def test_returns_simulated_when_no_wifi(self):
        """无 WiFi 时返回模拟收集器"""
        with patch("platform.system", return_value="Linux"):
            with patch("os.path.exists", return_value=False):
                collector = create_collector(preferred="auto")
                assert isinstance(collector, SimulatedCollector)
    
    def test_never_raises(self):
        """create_collector 永不抛出异常"""
        for plat in ["Linux", "Windows", "Darwin", "FreeBSD"]:
            # 确保任何平台都有回退方案
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险类别 | 具体风险 | 影响程度 |
|---------|---------|---------|
| **测试覆盖率** | 部分 TDD 测试标记为 "should_fail_initially"，实际实现可能滞后 | 中 |
| **硬件依赖** | ESP32 二进制解析测试需要特定硬件环境 | 中 |
| **性能基准** | 性能测试使用 Mock 模型，与真实硬件性能有差距 | 中 |
| **并发测试** | 部分并发测试依赖 timing，可能在慢速环境不稳定 | 低 |
| **平台差异** | Windows/macOS 特定代码路径测试覆盖不足 | 中 |

### 6.2 边界条件

| 边界场景 | 测试覆盖情况 | 处理方式 |
|---------|-------------|---------|
| CSI 数据缓冲区溢出 | `test_buffer_management_handles_overflow` | 循环覆盖旧数据 |
| 相位数据 2π 跳变 | `test_unwrap_phase_removes_discontinuities` | numpy.unwrap |
| 网络连接超时 | `test_udp_timeout` | 超时异常抛出 |
| 无效 JWT 令牌 | `test_expired_token_rejection` | 401 Unauthorized |
| 速率限制触发 | `test_rate_limit_per_minute_exceeded` | 429 Too Many Requests |
| 空 CSI 数据 | `test_validate_empty_amplitude` | CSIValidationError |
| 硬件连接失败 | `test_connect_handles_connection_failure` | 重试机制 |

### 6.3 改进建议

#### 6.3.1 测试架构改进

1. **引入契约测试**
   ```python
   # 建议：增加 API 契约测试
   class TestAPIContract:
       """验证 API 响应格式契约"""
       def test_pose_response_schema(self):
           response = client.get("/pose/current")
           validate_schema(response.json(), PoseResponseSchema)
   ```

2. **增加模糊测试**
   ```python
   # 建议：引入 hypothesis 进行属性测试
   from hypothesis import given, strategies as st
   
   @given(st.lists(st.floats(), min_size=56, max_size=56))
   def test_phase_sanitizer_properties(phase_data):
       result = sanitizer.sanitize_phase(np.array(phase_data))
       assert result.shape == phase_data.shape
   ```

3. **测试数据工厂化**
   ```python
   # 建议：使用 factory_boy 替代手动 fixture
   class CSIDataFactory(factory.Factory):
       class Meta:
           model = CSIData
       amplitude = factory.LazyAttribute(lambda _: np.random.rand(3, 56))
       phase = factory.LazyAttribute(lambda _: np.random.rand(3, 56))
   ```

#### 6.3.2 性能测试改进

1. **真实硬件性能基准**
   - 建立真实 ESP32/Router 的性能基准测试
   - 使用 CI 中的专用硬件测试节点

2. **负载测试扩展**
   ```python
   # 建议：增加混沌测试
   class TestChaosEngineering:
       def test_random_network_partition(self):
           # 模拟随机网络分区
           pass
       
       def test_memory_pressure(self):
           # 在内存压力下测试系统稳定性
           pass
   ```

#### 6.3.3 覆盖率改进

| 模块 | 当前覆盖率 | 目标 | 改进措施 |
|-----|-----------|-----|---------|
| `csi_extractor.py` | ~85% | 95% | 增加 UDP 超时、解析错误路径测试 |
| `csi_processor.py` | ~80% | 95% | 增加异常处理、边界条件测试 |
| `phase_sanitizer.py` | ~90% | 98% | 增加自定义 unwrap 算法测试 |
| `api/routers/*.py` | ~70% | 90% | 增加错误响应、验证失败测试 |

#### 6.3.4 CI/CD 集成建议

```yaml
# 建议的 CI 测试流水线
stages:
  - unit_tests      # < 2分钟
  - integration_tests  # < 5分钟
  - performance_tests  # 记录基准
  - e2e_tests       # 完整场景
  - coverage_report # 覆盖率门禁

coverage_gate:
  script:
    - pytest --cov=v1/src --cov-fail-under=85
```

#### 6.3.5 测试数据管理

1. **测试数据版本化**
   - 将大型测试数据集（如 CSI 样本）分离到 LFS
   - 建立测试数据生成脚本

2. **确定性测试**
   ```python
   # 确保所有随机测试使用固定种子
   @pytest.fixture(autouse=True)
   def set_random_seed():
       np.random.seed(42)
       random.seed(42)
   ```

---

## 7. 附录：关键代码片段

### 7.1 CSI 数据验证逻辑

```python
# v1/src/hardware/csi_extractor.py:391-424
def validate_csi_data(self, csi_data: CSIData) -> bool:
    if csi_data.amplitude.size == 0:
        raise CSIValidationError("Empty amplitude data")
    if csi_data.phase.size == 0:
        raise CSIValidationError("Empty phase data")
    if csi_data.frequency <= 0:
        raise CSIValidationError("Invalid frequency")
    if csi_data.bandwidth <= 0:
        raise CSIValidationError("Invalid bandwidth")
    if csi_data.snr < -50 or csi_data.snr > 50:
        raise CSIValidationError("Invalid SNR value")
    return True
```

### 7.2 相位清洗流水线

```python
# v1/src/core/phase_sanitizer.py:266-297
def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
    self._total_processed += 1
    
    # 验证输入数据
    self.validate_phase_data(phase_data)
    
    # 应用完整清洗流水线
    sanitized_data = self.unwrap_phase(phase_data)
    sanitized_data = self.remove_outliers(sanitized_data)
    sanitized_data = self.smooth_phase(sanitized_data)
    sanitized_data = self.filter_noise(sanitized_data)
    
    return sanitized_data
```

### 7.3 测试中的 Mock 依赖注入

```python
# v1/tests/integration/test_api_endpoints.py:105-113
@pytest.fixture
def client(self, app, mock_pose_service, mock_stream_service, 
           mock_hardware_service, mock_user):
    app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
    app.dependency_overrides[get_stream_service] = lambda: mock_stream_service
    app.dependency_overrides[get_hardware_service] = lambda: mock_hardware_service
    app.dependency_overrides[get_current_user] = lambda: mock_user
    
    with TestClient(app) as client:
        yield client
```

---

## 8. 总结

`v1/tests` 目录构成了 WiFi-DensePose 项目的质量保证核心，采用分层测试架构覆盖从单元到端到端的完整测试范围。测试代码遵循 London School TDD 原则，强调行为驱动和可执行文档。

**关键优势**：
- 完善的硬件抽象，支持无硬件环境下的测试
- 丰富的测试夹具和模拟对象
- 性能基准测试和监控
- 跨平台兼容性测试

**主要改进空间**：
- 提升 API 路由测试覆盖率
- 引入契约测试和模糊测试
- 建立真实硬件性能基准
- 优化 CI/CD 测试流水线效率
