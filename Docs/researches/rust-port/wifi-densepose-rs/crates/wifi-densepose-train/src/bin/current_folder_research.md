# WiFi-DensePose Training Binary (`src/bin`) 研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/bin/`  
**研究对象**: `train.rs`, `verify_training.rs` 及其完整依赖上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`src/bin/` 目录包含两个可执行二进制文件入口，是 WiFi-DensePose 训练系统的**用户交互层**：

| 文件 | 二进制名 | 职责 |
|------|---------|------|
| `train.rs` | `train` | 完整的 WiFi-DensePose 训练流水线入口，支持真实 MM-Fi 数据集和合成数据训练 |
| `verify_training.rs` | `verify-training` | 训练可信性验证/信任终止开关 (Trust Kill Switch)，通过确定性证明验证训练管道完整性 |

### 1.2 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户交互层 (src/bin/)                      │
│  ┌──────────────┐  ┌─────────────────────────────────────────┐  │
│  │   train      │  │         verify-training                 │  │
│  │  (训练入口)   │  │    (确定性证明/信任终止开关)              │  │
│  └──────┬───────┘  └──────────────────┬──────────────────────┘  │
└─────────┼─────────────────────────────┼─────────────────────────┘
          │                             │
          ▼                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      库接口层 (lib.rs)                            │
│  ┌──────────┬──────────┬──────────┬──────────┬────────────────┐ │
│  │  config  │  dataset │  trainer │   proof  │  subcarrier    │ │
│  └──────────┴──────────┴──────────┴──────────┴────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

**`train` 二进制**:
- 提供 CLI 接口接收用户配置（配置文件路径、数据目录、GPU 启用等）
- 初始化结构化日志 (`tracing`)
- 加载/构建训练配置 (`TrainingConfig`)
- 构建数据集（真实 MM-Fi 或合成数据）
- 调用 `Trainer` 执行完整训练循环
- 处理训练结果输出和错误退出码

**`verify-training` 二进制**:
- 执行**确定性训练证明** (Deterministic Training Proof)
- 验证训练管道是否产生预期的模型权重哈希
- 作为**信任终止开关**：任何代码/库变更都会导致哈希不匹配，从而触发失败
- 支持生成预期哈希或验证现有哈希

---

## 2. 功能点目的

### 2.1 train.rs 功能详解

#### 2.1.1 CLI 参数设计 (`Args` 结构体)

```rust
#[derive(Parser, Debug)]
#[command(name = "train", version, about = "Train WiFi-DensePose on the MM-Fi dataset")]
struct Args {
    config: Option<PathBuf>,           // JSON 配置文件路径
    data_dir: Option<PathBuf>,         // MM-Fi 数据根目录
    checkpoint_dir: Option<PathBuf>,   // 检查点输出目录覆盖
    cuda: bool,                        // 启用 CUDA 训练
    dry_run: bool,                     // 使用合成数据运行冒烟测试
    dry_run_samples: usize,            // 合成样本数量 (默认 64)
    log_level: String,                 // 日志级别 (trace/debug/info/warn/error)
}
```

#### 2.1.2 执行流程

```
main()
  ├── 解析 CLI 参数 (clap)
  ├── 初始化 tracing 日志
  ├── 构建 TrainingConfig
  │     ├── 从 JSON 文件加载 (如果提供 --config)
  │     └── 或使用默认值
  ├── 应用 CLI 覆盖 (checkpoint_dir, cuda)
  ├── 验证配置 (config.validate())
  ├── 构建数据集
  │     ├── dry_run=true:  SyntheticCsiDataset
  │     └── dry_run=false: MmFiDataset (从磁盘扫描)
  └── 调用 run_training()
        ├── 有 tch-backend: 执行真实训练
        └── 无 tch-backend: 仅验证管道 (pipeline verification)
```

#### 2.1.3 条件编译策略

```rust
#[cfg(feature = "tch-backend")]
fn run_training(config: TrainingConfig, train_ds: &dyn CsiDataset, val_ds: &dyn CsiDataset) {
    use wifi_densepose_train::trainer::Trainer;
    let mut trainer = Trainer::new(config);
    trainer.train(train_ds, val_ds);  // 真实训练
}

#[cfg(not(feature = "tch-backend"))]
fn run_training(...) {
    // 仅验证配置和数据集基础设施
    info!("Pipeline verification complete: {} train / {} val samples loaded.", ...);
}
```

