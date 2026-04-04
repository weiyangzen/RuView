# csi_receiver.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`csi_receiver.rs` 是 WiFi-DensePose MAT 系统的**数据输入层核心模块**，负责从多种物理数据源接收和解析 WiFi CSI (Channel State Information) 数据包。该模块作为硬件抽象层与上层业务逻辑之间的桥梁，将原始的硬件数据转换为统一的内部表示格式。

### 1.2 核心职责
- **多源数据接收**: 支持 UDP 网络流、串口设备、PCAP 文件回放三种主要输入源
- **协议格式解析**: 支持 8 种 CSI 数据格式（ESP32、Intel 5300、Atheros、Nexmon、PicoScenes、JSON、Raw Binary）
- **数据标准化**: 将不同硬件格式的 CSI 数据统一转换为 `CsiPacket` 结构
- **实时流处理**: 提供异步数据接收和带时序控制的回放功能
- **统计监控**: 跟踪接收成功率、解析错误率等关键指标

### 1.3 应用场景
1. **灾难搜救现场**: 通过 UDP 接收部署在废墟中的 ESP32 传感器阵列数据
2. **实验室分析**: 通过 PCAP 文件回放历史数据进行算法验证
3. **移动设备接入**: 通过串口连接便携式 CSI 采集设备

---

## 2. 功能点目的

### 2.1 接收器类型对比

| 接收器类型 | 适用场景 | 传输方式 | 特点 |
|-----------|---------|---------|------|
| `UdpCsiReceiver` | 分布式传感器网络 | 网络 UDP | 支持组播、异步接收、高吞吐 |
| `SerialCsiReceiver` | 直连嵌入式设备 | 串口通信 | 支持 ESP32、低延迟、需物理连接 |
| `PcapCsiReader` | 离线数据分析 | 文件读取 | 支持时序回放、循环播放、速度控制 |

### 2.2 支持的 CSI 格式

| 格式 | 硬件平台 | 数据特征 | 解析复杂度 |
|------|---------|---------|-----------|
| `Esp32Csi` | ESP32 + ESP-CSI 固件 | CSV 文本，MAC+RSSI+Channel+Data | 低 |
| `Intel5300Bfee` | Intel 5300 NIC | 二进制 BFEE 结构，30 子载波 | 中 |
| `AtherosCsi` | Atheros 网卡 | 变长二进制，56-234 子载波 | 中 |
| `NexmonCsi` | Broadcom 芯片 | UDP 封装，chanspec 编码 | 中 |
| `PicoScenes` | PicoScenes 平台 | 复杂分段结构（未实现） | 高 |
| `JsonCsi` | 通用/调试 | JSON 格式，自描述 | 低 |
| `RawBinary` | 未知/原始 | 透传原始数据 | 极低 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
// 接收器配置（统一入口）
pub struct ReceiverConfig {
    pub source: CsiSource,           // 数据源类型枚举
    pub format: CsiPacketFormat,     // 期望的数据格式
    pub buffer_size: usize,          // 接收缓冲区大小（默认 64KB）
    pub queue_size: usize,           // 最大队列深度（默认 1000）
    pub timeout_ms: u64,             // 接收超时（默认 5s）
}

// CSI 数据源枚举
pub enum CsiSource {
    Udp(UdpSourceConfig),         // 网络源：bind_address, port, multicast_group
    Serial(SerialSourceConfig),   // 串口源：port, baud_rate, data_bits, stop_bits, parity
    Pcap(PcapSourceConfig),       // 文件源：file_path, playback_speed, loop_playback
}

// 解析后的 CSI 数据包
pub struct CsiPacket {
    pub timestamp: DateTime<Utc>,      // 时间戳
    pub source_id: String,             // 源标识（MAC 或设备ID）
    pub amplitudes: Vec<f64>,          // 各子载波幅度值
    pub phases: Vec<f64>,              // 各子载波相位值
    pub rssi: i8,                      // 接收信号强度指示
    pub noise_floor: i8,               // 噪声基底
    pub metadata: CsiPacketMetadata,   // 元数据（见下文）
    pub raw_data: Option<Vec<u8>>,     // 保留的原始数据
}

