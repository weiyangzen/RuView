# test_phase_sanitizer.py 深度研究报告

## 1. 场景与职责

### 1.1 文件定位
本测试文件是 **相位数据清洗器 (Phase Sanitizer)** 的单元测试套件，采用 **London School TDD** 方法论编写，位于 `v1/tests/unit/test_phase_sanitizer.py`。

### 1.2 核心职责
相位清洗器是 WiFi-DensePose 系统的信号预处理组件，负责：
- **相位解卷绕 (Phase Unwrapping)**: 消除 2π 相位跳变，恢复连续相位
- **异常值移除 (Outlier Removal)**: 基于统计方法检测并插值异常相位值
- **平滑处理 (Smoothing)**: 应用移动平均降低高频噪声
- **噪声滤波 (Noise Filtering)**: 使用低通滤波器去除高频噪声

### 1.3 测试范围
| 测试类别 | 覆盖内容 |
|---------|---------|
| 解卷绕测试 | 2π 跳变消除、连续性验证 |
| 异常值处理 | 形状保持、统计检测 |
| 平滑测试 | 噪声降低、方差减少 |
| 管道测试 | 完整清洗流程、性能要求 |
| 输入验证 | 维度检查、空数据检测 |

---

## 2. 功能点目的

### 2.1 PhaseSanitizer - 相位清洗器

#### 目的
WiFi CSI 的相位数据在传输和处理过程中会经历：
1. **卷绕 (Wrapping)**: 相位被限制在 [-π, π] 范围内，超过时发生 2π 跳变
2. **噪声污染**: 环境干扰、多径效应引入随机噪声
3. **异常值**: 偶发的信号干扰产生离群点

PhaseSanitizer 通过一系列信号处理步骤，恢复干净、连续的相位数据，为后续的姿态估计提供高质量的输入。

### 2.2 相位解卷绕 (Phase Unwrapping)

#### 目的
将卷绕在 [-π, π] 范围内的相位展开为连续相位，消除 2π 跳变。

#### 原理
当相邻采样点的相位差超过 π 时，说明发生了卷绕，需要加减 2π 进行修正。

```
原始相位: [0.1, 0.2, -3.08, -2.9]  (在 -π 附近跳变)
解卷绕后: [0.1, 0.2, 3.2, 3.38]   (连续变化)
```

### 2.3 异常值移除 (Outlier Removal)

#### 目的
检测并修正由信号干扰、硬件故障等引起的异常相位值。

#### 方法
使用 Z-score 统计方法：
```python
z_scores = abs((phase - mean) / std)
outliers = z_scores > threshold  # 默认 threshold = 3.0
```

异常值使用线性插值替换。

### 2.4 平滑处理 (Smoothing)

#### 目的
降低高频噪声，保留低频信号趋势。

#### 方法
使用移动平均滤波器：
```python
smoothed[i] = mean(phase[i-half_window : i+half_window+1])
```

### 2.5 噪声滤波 (Noise Filtering)

#### 目的
使用频域方法去除特定频段以上的噪声。

#### 方法
使用 Butterworth 低通滤波器：
```python
b, a = signal.butter(4, cutoff, btype='low')
filtered = signal.filtfilt(b, a, phase)
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 清洗管道流程
```python
def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
    1. 统计计数: _total_processed += 1
    2. 验证输入: validate_phase_data(phase_data)
       - 检查 2D 数组
       - 检查非空
       - 检查值范围 [-π, π]
    3. 解卷绕: unwrap_phase(phase_data)
    4. 移除异常值: remove_outliers(unwrapped)
    5. 平滑: smooth_phase(cleaned)
    6. 噪声滤波: filter_noise(smoothed)
    7. 返回 sanitized_data
    
    异常处理:
    - PhaseSanitizationError: 向上传播
    - 其他异常: 包装为 PhaseSanitizationError，_sanitization_errors += 1
```

#### 3.1.2 解卷绕流程
```python
def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
    1. 根据 unwrapping_method 选择算法:
       - 'numpy': 使用 np.unwrap(axis=1)
       - 'scipy': 使用 np.unwrap(axis=1)
       - 'custom': 逐行调用 np.unwrap
    2. 捕获所有异常，包装为 PhaseSanitizationError
```

#### 3.1.3 异常值移除流程
```python
def remove_outliers(self, phase_data: np.ndarray) -> np.ndarray:
    1. 如果 enable_outlier_removal = False，直接返回
    2. 检测异常值: _detect_outliers()
       - 计算 Z-score
       - 标记 z_scores > outlier_threshold 的点
       - 更新 _outliers_removed 计数
    3. 插值异常值: _interpolate_outliers()
       - 对每个天线 (行)
       - 使用 np.interp 线性插值
    4. 返回 clean_data
