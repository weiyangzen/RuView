# v1/tests/unit 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/v1/tests/unit`  
**研究时间**: 2026-04-05  
**执行器**: kimi (k2p5)  

---

## 1. 场景与职责

### 1.1 目录定位

`v1/tests/unit` 是 WiFi-DensePose 系统的**单元测试核心目录**，采用 **London School TDD (Test-Driven Development)** 方法论编写。该目录包含 15 个测试文件，覆盖系统的关键组件：

- **CSI 数据采集与处理** (CSI Extractor & Processor)
- **硬件接口** (Router Interface)
- **信号处理** (Phase Sanitizer)
- **深度学习模型** (DensePose Head, Modality Translation)
- **商品级感知** (Commodity Sensing - RSSI-based presence/motion detection)

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **功能验证** | 验证各模块在隔离环境下的正确行为 |
| **契约测试** | 确保模块间接口契约稳定 |
| **回归防护** | 防止代码变更破坏现有功能 |
| **文档化** | 测试用例即行为规范文档 |
| **覆盖率保障** | 追求 100% 代码覆盖率 |

### 1.3 TDD 方法论特征

所有测试遵循 London School TDD 原则：
- **行为驱动**: 测试描述"应该发生什么"而非"如何实现"
- **Mock 隔离**: 大量使用 `unittest.mock` 隔离外部依赖
- **异步测试**: 使用 `pytest.mark.asyncio` 处理异步代码
- **标记分类**: 使用 `@pytest.mark.unit`, `@pytest.mark.tdd`, `@pytest.mark.london` 标记

---

## 2. 功能点目的

### 2.1 测试文件功能矩阵

| 测试文件 | 被测模块 | 核心功能 | 测试数量 |
|----------|----------|----------|----------|
| `test_csi_extractor.py` | `src.hardware.csi_extractor` | CSI 数据采集、硬件抽象、数据解析 | 16+ |
| `test_csi_extractor_direct.py` | `src.hardware.csi_extractor` | CSI 提取器直接导入测试 | 30+ |
| `test_csi_extractor_tdd.py` | `src.hardware.csi_extractor` | London School TDD 测试 | 15+ |
| `test_csi_extractor_tdd_complete.py` | `src.hardware.csi_extractor` | 完整覆盖率测试 | 20+ |
| `test_csi_standalone.py` | `src.hardware.csi_extractor` | 独立模块测试（避免循环导入） | 35+ |
| `test_csi_processor.py` | `src.core.csi_processor` | CSI 数据处理、特征提取 | 8+ |
| `test_csi_processor_tdd.py` | `src.core.csi_processor` | CSI 处理器 TDD 测试 | 25+ |
| `test_phase_sanitizer.py` | `src.core.phase_sanitizer` | 相位数据清洗、去噪 | 8+ |
| `test_phase_sanitizer_tdd.py` | `src.core.phase_sanitizer` | 相位清洗器 TDD 测试 | 25+ |
| `test_router_interface.py` | `src.hardware.router_interface` | SSH 路由器连接、命令执行 | 14+ |
| `test_router_interface_tdd.py` | `src.hardware.router_interface` | 路由器接口 TDD 测试 | 20+ |
| `test_densepose_head.py` | `src.models.densepose_head` | DensePose 头部网络 | 20+ |
| `test_modality_translation.py` | `src.models.modality_translation` | 模态转换网络 | 18+ |
| `test_sensing.py` | `src.sensing.*` | 商品级感知全流程 | 35+ |
| `test_esp32_binary_parser.py` | `src.hardware.csi_extractor` | ESP32 二进制帧解析 (ADR-018) | 6+ |

### 2.2 功能分类详解

#### 2.2.1 CSI 数据采集 (`test_csi_*.py`)

**目的**: 验证从 WiFi 硬件（ESP32/路由器）采集 CSI (Channel State Information) 数据的正确性。

