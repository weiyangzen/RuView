# DIR v1 (Device Interface Router) 深度研究报告

## 研究范围说明

本研究聚焦于 WiFi-DensePose v1 项目中的 **DIR (Device Interface Router)** 组件，即设备接口路由器模块。该组件是系统的硬件抽象层核心，负责与 WiFi 路由器/设备进行通信、采集 CSI (Channel State Information) 数据，并为上层的姿态估计提供原始信号数据。

研究范围包括：
- 核心实现代码 (`v1/src/core/`, `v1/src/hardware/`)
- 服务层集成 (`v1/src/services/`)
- 配置与领域模型 (`v1/src/config/`)
- 测试套件 (`v1/tests/unit/`)
- 应用入口与生命周期管理 (`v1/src/app.py`, `v1/src/services/orchestrator.py`)

---

## 1. 场景与职责

### 1.1 系统定位

DIR (Device Interface Router) 是 WiFi-DensePose 系统的**硬件抽象层 (HAL)** 核心组件，承担以下关键职责：

| 职责层级 | 具体功能 |
|---------|---------|
| **设备连接管理** | 通过 SSH 与 WiFi 路由器建立安全连接，管理连接生命周期 |
| **CSI 数据采集** | 从路由器获取原始 CSI (Channel State Information) 数据 |
| **数据解析与验证** | 解析不同硬件格式（ESP32、Atheros 等）的 CSI 数据，验证数据完整性 |
| **信号预处理** | 相位解缠绕、异常值去除、平滑滤波等信号处理 |
| **特征提取** | 从原始 CSI 提取幅度、相位、多普勒频移等特征 |
| **人体检测** | 基于 CSI 特征进行人体存在检测 |

### 1.2 应用场景

