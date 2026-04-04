# error.rs 深度研究文档

## 场景与职责

`error.rs` 是 `wifi-densepose-nn` crate 的错误处理基础设施模块，定义了神经网络操作中的所有错误类型和结果别名。该模块采用 Rust 的 `thiserror` 库实现标准化的错误处理模式。

### 核心职责
1. **统一错误类型**：定义神经网络操作可能遇到的所有错误变体
2. **错误转换**：提供从外部错误类型（IO、序列化、ONNX Runtime）的自动转换
3. **便捷构造**：提供辅助方法快速创建特定错误实例
4. **类型别名**：定义 `NnResult<T>` 作为标准结果类型的简写

### 在项目中的位置
```
所有 NN 模块 → error.rs (错误定义)
    ↓
调用方通过 ? 操作符传播错误
```

---

## 功能点目的

### 1. NnResult<T> - 结果类型别名
- **目的**：简化函数签名，统一使用 `NnResult<T>` 代替 `Result<T, NnError>`
- **使用场景**：所有可能失败的神经网络操作

### 2. NnError - 错误枚举
- **目的**：分类和结构化所有可能的错误条件
- **设计原则**：
  - 每个变体包含具体的错误上下文
  - 使用 `#[error("...")]` 提供人类可读的错误信息
  - 支持从外部错误自动转换

### 3. 辅助构造方法
- **目的**：减少错误创建的样板代码
- **方法**：`config()`, `model_load()`, `inference()`, `shape_mismatch()`, `invalid_input()`, `tensor_op()`

---

## 具体技术实现

### 错误类型定义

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

### 关键特性

#### 1. 条件编译支持
- `OnnxRuntime` 错误仅在启用 `onnx` feature 时可用
- 使用 `#[cfg(feature = "onnx")]` 进行条件编译

#### 2. 自动错误转换
```rust
#[error("ONNX Runtime error: {0}")]
OnnxRuntime(#[from] ort::Error),  // 自动从 ort::Error 转换

#[error("IO error: {0}")]
Io(#[from] std::io::Error),       // 自动从 std::io::Error 转换

#[error("Serialization error: {0}")]
Serialization(#[from] serde_json::Error),  // 自动从 serde_json::Error 转换
```

#### 3. 结构化错误数据
```rust
ShapeMismatch { 
    expected: Vec<usize>,  // 明确的字段名
    actual: Vec<usize>, 
},
```

### 辅助方法实现

```rust
impl NnError {
    pub fn config<S: Into<String>>(msg: S) -> Self {
        NnError::Config(msg.into())
    }
    
    pub fn model_load<S: Into<String>>(msg: S) -> Self {
        NnError::ModelLoad(msg.into())
    }
    
    pub fn inference<S: Into<String>>(msg: S) -> Self {
        NnError::Inference(msg.into())
    }
    
    pub fn shape_mismatch(expected: Vec<usize>, actual: Vec<usize>) -> Self {
        NnError::ShapeMismatch { expected, actual }
    }
    
    pub fn invalid_input<S: Into<String>>(msg: S) -> Self {
        NnError::InvalidInput(msg.into())
    }
    
    pub fn tensor_op<S: Into<String>>(msg: S) -> Self {
        NnError::TensorOp(msg.into())
    }
}
```

---

## 关键代码路径与文件引用

### 核心定义路径
| 定义 | 行号 | 描述 |
|------|------|------|
| `NnResult<T>` | 6 | 结果类型别名 |
| `NnError` 枚举 | 9-60 | 错误类型定义 |
| `NnError::config` | 64-66 | 配置错误构造 |
| `NnError::model_load` | 69-71 | 模型加载错误构造 |
| `NnError::inference` | 74-76 | 推理错误构造 |
| `NnError::shape_mismatch` | 79-81 | 形状不匹配错误构造 |
| `NnError::invalid_input` | 84-86 | 无效输入错误构造 |
| `NnError::tensor_op` | 89-91 | 张量操作错误构造 |

### 使用示例（来自其他模块）

```rust
// densepose.rs
return Err(NnError::config("input_channels must be positive"));
return Err(NnError::shape_mismatch(vec![...], actual));

// tensor.rs
return Err(NnError::tensor_op("Cannot convert to 4D array"));

// onnx.rs
.map_err(|e| NnError::model_load(format!("Failed to load model: {}", e)))?
```

