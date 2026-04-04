# Research Document: inference_bench.rs

## Overview

**File Path**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/benches/inference_bench.rs`

**Purpose**: Neural network inference performance benchmark suite for the WiFi-DensePose Rust port. Uses Criterion.rs to measure tensor operations, DensePose inference, modality translation, and batch processing throughput.

---

## 1. 场景与职责

### 1.1 使用场景

该基准测试文件服务于以下场景：

1. **性能回归检测**: 在代码变更后验证推理性能未退化
2. **后端比较**: 对比不同推理后端（ONNX Runtime、Mock、未来PyTorch/Candle后端）的性能
3. **张量操作优化**: 测量激活函数（ReLU、Sigmoid、Tanh）在不同输入尺寸下的性能
4. **批处理策略评估**: 评估不同批大小（1/2/4/8）对推理吞吐量的影响
5. **模型架构选型**: 为DensePose Head和Modality Translator选择合适的输入尺寸

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 张量操作基准 | 测量ReLU、Sigmoid、Tanh在[32, 64, 128]尺寸下的性能 |
| DensePose推理基准 | 模拟DensePose Head的前向推理（256通道输入） |
| Translator推理基准 | 模拟CSI到视觉特征的转换（128通道输入） |
| Mock后端基准 | 测量MockBackend的原始推理延迟 |
| 批处理基准 | 测量1/2/4/8批大小的推理吞吐量 |

### 1.3 在项目中的位置

```
wifi-densepose-nn/
├── src/
│   ├── lib.rs              # 库入口，导出公共API
│   ├── inference.rs        # InferenceEngine、Backend trait、MockBackend
│   ├── tensor.rs           # Tensor、TensorShape实现
│   ├── densepose.rs        # DensePoseConfig、DensePoseHead
│   ├── translator.rs       # ModalityTranslator、TranslatorConfig
│   ├── onnx.rs             # OnnxBackend实现
│   └── error.rs            # NnError错误类型
├── benches/
│   └── inference_bench.rs  # <-- 本文件：性能基准测试
└── Cargo.toml              # 定义bench配置
```

---

## 2. 功能点目的

### 2.1 基准测试组详解

#### `bench_tensor_operations` - 张量操作基准

**目的**: 测量基础激活函数的性能特征

**测试矩阵**:
- 输入尺寸: 32x32, 64x64, 128x128
- 通道数: 256
- 操作: ReLU、Sigmoid、Tanh
- 吞吐量计算: `size * size * 256` 元素

**技术意义**:
- ReLU: 简单阈值操作，预期最快
- Sigmoid: 涉及指数运算，预期较慢
- Tanh: 双曲正切，中等复杂度

#### `bench_densepose_inference` - DensePose推理基准

**目的**: 模拟DensePose Head的推理性能

**配置**:
- 后端: MockBackend
- 输入形状: `[1, 256, size, size]` (size ∈ {32, 64})
- 对应DensePoseConfig默认输入通道256

**与DensePose Head的关联**:
```rust
// densepose.rs 中的配置
pub struct DensePoseConfig {
    pub input_channels: usize,  // 默认256
    pub num_body_parts: usize,  // 默认24
    pub num_uv_coordinates: usize, // 默认2
}
```

#### `bench_translator_inference` - 模态转换器基准

**目的**: 测量CSI到视觉特征转换的推理性能

**配置**:
- 输入形状: `[1, 128, size, size]` (size ∈ {32, 64})
- 对应TranslatorConfig默认输入通道128

**与ModalityTranslator的关联**:
```rust
// translator.rs 中的配置
pub struct TranslatorConfig {
    pub input_channels: usize,  // 默认128 (CSI特征维度)
    pub output_channels: usize, // 默认256 (视觉特征维度)
}
```

#### `bench_mock_inference` - Mock后端基准

**目的**: 测量MockBackend的最小开销，建立性能基线

**配置**:
- 固定输入: `[1, 256, 64, 64]`
- 吞吐量: 1元素（用于测量单次推理延迟）

#### `bench_batch_inference` - 批处理基准

**目的**: 评估批处理对推理吞吐量的影响

**测试矩阵**:
- 批大小: 1, 2, 4, 8
- 每个输入: `[1, 256, 64, 64]`
- 使用`infer_batch`方法

---

## 3. 具体技术实现

### 3.1 依赖导入分析

```rust
use criterion::{black_box, criterion_group, criterion_main, BenchmarkId, Criterion, Throughput};
use wifi_densepose_nn::{
    densepose::{DensePoseConfig, DensePoseHead},
    inference::{EngineBuilder, InferenceOptions, MockBackend, Backend},
    tensor::{Tensor, TensorShape},
    translator::{ModalityTranslator, TranslatorConfig},
};
```

**关键导入说明**:

| 导入项 | 来源 | 用途 |
|--------|------|------|
| `black_box` | criterion | 防止编译器优化掉被测代码 |
| `BenchmarkId` | criterion | 创建参数化基准测试标识 |
| `Throughput` | criterion | 声明测试吞吐量用于计算吞吐量指标 |
| `EngineBuilder` | inference.rs | 构建InferenceEngine的构造器 |
| `MockBackend` | inference.rs | 模拟后端，避免真实模型依赖 |

### 3.2 张量创建与配置

```rust
// 创建4D零张量
let tensor = Tensor::zeros_4d([1, 256, *size, *size]);
```

**Tensor::zeros_4d实现** (tensor.rs:146-148):
```rust
pub fn zeros_4d(shape: [usize; 4]) -> Self {
    Tensor::Float4D(Array4::zeros(shape))
}
```

使用ndarray的Array4创建连续内存布局的零张量。

### 3.3 MockBackend机制

**EngineBuilder::build_mock** (inference.rs:481-487):
```rust
pub fn build_mock(self) -> InferenceEngine<MockBackend> {
    let backend = MockBackend::new("mock")
        .with_input("input".to_string(), TensorShape::new(vec![1, 256, 64, 64]))
        .with_output("output".to_string(), TensorShape::new(vec![1, 256, 64, 64]));

    InferenceEngine::new(backend, self.options)
}
```

**MockBackend::run实现** (inference.rs:209-223):
```rust
fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
    let mut outputs = HashMap::new();
    for (name, shape) in &self.output_shapes {
        let dims: Vec<usize> = shape.dims().to_vec();
        if dims.len() == 4 {
            outputs.insert(
                name.clone(),
                Tensor::zeros_4d([dims[0], dims[1], dims[2], dims[3]]),
            );
        }
    }
    Ok(outputs)
}
```

MockBackend不执行实际计算，仅根据预定义输出形状返回零张量。

### 3.4 Criterion基准测试模式

**参数化测试模式**:
```rust
for size in [32, 64, 128].iter() {
    let tensor = Tensor::zeros_4d([1, 256, *size, *size]);
    group.throughput(Throughput::Elements((size * size * 256) as u64));
    
    group.bench_with_input(BenchmarkId::new("relu", size), size, |b, _| {
        b.iter(|| black_box(tensor.relu().unwrap()))
    });
}
```

**关键要素**:
1. **Throughput声明**: 告诉Criterion处理的元素数量，用于计算吞吐量(ns/element)
2. **BenchmarkId**: 创建结构化测试名称如"tensor_ops/relu/32"
3. **black_box**: 防止编译器内联或消除被测函数调用
4. **iter闭包**: Criterion自动处理预热和测量迭代

### 3.5 批处理实现

```rust
for batch_size in [1, 2, 4, 8].iter() {
    let inputs: Vec<Tensor> = (0..*batch_size)
        .map(|_| Tensor::zeros_4d([1, 256, 64, 64]))
        .collect();
    
    group.bench_with_input(
        BenchmarkId::new("batch", batch_size),
        batch_size,
        |b, _| {
            b.iter(|| black_box(engine.infer_batch(&inputs).unwrap()))
        },
    );
}
```

**infer_batch实现** (inference.rs:334-336):
```rust
pub fn infer_batch(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
    inputs.iter().map(|input| self.infer(input)).collect()
}
```

当前实现为顺序执行，未实现真正的批处理并行。

### 3.6 激活函数实现

**ReLU** (tensor.rs:242-248):
```rust
pub fn relu(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv(|x| x.max(0.0)))),
        Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv(|x| x.max(0.0)))),
        _ => Err(NnError::tensor_op("ReLU not supported for this tensor type")),
    }
}
```

**Sigmoid** (tensor.rs:251-257):
```rust
pub fn sigmoid(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv(|x| 1.0 / (1.0 + (-x).exp())))),
        Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv(|x| 1.0 / (1.0 + (-x).exp())))),
        _ => Err(NnError::tensor_op("Sigmoid not supported for this tensor type")),
    }
}
```

**Tanh** (tensor.rs:260-266):
```rust
pub fn tanh(&self) -> NnResult<Tensor> {
    match self {
        Tensor::Float4D(a) => Ok(Tensor::Float4D(a.mapv(|x| x.tanh()))),
        Tensor::FloatND(a) => Ok(Tensor::FloatND(a.mapv(|x| x.tanh()))),
        _ => Err(NnError::tensor_op("Tanh not supported for this tensor type")),
    }
}
```

使用ndarray的`mapv`进行向量化元素级操作。

---

## 4. 关键代码路径与文件引用

### 4.1 调用链分析

```
inference_bench.rs
├── bench_tensor_operations
│   └── Tensor::relu/sigmoid/tanh()
│       └── tensor.rs:242-266
├── bench_densepose_inference
│   └── EngineBuilder::build_mock()
│       └── inference.rs:481-487
│   └── InferenceEngine::infer()
│       └── inference.rs:302-318
├── bench_translator_inference
│   └── (同上，不同输入尺寸)
├── bench_mock_inference
│   └── (同上，固定尺寸)
└── bench_batch_inference
    └── InferenceEngine::infer_batch()
        └── inference.rs:334-336
