# test_csi_pipeline.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`test_csi_pipeline.py` 是 WiFi-DensePose 项目的 CSI（Channel State Information）数据处理管道集成测试文件，位于 `v1/tests/integration/` 目录下。该文件遵循 **London School TDD** 原则，全面测试从硬件采集到数据处理的端到端流程。

### 1.2 核心职责
- **端到端管道测试**：验证 Router → Extractor → Processor → Sanitizer 完整流程
- **硬件连接测试**：验证路由器连接、CSI 采集、错误处理
- **数据一致性测试**：验证数据在各处理阶段的完整性
- **性能测试**：验证实时处理要求（<100ms）
- **并发测试**：验证多流并发处理能力

### 1.3 测试策略
该文件采用 **Component Integration Testing** 策略：
- 使用真实组件实例（非 Mock）进行集成测试
- 使用 `unittest.mock.patch` 模拟硬件交互
- 使用 `pytest.fixture` 管理复杂组件依赖

---

## 2. 功能点目的

### 2.1 端到端管道测试
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_end_to_end_csi_pipeline_processes_data_correctly` | 验证完整管道流程 | 数据流经所有阶段，输出格式正确 |
| `test_pipeline_handles_hardware_connection_failure` | 验证硬件连接失败处理 | 连接失败返回 False，抛出异常 |
| `test_pipeline_handles_csi_extraction_timeout` | 验证采集超时处理 | TimeoutError 被正确抛出 |
| `test_pipeline_handles_invalid_csi_data_format` | 验证无效数据处理 | ValueError 被正确抛出 |

### 2.2 数据一致性测试
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_pipeline_maintains_data_consistency_across_stages` | 验证数据一致性 | Batch/Antenna/Subcarrier 维度保持不变 |
| `test_pipeline_performance_meets_real_time_requirements` | 验证实时性能 | 处理时间 < 100ms |
| `test_pipeline_handles_different_data_sizes` | 验证不同数据尺寸 | 支持小数据(1,3,56,50)和大数据(20,3,56,200) |

### 2.3 配置验证测试
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_pipeline_configuration_validation` | 验证配置校验 | 无效配置抛出 ValueError |

### 2.4 错误处理与恢复测试
| 测试方法 | 目的 | 验证内容 |
|----------|------|----------|
| `test_pipeline_error_recovery_and_logging` | 验证错误恢复 | 损坏数据触发 ValueError |
| `test_pipeline_memory_usage_optimization` | 验证内存优化 | 大数据分块处理，每块 <= chunk_size |
| `test_pipeline_supports_concurrent_processing` | 验证并发处理 | 3个并发流全部成功处理 |

---

## 3. 具体技术实现

### 3.1 管道架构
```
┌─────────────────────────────────────────────────────────────────┐
│                     CSI Processing Pipeline                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Router     │───▶│  Extractor   │───▶│  Processor   │      │
│  │  Interface   │    │   (CSI)      │    │   (CSI)      │      │
│  └──────────────┘    └──────────────┘    └──────┬───────┘      │
│         │                  │                    │               │
│    SSH/Async          ESP32/Router         PyTorch/numpy        │
│         │                  │                    │               │
│         ▼                  ▼                    ▼               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Phase Sanitizer                             │   │
│  │  - Phase unwrapping (numpy/scipy/custom)                 │   │
│  │  - Outlier removal (Z-score)                             │   │
│  │  - Smoothing (moving average)                            │   │
│  │  - Noise filtering (Butterworth LPF)                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                   │
│                              ▼                                   │
│                    ┌─────────────────┐                          │
│                    │  Human Detection │                          │
│                    │     Result       │                          │
│                    └─────────────────┘                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Fixture 实现详解

