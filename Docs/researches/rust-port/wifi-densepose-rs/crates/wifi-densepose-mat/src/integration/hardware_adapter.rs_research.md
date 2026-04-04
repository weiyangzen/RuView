# hardware_adapter.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`hardware_adapter.rs` 是 WiFi-DensePose MAT 系统的**硬件抽象层核心模块**，提供统一的接口来管理不同类型的 WiFi CSI 硬件设备。该模块封装了底层硬件差异，向上层提供一致的 CSI 数据流和传感器管理能力。

### 1.2 核心职责
- **硬件生命周期管理**: 初始化、配置、启动、停止 CSI 设备
- **多硬件平台支持**: ESP32、Intel 5300、Atheros、UDP 接收器、PCAP 文件、模拟设备
- **CSI 数据流管理**: 异步数据流广播、订阅机制
- **传感器管理**: 发现、注册、位置追踪、健康监控
- **信道配置**: 动态切换 WiFi 信道和带宽

### 1.3 应用场景
1. **现场搜救部署**: 管理 ESP32 传感器网络，配置信道避免干扰
2. **实验室测试**: 使用模拟设备或 PCAP 回放进行算法验证
3. **多硬件融合**: 同时使用 Intel 5300 和 Atheros 设备进行数据融合

---

## 2. 功能点目的

### 2.1 支持的硬件平台

| 设备类型 | 用途 | 连接方式 | 子载波数 | 状态 |
|---------|------|---------|---------|------|
| `Esp32` | 低成本传感器节点 | 串口 / UDP | 可变 | 部分实现 |
| `Intel5300` | 高精度实验室设备 | 网络接口 | 30 | 部分实现 |
| `Atheros` | 商用网卡 CSI | 驱动接口 | 56-234 | 部分实现 |
| `UdpReceiver` | 通用网络流 | UDP Socket | 可变 | 部分实现 |
| `PcapFile` | 离线分析 | 文件系统 | 可变 | 部分实现 |
| `Simulated` | 测试/演示 | 内存生成 | 可配置 | ✅ 完整实现 |

### 2.2 硬件能力矩阵

| 能力 | ESP32 | Intel 5300 | Atheros | UDP | PCAP | Simulated |
|-----|-------|-----------|---------|-----|------|-----------|
| 实时数据流 | ✅ | ✅ | ✅ | ✅ | ⚠️ 回放 | ✅ 模拟 |
| 信道切换 | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| 传感器发现 | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| RSSI 读取 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 健康检查 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
// 硬件配置（统一配置入口）
pub struct HardwareConfig {
    pub device_type: DeviceType,           // 设备类型枚举
    pub device_settings: DeviceSettings,   // 设备特定设置
    pub buffer_size: usize,                // CSI 缓冲区大小
    pub raw_mode: bool,                    // 原始模式（最小处理）
    pub sample_rate_override: u32,         // 采样率覆盖（0=默认）
    pub channel_config: ChannelConfig,     // 信道配置
}

// 设备类型枚举
pub enum DeviceType {
    Esp32,                           // ESP32 + ESP-CSI 固件
    Intel5300,                       // Intel 5300 NIC
    Atheros(AtherosDriver),          // Atheros 网卡（带驱动版本）
    UdpReceiver,                     // 通用 UDP 接收
    PcapFile,                        // PCAP 文件回放
    Simulated,                       // 模拟设备（测试用）
}

// Atheros 驱动变体
pub enum AtherosDriver {
    Ath9k,   // 802.11n, 56 子载波
    Ath10k,  // 802.11ac, 114 子载波
    Ath11k,  // 802.11ax, 234 子载波
}

// 设备特定设置
pub enum DeviceSettings {
    Serial(SerialSettings),              // 串口配置
    NetworkInterface(NetworkInterfaceSettings), // 网卡配置
    Udp(UdpSettings),                    // UDP 配置
    Pcap(PcapSettings),                  // PCAP 配置
    Simulated,                           // 无配置
}

// 串口配置
pub struct SerialSettings {
    pub port: String,              // 设备路径（如 /dev/ttyUSB0）
    pub baud_rate: u32,            // 波特率（ESP32 常用 921600）
    pub data_bits: u8,             // 数据位（5-8）
    pub stop_bits: u8,             // 停止位（1, 2）
    pub parity: Parity,            // 校验（None/Odd/Even）
    pub flow_control: FlowControl, // 流控（None/Hardware/Software）
    pub read_timeout_ms: u64,      // 读取超时
}

