# domain.rs 深度研究文档

## 场景与职责

`domain.rs` 是 WiFi-DensePose 训练流水线的**域适应与对抗训练模块**，实现 MERIDIAN Phase 2 (ADR-027) 的跨环境泛化能力。该模块完全使用纯 Rust 在 `&[f32]` 切片上实现，不依赖 `tch` 或 GPU。

### 核心职责
1. **梯度反转层 (GRL)**：实现 Ganin & Lempitsky 的域对抗训练
2. **域分解器**：将身体部位特征分离为姿态相关和环境相关表示
3. **域分类器**：预测样本来源的环境域
4. **对抗调度器**：实现 lambda 退火策略
5. **纯 Rust 神经网络层**：自定义 Linear 层、LayerNorm、GELU 等

---

## 功能点目的

### 1. 辅助数学函数

| 函数 | 公式 | 用途 |
|------|------|------|
| `gelu(x)` | `x × 0.5 × (1 + tanh(√(2/π) × (x + 0.044715x³)))` | GELU 激活函数 |
| `layer_norm(x)` | `(x - mean) / √(var + ε)` | 层归一化（无仿射参数） |
| `global_mean_pool` | `mean(x[i*n:(i+1)*n])` | 全局平均池化 |
| `relu_vec` | `max(x, 0)` | ReLU 激活 |

### 2. Linear 层

```rust
pub struct Linear {
    pub weight: Vec<f32>,  // [out, in] row-major
    pub bias: Vec<f32>,    // [out]
    pub in_features: usize,
    pub out_features: usize,
}
```

**初始化**：Kaiming-uniform，使用原子计数器确保唯一种子

```rust
// 种子混合：in_features × 6364136223846793005 + out_features + instance × 2654435761
```

### 3. GradientReversalLayer (GRL)

```rust
pub struct GradientReversalLayer {
    pub lambda: f32,  // 退火系数
}
```

**前向**：恒等映射 `y = x`
**反向**：`-lambda × grad`

### 4. DomainFactorizer

```rust
pub struct DomainFactorizer {
    pub pose_fc1: Linear,   // part_dim → 128
    pub pose_fc2: Linear,   // 128 → part_dim
    pub env_fc: Linear,     // part_dim → 32
    pub n_parts: usize,     // 17
    pub part_dim: usize,    // 64
}
```

**前向流程**：
```
body_part_features [17×64]
    ├── PoseEncoder (每个部位)
    │   ├── Linear(64, 128)
    │   ├── LayerNorm
    │   ├── GELU
    │   └── Linear(128, 64)
    │   └── h_pose [17×64]
    └── EnvEncoder
        ├── GlobalMeanPool(17×64 → 64)
        └── Linear(64, 32)
            └── h_env [32]
```

### 5. DomainClassifier

```rust
pub struct DomainClassifier {
    pub fc1: Linear,  // part_dim → 32
    pub fc2: Linear,  // 32 → n_domains
    pub n_parts: usize,
    pub part_dim: usize,
    pub n_domains: usize,
}
```

**前向流程**：
```
h_pose [17×64]
    ├── GlobalMeanPool → [64]
    ├── Linear(64, 32) → ReLU
    └── Linear(32, n_domains) → logits [n_domains]
```

### 6. AdversarialSchedule

```rust
pub struct AdversarialSchedule {
    pub max_epochs: usize,
}
```

**Lambda 退火公式**：
```
λ(p) = 2 / (1 + exp(-10p)) - 1
其中 p = epoch / max_epochs
```

**特性**：
- p=0: λ≈0
- p=0.5: λ≈0.987
- p=1: λ=1

---

## 具体技术实现

### 1. 确定性权重初始化