#### 3.2.1 配置 Fixtures (行 14-61)
```python
@pytest.fixture
def mock_router_config(self):
    """Configuration for router interface"""
    return {
        'router_ip': '192.168.1.1',
        'username': 'admin',
        'password': 'password',
        'ssh_port': 22,
        'timeout': 30,
        'max_retries': 3
    }

@pytest.fixture
def mock_extractor_config(self):
    """Configuration for CSI extractor"""
    return {
        'interface': 'wlan0',
        'channel': 6,
        'bandwidth': 20,
        'antenna_count': 3,
        'subcarrier_count': 56,
        'sample_rate': 1000,
        'buffer_size': 1024
    }

@pytest.fixture
def mock_processor_config(self):
    """Configuration for CSI processor"""
    return {
        'window_size': 100,
        'overlap': 0.5,
        'filter_type': 'butterworth',
        'filter_order': 4,
        'cutoff_frequency': 50,
        'normalization': 'minmax',
        'outlier_threshold': 3.0
    }

@pytest.fixture
def mock_sanitizer_config(self):
    """Configuration for phase sanitizer"""
    return {
        'unwrap_method': 'numpy',
        'smoothing_window': 5,
        'outlier_threshold': 2.0,
        'interpolation_method': 'linear',
        'phase_correction': True
    }
```

#### 3.2.2 组件 Fixtures (行 63-77)
```python
@pytest.fixture
def csi_pipeline_components(self, mock_router_config, mock_extractor_config, 
                           mock_processor_config, mock_sanitizer_config):
    """Create CSI pipeline components for testing"""
    router = RouterInterface(mock_router_config)
    extractor = CSIExtractor(mock_extractor_config)
    processor = CSIProcessor(mock_processor_config)
    sanitizer = PhaseSanitizer(mock_sanitizer_config)
    
    return {
        'router': router,
        'extractor': extractor,
        'processor': processor,
        'sanitizer': sanitizer
    }
```

#### 3.2.3 模拟数据 Fixture (行 79-100)
```python
@pytest.fixture
def mock_raw_csi_data(self):
    """Generate mock raw CSI data"""
    batch_size = 10
    antennas = 3
    subcarriers = 56
    time_samples = 100
    
    # Generate complex CSI data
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

### 3.3 CSI 处理流程详解

#### 3.3.1 CSIExtractor (hardware/csi_extractor.py:277-516)
```python
class CSIExtractor:
    """Main CSI data extractor supporting multiple hardware types."""
    
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        self.config = config
        self.hardware_type = config['hardware_type']  # 'esp32' or 'router'
        self.sampling_rate = config['sampling_rate']
        self.buffer_size = config['buffer_size']
        
        # Create appropriate parser
        if self.hardware_type == 'esp32':
            if config.get('parser_format') == 'binary':
                self.parser = ESP32BinaryParser()
            else:
                self.parser = ESP32CSIParser()
        elif self.hardware_type == 'router':
            self.parser = RouterCSIParser()
    
    async def extract_csi(self) -> CSIData:
        """Extract CSI data from hardware."""
        if not self.is_connected:
            raise CSIParseError("Not connected to hardware")
        
        # Retry mechanism for temporary failures
        for attempt in range(self.retry_attempts):
            try:
                raw_data = await self._read_raw_data()
                csi_data = self.parser.parse(raw_data)
                
                if self.validation_enabled:
                    self.validate_csi_data(csi_data)
                
                return csi_data
            except ConnectionError as e:
                if attempt < self.retry_attempts - 1:
                    await asyncio.sleep(0.1)
                else:
                    raise CSIParseError(f"Extraction failed: {e}")
