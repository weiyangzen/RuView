# error.rs 深度研究报告

## 1. 场景与职责

`error.rs` 是 WiFi-DensePose 系统的核心错误处理模块，负责定义整个 crate 的错误类型层次结构。该模块采用 Rust 生态中广泛使用的 `thiserror` 库实现自动化的错误 trait 派生，为 CSI 信号处理、神经网络推理和数据存储三大子系统提供统一的错误抽象。

**核心职责：**
- 定义统一的 `CoreError` 顶层错误枚举，作为整个 crate 的公共错误接口
- 为信号处理、推理引擎、存储系统提供专门的错误类型
- 实现错误可恢复性判断，支持系统的容错和重试策略
- 提供便捷的错误构造方法，简化错误创建流程

**设计定位：**
该模块位于架构的最底层，被 `lib.rs`、`traits.rs`、`types.rs` 等核心模块依赖，是系统错误处理的基础设施。

---

## 2. 功能点目的

### 2.1 CoreResult<T> - 统一结果类型
```rust
pub type CoreResult<T> = Result<T, CoreError>;
```
**目的：** 为整个 crate 提供统一的结果类型别名，简化函数签名，确保错误处理的一致性。

### 2.2 CoreError - 顶层错误枚举
**目的：** 作为系统所有错误的统一封装，支持从子系统错误自动转换。

**包含的错误变体：**
| 变体 | 用途 | 可恢复性 |
|------|------|----------|
| `Signal` | 信号处理错误包装 | 委托给 `SignalError` |
| `Inference` | 推理引擎错误包装 | 委托给 `InferenceError` |
| `Storage` | 存储系统错误包装 | 委托给 `StorageError` |
| `Configuration` | 配置参数错误 | 不可恢复 |
| `Validation` | 输入数据验证失败 | 不可恢复 |
| `NotFound` | 资源查找失败 | 不可恢复 |
| `Timeout` | 操作超时 | **可恢复** |
| `InvalidState` | 状态机错误 | 不可恢复 |
| `Internal` | 内部逻辑错误 | 不可恢复 |

### 2.3 SignalError - 信号处理错误
**目的：** 精确描述 CSI 信号处理过程中的各类故障。

**关键错误场景：**
- `InvalidSubcarrierCount`: 子载波数量不匹配（硬件配置变更或数据损坏）
- `InvalidAntennaConfig`: 天线配置错误（MIMO 配置异常）
- `AmplitudeOutOfRange`: 信号幅度异常（可能表示干扰或硬件故障）
- `PhaseUnwrapFailed`: 相位解包裹失败（影响后续角度估计）
- `FftFailed`: FFT 运算失败（通常由无效输入引起）
- `LowSignalQuality`: 信号质量过低（SNR 低于阈值，**可恢复**）
- `InsufficientSamples`: 样本不足（**可恢复**，可等待更多数据）

### 2.4 InferenceError - 神经网络推理错误
**目的：** 覆盖模型加载、推理执行、输出解析的全生命周期错误。

**关键错误场景：**
- `ModelLoadFailed`: 模型文件不存在或格式损坏
- `InputShapeMismatch`/`OutputShapeMismatch`: 张量维度不匹配（通常由预处理错误引起）
- `GpuError`: GPU 内存不足或驱动问题（**可恢复**，可回退到 CPU）
- `InferenceFailed`: 推理执行失败（**可恢复**，可能是临时资源问题）
- `QuantizationError`: 模型量化失败
- `InvalidBatchSize`: 批处理大小超过限制

### 2.5 StorageError - 数据存储错误
**目的：** 处理数据库连接、查询执行、数据序列化的各类故障。

**关键错误场景：**
- `ConnectionFailed`: 数据库连接失败（**可恢复**，可重试）
- `QueryFailed`: SQL 执行失败（**可恢复**）
- `RecordNotFound`: 记录不存在
- `DuplicateKey`: 主键/唯一键冲突
- `CapacityExceeded`: 存储容量超限
- `TransactionError`: 事务失败（**可恢复**）

---

## 3. 具体技术实现

### 3.1 错误层次结构设计

