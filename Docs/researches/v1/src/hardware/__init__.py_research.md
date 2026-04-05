# 研究文档：v1/src/hardware/__init__.py

## 1. 场景与职责

### 1.1 模块定位

`v1/src/hardware/__init__.py` 是 WiFi-DensePose 系统的**硬件抽象层（Hardware Abstraction Layer, HAL）**的入口模块。该模块虽然代码极简（仅包含文档字符串），但它是整个硬件子系统的命名空间入口，负责暴露硬件相关的核心组件。

### 1.2 系统架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                        API Layer                                │
│  (src/api/routers/pose.py, src/api/dependencies.py)             │
├─────────────────────────────────────────────────────────────────┤
│                      Service Layer                              │
│  (src/services/pose_service.py, src/services/hardware_service.py)│
├─────────────────────────────────────────────────────────────────┤
│                      Core Layer                                 │
│  (src/core/csi_processor.py)                                    │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Hardware Abstraction Layer                 │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │   │
│  │  │ __init__.py  │  │csi_extractor │  │router_       │  │   │
│  │  │   (入口)     │  │   .py        │  │interface.py  │  │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                     Hardware Devices                            │
│  (ESP32, Atheros Router, Commodity WiFi NICs)                   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

1. **命名空间定义**：作为 `src.hardware` 包的入口，定义模块的公共接口
2. **文档说明**：提供模块级别的文档字符串，说明这是 WiFi-DensePose 系统的硬件抽象层
3. **组件协调**：与 `csi_extractor.py` 和 `router_interface.py` 协同工作，提供统一的硬件访问接口

---

## 2. 功能点目的

### 2.1 硬件抽象层的目标

硬件抽象层的设计目标是**解耦上层业务逻辑与底层硬件实现**，使得：

- 上层服务（如 `PoseService`、`HardwareService`）无需关心具体硬件类型
- 支持多种硬件类型（ESP32、路由器、普通 WiFi 网卡）的统一接入
- 便于测试时注入 Mock 对象
- 支持 CSI（Channel State Information）数据的标准化提取

### 2.2 支持的硬件类型

| 硬件类型 | 数据来源 | CSI 格式 | 适用场景 |
|---------|---------|---------|---------|
| ESP32 | UDP Socket (5005端口) | ADR-018 Binary / CSV Text | 开发测试、低成本部署 |
| Atheros Router | SSH 命令执行 | Atheros CSI Tool Binary | 生产环境、高精度需求 |
| Commodity WiFi | 本地接口调用 | RSSI-only | 基础存在检测 |

### 2.3 数据流向

```
┌─────────────┐     ┌─────────────────┐     ┌─────────────────┐     ┌─────────────┐
│   Hardware  │────▶│  CSIExtractor   │────▶│  CSIProcessor   │────▶│ PoseService │
│   Devices   │     │  (Parser Layer) │     │ (Feature Ext.)  │     │  (AI Model) │
└─────────────┘     └─────────────────┘     └─────────────────┘     └─────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│ESP32CSIParser │  │ESP32Binary    │  │RouterCSIParser│
│  (CSV Text)   │  │Parser (Binary)│  │(Atheros/Nexmon)│
└───────────────┘  └───────────────┘  └───────────────┘
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 CSIData 数据类

```python
@dataclass
class CSIData:
    """Data structure for CSI measurements."""
    timestamp: datetime           # 采样时间戳
    amplitude: np.ndarray         # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray             # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float              # 中心频率 (Hz)
    bandwidth: float              # 带宽 (Hz)
    num_subcarriers: int          # 子载波数量
    num_antennas: int             # 天线数量
    snr: float                    # 信噪比 (dB)
    metadata: Dict[str, Any]      # 元数据（硬件类型、节点ID等）
```

#### 3.1.2 Parser 协议

```python
class CSIParser(Protocol):
    """Protocol for CSI data parsers."""
    def parse(self, raw_data: bytes) -> CSIData:
        """Parse raw CSI data into structured format."""
        ...
