# WiFi-DensePose Training Crate 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)  
**代码行数**: ~8,500 行 (含测试)  
**文件数**: 19 个源代码文件 + 6 个集成测试文件

---

## 1. 场景与职责

### 1.1 定位

`wifi-densepose-train` 是 WiFi-DensePose 项目的**训练管道核心 crate**，负责：

- **端到端模型训练**: 从 CSI (Channel State Information) 信号到人体姿态估计的完整训练流程
- **跨域泛化**: 通过 MERIDIAN 架构支持跨环境、跨硬件的模型适配
- **确定性验证**: 提供可复现的训练证明机制 (Proof Protocol)
- **多模态融合**: 支持 WiFi 信号与 DensePose 人体表面模型的联合训练

### 1.2 核心场景

| 场景 | 描述 | 关键模块 |
|------|------|----------|
| 标准训练 | MM-Fi 数据集上的监督学习 | `trainer`, `model`, `dataset` |
| 快速验证 | 合成数据上的冒烟测试 | `proof`, `SyntheticCsiDataset` |
| 跨域适应 | 新环境下的快速适配 | `rapid_adapt`, `domain` |
| 虚拟增强 | 域随机化数据增强 | `virtual_aug` |
| 几何编码 | AP 位置感知的特征调制 | `geometry` |
| 生产验收 | 三级 (Bronze/Silver/Gold) 验收测试 | `ruview_metrics` |

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────┐
│                    Training Pipeline                        │
├─────────────────────────────────────────────────────────────┤
│  Input: CSI Amplitude + Phase [B, T×Tx×Rx, Subcarriers]    │
│                      ↓                                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │Modality     │→ │ ResNet18    │→ │ Keypoint Head       │ │
│  │Translator   │  │ Backbone    │  │ [B,17,H,W] heatmaps │ │
│  └─────────────┘  └─────────────┘  ├─────────────────────┤ │
│                                     │ DensePose Head      │ │
│                                     │ [B,25,H,W] parts    │ │
│                                     │ [B,48,H,W] UV       │ │
│                                     └─────────────────────┘ │
│                      ↓                                      │
│  Loss: λ_kp·L_kp + λ_dp·L_dp + λ_tr·L_tr                   │
│                      ↓                                      │
│  Output: 17 COCO keypoints + 24 body parts + UV coords     │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 配置管理 (`config.rs`)

**目的**: 集中管理所有训练超参数，提供序列化和验证机制。

**关键功能**:
- 完整的训练配置结构 (`TrainingConfig`)，包含 30+ 个字段
- JSON 序列化/反序列化 (`from_json`, `to_json`)
- 配置验证 (`validate`)：检查数值范围、一致性约束
- 子载波插值检测 (`needs_subcarrier_interp`)

**默认值设计**:
```rust
num_subcarriers: 56,      // MM-Fi 目标子载波数
native_subcarriers: 114,  // 原始硬件输出
window_frames: 100,       // 100帧时间窗口
batch_size: 8,
learning_rate: 1e-3,
num_epochs: 50,
lambda_kp: 0.3, lambda_dp: 0.6, lambda_tr: 0.1,  // 损失权重
```

#### 2.1.2 数据集 (`dataset.rs`)

**目的**: 提供统一的 CSI 数据访问接口，支持真实数据和合成数据。

**关键组件**:

| 组件 | 功能 | 特性 |
|------|------|------|
| `CsiDataset` trait | 统一数据集接口 | `Send + Sync`，支持多线程 |
| `MmFiDataset` | MM-Fi 数据集加载器 | 支持子载波插值、窗口切分 |
| `SyntheticCsiDataset` | 确定性合成数据 | 无随机数，纯数学公式生成 |
| `DataLoader` | 批处理迭代器 | 确定性 Xorshift 洗牌 |
| `CompressedCsiBuffer` | 时序压缩存储 | 使用 ruvector-temporal-tensor，50-75% 压缩率 |

**合成数据物理模型**:
```rust
// 幅度: A = 0.5 + 0.3 × sin(2π × (idx×0.01 + t×0.1 + k×0.05))
// 相位: φ = (2π × k / n_sc) × (tx+1) × (rx+1)
// 关键点: x = 0.5 + 0.1 × sin(2π × idx×0.007 + j), y = 0.3 + j×0.04
```

