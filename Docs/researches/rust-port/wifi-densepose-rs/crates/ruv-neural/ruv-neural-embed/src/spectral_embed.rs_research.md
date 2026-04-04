# spectral_embed.rs 深度研究文档

## 场景与职责

`spectral_embed.rs` 实现了**基于图拉普拉斯特征向量的谱嵌入算法**，是神经嵌入管道的**结构编码层**。该模块通过分析脑连接图的谱特性（特征值/特征向量）捕获图的全局拓扑结构，特别适用于发现社区结构和节点位置编码。

### 核心使用场景
1. **社区检测**：利用 Fiedler 向量（第二小特征值对应特征向量）识别图的分割
2. **节点位置编码**：为每个脑区生成反映其在网络中位置的坐标
3. **图粗化/可视化**：降维后用于脑网络可视化
4. **图分类**：谱特征作为图级特征用于机器学习

### 谱嵌入数学基础
- **图拉普拉斯**：L = D - A（度矩阵 - 邻接矩阵）
- **归一化拉普拉斯**：L_norm = I - D^{-1/2} A D^{-1/2}
- **谱分解**：L = U Λ U^T，特征向量 U 构成嵌入基
- **Fiedler 值**：第二小特征值，反映图连通性

---

## 功能点目的

### 1. 归一化拉普拉斯计算 (normalized_laplacian)
- **目的**：构建对称归一化拉普拉斯矩阵
- **公式**：L_norm[i][j] = δ_ij - A[i][j] / sqrt(deg(i) * deg(j))
- **优势**：特征值范围 [0, 2]，数值稳定性好

### 2. 幂迭代特征向量提取 (smallest_eigenvectors)
- **目的**：计算前 k 个最小特征值对应的特征向量
- **技术**：位移幂迭代（shift-and-invert）
- **位移策略**：M = λ_max * I - L，将最小特征值问题转为最大特征值问题

### 3. 图级特征聚合
- **目的**：将节点级谱坐标转为图级嵌入
- **统计量**：每维度的 [mean, std, min, max]
- **输出维度**：dimension * 4

---

## 具体技术实现

### 关键数据结构

```rust
pub struct SpectralEmbedder {
    pub dimension: usize,           // 特征向量数量（嵌入维度）
    pub power_iterations: usize,    // 幂迭代次数（默认 100）
}
```

### 核心算法详解

#### 1. 归一化拉普拉斯构建
```rust
fn normalized_laplacian(adj: &[Vec<f64>], n: usize) -> Vec<Vec<f64>> {
    // 计算度向量
    let degrees: Vec<f64> = (0..n).map(|i| adj[i].iter().sum::<f64>()).collect();
    
    // D^{-1/2}
    let inv_sqrt_deg: Vec<f64> = degrees
        .iter()
        .map(|d| if *d > 1e-12 { 1.0 / d.sqrt() } else { 0.0 })
        .collect();
    
    // L_norm = I - D^{-1/2} A D^{-1/2}
    let mut laplacian = vec![vec![0.0; n]; n];
    for i in 0..n {
        for j in 0..n {
            if i == j {
                if degrees[i] > 1e-12 {
                    laplacian[i][j] = 1.0;
                }
            } else {
                laplacian[i][j] = -adj[i][j] * inv_sqrt_deg[i] * inv_sqrt_deg[j];
            }
        }
    }
    laplacian
}
```

**数值稳定性**：
- 使用 1e-12 阈值处理孤立节点（度为 0）
- 对称归一化保证特征值在 [0, 2] 范围内

