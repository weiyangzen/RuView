# error.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`error.rs` 是 `wifi-densepose-nn` crate 的**错误处理基础设施模块**，定义了神经网络推理相关的所有错误类型和结果别名。该模块采用 Rust 的 `thiserror` 宏实现标准化的错误处理模式。

### 1.2 设计目标
1. **统一错误类型**：为整个 crate 提供一致的错误表示
2. **可组合性**：支持 `?` 操作符的错误传播
3. **可调试性**：提供详细的错误上下文信息
4. **外部兼容性**：与标准库错误类型无缝集成

### 1.3 使用场景
- **模型加载失败**：ONNX 文件损坏或格式不兼容
- **推理错误**：输入维度不匹配、运行时异常
- **配置验证**：无效的网络架构参数
- **张量操作**：形状不匹配、数据类型错误
- **后端不可用**：ONNX Runtime 未安装或 GPU 驱动问题

---

## 2. 功能点目的

### 2.1 错误类型枚举

| 错误变体 | 用途 | 典型触发场景 |
|---------|------|-------------|
| `Config` | 配置验证错误 | `DensePoseConfig::validate()` 失败 |
| `ModelLoad` | 模型加载错误 | ONNX 文件不存在或格式错误 |
| `Inference` | 推理执行错误 | 前向传播过程中出现异常 |
| `ShapeMismatch` | 张量形状不匹配 | 输入/输出维度不符合预期 |
| `InvalidInput` | 无效输入 | 空张量、NaN 值、负维度 |
| `BackendUnavailable` | 后端不可用 | ONNX Runtime 未安装 |
| `OnnxRuntime` | ONNX 运行时错误 | `ort::Error` 的包装 |
| `Io` | IO 错误 | 文件读写失败 |
| `Serialization` | 序列化错误 | JSON 解析失败 |
| `TensorOp` | 张量操作错误 | 不支持的运算、维度溢出 |
| `Unsupported` | 不支持的操作 | 未实现的功能调用 |

### 2.2 结果类型别名
```rust
pub type NnResult<T> = Result<T, NnError>;
```
提供简洁的结果类型，在整个 crate 中统一使用。

### 2.3 辅助构造函数

| 方法 | 用途 | 示例 |
|------|------|------|
| `NnError::config(msg)` | 创建配置错误 | `NnError::config("input_channels must be positive")` |
| `NnError::model_load(msg)` | 创建模型加载错误 | `NnError::model_load("File not found")` |
| `NnError::inference(msg)` | 创建推理错误 | `NnError::inference("No model weights loaded")` |
| `NnError::shape_mismatch(exp, act)` | 创建形状错误 | `NnError::shape_mismatch(vec![1,3,224,224], vec![1,4,224,224])` |
| `NnError::invalid_input(msg)` | 创建输入错误 | `NnError::invalid_input("Empty tensor")` |
| `NnError::tensor_op(msg)` | 创建张量错误 | `NnError::tensor_op("Cannot convert to 4D array")` |

---

## 3. 具体技术实现

### 3.1 错误枚举定义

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
    ShapeMismatch {
        expected: Vec<usize>,
        actual: Vec<usize>,
    },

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

### 3.2 关键特性分析

#### 3.2.1 thiserror 宏展开
`#[derive(Error)]` 宏自动生成：
- `std::fmt::Display` 实现（基于 `#[error("...")]` 属性）
- `std::error::Error` trait 实现
- 自动 `From` 转换（基于 `#[from]` 属性）

#### 3.2.2 条件编译特性
```rust
#[cfg(feature = "onnx")]
#[error("ONNX Runtime error: {0}")]
OnnxRuntime(#[from] ort::Error),
```
- 仅在启用 `onnx` feature 时编译
- 自动实现 `From<ort::Error> for NnError`

### 3.3 辅助实现