#### 2.1.3 模型架构 (`model.rs`)

**目的**: 实现 WiFi-DensePose 端到端神经网络。

**架构组件**:

```
Input: [B, T×Tx×Rx, Subcarriers]  (amplitude, phase)
  ↓
ModalityTranslator
  ├─ attn_mincut (天线注意力筛选)
  ├─ FC layers (512→256→3×48×48)
  └─ Spatial Conv (3→32→3)
  ↓ [B, 3, 48, 48]
ResNet18-like Backbone
  ├─ Stem: Conv(3→64, k=3)
  ├─ Layer1: 2×BasicBlock(64→64)
  ├─ Layer2: 2×BasicBlock(64→128, stride=2)
  └─ Layer3: 2×BasicBlock(128→256, stride=2)
  ↓ [B, 256, 12, 12]
KeypointHead → [B, 17, H, W] heatmaps
DensePoseHead → [B, 25, H, W] parts + [B, 48, H, W] UV
```

**关键技术**:
- **相位净化** (`phase_sanitize`): 差分相位消除载波频偏
- **天线注意力** (`apply_antenna_attention`): ruvector-attn-mincut 自动选择天线对
- **空间注意力** (`apply_spatial_attention`): 长程空间依赖建模

#### 2.1.4 损失函数 (`losses.rs`)

**目的**: 多任务损失计算，支持关键点、DensePose、知识蒸馏。

**损失组件**:

| 损失 | 公式 | 用途 |
|------|------|------|
| Keypoint Loss | MSE(heatmap_pred, heatmap_gt) × visibility | 关键点定位 |
| DensePose Part | CrossEntropy(part_logits, part_labels) | 身体部位分割 |
| DensePose UV | SmoothL1(uv_pred, uv_gt) × foreground_mask | 表面坐标回归 |
| Transfer Loss | MSE(student_features, teacher_features) | 跨模态知识蒸馏 |

**组合公式**:
```
L_total = λ_kp·L_kp + λ_dp·L_dp + λ_tr·L_tr
```

#### 2.1.5 训练器 (`trainer.rs`)

**目的**: 完整的训练循环实现，支持验证、检查点、早停。

**核心功能**:
- **优化器**: AdamW，支持权重衰减
- **学习率调度**: 线性 warmup + 多步衰减
- **梯度裁剪**: L2 范数限制
- **验证**: 每 N 轮验证 PCK@0.2 和 OKS
- **检查点**: 保存 top-K 最佳模型
- **早停**: 验证指标不改善时自动停止

**确定性保证**:
- LCG (Linear Congruential Generator) 洗牌: `seed = config.seed XOR epoch`
- 固定的批次构造顺序

#### 2.1.6 评估指标 (`metrics.rs`)

**目的**: COCO 风格的关键点评估指标。

**指标定义**:

| 指标 | 定义 | 阈值 |
|------|------|------|
| PCK@0.2 | Percentage of Correct Keypoints | 0.2 × torso_diameter |
| OKS | Object Keypoint Similarity | 按关节 σ 加权 |
| MPJPE | Mean Per Joint Position Error | 毫米 |

**高级功能**:
- **匈牙利算法** (`hungarian_assignment`): O(n³) 最优二分匹配
- **动态 min-cut 匹配** (`DynamicPersonMatcher`): ruvector-mincut 增量更新
- **多帧跟踪**: 支持视频序列的时序一致性

#### 2.1.7 域适应 (`domain.rs`)

**目的**: MERIDIAN Phase 2 - 跨环境泛化。

**组件**:
- **Gradient Reversal Layer**: 梯度反向传播，实现对抗训练
- **Domain Factorizer**: 将特征分解为姿态相关和环境相关
- **Domain Classifier**: 预测样本来源域
- **AdversarialSchedule**: λ 退火调度

**纯 Rust 实现**: 不依赖 tch，使用纯数学运算。

#### 2.1.8 几何编码 (`geometry.rs`)

**目的**: MERIDIAN Phase 3 - AP 位置感知的几何编码。

**组件**:
- **FourierPositionalEncoding**: 3D 坐标的傅里叶位置编码
- **DeepSets**: 置换不变集合编码器
- **GeometryEncoder**: AP 位置 → 64 维几何向量
- **FilmLayer**: Feature-wise Linear Modulation，条件特征调制

#### 2.1.9 快速适应 (`rapid_adapt.rs`)

