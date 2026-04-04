# densepose.rs 研究文档

> 文件路径：`rust-port/wifi-densepose-rs/crates/wifi-densepose-nn/src/densepose.rs`  
> 所属 Crate：`wifi-densepose-nn`  
> 研究日期：2026-04-05

---

## 一、场景与职责

`densepose.rs` 实现了 WiFi-DensePose 系统的 **DensePose 预测头（DensePose Head）**，负责将主干网络（backbone）提取的特征图转换为两类输出：

1. **人体部位分割（Body Part Segmentation）**：逐像素预测 24 个人体部位 + 背景（共 25 类）。
2. **UV 坐标回归（UV Coordinate Regression）**：为每个像素预测其在 SMPL 人体模型表面上的 UV 纹理坐标（U、V 两个通道）。

该模块同时承担 **配置管理**、**权重加载与验证**、**原生 Rust 推理（native inference）**、**后处理（argmax + 置信度计算）** 以及 **调试统计** 等职责。它是 `wifi-densepose-nn` crate 的核心模块之一，被 `inference.rs` 中的 `WiFiDensePosePipeline` 直接调用。

---

## 二、功能点目的

| 功能点 | 目的说明 |
|--------|----------|
| `DensePoseConfig` | 定义 DensePose 头的超参数（输入通道数、部位数、UV 坐标数、隐藏层通道、卷积核大小、padding、dropout、FPN 配置、输出步长），支持 serde 序列化/反序列化，便于从配置文件加载。 |
| `DensePoseHead` | 核心结构体，持有配置和可选的预训练权重。提供 `forward()` 执行推理，`post_process()` 将原始 logits 转换为可读的预测结果。 |
| `DensePoseWeights` / `ConvLayerWeights` | 定义原生 Rust 推理所需的权重数据结构，包含卷积权值、偏置、BatchNorm 参数（gamma/beta/running_mean/running_var），支持从 SafeTensors 或自定义格式加载。 |
| `forward_native()` | 使用加载的权重执行完整的卷积前向传播：共享卷积 → ReLU → 分割分支 → UV 分支 → Sigmoid 归一化。 |
| `apply_conv_layer()` | 手动实现的 2D 卷积 + BatchNorm 推理算子，采用 6 重嵌套循环的朴素实现，未做 SIMD/并行优化。 |
| `post_process()` | 对 `DensePoseOutput` 执行 argmax 获取逐像素部位标签，并计算分割与 UV 的置信度分数。 |
| `BodyPart` 枚举 | 定义 14 个标准 DensePose 人体部位（Background + 13 个解剖部位），提供 `from_index()` 和 `name()` 方法用于结果解码与可视化。 |
| `forward_mock()` | 测试专用的 mock 前向传播，无需权重即可生成正确形状的零张量输出。 |

---

## 三、具体技术实现

### 3.1 关键数据结构

```rust
// 配置结构
pub struct DensePoseConfig {
    pub input_channels: usize,      // 默认 256
    pub num_body_parts: usize,      // 默认 24
    pub num_uv_coordinates: usize,  // 默认 2
    pub hidden_channels: Vec<usize>,// 默认 [128, 64]
    pub kernel_size: usize,         // 默认 3
    pub padding: usize,             // 默认 1
    pub dropout_rate: f32,          // 默认 0.1
    pub use_fpn: bool,              // 默认 false
    pub fpn_levels: Vec<usize>,     // 默认 [2,3,4,5]
    pub output_stride: usize,       // 默认 4
}

// 输出结构
pub struct DensePoseOutput {
    pub segmentation: Tensor,      // (batch, 25, H, W)
    pub uv_coordinates: Tensor,    // (batch, 2, H, W)
    pub confidence: Option<ConfidenceScores>,
}

// 权重结构
pub struct DensePoseWeights {
    pub shared_conv: Vec<ConvLayerWeights>,
    pub segmentation_head: Vec<ConvLayerWeights>,
    pub uv_head: Vec<ConvLayerWeights>,
}

pub struct ConvLayerWeights {
    pub weight: Array4<f32>,                    // (out_c, in_c, kH, kW)
    pub bias: Option<Array1<f32>>,              // (out_c,)
    pub bn_gamma: Option<Array1<f32>>,
    pub bn_beta: Option<Array1<f32>>,
    pub bn_mean: Option<Array1<f32>>,
    pub bn_var: Option<Array1<f32>>,
}
```