#### 2. 位移幂迭代
```rust
fn smallest_eigenvectors(laplacian: &[Vec<f64>], n: usize, k: usize, iterations: usize) 
    -> Vec<Vec<f64>> {
    // Gershgorin 圆盘定理估计最大特征值
    let max_eig: f64 = (0..n)
        .map(|i| {
            let diag = laplacian[i][i];
            let off: f64 = (0..n)
                .filter(|&j| j != i)
                .map(|j| laplacian[i][j].abs())
                .sum();
            diag + off
        })
        .fold(0.0_f64, f64::max);
    
    // 位移矩阵：M = max_eig * I - L
    let shifted: Vec<Vec<f64>> = (0..n)
        .map(|i| (0..n)
            .map(|j| if i == j { max_eig - laplacian[i][j] } else { -laplacian[i][j] })
            .collect())
        .collect();
    
    // 对每个特征向量进行幂迭代 + 正交化
    for ev in 0..k {
        // 1. 初始化随机向量（正弦模式）
        let mut v: Vec<f64> = (0..n).map(|i| ((i + 1) as f64).sin()).collect();
        
        // 2. 对之前找到的特征向量正交化（Gram-Schmidt）
        for prev in &eigenvectors {
            let dot: f64 = v.iter().zip(prev.iter()).map(|(a, b)| a * b).sum();
            for i in 0..n { v[i] -= dot * prev[i]; }
        }
        
        // 3. 幂迭代
        for _ in 0..iterations {
            // w = shifted * v
            let mut w = vec![0.0; n];
            for i in 0..n {
                for j in 0..n {
                    w[i] += shifted[i][j] * v[j];
                }
            }
            
            // 再次正交化
            for prev in &eigenvectors { ... }
            
            // 归一化
            let norm = w.iter().map(|x| x * x).sum::<f64>().sqrt();
            if norm < 1e-12 { break; }
            for x in &mut w { *x /= norm; }
            v = w;
        }
        
        eigenvectors.push(v);
    }
}
```

**算法要点**：
- **位移策略**：将求最小特征值转为求最大特征值，收敛更快
- **Gershgorin 估计**：简单有效的上界估计
- **Deflation**：顺序提取特征向量，每次正交化保证线性无关
- **迭代次数**：固定 100 次，无自适应收敛判断

#### 3. 图级嵌入构建
```rust
pub fn embed_graph(&self, graph: &BrainGraph) -> Result<NeuralEmbedding> {
    // ... 计算拉普拉斯和特征向量
    
    // 跳过平凡特征向量（全 1 向量，对应特征值 0）
    let num_to_extract = (self.dimension + 1).min(n);
    let eigvecs = Self::smallest_eigenvectors(...);
    let useful: Vec<&Vec<f64>> = eigvecs.iter().skip(1).take(self.dimension).collect();
    
    // 每特征向量提取 4 个统计量
    let mut values = Vec::with_capacity(self.dimension * 4);
    for ev in &useful {
        let mean = ev.iter().sum::<f64>() / n as f64;
        let variance = ev.iter().map(|x| (x - mean).powi(2)).sum::<f64>() / n as f64;
        let std = variance.sqrt();
        let min = ev.iter().cloned().fold(f64::INFINITY, f64::min);
        let max = ev.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
        values.push(mean);
        values.push(std);
        values.push(min);
        values.push(max);
    }
    
    // 填充（如果特征向量不足）
    while values.len() < self.dimension * 4 {
        values.push(0.0);
    }
    
    NeuralEmbedding::new(values, graph.timestamp, meta)
}
```

---

## 关键代码路径与文件引用

### 算法流程图
```
embed_graph()
    ├── graph.adjacency_matrix()              // O(E)
    ├── normalized_laplacian()                // O(n²)
    ├── smallest_eigenvectors()               // O(k * iterations * n²)
    │   ├── Gershgorin 估计 λ_max             // O(n²)
    │   ├── 构建位移矩阵                      // O(n²)
    │   └── 对每个特征向量：
    │       ├── 初始化                        // O(n)
    │       ├── 正交化（deflation）           // O(k * n)
    │       └── 幂迭代（100 次）              // O(100 * n²)
    ├── 跳过第一特征向量                      // O(1)
    └── 统计聚合                              // O(k * n)
```

**总复杂度**：O(k * iterations * n²)，主导项为矩阵-向量乘法

### 依赖关系
| 依赖 | 来源 | 用途 |
|------|------|------|
| `BrainGraph` | `ruv_neural_core` | 输入图 |
| `NeuralEmbedding` | `ruv_neural_core` | 输出嵌入 |
| `EmbeddingGenerator` | `ruv_neural_core` | Trait 实现 |
| `RuvNeuralError` | `ruv_neural_core` | 错误处理 |

---

## 依赖与外部交互

### 外部 crate
| Crate | 用途 |
|-------|------|
| `ruv-neural-core` | 核心类型定义 |

### 算法对比

