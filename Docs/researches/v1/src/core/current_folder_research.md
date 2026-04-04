# v1/src/core 深度研究文档

**研究范围**: v1/src/core 目录及其上下文依赖  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/core` 是 WiFi-DensePose 系统的**核心信号处理层**，位于硬件抽象层（`hardware/`）与高层服务（`services/`）之间。该模块负责将原始 WiFi CSI（Channel State Information）数据转换为可用于人体姿态估计的结构化特征。

```
系统架构层次:
┌─────────────────────────────────────┐
│  API / WebSocket / Services         │  ← services/pose_service.py
├─────────────────────────────────────┤
│  Core Signal Processing             │  ← src/core/ (本模块)
│  - CSI 特征提取                      │
│  - 相位数据清洗                      │
│  - 人体存在检测                      │
├─────────────────────────────────────┤
│  Hardware Abstraction               │  ← hardware/csi_extractor.py
│  - CSI 数据解析                      │
│  - 路由器接口                        │
└─────────────────────────────────────┘
```

### 1.2 核心职责

| 组件 | 职责描述 | 关键输出 |
|------|---------|---------|
| `CSIProcessor` | CSI 数据预处理、特征提取、人体检测 | `HumanDetectionResult` |
| `PhaseSanitizer` | 相位数据解卷绕、异常值移除、平滑滤波 | 清洗后的相位数组 |
| `RouterInterface` | 路由器连接管理、CSI 数据收集 | CSI 数据流 |

### 1.3 使用场景

1. **实时姿态估计**: 从 WiFi 路由器收集 CSI 数据，处理后输入 DensePose 模型
2. **人体存在检测**: 基于 CSI 特征判断房间内是否有人
3. **运动分析**: 通过多普勒频移分析人体运动模式
4. **开发测试**: Mock 模式支持无硬件环境下的开发

---

## 2. 功能点目的

### 2.1 CSIProcessor - CSI 数据处理器

**目的**: 将原始 CSI 数据转换为可用于机器学习模型的特征向量

**核心功能点**:

| 功能 | 目的 | 算法/方法 |
|------|------|----------|
| `preprocess_csi_data()` | 数据清洗和标准化 | 噪声过滤 + Hamming 窗 + 幅度归一化 |
| `extract_features()` | 提取时频域特征 | 6 维特征向量（幅度/相位/相关/多普勒） |
| `detect_human_presence()` | 人体存在检测 | 运动模式分析 + 置信度计算 |
| `process_csi_data()` | 完整处理流水线 | 异步管道处理 |

**特征维度说明**:
```python
CSIFeatures:
- amplitude_mean: (n_subcarriers,)      # 子载波幅度均值
- amplitude_variance: (n_subcarriers,)  # 子载波幅度方差
- phase_difference: (n_subcarriers-1,)  # 相邻子载波相位差
- correlation_matrix: (n_antennas, n_antennas)  # 天线间相关性
- doppler_shift: (64,)                  # 多普勒频谱 (FFT bins)
- power_spectral_density: (128,)        # 功率谱密度
```

### 2.2 PhaseSanitizer - 相位数据清洗器

**目的**: 解决 WiFi CSI 相位数据中的固有问题（卷绕、噪声、异常值）

**核心功能点**:

| 功能 | 目的 | 技术实现 |
|------|------|---------|
| `unwrap_phase()` | 消除 2π 相位跳变 | numpy/scipy unwrap |
| `remove_outliers()` | 移除异常采样点 | Z-score 检测 + 线性插值 |
| `smooth_phase()` | 降低高频噪声 | 移动平均滤波 |
| `filter_noise()` | 频域噪声抑制 | Butterworth 低通滤波 |

**相位处理流程**:
```
原始相位数据 → 解卷绕 → 异常值检测 → 插值修复 → 平滑滤波 → 低通滤波 → 清洗后数据
```

### 2.3 RouterInterface - 路由器接口

**目的**: 提供统一的 CSI 数据源接入接口，支持真实硬件和 Mock 测试

**核心功能点**:

| 功能 | 目的 | 备注 |
|------|------|------|
| `connect()` / `disconnect()` | 连接生命周期管理 | 支持 SSH 连接（预留） |
| `get_csi_data()` | 获取 CSI 数据帧 | Mock 模式使用 MockCSIGenerator |
| `check_health()` | 连接健康检查 | 错误计数阈值检测 |
| `configure_csi_collection()` | CSI 采集参数配置 | 采样率、子载波数等 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 处理流水线 (CSIProcessor)

```python
# 文件: v1/src/core/csi_processor.py:233-265
async def process_csi_data(self, csi_data: CSIData) -> HumanDetectionResult:
    """完整处理流水线"""
    self._total_processed += 1
    
    # Step 1: 预处理
    preprocessed_data = self.preprocess_csi_data(csi_data)
    #   - _remove_noise(): 基于阈值 dB 的噪声门限
    #   - _apply_windowing(): Hamming 窗减少频谱泄漏
    #   - _normalize_amplitude(): 单位方差归一化
    
    # Step 2: 特征提取
    features = self.extract_features(preprocessed_data)
    #   - _extract_amplitude_features(): 均值/方差
    #   - _extract_phase_features(): 相位差分
    #   - _extract_correlation_features(): 天线相关性矩阵
    #   - _extract_doppler_features(): 时序 FFT 多普勒谱
    
    # Step 3: 人体检测
    detection_result = self.detect_human_presence(features)
    #   - _analyze_motion_patterns(): 运动评分计算
    #   - _calculate_detection_confidence(): 综合置信度
    #   - _apply_temporal_smoothing(): 指数移动平均
    
    # Step 4: 历史记录
    self.add_to_history(csi_data)
    
    return detection_result