```

### 3.2 ADR-018 二进制帧格式

`ESP32BinaryParser` 实现了 ADR-018 规范定义的二进制 CSI 帧格式：

```
Offset  Size  Field                    Description
─────────────────────────────────────────────────────────────
0       4     Magic (0xC5110001 LE)    帧头魔数，小端序
4       1     Node ID                  节点标识符
5       1     Number of antennas       天线数量
6       2     Number of subcarriers    子载波数量（小端u16）
8       4     Frequency MHz            中心频率（小端u32）
12      4     Sequence number          序列号
16      1     RSSI (i8)                接收信号强度
17      1     Noise floor (i8)         噪声基底
18      2     Reserved                 保留字段
20      N*2   I/Q pairs                I/Q采样数据（有符号i8）
─────────────────────────────────────────────────────────────
Total: 20 + (n_antennas * n_subcarriers * 2) bytes
```

### 3.3 关键流程

#### 3.3.1 CSI 数据提取流程

```python
# 1. 配置初始化
config = {
    'hardware_type': 'esp32',           # 或 'router'
    'parser_format': 'binary',          # 或 'text' (CSV)
    'sampling_rate': 100,
    'buffer_size': 2048,
    'timeout': 2,
    'aggregator_host': '0.0.0.0',
    'aggregator_port': 5005,
}

# 2. 创建提取器
extractor = CSIExtractor(config)

# 3. 建立连接
await extractor.connect()  # 返回 bool

# 4. 提取数据（带重试机制）
for attempt in range(retry_attempts):
    raw_data = await extractor._read_raw_data()
    csi_data = extractor.parser.parse(raw_data)
    if extractor.validation_enabled:
        extractor.validate_csi_data(csi_data)
    return csi_data

# 5. 断开连接
await extractor.disconnect()
```

#### 3.3.2 UDP 数据读取流程

```python
async def _read_udp_data(self) -> bytes:
    """Read a single UDP packet from the aggregator."""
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
        return data
    except asyncio.TimeoutError:
        raise CSIExtractionError(f"UDP read timed out after {self.timeout}s")
```

#### 3.3.3 路由器 SSH 连接流程

```python
async def connect(self) -> bool:
    """Establish SSH connection to router."""
    try:
        self.ssh_client = await asyncssh.connect(
            self.host,
            port=self.port,
            username=self.username,
            password=self.password,
            connect_timeout=self.connection_timeout
        )
        self.is_connected = True
        return True
    except Exception as e:
        self.logger.error(f"Failed to connect to router: {e}")
        self.is_connected = False
        return False
```

### 3.4 异常处理体系

| 异常类 | 用途 | 触发条件 |
|-------|------|---------|
| `CSIParseError` | 解析错误 | 数据格式无效、魔数不匹配、帧长度不足 |
| `CSIValidationError` | 数据验证错误 | 幅度/相位为空、频率无效、SNR 超出范围 |
| `CSIExtractionError` | 提取失败 | UDP 超时、连接失败、硬件未响应 |
| `RouterConnectionError` | 路由器连接错误 | SSH 连接失败、命令执行失败 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
v1/src/hardware/
├── __init__.py              # 模块入口（本文档研究对象）
├── csi_extractor.py         # CSI 数据提取器（516行）
└── router_interface.py      # 路由器 SSH 接口（241行）
```

### 4.2 CSIExtractor 类核心方法

**文件**: `v1/src/hardware/csi_extractor.py`

| 方法 | 行号 | 功能 |
|-----|------|------|
| `__init__` | 280-314 | 配置验证、解析器创建 |
| `_validate_config` | 316-338 | 必填字段检查、数值范围验证 |
| `connect` | 340-353 | 建立硬件连接 |
| `disconnect` | 355-359 | 关闭硬件连接 |
| `extract_csi` | 361-389 | 主提取循环（带重试） |
| `validate_csi_data` | 391-424 | CSI 数据完整性验证 |
| `start_streaming` | 426-442 | 启动连续数据流 |
| `_read_raw_data` | 458-470 | 读取原始数据（分发到 UDP 或文本） |
| `_read_udp_data` | 472-516 | UDP 异步数据接收 |

### 4.3 RouterInterface 类核心方法

**文件**: `v1/src/hardware/router_interface.py`

| 方法 | 行号 | 功能 |
|-----|------|------|
| `__init__` | 25-52 | 配置验证、连接参数设置 |
| `connect` | 72-93 | asyncssh 连接建立 |
| `disconnect` | 95-101 | SSH 连接关闭 |
| `execute_command` | 103-135 | 远程命令执行（带重试） |
| `get_csi_data` | 137-150 | 获取 CSI 数据（调用 iwlist） |
| `configure_csi_monitoring` | 167-186 | 配置 CSI 监控通道 |
| `health_check` | 188-199 | 路由器健康检查 |

### 4.4 测试文件引用

