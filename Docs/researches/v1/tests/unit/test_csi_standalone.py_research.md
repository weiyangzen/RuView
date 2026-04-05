# test_csi_standalone.py 深度研究报告

## 1. 场景与职责

### 1.1 文件定位
本测试文件是 **CSI (Channel State Information) 提取器模块** 的独立单元测试套件，采用 **London School TDD (Test-Driven Development)** 方法论编写，位于 `v1/tests/unit/test_csi_standalone.py`。

### 1.2 核心职责
- **硬件抽象测试**: 验证 CSIExtractor 类对不同硬件类型（ESP32、Router）的支持
- **数据解析测试**: 验证 ESP32CSIParser 和 RouterCSIParser 对原始 CSI 数据的解析能力
- **数据验证测试**: 验证 CSIData 数据结构的完整性和有效性校验
- **连接管理测试**: 验证与硬件设备的连接/断开/流式传输功能
- **错误处理测试**: 验证各种异常场景下的错误处理机制

### 1.3 测试范围
| 测试类别 | 覆盖内容 |
|---------|---------|
| 初始化测试 | 配置验证、硬件类型检测、解析器选择 |
| 连接管理 | 连接建立、断开、重试机制 |
| 数据提取 | 同步/异步提取、流式传输、验证开关 |
| 数据验证 | 幅度/相位/频率/SNR 等字段验证 |
| 解析器测试 | ESP32 文本格式、ESP32 二进制格式(ADR-018)、Router Atheros 格式 |

---

## 2. 功能点目的

### 2.1 CSIExtractor - 核心提取器

#### 目的
提供统一的 CSI 数据采集接口，屏蔽底层硬件差异，支持 ESP32 和 Router 两种硬件类型。

#### 关键功能
1. **硬件类型自动检测**: 根据 `hardware_type` 配置自动选择对应的解析器
2. **配置验证**: 确保必需的配置字段存在且值合法
3. **连接管理**: 异步连接/断开硬件设备
4. **数据提取**: 支持单次提取和持续流式传输
5. **数据验证**: 可选的 CSI 数据质量验证
6. **重试机制**: 网络波动时的自动重试

### 2.2 ESP32CSIParser - ESP32 文本格式解析器

#### 目的
解析 ESP32 设备通过串口/WiFi 发送的文本格式 CSI 数据。

#### 数据格式
```
CSI_DATA:<timestamp>,<antennas>,<subcarriers>,<freq_mhz>,<bw_mhz>,<snr>,[amplitude_values],[phase_values]
```

#### 示例
```
CSI_DATA:1234567890,3,56,2400,20,15.5,1.0,2.0,3.0,...,0.5,1.5,2.5,...
```

### 2.3 ESP32BinaryParser - ESP32 二进制格式解析器 (ADR-018)

#### 目的
解析 ESP32 设备通过 UDP 发送的二进制格式 CSI 数据，遵循 ADR-018 协议规范。

#### 二进制帧结构 (20字节头 + N*2字节 I/Q 数据)
| 偏移 | 大小 | 字段 | 说明 |
|-----|------|------|------|
| 0 | 4 | Magic | 0xC5110001 (小端) |
| 4 | 1 | Node ID | 节点标识 |
| 5 | 1 | 天线数 | 1-255 |
| 6 | 2 | 子载波数 | 小端 u16 |
| 8 | 4 | 频率(MHz) | 小端 u32 |
| 12 | 4 | 序列号 | 小端 u32 |
| 16 | 1 | RSSI | 有符号 i8 |
| 17 | 1 | 噪声底 | 有符号 i8 |
| 18 | 2 | 保留 | 对齐填充 |
| 20 | N*2 | I/Q 数据 | 每个子载波 2 字节 (i8, i8) |

### 2.4 RouterCSIParser - 路由器 CSI 解析器

#### 目的
解析支持 CSI 功能的路由器（如 Atheros 芯片方案）输出的数据。

#### 当前状态
- Atheros 格式解析 **尚未实现**，会抛出 `CSIExtractionError`
- 预留了扩展接口，支持未来添加 Nexmon 等其他固件格式

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CSIExtractor 初始化流程
```python
def __init__(self, config, logger):
    1. _validate_config(config)  # 验证必需字段
    2. 根据 hardware_type 选择解析器:
       - 'esp32' + parser_format='binary' → ESP32BinaryParser
       - 'esp32' → ESP32CSIParser
       - 'router' → RouterCSIParser
    3. 初始化连接状态 is_connected = False
```

