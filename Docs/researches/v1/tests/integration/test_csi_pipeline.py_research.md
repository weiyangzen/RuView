# test_csi_pipeline.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`v1/tests/integration/test_csi_pipeline.py` 是WiFi-DensePose系统的**CSI（Channel State Information）处理流水线集成测试套件**。该测试文件采用London School TDD方法论，验证从硬件采集到数据处理的端到端CSI数据处理流程。

### 1.2 核心职责
- **端到端流水线测试**：验证RouterInterface -> CSIExtractor -> CSIProcessor -> PhaseSanitizer完整流程
- **硬件故障处理**：测试连接失败、超时等异常场景
- **数据一致性验证**：确保各阶段数据格式和维度保持一致
- **性能基准测试**：验证实时处理性能要求（<100ms）
- **并发处理测试**：验证多流并发处理能力

### 1.3 测试范围
| 测试类别 | 覆盖功能 | 测试方法 |
|----------|----------|----------|
| 端到端处理 | 完整流水线 | `test_end_to_end_csi_pipeline_processes_data_correctly` |
| 硬件故障 | 连接失败处理 | `test_pipeline_handles_hardware_connection_failure` |
| 超时处理 | CSI提取超时 | `test_pipeline_handles_csi_extraction_timeout` |
| 数据验证 | 无效格式处理 | `test_pipeline_handles_invalid_csi_data_format` |
| 一致性 | 跨阶段数据一致性 | `test_pipeline_maintains_data_consistency_across_stages` |
| 性能 | 实时处理性能 | `test_pipeline_performance_meets_real_time_requirements` |
| 可扩展性 | 不同数据大小 | `test_pipeline_handles_different_data_sizes` |
| 配置验证 | 配置参数验证 | `test_pipeline_configuration_validation` |
| 错误恢复 | 错误处理和日志 | `test_pipeline_error_recovery_and_logging` |
| 内存优化 | 大内存数据集处理 | `test_pipeline_memory_usage_optimization` |
| 并发处理 | 多流并发 | `test_pipeline_supports_concurrent_processing` |

---

## 2. 功能点目的

### 2.1 CSI流水线架构
```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CSI Processing Pipeline                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐    │
│  │  RouterInterface │ --> │  CSIExtractor    │ --> │  CSIProcessor    │    │
│  │  (SSH/UDP采集)    │     │  (数据解析)       │     │  (信号处理)       │    │
│  │                  │     │                  │     │                  │    │
│  │  - connect()     │     │  - extract_csi() │     │  - preprocess()  │    │
│  │  - get_csi_data()│     │  - parse binary  │     │  - extract_features│   │
│  │  - configure()   │     │  - validate      │     │  - detect_human()│    │
│  └──────────────────┘     └──────────────────┘     └──────────────────┘    │
│                                                              │               │
│                                                              ▼               │
│                                                     ┌──────────────────┐    │
│                                                     │  PhaseSanitizer  │    │
│                                                     │  (相位处理)       │    │
│                                                     │                  │    │
│                                                     │  - unwrap_phase()│    │
│                                                     │  - remove_outliers│   │
│                                                     │  - smooth_phase()│    │
│                                                     └──────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 数据流与维度
```
Raw CSI Data (from hardware):
  Shape: (batch_size, antennas, subcarriers, time_samples)
  Type: complex64
  Example: (10, 3, 56, 100) = 10 batches, 3 antennas, 56 subcarriers, 100 time samples

Processed Data Flow:
1. CSIExtractor Output:
   - amplitude: (batch_size, antennas, subcarriers)
   - phase: (batch_size, antennas, subcarriers)
   - metadata: {timestamp, frequency, bandwidth, ...}

2. CSIProcessor Output:
   - CSIFeatures:
     * amplitude_mean: (subcarriers,)
     * amplitude_variance: (subcarriers,)
     * phase_difference: (subcarriers-1,)
     * correlation_matrix: (antennas, antennas)
     * doppler_shift: (64,)
     * power_spectral_density: (128,)

3. PhaseSanitizer Output:
   - sanitized_phase: (antennas, subcarriers)
   - Shape preserved from input
