# v1/src/sensing 目录深度研究文档

**研究范围**: `v1/src/sensing/` 目录及其依赖关系  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`sensing` 模块是 WiFi-DensePose 项目的**商品级 WiFi 感知子系统**（Commodity WiFi Sensing），对应架构决策记录 ADR-013。该模块利用标准 WiFi 硬件的 RSSI（接收信号强度指示）指标实现人体存在检测和运动分类，无需专用 CSI（信道状态信息）硬件。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **数据采集** | 从多平台 WiFi 接口收集 RSSI 数据（Linux/Windows/macOS/ESP32） |
| **特征提取** | 从 RSSI 时间序列提取时域/频域特征 |
| **运动分类** | 基于规则分类人体存在状态：缺席/静止/活动 |
| **后端抽象** | 提供统一的后端接口协议，支持能力查询 |
| **实时流** | WebSocket 服务器向 UI 实时广播感知结果 |

### 1.3 与 CSI 感知的关系

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 系统                      │
├─────────────────────────────────────────────────────────────┤
│  高保真感知 (CSI)          │  商品级感知 (RSSI)             │
│  ─────────────────         │  ─────────────────             │
│  • CSI 硬件提取器          │  • RSSI 采集器                 │
│  • DensePose 姿态估计      │  • 特征提取器                  │
│  • 呼吸/位置/姿态检测      │  • 存在/运动检测               │
│  • v1/src/hardware/        │  • v1/src/sensing/  ← 本模块   │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能组件 | 源文件 | 核心目的 | 能力等级 |
|----------|--------|----------|----------|
| **RSSI 采集器** | `rssi_collector.py` | 多平台 RSSI 数据收集与缓冲 | PRESENCE, MOTION |
| **特征提取器** | `feature_extractor.py` | 时域统计 + 频域谱分析 + 变点检测 | PRESENCE, MOTION |
| **分类器** | `classifier.py` | 规则-based 运动状态分类 | PRESENCE, MOTION |
| **后端接口** | `backend.py` | 统一后端协议与能力管理 | PRESENCE, MOTION |
| **WebSocket 服务** | `ws_server.py` | 实时数据流与可视化 | PRESENCE, MOTION |
| **macOS 工具** | `mac_wifi.swift` | CoreWLAN 桥接工具 | PRESENCE, MOTION |

### 2.2 能力枚举

```python
class Capability(Enum):
    PRESENCE = auto()      # ✓ 支持：人体存在检测
    MOTION = auto()        # ✓ 支持：运动级别分类
    RESPIRATION = auto()   # ✗ 不支持：需要 CSI
    LOCATION = auto()      # ✗ 不支持：需要 CSI
    POSE = auto()          # ✗ 不支持：需要 DensePose
```

### 2.3 分类规则

| 运动级别 | 判定条件 | 典型场景 |
|----------|----------|----------|
| `ABSENT` | 方差 < 存在阈值 | 房间无人 |
| `PRESENT_STILL` | 方差 ≥ 阈值 且 运动能量 < 阈值 | 有人静坐 |
| `ACTIVE` | 方差 ≥ 阈值 且 运动能量 ≥ 阈值 | 有人走动 |

---

## 3. 具体技术实现

### 3.1 数据流架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                         感知数据流水线                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │   Collector  │───→│  Extractor   │───→│  Classifier  │          │
│  │  (RSSI 采集)  │    │ (特征提取)   │    │  (分类决策)  │          │
│  └──────────────┘    └──────────────┘    └──────────────┘          │
│         │                   │                   │                  │
│         ▼                   ▼                   ▼                  │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │              CommodityBackend (后端封装)                  │     │
│  └──────────────────────────────────────────────────────────┘     │
│                              │                                      │
│                              ▼                                      │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │         SensingWebSocketServer (WebSocket 服务)           │     │
│  │                   ws://localhost:8765                    │     │
│  └──────────────────────────────────────────────────────────┘     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 WifiSample (原始样本)

```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float          # UNIX 时间戳 (秒)
    rssi_dbm: float           # 信号强度 (dBm)
    noise_dbm: float          # 噪声基底 (dBm)
    link_quality: float       # 链路质量 0-1
    tx_bytes: int             # 累计发送字节
    rx_bytes: int             # 累计接收字节
    retry_count: int          # 重试计数
    interface: str            # 接口名称
```

