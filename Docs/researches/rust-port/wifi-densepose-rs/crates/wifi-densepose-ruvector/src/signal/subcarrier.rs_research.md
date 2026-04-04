# subcarrier.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位与上下文

`subcarrier.rs` 是 `wifi-densepose-ruvector` crate 中 `signal` 模块的核心组件，实现了 **ADR-017** 架构中的第1个集成点（子载波分区）。该文件负责使用图最小割算法将子载波划分为敏感（高身体运动相关性）和不敏感（静态多径或噪声主导）两组。

**在系统架构中的位置：**
```
子载波敏感度分数 → [subcarrier.rs:mincut_subcarrier_partition] → (敏感组, 不敏感组)
                            ↓
              [subcarrier.rs:subcarrier_importance_weights] → 重要性权重向量
```

### 1.2 核心职责

1. **图最小割分区**：构建子载波相似性图，使用最小割算法分离高低敏感度子载波
2. **虚拟源汇构造**：添加虚拟源点和汇点使图连通，便于最小割求解
3. **重要性权重计算**：将分区结果转换为下游模块可用的权重向量

### 1.3 解决的问题

- **子载波质量差异**：WiFi CSI中不同子载波对身体运动的响应差异巨大
- **多径干扰**：某些子载波受静态多径主导，不适合运动检测
- **自适应选择**：根据实际环境动态选择最优子载波子集

---

## 2. 功能点目的

### 2.1 主要功能

| 功能 | 目的 | 输入 | 输出 |
|------|------|------|------|
| `mincut_subcarrier_partition` | 图最小割子载波分区 | 敏感度分数数组 | (敏感索引, 不敏感索引) |
| `subcarrier_importance_weights` | 计算重要性权重 | 敏感度分数数组 | 权重向量 |

### 2.2 算法原理

**图最小割（Min-Cut）分区：**

1. **图构造**：
   - 节点：每个子载波一个节点（0..n-1）
   - 虚拟源点：节点n
   - 虚拟汇点：节点n+1

2. **边权重**：
   - 源点→子载波：敏感度≥均值时，权重=|敏感度|+1e-6
   - 子载波→汇点：敏感度<均值时，权重=|敏感度|+1e-6
   - 子载波i↔子载波j：权重=1/|敏感度i-敏感度j|（逆差异）

3. **最小割**：
   - 割断总权重最小的边集，分离源侧和汇侧
   - 源侧节点→敏感组
   - 汇侧节点→不敏感组

**重要性权重计算：**
- 敏感子载波：weight = 1.0 + (sensitivity / max_sensitivity).min(1.0)
- 不敏感子载波：weight = 0.5

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 输入
sensitivity: &[f32]  // 每个子载波的敏感度分数

// 中间结构
edges: Vec<(u64, u64, f64)>  // (源, 目标, 权重)边列表
DynamicMinCut                   // 最小割求解器

