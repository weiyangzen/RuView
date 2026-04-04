# petgraph_bridge.rs 研究文档

## 场景与职责

`petgraph_bridge.rs` 是 `ruv-neural-graph` crate 的互操作模块，提供 `BrainGraph` 与 `petgraph` 库类型之间的双向转换。该模块使 rUv Neural 系统能够利用 petgraph 生态系统中丰富的图算法（连通分量、最短路径、最大流、社区检测等）。

**核心职责：**
1. 将 `BrainGraph` 转换为 `petgraph::Graph`（UnGraph）
2. 将 `petgraph::Graph` 转换回 `BrainGraph`
3. 提供节点索引映射辅助函数
4. 保持图结构、权重和元数据的完整性

## 功能点目的

### 1. to_petgraph 函数
将 `BrainGraph` 转换为 petgraph 的无向图：
- 创建 `UnGraph<usize, f64>` 类型图
- 节点权重为原始节点索引（usize）
- 边权重为连接强度（f64）
- 确保所有节点都被创建（包括孤立节点）

### 2. from_petgraph 函数
将 petgraph 图转换回 `BrainGraph`：
- 提取节点数和边列表
- 需要外部提供 `Atlas` 和 `timestamp`（petgraph 不存储这些）
- 默认使用 `PhaseLockingValue` 和 `Alpha` 频带（信息丢失警告）

### 3. node_index 辅助函数
提供从区域 ID 到 `NodeIndex` 的映射：
- petgraph 节点按 0..num_nodes 顺序添加
- `NodeIndex::new(i)` 直接对应区域 i

## 具体技术实现

### 数据结构

```rust
// 转换函数签名
pub fn to_petgraph(graph: &BrainGraph) -> UnGraph<usize, f64>

pub fn from_petgraph(
    pg: &UnGraph<usize, f64>,
    atlas: Atlas,
    timestamp: f64,
) -> BrainGraph

// 辅助函数
pub fn node_index(region_id: usize) -> NodeIndex
```

### 关键流程

**BrainGraph → Petgraph：**
```
BrainGraph
    ↓
创建 UnGraph::new_undirected()
    ↓
for i in 0..num_nodes:
    pg.add_node(i)  // 节点权重 = 原始索引
    ↓
for edge in edges:
    pg.add_edge(
        node_indices[edge.source],
        node_indices[edge.target],
        edge.weight
    )
    ↓
返回 UnGraph
```

**Petgraph → BrainGraph：**
```
UnGraph<usize, f64>
    ↓
num_nodes = pg.node_count()
    ↓
for edge_ref in pg.edge_references():
    source = pg[edge_ref.source()]
    target = pg[edge_ref.target()]
    weight = edge_ref.weight()
    创建 BrainEdge（metric/band 使用默认值）
    ↓
创建 BrainGraph {
        num_nodes,
        edges,
        timestamp,  // 外部提供
        window_duration_s: 0.0,  // 信息丢失
        atlas,  // 外部提供
    }
```

### 类型映射

| rUv Neural | Petgraph | 说明 |
|-----------|----------|------|
| `BrainGraph` | `UnGraph<usize, f64>` | 无向图 |
| `BrainEdge::source/target` | `NodeIndex` | 节点索引 |
| `BrainEdge::weight` | `f64`（边权重） | 连接强度 |
| `BrainRegion::id` | `usize`（节点权重） | 区域标识 |
| `ConnectivityMetric` | 无 | 转换时丢失 |
| `FrequencyBand` | 无 | 转换时丢失 |
| `timestamp` | 无 | 需外部提供 |
| `window_duration_s` | 无 | 默认 0.0 |

## 关键代码路径与文件引用

### 外部依赖
- `petgraph::graph::{Graph, NodeIndex, UnGraph}`: petgraph 图类型
- `petgraph::visit::EdgeRef`: 边遍历 trait
- `ruv_neural_core::brain::Atlas`: 图谱类型
- `ruv_neural_core::graph::{BrainEdge, BrainGraph, ConnectivityMetric}`: 核心图类型
- `ruv_neural_core::signal::FrequencyBand`: 频带类型

### 关键代码位置
- 行 17-36: `to_petgraph` 实现
- 行 42-71: `from_petgraph` 实现
- 行 77-79: `node_index` 辅助函数
- 行 81-161: 单元测试

## 依赖与外部交互

