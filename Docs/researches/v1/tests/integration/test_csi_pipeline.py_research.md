# test_csi_pipeline.py 研究文档

## 场景与职责

`test_csi_pipeline.py` 是 WiFi-DensePose 系统的 CSI（Channel State Information）数据处理管道集成测试套件。该测试文件基于 London School TDD 原则，验证从硬件采集到最终姿态估计的完整数据流，确保 CSI 数据的正确处理和实时性能。

### 核心职责
1. **端到端管道测试**: 验证 CSI 数据从采集到处理的完整流程
2. **硬件故障处理**: 验证硬件连接失败时的错误恢复
3. **数据一致性**: 验证数据在管道各阶段的一致性保持
4. **性能测试**: 验证实时处理性能要求
5. **并发处理**: 验证多流并发处理能力

## 功能点目的

### 1. 端到端 CSI 处理
- **目的**: 验证完整的数据处理管道
- **流程**: Router → Extractor → Processor → Sanitizer
- **验证**: 数据完整性、格式正确性

### 2. 硬件故障恢复
- **目的**: 确保系统对硬件故障的鲁棒性
- **场景**: 连接失败、采集超时、数据格式错误
- **恢复**: 优雅降级、错误报告

### 3. 数据一致性
- **目的**: 确保数据在转换过程中不丢失或损坏
- **检查**: 形状保持、无 NaN/Inf、数值范围
- **阶段**: 预处理 → 特征提取 → 相位净化

### 4. 实时性能
- **目的**: 验证处理延迟满足实时要求
- **目标**: < 100ms 处理时间
- **数据量**: 100 个样本 × 3 天线 × 56 子载波

### 5. 并发与内存优化
- **目的**: 支持多 CSI 流并发处理
- **机制**: 分块处理、线程安全
- **优化**: 内存使用优化、大数据集处理

## 具体技术实现

### 测试架构

```
┌─────────────────────────────────────────────────────────────┐
│                    TestCSIPipeline                          │
├─────────────────────────────────────────────────────────────┤
│  Fixtures:                                                  │
│    - mock_router_config: 路由器接口配置                     │
│    - mock_extractor_config: CSI 提取器配置                  │
│    - mock_processor_config: CSI 处理器配置                  │
│    - mock_sanitizer_config: 相位净化器配置                  │
│    - csi_pipeline_components: 管道组件实例                  │
│    - mock_raw_csi_data: 模拟 CSI 数据                       │
├─────────────────────────────────────────────────────────────┤
│  Tests:                                                     │
│    - test_end_to_end_csi_pipeline_processes_data_correctly  │
│    - test_pipeline_handles_hardware_connection_failure      │
│    - test_pipeline_handles_csi_extraction_timeout           │
│    - test_pipeline_handles_invalid_csi_data_format          │
│    - test_pipeline_maintains_data_consistency_across_stages │
│    - test_pipeline_performance_meets_real_time_requirements │
│    - test_pipeline_handles_different_data_sizes             │
│    - test_pipeline_configuration_validation                 │
│    - test_pipeline_error_recovery_and_logging               │
│    - test_pipeline_memory_usage_optimization                │
│    - test_pipeline_supports_concurrent_processing           │
└─────────────────────────────────────────────────────────────┘
```

### 配置结构

**路由器配置**:
```python
{
    'router_ip': '192.168.1.1',
    'username': 'admin',
    'password': 'password',
    'ssh_port': 22,
    'timeout': 30,
    'max_retries': 3
}
```

**提取器配置**:
```python
{
    'interface': 'wlan0',
    'channel': 6,
    'bandwidth': 20,
    'antenna_count': 3,
    'subcarrier_count': 56,
    'sample_rate': 1000,
    'buffer_size': 1024
}
```

**处理器配置**:
```python
{
    'window_size': 100,
    'overlap': 0.5,
    'filter_type': 'butterworth',
    'filter_order': 4,
    'cutoff_frequency': 50,
    'normalization': 'minmax',
    'outlier_threshold': 3.0
}
```

**净化器配置**:
```python
{
    'unwrap_method': 'numpy',
    'smoothing_window': 5,
    'outlier_threshold': 2.0,
    'interpolation_method': 'linear',
    'phase_correction': True
}
```

### 模拟 CSI 数据结构

```python
{
    'csi_data': complex_array[batch_size, antennas, subcarriers, time_samples],
    'timestamps': np.linspace(0, 1, time_samples),
    'metadata': {
        'channel': 6,
        'bandwidth': 20,
        'rssi': -45,
        'noise_floor': -90
    }
}
```

### 关键测试实现