// 网络接口配置
pub struct NetworkInterfaceSettings {
    pub interface: String,         // 接口名（如 wlan0）
    pub monitor_mode: bool,        // 监控模式
    pub channel: u8,               // 当前信道
    pub bandwidth: Bandwidth,      // 带宽
    pub antenna_config: AntennaConfig, // 天线配置
}

// 信道带宽
pub enum Bandwidth {
    HT20,    // 20 MHz, 56 子载波
    HT40,    // 40 MHz, 114 子载波
    VHT80,   // 80 MHz, 242 子载波
    VHT160,  // 160 MHz, 484 子载波
}

// 信道配置
pub struct ChannelConfig {
    pub channel: u8,               // WiFi 信道（1-14, 36-165）
    pub bandwidth: Bandwidth,      // 带宽
    pub num_subcarriers: usize,    // 子载波数量
}
```

### 3.2 硬件适配器结构

```rust
pub struct HardwareAdapter {
    config: HardwareConfig,                    // 配置
    sensors: Vec<SensorInfo>,                  // 已注册传感器
    initialized: bool,                         // 初始化状态
    csi_broadcaster: Option<broadcast::Sender<CsiReadings>>, // CSI 广播通道
    state: Arc<RwLock<DeviceState>>,          // 共享设备状态
    shutdown_tx: Option<mpsc::Sender<()>>,    // 关闭信号发送端
}

// 设备状态（内部）
struct DeviceState {
    streaming: bool,           // 是否正在流式传输
    packets_received: u64,     // 接收包计数
    error_count: u64,          // 错误计数
    last_error: Option<String>, // 最后错误信息
    device_state: DeviceSpecificState, // 设备特定状态
}

// 设备特定状态
enum DeviceSpecificState {
    Esp32 {
        firmware_version: Option<String>,
        mac_address: Option<String>,
    },
    Intel5300 {
        bfee_count: u64,       // BFEE 计数器
    },
    Atheros {
        driver: AtherosDriver,
        csi_buf_ptr: Option<u64>, // CSI 缓冲区指针
    },
    Other,
}
```

### 3.3 CSI 数据结构

```rust
// CSI 读数集合
pub struct CsiReadings {
    pub timestamp: DateTime<Utc>,      // 时间戳
    pub readings: Vec<SensorCsiReading>, // 各传感器读数
    pub metadata: CsiMetadata,         // 元数据
}

// 单传感器 CSI 读数
pub struct SensorCsiReading {
    pub sensor_id: String,         // 传感器 ID
    pub amplitudes: Vec<f64>,      // 幅度值（每子载波）
    pub phases: Vec<f64>,          // 相位值（每子载波）
    pub rssi: f64,                 // RSSI (dBm)
    pub noise_floor: f64,          // 噪声基底 (dBm)
    pub tx_mac: Option<String>,    // 发送端 MAC
    pub rx_mac: Option<String>,    // 接收端 MAC
    pub sequence_num: Option<u16>, // 序列号
}

// CSI 元数据
pub struct CsiMetadata {
    pub device_type: DeviceType,   // 设备类型
    pub channel: u8,               // 信道
    pub bandwidth: Bandwidth,      // 带宽
    pub num_subcarriers: usize,    // 子载波数
    pub rssi: Option<f64>,         // 整体 RSSI
    pub noise_floor: Option<f64>,  // 噪声基底
    pub fc_type: FrameControlType, // 帧控制类型
}

// CSI 异步流
pub struct CsiStream {
    receiver: broadcast::Receiver<CsiReadings>,
}