```

#### 3.1.2 多普勒特征提取优化

```python
# 文件: v1/src/core/csi_processor.py:397-437
def _extract_doppler_features(self, csi_data: CSIData) -> tuple:
    """
    优化实现: 使用预缓存的相位均值避免重复计算
    时间复杂度: O(doppler_window) 而非 O(history_size * subcarriers)
    """
    n_doppler_bins = 64
    
    if len(self._phase_cache) >= 2:
        # 使用缓存的相位均值 (在 add_to_history 时预计算)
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
    
    return doppler_shift, psd
```

#### 3.1.3 相位清洗流水线 (PhaseSanitizer)

```python
# 文件: v1/src/core/phase_sanitizer.py:266-297
def sanitize_phase(self, phase_data: np.ndarray) -> np.ndarray:
    """完整清洗流水线"""
    self._total_processed += 1
    
    # 输入验证
    self.validate_phase_data(phase_data)
    
    # 处理流程
    sanitized_data = self.unwrap_phase(phase_data)      # 解卷绕
    sanitized_data = self.remove_outliers(sanitized_data)  # 异常值处理
    sanitized_data = self.smooth_phase(sanitized_data)     # 平滑
    sanitized_data = self.filter_noise(sanitized_data)     # 噪声滤波
    
    return sanitized_data
```

### 3.2 数据结构

#### 3.2.1 CSIData - CSI 原始数据结构

```python
# 文件: v1/src/hardware/csi_extractor.py:31-42
@dataclass
class CSIData:
    timestamp: datetime          # UTC 时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float             # 中心频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量 (典型值: 56/64/114/242)
    num_antennas: int            # 天线数量 (典型值: 3/4)
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 元数据字典
```

#### 3.2.2 CSIFeatures - 提取特征结构

```python
# 文件: v1/src/core/csi_processor.py:25-35
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # (n_subcarriers,)
    amplitude_variance: np.ndarray       # (n_subcarriers,)
    phase_difference: np.ndarray         # (n_subcarriers-1,)
    correlation_matrix: np.ndarray       # (n_antennas, n_antennas)
    doppler_shift: np.ndarray            # (64,) - 多普勒频谱
    power_spectral_density: np.ndarray   # (128,) - PSD
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 HumanDetectionResult - 检测结果结构

```python
# 文件: v1/src/core/csi_processor.py:38-47
@dataclass
class HumanDetectionResult:
    human_detected: bool         # 是否检测到人体
    confidence: float            # 置信度 [0, 1]
    motion_score: float          # 运动强度评分 [0, 1]
    timestamp: datetime
    features: CSIFeatures        # 关联的特征数据
    metadata: Dict[str, Any]
```

### 3.3 配置协议

#### 3.3.1 CSIProcessor 配置

