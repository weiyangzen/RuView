# v1/src/core 目录深度研究报告

> 研究范围：v1/src/core 核心处理模块
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/core` 是 WiFi-DensePose 系统的**核心信号处理层**，负责 CSI (Channel State Information) 数据的处理、相位净化和路由器接口管理。该模块位于硬件抽象层 (v1/src/hardware) 之上，服务层 (v1/src/services) 之下，是连接原始 CSI 数据与高层姿态估计服务的桥梁。

### 1.2 核心职责

| 组件 | 职责描述 |
|------|----------|
| `CSIProcessor` | CSI 数据预处理、特征提取、人体存在检测 |
| `PhaseSanitizer` | 相位数据解缠绕、异常值移除、平滑滤波 |
| `RouterInterface` | WiFi 路由器 SSH 连接管理、CSI 数据获取 |

### 1.3 系统架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    API Layer (v1/src/api)                   │
├─────────────────────────────────────────────────────────────┤
│                 Service Layer (v1/src/services)              │
│         PoseService ────────── HardwareService              │
├─────────────────────────────────────────────────────────────┤
│  ◄────────────────── CORE LAYER ───────────────────────►   │
│     CSIProcessor ◄──► PhaseSanitizer ◄──► RouterInterface  │
│  (v1/src/core/csi_processor.py)   (v1/src/core/...)        │
├─────────────────────────────────────────────────────────────┤
│               Hardware Layer (v1/src/hardware)              │
│              CSIExtractor, RouterInterface (legacy)         │
├─────────────────────────────────────────────────────────────┤
│                    Physical Hardware                         │
│              ESP32 CSI Nodes / WiFi Routers                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CSIProcessor - CSI 数据处理器

**核心功能**：将原始 CSI 数据转换为可用于姿态估计的特征表示

| 功能阶段 | 目的 | 关键输出 |
|----------|------|----------|
| 预处理 | 降噪、窗函数、归一化 | 干净的 CSI 数据 |
| 特征提取 | 提取幅度/相位/相关性/多普勒特征 | `CSIFeatures` 对象 |
| 人体检测 | 基于运动模式判断人体存在 | `HumanDetectionResult` |
| 历史管理 | 维护时间窗口用于时序分析 | CSI 历史缓存 |

**关键配置参数** (`v1/src/config/settings.py` L84-90):
```python
csi_sampling_rate: int = 1000          # 采样率
csi_window_size: int = 512             # 窗口大小
csi_overlap: float = 0.5               # 重叠率
csi_noise_threshold: float = 0.1       # 噪声阈值
csi_human_detection_threshold: float = 0.8  # 检测阈值
csi_smoothing_factor: float = 0.9      # 平滑因子
csi_max_history_size: int = 500        # 最大历史记录
```

### 2.2 PhaseSanitizer - 相位净化器

**核心功能**：解决 CSI 相位数据中的不连续性和噪声问题

| 处理阶段 | 目的 | 算法/方法 |
|----------|------|-----------|
| 解缠绕 (Unwrap) | 消除 2π 相位跳变 | numpy/scipy/custom |
| 异常值移除 | 去除统计异常点 | Z-score 检测 + 线性插值 |
| 平滑处理 | 降低高频噪声 | 移动平均滤波 |
| 噪声滤波 | 低通滤波 | Butterworth 4阶滤波器 |

**关键配置参数** (`v1/src/services/pose_service.py` L81-89):
```python
phase_config = {
    'unwrapping_method': 'numpy',       # 解缠绕方法
    'outlier_threshold': 3.0,           # 异常值阈值 (Z-score)
    'smoothing_window': 5,              # 平滑窗口大小
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': True,
    'noise_threshold': 0.1
}
```

### 2.3 RouterInterface - 路由器接口

**核心功能**：管理与 WiFi 路由器的 SSH 连接和 CSI 数据获取

| 功能 | 目的 | 实现方式 |
|------|------|----------|
| 连接管理 | 建立/维护 SSH 连接 | asyncssh 库 |
| CSI 获取 | 从路由器获取原始 CSI | 命令执行 + 响应解析 |
| 健康检查 | 监控路由器状态 | 心跳检测 |
| 配置管理 | 设置 CSI 采集参数 | iwconfig 命令 |

**注意**：当前实现中，真实的 CSI 数据解析尚未完成，会抛出 `RouterConnectionError` 提示需要硬件配置 (`v1/src/core/router_interface.py` L161-169)。

---

## 3. 具体技术实现

### 3.1 关键数据结构与协议

#### 3.1.1 CSIData (来自 v1/src/hardware/csi_extractor.py)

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
    metadata: Dict[str, Any]     # 元数据
```