```

### 2.3 配置参数
| 组件 | 配置项 | 默认值 | 说明 |
|------|--------|--------|------|
| RouterInterface | router_ip | 192.168.1.1 | 路由器IP |
| RouterInterface | ssh_port | 22 | SSH端口 |
| RouterInterface | timeout | 30 | 连接超时(秒) |
| RouterInterface | max_retries | 3 | 最大重试次数 |
| CSIExtractor | interface | wlan0 | 无线接口 |
| CSIExtractor | channel | 6 | WiFi信道 |
| CSIExtractor | bandwidth | 20 | 带宽(MHz) |
| CSIExtractor | antenna_count | 3 | 天线数量 |
| CSIExtractor | subcarrier_count | 56 | 子载波数量 |
| CSIExtractor | sample_rate | 1000 | 采样率(Hz) |
| CSIProcessor | window_size | 100 | 处理窗口大小 |
| CSIProcessor | overlap | 0.5 | 窗口重叠率 |
| CSIProcessor | filter_type | butterworth | 滤波器类型 |
| CSIProcessor | filter_order | 4 | 滤波器阶数 |
| PhaseSanitizer | unwrap_method | numpy | 相位解绕方法 |
| PhaseSanitizer | smoothing_window | 5 | 平滑窗口大小 |
| PhaseSanitizer | outlier_threshold | 2.0 | 异常值阈值 |

---

## 3. 具体技术实现

### 3.1 端到端流水线测试
```python
def test_end_to_end_csi_pipeline_processes_data_correctly(
    self, csi_pipeline_components, mock_raw_csi_data
):
    """测试端到端CSI流水线正确处理数据"""
    # Arrange
    router = csi_pipeline_components['router']
    extractor = csi_pipeline_components['extractor']
    processor = csi_pipeline_components['processor']
    sanitizer = csi_pipeline_components['sanitizer']
    
    # Mock硬件提取
    with patch.object(extractor, 'extract_csi_data', return_value=mock_raw_csi_data):
        with patch.object(router, 'connect', return_value=True):
            with patch.object(router, 'configure_monitor_mode', return_value=True):
                
                # Act - 执行流水线
                router.connect()
                router.configure_monitor_mode('wlan0', 6)
                
                raw_data = extractor.extract_csi_data()
                processed_data = processor.process_csi_batch(raw_data['csi_data'])
                sanitized_data = sanitizer.sanitize_phase_batch(processed_data)
                
                # Assert
                assert raw_data is not None
                assert processed_data is not None
                assert sanitized_data is not None
                assert isinstance(processed_data, torch.Tensor)
                assert isinstance(sanitized_data, torch.Tensor)
                assert processed_data.shape == sanitized_data.shape
```

### 3.2 Mock数据生成
```python
@pytest.fixture
def mock_raw_csi_data(self):
    """生成Mock原始CSI数据"""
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
        'metadata': {
            'channel': 6,
            'bandwidth': 20,
            'rssi': -45,
            'noise_floor': -90
        }
    }
```

### 3.3 性能测试实现
```python
def test_pipeline_performance_meets_real_time_requirements(
    self, csi_pipeline_components, mock_raw_csi_data
):
    """测试流水线性能满足实时处理要求"""
    import time
    
    processor = csi_pipeline_components['processor']
    sanitizer = csi_pipeline_components['sanitizer']
    csi_data = mock_raw_csi_data['csi_data']
    
    # 测量处理时间
    start_time = time.time()
    
    processed_data = processor.process_csi_batch(csi_data)
    sanitized_data = sanitizer.sanitize_phase_batch(processed_data)
    
    end_time = time.time()
    processing_time = end_time - start_time
    
    # 断言 - 应在100ms内处理完成
    assert processing_time < 0.1, f"Processing took {processing_time:.3f}s, expected < 0.1s"
