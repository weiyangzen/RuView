# wifi-densepose-nn/Cargo.toml 深度研究报告

> 研究对象：`rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/Cargo.toml`  
> 研究范围：该 crate 的全部源码、测试、基准测试、调用方依赖关系及 workspace 配置  
> 执行器：kimi (k2p5)  
> 研究日期：2026-04-05

---

## 一、场景与职责

### 1.1 定位

`wifi-densepose-nn` 是 WiFi-DensePose 项目（rust-port）的**神经网络推理核心 crate**，负责将经过信号处理后的 WiFi CSI（Channel State Information）特征映射到 DensePose 人体表面预测结果。它是整个系统中连接信号处理层（`wifi-densepose-signal`）与上层应用（`wifi-densepose-api`、`wifi-densepose-mat`）的关键桥梁。

### 1.2 核心职责

1. **多后端神经网络推理**：支持 ONNX Runtime（默认）、PyTorch（tch-rs）、Candle 三种推理后端，允许模型在 CPU、CUDA GPU 或 TensorRT 上运行。
2. **DensePose 头部网络**：实现人体部位分割（24 个部位 + 背景）和 UV 坐标回归。
3. **模态转换器（Modality Translator）**：将 CSI 特征空间转换到视觉特征空间，弥合 WiFi 信号与图像姿态估计之间的域差距。
4. **统一推理引擎抽象**：通过 `Backend` trait 和 `InferenceEngine` 提供与后端无关的推理接口。
5. **性能监控**：内置推理统计（InferenceStats）用于跟踪延迟分布。

### 1.3 在 Workspace 中的位置

```
wifi-densepose-rs/ (workspace root)
├── crates/
│   ├── wifi-densepose-core/      # 基础类型与 trait (NeuralInference)
│   ├── wifi-densepose-signal/    # CSI 信号处理 → 输出特征给 nn
│   ├── wifi-densepose-nn/        # ← 本 crate：神经网络推理
│   ├── wifi-densepose-mat/       # 调用方：灾难幸存者检测，依赖 nn
│   ├── wifi-densepose-train/     # 调用方：训练管道，依赖 nn
│   ├── wifi-densepose-api/       # REST API 层，间接依赖
│   └── ...
```

- **被调用方**：`wifi-densepose-mat`（通过 `neural_adapter.rs` 集成）、`wifi-densepose-train`
- **调用方/依赖**：`wifi-densepose-core`（trait 定义）、`wifi-densepose-signal`（输入数据）

---

## 二、功能点目的

### 2.1 Feature Flags（功能开关）

| Feature | 默认值 | 目的 |
|---------|--------|------|
| `onnx` | ✓ | 启用 ONNX Runtime 后端（`ort` crate），通过 `ort` 绑定加载 `.onnx` 模型 |
| `tch-backend` | ✗ | 启用 PyTorch 后端（`tch` crate），通过 libtorch FFI 进行推理 |
| `candle-backend` | ✗ | 启用 Candle 纯 Rust 后端（`candle-core` + `candle-nn`） |
| `cuda` | ✗ | GPU 加速（当前仅作为 `onnx` 的 alias，未实现独立 CUDA 支持） |
| `tensorrt` | ✗ | TensorRT 优化推理（同样仅作为 `onnx` 的 alias） |
| `all-backends` | ✗ | 同时启用 onnx + tch + candle |

**设计意图**：
- 默认仅启用 ONNX，因为 `ort` 是最成熟、部署最方便的后端。
- `cuda` 和 `tensorrt` 目前只是 `onnx` 的 alias（`cuda = ["onnx"]`），说明 CUDA/TensorRT 执行提供者的配置是通过 `ort` 的 API 在运行时完成的，而非编译时 feature 控制。这是一种务实的简化，但留下了扩展空间。

### 2.2 模块功能映射

| 源码模块 | 功能目的 |
|----------|----------|
| `lib.rs` | Crate 入口：模块声明、公共 re-export、prelude、常量定义（`NUM_BODY_PARTS=24`） |
| `inference.rs` | 核心抽象：`Backend` trait、`InferenceEngine`、推理选项、统计、Pipeline、Builder |
| `onnx.rs` | ONNX Runtime 具体实现：`OnnxBackend`、`OnnxSession`、模型元数据加载 |
| `densepose.rs` | DensePose 头部：配置、权重结构、前向传播（native + mock）、后处理、BodyPart 枚举 |
| `translator.rs` | 模态转换器：CSI→视觉特征、编码器-解码器结构、注意力机制、损失计算 |
| `tensor.rs` | 张量抽象：`Tensor` enum（支持 1D-4D + ND）、`TensorShape`、激活函数、统计 |
| `error.rs` | 错误类型：`NnError` enum，涵盖配置、模型加载、推理、形状不匹配等错误 |

