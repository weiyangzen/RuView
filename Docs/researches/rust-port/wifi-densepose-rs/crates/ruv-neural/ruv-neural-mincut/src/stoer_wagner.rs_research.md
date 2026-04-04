# stoer_wagner.rs 深入研究

## 场景与职责

`stoer_wagner.rs` 是 `ruv-neural-mincut` crate 的全局最小割算法实现模块，基于经典的 Stoer-Wagner 算法。该算法在多项式时间内找到无向加权图的全局最小割，是图论中的基础算法之一。

### 核心职责

1. **全局最小割计算**：找到使图分离为两个连通分量的最小权重边割
2. **顶点收缩**：通过迭代收缩最紧密连接的顶点对
3. **割追踪**：在收缩过程中维护并更新最优割
4. **结果重构**：从收缩历史中重构最终的分区和割边

### 应用场景

- **网络可靠性分析**：评估网络在边失效下的连通性
- **图像分割**：作为预处理步骤识别图像中的对象边界
- **脑网络分析**：识别脑功能网络的关键连接瓶颈
- **社区发现**：检测网络中的自然分割点

## 功能点目的

### 1. stoer_wagner_mincut 函数

**主算法流程**：

```
输入: BrainGraph
输出: Result<MincutResult>

1. 验证：节点数 >= 2

2. 构建邻接矩阵 adj

3. 初始化：
   - w: 可变的权重矩阵（工作副本）
   - merged: 每个顶点对应的原始节点列表
   - active: 顶点活跃状态标记
   - best_cut_value: 当前最优割值（初始 ∞）
   - best_partition: 当前最优分区

4. 执行 n-1 个阶段（phase）：
   a. 执行 minimum_cut_phase，得到阶段结果
   b. 若 phase.cut_of_the_phase < best_cut_value:
      - 更新 best_cut_value
      - 更新 best_partition = phase.last_merged_group
   c. 合并 phase 的最后两个顶点

5. 构建最终分区：
   - partition_a = best_partition（排序后）
   - partition_b = 其余节点

6. 找出割边

7. 返回 MincutResult
```

### 2. minimum_cut_phase 函数

**最小割阶段算法（最大邻域搜索）**：

```
输入: w (权重矩阵), active (活跃标记), merged (合并历史)
输出: Result<PhaseResult>

1. 收集所有活跃节点

2. 初始化：
   - key[v]: 顶点 v 到当前集合 A 的连接权重和
   - in_a[v]: 标记 v 是否在 A 中
   - last, second_last: 最后加入的两个顶点

3. 迭代添加顶点到 A：
   第 0 次：
       选择任意活跃节点作为种子加入 A
       更新邻居的 key 值
   
   第 1..(k-1) 次：
       选择不在 A 中且 key 值最大的顶点 v
       记录 second_last = last, last = v
       将 v 加入 A
       更新所有不在 A 中的邻居的 key 值

4. 返回 PhaseResult：
   - cut_of_the_phase = key[last]（最后顶点到 A 的权重）
   - second_last, last: 最后两个顶点
   - last_merged_group: last 顶点包含的原始节点
```

**关键性质**：
- 每个阶段的 "cut of the phase" 是一个 s-t 最小割
- 全局最小割必然是某个阶段的 cut of the phase

### 3. merge_vertices 函数

**顶点收缩操作**：

```
输入/输出: w, merged, active
输入: u (保留的顶点), v (被合并的顶点)

1. 将 v 的权重加到 u：
   对于所有 i: w[u][i] += w[v][i], w[i][u] += w[i][v]

2. 消除自环：w[u][u] = 0

3. 合并原始节点集合：
   merged[u].extend(merged[v].drain(..))

4. 标记 v 为不活跃：active[v] = false
```

**性质**：
- 收缩保持图的割结构（除涉及被收缩顶点外）
- 收缩后的图顶点数减 1

### 4. PhaseResult 结构体

**阶段结果记录**：
```rust
struct PhaseResult {
    cut_of_the_phase: f64,  // 阶段割值
    second_last: usize,     // 倒数第二个加入的顶点
    last: usize,            // 最后加入的顶点
    last_merged_group: Vec<usize>,  // last 顶点包含的原始节点
}
```

### 5. find_cut_edges 函数

**割边识别**：

```
输入: graph, partition_a (HashSet)
输出: Vec<(usize, usize, f64)> (割边列表)

遍历所有边：
    若边的一个端点在 partition_a，另一个不在：
        将该边加入结果
```

## 具体技术实现

### 算法复杂度分析

| 操作 | 复杂度 | 说明 |
|------|--------|------|
| 邻接矩阵构建 | O(V²) | 稠密矩阵初始化 |
| 每个阶段 | O(V²) | 最大邻域搜索 |
| 顶点收缩 | O(V) | 权重合并 |
| 总复杂度 | O(V³) | n-1 个阶段 |

**空间复杂度**：O(V²) 用于存储权重矩阵

### 正确性保证

**定理**：Stoer-Wagner 算法返回全局最小割

**证明概要**：
1. 每个阶段产生一个 s-t 最小割（s = second_last, t = last）
2. 对于任意最小割 C，要么 C 分离 s 和 t，要么不分离
3. 若 C 分离 s 和 t，则 C 的权重 ≥ 阶段割（因为阶段割是 s-t 最小割）
4. 若 C 不分离 s 和 t，则 C 在收缩后的图中仍然存在
5. 通过归纳，算法最终会找到最小割

