# v1/src/core/csi_processor.py 研究文档

## 场景与职责

`v1/src/core/csi_processor.py` 是 WiFi-DensePose 系统的核心数据处理模块，负责 CSI（Channel State Information）数据的完整处理流水线。该模块实现了从原始 CSI 数据到人体检测结果的端到端处理，包括数据预处理、特征提取和人体存在检测三个主要阶段。

该模块在系统中的定位：
- **所属层级**：核心业务逻辑层（Core Processing Layer）
- **上游调用方**：`pose_service.py`（姿态估计服务，通过 `process_csi_data()` 调用）
- **下游依赖**：`hardware/csi_extractor.py`（CSIData 数据结构定义）
- **设计模式**：管道模式（Pipeline Pattern）+ 策略模式（Strategy Pattern）

**核心职责**：
1. CSI 数据预处理（去噪、加窗、归一化）
2. 多维度特征提取（幅度、相位、相关性、多普勒频移）
3. 人体存在检测与置信度计算
4. 处理历史管理与统计追踪

## 功能点目的

### 1. 数据预处理 (`preprocess_csi_data`)
- **目的**：清理原始 CSI 数据，消除噪声和异常值
- **处理步骤**：噪声过滤 → Hamming 窗加窗 → 幅度归一化
- **输出**：标准化的 CSIData 对象

### 2. 特征提取 (`extract_features`)
- **目的**：从预处理后的 CSI 数据中提取可用于人体检测的特征向量
- **提取特征**：
  - 幅度统计特征（均值、方差）
  - 相位差分特征
  - 天线间相关性矩阵
  - 多普勒频移特征（基于时序相位缓存）
  - 功率谱密度

### 3. 人体检测 (`detect_human_presence`)
- **目的**：基于提取的特征判断场景中是否有人体存在
- **检测逻辑**：运动模式分析 → 置信度计算 → 时序平滑 → 阈值判断
- **输出**：`HumanDetectionResult` 包含检测结果、置信度和运动评分

### 4. 流水线处理 (`process_csi_data`)
- **目的**：提供异步接口，串联预处理→特征提取→人体检测的完整流程
- **特点**：支持错误统计、历史记录管理

## 具体技术实现

### 关键流程

```
CSI 数据处理流水线：
┌─────────────────┐
│  Raw CSI Data   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Preprocessing  │────▶│Feature Extraction│────▶│ Human Detection │
│  - Noise removal│     │  - Amplitude     │     │  - Motion analysis
│  - Windowing    │     │  - Phase         │     │  - Confidence   │
│  - Normalize    │     │  - Correlation   │     │  - Smoothing    │
└─────────────────┘     │  - Doppler       │     └─────────────────┘
                        └─────────────────┘              │
                                                         ▼
                                              ┌─────────────────┐
                                              │Detection Result │
                                              └─────────────────┘
```

### 数据结构

#### CSIFeatures (特征数据类)
```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray          # 各子载波幅度均值 (n_subcarriers,)
    amplitude_variance: np.ndarray      # 各子载波幅度方差 (n_subcarriers,)
    phase_difference: np.ndarray        # 相位差分特征
    correlation_matrix: np.ndarray      # 天线间相关性矩阵 (n_antennas, n_antennas)
    doppler_shift: np.ndarray           # 多普勒频移特征 (64 bins)
    power_spectral_density: np.ndarray  # 功率谱密度 (128 bins)
    timestamp: datetime                 # 处理时间戳
    metadata: Dict[str, Any]            # 处理参数等元数据
```

#### HumanDetectionResult (检测结果类)
```python
@dataclass
class HumanDetectionResult:
    human_detected: bool       # 是否检测到人体
    confidence: float          # 检测置信度 [0, 1]
    motion_score: float        # 运动评分 [0, 1]
    timestamp: datetime        # 检测时间戳
    features: CSIFeatures      # 关联的特征数据
    metadata: Dict[str, Any]   # 阈值等元数据
```

#### CSIProcessor (处理器类)
```python
class CSIProcessor:
    # 核心配置参数
    sampling_rate: int              # 采样率 (Hz)
    window_size: int                # 处理窗口大小
    overlap: float                  # 窗口重叠率 [0, 1)
    noise_threshold: float          # 噪声阈值 (dB)
    human_detection_threshold: float # 人体检测阈值 (默认 0.8)
    smoothing_factor: float         # 时序平滑因子 (默认 0.9)
    max_history_size: int           # 历史记录最大长度 (默认 500)
    
    # 功能开关
    enable_preprocessing: bool      # 启用预处理
    enable_feature_extraction: bool # 启用特征提取
    enable_human_detection: bool    # 启用人体检测
    
    # 状态管理
    csi_history: deque              # CSI 数据历史
    _phase_cache: deque             # 相位缓存（用于多普勒计算）
    _doppler_window: int            # 多普勒计算窗口
    previous_detection_confidence: float  # 上一帧置信度（用于平滑）
```

