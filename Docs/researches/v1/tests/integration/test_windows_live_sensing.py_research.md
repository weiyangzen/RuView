# Windows Live Sensing Integration Test Research

## 文件信息
- **文件路径**: `v1/tests/integration/test_windows_live_sensing.py`
- **文件大小**: 6,224 bytes
- **测试类型**: 集成测试 (Integration Test) / 实机测试 (Live Test)
- **测试目标**: Windows WiFi RSSI 实时感知管道

---

## 1. 场景与职责

### 1.1 测试场景

该测试文件针对 **ADR-013 商品级感知管道 (Commodity Sensing Pipeline)** 进行实机集成测试，在真实 Windows 硬件环境下验证：

1. **RSSI 数据采集**: 通过 Windows `netsh` 命令采集 WiFi 信号强度
2. **特征提取**: 从 RSSI 时间序列提取时域和频域特征
3. **运动分类**: 基于特征进行人体存在/运动状态分类
4. **端到端管道**: 验证 Collector → Extractor → Classifier 完整流程

### 1.2 测试职责

| 职责 | 说明 |
|------|------|
| 硬件兼容性验证 | 验证 Windows WiFi 接口可正常采集 RSSI |
| 数据质量验证 | 验证采集的 RSSI 值在有效范围内且有合理变化 |
| 管道完整性验证 | 验证各组件串联后数据流正确 |
| 实时性能验证 | 验证采样率和处理延迟满足要求 |

### 1.3 执行条件

```python
# 严格的执行条件检查
_IS_WINDOWS = platform.system() == "Windows"

def _wifi_connected() -> bool:
    """检查 WiFi 是否已连接"""
    r = subprocess.run(
        ["netsh", "wlan", "show", "interfaces"],
        capture_output=True, text=True, timeout=5,
    )
    return "connected" in r.stdout.lower() and \
           "disconnected" not in r.stdout.lower().split("state")[1][:30]

# 非 Windows 或无 WiFi 连接时跳过整个模块
pytestmark = pytest.mark.skipif(
    not (_IS_WINDOWS and _wifi_connected()),
    reason="Requires Windows with connected WiFi",
)
```

---

## 2. 功能点目的

### 2.1 被测系统架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                  ADR-013 Commodity Sensing Pipeline                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────┐  │
│  │  WindowsWifi     │───►│  RssiFeature     │───►│  Presence    │  │
│  │  Collector       │    │  Extractor       │    │  Classifier  │  │
│  └──────────────────┘    └──────────────────┘    └──────────────┘  │
│           │                       │                       │        │
│           ▼                       ▼                       ▼        │
│    ┌──────────────┐        ┌──────────────┐        ┌────────────┐  │
│    │  netsh wlan  │        │  scipy.fft   │        │  Rule-based │  │
│    │  show interfaces     │  numpy.stats │        │  Threshold  │  │
│    └──────────────┘        └──────────────┘        └────────────┘  │
│                                                                     │
│  Data Flow: RSSI samples → Features → MotionLevel/Confidence       │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 核心功能点

#### 2.2.1 WindowsWifiCollector
- **数据源**: `netsh wlan show interfaces` 命令输出
- **采样参数**: 
  - 默认接口: `"Wi-Fi"`
  - 采样率: 2.0 Hz（Windows netsh 响应较慢，约 200-400ms/次）
- **输出数据**: `WifiSample` 数据类
  - `rssi_dbm`: 信号强度 (-100 到 0 dBm)
  - `noise_dbm`: 噪声底 (-95 dBm 估计值)
  - `link_quality`: 链路质量 (0.0-1.0)
  - `timestamp`: UNIX 时间戳

#### 2.2.2 RssiFeatureExtractor
- **分析窗口**: 默认 10 秒
- **时域特征**: 均值、方差、标准差、偏度、峰度、范围、四分位距
- **频域特征**: 
  - 主导频率 (dominant_freq_hz)
  - 呼吸带能量 (0.1-0.5 Hz)
  - 运动带能量 (0.5-3.0 Hz)
  - 总频谱能量
- **变点检测**: CUSUM 算法检测 RSSI 突变

#### 2.2.3 PresenceClassifier
- **分类规则**:
  - `ABSENT`: 方差 < 阈值 (默认 0.5)
  - `ACTIVE`: 方差 ≥ 阈值 且 运动带能量 ≥ 阈值 (默认 0.1)
  - `PRESENT_STILL`: 方差 ≥ 阈值 但 运动带能量 < 阈值