#### 3.1.2 CSIFeatures (v1/src/core/csi_processor.py L26-36)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 子载波幅度均值
    amplitude_variance: np.ndarray       # 子载波幅度方差
    phase_difference: np.ndarray         # 相位差分特征
    correlation_matrix: np.ndarray       # 天线间相关性矩阵
    doppler_shift: np.ndarray            # 多普勒频移谱
    power_spectral_density: np.ndarray   # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.1.3 HumanDetectionResult (v1/src/core/csi_processor.py L39-47)

```python
@dataclass
class HumanDetectionResult:
    human_detected: bool         # 是否检测到人体
    confidence: float            # 置信度 (0-1)
    motion_score: float          # 运动评分
    timestamp: datetime
    features: CSIFeatures        # 关联的特征
    metadata: Dict[str, Any]
```

### 3.2 关键处理流程

#### 3.2.1 CSI 处理流水线 (CSIProcessor.process_csi_data)

```
┌─────────────────────────────────────────────────────────────────┐
│                    CSI Processing Pipeline                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Raw CSI    │───►│  Preprocess  │───►│   Extract    │      │
│  │    Data      │    │   (降噪/窗函数) │    │   Features   │      │
│  └──────────────┘    └──────────────┘    └──────┬───────┘      │
│                                                  │              │
│                                                  ▼              │
│                                         ┌──────────────┐       │
│                                         │    Detect    │       │
│                                         │ Human Presence│       │
│                                         └──────┬───────┘       │
│                                                │               │
│                                                ▼               │
│                                         ┌──────────────┐       │
│                                         │   Add to     │       │
│                                         │   History    │       │
│                                         └──────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

**代码路径**: `v1/src/core/csi_processor.py` L233-264

#### 3.2.2 相位净化流水线 (PhaseSanitizer.sanitize_phase)

```
┌─────────────────────────────────────────────────────────────────┐
│                  Phase Sanitization Pipeline                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │    Input     │───►│   Validate   │───►│   Unwrap     │      │
│  │  Phase Data  │    │   (2D检查)   │    │   Phase      │      │
│  └──────────────┘    └──────────────┘    └──────┬───────┘      │
│                                                  │              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────┴───────┐      │
│  │   Filter     │◄───│    Smooth    │◄───│   Remove     │      │
│  │    Noise     │    │    Phase     │    │   Outliers   │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**代码路径**: `v1/src/core/phase_sanitizer.py` L266-297

### 3.3 核心算法实现

#### 3.3.1 多普勒特征提取 (优化实现)

**文件**: `v1/src/core/csi_processor.py` L397-437

```python
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    """Extract Doppler and frequency domain features.
    
    优化点：
    1. 使用预缓存的相位均值 (_phase_cache) 实现 O(1) 访问
    2. 限制处理窗口 (doppler_window=64) 保证 bounded computation time
    3. 使用 FFT 计算多普勒谱
    """
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # 使用缓存的均值相位，避免重复计算
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 计算时序相位差分
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT 获取多普勒谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=n_doppler_bins)) ** 2
        doppler_shift = doppler_spectrum / np.max(doppler_spectrum)  # 归一化
    else:
        doppler_shift = np.zeros(n_doppler_bins)
    
    # 功率谱密度
    psd = np.abs(scipy.fft.fft(csi_data.amplitude.flatten(), n=128)) ** 2
    
    return doppler_shift, psd
```

#### 3.3.2 人体检测置信度计算

**文件**: `v1/src/core/csi_processor.py` L449-458