```

#### 3.3.2 CSIProcessor (core/csi_processor.py:49-467)
```python
class CSIProcessor:
    """Processes CSI data for human detection and pose estimation."""
    
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        self.config = config
        
        # Processing parameters
        self.sampling_rate = config['sampling_rate']
        self.window_size = config['window_size']
        self.overlap = config['overlap']
        self.noise_threshold = config['noise_threshold']
        self.human_detection_threshold = config.get('human_detection_threshold', 0.8)
        
        # Processing state
        self.csi_history = deque(maxlen=self.max_history_size)
        self._phase_cache = deque(maxlen=self.max_history_size)
        self._doppler_window = min(config.get('doppler_window', 64), self.max_history_size)
    
    def preprocess_csi_data(self, csi_data: CSIData) -> CSIData:
        """Preprocess CSI data for feature extraction."""
        if not self.enable_preprocessing:
            return csi_data
        
        # Remove noise from the signal
        cleaned_data = self._remove_noise(csi_data)
        
        # Apply windowing function
        windowed_data = self._apply_windowing(cleaned_data)
        
        # Normalize amplitude values
        normalized_data = self._normalize_amplitude(windowed_data)
        
        return normalized_data
    
    def extract_features(self, csi_data: CSIData) -> Optional[CSIFeatures]:
        """Extract features from CSI data."""
        # Extract amplitude-based features
        amplitude_mean, amplitude_variance = self._extract_amplitude_features(csi_data)
        
        # Extract phase-based features
        phase_difference = self._extract_phase_features(csi_data)
        
        # Extract correlation features
        correlation_matrix = self._extract_correlation_features(csi_data)
        
        # Extract Doppler and frequency features
        doppler_shift, power_spectral_density = self._extract_doppler_features(csi_data)
        
        return CSIFeatures(
            amplitude_mean=amplitude_mean,
            amplitude_variance=amplitude_variance,
            phase_difference=phase_difference,
            correlation_matrix=correlation_matrix,
            doppler_shift=doppler_shift,
            power_spectral_density=power_spectral_density,
            timestamp=datetime.now(timezone.utc),
            metadata={'processing_params': self.config}
        )
```

#### 3.3.3 PhaseSanitizer (core/phase_sanitizer.py:15-347)
```python
class PhaseSanitizer:
    """Sanitizes phase data from CSI signals for reliable processing."""
    
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        self.config = config
        
        # Processing parameters
        self.unwrapping_method = config['unwrapping_method']  # 'numpy', 'scipy', 'custom'
        self.outlier_threshold = config['outlier_threshold']
        self.smoothing_window = config['smoothing_window']
        
        # Optional parameters
        self.enable_outlier_removal = config.get('enable_outlier_removal', True)
        self.enable_smoothing = config.get('enable_smoothing', True)
        self.enable_noise_filtering = config.get('enable_noise_filtering', False)
    
    def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
        """Unwrap phase data to remove discontinuities."""
        if self.unwrapping_method == 'numpy':
            return self._unwrap_numpy(phase_data)
        elif self.unwrapping_method == 'scipy':
            return self._unwrap_scipy(phase_data)
        elif self.unwrapping_method == 'custom':
            return self._unwrap_custom(phase_data)
    
    def remove_outliers(self, phase_data: np.ndarray) -> np.ndarray:
        """Remove outliers from phase data using Z-score."""
        # Detect outliers
        z_scores = np.abs((phase_data - np.mean(phase_data, axis=1, keepdims=True)) / 
                         (np.std(phase_data, axis=1, keepdims=True) + 1e-8))
        outlier_mask = z_scores > self.outlier_threshold
        
        # Interpolate outliers
        clean_data = self._interpolate_outliers(phase_data, outlier_mask)
        
        return clean_data
    
    def smooth_phase(self, phase_data: np.ndarray) -> np.ndarray:
        """Smooth phase data using moving average."""
        return self._apply_moving_average(phase_data, self.smoothing_window)
    
    def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
        """Sanitize phase data through complete pipeline."""
        # Validate input data
        self.validate_phase_data(phase_data)
        
        # Apply complete sanitization pipeline
        sanitized_data = self.unwrap_phase(phase_data)
        sanitized_data = self.remove_outliers(sanitized_data)
        sanitized_data = self.smooth_phase(sanitized_data)
        sanitized_data = self.filter_noise(sanitized_data)
        
        return sanitized_data
