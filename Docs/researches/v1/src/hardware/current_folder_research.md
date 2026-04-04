# v1/src/hardware 目录深度研究报告

> 研究范围：WiFi-DensePose 系统的硬件抽象层 (HAL)
> 研究对象：CSI 数据提取器、路由器接口、以及相关测试和配置
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`v1/src/hardware` 是 WiFi-DensePose 系统的**硬件抽象层 (Hardware Abstraction Layer)**，负责与底层 WiFi 硬件设备交互，采集 Channel State Information (CSI) 数据。该模块是整个系统数据流的起点，将物理世界的 WiFi 信号转换为可用于人体姿态估计的结构化数据。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **CSI 数据采集** | 从 ESP32 设备或 WiFi 路由器提取原始 CSI 数据 |
| **数据解析** | 支持多种硬件格式的 CSI 数据解析（ESP32 文本/二进制、Atheros 等） |
| **硬件连接管理** | 通过 SSH/UDP 与路由器/ESP32 建立和维护连接 |
| **数据验证** | 对采集的 CSI 数据进行结构和数值有效性验证 |
| **流式数据支持** | 支持连续 CSI 数据流的采集和回调处理 |

### 1.3 在系统架构中的位置

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose 系统                       │
├─────────────────────────────────────────────────────────────┤
│  API Layer (v1/src/api/routers/pose.py, stream.py)          │
├─────────────────────────────────────────────────────────────┤
│  Service Layer (v1/src/services/hardware_service.py)        │
├─────────────────────────────────────────────────────────────┤
│  Core Processing (v1/src/core/csi_processor.py)             │
├─────────────────────────────────────────────────────────────┤
│  **Hardware Layer (v1/src/hardware/)** ← 本研究对象         │
│    - csi_extractor.py: CSI 数据提取和解析                   │
│    - router_interface.py: 路由器 SSH 接口                   │
├─────────────────────────────────────────────────────────────┤
│  Physical Hardware (ESP32 / WiFi Router / Atheros)          │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CSIExtractor - CSI 数据提取器

**文件**: `v1/src/hardware/csi_extractor.py` (516 行)

#### 2.1.1 核心功能

| 功能点 | 目的 | 关键方法 |
|--------|------|----------|
| **多硬件支持** | 支持 ESP32（文本/二进制）和 Router（Atheros）两种硬件类型 | `__init__()` 中根据 `hardware_type` 选择解析器 |
| **数据解析** | 将原始字节流解析为结构化的 CSIData 对象 | `ESP32CSIParser.parse()`, `ESP32BinaryParser.parse()` |
| **连接管理** | 建立/断开与硬件设备的连接 | `connect()`, `disconnect()` |
| **流式采集** | 支持连续数据流的异步采集 | `start_streaming()`, `stop_streaming()` |
| **数据验证** | 验证 CSI 数据的完整性和有效性 | `validate_csi_data()` |
| **重试机制** | 对临时连接失败进行自动重试 | `extract_csi()` 中的 retry 循环 |

#### 2.1.2 支持的硬件格式

**ESP32 文本格式** (`ESP32CSIParser`):
```
CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amplitude...],[phase...]
```

**ESP32 二进制格式** (`ESP32BinaryParser`, ADR-018):
```
Offset  Size  Field
0       4     Magic: 0xC5110001 (LE)
4       1     Node ID
5       1     Number of antennas
6       2     Number of subcarriers (LE u16)
8       4     Frequency MHz (LE u32)
12      4     Sequence number (LE u32)
16      1     RSSI (i8)
17      1     Noise floor (i8)
18      2     Reserved
20      N*2   I/Q pairs (n_antennas * n_subcarriers * 2 bytes)
```

### 2.2 RouterInterface - 路由器接口

**文件**: `v1/src/hardware/router_interface.py` (241 行)

#### 2.2.1 核心功能

| 功能点 | 目的 | 关键方法 |
|--------|------|----------|
| **SSH 连接** | 通过 asyncssh 与路由器建立安全连接 | `connect()`, `disconnect()` |
| **命令执行** | 在路由器上执行 CSI 相关命令 | `execute_command()` |
| **CSI 获取** | 从路由器获取 CSI 数据 | `get_csi_data()` |
| **状态监控** | 获取路由器系统状态 | `get_router_status()` |
| **CSI 配置** | 配置 CSI 监控参数（信道等） | `configure_csi_monitoring()` |
| **健康检查** | 验证路由器连接健康状态 | `health_check()` |

#### 2.2.2 配置参数

