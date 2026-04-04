# sona.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`sona.rs` 实现 **SONA (Self-Organizing Neural Adaptation)** 在线自适应系统，对应 ADR-023 Phase 5。该系统使 WiFi-DensePose 模型能够在运行时快速适应变化的 WiFi 环境，而无需重新训练整个模型。

### 1.2 核心职责
- **LoRA 适配**: 实现低秩适应（Low-Rank Adaptation）层，通过少量参数调整模型行为
- **EWC++ 正则化**: 弹性权重巩固（Elastic Weight Consolidation）防止灾难性遗忘
- **环境检测**: 基于 CSI 统计量检测环境变化（漂移检测）
- **在线学习**: 支持运行时梯度下降优化，适应新环境
- **时序一致性**: 维护预测结果的时序平滑性

### 1.3 架构上下文
```
┌─────────────────────────────────────────────────────────────┐
│                    SONA Adaptation System                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────────┐    ┌──────────────┐    ┌─────────────┐  │
│   │   LoRA       │    │   EWC++      │    │ Environment │  │
│   │   Adapter    │◄──►│ Regularizer  │    │  Detector   │  │
│   │              │    │              │    │             │  │
│   │  A × B × α   │    │ λ × F × Δ²   │    │ 3σ drift    │  │
│   └──────┬───────┘    └──────┬───────┘    └──────┬──────┘  │
│          │                   │                   │         │
│          └───────────────────┼───────────────────┘         │
│                              ▼                             │
│                    ┌──────────────────┐                    │
│                    │   SonaAdapter    │                    │
│                    │  (协调训练流程)   │                    │
│                    └────────┬─────────┘                    │
│                             │                              │
│                    ┌────────▼─────────┐                    │
│                    │  AdaptationResult│                    │
│                    │  (adapted_params)│                    │
│                    └──────────────────┘                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 LoRA (Low-Rank Adaptation)
**目的**: 在不修改基础模型权重的情况下，通过低秩矩阵分解实现高效微调。

**数学原理**:
```
h = W₀x + ΔWx = W₀x + (α/r) × A × B × x

