# eval.rs 深度研究文档

## 场景与职责

`eval.rs` 是 WiFi-DensePose 训练流水线的**跨域评估指标模块**，实现 MERIDIAN Phase 6 的评估功能。该模块提供 MPJPE（Mean Per Joint Position Error）计算、域差距比率评估和适应加速比测量，用于评估模型在跨环境和跨硬件场景下的泛化能力。

### 核心职责
1. **MPJPE 计算**：评估姿态估计精度
2. **跨域评估**：测量模型在不同域上的性能
3. **域差距比率**：量化跨域性能下降
4. **适应加速比**：评估少样本适应效果
5. **多硬件评估**：支持跨 WiFi 硬件评估

---

## 功能点目的

### 1. CrossDomainMetrics 结构体

```rust
pub struct CrossDomainMetrics {
    pub in_domain_mpjpe: f32,        // 域内（源域）MPJPE (mm)
    pub cross_domain_mpjpe: f32,     // 跨域（未见环境）MPJPE (mm)
    pub few_shot_mpjpe: f32,         // 少样本适应后 MPJPE (mm)
    pub cross_hardware_mpjpe: f32,   // 跨 WiFi 硬件 MPJPE (mm)
    pub domain_gap_ratio: f32,       // 跨域/域内 MPJPE，目标 < 1.5
    pub adaptation_speedup: f32,     // 相对于从头训练的标注样本节省
}
```

### 2. 域标签约定

| 域 ID | 含义 |
|-------|------|
| 0 | 域内（源域）|
| 1 | 跨域（未见环境）|
| 2 | 少样本适应 |
| 3 | 跨硬件 |

### 3. MPJPE 计算

```rust
pub fn mpjpe(pred: &[f32], gt: &[f32], n_joints: usize) -> f32
```

**公式**：
```
MPJPE = (1/N) × Σᵢ√((predₓ - gtₓ)² + (predᵧ - gtᵧ)² + (predᵤ - gtᵤ)²)
```

**输入格式**：
- `pred` 和 `gt` 是展平的 `[n_joints * 3]` 数组
- 每关节 3 个值：(x, y, z)

### 4. CrossDomainEvaluator

```rust
pub struct CrossDomainEvaluator {
    n_joints: usize,
}

impl CrossDomainEvaluator {
    pub fn new(n_joints: usize) -> Self
    pub fn evaluate(&self, predictions: &[(Vec<f32>, Vec<f32>)], domain_labels: &[u32]) 
        -> CrossDomainMetrics
}
```

---

## 具体技术实现

### 1. MPJPE 实现

```rust
pub fn mpjpe(pred: &[f32], gt: &[f32], n_joints: usize) -> f32 {
    if n_joints == 0 { return 0.0; }
    
    let total: f32 = (0..n_joints).map(|j| {
        let b = j * 3;
        // 安全获取，越界时返回 0.0
        let d = |off| pred.get(b + off).copied().unwrap_or(0.0) 
                    - gt.get(b + off).copied().unwrap_or(0.0);
        (d(0).powi(2) + d(1).powi(2) + d(2).powi(2)).sqrt()
    }).sum();
    
    total / n_joints as f32
}
```

**安全特性**：
- `n_joints = 0` 时返回 0.0
- 使用 `get()` 避免越界 panic
- 越界值视为 0.0

### 2. 评估器实现

```rust
impl CrossDomainEvaluator {
    pub fn evaluate(&self, predictions: &[(Vec<f32>, Vec<f32>)], domain_labels: &[u32]) 
        -> CrossDomainMetrics 
    {
        assert_eq!(predictions.len(), domain_labels.len(), "length mismatch");
        
        // 按域分组
        let mut by_dom: HashMap<u32, Vec<f32>> = HashMap::new();
        for (i, (p, g)) in predictions.iter().enumerate() {
            by_dom.entry(domain_labels[i])
                .or_default()
                .push(mpjpe(p, g, self.n_joints));
        }
        
        // 计算各域指标
        let in_dom = mean_of(by_dom.get(&0));
        let cross_errs: Vec<f32> = by_dom.iter()
            .filter(|(&d, _)| d != 0)
            .flat_map(|(_, e)| e.iter().copied())
            .collect();
        let cross_dom = if cross_errs.is_empty() { 
            0.0 
        } else { 
            cross_errs.iter().sum::<f32>() / cross_errs.len() as f32 
        };
        
        // 少样本和跨硬件指标
        let few_shot = if by_dom.contains_key(&2) { 
            mean_of(by_dom.get(&2)) 
        } else { 
            (in_dom + cross_dom) / 2.0 
        };
        let cross_hw = if by_dom.contains_key(&3) { 
            mean_of(by_dom.get(&3)) 
        } else { 
            cross_dom 
        };
        
        // 计算比率和加速比
        let gap = if in_dom > 1e-10 { 
            cross_dom / in_dom 
        } else if cross_dom > 1e-10 { 
            f32::INFINITY 
        } else { 
            1.0 
        };
        let speedup = if few_shot > 1e-10 { 
            cross_dom / few_shot 
        } else { 
            1.0 
        };
        
        CrossDomainMetrics { 
            in_domain_mpjpe: in_dom, 
            cross_domain_mpjpe: cross_dom, 
            few_shot_mpjpe: few_shot,
            cross_hardware_mpjpe: cross_hw, 
            domain_gap_ratio: gap, 
            adaptation_speedup: speedup 
        }
    }
}
```

