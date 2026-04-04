# ruv-neural-graph 模块研究文档

> 研究范围: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-graph/src`
> 研究日期: 2026-04-05
> 执行器: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-graph` 是 rUv Neural 神经信号处理流水线的**图构建与分析层**，负责将多通道神经时序数据（如 EEG、fNIRS）转换为脑连接图（Brain Connectivity Graph），并提供图论度量、谱分析和时序动态追踪功能。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **脑图谱定义** | 内置 Desikan-Killiany 68 区域脑图谱，支持 MNI 坐标系 |
| **图构建** | 从连接矩阵或原始时序数据构建带权无向图 |
| **图论度量** | 全局/局部效率、聚类系数、介数中心性、模块度、小世界指数 |
| **谱分析** | 图拉普拉斯矩阵、Fiedler 值（代数连通性）、谱间隙 |
| **时序动态** | 滑动窗口图序列构建、拓扑变化检测、状态转换追踪 |
| **生态桥接** | 与 petgraph 库互操作，复用其算法生态 |

### 1.3 使用场景

1. **神经科学研究**: 分析静息态或任务态下的脑网络拓扑特征
2. **认知状态解码**: 通过图特征变化检测注意力、疲劳、睡眠阶段转换
3. **临床监测**: 追踪癫痫发作前后的网络重构动态
4. **脑机接口**: 为下游嵌入和分类提供拓扑特征向量

---

## 2. 功能点目的

### 2.1 模块结构

```
src/
├── lib.rs              # 模块入口，公共导出
├── atlas.rs            # 脑图谱定义（Desikan-Killiany 68）
├── constructor.rs      # 图构建器（BrainGraphConstructor）
├── metrics.rs          # 图论度量计算
├── spectral.rs         # 谱图理论（拉普拉斯、Fiedler值）
├── dynamics.rs         # 时序动态追踪（TopologyTracker）
└── petgraph_bridge.rs  # petgraph 库桥接
```

### 2.2 各功能点详细说明

#### 2.2.1 atlas.rs - 脑图谱定义

**目的**: 提供标准化的脑区划分方案，确保不同实验数据的可比性。

**核心功能**:
- `AtlasType` 枚举: 支持多种脑图谱（当前仅 Desikan-Killiany）
- `load_atlas()`: 工厂函数加载指定图谱
- 内置 34 个脑区 × 2 半球 = 68 区域
- 每个区域包含: ID、名称、半球、脑叶、MNI 质心坐标

**脑叶分类**:
- Frontal（额叶）: 11 区域
- Parietal（顶叶）: 6 区域  
- Temporal（颞叶）: 9 区域
- Occipital（枕叶）: 4 区域
- Limbic（边缘系统）: 4 区域（扣带回 + 脑岛）

#### 2.2.2 constructor.rs - 图构建器

**目的**: 将神经信号转换为可分析的图结构。

**核心结构**: `BrainGraphConstructor`

**配置参数**:
| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `parcellation` | `Parcellation` | - | 脑图谱分区 |
| `metric` | `ConnectivityMetric` | - | 连接度量类型 |
| `band` | `FrequencyBand` | - | 目标频带 |
| `threshold` | `f64` | 0.0 | 边权重阈值（低于此值的边被过滤）|
| `window_duration_s` | `f64` | 1.0 | 滑动窗口时长（秒）|
| `window_step_s` | `f64` | 0.5 | 滑动窗口步长（秒）|

**构建流程**:
1. `construct_from_matrix()`: 从预计算连接矩阵构建（使用上三角矩阵，对称处理）
2. `construct_sequence()`: 从原始时序数据构建滑动窗口图序列
3. 内部使用 Pearson 相关系数计算连接强度

**Pearson 相关计算**:
```rust
// 预计算均值和标准差
// cov(i,j) = E[(X_i - μ_i)(X_j - μ_j)]
// r = cov(i,j) / (σ_i * σ_j)
```

