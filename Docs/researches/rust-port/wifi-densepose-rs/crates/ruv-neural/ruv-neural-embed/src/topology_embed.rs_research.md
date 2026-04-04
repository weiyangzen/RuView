# topology_embed.rs 深度研究文档

## 场景与职责

`topology_embed.rs` 实现了**基于手工设计拓扑特征的图嵌入生成器**，通过提取图论指标将脑连接图转换为固定维度的特征向量。该模块是神经嵌入管道的**特征工程层**，提供可解释性强、计算高效的图级表示。

### 核心使用场景
1. **快速基线模型**：无需训练，即插即用的图特征提取
2. **可解释分析**：拓扑指标有明确数学定义，便于结果解释
3. **异常检测**：通过拓扑指标识别异常连接模式
4. **特征融合**：与其他嵌入方法（如谱嵌入）组合使用

### 拓扑特征特点
- **手工设计**：基于图论经典指标
- **计算高效**：多数指标可在线性或多项式时间计算
- **维度固定**：特征数量由配置决定，与图大小无关
- **可解释性**：每个特征有明确的数学和物理意义

---

## 功能点目的

### 1. 全局连通性指标
- **最小割估计 (estimate_mincut)**：图的最小割下界（最小度）
- **模度估计 (estimate_modularity)**：社区结构强度
- **全局效率 (global_efficiency)**：信息传播效率
- **局部效率 (local_efficiency)**：邻域内聚性

### 2. 谱图指标
- **Fiedler 值估计 (estimate_fiedler)**：代数连通性，图连通强度
- **图熵 (graph_entropy)**：边权重分布的不确定性

### 3. 统计特征
- **度统计 (degree_stats)**：均值、标准差、最大/最小度
- **聚类系数 (clustering_coefficient)**：网络传递性
- **连通分量数 (num_components)**：网络分裂程度
- **图密度 (density)**：连接稀疏性

---

## 具体技术实现

### 关键数据结构

```rust
pub struct TopologyEmbedder {
    pub include_mincut: bool,       // 默认 true
    pub include_modularity: bool,   // 默认 true
    pub include_efficiency: bool,   // 默认 true
    pub include_degree_stats: bool, // 默认 true
}
```

**特征维度计算**：
```
基础特征：entropy(1) + fiedler(1) + density(1) + clustering(1) + components(1) = 5
可选特征：
  - mincut: +1
  - modularity: +1
  - efficiency: +2 (global + local)
  - degree_stats: +4 (mean, std, max, min)
最大维度：5 + 1 + 1 + 2 + 4 = 13
```

### 核心算法详解

#### 1. 最小割估计
```rust
fn estimate_mincut(graph: &BrainGraph) -> f64 {
    if graph.num_nodes < 2 { return 0.0; }
    (0..graph.num_nodes)
        .map(|i| graph.node_degree(i))
        .fold(f64::INFINITY, f64::min)
}
```

**理论基础**：
- 最小割 ≤ 最小度（割去某节点的所有边）
- 作为下界估计，计算复杂度 O(n)

#### 2. 模度估计
```rust
fn estimate_modularity(graph: &BrainGraph) -> f64 {
    // 贪心二分：按度排序后均分
    let mut sorted_degrees: Vec<(usize, f64)> = ...;
    sorted_degrees.sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap());
    let mid = n / 2;
    
    // 构建分区
    let mut partition = vec![0i32; n];
    for (rank, &(node, _)) in sorted_degrees.iter().enumerate() {
        partition[node] = if rank < mid { 1 } else { -1 };
    }
    
    // Q = 1/(2m) * Σ_ij [A_ij - k_i k_j/(2m)] δ(c_i, c_j)
    let two_m = 2.0 * total_weight;
    let mut q = 0.0;
    for i in 0..n {
        for j in 0..n {
            if partition[i] == partition[j] {
                q += adj[i][j] - degrees[i] * degrees[j] / two_m;
            }
        }
    }
    q / two_m
}
```

