# wifi-densepose-train 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-train`  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位

`wifi-densepose-train` 是 WiFi-DensePose 项目的**训练管道 crate**，负责：

- **模型训练**: 基于 PyTorch (tch-rs) 的端到端训练循环
- **数据加载**: MM-Fi 数据集读取与合成数据集生成
- **损失计算**: 关键点热图损失 + DensePose 损失 + 知识蒸馏损失
- **评估指标**: PCK@0.2、OKS、MOTA 等多维度评估
- **跨域泛化**: MERIDIAN 架构支持（域对抗训练、快速适应）
- **确定性验证**: SHA-256 证明机制确保训练可复现

### 1.2 核心使用场景

| 场景 | 说明 |
|------|------|
| **完整训练** | `cargo run --bin train --features tch-backend` |
| **干运行测试** | `--dry-run` 使用合成数据验证管道 |
| **信任证明** | `verify-training` 二进制验证确定性 |
| **基准测试** | `cargo bench` 测试子载波插值等性能 |
| **跨域评估** | 支持多环境、多硬件的泛化测试 |

---

## 2. 功能点目的

### 2.1 模块功能矩阵

| 模块 | 功能目的 | 关键特性 |
|------|----------|----------|
| `config` | 集中管理训练超参数 | JSON 序列化、验证、默认值 |
| `dataset` | 数据加载与预处理 | MM-Fi 读取、合成数据、DataLoader、时序压缩 |
| `subcarrier` | 子载波插值与选择 | 114→56 线性插值、稀疏正则化、方差选择 |
| `losses` | 多任务损失计算 | 关键点 MSE、DensePose CE+SmoothL1、蒸馏 MSE |
| `metrics` | 评估指标计算 | PCK@0.2、OKS、匈牙利匹配、动态 min-cut |
| `model` | WiFi-DensePose 模型 | ModalityTranslator + ResNet18 骨干 + 双头输出 |
| `trainer` | 训练循环编排 | AdamW、LR 调度、早停、检查点保存 |
| `proof` | 确定性验证 | SHA-256 权重哈希、损失下降验证 |
| `domain` | 域对抗训练 (MERIDIAN) | GRL、域分解器、域分类器、对抗调度 |
| `geometry` | 几何编码 (MERIDIAN) | Fourier 位置编码、DeepSets、FiLM 层 |
| `rapid_adapt` | 快速适应 (MERIDIAN) | LoRA、对比学习、熵最小化 |
| `virtual_aug` | 虚拟域增强 | 房间尺度、反射系数、散射体模拟 |
| `eval` | 跨域评估 | MPJPE、域间隙比、适应加速比 |
| `ruview_metrics` | 三级验收测试 | Bronze/Silver/Gold 分层指标 |

### 2.2 关键设计决策

1. **Feature-gated PyTorch**: `tch-backend` feature 控制 PyTorch 依赖，无 feature 时仅提供数据/配置 API
2. **纯 Rust 域组件**: MERIDIAN 的域对抗组件 (`domain`, `geometry`, `rapid_adapt`, `virtual_aug`) 完全用纯 Rust 实现，不依赖 tch
3. **确定性保证**: 所有随机性来自可复现的 Xorshift64/LCG，支持 SHA-256 训练证明

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 训练前向流程 (model.rs)

```
amplitude [B, T*tx*rx, sub] ─┐
                             ├─► ModalityTranslator ─► [B, 3, 48, 48]
phase     [B, T*tx*rx, sub] ─┘         │
                                      ▼
                               ResNet18-like backbone
                                       │
                            ┌──────────┴──────────┐
                            ▼                     ▼
                      KeypointHead          DensePoseHead
                    [B,17,H,W] heatmaps   [B,25,H,W] parts
                                           [B,48,H,W] UV
```

**ModalityTranslator 细节**:
- 输入展平 CSI → `attn_mincut` 门控 → FC 融合 → 空间卷积 → 伪图像输出
- 使用 `ruvector-attn-mincut` 进行天线路径自注意力

#### 3.1.2 训练循环 (trainer.rs)

