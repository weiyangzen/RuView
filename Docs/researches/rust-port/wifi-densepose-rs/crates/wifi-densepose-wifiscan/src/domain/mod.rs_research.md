# 研究文档: `mod.rs` — Domain 模块聚合导出

## 1. 场景与职责

`domain/mod.rs` 是 **wifi-densepose-wifiscan** crate 的 **Domain 层模块入口**，遵循 Rust 的模块系统约定，承担以下职责：

1. **子模块声明**：声明 `bssid`、`frame`、`registry`、`result` 四个子模块
2. **公共重导出（Re-export）**：将各子模块的核心类型提升到 `domain` 命名空间，简化外部调用
3. **领域边界定义**：作为 ADR-022 "BSSID Acquisition" 有界上下文的**共享内核（Shared Kernel）**入口

该文件本身不含业务逻辑，是整个 crate 领域层的**类型路由中心**。所有下游代码（pipeline、adapter、port、甚至 crate 根 `lib.rs`）都通过此模块访问领域类型。

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `pub mod bssid;` | 暴露 BSSID 值对象子模块（`BssidId`, `BandType`, `RadioType`, `BssidObservation`） |
| `pub mod frame;` | 暴露帧值对象子模块（`MultiApFrame`） |
| `pub mod registry;` | 暴露聚合根子模块（`BssidRegistry`, `BssidEntry`, `BssidMeta`, `RunningStats`） |
| `pub mod result;` | 暴露结果值对象子模块（`EnhancedSensingResult` 及其关联类型） |
| `pub use bssid::{...}` | 将 `BssidId` 等常用类型提升到 `domain::*` 级别，减少嵌套导入深度 |
| `pub use frame::MultiApFrame;` | 使 `domain::MultiApFrame` 可直接访问 |
| `pub use registry::{...};` | 聚合根相关类型一键导入 |
| `pub use result::EnhancedSensingResult;` | Pipeline 输出类型便捷访问 |

### 设计意图

通过集中重导出，外部代码可以选择两种导入风格：

```rust
// 风格 A：精确导入（推荐用于大型项目）
use crate::domain::bssid::{BssidId, BssidObservation};
use crate::domain::registry::BssidRegistry;

// 风格 B：便捷导入（适合快速原型）
use crate::domain::{BssidId, BssidObservation, BssidRegistry, MultiApFrame};
```

## 3. 具体技术实现

### 3.1 模块声明

```rust
//! Domain types for the BSSID Acquisition bounded context (ADR-022).

pub mod bssid;
pub mod frame;
pub mod registry;
pub mod result;
```

- 使用 `pub mod` 而非 `mod`，确保子模块对外可见
- 模块文档注释引用 ADR-022，明确领域边界

### 3.2 类型重导出

```rust
pub use bssid::{BandType, BssidId, BssidObservation, RadioType};
pub use frame::MultiApFrame;
pub use registry::{BssidEntry, BssidMeta, BssidRegistry, RunningStats};
pub use result::EnhancedSensingResult;
```

- 每个 `pub use` 对应一个子模块的**核心公共 API 子集**
- 未重导出的类型（如 `BssidMeta` 的字段、`RunningStats` 的内部方法）仍需通过完整路径访问

### 3.3 未重导出的类型（需完整路径访问）

| 类型 | 完整路径 | 说明 |
|------|----------|------|
| `WifiScanError` | `crate::error::WifiScanError` | 错误类型在独立模块 |
| `MotionLevel` | `crate::domain::result::MotionLevel` | 未在 mod.rs 重导出 |
| `MotionEstimate` | `crate::domain::result::MotionEstimate` | 未重导出 |
| `BreathingEstimate` | `crate::domain::result::BreathingEstimate` | 未重导出 |
| `PostureClass` | `crate::domain::result::PostureClass` | 未重导出 |
| `SignalQuality` | `crate::domain::result::SignalQuality` | 未重导出 |
| `Verdict` | `crate::domain::result::Verdict` | 未重导出 |

## 4. 关键代码路径与文件引用

### 导入依赖图

```
domain/mod.rs
    ├── pub mod bssid ──► domain/bssid.rs
    │   └── BssidId, BandType, RadioType, BssidObservation
    ├── pub mod frame ──► domain/frame.rs
    │   └── MultiApFrame
    ├── pub mod registry ──► domain/registry.rs
    │   └── BssidRegistry, BssidEntry, BssidMeta, RunningStats
    └── pub mod result ──► domain/result.rs
        └── EnhancedSensingResult
```

### 跨文件引用

