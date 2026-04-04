# ruv-neural-graph 深度研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-graph`  
**研究范围**: 代码实现、依赖关系、调用方、测试、配置  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-graph` 是 rUv Neural 生态系统中的**脑连接图构建与分析核心 crate**，位于信号处理层 (`ruv-neural-signal`) 和图切割/嵌入层 (`ruv-neural-mincut`, `ruv-neural-embed`) 之间。

```
数据流: 传感器数据 → 信号处理 → [ruv-neural-graph] → 图切割/嵌入 → 认知状态解码
                ↓
         脑图谱 (Atlas) 定义
```

### 1.2 核心职责

1. **脑图谱管理**: 提供标准化的脑区划分 (Parcellation)，当前支持 Desikan-Killiany 68 区图谱
2. **图构建**: 从连接矩阵或多通道时间序列构建 `BrainGraph` 结构
3. **图论指标计算**: 全局/局部效率、聚类系数、介数中心性、模块度、小世界指数
4. **谱图分析**: 计算图拉普拉斯矩阵、Fiedler 值（代数连通性）、谱间隙
5. **时序动态追踪**: 通过滑动窗口追踪脑拓扑随时间的变化
6. **Petgraph 桥接**: 与 `petgraph` 库互操作，复用其算法生态

### 1.3 使用场景

- **神经科学研究**: 分析脑功能连接网络拓扑特性
- **临床监测**: 追踪脑拓扑动态变化检测认知状态转换
- **实时处理**: 支持滑动窗口构建时序图序列
- **可视化**: 为 `ruv-neural-viz` 提供图布局数据

---

## 2. 功能点目的

### 2.1 模块功能总览

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| `atlas` | `src/atlas.rs` | 脑图谱定义与加载，提供 68 区 Desikan-Killiany 图谱的硬编码数据 |
| `constructor` | `src/constructor.rs` | 从连接矩阵或时间序列构建 `BrainGraph`，支持阈值过滤和滑动窗口 |
| `metrics` | `src/metrics.rs` | 图论指标计算（效率、聚类、中心性、模块度、小世界指数） |
| `spectral` | `src/spectral.rs` | 谱图理论分析（拉普拉斯矩阵、Fiedler 值计算） |
| `dynamics` | `src/dynamics.rs` | 时序拓扑追踪，检测状态转换点 |
| `petgraph_bridge` | `src/petgraph_bridge.rs` | `BrainGraph` ↔ `petgraph::UnGraph` 双向转换 |

### 2.2 各功能点详细说明

#### 2.2.1 脑图谱 (Atlas)

**目的**: 提供标准化的脑区空间定义，确保不同实验数据可比性。

**Desikan-Killiany 68 区图谱**:
- 34 区/半球，基于 FreeSurfer 的 MNI 坐标
- 分区覆盖: Frontal (11), Parietal (5), Temporal (9), Occipital (4), Limbic (5)
- 自动镜像: 右半球 X 坐标取反

**数据结构**:
```rust
pub struct BrainRegion {
    pub id: usize,                    // 0-67
    pub name: String,                 // e.g., "lh_superiorfrontal"
    pub hemisphere: Hemisphere,       // Left/Right
    pub lobe: Lobe,                   // Frontal/Parietal/Temporal/Occipital/Limbic
    pub centroid: [f64; 3],           // MNI coordinates (mm)
}
```

#### 2.2.2 图构建器 (BrainGraphConstructor)

**目的**: 将原始神经信号转换为可分析的图结构。

**构建方式**:
1. **从连接矩阵**: 直接使用预计算的连接矩阵（如 PLV、相干系数）
2. **从时间序列**: 使用滑动窗口 + Pearson 相关系数自动生成连接矩阵

**关键参数**:
- `threshold`: 边权重阈值，低于此值的边被丢弃
- `window_duration_s`: 滑动窗口时长（默认 1.0s）
- `window_step_s`: 滑动步长（默认 0.5s）
- `metric`: 连接度量类型（PLV、相干、Granger 因果等）
- `band`: 频带（Delta/Alpha/Beta/Gamma）

#### 2.2.3 图论指标 (Metrics)

**全局效率 (Global Efficiency)**:
```
E_global = (1 / N(N-1)) * Σ_{i≠j} 1/d(i,j)
```
- 使用 Floyd-Warshall 算法计算全源最短路径
- 边权重转距离: distance = 1/weight

**聚类系数 (Clustering Coefficient)**:
```
C = (3 * triangles) / connected_triples
```
- 加权版本使用几何平均: `w = (w_ij * w_ik * w_jk).cbrt()`

**介数中心性 (Betweenness Centrality)**:
- 使用 Brandes 算法（适配加权图）
- 时间复杂度: O(N³)

**模块度 (Modularity)**:
```
Q = (1/2m) * Σ_{ij} [A_ij - k_i*k_j/(2m)] * δ(c_i, c_j)
```

**小世界指数 (Small-World Index)**:
```
σ = (C/C_rand) / (L/L_rand)
```
- 使用 Erdos-Renyi 随机图近似

#### 2.2.4 谱图分析 (Spectral)

**图拉普拉斯矩阵**:
```
L = D - A  (combinatorial)
L_norm = D^{-1/2} L D^{-1/2}  (normalized)
```

**Fiedler 值（代数连通性）**:
- 拉普拉斯矩阵第二小特征值
- 连通图 > 0，非连通图 = 0
- 使用**投影幂迭代**算法计算

**算法细节**:
1. 构造 M = alpha*I - L（shifted matrix）
2. 投影出全1向量（对应 λ₁=0）
3. 幂迭代求 M 的最大特征值
4. Fiedler = alpha - λ_max(M)

#### 2.2.5 时序动态追踪 (TopologyTracker)

**目的**: 监测脑网络拓扑随时间的演变。

**追踪指标**:
- 全局效率、聚类系数、Fiedler 值
- 图密度、总边权重（作为 mincut 代理）

**状态转换检测**:
```rust
pub fn detect_transitions(&self, threshold: f64) -> Vec<f64>
```
- 基于全局效率变化率检测显著拓扑变化

**变化率计算**:
```rust
pub fn rate_of_change(&self) -> Vec<(f64, f64)>  // (timestamp, d_efficiency/dt)
```

#### 2.2.6 Petgraph 桥接

**目的**: 利用 `petgraph` 生态的算法（连通分量、最短路径、社区发现等）。

**转换函数**:
```rust
pub fn to_petgraph(graph: &BrainGraph) -> UnGraph<usize, f64>
pub fn from_petgraph(pg: &UnGraph<usize, f64>, atlas: Atlas, timestamp: f64) -> BrainGraph
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### BrainGraph (来自 ruv-neural-core)
```rust
pub struct BrainGraph {
    pub num_nodes: usize,                    // 节点数（脑区数）
    pub edges: Vec<BrainEdge>,               // 边列表（稀疏存储）
    pub timestamp: f64,                      // Unix 时间戳
    pub window_duration_s: f64,              // 分析窗口时长
    pub atlas: Atlas,                        // 使用的图谱
}

pub struct BrainEdge {
    pub source: usize,                       // 源节点索引
    pub target: usize,                       // 目标节点索引
    pub weight: f64,                         // 连接强度
    pub metric: ConnectivityMetric,          // 连接度量方法
    pub frequency_band: FrequencyBand,       // 频带
}
```

