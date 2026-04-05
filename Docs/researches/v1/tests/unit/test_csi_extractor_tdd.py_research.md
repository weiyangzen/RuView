# Research: test_csi_extractor_tdd.py

## 场景与职责

本测试文件是 **CSI Extractor 模块的 London School TDD 测试套件**，专注于行为验证和交互测试。与 `test_csi_extractor_direct.py` 相比，本文件更加精简，专注于核心功能的 TDD 实践演示。

该测试文件的定位：
1. **教学/示例目的**: 展示 London School TDD 方法论在实际项目中的应用
2. **核心功能验证**: 覆盖 CSIExtractor 最关键的功能路径
3. **快速回归测试**: 较小的测试集，适合快速验证基本功能

## 功能点目的

### 1. 基础初始化验证
- **目的**: 验证 CSIExtractor 能够正确初始化并存储配置
- **验证点**:
  - 配置字典正确存储
  - Logger 正确关联
  - 连接状态初始化为 False
  - 硬件类型正确识别

### 2. 配置验证
- **目的**: 确保无效配置被正确拒绝
- **验证点**:
  - 缺失必需字段时抛出 ValueError
  - 错误信息包含 "Missing required configuration"

### 3. 解析器自动创建
- **目的**: 验证根据 hardware_type 自动创建对应解析器
- **验证点**: ESP32 配置创建 `ESP32CSIParser` 实例

### 4. 异步连接生命周期
- **目的**: 验证与硬件的异步连接管理
- **验证点**:
  - 成功连接设置 `is_connected=True`
  - 连接失败优雅处理（记录错误日志）
  - 正常断开连接

### 5. CSI 数据提取
- **目的**: 验证数据提取核心流程
- **验证点**:
  - 成功提取返回 `CSIData` 对象
  - 未连接时抛出 `CSIParseError`
  - 临时故障重试机制

### 6. 数据验证
- **目的**: 验证 CSI 数据完整性检查
- **验证点**:
  - 有效数据通过验证
  - 无效数据（空数组、零值等）抛出 `CSIValidationError`

### 7. 流式传输
- **目的**: 验证持续数据采集能力
- **验证点**:
  - 成功启动流式传输
  - 回调函数被调用
  - 优雅停止流式传输

### 8. 解析器专项测试
- **ESP32 解析器**:
  - 有效数据解析（3×56 天线/子载波配置）
  - 格式错误处理
  - 空数据处理
- **Router 解析器**:
  - Atheros 格式识别
  - 未知格式处理

## 具体技术实现

### 关键流程

```
London School TDD 测试风格:
- 测试方法名采用 "should_" 前缀，描述期望行为
- 使用 Mock 验证交互而非状态
- 关注 "做了什么" 而非 "是什么"

示例测试流程 (test_should_extract_csi_data_successfully):
1. 设置 extractor.is_connected = True (前置条件)
2. Mock _read_raw_data 返回 b"raw_csi_data"
3. Mock parser.parse 返回 sample_csi_data
4. 调用 await extractor.extract_csi()
5. 验证:
   - 返回结果等于 sample_csi_data
   - mock_read 被调用一次
   - mock_parse 被调用一次且参数为 b"raw_csi_data"
```

### 数据结构

```python
# Mock 配置结构
mock_config = {
    'hardware_type': 'esp32',
    'sampling_rate': 100,
    'buffer_size': 1024,
    'timeout': 5.0,
    'validation_enabled': True,
    'retry_attempts': 3
}

# CSIData 样本 (使用 numpy 随机生成)
sample_csi_data = CSIData(
    timestamp=datetime.now(timezone.utc),
    amplitude=np.random.rand(3, 56),      # 3 天线 × 56 子载波
    phase=np.random.uniform(-np.pi, np.pi, (3, 56)),
    frequency=2.4e9,                       # 2.4 GHz
    bandwidth=20e6,                        # 20 MHz
    num_subcarriers=56,
    num_antennas=3,
    snr=15.5,
    metadata={'source': 'esp32', 'channel': 6}
)

# ESP32 原始数据格式 (3×56 配置)
# CSI_DATA:timestamp,antennas,subcarriers,freq_mhz,bw_mhz,snr,amplitude...,phase...
raw_esp32_data = f"CSI_DATA:1234567890,3,56,2400,20,15.5,{amp},{pha}".encode()
# 其中 amp 和 pha 是 168 (3×56) 个浮点数的 CSV 字符串
```