| 测试文件 | 测试重点 |
|---------|---------|
| `v1/tests/unit/test_csi_extractor.py` | CSIExtractor 单元测试（264行） |
| `v1/tests/unit/test_router_interface.py` | RouterInterface 单元测试（244行） |
| `v1/tests/unit/test_esp32_binary_parser.py` | ADR-018 二进制解析测试（206行） |
| `v1/tests/integration/test_csi_pipeline.py` | CSI 流水线集成测试（353行） |

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
__init__.py
    │
    ├── (被导入) src/hardware/csi_extractor.py
    │       ├── CSIData (数据类)
    │       ├── CSIExtractor (主提取器)
    │       ├── ESP32CSIParser (CSV解析器)
    │       ├── ESP32BinaryParser (二进制解析器)
    │       └── RouterCSIParser (路由器解析器)
    │
    └── (被导入) src/hardware/router_interface.py
            ├── RouterInterface (SSH接口)
            └── RouterConnectionError (异常)
```

### 5.2 外部调用方

```
src/api/dependencies.py
    └── get_hardware_service() → HardwareService

src/services/pose_service.py
    └── from src.hardware.csi_extractor import CSIData

src/services/health_check.py
    └── _check_hardware_health() → hardware_service.get_status()

src/core/csi_processor.py
    └── from ..hardware.csi_extractor import CSIData

data/proof/verify.py
    └── from src.hardware.csi_extractor import CSIData
```

### 5.3 第三方依赖

| 包名 | 用途 | 版本要求 |
|-----|------|---------|
| `numpy` | 数组操作、CSI 数据存储 | >=1.21.0 |
| `asyncssh` | 异步 SSH 连接路由器 | >=2.13.0 |
| `scipy` | 信号处理（FFT、窗函数） | >=1.9.0 |
| `asyncio` | 异步 I/O（UDP 数据接收） | 标准库 |
| `struct` | 二进制数据解析 | 标准库 |

### 5.4 配置依赖

**文件**: `v1/src/config/domains.py`

```python
class HardwareType(str, Enum):
    """Hardware types for WiFi devices."""
    ROUTER = "router"
    ACCESS_POINT = "access_point"
    REPEATER = "repeater"
    MESH_NODE = "mesh_node"
    CUSTOM = "custom"

@dataclass
class RouterConfig:
    """Configuration for a WiFi router/device."""
    router_id: str
    name: str
    hardware_type: HardwareType
    ip_address: str
    mac_address: str
    interface: str = "wlan0"
    channel: int = 6
    csi_enabled: bool = True
    csi_rate: int = 100  # Hz
    csi_subcarriers: int = 56
    antenna_count: int = 3
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 6.1.1 高优先级风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| **Atheros CSI 未实现** | `RouterCSIParser._parse_atheros_format()` 直接抛出 `CSIExtractionError` | 无法使用 Atheros 路由器采集真实 CSI 数据 |
| **UDP 传输无加密** | ESP32 二进制数据通过明文 UDP 传输 | 数据可被中间人截获、篡改 |
| **SSH 密码硬编码风险** | `router_interface.py` 使用密码认证 | 存在凭证泄露风险，应优先使用密钥认证 |

#### 6.1.2 中优先级风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| **UDP 端口冲突** | 默认使用 5005 端口，可能被其他应用占用 | 启动失败或数据混乱 |
| **无硬件自动发现** | 需要手动配置 ESP32 IP/端口 | 部署复杂度高 |
| **单点故障** | CSIExtractor 与具体硬件绑定 | 硬件故障时无自动切换机制 |

### 6.2 边界条件

#### 6.2.1 数据格式边界

```python
# ESP32 CSV 格式限制
# 格式: CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amp],[phase]
# 最大子载波数: 242 (对应 160MHz 带宽)
# 最大天线数: 4 (MIMO 4x4)

# 二进制格式限制
# I/Q 数据使用有符号 i8 (-128 ~ 127)
# 最大帧大小: 20 + 4*242*2 = 1956 bytes
```

#### 6.2.2 性能边界

| 指标 | 当前值 | 瓶颈 |
|-----|-------|------|
| 采样率 | 100 Hz | UDP 缓冲区大小、网络延迟 |
| 子载波数 | 56 (20MHz) / 114 (40MHz) / 242 (80MHz) | ESP32 内存限制 |
| 并发连接 | 1（单 extractor） | 需要多实例支持 |
| 历史缓存 | 500 帧 | 内存限制，约 5 秒@100Hz |

### 6.3 改进建议

