# v1/src/core 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/src/core`  
**研究对象**: CSIProcessor, PhaseSanitizer, RouterInterface  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/core` 是 WiFi-DensePose 系统的**核心数据处理层**，位于硬件抽象层（`src/hardware`）与服务层（`src/services`）之间，承担 CSI（Channel State Information）数据的处理、清洗和特征提取职责。

```
数据流向:
src/hardware/csi_extractor.py  →  src/core/  →  src/services/pose_service.py
     (CSI数据采集)                (数据处理)        (姿态估计服务)
```

### 1.2 核心职责

| 组件 | 职责描述 |
|------|----------|
| `CSIProcessor` | CSI数据预处理、特征提取、人体存在检测 |
| `PhaseSanitizer` | 相位数据解卷绕、异常值移除、平滑滤波 |
| `RouterInterface` | 路由器SSH连接管理、CSI数据获取（硬件抽象） |

### 1.3 业务场景

1. **实时人体检测**: 从WiFi信号变化中检测环境中是否有人体存在
2. **姿态估计预处理**: 为DensePose模型提供标准化的CSI特征输入
3. **多路由器协调**: 支持从多个WiFi路由器收集CSI数据进行融合分析

---

## 2. 功能点目的

### 2.1 CSIProcessor 功能目的

**文件**: `v1/src/core/csi_processor.py` (467行)

#### 主要功能点

| 功能 | 目的 | 关键配置参数 |
|------|------|-------------|
| `preprocess_csi_data()` | 噪声过滤、加窗、归一化 | `noise_threshold`, `window_size` |
| `extract_features()` | 提取幅度/相位/相关/多普勒特征 | `enable_feature_extraction` |
| `detect_human_presence()` | 基于特征检测人体存在 | `human_detection_threshold` |
| `process_csi_data()` | 异步完整处理流水线 | `sampling_rate`, `overlap` |

#### 数据结构定义

```python
# CSIFeatures - 提取的CSI特征
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray          # 子载波幅度均值 (n_subcarriers,)
    amplitude_variance: np.ndarray      # 子载波幅度方差 (n_subcarriers,)
    phase_difference: np.ndarray        # 相位差分特征 (n_subcarriers-1,)
    correlation_matrix: np.ndarray      # 天线间相关性 (n_antennas, n_antennas)
    doppler_shift: np.ndarray           # 多普勒频移谱 (64 bins)
    power_spectral_density: np.ndarray  # 功率谱密度 (128 bins)
    timestamp: datetime
    metadata: Dict[str, Any]

# HumanDetectionResult - 检测结果
@dataclass
class HumanDetectionResult:
    human_detected: bool       # 是否检测到人体
    confidence: float          # 置信度 (0-1)
    motion_score: float        # 运动评分
    timestamp: datetime
    features: CSIFeatures
    metadata: Dict[str, Any]
```

### 2.2 PhaseSanitizer 功能目的

**文件**: `v1/src/core/phase_sanitizer.py` (347行)

#### 主要功能点

| 功能 | 目的 | 算法/方法 |
|------|------|----------|
| `unwrap_phase()` | 消除相位2π跳变 | numpy/scipy/custom |
| `remove_outliers()` | 移除统计异常值 | Z-score方法 |
| `smooth_phase()` | 降低高频噪声 | 移动平均滤波 |
| `filter_noise()` | 低通滤波 | Butterworth 4阶 |
| `sanitize_phase()` | 完整清洗流水线 | 组合上述步骤 |

#### 配置参数

```python
{
    'unwrapping_method': 'numpy',      # 解卷绕方法
    'outlier_threshold': 3.0,          # Z-score阈值
    'smoothing_window': 5,             # 平滑窗口大小
    'enable_outlier_removal': True,    # 是否启用异常值移除
    'enable_smoothing': True,          # 是否启用平滑
    'enable_noise_filtering': False,   # 是否启用噪声滤波
    'noise_threshold': 0.05,           # 噪声阈值
    'phase_range': (-np.pi, np.pi)     # 有效相位范围
}
```

### 2.3 RouterInterface 功能目的

**文件**: `v1/src/core/router_interface.py` (294行)

**注意**: 存在两个 `RouterInterface` 实现:
- `v1/src/core/router_interface.py` - 服务层使用的简化接口
- `v1/src/hardware/router_interface.py` - 硬件层完整实现（使用 asyncssh）

#### 主要功能点

| 功能 | 目的 |
|------|------|
| `connect()` / `disconnect()` | SSH连接生命周期管理 |
| `get_csi_data()` | 从路由器获取CSI数据 |
| `check_health()` | 连接健康检查 |
| `get_status()` / `get_router_info()` | 状态与硬件信息查询 |
| `configure_csi_collection()` | CSI采集参数配置 |

#### Mock模式支持

```python
# Mock模式配置
mock_mode: bool = False  # 启用模拟数据生成