---

## 三、具体技术实现

### 3.1 关键数据结构

#### 3.1.1 Tensor 枚举（`tensor.rs:124-142`）

```rust
pub enum Tensor {
    Float1D(Array1<f32>), Float2D(Array2<f32>), Float3D(Array3<f32>),
    Float4D(Array4<f32>), FloatND(ArrayD<f32>),
    Int1D(Array1<i64>), Int2D(Array2<i64>), IntND(ArrayD<i64>),
}
```

- **设计选择**：使用 enum 而非泛型，是为了在不同后端间保持统一的张量表示，同时避免动态分发开销。
- **限制**：仅支持 `f32` 和 `i64` 两种数据类型，不支持 `f16` 或 `bfloat16`，这在 GPU 推理中可能成为内存瓶颈。

#### 3.1.2 Backend Trait（`inference.rs:97-151`）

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

- `Send + Sync` 约束确保 Backend 可安全地跨线程共享，支持并发推理。
- `run_single` 提供了默认实现，通过 `input_names()[0]` 获取第一个输入名，简化了单输入模型的使用。

#### 3.1.3 InferenceEngine（`inference.rs:227-353`）

```rust
pub struct InferenceEngine<B: Backend> {
    backend: B,
    options: InferenceOptions,
    stats: Arc<RwLock<InferenceStats>>,
}
```

- 使用泛型参数 `B: Backend` 实现零成本抽象。
- 统计信息通过 `tokio::sync::RwLock` 保护，在 `infer()` 方法中通过 `tokio::spawn` 异步更新，避免阻塞推理路径。
- **潜在问题**：`tokio::spawn` 在同步上下文中调用（`infer` 是同步方法），如果未在 tokio runtime 中运行会导致 panic。

#### 3.1.4 OnnxBackend（`onnx.rs:183-194`）

```rust
pub struct OnnxBackend {
    session: Arc<parking_lot::RwLock<OnnxSession>>,
    options: InferenceOptions,
}
```

- 使用 `parking_lot::RwLock`（非 tokio 的异步锁）保护 ONNX session，因为 `ort::Session::run()` 是同步操作。
- `Arc` 包装允许 Backend 被克隆和共享。

### 3.2 关键流程

#### 3.2.1 ONNX 推理流程（`onnx.rs:123-179`）

```
OnnxSession::run(inputs: HashMap<String, Tensor>)
  ├── 获取第一个输入名
  ├── 将 Tensor::Float4D → ndarray::Array4<f32>
  ├── 转换为 ort::value::Tensor (shape: Vec<i64>, data: Vec<f32>)
  ├── 调用 ort::inputs![] 宏构建输入
  ├── session.run(session_inputs) → ort 执行推理
  └── 提取输出：ort::Value → Tensor::Float4D/FloatND
```

**关键细节**：
- 当前实现仅处理第一个输入（`first_input_name`），多输入模型支持不完整。
- 输出维度判断：如果 `dims.len() == 4` 则创建 `Float4D`，否则创建 `FloatND`。这种启发式可能无法处理某些特殊的 3D 输出。
- 使用 `ort 2.0-rc.11` API：`session.inputs()`、`session.outputs()`、`output.try_extract_tensor::<f32>()`。

#### 3.2.2 DensePose 前向传播（`densepose.rs:240-285`）

```
DensePoseHead::forward(input)
  ├── validate_input(input) → 检查 4D 形状和通道数
  ├── 检查 weights 是否存在
  ├── forward_native(input)
  │   ├── 共享卷积层（ReLU 激活）
  │   ├── 分割分支 → segmentation_head
  │   ├── UV 回归分支 → uv_head + sigmoid
  │   └── 返回 DensePoseOutput { segmentation, uv_coordinates, confidence: None }
  └── 或返回错误（无权重）
```

