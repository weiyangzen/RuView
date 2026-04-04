# error.rs 研究报告

## 场景与职责

`error.rs` 是 `ruv-neural-core` crate 的统一错误处理模块，定义了整个 `ruv-neural` 工作空间的错误类型层次结构。该模块采用 `thiserror` 宏实现标准化的错误定义，为神经信号处理管道中的各类故障提供结构化、可分类的错误信息。

**核心职责：**
1. 定义顶层错误枚举 `RuvNeuralError`，覆盖所有子系统的错误类型
2. 提供便捷的 `Result<T>` 类型别名
3. 通过 `thiserror` 自动生成 `Display` 和 `Error` trait 实现
4. 支持错误链和上下文传播

## 功能点目的

### 1. RuvNeuralError 枚举
按子系统分类的错误类型，便于错误处理和日志分析：
- **Sensor**: 传感器硬件/模拟错误（校准失败、连接断开等）
- **Signal**: 信号处理错误（滤波器不稳定、频谱计算失败等）
- **Graph**: 图构建错误（无效边、自环、权重非有限等）
- **Mincut**: 最小割计算错误（图不连通、数值溢出等）
- **Embedding**: 嵌入生成错误（降维失败、矩阵奇异等）
- **Memory**: 记忆存储错误（索引失败、容量超限等）
- **Decoder**: 解码器错误（分类失败、模型未加载等）
- **Serialization**: 序列化错误（JSON/RVF 格式错误）
- **Config**: 配置错误（无效参数、缺失字段等）

### 2. 结构化错误变体
对于常见错误模式，提供带数据的结构化变体：
- **DimensionMismatch**: 维度不匹配（期望 vs 实际）
- **ChannelOutOfRange**: 通道索引越界
- **InsufficientData**: 数据样本不足

### 3. Result<T> 类型别名
简化函数签名，统一使用 `Result<T>` 替代 `std::result::Result<T, RuvNeuralError>`。

## 具体技术实现

### 关键数据结构

```rust
// 顶层错误枚举（行 6-43）
#[derive(Error, Debug)]
pub enum RuvNeuralError {
    #[error("Sensor error: {0}")]
    Sensor(String),

    #[error("Signal processing error: {0}")]
    Signal(String),

    #[error("Graph construction error: {0}")]
    Graph(String),

    #[error("Mincut computation error: {0}")]
    Mincut(String),

    #[error("Embedding error: {0}")]
    Embedding(String),

    #[error("Memory error: {0}")]
    Memory(String),

    #[error("Decoder error: {0}")]
    Decoder(String),

    #[error("Serialization error: {0}")]
    Serialization(String),

    #[error("Invalid configuration: {0}")]
    Config(String),

    #[error("Dimension mismatch: expected {expected}, got {got}")]
    DimensionMismatch { expected: usize, got: usize },

    #[error("Channel {channel} out of range (max {max})")]
    ChannelOutOfRange { channel: usize, max: usize },

    #[error("Insufficient data: need {needed} samples, have {have}")]
    InsufficientData { needed: usize, have: usize },
}

// 便捷类型别名（行 45-46）
pub type Result<T> = std::result::Result<T, RuvNeuralError>;
```

### thiserror 宏的使用

`#[derive(Error)]`（行 3, 6）自动实现：
- `std::fmt::Display`: 使用 `#[error("...")]` 格式字符串
- `std::error::Error`: 支持错误链（`source()` 方法）

对于简单变体（如 `Sensor(String)`），`{0}` 引用第一个字段。
对于结构化变体（如 `DimensionMismatch`），`{expected}` 和 `{got}` 引用命名字段。

## 关键代码路径与文件引用

| 功能 | 代码位置 | 说明 |
|------|----------|------|
| RuvNeuralError | 行 6-43 | 错误枚举定义 |
| Result 别名 | 行 45-46 | 便捷类型别名 |

**测试覆盖**（位于 `lib.rs` 行 54-82）：
- `error_display_formatting`: 验证错误消息格式
  - `Sensor` 变体包含 "Sensor error" 前缀
  - `DimensionMismatch` 正确显示期望值和实际值
  - `ChannelOutOfRange` 正确显示通道号和最大值
  - `InsufficientData` 正确显示所需和实际样本数

## 依赖与外部交互

### 内部依赖
- 无（本模块为基础定义）

### 外部依赖
- `thiserror::Error`（行 3）: 提供派生宏，自动生成 `Display` 和 `Error` 实现

### 被依赖情况
- 被所有其他模块广泛使用：
  - `signal.rs`: `MultiChannelTimeSeries::new()` 返回 `Result<Self>`
  - `embedding.rs`: 相似度计算返回 `Result<f64>`
  - `graph.rs`: `validate()` 返回 `Result<()>`
  - `rvf.rs`: I/O 操作返回 `Result<T>`
  - `traits.rs`: 所有 trait 方法返回 `Result<T>`
  - `lib.rs`: 重新导出 `Result` 和 `RuvNeuralError`

## 风险、边界与改进建议

### 潜在风险
1. **错误信息字符串化**: 所有简单变体使用 `String` 承载错误信息，丢失结构化数据
2. **无错误链**: 当前设计未使用 `#[source]` 捕获底层错误，难以追踪根因
3. **静态字符串限制**: 错误消息在编译期确定，难以动态添加上下文
4. **缺乏错误码**: 无机器可读的错误码，不利于程序化错误处理

### 边界情况
1. **大数值显示**: `DimensionMismatch` 中的 `usize` 在极端大值时可能溢出显示
2. **空字符串**: `Sensor("")` 等变体允许空字符串，可能产生无意义的错误信息
3. **多线程安全**: `RuvNeuralError` 实现 `Send + Sync`，但内部 `String` 可能包含非 UTF-8 数据

### 改进建议

1. **添加错误链支持**: 
   ```rust
   #[error("Failed to construct graph")]
   GraphConstruction {
       #[source]
       source: Box<dyn std::error::Error>,
   }
   ```

2. **引入错误码**: 
   ```rust
   pub struct ErrorCode(pub u32);
   
   #[error("[E{code:04}] Sensor error: {message}")]
   Sensor { code: ErrorCode, message: String }
   ```

3. **添加上下文捕获**:
   ```rust
   #[derive(Error, Debug)]
   #[error("At stage {stage}: {inner}")]
   pub struct ContextualError {
       stage: PipelineStage,
       #[source]
       inner: RuvNeuralError,
   }
   ```

4. **细分 Graph 错误**:
   ```rust
   pub enum GraphError {
       SelfLoop { node: usize },
       OutOfBounds { edge: usize, field: &'static str, value: usize, max: usize },
       NonFiniteWeight { edge: usize, weight: f64 },
   }
   ```

5. **添加重试提示**: 对于可能临时失败的错误（如传感器断开），添加 `is_retryable()` 方法

6. **日志级别映射**: 添加 `log_level()` 方法，将错误类型映射到 `log::Level`

7. **支持 no_std**: 当前依赖 `thiserror`（需要 std），考虑为嵌入式目标提供 `no_std` 兼容版本
