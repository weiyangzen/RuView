# ruv-neural-graph Cargo.toml 研究文档

> **研究目标**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-graph/Cargo.toml`  
> **执行器**: kimi (k2p5)  
> **研究范围**: 代码、配置、测试及实现上下文（不包含 README/markdown 文档）

---

## 1. 场景与职责

### 1.1 定位

`ruv-neural-graph` 是 ruv-neural 工作空间的**第四层 crate**，位于数据处理流水线的核心位置：

```
sensor -> signal -> [graph] -> mincut -> embed -> decode
   |        |         ^         |         |         |
   |        |         |         |         |         |
   v        v         v         v         v         v
core   <-  core  <-  core   <- core  <- core  <- core
```

### 1.2 核心职责

该 crate 负责**脑连接图的构建与分析**，具体包括：

| 模块 | 职责 |
|------|------|
| `atlas` | 脑图谱定义（Desikan-Killiany 68 区域） |
| `constructor` | 从连接矩阵和时间序列构建脑图 |
| `metrics` | 图论指标计算（效率、聚类系数、中心性等） |
| `spectral` | 谱图属性（拉普拉斯矩阵、Fiedler 值） |
| `dynamics` | 时序图动态追踪与状态转换检测 |
| `petgraph_bridge` | 与 petgraph 库的互操作桥接 |

### 1.3 调用关系

**上游调用方**（依赖本 crate）：
- `ruv-neural-cli` - CLI 工具，使用全功能
- `ruv-neural-viz` - 可视化，依赖 graph 和 mincut
- `ruv-neural-embed` - 嵌入生成，消费 BrainGraph 类型

**下游被调用方**（本 crate 依赖）：
- `ruv-neural-core` - 核心类型定义（BrainGraph, BrainEdge, Atlas 等）
- `ruv-neural-signal` - 信号处理，提供 MultiChannelTimeSeries 和连接性计算

---

## 2. 功能点目的

### 2.1 脑图谱管理 (`atlas.rs`)

**目的**: 提供标准化的脑区划分（parcellation）系统。

**关键功能**:
- 支持 Desikan-Killiany 68 区域图谱（34 区域 × 2 半球）
- 自动镜像生成右半球 MNI 坐标（x 坐标取反）
- 按脑叶（额叶、顶叶、颞叶、枕叶、边缘系统）分类

**数据结构**:
```rust
pub enum AtlasType {
    DesikanKilliany,  // 68 区域
}

