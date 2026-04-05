# v1/src/hardware/__init__.py 深度研究文档

> **研究范围**: WiFi-DensePose 系统硬件抽象层 (Hardware Abstraction Layer)  
> **研究对象**: `v1/src/hardware/__init__.py` 及其上下文依赖  
> **执行器**: kimi (k2p5)  
> **研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/hardware/__init__.py` 是 WiFi-DensePose 系统的**硬件抽象层入口**，其唯一职责是声明该包的用途：

```python
"""Hardware abstraction layer for WiFi-DensePose system."""
```

该模块本身不包含实际代码，但作为 Python 包的入口点，它承载了以下架构意义：

1. **命名空间声明**: 明确 `v1/src/hardware/` 目录是系统的硬件抽象层
2. **模块组织**: 通过 `__init__.py` 将 `csi_extractor.py` 和 `router_interface.py` 组织为统一的功能模块
3. **架构边界**: 作为硬件交互层与上层业务逻辑的边界

### 1.2 系统上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                        API Layer                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ pose.py     │  │ health.py   │  │ dependencies.py         │  │
│  └──────┬──────┘  └─────────────┘  └─────────────────────────┘  │
└─────────┼────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Service Layer                               │
│  ┌─────────────────┐  ┌─────────────────────────────────────┐   │
│  │ hardware_service│  │ pose_service / stream_service       │   │
│  └────────┬────────┘  └─────────────────────────────────────┘   │
└───────────┼──────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Hardware Abstraction Layer                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  v1/src/hardware/__init__.py  (当前研究对象 - 包入口)       │  │
│  └───────────────────────────────────────────────────────────┘  │
│  ┌─────────────────────┐  ┌─────────────────────────────────┐   │
│  │ csi_extractor.py    │  │ router_interface.py             │   │
│  │ - CSIExtractor      │  │ - RouterInterface               │   │
│  │ - ESP32CSIParser    │  │ - RouterConnectionError         │   │
│  │ - ESP32BinaryParser │  │                                 │   │
│  │ - RouterCSIParser   │  │                                 │   │
│  └─────────────────────┘  └─────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Hardware Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ ESP32 Nodes  │  │ WiFi Router  │  │ Aggregator (UDP)     │   │
│  │ (Binary CSI) │  │ (Atheros/    │  │ (Port 5005)          │   │
│  │              │  │  Nexmon)     │  │                      │   │
│  └──────────────┘  └──────────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

| 层级 | 职责 | 实现文件 |
|------|------|----------|
| 包入口 | 声明硬件抽象层命名空间 | `__init__.py` |
| CSI 数据提取 | 从 ESP32/Router 提取 CSI 数据 | `csi_extractor.py` |
| 路由器交互 | SSH 连接、命令执行、CSI 配置 | `router_interface.py` |

---

## 2. 功能点目的

### 2.1 CSI 数据提取 (csi_extractor.py)

#### 2.1.1 核心类与功能

| 类/异常 | 目的 | 关键方法 |
|---------|------|----------|
| `CSIData` | CSI 数据结构体，存储振幅、相位、频率等 | dataclass |
| `CSIExtractor` | 主提取器，支持多硬件类型 | `connect()`, `extract_csi()`, `start_streaming()` |
| `ESP32CSIParser` | 解析 ESP32 文本格式 CSI 数据 | `parse(raw_data: bytes) -> CSIData` |
| `ESP32BinaryParser` | 解析 ADR-018 二进制帧格式 | `parse(raw_data: bytes) -> CSIData` |
| `RouterCSIParser` | 解析路由器 CSI 格式（预留） | `parse()`, `_parse_atheros_format()` |
| `CSIParseError` | 解析错误异常 | - |
| `CSIValidationError` | 数据验证错误异常 | - |
| `CSIExtractionError` | 提取失败异常 | - |

#### 2.1.2 支持的硬件类型

```python
# CSIExtractor.__init__ 中的硬件类型选择逻辑
if self.hardware_type == 'esp32':
    if config.get('parser_format') == 'binary':
        self.parser = ESP32BinaryParser()  # ADR-018 二进制格式
    else:
        self.parser = ESP32CSIParser()      # 文本格式
elif self.hardware_type == 'router':
    self.parser = RouterCSIParser()         # 路由器格式