# Mock数据生成委托给 src.testing.mock_csi_generator
from src.testing.mock_csi_generator import MockCSIGenerator
```

---

## 3. 具体技术实现

### 3.1 CSIProcessor 关键流程

#### 3.1.1 预处理流程

```python
def preprocess_csi_data(self, csi_data: CSIData) -> CSIData:
    # 1. 噪声移除 - 基于阈值过滤
    cleaned_data = self._remove_noise(csi_data)
    #    - 幅度转dB: 20 * log10(|amplitude| + 1e-12)
    #    - 掩码过滤: amplitude_db > noise_threshold
    
    # 2. 加窗处理 - Hamming窗减少频谱泄漏
    windowed_data = self._apply_windowing(cleaned_data)
    #    - window = scipy.signal.windows.hamming(n_subcarriers)
    
    # 3. 幅度归一化 - 单位方差
    normalized_data = self._normalize_amplitude(windowed_data)
    #    - amplitude / (std(amplitude) + 1e-12)
    
    return normalized_data
```

#### 3.1.2 特征提取流程

```python
def extract_features(self, csi_data: CSIData) -> CSIFeatures:
    # 1. 幅度特征
    amplitude_mean, amplitude_variance = self._extract_amplitude_features(csi_data)
    #    - mean/var along axis=0 (across antennas)
    
    # 2. 相位特征
    phase_difference = self._extract_phase_features(csi_data)
    #    - np.diff(phase, axis=1) 相邻子载波差分
    
    # 3. 相关性特征
    correlation_matrix = self._extract_correlation_features(csi_data)
    #    - np.corrcoef(amplitude) 天线间相关性
    
    # 4. 多普勒特征（时序分析）
    doppler_shift, power_spectral_density = self._extract_doppler_features(csi_data)
    #    - 使用缓存的相位历史计算时序差分
    #    - FFT分析多普勒频谱 (64 bins)
    
    return CSIFeatures(...)
```

#### 3.1.3 多普勒特征优化实现

```python
# 性能优化: O(1) 相位缓存机制
self._phase_cache = deque(maxlen=self.max_history_size)  # 预计算均值相位
self._doppler_window = 64  # 限制计算窗口

def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    if len(self._phase_cache) >= 2:
        # 使用缓存而非重新计算
        window = min(len(self._phase_cache), self._doppler_window)
        cache_list = list(self._phase_cache)
        phase_matrix = np.array(cache_list[-window:])
        
        # 时序相位差分
        phase_diffs = np.diff(phase_matrix, axis=0)
        mean_phase_diff = np.mean(phase_diffs, axis=1)
        
        # FFT获取多普勒谱
        doppler_spectrum = np.abs(scipy.fft.fft(mean_phase_diff, n=64)) ** 2
```

#### 3.1.4 人体检测算法

```python
def detect_human_presence(self, features: CSIFeatures) -> HumanDetectionResult:
    # 1. 运动模式分析
    motion_score = self._analyze_motion_patterns(features)
    #    - variance_score = mean(amplitude_variance)
    #    - correlation_score = mean(|correlation_matrix - I|)
    #    - motion_score = 0.6*variance + 0.4*correlation
    
    # 2. 检测置信度计算
    raw_confidence = self._calculate_detection_confidence(features, motion_score)
    #    - amplitude_indicator = mean(amplitude_mean) > 0.1
    #    - phase_indicator = std(phase_difference) > 0.05
    #    - motion_indicator = motion_score > 0.3
    #    - confidence = 0.4*amp + 0.3*phase + 0.3*motion
    
    # 3. 时序平滑
    smoothed_confidence = self._apply_temporal_smoothing(raw_confidence)
    #    - EMA: 0.9*prev + 0.1*curr
    
    # 4. 阈值判断
    human_detected = smoothed_confidence >= self.human_detection_threshold