```
┌─────────────────────────────────────────────────────────────────┐
│                        WiFi-DensePose System                     │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │   Web API   │    │  WebSocket  │    │   Pose Estimation   │  │
│  │   Layer     │◄──►│   Stream    │◄──►│      Engine         │  │
│  └─────────────┘    └─────────────┘    └─────────────────────┘  │
│           ▲                                        ▲              │
│           │                                        │              │
│  ┌────────┴────────────────────────────────────────┴────────┐    │
│  │              Service Orchestrator                        │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │    │
│  │  │   Health    │  │   Metrics   │  │  Stream Service │  │    │
│  │  │   Service   │  │   Service   │  │                 │  │    │
│  │  └─────────────┘  └─────────────┘  └─────────────────┘  │    │
│  └──────────────────────────────────────────────────────────┘    │
│           ▲                                        ▲              │
│           │         ┌──────────────────┐          │              │
│           └────────►│  Hardware Service │◄─────────┘              │
│                     │   (DIR Layer)     │                        │
│                     └──────────────────┘                        │
│           ▲                    ▲                    ▲            │
│           │                    │                    │            │
│  ┌────────┴────────┐  ┌────────┴────────┐  ┌────────┴────────┐   │
│  │  Router Interface│  │  CSI Extractor  │  │  CSI Processor  │   │
│  │  (SSH Client)    │  │  (Parser)       │  │  (Signal Proc)  │   │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘   │
│           ▲                                                       │
│           │ SSH / UDP                                             │
│  ┌────────┴──────────────────────────────────────────────────┐   │
│  │              WiFi Routers / ESP32 Devices                  │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐       │   │
│  │  │ Router 1│  │ Router 2│  │ ESP32-1 │  │ ESP32-2 │       │   │
│  │  │(Atheros)│  │(Atheros)│  │ (Binary)│  │ (Text)  │       │   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘       │   │
│  └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心组件架构

DIR 组件由以下核心模块构成：

1. **`RouterInterface`** (`v1/src/core/router_interface.py`): 路由器连接管理器
2. **`CSIExtractor`** (`v1/src/hardware/csi_extractor.py`): CSI 数据提取器
3. **`CSIProcessor`** (`v1/src/core/csi_processor.py`): CSI 数据处理器
4. **`PhaseSanitizer`** (`v1/src/core/phase_sanitizer.py`): 相位数据清洗器
5. **`HardwareService`** (`v1/src/services/hardware_service.py`): 硬件服务封装

---

## 2. 功能点目的

### 2.1 RouterInterface - 路由器接口

**目的**: 提供与 WiFi 路由器的安全 SSH 连接，执行远程命令并获取系统状态。

**核心功能**:
- 建立/断开 SSH 连接（支持重试机制）
- 执行远程命令（如 `iwlist scan`, `iwconfig`）
- 获取 CSI 数据（调用底层 CSI 提取器）
- 获取路由器状态（CPU、内存、WiFi 状态）
- 配置 CSI 监控参数（信道、带宽）
- 健康检查（ping-pong 测试）

### 2.2 CSIExtractor - CSI 数据提取器

**目的**: 从多种硬件设备解析原始 CSI 数据，统一输出结构化数据。

**支持的硬件格式**:
| 格式 | 描述 | 状态 |
|-----|------|------|
| ESP32 Text | ESP32 文本格式 CSI 数据 | ✅ 已实现 |
| ESP32 Binary | ADR-018 二进制帧格式 | ✅ 已实现 |
| Atheros | Atheros CSI Tool 二进制格式 | ⚠️ 待实现 |
| Router Generic | 通用路由器 CSI 格式 | ⚠️ 待实现 |

### 2.3 CSIProcessor - CSI 数据处理器

**目的**: 对原始 CSI 数据进行信号处理，提取可用于姿态估计的特征。

**处理流程**:
1. **预处理**: 噪声去除、加窗、归一化
2. **特征提取**: 幅度统计、相位差分、天线相关性、多普勒频移
3. **人体检测**: 基于运动模式分析的人体存在检测

### 2.4 PhaseSanitizer - 相位清洗器

**目的**: 解决 CSI 相位数据中的不连续、异常值和噪声问题。

**处理步骤**:
1. **相位解缠绕**: 消除 ±π 跳变（支持 numpy/scipy/custom 三种方法）
2. **异常值检测与插值**: 基于 Z-score 的异常值识别和线性插值
3. **平滑滤波**: 移动平均平滑
4. **低通滤波**: Butterworth 低通滤波去除高频噪声

---

## 3. 具体技术实现

### 3.1 关键数据结构与协议

#### 3.1.1 CSIData 数据类

```python
@dataclass
class CSIData:
    """CSI 测量数据结构"""
    timestamp: datetime          # 采集时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray           # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float            # 中心频率 (Hz)
    bandwidth: float            # 带宽 (Hz)
    num_subcarriers: int        # 子载波数量
    num_antennas: int           # 天线数量
    snr: float                  # 信噪比 (dB)
    metadata: Dict[str, Any]    # 元数据（设备ID、序列号等）
```

**文件位置**: `v1/src/hardware/csi_extractor.py:31-42`

#### 3.1.2 ESP32 二进制帧格式 (ADR-018)

```
偏移量  大小  字段
─────────────────────────────────────────
0       4     Magic: 0xC5110001 (小端)
4       1     Node ID
5       1     天线数量
6       2     子载波数量 (小端 u16)
8       4     频率 MHz (小端 u32)
12      4     序列号 (小端 u32)
16      1     RSSI (有符号 i8)
17      1     噪声基底 (有符号 i8)
18      2     保留
20      N*2   I/Q 数据对 (n_antennas * n_subcarriers * 2 bytes)
```

**文件位置**: `v1/src/hardware/csi_extractor.py:133-230`

#### 3.1.3 RouterInterface 配置结构

```python
@dataclass
class RouterConfig:
    router_id: str              # 路由器唯一标识
    host: str                   # IP 地址
    port: int = 22              # SSH 端口
    username: str = "admin"     # SSH 用户名
    password: str = ""          # SSH 密码
    interface: str = "wlan0"    # WiFi 接口名
    mock_mode: bool = False     # 模拟模式开关
