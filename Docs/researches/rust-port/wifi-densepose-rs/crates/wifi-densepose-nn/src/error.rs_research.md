# error.rs 研究文档

> 文件路径：`rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/src/error.rs`  
> 所属 Crate：`wifi-densepose-nn`  
> 研究日期：2026-04-05

---

## 一、场景与职责

`error.rs` 是 `wifi-densepose-nn` crate 的 **错误定义中心**，负责为神经网络推理相关的所有操作提供统一的错误类型和便捷的错误构造方法。它是整个 crate 错误处理策略的基石，被所有其他模块（`densepose.rs`、`inference.rs`、`onnx.rs`、`tensor.rs`、`translator.rs`）广泛引用。

该模块采用 Rust 生态中流行的 `thiserror` 宏库，自动生成 `std::error::Error` 和 `std::fmt::Display` 实现，避免了大量样板代码。

---

## 二、功能点目的

| 功能点 | 目的说明 |
|--------|----------|
| `NnResult<T>` | 类型别名 `Result<T, NnError>`，统一 crate 内所有函数的返回类型签名。 |
| `NnError` 枚举 | 定义神经网络子系统可能遇到的 10 类错误，覆盖配置、模型加载、推理、形状、输入、后端、ONNX、IO、序列化、张量操作等维度。 |
| 便捷构造方法 | 为每类错误提供 `NnError::config()`、`NnError::model_load()`、`NnError::inference()` 等关联函数，简化错误创建。 |
| `#[from]` 自动转换 | 通过 `thiserror` 的 `#[from]` 属性，自动实现 `std::io::Error` 和 `serde_json::Error` 到 `NnError` 的转换。 |
| 条件编译 ONNX 错误 | 使用 `#[cfg(feature = "onnx")]` 门控 `OnnxRuntime` 变体，确保无 ONNX 特性时编译通过。 |

---

## 三、具体技术实现

### 3.1 错误类型设计

```rust
#[derive(Error, Debug)]
pub enum NnError {
    #[error("Configuration error: {0}")]
    Config(String),

    #[error("Failed to load model: {0}")]
    ModelLoad(String),

    #[error("Inference failed: {0}")]
    Inference(String),

    #[error("Shape mismatch: expected {expected:?}, got {actual:?}")]
    ShapeMismatch { expected: Vec<usize>, actual: Vec<usize> },

    #[error("Invalid input: {0}")]
    InvalidInput(String),

    #[error("Backend not available: {0}")]
    BackendUnavailable(String),

    #[cfg(feature = "onnx")]
    #[error("ONNX Runtime error: {0}")]
    OnnxRuntime(#[from] ort::Error),

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Serialization error: {0}")]
    Serialization(#[from] serde_json::Error),

    #[error("Tensor operation error: {0}")]
    TensorOp(String),

    #[error("Unsupported operation: {0}")]
    Unsupported(String),
}
```

### 3.2 便捷构造方法实现

```rust
impl NnError {
    pub fn config<S: Into<String>>(msg: S) -> Self { NnError::Config(msg.into()) }
    pub fn model_load<S: Into<String>>(msg: S) -> Self { NnError::ModelLoad(msg.into()) }
    pub fn inference<S: Into<String>>(msg: S) -> Self { NnError::Inference(msg.into()) }
    pub fn shape_mismatch(expected: Vec<usize>, actual: Vec<usize>) -> Self { ... }
    pub fn invalid_input<S: Into<String>>(msg: S) -> Self { NnError::InvalidInput(msg.into()) }
    pub fn tensor_op<S: Into<String>>(msg: S) -> Self { NnError::TensorOp(msg.into()) }
}
```

### 3.3 设计特点

- **结构化 vs 字符串化平衡**：`ShapeMismatch` 使用结构化字段（便于程序化处理），其余变体使用 `String` 消息（便于快速构造和阅读）。
- **自动错误链**：`#[from] ort::Error`、`#[from] std::io::Error`、`#[from] serde_json::Error` 使得 `?` 操作符可以直接传播这些底层错误。
- **无 `#[non_exhaustive]`**：当前未标记 `#[non_exhaustive]`，意味着外部 crate 可以完整 match 所有变体。若未来计划扩展错误类型，建议添加此属性。

---

## 四、关键代码路径与文件引用

