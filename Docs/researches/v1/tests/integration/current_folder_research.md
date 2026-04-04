# v1/tests/integration 深度研究文档

## 1. 场景与职责

### 1.1 目录定位
`v1/tests/integration` 是 WiFi-DensePose 项目的集成测试目录，负责验证系统各组件之间的协同工作能力。该目录采用 **London School TDD（测试驱动开发）** 方法论，测试用例设计为"should fail initially"模式，即测试先写，驱动实现。

### 1.2 核心职责
- **端到端流程验证**：验证从 CSI 数据采集到 DensePose 输出的完整 pipeline
- **组件间契约测试**：验证 RouterInterface → CSIExtractor → CSIProcessor → PhaseSanitizer → ModalityTranslationNetwork → DensePoseHead 的数据流
- **外部依赖集成**：验证与真实/模拟硬件、数据库、WebSocket 服务的集成
- **性能基准测试**：验证实时处理性能（<50ms inference, >5 FPS throughput）
- **错误恢复测试**：验证系统在硬件故障、网络中断时的容错能力

### 1.3 测试范围边界
| 范围类型 | 包含内容 | 排除内容 |
|---------|---------|---------|
| 包含 | 多组件集成、API 端到端、硬件模拟、流式处理 | 单单元逻辑（在 v1/tests/unit/）|
| 包含 | Mock 外部服务（Router、WebSocket）| 真实硬件依赖（除 Windows Live Sensing）|
| 包含 | 内存/性能压力测试 | 生产环境部署测试 |

---

## 2. 功能点目的

### 2.1 测试文件功能矩阵

| 测试文件 | 核心功能 | 测试目的 | 对应被测组件 |
|---------|---------|---------|-------------|
| `test_api_endpoints.py` | REST API 集成测试 | 验证 Health/Pose/Stream 端点的依赖注入、错误处理、认证流程 | `src/api/routers/*`, `src/api/dependencies.py` |
| `test_authentication.py` | JWT 认证集成 | 验证 JWT 创建/验证/刷新、权限检查、Zone/Router 访问控制 | `src/middleware/auth.py`, `src/api/middleware/auth.py` |
| `test_csi_pipeline.py` | CSI 处理 Pipeline | 验证 CSI 数据从采集到处理的端到端流程 | `src/core/csi_processor.py`, `src/core/phase_sanitizer.py`, `src/hardware/*` |
| `test_full_system_integration.py` | 全系统集成 | 验证应用启动/关闭、数据库集成、后台任务、并发操作 | `src/app.py`, `src/database/connection.py`, `src/services/orchestrator.py` |
| `test_hardware_integration.py` | 硬件集成 | 验证多路由器管理、CSI 采集、配置管理、错误恢复 | `src/hardware/router_interface.py`, `src/hardware/csi_extractor.py` |
| `test_inference_pipeline.py` | 推理 Pipeline | 验证 CSI → Visual Features → DensePose 的端到端推理 | `src/models/modality_translation.py`, `src/models/densepose_head.py` |
| `test_pose_pipeline.py` | 姿态估计 Pipeline | 验证 CSI → Features → Pose → Zone Assignment 完整流程 | `src/core/csi_processor.py`, `src/services/pose_service.py` |
| `test_rate_limiting.py` | 限流功能 | 验证请求限流、令牌桶/滑动窗口算法、中间件集成 | `src/middleware/rate_limit.py`, `src/api/middleware/rate_limit.py` |
| `test_streaming_pipeline.py` | 流式处理 | 验证实时流缓冲、帧处理、WebSocket 广播、背压处理 | `src/api/websocket/*`, `src/services/stream_service.py` |
| `test_websocket_streaming.py` | WebSocket 流 | 验证 WebSocket 连接管理、消息协议、并发连接处理 | `src/api/websocket/connection_manager.py` |
| `test_windows_live_sensing.py` | Windows 实机测试 | 在真实 Windows WiFi 硬件上验证 RSSI 采集与分类 | `src/sensing/rssi_collector.py`, `src/sensing/classifier.py` |
| `live_sense_monitor.py` | 实时监控工具 | 交互式 CLI 工具，实时显示 RSSI 采集与 presence/motion 检测结果 | `src/sensing/*` |

### 2.2 关键测试场景

