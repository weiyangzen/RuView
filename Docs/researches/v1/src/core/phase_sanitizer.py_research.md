# v1/src/core/phase_sanitizer.py 研究文档

## 场景与职责

`v1/src/core/phase_sanitizer.py` 是 WiFi-DensePose 系统的相位数据消毒模块，专门负责处理 CSI（Channel State Information）中的相位分量。由于 WiFi 信号的相位数据存在 2π 跳变（wrap-around）、异常值和高频噪声等问题，该模块提供了一套完整的相位数据清洗流程，确保相位数据的连续性和可靠性，为后续的姿态估计提供高质量的输入。

该模块在系统中的定位：
- **所属层级**：核心数据预处理层（Core Preprocessing Layer）
- **上游调用方**：`pose_service.py`（姿态估计服务，通过 `sanitize_phase()` 调用）
- **下游依赖**：`csi_processor.py`（CSI 处理器，提供原始相位数据）
- **设计模式**：管道模式（Pipeline Pattern）+ 策略模式（解卷绕方法选择）

**核心职责**：
1. 相位解卷绕（Phase Unwrapping）：消除 2π 跳变，恢复连续相位
2. 异常值检测与移除：使用 Z-score 方法识别并插值异常相位点
3. 相位平滑：应用移动平均滤波减少随机噪声
4. 噪声过滤：使用 Butterworth 低通滤波器去除高频噪声
5. 数据验证：确保输入数据格式和数值范围正确

## 功能点目的

### 1. 相位解卷绕 (`unwrap_phase`)
- **目的**：解决相位数据的 2π 跳变问题，将相位从 `[-π, π]` 范围展开为连续值
- **支持方法**：
  - `numpy`：使用 NumPy 的 `unwrap` 函数，沿子载波轴解卷绕
  - `scipy`：使用 SciPy 的 `unwrap` 函数（当前实现与 numpy 相同）
  - `custom`：自定义逐天线解卷绕算法
- **数学原理**：检测相邻采样点间的相位跳变，当跳变超过 π 时加减 2π

### 2. 异常值移除 (`remove_outliers`)
- **目的**：识别并修正由多径效应或测量误差引起的异常相位值
- **检测方法**：Z-score 统计方法
  ```
  z_score = |x - μ| / σ
  outlier if z_score > threshold
  ```
- **修正方法**：线性插值，使用相邻有效值填充异常位置

### 3. 相位平滑 (`smooth_phase`)
- **目的**：减少随机噪声，保留相位趋势
- **实现方法**：移动平均滤波（Moving Average）
- **窗口处理**：自动将偶数窗口调整为奇数，确保对称性
- **边界处理**：仅处理中间区域，边界点保持原值

### 4. 噪声过滤 (`filter_noise`)
- **目的**：去除高频噪声成分
- **实现方法**：4 阶 Butterworth 低通滤波器
- **截止频率**：`cutoff = noise_threshold * nyquist`（nyquist = 0.5）
- **滤波器特性**：零相位失真（使用 `filtfilt` 双向滤波）

### 5. 完整消毒流水线 (`sanitize_phase`)
- **目的**：提供一键式相位数据清洗接口
- **处理流程**：验证 → 解卷绕 → 异常值移除 → 平滑 → 噪声过滤

## 具体技术实现

### 关键流程

```
相位数据处理流水线：
┌─────────────────┐
│ Raw Phase Data  │  输入: (n_antennas, n_subcarriers) 的 2D 数组
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Validate     │  检查: 2D 数组、非空、数值范围 [-π, π]
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Unwrap Phase   │  消除 2π 跳变，恢复连续相位
│  (numpy/scipy/  │
│   custom)       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Remove Outliers │  Z-score 检测 + 线性插值
│  (optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Smooth Phase   │  移动平均滤波
│  (optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Filter Noise   │  Butterworth 低通滤波
│  (optional)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Sanitized Phase │  输出: 清洗后的相位数据
└─────────────────┘
```

### 数据结构

