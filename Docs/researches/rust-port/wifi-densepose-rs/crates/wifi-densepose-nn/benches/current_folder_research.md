# WiFi-DensePose Neural Network Benchmarks Research Document

## 场景与职责

### 目录定位
`rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/benches/` 是 WiFi-DensePose 项目的神经网络推理性能基准测试目录，属于 `wifi-densepose-nn` crate 的一部分。

### 核心职责
该基准测试模块负责：
1. **张量操作性能测试**：测量 ReLU、Sigmoid、Tanh 等激活函数在不同输入尺寸下的性能
2. **DensePose 推理性能测试**：评估 DensePose 头部网络的推理吞吐量
3. **模态转换器推理测试**：评估 CSI 到视觉特征转换网络的性能
4. **Mock 推理基准**：使用 MockBackend 测试推理引擎的基础性能
5. **批量推理测试**：测试不同 batch size 下的推理性能

### 在系统中的位置
```
wifi-densepose-nn crate
├── src/                    # 源代码实现
│   ├── lib.rs             # 模块导出
│   ├── inference.rs       # 推理引擎抽象
│   ├── onnx.rs            # ONNX Runtime 后端
│   ├── tensor.rs          # 张量类型与操作
│   ├── densepose.rs       # DensePose 头部实现
│   ├── translator.rs      # 模态转换器
│   └── error.rs           # 错误类型定义
├── benches/               # 【本研究目标】性能基准测试
│   └── inference_bench.rs # 推理性能基准测试
└── Cargo.toml             # crate 配置
```

---

## 功能点目的

### 1. 张量操作基准 (`bench_tensor_operations`)

**目的**：评估基础张量激活函数的性能表现，为优化提供基线数据。

**测试维度**：
- 输入尺寸：32x32、64x64、128x128（通道数固定为256）
- 操作类型：ReLU、Sigmoid、Tanh
- 吞吐量指标：Elements/second

**技术意义**：
- ReLU 是最常用的激活函数，测试其性能对网络整体延迟至关重要
- Sigmoid/Tanh 用于需要平滑梯度的场景
- 不同尺寸测试缓存局部性和内存带宽影响

### 2. DensePose 推理基准 (`bench_densepose_inference`)

**目的**：测量 DensePose 头部网络的端到端推理性能。

**测试配置**：
- 使用 `MockBackend` 隔离后端实现的影响
- 输入尺寸：32x32、64x64
- 输入通道：256（DensePose 标准配置）

**业务关联**：
DensePose 头部负责从特征图生成：
- 身体部位分割掩码 (25 classes: 24 parts + background)
- UV 坐标回归 (2 channels for U and V)

### 3. 模态转换器推理基准 (`bench_translator_inference`)

**目的**：评估 CSI 到视觉特征转换的性能。

**测试配置**：
- 输入尺寸：32x32、64x64
- 输入通道：128（CSI 特征维度）
- 输出通道：256（视觉特征维度）

**业务关联**：
模态转换器是 WiFi-DensePose 的核心创新点，将 WiFi CSI 信号转换为与 DensePose 兼容的视觉特征空间。

### 4. Mock 推理基准 (`bench_mock_inference`)

**目的**：测试推理引擎本身的开销，排除后端计算影响。

**测试配置**：
- 固定输入：[1, 256, 64, 64]
- 单次推理延迟测量

**技术意义**：
- 测量推理引擎的调度开销
- 验证 `InferenceEngine` 的抽象层性能损耗

### 5. 批量推理基准 (`bench_batch_inference`)

**目的**：评估批处理对推理吞吐量的影响。

**测试配置**：
- Batch sizes: 1, 2, 4, 8
- 每个 batch 包含 [1, 256, 64, 64] 的张量

**技术意义**：
- 批处理可以摊平内存分配和内核启动开销
- 帮助确定生产环境的最优 batch size

---

## 具体技术实现

### 关键数据结构

#### 1. Tensor 枚举 (`src/tensor.rs`)
```rust
pub enum Tensor {
    Float1D(Array1<f32>),
    Float2D(Array2<f32>),
    Float3D(Array3<f32>),
    Float4D(Array4<f32>),      // 最常用: (batch, channels, height, width)
    FloatND(ArrayD<f32>),      // 动态维度
    Int1D(Array1<i64>),
    Int2D(Array2<i64>),
    IntND(ArrayD<i64>),
}
```