#### 2.2.1 CSI Pipeline 场景 (`test_csi_pipeline.py`)
```python
# 核心测试场景
1. test_end_to_end_csi_pipeline_processes_data_correctly
   - 输入: mock_raw_csi_data (complex 数组, shape: [batch, antennas, subcarriers, time])
   - 流程: Router.connect() → Extractor.extract() → Processor.process() → Sanitizer.sanitize()
   - 断言: 输出非空、数据类型正确、形状保持

2. test_pipeline_handles_hardware_connection_failure
   - 模拟路由器连接失败，验证异常处理

3. test_pipeline_performance_meets_real_time_requirements
   - 断言处理时间 < 100ms
```

#### 2.2.2 Inference Pipeline 场景 (`test_inference_pipeline.py`)
```python
# 核心测试场景
1. test_end_to_end_inference_pipeline_produces_valid_output
   - 输入: mock_raw_csi_input (np.random.randn + 1j * np.random.randn)
   - 流程: CSIProcessor → PhaseSanitizer → ModalityTranslationNetwork → DensePoseHead
   - 断言: 
     - segmentation shape: [batch, 25, H, W] (24 parts + background)
     - uv_coordinates shape: [batch, 2, H, W]
     - UV values in [0, 1]

2. test_inference_pipeline_performance_benchmarking
   - 断言 inference time < 50ms for batch=4

3. test_inference_pipeline_maintains_gradient_flow_during_training
   - 验证反向传播梯度存在且非零
```

#### 2.2.3 Streaming Pipeline 场景 (`test_streaming_pipeline.py`)
```python
# 核心测试场景
1. test_end_to_end_streaming
   - 组件: MockStreamBuffer → MockStreamProcessor → MockWebSocketManager
   - 验证帧流转、客户端广播、统计信息收集

2. test_pipeline_performance
   - 断言 throughput > 10 FPS
   - 断言 drop rate < 10%

3. test_pipeline_error_recovery
   - 模拟 50% 错误率，验证 pipeline 继续运行
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSI 数据流结构
```python
# src/hardware/csi_extractor.py
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray          # shape: (num_antennas, num_subcarriers)
    phase: np.ndarray              # shape: (num_antennas, num_subcarriers)
    frequency: float               # Hz
    bandwidth: float               # Hz
    num_subcarriers: int
    num_antennas: int
    snr: float
    metadata: Dict[str, Any]

# src/core/csi_processor.py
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

@dataclass
class HumanDetectionResult:
    human_detected: bool
    confidence: float
    motion_score: float
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

#### 3.1.2 流式帧结构
```python
# test_streaming_pipeline.py
@dataclass
class StreamFrame:
    frame_id: str
    timestamp: datetime
    router_id: str
    pose_data: Dict[str, Any]      # {persons: [], zone_summary: {}}
    processing_time_ms: float
    quality_score: float
```

#### 3.1.3 RSSI 采样结构
```python
# src/sensing/rssi_collector.py
@dataclass(frozen=True)
class WifiSample:
    timestamp: float               # UNIX epoch seconds
    rssi_dbm: float                # -100 to 0
    noise_dbm: float
    link_quality: float            # 0-1 normalized
    tx_bytes: int
    rx_bytes: int
    retry_count: int
    interface: str
```

### 3.2 关键处理流程

#### 3.2.1 CSI Processing Pipeline
```
Raw CSI Data (complex [batch, antennas, subcarriers, time])
    ↓
CSIProcessor.preprocess_csi_batch()
    ├── _remove_noise()          # 基于 noise_threshold 掩码
    ├── _apply_windowing()       # Hamming window
    └── _normalize_amplitude()   # unit variance
    ↓
CSIProcessor.process_csi_batch()
    ├── _extract_amplitude_features()    # mean, variance
    ├── _extract_phase_features()        # phase difference
    ├── _extract_correlation_features()  # antenna correlation
    └── _extract_doppler_features()      # FFT on phase_cache
    ↓
PhaseSanitizer.sanitize_phase_batch()
    ├── unwrap_phase()           # numpy/scipy/custom
    ├── remove_outliers()        # Z-score > threshold
    ├── smooth_phase()           # moving average
    └── filter_noise()           # Butterworth low-pass
    ↓
Processed Tensor (torch.Tensor)
```

