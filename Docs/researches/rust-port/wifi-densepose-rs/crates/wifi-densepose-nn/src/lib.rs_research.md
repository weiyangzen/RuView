# lib.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`lib.rs` 是 `wifi-densepose-nn` crate 的**库入口文件**，承担以下核心职责：
1. **模块组织**：声明和导出所有子模块
2. **公共 API 定义**：定义 crate 对外暴露的接口
3. **文档入口**：提供 crate 级别的文档和示例
4. **预导入模块**：提供 `prelude` 模块简化导入
5. **常量定义**：定义 crate 级别的共享常量

### 1.2 架构地位
```
wifi-densepose-nn crate
│
├── lib.rs (入口/组织层)
│   ├── pub mod densepose
│   ├── pub mod error
│   ├── pub mod inference
│   ├── pub mod onnx (cfg feature)
│   ├── pub mod tensor
│   └── pub mod translator
│
└── 外部使用者
    ├── wifi-densepose-mat (废墟检测)
    ├── benches (性能测试)
    └── examples (使用示例)
```

### 1.3 设计哲学
1. **显式导出**：所有公共 API 必须通过 `pub use` 显式导出
2. **条件编译**：ONNX 支持通过 feature flag 控制
3. **预导入便利**：`prelude` 模块提供一站式导入
4. **文档优先**：详细的模块级文档和代码示例

---

## 2. 功能点目的

### 2.1 模块声明与导出

| 模块 | 声明方式 | 导出内容 | 条件编译 |
|------|---------|---------|---------|
| `densepose` | `pub mod` | DensePose 预测头 | 无 |
| `error` | `pub mod` | 错误类型 | 无 |
| `inference` | `pub mod` | 推理引擎 | 无 |
| `onnx` | `#[cfg(feature = "onnx")]` | ONNX 后端 | `feature = "onnx"` |
| `tensor` | `pub mod` | 张量类型 | 无 |
| `translator` | `pub mod` | 模态转换器 | 无 |

### 2.2 公共 API 导出

```rust
// 核心类型重导出
pub use densepose::{DensePoseConfig, DensePoseHead, DensePoseOutput};
pub use error::{NnError, NnResult};
pub use inference::{Backend, InferenceEngine, InferenceOptions};
#[cfg(feature = "onnx")]
pub use onnx::{OnnxBackend, OnnxSession};
pub use tensor::{Tensor, TensorShape};
pub use translator::{ModalityTranslator, TranslatorConfig, TranslatorOutput};
```

### 2.3 Prelude 模块

```rust
pub mod prelude {
    pub use crate::densepose::{DensePoseConfig, DensePoseHead, DensePoseOutput};
    pub use crate::error::{NnError, NnResult};
    pub use crate::inference::{Backend, InferenceEngine, InferenceOptions};
    #[cfg(feature = "onnx")]
    pub use crate::onnx::{OnnxBackend, OnnxSession};
    pub use crate::tensor::{Tensor, TensorShape};
    pub use crate::translator::{ModalityTranslator, TranslatorConfig, TranslatorOutput};
}
```

用途：
```rust
// 简化导入
use wifi_densepose_nn::prelude::*;

// 替代冗长的单独导入
// use wifi_densepose_nn::{DensePoseConfig, DensePoseHead, ...};
```

### 2.4 常量定义

| 常量 | 值 | 用途 |
|------|-----|------|
| `VERSION` | `env!("CARGO_PKG_VERSION")` | crate 版本号 |
| `NUM_BODY_PARTS` | `24` | DensePose 人体部位数 |
| `NUM_UV_COORDINATES` | `2` | UV 坐标维度（U 和 V） |
| `DEFAULT_HIDDEN_CHANNELS` | `&[256, 128, 64]` | 默认隐藏层通道配置 |

---

## 3. 具体技术实现

### 3.1 编译器指令

```rust
#![warn(missing_docs)]                    // 警告缺失文档
#![warn(rustdoc::missing_doc_code_examples)] // 警告缺失代码示例
#![deny(unsafe_code)]                     // 禁止 unsafe 代码
```

