# test_esp32_binary_parser.py 深度研究报告

## 1. 场景与职责

### 1.1 文件定位
本测试文件是 **ESP32 二进制 CSI 数据解析器** 的单元测试套件，专门测试 ADR-018 协议格式的二进制帧解析，位于 `v1/tests/unit/test_esp32_binary_parser.py`。

### 1.2 核心职责
- **ADR-018 协议验证**: 验证 ESP32BinaryParser 对 ADR-018 二进制帧的正确解析
- **边界条件测试**: 验证帧长度、Magic 号等边界条件的处理
- **UDP 传输测试**: 验证通过 UDP 协议接收和解码二进制 CSI 数据
- **多天线支持**: 验证多天线配置下的帧解析

### 1.3 测试范围
| 测试类别 | 覆盖内容 |
|---------|---------|
| 帧解析测试 | 有效帧、多天线帧、I/Q 数据计算 |
| 错误处理测试 | 帧过短、Magic 号错误 |
| 网络测试 | UDP 端到端、超时处理 |

---

## 2. 功能点目的

### 2.1 ESP32BinaryParser - ADR-018 二进制解析器

#### 目的
解析 ESP32 设备通过 UDP 发送的二进制 CSI 帧，相比文本格式具有更高的传输效率和更小的数据包体积。

#### 关键特性
1. **固定头部结构**: 20 字节头部包含元数据
2. **紧凑 I/Q 编码**: 每个 I/Q 样本使用 2 个有符号字节
3. **自动带宽推断**: 根据子载波数量推断信道带宽
4. **元数据提取**: 节点 ID、序列号、RSSI、噪声底

### 2.2 ADR-018 协议

#### 背景
ADR-018 (Architecture Decision Record 018) 定义了 ESP32 CSI 数据的二进制传输格式，用于替代低效的文本 CSV 格式。

#### 设计目标
- 减少传输带宽 (相比文本格式减少 ~60%)
- 降低解析开销 (结构化二进制 vs 字符串解析)
- 支持多节点区分 (Node ID 字段)
- 提供数据完整性验证 (Magic + 序列号)

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 二进制帧解析流程
```python
def parse(self, raw_data: bytes) -> CSIData:
    1. 验证帧长度 >= HEADER_SIZE (20字节)
    2. 解包头部: struct.unpack_from('<IBBHIIBB2x', raw_data, 0)
       - Magic (4 bytes)
       - Node ID (1 byte)
       - 天线数 (1 byte)
       - 子载波数 (2 bytes)
       - 频率 MHz (4 bytes)
       - 序列号 (4 bytes)
       - RSSI (1 byte, 有符号)
       - 噪声底 (1 byte, 有符号)
    3. 验证 Magic == 0xC5110001
    4. 计算期望帧长度 = 20 + n_antennas * n_subcarriers * 2
    5. 解包 I/Q 数据: struct.unpack_from(f'<{iq_count * 2}b', ...)
    6. 计算幅度: sqrt(I² + Q²)
    7. 计算相位: arctan2(Q, I)
    8. 推断带宽: 根据子载波数 (56→20MHz, 114→40MHz, 242→80MHz)
    9. 构造 CSIData 对象返回
```

#### 3.1.2 UDP 数据读取流程 (CSIExtractor._read_udp_data)
```python
async def _read_udp_data() -> bytes:
    1. 从配置获取 aggregator_host 和 aggregator_port
    2. 创建 asyncio.Future 用于接收数据
    3. 定义 _UdpProtocol(asyncio.DatagramProtocol):
       - datagram_received(): 收到数据时设置 Future 结果
       - error_received(): 发生错误时设置 Future 异常
    4. 创建 UDP 端点: create_datagram_endpoint(...)
    5. 使用 asyncio.wait_for 等待 Future 完成或超时
    6. 超时抛出 CSIExtractionError
    7. 重置 Future 供下次读取使用
    8. 返回接收到的字节数据
```

### 3.2 数据结构

