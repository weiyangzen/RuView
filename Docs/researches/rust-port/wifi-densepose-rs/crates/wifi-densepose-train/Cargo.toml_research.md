# wifi-densepose-train Cargo.toml 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/Cargo.toml`  
**研究范围**: 代码、脚本、配置、测试及实现上下文  
**执行器**: kimi (k2p5)  
**日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与用途

`wifi-densepose-train` 是 WiFi-DensePose 项目的**训练管道 crate**，负责：

- **模型训练**: 基于 PyTorch (tch-rs) 的端到端训练循环
- **数据加载**: 支持 MM-Fi 数据集和合成数据集
- **评估指标**: PCK@0.2、OKS、MOTA 等多维度评估
- **跨域泛化**: MERIDIAN 架构支持 (ADR-027) 的域适应训练
- **确定性验证**: 通过 SHA-256 哈希验证训练可复现性

### 1.2 架构层级

```
wifi-densepose-rs workspace
├── wifi-densepose-signal    # 信号处理 (被依赖)
├── wifi-densepose-nn        # 神经网络核心 (被依赖)
└── wifi-densepose-train     # 本 crate (训练管道)
    ├── src/bin/train.rs          # 训练入口
    ├── src/bin/verify_training.rs # 确定性验证
    └── src/lib.rs                # 库导出
```

### 1.3 编译特性 (Features)

| Feature | 说明 | 依赖 |
|---------|------|------|
| `default` | 空特性，仅提供数据集/配置 API | - |
| `tch-backend` | 启用 PyTorch 训练功能 | `tch` |
| `cuda` | GPU 训练支持 | `tch-backend` |

**关键设计**: 无 `tch-backend` 时仍可编译，提供数据预处理功能（dry-run 模式）。

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| `config` | `src/config.rs` | 训练配置管理 (JSON 序列化/验证) |
| `dataset` | `src/dataset.rs` | 数据集抽象 (MM-Fi + 合成数据) |
| `trainer` | `src/trainer.rs` | 训练循环 (AdamW, LR 调度, Early Stopping) |
| `model` | `src/model.rs` | WiFi-DensePose 模型定义 (tch-rs) |
| `losses` | `src/losses.rs` | 组合损失函数 (Keypoint + DensePose + Transfer) |
| `metrics` | `src/metrics.rs` | PCK/OKS 评估 + 匈牙利算法匹配 |
| `proof` | `src/proof.rs` | 确定性训练验证 (SHA-256 哈希) |
| `subcarrier` | `src/subcarrier.rs` | 子载波插值 (114→56) |
| `domain` | `src/domain.rs` | 域对抗训练 (GRL + 域分类器) |
| `geometry` | `src/geometry.rs` | MERIDIAN 几何编码器 (FiLM) |
| `rapid_adapt` | `src/rapid_adapt.rs` | 少样本快速适应 (LoRA) |
| `virtual_aug` | `src/virtual_aug.rs` | 虚拟域增强 |
| `eval` | `src/eval.rs` | 跨域评估 (MPJPE, Domain Gap) |
| `ruview_metrics` | `src/ruview_metrics.rs` | RuView 三级验收指标 |

### 2.2 二进制程序

| 程序 | 文件 | 用途 |
|------|------|------|
| `train` | `src/bin/train.rs` | 主训练入口，支持 `--dry-run` 和 `--cuda` |
| `verify-training` | `src/bin/verify_training.rs` | 确定性验证/信任终止开关 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 训练流程 (`trainer.rs`)

```rust
// 伪代码流程
Trainer::new(config)
  ├── 初始化模型 (WiFiDensePoseModel)
  ├── 配置设备 (CPU/CUDA)
  └── 设置随机种子

Trainer::train(train_ds, val_ds)
  ├── 构建 AdamW 优化器
  ├── 创建 DataLoader (支持确定性 shuffle)
  ├── 对每个 epoch:
  │   ├── LR 调度 (warmup + multi-step decay)
  │   ├── 训练批次循环
  │   │   ├── forward_train()
  │   │   ├── 计算损失 (keypoint + optional densepose)
  │   │   ├── backward()
  │   │   └── clip_grad_norm()
  │   ├── 验证 (evaluate)
  │   ├── 保存最佳 checkpoint
  │   └── Early stopping 检查
  └── 返回 TrainResult
```

**关键实现细节**:
- **确定性 shuffle**: 使用 LCG (Linear Congruential Generator) 算法，`seed = config.seed ^ epoch`
- **梯度裁剪**: `grad_clip_norm = 1.0`
- **LR 调度**: Warmup (5 epochs) + Multi-step decay (milestones: [30, 45])

