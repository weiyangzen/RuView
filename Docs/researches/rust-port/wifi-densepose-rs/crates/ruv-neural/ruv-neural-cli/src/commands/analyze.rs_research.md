# analyze.rs 深度研究文档

## 1. 场景与职责

`analyze.rs` 是 rUv Neural CLI 的**脑连接图分析命令模块**，负责加载预计算的脑连接图（BrainGraph）JSON 文件，执行全面的拓扑分析并输出统计报告。该模块是神经科学数据分析流程中的核心分析环节，连接了图数据生成与结果解释。

### 核心职责
- 加载并验证脑连接图 JSON 数据
- 计算图的基本统计指标（节点数、边数、密度、总权重）
- 执行节点度统计（均值、最小值、最大值）
- 调用全局最小割算法（Stoer-Wagner）检测图的分区结构
- 分析边权重分布特征
- 提供可选的 ASCII 可视化输出
- 支持 CSV 格式的指标导出

### 在系统中的位置
```
sensor data → simulate → graph construction → analyze → decode/report
                                    ↑
                              [analyze.rs]
```

## 2. 功能点目的

### 2.1 图加载与解析
- **目的**：从文件系统读取序列化的脑连接图数据
- **输入**：JSON 格式的 BrainGraph 文件路径
- **输出**：解析后的 `BrainGraph` 结构体
- **错误处理**：文件读取失败、JSON 解析失败时返回详细错误信息

### 2.2 基础图统计
- **节点数（num_nodes）**：脑区/通道数量
- **边数（edges.len()）**：实际检测到的功能连接数
- **密度（density）**：实际边数与可能边数的比值，反映网络连接紧密程度
- **总权重（total_weight）**：所有连接强度的总和
- **时间戳信息**：分析窗口的时间定位

### 2.3 度统计（Degree Statistics）
- **加权度（Weighted Degree）**：每个节点所有连接边的权重和
- **统计量**：均值、最小值、最大值
- **意义**：识别网络中的枢纽节点（hub nodes）

### 2.4 最小割分析（Mincut Analysis）
- **算法**：Stoer-Wagner 全局最小割
- **目的**：发现网络的自然分区，识别功能模块
- **输出**：割值、分区 A/B 的节点列表、跨分区边、平衡比率
- **平衡比率**：min(|A|, |B|) / max(|A|, |B|)，评估分区的均衡性

### 2.5 边权重分布
- **统计量**：均值、最小值、最大值
- **用途**：评估连接强度的整体分布特征

### 2.6 ASCII 可视化（可选）
- **触发条件**：`--ascii` 标志
- **显示限制**：最多 20×20 的邻接矩阵
- **字符映射**：
  - `#`：权重 > 0.8（强连接）
  - `*`：权重 > 0.5（中等连接）
  - `+`：权重 > 0.2（弱连接）
  - `.`：权重 ≤ 0.2（极弱连接）
  - 空格：无连接

### 2.7 CSV 导出（可选）
- **触发条件**：`--csv <path>` 参数
- **格式**：`node,degree,num_edges`
- **用途**：下游统计分析、可视化工具输入

## 3. 具体技术实现

### 3.1 关键流程

```rust
pub fn run(input: &str, ascii: bool, csv_output: Option<String>) -> Result<(), Box<dyn std::error::Error>>
```

**执行流程：**
1. 使用 `fs::read_to_string` 读取输入文件
2. 使用 `serde_json::from_str` 反序列化为 `BrainGraph`
3. 打印基础图信息（节点数、边数、密度等）
4. 计算并打印度统计
5. 调用 `stoer_wagner_mincut` 计算最小割
6. 计算并打印边权重分布
7. 条件执行 ASCII 可视化
8. 条件执行 CSV 导出

### 3.2 核心数据结构

**BrainGraph**（来自 `ruv_neural_core::graph`）：
```rust
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,
    pub window_duration_s: f64,
    pub atlas: Atlas,
}
```

**BrainEdge**：
```rust
pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,
    pub frequency_band: FrequencyBand,
}
```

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

### 3.3 算法细节

**度计算**：
```rust
let degrees: Vec<f64> = (0..graph.num_nodes)
    .map(|i| graph.node_degree(i))
    .collect();
```

**邻接矩阵构建**（用于 ASCII 可视化）：
```rust
let adj = graph.adjacency_matrix();  // n×n 稠密矩阵
```

**最小割调用**：
```rust
match stoer_wagner_mincut(&graph) {
    Ok(mc) => { /* 输出结果 */ }
    Err(e) => { /* 输出错误信息 */ }
}
```

### 3.4 CSV 生成实现

