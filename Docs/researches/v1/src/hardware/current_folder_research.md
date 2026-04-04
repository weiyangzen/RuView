# v1/src/hardware 深度研究文档

**研究范围**: `v1/src/hardware/` 目录及其上下文依赖  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/hardware/` 是 WiFi-DensePose 系统的**硬件抽象层 (HAL)**，负责与物理 WiFi 设备（路由器、ESP32 节点）通信，提取 **CSI (Channel State Information)** 数据。CSI 是 WiFi 信号在传播过程中的信道状态信息，包含幅度和相位数据，是后续人体姿态估计的原始输入。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| CSI 数据提取 | 从 ESP32 节点或路由器获取原始 CSI 数据 |
| 数据解析 | 支持多种格式：ESP32 文本格式、ADR-018 二进制格式、Atheros 路由器格式 |
| 硬件连接管理 | SSH 连接路由器、UDP 接收 ESP32 数据、连接状态维护 |
| 数据验证 | 验证 CSI 数据的完整性、合理性（频率、带宽、SNR 等） |
| 流式采集 | 支持持续流式 CSI 数据采集 |

### 1.3 系统架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose System                    │
├─────────────────────────────────────────────────────────────┤
│  API Layer (FastAPI)                                        │
│    └── pose_service.py → 调用硬件服务                        │
├─────────────────────────────────────────────────────────────┤
│  Service Layer                                               │
│    └── hardware_service.py → 管理多个路由器接口              │
├─────────────────────────────────────────────────────────────┤
│  Core Layer                                                  │
│    └── csi_processor.py → 处理 CSIData                      │
├─────────────────────────────────────────────────────────────┤
│  Hardware Layer (本模块)                                      │
│    ├── csi_extractor.py → CSIExtractor, CSIData             │
│    └── router_interface.py → RouterInterface (SSH)          │
├─────────────────────────────────────────────────────────────┤
│  Firmware Layer (ESP32)                                      │
│    └── csi_collector.c → ADR-018 二进制帧格式               │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CSI 数据提取器 (`csi_extractor.py`)

#### 2.1.1 CSIData 数据类
```python
@dataclass
class CSIData:
    timestamp: datetime      # UTC 时间戳
    amplitude: np.ndarray    # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray        # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float         # 载波频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量
    num_antennas: int        # 天线数量
    snr: float               # 信噪比 (dB)
    metadata: Dict[str, Any] # 元数据（源设备、序列号等）
