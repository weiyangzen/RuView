# graph_wasm.rs 深度研究文档

## 场景与职责

`graph_wasm.rs` 是 `ruv-neural-wasm` crate 的核心算法模块，专门提供 WASM 兼容的轻量级图算法实现。该模块的设计目标是在浏览器环境中直接执行脑网络拓扑分析，避免依赖重型线性代数库（如 LAPACK/BLAS）和图算法库（如 petgraph），以适应 `wasm32-unknown-unknown` 目标的限制。

**核心职责：**
1. 在 WASM 环境中执行脑网络最小割（mincut）计算
2. 计算拓扑指标（密度、效率、模块度、Fiedler 值等）
3. 通过幂迭代实现谱嵌入（spectral embedding）
4. 基于启发式规则从拓扑指标解码认知状态

**适用场景：**
- 浏览器端实时脑网络可视化
- 边缘设备上的轻量级神经数据分析
- 无需服务器计算的客户端隐私保护场景

---

## 功能点目的

### 1. `wasm_mincut` - WASM 最小割算法

**目的：** 在 WASM 环境中计算脑网络的全局最小割，识别功能模块边界。

**算法选择：**
- 使用 Stoer-Wagner 算法，时间复杂度 O(V³)
- 适用于小规模图（<500 节点），适合典型的脑网络分析（如 Desikan-Killiany 68 区图谱）
- 不依赖外部图算法库

**限制：**
- 节点数上限 500，超出返回错误
- 使用邻接矩阵表示，空间复杂度 O(V²)

### 2. `wasm_topology_metrics` - 拓扑指标计算

**目的：** 计算脑网络的多维度拓扑特征，用于认知状态分析。

**计算的指标：**
- `global_mincut`: 全局最小割值
- `modularity`: Newman-Girvan 模块度
- `global_efficiency`: 全局效率（基于最短路径）
- `local_efficiency`: 局部效率（平均聚类系数近似）
- `graph_entropy`: 图熵（边权重分布的香农熵）
- `fiedler_value`: Fiedler 值（代数连通性）
- `num_modules`: 检测到的模块数量

### 3. `wasm_embed` - 谱嵌入

**目的：** 将脑网络映射到低维向量空间，用于可视化和下游机器学习任务。

**技术特点：**
- 使用幂迭代（power iteration）计算归一化拉普拉斯矩阵的特征向量
- 避免 LAPACK/BLAS 依赖
- 通过收缩（deflation）技术依次计算多个特征向量

### 4. `wasm_decode` - 认知状态解码

**目的：** 基于拓扑指标模式识别认知状态，无需训练好的机器学习模型。

**分类规则（启发式）：**
- 高模块度 + 低效率 → 休息/睡眠状态
- 低模块度 + 高效率 → 专注/创造性思维
- 高熵 → 记忆编码/检索
- 中等模块度 → 运动规划/语言处理

---

## 具体技术实现

### 3.1 Stoer-Wagner 最小割算法实现

```rust
// 核心数据结构
let mut adj = graph.adjacency_matrix();  // 邻接矩阵
let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();  // 合并追踪
let mut active: Vec<bool> = vec![true; n];  // 活跃节点标记
```

**算法流程：**
1. **初始化**：每个节点作为独立的超节点
2. **n-1 轮迭代**（每次合并两个节点）：
   - **最大邻接排序**：使用贪心策略选择连接最紧密的节点
   - **记录割值**：最后加入的节点 t 的 key 值即为该轮的割值
   - **合并节点**：将 t 合并到 s 中，更新邻接矩阵
3. **返回最优割**：所有轮次中的最小割值及其分区

**关键代码路径：**
```rust
// 最大邻接排序（Maximum Adjacency Ordering）
for _ in 0..active_nodes.len() {
    let next = active_nodes
        .iter()
        .filter(|&&v| !in_set[v])
        .max_by(|&&a, &&b| w[a].partial_cmp(&w[b]).unwrap_or(std::cmp::Ordering::Equal))
        .copied()
        .unwrap();
    
    in_set[next] = true;
    order.push(next);
    
    // 更新邻居的 key 值
    for &v in &active_nodes {
        if !in_set[v] {
            w[v] += adj[next][v];
        }
    }
}
```

