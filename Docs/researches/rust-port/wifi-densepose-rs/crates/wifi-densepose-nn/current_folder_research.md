# wifi-densepose-nn 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-nn`  
> **代码规模**: 约 3,140 行 Rust 代码  
> **研究日期**: 2026-04-05  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与目标

`wifi-densepose-nn` 是 WiFi-DensePose 系统的**神经网络推理核心 crate**，负责将 WiFi CSI（Channel State Information）信号通过深度学习模型转换为人体姿态估计结果。它是整个 Rust 移植版系统的 AI 推理引擎，提供多后端支持的神经网络执行能力。

### 1.2 核心职责

| 职责领域 | 具体功能 |
|---------|---------|
| **多后端推理** | 支持 ONNX Runtime、PyTorch (tch-rs)、Candle 三种后端 |
| **DensePose 头** | 实现人体部位分割和 UV 坐标回归 |
| **模态转换** | CSI 特征空间到视觉特征空间的转换网络 |
| **张量操作** | 统一的张量抽象和基础神经网络运算 |
| **模型管理** | 模型加载、缓存、预热和内存管理 |
| **推理优化** | 批处理、GPU 加速、性能统计 |

### 1.3 业务场景

```
CSI 数据流:
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  CSI 信号输入    │ -> │  ModalityTranslator│ -> │  DensePoseHead  │
│  (128 channels) │    │  (CSI -> Visual) │    │  (Segmentation  │
└─────────────────┘    └──────────────────┘    │   + UV coords)  │
                                                └─────────────────┘
                                                         ↓
                                                ┌─────────────────┐
                                                │  人体姿态输出    │
                                                │  (24 parts + UV)│
                                                └─────────────────┘
```

主要应用场景：
- **灾难救援 (MAT)**: 通过 WiFi 信号检测瓦砾下的幸存者姿态和生命体征
- **姿态估计**: 从 WiFi CSI 恢复人体 DensePose 表示
- **材料穿透分析**: 评估信号穿透不同材料（混凝土、木材等）的衰减

---

## 2. 功能点目的

### 2.1 功能模块概览

| 模块 | 文件 | 功能目的 |
|-----|------|---------|
| `error` | `src/error.rs` | 定义神经网络操作的标准错误类型 |
| `tensor` | `src/tensor.rs` | 提供跨后端统一的张量抽象 |
| `inference` | `src/inference.rs` | 推理引擎和 Backend trait 定义 |
| `onnx` | `src/onnx.rs` | ONNX Runtime 后端实现 |
| `densepose` | `src/densepose.rs` | DensePose 头网络实现 |
| `translator` | `src/translator.rs` | CSI 到视觉特征的模态转换器 |

### 2.2 各功能点详细目的

#### 2.2.1 错误处理 (`error`)

**目的**: 提供标准化的错误类型，便于调用方处理神经网络相关的各种故障情况。

**关键错误类型**:
- `Config`: 配置验证错误
- `ModelLoad`: 模型加载失败
- `Inference`: 推理执行失败
- `ShapeMismatch`: 张量形状不匹配
- `BackendUnavailable`: 后端不可用
- `OnnxRuntime`: ONNX Runtime 特定错误

#### 2.2.2 张量系统 (`tensor`)

**目的**: 抽象不同神经网络后端的张量表示，提供统一的操作接口。

**核心能力**:
- 支持 1D/2D/3D/4D/ND 张量
- 数据类型: Float32, Float64, Int32, Int64, Uint8, Bool
- 基础激活函数: ReLU, Sigmoid, Tanh, Softmax
- 统计操作: mean, std, min, max, argmax
- 广播兼容性检查

#### 2.2.3 推理引擎 (`inference`)

**目的**: 提供统一的神经网络推理接口，支持多后端切换。

