# WiFi-DensePose MAT Integration Layer 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/integration`  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  
**代码版本**: 基于仓库当前 HEAD

---

## 1. 场景与职责

### 1.1 架构定位

Integration Layer 是 WiFi-DensePose MAT (Mass Casualty Assessment Tool) 的**防腐层 (Anti-Corruption Layer)**，位于核心领域层与外部上游 crate 之间。其核心职责是：

- **类型转换**: 将上游 crate (`wifi-densepose-signal`, `wifi-densepose-nn`, `wifi-densepose-hardware`) 的类型转换为 MAT 领域类型
- **硬件抽象**: 统一多种 WiFi CSI 硬件平台的数据接入 (ESP32, Intel 5300, Atheros, Nexmon)
- **数据接收**: 支持多源 CSI 数据接收 (UDP 网络流、串口、PCAP 文件)
- **信号适配**: 将原始 CSI 数据转换为生命体征检测可用的特征

### 1.2 业务场景

```
灾难救援场景数据流:
┌─────────────┐    ┌─────────────┐    ┌─────────────────┐    ┌──────────────┐
│ CSI Hardware │ -> │ Integration │ -> │ Detection Layer │ -> │ Alert System │
│ (ESP32/etc) │    │   Layer     │    │ (Breathing/     │    │ (Triage/     │
└─────────────┘    └─────────────┘    │  Heartbeat)     │    │  Dispatch)   │
                                      └─────────────────┘    └──────────────┘
```

该层直接服务于地震、建筑倒塌、雪崩等灾难场景下的幸存者检测与定位。

---

## 2. 功能点目的

### 2.1 模块功能矩阵

| 模块文件 | 核心功能 | 设计目的 |
|---------|---------|---------|
| `mod.rs` | 模块组织、配置聚合、错误定义 | 提供统一的 Integration 层入口和配置管理 |
| `hardware_adapter.rs` | 硬件抽象与设备管理 | 支持多平台 CSI 硬件的统一接入和管理 |
| `csi_receiver.rs` | CSI 数据接收与解析 | 处理 UDP/串口/PCAP 三种数据源，支持 7 种数据格式 |
| `signal_adapter.rs` | 信号处理适配 | 将 CSI 数据转换为生命体征特征 (FFT 分析) |
| `neural_adapter.rs` | 神经网络推理适配 | 连接 `wifi-densepose-nn` crate，提供呼吸/心跳分类 |

### 2.2 功能点详细说明

#### 2.2.1 硬件适配 (HardwareAdapter)

**目的**: 解决不同 CSI 硬件平台的数据格式和通信协议差异。

**支持的硬件平台**:
- **ESP32**: 通过串口通信，使用 ESP-CSI 固件，CSV 格式数据
- **Intel 5300 NIC**: Linux CSI Tool，通过 netlink connector 接收 BFEE 格式
- **Atheros NICs**: ath9k/ath10k/ath11k 驱动，通过 debugfs 读取 CSI 缓冲区
- **Nexmon**: Broadcom 芯片 CSI 固件，UDP 数据包
- **PCAP 文件**: 离线数据回放用于测试和算法验证

#### 2.2.2 CSI 接收器 (CsiReceiver)

**目的**: 提供灵活的数据接入能力，支持实时流和离线分析。

**三种接收模式**:
1. **UdpCsiReceiver**: 异步 UDP 套接字，支持单播/组播
2. **SerialCsiReceiver**: 串口接收，用于 ESP32 等嵌入式设备
3. **PcapCsiReader**: PCAP 文件读取，支持速率控制和循环播放

#### 2.2.3 信号适配 (SignalAdapter)

**目的**: 从原始 CSI 数据中提取生命体征相关的频域特征。

**核心算法**:
- FFT 频谱分析 (使用 `rustfft`)
- 汉宁窗 (Hanning window) 加窗处理
- 呼吸频段 (0.1-0.5 Hz) 和心跳频段 (0.8-2.0 Hz) 特征提取
- 信号质量评估 (基于 SNR 估计)

#### 2.2.4 神经网络适配 (NeuralAdapter)