#### 2.2.3 metrics.rs - 图论度量

**目的**: 量化脑网络的拓扑特征。

**度量指标**:

| 指标 | 公式/算法 | 用途 |
|------|-----------|------|
| `global_efficiency` | $E_{global} = \frac{1}{N(N-1)} \sum_{i \neq j} \frac{1}{d(i,j)}$ | 全局信息传输效率 |
| `local_efficiency` | 邻居子图的平均效率 | 局部容错能力 |
| `clustering_coefficient` | $C = \frac{3 \times \text{triangles}}{\text{connected triples}}$ | 网络聚类程度 |
| `betweenness_centrality` | Brandes 算法 | 节点桥梁作用 |
| `graph_density` | $\frac{2E}{N(N-1)}$ | 网络稀疏/稠密程度 |
| `small_world_index` | $\sigma = (C/C_{rand}) / (L/L_{rand})$ | 小世界特性 |
| `modularity` | Newman Q 值 | 社区结构强度 |

**算法实现细节**:
- 最短路径: Floyd-Warshall 算法（$O(N^3)$，适合 $N \leq 68$）
- 边权转距离: $d = 1/w$（权重越大距离越近）
- 加权三角形: 三边权重的几何平均 $\sqrt[3]{w_{ij}w_{ik}w_{jk}}$

#### 2.2.4 spectral.rs - 谱图分析

**目的**: 通过谱方法分析图的代数连通性。

**核心功能**:

1. **图拉普拉斯矩阵**:
   - 组合拉普拉斯: $L = D - A$（度矩阵 - 邻接矩阵）
   - 归一化拉普拉斯: $L_{norm} = D^{-1/2} L D^{-1/2}$

2. **Fiedler 值计算**:
   - 第二小特征值 $\lambda_2$（代数连通性）
   - 使用 **Rayleigh 商迭代** + **投影幂迭代**
   - 关键步骤:
     - 构造 $M = \alpha I - L$（移位矩阵）
     - 投影去除全1向量（对应 $\lambda_1 = 0$）
     - 迭代至收敛（最大1000次，容差 $10^{-10}$）

3. **谱间隙**: $\lambda_2 - \lambda_1 = \lambda_2$（因 $\lambda_1 = 0$）

**数学意义**:
- $\lambda_2 > 0$: 图连通
- $\lambda_2 = 0$: 图不连通（存在多个连通分量）
- $\lambda_2$ 越大: 图越"紧密"，鲁棒性越强

#### 2.2.5 dynamics.rs - 时序动态追踪

**目的**: 追踪脑网络拓扑随时间的演化。

**核心结构**: `TopologyTracker`

**快照数据结构** (`TopologySnapshot`):
```rust
pub struct TopologySnapshot {
    pub timestamp: f64,           // 时间戳
    pub global_efficiency: f64,   // 全局效率
    pub clustering: f64,          // 聚类系数
    pub fiedler: f64,             // Fiedler值
    pub density: f64,             // 图密度
    pub total_weight: f64,        // 总边权（最小割代理）
}
```

**分析方法**:
- `detect_transitions(threshold)`: 基于全局效率变化检测状态转换
- `rate_of_change()`: 计算效率变化率 $dE/dt$
- 多时间序列导出: mincut、fiedler、efficiency、clustering

**状态转换检测算法**:
```rust
if |E[t] - E[t-1]| > threshold {
    标记 t 为转换点
}
```

#### 2.2.6 petgraph_bridge.rs - 生态桥接

**目的**: 与 Rust 图算法生态（petgraph）互操作。

**转换函数**:
- `to_petgraph()`: `BrainGraph` → `UnGraph<usize, f64>`
- `from_petgraph()`: `UnGraph` → `BrainGraph`（需手动提供 atlas 和 timestamp）
- `node_index()`: 获取 petgraph 的 `NodeIndex`

