# ruv-neural-esp32 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-esp32`  
> **研究执行器**: executor=kimi; model=k2p5  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-esp32` 是 rUv Neural 系统的 **ESP32 边缘计算集成层**，专为在 ESP32 微控制器上运行而设计。该 crate 位于神经信号采集 pipeline 的最前端，负责：

- **传感器数据采集**: 通过 ADC 接口读取 NV Diamond 等磁强计传感器的原始信号
- **边缘预处理**: 在设备端执行轻量级信号处理（滤波、降采样），减少传输带宽
- **多节点协调**: 通过 TDM（时分复用）机制协调多个 ESP32 节点的数据采集
- **数据封装传输**: 将采集的数据打包为结构化数据包，通过 WiFi/UART 发送至后端
- **电源管理**: 实现电池供电场景下的功耗优化与休眠调度

### 1.2 架构上下文

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              rUv Neural 系统架构                              │
├─────────────────────────────────────────────────────────────────────────────┤
│  边缘层 (Edge)              传输层              后端层 (Backend)              │
│  ┌──────────────┐          ┌────────┐         ┌──────────────────────────┐  │
│  │ ESP32 Node 1 │──┐       │        │         │  ruv-neural-signal       │  │
│  │  ┌────────┐  │  │       │  WiFi  │         │  (信号处理/连接性分析)      │  │
│  │  │  ADC   │  │  │       │  /UART │         └──────────────────────────┘  │
│  │  │  TDM   │  │  ├──────▶│        │──┐      ┌──────────────────────────┐  │
│  │  │ Power  │  │  │       │        │  │      │  ruv-neural-graph        │  │
│  │  └────────┘  │  │       └────────┘  │      │  (脑网络图构建)            │  │
│  └──────────────┘  │                   │      └──────────────────────────┘  │
│  ┌──────────────┐  │    ┌──────────┐   │      ┌──────────────────────────┐  │
│  │ ESP32 Node N │──┘    │Aggregator│───┘      │  ruv-neural-mincut       │  │
│  │  ┌────────┐  │       │(多节点聚合)│          │  (最小割/拓扑分析)          │  │
│  │  │Protocol│  │       └──────────┘          └──────────────────────────┘  │
│  │  │Preproc │  │                                              ...          │
│  │  └────────┘  │                                                           │
│  └──────────────┘                                                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责矩阵

| 模块 | 职责 | 运行环境 |
|------|------|----------|
| `adc` | ADC 配置、原始数据读取、femtotesla 单位转换 | ESP32 硬件/模拟器 |
| `tdm` | 多节点时分复用调度、时隙管理 | ESP32 硬件/模拟器 |
| `protocol` | 数据包封装、CRC32 校验、序列化 | 全平台 |
| `aggregator` | 多节点数据聚合、时间戳同步 | 后端/协调节点 |
| `preprocessing` | IIR 滤波、降采样、工频陷波 | ESP32 硬件/模拟器 |
| `power` | 功耗估算、休眠调度、占空比优化 | ESP32 硬件/模拟器 |

---

## 2. 功能点目的

### 2.1 ADC 数据采集 (`adc.rs`)

**目的**: 提供 ESP32 ADC 外设的抽象接口，将原始 ADC 读数转换为物理单位（femtotesla）。

**关键功能**:
- 支持 4 种衰减配置（0dB/2.5dB/6dB/11dB），对应不同电压测量范围
- 可配置采样率（默认 1000Hz）、分辨率（12/16 bit）
- 基于环形缓冲区的数据读取器（4096 样本/通道）
- 支持 DMA 连续采样模式标记
- 内置校准信号生成（正弦波）用于自测试

**单位转换公式**:
```
fT = (raw / max_raw) * ref_voltage_mv * gain + offset
```

### 2.2 TDM 多节点调度 (`tdm.rs`)

**目的**: 实现无冲突的多节点数据采集调度，避免无线信道碰撞。

**关键功能**:
- 基于时隙的帧结构：每个节点在分配的时隙内传输数据
- 支持 4 种同步机制：GPS PPS、NTP、WiFi Beacon、Leader-Follower
- 动态计算下一时隙开始时间，支持休眠调度
- 帧周期自动计算：`frame_duration_us = slot_duration_us * num_nodes`

### 2.3 通信协议 (`protocol.rs`)

**目的**: 定义 ESP32 节点与 RuVector 后端之间的可靠数据传输格式。

**关键功能**:
- 魔数标识 `b"rUvN"` 用于数据包边界识别
- 协议版本管理（当前 v1）
- 固定点样本存储（i16）+ 比例因子，平衡精度与带宽
- CRC32-IEEE 校验（多项式 0xEDB88320）
- 支持转换为 `MultiChannelTimeSeries` 供后端处理

### 2.4 数据聚合 (`aggregator.rs`)

**目的**: 在协调节点或后端收集多个 ESP32 节点的数据，按时间戳对齐合并。

**关键功能**:
- 每节点独立缓冲区管理
- 可配置时间戳容差（默认 1ms）用于包匹配
- 自动将多节点数据合并为统一的多通道时间序列
- 支持任意节点数扩展

### 2.5 边缘预处理 (`preprocessing.rs`)

**目的**: 在 ESP32 上执行轻量级信号处理，减少原始数据传输量。

**关键功能**:
- 二阶 IIR 滤波（陷波/高通/低通）
- 定点运算支持（14 位缩放因子）用于无 FPU 场景
- 50Hz/60Hz 工频陷波（可配置）
- 块平均降采样
- 默认处理链：高通 → 50Hz 陷波 → 60Hz 陷波 → 低通 → 降采样

### 2.6 电源管理 (`power.rs`)

**目的**: 优化电池供电场景下的续航时间。

**关键功能**:
- 4 种功耗模式：Active（240mA）、LowPower（80mA）、UltraLowPower（20mA）、Sleep（0.01mA）
- 占空比估算与运行时预测
- 自动占空比优化（二分查找）以达到目标续航
- 基于周期的休眠决策（1 秒周期）

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 ADC 配置 (`AdcConfig`)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AdcConfig {
    pub channels: Vec<AdcChannel>,      // 通道配置列表
    pub sample_rate_hz: u32,            // 目标采样率
    pub resolution_bits: u8,            // ADC 分辨率 (12/16)
    pub reference_voltage_mv: u32,      // 参考电压 (mV)
    pub dma_enabled: bool,              // DMA 使能标志
}
```

