# Research: test_csi_extractor_tdd_complete.py

## 场景与职责

本测试文件是 **CSI Extractor 模块的完整 TDD 测试套件**，目标是实现 100% 代码覆盖率。它补充了 `test_csi_extractor_tdd.py` 中缺失的测试用例，特别是详细的配置验证、CSI 数据验证维度和边界情况处理。

该测试文件的核心职责：
1. **完整配置验证**: 覆盖所有配置参数的边界值测试
2. **全面 CSI 验证**: 8 个维度的 CSI 数据验证测试
3. **异常路径覆盖**: 确保所有错误处理分支被测试
4. **补充测试缺口**: 填补其他测试文件未覆盖的代码路径

## 功能点目的

### 1. 多硬件类型完整支持
- **目的**: 验证所有支持的硬件类型和配置组合
- **测试场景**:
  - Router 硬件类型解析器创建
  - 不支持的硬件类型错误处理

### 2. 配置参数边界验证（6 个维度）
- **目的**: 确保所有配置参数都有完整的边界检查
- **验证维度**:
  1. 负采样率 (`sampling_rate < 0`)
  2. 零缓冲区大小 (`buffer_size == 0`)
  3. 负超时时间 (`timeout < 0`)

### 3. 连接状态边界测试
- **目的**: 验证未连接状态下的行为
- **测试场景**: 未连接时调用 `disconnect()` 不应抛出异常

### 4. 数据提取配置组合
- **目的**: 验证不同配置组合下的提取行为
- **测试场景**: 禁用验证时的提取流程

### 5. 重试机制边界
- **目的**: 验证最大重试次数Exceeded后的行为
- **测试场景**: 设置 `retry_attempts=2`，验证恰好重试 2 次后抛出异常

### 6. CSI 数据验证完整覆盖（9 个维度）
- **目的**: 全面覆盖 `validate_csi_data()` 的所有验证分支
- **验证维度**:
  1. 空振幅数据 (`amplitude.size == 0`)
  2. 空相位数据 (`phase.size == 0`)
  3. 无效频率 (`frequency <= 0`)
  4. 无效带宽 (`bandwidth <= 0`)
  5. 无效子载波数 (`num_subcarriers <= 0`)
  6. 无效天线数 (`num_antennas <= 0`)
  7. SNR 过低 (`snr < -50`)
  8. SNR 过高 (`snr > 50`)

### 7. 流式传输异常处理
- **目的**: 验证流式传输中的异常恢复
- **测试场景**: `extract_csi()` 抛出异常时，流式传输应停止并记录错误

### 8. 解析器异常路径
- **ESP32 解析器**:
  - ValueError 处理（无效时间戳格式）
  - IndexError 处理（字段缺失）
- **Router 解析器**:
  - Atheros 格式未实现异常

## 具体技术实现

### 关键流程

```
完整验证测试流程 (test_validation_empty_amplitude):
1. 创建 CSIExtractor 实例
2. 构造无效 CSIData (amplitude=np.array([]))
3. 调用 extractor.validate_csi_data(invalid_data)
4. 验证抛出 CSIValidationError，消息包含 "Empty amplitude data"

重试机制边界测试 (test_extract_max_retries_exceeded):
1. 设置 retry_attempts=2
2. Mock _read_raw_data 始终抛出 ConnectionError
3. 调用 await extractor.extract_csi()
4. 验证:
   - 抛出 CSIParseError，消息包含 "Extraction failed after 2 attempts"
   - mock_read.call_count == 2

流式传输异常测试 (test_streaming_with_exception):
1. 设置 is_connected=True
2. Mock extract_csi 抛出 Exception("Extraction error")
3. 启动流式传输任务
4. await asyncio.sleep(0.1) 让异常发生
5. 验证:
   - is_streaming == False
   - logger.error 被调用
```

### 数据结构

```python
# ESP32 完整配置
esp32_config = {
    'hardware_type': 'esp32',
    'sampling_rate': 100,
    'buffer_size': 1024,
    'timeout': 5.0,
    'validation_enabled': True,
    'retry_attempts': 3
}

# Router 完整配置
router_config = {
    'hardware_type': 'router',
    'sampling_rate': 50,
    'buffer_size': 512,
    'timeout': 10.0,
    'validation_enabled': False,
    'retry_attempts': 1
}

# 无效 CSIData 示例 (空振幅)
invalid_data = CSIData(
    timestamp=datetime.now(timezone.utc),
    amplitude=np.array([]),  # 空数组 - 触发验证错误
    phase=np.random.rand(3, 56),
    frequency=2.4e9,
    bandwidth=20e6,
    num_subcarriers=56,
    num_antennas=3,
    snr=15.5,
    metadata={}
)

# 无效 CSIData 示例 (SNR 过高)
invalid_snr_high = CSIData(
    timestamp=datetime.now(timezone.utc),
    amplitude=np.random.rand(3, 56),
    phase=np.random.rand(3, 56),
    frequency=2.4e9,
    bandwidth=20e6,
    num_subcarriers=56,
    num_antennas=3,
    snr=100,  # 超出范围 - 触发验证错误
    metadata={}
)

# ESP32 解析错误数据示例
# ValueError: 无效时间戳
invalid_timestamp = b"CSI_DATA:invalid_timestamp,3,56,2400,20,15.5"

# IndexError: 字段缺失
missing_fields = b"CSI_DATA:1234567890"  # 缺少 antennas, subcarriers 等字段
```