```python
# 文件: v1/src/core/csi_processor.py:52-93
{
    # 必需参数
    'sampling_rate': int,           # 采样率 (Hz)
    'window_size': int,             # 处理窗口大小
    'overlap': float,               # 窗口重叠比例 [0, 1)
    'noise_threshold': float,       # 噪声阈值 (dB)
    
    # 可选参数 (带默认值)
    'human_detection_threshold': 0.8,   # 检测阈值
    'smoothing_factor': 0.9,            # 平滑因子
    'max_history_size': 500,            # 历史缓存大小
    'doppler_window': 64,               # 多普勒计算窗口
    
    # 功能开关
    'enable_preprocessing': True,
    'enable_feature_extraction': True,
    'enable_human_detection': True
}
```

#### 3.3.2 PhaseSanitizer 配置

```python
# 文件: v1/src/core/phase_sanitizer.py:18-48
{
    # 必需参数
    'unwrapping_method': str,       # 'numpy' | 'scipy' | 'custom'
    'outlier_threshold': float,     # Z-score 阈值
    'smoothing_window': int,        # 平滑窗口大小
    
    # 可选参数
    'enable_outlier_removal': True,
    'enable_smoothing': True,
    'enable_noise_filtering': False,
    'noise_threshold': 0.05,
    'phase_range': (-np.pi, np.pi)
}
```

### 3.4 异常处理协议

| 异常类型 | 定义位置 | 触发条件 | 处理策略 |
|---------|---------|---------|---------|
| `CSIProcessingError` | csi_processor.py:20 | 处理流程任何步骤失败 | 向上传播，记录统计 |
| `PhaseSanitizationError` | phase_sanitizer.py:10 | 相位数据无效或处理失败 | 向上传播，增加错误计数 |
| `ValueError` | 各验证方法 | 配置参数无效 | 初始化时立即抛出 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心模块文件

| 文件 | 行数 | 核心类/函数 | 职责 |
|------|------|------------|------|
| `v1/src/core/__init__.py` | 13 | 包导出 | 统一导出三个核心类 |
| `v1/src/core/csi_processor.py` | 467 | `CSIProcessor` | CSI 数据处理主类 |
| `v1/src/core/phase_sanitizer.py` | 347 | `PhaseSanitizer` | 相位数据清洗类 |
| `v1/src/core/router_interface.py` | 294 | `RouterInterface` | 路由器接口类 |

### 4.2 关键代码路径

#### 4.2.1 CSI 处理主路径

```
入口: services/pose_service.py:211
    ↓
csi_processor.process_csi_data() [v1/src/core/csi_processor.py:233]
    ↓
  ├─> preprocess_csi_data() [line 118]
  │     ├─> _remove_noise() [line 323]
  │     ├─> _apply_windowing() [line 344]
  │     └─> _normalize_amplitude() [line 362]
  │
  ├─> extract_features() [line 148]
  │     ├─> _extract_amplitude_features() [line 379]
  │     ├─> _extract_phase_features() [line 385]
  │     ├─> _extract_correlation_features() [line 391]
  │     └─> _extract_doppler_features() [line 397]
  │
  ├─> detect_human_presence() [line 190]
  │     ├─> _analyze_motion_patterns() [line 439]
  │     ├─> _calculate_detection_confidence() [line 449]
  │     └─> _apply_temporal_smoothing() [line 460]
  │
  └─> add_to_history() [line 266]
```

#### 4.2.2 相位清洗路径

```
入口: pose_service.py:223 (通过 sanitize_phase 调用)
    ↓
phase_sanitizer.sanitize_phase() [v1/src/core/phase_sanitizer.py:266]
    ↓
  ├─> validate_phase_data() [line 299]
  ├─> unwrap_phase() [line 77]
  │     └─> _unwrap_numpy/scipy/custom() [line 102/108/114]
  ├─> remove_outliers() [line 124]
  │     ├─> _detect_outliers() [line 151] (Z-score)
  │     └─> _interpolate_outliers() [line 163] (线性插值)
  ├─> smooth_phase() [line 181]
  │     └─> _apply_moving_average() [line 203]
  └─> filter_noise() [line 221]
        └─> _apply_low_pass_filter() [line 243] (Butterworth)
```

#### 4.2.3 路由器数据收集路径

```
入口: services/hardware_service.py:203
    ↓
router_interface.get_csi_data() [v1/src/core/router_interface.py:114]
    ↓
  ├─> Mock 模式: _generate_mock_csi_data() [line 142]
  │     └─> MockCSIGenerator.generate() [testing/mock_csi_generator.py:82]
  │
  └─> 真实模式: _collect_real_csi_data() [line 152]
        └─> 抛出 RuntimeError (硬件未配置)
```

### 4.3 测试文件

