# ruv-neural-esp32 Cargo.toml 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-esp32/Cargo.toml`  
**研究范围**: 该 crate 及其所有源码、依赖、测试、上下文  
**执行器**: kimi (k2p5)  
**时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标场景

`ruv-neural-esp32` 是 rUv Neural 系统的 **ESP32 边缘计算集成 crate**，专门设计用于在 ESP32 微控制器上运行，实现神经传感器数据的实时采集与预处理。其核心场景包括：

- **边缘数据采集**: 通过 ESP32 的 ADC 外设读取神经传感器（如 NV Diamond 磁强计）的模拟信号
- **实时信号预处理**: 在设备端执行 IIR 滤波、下采样、陷波滤波（50/60Hz 工频抑制），减少传输带宽
- **多节点时间同步**: 通过 TDM（时分复用）协调多个 ESP32 节点，避免数据冲突
- **低功耗运行**: 支持电池供电场景，动态调整采样占空比以延长续航
- **可靠数据传输**: 通过自定义二进制协议将预处理后的数据包传输到 RuVector 后端

### 1.2 架构位置

```
ruv-neural workspace
├── ruv-neural-core          # 核心类型与错误定义 (被依赖)
├── ruv-neural-sensor        # 传感器驱动 (同层)
├── ruv-neural-signal        # 信号处理 (同层)
├── ruv-neural-esp32         # <-- 本 crate (边缘端)
└── ruv-neural-cli           # 主机端 CLI (消费端)
```

本 crate 处于数据流的 **最前端**（边缘侧），是硬件传感器与后端分析系统之间的桥梁。

### 1.3 职责边界

| 职责 | 实现 | 说明 |
|------|------|------|
| ADC 数据采集 | `adc.rs` | 配置 ESP32 ADC，读取原始值并转换为物理单位 (femtotesla) |
| 信号预处理 | `preprocessing.rs` | IIR 滤波、下采样、DC 偏移消除 |
| 多节点协调 | `tdm.rs` | TDM 时隙分配与同步 |
| 电源管理 | `power.rs` | 功耗估算、占空比优化、睡眠调度 |
| 数据协议 | `protocol.rs` | 数据包序列化、CRC32 校验 |
| 数据聚合 | `aggregator.rs` | 多节点数据同步聚合 |

---

## 2. 功能点目的

### 2.1 Feature Flags 设计

```toml
[features]
default = ["std"]
std = []
no_std = []
simulator = ["std"]
```

| Feature | 目的 |
|---------|------|
| `std` (default) | 标准库支持，用于桌面模拟测试 |
| `no_std` | 裸机 ESP32 目标，无标准库依赖 |
| `simulator` | 模拟 ADC 模式，用于主机端测试（依赖 std） |

**设计意图**: 通过 feature flags 实现 **单一代码库多目标编译**：
- 开发/测试阶段使用 `std` 或 `simulator` 在主机运行
- 生产部署使用 `no_std` 交叉编译到 ESP32

### 2.2 核心功能模块目的

#### 2.2.1 ADC 模块 (`adc.rs`)

**目的**: 抽象 ESP32 ADC 硬件接口，提供可配置的传感器数据采集。

**关键设计**:
- 支持 4 种衰减等级 (Db0/Db2_5/Db6/Db11)，对应不同电压输入范围
- 可配置采样率、分辨率（12/16 位）、参考电压
- 环形缓冲区设计（4096 样本/通道）支持连续采样
- 原始 ADC 值到 femtotesla 的物理单位转换

#### 2.2.2 预处理模块 (`preprocessing.rs`)

**目的**: 在边缘端执行轻量级信号处理，减少传输数据量。

**关键设计**:
- **固定点 IIR 滤波**: 使用 14 位定点数 (`SCALE = 1 << 14`) 避免浮点运算，适合 ESP32 的整数运算单元
- **陷波滤波器**: 50Hz（欧/亚）和 60Hz（美洲）工频干扰抑制
- **下采样**: 块平均降采样，可配置降采样因子
- **处理流水线**: 高通 → 陷波(50Hz) → 陷波(60Hz) → 低通 → 下采样

#### 2.2.3 TDM 模块 (`tdm.rs`)

**目的**: 多 ESP32 节点间的时间同步与信道复用。

**关键设计**:
- 时隙分配：每个节点分配固定时隙，避免 WiFi 传输冲突
- 4 种同步方式：GPS PPS、NTP、WiFi Beacon、Leader-Follower
- 帧周期计算：`frame_duration_us = slot_duration_us * num_nodes`

