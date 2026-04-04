# v1/src/sensing 深度研究文档

> **研究范围**: `/home/sansha/Github/RuView/v1/src/sensing/`  
> **研究目标**: 商品WiFi RSSI感知模块 (ADR-013)  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`sensing` 模块是 WiFi-DensePose 项目的**商品WiFi感知子系统**，实现基于标准WiFi硬件的RSSI（接收信号强度指示）人体存在检测与运动分类。该模块是 ADR-013 架构决策记录的具体实现，旨在无需专用CSI硬件的情况下提供基础感知能力。

### 1.2 核心职责

| 职责 | 描述 |
|------|------|
| **数据采集** | 从Linux/Windows/macOS平台的WiFi接口采集RSSI数据 |
| **特征提取** | 从RSSI时间序列提取时域统计特征和频域谱特征 |
| **存在检测** | 基于方差阈值检测是否有人存在 |
| **运动分类** | 将运动状态分类为：缺席(ABSENT)/静止(PRESENT_STILL)/活跃(ACTIVE) |
| **WebSocket服务** | 提供实时感知数据流服务给前端UI |
| **ESP32 CSI支持** | 通过UDP接收ESP32的CSI数据并解析(ADR-018) |

### 1.3 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│                    WebSocket Server (ws_server.py)           │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────┐   │
│  │ ESP32 UDP   │    │ Platform     │    │ Simulated    │   │
│  │ Collector   │    │ Collectors   │    │ Collector    │   │
│  └──────┬──────┘    └──────┬───────┘    └──────┬───────┘   │
└─────────┼──────────────────┼───────────────────┼───────────┘
          │                  │                   │
          └──────────────────┴───────────────────┘
                             │
                    ┌────────▼────────┐
                    │  RingBuffer     │  ← 线程安全环形缓冲区
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ FeatureExtractor│  ← 时域/频域特征提取
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   Classifier    │  ← 存在/运动分类
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ SensingResult   │  ← 感知结果输出
                    └─────────────────┘
```

---

## 2. 功能点目的

### 2.1 数据采集层 (rssi_collector.py)

#### 2.1.1 LinuxWifiCollector
- **目的**: 在Linux系统上通过 `/proc/net/wireless` 和 `iw` 命令采集真实RSSI数据
- **数据源**:
  - `/proc/net/wireless`: RSSI、噪声、链路质量
  - `iw dev <iface> station dump`: TX/RX字节数、重试计数
- **采样率**: 可配置，默认10Hz
- **平台限制**: 需要Linux无线子系统，在Docker/WSL/无头服务器上可能不可用

#### 2.1.2 WindowsWifiCollector
- **目的**: 在Windows系统上通过 `netsh wlan show interfaces` 采集RSSI
- **数据源**: netsh命令输出（RSSI dBm、信号质量百分比）
- **采样率限制**: 默认2Hz（netsh命令执行慢，约200-400ms/次）
- **特点**: 噪声底通过估算获得，TX/RX字节为合成计数器

#### 2.1.3 MacosWifiCollector
- **目的**: 在macOS上通过CoreWLAN框架采集RSSI
- **实现方式**: 调用Swift编译的辅助程序 `mac_wifi.swift`
- **数据源**: CoreWLAN的 `CWWiFiClient.shared().interface()`
- **输出格式**: JSON行，包含timestamp、rssi、noise、tx_rate

#### 2.1.4 SimulatedCollector
- **目的**: 用于测试和开发的确定性模拟数据生成器
- **信号组成**:
  - 基线RSSI（默认-50 dBm）
  - 可选正弦分量（频率/幅度可配置，默认0.3Hz呼吸频率）
  - 可选阶跃变化（用于变点检测测试）
  - 确定性高斯噪声（种子化PRNG）

#### 2.1.5 create_collector 工厂函数 (ADR-049)
- **目的**: 自动检测平台并创建最合适的采集器
- **优先级**: ESP32 UDP > Linux > Windows > macOS > Simulated
- **特性**: 永不抛出异常，总是返回可用的采集器

### 2.2 特征提取层 (feature_extractor.py)

#### 2.2.1 时域特征
| 特征 | 计算方法 | 用途 |
|------|----------|------|
| mean | `np.mean(rssi)` | 平均信号强度 |
| variance | `np.var(rssi, ddof=1)` | **存在检测核心指标** |
| std | `np.std(rssi, ddof=1)` | 信号波动程度 |
| skewness | `scipy.stats.skew` | 分布偏态 |
| kurtosis | `scipy.stats.kurtosis` | 分布峰态 |
| range | `np.ptp(rssi)` | 峰峰值 |
| iqr | `np.percentile([75,25])` | 四分位距 |

#### 2.2.2 频域特征
| 特征 | 计算方法 | 用途 |
|------|----------|------|
| dominant_freq_hz | FFT峰值频率 | 主要运动频率 |
| breathing_band_power | 0.1-0.5Hz带功率 | 呼吸检测 |
| motion_band_power | 0.5-3.0Hz带功率 | **运动检测核心指标** |
| total_spectral_power | 全频谱功率 | 信号总能量 |

**FFT处理流程**:
1. 去直流（减去均值）
2. 应用Hann窗减少频谱泄漏
3. 计算实数FFT (`scipy.fft.rfft`)
4. 计算功率谱密度 (PSD)
5. 提取指定频带功率

#### 2.2.3 变点检测 (CUSUM)
- **算法**: CUSUM (Cumulative Sum) 累积和变点检测
- **用途**: 检测RSSI信号的突然变化（如人进入/离开房间）
- **参数**:
  - `cusum_threshold`: 检测阈值（标准差倍数，默认3.0）
  - `cusum_drift`: 漂移允许量（标准差倍数，默认0.5）
- **实现**: 同时检测正向和负向偏移

### 2.3 分类层 (classifier.py)

#### 2.3.1 分类规则

```python
if variance < presence_variance_threshold:
    level = ABSENT                    # 无人
