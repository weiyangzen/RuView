# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `wifi-densepose-nn` crate 的库根模块，负责组织和暴露 crate 的公共 API。该模块采用 Rust 的标准库结构模式，通过模块声明、重导出和预导入模块来提供清晰的使用接口。

### 核心职责
1. **模块组织**：声明和组织 crate 的所有子模块
2. **公共 API 暴露**：通过 `pub use` 重导出核心类型，简化调用方使用
3. **预导入模块**：提供 `prelude` 模块，方便一次性导入常用类型
4. **文档和示例**：提供 crate 级别的文档和使用示例
5. **编译配置**：设置编译警告和代码安全属性

### 在项目中的位置
```
wifi-densepose-nn crate
    ├── lib.rs (根模块，API 入口)
    ├── densepose.rs
    ├── error.rs
    ├── inference.rs
    ├── onnx.rs (条件编译)
    ├── tensor.rs
    └── translator.rs
```

---

## 功能点目的

### 1. 模块声明（mod）
- **目的**：组织代码结构，控制可见性
- **设计**：
  - `pub mod`：公开模块，外部可访问
  - `#[cfg(feature = "onnx")]`：条件编译，仅在启用 onnx feature 时包含

### 2. 重导出（pub use）
- **目的**：简化调用方的导入路径
- **效果**：调用方可以直接使用 `wifi_densepose_nn::DensePoseConfig` 而非 `wifi_densepose_nn::densepose::DensePoseConfig`

### 3. Prelude 模块
- **目的**：提供常用类型的便捷导入
- **使用方式**：`use wifi_densepose_nn::prelude::*;`

### 4. 编译属性
- **目的**：强制执行代码质量和安全标准
- **属性**：
  - `#![warn(missing_docs)]`：警告缺少文档
  - `#![warn(rustdoc::missing_doc_code_examples)]`：警告缺少文档示例
  - `#![deny(unsafe_code)]`：禁止不安全代码

### 5. 常量定义
- **目的**：定义 crate 级别的共享常量
- **常量**：
  - `VERSION`: 从 Cargo.toml 读取的版本号
  - `NUM_BODY_PARTS`: 人体部位数量（24）
  - `NUM_UV_COORDINATES`: UV 坐标维度（2）
  - `DEFAULT_HIDDEN_CHANNELS`: 默认隐藏层通道配置

---

## 具体技术实现

### 模块结构

```rust
// 编译属性
#![warn(missing_docs)]
#![warn(rustdoc::missing_doc_code_examples)]
#![deny(unsafe_code)]

// 模块声明
pub mod densepose;
pub mod error;
pub mod inference;
#[cfg(feature = "onnx")]
pub mod onnx;
pub mod tensor;
pub mod translator;

// 重导出
pub use densepose::{DensePoseConfig, DensePoseHead, DensePoseOutput};
pub use error::{NnError, NnResult};
pub use inference::{Backend, InferenceEngine, InferenceOptions};
#[cfg(feature = "onnx")]
pub use onnx::{OnnxBackend, OnnxSession};
pub use tensor::{Tensor, TensorShape};
pub use translator::{ModalityTranslator, TranslatorConfig, TranslatorOutput};

// Prelude 模块
pub mod prelude {
    pub use crate::densepose::{DensePoseConfig, DensePoseHead, DensePoseOutput};
    pub use crate::error::{NnError, NnResult};
    pub use crate::inference::{Backend, InferenceEngine, InferenceOptions};
    #[cfg(feature = "onnx")]
    pub use crate::onnx::{OnnxBackend, OnnxSession};
    pub use crate::tensor::{Tensor, TensorShape};
    pub use crate::translator::{ModalityTranslator, TranslatorConfig, TranslatorOutput};
}

// 常量
pub const VERSION: &str = env!("CARGO_PKG_VERSION");
pub const NUM_BODY_PARTS: usize = 24;
pub const NUM_UV_COORDINATES: usize = 2;
pub const DEFAULT_HIDDEN_CHANNELS: &[usize] = &[256, 128, 64];
```

### 条件编译机制

```rust
// 仅在启用 "onnx" feature 时编译 onnx 模块
#[cfg(feature = "onnx")]
pub mod onnx;

// 仅在启用 "onnx" feature 时重导出 onnx 类型
#[cfg(feature = "onnx")]
pub use onnx::{OnnxBackend, OnnxSession};
```

### 文档结构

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

## 关键代码路径与文件引用

### 核心定义路径
| 定义 | 行号 | 描述 |
|------|------|------|
| 编译属性 | 29-31 | 警告和拒绝属性 |
| 模块声明 | 33-39 | 子模块声明 |
| 重导出 | 42-48 | 公共 API 暴露 |
| prelude 模块 | 51-59 | 预导入模块 |
| VERSION | 62 | 版本常量 |
| NUM_BODY_PARTS | 65 | 人体部位数量 |
| NUM_UV_COORDINATES | 68 | UV 坐标维度 |
| DEFAULT_HIDDEN_CHANNELS | 71 | 默认隐藏层通道 |

