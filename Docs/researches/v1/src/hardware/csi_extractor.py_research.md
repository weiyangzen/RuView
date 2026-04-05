# v1/src/hardware/csi_extractor.py 研究文档

## 场景与职责

CSI (Channel State Information) 提取器是 WiFi-DensePose 系统的核心硬件数据采集组件，负责从 WiFi 设备（ESP32、路由器等）提取原始 CSI 数据并解析为结构化格式。该模块处于系统数据流的最前端，直接决定后续姿态估计的数据质量。

### 核心职责

1. **多硬件支持**：支持 ESP32（文本/二进制格式）和路由器（Atheros 格式）两种 CSI 数据源
2. **数据解析**：将原始字节流解析为结构化的 `CSIData` 对象
3. **数据验证**：对解析后的数据进行有效性校验
4. **流式采集**：支持异步流式数据采集模式
5. **错误处理**：提供详细的错误信息，指导用户排查硬件配置问题

## 功能点目的

### 1. 异常体系 (`CSIParseError`, `CSIValidationError`, `CSIExtractionError`)

**目的**：建立清晰的错误分类体系，区分解析错误、验证错误和采集错误

**设计原则**：
- 不返回随机/占位数据，强制调用方处理真实硬件数据需求
- 错误信息包含故障排查指导，如 "Ensure the ESP32 firmware is configured..."

### 2. 数据结构 (`CSIData`)

**目的**：统一 CSI 数据的内存表示

**字段说明**：
| 字段 | 类型 | 说明 |
|-----|------|------|
| `timestamp` | datetime | UTC 时间戳 |
| `amplitude` | np.ndarray | 幅度矩阵 (n_antennas, n_subcarriers) |
| `phase` | np.ndarray | 相位矩阵 (n_antennas, n_subcarriers) |
| `frequency` | float | 载波频率 (Hz) |
| `bandwidth` | float | 信道带宽 (Hz) |
| `num_subcarriers` | int | 子载波数量 |
| `num_antennas` | int | 天线数量 |
| `snr` | float | 信噪比 (dB) |
| `metadata` | Dict | 扩展元数据 |

### 3. 解析器协议 (`CSIParser`)

**目的**：定义统一的解析器接口，支持多种硬件格式

```python
class CSIParser(Protocol):
    def parse(self, raw_data: bytes) -> CSIData: ...
```

### 4. ESP32 文本解析器 (`ESP32CSIParser`)

**目的**：解析 ESP32 的 CSV 格式 CSI 数据

**格式规范**：
```
CSI_DATA:timestamp,antennas,subcarriers,freq,bw,snr,[amplitude...],[phase...]
```

**关键流程**：
1. 验证数据前缀 `CSI_DATA:`
2. 解析头部字段（时间戳、天线数、子载波数等）
3. 解析幅度/相位数组
4. 单位转换（MHz → Hz）
5. 数据完整性校验

### 5. ESP32 二进制解析器 (`ESP32BinaryParser`)

**目的**：解析 ADR-018 规范定义的二进制 CSI 帧格式

**帧格式**（20 字节头部 + I/Q 数据）：
| Offset | Size | Field | 说明 |
|--------|------|-------|------|
| 0 | 4 | Magic | 0xC5110001 (LE) |
| 4 | 1 | Node ID | 节点标识 |
| 5 | 1 | Num Antennas | 天线数量 |
| 6 | 2 | Num Subcarriers | 子载波数量 (LE u16) |
| 8 | 4 | Frequency MHz | 频率 (LE u32) |
| 12 | 4 | Sequence | 序列号 |
| 16 | 1 | RSSI | 信号强度 (i8) |
| 17 | 1 | Noise Floor | 噪声底 (i8) |
| 18 | 2 | Reserved | 保留 |
| 20 | N×2 | I/Q Pairs | I/Q 采样对 (signed i8) |

**I/Q 到幅度/相位转换**：
```python
amplitude = np.sqrt(i_vals ** 2 + q_vals ** 2)
phase = np.arctan2(q_vals, i_vals)
```

**带宽推断**：根据子载波数量推断带宽
```python
if n_subcarriers <= 56: bandwidth = 20e6      # 20 MHz
elif n_subcarriers <= 114: bandwidth = 40e6   # 40 MHz
elif n_subcarriers <= 242: bandwidth = 80e6   # 80 MHz
else: bandwidth = 160e6                        # 160 MHz
```

