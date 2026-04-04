# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `wifi-densepose-hardware` crate 的模块根和公共接口定义文件。它负责组织内部模块结构、公开导出核心类型，并提供 crate 级别文档。作为硬件抽象层的入口点，它定义了与 ESP32 CSI 硬件交互的完整 API 表面。

### 核心定位
- **模块组织**: 声明和整合内部子模块
- **API 导出**: 选择性地公开内部实现供外部使用
- **文档入口**: crate 级别文档和使用示例
- **设计契约**: 声明 crate 的设计原则和使用约定

---

## 功能点目的

### 1. Crate 文档
提供高层概述：
- 支持的硬件平台（ESP32/ESP32-S3、Intel 5300 等）
- 架构分层（ADR-018 Layer 2/3）
- 设计原则（无 mock、无硬件编译依赖、确定性）
- 使用示例代码

### 2. 模块声明
组织内部模块结构：
- `csi_frame`: CSI 数据类型定义
- `error`: 错误类型
- `esp32_parser`: ESP32 二进制解析器
- `aggregator`: UDP 聚合器（公开子模块）
- `bridge`: CsiFrame → CsiData 桥接
- `esp32`: ESP32 协议模块（公开子模块）

### 3. 公共导出
选择性公开内部类型：
- `CsiFrame`, `CsiMetadata`, `SubcarrierData`: 核心数据类型
- `Bandwidth`, `AntennaConfig`: 配置类型
- `ParseError`: 错误处理
- `Esp32CsiParser`: ESP32 解析器
- `CsiData`: 桥接输出类型

---

## 具体技术实现

### 模块结构

```rust
// 内部模块（文件系统映射）
mod csi_frame;      // src/csi_frame.rs
mod error;          // src/error.rs
mod esp32_parser;   // src/esp32_parser.rs
mod bridge;         // src/bridge.rs

// 公开子模块（目录映射）
pub mod aggregator; // src/aggregator/mod.rs
pub mod esp32;      // src/esp32/mod.rs
```

### 公共导出列表

```rust
// 核心数据类型（来自 csi_frame.rs）
pub use csi_frame::{
    CsiFrame,           // CSI 帧容器
    CsiMetadata,        // 帧元数据
    SubcarrierData,     // 单个子载波数据
    Bandwidth,          // 信道带宽枚举
    AntennaConfig,      // MIMO 天线配置
};

// 错误处理（来自 error.rs）
pub use error::ParseError;

// 解析器（来自 esp32_parser.rs）
pub use esp32_parser::Esp32CsiParser;

// 桥接输出（来自 bridge.rs）
pub use bridge::CsiData;
```

### 模块可见性策略

| 模块 | 可见性 | 说明 |
|------|--------|------|
| `csi_frame` | `mod` (私有) | 通过 `pub use` 公开类型，隐藏模块路径 |
| `error` | `mod` (私有) | 同上 |
| `esp32_parser` | `mod` (私有) | 同上 |
| `bridge` | `mod` (私有) | 同上 |
| `aggregator` | `pub mod` | 公开整个模块（含子类型）|
| `esp32` | `pub mod` | 公开整个模块（含子类型）|

---

## 关键代码路径与文件引用

### 当前文件内路径
- **行 1-35**: Crate 级别文档（模块概述、设计原则、使用示例）
- **行 37-42**: 模块声明
- **行 44-47**: 公共导出

### 上游依赖（输入）
- 所有子模块的实现

### 下游消费（输出）
| 文件/位置 | 使用方式 |
|-----------|---------|
| `bin/aggregator.rs` | `use wifi_densepose_hardware::Esp32CsiParser` |
| 其他 crates | 通过 `wifi-densepose-hardware = { path = "..." }` 依赖 |

### 子模块文件映射
| 模块声明 | 文件路径 |
|---------|---------|
| `mod csi_frame` | `src/csi_frame.rs` |
| `mod error` | `src/error.rs` |
| `mod esp32_parser` | `src/esp32_parser.rs` |
| `pub mod aggregator` | `src/aggregator/mod.rs` |
| `mod bridge` | `src/bridge.rs` |
| `pub mod esp32` | `src/esp32/mod.rs` |

---

