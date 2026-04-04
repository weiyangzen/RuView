# Research: `benchmarks.rs` - Criterion Performance Benchmarks for ruv-neural-mincut

**Target File:** `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/benches/benchmarks.rs`  
**Crate:** `ruv-neural-mincut`  
**Executor:** kimi  
**Model:** k2p5  
**Date:** 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`benchmarks.rs` 是 `ruv-neural-mincut` crate 的 **Criterion.rs 基准测试入口文件**，负责使用业界标准的 Criterion 库对 crate 提供的核心图割算法进行性能测量和回归检测。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **性能基准测量** | 使用 Criterion 框架测量三种核心图割算法的执行时间 |
| **可扩展性测试** | 测试算法在不同规模图（10/20/50/68 节点）下的性能表现 |
| **回归检测** | 通过 Criterion 的统计采样和比较功能检测性能退化 |
| **黑箱优化** | 使用 `black_box` 防止编译器优化消除被测代码 |

### 1.3 测试场景

该基准测试服务于 **脑网络拓扑分析** 场景：
- **输入**: 模拟的脑区连接图（BrainGraph），节点代表脑区，边代表功能连接强度
- **规模**: 覆盖标准脑图谱（Desikan-Killiany 68 区）及更小规模的测试图
- **目标**: 确保实时或近实时处理脑电/核磁数据时的算法性能达标

---

## 2. 功能点目的

### 2.1 基准测试的算法

| 基准函数 | 被测算法 | 算法复杂度 | 测试规模 | 核心用途 |
|----------|----------|-----------|----------|----------|
| `bench_stoer_wagner` | Stoer-Wagner 全局最小割 | O(V³) | 10, 20, 50, 68 节点 | 脑网络整合-分离分析 |
| `bench_spectral_bisection` | 谱二分（Fiedler 向量） | O(V³) 迭代 | 10, 20, 50, 68 节点 | 脑区模块化检测 |
| `bench_cheeger_constant` | Cheeger 常数（等周数） | O(2^V) 枚举 | 8, 12, 16 节点 | 图连通性量化 |

### 2.2 各算法功能详解

#### 2.2.1 Stoer-Wagner 全局最小割

**算法原理**: 
- 基于 **minimum cut phase** 的迭代收缩算法
- 每轮 phase 通过贪心策略找到最紧密连接的顶点集合
- 合并最后加入的两个顶点，记录该 phase 的割值
- 经过 n-1 个 phase 后返回全局最小割

**在脑网络中的意义**:
- 最小割值反映脑网络将两个大功能区分离所需的最小"代价"
- 割值越小表示脑区之间的功能整合越强
- 用于检测认知状态转换时的网络拓扑变化

#### 2.2.2 谱二分 (Spectral Bisection)

**算法原理**:
- 构建图拉普拉斯矩阵 L = D - A（度矩阵 - 邻接矩阵）
- 计算 Fiedler 向量（第二小特征值对应的特征向量）
- 根据 Fiedler 向量分量的正负将图二分

**关键技术实现**:
- 使用 **幂迭代 + 收缩 (deflation)** 计算特征值/向量
- 通过 `lambda_max * I - L` 移位将第二小特征值转换为最大特征值问题
- 迭代收敛阈值：1e-12

**在脑网络中的意义**:
- Fiedler 值（代数连通度）反映脑网络的整体同步能力
- 谱二分结果用于识别功能上相对独立的脑区模块

#### 2.2.3 Cheeger 常数

**算法原理**:
- 等周数 h(G) = min_{S} cut(S, V\\S) / vol(S)，其中 |S| ≤ |V|/2
- 对小图（n ≤ 16）使用精确枚举（2^n 子集）
- 对大图使用谱二分结果的近似值

**在脑网络中的意义**:
- Cheeger 常数量化脑网络的"瓶颈"程度
- 与 Fiedler 值通过 Cheeger 不等式关联：λ₂/2 ≤ h(G) ≤ √(2λ₂)