```

**文件位置**: `v1/src/core/router_interface.py:19-46`

### 3.2 关键处理流程

#### 3.2.1 CSI 数据采集流程

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  HardwareService│────►│  RouterInterface│────►│   CSIExtractor  │
│   (数据收集循环) │     │   (SSH 连接)    │     │   (数据解析)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
         │                       │                       │
         │                       │                       ▼
         │                       │              ┌─────────────────┐
         │                       │              │   ESP32 Parser  │
         │                       │              │  /Router Parser │
         │                       │              └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  数据缓冲存储   │◄────│  统计信息更新   │◄────│   CSIData 输出  │
│ (recent_samples)│     │ (success/fail)  │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

**关键代码路径**:
- 数据收集循环: `v1/src/services/hardware_service.py:158-178`
- 路由器数据获取: `v1/src/core/router_interface.py:114-140`
- CSI 解析: `v1/src/hardware/csi_extractor.py:361-382`

#### 3.2.2 CSI 数据处理流水线

```
原始 CSI 数据
     │
     ▼
┌─────────────────┐
│  Preprocessing  │  噪声去除、加窗、归一化
│  (预处理)       │
└─────────────────┘
     │
     ▼
┌─────────────────┐
│ Feature         │  幅度特征、相位特征、
│ Extraction      │  相关性矩阵、多普勒频移
│ (特征提取)      │
└─────────────────┘
     │
     ▼
┌─────────────────┐
│ Human Detection │  运动模式分析、置信度计算、
│ (人体检测)      │  时间平滑
└─────────────────┘
     │
     ▼
人体检测结果 (HumanDetectionResult)
```

**关键代码路径**:
- 处理流水线: `v1/src/core/csi_processor.py:233-264`
- 特征提取: `v1/src/core/csi_processor.py:148-188`
- 人体检测: `v1/src/core/csi_processor.py:190-231`

#### 3.2.3 相位清洗流程

```
原始相位数据 (wrapped)
     │
     ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Phase Unwrap   │────►│ Outlier Removal │────►│ Phase Smoothing │
│  (相位解缠绕)   │     │ (异常值去除)    │     │ (相位平滑)      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
     ▲                                               │
     │                                               ▼
     │                                    ┌─────────────────┐
     │                                    │  Low-pass Filter│
     │                                    │  (低通滤波)     │
     │                                    └─────────────────┘
     │                                               │
     └───────────────────────────────────────────────┘
                    清洗后的相位数据
```

**关键代码路径**:
- 清洗流水线: `v1/src/core/phase_sanitizer.py:266-297`
- 相位解缠绕: `v1/src/core/phase_sanitizer.py:77-122`
- 异常值处理: `v1/src/core/phase_sanitizer.py:124-179`

### 3.3 命令与协议

#### 3.3.1 SSH 命令集

| 命令 | 用途 | 实现位置 |
|-----|------|---------|
| `iwlist scan \| grep CSI` | 获取 CSI 数据 | `router_interface.py:147` |
| `cat /proc/stat && free && iwconfig` | 获取系统状态 | `router_interface.py:162` |
| `iwconfig wlan0 channel {ch}` | 配置信道 | `router_interface.py:181` |
| `echo 'ping' && echo 'pong'` | 健康检查 | `router_interface.py:195` |

#### 3.3.2 UDP 数据接收协议

用于接收 ESP32 二进制 CSI 帧:

```python
# UDP 端点配置
host = config.get('aggregator_host', '0.0.0.0')
port = config.get('aggregator_port', 5005)