### 2.2 verify_training.rs 功能详解

#### 2.2.1 核心目的：信任终止开关 (Trust Kill Switch)

该二进制实现了**可证伪的训练声明**机制：

> "如果训练是确定性的且损失从固定种子下降，那么'它是模拟的'这一声明就变成了一个可以通过 SHA-256 证据证伪的声明。"

#### 2.2.2 证明协议 (Proof Protocol)

```
┌─────────────────────────────────────────────────────────────┐
│                     确定性训练证明协议                         │
├─────────────────────────────────────────────────────────────┤
│ 1. 创建 SyntheticCsiDataset，固定种子 PROOF_SEED = 42        │
│ 2. 初始化模型，tch::manual_seed(MODEL_SEED = 0)              │
│ 3. 运行 N_PROOF_STEPS = 50 次前向+反向传播                   │
│ 4. 验证损失从初始值下降                                       │
│ 5. 计算所有模型权重张量的 SHA-256 哈希                        │
│ 6. 与 expected_proof.sha256 中的预期哈希比较                  │
└─────────────────────────────────────────────────────────────┘
```

#### 2.2.3 退出码语义

| 退出码 | 含义 | 场景 |
|-------|------|------|
| 0 | PASS | 哈希匹配且损失下降 |
| 1 | FAIL | 哈希不匹配或损失未下降 |
| 2 | SKIP | 未找到预期哈希文件，需先运行 `--generate-hash` |

#### 2.2.4 CLI 参数

```rust
struct Args {
    generate_hash: bool,    // 生成/重新生成预期哈希
    proof_dir: PathBuf,     // 预期哈希文件所在目录
    verbose: bool,          // 打印完整损失轨迹
    log_level: String,      // 日志级别
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 训练流程 (train.rs → trainer.rs)

```rust
// trainer.rs: Trainer::train() 核心循环
pub fn train(&mut self, train_dataset: &dyn CsiDataset, val_dataset: &dyn CsiDataset) 
    -> Result<TrainResult, TrainError> 
{
    // 1. 准备输出目录
    std::fs::create_dir_all(&self.config.checkpoint_dir)?;
    std::fs::create_dir_all(&self.config.log_dir)?;
    
    // 2. 构建优化器 (AdamW)
    let mut opt = nn::AdamW::default()
        .wd(self.config.weight_decay)
        .build(self.model.var_store_mut(), self.config.learning_rate)?;
    
    // 3. 初始化损失函数
    let loss_fn = WiFiDensePoseLoss::new(LossWeights { ... });
    
    // 4. 创建 CSV 日志文件
    let csv_path = self.config.log_dir.join("training_log.csv");
    
    // 5. 训练循环
    for epoch in 1..=self.config.num_epochs {
        // LR 调度 (多步衰减 + warmup)
        if self.config.lr_milestones.contains(&epoch) { ... }
        if epoch <= self.config.warmup_epochs { ... }
        
        // 构建批次 (确定性洗牌)
        let batches = make_batches(train_dataset, self.config.batch_size, true, shuffle_seed, self.device);
        
        // 训练批次
        for (amp_batch, phase_batch, kp_batch, vis_batch) in &batches {
            let output = self.model.forward_train(amp_batch, phase_batch);
            let target_hm = kp_to_heatmap_tensor(kp_batch, vis_batch, ...);
            let (total_tensor, loss_out) = loss_fn.forward(...);
            
            opt.zero_grad();
            total_tensor.backward();
            opt.clip_grad_norm(self.config.grad_clip_norm);
            opt.step();
        }
        
        // 验证
        if epoch % self.config.val_every_epochs == 0 {
            let metrics = self.evaluate(val_dataset)?;
            // 保存最佳检查点
            if val_pck > best_pck + min_delta { ... }
        }
        
        // 早停检查
        if patience_counter >= patience { break; }
    }
}
```

#### 3.1.2 确定性批次构建 (make_batches)

```rust
pub fn make_batches(
    dataset: &dyn CsiDataset,
    batch_size: usize,
    shuffle: bool,
    seed: u64,
    device: Device,
) -> Vec<(Tensor, Tensor, Tensor, Tensor)> 
{
    // 1. 构建索引排列
    let mut indices: Vec<usize> = (0..n).collect();
    if shuffle {
        lcg_shuffle(&mut indices, seed);  // 确定性 LCG 洗牌
    }
    
    // 2. 分区为批次
    while cursor < indices.len() {
        let batch_indices = &indices[cursor..end];
        let samples: Vec<CsiSample> = batch_indices.iter()
            .filter_map(|&idx| dataset.get(idx).ok())
            .collect();
        
        // 3. 整理为张量
        batches.push(collate(&samples, device));
    }
    batches
}

