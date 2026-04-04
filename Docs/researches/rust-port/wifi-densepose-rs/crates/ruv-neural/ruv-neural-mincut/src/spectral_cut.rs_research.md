# spectral_cut.rs 深入研究

## 场景与职责

`spectral_cut.rs` 是 `ruv-neural-mincut` crate 的谱图理论模块，实现基于图拉普拉斯矩阵特征分解的图分割方法。该模块提供 Fiedler 向量计算、谱二分、Cheeger 常数计算等核心谱算法。

### 核心职责

1. **Fiedler 向量计算**：计算图拉普拉斯矩阵第二小特征值对应的特征向量
2. **谱二分**：基于 Fiedler 向量符号进行图分割
3. **Cheeger 常数计算**：计算图的等周数（isoperimetric number）
4. **Cheeger 边界**：提供谱分割质量的上下界估计

### 应用场景

- **图连通性分析**：Fiedler 值（代数连通度）反映图连通强度
- **图分割预处理**：为归一化割提供特征向量
- **网络鲁棒性评估**：Cheeger 常数反映网络瓶颈
- **理论分析**：Cheeger 不等式提供分割质量的理论保证

## 功能点目的

### 1. fiedler_decomposition 函数

**算法：带收缩的幂迭代（Power Iteration with Deflation）**

```
输入: BrainGraph
输出: Result<(fiedler_value, fiedler_vector)>

1. 验证：节点数 >= 2

2. 构建拉普拉斯矩阵 L = D - A：
   - D: 度矩阵（对角线）
   - A: 邻接矩阵

3. 估计最大特征值 lambda_max（幂迭代）

4. 构造移位矩阵 M = (lambda_max + 0.01) * I - L
   - M 的最大特征值对应 L 的最小特征值
   - 加 0.01 作为数值缓冲

5. 初始化随机向量 v，与全1向量正交化

6. 幂迭代（最多 1000 次）：
   w = M * v（矩阵向量乘法）
   与全1向量正交化（deflate）
   归一化 w
   计算 Rayleigh 商作为特征值估计
   若收敛（变化 < 1e-12），退出
   v = w

7. 计算 Fiedler 值 = shift - eigenvalue

8. 数值修正：将 (-1e-9, 0) 范围内的小负数截断为 0

9. 返回 (fiedler_value, v)
```

**数学原理**：
- 拉普拉斯矩阵 L 的最小特征值为 0，对应特征向量为全1向量
- 第二小特征值（Fiedler 值）反映图的代数连通度
- 移位技术将求第二小特征值转化为求移位矩阵的最大特征值

### 2. spectral_bisection 函数

**谱二分算法**：

```
输入: BrainGraph
输出: Result<MincutResult>

1. 计算 Fiedler 向量

2. 根据符号分区：
   - 正值 → 分区 A
   - 非正值 → 分区 B

3. 处理退化情况（所有符号相同）：
   - 将第一个节点放入 A
   - 其余放入 B

4. 计算割边和割值

5. 返回 MincutResult
```

**理论保证**：
- Cheeger 不等式：λ₂/2 ≤ h(G) ≤ √(2λ₂)
- 其中 λ₂ 是归一化 Fiedler 值，h(G) 是 Cheeger 常数

### 3. cheeger_constant 函数

**等周数计算**：

定义：
```
h(G) = min_{S ⊆ V, |S| ≤ |V|/2} cut(S, V\S) / vol(S)
```

**实现策略**：

```
若 n <= 16:
    // 精确枚举
    对于所有子集 mask ∈ [1, 2^n):
        若 popcount(mask) <= n/2:
            计算 vol(S) 和 cut(S, V\S)
            更新最小 h(G)
    返回 best_h
否则:
    // 谱近似
    使用 spectral_bisection 结果
    计算较小分区的体积
    返回 cut_value / vol_min
```

**复杂度**：
- 精确：O(2^n * n²)，仅适用于 n ≤ 16
- 近似：O(n³)，来自谱分解

### 4. cheeger_bound 函数

**Cheeger 不等式实现**：

对于归一化拉普拉斯矩阵：
```
lower_bound = fiedler_value / 2
upper_bound = sqrt(2 * fiedler_value)
```

**用途**：
- 评估谱分割的质量
- 提供最优割的理论边界
- 判断图是否具有良好的可分割性

### 5. 辅助函数

#### largest_eigenvalue
```rust
// 幂迭代求最大特征值
fn largest_eigenvalue(mat: &[Vec<f64>], n: usize, max_iter: usize) -> f64
```

#### deflate
```rust
// 从 v 中移除沿 u 的分量（正交化）
fn deflate(v: &mut [f64], u: &[f64])
// proj = <v, u>
// v = v - proj * u
```

#### dot / normalize
```rust
fn dot(a: &[f64], b: &[f64]) -> f64
fn normalize(v: &mut [f64])  // L2 归一化
```

## 具体技术实现

### 幂迭代收敛性

**收敛条件**：
```rust
if (eigenvalue - prev_eigenvalue).abs() < 1e-12 {
    break;
}
```

**收敛速度**：
- 取决于特征值间隙（eigenvalue gap）
- 间隙越大，收敛越快
- 对于病态矩阵可能需要较多迭代

### 数值稳定性措施

1. **移位缓冲**：`shift = lambda_max + 0.01`
   - 避免移位矩阵奇异
   - 提供数值稳定性

2. **Fiedler 值修正**：
   ```rust
   let fiedler_value = if fiedler_value < 0.0 && fiedler_value > -1e-9 {
       0.0
   } else {
       fiedler_value
   };
   ```
   - 处理数值噪声导致的微小负数