```rust
fn write_csv(graph: &BrainGraph, degrees: &[f64], path: &str) -> Result<(), Box<dyn std::error::Error>> {
    let mut csv = String::from("node,degree,num_edges\n");
    for i in 0..graph.num_nodes {
        let num_edges = graph.edges.iter()
            .filter(|e| e.source == i || e.target == i)
            .count();
        csv.push_str(&format!("{},{:.6},{}\n", i, degrees.get(i).copied().unwrap_or(0.0), num_edges));
    }
    fs::write(path, csv)?;
    Ok(())
}
```

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraph` | `ruv_neural_core::graph::BrainGraph` | 核心图数据结构 |
| `stoer_wagner_mincut` | `ruv_neural_mincut::stoer_wagner_mincut` | 全局最小割算法 |
| `MincutResult` | `ruv_neural_core::topology::MincutResult` | 最小割结果类型 |

### 4.2 调用链

```
main.rs (CLI 解析)
  └── commands::analyze::run()
        ├── fs::read_to_string()          [标准库]
        ├── serde_json::from_str()        [serde]
        ├── graph.density()               [BrainGraph 方法]
        ├── graph.total_weight()          [BrainGraph 方法]
        ├── graph.node_degree()           [BrainGraph 方法]
        ├── stoer_wagner_mincut()         [ruv_neural_mincut]
        ├── graph.adjacency_matrix()      [BrainGraph 方法]
        └── write_csv()                   [本地函数]
```

### 4.3 测试覆盖

**测试函数**：
- `analyze_from_json`：验证基本分析流程
- `analyze_with_csv`：验证 CSV 导出功能

**测试数据构造**：
```rust
fn test_graph() -> BrainGraph {
    BrainGraph {
        num_nodes: 4,
        edges: vec![
            BrainEdge { source: 0, target: 1, weight: 0.8, ... },
            BrainEdge { source: 1, target: 2, weight: 0.5, ... },
            BrainEdge { source: 2, target: 3, weight: 0.9, ... },
        ],
        timestamp: 0.0,
        window_duration_s: 1.0,
        atlas: Atlas::Custom(4),
    }
}
```

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `std::fs` | 文件读写操作 |
| `serde_json` | JSON 序列化/反序列化 |
| `ruv_neural_core` | 核心类型定义（BrainGraph, BrainEdge, Atlas 等） |
| `ruv_neural_mincut` | 最小割算法实现 |
| `tracing` | 日志记录（`tracing::info!`） |

### 5.2 与 mincut crate 的交互

```rust
// 调用签名
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult>

// 内部实现（ruv_neural_mincut/src/stoer_wagner.rs）
// - 构建邻接矩阵
// - 执行 n-1 个最小割阶段
// - 合并顶点并追踪最优割
// - 时间复杂度：O(V³)
```

### 5.3 与 core crate 的交互

```rust
// BrainGraph 提供的方法
impl BrainGraph {
    pub fn adjacency_matrix(&self) -> Vec<Vec<f64>>;
    pub fn node_degree(&self, node: usize) -> f64;
    pub fn density(&self) -> f64;
    pub fn total_weight(&self) -> f64;
}
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **内存消耗**
   - **风险**：`adjacency_matrix()` 构建稠密 n×n 矩阵，对于大图（n > 10000）内存消耗严重
   - **影响**：ASCII 可视化功能受限
   - **缓解**：当前限制显示 20×20，但矩阵仍完整构建

2. **最小割失败处理**
   - **风险**：`stoer_wagner_mincut` 可能返回错误（如节点数 < 2）
   - **当前处理**：优雅地打印错误信息，继续执行其他分析
   - **建议**：考虑添加重试机制或备选算法

3. **CSV 边数计算效率**
   - **风险**：`write_csv` 中对每个节点遍历所有边，时间复杂度 O(n×m)
   - **影响**：大图时性能下降
   - **优化**：可预计算每个节点的边数

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 空图（num_nodes = 0） | 度统计返回 0，最小割报错 |
| 单边图（num_nodes = 2, 1 edge） | 正常分析，最小割将图分为两个单节点分区 |
| 无边图 | 密度为 0，所有度为 0，最小割值为 0 |
| 非连通图 | 最小割值为 0，分区对应连通分量 |
| 超大图（> 20 节点） | ASCII 可视化仅显示前 20 个节点 |

### 6.3 改进建议

1. **性能优化**
   ```rust
   // 建议：延迟构建邻接矩阵，仅当需要时
   fn print_ascii_graph_lazy(graph: &BrainGraph) {
       let n = graph.num_nodes.min(20);
       // 按需查询边权重，不构建完整矩阵
       for i in 0..n {
           for j in 0..n {
               let w = graph.edge_weight(i, j).unwrap_or(0.0);
               // ...
           }
       }
   }
   ```

2. **增强分析指标**
   - 添加聚类系数计算
   - 添加特征路径长度
   - 添加小世界网络指标

3. **可视化增强**
   - 支持导出到 Graphviz DOT 格式（已在 export.rs 中实现）
   - 支持生成交互式 HTML 报告

4. **错误处理改进**
   - 添加输入文件格式验证
   - 提供更详细的错误上下文

5. **并发优化**
   - 度统计和边权重分布计算可并行执行
   - 使用 `rayon` 进行并行迭代

### 6.4 安全考虑

- **文件路径**：未对输入路径进行安全检查，依赖操作系统权限控制
- **JSON 解析**：使用 `serde_json`，对恶意构造的输入有基本的防护
- **浮点处理**：所有浮点运算使用标准 IEEE 754，边界情况已处理（`is_finite` 检查在 BrainGraph::validate 中）
