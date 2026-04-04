# trainer.rs 研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/trainer.rs`
- **大小**: 49,742 bytes
- **所属模块**: wifi-densepose-sensing-server
- **关联 ADR**: ADR-023 (Phase 4)

---

## 1. 场景与职责

### 1.1 核心定位
`trainer.rs` 是 WiFi DensePose 系统的**训练循环核心**，实现了完整的 6 项复合损失函数训练管道，支持：
- 监督学习（有姿态标签）
- 自监督预训练（SimCLR 对比学习）
- EWC++ 正则化（防止灾难性遗忘）

### 1.2 架构位置
```
┌─────────────────────────────────────────────────────────────────────┐
│                      Training Pipeline                               │
│                                                                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐  │
│  │   Dataset    │───▶│   Trainer    │───▶│  Graph Transformer   │  │
│  │   Loader     │    │   (trainer)  │    │  (graph_transformer) │  │
│  └──────────────┘    └──────────────┘    └──────────────────────┘  │
│         │                   │                                          │
│         ▼                   ▼                                          │
│  ┌──────────────┐    ┌──────────────┐                                 │
│  │  CSI Windows │    │  6-Term Loss │                                 │
│  │  Pose Labels │    │  SGD + EWC++ │                                 │
│  └──────────────┘    └──────────────┘                                 │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 主要职责
1. **复合损失计算**: 6 项监督损失 + 1 项对比损失
2. **优化器管理**: SGD with Momentum + 权重衰减
3. **学习率调度**: Warmup + Cosine Annealing
4. **验证指标**: PCK (Percentage of Correct Keypoints)、OKS (Object Keypoint Similarity)
5. **自监督预训练**: SimCLR 风格的对比学习
6. **持续学习**: EWC++ 防止预训练知识遗忘

---

## 2. 功能点目的

### 2.1 6 项复合损失函数

```rust
pub struct LossComponents {
    pub keypoint: f32,      // 关键点 MSE
    pub body_part: f32,     // 身体部位分类交叉熵
    pub uv: f32,            // UV 坐标 L1 回归
    pub temporal: f32,      // 时序一致性
    pub edge: f32,          // 骨骼边长约束
    pub symmetry: f32,      // 左右对称性
    pub contrastive: f32,   // 对比学习 (InfoNCE)
}
```

#### 各项损失设计目的

| 损失项 | 公式/实现 | 目的 |
|--------|-----------|------|
| `keypoint_mse` | Σ((p-t)²)/n | 精确回归关键点坐标 |
| `body_part_cross_entropy` | -Σ(log(softmax(logits))) | 识别身体部位类别 |
| `uv_regression_loss` | Σ\|p-t\|/n | DensePose UV 贴图坐标回归 |
| `temporal_consistency_loss` | Σ((c-p)²)/n | 抑制帧间抖动 |
| `graph_edge_loss` | Σ((d-d₀)²)/n | 保持骨骼长度合理性 |
| `symmetry_loss` | Σ((ld-rd)²)/n | 约束左右肢体对称 |

**默认权重**:
```rust
LossWeights {
    keypoint: 1.0, body_part: 0.5, uv: 0.5,
    temporal: 0.1, edge: 0.2, symmetry: 0.1,
    contrastive: 0.0,  // 预训练时启用
}
```

### 2.2 学习率调度策略

#### Cosine Annealing
```rust
lr = min_lr + (initial_lr - min_lr) * (1 + cos(π * progress)) / 2
```
**目的**: 平滑衰减学习率，避免震荡

#### Warmup + Cosine
```rust
// Warmup 阶段 (线性增长)
if step < warmup_steps {
    lr = initial_lr * (step / warmup_steps)
}
// Cosine 衰减阶段
else {
    lr = cosine_decay(step - warmup_steps)
}
```
**目的**: 训练初期稳定梯度，防止早期发散

### 2.3 自监督预训练 (SimCLR)

```rust
pub fn pretrain_epoch(
    &mut self,
    csi_windows: &[Vec<Vec<f32>>],  // 仅 CSI，无需姿态标签
    augmenter: &CsiAugmenter,
    projection: &mut ProjectionHead,
    temperature: f32,
    epoch: usize,
) -> f32
```

**流程**:
1. 对每个 CSI 窗口生成两个增强视图 (view_a, view_b)
2. 通过 Transformer 提取身体部位特征
3. Mean-pooling 得到帧级嵌入
4. 通过 ProjectionHead 投影到对比空间
5. 计算 InfoNCE 损失

**数据增强策略** (`CsiAugmenter`):
- 时序抖动 (±2 帧)
- 子载波掩码 (15% 随机置零)
- 高斯噪声 (σ=0.05)
- 相位旋转 (±π/4)
- 幅度缩放 (0.8-1.2x)

### 2.4 EWC++ 持续学习

**目的**: 预训练后微调时，防止遗忘预训练学到的特征结构

```rust
pub fn consolidate_pretrained(&mut self) {
    let mut ewc = EwcRegularizer::new(5000.0, 0.99);
    // 计算 Fisher 信息矩阵对角线
    let fisher = EwcRegularizer::compute_fisher(&current_params, loss_fn, 1);
    ewc.update_fisher(&fisher);
    ewc.consolidate(&current_params);  // 设置参考点
    self.embedding_ewc = Some(ewc);
}
```

**EWC 惩罚项**:
```
L_ewc = 0.5 * λ * Σ F_i * (θ_i - θ_i*)²
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### Trainer 结构
```rust
pub struct Trainer {
    config: TrainerConfig,
    optimizer: SgdOptimizer,
    scheduler: WarmupCosineScheduler,
    params: Vec<f32>,           // 展平参数
    history: Vec<EpochStats>,   // 训练历史
    best_val_loss: f32,
    best_epoch: usize,
    best_params: Vec<f32>,      // 最佳参数快照
    transformer: Option<CsiToPoseTransformer>,
    transformer_config: Option<TransformerConfig>,
    embedding_ewc: Option<EwcRegularizer>,  // EWC++
}
```

