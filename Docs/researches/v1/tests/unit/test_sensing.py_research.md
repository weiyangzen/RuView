# test_sensing.py 深度研究文档

## 文件信息
- **路径**: `v1/tests/unit/test_sensing.py`
- **大小**: 31,064 bytes (807 行)
- **类型**: 单元测试文件
- **测试目标**: ADR-013 商品感知模块 (Commodity Sensing Module)

---

## 1. 场景与职责

### 1.1 测试文件定位
本测试文件是 **ADR-013 (Commodity Sensing)** 架构决策记录的核心测试实现，专注于验证基于 RSSI (Received Signal Strength Indicator) 的 WiFi 感知系统。该系统能够在不使用专用 CSI (Channel State Information) 硬件的情况下，通过普通 WiFi 信号检测人体存在和运动。

### 1.2 被测系统架构
```
┌─────────────────────────────────────────────────────────────────┐
│                    Commodity Sensing Pipeline                    │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Collector  │ -> │  Extractor   │ -> │  Classifier  │      │
│  │              │    │              │    │              │      │
│  │ - LinuxWifi  │    │ - Time-domain│    │ - ABSENT     │      │
│  │ - WindowsWifi│    │ - Frequency  │    │ - PRESENT    │      │
│  │ - Simulated  │    │ - CUSUM      │    │ - ACTIVE     │      │
│  │ - macOS      │    │              │    │              │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心组件职责

| 组件 | 文件 | 职责 |
|------|------|------|
| `RingBuffer` | `rssi_collector.py` | 线程安全的固定大小环形缓冲区，存储 WiFi 样本 |
| `SimulatedCollector` | `rssi_collector.py` | 确定性信号生成器，用于测试和开发 |
| `LinuxWifiCollector` | `rssi_collector.py` | 从 Linux `/proc/net/wireless` 读取真实 RSSI |
| `WindowsWifiCollector` | `rssi_collector.py` | 从 Windows `netsh wlan` 读取真实 RSSI |
| `MacosWifiCollector` | `rssi_collector.py` | 从 macOS CoreWLAN 读取真实 RSSI |
| `RssiFeatureExtractor` | `feature_extractor.py` | 提取时域和频域特征 |
| `PresenceClassifier` | `classifier.py` | 基于规则的存在/运动分类器 |
| `CommodityBackend` | `backend.py` | 整合采集-提取-分类的完整后端 |

### 1.4 测试覆盖范围

| 测试类 | 测试数量 | 覆盖功能 |
|--------|----------|----------|
| `TestRingBuffer` | 4 个测试 | 环形缓冲区操作 |
| `TestSimulatedCollector` | 5 个测试 | 模拟采集器确定性行为 |
| `TestFeatureExtractor` | 8 个测试 | 特征提取准确性 |
| `TestCusum` | 4 个测试 | 变点检测算法 |
| `TestPresenceClassifier` | 7 个测试 | 分类逻辑和置信度 |
| `TestCommodityBackend` | 7 个测试 | 完整管道集成 |
| `TestBandPower` | 2 个测试 | 频带功率计算 |
| `TestLinuxWifiCollectorAvailability` | 4 个测试 | Linux 采集器可用性检查 |
| `TestCreateCollector` | 5 个测试 | 工厂函数平台适配 |

---

## 2. 功能点目的

### 2.1 RingBuffer 测试组

#### `test_append_and_get_all`
**目的**: 验证基本的追加和获取操作
```python
buf = RingBuffer(max_size=5)
buf.append(WifiSample(...))  # 追加样本
samples = buf.get_all()       # 获取所有样本（按时间顺序）
```

#### `test_ring_buffer_overflow`
**目的**: 验证环形缓冲区的溢出处理
- 当数据超过 `max_size` 时，最旧的数据被丢弃
- 验证 FIFO (先进先出) 语义

#### `test_get_last_n`
**目的**: 验证获取最近 N 个样本的功能
- 用于滑动窗口分析
- 返回最近的 N 个样本（最新的在最后）

#### `test_clear`
**目的**: 验证清空操作

### 2.2 SimulatedCollector 测试组

#### `test_deterministic_output_same_seed`
**目的**: 验证相同种子产生相同的确定性输出
```python
c1 = SimulatedCollector(seed=123, sample_rate_hz=10.0)
c2 = SimulatedCollector(seed=123, sample_rate_hz=10.0)
# 两个采集器产生的样本应该完全相同
```
**重要性**: 确保测试结果可重复，便于调试和回归测试

#### `test_different_seeds_differ`
**目的**: 验证不同种子产生不同的随机序列

#### `test_sinusoidal_component`
**目的**: 验证正弦信号分量的准确性
```python
c = SimulatedCollector(
    baseline_dbm=-50.0,        # 基线信号强度
    sine_freq_hz=1.0,          # 1 Hz 正弦波（模拟呼吸频率）
    sine_amplitude_dbm=5.0,    # 5 dBm 振幅
    noise_std_dbm=0.0,         # 无噪声
)
```
- 验证均值接近基线 (-50 dBm)
- 验证峰峰值接近 2×振幅 (~10 dBm)

#### `test_step_change_injection`
**目的**: 验证阶跃变化注入功能
```python
c = SimulatedCollector(
    step_change_at=2.0,        # 2 秒时注入阶跃
    step_change_dbm=-10.0,     # 信号下降 10 dBm
)
```
- 用于测试变点检测算法
- 验证阶跃前后的均值变化

#### `test_sample_count`
**目的**: 验证样本数量计算
- `generate_samples(3.0)` 在 20 Hz 下应产生 60 个样本

### 2.3 FeatureExtractor 测试组

#### `test_time_domain_from_known_sine`
**目的**: 验证时域特征提取的数学准确性
```python
rssi = make_sinusoidal_rssi(
    freq_hz=1.0, amplitude=2.0, baseline=-50.0,
    duration_s=10.0, sample_rate=100.0,
)
features = ext.extract_from_array(rssi, sample_rate)