- **置信度计算**: 基于方差/能量与阈值的比值 + 交叉接收器一致性

#### 2.2.4 CommodityBackend
- **职责**: 封装整个感知管道，提供统一接口
- **能力声明**: `PRESENCE`, `MOTION`（不支持 RESPIRATION/LOCATION/POSE）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 RSSI 采集流程

```python
# WindowsWifiCollector._read_sample() 实现

def _read_sample(self) -> WifiSample:
    # 执行 netsh 命令
    result = subprocess.run(
        ["netsh", "wlan", "show", "interfaces"],
        capture_output=True, text=True, timeout=5.0,
    )
    
    rssi = -80.0
    signal_pct = 0.0
    
    # 解析输出
    for line in result.stdout.splitlines():
        stripped = line.strip()
        if stripped.lower().startswith("rssi"):
            # Win10+ 直接提供 RSSI dBm 值
            rssi = float(stripped.split(":")[1].strip())
        elif stripped.lower().startswith("signal"):
            # 信号百分比 (100% ≈ -30 dBm, 0% ≈ -90 dBm)
            pct_str = stripped.split(":")[1].strip().rstrip("%")
            signal_pct = float(pct_str)
    
    link_quality = signal_pct / 100.0
    noise_dbm = -95.0  # Windows 不直接暴露，使用估计值
    
    return WifiSample(
        timestamp=time.time(),
        rssi_dbm=rssi,
        noise_dbm=noise_dbm,
        link_quality=link_quality,
        tx_bytes=self._cumulative_tx,  # 合成计数器
        rx_bytes=self._cumulative_rx,
        retry_count=0,
        interface=self._interface,
    )
```

#### 3.1.2 特征提取流程

```python
# RssiFeatureExtractor.extract() 实现

def extract(self, samples: List[WifiSample]) -> RssiFeatures:
    # 1. 裁剪到分析窗口
    samples = self._trim_to_window(samples)
    
    # 2. 提取 RSSI 数组
    rssi = np.array([s.rssi_dbm for s in samples], dtype=np.float64)
    timestamps = np.array([s.timestamp for s in samples], dtype=np.float64)
    
    # 3. 估计实际采样率
    dt = np.diff(timestamps)
    sample_rate = 1.0 / np.mean(dt) if len(dt) > 0 else 10.0
    
    # 4. 计算时域特征
    features.mean = float(np.mean(rssi))
    features.variance = float(np.var(rssi, ddof=1))
    features.std = float(np.std(rssi, ddof=1))
    features.skewness = float(scipy_stats.skew(rssi))
    features.kurtosis = float(scipy_stats.kurtosis(rssi))
    
    # 5. 计算频域特征 (FFT)
    self._compute_frequency_domain(rssi, sample_rate, features)
    
    # 6. 变点检测 (CUSUM)
    self._compute_change_points(rssi, features)
    
    return features
```

#### 3.1.3 分类流程

```python
# PresenceClassifier.classify() 实现

def classify(self, features: RssiFeatures) -> SensingResult:
    variance = features.variance
    motion_energy = features.motion_band_power
    breathing_energy = features.breathing_band_power
    
    # 1. 存在性判断
    presence = variance >= self._var_thresh
    
    # 2. 运动级别判断
    if not presence:
        level = MotionLevel.ABSENT
    elif motion_energy >= self._motion_thresh:
        level = MotionLevel.ACTIVE
    else:
        level = MotionLevel.PRESENT_STILL
    
    # 3. 置信度计算
    confidence = self._compute_confidence(
        variance, motion_energy, breathing_energy, level
    )
    
    return SensingResult(
        motion_level=level,
        confidence=confidence,
        presence_detected=presence,
        ...
    )
```

### 3.2 数据结构

#### 3.2.1 WifiSample 数据类

```python
@dataclass(frozen=True)
class WifiSample:
    """A single WiFi measurement sample."""
    
    timestamp: float          # UNIX epoch seconds
    rssi_dbm: float           # Received signal strength (-100 to 0 dBm)
    noise_dbm: float          # Noise floor (dBm)
    link_quality: float       # Link quality 0-1 (normalised)
    tx_bytes: int             # Cumulative TX bytes
    rx_bytes: int             # Cumulative RX bytes
    retry_count: int          # Cumulative retry count
    interface: str            # WiFi interface name
```

