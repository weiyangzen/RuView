# esp32_parser.rs 深度研究文档

## 场景与职责

`esp32_parser.rs` 实现 ESP32 CSI（Channel State Information）二进制帧解析器，遵循 ADR-018 规范。该模块负责将 ESP32/ESP32-S3 节点通过 UDP 流式传输的原始字节数据解析为结构化的 `CsiFrame` 对象，是 WiFi-DensePose 数据管道的入口点。

### 核心定位
- **协议实现**: ADR-018 二进制帧格式完整实现
- **数据入口**: 从原始字节到结构化数据的转换
- **容错设计**: 支持流式解析和错误恢复（magic 重同步）
- **无 Mock 保证**: 只解析真实字节或返回明确错误，不生成合成数据

---

## 功能点目的

### 1. ADR-018 帧格式解析
解析 ESP32 固件输出的标准化 CSI 二进制帧：

| 偏移 | 大小 | 字段 | 说明 |
|------|------|------|------|
| 0 | 4 | Magic | 0xC5110001（小端）|
| 4 | 1 | Node ID | 节点标识 (0-255) |
| 5 | 1 | 天线数 | 接收天线数量 (1-4) |
| 6 | 2 | 子载波数 | 小端 u16 |
| 8 | 4 | 频率 MHz | 信道中心频率 |
| 12 | 4 | 序列号 | 小端 u32，用于排序 |
| 16 | 1 | RSSI | 有符号字节 (dBm) |
| 17 | 1 | 噪声底 | 有符号字节 (dBm) |
| 18 | 2 | 保留 | 对齐填充 |
| 20 | N×2 | I/Q 数据 | 每个子载波 2 字节（I 然后 Q）|

### 2. 单帧解析 (`parse_frame`)
从字节缓冲区解析单个完整 CSI 帧，返回解析后的帧和消费的字节数。

### 3. 流式解析 (`parse_stream`)
从可能包含多帧或损坏数据的缓冲区中解析所有有效帧，支持：
- 多帧连续解析
- 垃圾数据跳过
- Magic 重同步（错误恢复）

### 4. 子载波索引计算
根据子载波位置计算频域索引（负数表示低频，正数表示高频）：
```rust
let half = n_subcarriers as i16 / 2;
let index = if (sc_idx as i16) < half {
    -(half - sc_idx as i16)
} else {
    sc_idx as i16 - half + 1
};
```

### 5. 带宽推断
根据子载波数量推断信道带宽：
- 0-56: 20 MHz
- 57-114: 40 MHz
- 115-242: 80 MHz
- 243+: 160 MHz

---

## 具体技术实现

### 常量定义

```rust
/// ADR-018 魔数（小端）
const ESP32_CSI_MAGIC: u32 = 0xC5110001;

/// 帧头大小（I/Q 数据前）
const HEADER_SIZE: usize = 20;

/// ESP32 最大子载波数（80MHz 带宽）
const MAX_SUBCARRIERS: usize = 256;

/// ESP32 最大天线数
const MAX_ANTENNAS: u8 = 4;
```

### 核心解析流程