#### 2.2.4 电源管理 (`power.rs`)

**目的**: 电池供电场景下的功耗优化。

**关键设计**:
- 4 种功耗模式：Active (240mA)、LowPower (80mA)、UltraLowPower (20mA)、Sleep (0.01mA)
- 占空比优化算法：二分搜索调整采样/WiFi 占空比以达到目标续航时间
- 睡眠调度：基于 1 秒周期的周期性睡眠决策

#### 2.2.5 通信协议 (`protocol.rs`)

**目的**: 可靠的数据包传输协议。

**关键设计**:
- 魔数标识：`b"rUvN"` (4 bytes)
- 协议版本：当前 v1
- 固定点样本：i16 存储，f32 比例因子还原为 femtotesla
- CRC32-IEEE 校验：软件实现，无查表（节省内存）
- JSON 序列化（std 模式）：便于调试；生产环境应使用紧凑二进制格式

#### 2.2.6 数据聚合 (`aggregator.rs`)

**目的**: 后端接收端将多节点数据合并为同步的多通道时间序列。

**关键设计**:
- 按节点缓冲数据包
- 时间戳匹配：默认 1ms 容差
- 输出 `MultiChannelTimeSeries`（来自 `ruv-neural-core`）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 ADC 配置层次

```rust
// adc.rs
pub struct AdcConfig {
    pub channels: Vec<AdcChannel>,      // 多通道配置
    pub sample_rate_hz: u32,            // 目标采样率
    pub resolution_bits: u8,            // 12 或 16 位
    pub reference_voltage_mv: u32,      // 参考电压 (mV)
    pub dma_enabled: bool,              // DMA 连续采样标志
}

pub struct AdcChannel {
    pub channel_id: u8,                 // ADC 通道号 (0-7)
    pub gpio_pin: u8,                   // GPIO 引脚号
    pub attenuation: Attenuation,       // 衰减设置
    pub sensor_type: SensorType,        // 传感器类型 (来自 core)
    pub gain: f64,                      // 物理单位转换增益
    pub offset: f64,                    // 物理单位转换偏移
}
```

#### 3.1.2 IIR 滤波器系数

```rust
// preprocessing.rs
pub struct IirCoeffs {
    pub b: [f64; 3],  // 分子系数 [b0, b1, b2]
    pub a: [f64; 3],  // 分母系数 [a0, a1, a2]
}
```

**陷波滤波器设计** (Q=30，窄带抑制):
```rust
w0 = 2π * freq_hz / sample_rate_hz
alpha = sin(w0) / (2 * Q)
cos_w0 = cos(w0)

b0 = 1.0, b1 = -2*cos_w0, b2 = 1.0
a0 = 1.0 + alpha, a1 = -2*cos_w0, a2 = 1.0 - alpha
```

#### 3.1.3 数据包格式

```rust
// protocol.rs
pub struct PacketHeader {
    pub magic: [u8; 4],              // b"rUvN"
    pub version: u8,                 // 协议版本
    pub packet_id: u32,              // 包序号
    pub timestamp_us: u64,           // 微秒时间戳
    pub num_channels: u8,            // 通道数
    pub samples_per_channel: u16,    // 每通道样本数
    pub sample_rate_hz: u16,         // 采样率
}

pub struct ChannelData {
    pub channel_id: u8,              // 通道标识
    pub samples: Vec<i16>,           // 固定点样本
    pub scale_factor: f32,           // 转换为 fT 的比例
}

pub struct NeuralDataPacket {
    pub header: PacketHeader,
    pub channels: Vec<ChannelData>,
    pub quality: Vec<u8>,            // 信号质量 (0-255)
    pub checksum: u32,               // CRC32
}
```

#### 3.1.4 TDM 调度器

```rust
// tdm.rs
pub struct TdmScheduler {
    pub nodes: Vec<TdmNode>,         // 节点列表
    pub slot_duration_us: u32,       // 时隙长度 (μs)
    pub frame_duration_us: u32,      // 帧周期 (μs)
    pub sync_method: SyncMethod,     // 同步方式
}

pub struct TdmNode {
    pub node_id: u8,                 // 节点 ID
    pub slot_index: u8,              // 时隙索引
    pub channels: Vec<u8>,           // 负责的 ADC 通道
}
```

### 3.2 关键流程

#### 3.2.1 ADC 数据采集流程