#### 3.2.2 RssiFeatures 数据类

```python
@dataclass
class RssiFeatures:
    """Container for all extracted RSSI features."""
    
    # 时域特征
    mean: float = 0.0
    variance: float = 0.0
    std: float = 0.0
    skewness: float = 0.0
    kurtosis: float = 0.0
    range: float = 0.0
    iqr: float = 0.0
    
    # 频域特征
    dominant_freq_hz: float = 0.0
    breathing_band_power: float = 0.0   # 0.1 - 0.5 Hz
    motion_band_power: float = 0.0      # 0.5 - 3.0 Hz
    total_spectral_power: float = 0.0
    
    # 变点检测
    change_points: List[int] = field(default_factory=list)
    n_change_points: int = 0
    
    # 元数据
    n_samples: int = 0
    duration_seconds: float = 0.0
    sample_rate_hz: float = 0.0
```

#### 3.2.3 SensingResult 数据类

```python
@dataclass
class SensingResult:
    """Output of the presence/motion classifier."""
    
    motion_level: MotionLevel      # ABSENT / PRESENT_STILL / ACTIVE
    confidence: float              # 0.0 to 1.0
    presence_detected: bool
    rssi_variance: float
    motion_band_energy: float
    breathing_band_energy: float
    n_change_points: int
    details: str = ""              # 人类可读的分类详情
```

#### 3.2.4 MotionLevel 枚举

```python
class MotionLevel(Enum):
    """Classified motion state."""
    
    ABSENT = "absent"              # 无人
    PRESENT_STILL = "present_still"  # 有人静止
    ACTIVE = "active"              # 有人活动
```

### 3.3 算法细节

#### 3.3.1 CUSUM 变点检测

```python
def cusum_detect(signal, target, threshold, drift):
    """
    CUSUM (cumulative sum) change-point detection.
    检测信号均值的突变（上升和下降）。
    """
    s_pos = 0.0  # 正向累积和
    s_neg = 0.0  # 负向累积和
    change_points = []
    
    for i in range(len(signal)):
        deviation = signal[i] - target
        
        # 正向漂移累积
        s_pos = max(0.0, s_pos + deviation - drift)
        # 负向漂移累积
        s_neg = max(0.0, s_neg - deviation - drift)
        
        # 超过阈值则标记为变点
        if s_pos > threshold or s_neg > threshold:
            change_points.append(i)
            s_pos = 0.0  # 重置
            s_neg = 0.0
    
    return change_points
```

#### 3.3.2 频域分析

```python
def _compute_frequency_domain(rssi, sample_rate, features):
    """使用 FFT 计算频域特征"""
    
    # 去直流
    signal = rssi - np.mean(rssi)
    
    # 加汉宁窗减少频谱泄漏
    window = np.hanning(len(signal))
    windowed = signal * window
    
    # 实数 FFT
    fft_vals = scipy_fft.rfft(windowed)
    freqs = scipy_fft.rfftfreq(len(signal), d=1.0/sample_rate)
    
    # 功率谱密度
    psd = (np.abs(fft_vals) ** 2) / len(signal)
    
    # 跳过 DC 分量
    freqs_no_dc = freqs[1:]
    psd_no_dc = psd[1:]
    
    # 主导频率
    features.dominant_freq_hz = freqs_no_dc[np.argmax(psd_no_dc)]
    
    # 频带能量
    features.breathing_band_power = _band_power(freqs_no_dc, psd_no_dc, 0.1, 0.5)
    features.motion_band_power = _band_power(freqs_no_dc, psd_no_dc, 0.5, 3.0)
```

### 3.4 测试命令