impl CsiStream {
    pub async fn next(&mut self) -> Option<CsiReadings> {
        // 接收广播的 CSI 数据
        // 处理滞后警告
    }
}
```

### 3.4 关键流程

#### 3.4.1 初始化流程
```rust
pub async fn initialize(&mut self) -> Result<(), AdapterError> {
    // 1. 根据设备类型调用特定初始化
    match &self.config.device_type {
        DeviceType::Esp32 => self.initialize_esp32().await?,
        DeviceType::Intel5300 => self.initialize_intel_5300().await?,
        DeviceType::Atheros(driver) => self.initialize_atheros(*driver).await?,
        DeviceType::UdpReceiver => self.initialize_udp().await?,
        DeviceType::PcapFile => self.initialize_pcap().await?,
        DeviceType::Simulated => self.initialize_simulated().await?,
    }
    
    // 2. 创建 CSI 广播通道
    let (tx, _) = broadcast::channel(self.config.buffer_size);
    self.csi_broadcaster = Some(tx);
    
    // 3. 标记初始化完成
    self.initialized = true;
}
```

#### 3.4.2 ESP32 初始化
```rust
async fn initialize_esp32(&mut self) -> Result<(), AdapterError> {
    // 1. 验证配置类型
    let settings = match &self.config.device_settings {
        DeviceSettings::Serial(s) => s,
        _ => return Err(AdapterError::Config("ESP32 requires serial settings".into())),
    };
    
    // 2. 验证串口设备存在（Unix 系统）
    #[cfg(unix)]
    {
        if !std::path::Path::new(&settings.port).exists() {
            return Err(AdapterError::Hardware(format!("Serial port {} not found", settings.port)));
        }
    }
    
    // 3. 初始化设备状态
    let mut state = self.state.write().await;
    state.device_state = DeviceSpecificState::Esp32 {
        firmware_version: None,
        mac_address: None,
    };
    
    Ok(())
}
```

#### 3.4.3 Intel 5300 初始化
```rust
async fn initialize_intel_5300(&mut self) -> Result<(), AdapterError> {
    // 1. 检查 iwlwifi 驱动是否加载
    #[cfg(target_os = "linux")]
    {
        let output = tokio::process::Command::new("lsmod")
            .output()
            .await?;
        let stdout = String::from_utf8_lossy(&output.stdout);
        if !stdout.contains("iwlwifi") {
            tracing::warn!("iwlwifi module not loaded");
        }
    }
    
    // 2. 验证 connector proc 文件存在（Linux CSI Tool）
    #[cfg(target_os = "linux")]
    {
        let connector_path = "/proc/net/connector";
        if !std::path::Path::new(connector_path).exists() {
            tracing::warn!("Connector proc file not found");
        }
    }
    
    // 3. 初始化状态
    let mut state = self.state.write().await;
    state.device_state = DeviceSpecificState::Intel5300 { bfee_count: 0 };
    
    Ok(())
}
```

#### 3.4.4 Atheros 初始化
```rust
async fn initialize_atheros(&mut self, driver: AtherosDriver) -> Result<(), AdapterError> {
    // 检查 debugfs CSI 条目存在
    #[cfg(target_os = "linux")]
    {
        let debugfs_path = format!("/sys/kernel/debug/ieee80211/phy0/ath{}/csi",
            match driver {
                AtherosDriver::Ath9k => "9k",
                AtherosDriver::Ath10k => "10k",
                AtherosDriver::Ath11k => "11k",
            });
        
        if !std::path::Path::new(&debugfs_path).exists() {
            tracing::warn!("CSI debugfs path {} not found", debugfs_path);
        }
    }
    
    // 初始化状态
    let mut state = self.state.write().await;
    state.device_state = DeviceSpecificState::Atheros { driver, csi_buf_ptr: None };
    
    Ok(())
}
```

#### 3.4.5 CSI 流式传输流程
```rust
pub async fn start_csi_stream(&mut self) -> Result<CsiStream, AdapterError> {
    // 1. 验证已初始化
    if !self.initialized {
        return Err(AdapterError::Hardware("Hardware not initialized".into()));
    }
    
    // 2. 获取广播发送端
    let broadcaster = self.csi_broadcaster.as_ref()
        .ok_or_else(|| AdapterError::Hardware("CSI broadcaster not initialized".into()))?;
    
    // 3. 创建关闭通道
    let (shutdown_tx, shutdown_rx) = mpsc::channel(1);
    self.shutdown_tx = Some(shutdown_tx);
    
    // 4. 启动后台流式任务
    let tx = broadcaster.clone();
    let config = self.config.clone();
    let state = Arc::clone(&self.state);
    
    tokio::spawn(async move {
        Self::run_streaming_loop(config, tx, state, shutdown_rx).await;
    });
    
    // 5. 返回流接收端
    let rx = broadcaster.subscribe();
    Ok(CsiStream { receiver: rx })
}