**卷积实现**（`apply_conv_layer`，`densepose.rs:315-377`）：
- 纯 Rust 实现，六重嵌套循环（batch × out_channels × out_height × out_width × in_channels × kernel_h × kernel_w）。
- **性能问题**：这是 O(n⁷) 复杂度的朴素实现，未使用 im2col、Winograd 或任何 SIMD 优化。对于生产环境的大模型完全不现实。
- 支持 Batch Normalization（如果权重中包含 gamma/beta/mean/var）。

#### 3.2.3 模态转换器前向传播（`translator.rs:341-387`）

```
ModalityTranslator::forward_native(input)
  ├── Encoder: 逐层卷积块（带下采样 stride=2）
  │   └── 收集 encoder_outputs 用于 skip connections
  ├── Attention (可选): 当前为 stub 实现（返回 identity attention）
  ├── Decoder: 逐层反卷积块（2x 上采样）
  └── Final: tanh 归一化
```

**反卷积实现**（`apply_deconv_block`，`translator.rs:461-497`）：
- 使用 nearest-neighbor 上采样 + 1×1 卷积近似转置卷积。
- 这种近似在通道数匹配时有效，但无法精确复现标准转置卷积的行为。

#### 3.2.4 WiFiDensePosePipeline（`inference.rs:356-426`）

```
WiFiDensePosePipeline::run(csi_input)
  ├── Step 1: translator_backend.run_single(csi_input) → visual_features
  ├── Step 2: densepose_backend.run({"features": visual_features})
  │   ├── 提取 "segmentation" 输出
  │   └── 提取 "uv_coordinates" 输出
  └── 返回 DensePoseOutput
```

这是端到端推理流程的封装，但目前 Pipeline 结构体本身没有实现 `Backend` trait，不能直接作为 Backend 使用。

### 3.3 配置与默认值

#### 3.3.1 InferenceOptions（`inference.rs:17-66`）

```rust
pub struct InferenceOptions {
    pub batch_size: usize,      // default: 1
    pub use_gpu: bool,          // default: false
    pub gpu_device_id: usize,   // default: 0
    pub num_threads: usize,     // default: 4
    pub optimize: bool,         // default: true
    pub memory_limit: usize,    // default: 0 (unlimited)
    pub profiling: bool,        // default: false
}
```

- `optimize` 和 `memory_limit` 当前仅作为配置字段存在，未在 ONNX session 创建时实际传递给 `ort`。
- `profiling` 同样未实现。

#### 3.3.2 DensePoseConfig（`densepose.rs:14-43`）

```rust
pub struct DensePoseConfig {
    pub input_channels: usize,      // default: 256
    pub num_body_parts: usize,      // default: 24
    pub num_uv_coordinates: usize,  // default: 2
    pub hidden_channels: Vec<usize>,// default: [128, 64]
    pub kernel_size: usize,         // default: 3
    pub padding: usize,             // default: 1
    pub dropout_rate: f32,          // default: 0.1
    pub use_fpn: bool,              // default: false
    pub fpn_levels: Vec<usize>,     // default: [2, 3, 4, 5]
    pub output_stride: usize,       // default: 4
}
```

- `use_fpn` 和 `fpn_levels` 当前仅为配置字段，未在 `forward_native` 中实现 FPN 逻辑。

#### 3.3.3 TranslatorConfig（`translator.rs:14-46`）

```rust
pub struct TranslatorConfig {
    pub input_channels: usize,      // default: 128 (CSI 特征维度)
    pub hidden_channels: Vec<usize>,// default: [256, 512, 256]
    pub output_channels: usize,     // default: 256 (视觉特征维度)
    pub kernel_size: usize,         // default: 3
    pub stride: usize,              // default: 1
    pub padding: usize,             // default: 1
    pub dropout_rate: f32,          // default: 0.1
    pub activation: ActivationType, // default: ReLU
    pub normalization: NormalizationType, // default: BatchNorm
    pub use_attention: bool,        // default: false
    pub attention_heads: usize,     // default: 8
}
```

- `dropout_rate` 和 `normalization` 当前未在 `forward_native` 中实际应用。

### 3.4 测试覆盖

