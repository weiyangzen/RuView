# WiFi-DensePose Neural Network Crate 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/src`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05  
**代码版本**: 0.3.0

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-nn` 是 WiFi-DensePose Rust 移植项目的神经网络推理核心 crate，负责将 WiFi CSI（Channel State Information）信号转换为人体姿态估计结果。它是连接底层信号处理与高层应用的关键桥梁。

### 1.2 核心职责

| 职责领域 | 具体描述 |
|---------|---------|
| **多后端推理** | 支持 ONNX Runtime、tch-rs (PyTorch)、Candle 三种推理后端 |
| **模态转换** | 实现 CSI 信号到视觉特征空间的翻译（Modality Translation） |
| **DensePose 预测** | 人体部位分割（Segmentation）和 UV 坐标回归 |
| **张量抽象** | 提供跨后端的统一张量类型和操作接口 |
| **推理优化** | 支持批处理、GPU 加速、模型预热等优化手段 |

### 1.3 系统架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    应用层 (MAT/API/Desktop)                   │
├─────────────────────────────────────────────────────────────┤
│  wifi-densepose-mat  │  wifi-densepose-api  │  wifi-densepose-desktop │
├─────────────────────────────────────────────────────────────┤
│              集成层 (wifi-densepose-mat/integration)          │
│         NeuralAdapter ──► wifi-densepose-nn                  │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐│
│  │              wifi-densepose-nn (本 crate)                ││
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   ││
│  │  │   Backend    │  │  DensePose   │  │  Translator  │   ││
│  │  │   Trait      │  │    Head      │  │              │   ││
│  │  └──────────────┘  └──────────────┘  └──────────────┘   ││
│  │  ┌──────────────┐  ┌──────────────┐                      ││
│  │  │    Tensor    │  │    Onnx      │                      ││
│  │  │    Types     │  │   Backend    │                      ││
│  │  └──────────────┘  └──────────────┘                      ││
│  └─────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────┤
│              信号处理层 (wifi-densepose-signal)               │
├─────────────────────────────────────────────────────────────┤
│              硬件抽象层 (wifi-densepose-hardware)             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 模块功能概览

| 模块文件 | 功能目的 | 核心类型 |
|---------|---------|---------|
| `lib.rs` | Crate 入口，模块组织，公共导出 | `VERSION`, `NUM_BODY_PARTS` |
| `error.rs` | 错误类型定义，统一错误处理 | `NnError`, `NnResult<T>` |
| `tensor.rs` | 跨后端张量抽象 | `Tensor`, `TensorShape`, `TensorStats` |
| `inference.rs` | 推理引擎抽象，后端 trait 定义 | `Backend`, `InferenceEngine`, `InferenceOptions` |
| `onnx.rs` | ONNX Runtime 后端实现 | `OnnxBackend`, `OnnxSession` |
| `densepose.rs` | DensePose 头部网络实现 | `DensePoseHead`, `DensePoseConfig`, `DensePoseOutput` |
| `translator.rs` | CSI 到视觉特征翻译网络 | `ModalityTranslator`, `TranslatorConfig` |

### 2.2 功能点详细说明

#### 2.2.1 张量系统 (`tensor.rs`)

**目的**: 提供与后端无关的张量类型，屏蔽 ONNX/tch/Candle 的具体差异。

**关键设计**:
- 使用 `ndarray` 作为底层存储
- 枚举类型 `Tensor` 支持 1D/2D/3D/4D/ND 以及整数/浮点类型
- 提供常用激活函数（ReLU、Sigmoid、Tanh、Softmax）
- 支持张量统计（mean、std、min、max、sparsity）

#### 2.2.2 推理引擎 (`inference.rs`)

**目的**: 提供统一的推理接口，支持多种后端切换。

**关键设计**:
- `Backend` trait 定义统一接口：`run()`, `input_names()`, `output_names()`, `warmup()`
- `InferenceEngine<B>` 泛型结构体包装具体后端
- 内置 `MockBackend` 用于测试
- `WiFiDensePosePipeline` 组合 Translator + DensePose 的完整推理流程
- `EngineBuilder` 提供流畅的引擎构建 API

#### 2.2.3 ONNX 后端 (`onnx.rs`)

**目的**: 使用 `ort` crate (ONNX Runtime 2.0) 进行高性能推理。

**关键设计**:
- `OnnxSession` 包装 `ort::session::Session`
- 支持从文件或内存加载模型
- 自动处理输入/输出张量格式转换
- `parking_lot::RwLock` 保证线程安全
- 支持 warmup 预热

#### 2.2.4 DensePose 头部 (`densepose.rs`)

**目的**: 实现 DensePose 论文中的预测头部网络，输出人体部位分割和 UV 坐标。

**关键设计**:
- `DensePoseHead` 支持两种模式：
  1. **Native 模式**: 使用预加载权重进行纯 Rust 推理（实验性）
  2. **ONNX 模式**: 通过 ONNX 后端调用预训练模型（推荐）
- 输出结构：
  - `segmentation`: (batch, 25, H, W) - 24 个身体部位 + 背景
  - `uv_coordinates`: (batch, 2, H, W) - UV 纹理坐标
- 包含 `BodyPart` 枚举定义 14 个身体部位 + 背景

#### 2.2.5 模态翻译器 (`translator.rs`)

**目的**: 将 WiFi CSI 信号特征转换为与 DensePose 兼容的视觉特征表示。

**关键设计**:
- Encoder-Decoder 架构
- 支持可选的 Multi-Head Attention 机制
- 可配置的激活函数（ReLU、LeakyReLU、GELU、Sigmoid、Tanh）
- 支持 BatchNorm/InstanceNorm/LayerNorm
- 提供 `encode()` / `decode()` 分离接口用于特征分析

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 推理流程

```rust
// 1. 构建推理引擎
let engine = EngineBuilder::new()
    .cpu()
    .batch_size(4)
    .threads(8)
    .build_onnx()?;  // 或 build_mock() 用于测试