#### 3.1.2 CSI 数据提取流程
```python
async def extract_csi():
    1. 检查 is_connected，否则抛出 CSIParseError
    2. 进入重试循环 (最多 retry_attempts 次)
    3. 调用 _read_raw_data() 获取原始字节
       - 二进制模式: 通过 UDP 接收 ADR-018 帧
       - 文本模式: 返回占位符数据
    4. 调用 parser.parse(raw_data) 解析为 CSIData
    5. 如启用验证，调用 validate_csi_data()
    6. 返回 CSIData 对象
```

#### 3.1.3 二进制 UDP 数据读取流程
```python
async def _read_udp_data():
    1. 从配置获取 aggregator_host 和 aggregator_port
    2. 创建 asyncio.DatagramProtocol 子类
    3. 使用 create_datagram_endpoint 绑定 UDP 套接字
    4. 使用 asyncio.wait_for 等待数据或超时
    5. 超时抛出 CSIExtractionError
    6. 返回接收到的字节数据
```

### 3.2 数据结构

#### 3.2.1 CSIData (数据类)
```python
@dataclass
class CSIData:
    timestamp: datetime      # UTC 时间戳
    amplitude: np.ndarray    # 幅度矩阵 (n_antennas, n_subcarriers)
    phase: np.ndarray        # 相位矩阵 (n_antennas, n_subcarriers)
    frequency: float         # 中心频率 (Hz)
    bandwidth: float         # 带宽 (Hz)
    num_subcarriers: int     # 子载波数量
    num_antennas: int        # 天线数量
    snr: float              # 信噪比 (dB)
    metadata: Dict[str, Any] # 额外元数据
```

#### 3.2.2 配置字典结构
```python
esp32_config = {
    'hardware_type': 'esp32',        # 必需: 'esp32' 或 'router'
    'sampling_rate': 100,            # 必需: 采样率 (Hz)
    'buffer_size': 1024,             # 必需: 缓冲区大小
    'timeout': 5.0,                  # 必需: 超时时间 (秒)
    'validation_enabled': True,      # 可选: 是否启用数据验证
    'retry_attempts': 3,             # 可选: 重试次数
    'parser_format': 'binary',       # 可选: 'binary' 或默认文本
    'aggregator_host': '0.0.0.0',    # 二进制模式: UDP 监听地址
    'aggregator_port': 5005,         # 二进制模式: UDP 监听端口
}
```

### 3.3 协议与命令

#### 3.3.1 ADR-018 二进制协议
- **Magic Number**: `0xC5110001` (小端序)
- **Header Format**: `<IBBHIIBB2x` (struct 格式字符串)
  - `<`: 小端序
  - `I`: 4字节无符号整数 (Magic)
  - `B`: 1字节无符号整数 (Node ID)
  - `B`: 1字节无符号整数 (天线数)
  - `H`: 2字节无符号整数 (子载波数)
  - `I`: 4字节无符号整数 (频率)
  - `I`: 4字节无符号整数 (序列号)
  - `B`: 1字节无符号整数 (RSSI)
  - `B`: 1字节无符号整数 (噪声底)
  - `2x`: 2字节填充

#### 3.3.2 I/Q 数据计算
```python
# 从 I/Q 值计算幅度和相位
i_vals = np.array(iq_raw[0::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
q_vals = np.array(iq_raw[1::2], dtype=np.float64).reshape(n_antennas, n_subcarriers)
amplitude = np.sqrt(i_vals ** 2 + q_vals ** 2)
phase = np.arctan2(q_vals, i_vals)
```

### 3.4 异常类型

| 异常类 | 用途 | 触发条件 |
|-------|------|---------|
| `CSIParseError` | 解析错误 | 数据格式无效、空数据、连接未建立 |
| `CSIValidationError` | 验证错误 | 幅度/相位为空、频率/带宽无效、SNR 超出范围 |
| `CSIExtractionError` | 提取错误 | UDP 超时、硬件连接失败、Atheros 格式未实现 |

---

## 4. 关键代码路径与文件引用

### 4.1 源文件路径
| 文件路径 | 说明 |
|---------|------|
| `v1/src/hardware/csi_extractor.py` | CSI 提取器主实现 |
| `v1/tests/unit/test_csi_standalone.py` | 本测试文件 |