## 依赖与外部交互

### 内部模块关系
```
lib.rs (crate 根)
├── csi_frame.rs ──┬──> 被 esp32_parser.rs 使用
│                  └──> 被 bridge.rs 使用
├── error.rs ──────┬──> 被 esp32_parser.rs 使用
│                  └──> 被 aggregator/mod.rs 使用
├── esp32_parser.rs ──> 被 aggregator/mod.rs 使用
├── bridge.rs
├── aggregator/mod.rs
└── esp32/mod.rs
```

### 文档中引用的外部概念
- **ADR-018**: CSI 数据格式规范
- **ADR-018 Layer 2**: UDP 聚合器层
- **ADR-018 Layer 3**: CsiFrame → CsiData 桥接层

---

## 风险、边界与改进建议

### 已知风险

1. **模块可见性不一致**
   - 四个模块使用 `mod` + `pub use`，两个使用 `pub mod`
   - 原因: `aggregator` 和 `esp32` 包含多个子类型，需要完整模块路径
   - 风险: 用户可能困惑何时使用 `use crate::X`  vs `use crate::module::X`

2. **文档示例未编译测试**
   ```rust
   // 文档中的示例代码
   let raw_bytes: &[u8] = &[/* ADR-018 binary frame */];
   ```
   - 包含占位注释，不是可运行代码
   - 不会被 `cargo test --doc` 验证

3. **Intel 5300 支持声明但未实现**
   - 文档提到 "Intel 5300" 支持
   - 但代码中只有 ESP32 解析器
   - 可能误导用户

4. **缺少 Re-export 组织**
   - 所有导出平铺在 crate 根
   - 大量类型时可能难以导航

### 边界条件

| 场景 | 行为 |
|------|------|
| `no_std` 环境 | 当前不支持（依赖 `std::sync::mpsc` 等）|
| 仅使用数据类型 | 可通过 `use wifi_densepose_hardware::CsiFrame` |
| 使用聚合器 | 需 `use wifi_densepose_hardware::aggregator::Esp32Aggregator` |

### 改进建议

1. **统一模块组织模式**
   ```rust
   // 选项 A: 全部使用 pub mod，保持一致性
   pub mod csi_frame;
   pub mod error;
   // ...
   
   // 选项 B: 使用 prelude 模式
   pub mod prelude {
       pub use crate::{CsiFrame, CsiMetadata, ParseError, Esp32CsiParser};
   }
   ```

2. **修复文档示例**
   ```rust
   //! ```rust
   //! # use wifi_densepose_hardware::Esp32CsiParser;
   //! let raw_bytes: &[u8] = &[
   //!     0x01, 0x00, 0x11, 0xC5,  // magic
   //!     0x01,                      // node_id
   //!     // ... 完整可运行示例
   //! ];
   //! ```
   ```

3. **添加功能门控文档**
   ```rust
   //! ## Feature Flags
   //!
   //! - `esp32` (default): Enable ESP32 CSI parser
   //! - `intel5300`: Enable Intel 5300 CSI Tool support (planned)
   //! - `linux-wifi`: Enable Linux WiFi interface support (planned)
   ```

4. **组织导出结构**
   ```rust
   // 按功能分组
   pub mod types {
       pub use crate::csi_frame::{CsiFrame, CsiMetadata, SubcarrierData, Bandwidth, AntennaConfig};
   }
   pub mod parsers {
       pub use crate::esp32_parser::Esp32CsiParser;
   }
   pub mod errors {
       pub use crate::error::ParseError;
   }
   ```

5. **添加 crate 级别属性**
   ```rust
   #![warn(missing_docs)]
   #![warn(rustdoc::broken_intra_doc_links)]
   #![cfg_attr(not(feature = "std"), no_std)]
   ```

6. **版本兼容性声明**
   ```rust
   //! ## MSRV
   //!
   //! Minimum Supported Rust Version: 1.70.0
   ```

### 架构契合度
- ✅ 清晰的设计原则声明
- ✅ 合理的模块组织
- ✅ 完整的核心类型导出
- ⚠️ 建议统一模块可见性策略
- ⚠️ 建议修复文档示例使其可编译测试
- ⚠️ 建议添加 feature flag 文档