// 2. 准备输入张量
let input = Tensor::zeros_4d([1, 256, 64, 64]);

// 3. 执行推理
let output = engine.infer(&input)?;

// 4. 异步获取统计信息
let stats = engine.stats().await;
```

#### 3.1.2 完整 WiFi-DensePose 流程

```
CSI 输入 (batch, 128, H, W)
    │
    ▼
┌─────────────────────┐
│  ModalityTranslator │  CSI → 视觉特征转换
│    (Encoder-Decoder)│
└─────────────────────┘
    │
    ▼ 视觉特征 (batch, 256, H, W)
┌─────────────────────┐
│    DensePoseHead    │  特征 → 姿态估计
│  (Segmentation + UV)│
└─────────────────────┘
    │
    ├──► Segmentation: (batch, 25, H, W)
    └──► UV Coordinates: (batch, 2, H, W)
```

#### 3.1.3 Native 推理流程（实验性）

```rust
// 1. 加载权重
let weights = DensePoseWeights {
    shared_conv: vec![...],
    segmentation_head: vec![...],
    uv_head: vec![...],
};

// 2. 创建头部
let head = DensePoseHead::with_weights(config, weights)?;

// 3. 前向传播
let output = head.forward(&input)?;
```

### 3.2 数据结构

#### 3.2.1 核心配置结构

```rust
// DensePose 配置
pub struct DensePoseConfig {
    pub input_channels: usize,      // 默认: 256
    pub num_body_parts: usize,      // 默认: 24
    pub num_uv_coordinates: usize,  // 默认: 2
    pub hidden_channels: Vec<usize>, // 默认: [128, 64]
    pub kernel_size: usize,         // 默认: 3
    pub padding: usize,             // 默认: 1
    pub dropout_rate: f32,          // 默认: 0.1
    pub use_fpn: bool,              // 默认: false
    pub fpn_levels: Vec<usize>,     // 默认: [2, 3, 4, 5]
    pub output_stride: usize,       // 默认: 4
}

