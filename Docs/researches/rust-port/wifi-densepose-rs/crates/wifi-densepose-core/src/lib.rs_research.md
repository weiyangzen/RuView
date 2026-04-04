# lib.rs 深度研究报告

## 1. 场景与职责

`lib.rs` 是 `wifi-densepose-core` crate 的库入口文件，承担 crate 根模块的角色。作为整个 WiFi-DensePose Rust 移植项目的核心基础库，它负责：

- **模块组织**：声明并导出 crate 的公共模块结构
- **公共 API 定义**：重新导出核心类型、trait 和错误类型，提供统一的访问接口
- **crate 元数据**：定义版本号、常量、特性标志等全局配置
- **Prelude 模式**：提供便捷的预导入模块，简化用户代码

**架构定位：**
该 crate 位于整个项目依赖链的底层，被其他业务 crate（如信号处理实现、推理引擎、存储适配器等）依赖。其设计遵循 Rust 库开发的最佳实践，支持 `no_std` 环境，具有良好的可移植性。

---

## 2. 功能点目的

### 2.1 条件编译与 no_std 支持
```rust
#![cfg_attr(not(feature = "std"), no_std)]
#![forbid(unsafe_code)]
```

**目的：**
- 当 `std` 特性未启用时，编译为 `no_std` 库，支持嵌入式环境
- 明确禁止 unsafe 代码，确保内存安全

**技术细节：**
- `no_std` 环境下需要显式引入 `alloc` crate 以获得堆分配能力
- 这是物联网/边缘设备部署的关键需求

### 2.2 模块声明与组织
```rust
pub mod error;
pub mod traits;
pub mod types;
pub mod utils;
```

**目的：** 将功能划分为四个逻辑清晰的子模块：

| 模块 | 职责 | 关键导出 |
|------|------|----------|
| `error` | 错误类型定义 | `CoreError`, `CoreResult` |
| `traits` | 核心抽象 trait | `SignalProcessor`, `NeuralInference`, `DataStore` |
| `types` | 数据类型定义 | `CsiFrame`, `PoseEstimate`, `Keypoint` |
| `utils` | 工具函数 | 信号处理辅助函数 |

### 2.3 统一导出接口
```rust
pub use error::{CoreError, CoreResult, SignalError, InferenceError, StorageError};
pub use traits::{SignalProcessor, NeuralInference, DataStore};
pub use types::{CsiFrame, CsiMetadata, ...};
```

**目的：**
- 用户只需 `use wifi_densepose_core::CsiFrame` 即可访问核心类型
- 避免用户需要了解内部模块结构
- 提供稳定的公共 API，内部重构不影响外部用户

### 2.4 全局常量定义
```rust
pub const VERSION: &str = env!("CARGO_PKG_VERSION");
pub const MAX_KEYPOINTS: usize = 17;
pub const MAX_SUBCARRIERS: usize = 256;
pub const DEFAULT_CONFIDENCE_THRESHOLD: f32 = 0.5;
```

**常量说明：**

| 常量 | 值 | 用途 |
|------|-----|------|
| `VERSION` | 编译时注入 | crate 版本号，用于运行时版本检查 |
| `MAX_KEYPOINTS` | 17 | COCO 格式人体关键点数量 |
| `MAX_SUBCARRIERS` | 256 | WiFi CSI 最大子载波数（WiFi 6E 支持） |
| `DEFAULT_CONFIDENCE_THRESHOLD` | 0.5 | 关键点可见性默认阈值 |

### 2.5 Prelude 模式
```rust
pub mod prelude {
    pub use crate::error::{CoreError, CoreResult};
    pub use crate::traits::{DataStore, NeuralInference, SignalProcessor};
    pub use crate::types::{AntennaConfig, BoundingBox, ...};
}
```

**目的：** 提供 Rust 生态常见的 prelude 模式，用户可通过 `use wifi_densepose_core::prelude::*;` 一次性导入最常用的类型。

**设计考量：**
- Prelude 只包含最常用的类型，避免命名空间污染
- 完整类型仍可通过 crate 根路径访问

---

## 3. 具体技术实现

### 3.1 特性标志（Feature Flags）设计

```
[features]
default = ["std"]
std = []
serde = ["dep:serde", "types/serde", "error/serde"]
async = ["dep:async-trait", "traits/async"]
```

**特性说明：**

