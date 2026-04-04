# ruv-neural-esp32/src/protocol.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`protocol.rs` 是 rUv Neural ESP32 边缘计算 crate 的通信协议模块，定义了 ESP32 传感器节点与 RuVector 后端之间的二进制通信协议。提供数据包的序列化/反序列化、CRC32 校验和数据格式转换功能。

### 1.2 应用场景
- **WiFi 数据传输**: ESP32 通过 WiFi 发送神经信号数据到后端
- **UART 通信**: 有线连接场景下的可靠数据传输
- **数据完整性验证**: CRC32 校验确保传输无误
- **多通道数据打包**: 将多通道时间序列打包为网络包
- **固定点压缩**: 使用 i16 固定点减少传输带宽

### 1.3 架构角色
```
preprocessing.rs ──> NeuralDataPacket ──> protocol.rs ──> 网络传输
 (处理后数据)        (打包+校验)          (序列化)        (WiFi/UART)
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 使用场景 |
|------|------|----------|
| `PACKET_MAGIC` | 数据包魔数标识 | 快速识别有效数据包 |
| `PROTOCOL_VERSION` | 协议版本控制 | 兼容性管理 |
| `PacketHeader` | 数据包元数据 | 包解析和路由 |
| `ChannelData` | 单通道数据容器 | 通道级数据处理 |
| `NeuralDataPacket` | 完整数据包 | 主要传输单元 |
| `serialize()` | JSON 序列化 | 调试和开发 |
| `deserialize()` | 反序列化+魔数验证 | 接收端解析 |
| `compute_checksum()` | CRC32 计算 | 数据完整性 |
| `update_checksum()` | 更新包校验和 | 发送前调用 |
| `verify_checksum()` | 校验和验证 | 接收后验证 |
| `to_multichannel_timeseries()` | 转换为标准格式 | 后端处理 |

### 2.2 协议设计目标

- **可靠性**: CRC32 校验检测传输错误
- **可扩展性**: 版本字段支持协议演进
- **效率**: 固定点表示减少数据量
- **互操作性**: JSON 序列化便于调试

---

## 3. 具体技术实现

### 3.1 协议常量

```rust
/// 魔数: b"rUvN" (0x72 0x55 0x76 0x4E)
pub const PACKET_MAGIC: [u8; 4] = [b'r', b'U', b'v', b'N'];

/// 协议版本 1
pub const PROTOCOL_VERSION: u8 = 1;
```

### 3.2 数据包结构

```rust
/// 包头 (28 bytes)
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PacketHeader {
    pub magic: [u8; 4],           // 魔数
    pub version: u8,              // 协议版本
    pub packet_id: u32,           // 包序号（单调递增）
    pub timestamp_us: u64,        // 时间戳（微秒）
    pub num_channels: u8,         // 通道数
    pub samples_per_channel: u16, // 每通道样本数
    pub sample_rate_hz: u16,      // 采样率
}

/// 通道数据
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ChannelData {
    pub channel_id: u8,           // 通道标识
    pub samples: Vec<i16>,        // 固定点样本
    pub scale_factor: f32,        // 转换为 fT 的系数
}

/// 完整数据包
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct NeuralDataPacket {
    pub header: PacketHeader,
    pub channels: Vec<ChannelData>,
    pub quality: Vec<u8>,         // 每通道信号质量 (0-255)
    pub checksum: u32,            // CRC32 校验和
}
```

### 3.3 CRC32 实现

```rust
/// IEEE 多项式 CRC32 计算（查表法替代实现）
pub fn compute_checksum(data: &[u8]) -> u32 {
    let mut crc: u32 = 0xFFFF_FFFF;  // 初始值
    
    for &byte in data {
        crc ^= byte as u32;
        for _ in 0..8 {  // 逐位处理
            if crc & 1 != 0 {
                crc = (crc >> 1) ^ 0xEDB8_8320;  // 多项式
            } else {
                crc >>= 1;
            }
        }
    }
    
    !crc  // 最终结果取反
}
```

**注意**: 当前为位运算实现，生产环境建议使用查表法优化。

### 3.4 序列化实现

```rust
impl NeuralDataPacket {
    /// JSON 序列化（std 模式）
    pub fn serialize(&self) -> Vec<u8> {
        serde_json::to_vec(self).unwrap_or_default()
    }