```

#### 3.1.4 平滑处理流程
```python
def smooth_phase(self, phase_data: np.ndarray) -> np.ndarray:
    1. 如果 enable_smoothing = False，直接返回
    2. 应用移动平均: _apply_moving_average()
       - 确保窗口大小为奇数
       - 对每个天线 (行)
       - 对每个有效位置 (避开边界)
       - 计算窗口内均值
    3. 返回 smoothed_data
```

#### 3.1.5 噪声滤波流程
```python
def filter_noise(self, phase_data: np.ndarray) -> np.ndarray:
    1. 如果 enable_noise_filtering = False，直接返回
    2. 如果数据长度 < 18，跳过滤波 (filtfilt 要求)
    3. 设计 Butterworth 滤波器:
       - 4 阶
       - 截止频率 = noise_threshold * Nyquist
    4. 应用 filtfilt (零相位滤波)
    5. 返回 filtered_data
```

### 3.2 数据结构

#### 3.2.1 配置字典
```python
_SANITIZER_CONFIG = {
    "unwrapping_method": "numpy",      # 解卷绕算法: numpy/scipy/custom
    "outlier_threshold": 3.0,          # Z-score 阈值
    "smoothing_window": 5,             # 移动平均窗口大小
    "enable_outlier_removal": True,    # 是否启用异常值移除
    "enable_smoothing": True,          # 是否启用平滑
    "enable_noise_filtering": True,    # 是否启用噪声滤波
    "noise_threshold": 0.1,            # 低通滤波截止频率比例
    "phase_range": (-np.pi, np.pi)     # 有效相位范围
}
```

#### 3.2.2 输入输出数组
| 数组 | 形状 | 说明 |
|------|------|------|
| 输入相位 | (n_antennas, n_samples) | 2D 数组，每行一个天线 |
| 输出相位 | (n_antennas, n_samples) | 清洗后的相位，形状不变 |

#### 3.2.3 统计跟踪变量
```python
self._total_processed = 0      # 总处理次数
self._outliers_removed = 0     # 移除的异常值数量
self._sanitization_errors = 0  # 处理错误次数
```

### 3.3 算法细节

#### 3.3.1 Z-score 异常值检测
```python
def _detect_outliers(self, phase_data: np.ndarray) -> np.ndarray:
    # 每行 (天线) 独立计算统计量
    mean = np.mean(phase_data, axis=1, keepdims=True)
    std = np.std(phase_data, axis=1, keepdims=True) + 1e-8  # 避免除零
    z_scores = np.abs((phase_data - mean) / std)
    outlier_mask = z_scores > self.outlier_threshold
    self._outliers_removed += np.sum(outlier_mask)
    return outlier_mask
```

#### 3.3.2 线性插值
```python
def _interpolate_outliers(self, phase_data, outlier_mask):
    clean_data = phase_data.copy()
    for i in range(phase_data.shape[0]):  # 对每个天线
        outliers = outlier_mask[i, :]
        if np.any(outliers):
            valid_indices = np.where(~outliers)[0]
            outlier_indices = np.where(outliers)[0]
            if len(valid_indices) > 1:
                clean_data[i, outlier_indices] = np.interp(
                    outlier_indices, valid_indices, phase_data[i, valid_indices]
                )
    return clean_data
```

#### 3.3.3 移动平均
```python
def _apply_moving_average(self, phase_data, window_size):
    smoothed = phase_data.copy()
    if window_size % 2 == 0:
        window_size += 1  # 确保奇数
    half_window = window_size // 2
    
    for i in range(phase_data.shape[0]):  # 对每个天线
        for j in range(half_window, phase_data.shape[1] - half_window):
            start = j - half_window
            end = j + half_window + 1
            smoothed[i, j] = np.mean(phase_data[i, start:end])
    return smoothed
```

#### 3.3.4 Butterworth 低通滤波
```python
def _apply_low_pass_filter(self, phase_data, threshold):
    filtered = phase_data.copy()
    min_length = 18  # filtfilt 对 4 阶滤波器的要求
    
    if phase_data.shape[1] < min_length:
        return filtered  # 数据太短，跳过滤波
    
    nyquist = 0.5
    cutoff = threshold * nyquist
    b, a = signal.butter(4, cutoff, btype='low')
    
    for i in range(phase_data.shape[0]):
        filtered[i, :] = signal.filtfilt(b, a, phase_data[i, :])
    return filtered