// 数据包元数据
pub struct CsiPacketMetadata {
    pub tx_mac: [u8; 6],           // 发送端 MAC
    pub rx_mac: [u8; 6],           // 接收端 MAC
    pub channel: u8,               // WiFi 信道
    pub bandwidth: Bandwidth,      // 带宽（HT20/HT40/VHT80/VHT160）
    pub ntx: u8,                   // 发送天线数
    pub nrx: u8,                   // 接收天线数
    pub sequence_num: u16,         // 序列号
    pub frame_control: u16,        // 帧控制字段
    pub rate: u8,                  // 速率/MCS 索引
    pub secondary_channel: i8,     // 次信道偏移
    pub format: CsiPacketFormat,   // 实际解析格式
}
```

### 3.2 关键流程

#### 3.2.1 UDP 接收流程
```rust
pub async fn new(config: ReceiverConfig) -> Result<Self, AdapterError> {
    // 1. 提取 UDP 配置
    // 2. 绑定 UDP Socket
    // 3. 如指定组播地址，加入组播组
    // 4. 初始化解析器和统计
}

pub async fn receive(&mut self) -> Result<Option<CsiPacket>, AdapterError> {
    // 1. 设置接收超时
    // 2. 异步接收数据到缓冲区
    // 3. 调用 CsiParser 解析
    // 4. 更新统计信息
    // 5. 返回解析结果或 None（超时）
}
```

#### 3.2.2 串口接收流程
```rust
pub fn new(config: ReceiverConfig) -> Result<Self, AdapterError> {
    // 1. 验证串口设备存在（Unix 系统）
    // 2. 初始化循环缓冲区 VecDeque
    // 3. 配置格式特定的解析器
}

pub fn feed_data(&mut self, data: &[u8]) {
    // 由外部读取线程调用，填充缓冲区
}

pub fn receive(&mut self) -> Result<Option<CsiPacket>, AdapterError> {
    // 1. 从缓冲区提取完整数据包
    // 2. 根据格式选择提取策略：
    //    - ESP32: 换行分隔
    //    - JSON: 括号匹配
    //    - 其他: 换行分隔
    // 3. 解析并返回
}
```

#### 3.2.3 PCAP 回放流程
```rust
pub fn load(&mut self) -> Result<usize, AdapterError> {
    // 1. 读取 PCAP 全局头（24字节）
    // 2. 根据 magic 判断字节序（0xA1B2C3D4 = LE, 0xD4C3B2A1 = BE）
    // 3. 循环读取数据包头（16字节）+ 数据
    // 4. 存储到内存向量
}

pub async fn read_next(&mut self) -> Result<Option<CsiPacket>, AdapterError> {
    // 1. 检查是否循环播放
    // 2. 计算时序延迟（根据 playback_speed）
    // 3. 异步等待以保持原始时间间隔
    // 4. 解析并返回数据包
}
```

### 3.3 格式解析实现细节

#### 3.3.1 ESP32 CSI 格式解析
```
输入格式: "CSI_DATA,<MAC>,<RSSI>,<CHANNEL>,<LEN>,<DATA...>"
示例: "CSI_DATA,AA:BB:CC:DD:EE:FF,-45,6,128,1.0,0.5,2.0,0.6..."

解析逻辑:
1. 按逗号分割 CSV
2. 提取 MAC 地址（6字节十六进制）
3. 解析 RSSI、信道号、数据长度
4. 剩余部分交替解析为幅度/相位对
```

#### 3.3.2 Intel 5300 BFEE 格式
```
数据结构（字节偏移）:
[0:3]   timestamp_low    - 时间戳低32位
[4:5]   bfee_count       - BFEE 计数
[8]     nrx              - 接收天线数
[9]     ntx              - 发送天线数
[10:12] rssi_a/b/c       - 各天线 RSSI
[13]    noise            - 噪声值
[18:19] rate             - 传输速率
[20:]   csi_data         - CSI 矩阵数据（30子载波 × 2字节 I/Q）

