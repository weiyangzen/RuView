# model.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`model.rs` 是 WiFi-DensePose 训练管道的**核心神经网络模型实现**，基于 `tch-rs` (PyTorch Rust 绑定) 构建。该模块实现了从 WiFi CSI (Channel State Information) 信号到人体姿态估计的端到端深度学习模型。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **模型架构定义** | 实现 WiFi-DensePose 网络结构（ModalityTranslator + ResNet Backbone + 多任务头） |
| **前向传播** | 处理 CSI 幅度/相位输入，输出关键点热图、DensePose 部位分割和 UV 坐标 |
| **参数管理** | 通过 `VarStore` 管理模型权重，支持保存/加载 checkpoint |
| **注意力机制** | 集成 ruvector-attn-mincut 进行天线路径选择和空间注意力 |
| **训练/推理模式** | 支持 dropout、batch norm 的训练/评估模式切换 |

### 1.3 使用场景

```
训练流程:
Trainer::new()
  └── WiFiDensePoseModel::new(&config, device)
       ├── ModalityTranslator::new()  [CSI → 伪图像]
       ├── Backbone::new()            [ResNet 特征提取]
       ├── KeypointHead::new()        [关键点预测]
       └── DensePoseHead::new()       [DensePose 预测]

前向传播:
Trainer::train_epoch()
  └── model.forward_t(&amplitude, &phase)
       └── forward_impl()
            ├── phase_sanitize()      [相位净化]
            ├── translator.forward_t() [模态转换]
            ├── backbone.forward_t()   [特征提取]
            ├── kp_head.forward_t()    [关键点头]
            └── dp_head.forward_t()    [DensePose头]
```

---

## 2. 功能点目的

### 2.1 网络架构概览

```
输入 CSI 信号:
amplitude [B, T*tx*rx, sub] ─┐
                             ├──► ModalityTranslator ─► [B, 3, 48, 48] 伪图像
phase     [B, T*tx*rx, sub] ─┘        │
                                      ▼
                               ResNet18-like backbone
                                      │
                         ┌────────────┴────────────┐
                         ▼                          ▼
                   KeypointHead              DensePoseHead
                [B,17,H,W] heatmaps       [B,25,H,W] parts
                                          [B,48,H,W] UV
```

### 2.2 ModalityTranslator (模态转换器)

**目的**: 将 WiFi CSI 信号（幅度+相位）转换为伪图像，以便使用计算机视觉主干网络处理。

**输入**: 
- 幅度: `[B, T*n_tx*n_rx, n_sub]`
- 相位: `[B, T*n_tx*n_rx, n_sub]`

**输出**: `[B, 3, 48, 48]` RGB-like 伪图像

**处理流程** (Line 471-519):
```rust
fn forward_t(&self, amp: &Tensor, ph: &Tensor, train: bool) -> Tensor {
    // 1. 天线注意力（min-cut 门控）
    let amp_3d = amp.reshape([b, self.n_ant, self.n_sc]);
    let amp_attended = apply_antenna_attention(&amp_3d, 0.3);
    
    // 2. 双分支 FC 处理
    let a = amp_flat.apply(&self.amp_fc1).relu().dropout(0.2, train);
    let p = ph_flat.apply(&self.ph_fc1).relu().dropout(0.2, train);
    
    // 3. 融合并 reshape
    let fused = Tensor::cat(&[a, p], 1).apply(&self.fuse_fc).view([b, 3, 48, 48]);
    
    // 4. 空间卷积精炼
    fused.apply(&self.sp_conv1).apply_t(&self.sp_bn1, train).relu()
         .apply(&self.sp_conv2).tanh()
}
```

### 2.3 Backbone (ResNet18-like)

**目的**: 提取多尺度视觉特征。

**架构** (Line 536-548):
```
Input:  [B, 3, 48, 48]
Stem:   Conv2d(3→64, k=3, s=1, p=1) + BN + ReLU  → [B, 64, 48, 48]
Layer1: 2 × BasicBlock(64→64,   stride=1)        → [B, 64, 48, 48]
Layer2: 2 × BasicBlock(64→128,  stride=2)        → [B, 128, 24, 24]
Layer3: 2 × BasicBlock(128→256, stride=2)        → [B, 256, 12, 12]
```