#### 3.2.1 ADR-018 帧头部 (20 bytes)
| 偏移 | 大小 | 字段 | 类型 | 说明 |
|-----|------|------|------|------|
| 0 | 4 | Magic | uint32 LE | 0xC5110001 |
| 4 | 1 | Node ID | uint8 | 节点标识 (1-255) |
| 5 | 1 | Num Antennas | uint8 | 天线数量 |
| 6 | 2 | Num Subcarriers | uint16 LE | 子载波数量 |
| 8 | 4 | Frequency MHz | uint32 LE | 信道中心频率 |
| 12 | 4 | Sequence | uint32 LE | 帧序列号 |
| 16 | 1 | RSSI | int8 | 接收信号强度 (dBm) |
| 17 | 1 | Noise Floor | int8 | 噪声底 (dBm) |
| 18 | 2 | Reserved | - | 对齐填充 |

#### 3.2.2 I/Q 数据布局
```
头部 (20 bytes) + I/Q 数据 (N * 2 bytes)

I/Q 数据格式:
[I0, Q0, I1, Q1, I2, Q2, ...]  (每个值 1 字节，有符号)

总数据量 = 20 + n_antennas * n_subcarriers * 2 bytes

示例 (1 天线, 4 子载波):
[I0, Q0, I1, Q1, I2, Q2, I3, Q3] = 8 bytes
总帧大小 = 20 + 8 = 28 bytes
```

#### 3.2.3 struct 格式字符串解析
```python
HEADER_FMT = '<IBBHIIBB2x'

<  : 小端序 (Little Endian)
I  : 4 字节无符号整数 (Magic)
B  : 1 字节无符号整数 (Node ID)
B  : 1 字节无符号整数 (天线数)
H  : 2 字节无符号整数 (子载波数)
I  : 4 字节无符号整数 (频率)
I  : 4 字节无符号整数 (序列号)
B  : 1 字节无符号整数 (RSSI)
B  : 1 字节无符号整数 (噪声底)
2x : 2 字节填充 (跳过)
```

### 3.3 协议与命令

#### 3.3.1 Magic Number
- **值**: `0xC5110001`
- **含义**: 
  - `C5`: CSI 标识
  - `11`: 版本 1.1
  - `0001`: 格式标识
- **字节序**: 小端序 (文件中的顺序: 01 00 11 C5)

#### 3.3.2 带宽推断规则
```python
if n_subcarriers <= 56:
    bandwidth = 20e6   # 20 MHz (802.11n/g)
elif n_subcarriers <= 114:
    bandwidth = 40e6   # 40 MHz (802.11n)
elif n_subcarriers <= 242:
    bandwidth = 80e6   # 80 MHz (802.11ac)
else:
    bandwidth = 160e6  # 160 MHz (802.11ac/ax)
```

#### 3.3.3 RSSI 和噪声底转换
```python
# 从 uint8 转换为有符号 int8
rssi = rssi_u8 if rssi_u8 < 128 else rssi_u8 - 256
noise_floor = noise_u8 if noise_u8 < 128 else noise_u8 - 256

# SNR 计算
snr = float(rssi - noise_floor)
```

### 3.4 测试辅助函数

#### 3.4.1 build_binary_frame - 测试帧构建器
```python
def build_binary_frame(
    node_id: int = 1,
    n_antennas: int = 1,
    n_subcarriers: int = 4,
    freq_mhz: int = 2437,
    sequence: int = 0,
    rssi: int = -50,
    noise_floor: int = -90,
    iq_pairs: list = None,
) -> bytes:
    """构建 ADR-018 测试帧"""
    # 默认 I/Q 数据
    if iq_pairs is None:
        iq_pairs = [(i % 50, (i * 2) % 50) for i in range(n_antennas * n_subcarriers)]
    
    # 转换有符号值为无符号字节
    rssi_u8 = rssi & 0xFF
    noise_u8 = noise_floor & 0xFF
    
    # 打包头部
    header = struct.pack(HEADER_FMT, MAGIC, node_id, n_antennas, ...)
    
    # 打包 I/Q 数据
    iq_data = b''.join(struct.pack('<bb', i, q) for i, q in iq_pairs)
    
    return header + iq_data
```

---

## 4. 关键代码路径与文件引用

