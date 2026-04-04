# ruv-neural-esp32 代码研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-esp32/src/`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标场景

`ruv-neural-esp32` 是 RuView 项目中负责 **ESP32 边缘设备神经传感数据采集与预处理** 的专用 crate。它位于 `ruv-neural` workspace 中，作为连接底层硬件（NV Diamond 磁强计等量子传感器）与上层 RuVector 后端的桥梁。

**核心场景**:
- **边缘数据采集**: 通过 ESP32 的 ADC 接口读取 NV Diamond 等传感器的模拟信号
- **实时信号预处理**: 在设备端执行滤波、降采样等轻量级处理，减少传输带宽
- **多节点协调**: 通过 TDM（时分复用）协议协调多个 ESP32 节点的数据采集时序
- **低功耗运行**: 管理电池供电场景下的功耗策略，优化续航时间
- **可靠数据传输**: 通过自定义协议将数据包传输到 RuVector 后端

### 1.2 架构位置

```
硬件层 (ESP32-S3 + NV Diamond 传感器)
    ↓
[ruv-neural-esp32] ← 本研究目标
    ↓ (NeuralDataPacket / MultiChannelTimeSeries)
ruv-neural-core (核心类型定义)
    ↓
RuVector 后端 (信号处理/图构建/ mincut 分析)
```

### 1.3 与相关 crate 的关系

| Crate | 关系 | 交互方式 |
|-------|------|----------|
| `ruv-neural-core` | 被依赖 | 使用 `SensorType`, `MultiChannelTimeSeries`, `RuvNeuralError` 等核心类型 |
| `wifi-densepose-hardware` | 调用方 | 该 crate 的 ESP32/TDM 模块调用本 crate 进行数据采集和时序协调 |
| `ruv-neural-sensor` | 同级 | 提供传感器模拟器，用于测试 |
| `ruv-neural-signal` | 后端 | 接收本 crate 输出的时间序列数据进行进一步处理 |

---

## 2. 功能点目的

### 2.1 模块功能总览

| 模块 | 文件 | 核心目的 |
|------|------|----------|
| `adc` | `adc.rs` | ESP32 ADC 硬件接口抽象，原始数据读取与物理单位转换 |
| `preprocessing` | `preprocessing.rs` | 边缘端轻量级信号预处理（IIR 滤波、降采样） |
| `protocol` | `protocol.rs` | ESP32 与 RuVector 后端之间的通信协议定义 |
| `tdm` | `tdm.rs` | 时分复用调度器，多节点数据采集时序协调 |
| `power` | `power.rs` | 电池供电场景下的功耗管理与优化 |
| `aggregator` | `aggregator.rs` | 多节点数据聚合，将多个 ESP32 的数据合并为统一时间序列 |

### 2.2 各功能点详细目的

#### 2.2.1 ADC 模块 (`adc.rs`)

**目的**: 提供 ESP32 ADC 硬件的抽象接口，实现原始 ADC 采样值到物理单位（femtotesla，fT）的转换。

**关键问题**:
- ESP32 的 ADC 输出为 12-16 位数字值，需要转换为磁场强度单位
- 不同传感器（NV Diamond、OPM 等）有不同的增益和偏移量
- 需要支持多种衰减配置（0dB/2.5dB/6dB/11dB）以适应不同输入电压范围
- 需要环形缓冲区管理连续采样数据

#### 2.2.2 预处理模块 (`preprocessing.rs`)

**目的**: 在 ESP32 上执行轻量级信号预处理，减少传输数据量并提升信号质量。

**处理流程**:
1. 高通滤波（去除 DC 偏移和漂移）
2. 50Hz 陷波滤波（欧洲/亚洲市电干扰）
3. 60Hz 陷波滤波（美洲市电干扰）
4. 低通滤波（抗混叠）
5. 降采样（减少数据量）

**设计约束**:
- 支持固定点运算（`no_std` 环境下的整数运算）
- 支持浮点运算（`std` 环境下的高精度处理）

#### 2.2.3 协议模块 (`protocol.rs`)

**目的**: 定义 ESP32 节点与 RuVector 后端之间的可靠通信协议。

**关键特性**:
- 二进制序列化数据包格式
- CRC32 校验和确保数据完整性
- 支持多通道、每通道质量指标
- 固定点采样值 + 比例因子编码，平衡精度与带宽

