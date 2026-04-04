# WiFi-DensePose Training Binary (`train.rs`) 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标
`train.rs` 是 WiFi-DensePose 训练流水线的**主入口二进制文件**，负责：
- 提供完整的 CLI 接口供用户启动模型训练
- 协调配置加载、数据集构建、训练执行的全流程
- 支持真实 MM-Fi 数据集和合成数据集两种训练模式
- 作为 `tch-backend` 功能特性的主要消费者

### 1.2 运行场景
| 场景 | 命令示例 | 说明 |
|------|----------|------|
| 完整训练 | `cargo run --features tch-backend --bin train` | 使用默认配置在真实数据上训练 |
| 自定义配置 | `--config config.json --data-dir /data/mm-fi` | 加载自定义 JSON 配置 |
| GPU 训练 | `--cuda` | 启用 CUDA 加速 |
| 冒烟测试 | `--dry-run` | 使用合成数据验证流水线，无需真实数据集 |
| 调试模式 | `--log-level debug` | 调整日志级别 |

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                      train.rs (Binary)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Args      │  │  Config     │  │   Dataset Builder   │  │
│  │  (clap)     │  │  (JSON)     │  │  (MmFi/Synthetic)   │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
│         └─────────────────┴────────────────────┘             │
│                           │                                  │
│                    ┌──────▼──────┐                          │
│                    │ run_training │                          │
│                    │ (条件编译)   │                          │
│                    └──────┬──────┘                          │
│                           │                                  │
│              ┌────────────┼────────────┐                    │
│              ▼            ▼            ▼                    │
│         ┌────────┐   ┌────────┐   ┌────────┐               │
│         │Trainer │   │ CsiDataset │  │ Model  │               │
│         └────────┘   └────────┘   └────────┘               │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CLI 参数设计 (`Args` 结构体)

| 参数 | 类型 | 默认值 | 目的 |
|------|------|--------|------|
| `--config` | `Option<PathBuf>` | None | 加载 JSON 配置文件，支持可复现实验 |
| `--data-dir` | `Option<PathBuf>` | `data/mm-fi` | 指定 MM-Fi 数据集根目录 |
| `--checkpoint-dir` | `Option<PathBuf>` | 来自 config | 覆盖配置中的检查点输出路径 |
| `--cuda` | `bool` | false | 启用 GPU 训练（设置 `use_gpu = true`）|
| `--dry-run` | `bool` | false | 使用合成数据进行冒烟测试 |
| `--dry-run-samples` | `usize` | 64 | 合成数据集样本数量 |
| `--log-level` | `String` | "info" | 日志级别：trace/debug/info/warn/error |

**设计原则**：
- 所有参数都有合理的默认值，支持零配置启动
- CLI 覆盖优先于配置文件，配置文件优先于默认值
- 使用 `clap` derive 宏实现类型安全的参数解析

### 2.2 配置管理流程

```rust
// 配置加载优先级（从高到低）：
1. CLI 参数覆盖 (--checkpoint-dir, --cuda)
2. JSON 配置文件 (--config)
3. TrainingConfig::default()
```

配置验证 (`config.validate()`) 确保：
- 子载波数量、天线数量、窗口大小 > 0
- 学习率 > 0，权重衰减 ≥ 0
- 损失权重非负且至少一个 > 0
- 学习率里程碑严格递增且在有效范围内
- 早停耐心值、验证频率 ≥ 1

### 2.3 数据集模式

#### 2.3.1 Dry Run 模式（合成数据）
```rust
if args.dry_run {
    // 使用 SyntheticCsiDataset，无需真实数据集
    let syn_cfg = SyntheticConfig { ... };
    let train_ds = SyntheticCsiDataset::new(n_train, syn_cfg.clone());
    let val_ds = SyntheticCsiDataset::new(n_val, syn_cfg);
}
```

**目的**：
- 验证训练流水线完整性（配置 → 数据集 → 训练循环）
- CI/CD 集成测试，无需下载大型数据集
- 快速迭代开发，验证代码变更

#### 2.3.2 真实数据模式（MM-Fi）
```rust
let train_ds = MmFiDataset::discover(&data_dir, window_frames, num_subcarriers, num_keypoints)?;
let val_ds = SyntheticCsiDataset::new(batch_size, syn_cfg); // 合成验证集
```