**核心组件**:
- `Backend` trait: 抽象不同推理后端
- `InferenceEngine<B>`: 通用推理引擎
- `InferenceOptions`: 推理配置（批大小、GPU、线程数等）
- `InferenceStats`: 性能统计
- `WiFiDensePosePipeline`: 端到端 CSI -> DensePose 管道
- `EngineBuilder`: 构建器模式创建引擎

#### 2.2.4 ONNX 后端 (`onnx`)

**目的**: 集成 ONNX Runtime，支持生产级模型部署。

**核心能力**:
- 从文件/内存加载 ONNX 模型
- 支持 CPU/GPU (CUDA/TensorRT) 执行
- 输入输出张量格式转换
- 模型元数据提取
- 会话管理和线程安全

#### 2.2.5 DensePose 头 (`densepose`)

**目的**: 实现 DensePose 论文中的预测头，从特征图生成人体部位分割和 UV 坐标。

**输出**:
- 部位分割: 25 类（24 个身体部位 + 背景）
- UV 坐标: 每个像素的 (U, V) 纹理坐标
- 置信度分数

**身体部位定义** (15 类):
```rust
Background=0, Torso=1, RightHand=2, LeftHand=3, LeftFoot=4,
RightFoot=5, UpperLegRight=6, UpperLegLeft=7, LowerLegRight=8,
LowerLegLeft=9, UpperArmLeft=10, UpperArmRight=11, LowerArmLeft=12,
LowerArmRight=13, Head=14
```

#### 2.2.6 模态转换器 (`translator`)

**目的**: 将 WiFi CSI 信号转换为与 DensePose 兼容的视觉特征表示。

**架构**: Encoder-Decoder 结构
- **Encoder**: 逐步下采样提取高级特征
- **Bottleneck**: 可选的多头注意力机制
- **Decoder**: 上采样恢复空间分辨率

**配置选项**:
- 激活函数: ReLU, LeakyReLU, GELU, Sigmoid, Tanh
- 归一化: BatchNorm, InstanceNorm, LayerNorm
- 注意力: 可配置的多头注意力

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 张量枚举 (`Tensor`)

```rust
pub enum Tensor {
    Float1D(Array1<f32>),
    Float2D(Array2<f32>),
    Float3D(Array3<f32>),
    Float4D(Array4<f32>),      // 主要使用: (batch, channels, height, width)
    FloatND(ArrayD<f32>),
    Int1D(Array1<i64>),
    Int2D(Array2<i64>),
    IntND(ArrayD<i64>),
}
```

**设计决策**: 使用枚举而非泛型，允许在运行时处理不同维度的张量，简化后端实现。

#### 3.1.2 推理配置 (`InferenceOptions`)

```rust
pub struct InferenceOptions {
    pub batch_size: usize,      // 默认: 1
    pub use_gpu: bool,          // 默认: false
    pub gpu_device_id: usize,   // 默认: 0
    pub num_threads: usize,     // 默认: 4
    pub optimize: bool,         // 默认: true
    pub memory_limit: usize,    // 默认: 0 (无限制)
    pub profiling: bool,        // 默认: false
}
```

#### 3.1.3 DensePose 配置 (`DensePoseConfig`)

```rust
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
```

#### 3.1.4 模态转换器配置 (`TranslatorConfig`)

```rust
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
```

### 3.2 关键流程

#### 3.2.1 推理流程

```rust
// 1. 创建引擎
let backend = OnnxBackend::from_file("model.onnx")?;
let engine = InferenceEngine::new(backend, InferenceOptions::gpu(0))?;

// 2. 预热
engine.warmup()?;

// 3. 执行推理
let input = Tensor::zeros_4d([1, 256, 64, 64]);
let output = engine.infer(&input)?;

// 4. 获取统计
let stats = engine.stats().await;
```

**内部流程**:
1. `infer()` 记录开始时间
2. 调用 `backend.run_single()` 执行实际推理
3. 异步更新 `InferenceStats`
4. 返回输出张量

#### 3.2.2 ONNX 推理流程

