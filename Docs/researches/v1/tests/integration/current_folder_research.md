# v1/tests/integration 目录深度研究报告

## 1. 场景与职责

### 1.1 目录定位
`v1/tests/integration` 是 WiFi-DensePose 项目的**集成测试套件**，负责验证系统各组件之间的交互和端到端流程。与单元测试不同，集成测试关注：
- 多组件协作的正确性
- 数据流在管道中的完整性
- 外部依赖（数据库、硬件、网络）的交互
- 系统级性能和稳定性

### 1.2 测试范围
| 测试类别 | 覆盖场景 |
|---------|---------|
| API 集成 | RESTful 端点、请求/响应契约、认证授权 |
| 数据管道 | CSI 数据采集、处理、推理全流程 |
| 硬件集成 | WiFi 路由器通信、CSI 数据提取 |
| 实时流 | WebSocket 连接、帧广播、客户端管理 |
| 系统级 | 服务编排、数据库迁移、后台任务 |
| 平台特定 | Windows WiFi 感知实时测试 |

### 1.3 设计哲学（London School TDD）
测试文件普遍采用 **"should_fail_initially"** 命名模式，体现伦敦学派 TDD 原则：
- 先写失败的测试，定义期望行为
- 驱动实现代码以满足测试
- 测试即规格说明书

---

## 2. 功能点目的

### 2.1 测试文件功能矩阵

| 文件 | 核心功能 | 测试目的 |
|-----|---------|---------|
| `test_api_endpoints.py` | REST API 端点测试 | 验证健康检查、姿态估计、流控制等 HTTP 接口的可用性和契约正确性 |
| `test_authentication.py` | JWT 认证流程测试 | 验证令牌创建/验证/刷新、用户权限、区域/路由器访问控制 |
| `test_csi_pipeline.py` | CSI 数据处理管道测试 | 验证从硬件采集到相位清洗的完整数据处理链 |
| `test_full_system_integration.py` | 全系统集成测试 | 验证应用启动/关闭、数据库迁移、并发操作、资源管理 |
| `test_hardware_integration.py` | 硬件交互测试 | 验证路由器连接、CSI 采集、多路由器管理、配置管理 |
| `test_inference_pipeline.py` | 模型推理管道测试 | 验证 CSI→视觉特征→DensePose 输出的端到端推理 |
| `test_pose_pipeline.py` | 姿态估计管道测试 | 验证 CSI 处理→姿态估计→区域分配的完整流程 |
| `test_rate_limiting.py` | 限流机制测试 | 验证滑动窗口、令牌桶等限流策略的正确性 |
| `test_streaming_pipeline.py` | 实时流管道测试 | 验证流缓冲、帧处理、WebSocket 广播的性能和可靠性 |
| `test_websocket_streaming.py` | WebSocket 流测试 | 验证连接管理、消息处理、事件流、并发连接 |
| `test_windows_live_sensing.py` | Windows 实时感知测试 | 在真实 Windows WiFi 硬件上验证 RSSI 采集和分类 |
| `live_sense_monitor.py` | 实时监控工具 | 可运行的 CLI 工具，实时展示 WiFi 感知结果 |

### 2.2 关键功能详解

#### 2.2.1 API 端点测试 (`test_api_endpoints.py`)
```python
# 测试结构：使用 FastAPI TestClient 和依赖注入覆盖
class TestAPIEndpoints:
    - test_health_check_endpoint_should_fail_initially
    - test_readiness_check_endpoint_should_fail_initially
    - test_pose_current_endpoint_should_fail_initially
    - test_pose_analyze_endpoint_should_fail_initially
    - test_stream_start_endpoint_should_fail_initially
```

**关键验证点**：
- 依赖注入的 Mock 服务正确配置
- Pydantic 请求/响应模型验证
- 认证依赖的行为

#### 2.2.2 CSI 管道测试 (`test_csi_pipeline.py`)
**数据流验证**：
```
RouterInterface.connect() → CSIExtractor.extract_csi_data() → 
CSIProcessor.process_csi_batch() → PhaseSanitizer.sanitize_phase_batch()
```