**设计决策**：
- 使用 `ndarray` 作为底层存储，提供高效的 n 维数组操作
- 枚举变体覆盖常见维度，避免动态分发开销
- Float4D 是 CNN 推理的主要数据格式

#### 2. TensorShape 结构体
```rust
pub struct TensorShape(Vec<usize>);

impl TensorShape {
    pub fn ndim(&self) -> usize;
    pub fn dims(&self) -> &[usize];
    pub fn numel(&self) -> usize;  // 总元素数
    pub fn is_broadcast_compatible(&self, other: &TensorShape) -> bool;
}
```

#### 3. Backend Trait (`src/inference.rs`)
```rust
pub trait Backend: Send + Sync {
    fn name(&self) -> &str;
    fn is_available(&self) -> bool;
    fn input_names(&self) -> Vec<String>;
    fn output_names(&self) -> Vec<String>;
    fn input_shape(&self, name: &str) -> Option<TensorShape>;
    fn output_shape(&self, name: &str) -> Option<TensorShape>;
    fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>>;
    fn run_single(&self, input: &Tensor) -> NnResult<Tensor>;
    fn warmup(&self) -> NnResult<()>;
    fn memory_usage(&self) -> usize;
}
```

**设计模式**：
- Trait 抽象允许无缝切换后端（ONNX、PyTorch、Candle）
- `Send + Sync` bound 支持多线程推理
- 默认实现 `run_single` 基于 `run`，减少重复代码

#### 4. MockBackend 实现
```rust
pub struct MockBackend {
    name: String,
    input_shapes: HashMap<String, TensorShape>,
    output_shapes: HashMap<String, TensorShape>,
}

impl Backend for MockBackend {
    fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
        // 根据 output_shapes 生成零张量输出
        // 用于基准测试时排除实际计算影响
    }
}
```

#### 5. InferenceEngine 结构体
```rust
pub struct InferenceEngine<B: Backend> {
    backend: B,
    options: InferenceOptions,
    stats: Arc<RwLock<InferenceStats>>,  // 异步统计更新
}

pub struct InferenceStats {
    pub total_inferences: u64,
    pub total_time_ms: f64,
    pub avg_time_ms: f64,
    pub min_time_ms: f64,
    pub max_time_ms: f64,
    pub last_time_ms: f64,
}
```

#### 6. InferenceOptions 配置
```rust
pub struct InferenceOptions {
    pub batch_size: usize,       // default: 1
    pub use_gpu: bool,           // default: false
    pub gpu_device_id: usize,    // default: 0
    pub num_threads: usize,      // default: 4
    pub optimize: bool,          // default: true
    pub memory_limit: usize,     // default: 0 (unlimited)
    pub profiling: bool,         // default: false
}
```

### 关键流程

#### 基准测试执行流程

```rust
// 1. 张量操作基准流程
fn bench_tensor_operations(c: &mut Criterion) {
    for size in [32, 64, 128].iter() {
        let tensor = Tensor::zeros_4d([1, 256, *size, *size]);
        
        group.throughput(Throughput::Elements((size * size * 256) as u64));
        
        group.bench_with_input(BenchmarkId::new("relu", size), size, |b, _| {
            b.iter(|| black_box(tensor.relu().unwrap()))
        });
    }
}
```

**关键机制**：
- `black_box`：防止编译器优化掉基准测试代码
- `Throughput::Elements`：报告元素处理吞吐量而非单纯时间
- `BenchmarkId`：生成结构化基准 ID，便于结果分析

#### 推理引擎构建流程

```rust
let engine = EngineBuilder::new()
    .build_mock();  // 构建 MockBackend 引擎

// EngineBuilder 实现
pub fn build_mock(self) -> InferenceEngine<MockBackend> {
    let backend = MockBackend::new("mock")
        .with_input("input".to_string(), TensorShape::new(vec![1, 256, 64, 64]))
        .with_output("output".to_string(), TensorShape::new(vec![1, 256, 64, 64]));
    
    InferenceEngine::new(backend, self.options)
}
```