**算法特点**：
- 使用贪心度排序而非 Louvain 等优化算法
- 复杂度 O(n²)，适合快速估计
- 结果可能非最优，但计算快

#### 3. 全局效率
```rust
fn global_efficiency(graph: &BrainGraph) -> f64 {
    // 对每个源节点执行 BFS
    for source in 0..n {
        let mut dist = vec![usize::MAX; n];
        dist[source] = 0;
        let mut queue = VecDeque::new();
        queue.push_back(source);
        
        while let Some(u) = queue.pop_front() {
            for v in 0..n {
                if dist[v] == usize::MAX && adj[u][v] > 1e-12 {
                    dist[v] = dist[u] + 1;
                    queue.push_back(v);
                }
            }
        }
        
        // 累加 1/distance
        for v in 0..n {
            if v != source && dist[v] != usize::MAX {
                sum_inv_dist += 1.0 / dist[v] as f64;
            }
        }
    }
    
    sum_inv_dist / (n * (n - 1)) as f64
}
```

**复杂度**：O(n * (n + e)) = O(n² + ne)，稠密图为 O(n³)

#### 4. Fiedler 值估计
```rust
fn estimate_fiedler(graph: &BrainGraph) -> f64 {
    // 构建非归一化拉普拉斯
    let mut laplacian = vec![vec![0.0; n]; n];
    for i in 0..n {
        for j in 0..n {
            if i == j { laplacian[i][j] = degrees[i]; }
            else { laplacian[i][j] = -adj[i][j]; }
        }
    }
    
    // Gershgorin 估计最大特征值
    let max_eig = ...;
    
    // 位移幂迭代求第二小特征值
    // M = max_eig * I - L
    // 对 M 求最大特征值 λ_max_M
    // Fiedler = max_eig - λ_max_M
    
    (max_eig - eigenvalue).max(0.0)
}
```

**注意**：
- 使用非归一化拉普拉斯（与 spectral_embed.rs 不同）
- 200 次迭代，与全零特征向量正交

#### 5. 聚类系数
```rust
fn clustering_coefficient(graph: &BrainGraph) -> f64 {
    for node in 0..n {
        let neighbors: Vec<usize> = ...;
        let k = neighbors.len();
        if k < 2 { continue; }
        
        // 统计邻居间的三角形
        let mut triangles = 0usize;
        for i in 0..k {
            for j in (i + 1)..k {
                if adj[neighbors[i]][neighbors[j]] > 1e-12 {
                    triangles += 1;
                }
            }
        }
        // C = 2 * triangles / (k * (k-1))
        total += 2.0 * triangles as f64 / (k * (k - 1)) as f64;
    }
    total / n as f64
}
```

**复杂度**：O(n * avg_degree²)

---

## 关键代码路径与文件引用

### 算法流程图
```
embed_graph()
    ├── estimate_mincut()           // O(n)
    ├── estimate_modularity()       // O(n²)
    ├── global_efficiency()         // O(n³) 稠密图
    ├── local_efficiency()          // O(n * avg_degree²)
    ├── graph_entropy()             // O(e)
    ├── estimate_fiedler()          // O(iterations * n²)
    ├── degree_stats                // O(n)
    ├── density()                   // O(1)
    ├── clustering_coefficient()    // O(n * avg_degree²)
    └── num_components()            // O(n + e)
```

**总复杂度**：由 global_efficiency 主导，稠密图为 O(n³)

### 依赖关系
| 依赖 | 来源 | 用途 |
|------|------|------|
| `BrainGraph` | `ruv_neural_core` | 输入 |
| `NeuralEmbedding` | `ruv_neural_core` | 输出 |
| `EmbeddingGenerator` | `ruv_neural_core` | Trait |
| `Atlas` | `ruv_neural_core::brain` | 测试 |
| `BrainEdge`, `ConnectivityMetric` | `ruv_neural_core::graph` | 测试 |
| `FrequencyBand` | `ruv_neural_core::signal` | 测试 |

---

## 依赖与外部交互

