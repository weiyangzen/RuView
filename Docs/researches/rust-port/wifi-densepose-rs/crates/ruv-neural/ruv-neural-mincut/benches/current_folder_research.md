# ruv-neural-mincut/benches 研究文档

## 研究范围

**目标目录**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/benches`

**研究对象**: `benchmarks.rs` - Criterion 基准测试套件

**相关上下文**: 
- 被测 crate: `ruv-neural-mincut`
- 核心依赖: `ruv-neural-core`
- 父项目: `wifi-densepose-rs` / `ruv-neural` workspace

---

## 1. 场景与职责

### 1.1 定位与用途

`benches/benchmarks.rs` 是 `ruv-neural-mincut` crate 的 **Criterion 基准测试套件**，用于对脑网络拓扑分析中的三种核心最小割算法进行性能测量和回归检测。

该基准测试文件服务于以下场景：

1. **算法性能回归检测**: 在代码变更后验证算法性能未退化
2. **容量规划**: 确定算法在不同图规模下的运行时间特征
3. **算法选型对比**: 比较 Stoer-Wagner、谱二分法和 Cheeger 常数计算的性能差异
4. **CI/CD 集成**: 可在持续集成中自动运行性能测试

### 1.2 被测系统上下文

`ruv-neural-mincut` 是 `ruv-neural` 神经科学计算工作空间的核心组件，负责：

- **脑网络拓扑分割**: 将脑区连接图划分为功能模块
- **动态网络追踪**: 监测脑网络随时间的拓扑演变
- **神经相干性检测**: 识别网络形成、解散、合并、分裂事件

该 crate 在更大的 `wifi-densepose` 项目中服务于 WiFi 信号驱动的姿态估计和神经信号分析流程。

---

## 2. 功能点目的

### 2.1 基准测试覆盖的算法

| 算法 | 功能 | 时间复杂度 | 测试规模 |
|------|------|-----------|---------|
| `stoer_wagner_mincut` | 全局最小割 | O(V³) | 10, 20, 50, 68 节点 |
| `spectral_bisection` | 谱二分法 (Fiedler 向量) | O(V³) 迭代 | 10, 20, 50, 68 节点 |
| `cheeger_constant` | Cheeger 常数 (等周数) | O(2^V) 枚举 (n≤16) | 8, 12, 16 节点 |

### 2.2 各基准测试目的详解

#### 2.2.1 `bench_stoer_wagner`

**目的**: 测量 Stoer-Wagner 全局最小割算法在不同图规模下的性能。

**测试规模选择依据**:
- 10, 20: 小规模测试，验证基础性能
- 50: 中等规模，接近实际应用上限
- 68: 对应 `Atlas::DesikanKilliany68` 标准脑图谱的 68 个皮层区域

**算法特性**: 
- 基于邻接矩阵实现
- 通过 n-1 个 "最小割阶段" 迭代收缩顶点
- 每个阶段使用最大权重贪心策略构建顶点排序

#### 2.2.2 `bench_spectral_bisection`

**目的**: 测量基于 Fiedler 向量的谱图二分法性能。

**算法流程**:
1. 构建图拉普拉斯矩阵 L = D - A
2. 使用幂迭代计算最大特征值
3. 在偏移矩阵 (shift*I - L) 上使用放气技术计算 Fiedler 向量
4. 根据 Fiedler 向量符号进行二分

**数值方法**: 
- 自定义幂迭代实现（无 LAPACK 依赖）
- 收敛阈值: 1e-12
- 最大迭代: 1000 次

#### 2.2.3 `bench_cheeger_constant`

**目的**: 测量 Cheeger 常数（等周数）计算性能。

**规模限制原因**:
- 小图 (n ≤ 16): 使用精确枚举，遍历所有 2^n 个子集
- 大图: 使用谱二分法近似（基于 `spectral_bisection`）

**计算复杂度**: 精确枚举为指数级 O(2^n)，因此限制在 16 节点以内

### 2.3 测试图生成策略

```rust
fn random_graph(num_nodes: usize) -> BrainGraph
```

**生成逻辑**:
1. **连通性保证**: 首先构建一条覆盖所有节点的生成路径 (0-1-2-...-n)
2. **随机边添加**: 以 30% 概率添加额外边，密度约为 O(n²)
3. **权重范围**: 0.1 ~ 2.0 的均匀随机权重
4. **边属性**: 统一使用 `Coherence` 连接度量和 `Alpha` 频段

**设计意图**:
- 确保图连通（最小割非零）
- 模拟真实脑网络的中等密度特征
- 保持测试可重复性（使用 `rand::thread_rng()`）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 基准测试执行流程

```
criterion_main
  └── criterion_group (benches)
        ├── bench_stoer_wagner
        │     └── 对每个 n ∈ [10, 20, 50, 68]:
        │           ├── 生成随机图
        │           └── bench_with_input: 执行 stoer_wagner_mincut
        ├── bench_spectral_bisection
        │     └── 类似流程，调用 spectral_bisection
        └── bench_cheeger_constant
              └── 对每个 n ∈ [8, 12, 16]: 调用 cheeger_constant