#### 张量激活函数实现

```rust
// ReLU 实现 (src/tensor.rs:242-248)
pub fn relu(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv(|x| x.max(0.0)))),
        Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv(|x| x.max(0.0)))),
        _ => Err(NnError::tensor_op("ReLU not supported for this tensor type")),
    }
}

// Sigmoid 实现 (src/tensor.rs:251-257)
pub fn sigmoid(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv(|x| 1.0 / (1.0 + (-x).exp())))),
        Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv(|x| 1.0 / (1.0 + (-x).exp())))),
        _ => Err(NnError::tensor_op("Sigmoid not supported for this tensor type")),
    }
}
```

**性能特征**：
- 使用 `ndarray::mapv` 进行向量化元素操作
- 仅支持 Float4D 和 FloatND，其他类型返回错误
- Sigmoid 涉及 exp 运算，比 ReLU 慢

### Criterion 配置

```rust
criterion_group!(
    benches,
    bench_tensor_operations,
    bench_densepose_inference,
    bench_translator_inference,
    bench_mock_inference,
    bench_batch_inference,
);

criterion_main!(benches);
```

**Cargo.toml 配置**：
```toml
[[bench]]
name = "inference_bench"
harness = false  # 使用 Criterion 的测试框架而非默认 harness

[dev-dependencies]
criterion = { workspace = true, features = ["html_reports"] }
```

---

## 关键代码路径与文件引用

### 基准测试文件
| 文件路径 | 行数 | 描述 |
|---------|------|------|
| `benches/inference_bench.rs` | 121 | 主基准测试文件，包含5个基准函数 |

### 被测代码文件
| 文件路径 | 行数 | 描述 |
|---------|------|------|
| `src/inference.rs` | 569 | 推理引擎抽象、Backend trait、MockBackend、InferenceEngine |
| `src/tensor.rs` | 436 | Tensor 枚举、TensorShape、激活函数实现 |
| `src/densepose.rs` | 589 | DensePoseConfig、DensePoseHead、DensePoseOutput |
| `src/translator.rs` | 739 | TranslatorConfig、ModalityTranslator、TranslatorOutput |
| `src/onnx.rs` | 463 | OnnxBackend、OnnxSession（条件编译 feature=onnx） |
| `src/error.rs` | 92 | NnError 枚举、NnResult 类型别名 |
| `src/lib.rs` | 71 | 模块导出、crate 根文档 |

### 配置依赖
| 文件路径 | 描述 |
|---------|------|
| `Cargo.toml` | crate 配置，定义 bench target 和 dev-dependencies |
| `../../Cargo.toml` | Workspace 配置，定义共享依赖版本 |

### 代码调用关系

```
benches/inference_bench.rs
├── wifi_densepose_nn::tensor::Tensor
│   └── Tensor::zeros_4d()
│   ├── Tensor::relu()
│   ├── Tensor::sigmoid()
│   └── Tensor::tanh()
├── wifi_densepose_nn::inference::EngineBuilder
│   └── EngineBuilder::new()
│   └── EngineBuilder::build_mock()
│       └── InferenceEngine<MockBackend>::new()
├── wifi_densepose_nn::inference::InferenceEngine
│   └── InferenceEngine::infer()
│   └── InferenceEngine::infer_batch()
├── wifi_densepose_nn::densepose::DensePoseConfig
├── wifi_densepose_nn::densepose::DensePoseHead
└── wifi_densepose_nn::translator::ModalityTranslator
    └── ModalityTranslator::TranslatorConfig
```

---

## 依赖与外部交互

### 直接依赖

#### 运行时依赖 (`Cargo.toml`)
| 依赖 | 版本 | 用途 |
|-----|------|------|
| `ndarray` | workspace | 张量底层存储和数组操作 |
| `num-traits` | workspace | 数值类型抽象 |
| `ort` | workspace (optional) | ONNX Runtime 后端 |
| `tch` | workspace (optional) | PyTorch C++ API 绑定 |
| `candle-core` | workspace (optional) | HuggingFace Candle 后端 |
| `candle-nn` | workspace (optional) | Candle 神经网络层 |
| `tokio` | workspace | 异步运行时（统计更新） |
| `serde` | workspace | 配置序列化 |
| `thiserror` | workspace | 错误类型定义 |
| `anyhow` | workspace | 错误处理 |
| `tracing` | workspace | 日志和追踪 |
| `parking_lot` | 0.12 | 高性能同步原语 |
| `memmap2` | 0.9 | 内存映射文件 |