// Knuth's MMIX LCG 参数
fn lcg_shuffle(indices: &mut [usize], seed: u64) {
    let mul: u64 = 6364136223846793005;
    let inc: u64 = 1442695040888963407;
    // Fisher-Yates 洗牌
}
```

#### 3.1.3 证明运行流程 (proof.rs)

```rust
pub fn run_proof(proof_dir: &Path) -> Result<ProofResult, Box<dyn std::error::Error>> {
    // 固定种子确保确定性
    tch::manual_seed(MODEL_SEED);  // MODEL_SEED = 0
    
    let cfg = proof_config();  // 最小化配置用于快速证明
    let model = WiFiDensePoseModel::new(&cfg, Device::Cpu);
    
    let mut opt = nn::AdamW::default()
        .wd(cfg.weight_decay)
        .build(model.var_store(), cfg.learning_rate)?;
    
    let dataset = build_proof_dataset(&cfg);  // PROOF_SEED = 42
    let all_batches = make_batches(&dataset, PROOF_BATCH_SIZE, false, PROOF_SEED, device);
    
    // 运行 N_PROOF_STEPS 次梯度步
    for step in 0..N_PROOF_STEPS {
        let (amp, ph, kp, vis) = &all_batches[step % n_batches];
        let output = model.forward_train(amp, ph);
        // ... 前向、损失计算、反向、优化器步进
        loss_trajectory.push(loss_out.total as f64);
    }
    
    // 计算模型权重哈希
    let model_hash = hash_model_weights(&model);
    
    // 加载预期哈希并比较
    let expected_hash = load_expected_hash(proof_dir)?;
    let hash_matches = expected_hash.as_ref().map(|e| e == &model_hash);
    
    Ok(ProofResult { ... })
}
```

#### 3.1.4 模型权重哈希计算

```rust
pub fn hash_model_weights(model: &WiFiDensePoseModel) -> String {
    let vs = model.var_store();
    let mut hasher = Sha256::new();
    
    // 按名称排序确保确定性顺序
    let vars = vs.variables();
    let mut named: Vec<(String, Tensor)> = vars.into_iter().collect();
    named.sort_by(|a, b| a.0.cmp(&b.0));
    
    for (name, tensor) in &named {
        // 名称作为长度前缀字节串写入
        let name_bytes = name.as_bytes();
        hasher.update((name_bytes.len() as u32).to_le_bytes());
        hasher.update(name_bytes);
        
        // 张量值序列化为小端 f32
        let flat: Tensor = tensor.flatten(0, -1).to_kind(Kind::Float).to_device(Device::Cpu);
        let values: Vec<f32> = Vec::<f32>::from(&flat);
        // ... 写入字节
    }
    
    format!("{:x}", hasher.finalize())
}
```

### 3.2 关键数据结构

#### 3.2.1 TrainingConfig (config.rs)

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TrainingConfig {
    // 数据/信号参数
    pub num_subcarriers: usize,      // 目标子载波数 (默认 56)
    pub native_subcarriers: usize,   // 原始子载波数 (MM-Fi 为 114)
    pub num_antennas_tx: usize,      // 发射天线数 (默认 3)
    pub num_antennas_rx: usize,      // 接收天线数 (默认 3)
    pub window_frames: usize,        // 时间窗口帧数 (默认 100)
    pub heatmap_size: usize,         // 热图尺寸 (默认 56)
    
    // 模型参数
    pub num_keypoints: usize,        // COCO 关键点数 (默认 17)
    pub num_body_parts: usize,       // DensePose 身体部位数 (默认 24)
    pub backbone_channels: usize,    // 骨干网络通道数 (默认 256)
    
    // 优化参数
    pub batch_size: usize,           // 批次大小 (默认 8)
    pub learning_rate: f64,          // 初始学习率 (默认 1e-3)
    pub weight_decay: f64,           // L2 权重衰减 (默认 1e-4)
    pub num_epochs: usize,           // 总 epoch 数 (默认 50)
    pub warmup_epochs: usize,        // warmup epoch 数 (默认 5)
    pub lr_milestones: Vec<usize>,   // LR 衰减里程碑 (默认 [30, 45])
    pub lr_gamma: f64,               // LR 衰减因子 (默认 0.1)
    pub grad_clip_norm: f64,         // 梯度裁剪范数 (默认 1.0)
    
    // 损失权重
    pub lambda_kp: f64,              // 关键点损失权重 (默认 0.3)
    pub lambda_dp: f64,              // DensePose 损失权重 (默认 0.6)
    pub lambda_tr: f64,              // 迁移损失权重 (默认 0.1)
    
    // 验证与检查点
    pub val_every_epochs: usize,     // 验证频率 (默认 1)
    pub early_stopping_patience: usize, // 早停耐心值 (默认 10)
    pub checkpoint_dir: PathBuf,     // 检查点目录
    pub log_dir: PathBuf,            // 日志目录
    pub save_top_k: usize,           // 保存最佳 k 个检查点 (默认 3)
    
    // 设备
    pub use_gpu: bool,               // 使用 GPU (默认 false)
    pub gpu_device_id: i64,          // GPU 设备 ID (默认 0)
    pub num_workers: usize,          // 数据加载线程数 (默认 4)
    
    // 可复现性
    pub seed: u64,                   // 全局随机种子 (默认 42)
}
```