# 验证统计特性
assert abs(features.mean - (-50.0)) < 0.1        # 均值
assert abs(features.variance - 2.0) < 0.2        # 方差 = A²/2
assert abs(features.skewness) < 0.2              # 偏度 ~0（对称分布）
assert abs(features.range - 4.0) < 0.2           # 范围 = 2×振幅
```

#### `test_frequency_domain_dominant_frequency`
**目的**: 验证主导频率检测
- 0.3 Hz 信号应产生接近 0.3 Hz 的主导频率

#### `test_breathing_band_power`
**目的**: 验证呼吸频带 (0.1-0.5 Hz) 功率提取
```python
# 0.3 Hz 信号应在呼吸频带有显著功率
assert features.breathing_band_power > 0.1
assert features.motion_band_power < features.breathing_band_power
```

#### `test_motion_band_power`
**目的**: 验证运动频带 (0.5-3.0 Hz) 功率提取
```python
# 1.5 Hz 信号应在运动频带有显著功率
assert features.motion_band_power > 0.1
assert features.motion_band_power > features.breathing_band_power
```

#### `test_band_isolation_multi_frequency`
**目的**: 验证多频率信号的频带分离
- 0.2 Hz (呼吸) + 2.0 Hz (运动) 混合信号
- 两个频带都应检测到功率

#### `test_constant_signal_features`
**目的**: 验证恒定信号的边缘情况
- 方差、标准差、范围、IQR 应为 0
- 总频谱功率接近 0

#### `test_too_few_samples`
**目的**: 验证样本不足时的优雅处理
- 少于 4 个样本返回空特征

### 2.4 CUSUM 测试组

#### `test_step_change_detected`
**目的**: 验证 CUSUM 算法检测阶跃变化
```python
signal = make_step_signal(
    baseline=0.0, step_value=5.0,
    step_at_sample=100, n_samples=200,
)
change_points = cusum_detect(signal, target, threshold, drift)
# 应在样本 100 附近检测到变点
```

#### `test_no_change_point_in_constant`
**目的**: 验证恒定信号不产生误报

#### `test_multiple_step_changes`
**目的**: 验证多阶跃检测能力
```python
signal[100:200] = 5.0   # 阶跃上升
signal[200:] = 0.0       # 阶跃下降
# 应检测到至少两个变点
```

### 2.5 PresenceClassifier 测试组

#### `test_absent_when_low_variance`
**目的**: 验证低方差 = 无人存在
```python
features = RssiFeatures(variance=0.1, ...)  # 低于阈值 0.5
result = clf.classify(features)
assert result.motion_level == MotionLevel.ABSENT
assert result.presence_detected is False
```

#### `test_present_still_when_high_variance_low_motion`
**目的**: 验证高方差 + 低运动能量 = 静止存在
```python
features = RssiFeatures(
    variance=2.0,              # 高于存在阈值
    motion_band_power=0.05,    # 低于运动阈值
    breathing_band_power=0.3,  # 呼吸能量存在
)
assert result.motion_level == MotionLevel.PRESENT_STILL
```

#### `test_active_when_high_variance_high_motion`
**目的**: 验证高方差 + 高运动能量 = 活跃运动
```python
features = RssiFeatures(
    variance=3.0,
    motion_band_power=0.5,     # 高于运动阈值
)
assert result.motion_level == MotionLevel.ACTIVE
```

#### `test_confidence_for_absent_decreases_with_rising_variance`
**目的**: 验证置信度随方差接近阈值而降低
- 方差接近阈值时，对"无人"的判断不那么确定

#### `test_confidence_bounded_0_to_1`
**目的**: 验证置信度始终在 [0, 1] 范围内

#### `test_cross_receiver_agreement_boosts_confidence`
**目的**: 验证多接收器一致性提升置信度
```python
result_solo = clf.classify(features)
result_agreed = clf.classify(features, other_receiver_results=other)
assert result_agreed.confidence >= result_solo.confidence
```

### 2.6 CommodityBackend 测试组

#### `test_capabilities`
**目的**: 验证后端能力声明
```python
caps = backend.get_capabilities()
assert Capability.PRESENCE in caps
assert Capability.MOTION in caps
assert Capability.RESPIRATION not in caps  # 商品级不支持
assert Capability.POSE not in caps          # 商品级不支持
```

#### `test_full_pipeline`
**目的**: 验证端到端管道集成
```python
# SimulatedCollector -> features -> classification
result = backend.get_result()
assert result.presence_detected is True
assert result.motion_level in (MotionLevel.PRESENT_STILL, MotionLevel.ACTIVE)
```

#### `test_absent_with_constant_signal`
**目的**: 验证恒定信号导致"无人"判断

### 2.7 LinuxWifiCollector 可用性测试组

#### `test_unavailable_when_proc_missing`
**目的**: 验证 `/proc/net/wireless` 不存在时的优雅降级

#### `test_unavailable_when_interface_not_listed`
**目的**: 验证接口不存在时的错误报告

#### `test_available_when_interface_listed`
**目的**: 验证接口存在时的可用性检测

### 2.8 create_collector 工厂测试组

#### `test_returns_simulated_when_no_wifi`
**目的**: 验证无 WiFi 时回退到模拟采集器

#### `test_returns_linux_collector_when_available`
**目的**: 验证 Linux 系统使用真实采集器

#### `test_never_raises`
**目的**: 验证工厂函数永不抛出异常

---

## 3. 具体技术实现

### 3.1 信号处理算法

#### 3.1.1 频谱分析流程
```python
def _compute_frequency_domain(rssi, sample_rate, features):
    # 1. 去直流（移除均值）
    signal = rssi - np.mean(rssi)
    
    # 2. 应用 Hann 窗减少频谱泄漏
    window = np.hanning(n)
    windowed = signal * window
    
    # 3. 计算实数 FFT
    fft_vals = scipy_fft.rfft(windowed)
    freqs = scipy_fft.rfftfreq(n, d=1.0 / sample_rate)
    
    # 4. 计算功率谱密度
    psd = (np.abs(fft_vals) ** 2) / n
    
    # 5. 跳过直流分量
    freqs_no_dc = freqs[1:]
    psd_no_dc = psd[1:]
    
    # 6. 提取频带功率
    features.breathing_band_power = _band_power(freqs_no_dc, psd_no_dc, 0.1, 0.5)
    features.motion_band_power = _band_power(freqs_no_dc, psd_no_dc, 0.5, 3.0)