**使用场景**:
- 使用 petgraph 的连通分量、最短路径、社区检测算法
- 导出到支持 petgraph 的可视化工具

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 BrainGraph（核心图结构）

```rust
pub struct BrainGraph {
    pub num_nodes: usize,           // 节点数（脑区数）
    pub edges: Vec<BrainEdge>,      // 边列表（稀疏存储）
    pub timestamp: f64,             // 时间戳（Unix时间）
    pub window_duration_s: f64,     // 窗口时长
    pub atlas: Atlas,               // 使用的脑图谱
}

pub struct BrainEdge {
    pub source: usize,              // 源节点索引
    pub target: usize,              // 目标节点索引
    pub weight: f64,                // 连接权重
    pub metric: ConnectivityMetric, // 连接度量类型
    pub frequency_band: FrequencyBand, // 频带
}
```

**设计决策**:
- 使用边列表而非邻接矩阵: 脑网络通常稀疏（$E \ll N^2$）
- 对称图存储: 仅存储 $i < j$ 的边，遍历时对称处理
- 元数据完整: 保留度量类型和频带信息，支持多频带融合

#### 3.1.2 邻接矩阵转换

```rust
pub fn adjacency_matrix(&self) -> Vec<Vec<f64>> {
    let mut mat = vec![vec![0.0; n]; n];
    for edge in &self.edges {
        mat[edge.source][edge.target] = edge.weight;
        mat[edge.target][edge.source] = edge.weight; // 对称填充
    }
    mat
}
```

**复杂度**: $O(N^2)$ 空间，$O(E)$ 时间

### 3.2 关键算法流程

#### 3.2.1 滑动窗口图序列构建

```
输入: MultiChannelTimeSeries (n_channels × n_samples)
输出: BrainGraphSequence

1. 计算窗口样本数: window_samples = window_duration_s × sample_rate
2. 计算步长样本数: step_samples = window_step_s × sample_rate
3. 对于每个窗口起始位置 offset:
   a. 提取窗口数据: windowed = data[:, offset:offset+window_samples]
   b. 计算 Pearson 相关矩阵: connectivity = corrcoef(windowed)
   c. 构建图: graph = construct_from_matrix(connectivity, timestamp)
   d. 加入序列
4. 返回 BrainGraphSequence
```

#### 3.2.2 Brandes 介数中心性算法

```
对于每个源节点 s:
    1. Dijkstra 计算最短路径:
       - dist[v]: s 到 v 的最短距离
       - sigma[v]: 最短路径数量
       - pred[v]: 前驱节点列表
    
    2. 依赖累积（反向传播）:
       按距离降序遍历节点 w:
           对于 pred[w] 中的每个 v:
               delta[v] += (sigma[v]/sigma[w]) × (1 + delta[w])
           如果 w ≠ s:
               centrality[w] += delta[w]

归一化: 乘以 2/((N-1)(N-2))
```

**复杂度**: $O(N \cdot (N^2)) = O(N^3)$（使用简单 Dijkstra，适合 $N \leq 68$）

#### 3.2.3 Fiedler 值计算（投影幂迭代）

```
输入: 拉普拉斯矩阵 L (n×n)
输出: Fiedler 值 λ₂

1. 估计移位参数: α = 1.1 × max(Gershgorin 圆半径)
2. 构造移位矩阵: M = αI - L
3. 初始化随机向量 v，投影去除全1分量
4. 归一化 v
5. 迭代（最多1000次）:
   a. w = M × v
   b. 投影去除全1分量
   c. 计算 Rayleigh 商: λ_M = v^T × w
   d. 归一化 w
   e. 如果 ||v - w|| < 1e-10: 收敛，跳出
   f. v = w
6. Fiedler 值 = α - λ_M
```

**收敛性**: 拉普拉斯矩阵半正定，幂迭代保证收敛到最大特征值

### 3.3 协议与接口

