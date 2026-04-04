# mincut.rs 深度研究文档

## 1. 场景与职责

`mincut.rs` 是 rUv Neural CLI 的**最小割计算命令模块**，专门负责在脑连接图上执行全局最小割（Stoer-Wagner）和多路割（Multi-way cut）分析。该模块是网络拓扑分割的核心工具，用于识别脑功能网络的自然模块结构。

### 核心职责
- 加载脑连接图 JSON 数据
- 执行 Stoer-Wagner 全局最小割算法（二分区）
- 执行多路割算法（k 分区，k > 2）
- 输出割值、分区信息和可视化
- 提供 ASCII 分区可视化

### 在系统中的位置
```
BrainGraph → mincut.rs → [MincutResult/MultiPartition]
                              ↓
                    [分区分析/模块检测]
```

### 算法应用场景
1. **功能模块识别**：发现脑网络的社区结构
2. **网络鲁棒性分析**：评估网络的最小连接代价
3. **动态网络追踪**：监测模块结构随时间的变化
4. **病理网络分析**：识别异常连接模式

## 2. 功能点目的

### 2.1 Stoer-Wagner 全局最小割（二分区）
- **算法**：Stoer-Wagner 算法，时间复杂度 O(V³)
- **目的**：找到将图分成两部分的最小代价割
- **输出**：
  - 割值（cut_value）：跨分区边的权重和
  - 分区 A/B 的节点列表
  - 跨分区边列表
  - 平衡比率（balance ratio）

**平衡比率计算**：
```rust
pub fn balance_ratio(&self) -> f64 {
    let a = self.partition_a.len() as f64;
    let b = self.partition_b.len() as f64;
    if a == 0.0 || b == 0.0 { return 0.0; }
    a.min(b) / a.max(b)
}
```

### 2.2 多路割（Multi-way Cut，k 分区）
- **触发条件**：`-k <n>` 参数且 n > 2
- **算法**：递归归一化割（Recursive Normalized Cut）
- **目的**：将图分割为 k 个模块
- **输出**：
  - 总割值
  - Newman-Girvan 模块度（modularity）
  - 各分区节点列表

**模块度（Modularity）**：
- 衡量分区质量的指标
- 范围 [-0.5, 1]，正值表示有意义的社区结构
- 值越高表示社区内部连接越紧密

### 2.3 ASCII 分区可视化
- **显示限制**：最多 40 个节点
- **分区标签**：A, B, C, D, E, F, G, H（最多 8 个分区）
- **输出格式**：
  ```
    AABBBCC...
    ... (100 nodes total)
  
    A = 30 nodes
    B = 40 nodes
    C = 30 nodes
  ```

## 3. 具体技术实现

### 3.1 主入口函数

```rust
pub fn run(input: &str, k: Option<usize>) -> Result<(), Box<dyn std::error::Error>>
```

**执行流程：**
1. 读取并解析 BrainGraph JSON
2. 根据 `k` 参数选择算法分支：
   - `Some(k)` 且 k > 2 → 多路割
   - 其他 → Stoer-Wagner 二分区
3. 执行对应算法
4. 输出结果和可视化

### 3.2 算法分支逻辑

```rust
match k {
    Some(k_val) if k_val > 2 => {
        // 多路割分支
        let result = multiway_cut(&graph, k_val)?;
        println!("  Multi-way cut (k={k_val}):");
        println!("    Total cut value: {:.4}", result.cut_value);
        println!("    Modularity:      {:.4}", result.modularity);
        println!("    Partitions:      {}", result.num_partitions());
        // ...
        print_partition_ascii(&graph, &result.partitions);
    }
    _ => {
        // Stoer-Wagner 分支
        let mc = stoer_wagner_mincut(&graph)?;
        println!("  Stoer-Wagner minimum cut:");
        println!("    Cut value:     {:.4}", mc.cut_value);
        // ...
        print_partition_ascii(&graph, &[mc.partition_a.clone(), mc.partition_b.clone()]);
    }
}
```

### 3.3 分区可视化实现