#### 3.2.2 RssiFeatures (提取特征)

```python
@dataclass
class RssiFeatures:
    # 时域特征
    mean: float = 0.0              # 均值
    variance: float = 0.0          # 方差 (存在检测关键)
    std: float = 0.0               # 标准差
    skewness: float = 0.0          # 偏度
    kurtosis: float = 0.0          # 峰度
    range: float = 0.0             # 极差
    iqr: float = 0.0               # 四分位距
    
    # 频域特征
    dominant_freq_hz: float = 0.0       # 主导频率
    breathing_band_power: float = 0.0   # 呼吸带能量 (0.1-0.5 Hz)
    motion_band_power: float = 0.0      # 运动带能量 (0.5-3.0 Hz)
    total_spectral_power: float = 0.0   # 总谱功率
    
    # 变点检测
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
    motion_level: MotionLevel     # 运动级别枚举
    confidence: float             # 置信度 0.0-1.0
    presence_detected: bool       # 存在检测结果
    rssi_variance: float          # RSSI 方差
    motion_band_energy: float     # 运动带能量
    breathing_band_energy: float  # 呼吸带能量
    n_change_points: int          # 变点数量
    details: str = ""             # 详细说明
```

### 3.3 关键算法实现

#### 3.3.1 CUSUM 变点检测

```python
def cusum_detect(
    signal: NDArray[np.float64],
    target: float,        # 目标均值
    threshold: float,     # 检测阈值
    drift: float,         # 漂移容限
) -> List[int]:
    """
    累积和变点检测算法
    检测信号均值的突变（上升/下降）
    """
    s_pos = 0.0  # 正向累积统计量
    s_neg = 0.0  # 负向累积统计量
    change_points = []
    
    for i, value in enumerate(signal):
        deviation = value - target
        s_pos = max(0.0, s_pos + deviation - drift)
        s_neg = max(0.0, s_neg - deviation - drift)
        
        if s_pos > threshold or s_neg > threshold:
            change_points.append(i)
            s_pos = 0.0  # 重置
            s_neg = 0.0
    
    return change_points
```

**默认参数**:
- `cusum_threshold = 3.0` (标准差倍数)
- `cusum_drift = 0.5` (标准差倍数)

#### 3.3.2 频域特征提取

```python
def _compute_frequency_domain(rssi, sample_rate, features):
    # 1. 去直流 (零均值化)
    signal = rssi - np.mean(rssi)
    
    # 2. 应用 Hann 窗减少频谱泄漏
    window = np.hanning(len(rssi))
    windowed = signal * window
    
    # 3. 实数 FFT
    fft_vals = scipy_fft.rfft(windowed)
    freqs = scipy_fft.rfftfreq(n, d=1.0/sample_rate)
    
    # 4. 功率谱密度
    psd = (np.abs(fft_vals) ** 2) / n
    
    # 5. 带功率计算
    features.breathing_band_power = _band_power(freqs, psd, 0.1, 0.5)
    features.motion_band_power = _band_power(freqs, psd, 0.5, 3.0)
```

#### 3.3.3 置信度计算

```python
def _compute_confidence(variance, motion_energy, breathing_energy, level, other_results):
    # 基础置信度 (60%): 方差与阈值的偏离程度
    if level == MotionLevel.ABSENT:
        base = max(0.0, 1.0 - variance / threshold)
    else:
        base = min(1.0, variance / threshold)
    
    # 频谱置信度 (20%): 对应频带能量
    if level == MotionLevel.ACTIVE:
        spectral = min(1.0, motion_energy / threshold)
    elif level == MotionLevel.PRESENT_STILL:
        spectral = min(1.0, breathing_energy / threshold)
    else:
        spectral = 1.0
    
    # 跨接收器一致性 (20%): 多接收器结果匹配度
    if other_results:
        same_level = sum(1 for r in other_results if r.motion_level == level)
        agreement = (same_level + 1) / (len(other_results) + 1)
    else:
        agreement = 1.0
    
    return 0.6 * base + 0.2 * spectral + 0.2 * agreement
```

### 3.4 多平台采集实现