**关键验证点**：
- 端到端数据流完整性
- 硬件连接失败处理
- 超时和格式错误处理
- 实时性能要求（<100ms）
- 并发处理能力

#### 2.2.3 推理管道测试 (`test_inference_pipeline.py`)
**神经网络管道**：
```
CSIProcessor → PhaseSanitizer → ModalityTranslationNetwork → DensePoseHead
```

**关键验证点**：
- 输出形状正确性（batch 维度保持）
- UV 坐标范围 [0,1]
- 梯度流在训练中的完整性
- 推理性能（<50ms/batch）
- 确定性输出（eval 模式）

#### 2.2.4 实时流测试 (`test_streaming_pipeline.py`)
**组件交互**：
```
MockStreamBuffer → MockStreamProcessor → MockWebSocketManager
```

**关键验证点**：
- 缓冲区溢出处理（丢帧统计）
- 端到端延迟（<200ms）
- 并发多流处理
- 客户端断开重连
- 内存压力下的稳定性

---

## 3. 具体技术实现

### 3.1 测试框架与工具

| 工具/库 | 用途 |
|--------|-----|
| `pytest` | 测试框架，支持异步测试 (`pytest.mark.asyncio`) |
| `pytest-asyncio` | 异步测试支持 |
| `fastapi.testclient.TestClient` | HTTP 端点测试 |
| `httpx.AsyncClient` | 异步 HTTP 客户端 |
| `unittest.mock` | Mock 对象和补丁 |
| `torch` | 神经网络推理验证 |
| `numpy` | 数值计算和数据验证 |
| `websockets` | WebSocket 客户端模拟 |

### 3.2 Mock 架构模式

#### 3.2.1 服务 Mock 模式
```python
# test_api_endpoints.py 中的典型模式
@pytest.fixture
def mock_pose_service():
    service = AsyncMock()
    service.health_check.return_value = {
        "status": "healthy",
        "message": "Service operational",
        "uptime_seconds": 3600.0,
        "metrics": {"processed_frames": 1000}
    }
    service.is_ready.return_value = True
    return service

@pytest.fixture
def client(self, app, mock_pose_service, ...):
    app.dependency_overrides[get_pose_service] = lambda: mock_pose_service
    with TestClient(app) as client:
        yield client
```

#### 3.2.2 硬件 Mock 模式
```python
# test_hardware_integration.py 中的 MockRouterInterface
class MockRouterInterface:
    def __init__(self, router_id: str, ip_address: str = "192.168.1.1"):
        self.router_id = router_id
        self.is_connected = False
        self.is_authenticated = False
        self.connection_attempts = 0
        # 模拟第一次连接失败（测试重试逻辑）
        
    async def connect(self) -> bool:
        self.connection_attempts += 1
        if self.connection_attempts == 1:
            return False  # 第一次失败
        await asyncio.sleep(0.1)
        self.is_connected = True
        return True
```

### 3.3 关键数据结构

#### 3.3.1 CSI 数据流
```python
# src/hardware/csi_extractor.py
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray          # Shape: (num_antennas, num_subcarriers)
    phase: np.ndarray              # Shape: (num_antennas, num_subcarriers)
    frequency: float               # Hz
    bandwidth: float               # Hz
    num_subcarriers: int
    num_antennas: int
    snr: float
    metadata: Dict[str, Any]
```

#### 3.3.2 姿态估计结果
```python
# test_pose_pipeline.py
@dataclass
class PoseResult:
    timestamp: datetime
    frame_id: str
    persons: List[Dict[str, Any]]  # 包含边界框、关键点、置信度
    zone_summary: Dict[str, int]   # 每个区域的人数统计
    processing_time_ms: float
    confidence_scores: List[float]
    metadata: Dict[str, Any]
```

#### 3.3.3 流帧结构
```python
# test_streaming_pipeline.py
@dataclass
class StreamFrame:
    frame_id: str
    timestamp: datetime
    router_id: str
    pose_data: Dict[str, Any]
    processing_time_ms: float
    quality_score: float
```

### 3.4 配置参数规范

