# live_sense_monitor.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`live_sense_monitor.py` 是 WiFi-DensePose 项目的实时感知监控工具，位于 `v1/tests/integration/` 目录下。这是一个**独立的可执行脚本**，用于在 Windows 环境下演示和测试 ADR-013 商品感知管道（Commodity Sensing Pipeline）的实时工作能力。

### 1.2 核心职责
- **实时RSSI数据采集**：通过 Windows WiFi 接口收集信号强度数据
- **实时特征提取**：从RSSI时间序列中提取统计特征和频域特征
- **实时存在/运动分类**：基于规则判断环境中是否有人、是否在运动
- **可视化输出**：在终端实时显示检测结果和信号可视化

### 1.3 使用场景
- 开发调试：验证感知管道各组件的集成
- 现场演示：展示 WiFi 感知的基本能力
- 基线测试：建立 Windows 环境下的感知性能基准

---

## 2. 功能点目的

### 2.1 数据采集模块
| 功能点 | 目的 | 关键参数 |
|--------|------|----------|
| WindowsWifiCollector | 通过 netsh 命令获取 Windows WiFi RSSI | interface="Wi-Fi", sample_rate_hz=2.0 |
| 环形缓冲区 | 维护最近 120 秒的历史数据 | buffer_seconds=120 |

### 2.2 特征提取模块
| 功能点 | 目的 | 关键参数 |
|--------|------|----------|
| RssiFeatureExtractor | 提取时域和频域特征 | window_seconds=15.0 |
| 时域特征 | 均值、方差、标准差、偏度、峰度 | - |
| 频域特征 | 主导频率、呼吸带能量(0.1-0.5Hz)、运动带能量(0.5-3.0Hz) | - |
| CUSUM变点检测 | 检测RSSI的突变点 | cusum_threshold=3.0 |

### 2.3 分类模块
| 功能点 | 目的 | 关键参数 |
|--------|------|----------|
| PresenceClassifier | 基于规则判断存在状态 | presence_variance_threshold=0.3 |
| 运动级别 | 区分无人/静止/运动三种状态 | motion_energy_threshold=0.05 |
| 置信度计算 | 综合方差、频带能量、多接收器一致性 | - |

### 2.4 可视化模块
- **运动能量条**：使用 `#` 字符可视化方差大小
- **状态图标**：🧍 表示静止，🏃 表示运动
- **实时统计**：RSSI范围、样本数、变点数等

---

## 3. 具体技术实现

### 3.1 数据流架构
```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ WindowsWifi     │────▶│ RssiFeature      │────▶│ Presence        │
│ Collector       │     │ Extractor        │     │ Classifier      │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │                        │                       │
   netsh wlan              scipy FFT                  Rule-based
   show interfaces         CUSUM detect               classification
```

### 3.2 关键流程

#### 3.2.1 主循环流程
```python
def main():
    # 1. 初始化组件
    collector = WindowsWifiCollector(interface="Wi-Fi", sample_rate_hz=2.0)
    extractor = RssiFeatureExtractor(window_seconds=15.0)
    classifier = PresenceClassifier(presence_variance_threshold=0.3, ...)
    
    # 2. 启动采集
    collector.start()
    
    # 3. 主循环
    while True:
        time.sleep(0.5)
        if now - last_report < REPORT_INTERVAL:
            continue
        
        # 4. 获取样本并处理
        samples = collector.get_samples()
        features = extractor.extract(samples)
        result = classifier.classify(features)
        
        # 5. 输出结果
        print(f"[{timestamp}] RSSI: {features.mean:.1f} dBm | ...")
```

#### 3.2.2 特征提取算法
1. **时域特征计算**
   ```python
   features.mean = np.mean(rssi)
   features.variance = np.var(rssi, ddof=1)
   features.skewness = scipy_stats.skew(rssi)
   features.kurtosis = scipy_stats.kurtosis(rssi)
   ```

2. **频域特征计算**
   ```python
   # 去直流 + Hann窗
   signal = rssi - np.mean(rssi)
   windowed = signal * np.hanning(n)
   
   # FFT计算
   fft_vals = scipy_fft.rfft(windowed)
   freqs = scipy_fft.rfftfreq(n, d=1.0/sample_rate)
   psd = (np.abs(fft_vals) ** 2) / n
   
   # 带内能量
   breathing_power = sum(psd[(freqs >= 0.1) & (freqs <= 0.5)])
   motion_power = sum(psd[(freqs >= 0.5) & (freqs <= 3.0)])
   ```

