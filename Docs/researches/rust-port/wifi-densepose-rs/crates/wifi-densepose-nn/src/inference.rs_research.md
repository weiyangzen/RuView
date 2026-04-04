# inference.rs 研究文档

> 文件路径：`rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/src/inference.rs`  
> 所属 Crate：`wifi-densepose-nn`  
> 研究日期：2026-04-05

---

## 一、场景与职责

`inference.rs` 是 `wifi-densepose-nn` crate 的 **推理引擎抽象层**，核心职责包括：

1. **Backend  trait 定义**：为不同神经网络推理后端（ONNX Runtime、Mock、未来可能的 tch/Candle）提供统一接口契约。
2. **InferenceEngine 封装**：基于泛型 `Backend` 实现高性能推理引擎，支持单输入推理、多输入推理、批量推理、性能统计、预热等功能。
3. **WiFiDensePosePipeline 编排**：将 **模态转换器（ModalityTranslator）** 和 **DensePose 头** 串联成端到端流水线，实现 `CSI 输入 → 视觉特征 → DensePose 输出` 的完整推理链路。
4. **EngineBuilder 构造器**：提供流式 API 构建推理引擎，支持 Mock 后端和 ONNX 后端（条件编译）。

该模块是连接底层后端实现（`onnx.rs`）与高层模型模块（`densepose.rs`、`translator.rs`）的桥梁。

---

## 二、功能点目的

| 功能点 | 目的说明 |
|--------|----------|
| `InferenceOptions` | 推理执行参数配置：batch_size、GPU/CPU 选择、线程数、内存限制、优化开关、性能分析开关。支持 serde 序列化。 |
| `Backend` trait | 定义后端必须实现的 10 个方法：名称、可用性检查、输入/输出名查询、形状查询、单/多输入推理、预热、内存统计。要求 `Send + Sync` 以支持多线程/异步。 |
| `MockBackend` | 测试/基准测试专用的模拟后端，不执行实际计算，按预定义形状返回零张量。 |
| `InferenceEngine<B>` | 泛型推理引擎，包装 `Backend` 实现。提供 `infer()`（单输入）、`infer_named()`（多输入）、`infer_batch()`（批量）、异步统计查询。 |
| `InferenceStats` | 推理性能统计：总次数、总耗时、平均/最小/最大/上次耗时，使用 `Arc<RwLock<>>` 支持并发更新。 |
| `WiFiDensePosePipeline<B>` | 端到端流水线：先通过 translator 后端将 CSI 转为视觉特征，再通过 DensePose 后端生成分割和 UV 输出。 |
| `EngineBuilder` | 流式构造器：`new() → cpu()/gpu() → batch_size() → threads() → build_mock()/build_onnx()`。 |

---

## 三、具体技术实现

### 3.1 Backend Trait 契约

```rust
pub trait Backend: Send + Sync {
    fn name(&self) -> &str;
    fn is_available(&self) -> bool;
    fn input_names(&self) -> Vec<String>;
    fn output_names(&self) -> Vec<String>;
    fn input_shape(&self, name: &str) -> Option<TensorShape>;
    fn output_shape(&self, name: &str) -> Option<TensorShape>;
    fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>>;
    fn run_single(&self, input: &Tensor) -> NnResult<Tensor>;  // 默认实现
    fn warmup(&self) -> NnResult<()>;  // 默认空实现
    fn memory_usage(&self) -> usize;   // 默认返回 0
}
```

**关键设计**：`run_single` 和 `warmup` 提供默认实现，降低新后端接入成本。

### 3.2 InferenceEngine 推理流程

```rust
pub fn infer(&self, input: &Tensor) -> NnResult<Tensor> {
    let start = std::time::Instant::now();
    let result = self.backend.run_single(input)?;
    let elapsed_ms = start.elapsed().as_secs_f64() * 1000.0;
    
    // 异步更新统计（best effort）
    let stats = self.stats.clone();
    tokio::spawn(async move {
        let mut stats = stats.write().await;
        stats.record(elapsed_ms);
    });
    
    Ok(result)
}
```

