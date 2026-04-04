# v1/src/core 深度研究报告

> 研究范围：v1/src/core 目录下的核心处理模块
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/core` 是 WiFi-DensePose 系统的**核心数据处理层**，位于硬件抽象层（`src/hardware`）与业务服务层（`src/services`）之间。该模块负责将原始 CSI（Channel State Information）数据转换为可用于人体姿态估计的高级特征。

### 1.2 核心职责

| 组件 | 职责描述 |
|------|----------|
| `CSIProcessor` | CSI 数据预处理、特征提取、人体存在检测 |
| `PhaseSanitizer` | 相位数据清洗（解卷绕、去噪、平滑） |
| `RouterInterface` | 路由器硬件连接与 CSI 数据采集（注：实际实现位于 `src/hardware/router_interface.py`，此处为兼容层） |

### 1.3 系统上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                      WiFi-DensePose System                       │
├─────────────────────────────────────────────────────────────────┤
│  API Layer (FastAPI)                                             │
│       ↓                                                          │
│  Service Layer (pose_service.py, hardware_service.py)           │
│       ↓                                                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              CORE LAYER (v1/src/core)                     │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │   │
│  │  │CSIProcessor  │  │PhaseSanitizer│  │RouterInterface│    │   │
│  │  │(数据处理)    │  │(相位清洗)    │  │(硬件接口)     │    │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘    │   │
│  └──────────────────────────────────────────────────────────┘   │
│       ↓                                                          │
│  Hardware Layer (csi_extractor.py, router_interface.py)         │
│       ↓                                                          │
│  Physical Hardware (ESP32 / Router with CSI firmware)           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CSIProcessor - CSI 数据处理器

**设计目标**：将原始 CSI 数据转换为可用于深度学习模型的人体检测特征

**核心功能点**：

1. **数据预处理流水线** (`preprocess_csi_data`)
   - 噪声滤除：基于阈值的幅度滤波
   - 窗函数处理：Hamming 窗减少频谱泄漏
   - 幅度归一化：单位方差标准化

2. **特征提取** (`extract_features`)
   - 幅度统计特征：均值、方差（每子载波）
   - 相位差分特征：相邻子载波相位差
   - 相关性特征：天线间幅度相关性矩阵
   - 多普勒特征：基于时序相位差分的频谱分析
   - 功率谱密度：频域能量分布

3. **人体存在检测** (`detect_human_presence`)
   - 运动模式分析：基于方差和相关性评分
   - 置信度计算：多指标加权融合
   - 时序平滑：指数移动平均抑制抖动

### 2.2 PhaseSanitizer - 相位清洗器

**设计目标**：解决 CSI 相位数据中的卷绕、噪声和异常值问题

**核心功能点**：

1. **相位解卷绕** (`unwrap_phase`)
   - 支持 numpy/scipy/custom 三种算法
   - 消除 2π 跳变导致的相位不连续

2. **异常值处理** (`remove_outliers`)
   - Z-score 统计检测
   - 线性插值修复

3. **平滑处理** (`smooth_phase`)
   - 移动平均滤波
   - 自动处理奇数窗口大小

4. **噪声滤波** (`filter_noise`)
   - Butterworth 低通滤波器（4阶）
   - 可配置截止频率

### 2.3 RouterInterface - 路由器接口

**设计目标**：提供与 WiFi 路由器的统一交互接口

**核心功能点**：

1. **连接管理**
   - SSH 连接建立/断开
   - 健康检查与自动重连
   - 模拟模式支持（无硬件时开发测试）

2. **CSI 数据采集**
   - 实时数据拉取
   - 配置参数下发（信道、带宽等）
   - 数据格式解析（ESP32/Router 格式）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### CSIData (来自 src/hardware/csi_extractor.py)
```python
@dataclass
class CSIData:
    timestamp: datetime          # 采集时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float             # 中心频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量
    num_antennas: int            # 天线数量
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 扩展元数据
```

#### CSIFeatures (csi_processor.py)
```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # (n_subcarriers,)
    amplitude_variance: np.ndarray       # (n_subcarriers,)
    phase_difference: np.ndarray         # (n_subcarriers-1,)
    correlation_matrix: np.ndarray       # (n_antennas, n_antennas)
    doppler_shift: np.ndarray            # (n_doppler_bins=64,)
    power_spectral_density: np.ndarray   # (128,)
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### HumanDetectionResult (csi_processor.py)
```python
@dataclass
class HumanDetectionResult:
    human_detected: bool         # 是否检测到人体
    confidence: float            # 置信度 (0-1)
    motion_score: float          # 运动强度评分
    timestamp: datetime
    features: CSIFeatures        # 关联特征
    metadata: Dict[str, Any]
```

### 3.2 关键处理流程

