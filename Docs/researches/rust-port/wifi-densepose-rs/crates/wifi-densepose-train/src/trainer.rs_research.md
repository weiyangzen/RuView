# trainer.rs 深度研究文档

## 1. 场景与职责

`trainer.rs` 实现了 WiFi-DensePose 的**完整训练流水线**，是 `wifi-densepose-train` crate 的核心模块。它负责协调数据加载、模型训练、验证、检查点保存和学习率调度等所有训练相关活动。

### 1.1 核心职责

| 职责 | 描述 |
|------|------|
| **训练循环** | 执行多 epoch 的 mini-batch 训练 |
| **验证评估** | 定期在验证集上评估模型性能 |
| **检查点管理** | 保存最佳模型和最终模型 |
| **学习率调度** | 支持 warmup 和多步衰减 |
| **早停** | 防止过拟合，优化训练效率 |
| **日志记录** | CSV 格式训练历史记录 |
| **确定性保证** | 可复现的训练过程 |

### 1.2 架构定位

```
TrainingConfig
      │
      ▼
Trainer ──► Model (WiFiDensePoseModel)
      │
      ├──► DataLoader ──► CsiDataset
      │
      ├──► Optimizer (AdamW)
      │
      ├──► Loss Function (WiFiDensePoseLoss)
      │
      └──► Metrics (PCK/OKS)
```

## 2. 功能点目的

### 2.1 核心组件

| 组件 | 目的 |
|------|------|
| `Trainer` | 训练流程编排器，管理模型、配置和训练状态 |
| `EpochLog` | 单 epoch 训练日志条目 |
| `TrainResult` | 完整训练运行的结果摘要 |
| `make_batches()` | 构建训练/验证批次（支持确定性 shuffle） |
| `collate()` | 样本聚合为批次张量 |

### 2.2 训练特性

| 特性 | 实现 |
|------|------|
| **Mini-batch 训练** | 可配置批次大小，支持剩余样本处理 |
| **验证循环** | 每 N 个 epoch 验证一次，支持跳过 |
| **最佳检查点** | 基于验证 PCK 保存 Top-K 模型 |
| **学习率 warmup** | 线性预热，避免早期训练不稳定 |
| **多步 LR 衰减** | 在指定 milestone 处衰减学习率 |
| **梯度裁剪** | 防止梯度爆炸 |
| **早停** | 验证指标不改善时提前终止 |
| **CSV 日志** | epoch, train_loss, val_pck, val_oks, lr, duration |

### 2.3 确定性保证

```rust
// 确定性 shuffle 使用 LCG（线性同余生成器）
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

**关键设计**：
- 每 epoch 使用不同种子：`shuffle_seed = config.seed ^ epoch`
- 不依赖 OS 熵源，确保跨平台一致性
- 与 PyTorch 的 shuffle 实现解耦

## 3. 具体技术实现

### 3.1 Trainer 结构

```rust
pub struct Trainer {
    config: TrainingConfig,
    model: WiFiDensePoseModel,
    device: Device,
}

