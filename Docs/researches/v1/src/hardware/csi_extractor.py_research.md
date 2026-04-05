# v1/src/hardware/csi_extractor.py 研究文档

## 场景与职责

`csi_extractor.py` 是 WiFi-DensePose 系统的核心硬件交互模块，负责从 WiFi 硬件设备（ESP32、路由器等）提取信道状态信息（Channel State Information, CSI）数据。CSI 数据包含 WiFi 信号的幅度和相位信息，是后续人体姿态估计的基础数据源。

### 在系统中的定位
- **所属模块**: `v1/src/hardware/` - 硬件抽象层
- **上层调用方**:
  - `v1/src/core/csi_processor.py` - 调用 `CSIData` 进行数据处理
  - `v1/src/services/hardware_service.py` - 通过硬件服务层间接调用
  - `v1/tests/unit/test_csi_extractor*.py` - 单元测试
  - `v1/tests/integration/test_csi_pipeline.py` - 集成测试
- **依赖方**:
  - `v1/src/hardware/router_interface.py` - 通过相对导入使用 `CSIData`

## 功能点目的

### 1. CSI 数据结构定义 (`CSIData`)
定义标准化的 CSI 数据结构，包含：
- 时间戳、幅度/相位数组、频率、带宽
- 子载波数量、天线数量、信噪比
- 元数据字典

### 2. 多硬件类型解析器
支持多种硬件设备的 CSI 数据格式：
- **ESP32CSIParser**: 解析 ESP32 的文本格式 CSI 数据
- **ESP32BinaryParser**: 解析 ADR-018 规范的二进制帧格式
- **RouterCSIParser**: 解析路由器 CSI 数据（Atheros 格式预留）

### 3. 统一提取器 (`CSIExtractor`)
提供统一的 CSI 数据提取接口：
- 硬件连接管理（连接/断开）
- 数据提取与解析
- 数据验证
- 流式数据采集
- 重试机制

## 具体技术实现

### 关键数据结构

#### CSIData (行 31-42)
```python
@dataclass
class CSIData:
    timestamp: datetime
    amplitude: np.ndarray      # 形状: (num_antennas, num_subcarriers)
    phase: np.ndarray          # 形状: (num_antennas, num_subcarriers)
    frequency: float           # Hz
    bandwidth: float           # Hz
    num_subcarriers: int
    num_antennas: int
    snr: float
    metadata: Dict[str, Any]
```

#### ADR-018 二进制帧格式 (行 133-152)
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

### 关键流程

#### ESP32 文本格式解析流程 (行 56-131)
1. 验证数据非空
2. 解码 UTF-8 并验证 `CSI_DATA:` 前缀
3. 解析 CSV 字段：timestamp, antennas, subcarriers, freq, bw, snr
4. 解析幅度/相位数组（交错存储）
5. 重塑为 (antennas, subcarriers) 形状
6. 返回 `CSIData` 对象

#### 二进制帧解析流程 (行 154-230)
1. 验证帧长度 >= 20 字节头部
2. 解包头部字段（magic, node_id, n_antennas, n_subcarriers, freq, seq, rssi, noise）
3. 验证 magic number (0xC5110001)
4. 将有符号字节转换为数值
5. 解析 I/Q 数据对
6. 计算幅度: `sqrt(I² + Q²)`
7. 计算相位: `arctan2(Q, I)`
8. 根据子载波数量推断带宽

#### UDP 数据读取流程 (行 472-516)
```python
async def _read_udp_data(self) -> bytes:
    # 1. 创建 UDP 端点
    # 2. 使用 asyncio DatagramProtocol 接收数据
    # 3. 设置超时处理
    # 4. 重置 future 以供下次读取
```

### 异常体系

| 异常类 | 用途 | 触发条件 |
|--------|------|----------|
| `CSIParseError` | 解析错误 | 数据格式无效、空数据 |
| `CSIValidationError` | 验证错误 | 数据值超出有效范围 |
| `CSIExtractionError` | 提取错误 | 硬件连接失败、超时 |

### 配置参数

