# trainer.rs 深度研究文档

## 1. 场景与职责

`trainer.rs` 是 WiFi DensePose 项目的核心训练模块，实现了 ADR-023 Phase 4 的完整训练流程。该模块负责：

1. **多任务学习**：6 项监督损失 + 1 项对比损失（InfoNCE）的复合损失函数
2. **纯 Rust 实现**：不依赖外部 ML 框架（PyTorch/TensorFlow），所有运算使用 `f32`
3. **两阶段训练**：支持自监督预训练（SimCLR）+ 监督微调
4. **持续学习**：集成 EWC++ 防止灾难性遗忘

该模块与 `graph_transformer.rs`、`embedding.rs`、`dataset.rs`、`sona.rs` 紧密协作，构成完整的训练管道。

---

## 2. 功能点目的

### 2.1 损失函数组件（6+1 项）

| 损失项 | 权重默认 | 用途 |
|--------|----------|------|
| `keypoint` | 1.0 | 关键点 MSE（x, y, confidence） |
| `body_part` | 0.5 | 身体部位分类交叉熵 |
| `uv` | 0.5 | UV 坐标 L1 回归 |
| `temporal` | 0.1 | 时序一致性（帧间跳跃惩罚） |
| `edge` | 0.2 | 图边损失（骨骼长度约束） |
| `symmetry` | 0.1 | 对称性损失（左右肢体对称） |
| `contrastive` | 0.0 | InfoNCE 对比损失（预训练时启用） |

### 2.2 优化器与学习率调度

**SGD with Momentum**：
```rust
v = mu * v + grad + wd * param
param -= lr * v
```

**WarmupCosineScheduler**：
- Warmup 阶段：线性 ramp 从 0 到 initial_lr
- 余弦退火：从 initial_lr 到 min_lr

### 2.3 验证指标

- **PCK@0.2**：Percentage of Correct Keypoints（距离阈值 0.2m）
- **OKS mAP**：Object Keypoint Similarity 平均精度

---

## 3. 具体技术实现

### 3.1 关键流程：train_epoch

```
1. 获取当前学习率（scheduler）
2. 设置优化器学习率
3. 按 batch 迭代：
   a. 创建损失闭包（支持 transformer 和普通模式）
   b. 中心差分梯度估计（epsilon=1e-4）
   c. 梯度裁剪（max_norm=1.0）
   d. SGD 参数更新
   e. 累加各损失组件
4. 平均损失组件
5. 计算验证指标（PCK/OKS）
6. 返回 EpochStats
```

### 3.2 梯度估计（数值微分）

```rust
pub fn estimate_gradient(f: impl Fn(&[f32]) -> f32, params: &[f32], eps: f32) -> Vec<f32> {
    let mut grad = vec![0.0f32; params.len()];
    for i in 0..params.len() {
        let mut p_plus = params.to_vec();
        let mut p_minus = params.to_vec();
        p_plus[i] = params[i] + eps;
        p_minus[i] = params[i] - eps;
        grad[i] = (f(&p_plus) - f(&p_minus)) / (2.0 * eps);
    }
    grad
}
```

**注意**：这是计算密集型的 O(n) 每参数评估，适用于小模型和快速原型，大模型应使用解析梯度。

### 3.3 预训练流程（SimCLR）

```rust
pub fn pretrain_epoch(
    &mut self,
    csi_windows: &[Vec<Vec<f32>>],
    augmenter: &CsiAugmenter,
    projection: &mut ProjectionHead,
    temperature: f32,
    epoch: usize,
) -> f32
```

流程：
1. 对每个 CSI 窗口生成两个增强视图（A/B）
2. 通过 transformer 获取 body_part_features
3. Mean-pool 得到帧嵌入
4. 通过 ProjectionHead
5. 计算 InfoNCE 损失
6. 中心差分梯度估计
7. 分别更新 transformer 和 projection head 参数

### 3.4 EWC++ 集成

```rust
pub fn consolidate_pretrained(&mut self) {
    let mut ewc = EwcRegularizer::new(5000.0, 0.99);
    let fisher = EwcRegularizer::compute_fisher(
        &current_params,
        |p: &[f32]| p.iter().map(|&x| x * x).sum::<f32>(),
        1,
    );
    ewc.update_fisher(&fisher);
    ewc.consolidate(&current_params);
    self.embedding_ewc = Some(ewc);
}
```

EWC 惩罚在后续训练中阻止参数大幅偏离预训练值。

### 3.5 数据结构

**LossComponents**：
```rust
pub struct LossComponents {
    pub keypoint: f32,
    pub body_part: f32,
    pub uv: f32,
    pub temporal: f32,
    pub edge: f32,
    pub symmetry: f32,
    pub contrastive: f32,
}
```

**Checkpoint**：
```rust
pub struct Checkpoint {
    pub epoch: usize,
    pub params: Vec<f32>,
    pub optimizer_state: Vec<f32>,
    pub best_loss: f32,
    pub metrics: EpochStatsSerializable,
}
```

支持 JSON 序列化/反序列化。

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 路径 | 用途 |
|------|------|
| `crate::graph_transformer::{CsiToPoseTransformer, TransformerConfig}` | Transformer 模型 |
| `crate::embedding::{CsiAugmenter, ProjectionHead, info_nce_loss}` | 对比学习组件 |
| `crate::dataset` | 数据集类型 |
| `crate::sona::EwcRegularizer` | 持续学习正则化 |

### 4.2 关键代码行