### 数据结构选择

**为何使用稠密矩阵**：
- 算法需要频繁随机访问任意两顶点间的权重
- 稠密矩阵提供 O(1) 访问
- 对于脑网络（通常 V < 1000），空间可接受

**活跃节点追踪**：
- 使用 `Vec<bool>` 而非集合，O(1) 检查且缓存友好
- 遍历活跃节点时过滤，而非维护动态列表

## 关键代码路径与文件引用

### 内部依赖
无（纯算法实现）

### 外部依赖（ruv-neural-core）
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraph` | `ruv_neural_core::graph` | 输入图类型 |
| `MincutResult` | `ruv_neural_core::topology` | 结果类型 |
| `Result`, `RuvNeuralError` | `ruv_neural_core` | 错误处理 |

### 调用关系图
```
stoer_wagner_mincut
    ├── BrainGraph::adjacency_matrix
    ├── minimum_cut_phase (n-1 次)
    │       └── 最大邻域搜索
    ├── merge_vertices (n-1 次)
    │       └── 权重矩阵更新
    └── find_cut_edges

调用方：
    - dynamic.rs: DynamicMincutTracker::update
    - benchmark.rs: benchmark_stoer_wagner
    - coherence.rs: CoherenceDetector (间接)
```

## 依赖与外部交互

### Crate 依赖
- **ruv-neural-core**: 核心数据类型和错误处理

### 标准库
- `std::collections::HashSet`: 分区成员快速检查（find_cut_edges）

### 测试覆盖

| 测试用例 | 目的 | 验证内容 |
|----------|------|----------|
| `test_stoer_wagner_known_graph` | 经典 4 节点图 | 割值 = 4.0 |
| `test_stoer_wagner_complete_k4` | 完全图 K4 | 割值 = 3.0 |
| `test_stoer_wagner_disconnected` | 不连通图 | 割值 = 0 |
| `test_stoer_wagner_single_node` | 边界：单节点 | 返回错误 |
| `test_stoer_wagner_complete_kn` | 参数化测试 K3-K6 | 割值 = n-1 |

## 风险、边界与改进建议

### 当前风险

1. **O(V³) 复杂度限制**
   - 对于 V > 1000 的图，运行时间显著增加
   - 脑网络通常 V < 100，当前实现可接受
   - 建议：对于大图，考虑 Karger 算法或近似算法

2. **稠密矩阵内存**
   - V = 1000 时需要 8MB（f64 矩阵）
   - V = 10000 时需要 800MB
   - 建议：大图使用稀疏矩阵或压缩存储

3. **数值稳定性**
   - 权重累加可能产生浮点误差
   - 建议：对于整数权重，使用整数运算

4. **无并行化**
   - 算法本质是顺序的（顶点收缩依赖前一个阶段）
   - 建议：探索并行化变体或 GPU 加速

### 边界条件

| 边界条件 | 当前行为 | 验证 |
|----------|----------|------|
| V = 1 | 返回错误 | 已测试 |
| V = 2 | 单一边权重 | 正确 |
| 权重 = 0 | 正常处理 | 割值可能为 0 |
| 负权重 | 未定义行为 | 应添加验证 |
| 自环 | 被忽略 | 邻接矩阵对角线为 0 |

### 改进建议

1. **稀疏图优化**
   ```rust
   // 对于稀疏图使用邻接表 + 斐波那契堆
   pub fn stoer_wagner_mincut_sparse(graph: &BrainGraph) -> Result<MincutResult> {
       // 使用优先队列实现 O(E + V log V) 每阶段
   }
   ```

2. **早期终止**
   ```rust
   // 当找到割值小于阈值的割时提前终止
   pub fn stoer_wagner_with_threshold(
       graph: &BrainGraph, 
       threshold: f64
   ) -> Option<MincutResult>
   ```

3. **近似算法**
   ```rust
   // Karger 算法：O(V²) 蒙特卡洛算法
   pub fn karger_mincut(graph: &BrainGraph, iterations: usize) -> MincutResult {
       // 多次运行取最小值，高概率找到最优解
   }
   ```

4. **增量更新**
   ```rust
   // 当图轻微变化时，增量更新最小割
   pub fn update_mincut_incrementally(
       graph: &BrainGraph,
       previous_result: &MincutResult,
       changed_edges: &[BrainEdge],
   ) -> Result<MincutResult>
   ```

5. **多割枚举**
   ```rust
   // 返回前 k 个最小割，而非仅最优
   pub fn stoer_wagner_k_best(graph: &BrainGraph, k: usize) -> Vec<MincutResult>
   ```

6. **权重类型泛化**
   ```rust
   // 支持任意可相加和比较的类型
   pub fn stoer_wagner_mincut_generic<W: Weight>(graph: &BrainGraph<W>) -> Result<MincutResult<W>>
   where W: Add<Output=W> + Ord + Copy
   ```

7. **确定性保证**
   ```rust
   // 添加随机化阶段的确定性变体
   // 当前实现使用第一个活跃节点作为种子，是确定性的
   // 可考虑随机化种子选择并运行多次
   ```

8. **可视化支持**
   ```rust
   pub struct StoerWagnerTrace {
       pub phases: Vec<PhaseTrace>,  // 每个阶段的详细信息
   }
   
   pub fn stoer_wagner_with_trace(graph: &BrainGraph) -> (MincutResult, StoerWagnerTrace)
   ```