#### 3.2.2 CsiSample (dataset.rs)

```rust
#[derive(Debug, Clone)]
pub struct CsiSample {
    pub amplitude: Array4<f32>,              // [window_frames, n_tx, n_rx, n_subcarriers]
    pub phase: Array4<f32>,                  // [window_frames, n_tx, n_rx, n_subcarriers]
    pub keypoints: Array2<f32>,              // [17, 2] - (x, y) 归一化到 [0, 1]
    pub keypoint_visibility: Array1<f32>,    // [17] - COCO 可见性约定
    pub subject_id: u32,                     // 受试者 ID (如 S01 -> 1)
    pub action_id: u32,                      // 动作 ID (如 A01 -> 1)
    pub frame_id: u64,                       // 原始录制中的帧索引
}
```

#### 3.2.3 TrainResult (trainer.rs)

```rust
#[derive(Debug, Clone)]
pub struct TrainResult {
    pub best_pck: f32,                    // 最佳验证 PCK@0.2
    pub best_epoch: usize,                // 最佳 epoch (1-indexed)
    pub final_train_loss: f64,            // 最后 epoch 的训练损失
    pub training_history: Vec<EpochLog>,  // 每 epoch 日志
    pub checkpoint_path: Option<PathBuf>, // 最佳检查点路径
}

#[derive(Debug, Clone)]
pub struct EpochLog {
    pub epoch: usize,           // epoch 编号 (1-indexed)
    pub train_loss: f64,        // 平均训练损失
    pub train_kp_loss: f64,     // 关键点损失
    pub val_pck: f32,           // 验证 PCK@0.2
    pub val_oks: f32,           // 验证 OKS
    pub lr: f64,                // 学习率
    pub duration_secs: f64,     // epoch 耗时
}
```

#### 3.2.4 ProofResult (proof.rs)

```rust
#[derive(Debug, Clone)]
pub struct ProofResult {
    pub initial_loss: f64,           // 第 0 步损失
    pub final_loss: f64,             // 最后一步损失
    pub loss_decreased: bool,        // 损失是否下降
    pub loss_trajectory: Vec<f64>,   // 每步损失轨迹
    pub model_hash: String,          // SHA-256 模型权重哈希
    pub expected_hash: Option<String>, // 预期哈希 (如果存在)
    pub hash_matches: Option<bool>,  // 哈希是否匹配
    pub steps_completed: usize,      // 完成的步数
}
```

### 3.3 协议与命令

#### 3.3.1 训练命令

```bash
# 使用默认配置完整训练 (需要 tch-backend 特性)
cargo run --features tch-backend --bin train

# 自定义配置和数据目录
cargo run --features tch-backend --bin train -- \
    --config config.json --data-dir /data/mm-fi

# GPU 训练
cargo run --features tch-backend --bin train -- --cuda

# 冒烟测试 (合成数据，无需真实数据集)
cargo run --features tch-backend --bin train -- --dry-run --dry-run-samples 128

# 指定日志级别
cargo run --features tch-backend --bin train -- --log-level debug
```