```bash
# 运行 Windows 实机感知测试（需要 Windows + WiFi 连接）
python -m pytest v1/tests/integration/test_windows_live_sensing.py -v -o "addopts=" -s

# 运行特定测试类
python -m pytest v1/tests/integration/test_windows_live_sensing.py::TestWindowsWifiCollectorLive -v -s

# 运行端到端管道测试
python -m pytest v1/tests/integration/test_windows_live_sensing.py::TestFullPipelineLive -v -s

# 强制运行（跳过平台检查，会失败）
python -m pytest v1/tests/integration/test_windows_live_sensing.py --no-header -rN
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 职责 | 关键类/函数 |
|---------|------|------------|
| `v1/src/sensing/rssi_collector.py` | RSSI 采集 | `WindowsWifiCollector`, `WifiSample` |
| `v1/src/sensing/feature_extractor.py` | 特征提取 | `RssiFeatureExtractor`, `RssiFeatures` |
| `v1/src/sensing/classifier.py` | 运动分类 | `PresenceClassifier`, `MotionLevel`, `SensingResult` |
| `v1/src/sensing/backend.py` | 后端封装 | `CommodityBackend`, `Capability` |

### 4.2 调用关系图

```
test_windows_live_sensing.py
    ├── TestWindowsWifiCollectorLive
    │   ├── test_collect_once_returns_valid_sample
    │   ├── test_collect_multiple_samples_over_time
    │   └── test_rssi_varies_between_samples
    └── TestFullPipelineLive
        ├── test_full_pipeline_produces_sensing_result
        └── test_commodity_backend_with_windows_collector

实际实现依赖:
    v1/src/sensing/rssi_collector.py
        ├── WindowsWifiCollector
        │   ├── start() ──► _sample_loop() (后台线程)
        │   ├── stop()
        │   ├── collect_once() ──► _read_sample()
        │   └── _read_sample() ──► netsh wlan show interfaces
        └── WifiSample (dataclass)
    
    v1/src/sensing/feature_extractor.py
        ├── RssiFeatureExtractor
        │   ├── extract() ──► _trim_to_window()
        │   ├── _compute_time_domain() ──► numpy/scipy
        │   ├── _compute_frequency_domain() ──► scipy.fft
        │   └── _compute_change_points() ──► cusum_detect()
        └── RssiFeatures (dataclass)
    
    v1/src/sensing/classifier.py
        ├── PresenceClassifier
        │   ├── classify() ──► _compute_confidence()
        │   └── _compute_confidence()
        ├── MotionLevel (Enum)
        └── SensingResult (dataclass)
    
    v1/src/sensing/backend.py
        ├── CommodityBackend
        │   ├── start() ──► collector.start()
        │   ├── get_result() ──► extract() → classify()
        │   └── get_capabilities()
        └── Capability (Enum)
```

### 4.3 关键代码片段

#### 4.3.1 Windows RSSI 采集

```python
# v1/src/sensing/rssi_collector.py:581-626

def _read_sample(self) -> WifiSample:
    result = subprocess.run(
        ["netsh", "wlan", "show", "interfaces"],
        capture_output=True, text=True, timeout=5.0,
    )
    rssi = -80.0
    signal_pct = 0.0

    for line in result.stdout.splitlines():
        stripped = line.strip()
        if stripped.lower().startswith("rssi"):
            try:
                rssi = float(stripped.split(":")[1].strip())
            except (IndexError, ValueError):
                pass
        elif stripped.lower().startswith("signal"):
            try:
                pct_str = stripped.split(":")[1].strip().rstrip("%")
                signal_pct = float(pct_str)
            except (IndexError, ValueError):
                pass

    link_quality = signal_pct / 100.0
    noise_dbm = -95.0  # Estimated
    
    # Synthetic counters (netsh doesn't provide byte counts)
    self._cumulative_tx += 1500
    self._cumulative_rx += 3000

    return WifiSample(
        timestamp=time.time(),
        rssi_dbm=rssi,
        noise_dbm=noise_dbm,
        link_quality=link_quality,
        tx_bytes=self._cumulative_tx,
        rx_bytes=self._cumulative_rx,
        retry_count=0,
        interface=self._interface,
    )
```

#### 4.3.2 频带能量计算

```python
# v1/src/sensing/feature_extractor.py:277-285

def _band_power(freqs, psd, low_hz, high_hz):
    """Sum PSD within a frequency band [low_hz, high_hz]."""
    mask = (freqs >= low_hz) & (freqs <= high_hz)
    return float(np.sum(psd[mask]))

# 使用:
# breathing_band_power = _band_power(freqs, psd, 0.1, 0.5)  # 呼吸频率
# motion_band_power = _band_power(freqs, psd, 0.5, 3.0)     # 运动频率
```

#### 4.3.3 置信度计算

```python
# v1/src/sensing/classifier.py:153-201

