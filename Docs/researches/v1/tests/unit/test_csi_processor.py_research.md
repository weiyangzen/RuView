# Research: test_csi_processor.py

## 场景与职责

本测试文件是 **CSI Processor 模块的基础单元测试套件**，遵循 London School TDD 原则。它负责验证 `CSIProcessor` 类的核心功能，包括 CSI 数据预处理、特征提取和基本性能要求。

该测试文件定位于 WiFi-DensePose 系统的数据处理层，作为 CSI 数据从原始采集到人体检测的中间处理环节，确保数据质量和处理性能满足实时性要求。

## 功能点目的

### 1. 数据预处理验证
- **目的**: 确保原始 CSI 数据被正确预处理以供后续分析
- **验证点**:
  - 预处理返回 `CSIData` 实例
  - 输出数据保持原始天线数和子载波数
  - 振幅归一化到单位方差（std 在 0.5-5.0 范围内）
  - 振幅值非负且有限
  - NaN 值被替换为 0

### 2. 特征提取验证
- **目的**: 验证从预处理后的 CSI 数据中提取有效特征
- **验证点**:
  - `extract_features` 返回 `CSIFeatures` 实例
  - 特征数组形状符合预期（amplitude_mean/variance: 56 维）

### 3. 性能基准测试
- **目的**: 确保预处理满足实时性要求
- **验证点**: 单帧预处理时间 < 10ms

## 具体技术实现

### 关键流程

```
CSI 数据处理流程:
1. 创建 CSIProcessor 实例
   - 加载配置参数
   - 初始化处理状态

2. 预处理流程 (preprocess_csi_data)
   a. 噪声移除 (_remove_noise)
      - 将振幅转换为 dB: 20 * log10(|amplitude| + 1e-12)
      - 应用噪声阈值掩码: amplitude_db > noise_threshold
      - 低于阈值的振幅置 0
   
   b. 加窗处理 (_apply_windowing)
      - 应用 Hamming 窗: scipy.signal.windows.hamming(n_subcarriers)
      - 减少频谱泄漏
   
   c. 振幅归一化 (_normalize_amplitude)
      - 单位方差归一化: amplitude / (std + 1e-12)

3. 特征提取流程 (extract_features)
   a. 提取振幅特征 (_extract_amplitude_features)
      - 计算每子载波均值和方差
   
   b. 提取相位特征 (_extract_phase_features)
      - 计算相邻子载波相位差
   
   c. 提取相关特征 (_extract_correlation_features)
      - 计算天线间相关系数矩阵
   
   d. 提取多普勒特征 (_extract_doppler_features)
      - 基于历史数据的时序相位差
      - 功率谱密度计算

性能测试流程:
1. 记录开始时间 (time.perf_counter)
2. 执行预处理
3. 计算耗时
4. 验证耗时 < 10ms
```

### 数据结构

```python
# 处理器配置
_PROCESSOR_CONFIG = {
    "sampling_rate": 100,              # Hz
    "window_size": 56,                 # 样本数
    "overlap": 0.5,                    # 窗口重叠率
    "noise_threshold": -60,            # dB，噪声阈值
    "human_detection_threshold": 0.8,  # 人体检测阈值
    "smoothing_factor": 0.9,           # 平滑因子
    "max_history_size": 500,           # 历史数据最大长度
    "enable_preprocessing": True,      # 启用预处理
    "enable_feature_extraction": True, # 启用特征提取
    "enable_human_detection": True,    # 启用人检测
}

# CSIData 结构 (输入)
CSIData(
    timestamp=datetime,           # UTC 时间戳
    amplitude=np.ndarray,         # 形状 (n_antennas, n_subcarriers)
    phase=np.ndarray,             # 形状 (n_antennas, n_subcarriers)
    frequency=float,              # Hz (如 5.21e9)
    bandwidth=float,              # Hz (如 17.5e6)
    num_subcarriers=int,          # 子载波数 (如 56)
    num_antennas=int,             # 天线数 (如 3)
    snr=float,                    # dB
    metadata=dict,                # 附加元数据
)

# CSIFeatures 结构 (输出)
CSIFeatures(
    amplitude_mean=np.ndarray,        # 形状 (n_subcarriers,)
    amplitude_variance=np.ndarray,    # 形状 (n_subcarriers,)
    phase_difference=np.ndarray,      # 形状 (n_subcarriers,)
    correlation_matrix=np.ndarray,    # 形状 (n_antennas, n_antennas)
    doppler_shift=np.ndarray,         # 形状 (n_doppler_bins,)
    power_spectral_density=np.ndarray,# 形状 (n_fft_bins,)
    timestamp=datetime,
    metadata=dict,
)

# 测试数据生成函数
def make_csi_data(amplitude=None, phase=None, n_ant=3, n_sub=56):
    """Build a CSIData test fixture."""
    if amplitude is None:
        amplitude = np.random.uniform(0.1, 2.0, (n_ant, n_sub))
    if phase is None:
        phase = np.random.uniform(-np.pi, np.pi, (n_ant, n_sub))
    return CSIData(...)
```