### 2.4 KeypointHead (关键点预测头)

**目的**: 预测 17 个 COCO 关键点的热图。

**架构** (Line 697-756):
```
Input:  [B, in_channels, H', W']
► Conv2d(in→256, 3×3, p=1) + BN + ReLU
► Conv2d(256→128, 3×3, p=1) + BN + ReLU
► Conv2d(128→17, 1×1)
► upsample_bilinear2d → [B, 17, heatmap_size, heatmap_size]
```

### 2.5 DensePoseHead (DensePose 预测头)

**目的**: 预测人体部位分割（24 类）和 UV 表面坐标。

**架构** (Line 775-857):
```
Input: [B, in_channels, H', W']

Shared trunk:
  ► Conv2d(in→256, 3×3, p=1) + BN + ReLU
  ► Conv2d(256→256, 3×3, p=1) + BN + ReLU
  ► upsample_bilinear2d → [B, 256, out_size, out_size]

Part branch: Conv2d(256→25, 1×1) → part logits [B, 25, H, W]
UV branch:   Conv2d(256→48, 1×1) → sigmoid → UV [B, 48, H, W]
```

### 2.6 相位净化 (Phase Sanitization)

**目的**: 消除 CSI 相位中的常见模式噪声（载波频率偏移、采样偏移）。

**方法**: 子载波差分（一阶差分）

**实现** (Line 242-258):
```rust
fn phase_sanitize(phase: &Tensor) -> Tensor {
    // φ_clean[k] = φ[k] - φ[k-1] for k > 0; φ_clean[0] = 0
    let later = phase.slice(2, 1, n_sub, 1);
    let earlier = phase.slice(2, 0, n_sub - 1, 1);
    let diff = later - earlier;
    Tensor::cat(&[zeros, diff], 2)
}
```

### 2.7 天线注意力 (Antenna Attention)

**目的**: 自动选择相关的天线路径，抑制噪声路径。

