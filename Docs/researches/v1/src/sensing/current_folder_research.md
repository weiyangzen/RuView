# v1/src/sensing 深度研究文档

> **研究范围**: `v1/src/sensing/` 目录及其直接依赖、调用方、测试
> **研究执行器**: kimi (k2p5)
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`sensing` 模块是 **WiFi-DensePose** 项目的**商品级WiFi感知子系统**（Commodity WiFi Sensing），实现基于RSSI（接收信号强度指示）的 presence（存在检测）和 motion（运动检测）功能。该模块是ADR-013架构决策的实现载体。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **数据采集** | 从多平台WiFi接口采集RSSI时间序列数据 |
| **特征提取** | 从RSSI信号中提取时域和频域特征 |
| ** presence/motion 分类** | 基于规则判断环境中是否有人、是否运动 |
| **跨平台支持** | 支持Linux、Windows、macOS三平台 |
| **WebSocket实时推送** | 向UI实时推送感知结果 |

### 1.3 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│                    应用层 (API/UI)                          │
│         ws_server.py → WebSocket广播给前端                   │
├─────────────────────────────────────────────────────────────┤
│                    感知后端 (Backend)                        │
│    backend.py: CommodityBackend (Pipeline编排)              │
├─────────────────────────────────────────────────────────────┤
│                    核心算法层                                │
│    classifier.py      → Presence/Motion分类                 │
│    feature_extractor.py → 时域/频域特征提取                  │
├─────────────────────────────────────────────────────────────┤
│                    数据采集层                                │
│    rssi_collector.py  → Linux/Windows/macOS/Simulated       │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能点 | 目的 | 关键类/函数 |
|--------|------|-------------|
| **多平台RSSI采集** | 从系统原生WiFi接口读取信号强度 | `LinuxWifiCollector`, `WindowsWifiCollector`, `MacosWifiCollector` |
| **模拟数据生成** | 测试/开发环境使用确定性信号 | `SimulatedCollector` |
| **时域特征提取** | 统计量描述信号波动 | `RssiFeatureExtractor._compute_time_domain` |
| **频域特征提取** | 识别呼吸带(0.1-0.5Hz)和运动带(0.5-3Hz) | `RssiFeatureExtractor._compute_frequency_domain` |
| **变点检测** | 检测信号突变（人进入/离开） | `cusum_detect` |
| **Presence分类** | 判断是否有人存在 | `PresenceClassifier.classify` |
| **Motion分类** | 判断运动状态（静止/活动） | `PresenceClassifier.classify` |
| **置信度计算** | 量化分类结果可靠性 | `PresenceClassifier._compute_confidence` |
| **WebSocket服务** | 实时数据推送到前端 | `SensingWebSocketServer` |
| **ESP32 CSI支持** | 接收硬件CSI数据流 | `Esp32UdpCollector` |

### 2.2 感知能力分级

```python
class Capability(Enum):
    PRESENCE = auto()      # ✅ CommodityBackend支持
    MOTION = auto()        # ✅ CommodityBackend支持  
    RESPIRATION = auto()   # ❌ 需要CSI硬件
    LOCATION = auto()      # ❌ 需要CSI硬件
    POSE = auto()          # ❌ 需要DensePose完整流程
```

---

## 3. 具体技术实现

### 3.1 数据模型

#### 3.1.1 WifiSample (原始样本)
```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float          # UNIX epoch秒
    rssi_dbm: float           # 信号强度 (dBm)
    noise_dbm: float          # 噪声基底 (dBm)
    link_quality: float       # 链路质量 0-1
    tx_bytes: int             # 累积发送字节
    rx_bytes: int             # 累积接收字节
    retry_count: int          # 重试计数
    interface: str            # 接口名
```

#### 3.1.2 RssiFeatures (特征向量)
```python
@dataclass
class RssiFeatures:
    # 时域特征
    mean: float = 0.0
    variance: float = 0.0
    std: float = 0.0
    skewness: float = 0.0      # 偏度
    kurtosis: float = 0.0      # 峰度
    range: float = 0.0
    iqr: float = 0.0           # 四分位距
    
    # 频域特征
    dominant_freq_hz: float = 0.0
    breathing_band_power: float = 0.0   # 0.1-0.5 Hz (呼吸频率)
    motion_band_power: float = 0.0      # 0.5-3.0 Hz (运动频率)
    total_spectral_power: float = 0.0
    
    # 变点检测
    change_points: List[int] = field(default_factory=list)
    n_change_points: int = 0
```