### 测试类结构

```
TestCSIExtractor (12 个测试方法)
├── 初始化测试 (3 个)
│   ├── test_should_initialize_with_valid_config
│   ├── test_should_raise_error_with_invalid_config
│   └── test_should_create_appropriate_parser
├── 连接测试 (3 个)
│   ├── test_should_establish_connection_successfully
│   ├── test_should_handle_connection_failure
│   └── test_should_disconnect_properly
├── 数据提取测试 (3 个)
│   ├── test_should_extract_csi_data_successfully
│   ├── test_should_handle_extraction_failure_when_not_connected
│   └── test_should_retry_on_temporary_failure
├── 验证测试 (1 个)
│   ├── test_should_validate_csi_data_successfully
│   └── test_should_reject_invalid_csi_data
└── 流式传输测试 (2 个)
    ├── test_should_start_streaming_successfully
    └── test_should_stop_streaming_gracefully

TestESP32CSIParser (3 个测试方法)
├── test_should_parse_valid_esp32_data
├── test_should_handle_malformed_data
└── test_should_handle_empty_data

TestRouterCSIParser (2 个测试方法)
├── test_should_parse_atheros_format
└── test_should_handle_unknown_format
```

### 测试标记

```python
@pytest.mark.unit      # 标记为单元测试
@pytest.mark.tdd       # 标记为 TDD 风格测试
@pytest.mark.london    # 标记为 London School 风格
```

## 关键代码路径与文件引用

### 被测文件
- **`v1/src/hardware/csi_extractor.py`**