```rust
// OnnxSession::run() 内部流程:
1. 获取输入张量并转换为 Array4<f32>
2. 将形状转换为 Vec<i64> (ORT 格式)
3. 创建 ort::value::Tensor
4. 使用 ort::inputs! 宏构建输入映射
5. 调用 session.run() 执行推理
6. 提取输出张量并转换回 Tensor 枚举
7. 处理不同维度输出 (4D -> Float4D, 其他 -> FloatND)
```

#### 3.2.3 DensePose 前向传播 (Native)

```rust
// DensePoseHead::forward_native() 流程:
1. 验证输入形状
2. 应用共享卷积层 (shared_conv)
3. 分支 1: 分割头 (segmentation_head) -> 部位分类 logits
4. 分支 2: UV 头 (uv_head) -> UV 坐标 (经 sigmoid 归一化到 [0,1])
5. 返回 DensePoseOutput { segmentation, uv_coordinates, confidence }
```

**卷积实现细节**:
- 手动实现朴素卷积（6 层嵌套循环）
- 支持 padding 和 batch normalization
- 无优化（如 im2col、Winograd）

#### 3.2.4 模态转换器前向传播

```rust
// ModalityTranslator::forward_native() 流程:
1. 编码器路径: 逐层下采样 (stride=2)，提取特征
2. 可选注意力: 多头自注意力机制
3. 解码器路径: 逐层上采样 (2x)，恢复分辨率
4. 最终 Tanh 激活归一化
5. 返回 TranslatorOutput { features, encoder_features, attention_weights }
```

### 3.3 协议与接口

#### 3.3.1 Backend Trait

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

#### 3.3.2 端到端管道接口

```rust
impl<B: Backend> WiFiDensePosePipeline<B> {
    pub fn run(&self, csi_input: &Tensor) -> NnResult<DensePoseOutput> {
        // Step 1: CSI -> Visual Features
        let visual_features = self.translator_backend.run_single(csi_input)?;
        
        // Step 2: Visual Features -> DensePose
        let mut inputs = HashMap::new();
        inputs.insert("features".to_string(), visual_features);
        let outputs = self.densepose_backend.run(inputs)?;
        
        // Extract and return
        Ok(DensePoseOutput { ... })
    }
}
```

### 3.4 命令与配置

#### 3.4.1 Cargo Features

| Feature | 描述 | 依赖 |
|---------|------|------|
| `onnx` (默认) | 启用 ONNX Runtime 后端 | `ort` |
| `tch-backend` | 启用 PyTorch 后端 | `tch` |
| `candle-backend` | 启用 Candle 后端 | `candle-core`, `candle-nn` |
| `cuda` | GPU 加速 (CUDA) | `onnx` |
| `tensorrt` | GPU 加速 (TensorRT) | `onnx` |
| `all-backends` | 启用所有后端 | 全部 |

#### 3.4.2 构建命令

```bash
# 默认构建 (ONNX only)
cargo build -p wifi-densepose-nn

# 启用所有后端
cargo build -p wifi-densepose-nn --features all-backends

# GPU 支持
cargo build -p wifi-densepose-nn --features cuda

# 运行测试
cargo test -p wifi-densepose-nn

# 运行基准测试
cargo bench -p wifi-densepose-nn
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
wifi-densepose-nn/
├── Cargo.toml                    # 60 行 - 包配置和依赖
├── src/
│   ├── lib.rs                    # 71 行 - 模块导出和常量定义
│   ├── error.rs                  # 92 行 - 错误类型定义
│   ├── tensor.rs                 # 436 行 - 张量抽象和操作
│   ├── inference.rs              # 569 行 - 推理引擎和 Backend trait
│   ├── onnx.rs                   # 463 行 - ONNX Runtime 后端
│   ├── densepose.rs              # 589 行 - DensePose 头实现
│   └── translator.rs             # 739 行 - 模态转换器实现
└── benches/
    └── inference_bench.rs        # 121 行 - Criterion 基准测试
```