#### 3.4.1 CSI 处理器配置
```python
mock_processor_config = {
    'window_size': 100,           # 处理窗口大小
    'overlap': 0.5,               # 窗口重叠率
    'filter_type': 'butterworth', # 滤波器类型
    'filter_order': 4,            # 滤波器阶数
    'cutoff_frequency': 50,       # 截止频率 (Hz)
    'normalization': 'minmax',    # 归一化方法
    'outlier_threshold': 3.0      # 异常值阈值
}
```

#### 3.4.2 相位清洗配置
```python
mock_sanitizer_config = {
    'unwrap_method': 'numpy',         # 相位解绕方法
    'smoothing_window': 5,            # 平滑窗口大小
    'outlier_threshold': 2.0,         # 异常值阈值
    'interpolation_method': 'linear', # 插值方法
    'phase_correction': True          # 是否启用相位校正
}
```

#### 3.4.3 模态转换网络配置
```python
mock_translation_config = {
    'input_channels': 6,              # CSI 通道数（3 天线 × 2 幅度/相位）
    'output_channels': 256,           # 视觉特征通道数
    'hidden_channels': [64, 128, 256],# 隐藏层通道数
    'kernel_sizes': [7, 5, 3],        # 卷积核大小
    'strides': [2, 2, 1],             # 步幅
    'dropout_rate': 0.1,
    'use_attention': True,
    'attention_heads': 8,
    'use_residual': True,
    'activation': 'relu',
    'normalization': 'batch'
}
```

### 3.5 限流算法实现

#### 3.5.1 滑动窗口限流
```python
class SlidingWindowLimiter:
    def check_limit(self, client_id: str) -> Dict[str, Any]:
        now = time.time()
        cutoff_time = now - self.window_size
        # 移除窗口外的旧请求
        self.request_times[client_id] = [
            req_time for req_time in self.request_times[client_id]
            if req_time > cutoff_time
        ]
        # 检查是否超过限制
        if len(self.request_times[client_id]) >= self.max_requests:
            return {"allowed": False, "retry_after": ...}
```