### 6. 路由器解析器 (`RouterCSIParser`)

**目的**：预留路由器 CSI 格式支持（当前未实现）

**当前状态**：检测到 `ATHEROS_CSI:` 前缀时抛出 `CSIExtractionError`，提示需要实现 Atheros CSI Tool 二进制格式解析器

### 7. CSI 提取器主类 (`CSIExtractor`)

**目的**：提供统一的 CSI 数据采集接口

**配置参数**：
| 参数 | 类型 | 默认值 | 说明 |
|-----|------|-------|------|
| `hardware_type` | str | 必填 | `esp32` 或 `router` |
| `parser_format` | str | `text` | `text` 或 `binary` |
| `sampling_rate` | int | 必填 | 采样率 (Hz) |
| `buffer_size` | int | 必填 | 缓冲区大小 |
| `timeout` | float | 必填 | 超时时间 (秒) |
| `retry_attempts` | int | 3 | 重试次数 |
| `validation_enabled` | bool | True | 是否启用数据验证 |
| `aggregator_host` | str | `0.0.0.0` | UDP 聚合器地址 |
| `aggregator_port` | int | 5005 | UDP 聚合器端口 |

**核心方法**：

| 方法 | 说明 |
|-----|------|
| `connect()` | 建立硬件连接 |
| `disconnect()` | 断开硬件连接 |
| `extract_csi()` | 提取单帧 CSI 数据（带重试） |
| `start_streaming(callback)` | 启动流式采集 |
| `stop_streaming()` | 停止流式采集 |
| `validate_csi_data()` | 验证 CSI 数据有效性 |

**UDP 数据采集流程** (`_read_udp_data`)：
1. 创建异步 UDP 端点
2. 使用 `_UdpProtocol` 处理数据报接收
3. 设置超时等待数据
4. 重置 Future 以支持连续读取
5. 超时或失败时抛出 `CSIExtractionError`

## 具体技术实现

### 解析器选择与实例化路径

`CSIExtractor.__init__()` 会先调用 `_validate_config()`，然后根据 `hardware_type` 和 `parser_format` 在构造阶段固定解析器类型：

```python
if self.hardware_type == 'esp32':
    if config.get('parser_format') == 'binary':
        self.parser = ESP32BinaryParser()
    else:
        self.parser = ESP32CSIParser()
elif self.hardware_type == 'router':
    self.parser = RouterCSIParser()
```

这个分派是“启动时绑定”而不是“每次提取时动态判断”，好处是：

- 采样热路径里没有重复分支判断
- 配置错误会尽早在构造阶段暴露
- `extract_csi()` 可以统一走 `self.parser.parse(raw_data)` 协议

### 提取主循环与重试语义

`extract_csi()` 的真实执行顺序是：

1. 检查 `is_connected`
2. 进入 `retry_attempts` 循环
3. 调用 `_read_raw_data()`
4. 把原始数据交给 `self.parser.parse()`
5. 若启用 `validation_enabled`，再执行 `validate_csi_data()`
6. 任一步失败时根据异常类型决定重试或直接抛出

这里有一个重要边界：它只对 `ConnectionError` 做重试，`CSIParseError` / `CSIValidationError` 这类“数据本身不合法”的问题不会自动吞掉重试。这说明作者把“链路抖动”和“协议/数据错误”分成了两类故障域。

### UDP 读取实现细节

二进制模式下，`_read_raw_data()` 直接分流到 `_read_udp_data()`，后者用了一个内联 `_UdpProtocol`：

- 首次读取时创建 datagram endpoint，并缓存 `self._udp_transport`
- 用 `self._udp_future` 接收一帧数据
- 收到数据后 `set_result(data)`
- 返回前把 `self._udp_future` 重建，供下一帧复用

这个实现的特点是“单 future 串行消费”。它适合研究/原型场景，但如果上游 burst 速率高于消费速率，额外数据报可能被 socket 层丢掉，因为当前没有显式队列或 ring buffer。

### 校验器的约束边界

`validate_csi_data()` 当前只做结构和数值范围校验，不做统计学或物理一致性校验：

- 检查 amplitude/phase 非空
- 检查 frequency/bandwidth/subcarriers/antennas 为正
- 检查 SNR 在 `-50` 到 `50` dB 的经验范围内