#### 训练配置
```rust
pub struct TrainerConfig {
    pub epochs: usize,              // 默认 100
    pub batch_size: usize,          // 默认 32
    pub lr: f32,                    // 默认 0.01
    pub momentum: f32,              // 默认 0.9
    pub weight_decay: f32,          // 默认 1e-4
    pub warmup_epochs: usize,       // 默认 5
    pub min_lr: f32,                // 默认 1e-6
    pub early_stop_patience: usize, // 默认 10
    pub checkpoint_every: usize,    // 默认 10
    pub loss_weights: LossWeights,
    pub contrastive_loss_weight: f32,   // 默认 0.0
    pub pretrain_temperature: f32,      // 默认 0.07
}
```

### 3.2 SGD 优化器实现

```rust
pub struct SgdOptimizer {
    lr: f32,
    momentum: f32,
    weight_decay: f32,
    velocity: Vec<f32>,  // 动量累积
}

// 更新规则: v = μ*v + g + wd*θ; θ = θ - lr*v
pub fn step(&mut self, params: &mut [f32], gradients: &[f32]) {
    for i in 0..params.len() {
        let g = gradients[i] + self.weight_decay * params[i];
        self.velocity[i] = self.momentum * self.velocity[i] + g;
        params[i] -= self.lr * self.velocity[i];
    }
}
```

### 3.3 数值梯度估计

**中央差分法**:
```rust
pub fn estimate_gradient(f: impl Fn(&[f32]) -> f32, params: &[f32], eps: f32) -> Vec<f32> {
    let mut grad = vec![0.0f32; params.len()];
    for i in 0..params.len() {
        let mut p_plus = params.to_vec();
        let mut p_minus = params.to_vec();
        p_plus[i] += eps;
        p_minus[i] -= eps;
        grad[i] = (f(&p_plus) - f(&p_minus)) / (2.0 * eps);
    }
    grad
}
```

**复杂度**: O(n_params) 函数评估

### 3.4 验证指标计算

#### PCK (Percentage of Correct Keypoints)
```rust
pub fn pck_at_threshold(pred: &[(f32, f32, f32)], target: &[(f32, f32, f32)], thr: f32) -> f32 {
    // 计算在阈值 thr 内正确的关键点比例
    let correct = pred.iter().zip(target.iter())
        .filter(|(p, t)| {
            let d = ((p.0 - t.0).powi(2) + (p.1 - t.1).powi(2)).sqrt();
            d <= thr && t.2 > 0.0  // 只计算可见关键点
        })
        .count();
    correct as f32 / total_visible as f32
}
```

#### OKS (Object Keypoint Similarity)
```rust
pub fn oks_single(pred: &[(f32, f32, f32)], target: &[(f32, f32, f32)], sigmas: &[f32], area: f32) -> f32 {
    // 基于 COCO 标准的关键点相似度
    // 考虑不同关键点的标注难度 (sigmas)
    let var = 2.0 * sigmas[i] * sigmas[i] * area;
    let d_sq = (pred[i].0 - target[i].0).powi(2) + (pred[i].1 - target[i].1).powi(2);
    similarity += (-d_sq / (2.0 * var)).exp();
}
```