```

#### 3.1.2 CUSUM 变点检测算法
```python
def cusum_detect(signal, target, threshold, drift):
    """
    CUSUM (Cumulative Sum) 变点检测
    
    算法原理:
    - 计算每个样本与目标值的偏差
    - 累积正向和负向偏差
    - 当累积值超过阈值时触发变点检测
    """
    s_pos = 0.0  # 正向累积和
    s_neg = 0.0  # 负向累积和
    change_points = []
    
    for i, x in enumerate(signal):
        deviation = x - target
        s_pos = max(0.0, s_pos + deviation - drift)
        s_neg = max(0.0, s_neg - deviation - drift)
        
        if s_pos > threshold or s_neg > threshold:
            change_points.append(i)
            s_pos = 0.0  # 重置
            s_neg = 0.0
    
    return change_points
```

#### 3.1.3 分类决策逻辑
```python
def classify(self, features, other_receiver_results=None):
    # 1. 存在检测：方差超过阈值
    presence = variance >= self._var_thresh
    
    # 2. 运动级别判断
    if not presence:
        level = MotionLevel.ABSENT
    elif motion_energy >= self._motion_thresh:
        level = MotionLevel.ACTIVE
    else:
        level = MotionLevel.PRESENT_STILL
    
    # 3. 置信度计算（加权组合）
    confidence = 0.6 * base + 0.2 * spectral + 0.2 * agreement
