# proof.rs 深度研究文档

## 1. 场景与职责

`proof.rs` 实现了 WiFi-DensePose 训练流水线的**确定性证明协议 (Deterministic Training Proof)**，这是 ADR-031 规范中的关键组件。其核心目标是：

- **可复现性验证**：确保训练过程在不同运行、不同机器上产生完全一致的结果
- **回归检测**：通过哈希比较快速识别代码变更或非确定性引入
- **CI/CD 集成**：作为自动化测试的一部分验证训练管道的完整性

该模块通过固定种子、确定性数据生成和权重哈希，构建了一个"信任开关"机制——当哈希匹配时证明训练管道可信，不匹配时提示检查代码变更。

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 |
|------|------|
| `run_proof()` | 执行完整的证明验证流程，返回包含损失轨迹和哈希的结果 |
| `generate_expected_hash()` | 生成基准哈希值并保存到文件，用于后续比较 |
| `hash_model_weights()` | 计算模型所有权重的 SHA-256 哈希（确定性顺序） |
| `proof_config()` | 构建最小化配置，确保证明运行快速完成 |

### 2.2 证明协议流程

```
1. 设置固定种子 (MODEL_SEED=0)
2. 创建合成数据集 (PROOF_SEED=42)
3. 初始化模型 → 运行 N_PROOF_STEPS=50 次前向+反向
4. 验证损失下降 (final_loss < initial_loss)
5. 计算所有权重的 SHA-256 哈希
6. 与 expected_proof.sha256 文件中的预期哈希比较
7. 返回 ProofResult（含通过/失败/跳过状态）
```

### 2.3 关键常量定义

```rust
pub const N_PROOF_STEPS: usize = 50;      // 证明运行的训练步数
pub const PROOF_SEED: u64 = 42;           // 数据集生成种子
pub const MODEL_SEED: i64 = 0;            // 模型初始化种子
pub const PROOF_BATCH_SIZE: usize = 4;    // 批次大小
pub const PROOF_DATASET_SIZE: usize = 200; // 合成数据集样本数
```

## 3. 具体技术实现

### 3.1 确定性保证机制

**种子控制链**：
- `tch::manual_seed(MODEL_SEED)` → 控制 PyTorch 后端随机性
- `PROOF_SEED` → 控制 `SyntheticCsiDataset` 的确定性数据生成
- `shuffle_seed` → 传递给 `make_batches(..., false, PROOF_SEED, ...)` 确保批次顺序固定

**关键代码路径**（行112-145）：
```rust
pub fn run_proof(proof_dir: &Path) -> Result<ProofResult, Box<dyn std::error::Error>> {
    tch::manual_seed(MODEL_SEED);  // 固定 PyTorch 种子
    let cfg = proof_config();
    let model = WiFiDensePoseModel::new(&cfg, device);
    // ...
    let all_batches = make_batches(&dataset, PROOF_BATCH_SIZE, false, PROOF_SEED, device);
}
```

### 3.2 权重哈希算法

**确定性哈希流程**（行234-262）：

1. **变量排序**：按变量名字母顺序排序，消除遍历顺序不确定性
2. **名称编码**：将参数名作为长度前缀的字节串编码（参数重命名会改变哈希）
3. **数值序列化**：将张量展平为 little-endian f32 字节序列
4. **SHA-256 计算**：对拼接后的字节流计算哈希

```rust
pub fn hash_model_weights(model: &WiFiDensePoseModel) -> String {
    let vs = model.var_store();
    let mut hasher = Sha256::new();
    
    let vars = vs.variables();
    let mut named: Vec<(String, Tensor)> = vars.into_iter().collect();
    named.sort_by(|a, b| a.0.cmp(&b.0));  // 确定性排序
    
    for (name, tensor) in &named {
        // 名称编码：长度前缀 + UTF-8 字节
        let name_bytes = name.as_bytes();
        hasher.update((name_bytes.len() as u32).to_le_bytes());
        hasher.update(name_bytes);
        
        // 数值编码：little-endian f32
        let flat: Tensor = tensor.flatten(0, -1).to_kind(Kind::Float).to_device(Device::Cpu);
        let values: Vec<f32> = Vec::<f32>::from(&flat);
        // ... 字节转换
    }
    format!("{:x}", hasher.finalize())
}
```

### 3.3 证明配置策略

`proof_config()` 构建最小化配置以加速证明运行（行303-344）：

| 参数 | 证明值 | 默认值 | 优化目的 |
|------|--------|--------|----------|
| `num_subcarriers` | 16 | 56 | 减少输入维度 |
| `window_frames` | 4 | 100 | 减少时间维度 |
| `num_antennas_tx/rx` | 2 | 3 | 减少天线数 |
| `backbone_channels` | 64 | 256 | 减少模型容量 |
| `heatmap_size` | 16 | 56 | 减少输出分辨率 |
| `lambda_dp`, `lambda_tr` | 0.0 | 0.6/0.1 | 仅使用关键点损失 |

### 3.4 数据结构