#### 3.3.2 验证命令

```bash
# 生成预期哈希 (首次运行或代码变更后)
cargo run --bin verify-training -- --generate-hash --proof-dir ./proof

# 验证训练 (比较当前哈希与预期哈希)
cargo run --bin verify-training -- --proof-dir ./proof

# 详细输出 (显示完整损失轨迹)
cargo run --bin verify-training -- --verbose
```

#### 3.3.3 Cargo.toml 二进制配置

```toml
[[bin]]
name = "train"
path = "src/bin/train.rs"

[[bin]]
name = "verify-training"
path = "src/bin/verify_training.rs"
required-features = ["tch-backend"]  # 需要 tch-backend 特性
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
src/bin/train.rs
  ├── 依赖库: wifi_densepose_train::*
  │     ├── config::TrainingConfig          [src/config.rs]
  │     ├── dataset::{CsiDataset, MmFiDataset, SyntheticCsiDataset}  [src/dataset.rs]
  │     └── trainer::Trainer (tch-backend)  [src/trainer.rs]
  ├── 外部依赖
  │     ├── clap::Parser                    (CLI 解析)
  │     ├── tracing/tracing-subscriber      (结构化日志)
  │     └── std::path::PathBuf
  └── 条件编译
        ├── #[cfg(feature = "tch-backend")]  → 真实训练
        └── #[cfg(not(feature = "tch-backend"))] → 管道验证

src/bin/verify_training.rs
  ├── 依赖库: wifi_densepose_train::proof   [src/proof.rs]
  │     ├── run_proof()
  │     ├── generate_expected_hash()
  │     ├── N_PROOF_STEPS (=50)
  │     ├── MODEL_SEED (=0)
  │     └── PROOF_SEED (=42)
  └── 外部依赖
        ├── clap::Parser
        ├── tracing/tracing-subscriber
        └── sha2::{Digest, Sha256}
```

### 4.2 关键文件路径汇总

| 路径 | 类型 | 说明 |
|------|------|------|
| `src/bin/train.rs` | 源码 | 训练入口二进制 |
| `src/bin/verify_training.rs` | 源码 | 验证/证明二进制 |
| `src/lib.rs` | 源码 | 库接口定义，模块导出 |
| `src/config.rs` | 源码 | TrainingConfig 定义与验证 |
| `src/trainer.rs` | 源码 | Trainer 结构体与训练循环 |
| `src/proof.rs` | 源码 | 确定性证明实现 |
| `src/dataset.rs` | 源码 | CsiDataset trait, MmFiDataset, SyntheticCsiDataset |
| `src/model.rs` | 源码 | WiFiDensePoseModel (tch-rs) |
| `src/losses.rs` | 源码 | WiFiDensePoseLoss 损失函数 |
| `src/metrics.rs` | 源码 | PCK, OKS 评估指标 |
| `src/subcarrier.rs` | 源码 | 子载波插值与选择 |
| `src/error.rs` | 源码 | 错误类型定义 |
| `Cargo.toml` | 配置 | crate 配置，二进制定义，依赖 |
| `benches/training_bench.rs` | 基准测试 | Criterion 性能基准 |
| `tests/test_proof.rs` | 集成测试 | proof 模块测试 |

### 4.3 关键常量

```rust
// proof.rs - 确定性证明参数
pub const N_PROOF_STEPS: usize = 50;       // 证明步数
pub const PROOF_SEED: u64 = 42;            // 数据集种子
pub const MODEL_SEED: i64 = 0;             // 模型初始化种子
pub const PROOF_BATCH_SIZE: usize = 4;     // 证明批次大小
pub const PROOF_DATASET_SIZE: usize = 200; // 证明数据集大小

// proof.rs - 文件
const EXPECTED_HASH_FILE: &str = "expected_proof.sha256";

// 默认配置 (config.rs)
const DEFAULT_NUM_SUBCARRIERS: usize = 56;
const DEFAULT_NATIVE_SUBCARRIERS: usize = 114;
const DEFAULT_WINDOW_FRAMES: usize = 100;
const DEFAULT_BATCH_SIZE: usize = 8;
const DEFAULT_LEARNING_RATE: f64 = 1e-3;
const DEFAULT_NUM_EPOCHS: usize = 50;
```

