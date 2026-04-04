# metrics.rs 研究文档

## 场景与职责

`metrics.rs` 是 `ruv-neural-graph` crate 的图论指标计算模块，提供网络神经科学中常用的脑连接图分析指标。该模块实现了全局/局部效率、聚类系数、中心性、模块度、小世界指数等核心指标，为脑网络拓扑特性量化提供完整工具集。

**核心职责：**
1. 计算全局效率（Global Efficiency）和局部效率（Local Efficiency）
2. 计算加权聚类系数（Clustering Coefficient）
3. 实现 Brandes 算法计算介数中心性（Betweenness Centrality）
4. 计算 Newman 模块度（Modularity）
5. 估算小世界指数（Small-World Index）
6. 计算度分布和图密度

## 功能点目的

### 1. global_efficiency 全局效率
衡量网络全局信息传输效率：
- 定义：所有节点对之间最短路径长度倒数的平均值
- 公式：`E_global = (1 / N(N-1)) * Σ_{i≠j} 1/d(i,j)`
- 实现：使用 Floyd-Warshall 算法计算全源最短路径

### 2. local_efficiency 局部效率
衡量节点邻居子图的效率：
- 定义：每个节点邻居子图效率的平均值
- 计算：对每个节点，提取其邻居，计算子图效率
- 用途：反映局部信息传输容错能力

### 3. clustering_coefficient 聚类系数
衡量网络局部连接紧密程度：
- 定义：`(3 × 三角形数量) / 连通三元组数量`
- 加权版本：使用边权几何平均
- 公式：`w_triangle = (w_ij × w_ik × w_jk)^(1/3)`

### 4. betweenness_centrality 介数中心性
识别网络中的关键枢纽节点：
- 定义：经过该节点的最短路径比例
- 算法：Brandes 算法（O(VE + V²logV)）
- 归一化：无向图除以 `(n-1)(n-2)/2`

### 5. small_world_index 小世界指数
判断网络是否具有小世界特性：
- 定义：`σ = (C/C_rand) / (L/L_rand)`
- 随机图近似：`C_rand ≈ k/N`, `L_rand ≈ ln(N)/ln(k)`
- σ > 1 表示小世界特性

### 6. modularity 模块度
评估社区划分质量：
- 定义：`Q = (1/2m) * Σ_{ij} [A_ij - k_i*k_j/(2m)] * δ(c_i, c_j)`
- 输入：图和划分（社区列表）
- 输出：模块度值（-0.5 到 1 之间）

### 7. 辅助函数
- `node_degree`: 节点加权度
- `degree_distribution`: 全图度分布
- `graph_density`: 图密度（边数/可能边数）
- `all_pairs_shortest_paths`: Floyd-Warshall 最短路径

## 具体技术实现

### 数据结构

```rust
// 无新增结构，使用 BrainGraph 输入
pub fn global_efficiency(graph: &BrainGraph) -> f64
pub fn clustering_coefficient(graph: &BrainGraph) -> f64
pub fn betweenness_centrality(graph: &BrainGraph) -> Vec<f64>
```

### 关键算法

**Floyd-Warshall 最短路径：**
```rust
fn all_pairs_shortest_paths(graph: &BrainGraph) -> Vec<Vec<f64>> {
    // 初始化距离矩阵
    // dist[i][j] = 1/weight(i,j) 如果边存在，否则 INF
    // 对角线为 0
    
    // 三重循环松弛
    for k in 0..n {
        for i in 0..n {
            for j in 0..n {
                if dist[i][k] + dist[k][j] < dist[i][j] {
                    dist[i][j] = dist[i][k] + dist[k][j];
                }
            }
        }
    }
}
```

**Brandes 介数中心性：**
```rust
for s in 0..n {  // 对每个源节点
    // Dijkstra 计算最短路径
    // sigma[v]: 从 s 到 v 的最短路径数
    // pred[v]: v 的前驱节点列表
    
    // 反向传播依赖
    for w in order.rev() {
        for v in pred[w] {
            delta[v] += (sigma[v]/sigma[w]) * (1 + delta[w]);
        }
        if w != s { centrality[w] += delta[w]; }
    }
}
```

**加权三角形计数：**
```rust
for i in 0..n {
    let neighbors = get_neighbors(i);
    for a in 0..neighbors.len() {
        for b in (a+1)..neighbors.len() {
            let (ni, nj) = (neighbors[a], neighbors[b]);
            if edge_exists(ni, nj) {
                // 几何平均权重
                let w = (w_i_ni * w_i_nj * w_ni_nj).cbrt();
                triangles += w;
            }
        }
    }
    triples += (k * (k-1)) / 2;
}
```

### 复杂度分析

| 函数 | 时间复杂度 | 空间复杂度 |
|------|-----------|-----------|
| global_efficiency | O(V³) | O(V²) |
| local_efficiency | O(V³) | O(V²) |
| clustering_coefficient | O(V³) | O(V²) |
| betweenness_centrality | O(V² + VE) | O(V²) |
| modularity | O(V²) | O(V) |
| small_world_index | O(V³) | O(V²) |

