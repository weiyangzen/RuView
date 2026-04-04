# test_proof.rs 研究文档

## 场景与职责

`test_proof.rs` 是 `wifi-densepose-train` crate 的训练证明模块集成测试文件，负责验证确定性训练证明 (Deterministic Training Proof) 功能的正确性。该模块通过运行固定种子的短训练过程并验证损失下降和模型哈希，确保训练管道的可复现性和正确性。

训练证明是 WiFi-DensePose 项目的核心可靠性机制，用于：
1. 验证训练实现正确（损失确实下降）
2. 确保训练完全确定性（相同输入产生相同输出）
3. 检测代码变更引入的非确定性或回归

## 功能点目的

### 1. 检查点目录验证测试
- **目的**: 验证 `verify_checkpoint_dir` 函数正确检查目录状态
- **测试项**:
  - `verify_checkpoint_dir_returns_true_for_existing_dir`: 存在目录返回 true
  - `verify_checkpoint_dir_returns_false_for_nonexistent_path`: 不存在路径返回 false
  - `verify_checkpoint_dir_returns_false_for_file`: 文件路径返回 false
  - `verify_checkpoint_dir_is_idempotent`: 重复调用结果一致
  - `verify_checkpoint_dir_works_for_nested_directory`: 嵌套目录正常工作

### 2. 未来 API 测试 (已忽略)
- **目的**: 文档化即将实现的 API
- **测试项** (均标记 `#[ignore]`):
  - `proof_runs_without_panic`: 证明运行不 panic 且损失下降
  - `proof_is_deterministic`: 两次运行产生相同结果
  - `hash_generation_and_verification_roundtrip`: 哈希生成和验证往返

### 3. 文件系统工作流测试
- **目的**: 验证检查点目录创建工作流
- **测试项**:
  - `checkpoint_dir_creation_and_verification_workflow`: 创建-验证工作流
  - `multiple_checkpoint_dirs_are_independent`: 多个目录独立

## 具体技术实现

### 关键流程

```rust
// 检查点目录验证
pub fn verify_checkpoint_dir(path: &Path) -> bool {
    path.exists() && path.is_dir()
}

// 证明运行流程（预期实现）
pub fn run_proof(proof_dir: &Path) -> Result<ProofResult, Box<dyn Error>> {
    // 1. 设置固定种子
    tch::manual_seed(MODEL_SEED);
    
    // 2. 创建最小配置
    let cfg = proof_config();
    
    // 3. 初始化模型
    let model = WiFiDensePoseModel::new(&cfg, Device::Cpu);
    let mut opt = nn::AdamW::default()
        .wd(cfg.weight_decay)
        .build(model.var_store(), cfg.learning_rate)?;
    
    // 4. 创建合成数据集
    let dataset = build_proof_dataset(&cfg);
    
    // 5. 运行 N_PROOF_STEPS 步训练
    for step in 0..N_PROOF_STEPS {
        // 前向传播
        // 计算损失
        // 反向传播
        // 优化器步进
    }
    
    // 6. 计算模型哈希
    let model_hash = hash_model_weights(&model);
    
    // 7. 与预期哈希比较
    let expected_hash = load_expected_hash(proof_dir)?;
    
    Ok(ProofResult {
        initial_loss,
        final_loss,
        loss_decreased: final_loss < initial_loss,
        loss_trajectory,
        model_hash,
        expected_hash,
        hash_matches,
        steps_completed,
    })
}
```

### 数据结构

**ProofResult** (来自 `src/proof.rs`):
```rust
pub struct ProofResult {
    pub initial_loss: f64,           // 初始损失
    pub final_loss: f64,             // 最终损失
    pub loss_decreased: bool,        // 损失是否下降
    pub loss_trajectory: Vec<f64>,   // 损失轨迹
    pub model_hash: String,          // 模型权重 SHA-256
    pub expected_hash: Option<String>, // 预期哈希
    pub hash_matches: Option<bool>,  // 哈希是否匹配
    pub steps_completed: usize,      // 完成步数
}
```

**Proof 常量**:
```rust
pub const N_PROOF_STEPS: usize = 50;        // 证明步数
pub const PROOF_SEED: u64 = 42;             // 数据集种子
pub const MODEL_SEED: i64 = 0;              // 模型种子
pub const PROOF_BATCH_SIZE: usize = 4;      // 批次大小
pub const PROOF_DATASET_SIZE: usize = 200;  // 数据集大小
const EXPECTED_HASH_FILE: &str = "expected_proof.sha256";
```

**证明配置** (`proof_config()`):
```rust
pub fn proof_config() -> TrainingConfig {
    let mut cfg = TrainingConfig::default();
    // 最小化配置以加速证明
    cfg.num_subcarriers = 16;
    cfg.native_subcarriers = 16;
    cfg.window_frames = 4;
    cfg.num_antennas_tx = 2;
    cfg.num_antennas_rx = 2;
    cfg.heatmap_size = 16;
    cfg.backbone_channels = 64;
    cfg.batch_size = PROOF_BATCH_SIZE;
    cfg.lambda_kp = 1.0;  // 仅关键点损失
    cfg.lambda_dp = 0.0;
    cfg.lambda_tr = 0.0;
    cfg
}
```

### 模型哈希计算