```python
{
    'host': str,           # 路由器 IP 地址
    'port': int,           # SSH 端口（默认 22）
    'username': str,       # SSH 用户名
    'password': str,       # SSH 密码
    'command_timeout': int,     # 命令超时（默认 30s）
    'connection_timeout': int,  # 连接超时（默认 10s）
    'max_retries': int,         # 最大重试次数（默认 3）
    'retry_delay': float        # 重试间隔（默认 1.0s）
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CSIData - CSI 数据容器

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
    snr: float              # 信噪比 (dB)
    metadata: Dict[str, Any] # 元数据（源设备、节点ID等）
```

#### 3.1.2 异常类层次

```
Exception
├── CSIParseError          # CSI 解析错误（格式错误、魔数不匹配等）
├── CSIValidationError     # CSI 数据验证错误（范围检查失败）
└── CSIExtractionError     # CSI 提取错误（连接超时、硬件未配置等）
```

### 3.2 关键流程

#### 3.2.1 CSI 数据采集流程

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   调用方     │────▶│ CSIExtractor │────▶│   Parser     │
│ (Service层)  │     │              │     │ (硬件特定)   │
└──────────────┘     └──────────────┘     └──────────────┘
                            │                    │
                            ▼                    ▼
                     ┌──────────────┐     ┌──────────────┐
                     │  UDP/SSH     │◀────│  原始字节    │
                     │  传输层      │     │  数据        │
                     └──────────────┘     └──────────────┘
                            │
                            ▼
                     ┌──────────────┐
                     │   CSIData    │
                     │  结构化对象  │
                     └──────────────┘
```

**代码路径**: `v1/src/hardware/csi_extractor.py:361-389`

```python
async def extract_csi(self) -> CSIData:
    if not self.is_connected:
        raise CSIParseError("Not connected to hardware")
    
    for attempt in range(self.retry_attempts):
        try:
            raw_data = await self._read_raw_data()  # UDP/Placeholder
            csi_data = self.parser.parse(raw_data)   # 解析
            if self.validation_enabled:
                self.validate_csi_data(csi_data)     # 验证
            return csi_data
        except ConnectionError as e:
            if attempt < self.retry_attempts - 1:
                await asyncio.sleep(0.1)
            else:
                raise CSIParseError(f"Extraction failed: {e}")