elif motion_band_power >= motion_energy_threshold:
    level = ACTIVE                    # 有人且运动
else:
    level = PRESENT_STILL             # 有人但静止
```

#### 2.3.2 置信度计算
置信度由三部分加权组成（总和[0,1]）：

| 成分 | 权重 | 计算方式 |
|------|------|----------|
| Base | 60% | 方差与阈值的比值 |
| Spectral | 20% | 相关频带能量与阈值比值 |
| Agreement | 20% | 多接收器结果一致性 |

#### 2.3.3 阈值配置
- `presence_variance_threshold`: 0.5 dBm²（存在检测阈值）
- `motion_energy_threshold`: 0.1（运动能量阈值）

### 2.4 后端接口层 (backend.py)

#### 2.4.1 Capability 枚举
定义了5级感知能力：
- `PRESENCE`: 存在检测（商品WiFi支持）
- `MOTION`: 运动分类（商品WiFi支持）
- `RESPIRATION`: 呼吸检测（需要CSI硬件）
- `LOCATION`: 定位（需要CSI硬件）
- `POSE`: 姿态估计（需要CSI硬件+DensePose）

#### 2.4.2 CommodityBackend
- 将采集器、提取器、分类器组合成完整管道
- 支持的能力: `{PRESENCE, MOTION}`
- 提供 `get_result()` 一站式获取分类结果

### 2.5 WebSocket服务层 (ws_server.py)

#### 2.5.1 功能
- 提供 `ws://localhost:8765` WebSocket端点
- 每500ms广播一次感知更新
- 支持信号场可视化数据生成

#### 2.5.2 数据源优先级
1. ESP32 UDP端口5005（ADR-018二进制帧）
2. Windows WiFi（netsh）
3. Linux WiFi（/proc/net/wireless）
4. 模拟采集器（回退）

#### 2.5.3 ESP32 UDP采集器
- **协议**: ADR-018二进制格式
- **头部结构**: magic(4) + node_id(1) + n_ant(1) + n_sc(2) + freq(4) + seq(4) + rssi(1) + noise(1) + reserved(2) = 20字节
- **Magic**: 0xC5110001
- **I/Q数据**: 头部后紧跟n_ant*n_sc个I/Q对（每个1字节有符号）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 WifiSample (rssi_collector.py:34)
```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float          # UNIX epoch秒
    rssi_dbm: float           # 接收信号强度 (dBm)
    noise_dbm: float          # 噪声底 (dBm)
    link_quality: float       # 链路质量 0-1
    tx_bytes: int             # 累积发送字节
    rx_bytes: int             # 累积接收字节
    retry_count: int          # 累积重试计数
    interface: str            # WiFi接口名
```