#### 3.5.2 令牌桶限流
```python
class TokenBucketLimiter:
    def check_limit(self, client_id: str) -> Dict[str, Any]:
        now = time.time()
        # 根据时间补充令牌
        time_elapsed = now - bucket["last_refill"]
        tokens_to_add = time_elapsed * self.refill_rate
        bucket["tokens"] = min(self.capacity, bucket["tokens"] + tokens_to_add)
        # 消费令牌
        if bucket["tokens"] < 1:
            return {"allowed": False, ...}
        bucket["tokens"] -= 1
        return {"allowed": True, ...}
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件 → 被测代码映射

| 测试文件 | 被测代码路径 | 关键类/函数 |
|---------|------------|-----------|
| `test_api_endpoints.py` | `src/api/routers/health.py` | `health_check()`, `readiness_check()` |
| | `src/api/routers/pose.py` | `get_current_pose_estimation()`, `analyze_pose_data()` |
| | `src/api/routers/stream.py` | `get_stream_status()`, `start_streaming()` |
| | `src/api/dependencies.py` | `get_pose_service()`, `get_current_user()` |
| `test_authentication.py` | `src/api/dependencies.py` | `get_current_user()`, `require_permission()` |
| | `src/api/middleware/auth.py` | JWT 验证逻辑 |
| `test_csi_pipeline.py` | `src/core/csi_processor.py` | `CSIProcessor.process_csi_batch()` |
| | `src/core/phase_sanitizer.py` | `PhaseSanitizer.sanitize_phase_batch()` |
| | `src/hardware/router_interface.py` | `RouterInterface.connect()` |
| | `src/hardware/csi_extractor.py` | `CSIExtractor.extract_csi_data()` |
| `test_inference_pipeline.py` | `src/models/modality_translation.py` | `ModalityTranslationNetwork.forward()` |
| | `src/models/densepose_head.py` | `DensePoseHead.forward()`, `compute_total_loss()` |
| `test_pose_pipeline.py` | `src/services/pose_service.py` | `PoseService.estimate_poses()` |
| `test_streaming_pipeline.py` | `src/services/stream_service.py` | `StreamService.start()`, `broadcast_frame()` |
| | `src/api/websocket/connection_manager.py` | `ConnectionManager.broadcast()` |
| `test_websocket_streaming.py` | `src/api/websocket/connection_manager.py` | `ConnectionManager.connect()`, `disconnect()` |
| | `src/api/routers/stream.py` | `websocket_pose_stream()` |
| `test_windows_live_sensing.py` | `src/sensing/rssi_collector.py` | `WindowsWifiCollector.collect_once()` |
| | `src/sensing/feature_extractor.py` | `RssiFeatureExtractor.extract()` |
| | `src/sensing/classifier.py` | `PresenceClassifier.classify()` |
| `test_full_system_integration.py` | `src/services/orchestrator.py` | `ServiceOrchestrator.initialize()`, `start()` |
| | `src/database/connection.py` | `DatabaseManager.initialize()` |

### 4.2 核心管道数据流

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CSI 数据处理管道                                  │
├─────────────────────────────────────────────────────────────────────────┤
│  test_csi_pipeline.py                                                   │
│     ↓                                                                   │
│  RouterInterface (src/hardware/router_interface.py:22)                  │
│     ↓ SSH/异步连接                                                       │
│  CSIExtractor (src/hardware/csi_extractor.py:277)                       │
│     ↓ 原始字节 → CSIData                                                 │
│  CSIProcessor (src/core/csi_processor.py:49)                            │
│     ↓ 预处理 → 特征提取 → 人体检测                                         │
│  PhaseSanitizer (src/core/phase_sanitizer.py:15)                        │
│     ↓ 相位解绕 → 异常值移除 → 平滑                                         │
│  输出: 清洗后的 CSI 特征                                                  │
└─────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                         模型推理管道                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  test_inference_pipeline.py                                             │
│     ↓                                                                   │
│  ModalityTranslationNetwork (src/models/modality_translation.py:14)    │
│     ↓ Conv2d → BatchNorm → ReLU → Attention                             │
│  DensePoseHead (src/models/densepose_head.py:14)                        │
│     ↓ 分割头 + UV 回归头                                                  │
│  输出: {'segmentation': Tensor, 'uv_coordinates': Tensor}               │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 WebSocket 实时流架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      WebSocket 流架构                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Client ←──→ ConnectionManager (src/api/websocket/connection_manager)  │
│                  ↑                                                      │
│  test_websocket_streaming.py → MockWebSocket                           │
│                  ↑                                                      │
│  PoseStreamHandler (src/api/websocket/pose_stream.py)                  │
│                  ↑                                                      │
│  StreamService (src/services/stream_service.py)                        │
│                  ↑                                                      │
│  test_streaming_pipeline.py → MockStreamBuffer                         │
│                  ↑                                                      │
│  MockStreamProcessor                                                   │
│                  ↑                                                      │
│  PoseService (src/services/pose_service.py)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖清单

| 依赖类别 | 具体依赖 | 用途 |
|---------|---------|-----|
| **硬件** | WiFi 路由器 (Atheros/ESP32) | CSI 数据源 |
| | Windows WiFi 接口 | RSSI 采集 (ADR-013) |
| **数据库** | PostgreSQL/SQLite | 数据持久化 |
| | Redis | 缓存、消息队列 |
| **网络** | SSH (asyncssh) | 路由器远程管理 |
| | UDP Socket | ESP32 CSI 数据接收 |
| | WebSocket | 实时流传输 |
| **ML/DL** | PyTorch | 神经网络推理 |
| | NumPy/SciPy | 信号处理 |
| **系统** | netsh (Windows) | WiFi 状态查询 |
| | /proc/net/wireless (Linux) | RSSI 读取 |

### 5.2 测试隔离策略

#### 5.2.1 数据库隔离
```python
# test_full_system_integration.py
@pytest.fixture
async def settings(self):
    settings = get_settings()
    settings.environment = "test"
    settings.database_url = "sqlite+aiosqlite:///test_integration.db"
    settings.redis_enabled = False  # 禁用 Redis
    return settings