**关键功能点**:
- 硬件类型抽象（ESP32 vs Router）
- 配置验证（采样率、缓冲区大小、超时）
- 异步连接管理（connect/disconnect）
- 数据流式传输（streaming）
- 重试机制（retry on failure）
- 数据验证（amplitude/phase/frequency/SNR 范围检查）
- 二进制帧解析（ADR-018 协议）

#### 2.2.2 CSI 数据处理 (`test_csi_processor*.py`)

**目的**: 验证 CSI 数据的预处理、特征提取和人体检测。

**关键功能点**:
- 噪声去除（noise filtering）
- 窗函数应用（Hamming window）
- 幅度归一化（amplitude normalization）
- 特征提取（amplitude/phase/correlation/Doppler）
- 人体存在检测（human presence detection）
- 历史数据管理（ring buffer with max_history_size）
- 处理统计（error rate, detection rate）

#### 2.2.3 相位数据清洗 (`test_phase_sanitizer*.py`)

**目的**: 验证 CSI 相位数据的去噪和校正。

**关键功能点**:
- 相位解缠绕（phase unwrapping: numpy/scipy/custom）
- 异常值检测与插值（Z-score method）
- 平滑处理（moving average）
- 低通滤波（Butterworth filter）
- 数据验证（2D 数组、值范围 [-π, π]）

#### 2.2.4 路由器接口 (`test_router_interface*.py`)

**目的**: 验证通过 SSH 与路由器通信的能力。

**关键功能点**:
- SSH 连接管理（asyncssh）
- 命令执行与重试
- CSI 数据获取（`iwlist scan`）
- 路由器状态监控（CPU/内存/WiFi）
- CSI 监控配置（channel 配置）
- 健康检查（health check）

#### 2.2.5 深度学习模型

**DensePose Head** (`test_densepose_head.py`):
- 身体部位分割（body part segmentation）
- UV 坐标回归（UV coordinate regression）
- FPN (Feature Pyramid Network) 集成
- 损失计算（segmentation + UV loss）
- 训练/评估模式（dropout 行为）

**Modality Translation** (`test_modality_translation.py`):
- CSI 到视觉特征的模态转换
- Encoder-Decoder 架构
- Attention 机制（MultiheadAttention）
- 多种损失类型（MSE/L1/Smooth L1）

#### 2.2.6 商品级感知 (`test_sensing.py`)

**目的**: 验证基于 RSSI 的存在/运动检测（ADR-013）。

**关键功能点**:
- RingBuffer 管理（线程安全）
- SimulatedCollector（确定性信号生成）
- 特征提取（时域统计 + 频域分析）
- CUSUM 变点检测（change-point detection）
- 频段功率（breathing band: 0.1-0.5 Hz, motion band: 0.5-3.0 Hz）
- 分类器（ABSENT/PRESENT_STILL/ACTIVE）
- 跨平台采集器工厂（Linux/Windows/macOS/Simulated）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSI 数据采集流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  CSIExtractor   │────▶│  connect()       │────▶│  _establish_    │
│  (抽象硬件接口)  │     │  (异步连接)       │     │  hardware_conn  │
└─────────────────┘     └──────────────────┘     └─────────────────┘
          │
          ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  extract_csi()  │────▶│  _read_raw_data  │────▶│  parser.parse() │
│  (带重试机制)    │     │  (读取原始数据)   │     │  (解析为CSIData)│
└─────────────────┘     └──────────────────┘     └─────────────────┘
          │
          ▼
┌─────────────────┐     ┌──────────────────┐
│ validate_csi_   │────▶│  CSIData         │
│ data()          │     │  (结构化数据)     │
│ (数据验证)       │     │                  │
└─────────────────┘     └──────────────────┘
```

**重试机制代码逻辑**:
```python
for attempt in range(self.retry_attempts):
    try:
        raw_data = await self._read_raw_data()
        csi_data = self.parser.parse(raw_data)
        if self.validation_enabled:
            self.validate_csi_data(csi_data)
        return csi_data
    except ConnectionError as e:
        if attempt < self.retry_attempts - 1:
            await asyncio.sleep(0.1)
        else:
            raise CSIParseError(f"Extraction failed after {self.retry_attempts} attempts")