impl Trainer {
    pub fn new(config: TrainingConfig) -> Self {
        let device = if config.use_gpu {
            Device::Cuda(config.gpu_device_id as usize)
        } else {
            Device::Cpu
        };
        tch::manual_seed(config.seed as i64);
        let model = WiFiDensePoseModel::new(&config, device);
        Trainer { config, model, device }
    }
}
```

### 3.2 训练循环

**主训练流程**（行111-347）：
```rust
pub fn train(
    &mut self,
    train_dataset: &dyn CsiDataset,
    val_dataset: &dyn CsiDataset,
) -> Result<TrainResult, TrainError> {
    // 1. 初始化
    let mut opt = nn::AdamW::default()
        .wd(self.config.weight_decay)
        .build(self.model.var_store_mut(), self.config.learning_rate)?;
    
    let loss_fn = WiFiDensePoseLoss::new(LossWeights { ... });
    
    // 2. 训练循环
    for epoch in 1..=self.config.num_epochs {
        // ── LR 调度 ──
        if self.config.lr_milestones.contains(&epoch) {
            current_lr *= self.config.lr_gamma;
            opt.set_lr(current_lr);
        }
        
        // ── Warmup ──
        if epoch <= self.config.warmup_epochs {
            let warmup_lr = self.config.learning_rate * epoch as f64 / self.config.warmup_epochs as f64;
            opt.set_lr(warmup_lr);
        }
        
        // ── 训练批次 ──
        let shuffle_seed = self.config.seed ^ (epoch as u64);
        let batches = make_batches(train_dataset, self.config.batch_size, true, shuffle_seed, self.device);
        
        for (amp_batch, phase_batch, kp_batch, vis_batch) in &batches {
            let output = self.model.forward_train(amp_batch, phase_batch);
            let target_hm = kp_to_heatmap_tensor(kp_batch, vis_batch, self.config.heatmap_size, self.device);
            let vis_mask = (vis_batch.gt(0.0)).to_kind(Kind::Float);
            
            let (total_tensor, loss_out) = loss_fn.forward(
                &output.keypoints, &target_hm, &vis_mask, None, None, None, None, None, None,
            );
            
            opt.zero_grad();
            total_tensor.backward();
            opt.clip_grad_norm(self.config.grad_clip_norm);
            opt.step();
        }
        
        // ── 验证 ──
        if epoch % self.config.val_every_epochs == 0 {
            let metrics = self.evaluate(val_dataset)?;
            
            // ── 保存最佳检查点 ──
            if metrics.pck > best_pck + min_delta {
                best_pck = metrics.pck;
                self.model.save(&ckpt_path)?;
            }
        }
        
        // ── 早停检查 ──
        if patience_counter >= patience {
            break;
        }
    }
    
    // 3. 保存最终模型
    self.model.save(&final_ckpt)?;
}
```

### 3.3 批次构建

**make_batches 实现**（行432-477）：
```rust
pub fn make_batches(
    dataset: &dyn CsiDataset,
    batch_size: usize,
    shuffle: bool,
    seed: u64,
    device: Device,
) -> Vec<(Tensor, Tensor, Tensor, Tensor)> {
    let n = dataset.len();
    
    // 构建索引排列
    let mut indices: Vec<usize> = (0..n).collect();
    if shuffle {
        lcg_shuffle(&mut indices, seed);
    }
    
    // 分批次
    let mut batches = Vec::new();
    let mut cursor = 0;
    while cursor < indices.len() {
        let end = (cursor + batch_size).min(indices.len());
        let batch_indices = &indices[cursor..end];
        
        // 加载样本
        let mut samples: Vec<CsiSample> = Vec::new();
        for &idx in batch_indices {
            if let Ok(s) = dataset.get(idx) { samples.push(s); }
        }
        
        if !samples.is_empty() {
            batches.push(collate(&samples, device));
        }
        cursor = end;
    }
    batches
}
```

### 3.4 样本聚合

**collate 实现**（行507-559）：
```rust
pub fn collate(samples: &[CsiSample], device: Device) -> (Tensor, Tensor, Tensor, Tensor) {
    let b = samples.len();
    let (t, n_tx, n_rx, n_sub) = // 从第一个样本获取形状
    let flat_ant = t * n_tx * n_rx;
    let num_kp = samples[0].keypoints.shape()[0];
    
    // 分配主机缓冲区
    let mut amp_data = vec![0.0_f32; b * flat_ant * n_sub];
    let mut ph_data = vec![0.0_f32; b * flat_ant * n_sub];
    let mut kp_data = vec![0.0_f32; b * num_kp * 2];
    let mut vis_data = vec![0.0_f32; b * num_kp];
    
    // 填充数据
    for (bi, sample) in samples.iter().enumerate() {
        // 幅度/相位: [T, n_tx, n_rx, n_sub] → flatten
        amp_data[bi * stride..(bi + 1) * stride].copy_from_slice(&amp_flat);
        
        // 关键点: [17, 2] → flatten
        for j in 0..num_kp {
            kp_data[bi * kp_stride + j * 2] = sample.keypoints[[j, 0]];
            kp_data[bi * kp_stride + j * 2 + 1] = sample.keypoints[[j, 1]];
            vis_data[bi * num_kp + j] = sample.keypoint_visibility[j];
        }
    }
    
    // 转换为张量并移至设备
    let amp_t = Tensor::from_slice(&amp_data).reshape([..., flat_ant as i64, n_sub as i64]).to_device(device);
    // ... 相位、关键点、可见性
    
    (amp_t, ph_t, kp_t, vis_t)
}
```

**输出张量形状**：
- `amplitude`: `[B, T*n_tx*n_rx, n_sub]`
- `phase`: `[B, T*n_tx*n_rx, n_sub]`
- `keypoints`: `[B, 17, 2]`
- `visibility`: `[B, 17]`

### 3.5 验证评估

**evaluate 实现**（行353-387）：
```rust
pub fn evaluate(&self, dataset: &dyn CsiDataset) -> Result<MetricsResult, TrainError> {
    let mut acc = MetricsAccumulator::default_threshold();
    
    let batches = make_batches(dataset, self.config.batch_size, false, self.config.seed, self.device);
    
    for (amp_batch, phase_batch, kp_batch, vis_batch) in &batches {
        let output = self.model.forward_inference(amp_batch, phase_batch);
        
        // 从热图提取关键点坐标
        let pred_kps = heatmap_to_keypoints(&output.keypoints);
        
        // 转换为 ndarray 并更新指标
        for b in 0..batch_size {
            let pred_kp_np = extract_kp_ndarray(&pred_kps, b);
            let gt_kp_np = extract_kp_ndarray(kp_batch, b);
            let vis_np = extract_vis_ndarray(vis_batch, b);
            acc.update(&pred_kp_np, &gt_kp_np, &vis_np);
        }
    }
    
    acc.finalize().ok_or(TrainError::EmptyDataset)
}
```

### 3.6 热图处理

**关键点热图生成**（行568-602）：
```rust
fn kp_to_heatmap_tensor(
    kp_tensor: &Tensor,
    vis_tensor: &Tensor,
    heatmap_size: usize,
    device: Device,
) -> Tensor {
    // 转换为 ndarray 处理
    let kp_vec: Vec<f32> = Vec::<f64>::from(kp_tensor.to_kind(Kind::Double).flatten(0, -1))
        .iter().map(|&x| x as f32).collect();
    let vis_vec: Vec<f32> = Vec::<f64>::from(vis_tensor.to_kind(Kind::Double).flatten(0, -1))
        .iter().map(|&x| x as f32).collect();
    
    let kp_nd = ndarray::Array3::from_shape_vec((b, num_kp, 2), kp_vec).unwrap();
    let vis_nd = ndarray::Array2::from_shape_vec((b, num_kp), vis_vec).unwrap();
    
    // 使用 losses 模块生成高斯热图
    let hm_nd = generate_target_heatmaps(&kp_nd, &vis_nd, heatmap_size, 2.0);
    
    // 转回 Tensor
    Tensor::from_slice(&flat).reshape([b as i64, num_kp as i64, heatmap_size as i64, heatmap_size as i64])
        .to_device(device)
}
```

**热图转关键点**（行608-627）：
```rust
fn heatmap_to_keypoints(heatmaps: &Tensor) -> Tensor {
    let (batch, num_kp, h, w) = ...;
    
    // 展平空间维度 [B, 17, H*W]
    let flat = heatmaps.reshape([batch, num_kp, h * w]);
    
    // 每个关节取 argmax
    let arg = flat.argmax(-1, false);  // [B, 17]
    
    // 解码为 (row, col)
    let row = (&arg / w).to_kind(Kind::Float);
    let col = (&arg % w).to_kind(Kind::Float);
    
    // 归一化到 [0, 1]
    let x = col / (w - 1) as f64;
    let y = row / (h - 1) as f64;
    
    Tensor::stack(&[x, y], -1)  // [B, 17, 2]
}
```

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
trainer.rs
├── EpochLog (struct)              // 行40-56
├── TrainResult (struct)           // 行59-71
├── Trainer (struct)               // 行81-85
│   ├── new()                      // 行91-102
│   ├── train()                    // 行111-347
│   ├── evaluate()                 // 行353-387
│   ├── save_checkpoint()          // 行390-397
│   └── load_checkpoint()          // 行400-420
├── make_batches()                 // 行432-477
├── lcg_shuffle()                  // 行483-498
├── collate()                      // 行507-559
├── kp_to_heatmap_tensor()         // 行568-602
├── heatmap_to_keypoints()         // 行608-627
├── extract_kp_ndarray()           // 行632-638
├── extract_vis_ndarray()          // 行643-649
└── 单元测试                       // 行655-776
```

