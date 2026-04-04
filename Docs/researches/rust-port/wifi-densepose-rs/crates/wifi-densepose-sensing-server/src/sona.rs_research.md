# sona.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/sona.rs`
- **大小**: 24,758 bytes
- **所属模块**: wifi-densepose-sensing-server
- **关联 ADR**: ADR-023 Phase 5

---

## 一、场景与职责

### 1.1 模块定位
`sona.rs` 实现 **SONA (Self-Optimizing Neural Adapter)** 在线适应系统，是 WiFi-DensePose 感知服务器的环境自适应核心组件。该模块使模型能够在边缘设备上快速适应变化的 WiFi 环境，同时避免灾难性遗忘。

### 1.2 核心职责
1. **LoRA 低秩适应**: 实现 Low-Rank Adaptation，以极少参数实现环境特定微调
2. **EWC++ 正则化**: 弹性权重巩固，保护已学习的知识不被覆盖
3. **环境漂移检测**: 基于 CSI 统计量检测环境变化
4. **在线学习**: 支持实时适应新环境，无需重新训练整个模型

### 1.3 应用场景
- **多环境部署**: 同一模型在办公区、仓库、家庭等不同环境间切换
- **环境变化适应**: 家具移动、人员流动导致的信号环境变化
- **边缘设备优化**: 资源受限设备上的高效适应

---

## 二、功能点目的

### 2.1 LoRA (Low-Rank Adaptation)
**目的**: 通过低秩矩阵分解，用极少的可训练参数实现有效的环境适应。

**核心公式**:
```
W_adapted = W_base + scale * A * B
```
其中:
- `A`: (in_features, rank) 矩阵
- `B`: (rank, out_features) 矩阵
- `scale = alpha / rank`

**参数效率**:
- 原始参数: `in_features * out_features`
- LoRA 参数: `rank * (in_features + out_features)`
- 典型 rank=4，参数减少 90%+

### 2.2 EWC++ (Elastic Weight Consolidation++)
**目的**: 防止适应新环境时遗忘旧环境知识。

**核心机制**:
- **Fisher 信息矩阵**: 估计每个参数对旧任务的重要性
- **在线更新**: `F_new = decay * F_old + (1-decay) * F_current`
- **惩罚项**: `0.5 * lambda * sum(F_i * (theta_i - theta_i*)^2)`

**改进点 (++)**:
- 相比原始 EWC，支持在线 Fisher 更新
- 指数衰减机制适应动态环境

### 2.3 环境漂移检测
**目的**: 自动检测 CSI 统计量的显著变化，触发适应流程。

**检测算法**:
- 维护滑动窗口的均值和方差
- 计算当前均值与基线的偏差
- 3-sigma 规则判断漂移

### 2.4 时序一致性损失
**目的**: 保证相邻帧输出平滑，减少抖动。

**公式**:
```
loss_temporal = sum((current - previous)^2) / dt
```

---

## 三、具体技术实现

### 3.1 LoRA 适配器实现

**结构定义**:
```rust
pub struct LoraAdapter {
    pub a: Vec<Vec<f32>>,          // (in_features, rank)
    pub b: Vec<Vec<f32>>,          // (rank, out_features)
    pub scale: f32,                // alpha / rank
    pub in_features: usize,
    pub out_features: usize,
    pub rank: usize,
}
```

**前向传播**:
```rust
pub fn forward(&self, input: &[f32]) -> Vec<f32> {
    assert_eq!(input.len(), self.in_features);
    
    // hidden = input * A
    let mut hidden = vec![0.0f32; self.rank];
    for (i, &x) in input.iter().enumerate() {
        for r in 0..self.rank { hidden[r] += x * self.a[i][r]; }
    }
    
    // output = hidden * B
    let mut output = vec![0.0f32; self.out_features];
    for r in 0..self.rank {
        for j in 0..self.out_features { output[j] += hidden[r] * self.b[r][j]; }
    }
    
    // Apply scale
    for v in output.iter_mut() { *v *= self.scale; }
    output
}
```

**计算复杂度分析**:
- 标准矩阵乘法: `O(in_features * out_features)`
- LoRA 前向: `O(in_features * rank + rank * out_features)`
- 当 `rank << min(in_features, out_features)` 时显著加速

### 3.2 EWC++ 正则化器实现

