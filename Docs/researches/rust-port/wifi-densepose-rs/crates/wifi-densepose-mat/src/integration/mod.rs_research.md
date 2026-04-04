# mod.rs (integration) 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`integration/mod.rs` 是 WiFi-DensePose MAT 系统的**防腐层 (Anti-Corruption Layer)** 入口模块，负责协调和暴露与上游 crate（wifi-densepose-signal、wifi-densepose-nn、wifi-densepose-hardware）的集成接口。该模块作为领域层与外部系统之间的边界，防止外部概念污染领域模型。

### 1.2 核心职责
- **模块聚合**: 组织 signal_adapter、neural_adapter、hardware_adapter、csi_receiver 四个子模块
- **类型统一导出**: 集中导出所有公共类型，提供统一的使用接口
- **错误统一**: 定义集成层统一的错误类型 `AdapterError`
- **配置管理**: 提供集成层配置结构 `IntegrationConfig`
- **Prelude 模块**: 提供便捷导入的预导入模块

### 1.3 架构角色
在 DDD 分层架构中，该模块位于**基础设施层/适配器层**：
```
┌─────────────────────────────────────┐
│         Application Layer           │
├─────────────────────────────────────┤
│          Domain Layer               │
├─────────────────────────────────────┤
│  ┌─────────────────────────────┐    │
│  │   Integration Layer (ACL)   │ ◄──┼── 本模块
│  │  ┌─────────┐ ┌───────────┐  │    │
│  │  │ Signal  │ │  Neural   │  │    │
│  │  │ Adapter │ │  Adapter  │  │    │
│  │  └─────────┘ └───────────┘  │    │
│  │  ┌─────────┐ ┌───────────┐  │    │
│  │  │Hardware │ │  CSI      │  │    │
│  │  │ Adapter │ │ Receiver  │  │    │
│  │  └─────────┘ └───────────┘  │    │
│  └─────────────────────────────┘    │
├─────────────────────────────────────┤
│       External Systems              │
│  (wifi-densepose-signal/nn/hardware)│
└─────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 子模块职责划分

| 子模块 | 职责 | 对应上游 Crate |
|-------|------|---------------|
| `signal_adapter` | CSI 信号处理适配 | wifi-densepose-signal |
| `neural_adapter` | 神经网络推理适配 | wifi-densepose-nn |
| `hardware_adapter` | 硬件设备管理适配 | wifi-densepose-hardware |
| `csi_receiver` | CSI 数据接收与解析 | （独立功能） |

### 2.2 导出类型分类

| 类别 | 导出类型 | 用途 |
|-----|---------|------|
| **适配器** | `SignalAdapter`, `NeuralAdapter`, `HardwareAdapter` | 核心业务适配器 |
| **配置** | `HardwareConfig`, `IntegrationConfig`, `ReceiverConfig` | 系统配置 |
| **设备** | `DeviceType`, `AtherosDriver`, `Bandwidth` | 硬件抽象 |
| **CSI 数据** | `CsiReadings`, `CsiPacket`, `CsiStream` | 数据实体 |
| **传感器** | `SensorInfo`, `SensorStatus` | 传感器管理 |
| **错误** | `AdapterError` | 错误处理 |

---

## 3. 具体技术实现

### 3.1 模块组织结构

```rust
// 子模块声明
mod signal_adapter;      // 信号处理适配器（私有）
mod neural_adapter;      // 神经网络适配器（私有）
mod hardware_adapter;    // 硬件适配器（私有）
pub mod csi_receiver;    // CSI 接收器（公共，含子类型）

// 公共类型重导出
pub use signal_adapter::SignalAdapter;
pub use neural_adapter::{NeuralAdapter, VitalsClassification};
pub use hardware_adapter::{ /* 大量类型 */ };
pub use csi_receiver::{ /* 大量类型 */ };
```

### 3.2 集成配置

```rust
/// 集成层配置
#[derive(Debug, Clone, Default)]
pub struct IntegrationConfig {
    /// 是否使用 GPU 加速
    pub use_gpu: bool,
    /// 神经网络批处理大小
    pub batch_size: usize,
    /// 是否启用信号预处理优化
    pub optimize_signal: bool,
    /// 硬件配置（可选）
    pub hardware: Option<HardwareConfig>,
}

impl IntegrationConfig {
    /// 实时处理配置（低延迟，批大小=1）
    pub fn realtime() -> Self {
        Self {
            use_gpu: true,
            batch_size: 1,
            optimize_signal: true,
            hardware: None,
        }
    }
    
    /// 批处理配置（高吞吐，自定义批大小）
    pub fn batch(batch_size: usize) -> Self {
        Self {
            use_gpu: true,
            batch_size,
            optimize_signal: true,
            hardware: None,
        }
    }
    
    /// 带硬件配置
    pub fn with_hardware(hardware: HardwareConfig) -> Self {
        Self {
            use_gpu: true,
            batch_size: 1,
            optimize_signal: true,
            hardware: Some(hardware),
        }
    }
}
```

### 3.3 统一错误类型

```rust
#[derive(Debug, thiserror::Error)]
pub enum AdapterError {
    /// 信号处理错误
    #[error("Signal adapter error: {0}")]
    Signal(String),
    
    /// 神经网络错误
    #[error("Neural adapter error: {0}")]
    Neural(String),
    
    /// 硬件错误
    #[error("Hardware adapter error: {0}")]
    Hardware(String),
    
    /// 配置错误
    #[error("Configuration error: {0}")]
    Config(String),
    
    /// 数据格式错误
    #[error("Data format error: {0}")]
    DataFormat(String),
    