### 3.2 关键流程：原生前向传播 (`forward_native`)

```
输入 Tensor (batch, input_channels, H, W)
    │
    ▼
[共享卷积层] ──► 逐层 apply_conv_layer + ReLU
    │
    ├──► [分割头卷积] ──► segmentation logits (batch, 25, H, W)
    │
    └──► [UV 头卷积] ──► sigmoid ──► uv_coordinates (batch, 2, H, W)
```

### 3.3 卷积算子实现细节 (`apply_conv_layer`)

- **输出尺寸计算**：`out_height = in_height + 2*pad - kernel_h + 1`（标准 same/valid 卷积公式）。
- **6 重循环**：`batch × out_channels × out_height × out_width × in_channels × kernel_h × kernel_w`。
- **零填充处理**：通过条件判断 `ih >= pad_h && ih < in_height + pad_h` 实现边界外补零。
- **BatchNorm 推理**：在卷积完成后，若存在 BN 参数，则按 `scale = gamma / sqrt(var + 1e-5)`、`shift = beta - mean * scale` 逐通道应用。

### 3.4 后处理流程 (`post_process`)

1. 对 `segmentation` 在通道维度（axis=1）执行 `argmax`，得到逐像素的 `body_parts` 标签（`Tensor::IntND`）。
2. 对分割 logits 执行 `softmax` 得到概率分布作为 `segmentation_confidence`。
3. UV 置信度通过计算 UV 张量的标准差 `std`，再映射为 `1.0 / (1.0 + std)`，最终生成与 UV 同空间尺寸的常数张量（当前实现为简化版）。

### 3.5 BodyPart 枚举映射

| 索引 | 部位 |
|------|------|
| 0 | Background |
| 1 | Torso |
| 2-5 | RightHand, LeftHand, LeftFoot, RightFoot |
| 6-9 | UpperLegRight, UpperLegLeft, LowerLegRight, LowerLegLeft |
| 10-13 | UpperArmLeft, UpperArmRight, LowerArmLeft, LowerArmRight |
| 14 | Head |

**注意**：`BodyPart` 枚举仅定义 14 个类别（含背景），但 `DensePoseConfig` 默认 `num_body_parts = 24`，存在 **语义不一致**。实际分割通道数为 `num_body_parts + 1 = 25`。

---

## 四、关键代码路径与文件引用

| 代码路径 | 说明 |
|----------|------|
| `DensePoseConfig::validate()` (L98-112) | 配置校验：确保 input_channels、num_body_parts、num_uv_coordinates 为正，hidden_channels 非空。 |
| `DensePoseHead::forward()` (L240-248) | 公共 API：校验输入 → 检查权重 → 调用 `forward_native()` 或返回错误。 |
| `DensePoseHead::forward_native()` (L251-285) | 核心推理逻辑：共享卷积 → 分割/UV 双分支 → Sigmoid。 |
| `DensePoseHead::apply_conv_layer()` (L315-377) | 手动卷积 + BatchNorm 实现，性能瓶颈所在。 |
| `DensePoseHead::post_process()` (L390-404) | Argmax + 置信度计算，将原始 logits 转为可读预测。 |
| `BodyPart::from_index()` (L491-510) | 索引到枚举的映射，用于后处理结果解码。 |
| `tests` (L534-589) | 4 个单元测试：配置校验、Head 创建、无权重错误、mock 前向、BodyPart 枚举。 |

### 跨文件引用

- **调用方**：`inference.rs` 中的 `WiFiDensePosePipeline::run()` 使用 `DensePoseConfig` 和 `DensePoseOutput`。
- **被调用方**：`tensor.rs` 提供 `Tensor`、`TensorShape`、`TensorStats`；`error.rs` 提供 `NnError`、`NnResult`。
- **被导出**：`lib.rs` (L42) `pub use densepose::{DensePoseConfig, DensePoseHead, DensePoseOutput}`。
- **Benchmark**：`benches/inference_bench.rs` 通过 `EngineBuilder::build_mock()` 间接测试 DensePose 推理路径。