#### 3.1.3 SensingResult (分类结果)
```python
@dataclass
class SensingResult:
    motion_level: MotionLevel           # ABSENT/PRESENT_STILL/ACTIVE
    confidence: float                   # 0.0-1.0
    presence_detected: bool
    rssi_variance: float
    motion_band_energy: float
    breathing_band_energy: float
    n_change_points: int
    details: str = ""                   # 人类可读详情
```

### 3.2 关键流程

#### 3.2.1 数据采集流程

**Linux平台** (`LinuxWifiCollector`):
```
1. 读取 /proc/net/wireless → RSSI, noise, link quality
2. 执行 iw dev <iface> station dump → TX/RX bytes, retries
3. 组合为 WifiSample
4. 写入 RingBuffer (线程安全)
```

**Windows平台** (`WindowsWifiCollector`):
```
1. 执行 netsh wlan show interfaces
2. 解析 RSSI行 (Win10+) 或 Signal百分比
3. 信号百分比映射: 100% ≈ -30dBm, 0% ≈ -90dBm
4. 合成 WifiSample (TX/RX为模拟计数)
```

**macOS平台** (`MacosWifiCollector`):
```
1. 编译 mac_wifi.swift → mac_wifi 二进制
2. 启动子进程，通过CoreWLAN读取
3. 解析JSON输出行
4. 转换为 WifiSample
```

#### 3.2.2 特征提取流程

```python
def extract(samples: List[WifiSample]) -> RssiFeatures:
    # 1. 窗口裁剪 (保留最近 window_seconds 秒)
    samples = _trim_to_window(samples)
    
    # 2. 时域特征计算
    _compute_time_domain(rssi_array, features)
    #    - mean, variance, std, skewness, kurtosis, range, iqr
    
    # 3. 频域特征计算
    _compute_frequency_domain(rssi_array, sample_rate, features)
    #    - 去直流 → Hann窗 → FFT → 频段功率积分
    
    # 4. CUSUM变点检测
    _compute_change_points(rssi_array, features)
    
    return features
```

**频域处理细节**:
- 去直流: `signal = rssi - np.mean(rssi)`
- 加窗: `np.hanning(n)` 减少频谱泄漏
- FFT: `scipy.fft.rfft`
- 功率谱密度: `psd = (np.abs(fft_vals) ** 2) / n`
- 频段功率: `_band_power(freqs, psd, low_hz, high_hz)`

#### 3.2.3 分类决策流程

```python
def classify(features: RssiFeatures) -> SensingResult:
    # 1. Presence判断
    presence = variance >= presence_variance_threshold (默认0.5)
    
    # 2. Motion Level判断
    if not presence:
        level = MotionLevel.ABSENT
    elif motion_band_power >= motion_energy_threshold (默认0.1):
        level = MotionLevel.ACTIVE
    else:
        level = MotionLevel.PRESENT_STILL
    
    # 3. 置信度计算 (加权组合)
    confidence = 0.6 * base + 0.2 * spectral + 0.2 * agreement
    #    - base: 方差与阈值比值
    #    - spectral: 对应频段能量
    #    - agreement: 多接收器一致性
    
    return SensingResult(...)
```

#### 3.2.4 CUSUM变点检测算法

```python
def cusum_detect(signal, target, threshold, drift) -> List[int]:
    """
    累积和变点检测 - 检测信号均值突变
    
    原理:
    - 计算与目标值的偏差
    - 累积正向/负向偏差
    - 超过阈值时触发变点
    """
    s_pos = 0.0  # 正向累积
    s_neg = 0.0  # 负向累积
    
    for i in range(n):
        deviation = signal[i] - target
        s_pos = max(0.0, s_pos + deviation - drift)
        s_neg = max(0.0, s_neg - deviation - drift)
        
        if s_pos > threshold or s_neg > threshold:
            change_points.append(i)
            s_pos = s_neg = 0.0  # 重置
    
    return change_points
```

### 3.3 协议与格式

#### 3.3.1 ADR-018 ESP32二进制帧格式