#### 3.1.2 TDM 节点与调度器 (`TdmNode`, `TdmScheduler`)

```rust
pub struct TdmNode {
    pub node_id: u8,        // 节点唯一标识
    pub slot_index: u8,     // 时隙索引
    pub channels: Vec<u8>,  // 负责的 ADC 通道
}

pub struct TdmScheduler {
    pub nodes: Vec<TdmNode>,
    pub slot_duration_us: u32,      // 单时隙时长 (μs)
    pub frame_duration_us: u32,     // 帧周期 (μs)
    pub sync_method: SyncMethod,    // 同步方式
}
```

#### 3.1.3 神经数据包 (`NeuralDataPacket`)

```rust
pub struct NeuralDataPacket {
    pub header: PacketHeader,       // 元数据头
    pub channels: Vec<ChannelData>, // 通道数据
    pub quality: Vec<u8>,           // 信号质量 (0-255)
    pub checksum: u32,              // CRC32 校验值
}

pub struct PacketHeader {
    pub magic: [u8; 4],             // 魔数 b"rUvN"
    pub version: u8,                // 协议版本
    pub packet_id: u32,             // 包序号
    pub timestamp_us: u64,          // 时间戳 (μs)
    pub num_channels: u8,           // 通道数
    pub samples_per_channel: u16,   // 每通道样本数
    pub sample_rate_hz: u16,        // 采样率
}

pub struct ChannelData {
    pub channel_id: u8,             // 通道 ID
    pub samples: Vec<i16>,          // 固定点样本
    pub scale_factor: f32,          // 转换系数
}
```

#### 3.1.4 IIR 滤波系数 (`IirCoeffs`)