### 4.2 关键代码路径

#### 4.2.1 张量操作路径

| 功能 | 文件 | 行号 | 函数 |
|-----|------|------|------|
| 创建 4D 零张量 | `tensor.rs` | 146-148 | `Tensor::zeros_4d()` |
| ReLU 激活 | `tensor.rs` | 242-248 | `Tensor::relu()` |
| Sigmoid 激活 | `tensor.rs` | 251-257 | `Tensor::sigmoid()` |
| Softmax | `tensor.rs` | 269-279 | `Tensor::softmax()` |
| Argmax | `tensor.rs` | 282-296 | `Tensor::argmax()` |
| 形状检查 | `tensor.rs` | 47-58 | `TensorShape::is_broadcast_compatible()` |

#### 4.2.2 推理引擎路径

| 功能 | 文件 | 行号 | 函数 |
|-----|------|------|------|
| 创建引擎 | `inference.rs` | 269-277 | `InferenceEngine::new()` |
| 单输入推理 | `inference.rs` | 302-318 | `InferenceEngine::infer()` |
| 多输入推理 | `inference.rs` | 322-331 | `InferenceEngine::infer_named()` |
| 批处理推理 | `inference.rs` | 334-336 | `InferenceEngine::infer_batch()` |
| 统计更新 | `inference.rs` | 253-266 | `InferenceStats::record()` |
| 管道执行 | `inference.rs` | 389-415 | `WiFiDensePosePipeline::run()` |

#### 4.2.3 ONNX 后端路径

| 功能 | 文件 | 行号 | 函数 |
|-----|------|------|------|
| 从文件加载 | `onnx.rs` | 37-77 | `OnnxSession::from_file()` |
| 从内存加载 | `onnx.rs` | 80-110 | `OnnxSession::from_bytes()` |
| 执行推理 | `onnx.rs` | 123-179 | `OnnxSession::run()` |
| 后端实现 | `onnx.rs` | 241-294 | `impl Backend for OnnxBackend` |
| 预热 | `onnx.rs` | 270-293 | `OnnxBackend::warmup()` |

#### 4.2.4 DensePose 路径

| 功能 | 文件 | 行号 | 函数 |
|-----|------|------|------|
| 配置验证 | `densepose.rs` | 98-112 | `DensePoseConfig::validate()` |
| 前向传播 | `densepose.rs` | 240-248 | `DensePoseHead::forward()` |
| Native 实现 | `densepose.rs` | 251-285 | `DensePoseHead::forward_native()` |
| 卷积层 | `densepose.rs` | 315-377 | `DensePoseHead::apply_conv_layer()` |
| 后处理 | `densepose.rs` | 390-404 | `DensePoseHead::post_process()` |

#### 4.2.5 模态转换器路径

| 功能 | 文件 | 行号 | 函数 |
|-----|------|------|------|
| 配置验证 | `translator.rs` | 147-161 | `TranslatorConfig::validate()` |
| 前向传播 | `translator.rs` | 289-297 | `ModalityTranslator::forward()` |
| Native 实现 | `translator.rs` | 341-387 | `ModalityTranslator::forward_native()` |
| 卷积块 | `translator.rs` | 408-458 | `ModalityTranslator::apply_conv_block()` |
| 反卷积块 | `translator.rs` | 461-497 | `ModalityTranslator::apply_deconv_block()` |
| 注意力 | `translator.rs` | 539-563 | `ModalityTranslator::apply_attention()` |
| 损失计算 | `translator.rs` | 566-613 | `ModalityTranslator::compute_loss()` |

### 4.3 测试覆盖

