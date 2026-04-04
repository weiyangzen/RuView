# error.rs 深度研究文档

## 场景与职责

`error.rs` 是 WiFi-DensePose 训练流水线的**错误类型定义中心**，作为所有错误类型的单一事实来源。该模块使用 `thiserror` crate 实现结构化的错误处理，确保错误层次清晰、一致，并支持自动错误转换。

### 核心职责
1. **错误层次定义**：定义训练流水线的完整错误层次结构
2. **错误转换**：通过 `From` trait 实现自动错误转换
3. **上下文丰富**：提供详细的错误上下文（路径、索引、形状等）
4. **便捷构造**：提供辅助方法快速构造错误实例
5. **Result 别名**：提供 `TrainResult<T>` 便捷类型

---

## 功能点目的

### 1. 错误层次结构

```
TrainError (顶层聚合)
├── ConfigError      (配置验证/文件加载)
├── DatasetError     (数据加载/IO/格式)
├── SubcarrierError  (频率轴重采样)
├── JsonError        (JSON 序列化)
├── EmptyDataset     (空数据集)
├── IndexOutOfBounds (索引越界)
├── ShapeMismatch    (张量形状不匹配)
├── TrainingStep     (训练步骤失败)
├── Checkpoint       (Checkpoint 操作失败)
└── NotImplemented   (未实现功能)
```

### 2. TrainError（顶层错误）

```rust
#[derive(Debug, Error)]
pub enum TrainError {
    #[error("Configuration error: {0}")]
    Config(#[from] ConfigError),
    
    #[error("Dataset error: {0}")]
    Dataset(#[from] DatasetError),
    
    #[error("JSON error: {0}")]
    Json(#[from] serde_json::Error),
    
    #[error("Dataset is empty")]
    EmptyDataset,
    
    #[error("Index {index} is out of bounds for dataset of length {len}")]
    IndexOutOfBounds { index: usize, len: usize },
    
    #[error("Shape mismatch: expected {expected:?}, got {actual:?}")]
    ShapeMismatch { expected: Vec<usize>, actual: Vec<usize> },
    
    #[error("Training step failed: {0}")]
    TrainingStep(String),
    
    #[error("Checkpoint error: {message} (path: {path:?})")]
    Checkpoint { message: String, path: PathBuf },
    
    #[error("Not implemented: {0}")]
    NotImplemented(String),
}
```

### 3. ConfigError（配置错误）

| 变体 | 用途 | 字段 |
|------|------|------|
| `InvalidValue` | 字段值无效 | `field: &'static str`, `reason: String` |
| `FileRead` | 文件读取失败 | `path: PathBuf`, `source: std::io::Error` |
| `ParseError` | JSON 解析失败 | `path: PathBuf`, `source: serde_json::Error` |
| `PathNotFound` | 路径不存在 | `path: PathBuf` |

### 4. DatasetError（数据集错误）

| 变体 | 用途 | 字段 |
|------|------|------|
| `DataNotFound` | 数据文件/目录未找到 | `path: PathBuf`, `message: String` |
| `InvalidFormat` | 文件格式错误 | `path: PathBuf`, `message: String` |
| `IoError` | IO 错误 | `path: PathBuf`, `source: std::io::Error` |
| `SubcarrierMismatch` | 子载波数量不匹配 | `path: PathBuf`, `found: usize`, `expected: usize` |
| `IndexOutOfBounds` | 索引越界 | `idx: usize`, `len: usize` |
| `NpyReadError` | NPY 读取错误 | `path: PathBuf`, `message: String` |
| `MetadataError` | 元数据错误 | `subject_id: u32`, `message: String` |
| `Format` | 格式错误（短形式） | `String` |
| `DirectoryNotFound` | 目录未找到 | `path: String` |
| `NoSubjectsFound` | 未找到受试者 | `data_dir: PathBuf`, `requested: Vec<u32>` |
| `Io` | 无路径上下文的 IO 错误 | `std::io::Error` |

### 5. SubcarrierError（子载波错误）