# 异步数据接收
asyncio.DatagramProtocol 实现
```

**文件位置**: `v1/src/hardware/csi_extractor.py:472-516`

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 行数 | 职责描述 |
|---------|------|---------|
| `v1/src/core/router_interface.py` | 294 | 路由器 SSH 连接管理 |
| `v1/src/hardware/csi_extractor.py` | 516 | CSI 数据提取与解析 |
| `v1/src/core/csi_processor.py` | 467 | CSI 信号处理与特征提取 |
| `v1/src/core/phase_sanitizer.py` | 347 | 相位数据清洗 |
| `v1/src/services/hardware_service.py` | 482 | 硬件服务封装与数据收集 |

### 4.2 配置与领域模型

| 文件路径 | 行数 | 职责描述 |
|---------|------|---------|
| `v1/src/config/settings.py` | 437 | 应用配置（含硬件相关配置） |
| `v1/src/config/domains.py` | 481 | 领域模型（RouterConfig、ZoneConfig 等） |

### 4.3 测试文件

| 文件路径 | 行数 | 测试类型 |
|---------|------|---------|
| `v1/tests/unit/test_router_interface_tdd.py` | 415 | RouterInterface TDD 测试 |
| `v1/tests/unit/test_csi_extractor_tdd_complete.py` | 23062 | CSIExtractor 完整 TDD 测试 |
| `v1/tests/unit/test_csi_processor_tdd.py` | 21300 | CSIProcessor TDD 测试 |
| `v1/tests/unit/test_phase_sanitizer_tdd.py` | 18800 | PhaseSanitizer TDD 测试 |
| `v1/tests/unit/test_esp32_binary_parser.py` | 6048 | ESP32 二进制解析器测试 |

### 4.4 关键类与方法索引

#### RouterInterface 类

```python
# v1/src/core/router_interface.py

class RouterInterface:
    def __init__(router_id, host, port, username, password, interface, mock_mode)
    async def connect() -> bool                    # 建立 SSH 连接
    async def disconnect() -> None                 # 断开连接
    async def reconnect() -> None                  # 重新连接
    async def get_csi_data() -> np.ndarray         # 获取 CSI 数据
    async def check_health() -> bool               # 健康检查
    async def get_status() -> Dict[str, Any]       # 获取状态
    async def configure_csi_collection(config) -> bool  # 配置 CSI 采集
    def get_metrics() -> Dict[str, Any]            # 获取指标
```

#### CSIExtractor 类

```python
# v1/src/hardware/csi_extractor.py

class CSIExtractor:
    def __init__(config, logger)
    async def connect() -> bool                    # 连接硬件
    async def disconnect() -> None                 # 断开硬件
    async def extract_csi() -> CSIData             # 提取 CSI 数据
    def validate_csi_data(csi_data) -> bool        # 验证数据
    async def start_streaming(callback) -> None    # 开始流式采集
    def stop_streaming() -> None                   # 停止流式采集
```

#### CSIProcessor 类

```python
# v1/src/core/csi_processor.py

class CSIProcessor:
    def __init__(config, logger)
    def preprocess_csi_data(csi_data) -> CSIData   # 预处理
    def extract_features(csi_data) -> CSIFeatures  # 特征提取
    def detect_human_presence(features) -> HumanDetectionResult  # 人体检测
    async def process_csi_data(csi_data) -> HumanDetectionResult  # 完整流水线
    def add_to_history(csi_data) -> None           # 添加到历史
```

#### PhaseSanitizer 类

```python
# v1/src/core/phase_sanitizer.py

class PhaseSanitizer:
    def __init__(config, logger)
    def unwrap_phase(phase_data) -> np.ndarray     # 相位解缠绕
    def remove_outliers(phase_data) -> np.ndarray  # 异常值去除
    def smooth_phase(phase_data) -> np.ndarray     # 相位平滑
    def filter_noise(phase_data) -> np.ndarray     # 噪声滤波
    def sanitize_phase(phase_data) -> np.ndarray   # 完整清洗流水线
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖库