| 模块 | 测试数量 | 关键测试 |
|-----|---------|---------|
| `tensor` | 4 | 形状广播、激活函数、零张量创建 |
| `inference` | 5 | 选项构建、Mock 后端、引擎构建器、统计 |
| `onnx` | 2 | 构建器、张量规格 |
| `densepose` | 5 | 配置验证、前向传播、部位枚举 |
| `translator` | 9 | 配置验证、Mock 前向、编码/解码、损失计算 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```toml
[dependencies]
# 错误处理
thiserror = "1.0"
anyhow = "1.0"

# 序列化
serde = "1.0"
serde_json = "1.0"

# 日志
tracing = "0.1"

# 张量计算
ndarray = "0.15"
num-traits = "0.2"

# ONNX Runtime (可选)
ort = "2.0.0-rc.11"

# PyTorch (可选)
tch = "0.14"

# Candle (可选)
candle-core = "0.4"
candle-nn = "0.4"

# 异步运行时
tokio = { features = ["sync", "rt"] }

# 工具
parking_lot = "0.12"      # 读写锁
memmap2 = "0.9"           # 内存映射
```

### 5.2 内部依赖关系

```
wifi-densepose-nn
    ├── wifi-densepose-mat  (调用方)
    │       ├── ml/debris_model.rs      # 使用 OnnxSession, Tensor
    │       ├── ml/vital_signs_classifier.rs  # 使用 OnnxSession
    │       └── integration/neural_adapter.rs # 适配器模式
    │
    └── (被其他 crates 通过 workspace 依赖)
```

### 5.3 调用方使用模式

#### 5.3.1 MAT crate 中的使用

**文件**: `crates/wifi-densepose-mat/src/ml/debris_model.rs`

```rust
#[cfg(feature = "onnx")]
use wifi_densepose_nn::{OnnxBackend, OnnxSession, InferenceOptions, Tensor, TensorShape};

// 模型加载
pub fn from_onnx<P: AsRef<Path>>(path: P, config: DebrisModelConfig) -> MlResult<Self> {
    let options = InferenceOptions {
        use_gpu: config.use_gpu,
        num_threads: config.num_threads,
        ..Default::default()
    };
    let session = OnnxSession::from_file(path_ref, &options)?;
    // ...
}

// 推理执行
async fn classify_onnx(&self, features: &DebrisFeatures, session: &Arc<RwLock<OnnxSession>>) 
    -> MlResult<DebrisClassification> {
    let input_tensor = Tensor::Float4D(input_array);
    let mut inputs = HashMap::new();
    inputs.insert("input".to_string(), input_tensor);
    let outputs = session.write().run(inputs)?;
    // ...
}
```

**文件**: `crates/wifi-densepose-mat/src/ml/vital_signs_classifier.rs`

```rust
#[cfg(feature = "onnx")]
use wifi_densepose_nn::{OnnxBackend, OnnxSession, InferenceOptions, Tensor, TensorShape};

// 类似的使用模式：加载模型 -> 提取特征 -> 执行推理 -> 解析输出
```

### 5.4 特征标志交互

```
MAT crate 特征 -> wifi-densepose-nn 特征

mat/default:
    - 启用 onnx 特征
    - 使用 OnnxSession 进行推理

mat/ruvector:
    - 独立于 nn crate
    - 使用 ruvector-solver 进行信号处理
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险 | 严重程度 | 描述 | 位置 |
|-----|---------|------|------|
| 朴素卷积实现 | **高** | 6 层嵌套循环，无 SIMD/并行优化 | `densepose.rs:315-377`, `translator.rs:408-458` |
| 内存拷贝开销 | 中 | 张量转换时频繁分配新数组 | `tensor.rs` 各方法 |
| 异步统计更新 | 低 | `tokio::spawn` 可能堆积任务 | `inference.rs:312-315` |

#### 6.1.2 功能风险

| 风险 | 严重程度 | 描述 | 位置 |
|-----|---------|------|------|
| 注意力机制未实现 | **高** | `apply_attention()` 返回 identity | `translator.rs:539-563` |
| 权重加载必需 | 中 | Native 推理需要预加载权重，否则报错 | `densepose.rs:240-248` |
| 形状信息缺失 | 中 | ONNX 会话未提取输入输出形状 | `onnx.rs:61-62` |

#### 6.1.3 依赖风险

| 风险 | 严重程度 | 描述 |
|-----|---------|------|
| ort 2.0 RC | 中 | 使用预发布版本，API 可能变化 |
| tch/candle 未使用 | 低 | 代码中存在但未实际集成 |

### 6.2 边界条件

#### 6.2.1 输入约束

```rust
// DensePose 输入约束
- 必须是 4D 张量: (batch, channels, height, width)
- channels 必须匹配 config.input_channels (默认 256)
- batch 大小受内存限制