**注意**：统计更新使用 `tokio::spawn` 异步执行，不阻塞推理主路径。但若 tokio runtime 未运行，spawn 的任务不会执行（统计丢失，但推理不受影响）。

### 3.3 WiFiDensePosePipeline 端到端流程

```
CSI Input Tensor
    │
    ▼
translator_backend.run_single(csi_input)
    │
    ▼
Visual Features Tensor
    │
    ▼
densepose_backend.run({"features": visual_features})
    │
    ├──► "segmentation" ──► DensePoseOutput.segmentation
    └──► "uv_coordinates" ──► DensePoseOutput.uv_coordinates
```

**硬编码输出名**：`segmentation` 和 `uv_coordinates` 作为字符串常量硬编码在 `run()` 中，与 `densepose.rs` 的输出语义对应。

### 3.4 EngineBuilder 构建流程

```rust
let engine = EngineBuilder::new()
    .cpu()
    .batch_size(2)
    .threads(4)
    .build_mock();
```

- `build_mock()`：创建固定输入/输出形状的 `MockBackend`。
- `build_onnx()`（条件编译）：需要 `model_path`，调用 `OnnxBackend::from_file()`。

### 3.5 MockBackend 实现

```rust
impl Backend for MockBackend {
    fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
        let mut outputs = HashMap::new();
        for (name, shape) in &self.output_shapes {
            let dims = shape.dims().to_vec();
            if dims.len() == 4 {
                outputs.insert(name.clone(), Tensor::zeros_4d([dims[0], dims[1], dims[2], dims[3]]));
            }
        }
        Ok(outputs)
    }
}
```

**用途**：单元测试、基准测试、CI 流水线中无需真实模型即可验证推理链路。

---

## 四、关键代码路径与文件引用

| 代码路径 | 说明 |
|----------|------|
| `Backend` trait (L97-151) | 核心抽象接口，定义所有后端必须实现的契约。 |
| `MockBackend` (L154-224) | 模拟后端实现，用于测试和基准。 |
| `InferenceEngine::infer()` (L301-318) | 单输入推理 + 异步统计更新。 |
| `InferenceEngine::infer_named()` (L321-331) | 多输入推理，用于需要多个输入张量的模型。 |
| `InferenceEngine::infer_batch()` (L334-336) | 批量推理，迭代调用 `infer()`。 |
| `InferenceStats::record()` (L251-266) | 统计更新逻辑，维护 avg/min/max/last。 |
| `WiFiDensePosePipeline::run()` (L388-415) | 端到端流水线：CSI → 视觉特征 → DensePose。 |
| `EngineBuilder::build_mock()` (L481-487) | 构建 Mock 引擎。 |
| `EngineBuilder::build_onnx()` (L490-498) | 条件编译，构建 ONNX 引擎。 |
| `tests` (L507-569) | 5 个测试：选项构造、Mock 后端、Builder、统计、异步引擎。 |

### 跨文件引用

- **导入**：`densepose.rs` (`DensePoseConfig`, `DensePoseOutput`)、`error.rs` (`NnError`, `NnResult`)、`tensor.rs` (`Tensor`, `TensorShape`)、`translator.rs` (`TranslatorConfig`)。
- **被导入**：`onnx.rs` 的 `OnnxBackend` 实现 `Backend` trait；`lib.rs` 导出 `Backend`, `InferenceEngine`, `InferenceOptions`。
- **Benchmark 使用**：`benches/inference_bench.rs` 使用 `EngineBuilder::build_mock()` 和 `MockBackend` 进行性能基准测试。

---

## 五、依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `crate::densepose` | `DensePoseConfig`, `DensePoseOutput`（流水线输出类型） |
| `crate::error` | `NnError`, `NnResult` |
| `crate::tensor` | `Tensor`, `TensorShape` |
| `crate::translator` | `TranslatorConfig`（流水线配置） |
| `crate::onnx` (条件) | `OnnxBackend`（Builder 构建目标） |