```

### 4.2 核心文件引用表

| 文件路径 | 相关结构/函数 | 在本文件中的使用 |
|----------|---------------|------------------|
| `src/inference.rs` | `EngineBuilder` | 创建测试用的推理引擎 |
| `src/inference.rs` | `InferenceEngine` | 执行推理操作 |
| `src/inference.rs` | `MockBackend` | 模拟后端，避免真实模型依赖 |
| `src/inference.rs` | `InferenceOptions` | 配置推理选项（未显式使用默认配置） |
| `src/tensor.rs` | `Tensor` | 创建输入张量 |
| `src/tensor.rs` | `TensorShape` | MockBackend配置（间接使用） |
| `src/densepose.rs` | `DensePoseConfig` | 导入但未在基准中直接使用 |
| `src/densepose.rs` | `DensePoseHead` | 导入但未在基准中直接使用 |
| `src/translator.rs` | `ModalityTranslator` | 导入但未在基准中直接使用 |
| `src/translator.rs` | `TranslatorConfig` | 导入但未在基准中直接使用 |

### 4.3 Cargo.toml配置

```toml
[[bench]]
name = "inference_bench"
harness = false
```

`harness = false` 禁用默认测试框架，使用Criterion作为主测试运行器。

**开发依赖**:
```toml
[dev-dependencies]
criterion.workspace = true
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| criterion | workspace | 基准测试框架 |
| wifi_densepose_nn | local | 被测库 |