这意味着它能快速挡掉明显坏数据，但还不足以发现：

- 天线排列错误
- 子载波映射错位
- 相位展开异常
- 时钟漂移带来的跨帧不连续

因此它更像“输入守门员”，不是完整的数据质量评估器。

## 关键代码路径与文件引用

### 类继承与协议关系

```
CSIParser (Protocol)
├── ESP32CSIParser
├── ESP32BinaryParser
└── RouterCSIParser

CSIExtractor (主控类)
├── self.parser: CSIParser (根据配置选择具体解析器)
└── _read_raw_data() → parser.parse() → CSIData
```

### 被调用方（上游依赖）

| 文件路径 | 引用内容 | 用途 |
|---------|---------|------|
| `v1/src/core/csi_processor.py` | `CSIData` | CSI 数据处理 |
| `v1/src/services/pose_service.py` | `CSIData` | 姿态估计服务 |
| `v1/src/hardware/router_interface.py` | `CSIData` | 路由器 CSI 数据返回类型 |
| `v1/tests/unit/test_csi_extractor.py` | `CSIExtractor`, `CSIExtractionError` | 单元测试 |
| `v1/tests/unit/test_esp32_binary_parser.py` | `ESP32BinaryParser`, `CSIExtractor` | 二进制解析测试 |
| `v1/tests/integration/test_csi_pipeline.py` | `CSIExtractor` | 集成测试 |
| `v1/tests/fixtures/csi_data.py` | `CSIData` | 测试数据生成 |

### 调用方（下游依赖）

| 依赖 | 用途 |
|-----|------|
| `numpy` | 数值数组操作 |
| `asyncio` | 异步 I/O 和 UDP 通信 |
| `struct` | 二进制数据解包 |
| `datetime` | 时间戳处理 |

## 依赖与外部交互

### 外部系统交互

1. **ESP32 设备**：通过 UDP 接收二进制或文本格式 CSI 数据
2. **聚合器服务**：UDP 端口 5005（可配置）监听 CSI 数据流
3. **路由器**：通过 SSH 执行 CSI 采集命令（预留接口）

### 配置依赖

配置通常来自：
- `v1/src/config/settings.py` - 应用配置
- `v1/src/config/domains.py` - 域配置

### 测试依赖

| 测试文件 | 测试重点 |
|---------|---------|
| `test_csi_extractor.py` | 基础提取功能、配置验证 |
| `test_esp32_binary_parser.py` | ADR-018 二进制帧解析、UDP 通信 |
| `test_csi_extractor_tdd.py` | TDD 原则下的功能测试 |
| `test_csi_pipeline.py` | 端到端管道测试 |

## 风险、边界与改进建议

### 当前风险

1. **Atheros 格式未实现**：路由器 CSI 采集功能不完整，仅返回错误提示
2. **UDP 连接无复用**：每次读取都重新创建 UDP 端点，存在性能开销
3. **带宽推断简化**：基于子载波数量的带宽推断可能不准确
4. **错误恢复有限**：连接断开后缺乏自动重连机制

### 边界限制

| 限制项 | 说明 |
|-------|------|
| 子载波数量 | 受 WiFi 标准限制（20MHz: 56, 40MHz: 114, 80MHz: 242） |
| 天线数量 | 受硬件限制（通常 1-4 根） |
| 采样率 | 受固件和 USB/UART 带宽限制 |
| 时间同步 | 依赖 ESP32 本地时钟，无 NTP 同步 |

### 改进建议

1. **实现 Atheros 解析器**：
   - 研究 Atheros CSI Tool 二进制格式
   - 添加 `AtherosCSIParser` 类

2. **优化 UDP 连接**：
   ```python
   # 建议：连接复用和连接池
   self._udp_transport = None  # 已存在但未充分利用
   ```

3. **添加数据缓冲**：
   - 实现环形缓冲区处理突发数据
   - 添加数据丢失检测

4. **增强错误恢复**：
   - 实现指数退避重连
   - 添加连接健康检查心跳

5. **性能优化**：
   - 使用 `np.frombuffer` 替代列表推导式解析二进制数据
   - 考虑使用 `numba` 加速 I/Q 转换

6. **监控增强**：
   - 添加数据速率统计
   - 记录丢包率和错误率

---

*文档生成时间：2026-04-05*
*研究范围：代码、配置、测试、协议规范*