```
[硬件 DMA] → [环形缓冲区] → [AdcReader::load_buffer()] → [read_samples()] → [to_femtotesla()]
                                                              ↓
                                                    [物理单位转换]
                                                    fT = (raw/max_raw) * ref_voltage * gain + offset
```

**关键代码路径** (`adc.rs`):
- `AdcReader::new()` - 分配 4096 样本/通道的环形缓冲区
- `load_buffer()` - 生产数据输入路径（DMA 或手动注入）
- `read_samples()` - 消费数据，转换为 femtotesla
- `to_femtotesla()` - 物理单位转换公式

#### 3.2.2 边缘预处理流程

```
原始数据 → [高通滤波] → [50Hz 陷波] → [60Hz 陷波] → [低通滤波] → [下采样] → 输出
```

**关键代码路径** (`preprocessing.rs`):
- `EdgePreprocessor::process()` - 主处理流水线
- `apply_iir_fixed()` - 定点 IIR 实现（ESP32 优化）
- `apply_iir_float()` - 浮点 IIR 实现（std 模式）
- `downsample()` - 块平均降采样

**定点 IIR 实现细节**:
```rust
const SCALE: i64 = 1 << 14;  // 16384
y0 = (b0*x0 + b1*x1 + b2*x2 - a1*y1 - a2*y2) >> 14
```

#### 3.2.3 数据包序列化流程

```
NeuralDataPacket → [serde_json::to_vec()] → [字节流] → [传输]
                              ↓
                    [update_checksum()] - CRC32 计算
```

**CRC32 实现** (`protocol.rs`):
- 多项式: IEEE 802.3 (`0xEDB88320`)
- 初始值: `0xFFFFFFFF`
- 查表-free 实现（节省 ESP32 内存）

#### 3.2.4 TDM 时隙判定流程

```
current_time_us → [取模 frame_duration_us] → [除以 slot_duration_us] → [当前时隙索引]
                                                         ↓
                                              [与 node.slot_index 比较] → [是否为本节点时隙]
```

**关键代码** (`tdm.rs:77-86`):
```rust
let position_in_frame = (current_time_us % self.frame_duration_us as u64) as u32;
let current_slot = position_in_frame / self.slot_duration_us;
if current_slot == node.slot_index as u32 {
    Some(current_slot)
} else {
    None
}
```

#### 3.2.5 多节点数据聚合流程

```
节点 0 数据包 → [buffer[0]] ───┐
                              ├──→ [try_assemble()] → [时间戳匹配] → [MultiChannelTimeSeries]
节点 1 数据包 → [buffer[1]] ───┘         (1ms 容差)
```

### 3.3 协议与命令

#### 3.3.1 通信协议规范

| 字段 | 大小 | 说明 |
|------|------|------|
| magic | 4 bytes | `b'r' b'U' b'v' b'N'` |
| version | 1 byte | 协议版本，当前为 1 |
| packet_id | 4 bytes | 单调递增包序号 |
| timestamp_us | 8 bytes | 微秒级时间戳 |
| num_channels | 1 byte | 通道数量 |
| samples_per_channel | 2 bytes | 每通道样本数 |
| sample_rate_hz | 2 bytes | 采样率 (Hz) |
| channel_data | 变长 | 通道数据数组 |
| quality | 变长 | 信号质量数组 |
| checksum | 4 bytes | CRC32 校验值 |

#### 3.3.2 同步方法

```rust
pub enum SyncMethod {
    GpsPps,        // GPS 秒脉冲
    NtpSync,       // NTP 网络时间同步
    WifiBeacon,    // WiFi Beacon 时间戳对齐
    LeaderFollower,// 主从节点同步
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-esp32/
├── Cargo.toml           # 研究目标文件
├── src/
│   ├── lib.rs           # 模块导出与 crate 文档
│   ├── adc.rs           # ADC 接口 (313 lines)
│   ├── preprocessing.rs # 边缘预处理 (289 lines)
│   ├── protocol.rs      # 通信协议 (228 lines)
│   ├── tdm.rs           # TDM 调度 (187 lines)
│   ├── power.rs         # 电源管理 (242 lines)
│   └── aggregator.rs    # 数据聚合 (214 lines)
```

### 4.2 关键代码引用

#### 4.2.1 物理单位转换

**文件**: `src/adc.rs:166-175`

```rust
pub fn to_femtotesla(&self, raw: i16, channel: &AdcChannel) -> f64 {
    let max_raw = self.config.max_raw_value() as f64;
    let voltage_ratio = raw as f64 / max_raw;
    let voltage_mv = voltage_ratio * self.config.reference_voltage_mv as f64;
    voltage_mv * channel.gain + channel.offset
}
```