// 翻译器配置
pub struct TranslatorConfig {
    pub input_channels: usize,      // 默认: 128 (CSI 维度)
    pub hidden_channels: Vec<usize>, // 默认: [256, 512, 256]
    pub output_channels: usize,     // 默认: 256 (视觉特征维度)
    pub kernel_size: usize,         // 默认: 3
    pub stride: usize,              // 默认: 1
    pub padding: usize,             // 默认: 1
    pub dropout_rate: f32,          // 默认: 0.1
    pub activation: ActivationType, // 默认: ReLU
    pub normalization: NormalizationType, // 默认: BatchNorm
    pub use_attention: bool,        // 默认: false
    pub attention_heads: usize,     // 默认: 8
}

// 推理选项
pub struct InferenceOptions {
    pub batch_size: usize,          // 默认: 1
    pub use_gpu: bool,              // 默认: false
    pub gpu_device_id: usize,       // 默认: 0
    pub num_threads: usize,         // 默认: 4
    pub optimize: bool,             // 默认: true
    pub memory_limit: usize,        // 默认: 0 (无限制)
    pub profiling: bool,            // 默认: false
}
```

#### 3.2.2 张量枚举

```rust
pub enum Tensor {
    Float1D(Array1<f32>),
    Float2D(Array2<f32>),
    Float3D(Array3<f32>),
    Float4D(Array4<f32>),      // 主要使用: (N, C, H, W)
    FloatND(ArrayD<f32>),
    Int1D(Array1<i64>),
    Int2D(Array2<i64>),
    IntND(ArrayD<i64>),
}
```

#### 3.2.3 权重结构

```rust
// DensePose 权重
pub struct DensePoseWeights {
    pub shared_conv: Vec<ConvLayerWeights>,
    pub segmentation_head: Vec<ConvLayerWeights>,
    pub uv_head: Vec<ConvLayerWeights>,
}

pub struct ConvLayerWeights {
    pub weight: Array4<f32>,           // (out_c, in_c, kH, kW)
    pub bias: Option<Array1<f32>>,     // (out_c,)
    pub bn_gamma: Option<Array1<f32>>, // BatchNorm 参数
    pub bn_beta: Option<Array1<f32>>,
    pub bn_mean: Option<Array1<f32>>,
    pub bn_var: Option<Array1<f32>>,
}

// 翻译器权重
pub struct TranslatorWeights {
    pub encoder: Vec<ConvBlockWeights>,
    pub decoder: Vec<ConvBlockWeights>,
    pub attention: Option<AttentionWeights>,
}