#### 3.2.2 Inference Pipeline
```
Processed CSI Tensor [batch, channels, height, width]
    ↓
ModalityTranslationNetwork.forward()
    ├── encode()                 # Conv2d + BatchNorm + ReLU + Dropout
    │   └── 输出多尺度特征列表
    ├── attention (optional)     # MultiheadAttention
    └── decode()                 # ConvTranspose2d upsampling
    ↓
Visual Features [batch, 256, H, W]
    ↓
DensePoseHead.forward()
    ├── shared_conv()            # 共享特征处理
    ├── segmentation_head()      # 身体部位分类 (25 classes)
    └── uv_regression_head()     # UV 坐标回归 (2 channels)
    ↓
Output Dict:
    ├── segmentation: [batch, 25, H, W]
    └── uv_coordinates: [batch, 2, H, W] (sigmoid normalized)
```

#### 3.2.3 WebSocket Streaming Protocol
```python
# 连接建立
Client → Server: WebSocket connect /ws/pose?zone_ids=zone1,zone2&min_confidence=0.7
Server → Client: {"type": "connection_established", "client_id": "...", "config": {...}}

# 心跳
Client → Server: {"type": "ping"}
Server → Client: {"type": "pong", "timestamp": "..."}

# 配置更新
Client → Server: {"type": "update_config", "config": {"max_fps": 15}}
Server → Client: {"type": "config_updated", "config": {...}}

# 数据流
Server → Client: {
    "type": "pose_update",
    "frame_id": "...",
    "timestamp": "...",
    "router_id": "...",
    "pose_data": {"persons": [...], "zone_summary": {...}},
    "processing_time_ms": 45.2,
    "quality_score": 0.92
}
```

### 3.3 配置参数规范

#### 3.3.1 CSI Processor 配置
```python
mock_processor_config = {
    'window_size': 100,           # 处理窗口大小
    'overlap': 0.5,               # 窗口重叠率
    'filter_type': 'butterworth',
    'filter_order': 4,
    'cutoff_frequency': 50,       # Hz
    'normalization': 'minmax',
    'outlier_threshold': 3.0,     # Z-score threshold
    'sampling_rate': 1000,        # Hz
    'noise_threshold': -80,       # dBm
    'human_detection_threshold': 0.8,
    'smoothing_factor': 0.9,
    'max_history_size': 500,
    'doppler_window': 64,         # Doppler FFT 窗口
}
```

#### 3.3.2 Phase Sanitizer 配置
```python
mock_sanitizer_config = {
    'unwrapping_method': 'numpy',  # 'numpy' | 'scipy' | 'custom'
    'smoothing_window': 5,
    'outlier_threshold': 2.0,
    'interpolation_method': 'linear',
    'phase_correction': True,
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': False,
    'noise_threshold': 0.05,
    'phase_range': (-np.pi, np.pi),
}
```

#### 3.3.3 Modality Translation Network 配置
```python
mock_translation_config = {
    'input_channels': 6,           # 通常是 amplitude + phase
    'output_channels': 256,        # DensePoseHead 输入通道
    'hidden_channels': [64, 128, 256],
    'kernel_sizes': [7, 5, 3],
    'strides': [2, 2, 1],
    'dropout_rate': 0.1,
    'use_attention': True,
    'attention_heads': 8,
    'use_residual': True,
    'activation': 'relu',          # 'relu' | 'leaky_relu' | 'gelu'
    'normalization': 'batch',      # 'batch' | 'instance' | 'layer'
}
```

#### 3.3.4 DensePose Head 配置
```python
mock_densepose_config = {
    'input_channels': 256,
    'num_body_parts': 24,          # DensePose 标准部位数
    'num_uv_coordinates': 2,
    'hidden_channels': [128, 64],
    'kernel_size': 3,
    'padding': 1,
    'dropout_rate': 0.1,
    'use_deformable_conv': False,
    'use_fpn': True,               # Feature Pyramid Network
    'fpn_levels': [2, 3, 4, 5],
    'output_stride': 4,
}
```

### 3.4 Mock 实现机制

#### 3.4.1 MockRouterInterface (`test_hardware_integration.py`)
```python
class MockRouterInterface:
    def __init__(self, router_id: str, ip_address: str = "192.168.1.1"):
        self.connection_attempts = 0
        self.firmware_version = "1.2.3"
        self.capabilities = ["csi", "beamforming", "mimo"]
    
    async def connect(self) -> bool:
        # 模拟连接失败（第一次）→ 成功（第二次）
        self.connection_attempts += 1
        if self.connection_attempts == 1:
            return False
        self.is_connected = True
        return True
    
    async def start_csi_streaming(self, config: Dict[str, Any]) -> bool:
        # 初始实现返回 False，驱动实现
        return False
```