### 关键算法实现

#### 1. 噪声移除算法 (`_remove_noise`)
```python
def _remove_noise(self, csi_data: CSIData) -> CSIData:
    # 将幅度转换为 dB 尺度
    amplitude_db = 20 * np.log10(np.abs(csi_data.amplitude) + 1e-12)
    # 基于阈值创建掩码
    noise_mask = amplitude_db > self.noise_threshold
    # 应用掩码过滤
    filtered_amplitude = csi_data.amplitude.copy()
    filtered_amplitude[~noise_mask] = 0
```

#### 2. Hamming 窗加窗 (`_apply_windowing`)
```python
def _apply_windowing(self, csi_data: CSIData) -> CSIData:
    # 生成 Hamming 窗减少频谱泄漏
    window = scipy.signal.windows.hamming(csi_data.num_subcarriers)
    windowed_amplitude = csi_data.amplitude * window[np.newaxis, :]
```

#### 3. 多普勒特征提取 (`_extract_doppler_features`)
```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    """
    使用缓存的相位值实现 O(1) 访问，避免重复计算。
    仅使用最近 doppler_window 帧（默认 64）控制计算复杂度。
    """
    if len(self._phase_cache) >= 2:
        # 从缓存获取最近窗口的相位数据
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 计算时序相位差分
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 计算多普勒频谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=64)) ** 2
```

#### 4. 运动模式分析 (`_analyze_motion_patterns`)
```python
def _analyze_motion_patterns(self, features: CSIFeatures) -> float:
    # 方差评分：高方差表示运动
    variance_score = np.mean(features.amplitude_variance)
    # 相关性评分：偏离单位矩阵表示天线间相关性变化
    correlation_score = np.mean(np.abs(features.correlation_matrix - np.eye(...)))
    # 加权组合
    motion_score = 0.6 * variance_score + 0.4 * correlation_score
    return np.clip(motion_score, 0.0, 1.0)
```

#### 5. 时序平滑 (`_apply_temporal_smoothing`)
```python
def _apply_temporal_smoothing(self, raw_confidence: float) -> float:
    # 指数移动平均 (EMA)
    smoothed = (self.smoothing_factor * self.previous_detection_confidence + 
                (1 - self.smoothing_factor) * raw_confidence)
    self.previous_detection_confidence = smoothed
    return smoothed
```

## 关键代码路径与文件引用

### 内部文件引用

| 引用路径 | 类型 | 说明 |
|----------|------|------|
| `..hardware.csi_extractor` | 条件导入 | CSIData 类定义，支持测试环境回退导入 |
| `scipy.signal` | 外部库 | 信号处理（Hamming 窗、Butterworth 滤波） |
| `scipy.fft` | 外部库 | 快速傅里叶变换（多普勒频谱计算） |

### 被引用位置

| 引用方 | 文件路径 | 引用方式 |
|--------|----------|----------|
| PoseService | `v1/src/services/pose_service.py:19` | `from src.core.csi_processor import CSIProcessor` |
| 单元测试 | `v1/tests/unit/test_csi_processor.py:6` | `from src.core.csi_processor import CSIProcessor, CSIFeatures` |
| 单元测试 | `v1/tests/unit/test_csi_processor_tdd.py` | TDD 测试套件 |
| 集成测试 | `v1/tests/integration/test_csi_pipeline.py` | 集成测试 |

## 依赖与外部交互

### 直接依赖

```python
import asyncio          # 异步处理支持
import logging          # 日志记录
import numpy as np      # 数值计算
from datetime import datetime, timezone  # 时间戳
from typing import Dict, Any, Optional, List  # 类型提示
from dataclasses import dataclass  # 数据类
from collections import deque      # 双端队列（历史缓存）
import scipy.signal     # 信号处理
import scipy.fft        # FFT 变换
```

### 数据流交互

