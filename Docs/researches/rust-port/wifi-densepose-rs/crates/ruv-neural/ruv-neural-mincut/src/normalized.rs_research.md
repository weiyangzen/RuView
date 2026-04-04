# normalized.rs 深入研究

## 场景与职责

`normalized.rs` 是 `ruv-neural-mincut` crate 的归一化割（Normalized Cut）实现模块，基于 Shi-Malik 的经典谱聚类算法。该模块提供平衡的图二分能力，特别适用于需要避免极端不平衡分区的场景。

### 核心职责

1. **归一化割计算**：实现 Ncut = cut(A,B)/vol(A) + cut(A,B)/vol(B) 目标函数
2. **谱松弛求解**：通过 Fiedler 向量近似求解 NP-hard 的归一化割问题
3. **阈值扫描优化**：沿 Fiedler 向量排序进行线性扫描，寻找最优分割点
4. **辅助度量计算**：提供 volume 和 cut_weight 等辅助计算函数

### 应用场景

- **图像分割**：Shi-Malik 算法的原始应用场景
- **网络社区发现**：避免产生单节点社区
- **脑网络分析**：平衡的功能网络分割
- **聚类分析**：作为谱聚类的核心组件

## 功能点目的

### 1. normalized_cut 函数

**算法流程**：

```
输入: BrainGraph
输出: Result<MincutResult>

1. 验证：节点数 >= 2

2. 计算 Fiedler 向量（第二小特征值对应的特征向量）：
   - 调用 spectral_cut::fiedler_decomposition
   - 返回 (fiedler_value, fiedler_vec)

3. 构建邻接矩阵和节点度数

4. 按 Fiedler 值排序节点索引

5. 阈值扫描（Sweep Cut）：
   初始化: vol_a = 0, cut_val = 0, best_ncut = ∞
   
   对于每个可能的分割点 split = 0..(n-2):
       将 sorted_indices[split] 加入分区 A
       更新 vol_a 和 cut_val（增量更新）
       
       vol_b = total_vol - vol_a
       若 vol_a > 0 且 vol_b > 0:
           ncut = cut_val/vol_a + cut_val/vol_b
           若 ncut < best_ncut:
               更新 best_ncut 和 best_split

6. 根据 best_split 构建最终分区

7. 计算实际的割边和割值

8. 返回 MincutResult
```

**关键设计决策**：
- 使用未归一化拉普拉斯矩阵的 Fiedler 向量（近似）
- 线性扫描而非二分搜索，确保找到全局最优阈值
- 增量更新 cut_val 避免重复计算

### 2. 增量割值更新机制

**数学原理**：

当将节点 `v` 从分区 B 移到分区 A 时：
```
对于 v 的每个邻居 u:
    若 u ∈ A:  // 边 (v,u) 从跨分区变为内部
        cut_val -= weight(v,u)
    若 u ∈ B:  // 边 (v,u) 从内部变为跨分区
        cut_val += weight(v,u)
```

**代码实现**：
```rust
for j in 0..n {
    if adj[node][j] > 0.0 {
        if in_a[j] && j != node {
            cut_val -= adj[node][j];  // 边移出割
        } else if !in_a[j] {
            cut_val += adj[node][j];  // 边移入割
        }
    }
}
```

### 3. volume 函数

**节点集体积计算**：
```rust
pub fn volume(graph: &BrainGraph, nodes: &[usize]) -> f64 {
    nodes.iter().map(|&i| graph.node_degree(i)).sum()
}
```

**用途**：
- 计算分区的加权体积
- 用于 Ncut 公式中的归一化

### 4. cut_weight 函数

**两集合间割权计算**：
```rust
pub fn cut_weight(graph: &BrainGraph, set_a: &[usize], set_b: &[usize]) -> f64 {
    let a_set: HashSet<usize> = set_a.iter().copied().collect();
    let b_set: HashSet<usize> = set_b.iter().copied().collect();
    
    graph.edges.iter()
        .filter(|e| (a_set.contains(&e.source) && b_set.contains(&e.target))
                  || (b_set.contains(&e.source) && a_set.contains(&e.target)))
        .map(|e| e.weight)
        .sum()
}
```

**复杂度**：O(E)，使用 HashSet 实现 O(1) 成员检查

## 具体技术实现

### Fiedler 向量的使用

**为什么使用 Fiedler 向量**：
- 归一化割的精确求解是 NP-hard 的
- Fiedler 向量（归一化拉普拉斯矩阵的第二小特征向量）提供松弛解
- Rayleigh 商最小化与 Ncut 目标相关

**近似性说明**：
```rust
// 当前实现使用未归一化拉普拉斯矩阵的 Fiedler 向量
// 这是归一化割的近似，而非精确解
// 精确解需要求解广义特征问题: L*x = lambda*D*x
```

### 阈值扫描优化