### 4.1 源文件路径
| 文件路径 | 说明 |
|---------|------|
| `v1/src/hardware/csi_extractor.py` | ESP32BinaryParser 主实现 |
| `v1/tests/unit/test_esp32_binary_parser.py` | 本测试文件 |

### 4.2 核心类关系
```
ESP32BinaryParser
├── MAGIC = 0xC5110001
├── HEADER_SIZE = 20
├── HEADER_FMT = '<IBBHIIBB2x'
│
└── parse(raw_data: bytes) → CSIData
    ├── 长度验证
    ├── 头部解包
    ├── Magic 验证
    ├── I/Q 解包
    ├── 幅度/相位计算
    └── CSIData 构造
```

### 4.3 测试覆盖路径

#### 4.3.1 基础解析测试 (TestESP32BinaryParser)
- `test_parse_valid_binary_frame`
  - 测试有效 ADR-018 帧解析
  - 验证幅度计算: I=3, Q=4 → amplitude=5.0
  - 验证元数据提取: node_id, sequence, rssi, noise_floor

- `test_parse_frame_too_short`
  - 测试帧长度 < 20 字节时抛出 CSIParseError
  - 验证错误消息包含 "too short"

- `test_parse_invalid_magic`
  - 测试错误 Magic 号时抛出 CSIParseError
  - 验证错误消息包含 "Invalid magic"

- `test_parse_multi_antenna_frame`
  - 测试 3 天线 × 4 子载波配置
  - 验证输出数组形状 (3, 4)

#### 4.3.2 UDP 网络测试
- `test_udp_read_with_mock_server`
  - 创建临时 UDP 套接字
  - 后台线程发送测试帧
  - 验证 CSIExtractor 正确接收和解析
  - 验证元数据完整性

- `test_udp_timeout`
  - 配置无数据发送的端口
  - 验证超时抛出 CSIExtractionError
  - 验证错误消息包含 "timed out"

---

## 5. 依赖与外部交互

### 5.1 Python 标准库依赖
| 模块 | 用途 |
|------|------|
| `asyncio` | 异步 UDP 通信 |
| `struct` | 二进制数据打包/解包 |
| `socket` | UDP 套接字创建 (测试) |
| `threading` | 后台发送线程 (测试) |
| `time` | 发送延迟 (测试) |
| `math` | 数学运算 (测试验证) |

### 5.2 第三方库依赖
| 库 | 用途 |
|---|------|
| `numpy` | 数组操作、幅度/相位计算 |
| `pytest` | 测试框架 |

### 5.3 内部模块依赖
```python
from hardware.csi_extractor import (
    ESP32BinaryParser,
    CSIExtractor,
    CSIParseError,
    CSIExtractionError,
)
```

### 5.4 硬件交互
- **ESP32 设备**: 通过 UDP 发送 ADR-018 格式帧
- **聚合器**: CSIExtractor 作为 UDP 服务器监听指定端口
- **网络拓扑**: ESP32 (发送) → 网络 → CSIExtractor (接收)

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 协议风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 无 CRC 校验 | 中 | 帧无校验和，无法检测传输错误 |
| 固定字节序 | 低 | 仅支持小端序，大端系统需转换 |
| 无压缩 | 低 | I/Q 数据为原始字节，未压缩 |

#### 6.1.2 实现风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 单帧 UDP | 中 | 大帧可能超过 MTU 导致分片 |
| 无序列号检查 | 中 | 不检测丢包或乱序 |
| 无流量控制 | 低 | 发送方可能溢出接收缓冲区 |

#### 6.1.3 测试风险
| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 无压力测试 | 中 | 未测试高频率 (>100Hz) 数据接收 |
| 无乱序测试 | 低 | 未测试 UDP 乱序处理 |
| 无丢包测试 | 低 | 未测试丢包恢复机制 |

### 6.2 边界条件

#### 6.2.1 已处理的边界
- 帧长度不足检测 (CSIParseError)
- Magic 号不匹配检测 (CSIParseError)
- UDP 超时处理 (CSIExtractionError)
- I/Q 数据长度验证

#### 6.2.2 潜在边界问题
- **超大帧**: 未定义最大帧大小限制 (如 4 天线 × 242 子载波 = 20 + 1936 = 1956 字节)
- **零值 I/Q**: I=0, Q=0 时相位为 0，可能与其他有效数据混淆
- **RSSI 溢出**: RSSI 值超出 int8 范围 (-128 ~ 127) 时截断