```

### 2.2 路由器接口 (router_interface.py)

#### 2.2.1 核心类与功能

| 类/异常 | 目的 | 关键方法 |
|---------|------|----------|
| `RouterInterface` | SSH 连接路由器并执行命令 | `connect()`, `execute_command()`, `get_csi_data()` |
| `RouterConnectionError` | 连接错误异常 | - |

#### 2.2.2 功能特性

- **SSH 连接管理**: 使用 `asyncssh` 库建立异步 SSH 连接
- **命令执行**: 支持带重试机制的命令执行
- **CSI 配置**: 配置 WiFi 信道、监控模式等
- **健康检查**: 检查路由器连接状态

---

## 3. 具体技术实现

### 3.1 ADR-018 二进制帧格式 (ESP32BinaryParser)

#### 3.1.1 帧结构定义

```
Offset  Size  Field                    Description
─────────────────────────────────────────────────────────
0       4     Magic (0xC5110001 LE)    帧头魔数
4       1     Node ID                  节点标识
5       1     Number of antennas       天线数量
6       2     Number of subcarriers    子载波数量 (LE u16)
8       4     Frequency MHz            频率 (LE u32)
12      4     Sequence number          序列号 (LE u32)
16      1     RSSI (i8)                信号强度
17      1     Noise floor (i8)         噪声基底
18      2     Reserved                 保留
20      N*2   I/Q pairs                I/Q 数据对 (signed i8)
```

#### 3.1.2 解析实现

```python
class ESP32BinaryParser:
    MAGIC = 0xC5110001
    HEADER_SIZE = 20
    HEADER_FMT = '<IBBHIIBB2x'  # 小端序格式

    def parse(self, raw_data: bytes) -> CSIData:
        # 1. 验证帧长度
        if len(raw_data) < self.HEADER_SIZE:
            raise CSIParseError(f"Frame too short: need {self.HEADER_SIZE} bytes")
        
        # 2. 解包头部
        magic, node_id, n_antennas, n_subcarriers, freq_mhz, sequence, rssi_u8, noise_u8 = \
            struct.unpack_from(self.HEADER_FMT, raw_data, 0)
        
        # 3. 验证魔数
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
        
        # 6. 计算振幅和相位
        amplitude = np.sqrt(i_vals ** 2 + q_vals ** 2)
        phase = np.arctan2(q_vals, i_vals)
        
        # 7. 计算 SNR 和带宽
        snr = float(rssi - noise_floor)
        bandwidth = self._infer_bandwidth(n_subcarriers)
        
        return CSIData(...)
```

#### 3.1.3 带宽推断逻辑

```python
def _infer_bandwidth(self, n_subcarriers: int) -> float:
    """根据子载波数量推断带宽"""
    if n_subcarriers <= 56:
        return 20e6    # 20 MHz
    elif n_subcarriers <= 114:
        return 40e6    # 40 MHz
    elif n_subcarriers <= 242:
        return 80e6    # 80 MHz
    else:
        return 160e6   # 160 MHz
```

### 3.2 ESP32 文本格式解析 (ESP32CSIParser)

#### 3.2.1 数据格式

```
CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amplitude...],[phase...]

示例:
CSI_DATA:1234567890,3,56,2400,20,15.5,1.0,2.0,...,0.5,1.5,...
```

#### 3.2.2 解析流程

```python
def parse(self, raw_data: bytes) -> CSIData:
    data_str = raw_data.decode('utf-8')
    if not data_str.startswith('CSI_DATA:'):
        raise CSIParseError("Invalid ESP32 CSI data format")
    
    parts = data_str[9:].split(',')  # 移除前缀
    timestamp_ms = int(parts[0])
    num_antennas = int(parts[1])
    num_subcarriers = int(parts[2])
    frequency_mhz = float(parts[3])
    bandwidth_mhz = float(parts[4])
    snr = float(parts[5])
    
    # 解析振幅和相位数组
    data_values = parts[6:]
    expected_values = num_antennas * num_subcarriers * 2
    # ... 数据验证和 reshape
```

### 3.3 UDP 数据接收实现

#### 3.3.1 异步 UDP 读取

```python
async def _read_udp_data(self) -> bytes:
    """从聚合器读取单个 UDP 数据包"""
    host = self.config.get('aggregator_host', '0.0.0.0')
    port = self.config.get('aggregator_port', 5005)
    
    loop = asyncio.get_event_loop()
    
    # 创建 UDP 端点（缓存复用）
    if not hasattr(self, '_udp_transport'):
        self._udp_future: asyncio.Future = loop.create_future()
        
        class _UdpProtocol(asyncio.DatagramProtocol):
            def __init__(self, future):
                self._future = future
            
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
    
    # 等待数据或超时
    try:
        data = await asyncio.wait_for(self._udp_future, timeout=self.timeout)
        # 重置 future 以供下次读取
        self._udp_future = loop.create_future()
        self._udp_protocol._future = self._udp_future
        return data
    except asyncio.TimeoutError:
        raise CSIExtractionError(f"UDP read timed out after {self.timeout}s")