```rust
pub struct IirCoeffs {
    pub b: [f64; 3],  // 分子系数 [b0, b1, b2]
    pub a: [f64; 3],  // 分母系数 [a0, a1, a2]
}
// 传递函数: H(z) = (b0 + b1*z^-1 + b2*z^-2) / (a0 + a1*z^-1 + a2*z^-2)
```

### 3.2 关键流程

#### 3.2.1 ADC 数据采集流程

```
┌─────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  硬件/DMA    │     │  AdcReader      │     │  后端处理        │
│  采样中断    │────▶│  (ring buffer)  │────▶│  (fT 转换)       │
└─────────────┘     └─────────────────┘     └─────────────────┘
                            │
                            ▼
                    ┌─────────────────┐
                    │  load_buffer()  │  // DMA 写入/测试注入
                    └─────────────────┘
                            │
                            ▼
                    ┌─────────────────┐
                    │  read_samples() │  // 读取并转换为 fT
                    └─────────────────┘
```

**关键代码路径**:
- `AdcReader::new()` - 初始化环形缓冲区 (4096 样本/通道)
- `AdcReader::load_buffer()` - 生产数据输入路径（DMA 或测试注入）
- `AdcReader::read_samples()` - 读取样本并执行单位转换
- `AdcReader::to_femtotesla()` - 原始值到 femtotesla 的转换

#### 3.2.2 TDM 时隙判定流程

```rust
// 计算当前时隙
let position_in_frame = current_time_us % frame_duration_us;
let current_slot = position_in_frame / slot_duration_us;
let is_my_turn = current_slot == my_slot_index;
```

**关键代码路径**:
- `TdmScheduler::get_slot()` - 获取节点当前时隙
- `TdmScheduler::is_my_slot()` - 判断是否处于本节点时隙
- `TdmScheduler::time_until_slot()` - 计算距离下一时隙的时间（用于休眠）

#### 3.2.3 数据包封装与校验流程

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  原始样本数据    │────▶│  NeuralDataPacket│────▶│  JSON 序列化     │
│  (Vec<i16>)     │     │  (结构填充)       │     │  (std 模式)      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                               │
                               ▼
                        ┌─────────────────┐
                        │  update_checksum│  // CRC32 计算
                        └─────────────────┘
                               │
                               ▼
                        ┌─────────────────┐
                        │  网络传输        │
                        └─────────────────┘
```

**关键代码路径**:
- `NeuralDataPacket::new()` - 创建空包
- `NeuralDataPacket::update_checksum()` - 计算并存储 CRC32
- `NeuralDataPacket::verify_checksum()` - 校验完整性
- `NeuralDataPacket::serialize()` - JSON 序列化（std 模式）
- `NeuralDataPacket::to_multichannel_timeseries()` - 转换为后端格式

#### 3.2.4 边缘预处理流程

```
输入: raw_data[channels][samples]
  │
  ▼
┌─────────────────┐
│ 高通滤波 (0.5Hz) │  // 去除 DC 漂移
└─────────────────┘
  │
  ▼
┌─────────────────┐
│ 50Hz 陷波滤波   │  // 去除工频干扰 (可选)
└─────────────────┘
  │
  ▼
┌─────────────────┐
│ 60Hz 陷波滤波   │  // 去除工频干扰 (可选)
└─────────────────┘
  │
  ▼
┌─────────────────┐
│ 低通滤波 (200Hz)│  // 抗混叠
└─────────────────┘
  │
  ▼
┌─────────────────┐
│ 块平均降采样     │  // 降低数据率
└─────────────────┘
  │
  ▼
输出: processed_data[channels][samples/downsample_factor]
```

**关键代码路径**:
- `EdgePreprocessor::process()` - 完整处理链
- `EdgePreprocessor::apply_iir_float()` - 浮点 IIR 实现
- `EdgePreprocessor::apply_iir_fixed()` - 定点 IIR 实现（ESP32 无 FPU 场景）
- `IirCoeffs::notch()` / `highpass()` / `lowpass()` - 滤波器设计

#### 3.2.5 多节点聚合流程

```
Node 0 Packet(t=1000) ──┐
                        ├──▶ ┌─────────────────┐ ──▶ MultiChannelTimeSeries
