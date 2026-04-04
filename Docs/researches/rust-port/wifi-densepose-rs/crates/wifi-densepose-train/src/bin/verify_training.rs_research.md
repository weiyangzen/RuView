# WiFi-DensePose 训练验证 Binary (`verify_training.rs`) 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标
`verify_training.rs` 是 WiFi-DensePose 训练流水线的**信任终止开关 (Trust Kill Switch)**，实现了一个**确定性训练证明协议**。其核心目标是：

1. **可复现性验证**：通过固定种子训练，验证相同代码产生相同的模型权重哈希
2. **防伪造保护**：使用 SHA-256 哈希作为训练真实性的密码学证明
3. **回归检测**：检测代码、库版本或环境中的非确定性变化
4. **CI/CD 集成**：作为持续集成中的健康检查，确保训练基础设施完整

### 1.2 核心命题

> "如果训练是确定性的，且损失从固定种子下降，那么'这是伪造的'就成为了一个可证伪的声明，会在 SHA-256 证据面前失败。"

该二进制通过以下方式证明训练的真实性：
- 使用固定种子生成合成数据
- 执行固定步数的训练
- 验证损失确实下降（模型真正在学习）
- 计算模型权重的 SHA-256 哈希
- 与预期哈希比对

### 1.3 运行场景

| 场景 | 命令 | 退出码 | 含义 |
|------|------|--------|------|
| 首次运行，生成预期哈希 | `--generate-hash` | 0 | 创建 `expected_proof.sha256` |
| 验证通过 | (无参数) | 0 | 哈希匹配且损失下降 |
| 验证失败 | (无参数) | 1 | 哈希不匹配或损失未下降 |
| 跳过验证 | (无参数) | 2 | 无预期哈希文件 |
| 详细输出 | `--verbose` | - | 显示每步损失轨迹 |

### 1.4 架构位置