```

### 3.4 并发处理测试
```python
def test_pipeline_supports_concurrent_processing(
    self, csi_pipeline_components, mock_raw_csi_data
):
    """测试流水线支持多流并发处理"""
    import threading
    import queue
    
    processor = csi_pipeline_components['processor']
    sanitizer = csi_pipeline_components['sanitizer']
    results_queue = queue.Queue()
    
    def process_stream(stream_id, data):
        try:
            processed = processor.process_csi_batch(data)
            sanitized = sanitizer.sanitize_phase_batch(processed)
            results_queue.put((stream_id, sanitized))
        except Exception as e:
            results_queue.put((stream_id, e))
    
    # 并发处理3个流
    threads = []
    for i in range(3):
        thread = threading.Thread(
            target=process_stream,
            args=(i, mock_raw_csi_data['csi_data'])
        )
        threads.append(thread)
        thread.start()
    
    # 等待所有线程完成
    for thread in threads:
        thread.join()
    
    # 验证结果
    results = []
    while not results_queue.empty():
        results.append(results_queue.get())
    
    assert len(results) == 3
    for stream_id, result in results:
        assert isinstance(result, torch.Tensor)
        assert not isinstance(result, Exception)
```

### 3.5 错误处理测试
```python
def test_pipeline_handles_hardware_connection_failure(self, csi_pipeline_components):
    """测试流水线优雅处理硬件连接失败"""
    router = csi_pipeline_components['router']
    
    # Mock连接失败
    with patch.object(router, 'connect', return_value=False):
        connection_result = router.connect()
        assert connection_result is False
        
        # 应抛出适当的异常
        with pytest.raises(Exception):
            router.configure_monitor_mode('wlan0', 6)

def test_pipeline_handles_csi_extraction_timeout(self, csi_pipeline_components):
    """测试流水线处理CSI提取超时"""
    extractor = csi_pipeline_components['extractor']
    
    # Mock提取超时
    with patch.object(extractor, 'extract_csi_data', side_effect=TimeoutError("CSI extraction timeout")):
        with pytest.raises(TimeoutError):
            extractor.extract_csi_data()
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图
```
test_csi_pipeline.py
├── 核心处理模块
│   ├── src.core.csi_processor.CSIProcessor
│   ├── src.core.phase_sanitizer.PhaseSanitizer
│   ├── src.hardware.router_interface.RouterInterface
│   └── src.hardware.csi_extractor.CSIExtractor
├── 科学计算库
│   ├── numpy (数据生成和处理)
│   └── torch (张量操作)
├── 测试基础设施
│   ├── pytest fixtures
│   └── unittest.mock (patch, Mock)
└── 配置
    └── pytest fixture configs
```

### 4.2 关键文件路径
| 文件 | 路径 | 用途 |
|------|------|------|
| 测试文件 | `v1/tests/integration/test_csi_pipeline.py` | CSI流水线集成测试 |
| CSI处理器 | `v1/src/core/csi_processor.py` | CSI信号处理 |
| 相位消毒器 | `v1/src/core/phase_sanitizer.py` | 相位数据清洗 |
| 路由器接口 | `v1/src/hardware/router_interface.py` | 硬件通信接口 |
| CSI提取器 | `v1/src/hardware/csi_extractor.py` | CSI数据提取解析 |