#### 4.2.2 定点 IIR 滤波

**文件**: `src/preprocessing.rs:105-138`

```rust
pub fn apply_iir_fixed(&self, samples: &[i16], coeffs: &IirCoeffs) -> Vec<i16> {
    const SCALE: i64 = 1 << 14;
    // 系数定点化
    let b0 = (coeffs.b[0] * SCALE as f64) as i64;
    // ... 其他系数
    
    for &x0 in samples {
        let x0 = x0 as i64;
        let y0 = (b0 * x0 + b1 * x1 + b2 * x2 - a1 * y1 - a2 * y2) >> 14;
        let clamped = y0.clamp(i16::MIN as i64, i16::MAX as i64) as i16;
        out.push(clamped);
        // 移位状态更新
        x2 = x1; x1 = x0;
        y2 = y1; y1 = y0;
    }
}
```

#### 4.2.3 CRC32 计算

**文件**: `src/protocol.rs:103-118`

```rust
pub fn compute_checksum(data: &[u8]) -> u32 {
    let mut crc: u32 = 0xFFFF_FFFF;
    for &byte in data {
        crc ^= byte as u32;
        for _ in 0..8 {
            if crc & 1 != 0 {
                crc = (crc >> 1) ^ 0xEDB8_8320;
            } else {
                crc >>= 1;
            }
        }
    }
    !crc
}
```

#### 4.2.4 占空比优化

**文件**: `src/power.rs:113-136`

```rust
pub fn optimize_duty_cycle(&mut self, target_runtime_hours: f64) {
    let battery_mah = 2000u32;
    let mut low = 0.01_f64;
    let mut high = 1.0_f64;

    for _ in 0..50 {  // 二分搜索 50 次迭代
        let mid = (low + high) / 2.0;
        self.config.sample_duty_cycle = mid;
        self.config.wifi_duty_cycle = mid;
        let runtime = self.estimate_runtime(battery_mah);
        if runtime < target_runtime_hours {
            high = mid;
        } else {
            low = mid;
        }
    }
    // ...
}
```

### 4.3 测试覆盖

| 模块 | 测试数量 | 关键测试 |
|------|----------|----------|
| adc.rs | 5 | `test_to_femtotesla_known_value`, `test_load_buffer_and_read` |
| preprocessing.rs | 6 | `test_iir_fixed_passthrough_dc`, `test_notch_coefficients_valid` |
| protocol.rs | 5 | `test_serialize_deserialize_roundtrip`, `test_checksum_verification` |
| tdm.rs | 5 | `test_tdm_scheduler_slot_assignment`, `test_time_until_slot` |
| power.rs | 6 | `test_estimate_runtime_active`, `test_optimize_duty_cycle` |
| aggregator.rs | 5 | `test_assemble_two_nodes`, `test_assemble_with_tolerance` |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
ruv-neural-core = { workspace = true }  # 核心类型依赖
serde = { workspace = true }             # 序列化
serde_json = { workspace = true }        # JSON 序列化 (std 模式)
tracing = { workspace = true }           # 日志追踪
num-traits = { workspace = true }        # 数值 trait