### 3.2 全局效率计算（Floyd-Warshall）

```rust
fn compute_global_efficiency(adj: &[Vec<f64>], n: usize) -> f64
```

**实现细节：**
- 使用 Floyd-Warshall 算法计算所有节点对的最短路径
- 边权重取倒数作为距离（权重越大 = 距离越短）
- 全局效率 = 所有可达节点对的 (1/d_ij) 平均值

**复杂度：** O(V³)，适用于小图

### 3.3 Fiedler 值近似（幂迭代）

```rust
fn approximate_fiedler(adj: &[Vec<f64>], n: usize) -> f64
```

**数学原理：**
1. 构建拉普拉斯矩阵：L = D - A
2. 使用逆幂迭代找到第二小特征值
3. 通过与平凡特征向量（常数向量）正交化确保收敛到非平凡特征向量
4. 使用 Rayleigh 商计算特征值：λ = v^T L v / v^T v

**迭代参数：**
- 最大迭代次数：50
- 收敛阈值：1e-12（范数阈值）

### 3.4 谱嵌入实现

```rust
pub fn wasm_embed(graph: &BrainGraph, dimension: usize) -> Result<NeuralEmbedding, WasmGraphError>
```

**步骤：**
1. **构建归一化拉普拉斯矩阵：**
   ```
   L = D^(-1/2) * (D - A) * D^(-1/2)
   ```
2. **问题转换：** 寻找 (I - L) 的最大特征向量（等价于 L 的最小特征向量）
3. **幂迭代 + 收缩：** 依次计算 `dimension + 1` 个特征向量，跳过第一个平凡向量
4. **输出格式：** 展平为 `n * dimension` 长度的向量

**初始化策略：**
```rust
// 使用黄金比例分数生成伪随机初始向量
v[i] = ((i as f64 + 1.0) * 0.618033988749895).fract() - 0.5;
```

### 3.5 模块度估计

```rust
fn estimate_modularity(graph: &BrainGraph, partition_a: &[usize], partition_b: &[usize]) -> f64
```

**Newman-Girvan 模块度公式：**
```
Q = (1/2m) * Σ_ij [A_ij - (k_i * k_j)/(2m)] * δ(c_i, c_j)
```

其中：
- m = 总边权重
- A_ij = 节点 i,j 之间的边权重
- k_i = 节点 i 的度
- δ(c_i, c_j) = 1 如果 i,j 在同一社区，否则为 0

---

## 关键代码路径与文件引用

### 内部依赖关系

```
graph_wasm.rs
├── ruv_neural_core::graph::BrainGraph        [依赖: graph.rs]
├── ruv_neural_core::topology::
│   ├── MincutResult                          [依赖: topology.rs]
│   ├── TopologyMetrics                       [依赖: topology.rs]
│   └── CognitiveState                        [依赖: topology.rs]
└── ruv_neural_core::embedding::
    ├── NeuralEmbedding                       [依赖: embedding.rs]
    └── EmbeddingMetadata                     [依赖: embedding.rs]
```

### 核心类型定义位置

| 类型 | 定义文件 | 用途 |
|------|----------|------|
| `BrainGraph` | `ruv-neural-core/src/graph.rs` | 脑网络图结构 |
| `BrainEdge` | `ruv-neural-core/src/graph.rs` | 边结构 |
| `ConnectivityMetric` | `ruv-neural-core/src/graph.rs` | 连接度量类型 |
| `MincutResult` | `ruv-neural-core/src/topology.rs` | 最小割结果 |
| `TopologyMetrics` | `ruv-neural-core/src/topology.rs` | 拓扑指标 |
| `CognitiveState` | `ruv-neural-core/src/topology.rs` | 认知状态枚举 |
| `SleepStage` | `ruv-neural-core/src/topology.rs` | 睡眠阶段 |
| `NeuralEmbedding` | `ruv-neural-core/src/embedding.rs` | 神经嵌入 |
| `EmbeddingMetadata` | `ruv-neural-core/src/embedding.rs` | 嵌入元数据 |
| `Atlas` | `ruv-neural-core/src/brain.rs` | 脑图谱类型 |

### 算法实现位置