| 测试文件 | 覆盖内容 |
|----------|----------|
| `inference.rs` (tests) | InferenceOptions 构建、MockBackend、EngineBuilder、InferenceStats、异步 infer |
| `onnx.rs` (tests) | OnnxBackendBuilder、TensorSpec（无实际 ONNX 模型测试） |
| `densepose.rs` (tests) | Config 验证、DensePoseHead 创建、无权重错误、mock forward、BodyPart 枚举 |
| `translator.rs` (tests) | Config 验证、Translator 创建、无权重错误、mock forward、encode/decode 错误、激活类型、损失计算 |
| `tensor.rs` (tests) | TensorShape、Tensor 创建、激活函数、广播兼容性 |
| `benches/inference_bench.rs` | 张量操作、DensePose/Translator 推理（MockBackend）、批处理推理 |

**测试缺口**：
- 无实际 ONNX 模型加载测试（需要真实 `.onnx` 文件）。
- 无 GPU/CUDA 相关测试。
- 无 `forward_native` 的完整权重加载测试（需要真实权重数据）。
- 无并发/线程安全测试。

---

## 四、关键代码路径与文件引用

### 4.1 完整文件清单

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/
├── Cargo.toml              # 本研究对象
├── README.md               # 文档（非研究目标）
├── benches/
│   └── inference_bench.rs  # Criterion 基准测试
└── src/
    ├── lib.rs              # 入口：模块声明、re-export、常量
    ├── inference.rs        # Backend trait、InferenceEngine、Pipeline、Builder (569 行)
    ├── onnx.rs             # OnnxBackend、OnnxSession (463 行)
    ├── densepose.rs        # DensePoseHead、配置、权重、BodyPart (589 行)
    ├── translator.rs       # ModalityTranslator、编码器-解码器 (739 行)
    ├── tensor.rs           # Tensor、TensorShape、激活函数 (436 行)
    └── error.rs            # NnError、NnResult (92 行)
```

### 4.2 核心调用链

#### 端到端推理调用链：

```
[调用方] wifi-densepose-mat/src/integration/neural_adapter.rs
    └── NeuralAdapter::classify_breathing() / classify_heartbeat()
        └── (当前为 stub，注释说明将来使用 wifi-densepose-nn)

[调用方] wifi-densepose-train/src/bin/train.rs (推断)
    └── 训练过程中可能调用 nn crate 进行验证推理

[本 crate] lib.rs
    └── prelude / re-exports
        ├── inference.rs
        │   ├── Backend trait
        │   ├── InferenceEngine<B>
        │   ├── WiFiDensePosePipeline<B>
        │   └── EngineBuilder
        ├── onnx.rs (feature = "onnx")
        │   ├── OnnxBackend
        │   ├── OnnxSession
        │   └── OnnxBackendBuilder
        ├── densepose.rs
        │   ├── DensePoseHead
        │   ├── DensePoseConfig
        │   └── DensePoseOutput
        ├── translator.rs
        │   ├── ModalityTranslator
        │   ├── TranslatorConfig
        │   └── TranslatorOutput
        └── tensor.rs
            ├── Tensor
            └── TensorShape