def _compute_confidence(self, variance, motion_energy, breathing_energy, 
                        level, other_results):
    """
    置信度组成:
    - Base (60%): 方差与阈值的比值
    - Spectral (20%): 相关频带能量
    - Agreement (20%): 交叉接收器一致性
    """
    # Base confidence
    if level == MotionLevel.ABSENT:
        base = max(0.0, 1.0 - variance / self._var_thresh)
    else:
        ratio = variance / self._var_thresh
        base = min(1.0, ratio)
    
    # Spectral confidence
    if level == MotionLevel.ACTIVE:
        spectral = min(1.0, motion_energy / self._motion_thresh)
    elif level == MotionLevel.PRESENT_STILL:
        spectral = min(1.0, breathing_energy / self._motion_thresh)
    else:
        spectral = 1.0
    
    # Cross-receiver agreement
    agreement = 1.0
    if other_results:
        same_level = sum(1 for r in other_results if r.motion_level == level)
        agreement = (same_level + 1) / (len(other_results) + 1)
    
    # Weighted combination
    return 0.6 * base + 0.2 * spectral + 0.2 * agreement
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| numpy | - | 数值计算、数组操作 |
| scipy | - | FFT、统计函数 |
| pytest | - | 测试框架 |
| netsh | Windows 内置 | WiFi 接口信息获取 |

### 5.2 内部依赖

| 模块 | 导入路径 | 用途 |
|------|---------|------|
| WindowsWifiCollector | `v1.src.sensing.rssi_collector` | RSSI 采集 |
| WifiSample | `v1.src.sensing.rssi_collector` | 数据类型 |
| RssiFeatureExtractor | `v1.src.sensing.feature_extractor` | 特征提取 |
| RssiFeatures | `v1.src.sensing.feature_extractor` | 特征类型 |
| PresenceClassifier | `v1.src.sensing.classifier` | 运动分类 |
| MotionLevel | `v1.src.sensing.classifier` | 枚举类型 |
| SensingResult | `v1.src.sensing.classifier` | 结果类型 |
| CommodityBackend | `v1.src.sensing.backend` | 后端封装 |
| Capability | `v1.src.sensing.backend` | 能力枚举 |

### 5.3 平台特定依赖

```python
# Windows 平台检查
_IS_WINDOWS = platform.system() == "Windows"

# WiFi 连接状态检查
def _wifi_connected() -> bool:
    if not _IS_WINDOWS:
        return False
    try:
        r = subprocess.run(
            ["netsh", "wlan", "show", "interfaces"],
            capture_output=True, text=True, timeout=5,
        )
        return "connected" in r.stdout.lower() and \
               "disconnected" not in r.stdout.lower().split("state")[1][:30]
    except Exception:
        return False
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 平台依赖风险

| 风险 | 说明 | 影响 |
|------|------|------|
| Windows 专属 | 测试只能在 Windows 上运行 | CI/CD 难以覆盖 |
| netsh 依赖 | 依赖 Windows 特定命令 | 无法移植到其他平台 |
| WiFi 状态依赖 | 需要活跃的 WiFi 连接 | 测试不稳定 |
| 采样率限制 | netsh 响应慢，限制在 2Hz | 高频运动检测受限 |

#### 6.1.2 数据质量风险

| 风险 | 说明 | 位置 |
|------|------|------|
| RSSI 量化 | netsh 可能返回离散的 RSSI 值 | 影响特征精度 |
| 噪声估计 | Windows 不暴露噪声底，使用固定估计 | 影响 SNR 计算 |
| 字节计数合成 | TX/RX 字节为合成值，非真实 | 影响流量分析 |
| 单接口限制 | 只能监控一个 WiFi 接口 | 多 AP 场景受限 |

#### 6.1.3 算法风险

| 风险 | 说明 | 影响 |
|------|------|------|
| 阈值敏感 | 分类阈值固定，不适应环境变化 | 误报/漏报 |
| 无自适应 | 缺乏在线学习或自适应机制 | 环境变化后性能下降 |
| 单变量 | 仅使用 RSSI，无 CSI 相位信息 | 检测能力受限 |

### 6.2 边界条件

```python
# 测试覆盖的边界条件

# 1. RSSI 有效范围
assert -100 <= sample.rssi_dbm <= 0

# 2. 链路质量范围
assert 0.0 <= sample.link_quality <= 1.0