| 特性 | 默认 | 功能 |
|------|------|------|
| `std` | 是 | 启用标准库支持 |
| `serde` | 否 | 启用序列化/反序列化支持 |
| `async` | 否 | 启用异步 trait 定义 |

**条件编译实现：**
```rust
#[cfg(not(feature = "std"))]
extern crate alloc;
```

### 3.2 模块可见性控制

```rust
pub mod error;   // 完全公开
pub mod traits;  // 完全公开
pub mod types;   // 完全公开
pub mod utils;   // 完全公开
```

所有子模块均为 `pub`，但具体类型的可见性由子模块内部控制。这种设计：
- 允许高级用户访问模块内部细节
- 通过 prelude 和根导出为普通用户提供简洁接口

### 3.3 重新导出策略

```rust
// 错误类型：全部导出
pub use error::{CoreError, CoreResult, SignalError, InferenceError, StorageError};

// Trait：核心抽象全部导出
pub use traits::{SignalProcessor, NeuralInference, DataStore};

// 类型：选择性导出，按类别分组
pub use types::{
    // CSI 类型
    CsiFrame, CsiMetadata, AntennaConfig,
    // 信号类型
    ProcessedSignal, SignalFeatures, FrequencyBand,
    // 姿态类型
    PoseEstimate, PersonPose, Keypoint, KeypointType,
    // 通用类型
    Confidence, Timestamp, FrameId, DeviceId,
    // 边界框
    BoundingBox,
};
```

**分组逻辑：** 按业务领域分组，便于用户理解和查找。

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
lib.rs (crate root)
├── error.rs
│   └── 定义 CoreError, CoreResult, SignalError, InferenceError, StorageError
├── traits.rs
│   ├── 依赖 error.rs (CoreResult, SignalError, etc.)
│   ├── 依赖 types.rs (CsiFrame, PoseEstimate, etc.)
│   └── 定义 SignalProcessor, NeuralInference, DataStore traits
├── types.rs
│   ├── 依赖 error.rs (CoreError, CoreResult)
│   └── 定义 CsiFrame, Keypoint, PoseEstimate 等
└── utils.rs
    ├── 依赖 types.rs 中的数据结构
    └── 定义信号处理工具函数
```

### 4.2 典型使用路径

**路径 1：创建 CSI 帧**
```
用户代码
    ↓ use wifi_densepose_core::CsiFrame;
lib.rs (重新导出)
    ↓ pub use types::CsiFrame;
types.rs
    ↓ 使用 CsiFrame::new()
```

**路径 2：实现 SignalProcessor trait**
```
用户代码
    ↓ use wifi_densepose_core::SignalProcessor;
lib.rs (重新导出)
    ↓ pub use traits::SignalProcessor;
traits.rs
    ↓ 实现 trait 方法
    ↓ 使用 CoreResult<T> 作为返回类型
error.rs
```

**路径 3：错误处理**
```
用户代码
    ↓ use wifi_densepose_core::prelude::*;
lib.rs
    ↓ prelude 包含 CoreError, CoreResult
error.rs
    ↓ 创建/传播错误
```

### 4.3 测试结构

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_version_is_valid() {
        assert!(!VERSION.is_empty());
    }

    #[test]
    fn test_constants() {
        assert_eq!(MAX_KEYPOINTS, 17);
        assert!(MAX_SUBCARRIERS > 0);
        assert!(DEFAULT_CONFIDENCE_THRESHOLD > 0.0);
        assert!(DEFAULT_CONFIDENCE_THRESHOLD < 1.0);
    }
}
```

**测试覆盖：**
- 版本号非空检查
- 常量值有效性验证

---

## 5. 依赖与外部交互

### 5.1 内部模块依赖

| 模块 | 依赖 |
|------|------|
| `lib.rs` | 无（根模块） |
| `error.rs` | 无（基础层） |
| `types.rs` | `error.rs` |
| `traits.rs` | `error.rs`, `types.rs` |
| `utils.rs` | `types.rs`（间接） |

### 5.2 外部 crate 依赖（通过子模块）

| crate | 用途 | 条件 |
|-------|------|------|
| `thiserror` | 错误派生 | 始终 |
| `chrono` | 时间戳处理 | 始终 |
| `ndarray` | 多维数组 | 始终 |
| `num-complex` | 复数运算 | 始终 |
| `uuid` | 唯一标识符 | 始终 |
| `serde` | 序列化 | `serde` 特性 |
| `async-trait` | 异步 trait | `async` 特性 |