```

#### 3.1.2 CSI 数据处理流水线

```
Raw CSIData ──▶ preprocess_csi_data() ──▶ extract_features() ──▶ detect_human_presence()
                    │                           │                       │
                    ▼                           ▼                       ▼
              ┌──────────┐              ┌──────────────┐          ┌────────────┐
              │_remove_  │              │_extract_     │          │_analyze_   │
              │noise()   │              │amplitude_    │          │motion_     │
              │_apply_   │              │features()    │          │patterns()  │
              │windowing │              │_extract_     │          │_calculate_ │
              │_normalize│              │phase_        │          │detection_  │
              │_amplitude│              │features()    │          │confidence()│
              └──────────┘              └──────────────┘          └────────────┘
```

#### 3.1.3 商品级感知流水线

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  LinuxWifi/     │────▶│  RssiFeature     │────▶│  Presence       │────▶│  SensingResult  │
│  Simulated      │     │  Extractor       │     │  Classifier     │     │                 │
│  Collector      │     │                  │     │                 │     │  MotionLevel    │
│                 │     │  - Time domain   │     │  - ABSENT       │     │  Confidence     │
│  (RSSI samples) │     │  - Frequency     │     │  - PRESENT_     │     │  Presence       │
│                 │     │    domain        │     │    STILL        │     │  Detected       │
│                 │     │  - CUSUM         │     │  - ACTIVE       │     │                 │
└─────────────────┘     └──────────────────┘     └─────────────────┘     └─────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 CSIData (CSI 数据)

```python
@dataclass
class CSIData:
    timestamp: datetime          # UTC 时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float             # 中心频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量 (典型值: 56/114/242)
    num_antennas: int            # 天线数量 (典型值: 1-3)
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 元数据（源设备、序列号等）
```

#### 3.2.2 CSIFeatures (CSI 特征)

```python
@dataclass
class CSIFeatures:
    amplitude_mean: np.ndarray           # 各子载波幅度均值
    amplitude_variance: np.ndarray       # 各子载波幅度方差
    phase_difference: np.ndarray         # 相邻子载波相位差
    correlation_matrix: np.ndarray       # 天线间相关系数矩阵
    doppler_shift: np.ndarray            # 多普勒频移谱
    power_spectral_density: np.ndarray   # 功率谱密度
    timestamp: datetime
    metadata: Dict[str, Any]
```

#### 3.2.3 WifiSample (RSSI 样本)

```python
@dataclass(frozen=True)
class WifiSample:
    timestamp: float      # UNIX epoch seconds
    rssi_dbm: float       # 信号强度 (dBm)
    noise_dbm: float      # 噪声底 (dBm)
    link_quality: float   # 链路质量 0-1
    tx_bytes: int         # 发送字节数
    rx_bytes: int         # 接收字节数
    retry_count: int      # 重试次数
    interface: str        # 接口名
```

#### 3.2.4 RssiFeatures (RSSI 特征)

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
    breathing_band_power: float = 0.0   # 0.1-0.5 Hz (呼吸频段)
    motion_band_power: float = 0.0      # 0.5-3.0 Hz (运动频段)
    total_spectral_power: float = 0.0
    
    # 变点检测
    change_points: List[int] = field(default_factory=list)
    n_change_points: int = 0
```

### 3.3 协议与格式

#### 3.3.1 ADR-018 二进制帧格式 (ESP32)

```
Offset  Size  Field
0       4     Magic: 0xC5110001 (Little Endian)
4       1     Node ID
5       1     Number of antennas
6       2     Number of subcarriers (LE u16)
8       4     Frequency MHz (LE u32)
12      4     Sequence number (LE u32)
16      1     RSSI (i8)
17      1     Noise floor (i8)
18      2     Reserved (padding)
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes, signed i8)

Total header size: 20 bytes
```