#### 3.4.2 MockWiFiRouter (`v1/tests/mocks/hardware_mocks.py`)
```python
class MockWiFiRouter:
    def __init__(self, config: RouterConfig):
        self.error_rate = 0.01        # 1% 错误率模拟
        self.latency_ms = 5.0
        self.csi_data_buffer = []
        self.callbacks = {
            "on_status_change": [],
            "on_csi_data": [],
            "on_error": []
        }
    
    def _generate_csi_sample(self) -> Dict[str, Any]:
        # 基于信号质量添加噪声
        amplitude = np.random.uniform(0.2, 0.8, (n_ant, n_sc))
        if self.signal_quality == SignalQuality.POOR:
            noise_level = 0.3
        # ... 噪声添加逻辑
        
        # 模拟丢包
        if random.random() < self.error_rate:
            corruption_mask = np.random.random(amplitude.shape) < 0.1
            amplitude[corruption_mask] = 0
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件 → 被测代码映射

```
v1/tests/integration/
├── test_api_endpoints.py
│   └── 依赖 → src/api/routers/health.py
│   └── 依赖 → src/api/routers/pose.py
│   └── 依赖 → src/api/routers/stream.py
│   └── 依赖 → src/api/dependencies.py
│
├── test_authentication.py
│   └── 依赖 → src/middleware/auth.py
│   └── 依赖 → src/api/middleware/auth.py
│
├── test_csi_pipeline.py
│   └── 依赖 → src/core/csi_processor.py (CSIProcessor)
│   └── 依赖 → src/core/phase_sanitizer.py (PhaseSanitizer)
│   └── 依赖 → src/hardware/router_interface.py (RouterInterface)
│   └── 依赖 → src/hardware/csi_extractor.py (CSIExtractor)
│
├── test_full_system_integration.py
│   └── 依赖 → src/app.py
│   └── 依赖 → src/config/settings.py
│   └── 依赖 → src/database/connection.py
│   └── 依赖 → src/services/orchestrator.py
│   └── 依赖 → src/tasks/cleanup.py
│   └── 依赖 → src/tasks/monitoring.py
│   └── 依赖 → src/tasks/backup.py
│
├── test_hardware_integration.py
│   └── 依赖 → src/hardware/router_interface.py
│   └── 依赖 → src/hardware/csi_extractor.py
│   └── 使用 → v1/tests/mocks/hardware_mocks.py (MockWiFiRouter, MockRouterNetwork)
│
├── test_inference_pipeline.py
│   └── 依赖 → src/core/csi_processor.py
│   └── 依赖 → src/core/phase_sanitizer.py
│   └── 依赖 → src/models/modality_translation.py (ModalityTranslationNetwork)
│   └── 依赖 → src/models/densepose_head.py (DensePoseHead)
│
├── test_pose_pipeline.py
│   └── 依赖 → src/core/csi_processor.py
│   └── 依赖 → src/services/pose_service.py
│
├── test_rate_limiting.py
│   └── 依赖 → src/middleware/rate_limit.py
│   └── 依赖 → src/api/middleware/rate_limit.py
│
├── test_streaming_pipeline.py
│   └── 依赖 → src/api/websocket/pose_stream.py
│   └── 依赖 → src/services/stream_service.py
│
├── test_websocket_streaming.py
│   └── 依赖 → src/api/websocket/connection_manager.py
│   └── 依赖 → websockets 库
│
├── test_windows_live_sensing.py
│   └── 依赖 → src/sensing/rssi_collector.py (WindowsWifiCollector)
│   └── 依赖 → src/sensing/feature_extractor.py (RssiFeatureExtractor)
│   └── 依赖 → src/sensing/classifier.py (PresenceClassifier)
│   └── 依赖 → src/sensing/backend.py (CommodityBackend)
│
└── live_sense_monitor.py (可执行脚本)
    └── 依赖 → src/sensing/rssi_collector.py
    └── 依赖 → src/sensing/feature_extractor.py
    └── 依赖 → src/sensing/classifier.py