```

#### 3.1.2 Stoer-Wagner 算法核心流程

```rust
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult>
```

**数据结构**:
- `w: Vec<Vec<f64>>` - 可变的邻接权重矩阵
- `merged: Vec<Vec<usize>>` - 每个超节点包含的原始节点列表
- `active: Vec<bool>` - 超节点活跃状态标记

**关键步骤**:
1. **初始化**: 构建邻接矩阵，每个节点为独立超节点
2. **n-1 个阶段迭代**:
   - `minimum_cut_phase`: 贪心构建顶点集合 A
   - 记录 "阶段割" (cut_of_the_phase)
   - 合并最后加入 A 的两个顶点
3. **结果构建**: 从最优阶段割恢复两个分区

**时间复杂度分析**:
- 每个阶段: O(V²) 的贪心选择
- 总复杂度: O(V³)
- 空间复杂度: O(V²) 邻接矩阵

#### 3.1.3 谱分解核心流程

```rust
pub fn fiedler_decomposition(graph: &BrainGraph) -> Result<(f64, Vec<f64>)>
```

**数值算法**:

1. **拉普拉斯构建**:
   ```
   L[i][i] = degree(i)
   L[i][j] = -adj[i][j] (i ≠ j)
   ```

2. **最大特征值估计**:
   - 幂迭代 200 次
   - 用于确定偏移量 shift

3. **Fiedler 向量计算**:
   - 在 M = shift*I - L 上进行放气幂迭代
   - 放气: 移除与全1向量的投影分量
   - 收敛判断: |λ_new - λ_old| < 1e-12

### 3.2 关键数据结构

#### 3.2.1 BrainGraph (来自 ruv-neural-core)

```rust
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,
    pub window_duration_s: f64,
    pub atlas: Atlas,
}
```

**关键方法**:
- `adjacency_matrix() -> Vec<Vec<f64>>`: 构建稠密邻接矩阵
- `validate() -> Result<()>`: 边边界、权重有限性、无自环检查

#### 3.2.2 BrainEdge

```rust
pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,
    pub frequency_band: FrequencyBand,
}
```

#### 3.2.3 MincutResult

```rust
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}
```

### 3.3 依赖与外部交互

#### 3.3.1 直接依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `criterion` | 基准测试框架 | 0.5 (workspace) |
| `rand` | 随机图生成 | 0.8 (workspace) |
| `ruv-neural-core` | 核心类型定义 | 0.1.0 (workspace) |

#### 3.3.2 被测 crate 内部模块依赖

```
benches/benchmarks.rs
  ├── ruv_neural_core::brain::Atlas
  ├── ruv_neural_core::graph::{BrainEdge, BrainGraph, ConnectivityMetric}
  ├── ruv_neural_core::signal::FrequencyBand
  └── ruv_neural_mincut::{cheeger_constant, spectral_bisection, stoer_wagner_mincut}
        ├── stoer_wagner::stoer_wagner_mincut
        ├── spectral_cut::{spectral_bisection, cheeger_constant}
        │     └── 依赖: fiedler_decomposition
        └── (内部调用链...)