### 3.2 条件编译

```rust
#[cfg(feature = "onnx")]
pub mod onnx;
```

- 仅在启用 `onnx` feature 时编译 `onnx` 模块
- 对应的导出也使用 `#[cfg(feature = "onnx")]`

### 3.3 文档结构

```rust
//! # WiFi-DensePose Neural Network Crate
//!
//! This crate provides neural network inference capabilities for the WiFi-DensePose
//! pose estimation system. It supports multiple backends including ONNX Runtime,
//! tch-rs (PyTorch), and Candle for flexible deployment.
//!
//! ## Features
//!
//! - **DensePose Head**: Body part segmentation and UV coordinate regression
//! - **Modality Translator**: CSI to visual feature space translation
//! - **Multi-Backend Support**: ONNX, PyTorch (tch), and Candle backends
//! - **Inference Optimization**: Batching, GPU acceleration, and model caching
//!
//! ## Example
//!
//! ```rust,ignore
//! use wifi_densepose_nn::{InferenceEngine, DensePoseConfig, OnnxBackend};
//!
//! // Create inference engine with ONNX backend
//! let config = DensePoseConfig::default();
//! let backend = OnnxBackend::from_file("model.onnx")?;
//! let engine = InferenceEngine::new(backend, config)?;
//!
//! // Run inference
//! let input = ndarray::Array4::zeros((1, 256, 64, 64));
//! let output = engine.infer(&input)?;
//! ```
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
lib.rs
├── densepose.rs
│   ├── error.rs (NnError, NnResult)
│   └── tensor.rs (Tensor, TensorShape)
├── error.rs (无内部依赖)
├── inference.rs
│   ├── error.rs
│   ├── tensor.rs
│   ├── densepose.rs (DensePoseOutput)
│   └── translator.rs (TranslatorConfig)
├── onnx.rs (条件编译)
│   ├── error.rs
│   ├── inference.rs (Backend, InferenceOptions)
│   └── tensor.rs
├── tensor.rs
│   └── error.rs
└── translator.rs
    ├── error.rs
    └── tensor.rs
```

### 4.2 外部调用方
| 调用方 | 路径 | 使用方式 |
|-------|------|---------|
| `inference_bench.rs` | `benches/` | `use wifi_densepose_nn::{...}` |
| `mod.rs` | `wifi-densepose-mat/src/ml/` | `use wifi_densepose_nn::NnError` |
| `vital_signs_classifier.rs` | `wifi-densepose-mat/src/ml/` | `use wifi_densepose_nn::{OnnxBackend, ...}` |
| `debris_model.rs` | `wifi-densepose-mat/src/ml/` | `use wifi_densepose_nn::{OnnxBackend, ...}` |

### 4.3 关键代码路径
```
lib.rs
├── 模块级文档                        [行 1-27]
├── 编译器指令                         [行 29-31]
│   ├── #![warn(missing_docs)]        [行 29]
│   ├── #![warn(rustdoc::missing_doc_code_examples)] [行 30]
│   └── #![deny(unsafe_code)]         [行 31]
├── 模块声明                           [行 33-39]
│   ├── pub mod densepose             [行 33]
│   ├── pub mod error                 [行 34]
│   ├── pub mod inference             [行 35]
│   ├── #[cfg(feature = "onnx")]      [行 36]
│   │   └── pub mod onnx              [行 37]
│   ├── pub mod tensor                [行 38]
│   └── pub mod translator            [行 39]
├── 公共重导出                         [行 41-48]
│   ├── densepose 导出                [行 42]
│   ├── error 导出                    [行 43]
│   ├── inference 导出                [行 44]
│   ├── onnx 条件导出                 [行 45-46]
│   ├── tensor 导出                   [行 47]
│   └── translator 导出               [行 48]
├── prelude 模块                       [行 50-59]
│   └── pub mod prelude               [行 51-59]
└── 常量定义                            [行 61-71]
    ├── VERSION                       [行 62]
    ├── NUM_BODY_PARTS                [行 65]
    ├── NUM_UV_COORDINATES            [行 68]
    └── DEFAULT_HIDDEN_CHANNELS       [行 71]
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 配置