```python
def _calculate_detection_confidence(self, features: CSIFeatures, motion_score: float) -> float:
    """基于多指标的人体检测置信度计算.
    
    指标权重：
    - 幅度指示器: 40% (幅度均值 > 0.1)
    - 相位指示器: 30% (相位差分标准差 > 0.05)
    - 运动指示器: 30% (运动评分 > 0.3)
    """
    amplitude_indicator = np.mean(features.amplitude_mean) > 0.1
    phase_indicator = np.std(features.phase_difference) > 0.05
    motion_indicator = motion_score > 0.3
    
    confidence = (0.4 * amplitude_indicator + 
                  0.3 * phase_indicator + 
                  0.3 * motion_indicator)
    return np.clip(confidence, 0.0, 1.0)
```

#### 3.3.3 Butterworth 低通滤波器

**文件**: `v1/src/core/phase_sanitizer.py` L243-264

```python
def _apply_low_pass_filter(self, phase_data: np.ndarray, threshold: float) -> np.ndarray:
    """Apply Butterworth low-pass filter to remove high-frequency noise.
    
    参数：
    - threshold: 截止频率比例 (相对于奈奎斯特频率)
    - 滤波器阶数: 4阶
    - 最小数据长度: 18 (filtfilt 要求)
    """
    min_filter_length = 18
    if phase_data.shape[1] < min_filter_length:
        return phase_data  # 跳过小数组
    
    nyquist = 0.5
    cutoff = threshold * nyquist
    
    # 设计 4阶 Butterworth 低通滤波器
    b, a = signal.butter(4, cutoff, btype='low')
    
    # 对每个天线应用零相位滤波
    for i in range(phase_data.shape[0]):
        filtered_data[i, :] = signal.filtfilt(b, a, phase_data[i, :])
    
    return filtered_data
```

### 3.4 异常处理机制

| 组件 | 自定义异常 | 触发条件 |
|------|-----------|----------|
| CSIProcessor | `CSIProcessingError` | 预处理/特征提取/检测失败 |
| PhaseSanitizer | `PhaseSanitizationError` | 解缠绕/净化失败/数据验证失败 |
| RouterInterface | `RouterConnectionError` | SSH 连接/命令执行失败 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
v1/src/core/
├── __init__.py              # 模块导出: CSIProcessor, PhaseSanitizer, RouterInterface
├── csi_processor.py         # 467 lines - CSI 处理核心
├── phase_sanitizer.py       # 347 lines - 相位净化
└── router_interface.py      # 294 lines - 路由器接口
```

### 4.2 关键代码路径索引

| 功能 | 文件 | 行号范围 |
|------|------|----------|
| CSIProcessor 初始化/配置验证 | `csi_processor.py` | L49-117 |
| CSI 预处理流水线 | `csi_processor.py` | L118-146, L322-377 |
| 特征提取 | `csi_processor.py` | L148-188, L379-437 |
| 人体检测 | `csi_processor.py` | L190-231, L439-467 |
| 异步处理入口 | `csi_processor.py` | L233-264 |
| 历史管理 | `csi_processor.py` | L266-320 |
| PhaseSanitizer 初始化 | `phase_sanitizer.py` | L15-76 |
| 相位解缠绕 | `phase_sanitizer.py` | L77-122 |
| 异常值检测/插值 | `phase_sanitizer.py` | L124-179 |
| 平滑滤波 | `phase_sanitizer.py` | L181-219 |
| 低通滤波 | `phase_sanitizer.py` | L221-264 |
| 完整净化流水线 | `phase_sanitizer.py` | L266-297 |
| 数据验证 | `phase_sanitizer.py` | L299-324 |
| RouterInterface 初始化 | `router_interface.py` | L16-70 |
| SSH 连接管理 | `router_interface.py` | L71-101 |
| CSI 数据获取 | `router_interface.py` | L114-169 |
| 健康检查 | `router_interface.py` | L171-191 |
| 状态/指标获取 | `router_interface.py` | L193-287 |

### 4.3 测试覆盖

| 测试文件 | 测试类型 | 覆盖组件 |
|----------|----------|----------|
| `v1/tests/unit/test_csi_processor.py` | 单元测试 | CSIProcessor 基础功能 |
| `v1/tests/unit/test_csi_processor_tdd.py` | TDD 测试 (London School) | CSIProcessor 完整行为 |
| `v1/tests/unit/test_phase_sanitizer.py` | 单元测试 | PhaseSanitizer 基础功能 |
| `v1/tests/unit/test_phase_sanitizer_tdd.py` | TDD 测试 | PhaseSanitizer 完整行为 |
| `v1/tests/unit/test_router_interface.py` | 单元测试 | RouterInterface (legacy) |
| `v1/tests/unit/test_router_interface_tdd.py` | TDD 测试 | RouterInterface (hardware) |
| `v1/tests/integration/test_csi_pipeline.py` | 集成测试 | 完整 CSI 流水线 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
v1/src/core/
    ├──► v1/src/hardware/csi_extractor.py  (CSIData 数据定义)
    │
    ├──► v1/src/config/settings.py         (配置参数)
    │
    └──► v1/src/services/pose_service.py   (被调用方)
         v1/src/services/hardware_service.py (被调用方)
```