### 5.3 下游使用者

该 crate 被以下模块/ crate 依赖：
- `wifi-densepose-processor`：信号处理实现
- `wifi-densepose-inference`：推理引擎实现
- `wifi-densepose-storage`：存储适配器实现
- `wifi-densepose-cli`：命令行工具

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| 模块循环依赖风险 | 低 | 当前依赖关系清晰，但未来扩展需谨慎 |
| no_std 测试覆盖不足 | 中 | 测试仅在 std 环境下运行 |
| 常量硬编码 | 低 | MAX_SUBCARRIERS=256 可能不适用于未来 WiFi 标准 |
| 缺少文档示例 | 中 | lib.rs 中的示例代码标记为 ignore，未实际编译测试 |

### 6.2 边界条件

**已处理的边界：**
- `no_std` 环境下自动引入 `alloc`
- 特性标志正确传递（`serde`, `async`）

**未处理的边界：**
- 未验证 `DEFAULT_CONFIDENCE_THRESHOLD` 在编译时是否在 (0,1) 范围内
- 未限制 prelude 的导出数量（当前 15 个类型，尚可接受）

### 6.3 改进建议

#### 建议 1：添加编译时常量验证（优先级：低）
```rust
const _: () = {
    assert!(DEFAULT_CONFIDENCE_THRESHOLD > 0.0);
    assert!(DEFAULT_CONFIDENCE_THRESHOLD < 1.0);
    assert!(MAX_KEYPOINTS > 0);
    assert!(MAX_SUBCARRIERS > 0);
};
```
**收益：** 编译期捕获常量配置错误。

#### 建议 2：增强文档示例（优先级：中）
```rust
//! ## Example
//!
//! ```rust
//! use wifi_densepose_core::{CsiFrame, Keypoint, KeypointType, Confidence};
//!
//! # fn main() -> Result<(), Box<dyn std::error::Error>> {
//! let keypoint = Keypoint::new(
//!     KeypointType::Nose,
//!     0.5,
//!     0.3,
//!     Confidence::new(0.95)?,
//! );
//! assert!(keypoint.is_visible());
//! # Ok(())
//! # }
//! ```
```
**收益：** 文档示例实际编译运行，确保代码有效性。

#### 建议 3：添加更多 crate 元数据导出（优先级：低）
```rust
pub const PKG_NAME: &str = env!("CARGO_PKG_NAME");
pub const PKG_DESCRIPTION: &str = env!("CARGO_PKG_DESCRIPTION");
pub const RUSTC_VERSION: &str = env!("RUSTC_VERSION");
```
**收益：** 便于运行时诊断和版本兼容性检查。

#### 建议 4：考虑添加 `log` 特性集成（优先级：低）
```rust
#[cfg(feature = "log")]
pub use log;
```
**收益：** 为下游提供统一的日志门面。

#### 建议 5：no_std 测试（优先级：中）
```bash
# 在 CI 中添加
cargo test --no-default-features
```
**收益：** 确保 no_std 构建实际可用。

### 6.4 架构演进建议

随着项目发展，考虑以下演进方向：

1. **子 crate 拆分**：当某个模块（如 `types`）变得庞大时，可考虑拆分为独立 crate
2. **特性细化**：为不同类型的用户（嵌入式、服务器、研究）提供更细粒度的特性组合
3. **C API 封装**：为与其他语言（Python、C++）集成提供 FFI 层

---

## 附录：公共 API 快速参考

### 重新导出的类型

| 类别 | 类型 |
|------|------|
| 错误 | `CoreError`, `CoreResult`, `SignalError`, `InferenceError`, `StorageError` |
| Trait | `SignalProcessor`, `NeuralInference`, `DataStore` |
| CSI | `CsiFrame`, `CsiMetadata`, `AntennaConfig` |
| 信号 | `ProcessedSignal`, `SignalFeatures`, `FrequencyBand` |
| 姿态 | `PoseEstimate`, `PersonPose`, `Keypoint`, `KeypointType` |
| 通用 | `Confidence`, `Timestamp`, `FrameId`, `DeviceId`, `BoundingBox` |

### 常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `VERSION` | 动态 | crate 版本 |
| `MAX_KEYPOINTS` | 17 | COCO 格式 |
| `MAX_SUBCARRIERS` | 256 | WiFi CSI 上限 |
| `DEFAULT_CONFIDENCE_THRESHOLD` | 0.5 | 置信度阈值 |