#### 2.2.4 TDM 模块 (`tdm.rs`)

**目的**: 实现时分复用调度，协调多个 ESP32 节点的数据采集时序，避免无线传输冲突。

**应用场景**:
- 多节点分布式传感阵列
- 需要精确时间同步的测量场景
- 支持多种同步源（GPS PPS、NTP、WiFi Beacon、Leader-Follower）

#### 2.2.5 电源管理模块 (`power.rs`)

**目的**: 在电池供电场景下优化 ESP32 的功耗，延长设备运行时间。

**核心功能**:
- 多模式功耗管理（Active/LowPower/UltraLowPower/Sleep）
- 基于目标续航时间自动优化占空比
- 采样和 WiFi 的独立占空比控制

#### 2.2.6 聚合器模块 (`aggregator.rs`)

**目的**: 在 RuVector 后端聚合来自多个 ESP32 节点的数据包，构建统一的多通道时间序列。

**核心问题**:
- 多节点数据的时间同步（容忍 1ms 默认偏差）
- 数据包缓冲与匹配
- 缺失数据处理

---

## 3. 具体技术实现

### 3.1 ADC 模块实现细节

#### 3.1.1 数据结构

```rust
// 衰减配置枚举
pub enum Attenuation {
    Db0,    // ~100-950 mV
    Db2_5,  // ~100-1250 mV
    Db6,    // ~150-1750 mV
    Db11,   // ~150-2450 mV
}

// ADC 通道配置
pub struct AdcChannel {
    pub channel_id: u8,          // ADC 通道号 (0-7)
    pub gpio_pin: u8,            // GPIO 引脚号
    pub attenuation: Attenuation,
    pub sensor_type: SensorType, // 传感器类型
    pub gain: f64,               // 增益因子
    pub offset: f64,             // 偏移量
}

// ADC 全局配置
pub struct AdcConfig {
    pub channels: Vec<AdcChannel>,
    pub sample_rate_hz: u32,
    pub resolution_bits: u8,     // 12 或 16
    pub reference_voltage_mv: u32,
    pub dma_enabled: bool,
}

// ADC 读取器（环形缓冲区）
pub struct AdcReader {
    config: AdcConfig,
    buffer: Vec<Vec<i16>>,       // 每通道 4096 样本的环形缓冲区
    buffer_pos: usize,
}
```

#### 3.1.2 关键转换公式

**原始值到 femtotesla 转换**:
```
fT = (raw / max_raw) * ref_voltage * gain + offset
```

代码实现 (`adc.rs:170-175`):
```rust
pub fn to_femtotesla(&self, raw: i16, channel: &AdcChannel) -> f64 {
    let max_raw = self.config.max_raw_value() as f64;
    let voltage_ratio = raw as f64 / max_raw;
    let voltage_mv = voltage_ratio * self.config.reference_voltage_mv as f64;
    voltage_mv * channel.gain + channel.offset
}
```

#### 3.1.3 数据流入路径

1. **生产环境**: DMA 控制器直接写入环形缓冲区
2. **测试/模拟**: 通过 `load_buffer()` 方法注入已知波形
3. **校准**: `fill_with_calibration_signal()` 生成标准正弦波用于增益验证

### 3.2 预处理模块实现细节

#### 3.2.1 IIR 滤波器系数

**二阶节（Biquad）结构**:
```
H(z) = (b0 + b1*z^-1 + b2*z^-2) / (a0 + a1*z^-1 + a2*z^-2)
```

**陷波滤波器设计** (`IirCoeffs::notch`):
- 品质因数 Q = 30（窄带抑制）
- 用于 50Hz/60Hz 市电干扰滤除

**固定点实现** (`apply_iir_fixed`):
- 系数缩放因子: 2^14 = 16384
- 使用 i64 中间计算防止溢出
- 输出钳位到 i16 范围

```rust
const SCALE: i64 = 1 << 14;
let y0 = (b0 * x0 + b1 * x1 + b2 * x2 - a1 * y1 - a2 * y2) >> 14;
let clamped = y0.clamp(i16::MIN as i64, i16::MAX as i64) as i16;
```

#### 3.2.2 处理流水线