#### 3.1.2 RssiFeatures (feature_extractor.py:29)
```python
@dataclass
class RssiFeatures:
    # 时域
    mean: float = 0.0
    variance: float = 0.0
    std: float = 0.0
    skewness: float = 0.0
    kurtosis: float = 0.0
    range: float = 0.0
    iqr: float = 0.0
    
    # 频域
    dominant_freq_hz: float = 0.0
    breathing_band_power: float = 0.0   # 0.1-0.5 Hz
    motion_band_power: float = 0.0      # 0.5-3.0 Hz
    total_spectral_power: float = 0.0
    
    # 变点
    change_points: List[int] = field(default_factory=list)
    n_change_points: int = 0
    
    # 元数据
    n_samples: int = 0
    duration_seconds: float = 0.0
    sample_rate_hz: float = 0.0
```

#### 3.1.3 SensingResult (classifier.py:34)
```python
@dataclass
class SensingResult:
    motion_level: MotionLevel         # ABSENT/PRESENT_STILL/ACTIVE
    confidence: float                 # 0.0-1.0
    presence_detected: bool
    rssi_variance: float
    motion_band_energy: float
    breathing_band_energy: float
    n_change_points: int
    details: str = ""                 # 人类可读详情
```

### 3.2 关键流程

#### 3.2.1 数据采集流程
```
start() → _sample_loop() → _read_sample() → _buffer.append()
                              ↓
                    ┌─────────┴─────────┐
                    ↓                   ↓
            _read_proc_wireless()  _read_iw_station()
            (/proc/net/wireless)   (iw dev station dump)
```

#### 3.2.2 特征提取流程
```
extract(samples) → _trim_to_window() → 
    ├─ _compute_time_domain(rssi, features)
    ├─ _compute_frequency_domain(rssi, sample_rate, features)
    └─ _compute_change_points(rssi, features)
```

#### 3.2.3 分类流程
```
classify(features) → 
    ├─ presence = variance >= threshold
    ├─ level = ABSENT/ACTIVE/PRESENT_STILL
    └─ _compute_confidence(...) → weighted(base, spectral, agreement)
```

#### 3.2.4 完整管道流程
```
CommodityBackend.get_result() →
    ├─ get_features() → collector.get_samples() → extractor.extract()
    └─ classifier.classify(features) → SensingResult
```

### 3.3 线程安全机制

#### 3.3.1 RingBuffer (rssi_collector.py:52)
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
            return list(self._buf)
```

所有采集器使用守护线程 (`daemon=True`) 运行采样循环，确保主程序退出时自动终止。

### 3.4 协议与命令

#### 3.4.1 Linux /proc/net/wireless 格式
```
Inter-| sta-|   Quality        |   Discarded packets
 face | tus | link level noise | nwid crypt frag retry misc
 wlan0:  0000  60.  -50.  -95.        0      0      0      0      0
```
解析逻辑: 按空格分割，parts[2]=quality, parts[3]=signal, parts[4]=noise

#### 3.4.2 Windows netsh wlan show interfaces 格式
```
    Name                   : Wi-Fi
    State                  : connected
    RSSI                   : -55
    Signal                 : 85%
```
解析逻辑: 查找"RSSI"和"Signal"开头的行

#### 3.4.3 ESP32 ADR-018 二进制帧格式
```
+--------+--------+--------+--------+--------+--------+--------+--------+
| Magic (4B)      | node_id| n_ant  | n_sc (2B)     | freq_mhz (4B)   |
+--------+--------+--------+--------+--------+--------+--------+--------+
| sequence (4B)   | rssi   | noise  | reserved (2B) | I/Q data...     |
+--------+--------+--------+--------+--------+--------+--------+--------+

Magic: 0xC5110001 (小端)
Header size: 20 bytes
I/Q data: n_ant * n_sc 对，每对2字节有符号整数
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `__init__.py` | 58 | 模块导出，ADR-013说明文档 |
| `rssi_collector.py` | 843 | 多平台RSSI采集器实现 |
| `feature_extractor.py` | 331 | 特征提取与CUSUM变点检测 |
| `classifier.py` | 201 | 存在/运动分类器 |
| `backend.py` | 165 | 后端接口与CommodityBackend |
| `ws_server.py` | 519 | WebSocket服务器与ESP32 UDP采集 |
| `mac_wifi.swift` | 34 | macOS CoreWLAN辅助程序 |

### 4.2 核心类继承关系

```
WifiCollector (Protocol)
    ├── LinuxWifiCollector
    ├── WindowsWifiCollector
    ├── MacosWifiCollector
    └── SimulatedCollector

SensingBackend (Protocol)
    └── CommodityBackend
```

### 4.3 关键函数路径