**COCO 关键点 sigmas**:
```rust
pub const COCO_KEYPOINT_SIGMAS: [f32; 17] = [
    0.026, 0.025, 0.025, 0.035, 0.035,  // 面部
    0.079, 0.079, 0.072, 0.072, 0.062, 0.062,  // 上半身
    0.107, 0.107, 0.087, 0.087, 0.089, 0.089,  // 下半身
];
```

### 3.5 训练循环流程

```rust
pub fn run_training(&mut self, train: &[TrainingSample], val: &[TrainingSample]) -> TrainingResult {
    for epoch in 0..self.config.epochs {
        // 1. 训练一个 epoch
        let mut stats = self.train_epoch(train);
        
        // 2. 验证集评估
        let val_loss = self.evaluate_validation(val);
        stats.val_loss = val_loss;
        
        // 3. 计算验证指标
        let (pck, oks) = self.evaluate_metrics(val);
        stats.pck_02 = pck;
        stats.oks_map = oks;
        
        // 4. 早停检查
        if val_loss < self.best_val_loss {
            self.best_val_loss = val_loss;
            self.best_params = self.params.clone();
            self.epochs_without_improvement = 0;
        } else {
            self.epochs_without_improvement += 1;
        }
        
        if self.should_stop() { break; }
    }
    
    // 恢复最佳参数
    self.params = self.best_params.clone();
    self.sync_transformer_weights();
}
```

### 3.6 检查点机制

```rust
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
pub struct Checkpoint {
    pub epoch: usize,
    pub params: Vec<f32>,
    pub optimizer_state: Vec<f32>,
    pub best_loss: f32,
    pub metrics: EpochStatsSerializable,
}

impl Checkpoint {
    pub fn save_to_file(&self, path: &Path) -> std::io::Result<()> {
        let json = serde_json::to_string_pretty(self)?;
        std::fs::write(path, json)
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 文件 | 用途 |
|------|------|
| `graph_transformer.rs` | `CsiToPoseTransformer`, `TransformerConfig` |
| `embedding.rs` | `CsiAugmenter`, `ProjectionHead`, `info_nce_loss` |
| `dataset.rs` | `TrainingSample` (数据集格式) |
| `sona.rs` | `EwcRegularizer` (EWC++ 实现) |

### 4.2 关键函数调用链

#### 监督训练路径
```
run_training()
├── train_epoch()
│   ├── scheduler.get_lr(epoch)
│   ├── for each batch:
│   │   ├── estimate_gradient(batch_loss)
│   │   ├── clip_gradients(&mut grad, max_norm=1.0)
│   │   └── optimizer.step(&mut params, &grad)
│   └── batch_loss_components_impl()
│       ├── keypoint_mse()
│       ├── body_part_cross_entropy()
│       ├── uv_regression_loss()
│       ├── temporal_consistency_loss()
│       ├── graph_edge_loss()
│       └── symmetry_loss()
└── evaluate_metrics()
    ├── pck_at_threshold()
    └── oks_map()