```

### 3.4 关键数据结构

#### 3.4.1 CSIData (hardware/csi_extractor.py:31-42)
```python
@dataclass
class CSIData:
    """Data structure for CSI measurements."""
    timestamp: datetime
    amplitude: np.ndarray      # Shape: (num_antennas, num_subcarriers)
    phase: np.ndarray          # Shape: (num_antennas, num_subcarriers)
    frequency: float           # Hz
    bandwidth: float           # Hz
    num_subcarriers: int
    num_antennas: int
    snr: float
    metadata: Dict[str, Any]
```

#### 3.4.2 CSIFeatures (core/csi_processor.py:25-35)
```python
@dataclass
class CSIFeatures:
    """Data structure for extracted CSI features."""
    amplitude_mean: np.ndarray
    amplitude_variance: np.ndarray
    phase_difference: np.ndarray
    correlation_matrix: np.ndarray
    doppler_shift: np.ndarray
    power_spectral_density: np.ndarray
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.4.3 HumanDetectionResult (core/csi_processor.py:38-47)
```python
@dataclass
class HumanDetectionResult:
    """Data structure for human detection results."""
    human_detected: bool
    confidence: float
    motion_score: float
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

### 3.5 端到端测试流程

```python
def test_end_to_end_csi_pipeline_processes_data_correctly(
    self, csi_pipeline_components, mock_raw_csi_data
):
    """Test that end-to-end CSI pipeline processes data correctly"""
    # Arrange
    router = csi_pipeline_components['router']
    extractor = csi_pipeline_components['extractor']
    processor = csi_pipeline_components['processor']
    sanitizer = csi_pipeline_components['sanitizer']
    
    # Mock the hardware extraction
    with patch.object(extractor, 'extract_csi_data', return_value=mock_raw_csi_data):
        with patch.object(router, 'connect', return_value=True):
            with patch.object(router, 'configure_monitor_mode', return_value=True):
                
                # Act - Run the pipeline
                # 1. Connect to router and configure
                router.connect()
                router.configure_monitor_mode('wlan0', 6)
                
                # 2. Extract CSI data
                raw_data = extractor.extract_csi_data()
                
                # 3. Process CSI data
                processed_data = processor.process_csi_batch(raw_data['csi_data'])
                
                # 4. Sanitize phase information
                sanitized_data = sanitizer.sanitize_phase_batch(processed_data)
                
                # Assert
                assert raw_data is not None
                assert processed_data is not None
                assert sanitized_data is not None
                assert isinstance(processed_data, torch.Tensor)
                assert isinstance(sanitized_data, torch.Tensor)
                assert processed_data.shape == sanitized_data.shape
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件结构
```
v1/tests/integration/test_csi_pipeline.py
├── TestCSIPipeline (主测试类)
│   ├── Fixtures (5个配置 + 2个组件)
│   │   ├── mock_router_config
│   │   ├── mock_extractor_config
│   │   ├── mock_processor_config
│   │   ├── mock_sanitizer_config
│   │   ├── csi_pipeline_components
│   │   └── mock_raw_csi_data
│   └── Test Methods (12个测试方法)
│       ├── 端到端流程测试
│       ├── 错误处理测试
│       ├── 数据一致性测试
│       ├── 性能测试
│       ├── 配置验证测试
│       └── 并发测试
```

### 4.2 被测代码路径
| 测试文件 | 被测代码 | 关系 |
|----------|----------|------|
| `test_csi_pipeline.py` | `src/hardware/router_interface.py` | 测试路由器接口 |
| `test_csi_pipeline.py` | `src/hardware/csi_extractor.py` | 测试 CSI 提取器 |
| `test_csi_pipeline.py` | `src/core/csi_processor.py` | 测试 CSI 处理器 |
| `test_csi_pipeline.py` | `src/core/phase_sanitizer.py` | 测试相位净化器 |

### 4.3 核心代码引用