计算:
- 幅度 = sqrt(real² + imag²)
- 相位 = atan2(imag, real)
```

#### 3.3.3 Nexmon CSI 格式
```
头部结构:
[0:1]   magic            - 魔术字
[2]     rssi             - 信号强度
[3:4]   frame_control    - 帧控制
[5:10]  src_mac          - 源 MAC
[11:12] sequence         - 序列号
[13:14] core_revid      - 核心版本
[15:16] chanspec        - 信道规格（编码带宽和信道）
[17:18] chip            - 芯片标识

带宽解码:
(chanspec >> 8) & 0x7:
  0 -> HT20, 1 -> HT40, 2 -> VHT80
```

### 3.4 自动格式检测
```rust
fn detect_format(&self, data: &[u8]) -> CsiPacketFormat {
    // 1. JSON 检测: 首字节 == '{'
    if data.first() == Some(&b'{') { return JsonCsi; }
    
    // 2. ESP32 检测: 以 "CSI_DATA," 开头
    if data.starts_with(b"CSI_DATA,") { return Esp32Csi; }
    
    // 3. Intel 5300 检测: 魔术字 0xBB00
    if data.len() >= 4 && data[0] == 0xBB && data[1] == 0x00 { 
        return Intel5300Bfee; 
    }
    
    // 4. PicoScenes 检测: "PSCS" 头
    if data.len() >= 8 && data[0..4] == [0x50, 0x53, 0x43, 0x53] { 
        return PicoScenes; 
    }
    
    // 默认: 原始二进制
    RawBinary
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
csi_receiver.rs
├── 依赖:
│   ├── super::AdapterError (mod.rs)
│   ├── super::hardware_adapter::{Bandwidth, CsiMetadata, ...}
│   ├── chrono::{DateTime, Utc}
│   ├── tokio::net::UdpSocket (UDP 接收器)
│   └── std::io::{BufReader, Read} (PCAP 读取)
├── 被依赖:
│   ├── mod.rs (pub mod csi_receiver)
│   └── hardware_adapter.rs (CsiReadings 转换)
└── 测试: 内联 #[cfg(test)] 模块
```

### 4.2 关键代码路径

| 功能 | 路径 | 行号范围 |
|-----|------|---------|
| UDP 接收器实现 | `UdpCsiReceiver` impl | 257-345 |
| 串口接收器实现 | `SerialCsiReceiver` impl | 347-495 |
| PCAP 读取器实现 | `PcapCsiReader` impl | 497-770 |
| 格式解析器 | `CsiParser` impl | 783-1196 |
| ESP32 解析 | `parse_esp32` | 841-912 |
| Intel 5300 解析 | `parse_intel_5300` | 914-978 |
| Atheros 解析 | `parse_atheros` | 980-1037 |
| Nexmon 解析 | `parse_nexmon` | 1039-1102 |
| JSON 解析 | `parse_json` | 1119-1177 |
| 格式自动检测 | `detect_format` | 814-839 |
| 统计结构 | `ReceiverStats` | 1198-1227 |
| 类型转换 | `From<CsiPacket> for CsiReadings` | 1229-1281 |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本约束 |
|-------|------|---------|
| `tokio` | 异步运行时（UdpSocket、time） | ^1.0 |
| `chrono` | 时间戳处理 | ^0.4 |
| `serde_json` | JSON 格式解析 | ^1.0 |
| `tracing` | 日志记录 | ^0.1 |

### 5.2 内部模块交互

```rust
// 从 hardware_adapter 导入的类型
use super::hardware_adapter::{
    Bandwidth,        // 带宽枚举（HT20/HT40/VHT80/VHT160）
    CsiMetadata,      // CSI 元数据
    CsiReadings,      // 标准化 CSI 读数
    DeviceType,       // 设备类型枚举
    FrameControlType, // 帧控制类型
    SensorCsiReading, // 单传感器读数
};

// 向 hardware_adapter 提供的转换
impl From<CsiPacket> for CsiReadings {
    // 将解析后的包转换为硬件适配器使用的格式
}
```

### 5.3 硬件接口

| 硬件类型 | 接口方式 | 协议/驱动 |
|---------|---------|----------|
| ESP32 | 串口 / UDP | ESP-CSI 固件输出 CSV |
| Intel 5300 | 网络接口 | Linux CSI Tool + netlink |
| Atheros | debugfs | ath9k/ath10k/ath11k CSI 补丁 |
| Nexmon | UDP | Broadcom 固件补丁 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 实现未完成项
| 功能 | 状态 | 影响 |
|-----|------|------|
| ESP32 硬件读取 | 占位实现 | 无法从真实串口读取数据 |
| Intel 5300 读取 | 占位实现 | 无法使用 Linux CSI Tool |
| Atheros 读取 | 占位实现 | 无法从 debugfs 读取 |
| UDP 接收器读取 | 占位实现 | 仅配置，无实际解析 |
| PCAP 读取器解析 | 占位实现 | 仅加载文件头 |
| PicoScenes 解析 | 返回错误 | 不支持该格式 |

#### 6.1.2 潜在问题
1. **缓冲区溢出**: 串口接收器使用无界 VecDeque，长时间运行可能耗尽内存
2. **时序精度**: PCAP 回放使用 tokio::sleep，精度约毫秒级，不适合高精度时序要求
3. **字节序处理**: PCAP 大端序支持仅在全局头级别，数据包内容未处理
4. **并发安全**: SerialCsiReceiver 的 `feed_data` 和 `receive` 需要外部同步

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|-----|------|------|
| 空数据 | 返回解析错误 | 所有解析器检查最小长度 |
| 格式检测失败 | 回退到 RawBinary | 保留原始数据不解析 |
| 超时 | 返回 Ok(None) | 不视为错误 |
| 缓冲区满 | 静默丢弃（当前） | 应实现背压机制 |
| 无效信道号 | 使用默认值 | 部分解析器硬编码信道 6 |

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）
1. **实现 ESP32 串口读取**: 集成 `serialport` crate，实现真实的串口数据读取
2. **添加背压机制**: 当队列满时暂停接收或丢弃旧数据
3. **完善错误处理**: 区分可恢复错误和致命错误，实现指数退避重连

#### 6.3.2 中期改进
1. **Intel 5300 支持**: 实现 netlink connector 接口，读取内核 CSI 数据
2. **Atheros 支持**: 实现 debugfs 文件监控，读取 CSI 缓冲区
3. **PicoScenes 解析**: 实现完整的分段解析器
4. **性能优化**: 使用零拷贝技术减少内存分配

#### 6.3.3 长期改进
1. **插件化架构**: 支持动态加载新的格式解析器
2. **流式处理**: 集成 Apache Arrow 或类似框架进行列式处理
3. **硬件抽象**: 统一不同硬件的校准和补偿逻辑

### 6.4 测试覆盖

当前测试覆盖:
- ✅ 配置构造测试
- ✅ 格式自动检测测试
- ✅ JSON/ESP32 解析测试
- ✅ 统计计算测试
- ✅ 类型转换测试
- ✅ 串口缓冲区测试

缺失测试:
- ❌ UDP 实际收发测试（需要网络环境）
- ❌ PCAP 文件加载测试（需要测试文件）
- ❌ 大端序 PCAP 测试
- ❌ 并发压力测试
- ❌ 内存使用测试

---

## 7. 附录

### 7.1 配置示例

```rust
// UDP 接收器配置
let udp_config = ReceiverConfig::udp("0.0.0.0", 5500);

// 串口接收器配置（ESP32）
let serial_config = ReceiverConfig::serial("/dev/ttyUSB0", 921600);

// PCAP 文件配置
let pcap_config = ReceiverConfig::pcap("/data/capture.pcap");
```

### 7.2 性能指标（理论值）

| 指标 | UDP | Serial | PCAP |
|-----|-----|--------|------|
| 最大吞吐 | ~1Gbps | ~1Mbps (921600 baud) | 磁盘 IO 限制 |
| 延迟 | <1ms | ~10ms | 模拟原始时序 |
| CPU 占用 | 低（异步） | 中（轮询） | 低（预加载） |
| 内存占用 | 64KB buffer | 64KB buffer | 文件大小 |