```rust
fn print_partition_ascii(graph: &BrainGraph, partitions: &[Vec<usize>]) {
    println!("  Partition layout:");

    // 构建节点到分区的映射
    let mut node_partition = vec![0usize; graph.num_nodes];
    for (pid, partition) in partitions.iter().enumerate() {
        for &node in partition {
            if node < graph.num_nodes {
                node_partition[node] = pid;
            }
        }
    }

    // 分区标签字符
    let labels = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H'];

    // 打印节点分区布局（最多 40 个）
    let n = graph.num_nodes.min(40);
    print!("    ");
    for i in 0..n {
        let pid = node_partition[i];
        let ch = labels.get(pid).copied().unwrap_or('?');
        print!("{ch}");
    }
    println!();

    if graph.num_nodes > 40 {
        println!("    ... ({} nodes total)", graph.num_nodes);
    }

    // 打印分区统计
    for (pid, partition) in partitions.iter().enumerate() {
        let ch = labels.get(pid).copied().unwrap_or('?');
        println!("    {ch} = {} nodes", partition.len());
    }
}
```

### 3.4 依赖的数据结构

**MincutResult**（来自 `ruv_neural_core::topology`）：
```rust
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}
```

**MultiPartition**（来自 `ruv_neural_core::topology`）：
```rust
pub struct MultiPartition {
    pub partitions: Vec<Vec<usize>>,
    pub cut_value: f64,
    pub modularity: f64,
}
```

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraph` | `ruv_neural_core::graph::BrainGraph` | 图数据结构 |
| `stoer_wagner_mincut` | `ruv_neural_mincut::stoer_wagner_mincut` | 全局最小割算法 |
| `multiway_cut` | `ruv_neural_mincut::multiway_cut` | 多路割算法 |
| `MincutResult` | `ruv_neural_core::topology::MincutResult` | 二分区结果 |
| `MultiPartition` | `ruv_neural_core::topology::MultiPartition` | 多分区结果 |

### 4.2 调用链

```
main.rs (CLI 解析)
  └── commands::mincut::run()
        ├── fs::read_to_string()          [标准库]
        ├── serde_json::from_str()        [serde]
        ├── stoer_wagner_mincut()         [ruv_neural_mincut]
        │     └── stoer_wagner.rs
        │           ├── minimum_cut_phase()
        │           ├── merge_vertices()
        │           └── find_cut_edges()
        ├── multiway_cut()                [ruv_neural_mincut]
        │     └── multiway.rs
        │           ├── build_subgraph()
        │           ├── normalized_cut()
        │           ├── compute_modularity()
        │           └── compute_total_cut()
        └── print_partition_ascii()       [本地函数]
```

### 4.3 算法实现细节

**Stoer-Wagner 算法**（`ruv_neural_mincut/src/stoer_wagner.rs`）：
1. 构建邻接矩阵
2. 执行 n-1 个"最小割阶段"
3. 每个阶段：
   - 贪婪地添加最紧密连接的节点
   - 记录"阶段割值"
   - 合并最后两个添加的节点
4. 返回所有阶段中的最小割

**多路割算法**（`ruv_neural_mincut/src/multiway.rs`）：
1. 初始化：所有节点在一个分区
2. 循环直到达到 k 个分区：
   - 选择最大的分区进行分割
   - 在该分区上应用归一化割
   - 替换原分区为两个新分区
3. 计算模块度和总割值

### 4.4 测试覆盖

**测试函数**：
- `mincut_two_way`：验证 Stoer-Wagner 二分区
- `mincut_multiway`：验证多路割（k=3）

**测试图结构**：
```
0 --5.0-- 1 --5.0-- 2
                    |
                   0.5
                    |
3 --5.0-- 4 --5.0-- 5
```
- 两个强连接子图（0-1-2 和 3-4-5）
- 弱桥接边（2-3，权重 0.5）
- 预期最小割应分离两个子图

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `std::fs` | 文件读取 |
| `serde_json` | JSON 解析 |
| `ruv_neural_core` | 核心类型定义 |
| `ruv_neural_mincut` | 割算法实现 |
| `tracing` | 日志记录 |

### 5.2 与 mincut crate 的详细交互

```rust
// Stoer-Wagner 调用
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult> {
    let n = graph.num_nodes;
    if n < 2 { return Err(...); }
    
    let adj = graph.adjacency_matrix();
    // ... 算法实现
}