### 上游调用方
- 需要使用 petgraph 算法的分析代码
- 外部工具集成（导出到标准图格式）

### 下游依赖
- `petgraph` crate:
  - `UnGraph`: 无向图类型
  - `NodeIndex`: 节点索引类型
  - `EdgeRef`: 边引用 trait
- `ruv-neural-core/src/graph.rs`:
  - `BrainGraph`: 核心图结构
  - `BrainEdge`: 边结构
  - `ConnectivityMetric`: 连接度量枚举
- `ruv-neural-core/src/brain.rs`:
  - `Atlas`: 图谱类型
- `ruv-neural-core/src/signal.rs`:
  - `FrequencyBand`: 频带枚举

### 测试覆盖
- `round_trip_preserves_structure`: 往返转换保持结构
- `petgraph_has_correct_node_count`: 节点数正确
- `petgraph_has_correct_edge_count`: 边数正确
- `empty_graph_round_trip`: 空图往返测试

## 风险、边界与改进建议

### 当前限制

1. **信息丢失**: `from_petgraph` 无法恢复 `ConnectivityMetric`、`FrequencyBand`、`window_duration_s`
2. **单向节点权重**: 假设 petgraph 节点权重为原始索引，未验证
3. **无向图限制**: 仅支持 `UnGraph`，未支持 `DiGraph`
4. **无属性保留**: 未处理节点/边的其他属性
5. **默认边属性**: 转换回 BrainGraph 时使用硬编码默认值

### 边界条件

1. **孤立节点**: `to_petgraph` 确保创建所有节点，即使无边
2. **重复边**: petgraph 支持多图（重复边），BrainGraph 也支持
3. **自环**: 未显式处理，依赖输入数据有效性
4. **空图**: 正确处理零节点/零边情况

### 改进建议

1. **元数据保留**
   ```rust
   // 使用 petgraph 的节点/边属性存储额外信息
   pub fn to_petgraph_with_meta(graph: &BrainGraph) -> UnGraph<usize, EdgeMeta> {
       struct EdgeMeta {
           weight: f64,
           metric: ConnectivityMetric,
           band: FrequencyBand,
       }
       // ...
   }
   ```

2. **有向图支持**
   ```rust
   use petgraph::graph::DiGraph;
   
   pub fn to_petgraph_directed(graph: &BrainGraph) -> DiGraph<usize, f64> {
       // 虽然 BrainGraph 是无向的，但可支持有向分析
   }
   ```

3. **验证节点权重**
   ```rust
   pub fn from_petgraph_validated(
       pg: &UnGraph<usize, f64>,
       atlas: Atlas,
       timestamp: f64,
   ) -> Result<BrainGraph> {
       // 验证节点权重是 0..n 的排列
       let mut indices: Vec<_> = pg.node_weights().collect();
       indices.sort();
       for (i, &idx) in indices.iter().enumerate() {
           if idx != i {
               return Err(RuvNeuralError::Graph("Invalid node indices".into()));
           }
       }
       // ...
   }
   ```

4. **图格式导出**
   ```rust
   pub fn to_graphml(graph: &BrainGraph) -> String {
       let pg = to_petgraph(graph);
       // 使用 petgraph::output::graphml
   }
   
   pub fn to_dot(graph: &BrainGraph) -> String {
       let pg = to_petgraph(graph);
       format!("{:?}", Dot::new(&pg))
   }
   ```

5. **算法封装**
   ```rust
   pub fn connected_components(graph: &BrainGraph) -> usize {
       let pg = to_petgraph(graph);
       petgraph::algo::connected_components(&pg)
   }
   
   pub fn shortest_path(graph: &BrainGraph, start: usize, end: usize) -> Option<f64> {
       let pg = to_petgraph(graph);
       let path = petgraph::algo::dijkstra(&pg, node_index(start), Some(node_index(end)), |e| *e.weight());
       path.get(&node_index(end)).copied()
   }
   ```

6. **错误处理增强**
   ```rust
   pub enum BridgeError {
       NodeIndexMismatch { expected: usize, found: usize },
       InvalidEdgeWeight(f64),
       MissingMetadata(&'static str),
   }
   ```

7. **性能优化**
   ```rust
   // 避免不必要的克隆
   pub fn to_petgraph_ref<'a>(graph: &'a BrainGraph) -> UnGraph<&'a usize, &'a f64> {
       // 使用引用而非复制（需生命周期管理）
   }
   ```