### 5.2 外部库依赖

| 库 | 用途 | 关键使用位置 |
|----|------|-------------|
| `numpy` | 数组操作、数学运算 | 所有文件 |
| `scipy.signal` | 滤波器设计、窗函数 | `csi_processor.py`, `phase_sanitizer.py` |
| `scipy.fft` | FFT 变换 | `csi_processor.py` (_extract_doppler_features) |
| `asyncssh` | SSH 连接 | `router_interface.py` |
| `asyncio` | 异步操作 | `router_interface.py` |

### 5.3 配置依赖

**Settings 配置** (`v1/src/config/settings.py`):
- CSI 处理参数: L84-90
- 硬件参数: L76-81
- 姿态估计参数: L92-96

**DomainConfig 配置** (`v1/src/config/domains.py`):
- RouterConfig: 路由器配置 (L86-149)
- ZoneConfig: 检测区域配置 (L48-83)

### 5.4 调用关系

#### 5.4.1 被调用方 (Callers)

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| `PoseService.__init__` | 直接实例化 | 初始化 CSI 处理器和相位净化器 |
| `PoseService._process_csi` | 方法调用 | 处理 CSI 数据 |
| `HardwareService._initialize_routers` | 直接实例化 | 初始化路由器接口 |
| `HardwareService._collect_data_from_routers` | 方法调用 | 获取 CSI 数据 |

#### 5.4.2 调用示例

**PoseService 中的使用** (`v1/src/services/pose_service.py` L60-90):