| 文件 | 类型 | 测试重点 |
|------|------|---------|
| `v1/tests/unit/test_csi_processor.py` | 单元测试 | 预处理、特征提取、性能 |
| `v1/tests/unit/test_csi_processor_tdd.py` | TDD 测试 | 完整行为测试 (London School) |
| `v1/tests/unit/test_phase_sanitizer.py` | 单元测试 | 解卷绕、平滑、异常值 |
| `v1/tests/unit/test_phase_sanitizer_tdd.py` | TDD 测试 | 完整行为测试 |
| `v1/tests/unit/test_router_interface.py` | 单元测试 | SSH 连接、命令执行 |
| `v1/tests/integration/test_csi_pipeline.py` | 集成测试 | 端到端 CSI 流水线 |
| `v1/tests/integration/test_inference_pipeline.py` | 集成测试 | 推理全流程 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
v1/src/core/
    ├─> v1/src/hardware/csi_extractor.py
    │     └─> CSIData 数据结构
    │
    ├─> v1/src/testing/mock_csi_generator.py (Mock 模式)
    │     └─> MockCSIGenerator
    │
    └─> v1/src/config/settings.py (通过服务层间接依赖)
          └─> CSI 处理参数配置
```

### 5.2 外部库依赖

| 库 | 用途 | 关键 API |
|----|------|---------|
| `numpy` | 数组操作、数学运算 | `np.unwrap`, `np.fft`, `np.corrcoef` |
| `scipy.signal` | 信号处理 | `scipy.signal.windows.hamming`, `butter`, `filtfilt` |
| `scipy.fft` | 频域分析 | `scipy.fft.fft` |

### 5.3 调用方分析

| 调用方 | 调用方式 | 用途 |
|--------|---------|------|
| `services/pose_service.py` | `from src.core.csi_processor import CSIProcessor` | 姿态估计服务 |
| `services/pose_service.py` | `from src.core.phase_sanitizer import PhaseSanitizer` | 相位数据清洗 |
| `services/hardware_service.py` | `from src.core.router_interface import RouterInterface` | 硬件服务 |
| `tests/integration/*.py` | 直接导入 | 集成测试 |
| `src/__init__.py` | 统一导出 | 包接口 |

### 5.4 配置集成

配置通过 `ConfigManager` (v1/src/config.py) 统一管理：

```python
# v1/src/config/settings.py:84-90
# CSI 处理相关配置项
csi_sampling_rate: int = 1000
csi_window_size: int = 512
csi_overlap: float = 0.5
csi_noise_threshold: float = 0.1
csi_human_detection_threshold: float = 0.8
csi_smoothing_factor: float = 0.9
csi_max_history_size: int = 500
```

配置流向：
```
Settings (config/settings.py)
    ↓
ConfigManager (config.py:65-78)
    ↓
PoseService (services/pose_service.py:66-90)
    ↓
CSIProcessor / PhaseSanitizer 实例化
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 真实硬件支持缺失

**风险等级**: 高

```python
# v1/src/core/router_interface.py:152-169
async def _collect_real_csi_data(self) -> Optional[np.ndarray]:
    """真实 CSI 数据采集 - 当前直接抛出异常"""
    raise RuntimeError(
        "Real CSI data collection from router requires "
        "hardware setup that is not configured."
    )
```

**影响**: 系统目前仅支持 Mock 模式运行，无法接入真实 WiFi 硬件。

**缓解措施**: 
- Mock 模式通过 `settings.mock_hardware = True` 启用
- 需实现 ESP32 或 Atheros 路由器的实际数据采集驱动

#### 6.1.2 多普勒特征计算依赖历史缓存

**风险**: 冷启动时（历史数据不足 2 帧）多普勒特征返回零数组

```python
# v1/src/core/csi_processor.py:409-432
if len(self._phase_cache) >= 2:
    # 计算多普勒谱
else:
    doppler_shift = np.zeros(n_doppler_bins)  # 冷启动回退
```

**影响**: 系统启动初期人体检测精度可能下降。

#### 6.1.3 相位低通滤波长度限制

```python
# v1/src/core/phase_sanitizer.py:248-252
min_filter_length = 18  # filtfilt 要求的最小长度
if phase_data.shape[1] < min_filter_length:
    return filtered_data  # 跳过滤波
```

**影响**: 子载波数 < 18 时噪声滤波失效。

### 6.2 边界条件

| 边界 | 限制 | 代码位置 |
|------|------|---------|
| 历史缓存 | max_history_size (默认 500) | csi_processor.py:74 |
| 多普勒窗口 | doppler_window (默认 64) | csi_processor.py:87 |
| 相位范围 | [-π, π] | phase_sanitizer.py:43 |
| 重叠比例 | [0, 1) | csi_processor.py:115-116 |
| 平滑窗口 | 必须为奇数 | phase_sanitizer.py:207-209 |

### 6.3 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 测试要求 |
|------|-----------|-----------|---------|
| 预处理 | O(n_antennas × n_subcarriers) | O(1) | < 10ms |
| 特征提取 | O(n_history × n_subcarriers) | O(n_history) | - |
| 多普勒计算 | O(doppler_window) | O(1) | - |
| 相位清洗 | O(n_antennas × n_subcarriers) | O(1) | < 5ms |

### 6.4 改进建议

#### 6.4.1 高优先级

1. **实现真实硬件驱动**
   - 完成 ESP32 UDP 数据接收 (csi_extractor.py 已有基础)
   - 实现 Atheros CSI Tool 二进制解析器
   - 添加路由器 SSH 命令执行能力

2. **优化多普勒计算**
   ```python
   # 建议: 冷启动时使用滑动窗口填充
   def _bootstrap_doppler_cache(self, initial_data: CSIData):
       """使用初始数据填充缓存以加速收敛"""
       for _ in range(min(2, self._doppler_window)):
           self._phase_cache.append(np.mean(initial_data.phase, axis=0))
   ```

3. **添加数据流背压控制**
   - 当前历史缓存使用固定大小 deque
   - 建议添加生产者-消费者队列防止内存溢出

#### 6.4.2 中优先级

4. **相位清洗算法增强**
   - 当前使用简单 Z-score 异常值检测
   - 建议: 引入基于 Hampel 滤波器的鲁棒检测

5. **特征维度动态适配**
   - 当前子载波数硬编码为 56
   - 建议: 根据实际 CSI 数据动态调整特征维度

6. **配置热重载支持**
   ```python
   # 建议添加
   def update_config(self, new_config: Dict[str, Any]):
       """运行时更新配置参数"""
       self._validate_config(new_config)
       self.config.update(new_config)
       # 更新派生参数
       self.max_history_size = new_config.get('max_history_size', 500)
       self.csi_history = deque(maxlen=self.max_history_size)
   ```

#### 6.4.3 低优先级

7. **添加更多信号处理算法**
   - PCA 降维减少特征维度
   - 小波变换替代 FFT 进行时频分析
   - 自适应滤波器替代固定 Butterworth

8. **性能监控增强**
   - 添加各处理阶段的耗时直方图
   - 实现处理延迟的 P99/P95 统计

---

## 7. 附录

### 7.1 文件清单

```
v1/src/core/
├── __init__.py           # 包初始化，导出三个核心类
├── csi_processor.py      # CSI 数据处理器 (467 行)
├── phase_sanitizer.py    # 相位数据清洗器 (347 行)
└── router_interface.py   # 路由器接口 (294 行)

v1/tests/unit/
├── test_csi_processor.py           # CSI 处理器单元测试
├── test_csi_processor_tdd.py       # TDD 风格测试
├── test_phase_sanitizer.py         # 相位清洗器单元测试
├── test_phase_sanitizer_tdd.py     # TDD 风格测试
└── test_router_interface.py        # 路由器接口测试

v1/tests/integration/
├── test_csi_pipeline.py            # CSI 流水线集成测试
└── test_inference_pipeline.py      # 推理流水线集成测试
```

### 7.2 关键常量

| 常量 | 值 | 位置 | 说明 |
|------|-----|------|------|
| `MAGIC` | 0xC5110001 | csi_extractor.py:150 | ESP32 二进制帧魔数 |
| `HEADER_SIZE` | 20 | csi_extractor.py:151 | ESP32 帧头大小 |
| `n_doppler_bins` | 64 | csi_processor.py:407 | 多普勒 FFT 点数 |
| `min_filter_length` | 18 | phase_sanitizer.py:248 | 滤波最小长度 |

### 7.3 版本历史

- **当前实现**: 基于 TDD 方法开发，支持 Mock 模式运行
- **已知限制**: 真实硬件 CSI 采集未完全实现
- **测试覆盖**: 单元测试 + 集成测试覆盖主要路径

---

*文档结束*