#### 数据采集
- `LinuxWifiCollector._read_proc_wireless()` (rssi_collector.py:259)
- `LinuxWifiCollector._read_iw_station()` (rssi_collector.py:282)
- `WindowsWifiCollector._read_sample()` (rssi_collector.py:581)
- `MacosWifiCollector._sample_loop()` (rssi_collector.py:709)
- `Esp32UdpCollector._parse_and_store()` (ws_server.py:146)

#### 特征提取
- `RssiFeatureExtractor._compute_time_domain()` (feature_extractor.py:176)
- `RssiFeatureExtractor._compute_frequency_domain()` (feature_extractor.py:196)
- `RssiFeatureExtractor._compute_change_points()` (feature_extractor.py:246)
- `cusum_detect()` (feature_extractor.py:288)
- `_band_power()` (feature_extractor.py:277)

#### 分类
- `PresenceClassifier.classify()` (classifier.py:95)
- `PresenceClassifier._compute_confidence()` (classifier.py:153)

### 4.4 配置常量

```python
# ws_server.py
HOST = "localhost"
PORT = 8765
TICK_INTERVAL = 0.5          # 广播间隔
SIGNAL_FIELD_GRID = 20       # 信号场网格大小
ESP32_UDP_PORT = 5005        # ESP32数据端口

# feature_extractor.py (默认值)
window_seconds = 30.0
cusum_threshold = 3.0
cusum_drift = 0.5

# classifier.py (默认值)
presence_variance_threshold = 0.5
motion_energy_threshold = 0.1

# rssi_collector.py (默认值)
sample_rate_hz = 10.0
buffer_seconds = 120
```

---

## 5. 依赖与外部交互

### 5.1 Python依赖

| 包 | 用途 | 文件 |
|----|------|------|
| numpy | 数值计算、FFT | feature_extractor.py, rssi_collector.py |
| scipy | FFT、统计函数 | feature_extractor.py |
| websockets | WebSocket服务器 | ws_server.py |

### 5.2 系统依赖

| 平台 | 依赖 | 用途 |
|------|------|------|
| Linux | `/proc/net/wireless` | RSSI读取 |
| Linux | `iw` 命令 | TX/RX统计 |
| Windows | `netsh wlan` | RSSI读取 |
| macOS | `swiftc` | 编译CoreWLAN辅助程序 |
| macOS | CoreWLAN框架 | WiFi接口访问 |

### 5.3 内部模块依赖

```
sensing/
    ├── rssi_collector.py (无内部依赖)
    ├── feature_extractor.py → rssi_collector.WifiSample
    ├── classifier.py → feature_extractor.RssiFeatures
    ├── backend.py → classifier, feature_extractor, rssi_collector
    └── ws_server.py → rssi_collector, feature_extractor, classifier
```

### 5.4 外部调用方

| 调用方 | 用途 |
|--------|------|
| `v1/tests/unit/test_sensing.py` | 单元测试 |
| `v1/tests/integration/test_windows_live_sensing.py` | Windows集成测试 |
| `v1/tests/integration/live_sense_monitor.py` | 实时监控工具 |
| `v1/tests/unit/test_esp32_binary_parser.py` | ESP32协议测试 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 平台兼容性问题
| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| `/proc/net/wireless` 不存在 | Linux采集失败 | 自动回退到SimulatedCollector |
| `iw` 命令未安装 | TX/RX统计缺失 | 返回0值，不中断采集 |
| netsh执行慢(>400ms) | Windows采样率受限 | 默认限制2Hz，超时处理 |
| swiftc未安装 | macOS采集失败 | 运行时检查，清晰错误信息 |
| WSL无无线子系统 | Linux采集失败 | is_available()检测，自动回退 |

#### 6.1.2 数据质量问题
| 风险 | 描述 |
|------|------|
| RSSI量化 | Windows netsh可能返回离散化的RSSI值 |
| 采样率不稳定 | 系统负载高时采样间隔可能抖动 |
| 多径干扰 | RSSI对环境变化敏感，可能产生误报 |
| 静态环境 | 无人时也可能因环境变化产生方差 |

#### 6.1.3 线程安全问题
- RingBuffer使用threading.Lock，但在高并发下可能成为瓶颈
- 守护线程在程序异常退出时可能无法正确清理资源

### 6.2 边界条件

#### 6.2.1 输入边界
- 最少样本数: 4个（少于4返回空特征）
- 最大缓冲区: `sample_rate_hz * buffer_seconds`（默认1200样本@10Hz*120s）
- RSSI有效范围: -100 到 0 dBm