#### 3.2.1 CSI 处理流水线

```python
# 完整处理流程 (async)
async def process_csi_data(csi_data: CSIData) -> HumanDetectionResult:
    # 1. 预处理
    preprocessed = preprocess_csi_data(csi_data)
    #    - _remove_noise(): 基于 noise_threshold 的幅度掩码
    #    - _apply_windowing(): Hamming 窗
    #    - _normalize_amplitude(): 单位方差归一化
    
    # 2. 特征提取
    features = extract_features(preprocessed)
    #    - _extract_amplitude_features(): 均值、方差
    #    - _extract_phase_features(): 相位差分
    #    - _extract_correlation_features(): 相关矩阵
    #    - _extract_doppler_features(): 多普勒频谱
    
    # 3. 人体检测
    detection = detect_human_presence(features)
    #    - _analyze_motion_patterns(): 运动评分
    #    - _calculate_detection_confidence(): 置信度计算
    #    - _apply_temporal_smoothing(): 时序平滑
    
    # 4. 历史记录
    add_to_history(csi_data)  # 缓存相位用于多普勒计算
    
    return detection
```

#### 3.2.2 多普勒特征提取优化

```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    """
    优化实现：使用预缓存的相位均值避免重复计算
    时间复杂度：O(doppler_window) 而非 O(history_size * n_antennas * n_subcarriers)
    """
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # 使用 add_to_history() 预计算的均值相位
        window = min(len(self._phase_cache), self._doppler_window)
        phase_matrix = np.array(list(self._phase_cache)[-window:])
        
        # 时序相位差分
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 获取多普勒频谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        doppler_spectrum /= np.max(doppler_spectrum)  # 归一化
        
        return doppler_spectrum, psd
```

#### 3.2.3 相位清洗流水线

```python
def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
    """
    完整清洗流程：
    1. validate_phase_data(): 2D 检查、空值检查、范围检查
    2. unwrap_phase(): 解卷绕（numpy/scipy/custom）
    3. remove_outliers(): Z-score 检测 + 线性插值
    4. smooth_phase(): 移动平均
    5. filter_noise(): Butterworth 低通滤波
    """
    self.validate_phase_data(phase_data)
    
    sanitized = self.unwrap_phase(phase_data)
    sanitized = self.remove_outliers(sanitized)
    sanitized = self.smooth_phase(sanitized)
    sanitized = self.filter_noise(sanitized)
    
    return sanitized
```

### 3.3 配置协议

#### CSIProcessor 配置
```python
{
    # 必需参数
    'sampling_rate': int,           # 采样率 (Hz)
    'window_size': int,             # 处理窗口大小
    'overlap': float,               # 窗口重叠率 (0-1)
    'noise_threshold': float,       # 噪声阈值 (dB)
    
    # 可选参数
    'human_detection_threshold': float,  # 检测阈值 (默认 0.8)
    'smoothing_factor': float,           # 平滑因子 (默认 0.9)
    'max_history_size': int,             # 历史缓存大小 (默认 500)
    'doppler_window': int,               # 多普勒窗口 (默认 64)
    
    # 功能开关
    'enable_preprocessing': bool,        # 启用预处理
    'enable_feature_extraction': bool,   # 启用特征提取
    'enable_human_detection': bool,      # 启用人体检测
}
```