### 4.2 核心类关系
```
CSIExtractor
├── ESP32CSIParser (文本格式)
├── ESP32BinaryParser (ADR-018 二进制格式)
└── RouterCSIParser (路由器格式 - 部分实现)
    └── _parse_atheros_format (未实现)

CSIData (数据类)
```

### 4.3 测试覆盖路径

#### 4.3.1 初始化测试 (test_init_*)
- `test_init_esp32_config`: 验证 ESP32 配置初始化
- `test_init_router_config`: 验证 Router 配置初始化
- `test_init_unsupported_hardware`: 验证不支持硬件类型时抛出 ValueError
- `test_init_without_logger`: 验证无日志器时自动创建

#### 4.3.2 配置验证测试 (test_validation_*)
- `test_validation_missing_fields`: 验证必需字段缺失检测
- `test_validation_negative_sampling_rate`: 验证采样率必须为正
- `test_validation_zero_buffer_size`: 验证缓冲区大小必须为正
- `test_validation_negative_timeout`: 验证超时时间必须为正

#### 4.3.3 连接管理测试 (test_connect_*, test_disconnect_*)
- `test_connect_success`: 模拟成功连接
- `test_connect_failure`: 模拟连接失败
- `test_disconnect_when_connected`: 已连接状态下的断开
- `test_disconnect_when_not_connected`: 未连接状态下的断开

#### 4.3.4 数据提取测试 (test_extract_*)
- `test_extract_not_connected`: 未连接时抛出 CSIParseError
- `test_extract_success_with_validation`: 启用验证的成功提取
- `test_extract_success_without_validation`: 禁用验证的成功提取
- `test_extract_retry_success`: 重试后成功的场景
- `test_extract_retry_failure`: 重试后仍失败的场景

#### 4.3.5 数据验证测试 (test_validate_*)
- `test_validate_success`: 正常数据验证通过
- `test_validate_empty_amplitude`: 空幅度数据检测
- `test_validate_empty_phase`: 空相位数据检测
- `test_validate_invalid_frequency`: 无效频率检测
- `test_validate_invalid_bandwidth`: 无效带宽检测
- `test_validate_invalid_subcarriers`: 无效子载波数检测
- `test_validate_invalid_antennas`: 无效天线数检测
- `test_validate_snr_too_low/high`: SNR 范围检测

#### 4.3.6 流式传输测试 (test_streaming_*)
- `test_streaming_success`: 正常流式传输
- `test_streaming_exception`: 异常处理
- `test_stop_streaming`: 停止流式传输

#### 4.3.7 ESP32 解析器测试 (TestESP32CSIParserStandalone)
- `test_parse_valid_data`: 解析有效 ESP32 文本数据
- `test_parse_empty_data`: 空数据检测
- `test_parse_invalid_format`: 无效格式检测
- `test_parse_value_error`: 数值解析错误处理
- `test_parse_index_error`: 索引越界错误处理

#### 4.3.8 ESP32 二进制解析器测试 (test_esp32_binary_parser.py)
- `test_parse_valid_binary_frame`: 解析有效 ADR-018 帧
- `test_parse_frame_too_short`: 帧长度不足检测
- `test_parse_invalid_magic`: Magic 号不匹配检测
- `test_parse_multi_antenna_frame`: 多天线帧解析
- `test_udp_read_with_mock_server`: UDP 端到端测试
- `test_udp_timeout`: UDP 超时测试

#### 4.3.9 Router 解析器测试 (TestRouterCSIParserStandalone)
- `test_parse_empty_data`: 空数据检测
- `test_parse_atheros_format`: Atheros 格式未实现检测
- `test_parse_unknown_format`: 未知格式检测

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖
| 模块 | 用途 |
|------|------|
| `asyncio` | 异步 I/O 操作 (连接、数据提取、UDP) |
| `struct` | 二进制数据打包/解包 (ADR-018) |
| `dataclasses` | CSIData 数据类定义 |
| `datetime` | 时间戳处理 |
| `logging` | 日志记录 |
| `typing` | 类型注解 |

### 5.2 第三方库依赖
| 库 | 用途 |
|---|------|
| `numpy` | 数值计算、矩阵操作 (幅度/相位数组) |
| `pytest` | 测试框架 |
| `pytest-asyncio` | 异步测试支持 |

### 5.3 硬件交互