struct RegionDef {
    name: &'static str,
    lobe: Lobe,
    mni_left: [f64; 3],  // 左半球 MNI 中心坐标
}
```

### 2.2 图构建器 (`constructor.rs`)

**目的**: 从神经时间序列或预计算连接矩阵构建脑连接图。

**关键功能**:
- `BrainGraphConstructor` 结构体，支持 builder 模式配置
- 从连接矩阵构建（`construct_from_matrix`）
- 从时间序列滑动窗口构建（`construct_sequence`）
- 基于皮尔逊相关系数的连接性计算
- 边权重阈值过滤

**配置参数**:
| 参数 | 默认值 | 说明 |
|------|--------|------|
| `threshold` | 0.0 | 边权重阈值，低于此值的边被丢弃 |
| `window_duration_s` | 1.0 | 滑动窗口持续时间（秒） |
| `window_step_s` | 0.5 | 滑动窗口步长（秒） |
| `metric` | - | 连接性指标类型（PLV, Coherence 等） |
| `band` | - | 频率带（Delta, Theta, Alpha 等） |

### 2.3 图论指标 (`metrics.rs`)

**目的**: 计算网络神经科学标准指标。

**实现的指标**:

| 指标 | 算法复杂度 | 说明 |
|------|-----------|------|
| `global_efficiency` | O(n³) | 全局效率（Floyd-Warshall 最短路径） |
| `local_efficiency` | O(n³) | 局部效率（邻居子图效率） |
| `clustering_coefficient` | O(n³) | 加权聚类系数（几何平均） |
| `betweenness_centrality` | O(n³) | 介数中心性（Brandes 算法） |
| `graph_density` | O(1) | 图密度（边数/最大可能边数） |
| `small_world_index` | O(n³) | 小世界指数（σ = (C/C_rand)/(L/L_rand)） |
| `modularity` | O(n²) | Newman 模块度 Q |

### 2.4 谱分析 (`spectral.rs`)

**目的**: 计算图的谱属性，用于分析图的连通性和聚类结构。

**关键功能**:
- `graph_laplacian` - 组合拉普拉斯矩阵 L = D - A
- `normalized_laplacian` - 归一化拉普拉斯矩阵 L_norm = D^{-1/2} L D^{-1/2}
- `fiedler_value` - Fiedler 值（第二小特征值，代数连通性）
- `spectral_gap` - 谱间隙（等于 Fiedler 值）

**算法**: 投影幂迭代（Projected Power Iteration）
- 使用 Gershgorin 圆盘估计最大特征值
- 投影到与全1向量正交的子空间
- 收敛容差：1e-10，最大迭代：1000 次

### 2.5 动态追踪 (`dynamics.rs`)

**目的**: 追踪时序脑图的拓扑变化，检测状态转换。

**关键功能**:
- `TopologyTracker` - 累积图历史并计算指标时间序列
- `TopologySnapshot` - 时间戳快照（全局效率、聚类系数、Fiedler 值、密度、总权重）
- `detect_transitions` - 基于全局效率变化检测状态转换
- `rate_of_change` - 计算全局效率变化率

### 2.6 Petgraph 桥接 (`petgraph_bridge.rs`)

**目的**: 与 petgraph 生态系统互操作，复用其算法库。

**关键功能**:
- `to_petgraph` - BrainGraph → petgraph::UnGraph
- `from_petgraph` - petgraph::UnGraph → BrainGraph
- `node_index` - 区域索引到 NodeIndex 的映射

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 BrainGraph（来自 ruv-neural-core）

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/graph.rs
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,           // Unix 时间戳
    pub window_duration_s: f64,   // 窗口持续时间
    pub atlas: Atlas,
}

pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,
    pub frequency_band: FrequencyBand,
}
```

#### 3.1.2 BrainGraphConstructor

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-graph/src/constructor.rs
pub struct BrainGraphConstructor {
    parcellation: Parcellation,
    metric: ConnectivityMetric,
    band: FrequencyBand,
    threshold: f64,           // 边权重阈值
    window_duration_s: f64,   // 滑动窗口时长
    window_step_s: f64,       // 滑动窗口步长
}
```

#### 3.1.3 TopologySnapshot

```rust
// rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-graph/src/dynamics.rs
pub struct TopologySnapshot {
    pub timestamp: f64,
    pub global_efficiency: f64,
    pub clustering: f64,
    pub fiedler: f64,
    pub density: f64,
    pub total_weight: f64,
}
```

### 3.2 关键算法流程

#### 3.2.1 皮尔逊相关系数矩阵计算

```rust
// constructor.rs: compute_correlation_matrix
fn compute_correlation_matrix(channels: &[&[f64]]) -> Vec<Vec<f64>> {
    // 1. 预计算均值和标准差
    // 2. 对每对通道计算协方差
    // 3. 归一化得到相关系数 r = cov / (std_i * std_j)
}
```

**复杂度**: O(n² × m)，其中 n 是通道数，m 是样本数

#### 3.2.2 Floyd-Warshall 全源最短路径

```rust
// metrics.rs: all_pairs_shortest_paths
fn all_pairs_shortest_paths(graph: &BrainGraph) -> Vec<Vec<f64>> {
    // 边权重转换为距离: distance = 1.0 / weight
    // 标准 Floyd-Warshall 三重循环
}
```

**复杂度**: O(n³)

#### 3.2.3 Brandes 介数中心性算法

```rust
// metrics.rs: betweenness_centrality
pub fn betweenness_centrality(graph: &BrainGraph) -> Vec<f64> {
    // 对每个源节点 s:
    //   1. Dijkstra 单源最短路径
    //   2. 累积依赖值 delta
    //   3. 反向传播更新中心性
    // 最后归一化（无向图乘以 2/((n-1)(n-2))）
}
```

**复杂度**: O(n³)

#### 3.2.4 Fiedler 值计算（投影幂迭代）

```rust
// spectral.rs: compute_fiedler_rayleigh
fn compute_fiedler_rayleigh(laplacian: &[Vec<f64>], n: usize) -> f64 {
    // 1. Gershgorin 估计最大特征值 alpha
    // 2. 构造 M = alpha*I - L
    // 3. 初始化随机向量 v，投影到与全1向量正交的子空间
    // 4. 幂迭代: w = M * v
    // 5. 计算 Rayleigh 商作为特征值估计
    // 6. Fiedler 值 = alpha - eigenvalue_of_M
}
```

### 3.3 协议与接口

#### 3.3.1 GraphConstructor Trait 实现

```rust
// constructor.rs
impl GraphConstructor for BrainGraphConstructor {
    fn construct(&self, signals: &MultiChannelTimeSeries) -> Result<BrainGraph> {
        // 1. 验证通道数与图谱区域数匹配
        // 2. 计算皮尔逊相关矩阵
        // 3. 构建 BrainGraph
    }
}
```

Trait 定义位于 `ruv-neural-core/src/traits.rs`。

#### 3.3.2 Builder 模式 API

```rust
let ctor = BrainGraphConstructor::new(
    AtlasType::DesikanKilliany,
    ConnectivityMetric::PhaseLockingValue,
    FrequencyBand::Alpha,
)
.with_threshold(0.5)
.with_window_duration(1.0)
.with_window_step(0.5);
```

---

## 4. 关键代码路径与文件引用

### 4.1 源文件清单

| 文件 | 行数 | 功能 |
|------|------|------|
| `src/lib.rs` | 31 | 模块导出和公共 API |
| `src/atlas.rs` | 299 | 脑图谱定义（DK68） |
| `src/constructor.rs` | 300 | 图构建器实现 |
| `src/metrics.rs` | 517 | 图论指标计算 |
| `src/spectral.rs` | 317 | 谱图分析 |
| `src/dynamics.rs` | 262 | 时序动态追踪 |
| `src/petgraph_bridge.rs` | 161 | petgraph 互操作 |

### 4.2 测试覆盖

每个模块都包含 `#[cfg(test)]` 内联测试：