```c
// 20字节头部 + I/Q数据
struct ADR018Frame {
    uint32_t magic;          // 0xC5110001 (LE)
    uint8_t  node_id;        // 节点ID
    uint8_t  n_antennas;     // 天线数
    uint16_t n_subcarriers;  // 子载波数 (LE)
    uint32_t freq_mhz;       // 频率MHz (LE)
    uint32_t sequence;       // 序列号
    int8_t   rssi;           // RSSI (dBm)
    int8_t   noise;          // 噪声基底 (dBm)
    uint8_t  reserved[2];    // 保留
    // 后跟 n_antennas * n_subcarriers * 2 字节 I/Q数据
};
```

#### 3.3.2 WebSocket消息格式

```json
{
    "type": "sensing_update",
    "timestamp": 1712300000.123,
    "source": "esp32|linux_wifi|windows_wifi|macos_wifi|simulated",
    "nodes": [{
        "node_id": 1,
        "rssi_dbm": -50.0,
        "position": [2.0, 0.0, 1.5],
        "amplitude": [...],
        "subcarrier_count": 56
    }],
    "features": {
        "mean_rssi": -50.0,
        "variance": 2.5,
        "motion_band_power": 0.3,
        "breathing_band_power": 0.1,
        "dominant_freq_hz": 0.3,
        "change_points": 2
    },
    "classification": {
        "motion_level": "present_still|active|absent",
        "presence": true,
        "confidence": 0.85
    },
    "signal_field": {
        "grid_size": [20, 1, 20],
        "values": [...]
    }
}
```

### 3.4 关键数据结构

#### 3.4.1 RingBuffer (线程安全环形缓冲区)

```python
class RingBuffer:
    def __init__(self, max_size: int):
        self._buf: Deque[WifiSample] = deque(maxlen=max_size)
        self._lock = threading.Lock()
    
    def append(self, sample: WifiSample) -> None:
        with self._lock:
            self._buf.append(sample)
    
    def get_last_n(self, n: int) -> List[WifiSample]:
        with self._lock:
            return list(self._buf)[-n:]
```

容量计算: `max_size = sample_rate_hz * buffer_seconds` (默认120秒)

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件 | 行数 | 职责 | 关键类/函数 |
|------|------|------|-------------|
| `__init__.py` | 58 | 模块导出 | `__all__` 定义公共API |
| `rssi_collector.py` | 843 | 数据采集 | `LinuxWifiCollector`, `WindowsWifiCollector`, `MacosWifiCollector`, `SimulatedCollector`, `RingBuffer`, `create_collector` |
| `feature_extractor.py` | 331 | 特征提取 | `RssiFeatureExtractor`, `RssiFeatures`, `cusum_detect`, `_band_power` |
| `classifier.py` | 201 | 分类决策 | `PresenceClassifier`, `SensingResult`, `MotionLevel` |
| `backend.py` | 165 | 后端编排 | `CommodityBackend`, `SensingBackend`, `Capability` |
| `ws_server.py` | 519 | WebSocket服务 | `SensingWebSocketServer`, `Esp32UdpCollector`, `generate_signal_field` |
| `mac_wifi.swift` | 34 | macOS辅助程序 | CoreWLAN桥接 |

### 4.2 核心调用链

#### 4.2.1 标准Pipeline调用链

```
CommodityBackend.get_result()
    ├── collector.get_samples(n)      [rssi_collector.py:161-172]
    ├── extractor.extract(samples)    [feature_extractor.py:91-131]
    │     ├── _trim_to_window()       [line 165-172]
    │     ├── _compute_time_domain()  [line 176-192]
    │     ├── _compute_frequency_domain() [line 196-242]
    │     └── _compute_change_points()    [line 246-270]
    └── classifier.classify(features) [classifier.py:95-151]
          └── _compute_confidence()   [line 153-201]
```

#### 4.2.2 WebSocket服务器调用链

```
SensingWebSocketServer.run()
    ├── _create_collector()           [ws_server.py:318-344]
    │     ├── probe_esp32_udp()       [line 214-229]
    │     └── create_collector()      [rssi_collector.py:770-843]
    ├── collector.start()             [rssi_collector.py:137-151]
    └── _tick_loop()                  [ws_server.py:426-456]
          ├── collector.get_samples() 
          ├── extractor.extract()
          ├── classifier.classify()
          └── _broadcast(message)
```

#### 4.2.3 数据采集调用链 (Linux)