**Fisher 信息计算** (数值中心差分):
```rust
pub fn compute_fisher(params: &[f32], loss_fn: impl Fn(&[f32]) -> f32, n_samples: usize) -> Vec<f32> {
    let eps = 1e-4f32;
    let n = params.len();
    let mut fisher = vec![0.0f32; n];
    
    for _ in 0..n_samples {
        let mut p = params.to_vec();
        for i in 0..n {
            let orig = p[i];
            
            // Central difference: (f(x+eps) - f(x-eps)) / (2*eps)
            p[i] = orig + eps;
            let lp = loss_fn(&p);
            p[i] = orig - eps;
            let lm = loss_fn(&p);
            p[i] = orig;
            
            let g = (lp - lm) / (2.0 * eps);
            fisher[i] += g * g;  // Fisher ≈ E[grad^2]
        }
    }
    
    for f in fisher.iter_mut() { *f /= samples as f32; }
    fisher
}
```

**在线 Fisher 更新**:
```rust
pub fn update_fisher(&mut self, new_fisher: &[f32]) {
    if self.fisher_diag.is_empty() {
        self.fisher_diag = new_fisher.to_vec();
        return;
    }
    
    // Exponential moving average
    for (old, &nv) in self.fisher_diag.iter_mut().zip(new_fisher.iter()) {
        *old = self.decay * *old + (1.0 - self.decay) * nv;
    }
}
```

**惩罚项计算**:
```rust
pub fn penalty(&self, current_params: &[f32]) -> f32 {
    if self.reference_params.is_empty() || self.fisher_diag.is_empty() { return 0.0; }
    
    let n = current_params.len().min(self.reference_params.len()).min(self.fisher_diag.len());
    let mut sum = 0.0f32;
    
    for i in 0..n {
        let d = current_params[i] - self.reference_params[i];
        sum += self.fisher_diag[i] * d * d;
    }
    
    0.5 * self.lambda * sum
}
```

### 3.3 SONA 适配器核心逻辑

**适应流程**:
```rust
pub fn adapt(&mut self, base_params: &[f32], samples: &[AdaptationSample]) -> AdaptationResult {
    let lr = self.config.adaptation_lr;
    let (mut prev_loss, mut steps, mut converged) = (f32::MAX, 0usize, false);
    
    for step in 0..self.config.max_steps {
        steps = step + 1;
        
        // 计算有效参数: base + LoRA delta
        let df = self.lora_delta_flat();
        let eff: Vec<f32> = base_params.iter().zip(df.iter()).map(|(&b, &d)| b + d).collect();
        
        // 计算 MSE 损失和梯度
        let (dl, dg) = Self::mse_loss_grad(&eff, samples, in_dim, out_dim);
        
        // 计算 EWC 惩罚
        let ep = self.ewc.penalty(&eff);
        let eg = self.ewc.penalty_gradient(&eff);
        
        let total = dl + ep;
        
        // 收敛检查
        if (prev_loss - total).abs() < self.config.convergence_threshold {
            converged = true; prev_loss = total; break;
        }
        prev_loss = total;
        
        // 合并梯度并更新 LoRA
        let gl = df.len().min(dg.len()).min(eg.len());
        let mut tg = vec![0.0f32; gl];
        for i in 0..gl { tg[i] = dg[i] + eg[i]; }
        self.update_lora(&tg, lr);
    }
    
    AdaptationResult { adapted_params, steps_taken: steps, final_loss: prev_loss, converged, ewc_penalty }
}
```

**LoRA 更新规则**:
```rust
fn update_lora(&mut self, grad: &[f32], lr: f32) {
    let (scale, rank) = (self.lora.scale, self.lora.rank);
    
    // 初始化 B[0][0] = 1.0 (如果全零)
    if self.lora.b.iter().all(|r| r.iter().all(|&v| v == 0.0)) && rank > 0 {
        self.lora.b[0][0] = 1.0;
    }
    
    // 更新 A: A[i][r] -= lr * grad[i] * scale * B[r][0]
    for i in 0..self.lora.in_features.min(grad.len()) {
        for r in 0..rank {
            self.lora.a[i][r] -= lr * grad[i] * scale * self.lora.b[r][0];
        }
    }
    
    // 更新 B: B[r][0] -= lr * sum(grad[i] * scale * A[i][r])
    for r in 0..rank {
        let mut g = 0.0f32;
        for i in 0..self.lora.in_features.min(grad.len()) {
            g += grad[i] * scale * self.lora.a[i][r];
        }
        self.lora.b[r][0] -= lr * g;
    }
}
```

### 3.4 环境漂移检测器