// 后台流式循环
async fn run_streaming_loop(
    config: HardwareConfig,
    tx: broadcast::Sender<CsiReadings>,
    state: Arc<RwLock<DeviceState>>,
    mut shutdown_rx: mpsc::Receiver<()>,
) {
    loop {
        tokio::select! {
            // 处理关闭信号
            _ = shutdown_rx.recv() => {
                tracing::info!("CSI streaming shutdown requested");
                break;
            }
            // 读取 CSI 数据
            result = Self::read_csi_packet(&config, &state) => {
                match result {
                    Ok(reading) => {
                        // 更新统计
                        let mut state = state.write().await;
                        state.packets_received += 1;
                        
                        // 广播给订阅者
                        if tx.receiver_count() > 0 {
                            let _ = tx.send(reading);
                        }
                    }
                    Err(e) => {
                        // 错误处理，超过 100 错误停止
                        let mut state = state.write().await;
                        state.error_count += 1;
                        state.last_error = Some(e.to_string());
                        
                        if state.error_count > 100 {
                            tracing::error!("Too many CSI read errors, stopping stream");
                            break;
                        }
                    }
                }
            }
        }
    }
}
```

#### 3.4.6 模拟 CSI 生成
```rust
async fn generate_simulated_csi(config: &HardwareConfig) -> Result<CsiReadings, AdapterError> {
    use std::f64::consts::PI;
    
    // 模拟包率（10ms 间隔 = 100Hz）
    tokio::time::sleep(tokio::time::Duration::from_millis(10)).await;
    
    let num_subcarriers = config.channel_config.num_subcarriers;
    let t = std::time::SystemTime::now()
        .duration_since(std::time::UNIX_EPOCH)
        .unwrap_or_default()
        .as_secs_f64();
    
    // 生成模拟呼吸模式（~0.3 Hz = 18 BPM）
    let breathing_component = (2.0 * PI * 0.3 * t).sin();
    
    // 生成模拟心跳模式（~1.2 Hz = 72 BPM）
    let heartbeat_component = 0.1 * (2.0 * PI * 1.2 * t).sin();
    
    let mut amplitudes = Vec::with_capacity(num_subcarriers);
    let mut phases = Vec::with_capacity(num_subcarriers);
    
    for i in 0..num_subcarriers {
        // 频率相关特性
        let freq_factor = (i as f64 / num_subcarriers as f64 * PI).sin();
        
        // 带呼吸/心跳调制的幅度
        let amp = 1.0 + 0.1 * breathing_component * freq_factor + heartbeat_component;
        
        // 带随机游走+呼吸调制的相位
        let phase = (i as f64 * 0.1 + 0.2 * breathing_component) % (2.0 * PI);
        
        amplitudes.push(amp);
        phases.push(phase);
    }
    
    Ok(CsiReadings {
        timestamp: Utc::now(),
        readings: vec![SensorCsiReading {
            sensor_id: "simulated".to_string(),
            amplitudes,
            phases,
            rssi: -45.0 + 2.0 * rand_simple(),
            noise_floor: -92.0,
            tx_mac: Some("00:11:22:33:44:55".to_string()),
            rx_mac: Some("AA:BB:CC:DD:EE:FF".to_string()),
            sequence_num: None,
        }],
        metadata: CsiMetadata {
            device_type: DeviceType::Simulated,
            channel: config.channel_config.channel,
            bandwidth: config.channel_config.bandwidth,
            num_subcarriers,
            rssi: Some(-45.0),
            noise_floor: Some(-92.0),
            fc_type: FrameControlType::Data,
        },
    })
}
```

### 3.5 传感器管理

```rust
// 传感器信息
pub struct SensorInfo {
    pub id: String,                    // 唯一标识
    pub position: SensorPosition,      // 空间位置
    pub status: SensorStatus,          // 状态
    pub last_rssi: Option<f64>,        // 最后 RSSI
    pub battery_level: Option<u8>,     // 电量（0-100）
    pub mac_address: Option<String>,   // MAC 地址
    pub firmware_version: Option<String>, // 固件版本
}

// 传感器状态
pub enum SensorStatus {
    Connected,      // 已连接
    Disconnected,   // 断开
    Error,          // 错误
    Initializing,   // 初始化中
    LowBattery,     // 低电量
    Standby,        // 待机
}

