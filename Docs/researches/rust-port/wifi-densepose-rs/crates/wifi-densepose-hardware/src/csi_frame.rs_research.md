# csi_frame.rs 深度研究文档

## 场景与职责

`csi_frame.rs` 定义 WiFi-DensePose 硬件抽象层的核心数据类型，提供硬件无关的 CSI（Channel State Information）数据结构。这些类型可被任何硬件解析器（ESP32、Intel 5300 等）生成，并被检测管道消费，是系统数据流的"通用语言"。

### 核心定位
- **硬件抽象**: 屏蔽底层硬件差异（ESP32、Intel 5300、Atheros 等）
- **序列化支持**: 支持 serde 序列化，便于网络传输和持久化
- **管道接口**: 连接硬件解析器与 DensePose 检测算法的标准数据契约

---

## 功能点目的

### 1. CsiFrame - CSI 帧容器
包含子载波数据数组和元数据，是硬件解析器的标准输出格式。

### 2. CsiMetadata - 帧元数据
ADR-018 格式的标准化元数据：
- 时间戳、节点 ID、天线数量
- 信道频率、RSSI、噪声底
- 带宽、天线配置、序列号

### 3. Bandwidth - 信道带宽枚举
支持 20/40/80/160 MHz 四种带宽，提供预期子载波数量查询。

### 4. AntennaConfig - MIMO 天线配置
发射/接收天线数量配置，支持 MIMO 场景。

### 5. SubcarrierData - 单个子载波数据
I/Q 分量（同相/正交分量）和子载波索引。

### 6. 辅助方法
- `to_amplitude_phase()`: I/Q 到幅度/相位的批量转换
- `mean_amplitude()`: 平均幅度计算
- `is_valid()`: 数据有效性检查

---

## 具体技术实现

### 关键数据结构

```rust
/// CSI 帧容器
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiFrame {
    pub metadata: CsiMetadata,
    pub subcarriers: Vec<SubcarrierData>,
}

/// ADR-018 元数据格式
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiMetadata {
    pub timestamp: DateTime<Utc>,      // 接收时间戳
    pub node_id: u8,                   // 节点标识 (0-255)
    pub n_antennas: u8,                // 天线数量
    pub n_subcarriers: u16,            // 子载波数量
    pub channel_freq_mhz: u32,         // 信道中心频率 (MHz)
    pub rssi_dbm: i8,                  // 接收信号强度 (dBm)
    pub noise_floor_dbm: i8,           // 噪声底 (dBm)
    pub bandwidth: Bandwidth,          // 信道带宽
    pub antenna_config: AntennaConfig, // MIMO 配置
    pub sequence: u32,                 // 序列号（用于排序和丢包检测）
}

/// 信道带宽枚举
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum Bandwidth {
    Bw20,   // 20 MHz - 56 子载波
    Bw40,   // 40 MHz - 114 子载波
    Bw80,   // 80 MHz - 242 子载波
    Bw160,  // 160 MHz - 484 子载波
}

/// MIMO 天线配置
#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
pub struct AntennaConfig {
    pub tx_antennas: u8,
    pub rx_antennas: u8,
}

/// 单个子载波 I/Q 数据
#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
pub struct SubcarrierData {
    pub i: i16,      // 同相分量
    pub q: i16,      // 正交分量
    pub index: i16,  // 子载波索引 (-28..28 for 20MHz)
}
```

### 带宽与子载波映射

| 带宽 | 预期子载波数 | 典型应用场景 |
|------|-------------|-------------|
| Bw20 | 56 | 标准 WiFi，最常用 |
| Bw40 | 114 | HT (802.11n) |
| Bw80 | 242 | VHT (802.11ac) |
| Bw160 | 484 | VHT (802.11ac/ax) |

### 核心算法实现

```rust
/// I/Q 到幅度/相位转换
pub fn to_amplitude_phase(&self) -> (Vec<f64>, Vec<f64>) {
    let amplitudes: Vec<f64> = self.subcarriers.iter()
        .map(|sc| (sc.i as f64 * sc.i as f64 + sc.q as f64 * sc.q as f64).sqrt())
        .collect();

    let phases: Vec<f64> = self.subcarriers.iter()
        .map(|sc| (sc.q as f64).atan2(sc.i as f64))
        .collect();

    (amplitudes, phases)
}

/// 平均幅度计算
pub fn mean_amplitude(&self) -> f64 {
    if self.subcarriers.is_empty() { return 0.0; }
    let sum: f64 = self.subcarriers.iter()
        .map(|sc| (sc.i as f64 * sc.i as f64 + sc.q as f64 * sc.q as f64).sqrt())
        .sum();
    sum / self.subcarriers.len() as f64
}

/// 有效性检查
pub fn is_valid(&self) -> bool {
    !self.subcarriers.is_empty()
        && self.subcarriers.iter().any(|sc| sc.i != 0 || sc.q != 0)
}
```