| 特性 | 本实现 | 标准谱聚类 |
|------|--------|------------|
| 特征值求解 | 幂迭代 | Lanczos/ARPACK |
| 复杂度 | O(k * iter * n²) | O(k * n)（稀疏） |
| 精度 | 中等 | 高 |
| 依赖 | 无 | 外部库 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 计算复杂度
- **问题**：O(n²) 矩阵-向量乘法，大图（n>1000）性能差
- **瓶颈**：`smallest_eigenvectors` 中的双重循环
- **建议**：使用稀疏矩阵表示（CSR/CSC）

#### 2. 收敛性
- **问题**：固定 100 次迭代，无收敛判断
- **风险**：
  - 简单图过度迭代（浪费计算）
  - 复杂图欠收敛（精度不足）
- **建议**：
```rust
let tolerance = 1e-6;
for iter in 0..max_iterations {
    // ... 幂迭代
    let diff: f64 = v.iter().zip(w.iter()).map(|(a, b)| (a - b).abs()).sum();
    if diff < tolerance {
        break;
    }
}
```

#### 3. 数值稳定性
- **问题**：密集矩阵存储，内存占用 O(n²)
- **风险**：n=10000 时需 ~800MB 内存（f64）
- **建议**：稀疏矩阵 + 迭代求解器

#### 4. 第一特征向量处理
- **当前**：跳过全 1 向量（对应特征值 0）
- **假设**：图连通，只有一个 0 特征值
- **风险**：不连通图有多个 0 特征值，处理不正确
- **建议**：检测连通分量数，相应调整

### 边界条件

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| n < 2 | 返回错误 | 合理 |
| 孤立节点 | 拉普拉斯对角线为 0 | 数值稳定但物理意义不明 |
| 不连通图 | 多个 0 特征值，仅跳过一个 | 可能包含其他常数向量 |
| dimension >= n | 截断为 n-1 | 合理，但应警告 |
| 权重为负 | 拉普拉斯可能不正定 | 未处理，可能发散 |

### 改进建议

#### 1. 稀疏矩阵优化（高优先级）
```rust
use sprs::{CsMat, CsVec};

fn normalized_laplacian_sparse(adj: &CsMat<f64>) -> CsMat<f64> {
    // 稀疏矩阵运算，O(nnz) 而非 O(n²)
}
```

#### 2. 专业特征值求解器（高优先级）
```rust
// 使用 ndarray-linalg 或 nalgebra
use ndarray_linalg::eigh;

fn smallest_eigenvectors_linalg(laplacian: &Array2<f64>, k: usize) -> Array2<f64> {
    // 使用 LAPACK/ARPACK，更快更准
}
```

#### 3. 多尺度谱嵌入（中优先级）
```rust
pub struct MultiscaleSpectralEmbedder {
    scales: Vec<usize>,  // 不同尺度的维度
}

// 捕获不同粒度的结构信息
```

#### 4. 增量更新（中优先级）
```rust
// 图小幅变化时，增量更新特征向量
pub fn update(&mut self, delta_edges: &[BrainEdge]) -> Result<()> {
    // 使用特征值扰动理论
}
```

#### 5. 特征值信息保留（低优先级）
```rust
// 当前仅使用特征向量，特征值也包含有用信息
values.push(eigenvalue);  // 图连通性指标
```

### 测试覆盖分析

当前测试：
- ✅ 完全图嵌入
- ✅ 两簇图分离（Fiedler 向量验证）
- ✅ 小图错误处理
- ❌ 大规模图性能测试
- ❌ 不连通图处理
- ❌ 数值稳定性边界
- ❌ 与标准库结果对比

### 理论保证

#### Fiedler 向量性质
- **两簇图**：Fiedler 向量符号指示簇归属
- **值域**：[-1, 1]（归一化后）
- **零交叉**：与图割相关

#### 当前实现局限
- 未显式利用 Fiedler 向量的符号信息
- 仅使用统计聚合，可能丢失结构信息

---

## 总结

`spectral_embed.rs` 提供了一个自包含的谱嵌入实现，适合中等规模图（n<1000）。主要改进方向：

1. **性能**：稀疏矩阵 + 专业求解器支持大图
2. **精度**：自适应收敛判断 + 数值稳定性改进
3. **功能**：多尺度嵌入、增量更新、特征值利用
4. **健壮性**：不连通图处理、负权重处理

当前实现适合原型开发和中等规模数据，生产环境大图建议使用专业图学习库（如 PyTorch Geometric、DGL）。