Node 1 Packet(t=1005) ──┤    │  NodeAggregator │      (合并所有通道)
                        │    │  (timestamp     │
Node N Packet(t=1002) ──┘    │   tolerance)    │
                             └─────────────────┘
```

**关键代码路径**:
- `NodeAggregator::receive_packet()` - 接收并缓冲节点数据
- `NodeAggregator::try_assemble()` - 尝试按时间戳对齐合并
- 容差匹配算法：`|timestamp - ref_timestamp| <= sync_tolerance_us`

### 3.3 关键算法

#### 3.3.1 CRC32-IEEE 实现

```rust
pub fn compute_checksum(data: &[u8]) -> u32 {
    let mut crc: u32 = 0xFFFF_FFFF;
    for &byte in data {
        crc ^= byte as u32;
        for _ in 0..8 {
            if crc & 1 != 0 {
                crc = (crc >> 1) ^ 0xEDB8_8320;  // IEEE 多项式
            } else {
                crc >>= 1;
            }
        }
    }
    !crc
}
```

#### 3.3.2 定点 IIR 滤波实现

```rust
const SCALE: i64 = 1 << 14;  // 14 位定点缩放

// 系数预缩放
let b0 = (coeffs.b[0] * SCALE as f64) as i64;
...

// 差分方程计算（整数运算）
let y0 = (b0 * x0 + b1 * x1 + b2 * x2 - a1 * y1 - a2 * y2) >> 14;