### 测试用例矩阵

| 测试方法 | 测试场景 | 期望结果 |
|---------|---------|---------|
| `test_preprocess_returns_csi_data` | 预处理返回类型 | CSIData 实例 |
| `test_preprocess_normalises_amplitude` | 振幅归一化 | 有限值、非负、std 在合理范围 |
| `test_preprocess_removes_nan` | NaN 处理 | NaN 被替换为 0 |
| `test_extract_features_returns_csi_features` | 特征提取返回类型 | CSIFeatures 实例 |
| `test_extract_features_has_correct_shapes` | 特征形状 | amplitude_mean/variance: (56,) |
| `test_preprocess_performance` | 预处理性能 | < 10ms |

## 关键代码路径与文件引用

### 被测文件
- **`v1/src/core/csi_processor.py`**: 包含 `CSIProcessor` 和 `CSIFeatures` 类

### 依赖文件
- **`v1/src/hardware/csi_extractor.py`**: 提供 `CSIData` 数据类

### 测试文件内部引用
```python
# 第 6 行: 导入被测类
from src.core.csi_processor import CSIProcessor, CSIFeatures

# 第 7 行: 导入依赖数据结构
from src.hardware.csi_extractor import CSIData

# 第 10-26 行: make_csi_data 辅助函数
# 第 29-40 行: _PROCESSOR_CONFIG 配置定义
# 第 46-49 行: csi_processor fixture
# 第 51-54 行: sample_csi fixture
```

### 关键测试路径

1. **预处理路径** (行 56-78)
   ```python
   def test_preprocess_returns_csi_data(self, csi_processor, sample_csi):
       result = csi_processor.preprocess_csi_data(sample_csi)
       assert isinstance(result, CSIData)
       assert result.num_antennas == sample_csi.num_antennas
       assert result.num_subcarriers == sample_csi.num_subcarriers
   ```

2. **归一化验证路径** (行 63-70)
   ```python
   def test_preprocess_normalises_amplitude(self, csi_processor, sample_csi):
       result = csi_processor.preprocess_csi_data(sample_csi)
       assert np.all(np.isfinite(result.amplitude))
       assert result.amplitude.min() >= 0.0
       std = np.std(result.amplitude)
       assert 0.5 < std < 5.0  # 单位方差归一化范围
   ```

3. **性能测试路径** (行 93-98)
   ```python
   def test_preprocess_performance(self, csi_processor, sample_csi):
       start = time.perf_counter()
       csi_processor.preprocess_csi_data(sample_csi)
       elapsed = time.perf_counter() - start
       assert elapsed < 0.010  # < 10 ms
   ```

## 依赖与外部交互

### 直接依赖
| 依赖项 | 类型 | 用途 |
|-------|------|------|
| pytest | 测试框架 | 测试执行和 fixture 管理 |
| numpy | 数值计算 | CSI 数据生成和验证 |
| time | 标准库 | 性能计时 |
| datetime | 标准库 | 时间戳创建 |

### 被测模块依赖
```python
# src.core.csi_processor.CSIProcessor
# src.core.csi_processor.CSIFeatures
# src.hardware.csi_extractor.CSIData
```

### 外部库依赖（被测模块内部）
- `scipy.signal`: 用于 Hamming 窗函数
- `scipy.fft`: 用于 FFT 计算

### 数据流交互
```
CSIData (hardware) → CSIProcessor.preprocess() → CSIData
CSIData → CSIProcessor.extract_features() → CSIFeatures
```

## 风险、边界与改进建议

### 当前风险

1. **测试覆盖不足**
   - 仅 6 个测试方法，覆盖基础功能
   - 缺少错误处理测试（如无效输入）
   - 缺少配置验证测试
   - 缺少历史管理测试

2. **性能测试脆弱性**
   ```python
   assert elapsed < 0.010  # 10ms 阈值
   ```
   - 在慢速 CI 环境或负载高的机器上可能失败
   - 建议使用相对基准或多次测量取平均

3. **固定配置测试**
   - 使用固定的 `_PROCESSOR_CONFIG`
   - 未测试不同配置组合的影响

4. **特征形状硬编码**
   ```python
   assert features.amplitude_mean.shape == (56,)
   ```
   - 假设 56 子载波，未测试其他配置

### 边界情况

1. **噪声阈值边界**
   - 当前阈值: -60 dB
   - 未测试边界值（如 -60 dB 恰好相等的情况）

2. **数据维度边界**
   - 测试使用 3×56 配置
   - 未测试 2×114、4×242 等其他 WiFi 配置

3. **性能边界**
   - 单帧 10ms 阈值
   - 未定义批量处理的性能要求

4. **NaN 处理边界**
   - 仅测试单 NaN 值
   - 未测试全 NaN 数组、Inf 值等

