# Research: test_csi_processor_tdd.py

## 场景与职责

本测试文件是 **CSI Processor 模块的完整 London School TDD 测试套件**，提供全面的功能覆盖，包括初始化、预处理、特征提取、人体检测、历史管理和统计功能。它采用直接导入方式避免导入路径问题，确保测试独立性。

该测试文件的核心职责：
1. **全面功能验证**: 覆盖 CSIProcessor 所有公共方法
2. **行为驱动测试**: 遵循 London School TDD，关注交互和行为
3. **错误处理覆盖**: 验证所有异常路径和错误恢复
4. **配置组合测试**: 验证不同配置选项的影响

## 功能点目的

### 1. 初始化与配置验证
- **目的**: 确保处理器正确初始化并验证配置
- **验证点**:
  - 有效配置初始化
  - 无效配置拒绝（缺失必需字段）
  - 所有必需字段验证（sampling_rate, window_size, overlap, noise_threshold）
  - 默认值应用（human_detection_threshold=0.8, smoothing_factor=0.9, max_history_size=500）
  - 无 Logger 时自动创建

### 2. 数据预处理
- **目的**: 验证 CSI 数据预处理流程
- **验证点**:
  - 成功预处理（调用 _remove_noise, _apply_windowing, _normalize_amplitude）
  - 禁用预处理时直接返回原始数据
  - 预处理错误处理（CSIProcessingError）

### 3. 特征提取
- **目的**: 验证从 CSI 数据中提取特征
- **验证点**:
  - 成功提取所有特征类型（振幅、相位、相关、多普勒）
  - 禁用特征提取时返回 None
  - 特征提取错误处理

### 4. 人体检测
- **目的**: 验证基于 CSI 特征的人体存在检测
- **验证点**:
  - 检测到人体存在（高置信度）
  - 未检测到人体（低置信度）
  - 禁用检测时返回 None
  - 检测错误处理

### 5. 完整处理流水线
- **目的**: 验证端到端数据处理流程
- **验证点**:
  - 异步流水线成功执行（preprocess → extract_features → detect_human_presence）
  - 流水线错误传播

### 6. 历史数据管理
- **目的**: 验证 CSI 数据历史维护
- **验证点**:
  - 添加数据到历史
  - 历史大小限制（max_history_size）
  - 清除历史
  - 获取最近历史（FIFO 顺序）

### 7. 统计与监控
- **目的**: 提供处理统计信息
- **验证点**:
  - 获取处理统计（total_processed, processing_errors, human_detections, error_rate, detection_rate）
  - 重置统计

### 8. 数据结构验证
- **CSIFeatures**: 验证特征数据结构
- **HumanDetectionResult**: 验证检测结果结构

## 具体技术实现

### 关键流程

```
CSIProcessor 初始化流程:
1. 调用 _validate_config(config)
   - 检查必需字段: sampling_rate, window_size, overlap, noise_threshold
   - 验证数值范围:
     - sampling_rate > 0
     - window_size > 0
     - 0 <= overlap < 1
2. 存储配置参数
3. 设置处理标志:
   - enable_preprocessing (默认 True)
   - enable_feature_extraction (默认 True)
   - enable_human_detection (默认 True)
4. 初始化状态:
   - csi_history = deque(maxlen=max_history_size)
   - _phase_cache = deque(maxlen=max_history_size)
   - 统计计数器清零

预处理流程 (preprocess_csi_data):
1. 如果 enable_preprocessing=False, 返回原始数据
2. 调用 _remove_noise:
   - 振幅转 dB: 20 * log10(|amplitude| + 1e-12)
   - 应用噪声掩码: amplitude_db > noise_threshold
3. 调用 _apply_windowing:
   - Hamming 窗: scipy.signal.windows.hamming(n_subcarriers)
4. 调用 _normalize_amplitude:
   - 单位方差归一化: amplitude / (std + 1e-12)
5. 返回新的 CSIData 实例

特征提取流程 (extract_features):
1. 如果 enable_feature_extraction=False, 返回 None
2. 调用 _extract_amplitude_features:
   - 计算每子载波均值和方差
3. 调用 _extract_phase_features:
   - 相邻子载波相位差
4. 调用 _extract_correlation_features:
   - 天线间相关系数矩阵
5. 调用 _extract_doppler_features:
   - 基于 _phase_cache 的时序分析
   - FFT 计算多普勒频谱
6. 返回 CSIFeatures 实例

人体检测流程 (detect_human_presence):
1. 如果 enable_human_detection=False, 返回 None
2. 调用 _analyze_motion_patterns:
   - 基于方差和相关性计算运动分数
3. 调用 _calculate_detection_confidence:
   - 综合多个特征指标
4. 调用 _apply_temporal_smoothing:
   - 指数移动平均: factor * prev + (1-factor) * current
5. 判断是否检测到: confidence >= human_detection_threshold
6. 返回 HumanDetectionResult 实例

完整流水线 (process_csi_data):
1. _total_processed += 1
2. preprocessed = preprocess_csi_data(csi_data)
3. features = extract_features(preprocessed)
4. detection = detect_human_presence(features)
5. add_to_history(csi_data)
6. 返回 detection

历史管理流程:
- add_to_history: 追加到 csi_history 和 _phase_cache
- clear_history: 清空两个 deque
- get_recent_history: 返回最近 N 条（切片操作）
```