// 输出限幅
let clamped = y0.clamp(i16::MIN as i64, i16::MAX as i64) as i16;
```

#### 3.3.3 陷波滤波器设计

```rust
pub fn notch(freq_hz: f64, sample_rate_hz: f64) -> Self {
    let w0 = 2.0 * PI * freq_hz / sample_rate_hz;
    let q = 30.0;  // 品质因数，控制陷波带宽
    let alpha = w0.sin() / (2.0 * q);
    let cos_w0 = w0.cos();

    // 二阶陷波滤波器系数
    let b0 = 1.0;
    let b1 = -2.0 * cos_w0;
    let b2 = 1.0;
    let a0 = 1.0 + alpha;
    let a1 = -2.0 * cos_w0;
    let a2 = 1.0 - alpha;

    // 归一化
    Self {
        b: [b0 / a0, b1 / a0, b2 / a0],
        a: [1.0, a1 / a0, a2 / a0],
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-esp32/
├── Cargo.toml              # 包配置
├── src/
│   ├── lib.rs              # 模块导出、公共接口
│   ├── adc.rs              # ADC 接口与数据读取 (313 lines)
│   ├── tdm.rs              # TDM 调度器 (187 lines)
│   ├── protocol.rs         # 通信协议 (228 lines)
│   ├── aggregator.rs       # 多节点聚合 (214 lines)
│   ├── preprocessing.rs    # 边缘预处理 (289 lines)
│   └── power.rs            # 电源管理 (242 lines)
```

### 4.2 关键代码引用

| 功能 | 文件 | 行号范围 | 关键函数/结构 |
|------|------|----------|---------------|
| ADC 配置 | `adc.rs` | 40-99 | `AdcConfig`, `AdcChannel`, `Attenuation` |
| ADC 读取 | `adc.rs` | 109-247 | `AdcReader::new`, `read_samples`, `to_femtotesla` |
| TDM 调度 | `tdm.rs` | 39-121 | `TdmScheduler::new`, `is_my_slot`, `time_until_slot` |
| 数据包封装 | `protocol.rs` | 47-156 | `NeuralDataPacket`, `PacketHeader`, `ChannelData` |
| CRC32 校验 | `protocol.rs` | 103-136 | `compute_checksum`, `update_checksum`, `verify_checksum` |
| 节点聚合 | `aggregator.rs` | 18-121 | `NodeAggregator::new`, `receive_packet`, `try_assemble` |
| IIR 滤波 | `preprocessing.rs` | 8-67 | `IirCoeffs::notch`, `highpass`, `lowpass` |
| 定点滤波 | `preprocessing.rs` | 105-138 | `apply_iir_fixed` |
| 预处理管道 | `preprocessing.rs` | 182-216 | `EdgePreprocessor::process` |
| 功耗估算 | `power.rs` | 57-96 | `PowerManager::estimate_runtime` |
| 占空比优化 | `power.rs` | 113-136 | `optimize_duty_cycle` |

### 4.3 测试覆盖

每个模块都包含内联测试（`#[cfg(test)]`）：

| 模块 | 测试函数 | 测试目的 |
|------|----------|----------|
| `adc` | `test_to_femtotesla_known_value` | 验证单位转换精度 |
| `adc` | `test_load_buffer_and_read` | 验证缓冲区读写 |
| `tdm` | `test_tdm_scheduler_slot_assignment` | 验证时隙分配 |
| `tdm` | `test_time_until_slot` | 验证休眠时间计算 |
| `protocol` | `test_serialize_deserialize_roundtrip` | 验证序列化一致性 |
| `protocol` | `test_checksum_verification` | 验证 CRC32 校验 |
| `aggregator` | `test_assemble_two_nodes` | 验证双节点聚合 |
| `aggregator` | `test_assemble_with_tolerance` | 验证时间戳容差 |
| `preprocessing` | `test_process_output_length` | 验证降采样输出长度 |
| `preprocessing` | `test_iir_fixed_passthrough_dc` | 验证定点滤波器 |
| `power` | `test_estimate_runtime_active` | 验证功耗估算 |
| `power` | `test_optimize_duty_cycle` | 验证占空比优化 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
ruv-neural-esp32
    │
    ├──▶ ruv-neural-core (workspace)
    │       ├── sensor::SensorType
    │       ├── signal::MultiChannelTimeSeries
    │       ├── error::RuvNeuralError
    │       └── ...
    │
    └──▶ (其他外部 crate)
            ├── serde (序列化)
            ├── serde_json (JSON 处理)
            ├── tracing (日志)
            └── num-traits (数值 trait)
```

### 5.2 Cargo.toml 配置

```toml
[features]
default = ["std"]
std = []           # 标准库支持（主机测试/模拟器）
no_std = []        # 无标准库（真实 ESP32 硬件）
simulator = ["std"] # 模拟器模式

[dependencies]
ruv-neural-core = { workspace = true }  # 核心类型
serde = { workspace = true }             # 序列化
serde_json = { workspace = true }        # JSON 支持
tracing = { workspace = true }           # 日志追踪
num-traits = { workspace = true }        # 数值抽象

[dev-dependencies]
rand = { workspace = true }              # 测试随机数
approx = { workspace = true }            # 浮点比较
```

### 5.3 与核心库的交互

| 依赖项 | 来源 | 用途 |
|--------|------|------|
| `SensorType` | `ruv-neural-core::sensor` | 标识传感器类型（NV Diamond、OPM 等） |
| `MultiChannelTimeSeries` | `ruv-neural-core::signal` | 后端数据格式转换目标 |
| `RuvNeuralError` | `ruv-neural-core::error` | 统一错误类型 |
| `Result<T>` | `ruv-neural-core` | 统一结果类型 |

### 5.4 调用方分析

根据 `witness.rs` 中的能力证明矩阵，`ruv-neural-esp32` 的能力被以下组件依赖：

- **ruv-neural-cli**: 完整 pipeline 的端到端测试
- **后端聚合服务**: 接收并处理 ESP32 节点数据

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **序列化格式** | 中 | 当前使用 JSON 序列化（std 模式），生产 ESP32 应使用紧凑二进制格式 | 已实现 `serialize()` 方法，可替换为 `bincode` 或自定义二进制格式 |
| **定点精度** | 中 | 14 位定点 IIR 可能引入量化误差 | 提供浮点版本 `apply_iir_float` 供 std 环境使用 |
| **时间戳同步** | 高 | TDM 依赖精确时间同步，时钟漂移会导致时隙冲突 | 支持多种同步机制（GPS/NTP/WiFi Beacon），建议生产使用 GPS PPS |
| **缓冲区溢出** | 中 | 环形缓冲区大小固定（4096 样本），高采样率下可能溢出 | 需根据采样率计算合适的缓冲区大小 |
| **CRC32 性能** | 低 | 软件 CRC32 计算在大量数据时消耗 CPU | 可替换为 ESP32 硬件 CRC 加速 |

### 6.2 边界条件

| 边界 | 限制 | 代码位置 |
|------|------|----------|
| 最大通道数 | 受 `num_channels: u8` 限制，理论 255 | `protocol.rs:28` |
| 最大样本数 | 受 `samples_per_channel: u16` 限制，65535 | `protocol.rs:30` |
| ADC 分辨率 | 限制为 15 位（防止 i16 溢出） | `adc.rs:77-79` |
| 时间戳容差 | 默认 1ms，可配置 | `aggregator.rs:30` |
| 占空比范围 | 0.0-1.0，自动 clamp | `power.rs:82-83` |

### 6.3 改进建议

#### 6.3.1 短期优化

1. **紧凑二进制序列化**
   - 当前 JSON 格式带宽效率低
   - 建议实现 `bincode` 或自定义二进制格式
   - 代码位置：`protocol.rs:84-101`

2. **ESP32 硬件抽象**
   - 当前 `load_buffer()` 为软件接口
   - 建议添加 ESP32 HAL 集成，支持真实 DMA
   - 依赖：`embedded-hal`（已在 workspace 配置）

3. **动态缓冲区大小**
   - 当前固定 4096 样本
   - 建议根据采样率和 TDM 帧周期动态计算

#### 6.3.2 中期增强

1. **自适应滤波**
   - 当前陷波频率固定 50/60Hz
   - 建议实现自适应工频检测，自动选择陷波频率

2. **数据压缩**
   - 添加 Delta 编码或轻量级压缩（如 LZ4）
   - 进一步减少无线传输带宽

3. **批量聚合优化**
   - 当前 `try_assemble()` 每次处理一个时间窗口
   - 支持批量处理多个连续窗口，减少开销

#### 6.3.3 长期架构

1. **no_std 完整支持**
   - 当前部分功能依赖 std（如 `Vec`）
   - 建议引入 `heapless` 或 `alloc` 支持，实现纯 no_std 运行

2. **分布式时钟同步**
   - 实现 PTP (Precision Time Protocol) 支持
   - 亚微秒级同步精度，支持高密度节点部署

3. **边缘 AI 推理**
   - 集成轻量级神经网络（如 TensorFlow Lite Micro）
   - 在 ESP32 上执行异常检测，减少无效数据传输

---

## 7. 附录

### 7.1 常量定义

| 常量 | 值 | 位置 | 说明 |
|------|-----|------|------|
| `PACKET_MAGIC` | `[b'r', b'U', b'v', b'N']` | `protocol.rs:11` | 数据包魔数 |
| `PROTOCOL_VERSION` | `1` | `protocol.rs:14` | 协议版本 |
| `DEFAULT_BUFFER_SIZE` | `4096` | `adc.rs:121` | 环形缓冲区大小 |
| `DEFAULT_SYNC_TOLERANCE_US` | `1000` | `aggregator.rs:30` | 默认时间戳容差 |
| `FIXED_SCALE_BITS` | `14` | `preprocessing.rs:110` | 定点缩放位数 |

### 7.2 默认配置值

| 配置项 | 默认值 | 位置 |
|--------|--------|------|
| 采样率 | 1000 Hz | `adc.rs:93` |
| ADC 分辨率 | 12 bit | `adc.rs:94` |
| 参考电压 | 3300 mV | `adc.rs:95` |
| 高通截止频率 | 0.5 Hz | `preprocessing.rs:98` |
| 低通截止频率 | 200 Hz | `preprocessing.rs:99` |
| 降采样因子 | 1（不降采样） | `preprocessing.rs:100` |

---

*文档结束*