// 模态转换器输入约束
- 必须是 4D 张量
- channels 必须匹配 config.input_channels (默认 128)
- 输出通道固定为 256
```

#### 6.2.2 资源限制

```rust
// 内存
- 无显式内存池管理
- 每次推理分配新张量
- memory_limit 配置项未实际使用

// 线程
- ONNX 线程数通过 InferenceOptions.num_threads 配置
- 默认 4 线程
- 无线程池共享机制
```

### 6.3 改进建议

#### 6.3.1 短期改进 (1-2 周)

1. **优化卷积实现**
   ```rust
   // 当前: 6 层嵌套循环
   // 建议: 使用 ndarray 的卷积或接入 BLAS
   ```
   - 使用 `ndarray::linalg` 或接入 `matrixmultiply`
   - 添加 SIMD 优化（`target-feature`）

2. **完善 ONNX 形状提取**
   ```rust
   // 当前: input_shapes/output_shapes 留空
   // 建议: 从 ort 提取形状信息
   ```

3. **实现注意力机制**
   ```rust
   // 当前: 返回 identity attention
   // 建议: 实现标准多头注意力
   ```

4. **添加内存池**
   ```rust
   // 使用 object-pool 或自定义张量池
   // 减少推理时的分配开销
   ```

#### 6.3.2 中期改进 (1-2 月)

1. **支持动态批次**
   ```rust
   // 当前: 固定 batch_size
   // 建议: 支持动态批次大小
   ```

2. **集成 tch/candle**
   ```rust
   // 当前: 仅 ONNX 完整实现
   // 建议: 完成 PyTorch/Candle 后端
   ```

3. **量化支持**
   ```rust
   // 添加 INT8/FP16 推理支持
   // 减少内存占用和延迟
   ```

4. **模型缓存优化**
   ```rust
   // 当前: 每次创建新会话
   // 建议: 添加模型缓存和共享
   ```

#### 6.3.3 长期改进 (3-6 月)

1. **异步推理**
   ```rust
   // 当前: 同步推理 + 异步统计
   // 建议: 完全异步推理管道
   ```

2. **分布式推理**
   ```rust
   // 支持多 GPU/多节点推理
   // 与 swarm 架构集成
   ```

3. **Auto-tuning**
   ```rust
   // 自动选择最优后端和配置
   // 基于硬件和模型特征
   ```

### 6.4 测试建议

1. **添加集成测试**
   - 使用真实 ONNX 模型（即使很小）
   - 测试端到端管道

2. **性能基准**
   - 对比不同后端性能
   - 内存使用分析

3. **模糊测试**
   - 使用 `proptest` 生成随机输入
   - 验证形状处理和错误处理

---

## 7. 总结

`wifi-densepose-nn` 是一个设计良好的神经网络推理抽象层，提供了：

- **清晰的架构**: Backend trait 实现多后端支持
- **完整的功能**: 张量操作、推理引擎、DensePose、模态转换
- **良好的文档**: 详细的 rustdoc 注释

**主要限制**:
- Native 实现性能较低（朴素卷积）
- 注意力机制未完整实现
- 仅 ONNX 后端生产就绪

**推荐使用方式**:
- 生产环境: 使用 ONNX 后端加载预训练模型
- 开发/测试: 使用 MockBackend 进行快速迭代
- 嵌入式: 考虑 Candle 后端（待完善）

---

*文档结束*