```rust
for epoch in 1..=num_epochs {
    // 1. LR 调度（warmup + milestone decay）
    // 2. 确定性 shuffle (LCG seed = config.seed ^ epoch)
    // 3. 批次训练：
    //    - forward_train() → ModelOutput
    //    - kp_to_heatmap_tensor() → 生成目标热图
    //    - loss_fn.forward() → 加权总损失
    //    - backward() + clip_grad_norm() + step()
    // 4. 验证（每 val_every_epochs 轮）
    // 5. 检查点保存（按 PCK 排序，保留 top-k）
    // 6. 早停检测
}
```

#### 3.1.3 子载波插值 (subcarrier.rs)

```rust
// 线性插值 114 → 56
pub fn interpolate_subcarriers(arr: &Array4<f32>, target_sc: usize) -> Array4<f32>

// 稀疏正则化插值（使用 ruvector-solver NeumannSolver）
pub fn interpolate_subcarriers_sparse(arr: &Array4<f32>, target_sc: usize) -> Array4<f32>

// 基于方差的子载波选择
pub fn select_subcarriers_by_variance(arr: &Array4<f32>, k: usize) -> Vec<usize>
```

**插值权重计算**:
```rust
pub fn compute_interp_weights(src_sc: usize, target_sc: usize) -> Vec<(usize, usize, f32)>
// 返回 (i0, i1, frac)：目标位置 k 映射到源位置 pos = k * (src_sc-1) / (target_sc-1)
// i0 = floor(pos), i1 = ceil(pos), frac = pos - floor(pos)
```

### 3.2 关键数据结构

#### 3.2.1 配置结构 (config.rs)

```rust
pub struct TrainingConfig {
    // 数据/信号
    pub num_subcarriers: usize,      // 56 (目标)
    pub native_subcarriers: usize,   // 114 (原始 MM-Fi)
    pub num_antennas_tx: usize,      // 3
    pub num_antennas_rx: usize,      // 3
    pub window_frames: usize,        // 100
    pub heatmap_size: usize,         // 56
    
    // 模型
    pub num_keypoints: usize,        // 17 (COCO)
    pub num_body_parts: usize,       // 24
    pub backbone_channels: usize,    // 256
    
    // 优化
    pub batch_size: usize,           // 8
    pub learning_rate: f64,          // 1e-3
    pub weight_decay: f64,           // 1e-4
    pub num_epochs: usize,           // 50
    pub warmup_epochs: usize,        // 5
    pub lr_milestones: Vec<usize>,   // [30, 45]
    pub lr_gamma: f64,               // 0.1
    pub grad_clip_norm: f64,         // 1.0
    
    // 损失权重
    pub lambda_kp: f64,              // 0.3
    pub lambda_dp: f64,              // 0.6
    pub lambda_tr: f64,              // 0.1
    
    // 验证/检查点
    pub val_every_epochs: usize,     // 1
    pub early_stopping_patience: usize, // 10
    pub checkpoint_dir: PathBuf,
    pub log_dir: PathBuf,
    pub save_top_k: usize,           // 3
    
    // 设备
    pub use_gpu: bool,
    pub gpu_device_id: i64,
    pub num_workers: usize,          // 4
    
    // 可复现性
    pub seed: u64,                   // 42
}
```

#### 3.2.2 样本结构 (dataset.rs)

```rust
pub struct CsiSample {
    pub amplitude: Array4<f32>,          // [T, n_tx, n_rx, n_sc]
    pub phase: Array4<f32>,              // [T, n_tx, n_rx, n_sc]
    pub keypoints: Array2<f32>,          // [17, 2] (x, y) in [0, 1]
    pub keypoint_visibility: Array1<f32>, // [17] 0=不可见, 1=标记不可见, 2=可见
    pub subject_id: u32,
    pub action_id: u32,
    pub frame_id: u64,
}
```

#### 3.2.3 损失输出 (losses.rs)

```rust
pub struct WiFiLossComponents {
    pub total: f32,
    pub keypoint: f32,
    pub densepose: Option<f32>,
    pub transfer: Option<f32>,
    pub details: HashMap<String, f32>, // "kp_mse", "dp_part_ce", "dp_uv_smooth_l1", ...
}

pub struct LossWeights {
    pub lambda_kp: f64,  // 0.3
    pub lambda_dp: f64,  // 0.6
    pub lambda_tr: f64,  // 0.1
}
```

#### 3.2.4 评估结果 (metrics.rs)

