# ruv-neural-esp32/src/adc.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`adc.rs` 是 rUv Neural ESP32 边缘计算 crate 的核心数据采集模块，负责 ESP32 硬件的 ADC（模数转换器）接口抽象和传感器数据读取。该模块将原始 ADC 数字值转换为物理单位（femtotesla，飞特斯拉），为后续的神经信号预处理和分析提供标准化的数据输入。

### 1.2 应用场景
- **NV Diamond 磁力计读取**: 将 NV 色心钻石磁力计的模拟输出转换为数字信号
- **多通道传感器阵列**: 支持最多 8 个 ADC 通道（ESP32 硬件限制）
- **实时数据流**: 通过环形缓冲区实现连续采样，支持 DMA 传输
- **离线测试与校准**: 提供校准信号生成和手动数据注入能力

### 1.3 架构角色
```
传感器硬件 → ADC 外设 → adc.rs (转换/缓冲) → preprocessing.rs → protocol.rs → 网络传输
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 使用场景 |
|------|------|----------|
| `Attenuation` 枚举 | 配置 ADC 输入衰减，匹配不同电压范围的传感器 | 传感器电压输出范围差异大时使用 |
| `AdcChannel` 结构体 | 定义单个 ADC 通道的完整配置 | 通道初始化、传感器类型识别 |
| `AdcConfig` 结构体 | 管理多通道 ADC 系统配置 | 系统初始化、配置持久化 |
| `AdcReader` 结构体 | 环形缓冲区数据读取和物理单位转换 | 主数据采集循环 |
| `load_buffer()` | 接收原始 ADC 数据（DMA 或手动注入） | DMA 中断回调、测试数据注入 |
| `read_samples()` | 读取并转换采样值为 femtotesla | 数据消费者调用 |
| `fill_with_calibration_signal()` | 生成标准正弦波用于系统自检 | 出厂测试、增益验证 |

### 2.2 单位转换设计

转换公式：`fT = (raw / max_raw) * ref_voltage * gain + offset`

- **raw**: 原始 ADC 读数（i16）
- **max_raw**: 根据分辨率计算的最大原始值（如 12bit = 4095）
- **ref_voltage**: 参考电压（毫伏）
- **gain/offset**: 每通道校准参数

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 衰减配置 - 控制可测量电压范围
pub enum Attenuation {
    Db0,    // ~100-950 mV
    Db2_5,  // ~100-1250 mV
    Db6,    // ~150-1750 mV
    Db11,   // ~150-2450 mV (默认)
}

// 单通道配置
pub struct AdcChannel {
    pub channel_id: u8,        // ADC 通道号 (0-7)
    pub gpio_pin: u8,          // 对应的 GPIO 引脚
    pub attenuation: Attenuation,
    pub sensor_type: SensorType,  // 来自 ruv_neural_core
    pub gain: f64,             // 物理单位转换增益
    pub offset: f64,           // 物理单位转换偏移
}

// ADC 系统配置
pub struct AdcConfig {
    pub channels: Vec<AdcChannel>,
    pub sample_rate_hz: u32,       // 目标采样率
    pub resolution_bits: u8,       // 分辨率 (12 或 16)
    pub reference_voltage_mv: u32, // 参考电压
    pub dma_enabled: bool,         // DMA 使能标志
}
```

### 3.2 环形缓冲区实现

```rust
pub struct AdcReader {
    config: AdcConfig,
    buffer: Vec<Vec<i16>>,  // buffer[channel][sample]
    buffer_pos: usize,       // 当前读取位置
}
```

- **缓冲区大小**: 固定 4096 样本/通道
- **组织方式**: 二维向量，第一维是通道索引，第二维是时间序列
- **环绕策略**: 使用模运算实现环形访问 `(buffer_pos + i) % buf_len`

### 3.3 关键流程

#### 3.3.1 数据读取流程
```rust
pub fn read_samples(&mut self, num_samples: usize) -> Result<Vec<Vec<f64>>> {
    // 1. 验证参数
    // 2. 遍历每个通道
    // 3. 从环形缓冲区读取原始值
    // 4. 调用 to_femtotesla() 转换为物理单位
    // 5. 更新 buffer_pos
}
```

#### 3.3.2 缓冲区加载流程
```rust
pub fn load_buffer(&mut self, channel_idx: usize, data: &[i16]) -> Result<()> {
    // 1. 验证通道索引
    // 2. 逐样本写入缓冲区（超出部分截断）
    // 3. 实际硬件中由 DMA 中断直接写入内存
}
```

#### 3.3.3 校准信号生成
```rust
pub fn fill_with_calibration_signal(&mut self, frequency_hz: f64) {
    // 生成 90% 满幅值的正弦波
    // value = 0.9 * max_raw * sin(2π * f * t)
}
```

### 3.4 安全与边界处理

- **分辨率限制**: `max_raw_value()` 限制最大 15bit，防止 i16 溢出
- **空采样检查**: `read_samples(0)` 返回错误
- **通道越界**: `load_buffer()` 检查 channel_idx 范围
- **无通道配置**: 检测 `channels.len() == 0` 情况

---

## 4. 关键代码路径与文件引用

### 4.1 模块内部路径

