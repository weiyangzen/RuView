# onnx.rs 研究文档

> 文件路径：`rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/src/onnx.rs`  
> 所属 Crate：`wifi-densepose-nn`  
> 研究日期：2026-04-05

---

## 一、场景与职责

`onnx.rs` 实现了 `wifi-densepose-nn` crate 的 **ONNX Runtime 后端**，负责将 ONNX 格式模型加载到内存并执行推理。它是该 crate 默认且最重要的推理后端，直接对接 `ort` crate（ONNX Runtime 的 Rust 绑定），支持从文件或内存字节加载模型，并提供符合 `Backend` trait 的统一接口。

该模块是连接预训练 PyTorch/TensorFlow 模型（通过 ONNX 导出）与 Rust 推理系统的桥梁，使得 WiFi-DensePose 可以使用成熟的深度学习框架训练的模型进行部署。

---

## 二、功能点目的

| 功能点 | 目的说明 |
|--------|----------|
| `OnnxSession` | 封装 `ort::session::Session`，管理 ONNX 模型的生命周期，缓存输入/输出名称和形状元数据。 |
| `OnnxSession::from_file()` | 从文件系统加载 `.onnx` 模型，使用 `ort` 2.0 API 的 `Session::builder() → commit_from_file()` 流程。 |
| `OnnxSession::from_bytes()` | 从内存字节加载模型，支持嵌入式场景或网络传输的模型数据。 |
| `OnnxSession::run()` | 执行推理：将 `Tensor` 转换为 `ort::value::Tensor` → 构建输入映射 → 运行 session → 将输出转回 `Tensor`。 |
| `OnnxBackend` | 实现 `Backend` trait 的结构体，内部使用 `Arc<parking_lot::RwLock<OnnxSession>>` 支持并发访问。 |
| `OnnxModelInfo` / `TensorSpec` | 模型元数据结构，用于在不创建完整 session 的情况下 inspect 模型信息（输入/输出规格）。 |
| `load_model_info()` | 轻量级函数，加载模型并提取元数据，用于模型验证和 UI 展示。 |
| `OnnxBackendBuilder` | 流式构造器，支持从文件路径或内存字节构建 ONNX 后端，配置 GPU/CPU、线程数、优化选项。 |

---

## 三、具体技术实现

### 3.1 OnnxSession 结构

```rust
pub struct OnnxSession {
    session: Session,                          // ort 2.0 Session
    input_names: Vec<String>,                  // 输入张量名称列表
    output_names: Vec<String>,                 // 输出张量名称列表
    input_shapes: HashMap<String, TensorShape>, // 输入形状缓存（当前为空）
    output_shapes: HashMap<String, TensorShape>,// 输出形状缓存（当前为空）
}
```

**注意**：`input_shapes` 和 `output_shapes` 在创建时初始化为空 HashMap（L61-62, L100-101），注释说明 "they can be populated when needed"，但当前代码中未实现填充逻辑。这导致 `OnnxBackend::warmup()` 和形状查询功能受限。

### 3.2 模型加载流程

```rust
pub fn from_file<P: AsRef<Path>>(path: P, _options: &InferenceOptions) -> NnResult<Self> {
    let session = Session::builder()
        .map_err(|e| NnError::model_load(...))?
        .commit_from_file(path)
        .map_err(|e| NnError::model_load(...))?;
    
    let input_names = session.inputs().iter().map(|i| i.name().to_string()).collect();
    let output_names = session.outputs().iter().map(|o| o.name().to_string()).collect();
    
    Ok(Self { session, input_names, output_names, input_shapes: HashMap::new(), output_shapes: HashMap::new() })
}
```

**ort 2.0 API**：使用 `Session::builder()` 创建构建器，然后 `commit_from_file()` 提交模型。这是 `ort` 2.x 版本的推荐用法，与 1.x 的 `Environment + SessionBuilder` 模式不同。

### 3.3 推理执行流程 (`run`)

```
HashMap<String, Tensor> inputs
    │
    ▼
获取第一个输入名 first_input_name
    │
    ▼
从 HashMap 获取对应 Tensor
    │
    ▼
tensor.as_array4()? → Array4<f32>
    │
    ▼
转换 shape: Vec<usize> → Vec<i64>
转换 data: Array4 → Vec<f32> (cloned)
    │
    ▼
ort::value::Tensor::from_array((shape, data))
    │
    ▼
ort::inputs![name => ort_tensor] → 输入映射
    │
    ▼
session.run(inputs) → SessionOutputs
    │
    ▼
遍历 output_names，提取每个输出:
  - try_extract_tensor::<f32>() → (shape, data)
  - 4D → Tensor::Float4D(Array4::from_shape_vec(...))
  - 其他 → Tensor::FloatND(ArrayD::from_shape_vec(...))
    │
    ▼
HashMap<String, Tensor>
```