### 4.3 CSIProcessor实现 (`v1/src/core/csi_processor.py`)
```python
class CSIProcessor:
    """处理CSI数据用于人体检测和姿态估计"""
    
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        self.config = config
        self.logger = logger or logging.getLogger(__name__)
        
        # 处理参数
        self.sampling_rate = config['sampling_rate']
        self.window_size = config['window_size']
        self.overlap = config['overlap']
        self.noise_threshold = config['noise_threshold']
        self.human_detection_threshold = config.get('human_detection_threshold', 0.8)
        
        # 处理状态
        self.csi_history = deque(maxlen=config.get('max_history_size', 500))
        self._phase_cache = deque(maxlen=config.get('max_history_size', 500))
    
    def preprocess_csi_data(self, csi_data: CSIData) -> CSIData:
        """预处理CSI数据"""
        # 1. 去除噪声
        cleaned_data = self._remove_noise(csi_data)
        # 2. 应用窗函数
        windowed_data = self._apply_windowing(cleaned_data)
        # 3. 归一化
        normalized_data = self._normalize_amplitude(windowed_data)
        return normalized_data
    
    def extract_features(self, csi_data: CSIData) -> Optional[CSIFeatures]:
        """提取CSI特征"""
        # 1. 幅度特征
        amplitude_mean, amplitude_variance = self._extract_amplitude_features(csi_data)
        # 2. 相位特征
        phase_difference = self._extract_phase_features(csi_data)
        # 3. 相关特征
        correlation_matrix = self._extract_correlation_features(csi_data)
        # 4. 多普勒特征
        doppler_shift, psd = self._extract_doppler_features(csi_data)
        
        return CSIFeatures(
            amplitude_mean=amplitude_mean,
            amplitude_variance=amplitude_variance,
            phase_difference=phase_difference,
            correlation_matrix=correlation_matrix,
            doppler_shift=doppler_shift,
            power_spectral_density=psd,
            timestamp=datetime.now(timezone.utc),
            metadata={'processing_params': self.config}
        )
```

### 4.4 PhaseSanitizer实现 (`v1/src/core/phase_sanitizer.py`)
```python
class PhaseSanitizer:
    """清洗CSI信号的相位数据"""
    
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        self.config = config
        self.logger = logger or logging.getLogger(__name__)
        
        self.unwrapping_method = config['unwrapping_method']
        self.outlier_threshold = config['outlier_threshold']
        self.smoothing_window = config['smoothing_window']
    
    def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
        """相位解绕，消除不连续性"""
        if self.unwrapping_method == 'numpy':
            return self._unwrap_numpy(phase_data)
        elif self.unwrapping_method == 'scipy':
            return self._unwrap_scipy(phase_data)
        elif self.unwrapping_method == 'custom':
            return self._unwrap_custom(phase_data)
    
    def remove_outliers(self, phase_data: np.ndarray) -> np.ndarray:
        """使用Z-score方法去除异常值"""
        z_scores = np.abs((phase_data - np.mean(phase_data, axis=1, keepdims=True)) / 
                         (np.std(phase_data, axis=1, keepdims=True) + 1e-8))
        outlier_mask = z_scores > self.outlier_threshold
        return self._interpolate_outliers(phase_data, outlier_mask)
    
    def smooth_phase(self, phase_data: np.ndarray) -> np.ndarray:
        """使用移动平均平滑相位"""
        return self._apply_moving_average(phase_data, self.smoothing_window)
    
    def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
        """完整清洗流程"""
        self.validate_phase_data(phase_data)
        sanitized = self.unwrap_phase(phase_data)
        sanitized = self.remove_outliers(sanitized)
        sanitized = self.smooth_phase(sanitized)
        sanitized = self.filter_noise(sanitized)
        return sanitized
```

### 4.5 RouterInterface实现 (`v1/src/hardware/router_interface.py`)
```python
class RouterInterface:
    """通过SSH与WiFi路由器通信的接口"""
    
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        self.config = config
        self.logger = logger or logging.getLogger(__name__)
        
        # 连接参数
        self.host = config['host']
        self.port = config['port']
        self.username = config['username']
        self.password = config['password']
        self.command_timeout = config.get('command_timeout', 30)
        self.connection_timeout = config.get('connection_timeout', 10)
        self.max_retries = config.get('max_retries', 3)
        
        # 连接状态
        self.is_connected = False
        self.ssh_client = None
    
    async def connect(self) -> bool:
        """建立SSH连接"""
        try:
            self.ssh_client = await asyncssh.connect(
                self.host,
                port=self.port,
                username=self.username,
                password=self.password,
                connect_timeout=self.connection_timeout
            )
            self.is_connected = True
            return True
        except Exception as e:
            self.logger.error(f"Failed to connect to router: {e}")
            self.is_connected = False
            return False
    
    async def get_csi_data(self) -> CSIData:
        """从路由器获取CSI数据"""
        response = await self.execute_command("iwlist scan | grep CSI")
        return self._parse_csi_response(response)
```

---

## 5. 依赖与外部交互

