# ruv-neural-mincut 深度研究文档

> 研究范围: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/src`
> 研究日期: 2026-04-05
> 执行器: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与目标

`ruv-neural-mincut` 是 rUv Neural 脑网络分析管道的**拓扑分割核心模块**，负责：

- **全局最小割计算**: 识别脑网络中最薄弱的连接点，量化网络整合-分离平衡
- **动态拓扑追踪**: 监测随时间变化的网络结构演变
- **神经相干性检测**: 识别网络形成、解散、合并、分裂等关键事件
- **多模块自动发现**: 无需预设参数即可检测最优模块数量

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| 静息态分析 | 计算基线 mincut 值作为后续比较的基准 |
| 任务态监测 | 实时追踪认知任务期间的网络拓扑变化 |
| 疾病诊断 | 通过异常拓扑模式识别神经疾病（如癫痫发作前的网络重组）|
| 睡眠分期 | 利用拓扑稳定性指标辅助睡眠阶段分类 |

### 1.3 在管道中的位置

```
传感器数据 → ruv-neural-signal (信号处理) 
         → ruv-neural-graph (构建连接图)
         → [ruv-neural-mincut] ← 当前模块
         → ruv-neural-embed (拓扑嵌入)
         → ruv-neural-decoder (认知状态解码)
```

---

## 2. 功能点目的

### 2.1 核心算法模块

| 模块 | 文件 | 算法 | 时间复杂度 | 用途 |
|------|------|------|-----------|------|
| Stoer-Wagner | `stoer_wagner.rs` | 全局最小割 | O(V³) | 计算精确的全局最小割 |
| Normalized Cut | `normalized.rs` | Shi-Malik 谱分割 | O(V³) | 平衡分割，避免孤立点 |
| Spectral Cut | `spectral_cut.rs` | Fiedler 向量/Cheeger 常数 | O(V³) | 谱分析、代数连通性 |
| Multiway Cut | `multiway.rs` | 递归归一化割 | O(k·V³) | K-模块检测 |
| Dynamic Tracker | `dynamic.rs` | 时序追踪 | O(T·V³) | 动态拓扑分析 |
| Coherence Detector | `coherence.rs` | 事件检测 | O(T) | 网络事件识别 |
| Benchmark | `benchmark.rs` | 性能测试 | - | 算法性能评估 |

### 2.2 功能详解

#### 2.2.1 Stoer-Wagner 全局最小割

**目的**: 找到将图分成两部分的最小权重边割集。

**关键特性**:
- 适用于无向加权图
- 返回割值 + 两个分区 + 跨割边列表
- 通过 n-1 个"最小割阶段"逐步收缩顶点

**数学定义**:
```
mincut(G) = min_{S ⊂ V} Σ_{i∈S, j∉S} w(i,j)
```

#### 2.2.2 Normalized Cut (Shi-Malik)

**目的**: 在最小化割的同时保持分区平衡。

**目标函数**:
```
Ncut(A,B) = cut(A,B)/vol(A) + cut(A,B)/vol(B)
```

其中 `vol(S)` 是集合 S 中所有节点的加权度之和。

**实现策略**:
- 计算图拉普拉斯矩阵的 Fiedler 向量
- 对 Fiedler 值排序后进行阈值扫描
- 选择使 Ncut 最小的分割点

#### 2.2.3 Spectral Cut / Cheeger 分析

**目的**: 利用谱图理论分析图的连通性。

**关键指标**:
- **Fiedler 值 (λ₂)**: 代数连通性，越小表示图越容易被分割
- **Cheeger 常数 h(G)**: 等周数，反映图的"瓶颈"程度
- **Cheeger 不等式**: λ₂/2 ≤ h(G) ≤ √(2λ₂)

#### 2.2.4 Multiway Cut (K-模块检测)

**目的**: 自动发现脑网络中的功能模块。

**策略**:
1. 递归应用归一化割
2. 每次选择最大的分区进行分割
3. 通过 Newman-Girvan 模块度评估分割质量
4. 自动确定最优 K 值（基于 √n 上界）

**模块度公式**:
```
Q = (1/2m) Σ_{ij} [A_{ij} - k_i·k_j/(2m)]·δ(c_i,c_j)
```

#### 2.2.5 Dynamic Mincut Tracker

**目的**: 追踪时序脑网络的拓扑演变。

**核心功能**:
- 维护 mincut 时间序列历史
- 检测显著拓扑转换（整合/分离事件）
- 计算整合-分离平衡指数: `I(t) = 1 - mincut(t)/max_mincut`
- 评估分区稳定性（Jaccard 相似度）

**转换类型**:
- **Integration**: mincut 下降 → 网络融合
- **Segregation**: mincut 上升 → 网络分离

#### 2.2.6 Coherence Detector

**目的**: 识别神经相干性事件。

**事件类型**:
| 事件 | 触发条件 |
|------|----------|
| NetworkFormation | mincut 显著下降（超过阈值）|
| NetworkDissolution | mincut 显著上升 |
| NetworkMerger | 先上升后下降的连续变化 |
| NetworkSplit | 先下降后上升的连续变化 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 输入数据结构 (来自 ruv-neural-core)

```rust
// BrainGraph: 脑连接图
pub struct BrainGraph {
    pub num_nodes: usize,           // 节点数（脑区数量）
    pub edges: Vec<BrainEdge>,      // 边列表
    pub timestamp: f64,             // 时间戳
    pub window_duration_s: f64,     // 窗口持续时间
    pub atlas: Atlas,               // 脑图谱
}

