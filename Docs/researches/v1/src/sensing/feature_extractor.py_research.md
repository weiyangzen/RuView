# v1/src/sensing/feature_extractor.py 研究文档

## 场景与职责

该文件实现 WiFi-DensePose 感知管道的**特征工程层**，负责将原始 RSSI 时间序列转换为可用于机器学习或规则分类的结构化特征。核心职责：

1. **时域特征提取**：统计量计算（均值、方差、偏度、峰度等）
2. **频域特征提取**：基于 FFT 的频谱分析，分离呼吸频段和运动频段
3. **变点检测**：使用 CUSUM 算法检测信号突变
4. **数据窗口管理**：处理滑动窗口、样本对齐等时序数据问题

该模块是连接原始信号采集与高层语义理解的桥梁，其输出特征质量直接决定分类器性能。

## 功能点目的

### 1. RssiFeatures 数据类

完整的特征容器，包含四大类特征：

| 类别 | 特征 | 说明 |
|-----|------|------|
| **时域** | `mean`, `variance`, `std` | 基础统计量 |
| | `skewness`, `kurtosis` | 分布形态 |
| | `range`, `iqr` | 离散程度 |
| **频域** | `dominant_freq_hz` | 主导频率 |
| | `breathing_band_power` | 呼吸频段能量 (0.1-0.5 Hz) |
| | `motion_band_power` | 运动频段能量 (0.5-3.0 Hz) |
| | `total_spectral_power` | 总频谱能量 |
| **变点** | `change_points`, `n_change_points` | CUSUM 检测结果 |
| **元数据** | `n_samples`, `duration_seconds`, `sample_rate_hz` | 样本信息 |

### 2. RssiFeatureExtractor 提取器

核心提取类，实现两种输入接口：
- `extract(samples: List[WifiSample])`：从采集器样本提取
- `extract_from_array(rssi: NDArray, sample_rate_hz: float)`：从 NumPy 数组提取（测试用）

### 3. CUSUM 变点检测

累积和控制图 (Cumulative Sum Control Chart) 算法：
- **用途**：检测 RSSI 信号的均值突变（如人员进入/离开）
- **参数**：`cusum_threshold` (阈值倍数), `cusum_drift` (漂移容忍)
- **输出**：变点索引列表

### 4. 频段功率计算

```python
_band_power(freqs, psd, low_hz, high_hz) -> float
```

在指定频率范围内对功率谱密度积分。

## 具体技术实现

### 特征提取流程

```python
def extract(self, samples: List[WifiSample]) -> RssiFeatures:
    # 1. 样本预处理
    if len(samples) < 4:
        return RssiFeatures(n_samples=len(samples))  # 不足样本返回空特征
    
    samples = self._trim_to_window(samples)  # 截断到分析窗口
    rssi = np.array([s.rssi_dbm for s in samples])
    timestamps = np.array([s.timestamp for s in samples])
    
    # 2. 采样率估计
    dt = np.diff(timestamps)
    sample_rate = 1.0 / np.mean(dt) if len(dt) > 0 and np.mean(dt) > 0 else 10.0
    
    # 3. 特征计算
    features = RssiFeatures(...)
    self._compute_time_domain(rssi, features)
    self._compute_frequency_domain(rssi, sample_rate, features)
    self._compute_change_points(rssi, features)
    
    return features
```

### 时域特征计算

```python
@staticmethod
def _compute_time_domain(rssi: NDArray[np.float64], features: RssiFeatures) -> None:
    features.mean = float(np.mean(rssi))
    features.variance = float(np.var(rssi, ddof=1)) if len(rssi) > 1 else 0.0
    features.std = float(np.std(rssi, ddof=1)) if len(rssi) > 1 else 0.0
    features.range = float(np.ptp(rssi))  # peak-to-peak
    
    # 高阶矩（需足够样本和标准差）
    if features.std < 1e-12:
        features.skewness = 0.0
        features.kurtosis = 0.0
    else:
        features.skewness = float(scipy_stats.skew(rssi, bias=False)) if len(rssi) > 2 else 0.0
        features.kurtosis = float(scipy_stats.kurtosis(rssi, bias=False)) if len(rssi) > 3 else 0.0
    
    # 四分位距
    q75, q25 = np.percentile(rssi, [75, 25])
    features.iqr = float(q75 - q25)
```