**实现** (Line 278-327):
```rust
fn apply_antenna_attention(x: &Tensor, lambda: f32) -> Tensor {
    // 将每个天线路径视为 token，子载波视为特征维度
    // 使用 ruvector-attn-mincut 进行自注意力计算
    let out = attn_mincut(
        &flat,        // Q
        &flat,        // K
        &flat,        // V
        n_sc_usize,   // d: 特征维度
        n_ant_usize,  // seq_len: 序列长度
        lambda,       // min-cut 阈值 (0.3)
        1,            // tau: 无时序滞后
        1e-6,         // eps
    );
}
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 WiFiDensePoseModel

```rust
// Line 66-74
pub struct WiFiDensePoseModel {
    vs: nn::VarStore,                    // 参数存储
    translator: ModalityTranslator,      // 模态转换器
    backbone: Backbone,                  // 主干网络
    kp_head: KeypointHead,               // 关键点头
    dp_head: DensePoseHead,              // DensePose头
    pub config: TrainingConfig,          // 训练配置
}
```

#### 3.1.2 ModelOutput

```rust
// Line 45-55
#[derive(Debug)]
pub struct ModelOutput {
    pub keypoints: Tensor,    // [B, 17, H, W] 关键点热图
    pub part_logits: Tensor,  // [B, 25, H, W] 部位分割 logits
    pub uv_coords: Tensor,    // [B, 48, H, W] UV 坐标
    pub features: Tensor,     // [B, 256, H/4, W/4] 主干特征
}
```

#### 3.1.3 ModalityTranslator

```rust
// Line 408-422
struct ModalityTranslator {
    amp_fc1: nn::Linear,     // 幅度分支 FC1
    amp_fc2: nn::Linear,     // 幅度分支 FC2
    ph_fc1: nn::Linear,      // 相位分支 FC1
    ph_fc2: nn::Linear,      // 相位分支 FC2
    fuse_fc: nn::Linear,     // 融合层
    sp_conv1: nn::Conv2D,    // 空间卷积1
    sp_bn1: nn::BatchNorm,   // 空间 BN1
    sp_conv2: nn::Conv2D,    // 空间卷积2
    n_ant: i64,              // 天线数
    n_sc: i64,               // 子载波数
}
```

#### 3.1.4 BasicBlock (ResNet)

```rust
// Line 603-609
struct BasicBlock {
    conv1: nn::Conv2D,
    bn1: nn::BatchNorm,
    conv2: nn::Conv2D,
    bn2: nn::BatchNorm,
    downsample: Option<(nn::Conv2D, nn::BatchNorm)>,
}
```

### 3.2 前向传播流程

```rust
// Line 196-228
fn forward_impl(&self, amplitude: &Tensor, phase: &Tensor, train: bool) -> ModelOutput {
    // 1. 相位净化
    let clean_phase = phase_sanitize(phase);
    
    // 2. 展平天线×时间×子载波维度
    let flat_amp = amplitude.reshape([batch, -1]);
    let flat_phase = clean_phase.reshape([batch, -1]);
    
    // 3. 模态转换: CSI → 伪图像 [B, 3, 48, 48]
    let spatial = self.translator.forward_t(&flat_amp, &flat_phase, train);
    
    // 4. 主干特征提取 [B, backbone_channels, H', W']
    let features = self.backbone.forward_t(&spatial, train);
    
    // 5. 关键点预测 [B, 17, heatmap_size, heatmap_size]
    let keypoints = self.kp_head.forward_t(&features, hs, train);
    
    // 6. DensePose 预测 ([B, 25, H, W], [B, 48, H, W])
    let (part_logits, uv_coords) = self.dp_head.forward_t(&features, hs, train);
    
    ModelOutput { keypoints, part_logits, uv_coords, features }
}
```

### 3.3 参数初始化与加载

```rust
// Line 77-115: 构造函数
pub fn new(config: &TrainingConfig, device: Device) -> Self {
    let vs = nn::VarStore::new(device);
    let root = vs.root();
    
    // 计算展平后的 CSI 输入大小
    let n_ant = (config.window_frames * config.num_antennas_tx * config.num_antennas_rx) as i64;
    let n_sc = config.num_subcarriers as i64;
    let flat_csi = n_ant * n_sc;
    
    // 初始化各子网络
    let translator = ModalityTranslator::new(&root / "translator", flat_csi, n_ant, n_sc);
    let backbone = Backbone::new(&root / "backbone", config.backbone_channels as i64);
    let kp_head = KeypointHead::new(&root / "kp_head", ...);
    let dp_head = DensePoseHead::new(&root / "dp_head", ...);
}

// Line 137-153: 保存/加载
pub fn save(&self, path: &Path) -> Result<(), TrainError> {
    self.vs.save(path).map_err(...)
}