**设计决策**：验证集使用合成数据的原因：
- MM-Fi 数据集通常按 subject/action 划分，验证集需要单独准备
- 合成验证集提供稳定的基础线，用于验证训练是否收敛
- 用户可扩展为使用真实验证集

---

## 3. 具体技术实现

### 3.1 主流程 (`main` 函数)

```rust
fn main() {
    // 1. 解析 CLI 参数
    let args = Args::parse();
    
    // 2. 初始化日志系统 (tracing)
    tracing_subscriber::fmt()
        .with_max_level(parsed_log_level)
        .init();
    
    // 3. 构建配置
    let mut config = match args.config {
        Some(path) => TrainingConfig::from_json(&path)?,
        None => TrainingConfig::default(),
    };
    // 应用 CLI 覆盖
    if args.cuda { config.use_gpu = true; }
    config.validate()?;
    
    // 4. 构建数据集
    let (train_ds, val_ds) = if args.dry_run { ... } else { ... };
    
    // 5. 执行训练
    run_training(config, &train_ds, &val_ds);
}
```

### 3.2 条件编译策略

```rust
// 启用 tch-backend 时的完整训练
#[cfg(feature = "tch-backend")]
fn run_training(config: TrainingConfig, train_ds: &dyn CsiDataset, val_ds: &dyn CsiDataset) {
    let mut trainer = Trainer::new(config);
    match trainer.train(train_ds, val_ds) {
        Ok(result) => { /* 打印训练结果 */ }
        Err(e) => { error!("Training failed: {e}"); exit(1); }
    }
}

// 未启用 tch-backend 时的存根实现
#[cfg(not(feature = "tch-backend"))]
fn run_training(...) {
    info!("Pipeline verification complete: {} train / {} val samples loaded.", ...);
    info!("Full training requires the `tch-backend` feature");
}
```

**设计理由**：
- 允许在不安装 PyTorch 的情况下编译和验证基础设施代码
- 减小 CI 构建时间和依赖 footprint
- 清晰的错误提示引导用户启用正确功能

### 3.3 关键数据结构

#### 3.3.1 命令行参数结构
```rust
#[derive(Parser, Debug)]
#[command(name = "train", version, about = "Train WiFi-DensePose...")]
struct Args {
    #[arg(short, long, value_name = "FILE")]
    config: Option<PathBuf>,
    
    #[arg(long, value_name = "DIR")]
    data_dir: Option<PathBuf>,
    
    #[arg(long, value_name = "DIR")]
    checkpoint_dir: Option<PathBuf>,
    
    #[arg(long, default_value_t = false)]
    cuda: bool,
    
    #[arg(long, default_value_t = false)]
    dry_run: bool,
    
    #[arg(long, default_value_t = 64)]
    dry_run_samples: usize,
    
    #[arg(long, default_value = "info")]
    log_level: String,
}
```

#### 3.3.2 配置摘要日志
```rust
fn log_config_summary(config: &TrainingConfig) {
    info!("Training configuration:");
    info!("  subcarriers  : {} (native: {})", ...);
    info!("  antennas     : {}×{}", ...);
    info!("  window frames: {}", ...);
    info!("  batch size   : {}", ...);
    info!("  learning rate: {:.2e}", ...);
    info!("  epochs       : {}", ...);
    info!("  device       : {}", if config.use_gpu { "GPU" } else { "CPU" });
    info!("  checkpoint   : {}", ...);
}
```

### 3.4 错误处理策略

| 错误场景 | 处理方式 | 退出码 |
|----------|----------|--------|
| 配置加载失败 | `error!()` + `exit(1)` | 1 |
| 配置验证失败 | `error!()` + `exit(1)` | 1 |
| 数据集加载失败 | `error!()` + 显示路径 + `exit(1)` | 1 |
| 数据集为空 | `error!()` + `exit(1)` | 1 |
| 训练失败 | `error!()` + `exit(1)` | 1 |
| 成功完成 | `info!()` 打印结果 | 0 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
train.rs
├── 外部依赖
│   ├── clap::Parser (CLI 解析)
│   ├── tracing/tracing-subscriber (日志)
│   └── std::path::PathBuf
│
└── 内部 crate 依赖 (wifi_densepose_train)
    ├── config::TrainingConfig
    │   └── 文件: src/config.rs (507 行)
    │   └── 功能: 配置结构体、JSON 序列化、验证
    │
    ├── dataset 模块
    │   ├── CsiDataset (trait)
    │   ├── MmFiDataset (真实数据)
    │   ├── SyntheticCsiDataset (合成数据)
    │   └── SyntheticConfig (合成配置)
    │   └── 文件: src/dataset.rs (1000+ 行)
    │
    └── trainer::Trainer (tch-backend 特性)
        └── 文件: src/trainer.rs (776 行)
        └── 功能: 训练循环、优化器、检查点保存