// 输出
(Vec<usize>, Vec<usize>)        // (敏感索引, 不敏感索引)
Vec<f32>                        // 重要性权重
```

### 3.2 核心算法流程

#### 3.2.1 mincut_subcarrier_partition

```rust
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>) {
    let n = sensitivity.len();
    
    // 1. 边界处理
    if n == 0 { return (Vec::new(), Vec::new()); }
    if n == 1 { return (vec![0], Vec::new()); }

    // 2. 定义虚拟源汇
    let source = n as u64;
    let sink = (n + 1) as u64;
    let mean_sens: f32 = sensitivity.iter().sum::<f32>() / n as f32;

    // 3. 构建边列表
    let mut edges: Vec<(u64, u64, f64)> = Vec::new();

    // 3.1 源点/汇点连接
    for i in 0..n {
        let cap = (sensitivity[i] as f64).abs() + 1e-6;
        if sensitivity[i] >= mean_sens {
            edges.push((source, i as u64, cap));
        } else {
            edges.push((i as u64, sink, cap));
        }
    }

    // 3.2 子载波间边（逆差异权重）
    let threshold = 0.1_f64;
    for i in 0..n {
        for j in (i + 1)..n {
            let diff = (sensitivity[i] - sensitivity[j]).abs() as f64;
            let weight = if diff > 1e-9 { 1.0 / diff } else { 1e6_f64 };
            if weight > threshold {
                edges.push((i as u64, j as u64, weight));
                edges.push((j as u64, i as u64, weight));  // 双向边
            }
        }
    }

    // 4. 构建最小割求解器
    let mc: DynamicMinCut = match MinCutBuilder::new()
        .exact()
        .with_edges(edges)
        .build() {
        Ok(mc) => mc,
        Err(_) => {
            // 回退：中点分割
            let mid = n / 2;
            return ((0..mid).collect(), (mid..n).collect());
        }
    };

    // 5. 解析割边
    let cut = mc.cut_edges();
    // ... 分类节点到两侧

    // 6. 分配未分类节点
    // ...

    // 7. 根据平均敏感度确定哪一侧是"敏感"组
    let mean_of = |indices: &[usize]| -> f32 { /* ... */ };
    if mean_of(&side_a) >= mean_of(&side_b) {
        (side_a, side_b)
    } else {
        (side_b, side_a)
    }
}
```

#### 3.2.2 subcarrier_importance_weights

```rust
pub fn subcarrier_importance_weights(sensitivity: &[f32]) -> Vec<f32> {
    if sensitivity.is_empty() { return vec![]; }
    
    let (sensitive, _insensitive) = mincut_subcarrier_partition(sensitivity);
    let max_sens = sensitivity.iter().cloned()
        .fold(f32::NEG_INFINITY, f32::max)
        .max(1e-9);

    let mut weights = vec![0.5f32; sensitivity.len()];
    for &idx in &sensitive {
        weights[idx] = 1.0 + (sensitivity[idx] / max_sens).min(1.0);
    }
    weights
}
```

### 3.3 外部依赖详解

**ruvector-mincut crate (v2.0.4):**

```rust
use ruvector_mincut::{DynamicMinCut, MinCutBuilder};
```

| 组件 | 用途 | 方法 |
|------|------|------|
| `MinCutBuilder` | 构建最小割求解器 | `new()`, `exact()`, `with_edges()`, `build()` |
| `DynamicMinCut` | 动态最小割求解 | `cut_edges()` |

**MinCutBuilder配置：**
- `.exact()`: 使用精确算法（而非近似）
- `.with_edges(edges)`: 提供边列表
- `.build()`: 构造求解器，可能失败

**DynamicMinCut API:**
- `cut_edges()`: 返回割边列表，用于推断分区

### 3.4 关键代码路径

```
mincut_subcarrier_partition调用链：
  外部调用者
    ↓
  mincut_subcarrier_partition(sensitivity)
    ├── 边界检查（空/单元素）
    ├── 计算平均敏感度
    ├── 构建边列表
    │   ├── 源点/汇点连接（O(n)）
    │   └── 子载波间边（O(n²)）
    ├── MinCutBuilder构建
    │   └── 失败时回退到中点分割
    ├── cut_edges()获取割边
    ├── 解析节点分类
    ├── 分配未分类节点
    └── 根据平均敏感度确定敏感组

subcarrier_importance_weights调用链：
  外部调用者
    ↓
  subcarrier_importance_weights(sensitivity)
    ├── 空检查
    ├── 调用mincut_subcarrier_partition
    ├── 计算max_sens
    └── 构建权重向量
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前文件

**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/subcarrier.rs`

**关键行号：**
- 行 1-15: 模块文档注释
- 行 16: ruvector-mincut导入
- 行 36-143: `mincut_subcarrier_partition`函数
- 行 45-50: 边界处理
- 行 52-78: 边列表构建
- 行 80-87: MinCutBuilder使用与回退
- 行 89-128: 割边解析与节点分类
- 行 130-142: 敏感组确定
- 行 150-166: `subcarrier_importance_weights`函数

### 4.2 调用方文件

| 文件 | 用途 | 调用方式 |
|------|------|----------|
| `wifi-densepose-signal/src/subcarrier_selection.rs` | 子载波选择 | 类似实现 |
| `wifi-densepose-train/src/subcarrier.rs` | 训练数据预处理 | 插值相关 |

**参考实现**（来自`wifi-densepose-signal/src/subcarrier_selection.rs` 行183-240）：
```rust
pub fn mincut_subcarrier_partition(sensitivity: &[f32]) -> (Vec<usize>, Vec<usize>) {
    let n = sensitivity.len();
    if n < 4 {
        return ((0..n).collect(), Vec::new());
    }
    // 构建边...
    let mc = MinCutBuilder::new().exact().with_edges(edges).build();
    let (side_a, side_b) = mc.partition();  // 使用partition()而非cut_edges()
    // ...
}
```

### 4.3 模块导出

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/mod.rs`