```

### 3.4 CSI 数据验证

#### 3.4.1 验证规则

```python
def validate_csi_data(self, csi_data: CSIData) -> bool:
    """验证 CSI 数据结构和值的有效性"""
    
    # 1. 振幅数据非空
    if csi_data.amplitude.size == 0:
        raise CSIValidationError("Empty amplitude data")
    
    # 2. 相位数据非空
    if csi_data.phase.size == 0:
        raise CSIValidationError("Empty phase data")
    
    # 3. 频率为正
    if csi_data.frequency <= 0:
        raise CSIValidationError("Invalid frequency")
    
    # 4. 带宽为正
    if csi_data.bandwidth <= 0:
        raise CSIValidationError("Invalid bandwidth")
    
    # 5. 子载波数量为正
    if csi_data.num_subcarriers <= 0:
        raise CSIValidationError("Invalid number of subcarriers")
    
    # 6. 天线数量为正
    if csi_data.num_antennas <= 0:
        raise CSIValidationError("Invalid number of antennas")
    
    # 7. SNR 在合理范围内 (-50 到 50 dB)
    if csi_data.snr < -50 or csi_data.snr > 50:
        raise CSIValidationError("Invalid SNR value")
    
    return True
```

### 3.5 路由器 SSH 连接

#### 3.5.1 连接配置

```python
class RouterInterface:
    def __init__(self, config: Dict[str, Any], logger: Optional[logging.Logger] = None):
        self._validate_config(config)
        
        self.host = config['host']
        self.port = config['port']
        self.username = config['username']
        self.password = config['password']
        self.command_timeout = config.get('command_timeout', 30)
        self.connection_timeout = config.get('connection_timeout', 10)
        self.max_retries = config.get('max_retries', 3)
        self.retry_delay = config.get('retry_delay', 1.0)
        
        self.is_connected = False
        self.ssh_client = None
```

#### 3.5.2 异步 SSH 连接

```python
async def connect(self) -> bool:
    """建立到路由器的 SSH 连接"""
    try:
        self.ssh_client = await asyncssh.connect(
            self.host,
            port=self.port,
            username=self.username,
            password=self.password,
            connect_timeout=self.connection_timeout
        )
        self.is_connected = True
        self.logger.info(f"Connected to router at {self.host}:{self.port}")
        return True
    except Exception as e:
        self.logger.error(f"Failed to connect to router: {e}")
        self.is_connected = False
        self.ssh_client = None
        return False
```

#### 3.5.3 命令执行与重试

```python
async def execute_command(self, command: str) -> str:
    """通过 SSH 在路由器上执行命令"""
    if not self.is_connected:
        raise RouterConnectionError("Not connected to router")
    
    # 重试机制
    for attempt in range(self.max_retries):
        try:
            result = await self.ssh_client.run(command, timeout=self.command_timeout)
            
            if result.returncode != 0:
                raise RouterConnectionError(f"Command failed: {result.stderr}")
            
            return result.stdout
            
        except ConnectionError as e:
            if attempt < self.max_retries - 1:
                self.logger.warning(f"Command attempt {attempt + 1} failed, retrying: {e}")
                await asyncio.sleep(self.retry_delay)
            else:
                raise RouterConnectionError(f"Command execution failed after {self.max_retries} retries: {e}")
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
v1/src/hardware/
├── __init__.py              # 包入口 (当前研究对象)
├── csi_extractor.py         # CSI 数据提取器 (516 行)
└── router_interface.py      # 路由器接口 (241 行)
```

### 4.2 调用链分析

#### 4.2.1 CSI 数据采集流程

```
1. API 层调用
   v1/src/api/routers/pose.py:324
   └── hardware_service = Depends(get_hardware_service)

2. 依赖注入
   v1/src/api/dependencies.py:49-58
   └── get_hardware_service() -> HardwareService

3. 硬件服务初始化
   v1/src/services/hardware_service.py:54-82
   └── start() -> _initialize_routers()

4. 路由器接口连接
   v1/src/services/hardware_service.py:108-144
   └── RouterInterface.connect()

5. CSI 数据采集
   v1/src/services/hardware_service.py:198-219
   └── interface.get_csi_data()
       