**目的**: MERIDIAN Phase 5 - 少样本测试时训练。

**功能**:
- **LoRA 适配**: 低秩权重更新
- **对比学习**: 时序相邻帧为正样本
- **熵最小化**: 置信度锐化
- **缓冲管理**: 最大 10,000 帧的环形缓冲

#### 2.1.10 虚拟增强 (`virtual_aug.rs`)

**目的**: MERIDIAN Phase 4 - 域随机化数据增强。

**变换管道**:
```
1. Room-scale amplitude attenuation: val / room_scale
2. Reflection modulation: refl_coeff + (1-refl_coeff) × cos(π×k/n)
3. Scatterer interference: Σ 0.05 × sin(2π×(s+1)×k/n)
4. Gaussian noise: N(0, noise_std²)
```

#### 2.1.11 验收指标 (`ruview_metrics.rs`)

**目的**: ADR-031 三级验收测试。

**指标**:

| 级别 | 要求 | 部署门槛 |
|------|------|----------|
| Bronze | Metric 2 (Tracking) | 原型演示 |
| Silver | Metrics 1+2 (Pose + Tracking) | 生产候选 |
| Gold | All three (+ Vital Signs) | 完整部署 |

**指标详情**:
- **Metric 1 (Joint Error)**: PCK@0.2 ≥ 0.70, OKS ≥ 0.50, jitter < 3cm
- **Metric 2 (Tracking)**: MOTA, ID switches = 0, fragmentation < 5%
- **Metric 3 (Vital Signs)**: Breathing error ≤ 2 BPM, SNR ≥ 6dB

#### 2.1.12 证明协议 (`proof.rs`)

**目的**: 确定性训练验证，防止模拟数据造假。

**协议流程**:
```
1. 固定种子创建 SyntheticCsiDataset (seed = 42)
2. 固定种子初始化模型 (tch::manual_seed(0))
3. 执行 N_PROOF_STEPS (50) 步训练
4. 验证损失下降
5. 计算模型权重 SHA-256
6. 与预期哈希值比较
```

**信任终止开关**: 退出码 0=PASS, 1=FAIL, 2=SKIP

#### 2.1.13 子载波处理 (`subcarrier.rs`)

**目的**: CSI 子载波重采样和选择。

**算法**:
- **线性插值**: `interpolate_subcarriers`，端点保持
- **稀疏正则化**: `interpolate_subcarriers_sparse`，高斯基 + Neumann 求解器
- **方差选择**: `select_subcarriers_by_variance`，选择信息量最大的子载波

#### 2.1.14 错误处理 (`error.rs`)

**目的**: 统一的错误类型层次。

**错误类型**:
- `TrainError`: 顶层聚合错误
- `ConfigError`: 配置验证/加载错误
- `DatasetError`: 数据加载错误
- `SubcarrierError`: 子载波处理错误

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 训练前向传播流程

```rust
// 1. 输入处理
let clean_phase = phase_sanitize(phase);  // 差分相位净化
let flat_amp = amplitude.reshape([batch, -1]);
let flat_phase = clean_phase.reshape([batch, -1]);

// 2. 模态转换
let spatial = self.translator.forward_t(&flat_amp, &flat_phase, train);
//   └─ attn_mincut 天线注意力
//   └─ FC 层转换到 3×48×48
//   └─ 空间卷积细化

// 3. 特征提取
let features = self.backbone.forward_t(&spatial, train);

// 4. 多任务头
let keypoints = self.kp_head.forward_t(&features, heatmap_size, train);
let (part_logits, uv_coords) = self.dp_head.forward_t(&features, heatmap_size, train);
```

#### 3.1.2 批次构造流程

```rust
// 确定性洗牌
let shuffle_seed = self.config.seed ^ (epoch as u64);
let batches = make_batches(dataset, batch_size, true, shuffle_seed, device);

// LCG 洗牌算法
fn lcg_shuffle(indices: &mut [usize], seed: u64) {
    let mut state = seed.wrapping_add(1);
    let mul: u64 = 6364136223846793005;  // Knuth's MMIX
    let inc: u64 = 1442695040888963407;
    for i in (1..n).rev() {
        state = state.wrapping_mul(mul).wrapping_add(inc);
        let j = (state >> 33) as usize % (i + 1);
        indices.swap(i, j);
    }
}
```