```

#### 3.2.2 ESP32 二进制帧解析流程

**代码路径**: `v1/src/hardware/csi_extractor.py:154-230`

```python
def parse(self, raw_data: bytes) -> CSIData:
    # 1. 验证帧长度
    if len(raw_data) < self.HEADER_SIZE:
        raise CSIParseError(f"Frame too short: {len(raw_data)}")
    
    # 2. 解析头部 (struct.unpack)
    magic, node_id, n_antennas, n_subcarriers, freq_mhz, sequence, rssi_u8, noise_u8 = \
        struct.unpack_from(self.HEADER_FMT, raw_data, 0)
    
    # 3. 验证魔数
    if magic != self.MAGIC:
        raise CSIParseError(f"Invalid magic: expected 0x{self.MAGIC:08X}")
    
    # 4. 转换有符号数 (i8)
    rssi = rssi_u8 if rssi_u8 < 128 else rssi_u8 - 256
    noise_floor = noise_u8 if noise_u8 < 128 else noise_u8 - 256
    
    # 5. 解析 I/Q 数据
    iq_raw = struct.unpack_from(f'<{iq_count * 2}b', raw_data, self.HEADER_SIZE)
    i_vals = np.array(iq_raw[0::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
    q_vals = np.array(iq_raw[1::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
    
    # 6. 计算幅度和相位
    amplitude = np.sqrt(i_vals ** 2 + q_vals ** 2)
    phase = np.arctan2(q_vals, i_vals)
    
    # 7. 推断带宽
    bandwidth = self._infer_bandwidth(n_subcarriers)
    
    # 8. 构建 CSIData
    return CSIData(...)
```

#### 3.2.3 UDP 数据读取流程

**代码路径**: `v1/src/hardware/csi_extractor.py:472-516`

```python
async def _read_udp_data(self) -> bytes:
    host = self.config.get('aggregator_host', '0.0.0.0')
    port = self.config.get('aggregator_port', 5005)
    
    loop = asyncio.get_event_loop()
    
    # 创建 UDP 端点（使用 DatagramProtocol）
    if not hasattr(self, '_udp_transport'):
        self._udp_future: asyncio.Future = loop.create_future()
        
        class _UdpProtocol(asyncio.DatagramProtocol):
            def datagram_received(self, data, addr):
                if not self._future.done():
                    self._future.set_result(data)
        
        transport, protocol = await loop.create_datagram_endpoint(
            lambda: _UdpProtocol(self._udp_future),
            local_addr=(host, port),
        )
        self._udp_transport = transport
    
    # 等待数据或超时
    try:
        data = await asyncio.wait_for(self._udp_future, timeout=self.timeout)
        self._udp_future = loop.create_future()  # 重置 future
        return data
    except asyncio.TimeoutError:
        raise CSIExtractionError(f"UDP read timed out after {self.timeout}s")
```

### 3.3 协议与命令

#### 3.3.1 SSH 命令集 (RouterInterface)

| 命令用途 | 实际命令 | 代码位置 |
|----------|----------|----------|
| CSI 数据获取 | `iwlist scan \| grep CSI` | `get_csi_data()` L147 |
| 系统状态 | `cat /proc/stat && free && iwconfig` | `get_router_status()` L162 |
| 信道配置 | `iwconfig wlan0 channel {channel}` | `configure_csi_monitoring()` L181 |
| 健康检查 | `echo 'ping' && echo 'pong'` | `health_check()` L195 |

#### 3.3.2 UDP 协议 (ESP32 Binary)

- **端口**: 可配置，默认 5005
- **传输**: 单帧单包，无分片
- **字节序**: 小端 (Little Endian)
- **I/Q 数据**: 有符号 8 位整数 (i8)

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `v1/src/hardware/csi_extractor.py` | 516 | CSI 提取器、解析器实现 |
| `v1/src/hardware/router_interface.py` | 241 | 路由器 SSH 接口 |
| `v1/src/hardware/__init__.py` | 1 | 模块标识 |

### 4.2 关键类与方法索引

#### CSIExtractor 类

| 方法 | 行号 | 功能 |
|------|------|------|
| `__init__` | 280-314 | 初始化，选择解析器 |
| `_validate_config` | 316-338 | 配置验证 |
| `connect` | 340-353 | 建立硬件连接 |
| `disconnect` | 355-359 | 断开连接 |
| `extract_csi` | 361-389 | 提取 CSI 数据（带重试） |
| `validate_csi_data` | 391-424 | 数据验证 |
| `start_streaming` | 426-442 | 启动流式采集 |
| `stop_streaming` | 444-446 | 停止流式采集 |
| `_read_raw_data` | 458-470 | 读取原始数据 |
| `_read_udp_data` | 472-516 | UDP 数据读取 |

#### ESP32BinaryParser 类

| 方法 | 行号 | 功能 |
|------|------|------|
| `parse` | 154-230 | 解析 ADR-018 二进制帧 |
| `_infer_bandwidth` | 隐含 | 根据子载波数推断带宽 |

#### RouterInterface 类

| 方法 | 行号 | 功能 |
|------|------|------|
| `__init__` | 25-52 | 初始化连接参数 |
| `_validate_config` | 54-70 | 配置验证 |
| `connect` | 72-93 | SSH 连接 |
| `disconnect` | 95-101 | 断开 SSH |
| `execute_command` | 103-135 | 执行 SSH 命令（带重试） |
| `get_csi_data` | 137-150 | 获取 CSI 数据 |
| `get_router_status` | 152-165 | 获取路由器状态 |
| `configure_csi_monitoring` | 167-186 | 配置 CSI 监控 |
| `health_check` | 188-199 | 健康检查 |

### 4.3 测试文件

| 文件 | 行数 | 测试范围 |
|------|------|----------|
| `v1/tests/unit/test_csi_extractor.py` | 264 | CSIExtractor 单元测试 |
| `v1/tests/unit/test_router_interface.py` | 244 | RouterInterface 单元测试 |
| `v1/tests/unit/test_esp32_binary_parser.py` | 206 | ESP32 二进制解析器测试 |
| `v1/tests/integration/test_hardware_integration.py` | 663 | 硬件集成测试 |
| `v1/tests/mocks/hardware_mocks.py` | 712 | 硬件模拟器 |
| `v1/tests/fixtures/csi_data.py` | 487 | CSI 测试数据生成器 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
v1/src/hardware/
├── 依赖: v1/src/config/settings.py
│   └── 使用: Settings.mock_hardware, wifi_interface, hardware_polling_interval
│
├── 依赖: v1/src/config/domains.py
│   └── 使用: RouterConfig, HardwareType, DomainConfig.get_all_routers()
│
├── 依赖: v1/src/core/router_interface.py
│   └── 被依赖: HardwareService 使用核心 RouterInterface
│
├── 依赖: v1/src/core/csi_processor.py
│   └── 使用: CSIData 数据类
│
├── 依赖: v1/src/services/hardware_service.py
│   └── 被依赖: HardwareService 封装 hardware 模块功能
│
├── 依赖: v1/src/testing/mock_csi_generator.py
│   └── 使用: MockCSIGenerator（mock 模式）
│
└── 依赖: v1/src/sensing/rssi_collector.py
    └── 并行: 独立的 RSSI 采集实现
```

### 5.2 外部依赖

| 包 | 用途 | 版本要求 |
|----|------|----------|
| `numpy` | 矩阵运算、I/Q 数据处理 | >=1.20 |
| `asyncssh` | SSH 连接（RouterInterface） | >=2.0 |
| `scipy` | 信号处理（CSIProcessor 使用） | >=1.7 |

### 5.3 配置依赖

**Settings 相关配置** (`v1/src/config/settings.py`):

```python
# 硬件设置 (L76-81)
wifi_interface: str = "wlan0"
csi_buffer_size: int = 1000
hardware_polling_interval: float = 0.1
router_ssh_username: str = "admin"
router_ssh_password: str = ""

# CSI 处理设置 (L84-90)
csi_sampling_rate: int = 1000
csi_window_size: int = 512
csi_overlap: float = 0.5
csi_noise_threshold: float = 0.1
csi_human_detection_threshold: float = 0.8

# 开发设置 (L146-148)
mock_hardware: bool = False
mock_pose_data: bool = False
```

**DomainConfig 路由器配置** (`v1/src/config/domains.py`):

```python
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
    # ... 位置、校准等配置
```

### 5.4 调用关系图

```
┌─────────────────────────────────────────────────────────────────────┐
│                           调用方 (Callers)                           │
├─────────────────────────────────────────────────────────────────────┤
│  v1/src/services/hardware_service.py                                │
│    - HardwareService._initialize_routers()                          │
│    - HardwareService._collect_data_from_routers()                   │
│    - 使用 RouterInterface 和 CSIExtractor                          │
├─────────────────────────────────────────────────────────────────────┤
│  v1/src/services/orchestrator.py                                    │
│    - ServiceOrchestrator._initialize_application_services()         │
│    - 通过 get_hardware_service() 间接使用                           │
├─────────────────────────────────────────────────────────────────────┤
│  v1/src/core/csi_processor.py                                       │
│    - CSIProcessor.process_csi_data() 接收 CSIData                   │
│    - 从 hardware 模块导入 CSIData 数据类                            │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    v1/src/hardware/ (本模块)                         │
├─────────────────────────────────────────────────────────────────────┤
│  csi_extractor.py                                                   │
│    ├── ESP32CSIParser (文本格式)                                    │
│    ├── ESP32BinaryParser (ADR-018 二进制格式)                       │
│    ├── RouterCSIParser (Atheros 格式 - 未实现)                      │
│    └── CSIExtractor (主提取器)                                      │
├─────────────────────────────────────────────────────────────────────┤
│  router_interface.py                                                │
│    └── RouterInterface (SSH 连接管理)                               │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        被调用方 (Callees)                            │
├─────────────────────────────────────────────────────────────────────┤
│  v1/src/testing/mock_csi_generator.py                               │
│    - MockCSIGenerator (mock 模式下生成测试数据)                     │
├─────────────────────────────────────────────────────────────────────┤
│  外部库                                                              │
│    - asyncssh: SSH 连接                                             │
│    - numpy: 数据处理                                                │
│    - asyncio: 异步 I/O                                              │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 功能未实现风险

| 风险项 | 位置 | 影响 | 状态 |
|--------|------|------|------|
| Atheros CSI 解析未实现 | `RouterCSIParser._parse_atheros_format()` L259-274 | 无法使用 Atheros 路由器采集真实 CSI | 明确抛出 CSIExtractionError |
| 真实 CSI 采集未实现 | `core/router_interface.py:_collect_real_csi_data()` L152-169 | 非 mock 模式下无法获取真实数据 | 明确抛出 RuntimeError |
| CSI 响应解析未实现 | `router_interface.py:_parse_csi_response()` L201-222 | 无法解析路由器返回的 CSI 数据 | 明确抛出 RouterConnectionError |

#### 6.1.2 设计风险

| 风险项 | 位置 | 说明 |
|--------|------|------|
| UDP 端点缓存问题 | `csi_extractor.py:484-504` | UDP transport 被缓存但无显式关闭逻辑，可能导致资源泄漏 |
| SSH 连接无保活 | `router_interface.py` | 无心跳/保活机制，长连接可能静默断开 |
| 缺乏硬件热插拔支持 | 整体设计 | 不支持运行时的硬件设备添加/移除 |

#### 6.1.3 性能边界

| 边界项 | 限制 | 说明 |
|--------|------|------|
| UDP 单帧限制 | 受限于 MTU (~1500 bytes) | 大子载波数配置可能导致分片 |
| 采样率上限 | 依赖硬件能力 | ESP32 通常支持 100-1000 Hz |
| 内存使用 | `buffer_size` 配置 | CSI 历史缓存可能占用大量内存 |

### 6.2 测试覆盖分析

#### 6.2.1 已覆盖场景

- ✅ ESP32 文本格式解析
- ✅ ESP32 二进制格式解析 (ADR-018)
- ✅ UDP 数据读取（含超时）
- ✅ 配置验证
- ✅ 重试机制
- ✅ Mock 数据生成

#### 6.2.2 未覆盖/薄弱场景

- ❌ 真实 SSH 连接测试（依赖 mock）
- ❌ 大流量压力测试
- ❌ 网络分区/故障恢复测试
- ❌ 多硬件并发采集测试
- ❌ 长时间运行稳定性测试

### 6.3 改进建议

#### 6.3.1 高优先级

1. **实现 Atheros CSI 解析器**
   - 参考 Atheros CSI Tool 二进制格式规范
   - 支持常见的 Atheros 芯片组（AR9580, AR9590 等）
   - 代码位置: `RouterCSIParser._parse_atheros_format()`

2. **完善 UDP 资源管理**
   ```python
   # 建议添加显式清理
   async def disconnect(self):
       if hasattr(self, '_udp_transport'):
           self._udp_transport.close()
           del self._udp_transport
           del self._udp_protocol
   ```

3. **添加 SSH 连接保活**
   - 实现心跳检测（类似 `router_interface.py:health_check()`）
   - 自动重连机制

#### 6.3.2 中优先级

4. **支持硬件热插拔**
   - 添加设备发现机制
   - 动态添加/移除路由器接口

5. **优化内存使用**
   - CSI 历史数据持久化到磁盘
   - 压缩/量化 CSI 数据

6. **增强错误处理**
   - 区分可恢复错误和致命错误
   - 添加错误码体系

#### 6.3.3 低优先级

7. **支持更多硬件类型**
   - Intel WiFi 芯片组 CSI
   - Qualcomm 芯片组 CSI
   - 软件定义无线电 (SDR)

8. **性能优化**
   - 批量 CSI 处理
   - 零拷贝数据传输

### 6.4 配置建议

```python
# 生产环境推荐配置
HARDWARE_CONFIG = {
    'hardware_type': 'esp32',
    'parser_format': 'binary',      # 二进制格式更高效
    'sampling_rate': 1000,
    'buffer_size': 10000,           # 根据内存调整
    'timeout': 5.0,
    'validation_enabled': True,
    'retry_attempts': 5,
    'aggregator_host': '0.0.0.0',
    'aggregator_port': 5005,
}

# 开发/测试配置
DEV_CONFIG = {
    'hardware_type': 'esp32',
    'parser_format': 'binary',
    'sampling_rate': 100,
    'buffer_size': 1000,
    'timeout': 2.0,
    'validation_enabled': True,
    'retry_attempts': 3,
}
```

---

## 7. 附录

### 7.1 相关 ADR 参考

- **ADR-018**: ESP32 Binary CSI Frame Format (ESP32BinaryParser 实现)
- **ADR-049**: WiFi Collector Factory Pattern (rssi_collector.py)

### 7.2 硬件设置文档

- 文档位置: `docs/hardware-setup.md`（被错误消息引用）
- 包含 ESP32 CSI 配置说明

### 7.3 文件变更历史

| 日期 | 变更 | 文件 |
|------|------|------|
| 2024 | 添加 ESP32BinaryParser | csi_extractor.py |
| 2024 | 添加 UDP 读取支持 | csi_extractor.py |
| 2024 | 添加 asyncssh 依赖 | router_interface.py |

---

*报告生成时间: 2026-04-05*
*研究范围: v1/src/hardware/*
*排除范围: README、docs、Docs 目录（按研究要求）*