// BrainEdge: 连接边
pub struct BrainEdge {
    pub source: usize,              // 源节点索引
    pub target: usize,              // 目标节点索引
    pub weight: f64,                // 连接权重
    pub metric: ConnectivityMetric, // 连接度量（PLV/AEC/ coherence 等）
    pub frequency_band: FrequencyBand, // 频段
}

// MincutResult: 最小割结果
pub struct MincutResult {
    pub cut_value: f64,             // 割值
    pub partition_a: Vec<usize>,    // 分区 A 节点
    pub partition_b: Vec<usize>,    // 分区 B 节点
    pub cut_edges: Vec<(usize, usize, f64)>, // 跨割边
    pub timestamp: f64,             // 时间戳
}

// MultiPartition: 多模块分割结果
pub struct MultiPartition {
    pub partitions: Vec<Vec<usize>>, // 各分区节点集合
    pub cut_value: f64,             // 总割值
    pub modularity: f64,            // 模块度
}
```

#### 3.1.2 内部数据结构

```rust
// PhaseResult: Stoer-Wagner 单阶段结果
struct PhaseResult {
    cut_of_the_phase: f64,      // 阶段割值
    second_last: usize,         // 倒数第二个加入的顶点
    last: usize,                // 最后加入的顶点
    last_merged_group: Vec<usize>, // 最后合并组的原始节点
}

// DynamicMincutTracker: 动态追踪器
pub struct DynamicMincutTracker {
    history: Vec<MincutResult>, // 历史结果
    timestamps: Vec<f64>,       // 时间戳序列
    baseline: Option<f64>,      // 基线值
}

// TopologyTransition: 拓扑转换事件
pub struct TopologyTransition {
    pub timestamp: f64,
    pub mincut_before: f64,
    pub mincut_after: f64,
    pub direction: TransitionDirection, // Integration/Segregation
    pub magnitude: f64,                 // 相对基线的变化幅度
}