```rust
static INSTANCE_COUNTER: AtomicU64 = AtomicU64::new(0);

impl Linear {
    pub fn new(in_features: usize, out_features: usize) -> Self {
        let instance = INSTANCE_COUNTER.fetch_add(1, Ordering::Relaxed);
        let bound = (1.0 / in_features as f64).sqrt() as f32;
        
        // LCG 伪随机数生成器
        let mut seed = (in_features as u64)
            .wrapping_mul(6364136223846793005)
            .wrapping_add(out_features as u64)
            .wrapping_add(instance.wrapping_mul(2654435761));
        
        let mut next = || -> f32 {
            seed = seed.wrapping_mul(6364136223846793005)
                .wrapping_add(1442695040888963407);
            ((seed >> 33) as f32) / (u32::MAX as f32 / 2.0) - 1.0
        };
        
        // Kaiming-uniform: weight, bias ∈ [-bound, bound]
        let weight: Vec<f32> = (0..n).map(|_| next() * bound).collect();
        let bias: Vec<f32> = (0..out_features).map(|_| next() * bound).collect();
        
        Linear { weight, bias, in_features, out_features }
    }
}
```

### 2. GELU 近似实现

```rust
pub fn gelu(x: f32) -> f32 {
    let c = (2.0_f32 / std::f32::consts::PI).sqrt();
    x * 0.5 * (1.0 + (c * (x + 0.044715 * x * x * x)).tanh())
}
```

使用 Hendrycks & Gimpel 2016 的近似公式。

### 3. 层归一化

```rust
pub fn layer_norm(x: &[f32]) -> Vec<f32> {
    let n = x.len() as f32;
    let mean = x.iter().sum::<f32>() / n;
    let var = x.iter().map(|v| (v - mean).powi(2)).sum::<f32>() / n;
    let inv_std = 1.0 / (var + 1e-5_f32).sqrt();
    x.iter().map(|v| (v - mean) * inv_std).collect()
}
```

**注意**：无仿射参数（gamma/beta）。

### 4. 全局平均池化

```rust
pub fn global_mean_pool(features: &[f32], n_items: usize, dim: usize) -> Vec<f32> {
    assert_eq!(features.len(), n_items * dim);
    let mut out = vec![0.0_f32; dim];
    let scale = 1.0 / n_items as f32;
    
    for i in 0..n_items {
        let off = i * dim;
        for j in 0..dim { out[j] += features[off + j]; }
    }
    
    for v in out.iter_mut() { *v *= scale; }
    out
}
```

### 5. 域分解器前向

```rust
impl DomainFactorizer {
    pub fn factorize(&self, body_part_features: &[f32]) -> (Vec<f32>, Vec<f32>) {
        // PoseEncoder: 每个部位独立处理
        let mut h_pose = Vec::with_capacity(self.n_parts * self.part_dim);
        for i in 0..self.n_parts {
            let off = i * self.part_dim;
            let part = &body_part_features[off..off + self.part_dim];
            let z = self.pose_fc1.forward(part);
            let z = layer_norm(&z);
            let z: Vec<f32> = z.iter().map(|v| gelu(*v)).collect();
            let z = self.pose_fc2.forward(&z);
            h_pose.extend_from_slice(&z);
        }
        
        // EnvEncoder: 全局池化后映射
        let pooled = global_mean_pool(body_part_features, self.n_parts, self.part_dim);
        let h_env = self.env_fc.forward(&pooled);
        
        (h_pose, h_env)
    }
}
```

### 6. 对抗调度器

```rust
impl AdversarialSchedule {
    pub fn lambda(&self, epoch: usize) -> f32 {
        let p = epoch as f64 / self.max_epochs as f64;
        (2.0 / (1.0 + (-10.0 * p).exp()) - 1.0) as f32
    }
}
```

使用 Sigmoid 退火曲线，实现从 0 到 1 的平滑过渡。

---

## 关键代码路径与文件引用

### 内部依赖

```
domain.rs
    └── 纯 Rust 实现，无外部模块依赖
```

### 外部调用方