### 4.2 关键代码位置

| 功能 | 行号范围 |
|------|----------|
| 日志/结果结构 | 40-71 |
| Trainer 结构 | 77-85 |
| 构造函数 | 91-102 |
| train() 主函数 | 111-347 |
| evaluate() | 353-387 |
| 检查点操作 | 390-420 |
| 批次构建 | 432-477 |
| LCG shuffle | 483-498 |
| collate | 507-559 |
| 热图工具 | 568-649 |
| 单元测试 | 655-776 |

### 4.3 外部依赖

| crate | 用途 |
|-------|------|
| `tch` | PyTorch Rust 绑定（张量、优化器、模型） |
| `ndarray` | NumPy 风格数组操作 |
| `tracing` | 结构化日志记录 |

### 4.4 内部依赖

```
trainer.rs
├── crate::config::TrainingConfig
├── crate::dataset::{CsiDataset, CsiSample}
├── crate::error::TrainError
├── crate::losses::{LossWeights, WiFiDensePoseLoss, generate_target_heatmaps}
├── crate::metrics::{MetricsAccumulator, MetricsResult}
└── crate::model::WiFiDensePoseModel
```

## 5. 依赖与外部交互

### 5.1 与 proof.rs 的关系

| 特性 | trainer.rs | proof.rs |
|------|------------|----------|
| 目的 | 完整训练 | 确定性验证 |
| 数据集 | 真实数据 | 合成数据 |
| Shuffle | 开启 | 关闭 |
| 步数 | 完整 epoch | 固定 50 步 |
| 验证 | 有 | 无 |
| 检查点 | 有 | 无 |