| 功能 | 代码行 | 说明 |
|------|--------|------|
| 衰减定义 | 16-38 | `Attenuation` 枚举及电压范围 |
| 通道配置 | 41-55 | `AdcChannel` 结构体 |
| 系统配置 | 58-99 | `AdcConfig` 及默认配置 |
| 读取器初始化 | 115-128 | `AdcReader::new()` |
| 采样读取 | 135-164 | `read_samples()` 主流程 |
| 单位转换 | 166-175 | `to_femtotesla()` 转换公式 |
| 缓冲区加载 | 177-198 | `load_buffer()` 数据输入 |
| 校准信号 | 210-246 | `fill_with_calibration_signal()` |
| 单元测试 | 249-313 | 5 个测试用例 |

### 4.2 外部依赖引用

```rust
// 来自 ruv_neural_core
use ruv_neural_core::sensor::SensorType;  // sensor.rs
use ruv_neural_core::{Result, RuvNeuralError};  // error.rs

// 序列化支持
use serde::{Deserialize, Serialize};
```

### 4.3 测试覆盖

| 测试函数 | 测试内容 |
|----------|----------|
| `test_to_femtotesla_known_value` | 验证单位转换公式正确性 |
| `test_read_samples_length` | 验证采样数量正确性 |
| `test_load_buffer_and_read` | 验证缓冲区加载和读取流程 |
| `test_read_zero_samples_error` | 验证零采样错误处理 |
| `test_attenuation_max_voltage` | 验证衰减电压范围 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（输入）

| 依赖 | 来源 | 用途 |
|------|------|------|
| `SensorType` | `ruv_neural_core::sensor` | 传感器类型识别 |
| `RuvNeuralError` | `ruv_neural_core::error` | 错误类型统一 |
| `serde` | 外部 crate | 配置序列化/反序列化 |

### 5.2 下游消费者（输出）

| 消费者 | 消费方式 | 数据类型 |
|--------|----------|----------|
| `preprocessing.rs` | 调用 `read_samples()` | `Vec<Vec<f64>>` (femtotesla) |
| `protocol.rs` | 通过上层协调 | `NeuralDataPacket` |
| `aggregator.rs` | 多节点数据聚合 | `MultiChannelTimeSeries` |

### 5.3 硬件交互

```
实际 ESP32 部署:
┌─────────────┐     DMA      ┌─────────────┐
│  ADC 外设   │ ───────────> │  环形缓冲区  │
│  (硬件)     │   中断写入   │  (内存)      │
└─────────────┘              └─────────────┘
                                    │
                                    ▼
                              ┌─────────────┐
                              │ AdcReader   │
                              │ (本模块)    │
                              └─────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 缓冲区溢出 | 中 | `load_buffer()` 仅截断不报错，可能丢失数据 |
| 非线程安全 | 中 | `AdcReader` 无 Sync/Send 边界，DMA 并发需外部同步 |
| 浮点精度 | 低 | `to_femtotesla()` 使用 f64，但 ADC 值仅 12-16bit |
| 硬编码缓冲区大小 | 低 | 4096 样本固定，内存受限系统可能过大 |

### 6.2 边界限制

- **最大通道数**: 受 ESP32 硬件限制，实际最多 8 个 ADC 通道
- **分辨率支持**: 仅测试 12bit，16bit 模式需硬件支持
- **采样率**: 依赖 ESP32 ADC 最大采样率（约 100kSPS 理论值）
- **DMA 集成**: 当前为模拟实现，实际 ESP32 DMA 需 HAL 层适配

### 6.3 改进建议

#### 6.3.1 短期改进
1. **添加缓冲区溢出警告**: `load_buffer()` 返回实际写入样本数
2. **可配置缓冲区大小**: `AdcConfig` 添加 `buffer_size` 字段
3. **DMA 回调接口**: 定义 DMA 完成回调 trait，便于 HAL 集成

#### 6.3.2 中期改进
1. **异步支持**: 添加 `async fn read_samples()` 支持 embassy-rs
2. **硬件抽象**: 定义 `AdcHal` trait，隔离具体 ESP32 HAL 实现
3. **实时统计**: 添加采样率监控、丢包计数等诊断信息

#### 6.3.3 长期改进
1. **零拷贝设计**: DMA 直接写入应用缓冲区，避免内存拷贝
2. **批处理优化**: 支持 SIMD 批量单位转换（ESP32-S3 支持）
3. **自适应增益**: 根据输入信号动态调整衰减配置

### 6.4 与 Python 原版的差异

| 方面 | Rust 实现 | Python 原版 |
|------|-----------|-------------|
| 缓冲区 | 固定大小环形缓冲区 | 动态列表 |
| 单位转换 | 实时计算 | 可能预计算查找表 |
| 硬件集成 | 预留 DMA 接口 | 依赖外部库 |
| 内存安全 | 编译期保证 | 运行时检查 |
| 性能 | 零分配读取路径 | 可能有 GC 停顿 |

---

## 附录：代码统计

- **总行数**: 313 行
- **代码行**: ~220 行
- **文档/注释**: ~60 行
- **测试代码**: ~65 行
- **测试覆盖率**: 5 个测试用例，覆盖主要功能路径