```

### 4.3 关键常量

| 常量 | 定义位置 | 值 | 含义 |
|------|----------|-----|------|
| `NUM_BODY_PARTS` | `lib.rs:65` | 24 | DensePose 标准人体部位数（不含背景） |
| `NUM_UV_COORDINATES` | `lib.rs:68` | 2 | UV 坐标维度（U 和 V） |
| `DEFAULT_HIDDEN_CHANNELS` | `lib.rs:71` | `[256, 128, 64]` | 默认隐藏层通道数 |

---

## 五、依赖与外部交互

### 5.1 直接依赖（Cargo.toml [dependencies]）

| 依赖 | 版本 | 用途 |
|------|------|------|
| `thiserror` | workspace | 错误类型派生宏 |
| `anyhow` | workspace | 通用错误处理 |
| `serde` | workspace | 配置序列化/反序列化 |
| `serde_json` | workspace | JSON 配置支持 |
| `tracing` | workspace | 结构化日志 |
| `ndarray` | workspace | N 维数组（张量底层） |
| `num-traits` | workspace | 数值 trait |
| `ort` | workspace, optional | ONNX Runtime Rust 绑定（`onnx` feature） |
| `tch` | workspace, optional | PyTorch Rust 绑定（`tch-backend` feature） |
| `candle-core` | workspace, optional | Candle 核心（`candle-backend` feature） |
| `candle-nn` | workspace, optional | Candle 神经网络层（`candle-backend` feature） |
| `tokio` | workspace | 异步运行时（仅使用 `sync`、`rt` features） |
| `parking_lot` | "0.12" | 高性能同步原语（RwLock） |
| `memmap2` | "0.9" | 内存映射文件（预留，当前未在源码中使用） |

### 5.2 开发依赖

| 依赖 | 用途 |
|------|------|
| `criterion` | 基准测试框架 |
| `proptest` | 属性测试 |
| `tokio` (rt-multi-thread, macros) | 异步测试支持 |
| `tempfile` | 临时文件（测试用） |

### 5.3 Workspace 级依赖版本

```toml
# 来自 workspace Cargo.toml
ort = { version = "2.0.0-rc.11" }      # ONNX Runtime (RC 版本)
tch = "0.14"                           # PyTorch
candle-core = "0.4"                    # Hugging Face Candle
candle-nn = "0.4"
ndarray = { version = "0.15", features = ["serde"] }
```

**注意**：`ort` 使用的是 `2.0.0-rc.11` 预发布版本，API 可能不稳定。

### 5.4 调用方依赖关系

| 调用方 Crate | 依赖声明 | 使用方式 |
|--------------|----------|----------|
| `wifi-densepose-mat` | `wifi-densepose-nn = { path = "../wifi-densepose-nn" }` | `neural_adapter.rs` 中预留集成点（当前为 stub） |
| `wifi-densepose-train` | `wifi-densepose-nn = { path = "../wifi-densepose-nn" }` | 训练管道中用于模型验证推理 |

### 5.5 外部系统交互

- **ONNX Runtime**：通过 `ort` crate 加载 `.onnx` 模型文件，支持 CPU 和 GPU 执行提供者。
- **PyTorch/libtorch**：通过 `tch` crate 的 FFI 绑定（`tch-backend` feature 启用时）。
- **文件系统**：`OnnxBackend::from_file()` 从文件系统加载模型；`memmap2` 预留用于内存映射模型权重（当前未使用）。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: `ort` RC 版本 API 不稳定
- **风险等级**：中
- **描述**：`ort = "2.0.0-rc.11"` 是预发布版本，API 可能在正式版中变化。
- **证据**：`onnx.rs` 中使用了 `session.inputs()`、`session.outputs()`、`output.try_extract_tensor::<f32>()` 等 ort 2.0 特有 API。
- **建议**：升级到 `ort 2.0` 正式版后需验证兼容性。

#### R2: `tokio::spawn` 在同步方法中调用
- **风险等级**：高
- **描述**：`InferenceEngine::infer()` 是同步方法，但内部调用 `tokio::spawn` 更新统计信息。如果在非 tokio runtime 环境中调用会导致 panic。
- **代码位置**：`inference.rs:311-315`
- **建议**：使用 `std::sync::Mutex` 替代 `tokio::sync::RwLock`，或改用 `std::thread::spawn` 进行后台更新。

#### R3: 朴素卷积实现性能极差
- **风险等级**：高
- **描述**：`apply_conv_layer` 和 `apply_conv_block` 使用七重嵌套循环实现卷积，时间复杂度 O(n⁷)，无任何 SIMD/并行优化。
- **代码位置**：`densepose.rs:315-377`、`translator.rs:408-458`
- **建议**：对于 native 推理，应使用 `ndarray` 的广播操作或集成 `matrixmultiply` 等优化库；生产环境应优先使用 ONNX/Candle 后端。

#### R4: 多输入模型支持不完整
- **风险等级**：中
- **描述**：`OnnxSession::run()` 仅处理第一个输入（`first_input_name`），多输入 ONNX 模型无法正确推理。
- **代码位置**：`onnx.rs:123-130`
- **建议**：遍历所有 `input_names` 构建完整的输入 map。

#### R5: `cuda` 和 `tensorrt` feature 为空壳
- **风险等级**：低
- **描述**：`cuda = ["onnx"]` 和 `tensorrt = ["onnx"]` 只是 `onnx` 的 alias，没有实际的 CUDA/TensorRT 编译时配置。
- **建议**：要么移除这些 feature（因为 CUDA/TensorRT 配置通过 `ort` 运行时 API 完成），要么添加实际的编译时依赖（如 `ort/cuda`、`ort/tensorrt`）。

#### R6: `memmap2` 未实际使用
- **风险等级**：低
- **描述**：`memmap2 = "0.9"` 在 Cargo.toml 中声明，但在整个源码中未被引用。
- **建议**：要么实现内存映射模型加载，要么移除该依赖。

#### R7: 注意力机制为 stub 实现
- **风险等级**：中
- **描述**：`apply_attention` 方法返回 identity attention（`1.0 / seq_len` 的均匀权重），未实现真正的 multi-head self-attention。
- **代码位置**：`translator.rs:539-563`
- **建议**：实现完整的 attention 计算（Q·K^T / sqrt(d_k) → softmax → ·V）。

#### R8: 无 unsafe 代码声明与实际矛盾
- **风险等级**：低
- **描述**：`lib.rs` 声明 `#![deny(unsafe_code)]`，但 `ort` 和 `tch` 底层都包含大量 unsafe FFI 代码。这个声明只适用于本 crate 的源码，不适用于依赖。
- **建议**：添加注释说明该声明的范围。