```
输入数据流：
┌─────────────────────────────────────────────────────────────┐
│ CSIData (from csi_extractor)                                │
│ - timestamp: datetime                                       │
│ - amplitude: np.ndarray (n_antennas, n_subcarriers)         │
│ - phase: np.ndarray (n_antennas, n_subcarriers)             │
│ - frequency: float                                          │
│ - bandwidth: float                                          │
│ - num_subcarriers: int                                      │
│ - num_antennas: int                                         │
│ - snr: float                                                │
│ - metadata: Dict[str, Any]                                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │   CSIProcessor    │
                    │  process_csi_data │
                    └───────────────────┘
                              │
                              ▼
输出数据流：
┌─────────────────────────────────────────────────────────────┐
│ HumanDetectionResult                                        │
│ - human_detected: bool                                      │
│ - confidence: float (0-1)                                   │
│ - motion_score: float (0-1)                                 │
│ - timestamp: datetime                                       │
│ - features: CSIFeatures                                     │
│ - metadata: Dict[str, Any]                                  │
└─────────────────────────────────────────────────────────────┘
```

### 配置参数交互

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `sampling_rate` | int | 必需 | 采样率，影响多普勒计算 |
| `window_size` | int | 必需 | 处理窗口大小 |
| `overlap` | float | 必需 | 窗口重叠率 [0, 1) |
| `noise_threshold` | float | 必需 | 噪声阈值 (dB) |
| `human_detection_threshold` | float | 0.8 | 人体检测置信度阈值 |
| `smoothing_factor` | float | 0.9 | 时序平滑因子 |
| `max_history_size` | int | 500 | 历史记录最大长度 |
| `doppler_window` | int | 64 | 多普勒计算窗口 |

## 风险、边界与改进建议

### 潜在风险

1. **内存泄漏风险**：`csi_history` 和 `_phase_cache` 使用 `deque` 限制大小，但如果 `max_history_size` 设置过大，仍可能消耗大量内存
   - **缓解**：已在 `__init__` 中设置 `maxlen`，但需确保配置合理

2. **数值稳定性**：多普勒计算中的除零风险
   ```python
   # 当前代码已处理
   max_val = np.max(doppler_spectrum)
   if max_val > 0:
       doppler_spectrum = doppler_spectrum / max_val
   ```

3. **时序依赖**：多普勒特征计算依赖历史数据，前 `_doppler_window` 帧结果不准确
   - **影响**：系统启动初期的检测精度可能较低

4. **异常处理粒度**：`process_csi_data` 使用 broad exception catching，可能掩盖特定错误
   ```python
   except Exception as e:
       self._processing_errors += 1
       raise CSIProcessingError(f"Pipeline processing failed: {e}")
   ```

### 边界条件

| 边界条件 | 处理逻辑 | 状态 |
|----------|----------|------|
| 空 CSI 数据 | 依赖下游 `csi_extractor` 验证 | 外部保证 |
| 单帧数据（多普勒计算） | `len(_phase_cache) < 2` 时返回零数组 | ✅ 已处理 |
| 配置缺失 | `_validate_config` 抛出 `ValueError` | ✅ 已处理 |
| 特征提取禁用 | `enable_feature_extraction=False` 返回 `None` | ✅ 已处理 |
| 人体检测禁用 | `enable_human_detection=False` 返回 `None` | ✅ 已处理 |

### 性能瓶颈

1. **多普勒计算复杂度**：FFT 计算在 `_doppler_window` 较大时可能成为瓶颈
   - **优化建议**：考虑使用滑动窗口 FFT 或 Goertzel 算法

2. **相关性矩阵计算**：`np.corrcoef` 复杂度为 O(n³)，天线数多时开销大
   - **优化建议**：考虑使用增量更新或近似算法

3. **Python 循环**：`_apply_moving_average` 使用嵌套 Python 循环
   - **优化建议**：使用 NumPy 向量化操作或 Numba JIT

### 改进建议

1. **添加性能监控装饰器**
```python
import time
from functools import wraps

def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        logger.debug(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper
```

2. **实现批处理接口**
```python
async def process_batch(self, csi_batch: List[CSIData]) -> List[HumanDetectionResult]:
    """批量处理 CSI 数据，利用 NumPy 并行计算优化"""
    # 实现批量处理逻辑
    pass
```

3. **添加特征重要性分析**
```python
def get_feature_importance(self) -> Dict[str, float]:
    """返回各特征对人体检测的贡献度，用于模型调试"""
    # 基于权重或历史统计计算特征重要性
    pass
```

4. **实现自适应阈值**
```python
def _adaptive_threshold(self, baseline_confidence: float) -> float:
    """根据环境噪声自适应调整检测阈值"""
    # 基于历史统计动态调整阈值
    pass
```

5. **增强可观测性**
```python
@dataclass
class ProcessingMetrics:
    preprocessing_time_ms: float
    feature_extraction_time_ms: float
    detection_time_ms: float
    total_time_ms: float
    cache_hit_rate: float
```
