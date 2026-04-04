# node2vec.rs 深度研究文档

## 场景与职责

`node2vec.rs` 实现了**基于随机游走的图嵌入算法（Node2Vec 变体）**，用于将脑连接图转换为低维向量表示。该模块是神经嵌入管道的**表示学习层**，通过模拟随机游走捕获图的局部和全局结构特征。

### 核心使用场景
1. **节点相似性学习**：捕获功能相似的脑区（节点）的向量表示
2. **社区结构发现**：通过嵌入空间聚类识别功能模块
3. **图分类**：生成图级特征用于下游分类任务
4. **链接预测**：基于节点嵌入预测缺失的连接

### Node2Vec 算法特点
- **有偏随机游走**：通过 `p`（返回参数）和 `q`（进出参数）控制游走策略
- **BFS/DFS 权衡**：低 `q` 探索局部（BFS-like），高 `q` 探索全局（DFS-like）
- **Skip-gram 近似**：通过共现矩阵 + SVD 简化实现

---

## 功能点目的

### 1. 有偏随机游走 (random_walk)
- **目的**：生成反映图结构的节点序列
- **偏置策略**：
  - `p` 高：避免立即返回上一节点（探索）
  - `p` 低：倾向于返回上一节点（保守）
  - `q` 高：倾向于远离起点（DFS）
  - `q` 低：倾向于在起点附近（BFS）

### 2. 共现矩阵构建 (build_cooccurrence)
- **目的**：统计节点在游走窗口中的共现频率
- **机制**：滑动窗口内中心节点与上下文节点的共现计数

### 3. 截断 SVD (truncated_svd)
- **目的**：从共现矩阵提取低维节点嵌入
- **实现**：幂迭代法 + 正交化（简化版，无外部依赖）

### 4. 图级聚合
- **目的**：将节点嵌入聚合为图级表示
- **策略**：每维度的均值 + 标准差

---

## 具体技术实现

### 关键数据结构

```rust
pub struct Node2VecEmbedder {
    pub walk_length: usize,      // 每条游走长度（默认 20）
    pub num_walks: usize,        // 每节点游走数（默认 10）
    pub embedding_dim: usize,    // 输出维度
    pub p: f64,                  // 返回参数（默认 1.0）
    pub q: f64,                  // 进出参数（默认 1.0）
    pub seed: u64,               // 随机种子（默认 42）
}
```

### 核心算法详解

#### 1. 有偏随机游走
```rust
fn random_walk(&self, adj: &[Vec<f64>], n: usize, start: usize, rng: &mut StdRng) -> Vec<usize> {
    // 第一步：按边权重随机选择邻居
    let neighbors: Vec<(usize, f64)> = (0..n)
        .filter(|&j| adj[start][j] > 1e-12)
        .map(|j| (j, adj[start][j]))
        .collect();
    // 加权随机选择...

    // 后续步：应用 p/q 偏置
    let biased: Vec<(usize, f64)> = neighbors
        .iter()
        .map(|&(j, w)| {
            let bias = if j == prev {
                1.0 / self.p  // 返回上一节点
            } else if adj[prev][j] > 1e-12 {
                1.0           // 与上一节点相连
            } else {
                1.0 / self.q  // 远离上一节点
            };
            (j, w * bias)
        })
        .collect();
}
```

**偏置逻辑解析**：
- `j == prev`：返回上一节点的概率权重为 `1/p`
- `adj[prev][j] > 0`：与上一节点相邻的权重为 `1`（正常）
- 其他：远离上一节点的权重为 `1/q`

**时间复杂度**：O(walk_length * avg_degree)

#### 2. 共现矩阵构建
```rust
fn build_cooccurrence(walks: &[Vec<usize>], n: usize, window: usize) -> Vec<Vec<f64>> {
    let mut cooc = vec![vec![0.0; n]; n];
    for walk in walks {
        for (i, &center) in walk.iter().enumerate() {
            let start = if i >= window { i - window } else { 0 };
            let end = (i + window + 1).min(walk.length);
            for j in start..end {
                if j != i {
                    cooc[center][walk[j]] += 1.0;
                }
            }
        }
    }
    cooc
}
```

**等价于**：Skip-gram 的负采样前正样本统计

#### 3. 幂迭代 SVD
```rust
fn truncated_svd(matrix: &[Vec<f64>], n: usize, k: usize) -> Vec<Vec<f64>> {
    // 对每个奇异向量：
    for col in 0..k {
        // 1. 初始化随机向量
        let mut v: Vec<f64> = (0..n).map(|i| ((i + col + 1) as f64).sin()).collect();
        
        // 2. 对之前找到的向量正交化（deflation）
        for prev in &result { ... }
        
        // 3. 幂迭代（100 次）
        for _ in 0..100 {
            // u = M * v
            // v_new = M^T * u
            // 归一化 + 正交化
        }
        
        // 4. 计算 sigma * u = M * v
        result.push(mv);
    }
}
```

**算法特点**：
- 手动实现，无外部线性代数库依赖
- 使用 deflation 顺序提取前 k 个分量
- 固定 100 次迭代，无收敛判断

#### 4. 图级聚合
```rust
// 对每个 SVD 分量（节点维度）
for component in &node_embeddings {
    let mean = component.iter().sum::<f64>() / n as f64;
    let var = component.iter().map(|x| (x - mean).powi(2)).sum::<f64>() / n as f64;
    values.push(mean);
    values.push(var.sqrt());
}
```