    /// I/O 错误（自动转换）
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
    
    /// 超时错误
    #[error("Timeout error: {0}")]
    Timeout(String),
}
```

### 3.4 Prelude 模块

```rust
/// 便捷导入模块
pub mod prelude {
    pub use super::{
        AdapterError,
        HardwareAdapter,
        HardwareConfig,
        DeviceType,
        AtherosDriver,
        Bandwidth,
        CsiReadings,
        CsiPacket,
        CsiPacketFormat,
        IntegrationConfig,
    };
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
integration/mod.rs
├── 子模块:
│   ├── signal_adapter.rs ───────► wifi-densepose-signal
│   ├── neural_adapter.rs ───────► wifi-densepose-nn
│   ├── hardware_adapter.rs ─────► wifi-densepose-hardware
│   └── csi_receiver.rs ─────────► （独立实现）
├── 依赖:
│   └── thiserror（错误处理）
├── 被依赖:
│   ├── lib.rs (pub mod integration)
│   └── 各子模块（通过 super::AdapterError）
└── 测试: 内联测试模块
```

### 4.2 关键代码路径

| 功能 | 路径 | 行号范围 |
|-----|------|---------|
| 模块声明 | `mod signal_adapter` 等 | 39-42 |
| SignalAdapter 导出 | `pub use signal_adapter` | 44 |
| NeuralAdapter 导出 | `pub use neural_adapter` | 45 |
| HardwareAdapter 导出 | `pub use hardware_adapter` | 46-80 |
| CSI Receiver 导出 | `pub use csi_receiver` | 82-102 |
| 集成配置 | `IntegrationConfig` | 104-147 |
| 错误类型 | `AdapterError` | 149-179 |
| Prelude | `pub mod prelude` | 181-195 |
| 测试模块 | `#[cfg(test)] mod tests` | 197-235 |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本约束 |
|-------|------|---------|
| `thiserror` | 错误派生宏 | ^1.0 |

### 5.2 内部模块交互

```rust
// 子模块使用方式：
// signal_adapter.rs
use super::AdapterError;  // 从 mod.rs 导入统一错误

// neural_adapter.rs
use super::AdapterError;
use super::signal_adapter::VitalFeatures;  // 跨子模块依赖

// hardware_adapter.rs
use super::AdapterError;
use crate::domain::SensorPosition;  // 直接访问领域层
```

### 5.3 与 lib.rs 的关系

```rust
// lib.rs 中导入 integration 模块
pub mod integration;

// 重导出主要类型
pub use integration::{
    SignalAdapter, NeuralAdapter, HardwareAdapter,
    AdapterError, IntegrationConfig,
};
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 模块耦合
| 问题 | 位置 | 影响 |
|-----|------|------|
| neural_adapter 依赖 signal_adapter | `use super::signal_adapter::VitalFeatures` | 循环依赖风险 |
| csi_receiver 依赖 hardware_adapter | 类型导入 | 双向依赖 |

#### 6.1.2 导出膨胀
- 当前从 hardware_adapter 导出 33 个类型
- 从 csi_receiver 导出 21 个类型
- 可能导致 API 面过大，维护困难

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|-----|------|------|
| 默认配置 | 全 false/0 | `IntegrationConfig::default()` |
| 硬件配置可选 | `Option<HardwareConfig>` | 支持纯软件模式 |
| 批大小 | 无上限检查 | 需调用方控制 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **解耦 neural_adapter 和 signal_adapter**: 将 `VitalFeatures` 移至 domain 层或独立模块
2. **分层导出**: 按功能分组导出，而非全部平铺
3. **配置验证**: 添加 `IntegrationConfig::validate()` 方法

#### 6.3.2 中期改进
1. **插件注册**: 支持动态注册适配器
2. **特性门控**: 使用 Cargo features 控制硬件支持
3. **文档示例**: 为每个导出类型添加使用示例

### 6.4 测试覆盖

当前测试:
- ✅ 默认配置测试
- ✅ 实时配置测试
- ✅ 批处理配置测试
- ✅ 硬件配置测试

缺失测试:
- ❌ 错误类型转换测试
- ❌ 配置克隆测试
- ❌ 文档示例测试

---

## 7. 附录

### 7.1 使用示例

```rust
// 基础使用
use wifi_densepose_mat::integration::{
    IntegrationConfig, HardwareConfig, DeviceType
};

// 实时配置
let config = IntegrationConfig::realtime();

// 带硬件配置
let hw = HardwareConfig::esp32("/dev/ttyUSB0", 921600);
let config = IntegrationConfig::with_hardware(hw);

// 使用 Prelude
use wifi_densepose_mat::integration::prelude::*;
```

### 7.2 导出类型清单

**hardware_adapter 导出 (33 项):**
- HardwareAdapter, HardwareConfig, DeviceType, DeviceSettings
- AtherosDriver, ChannelConfig, Bandwidth
- SerialSettings, Parity, FlowControl
- NetworkInterfaceSettings, AntennaConfig
- UdpSettings, PcapSettings
- SensorInfo, SensorStatus
- CsiReadings, CsiMetadata, SensorCsiReading, FrameControlType
- HardwareHealth, HealthStatus, StreamingStats, CsiStream

**csi_receiver 导出 (21 项):**
- UdpCsiReceiver, SerialCsiReceiver, PcapCsiReader
- ReceiverConfig, CsiSource
- UdpSourceConfig, SerialSourceConfig, PcapSourceConfig
- SerialParity, CsiPacket, CsiPacketMetadata
- CsiPacketFormat, CsiParser, ReceiverStats