    /// 反序列化 + 魔数验证
    pub fn deserialize(data: &[u8]) -> Result<Self> {
        let packet: NeuralDataPacket = serde_json::from_slice(data)
            .map_err(|e| RuvNeuralError::Serialization(...))?;
        
        if packet.header.magic != PACKET_MAGIC {
            return Err(RuvNeuralError::Serialization("Invalid magic bytes"));
        }
        
        Ok(packet)
    }
}
```

**设计说明**: 当前使用 JSON 便于调试，生产 ESP32 构建应使用紧凑二进制格式（如 `postcard` 或 `bincode`）。

### 3.5 校验和流程

```rust
/// 计算并更新校验和
pub fn update_checksum(&mut self) {
    let mut pkt = self.clone();
    pkt.checksum = 0;  // 清零后计算
    let bytes = pkt.serialize();
    self.checksum = Self::compute_checksum(&bytes);
}

/// 验证校验和
pub fn verify_checksum(&self) -> bool {
    let mut pkt = self.clone();
    let stored = pkt.checksum;
    pkt.checksum = 0;
    let bytes = pkt.serialize();
    let computed = Self::compute_checksum(&bytes);
    stored == computed
}
```

### 3.6 格式转换

```rust
/// 转换为 MultiChannelTimeSeries（后端标准格式）
pub fn to_multichannel_timeseries(&self) -> Result<MultiChannelTimeSeries> {
    let data: Vec<Vec<f64>> = self
        .channels
        .iter()
        .map(|ch| {
            ch.samples
                .iter()
                .map(|&s| s as f64 * ch.scale_factor as f64)  // 固定点转浮点
                .collect()
        })
        .collect();

    let sample_rate = self.header.sample_rate_hz as f64;
    let timestamp = self.header.timestamp_us as f64 / 1_000_000.0;
    
    MultiChannelTimeSeries::new(data, sample_rate, timestamp)
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块内部路径

| 功能 | 代码行 | 说明 |
|------|--------|------|
| 协议常量 | 10-14 | `PACKET_MAGIC`, `PROTOCOL_VERSION` |
| 包头定义 | 16-33 | `PacketHeader` 结构体 |
| 通道数据 | 35-44 | `ChannelData` 结构体 |
| 数据包定义 | 46-57 | `NeuralDataPacket` 结构体 |
| 构造函数 | 59-82 | `new()` 初始化 |
| 序列化 | 84-101 | `serialize()`, `deserialize()` |
| CRC32 | 103-118 | `compute_checksum()` |
| 校验和更新 | 120-126 | `update_checksum()` |
| 校验和验证 | 128-136 | `verify_checksum()` |
| 格式转换 | 138-156 | `to_multichannel_timeseries()` |
| 单元测试 | 158-228 | 6 个测试用例 |

### 4.2 外部依赖引用

```rust
// 来自 ruv_neural_core
use ruv_neural_core::signal::MultiChannelTimeSeries;  // signal.rs
use ruv_neural_core::{Result, RuvNeuralError};        // error.rs

// 序列化
use serde::{Deserialize, Serialize};
```

### 4.3 测试覆盖

| 测试函数 | 测试内容 |
|----------|----------|
| `test_serialize_deserialize_roundtrip` | 序列化往返正确性 |
| `test_checksum_verification` | 校验和计算和验证 |
| `test_to_multichannel_timeseries` | 格式转换正确性 |
| `test_invalid_magic_rejected` | 魔数验证拒绝无效包 |
| `test_compute_checksum_deterministic` | CRC32 确定性 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（输入）

| 依赖 | 来源 | 用途 |
|------|------|------|
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 输出格式 |
| `RuvNeuralError` | `ruv_neural_core::error` | 错误处理 |
| `serde` | 外部 crate | 序列化框架 |
| `serde_json` | 外部 crate | JSON 实现 |

### 5.2 下游消费者（输出）

| 消费者 | 消费方式 | 用途 |
|--------|----------|------|
| 网络层 | `serialize()` 后发送 | WiFi/UART 传输 |
| `aggregator.rs` | `NeuralDataPacket` 输入 | 多节点聚合 |
| 后端系统 | `deserialize()` 解析 | 数据接收 |

### 5.3 数据流

```
发送端 (ESP32):
┌─────────────────┐
│ 采样数据 (f64)  │
└────────┬────────┘
         │ 固定点量化 (× scale_factor)
         ▼
┌─────────────────┐
│   ChannelData   │
│  samples: i16   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ NeuralDataPacket│
│  + header       │
│  + checksum     │
└────────┬────────┘
         │ JSON 序列化
         ▼
┌─────────────────┐
│    网络传输     │
└─────────────────┘

接收端 (后端):
┌─────────────────┐
│    网络接收     │
└────────┬────────┘
         │ JSON 反序列化
         ▼
┌─────────────────┐
│ NeuralDataPacket│
│  魔数/校验和验证  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│MultiChannelTimeSeries│
│  浮点转换        │
└─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| JSON 效率 | **高** | JSON 文本格式数据量大，不适合带宽受限场景 |
| CRC32 性能 | 中 | 位运算实现慢，应使用查表法 |
| 克隆开销 | 中 | `update_checksum()` 克隆整个包 |
| 无压缩 | 中 | 未实现数据压缩 |
| 序列化失败 | 低 | `serialize()` 使用 `unwrap_or_default()` 静默失败 |

### 6.2 边界限制

- **包大小**: 受 ESP32 内存限制，大包可能分配失败
- **通道数**: u8 限制最多 255 通道
- **样本数**: u16 限制每通道最多 65535 样本
- **时间戳**: u64 微秒，约 584,000 年后回绕
- **质量值**: u8 (0-255)，无量纲指标

### 6.3 改进建议

#### 6.3.1 短期改进
1. **二进制序列化**: 使用 `postcard` 或 `bincode` 替代 JSON

```rust
#[cfg(feature = "binary")]
pub fn serialize_binary(&self) -> Vec<u8> {
    postcard::to_allocvec(self).unwrap_or_default()
}
```

2. **CRC32 查表**: 预计算 256 字节查找表

```rust
static CRC32_TABLE: [u32; 256] = {
    // 编译期计算
};

pub fn compute_checksum_fast(data: &[u8]) -> u32 {
    let mut crc = 0xFFFF_FFFF;
    for &byte in data {
        crc = (crc >> 8) ^ CRC32_TABLE[((crc ^ byte as u32) & 0xFF) as usize];
    }
    !crc
}
```

3. **增量校验**: 避免 `update_checksum()` 时的克隆

#### 6.3.2 中期改进
1. **数据压缩**: 集成 LZ4 或自定义增量编码
2. **分片传输**: 大包自动分片，支持重传
3. **加密支持**: 添加 AES-GCM 或 ChaCha20-Poly1305

#### 6.3.3 长期改进
1. **协议协商**: 连接时协商版本和功能
2. **QoS 等级**: 支持不同可靠性等级（ACK/无 ACK）
3. **流控制**: 基于接收端缓冲区的流量控制

### 6.4 与 Python 原版的差异

| 方面 | Rust 实现 | Python 原版 |
|------|-----------|-------------|
| 序列化 | JSON（计划二进制） | 可能使用 `struct`/`pickle` |
| 校验 | CRC32 | 可能使用 MD5/SHA |
| 性能 | 零拷贝解析可能 | 通常有内存拷贝 |
| 类型安全 | 编译期验证 | 运行时检查 |
| 包结构 | 明确定义的结构体 | 可能使用字典 |

### 6.5 生产环境注意事项

1. **协议版本**: 升级时保持向后兼容或提供迁移路径
2. **魔数冲突**: 确保魔数唯一，避免与其他协议混淆
3. **大小端**: 二进制格式需明确字节序（建议网络序/大端）
4. **MTU 限制**: WiFi 通常 1500 字节，考虑分片或限制包大小
5. **错误恢复**: 校验失败时的重传或丢弃策略

---

## 附录：代码统计

- **总行数**: 228 行
- **代码行**: ~155 行
- **文档/注释**: ~35 行
- **测试代码**: ~70 行
- **测试覆盖率**: 6 个测试用例

## 附录：协议数据包格式

### 当前 JSON 格式示例
```json
{
  "header": {
    "magic": [114, 85, 118, 78],
    "version": 1,
    "packet_id": 42,
    "timestamp_us": 123456789,
    "num_channels": 2,
    "samples_per_channel": 100,
    "sample_rate_hz": 1000
  },
  "channels": [
    {
      "channel_id": 0,
      "samples": [100, 200, 300, ...],
      "scale_factor": 0.5
    },
    {
      "channel_id": 1,
      "samples": [400, 500, 600, ...],
      "scale_factor": 1.0
    }
  ],
  "quality": [255, 255],
  "checksum": 3735928559
}
```

### 建议的二进制格式
```
+--------+--------+--------------------------------+
| Offset | Size   | Field                          |
+--------+--------+--------------------------------+
| 0      | 4      | Magic (rUvN)                   |
| 4      | 1      | Version                        |
| 5      | 4      | Packet ID (big-endian)         |
| 9      | 8      | Timestamp μs (big-endian)      |
| 17     | 1      | Num Channels                   |
| 18     | 2      | Samples per Channel (BE)       |
| 20     | 2      | Sample Rate Hz (BE)            |
| 22     | 1      | Channel ID                     |
| 23     | 4      | Scale Factor (f32 BE)          |
| 27     | 2*N    | Samples (i16 BE)               |
| ...    | ...    | (重复 per channel)             |
| -N-1   | N      | Quality bytes                  |
| -4     | 4      | CRC32 (big-endian)             |
+--------+--------+--------------------------------+
```