- **行 58-66**: `keypoint_mse` 实现
- **行 68-84**: `body_part_cross_entropy` 实现（数值稳定 softmax）
- **行 133-137**: `composite_loss` 加权求和
- **行 141-169**: `SgdOptimizer` 实现
- **行 253-265**: `estimate_gradient` 中心差分
- **行 471-518**: `train_epoch` 主训练循环
- **行 582-693**: `pretrain_epoch` 自监督预训练
- **行 822-837**: `consolidate_pretrained` EWC 初始化

---

## 5. 依赖与外部交互

### 5.1 Graph Transformer 集成

```rust
// 创建带 transformer 的 trainer
let transformer = CsiToPoseTransformer::new(tf_config);
let mut trainer = Trainer::with_transformer(config, transformer);

// 训练后同步权重回 transformer
trainer.sync_transformer_weights();
```

### 5.2 数据集转换

```rust
pub fn from_dataset_sample(ds: &dataset::TrainingSample) -> TrainingSample {
    TrainingSample {
        csi_features: ds.csi_window.clone(),
        target_keypoints: ds.pose_label.keypoints.to_vec(),
        target_body_parts: ds.pose_label.body_parts.iter().map(|bp| bp.part_id).collect(),
        target_uv: (tu, tv),
    }
}
```

### 5.3 嵌入模块交互

预训练时与 `ProjectionHead` 联合优化：
```rust
// Combined params: transformer + projection
let mut combined = snap.clone();
combined.extend_from_slice(&proj_flat);

// 损失函数内部分割参数
let t_params = &params[..t_param_count];
let p_params = &params[t_param_count..];
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 严重程度 |
|------|------|----------|
| **数值梯度成本** | 中心差分需要 2n 次前向传播，n=参数数 | 高 |
| **硬编码超参** | 梯度估计 epsilon=1e-4、裁剪阈值 1.0 等未配置化 | 中 |
| **OKS 简化实现** | 使用固定 area=1.0，非标准 COCO 计算 | 中 |
| **边损失未连接** | `graph_edge_loss` 接收 edges/expected 参数但调用处传入空 | 中 |
| **UV 损失占位** | 当前实现为简单偏移，非真实 UV 映射 | 低 |
| **内存效率** | 每 batch 克隆 params 多次，大模型内存压力大 | 中 |

### 6.2 边界条件

1. **空 batch**：返回默认 LossComponents（全 0）
2. **空验证集**：val_loss = train_loss
3. **参数长度不匹配**：predict_keypoints 中通过 `% params.len()` 循环处理
4. **梯度爆炸**：clip_gradients 全局 L2 裁剪（max_norm=1.0）

### 6.3 改进建议

#### 高优先级

1. **解析梯度实现**
   ```rust
   // 当前（数值）
   let mut grad = estimate_gradient(loss_fn, &snap, 1e-4);
   
   // 改进（解析）- 需要 transformer 实现 backward
   let grad = transformer.backward(&loss);
   ```

2. **配置化超参数**
   ```rust
   pub struct GradientConfig {
       pub eps: f32,
       pub clip_norm: f32,
       pub use_analytic: bool,
   }
   ```

3. **边损失完整实现**
   ```rust
   // 当前（行 735-740）edges 参数未使用
   acc.edge += graph_edge_loss(&pred_kp, &[], &[]); // 始终返回 0
   
   // 改进
   const SKELETON_EDGES: [(usize, usize); 12] = [...];
   const EXPECTED_LENGTHS: [f32; 12] = [...];
   acc.edge += graph_edge_loss(&pred_kp, &SKELETON_EDGES, &EXPECTED_LENGTHS);
   ```

#### 中优先级

4. **学习率预热改进**
   ```rust
   // 当前 WarmupCosineScheduler 在 step=0 时返回 0
   // 可能导致初始步骤无更新
   pub fn get_lr(&self, step: usize) -> f32 {
       if step == 0 { return self.initial_lr * 0.01; } // 最小非零值
       // ...
   }
   ```

5. **早停策略增强**
   ```rust
   // 当前仅基于 val_loss
   // 建议增加 PCK/OKS 早停选项
   pub enum EarlyStopMetric { ValLoss, Pck, Oks }
   ```

6. **检查点压缩**
   ```rust
   // 当前 JSON 格式体积大
   // 建议支持二进制格式（如 safetensors 子集）
   pub fn save_to_file_binary(&self, path: &Path) -> io::Result<()>
   ```

#### 低优先级

7. **多 GPU 支持**：当前单线程，可考虑参数分片
8. **混合精度**：f16 训练减少内存（需仔细验证数值稳定性）

### 6.4 测试覆盖

当前测试（行 858-1188）：
- ✅ 各损失函数基础行为
- ✅ SGD 优化器收敛
- ✅ 学习率调度器曲线
- ✅ PCK/OKS 指标计算
- ✅ 梯度裁剪
- ✅ 早停触发
- ✅ 检查点序列化
- ✅ Transformer 集成训练
- ✅ 预训练损失下降
- ✅ EWC++ 惩罚计算

建议增加：
- 大规模数据集（>10k 样本）性能测试
- 数值梯度 vs 解析梯度一致性验证
- 长时间训练（>100 epoch）稳定性
- 不同 batch_size 的收敛行为

### 6.5 性能基准

基于代码结构估算（无外部依赖）：
- 小模型（~1k 参数）：~100 samples/sec（数值梯度）
- 中等模型（~100k 参数）：~1 sample/sec（数值梯度瓶颈）
- 大模型（>1M 参数）：不可行，必须实现解析梯度

**关键瓶颈**：`estimate_gradient` 的 O(n) 前向传播复杂度。