**ProofResult**（行60-79）：
```rust
pub struct ProofResult {
    pub initial_loss: f64,           // 初始损失值
    pub final_loss: f64,             // 最终损失值
    pub loss_decreased: bool,        // 损失是否下降
    pub loss_trajectory: Vec<f64>,   // 每步损失轨迹
    pub model_hash: String,          // 计算得到的哈希
    pub expected_hash: Option<String>, // 文件中的预期哈希
    pub hash_matches: Option<bool>,  // 哈希是否匹配
    pub steps_completed: usize,      // 完成的步数
}
```

**状态判断方法**（行81-97）：
- `is_pass()`：损失下降 AND（哈希匹配 OR 无预期哈希）
- `is_fail()`：损失未下降 OR 哈希不匹配
- `is_skip()`：无预期哈希文件（首次运行）

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

```
proof.rs
├── 使用 crate::config::TrainingConfig
├── 使用 crate::dataset::{CsiDataset, SyntheticCsiDataset, SyntheticConfig}
├── 使用 crate::losses::{generate_target_heatmaps, LossWeights, WiFiDensePoseLoss}
├── 使用 crate::model::WiFiDensePoseModel
└── 使用 crate::trainer::make_batches
```

### 4.2 外部依赖

| crate | 用途 |
|-------|------|
| `sha2` | SHA-256 哈希计算 |
| `tch` | PyTorch Rust 绑定（张量操作） |
| `ndarray` | NumPy 风格数组操作 |

### 4.3 关键代码位置

| 功能 | 行号范围 |
|------|----------|
| 常量定义 | 33-53 |
| ProofResult 结构体 | 56-97 |
| run_proof 主函数 | 112-212 |
| generate_expected_hash | 214-227 |
| hash_model_weights | 229-262 |
| 哈希文件 I/O | 264-297 |
| proof_config | 299-344 |
| build_proof_dataset | 350-363 |
| 单元测试 | 369-461 |

## 5. 依赖与外部交互

### 5.1 与 trainer.rs 的交互

`proof.rs` 复用 `trainer.rs` 的核心组件：
- `make_batches()`：批次构建函数（确定性 shuffle 关闭）
- 相同的训练循环逻辑（forward → loss → backward → step）

差异点：
| 方面 | proof.rs | trainer.rs |
|------|----------|------------|
| 数据集 | SyntheticCsiDataset | 真实数据集 |
| Shuffle | 关闭（false） | 开启（true） |
| 步数 | 固定 50 步 | 完整 epoch |
| 验证 | 无 | 有 |
| 检查点 | 无 | 有 |

### 5.2 与 model.rs 的交互

通过 `WiFiDensePoseModel` 的以下方法：
- `WiFiDensePoseModel::new(&cfg, device)`：构建模型
- `model.forward_train(amp, ph)`：训练模式前向
- `model.var_store()`：获取 VarStore 用于哈希

### 5.3 与 dataset.rs 的交互

使用 `SyntheticCsiDataset` 的确定性特性：
- 无随机数生成器
- 样本值完全由索引通过解析公式计算
- 相同的 `(idx, config)` 组合始终产生相同数据

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **浮点确定性** | 不同 CPU/GPU 架构可能产生微小浮点差异 | 哈希跨平台不匹配 |
| **tch 版本** | PyTorch 版本更新可能改变数值行为 | 哈希失效 |
| **并行性** | 多线程/多进程可能引入非确定性 | 哈希不稳定 |
| **硬件差异** | CPU vs GPU 计算路径不同 | 哈希不一致 |

### 6.2 边界条件

1. **首次运行**：无 `expected_proof.sha256` 文件时返回 `is_skip()` 状态
2. **损失不下降**：可能表明学习率过大或模型初始化问题
3. **哈希不匹配**：可能原因包括：
   - 代码逻辑变更
   - 依赖版本更新
   - 编译器/硬件差异
   - 非确定性引入

### 6.3 改进建议

**高优先级**：
1. **跨平台哈希容差**：考虑允许微小数值差异（如使用相对容差比较）
2. **硬件特定基准**：为 CPU/CUDA 分别存储预期哈希
3. **版本锁定**：在哈希文件中记录 tch/PyTorch 版本

**中优先级**：
4. **增量证明**：支持仅验证部分层或参数的哈希
5. **可视化报告**：生成 HTML/Markdown 格式的证明报告
6. **并行证明**：支持多种子并行验证以提高置信度

**低优先级**：
7. **区块链锚定**：将证明哈希提交到区块链实现不可篡改的时间证明
8. **差分分析**：哈希不匹配时输出差异层的详细对比

### 6.4 测试覆盖

当前测试（369-461行）覆盖：
- ✅ 配置验证
- ✅ 数据集非空检查
- ✅ 哈希文件读写
- ✅ 哈希计算确定性
- ✅ 证明运行结果结构
- ✅ 生成与验证循环

建议补充：
- 跨平台哈希一致性测试
- 浮点边界测试（NaN/Inf 处理）
- 大模型哈希性能测试