#### 6.3.1 短期改进（1-2周）

1. **实现 Atheros CSI 解析器**
   ```python
   # 参考 Atheros CSI Tool 二进制格式规范
   # https://github.com/xieyaxiongfly/Atheros-CSI-Tool
   class AtherosCSIParser:
       def parse(self, raw_data: bytes) -> CSIData:
           # 实现标准 Atheros 格式解析
           pass
   ```

2. **添加 UDP 数据校验**
   ```python
   # 在二进制帧中添加 CRC32 校验字段
   # 修改 ADR-018 格式：保留字段改为 CRC32
   ```

3. **支持 SSH 密钥认证**
   ```python
   # RouterInterface 添加 key-based auth 支持
   asyncssh.connect(
       host,
       client_keys=['/path/to/private_key'],
       # 替代 password 认证
   )
   ```

#### 6.3.2 中期改进（1-2月）

1. **硬件热插拔支持**
   - 实现硬件健康检查守护进程
   - 自动故障转移机制
   - 动态添加/移除硬件节点

2. **数据压缩传输**
   - 对 CSI 数据进行 delta 编码
   - 使用 zlib/lz4 压缩 UDP  payload
   - 预期减少 50-70% 带宽占用

3. **多硬件聚合**
   ```python
   class CSIAggregator:
       """Aggregate CSI data from multiple hardware sources."""
       def __init__(self):
           self.extractors: Dict[str, CSIExtractor] = {}
       
       async def extract_from_all(self) -> Dict[str, CSIData]:
           # 并发从所有硬件提取数据
           pass
   ```

#### 6.3.3 长期改进（3-6月）

1. **标准化 CSI 采集协议**
   - 参考 IEEE 802.11n/ac/ax 标准
   - 定义与硬件无关的 CSI 元数据格式
   - 支持 Nexmon、Atheros、Intel 5300 等多种固件

2. **边缘计算支持**
   - 在 ESP32 端实现预处理（滤波、降采样）
   - 减少传输带宽和中心端计算压力

3. **安全增强**
   - UDP over DTLS 加密传输
   - 硬件身份认证（设备证书）
   - 数据完整性校验（HMAC）

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|-----|------|------|
| 可读性 | ★★★★☆ | 类型注解完善，文档字符串清晰 |
| 可测试性 | ★★★★☆ | 依赖注入友好，Mock 支持良好 |
| 异常处理 | ★★★☆☆ | 自定义异常体系完整，但部分错误消息可优化 |
| 性能 | ★★★☆☆ | 使用 asyncio 异步 I/O，但无连接池 |
| 安全性 | ★★☆☆☆ | UDP 明文传输，SSH 密码认证 |

---

## 7. 验证与测试

### 7.1 信任终止开关（Trust Kill Switch）

**文件**: `v1/data/proof/verify.py`

该脚本用于验证 CSI 处理流水线的**确定性输出**：

```bash
# 运行验证
python v1/data/proof/verify.py

# 输出示例：
# VERDICT: PASS
# Pipeline hash: a1b2c3d4...
```

验证原理：
1. 加载预生成的参考 CSI 信号（JSON 格式）
2. 通过实际 `CSIProcessor` 处理数据
3. 计算输出特征的 SHA-256 哈希
4. 与预期哈希值比对

### 7.2 测试覆盖率

```bash
# 运行硬件模块测试
cd v1 && pytest tests/unit/test_csi_extractor*.py tests/unit/test_router_interface.py -v

# 运行集成测试
pytest tests/integration/test_csi_pipeline.py -v
```

---

## 8. 总结

`v1/src/hardware/__init__.py` 作为硬件抽象层的入口模块，虽然代码极简，但承担着**定义模块边界**和**暴露公共接口**的重要职责。整个硬件子系统通过 `CSIExtractor` 和 `RouterInterface` 实现了对 ESP32 和路由器的统一访问，支持 CSV 文本和 ADR-018 二进制两种 CSI 数据格式。

当前实现的主要限制在于：
1. Atheros CSI 解析器尚未实现（仅抛出异常）
2. UDP 数据传输无加密
3. 缺乏硬件自动发现和故障转移机制

建议优先实现 Atheros CSI 解析器以支持生产环境部署，同时逐步引入数据压缩和安全传输机制。

---

*文档生成时间: 2026-04-05*  
*研究范围: v1/src/hardware/ 目录及其上下游依赖*  
*排除范围: README、docs、Docs 等文档目录*