### 数据结构

```python
# 处理器配置
processor_config = {
    'sampling_rate': 100,                # Hz
    'window_size': 256,                  # 样本数
    'overlap': 0.5,                      # 窗口重叠率
    'noise_threshold': -60.0,            # dB
    'human_detection_threshold': 0.7,    # 置信度阈值
    'smoothing_factor': 0.8,             # 时序平滑因子
    'max_history_size': 1000,            # 历史数据最大长度
    'enable_preprocessing': True,
    'enable_feature_extraction': True,
    'enable_human_detection': True
}

# CSIData 输入结构
CSIData(
    timestamp=datetime,           # UTC
    amplitude=np.ndarray,         # 形状 (n_antennas, n_subcarriers), 值 > 0
    phase=np.ndarray,             # 形状 (n_antennas, n_subcarriers)
    frequency=2.4e9,              # Hz
    bandwidth=20e6,               # Hz
    num_subcarriers=56,
    num_antennas=3,
    snr=15.5,                     # dB
    metadata={'source': 'test'}
)

# CSIFeatures 结构
CSIFeatures(
    amplitude_mean=np.ndarray,        # 形状 (n_subcarriers,)
    amplitude_variance=np.ndarray,    # 形状 (n_subcarriers,)
    phase_difference=np.ndarray,      # 形状 (n_subcarriers,)
    correlation_matrix=np.ndarray,    # 形状 (n_antennas, n_antennas)
    doppler_shift=np.ndarray,         # 形状 (n_doppler_bins,)
    power_spectral_density=np.ndarray,# 形状 (n_fft_bins,)
    timestamp=datetime,
    metadata={'processing_params': {}}
)

# HumanDetectionResult 结构
HumanDetectionResult(
    human_detected=True/False,
    confidence=0.85,              # 0-1 浮点数
    motion_score=0.92,            # 0-1 浮点数
    timestamp=datetime,
    features=CSIFeatures,         # 关联的特征
    metadata={}
)

# 处理统计结构
{
    'total_processed': 100,
    'processing_errors': 5,
    'human_detections': 25,
    'error_rate': 0.05,           # errors / total
    'detection_rate': 0.25,       # detections / total
    'history_size': 10
}
```

### 测试类结构