```

**设计目的**: 统一不同硬件源的 CSI 数据格式，为下游处理提供标准接口。

#### 2.1.2 CSIExtractor 主类

**核心功能**:
- **连接管理**: `connect()` / `disconnect()` - 建立/断开硬件连接
- **数据提取**: `extract_csi()` - 单次采集 CSI 数据
- **流式采集**: `start_streaming()` / `stop_streaming()` - 持续采集
- **数据验证**: `validate_csi_data()` - 验证数据有效性

**配置参数**:
```python
config = {
    'hardware_type': 'esp32',      # 或 'router'
    'parser_format': 'binary',     # 或 'text' (默认)
    'sampling_rate': 100,          # 采样率 (Hz)
    'buffer_size': 1024,           # 缓冲区大小
    'timeout': 5.0,                # 超时时间 (秒)
    'validation_enabled': True,    # 是否启用验证
    'retry_attempts': 3,           # 重试次数
    'aggregator_host': '0.0.0.0',  # UDP 接收地址
    'aggregator_port': 5005,       # UDP 端口
}
```

#### 2.1.3 解析器体系

| 解析器 | 用途 | 输入格式 |
|--------|------|----------|
| `ESP32CSIParser` | 解析 ESP32 文本格式 | `CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amp],[phase]` |
| `ESP32BinaryParser` | 解析 ADR-018 二进制帧 | 20字节头部 + I/Q 数据 (Magic: 0xC5110001) |
| `RouterCSIParser` | 解析路由器 CSI 格式 | Atheros CSI Tool 格式（未完全实现） |

### 2.2 路由器接口 (`router_interface.py`)

#### 2.2.1 RouterInterface 类

**功能**: 通过 SSH 连接到 WiFi 路由器，执行命令获取 CSI 数据。

**关键方法**:
- `connect()` - 建立 SSH 连接 (使用 `asyncssh` 库)
- `execute_command()` - 执行远程命令
- `get_csi_data()` - 获取 CSI 数据
- `configure_csi_monitoring()` - 配置 CSI 监控参数（信道等）
- `health_check()` - 健康检查

**配置参数**:
```python
config = {
    'host': '192.168.1.1',
    'port': 22,
    'username': 'admin',
    'password': 'password',
    'command_timeout': 30,
    'connection_timeout': 10,
    'max_retries': 3,
    'retry_delay': 1.0,
}
```

---

## 3. 具体技术实现

### 3.1 ADR-018 二进制帧协议

#### 3.1.1 帧格式定义

```c
// firmware/esp32-csi-node/main/csi_collector.h
#define CSI_MAGIC        0xC5110001
#define CSI_HEADER_SIZE  20
#define CSI_MAX_FRAME_SIZE (CSI_HEADER_SIZE + 4 * 256 * 2)
```

**帧结构** (20字节头部 + 变长 I/Q 数据):

| 偏移 | 大小 | 字段 | 说明 |
|------|------|------|------|
| 0 | 4 | Magic | 0xC5110001 (Little Endian) |
| 4 | 1 | Node ID | ESP32 节点标识 |
| 5 | 1 | Num Antennas | 天线数量 |
| 6 | 2 | Num Subcarriers | 子载波数量 (LE u16) |
| 8 | 4 | Frequency MHz | 频率 (LE u32) |
| 12 | 4 | Sequence Number | 序列号 (LE u32) |
| 16 | 1 | RSSI | 信号强度 (i8, dBm) |
| 17 | 1 | Noise Floor | 噪声底 (i8, dBm) |
| 18 | 2 | Reserved | 保留 |
| 20 | N*2 | I/Q Pairs | n_antennas * n_subcarriers * 2 bytes |

#### 3.1.2 Python 解析实现

```python
# v1/src/hardware/csi_extractor.py:133-231
class ESP32BinaryParser:
    MAGIC = 0xC5110001
    HEADER_SIZE = 20
    HEADER_FMT = '<IBBHIIBB2x'  # magic, node_id, n_ant, n_sc, freq, seq, rssi, noise

    def parse(self, raw_data: bytes) -> CSIData:
        # 1. 验证帧长度
        if len(raw_data) < self.HEADER_SIZE:
            raise CSIParseError(f"Frame too short: need {self.HEADER_SIZE} bytes")
        
        # 2. 解包头部
        magic, node_id, n_antennas, n_subcarriers, freq_mhz, sequence, rssi_u8, noise_u8 = \
            struct.unpack_from(self.HEADER_FMT, raw_data, 0)
        
        # 3. 验证 Magic
        if magic != self.MAGIC:
            raise CSIParseError(f"Invalid magic: expected 0x{self.MAGIC:08X}, got 0x{magic:08X}")
        
        # 4. 转换有符号字节
        rssi = rssi_u8 if rssi_u8 < 128 else rssi_u8 - 256
        noise_floor = noise_u8 if noise_u8 < 128 else noise_u8 - 256
        
        # 5. 解析 I/Q 数据
        iq_count = n_antennas * n_subcarriers
        iq_raw = struct.unpack_from(f'<{iq_count * 2}b', raw_data, self.HEADER_SIZE)
        i_vals = np.array(iq_raw[0::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
        q_vals = np.array(iq_raw[1::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
        
        # 6. 计算幅度和相位
        amplitude = np.sqrt(i_vals ** 2 + q_vals ** 2)
        phase = np.arctan2(q_vals, i_vals)
        
        # 7. 推断带宽
        if n_subcarriers <= 56:
            bandwidth = 20e6
        elif n_subcarriers <= 114:
            bandwidth = 40e6
        elif n_subcarriers <= 242:
            bandwidth = 80e6
        else:
            bandwidth = 160e6
        
        return CSIData(...)
```

### 3.2 UDP 数据接收机制

#### 3.2.1 异步 UDP 接收

```python
# v1/src/hardware/csi_extractor.py:472-516
async def _read_udp_data(self) -> bytes:
    """Read a single UDP packet from the aggregator."""
    host = self.config.get('aggregator_host', '0.0.0.0')
    port = self.config.get('aggregator_port', 5005)
    
    loop = asyncio.get_event_loop()
    
    # 创建 UDP endpoint（缓存 transport 避免重复创建）
    if not hasattr(self, '_udp_transport'):
        self._udp_future: asyncio.Future = loop.create_future()
        
        class _UdpProtocol(asyncio.DatagramProtocol):
            def datagram_received(self, data, addr):
                if not self._future.done():
                    self._future.set_result(data)
            
            def error_received(self, exc):
                if not self._future.done():
                    self._future.set_exception(exc)
        
        transport, protocol = await loop.create_datagram_endpoint(
            lambda: _UdpProtocol(self._udp_future),
            local_addr=(host, port),
        )
        self._udp_transport = transport
        self._udp_protocol = protocol
    
    try:
        data = await asyncio.wait_for(self._udp_future, timeout=self.timeout)
        # 重置 future 用于下一次读取
        self._udp_future = loop.create_future()
        self._udp_protocol._future = self._udp_future
        return data
    except asyncio.TimeoutError:
        raise CSIExtractionError(f"UDP read timed out after {self.timeout}s")
```

### 3.3 数据验证逻辑

```python
# v1/src/hardware/csi_extractor.py:391-424
def validate_csi_data(self, csi_data: CSIData) -> bool:
    """Validate CSI data structure and values."""
    if csi_data.amplitude.size == 0:
        raise CSIValidationError("Empty amplitude data")
    
    if csi_data.phase.size == 0:
        raise CSIValidationError("Empty phase data")
    
    if csi_data.frequency <= 0:
        raise CSIValidationError("Invalid frequency")
    
    if csi_data.bandwidth <= 0:
        raise CSIValidationError("Invalid bandwidth")
    
    if csi_data.num_subcarriers <= 0:
        raise CSIValidationError("Invalid number of subcarriers")
    
    if csi_data.num_antennas <= 0:
        raise CSIValidationError("Invalid number of antennas")
    
    if csi_data.snr < -50 or csi_data.snr > 50:  # 合理 SNR 范围
        raise CSIValidationError("Invalid SNR value")
    
    return True
```

### 3.4 重试机制

```python
# v1/src/hardware/csi_extractor.py:361-389
async def extract_csi(self) -> CSIData:
    if not self.is_connected:
        raise CSIParseError("Not connected to hardware")
    
    # 重试机制应对临时故障
    for attempt in range(self.retry_attempts):
        try:
            raw_data = await self._read_raw_data()
            csi_data = self.parser.parse(raw_data)
            
            if self.validation_enabled:
                self.validate_csi_data(csi_data)
            
            return csi_data
            
        except ConnectionError as e:
            if attempt < self.retry_attempts - 1:
                self.logger.warning(f"Extraction attempt {attempt + 1} failed, retrying: {e}")
                await asyncio.sleep(0.1)  # 短暂延迟后重试
            else:
                raise CSIParseError(f"Extraction failed after {self.retry_attempts} attempts: {e}")
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件路径 | 行数 | 说明 |
|----------|------|------|
| `v1/src/hardware/__init__.py` | 1 | 模块初始化，仅包含 docstring |
| `v1/src/hardware/csi_extractor.py` | 516 | CSI 提取器核心实现 |
| `v1/src/hardware/router_interface.py` | 241 | SSH 路由器接口 |

### 4.2 关键类与函数

#### CSI 提取器 (`csi_extractor.py`)

| 类/函数 | 行号 | 功能 |
|---------|------|------|
| `CSIData` | 31-42 | CSI 数据数据结构 |
| `CSIParseError` | 12-14 | 解析异常 |
| `CSIValidationError` | 17-19 | 验证异常 |
| `CSIExtractionError` | 22-28 | 提取异常 |
| `CSIParser` (Protocol) | 45-50 | 解析器协议 |
| `ESP32CSIParser` | 53-130 | ESP32 文本格式解析器 |
| `ESP32BinaryParser` | 133-231 | ADR-018 二进制解析器 |
| `RouterCSIParser` | 233-274 | 路由器格式解析器 |
| `CSIExtractor` | 277-516 | 主提取器类 |
| `CSIExtractor.__init__` | 280-314 | 初始化，创建解析器 |
| `CSIExtractor.connect` | 340-353 | 建立连接 |
| `CSIExtractor.extract_csi` | 361-389 | 提取 CSI 数据 |
| `CSIExtractor.validate_csi_data` | 391-424 | 验证数据 |
| `CSIExtractor.start_streaming` | 426-442 | 流式采集 |
| `CSIExtractor._read_udp_data` | 472-516 | UDP 数据接收 |

#### 路由器接口 (`router_interface.py`)

| 类/函数 | 行号 | 功能 |
|---------|------|------|
| `RouterConnectionError` | 17-19 | 连接异常 |
| `RouterInterface` | 22-241 | SSH 路由器接口 |
| `RouterInterface.__init__` | 25-52 | 初始化 |
| `RouterInterface.connect` | 72-93 | SSH 连接 |
| `RouterInterface.execute_command` | 103-135 | 执行命令 |
| `RouterInterface.get_csi_data` | 137-150 | 获取 CSI 数据 |
| `RouterInterface.configure_csi_monitoring` | 167-186 | 配置监控 |
| `RouterInterface.health_check` | 188-199 | 健康检查 |

### 4.3 调用链路

#### 链路 1: 通过 HardwareService 获取 CSI

```
api/routers/pose.py:20
  → services/hardware_service.py:HardwareService
    → src/core/router_interface.py:RouterInterface
      → src/hardware/csi_extractor.py:CSIData (返回类型)
```

#### 链路 2: CSI 处理流程

```
services/hardware_service.py:_collect_data_from_routers()
  → core/router_interface.py:get_csi_data()
    → (mock_mode) → testing/mock_csi_generator.py:MockCSIGenerator
    → (real) → [未实现，抛出 RuntimeError]
  → core/csi_processor.py:process_csi_data()
    → hardware/csi_extractor.py:CSIData (输入类型)
```

#### 链路 3: ESP32 UDP 数据采集

```
hardware/csi_extractor.py:CSIExtractor.extract_csi()
  → _read_raw_data()
    → _read_udp_data() (当 parser_format='binary')
      → asyncio.DatagramProtocol
      → ESP32BinaryParser.parse()
        → CSIData
```

---

## 5. 依赖与外部交互

### 5.1 Python 依赖

| 依赖包 | 用途 | 版本要求 |
|--------|------|----------|
| `numpy` | 矩阵运算、CSI 数据处理 | >=1.20 |
| `asyncssh` | SSH 连接路由器 | >=2.0 |
| `scipy` | 信号处理 (csi_processor 使用) | >=1.7 |

### 5.2 内部模块依赖

```
v1/src/hardware/
├── __init__.py
├── csi_extractor.py
│   └── 依赖: numpy, asyncio, struct, datetime, typing, dataclasses, logging
└── router_interface.py
    ├── 依赖: asyncio, asyncssh, numpy, datetime
    └── 导入: src.hardware.csi_extractor.CSIData

被依赖方:
├── v1/src/services/hardware_service.py → 使用 CSIExtractor, RouterInterface
├── v1/src/core/csi_processor.py → 使用 CSIData 作为输入
├── v1/src/core/router_interface.py → 独立的 RouterInterface (同名但不同实现)
└── v1/tests/ → 各类测试文件
```

### 5.3 固件交互

| 固件文件 | 交互方式 | 说明 |
|----------|----------|------|
| `firmware/esp32-csi-node/main/csi_collector.c` | UDP 数据报 | 发送 ADR-018 二进制帧 |
| `firmware/esp32-csi-node/main/stream_sender.c` | UDP Socket | 管理 UDP 发送 |
| `firmware/esp32-csi-node/main/csi_collector.h` | 协议定义 | Magic、帧结构常量 |

**数据流**:
```
ESP32 CSI 回调 (wifi_csi_callback)
  → csi_serialize_frame() → ADR-018 二进制帧
    → stream_sender_send() → UDP 发送
      → Python CSIExtractor._read_udp_data() → 接收
        → ESP32BinaryParser.parse() → CSIData
```

### 5.4 配置依赖

```python
# v1/src/config/settings.py (76-81行)
# 硬件相关配置
wifi_interface: str = Field(default="wlan0")
csi_buffer_size: int = Field(default=1000)
hardware_polling_interval: float = Field(default=0.1)
router_ssh_username: str = Field(default="admin")
router_ssh_password: str = Field(default="")
mock_hardware: bool = Field(default=False)  # 开发模式
```

```python
# v1/src/config/domains.py (85-149行)
# RouterConfig 数据类
@dataclass
class RouterConfig:
    router_id: str
    ip_address: str
    mac_address: str
    interface: str = "wlan0"
    channel: int = 6
    frequency: float = 2.4  # GHz
    csi_enabled: bool = True
    csi_rate: int = 100  # Hz
    csi_subcarriers: int = 56
    antenna_count: int = 3
    # ... 其他字段
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: 真实硬件支持不完整

**问题**: 
- `RouterInterface._parse_csi_response()` 和 `_collect_real_csi_data()` 抛出 `NotImplementedError`
- Atheros CSI 格式解析未实现

**代码证据**:
```python
# router_interface.py:201-222
def _parse_csi_response(self, response: str) -> CSIData:
    raise RouterConnectionError(
        "Real CSI data parsing from router responses is not yet implemented. "
        "Collecting CSI data from a router requires: "
        "(1) a router with CSI-capable firmware..."
    )
```

**影响**: 生产环境必须使用 ESP32 或 mock 模式。

#### 风险 2: SSH 安全凭证管理

**问题**: 路由器密码以明文形式存储在配置中。

**代码位置**: `router_interface.py:44`

**建议**: 使用密钥认证或环境变量注入，避免硬编码密码。

#### 风险 3: UDP 数据丢失

**问题**: 
- UDP 是无连接协议，不保证送达
- 高速率 CSI 数据（1000Hz）可能导致丢包
- 缺乏丢包检测和重传机制

**代码位置**: `csi_extractor.py:472-516`

#### 风险 4: 单点故障

**问题**: `CSIExtractor` 只连接单个 UDP 端口，没有负载均衡或故障转移。

### 6.2 边界条件

| 边界 | 当前处理 | 潜在问题 |
|------|----------|----------|
| 空数据 | 抛出 `CSIParseError` | 正常 |
| 超时 | 抛出 `CSIExtractionError` | 正常 |
| 无效 Magic | 抛出 `CSIParseError` | 正常 |
| SNR 超出范围 (-50~50) | 抛出 `CSIValidationError` | 范围可能过于严格 |
| 重试耗尽 | 抛出 `CSIParseError` | 正常 |
| 连接断开 | 返回 `False` | 需要上层重连逻辑 |

### 6.3 改进建议

#### 建议 1: 实现完整的路由器 CSI 支持

**优先级**: 高

**实现方案**:
1. 集成 Atheros CSI Tool 的解析器
2. 支持 Nexmon CSI 固件
3. 实现二进制格式解析

```python
# 建议添加
class AtherosCSIParser:
    """Parser for Atheros CSI Tool binary format."""
    def parse(self, raw_data: bytes) -> CSIData:
        # 实现 Atheros 格式解析
        pass
```

#### 建议 2: 添加数据包序列号检查

**优先级**: 中

**目的**: 检测 UDP 丢包

```python
# 在 CSIData 中添加
@dataclass
class CSIData:
    # ... 现有字段
    sequence_number: int = 0
    expected_sequence: int = 0
    
    def detect_packet_loss(self, previous: 'CSIData') -> int:
        """返回丢失的数据包数量"""
        return self.sequence_number - previous.sequence_number - 1
```

#### 建议 3: 实现连接池管理

**优先级**: 中

**目的**: 支持多路由器、多 ESP32 节点

```python
class CSIConnectionPool:
    """管理多个 CSI 数据源连接"""
    def __init__(self):
        self.connections: Dict[str, CSIExtractor] = {}
    
    async def add_connection(self, conn_id: str, config: Dict) -> CSIExtractor:
        extractor = CSIExtractor(config)
        await extractor.connect()
        self.connections[conn_id] = extractor
        return extractor
    
    async def collect_from_all(self) -> Dict[str, CSIData]:
        """从所有连接采集数据"""
        results = {}
        for conn_id, extractor in self.connections.items():
            try:
                results[conn_id] = await extractor.extract_csi()
            except Exception as e:
                logger.error(f"Failed to collect from {conn_id}: {e}")
        return results
```

#### 建议 4: 添加数据质量指标

**优先级**: 低

**目的**: 监控 CSI 数据质量

```python
class CSIDataQuality:
    """CSI 数据质量评估"""
    def __init__(self):
        self.packet_loss_rate: float = 0.0
        self.average_snr: float = 0.0
        self.out_of_order_packets: int = 0
    
    def update(self, csi_data: CSIData, expected_seq: int):
        """更新质量指标"""
        if csi_data.metadata.get('sequence', 0) != expected_seq:
            self.out_of_order_packets += 1
```

#### 建议 5: 支持更多 CSI 数据源

**优先级**: 低

- Intel 5300 NIC CSI
- Qualcomm 芯片 CSI
- 商用 WiFi 芯片 CSI (通过定制固件)

### 6.4 测试覆盖

当前测试文件:
- `v1/tests/unit/test_csi_extractor.py` - 基础测试
- `v1/tests/unit/test_csi_extractor_direct.py` - 直接导入测试 (588行)
- `v1/tests/unit/test_csi_extractor_tdd.py` - TDD 测试
- `v1/tests/unit/test_csi_extractor_tdd_complete.py` - 完整 TDD 测试
- `v1/tests/unit/test_router_interface.py` - 路由器接口测试
- `v1/tests/unit/test_esp32_binary_parser.py` - ADR-018 解析测试 (206行)
- `v1/tests/integration/test_hardware_integration.py` - 集成测试 (663行)
- `v1/tests/mocks/hardware_mocks.py` - 硬件模拟 (712行)

**测试建议**:
1. 添加真实 ESP32 硬件的集成测试
2. 添加压力测试（高频率数据采集）
3. 添加网络故障模拟测试

---

## 7. 附录

### 7.1 异常类层次

```
Exception
├── CSIParseError (csi_extractor.py:12)
├── CSIValidationError (csi_extractor.py:17)
├── CSIExtractionError (csi_extractor.py:22)
└── RouterConnectionError (router_interface.py:17)
```

### 7.2 配置常量

| 常量 | 值 | 位置 |
|------|-----|------|
| CSI_MAGIC | 0xC5110001 | csi_collector.h:15 |
| CSI_HEADER_SIZE | 20 | csi_collector.h:18 |
| CSI_MAX_FRAME_SIZE | 20 + 4*256*2 = 2068 | csi_collector.h:21 |
| CSI_HOP_CHANNELS_MAX | 6 | csi_collector.h:24 |
| CSI_MIN_SEND_INTERVAL_US | 20000 (50Hz) | csi_collector.c:52 |

### 7.3 相关 ADR 文档

- **ADR-018**: 二进制 CSI 帧格式
- **ADR-029**: 多频段感知（信道跳变、NDP 帧注入）
- **ADR-039**: 边缘处理环形缓冲区
- **ADR-057**: CSI 启用检查
- **ADR-060**: MAC 地址过滤和信道覆盖

---

*文档结束*