```
CoreError (顶层统一接口)
├── Signal(SignalError)      ← 信号处理子系统
├── Inference(InferenceError) ← 推理引擎子系统
├── Storage(StorageError)    ← 存储子系统
└── 其他独立错误变体...
```

**技术实现：** 使用 `#[from]` 属性自动实现 `From` trait 转换：
```rust
#[error("Signal processing error: {0}")]
Signal(#[from] SignalError),
```

### 3.2 可恢复性判断机制

每个错误类型实现 `is_recoverable()` 方法，返回布尔值指示错误是否可以通过重试恢复：

```rust
pub fn is_recoverable(&self) -> bool {
    match self {
        Self::Signal(e) => e.is_recoverable(),
        Self::Inference(e) => e.is_recoverable(),
        Self::Storage(e) => e.is_recoverable(),
        Self::Timeout { .. } => true,  // 超时总是可重试
        _ => false,
    }
}
```

**可恢复性策略：**
- **可恢复错误**：临时性故障，如网络超时、GPU 内存不足、信号质量低、样本不足
- **不可恢复错误**：逻辑错误、配置错误、数据损坏，需要人工干预或代码修复

### 3.3 错误构造辅助方法

为每个独立错误变体提供工厂方法，简化错误创建：

```rust
impl CoreError {
    pub fn configuration(message: impl Into<String>) -> Self
    pub fn validation(message: impl Into<String>) -> Self
    pub fn not_found(resource_type: &'static str, id: impl Into<String>) -> Self
    pub fn timeout(operation: impl Into<String>, duration_ms: u64) -> Self
    pub fn invalid_state(expected: impl Into<String>, actual: impl Into<String>) -> Self
    pub fn internal(message: impl Into<String>) -> Self
}
```

**设计优势：**
- 使用 `impl Into<String>` 接受多种字符串类型（`&str`、`String`、`Cow` 等）
- `#[must_use]` 属性确保错误不会被意外忽略

### 3.4 thiserror 宏应用

```rust
#[derive(Error, Debug)]
#[non_exhaustive]  // 防止外部 exhaustive match，允许未来扩展
pub enum CoreError {
    #[error("Signal processing error: {0}")]
    Signal(#[from] SignalError),
    // ...
}
```

**`#[non_exhaustive]` 的作用：**
- 强制外部代码使用通配符匹配 `_`
- 允许 crate 未来添加新的错误变体而不破坏向后兼容性

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
error.rs
    ↑ 被依赖
lib.rs (pub use error::...)
    ↑ 被依赖
traits.rs (use crate::error::{CoreResult, ...})
types.rs (use crate::error::{CoreError, CoreResult})
```

### 4.2 关键代码路径

**路径 1：错误创建与传播**
```
业务代码 → CoreError::validation("...") → 返回 CoreResult<T>
       → 调用方使用 ? 操作符传播
```

**路径 2：子系统错误转换**
```
SignalError::LowSignalQuality { ... }  // 在信号处理模块创建
    ↓ #[from] 自动转换
CoreError::Signal(SignalError::LowSignalQuality { ... })
    ↓ 调用 is_recoverable()
true (可恢复，可重试)
```

**路径 3：错误显示**
```
err.to_string()  // 调用 Display trait
    ↓ thiserror 生成的实现
"Signal processing error: Signal quality too low: SNR 5.00 dB below threshold 10.00 dB"
```

### 4.3 测试覆盖

位于文件末尾的 `#[cfg(test)]` 模块包含：
- `test_core_error_display`: 验证错误显示格式
- `test_signal_error_recoverable`: 验证可恢复性判断
- `test_error_conversion`: 验证 `From` trait 转换
- `test_not_found_error`: 验证资源查找错误构造
- `test_timeout_error`: 验证超时错误构造

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本要求 |
|------|------|----------|
| `thiserror` | 自动派生 Error trait | ^1.0 |

### 5.2 内部模块交互

**被以下模块使用：**
- `lib.rs`: 重新导出所有错误类型
- `traits.rs`: 作为 trait 方法的返回错误类型
- `types.rs`: `Confidence::new()` 返回 `CoreResult<Self>`