#### 3.1.2 模型架构 (`model.rs`)

```
Input: [B, T*n_tx*n_rx, n_sub] (amplitude + phase)
  │
  ├── Phase Sanitization (差分去漂移)
  │
  ├── ModalityTranslator (FC + Conv)
  │   ├── attn_mincut (ruvector-attn-mincut)
  │   ├── Amplitude/Phase 分支 (FC 512→256)
  │   └── 融合 → [B, 3, 48, 48] 伪图像
  │
  ├── Backbone (ResNet18-like)
  │   ├── Stem: Conv(3→64, k=3)
  │   ├── Layer1-3: BasicBlock × 2
  │   └── Output: [B, 256, 12, 12]
  │
  ├── KeypointHead → [B, 17, H, W] heatmaps
  └── DensePoseHead → [B, 25, H, W] parts + [B, 48, H, W] UV
```

#### 3.1.3 确定性验证流程 (`proof.rs`)

```rust
// 固定参数
const N_PROOF_STEPS: usize = 50;
const PROOF_SEED: u64 = 42;
const MODEL_SEED: i64 = 0;
const PROOF_BATCH_SIZE: usize = 4;

run_proof(proof_dir)
  ├── 加载/生成 expected_proof.sha256
  ├── 构建 SyntheticCsiDataset (确定性)
  ├── 运行 50 步训练
  ├── 验证 loss_decreased
  ├── 计算模型权重 SHA-256
  └── 对比哈希值
```

### 3.2 关键数据结构

#### 3.2.1 TrainingConfig (`config.rs`)

```rust
pub struct TrainingConfig {
    // 数据/信号
    pub num_subcarriers: usize,      // 56 (目标)
    pub native_subcarriers: usize,   // 114 (原始)
    pub num_antennas_tx: usize,      // 3
    pub num_antennas_rx: usize,      // 3
    pub window_frames: usize,        // 100
    pub heatmap_size: usize,         // 56
    
    // 模型
    pub num_keypoints: usize,        // 17 (COCO)
    pub num_body_parts: usize,       // 24 (DensePose)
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
    
    // 设备
    pub use_gpu: bool,
    pub gpu_device_id: i64,
    pub num_workers: usize,          // 4
    
    // 可复现性
    pub seed: u64,                   // 42
}
```

#### 3.2.2 CsiSample (`dataset.rs`)

```rust
pub struct CsiSample {
    pub amplitude: Array4<f32>,           // [T, n_tx, n_rx, n_sub]
    pub phase: Array4<f32>,               // [T, n_tx, n_rx, n_sub]
    pub keypoints: Array2<f32>,           // [17, 2] (x, y) in [0, 1]
    pub keypoint_visibility: Array1<f32>, // [17] (0=不可见, 1=标记不可见, 2=可见)
    pub subject_id: u32,
    pub action_id: u32,
    pub frame_id: u64,
}
```

#### 3.2.3 WiFiLossComponents (`losses.rs`)

```rust
pub struct WiFiLossComponents {
    pub total: f32,                    // 加权总损失
    pub keypoint: f32,                 // MSE 损失
    pub densepose: Option<f32>,        // Part + UV 损失
    pub transfer: Option<f32>,         // 知识蒸馏损失
    pub details: HashMap<String, f32>, // 细粒度分解
}
```

### 3.3 关键算法

#### 3.3.1 子载波插值 (`subcarrier.rs`)

**线性插值** (114 → 56):
```rust
pub fn interpolate_subcarriers(arr: &Array4<f32>, target_sc: usize) -> Array4<f32> {
    // 预计算插值权重: Vec<(i0, i1, frac)>
    // 对每个输出位置 k，计算源位置 pos = k * (src_sc-1) / (target_sc-1)
    // 双线性插值: out[k] = src[i0] * (1-frac) + src[i1] * frac
}
```

**稀疏正则化插值** (使用 ruvector-solver):
```rust
pub fn interpolate_subcarriers_sparse(arr: &Array4<f32>, target_sc: usize) -> Array4<f32> {
    // 构建高斯基矩阵 A: [src_sc, target_sc]
    // 求解 (A^T A + λI) x = A^T b
    // 使用 NeumannSolver (O(√n) 迭代)
}
```

#### 3.3.2 匈牙利算法 (`metrics.rs`)

