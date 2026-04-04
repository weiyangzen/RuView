# graph.rs 研究报告

## 场景与职责

`graph.rs` 是 `ruv-neural-core` crate 中负责大脑连接图（brain connectivity graph）数据结构的模块。该模块定义了表示脑区间功能连接的有权无向图，支持多种连接性度量指标，为后续的拓扑分析（如最小割、模块检测）提供基础数据结构。

**核心职责：**
1. 定义脑连接图的边（BrainEdge）和图（BrainGraph）数据结构
2. 支持多种连接性度量指标（PLV、AEC、WPLI、相干性等）
3. 提供图的基本操作（邻接矩阵构建、边权重查询、节点度数计算）
4. 实现图序列（BrainGraphSequence）用于时序分析

## 功能点目的

### 1. ConnectivityMetric 枚举
定义神经科学中常用的功能连接度量方法：
- **PhaseLockingValue (PLV)**: 相位锁定值，衡量信号相位同步性
- **AmplitudeEnvelopeCorrelation (AEC)**: 振幅包络相关，衡量振幅耦合
- **WeightedPhaseLagIndex (WPLI)**: 加权相位滞后指数，对体积传导鲁棒
- **Coherence**: 相干性，频域相关度量
- **GrangerCausality**: 格兰杰因果，方向性影响度量
- **TransferEntropy**: 传递熵，基于信息论的非线性因果
- **MutualInformation**: 互信息，统计依赖性度量

### 2. BrainEdge 结构体
图中的单条边，包含：
- `source`, `target`: 节点索引（脑区编号）
- `weight`: 连接强度（归一化到 [0, 1] 或 [-1, 1]）
- `metric`: 使用的连接性度量方法
- `frequency_band`: 频带（如 Alpha、Beta）

### 3. BrainGraph 结构体
时序窗口内的完整连接图：
- `num_nodes`: 节点数量（与脑图谱区域数对应）
- `edges`: 边列表（稀疏表示）
- `timestamp`: 时间戳
- `window_duration_s`: 分析窗口长度
- `atlas`: 使用的脑图谱

### 4. BrainGraphSequence 结构体
时序图序列，用于动态网络分析：
- 支持滑动窗口分析
- 可计算总持续时间

## 具体技术实现

### 关键数据结构

```rust
// 连接性度量枚举（行 10-26）
pub enum ConnectivityMetric {
    PhaseLockingValue,
    AmplitudeEnvelopeCorrelation,
    WeightedPhaseLagIndex,
    Coherence,
    GrangerCausality,
    TransferEntropy,
    MutualInformation,
}

// 边结构体（行 29-41）
pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,
    pub frequency_band: FrequencyBand,
}

// 图结构体（行 44-56）
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,
    pub window_duration_s: f64,
    pub atlas: Atlas,
}

// 图序列结构体（行 143-149）
pub struct BrainGraphSequence {
    pub graphs: Vec<BrainGraph>,
    pub window_step_s: f64,
}
```

### 核心算法实现

**图验证**（行 60-88）：
```rust
pub fn validate(&self) -> Result<()> {
    for (i, edge) in self.edges.iter().enumerate() {
        // 检查源节点边界
        if edge.source >= self.num_nodes { ... }
        // 检查目标节点边界
        if edge.target >= self.num_nodes { ... }
        // 检查自环
        if edge.source == edge.target { ... }
        // 检查权重有限性
        if !edge.weight.is_finite() { ... }
    }
    Ok(())
}
```

**邻接矩阵构建**（行 91-102）：
```rust
pub fn adjacency_matrix(&self) -> Vec<Vec<f64>> {
    let n = self.num_nodes;
    let mut mat = vec![vec![0.0; n]; n];
    for edge in &self.edges {
        if edge.source < n && edge.target < n {
            mat[edge.source][edge.target] = edge.weight;
            mat[edge.target][edge.source] = edge.weight;  // 对称
        }
    }
    mat
}
```
时间复杂度 O(E)，空间复杂度 O(V²)。注意：重复边时后者覆盖前者。

**边权重查询**（行 105-113）：
```rust
pub fn edge_weight(&self, source: usize, target: usize) -> Option<f64> {
    self.edges.iter()
        .find(|e| (e.source == source && e.target == target)
               || (e.source == target && e.target == source))
        .map(|e| e.weight)
}
```
时间复杂度 O(E)，无索引优化。