| 库名 | 用途 | 关键使用位置 |
|-----|------|-------------|
| `asyncssh` | SSH 异步连接 | `router_interface.py` |
| `numpy` | 数值计算 | 所有处理模块 |
| `scipy.signal` | 信号处理（滤波、加窗） | `csi_processor.py`, `phase_sanitizer.py` |
| `scipy.fft` | 快速傅里叶变换 | `csi_processor.py` |

### 5.2 内部模块依赖

```
RouterInterface
    ├── CSIData (from csi_extractor)
    └── MockCSIGenerator (from testing.mock_csi_generator)

CSIExtractor
    └── CSIData (本地定义)

CSIProcessor
    └── CSIData (from hardware.csi_extractor)

PhaseSanitizer
    └── 无外部 CSI 依赖

HardwareService
    ├── RouterInterface (from core.router_interface)
    ├── Settings (from config.settings)
    └── DomainConfig (from config.domains)
```

### 5.3 与上层服务的交互

#### HardwareService 作为 DIR 的封装层

```python
# v1/src/services/hardware_service.py

class HardwareService:
    """硬件接口服务，封装 RouterInterface 等底层组件"""
    
    def __init__(self, settings: Settings, domain_config: DomainConfig):
        self.router_interfaces: Dict[str, RouterInterface] = {}
        # ...
    
    async def _initialize_routers(self):
        """从 DomainConfig 初始化所有路由器接口"""
        routers = self.domain_config.get_all_routers()
        for router_config in routers:
            router_interface = RouterInterface(
                router_id=router_config.router_id,
                host=router_config.ip_address,
                # ...
            )
            await router_interface.connect()
            self.router_interfaces[router_id] = router_interface
```

#### ServiceOrchestrator 生命周期管理

```python
# v1/src/services/orchestrator.py

class ServiceOrchestrator:
    async def _initialize_application_services(self):
        # 初始化硬件服务（包含 DIR 组件）
        self.hardware_service = get_hardware_service()
        await self.hardware_service.initialize()
```

### 5.4 配置依赖

**硬件相关配置项** (`v1/src/config/settings.py`):

```python
class Settings(BaseSettings):
    wifi_interface: str = "wlan0"                    # WiFi 接口名
    csi_buffer_size: int = 1000                      # CSI 缓冲区大小
    hardware_polling_interval: float = 0.1           # 硬件轮询间隔
    router_ssh_username: str = "admin"               # 路由器 SSH 用户名
    router_ssh_password: str = ""                    # 路由器 SSH 密码
    mock_hardware: bool = False                      # 模拟硬件模式
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 实现缺失风险

| 风险项 | 严重程度 | 描述 | 位置 |
|-------|---------|------|------|
| Atheros CSI 解析未实现 | 🔴 高 | Atheros CSI Tool 二进制格式解析器缺失 | `csi_extractor.py:259-274` |
| 真实 CSI 数据采集未实现 | 🔴 高 | `_collect_real_csi_data()` 直接抛出异常 | `router_interface.py:152-169` |
| 真实 CSI 解析未实现 | 🔴 高 | `_parse_csi_response()` 直接抛出异常 | `router_interface.py:201-222` |

#### 6.1.2 安全风险

| 风险项 | 严重程度 | 描述 |
|-------|---------|------|
| SSH 密码明文存储 | 🟡 中 | 路由器密码在配置中以明文形式存储 |
| 命令注入风险 | 🟡 中 | `configure_csi_monitoring` 中 channel 参数虽有校验但需持续审计 | `router_interface.py:177-186` |

#### 6.1.3 性能风险

| 风险项 | 严重程度 | 描述 |
|-------|---------|------|
| 内存泄漏风险 | 🟡 中 | `recent_samples` 缓冲区虽有限制但需监控 |
| UDP 数据丢失 | 🟡 中 | UDP 协议本身不保证可靠传输 |
| 阻塞操作 | 🟢 低 | 部分 scipy 操作可能阻塞事件循环 |

### 6.2 边界条件

#### 6.2.1 数据格式边界

```python
# ESP32 二进制帧大小限制
HEADER_SIZE = 20  # 字节
MAX_IQ_DATA = 242 * 4 * 2  # 最大子载波 * 最大天线 * 2(I/Q)