| 函数 | 行号 | 算法 |
|------|------|------|
| `wasm_mincut` | 28-139 | Stoer-Wagner |
| `wasm_topology_metrics` | 145-210 | 多指标综合 |
| `wasm_embed` | 217-340 | 谱嵌入（幂迭代）|
| `wasm_decode` | 346-399 | 启发式分类 |
| `compute_global_efficiency` | 404-449 | Floyd-Warshall |
| `approximate_fiedler` | 453-523 | 幂迭代 |
| `estimate_modularity` | 526-562 | Newman-Girvan |
| `compute_local_efficiency` | 565-606 | 加权聚类系数 |

---

## 依赖与外部交互

### 外部 crate 依赖

| crate | 用途 |
|-------|------|
| `ruv-neural-core` | 核心类型定义（BrainGraph、TopologyMetrics 等）|

### 标准库使用

| 模块 | 用途 |
|------|------|
| `std::collections::HashSet` | 分区成员检测、割边去重 |
| `std::fmt` | 错误类型格式化 |

### 与 JavaScript 的交互（通过 lib.rs）

`graph_wasm.rs` 中的函数被 `lib.rs` 包装为 `wasm_bindgen` 导出函数：

```rust
// lib.rs 中的包装
#[wasm_bindgen]
pub fn compute_mincut(json_graph: &str) -> Result<JsValue, JsError> {
    let graph: BrainGraph = serde_json::from_str(json_graph)?;
    let result = wasm_mincut(&graph)?;
    serde_wasm_bindgen::to_value(&result)
}
```

---

## 风险、边界与改进建议

### 已知风险

1. **数值稳定性风险**
   - 幂迭代可能不收敛或收敛到错误特征向量
   - 浮点数比较使用 `partial_cmp`，在 NaN 情况下行为未定义
   - **缓解：** 测试覆盖多种图结构；使用正交化确保特征向量独立性

2. **性能瓶颈**
   - Floyd-Warshall 和 Stoer-Wagner 都是 O(V³) 复杂度
   - 500 节点上限是硬性限制，无法处理高密度大图
   - **影响：** Schaefer400 图谱（400 节点）接近上限，无法处理全脑高分辨率数据

3. **算法近似误差**
   - Fiedler 值使用幂迭代近似，与精确值存在偏差
   - 谱嵌入仅使用幂迭代，未使用更稳定的 Lanczos 算法
   - **影响：** 下游认知状态解码可能受误差影响

### 边界条件

| 边界 | 行为 |
|------|------|
| 空图（n=0） | 返回错误 "Graph has no nodes" |
| 单节点图（n=1） | 返回 cut_value=0, partition_a=[0] |
| 图过大（n>500） | 返回错误 "Graph too large for WASM mincut" |
| 嵌入维度 ≥ 节点数 | 返回错误 "Embedding dimension must be < num_nodes" |
| 零权重图 | 模块度 = 0，效率 = 0，熵 = 0 |

### 改进建议

1. **算法优化**
   - 实现 Lanczos 算法替代幂迭代，提高特征值计算精度和收敛速度
   - 使用稀疏矩阵表示，减少内存占用
   - 考虑实现多级图划分算法（如 METIS）处理更大图

2. **功能扩展**
   - 支持动态图分析（时序网络）
   - 添加更多认知状态分类器（基于机器学习的解码器）
   - 支持多尺度模块度优化

3. **代码质量**
   - 添加更多边界条件测试（如全连通图、不连通图）
   - 实现算法收敛诊断和早期终止
   - 添加数值精度配置选项

4. **WASM 特定优化**
   - 使用 Web Workers 进行后台计算，避免阻塞主线程
   - 实现增量更新算法，支持实时流数据
   - 考虑使用 SIMD 指令加速矩阵运算（待 WASM SIMD 稳定）

### 测试覆盖分析

现有测试（608-738 行）覆盖：
- ✅ 基本 mincut 功能
- ✅ 单节点图处理
- ✅ 拓扑指标计算
- ✅ 谱嵌入维度
- ✅ 认知状态解码（睡眠、休息）
- ✅ 空图错误处理

**缺失测试：**
- 500 节点边界测试
- 非连通图处理
- 幂迭代收敛失败场景
- 大规模图性能基准