---

## 关键代码路径与文件引用

### 当前文件内路径
- **行 11-17**: `CsiFrame` 结构体定义
- **行 19-58**: `CsiFrame` 方法实现
- **行 61-83**: `CsiMetadata` 结构体
- **行 86-108**: `Bandwidth` 枚举及方法
- **行 111-126**: `AntennaConfig` 结构体
- **行 129-137**: `SubcarrierData` 结构体
- **行 139-211**: 单元测试

### 上游依赖（输入）
- 被 `esp32_parser.rs` 生成和填充
- 被 `aggregator/mod.rs` 聚合和转发

### 下游消费（输出）
- `bridge.rs`: 转换为 `CsiData` 供管道使用
- `lib.rs`: 公开导出所有类型
- `bin/aggregator.rs`: CLI 工具显示帧信息

### 公开导出（lib.rs）
```rust
pub use csi_frame::{CsiFrame, CsiMetadata, SubcarrierData, Bandwidth, AntennaConfig};
```

---

## 依赖与外部交互

### 外部 crate 依赖
| Crate | 用途 |
|-------|------|
| `chrono` | `DateTime<Utc>` 时间戳 |
| `serde` | 序列化/反序列化支持 |

### 开发依赖
| Crate | 用途 |
|-------|------|
| `approx` | 浮点数近似比较测试 |

### 内部模块关系
```
csi_frame.rs
    ↑ 被生成: esp32_parser.rs
    ↓ 被消费: bridge.rs (转换为 CsiData)
    ↓ 被消费: aggregator/mod.rs (转发)
    ↓ 被消费: bin/aggregator.rs (显示)
```

---

## 风险、边界与改进建议

### 已知风险

1. **子载波索引语义不明确**
   - `index` 字段注释说明范围 (-28..28 for 20MHz)，但实际解析器实现使用动态计算
   - 风险: 不同带宽下索引范围理解不一致

2. **带宽推断歧义**
   - `Bandwidth::expected_subcarriers()` 返回固定值，但实际帧可能因实现差异略有不同
   - 56 子载波是 20MHz 典型值，但某些实现可能为 52/54

3. **序列号回绕**
   - `sequence: u32` 理论上会回绕，但代码中未处理回绕场景

### 边界条件

| 场景 | 行为 |
|------|------|
| 空子载波列表 | `is_valid()` 返回 false，`mean_amplitude()` 返回 0.0 |
| I=Q=0 全零帧 | `is_valid()` 返回 false（过滤无意义数据）|
| 单个子载波 | 正常工作 |
| 超大子载波数 | 依赖解析器限制（ESP32 限制 256）|

### 改进建议

1. **类型安全增强**
   ```rust
   // 考虑使用 newtype 模式增强类型安全
   pub struct NodeId(u8);
   pub struct RssiDbm(i8);
   ```

2. **带宽验证**
   ```rust
   // 添加子载波数量与带宽一致性验证
   pub fn validate_bandwidth(&self) -> bool {
       let expected = self.bandwidth.expected_subcarriers();
       (expected - 5..=expected + 5).contains(&self.subcarriers.len())
   }
   ```

3. **序列号回绕处理**
   ```rust
   // 添加序列号比较方法处理回绕
   pub fn sequence_diff(a: u32, b: u32) -> i32 {
       (a as i32).wrapping_sub(b as i32)
   }
   ```

4. **与 bridge.rs 代码复用**
   - `to_amplitude_phase()` 与 `bridge.rs` 的转换逻辑重复
   - 建议统一实现，避免维护两份相同算法

5. **文档完善**
   - 补充子载波索引的具体计算方式
   - 补充不同带宽下的导频子载波位置

### 架构契合度
- ✅ 符合 ADR-018 数据格式规范
- ✅ 硬件无关设计，支持多平台
- ✅ 完整的序列化支持
- ⚠️ 建议统一幅度/相位计算逻辑避免重复