```rust
pub struct MetricsResult {
    pub pck: f32,              // PCK@0.2
    pub oks: f32,              // 平均 OKS
    pub num_keypoints: usize,
    pub num_samples: usize,
}

pub struct AggregatedMetrics {
    pub pck_02: f32,
    pub pck_05: f32,
    pub per_joint_pck: [f32; 17],
    pub oks: f32,
    pub oks_values: Vec<f32>,
    pub frames_evaluated: usize,
    pub keypoints_evaluated: usize,
}
```

### 3.3 协议与算法

#### 3.3.1 确定性训练证明协议 (proof.rs)

```rust
pub const N_PROOF_STEPS: usize = 50;
pub const PROOF_SEED: u64 = 42;
pub const MODEL_SEED: i64 = 0;
pub const PROOF_BATCH_SIZE: usize = 4;
pub const PROOF_DATASET_SIZE: usize = 200;

pub struct ProofResult {
    pub initial_loss: f64,
    pub final_loss: f64,
    pub loss_decreased: bool,
    pub loss_trajectory: Vec<f64>,
    pub model_hash: String,          // SHA-256 of all weight tensors
    pub expected_hash: Option<String>,
    pub hash_matches: Option<bool>,
    pub steps_completed: usize,
}
```

**验证流程**:
1. 固定种子初始化模型和数据
2. 执行 50 步训练
3. 验证损失下降
4. 计算权重 SHA-256
5. 与预期哈希比较

**退出码**:
- 0: PASS（哈希匹配且损失下降）
- 1: FAIL（哈希不匹配或损失未下降）
- 2: SKIP（无预期哈希文件）

#### 3.3.2 匈牙利算法实现 (metrics.rs)

```rust
pub fn hungarian_assignment(cost_matrix: &[Vec<f32>]) -> Vec<(usize, usize)>
```

- O(n³) 复杂度
- 基于势函数的增广路径算法
- 用于预测-真值人体匹配

#### 3.3.3 动态 Min-Cut 匹配 (metrics.rs)

```rust
pub struct DynamicPersonMatcher {
    inner: DynamicMinCut,  // from ruvector-mincut
    n_pred: usize,
    n_gt: usize,
}

impl DynamicPersonMatcher {
    pub fn new(cost_matrix: &[Vec<f32>]) -> Self
    pub fn add_person(&mut self, pred_idx: usize, gt_idx: usize, oks_cost: f32)
    pub fn remove_person(&mut self, pred_idx: usize, gt_idx: usize)
    pub fn assign(&self) -> Vec<(usize, usize)>
}
```

- 增量更新：O(n^1.5 log n) 均摊
- 适用于视频序列中的时序一致性匹配

#### 3.3.4 MERIDIAN 域对抗训练 (domain.rs)

```rust
// 梯度反转层
pub struct GradientReversalLayer { pub lambda: f32 }

// 域分解器：分离姿态相关特征和环境特征
pub struct DomainFactorizer {
    pub pose_fc1: Linear,   // 64 → 128
    pub pose_fc2: Linear,   // 128 → 64
    pub env_fc: Linear,     // 64 → 32
}

// 域分类器
pub struct DomainClassifier {
    pub fc1: Linear,        // 64 → 32
    pub fc2: Linear,        // 32 → n_domains
}

// 对抗调度：lambda(p) = 2/(1+exp(-10p)) - 1
pub struct AdversarialSchedule { pub max_epochs: usize }
```

#### 3.3.5 快速适应 (rapid_adapt.rs)