#### 邻接矩阵表示
```rust
impl BrainGraph {
    pub fn adjacency_matrix(&self) -> Vec<Vec<f64>> {
        // n x n 稠密矩阵，O(n²) 空间
        // 重复边：后出现的覆盖先出现的
    }
}
```

### 3.2 关键算法流程

#### 3.2.1 Pearson 相关系数矩阵计算
```rust
fn compute_correlation_matrix(channels: &[&[f64]]) -> Vec<Vec<f64>> {
    // 1. 预计算每通道的均值和标准差
    // 2. 双层循环计算协方差
    // 3. 归一化: r = cov / (std_i * std_j)
    // 时间复杂度: O(n² * m)，n=通道数, m=样本数
}
```

#### 3.2.2 滑动窗口图序列构建
```rust
pub fn construct_sequence(&self, data: &MultiChannelTimeSeries) -> BrainGraphSequence {
    // 1. 计算窗口样本数: window_samples = duration * sample_rate
    // 2. 计算步长样本数: step_samples = step * sample_rate
    // 3. while offset + window_samples <= n_samples:
    //    a. 提取各通道窗口数据
    //    b. 计算相关系数矩阵
    //    c. 调用 construct_from_matrix 构建单图
    //    d. offset += step_samples
}
```

#### 3.2.3 Floyd-Warshall 最短路径
```rust
fn all_pairs_shortest_paths(graph: &BrainGraph) -> Vec<Vec<f64>> {
    // 初始化: dist[i][j] = 1/weight(i,j) 或 INFINITY
    // 标准 Floyd-Warshall 三重循环
    // 时间复杂度: O(n³)
}
```