```

### 3.2 PhaseSanitizer 关键流程

#### 3.2.1 相位解卷绕

```python
def unwrap_phase(self, phase_data: np.ndarray) -> np.ndarray:
    # 支持三种方法
    if method == 'numpy':
        return np.unwrap(phase_data, axis=1)
    elif method == 'scipy':
        return np.unwrap(phase_data, axis=1)  # 与numpy相同
    elif method == 'custom':
        # 逐天线解卷绕
        for i in range(phase_data.shape[0]):
            unwrapped[i, :] = np.unwrap(phase_data[i, :])
```

#### 3.2.2 异常值检测与插值

```python
def _detect_outliers(self, phase_data: np.ndarray) -> np.ndarray:
    # Z-score方法
    z_scores = np.abs((phase_data - mean) / (std + 1e-8))
    outlier_mask = z_scores > self.outlier_threshold
    return outlier_mask

def _interpolate_outliers(self, phase_data, outlier_mask) -> np.ndarray:
    # 线性插值填充异常值
    for each antenna:
        valid_indices = np.where(~outliers)[0]
        outlier_indices = np.where(outliers)[0]
        clean_data[i, outlier_indices] = np.interp(
            outlier_indices, valid_indices, phase_data[i, valid_indices]
        )
```

#### 3.2.3 低通滤波实现

```python
def _apply_low_pass_filter(self, phase_data: np.ndarray, threshold: float) -> np.ndarray:
    # 最小长度检查 (filtfilt需要足够数据)
    min_filter_length = 18  # order=4时的最小长度
    if phase_data.shape[1] < min_filter_length:
        return phase_data  # 跳过小数组
    
    # Butterworth 4阶低通滤波
    nyquist = 0.5
    cutoff = threshold * nyquist
    b, a = signal.butter(4, cutoff, btype='low')
    
    # 逐天线应用零相位滤波
    for i in range(phase_data.shape[0]):
        filtered_data[i, :] = signal.filtfilt(b, a, phase_data[i, :])
```

### 3.3 RouterInterface 关键流程

#### 3.3.1 连接管理

```python
async def connect(self):
    if self.mock_mode:
        self.is_connected = True
        return
    
    # 真实连接（硬件层实现使用 asyncssh）
    self.ssh_client = await asyncssh.connect(
        self.host, port=self.port,
        username=self.username, password=self.password,
        connect_timeout=self.connection_timeout
    )
```

#### 3.3.2 CSI数据获取

```python
async def get_csi_data(self) -> Optional[np.ndarray]:
    if self.mock_mode:
        return self._generate_mock_csi_data()
    
    # 真实CSI采集（当前未实现完整功能）
    raise RuntimeError(
        "Real CSI data collection requires hardware setup..."
    )
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
v1/src/core/
├── __init__.py           # 模块导出: CSIProcessor, PhaseSanitizer, RouterInterface
├── csi_processor.py      # 467行 - CSI处理主逻辑
├── phase_sanitizer.py    # 347行 - 相位清洗逻辑
└── router_interface.py   # 294行 - 路由器接口（简化版）
```

### 4.2 关键代码路径

#### CSIProcessor 处理流水线

```
process_csi_data() [L233-264]
  ├── preprocess_csi_data() [L118-146]
  │   ├── _remove_noise() [L323-342]
  │   ├── _apply_windowing() [L344-360]
  │   └── _normalize_amplitude() [L362-377]
  ├── extract_features() [L148-188]
  │   ├── _extract_amplitude_features() [L379-383]
  │   ├── _extract_phase_features() [L385-389]
  │   ├── _extract_correlation_features() [L391-395]
  │   └── _extract_doppler_features() [L397-437]
  └── detect_human_presence() [L190-231]
      ├── _analyze_motion_patterns() [L439-447]
      ├── _calculate_detection_confidence() [L449-458]
      └── _apply_temporal_smoothing() [L460-467]