**为何需要扫描**：
- Fiedler 向量给出实数值，需要离散化为二分区
- 最优阈值不一定在 0 点
- 扫描所有 n-1 个可能分割点确保找到最优

**复杂度分析**：
- 排序：O(n log n)
- 扫描：O(n²)（每次更新需要 O(n) 检查邻居）
- 总复杂度：O(n² + n log n) = O(n²)

### 归一化割 vs 最小割

| 特性 | 最小割 (Stoer-Wagner) | 归一化割 (Normalized Cut) |
|------|----------------------|--------------------------|
| 目标 | 最小化割边权和 | 最小化归一化割值 |
| 分区平衡 | 不保证 | 倾向于平衡分区 |
| 极端情况 | 可能隔离单节点 | 避免极端不平衡 |
| 计算复杂度 | O(V³) | O(V³)（主要来自特征分解） |
| 适用场景 | 全局连通性分析 | 社区发现、聚类 |

## 关键代码路径与文件引用

### 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `fiedler_decomposition` | `crate::spectral_cut` | 谱分解获取 Fiedler 向量 |

### 外部依赖（ruv-neural-core）
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraph` | `ruv_neural_core::graph` | 输入图类型 |
| `MincutResult` | `ruv_neural_core::topology` | 结果类型 |
| `Result`, `RuvNeuralError` | `ruv_neural_core` | 错误处理 |

### 调用关系图
```
normalized_cut
    ├── fiedler_decomposition
    │       ├── largest_eigenvalue (power iteration)
    │       └── deflate (正交化)
    ├── BrainGraph::adjacency_matrix
    └── 阈值扫描循环
            └── 增量 cut_val 更新

volume
    └── BrainGraph::node_degree

cut_weight
    └── HashSet 成员检查
```

## 依赖与外部交互

### Crate 依赖
- **ruv-neural-core**: 核心数据类型和错误处理

### 标准库使用
- `std::collections::HashSet`: cut_weight 中的快速成员检查

### 测试覆盖

| 测试用例 | 目的 |
|----------|------|
| `test_normalized_cut_barbell` | 杠铃图分割（两个团加弱连接） |
| `test_normalized_cut_balanced` | 平衡分区验证 |
| `test_volume_computation` | 体积计算正确性 |
| `test_cut_weight_computation` | 割权计算正确性 |

## 风险、边界与改进建议

### 当前风险

1. **近似误差**
   - 使用未归一化拉普拉斯的 Fiedler 向量是近似
   - 对于某些图结构，近似质量可能较差
   - 建议：实现精确的广义特征问题求解

2. **O(n²) 扫描复杂度**
   - 对于大图，阈值扫描可能成为瓶颈
   - 建议：考虑近似扫描或早期终止策略

3. **内存使用**
   - 需要存储完整的邻接矩阵
   - 对于稀疏图，可考虑压缩存储

4. **数值稳定性**
   - Fiedler 值接近 0 时可能出现数值问题
   - 建议：添加数值稳定性检查和警告

### 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| vol_a = 0 或 vol_b = 0 | 跳过该分割点 | 正确处理 |
| 全连通图 | 产生平衡分割 | 符合预期 |
| 不连通图 | 可能产生意外结果 | 建议预处理检查 |
| 权重为 0 | 正常处理 | 可能影响分割质量 |

### 改进建议

1. **精确归一化割求解**
   ```rust
   // 求解广义特征问题 L*x = lambda*D*x
   pub fn normalized_cut_exact(graph: &BrainGraph) -> Result<MincutResult> {
       // 使用迭代方法求解广义特征问题
       // 比当前近似更准确，但更慢
   }
   ```

2. **多阈值策略**
   ```rust
   pub enum ThresholdStrategy {
       Exhaustive,      // 当前策略：扫描所有点
       BinarySearch,    // 二分搜索（假设单峰）
       Adaptive,        // 自适应步长
   }
   ```

3. **约束归一化割**
   ```rust
   // 支持分区大小约束
   pub fn normalized_cut_constrained(
       graph: &BrainGraph,
       min_partition_size: usize,
       max_partition_size: usize,
   ) -> Result<MincutResult>
   ```

4. **多路归一化割**
   ```rust
   // 直接求解 K 路归一化割，而非递归二分
   pub fn normalized_cut_kway(graph: &BrainGraph, k: usize) -> Result<MultiPartition>
   ```

5. **谱特征增强**
   ```rust
   // 使用多个特征向量进行多路分割
   pub fn spectral_clustering(graph: &BrainGraph, k: usize) -> Result<MultiPartition> {
       // 使用 K 个最小非零特征值对应的特征向量
       // 应用 K-means 聚类
   }
   ```

6. **增量更新支持**
   ```rust
   // 当图轻微变化时，增量更新分割
   pub fn update_normalized_cut(
       graph: &BrainGraph,
       previous_result: &MincutResult,
       changed_edges: &[BrainEdge],
   ) -> Result<MincutResult>
   ```