#### 3.2.4 Brandes 介数中心性算法
```rust
pub fn betweenness_centrality(graph: &BrainGraph) -> Vec<f64> {
    for s in 0..n {  // 对每个源点
        // 1. Dijkstra 单源最短路径
        // 2. 记录路径数 sigma 和前驱节点 pred
        // 3. 逆序回溯累加依赖值 delta
    }
    // 归一化: 无向图除以 (n-1)(n-2)/2
}
```

#### 3.2.5 投影幂迭代求 Fiedler 值
```rust
fn compute_fiedler_rayleigh(laplacian: &[Vec<f64>], n: usize) -> f64 {
    // 1. Gershgorin 圆盘估计最大特征值 alpha
    // 2. 构造 M = alpha*I - L
    // 3. 初始化随机向量 v，投影正交于全1向量
    // 4. 迭代 (max_iter=1000):
    //    a. w = M * v
    //    b. 投影正交于全1向量
    //    c. Rayleigh 商估计特征值
    //    d. 归一化并检查收敛
    // 5. 返回 alpha - eigenvalue_m
}
```

### 3.3 协议与接口

#### 3.3.1 GraphConstructor Trait 实现
```rust
impl GraphConstructor for BrainGraphConstructor {
    fn construct(&self, signals: &MultiChannelTimeSeries) -> Result<BrainGraph> {
        // 验证通道数与图谱区域数匹配
        // 计算相关系数矩阵
        // 构建图
    }
}
```

#### 3.3.2 序列化支持
所有核心类型支持 `serde` 序列化:
- `BrainGraph` → JSON（用于 CLI 文件交换）
- `Parcellation` → JSON（图谱持久化）

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 行数 | 核心功能 |
|----------|------|----------|
| `src/lib.rs` | 31 | 模块导出、公共 API 定义 |
| `src/atlas.rs` | 299 | Desikan-Killiany 68 区图谱硬编码 |
| `src/constructor.rs` | 300 | BrainGraphConstructor 实现 |
| `src/metrics.rs` | 517 | 图论指标计算 |
| `src/spectral.rs` | 317 | 谱图分析、Fiedler 值计算 |
| `src/dynamics.rs` | 262 | 时序拓扑追踪 |
| `src/petgraph_bridge.rs` | 161 | petgraph 互操作 |
| `Cargo.toml` | 21 | 依赖声明 |

### 4.2 关键代码引用

#### 图谱构建（atlas.rs:34-67）
```rust
fn build_desikan_killiany() -> Parcellation {
    // 左半球: 直接使用 MNI 坐标
    // 右半球: X 坐标取反实现镜像
    // 生成 68 个 BrainRegion 结构
}
```

#### 图构建（constructor.rs:64-94）
```rust
pub fn construct_from_matrix(&self, connectivity: &[Vec<f64>], timestamp: f64) -> BrainGraph {
    // 上三角遍历，阈值过滤
    // 构建 BrainEdge 列表
}
```

#### 全局效率（metrics.rs:15-33）
```rust
pub fn global_efficiency(graph: &BrainGraph) -> f64 {
    let dist = all_pairs_shortest_paths(graph);
    // 累加 1/d(i,j)，忽略不连通对
}
```

#### Fiedler 值计算（spectral.rs:110-201）
```rust
fn compute_fiedler_rayleigh(laplacian: &[Vec<f64>], n: usize) -> f64 {
    // 投影幂迭代实现
}
```

### 4.3 测试覆盖

每个模块包含内联测试（`#[cfg(test)]`）:

| 模块 | 测试数量 | 关键测试 |
|------|----------|----------|
| atlas.rs | 5 | 68区验证、半球镜像、ID唯一性 |
| constructor.rs | 4 | 单位矩阵、全1矩阵、阈值过滤、序列构建 |
| metrics.rs | 8 | 完全图效率、路径图聚类、模块度计算 |
| spectral.rs | 6 | 拉普拉斯行和、Fiedler连通性检测 |
| dynamics.rs | 4 | 历史存储、转换检测、变化率计算 |
| petgraph_bridge.rs | 4 | 往返转换、空图处理 |

---

## 5. 依赖与外部交互

### 5.1 依赖关系图

```
ruv-neural-graph
├── 内部依赖
│   ├── ruv-neural-core      (核心类型: BrainGraph, BrainRegion, Atlas)
│   └── ruv-neural-signal    (MultiChannelTimeSeries, FrequencyBand)
├── 外部 crate
│   ├── petgraph             (图算法库，用于桥接)
│   ├── ndarray              (多维数组，预留)
│   ├── serde/serde_json     (序列化)
│   ├── tracing              (日志)
│   └── num-traits           (数值抽象)
└── 被依赖
    ├── ruv-neural-cli       (analyze, pipeline 命令)
    ├── ruv-neural-embed     (topology_embed.rs 使用 metrics)
    ├── ruv-neural-viz       (layout.rs 使用 atlas)
    └── tests/integration.rs (集成测试)
```

### 5.2 依赖详情

**Cargo.toml 依赖**:
```toml
[dependencies]
ruv-neural-core = { workspace = true }
ruv-neural-signal = { workspace = true }
petgraph = { workspace = true }
ndarray = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
tracing = { workspace = true }
num-traits = { workspace = true }
```

### 5.3 调用方分析

#### 5.3.1 CLI 命令调用

**analyze 命令** (`ruv-neural-cli/src/commands/analyze.rs`):
- 加载 BrainGraph JSON
- 计算度统计、密度、总权重
- 调用 `stoer_wagner_mincut` (来自 ruv-neural-mincut)

**pipeline 命令** (`ruv-neural-cli/src/commands/pipeline.rs`):
- 生成模拟数据 → 滤波 → PLV 连接矩阵 → 手动构建 BrainGraph
- 注意：pipeline 中**未直接使用** BrainGraphConstructor，而是手动构建

#### 5.3.2 嵌入器调用

**TopologyEmbedder** (`ruv-neural-embed/src/topology_embed.rs`):
- 独立实现了效率、模块度、Fiedler 值计算
- 与 `ruv-neural-graph::metrics` 存在**功能重复**
- 差异: TopologyEmbedder 使用 BFS 计算效率，metrics 使用 Floyd-Warshall

#### 5.3.3 可视化调用

**ForceDirectedLayout** (`ruv-neural-viz/src/layout.rs`):
- 使用 `BrainGraph.edges` 进行力导向布局
- **AnatomicalLayout** 使用 `Parcellation.regions.centroid`

### 5.4 与 ruv-neural-core 的交互

