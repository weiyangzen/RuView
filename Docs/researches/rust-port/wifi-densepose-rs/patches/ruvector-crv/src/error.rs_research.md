# error.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/error.rs`
- **大小**: 1,065 bytes
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV (Coordinate Remote Viewing) 协议错误类型定义

---

## 场景与职责

### 业务场景
`error.rs` 定义了 ruvector-crv crate 的统一错误处理体系。CRV 是一种结构化的远程观察协议，包含6个阶段的数据采集与分析。在将 CRV 协议映射到 ruvector 向量数据库子系统的过程中，需要一套标准化的错误类型来处理各种边界情况：

1. **数据质量问题**: 维度不匹配、空输入等
2. **协议合规问题**: 无效的阶段编号 (CRV 只有 1-6 阶段)
3. **会话管理问题**: 会话不存在
4. **编码/序列化问题**: 数据转换失败
5. **外部子系统错误**: 注意力机制、GNN、SNN 等组件的错误传递

### 核心职责
- 定义 CRV 特定的错误枚举 `CrvError`
- 提供便捷的类型别名 `CrvResult<T>`
- 实现与外部 crate 错误的自动转换 (`#[from]`)
- 通过 `thiserror` 派生宏提供标准化的错误显示格式

---

## 功能点目的

### 1. CrvError 枚举设计

| 变体 | 目的 | 使用场景 |
|------|------|----------|
| `DimensionMismatch` | 向量维度不匹配 | Stage encoder 输出维度与配置不符 |
| `InvalidStage(u8)` | 无效的阶段编号 | 传入的阶段不在 1-6 范围内 |
| `EmptyInput(String)` | 空输入数据 | 空的 stroke、impressions 等 |
| `SessionNotFound(String)` | 会话不存在 | 操作不存在的 session_id |
| `EncodingError(String)` | 编码失败 | 特征提取或嵌入生成失败 |
| `AttentionError` | 注意力机制错误 | ruvector-attention crate 错误透传 |
| `SerializationError` | 序列化错误 | serde_json 错误透传 |

### 2. 错误转换机制

```rust
#[error("Attention error: {0}")]
AttentionError(#[from] ruvector_attention::AttentionError),

#[error("Serialization error: {0}")]
SerializationError(#[from] serde_json::Error),
```

使用 `#[from]` 属性实现自动错误转换，允许 `?` 操作符直接传递外部错误。

---

## 具体技术实现

### 数据结构

```rust
/// CRV-specific errors.
#[derive(Debug, Error)]
pub enum CrvError {
    // ... 变体定义
}

/// Result type alias for CRV operations.
pub type CrvResult<T> = Result<T, CrvError>;
```

### 依赖

```toml
[dependencies]
thiserror = "1.0"
serde_json = "1.0"
ruvector-attention = "0.1.31"
```

### 关键代码路径

1. **错误创建**: 各 stage encoder 在验证输入时创建具体错误
   - `stage_i.rs:88-90` - EmptyInput for empty stroke
   - `stage_i.rs:208-212` - DimensionMismatch for wrong embedding size
   - `session.rs:99-104` - EncodingError for duplicate session

2. **错误传播**: 使用 `?` 操作符自动转换外部错误
   - `stage_ii.rs:128` - AttentionError from ruvector_attention
   - `types.rs` - SerializationError from serde_json

3. **错误处理**: 调用方通过 `match` 或 `if let` 处理特定错误
   - `session.rs:595` - 测试用例验证重复会话错误
   - `session.rs:610-611` - 测试用例验证会话不存在错误

---

## 关键代码路径与文件引用

### 内部引用

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `lib.rs` | `pub use error::{CrvError, CrvResult};` | 公开导出错误类型 |
| `session.rs` | `use crate::error::{CrvError, CrvResult};` | 会话管理错误处理 |
| `stage_i.rs` | `use crate::error::{CrvError, CrvResult};` | Stage I 编码错误 |
| `stage_ii.rs` | `use crate::error::{CrvError, CrvResult};` | Stage II 编码错误 |
| `stage_iii.rs` | `use crate::error::{CrvError, CrvResult};` | Stage III 编码错误 |
| `stage_iv.rs` | `use crate::error::CrvResult;` | Stage IV 编码错误 |
| `stage_v.rs` | `use crate::error::{CrvError, CrvResult};` | Stage V 查询错误 |
| `stage_vi.rs` | `use crate::error::{CrvError, CrvResult};` | Stage VI 分区错误 |

### 外部依赖

| Crate | 类型 | 用途 |
|-------|------|------|
| `thiserror` | 派生宏 | 简化 Error trait 实现 |
| `ruvector-attention` | 外部错误源 | Stage II 多注意力头错误 |
| `serde_json` | 外部错误源 | JSON 序列化错误 |

---

## 依赖与外部交互

### 编译时依赖

```rust
use thiserror::Error;
```

- `thiserror` 是编译时依赖，用于派生 `std::error::Error` trait
- 提供自动的 `Display`、`From` 等实现

### 运行时交互

| 外部 Crate | 交互方式 | 场景 |
|------------|----------|------|
| ruvector-attention | 错误透传 | Stage II encoder 调用 MultiHeadAttention 失败 |
| serde_json | 错误透传 | SessionEntry 序列化/反序列化失败 |

---

## 风险、边界与改进建议

### 当前风险

1. **错误信息不够具体**: `EncodingError(String)` 使用通用字符串，难以程序化判断错误类型
2. **缺少错误链**: 没有使用 `#[source]` 捕获底层错误上下文
3. **AOL 检测错误缺失**: Stage IV 的 AOL 检测没有专门的错误类型

### 边界情况

1. **空字符串处理**: `EmptyInput` 接受任意字符串描述，可能导致不一致的错误消息
2. **维度检查**: `DimensionMismatch` 只检查长度，不检查内容有效性
3. **阶段边界**: `InvalidStage` 只检查 1-6 范围，不检查阶段顺序逻辑

### 改进建议

1. **细化错误类型**:
   ```rust
   pub enum CrvError {
       // 现有变体...
       
       /// Stage-specific processing error
       StageError { stage: u8, details: String },
       
       /// AOL contamination detected
       AolContamination { detections: Vec<AOLDetection> },
       
       /// Convergence analysis failed
       ConvergenceError { reason: String },
   }
   ```

2. **添加错误链支持**:
   ```rust
   #[error("Encoding failed: {details}")]
   EncodingError {
       details: String,
       #[source]
       source: Option<Box<dyn std::error::Error + Send + Sync>>,
   }
   ```

3. **添加错误代码**:
   ```rust
   impl CrvError {
       pub fn error_code(&self) -> &'static str {
           match self {
               CrvError::DimensionMismatch { .. } => "CRV-E001",
               CrvError::InvalidStage(_) => "CRV-E002",
               // ...
           }
       }
   }
   ```

4. **添加结构化错误上下文**:
   ```rust
   #[derive(Debug)]
   pub struct ErrorContext {
       pub session_id: Option<String>,
       pub stage: Option<u8>,
       pub timestamp: u64,
   }
   ```

5. **与 tracing 集成**: 添加 `#[tracing::instrument]` 支持，自动记录错误发生时的上下文

### 测试覆盖

当前测试覆盖情况（通过 `lib.rs` 中的测试验证）：
- ✅ 基本错误创建和显示
- ⚠️ 需要添加：错误转换测试
- ⚠️ 需要添加：错误序列化测试
- ⚠️ 需要添加：大规模错误处理性能测试