#### PhaseSanitizer (消毒器类)
```python
class PhaseSanitizer:
    # 核心配置参数
    unwrapping_method: str      # 解卷绕方法: 'numpy' | 'scipy' | 'custom'
    outlier_threshold: float    # Z-score 异常值阈值
    smoothing_window: int       # 平滑窗口大小
    
    # 可选功能开关
    enable_outlier_removal: bool    # 默认 True
    enable_smoothing: bool          # 默认 True
    enable_noise_filtering: bool    # 默认 False
    
    # 噪声过滤参数
    noise_threshold: float      # 噪声阈值 (默认 0.05)
    phase_range: Tuple[float, float]  # 有效相位范围 (默认 (-π, π))
    
    # 统计追踪
    _total_processed: int       # 总处理次数
    _outliers_removed: int      # 移除的异常值数量
    _sanitization_errors: int   # 处理错误次数
```

### 关键算法实现

#### 1. Z-score 异常值检测 (`_detect_outliers`)
```python
def _detect_outliers(self, phase_data: np.ndarray) -> np.ndarray:
    # 计算每行的均值和标准差
    mean = np.mean(phase_data, axis=1, keepdims=True)
    std = np.std(phase_data, axis=1, keepdims=True) + 1e-8  # 避免除零
    
    # 计算 Z-score
    z_scores = np.abs((phase_data - mean) / std)
    
    # 标记异常值
    outlier_mask = z_scores > self.outlier_threshold
    
    # 更新统计
    self._outliers_removed += np.sum(outlier_mask)
    
    return outlier_mask
```

#### 2. 线性插值修正 (`_interpolate_outliers`)
```python
def _interpolate_outliers(self, phase_data: np.ndarray, outlier_mask: np.ndarray) -> np.ndarray:
    clean_data = phase_data.copy()
    
    for i in range(phase_data.shape[0]):  # 遍历每根天线
        outliers = outlier_mask[i, :]
        if np.any(outliers):
            valid_indices = np.where(~outliers)[0]  # 有效值索引
            outlier_indices = np.where(outliers)[0]  # 异常值索引
            
            if len(valid_indices) > 1:
                # 线性插值
                clean_data[i, outlier_indices] = np.interp(
                    outlier_indices, 
                    valid_indices, 
                    phase_data[i, valid_indices]
                )
    
    return clean_data
```

#### 3. 移动平均平滑 (`_apply_moving_average`)
```python
def _apply_moving_average(self, phase_data: np.ndarray, window_size: int) -> np.ndarray:
    smoothed_data = phase_data.copy()
    
    # 确保窗口为奇数
    if window_size % 2 == 0:
        window_size += 1
    
    half_window = window_size // 2
    
    # 仅处理中间区域（边界保持原值）
    for i in range(phase_data.shape[0]):      # 遍历天线
        for j in range(half_window, phase_data.shape[1] - half_window):  # 遍历子载波
            start_idx = j - half_window
            end_idx = j + half_window + 1
            smoothed_data[i, j] = np.mean(phase_data[i, start_idx:end_idx])
    
    return smoothed_data
```

#### 4. Butterworth 低通滤波 (`_apply_low_pass_filter`)
```python
def _apply_low_pass_filter(self, phase_data: np.ndarray, threshold: float) -> np.ndarray:
    filtered_data = phase_data.copy()
    
    # 最小数据长度检查（filtfilt 需要足够数据）
    min_filter_length = 18  # 4 阶滤波器要求
    if phase_data.shape[1] < min_filter_length:
        return filtered_data  # 跳过小数组
    
    # 设计 4 阶 Butterworth 低通滤波器
    nyquist = 0.5
    cutoff = threshold * nyquist
    b, a = signal.butter(4, cutoff, btype='low')
    
    # 对每根天线应用零相位滤波
    for i in range(phase_data.shape[0]):
        filtered_data[i, :] = signal.filtfilt(b, a, phase_data[i, :])
    
    return filtered_data
```

#### 5. 数据验证 (`validate_phase_data`)
```python
def validate_phase_data(self, phase_data: np.ndarray) -> bool:
    # 检查维度
    if phase_data.ndim != 2:
        raise PhaseSanitizationError("Phase data must be 2D array")
    
    # 检查非空
    if phase_data.size == 0:
        raise PhaseSanitizationError("Phase data cannot be empty")
    
    # 检查数值范围
    min_val, max_val = self.phase_range
    if np.any(phase_data < min_val) or np.any(phase_data > max_val):
        raise PhaseSanitizationError(f"Phase values outside valid range [{min_val}, {max_val}]")
    
    return True
```