#### PhaseSanitizer 配置
```python
{
    # 必需参数
    'unwrapping_method': str,       # 'numpy' | 'scipy' | 'custom'
    'outlier_threshold': float,     # Z-score 阈值
    'smoothing_window': int,        # 平滑窗口大小
    
    # 可选参数
    'enable_outlier_removal': bool,      # 启用异常值移除 (默认 True)
    'enable_smoothing': bool,            # 启用平滑 (默认 True)
    'enable_noise_filtering': bool,      # 启用噪声滤波 (默认 False)
    'noise_threshold': float,            # 滤波截止频率 (默认 0.05)
    'phase_range': tuple,                # 有效相位范围 (默认 (-π, π))
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
v1/src/core/
├── __init__.py              # 模块导出: CSIProcessor, PhaseSanitizer, RouterInterface
├── csi_processor.py         # 467 行 - CSI 处理核心
├── phase_sanitizer.py       # 347 行 - 相位清洗
└── router_interface.py      # 294 行 - 路由器接口（兼容层）
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号 | 函数/类 |
|------|------|------|---------|
| 数据预处理 | csi_processor.py | 118-146 | `preprocess_csi_data()` |
| 噪声滤除 | csi_processor.py | 323-342 | `_remove_noise()` |
| 窗函数 | csi_processor.py | 344-360 | `_apply_windowing()` |
| 特征提取 | csi_processor.py | 148-188 | `extract_features()` |
| 多普勒特征 | csi_processor.py | 397-437 | `_extract_doppler_features()` |
| 人体检测 | csi_processor.py | 190-231 | `detect_human_presence()` |
| 完整流水线 | csi_processor.py | 233-264 | `process_csi_data()` |
| 相位解卷绕 | phase_sanitizer.py | 77-123 | `unwrap_phase()` / `_unwrap_*()` |
| 异常值检测 | phase_sanitizer.py | 151-161 | `_detect_outliers()` |
| 异常值插值 | phase_sanitizer.py | 163-179 | `_interpolate_outliers()` |
| 低通滤波 | phase_sanitizer.py | 243-264 | `_apply_low_pass_filter()` |
| 完整清洗 | phase_sanitizer.py | 266-297 | `sanitize_phase()` |
| 数据验证 | phase_sanitizer.py | 299-324 | `validate_phase_data()` |
| 路由器连接 | router_interface.py | 71-93 | `connect()` |
| CSI 采集 | router_interface.py | 114-140 | `get_csi_data()` |
| 模拟数据 | router_interface.py | 142-170 | `_generate_mock_csi_data()` |

### 4.3 测试文件引用

| 测试类型 | 文件路径 | 说明 |
|----------|----------|------|
| 单元测试 | tests/unit/test_csi_processor.py | London School TDD，98 行 |
| 单元测试 | tests/unit/test_csi_processor_tdd.py | 完整 TDD 测试，485 行 |
| 单元测试 | tests/unit/test_phase_sanitizer.py | London School TDD，95 行 |
| 单元测试 | tests/unit/test_phase_sanitizer_tdd.py | 完整 TDD 测试，413 行 |
| 单元测试 | tests/unit/test_router_interface.py | 基础测试，244 行 |
| 单元测试 | tests/unit/test_router_interface_tdd.py | 完整 TDD 测试，415 行 |
| 集成测试 | tests/integration/test_csi_pipeline.py | CSI 流水线集成测试 |
| 集成测试 | tests/integration/test_inference_pipeline.py | 推理流水线测试 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
core/
├── 依赖 hardware/
│   ├── csi_extractor.CSIData          # 数据输入结构
│   └── router_interface.RouterInterface  # 硬件接口（实际实现）
│
├── 被 services/ 依赖
│   ├── pose_service.PoseService       # 姿态估计服务
│   └── hardware_service.HardwareService  # 硬件服务
│
└── 依赖 config/
    └── settings.Settings              # 配置管理
```

### 5.2 外部库依赖

| 库 | 用途 | 关键 API |
|----|------|----------|
| numpy | 数值计算 | np.ndarray, np.mean, np.var, np.diff, np.unwrap, np.fft |
| scipy | 信号处理 | scipy.signal.windows.hamming, scipy.signal.butter, scipy.signal.filtfilt, scipy.fft.fft |
| asyncio | 异步处理 | async/await, asyncio.create_task |
| logging | 日志记录 | logging.getLogger |
| dataclasses | 数据结构 | @dataclass |
| typing | 类型注解 | Dict, Any, Optional, List, Tuple |

### 5.3 调用方分析

#### PoseService (src/services/pose_service.py)
```python
# 初始化
self.csi_processor = CSIProcessor(config=csi_config)
self.phase_sanitizer = PhaseSanitizer(config=phase_config)

# 使用
async def _process_csi(self, csi_data, metadata):
    detection_result = await self.csi_processor.process_csi_data(csi_data_obj)
    self.csi_processor.add_to_history(csi_data_obj)
    sanitized_phase = self.phase_sanitizer.sanitize(phase_data)
```

#### HardwareService (src/services/hardware_service.py)
```python
# 初始化
router_interface = RouterInterface(
    router_id=router_id,
    host=router_config.ip_address,
    port=...,
    mock_mode=self.settings.mock_hardware
)

# 使用
csi_data = await interface.get_csi_data()
```

### 5.4 被调用方分析