| 模块 | 测试数量 | 关键测试 |
|------|----------|----------|
| atlas.rs | 5 | dk68_has_exactly_68_regions, dk68_right_hemisphere_mirrors_x |
| constructor.rs | 4 | identity_matrix_fully_disconnected, construct_sequence_produces_graphs |
| metrics.rs | 8 | global_efficiency_complete_graph, betweenness_centrality_path |
| spectral.rs | 6 | fiedler_value_connected_graph, fiedler_value_disconnected_graph |
| dynamics.rs | 4 | detect_transitions_returns_correct_timestamps |
| petgraph_bridge.rs | 4 | round_trip_preserves_structure |

### 4.3 核心依赖代码路径

```
ruv-neural-graph/
├── Cargo.toml                          # 本研究目标
└── src/
    └── ...                             # 本 crate 实现

ruv-neural-core/src/
├── graph.rs                            # BrainGraph, BrainEdge, ConnectivityMetric
├── brain.rs                            # Atlas, BrainRegion, Parcellation
├── signal.rs                           # FrequencyBand, MultiChannelTimeSeries
├── traits.rs                           # GraphConstructor trait
└── error.rs                            # RuvNeuralError

ruv-neural-signal/src/
└── connectivity.rs                     # 连接性指标计算（被 constructor 使用）
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
ruv-neural-core = { workspace = true }      # 核心类型
ruv-neural-signal = { workspace = true }    # 信号处理
petgraph = { workspace = true }             # 图算法库
ndarray = { workspace = true }              # 多维数组
serde = { workspace = true }                # 序列化
serde_json = { workspace = true }           # JSON 支持
tracing = { workspace = true }              # 日志追踪
num-traits = { workspace = true }           # 数值 trait

[dev-dependencies]
approx = { workspace = true }               # 近似相等测试
rand = { workspace = true }                 # 随机数生成
```

### 5.2 工作空间版本配置

```toml
# rust-port/wifi-densepose-rs/crates/ruv-neural/Cargo.toml [workspace.dependencies]
ruv-neural-graph = { version = "0.1.0", path = "ruv-neural-graph" }
petgraph = "0.6"
ndarray = { version = "0.15", features = ["serde"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
tracing = "0.1"
num-traits = "0.2"
```

### 5.3 外部 crate 交互