**使用示例（来自 types.rs）：**
```rust
pub fn new(value: f32) -> CoreResult<Self> {
    if !(0.0..=1.0).contains(&value) {
        return Err(CoreError::validation(format!(
            "Confidence must be in [0.0, 1.0], got {value}"
        )));
    }
    Ok(Self(value))
}
```

### 5.3 跨 crate 边界

作为 `wifi-densepose-core` crate 的公共 API 的一部分，其他 crate 通过以下方式使用：
```rust
use wifi_densepose_core::{CoreError, CoreResult, SignalError, InferenceError, StorageError};
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| 错误信息泄露敏感路径 | 中 | `ModelLoadFailed` 包含完整文件路径，可能泄露系统结构 |
| 缺乏错误链追踪 | 中 | 未使用 `#[backtrace]`，复杂调用链难以定位根因 |
| 可恢复性判断过于简化 | 低 | 某些场景下 `GpuError` 可能实际不可恢复（如驱动损坏） |
| 无错误代码/分类码 | 低 | 不利于程序化错误处理和监控统计 |

### 6.2 边界条件

**已处理的边界：**
- 所有错误类型标记 `#[non_exhaustive]`，保护扩展性
- `is_recoverable()` 使用 `const fn`，编译期优化
- 空字符串消息在显示时不会产生异常

**未处理的边界：**
- 超长错误消息（>10KB）可能影响日志系统
- 特殊字符在错误消息中未进行转义处理

### 6.3 改进建议

#### 建议 1：添加错误分类码（优先级：高）
```rust
#[derive(Debug, Clone, Copy)]
pub enum ErrorCode {
    SignalInvalidSubcarrier = 1001,
    SignalLowQuality = 1002,
    InferenceModelLoadFailed = 2001,
    // ...
}

impl CoreError {
    pub fn code(&self) -> ErrorCode { ... }
}
```
**收益：** 便于监控系统按错误码聚合统计，实现自动告警。

#### 建议 2：集成 tracing 支持（优先级：中）
```rust
#[derive(Error, Debug)]
#[non_exhaustive]
pub enum CoreError {
    #[error("Signal processing error: {0}")]
    #[tracing::instrument]
    Signal(#[from] SignalError),
    // ...
}
```
**收益：** 与 `tracing` 生态集成，支持结构化日志和分布式追踪。

#### 建议 3：添加错误上下文（优先级：中）
```rust
use thiserror::Error;

#[derive(Error, Debug)]
#[error("{context}: {source}")]
pub struct ContextualError {
    context: String,
    #[source]
    source: CoreError,
}
```
**收益：** 在错误传播链中添加上下文信息，便于调试。

#### 建议 4：细化 GPU 错误分类（优先级：低）
```rust
pub enum GpuError {
    OutOfMemory { requested: usize, available: usize },  // 可恢复
    DriverError { code: i32 },                           // 可能不可恢复
    KernelLaunchFailed,                                  // 可恢复
}
```
**收益：** 更精确的可恢复性判断，优化重试策略。

#### 建议 5：添加错误指标导出（优先级：低）
```rust
impl CoreError {
    pub fn to_metrics_label(&self) -> &'static str {
        match self {
            Self::Signal(_) => "signal_error",
            Self::Inference(_) => "inference_error",
            // ...
        }
    }
}
```
**收益：** 便于与 Prometheus 等监控系统集成。

### 6.4 性能考量

- `CoreError` 使用 `String` 存储动态消息，可能产生堆分配
- 在高频错误场景（如每帧信号质量低），建议：
  - 使用 `Arc<str>` 共享错误消息
  - 或添加静态错误缓存池

---

## 附录：错误类型快速参考

| 错误类型 | 主要变体数 | 可恢复变体 | 典型场景 |
|----------|-----------|------------|----------|
| CoreError | 8 | 4 | 通用错误封装 |
| SignalError | 9 | 5 | CSI 信号处理 |
| InferenceError | 8 | 2 | 神经网络推理 |
| StorageError | 8 | 4 | 数据持久化 |