### 5.1 Python依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| numpy | 数值计算、数据生成 | ^1.24 |
| torch | 张量操作、深度学习 | ^2.0 |
| scipy | 信号处理（FFT、滤波） | ^1.10 |
| asyncssh | SSH异步通信 | ^2.14 |
| pytest | 测试框架 | ^7.0 |

### 5.2 硬件交互
| 硬件 | 协议 | 数据格式 |
|------|------|----------|
| WiFi路由器 | SSH | 命令行输出 |
| ESP32节点 | UDP | 二进制帧(ADR-018) |
| Atheros路由器 | SSH | 二进制CSI数据 |

### 5.3 数据格式
```python
# ESP32二进制帧格式 (ADR-018)
# Offset  Size  Field
# 0       4     Magic: 0xC5110001 (LE)
# 4       1     Node ID
# 5       1     Number of antennas
# 6       2     Number of subcarriers (LE u16)
# 8       4     Frequency MHz (LE u32)
# 12      4     Sequence number (LE u32)
# 16      1     RSSI (i8)
# 17      1     Noise floor (i8)
# 18      2     Reserved
# 20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)

class ESP32BinaryParser:
    MAGIC = 0xC5110001
    HEADER_SIZE = 20
    HEADER_FMT = '<IBBHIIBB2x'
    
    def parse(self, raw_data: bytes) -> CSIData:
        # 解析头部
        magic, node_id, n_antennas, n_subcarriers, freq_mhz, sequence, rssi_u8, noise_u8 = \
            struct.unpack_from(self.HEADER_FMT, raw_data, 0)
        
        # 验证Magic
        if magic != self.MAGIC:
            raise CSIParseError(f"Invalid magic: expected 0x{self.MAGIC:08X}")
        
        # 解析I/Q数据
        iq_count = n_antennas * n_subcarriers
        iq_raw = struct.unpack_from(f'<{iq_count * 2}b', raw_data, self.HEADER_SIZE)
        
        # 计算幅度和相位
        i_vals = np.array(iq_raw[0::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
        q_vals = np.array(iq_raw[1::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
        amplitude = np.sqrt(i_vals ** 2 + q_vals ** 2)
        phase = np.arctan2(q_vals, i_vals)
        
        return CSIData(
            timestamp=datetime.now(tz=timezone.utc),
            amplitude=amplitude,
            phase=phase,
            frequency=float(freq_mhz) * 1e6,
            bandwidth=self._infer_bandwidth(n_subcarriers),
            num_subcarriers=n_subcarriers,
            num_antennas=n_antennas,
            snr=float(rssi_u8 - noise_u8),
            metadata={'source': 'esp32_binary', 'node_id': node_id, 'sequence': sequence}
        )
```

---

## 6. 风险、边界与改进建议

### 6.1 当前实现限制

#### 6.1.1 性能限制
| 限制 | 说明 | 影响 |
|------|------|------|
| Python GIL | 多线程受GIL限制 | 并发处理性能受限 |
| 内存拷贝 | NumPy/Torch转换产生拷贝 | 大内存数据集效率低 |
| 同步处理 | 当前为同步处理 | 无法利用异步I/O |

#### 6.1.2 硬件限制
| 限制 | 说明 | 影响 |
|------|------|------|
| 路由器兼容性 | 仅特定固件支持CSI | 硬件选择受限 |
| SSH延迟 | 命令执行有延迟 | 实时性受限 |
| UDP丢包 | 无线传输可能丢包 | 数据完整性风险 |

### 6.2 边界条件

#### 6.2.1 数据维度边界
```python
# 最小数据要求
assert batch_size >= 1
assert antennas >= 1
assert subcarriers >= 1
assert time_samples >= 4  # FFT需要至少4个样本

# 最大数据限制（内存考虑）
max_batch_size = 1000
max_time_samples = 10000
```

#### 6.2.2 性能边界
```python
# 实时处理要求
max_processing_time_ms = 100  # 100ms @ 10Hz采样

# 内存使用限制
max_memory_mb = 500  # 500MB

# 并发流限制
max_concurrent_streams = 10
```