```rust
pub fn hash_model_weights(model: &WiFiDensePoseModel) -> String {
    let vs = model.var_store();
    let mut hasher = Sha256::new();
    
    // 按名称排序确保确定性顺序
    let vars = vs.variables();
    let mut named: Vec<(String, Tensor)> = vars.into_iter().collect();
    named.sort_by(|a, b| a.0.cmp(&b.0));
    
    for (name, tensor) in &named {
        // 名称作为长度前缀字节串
        let name_bytes = name.as_bytes();
        hasher.update((name_bytes.len() as u32).to_le_bytes());
        hasher.update(name_bytes);
        
        // 张量值作为小端 f32 字节
        let flat = tensor.flatten(0, -1).to_kind(Kind::Float).to_device(Device::Cpu);
        let values: Vec<f32> = Vec::<f32>::from(&flat);
        let mut buf = vec![0u8; values.len() * 4];
        for (i, v) in values.iter().enumerate() {
            buf[i * 4..(i + 1) * 4].copy_from_slice(&v.to_le_bytes());
        }
        hasher.update(&buf);
    }
    
    format!("{:x}", hasher.finalize())
}
```

## 关键代码路径与文件引用

### 被测试代码
- **`src/proof.rs`**: 证明模块实现
  - `run_proof` - 运行证明
  - `generate_expected_hash` - 生成预期哈希
  - `hash_model_weights` - 计算模型哈希
  - `load_expected_hash` - 加载预期哈希
  - `save_expected_hash` - 保存预期哈希
  - `proof_config` - 证明配置
  - `verify_checkpoint_dir` - 检查点目录验证
  - `ProofResult` - 证明结果结构

### 测试结构
```rust
#[cfg(feature = "tch-backend")]
mod tch_proof_tests {
    use tempfile::TempDir;
    use wifi_densepose_train::proof;
    
    // 所有测试...
}
```

### 相关文件
```
wifi-densepose-train/
├── src/
│   ├── proof.rs         # 证明模块实现
│   ├── lib.rs           # 条件编译导出
│   └── bin/
│       └── verify_training.rs  # 证明可执行文件
└── tests/
    ├── test_proof.rs    # 本文件
    └── ...
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `tch` | PyTorch 后端，模型训练和哈希计算 |
| `tempfile` | 临时目录创建 |
| `sha2` | SHA-256 哈希计算 |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `wifi_densepose_train::proof` | 被测试的证明函数 |
| `wifi_densepose_train::config::TrainingConfig` | 配置结构 |
| `wifi_densepose_train::dataset::SyntheticCsiDataset` | 合成数据集 |
| `wifi_densepose_train::model::WiFiDensePoseModel` | 模型结构 |
| `wifi_densepose_train::losses::*` | 损失函数 |
| `wifi_densepose_train::trainer::make_batches` | 批次创建 |

### 信任终止开关 (Trust Kill Switch)
```bash
# 运行证明验证
$ cargo run --bin verify-training

# 退出码:
# 0 = PASS (损失下降且哈希匹配)
# 1 = FAIL (损失未下降或哈希不匹配)
# 2 = SKIP (无预期哈希文件可比较)
```

## 风险、边界与改进建议

### 潜在风险

1. **tch 后端依赖**
   - 风险: 需要 LibTorch，CI 配置复杂
   - 缓解: 条件编译，无后端时跳过测试

2. **哈希平台依赖性**
   - 风险: 不同平台（x86 vs ARM）可能产生不同哈希
   - 缓解: 使用 CPU 设备，小端字节序

3. **浮点非确定性**
   - 风险: 某些操作（如卷积）可能在不同运行间有微小差异
   - 缓解: 使用简单模型配置，固定所有种子

4. **测试被忽略**
   - 风险: 三个核心测试被 `#[ignore]`，可能遗漏回归
   - 缓解: 定期运行忽略测试，实现后取消忽略

### 边界情况

1. **预期哈希文件不存在**
   - 处理: `load_expected_hash` 返回 `Ok(None)`
   - 结果: `hash_matches = None`，`is_skip() = true`

2. **证明目录权限问题**
   - 未测试: 只读文件系统或无写权限场景

3. **模型权重为空**
   - 风险: 空模型哈希可能产生冲突
   - 缓解: 模型初始化后至少有一次前向传播

4. **损失 NaN**
   - 未测试: 训练过程中损失变为 NaN 的情况

### 改进建议

1. **取消忽略核心测试**
   ```rust
   // 当 run_proof 和 generate_expected_hash 实现后
   // 移除 #[ignore = "..."]
   ```

2. **增加损失下降幅度验证**
   ```rust
   #[test]
   fn proof_loss_decreases_significantly() {
       // 验证损失下降超过阈值（如 50%）
   }
   ```

3. **增加多平台哈希一致性测试**
   ```rust
   #[test]
   fn proof_hash_consistent_across_platforms() {
       // 验证已知输入产生预期哈希
   }
   ```

4. **增加恢复测试**
   ```rust
   #[test]
   fn proof_resumes_from_checkpoint() {
       // 验证从中断点恢复后哈希一致
   }
   ```

5. **增加性能基准**
   ```rust
   #[bench]
   fn bench_proof_runtime(b: &mut Bencher) {
       // 确保证明运行时间可接受（< 30 秒）
   }
   ```

6. **增加内存使用验证**
   ```rust
   #[test]
   fn proof_memory_usage_bounded() {
       // 验证证明运行时内存使用有界
   }
   ```

### 测试覆盖率分析

| 功能 | 覆盖率 | 备注 |
|------|--------|------|
| verify_checkpoint_dir | 100% | 所有分支已覆盖 |
| run_proof (预期) | 0% | 测试被忽略，待实现 |
| generate_expected_hash (预期) | 0% | 测试被忽略，待实现 |
| hash_model_weights (预期) | 0% | 测试被忽略，待实现 |
| 文件系统工作流 | 80% | 基本场景已覆盖 |

### 相关文档
- `src/proof.rs` - 证明模块实现
- `src/bin/verify_training.rs` - 证明可执行文件
- `CLAUDE.md` - 项目架构文档中的确定性训练证明章节