## 关键代码路径与文件引用

### 内部文件引用

| 引用路径 | 类型 | 说明 |
|----------|------|------|
| `scipy.signal` | 外部库 | 信号处理（butter 滤波器、filtfilt） |
| `numpy` | 外部库 | 数值计算（unwrap、统计运算） |

### 被引用位置

| 引用方 | 文件路径 | 引用方式 |
|--------|----------|----------|
| PoseService | `v1/src/services/pose_service.py:20` | `from src.core.phase_sanitizer import PhaseSanitizer` |
| PoseService | `v1/src/services/pose_service.py:223` | `sanitized_phase = self.phase_sanitizer.sanitize(phase_data)` |
| 单元测试 | `v1/tests/unit/test_phase_sanitizer.py:5` | `from src.core.phase_sanitizer import PhaseSanitizer, PhaseSanitizationError` |
| 单元测试 | `v1/tests/unit/test_phase_sanitizer_tdd.py` | TDD 测试套件 |

### 调用链分析

```
调用链：
pose_service.py:estimate_poses()
    └── pose_service.py:_process_csi()
        └── phase_sanitizer.sanitize_phase()  [注意：实际调用的是 sanitize()，但类中实现为 sanitize_phase()]
            ├── validate_phase_data()
            ├── unwrap_phase()
            ├── remove_outliers()
            ├── smooth_phase()
            └── filter_noise()
```

**注意**：`pose_service.py` 第 223 行调用的是 `self.phase_sanitizer.sanitize()`，但类中实际方法名为 `sanitize_phase()`。这可能是一个潜在的调用错误，或者 `sanitize` 是 `sanitize_phase` 的别名（当前代码中未定义）。

## 依赖与外部交互

### 直接依赖

```python
import numpy as np              # 数值计算
import logging                  # 日志记录
from typing import Dict, Any, Optional, Tuple  # 类型提示
from datetime import datetime, timezone  # 时间戳
from scipy import signal        # 信号处理（Butterworth 滤波器）
```

### 配置参数交互

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `unwrapping_method` | str | 必需 | 解卷绕方法：'numpy' / 'scipy' / 'custom' |
| `outlier_threshold` | float | 必需 | Z-score 异常值阈值 |
| `smoothing_window` | int | 必需 | 平滑窗口大小 |
| `enable_outlier_removal` | bool | True | 启用异常值移除 |
| `enable_smoothing` | bool | True | 启用相位平滑 |
| `enable_noise_filtering` | bool | False | 启用噪声过滤 |
| `noise_threshold` | float | 0.05 | 噪声过滤阈值 |
| `phase_range` | Tuple[float, float] | (-π, π) | 有效相位范围 |

### 数据流交互