#### 3.4.1 Linux (`LinuxWifiCollector`)

| 数据源 | 路径/命令 | 提取字段 |
|--------|-----------|----------|
| 无线统计 | `/proc/net/wireless` | signal, noise, quality |
| 站信息 | `iw dev <iface> station dump` | tx_bytes, rx_bytes, tx_retries |

**解析格式**:
```
Inter-| sta-|   Quality        |   Discarded packets
 face | tus | link level noise | nwid crypt frag retry misc
 wlan0: 0000  60.  -50.  -95.       0      0      0      0      0
```

#### 3.4.2 Windows (`WindowsWifiCollector`)

| 数据源 | 命令 | 限制 |
|--------|------|------|
| 接口信息 | `netsh wlan show interfaces` | RSSI 更新慢 (~200-400ms) |

**采样率限制**: 默认 2Hz（netsh 调用开销大）

#### 3.4.3 macOS (`MacosWifiCollector`)

| 数据源 | 实现方式 | 依赖 |
|--------|----------|------|
| CoreWLAN | Swift 辅助程序 (`mac_wifi.swift`) | Xcode Command Line Tools |

**Swift 程序输出格式**:
```json
{"timestamp": 1234567.89, "rssi": -50, "noise": -90, "tx_rate": 866.0}
```

#### 3.4.4 ESP32 UDP (`Esp32UdpCollector` in ws_server.py)

| 特性 | 说明 |
|------|------|
| 协议 | ADR-018 二进制帧格式 |
| 端口 | UDP 5005 |
| Magic | `0xC5110001` |
| 数据 | I/Q 样本 + RSSI + 噪声 |

**帧头结构** (20 bytes):
```
┌──────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│  magic   │ node_id │ n_ant   │  n_sc   │ freq_mhz│   seq   │  rssi   │  noise  │
│  4 bytes │ 1 byte  │ 1 byte  │ 2 bytes │ 4 bytes │ 4 bytes │ 1 byte  │ 1 byte  │
│0xC5110001│         │         │         │         │         │  (i8)   │  (i8)   │
└──────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘
```

### 3.5 线程安全设计

#### 3.5.1 RingBuffer (线程安全环形缓冲)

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
            items = list(self._buf)
            return items[-n:] if n < len(items) else items
```

#### 3.5.2 采集线程模型

```
主线程                    采集线程 (daemon)
   │                           │
   │  start() ────────────────→│
   │                           │  while running:
   │                           │    sample = _read_sample()
   │                           │    buffer.append(sample)
   │                           │    sleep(1/rate)
   │                           │
   │  get_samples() ──────────→│  复制缓冲区快照
   │  ← 返回样本列表            │
   │                           │
   │  stop() ─────────────────→│  running = False
   │                           │  join(timeout=2s)
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件 | 行数 | 职责 | 关键类/函数 |
|------|------|------|-------------|
| `__init__.py` | 58 | 模块导出 | `__all__` 定义 |
| `rssi_collector.py` | 843 | 多平台采集 | `LinuxWifiCollector`, `WindowsWifiCollector`, `MacosWifiCollector`, `SimulatedCollector`, `RingBuffer`, `create_collector()` |
| `feature_extractor.py` | 331 | 特征提取 | `RssiFeatureExtractor`, `RssiFeatures`, `cusum_detect()`, `_band_power()` |
| `classifier.py` | 201 | 运动分类 | `PresenceClassifier`, `MotionLevel`, `SensingResult` |
| `backend.py` | 165 | 后端接口 | `CommodityBackend`, `SensingBackend`, `Capability` |
| `ws_server.py` | 519 | WebSocket 服务 | `SensingWebSocketServer`, `Esp32UdpCollector`, `generate_signal_field()` |
| `mac_wifi.swift` | 34 | macOS 工具 | CoreWLAN 桥接程序 |

### 4.2 关键代码路径

#### 4.2.1 完整感知流程