---

## 5. 依赖与外部交互

### 5.1 内部 Crate 依赖

```toml
[dependencies]
# 内部 crates
wifi-densepose-signal = { version = "0.3.0", path = "../wifi-densepose-signal" }
wifi-densepose-nn = { version = "0.3.0", path = "../wifi-densepose-nn" }

# ruvector 集成 (子多项式 min-cut, 稀疏求解器, 时间压缩, 注意力)
ruvector-mincut = { workspace = true }
ruvector-attn-mincut = { workspace = true }
ruvector-temporal-tensor = { workspace = true }
ruvector-solver = { workspace = true }
ruvector-attention = { workspace = true }
```

### 5.2 外部依赖

| 依赖 | 用途 |
|------|------|
| `tch` | PyTorch Rust 绑定 (GPU/CPU 张量运算，神经网络) |
| `ndarray` | N 维数组 (数据集处理，非 tch 路径) |
| `ndarray-npy` | NumPy .npy 文件读写 |
| `serde`/`serde_json` | 配置序列化/反序列化 |
| `clap` | 命令行参数解析 |
| `tracing`/`tracing-subscriber` | 结构化日志 |
| `sha2` | SHA-256 哈希 (证明验证) |
| `petgraph` | 图算法 (min-cut 用于关键点分配) |
| `memmap2` | 内存映射文件 I/O |
| `walkdir` | 目录遍历 (MM-Fi 数据集扫描) |
| `tokio` | 异步运行时 (数据加载) |
| `thiserror`/`anyhow` | 错误处理 |
| `chrono` | 时间处理 |

### 5.3 特性标志

```toml
[features]
default = []
tch-backend = ["tch"]      # 启用 PyTorch 训练后端
cuda = ["tch-backend"]     # CUDA GPU 支持
```

### 5.4 数据集交互

**MM-Fi 数据集目录结构**:
```
data/mm-fi/
  S01/                          # 受试者 01
    A01/                        # 动作 01
      wifi_csi.npy              # 幅度 [T, n_tx, n_rx, n_sc]
      wifi_csi_phase.npy        # 相位 [T, n_tx, n_rx, n_sc]
      gt_keypoints.npy          # 关键点 [T, 17, 3] (x, y, vis)
    A02/
      ...
  S02/
    ...
```

**合成数据集**:
- 完全确定性，基于物理信号模型
- 幅度模型: `A = 0.5 + 0.3 × sin(2π × (idx × 0.01 + t × 0.1 + k × 0.05))`
- 相位模型: `φ = (2π × k / num_subcarriers) × (i + 1) × (j + 1)`
- 关键点模型: 基于 idx 和 joint 索引的正弦/线性组合

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 确定性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 非确定性 CUDA 操作 | CUDA 某些操作 (如原子操作) 可能产生非确定性结果 | 证明在 CPU 上运行；训练时接受轻微非确定性 |
| 库版本变更 | tch/ndarray 版本更新可能改变数值行为 | 锁定依赖版本；重新生成预期哈希 |
| 并行数据加载 | 多线程数据加载可能引入顺序不确定性 | 使用确定性 LCG 洗牌；单线程验证 |
| 浮点精度 | 不同 CPU 架构可能产生不同浮点结果 | 使用 f64 中间计算；设置误差容忍 |

#### 6.1.2 功能风险

| 风险 | 描述 | 影响 |
|------|------|------|
| tch-backend 缺失 | 无 tch 特性时仅验证管道，不执行真实训练 | 无法生产训练 |
| MM-Fi 数据缺失 | 真实数据集不存在时训练失败 | 需要使用 --dry-run 或准备数据 |
| 内存使用 | 大数据集可能占用大量内存 | 需要内存映射或流式加载 |
| 检查点兼容性 | 模型架构变更后旧检查点可能不兼容 | 版本化检查点格式 |

### 6.2 边界条件

#### 6.2.1 配置验证边界 (config.rs)

```rust
// 必须 > 0 的字段
num_subcarriers, native_subcarriers, num_antennas_tx, num_antennas_rx,
window_frames, heatmap_size, num_keypoints, num_body_parts, backbone_channels,
batch_size, num_epochs, val_every_epochs, save_top_k

// 必须 > 0.0 的字段
learning_rate, grad_clip_norm

// 必须 >= 0.0 的字段
weight_decay, lambda_kp, lambda_dp, lambda_tr

// 必须满足的关系
warmup_epochs < num_epochs
lr_milestones 严格递增且在 [1, num_epochs] 范围内
lambda_kp + lambda_dp + lambda_tr > 0.0
```