### 改进建议

1. **增加配置验证测试**
   ```python
   def test_invalid_config_raises_error(self):
       """Should raise ValueError for invalid configuration."""
       invalid_config = {'invalid': 'config'}
       with pytest.raises(ValueError, match="Missing required configuration"):
           CSIProcessor(config=invalid_config)
   
   @pytest.mark.parametrize("field,invalid_value", [
       ("sampling_rate", -1),
       ("sampling_rate", 0),
       ("window_size", 0),
       ("overlap", -0.1),
       ("overlap", 1.0),
   ])
   def test_config_validation(self, field, invalid_value):
       """Should validate configuration parameters."""
       config = _PROCESSOR_CONFIG.copy()
       config[field] = invalid_value
       with pytest.raises(ValueError):
           CSIProcessor(config=config)
   ```

2. **增加错误处理测试**
   ```python
   def test_preprocess_handles_invalid_input(self, csi_processor):
       """Should raise error for invalid input."""
       with pytest.raises(CSIProcessingError):
           csi_processor.preprocess_csi_data(None)
   
   def test_preprocess_handles_mismatched_dimensions(self, csi_processor):
       """Should handle amplitude/phase dimension mismatch."""
       amp = np.random.rand(3, 56)
       phase = np.random.rand(2, 56)  # 不匹配的天线数
       csi = make_csi_data(amplitude=amp, phase=phase)
       with pytest.raises(CSIProcessingError):
           csi_processor.preprocess_csi_data(csi)
   ```

3. **参数化维度测试**
   ```python
   @pytest.mark.parametrize("n_ant,n_sub", [(2, 56), (3, 56), (3, 114), (4, 242)])
   def test_preprocess_various_dimensions(self, n_ant, n_sub):
       """Should handle various antenna/subcarrier configurations."""
       config = _PROCESSOR_CONFIG.copy()
       config['window_size'] = n_sub
       processor = CSIProcessor(config=config)
       csi = make_csi_data(n_ant=n_ant, n_sub=n_sub)
       
       result = processor.preprocess_csi_data(csi)
       assert result.amplitude.shape == (n_ant, n_sub)
       
       features = processor.extract_features(result)
       assert features.amplitude_mean.shape == (n_sub,)
       assert features.correlation_matrix.shape == (n_ant, n_ant)
   ```

4. **改进性能测试**
   ```python
   def test_preprocess_performance_statistical(self, csi_processor):
       """Preprocessing should complete within 10ms on average."""
       times = []
       for _ in range(10):
           csi = make_csi_data()
           start = time.perf_counter()
           csi_processor.preprocess_csi_data(csi)
           times.append(time.perf_counter() - start)
       
       avg_time = np.mean(times)
       max_time = np.max(times)
       
       assert avg_time < 0.010  # 平均 < 10ms
       assert max_time < 0.020  # 最坏 < 20ms
   ```

5. **增加历史管理测试**
   ```python
   def test_history_management(self):
       """Should maintain CSI history within size limits."""
       config = _PROCESSOR_CONFIG.copy()
       config['max_history_size'] = 10
       processor = CSIProcessor(config=config)
       
       # 添加 20 个样本
       for i in range(20):
           processor.add_to_history(make_csi_data())
       
       assert len(processor.csi_history) == 10
       assert len(processor._phase_cache) == 10
   ```

6. **增加人体检测测试**
   ```python
   def test_human_detection(self, csi_processor):
       """Should detect human presence from features."""
       csi = make_csi_data()
       preprocessed = csi_processor.preprocess_csi_data(csi)
       features = csi_processor.extract_features(preprocessed)
       result = csi_processor.detect_human_presence(features)
       
       assert isinstance(result, HumanDetectionResult)
       assert 0 <= result.confidence <= 1
   ```

### 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 测试名称清晰，结构简洁 |
| 覆盖率 | ★★☆☆☆ | 仅 6 个测试，覆盖有限 |
| 可维护性 | ★★★★☆ | 辅助函数和 fixture 良好 |
| 性能测试 | ★★★☆☆ | 有性能测试但较脆弱 |
| 边界测试 | ★★☆☆☆ | 边界情况覆盖不足 |

### 与 test_csi_processor_tdd.py 的关系

| 特性 | test_csi_processor.py | test_csi_processor_tdd.py |
|------|----------------------|---------------------------|
| 测试数量 | 6 个 | 30+ 个 |
| 覆盖范围 | 基础功能 | 完整功能 |
| 配置验证 | 无 | 完整 |
| 错误处理 | 无 | 完整 |
| 历史管理 | 无 | 完整 |
| 人体检测 | 无 | 完整 |
| 统计功能 | 无 | 完整 |
| 适用场景 | 快速冒烟测试 | 全面回归测试 |

建议：保留本文件作为 **快速冒烟测试**，主要功能覆盖由 `test_csi_processor_tdd.py` 承担。或考虑合并两个文件。