### 外部 crate
| Crate | 用途 |
|-------|------|
| `ruv-neural-core` | 核心类型 |

### 特征选择建议

| 场景 | 推荐配置 |
|------|----------|
| 快速特征 | 关闭 efficiency（O(n³)） |
| 完整分析 | 全部开启 |
| 大规模图 | 仅 mincut + degree_stats + density |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 计算复杂度
- **瓶颈**：`global_efficiency` 的 O(n³) 复杂度
- **影响**：n>1000 时计算缓慢
- **建议**：
  - 提供近似版本（采样节点对）
  - 使用 Johnson 算法优化 APSP

```rust
// 近似全局效率
fn global_efficiency_approx(graph: &BrainGraph, sample_pairs: usize) -> f64 {
    // 随机采样节点对，而非全部
}
```

#### 2. 模度估计质量
- **问题**：贪心二分可能远离最优
- **影响**：社区结构强的图可能被低估
- **建议**：提供 Louvain 算法选项（更高质量但更慢）

#### 3. 数值稳定性
- **问题**：多处使用 1e-12 阈值
- **风险**：极端权重图可能行为异常
- **建议**：参数化阈值或自适应选择

#### 4. 特征相关性
- **问题**：部分特征高度相关（如全局/局部效率）
- **影响**：冗余信息，可能干扰下游模型
- **建议**：提供特征选择或 PCA 选项

### 边界条件

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 空图 | 返回有效嵌入（部分为 0） | 合理 |
| 单节点 | 多数指标为 0 或无穷 | 需特殊处理 |
| 不连通图 | efficiency 仅计算可达对 | 合理 |
| 负权重 | 未明确处理 | 可能导致异常 |

### 改进建议

#### 1. 并行计算（高优先级）
```rust
use rayon::prelude::*;

// 并行化独立计算
let features: Vec<f64> = vec![
    self.include_mincut.then(|| Self::estimate_mincut(graph)),
    self.include_modularity.then(|| Self::estimate_modularity(graph)),
    // ...
].into_par_iter().filter_map(|x| x).collect();
```

#### 2. 缓存机制（中优先级）
```rust
pub struct CachedTopologyEmbedder {
    base: TopologyEmbedder,
    cache: HashMap<u64, Vec<f64>>,  // 图指纹 -> 特征
}

// 避免重复计算相同图
```

#### 3. 增量更新（中优先级）
```rust
// 图小幅变化时增量更新特征
pub fn update(&mut self, delta: &GraphDelta, old_features: &mut Vec<f64>) {
    // 仅重新计算受影响的特征
}
```

#### 4. 更多拓扑指标（低优先级）
```rust
// 中心性指标
fn betweenness_centrality(graph: &BrainGraph) -> Vec<f64>
fn eigenvector_centrality(graph: &BrainGraph) -> Vec<f64>

//  motifs 统计
fn motif_count(graph: &BrainGraph, motif_type: MotifType) -> usize

// 小世界指标
fn small_world_coefficient(graph: &BrainGraph) -> f64
```

#### 5. 特征归一化选项
```rust
pub struct TopologyEmbedder {
    // ...
    pub normalize: bool,  // 是否归一化到 [0, 1]
}
```

### 测试覆盖分析

当前测试：
- ✅ 三角形图（完全连接）
- ✅ 已知特征值验证
- ✅ 空图处理
- ❌ 大规模图性能
- ❌ 不同配置组合
- ❌ 数值稳定性边界
- ❌ 与其他嵌入方法对比

---

## 总结

`topology_embed.rs` 提供了一个全面的拓扑特征提取实现，适合作为基线或与其他方法组合。主要改进方向：

1. **性能**：并行化、缓存、增量更新、近似算法
2. **功能**：更多拓扑指标、特征归一化、Louvain 模度
3. **健壮性**：更好的边界处理、数值稳定性
4. **易用性**：配置预设（快速/完整/自定义）

当前实现适合中小规模图（n<1000），大图建议关闭 efficiency 特征或使用近似版本。