#### 3.1.3 损失计算流程

```rust
// 1. 生成目标热图
let target_hm = generate_target_heatmaps(&kp_nd, &vis_nd, heatmap_size, 2.0);

// 2. 关键点损失
let kp_loss = keypoint_loss(&pred_heatmaps, &target_hm, &visibility);

// 3. DensePose 损失 (可选)
let part_loss = cross_entropy_loss(part_logits, part_labels);
let uv_loss = smooth_l1_loss(uv_pred, uv_gt) * foreground_mask;

// 4. 知识蒸馏损失 (可选)
let transfer_loss = mse_loss(student_features, teacher_features);

// 5. 加权组合
let total = lambda_kp * kp_loss + lambda_dp * (part_loss + uv_loss) 
            + lambda_tr * transfer_loss;
```

### 3.2 关键数据结构

#### 3.2.1 样本结构

```rust
pub struct CsiSample {
    pub amplitude: Array4<f32>,          // [T, Tx, Rx, Subcarriers]
    pub phase: Array4<f32>,              // [T, Tx, Rx, Subcarriers]
    pub keypoints: Array2<f32>,          // [17, 2] (x, y) in [0,1]
    pub keypoint_visibility: Array1<f32>, // [17] 0=不可见, 1=标记不可见, 2=可见
    pub subject_id: u32,
    pub action_id: u32,
    pub frame_id: u64,
}
```

#### 3.2.2 模型输出

```rust
pub struct ModelOutput {
    pub keypoints: Tensor,      // [B, 17, H, W] heatmaps
    pub part_logits: Tensor,    // [B, 25, H, W] 24 parts + background
    pub uv_coords: Tensor,      // [B, 48, H, W] 24×2 UV channels
    pub features: Tensor,       // [B, 256, H/4, W/4] backbone features
}
```

#### 3.2.3 损失输出

```rust
pub struct WiFiLossComponents {
    pub total: f32,
    pub keypoint: f32,
    pub densepose: Option<f32>,
    pub transfer: Option<f32>,
    pub details: HashMap<String, f32>,
}
```

### 3.3 关键协议

#### 3.3.1 证明协议常量

```rust
pub const N_PROOF_STEPS: usize = 50;        // 训练步数
pub const PROOF_SEED: u64 = 42;             // 数据集种子
pub const MODEL_SEED: i64 = 0;              // 模型种子
pub const PROOF_BATCH_SIZE: usize = 4;      // 批次大小
pub const PROOF_DATASET_SIZE: usize = 200;  // 数据集大小
```

#### 3.3.2 COCO 关键点 σ 值

```rust
pub const COCO_KP_SIGMAS: [f32; 17] = [
    0.026, 0.025, 0.025, 0.035, 0.035,  // nose, eyes, ears
    0.079, 0.079, 0.072, 0.072,         // shoulders, elbows
    0.062, 0.062, 0.107, 0.107,         // wrists, hips
    0.087, 0.087, 0.089, 0.089,         // knees, ankles
];
```

### 3.4 命令行工具

#### 3.4.1 train 二进制

```bash
# 基本用法
cargo run --features tch-backend --bin train

# 自定义配置
cargo run --features tch-backend --bin train -- \
    --config config.json --data-dir /data/mm-fi

# GPU 训练
cargo run --features tch-backend --bin train -- --cuda

# 冒烟测试
cargo run --features tch-backend --bin train -- --dry-run
```

#### 3.4.2 verify-training 二进制

```bash
# 生成预期哈希
cargo run --bin verify-training -- --generate-hash

# 验证训练
cargo run --bin verify-training

# 详细输出
cargo run --bin verify-training -- --verbose
```

---

## 4. 关键代码路径与文件引用

### 4.1 源代码文件清单

