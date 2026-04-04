# metrics.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`metrics.rs` 是 WiFi-DensePose 训练管道的**核心评估指标模块**，负责计算人体姿态估计任务中的关键性能指标。该模块在验证阶段被调用，用于量化模型预测与真实标注之间的差异，是模型选择、早停策略和超参数调优的依据。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **PCK 计算** | Percentage of Correct Keypoints，衡量关键点定位精度 |
| **OKS 计算** | Object Keypoint Similarity，COCO 标准评估指标 |
| **批量聚合** | 跨 mini-batch 累积指标，支持 epoch 级评估 |
| **多人匹配** | 实现 Hungarian 算法和 min-cut 算法进行预测-真值匹配 |
| **跨域评估** | 支持 MERIDIAN 架构下的跨域泛化性评估 |

### 1.3 使用场景

```
训练流程中的调用位置:
Trainer::train() 
  └── 每个 epoch 结束
       └── 验证数据集遍历
            └── MetricsAccumulator::update()  # 逐样本更新
       └── MetricsAccumulator::finalize()     # 生成 MetricsResult
            └── 早停判断 / 最优模型保存
```

---

## 2. 功能点目的

### 2.1 PCK@0.2 (Percentage of Correct Keypoints)

**目的**: 衡量关键点预测位置与真实位置的接近程度。

**判定标准**: 
```
关键点正确 ⟺ ‖pred_j - gt_j‖₂ ≤ threshold × torso_size
```

- `threshold`: 默认为 0.2 (20%)
- `torso_size`: 左髋到右肩的欧氏距离（像素空间）
- 当参考关节不可见时，回退到 `0.1 × image_diagonal`

**代码实现**:
```rust
// Line 338-370: compute_pck()
let torso = torso_diameter_pck(gt_kpts, visibility);
let norm = if torso > 1e-6 { torso } else { 1.0_f32 };
let dist_threshold = threshold * norm;
```

### 2.2 OKS (Object Keypoint Similarity)

**目的**: COCO 官方评估标准，考虑关节难度差异（如眼睛比脚踝更容易定位）。

**公式**:
```
OKS = Σᵢ exp(-dᵢ² / (2·s²·kᵢ²)) · δ(vᵢ>0) / Σᵢ δ(vᵢ>0)
```

- `dᵢ`: 第 i 个关键点的预测-真实距离
- `s`: 目标尺度（√area）
- `kᵢ`: 第 i 个关节的 sigma 值（来自 COCO 标准）

**COCO 关节 Sigma 值** (Line 33-51):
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

### 2.3 多人匹配算法

#### 2.3.1 Hungarian 算法 (O(n³))

**目的**: 解决预测人员与真值人员之间的最优分配问题。

**实现位置**: Line 563-661 `hungarian_assignment()`

**算法流程**:
1. 将非方阵成本矩阵填充为方阵（使用 `inf`）
2. 使用势函数法（Kuhn-Munkres）寻找最小成本增广路径
3. 去除填充的虚拟节点，返回实际匹配

**成本矩阵构建** (Line 813-830):
```rust
pub fn build_oks_cost_matrix(...) -> Vec<Vec<f32>> {
    let mut matrix = vec![vec![1.0_f32; n_gt]; n_pred];
    for i in 0..n_pred {
        for j in 0..n_gt {
            let oks = compute_oks(...);
            matrix[i][j] = 1.0 - oks;  // 高 OKS = 低成本
        }
    }
    matrix
}
```

#### 2.3.2 Min-Cut 动态匹配器

**目的**: 视频序列中人员进出场景时的增量式匹配更新。

**实现位置**: Line 685-791 `DynamicPersonMatcher`

**复杂度优势**:
- Hungarian: O(n³) 每次重建
- Min-Cut: O(n^{1.5} log n) 增量更新