```

### 4.2 关键代码路径详解

#### 路径 1: Dry Run 启动流程
```
main() [L85-222]
├── Args::parse() [L86]
├── 日志初始化 [L89-97]
├── TrainingConfig::default() / from_json() [L108-120]
├── config.validate() [L133-136]
├── SyntheticCsiDataset::new() [L165-166]
│   └── 使用 SyntheticConfig { num_subcarriers, antennas, window_frames, ... }
└── run_training() [L174]
    └── Trainer::new() → trainer.train() [L242-244]
```

#### 路径 2: 真实数据启动流程
```
main() [L85-222]
├── MmFiDataset::discover() [L178-193]
│   ├── 扫描 data_dir/S??/A??/ 目录结构
│   ├── 查找 wifi_csi.npy, wifi_csi_phase.npy, gt_keypoints.npy
│   └── 构建窗口索引 (cumulative 数组)
├── 数据集非空检查 [L195-201]
├── SyntheticCsiDataset::new() (验证集) [L214]
└── run_training() [L220]
```

#### 路径 3: 配置覆盖流程
```
main() [L122-130]
├── if let Some(dir) = args.checkpoint_dir [L123]
│   └── config.checkpoint_dir = dir [L125]
├── if args.cuda [L127]
│   └── config.use_gpu = true [L129]
└── config.validate() [L133]
```

### 4.3 代码行号索引

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 模块文档/用法示例 | 1-24 | 详细的使用说明和退出码 |
| 导入语句 | 26-33 | clap, tracing, 内部模块 |
| Args 结构体定义 | 40-79 | CLI 参数定义 |
| main 函数 | 85-222 | 主流程 |
| 配置构建 | 108-136 | 加载、覆盖、验证 |
| 数据集构建 | 143-221 | dry-run / 真实数据分支 |
| run_training (tch-backend) | 228-259 | 完整训练实现 |
| run_training (stub) | 261-277 | 存根实现 |
| log_config_summary | 284-294 | 配置日志输出 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 特性配置

```toml
[features]
default = []
tch-backend = ["tch"]      # 启用 PyTorch 训练后端
cuda = ["tch-backend"]     # CUDA 支持（tch-backend 的超集）

[[bin]]
name = "train"
path = "src/bin/train.rs"
# train 二进制不需要显式特性，因为 run_training 有条件编译存根

[[bin]]
name = "verify-training"
path = "src/bin/verify_training.rs"
required-features = ["tch-backend"]  # verify-training 必须启用 tch-backend
```

### 5.2 外部 crate 依赖

| crate | 用途 | 版本来源 |
|-------|------|----------|
| clap | CLI 参数解析 | workspace |
| tracing | 结构化日志 | workspace |
| tracing-subscriber | 日志输出格式化 | workspace |
| tch | PyTorch Rust 绑定 | workspace (optional) |
| ndarray | 数值数组 | workspace |
| serde/serde_json | 配置序列化 | workspace |

### 5.3 内部 crate 依赖

| crate | 路径 | 用途 |
|-------|------|------|
| wifi-densepose-signal | ../wifi-densepose-signal | CSI 信号处理 |
| wifi-densepose-nn | ../wifi-densepose-nn | 神经网络组件 |

### 5.4 运行时交互

```
┌─────────────────────────────────────────────────────────────┐
│                    运行时文件系统交互                        │
├─────────────────────────────────────────────────────────────┤
│ 读取:                                                       │
│   - <data-dir>/S??/A??/wifi_csi.npy                        │
│   - <data-dir>/S??/A??/wifi_csi_phase.npy                  │
│   - <data-dir>/S??/A??/gt_keypoints.npy                    │
│   - --config 指定的 JSON 文件                               │
├─────────────────────────────────────────────────────────────┤
│ 写入:                                                       │
│   - <checkpoint_dir>/best_epoch*_pck*.pt                   │
│   - <checkpoint_dir>/final.pt                              │
│   - <log_dir>/training_log.csv                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 验证集使用合成数据
**问题**：真实数据模式下验证集使用合成数据，可能导致验证指标与真实场景不一致。
**缓解**：日志明确提示 `"Using synthetic validation set ... for pipeline verification"`
**建议**：生产环境应准备真实的验证集划分。