| 调用方 | 用途 |
|--------|------|
| `lib.rs` | 重新导出所有域适应组件 |
| `trainer.rs` | 集成到训练循环 |

### 关键代码路径

```
DomainFactorizer::new(n_parts, part_dim)
    ├── Linear::new(part_dim, 128)  // pose_fc1
    ├── Linear::new(128, part_dim)  // pose_fc2
    └── Linear::new(part_dim, 32)   // env_fc

DomainFactorizer::factorize(features)
    ├── 对每个部位:
    │   ├── pose_fc1.forward()
    │   ├── layer_norm()
    │   ├── gelu()
    │   └── pose_fc2.forward()
    ├── global_mean_pool()
    └── env_fc.forward()

DomainClassifier::classify(h_pose)
    ├── global_mean_pool()
    ├── fc1.forward()
    ├── relu_vec()
    └── fc2.forward()

GradientReversalLayer::backward(grad)
    └── grad.iter().map(|g| -lambda * g)

AdversarialSchedule::lambda(epoch)
    └── 2/(1+exp(-10p)) - 1
```

---

## 依赖与外部交互

### 直接依赖

| crate | 用途 |
|-------|------|
| `std::sync::atomic` | 原子计数器（Linear 初始化） |

### 模块交互

```
domain.rs
    ├── 被 trainer.rs 调用 → 域适应训练
    ├── 被 lib.rs 重新导出 → 公开 API
    └── 与 losses.rs 配合 → 域分类损失
```

---

## 风险、边界与改进建议

### 当前风险

1. **无自动微分**：
   - 纯 Rust 实现，需手动实现反向传播
   - 当前仅实现前向，反向传播在 trainer 中处理

2. **内存分配**：
   - 每次前向都分配新 Vec
   - 高频调用时 GC 压力

3. **单精度限制**：
   - 仅支持 f32，无 f16/bf16 支持

4. **线程安全**：
   - `INSTANCE_COUNTER` 使用 Relaxed 排序
   - 极端并发下可能产生重复种子

### 边界条件

1. **输入维度**：
   - `body_part_features.len()` 必须等于 `n_parts * part_dim`
   - 否则触发 panic

2. **Lambda 范围**：
   - 输出范围 [0, 1]
   - epoch > max_epochs 时 λ > 1

3. **空输入**：
   - `layer_norm(&[])` 返回空 Vec

### 改进建议

1. **内存池化**：
   ```rust
   pub struct DomainFactorizer {
       // 预分配缓冲区
       pose_buffer: Vec<f32>,
       env_buffer: Vec<f32>,
   }
   ```

2. **SIMD 优化**：
   ```rust
   #[cfg(target_arch = "x86_64")]
   use std::arch::x86_64::*;
   
   // 使用 AVX2 加速矩阵乘法
   ```

3. **自动微分集成**：
   ```rust
   // 与 dfdx 或 burn 集成
   use dfdx::prelude::*;
   ```

4. **混合精度**：
   ```rust
   pub enum Precision {
       F32,
       F16,
       BF16,
   }
   ```

5. **批量处理**：
   ```rust
   impl DomainFactorizer {
       pub fn factorize_batch(&self, batch: &[f32], batch_size: usize) 
           -> (Vec<f32>, Vec<f32>)
   }
   ```

6. **配置化架构**：
   ```rust
   pub struct DomainFactorizerConfig {
       pub pose_hidden_dim: usize,
       pub env_output_dim: usize,
       pub activation: Activation,
   }
   ```

### 测试覆盖

当前测试覆盖：
- ✅ GRL 前向/反向
- ✅ 分解器输出维度
- ✅ 分类器输出维度
- ✅ 调度器单调性
- ✅ GELU 参考值
- ✅ LayerNorm 统计特性
- ✅ 全流水线集成

建议增加：
- 梯度数值测试
- 大规模并发初始化测试
- 内存使用测试
- 性能基准测试