### 模块依赖图
```
lib.rs
    ├── densepose.rs
    ├── error.rs
    ├── inference.rs
    ├── onnx.rs (条件)
    ├── tensor.rs
    └── translator.rs
```

---

## 依赖与外部交互

### 内部模块
| 模块 | 暴露类型 | 用途 |
|------|----------|------|
| densepose | DensePoseConfig, DensePoseHead, DensePoseOutput | DensePose 预测头 |
| error | NnError, NnResult | 错误处理 |
| inference | Backend, InferenceEngine, InferenceOptions | 推理引擎 |
| onnx | OnnxBackend, OnnxSession | ONNX 后端（条件） |
| tensor | Tensor, TensorShape | 张量抽象 |
| translator | ModalityTranslator, TranslatorConfig, TranslatorOutput | 模态翻译器 |

### 外部调用方
```
lib.rs (公共 API)
    ↓ 被使用
    ├── 其他 crates (通过依赖)
    ├── benches/inference_bench.rs (基准测试)
    └── examples/ (示例代码)
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. API 稳定性
- **问题**：当前重导出所有子模块的公共类型，可能导致 API 泄漏
- **影响**：内部重构可能破坏调用方代码
- **建议**：明确标记稳定 API，考虑使用 `#[doc(hidden)]` 隐藏内部类型

#### 2. 条件编译复杂性
- **问题**：ONNX 相关的导出使用条件编译，调用方代码需要处理不同 feature 组合
- **代码**：行 36-37, 46-47, 56-57
- **影响**：编译错误可能在不同 feature 组合下表现不同

#### 3. 文档示例不完整
- **问题**：文档中的示例使用 `ignore` 属性，不会被测试
- **代码**：行 16-27
- **影响**：示例代码可能过时或错误

#### 4. 常量硬编码
- **问题**：`NUM_BODY_PARTS` 和 `NUM_UV_COORDINATES` 是硬编码常量
- **影响**：不同模型配置可能需要修改源码
- **建议**：考虑从配置文件读取

### 边界条件

| 场景 | 处理 | 建议 |
|------|------|------|
| Feature 组合冲突 | 编译器检查 | 添加 feature 兼容性检查 |
| 模块循环依赖 | 编译器检查 | 保持当前无循环依赖设计 |
| 文档构建失败 | 警告 | 修复文档示例 |

### 改进建议

#### 高优先级
1. **添加 API 版本控制**
   ```rust
   // 使用 semver 进行 API 版本管理
   pub const API_VERSION: (u32, u32, u32) = (1, 0, 0);
   ```

2. **改进文档示例**
   ```rust
   /// ## Example
   /// ```
   /// use wifi_densepose_nn::DensePoseConfig;
   /// let config = DensePoseConfig::default();
   /// ```
   ```

3. **添加 feature 兼容性检查**
   ```rust
   #[cfg(all(feature = "onnx", feature = "candle-backend"))]
   compile_error!("Features 'onnx' and 'candle-backend' cannot be used together");
   ```

#### 中优先级
4. **组织子模块导出**
   ```rust
   // 按功能组织导出
   pub mod densepose {
       pub use crate::densepose::{DensePoseConfig, DensePoseHead, DensePoseOutput};
   }
   ```

5. **添加构建时信息**
   ```rust
   pub const BUILD_INFO: &str = concat!(
       "Version: ", env!("CARGO_PKG_VERSION"),
       ", Built: ", env!("BUILD_DATE"),
       ", Features: ", env!("CARGO_FEATURES"),
   );
   ```

6. **条件编译文档**
   ```rust
   #[cfg(feature = "onnx")]
   #[cfg_attr(docsrs, doc(cfg(feature = "onnx")))]
   pub mod onnx;
   ```

#### 低优先级
7. **添加弃用标记**
   ```rust
   #[deprecated(since = "0.2.0", note = "Use NewType instead")]
   pub type OldType = NewType;
   ```

8. **添加内部特性门控**
   ```rust
   #![cfg_attr(feature = "unstable", feature(specialization))]
   ```

### 最佳实践建议

#### 模块组织
```rust
// ✅ 推荐：清晰的模块层次
pub mod core {
    pub use crate::tensor::Tensor;
    pub use crate::error::NnResult;
}

pub mod backends {
    #[cfg(feature = "onnx")]
    pub use crate::onnx::OnnxBackend;
}
```

#### 重导出策略
```rust
// ✅ 推荐：选择性重导出，避免命名空间污染
pub use densepose::DensePoseConfig;
pub use densepose::DensePoseHead;
// 不导出内部实现细节
// pub use densepose::ConvLayerWeights;  // 保持私有
```

### Cargo.toml 配合
```toml
[features]
default = ["onnx"]
onnx = ["dep:ort"]
tch-backend = ["dep:tch"]
candle-backend = ["dep:candle-core", "dep:candle-nn"]

[package.metadata.docs.rs]
features = ["onnx", "tch-backend", "candle-backend"]
```
