# spectral.rs 研究文档

## 场景与职责

`spectral.rs` 是 `ruv-neural-graph` crate 的谱图理论分析模块，实现图 Laplacian 矩阵计算和特征值分析。该模块提供代数连通性（Fiedler 值）计算，用于评估脑网络的连通性和同步能力，是网络神经科学中重要的拓扑指标。

**核心职责：**
1. 计算组合 Laplacian 矩阵（L = D - A）
2. 计算归一化 Laplacian 矩阵（L_norm = D^{-1/2} L D^{-1/2}）
3. 使用幂迭代法计算 Fiedler 值（第二小特征值）
4. 计算谱间隙（Spectral Gap）

## 功能点目的

### 1. graph_laplacian 组合 Laplacian
构建图的组合 Laplacian 矩阵：
- 定义：`L = D - A`，其中 D 为度矩阵，A 为邻接矩阵
- 对角线元素：`L[i][i] = degree(i)`
- 非对角线元素：`L[i][j] = -weight(i,j)`
- 性质：半正定，行和为 0，最小特征值为 0

### 2. normalized_laplacian 归一化 Laplacian
构建对称归一化 Laplacian：
- 定义：`L_norm = D^{-1/2} L D^{-1/2}`
- 对角线元素：连通节点为 1，孤立节点为 0
- 非对角线元素：`L_norm[i][j] = -weight(i,j) / sqrt(degree(i) * degree(j))`
- 用途：处理度分布不均的图

### 3. fiedler_value Fiedler 值
计算图的代数连通性：
- 定义：Laplacian 的第二小特征值（λ₂）
- 意义：
  - λ₂ > 0：图连通
  - λ₂ = 0：图不连通
  - λ₂ 越大：图越"紧密"，同步能力越强
- 算法：投影幂迭代（Rayleigh 商迭代）

### 4. spectral_gap 谱间隙
计算谱间隙：
- 定义：λ₂ - λ₁（Laplacian 最小两个特征值之差）
- 由于 λ₁ = 0，谱间隙等于 Fiedler 值

### 5. compute_fiedler_rayleigh 核心算法
使用投影幂迭代计算 Fiedler 值：
- 估计最大特征值（Gershgorin 界）用于平移
- 构造 `M = alpha*I - L`
- 投影掉全1向量（对应 λ₁ = 0）
- 幂迭代求 M 的最大特征值
- Fiedler 值 = alpha - 最大特征值

## 具体技术实现

### 数据结构

```rust
// 无新增结构，返回 Vec<Vec<f64>> 表示矩阵

pub fn graph_laplacian(graph: &BrainGraph) -> Vec<Vec<f64>>
pub fn normalized_laplacian(graph: &BrainGraph) -> Vec<Vec<f64>>
pub fn fiedler_value(graph: &BrainGraph) -> f64
pub fn spectral_gap(graph: &BrainGraph) -> f64
```

### 关键算法

**组合 Laplacian 构建：**
```rust
let adj = graph.adjacency_matrix();
let mut laplacian = vec![vec![0.0; n]; n];

for i in 0..n {
    let degree: f64 = adj[i].iter().sum();
    laplacian[i][i] = degree;  // 对角线 = 度
    for j in 0..n {
        if i != j {
            laplacian[i][j] = -adj[i][j];  // 非对角线 = -权重
        }
    }
}
```

**归一化 Laplacian 构建：**
```rust
let degrees: Vec<f64> = (0..n).map(|i| adj[i].iter().sum()).collect();
let d_inv_sqrt: Vec<f64> = degrees
    .iter()
    .map(|&d| if d > 0.0 { 1.0 / d.sqrt() } else { 0.0 })
    .collect();

for i in 0..n {
    if degrees[i] > 0.0 { l_norm[i][i] = 1.0; }
    for j in 0..n {
        if i != j && adj[i][j] > 0.0 {
            l_norm[i][j] = -adj[i][j] * d_inv_sqrt[i] * d_inv_sqrt[j];
        }
    }
}
```

**投影幂迭代算法：**
```rust
fn compute_fiedler_rayleigh(laplacian: &[Vec<f64>], n: usize) -> f64 {
    // 1. 估计平移参数 alpha（Gershgorin 界）
    let alpha = laplacian.iter()
        .map(|row| row.iter().map(|x| x.abs()).sum())
        .fold(0.0_f64, |a, b| a.max(b)) * 1.1;
    
    // 2. 初始化随机向量，投影正交于全1向量
    let mut v: Vec<f64> = (0..n).map(|i| (i as f64 + 0.5).sin()).collect();
    project_out_ones(&mut v, inv_sqrt_n, n);
    normalize(&mut v);
    
    // 3. 幂迭代
    for _ in 0..max_iter {
        // w = (alpha*I - L) * v
        let mut w = vec![0.0; n];
        for i in 0..n {
            w[i] = alpha * v[i];
            for j in 0..n {
                w[i] -= laplacian[i][j] * v[j];
            }
        }
        
        // 投影正交于全1向量
        project_out_ones(&mut w, inv_sqrt_n, n);
        
        // Rayleigh 商
        let eigenvalue_m = v.iter().zip(w.iter()).map(|(a, b)| a * b).sum::<f64>();
        
        // 归一化并检查收敛
        normalize(&mut w);
        if convergence_check(&v, &w) {
            return (alpha - eigenvalue_m).max(0.0);
        }
        v = w;
    }
    
    // 返回最终估计
    (alpha - eigenvalue_m).max(0.0)
}
```