#### 4.3.1 RouterInterface (hardware/router_interface.py:22-241)
```python
class RouterInterface:
    """Interface for communicating with WiFi routers via SSH."""
    
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        self.config = config
        
        # Connection parameters
        self.host = config['host']
        self.port = config['port']
        self.username = config['username']
        self.password = config['password']
        self.command_timeout = config.get('command_timeout', 30)
        self.connection_timeout = config.get('connection_timeout', 10)
        self.max_retries = config.get('max_retries', 3)
        
        # Connection state
        self.is_connected = False
        self.ssh_client = None
    
    async def connect(self) -> bool:
        """Establish SSH connection to router."""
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
            return False
```

#### 4.3.2 Doppler 特征提取 (core/csi_processor.py:397-437)
```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    """Extract Doppler and frequency domain features from temporal CSI history.
    
    Uses cached mean-phase values for O(1) access instead of recomputing
    from raw CSI frames. Only uses the last `doppler_window` frames
    (default 64) for bounded computation time.
    """
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # Use cached mean-phase values
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # Temporal phase differences between consecutive frames
        phase_diffs = np.diff(phase_matrix, axis=0)
        
        # Average across subcarriers for each time step
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT for Doppler spectrum
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        
        # Normalize
        max_val = np.max(doppler_spectrum)
        if max_val > 0:
            doppler_spectrum = doppler_spectrum / max_val
        
        doppler_shift = doppler_spectrum
    else:
        doppler_shift = np.zeros(n_doppler_bins)
    
    # Power spectral density of the current frame
    psd = np.abs(scipy.fft.fft(csi_data.amplitude.flatten(), n=128)) ** 2
    
    return doppler_shift, psd
```

#### 4.3.3 相位解卷绕 (core/phase_sanitizer.py:77-122)
```python
def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
    """Unwrap phase data to remove discontinuities."""
    try:
        if self.unwrapping_method == 'numpy':
            return self._unwrap_numpy(phase_data)
        elif self.unwrapping_method == 'scipy':
            return self._unwrap_scipy(phase_data)
        elif self.unwrapping_method == 'custom':
            return self._unwrap_custom(phase_data)
        else:
            raise ValueError(f"Unknown unwrapping method: {self.unwrapping_method}")
    except Exception as e:
        raise PhaseSanitizationError(f"Failed to unwrap phase: {e}")

def _unwrap_numpy(self, phase_data: np.ndarray) -> np.ndarray:
    """Unwrap phase using numpy's unwrap function."""
    if phase_data.size == 0:
        raise ValueError("Cannot unwrap empty phase data")
    return np.unwrap(phase_data, axis=1)
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖
```python
# 测试框架
import pytest
from unittest.mock import Mock, patch, MagicMock

# 数值计算
import torch
import numpy as np