```

#### 预训练路径
```
pretrain_epoch()
├── for each batch:
│   ├── augmenter.augment_pair()  // 生成增强视图
│   ├── transformer.embed()       // 提取特征
│   ├── mean_pooling()            // 帧级池化
│   ├── projection.forward()      // 投影头
│   └── info_nce_loss()           // 对比损失
└── estimate_gradient() + optimizer.step()
```

### 4.3 类型转换边界
```rust
// dataset.rs → trainer.rs
pub fn from_dataset_sample(ds: &dataset::TrainingSample) -> TrainingSample {
    TrainingSample {
        csi_features: ds.csi_window.clone(),
        target_keypoints: ds.pose_label.keypoints.to_vec(),
        target_body_parts: ds.pose_label.body_parts.iter().map(|bp| bp.part_id).collect(),
        // ...
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 上游依赖
- **Dataset Pipeline** (`dataset.rs`): 提供 `TrainingSample`
- **Graph Transformer** (`graph_transformer.rs`): 提供前向传播和嵌入提取
- **Embedding Module** (`embedding.rs`): 提供对比学习组件

### 5.2 下游使用
- **Training API** (`training_api.rs`): 可能封装训练接口
- **Model Manager** (`model_manager.rs`): 加载训练好的检查点

### 5.3 外部 crate 依赖
```toml
# 隐式依赖 (通过代码分析)
serde = { features = ["derive"] }  # 检查点序列化
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 数值梯度计算开销
**问题**: 中央差分需要 2×n_params 次前向传播
```rust
// 每次梯度估计: O(n_params) 复杂度
for i in 0..params.len() {
    p_plus[i] = params[i] + eps;
    p_minus[i] = params[i] - eps;
    grad[i] = (f(&p_plus) - f(&p_minus)) / (2.0 * eps);
}
```
**影响**: 大模型训练极慢
**建议**: 
- 实现自动微分 (如使用 `autodiff` crate)
- 或实现自定义反向传播

#### 风险 2: 硬编码超参数
```rust
const SYMMETRY_PAIRS: [(usize, usize); 5] = [
    (5, 6), (7, 8), (9, 10), (11, 12), (13, 14)
];
```
**问题**: 对称性对固定为 COCO-17，不支持其他骨架格式
**建议**: 通过配置注入

#### 风险 3: 批处理实现简化
```rust
// 当前: 顺序处理每个样本，累积损失
for sample in batch {
    acc.keypoint += keypoint_mse(...);
}
```
**问题**: 未实现真正的批处理矩阵运算，效率低
**建议**: 使用 ndarray 或 nalgebra 进行批处理

#### 风险 4: 早停策略简单
```rust
pub fn should_stop(&self) -> bool {
    self.epochs_without_improvement >= self.config.early_stop_patience
}
```
**问题**: 未考虑验证损失波动，可能过早停止
**建议**: 实现平滑早停 (如验证损失 3 次不下降才停止)

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 空训练集 | `train_epoch` 返回默认 `EpochStats` |
| 空验证集 | `val_loss = train_loss` |
| 单一样本批次 | 正常处理，但梯度估计噪声大 |
| 参数不匹配 | `predict_keypoints` 回退到简化模式 |

### 6.3 改进建议

#### 建议 1: 实现真正的反向传播
```rust
// 当前: 数值梯度
let grad = estimate_gradient(loss_fn, &params, 1e-4);

// 建议: 解析梯度 (需实现每个操作的 backward)
let grad = transformer.backward(&loss);
```

#### 建议 2: 混合精度训练
```rust
pub struct Trainer {
    // 使用 f16 存储参数，f32 计算
    params_fp16: Vec<f16>,
    master_params_fp32: Vec<f32>,
}
```

#### 建议 3: 学习率预热改进
```rust
// 当前: 线性 warmup
// 建议: 支持多种 warmup 策略
pub enum WarmupStrategy {
    Linear,
    Exponential,
    Polynomial(u32),  // 多项式次数
}
```

#### 建议 4: 分布式训练支持
```rust
pub struct DistributedTrainer {
    rank: usize,
    world_size: usize,
    // 梯度聚合
}
```

#### 建议 5: 更丰富的日志和可视化
```rust
pub struct TrainingLogger {
    pub tensorboard_writer: Option<SummaryWriter>,
    pub wandb_run: Option<WandbRun>,
}
```

#### 建议 6: 模型压缩集成
```rust
// 训练后量化
pub fn quantize_model(&mut self, bits: u8) {
    // INT8 量化支持
}
```

### 6.4 测试覆盖分析

当前测试覆盖:
- ✅ 各项损失函数正确性
- ✅ 学习率调度器
- ✅ SGD 优化器收敛
- ✅ 梯度裁剪
- ✅ 早停机制
- ✅ 检查点序列化
- ✅ Transformer 集成训练
- ✅ 预训练 epoch
- ✅ EWC++ 正则化

建议补充:
- 大规模数据集训练测试
- 数值稳定性测试 (梯度爆炸/消失)
- 多 GPU 训练测试 (如果实现)
- 长时间训练稳定性测试

---

## 7. 相关 ADR 引用

- **ADR-023**: WiFi DensePose 训练管道 (Phase 4)
- **ADR-024**: 对比嵌入模型
- **ADR-029**: Project RuvSense
- **ADR-030/032a**: 高级感知功能

---

## 8. 数学符号参考

| 符号 | 含义 |
|------|------|
| θ | 模型参数 |
| θ* | EWC 参考参数 |
| F | Fisher 信息矩阵对角线 |
| λ | EWC 正则化强度 (默认 5000) |
| μ | SGD 动量 (默认 0.9) |
| wd | 权重衰减 (默认 1e-4) |
| τ | InfoNCE 温度 (默认 0.07) |
| σᵢ | COCO 关键点难度系数 |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