```python
async def initialize(self):
    # 初始化 CSI processor
    csi_config = {
        'buffer_size': self.settings.csi_buffer_size,
        'sampling_rate': getattr(self.settings, 'csi_sampling_rate', 1000),
        'window_size': getattr(self.settings, 'csi_window_size', 512),
        'overlap': getattr(self.settings, 'csi_overlap', 0.5),
        'noise_threshold': getattr(self.settings, 'csi_noise_threshold', 0.1),
        'human_detection_threshold': getattr(self.settings, 'csi_human_detection_threshold', 0.8),
        'smoothing_factor': getattr(self.settings, 'csi_smoothing_factor', 0.9),
        'max_history_size': getattr(self.settings, 'csi_max_history_size', 500),
        'num_subcarriers': 56,
        'num_antennas': 3
    }
    self.csi_processor = CSIProcessor(config=csi_config)
    
    # 初始化 phase sanitizer
    phase_config = {
        'unwrapping_method': 'numpy',
        'outlier_threshold': 3.0,
        'smoothing_window': 5,
        'enable_outlier_removal': True,
        'enable_smoothing': True,
        'enable_noise_filtering': True,
        'noise_threshold': getattr(self.settings, 'csi_noise_threshold', 0.1)
    }
    self.phase_sanitizer = PhaseSanitizer(config=phase_config)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高风险

| 风险 | 描述 | 影响 | 代码位置 |
|------|------|------|----------|
| **真实 CSI 数据获取未实现** | RouterInterface._collect_real_csi_data 始终抛出 RuntimeError | 生产环境无法获取真实 CSI 数据 | `router_interface.py` L152-169 |
| **Atheros CSI 解析未实现** | RouterCSIParser._parse_atheros_format 抛出 CSIExtractionError | 无法使用 Atheros 路由器 | `csi_extractor.py` L259-274 |

#### 6.1.2 中风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **相位范围硬编码** | PhaseSanitizer 默认相位范围 (-π, π) 可能不适用于所有硬件 | 数据验证误报 |
| **滤波器长度限制** | Butterworth 滤波需要至少 18 个样本，小数组被跳过 | 小数据块处理质量下降 |
| **Doppler 窗口限制** | 默认 64 帧窗口可能不足以捕捉慢速运动 | 慢速运动检测精度下降 |

### 6.2 边界条件

| 边界 | 处理策略 | 代码位置 |
|------|----------|----------|
| 空 CSI 数据 | 抛出 CSIValidationError | `csi_extractor.py` L403-407 |
| 相位数据非 2D | 抛出 PhaseSanitizationError | `phase_sanitizer.py` L311-313 |
| 相位值超出范围 | 抛出 PhaseSanitizationError | `phase_sanitizer.py` L320-322 |
| 历史缓存满 | 自动淘汰最旧数据 (deque maxlen) | `csi_processor.py` L82 |
| SSH 连接失败 | 返回 False，记录错误日志 | `router_interface.py` L72-93 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现真实 CSI 数据解析**
   - 为 Atheros CSI Tool 实现二进制格式解析器
   - 为 Nexmon 固件实现 CSI 数据解析
   - 参考: `docs/hardware-setup.md`

2. **添加硬件抽象层**
   ```python
   # 建议增加统一的硬件接口抽象
   class CSIHardwareInterface(ABC):
       @abstractmethod
       async def connect(self) -> bool: ...
       
       @abstractmethod
       async def get_csi_data(self) -> CSIData: ...
   ```

#### 6.3.2 中优先级

3. **优化多普勒特征提取**
   - 考虑使用滑动窗口 FFT 替代批量处理
   - 实现自适应窗口大小调整

4. **增强异常值检测**
   - 当前使用简单 Z-score，可考虑：
     - MAD (Median Absolute Deviation) 对异常值更鲁棒
     - 基于 IQR 的方法

5. **添加性能监控**
   ```python
   # 建议增加处理延迟指标
   class CSIProcessor:
       def __init__(self, ...):
           self._processing_times = deque(maxlen=100)
       
       async def process_csi_data(self, csi_data: CSIData) -> HumanDetectionResult:
           start = time.perf_counter()
           # ... 处理逻辑
           self._processing_times.append(time.perf_counter() - start)
   ```

#### 6.3.3 低优先级

6. **配置热更新支持**
   - 当前配置在初始化后不可变更
   - 考虑实现 `update_config()` 方法

7. **并行处理优化**
   - 多天线数据可使用多线程并行处理
   - 考虑使用 `concurrent.futures` 或 `asyncio.gather`

### 6.4 测试建议

| 测试类型 | 建议 | 优先级 |
|----------|------|--------|
| 性能测试 | 添加大流量 CSI 数据处理测试 (1000+ 帧/秒) | 高 |
| 硬件模拟 | 使用真实 CSI 数据样本进行回归测试 | 高 |
| 边界测试 | 添加空数据、单天线、极少子载波测试 | 中 |
| 并发测试 | 多线程同时访问 CSIProcessor 测试 | 中 |

---

## 7. 附录

### 7.1 配置示例

**最小化 CSIProcessor 配置**:
```python
config = {
    'sampling_rate': 100,        # 必需
    'window_size': 256,          # 必需
    'overlap': 0.5,              # 必需 (0-1)
    'noise_threshold': -60.0,    # 必需 (dB)
    # 以下为可选，有默认值
    'human_detection_threshold': 0.8,
    'smoothing_factor': 0.9,
    'max_history_size': 500,
}
```

**最小化 PhaseSanitizer 配置**:
```python
config = {
    'unwrapping_method': 'numpy',  # 必需: 'numpy'|'scipy'|'custom'
    'outlier_threshold': 3.0,      # 必需: Z-score 阈值
    'smoothing_window': 5,         # 必需: 正整数
    # 以下为可选
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': False,
    'noise_threshold': 0.05,
    'phase_range': (-np.pi, np.pi),
}
```

### 7.2 性能基准

基于测试代码中的性能要求：

| 操作 | 目标延迟 | 测试文件 |
|------|----------|----------|
| CSI 预处理 | < 10ms | `test_csi_processor.py` L93-98 |
| 相位净化 | < 5ms | `test_phase_sanitizer.py` L89-95 |
| 完整流水线 | < 100ms | `test_csi_pipeline.py` L202-222 |

---

*文档结束*