3. **CUSUM变点检测**
   ```python
   s_pos = max(0, s_pos + deviation - drift)
   s_neg = max(0, s_neg - deviation - drift)
   if s_pos > threshold or s_neg > threshold:
       change_points.append(i)
   ```

#### 3.2.3 分类规则
```python
presence = variance >= presence_variance_threshold

if not presence:
    level = MotionLevel.ABSENT
elif motion_energy >= motion_energy_threshold:
    level = MotionLevel.ACTIVE
else:
    level = MotionLevel.PRESENT_STILL
```

### 3.3 关键数据结构

#### 3.3.1 WifiSample (v1/src/sensing/rssi_collector.py:34-46)
```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float          # UNIX epoch seconds
    rssi_dbm: float           # Received signal strength in dBm
    noise_dbm: float          # Noise floor in dBm
    link_quality: float       # Link quality 0-1
    tx_bytes: int             # Cumulative TX bytes
    rx_bytes: int             # Cumulative RX bytes
    retry_count: int          # Cumulative retry count
    interface: str            # WiFi interface name
```

#### 3.3.2 RssiFeatures (v1/src/sensing/feature_extractor.py:29-56)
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

#### 3.3.3 SensingResult (v1/src/sensing/classifier.py:34-45)
```python
@dataclass
class SensingResult:
    motion_level: MotionLevel    # absent/present_still/active
    confidence: float            # 0.0 to 1.0
    presence_detected: bool
    rssi_variance: float
    motion_band_energy: float
    breathing_band_energy: float
    n_change_points: int
    details: str = ""
```

### 3.4 采样率限制
Windows `netsh wlan show interfaces` 命令执行时间约 200-400ms，因此：
- 理论最大采样率：~5 Hz
- 实际推荐采样率：2 Hz（代码中设定）
- Linux 环境可达：10 Hz（通过 /proc/net/wireless）

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖
| 文件路径 | 用途 | 关键类/函数 |
|----------|------|-------------|
| `v1/src/sensing/rssi_collector.py` | RSSI数据采集 | `WindowsWifiCollector` |
| `v1/src/sensing/feature_extractor.py` | 特征提取 | `RssiFeatureExtractor`, `RssiFeatures` |
| `v1/src/sensing/classifier.py` | 存在/运动分类 | `PresenceClassifier`, `SensingResult` |

### 4.2 间接依赖
| 文件路径 | 用途 |
|----------|------|
| `v1/src/sensing/rssi_collector.py:52-81` | `RingBuffer` 线程安全环形缓冲区 |
| `v1/src/sensing/rssi_collector.py:567-626` | Windows netsh 命令解析 |

### 4.3 核心代码引用

#### 4.3.1 数据采集 (rssi_collector.py:475-626)
```python
class WindowsWifiCollector:
    def _read_sample(self) -> WifiSample:
        result = subprocess.run(
            ["netsh", "wlan", "show", "interfaces"],
            capture_output=True, text=True, timeout=5.0,
        )
        # 解析 RSSI 和 Signal 百分比
        for line in result.stdout.splitlines():
            if stripped.lower().startswith("rssi"):
                rssi = float(stripped.split(":")[1].strip())
            elif stripped.lower().startswith("signal"):
                signal_pct = float(stripped.split(":")[1].strip().rstrip("%"))
```

#### 4.3.2 特征提取 (feature_extractor.py:91-131)
```python
def extract(self, samples: List[WifiSample]) -> RssiFeatures:
    # 裁剪到窗口
    samples = self._trim_to_window(samples)
    rssi = np.array([s.rssi_dbm for s in samples], dtype=np.float64)
    
    # 计算时域特征
    self._compute_time_domain(rssi, features)
    
    # 计算频域特征
    self._compute_frequency_domain(rssi, sample_rate, features)
    
    # CUSUM变点检测
    self._compute_change_points(rssi, features)
```

#### 4.3.3 分类器 (classifier.py:95-151)
```python
def classify(self, features: RssiFeatures, ...) -> SensingResult:
    variance = features.variance
    motion_energy = features.motion_band_power
    
    # 存在判断
    presence = variance >= self._var_thresh
    
    # 运动级别判断
    if not presence:
        level = MotionLevel.ABSENT
    elif motion_energy >= self._motion_thresh:
        level = MotionLevel.ACTIVE
    else:
        level = MotionLevel.PRESENT_STILL
    
    # 置信度计算
    confidence = self._compute_confidence(...)
```