### 5.2 间接依赖（通过wifi_densepose_nn）

| Crate | 用途 |
|-------|------|
| ndarray | 张量存储和运算 |
| ort (optional) | ONNX Runtime后端 |
| tokio | 异步统计更新 |
| serde | 配置序列化 |
| tracing | 日志记录 |

### 5.3 外部系统交互

**无外部系统交互** - 本基准测试使用MockBackend，不依赖：
- ONNX模型文件
- GPU驱动
- 网络服务
- 文件系统（除Criterion报告输出）

---

## 6. 风险、边界与改进建议

### 6.1 当前局限性

#### 1. MockBackend无法反映真实性能

**问题**: MockBackend仅返回零张量，不执行实际计算
```rust
// MockBackend::run 只是创建零张量
fn run(&self, inputs: HashMap<String, Tensor>) -> NnResult<HashMap<String, Tensor>> {
    // ... 创建零张量并返回
}
```

**影响**: 
- 无法测量真实模型推理延迟
- 无法评估内存带宽限制
- 无法测试GPU加速效果

#### 2. 批处理未实现真正并行

```rust
pub fn infer_batch(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
    inputs.iter().map(|input| self.infer(input)).collect()  // 顺序执行
}
```

**影响**: 无法评估批处理带来的实际吞吐量提升