---

## 3. 具体技术实现

### 3.1 测试图生成 (`random_graph`)

```rust
fn random_graph(num_nodes: usize) -> BrainGraph
```

**生成策略**:
1. **生成树保证连通性**: 首先构建一条覆盖所有节点的路径（0-1-2-...-n-1），确保图是连通的
2. **随机边增加密度**: 以 30% 概率添加额外边，权重范围 [0.1, 2.0]
3. **固定连接度量**: 使用 `Coherence` 作为连接度量，`Alpha` 频段（8-13 Hz，静息/抑制状态）

**数据结构设计**:
```rust
BrainGraph {
    num_nodes: usize,           // 节点数
    edges: Vec<BrainEdge>,      // 边列表
    timestamp: f64,             // 时间戳
    window_duration_s: f64,     // 窗口持续时间
    atlas: Atlas::Custom(n),    // 自定义图谱
}

BrainEdge {
    source: usize,              // 源节点
    target: usize,              // 目标节点
    weight: f64,                // 连接权重
    metric: ConnectivityMetric, // 连接度量类型
    frequency_band: FrequencyBand, // 频段
}
```

### 3.2 Criterion 基准配置

```rust
criterion_group!(benches, bench_stoer_wagner, bench_spectral_bisection, bench_cheeger_constant);
criterion_main!(benches);
```

**关键配置**:
- 使用 `BenchmarkId::new("nodes", n)` 为不同规模创建独立基准ID
- 使用 `black_box(graph)` 防止编译器优化消除被测函数
- 每个基准使用独立的 `benchmark_group` 便于结果分组查看

### 3.3 被测函数的调用链

```
benchmarks.rs
├── stoer_wagner_mincut(graph) -> Result<MincutResult>
│   └── src/stoer_wagner.rs:20-84
│       ├── graph.adjacency_matrix() -> Vec<Vec<f64>>
│       ├── minimum_cut_phase() [n-1 次迭代]
│       └── merge_vertices()
│
├── spectral_bisection(graph) -> Result<MincutResult>
│   └── src/spectral_cut.rs:110-153
│       └── fiedler_decomposition(graph) -> (f64, Vec<f64>)
│           ├── graph.adjacency_matrix()
│           ├── largest_eigenvalue() [幂迭代]
│           └── 幂迭代计算 Fiedler 向量 [max 1000 次迭代]
│
└── cheeger_constant(graph) -> Result<f64>
    └── src/spectral_cut.rs:162-235
        ├── 小图 (n ≤ 16): 精确枚举 2^n 子集
        └── 大图: 调用 spectral_bisection 近似
```

### 3.4 核心数据结构

#### 3.4.1 MincutResult (割结果)

```rust
// src/topology.rs:6-18
pub struct MincutResult {
    pub cut_value: f64,                    // 割值
    pub partition_a: Vec<usize>,           // 分区 A 的节点
    pub partition_b: Vec<usize>,           // 分区 B 的节点
    pub cut_edges: Vec<(usize, usize, f64)>, // 跨割边
    pub timestamp: f64,                    // 时间戳
}
```

#### 3.4.2 邻接矩阵构建

```rust
// src/graph.rs:92-102
pub fn adjacency_matrix(&self) -> Vec<Vec<f64>> {
    let n = self.num_nodes;
    let mut mat = vec![vec![0.0; n]; n];
    for edge in &self.edges {
        if edge.source < n && edge.target < n {
            mat[edge.source][edge.target] = edge.weight;
            mat[edge.target][edge.source] = edge.weight; // 无向图
        }
    }
    mat
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 完整依赖图

```
benches/benchmarks.rs
├── 外部依赖
│   ├── criterion::{black_box, criterion_group, criterion_main, BenchmarkId, Criterion}
│   └── rand::Rng
│
├── ruv_neural_core (workspace 依赖)
│   ├── brain::Atlas
│   ├── graph::{BrainEdge, BrainGraph, ConnectivityMetric}
│   └── signal::FrequencyBand
│
└── ruv_neural_mincut (当前 crate)
    ├── stoer_wagner_mincut
    ├── spectral_bisection
    └── cheeger_constant