#### 开发依赖
| 依赖 | 版本 | 用途 |
|-----|------|------|
| `criterion` | workspace | 基准测试框架 |
| `proptest` | workspace | 属性测试 |
| `tempfile` | 3.10 | 临时文件创建 |

### 外部系统交互

#### 1. ONNX Runtime (通过 `ort` crate)
```rust
// src/onnx.rs
use ort::session::Session;

pub struct OnnxSession {
    session: Session,
    input_names: Vec<String>,
    output_names: Vec<String>,
    // ...
}
```

**交互方式**：
- 通过 `Session::builder()` 创建会话
- 使用 `commit_from_file()` 加载模型文件
- 使用 `ort::inputs!` 宏构建输入
- 调用 `session.run()` 执行推理

#### 2. 异步运行时 (Tokio)
```rust
// src/inference.rs:310-315
let stats = self.stats.clone();
tokio::spawn(async move {
    let mut stats = stats.write().await;
    stats.record(elapsed_ms);
});
```

**用途**：
- 异步更新推理统计信息
- 不阻塞推理主路径

### Feature Flags

| Feature | 描述 | 默认 |
|---------|------|------|
| `onnx` | 启用 ONNX Runtime 后端 | ✅ |
| `tch-backend` | 启用 PyTorch 后端 | ❌ |
| `candle-backend` | 启用 Candle 后端 | ❌ |
| `cuda` | 启用 CUDA 支持（依赖 onnx） | ❌ |
| `tensorrt` | 启用 TensorRT 支持（依赖 onnx） | ❌ |
| `all-backends` | 启用所有后端 | ❌ |

---

## 风险、边界与改进建议

### 当前风险

#### 1. MockBackend 局限性
**问题**：基准测试使用 MockBackend，只测量推理引擎开销，不包含实际计算。

```rust
// MockBackend::run 只是生成零张量
fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
    let mut outputs = HashMap::new();
    for (name, shape) in &self.output_shapes {
        if dims.len() == 4 {
            outputs.insert(name.clone(), Tensor::zeros_4d([...]));
        }
    }
    Ok(outputs)
}
```

**影响**：
- 无法反映真实模型推理延迟
- 张量操作基准使用实际计算，但推理基准使用 mock

#### 2. 张量操作实现效率
**问题**：当前激活函数使用 `mapv`，未利用 SIMD 优化。

```rust
// 当前实现：逐元素操作
a.mapv(|x| x.max(0.0))
```

**潜在优化**：
- 使用 `ndarray` 的 SIMD 特性
- 考虑使用 `matrixmultiply` 等优化库

#### 3. 批处理实现简单
**问题**：`infer_batch` 只是顺序调用 `infer`。

```rust
pub fn infer_batch(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
    inputs.iter().map(|input| self.infer(input)).collect()
}
```

**影响**：
- 未利用批处理的并行性
- 内存分配开销未摊平

#### 4. 缺少真实模型测试
**问题**：基准测试不加载真实 ONNX 模型。

**影响**：
- 无法检测模型加载开销
- 无法测试 ONNX Runtime 实际性能

### 边界条件

#### 1. 输入尺寸限制
```rust
// 张量操作仅支持 Float4D 和 FloatND
pub fn relu(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => ...,  // 支持
        Tensor::FloatND(a) => ...,  // 支持
        _ => Err(...),              // 其他类型报错
    }
}
```

#### 2. 内存限制
- `InferenceOptions::memory_limit` 默认为 0（无限制）
- 大 batch size 可能导致 OOM

#### 3. 线程安全
- `Backend` trait 要求 `Send + Sync`
- `InferenceEngine::stats` 使用 `Arc<RwLock<>>` 保证线程安全