pub struct AttentionWeights {
    pub query_weight: Array2<f32>,
    pub key_weight: Array2<f32>,
    pub value_weight: Array2<f32>,
    pub output_weight: Array2<f32>,
    pub output_bias: Array1<f32>,
}
```

### 3.3 协议与接口

#### 3.3.1 Backend Trait 协议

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

#### 3.3.2 错误类型协议

```rust
pub enum NnError {
    Config(String),                    // 配置验证错误
    ModelLoad(String),                 // 模型加载错误
    Inference(String),                 // 推理执行错误
    ShapeMismatch { expected: Vec<usize>, actual: Vec<usize> },
    InvalidInput(String),              // 输入数据错误
    BackendUnavailable(String),        // 后端不可用
    OnnxRuntime(ort::Error),           // ONNX Runtime 错误
    Io(std::io::Error),                // IO 错误
    Serialization(serde_json::Error),  // 序列化错误
    TensorOp(String),                  // 张量操作错误
    Unsupported(String),               // 不支持的操作
}
```

### 3.4 关键算法实现

#### 3.4.1 Native 卷积实现 (`densepose.rs`)

```rust
fn apply_conv_layer(&self, input: &Array4<f32>, weights: &ConvLayerWeights) 
    -> NnResult<Array4<f32>> {
    // 简单的直接卷积实现（非优化版本）
    // 时间复杂度: O(batch * out_c * in_c * kH * kW * outH * outW)
    
    for b in 0..batch {
        for oc in 0..out_channels {
            for oh in 0..out_height {
                for ow in 0..out_width {
                    let mut sum = 0.0f32;
                    for ic in 0..in_channels {
                        for kh in 0..kernel_h {
                            for kw in 0..kernel_w {
                                // 卷积计算...
                            }
                        }
                    }
                    // 应用偏置和 BatchNorm
                }
            }
        }
    }
}
```

**注意**: 当前实现为朴素嵌套循环，未使用 SIMD 或并行优化。

#### 3.4.2 Batch Normalization

```rust
let scale = gamma[c] / (var[c] + eps).sqrt();
let shift = beta[c] - mean[c] * scale;
output[[b, c, h, w]] = output[[b, c, h, w]] * scale + shift;
```

#### 3.4.3 注意力机制（简化版）

```rust
fn apply_attention(&self, input: &Array4<f32>, weights: &AttentionWeights) 
    -> NnResult<(Array4<f32>, Array4<f32>)> {
    // 当前实现为 identity attention（占位符）
    // 实际应实现: Q @ K^T / sqrt(d_k) @ V
    let attention_weights = Array4::from_elem(
        (batch, heads, seq_len, seq_len), 
        1.0 / seq_len as f32
    );
    Ok((input.clone(), attention_weights))
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/
├── Cargo.toml                    # 包配置，特性定义
├── src/
│   ├── lib.rs                    # 模块组织，公共导出 (71 lines)
│   ├── error.rs                  # 错误类型定义 (92 lines)
│   ├── tensor.rs                 # 张量抽象与操作 (436 lines)
│   ├── inference.rs              # 推理引擎与 Backend trait (569 lines)
│   ├── onnx.rs                   # ONNX Runtime 后端 (463 lines)
│   ├── densepose.rs              # DensePose 头部实现 (589 lines)
│   └── translator.rs             # 模态翻译器实现 (739 lines)
└── benches/
    └── inference_bench.rs        # Criterion 性能基准测试 (121 lines)
```

### 4.2 关键代码路径

#### 4.2.1 推理入口路径

```
EngineBuilder::build_onnx() 
    → OnnxBackend::from_file()
    → OnnxSession::from_file()
    → Session::builder() [ort crate]
    → InferenceEngine::new(backend, options)
```

**文件**: `src/inference.rs:491-498`, `src/onnx.rs:198-214`

#### 4.2.2 单次推理路径

```
InferenceEngine::infer(input)
    → Backend::run_single(input)
    → OnnxBackend::run()
    → OnnxSession::run()
    → ort::Session::run()
    → 输出 Tensor
```

**文件**: `src/inference.rs:302-318`, `src/onnx.rs:266-268`

#### 4.2.3 DensePose Native 推理路径

```
DensePoseHead::forward(input)
    → validate_input(input)
    → forward_native(input)
    → apply_conv_layer() [循环]
    → apply_relu()
    → 输出 DensePoseOutput
```

**文件**: `src/densepose.rs:240-285`

#### 4.2.4 张量操作路径

```
Tensor::softmax(axis)
    → Float4D 分支
    → ndarray fold/mapv/sum 操作
    → 返回 Tensor::Float4D
```

**文件**: `src/tensor.rs:269-278`

### 4.3 测试路径

| 测试类型 | 路径 | 说明 |
|---------|------|------|
| 单元测试 | 各 `src/*.rs` 文件底部 `#[cfg(test)]` 模块 | 使用 MockBackend，无需真实模型 |
| 基准测试 | `benches/inference_bench.rs` | Criterion 框架，测试 tensor ops 和推理吞吐量 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `ndarray` | 张量存储与基础操作 | 0.15 |
| `ort` | ONNX Runtime 绑定 | 2.0.0-rc.11 |
| `tch` | PyTorch 绑定 (可选) | 0.14 |
| `candle-core` | HuggingFace Candle (可选) | 0.4 |
| `tokio` | 异步运行时 (stats 更新) | 1.35 |
| `parking_lot` | 高性能同步原语 | 0.12 |
| `serde` | 配置序列化 | 1.0 |
| `tracing` | 结构化日志 | 0.1 |
| `thiserror` | 错误派生宏 | 1.0 |

### 5.2 内部依赖

| Crate | 关系 | 说明 |
|-------|------|------|
| `wifi-densepose-mat` | 被调用方 | 通过 `integration/neural_adapter.rs` 使用本 crate |
| `wifi-densepose-core` | 同级 | 共享基础类型定义 |
| `wifi-densepose-signal` | 上游 | 提供预处理后的 CSI 数据 |

### 5.3 调用方分析

#### 5.3.1 wifi-densepose-mat (主要调用方)

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/integration/neural_adapter.rs`

```rust
// 当前实现为占位符，计划集成 onnx 功能
pub fn load_models(&mut self, _model_path: &str) -> Result<(), AdapterError> {
    // In production, this would load ONNX models using wifi-densepose-nn
    self.models_loaded = true;
    Ok(())
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/ml/mod.rs`

```rust
// 定义 MlError 包含 NnError 转换
#[error("Neural network error: {0}")]
NeuralNetwork(#[from] wifi_densepose_nn::NnError),
```

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/ml/debris_model.rs`

```rust
#[cfg(feature = "onnx")]
use wifi_densepose_nn::{OnnxBackend, OnnxSession, InferenceOptions, Tensor, TensorShape};

// DebrisModel::from_onnx() 中使用 OnnxSession
let session = OnnxSession::from_file(path_ref, &options)?;
```

### 5.4 特性标志

```toml
[features]
default = ["onnx"]
onnx = ["ort"]                    # ONNX Runtime 支持
tch-backend = ["tch"]             # PyTorch 支持（未完全实现）
candle-backend = ["candle-core", "candle-nn"]  # Candle 支持（未完全实现）
cuda = ["onnx"]                   # CUDA 支持标志
tensorrt = ["onnx"]               # TensorRT 支持标志
all-backends = ["onnx", "tch-backend", "candle-backend"]
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| Native 卷积未优化 | **高** | `apply_conv_layer` 使用 7 层嵌套循环，无 SIMD/并行/缓存优化 |
| 注意力机制占位 | **中** | `apply_attention` 返回 identity，未实现实际注意力计算 |
| 内存拷贝开销 | **中** | ONNX 输入/输出转换存在多次内存拷贝 |
| 无 GPU 内核 | **中** | Native 实现仅支持 CPU，无 CUDA 内核 |

#### 6.1.2 功能风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| tch/candle 后端未实现 | **中** | 虽然定义了特性标志，但 `src/lib.rs` 中仅导出 onnx 模块 |
| 权重加载未实现 | **中** | `DensePoseWeights`/`TranslatorWeights` 结构定义完善，但无实际加载代码 |
| 动态形状支持有限 | **低** | ONNX 输入形状目前固定，缺乏动态 batch 支持 |

#### 6.1.3 代码风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| `unsafe_code` 禁止 | **低** | `#![deny(unsafe_code)]` 限制了底层优化可能性 |
| 测试覆盖率有限 | **中** | 主要测试 MockBackend，缺少真实 ONNX 模型测试 |
| 错误处理链 | **低** | 部分错误转换可能丢失原始错误上下文 |

### 6.2 边界条件

#### 6.2.1 输入约束

```rust
// DensePoseHead 输入验证
pub fn validate_input(&self, input: &Tensor) -> NnResult<()> {
    if shape.ndim() != 4 {
        return Err(NnError::shape_mismatch(...));
    }
    if shape.dim(1) != Some(self.config.input_channels) {
        return Err(NnError::invalid_input(...));
    }
    // 注意: 不验证 batch_size、height、width 的动态范围
}
```

#### 6.2.2 资源约束

- **内存**: `InferenceOptions.memory_limit` 当前未实际生效
- **线程**: `num_threads` 传递给 ONNX，但 Native 实现单线程
- **GPU**: 仅 ONNX 后端支持，需显式启用 `use_gpu: true`

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **卷积优化**
   ```rust
   // 建议: 使用 ndarray 的并行迭代或引入 gemm 库
   use rayon::prelude::*;
   // 或使用 Intel MKL/OpenBLAS 进行矩阵乘法优化
   ```

2. **注意力机制完整实现**
   ```rust
   // 当前占位实现需替换为实际注意力计算
   fn apply_attention(&self, input: &Array4<f32>, weights: &AttentionWeights) 
       -> NnResult<(Array4<f32>, Array4<f32>)> {
       // 实现: Q @ K^T / sqrt(d_k) @ V
   }
   ```

3. **权重加载实现**
   - 支持 SafeTensors 格式加载
   - 支持 PyTorch 状态字典转换

#### 6.3.2 中期改进

1. **动态形状支持**
   ```rust
   // 支持动态 batch size
   pub fn infer_dynamic(&self, inputs: Vec<Tensor>) -> NnResult<Vec<Tensor>>;
   ```

2. **批处理优化**
   - 实现真正的批处理（当前 `infer_batch` 只是循环调用）
   - 支持输入 padding 和 unpadding

3. **内存池**
   - 实现张量内存池，减少分配开销
   - 使用 `memmap2` 进行大模型内存映射

#### 6.3.3 长期改进

1. **WASM 支持**
   - 为 `wifi-densepose-wasm-edge` 提供纯 Rust 推理
   - 使用 `candle` 作为 WASM 后端

2. **量化支持**
   - INT8/FP16 量化推理
   - 动态量化校准

3. **图优化**
   - 算子融合（Conv+BN+ReLU）
   - 常量折叠
   - 死代码消除

### 6.4 测试建议

```rust
// 建议添加的测试类型

// 1. 真实 ONNX 模型测试（需准备测试模型）
#[test]
#[ignore = "requires test model"]
fn test_onnx_inference_with_real_model() { }

// 2. 性能回归测试
#[bench]
fn bench_conv_optimized_vs_naive(b: &mut Bencher) { }

// 3. 数值精度测试
#[test]
fn test_numerical_accuracy() {
    // 对比 Rust 实现与 PyTorch 参考输出
}

// 4. 并发安全测试
#[tokio::test]
async fn test_concurrent_inference() { }
```

---

## 7. 附录

### 7.1 常量定义

```rust
pub const VERSION: &str = env!("CARGO_PKG_VERSION");  // "0.3.0"
pub const NUM_BODY_PARTS: usize = 24;
pub const NUM_UV_COORDINATES: usize = 2;
pub const DEFAULT_HIDDEN_CHANNELS: &[usize] = &[256, 128, 64];
```

### 7.2 BodyPart 枚举映射

| Index | BodyPart | 说明 |
|-------|----------|------|
| 0 | Background | 背景 |
| 1 | Torso | 躯干 |
| 2 | RightHand | 右手 |
| 3 | LeftHand | 左手 |
| 4 | LeftFoot | 左脚 |
| 5 | RightFoot | 右脚 |
| 6 | UpperLegRight | 右大腿 |
| 7 | UpperLegLeft | 左大腿 |
| 8 | LowerLegRight | 右小腿 |
| 9 | LowerLegLeft | 左小腿 |
| 10 | UpperArmLeft | 左上臂 |
| 11 | UpperArmRight | 右上臂 |
| 12 | LowerArmLeft | 左前臂 |
| 13 | LowerArmRight | 右前臂 |
| 14 | Head | 头部 |

### 7.3 代码统计

| 文件 | 行数 | 主要功能 |
|------|------|---------|
| `lib.rs` | 71 | 模块组织 |
| `error.rs` | 92 | 错误定义 |
| `tensor.rs` | 436 | 张量系统 |
| `inference.rs` | 569 | 推理引擎 |
| `onnx.rs` | 463 | ONNX 后端 |
| `densepose.rs` | 589 | DensePose 实现 |
| `translator.rs` | 739 | 模态翻译 |
| **总计** | **~2960** | **核心实现** |

---

*文档结束*