```
输入数据：
┌─────────────────────────────────────────────────────────────┐
│ phase_data: np.ndarray                                      │
│ - Shape: (n_antennas, n_subcarriers)                        │
│ - Dtype: float64                                            │
│ - Range: [-π, π] (wrapped)                                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │  PhaseSanitizer   │
                    │  sanitize_phase() │
                    └───────────────────┘
                              │
                              ▼
输出数据：
┌─────────────────────────────────────────────────────────────┐
│ sanitized_data: np.ndarray                                  │
│ - Shape: (n_antennas, n_subcarriers)                        │
│ - Dtype: float64                                            │
│ - Range: 无限制 (unwrapped)                                 │
│ - Characteristics: 连续、平滑、无异常值                      │
└─────────────────────────────────────────────────────────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **方法调用不匹配**：`pose_service.py` 调用 `sanitize()` 但类中定义的是 `sanitize_phase()`
   - **风险等级**：高
   - **建议**：统一方法名，或添加别名
   ```python
   def sanitize(self, phase_data: np.ndarray) -> np.ndarray:
       """Alias for sanitize_phase for backward compatibility."""
       return self.sanitize_phase(phase_data)
   ```

2. **滤波器边界效应**：`filtfilt` 在数据边界处可能产生失真
   - **当前处理**：小数组（< 18 采样点）跳过滤波
   - **改进建议**：添加边界填充（padding）策略

3. **移动平均边界处理**：当前实现仅处理中间区域，边界数据未平滑
   - **影响**：边界子载波的相位精度可能较低
   - **改进建议**：使用对称填充或减小边界窗口

4. **Z-score 局限性**：假设数据服从正态分布，对于多峰分布效果不佳
   - **场景**：多径效应严重时，相位分布可能非正态
   - **改进建议**：考虑使用 IQR（四分位距）方法

### 边界条件

| 边界条件 | 处理逻辑 | 状态 |
|----------|----------|------|
| 空数组 | `validate_phase_data` 抛出 `PhaseSanitizationError` | ✅ 已处理 |
| 1D 数组 | `validate_phase_data` 抛出 `PhaseSanitizationError` | ✅ 已处理 |
| 相位超出范围 | `validate_phase_data` 抛出 `PhaseSanitizationError` | ✅ 已处理 |
| 小数组滤波 (< 18) | `_apply_low_pass_filter` 跳过滤波 | ✅ 已处理 |
| 偶数平滑窗口 | `_apply_moving_average` 自动调整为奇数 | ✅ 已处理 |
| 全异常值行 | `_interpolate_outliers` 保持原值（valid_indices < 2）| ✅ 已处理 |

### 性能瓶颈

1. **Python 循环**：`_apply_moving_average` 使用嵌套 Python 循环
   - **复杂度**：O(n_antennas × n_subcarriers × window_size)
   - **优化建议**：使用 NumPy 卷积 `np.convolve` 或 SciPy `uniform_filter1d`

2. **逐天线滤波**：`_apply_low_pass_filter` 逐天线调用 `filtfilt`
   - **优化建议**：使用向量化操作或并行处理

### 改进建议

1. **向量化移动平均**
```python
def _apply_moving_average_vectorized(self, phase_data: np.ndarray, window_size: int) -> np.ndarray:
    """使用卷积实现向量化移动平均"""
    if window_size % 2 == 0:
        window_size += 1
    
    kernel = np.ones(window_size) / window_size
    smoothed = np.zeros_like(phase_data)
    
    for i in range(phase_data.shape[0]):
        # 使用 'same' 模式保持输出尺寸
        smoothed[i, :] = np.convolve(phase_data[i, :], kernel, mode='same')
    
    return smoothed
```

2. **添加相位连续性检查**
```python
def check_phase_continuity(self, phase_data: np.ndarray, threshold: float = np.pi) -> bool:
    """检查相位数据是否连续（无跳变）"""
    diffs = np.diff(phase_data, axis=1)
    return np.all(np.abs(diffs) < threshold)
```

3. **实现自适应阈值**
```python
def _adaptive_outlier_threshold(self, phase_data: np.ndarray) -> float:
    """基于数据分布自适应调整异常值阈值"""
    # 使用 MAD (Median Absolute Deviation) 替代 Z-score
    median = np.median(phase_data, axis=1, keepdims=True)
    mad = np.median(np.abs(phase_data - median), axis=1, keepdims=True)
    # 阈值 = median + 3 * 1.4826 * MAD
    return median + 3 * 1.4826 * mad
```

4. **添加处理时间监控**
```python
import time

def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
    start_time = time.perf_counter()
    # ... 处理逻辑 ...
    elapsed = time.perf_counter() - start_time
    self.logger.debug(f"Phase sanitization took {elapsed*1000:.2f}ms")
    return sanitized_data
```

5. **支持 GPU 加速**
```python
try:
    import cupy as cp
    GPU_AVAILABLE = True
except ImportError:
    GPU_AVAILABLE = False

def _apply_moving_average_gpu(self, phase_data: np.ndarray, window_size: int) -> np.ndarray:
    """使用 CuPy 实现 GPU 加速的移动平均"""
    if not GPU_AVAILABLE:
        return self._apply_moving_average(phase_data, window_size)
    
    phase_gpu = cp.asarray(phase_data)
    # ... GPU 实现 ...
    return cp.asarray(phase_gpu)
```