6. 核心路由器接口
   v1/src/core/router_interface.py:114-140
   └── _generate_mock_csi_data() / _collect_real_csi_data()

7. CSI 处理器处理
   v1/src/core/csi_processor.py:49-467
   └── CSIProcessor.process_csi_data()
```

#### 4.2.2 ESP32 二进制数据解析流程

```
1. UDP 数据接收
   v1/src/hardware/csi_extractor.py:472-516
   └── _read_udp_data()

2. 数据解析
   v1/src/hardware/csi_extractor.py:154-230
   └── ESP32BinaryParser.parse()

3. 数据验证
   v1/src/hardware/csi_extractor.py:391-424
   └── CSIExtractor.validate_csi_data()

4. 数据处理
   v1/src/core/csi_processor.py:233-264
   └── CSIProcessor.process_csi_data()
```

### 4.3 配置文件关联

#### 4.3.1 硬件相关配置 (v1/src/config/settings.py)

```python
# 硬件设置 (行 77-81)
wifi_interface: str = Field(default="wlan0", description="WiFi interface name")
csi_buffer_size: int = Field(default=1000, description="CSI data buffer size")
hardware_polling_interval: float = Field(default=0.1, description="Hardware polling interval")
router_ssh_username: str = Field(default="admin", description="Default SSH username")
router_ssh_password: str = Field(default="", description="Default SSH password")

# CSI 处理设置 (行 84-90)
csi_sampling_rate: int = Field(default=1000, description="CSI sampling rate")
csi_window_size: int = Field(default=512, description="CSI window size")
csi_overlap: float = Field(default=0.5, description="CSI window overlap")
csi_noise_threshold: float = Field(default=0.1, description="CSI noise threshold")
csi_human_detection_threshold: float = Field(default=0.8, description="CSI human detection threshold")
csi_smoothing_factor: float = Field(default=0.9, description="CSI smoothing factor")
csi_max_history_size: int = Field(default=500, description="CSI max history size")

# 开发设置 (行 146)
mock_hardware: bool = Field(default=False, description="Use mock hardware for development")
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|----------|------|------|
| `csi_processor` | `v1/src/core/csi_processor.py` | 处理提取的 CSI 数据 |
| `router_interface` | `v1/src/core/router_interface.py` | 核心路由器接口 |
| `hardware_service` | `v1/src/services/hardware_service.py` | 硬件服务层 |
| `settings` | `v1/src/config/settings.py` | 配置管理 |
| `mock_csi_generator` | `v1/src/testing/mock_csi_generator.py` | 模拟数据生成 |

### 5.2 外部依赖

| 包名 | 版本要求 | 用途 |
|------|----------|------|
| `numpy` | >=1.20.0 | 数值计算、数组操作 |
| `asyncssh` | >=2.0.0 | 异步 SSH 连接 |
| `scipy` | >=1.7.0 | 信号处理 (csi_processor 使用) |

### 5.3 被调用方

```
调用方文件                              调用内容
─────────────────────────────────────────────────────────────────────
v1/src/core/csi_processor.py           from ..hardware.csi_extractor import CSIData
v1/src/services/hardware_service.py     from src.core.router_interface import RouterInterface
v1/src/api/dependencies.py              HardwareService 依赖
v1/src/api/routers/pose.py              get_hardware_service
v1/tests/unit/test_csi_extractor*.py    各种测试导入
v1/tests/integration/test_csi_pipeline.py  from src.hardware.csi_extractor import CSIExtractor
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| **Atheros 解析未实现** | `RouterCSIParser._parse_atheros_format()` 直接抛出 `CSIExtractionError` | 无法使用 Atheros 路由器采集真实 CSI 数据 |
| **真实 CSI 采集未实现** | `RouterInterface._collect_real_csi_data()` 抛出 `RuntimeError` | 生产环境无法采集真实数据 |
| **SSH 密码明文存储** | `router_interface.py` 中密码以明文形式存储在配置中 | 安全风险 |

#### 6.1.2 中风险

| 风险点 | 描述 | 影响 |
|--------|------|------|
| **UDP 连接无复用** | 每次读取都创建新的 UDP 端点 | 资源浪费，端口占用 |
| **无 CSI 数据持久化** | 采集的数据仅保存在内存缓冲区 | 服务重启数据丢失 |
| **带宽推断不准确** | 仅根据子载波数量推断带宽 | 可能误判非标准配置 |

### 6.2 边界条件

#### 6.2.1 数据验证边界

```python
# SNR 有效范围: -50 到 50 dB
if csi_data.snr < -50 or csi_data.snr > 50:
    raise CSIValidationError("Invalid SNR value")