**滑动窗口统计**:
```rust
pub struct EnvironmentDetector {
    window_size: usize,
    means: VecDeque<f32>,
    variances: VecDeque<f32>,
    baseline_mean: f32,
    baseline_var: f32,
    baseline_std: f32,
    baseline_set: bool,
    drift_frames: usize,
}
```

**漂移检测算法**:
```rust
pub fn drift_detected(&self) -> bool {
    if !self.baseline_set || self.means.is_empty() { return false; }
    
    let dev = (self.current_mean() - self.baseline_mean).abs();
    let thr = if self.baseline_std > f32::EPSILON { 
        3.0 * self.baseline_std  // 3-sigma rule
    } else { 
        f32::EPSILON * 100.0 
    };
    
    dev > thr
}
```

**基线重置**:
```rust
pub fn reset_baseline(&mut self) {
    if self.means.is_empty() { return; }
    
    let n = self.means.len() as f32;
    self.baseline_mean = self.means.iter().sum::<f32>() / n;
    
    let var = self.means.iter()
        .map(|&m| (m - self.baseline_mean).powi(2))
        .sum::<f32>() / n;
    
    self.baseline_var = var;
    self.baseline_std = var.sqrt();
    self.baseline_set = true;
    self.drift_frames = 0;
}
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖关系
```
sona.rs
├── lib.rs (公开模块)
└── rvf_pipeline.rs (SONA profile 序列化/反序列化)
    └── SEG_AGGREGATE_WEIGHTS 段存储
```

### 4.2 核心数据结构关系
```
SonaAdapter
├── SonaConfig (配置参数)
├── LoraAdapter (低秩适应)
│   ├── a: Vec<Vec<f32>> (输入到低维)
│   └── b: Vec<Vec<f32>> (低维到输出)
└── EwcRegularizer (正则化)
    ├── fisher_diag: Vec<f32> (参数重要性)
    └── reference_params: Vec<f32> (参考点)