### 5.2 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `serde` | `InferenceOptions` 的序列化/反序列化 |
| `std::collections::HashMap` | 输入/输出张量的键值存储 |
| `std::sync::Arc` | 统计信息的共享所有权 |
| `tokio::sync::RwLock` | 异步读写锁，用于并发统计更新 |
| `tracing` | `#[instrument]` 和 `info!`/`debug!` 日志 |
| `parking_lot` | `onnx.rs` 中 `OnnxBackend` 使用（本模块间接依赖） |

### 5.3 特征门控

- `build_onnx()` 被 `#[cfg(feature = "onnx")]` 保护，确保无 ONNX 依赖时仍可编译。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **tokio runtime 依赖** | 中 | `infer()` 使用 `tokio::spawn` 更新统计，若在未启动 tokio runtime 的同步上下文中调用，spawn 的任务静默丢弃（统计丢失）。 |
| **批量推理非真正并行** | 中 | `infer_batch()` 使用 `iter().map()` 顺序执行，未利用后端可能的批处理能力。 |
| **硬编码输出名** | 中 | `WiFiDensePosePipeline::run()` 硬编码 `"segmentation"` 和 `"uv_coordinates"`，若 ONNX 模型输出名不同则失败。 |
| **warmup() 默认空实现** | 低 | 大多数后端（包括 Mock）的 `warmup()` 为空，ONNX 的 warmup 实现依赖 `input_shapes` 但默认该 HashMap 为空，实际 warmup 可能不执行任何操作。 |
| **无后端自动选择逻辑** | 低 | `EngineBuilder` 需要显式调用 `build_mock()` 或 `build_onnx()`，无运行时自动探测可用后端的逻辑。 |
| **InferStats 的 RwLock 竞争** | 低 | 高并发场景下 `tokio::sync::RwLock` 可能成为瓶颈，可考虑使用原子操作或无锁统计。 |

### 6.2 边界条件

- **Backend 的 Send + Sync 要求**：所有后端实现必须线程安全，限制了一些非线程安全库的直接使用。
- **InferenceEngine 泛型约束**：`B: Backend` 在编译期确定，不支持运行时动态切换后端（需使用 `Box<dyn Backend>` 或枚举封装）。
- **MockBackend 输出维度限制**：仅处理 4D 输出形状，其他维度被忽略。

### 6.3 改进建议

1. **统计收集去耦合**：将 `tokio::spawn` 替换为可选的回调机制或同步统计回退，确保在无 tokio runtime 时仍能收集统计。
2. **真正的批量推理**：为 `Backend` trait 添加 `run_batch()` 方法，允许后端实现利用 GPU 批处理能力。
3. **输出名可配置**：将 `WiFiDensePosePipeline` 中的输出名字段改为可配置，或从后端元数据自动推断。
4. **动态后端分发**：引入 `enum BackendType { Onnx(OnnxBackend), Mock(MockBackend), ... }` 或 `Box<dyn Backend>`，支持运行时后端选择。
5. **无锁统计**：使用 `std::sync::atomic` 或 `crossbeam` 实现无锁的推理统计，降低高并发开销。
6. **预热改进**：`OnnxBackend::warmup()` 应使用真实的输入形状（从模型元数据获取），而非依赖可能为空的 `input_shapes` HashMap。
7. **添加后端健康检查**：为 `Backend` trait 添加 `health_check()` 方法，定期验证后端可用性。

---

## 七、附录：代码规模与测试覆盖

- **代码行数**：569 行（含注释、空行、测试）
- **测试数量**：5 个单元测试 + 1 个异步测试
- **测试覆盖**：选项构造、Mock 后端行为、Builder 链式调用、统计计算、异步引擎推理
- **未覆盖路径**：`WiFiDensePosePipeline::run()`（需真实双后端）、`infer_batch()`（批量路径）、`build_onnx()`（需 ONNX feature + 真实模型）