**端到端测试**:
```python
def test_end_to_end_csi_pipeline_processes_data_correctly(
    self, csi_pipeline_components, mock_raw_csi_data
):
    router = csi_pipeline_components['router']
    extractor = csi_pipeline_components['extractor']
    processor = csi_pipeline_components['processor']
    sanitizer = csi_pipeline_components['sanitizer']
    
    with patch.object(extractor, 'extract_csi_data', return_value=mock_raw_csi_data):
        with patch.object(router, 'connect', return_value=True):
            with patch.object(router, 'configure_monitor_mode', return_value=True):
                # 1. Connect to router
                router.connect()
                router.configure_monitor_mode('wlan0', 6)
                
                # 2. Extract CSI data
                raw_data = extractor.extract_csi_data()
                
                # 3. Process CSI data
                processed_data = processor.process_csi_batch(raw_data['csi_data'])
                
                # 4. Sanitize phase
                sanitized_data = sanitizer.sanitize_phase_batch(processed_data)
                
                # Assert data integrity
                assert isinstance(processed_data, torch.Tensor)
                assert isinstance(sanitized_data, torch.Tensor)
                assert processed_data.shape == sanitized_data.shape
```

**性能测试**:
```python
def test_pipeline_performance_meets_real_time_requirements(
    self, csi_pipeline_components, mock_raw_csi_data
):
    import time
    
    processor = csi_pipeline_components['processor']
    sanitizer = csi_pipeline_components['sanitizer']
    csi_data = mock_raw_csi_data['csi_data']
    
    start_time = time.time()
    processed_data = processor.process_csi_batch(csi_data)
    sanitized_data = sanitizer.sanitize_phase_batch(processed_data)
    end_time = time.time()
    
    processing_time = end_time - start_time
    assert processing_time < 0.1, f"Processing took {processing_time:.3f}s"
```

**并发测试**:
```python
def test_pipeline_supports_concurrent_processing(
    self, csi_pipeline_components, mock_raw_csi_data
):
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
    
    # Process 3 streams concurrently
    threads = []
    for i in range(3):
        thread = threading.Thread(
            target=process_stream,
            args=(i, mock_raw_csi_data['csi_data'])
        )
        threads.append(thread)
        thread.start()
    
    for thread in threads:
        thread.join()
    
    results = []
    while not results_queue.empty():
        results.append(results_queue.get())
    
    assert len(results) == 3
    for stream_id, result in results:
        assert isinstance(result, torch.Tensor)
```

## 关键代码路径与文件引用

### 被测代码
| 文件路径 | 用途 |
|---------|------|
| `v1/src/core/csi_processor.py` | CSI 数据处理器 |
| `v1/src/core/phase_sanitizer.py` | 相位数据净化器 |
| `v1/src/hardware/router_interface.py` | 路由器接口 |
| `v1/src/hardware/csi_extractor.py` | CSI 数据提取器 |

### 依赖模块详细说明

**csi_processor.py**:
- `CSIProcessor` 类：处理 CSI 数据的核心类
- `preprocess_csi_data()`: 数据预处理（去噪、加窗、归一化）
- `extract_features()`: 特征提取（幅度、相位、相关性、多普勒）
- `detect_human_presence()`: 人体存在检测
- `process_csi_batch()`: 批处理接口

**phase_sanitizer.py**:
- `PhaseSanitizer` 类：相位数据净化
- `unwrap_phase()`: 相位解缠绕（numpy/scipy/custom）
- `remove_outliers()`: 异常值检测和插值
- `smooth_phase()`: 相位平滑（移动平均）
- `filter_noise()`: 低通滤波（Butterworth）

**router_interface.py**:
- `RouterInterface` 类：SSH 连接路由器
- `connect()`: 建立 SSH 连接
- `execute_command()`: 执行远程命令
- `get_csi_data()`: 获取 CSI 数据
- `configure_csi_monitoring()`: 配置 CSI 监控

**csi_extractor.py**:
- `CSIExtractor` 类：CSI 数据提取
- `ESP32CSIParser`: ESP32 文本格式解析
- `ESP32BinaryParser`: ESP32 二进制格式解析（ADR-018）
- `RouterCSIParser`: 路由器 CSI 解析
- `extract_csi()`: 提取 CSI 数据

## 依赖与外部交互

### 测试依赖
| 依赖项 | 用途 | 版本 |
|-------|------|------|
| pytest | 测试框架 | - |
| torch | PyTorch 张量 | - |
| numpy | 数值计算 | - |
| scipy | 信号处理 | - |
| asyncssh | SSH 连接 | - |

### Python 导入
```python
import pytest
import torch
import numpy as np
from unittest.mock import Mock, patch, MagicMock
from src.core.csi_processor import CSIProcessor
from src.core.phase_sanitizer import PhaseSanitizer
from src.hardware.router_interface import RouterInterface
from src.hardware.csi_extractor import CSIExtractor
```