**图结构**:
```
Source(0) → pred_i (capacity = LARGE_CAP)
pred_i → gt_j (capacity = LARGE_CAP - cost)
gt_j → Sink (capacity = LARGE_CAP)
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 MetricsResult

```rust
// Line 60-80
#[derive(Debug, Clone)]
pub struct MetricsResult {
    pub pck: f32,              // PCK@0.2 (0-1)
    pub oks: f32,              // 平均 OKS (0-1)
    pub num_keypoints: usize,  // 评估的关键点总数
    pub num_samples: usize,    // 评估的样本数
}
```

#### 3.1.2 MetricsAccumulator

```rust
// Line 123-134
pub struct MetricsAccumulator {
    pck_sum: f64,          // PCK 分数累积和
    oks_sum: f64,          // OKS 分数累积和
    num_keypoints: usize,  // 关键点计数
    num_samples: usize,    // 样本计数
    pck_threshold: f32,    // PCK 阈值（默认 0.2）
}
```

#### 3.1.3 MetricsResultDetailed (Spec V2)

```rust
// Line 882-894
#[derive(Debug, Clone)]
pub struct MetricsResultDetailed {
    pub pck_02: f32,              // PCK@0.2
    pub per_joint_pck: [f32; 17], // 逐关节 PCK
    pub oks: f32,                 // 平均 OKS
    pub num_samples: usize,       // 样本数
    pub num_visible_keypoints: usize, // 可见关键点数
}
```

### 3.2 关键算法流程

#### 3.2.1 单样本更新流程

```rust
// Line 165-231: MetricsAccumulator::update()
pub fn update(&mut self, pred_kp: &Array2<f32>, gt_kp: &Array2<f32>, visibility: &Array1<f32>) {
    // 1. 计算边界框对角线
    let bbox_diag = bounding_box_diagonal(gt_kp, visibility, num_joints);
    let safe_diag = bbox_diag.max(1e-3);  // 防止除零
    
    // 2. 逐关节计算
    for j in 0..num_joints {
        if visibility[j] < 0.5 { continue; }  // 跳过不可见关节
        
        // 2.1 计算欧氏距离
        let dist = ((dx*dx + dy*dy) as f32).sqrt();
        
        // 2.2 PCK 判定
        if dist <= self.pck_threshold * safe_diag {
            pck_correct += 1;
        }
        
        // 2.3 OKS 计算（高斯核）
        let exp_arg = -(dist*dist) / (two_sigma_sq * area + 1e-10);
        oks_num += exp_arg.exp();
        oks_den += 1.0;
    }
    
    // 3. 累加到总计
    self.pck_sum += sample_pck;
    self.oks_sum += sample_oks;
}
```

#### 3.2.2 Hungarian 算法实现

```rust
// Line 563-661
pub fn hungarian_assignment(cost_matrix: &[Vec<f32>]) -> Vec<(usize, usize)> {
    // 1. 填充为方阵
    let n = n_rows.max(n_cols);
    let mut c = vec![vec![inf; n]; n];
    
    // 2. 势函数初始化
    let mut u = vec![0.0_f64; n + 1];  // 行势
    let mut v = vec![0.0_f64; n + 1];  // 列势
    let mut p = vec![0_usize; n + 1];  // 匹配关系
    
    // 3. 逐行增广
    for i in 1..=n {
        // Dijkstra 风格的最短增广路径
        loop {
            // 更新势函数
            for j in 0..=n {
                if used[j] {
                    u[p[j]] += delta;
                    v[j] -= delta;
                }
            }
            // 找到自由列则增广
            if p[j0] == 0 { break; }
        }
    }
}
```

#### 3.2.3 Min-Cost Flow 实现 (V2)

```rust
// Line 1017-1141
pub fn hungarian_assignment_v2(cost_matrix: &Array2<f32>) -> Vec<usize> {
    // 1. 构建图
    let (mut graph, source, sink) = build_mcf_graph(cost_matrix);
    
    // 2. SPFA 最短路增广
    loop {
        // SPFA 找最短路径
        while let Some(u) = q.pop_front() {
            for e in graph.edges(NodeIndex::new(u)) {
                if cap[eidx] > 0 && dist[u] + cost < dist[v] - 1e-9 {
                    // 松弛操作
                }
            }
        }
        // 增广并更新残量
    }
}
```

### 3.3 边界处理策略

| 场景 | 处理方式 | 代码位置 |
|------|----------|----------|
| 无可见关键点 | PCK = 1.0 (无错误证据) | Line 216-218 |
| 边界框退化为点 | 使用 1e-3 最小对角线 | Line 176 |
| OKS 分母为零 | 返回 0.0 | Line 1000 |
| 空成本矩阵 | 返回空匹配 | Line 564-571 |
| 非方阵匹配 | 填充 `inf` 后处理 | Line 577-582 |

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
metrics.rs
├── 外部依赖
│   ├── ndarray (数组运算)
│   ├── petgraph (图算法 - MCF)
│   └── ruvector_mincut (动态 min-cut)
├── 内部依赖
│   └── config.rs (TrainingConfig)
└── 被调用方
    ├── trainer.rs (训练循环)
    ├── eval.rs (跨域评估)
    └── proof.rs (证明验证)
```

### 4.2 关键函数调用链

**训练验证流程**:
```
trainer.rs:Trainer::train()
  └── 验证阶段
       ├── metrics.rs:MetricsAccumulator::new(0.2)
       ├── metrics.rs:MetricsAccumulator::update() [逐样本]
       └── metrics.rs:MetricsAccumulator::finalize()
            └── MetricsResult::is_better_than() [早停判断]
```

**多人匹配流程**:
```
eval.rs / 推理代码
  ├── metrics.rs:build_oks_cost_matrix() [构建成本矩阵]
  ├── metrics.rs:hungarian_assignment() [V1 - 单帧]
  └── metrics.rs:DynamicPersonMatcher::new() [V2 - 视频]
       ├── MinCutBuilder::new().exact().with_edges()
       └── DynamicPersonMatcher::assign() [增量更新]
```

### 4.3 文件位置