```rust
pub fn process(&self, raw_data: &[Vec<f64>]) -> Vec<Vec<f64>> {
    raw_data.iter().map(|channel| {
        let mut data = self.apply_iir_float(channel, &hp_coeffs);  // 1. 高通
        if self.notch_50hz { data = self.apply_iir_float(&data, &notch_50); }
        if self.notch_60hz { data = self.apply_iir_float(&data, &notch_60); }
        data = self.apply_iir_float(&data, &lp_coeffs);           // 4. 低通
        self.downsample(&data, self.downsample_factor)            // 5. 降采样
    }).collect()
}
```

**降采样算法**: 块平均（Block Averaging）
- 非整数倍降采样支持（尾部短块单独平均）
- 抗混叠由前置低通滤波器保证

### 3.3 协议模块实现细节

#### 3.3.1 数据包结构

```rust
pub const PACKET_MAGIC: [u8; 4] = [b'r', b'U', b'v', b'N'];
pub const PROTOCOL_VERSION: u8 = 1;

pub struct PacketHeader {
    pub magic: [u8; 4],           // b"rUvN"
    pub version: u8,
    pub packet_id: u32,           // 单调递增包 ID
    pub timestamp_us: u64,        // 微秒时间戳
    pub num_channels: u8,
    pub samples_per_channel: u16,
    pub sample_rate_hz: u16,
}

pub struct ChannelData {
    pub channel_id: u8,
    pub samples: Vec<i16>,        // 固定点采样值
    pub scale_factor: f32,        // 转换为 fT 的比例因子
}

pub struct NeuralDataPacket {
    pub header: PacketHeader,
    pub channels: Vec<ChannelData>,
    pub quality: Vec<u8>,         // 每通道质量指标 (0-255)
    pub checksum: u32,            // CRC32 校验和
}
```

#### 3.3.2 CRC32 实现

使用 IEEE 多项式（0xEDB88320），查表-free 实现适合嵌入式环境：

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

#### 3.3.3 序列化策略

- **当前实现**: JSON（`std` 环境下便于调试）
- **生产 ESP32**: 计划使用紧凑二进制格式（bincode 或自定义）

### 3.4 TDM 模块实现细节

#### 3.4.1 同步方法

```rust
pub enum SyncMethod {
    GpsPps,        // GPS 秒脉冲
    NtpSync,       // NTP 网络时间同步
    WifiBeacon,    // WiFi Beacon 时间戳对齐
    LeaderFollower,// 主从节点同步（默认）
}
```

#### 3.4.2 调度算法

**时隙计算**:
```rust
pub fn get_slot(&self, node_id: u8, current_time_us: u64) -> Option<u32> {
    let node = self.nodes.iter().find(|n| n.node_id == node_id)?;
    let position_in_frame = (current_time_us % self.frame_duration_us as u64) as u32;
    let current_slot = position_in_frame / self.slot_duration_us;
    if current_slot == node.slot_index as u32 { Some(current_slot) } else { None }
}
```

**下一时隙等待时间**:
```rust
pub fn time_until_slot(&self, node_id: u8, current_time_us: u64) -> Option<u64> {
    // 计算到下一帧指定时隙开始的时间
    // 考虑当前是否已在时隙内（返回 0）
}
```

### 3.5 电源管理实现细节

#### 3.5.1 功耗模型

| 模式 | 电流消耗 | 场景 |
|------|----------|------|
| Active | 240 mA | 全速运行 |
| LowPower | 80 mA | 降频 + WiFi 省电 |
| UltraLowPower | 20 mA | 最小外设 |
| Sleep | 0.01 mA | 深度睡眠 |

#### 3.5.2 续航时间估算

```rust
pub fn estimate_runtime(&self, battery_capacity_mah: u32) -> f64 {
    let active_current = self.config.mode.estimated_current_ma();
    let sleep_current = PowerMode::Sleep.estimated_current_ma();
    
    let sample_active = self.config.sample_duty_cycle.clamp(0.0, 1.0);
    let wifi_overhead = 80.0 * self.config.wifi_duty_cycle.clamp(0.0, 1.0);
    
    let effective_current = active_current * sample_active 
                          + sleep_current * (1.0 - sample_active) 
                          + wifi_overhead;
    
    battery_capacity_mah as f64 / effective_current
}
```

#### 3.5.3 占空比优化算法

使用二分查找自动调整占空比以达到目标续航时间：