EnvironmentDetector
├── means: VecDeque<f32> (滑动窗口均值)
├── variances: VecDeque<f32> (滑动窗口方差)
└── baseline_* (基线统计量)
```

### 4.3 配置参数默认值
```rust
impl Default for SonaConfig {
    fn default() -> Self {
        Self {
            lora_rank: 4,                    // 低秩维度
            lora_alpha: 8.0,                 // 缩放因子
            ewc_lambda: 5000.0,              // EWC 惩罚强度
            ewc_decay: 0.99,                 // Fisher 衰减率
            adaptation_lr: 0.001,            // 适应学习率
            max_steps: 50,                   // 最大迭代步数
            convergence_threshold: 1e-4,     // 收敛阈值
            temporal_consistency_weight: 0.1, // 时序一致性权重
        }
    }
}
```

---

## 五、依赖与外部交互

### 5.1 外部依赖
| Crate | 用途 |
|-------|------|
| std::collections::VecDeque | 滑动窗口实现 |
| (无其他外部依赖) | 纯 Rust 标准库实现 |

### 5.2 模块间交互
| 调用方 | 功能 |
|--------|------|
| rvf_pipeline.rs | 序列化/反序列化 SonaProfile |
| (未来) inference 模块 | 在推理时应用 LoRA 适配 |

### 5.3 Profile 存储格式
```rust
pub struct SonaProfile {
    pub name: String,
    pub lora_a: Vec<Vec<f32>>,
    pub lora_b: Vec<Vec<f32>>,
    pub fisher_diag: Vec<f32>,
    pub reference_params: Vec<f32>,
    pub adaptation_count: usize,
}
```

在 RVF 中存储为 JSON:
```json
{
    "env": "office-3f",
    "lora_a": [[0.1, 0.2], [0.3, 0.4], ...],
    "lora_b": [[0.5, 0.6], ...]
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: Fisher 计算开销
- **问题**: `compute_fisher` 使用数值差分，需要 `2 * n_params` 次前向传播
- **影响**: 参数多时计算昂贵
- **缓解**: 使用随机近似或解析梯度

#### 风险 2: LoRA 秩选择
- **问题**: 固定 rank=4 可能不适合所有环境
- **影响**: 秩过小导致表达能力不足，过大失去参数效率
- **建议**: 实现自适应秩选择

#### 风险 3: 漂移检测灵敏度
- **问题**: 固定的 3-sigma 阈值可能过于敏感或迟钝
- **影响**: 误触发适应或错过真实环境变化
- **建议**: 可配置阈值或自适应阈值

#### 风险 4: 数值稳定性
- **问题**: `update_lora` 中的梯度累积可能数值不稳定
- **现状**: 使用 f32，没有梯度裁剪

### 6.2 边界条件

| 边界场景 | 处理方式 |
|---------|---------|
| 空样本集 | 立即返回，标记 converged=true |
| 零梯度 | LoRA 保持初始化状态 |
| Fisher 为空 | EWC 惩罚返回 0 |
| 参数维度不匹配 | 取最小长度，静默截断 |
| 窗口未满 | 不设置基线，不检测漂移 |

### 6.3 改进建议

#### 建议 1: 解析 Fisher 计算
```rust
// 当前：数值差分 (2*n 次前向)
pub fn compute_fisher_numerical(...) -> Vec<f32>

// 建议：解析梯度 (1 次反向)
pub fn compute_fisher_analytical(loss_grad: &[f32]) -> Vec<f32> {
    loss_grad.iter().map(|&g| g * g).collect()
}
```

#### 建议 2: 自适应 LoRA 秩
```rust
pub struct AdaptiveLoraConfig {
    min_rank: usize,
    max_rank: usize,
    target_params: usize,  // 目标参数量
}

impl SonaAdapter {
    pub fn auto_select_rank(&mut self, validation_samples: &[AdaptationSample]) {
        // 尝试不同 rank，选择验证损失最小的
    }
}
```

#### 建议 3: 批量适应支持
```rust
// 当前：单样本梯度下降
pub fn adapt(&mut self, base_params: &[f32], samples: &[AdaptationSample])

// 建议：支持 mini-batch
pub fn adapt_batch(&mut self, base_params: &[f32], batches: &[Vec<AdaptationSample>])
```

#### 建议 4: 漂移检测增强
```rust
pub struct AdvancedDriftDetector {
    // 当前：仅均值漂移
    // 建议：增加方差漂移、趋势检测
    variance_detector: VarianceDriftDetector,
    trend_detector: TrendDetector,
    change_point_detector: ChangePointDetector,
}
```

#### 建议 5: 学习率调度
```rust
// 当前：固定学习率
// 建议：实现 Adam 或学习率衰减
pub enum LrScheduler {
    Constant(f32),
    ExponentialDecay { initial: f32, decay: f32 },
    Adam { beta1: f32, beta2: f32, epsilon: f32 },
}
```

### 6.4 测试覆盖分析

| 测试类型 | 覆盖度 | 说明 |
|---------|-------|------|
| LoRA 参数计数 | ✅ | 验证 rank*(in+out) |
| LoRA 前向形状 | ✅ | 输出维度正确性 |
| 零初始化 delta | ✅ | 初始 delta 为零矩阵 |
| Merge/Unmerge | ✅ | 权重合并/还原 round-trip |
| 外积计算 | ✅ | rank=1 时的外积验证 |
| Scale 因子 | ✅ | alpha/rank 计算 |
| EWC Fisher 正定性 | ✅ | Fisher >= 0 |
| EWC 惩罚零点 | ✅ | 参考点处惩罚为零 |
| EWC 惩罚正值 | ✅ | 偏离参考点时惩罚为正 |
| EWC 梯度方向 | ✅ | 梯度指向参考点 |
| EWC 在线更新 | ✅ | 指数衰减验证 |
| EWC Consolidate | ✅ | 参考点更新 |
| SONA 配置默认 | ✅ | 默认值验证 |
| SONA 收敛 | ✅ | 简单任务收敛测试 |
| SONA 最大步数 | ✅ | 步数限制验证 |
| Profile 保存/加载 | ✅ | round-trip 测试 |
| 环境检测初始 | ✅ | 无漂移初始状态 |
| 环境检测漂移 | ✅ | 大偏移检测 |
| 基线重置 | ✅ | 重置后无漂移 |
| 时序一致性 | ✅ | 静态输出零损失 |

---

## 七、总结

`sona.rs` 实现了完整的在线适应系统，核心特点：

1. **参数高效**: LoRA 以 <10% 参数实现有效适应
2. **防遗忘**: EWC++ 保护已学习知识
3. **自动化**: 环境漂移检测触发适应
4. **纯 Rust**: 无外部依赖，适合边缘部署

主要限制：
- Fisher 计算开销较大
- 固定超参数不够灵活
- 缺乏批量处理优化

推荐在生产环境中使用时，根据具体场景调整 `SonaConfig` 参数，并考虑实现解析梯度计算以提升性能。