---

## 五、依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `crate::error::{NnError, NnResult}` | 错误类型与 Result 别名 |
| `crate::tensor::{Tensor, TensorShape, TensorStats}` | 张量抽象、形状表示、统计信息 |

### 5.2 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `ndarray::Array4` | 4D 浮点数组，卷积运算的核心数据结构 |
| `serde::{Deserialize, Serialize}` | 配置的序列化/反序列化 |
| `std::collections::HashMap` | 调试统计信息的存储 |

### 5.3 特征门控

- 本模块无显式的 `#[cfg(feature = ...)]` 门控，始终编译。
- ONNX 推理不经过本模块的 `forward_native()`，而是由 `onnx.rs` 的 `OnnxBackend` 直接执行。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **BodyPart 枚举与 num_body_parts 不匹配** | 高 | `BodyPart` 仅 14 类，但默认配置为 24 部位。若后处理使用 `BodyPart::from_index()` 解析 24 类输出，索引 15-24 会返回 `None`，导致结果丢失或 panic。 |
| **卷积实现未优化** | 高 | `apply_conv_layer()` 使用 6 重嵌套循环的朴素实现，无 SIMD、无并行、无 im2col/GEMM 优化。对于 256 通道、64×64 分辨率的特征图，推理延迟可能达到秒级。 |
| **UV 置信度计算过于简化** | 中 | `compute_uv_confidence()` 返回全局常数张量，未实现逐像素置信度，影响下游质量评估。 |
| **无 dropout 实际应用** | 低 | 配置中有 `dropout_rate` 字段，但 `forward_native()` 中未实际应用 dropout（推理时通常关闭，但训练场景未覆盖）。 |
| **FPN 配置未实现** | 低 | `use_fpn` 和 `fpn_levels` 字段存在，但 `forward_native()` 中未使用。 |

### 6.2 边界条件

- **输入形状要求**：必须是 4D 张量 `(batch, input_channels, height, width)`，且通道数必须匹配 `config.input_channels`。
- **权重加载要求**：调用 `forward()` 前必须先通过 `with_weights()` 加载权重，否则返回 `NnError::inference`。
- **BatchNorm 可选**：`ConvLayerWeights` 中的 BN 参数全部为 `Option`，支持无 BN 的纯卷积层。

### 6.3 改进建议

1. **统一 BodyPart 语义**：将 `BodyPart` 扩展为 24 类（与 DensePose 标准一致），或引入 `PartLabel` 映射层处理 24→14 的聚合逻辑。
2. **卷积算子优化**：
   - 短期：使用 `ndarray` 的广播和轴操作减少嵌套循环层数。
   - 中期：引入 `matrixmultiply` 或 `blas` 后端做 im2col + GEMM。
   - 长期：接入 `candle-nn` 或 `tch` 的优化卷积算子。
3. **实现逐像素 UV 置信度**：基于局部方差或预测一致性计算空间变化的置信度图。
4. **添加 FPN 支持**：若需多尺度特征融合，实现 `Feature Pyramid Network` 的轻量版。
5. **权重加载器**：当前 `DensePoseWeights` 仅定义结构，需配套实现从 SafeTensors / ONNX / PyTorch state_dict 的加载逻辑（可能位于 `translator.rs` 或独立模块）。
6. **性能基准**：建议补充针对 `forward_native()` 的 Criterion benchmark，量化不同分辨率下的推理延迟。

---

## 七、附录：代码规模与测试覆盖

- **代码行数**：589 行（含注释、空行、测试）
- **测试数量**：4 个单元测试
- **测试覆盖**：配置校验、结构体创建、错误路径、mock 前向、枚举映射
- **未覆盖路径**：`forward_native()`（需权重）、`apply_conv_layer()`（需权重）、`post_process()`、所有激活函数与 BN 路径