```

### 4.2 关键文件路径

| 文件 | 用途 | 关键行号 |
|------|------|----------|
| `benches/benchmarks.rs` | 基准测试入口 | 1-105 |
| `src/lib.rs` | 模块导出和公共 API | 1-39 |
| `src/stoer_wagner.rs` | Stoer-Wagner 算法实现 | 1-361 |
| `src/spectral_cut.rs` | 谱方法和 Cheeger 常数 | 1-446 |
| `src/normalized.rs` | 归一化割 (Shi-Malik) | 1-267 |
| `src/dynamic.rs` | 动态割追踪器 | 1-410 |
| `src/coherence.rs` | 相干性事件检测 | 1-315 |
| `src/multiway.rs` | 多路割和模块检测 | 1-370 |
| `src/benchmark.rs` | 内部基准工具 | 1-186 |
| `Cargo.toml` | 依赖配置和 bench 定义 | 1-31 |

### 4.3 算法实现关键代码段

#### Stoer-Wagner 核心 Phase

```rust
// src/stoer_wagner.rs:104-170
fn minimum_cut_phase(
    w: &[Vec<f64>],      // 权重矩阵
    active: &[bool],     // 活跃节点标记
    merged: &[Vec<usize>], // 合并历史
) -> Result<PhaseResult> {
    // key[v] = v 到当前集合 A 的总连接权重
    let mut key: Vec<f64> = vec![0.0; n];
    let mut in_a: Vec<bool> = vec![false; n];
    
    // 贪心扩展集合 A
    for iteration in 0..active_nodes.len() {
        // 选择连接到 A 最紧密的节点
        let best_node = argmax_{v not in A} key[v];
        in_a[best_node] = true;
        
        // 更新所有节点的 key 值
        for &v in &active_nodes {
            if !in_a[v] {
                key[v] += w[best_node][v];
            }
        }
    }
    
    // 最后加入的节点的 key 值即为该 phase 的割值
    Ok(PhaseResult {
        cut_of_the_phase: key[last],
        second_last,
        last,
        last_merged_group: merged[last].clone(),
    })
}
```

#### Fiedler 向量计算

```rust
// src/spectral_cut.rs:20-103
pub fn fiedler_decomposition(graph: &BrainGraph) -> Result<(f64, Vec<f64>)> {
    // 构建拉普拉斯矩阵 L = D - A
    let mut laplacian = vec![vec![0.0; n]; n];
    for i in 0..n {
        let degree: f64 = adj[i].iter().sum();
        laplacian[i][i] = degree;
        for j in 0..n {
            laplacian[i][j] -= adj[i][j];
        }
    }
    
    // 移位: M = shift * I - L，使第二小特征值变为最大特征值
    let shift = lambda_max + 0.01;
    
    // 幂迭代，同时收缩掉常数特征向量
    let ones: Vec<f64> = vec![1.0 / (n as f64).sqrt(); n];
    let mut v: Vec<f64> = /* 随机初始化 */;
    deflate(&mut v, &ones);  // 确保与 ones 正交
    
    for _ in 0..max_iter {
        // w = M * v = shift * v - L * v
        let mut w = vec![0.0; n];
        for i in 0..n {
            w[i] = shift * v[i] - lv[i];
        }
        deflate(&mut w, &ones);
        normalize(&mut w);
        v = w;
        
        if converged { break; }
    }
    
    Ok((shift - eigenvalue, v))  // Fiedler 值和向量
}
```

#### Cheeger 常数精确计算

```rust
// src/spectral_cut.rs:171-210 (小图分支)
if n <= 16 {
    let total = 1u32 << n;  // 2^n 个子集
    for mask in 1..total {
        let size = mask.count_ones() as usize;
        if size > n / 2 { continue; }  // 只考虑 |S| <= |V|/2
        
        // 计算 vol(S) 和 cut(S, V\\S)
        let mut vol_s = 0.0;
        let mut cut_s = 0.0;
        for i in 0..n {
            if mask & (1 << i) != 0 {
                vol_s += degrees[i];
                for j in 0..n {
                    if mask & (1 << j) == 0 {
                        cut_s += adj[i][j];
                    }
                }
            }
        }
        
        let h = cut_s / vol_s;
        best_h = best_h.min(h);
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 配置

```toml
[package]
name = "ruv-neural-mincut"
description = "rUv Neural — Dynamic minimum cut analysis for brain network topology detection"

[features]
default = ["std"]
std = []
wasm = []
sublinear = []  # Sublinear mincut algorithms

[dependencies]
ruv-neural-core = { workspace = true }
petgraph = { workspace = true }      # 未在基准中直接使用
ndarray = { workspace = true }       # 未在基准中直接使用
serde = { workspace = true }
serde_json = { workspace = true }
tracing = { workspace = true }
num-traits = { workspace = true }

[dev-dependencies]
approx = { workspace = true }
rand = { workspace = true }          # 测试图生成
criterion = { workspace = true }     # 基准测试框架

[[bench]]
name = "benchmarks"
harness = false  # 禁用默认测试 harness，使用 Criterion
```

### 5.2 外部 Crate 依赖

| Crate | 用途 | 版本来源 |
|-------|------|----------|
| `criterion` | 统计基准测试框架 | workspace |
| `rand` | 随机测试图生成 | workspace |
| `ruv-neural-core` | 核心类型定义（BrainGraph, MincutResult 等） | workspace |

### 5.3 ruv-neural-core 提供的类型

```rust
// 从 ruv_neural_core 导入的类型
use ruv_neural_core::brain::Atlas;                    // 脑图谱枚举
use ruv_neural_core::graph::{BrainEdge, BrainGraph, ConnectivityMetric};
use ruv_neural_core::signal::FrequencyBand;           // 频段定义
use ruv_neural_core::topology::MincutResult;          // 割结果结构
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险与边界

#### 6.1.1 算法复杂度风险

| 算法 | 复杂度 | 68 节点理论操作数 | 风险等级 |
|------|--------|------------------|----------|
| Stoer-Wagner | O(V³) | ~314K | 低 |
| 谱二分 | O(V³) 迭代 | ~314K × 迭代次数 | 中 |
| Cheeger (精确) | O(2^V) | 2.9e20 (不可行) | **高** |

**关键边界**: Cheeger 常数在 n > 16 时自动切换到近似模式，避免指数爆炸。

#### 6.1.2 数值稳定性风险

1. **Fiedler 值计算**: 
   - 幂迭代收敛阈值 1e-12 可能过于严格，导致小图上过度迭代
   - 移位参数 `lambda_max + 0.01` 是启发式选择，可能在病态矩阵上失效

2. **浮点比较**:
   - 多个位置使用 `abs() < 1e-9` 进行浮点相等判断，可能不适用于所有输入规模

#### 6.1.3 测试覆盖边界

1. **图结构单一**: 
   - `random_graph` 只生成一种类型的随机图（路径+30%随机边）
   - 缺乏对真实脑网络拓扑（小世界、无标度）的模拟

2. **权重分布固定**: 
   - 权重范围固定 [0.1, 2.0]，未测试极端权重比

3. **规模跳跃**:
   - Stoer-Wagner 和谱二分从 50 直接跳到 68，缺少中间点

### 6.2 改进建议

#### 6.2.1 基准测试改进

```rust
// 建议：添加更多图类型
fn small_world_graph(num_nodes: usize, k: usize, beta: f64) -> BrainGraph {
    // Watts-Strogatz 小世界网络，更接近真实脑网络
}

fn scale_free_graph(num_nodes: usize, m: usize) -> BrainGraph {
    // Barabási-Albert 无标度网络
}

// 建议：添加内存分配基准
fn bench_stoer_wagner_allocations(c: &mut Criterion) {
    // 使用 criterion::async_executor 或自定义测量
}
```

#### 6.2.2 算法优化建议

| 优化点 | 当前实现 | 建议改进 | 预期收益 |
|--------|----------|----------|----------|
| 邻接矩阵 | Vec<Vec<f64>> | 压缩稀疏行 (CSR) | 稀疏图 10x+ 内存节省 |
| Stoer-Wagner | O(V³) 通用 | Stoer-Wagner + Padberg-Rinaldi 启发式 | 实际图 2-5x 加速 |
| 特征值计算 | 纯 Rust 幂迭代 | 可选 LAPACK/ARPACK 后端 | 10-100x 加速 |
| 并行化 | 无 | 多 phase 并行探索 | 多核线性加速 |

#### 6.2.3 代码质量改进

1. **错误处理增强**:
```rust
// 当前：简单的错误消息
return Err(RuvNeuralError::Mincut("Need at least 2 nodes".into()));

// 建议：结构化错误
return Err(RuvNeuralError::Mincut {
    algorithm: "spectral_bisection",
    requirement: "num_nodes >= 2",
    actual: n,
});
```

2. **常量提取**:
```rust
// 建议：将魔法数字提取为常量
const CHEEGER_EXACT_LIMIT: usize = 16;
const FIEDLER_MAX_ITER: usize = 1000;
const FIEDLER_CONVERGENCE_THRESHOLD: f64 = 1e-12;
const RANDOM_GRAPH_EXTRA_EDGE_PROBABILITY: f64 = 0.3;
```

3. **文档和示例**:
```rust
/// # Example
/// ```
/// use ruv_neural_mincut::stoer_wagner_mincut;
/// let graph = create_test_graph();
/// let result = stoer_wagner_mincut(&graph).unwrap();
/// assert!(result.cut_value > 0.0);
/// ```
```

#### 6.2.4 测试增强建议

```rust
// 建议：添加属性测试 (property-based testing)
#[cfg(test)]
mod proptest {
    use proptest::prelude::*;
    
    proptest! {
        #[test]
        fn mincut_is_upper_bound(graph in random_graph_strategy()) {
            // 任意割的值都应 >= 最小割
        }
        
        #[test]
        fn cheeger_bounds_hold(graph in small_graph_strategy()) {
            // Cheeger 不等式: lambda_2 / 2 <= h(G) <= sqrt(2 * lambda_2)
        }
    }
}
```

### 6.3 性能基准预期

基于算法复杂度分析，预期在典型硬件上的性能：

| 算法 | 10 节点 | 20 节点 | 50 节点 | 68 节点 |
|------|---------|---------|---------|---------|
| Stoer-Wagner | < 1ms | < 5ms | < 50ms | < 100ms |
| 谱二分 | < 5ms | < 20ms | < 200ms | < 500ms |
| Cheeger (精确) | < 1ms | < 10ms | N/A (n>16) | N/A |

---

## 7. 总结

`benchmarks.rs` 是 `ruv-neural-mincut` crate 的性能验证入口，通过 Criterion 框架对三种核心图割算法进行标准化基准测试。该文件：

1. **正确性**: 使用 `black_box` 防止编译器优化，确保测量的是真实运行时性能
2. **覆盖性**: 测试了从 8 到 68 节点的多种图规模，覆盖典型脑图谱大小
3. **局限性**: 测试图结构单一，缺乏对真实脑网络拓扑的模拟；Cheeger 常数的大图近似模式缺乏精度验证

建议优先改进的方向：
1. 增加更多真实脑网络拓扑的测试用例
2. 为谱方法添加 LAPACK/ARPACK 可选后端以提升大规模图性能
3. 添加内存分配基准和并发基准