```
TestCSIProcessor (22 个测试方法)
├── 初始化测试 (4 个)
│   ├── test_should_initialize_with_valid_config
│   ├── test_should_raise_error_with_invalid_config
│   ├── test_should_validate_required_fields
│   └── test_should_use_default_values
├── 预处理测试 (3 个)
│   ├── test_should_preprocess_csi_data_successfully
│   ├── test_should_skip_preprocessing_when_disabled
│   └── test_should_handle_preprocessing_error
├── 特征提取测试 (3 个)
│   ├── test_should_extract_features_successfully
│   ├── test_should_skip_feature_extraction_when_disabled
│   └── test_should_handle_feature_extraction_error
├── 人体检测测试 (4 个)
│   ├── test_should_detect_human_presence_successfully
│   ├── test_should_detect_no_human_presence
│   ├── test_should_skip_human_detection_when_disabled
│   └── test_should_handle_human_detection_error
├── 流水线测试 (2 个)
│   ├── test_should_process_csi_data_pipeline_successfully
│   └── test_should_handle_pipeline_processing_error
├── 历史管理测试 (3 个)
│   ├── test_should_add_csi_data_to_history
│   ├── test_should_maintain_history_size_limit
│   ├── test_should_clear_history
│   └── test_should_get_recent_history
└── 统计测试 (2 个)
    ├── test_should_get_processing_statistics
    └── test_should_reset_statistics

TestCSIFeatures (1 个测试方法)
└── test_should_create_csi_features

TestHumanDetectionResult (1 个测试方法)
└── test_should_create_detection_result
```

### 导入路径处理

```python
# 第 13-16 行: 添加 v1 到路径
_TESTS_DIR = os.path.dirname(os.path.abspath(__file__))
_V1_DIR = os.path.abspath(os.path.join(_TESTS_DIR, '..', '..'))
if _V1_DIR not in sys.path:
    sys.path.insert(0, _V1_DIR)

# 第 19-35 行: 使用 importlib 直接加载模块
spec = importlib.util.spec_from_file_location(
    'csi_processor',
    os.path.join(_V1_DIR, 'src', 'core', 'csi_processor.py')
)
csi_processor_module = importlib.util.module_from_spec(spec)

# 解决循环依赖: 先加载 csi_extractor
# 第 26-31 行: 加载 csi_extractor 模块
# 第 34-35 行: 设置 CSIData 依赖并执行处理器模块

# 第 37-42 行: 获取导出类
CSIProcessor = csi_processor_module.CSIProcessor
CSIProcessingError = csi_processor_module.CSIProcessingError
HumanDetectionResult = csi_processor_module.HumanDetectionResult
CSIFeatures = csi_processor_module.CSIFeatures
CSIData = csi_module.CSIData
```

## 关键代码路径与文件引用

### 被测文件
- **`v1/src/core/csi_processor.py`** (467 行)

### 依赖文件
- **`v1/src/hardware/csi_extractor.py`**: 提供 `CSIData` 类

### 关键测试代码

1. **配置验证** (行 129-144)
   ```python
   def test_should_validate_required_fields(self, mock_logger):
       """Should validate all required configuration fields."""
       required_fields = ['sampling_rate', 'window_size', 'overlap', 'noise_threshold']
       base_config = {...}
       
       for field in required_fields:
           config = base_config.copy()
           del config[field]
           
           with pytest.raises(ValueError, match="Missing required configuration"):
               CSIProcessor(config=config, logger=mock_logger)
   ```

2. **预处理交互验证** (行 168-182)
   ```python
   def test_should_preprocess_csi_data_successfully(self, csi_processor, sample_csi_data):
       """Should preprocess CSI data successfully."""
       with patch.object(csi_processor, '_remove_noise') as mock_noise:
           with patch.object(csi_processor, '_apply_windowing') as mock_window:
               with patch.object(csi_processor, '_normalize_amplitude') as mock_normalize:
                   mock_noise.return_value = sample_csi_data
                   mock_window.return_value = sample_csi_data
                   mock_normalize.return_value = sample_csi_data
                   
                   result = csi_processor.preprocess_csi_data(sample_csi_data)
                   
                   assert result == sample_csi_data
                   mock_noise.assert_called_once_with(sample_csi_data)
                   mock_window.assert_called_once()
                   mock_normalize.assert_called_once()
   ```

3. **人体检测流程** (行 241-258)
   ```python
   def test_should_detect_human_presence_successfully(self, csi_processor, sample_features):
       """Should detect human presence successfully."""
       with patch.object(csi_processor, '_analyze_motion_patterns') as mock_motion:
           with patch.object(csi_processor, '_calculate_detection_confidence') as mock_confidence:
               with patch.object(csi_processor, '_apply_temporal_smoothing') as mock_smooth:
                   mock_motion.return_value = 0.9
                   mock_confidence.return_value = 0.85
                   mock_smooth.return_value = 0.88
                   
                   result = csi_processor.detect_human_presence(sample_features)
                   
                   assert isinstance(result, HumanDetectionResult)
                   assert result.human_detected == True
                   assert result.confidence == 0.88
                   assert result.motion_score == 0.9
   ```