### 测试类结构

```
TestCSIExtractorComplete (21 个测试方法)
├── 硬件类型测试 (2 个)
│   ├── test_should_create_router_parser
│   └── test_should_raise_error_for_unsupported_hardware
├── 配置验证测试 (3 个)
│   ├── test_config_validation_negative_sampling_rate
│   ├── test_config_validation_zero_buffer_size
│   └── test_config_validation_negative_timeout
├── 连接边界测试 (1 个)
│   └── test_disconnect_when_not_connected
├── 提取配置测试 (2 个)
│   ├── test_extract_with_validation_disabled
│   └── test_extract_max_retries_exceeded
├── CSI 验证测试 (9 个)
│   ├── test_validation_empty_amplitude
│   ├── test_validation_empty_phase
│   ├── test_validation_invalid_frequency
│   ├── test_validation_invalid_bandwidth
│   ├── test_validation_invalid_subcarriers
│   ├── test_validation_invalid_antennas
│   ├── test_validation_snr_too_low
│   └── test_validation_snr_too_high
└── 流式传输测试 (1 个)
    └── test_streaming_with_exception

TestESP32CSIParserComplete (2 个测试方法)
├── test_parse_with_value_error
└── test_parse_with_index_error

TestRouterCSIParserComplete (1 个测试方法)
└── test_parse_atheros_format_directly
```

### 测试标记

```python
@pytest.mark.unit    # 单元测试标记
@pytest.mark.tdd     # TDD 风格标记
@pytest.mark.london  # London School 风格标记
```

## 关键代码路径与文件引用

### 被测文件
- **`v1/src/hardware/csi_extractor.py`**

### 导入语句
```python
# 第 10-18 行
from src.hardware.csi_extractor import (
    CSIExtractor,
    CSIExtractionError,
    CSIParseError,
    CSIData,
    ESP32CSIParser,
    RouterCSIParser,
    CSIValidationError
)
```

### 关键测试代码

1. **Router 解析器创建** (行 71-76)
   ```python
   def test_should_create_router_parser(self, router_config, mock_logger):
       """Should create router parser when hardware_type is router."""
       extractor = CSIExtractor(config=router_config, logger=mock_logger)
       
       assert isinstance(extractor.parser, RouterCSIParser)
       assert extractor.hardware_type == 'router'
   ```

2. **配置边界测试** (行 90-100)
   ```python
   def test_config_validation_negative_sampling_rate(self, mock_logger):
       """Should validate sampling_rate is positive."""
       invalid_config = {
           'hardware_type': 'esp32',
           'sampling_rate': -1,  # 负数
           'buffer_size': 1024,
           'timeout': 5.0
       }
       
       with pytest.raises(ValueError, match="sampling_rate must be positive"):
           CSIExtractor(config=invalid_config, logger=mock_logger)
   ```

3. **CSI 验证测试模式** (行 171-188)
   ```python
   def test_validation_empty_amplitude(self, esp32_config, mock_logger):
       """Should raise validation error for empty amplitude."""
       extractor = CSIExtractor(config=esp32_config, logger=mock_logger)
       
       invalid_data = CSIData(
           timestamp=datetime.now(timezone.utc),
           amplitude=np.array([]),  # 空数组触发错误
           phase=np.random.rand(3, 56),
           frequency=2.4e9,
           bandwidth=20e6,
           num_subcarriers=56,
           num_antennas=3,
           snr=15.5,
           metadata={}
       )
       
       with pytest.raises(CSIValidationError, match="Empty amplitude data"):
           extractor.validate_csi_data(invalid_data)
   ```

4. **重试机制边界** (行 156-169)
   ```python
   async def test_extract_max_retries_exceeded(self, esp32_config, mock_logger):
       """Should raise error after max retries exceeded."""
       esp32_config['retry_attempts'] = 2
       extractor = CSIExtractor(config=esp32_config, logger=mock_logger)
       extractor.is_connected = True
       
       with patch.object(extractor, '_read_raw_data', new_callable=AsyncMock) as mock_read:
           mock_read.side_effect = ConnectionError("Connection failed")
           
           with pytest.raises(CSIParseError, match="Extraction failed after 2 attempts"):
               await extractor.extract_csi()
           
           assert mock_read.call_count == 2  # 验证恰好重试 2 次
   ```