**共享组件**：
- `make_batches()`（proof.rs 行139）
- 相同的训练循环逻辑

### 5.2 与 model.rs 的交互

```rust
// 训练模式前向
let output = self.model.forward_train(amp_batch, phase_batch);

// 推理模式前向（验证）
let output = self.model.forward_inference(amp_batch, phase_batch);

// 保存/加载
self.model.save(&ckpt_path)?;
self.model.var_store_mut().load(path)?;
```

### 5.3 与 metrics.rs 的交互

```rust
// 验证时使用 MetricsAccumulator
let mut acc = MetricsAccumulator::default_threshold();
acc.update(&pred_kp_np, &gt_kp_np, &vis_np);
let result = acc.finalize();
```

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **内存使用** | 预加载所有批次到内存 | 大数据集 OOM |
| **验证频率** | 固定每 N epoch 验证 | 可能错过早期最佳点 |
| **早停敏感度** | 固定 min_delta | 噪声数据可能过早停止 |
| **检查点竞争** | 多进程训练可能冲突 | 文件损坏 |

### 6.2 边界条件

1. **空数据集**：
   - 训练/验证数据集为空时返回 `TrainError::EmptyDataset`

2. **单样本批次**：
   - BatchNorm 在单样本时行为不确定
   - 已配置 `bias=false` 缓解

3. **学习率边界**：
   - Warmup 期间 LR 从 0 线性增长到初始值
   - Milestone 处 LR 乘以 gamma（通常 0.1）

4. **梯度裁剪**：
   - 默认 clip_norm = 1.0
   - 过大可能导致收敛慢，过小可能不稳定

### 6.3 改进建议

**高优先级**：
1. **流式数据加载**：使用迭代器而非预加载，支持超大数据集
2. **动态验证频率**：早期 epoch 验证更频繁
3. **自适应早停**：基于趋势而非单点判断
4. **分布式训练**：支持多 GPU 数据并行

**中优先级**：
5. **混合精度训练**：FP16 加速，减少显存
6. **梯度累积**：支持大 effective batch size
7. **学习率 finder**：自动寻找最佳初始 LR
8. **可视化集成**：TensorBoard/WandB 日志

**低优先级**：
9. **模型并行**：支持超大模型分片
10. **自动超参搜索**：Optuna/Ray Tune 集成
11. **训练恢复**：支持从中断点恢复
12. **模型集成**：支持多模型投票

### 6.4 测试覆盖

当前测试（655-776行）覆盖：
- ✅ collate 输出形状
- ✅ make_batches 覆盖全部样本
- ✅ shuffle 可复现性
- ✅ LCG shuffle 是排列
- ✅ 不同种子产生不同顺序
- ✅ heatmap_to_keypoints 形状
- ✅ heatmap_to_keypoints 峰值定位
- ✅ trainer.train() 完成

建议补充：
- 大 batch size 内存压力测试
- 学习率调度正确性验证
- 早停触发条件测试
- 检查点保存/加载一致性测试