**关键转换点**：
- `Tensor` → `Array4<f32>` → `Vec<f32>` → `ort::value::Tensor`：涉及一次完整的数据拷贝（`arr.iter().cloned().collect()`），对于大模型可能成为性能瓶颈。
- 输出提取时再次拷贝：`data.to_vec()` 将 `ort` 的输出数据复制到新的 `Vec` 中。

### 3.4 OnnxBackend 的 Backend trait 实现

```rust
impl Backend for OnnxBackend {
    fn name(&self) -> &str { "onnxruntime" }
    fn is_available(&self) -> bool { true }
    fn input_names(&self) -> Vec<String> { self.session.read().input_names.clone() }
    fn output_names(&self) -> Vec<String> { self.session.read().output_names.clone() }
    fn input_shape(&self, name: &str) -> Option<TensorShape> { self.session.read().input_shapes.get(name).cloned() }
    fn output_shape(&self, name: &str) -> Option<TensorShape> { self.session.read().output_shapes.get(name).cloned() }
    fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
        self.session.write().run(inputs)
    }
    fn warmup(&self) -> NnResult<()> { /* 使用 input_shapes 创建 dummy 输入 */ }
}
```

**并发模型**：使用 `parking_lot::RwLock` 保护 `OnnxSession`。`run()` 需要写锁（因为 `OnnxSession::run()` 接收 `&mut self`），这意味着 **并发推理会被串行化**。这是 `ort` 2.0 Session API 的限制。

### 3.5 warmup 实现

```rust
fn warmup(&self) -> NnResult<()> {
    let session = self.session.read();
    let mut dummy_inputs = HashMap::new();
    for name in &session.input_names {
        if let Some(shape) = session.input_shapes.get(name) {
            // 创建零张量...
        }
    }
    drop(session);
    if !dummy_inputs.is_empty() {
        let _ = self.run(dummy_inputs)?;
    }
    Ok(())
}
```

**问题**：由于 `input_shapes` 始终为空，`dummy_inputs` 永远不会被填充，`warmup()` 实际上不执行任何推理操作。

### 3.6 模型信息提取 (`load_model_info`)

```rust
pub fn load_model_info<P: AsRef<Path>>(path: P) -> NnResult<OnnxModelInfo> {
    let session = Session::builder()?.commit_from_file(path)?;
    let inputs = session.inputs().iter().map(|input| TensorSpec {
        name: input.name().to_string(),
        shape: vec![],  // 未提取实际形状
        dtype: "float32".to_string(),
    }).collect();
    // ...
}
```

**限制**：`TensorSpec.shape` 被硬编码为空向量，未从 `ort` 的输入/输出元数据中提取动态形状信息。

---

## 四、关键代码路径与文件引用

| 代码路径 | 说明 |
|----------|------|
| `OnnxSession::from_file()` (L37-77) | 从文件加载 ONNX 模型 |
| `OnnxSession::from_bytes()` (L80-110) | 从内存字节加载 ONNX 模型 |
| `OnnxSession::run()` (L123-179) | 核心推理逻辑：Tensor ↔ ORT tensor 转换 |
| `OnnxBackend` (L183-294) | Backend trait 实现，包含并发控制 |
| `OnnxBackend::warmup()` (L270-293) | 预热逻辑（当前因空 shapes 不生效） |
| `load_model_info()` (L325-363) | 轻量级模型元数据提取 |
| `OnnxBackendBuilder` (L366-435) | 流式构造器 |
| `tests` (L437-463) | 2 个测试：Builder 链式调用、TensorSpec 创建 |

### 跨文件引用

- **导入**：`error.rs` (`NnError`, `NnResult`)、`inference.rs` (`Backend`, `InferenceOptions`)、`tensor.rs` (`Tensor`, `TensorShape`)。
- **实现 trait**：为 `OnnxBackend` 实现 `inference.rs` 中定义的 `Backend` trait。
- **被导入**：`lib.rs` (L45-46) 条件重导出 `OnnxBackend` 和 `OnnxSession`。
- **被使用**：`inference.rs` 的 `EngineBuilder::build_onnx()` 调用 `OnnxBackend::from_file()`。

---

## 五、依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `crate::error` | `NnError`, `NnResult` |
| `crate::inference` | `Backend` trait, `InferenceOptions` |
| `crate::tensor` | `Tensor`, `TensorShape` |