```

### 4.2 核心被测代码路径

| 组件 | 文件路径 | 核心类/函数 |
|-----|---------|------------|
| CSI 处理 | `v1/src/core/csi_processor.py` | `CSIProcessor`, `CSIFeatures`, `HumanDetectionResult` |
| 相位处理 | `v1/src/core/phase_sanitizer.py` | `PhaseSanitizer`, `unwrap_phase`, `remove_outliers` |
| 硬件接口 | `v1/src/hardware/router_interface.py` | `RouterInterface`, `RouterConnectionError` |
| CSI 提取 | `v1/src/hardware/csi_extractor.py` | `CSIExtractor`, `ESP32CSIParser`, `ESP32BinaryParser` |
| 模态转换 | `v1/src/models/modality_translation.py` | `ModalityTranslationNetwork`, `encode`, `decode` |
| DensePose | `v1/src/models/densepose_head.py` | `DensePoseHead`, `segmentation_head`, `uv_regression_head` |
| RSSI 采集 | `v1/src/sensing/rssi_collector.py` | `WindowsWifiCollector`, `LinuxWifiCollector`, `SimulatedCollector` |
| 特征提取 | `v1/src/sensing/feature_extractor.py` | `RssiFeatureExtractor`, `RssiFeatures` |
| 分类器 | `v1/src/sensing/classifier.py` | `PresenceClassifier`, `MotionLevel`, `SensingResult` |

### 4.3 测试固件与工具

| 文件 | 用途 |
|-----|------|
| `v1/tests/fixtures/api_client.py` | MockAPIClient, MockWebSocketClient, APITestClient 实现 |
| `v1/tests/fixtures/csi_data.py` | CSIDataGenerator - 生成逼真 CSI 测试数据 |
| `v1/tests/mocks/hardware_mocks.py` | MockWiFiRouter, MockRouterNetwork, MockSensorArray |

---

## 5. 依赖与外部交互

### 5.1 第三方库依赖

```python
# 核心依赖 (来自 pyproject.toml 或代码分析)
numpy          # CSI 数据矩阵运算
scipy          # signal.windows.hamming, signal.butter, fft
torch          # ModalityTranslationNetwork, DensePoseHead
pytest         # 测试框架
pytest-asyncio # 异步测试支持
fastapi        # API 测试客户端
httpx          # 异步 HTTP 客户端
websockets     # WebSocket 测试
jwt            # 认证测试
asyncssh       # Router SSH 连接
aiohttp        # Mock API 客户端
```

### 5.2 外部服务交互

| 服务类型 | 交互方式 | 测试处理 |
|---------|---------|---------|
| WiFi Router (SSH) | asyncssh.connect() | MockRouterInterface 模拟 |
| CSI Hardware (UDP) | asyncio DatagramProtocol | Mock 数据生成器 |
| Database (SQLite/PostgreSQL) | SQLAlchemy async | 使用 sqlite+aiosqlite 内存模式 |
| WebSocket Client | websockets 库 | MockWebSocket 类 |
| Windows netsh | subprocess.run() | 条件跳过（非 Windows） |
| macOS CoreWLAN | Swift 二进制 + subprocess | 条件跳过（非 macOS） |

### 5.3 平台特定代码

```python
# test_windows_live_sensing.py
_IS_WINDOWS = platform.system() == "Windows"

pytestmark = pytest.mark.skipif(
    not (_IS_WINDOWS and _wifi_connected()),
    reason="Requires Windows with connected WiFi",
)

# 平台适配逻辑在 rssi_collector.py
def create_collector(preferred="auto", ...):
    if system == "Linux":
        return LinuxWifiCollector(...)
    elif system == "Windows":
        return WindowsWifiCollector(...)
    elif system == "Darwin":
        return MacosWifiCollector(...)
    else:
        return SimulatedCollector(...)  # 降级方案
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

| 风险类别 | 具体描述 | 影响等级 |
|---------|---------|---------|
| **Mock 漂移** | 测试大量使用 Mock，可能与真实硬件行为不一致 | 高 |
| **性能测试不稳定** | 性能测试依赖执行环境，CI 中可能不稳定 | 中 |
| **平台覆盖不足** | Windows/macOS 实机测试仅在对应平台运行 | 中 |
| **硬编码配置** | 多处配置硬编码，未集中管理 | 低 |
| **异步竞争条件** | 并发测试可能存在时序依赖 | 中 |

### 6.2 边界条件