// 多路割调用
pub fn multiway_cut(graph: &BrainGraph, k: usize) -> Result<MultiPartition> {
    if k < 2 { return Err(...); }
    if graph.num_nodes < k { return Err(...); }
    
    // 递归二分...
}
```

### 5.3 归一化割依赖

多路割内部依赖归一化割算法：
```rust
// multiway.rs
use crate::normalized::normalized_cut;

// 在子图上应用归一化割
let sub_result = normalized_cut(&subgraph)?;
```

归一化割实现（`ruv_neural_mincut/src/normalized.rs`）：
- 计算 Fiedler 向量（拉普拉斯矩阵第二小特征值对应的特征向量）
- 沿排序后的 Fiedler 值扫描最优分割点
- 使用增量算法高效计算割值和体积

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **算法复杂度**
   - **风险**：Stoer-Wagner 为 O(V³)，大图时性能下降
   - **影响**：节点数 > 1000 时计算时间显著增加
   - **缓解**：当前用于脑网络分析，节点数通常 < 500

2. **内存消耗**
   - **风险**：`adjacency_matrix()` 构建稠密矩阵
   - **影响**：O(V²) 内存，大图时可能溢出
   - **建议**：对稀疏图使用稀疏矩阵表示

3. **多路割的 k 值限制**
   - **风险**：k 值过大时可能无法完成分割
   - **处理**：当分区大小 < 2 时提前停止
   - **当前行为**：可能返回少于 k 个分区

4. **分区标签限制**
   - **风险**：ASCII 可视化仅支持 8 个分区标签（A-H）
   - **影响**：k > 8 时显示为 '?'

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 节点数 < 2 | Stoer-Wagner 返回错误 |
| k < 2 | 使用 Stoer-Wagner 而非多路割 |
| k > num_nodes | 多路割返回错误 |
| 非连通图 | 最小割值为 0，分区对应连通分量 |
| 所有边权重为 0 | 最小割值为 0，任意分区 |
| 完全图 | 最小割为 n-1（单位权重） |

### 6.3 改进建议

1. **性能优化：稀疏矩阵**
   ```rust
   // 使用稀疏表示减少内存
   type SparseAdj = HashMap<usize, Vec<(usize, f64)>>;
   
   fn stoer_wagner_sparse(graph: &BrainGraph) -> Result<MincutResult> {
       let adj = build_sparse_adjacency(graph);
       // ... 使用稀疏操作的算法实现
   }
   ```

2. **增量算法支持**
   ```rust
   // 支持动态图的最小割更新
   pub struct DynamicMincut {
       current_mincut: MincutResult,
       graph: BrainGraph,
   }
   
   impl DynamicMincut {
       pub fn update_edge(&mut self, source: usize, target: usize, weight: f64) {
           // 仅更新受影响的割
       }
   }
   ```

3. **更多分割算法**
   ```rust
   // 添加谱聚类选项
   pub enum PartitionAlgorithm {
       StoerWagner,
       NormalizedCut,
       SpectralClustering,
       Louvain,
   }
   ```

4. **可视化增强**
   ```rust
   // 支持更多分区标签
   const LABELS: &[char] = &[
       'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H',
       'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
       // ... 或数字
   ];
   ```

5. **结果导出**
   ```rust
   // 添加 --output 选项保存分区结果
   #[arg(short, long)]
   output: Option<String>,
   
   // 输出格式：JSON 包含分区信息和模块度
   ```

6. **并行化**
   ```rust
   // 多路割的各次分割可并行
   use rayon::prelude::*;
   
   partitions.par_iter_mut().for_each(|partition| {
       // 独立分割各分区
   });
   ```

### 6.4 安全考虑

- **输入验证**：图节点数、边索引范围在 `BrainGraph::validate` 中检查
- **浮点比较**：使用 `> 0.0` 而非 `!= 0.0` 避免负零问题
- **除零保护**：平衡比率计算中检查分区非空

### 6.5 算法选择建议

| 场景 | 推荐算法 | 原因 |
|------|----------|------|
| 快速二分区 | Stoer-Wagner | 精确全局最小割 |
| 平衡分区 | Normalized Cut | 考虑分区体积 |
| 多模块检测 | Multi-way Cut | 自动确定分割点 |
| 大规模图 | Louvain | O(n log n) 复杂度 |
| 动态图 | Dynamic Mincut | 增量更新 |