### 6.2 边界情况

| 边界情况 | 当前行为 | 期望行为 |
|----------|----------|----------|
| 无权重调用 `DensePoseHead::forward()` | 返回错误 "No model weights loaded" | ✓ 正确 |
| 输入形状不匹配 | 返回 `NnError::ShapeMismatch` | ✓ 正确 |
| ONNX 模型加载失败 | 返回 `NnError::ModelLoad` | ✓ 正确 |
| 空输入 HashMap | `run_single` 返回 "No input names defined" | ✓ 正确 |
| Batch size = 0 | 未显式检查，可能导致空输出 | 应添加验证 |
| GPU 不可用但 `use_gpu=true` | `is_available()` 返回 true（OnnxBackend 硬编码） | 应实际检测 GPU 可用性 |

### 6.3 改进建议

#### S1: 性能优化
- **优先级**：高
- **措施**：
  1. 使用 `ndarray` 的 `dot` 和 `axis_iter` 优化卷积实现，或集成 `matrixmultiply` crate。
  2. 使用 `rayon` 并行化卷积循环。
  3. 对于生产部署，优先使用 ONNX Runtime 后端（C++ 优化）。

#### S2: 完善多输入支持
- **优先级**：中
- **措施**：修改 `OnnxSession::run()` 遍历所有输入名构建完整输入 map。

#### S3: 修复 tokio 依赖问题
- **优先级**：高
- **措施**：将 `InferenceEngine` 中的 `tokio::sync::RwLock` 替换为 `std::sync::Mutex` 或 `parking_lot::Mutex`，移除对 tokio runtime 的隐式依赖。

#### S4: 实现真正的注意力机制
- **优先级**：中
- **措施**：完成 `apply_attention` 中的 Q/K/V 投影和 softmax attention 计算。

#### S5: 添加 GPU 可用性检测
- **优先级**：中
- **措施**：在 `OnnxBackend::is_available()` 中实际检测 CUDA/TensorRT 执行提供者是否可用。

#### S6: 完善 feature flags
- **优先级**：低
- **措施**：
  - 移除或重命名 `cuda`/`tensorrt` 空壳 feature。
  - 或添加 `ort/cuda`、`ort/tensorrt` 等实际依赖 feature。

#### S7: 添加更多测试
- **优先级**：中
- **措施**：
  - 使用 `tempfile` 创建最小 ONNX 模型进行集成测试。
  - 添加并发推理测试验证 `Send + Sync` 约束。
  - 添加大输入/边界输入测试。

#### S8: 内存映射模型加载
- **优先级**：低
- **措施**：使用 `memmap2` 实现大型模型文件的内存映射加载，减少内存占用。

---

## 七、总结

`wifi-densepose-nn/Cargo.toml` 定义了一个设计良好的多后端神经网络推理 crate，其架构清晰、模块职责分明。ONNX Runtime 作为默认后端是务实的选择，`Backend` trait 的设计提供了良好的扩展性。

然而，该 crate 目前处于**功能框架完整、实现细节待完善**的阶段：
- 核心抽象（trait、engine、pipeline）已就绪
- ONNX 后端基本可用但多输入支持不完整
- Native Rust 推理（`forward_native`）的卷积实现性能极差，仅适合测试
- 注意力机制、FPN、dropout 等高级功能仅为配置 stub
- `tokio::spawn` 在同步方法中的使用存在运行时 panic 风险

对于生产部署，建议优先使用 ONNX Runtime 后端，并尽快修复 R2（tokio 问题）和 R3（卷积性能）两个高风险项。