```
┌─────────────────────────────────────────────────────────────────────┐
│                    verify_training.rs (Binary)                       │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                      Proof Protocol                          │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │   │
│  │  │ Fixed Seeds  │  │ N_PROOF_STEPS│  │ SHA-256 Hash     │  │   │
│  │  │ MODEL_SEED=0 │  │ (default 50) │  │ Comparison       │  │   │
│  │  │ PROOF_SEED=42│  │              │  │                  │  │   │
│  │  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │   │
│  │         └─────────────────┴───────────────────┘             │   │
│  │                           │                                  │   │
│  │                    ┌──────▼──────┐                          │   │
│  │                    │  proof::    │                          │   │
│  │                    │ run_proof() │                          │   │
│  │                    └──────┬──────┘                          │   │
│  │                           │                                  │   │
│  │              ┌────────────┼────────────┐                    │   │
│  │              ▼            ▼            ▼                    │   │
│  │         ┌────────┐   ┌────────┐   ┌────────┐               │   │
│  │         │Synthetic│   │ Model  │   │ Optimizer│               │   │
│  │         │Dataset  │   │(tch-rs)│   │(AdamW)   │               │   │
│  │         └────────┘   └────────┘   └────────┘               │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 CLI 参数设计 (`Args` 结构体)

| 参数 | 类型 | 默认值 | 目的 |
|------|------|--------|------|
| `--generate-hash` | `bool` | false | 生成（或重新生成）预期哈希文件 |
| `--proof-dir` | `PathBuf` | "." | 存储/读取 `expected_proof.sha256` 的目录 |
| `--verbose` / `-v` | `bool` | false | 打印完整的每步损失轨迹 |
| `--log-level` | `String` | "info" | 日志级别控制 |

**设计原则**：
- 最小化参数：证明协议使用硬编码常量确保一致性
- 明确的操作模式：`--generate-hash` 与验证模式互斥
- 灵活的存储位置：`--proof-dir` 支持不同环境（CI、本地开发）

### 2.2 证明协议流程

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Proof Protocol                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Phase 1: 配置显示                                                   │
│  ├── 打印 N_PROOF_STEPS (50)                                        │
│  ├── 打印 MODEL_SEED (0)                                            │
│  ├── 打印 PROOF_SEED (42)                                           │
│  └── 打印所有训练超参数                                              │
│                                                                      │
│  Phase 2: 执行训练证明                                               │
│  ├── tch::manual_seed(MODEL_SEED)                                   │
│  ├── 创建 SyntheticCsiDataset (PROOF_SEED)                          │
│  ├── 初始化 WiFiDensePoseModel                                      │
│  ├── 创建 AdamW 优化器                                              │
│  ├── 循环 N_PROOF_STEPS:                                            │
│  │   ├── forward_train()                                            │
│  │   ├── 生成目标 heatmaps                                          │
│  │   ├── 计算损失                                                   │
│  │   ├── backward()                                                 │
│  │   └── optimizer.step()                                           │
│  └── 记录损失轨迹                                                   │
│                                                                      │
│  Phase 3: 哈希计算与比较                                             │
│  ├── 按名称排序所有模型参数                                          │
│  ├── 序列化为小端 f32 字节                                          │
│  ├── 计算 SHA-256                                                   │
│  ├── 读取 expected_proof.sha256 (如果存在)                          │
│  └── 比较哈希值                                                     │
│                                                                      │
│  Phase 4: 裁决                                                       │
│  ├── 如果 hash_matches && loss_decreased: PASS (exit 0)             │
│  ├── 如果 !hash_matches || !loss_decreased: FAIL (exit 1)           │
│  └── 如果 expected_hash 不存在: SKIP (exit 2)                       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.3 退出码语义

| 退出码 | 含义 | 用户行动 |
|--------|------|----------|
| 0 | **PASS** | 训练流水线正常，代码未被篡改 |
| 1 | **FAIL** | 检查代码变更、库版本或非确定性来源 |
| 2 | **SKIP** | 首次运行，执行 `--generate-hash` 生成预期哈希 |

**设计理由**：
- 符合 Unix 惯例：0 = 成功，非零 = 失败
- 区分"失败"和"未配置"（SKIP vs FAIL）
- 便于 CI/CD 集成：非零退出码自动标记构建失败

### 2.4 哈希生成模式

```rust
if args.generate_hash {
    // 1. 运行证明获取结果
    let result = proof::run_proof(&args.proof_dir)?;
    
    // 2. 保存哈希到文件
    proof::save_expected_hash(&result.model_hash, &args.proof_dir)?;
    
    // 3. 提示用户提交到版本控制
    println!("Commit this file to version control...");
}
```

**关键要求**：生成的 `expected_proof.sha256` 必须提交到版本控制，作为"黄金标准"。

---

## 3. 具体技术实现

### 3.1 主流程 (`main` 函数)

```rust
fn main() {
    // 1. 解析 CLI 参数
    let args = Args::parse();
    
    // 2. 初始化日志
    tracing_subscriber::fmt().with_max_level(...).init();
    
    // 3. 打印横幅
    print_banner();
    
    // 4. 分支：生成哈希模式 vs 验证模式
    if args.generate_hash {
        // 生成模式
        let hash = proof::generate_expected_hash(&args.proof_dir)?;
        println!("Hash written: {hash}");
    } else {
        // 验证模式 - 四阶段输出
        // Phase 1: 配置
        println!("[1/4] PROOF CONFIGURATION");
        let cfg = proof::proof_config();
        // ... 打印配置
        
        // Phase 2: 运行证明
        println!("[2/4] RUNNING TRAINING PROOF");
        let result = proof::run_proof(&args.proof_dir)?;
        
        // Phase 3: 哈希比较
        println!("[3/4] SHA-256 HASH COMPARISON");
        // ... 显示计算哈希和预期哈希
        
        // Phase 4: 裁决
        println!("[4/4] VERDICT");
        // ... 根据结果打印 PASS/FAIL/SKIP
    }
}
```

### 3.2 证明模块常量 (`proof.rs`)

```rust
/// 训练步数 - 足够验证收敛但不过度耗时
pub const N_PROOF_STEPS: usize = 50;

/// 数据集随机种子 - 固定以确保数据确定性
pub const PROOF_SEED: u64 = 42;

/// 模型初始化种子 - 固定以确保权重初始化确定性
pub const MODEL_SEED: i64 = 0;

/// 批次大小 - 小批次确保数值稳定性
pub const PROOF_BATCH_SIZE: usize = 4;

/// 数据集大小 - 足够覆盖多个 epoch
pub const PROOF_DATASET_SIZE: usize = 200;