### 导入语句
```python
# 第 10-18 行: 从 src.hardware.csi_extractor 导入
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

1. **London School 风格示例** (行 64-71)
   ```python
   def test_should_initialize_with_valid_config(self, mock_config, mock_logger):
       """Should initialize CSI extractor with valid configuration."""
       extractor = CSIExtractor(config=mock_config, logger=mock_logger)
       
       assert extractor.config == mock_config
       assert extractor.logger == mock_logger
       assert extractor.is_connected == False
       assert extractor.hardware_type == 'esp32'
   ```

2. **交互验证示例** (行 122-134)
   ```python
   async def test_should_extract_csi_data_successfully(self, csi_extractor, sample_csi_data):
       """Should extract CSI data successfully from hardware."""
       csi_extractor.is_connected = True
       
       with patch.object(csi_extractor, '_read_raw_data', new_callable=AsyncMock) as mock_read:
           with patch.object(csi_extractor.parser, 'parse', return_value=sample_csi_data) as mock_parse:
               mock_read.return_value = b"raw_csi_data"
               
               result = await csi_extractor.extract_csi()
               
               assert result == sample_csi_data
               mock_read.assert_called_once()
               mock_parse.assert_called_once_with(b"raw_csi_data")
   ```

3. **流式传输测试** (行 184-198)
   ```python
   async def test_should_start_streaming_successfully(self, csi_extractor, sample_csi_data):
       """Should start CSI data streaming successfully."""
       csi_extractor.is_connected = True
       callback = Mock()
       
       with patch.object(csi_extractor, 'extract_csi', new_callable=AsyncMock) as mock_extract:
           mock_extract.return_value = sample_csi_data
           
           # 启动流式传输并短暂运行
           streaming_task = asyncio.create_task(csi_extractor.start_streaming(callback))
           await asyncio.sleep(0.1)
           csi_extractor.stop_streaming()
           await streaming_task
           
           callback.assert_called()
   ```

4. **ESP32 数据生成** (行 221-227)
   ```python
   @pytest.fixture
   def raw_esp32_data(self):
       """Sample raw ESP32 CSI data with correct 3×56 amplitude and phase values."""
       n_ant, n_sub = 3, 56
       amp = ",".join(["1.0"] * (n_ant * n_sub))
       pha = ",".join(["0.5"] * (n_ant * n_sub))
       return f"CSI_DATA:1234567890,{n_ant},{n_sub},2400,20,15.5,{amp},{pha}".encode()
   ```

## 依赖与外部交互

### 测试框架
| 依赖 | 用途 |
|------|------|
| pytest | 核心测试框架 |
| pytest-asyncio | 异步测试支持 |
| unittest.mock | Mock 和 Patch |

### Python 标准库
- `datetime.datetime`: 时间戳创建
- `datetime.timezone`: UTC 时区
- `asyncio`: 异步操作
- `typing`: 类型注解

### 第三方库
- `numpy`: 数值数组操作和随机数据生成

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

### 当前限制

1. **测试覆盖精简**
   - 相比 `test_csi_extractor_direct.py`，本文件测试方法更少（20 vs 35）
   - 缺少详细的配置验证测试（如负数采样率、零缓冲区大小等）
   - 缺少 8 维度的 CSI 验证测试

2. **ESP32 数据生成简化**
   - 使用固定值 "1.0" 和 "0.5" 填充数组
   - 未测试真实随机数据的解析性能

3. **流式传输测试时间依赖**
   ```python
   await asyncio.sleep(0.1)  # 时间敏感，可能在慢速环境失败
   ```

4. **Atheros 格式测试不完整**
   - 仅验证方法被调用，未验证实际解析逻辑
   - Router 解析器实际抛出未实现异常

### 边界情况

1. **时间边界**
   - `asyncio.sleep(0.1)` 在 CI 环境可能不稳定
   - 建议使用 `asyncio.wait_for` 或事件机制

2. **数据边界**
   - ESP32 数据使用 3×56 配置，未测试其他配置（如 2×114 等）

3. **并发边界**
   - 未测试多个流式传输任务并发执行

### 改进建议

1. **增加参数化测试**
   ```python
   @pytest.mark.parametrize("n_ant,n_sub", [(2, 56), (3, 56), (3, 114)])
   def test_should_parse_various_esp32_configs(self, n_ant, n_sub):
       """Should handle different antenna/subcarrier configurations."""
       amp = ",".join(["1.0"] * (n_ant * n_sub))
       pha = ",".join(["0.5"] * (n_ant * n_sub))
       raw_data = f"CSI_DATA:1234567890,{n_ant},{n_sub},2400,20,15.5,{amp},{pha}".encode()
       
       parser = ESP32CSIParser()
       result = parser.parse(raw_data)
       assert result.num_antennas == n_ant
       assert result.num_subcarriers == n_sub
   ```

2. **使用事件替代睡眠**
   ```python
   async def test_should_start_streaming_successfully(self, csi_extractor, sample_csi_data):
       callback_called = asyncio.Event()
       
       def callback(data):
           callback_called.set()
       
       with patch.object(csi_extractor, 'extract_csi', new_callable=AsyncMock) as mock_extract:
           mock_extract.return_value = sample_csi_data
           
           streaming_task = asyncio.create_task(csi_extractor.start_streaming(callback))
           await asyncio.wait_for(callback_called.wait(), timeout=1.0)
           csi_extractor.stop_streaming()
           await streaming_task
   ```

3. **补充缺失的验证测试**
   - 从 `test_csi_extractor_direct.py` 迁移 8 维度验证测试
   - 添加配置边界测试

4. **添加性能基准**
   ```python
   @pytest.mark.performance
   def test_parsing_performance(self):
       """Should parse 1000 frames within 100ms."""
       parser = ESP32CSIParser()
       data = self.raw_esp32_data()
       
       start = time.perf_counter()
       for _ in range(1000):
           parser.parse(data)
       elapsed = time.perf_counter() - start
       
       assert elapsed < 0.1
   ```

### 与其他测试文件的关系

| 特性 | test_csi_extractor_tdd.py | test_csi_extractor_direct.py | test_csi_extractor.py |
|------|---------------------------|------------------------------|----------------------|
| 测试数量 | 20 个 | 35 个 | 16 个 |
| TDD 风格 | London School | London School | 混合 |
| 异步支持 | 是 | 是 | 否 |
| 配置验证 | 基础 | 完整 | 基础 |
| 验证测试 | 2 个 | 9 个 | 无 |
| 流式传输 | 基础 | 完整 | 无 |
| 适用场景 | 快速回归/教学 | 全面覆盖 | 遗留兼容 |

建议保留本文件作为 **TDD 最佳实践示例** 和 **快速回归测试集**，主要功能覆盖由 `test_csi_extractor_direct.py` 承担。

### 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| TDD 规范性 | ★★★★★ | 严格遵循 London School 风格 |
| 可读性 | ★★★★★ | 测试方法名清晰描述行为 |
| 覆盖度 | ★★★☆☆ | 核心功能覆盖，边界情况不足 |
| 可维护性 | ★★★★☆ | 结构清晰，fixture 复用良好 |
| 执行速度 | ★★★★★ | 测试集小，执行快速 |