**解析代码**:
```python
HEADER_FMT = '<IBBHIIBB2x'  # magic, node_id, n_ant, n_sc, freq, seq, rssi, noise
magic, node_id, n_antennas, n_subcarriers, freq_mhz, sequence, rssi_u8, noise_u8 = \
    struct.unpack_from(self.HEADER_FMT, raw_data, 0)
```

#### 3.3.2 ESP32 文本格式

```
CSI_DATA:<timestamp_ms>,<n_antennas>,<n_subcarriers>,<freq_mhz>,<bw_mhz>,<snr>,[<amplitude_values>],[<phase_values>]

Example:
CSI_DATA:1234567890,3,56,2400,20,15.5,[1.0,2.0,...],[0.5,1.5,...]
```

### 3.4 关键命令

#### 3.4.1 Linux WiFi 采集命令

```bash
# 读取 RSSI/噪声/链路质量
cat /proc/net/wireless

# 读取 TX/RX 字节和重试计数
iw dev <interface> station dump
```

#### 3.4.2 路由器 SSH 命令

```python
# CSI 数据获取
"iwlist scan | grep CSI"

# 路由器状态
"cat /proc/stat && free && iwconfig"

# CSI 监控配置
"iwconfig wlan0 channel 6 && echo 'CSI monitoring configured'"

# 健康检查
"echo 'ping' && echo 'pong'"
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件与源码映射

| 测试文件 | 被测源码 | 配置/依赖 |
|----------|----------|-----------|
| `test_csi_extractor*.py` | `v1/src/hardware/csi_extractor.py` | `CSIExtractor`, `ESP32CSIParser`, `RouterCSIParser`, `ESP32BinaryParser` |
| `test_csi_processor*.py` | `v1/src/core/csi_processor.py` | `CSIProcessor`, `CSIFeatures`, `HumanDetectionResult` |
| `test_phase_sanitizer*.py` | `v1/src/core/phase_sanitizer.py` | `PhaseSanitizer`, `PhaseSanitizationError` |
| `test_router_interface*.py` | `v1/src/hardware/router_interface.py` | `RouterInterface`, `RouterConnectionError` |
| `test_densepose_head.py` | `v1/src/models/densepose_head.py` | `DensePoseHead`, `DensePoseError` |
| `test_modality_translation.py` | `v1/src/models/modality_translation.py` | `ModalityTranslationNetwork`, `ModalityTranslationError` |
| `test_sensing.py` | `v1/src/sensing/*.py` | `rssi_collector`, `feature_extractor`, `classifier`, `backend` |
| `test_esp32_binary_parser.py` | `v1/src/hardware/csi_extractor.py` | `ESP32BinaryParser` (ADR-018) |

### 4.2 核心源码文件路径

```
v1/src/
├── hardware/
│   ├── csi_extractor.py      # CSI 数据采集器 (516 lines)
│   └── router_interface.py   # 路由器 SSH 接口 (241 lines)
├── core/
│   ├── csi_processor.py      # CSI 数据处理 (467 lines)
│   └── phase_sanitizer.py    # 相位数据清洗 (347 lines)
├── models/
│   ├── densepose_head.py     # DensePose 头部 (279 lines)
│   └── modality_translation.py # 模态转换网络 (301 lines)
└── sensing/
    ├── rssi_collector.py     # RSSI 采集器 (843 lines)
    ├── feature_extractor.py  # 特征提取器 (331 lines)
    ├── classifier.py         # 分类器 (201 lines)
    └── backend.py            # 感知后端 (165 lines)
```

### 4.3 测试关键路径

#### 4.3.1 CSI 提取器测试路径

```python
# 1. 配置验证路径
test_config_validation_*
  └── CSIExtractor._validate_config()
      └── 检查 required_fields: ['hardware_type', 'sampling_rate', 'buffer_size', 'timeout']

# 2. 连接管理路径
test_should_establish_connection_successfully
  └── CSIExtractor.connect()
      └── _establish_hardware_connection() [AsyncMock]
      └── is_connected = True

# 3. 数据提取路径
test_should_extract_csi_data_successfully
  └── CSIExtractor.extract_csi()
      ├── _read_raw_data() [AsyncMock]
      ├── parser.parse() → CSIData
      └── validate_csi_data() (if validation_enabled)

# 4. 流式传输路径
test_should_start_streaming_successfully
  └── CSIExtractor.start_streaming(callback)
      └── while is_streaming:
          ├── extract_csi()
          └── callback(csi_data)
```

#### 4.3.2 感知流水线测试路径

```python
# 完整流水线测试
test_full_pipeline
  └── CommodityBackend.get_result()
      ├── collector.get_samples(n)
      ├── extractor.extract(samples) → RssiFeatures
      │   ├── _compute_time_domain()
      │   ├── _compute_frequency_domain()
      │   └── _compute_change_points() [CUSUM]
      └── classifier.classify(features) → SensingResult
          └── MotionLevel: ABSENT/PRESENT_STILL/ACTIVE
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本要求 |
|------|------|----------|
| `pytest` | 测试框架 | >=7.0 |
| `pytest-asyncio` | 异步测试支持 | >=0.21 |
| `numpy` | 数值计算 | >=1.24 |
| `torch` | 深度学习模型测试 | >=2.0 |
| `scipy` | 信号处理 (FFT, 滤波) | >=1.10 |
| `asyncssh` | SSH 连接测试 (路由器) | >=2.13 |
| `paramiko` | SSH 客户端 (旧版测试) | >=3.0 |

### 5.2 内部模块依赖

```
tests/unit/test_csi_extractor.py
    └── src.hardware.csi_extractor
        ├── CSIData (dataclass)
        ├── CSIExtractor (主类)
        ├── ESP32CSIParser (ESP32 文本解析)
        ├── ESP32BinaryParser (ESP32 二进制解析, ADR-018)
        ├── RouterCSIParser (路由器解析)
        └── 异常类: CSIParseError, CSIValidationError, CSIExtractionError

tests/unit/test_sensing.py
    └── v1.src.sensing.rssi_collector
        ├── WifiSample
        ├── RingBuffer
        ├── LinuxWifiCollector
        ├── SimulatedCollector
        └── create_collector (工厂函数)
    └── v1.src.sensing.feature_extractor
        ├── RssiFeatures
        ├── RssiFeatureExtractor
        └── cusum_detect
    └── v1.src.sensing.classifier
        ├── MotionLevel (Enum)
        ├── PresenceClassifier
        └── SensingResult
    └── v1.src.sensing.backend
        ├── Capability (Enum)
        ├── SensingBackend (Protocol)
        └── CommodityBackend
```

### 5.3 Mock 依赖

测试中大量使用 Mock 隔离外部依赖：

```python
# SSH 连接 Mock
@patch('paramiko.SSHClient')
def test_connect_establishes_ssh_connection(self, mock_ssh_class):
    mock_ssh_class.return_value = mock_ssh_client
    ...

# 异步方法 Mock
with patch.object(extractor, '_establish_hardware_connection', new_callable=AsyncMock) as mock_conn:
    mock_conn.return_value = True
    ...

# 系统调用 Mock
@patch("v1.src.sensing.rssi_collector.os.path.exists", return_value=False)
def test_unavailable_when_proc_missing(self, mock_exists):
    ...
```

### 5.4 硬件依赖

| 硬件 | 接口 | 测试策略 |
|------|------|----------|
| ESP32 | UDP (端口 5005) | Mock UDP socket / 本地回环测试 |
| 路由器 (Atheros) | SSH (端口 22) | Mock asyncssh.connect |
| Linux WiFi | /proc/net/wireless | Mock 文件系统 |
| Windows WiFi | netsh wlan | Mock subprocess.run |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试代码风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **重复测试代码** | 中 | 多个 `test_csi_extractor_*.py` 文件存在大量重复测试逻辑，维护成本高 |
| **Mock 过度使用** | 低 | 部分测试完全依赖 Mock，可能无法发现真实集成问题 |
| **硬编码值** | 低 | 测试中使用硬编码的数值（如 56 subcarriers），与实际硬件可能不匹配 |
| **异步测试复杂度** | 中 | `asyncio` 测试模式复杂，容易出现事件循环问题 |
| **导入路径 hack** | 中 | 使用 `sys.path.insert` 和 `importlib.util` 动态导入，脆弱且难以维护 |

#### 6.1.2 被测代码风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **未实现功能** | 高 | `RouterCSIParser._parse_atheros_format()` 直接抛出 `CSIExtractionError` |
| **占位实现** | 中 | `CSIExtractor._establish_hardware_connection()` 返回 `True` 占位 |
| **硬编码带宽推断** | 低 | `ESP32BinaryParser` 基于子载波数推断带宽，可能不准确 |
| **线程安全** | 中 | `RingBuffer` 使用 threading.Lock，但未测试高并发场景 |
| **平台兼容性** | 中 | Windows/macOS 采集器依赖外部命令，可能因系统版本失效 |

### 6.2 边界条件

#### 6.2.1 已测试边界

- **空数据**: `test_should_handle_empty_data` - 验证空字节输入
- **无效 Magic**: `test_parse_invalid_magic` - ADR-018 帧校验
- **超时**: `test_udp_timeout` - UDP 读取超时处理
- **最大重试**: `test_extract_max_retries_exceeded` - 重试机制边界
- **缓冲区溢出**: `test_ring_buffer_overflow` - RingBuffer 满时行为
- **最小样本数**: `test_too_few_samples` - 少于 4 个样本的特征提取

#### 6.2.2 未充分测试边界

- **大数组性能**: 未测试大规模 CSI 矩阵（如 4x242）的处理性能
- **长时间运行**: 未测试数小时连续运行的内存泄漏
- **并发访问**: 未测试多线程同时访问采集器
- **网络抖动**: 未测试不稳定的 WiFi 连接场景

### 6.3 改进建议

#### 6.3.1 测试改进

1. **合并重复测试文件**
   ```python
   # 建议: 将 test_csi_extractor_*.py 合并为单一文件
   # 使用 pytest 的 parametrize 区分不同场景
   @pytest.mark.parametrize("parser_format", ["text", "binary"])
   ```

2. **增加集成测试**
   ```python
   # 建议: 添加使用真实 UDP socket 的集成测试
   @pytest.mark.integration
   async def test_extract_with_real_udp_socket():
       ...
   ```

3. **性能基准测试**
   ```python
   # 建议: 添加性能测试
   @pytest.mark.benchmark
   def test_preprocess_performance(benchmark):
       benchmark(csi_processor.preprocess_csi_data, sample_csi)
   ```

4. **模糊测试**
   ```python
   # 建议: 使用 hypothesis 进行模糊测试
   from hypothesis import given, strategies as st
   
   @given(st.binary(min_size=20, max_size=1000))
   def test_parse_never_crash(self, data):
       try:
           parser.parse(data)
       except CSIParseError:
           pass  # Expected for invalid data
   ```

#### 6.3.2 代码改进

1. **实现缺失功能**
   - 实现 `RouterCSIParser._parse_atheros_format()` 支持 Atheros CSI Tool 二进制格式
   - 实现 `CSIExtractor._establish_hardware_connection()` 的真实硬件连接

2. **配置化硬编码值**
   ```python
   # 当前
   if n_subcarriers <= 56:
       bandwidth = 20e6
   
   # 建议
   BANDWIDTH_MAP = {56: 20e6, 114: 40e6, 242: 80e6}
   bandwidth = BANDWIDTH_MAP.get(n_subcarriers, 20e6)
   ```

3. **增强错误信息**
   ```python
   # 当前
   raise CSIParseError("Failed to parse ESP32 data")
   
   # 建议
   raise CSIParseError(f"Failed to parse ESP32 data: {e}, raw_data_length={len(raw_data)}")
   ```

#### 6.3.3 架构改进

1. **统一导入方式**
   ```python
   # 当前: 动态导入 hack
   spec = importlib.util.spec_from_file_location(...)
   
   # 建议: 使用相对导入或 PYTHONPATH 配置
   from v1.src.hardware.csi_extractor import CSIExtractor
   ```

2. **抽象硬件接口**
   ```python
   # 建议: 定义 HardwareConnection Protocol
   class HardwareConnection(Protocol):
       async def connect(self) -> bool: ...
       async def disconnect(self) -> None: ...
       async def read(self) -> bytes: ...
   
   class UDPConnection:
       ...  # 实现 Protocol
   
   class SerialConnection:
       ...  # 实现 Protocol
   ```

3. **测试数据工厂**
   ```python
   # 建议: 使用工厂模式生成测试数据
   class CSIDataFactory:
       @staticmethod
       def create_valid() -> CSIData: ...
       
       @staticmethod
       def create_with_noise(snr_db: float) -> CSIData: ...
       
       @staticmethod
       def create_invalid_frequency() -> CSIData: ...
   ```

### 6.4 测试覆盖率分析

根据测试文件内容分析，各模块覆盖率估计：

| 模块 | 估计覆盖率 | 缺口 |
|------|-----------|------|
| `csi_extractor.py` | 85% | Atheros 解析、真实硬件连接 |
| `csi_processor.py` | 80% | 异常处理分支、大历史缓冲区 |
| `phase_sanitizer.py` | 85% | 小数组滤波边界 |
| `router_interface.py` | 75% | 真实 SSH 交互 |
| `densepose_head.py` | 80% | 大规模输入、GPU 相关 |
| `modality_translation.py` | 75% | Attention 权重可视化 |
| `sensing/*.py` | 85% | 真实硬件采集、长时间运行 |

---

## 7. 附录

### 7.1 测试标记说明

| 标记 | 含义 | 使用场景 |
|------|------|----------|
| `@pytest.mark.unit` | 单元测试 | 所有测试文件 |
| `@pytest.mark.tdd` | TDD 风格测试 | 行为描述测试 |
| `@pytest.mark.london` | London School TDD | Mock 交互测试 |
| `@pytest.mark.asyncio` | 异步测试 | 需要事件循环的测试 |
| `@pytest.mark.integration` | 集成测试 | 跨模块测试（建议添加） |
| `@pytest.mark.benchmark` | 性能测试 | 性能基准（建议添加） |

### 7.2 常用测试模式

```python
# 1. Arrange-Act-Assert 模式
def test_feature(self):
    # Arrange
    extractor = CSIExtractor(config)
    
    # Act
    result = extractor.extract()
    
    # Assert
    assert result is not None

# 2. Mock 验证模式
with patch.object(obj, 'method') as mock:
    obj.call_method()
    mock.assert_called_once_with(expected_args)

# 3. 异常测试模式
with pytest.raises(CSIParseError, match="expected message"):
    parser.parse(invalid_data)

# 4. Fixture 依赖模式
@pytest.fixture
def sample_data():
    return create_sample()

def test_with_fixture(self, sample_data):
    assert sample_data.is_valid()
```

### 7.3 运行测试命令

```bash
# 运行所有单元测试
cd /home/sansha/Github/RuView/v1
pytest tests/unit/ -v

# 运行特定测试文件
pytest tests/unit/test_csi_extractor.py -v

# 运行特定标记的测试
pytest tests/unit/ -m "tdd" -v

# 运行并生成覆盖率报告
pytest tests/unit/ --cov=src --cov-report=html

# 运行性能测试
pytest tests/unit/ --benchmark-only
```

---

*文档结束*