其中 V = 节点数（通常 68-400），E = 边数

## 关键代码路径与文件引用

### 外部依赖
- `ruv_neural_core::graph::BrainGraph`: 输入图类型
- `BrainGraph::adjacency_matrix()`: 获取邻接矩阵
- `BrainGraph::density()`: 图密度
- `BrainGraph::node_degree()`: 节点度

### 关键代码位置
- 行 15-33: `global_efficiency` 实现
- 行 38-72: `local_efficiency` 实现
- 行 78-117: `clustering_coefficient` 实现
- 行 135-220: `betweenness_centrality` 实现
- 行 234-267: `small_world_index` 实现
- 行 275-310: `modularity` 实现
- 行 315-343: `all_pairs_shortest_paths` 实现
- 行 345-517: 单元测试

## 依赖与外部交互

### 上游调用方
- `dynamics.rs`: 
  - `global_efficiency()` 用于拓扑追踪
  - `clustering_coefficient()` 用于拓扑追踪
- 外部分析和可视化工具

### 下游依赖
- `ruv-neural-core/src/graph.rs`:
  - `BrainGraph`: 图结构
  - `BrainGraph::adjacency_matrix()`: 邻接矩阵构建
  - `BrainGraph::num_nodes`: 节点数
  - `BrainEdge`: 边结构

### 测试覆盖
- `global_efficiency_complete_graph`: 完全图效率应为 1.0
- `global_efficiency_empty_graph`: 空图效率应为 0
- `clustering_coefficient_complete_graph`: 完全图聚类系数 ~1.0
- `clustering_coefficient_path_graph`: 路径图聚类系数为 0
- `betweenness_centrality_path`: 路径图中心性分布
- `modularity_single_community`: 单社区模块度为 0
- `modularity_good_partition`: 好划分的正模块度

## 风险、边界与改进建议

### 当前限制

1. **算法复杂度**: Floyd-Warshall O(V³) 在大图（>1000 节点）上性能差
2. **无向图假设**: 所有算法假设图为无向，未支持有向图
3. **权重转换**: 权重转距离使用简单倒数 `1/weight`，可能非最优
4. **浮点精度**: 未使用 epsilon 容差进行浮点比较
5. **无并行化**: 未使用多线程加速计算

### 边界条件

1. **空图**: `num_nodes < 2` 时返回 0
2. **完全图**: 效率为 1.0，聚类系数接近 1
3. **不连通图**: 断开的节点对贡献 0 到效率
4. **零权重**: 权重为 0 的边被视为不存在
5. **自环**: 输入图应无自环，未显式检查

### 改进建议

1. **算法优化**
   ```rust
   // 使用 Johnson 算法替代 Floyd-Warshall
   // O(V² log V + VE) 优于 O(V³) 对于稀疏图
   
   // 使用并行 Floyd-Warshall
   #[cfg(feature = "parallel")]
   fn all_pairs_shortest_paths_par(graph: &BrainGraph) -> Vec<Vec<f64>> {
       use rayon::prelude::*;
       // 并行化 k 循环
   }
   ```

2. **稀疏图优化**
   ```rust
   // 使用 CSR/CSC 稀疏矩阵表示
   // 对稀疏图使用 Dijkstra 而非 Floyd-Warshall
   pub fn global_efficiency_sparse(graph: &BrainGraph) -> f64 {
       // 对每个节点运行 Dijkstra
   }
   ```

3. **增量计算**
   ```rust
   pub struct MetricsCache {
       adjacency_matrix: Vec<Vec<f64>>,
       shortest_paths: Option<Vec<Vec<f64>>>,
   }
   
   impl MetricsCache {
       pub fn global_efficiency(&mut self) -> f64 {
           if self.shortest_paths.is_none() {
               self.shortest_paths = Some(all_pairs_shortest_paths_cached(&self));
           }
           // 使用缓存
       }
   }
   ```

4. **更多指标**
   ```rust
   pub fn characteristic_path_length(graph: &BrainGraph) -> f64
   pub fn rich_club_coefficient(graph: &BrainGraph, k: usize) -> f64
   pub fn assortativity(graph: &BrainGraph) -> f64
   pub fn coreness(graph: &BrainGraph) -> Vec<usize>
   ```

5. **数值稳定性**
   ```rust
   const EPSILON: f64 = 1e-12;
   
   if (a - b).abs() < EPSILON {
       // 视为相等
   }
   ```

6. **有向图支持**
   ```rust
   pub fn directed_global_efficiency(graph: &BrainGraph) -> f64 {
       // 分别计算入度和出度
       // 考虑有向最短路径
   }
   ```

7. **近似算法**
   ```rust
   // 对超大图使用近似中心性
   pub fn approximate_betweenness(graph: &BrainGraph, samples: usize) -> Vec<f64> {
       // 基于 RANDES 的随机采样近似
   }
   ```