### 5.2 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `ort` (条件) | ONNX Runtime Rust 绑定，`Session`、`Tensor`、`inputs!` 宏 |
| `ndarray` | `Array4::from_shape_vec`、`ArrayD::from_shape_vec` |
| `std::collections::HashMap` | 输入/输出张量映射 |
| `std::sync::Arc` | `OnnxBackend` 共享 Session 所有权 |
| `parking_lot` | `RwLock` 用于并发访问保护 |
| `tracing` | `info!` 日志输出 |

### 5.3 特征门控

- 整个模块被 `#[cfg(feature = "onnx")]` 保护（在 `lib.rs` 和 `inference.rs` 中）。
- `Cargo.toml` 中 `ort = { workspace = true, optional = true }`。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **并发推理被串行化** | 高 | `OnnxBackend::run()` 使用 `RwLock::write()`，所有并发请求排队执行。对于高吞吐场景，需考虑 Session 池化或多实例策略。 |
| **数据双重拷贝** | 高 | `Tensor` → `Vec<f32>` → `ort::value::Tensor` 和反向过程各有一次完整数据拷贝，内存带宽可能成为瓶颈。 |
| **input_shapes / output_shapes 始终为空** | 高 | 导致 `warmup()` 不生效，`input_shape()`/`output_shape()` 始终返回 `None`，影响上游的形状预检查。 |
| **仅支持单输入** | 中 | `OnnxSession::run()` 只处理 `input_names.first()`，多输入模型无法正确使用。 |
| **TensorSpec 形状为空** | 中 | `load_model_info()` 未提取实际形状信息，模型 inspect 功能不完整。 |
| **硬编码 float32** | 低 | 假设所有输入/输出均为 `f32`，不支持 INT8/FP16 量化模型。 |
| **无 GPU/EP 配置** | 中 | `InferenceOptions` 中的 `use_gpu` 未在 `OnnxSession::from_file()` 中实际应用，ONNX Runtime 默认使用 CPU Execution Provider。 |

### 6.2 边界条件

- **输入维度限制**：`run()` 中仅处理 4D 输出（转为 `Tensor::Float4D`），其他维度转为 `Tensor::FloatND`。若模型输出为 2D/3D，下游需额外处理。
- **错误处理**：所有 `ort` 错误通过 `map_err` 转换为 `NnError::model_load()` 或 `NnError::inference()`，丢失了原始错误链信息。
- **Session 生命周期**：`OnnxSession` 持有 `Session` 所有权，无显式 `Drop` 实现，依赖 Rust 的 RAII 自动释放。

### 6.3 改进建议

1. **提取并缓存形状信息**：
   ```rust
   // 在 from_file/from_bytes 中填充 shapes
   for input in session.inputs() {
       let shape = input.input_type.tensor_type().shape();
       // 转换为 TensorShape 并缓存
   }
   ```

2. **支持多输入**：修改 `run()` 遍历所有 `input_names` 而非仅取第一个。

3. **减少数据拷贝**：探索 `ort` 是否支持零拷贝的 tensor 创建（如从现有内存切片构建），或考虑使用 `ndarray` 的 `into_raw_vec` 避免二次克隆。

4. **Session 池化**：实现 `OnnxSessionPool` 管理多个 Session 实例，通过 `crossbeam::channel` 或 `deadpool` 模式分发请求，提升并发吞吐。

5. **GPU Execution Provider 配置**：
   ```rust
   let builder = Session::builder()?;
   if options.use_gpu {
       builder.with_execution_providers([CUDAExecutionProvider::default().build()])?;
   }
   ```

6. **支持量化模型**：检测输入/输出的实际数据类型，动态选择 `try_extract_tensor::<f32>()` 或 `::<u8>()` 等。

7. **完善 TensorSpec**：从 `ort` 的 `Input`/`Output` 类型中提取动态形状维度（如 `-1` 表示 batch）。

8. **添加集成测试**：当前测试仅覆盖 Builder 和 TensorSpec，需补充使用真实 `.onnx` 模型的加载和推理测试（可使用 `tempfile` 创建临时模型文件，或引入 `onnx` 测试 fixtures）。

---

## 七、附录：代码规模与测试覆盖

- **代码行数**：463 行（含注释、空行、测试）
- **测试数量**：2 个单元测试
- **测试覆盖**：Builder 链式调用、TensorSpec 字段验证
- **未覆盖路径**：`from_file()`（需真实模型文件）、`from_bytes()`（需模型字节）、`run()`（需完整 Session）、`warmup()`（因空 shapes 实际不执行）、`load_model_info()`（需真实模型）