### 改进建议

#### 1. 添加真实 ONNX 模型基准
```rust
#[cfg(feature = "onnx")]
fn bench_onnx_inference(c: &mut Criterion) {
    let backend = OnnxBackend::from_file("test_model.onnx").unwrap();
    let engine = InferenceEngine::new(backend, InferenceOptions::default());
    // ... 基准测试
}
```

#### 2. 优化批处理实现
```rust
// 建议：并行批处理
pub fn infer_batch(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
    use rayon::prelude::*;
    inputs.par_iter().map(|input| self.infer(input)).collect()
}
```

#### 3. 添加内存使用基准
```rust
fn bench_memory_usage(c: &mut Criterion) {
    let engine = EngineBuilder::new().build_mock();
    
    group.bench_function("memory_tracking", |b| {
        b.iter(|| {
            let usage = engine.memory_usage();
            black_box(usage);
        })
    });
}
```

#### 4. 添加 GPU 基准对比
```rust
fn bench_cpu_vs_gpu(c: &mut Criterion) {
    let cpu_engine = EngineBuilder::new().cpu().build_mock();
    let gpu_engine = EngineBuilder::new().gpu(0).build_mock();
    
    // 对比 CPU 和 GPU 推理性能
}
```

#### 5. 扩展张量操作基准
```rust
fn bench_tensor_operations(c: &mut Criterion) {
    // 添加更多操作
    group.bench_with_input(BenchmarkId::new("softmax", size), size, |b, _| {
        b.iter(|| black_box(tensor.softmax(1).unwrap()))
    });
    
    group.bench_with_input(BenchmarkId::new("argmax", size), size, |b, _| {
        b.iter(|| black_box(tensor.argmax(1).unwrap()))
    });
}
```

#### 6. 添加端到端管道基准
```rust
fn bench_full_pipeline(c: &mut Criterion) {
    let pipeline = WiFiDensePosePipeline::new(
        translator_backend,
        densepose_backend,
        translator_config,
        densepose_config,
        options,
    );
    
    let csi_input = Tensor::zeros_4d([1, 128, 64, 64]);
    
    group.bench_function("full_pipeline", |b| {
        b.iter(|| black_box(pipeline.run(&csi_input).unwrap()))
    });
}
```

### 测试覆盖建议

当前基准测试缺少：
1. 不同数据类型的张量操作（Float2D, Float3D）
2. 不同精度模式（FP16, INT8）
3. 多线程并发推理
4. 长时间运行稳定性测试
5. 内存碎片化测试

### 监控指标建议

建议添加以下指标收集：
```rust
pub struct BenchmarkMetrics {
    pub throughput: f64,        // elements/sec
    pub latency_p50: f64,       // 50th percentile
    pub latency_p99: f64,       // 99th percentile
    pub memory_peak: usize,     // peak memory usage
    pub cpu_utilization: f64,   // CPU usage percentage
}
```

---

## 附录：关键代码片段

### 基准测试完整代码
```rust
// benches/inference_bench.rs
use criterion::{black_box, criterion_group, criterion_main, BenchmarkId, Criterion, Throughput};
use wifi_densepose_nn::{
    densepose::{DensePoseConfig, DensePoseHead},
    inference::{EngineBuilder, InferenceOptions, MockBackend, Backend},
    tensor::{Tensor, TensorShape},
    translator::{ModalityTranslator, TranslatorConfig},
};

// ... 5个基准函数实现 ...

criterion_group!(
    benches,
    bench_tensor_operations,
    bench_densepose_inference,
    bench_translator_inference,
    bench_mock_inference,
    bench_batch_inference,
);

criterion_main!(benches);
```

### 运行基准测试命令
```bash
# 运行所有基准测试
cargo bench -p wifi-densepose-nn

# 运行特定基准
cargo bench -p wifi-densepose-nn -- tensor_ops
cargo bench -p wifi-densepose-nn -- densepose_inference

# 生成 HTML 报告
cargo bench -p wifi-densepose-nn -- --plotting-backend plotters
```

---

*文档生成时间：2026-04-05*
*研究范围：rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/benches/*
*代码版本：基于当前工作目录状态*