#### CSIExtractor (src/hardware/csi_extractor.py)
```python
# CSIProcessor 使用 CSIData 作为输入
from src.hardware.csi_extractor import CSIData

# RouterInterface 在模拟模式下使用 MockCSIGenerator
from src.testing.mock_csi_generator import MockCSIGenerator
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险类别 | 描述 | 影响 | 缓解措施 |
|----------|------|------|----------|
| **硬件依赖** | 真实 CSI 数据采集需要特定固件（Atheros CSI Tool / Nexmon） | 高 | 提供 mock_mode 支持开发和测试 |
| **性能瓶颈** | `_apply_moving_average` 使用 Python 循环而非向量化 | 中 | 可用 scipy.ndimage.uniform_filter1d 优化 |
| **内存泄漏** | `_phase_cache` 和 `csi_history` 使用 deque 但无显式清理机制 | 低 | 已实现 maxlen 限制，但长期运行需监控 |
| **数值稳定性** | 归一化时除以标准差可能除零 | 中 | 已添加 1e-12 保护，但阈值可能需调整 |
| **时序依赖** | 多普勒特征依赖历史数据，启动时数据不足 | 中 | 返回零数组作为回退 |

### 6.2 边界条件

#### CSIProcessor 边界
- **最小数据**：至少 1 个天线 × 1 个子载波
- **历史窗口**：`doppler_window` 默认 64，最大 `max_history_size` 默认 500
- **重叠率**：必须在 [0, 1) 范围内
- **检测阈值**：默认 0.8，低于此值视为未检测到人体

#### PhaseSanitizer 边界
- **数据维度**：必须是 2D 数组 (n_antennas, n_subcarriers)
- **相位范围**：默认 [-π, π]，超出范围会触发验证错误
- **滤波器长度**：Butterworth 滤波需要至少 18 个样本
- **窗口大小**：平滑窗口自动调整为奇数

#### RouterInterface 边界
- **SSH 超时**：默认 30 秒命令超时，10 秒连接超时
- **重试机制**：默认 3 次重试，1 秒间隔
- **模拟模式**：`mock_mode=True` 时不尝试真实连接

### 6.3 改进建议

#### 性能优化

1. **向量化移动平均**
   ```python
   # 当前实现（慢）
   for i in range(phase_data.shape[0]):
       for j in range(half_window, phase_data.shape[1] - half_window):
           smoothed_data[i, j] = np.mean(phase_data[i, start_idx:end_idx])
   
   # 建议优化（快）
   from scipy.ndimage import uniform_filter1d
   smoothed_data = uniform_filter1d(phase_data, window_size, axis=1)
   ```

2. **多普勒计算缓存优化**
   - 当前：每次重新计算 FFT
   - 建议：使用滑动窗口 FFT 或短时傅里叶变换 (STFT)

3. **并行处理**
   - 多天线数据可并行处理
   - 考虑使用 numba 加速关键循环

#### 功能增强

1. **自适应阈值**
   - 当前：固定噪声阈值
   - 建议：基于历史统计动态调整

2. **异常检测增强**
   - 当前：仅 Z-score 方法
   - 建议：添加 IQR、Isolation Forest 等方法

3. **配置热更新**
   - 当前：配置在初始化时固定
   - 建议：支持运行时参数调整

#### 代码质量

1. **类型注解完善**
   - 部分函数返回类型为 `Optional` 但文档未说明 None 含义
   - 建议添加更详细的类型提示

2. **错误信息国际化**
   - 当前错误信息为英文
   - 建议支持多语言错误提示

3. **日志级别细化**
   - 当前使用 info/error 较多
   - 建议增加 debug 级别日志用于性能分析

### 6.4 测试覆盖建议

| 模块 | 当前测试 | 建议补充 |
|------|----------|----------|
| CSIProcessor | 单元测试完整 | 压力测试（大数据量）、内存泄漏测试 |
| PhaseSanitizer | 单元测试完整 | 边界条件测试（极小数组）、数值稳定性测试 |
| RouterInterface | 单元测试完整 | 集成测试（真实 SSH 连接）、故障注入测试 |

---

## 7. 附录

### 7.1 配置示例

```python
# CSIProcessor 完整配置示例
csi_config = {
    'sampling_rate': 1000,
    'window_size': 512,
    'overlap': 0.5,
    'noise_threshold': -60.0,
    'human_detection_threshold': 0.8,
    'smoothing_factor': 0.9,
    'max_history_size': 1000,
    'doppler_window': 64,
    'enable_preprocessing': True,
    'enable_feature_extraction': True,
    'enable_human_detection': True,
}

# PhaseSanitizer 完整配置示例
phase_config = {
    'unwrapping_method': 'numpy',
    'outlier_threshold': 3.0,
    'smoothing_window': 5,
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': True,
    'noise_threshold': 0.1,
    'phase_range': (-np.pi, np.pi),
}
```

### 7.2 性能基准

基于测试文件中的性能要求：

| 操作 | 目标延迟 | 测试文件 |
|------|----------|----------|
| CSI 预处理 | < 10 ms | test_csi_processor.py:93-98 |
| 相位清洗 | < 5 ms | test_phase_sanitizer.py:89-95 |

### 7.3 相关文档

- 硬件设置：`docs/hardware-setup.md`
- 架构概览：`v1/docs/developer/architecture-overview.md`
- 测试指南：`v1/docs/developer/testing-guide.md`

---

*文档生成时间：2026-04-05*
*研究范围：v1/src/core 代码、配置、测试及必要上下文*