| 文件 | 行数 | 核心功能 | 测试覆盖 |
|------|------|----------|----------|
| `lib.rs` | 91 | 模块导出、crate 根 | 内联测试 |
| `config.rs` | 507 | 配置管理 | 单元测试 + 集成测试 |
| `dataset.rs` | 1000+ | 数据集实现 | 单元测试 + 集成测试 |
| `model.rs` | 1032 | 神经网络模型 | 单元测试 |
| `trainer.rs` | 776 | 训练循环 | 单元测试 |
| `losses.rs` | 1000+ | 损失函数 | 单元测试 + 集成测试 |
| `metrics.rs` | 1000+ | 评估指标 | 单元测试 + 集成测试 |
| `eval.rs` | 151 | 跨域评估 | 单元测试 |
| `domain.rs` | 400 | 域适应 | 单元测试 |
| `geometry.rs` | 365 | 几何编码 | 单元测试 |
| `rapid_adapt.rs` | 317 | 快速适应 | 单元测试 |
| `ruview_metrics.rs` | 947 | 验收指标 | 单元测试 |
| `subcarrier.rs` | 414 | 子载波处理 | 单元测试 + 集成测试 |
| `virtual_aug.rs` | 297 | 虚拟增强 | 单元测试 |
| `proof.rs` | 461 | 证明协议 | 单元测试 + 集成测试 |
| `error.rs` | 357 | 错误类型 | - |
| `bin/train.rs` | 294 | 训练 CLI | - |
| `bin/verify_training.rs` | 269 | 验证 CLI | - |

### 4.2 关键代码路径

#### 4.2.1 训练入口

```
main() [bin/train.rs:85]
  └─ run_training() [bin/train.rs:228]
       └─ Trainer::new() [trainer.rs:87]
       └─ Trainer::train() [trainer.rs:111]
            ├─ make_batches() [trainer.rs:432]
            ├─ model.forward_train() [model.rs:179]
            ├─ loss_fn.forward() [losses.rs:213]
            └─ evaluate() [trainer.rs:349]
```

#### 4.2.2 模型前向

```
WiFiDensePoseModel::forward_impl() [model.rs:196]
  ├─ phase_sanitize() [model.rs:242]
  ├─ ModalityTranslator::forward_t() [model.rs:471]
  │    ├─ apply_antenna_attention() [model.rs:278]
  │    └─ spatial refinement conv
  ├─ Backbone::forward_t() [model.rs:577]
  ├─ KeypointHead::forward_t() [model.rs:744]
  └─ DensePoseHead::forward_t() [model.rs:840]
```

#### 4.2.3 数据加载

```
MmFiDataset::discover() [dataset.rs:312]
  └─ walk subject directories (S01, S02, ...)
       └─ walk action directories (A01, A02, ...)
            └─ peek_npy_first_dim() [dataset.rs:733]

MmFiDataset::get() [dataset.rs:432]
  ├─ locate() [dataset.rs:412] - 二分查找
  ├─ load_npy_f32() [dataset.rs:700]
  ├─ interpolate_subcarriers() [subcarrier.rs:42]
  └─ load_npy_kp() [dataset.rs:716]
```

### 4.3 测试文件清单

| 文件 | 测试数 | 覆盖模块 |
|------|--------|----------|
| `tests/test_config.rs` | 20+ | 配置验证 |
| `tests/test_dataset.rs` | 25+ | 数据集加载 |
| `tests/test_losses.rs` | 15+ | 损失计算 |
| `tests/test_metrics.rs` | 18+ | 评估指标 |
| `tests/test_proof.rs` | 8+ | 证明协议 |
| `tests/test_subcarrier.rs` | 20+ | 子载波处理 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
wifi-densepose-train
  ├─ wifi-densepose-signal (信号处理)
  └─ wifi-densepose-nn (神经网络基元)
