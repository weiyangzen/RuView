# multiway.rs 深入研究

## 场景与职责

`multiway.rs` 是 `ruv-neural-mincut` crate 的多路图分割模块，实现将脑网络图分割为 K 个模块（社区/子网络）的功能。该模块基于递归归一化割算法，支持自动模块数检测。

### 核心职责

1. **K 路图分割**：将脑网络递归二分，生成指定数量的分区
2. **自动模块检测**：通过 Newman-Girvan 模块度优化，自动确定最优分区数
3. **子图构建**：支持从分区构建子图，用于递归分割
4. **模块度计算**：实现 Newman-Girvan 模块度指标，评估分区质量

### 应用场景

- **功能网络检测**：识别脑功能连接网络中的自然模块
- **多尺度分析**：不同 K 值对应不同粒度的网络组织
- **网络比较**：通过模块度比较不同条件/被试的网络结构
- **降维预处理**：将大规模网络降维为模块级连接

## 功能点目的

### 1. multiway_cut 函数

**递归二分算法**：

```
输入: graph (BrainGraph), k (目标分区数)
输出: Result<MultiPartition>

1. 验证：k >= 2 且 graph.num_nodes >= k

2. 初始化：partitions = [所有节点]

3. 当 partitions.len() < k 时循环：
   a. 选择最大分区进行分割（启发式：最大尺寸优先）
   b. 若该分区只有 1 个节点，停止（无法继续分割）
   c. 构建该分区的子图
   d. 对子图应用 normalized_cut
   e. 将原分区替换为两个新分区

4. 对分区排序，确保结果确定性

5. 计算模块度和总割值

6. 返回 MultiPartition
```

**分割策略**：
- 优先分割最大分区，倾向于产生平衡的分区结构
- 使用归一化割确保分割质量

### 2. detect_modules 函数

**自动模块数检测**：

```
输入: graph (BrainGraph)
输出: Result<MultiPartition>

1. 计算最大尝试分区数：max_k = sqrt(n).ceil().max(2).min(n)

2. 对于 k 从 2 到 max_k：
   a. 调用 multiway_cut(graph, k)
   b. 若成功，记录模块度
   c. 选择模块度最高的分区结果

3. 返回最优分区
```

**max_k 设计原理**：
- `sqrt(n)`：基于经验法则，大多数真实网络的社区数约为 √n
- `.max(2)`：确保至少尝试二分
- `.min(n)`：不超过节点数（每个节点一个分区的极端情况）

### 3. build_subgraph 函数

**子图构建**：

```
输入: graph (BrainGraph), subset (节点索引子集)
输出: BrainGraph (子图)

1. 构建索引映射：original_index → subgraph_index

2. 过滤边：
   - 只保留两个端点都在 subset 中的边
   - 重新映射端点索引到子图索引

3. 返回新的 BrainGraph：
   - num_nodes = subset.len()
   - edges = 过滤并重映射后的边
   - 保留原图的时间戳、窗口时长和图谱
```

**复杂度**：O(E)，需要遍历所有边进行过滤

### 4. compute_modularity 函数

**Newman-Girvan 模块度计算**：

公式：
```
Q = (1 / 2m) * Σ_ij [A_ij - (k_i * k_j / 2m)] * δ(c_i, c_j)

其中：
- m = 总边权
- A_ij = 节点 i,j 之间的边权
- k_i = 节点 i 的加权度
- c_i = 节点 i 所属社区
- δ(c_i, c_j) = 1 若 c_i = c_j，否则 0
```

**实现优化**：
- 使用邻接矩阵加速 A_ij 查找
- 预计算节点度数
- 双重循环只计算社区内节点对

**解释**：
- Q > 0：分区质量优于随机网络
- Q ≈ 0.3-0.7：典型的良好分区
- Q > 0.7：可能过拟合或网络具有强社区结构

### 5. compute_total_cut 函数

**总割值计算**：

计算跨越不同分区的边的权重总和：
```
cut = Σ_{e ∈ edges} weight(e) * I(community(e.source) ≠ community(e.target))
```

其中 I(·) 为指示函数

## 具体技术实现

### 递归分割示例

对于 K=4 的分割：
```
初始: [0,1,2,3,4,5,6,7]

第 1 轮: 二分最大分区
    → [0,1,2,3] 和 [4,5,6,7]

第 2 轮: 选择 [0,1,2,3] 二分（假设更大）
    → [0,1], [2,3], [4,5,6,7]

第 3 轮: 选择 [4,5,6,7] 二分
    → [0,1], [2,3], [4,5], [6,7]

结果: 4 个分区
```

### 索引映射实现

```rust
let mut index_map = HashMap::new();
for (new_idx, &orig_idx) in subset.iter().enumerate() {
    index_map.insert(orig_idx, new_idx);
}

// 边过滤和重映射
let edges: Vec<BrainEdge> = graph
    .edges
    .iter()
    .filter_map(|e| {
        let s = index_map.get(&e.source)?;
        let t = index_map.get(&e.target)?;
        Some(BrainEdge { source: *s, target: *t, ... })
    })
    .collect();
```

### 模块度计算优化