```rust
pub fn optimize_duty_cycle(&mut self, target_runtime_hours: f64) {
    let battery_mah = 2000u32;
    let mut low = 0.01_f64;
    let mut high = 1.0_f64;
    
    for _ in 0..50 {  // 50 次迭代收敛
        let mid = (low + high) / 2.0;
        self.config.sample_duty_cycle = mid;
        self.config.wifi_duty_cycle = mid;
        let runtime = self.estimate_runtime(battery_mah);
        if runtime < target_runtime_hours { high = mid; } else { low = mid; }
    }
    // 最终配置使用 low（满足目标续航的最低占空比）
}
```

### 3.6 聚合器实现细节

#### 3.6.1 时间同步策略

- **默认容差**: 1ms (`sync_tolerance_us: 1_000`)
- **匹配算法**: 以第一个节点的最早数据包为参考，在其他节点的缓冲区中查找时间戳在容差范围内的匹配包

#### 3.6.2 数据合并流程

```rust
pub fn try_assemble(&mut self) -> Option<MultiChannelTimeSeries> {
    // 1. 检查所有节点是否都有数据
    if self.buffers.iter().any(|b| b.is_empty()) { return None; }
    
    // 2. 使用第一个节点的最早包作为参考时间戳
    let ref_ts = self.buffers[0][0].header.timestamp_us;
    
    // 3. 在每个节点的缓冲区中查找匹配包
    let indices: Vec<usize> = self.buffers.iter().map(|buf| {
        buf.iter().position(|p| time_diff(p.header.timestamp_us, ref_ts) <= tolerance)
    }).collect::<Option<Vec<_>>>()?;
    
    // 4. 移除匹配包并合并通道数据
    // 5. 构建 MultiChannelTimeSeries
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 行数 | 核心内容 |
|------|------|----------|
| `lib.rs` | 28 | 模块导出、公共 API 暴露 |
| `adc.rs` | 313 | ADC 配置、读取器、单位转换、测试 |
| `preprocessing.rs` | 289 | IIR 滤波器、降采样、边缘预处理流水线 |
| `protocol.rs` | 228 | 数据包定义、序列化、CRC32、校验 |
| `tdm.rs` | 187 | TDM 调度器、时隙管理、同步方法 |
| `power.rs` | 242 | 功耗管理、续航估算、占空比优化 |
| `aggregator.rs` | 214 | 多节点数据聚合、时间同步 |

### 4.2 关键代码路径

#### 4.2.1 数据采集路径

```
硬件中断/DMA → AdcReader::load_buffer() → AdcReader::read_samples()
    → to_femtotesla() 转换 → EdgePreprocessor::process()
    → NeuralDataPacket 构建 → serialize() → 网络传输
```

**关键代码位置**:
- 缓冲区加载: `adc.rs:183-198`
- 采样读取: `adc.rs:135-164`
- 单位转换: `adc.rs:166-175`

#### 4.2.2 预处理路径

```
原始数据 → apply_iir_float(highpass) → apply_iir_float(notch_50/60)
    → apply_iir_float(lowpass) → downsample() → 处理后数据
```

**关键代码位置**:
- 处理流水线: `preprocessing.rs:190-215`
- 固定点 IIR: `preprocessing.rs:105-138`
- 浮点 IIR: `preprocessing.rs:140-162`
- 降采样: `preprocessing.rs:164-180`

#### 4.2.3 数据包构建路径

```
NeuralDataPacket::new() → 填充通道数据 → update_checksum()
    → serialize() → 字节流
```

**关键代码位置**:
- 包创建: `protocol.rs:59-82`
- 校验和计算: `protocol.rs:103-118`
- 序列化: `protocol.rs:84-88`

#### 4.2.4 多节点聚合路径

```
receive_packet(node_id, packet) → 缓冲区存储
    → try_assemble() → 时间戳匹配 → MultiChannelTimeSeries
```

**关键代码位置**:
- 包接收: `aggregator.rs:35-48`
- 聚合组装: `aggregator.rs:55-104`

### 4.3 测试覆盖

每个模块都包含内联测试 (`#[cfg(test)]`)，测试覆盖:

| 模块 | 测试数量 | 关键测试 |
|------|----------|----------|
| `adc` | 5 | 单位转换精度、采样读取长度、缓冲区加载、零采样错误、衰减电压 |
| `preprocessing` | 6 | 降采样因子、IIR 固定点、陷波系数验证、处理输出长度 |
| `protocol` | 6 | 序列化往返、校验和验证、时间序列转换、非法 Magic 拒绝 |
| `tdm` | 6 | 时隙分配、帧回绕、未知节点处理、时隙等待时间、动态添加节点 |
| `power` | 6 | 续航估算、低占空比、睡眠判断、占空比优化、模式电流 |
| `aggregator` | 5 | 两节点聚合、容差内聚合、超出容差、无效节点、缓冲区消耗 |

---

## 5. 依赖与外部交互

### 5.1 依赖关系

#### 5.1.1 Cargo.toml 配置

```toml
[features]
default = ["std"]
std = []
no_std = []
simulator = ["std"]

[dependencies]
ruv-neural-core = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
tracing = { workspace = true }
num-traits = { workspace = true }
```

#### 5.1.2 外部依赖说明

| 依赖 | 用途 |
|------|------|
| `ruv-neural-core` | 核心类型 (`SensorType`, `MultiChannelTimeSeries`, `RuvNeuralError`) |
| `serde` | 配置和数据结构的序列化/反序列化 |
| `serde_json` | 数据包的 JSON 编码（当前实现） |
| `tracing` | 日志和性能追踪 |
| `num-traits` | 数值类型抽象 |

### 5.2 与 ruv-neural-core 的交互

#### 5.2.1 使用的核心类型

```rust
// sensor.rs
pub enum SensorType {
    NvDiamond,           // 本 crate 主要使用的传感器类型
    Opm,
    Eeg,
    SquidMeg,
    AtomInterferometer,
}

// signal.rs
pub struct MultiChannelTimeSeries {
    pub data: Vec<Vec<f64>>,
    pub sample_rate_hz: f64,
    pub num_channels: usize,
    pub num_samples: usize,
    pub timestamp_start: f64,
}

// error.rs
pub enum RuvNeuralError {
    Sensor(String),
    Signal(String),
    ChannelOutOfRange { channel: usize, max: usize },
    DimensionMismatch { expected: usize, got: usize },
    InsufficientData { needed: usize, have: usize },
    Serialization(String),
}
```

### 5.3 与 wifi-densepose-hardware 的交互

`wifi-densepose-hardware/src/esp32/` 模块调用本 crate:

- **TDM 协调**: `wifi-densepose-hardware/src/esp32/tdm.rs` 提供更复杂的 TDM 调度（支持 16 节点、漂移补偿）
- **安全传输**: `wifi-densepose-hardware/src/esp32/secure_tdm.rs` 和 `quic_transport.rs` 提供加密传输
- **CSI 帧处理**: `wifi-densepose-hardware/src/csi_frame.rs` 处理 WiFi CSI 数据

**交互模式**:
- `wifi-densepose-hardware` 使用本 crate 的 `TdmScheduler` 进行基础时隙计算
- 数据通过 `NeuralDataPacket` 格式交换
- 聚合器 `NodeAggregator` 接收来自多个 ESP32 节点的数据包

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 序列化格式风险

**问题**: 当前使用 JSON 序列化 (`protocol.rs:87`)，生产 ESP32 环境下存在以下问题:
- 数据包体积大，浪费带宽
- JSON 解析在嵌入式环境消耗过多资源
- 注释中提到 "production ESP32 build would use a compact binary format" 但未实现

**风险等级**: 高  
**影响**: 生产部署时网络拥塞、延迟增加、电池消耗加剧

#### 6.1.2 时间同步精度风险

**问题**: 
- TDM 模块默认容差 1ms，对于某些高精度应用可能不足
- 没有实现时钟漂移的动态补偿算法（`wifi-densepose-hardware` 中有更完整的实现）
- GPS PPS 和 NTP 同步方法声明但未实现具体协议

**风险等级**: 中  
**影响**: 多节点数据时间对齐误差

#### 6.1.3 内存使用风险

**问题**:
- `AdcReader` 默认分配 4096 样本/通道的环形缓冲区
- 对于 16 通道 16 位采样，单节点需要 128KB 缓冲区
- 在 ESP32-S3 的 512KB SRAM 中可能紧张

**风险等级**: 中  
**影响**: 内存不足导致系统不稳定

#### 6.1.4 固定点溢出风险