#### CSIExtractor 配置 (行 280-314)
```python
{
    'hardware_type': 'esp32' | 'router',
    'parser_format': 'binary' | None,  # 二进制模式开关
    'sampling_rate': int,              # Hz
    'buffer_size': int,
    'timeout': float,                  # 秒
    'validation_enabled': bool,
    'retry_attempts': int,
    # UDP 配置（二进制模式）
    'aggregator_host': str,
    'aggregator_port': int
}
```

## 关键代码路径与文件引用

### 类继承与协议关系
```
CSIParser (Protocol)
    ├── ESP32CSIParser
    ├── ESP32BinaryParser
    └── RouterCSIParser

CSIExtractor
    └── parser: CSIParser (运行时注入)
```

### 核心方法调用链
```
CSIExtractor.extract_csi()
    ├── _read_raw_data()
    │   ├── _read_udp_data()  # 二进制模式
    │   └── placeholder       # 文本模式
    ├── parser.parse()
    │   ├── ESP32CSIParser.parse()
    │   ├── ESP32BinaryParser.parse()
    │   └── RouterCSIParser.parse()
    └── validate_csi_data()
```

### 测试覆盖
| 测试文件 | 覆盖范围 |
|----------|----------|
| `test_csi_extractor_tdd.py` | 伦敦学派 TDD 测试 |
| `test_csi_extractor_tdd_complete.py` | 100% 覆盖测试 |
| `test_esp32_binary_parser.py` | ADR-018 二进制格式测试 |
| `test_csi_pipeline.py` | 集成测试 |

## 依赖与外部交互

### 外部依赖
| 包 | 用途 |
|----|------|
| `numpy` | 数组操作、数学计算 |
| `asyncio` | 异步 I/O |
| `struct` | 二进制数据解包 |
| `datetime` | 时间戳处理 |
| `typing` | 类型注解 |
| `dataclasses` | 数据类定义 |
| `logging` | 日志记录 |

### 内部依赖
| 模块 | 关系 |
|------|------|
| `router_interface.py` | 被依赖方使用 `CSIData` |

## 风险、边界与改进建议

### 已知限制

1. **Atheros 格式未实现** (行 259-274)
   ```python
   raise CSIExtractionError(
       "Atheros CSI format parsing is not yet implemented. "
       "..."
   )
   ```
   - 仅支持 ESP32 格式，路由器 CSI 需要额外开发

2. **UDP 单包限制**
   - 每次 `extract_csi()` 调用只读取一个 UDP 包
   - 高采样率场景可能丢包

3. **带宽推断简化** (行 204-211)
   ```python
   if n_subcarriers <= 56:
       bandwidth = 20e6
   elif n_subcarriers <= 114:
       bandwidth = 40e6
   # ...
   ```
   - 基于子载波数量的启发式推断，可能不准确

4. **SNR 范围硬编码** (行 421-422)
   ```python
   if csi_data.snr < -50 or csi_data.snr > 50:
       raise CSIValidationError("Invalid SNR value")
   ```
   - 固定范围可能不适用于所有硬件

### 改进建议

1. **Atheros 解析器实现**
   - 参考 Atheros CSI Tool 文档实现二进制解析
   - 支持 Nexmon 固件格式

2. **UDP 缓冲区优化**
   ```python
   # 建议: 批量读取模式
   async def extract_csi_batch(self, batch_size: int) -> List[CSIData]:
       # 实现批量读取减少系统调用
   ```

3. **配置化验证规则**
   ```python
   # 将验证规则外置到配置
   validation_rules = {
       'snr_range': (config.min_snr, config.max_snr),
       'frequency_range': (config.min_freq, config.max_freq)
   }
   ```

4. **性能监控**
   - 添加提取延迟指标
   - 统计丢包率

### 安全考虑

1. **命令注入防护** (行 177-181)
   ```python
   # 当前实现有验证
   if not isinstance(channel, int) or not (1 <= channel <= 196):
       raise ValueError(f"Invalid WiFi channel: {channel}")
   ```
   - 已通过类型和范围检查防护

2. **UDP 端口安全**
   - 默认绑定 `0.0.0.0`，建议可配置为 `127.0.0.1`

### 测试建议

1. **模糊测试**: 对二进制解析器进行随机输入测试
2. **性能测试**: 高采样率下的 UDP 接收性能
3. **硬件在环测试**: 真实 ESP32 设备测试