#### 风险 2: tch-backend 特性未启用时的静默行为
**问题**：用户可能忘记启用 `tch-backend`，训练看似启动但实际只执行存根验证。
**缓解**：存根实现打印明确的警告信息
**建议**：考虑在存根模式下返回非零退出码，强制用户注意。

#### 风险 3: 数据集发现失败的处理
**问题**：`MmFiDataset::discover` 可能因文件权限或格式问题跳过部分数据，导致数据集非预期缩小。
**缓解**：日志记录跳过的目录和原因
**建议**：添加 `--strict` 模式，任何文件错误都导致失败而非跳过。

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| dry_run_samples < batch_size | 训练仍可执行，但 batch 可能过小 | 梯度估计不稳定 |
| 空数据集 | `exit(1)` 并打印错误 | 正确处理 |
| 配置验证失败 | `exit(1)` 并打印具体错误 | 正确处理 |
| GPU 不可用但 `--cuda` 指定 | tch 会自动回退到 CPU | 用户可能不知情 |
| 检查点目录不可写 | 训练启动时失败 | 延迟到首次保存时才发现 |

### 6.3 改进建议

#### 建议 1: 添加验证集配置选项
```rust
// 新增 CLI 参数
#[arg(long, value_name = "DIR")]
val_data_dir: Option<PathBuf>,

// 支持真实验证集
let val_ds = if let Some(val_dir) = args.val_data_dir {
    MmFiDataset::discover(&val_dir, ...)?
} else {
    SyntheticCsiDataset::new(...)
};
```

#### 建议 2: 训练恢复功能
```rust
// 新增 CLI 参数
#[arg(long, value_name = "FILE")]
resume_from: Option<PathBuf>,

// 在 run_training 中
if let Some(ckpt) = args.resume_from {
    let start_epoch = trainer.load_checkpoint(&ckpt)?;
    info!("Resumed from epoch {}", start_epoch);
}
```

#### 建议 3: 分布式训练支持
```rust
// 新增 CLI 参数
#[arg(long, default_value_t = 1)]
num_gpus: usize,

#[arg(long, default_value_t = 1)]
num_nodes: usize,
```

#### 建议 4: 更详细的训练监控
- 集成 TensorBoard 日志（当前只有 CSV）
- 实时验证指标曲线
- 学习率调度可视化

#### 建议 5: 配置文件模板生成
```bash
# 新增子命令
cargo run --bin train -- --generate-config-template > config_template.json
```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖场景 | 优先级 |
|----------|----------|--------|
| 单元测试 | Args 解析、配置覆盖逻辑 | 高 |
| 集成测试 | --dry-run 完整流程 | 高 |
| 集成测试 | 无效配置的错误处理 | 高 |
| 集成测试 | 缺失数据集的处理 | 中 |
| 性能测试 | 大数据集加载性能 | 中 |
| 端到端测试 | 小规模真实数据训练 | 低 |

---

## 7. 相关文件索引

| 文件路径 | 行数 | 描述 |
|----------|------|------|
| `src/bin/train.rs` | 294 | 本文件：训练主入口 |
| `src/bin/verify_training.rs` | 269 | 验证训练确定性二进制 |
| `src/config.rs` | 507 | 训练配置定义与验证 |
| `src/dataset.rs` | 1000+ | 数据集 trait 与实现 |
| `src/trainer.rs` | 776 | 训练循环实现 |
| `src/model.rs` | 1000+ | WiFiDensePose 模型定义 |
| `src/losses.rs` | 1000+ | 损失函数实现 |
| `src/proof.rs` | 461 | 确定性训练证明 |
| `Cargo.toml` | 91 | 包配置与特性定义 |

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/bin/train.rs 及其直接依赖*