```rust
impl NnError {
    /// 创建配置错误
    pub fn config<S: Into<String>>(msg: S) -> Self {
        NnError::Config(msg.into())
    }

    /// 创建模型加载错误
    pub fn model_load<S: Into<String>>(msg: S) -> Self {
        NnError::ModelLoad(msg.into())
    }

    /// 创建推理错误
    pub fn inference<S: Into<String>>(msg: S) -> Self {
        NnError::Inference(msg.into())
    }

    /// 创建形状不匹配错误
    pub fn shape_mismatch(expected: Vec<usize>, actual: Vec<usize>) -> Self {
        NnError::ShapeMismatch { expected, actual }
    }

    /// 创建无效输入错误
    pub fn invalid_input<S: Into<String>>(msg: S) -> Self {
        NnError::InvalidInput(msg.into())
    }

    /// 创建张量操作错误
    pub fn tensor_op<S: Into<String>>(msg: S) -> Self {
        NnError::TensorOp(msg.into())
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部使用方
| 使用方 | 路径 | 使用方式 |
|-------|------|---------|
| `densepose.rs` | `validate_input()`, `forward()` | `NnError::shape_mismatch()`, `NnError::inference()` |
| `tensor.rs` | `as_array4()`, `softmax()` | `NnError::tensor_op()` |
| `onnx.rs` | `from_file()`, `run()` | `NnError::model_load()`, `NnError::inference()` |
| `inference.rs` | `run_single()` | `NnError::inference()` |
| `translator.rs` | `validate()`, `forward()` | `NnError::config()`, `NnError::inference()` |

### 4.2 外部使用方
| 使用方 | 路径 | 用途 |
|-------|------|------|
| `wifi-densepose-mat` | `ml/mod.rs` | `MlError::NeuralNetwork(#[from] wifi_densepose_nn::NnError)` |

### 4.3 代码路径
```
error.rs
├── NnResult<T> 类型别名              [行 6]
├── NnError 枚举定义                   [行 9-60]
│   ├── Config                         [行 11-13]
│   ├── ModelLoad                      [行 15-17]
│   ├── Inference                      [行 19-21]
│   ├── ShapeMismatch                  [行 23-30]
│   ├── InvalidInput                   [行 32-34]
│   ├── BackendUnavailable             [行 36-38]
│   ├── OnnxRuntime (cfg onnx)         [行 40-43]
│   ├── Io                             [行 45-47]
│   ├── Serialization                  [行 49-51]
│   ├── TensorOp                       [行 53-55]
│   └── Unsupported                    [行 57-59]
└── NnError 辅助方法实现               [行 62-92]
    ├── config()                       [行 63-66]
    ├── model_load()                   [行 68-71]
    ├── inference()                    [行 73-76]
    ├── shape_mismatch()               [行 78-81]
    ├── invalid_input()                [行 83-86]
    └── tensor_op()                    [行 88-91]
```

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖
| Crate | 用途 | 特征 |
|-------|------|------|
| `thiserror` | 错误宏派生 | `#[derive(Error)]` |
| `ort` | ONNX 错误源 | 条件编译（feature = "onnx"） |
| `std::io` | IO 错误源 | 标准库 |
| `serde_json` | 序列化错误源 | 标准库 |

### 5.2 错误转换链
```
ort::Error 
    │
    ▼ (#[from])
NnError::OnnxRuntime
    │
    ▼ (MlError::NeuralNetwork(#[from] NnError))
wifi_densepose_mat::MlError
```

### 5.3 与 MlError 的关系
```rust
// wifi-densepose-mat/src/ml/mod.rs
#[derive(Debug, Error)]
pub enum MlError {
    #[error("Neural network error: {0}")]
    NeuralNetwork(#[from] wifi_densepose_nn::NnError),
    // ...
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 错误信息粒度
| 风险 | 说明 | 影响 |
|------|------|------|
| 字符串消息缺乏结构化 | 错误信息是纯字符串，难以程序化解析 | 日志分析和监控困难 |
| 无错误代码 | 没有标准化的错误代码体系 | API 错误处理不够精确 |
| 缺乏堆栈跟踪 | 未集成 `backtrace` | 调试复杂错误场景困难 |

#### 6.1.2 边界情况
| 边界 | 说明 |
|------|------|
| ShapeMismatch 的 expected 可能含 0 | `vec![0, 256, 0, 0]` 表示通配符维度，但不够明确 |
| 长错误消息 | 大维度的 shape_mismatch 可能产生很长的错误信息 |
| 嵌套错误丢失 | `#[from]` 转换可能丢失原始错误的上下文 |

### 6.2 改进建议

#### 6.2.1 添加错误代码
```rust
#[derive(Error, Debug, Clone, Copy, PartialEq, Eq)]
pub enum NnErrorCode {
    ConfigInvalid = 1000,
    ModelLoadFailed = 2000,
    InferenceFailed = 3000,
    ShapeMismatch = 4000,
    // ...
}

#[derive(Error, Debug)]
pub enum NnError {
    #[error("[{code}] {message}")]
    Config {
        code: NnErrorCode,
        message: String,
    },
}
```

#### 6.2.2 集成 Backtrace
```rust
use std::backtrace::Backtrace;

#[derive(Error, Debug)]
pub enum NnError {
    #[error("Inference failed: {message}")]
    Inference {
        message: String,
        backtrace: Backtrace,
    },
}
```

#### 6.2.3 结构化 ShapeMismatch
```rust
#[derive(Debug, Clone)]
pub struct ShapeInfo {
    pub dims: Vec<usize>,
    pub dynamic_dims: Vec<usize>, // 哪些维度是动态的（通配符）
}

#[error("Shape mismatch: expected {expected:?}, got {actual:?}")]
ShapeMismatch {
    expected: ShapeInfo,
    actual: ShapeInfo,
},
```

#### 6.2.4 添加错误上下文
```rust
use tracing::Span;

pub struct NnErrorContext {
    pub operation: &'static str,
    pub span: Span,
    pub source: Option<Box<dyn std::error::Error>>,
}
```

### 6.3 测试建议
当前模块无测试代码，建议添加：
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_error_display() {
        let err = NnError::config("test");
        assert_eq!(err.to_string(), "Configuration error: test");
    }

    #[test]
    fn test_shape_mismatch() {
        let err = NnError::shape_mismatch(
            vec![1, 3, 224, 224],
            vec![1, 4, 224, 224],
        );
        assert!(err.to_string().contains("Shape mismatch"));
    }

    #[test]
    fn test_from_io_error() {
        let io_err = std::io::Error::new(std::io::ErrorKind::NotFound, "file");
        let nn_err: NnError = io_err.into();
        assert!(matches!(nn_err, NnError::Io(_)));
    }
}
```

### 6.4 与 anyhow 的对比
当前使用 `thiserror`，适合库开发。如果应用场景需要更灵活的错误处理，可考虑：
```rust
// 在应用层使用 anyhow
use anyhow::Result;

pub fn application_code() -> Result<()> {
    let result = neural_network_inference()?; // NnError 自动转换为 anyhow::Error
    Ok(())
}
```