| 引用方 | 引用路径 | 用途 |
|--------|----------|------|
| `lib.rs` | `pub mod domain;` | 声明 domain 模块 |
| `lib.rs` | `pub use domain::bssid::{...}` | 根级别重导出 |
| `lib.rs` | `pub use domain::frame::MultiApFrame` | 根级别重导出 |
| `lib.rs` | `pub use domain::registry::{...}` | 根级别重导出 |
| `lib.rs` | `pub use domain::result::EnhancedSensingResult` | 根级别重导出 |
| `registry.rs` | `use crate::domain::bssid::{...}` | 聚合根依赖值对象 |
| `registry.rs` | `use crate::domain::frame::MultiApFrame` | 帧构造 |
| `frame.rs` | 无（纯值对象，无外部 domain 依赖） | — |
| `result.rs` | 无（纯值对象，无外部 domain 依赖） | — |
| `pipeline/orchestrator.rs` | `use crate::domain::frame::MultiApFrame` | Pipeline 输入 |
| `pipeline/orchestrator.rs` | `use crate::domain::result::{...}` | Pipeline 输出 |
| `port/scan_port.rs` | `use crate::domain::bssid::BssidObservation` | Port 契约 |
| `adapter/*.rs` | `use crate::domain::bssid::{...}` | 适配器构造观测 |

## 5. 依赖与外部交互

### 与 `lib.rs` 的交互

`lib.rs` 是 crate 的根模块，它：
1. 声明 `pub mod domain;` 使 domain 模块对外可见
2. 进一步将核心类型重导出到 crate 根，使外部用户可以直接 `use wifi_densepose_wifiscan::BssidId`

```rust
// lib.rs 中的重导出
pub use domain::bssid::{BandType, BssidId, BssidObservation, RadioType};
pub use domain::frame::MultiApFrame;
pub use domain::registry::{BssidEntry, BssidMeta, BssidRegistry, RunningStats};
pub use domain::result::EnhancedSensingResult;
```

### 与 Pipeline 模块的交互

Pipeline 模块通过 `domain/mod.rs` 的层级访问领域类型：

```rust
// pipeline/orchestrator.rs
use crate::domain::frame::MultiApFrame;
use crate::domain::result::{
    BreathingEstimate as DomainBreathingEstimate, EnhancedSensingResult,
    MotionEstimate as DomainMotionEstimate, MotionLevel, PostureClass, SignalQuality,
    Verdict as DomainVerdict,
};
```

注意这里使用了 `as` 别名，因为 pipeline 内部也有同名的 `BreathingEstimate`、`MotionEstimate`、`Verdict` 类型（pipeline 层的内部表示与 domain 层的输出表示分离）。

### 与 Port/Adapter 的交互

```rust
// port/scan_port.rs
use crate::domain::bssid::BssidObservation;

// adapter/netsh_scanner.rs
use crate::domain::bssid::{BandType, BssidId, BssidObservation, RadioType};
```

## 6. 风险、边界与改进建议

### 6.1 风险

| 风险点 | 说明 | 严重程度 |
|--------|------|----------|
| 重导出不完整 | `MotionLevel`、`PostureClass`、`SignalQuality` 等常用类型未在 `mod.rs` 重导出，导致调用方需要写更长的导入路径 | 低 |
| 命名空间污染 | 若未来添加更多子模块，`domain::*` 的命名空间可能膨胀 | 低 |
| 循环依赖风险 | 当前 `registry.rs` 依赖 `bssid.rs` 和 `frame.rs`，但 `frame.rs` 不依赖其他 domain 模块。若未来 `result.rs` 需要引用 `frame.rs`，需警惕循环依赖 | 低 |

### 6.2 边界条件

- 本文件无运行时边界条件（纯模块声明）
- 编译时边界：若某子模块被删除但 `pub use` 未同步更新，会导致编译错误

### 6.3 改进建议

1. **补充重导出**：建议将以下类型也加入 `mod.rs` 的重导出列表，提升 API  ergonomics：
   ```rust
   pub use result::{MotionLevel, MotionEstimate, BreathingEstimate, 
                   PostureClass, SignalQuality, Verdict};
   ```
   这些类型是 `EnhancedSensingResult` 的组成部分，外部用户经常需要单独引用它们。

2. **添加模块级文档**：当前仅有单行注释 `//! Domain types for the BSSID Acquisition bounded context (ADR-022).`。建议扩展为包含：
   - 各子模块的职责概述
   - 推荐的导入路径示例
   - 类型依赖关系图

3. **考虑子模块私有化**：`RunningStats` 是 `BssidRegistry` 的实现细节，若不需要外部直接访问，可考虑不将其重导出，仅保留 `pub use registry::{BssidEntry, BssidMeta, BssidRegistry}`。

4. **添加 `prelude` 模块**：对于频繁使用的类型组合，可添加 `domain::prelude` 模块：
   ```rust
   pub mod prelude {
       pub use super::{BssidId, BssidObservation, BssidRegistry, MultiApFrame, EnhancedSensingResult};
   }
   ```

5. **模块可见性审查**：当前所有子模块都是 `pub mod`。建议审查是否所有子模块都需要完全公开，还是某些可以降级为 `pub(crate) mod`，仅通过重导出暴露特定类型。