```rust
pub fn hungarian_assignment(cost_matrix: &[Vec<f32>]) -> Vec<(usize, usize)> {
    // O(n³) 势能算法
    // 1. 填充非方阵到方阵 (inf 填充)
    // 2. Dijkstra 风格势能更新
    // 3. 增广路径追踪
    // 4. 返回 (pred_idx, gt_idx) 匹配对
}
```

#### 3.3.3 动态 Min-Cut 匹配 (`metrics.rs`)

```rust
pub struct DynamicPersonMatcher {
    inner: DynamicMinCut,  // ruvector-mincut
    n_pred: usize,
    n_gt: usize,
}

// 图结构: S → pred → gt → T
// 容量: LARGE_CAP - oks_cost (高 OKS = 低代价 = 高容量)
// 更新复杂度: O(n^{1.5} log n) 均摊
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心源文件

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `src/lib.rs` | 91 | 模块导出、特性门控、版本常量 |
| `src/config.rs` | 507 | TrainingConfig 定义、验证、JSON 序列化 |
| `src/dataset.rs` | 1000+ | CsiDataset trait、MmFiDataset、SyntheticCsiDataset |
| `src/trainer.rs` | 776 | 训练循环、评估、checkpoint 管理 |
| `src/model.rs` | 1000+ | WiFiDensePoseModel、ModalityTranslator、Backbone |
| `src/losses.rs` | 1000+ | WiFiDensePoseLoss、高斯热图生成 |
| `src/metrics.rs` | 1000+ | PCK/OKS、匈牙利算法、DynamicPersonMatcher |
| `src/proof.rs` | 461 | 确定性验证、SHA-256 哈希 |
| `src/subcarrier.rs` | 414 | 子载波插值、方差选择 |
| `src/error.rs` | 357 | 错误类型定义 (thiserror) |

### 4.2 二进制入口

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/bin/train.rs` | 294 | CLI 参数解析、训练启动 |
| `src/bin/verify_training.rs` | 269 | 验证流程、报告生成 |

### 4.3 测试文件

| 文件 | 行数 | 覆盖模块 |
|------|------|----------|
| `tests/test_config.rs` | 457 | config 验证、JSON 往返 |
| `tests/test_dataset.rs` | 460 | dataset 确定性、DataLoader |
| `tests/test_losses.rs` | 451 | losses (tch-backend 特性门控) |
| `tests/test_metrics.rs` | 413 | PCK/OKS 计算、匈牙利算法 |
| `tests/test_proof.rs` | 225 | proof 模块 (tch-backend 特性门控) |
| `tests/test_subcarrier.rs` | 389 | 插值算法、确定性验证 |

### 4.4 基准测试

| 文件 | 行数 | 基准内容 |
|------|------|----------|
| `benches/training_bench.rs` | 229 | 子载波插值、合成数据集迭代、PCK 计算 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖 (Workspace)

```toml
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }
```

### 5.2 核心外部依赖

| Crate | 用途 | 版本/来源 |
|-------|------|-----------|
| `tch` | PyTorch Rust 绑定 | workspace |
| `ndarray` | N 维数组操作 | workspace |
| `serde`/`serde_json` | 配置序列化 | workspace |
| `thiserror`/`anyhow` | 错误处理 | workspace |
| `petgraph` | 图算法 (匈牙利算法) | workspace |
| `ruvector-mincut` | 子多项式 min-cut | workspace |
| `ruvector-attn-mincut` | 注意力 min-cut | workspace |
| `ruvector-temporal-tensor` | 时序张量压缩 | workspace |
| `ruvector-solver` | 稀疏求解器 | workspace |
| `ruvector-attention` | 注意力机制 | workspace |
| `ndarray-npy` | NumPy 文件读写 | workspace |
| `memmap2` | 内存映射文件 | 0.9 |
| `sha2` | SHA-256 哈希 | workspace |
| `clap` | CLI 参数解析 | workspace |
| `tokio` | 异步运行时 | workspace (rt, fs) |
| `tracing` | 结构化日志 | workspace |
| `indicatif` | 进度条 | workspace |

### 5.3 数据集交互

**MM-Fi 数据集目录结构**:
```
data/mm-fi/
├── S01/                    # Subject 01
│   ├── A01/                # Action 01
│   │   ├── wifi_csi.npy           # [T, n_tx, n_rx, n_sc]
│   │   ├── wifi_csi_phase.npy     # [T, n_tx, n_rx, n_sc]
│   │   └── gt_keypoints.npy       # [T, 17, 3] (x, y, vis)
│   └── A02/
└── S02/
```

### 5.4 检查点格式