**目的**: 提供 ML 增强的生命体征检测能力，作为传统信号处理的补充。

**当前实现状态**:
- 框架已搭建，支持 ONNX 模型加载 (预留接口)
- 当前使用基于规则的分类作为 fallback
- 呼吸分类：基于频率、功率比、频段能量比
- 心跳分类：基于信号强度分级 (Strong/Moderate/Weak/VeryWeak)

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 硬件配置层次结构

```rust
// 文件: hardware_adapter.rs (lines 31-45)
pub struct HardwareConfig {
    pub device_type: DeviceType,           // 设备类型选择
    pub device_settings: DeviceSettings,   // 设备特定设置
    pub buffer_size: usize,                // CSI 数据缓冲区大小
    pub raw_mode: bool,                    // 原始模式（最小处理）
    pub sample_rate_override: u32,         // 采样率覆盖
    pub channel_config: ChannelConfig,     // 信道配置
}

pub enum DeviceType {
    Esp32,
    Intel5300,
    Atheros(AtherosDriver),  // Ath9k/Ath10k/Ath11k
    UdpReceiver,
    PcapFile,
    Simulated,
}

pub enum DeviceSettings {
    Serial(SerialSettings),
    NetworkInterface(NetworkInterfaceSettings),
    Udp(UdpSettings),
    Pcap(PcapSettings),
    Simulated,
}
```

#### 3.1.2 CSI 数据包结构

```rust
// 文件: csi_receiver.rs (lines 191-210)
pub struct CsiPacket {
    pub timestamp: DateTime<Utc>,      // 数据包时间戳
    pub source_id: String,              // 源标识符
    pub amplitudes: Vec<f64>,           // 子载波幅度值
    pub phases: Vec<f64>,               // 子载波相位值
    pub rssi: i8,                       // RSSI 值
    pub noise_floor: i8,                // 噪声底
    pub metadata: CsiPacketMetadata,    // 元数据
    pub raw_data: Option<Vec<u8>>,      // 原始数据（可选保留）
}

pub struct CsiPacketMetadata {
    pub tx_mac: [u8; 6],               // 发送端 MAC
    pub rx_mac: [u8; 6],               // 接收端 MAC
    pub channel: u8,                    // WiFi 信道
    pub bandwidth: Bandwidth,           // 带宽 (HT20/HT40/VHT80/VHT160)
    pub ntx: u8,                        // 发射天线数
    pub nrx: u8,                        // 接收天线数
    pub sequence_num: u16,              // 序列号
    pub frame_control: u16,             // 帧控制字段
    pub rate: u8,                       // 速率/MCS 索引
    pub secondary_channel: i8,          // 次要信道偏移
    pub format: CsiPacketFormat,        // 数据包格式
}
```

#### 3.1.3 生命体征特征结构

```rust
// 文件: signal_adapter.rs (lines 7-18)
pub struct VitalFeatures {
    pub breathing_features: Vec<f64>,   // 呼吸频率特征 [peak_freq, power_ratio, band_ratio]
    pub heartbeat_features: Vec<f64>,   // 心跳频率特征 [peak_freq, power_ratio, band_ratio]
    pub movement_features: Vec<f64>,    // 运动特征 [variance, max_change, zcr]
    pub signal_quality: f64,            // 整体信号质量 0.0-1.0
}
```

### 3.2 关键流程

#### 3.2.1 CSI 数据接收与解析流程

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Data Source   │     │  Format Detect  │     │    Parser       │
│ (UDP/Serial/    │ --> │  (Auto/Manual)  │ --> │ (Device-specific)│
│  PCAP)          │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                          │
                              ┌───────────────────────────┘
                              v
                    ┌─────────────────┐
                    │   CsiPacket     │
                    │ (Unified Format)│
                    └─────────────────┘
                              │
                              v
                    ┌─────────────────┐
                    │  CsiReadings    │ --> Detection Pipeline
                    │ (Domain Type)   │
                    └─────────────────┘