5. **ESP32 解析异常** (行 354-366)
   ```python
   def test_parse_with_value_error(self, parser):
       """Should handle ValueError during parsing."""
       invalid_data = b"CSI_DATA:invalid_timestamp,3,56,2400,20,15.5"
       
       with pytest.raises(CSIParseError, match="Failed to parse ESP32 data"):
           parser.parse(invalid_data)
   
   def test_parse_with_index_error(self, parser):
       """Should handle IndexError during parsing."""
       invalid_data = b"CSI_DATA:1234567890"  # 字段缺失
       
       with pytest.raises(CSIParseError, match="Failed to parse ESP32 data"):
           parser.parse(invalid_data)
   ```

6. **Atheros 未实现异常** (行 380-384)
   ```python
   def test_parse_atheros_format_directly(self, parser):
       """Should raise CSIExtractionError for Atheros format."""
       raw_data = b"ATHEROS_CSI:some_binary_data"
       with pytest.raises(CSIExtractionError, match="Atheros CSI format parsing is not yet implemented"):
           parser.parse(raw_data)
   ```

## 依赖与外部交互

### 测试框架
| 依赖 | 用途 |
|------|------|
| pytest | 核心测试框架 |
| pytest-asyncio | 异步测试支持 |
| unittest.mock | Mock 和 Patch (AsyncMock) |

### Python 标准库
- `datetime.datetime`: 时间戳创建
- `datetime.timezone`: UTC 时区
- `asyncio`: 异步操作
- `typing`: 类型注解 (Dict, Any, Optional)

### 第三方库
- `numpy`: 数值数组操作

### 被测模块
```python
from src.hardware.csi_extractor import (
    CSIExtractor,         # 主提取器类
    CSIExtractionError,   # 提取异常
    CSIParseError,        # 解析异常
    CSIData,             # 数据结构
    ESP32CSIParser,      # ESP32 解析器
    RouterCSIParser,     # 路由器解析器
    CSIValidationError   # 验证异常
)
```

## 风险、边界与改进建议

### 当前风险

1. **Atheros 格式未实现**
   ```python
   # RouterCSIParser._parse_atheros_format 抛出异常
   raise CSIExtractionError("Atheros CSI format parsing is not yet implemented...")
   ```
   - 路由器 CSI 采集功能不可用
   - 测试仅验证异常抛出，无实际功能测试

2. **时间依赖测试**
   ```python
   await asyncio.sleep(0.1)  # 第 335 行
   ```
   - 在慢速 CI 环境可能不稳定
   - 建议使用同步原语替代固定延迟

3. **SNR 范围限制**
   - 当前范围: -50 dB 到 50 dB
   - 实际场景可能超出（如近距离 60+ dB）

4. **缺少 UDP 二进制测试**
   - `ESP32BinaryParser` 有实现但无测试覆盖
   - ADR-018 二进制帧格式未测试

### 边界情况分析

1. **配置边界**
   | 参数 | 测试边界 | 实际边界 |
   |------|---------|---------|
   | sampling_rate | -1, 正数 | >0, 硬件限制 |
   | buffer_size | 0, 正数 | >0, 内存限制 |
   | timeout | -1.0, 正数 | >0 |
   | retry_attempts | 2 | >=1 |

2. **CSI 数据边界**
   | 字段 | 测试边界 | 实际边界 |
   |------|---------|---------|
   | amplitude | 空数组 | 非空 |
   | phase | 空数组 | 非空 |
   | frequency | 0 | >0 |
   | bandwidth | 0 | >0 |
   | num_subcarriers | 0 | >0 |
   | num_antennas | 0 | >0 |
   | snr | -100, 100 | -50 ~ 50 |

3. **重试边界**
   - 测试使用 retry_attempts=2
   - 未测试 retry_attempts=1（无重试）的情况

### 改进建议

1. **使用事件替代睡眠**
   ```python
   async def test_streaming_with_exception(self, esp32_config, mock_logger):
       """Should handle exceptions during streaming."""
       extractor = CSIExtractor(config=esp32_config, logger=mock_logger)
       extractor.is_connected = True
       callback = Mock()
       exception_occurred = asyncio.Event()
       
       async def mock_extract():
           exception_occurred.set()
           raise Exception("Extraction error")
       
       with patch.object(extractor, 'extract_csi', side_effect=mock_extract):
           streaming_task = asyncio.create_task(extractor.start_streaming(callback))
           await asyncio.wait_for(exception_occurred.wait(), timeout=1.0)
           await streaming_task
           
           assert extractor.is_streaming == False
           extractor.logger.error.assert_called()
   ```

