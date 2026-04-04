# test_metrics.rs 研究文档

## 场景与职责

`test_metrics.rs` 是 `wifi-densepose-train` crate 的评估指标模块集成测试文件，负责验证 WiFi-DensePose 模型的各种评估指标计算功能。测试覆盖 PCK (Percentage of Correct Keypoints)、OKS (Object Keypoint Similarity) 和匈牙利算法分配等核心评估功能，确保模型性能评估的准确性和一致性。

该测试文件包含两部分：
1. **tch-backend 依赖测试**: 使用 `EvalMetrics` 结构的测试（需要 `tch-backend` 特性）
2. **纯 Rust 测试**: 不依赖 tch 的确定性计算测试

## 功能点目的

### 1. EvalMetrics 结构测试 (tch-backend)
- **目的**: 验证评估指标结构的正确性
- **测试项**:
  - `eval_metrics_stores_correct_values`: 正确存储传入的值
  - `pck_perfect_prediction_is_one`: 完美预测时 PCK = 1.0
  - `pck_completely_wrong_prediction_is_zero`: 完全错误时 PCK = 0.0
  - `mpjpe_perfect_prediction_is_zero`: 完美预测时 MPJPE = 0.0
  - `mpjpe_is_monotone_with_distance`: MPJPE 随距离单调递增
  - `gps_perfect_prediction_is_zero`: 完美预测时 GPS = 0.0
  - `gps_monotone_with_distance`: GPS 随距离单调递增

### 2. PCK 计算测试 (纯 Rust)
- **目的**: 验证百分比正确关键点计算
- **测试项**:
  - `pck_computation_perfect_prediction`: 完美预测时 PCK = 1.0
  - `pck_computation_completely_wrong_prediction`: 完全错误时 PCK = 0.0
  - `pck_monotone_with_accuracy`: PCK 随准确率单调变化

### 3. OKS 计算测试 (纯 Rust)
- **目的**: 验证对象关键点相似度计算
- **测试项**:
  - `oks_perfect_prediction_is_one`: 完美预测时 OKS = 1.0
  - `oks_decreases_with_distance`: OKS 随距离增加而减小

### 4. 匈牙利分配测试 (纯 Rust)
- **目的**: 验证二分图最优分配算法
- **测试项**:
  - `hungarian_identity_cost_matrix_assigns_diagonal`: 单位成本矩阵分配对角线
  - `hungarian_permuted_cost_matrix_finds_optimal`: 置换成本矩阵找到最优解
  - `hungarian_5x5_identity_matrix`: 5×5 单位矩阵正确分配

### 5. MetricsAccumulator 测试 (纯 Rust)
- **目的**: 验证批量评估指标累积器
- **测试项**:
  - `metrics_accumulator_perfect_batch_pck`: 完美批次 PCK = 1.0
  - `metrics_accumulator_is_additive_half_correct`: 50% 正确时 PCK = 0.5

## 具体技术实现

### 关键流程

```rust
// PCK 计算
fn compute_pck(pred: &[[f64; 2]], gt: &[[f64; 2]], threshold: f64) -> f64 {
    let correct = pred.iter().zip(gt.iter())
        .filter(|(p, g)| {
            let dx = p[0] - g[0];
            let dy = p[1] - g[1];
            (dx * dx + dy * dy).sqrt() <= threshold
        })
        .count();
    correct as f64 / n as f64
}

// OKS 计算
fn compute_oks(pred: &[[f64; 2]], gt: &[[f64; 2]], sigma: f64, scale: f64) -> f64 {
    let denom = 2.0 * scale * scale * sigma * sigma;
    let sum: f64 = pred.iter().zip(gt.iter())
        .map(|(p, g)| {
            let dx = p[0] - g[0];
            let dy = p[1] - g[1];
            (-(dx * dx + dy * dy) / denom).exp()
        })
        .sum();
    sum / n as f64
}

// 匈牙利算法 (贪心版本)
fn greedy_assignment(cost: &[Vec<f64>]) -> Vec<usize> {
    cost.iter()
        .map(|row| {
            row.iter().enumerate()
                .min_by(|(_, a), (_, b)| a.partial_cmp(b).unwrap())
                .map(|(col, _)| col)
                .unwrap_or(0)
        })
        .collect()
}
```

### 数据结构

**EvalMetrics** (来自 `src/metrics.rs`，tch-backend):
```rust
pub struct EvalMetrics {
    pub mpjpe: f64,      // 平均关节位置误差
    pub pck_at_05: f64,  // PCK@0.5
    pub gps: f64,        // 几何感知分数
}
```

**MetricsResult**:
```rust
pub struct MetricsResult {
    pub pck: f32,        // PCK@0.2
    pub oks: f32,        // 对象关键点相似度
    pub num_keypoints: usize,
    pub num_samples: usize,
}
```

**MetricsAccumulator**:
```rust
pub struct MetricsAccumulator {
    pck_sum: f64,
    oks_sum: f64,
    num_keypoints: usize,
    num_samples: usize,
    pck_threshold: f32,  // 默认 0.2
}
```

**COCO_KP_SIGMAS** (17 个关节的标准 sigma 值):
```rust
pub const COCO_KP_SIGMAS: [f32; 17] = [
    0.026, // nose
    0.025, // left_eye
    0.025, // right_eye
    0.035, // left_ear
    0.035, // right_ear
    0.079, // left_shoulder
    0.079, // right_shoulder
    0.072, // left_elbow
    0.072, // right_elbow
    0.062, // left_wrist
    0.062, // right_wrist
    0.107, // left_hip
    0.107, // right_hip
    0.087, // left_knee
    0.087, // right_knee
    0.089, // left_ankle
    0.089, // right_ankle
];
```