```

#### 5.2.2 硬件隔离
- 使用 `MockRouterInterface` 替代真实 SSH 连接
- 使用 `SimulatedCollector` 替代真实 WiFi 采集
- 使用预设的 `mock_raw_csi_data` 替代硬件数据

#### 5.2.3 网络隔离
- WebSocket 测试使用 `MockWebSocket` 类
- HTTP 测试使用 `TestClient` 和 `httpx.AsyncClient`
- 所有外部 HTTP 调用使用 `respx` 或 `responses` mock

### 5.3 平台特定测试

#### 5.3.1 Windows 实时测试 (`test_windows_live_sensing.py`)
```python
# 平台检测和跳过逻辑
_IS_WINDOWS = platform.system() == "Windows"

def _wifi_connected() -> bool:
    if not _IS_WINDOWS:
        return False
    r = subprocess.run(
        ["netsh", "wlan", "show", "interfaces"],
        capture_output=True, text=True, timeout=5,
    )
    return "connected" in r.stdout.lower()

pytestmark = pytest.mark.skipif(
    not (_IS_WINDOWS and _wifi_connected()),
    reason="Requires Windows with connected WiFi",
)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖风险
| 风险点 | 影响 | 缓解措施 |
|-------|-----|---------|
| 硬件依赖测试仅在特定环境运行 | 硬件集成问题可能延迟发现 | 增加硬件在环 (HIL) CI 流水线 |
| Mock 行为与真实硬件差异 | 生产环境问题无法复现 | 定期使用真实硬件运行完整测试套件 |
| 神经网络测试使用随机输入 | 无法捕获真实数据分布问题 | 添加基于真实 CSI 样本的回归测试 |

#### 6.1.2 性能测试局限
```python
# 当前性能测试使用固定阈值
assert processing_time < 0.1  # 100ms

# 问题：
# 1. 未考虑硬件差异
# 2. 未建立性能基线跟踪
# 3. 缺少统计显著性（单次测量）
```

#### 6.1.3 并发测试不足
- 当前并发测试使用 `asyncio.gather()` 模拟，但缺乏：
  - 真实负载下的资源竞争测试
  - 数据库连接池耗尽场景
  - WebSocket 连接数上限测试

### 6.2 边界条件

#### 6.2.1 已处理的边界
| 边界条件 | 处理方式 |
|---------|---------|
| CSI 数据为空/损坏 | `CSIValidationError` 异常 |
| 路由器连接超时 | 重试机制 + 指数退避 |
| WebSocket 客户端断开 | 异常捕获 + 连接清理 |
| 缓冲区溢出 | 丢帧统计 + 速率控制 |
| 无效 JWT 令牌 | 401/403 HTTP 响应 |

#### 6.2.2 未处理的边界
- 长时间运行后的内存泄漏（需要 soak testing）
- 极端网络延迟下的行为
- 数据库连接池耗尽后的降级策略

### 6.3 改进建议

#### 6.3.1 测试基础设施改进
```python
# 建议 1：添加性能基线跟踪
@pytest.mark.benchmark
async def test_inference_performance_baseline():
    """跟踪推理性能回归"""
    baseline = load_baseline("inference_latency.json")
    current = measure_inference_latency()
    
    # 允许 10% 回归
    assert current.p95 < baseline.p95 * 1.1, "Performance regression detected"
```

```python
# 建议 2：添加混沌测试
@pytest.mark.chaos
async def test_streaming_under_network_partition():
    """模拟网络分区下的流行为"""
    with network_partition(duration=5.0):
        await streaming_pipeline.start()
        # 验证恢复能力
```

#### 6.3.2 测试数据管理
```python
# 建议 3：使用真实 CSI 样本进行回归测试
CSI_SAMPLES_PATH = Path(__file__).parent / "fixtures" / "real_csi_samples.pkl"

@pytest.fixture
def real_csi_sample():
    with open(CSI_SAMPLES_PATH, "rb") as f:
        return pickle.load(f)

def test_inference_with_real_data(real_csi_sample):
    result = inference_pipeline(real_csi_sample)
    assert result["segmentation"].shape == expected_shape
```