# 信道范围: 1 到 196 (2.4GHz + 5GHz + 6GHz)
if not isinstance(channel, int) or not (1 <= channel <= 196):
    raise ValueError(f"Invalid WiFi channel: {channel}")
```

#### 6.2.2 缓冲区边界

```python
# CSI 历史缓冲区大小限制
self.csi_history = deque(maxlen=self.max_history_size)  # 默认 500

# 硬件服务样本缓冲区
self.max_recent_samples = 1000
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现 Atheros CSI 解析器**
   ```python
   # 建议实现 Atheros CSI Tool 二进制格式解析
   class AtherosCSIParser:
       """Parser for Atheros CSI Tool binary format"""
       def parse(self, raw_data: bytes) -> CSIData:
           # 参考: https://github.com/xieyaxiongfly/Atheros-CSI-Tool
           pass
   ```

2. **实现真实 CSI 采集**
   ```python
   # 建议实现基于 Nexmon/Atheros 的真实采集
   async def _collect_real_csi_data(self) -> Optional[np.ndarray]:
       """Collect real CSI using Nexmon firmware"""
       # 通过 SSH 执行 nexutil 或类似工具
       pass
   ```

3. **添加配置加密**
   ```python
   # 建议对敏感配置进行加密存储
   from cryptography.fernet import Fernet
   
   class EncryptedConfig:
       def get_password(self) -> str:
           return self._cipher.decrypt(self._encrypted_password)
   ```

#### 6.3.2 中优先级

1. **优化 UDP 连接管理**
   ```python
   # 建议实现连接池
   class UDPPool:
       def __init__(self, max_connections=10):
           self._pool = asyncio.Queue(maxsize=max_connections)
   ```

2. **添加 CSI 数据持久化**
   ```python
   # 建议实现数据落盘
   class CSIDataStore:
       async def save(self, csi_data: CSIData) -> str:
           # 保存到数据库或文件
           pass
   ```

3. **增强错误恢复**
   ```python
   # 建议实现指数退避重试
   async def connect_with_backoff(self, max_retries=5):
       for attempt in range(max_retries):
           try:
               return await self.connect()
           except ConnectionError:
               wait = 2 ** attempt  # 指数退避
               await asyncio.sleep(wait)
   ```

#### 6.3.3 低优先级

1. **添加 CSI 数据压缩**
2. **实现 CSI 数据流式传输**
3. **添加硬件自动发现**

### 6.4 测试覆盖

#### 6.4.1 现有测试

| 测试文件 | 测试类型 | 覆盖率 |
|----------|----------|--------|
| `test_csi_extractor.py` | 单元测试 | 基础功能 |
| `test_csi_extractor_tdd.py` | TDD 测试 | 行为验证 |
| `test_csi_extractor_direct.py` | 直接导入测试 | 边界条件 |
| `test_csi_extractor_tdd_complete.py` | 完整 TDD | 全流程 |
| `test_router_interface.py` | 路由器接口 | SSH 模拟 |
| `test_esp32_binary_parser.py` | 二进制解析 | ADR-018 格式 |
| `test_csi_pipeline.py` | 集成测试 | 端到端 |

#### 6.4.2 测试建议

1. 添加真实硬件集成测试（标记为 `@pytest.mark.hardware`）
2. 添加性能基准测试（UDP 吞吐量、解析延迟）
3. 添加模糊测试（随机 CSI 数据解析）

---

## 7. 总结

`v1/src/hardware/__init__.py` 作为 WiFi-DensePose 系统硬件抽象层的入口，虽然代码极简，但承载了整个系统与物理硬件交互的架构边界。其核心实现分布在：

1. **`csi_extractor.py`**: 提供 CSI 数据提取、解析、验证的完整能力，支持 ESP32 文本/二进制格式和路由器格式（预留）
2. **`router_interface.py`**: 提供基于 SSH 的路由器连接和命令执行能力

当前实现的主要限制在于：
- 真实 CSI 数据采集尚未实现（仅支持模拟数据）
- Atheros CSI 格式解析尚未实现
- 生产环境部署需要额外硬件配置

建议优先实现真实 CSI 采集能力和 Atheros 解析器，以支持生产环境部署。

---

**文档版本**: 1.0  
**最后更新**: 2026-04-05  
**研究状态**: 完成