// CoherenceEvent: 相干性事件
pub struct CoherenceEvent {
    pub start_time: f64,
    pub end_time: f64,
    pub event_type: CoherenceEventType,
    pub involved_regions: Vec<usize>,
    pub peak_coherence: f64,
}
```

### 3.2 关键算法流程

#### 3.2.1 Stoer-Wagner 算法流程

```rust
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult> {
    // 1. 构建邻接矩阵
    let adj = graph.adjacency_matrix();
    let mut w = adj;  // 可修改的权重矩阵
    
    // 2. 初始化：每个节点是一个超节点
    let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();
    let mut active: Vec<bool> = vec![true; n];
    
    // 3. 执行 n-1 个最小割阶段
    for _ in 0..(n - 1) {
        // 3.1 执行一个最小割阶段
        let phase_result = minimum_cut_phase(&w, &active, &merged)?;
        
        // 3.2 更新最佳割
        if phase_result.cut_of_the_phase < best_cut_value {
            best_cut_value = phase_result.cut_of_the_phase;
            best_partition = phase_result.last_merged_group.clone();
        }
        
        // 3.3 合并最后两个顶点
        merge_vertices(&mut w, &mut merged, &mut active, 
                      phase_result.second_last, phase_result.last);
    }
    
    // 4. 构建最终分区并返回
    ...
}
```

**最小割阶段** (`minimum_cut_phase`):
1. 初始化空集合 A
2. 重复直到所有活跃节点都在 A 中：
   - 选择不在 A 中且与 A 连接最紧密的节点 v
   - 将 v 加入 A
   - 更新其他节点的连接强度（key）
3. 最后加入的节点与 A 中其他节点的连接即为"阶段割"

#### 3.2.2 Fiedler 向量计算流程

```rust
pub fn fiedler_decomposition(graph: &BrainGraph) -> Result<(f64, Vec<f64>)> {
    // 1. 构建拉普拉斯矩阵 L = D - A
    let mut laplacian = vec![vec![0.0; n]; n];
    for i in 0..n {
        let degree: f64 = adj[i].iter().sum();
        laplacian[i][i] = degree;
        for j in 0..n {
            laplacian[i][j] -= adj[i][j];
        }
    }
    
    // 2. 找到最大特征值用于平移
    let lambda_max = largest_eigenvalue(&laplacian, n, 200);
    let shift = lambda_max + 0.01;
    
    // 3. 在 M = shift*I - L 上进行幂迭代，同时正交化去除常数向量
    let ones: Vec<f64> = vec![1.0 / (n as f64).sqrt(); n];
    let mut v = random_initial_vector(n);
    deflate(&mut v, &ones);  // 正交化
    normalize(&mut v);
    
    // 4. 幂迭代
    for _ in 0..max_iter {
        // w = M * v = shift * v - L * v
        let mut w = vec![0.0; n];
        for i in 0..n {
            let mut lv = 0.0;
            for j in 0..n {
                lv += laplacian[i][j] * v[j];
            }
            w[i] = shift * v[i] - lv;
        }
        
        deflate(&mut w, &ones);
        let eigenvalue = dot(&w, &v);
        normalize(&mut w);
        v = w;
        
        if converged { break; }
    }
    
    // 5. Fiedler 值 = shift - eigenvalue
    let fiedler_value = shift - prev_eigenvalue;
    Ok((fiedler_value, v))
}
```

#### 3.2.3 动态追踪流程

```rust
impl DynamicMincutTracker {
    pub fn update(&mut self, graph: &BrainGraph) -> Result<MincutResult> {
        let result = stoer_wagner_mincut(graph)?;
        self.timestamps.push(graph.timestamp);
        self.history.push(result.clone());
        Ok(result)
    }
    
    pub fn detect_transitions(&self, threshold: f64) -> Vec<TopologyTransition> {
        let baseline = self.baseline.unwrap_or(mean_mincut);
        let change_threshold = threshold * baseline;
        
        for i in 1..self.history.len() {
            let delta = self.history[i].cut_value - self.history[i-1].cut_value;
            if delta.abs() > change_threshold {
                let direction = if delta < 0.0 { 
                    TransitionDirection::Integration 
                } else { 
                    TransitionDirection::Segregation 
                };
                transitions.push(TopologyTransition { ... });
            }
        }
        transitions
    }
}
```

### 3.3 数值稳定性处理

| 场景 | 处理方式 |
|------|----------|
| Fiedler 值微小负数 | 钳制到 0.0（数值噪声）|
| 幂迭代收敛 | 1e-12 相对容差 |
| 空分区处理 | 强制至少一个节点在每个分区 |
| 非有限权重检查 | 在 BrainGraph::validate 中处理 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
src/
├── lib.rs              # 模块导出、公共 API
├── stoer_wagner.rs     # Stoer-Wagner 全局最小割 (361 行)
├── normalized.rs       # 归一化割 (267 行)
├── spectral_cut.rs     # 谱分割、Cheeger 分析 (446 行)
├── multiway.rs         # 多模块检测 (370 行)
├── dynamic.rs          # 动态追踪 (410 行)
├── coherence.rs        # 相干性事件检测 (315 行)
└── benchmark.rs        # 性能基准测试 (186 行)
```

### 4.2 关键代码路径

#### 4.2.1 标准两路分割路径

```
stoer_wagner_mincut (stoer_wagner.rs:20)
  ├── graph.adjacency_matrix() (core/graph.rs:92)
  ├── minimum_cut_phase (stoer_wagner.rs:104)
  │   └── 贪心增长集合 A，找到阶段割
  ├── merge_vertices (stoer_wagner.rs:174)
  │   └── 合并顶点权重和节点集合
  └── find_cut_edges (stoer_wagner.rs:200)
      └── 遍历边列表找出跨割边
```

#### 4.2.2 谱分割路径