```

#### 3.3.3 Cargo.toml 配置

```toml
[[bench]]
name = "benchmarks"
harness = false
```

- `harness = false`: 禁用默认测试框架，使用 Criterion 的自定义运行器

---

## 4. 关键代码路径与文件引用

### 4.1 基准测试文件

```
rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/benches/
└── benchmarks.rs          # 本研究目标文件 (105 行)
```

### 4.2 被测 crate 源文件

```
rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/src/
├── lib.rs                 # 模块导出、公共 API (39 行)
├── stoer_wagner.rs        # Stoer-Wagner 算法实现 (361 行)
├── spectral_cut.rs        # 谱方法、Fiedler 向量、Cheeger 常数 (446 行)
├── normalized.rs          # 归一化割 (Shi-Malik) (267 行)
├── multiway.rs            # 多路分割、模块检测 (370 行)
├── dynamic.rs             # 动态最小割追踪 (410 行)
├── coherence.rs           # 神经相干性检测 (315 行)
└── benchmark.rs           # 性能测试工具 (186 行)
```

### 4.3 核心依赖文件

```
rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/
├── lib.rs                 # 核心 crate 根 (646 行)
├── graph.rs               # BrainGraph、BrainEdge 定义 (171 行)
├── topology.rs            # MincutResult、MultiPartition (110 行)
├── brain.rs               # Atlas、BrainRegion 定义 (103 行)
├── signal.rs              # FrequencyBand 定义 (157 行)
├── error.rs               # RuvNeuralError、Result (1210 行)
└── ...
```

### 4.4 关键代码引用

#### 4.4.1 基准测试中的图生成

**文件**: `benches/benchmarks.rs:20-57`

```rust
fn random_graph(num_nodes: usize) -> BrainGraph {
    let mut rng = rand::thread_rng();
    let mut edges = Vec::new();

    // Spanning path to guarantee connectivity
    for i in 0..(num_nodes - 1) {
        edges.push(BrainEdge {
            source: i,
            target: i + 1,
            weight: rng.gen_range(0.1..2.0),
            metric: ConnectivityMetric::Coherence,
            frequency_band: FrequencyBand::Alpha,
        });
    }

    // Additional random edges (~30% density)
    for i in 0..num_nodes {
        for j in (i + 2)..num_nodes {
            if rng.gen_bool(0.3) {
                edges.push(BrainEdge { ... });
            }
        }
    }
    ...
}
```

#### 4.4.2 Stoer-Wagner 核心实现

**文件**: `src/stoer_wagner.rs:20-84`

关键函数:
- `stoer_wagner_mincut`: 主入口
- `minimum_cut_phase`: 单阶段最小割计算 (line 104-170)
- `merge_vertices`: 顶点合并 (line 174-197)

#### 4.4.3 谱分解实现

**文件**: `src/spectral_cut.rs:20-103`

关键函数:
- `fiedler_decomposition`: Fiedler 向量计算
- `largest_eigenvalue`: 幂迭代求最大特征值 (line 268-291)
- `deflate`: 放气去相关 (line 294-299)

#### 4.4.4 Cheeger 常数实现

**文件**: `src/spectral_cut.rs:162-235`

```rust
pub fn cheeger_constant(graph: &BrainGraph) -> Result<f64> {
    let n = graph.num_nodes;
    if n <= 16 {
        // 精确枚举: O(2^n)
        let total = 1u32 << n;
        for mask in 1..total { ... }
    } else {
        // 谱近似
        let result = spectral_bisection(graph)?;
        ...
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

#### 5.1.1 Cargo.toml 完整配置

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/Cargo.toml`

```toml
[package]
name = "ruv-neural-mincut"
description = "rUv Neural — Dynamic minimum cut analysis for brain network topology detection"
version.workspace = true
edition.workspace = true
authors.workspace = true
license.workspace = true

[features]
default = ["std"]
std = []
wasm = []
sublinear = []  # Sublinear mincut algorithms

[dependencies]
ruv-neural-core = { workspace = true }
petgraph = { workspace = true }
ndarray = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
tracing = { workspace = true }
num-traits = { workspace = true }

[dev-dependencies]
approx = { workspace = true }
rand = { workspace = true }
criterion = { workspace = true }

[[bench]]
name = "benchmarks"
harness = false
```

#### 5.1.2 Workspace 依赖版本

**文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/Cargo.toml`

```toml
[workspace.dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
rand = "0.8"
ruv-neural-core = { version = "0.1.0", path = "ruv-neural-core" }
```

### 5.2 运行时数据流

#### 5.2.1 基准测试调用链

```
Criterion CLI
  └── cargo bench
        └── benchmarks.rs
              ├── random_graph() 
              │     └── rand::thread_rng()
              ├── stoer_wagner_mincut()
              │     ├── BrainGraph::adjacency_matrix()
              │     ├── minimum_cut_phase() [n-1 次]
              │     └── find_cut_edges()
              ├── spectral_bisection()
              │     └── fiedler_decomposition()
              │           ├── largest_eigenvalue()
              │           └── 幂迭代循环
              └── cheeger_constant()
                    ├── 精确枚举 (n≤16) 或
                    └── spectral_bisection() (n>16)
```

### 5.3 跨 crate 接口

#### 5.3.1 输入接口 (来自 core)

| 类型 | 来源 | 用途 |
|------|------|------|
| `BrainGraph` | `ruv_neural_core::graph` | 算法输入图结构 |
| `BrainEdge` | `ruv_neural_core::graph` | 边定义 |
| `ConnectivityMetric` | `ruv_neural_core::graph` | 连接度类型枚举 |
| `FrequencyBand` | `ruv_neural_core::signal` | 频段枚举 |
| `Atlas` | `ruv_neural_core::brain` | 脑图谱类型 |

#### 5.3.2 输出接口 (到 core)

| 类型 | 目标 | 用途 |
|------|------|------|
| `MincutResult` | `ruv_neural_core::topology` | 最小割结果 |
| `RuvNeuralError` | `ruv_neural_core::error` | 错误类型 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 算法复杂度风险

| 算法 | 问题 | 影响 |
|------|------|------|
| Stoer-Wagner | O(V³) 复杂度 | 68 节点约 314k 操作，可接受；但 1000 节点将达 1e9 操作 |
| 谱二分法 | 幂迭代收敛不确定 | 病态图可能导致迭代次数超限 |
| Cheeger (精确) | O(2^V) 指数级 | 限制在 16 节点是正确决策，但无警告日志 |

#### 6.1.2 数值稳定性风险

**文件**: `src/spectral_cut.rs:86-100`

```rust
if (eigenvalue - prev_eigenvalue).abs() < 1e-12 {
    break;
}
```

- 硬编码收敛阈值 1e-12 可能过于严格或宽松
- 未处理幂迭代不收敛的情况

#### 6.1.3 随机性风险

**文件**: `benches/benchmarks.rs:21`

```rust
let mut rng = rand::thread_rng();
```

- 使用非确定性随机种子
- 不同运行可能产生不同图结构，导致基准测试结果不可比较

### 6.2 边界条件

#### 6.2.1 已处理的边界

| 边界 | 处理方式 |
|------|----------|
| n < 2 | 返回 `RuvNeuralError::Mincut` |
| 非连通图 | 正确处理（mincut = 0） |
| 空分区 | 退化处理：强制第一个节点到 A |
| 权重非有限 | `BrainGraph::validate()` 检查 |

#### 6.2.2 未处理的边界

- **浮点精度累积**: 多次合并后的权重累积误差未评估
- **内存限制**: 大图的邻接矩阵 O(V²) 内存使用无上限检查
- **迭代超时**: 幂迭代无最大 wall-clock 时间限制

### 6.3 改进建议

#### 6.3.1 基准测试改进

1. **确定性随机种子**

```rust
// 建议修改
use rand::SeedableRng;
use rand::rngs::StdRng;

fn random_graph(num_nodes: usize, seed: u64) -> BrainGraph {
    let mut rng = StdRng::seed_from_u64(seed);
    // ...
}
```

2. **增加图密度参数测试**

```rust
// 当前固定 30% 密度，建议参数化
for &density in &[0.1, 0.3, 0.5, 0.7] {
    // 测试不同密度下的性能
}
```

3. **添加内存使用基准**

```rust
// 使用 criterion 的 throughput 或自定义测量
group.throughput(Throughput::Elements(n as u64));
```

#### 6.3.2 算法实现改进

1. **稀疏矩阵优化**

当前使用稠密邻接矩阵 `Vec<Vec<f64>>`，对于稀疏图（实际脑网络通常稀疏）效率低下。建议:

```rust
// 考虑使用 CSR/CSC 格式或 petgraph 的图结构
use petgraph::graph::UnGraph;
```

2. **并行化**

```rust
// Stoer-Wagner 的 phase 计算可并行
// 谱方法的矩阵-向量乘法可并行
```

3. **收敛监控**

```rust
// 添加迭代次数监控和日志
tracing::debug!("Fiedler computation converged after {} iterations", iter);
```

#### 6.3.3 功能扩展建议

1. **增量/动态算法**: 当前每次重新计算，可考虑动态图算法
2. **GPU 加速**: 矩阵运算可 offload 到 GPU
3. **近似算法**: 对于超大规模图，提供基于采样的近似算法

### 6.4 测试覆盖建议

当前基准测试仅覆盖 "happy path"，建议增加:

1. **最坏情况图**: 完全图、星形图、路径图
2. **病态数值**: 权重差异极大的图
3. **内存压力测试**: 大图的内存使用基准

---

## 7. 总结

`ruv-neural-mincut/benches/benchmarks.rs` 是一个针对脑网络最小割算法的 Criterion 基准测试套件，覆盖三种核心算法：Stoer-Wagner 全局最小割、谱二分法和 Cheeger 常数计算。

**关键发现**:

1. **算法选择合理**: 针对 68 节点标准脑图谱的 O(V³) 算法在可接受性能范围内
2. **测试覆盖充分**: 三种算法、多规模测试，覆盖主要使用场景
3. **实现质量良好**: 代码结构清晰，有充分的单元测试配套

**主要风险**:

1. 随机图生成非确定性影响基准可比性
2. 幂迭代收敛条件硬编码，缺乏自适应机制
3. 稠密矩阵表示对稀疏图效率不高

**改进优先级**:

1. 高: 添加确定性随机种子
2. 中: 评估稀疏矩阵表示的收益
3. 低: 添加 GPU 加速支持

---

*研究执行者*: kimi (k2p5)  
*研究时间*: 2026-04-05  
*代码版本*: 基于仓库当前 HEAD