```rust
pub fn parse_frame(data: &[u8]) -> Result<(CsiFrame, usize), ParseError> {
    // 1. 长度检查（最小帧头）
    if data.len() < HEADER_SIZE { ... }

    let mut cursor = Cursor::new(data);

    // 2. 魔数验证（协议识别）
    let magic = cursor.read_u32::<LittleEndian>()?;
    if magic != ESP32_CSI_MAGIC { ... }

    // 3. 解析元数据
    let node_id = cursor.read_u8()?;
    let n_antennas = cursor.read_u8()?;
    let n_subcarriers = cursor.read_u16::<LittleEndian>()? as usize;
    let channel_freq_mhz = cursor.read_u32::<LittleEndian>()?;
    let sequence = cursor.read_u32::<LittleEndian>()?;
    let rssi_dbm = cursor.read_i8()?;
    let noise_floor_dbm = cursor.read_i8()?;
    let _reserved = cursor.read_u16::<LittleEndian>()?; // 跳过保留字节

    // 4. 验证约束
    if n_antennas == 0 || n_antennas > MAX_ANTENNAS { ... }
    if n_subcarriers > MAX_SUBCARRIERS { ... }

    // 5. 计算 I/Q 数据大小
    let iq_pair_count = n_antennas as usize * n_subcarriers;
    let iq_byte_count = iq_pair_count * 2;
    let total_frame_size = HEADER_SIZE + iq_byte_count;

    // 6. 验证完整帧长度
    if data.len() < total_frame_size { ... }

    // 7. 解析 I/Q 数据（天线优先布局）
    let mut subcarriers = Vec::with_capacity(iq_pair_count);
    for ant in 0..n_antennas as usize {
        for sc_idx in 0..n_subcarriers {
            let byte_offset = HEADER_SIZE + (ant * n_subcarriers + sc_idx) * 2;
            let i_val = data[byte_offset] as i8 as i16;      // 有符号扩展
            let q_val = data[byte_offset + 1] as i8 as i16;
            let index = /* 频域索引计算 */;
            subcarriers.push(SubcarrierData { i: i_val, q: q_val, index });
        }
    }

    // 8. 组装 CsiFrame
    Ok((frame, total_frame_size))
}
```

### 流式解析与重同步

```rust
pub fn parse_stream(data: &[u8]) -> (Vec<CsiFrame>, usize) {
    let mut frames = Vec::new();
    let mut offset = 0;

    while offset < data.len() {
        match Self::parse_frame(&data[offset..]) {
            Ok((frame, consumed)) => {
                frames.push(frame);
                offset += consumed;
            }
            Err(_) => {
                // 错误恢复：寻找下一个魔数
                offset += 1;
                while offset + 4 <= data.len() {
                    let candidate = u32::from_le_bytes([...]);
                    if candidate == ESP32_CSI_MAGIC { break; }
                    offset += 1;
                }
            }
        }
    }
    (frames, offset)
}
```

### 字节序处理

使用 `byteorder` crate 处理小端字节序：
- 魔数: `u32` 小端
- 子载波数: `u16` 小端
- 频率/序列号: `u32` 小端
- I/Q 值: 有符号字节（直接转换）

---

## 关键代码路径与文件引用

### 当前文件内路径
- **行 1-29**: 模块文档和 ADR-018 格式规范
- **行 37-47**: 常量定义
- **行 50-205**: `Esp32CsiParser` 结构体和 `parse_frame` 方法
- **行 207-240**: `parse_stream` 流式解析
- **行 243-385**: 单元测试套件

### 上游依赖（输入）
- ESP32 固件通过 UDP 发送的原始字节流
- `bin/aggregator.rs` CLI 工具接收网络数据

### 下游消费（输出）
| 文件 | 使用方式 |
|------|---------|
| `aggregator/mod.rs` | `Esp32CsiParser::parse_frame()` 解析 UDP 包 |
| `lib.rs` | 公开导出: `pub use esp32_parser::Esp32CsiParser` |
| `bridge.rs` | 接收 `CsiFrame` 转换为 `CsiData` |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `csi_frame.rs` | `CsiFrame`, `CsiMetadata`, `SubcarrierData`, `Bandwidth`, `AntennaConfig` |
| `error.rs` | `ParseError` 错误类型 |

### 外部 crate
| Crate | 用途 |
|-------|------|
| `byteorder` | 小端字节序读写 |
| `chrono::Utc` | 时间戳生成 |

---

## 依赖与外部交互

### 模块依赖图
```
esp32_parser.rs
    ↑ 依赖: csi_frame.rs (数据类型)
    ↑ 依赖: error.rs (错误类型)
    ↓ 被使用: aggregator/mod.rs (UDP 包解析)
    ↓ 被使用: bin/aggregator.rs (CLI 工具)
    ↓ 被导出: lib.rs
```