4. **历史大小限制** (行 333-355)
   ```python
   def test_should_maintain_history_size_limit(self, processor_config, mock_logger):
       """Should maintain history size within limits."""
       processor_config['max_history_size'] = 2
       processor = CSIProcessor(config=processor_config, logger=mock_logger)
       
       # Add 3 items to history of size 2
       for i in range(3):
           csi_data = CSIData(..., metadata={'index': i})
           processor.add_to_history(csi_data)
       
       assert len(processor.csi_history) == 2
       assert processor.csi_history[0].metadata['index'] == 1  # First removed
       assert processor.csi_history[1].metadata['index'] == 2
   ```

5. **流水线测试** (行 293-314)
   ```python
   async def test_should_process_csi_data_pipeline_successfully(self, csi_processor, sample_csi_data, sample_features):
       """Should process CSI data through full pipeline successfully."""
       expected_detection = HumanDetectionResult(...)
       
       with patch.object(csi_processor, 'preprocess_csi_data', return_value=sample_csi_data) as mock_preprocess:
           with patch.object(csi_processor, 'extract_features', return_value=sample_features) as mock_features:
               with patch.object(csi_processor, 'detect_human_presence', return_value=expected_detection) as mock_detect:
                   
                   result = await csi_processor.process_csi_data(sample_csi_data)
                   
                   assert result == expected_detection
                   mock_preprocess.assert_called_once_with(sample_csi_data)
                   mock_features.assert_called_once_with(sample_csi_data)
                   mock_detect.assert_called_once_with(sample_features)
   ```

## 依赖与外部交互

### 直接依赖
| 依赖项 | 用途 |
|-------|------|
| pytest | 测试框架 |
| pytest-asyncio | 异步测试 |
| numpy | 数值计算 |
| unittest.mock | Mock 和 Patch |
| datetime | 时间戳 |
| importlib.util | 动态模块加载 |

### Python 标准库
- `sys.path`: 模块路径管理
- `os.path`: 路径操作
- `collections.deque`: 历史数据存储（被测模块内部）
- `typing`: 类型注解

### 第三方库（被测模块内部）
- `scipy.signal`: 信号处理（Hamming 窗）
- `scipy.fft`: FFT 计算

### 被测模块导出
```python
# 从 csi_processor 模块:
- CSIProcessor          # 主处理器类
- CSIProcessingError    # 处理异常
- HumanDetectionResult  # 检测结果结构
- CSIFeatures          # 特征结构

# 从 csi_extractor 模块:
- CSIData              # CSI 数据结构
```

## 风险、边界与改进建议

### 当前风险

1. **模块加载复杂性**
   ```python
   # 使用 importlib 动态加载，增加复杂性
   spec = importlib.util.spec_from_file_location(...)
   csi_processor_module = importlib.util.module_from_spec(spec)
   ```
   - 可能掩盖导入错误
   - 与正常导入行为不一致

2. **Mock 覆盖过度**
   - 大量内部方法被 Mock（`_remove_noise`, `_apply_windowing` 等）
   - 实际处理逻辑未在集成环境中测试

3. **固定随机数据**
   ```python
   amplitude=np.random.rand(3, 56) + 1.0
   ```
   - 随机种子未固定，可能导致偶发失败

4. **异步测试覆盖有限**
   - 仅 `process_csi_data` 是异步的
   - 其他方法（如流式处理）未测试

### 边界情况

1. **配置边界**
   | 参数 | 测试值 | 边界 | 未测试边界 |
   |------|--------|------|-----------|
   | overlap | 0.5 | [0, 1) | 0, 0.999 |
   | max_history_size | 1000 | >0 | 1, 极大值 |
   | smoothing_factor | 0.8 | [0, 1] | 0, 1 |