# 3. 最小样本数
assert len(samples) >= 5  # 特征提取需要至少 4 个样本

# 4. 采样时间
sleep(6)   # 以 2Hz 采集约 12 个样本
sleep(8)   # 以 2Hz 采集约 16 个样本
sleep(10)  # 以 2Hz 采集约 20 个样本

# 5. 分类结果边界
assert 0.0 <= result.confidence <= 1.0
assert isinstance(result.motion_level, MotionLevel)
```

### 6.3 改进建议

#### 6.3.1 测试改进

1. **添加模拟模式测试**
```python
# 使用 SimulatedCollector 在非 Windows 平台运行测试
@pytest.fixture
def collector():
    if _IS_WINDOWS and _wifi_connected():
        return WindowsWifiCollector(interface="Wi-Fi")
    else:
        # 使用模拟采集器作为 fallback
        from v1.src.sensing.rssi_collector import SimulatedCollector
        return SimulatedCollector(seed=42)
```

2. **添加性能基准测试**
```python
def test_sampling_rate_meets_requirement():
    """验证实际采样率符合目标"""
    collector = WindowsWifiCollector(sample_rate_hz=2.0)
    collector.start()
    time.sleep(10)
    collector.stop()
    
    samples = collector.get_samples()
    actual_rate = len(samples) / 10.0
    assert 1.5 <= actual_rate <= 2.5  # 允许 25% 误差
```

3. **添加鲁棒性测试**
```python
def test_collector_handles_wifi_disconnection():
    """测试 WiFi 断开时的错误处理"""
    ...

def test_collector_recovers_after_wifi_reconnect():
    """测试 WiFi 重连后自动恢复"""
    ...
```

#### 6.3.2 实现改进

1. **自适应阈值**
```python
class AdaptivePresenceClassifier(PresenceClassifier):
    def __init__(self, ...):
        super().__init__(...)
        self._variance_history = deque(maxlen=100)
    
    def classify(self, features):
        # 更新历史
        self._variance_history.append(features.variance)
        
        # 动态调整阈值
        if len(self._variance_history) >= 20:
            baseline = np.percentile(self._variance_history, 10)
            self._var_thresh = max(0.5, baseline * 2.0)
        
        return super().classify(features)
```

2. **多接口支持**
```python
class MultiInterfaceCollector:
    """同时监控多个 WiFi 接口"""
    def __init__(self, interfaces: List[str]):
        self._collectors = [
            WindowsWifiCollector(iface) for iface in interfaces
        ]
```

3. **Windows Native API 替代**
```python
# 使用 Windows Native Wifi API 替代 netsh
# 可获得更低延迟和更多指标
import ctypes
from ctypes import wintypes

class NativeWindowsWifiCollector:
    """使用 Wlan API 而非 netsh"""
    ...
```

#### 6.3.3 跨平台支持

| 平台 | 当前支持 | 建议实现 |
|------|---------|---------|
| Windows | ✅ netsh | Wlan API |
| Linux | ✅ /proc + iw | nl80211 |
| macOS | ✅ CoreWLAN | 已支持 |
| Docker/WSL | ❌ | 使用 SimulatedCollector |

### 6.4 性能基准

| 指标 | 当前值 | 目标值 | 瓶颈 |
|------|--------|--------|------|
| 采样率 | 2 Hz | 10 Hz | netsh 延迟 |
| 特征提取延迟 | < 10ms | < 5ms | FFT 计算 |
| 分类延迟 | < 1ms | < 1ms | ✓ 满足 |
| 端到端延迟 | ~500ms | < 100ms | 采样窗口 |

---

## 7. 总结

`test_windows_live_sensing.py` 是 WiFi-DensePose 系统中 **ADR-013 商品级感知管道** 的实机集成测试文件，主要特点：

1. **实机测试**: 在真实 Windows 硬件上运行，验证端到端功能
2. **平台限制**: 严格依赖 Windows + WiFi 连接，其他平台自动跳过
3. **管道验证**: 覆盖 Collector → Extractor → Classifier 完整流程
4. **数据质量**: 验证 RSSI 范围、样本数量、特征有效性

测试采用条件跳过机制 (`pytestmark`) 确保在非 Windows 环境不会失败，但这也导致 CI/CD 难以覆盖。建议后续补充跨平台模拟测试和性能基准测试。