```rust
pub enum AdaptationLoss {
    ContrastiveTTT { epochs: usize, lr: f32 },
    EntropyMin { epochs: usize, lr: f32 },
    Combined { epochs: usize, lr: f32, lambda_ent: f32 },
}

pub struct RapidAdaptation {
    pub min_calibration_frames: usize,  // 默认 200 (10s @ 20Hz)
    pub lora_rank: usize,
    pub adaptation_loss: AdaptationLoss,
    pub max_buffer_frames: usize,       // 默认 10000
    calibration_buffer: Vec<Vec<f32>>,
}

pub struct AdaptationResult {
    pub lora_weights: Vec<f32>,
    pub final_loss: f32,
    pub frames_used: usize,
    pub adaptation_epochs: usize,
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心源文件

| 文件 | 行数 | 主要职责 |
|------|------|----------|
| `src/lib.rs` | 91 | 模块导出、feature-gating、版本常量 |
| `src/config.rs` | 507 | TrainingConfig 定义、验证、JSON 序列化 |
| `src/dataset.rs` | 1000+ | CsiDataset trait、MmFiDataset、SyntheticCsiDataset、DataLoader、CompressedCsiBuffer |
| `src/subcarrier.rs` | 414 | 子载波插值、稀疏插值、方差选择 |
| `src/losses.rs` | 1000+ | WiFiDensePoseLoss、热图生成、功能 API |
| `src/metrics.rs` | 1000+ | PCK/OKS 计算、MetricsAccumulator、匈牙利算法、DynamicPersonMatcher |
| `src/model.rs` | 1000+ | WiFiDensePoseModel、ModalityTranslator、Backbone、KeypointHead、DensePoseHead |
| `src/trainer.rs` | 776 | Trainer、训练循环、批次构造、热图工具 |
| `src/proof.rs` | 461 | 确定性证明、SHA-256 哈希、proof_config |
| `src/domain.rs` | 400 | MERIDIAN 域对抗组件（纯 Rust） |
| `src/geometry.rs` | 365 | Fourier 编码、DeepSets、GeometryEncoder、FiLM |
| `src/rapid_adapt.rs` | 317 | LoRA 快速适应、对比学习、熵最小化 |
| `src/virtual_aug.rs` | 297 | 虚拟域增强、Xorshift64 PRNG |
| `src/eval.rs` | 151 | 跨域评估、MPJPE、域间隙比 |
| `src/ruview_metrics.rs` | 947 | 三级验收测试（Bronze/Silver/Gold） |

### 4.2 二进制文件

| 文件 | 行数 | 功能 |
|------|------|------|
| `src/bin/train.rs` | 294 | 训练入口、CLI 参数、数据集构造 |
| `src/bin/verify_training.rs` | 269 | 信任证明验证工具 |

### 4.3 测试文件

| 文件 | 行数 | 覆盖范围 |
|------|------|----------|
| `tests/test_config.rs` | 457 | 配置验证、JSON 往返、默认值 |
| `tests/test_dataset.rs` | 460 | 合成数据集、DataLoader、边界情况 |
| `tests/test_losses.rs` | 451 | 损失计算、热图生成（tch-backend gated） |
| `tests/test_metrics.rs` | 413 | PCK/OKS 计算、匈牙利算法 |
| `tests/test_proof.rs` | 225 | 证明验证、检查点目录（tch-backend gated） |
| `tests/test_subcarrier.rs` | 389 | 插值、方差选择、确定性 |

### 4.4 基准测试

| 文件 | 功能 |
|------|------|
| `benches/training_bench.rs` | 子载波插值、合成数据集迭代、PCK 计算、配置验证 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```toml
# Cargo.toml
wifi-densepose-signal = { path = "../wifi-densepose-signal" }
wifi-densepose-nn = { path = "../wifi-densepose-nn" }
```

### 5.2 外部依赖（关键）

| Crate | 用途 | 版本 |
|-------|------|------|
| `tch` | PyTorch Rust 绑定（可选） | 0.14 |
| `ndarray` | N 维数组 | 0.15 |
| `ndarray-npy` | NumPy 文件读取 | 0.8 |
| `petgraph` | 图算法（匈牙利算法） | 0.6 |
| `ruvector-mincut` | 子多项式 min-cut | 2.0.4 |
| `ruvector-attn-mincut` | 注意力门控 min-cut | 2.0.4 |
| `ruvector-temporal-tensor` | 时序张量压缩 | 2.0.4 |
| `ruvector-solver` | 稀疏求解器（Neumann） | 2.0.4 |
| `ruvector-attention` | 缩放点积注意力 | 2.0.4 |
| `sha2` | SHA-256 哈希（证明） | 0.10 |
| `serde`/`serde_json` | 配置序列化 | 1.0 |
| `thiserror`/`anyhow` | 错误处理 | 1.0 |
| `clap` | CLI 解析 | 4.4 |
| `tracing` | 结构化日志 | 0.1 |
| `indicatif` | 进度条 | 0.17 |
| `memmap2` | 内存映射 | 0.9 |
| `walkdir` | 目录遍历 | 2.4 |
| `csv` | CSV 日志 | 1.3 |
| `chrono` | 时间处理 | 0.4 |
| `tokio` | 异步运行时 | 1.35 |

### 5.3 Feature 标志

```toml
[features]
default = []
tch-backend = ["tch"]      # 启用 PyTorch 训练
cuda = ["tch-backend"]     # CUDA 支持
```

**Feature-gated 模块**:
- `losses` (tch-backend)
- `metrics` (tch-backend)
- `model` (tch-backend)
- `proof` (tch-backend)
- `trainer` (tch-backend)

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **tch 依赖体积** | 中 | PyTorch 动态库增加二进制体积和构建复杂度 |
| **CUDA 内存泄漏** | 中 | tch-rs 的 Tensor 生命周期需小心管理 |
| **MM-Fi 数据格式** | 低 | 硬编码 NPY 格式，未来数据集变更需适配 |
| **min-cut 算法稳定性** | 低 | ruvector-mincut 的数值稳定性需持续验证 |
| **LoRA 适应收敛** | 中 | rapid_adapt 的梯度下降简化实现可能不收敛 |

### 6.2 边界条件

| 边界 | 当前处理 | 限制 |
|------|----------|------|
| 空数据集 | `TrainError::EmptyDataset` | 训练前显式检查 |
| 零子载波 | `ConfigError::invalid_value` | 配置验证拒绝 |
| 全零损失权重 | 配置验证拒绝 | 至少一个权重 > 0 |
| warmup >= epochs | 配置验证拒绝 | 必须 warmup < epochs |
| 大 batch_size | 内存限制 | 依赖可用 GPU/CPU 内存 |
| 时序窗口边界 | `num_windows()` 计算 | 帧数 < window_frames 时跳过 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **子载波插值 SIMD**: 当前纯 Rust 循环，可考虑 `ndarray` 的 SIMD 加速
2. **数据加载并行**: DataLoader 当前单线程，可实现多线程预取
3. **检查点异步保存**: 当前同步保存阻塞训练，可后台写入

#### 6.3.2 功能扩展

1. **混合精度训练**: 支持 FP16/BF16 减少显存占用
2. **分布式训练**: 添加 DDP (DistributedDataParallel) 支持
3. **更多数据集**: 支持 Widar3、EI 等其他 WiFi 数据集格式
4. **在线学习**: 支持流式数据持续学习

#### 6.3.3 可维护性

1. **配置版本化**: TrainingConfig 添加版本字段，支持迁移
2. **指标可视化**: 集成 TensorBoard 或 WandB 日志
3. **模型导出**: 支持 ONNX 导出便于部署
4. **文档完善**: 添加更多架构图和教程

#### 6.3.4 可靠性

1. **混沌测试**: 随机注入故障验证恢复能力
2. **数值稳定性测试**: 梯度爆炸/消失检测
3. **内存压力测试**: 大 batch/长序列边界测试
4. **跨平台 CI**: 测试 Windows/macOS/Linux 一致性

### 6.4 技术债务

| 项目 | 优先级 | 说明 |
|------|--------|------|
| 测试覆盖率 | 高 | 部分模块（如 model）测试依赖 tch，CI 可能跳过 |
| 文档注释 | 中 | 部分内部函数缺少文档 |
| 错误上下文 | 中 | 部分错误消息可添加更多上下文 |
| 魔法数字 | 低 | 如 `48x48` 伪图像尺寸应常量化 |

---

## 附录：关键常量速查

| 常量 | 值 | 位置 |
|------|-----|------|
| `N_PROOF_STEPS` | 50 | `proof.rs` |
| `PROOF_SEED` | 42 | `proof.rs` |
| `MODEL_SEED` | 0 | `proof.rs` |
| `PROOF_BATCH_SIZE` | 4 | `proof.rs` |
| `PROOF_DATASET_SIZE` | 200 | `proof.rs` |
| `COCO_KP_SIGMAS` | [0.026, 0.025, ...] | `metrics.rs` |
| `TORSO_INDICES` | [5, 6, 11, 12] | `metrics.rs` |
| `DEFAULT_MAX_BUFFER` | 10_000 | `rapid_adapt.rs` |
| `GEOMETRY_DIM` | 64 | `geometry.rs` |
| `NUM_COORDS` | 3 | `geometry.rs` |