#### 3. 缺少真实模型权重

DensePoseHead和ModalityTranslator的forward()需要预加载权重：
```rust
pub fn forward(&self, input: &Tensor) -> NnResult<DensePoseOutput> {
    if let Some(ref _weights) = self.weights {
        self.forward_native(input)
    } else {
        Err(NnError::inference("No model weights loaded..."))
    }
}
```

### 6.2 边界条件

| 边界 | 当前处理 | 潜在问题 |
|------|----------|----------|
| 输入尺寸 | 固定为32/64/128 | 未测试极端尺寸（如1x1或1024x1024） |
| 通道数 | 固定为128/256 | 未测试其他常见配置（如3通道RGB） |
| 数据类型 | 仅Float32 | 未测试Float16/Int8量化 |
| 设备 | CPU only | 未测试GPU/CUDA路径 |

### 6.3 改进建议

#### 高优先级

1. **添加ONNX后端基准**:
```rust
#[cfg(feature = "onnx")]
fn bench_onnx_inference(c: &mut Criterion) {
    let backend = OnnxBackend::from_file("model.onnx").unwrap();
    let engine = InferenceEngine::new(backend, InferenceOptions::default());
    // ... 基准测试
}
```

2. **实现真实批处理**:
```rust
pub fn infer_batch(&self, inputs: &[Tensor]) -> NnResult<Vec<Tensor>> {
    // 使用rayon或tokio实现并行处理
    inputs.par_iter().map(|input| self.infer(input)).collect()
}
```

3. **添加内存基准**:
```rust
fn bench_memory_usage(c: &mut Criterion) {
    group.bench_function("memory_peak", |b| {
        b.iter(|| {
            let tensor = Tensor::zeros_4d([1, 256, 1024, 1024]);
            black_box(tensor);
        })
    });
}
```

#### 中优先级

4. **参数化更多维度**:
   - 测试不同的通道数配置
   - 测试非方形输入（如640x480）
   - 测试不同的数据类型

5. **添加端到端流水线基准**:
```rust
fn bench_full_pipeline(c: &mut Criterion) {
    let pipeline = WiFiDensePosePipeline::new(...);
    group.bench_function("csi_to_densepose", |b| {
        b.iter(|| pipeline.run(&csi_input))
    });
}
```

#### 低优先级

6. **集成性能分析**:
   - 使用`pprof`或`flamegraph`生成火焰图
   - 添加缓存命中率测量

7. **持续集成集成**:
   - 配置CI运行基准测试
   - 存储历史性能数据
   - 自动检测性能回归

### 6.4 测试建议

运行基准测试的命令：
```bash
cd rust-port/wifi-densepose-rs/crates/wifi-densepose-nn
cargo bench --bench inference_bench
```

生成详细报告：
```bash
cargo bench --bench inference_bench -- --verbose
```

---

## 7. 总结

`inference_bench.rs` 是一个基础的神经网络推理基准测试套件，主要用于：

1. **验证张量操作性能**: 测量ReLU/Sigmoid/Tanh在典型输入尺寸下的性能
2. **建立性能基线**: 使用MockBackend测量推理框架本身的开销
3. **评估批处理策略**: 测试不同批大小对吞吐量的影响

**关键发现**:
- 当前实现使用MockBackend，无法反映真实模型推理性能
- 批处理实现为顺序执行，未利用并行化
- 缺少对ONNX后端和GPU加速的基准测试

**建议优先级**:
1. 添加真实ONNX模型基准测试
2. 实现并行批处理
3. 扩展测试覆盖更多输入配置