#### 6.2.2 数据集边界

```rust
// MmFiDataset
- 空数据集 → 错误退出
- 窗口超出片段长度 → 跳过该样本
- 缺失相位文件 → 使用零填充
- 子载波数量不匹配 → 自动插值

// SyntheticCsiDataset
- idx >= num_samples → IndexOutOfBounds 错误
- 完全确定性，无副作用
```

#### 6.2.3 训练边界

```rust
// 早停
patience_counter >= early_stopping_patience → 停止训练

// 学习率调度
epoch 在 lr_milestones 中 → lr *= lr_gamma
epoch <= warmup_epochs → 线性 warmup

// 检查点保存
val_pck > best_pck + min_delta (1e-4) → 保存为最佳
```

### 6.3 改进建议

#### 6.3.1 可观测性改进

```rust
// 建议: 添加结构化指标导出
pub struct TrainingMetrics {
    pub epoch: usize,
    pub loss_components: WiFiLossComponents,
    pub learning_rate: f64,
    pub throughput_samples_per_sec: f64,
    pub gpu_memory_mb: Option<f64>,
}

// 建议: 集成 Prometheus/OpenTelemetry 导出
```

#### 6.3.2 可靠性改进

```rust
// 建议: 检查点版本化
#[derive(Serialize, Deserialize)]
pub struct CheckpointMetadata {
    pub version: String,           // 检查点格式版本
    pub git_commit: Option<String>, // 训练时代码版本
    pub config_hash: String,        // 配置哈希
    pub training_duration_secs: u64,
}

// 建议: 自动恢复训练
pub fn resume_from_checkpoint(&mut self, path: &Path) -> Result<usize, TrainError> {
    let epoch = self.load_checkpoint(path)?;
    // 恢复优化器状态、随机种子等
    Ok(epoch)
}
```

#### 6.3.3 性能改进

```rust
// 建议: 异步数据预取
pub struct AsyncDataLoader {
    rx: mpsc::Receiver<Vec<CsiSample>>,
    // 后台线程预取下一批次
}

// 建议: 混合精度训练 (FP16)
impl Trainer {
    pub fn enable_mixed_precision(&mut self) {
        // 使用 tch 的 AMP 支持
    }
}
```

#### 6.3.4 证明系统改进

```rust
// 建议: 多平台哈希验证
pub fn verify_cross_platform(proof_dir: &Path) -> Result<PlatformProofResult, Error> {
    // 在 Linux/macOS/Windows 上验证哈希一致性
}

// 建议: 增量证明 (针对大模型)
pub fn run_incremental_proof(checkpoint_path: &Path) -> Result<ProofResult, Error> {
    // 从检查点恢复并验证后续步骤
}
```

### 6.4 测试覆盖建议

| 测试类型 | 当前状态 | 建议 |
|----------|----------|------|
| 单元测试 | 良好 | 各模块均有测试 |
| 集成测试 | 部分 | 增加端到端训练测试 |
| 基准测试 | 存在 | 增加 GPU 训练基准 |
| 确定性测试 | 存在 | 增加多平台哈希验证 |
| 模糊测试 | 缺失 | 对配置解析添加 proptest |

---

## 7. 总结

`src/bin/` 目录中的两个二进制文件构成了 WiFi-DensePose 训练系统的**用户界面层**：

1. **`train`** 是生产训练入口，支持完整的配置管理、数据集加载、模型训练和检查点保存。其**条件编译设计**允许在没有 PyTorch 的环境下进行管道验证。

2. **`verify-training`** 是创新的**信任终止开关**，通过确定性训练证明确保训练管道的完整性。任何代码、依赖或环境的变更都会导致哈希验证失败，从而防止不可见的训练退化。

两个二进制都遵循**确定性优先**的设计原则：
- 使用固定种子的 LCG 洗牌代替系统 RNG
- 证明系统在 CPU 上运行以避免 CUDA 非确定性
- 所有随机操作都通过 `tch::manual_seed` 控制

这种设计使得训练结果**可复现、可验证、可审计**，符合科研和生产的严格要求。