#### 6.2.2 性能边界
- Linux采集: ~10Hz（受系统调度影响）
- Windows采集: ~2Hz（受netsh执行时间限制）
- ESP32 UDP: 取决于设备发送速率（通常100-1000Hz）
- WebSocket广播: 固定500ms间隔

#### 6.2.3 分类边界
- 存在检测阈值: 0.5 dBm²（可配置）
- 运动检测阈值: 0.1 归一化能量（可配置）
- 置信度范围: [0.0, 1.0]

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增加自适应阈值**
   - 当前使用固定阈值判断存在/运动
   - 建议基于历史数据的自适应阈值：
     `presence = variance >= (baseline_variance * adaptive_factor)`

2. **优化Windows采集性能**
   - 考虑使用Windows Native Wifi API替代netsh
   - 或实现批量采集减少进程创建开销

3. **增加数据持久化**
   - 将原始RSSI样本写入时序数据库（如InfluxDB）
   - 支持离线回放和分析

4. **改进置信度模型**
   - 引入时间一致性检查（如卡尔曼滤波）
   - 减少瞬时噪声导致的分类抖动

#### 6.3.2 中期改进

1. **多接收器融合**
   - 当前仅支持简单的交叉接收器一致性检查
   - 建议实现基于三角测量的定位能力

2. **机器学习分类器**
   - 当前使用规则-based分类
   - 可训练轻量级模型（如随机森林）提高准确率

3. **CSI数据融合**
   - 当ESP32 CSI数据可用时，结合RSSI和CSI特征
   - 提供更丰富的感知维度（呼吸、姿态）

4. **配置热重载**
   - 支持通过WebSocket或API动态调整阈值
   - 无需重启服务即可优化参数

#### 6.3.3 长期改进

1. **分布式感知网络**
   - 支持多个ESP32节点同时接入
   - 实现多节点数据融合和定位

2. **边缘计算优化**
   - 将特征提取和分类下沉到ESP32
   - 减少网络传输和服务器负载

3. **联邦学习**
   - 在多个部署场景下收集数据
   - 通过联邦学习优化全局模型

### 6.4 测试覆盖建议

当前测试覆盖：
- 单元测试: RingBuffer、SimulatedCollector、特征提取、分类器
- CUSUM变点检测
- 频带功率提取
- create_collector工厂
- 集成测试: Windows Live测试（需真实硬件）
- 缺失: LinuxWifiCollector单元测试（需要mock /proc/net/wireless）
- 缺失: MacosWifiCollector测试
- 缺失: ESP32 UDP压力测试
- 缺失: WebSocket服务器负载测试

建议补充：
```python
# 1. LinuxWifiCollector mock测试
@patch('builtins.open', mock_open(read_data=proc_content))
def test_linux_collector_parse_proc():
    ...

# 2. WebSocket并发测试
async def test_websocket_concurrent_clients():
    ...

# 3. 长时间稳定性测试
def test_24hour_stability():
    ...
```

---

## 7. 附录

### 7.1 ADR引用

| ADR | 描述 | 相关文件 |
|-----|------|----------|
| ADR-013 | 商品WiFi感知模块架构 | `__init__.py` |
| ADR-018 | ESP32 CSI二进制帧格式 | `ws_server.py` |
| ADR-049 | 采集器工厂模式 | `rssi_collector.py` |

### 7.2 快速参考

启动WebSocket服务器：
```bash
pip install websockets scipy numpy
python -m v1.src.sensing.ws_server
```

运行单元测试：
```bash
pytest v1/tests/unit/test_sensing.py -v
```

运行Windows集成测试：
```bash
pytest v1/tests/integration/test_windows_live_sensing.py -v -s
```

启动实时监控：
```bash
python v1/tests/integration/live_sense_monitor.py
```

### 7.3 调试技巧

启用详细日志：
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

检查采集器可用性：
```python
from v1.src.sensing.rssi_collector import LinuxWifiCollector
available, reason = LinuxWifiCollector.is_available("wlan0")
print(f"Available: {available}, Reason: {reason}")
```

手动测试特征提取：
```python
from v1.src.sensing import SimulatedCollector, RssiFeatureExtractor
collector = SimulatedCollector(seed=42)
samples = collector.generate_samples(10.0)
extractor = RssiFeatureExtractor()
features = extractor.extract(samples)
print(f"Variance: {features.variance}, Motion power: {features.motion_band_power}")
```

---

*文档结束*