**投影操作：**
```rust
fn project_out_ones(v: &mut [f64], inv_sqrt_n: f64, _n: usize) {
    // 计算与全1向量的内积
    let dot: f64 = v.iter().sum::<f64>() * inv_sqrt_n;
    // 减去投影分量
    for x in v.iter_mut() {
        *x -= dot * inv_sqrt_n;
    }
}
```

### 数值参数

- `max_iter`: 1000（最大迭代次数）
- `tol`: 1e-10（收敛容差）
- `alpha_scale`: 1.1（Gershgorin 界缩放因子）

## 关键代码路径与文件引用

### 外部依赖
- `ruv_neural_core::graph::BrainGraph`: 输入图类型
- `BrainGraph::adjacency_matrix()`: 获取邻接矩阵
- `BrainGraph::num_nodes`: 节点数

### 关键代码位置
- 行 13-29: `graph_laplacian` 实现
- 行 34-59: `normalized_laplacian` 实现
- 行 69-96: `fiedler_value` 实现
- 行 98-103: `spectral_gap` 实现
- 行 110-201: `compute_fiedler_rayleigh` 核心算法
- 行 203-224: 辅助函数（投影、范数、归一化）
- 行 226-317: 单元测试

## 依赖与外部交互

### 上游调用方
- `dynamics.rs`: 
  - `fiedler_value()` 用于拓扑追踪和状态检测
- 网络连通性分析
- 同步能力评估

### 下游依赖
- `ruv-neural-core/src/graph.rs`:
  - `BrainGraph`: 图结构
  - `BrainGraph::adjacency_matrix()`: 邻接矩阵构建
  - `BrainGraph::num_nodes`: 节点数

### 测试覆盖
- `laplacian_row_sums_zero`: Laplacian 行和为 0
- `laplacian_diagonal_is_degree`: 对角线为度
- `normalized_laplacian_diagonal_connected`: 归一化对角线为 1
- `fiedler_value_connected_graph`: 连通图 Fiedler > 0
- `fiedler_value_disconnected_graph`: 不连通图 Fiedler ≈ 0
- `spectral_gap_equals_fiedler`: 谱间隙等于 Fiedler 值

## 风险、边界与改进建议

### 当前限制

1. **算法稳定性**: 幂迭代可能收敛慢或发散（虽然投影处理帮助）
2. **稠密矩阵**: 使用 `Vec<Vec<f64>>` 存储，大图内存效率低
3. **无稀疏优化**: 未利用脑网络的稀疏特性
4. **单特征值**: 仅计算 λ₂，未计算其他特征值/特征向量
5. **无数值库**: 未使用 LAPACK/ARPACK 等专业特征值库

### 边界条件

1. **单节点图**: `n < 2` 时返回 0
2. **完全图**: K_n 的 Fiedler 值为 n（理论值）
3. **不连通图**: 两个孤立分量的 Fiedler 值应为 0
4. **零度节点**: 归一化 Laplacian 中对角线为 0
5. **收敛失败**: 超过 max_iter 后返回当前估计

### 改进建议

1. **专业特征值库集成**
   ```rust
   // 使用 nalgebra 或 ndarray-linalg
   #[cfg(feature = "linalg")]
   pub fn fiedler_value_eig(graph: &BrainGraph) -> f64 {
       use ndarray_linalg::*;
       let l = graph_laplacian_ndarray(graph);
       let eigenvalues = l.eigvals().unwrap();
       // 排序取第二小
       eigenvalues.iter().nth(1).copied().unwrap_or(0.0)
   }
   ```

2. **稀疏矩阵支持**
   ```rust
   use sprs::{CsMat, CsVec};
   
   pub fn graph_laplacian_sparse(graph: &BrainGraph) -> CsMat<f64> {
       // 仅存储非零元素
       // 使用稀疏特征值求解器（如 Lanczos）
   }
   ```

3. **Fiedler 向量计算**
   ```rust
   pub fn fiedler_vector(graph: &BrainGraph) -> (f64, Vec<f64>) {
       // 返回特征值和对应的特征向量
       // 用于谱聚类和图分割
   }
   ```

4. **谱聚类支持**
   ```rust
   pub fn spectral_clustering(graph: &BrainGraph, k: usize) -> Vec<Vec<usize>> {
       // 计算前 k 个特征向量
       // 应用 k-means 聚类
   }
   ```

5. **收敛改进**
   ```rust
   // 使用 Rayleigh 商迭代（更快收敛）
   fn rayleigh_quotient_iteration(laplacian: &[Vec<f64>], n: usize) -> f64 {
       // 每步使用当前特征值估计作为平移
       // 立方收敛速度
   }
   ```

6. **特征值谱计算**
   ```rust
   pub fn laplacian_spectrum(graph: &BrainGraph, k: usize) -> Vec<f64> {
       // 计算前 k 个最小特征值
       // 使用子空间迭代或 Lanczos 算法
   }
   ```

7. **数值稳定性增强**
   ```rust
   // 使用更稳定的正交化（Gram-Schmidt 改进）
   fn modified_gram_schmidt(vectors: &mut [Vec<f64>]) {
       // 防止数值误差累积
   }
   ```

8. **谱图距离**
   ```rust
   pub fn spectral_distance(g1: &BrainGraph, g2: &BrainGraph) -> f64 {
       // 比较两个图的 Laplacian 特征值谱
       let s1 = laplacian_spectrum(g1, g1.num_nodes());
       let s2 = laplacian_spectrum(g2, g2.num_nodes());
       // 计算谱距离（如 L2 距离）
   }
   ```