**输出维度**：`embedding_dim * 2`（均值 + 标准差）

---

## 关键代码路径与文件引用

### 算法流程图
```
embed_graph()
    ├── graph.adjacency_matrix()           // O(E)
    ├── generate_walks()                   // O(num_walks * n * walk_length * avg_degree)
    │   └── random_walk() [n * num_walks 次]
    ├── build_cooccurrence()               // O(total_walk_length * window)
    ├── 对数变换 (PPMI-like)               // O(n^2)
    ├── truncated_svd()                    // O(k * iterations * n^2)
    └── 聚合为图级嵌入                    // O(k * n)
```

### 依赖关系
| 依赖 | 来源 | 用途 |
|------|------|------|
| `StdRng` | `rand::rngs` | 可复现随机数 |
| `BrainGraph` | `ruv_neural_core` | 输入图 |
| `NeuralEmbedding` | `ruv_neural_core` | 输出嵌入 |
| `EmbeddingGenerator` | `ruv_neural_core` | Trait 实现 |

---

## 依赖与外部交互

### 外部 crate
| Crate | 用途 |
|-------|------|
| `rand` | 随机游走生成 |
| `ruv-neural-core` | 核心类型 |

### 参数调优指南

| 参数 | 默认值 | 调优建议 |
|------|--------|----------|
| `walk_length` | 20 | 大图可增至 40-80 |
| `num_walks` | 10 | 精度要求高可增至 20-40 |
| `p` | 1.0 | <1 强调局部结构，>1 强调全局 |
| `q` | 1.0 | <1 强调同质性，>1 强调结构性 |
| `embedding_dim` | 用户指定 | 通常 32-128 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. SVD 实现简化
- **问题**：手动幂迭代实现，精度和效率不如专业库
- **风险**：大矩阵收敛慢，可能陷入局部最优
- **现状**：固定 100 次迭代，无收敛判断
- **建议**：考虑使用 `ndarray-linalg` 或 `nalgebra`

#### 2. 内存消耗
- **问题**：
  - 邻接矩阵：O(n²)
  - 共现矩阵：O(n²)
  - 所有游走序列：O(num_walks * n * walk_length)
- **风险**：大图（n>10000）可能内存溢出
- **建议**：
  - 使用稀疏矩阵表示
  - 流式处理游走序列

#### 3. 随机种子固定
- **问题**：默认 seed=42，相同参数产生相同结果
- **风险**：多次运行无统计变异估计
- **建议**：提供 `with_random_seed()` 方法

#### 4. 图级聚合简单
- **问题**：仅使用均值和标准差，可能丢失分布信息
- **建议**：考虑高阶矩、分位数或注意力机制

### 边界条件

| 场景 | 行为 | 评估 |
|------|------|------|
| n < 2 | 返回错误 | 合理 |
| 孤立节点 | 游走提前终止 | 可接受 |
| 全零权重 | 随机选择或提前终止 | 需验证 |
| embedding_dim > n | 自动截断为 n | 合理 |

### 性能优化建议

#### 1. 并行化游走生成
```rust
use rayon::prelude::*;

let walks: Vec<_> = (0..num_walks * n)
    .into_par_iter()
    .map(|idx| {
        let node = idx % n;
        let mut rng = StdRng::seed_from_u64(seed + idx as u64);
        random_walk(&adj, n, node, &mut rng)
    })
    .collect();
```

#### 2. 稀疏矩阵优化
```rust
// 使用 CSR/CSC 格式存储邻接矩阵
struct SparseAdjacency {
    indptr: Vec<usize>,
    indices: Vec<usize>,
    data: Vec<f64>,
}
```

#### 3. 负采样（替代 SVD）
```rust
// 使用噪声对比估计（NCE）替代完整 SVD
// 大幅降低计算复杂度
```

#### 4. 增量更新
```rust
// 支持在线学习，新图到达时增量更新嵌入
pub fn update(&mut self, new_graph: &BrainGraph, learning_rate: f64) -> Result<()> {
    // 基于新游走微调现有嵌入
}
```

### 功能扩展

#### 1. 层次化 Node2Vec
```rust
// 多尺度嵌入，捕获不同粒度的结构
pub struct HierarchicalNode2Vec {
    scales: Vec<Node2VecEmbedder>,  // 不同 walk_length
}
```

#### 2. 时序 Node2Vec
```rust
// 结合 temporal.rs，捕获动态图结构
pub struct DynamicNode2Vec {
    base: Node2VecEmbedder,
    temporal_decay: f64,
}
```

#### 3. 加权图优化
```rust
// 利用边权重信息改进游走策略
fn weighted_random_walk(&self, adj: &SparseAdjacency, ...) -> Vec<usize> {
    // 按边权重比例采样
}
```

### 测试覆盖分析

当前测试：
- ✅ 基本嵌入功能
- ✅ 游走覆盖所有节点
- ✅ 小图错误处理
- ❌ 偏置参数（p/q）效果验证
- ❌ 大规模图性能测试
- ❌ 与原始 Node2Vec 论文对比

---

## 总结

`node2vec.rs` 提供了一个自包含的 Node2Vec 实现，适合中等规模图（n<5000）。主要改进方向包括：

1. **算法精度**：使用专业线性代数库替代手动 SVD
2. **可扩展性**：稀疏矩阵 + 并行化支持大图
3. **功能丰富**：层次化、时序化扩展
4. **易用性**：更好的参数调优指南和默认值