#### 3.3.1 GraphConstructor Trait 实现

```rust
impl GraphConstructor for BrainGraphConstructor {
    fn construct(&self, signals: &MultiChannelTimeSeries) -> Result<BrainGraph> {
        // 1. 验证通道数匹配脑图谱
        // 2. 计算 Pearson 相关矩阵
        // 3. 构建图
    }
}
```

**错误处理**:
- `DimensionMismatch`: 通道数与脑图谱区域数不匹配
- 通过 `RuvNeuralError` 统一错误类型

#### 3.3.2 模块公共 API

```rust
// lib.rs 导出
pub use atlas::{load_atlas, AtlasType};
pub use constructor::BrainGraphConstructor;
pub use dynamics::TopologyTracker;
pub use metrics::{
    betweenness_centrality, clustering_coefficient, degree_distribution,
    global_efficiency, graph_density, local_efficiency, modularity,
    node_degree, small_world_index,
};
pub use petgraph_bridge::{from_petgraph, to_petgraph};
pub use spectral::{fiedler_value, graph_laplacian, normalized_laplacian, spectral_gap};
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 行数 | 主要功能 | 测试覆盖 |
|------|------|----------|----------|
| `lib.rs` | 31 | 模块导出 | - |
| `atlas.rs` | 299 | 脑图谱定义 | 5 个测试 |
| `constructor.rs` | 300 | 图构建 | 4 个测试 |
| `metrics.rs` | 517 | 图论度量 | 7 个测试 |
| `spectral.rs` | 317 | 谱分析 | 6 个测试 |
| `dynamics.rs` | 262 | 动态追踪 | 4 个测试 |
| `petgraph_bridge.rs` | 161 | 生态桥接 | 4 个测试 |

**总计**: ~1887 行代码，30 个单元测试

### 4.2 关键代码路径

#### 4.2.1 图构建流程

```
constructor.rs:31-40   BrainGraphConstructor::new() 构建器初始化
constructor.rs:64-94   construct_from_matrix() 矩阵转图
constructor.rs:101-144 construct_sequence() 时序转图序列
constructor.rs:165-210 compute_correlation_matrix() Pearson相关
```

#### 4.2.2 全局效率计算

```
metrics.rs:15-33   global_efficiency() 公共接口
metrics.rs:315-343 all_pairs_shortest_paths() Floyd-Warshall实现
```

#### 4.2.3 Fiedler 值计算

```
spectral.rs:69-96   fiedler_value() 公共接口
spectral.rs:110-201 compute_fiedler_rayleigh() 核心迭代算法
spectral.rs:204-224 辅助函数（投影、归一化）
```

#### 4.2.4 状态转换检测

```
dynamics.rs:30-153  TopologyTracker 结构及方法
dynamics.rs:111-127 detect_transitions() 转换点检测
dynamics.rs:129-146 rate_of_change() 变化率计算
```

### 4.3 测试覆盖分析

**atlas.rs 测试**:
- `dk68_has_exactly_68_regions`: 验证区域数量
- `dk68_has_34_per_hemisphere`: 验证半球对称
- `dk68_right_hemisphere_mirrors_x`: 验证 MNI 坐标镜像
- `dk68_region_names_prefixed`: 验证命名规范
- `dk68_unique_ids`: 验证 ID 唯一性

**constructor.rs 测试**:
- `identity_matrix_fully_disconnected`: 单位矩阵无边
- `ones_matrix_fully_connected`: 全1矩阵全连接
- `threshold_filters_weak_edges`: 阈值过滤验证
- `construct_sequence_produces_graphs`: 滑动窗口序列

**metrics.rs 测试**:
- 完全图/路径图/空图的效率、密度、聚类系数
- 介数中心性路径验证
- 模块度社区检测验证

**spectral.rs 测试**:
- 拉普拉斯行和为零验证
- 对角线为度数验证
- 连通/不连通图 Fiedler 值验证

---

## 5. 依赖与外部交互

### 5.1 依赖关系图

```
ruv-neural-graph
├── ruv-neural-core (workspace)
│   ├── brain.rs: Atlas, BrainRegion, Hemisphere, Lobe, Parcellation
│   ├── graph.rs: BrainGraph, BrainEdge, BrainGraphSequence, ConnectivityMetric
│   ├── signal.rs: FrequencyBand, MultiChannelTimeSeries
│   ├── error.rs: RuvNeuralError, Result
│   ├── traits.rs: GraphConstructor
│   └── topology.rs: TopologyMetrics
├── petgraph (外部 crate)
│   └── 图算法生态桥接
├── ndarray (workspace)
├── serde (workspace)
└── tracing (workspace)
```

### 5.2 被调用方（上游使用者）

当前代码库中 **无直接调用** `ruv-neural-graph` 的上游 crate。根据 CLI 信息输出，该 crate 是流水线的一部分:

```
Pipeline: simulate -> filter -> PLV graph -> mincut -> embed -> decode
```

预期上游使用者:
- `ruv-neural-cli`: 命令行工具调用图构建和分析
- `ruv-neural-viz`: 可视化工具使用图结构
- `ruv-neural-embed`: 嵌入生成器使用图特征

### 5.3 外部 crate 依赖

| crate | 用途 | 版本约束 |
|-------|------|----------|
| `petgraph` | 图算法生态桥接 | workspace |
| `ndarray` | 数值计算（预留） | workspace |
| `serde` | 序列化支持 | workspace |
| `serde_json` | JSON 序列化 | workspace |
| `tracing` | 日志追踪 | workspace |
| `num-traits` | 数值 trait | workspace |

### 5.4 核心类型依赖

**来自 ruv-neural-core**:

```rust
// brain.rs
Atlas, BrainRegion, Hemisphere, Lobe, Parcellation