2. **参数化验证测试**
   ```python
   @pytest.mark.parametrize("field,invalid_value,expected_error", [
       ("amplitude", np.array([]), "Empty amplitude data"),
       ("phase", np.array([]), "Empty phase data"),
       ("frequency", 0, "Invalid frequency"),
       ("bandwidth", 0, "Invalid bandwidth"),
       ("num_subcarriers", 0, "Invalid number of subcarriers"),
       ("num_antennas", 0, "Invalid number of antennas"),
       ("snr", -100, "Invalid SNR value"),
       ("snr", 100, "Invalid SNR value"),
   ])
   def test_csi_validation(self, esp32_config, mock_logger, field, invalid_value, expected_error):
       """Should validate all CSI data fields."""
       extractor = CSIExtractor(config=esp32_config, logger=mock_logger)
       
       data_dict = {
           'timestamp': datetime.now(timezone.utc),
           'amplitude': np.random.rand(3, 56),
           'phase': np.random.rand(3, 56),
           'frequency': 2.4e9,
           'bandwidth': 20e6,
           'num_subcarriers': 56,
           'num_antennas': 3,
           'snr': 15.5,
           'metadata': {}
       }
       data_dict[field] = invalid_value
       
       invalid_data = CSIData(**data_dict)
       
       with pytest.raises(CSIValidationError, match=expected_error):
           extractor.validate_csi_data(invalid_data)
   ```

3. **扩展 SNR 范围**
   ```python
   # 根据实际硬件规格调整
   if csi_data.snr < -50 or csi_data.snr > 70:  # 扩展到 70 dB
       raise CSIValidationError("Invalid SNR value")
   ```

4. **补充 ESP32BinaryParser 测试**
   ```python
   @pytest.mark.unit
   class TestESP32BinaryParserComplete:
       """Complete ESP32 binary parser tests."""
       
       def test_parse_valid_binary_frame(self):
           import struct
           magic = 0xC5110001
           header = struct.pack('<IBBHIIBB2x', magic, 1, 3, 56, 2400, 1, -30, -85)
           iq_data = bytes([i % 256 for i in range(3*56*2)])
           raw_data = header + iq_data
           
           from src.hardware.csi_extractor import ESP32BinaryParser
           parser = ESP32BinaryParser()
           result = parser.parse(raw_data)
           
           assert result.num_antennas == 3
           assert result.num_subcarriers == 56
           assert result.frequency == 2400000000
   ```

5. **添加重试边界测试**
   ```python
   async def test_extract_no_retry(self, esp32_config, mock_logger):
       """Should not retry when retry_attempts=1."""
       esp32_config['retry_attempts'] = 1
       extractor = CSIExtractor(config=esp32_config, logger=mock_logger)
       extractor.is_connected = True
       
       with patch.object(extractor, '_read_raw_data', new_callable=AsyncMock) as mock_read:
           mock_read.side_effect = ConnectionError("Connection failed")
           
           with pytest.raises(CSIParseError, match="Extraction failed after 1 attempts"):
               await extractor.extract_csi()
           
           assert mock_read.call_count == 1  # 仅调用一次，无重试
   ```

### 与其他测试文件的关系

| 特性 | test_csi_extractor_tdd_complete.py | test_csi_extractor_tdd.py | test_csi_extractor_direct.py |
|------|-----------------------------------|---------------------------|------------------------------|
| 测试数量 | 24 个 | 20 个 | 35 个 |
| 配置验证 | 完整（3 个边界） | 基础（1 个） | 完整（4 个） |
| CSI 验证 | 完整（8 个维度） | 基础（2 个） | 完整（9 个） |
| 重试测试 | 边界测试 | 基础测试 | 完整测试 |
| 流式传输 | 异常测试 | 基础测试 | 完整测试 |
| 目标 | 100% 覆盖 | 核心功能 | 全面覆盖 |

本文件与 `test_csi_extractor_tdd.py` 是互补关系：
- `test_csi_extractor_tdd.py`: 核心功能，快速回归
- `test_csi_extractor_tdd_complete.py`: 边界情况，覆盖率补充

建议合并为一个文件，或保持当前分工。

### 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 覆盖率 | ★★★★★ | 目标 100%，覆盖主要边界 |
| 边界测试 | ★★★★☆ | 配置和 CSI 验证边界完整 |
| 可读性 | ★★★★☆ | 测试方法名清晰，结构良好 |
| 可维护性 | ★★★★☆ | 与 tdd.py 有重复，可合并 |
| 异常测试 | ★★★★★ | 全面覆盖异常路径 |