```

#### PhaseSanitizer 清洗流水线

```
sanitize_phase() [L266-297]
  ├── validate_phase_data() [L299-324]
  ├── unwrap_phase() [L77-100]
  │   ├── _unwrap_numpy() [L102-106]
  │   ├── _unwrap_scipy() [L108-112]
  │   └── _unwrap_custom() [L114-122]
  ├── remove_outliers() [L124-149]
  │   ├── _detect_outliers() [L151-161]
  │   └── _interpolate_outliers() [L163-179]
  ├── smooth_phase() [L181-201]
  │   └── _apply_moving_average() [L203-219]
  └── filter_noise() [L221-241]
      └── _apply_low_pass_filter() [L243-264]
```

### 4.3 配置文件引用

**Settings配置** (`v1/src/config/settings.py`):

```python
# CSI处理配置 [L84-90]
csi_sampling_rate: int = 1000
csi_window_size: int = 512
csi_overlap: float = 0.5
csi_noise_threshold: float = 0.1
csi_human_detection_threshold: float = 0.8
csi_smoothing_factor: float = 0.9
csi_max_history_size: int = 500

# 硬件配置 [L77-81]
wifi_interface: str = "wlan0"
csi_buffer_size: int = 1000
hardware_polling_interval: float = 0.1
router_ssh_username: str = "admin"
router_ssh_password: str = ""
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
src/core/
    ├── 依赖 src/hardware/csi_extractor.py
    │       └── CSIData dataclass
    │
    ├── 被 src/services/pose_service.py 依赖
    │       └── 使用 CSIProcessor, PhaseSanitizer
    │
    └── 被 src/services/hardware_service.py 依赖
            └── 使用 RouterInterface
```

### 5.2 外部库依赖

| 库 | 用途 | 关键API |
|----|------|--------|
| `numpy` | 数值计算 | `np.unwrap`, `np.fft`, `np.corrcoef` |
| `scipy.signal` | 信号处理 | `windows.hamming`, `butter`, `filtfilt` |
| `scipy.fft` | 频域分析 | `fft` |
| `asyncssh` | SSH连接（硬件层） | `asyncssh.connect` |
| `torch` | 张量转换（下游使用） | `from_numpy` |

### 5.3 数据流交互

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  CSIExtractor   │────→│   CSIProcessor  │────→│  PoseService    │
│ (hardware层)    │     │   (core层)      │     │  (services层)   │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │
        ▼                       ▼                       ▼
   CSIData对象            CSIFeatures对象          DensePose输入
   - amplitude            - amplitude_mean         - 姿态估计
   - phase                - phase_difference       - 关键点检测
   - frequency            - doppler_shift
   - metadata             - correlation_matrix
```

### 5.4 测试依赖

**单元测试**:
- `v1/tests/unit/test_csi_processor.py` - CSIProcessor测试
- `v1/tests/unit/test_phase_sanitizer.py` - PhaseSanitizer测试
- `v1/tests/unit/test_router_interface.py` - RouterInterface测试（使用硬件层实现）

**集成测试**:
- `v1/tests/integration/test_csi_pipeline.py` - 完整流水线测试

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 功能完整性风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 真实CSI采集未实现 | **高** | `_collect_real_csi_data()` 始终抛出 RuntimeError |
| Atheros解析器未实现 | **中** | `RouterCSIParser._parse_atheros_format()` 抛出 CSIExtractionError |
| 路由器CSI解析占位 | **中** | `_parse_csi_response()` 抛出 RouterConnectionError |

**代码证据**:
```python
# v1/src/core/router_interface.py L161-169
async def _collect_real_csi_data(self) -> Optional[np.ndarray]:
    raise RuntimeError(
        "Real CSI data collection from router '{self.router_id}' requires "
        "hardware setup that is not configured..."
    )
```

#### 6.1.2 性能边界