// 传感器发现（模拟实现返回测试数据）
async fn discover_simulated_sensors(&self) -> Result<Vec<SensorInfo>, AdapterError> {
    Ok(vec![
        SensorInfo {
            id: "sim-tx-1".to_string(),
            position: SensorPosition { id: "sim-tx-1".to_string(), x: 0.0, y: 0.0, z: 2.0, 
                sensor_type: SensorType::Transmitter, is_operational: true },
            status: SensorStatus::Connected,
            last_rssi: Some(-42.0),
            battery_level: Some(100),
            mac_address: Some("00:11:22:33:44:55".to_string()),
            firmware_version: Some("1.0.0".to_string()),
        },
        // ... 更多传感器
    ])
}
```

### 3.6 健康检查

```rust
pub fn health_check(&self) -> HardwareHealth {
    let total = self.sensors.len();
    let connected = self.sensors.iter()
        .filter(|s| s.status == SensorStatus::Connected)
        .count();
    let low_battery = self.sensors.iter()
        .filter(|s| matches!(s.battery_level, Some(b) if b < 20))
        .count();
    
    // 状态判定逻辑
    let status = if connected == 0 && total > 0 {
        HealthStatus::Critical      // 有传感器但全部断开
    } else if connected < total / 2 {
        HealthStatus::Degraded      // 超过半数断开
    } else if low_battery > 0 {
        HealthStatus::Warning       // 存在低电量
    } else {
        HealthStatus::Healthy       // 正常
    };
    
    HardwareHealth { status, total_sensors: total, 
        connected_sensors: connected, low_battery_sensors: low_battery }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
hardware_adapter.rs
├── 依赖:
│   ├── super::AdapterError (mod.rs)
│   ├── crate::domain::SensorPosition (domain/mod.rs)
│   ├── chrono::{DateTime, Utc}
│   ├── tokio::sync::{broadcast, mpsc, RwLock}
│   └── std::sync::Arc
├── 被依赖:
│   ├── mod.rs (pub mod hardware_adapter)
│   ├── csi_receiver.rs (CsiReadings 类型使用)
│   └── lib.rs (pub use)
└── 测试: 内联 #[cfg(test)] 模块
```

### 4.2 关键代码路径

| 功能 | 路径 | 行号范围 |
|-----|------|---------|
| 配置结构 | `HardwareConfig` | 31-147 |
| 设备类型枚举 | `DeviceType` | 149-164 |
| Atheros 驱动枚举 | `AtherosDriver` | 166-175 |
| 设备设置枚举 | `DeviceSettings` | 177-190 |
| 串口设置 | `SerialSettings` | 192-209 |
| 网络接口设置 | `NetworkInterfaceSettings` | 227-240 |
| 带宽枚举 | `Bandwidth` | 242-266 |
| 信道配置 | `ChannelConfig` | 313-332 |
| 硬件适配器 | `HardwareAdapter` | 334-438 |
| 初始化方法 | `initialize` | 446-465 |
| ESP32 初始化 | `initialize_esp32` | 467-495 |
| Intel 5300 初始化 | `initialize_intel_5300` | 497-533 |
| Atheros 初始化 | `initialize_atheros` | 535-575 |
| UDP 初始化 | `initialize_udp` | 577-607 |
| 流式传输启动 | `start_csi_stream` | 636-665 |
| 流式循环 | `run_streaming_loop` | 680-724 |
| 模拟 CSI 生成 | `generate_simulated_csi` | 799-856 |
| 传感器发现 | `discover_sensors` | 859-872 |
| 健康检查 | `health_check` | 1027-1057 |
| 信道设置 | `set_channel` | 1070-1091 |
| CSI 读数结构 | `CsiReadings` | 1110-1119 |
| CSI 元数据 | `CsiMetadata` | 1121-1138 |
| 传感器 CSI 读数 | `SensorCsiReading` | 1153-1172 |
| CSI 流 | `CsiStream` | 1174-1191 |
| 健康状态 | `HardwareHealth` | 1206-1217 |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本约束 |
|-------|------|---------|
| `tokio` | 异步运行时、同步原语 | ^1.0 |
| `chrono` | 时间戳处理 | ^0.4 |
| `tracing` | 日志记录 | ^0.1 |

### 5.2 内部模块交互

```rust
// 从 domain 导入
use crate::domain::SensorPosition;

// 向外部导出（mod.rs）
pub use hardware_adapter::{
    HardwareAdapter, HardwareConfig, DeviceType, DeviceSettings,
    AtherosDriver, ChannelConfig, Bandwidth, SerialSettings, Parity,
    FlowControl, NetworkInterfaceSettings, AntennaConfig, UdpSettings,
    PcapSettings, SensorInfo, SensorStatus, CsiReadings, CsiMetadata,
    SensorCsiReading, FrameControlType, CsiStream, HardwareHealth,
    HealthStatus, StreamingStats,
};
```

### 5.3 系统接口

| 接口 | 用途 | 平台 |
|-----|------|------|
| `/proc/net/connector` | Linux CSI Tool 数据接口 | Linux |
| `/sys/kernel/debug/ieee80211/` | Atheros debugfs CSI | Linux |
| `lsmod` | 检查内核模块 | Linux |
| `/dev/ttyUSB*` | ESP32 串口设备 | Unix |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 实现未完成项
| 功能 | 状态 | 位置 | 影响 |
|-----|------|------|------|
| ESP32 CSI 读取 | 占位 | `read_esp32_csi` (L742) | 无法从真实硬件读取 |
| Intel 5300 读取 | 占位 | `read_intel_5300_csi` (L755) | 无法使用 Linux CSI Tool |
| Atheros 读取 | 占位 | `read_atheros_csi` (L762) | 无法从 debugfs 读取 |
| UDP 读取 | 占位 | `read_udp_csi` (L773) | 仅配置无数据 |
| PCAP 读取 | 占位 | `read_pcap_csi` (L786) | 仅验证文件存在 |
| 传感器发现 | 模拟 | `discover_*_sensors` | 仅模拟设备返回数据 |

#### 6.1.2 潜在问题
1. **并发安全**: `RwLock` 用于状态共享，但高并发下可能成为瓶颈
2. **内存泄漏**: 广播通道无界，订阅者不及时消费会导致内存增长
3. **错误累积**: 错误计数超过 100 停止流，但无自动恢复机制
4. **平台依赖**: 大量代码使用 `#[cfg(target_os = "linux")]`，跨平台支持有限

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|-----|------|------|
| 信道号验证 | 硬编码列表 | 2.4G (1-14) + 5G (36-165) |
| 缓冲区大小 | 配置指定 | 默认 4096-16384 |
| 流订阅者 | 广播模式 | 无订阅者时数据丢弃 |
| 关闭信号 | 异步通道 | 可能丢失信号 |
| 模拟随机数 | 时间种子 | 简单伪随机 |

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）
1. **实现 ESP32 串口读取**: 集成 `tokio-serial` 或 `serialport` crate
2. **实现 Intel 5300 读取**: 使用 `netlink-sys` 读取 connector 数据
3. **添加重连机制**: 设备断开时自动重试，指数退避
4. **限流机制**: 为广播通道添加背压或丢弃策略

#### 6.3.2 中期改进
1. **Atheros 完整支持**: 实现 debugfs 文件监控和解析
2. **信道扫描**: 自动扫描最佳信道，避免干扰
3. **校准支持**: 添加硬件特定的 CSI 校准逻辑
4. **配置热重载**: 支持运行时修改配置

#### 6.3.3 长期改进
1. **插件架构**: 支持动态加载硬件驱动
2. **多设备同步**: 实现跨设备时间同步
3. **硬件抽象层**: 统一的 CSI 预处理和校准框架

### 6.4 测试覆盖

当前测试覆盖:
- ✅ 配置构造测试
- ✅ 传感器添加/删除
- ✅ 重复传感器错误
- ✅ 健康检查
- ✅ 传感器位置获取
- ✅ 各硬件配置构造
- ✅ 带宽子载波计算
- ✅ CSI 流（模拟）
- ✅ 模拟传感器发现

缺失测试:
- ❌ 真实硬件初始化测试
- ❌ 流式传输压力测试
- ❌ 并发订阅测试
- ❌ 错误恢复测试
- ❌ 信道切换测试

---

## 7. 附录

### 7.1 配置示例

```rust
// ESP32 配置
let esp32_config = HardwareConfig::esp32("/dev/ttyUSB0", 921600);

// Intel 5300 配置
let intel_config = HardwareConfig::intel_5300("wlan0");

// Atheros 配置
let atheros_config = HardwareConfig::atheros("wlan0", AtherosDriver::Ath10k);

// UDP 接收器配置
let udp_config = HardwareConfig::udp_receiver("0.0.0.0", 5500);

// 信道设置
adapter.set_channel(36, Bandwidth::HT40).await?;
```

### 7.2 带宽与子载波对照

| 带宽 | 子载波数 | 适用标准 |
|-----|---------|---------|
| HT20 | 56 | 802.11n |
| HT40 | 114 | 802.11n |
| VHT80 | 242 | 802.11ac |
| VHT160 | 484 | 802.11ac Wave 2 |

### 7.3 模拟数据特征

模拟 CSI 数据包含以下特征：
- **呼吸模式**: 0.3 Hz 正弦波（约 18 BPM）
- **心跳模式**: 1.2 Hz 正弦波（约 72 BPM），幅度为呼吸的 10%
- **频率特性**: 子载波频率相关调制
- **RSSI**: -45 dBm ± 随机噪声
- **噪声基底**: -92 dBm