// graph.rs  
BrainGraph, BrainEdge, BrainGraphSequence, ConnectivityMetric

// signal.rs
FrequencyBand, MultiChannelTimeSeries

// error.rs
Result, RuvNeuralError

// traits.rs
GraphConstructor
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法复杂度风险

| 算法 | 复杂度 | 当前 N | 风险 |
|------|--------|--------|------|
| Floyd-Warshall | $O(N^3)$ | 68 | 可接受（~314k 操作）|
| Brandes 介数中心性 | $O(N^3)$ | 68 | 可接受 |
| 幂迭代 Fiedler | $O(kN^2)$ | 68 | 可接受（k≤1000）|

**风险**: 若未来支持高分辨率图谱（如 Schaefer 400），$N=400$ 时 $O(N^3)$ 将不可接受（6400万操作）。

#### 6.1.2 数值稳定性

**问题**: 
- `spectral.rs:189-206` 标准差为零时 Pearson 相关返回 0
- `metrics.rs:182` 边权转距离 $d = 1/w$ 在 $w \to 0$ 时发散
- `spectral.rs:42` 孤立节点度为零时归一化拉普拉斯对角线设为 0

**当前处理**: 边界检查存在，但可能掩盖数据质量问题。

#### 6.1.3 硬编码参数

```rust
// constructor.rs:37-38
window_duration_s: 1.0,  // 1秒窗口
window_step_s: 0.5,      // 50%重叠

// spectral.rs:142-143
max_iter: 1000,
tol: 1e-10,

// metrics.rs:211-214
norm: 2.0 / ((n - 1) * (n - 2)) as f64  // 无向图归一化
```

### 6.2 边界条件

#### 6.2.1 输入验证

**constructor.rs:151-156**:
```rust
if n_channels != expected {
    return Err(RuvNeuralError::DimensionMismatch { expected, got: n_channels });
}
```

**边界**: 通道数必须严格匹配脑图谱区域数。

#### 6.2.2 空图处理