| 变体 | 用途 | 字段 |
|------|------|------|
| `ZeroCount` | 子载波数量为零 | `count: usize` |
| `InputShapeMismatch` | 输入形状不匹配 | `expected_sc: usize`, `actual_sc: usize`, `shape: Vec<usize>` |
| `MethodNotImplemented` | 插值方法未实现 | `method: String` |
| `NopInterpolation` | 无需插值 | `count: usize` |
| `NumericalError` | 数值错误 | `String` |

---

## 具体技术实现

### 1. thiserror 派生宏

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum TrainError {
    #[error("Configuration error: {0}")]
    Config(#[from] ConfigError),
    // ...
}
```

**特性**：
- `#[error("...")]`：定义 Display 格式
- `#[from]`：自动实现 `From<ConfigError> for TrainError`
- `#[source]`：标记底层错误源

### 2. 便捷构造方法

```rust
impl TrainError {
    pub fn training_step<S: Into<String>>(msg: S) -> Self {
        TrainError::TrainingStep(msg.into())
    }
    
    pub fn checkpoint<S: Into<String>>(msg: S, path: impl Into<PathBuf>) -> Self {
        TrainError::Checkpoint { message: msg.into(), path: path.into() }
    }
    
    pub fn not_implemented<S: Into<String>>(msg: S) -> Self {
        TrainError::NotImplemented(msg.into())
    }
    
    pub fn shape_mismatch(expected: Vec<usize>, actual: Vec<usize>) -> Self {
        TrainError::ShapeMismatch { expected, actual }
    }
}
```

### 3. 模块特定错误构造

```rust
impl ConfigError {
    pub fn invalid_value<S: Into<String>>(field: &'static str, reason: S) -> Self {
        ConfigError::InvalidValue { field, reason: reason.into() }
    }
}

impl DatasetError {
    pub fn not_found<S: Into<String>>(path: impl Into<PathBuf>, msg: S) -> Self {
        DatasetError::DataNotFound { path: path.into(), message: msg.into() }
    }
    
    pub fn invalid_format<S: Into<String>>(path: impl Into<PathBuf>, msg: S) -> Self {
        DatasetError::InvalidFormat { path: path.into(), message: msg.into() }
    }
    
    pub fn io_error(path: impl Into<PathBuf>, source: std::io::Error) -> Self {
        DatasetError::IoError { path: path.into(), source }
    }
    
    pub fn subcarrier_mismatch(path: impl Into<PathBuf>, found: usize, expected: usize) -> Self {
        DatasetError::SubcarrierMismatch { path: path.into(), found, expected }
    }
    
    pub fn npy_read<S: Into<String>>(path: impl Into<PathBuf>, msg: S) -> Self {
        DatasetError::NpyReadError { path: path.into(), message: msg.into() }
    }
}

impl SubcarrierError {
    pub fn numerical<S: Into<String>>(msg: S) -> Self {
        SubcarrierError::NumericalError(msg.into())
    }
}
```

### 4. TrainResult 类型别名

```rust
pub type TrainResult<T> = Result<T, TrainError>;
```

提供统一的返回类型，简化函数签名。

---

## 关键代码路径与文件引用

### 内部依赖

```
error.rs
    ├── use thiserror::Error
    ├── use std::path::PathBuf
    └── use serde_json::Error (自动转换)
```

### 外部调用方

| 调用方 | 使用方式 |
|--------|----------|
| `config.rs` | 返回 `ConfigError`，自动转换为 `TrainError` |
| `dataset.rs` | 返回 `DatasetError`，自动转换为 `TrainError` |
| `subcarrier.rs` | 返回 `SubcarrierError` |
| `trainer.rs` | 使用 `TrainResult<T>` 作为返回类型 |
| `lib.rs` | 重新导出所有错误类型 |

### 错误传播路径

```
低层模块错误
    ├── config.rs: ConfigError
    │   └── TrainError::Config
    ├── dataset.rs: DatasetError
    │   └── TrainError::Dataset
    ├── subcarrier.rs: SubcarrierError
    │   └── (需显式转换)
    └── std::io::Error
        └── DatasetError::Io / ConfigError::FileRead

顶层处理
    └── trainer.rs: TrainResult<T>
        └── 用户代码匹配处理
```

---

## 依赖与外部交互

### 直接依赖

| crate | 用途 |
|-------|------|
| `thiserror` | 错误派生宏 |
| `std::path::PathBuf` | 路径上下文 |
| `serde_json` | JSON 错误转换 |

### 错误转换链

```rust
// 自动转换（通过 #[from]）
fn example() -> TrainResult<()> {
    let config = TrainingConfig::from_json(path)?;  // ConfigError -> TrainError
    let sample = dataset.get(0)?;                    // DatasetError -> TrainError
    let data: Value = serde_json::from_str(s)?;     // serde_json::Error -> TrainError
    Ok(())
}
```

---

## 风险、边界与改进建议

### 当前风险

1. **静态字符串限制**：
   - `InvalidValue` 使用 `&'static str` 作为字段名
   - 动态字段名无法支持

2. **路径所有权**：
   - 所有路径使用 `PathBuf`（堆分配）
   - 高频错误创建时分配开销

3. **错误链深度**：
   - 仅支持单级 `#[source]`
   - 复杂错误链可能丢失上下文

4. **SubcarrierError 未集成**：
   - `SubcarrierError` 未在 `TrainError` 中
   - 需要显式转换

### 边界条件

1. **空路径处理**：
   - `PathBuf::from("")` 是有效值
   - 可能在显示时产生歧义

2. **形状向量克隆**：
   - `ShapeMismatch` 克隆整个 Vec
   - 大形状时可能有开销

3. **错误大小**：
   - `TrainError` 包含多个变体
   - 内存占用可能较大（~56 字节）

### 改进建议

1. **集成 SubcarrierError**：
   ```rust
   #[derive(Debug, Error)]
   pub enum TrainError {
       // ...
       #[error("Subcarrier error: {0}")]
       Subcarrier(#[from] SubcarrierError),
   }
   ```

2. **使用 Cow 减少分配**：
   ```rust
   #[error("Invalid value for `{field}`: {reason}")]
   InvalidValue {
       field: Cow<'static, str>,  // 支持 &str 和 String
       reason: Cow<'static, str>,
   },
   ```

3. **添加上下文跟踪**：
   ```rust
   #[derive(Debug, Error)]
   #[error("{message}")]
   pub struct ErrorContext {
       message: String,
       backtrace: Backtrace,  // 需要 nightly 或 backtrace crate
       source: Option<Box<dyn Error>>,
   }
   ```

4. **错误代码系统**：
   ```rust
   pub enum ErrorCode {
       ConfigInvalidValue = 1000,
       ConfigFileNotFound = 1001,
       DatasetNotFound = 2000,
       // ...
   }
   
   impl TrainError {
       pub fn code(&self) -> ErrorCode { ... }
   }
   ```

5. **结构化日志集成**：
   ```rust
   impl TrainError {
       pub fn to_structured(&self) -> serde_json::Value {
           json!({
               "type": self.type_name(),
               "message": self.to_string(),
               "context": self.context(),
           })
       }
   }
   ```

6. **错误恢复建议**：
   ```rust
   pub trait Recoverable {
       fn is_recoverable(&self) -> bool;
       fn suggested_action(&self) -> Option<String>;
   }
   
   impl Recoverable for TrainError {
       fn is_recoverable(&self) -> bool {
           matches!(self, TrainError::Dataset(_) | TrainError::IndexOutOfBounds { .. })
       }
       
       fn suggested_action(&self) -> Option<String> {
           match self {
               TrainError::Dataset(DatasetError::DataNotFound { .. }) => {
                   Some("Check data path configuration".into())
               }
               _ => None,
           }
       }
   }
   ```

### 测试覆盖

当前测试覆盖：
- ❌ 无显式单元测试（通过编译时检查）

建议增加：
- 错误转换测试
- 显示格式测试
- 错误大小测试
- 构造方法测试