```

### 5.2 外部依赖 (关键)

| Crate | 用途 | 版本 |
|-------|------|------|
| `tch` | PyTorch Rust 绑定 | workspace |
| `ndarray` | N 维数组 | workspace |
| `ndarray-npy` | NumPy 文件读写 | workspace |
| `serde`/`serde_json` | 序列化 | workspace |
| `ruvector-mincut` | 子多项式 min-cut | workspace |
| `ruvector-attn-mincut` | 注意力 min-cut | workspace |
| `ruvector-solver` | 稀疏求解器 | workspace |
| `ruvector-temporal-tensor` | 时序压缩 | workspace |
| `ruvector-attention` | 注意力机制 | workspace |
| `petgraph` | 图算法 | workspace |
| `sha2` | SHA-256 哈希 | workspace |
| `clap` | CLI 解析 | workspace |
| `tracing` | 结构化日志 | workspace |
| `thiserror` | 错误派生 | workspace |

### 5.3 特征标志

| 特征 | 描述 | 依赖 |
|------|------|------|
| `tch-backend` | 启用 PyTorch 训练 | `tch` |
| `cuda` | GPU 支持 | `tch-backend` |

### 5.4 外部工具交互

- **MM-Fi 数据集**: 从 `data/mm-fi` 加载 `.npy` 文件
- **TensorBoard/CSV**: 训练日志输出到 `log_dir`
- **检查点**: 模型保存到 `checkpoint_dir`

---

## 6. 风险、边界与改进建议

### 6.1 风险分析

#### 6.1.1 技术风险

| 风险 | 等级 | 描述 | 缓解措施 |
|------|------|------|----------|
| tch 绑定兼容性 | 中 | PyTorch 版本升级可能破坏 ABI | 锁定版本，CI 测试 |
| 数值稳定性 | 中 | 梯度爆炸/消失 | 梯度裁剪，BatchNorm |
| 内存泄漏 | 低 | 长时序序列可能导致 OOM | 窗口切分，压缩缓冲 |
| 确定性漂移 | 低 | 多线程/CUDA 非确定性 | CPU 证明，固定种子 |

#### 6.1.2 工程风险

| 风险 | 等级 | 描述 | 缓解措施 |
|------|------|------|----------|
| 代码复杂度 | 中 | 模块多，依赖复杂 | 文档完善，接口稳定 |
| 测试覆盖 | 中 | 部分路径难测试 | 集成测试，确定性数据 |
| 性能瓶颈 | 低 | 数据加载可能成为瓶颈 | 并行加载，预取 |

### 6.2 边界条件

#### 6.2.1 输入边界

- **最小批次**: 1 (但 BatchNorm 可能不稳定)
- **最大子载波**: 受限于内存 (测试到 114)
- **时间窗口**: 必须 ≥ 1 帧
- **关键点**: 固定 17 (COCO)

#### 6.2.2 数值边界

- **学习率**: > 0，建议 1e-4 ~ 1e-2
- **损失权重**: 总和 > 0
- **梯度范数**: > 0，默认 1.0
- **PCK 阈值**: 0.2 (标准) 或 0.5 (宽松)

#### 6.2.3 资源边界

- **GPU 内存**: 取决于批次大小和模型尺寸
- **CPU 内存**: 合成数据集可任意大，MM-Fi 受限于磁盘
- **磁盘**: 检查点文件 (~MB 级)

### 6.3 改进建议

#### 6.3.1 性能优化

1. **数据加载并行化**
   - 当前: 单线程数据加载
   - 建议: 使用 `num_workers` 实现多线程预取

2. **混合精度训练**
   - 当前: f32 全精度
   - 建议: 添加 `tch::Kind::Half` 支持

3. **模型编译**
   - 建议: 集成 `torch.compile` (PyTorch 2.0+)

#### 6.3.2 功能增强

1. **动态学习率调度**
   - 当前: 多步衰减
   - 建议: 添加 Cosine Annealing, ReduceLROnPlateau

2. **模型集成**
   - 建议: 支持多模型投票/平均

3. **可视化**
   - 建议: 集成 TensorBoard 或 Weights & Biases

#### 6.3.3 代码质量

1. **错误处理细化**
   - 当前: 部分错误使用 `String` 消息
   - 建议: 添加更多结构化错误变体

2. **日志级别控制**
   - 当前: 全局日志级别
   - 建议: 模块级日志过滤

3. **配置热重载**
   - 建议: 支持训练过程中动态调整部分参数

#### 6.3.4 测试增强

1. **模糊测试**
   - 建议: 使用 `proptest` 生成随机输入

2. **性能基准**
   - 建议: 添加 `criterion` 基准测试

3. **端到端测试**
   - 建议: 完整训练流程的集成测试

---

## 7. 总结

`wifi-densepose-train` 是一个功能完整、架构清晰的深度学习训练 crate。其核心优势包括：

1. **确定性设计**: 从数据生成到模型训练的全程可复现
2. **模块化架构**: 清晰的模块划分，易于扩展和维护
3. **MERIDIAN 支持**: 完整的跨域泛化能力
4. **生产就绪**: 三级验收指标，适合实际部署
5. **Rust 生态集成**: 充分利用 ruvector 系列 crate 的高性能算法

该 crate 是 WiFi-DensePose 项目的核心训练基础设施，为从研究到生产的全链路提供了可靠的技术支撑。