**节点度数**（行 116-122）：
```rust
pub fn node_degree(&self, node: usize) -> f64 {
    self.edges.iter()
        .filter(|e| e.source == node || e.target == node)
        .map(|e| e.weight)
        .sum()
}
```
返回加权度数（非边数）。

**图密度**（行 125-134）：
```rust
pub fn density(&self) -> f64 {
    if self.num_nodes < 2 { return 0.0; }
    let max_edges = self.num_nodes * (self.num_nodes - 1) / 2;
    self.edges.len() as f64 / max_edges as f64
}
```
实际边数与可能边数之比。

## 关键代码路径与文件引用

| 功能 | 代码位置 | 说明 |
|------|----------|------|
| ConnectivityMetric | 行 10-26 | 连接性度量枚举 |
| BrainEdge | 行 29-41 | 边结构体 |
| BrainGraph | 行 44-140 | 图结构体及方法 |
| validate | 行 60-88 | 图完整性验证 |
| adjacency_matrix | 行 91-102 | 邻接矩阵构建 |
| BrainGraphSequence | 行 143-171 | 图序列结构体 |

**测试覆盖**（位于 `lib.rs` 行 260-413）：
- `brain_graph_adjacency_matrix`: 验证邻接矩阵对称性和权重正确性
- `brain_graph_edge_weight_lookup`: 验证边权重查询（双向）
- `brain_graph_node_degree`: 验证加权度数计算
- `brain_graph_density`: 验证密度计算（4节点3边=0.5密度）
- `graph_sequence_duration`: 验证序列持续时间计算

## 依赖与外部交互

### 内部依赖
- `brain::Atlas`（行 5）: 图使用的脑图谱
- `error::{Result, RuvNeuralError}`（行 6）: 错误处理
- `signal::FrequencyBand`（行 7）: 边的频带信息

### 外部依赖
- `serde`（行 3）: 序列化支持

### 被依赖情况
- `traits.rs`: `GraphConstructor` trait 构建 `BrainGraph`
- `traits.rs`: `TopologyAnalyzer` trait 分析 `BrainGraph`
- `traits.rs`: `EmbeddingGenerator` trait 从 `BrainGraph` 生成嵌入
- `lib.rs`: 重新导出所有公共类型

## 风险、边界与改进建议

### 潜在风险
1. **邻接矩阵内存开销**: O(V²) 空间复杂度，对于高分辨率图谱（如 Schaefer1000）可能占用大量内存
2. **边查询效率**: `edge_weight` 使用线性扫描，频繁查询时性能差
3. **重复边处理**: `adjacency_matrix` 中重复边后者覆盖前者，可能丢失信息
4. **无向图假设**: 所有方法假设图是无向的，不支持有向连接（如格兰杰因果的方向性）

### 边界情况
1. **空图**: `num_nodes > 0` 但 `edges` 为空时，密度为 0，但验证通过
2. **单边图**: `num_nodes = 2, edges.len() = 1` 时密度为 1.0（完全连接）
3. **非连通图**: `validate()` 不检查连通性，最小割计算可能失败
4. **负权重**: 代码未禁止负权重，但某些算法（如最小割）可能产生意外行为
5. **浮点精度**: 边权重比较使用精确相等，可能受浮点误差影响

### 改进建议

1. **添加边索引**: 
   ```rust
   pub struct BrainGraph {
       // ...
       edge_index: HashMap<(usize, usize), usize>,  // (min, max) -> edge index
   }
   ```

2. **支持稀疏矩阵格式**: 添加 `to_csr()` 方法转换为 CSR 格式，优化矩阵运算

3. **有向图支持**: 
   ```rust
   pub struct DirectedBrainGraph { ... }
   impl BrainGraph {
       pub fn to_directed(&self) -> DirectedBrainGraph { ... }
   }
   ```

4. **添加连通性检查**:
   ```rust
   pub fn is_connected(&self) -> bool {
       // BFS/DFS 检查
   }
   ```

5. **权重归一化方法**:
   ```rust
   pub fn normalize_weights(&mut self, method: NormalizationMethod) { ... }
   ```

6. **图运算**: 添加 `union`, `intersection`, `difference` 方法支持跨被试/跨条件比较

7. **阈值处理**: 添加 `threshold(&mut self, min_weight: f64)` 方法移除弱连接

8. **并行化**: 使用 `rayon` 并行化 `adjacency_matrix` 和 `validate`