```

### 3.2 数据结构定义

#### 3.2.1 WifiSample (不可变数据类)
```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float          # UNIX 时间戳（秒）
    rssi_dbm: float           # 接收信号强度（dBm）
    noise_dbm: float          # 噪声底（dBm）
    link_quality: float       # 链路质量 0-1
    tx_bytes: int             # 累计发送字节
    rx_bytes: int             # 累计接收字节
    retry_count: int          # 重试计数
    interface: str            # 接口名称
```

#### 3.2.2 RssiFeatures (特征容器)
```python
@dataclass
class RssiFeatures:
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
    breathing_band_power: float = 0.0   # 0.1-0.5 Hz
    motion_band_power: float = 0.0      # 0.5-3.0 Hz
    total_spectral_power: float = 0.0
    
    # 变点特征
    change_points: List[int] = field(default_factory=list)
    n_change_points: int = 0
    
    # 元数据
    n_samples: int = 0
    duration_seconds: float = 0.0
    sample_rate_hz: float = 0.0
```

#### 3.2.3 SensingResult (分类结果)
```python
@dataclass
class SensingResult:
    motion_level: MotionLevel      # 运动级别枚举
    confidence: float              # 置信度 0-1
    presence_detected: bool        # 是否检测到存在
    rssi_variance: float           # RSSI 方差
    motion_band_energy: float      # 运动频带能量
    breathing_band_energy: float   # 呼吸频带能量
    n_change_points: int           # 变点数量
    details: str = ""              # 详细说明字符串
```

### 3.3 线程安全机制

#### 3.3.1 RingBuffer 线程安全
```python
class RingBuffer:
    def __init__(self, max_size: int):
        self._buf: Deque[WifiSample] = deque(maxlen=max_size)
        self._lock = threading.Lock()
    
    def append(self, sample: WifiSample) -> None:
        with self._lock:
            self._buf.append(sample)
    
    def get_all(self) -> List[WifiSample]:
        with self._lock:
            return list(self._buf)  # 返回副本
```

#### 3.3.2 采集器后台线程
```python
def _sample_loop(self) -> None:
    interval = 1.0 / self._rate
    while self._running:
        t0 = time.monotonic()
        try:
            sample = self._read_sample()
            self._buffer.append(sample)
        except Exception:
            logger.exception("Error reading WiFi sample")
        
        # 精确控制采样间隔
        elapsed = time.monotonic() - t0
        sleep_time = max(0.0, interval - elapsed)
        if sleep_time > 0:
            time.sleep(sleep_time)
```

---

## 4. 关键代码路径与文件引用

### 4.1 完整依赖图
```
test_sensing.py
├── rssi_collector.py
│   ├── WifiSample (数据类)
│   ├── RingBuffer (线程安全缓冲区)
│   ├── WifiCollector (协议)
│   ├── LinuxWifiCollector (Linux 实现)
│   ├── WindowsWifiCollector (Windows 实现)
│   ├── MacosWifiCollector (macOS 实现)
│   ├── SimulatedCollector (模拟实现)
│   └── create_collector (工厂函数)
│
├── feature_extractor.py
│   ├── RssiFeatures (特征数据类)
│   ├── RssiFeatureExtractor (特征提取器)
│   ├── _band_power (频带功率计算)
│   └── cusum_detect (变点检测)
│
├── classifier.py
│   ├── MotionLevel (运动级别枚举)
│   ├── SensingResult (结果数据类)
│   └── PresenceClassifier (分类器)
│
└── backend.py
    ├── Capability (能力枚举)
    ├── SensingBackend (协议)
    └── CommodityBackend (后端实现)