```
LinuxWifiCollector.start()
    └── _sample_loop()                [rssi_collector.py:230-242]
          ├── _read_sample()          [line 244-257]
          │     ├── _read_proc_wireless() [line 259-280]
          │     └── _read_iw_station()    [line 282-299]
          └── _buffer.append(sample)
```

### 4.3 配置参数默认值

```python
# RssiFeatureExtractor
window_seconds: float = 30.0
cusum_threshold: float = 3.0    # 标准差倍数
cusum_drift: float = 0.5        # 标准差倍数

# PresenceClassifier  
presence_variance_threshold: float = 0.5  # dBm^2
motion_energy_threshold: float = 0.1
max_receivers: int = 1

# LinuxWifiCollector
sample_rate_hz: float = 10.0
buffer_seconds: int = 120

# WindowsWifiCollector (netsh慢，限制采样率)
sample_rate_hz: float = 2.0

# WebSocket Server
TICK_INTERVAL = 0.5  # 秒
ESP32_UDP_PORT = 5005
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
sensing/
    ├── __init__.py (导出)
    ├── backend.py
    │     └── 依赖: classifier, feature_extractor, rssi_collector
    ├── classifier.py
    │     └── 依赖: feature_extractor.RssiFeatures
    ├── feature_extractor.py
    │     └── 依赖: rssi_collector.WifiSample, numpy, scipy
    ├── rssi_collector.py
    │     └── 依赖: numpy (SimulatedCollector), threading, subprocess
    └── ws_server.py
          └── 依赖: 所有sensing模块, websockets (可选)
```

### 5.2 外部依赖

| 依赖包 | 用途 | 文件 |
|--------|------|------|
| `numpy` | 数值计算、FFT | feature_extractor.py, rssi_collector.py |
| `scipy` | FFT、统计函数 | feature_extractor.py |
| `websockets` | WebSocket服务器 (可选) | ws_server.py |

### 5.3 调用方分析

#### 5.3.1 直接调用方

| 调用方 | 用途 | 调用方式 |
|--------|------|----------|
| `v1/tests/unit/test_sensing.py` | 单元测试 | 直接导入所有类 |
| `v1/tests/integration/test_windows_live_sensing.py` | Windows集成测试 | 导入WindowsWifiCollector等 |
| `v1/tests/integration/live_sense_monitor.py` | 实时监控工具 | 直接组装Pipeline |
| `v1/src/sensing/ws_server.py` | WebSocket服务 | 自包含，可被独立运行 |

#### 5.3.2 与CSI模块的关系

```
┌─────────────────┐         ┌─────────────────┐
│  CSI Pipeline   │         │ Sensing Module  │
│  (高精度感知)    │         │ (商品级感知)     │
├─────────────────┤         ├─────────────────┤
│ csi_extractor.py│◄───────►│ ws_server.py    │
│ (ESP32Binary    │ 共享    │ (Esp32UdpCollector)
│  Parser)        │ ADR-018 │                 │
└─────────────────┘ 格式    └─────────────────┘
```

`Esp32UdpCollector` 与 `ESP32BinaryParser` 共享ADR-018二进制帧格式，但用途不同：
- CSI Pipeline: 解析完整I/Q数据用于DensePose
- Sensing Module: 提取RSSI用于presence/motion检测

### 5.4 系统交互

#### 5.4.1 Linux系统交互

| 资源 | 路径/命令 | 用途 |
|------|-----------|------|
| procfs | `/proc/net/wireless` | 读取RSSI、噪声、链路质量 |
| 命令 | `iw dev <iface> station dump` | 读取TX/RX字节、重试计数 |

#### 5.4.2 Windows系统交互

| 资源 | 命令 | 用途 |
|------|------|------|
| netsh | `netsh wlan show interfaces` | 读取RSSI、信号质量 |

#### 5.4.3 macOS系统交互

| 资源 | 路径 | 用途 |
|------|------|------|
| Swift源码 | `mac_wifi.swift` | CoreWLAN桥接程序 |
| 编译输出 | `mac_wifi` (二进制) | 运行时动态编译 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 平台依赖风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| `/proc/net/wireless` 不存在 | Linux采集失败 | `is_available()`检查，自动降级到SimulatedCollector |
| `iw` 命令未安装 | TX/RX字节缺失 | 优雅降级，返回0值 |
| `netsh` 不存在 | Windows采集失败 | 异常捕获，自动降级 |
| `swiftc` 不存在 | macOS编译失败 | 启动时检查，提供明确错误信息 |