```
v1/src/sensing/backend.py:134-144
    CommodityBackend.get_result()
        ├── v1/src/sensing/backend.py:115-126
        │   CommodityBackend.get_features()
        │       ├── rssi_collector.py:161-172
        │       │   collector.get_samples(n=window*rate)
        │       └── feature_extractor.py:91-131
        │           RssiFeatureExtractor.extract()
        │               ├── _trim_to_window()          (时间窗裁剪)
        │               ├── _compute_time_domain()     (时域统计)
        │               ├── _compute_frequency_domain() (频域分析)
        │               └── _compute_change_points()   (CUSUM 变点)
        └── v1/src/sensing/classifier.py:95-151
            PresenceClassifier.classify()
                ├── _compute_confidence()              (置信度计算)
                └── SensingResult(...)                 (结果封装)
```

#### 4.2.2 WebSocket 数据流

```
v1/src/sensing/ws_server.py:426-456
    SensingWebSocketServer._tick_loop()
        ├── get_samples(n=window*rate)          (采集)
        ├── extractor.extract()                  (特征)
        ├── classifier.classify()                (分类)
        ├── _build_message()                     (构建 JSON)
        │   └── generate_signal_field()          (信号场可视化)
        └── _broadcast(message)                  (广播到客户端)
```

#### 4.2.3 采集器工厂 (ADR-049)

```
v1/src/sensing/rssi_collector.py:770-843
    create_collector(preferred="auto")
        ├── 平台检测: platform.system()
        ├── Linux: LinuxWifiCollector.is_available() → 检查 /proc/net/wireless
        ├── Windows: WindowsWifiCollector → 测试 netsh 调用
        ├── macOS: MacosWifiCollector → 检查 swiftc
        └── 降级: SimulatedCollector (始终可用)
```

### 4.3 默认配置参数

| 参数 | 默认值 | 位置 | 说明 |
|------|--------|------|------|
| `sample_rate_hz` | 10.0 | collector | 采样率 (Linux/macOS) |
| `sample_rate_hz` | 2.0 | WindowsCollector | Windows 采样率限制 |
| `buffer_seconds` | 120 | collector | 环形缓冲时长 |
| `window_seconds` | 30.0 | extractor | 特征提取窗口 |
| `cusum_threshold` | 3.0 | extractor | CUSUM 阈值 (标准差倍数) |
| `cusum_drift` | 0.5 | extractor | CUSUM 漂移容限 |
| `presence_variance_threshold` | 0.5 | classifier | 存在检测方差阈值 (dBm²) |
| `motion_energy_threshold` | 0.1 | classifier | 运动能量阈值 |
| `TICK_INTERVAL` | 0.5 | ws_server | WebSocket 广播间隔 |
| `ESP32_UDP_PORT` | 5005 | ws_server | ESP32 监听端口 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
sensing/
    ├── rssi_collector.py      (无内部依赖)
    ├── feature_extractor.py   → rssi_collector.WifiSample
    ├── classifier.py          → feature_extractor.RssiFeatures
    ├── backend.py             → collector, extractor, classifier
    └── ws_server.py           → collector, extractor, classifier