### 评估指标公式

**PCK (Percentage of Correct Keypoints)**:
```
PCK@α = (正确关键点数) / (总关键点数)
其中关键点正确当: ||pred - gt||₂ ≤ α × torso_diameter
```

**OKS (Object Keypoint Similarity)**:
```
OKS = Σᵢ exp(-dᵢ² / (2·s²·kᵢ²)) · δ(vᵢ>0) / Σᵢ δ(vᵢ>0)
其中:
- dᵢ: 第 i 个关键点的欧氏距离
- s: 对象尺度 (sqrt(面积))
- kᵢ: 第 i 个关键点的 sigma 值
- vᵢ: 可见性标志
```

**MPJPE (Mean Per Joint Position Error)**:
```
MPJPE = (1/N) Σᵢ ||predᵢ - gtᵢ||₂
```

## 关键代码路径与文件引用

### 被测试代码
- **`src/metrics.rs`**: 评估指标模块实现
  - `EvalMetrics` - 评估指标结构 (tch-backend)
  - `MetricsResult` - 指标结果
  - `MetricsAccumulator` - 累积器
  - `compute_pck` - PCK 计算
  - `compute_oks` - OKS 计算
  - `compute_per_joint_pck` - 每关节 PCK
  - `hungarian_assignment` - 匈牙利算法
  - `COCO_KP_SIGMAS` - COCO 关节 sigma 值

### 测试结构
```rust
// tch-backend 依赖测试
#[cfg(feature = "tch-backend")]
mod eval_metrics_tests {
    use wifi_densepose_train::metrics::EvalMetrics;
    // ...
}

// 纯 Rust 测试（无特性门控）
// PCK, OKS, Hungarian 测试直接内联
```

### 相关文件
```
wifi-densepose-train/
├── src/
│   ├── metrics.rs       # 指标实现
│   ├── lib.rs           # 条件编译导出
│   └── ...
└── tests/
    ├── test_metrics.rs  # 本文件
    └── ...
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `tch` (可选) | EvalMetrics 测试需要 |
| `ndarray` | 数组操作（被测试代码使用） |
| `petgraph` | 图算法（匈牙利算法使用） |
| `ruvector_mincut` | 动态最小割（多帧匹配） |

### 内部依赖
| 模块 | 用途 |
|------|------|
| `wifi_densepose_train::metrics::*` | 被测试的指标函数 |

### 匈牙利算法复杂度
- **时间复杂度**: O(n³) 经典实现
- **测试使用**: 贪心简化版本 O(n²)，适用于非竞争最小值场景

## 风险、边界与改进建议

### 潜在风险

1. **浮点数比较精度**
   - 风险: `epsilon = 1e-9` 可能在不同平台上不一致
   - 缓解: 使用相对容差而非绝对容差

2. **匈牙利算法简化版限制**
   - 风险: 测试使用贪心算法，非最优解
   - 缓解: 测试场景设计为贪心即最优（单位矩阵、置换矩阵）

3. **OKS 尺度敏感性**
   - 风险: `scale = 1.0` 可能不反映真实对象尺度
   - 缓解: 测试使用固定尺度，生产代码使用边界框面积

4. **COCO sigma 值硬编码**
   - 风险: 17 个关节的 sigma 值与 COCO 数据集绑定
   - 缓解: 使用 `COCO_KP_SIGMAS` 常量，易于修改

### 边界情况

1. **零关键点**
   - 处理: `compute_pck` 返回 0.0

2. **全不可见关键点**
   - 处理: `MetricsAccumulator` 中 `oks_den == 0` 时返回 1.0

3. **空成本矩阵**
   - 已测试: `hungarian_assignment` 返回空向量

4. **非方阵成本矩阵**
   - 实现: 匈牙利算法支持非方阵（填充到方阵）

### 改进建议

1. **增加多关节 PCK 测试**
   ```rust
   #[test]
   fn per_joint_pck_varies_by_joint_type() {
       // 验证不同关节类型（如躯干 vs 四肢）的 PCK 差异
   }
   ```

2. **增加 OKS 阈值测试**
   ```rust
   #[test]
   fn oks_at_various_thresholds() {
       // 测试不同 OKS 阈值（0.5, 0.75, 0.9）
   }
   ```

3. **增加匈牙利算法压力测试**
   ```rust
   #[test]
   fn hungarian_large_matrix() {
       // 测试 100×100 成本矩阵性能
   }
   ```

4. **增加 MetricsAccumulator 并发测试**
   ```rust
   #[test]
   fn metrics_accumulator_thread_safety() {
       // 验证多线程更新累积器
   }
   ```

5. **增加真实场景测试**
   ```rust
   #[test]
   fn metrics_on_realistic_predictions() {
       // 使用模拟的真实预测数据测试
   }
   ```

### 测试覆盖率分析

| 功能 | 覆盖率 | 备注 |
|------|--------|------|
| EvalMetrics | 80% | 基本功能已覆盖 |
| PCK 计算 | 90% | 主要场景已覆盖 |
| OKS 计算 | 80% | 基础测试已覆盖 |
| 匈牙利算法 | 70% | 简化版测试，完整算法未测试 |
| MetricsAccumulator | 75% | 批处理已覆盖 |

### 相关文档
- `src/metrics.rs` - 指标实现
- `src/eval.rs` - 评估器（使用指标）
- COCO 关键点评估标准文档