| Crate | 用途 |
|-------|------|
| petgraph | 提供 `UnGraph<usize, f64>` 类型，用于高级图算法 |
| ndarray | 数值计算（虽然当前代码主要使用 Vec<Vec<f64>>） |
| serde/serde_json | BrainGraph 的序列化/反序列化 |
| tracing | 运行时日志和性能追踪 |
| num-traits | 泛型数值操作 |

### 5.4 内部 crate 依赖关系

```
ruv-neural-graph
├── ruv-neural-core (核心类型)
│   ├── thiserror (错误处理)
│   ├── serde (序列化)
│   └── ...
├── ruv-neural-signal (信号处理)
│   ├── ruv-neural-core
│   ├── rustfft (FFT)
│   └── ...
├── petgraph (外部图库)
└── ndarray (外部数组库)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法复杂度风险

| 指标 | 复杂度 | 风险 |
|------|--------|------|
| 全局效率 | O(n³) | n=68 时可行，但更大图谱（Schaefer400）会变慢 |
| 介数中心性 | O(n³) | 同上 |
| Floyd-Warshall | O(n³) | 内存占用 O(n²)，68×68 矩阵约 37KB |

**缓解**: 当前仅支持到 DK68，更大图谱需要优化算法（如使用 petgraph 的并行算法）。

#### 6.1.2 数值稳定性

- **Fiedler 值计算**: 幂迭代可能收敛慢或发散，当前最大迭代 1000 次
- **皮尔逊相关**: 对常数信号（std=0）的处理已添加保护（返回 0.0）
- **边权重转距离**: `1.0 / weight` 在 weight 接近 0 时可能溢出

#### 6.1.3 内存布局

- 邻接矩阵使用 `Vec<Vec<f64>>` 而非连续的 `ndarray::Array2`，缓存局部性较差
- 大图时频繁的矩阵分配可能影响性能

### 6.2 边界条件

| 边界 | 当前处理 |
|------|----------|
| n < 2 | global_efficiency 返回 0.0 |
| 空图（无边） | density 返回 0.0，efficiency 返回 0.0 |
| 自环边 | construct_from_matrix 忽略（i < j 只读上三角） |
| 非有限权重 | BrainGraph::validate() 返回错误 |
| 通道数不匹配 | GraphConstructor::construct 返回 DimensionMismatch 错误 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **使用 ndarray 替代 Vec<Vec<f64>>**
   - 更好的缓存局部性
   - 可利用 BLAS 加速矩阵运算

2. **并行化**
   - 介数中心性可使用并行 Brandes 算法
   - 滑动窗口图构建可并行处理

3. **稀疏矩阵表示**
   - 脑图通常是稀疏的，使用 CSR/CSC 格式可节省内存

#### 6.3.2 功能扩展

1. **更多图谱支持**
   - 当前仅实现 DK68，建议添加 Schaefer100/200/400 和 Destrieux148

2. **更多连接性指标**
   - 当前 constructor 仅实现皮尔逊相关，建议添加 PLV, wPLI, AEC 等

3. **增量图更新**
   - 滑动窗口时复用前一窗口的计算结果

#### 6.3.3 代码质量

1. **错误处理细化**
   - 当前部分错误使用 `String` 类型，建议细化错误枚举

2. **文档完善**
   - 添加更多算法复杂度注释
   - 提供使用示例

3. **测试增强**
   - 添加更大图谱的基准测试
   - 添加数值稳定性边界测试

### 6.4 安全考虑

- **输入验证**: `construct_from_matrix` 检查边界，`BrainGraph::validate` 检查边有效性
- **除零保护**: 标准差为 0 时相关系数返回 0
- **无限值检查**: 边权重必须有限

---

## 7. 总结

`ruv-neural-graph` 是一个功能完整的脑连接图构建与分析 crate，实现了：

1. **标准化脑图谱**（DK68）
2. **灵活的图构建**（矩阵/时间序列输入，滑动窗口支持）
3. **全面的图论指标**（效率、聚类、中心性、模块度、小世界）
4. **谱分析方法**（拉普拉斯矩阵、Fiedler 值）
5. **时序动态追踪**（状态转换检测）
6. **生态系统互操作**（petgraph 桥接）

代码质量良好，测试覆盖充分，但存在 O(n³) 算法复杂度限制，未来扩展更大图谱时需要性能优化。