# 相位数据范围
phase_range = (-np.pi, np.pi)

# SNR 有效范围
snr_range = (-50, 50)  # dB
```

#### 6.2.2 配置边界

```python
# WiFi 信道范围
channel_range = (1, 196)

# 采样率限制
sampling_rate_min = 1  # Hz

# 缓冲区大小
buffer_size_max = 500  # CSI 历史记录
```

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **实现 Atheros CSI 解析器**
   ```python
   # 建议实现 AtherosCSIParser 类
   class AtherosCSIParser:
       """Parser for Atheros CSI Tool binary format"""
       def parse(self, raw_data: bytes) -> CSIData:
           # 参考 Atheros CSI Tool 文档实现
           pass
   ```

2. **实现真实 CSI 数据采集**
   - 完成 `_collect_real_csi_data()` 方法
   - 支持多种固件（Atheros CSI Tool、Nexmon CSI）
   - 添加硬件自动检测功能

3. **增强安全性**
   - 使用密钥管理服务存储 SSH 密码
   - 实现 SSH 密钥认证支持
   - 添加命令白名单机制

#### 6.3.2 中优先级改进

4. **性能优化**
   - 实现 CSI 数据压缩存储
   - 添加多线程/多进程信号处理
   - 优化 Doppler 特征提取算法（当前为 O(N)）

5. **可观测性增强**
   - 添加更多硬件指标（信号强度、噪声基底趋势）
   - 实现 CSI 数据质量评分
   - 添加硬件故障预测

6. **配置管理**
   - 支持动态路由器配置更新（热重载）
   - 实现路由器自动发现
   - 添加配置验证工具

#### 6.3.3 低优先级改进

7. **测试覆盖**
   - 增加硬件在环 (HIL) 测试
   - 添加性能基准测试
   - 实现模糊测试

8. **文档完善**
   - 添加硬件设置详细指南
   - 编写 CSI 数据格式规范
   - 提供故障排查手册

---

## 7. 附录

### 7.1 术语表

| 术语 | 解释 |
|-----|------|
| CSI | Channel State Information，信道状态信息 |
| DIR | Device Interface Router，设备接口路由器 |
| HAL | Hardware Abstraction Layer，硬件抽象层 |
| SSH | Secure Shell，安全外壳协议 |
| RSSI | Received Signal Strength Indicator，接收信号强度指示 |
| SNR | Signal-to-Noise Ratio，信噪比 |
| I/Q | In-phase/Quadrature，同相/正交分量 |
| OFDM | Orthogonal Frequency Division Multiplexing，正交频分复用 |
| TDD | Test-Driven Development，测试驱动开发 |

### 7.2 相关 ADR (Architecture Decision Records)

- **ADR-018**: ESP32 Binary CSI Frame Format
  - 定义了 ESP32 二进制 CSI 帧格式
  - Magic: 0xC5110001
  - 文件位置: `v1/src/hardware/csi_extractor.py:133-148`

### 7.3 测试执行命令

```bash
# 运行 RouterInterface 测试
cd /home/sansha/Github/RuView/v1
python -m pytest tests/unit/test_router_interface_tdd.py -v

# 运行 CSIExtractor 测试
python -m pytest tests/unit/test_csi_extractor_tdd_complete.py -v

# 运行 CSIProcessor 测试
python -m pytest tests/unit/test_csi_processor_tdd.py -v

# 运行 PhaseSanitizer 测试
python -m pytest tests/unit/test_phase_sanitizer_tdd.py -v

# 运行 ESP32 二进制解析器测试
python -m pytest tests/unit/test_esp32_binary_parser.py -v
```

---

*研究文档生成时间: 2026-04-05*  
*研究执行器: kimi*  
*模型: k2p5*