```

### 4.2 关键执行路径

#### 路径 1: 完整感知管道
```
CommodityBackend.get_result()
├── get_features()
│   ├── collector.get_samples(n=window * sample_rate)
│   └── extractor.extract(samples)
│       ├── _trim_to_window()           # 裁剪到时间窗口
│       ├── _compute_time_domain()      # 时域统计
│       ├── _compute_frequency_domain() # FFT 频谱分析
│       └── _compute_change_points()    # CUSUM 变点检测
│
└── classifier.classify(features)
    ├── 存在判断: variance >= threshold
    ├── 运动判断: motion_energy >= threshold
    └── 置信度计算: weighted combination
```

#### 路径 2: Linux WiFi 数据采集
```
LinuxWifiCollector.start()
└── _sample_loop() (后台线程)
    ├── _read_sample()
    │   ├── _read_proc_wireless()      # /proc/net/wireless
    │   │   └── 解析: quality, signal, noise
    │   └── _read_iw_station()         # iw dev station dump
    │       └── 解析: tx_bytes, rx_bytes, retries
    │
    └── _buffer.append(WifiSample(...))
```

#### 路径 3: 工厂函数平台适配
```
create_collector(preferred="auto")
├── platform.system() == "Linux"
│   └── LinuxWifiCollector.is_available(interface)
│       ├── os.path.exists("/proc/net/wireless")
│       └── interface in proc_content
│   └── 可用 ? LinuxWifiCollector() : fallback
│
├── platform.system() == "Windows"
│   └── WindowsWifiCollector.collect_once()  # 测试
│   └── 成功 ? WindowsWifiCollector() : fallback
│
├── platform.system() == "Darwin"
│   └── MacosWifiCollector()  # 尝试创建
│   └── 成功 ? MacosWifiCollector() : fallback
│
└── fallback: SimulatedCollector(seed=42)
```

### 4.3 测试辅助函数

#### 正弦信号生成器
```python
def make_sinusoidal_rssi(freq_hz, amplitude, baseline, duration_s, sample_rate):
    """生成纯净的正弦 RSSI 信号用于测试"""
    n = int(duration_s * sample_rate)
    t = np.arange(n) / sample_rate
    return baseline + amplitude * np.sin(2 * np.pi * freq_hz * t)
```

#### 阶跃信号生成器
```python
def make_step_signal(baseline, step_value, step_at_sample, n_samples):
    """生成带阶跃变化的信号用于变点检测测试"""
    signal = np.full(n_samples, baseline)
    signal[step_at_sample:] = step_value
    return signal
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 版本要求 | 用途 |
|------|----------|------|
| `numpy` | >=1.20 | 数值计算、信号处理 |
| `scipy` | >=1.7 | FFT、统计函数 |
| `pytest` | 任意 | 测试框架 |

### 5.2 系统接口
| 接口 | 平台 | 用途 |
|------|------|------|
| `/proc/net/wireless` | Linux | 读取 RSSI、噪声、链路质量 |
| `iw dev <iface> station dump` | Linux | 读取 TX/RX 字节、重试计数 |
| `netsh wlan show interfaces` | Windows | 读取 RSSI、信号质量 |
| `mac_wifi` (Swift) | macOS | CoreWLAN 桥接工具 |

### 5.3 配置参数
```python
# 默认分类阈值
PRESENCE_VARIANCE_THRESHOLD = 0.5    # dBm²
MOTION_ENERGY_THRESHOLD = 0.1        # 频谱功率

# 默认采集参数
SAMPLE_RATE_HZ = 10.0                # 采样率
BUFFER_SECONDS = 120                 # 缓冲区时长
WINDOW_SECONDS = 30.0                # 分析窗口

# CUSUM 参数
CUSUM_THRESHOLD = 3.0                # 标准差倍数
CUSUM_DRIFT = 0.5                    # 漂移容差

# 频带定义
BREATHING_BAND = (0.1, 0.5)          # Hz (呼吸频率)
MOTION_BAND = (0.5, 3.0)             # Hz (人体运动)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前限制与风险

#### 风险 1: 频谱分辨率限制
```python
# FFT 频率分辨率 = sample_rate / n_samples
# 在 10 Hz 采样率、30 秒窗口下：
# 分辨率 = 10 / 300 = 0.033 Hz
```
**影响**: 短窗口下无法区分接近的频率（如 0.2 Hz vs 0.25 Hz）
**缓解**: 使用更长的分析窗口或现代谱估计方法（MUSIC、ESPRIT）

#### 风险 2: 采样率不稳定
```python
# 从时间戳估计采样率
dt = np.diff(timestamps)
sample_rate = 1.0 / np.mean(dt)
```
**影响**: 系统负载高时，实际采样间隔可能不均匀
**缓解**: 使用插值重采样到均匀时间网格

#### 风险 3: 静态多径干扰
**问题**: 环境中的固定反射体（墙壁、家具）会产生恒定的 RSSI 波动
**影响**: 可能导致误报（无人时检测到存在）
**缓解**: 实现背景减除或自适应阈值

#### 风险 4: 多用户场景
**问题**: 当前分类器无法区分多个同时存在的人
**影响**: 只能检测"有人/无人"，无法计数
**缓解**: 需要多接收器三角定位或更复杂的信号分离算法

### 6.2 边界情况

#### 边界 1: 极低信噪比
```python
# 当 RSSI 接近噪声底时
if rssi < -85:  # dBm
    # 信号不可靠，应标记为未知状态