### 数据格式

**CSI 数据张量形状**:
```
Input:  [batch_size, antennas, subcarriers, time_samples]
        [10, 3, 56, 100]  # 典型配置

Processed: torch.Tensor [batch_size, antennas, subcarriers, time_samples]
Sanitized: torch.Tensor [batch_size, antennas, subcarriers, time_samples]
```

**相位净化流程**:
```
Raw Phase → Unwrap → Remove Outliers → Smooth → Filter → Sanitized Phase
```

## 风险、边界与改进建议

### 已知风险

**1. 硬件依赖**
- **风险**: 测试使用 Mock 替代真实硬件
- **影响**: 实际硬件行为可能与 Mock 不同
- **缓解**: 添加硬件在环测试（HIL）

**2. 数值精度**
- **风险**: 浮点运算可能导致微小差异
- **影响**: 跨平台结果不一致
- **缓解**: 使用相对误差比较而非绝对相等

**3. 内存限制**
- **风险**: 大数据集可能导致内存不足
- **影响**: 测试失败或系统崩溃
- **缓解**: 分块处理、内存监控

### 边界条件

| 边界条件 | 测试覆盖 | 预期行为 |
|---------|---------|---------|
| 数据维度缺失 | `test_pipeline_handles_invalid_csi_data_format` | 抛出 ValueError |
| 硬件连接失败 | `test_pipeline_handles_hardware_connection_failure` | 返回 False |
| 采集超时 | `test_pipeline_handles_csi_extraction_timeout` | 抛出 TimeoutError |
| 无效配置 | `test_pipeline_configuration_validation` | 抛出 ValueError |
| 数据包含 Inf | `test_pipeline_error_recovery_and_logging` | 抛出 ValueError |
| 小数据量 | `test_pipeline_handles_different_data_sizes` | 正常处理 |
| 大数据量 | `test_pipeline_memory_usage_optimization` | 分块处理 |
| 并发访问 | `test_pipeline_supports_concurrent_processing` | 线程安全 |

### 改进建议

**1. 真实硬件测试**
```python
@pytest.mark.hardware
@pytest.mark.skipif(not HARDWARE_AVAILABLE, reason="Hardware not available")
def test_real_hardware_csi_extraction(self):
    """Test with real CSI hardware."""
    extractor = CSIExtractor(real_hardware_config)
    assert extractor.connect()
    csi_data = extractor.extract_csi()
    assert csi_data is not None
```

**2. 数值稳定性测试**
```python
def test_numerical_stability(self, csi_pipeline_components):
    """Test numerical stability with edge cases."""
    processor = csi_pipeline_components['processor']
    
    # Test with very small values
    small_data = np.random.randn(10, 3, 56, 100) * 1e-10
    result = processor.process_csi_batch(small_data)
    assert not torch.isnan(result).any()
    
    # Test with very large values
    large_data = np.random.randn(10, 3, 56, 100) * 1e10
    result = processor.process_csi_batch(large_data)
    assert not torch.isinf(result).any()
```

**3. 性能基准测试**
```python
@pytest.mark.benchmark
def test_csi_processing_benchmark(self, benchmark, csi_pipeline_components):
    """Benchmark CSI processing performance."""
    processor = csi_pipeline_components['processor']
    data = np.random.randn(10, 3, 56, 100) + 1j * np.random.randn(10, 3, 56, 100)
    
    result = benchmark(processor.process_csi_batch, data)
    assert result is not None
```

**4. 数据验证增强**
```python
def test_csi_data_quality_metrics(self, csi_pipeline_components):
    """Test CSI data quality assessment."""
    processor = csi_pipeline_components['processor']
    
    # Generate data with known SNR
    snr_db = 20
    signal = np.random.randn(10, 3, 56, 100)
    noise = np.random.randn(10, 3, 56, 100) / (10 ** (snr_db / 20))
    csi_data = signal + 1j * noise
    
    result = processor.process_csi_batch(csi_data)
    quality = processor.assess_quality(result)
    
    assert quality.snr_estimate > 15  # Should be close to input SNR
```

**5. 错误注入测试**
```python
@pytest.mark.parametrize("error_type", [
    ConnectionError,
    TimeoutError,
    ValueError,
    RuntimeError,
])
def test_pipeline_error_recovery(self, csi_pipeline_components, error_type):
    """Test pipeline recovery from various errors."""
    extractor = csi_pipeline_components['extractor']
    
    with patch.object(extractor, 'extract_csi_data', side_effect=error_type("Test error")):
        with pytest.raises(error_type):
            extractor.extract_csi_data()
        
        # Verify pipeline can recover
        with patch.object(extractor, 'extract_csi_data', return_value=mock_data):
            result = extractor.extract_csi_data()
            assert result is not None
```