pub fn load(&mut self, path: &Path) -> Result<(), TrainError> {
    self.vs.load(path).map_err(...)
}
```

### 3.4 注意力机制实现细节

#### 3.4.1 天线注意力

```rust
// Line 278-327
fn apply_antenna_attention(x: &Tensor, lambda: f32) -> Tensor {
    let b = sizes[0] as usize;
    let n_ant_usize = n_ant as usize;
    let n_sc_usize = n_sc as usize;
    
    // 逐 batch 处理（attn_mincut 要求 2D 输入）
    for bi in 0..b {
        let xi = x.select(0, bi as i64); // [n_ant, n_sc]
        
        // 转到 CPU 进行纯 Rust 计算
        let flat: Vec<f32> = Vec::from(xi.to_kind(Kind::Float).to_device(Device::Cpu).contiguous());
        
        // 自注意力: Q=K=V
        let out = attn_mincut(&flat, &flat, &flat, n_sc_usize, n_ant_usize, lambda, 1, 1e-6);
        
        // 转回原始设备
        let attended = Tensor::from_slice(&out.output)
            .reshape([n_ant, n_sc])
            .to_device(device)
            .to_kind(kind);
    }
    
    Tensor::stack(&results, 0) // [B, n_ant, n_sc]
}
```

#### 3.4.2 空间注意力（备用）

```rust
// Line 341-391
#[allow(dead_code)]
fn apply_spatial_attention(x: &Tensor) -> Tensor {
    // 将空间位置 (H×W) 视为 token，C 为特征维度
    // 使用 ScaledDotProductAttention 捕获长程空间依赖
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
model.rs
├── 外部依赖
│   ├── tch (PyTorch Rust 绑定)
│   ├── ruvector_attn_mincut (min-cut 注意力)
│   └── ruvector_attention (注意力 trait)
├── 内部依赖
│   ├── config.rs (TrainingConfig)
│   └── error.rs (TrainError)
└── 被调用方
    ├── trainer.rs (训练循环)
    ├── losses.rs (损失计算)
    └── proof.rs (证明验证)
```

### 4.2 关键函数调用链

**模型构建**:
```
trainer.rs:Trainer::new()
  └── model.rs:WiFiDensePoseModel::new()
       ├── ModalityTranslator::new()
       ├── Backbone::new()
       │   └── BasicBlock::new() × 6
       ├── KeypointHead::new()
       └── DensePoseHead::new()
```

**前向传播**:
```
trainer.rs:train_epoch()
  └── model.rs:forward_t()
       └── forward_impl()
            ├── phase_sanitize()
            ├── ModalityTranslator::forward_t()
            │   └── apply_antenna_attention()
            │       └── attn_mincut()
            ├── Backbone::forward_t()
            │   └── BasicBlock::forward_t() × 6
            ├── KeypointHead::forward_t()
            └── DensePoseHead::forward_t()
```

### 4.3 文件位置

| 文件 | 路径 |
|------|------|
| 主模块 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/model.rs` |
| 训练器 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/trainer.rs` |
| 配置 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/config.rs` |
| 损失函数 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/losses.rs` |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本约束 |
|-------|------|----------|
| `tch` | PyTorch Rust 绑定 | `^0.15` |
| `ruvector_attn_mincut` | min-cut 门控注意力 | 内部 crate |
| `ruvector_attention` | 注意力机制 trait | 内部 crate |
| `tempfile` | 测试临时文件 | 测试依赖 |

### 5.2 与 tch-backend 的交互

```rust
// lib.rs Line 61-70
#[cfg(feature = "tch-backend")]
pub mod model;
```

该模块仅在启用 `tch-backend` 特性时编译，因为它直接依赖 PyTorch C++ 后端。

### 5.3 与训练配置的交互

```rust
// config.rs 相关字段
pub struct TrainingConfig {
    pub num_subcarriers: usize,      // 子载波数 (默认 56)
    pub num_antennas_tx: usize,      // 发射天线数 (默认 3)
    pub num_antennas_rx: usize,      // 接收天线数 (默认 3)
    pub window_frames: usize,        // 时间窗口 (默认 100)
    pub backbone_channels: usize,    // 主干通道数 (默认 256)
    pub num_keypoints: usize,        // 关键点数 (默认 17)
    pub num_body_parts: usize,       // 身体部位数 (默认 24)
    pub heatmap_size: usize,         // 热图尺寸 (默认 56)
}
```

### 5.4 与损失函数的交互

```rust
// losses.rs 中的使用
use crate::model::WiFiDensePoseModel;

// 在训练循环中
let output = model.forward_t(&amp, &phase);
let loss = loss_fn.forward(
    &output.keypoints,
    &output.part_logits,
    &output.uv_coords,
    &target_keypoints,
    &target_parts,
    &target_uv,
);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 设备间数据传输开销

**描述**: `apply_antenna_attention` 将张量从 GPU 转到 CPU 进行 Rust 计算，再转回 GPU，产生显著开销。

**代码位置** (Line 303-321):
```rust
let flat: Vec<f32> = Vec::from(xi.to_kind(Kind::Float).to_device(Device::Cpu).contiguous());
// ... 计算 ...
let attended = Tensor::from_slice(&out.output).to_device(device).to_kind(kind);
```

**缓解**: 当前仅在 `n_ant > 1 && n_sc > 1` 时执行。

**建议**: 实现 CUDA kernel 或使用 tch 的原生注意力操作。

#### 风险 2: 硬编码尺寸

**描述**: `ModalityTranslator` 中硬编码了输出尺寸 `[B, 3, 48, 48]`。

**代码位置** (Line 431):
```rust
let fuse_fc = nn::linear(&vs / "fuse_fc", 512, 3 * 48 * 48, Default::default());
```

**建议**: 从配置中读取目标尺寸。

#### 风险 3: 无预训练权重

**描述**: 模型从随机初始化开始训练，没有 ImageNet 预训练。

**代码注释** (Line 24-28):
```rust
//! # No pre-trained weights
//! Weights are initialised from scratch (Kaiming uniform, default from tch).
//! Pre-trained ImageNet weights are not loaded because network access is not
//! guaranteed during training runs.
```

**影响**: 收敛速度可能较慢，需要更多训练 epoch。

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| `n_sub <= 1` | phase_sanitize 返回全零 | 正确 |
| `n_ant <= 1` | 跳过天线注意力 | 正确 |
| 空输入 batch | reshape 失败 | 需前置检查 |
| 设备不匹配 | 自动转换 | 有性能开销 |

### 6.3 改进建议

#### 建议 1: 添加模型结构变体

当前仅支持 ResNet18-like 主干，建议添加：

```rust
pub enum BackboneVariant {
    ResNet18,
    ResNet34,
    MobileNetV2,  // 用于边缘设备
    EfficientNet, // 更好的精度-效率权衡
}
```

#### 建议 2: 实现渐进式训练

```rust
impl WiFiDensePoseModel {
    /// 冻结主干网络，仅训练头部（用于微调）
    pub fn freeze_backbone(&mut self) { ... }
    
    /// 解冻主干网络
    pub fn unfreeze_backbone(&mut self) { ... }
}
```

#### 建议 3: 添加模型剪枝支持

```rust
pub fn prune_antenna_paths(&mut self, threshold: f32) {
    // 基于注意力权重剪枝不重要的天线路径
}
```

#### 建议 4: 优化内存使用

当前 `forward_impl` 保留了中间特征用于 transfer loss：

```rust
ModelOutput {
    keypoints,
    part_logits,
    uv_coords,
    features,  // 仅用于 transfer loss
}
```

建议添加配置选项控制是否返回特征：

```rust
pub struct ForwardConfig {
    pub return_features: bool,
    pub train: bool,
}
```

#### 建议 5: 添加模型分析工具

```rust
impl WiFiDensePoseModel {
    /// 计算 FLOPs
    pub fn count_flops(&self, input_shape: &[i64]) -> u64 { ... }
    
    /// 分析各层参数量
    pub fn analyze_parameters(&self) -> HashMap<String, i64> { ... }
    
    /// 估计推理延迟
    pub fn benchmark(&self, device: Device, n_iters: usize) -> f64 { ... }
}
```

### 6.4 测试覆盖

当前测试覆盖：

- 模型前向传播输出形状验证
- 参数量非零检查
- 训练/推理模式输出一致性
- UV 坐标范围约束 [0, 1]
- 相位净化正确性
- 保存/加载循环一致性
- VarStore 访问

**建议添加**:
- 梯度流测试（确保反向传播正常）
- 数值稳定性测试（大 batch、极端输入）
- 多 GPU 测试
- 混合精度训练测试

---

## 7. 性能特征

### 7.1 计算复杂度

| 组件 | 计算复杂度 | 内存需求 |
|------|-----------|----------|
| ModalityTranslator | O(B × n_ant × n_sc × hidden_dim) | O(B × 3 × 48 × 48) |
| Backbone | O(B × C × H × W × kernel_size²) | O(B × 256 × 12 × 12) |
| KeypointHead | O(B × 17 × H × W) | O(B × 17 × 56 × 56) |
| DensePoseHead | O(B × (25+48) × H × W) | O(B × 73 × 56 × 56) |

### 7.2 典型配置下的参数量

基于默认配置 (`backbone_channels=256`):

| 组件 | 参数量估算 |
|------|-----------|
| ModalityTranslator | ~2.5M |
| Backbone | ~11M |
| KeypointHead | ~0.5M |
| DensePoseHead | ~0.6M |
| **总计** | **~14.6M** |

---

*文档生成时间: 2026-04-05*
*基于代码版本: rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/model.rs (1032 lines)*