| 文件 | 路径 |
|------|------|
| 主模块 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/metrics.rs` |
| 训练器 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/trainer.rs` |
| 配置 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/config.rs` |
| 评估 | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/eval.rs` |

---

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 | 版本约束 |
|-------|------|----------|
| `ndarray` | N 维数组运算 | `^0.15` |
| `petgraph` | 图数据结构 | `^0.6` |
| `ruvector_mincut` | 动态 min-cut 算法 | 内部 crate |
| `approx` | 浮点数近似比较 | 测试依赖 |

### 5.2 与 tch-backend 的交互

```rust
// lib.rs Line 61-70
#[cfg(feature = "tch-backend")]
pub mod metrics;
```

该模块仅在启用 `tch-backend` 特性时编译，因为指标计算依赖于训练流程，而训练流程需要 PyTorch 后端。

### 5.3 与训练配置的交互

```rust
// config.rs 相关字段
pub struct TrainingConfig {
    pub num_keypoints: usize,      // 默认 17 (COCO)
    pub heatmap_size: usize,       // 默认 56
    pub val_every_epochs: usize,   // 默认 1
    pub early_stopping_patience: usize, // 默认 10
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 浮点精度累积误差

**描述**: `MetricsAccumulator` 使用 `f64` 累加大量样本的 PCK/OKS 分数，在超长 epoch 中可能产生精度损失。

**缓解**: 当前实现使用 `f64` 而非 `f32`，但极端情况下（>1M 样本）仍可能出现问题。

**建议**: 考虑使用 Kahan 求和或分段累加。

#### 风险 2: Min-Cut 库依赖

**描述**: `DynamicPersonMatcher` 依赖 `ruvector_mincut` 内部 crate，该 crate 的 API 稳定性未经验证。

**缓解**: 保留了 Hungarian 算法的纯 Rust 实现作为后备。

**建议**: 添加 fallback 机制，当 min-cut 失败时自动切换到 Hungarian。

#### 风险 3: 线程安全性

**描述**: `MetricsAccumulator` 未实现 `Sync`，多线程评估时需要每个线程一个实例。

**代码注释** (Line 119-122):
```rust
/// # Thread safety
/// `MetricsAccumulator` is not `Sync`; create one per thread and merge if
/// running multi-threaded evaluation.
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| `visibility[j] == 0` | 跳过该关节 | 正确 |
| `visibility[j] == 0.5` | 视为可见 | 边界模糊 |
| `torso_size == 0` | 回退到单位归一化 | 可能不合理 |
| `area == 0` | OKS 返回 0.0 | 正确 |
| 预测/真值人数不等 | Hungarian 处理 | 可能遗漏部分匹配 |

### 6.3 改进建议

#### 建议 1: 添加更多 PCK 阈值

当前仅支持 PCK@0.2，建议添加 PCK@0.1、PCK@0.5 等常见阈值：

```rust
pub struct MultiPckResult {
    pub pck_01: f32,
    pub pck_02: f32,
    pub pck_05: f32,
}
```

#### 建议 2: 优化 Hungarian 算法内存

当前实现分配了完整的 `n×n` 成本矩阵，对于矩形矩阵可以优化：

```rust
// 当前
let mut c = vec![vec![inf; n]; n];

// 优化: 仅存储实际需要的部分
let mut c = vec![Vec::with_capacity(n_cols); n_rows];
```

#### 建议 3: 添加 AP (Average Precision) 计算

当前仅支持 OKS 和 PCK，建议添加 COCO 风格的 AP 计算：

```rust
pub fn compute_ap_oks(
    predictions: &[Array2<f32>],
    ground_truth: &[Array2<f32>],
    oks_thresholds: &[f32],  // [0.5, 0.55, ..., 0.95]
) -> f32
```

#### 建议 4: 批处理优化

当前 `compute_per_joint_pck` 逐样本处理，可以利用 ndarray 的广播机制优化：

```rust
// 当前: 逐样本循环
for (pred, (gt, vis)) in pred_batch.iter().zip(...) { ... }

// 优化: 向量化运算
let dists = ((preds - gts).powi(2)).sum_axis(Axis(2)).sqrt();
```

### 6.4 测试覆盖

当前测试覆盖良好，包括：

- 完美预测 (PCK=1.0, OKS=1.0)
- 全不可见关节
- 远距离预测
- 空累加器
- Hungarian 算法各种矩阵形状
- Min-Cut 匹配器

**建议添加**:
- 大规模数据性能测试
- 多线程并发测试
- 数值稳定性边界测试

---

## 7. 版本历史与变更

| 版本 | 变更内容 |
|------|----------|
| V1 | 基础 PCK/OKS 计算 |
| V2 | 添加 Hungarian 算法 |
| V3 | 添加 DynamicPersonMatcher (min-cut) |
| Spec | 添加 ArrayView API、MCF V2、MetricsAccumulatorV2 |

---

*文档生成时间: 2026-04-05*
*基于代码版本: rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/metrics.rs (1664 lines)*