```

### 3.4 异常类型

| 异常类 | 用途 | 触发条件 |
|-------|------|---------|
| `PhaseSanitizationError` | 清洗错误 | 输入维度错误、空数据、值越界、处理失败 |

---

## 4. 关键代码路径与文件引用

### 4.1 源文件路径
| 文件路径 | 说明 |
|---------|------|
| `v1/src/core/phase_sanitizer.py` | 相位清洗器主实现 |
| `v1/tests/unit/test_phase_sanitizer.py` | 本测试文件 |

### 4.2 核心类关系
```
PhaseSanitizer
├── config: Dict[str, Any]
├── logger: Optional[logging.Logger]
├── unwrapping_method: str
├── outlier_threshold: float
├── smoothing_window: int
├── enable_*: bool flags
├── phase_range: Tuple[float, float]
├── _total_processed: int
├── _outliers_removed: int
└── _sanitization_errors: int

Methods:
├── sanitize_phase(phase_data) → np.ndarray
├── unwrap_phase(phase_data) → np.ndarray
├── remove_outliers(phase_data) → np.ndarray
├── smooth_phase(phase_data) → np.ndarray
├── filter_noise(phase_data) → np.ndarray
├── validate_phase_data(phase_data) → bool
└── get_sanitization_statistics() → Dict[str, Any]
```

### 4.3 测试覆盖路径

#### 4.3.1 解卷绕测试
- `test_unwrap_phase_removes_discontinuities`
  - 构造包含 2π 跳变的测试数据
  - 验证解卷绕后相位差 < π
  - 验证输出形状不变

#### 4.3.2 异常值处理测试
- `test_remove_outliers_returns_same_shape`
  - 验证输出形状与输入一致
  - 验证返回 NumPy 数组

#### 4.3.3 平滑测试
- `test_smooth_phase_reduces_noise`
  - 添加高斯噪声到测试数据
  - 验证平滑后方差 ≤ 原始方差
  - 验证输出形状不变

#### 4.3.4 输入验证测试
- `test_sanitize_raises_for_1d_input`
  - 验证 1D 输入抛出 PhaseSanitizationError
  - 验证错误消息包含 "must be 2D"

- `test_sanitize_raises_for_empty_2d_input`
  - 验证空 2D 数组抛出 PhaseSanitizationError
  - 验证错误消息包含 "cannot be empty"

#### 4.3.5 管道集成测试
- `test_sanitize_full_pipeline_integration`
  - 验证完整清洗管道工作正常
  - 验证输出为有限值 (无 NaN/Inf)
  - 验证输出形状与输入一致

#### 4.3.6 性能测试
- `test_sanitize_performance_requirement`
  - 测量处理时间
  - 验证 < 5ms (0.005 秒)

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖
| 模块 | 用途 |
|------|------|
| `typing` | 类型注解 (Dict, Any, Optional, Tuple) |
| `datetime` | 时间戳 (预留) |
| `logging` | 日志记录 |

### 5.2 第三方库依赖
| 库 | 用途 |
|---|------|
| `numpy` | 数组操作、数学计算 |
| `scipy.signal` | Butterworth 滤波器、filtfilt |
| `pytest` | 测试框架 |

### 5.3 内部模块依赖
```python
from src.core.phase_sanitizer import PhaseSanitizer, PhaseSanitizationError
```

### 5.4 与上下游模块的关系
```
上游: CSIExtractor (原始 CSI 数据)
       ↓ 提取相位矩阵
PhaseSanitizer
       ↓ 输出清洗后的相位
下游: DensePose 特征提取、姿态估计算法
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 算法风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 移动平均边界效应 | 中 | 边界点未平滑处理，保留原始值 |
| Z-score 假设正态分布 | 中 | 相位数据可能非正态，影响异常值检测 |
| 固定滤波器阶数 | 低 | 4 阶 Butterworth 可能不适合所有场景 |
| 无自适应阈值 | 中 | outlier_threshold 固定为 3.0，无法适应不同信噪比 |

#### 6.1.2 性能风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| Python 循环开销 | 中 | _apply_moving_average 使用纯 Python 循环 |
| filtfilt 延迟 | 低 | 零相位滤波需要双向遍历，延迟 = 数据长度 |
| 无批处理优化 | 低 | 逐天线处理，未利用 SIMD 优化 |

#### 6.1.3 功能风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 无相位展开方向选择 | 低 | 默认沿 axis=1 (时间)，无法沿子载波方向展开 |
| 无多天线联合处理 | 中 | 各天线独立处理，未利用天线间相关性 |
| 无实时流式支持 | 中 | 需要完整数组，不支持逐样本处理 |

### 6.2 边界条件

#### 6.2.1 已处理的边界
- 输入维度验证 (必须为 2D)
- 空数据检测
- 相位范围验证 ([-π, π])
- 数据长度检查 (滤波需要 ≥18 样本)
- 窗口大小奇数化

#### 6.2.2 潜在边界问题
- **单样本数据**: (n, 1) 形状数据无法应用大多数滤波器
- **全异常值**: 如果所有点都是异常值，插值将失败
- **极端 SNR**: 极低信噪比时 Z-score 可能失效

### 6.3 改进建议