/// 预期哈希文件名
const EXPECTED_HASH_FILE: &str = "expected_proof.sha256";
```

**设计决策**：
- `N_PROOF_STEPS = 50`：在 CPU 上几秒内完成，足够观察损失下降
- `PROOF_SEED = 42`：经典答案，易于记忆
- `MODEL_SEED = 0`：tch 的默认种子，明确指定避免歧义
- `BATCH_SIZE = 4`：小批次减少内存占用，适合 CI 环境

### 3.3 证明配置 (`proof_config` 函数)

```rust
pub fn proof_config() -> TrainingConfig {
    let mut cfg = TrainingConfig::default();
    
    // 最小化模型以加速证明
    cfg.num_subcarriers = 16;
    cfg.native_subcarriers = 16;
    cfg.window_frames = 4;
    cfg.num_antennas_tx = 2;
    cfg.num_antennas_rx = 2;
    cfg.heatmap_size = 16;
    cfg.backbone_channels = 64;
    cfg.num_keypoints = 17;
    cfg.num_body_parts = 24;
    
    // 优化器设置
    cfg.batch_size = PROOF_BATCH_SIZE;
    cfg.learning_rate = 1e-3;
    cfg.weight_decay = 1e-4;
    cfg.grad_clip_norm = 1.0;
    cfg.num_epochs = 1;
    cfg.warmup_epochs = 0;
    
    // 仅使用关键点损失（简化）
    cfg.lambda_kp = 1.0;
    cfg.lambda_dp = 0.0;
    cfg.lambda_tr = 0.0;
    
    // CPU 模式（确保跨平台一致性）
    cfg.use_gpu = false;
    cfg.seed = PROOF_SEED;
    
    cfg
}
```

**关键简化**：
- 仅使用关键点损失（`lambda_dp = 0, lambda_tr = 0`）
- 小模型（64 通道 vs 默认 256）
- 短窗口（4 帧 vs 默认 100）
- 少子载波（16 vs 默认 56）

这些简化确保证明在几秒内完成，同时仍验证训练的核心逻辑。

### 3.4 哈希计算算法 (`hash_model_weights`)

```rust
pub fn hash_model_weights(model: &WiFiDensePoseModel) -> String {
    let vs = model.var_store();
    let mut hasher = Sha256::new();
    
    // 1. 收集所有变量并按名称排序（确保确定性顺序）
    let vars = vs.variables();
    let mut named: Vec<(String, Tensor)> = vars.into_iter().collect();
    named.sort_by(|a, b| a.0.cmp(&b.0));  // 关键：确定性排序
    
    for (name, tensor) in &named {
        // 2. 哈希参数名（长度前缀 + UTF-8 字节）
        let name_bytes = name.as_bytes();
        hasher.update((name_bytes.len() as u32).to_le_bytes());
        hasher.update(name_bytes);
        
        // 3. 哈希张量值（小端 f32）
        let flat = tensor.flatten(0, -1).to_kind(Kind::Float).to_device(Device::Cpu);
        let values: Vec<f32> = Vec::<f32>::from(&flat);
        let mut buf = vec![0u8; values.len() * 4];
        for (i, v) in values.iter().enumerate() {
            let bytes = v.to_le_bytes();
            buf[i * 4..(i + 1) * 4].copy_from_slice(&bytes);
        }
        hasher.update(&buf);
    }
    
    format!("{:x}", hasher.finalize())
}
```

**关键设计**：
- **名称排序**：确保跨运行参数顺序一致
- **名称前缀**：参数重命名会改变哈希，捕获架构变更
- **小端 f32**：跨平台一致的序列化格式
- **CPU 设备**：避免 GPU 张量可能的非确定性

### 3.5 关键数据结构

#### `ProofResult` - 证明结果
```rust
pub struct ProofResult {
    /// 初始损失（第 0 步）
    pub initial_loss: f64,
    /// 最终损失（第 N_PROOF_STEPS-1 步）
    pub final_loss: f64,
    /// 损失是否下降
    pub loss_decreased: bool,
    /// 完整损失轨迹
    pub loss_trajectory: Vec<f64>,
    /// 计算得到的模型哈希
    pub model_hash: String,
    /// 从文件加载的预期哈希（可能为 None）
    pub expected_hash: Option<String>,
    /// 哈希比较结果（可能为 None）
    pub hash_matches: Option<bool>,
    /// 完成的训练步数
    pub steps_completed: usize,
}
```

#### 辅助方法
```rust
impl ProofResult {
    /// 完全通过：损失下降且哈希匹配（或无预期哈希）
    pub fn is_pass(&self) -> bool {
        self.loss_decreased && self.hash_matches.unwrap_or(true)
    }
    