2. **数据边界**
   - 测试使用 3×56 配置
   - 未测试其他 WiFi 配置（2×114, 4×242 等）

3. **历史边界**
   - 测试 max_history_size=2
   - 未测试边界值（0, 1）

4. **统计边界**
   - 未测试除零保护（total_processed=0 时）

### 改进建议

1. **固定随机种子**
   ```python
   @pytest.fixture(autouse=True)
   def set_random_seed():
       np.random.seed(42)
       yield
   ```

2. **参数化配置测试**
   ```python
   @pytest.mark.parametrize("overlap", [0.0, 0.25, 0.5, 0.75, 0.99])
   def test_various_overlap_values(self, overlap):
       """Should handle various overlap values."""
       config = processor_config.copy()
       config['overlap'] = overlap
       processor = CSIProcessor(config=config)
       assert processor.overlap == overlap
   ```

3. **增加维度测试**
   ```python
   @pytest.mark.parametrize("n_ant,n_sub", [(2, 56), (3, 114), (4, 242)])
   def test_various_dimensions(self, n_ant, n_sub):
       """Should handle various antenna/subcarrier configurations."""
       csi = CSIData(
           amplitude=np.random.rand(n_ant, n_sub),
           phase=np.random.uniform(-np.pi, np.pi, (n_ant, n_sub)),
           num_antennas=n_ant,
           num_subcarriers=n_sub,
           ...
       )
       result = csi_processor.preprocess_csi_data(csi)
       features = csi_processor.extract_features(result)
       assert features.amplitude_mean.shape == (n_sub,)
       assert features.correlation_matrix.shape == (n_ant, n_ant)
   ```

4. **增加集成测试**
   ```python
   def test_full_processing_without_mocks(self, csi_processor, sample_csi_data):
       """Should process CSI data without mocks."""
       preprocessed = csi_processor.preprocess_csi_data(sample_csi_data)
       features = csi_processor.extract_features(preprocessed)
       result = csi_processor.detect_human_presence(features)
       
       assert isinstance(result, HumanDetectionResult)
       assert 0 <= result.confidence <= 1
       assert 0 <= result.motion_score <= 1
   ```

5. **性能基准测试**
   ```python
   @pytest.mark.benchmark
   def test_pipeline_performance(self, csi_processor):
       """Should process 100 frames within 1 second."""
       import time
       
       start = time.perf_counter()
       for _ in range(100):
           csi = sample_csi_data()
           asyncio.run(csi_processor.process_csi_data(csi))
       elapsed = time.perf_counter() - start
       
       assert elapsed < 1.0
   ```

6. **统计边界测试**
   ```python
   def test_statistics_division_by_zero(self, csi_processor):
       """Should handle zero total_processed gracefully."""
       stats = csi_processor.get_processing_statistics()
       assert stats['error_rate'] == 0
       assert stats['detection_rate'] == 0
   ```

### 与其他测试文件的关系

| 特性 | test_csi_processor_tdd.py | test_csi_processor.py |
|------|---------------------------|----------------------|
| 测试数量 | 24 个 | 6 个 |
| 覆盖范围 | 完整 | 基础 |
| 配置验证 | 完整 | 无 |
| 错误处理 | 完整 | 无 |
| 历史管理 | 完整 | 无 |
| 统计功能 | 完整 | 无 |
| 异步测试 | 有 | 无 |
| 执行速度 | 较慢 | 快速 |

建议：
- 保留 `test_csi_processor.py` 作为 **快速冒烟测试**
- `test_csi_processor_tdd.py` 作为 **CI 完整测试**
- 考虑合并以减少维护成本

### 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 覆盖率 | ★★★★★ | 全面覆盖所有功能 |
| TDD 规范性 | ★★★★★ | 严格 London School 风格 |
| 可读性 | ★★★★☆ | 测试名清晰，但嵌套 Mock 较多 |
| 可维护性 | ★★★☆☆ | 动态导入复杂，Mock 层级深 |
| 边界测试 | ★★★☆☆ | 基础边界覆盖，可增强 |
| 集成测试 | ★★☆☆☆ | 过度依赖 Mock，缺乏集成测试 |