```

**代码路径**: `csi_receiver.rs:795-812` (parse 方法)

#### 3.2.2 硬件初始化流程

```rust
// 文件: hardware_adapter.rs (lines 446-465)
pub async fn initialize(&mut self) -> Result<(), AdapterError> {
    match &self.config.device_type {
        DeviceType::Esp32 => self.initialize_esp32().await?,
        DeviceType::Intel5300 => self.initialize_intel_5300().await?,
        DeviceType::Atheros(driver) => self.initialize_atheros(*driver).await?,
        DeviceType::UdpReceiver => self.initialize_udp().await?,
        DeviceType::PcapFile => self.initialize_pcap().await?,
        DeviceType::Simulated => self.initialize_simulated().await?,
    }
    // Create CSI broadcast channel
    let (tx, _) = broadcast::channel(self.config.buffer_size);
    self.csi_broadcaster = Some(tx);
    self.initialized = true;
    Ok(())
}
```

**关键实现细节**:
- ESP32: 验证串口设备存在性 (`/dev/ttyUSB*`)
- Intel 5300: 检查 `iwlwifi` 内核模块和 `/proc/net/connector`
- Atheros: 检查 debugfs CSI 路径 (`/sys/kernel/debug/ieee80211/phy0/ath*/csi`)

#### 3.2.3 信号特征提取流程

```rust
// 文件: signal_adapter.rs (lines 45-82)
pub fn extract_vital_features(&self, csi_data: &CsiDataBuffer) -> Result<VitalFeatures, AdapterError> {
    // 1. 检查数据充足性
    if csi_data.amplitudes.len() < self.window_size {
        return Err(AdapterError::Signal("Insufficient data".into()));
    }

    // 2. 提取呼吸频段特征 (0.1-0.5 Hz)
    let breathing_features = self.extract_frequency_band(&csi_data.amplitudes, 0.1, 0.5)?;

    // 3. 提取心跳频段特征 (0.8-2.0 Hz)
    let heartbeat_features = self.extract_frequency_band(&csi_data.phases, 0.8, 2.0)?;

    // 4. 提取运动特征
    let movement_features = self.extract_movement_features(&csi_data.amplitudes)?;

    // 5. 计算信号质量
    let signal_quality = self.calculate_signal_quality(&csi_data.amplitudes);

    Ok(VitalFeatures { breathing_features, heartbeat_features, movement_features, signal_quality })
}
```

#### 3.2.4 FFT 频谱分析实现

```rust
// 文件: signal_adapter.rs (lines 117-185)
fn extract_frequency_band(&self, signal: &[f64], low_freq: f64, high_freq: f64) -> Result<Vec<f64>, AdapterError> {
    use rustfft::{FftPlanner, num_complex::Complex};

    let n = signal.len().min(self.window_size);
    let fft_size = n.next_power_of_two();
    let mut planner = FftPlanner::new();
    let fft = planner.plan_fft_forward(fft_size);

    // 汉宁窗加窗
    let mut buffer: Vec<Complex<f64>> = signal.iter().take(n).enumerate()
        .map(|(i, &x)| {
            let window = 0.5 * (1.0 - (2.0 * std::f64::consts::PI * i as f64 / n as f64).cos());
            Complex::new(x * window, 0.0)
        }).collect();
    buffer.resize(fft_size, Complex::new(0.0, 0.0));

    fft.process(&mut buffer);

    // 提取目标频段特征
    let freq_resolution = self.sample_rate / fft_size as f64;
    let low_bin = (low_freq / freq_resolution).ceil() as usize;
    let high_bin = (high_freq / freq_resolution).floor() as usize;

    // 计算峰值频率、功率比、频段能量比
    // ... (lines 155-183)
}
```

### 3.3 支持的 CSI 数据格式

| 格式 | 标识 | 适用硬件 | 解析位置 |
|-----|------|---------|---------|
| ESP32 CSI | CSV (`CSI_DATA,...`) | ESP32 + ESP-CSI 固件 | `parse_esp32()` (line 842) |
| Intel 5300 BFEE | Binary (magic: 0xBB00) | Intel 5300 + Linux CSI Tool | `parse_intel_5300()` (line 915) |
| Atheros CSI | Binary | Atheros NIC + 补丁驱动 | `parse_atheros()` (line 981) |
| Nexmon CSI | Binary (magic: "PSCS") | Broadcom + Nexmon 固件 | `parse_nexmon()` (line 1040) |
| PicoScenes | Binary | PicoScenes 平台 | `parse_picoscenes()` (line 1105) - 未实现 |
| JSON CSI | JSON | 通用/自定义 | `parse_json()` (line 1120) |
| Raw Binary | Binary | 未知/原始数据 | `parse_raw_binary()` (line 1180) |

### 3.4 错误处理机制

```rust
// 文件: mod.rs (lines 149-179)
#[derive(Debug, thiserror::Error)]
pub enum AdapterError {
    #[error("Signal adapter error: {0}")]
    Signal(String),
    #[error("Neural adapter error: {0}")]
    Neural(String),
    #[error("Hardware adapter error: {0}")]
    Hardware(String),
    #[error("Configuration error: {0}")]
    Config(String),
    #[error("Data format error: {0}")]
    DataFormat(String),
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
    #[error("Timeout error: {0}")]
    Timeout(String),
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 代码行数 | 核心职责 |
|---------|---------|---------|
| `src/integration/mod.rs` | 235 | 模块组织、公共导出、配置/错误定义 |
| `src/integration/hardware_adapter.rs` | 1360 | 硬件抽象、设备管理、CSI 流 |
| `src/integration/csi_receiver.rs` | 1401 | 数据接收、协议解析、格式转换 |
| `src/integration/signal_adapter.rs` | 337 | 信号处理、特征提取、FFT 分析 |
| `src/integration/neural_adapter.rs` | 293 | NN 推理适配、分类器接口 |

### 4.2 关键函数索引

#### HardwareAdapter

| 函数 | 位置 | 功能 |
|-----|------|------|
| `new()` / `with_config()` | line 418-438 | 创建适配器实例 |
| `initialize()` | line 446-465 | 异步初始化硬件 |
| `start_csi_stream()` | line 636-665 | 启动 CSI 数据流 |
| `stop_csi_stream()` | line 668-677 | 停止数据流 |
| `discover_sensors()` | line 859-871 | 发现可用传感器 |
| `health_check()` | line 1028-1057 | 硬件健康检查 |
| `set_channel()` | line 1071-1091 | 配置 WiFi 信道 |

#### CsiReceiver

| 函数 | 位置 | 功能 |
|-----|------|------|
| `UdpCsiReceiver::new()` | line 268-301 | 创建 UDP 接收器 |
| `UdpCsiReceiver::receive()` | line 304-334 | 异步接收数据包 |
| `CsiParser::parse()` | line 795-812 | 解析 CSI 数据 |
| `CsiParser::detect_format()` | line 815-839 | 自动检测格式 |
| `PcapCsiReader::load()` | line 545-589 | 加载 PCAP 文件 |

#### SignalAdapter

| 函数 | 位置 | 功能 |
|-----|------|------|
| `extract_vital_features()` | line 46-82 | 提取生命体征特征 |
| `extract_frequency_band()` | line 117-185 | FFT 频谱分析 |
| `extract_movement_features()` | line 187-212 | 运动时域特征 |
| `calculate_signal_quality()` | line 214-234 | 信号质量评估 |

### 4.3 类型转换路径

```
CsiPacket (csi_receiver.rs)
    |
    | impl From<CsiPacket> for CsiReadings (line 1230-1281)
    v
CsiReadings (hardware_adapter.rs)
    |
    | 通过 broadcast channel 分发
    v
DetectionPipeline::add_data() (detection/pipeline.rs:269-281)
    |
    v
CsiDataBuffer (detection/pipeline.rs:89-99)
    |
    | SignalAdapter::extract_vital_features()
    v
VitalFeatures (signal_adapter.rs:8-18)
    |
    | NeuralAdapter::classify_vitals()
    v
VitalsClassification (neural_adapter.rs:200-222)
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖 (同 crate)

```
integration/
    ├── domain/           # 领域类型 (Survivor, VitalSignsReading, etc.)
    ├── detection/        # 检测管道 (CsiDataBuffer, DetectionPipeline)
    └── lib.rs            # MatError, DisasterConfig
```

### 5.2 外部 crate 依赖

| Crate | 用途 | 交互方式 |
|-------|------|---------|
| `wifi-densepose-core` | 核心类型和工具 | 通过 workspace 依赖 |
| `wifi-densepose-signal` | 信号处理 | `SignalError` 转换到 `MatError` |
| `wifi-densepose-nn` | 神经网络推理 | `NeuralAdapter` 预留接口 |
| `tokio` | 异步运行时 | UdpSocket, broadcast channel, spawn |
| `rustfft` | FFT 计算 | SignalAdapter 频谱分析 |
| `chrono` | 时间戳处理 | Utc::now() 用于数据包标记 |
| `serde` | 序列化 | JSON CSI 格式解析 |

### 5.3 硬件接口

#### ESP32 (串口)
- **设备路径**: `/dev/ttyUSB*` (Linux)
- **波特率**: 通常 921600
- **数据格式**: CSV (`CSI_DATA,MAC,RSSI,CHANNEL,LEN,DATA...`)
- **初始化检查**: 验证串口设备存在性 (line 477-485)

#### Intel 5300 (netlink)
- **内核模块**: `iwlwifi`
- **接口**: `/proc/net/connector`
- **数据格式**: BFEE (Binary Feedback Extractor Format)
- **初始化检查**: 检查内核模块和 proc 文件 (line 507-527)

#### Atheros (debugfs)
- **驱动**: ath9k/ath10k/ath11k (需 CSI 补丁)
- **接口**: `/sys/kernel/debug/ieee80211/phy0/ath*/csi`
- **子载波数**: 56 (HT20) / 114 (HT40) / 234 (802.11ax)
- **初始化检查**: 检查 debugfs 路径 (line 549-566)

### 5.4 调用方分析

| 调用方 | 调用内容 | 目的 |
|-------|---------|------|
| `lib.rs` | `pub use integration::{...}` | 导出 Integration 层公共 API |
| `api/handlers.rs` (推断) | `HardwareAdapter`, `CsiReceiver` | REST API 数据接入端点 |
| `DisasterResponse::push_csi_data()` | `DetectionPipeline::add_data()` | 数据注入入口 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 实现不完整风险 (HIGH)

| 组件 | 问题 | 位置 |
|-----|------|------|
| ESP32 CSI 读取 | 仅验证串口存在，无实际解析实现 | `read_esp32_csi()` (line 742-752) |
| Intel 5300 CSI 读取 | 未实现，返回错误 | `read_intel_5300_csi()` (line 755-759) |
| Atheros CSI 读取 | 未实现，返回错误 | `read_atheros_csi()` (line 762-770) |
| UDP CSI 读取 | 未实现，返回错误 | `read_udp_csi()` (line 773-783) |
| PCAP CSI 读取 | 未实现，返回错误 | `read_pcap_csi()` (line 786-796) |
| PicoScenes 解析 | 明确标记未实现 | `parse_picoscenes()` (line 1105-1117) |
| NN 模型加载 | 仅设置标志，无实际加载 | `load_models()` (line 33-38) |

**影响**: 当前仅 `Simulated` 设备模式可正常工作，实际硬件接入需要进一步开发。

#### 6.1.2 性能风险 (MEDIUM)

- **FFT 计算**: 每次特征提取都重新创建 `FftPlanner`，可优化为复用实例
- **数据拷贝**: `CsiPacket` 到 `CsiReadings` 转换涉及多次内存分配
- **广播通道**: 使用 `broadcast::channel`，消费者 lag 时会丢弃消息

#### 6.1.3 并发风险 (MEDIUM)

- `SerialCsiReceiver` 的 `feed_data()` 和 `receive()` 需要外部同步，当前实现依赖调用者保证
- `HardwareAdapter::state` 使用 `Arc<RwLock<>>`，但部分操作非原子

### 6.2 边界条件

| 边界 | 处理 | 位置 |
|-----|------|------|
| 数据不足 | 返回 `Err(AdapterError::Signal(...))` | `signal_adapter.rs:50-54` |
| 空数据包 | 返回 `Ok(None)` | `csi_receiver.rs:327` |
| 超时 | 返回 `Ok(None)` | `csi_receiver.rs:332` |
| 格式检测失败 | 默认使用 `RawBinary` | `csi_receiver.rs:838` |
| 信道号无效 | 返回 `Err(AdapterError::Config(...))` | `hardware_adapter.rs:1076-1082` |

### 6.3 改进建议

#### 6.3.1 短期改进 (高优先级)

1. **实现 ESP32 串口读取**
   - 集成 `tokio-serial` crate
   - 实现 CSV 行解析状态机
   - 添加缓冲区管理避免数据丢失

2. **实现 UDP CSI 接收**
   - 复用 `UdpCsiReceiver` 的实现
   - 统一 `csi_receiver.rs` 和 `hardware_adapter.rs` 的 UDP 逻辑

3. **优化 FFT 性能**
   ```rust
   // 建议: 在 SignalAdapter 中缓存 FftPlanner
   pub struct SignalAdapter {
       fft_planner: FftPlanner<f64>,  // 复用规划器
       // ...
   }
   ```

#### 6.3.2 中期改进

4. **实现 Intel 5300 支持**
   - 使用 `netlink-sys` crate 接收内核数据
   - 实现 BFEE 格式解析器
   - 参考 Linux CSI Tool 用户空间代码

5. **实现 Atheros 支持**
   - 通过 `std::fs` 读取 debugfs
   - 实现 CSI 缓冲区解析
   - 处理不同驱动的格式差异

6. **完成 NN 适配器**
   - 集成 `ort` (ONNX Runtime) crate
   - 实现模型加载和推理
   - 添加特征预处理

#### 6.3.3 长期改进

7. **统一错误处理**
   - 当前 `AdapterError` 和 `MatError` 有重复定义
   - 建议统一使用 `thiserror` 的 `#[from]` 转换

8. **添加指标和监控**
   - CSI 数据包接收速率
   - 解析成功率
   - 信号质量分布
   - 硬件健康状态

9. **支持更多硬件**
   - Nordic nRF52 系列 (BLE CSI)
   - Qualcomm Atheros QCA 系列
   - Raspberry Pi + Nexmon

### 6.4 测试覆盖分析

| 模块 | 测试文件 | 覆盖情况 |
|-----|---------|---------|
| `mod.rs` | 内联测试 (line 197-235) | 配置构建测试 |
| `hardware_adapter.rs` | 内联测试 (line 1232-1360) | 模拟设备、健康检查、流 |
| `csi_receiver.rs` | 内联测试 (line 1283-1401) | 解析器、格式检测、统计 |
| `signal_adapter.rs` | 内联测试 (line 262-337) | 特征提取、信号质量 |
| `neural_adapter.rs` | 内联测试 (line 224-293) | 分类逻辑、置信度计算 |
| 集成测试 | `tests/integration_adr001.rs` | 端到端管道测试 |

**测试缺口**:
- 实际硬件交互无测试 (依赖模拟)
- 错误恢复路径测试不足
- 高并发场景测试缺失

---

## 7. 附录

### 7.1 代码统计

```
$ find src/integration -name "*.rs" -exec wc -l {} +
  235 mod.rs
 1360 hardware_adapter.rs
 1401 csi_receiver.rs
  337 signal_adapter.rs
  293 neural_adapter.rs
 3626 total
```

### 7.2 关键依赖版本

```toml
[dependencies]
tokio = { version = "1.35", features = ["rt", "sync", "time"] }
rustfft = "6.1"
chrono = { version = "0.4", features = ["serde"] }
serde = { version = "1.0", features = ["derive"], optional = true }
```

### 7.3 相关文档

- ADR-001: WiFi-Mat disaster response pipeline (参考 `tests/integration_adr001.rs`)
- ADR-012: ESP32 firmware specification (被 `read_esp32_csi()` 引用)
- PicoScenes 格式规范: https://ps.zpj.io/packet-format.html

---

*文档结束*