### 6.3 改进建议

#### 6.3.1 性能优化
```python
# 建议：使用Numba JIT编译加速
from numba import jit

@jit(nopython=True)
def fast_phase_unwrap(phase_data):
    """快速相位解绕"""
    unwrapped = np.zeros_like(phase_data)
    for i in range(phase_data.shape[0]):
        unwrapped[i] = np.unwrap(phase_data[i])
    return unwrapped

# 建议：使用多进程处理多流
from multiprocessing import Pool

def process_stream_parallel(stream_data):
    """并行处理多流"""
    with Pool(processes=4) as pool:
        results = pool.map(process_single_stream, stream_data)
    return results
```

#### 6.3.2 错误恢复增强
```python
# 建议：实现断路器模式
class CircuitBreaker:
    """断路器模式防止级联故障"""
    
    def __init__(self, failure_threshold=5, recovery_timeout=30):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.failure_count = 0
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
    
    async def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.recovery_timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpen("Circuit breaker is open")
        
        try:
            result = await func(*args, **kwargs)
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            raise
```

#### 6.3.3 监控和可观测性
```python
# 建议：添加详细指标收集
from prometheus_client import Counter, Histogram, Gauge

# 处理指标
processing_time = Histogram('csi_processing_seconds', 'Processing time')
processing_errors = Counter('csi_processing_errors_total', 'Processing errors')
active_streams = Gauge('csi_active_streams', 'Number of active streams')

# 数据质量指标
data_quality_score = Gauge('csi_data_quality', 'Data quality score')
signal_to_noise_ratio = Gauge('csi_snr_db', 'Signal to noise ratio')

class InstrumentedCSIProcessor(CSIProcessor):
    @processing_time.time()
    def process_csi_batch(self, csi_data):
        try:
            result = super().process_csi_batch(csi_data)
            data_quality_score.set(self._calculate_quality(result))
            return result
        except Exception as e:
            processing_errors.inc()
            raise
```

#### 6.3.4 测试增强
```python
# 建议：添加模糊测试
import hypothesis.strategies as st
from hypothesis import given

class TestCSIPipelineFuzzing:
    """CSI流水线模糊测试"""
    
    @given(
        batch_size=st.integers(1, 100),
        antennas=st.integers(1, 4),
        subcarriers=st.integers(1, 256),
        time_samples=st.integers(4, 1000)
    )
    def test_pipeline_with_random_dimensions(self, batch_size, antennas, subcarriers, time_samples):
        """测试随机维度数据"""
        data = np.random.randn(batch_size, antennas, subcarriers, time_samples)
        processor = CSIProcessor(self.mock_processor_config)
        result = processor.process_csi_batch(data)
        assert result is not None

# 建议：添加压力测试
class TestCSIPipelineStress:
    """CSI流水线压力测试"""
    
    def test_pipeline_under_high_load(self):
        """测试高负载下的流水线"""
        import concurrent.futures
        
        def process_batch(batch_id):
            data = np.random.randn(10, 3, 56, 100)
            return self.processor.process_csi_batch(data)
        
        # 1000个并发批次
        with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
            futures = [executor.submit(process_batch, i) for i in range(1000)]
            results = [f.result() for f in concurrent.futures.as_completed(futures)]
        
        assert len(results) == 1000
        assert all(r is not None for r in results)
```

### 6.4 生产环境建议
```python
# 配置管理
class CSIProductionConfig:
    """生产环境CSI配置"""
    
    # 性能调优
    PROCESSING_WORKERS = 4
    BATCH_SIZE = 32
    QUEUE_SIZE = 1000
    
    # 容错配置
    MAX_RETRIES = 3
    RETRY_DELAY = 1.0
    CIRCUIT_BREAKER_THRESHOLD = 5
    
    # 监控配置
    METRICS_ENABLED = True
    PROFILING_ENABLED = False
    LOG_LEVEL = "INFO"
    
    # 资源限制
    MAX_MEMORY_MB = 2048
    MAX_PROCESSING_TIME_MS = 50
    MAX_CONCURRENT_STREAMS = 20
```