```

#### 边界 2: 采样中断
```python
# 检测时间戳间隙
gaps = np.diff(timestamps) > 2.0 / sample_rate  # 超过 2 个样本间隔
if np.any(gaps):
    # 数据不连续，应分段处理
```

#### 边界 3: 硬件差异
不同 WiFi 芯片的 RSSI 校准不同，相同物理条件可能报告不同的 dBm 值

### 6.3 改进建议

#### 建议 1: 实现自适应阈值
```python
class AdaptivePresenceClassifier:
    def __init__(self):
        self._baseline_variance = None
        self._adaptation_rate = 0.01
    
    def classify(self, features):
        # 更新背景方差估计
        if self._baseline_variance is None:
            self._baseline_variance = features.variance
        else:
            self._baseline_variance = (
                (1 - self._adaptation_rate) * self._baseline_variance +
                self._adaptation_rate * features.variance
            )
        
        # 动态阈值 = 背景方差 + 固定偏移
        threshold = self._baseline_variance + 0.5
```

#### 建议 2: 添加机器学习分类器
```python
from sklearn.ensemble import RandomForestClassifier

class MLPresenceClassifier:
    """基于机器学习的分类器，需要标注数据训练"""
    def __init__(self, model_path: str):
        self._model = joblib.load(model_path)
    
    def classify(self, features: RssiFeatures) -> SensingResult:
        X = self._features_to_vector(features)
        proba = self._model.predict_proba(X)[0]
        # 返回概率最高的类别
```

#### 建议 3: 多接收器融合
```python
class MultiReceiverFusion:
    """融合多个接收器的结果提高准确性"""
    def fuse(self, results: List[SensingResult]) -> SensingResult:
        # 投票机制
        votes = Counter(r.motion_level for r in results)
        majority = votes.most_common(1)[0][0]
        
        # 平均置信度
        avg_confidence = np.mean([
            r.confidence for r in results 
            if r.motion_level == majority
        ])
        
        return SensingResult(...)
```

#### 建议 4: 添加更多频带
```python
# 当前：呼吸 (0.1-0.5 Hz) + 运动 (0.5-3 Hz)
# 建议添加：
HEARTBEAT_BAND = (0.8, 2.0)  # 心跳频率（需要更高采样率）
WALKING_BAND = (1.0, 2.0)    # 步行频率
```

#### 建议 5: 实时性能优化
```python
# 当前：每次调用都重新计算 FFT
# 优化：使用滑动窗口 FFT 或 Goertzel 算法

from scipy.signal import lfilter

def goertzel_filter(signal, target_freq, sample_rate):
    """计算特定频率的能量，比 FFT 更高效"""
    # 实现 Goertzel 算法
    ...
```

### 6.4 测试改进建议

1. **添加压力测试**: 长时间运行（24 小时）测试内存泄漏
2. **添加噪声鲁棒性测试**: 测试不同 SNR 下的分类准确性
3. **添加多线程测试**: 验证并发采集和处理的正确性
4. **添加硬件在环测试**: 使用真实 WiFi 设备进行端到端测试

---

## 7. 相关文档与资源

- **ADR-013**: Commodity Sensing 架构决策记录
- **ADR-049**: Linux WiFi Collector 可用性检查
- **被测模块**:
  - `v1/src/sensing/rssi_collector.py`
  - `v1/src/sensing/feature_extractor.py`
  - `v1/src/sensing/classifier.py`
  - `v1/src/sensing/backend.py`
- **参考论文**:
  - "WiSee: Wi-Fi Signals Enable Gesture Recognition" (WiFi 感知基础)
  - "Whole-Home Gesture Recognition Using Wireless Signals" (运动检测)