```python
# 1. CSI 数据边界
test_pipeline_handles_different_data_sizes:
    - small_data: shape (1, 3, 56, 50)
    - large_data: shape (20, 3, 56, 200)
    - 验证内存使用和批处理能力

# 2. 缓冲区边界
test_buffer_overflow_handling:
    - max_size=2 的缓冲区接收 3 个帧
    - 验证 drop_rate 统计正确

# 3. 限流边界
test_rate_limit_per_minute_exceeded:
    - requests_per_minute=5
    - 第 6 个请求应被拒绝

# 4. 网络超时边界
test_hardware_timeout_handling:
    - 2 秒操作，1 秒超时
    - 验证 asyncio.TimeoutError 处理
```

### 6.3 改进建议

#### 6.3.1 测试架构改进
```python
# 建议 1: 引入契约测试 (Pact)
# 当前: 纯 Mock 测试
# 改进: 使用 Pact 验证服务间契约

# 建议 2: 性能测试隔离
# 当前: 性能阈值硬编码在测试中
# 改进: 使用 pytest-benchmark，建立性能基线

# 建议 3: 硬件在环测试
# 当前: 纯软件 Mock
# 改进: 使用 ESP32 模拟器或录制/回放真实 CSI 数据
```

#### 6.3.2 代码质量改进
```python
# 建议 4: 配置集中化
# 当前: 各测试文件独立定义配置
# 改进: 创建 conftest.py 提供统一 fixture

# conftest.py 示例
@pytest.fixture
def csi_processor_config():
    return {
        'window_size': 100,
        'overlap': 0.5,
        # ... 统一配置
    }

# 建议 5: 增强错误场景覆盖
# 当前: 主要测试成功路径
# 改进: 增加更多故障注入测试

# 建议 6: 测试数据版本化
# 当前: 随机生成测试数据
# 改进: 使用确定性种子，版本化测试数据集
```

#### 6.3.3 可观测性改进
```python
# 建议 7: 集成测试报告
# 当前: 仅输出 pass/fail
# 改进: 生成 HTML 报告，包含:
# - 测试覆盖率热力图
# - 性能趋势图表
# - 依赖关系图

# 建议 8: 日志聚合
# 当前: 分散的 print/logging
# 改进: 统一使用 structlog，输出 JSON 格式便于分析
```

### 6.4 技术债务追踪

| 债务项 | 位置 | 优先级 | 建议解决方式 |
|-------|------|-------|-------------|
| 硬编码密钥 | `test_authentication.py:22` | 高 | 使用环境变量或密钥管理 |
| 魔术数字 | `test_csi_pipeline.py:221` | 中 | 定义为常量 |
| 重复 Mock | 多个文件 | 中 | 提取到共享 fixtures |
| 未使用导入 | `test_api_endpoints.py:15` | 低 | 清理未使用的 httpx 导入 |
| 注释代码 | `test_full_system_integration.py` | 低 | 删除或标记 TODO |

---

## 7. 附录

### 7.1 测试执行命令

```bash
# 运行所有集成测试
cd /home/sansha/Github/RuView && python -m pytest v1/tests/integration -v

# 运行特定测试文件
python -m pytest v1/tests/integration/test_csi_pipeline.py -v

# 运行 Windows 实机测试（仅在 Windows）
python -m pytest v1/tests/integration/test_windows_live_sensing.py -v -s

# 运行实时监控工具
python v1/tests/integration/live_sense_monitor.py

# 生成覆盖率报告
python -m pytest v1/tests/integration --cov=v1/src --cov-report=html
```

### 7.2 关键常量参考

| 常量 | 值 | 说明 |
|-----|---|------|
| DEFAULT_SAMPLE_RATE | 1000 Hz | CSI 采样率 |
| DEFAULT_NUM_ANTENNAS | 3-4 | 天线数量 |
| DEFAULT_NUM_SUBCARRIERS | 56-64 | 子载波数量 |
| INFERENCE_TIME_LIMIT | 50 ms | 推理时间上限 |
| THROUGHPUT_TARGET | 5-10 FPS | 处理帧率目标 |
| RATE_LIMIT_RPM | 60 | 每分钟请求限制 |
| JWT_EXPIRY_HOURS | 1 | Token 过期时间 |
| BUFFER_MAX_SIZE | 100-1000 | 流缓冲区大小 |

---

*文档生成时间: 2026-04-05*
*研究范围: v1/tests/integration/*
*代码版本: 基于当前工作目录状态*