- **格式**: PyTorch safetensors / .pt
- **命名**: `best_epoch{epoch:04}_pck{pck:.4}.pt`
- **内容**: 完整 VarStore (模型权重 + 优化器状态)

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| `tch` 依赖 | 高 | PyTorch 动态库依赖，跨平台部署复杂 |
| CUDA 版本兼容性 | 中 | 需要与系统 CUDA 版本匹配 |
| 内存使用 | 中 | 大 batch size 时 CSI 数据内存占用高 |
| 确定性保证 | 中 | 依赖 tch::manual_seed，PyTorch 内部可能有非确定性操作 |
| MM-Fi 数据格式 | 低 | 硬编码 NPY 格式，不支持其他数据集 |

### 6.2 边界条件

| 边界 | 当前处理 | 位置 |
|------|----------|------|
| 空数据集 | 返回 `TrainError::EmptyDataset` | `trainer.rs:116-121` |
| 全不可见关键点 | PCK = 1.0 (无错误证据) | `metrics.rs:214-218` |
| 单一样本 | 跳过 batch norm 统计 | `model.rs` (tch 内部处理) |
| 子载波数不匹配 | 自动插值 114→56 | `dataset.rs:470-480` |
| 相位文件缺失 | 使用零填充 | `dataset.rs:460-467` |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **数据加载并行化**
   - 当前: 单线程 DataLoader
   - 建议: 实现 `rayon` 并行数据加载

2. **内存优化**
   - 当前: 全量加载 NPY 到内存
   - 建议: 使用 `memmap2` 内存映射大文件

3. **稀疏插值缓存**
   - 当前: 每次重建正规矩阵
   - 建议: 缓存 `CsrMatrix` 避免重复构建

#### 6.3.2 功能扩展

1. **多数据集支持**
   - 当前: 仅支持 MM-Fi 格式
   - 建议: 添加通用 HDF5/TFRecord 加载器

2. **混合精度训练**
   - 当前: 全 f32 计算
   - 建议: 集成 `tch` AMP (Automatic Mixed Precision)

3. **分布式训练**
   - 当前: 单卡训练
   - 建议: 添加 DDP (Distributed Data Parallel) 支持

#### 6.3.3 可维护性

1. **配置系统增强**
   - 当前: JSON 静态配置
   - 建议: 支持 YAML + 环境变量覆盖

2. **指标可视化**
   - 当前: CSV 日志
   - 建议: 集成 TensorBoard / Weights & Biases

3. **模型导出**
   - 当前: 仅保存 PyTorch 格式
   - 建议: 支持 ONNX 导出用于部署

#### 6.3.4 鲁棒性

1. **数据验证**
   - 当前: 基础形状检查
   - 建议: 添加数值范围验证 (NaN/Inf 检测)

2. **恢复训练**
   - 当前: 仅保存最佳模型
   - 建议: 支持从任意 checkpoint 恢复训练状态

3. **超参搜索**
   - 当前: 手动配置
   - 建议: 集成 Optuna 超参优化

---

## 7. 附录

### 7.1 默认配置速查

```rust
TrainingConfig::default() = {
    num_subcarriers: 56,
    native_subcarriers: 114,
    num_antennas_tx: 3,
    num_antennas_rx: 3,
    window_frames: 100,
    heatmap_size: 56,
    num_keypoints: 17,
    num_body_parts: 24,
    backbone_channels: 256,
    batch_size: 8,
    learning_rate: 1e-3,
    weight_decay: 1e-4,
    num_epochs: 50,
    warmup_epochs: 5,
    lr_milestones: vec![30, 45],
    lr_gamma: 0.1,
    grad_clip_norm: 1.0,
    lambda_kp: 0.3,
    lambda_dp: 0.6,
    lambda_tr: 0.1,
    val_every_epochs: 1,
    early_stopping_patience: 10,
    save_top_k: 3,
    use_gpu: false,
    gpu_device_id: 0,
    num_workers: 4,
    seed: 42,
}
```

### 7.2 命令行使用示例

```bash
# 完整训练 (需要 tch-backend)
cargo run --features tch-backend --bin train -- --cuda --data-dir /data/mm-fi

# 干运行 (验证管道)
cargo run --features tch-backend --bin train -- --dry-run --dry-run-samples 128

# 确定性验证
cargo run --features tch-backend --bin verify-training -- --generate-hash
cargo run --features tch-backend --bin verify-training

# 运行测试
cargo test -p wifi-densepose-train --features tch-backend

# 运行基准
cargo bench -p wifi-densepose-train
```

### 7.3 相关 ADR

- **ADR-027**: MERIDIAN 架构 (域适应、几何编码)
- **ADR-031**: RuView 三级验收指标