### 测试覆盖
- `test_parse_valid_frame`: 标准 56 子载波帧解析
- `test_parse_insufficient_data`: 数据不足错误处理
- `test_parse_invalid_magic`: 魔数不匹配错误
- `test_amplitude_phase_from_known_iq`: I/Q 转换验证
- `test_parse_stream_with_multiple_frames`: 多帧流解析
- `test_parse_stream_with_garbage`: 垃圾数据恢复
- `test_multi_antenna_frame`: 多天线（3×4）场景

---

## 风险、边界与改进建议

### 已知风险

1. **魔数冲突风险**
   - 流式重同步依赖魔数 `0xC5110001` 的唯一性
   - 若 I/Q 数据中偶然出现相同字节序列，可能导致错误同步
   - 概率: 约 1/2^32，但长数据流中不可忽视

2. **有符号字节转换**
   ```rust
   let i_val = data[byte_offset] as i8 as i16;
   ```
   - 双重转换确保正确符号扩展
   - 风险: 若忘记 `as i8` 中间步骤，会导致大值错误

3. **时间戳精度**
   - 使用 `Utc::now()` 生成接收时间戳
   - 风险: 系统时间可能回跳或不精确

4. **内存预分配**
   - `Vec::with_capacity(iq_pair_count)` 基于解析器提供的数据
   - 若被恶意构造的数据欺骗，可能导致大内存分配

### 边界条件

| 场景 | 行为 |
|------|------|
| 数据长度 = 0 | 返回 `InsufficientData` |
| 数据长度 = 19 | 返回 `InsufficientData`（需要 20 字节头）|
| 魔数部分匹配 | 返回 `InvalidMagic` |
| 天线数 = 0 | 返回 `InvalidAntennaCount` |
| 天线数 = 5 | 返回 `InvalidAntennaCount` |
| 子载波数 = 257 | 返回 `InvalidSubcarrierCount` |
| I/Q 数据截断 | 返回 `InsufficientData` |
| 全零 I/Q 数据 | 正常解析（有效性检查在 `CsiFrame::is_valid`）|

### 改进建议

1. **增强魔数验证**
   ```rust
   // 添加校验和或 CRC 验证，降低误判概率
   let crc = cursor.read_u16::<LittleEndian>()?;
   verify_crc(&data[..HEADER_SIZE-2], crc)?;
   ```

2. **添加解析限制**
   ```rust
   // 防止恶意数据导致 OOM
   const MAX_SAFE_SUBCARRIERS: usize = 512;
   if n_subcarriers > MAX_SAFE_SUBCARRIERS {
       return Err(ParseError::InvalidSubcarrierCount { ... });
   }
   ```

3. **时间戳来源可选**
   ```rust
   // 支持硬件时间戳（若固件提供）
   pub fn parse_frame_with_timestamp(
       data: &[u8],
       timestamp: Option<DateTime<Utc>>
   ) -> Result<...> {
       let ts = timestamp.unwrap_or_else(Utc::now);
       // ...
   }
   ```

4. **流式解析优化**
   ```rust
   // 当前重同步是 O(n²) 最坏情况
   // 可使用 Boyer-Moore 或 KMP 算法优化为 O(n)
   fn find_next_magic(data: &[u8], start: usize) -> Option<usize>;
   ```

5. **添加统计信息**
   ```rust
   pub struct ParseStats {
       pub frames_parsed: u64,
       pub bytes_consumed: u64,
       pub errors_by_type: HashMap<ParseErrorKind, u64>,
   }
   ```

6. **支持增量解析**
   ```rust
   // 处理 TCP 流式数据（非完整 UDP 包）
   pub struct IncrementalParser {
       buffer: Vec<u8>,
   }
   impl IncrementalParser {
       pub fn feed(&mut self, chunk: &[u8]) -> Vec<CsiFrame> { ... }
   }
   ```

### 架构契合度
- ✅ 符合 ADR-018 规范
- ✅ 无 mock 数据保证
- ✅ 完善的错误处理和恢复
- ✅ 全面的单元测试覆盖
- ⚠️ 建议添加解析限制防止 DoS
- ⚠️ 建议优化重同步算法性能