| 代码路径 | 说明 |
|----------|------|
| `NnResult<T>` (L6) | 类型别名，被所有模块作为标准返回类型使用。 |
| `NnError::Config` (L12-13) | 配置错误，被 `DensePoseConfig::validate()`、`TranslatorConfig::validate()`、`EngineBuilder::build_onnx()` 使用。 |
| `NnError::ModelLoad` (L16-17) | 模型加载错误，被 `onnx.rs` 的 `OnnxSession::from_file()`、`OnnxSession::from_bytes()`、`load_model_info()` 使用。 |
| `NnError::Inference` (L20-21) | 推理错误，被 `DensePoseHead::forward()`、`ModalityTranslator::forward()`、`OnnxSession::run()`、`WiFiDensePosePipeline::run()` 使用。 |
| `NnError::ShapeMismatch` (L24-30) | 形状不匹配，被 `DensePoseHead::validate_input()`、`ModalityTranslator::validate_input()`、`Tensor::as_array4()` 使用。 |
| `NnError::InvalidInput` (L33-34) | 无效输入，被 `OnnxSession::run()`（缺失输入名）、`ModalityTranslator::decode()`（空特征）使用。 |
| `NnError::BackendUnavailable` (L37-38) | 后端不可用，预留用于多后端切换场景。 |
| `NnError::OnnxRuntime` (L41-43) | 条件编译，仅 `onnx` feature 启用时可用，自动从 `ort::Error` 转换。 |
| `NnError::Io` (L46-47) | IO 错误，自动从 `std::io::Error` 转换。 |
| `NnError::Serialization` (L50-51) | 序列化错误，自动从 `serde_json::Error` 转换。 |
| `NnError::TensorOp` (L54-55) | 张量操作错误，被 `tensor.rs` 中所有激活函数、归约操作使用。 |
| `NnError::Unsupported` (L58-59) | 不支持的操作，当前未在代码中显式使用，预留扩展。 |

### 跨文件引用

- **导出**：`lib.rs` (L43) `pub use error::{NnError, NnResult}`。
- **被引用**：`densepose.rs` (L7)、`inference.rs` (L7)、`onnx.rs` (L6)、`tensor.rs` (L6)、`translator.rs` (L7)。
- **与 core crate 的关系**：`wifi-densepose-core` 有自己的 `CoreError` / `InferenceError` 体系，但 `wifi-densepose-nn` 选择独立定义 `NnError`，避免跨 crate 错误转换的复杂性。两者目前无显式转换实现。

---

## 五、依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `thiserror` | 通过派生宏自动生成 `Error` + `Display` 实现 |
| `ort` (条件) | `#[cfg(feature = "onnx")]` 时，`OnnxRuntime` 变体包装 `ort::Error` |
| `std::io` | `Io` 变体包装 `std::io::Error` |
| `serde_json` | `Serialization` 变体包装 `serde_json::Error` |

### 5.2 Cargo.toml 对应

```toml
[dependencies]
thiserror.workspace = true
serde_json.workspace = true
ort = { workspace = true, optional = true }  # onnx feature
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **错误类型未标记 `#[non_exhaustive]`** | 中 | 外部 crate 可能 exhaustive match 所有变体，未来添加新变体将引发破坏性变更。 |
| **无与 `CoreError` 的转换** | 低 | `wifi-densepose-core` 定义了 `InferenceError`，但 `wifi-densepose-nn` 未实现 `From<NnError> for CoreError`，跨 crate 错误传播需手动转换。 |
| **`Unsupported` 变体未使用** | 低 | 已定义但代码中无引用，可能是预留或遗留。 |
| **缺少 `Send + Sync` 显式保证** | 低 | `thiserror` 自动实现 `Error`，但所有变体内部使用 `String`，天然满足 `Send + Sync`。若未来引入非 `Send` 类型（如原始指针），需重新评估。 |

### 6.2 边界条件

- **ONNX 特性门控**：当 `onnx` feature 未启用时，`ort` crate 不会被编译，`NnError::OnnxRuntime` 变体也不存在。此时 `onnx.rs` 整个模块被 `#[cfg(feature = "onnx")]` 排除。
- **空消息处理**：所有 `String` 变体接受任意字符串，包括空字符串。建议在高层级 API 中确保消息具有描述性。

### 6.3 改进建议

1. **添加 `#[non_exhaustive]`**：为 `NnError` 添加 `#[non_exhaustive]` 属性，保护未来扩展的兼容性。
2. **实现 `From<NnError> for CoreError`**：若 `wifi-densepose-nn` 需要向上层 core crate 返回错误，应实现双向转换或统一错误层级。
3. **细化 `TensorOp` 错误**：当前 `TensorOp(String)` 过于笼统，可考虑细分为 `InvalidShape`、`UnsupportedDtype`、`NonContiguous` 等子类型。
4. **添加错误代码/分类**：为每类错误添加分类标识（如 HTTP 状态码风格的错误码），便于日志分析和监控告警。
5. **移除或利用 `Unsupported`**：若确实不需要，考虑删除以减少 API 表面积；若预留，添加文档说明预期使用场景。

---

## 七、附录：代码规模

- **代码行数**：92 行（含注释、空行）
- **错误变体数**：10 个（含条件编译）
- **便捷构造方法**：6 个
- **测试**：无独立测试（错误类型通过其他模块的测试间接验证）