```

### 5.2 外部依赖

| 依赖 | 用途 | 导入位置 |
|------|------|----------|
| `numpy` | 数值计算、FFT | feature_extractor, rssi_collector, ws_server |
| `scipy.fft` | 频域分析 | feature_extractor |
| `scipy.stats` | 统计量计算 | feature_extractor |
| `websockets` | WebSocket 服务 | ws_server (运行时检查) |

### 5.3 调用方分析

| 调用方 | 路径 | 使用方式 |
|--------|------|----------|
| 单元测试 | `v1/tests/unit/test_sensing.py` | 全模块测试 |
| 集成测试 | `v1/tests/integration/test_windows_live_sensing.py` | Windows 实时测试 |
| 监控工具 | `v1/tests/integration/live_sense_monitor.py` | 实时感知监控 |
| CLI 入口 | `v1/src/sensing/ws_server.py:__main__` | WebSocket 服务器 |

### 5.4 系统命令依赖

| 平台 | 命令 | 用途 | 失败处理 |
|------|------|------|----------|
| Linux | `iw dev <iface> station dump` | 获取 TX/RX 字节 | 返回 0,0,0 |
| Windows | `netsh wlan show interfaces` | 获取 RSSI | 抛出 RuntimeError |
| macOS | `swiftc` | 编译辅助程序 | 抛出 RuntimeError |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **Windows 采样率限制** | 中 | netsh 调用慢，最大 2Hz | 降低期望，使用更长窗口 |
| **macOS 编译依赖** | 中 | 需要 Xcode Command Line Tools | 清晰错误提示，文档说明 |
| **RSSI 量化误差** | 中 | 部分网卡 RSSI 为整数值 | 降低分类阈值 |
| **单线程采集阻塞** | 低 | 采集线程异常可能终止采样 | try/except 捕获，日志记录 |
| **ESP32 数据格式** | 低 | 依赖特定二进制协议 | 协议版本检查 (magic) |

### 6.2 边界条件

| 边界 | 行为 | 代码位置 |
|------|------|----------|
| 样本数 < 4 | 返回空特征 | feature_extractor.py:98-102 |
| 常数信号 (std=0) | 偏度/峰度=0，无变点 | feature_extractor.py:184-189 |
| 窗口内无数据 | 返回空列表 | rssi_collector.py:71-72 |
| 跨平台不可用 | 降级到 SimulatedCollector | rssi_collector.py:839-843 |
| WebSocket 无客户端 | 静默丢弃消息 | ws_server.py:416-424 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **Windows 采集优化**
   - 考虑使用 Windows Native Wifi API 替代 netsh
   - 或实现 WMI 查询获取 RSSI

2. **特征提取缓存**
   - 滑动窗口特征可增量计算，避免重复 FFT

3. **批处理模式**
   - 当前每 TICK_INTERVAL 处理一次，可支持批量推理

#### 6.3.2 功能扩展

1. **多接收器融合**
   - 当前仅支持单接收器，可扩展多节点三角定位

2. **自适应阈值**
   - 当前阈值为固定值，可实现环境自适应校准

3. **历史趋势分析**
   - 添加时间序列模型（如 HMM）提升分类稳定性

#### 6.3.3 代码质量

1. **类型注解完善**
   - 部分函数缺少返回类型注解

2. **异常处理细化**
   - 统一自定义异常类型，便于调用方处理

3. **配置外部化**
   - 当前阈值硬编码，应移至配置文件

#### 6.3.4 测试覆盖

| 测试类型 | 覆盖率 | 缺口 |
|----------|--------|------|
| 单元测试 | 高 | `MacosWifiCollector` 需要 mock |
| 集成测试 | 中 | 仅 Windows 有实时测试 |
| E2E 测试 | 低 | 缺少 WebSocket 端到端测试 |

---

## 7. 附录

### 7.1 快速参考

```python
# 快速使用示例
from v1.src.sensing import create_collector, CommodityBackend

# 1. 创建最佳可用采集器
collector = create_collector(preferred="auto", interface="wlan0")

# 2. 创建后端
backend = CommodityBackend(collector=collector)

# 3. 启动采集
backend.start()

# 4. 获取感知结果
result = backend.get_result()
print(f"Presence: {result.presence_detected}, Level: {result.motion_level.value}")

# 5. 停止
backend.stop()
```

### 7.2 WebSocket 消息格式

```json
{
  "type": "sensing_update",
  "timestamp": 1234567890.123,
  "source": "linux_wifi",
  "nodes": [{
    "node_id": 1,
    "rssi_dbm": -52.3,
    "position": [2.0, 0.0, 1.5],
    "amplitude": [],
    "subcarrier_count": 0
  }],
  "features": {
    "mean_rssi": -52.3,
    "variance": 1.234,
    "std": 1.111,
    "motion_band_power": 0.05,
    "breathing_band_power": 0.12,
    "dominant_freq_hz": 0.25,
    "change_points": 0,
    "spectral_power": 0.345,
    "range": 5.0,
    "iqr": 1.5,
    "skewness": 0.1,
    "kurtosis": -0.2
  },
  "classification": {
    "motion_level": "present_still",
    "presence": true,
    "confidence": 0.85
  },
  "signal_field": {
    "grid_size": [20, 1, 20],
    "values": [0.1, 0.2, ...]
  }
}
```

### 7.3 相关 ADR

- **ADR-013**: Commodity WiFi Sensing (本模块架构)
- **ADR-018**: ESP32 CSI Binary Protocol (ESP32 数据格式)
- **ADR-049**: WiFi Collector Factory (采集器工厂)

---

*文档结束*