**使用的核心类型**:
```rust
// brain.rs
Atlas, BrainRegion, Hemisphere, Lobe, Parcellation

// graph.rs
BrainGraph, BrainEdge, BrainGraphSequence, ConnectivityMetric

// signal.rs
MultiChannelTimeSeries, FrequencyBand

// traits.rs
GraphConstructor

// error.rs
Result, RuvNeuralError
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法复杂度风险

| 算法 | 复杂度 | 风险场景 |
|------|--------|----------|
| Floyd-Warshall | O(n³) | 当 n=400 (Schaefer400) 时，6400万次操作，可能延迟 |
| Brandes 中心性 | O(n³) | 同上，实时分析受限 |
| 全矩阵存储 | O(n²) | 68区=4KB，400区=1.2MB，内存可控但缓存不友好 |

**缓解**: 当前仅支持到 68 区 (Desikan-Killiany)，高分辨率图谱需优化。

#### 6.1.2 功能重复风险

`TopologyEmbedder` (ruv-neural-embed) 与 `ruv-neural-graph::metrics` 存在重复实现:
- 两者都计算全局效率、模块度、Fiedler 值
- 算法细节不同（BFS vs Floyd-Warshall）可能导致结果不一致

#### 6.1.3 硬编码图谱风险

Desikan-Killiany 坐标硬编码在 `atlas.rs:72-249`，
- 更新坐标需要修改源码重新编译
- 不支持运行时加载自定义图谱

#### 6.1.4 数值稳定性

**Fiedler 值计算** (`spectral.rs`):
- 幂迭代收敛依赖于初始向量选择
- 对接近不连通的图（Fiedler ≈ 0）可能收敛缓慢

**Pearson 相关** (`constructor.rs:165-210`):
- 常量信号（std=0）时返回 0，可能丢失边

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| n < 2 节点 | global_efficiency 返回 0.0 |
| 空边列表 | density = 0, total_weight = 0 |
| 自环边 | BrainGraph::validate() 拒绝 |
| 非有限权重 | BrainGraph::validate() 拒绝 |
| 越界 source/target | BrainGraph::validate() 返回错误 |
| 窗口样本数 > 总样本 | construct_sequence 返回空序列 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **稀疏矩阵优化**: 当前使用 `Vec<Vec<f64>>` 稠密矩阵，对于稀疏脑图（密度<20%）效率低
   - 建议: 使用 CSR/CSC 格式或 `ndarray::sparse`

2. **并行化**: 
   - Floyd-Warshall 可并行化（但难以分块）
   - Brandes 算法外层循环（对每个源点）天然可并行

3. **增量更新**: 滑动窗口场景下，相邻窗口重叠 50%，可复用计算

#### 6.3.2 功能扩展

1. **动态图谱加载**:
   ```rust
   pub fn load_atlas_from_json(path: &Path) -> Result<Parcellation>
   ```

2. **更多图谱支持**:
   - AAL (Automated Anatomical Labeling) 116 区
   - Schaefer 100/200/400/1000 区
   - 自定义用户图谱

3. **加权图算法优化**:
   - 当前 Brandes 算法使用简化版 Dijkstra（O(n²)）
   - 对稀疏图使用二叉堆可将复杂度降至 O((n+m) log n)

#### 6.3.3 代码质量

1. **消除重复**: 统一 `TopologyEmbedder` 和 `metrics` 的实现
   - 建议: `TopologyEmbedder` 调用 `ruv-neural-graph` 的函数

2. **错误处理增强**:
   - 当前部分函数 panic 风险（如 `sorted_degrees.sort_by` 使用 `unwrap`）
   - 建议: 使用 `partial_cmp` 的 safe 版本

3. **文档完善**:
   - 增加算法复杂度标注
   - 增加数值稳定性说明

#### 6.3.4 测试增强

1. **基准测试**: 添加 `benches/` 目录，测试大图的性能
2. **模糊测试**: 使用 `proptest` 生成随机图验证不变量
3. **集成测试**: 与真实神经数据集（如 Human Connectome Project）对比验证

### 6.4 架构建议

```
当前: ruv-neural-graph 包含 atlas + constructor + metrics + spectral + dynamics

建议分层:
├── ruv-neural-atlas      (图谱定义与加载)
├── ruv-neural-graph      (核心图类型与构建)
├── ruv-neural-metrics    (图论指标计算)
└── ruv-neural-spectral   (谱图分析)
```

分层优势:
- 减少编译依赖（CLI 可能只需 atlas）
- 更清晰的责任边界
- 便于单独测试和优化

---

## 7. 总结

`ruv-neural-graph` 是 rUv Neural 生态中承上启下的关键 crate，提供了:

1. **标准化的脑图谱定义**（Desikan-Killiany 68 区）
2. **灵活的图构建能力**（矩阵/时序双模式）
3. **全面的图论分析**（效率、聚类、中心性、模块度、小世界）
4. **谱图理论支持**（Fiedler 值用于连通性分析）
5. **时序动态追踪**（状态转换检测）

**主要限制**:
- 算法复杂度较高（O(n³)），限制实时分析规模
- 与 ruv-neural-embed 存在功能重复
- 仅支持单一硬编码图谱

**适用场景**:
- 离线分析 68 区脑连接数据
- 研究脑网络拓扑特性
- 作为 mincut/embedding 的前置处理

---

*文档结束*