#### 5.3.1 ESP32 设备
- **连接方式**: UDP (二进制模式) / 串口或 TCP (文本模式)
- **数据流向**: ESP32 → 聚合器 → CSIExtractor
- **端口配置**: 默认 5005，可配置

#### 5.3.2 Router 设备
- **连接方式**: SSH (通过 RouterInterface)
- **固件要求**: Atheros CSI Tool / Nexmon (当前未完全支持)

### 5.4 测试 Mock 依赖
```python
# 测试中使用 unittest.mock 进行依赖隔离
from unittest.mock import Mock, patch, AsyncMock

# 关键 Mock 点
- _establish_hardware_connection  # 模拟硬件连接
- _close_hardware_connection      # 模拟硬件断开
- _read_raw_data                  # 模拟数据读取
- parser.parse                    # 模拟解析
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 硬件相关风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| Router CSI 未实现 | 高 | Atheros 格式解析抛出异常，无法从路由器采集真实数据 |
| UDP 无连接状态检测 | 中 | UDP 是无连接协议，无法检测对端是否存活 |
| 单线程 UDP 接收 | 中 | 高频率数据可能丢包 |

#### 6.1.2 数据质量风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| SNR 范围硬编码 | 低 | -50 到 50 dB 的验证范围可能不适用于所有场景 |
| 带宽推断简单 | 低 | 仅根据子载波数推断带宽，可能不准确 |
| 无时钟同步 | 中 | 多设备场景下时间戳可能不一致 |

### 6.2 边界条件

#### 6.2.1 已处理的边界
- 空数据检测 (CSIParseError)
- 帧长度不足检测 (CSIParseError)
- Magic 号验证 (CSIParseError)
- 配置字段缺失检测 (ValueError)
- 负值参数检测 (ValueError)
- UDP 超时处理 (CSIExtractionError)

#### 6.2.2 潜在边界问题
- **大数据帧**: 未测试超过 MTU (1500字节) 的 UDP 数据包处理
- **高频采样**: 未测试 >1000Hz 采样率下的性能
- **多天线路由器**: 仅测试了 ESP32，未测试 4x4 MIMO 路由器

### 6.3 改进建议

#### 6.3.1 功能完善
1. **实现 Atheros 解析器**
   ```python
   # 需要实现 Atheros CSI Tool 的二进制格式解析
   # 参考: https://github.com/xieyaxiongfly/Atheros-CSI-Tool
   ```

2. **添加 TCP 支持**
   ```python
   # 当前仅支持 UDP 二进制模式
   # 建议添加 TCP 长连接支持，提供可靠传输选项
   ```

3. **批量数据读取**
   ```python
   # 当前每次 extract_csi() 读取一帧
   # 建议添加批量读取接口，减少系统调用开销
   async def extract_csi_batch(self, count: int) -> List[CSIData]:
   ```

#### 6.3.2 性能优化
1. **UDP 接收优化**
   - 使用环形缓冲区替代单次接收
   - 添加数据包序列号检测丢包

2. **解析优化**
   - 使用 NumPy 向量化操作替代 Python 循环
   - 考虑使用 Cython 或 Numba 加速关键路径

#### 6.3.3 可观测性增强
1. **添加指标收集**
   ```python
   # 类似 PhaseSanitizer 的统计功能
   self._frames_received = 0
   self._frames_dropped = 0
   self._parse_errors = 0
   ```

2. **详细日志**
   - 添加数据包级别的调试日志
   - 记录每次重试的详细信息

#### 6.3.4 测试增强
1. **压力测试**
   - 高频数据接收测试 (1000+ Hz)
   - 长时间运行稳定性测试

2. **集成测试**
   - 与真实 ESP32 设备的集成测试
   - 与 RouterInterface 的端到端测试

3. **模糊测试**
   - 对解析器进行随机数据模糊测试
   - 检测潜在的崩溃和安全问题

---

## 7. 附录

### 7.1 测试标记说明
```python
@pytest.mark.unit      # 单元测试标记
@pytest.mark.tdd       # TDD 风格测试标记
@pytest.mark.london    # London School TDD 标记
@pytest.mark.asyncio   # 异步测试标记
```

### 7.2 相关 ADR
- **ADR-018**: ESP32 Binary CSI Frame Format - 定义了二进制帧结构

### 7.3 相关文档
- `docs/hardware-setup.md`: 硬件设置指南
- `v1/src/hardware/csi_extractor.py`: 主实现文件