### 3. 辅助函数

```rust
fn mean_of(v: Option<&Vec<f32>>) -> f32 {
    match v { 
        Some(e) if !e.is_empty() => e.iter().sum::<f32>() / e.len() as f32, 
        _ => 0.0 
    }
}
```

---

## 关键代码路径与文件引用

### 内部依赖

```
eval.rs
    └── use std::collections::HashMap
```

### 外部调用方

| 调用方 | 用途 |
|--------|------|
| `lib.rs` | 重新导出 CrossDomainEvaluator |
| `trainer.rs` | 评估循环调用 |
| `bin/verify_training.rs` | 验证训练结果 |

### 关键代码路径

```
CrossDomainEvaluator::new(n_joints)
    └── 创建评估器实例

CrossDomainEvaluator::evaluate(predictions, domain_labels)
    ├── 验证输入长度匹配
    ├── 按域分组计算 MPJPE
    │   └── mpjpe(pred, gt, n_joints)
    │       ├── 计算每关节欧氏距离
    │       └── 求平均
    ├── 计算域内指标 (domain 0)
    ├── 计算跨域指标 (domain != 0)
    ├── 计算少样本指标 (domain 2)
    ├── 计算跨硬件指标 (domain 3)
    ├── 计算域差距比率
    └── 计算适应加速比
```

---

## 依赖与外部交互

### 直接依赖

| crate | 用途 |
|-------|------|
| `std::collections::HashMap` | 按域分组 |

### 模块交互

```
eval.rs
    ├── 被 trainer.rs 调用 → 训练评估
    ├── 被 lib.rs 重新导出 → 公开 API
    └── 与 metrics.rs 配合 → 其他指标计算
```

---

## 风险、边界与改进建议

### 当前风险

1. **数值稳定性**：
   - 使用 `1e-10` 作为除零保护阈值
   - 可能不适用于所有精度要求

2. **硬编码域 ID**：
   - 域 0/1/2/3 的含义硬编码
   - 新增域类型需要修改代码

3. **少样本回退逻辑**：
   - 无 domain 2 数据时使用 `(in_dom + cross_dom) / 2`
   - 可能产生误导性指标

4. **跨硬件回退逻辑**：
   - 无 domain 3 数据时使用 `cross_dom`
   - 可能掩盖硬件差异

### 边界条件

1. **空预测列表**：
   - 所有指标返回 0.0
   - 无警告或错误

2. **单域数据**：
   - 仅有 domain 0 时，跨域指标为 0.0
   - 域差距比率为 1.0

3. **零 MPJPE**：
   - 完美预测时域差距比率可能为 NaN 或 Infinity
   - 使用 `1e-10` 保护但未完全解决

4. **长度不匹配**：
   - 触发 panic（`assert_eq!`）
   - 非优雅错误处理

### 改进建议

1. **枚举化域类型**：
   ```rust
   #[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
   pub enum Domain {
       InDomain = 0,
       CrossDomain = 1,
       FewShot = 2,
       CrossHardware = 3,
   }
   
   impl From<u32> for Domain { ... }
   ```

2. **配置化回退策略**：
   ```rust
   pub struct EvalConfig {
       pub few_shot_fallback: FewShotFallback,
       pub cross_hw_fallback: CrossHwFallback,
       pub zero_threshold: f32,
   }
   
   pub enum FewShotFallback {
       AverageInCross,  // (in + cross) / 2
       UseCross,        // use cross_domain
       NaN,             // return NaN
   }
   ```

3. **结果验证**：
   ```rust
   impl CrossDomainMetrics {
       pub fn validate(&self) -> Result<(), EvalError> {
           if self.domain_gap_ratio.is_nan() {
               return Err(EvalError::InvalidRatio("NaN".into()));
           }
           if self.in_domain_mpjpe < 0.0 {
               return Err(EvalError::NegativeMpjpe);
           }
           Ok(())
       }
   }
   ```

4. **统计信息增强**：
   ```rust
   pub struct CrossDomainMetrics {
       // ... 现有字段
       pub in_domain_std: f32,      // 标准差
       pub cross_domain_std: f32,
       pub sample_counts: HashMap<u32, usize>,  // 每域样本数
   }
   ```

5. **批量评估优化**：
   ```rust
   impl CrossDomainEvaluator {
       pub fn evaluate_batch(&self, batches: &[EvalBatch]) -> Vec<CrossDomainMetrics> {
           // 并行处理多个评估批次
           batches.par_iter().map(|b| self.evaluate(&b.preds, &b.domains)).collect()
       }
   }
   ```

6. **进度报告集成**：
   ```rust
   pub struct EvalProgress {
       pub processed: usize,
       pub total: usize,
       pub current_domain: u32,
   }
   
   impl CrossDomainEvaluator {
       pub fn evaluate_with_progress(&self, ..., callback: impl Fn(EvalProgress)) 
           -> CrossDomainMetrics 
   }
   ```

### 测试覆盖

当前测试覆盖：
- ✅ MPJPE 已知值测试（3-4-5 三角形）
- ✅ 多关节 MPJPE 计算
- ✅ 相同输入 MPJPE 为零
- ✅ 空输入处理
- ✅ 域差距比率计算
- ✅ 多域分组评估
- ✅ 完美预测域差距
- ✅ 多跨域评估

建议增加：
- 边界条件测试（空列表、单样本）
- 数值稳定性测试（极大/极小值）
- 并发安全测试
- 性能基准测试