**metrics.rs:17-19, 40-42**:
```rust
if n < 2 { return 0.0; }  // 全局效率
if n < 2 { return 0.0; }  // 局部效率
```

**spectral.rs:71-73**:
```rust
if n < 2 { return 0.0; }  // Fiedler值
```

#### 6.2.3 滑动窗口边界

**constructor.rs:111-116**:
```rust
if window_samples == 0 || step_samples == 0 || n_samples < window_samples {
    return BrainGraphSequence { graphs: Vec::new(), window_step_s: self.window_step_s };
}
```

### 6.3 改进建议

#### 6.3.1 性能优化

**优先级: 高**

1. **稀疏矩阵优化**:
   ```rust
   // 当前: Vec<Vec<f64>> 稠密矩阵
   // 建议: 使用 sprs crate 或自定义 CSR 格式
   ```

2. **增量 Fiedler 计算**:
   - 时序序列中相邻图相似，可利用前次结果热启动
   - 减少幂迭代次数

3. **并行化**:
   ```rust
   // 滑动窗口独立，可使用 rayon parallel iterator
   graphs.par_iter_mut().for_each(|g| compute_metrics(g));
   ```

#### 6.3.2 功能扩展

**优先级: 中**

1. **更多脑图谱支持**:
   ```rust
   pub enum AtlasType {
       DesikanKilliany,
       Destrieux148,    // TODO
       Schaefer100,     // TODO
       Schaefer200,     // TODO
       Schaefer400,     // TODO
   }
   ```

2. **更多连接度量**:
   - 当前仅支持 Pearson 相关
   - 应支持 PLV、WPLI、相干等（定义已在 `ConnectivityMetric` 中）

3. **图核方法**:
   - 添加 Weisfeiler-Lehman 图核
   - 支持图分类任务

#### 6.3.3 代码质量

**优先级: 中**

1. **配置化参数**:
   ```rust
   pub struct GraphConfig {
       pub max_iter: usize,
       pub tol: f64,
       pub normalization: NormalizationType,
   }
   ```

2. **错误信息增强**:
   - 当前错误仅返回类型，应添加上下文
   - 例如: "构建图时通道数不匹配: 期望 68, 实际 64"

3. **文档示例**:
   - 添加更多 doc example
   - 展示完整流水线用法

#### 6.3.4 测试覆盖

**优先级: 低**

1. **边界测试**:
   - 单节点图
   - 全零权重图
   - 极大/极小权重图

2. **性能基准**:
   ```rust
   #[bench]
   fn bench_global_efficiency(b: &mut Bencher) {
       let g = complete_graph(68);
       b.iter(|| global_efficiency(&g));
   }
   ```

3. **模糊测试**:
   - 使用 `quickcheck` 生成随机图验证不变量
   - 例如: 全局效率 ∈ [0, 1]

### 6.4 安全考量

1. **索引安全**: 所有数组访问使用边界检查（`edge.source < n`）
2. **浮点安全**: 检查 `is_finite()` 防止 NaN/Inf 传播
3. **内存安全**: 无 unsafe 代码，依赖 Rust 所有权系统

---

## 7. 总结

`ruv-neural-graph` 是一个功能完整的脑网络图分析模块，实现了从信号到图、从静态到动态的全链条处理。代码质量良好，测试覆盖充分，适合当前 68 区域脑图谱的研究需求。

**主要优势**:
- 算法实现正确，数学公式与代码一致
- 测试覆盖关键路径，边界处理完善
- 与 petgraph 生态桥接，扩展性强

**主要限制**:
- $O(N^3)$ 算法限制高分辨率图谱支持
- 硬编码参数缺乏灵活性
- 部分连接度量（如 PLV）尚未实现

**建议优先级**:
1. 实现 PLV 等连接度量（解锁完整功能）
2. 优化高分辨率图谱性能
3. 添加配置系统提升灵活性