```toml
[features]
default = ["onnx"]
onnx = ["ort"]
tch-backend = ["tch"]
candle-backend = ["candle-core", "candle-nn"]
cuda = ["onnx"]
tensorrt = ["onnx"]
all-backends = ["onnx", "tch-backend", "candle-backend"]
```

### 5.2 Feature 与模块对应关系

| Feature | 影响的模块 | 说明 |
|---------|-----------|------|
| `onnx` | `onnx.rs` | 启用 ONNX Runtime 支持 |
| `tch-backend` | 未来扩展 | PyTorch C++ 后端 |
| `candle-backend` | 未来扩展 | Hugging Face Candle 后端 |
| `cuda` | `onnx.rs` | ONNX CUDA Execution Provider |
| `tensorrt` | `onnx.rs` | ONNX TensorRT Execution Provider |

### 5.3 与 workspace 的关系
```toml
[package]
name = "wifi-densepose-nn"
version.workspace = true
edition.workspace = true
authors.workspace = true
license.workspace = true
repository.workspace = true
documentation.workspace = true
```

从 workspace 继承配置，保持多 crate 项目的一致性。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 API 稳定性
| 风险 | 说明 | 影响 |
|------|------|------|
| 公共导出过多 | 所有子模块类型都直接导出 | 未来重构可能破坏兼容性 |
| 无版本化 API | 缺乏 API 版本控制机制 | 重大变更影响所有用户 |

#### 6.1.2 文档边界
| 边界 | 说明 |
|------|------|
| 示例代码未执行 | ` ```rust,ignore ` 标记的示例不会编译测试 |
| 无 doctests | 缺乏文档测试验证示例正确性 |

### 6.2 改进建议

#### 6.2.1 API 版本控制
```rust
// 添加版本化模块
pub mod v1 {
    pub use crate::densepose::{DensePoseConfig, DensePoseHead};
    // ...
}

pub mod v2 {
    // 未来版本的新 API
}
```

#### 6.2.2 可执行文档示例
```rust
/// ## Example
/// ```
/// use wifi_densepose_nn::DensePoseConfig;
/// let config = DensePoseConfig::default();
/// assert_eq!(config.num_body_parts, 24);
/// ```
```

#### 6.2.3 模块可见性优化
```rust
// 减少公共 API 表面积
mod densepose;
pub use densepose::{DensePoseConfig, DensePoseHead, DensePoseOutput};
// 不导出内部实现细节
```

#### 6.2.4 添加 feature 文档
```rust
//! ## Feature Flags
//!
//! - `onnx` (default): Enable ONNX Runtime backend
//! - `tch-backend`: Enable PyTorch C++ backend
//! - `candle-backend`: Enable Candle backend
//! - `cuda`: Enable CUDA execution provider (requires `onnx`)
//! - `tensorrt`: Enable TensorRT execution provider (requires `onnx`)
```

### 6.3 测试建议
当前 `lib.rs` 无测试代码，建议添加：
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_version() {
        assert!(!VERSION.is_empty());
    }

    #[test]
    fn test_constants() {
        assert_eq!(NUM_BODY_PARTS, 24);
        assert_eq!(NUM_UV_COORDINATES, 2);
        assert_eq!(DEFAULT_HIDDEN_CHANNELS, &[256, 128, 64]);
    }

    #[test]
    fn test_prelude_imports() {
        use prelude::*;
        // 验证所有类型可导入
        let _: DensePoseConfig = DensePoseConfig::default();
    }
}
```

### 6.4 扩展性考虑
1. **新后端支持**：添加新后端时需要在 `lib.rs` 中添加条件编译和导出
2. **新模块添加**：遵循现有模式，在 `lib.rs` 中声明并导出
3. **Feature 管理**：复杂功能应通过 feature flag 控制，避免编译时依赖膨胀