#### 6.1.2 性能风险

| 风险 | 场景 | 现状 |
|------|------|------|
| Windows采样率限制 | netsh执行慢 (~200-400ms) | 强制限制2Hz |
| FFT计算开销 | 长窗口大数据量 | 使用scipy优化实现 |
| 线程安全 | 多线程访问RingBuffer | 已加锁保护 |

#### 6.1.3 精度风险

| 风险 | 说明 |
|------|------|
| RSSI量化误差 | Windows netsh可能返回离散值 |
| 单接收器局限 | 无法区分多目标、无法定位 |
| 环境依赖 | 阈值需根据环境调优 |

### 6.2 边界条件

#### 6.2.1 输入边界

```python
# 最少样本数
MIN_SAMPLES = 4  # 少于4个样本返回空特征

# RSSI有效范围
-100 <= rssi_dbm <= 0

# 采样率限制
Linux: <= 10 Hz (默认)
Windows: <= 2 Hz (netsh限制)
macOS: <= 10 Hz
```

#### 6.2.2 配置边界

```python
# 窗口大小
window_seconds >= 0  # 实际有效需满足 window * rate >= 4

# 阈值范围
presence_variance_threshold > 0
motion_energy_threshold > 0

# 置信度范围
0.0 <= confidence <= 1.0  # 内部裁剪保证
```

### 6.3 改进建议

#### 6.3.1 短期改进 (高优先级)

1. **动态阈值自适应**
   - 当前: 固定阈值 (variance=0.5, motion=0.1)
   - 建议: 基于环境基线自动校准
   - 实现: 增加校准模式，收集10分钟基线统计

2. **多接收器融合**
   - 当前: 代码预留 `other_receiver_results` 参数但未充分利用
   - 建议: 实现多节点共识算法
   - 实现: 加权投票或置信度融合

3. **Windows采样优化**
   - 当前: 2Hz限制导致延迟高
   - 建议: 探索WMI或Native Wifi API替代netsh

#### 6.3.2 中期改进

4. **机器学习分类器**
   - 当前: 基于规则的阈值判断
   - 建议: 训练轻量级ML模型 (如Isolation Forest或小型NN)
   - 优势: 更好的泛化能力，减少误报

5. **CSI与RSSI融合**
   - 当前: 两个独立路径
   - 建议: 当CSI可用时，结合幅度方差增强presence检测

6. **配置热更新**
   - 当前: 阈值在初始化时固定
   - 建议: 支持运行时通过API调整阈值

#### 6.3.3 长期改进

7. **多目标检测**
   - 当前: 只能判断"是否有人"
   - 建议: 利用多天线CSI进行人数估计

8. **设备指纹**
   - 建议: 识别特定人员（基于运动模式）

9. **边缘部署优化**
   - 建议: 量化模型、降低计算精度以适配ESP32等资源受限设备

### 6.4 测试覆盖建议

| 测试类型 | 当前状态 | 建议补充 |
|----------|----------|----------|
| 单元测试 | ✅ 完整 (807行) | 增加异常路径测试 |
| 集成测试 | ⚠️ Windows only | 增加Linux/macOS集成测试 |
| 性能测试 | ❌ 缺失 | 增加长时间稳定性测试 |
| 端到端测试 | ⚠️ 部分 | 增加WebSocket端到端测试 |

---

## 7. 附录

### 7.1 快速参考

启动WebSocket服务器:
```bash
pip install websockets
python -m v1.src.sensing.ws_server
```

运行单元测试:
```bash
pytest v1/tests/unit/test_sensing.py -v
```

Windows实时测试:
```bash
pytest v1/tests/integration/test_windows_live_sensing.py -v -s
```

### 7.2 相关ADR

- **ADR-013**: Commodity WiFi Sensing (本模块架构决策)
- **ADR-018**: ESP32 Binary Frame Format (共享CSI格式)
- **ADR-049**: WiFi Collector Auto-Detection (自动平台检测)

### 7.3 文件哈希 (用于验证)

```
研究基于以下文件版本:
- __init__.py: 58 lines
- rssi_collector.py: 843 lines
- feature_extractor.py: 331 lines
- classifier.py: 201 lines
- backend.py: 165 lines
- ws_server.py: 519 lines
- mac_wifi.swift: 34 lines
```