---

## 依赖与外部交互

### 外部依赖
| Crate | 用途 |
|-------|------|
| `thiserror::Error` | 派生宏，自动生成 Error trait 实现 |
| `ort::Error` (条件) | ONNX Runtime 错误类型 |
| `std::io::Error` | 标准 IO 错误 |
| `serde_json::Error` | JSON 序列化错误 |

### 调用关系
```
error.rs (根错误定义)
    ↓ 被所有模块使用
    ├── densepose.rs (Config, ShapeMismatch)
    ├── tensor.rs (TensorOp)
    ├── inference.rs (Inference, BackendUnavailable)
    ├── onnx.rs (ModelLoad, OnnxRuntime)
    ├── translator.rs (Config, InvalidInput)
    └── lib.rs (pub use error::{NnError, NnResult})
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 错误信息缺乏结构化
- **问题**：部分错误使用简单字符串，不利于程序化错误处理
- **示例**：`Config(String)` vs `ShapeMismatch { expected, actual }`
- **影响**：调用方难以根据错误类型做出特定响应

#### 2. ONNX 错误条件编译
- **问题**：`OnnxRuntime` 变体仅在启用 `onnx` feature 时存在
- **影响**：代码需要在不同 feature 组合下分别测试

#### 3. 缺少错误链支持
- **问题**：当前实现没有保留错误链（source error）
- **影响**：调试时难以追溯原始错误原因

### 边界条件

| 场景 | 处理 | 建议 |
|------|------|------|
| 空错误消息 | 允许 | 应添加非空检查 |
| 非常大的 shape 向量 | 内存分配 | 考虑使用 SmallVec |
| 特殊字符 | 直接存储 | 可能需要转义处理 |

### 改进建议

#### 高优先级
1. **添加错误代码（Error Codes）**
   ```rust
   pub enum ErrorCode {
       ConfigInvalid = 1000,
       ModelNotFound = 2000,
       InferenceFailed = 3000,
       // ...
   }
   ```

2. **支持错误链**
   ```rust
   #[error("Inference failed: {0}")]
   Inference { 
       msg: String,
       #[source]
       source: Option<Box<dyn Error>>,
   },
   ```

#### 中优先级
3. **添加更多特定错误变体**
   ```rust
   #[error("Dimension mismatch at axis {axis}: expected {expected}, got {actual}")]
   DimensionMismatch { axis: usize, expected: usize, actual: usize },
   
   #[error("Out of memory: requested {requested} bytes, available {available}")]
   OutOfMemory { requested: usize, available: usize },
   ```

4. **实现错误分类方法**
   ```rust
   impl NnError {
       pub fn is_recoverable(&self) -> bool {
           match self {
               NnError::Config(_) => false,
               NnError::Inference(_) => true,
               // ...
           }
       }
   }
   ```

#### 低优先级
5. **添加错误日志集成**
   ```rust
   impl NnError {
       pub fn log(&self) {
           tracing::error!(error = %self, "NN operation failed");
       }
   }
   ```

6. **国际化支持**
   - 使用 `fluent` 或类似库支持多语言错误消息

### 最佳实践建议

#### 错误创建
```rust
// ✅ 推荐：使用辅助方法
return Err(NnError::config("input_channels must be positive"));

// ❌ 避免：直接构造（破坏封装）
return Err(NnError::Config("...".to_string()));
```

#### 错误传播
```rust
// ✅ 推荐：使用 ? 操作符
let session = Session::builder()?.commit_from_file(path)?;

// ✅ 推荐：添加上下文
let session = Session::builder()
    .map_err(|e| NnError::model_load(format!("Failed to create session builder: {}", e)))?;
```

### 测试建议
当前模块没有单元测试，建议添加：
```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_error_display() {
        let err = NnError::config("test error");
        assert_eq!(err.to_string(), "Configuration error: test error");
    }
    
    #[test]
    fn test_shape_mismatch_formatting() {
        let err = NnError::shape_mismatch(vec![1, 2, 3], vec![4, 5, 6]);
        assert!(err.to_string().contains("expected [1, 2, 3]"));
        assert!(err.to_string().contains("got [4, 5, 6]"));
    }
}
```