# 被测模块
from src.core.csi_processor import CSIProcessor
from src.core.phase_sanitizer import PhaseSanitizer
from src.hardware.router_interface import RouterInterface
from src.hardware.csi_extractor import CSIExtractor
```

### 5.2 硬件接口
| 接口类型 | 协议 | 用途 |
|----------|------|------|
| SSH | asyncssh | 路由器命令执行 |
| UDP | asyncio | ESP32 CSI 数据接收 |
| Serial | pyserial | 直接硬件连接 |

### 5.3 外部库依赖
| 库 | 用途 | 版本要求 |
|----|------|----------|
| torch | 张量处理 | >=1.9.0 |
| numpy | 数值计算 | >=1.20.0 |
| scipy | FFT/滤波 | >=1.7.0 |
| asyncssh | SSH 连接 | >=2.0.0 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险
- **实时性要求**：测试要求 <100ms，但复杂场景可能超标
- **内存使用**：大数据集 (100,3,56,1000) 可能触发 OOM
- **CPU 占用**：FFT 和矩阵运算可能阻塞事件循环

#### 6.1.2 硬件风险
- **SSH 连接不稳定**：网络抖动导致连接中断
- **CSI 数据丢失**：UDP 传输不可靠
- **硬件兼容性**：不同路由器 CSI 格式差异

#### 6.1.3 算法风险
- **相位解卷绕错误**：噪声环境下可能产生错误
- **离群值检测误报**：Z-score 阈值固定可能不适用所有场景
- **多径干扰**：室内环境多径效应影响检测精度

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议处理 |
|----------|----------|----------|
| CSI 数据全零 | 返回零特征 | 添加有效性检查 |
| 相位跳变 >π | 解卷绕失败 | 使用更鲁棒的算法 |
| 单天线数据 | 协方差矩阵退化 | 添加维度检查 |
| 采样率 < 100Hz | Doppler 分辨率不足 | 警告或拒绝 |
| 缓冲区满 | 覆盖旧数据 | 添加背压机制 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **添加数据质量检查**
   ```python
   def validate_csi_quality(self, csi_data: CSIData) -> bool:
       """Check if CSI data quality is sufficient for processing."""
       # Check SNR
       if csi_data.snr < 10:  # dB
           return False
       
       # Check amplitude variance
       if np.var(csi_data.amplitude) < 1e-6:
           return False
       
       return True
   ```

2. **实现自适应阈值**
   ```python
   def _adaptive_outlier_threshold(self, phase_data: np.ndarray) -> float:
       """Calculate adaptive outlier threshold based on data statistics."""
       median = np.median(phase_data)
       mad = np.median(np.abs(phase_data - median))  # Median Absolute Deviation
       return median + 3 * mad * 1.4826  # Convert to standard deviation equivalent
   ```

3. **添加性能监控**
   ```python
   import time
   from contextlib import contextmanager
   
   @contextmanager
   def measure_processing_time():
       start = time.time()
       yield
       elapsed = time.time() - start
       if elapsed > 0.1:  # 100ms threshold
           logger.warning(f"Processing took {elapsed:.3f}s")
   ```

#### 6.3.2 中期改进
1. **GPU 加速**：使用 PyTorch CUDA 加速矩阵运算
2. **流水线并行**：提取/处理/净化并行执行
3. **模型量化**：减少内存占用和计算量

#### 6.3.3 长期改进
1. **深度学习替换**：用神经网络替代规则-based 处理
2. **边缘部署优化**：针对 ARM/RISC-V 优化
3. **联邦学习**：多设备协同训练检测模型

### 6.4 测试改进建议

```python
# 建议添加的测试

class TestCSIPipelineEdgeCases:
    """CSI 管道边界条件测试"""
    
    def test_zero_csi_data(self, processor):
        """Test processing of all-zero CSI data."""
        zero_data = np.zeros((1, 3, 56, 100))
        result = processor.process_csi_batch(zero_data)
        assert result is not None
        assert not np.isnan(result).any()
    
    def test_single_sample(self, processor):
        """Test processing with single sample."""
        single_data = np.random.randn(1, 3, 56, 1) + 1j * np.random.randn(1, 3, 56, 1)
        result = processor.process_csi_batch(single_data)
        assert result.shape[0] == 1
    
    def test_very_large_data(self, processor):
        """Test processing with very large dataset."""
        large_data = np.random.randn(1000, 3, 56, 1000) + 1j * np.random.randn(1000, 3, 56, 1000)
        # Should process in chunks without OOM
        results = []
        for i in range(0, 1000, 100):
            chunk = large_data[i:i+100]
            results.append(processor.process_csi_batch(chunk))
        assert len(results) == 10
```

---

## 7. 相关文档与资源

- **IEEE 802.11n CSI**: Channel State Information 技术规范
- **Atheros CSI Tool**: 路由器 CSI 采集工具
- **ESP32 CSI**: ESP32 芯片 CSI 采集文档
- `src/hardware/csi_extractor.py`: CSI 提取器实现
- `src/core/csi_processor.py`: CSI 处理器实现
- `src/core/phase_sanitizer.py`: 相位净化器实现
- `src/hardware/router_interface.py`: 路由器接口实现