**问题**:
- `apply_iir_fixed` 使用 i64 中间计算，但系数缩放 2^14 后仍可能溢出
- 对于高增益或共振滤波器，输出可能超出 i16 范围被钳位

**风险等级**: 低  
**影响**: 信号失真

### 6.2 边界条件

#### 6.2.1 已处理的边界

| 边界条件 | 处理方式 |
|----------|----------|
| 零采样请求 | `read_samples(0)` 返回错误 (`adc.rs:136-140`) |
| 空通道配置 | 返回 `Sensor` 错误 (`adc.rs:143-147`) |
| 通道索引越界 | `ChannelOutOfRange` 错误 (`adc.rs:184-189`) |
| 分辨率 >= 16 位 | 钳位到 15 位防止溢出 (`adc.rs:77-80`) |
| 占空比 > 1.0 | `clamp(0.0, 1.0)` 钳位 (`power.rs:82-83`) |
| 无效节点 ID | `Sensor` 错误 (`aggregator.rs:40-45`) |

#### 6.2.2 未处理的边界

| 边界条件 | 潜在问题 |
|----------|----------|
| 数据包超过 MTU | 未检查序列化后大小，可能导致 UDP 分片 |
| 环形缓冲区溢出 | `load_buffer` 只写入前 buf_len 个样本，静默丢弃溢出数据 |
| 时间戳回绕 | u64 微秒时间戳在长时间运行后可能回绕，未处理 |
| 负频率输入 | `IirCoeffs::notch` 等未验证输入频率为正 |

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **实现二进制序列化格式**
   - 使用 `bincode` 或自定义紧凑格式替代 JSON
   - 预期收益: 数据包体积减少 50-70%，解析速度提升 10x
   - 代码位置: `protocol.rs` 的 `serialize`/`deserialize` 方法

2. **添加内存配置选项**
   - 允许调用方指定环形缓冲区大小
   - 根据通道数量和采样率动态计算最优大小
   - 代码位置: `adc.rs` 的 `AdcReader::new`

3. **实现完整的 TDM 同步协议**
   - 添加 GPS PPS 中断处理
   - 实现 NTP 客户端
   - 添加时钟漂移估计和补偿
   - 参考: `wifi-densepose-hardware/src/esp32/tdm.rs` 的实现

#### 6.3.2 中优先级改进

4. **增强错误处理**
   - 添加数据包大小检查
   - 为环形缓冲区溢出添加警告日志
   - 添加时间戳异常检测

5. **优化固定点 IIR 实现**
   - 添加溢出检测和警告
   - 实现级联二阶节（SOS）以提高数值稳定性
   - 考虑使用 Q15/Q31 格式标准

6. **添加数据压缩**
   - 实现增量编码（Delta Encoding）
   - 添加可选的 LZ4 压缩（如果 ESP32 性能允许）

#### 6.3.3 低优先级改进

7. **添加更多校准功能**
   - 自动增益校准
   - 通道间延迟校准
   - 温度漂移补偿

8. **增强测试覆盖**
   - 添加压力测试（长时间运行）
   - 添加边界条件测试
   - 添加与 `wifi-densepose-hardware` 的集成测试

### 6.4 与相关 crate 的协同建议

| 协同点 | 建议 |
|--------|------|
| `ruv-neural-core` | 考虑将 `NeuralDataPacket` 的核心定义移至 core，实现更好的跨 crate 兼容性 |
| `wifi-densepose-hardware` | 统一 TDM 实现，避免重复代码（当前两者都有 TDM 调度器） |
| `ruv-neural-sensor` | 添加模拟器支持 `AdcReader` 接口，便于离线测试 |

---

## 7. 总结

`ruv-neural-esp32` 是一个设计良好的嵌入式神经传感数据采集 crate，实现了从 ADC 读取到网络传输的完整数据通路。其核心优势包括:

1. **模块化设计**: 6 个清晰的模块分工，职责单一
2. **双模式支持**: `std` 和 `no_std` 环境兼容
3. **完善的测试**: 每个模块都有内联测试覆盖
4. **低功耗考虑**: 电源管理模块提供精细的功耗控制

主要风险在于生产就绪度:
- JSON 序列化不适合生产环境
- 部分高级功能（如 GPS 同步）仅声明未实现
- 内存使用需要针对具体硬件配置优化

建议优先解决序列化格式和内存配置问题，以实现生产部署。