```rust
// 预计算社区归属
let mut community = vec![0usize; n];
for (c, partition) in partitions.iter().enumerate() {
    for &node in partition {
        community[node] = c;
    }
}

// 双重循环计算
for i in 0..n {
    for j in 0..n {
        if community[i] == community[j] {
            q += adj[i][j] - degrees[i] * degrees[j] / two_m;
        }
    }
}
```

**复杂度**：O(n²)，对于大图可考虑稀疏优化

## 关键代码路径与文件引用

### 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `normalized_cut` | `crate::normalized` | 递归分割的核心算法 |

### 外部依赖（ruv-neural-core）
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainEdge` | `ruv_neural_core::graph` | 边类型 |
| `BrainGraph` | `ruv_neural_core::graph` | 图类型 |
| `MultiPartition` | `ruv_neural_core::topology` | 多分区结果类型 |
| `Result`, `RuvNeuralError` | `ruv_neural_core` | 错误处理 |

### 调用关系图
```
multiway_cut
    ├── build_subgraph
    │       └── BrainGraph::adjacency_matrix (间接)
    ├── normalized_cut
    │       └── fiedler_decomposition
    ├── compute_modularity
    └── compute_total_cut

detect_modules
    └── multiway_cut (多次调用，不同 k)
```

## 依赖与外部交互

### Crate 依赖
- **ruv-neural-core**: 核心数据类型和错误处理

### 标准库使用
- `std::collections::HashMap`: 子图索引映射

### 测试覆盖

| 测试用例 | 目的 |
|----------|------|
| `test_multiway_k2` | K=2 基本功能 |
| `test_multiway_k3` | K=3 多分区测试 |
| `test_detect_modules` | 自动模块检测 |
| `test_multiway_k1_error` | 边界：K<2 错误处理 |
| `test_multiway_too_many_partitions` | 边界：K>节点数错误 |
| `test_modularity_positive_for_good_partition` | 模块度计算验证 |

## 风险、边界与改进建议

### 当前风险

1. **贪婪分割策略局限**
   - 当前总是分割最大分区，可能错过更优的分割顺序
   - 示例：两个中等质量的分割可能优于一个高质量+一个低质量
   - 建议：考虑动态规划或 beam search 优化分割顺序

2. **模块度计算复杂度**
   - O(n²) 复杂度，对于 n>1000 的大图较慢
   - 建议：使用稀疏矩阵表示和稀疏矩阵乘法优化

3. **固定 max_k 公式**
   - `sqrt(n)` 可能不适用于所有网络类型
   - 建议：支持用户自定义 max_k 或自适应调整

4. **归一化割依赖**
   - 递归分割完全依赖 normalized_cut 的质量
   - 若 normalized_cut 产生次优解，会传播到所有子分区
   - 建议：支持多种二分算法选择

### 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| K = 1 | 返回错误 | 符合预期，但可支持单分区 |
| K = n | 每个节点一个分区 | 模块度可能为 0，无意义 |
| 不连通图 | 正常处理 | 可能产生空分区 |
| 权重为 0 的边 | 正常处理 | 影响模块度计算 |

### 改进建议

1. **多策略分割**
   ```rust
   pub enum SplitStrategy {
       LargestFirst,      // 当前策略
       BestModularity,    // 选择能带来最大模块度增益的分区
       BestNormalizedCut, // 选择能产生最佳 Ncut 的分区
   }
   
   pub fn multiway_cut_with_strategy(
       graph: &BrainGraph, 
       k: usize,
       strategy: SplitStrategy
   ) -> Result<MultiPartition>
   ```

2. **层次化分割树**
   ```rust
   pub struct PartitionTree {
       pub root: PartitionNode,
   }
   
   pub struct PartitionNode {
       pub partition: Vec<usize>,
       pub children: Option<(Box<PartitionNode>, Box<PartitionNode>)>,
       pub modularity: f64,
   }
   
   // 返回完整的分割层次结构，支持多尺度分析
   pub fn multiway_cut_hierarchical(graph: &BrainGraph) -> PartitionTree
   ```

3. **并行递归分割**
   ```rust
   // 使用 rayon 并行处理独立子图
   pub fn multiway_cut_parallel(graph: &BrainGraph, k: usize) -> Result<MultiPartition> {
       // 当子图之间无连接时，可并行分割
   }
   ```

4. **增量模块更新**
   ```rust
   // 当图轻微变化时，增量更新分区而非重新计算
   pub fn update_partition_incrementally(
       graph: &BrainGraph,
       previous: &MultiPartition,
       changed_edges: &[BrainEdge],
   ) -> Result<MultiPartition>
   ```

5. **模块度优化变体**
   ```rust
   // 支持其他模块度变体
   pub enum ModularityVariant {
       NewmanGirvan,      // 当前实现
       ReichardtBornholdt, // 带分辨率参数
       Multiresolution,   // 多分辨率模块度
   }
   ```

6. **分割质量评估**
   ```rust
   pub struct PartitionQuality {
       pub modularity: f64,
       pub normalized_cut: f64,
       pub conductance: f64,
       pub balance_score: f64,  // 分区大小平衡度
   }
   
   impl MultiPartition {
       pub fn quality_metrics(&self, graph: &BrainGraph) -> PartitionQuality { ... }
   }
   ```