#### 6.3.1 算法改进
1. **添加中值滤波选项**
   ```python
   def _apply_median_filter(self, phase_data, window_size):
       from scipy.ndimage import median_filter
       return median_filter(phase_data, size=(1, window_size))
   ```

2. **实现自适应阈值**
   ```python
   def _detect_outliers_adaptive(self, phase_data):
       # 使用 MAD (Median Absolute Deviation) 替代 Z-score
       median = np.median(phase_data, axis=1, keepdims=True)
       mad = np.median(np.abs(phase_data - median), axis=1, keepdims=True)
       modified_z_scores = 0.6745 * (phase_data - median) / mad
       return np.abs(modified_z_scores) > self.outlier_threshold
   ```

3. **添加卡尔曼滤波选项**
   ```python
   # 用于时序相位数据的递归估计
   from filterpy.kalman import KalmanFilter
   ```

4. **实现小波去噪**
   ```python
   # 使用离散小波变换进行多分辨率去噪
   import pywt
   coeffs = pywt.wavedec(phase_data, 'db4', level=3)
   ```

#### 6.3.2 性能优化
1. **Numba JIT 加速**
   ```python
   from numba import jit
   
   @jit(nopython=True)
   def _apply_moving_average_fast(phase_data, window_size):
       # 编译加速版本
       ...
   ```

2. **NumPy 向量化**
   ```python
   # 使用卷积替代循环
   kernel = np.ones(window_size) / window_size
   smoothed = np.apply_along_axis(
       lambda x: np.convolve(x, kernel, mode='same'), 
       1, phase_data
   )
   ```

3. **批处理接口**
   ```python
   def sanitize_batch(self, phase_batch: np.ndarray) -> np.ndarray:
       """处理批次数据 (B, n_antennas, n_samples)"""
       return np.array([self.sanitize_phase(p) for p in phase_batch])
   ```

#### 6.3.3 功能增强
1. **添加质量评估**
   ```python
   def assess_quality(self, phase_data) -> Dict[str, float]:
       return {
           'snr_estimate': self._estimate_snr(phase_data),
           'continuity_score': self._check_continuity(phase_data),
           'outlier_ratio': self._calculate_outlier_ratio(phase_data),
       }
   ```

2. **实现流式处理**
   ```python
   class StreamingPhaseSanitizer:
       def __init__(self, config):
           self.buffer = []
           self.buffer_size = config['buffer_size']
       
       def process_sample(self, sample: float) -> Optional[float]:
           self.buffer.append(sample)
           if len(self.buffer) >= self.buffer_size:
               result = self.sanitize_phase(np.array(self.buffer))
               self.buffer = self.buffer[result.size // 2:]
               return result[result.size // 2]
           return None
   ```

3. **添加可视化支持**
   ```python
   def visualize_pipeline(self, phase_data):
       """返回每个处理阶段的可视化数据"""
       stages = {
           'raw': phase_data,
           'unwrapped': self.unwrap_phase(phase_data),
           'outliers_removed': self.remove_outliers(...),
           'smoothed': self.smooth_phase(...),
           'filtered': self.filter_noise(...),
       }
       return stages
   ```

#### 6.3.4 测试增强
1. **添加基准测试**
   ```python
   def test_benchmark_large_data():
       # 测试大数据集 (1000+ 天线 × 10000+ 样本) 的性能
   ```

2. **添加精度测试**
   ```python
   def test_accuracy_on_synthetic_data():
       # 使用已知地面真值的合成数据验证清洗精度
   ```

3. **添加鲁棒性测试**
   ```python
   def test_robustness_to_extreme_noise():
       # 测试在极端噪声条件下的表现
   ```

---

## 7. 附录

### 7.1 相位解卷绕数学原理
给定卷绕相位序列 φ[n] ∈ [-π, π]，解卷绕相位 ψ[n] 满足：

```
ψ[0] = φ[0]
ψ[n] = ψ[n-1] + wrap(φ[n] - φ[n-1])

其中 wrap(Δ) = Δ + 2πk, k ∈ ℤ 使得 wrap(Δ) ∈ [-π, π]
```

### 7.2 Butterworth 滤波器特性
- **4 阶**: 滚降速率 24 dB/octave
- **零相位**: 使用 filtfilt 实现，无相位失真
- **截止频率**: 归一化到 Nyquist 频率 (0.5)

### 7.3 性能基准
- **目标延迟**: < 5ms (已实现)
- **典型数据**: 3 天线 × 100 样本
- **测试硬件**: 普通 x86 CPU

### 7.4 相关文档
- `test_phase_sanitizer_tdd.py`: TDD 风格详细测试
- NumPy unwrap: https://numpy.org/doc/stable/reference/generated/numpy.unwrap.html
- SciPy filtfilt: https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.filtfilt.html