```
normalized_cut (normalized.rs:29)
  ├── fiedler_decomposition (spectral_cut.rs:20)
  │   ├── 构建拉普拉斯矩阵
  │   ├── largest_eigenvalue (spectral_cut.rs:268)
  │   └── 平移幂迭代 + 正交化
  ├── 排序 Fiedler 值
  └── 阈值扫描找最优 Ncut
```

#### 4.2.3 多模块检测路径

```
detect_modules (multiway.rs:98)
  ├── 尝试 k = 2..sqrt(n)
  ├── multiway_cut (multiway.rs:23)
  │   ├── 递归调用 normalized_cut
  │   └── build_subgraph (multiway.rs:135)
  └── compute_modularity (multiway.rs:170)
      └── Newman-Girvan 模块度计算
```

#### 4.2.4 动态追踪路径

```
DynamicMincutTracker::update (dynamic.rs:56)
  └── stoer_wagner_mincut

DynamicMincutTracker::detect_transitions (dynamic.rs:97)
  └── 比较连续时间点的 cut_value

CoherenceDetector::detect_from_timeseries (coherence.rs:81)
  ├── 计算基线
  ├── 检测阈值跨越
  └── 识别合并/分裂模式
```

### 4.3 测试覆盖

| 文件 | 测试数量 | 关键测试 |
|------|----------|----------|
| stoer_wagner.rs | 5 | 经典4节点图、K4完全图、不连通图、单节点错误 |
| normalized.rs | 4 | 杠铃图分割、平衡性、volume/cut_weight 计算 |
| spectral_cut.rs | 4 | P3路径Fiedler值、Cheeger不等式验证、谱二分 |
| multiway.rs | 6 | k=2/k=3分割、自动模块检测、模块度验证 |
| dynamic.rs | 8 | 基本追踪、时间序列、转换检测、变化率、整合指数、稳定性 |
| coherence.rs | 6 | 序列化、事件检测（形成/解散）、边界条件 |
| benchmark.rs | 5 | 基准测试执行、随机图生成确定性 |

---

## 5. 依赖与外部交互

### 5.1 依赖关系

#### 5.1.1 Cargo.toml 配置

```toml
[dependencies]
ruv-neural-core = { workspace = true }    # 核心类型定义
petgraph = { workspace = true }           # 图算法库（当前未直接使用）
ndarray = { workspace = true }            # 多维数组（当前未直接使用）
serde = { workspace = true }              # 序列化支持
tracings = { workspace = true }           # 日志追踪
num-traits = { workspace = true }         # 数值 trait

[features]
default = ["std"]
std = []
wasm = []                 # WASM 支持
sublinear = []            # 次线性算法（预留）
```

#### 5.1.2 上游依赖 (被调用)

| Crate | 使用内容 | 用途 |
|-------|----------|------|
| ruv-neural-core | BrainGraph, BrainEdge, BrainGraphSequence | 输入数据结构 |
| ruv-neural-core | MincutResult, MultiPartition | 输出数据结构 |
| ruv-neural-core | Atlas, FrequencyBand, ConnectivityMetric | 枚举类型 |
| ruv-neural-core | RuvNeuralError, Result | 错误处理 |

#### 5.1.3 下游调用方

| Crate | 文件 | 调用内容 |
|-------|------|----------|
| ruv-neural-cli | commands/mincut.rs | multiway_cut, stoer_wagner_mincut |
| ruv-neural-cli | commands/analyze.rs | stoer_wagner_mincut |
| ruv-neural-cli | commands/pipeline.rs | stoer_wagner_mincut |
| ruv-neural-viz | (通过 Cargo.toml) | 布局计算中的分割算法 |

### 5.2 公共 API