```rust
pub use subcarrier::mincut_subcarrier_partition;
pub use subcarrier::subcarrier_importance_weights;
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```toml
# Cargo.toml
[dependencies]
ruvector-mincut = { workspace = true }  # v2.0.4
```

### 5.2 依赖关系图

```
subcarrier.rs
├── ruvector-mincut (workspace)
│   ├── MinCutBuilder
│   └── DynamicMinCut
├── std::collections::HashSet  // 节点分类
└── std::vec::Vec
```

### 5.3 与上游模块的交互

**输入来源：**
1. **敏感度分数**：来自方差比计算（motion_var / static_var）
2. **调用场景**：
   - 训练阶段：基于校准数据计算敏感度
   - 推理阶段：基于历史数据在线估计

**数据流：**
```
CSI运动数据 ──┐
              ├──→ 敏感度计算 → subcarrier.rs（分区） → (敏感组, 不敏感组)
CSI静态数据 ──┘              ↓
                        重要性权重 → 下游特征提取
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| O(n²)复杂度 | 中 | 子载波间边构建为O(n²) | n通常<100，可接受 |
| MinCutBuilder失败 | 低 | 构建失败时回退到中点分割 | 已在行82-86处理 |
| 边权重阈值 | 中 | 固定阈值0.1可能不适合所有场景 | 可参数化 |
| 未分类节点 | 低 | 割边未覆盖所有节点 | 已在行113-121处理 |
| 全等敏感度 | 低 | 所有敏感度相等时图无结构 | 回退处理 |

### 6.2 边界条件

**已处理的边界：**
- 空输入 → 返回两个空向量（行38-40）
- 单元素 → 归入敏感组（行41-43）
- MinCutBuilder失败 → 回退到中点分割（行82-86）
- 一侧为空 → 回退到中点分割（行124-128）
- 未分类节点 → 分配到较小一侧（行113-121）

**未显式处理的边界：**
- 敏感度包含NaN/Inf → 可能传播
- n极大（>1000）→ O(n²)内存爆炸
- 边权重全为0 → MinCutBuilder可能失败

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增加输入验证**
```rust
if sensitivity.iter().any(|s| !s.is_finite()) {
    return ((0..n).collect(), Vec::new());
}
```

2. **参数化边阈值**
```rust
pub fn mincut_subcarrier_partition_with_threshold(
    sensitivity: &[f32],
    edge_threshold: f64,
) -> (Vec<usize>, Vec<usize>) {
    // ...
}
```

3. **优化大n处理**
```rust
if n > 100 {
    // 使用近似算法或采样
    return approximate_partition(sensitivity);
}
```

#### 6.3.2 中期改进

1. **增量更新**
   - 支持敏感度分数的增量更新
   - 利用DynamicMinCut的动态特性

2. **多目标分区**
   - 支持多于2个分区（敏感、中等、不敏感）
   - 使用多路最小割

3. **置信度输出**
   - 返回分区置信度分数
   - 基于割边权重和

#### 6.3.3 长期改进

1. **学习型分区**
   - 用神经网络替代固定阈值
   - 端到端训练分区策略

2. **时序一致性**
   - 保持分区结果的时间连续性
   - 避免帧间抖动

3. **硬件加速**
   - 使用GPU加速最小割求解
   - 批处理多个分区请求

### 6.4 测试覆盖分析

**现有测试**（行168-235）：
- `partition_covers_all_indices`: 验证全覆盖
- `partition_empty_input`: 验证空输入
- `partition_single_element`: 验证单元素
- `test_importance_weights_empty`: 验证空权重
- `test_importance_weights_all_equal`: 验证等敏感度
- `test_importance_weights_sensitive_higher`: 验证敏感权重更高

**建议补充测试：**
1. NaN/Inf输入处理
2. 大规模输入性能
3. MinCutBuilder失败场景
4. 与参考实现的对比
5. 时序稳定性测试

### 6.5 与参考实现的差异

与`wifi-densepose-signal/src/subcarrier_selection.rs`的差异：

| 方面 | ruvector版本 | signal版本 |
|------|-------------|-----------|
| 小n处理 | n<2特殊处理 | n<4特殊处理 |
| 分区解析 | 使用cut_edges() | 使用partition() |
| 回退策略 | 中点分割 | 全部归入敏感组 |
| 边构建 | 双向边 | 单向边 |

**关键差异分析：**
- `partition()` vs `cut_edges()`: `partition()`直接返回两侧节点，更简洁
- 回退策略不同：可能导致不一致行为

**建议：** 统一两个实现，或明确各自的适用场景。

---

## 7. 相关ADR与文档

- **ADR-017**: RuVector v2.0.4 Integration — 定义了7个集成点，本文件实现第1点
- **参考文献**: WiDance (MobiCom 2017), WiGest (SenSys 2015)

---

## 8. 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.3.0 | 当前 | 初始实现，基于ruvector-mincut v2.0.4 |
