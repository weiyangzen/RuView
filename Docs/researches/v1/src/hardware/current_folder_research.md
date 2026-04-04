# v1/src/hardware 深度研究文档

> 研究范围：`v1/src/hardware/` 目录及其依赖上下文
> 执行器：kimi (k2p5)
> 研究日期：2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/hardware/` 是 WiFi-DensePose 系统的**硬件抽象层 (HAL)**，负责与 WiFi 硬件设备（路由器、ESP32 节点）进行通信，提取 Channel State Information (CSI) 数据。CSI 数据是 WiFi 信号在传输过程中受到环境影响的物理层信息，可用于人体姿态估计。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **CSI 数据提取** | 从 ESP32 设备或 WiFi 路由器提取原始 CSI 数据 |
| **数据解析** | 支持多种 CSI 数据格式（ESP32 CSV、ESP32 Binary、Atheros） |
| **硬件连接管理** | 通过 SSH 连接路由器，管理连接生命周期 |
| **数据验证** | 验证 CSI 数据的完整性和有效性 |
| **流式数据接收** | 通过 UDP 接收 ESP32 发送的二进制 CSI 帧 |

### 1.3 系统架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 系统                       │
├─────────────────────────────────────────────────────────────┤
│  API Layer (FastAPI)                                         │
│    ├── src/api/routers/pose.py                               │
│    └── src/api/dependencies.py ←── 获取 HardwareService      │
├─────────────────────────────────────────────────────────────┤
│  Service Layer                                               │
│    ├── src/services/hardware_service.py ←── 硬件服务主入口   │
│    ├── src/services/pose_service.py                          │
│    └── src/core/router_interface.py ←── 核心路由器接口       │
├─────────────────────────────────────────────────────────────┤
│  Hardware Layer (本模块)                                     │
│    ├── src/hardware/csi_extractor.py ←── CSI 提取器          │
│    └── src/hardware/router_interface.py ←── SSH 路由器接口   │
├─────────────────────────────────────────────────────────────┤
│  Hardware Devices                                            │
│    ├── ESP32 CSI Nodes (UDP 二进制帧)                        │
│    └── WiFi Routers (Atheros/Nexmon firmware, SSH)           │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CSIExtractor - CSI 数据提取器

**文件**: `v1/src/hardware/csi_extractor.py` (516 行)

**目的**: 统一接口用于从多种硬件类型提取 CSI 数据，支持同步和异步操作模式。

**核心功能**:
- 多硬件类型支持：ESP32（CSV/Binary）、Router（Atheros）
- 可插拔解析器架构（Protocol 模式）
- UDP 数据接收（用于 ESP32 二进制模式）
- 数据验证和重试机制
- 流式数据模式（回调机制）

### 2.2 RouterInterface - SSH 路由器接口

**文件**: `v1/src/hardware/router_interface.py` (241 行)

**目的**: 通过 SSH 与 WiFi 路由器通信，执行 CSI 相关命令。

**核心功能**:
- SSH 连接管理（使用 `asyncssh` 库）
- 远程命令执行
- CSI 监控配置
- 路由器健康检查
- 连接重试机制

### 2.3 数据解析器

| 解析器 | 用途 | 数据格式 |
|--------|------|----------|
| `ESP32CSIParser` | ESP32 CSV 文本格式 | `CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amp],[phase]` |
| `ESP32BinaryParser` | ESP32 二进制帧格式 (ADR-018) | 20字节头部 + I/Q 数据 |
| `RouterCSIParser` | 路由器 CSI 格式 | Atheros CSI Tool 格式（未实现） |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSIData - CSI 数据容器

```python
@dataclass
class CSIData:
    timestamp: datetime          # 数据采集时间戳
    amplitude: np.ndarray        # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray            # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float             # 载波频率 (Hz)
    bandwidth: float             # 带宽 (Hz)
    num_subcarriers: int         # 子载波数量
    num_antennas: int            # 天线数量
    snr: float                   # 信噪比 (dB)
    metadata: Dict[str, Any]     # 元数据（设备ID、序列号等）