| 边界条件 | 当前处理 | 潜在问题 |
|----------|----------|----------|
| 小数组滤波 | 跳过长度<18的数组 | 可能丢失高频信号细节 |
| 相位缓存 | 最大500帧 | 长时间运行可能丢失历史信息 |
| 多普勒窗口 | 固定64帧 | 快速运动检测可能不够敏感 |

#### 6.1.3 数值稳定性

```python
# 潜在除零风险
def _normalize_amplitude(self, csi_data):
    normalized_amplitude = csi_data.amplitude / (np.std(csi_data.amplitude) + 1e-12)
    # 1e-12 可能不足以防止极端情况下的数值问题
```

### 6.2 边界条件

#### 6.2.1 输入验证

```python
# PhaseSanitizer.validate_phase_data() [L299-324]
- 必须2D数组
- 不能为空
- 值必须在 [-π, π] 范围内
```

#### 6.2.2 配置验证

```python
# CSIProcessor._validate_config() [L94-116]
required_fields = ['sampling_rate', 'window_size', 'overlap', 'noise_threshold']
- sampling_rate > 0
- window_size > 0
- 0 <= overlap < 1
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现真实CSI采集**
   - 完成 `_collect_real_csi_data()` 方法
   - 支持 Atheros CSI Tool 和 Nexmon 固件
   - 添加二进制协议解析器

2. **增强错误处理**
   ```python
   # 建议: 添加降级策略
   async def get_csi_data(self) -> Optional[np.ndarray]:
       try:
           return await self._collect_real_csi_data()
       except HardwareNotReady:
           if self.allow_mock_fallback:
               return self._generate_mock_csi_data()
           raise
   ```

3. **性能优化**
   - 使用 Numba/JIT 加速关键计算路径
   - 考虑使用 GPU 进行大规模 FFT 计算
   - 实现批处理模式减少 Python 开销

#### 6.3.2 中优先级

4. **配置动态调整**
   ```python
   # 建议: 支持运行时参数调整
   class CSIProcessor:
       def update_config(self, new_config: Dict[str, Any]):
           """运行时更新配置而不重建实例"""
           self.config.update(new_config)
           self._recompute_derived_params()
   ```

5. **增强监控**
   - 添加处理延迟直方图
   - 实现特征质量指标
   - 添加数据漂移检测

#### 6.3.3 低优先级

6. **代码重构**
   - 统一两个 `RouterInterface` 实现
   - 提取公共的信号处理工具函数
   - 添加类型注解覆盖率

7. **文档完善**
   - 添加算法原理说明
   - 补充配置参数调优指南
   - 提供性能基准测试数据

### 6.4 测试覆盖建议

| 测试类型 | 当前状态 | 建议补充 |
|----------|----------|----------|
| 单元测试 | 基础覆盖 | 边界条件测试（空数组、NaN输入） |
| 集成测试 | 存在 | 真实硬件模拟测试 |
| 性能测试 | 基础 | 长时间运行稳定性测试 |
| 压力测试 | 缺失 | 高并发CSI流处理测试 |

---

## 7. 附录

### 7.1 关键配置示例

```python
# CSIProcessor 完整配置示例
csi_config = {
    'sampling_rate': 1000,           # Hz
    'window_size': 512,              # 样本数
    'overlap': 0.5,                  # 窗口重叠率
    'noise_threshold': -60,          # dB
    'human_detection_threshold': 0.8, # 置信度阈值
    'smoothing_factor': 0.9,         # EMA平滑因子
    'max_history_size': 500,         # 历史缓存大小
    'doppler_window': 64,            # 多普勒分析窗口
    'enable_preprocessing': True,
    'enable_feature_extraction': True,
    'enable_human_detection': True,
}

# PhaseSanitizer 完整配置示例
phase_config = {
    'unwrapping_method': 'numpy',    # numpy/scipy/custom
    'outlier_threshold': 3.0,        # Z-score阈值
    'smoothing_window': 5,           # 奇数
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': True,
    'noise_threshold': 0.1,
    'phase_range': (-np.pi, np.pi),
}
```

### 7.2 性能基准

基于测试代码的参考性能:
- CSI预处理: < 10ms/帧
- 相位清洗: < 5ms/帧
- 完整流水线: < 100ms/批次

---

*文档结束*