#### 6.3.3 持续集成优化
| 改进项 | 优先级 | 实施建议 |
|-------|-------|---------|
| 硬件在环测试 | 高 | 配置 ESP32 测试节点，通过串口/USB 连接 CI runner |
| 性能基准跟踪 | 中 | 使用 `pytest-benchmark` 生成趋势图 |
| 变异测试 | 低 | 使用 `mutmut` 评估测试有效性 |
| 契约测试 | 中 | 使用 `pact` 验证 API 消费者契约 |

#### 6.3.4 代码质量改进
```python
# 建议 4：统一测试夹具管理
# 当前问题：各测试文件重复定义类似的 mock 配置
# 建议：创建共享 fixtures 模块

# tests/conftest.py
@pytest.fixture(scope="session")
def csi_pipeline_config():
    return {
        "processor": {...},
        "sanitizer": {...},
        "extractor": {...}
    }
```

### 6.4 技术债务跟踪

| 债务项 | 位置 | 影响 | 建议解决方式 |
|-------|-----|-----|------------|
| Mock CSI 数据硬编码 | `test_csi_pipeline.py:80` | 测试脆弱 | 使用数据生成器 |
| 固定延迟断言 | `test_pose_pipeline.py:453` | 在慢机器上 flaky | 使用相对性能指标 |
| 重复的路由器配置 | 多个文件 | 维护困难 | 提取共享配置类 |
| 缺少负面测试 | 认证测试 | 安全漏洞 | 添加模糊测试 |

---

## 7. 附录

### 7.1 文件清单

```
v1/tests/integration/
├── __init__.py                          # 包初始化
├── live_sense_monitor.py                # 实时监控 CLI 工具 (113 行)
├── test_api_endpoints.py                # API 端点测试 (338 行)
├── test_authentication.py               # 认证授权测试 (571 行)
├── test_csi_pipeline.py                 # CSI 管道测试 (353 行)
├── test_full_system_integration.py      # 全系统集成测试 (447 行)
├── test_hardware_integration.py         # 硬件集成测试 (663 行)
├── test_inference_pipeline.py           # 推理管道测试 (459 行)
├── test_pose_pipeline.py                # 姿态管道测试 (577 行)
├── test_rate_limiting.py                # 限流测试 (565 行)
├── test_streaming_pipeline.py           # 流管道测试 (729 行)
├── test_websocket_streaming.py          # WebSocket 测试 (419 行)
└── test_windows_live_sensing.py         # Windows 实时测试 (156 行)

总计：约 5,390 行测试代码
```

### 7.2 依赖代码清单

```
v1/src/
├── api/
│   ├── dependencies.py                  # 467 行
│   ├── routers/
│   │   ├── health.py                    # 421 行
│   │   ├── pose.py                      # 420 行
│   │   └── stream.py                    # 465 行
│   └── websocket/
│       └── connection_manager.py        # 461 行
├── core/
│   ├── csi_processor.py                 # 467 行
│   └── phase_sanitizer.py               # 347 行
├── hardware/
│   ├── csi_extractor.py                 # 516 行
│   └── router_interface.py              # 241 行
├── models/
│   ├── densepose_head.py                # 279 行
│   └── modality_translation.py          # 301 行
├── sensing/
│   ├── backend.py                       # 165 行
│   ├── classifier.py                    # 201 行
│   ├── feature_extractor.py             # 331 行
│   └── rssi_collector.py                # 843 行
├── database/
│   └── connection.py                    # 640 行
└── services/
    └── orchestrator.py                  # 395 行
```

### 7.3 测试执行命令

```bash
# 运行所有集成测试
pytest v1/tests/integration -v

# 运行特定测试文件
pytest v1/tests/integration/test_csi_pipeline.py -v

# 运行 Windows 实时测试（需要 Windows + WiFi）
pytest v1/tests/integration/test_windows_live_sensing.py -v -s

# 运行性能测试
pytest v1/tests/integration/test_inference_pipeline.py::TestInferencePipeline::test_inference_pipeline_performance_benchmarking -v

# 生成覆盖率报告
pytest v1/tests/integration --cov=v1/src --cov-report=html
```

---

*文档生成时间: 2026-04-05*
*研究范围: v1/tests/integration 目录及其直接依赖*
*执行器: kimi (k2p5)*