**关键设计**：
- 使用 `ddof=1` 计算样本方差/标准差（无偏估计）
- 对常数信号（std < 1e-12）特殊处理，避免数值问题
- 高阶矩需要最小样本数（偏度>2，峰度>3）

### 频域特征计算

```python
@staticmethod
def _compute_frequency_domain(rssi, sample_rate, features):
    # 1. 去直流
    signal = rssi - np.mean(rssi)
    
    # 2. 加窗（Hann 窗减少频谱泄漏）
    window = np.hanning(n)
    windowed = signal * window
    
    # 3. 实数 FFT
    fft_vals = scipy_fft.rfft(windowed)
    freqs = scipy_fft.rfftfreq(n, d=1.0/sample_rate)
    
    # 4. 功率谱密度
    psd = (np.abs(fft_vals) ** 2) / n
    
    # 5. 跳过 DC，计算频段功率
    freqs_no_dc = freqs[1:]
    psd_no_dc = psd[1:]
    
    features.total_spectral_power = float(np.sum(psd_no_dc))
    features.dominant_freq_hz = float(freqs_no_dc[np.argmax(psd_no_dc)])
    features.breathing_band_power = _band_power(freqs_no_dc, psd_no_dc, 0.1, 0.5)
    features.motion_band_power = _band_power(freqs_no_dc, psd_no_dc, 0.5, 3.0)
```

**信号处理要点**：

| 步骤 | 技术 | 目的 |
|-----|------|------|
| 去直流 | `signal = rssi - mean` | 消除直流分量对低频分析的干扰 |
| 加窗 | Hann 窗 | 减少频谱泄漏，改善频率分辨率 |
| 实数 FFT | `rfft` | 利用实信号对称性，计算效率提升 2x |
| 跳过 DC | `freqs[1:]` | DC 分量不包含有效生理信息 |

**频段定义依据**：
- **呼吸频段 (0.1-0.5 Hz)**：对应 6-30 次/分钟的呼吸频率
- **运动频段 (0.5-3.0 Hz)**：对应肢体运动、身体移动

### CUSUM 变点检测算法

```python
def cusum_detect(signal, target, threshold, drift):
    """
    CUSUM (Cumulative Sum) 变点检测。
    
    检测信号均值的向上和向下突变。
    """
    n = len(signal)
    s_pos = 0.0  # 正向累积和
    s_neg = 0.0  # 负向累积和
    change_points = []
    
    for i in range(n):
        deviation = signal[i] - target
        
        # 正向累积（检测均值上升）
        s_pos = max(0.0, s_pos + deviation - drift)
        # 负向累积（检测均值下降）
        s_neg = max(0.0, s_neg - deviation - drift)
        
        # 检测阈值 crossing
        if s_pos > threshold or s_neg > threshold:
            change_points.append(i)
            # 重置累积和，准备检测下一个变点
            s_pos = 0.0
            s_neg = 0.0
    
    return change_points
```

**算法原理**：
- **目标值 (target)**：信号期望均值
- **漂移 (drift)**：允许的随机波动，防止噪声触发
- **阈值 (threshold)**：判定变点的累积和阈值
- **双向检测**：同时检测均值上升和下降

**参数选择**：
```python
default_cusum_threshold = 3.0  # 3 倍标准差
default_cusum_drift = 0.5      # 0.5 倍标准差
```

## 关键代码路径与文件引用

### 内部依赖

```
feature_extractor.py
└── rssi_collector.py
    └── WifiSample  # 输入数据结构
```

### 外部依赖

| 包 | 用途 |
|---|------|
| `numpy` | 数组操作、统计计算 |
| `scipy.fft` | 快速傅里叶变换 |
| `scipy.stats` | 偏度、峰度计算 |

### 外部调用方

| 文件 | 使用场景 |
|-----|---------|
| `classifier.py` | `PresenceClassifier` 使用特征进行分类 |
| `backend.py` | `CommodityBackend.get_features()` 委托提取 |
| `ws_server.py` | WebSocket 服务器实时特征提取 |
| `test_sensing.py` | 单元测试验证特征计算正确性 |

## 依赖与外部交互