[dev-dependencies]
rand = { workspace = true }              # 测试随机数
approx = { workspace = true }            # 浮点近似比较
```

### 5.2 依赖关系图

```
ruv-neural-esp32
├── ruv-neural-core (workspace)
│   ├── thiserror
│   ├── serde
│   ├── serde_json
│   ├── num-traits
│   ├── ed25519-dalek
│   ├── sha2
│   └── rand
├── serde (workspace)
├── serde_json (workspace)
├── tracing (workspace)
└── num-traits (workspace)
```

### 5.3 外部类型使用

| 外部类型 | 来源 | 用途 |
|----------|------|------|
| `SensorType` | `ruv-neural-core::sensor` | ADC 通道传感器类型标识 |
| `MultiChannelTimeSeries` | `ruv-neural-core::signal` | 聚合器输出格式 |
| `RuvNeuralError` | `ruv-neural-core::error` | 错误处理统一类型 |
| `Result<T>` | `ruv-neural-core` | 结果类型别名 |

### 5.4 被调用方

| 调用方 | 关系 | 说明 |
|--------|------|------|
| `ruv-neural-cli` | 潜在消费者 | 主机端 CLI 可能通过协议接收数据 |
| `ruv-neural-sensor` | 同层协作 | 后端传感器数据处理 |
| `ruv-neural-signal` | 同层协作 | 后端信号处理 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 序列化格式风险

**问题**: `protocol.rs:86-88` 使用 JSON 序列化
```rust
pub fn serialize(&self) -> Vec<u8> {
    serde_json::to_vec(self).unwrap_or_default()
}
```

**风险**: JSON 在 ESP32 上会产生较大开销（内存和带宽）

**建议**: 生产环境应使用紧凑二进制格式（如 `bincode` 或自定义二进制协议）

#### 6.1.2 环形缓冲区溢出风险

**问题**: `adc.rs:121-122` 固定 4096 样本/通道
```rust
let buffer_size = 4096;
let buffer = vec![vec![0i16; buffer_size]; num_channels];
```

**风险**: 如果 DMA 写入速度超过读取速度，数据会被覆盖

**建议**: 添加溢出检测和背压机制

#### 6.1.3 时间戳同步精度

**问题**: `aggregator.rs` 默认 1ms 容差可能不足以满足高精度神经信号同步

**建议**: 根据应用场景调整容差，或添加 PTP 级同步支持

### 6.2 边界条件

| 边界 | 当前处理 | 说明 |
|------|----------|------|
| 分辨率位数 | 限制为 15 位 (`min(15)`) | 防止 i16 溢出 |
| 占空比 | `clamp(0.0, 1.0)` | 确保有效范围 |
| 降采样因子 | 1 = 无降采样 | 小于 1 视为无操作 |
| 节点 ID | 越界返回错误 | `ChannelOutOfRange` |
| 样本数 | 0 返回错误 | `InsufficientData` |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加 `no_std` 支持验证**
   - 当前代码使用 `std::f64::consts::PI` 等 std 特性
   - 应使用 `core::f64::consts::PI` 确保 `no_std` 兼容

2. **优化 CRC32 实现**
   - 当前为位运算实现，每次 8 次循环
   - 可考虑 256 字节查找表优化（如果内存允许）

3. **添加更多错误上下文**
   - 部分错误使用 `String` 类型，建议添加结构化错误信息

#### 6.3.2 中期改进

1. **实现紧凑二进制协议**
   ```rust
   // 建议添加 feature
   [features]
   binary-protocol = ["bincode"]
   ```

2. **添加 DMA 双缓冲支持**
   - 当前单缓冲区设计可能导致数据竞争
   - 双缓冲可实现无锁数据流

3. **WiFi 传输优化**
   - 添加批量传输模式，减少 TCP 开销
   - 实现丢包重传机制

#### 6.3.3 长期改进

1. **硬件抽象层 (HAL) 集成**
   - 当前为模拟实现，需要 ESP32 HAL 集成
   - 考虑使用 `esp-idf-hal` 或 `esp-hal`

2. **实时性优化**
   - 评估 FreeRTOS 任务优先级配置
   - 考虑使用 ESP32 的双核特性（采样 + 传输分离）

3. **安全性增强**
   - 数据包添加加密（如 ChaCha20-Poly1305）
   - 实现设备认证机制

### 6.4 性能特征

| 指标 | 估算值 | 说明 |
|------|--------|------|
| 定点 IIR 吞吐量 | ~100k samples/sec | ESP32 @ 240MHz |
| 环形缓冲区容量 | 4.096s @ 1kHz | 每通道 |
| TDM 帧周期 | N × slot_duration | N = 节点数 |
| 典型功耗 | 6-240mA | 取决于模式和占空比 |

---

## 7. 总结

`ruv-neural-esp32` 是一个设计良好的边缘计算 crate，实现了神经传感器数据采集的全流程：

1. **硬件抽象**: 通过 `adc.rs` 提供可配置的 ADC 接口
2. **信号处理**: 定点 IIR 滤波器针对 ESP32 优化
3. **网络协调**: TDM 机制解决多节点同步问题
4. **功耗优化**: 占空比自动优化延长电池续航
5. **可靠传输**: CRC32 校验确保数据完整性

**主要优势**:
- 清晰的 feature flags 设计支持多目标编译
- 完善的测试覆盖（32 个单元测试）
- 与 `ruv-neural-core` 的良好集成

**主要待改进项**:
- JSON 序列化需要替换为二进制格式以适应 ESP32
- `no_std` 兼容性需要验证和修复
- 需要实际 ESP32 HAL 集成才能部署到硬件

---

*文档结束*