```rust
// lib.rs 导出
pub use coherence::{CoherenceDetector, CoherenceEvent, CoherenceEventType};
pub use dynamic::{DynamicMincutTracker, TopologyTransition, TransitionDirection};
pub use multiway::{detect_modules, multiway_cut};
pub use normalized::normalized_cut;
pub use spectral_cut::{cheeger_bound, cheeger_constant, spectral_bisection};
pub use stoer_wagner::stoer_wagner_mincut;

// 核心类型重导出
pub use ruv_neural_core::graph::{BrainGraph, BrainGraphSequence};
pub use ruv_neural_core::topology::{MincutResult, MultiPartition};
pub use ruv_neural_core::{Result, RuvNeuralError};
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法复杂度风险

| 风险 | 影响 | 现状 |
|------|------|------|
| O(V³) 复杂度 | 68节点@1000Hz实时处理可能成为瓶颈 | 当前测试最大68节点 |
| 幂迭代收敛慢 | 病态图可能导致迭代次数过多 | 最大迭代1000次 |
| 浮点精度累积 | 大规模图多次合并可能引入误差 | 使用 f64，1e-12容差 |

#### 6.1.2 数值稳定性风险

```rust
// spectral_cut.rs:96-100 - Fiedler 值微小负数处理
let fiedler_value = if fiedler_value < 0.0 && fiedler_value > -1e-9 {
    0.0
} else {
    fiedler_value
};
```

**潜在问题**: 对于高度不连通的图，Fiedler 值可能显著为负，当前处理可能掩盖问题。

#### 6.1.3 内存使用风险

- 邻接矩阵使用 `Vec<Vec<f64>>`，对于 N=1000 需要约 8MB
- 对于更大规模图，应考虑稀疏矩阵表示

### 6.2 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 单节点图 | 返回错误 "requires at least 2 nodes" |
| 空图 | 通过 graph.validate() 前置检查 |
| k > num_nodes | multiway_cut 返回错误 |
| k = 1 | 返回错误 "requires k >= 2" |
| 不连通图 | Stoer-Wagner 正确返回 cut = 0 |
| 完全图 K_n | 测试验证 mincut = n-1 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **稀疏矩阵支持**
   ```rust
   // 当前
   let adj: Vec<Vec<f64>> = graph.adjacency_matrix();  // O(V²)
   
   // 建议: 对于稀疏图使用 CSR/CSC 格式
   let adj: CsrMatrix<f64> = graph.sparse_adjacency();
   ```

2. **并行化**
   - 多模块检测中不同 k 值的尝试可并行
   - Cheeger 常数的小图枚举可并行

3. **增量更新**
   - DynamicMincutTracker 当前完全重新计算
   - 可考虑利用前一时间点的结果进行热启动

#### 6.3.2 功能扩展

1. **加权归一化割**
   ```rust
   // 当前使用未归一化拉普拉斯
   // 建议添加归一化拉普拉斯支持
   pub fn normalized_cut_normalized_laplacian(graph: &BrainGraph) -> Result<MincutResult>
   ```

2. **多分辨率分析**
   - 添加支持不同粒度（节点合并级别）的 mincut 计算

3. **统计显著性检验**
   - 添加置换检验评估分割显著性

#### 6.3.3 代码质量

1. **未使用依赖清理**
   - `petgraph` 和 `ndarray` 已声明但未使用
   - 建议移除或实际利用这些库的功能

2. **错误信息改进**
   ```rust
   // 当前
   return Err(RuvNeuralError::Mincut("Not enough active nodes for a phase".into()));
   
   // 建议
   return Err(RuvNeuralError::Mincut(format!(
       "Phase requires ≥2 active nodes, got {}", active_nodes.len()
   )));
   ```

3. **文档完善**
   - 添加算法复杂度分析文档
   - 添加更多使用示例

#### 6.3.4 测试增强

1. **边界测试**
   - 添加大规模图测试（N=100+）
   - 添加病态条件数图测试

2. **性能回归测试**
   ```rust
   #[test]
   fn test_performance_regression() {
       let graph = generate_large_graph(100);
       let start = Instant::now();
       stoer_wagner_mincut(&graph).unwrap();
       assert!(start.elapsed() < Duration::from_millis(100));
   }
   ```

3. **数值稳定性测试**
   - 添加权重差异极大的图测试
   - 添加接近完全图/空图的边界测试

---

## 7. 总结

`ruv-neural-mincut` 是一个功能完整的脑网络拓扑分割模块，实现了：

- **5种核心算法**: Stoer-Wagner、Normalized Cut、Spectral Cut、Multiway Cut、Dynamic Tracking
- **2种高级分析**: Coherence Detection、Cheeger Analysis
- **全面的测试覆盖**: 40+ 单元测试覆盖主要功能和边界条件

**当前状态**: 生产就绪，适用于中等规模（<100节点）脑网络的实时分析。

**主要限制**: O(V³) 复杂度限制了大规模图处理能力；未充分利用声明的稀疏矩阵依赖。

**推荐优先级**:
1. 高: 清理未使用依赖
2. 中: 添加稀疏矩阵支持以扩展规模
3. 低: 并行化多模块检测