    /// 失败：损失未下降或哈希不匹配
    pub fn is_fail(&self) -> bool {
        self.loss_decreased == false || self.hash_matches == Some(false)
    }
    
    /// 跳过：无预期哈希文件
    pub fn is_skip(&self) -> bool {
        self.expected_hash.is_none()
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
verify_training.rs
├── 外部依赖
│   ├── clap::Parser (CLI 解析)
│   ├── tracing (日志)
│   └── std::path::PathBuf
│
└── 内部 crate 依赖 (wifi_densepose_train)
    └── proof 模块 (tch-backend 特性)
        ├── run_proof()              [L112-212]
        ├── generate_expected_hash() [L223-227]
        ├── hash_model_weights()     [L234-262]
        ├── load_expected_hash()     [L271-281]
        ├── save_expected_hash()     [L291-297]
        └── proof_config()           [L303-344]
        
        依赖项:
        ├── TrainingConfig (src/config.rs)
        ├── SyntheticCsiDataset (src/dataset.rs)
        ├── WiFiDensePoseModel (src/model.rs)
        ├── WiFiDensePoseLoss (src/losses.rs)
        └── make_batches (src/trainer.rs)
```

### 4.2 关键代码路径详解

#### 路径 1: 生成预期哈希
```
main() [L77-123]
├── Args::parse() [L78]
├── 日志初始化 [L81-89]
├── print_banner() [L91]
├── args.generate_hash 检查 [L97]
│   └── proof::generate_expected_hash(&args.proof_dir) [L105]
│       ├── proof::run_proof(proof_dir) [L224]
│       │   ├── tch::manual_seed(MODEL_SEED) [L114]
│       │   ├── WiFiDensePoseModel::new(&cfg, device) [L119]
│       │   ├── nn::AdamW::default().build(...) [L122-124]
│       │   ├── build_proof_dataset(&cfg) [L133]
│       │   │   └── SyntheticCsiDataset::new(PROOF_DATASET_SIZE, ...) [L352-362]
│       │   ├── make_batches(...) [L139]
│       │   └── 训练循环 N_PROOF_STEPS [L146-186]
│       │       ├── model.forward_train() [L149]
│       │       ├── generate_target_heatmaps() [L163]
│       │       ├── loss_fn.forward() [L172-177]
│       │       ├── opt.zero_grad() [L179]
│       │       ├── total_tensor.backward() [L180]
│       │       ├── opt.clip_grad_norm() [L181]
│       │       └── opt.step() [L182]
│       ├── hash_model_weights(&model) [L193]
│       └── ProofResult { ... } [L202-211]
└── save_expected_hash(&result.model_hash, proof_dir) [L225]
```

#### 路径 2: 验证模式（PASS）
```
main() [L125-253]
├── Phase 1: 打印配置 [L130-143]
│   └── proof::proof_config() [L131]
├── Phase 2: 运行证明 [L146-172]
│   └── proof::run_proof(&args.proof_dir) [L147]
├── Phase 3: 哈希比较 [L175-194]
│   ├── 打印计算哈希 [L176]
│   ├── 加载预期哈希 [L178]
│   └── 比较结果 [L193-194]
└── Phase 4: 裁决 [L198-252]
    ├── matched && result.loss_decreased [L201]
    │   ├── 打印 "PASS" [L202]
    │   ├── 打印证明的四个属性 [L207-218]
    │   └── exit(0) [L222]
    └── !matched || !result.loss_decreased [L223-251]
        ├── 打印 "FAIL" [L224]
        ├── 打印失败原因 [L226-247]
        └── exit(1) [L250]
```

#### 路径 3: 验证模式（SKIP - 无预期哈希）
```
main() [L178-189]
├── result.expected_hash is None [L179]
├── 打印 "Expected: (none — run with --generate-hash first)" [L180]
├── Phase 4: VERDICT [L182]
├── 打印 "SKIP — no expected hash file found." [L184]
├── 打印生成命令提示 [L187]
└── exit(2) [L189]
```

### 4.3 代码行号索引

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 模块文档 | 1-33 | 详细协议说明和退出码表 |
| 导入语句 | 35-38 | clap, proof 模块 |
| Args 结构体 | 45-71 | CLI 参数定义 |
| main 函数 | 77-253 | 主流程 |
| 生成哈希分支 | 97-123 | `--generate-hash` 处理 |
| 验证分支 - Phase 1 | 130-143 | 配置显示 |
| 验证分支 - Phase 2 | 146-172 | 运行证明 |
| 验证分支 - Phase 3 | 175-194 | 哈希比较 |
| 验证分支 - Phase 4 | 198-252 | 裁决输出 |
| print_banner | 260-269 | ASCII 横幅 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 特性要求

```toml
[[bin]]
name = "verify-training"
path = "src/bin/verify_training.rs"
required-features = ["tch-backend"]  # 强制要求
```

**原因**：证明协议必须执行实际的 PyTorch 训练，无法使用存根实现。

### 5.2 证明模块的 crate 依赖

| crate | 用途 | 在证明中的使用 |
|-------|------|----------------|
| sha2 | SHA-256 哈希 | `hash_model_weights()` |
| tch | PyTorch 绑定 | 模型、优化器、张量操作 |
| ndarray | 数值数组 | heatmap 生成 |

### 5.3 运行时文件系统交互

```
┌─────────────────────────────────────────────────────────────┐
│                    运行时文件系统交互                        │
├─────────────────────────────────────────────────────────────┤
│ 读取:                                                       │
│   - <proof-dir>/expected_proof.sha256 (可选)                │
├─────────────────────────────────────────────────────────────┤
│ 写入 (仅 --generate-hash 模式):                             │
│   - <proof-dir>/expected_proof.sha256                       │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 与 train.rs 的关系

| 特性 | train.rs | verify_training.rs |
|------|----------|-------------------|
| 目的 | 生产训练 | 确定性验证 |
| 数据集 | 真实 MM-Fi / 合成 | 仅合成（固定种子）|
| 配置 | 用户可配置 | 硬编码最小配置 |
| 训练步数 | 完整 epoch | 固定 50 步 |
| 输出 | 检查点、日志 | 哈希比较结果 |
| 退出码 | 0/1 | 0/1/2 |
| GPU 支持 | 是 | 否（CPU 确保一致性）|

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 浮点运算非确定性
**问题**：即使固定种子，某些 CPU/GPU 浮点运算可能产生微小差异。
**缓解**：
- 使用 CPU 模式（`Device::Cpu`）
- 使用确定性算法（`tch::manual_seed`）
- 小批次减少数值误差累积

**监控**：损失下降检查（`loss_decreased`）作为次要验证。

#### 风险 2: 库版本变更
**问题**：tch、ndarray 等库的更新可能改变数值行为。
**缓解**：
- `Cargo.lock` 锁定依赖版本
- CI 中明确测试证明

**检测**：哈希不匹配会立即标记此问题。

#### 风险 3: 跨平台哈希差异
**问题**：不同架构（x86 vs ARM）的浮点行为可能不同。
**缓解**：
- 小端字节序强制
- CPU 模式避免 GPU 差异

**建议**：在 CI 中针对目标平台生成预期哈希。

#### 风险 4: 模型架构变更
**问题**：添加/删除层会改变哈希，即使训练逻辑正确。
**缓解**：
- 参数名前缀哈希（捕获重命名）
- 明确的 `--generate-hash` 流程

**预期行为**：这是特性而非 bug，强制更新黄金标准。

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| expected_proof.sha256 为空 | `load_expected_hash` 返回 `Some("")` | 空字符串与任何哈希都不匹配 |
| 权限拒绝（读取） | 返回 IO 错误，exit(1) | 错误消息可能不够清晰 |
| 权限拒绝（写入） | `generate_expected_hash` 失败 | 需要清晰的权限错误提示 |
| 损坏的哈希文件 | 按字符串处理，可能不匹配 | 可考虑校验 hex 格式 |
| 训练步数不足（< N_PROOF_STEPS） | `run_proof` 返回错误 | 正确处理 |

### 6.3 改进建议

#### 建议 1: 多平台哈希支持
```rust
// 在 expected_proof.sha256 中存储平台标识
struct ExpectedHash {
    platform: String,  // "x86_64-unknown-linux-gnu"
    hash: String,
}
```

#### 建议 2: 损失轨迹阈值验证
```rust
// 不仅检查下降，还检查下降幅度
pub fn loss_decreased_significantly(&self) -> bool {
    let ratio = self.initial_loss / self.final_loss;
    ratio > 1.1  // 至少下降 10%
}
```

#### 建议 3: 增量证明（多检查点）
```rust
// 在多个步数检查点验证哈希
const CHECKPOINT_STEPS: [usize; 3] = [10, 25, 50];
```

#### 建议 4: 证明报告生成
```rust
// 生成 JSON 格式的详细报告
#[arg(long)]
output_report: Option<PathBuf>,
// 输出: { "hash": "...", "loss_trajectory": [...], "duration_ms": ... }
```

#### 建议 5: 并行证明（多种子）
```rust
// 使用多个种子验证鲁棒性
const PROOF_SEEDS: [u64; 3] = [42, 12345, 99999];
```

#### 建议 6: 与 CI 的深度集成
```yaml
# GitHub Actions 示例
- name: Verify Training Determinism
  run: |
    cargo run --bin verify-training --features tch-backend
    if [ $? -eq 2 ]; then
      echo "First run, generating hash..."
      cargo run --bin verify-training --features tch-backend -- --generate-hash
    fi
```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖场景 | 优先级 |
|----------|----------|--------|
| 单元测试 | `hash_model_weights` 确定性 | 高 |
| 单元测试 | `load/save_expected_hash` | 高 |
| 集成测试 | 完整证明流程（生成 + 验证） | 高 |
| 集成测试 | 哈希不匹配检测 | 高 |
| 集成测试 | 损失未下降检测 | 中 |
| 性能测试 | 证明执行时间（应 < 10s） | 中 |
| 跨平台测试 | 不同目标架构的哈希一致性 | 低 |

---

## 7. 相关文件索引

| 文件路径 | 行数 | 描述 |
|----------|------|------|
| `src/bin/verify_training.rs` | 269 | 本文件：验证训练二进制 |
| `src/bin/train.rs` | 294 | 训练主入口 |
| `src/proof.rs` | 461 | 证明协议实现 |
| `src/config.rs` | 507 | 训练配置（proof_config 使用）|
| `src/dataset.rs` | 1000+ | 数据集（SyntheticCsiDataset）|
| `src/model.rs` | 1000+ | 模型定义（WiFiDensePoseModel）|
| `src/losses.rs` | 1000+ | 损失函数（WiFiDensePoseLoss）|
| `src/trainer.rs` | 776 | 训练辅助函数（make_batches）|
| `Cargo.toml` | 91 | 包配置（required-features）|

---

## 8. 使用示例

### 8.1 首次设置（生成预期哈希）

```bash
# 1. 构建（确保启用 tch-backend）
cargo build --release --bin verify-training --features tch-backend

# 2. 生成预期哈希
./target/release/verify-training --generate-hash --proof-dir ./proof

# 3. 提交到版本控制
git add ./proof/expected_proof.sha256
git commit -m "Add training proof hash baseline"
```

### 8.2 CI 集成

```yaml
# .github/workflows/verify-training.yml
name: Verify Training
on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Install dependencies
        run: sudo apt-get install -y libtorch-dev
      
      - name: Verify training determinism
        run: |
          cargo run --bin verify-training --features tch-backend -- \
            --proof-dir ./proof \
            --verbose
```

### 8.3 本地验证

```bash
# 快速验证（无详细输出）
cargo run --bin verify-training --features tch-backend

# 详细验证（显示损失轨迹）
cargo run --bin verify-training --features tch-backend -- --verbose

# 自定义证明目录
cargo run --bin verify-training --features tch-backend -- \
  --proof-dir /path/to/proof \
  --log-level debug
```

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/bin/verify_training.rs 及其直接依赖*