```

**关键设计决策**:
- 使用 NumPy 数组存储幅度/相位，支持高效的矩阵运算
- 元数据字典允许不同硬件类型存储特定信息
- 统一的数据结构便于下游处理器（CSIProcessor）处理

#### 3.1.2 ESP32 二进制帧格式 (ADR-018)

```
Offset  Size  Field                    Description
0       4     Magic (0xC5110001)       帧起始标识
4       1     Node ID                  节点标识
5       1     Number of antennas       天线数量
6       2     Number of subcarriers    子载波数量 (LE u16)
8       4     Frequency MHz            频率 (LE u32)
12      4     Sequence number          序列号 (LE u32)
16      1     RSSI                     信号强度 (i8)
17      1     Noise floor              噪声底 (i8)
18      2     Reserved                 保留
20      N*2   I/Q pairs                I/Q 数据对 (signed i8)
```

**解析代码** (`ESP32BinaryParser.parse`):
```python
# struct.unpack_from 解析头部
magic, node_id, n_antennas, n_subcarriers, freq_mhz, sequence, rssi_u8, noise_u8 = \
    struct.unpack_from(self.HEADER_FMT, raw_data, 0)

# 计算幅度和相位
i_vals = np.array(iq_raw[0::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
q_vals = np.array(iq_raw[1::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
amplitude = np.sqrt(i_vals ** 2 + q_vals ** 2)
phase = np.arctan2(q_vals, i_vals)
```

### 3.2 关键流程

#### 3.2.1 CSI 数据提取流程

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐     ┌─────────────┐
│   connect   │────▶│ _read_raw_   │────▶│ parser.parse│────▶│   validate  │
│             │     │    data      │     │             │     │  _csi_data  │
└─────────────┘     └──────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │                   │
       ▼                   ▼                   ▼                   ▼
  建立硬件连接      读取原始字节数据      解析为 CSIData      验证数据有效性
  (UDP/SSH)         (异步 I/O)          (格式转换)          (范围检查)
```

#### 3.2.2 UDP 数据接收流程

```python
async def _read_udp_data(self) -> bytes:
    # 创建 UDP 端点
    transport, protocol = await loop.create_datagram_endpoint(
        lambda: _UdpProtocol(self._udp_future),
        local_addr=(host, port),
    )
    
    # 等待数据包（带超时）
    data = await asyncio.wait_for(self._udp_future, timeout=self.timeout)
    
    # 重置 future 用于下一次读取
    self._udp_future = loop.create_future()
    return data
```

**设计要点**:
- 使用 `asyncio.DatagramProtocol` 实现异步 UDP 接收
- 超时机制防止无限等待
- Future 复用模式支持连续读取

### 3.3 配置参数

#### 3.3.1 CSIExtractor 配置

```python
config = {
    'hardware_type': 'esp32',          # 硬件类型: esp32 | router
    'parser_format': 'binary',          # 解析格式: text | binary
    'sampling_rate': 1000,              # 采样率 (Hz)
    'buffer_size': 2048,                # 缓冲区大小
    'timeout': 2.0,                     # 超时时间 (秒)
    'retry_attempts': 3,                # 重试次数
    'validation_enabled': True,         # 是否启用验证
    'aggregator_host': '0.0.0.0',       # UDP 监听地址
    'aggregator_port': 5005,            # UDP 监听端口
}
```

#### 3.3.2 RouterInterface 配置

```python
config = {
    'host': '192.168.1.1',              # 路由器 IP
    'port': 22,                         # SSH 端口
    'username': 'admin',                # SSH 用户名
    'password': 'password',             # SSH 密码
    'command_timeout': 30,              # 命令超时
    'connection_timeout': 10,           # 连接超时
    'max_retries': 3,                   # 最大重试次数
    'retry_delay': 1.0,                 # 重试间隔
}
```

### 3.4 异常处理体系

```python
# 解析异常
class CSIParseError(Exception):      # 数据格式错误
class CSIValidationError(Exception):  # 数据验证失败
class CSIExtractionError(Exception):  # 提取过程错误

# 连接异常
class RouterConnectionError(Exception):  # 路由器连接错误
```

**错误处理策略**:
- 重试机制：临时失败（如网络抖动）自动重试
- 明确错误信息：指导用户如何修复问题
- 不返回虚假数据：真实硬件数据不可得时抛出异常

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 行数 | 核心类/函数 | 职责 |
|----------|------|-------------|------|
| `v1/src/hardware/csi_extractor.py` | 516 | `CSIExtractor`, `ESP32BinaryParser`, `ESP32CSIParser` | CSI 提取和解析 |
| `v1/src/hardware/router_interface.py` | 241 | `RouterInterface` | SSH 路由器通信 |
| `v1/src/hardware/__init__.py` | 1 | - | 模块标识 |
| `v1/src/core/router_interface.py` | 294 | `RouterInterface` | 核心路由器接口（被 HardwareService 使用） |
| `v1/src/services/hardware_service.py` | 482 | `HardwareService` | 硬件服务（调用方） |

### 4.2 测试文件清单

| 文件路径 | 行数 | 测试内容 |
|----------|------|----------|
| `v1/tests/unit/test_csi_extractor.py` | 264 | CSI 提取器单元测试 |
| `v1/tests/unit/test_router_interface.py` | 244 | 路由器接口单元测试 |
| `v1/tests/unit/test_esp32_binary_parser.py` | 206 | ESP32 二进制解析器测试 |
| `v1/tests/integration/test_hardware_integration.py` | 663 | 硬件集成测试 |
| `v1/tests/mocks/hardware_mocks.py` | 712 | 硬件模拟（MockWiFiRouter, MockRouterNetwork） |

### 4.3 关键代码路径

#### 4.3.1 CSI 数据提取路径

```
调用入口:
  src/services/hardware_service.py::HardwareService._collect_data_from_routers()
    └── src/core/router_interface.py::RouterInterface.get_csi_data()
        └── src/hardware/csi_extractor.py::CSIExtractor.extract_csi()
            ├── _read_raw_data() / _read_udp_data()
            ├── parser.parse() (ESP32BinaryParser/ESP32CSIParser)
            └── validate_csi_data()
```

#### 4.3.2 配置加载路径

```
src/config/settings.py::Settings
  ├── wifi_interface: str = "wlan0"
  ├── csi_buffer_size: int = 1000
  ├── hardware_polling_interval: float = 0.1
  ├── router_ssh_username: str = "admin"
  └── mock_hardware: bool = False

src/config/domains.py::DomainConfig
  └── RouterConfig (硬件类型、CSI 设置、位置信息)
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
v1/src/hardware/
├── 依赖 src/core/router_interface.py (被 hardware_service 使用)
├── 依赖 src/config/settings.py (配置)
├── 依赖 src/config/domains.py (路由器配置)
└── 被以下模块依赖:
    ├── src/services/hardware_service.py
    ├── src/core/csi_processor.py (CSIData 结构)
    ├── src/api/dependencies.py (HardwareService)
    └── src/api/main.py
```

### 5.2 外部依赖

| 依赖包 | 用途 | 版本要求 |
|--------|------|----------|
| `numpy` | 矩阵运算、CSI 数据处理 | >=1.20 |
| `asyncssh` | SSH 异步连接路由器 | - |
| `scipy` | 信号处理（CSIProcessor 使用） | - |
| `asyncio` | 异步 I/O | Python 内置 |
| `struct` | 二进制数据解析 | Python 内置 |

### 5.3 硬件交互协议

#### 5.3.1 ESP32 二进制协议 (UDP)

- **传输层**: UDP
- **端口**: 可配置（默认 5005）
- **数据格式**: ADR-018 二进制帧
- **速率**: 取决于 ESP32 固件配置（通常 100-1000 Hz）

#### 5.3.2 路由器 SSH 协议

- **传输层**: SSH (TCP 22)
- **认证**: 用户名/密码
- **命令**: `iwlist`, `iwconfig`, `cat /proc/stat`
- **限制**: Atheros CSI 格式解析未实现

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| **Atheros CSI 未实现** | 高 | `RouterCSIParser._parse_atheros_format()` 始终抛出 `CSIExtractionError` |
| **SSH 依赖问题** | 中 | `router_interface.py` 使用 `asyncssh`，但测试使用 `paramiko`，存在不一致 |
| **UDP 无连接状态** | 中 | UDP 模式无法确认 ESP32 是否在线，只能依赖超时 |
| **单线程 UDP 接收** | 低 | 当前实现每个提取器只能绑定一个 UDP 端口 |

### 6.2 边界条件

```python
# CSI 数据验证边界 (CSIExtractor.validate_csi_data)
SNR 有效范围: [-50, 50] dB
频率必须: > 0
带宽必须: > 0
子载波数量必须: > 0
天线数量必须: > 0

# 配置验证边界
采样率必须: > 0
缓冲区大小必须: > 0
超时时间必须: > 0
WiFi 信道范围: [1, 196]
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现 Atheros CSI 解析器**
   - 当前 `RouterCSIParser` 无法解析真实路由器数据
   - 需要实现 Atheros CSI Tool 二进制格式解析

2. **统一 SSH 库**
   - `router_interface.py` 使用 `asyncssh`
   - 测试使用 `paramiko`
   - 建议统一为 `asyncssh` 以支持异步

3. **添加硬件自动发现**
   - 当前需要手动配置路由器 IP
   - 可考虑 mDNS/Bonjour 自动发现 ESP32 节点

#### 6.3.2 中优先级

4. **支持多 ESP32 节点**
   - 当前 UDP 接收绑定单一端口
   - 建议支持多节点数据聚合

5. **添加 CSI 数据压缩**
   - CSI 数据量大（1000 Hz × 56 子载波 × 3 天线）
   - 可考虑实时压缩存储

6. **硬件健康监控增强**
   - 当前仅检查连接状态
   - 可添加信号质量、温度、丢包率监控

#### 6.3.3 低优先级

7. **支持更多硬件类型**
   - Intel 5300 CSI
   - Nexmon (Broadcom)
   - Qualcomm Atheros 系列

8. **CSI 数据校准**
   - 多设备时钟同步
   - 相位偏移校准

### 6.4 测试覆盖率建议

当前测试存在 "should_fail_initially" 模式，表明采用 TDD 方式开发。建议：

1. 补充 ESP32 CSV 格式解析测试
2. 添加大流量 UDP 接收压力测试
3. 添加长时间运行稳定性测试
4. 模拟网络分区、丢包等异常场景

---

## 7. 附录

### 7.1 配置文件示例

```python
# ESP32 二进制模式配置
esp32_binary_config = {
    'hardware_type': 'esp32',
    'parser_format': 'binary',
    'sampling_rate': 1000,
    'buffer_size': 2048,
    'timeout': 2.0,
    'retry_attempts': 3,
    'aggregator_host': '0.0.0.0',
    'aggregator_port': 5005,
}

# 路由器 SSH 配置
router_config = {
    'hardware_type': 'router',
    'sampling_rate': 100,
    'buffer_size': 1024,
    'timeout': 30,
    'host': '192.168.1.1',
    'port': 22,
    'username': 'admin',
    'password': 'password',
}
```

### 7.2 相关 ADR

- **ADR-018**: ESP32 二进制 CSI 帧格式规范
  - 定义了 `ESP32BinaryParser` 使用的二进制协议
  - Magic: `0xC5110001`
  - 20 字节固定头部 + I/Q 数据

---

*文档结束*