3. **随机初始化**：
   ```rust
   let mut v: Vec<f64> = (0..n).map(|i| (i as f64 + 1.0).sin()).collect();
   ```
   - 使用确定性但非均匀的初始向量
   - 避免与特征向量正交导致收敛失败

### 拉普拉斯矩阵构建

```rust
let mut laplacian = vec![vec![0.0; n]; n];
for i in 0..n {
    let degree: f64 = adj[i].iter().sum();
    laplacian[i][i] = degree;  // 度矩阵对角线
    for j in 0..n {
        laplacian[i][j] -= adj[i][j];  // 减去邻接矩阵
    }
}
```

**性质验证**：
- 每行和为 0（L * 1 = 0）
- 对称半正定
- 特征值非负

## 关键代码路径与文件引用

### 内部依赖
无（纯算法实现，不依赖本 crate 其他模块）

### 外部依赖（ruv-neural-core）
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraph` | `ruv_neural_core::graph` | 输入图类型 |
| `MincutResult` | `ruv_neural_core::topology` | 结果类型 |
| `Result`, `RuvNeuralError` | `ruv_neural_core` | 错误处理 |

### 调用关系图
```
fiedler_decomposition
    ├── BrainGraph::adjacency_matrix
    ├── largest_eigenvalue (power iteration)
    │       ├── dot
    │       └── normalize
    └── deflate (迭代中多次调用)
        ├── dot
        └── normalize

spectral_bisection
    └── fiedler_decomposition

cheeger_constant
    ├── spectral_bisection (n > 16)
    └── BrainGraph::adjacency_matrix (n <= 16)

cheeger_bound
    └── 纯数学计算
```

## 依赖与外部交互

### Crate 依赖
- **ruv-neural-core**: 核心数据类型和错误处理

### 标准库
- 纯 Rust 标准库实现，无外部数学库依赖

### 测试覆盖

| 测试用例 | 目的 |
|----------|------|
| `test_fiedler_path_p3` | P3 路径图 Fiedler 值验证（理论值 = 1.0） |
| `test_cheeger_bounds_hold` | Cheeger 不等式验证 |
| `test_spectral_bisection_barbell` | 杠铃图分割测试 |
| `test_cheeger_bound_values` | 边界函数正确性 |

## 风险、边界与改进建议

### 当前风险

1. **幂迭代收敛慢**
   - 对于特征值间隙小的图，收敛可能需要大量迭代
   - 当前最大 1000 次可能不足
   - 建议：添加自适应迭代限制或切换到 Lanczos 算法

2. **稠密矩阵存储**
   - 使用 Vec<Vec<f64>> 存储拉普拉斯矩阵
   - 对于大图（n > 1000）内存消耗大
   - 建议：使用稀疏矩阵格式（CSR/CSC）

3. **精确枚举限制**
   - Cheeger 常数精确计算限制在 n ≤ 16
   - 对于中等规模图（16 < n < 100）无精确解
   - 建议：添加其他近似算法（如模拟退火）

4. **数值精度**
   - 使用 f64，但对于病态矩阵可能精度不足
   - 建议：添加条件数检查和警告

### 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| n = 2 | 正常处理 | Fiedler 值 = 2 * 边权重 |
| 不连通图 | Fiedler 值 = 0 | 谱分割无意义，应检测 |
| 完全图 | Fiedler 值 = n/(n-1) | 正常 |
| 空图 | 返回错误 | 符合预期 |

### 改进建议

1. **Lanczos 算法实现**
   ```rust
   // 对于大规模图，使用 Lanczos 算法替代幂迭代
   pub fn fiedler_decomposition_lanczos(graph: &BrainGraph) -> Result<(f64, Vec<f64>)> {
       // O(kn) 复杂度，k 为迭代次数
       // 比幂迭代更快更稳定
   }
   ```

2. **稀疏矩阵支持**
   ```rust
   // 使用 sprs crate 或自定义 CSR 格式
   pub fn fiedler_decomposition_sparse(graph: &BrainGraph) -> Result<(f64, Vec<f64>)> {
       // 仅存储非零元素
       // 大幅减少内存使用
   }
   ```

3. **多重特征值处理**
   ```rust
   // 计算前 k 个特征值和特征向量
   pub fn spectral_decomposition_k(graph: &BrainGraph, k: usize) 
       -> Result<(Vec<f64>, Vec<Vec<f64>>)>
   ```

4. **Cheeger 常数近似改进**
   ```rust
   // 使用模拟退火或谱聚类改进近似
   pub fn cheeger_constant_sa(graph: &BrainGraph, iterations: usize) -> f64 {
       // 对于中等规模图提供更好的近似
   }
   ```

5. **收敛诊断**
   ```rust
   pub struct FiedlerResult {
       pub value: f64,
       pub vector: Vec<f64>,
       pub iterations: usize,
       pub residual: f64,      // 残差范数
       pub converged: bool,    // 是否收敛
   }
   ```

6. **预处理支持**
   ```rust
   // 添加对角预处理改善收敛
   pub fn fiedler_decomposition_preconditioned(
       graph: &BrainGraph,
       preconditioner: PreconditionerType,
   ) -> Result<(f64, Vec<f64>)>
   ```

7. **GPU 加速**
   ```rust
   // 使用 CUDA/OpenCL 加速矩阵运算
   #[cfg(feature = "gpu")]
   pub fn fiedler_decomposition_gpu(graph: &BrainGraph) -> Result<(f64, Vec<f64>)>
   ```