### Python 包依赖

```python
import numpy as np
from numpy.typing import NDArray
from scipy import fft as scipy_fft
from scipy import stats as scipy_stats
```

### 无系统 I/O

纯计算模块，无文件或网络操作，完全可测试。

## 风险、边界与改进建议

### 风险

1. **频谱泄漏**
   - 尽管使用了 Hann 窗，非整数周期信号仍会产生泄漏
   - 呼吸频段边界 (0.5 Hz) 的信号可能泄漏到运动频段

2. **采样率估计误差**
   ```python
   dt = np.diff(timestamps)
   sample_rate = 1.0 / np.mean(dt)
   ```
   - 系统负载高时，采样间隔不均匀
   - 使用平均可能掩盖瞬时采样率变化

3. **FFT 分辨率限制**
   - 30 秒窗口 @ 10 Hz = 300 样本
   - 频率分辨率 = 10/300 ≈ 0.033 Hz
   - 无法区分 0.2 Hz 和 0.23 Hz 的细微差异

4. **CUSUM 参数敏感性**
   - 固定倍数（3σ, 0.5σ）可能不适用于所有环境
   - 需要针对不同噪声水平调参

### 边界条件

1. **最小样本数**
   ```python
   if len(samples) < 4:
       return RssiFeatures(n_samples=len(samples))
   ```
   - 偏度需要 ≥3 样本
   - 峰度需要 ≥4 样本
   - FFT 需要足够样本才有频率分辨率

2. **常数信号处理**
   ```python
   if features.std < 1e-12:
       features.skewness = 0.0
       features.kurtosis = 0.0
   ```
   - 避免除以零
   - CUSUM 也会提前返回（std=0 时无变点）

3. **窗口截断**
   ```python
   def _trim_to_window(self, samples):
       latest_ts = samples[-1].timestamp
       cutoff = latest_ts - self._window_seconds
       return [s for s in samples if s.timestamp >= cutoff]
   ```
   - 使用列表推导式，时间复杂度 O(n)
   - 假设样本已按时间排序

### 改进建议

1. **Welch 方法改进频谱估计**
   ```python
   from scipy.signal import welch
   
   def _compute_frequency_domain_welch(self, rssi, sample_rate, features):
       # Welch 方法：分段平均，降低方差
       freqs, psd = welch(rssi, fs=sample_rate, 
                          window='hann', 
                          nperseg=min(256, len(rssi)))
       # ... 后续处理
   ```

2. **自适应 CUSUM 参数**
   ```python
   def _compute_change_points_adaptive(self, rssi, features):
       # 根据信号特性动态调整参数
       snr_estimate = features.variance / (features.std ** 2)
       if snr_estimate > 10:
           threshold = 2.0 * features.std  # 高 SNR 用更敏感阈值
       else:
           threshold = 4.0 * features.std  # 低 SNR 用更宽松阈值
       # ...
   ```

3. **多分辨率分析**
   ```python
   def extract_multiresolution(self, samples):
       """多时间尺度特征提取。"""
       results = {}
       for window in [10, 30, 60]:  # 多窗口
           extractor = RssiFeatureExtractor(window_seconds=window)
           results[f"window_{window}"] = extractor.extract(samples)
       return results
   ```

4. **特征重要性标记**
   ```python
   @dataclass
   class RssiFeatures:
       # ... 现有字段 ...
       feature_quality: Dict[str, float] = field(default_factory=dict)
       
   def extract(self, samples):
       # ...
       features.feature_quality = {
           "variance_reliability": min(1.0, len(samples) / 100),
           "spectral_resolution": sample_rate / len(samples),
           "cusum_confidence": 1.0 if features.n_change_points > 0 else 0.5,
       }
   ```

5. **增量计算优化**
   ```python
   class IncrementalFeatureExtractor(RssiFeatureExtractor):
       """支持增量更新的特征提取器。"""
       def __init__(self, ...):
           super().__init__(...)
           self._running_stats = WelfordRunningStats()
       
       def update(self, new_sample: WifiSample):
           """添加单个样本，增量更新特征。"""
           self._running_stats.update(new_sample.rssi_dbm)
           features.mean = self._running_stats.mean
           features.variance = self._running_stats.variance
           # ...
   ```