其中:
- W₀: 预训练权重（冻结）
- A: (in_features, rank) 矩阵
- B: (rank, out_features) 矩阵  
- α: 缩放因子（通常等于 rank）
- r: 秩（rank，通常 4-8）
```

**参数效率**: 原始参数 `in × out`，LoRA 参数 `rank × (in + out)`，压缩比约为 `in × out / (rank × (in + out))`。

### 2.2 EWC++ (Elastic Weight Consolidation++)
**目的**: 防止在适应新环境时遗忘之前学到的知识。

**核心机制**:
- 计算 Fisher 信息矩阵对角线（参数重要性）
- 在线更新：使用指数移动平均维护 Fisher 估计
- 惩罚项：`0.5 × λ × Σ Fᵢ × (θᵢ - θᵢ*)²`

**改进点 (++)**: 相比原始 EWC，使用在线 Fisher 更新而非批量计算：
```
F_new = decay × F_old + (1 - decay) × F_current
```

### 2.3 环境漂移检测
**目的**: 自动检测 WiFi 环境变化，触发自适应流程。

**检测算法**:
- 维护 CSI 均值和方差的滑动窗口
- 计算基线统计量（均值、标准差）
- 当当前均值偏离基线超过 3σ 时触发漂移警报

### 2.4 时序一致性损失
**目的**: 确保连续预测结果的时间平滑性，减少抖动。

**计算**: `loss = Σ (current_output - previous_output)² / dt`

---

## 3. 具体技术实现

### 3.1 LoRA 前向传播

```rust
pub fn forward(&self, input: &[f32]) -> Vec<f32> {
    assert_eq!(input.len(), self.in_features);
    
    // Step 1: hidden = input × A
    let mut hidden = vec![0.0f32; self.rank];
    for (i, &x) in input.iter().enumerate() {
        for r in 0..self.rank { hidden[r] += x * self.a[i][r]; }
    }
    
    // Step 2: output = hidden × B
    let mut output = vec![0.0f32; self.out_features];
    for r in 0..self.rank {
        for j in 0..self.out_features { output[j] += hidden[r] * self.b[r][j]; }
    }
    
    // Step 3: scale by α/r
    for v in output.iter_mut() { *v *= self.scale; }
    output
}
```

**复杂度分析**:
- 时间: O(in × rank + rank × out)
- 空间: O(in × rank + rank × out) 存储 A 和 B

### 3.2 Delta 权重计算

```rust
pub fn delta_weights(&self) -> Vec<Vec<f32>> {
    let mut delta = vec![vec![0.0f32; self.out_features]; self.in_features];
    
    // delta[i][j] = scale × Σ_r (A[i][r] × B[r][j])
    for i in 0..self.in_features {
        for r in 0..self.rank {
            let a_val = self.a[i][r];
            for j in 0..self.out_features { delta[i][j] += a_val * self.b[r][j]; }
        }
    }
    
    for row in delta.iter_mut() { for v in row.iter_mut() { *v *= self.scale; } }
    delta
}
```

### 3.3 Fisher 信息计算

使用中心差分法近似梯度：
```rust
pub fn compute_fisher(params: &[f32], loss_fn: impl Fn(&[f32]) -> f32, n_samples: usize) -> Vec<f32> {
    let eps = 1e-4f32;
    let n = params.len();
    let mut fisher = vec![0.0f32; n];
    
    for _ in 0..n_samples {
        let mut p = params.to_vec();
        for i in 0..n {
            let orig = p[i];
            
            // 中心差分: f'(x) ≈ (f(x+ε) - f(x-ε)) / 2ε
            p[i] = orig + eps;
            let lp = loss_fn(&p);
            p[i] = orig - eps;
            let lm = loss_fn(&p);
            p[i] = orig;
            
            let g = (lp - lm) / (2.0 * eps);
            fisher[i] += g * g;  // Fisher ≈ E[grad²]
        }
    }
    
    for f in fisher.iter_mut() { *f /= samples as f32; }
    fisher
}
```

### 3.4 EWC 惩罚计算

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

### 3.5 SONA 适配流程

```rust
pub fn adapt(&mut self, base_params: &[f32], samples: &[AdaptationSample]) -> AdaptationResult {
    assert_eq!(base_params.len(), self.param_count);
    if samples.is_empty() { /* 返回空结果 */ }
    
    let lr = self.config.adaptation_lr;
    let (mut prev_loss, mut steps, mut converged) = (f32::MAX, 0usize, false);
    
    for step in 0..self.config.max_steps {
        steps = step + 1;
        
        // 1. 计算当前有效参数: base + LoRA_delta
        let df = self.lora_delta_flat();
        let eff: Vec<f32> = base_params.iter().zip(df.iter()).map(|(&b, &d)| b + d).collect();
        
        // 2. 计算 MSE 损失和梯度
        let (dl, dg) = Self::mse_loss_grad(&eff, samples, in_dim, out_dim);
        
        // 3. 计算 EWC 惩罚和梯度
        let ep = self.ewc.penalty(&eff);
        let eg = self.ewc.penalty_gradient(&eff);
        
        // 4. 总损失 = 数据损失 + 正则化惩罚
        let total = dl + ep;
        
        // 5. 收敛检查
        if (prev_loss - total).abs() < self.config.convergence_threshold {
            converged = true; prev_loss = total; break;
        }
        prev_loss = total;
        
        // 6. 梯度下降更新 LoRA 参数
        let gl = df.len().min(dg.len()).min(eg.len());
        let mut tg = vec![0.0f32; gl];
        for i in 0..gl { tg[i] = dg[i] + eg[i]; }
        self.update_lora(&tg, lr);
    }
    
    // 返回适配结果
    let df = self.lora_delta_flat();
    let adapted: Vec<f32> = base_params.iter().zip(df.iter()).map(|(&b, &d)| b + d).collect();
    AdaptationResult { adapted_params: adapted, steps_taken: steps, final_loss: prev_loss, converged, ewc_penalty }
}
```

### 3.6 LoRA 参数更新

```rust
fn update_lora(&mut self, grad: &[f32], lr: f32) {
    let (scale, rank) = (self.lora.scale, self.lora.rank);
    
    // 初始化 B 的第一列为 1.0（若全零）
    if self.lora.b.iter().all(|r| r.iter().all(|&v| v == 0.0)) && rank > 0 {
        self.lora.b[0][0] = 1.0;
    }
    
    // 更新 A: a[i][r] -= lr * grad[i] * scale * b[r][0]
    for i in 0..self.lora.in_features.min(grad.len()) {
        for r in 0..rank {
            self.lora.a[i][r] -= lr * grad[i] * scale * self.lora.b[r][0];
        }
    }
    
    // 更新 B: b[r][0] -= lr * Σ(grad[i] * scale * a[i][r])
    for r in 0..rank {
        let mut g = 0.0f32;
        for i in 0..self.lora.in_features.min(grad.len()) {
            g += grad[i] * scale * self.lora.a[i][r];
        }
        self.lora.b[r][0] -= lr * g;
    }
}
```

### 3.7 环境漂移检测算法

```rust
pub fn drift_detected(&self) -> bool {
    if !self.baseline_set || self.means.is_empty() { return false; }
    
    let dev = (self.current_mean() - self.baseline_mean).abs();
    let thr = if self.baseline_std > f32::EPSILON { 3.0 * self.baseline_std }
              else { f32::EPSILON * 100.0 };
    
    dev > thr  // 3-sigma 规则
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图
```
sona.rs
├── 依赖:
│   └── std::collections::VecDeque (滑动窗口)
├── 被依赖:
│   ├── rvf_pipeline.rs (SONA 配置存储/加载)
│   │   └── SEG_AGGREGATE_WEIGHTS 段
│   ├── model_manager.rs (LoRA 配置激活)
│   └── 潜在: 推理管道 (在线适配触发)
└── 测试:
    └── 内联单元测试 (#[cfg(test)])
```

### 4.2 关键数据结构定义

**LoraAdapter** (行 11-19):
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

**EwcRegularizer** (行 88-94):
```rust
pub struct EwcRegularizer {
    pub lambda: f32,               // 正则化强度
    pub decay: f32,                // Fisher 指数衰减率
    pub fisher_diag: Vec<f32>,     // 对角 Fisher 信息
    pub reference_params: Vec<f32>, // 参考参数点
}
```

**SonaConfig** (行 168-178):
```rust
pub struct SonaConfig {
    pub lora_rank: usize,          // LoRA 秩 (默认 4)
    pub lora_alpha: f32,           // LoRA 缩放 (默认 8.0)
    pub ewc_lambda: f32,           // EWC 强度 (默认 5000.0)
    pub ewc_decay: f32,            // Fisher 衰减 (默认 0.99)
    pub adaptation_lr: f32,        // 学习率 (默认 0.001)
    pub max_steps: usize,          // 最大迭代步数 (默认 50)
    pub convergence_threshold: f32, // 收敛阈值 (默认 1e-4)
    pub temporal_consistency_weight: f32, // 时序一致性权重 (默认 0.1)
}
```

**SonaAdapter** (行 221-228):
```rust
pub struct SonaAdapter {
    pub config: SonaConfig,
    pub lora: LoraAdapter,
    pub ewc: EwcRegularizer,
    pub param_count: usize,
    pub adaptation_count: usize,   // 适配次数统计
}
```

**SonaProfile** (行 208-216):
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

### 4.3 配置默认值

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `lora_rank` | 4 | 低秩分解的秩，平衡表达能力和参数效率 |
| `lora_alpha` | 8.0 | 缩放因子，通常设为 rank 或 2×rank |
| `ewc_lambda` | 5000.0 | 强正则化防止遗忘 |
| `ewc_decay` | 0.99 | 高衰减率保持 Fisher 估计稳定 |
| `adaptation_lr` | 0.001 | 保守学习率确保稳定收敛 |
| `max_steps` | 50 | 限制单次适配计算量 |
| `convergence_threshold` | 1e-4 | 相对损失变化阈值 |
| `temporal_consistency_weight` | 0.1 | 中等时序平滑强度 |

### 4.4 测试覆盖

文件包含 22 个单元测试，覆盖：
- LoRA 参数计数和前向形状验证
- 零初始化产生零 delta 验证
- merge/unmerge 往返一致性
- 秩-1 外积计算正确性
- scale 因子计算
- EWC Fisher 正定性验证
- EWC 惩罚在参考点为零
- EWC 惩罚远离参考点为正
- EWC 梯度方向正确性
- EWC 在线更新衰减行为
- SONA 配置默认值
- SONA 适配器在简单任务上收敛
- SONA 适配器尊重 max_steps 限制
- SONA profile 保存/加载往返
- 环境检测器初始无漂移
- 环境检测器检测大偏移
- 环境检测器基线重置
- 时序一致性静态输入为零

---

## 5. 依赖与外部交互

### 5.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `VecDeque` | `std::collections` | 滑动窗口统计 |

### 5.2 外部 crate 依赖
当前文件为**纯 Rust 实现**，无外部依赖。所有计算使用 `f32` 原生类型。

### 5.3 与 RVF Pipeline 的交互
SONA 配置通过 `rvf_pipeline.rs` 持久化到 RVF 容器：

**存储格式** (JSON):
```json
{
    "env": "office-3f",
    "lora_a": [0.1, 0.2, ...],
    "lora_b": [0.3, 0.4, ...]
}
```

**代码路径**:
- 写入: `RvfModelBuilder::add_sona_profile()` → `SEG_AGGREGATE_WEIGHTS` 段
- 读取: `ProgressiveLoader::load_layer_c()` → 解析 SONA 配置

### 5.4 与 Model Manager 的交互
LoRA profile 激活通过 `model_manager.rs` 管理：
- REST API: `POST /api/v1/models/lora/activate`
- 激活时从 RVF 加载对应 profile 的权重

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 简化的 MSE 损失假设
**问题**: `mse_loss_grad` 假设线性模型结构，可能不适用于复杂网络。
```rust
// 行 295-319: 假设简单的矩阵乘法
let idx = j * in_dim + i;
if idx < ws && idx < params.len() { pred[j] += params[idx] * inp[i]; }
```
**影响**: 对于非线性激活或多层网络，梯度计算不正确。
**建议**: 添加激活函数支持（ReLU, Sigmoid）或文档化限制。

#### 风险 2: Fisher 计算计算成本高
**问题**: `compute_fisher` 使用中心差分，需要 `2 × n_params` 次前向传播。
**影响**: 参数多时计算不可行。
**建议**: 
- 实现随机近似 Fisher (SNG)
- 或使用解析梯度（若模型结构已知）

#### 风险 3: 单输出假设
**问题**: `update_lora` 假设 `out_features == 1`（仅更新 B 的第一列）。
```rust
// 行 328: self.lora.b[r][0] 仅更新第 0 列
self.lora.b[r][0] -= lr * grad[i] * scale * self.lora.b[r][0];
```
**影响**: 多输出场景下 B 矩阵更新不完整。
**建议**: 扩展为完整矩阵更新或添加断言检查。

#### 风险 4: 无时序一致性集成
**问题**: `TemporalConsistencyLoss` 定义但未在 `SonaAdapter::adapt` 中使用。
**影响**: 时序平滑功能未实际生效。
**建议**: 在适配循环中集成时序损失。

### 6.2 边界情况

#### 边界 1: 空样本集
- **处理**: 返回原始参数，标记为已收敛
- **代码**: 行 240-245

#### 边界 2: 零梯度初始化
- **处理**: `update_lora` 检测 B 全零时初始化 `b[0][0] = 1.0`
- **代码**: 行 323-325

#### 边界 3: 参数维度不匹配
- **处理**: 使用 `min()` 截断到最短长度
- **代码**: 行 263, 326 等

#### 边界 4: 基线未设置
- **处理**: `drift_detected` 返回 false
- **代码**: 行 386

### 6.3 改进建议

#### 建议 1: 支持多输出 LoRA 更新
```rust
fn update_lora_full(&mut self, grad: &[f32], lr: f32) {
    // 完整实现 B 矩阵的所有列更新
    for r in 0..rank {
        for j in 0..out_features {
            let mut g = 0.0f32;
            for i in 0..in_features {
                g += grad[j * in_features + i] * scale * self.lora.a[i][r];
            }
            self.lora.b[r][j] -= lr * g;
        }
    }
}
```

#### 建议 2: 实现随机自然梯度
```rust
pub fn compute_fisher_sng(params: &[f32], loss_fn: impl Fn(&[f32]) -> f32, n_samples: usize) -> Vec<f32> {
    // 使用随机向量估计 Fisher
    let mut fisher = vec![0.0f32; params.len()];
    for _ in 0..n_samples {
        let v: Vec<f32> = (0..params.len()).map(|_| random_normal()).collect();
        // Hutchinson 估计器...
    }
    fisher
}
```

#### 建议 3: 添加学习率调度
```rust
pub struct AdaptationConfig {
    pub lr_schedule: LearningRateSchedule,  // Constant / Step / Cosine
    pub warmup_steps: usize,
}
```

#### 建议 4: 集成时序一致性
```rust
pub fn adapt_with_temporal(&mut self, base_params: &[f32], samples: &[AdaptationSample], 
                           prev_output: &[f32]) -> AdaptationResult {
    // 在损失中添加时序项
    let temporal_loss = TemporalConsistencyLoss::compute(prev_output, &current_output, dt);
    let total_loss = mse_loss + ewc_penalty + config.temporal_consistency_weight * temporal_loss;
}
```

#### 建议 5: 添加早停机制
```rust
pub struct AdaptationConfig {
    pub patience: usize,  // 容忍验证损失不改善的步数
    pub min_delta: f32,   // 改善阈值
}
```

#### 建议 6: 批量适配支持
```rust
pub fn adapt_batch(&mut self, base_params: &[f32], batch_samples: &[Vec<AdaptationSample>]) 
    -> Vec<AdaptationResult> {
    // 支持多环境批量适配
    batch_samples.iter().map(|samples| self.adapt(base_params, samples)).collect()
}
```

### 6.4 性能考虑

| 操作 | 复杂度 | 优化建议 |
|------|--------|----------|
| LoRA 前向 | O(in×rank + rank×out) | 使用 SIMD 加速矩阵乘法 |
| Fisher 计算 | O(samples × params) | 实现 SNG 或解析梯度 |
| 环境检测 | O(window_size) | 增量更新均值/方差 |
| 参数更新 | O(params) | 向量化梯度计算 |

---

## 7. 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | ~639 行 |
| 代码行 | ~450 行 |
| 注释行 | ~50 行 |
| 测试行 | ~139 行 |
| 公共结构体 | 8 个 |
| 公共函数 | 25+ 个 |
| 单元测试 | 22 个 |