---

## 5. 依赖与外部交互

### 5.1 系统依赖
| 依赖项 | 用途 | 安装/配置 |
|--------|------|-----------|
| Windows OS | netsh 命令可用 | Windows 10+ |
| WiFi 接口 | 数据采集 | 已连接WiFi网络 |
| Python 3.8+ | 运行时环境 | - |
| numpy | 数值计算 | pip install numpy |
| scipy | FFT和统计 | pip install scipy |

### 5.2 外部命令调用
```bash
# Windows WiFi 接口信息查询
netsh wlan show interfaces
```

### 5.3 Python 包依赖
```python
# 标准库
import sys
import time

# 第三方库
import numpy as np          # 数值计算
from scipy import fft       # FFT变换
from scipy import stats     # 统计函数

# 项目内部模块
from v1.src.sensing.rssi_collector import WindowsWifiCollector
from v1.src.sensing.feature_extractor import RssiFeatureExtractor
from v1.src.sensing.classifier import PresenceClassifier
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 平台限制
- **Windows 专属**：依赖 netsh 命令，无法在 Linux/macOS 运行
- **采样率低**：netsh 延迟限制采样率至 2Hz，影响快速运动检测
- **量化误差**：netsh 返回的 RSSI 为整数值，精度有限

#### 6.1.2 环境依赖
- **需要连接WiFi**：未连接网络时无法获取有效数据
- **单接口限制**：只能监控一个WiFi接口
- **无原始CSI**：仅获取 RSSI，无法获取相位信息

#### 6.1.3 算法局限
- **阈值敏感**：presence_variance_threshold=0.3 是经验值，环境变化可能需要调整
- **无自适应**：固定阈值无法适应不同环境噪声水平
- **单接收器**：无法实现多接收器融合提高精度

### 6.2 边界条件

| 边界条件 | 行为 | 处理 |
|----------|------|------|
| 样本数 < 4 | 特征提取返回空特征 | 显示 "Buffering..." |
| WiFi 断开 | netsh 返回无效数据 | 抛出 RuntimeError |
| 高方差环境 | 可能误报存在 | 需要调整阈值 |
| 长时间运行 | 内存使用稳定（环形缓冲区） | 自动覆盖旧数据 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **自适应阈值**：根据环境噪声动态调整 presence_variance_threshold
   ```python
   # 建议：使用前30秒数据估计基线噪声
   baseline_noise = np.median(rolling_variance)
   adaptive_threshold = baseline_noise * 2.0
   ```

2. **多平台支持**：集成 LinuxWifiCollector 和 MacosWifiCollector
   ```python
   from v1.src.sensing.rssi_collector import create_collector
   collector = create_collector(preferred="auto")
   ```

3. **配置化参数**：通过命令行参数或配置文件调整阈值
   ```bash
   python live_sense_monitor.py --variance-threshold 0.5 --window-seconds 20
   ```

#### 6.3.2 中期改进
1. **多接收器融合**：支持多个WiFi接口或ESP32节点数据融合
2. **机器学习分类器**：用训练好的模型替代规则分类
3. **数据持久化**：将检测结果写入数据库或文件

#### 6.3.3 长期改进
1. **原始CSI支持**：集成 ESP32 CSI 数据实现更精确感知
2. **实时可视化**：Web 界面展示历史趋势和实时热力图
3. **边缘部署**：优化为可在边缘设备（如 Raspberry Pi）运行

### 6.4 测试建议

| 测试场景 | 预期结果 | 验证方法 |
|----------|----------|----------|
| 空房间 | ABSENT 状态 | 观察输出 |
| 静坐人员 | PRESENT_STILL | 观察输出 |
| 走动人员 | ACTIVE | 观察输出 |
| 快速挥手 | 检测到变点 | 检查 n_change_points |
| WiFi断开 | 优雅错误处理 | 捕获异常 |

---

## 7. 相关文档与资源

- **ADR-013**: Commodity Sensing Pipeline 架构决策记录
- **ADR-049**: WiFi Collector Factory 模式
- `docs/hardware-setup.md`: 硬件配置指南
- `v1/src/sensing/rssi_collector.py`: 数据采集实现
- `v1/src/sensing/feature_extractor.py`: 特征提取实现
- `v1/src/sensing/classifier.py`: 分类器实现