### 6.3 改进建议

#### 6.3.1 协议增强
1. **添加 CRC 校验**
   ```python
   # 在头部添加 2 字节 CRC16
   HEADER_FMT = '<IBBHIIBB2xH'  # 添加 CRC 字段
   
   import crcmod
   crc16 = crcmod.predefined.mkPredefinedCrcFun('crc-ccitt-false')
   crc = crc16(raw_data[:-2])
   ```

2. **添加版本字段**
   ```python
   # 扩展 Magic 为 Magic + Version
   # Magic: 0xC5110001
   # Version: 0x0001 (支持未来协议升级)
   ```

3. **支持分片传输**
   ```python
   # 添加分片标识字段
   # flags: 1 byte (bit 0: 是否分片, bit 1: 是否最后一片)
   # fragment_id: 1 byte
   ```

#### 6.3.2 实现改进
1. **序列号检查**
   ```python
   class ESP32BinaryParser:
       def __init__(self):
           self._last_sequence = None
           self._dropped_frames = 0
       
       def parse(self, raw_data):
           # ... 解析 ...
           if self._last_sequence is not None:
               expected = (self._last_sequence + 1) & 0xFFFFFFFF
               if sequence != expected:
                   self._dropped_frames += 1
           self._last_sequence = sequence
   ```

2. **批量接收优化**
   ```python
   # 使用环形缓冲区批量接收
   class CircularBuffer:
       def __init__(self, size=1024):
           self.buffer = [None] * size
           self.head = 0
           self.tail = 0
   ```

3. **数据压缩**
   ```python
   # 使用差分编码压缩 I/Q 数据
   # 或使用 zlib 压缩整个帧
   ```

#### 6.3.3 测试增强
1. **压力测试**
   ```python
   def test_high_frequency_reception():
       # 模拟 1000Hz 数据接收
       # 验证无丢包、无内存泄漏
   ```

2. **网络异常测试**
   ```python
   def test_packet_loss_recovery():
       # 模拟 10% 丢包率
       # 验证系统稳定性
   
   def test_out_of_order_packets():
       # 模拟乱序到达
       # 验证序列号检测
   ```

3. **模糊测试**
   ```python
   import hypothesis.strategies as st
   from hypothesis import given
   
   @given(st.binary(min_size=20, max_size=2000))
   def test_fuzz_parse(raw_data):
       # 使用随机数据测试解析器鲁棒性
       try:
           parser.parse(raw_data)
       except CSIParseError:
       pass  # 预期行为
   ```

#### 6.3.4 监控增强
1. **统计信息收集**
   ```python
   class ESP32BinaryParser:
       def get_statistics(self):
           return {
               'frames_received': self._frames_received,
               'frames_dropped': self._frames_dropped,
               'bytes_received': self._bytes_received,
               'parse_errors': self._parse_errors,
           }
   ```

2. **延迟测量**
   ```python
   # 在头部添加发送时间戳
   # 接收时计算传输延迟
   latency = receive_time - frame_timestamp
   ```

---

## 7. 附录

### 7.1 ADR-018 协议规范
- **文档**: `docs/adr/ADR-018-esp32-binary-frame-format.md` (假设路径)
- **状态**: Accepted
- **作者**: WiFi-DensePose Team

### 7.2 相关测试文件
- `test_csi_standalone.py`: 包含 ESP32 文本格式测试
- `test_esp32_binary_parser.py`: 本文件，专注于二进制格式

### 7.3 ESP32 固件要求
- 必须启用 CSI 功能
- 必须配置为 UDP 发送模式
- 必须遵循 ADR-018 帧格式

### 7.4 网络配置建议
```python
# 推荐配置
config = {
    'hardware_type': 'esp32',
    'parser_format': 'binary',
    'aggregator_host': '0.0.0.0',  # 监听所有接口
    'aggregator_port': 5005,        # 默认端口
    'buffer_size': 2048,            # 足够大的缓冲区
    'timeout': 2.0,                 # 2 秒超时
}
```
