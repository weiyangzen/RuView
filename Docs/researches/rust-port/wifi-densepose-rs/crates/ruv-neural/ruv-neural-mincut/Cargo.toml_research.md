# ruv-neural-mincut Cargo.toml 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-mincut/Cargo.toml`  
**研究范围**: 代码、配置、测试、依赖关系及实现上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位

`ruv-neural-mincut` 是 rUv Neural 大脑拓扑分析系统的核心算法 crate，专注于**脑网络最小割分析**。它位于神经信号处理流水线的图分析阶段，负责从脑连接图中提取拓扑特征。

### 1.2 核心职责

| 职责领域 | 具体功能 |
|---------|---------|
| **全局最小割计算** | 使用 Stoer-Wagner 算法计算脑连接图的全局最小割 |
| **谱分割** | 基于 Fiedler 向量的谱二分法和归一化割 (Shi-Malik) |
| **多路分割** | 递归归一化割实现 k-模块检测 |
| **动态追踪** | 时序图序列上的最小割演化追踪 |
| **相干性检测** | 检测网络形成、解散、合并、分裂事件 |
| **拓扑度量** | Cheeger 常数、Cheeger 不等式边界计算 |

### 1.3 在系统中的位置

```
传感器数据 → 信号处理 → 图构建 → [最小割分析] → 嵌入 → 解码 → 认知状态
                                    ↑
                              ruv-neural-mincut
```

### 1.4 调用方

- **ruv-neural-cli**: CLI 工具通过 `info` 命令展示 mincut 功能可用性
- **ruv-neural-embed**: 拓扑嵌入 crate 依赖 mincut 结果生成特征向量
- **witness 系统**: 能力证明系统验证 mincut 算法通过测试

---

## 2. 功能点目的

### 2.1 算法模块功能矩阵

| 模块文件 | 功能 | 算法复杂度 |  neuroscience 应用 |
|---------|------|-----------|-------------------|
| `stoer_wagner.rs` | 全局最小割 | O(V³) | 检测脑网络最弱连接点 |
| `normalized.rs` | 归一化割 | O(V³) 谱方法 | 平衡分割脑功能区 |
| `spectral_cut.rs` | 谱二分法 | O(V³) 幂迭代 | 基于代数连通性的分割 |
| `multiway.rs` | 多路割 | O(k·V³) | 多模块脑网络检测 |
| `dynamic.rs` | 动态追踪 | O(T·V³) | 脑状态转换监测 |
| `coherence.rs` | 相干性检测 | O(T) | 网络形成/解散事件 |
| `benchmark.rs` | 性能基准 | - | 算法性能评估 |

### 2.2 特征标志 (Features)

```toml
[features]
default = ["std"]
std = []           # 标准库支持
wasm = []          # WebAssembly 目标支持 (no_std)
sublinear = []     # 亚线性 mincut 算法 (预留)
```

- `std`: 启用标准库依赖，默认开启
- `wasm`: 为 wasm32-unknown-unknown 目标编译时启用，移除 std 依赖
- `sublinear`: 预留特性，用于未来实现亚线性时间复杂度的近似 mincut 算法

---

## 3. 具体技术实现

### 3.1 Stoer-Wagner 算法实现

**文件**: `src/stoer_wagner.rs` (361 行)

**核心流程**:
```rust
pub fn stoer_wagner_mincut(graph: &BrainGraph) -> Result<MincutResult> {
    // 1. 构建邻接矩阵
    let adj = graph.adjacency_matrix();
    let mut w: Vec<Vec<f64>> = adj;  // 可修改的权重矩阵
    
    // 2. 初始化超节点追踪
    let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();
    let mut active: Vec<bool> = vec![true; n];
    
    // 3. 执行 n-1 个 mincut phase
    for _ in 0..(n - 1) {
        let phase_result = minimum_cut_phase(&w, &active, &merged)?;
        
        // 更新最优割
        if phase_result.cut_of_the_phase < best_cut_value {
            best_cut_value = phase_result.cut_of_the_phase;
            best_partition = phase_result.last_merged_group.clone();
        }
        
        // 合并最后两个顶点
        merge_vertices(&mut w, &mut merged, &mut active, 
                      phase_result.second_last, phase_result.last);
    }
    
    // 4. 构建分区结果
    Ok(MincutResult { ... })
}
```

**关键数据结构**:
- `PhaseResult`: 单阶段结果，包含割值、最后合并的两个顶点索引
- 邻接矩阵表示: `Vec<Vec<f64>>`，支持动态合并操作
- 超节点追踪: `Vec<Vec<usize>>` 记录每个超节点包含的原始节点

### 3.2 谱方法实现

**文件**: `src/spectral_cut.rs` (446 行)

**Fiedler 分解** (幂迭代法):
```rust
pub fn fiedler_decomposition(graph: &BrainGraph) -> Result<(f64, Vec<f64>)> {
    // 1. 构建拉普拉斯矩阵 L = D - A
    let mut laplacian = vec![vec![0.0; n]; n];
    for i in 0..n {
        laplacian[i][i] = degree[i];
        for j in 0..n {
            laplacian[i][j] -= adj[i][j];
        }
    }
    
    // 2. 使用移位的幂迭代求第二小特征值
    let lambda_max = largest_eigenvalue(&laplacian, n, 200);
    let shift = lambda_max + 0.01;
    
    // 3. 对 (shift*I - L) 进行幂迭代， deflate 常数特征向量
    let mut v: Vec<f64> = ...; // 随机初始向量
    deflate(&mut v, &ones);     // 移除常数分量
    normalize(&mut v);
    
    // 4. 迭代至收敛
    for _ in 0..max_iter {
        // w = (shift*I - L) * v
        // deflate & normalize
        // 检查收敛
    }
    
    Ok((fiedler_value, fiedler_vector))
}
```

**Cheeger 常数** (精确/近似):
- 小图 (n ≤ 16): 穷举所有子集，精确计算
- 大图 (n > 16): 使用 Fiedler 向量分区近似

### 3.3 归一化割实现

**文件**: `src/normalized.rs` (267 行)

**阈值扫描策略**:
```rust
// 按 Fiedler 值排序节点
let mut sorted_indices: Vec<usize> = (0..n).collect();
sorted_indices.sort_by(|&a, &b| fiedler_vec[a].partial_cmp(&fiedler_vec[b]).unwrap());

// 增量计算割和体积
for split in 0..(n - 1) {
    let node = sorted_indices[split];
    in_a[node] = true;
    vol_a += degrees[node];
    
    // 增量更新割值
    for j in 0..n {
        if adj[node][j] > 0.0 {
            if in_a[j] { cut_val -= adj[node][j]; }
            else { cut_val += adj[node][j]; }
        }
    }
    
    // 计算 Ncut = cut/vol_a + cut/vol_b
    let ncut = cut_val / vol_a + cut_val / vol_b;
    if ncut < best_ncut { ... }
}
```

### 3.4 动态追踪实现

**文件**: `src/dynamic.rs` (410 行)

**核心结构**:
```rust
pub struct DynamicMincutTracker {
    history: Vec<MincutResult>,      // 历史割结果
    timestamps: Vec<f64>,            // 对应时间戳
    baseline: Option<f64>,           // 基线割值
}
```

**拓扑转换检测**:
```rust
pub fn detect_transitions(&self, threshold: f64) -> Vec<TopologyTransition> {
    let baseline = self.baseline.unwrap_or(mean_mincut);
    let change_threshold = threshold * baseline;
    
    for i in 1..self.history.len() {
        let delta = after - before;
        if delta.abs() > change_threshold {
            let direction = if delta < 0.0 { 
                TransitionDirection::Integration  // 整合事件
            } else { 
                TransitionDirection::Segregation  // 分离事件
            };
            transitions.push(TopologyTransition { ... });
        }
    }
}
```

**整合指数**:
```
I(t) = 1.0 - mincut(t) / max_mincut
```

**分区稳定性** (Jaccard 相似度):
```rust
fn jaccard_similarity(a: &HashSet<usize>, b: &HashSet<usize>) -> f64 {
    intersection / union
}
```

### 3.5 相干性检测实现

**文件**: `src/coherence.rs` (315 行)

**事件类型**:
```rust
pub enum CoherenceEventType {
    NetworkFormation,    // 网络形成 (整合)
    NetworkDissolution,  // 网络解散 (分离)
    NetworkMerger,       // 网络合并
    NetworkSplit,        // 网络分裂
}
```

**检测逻辑**:
- 基于 mincut 时间序列的显著变化检测
- 双阈值机制: `threshold_integration` 和 `threshold_segregation`
- 模式识别: 相邻的相反方向转换识别为合并/分裂事件

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构

```
src/
├── lib.rs              # 39 行: 模块导出和公共 API
├── stoer_wagner.rs     # 361 行: Stoer-Wagner 全局最小割
├── spectral_cut.rs     # 446 行: 谱方法和 Cheeger 常数
├── normalized.rs       # 267 行: 归一化割 (Shi-Malik)
├── multiway.rs         # 370 行: 多路割和模块检测
├── dynamic.rs          # 410 行: 动态 mincut 追踪
├── coherence.rs        # 315 行: 相干性事件检测
└── benchmark.rs        # 186 行: 性能基准测试工具

benches/
└── benchmarks.rs       # 105 行: Criterion 性能基准
```

### 4.2 公共 API 导出

```rust
// lib.rs 第 28-38 行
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

### 4.3 关键测试路径

| 测试模块 | 测试数量 | 关键测试 |
|---------|---------|---------|
| `stoer_wagner::tests` | 5 | `test_stoer_wagner_known_graph`, `test_stoer_wagner_complete_kn` |
| `spectral_cut::tests` | 4 | `test_fiedler_path_p3`, `test_cheeger_bounds_hold` |
| `normalized::tests` | 4 | `test_normalized_cut_barbell`, `test_volume_computation` |
| `multiway::tests` | 6 | `test_multiway_k2`, `test_detect_modules` |
| `dynamic::tests` | 8 | `test_detect_transitions`, `test_integration_index` |
| `coherence::tests` | 6 | `test_detect_formation_event`, `test_detect_dissolution_event` |
| `benchmark::tests` | 5 | `test_benchmark_stoer_wagner`, `test_run_benchmark_suite` |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
ruv-neural-core = { workspace = true }  # 核心类型定义
petgraph = { workspace = true }          # 图算法库 (预留)
ndarray = { workspace = true }           # 多维数组
serde = { workspace = true }             # 序列化
serde_json = { workspace = true }        # JSON 支持
tracing = { workspace = true }           # 结构化日志
num-traits = { workspace = true }        # 数值 trait

[dev-dependencies]
approx = { workspace = true }            # 浮点近似比较
rand = { workspace = true }              # 随机数生成
criterion = { workspace = true }         # 性能基准框架
```

### 5.2 上游依赖 (被调用方)

**ruv-neural-core** 提供:

| 类型/模块 | 用途 |
|----------|------|
| `BrainGraph` | 脑连接图结构 (num_nodes, edges, timestamp) |
| `BrainEdge` | 边结构 (source, target, weight, metric, frequency_band) |
| `BrainGraphSequence` | 时序图序列 |
| `MincutResult` | 割结果 (cut_value, partition_a/b, cut_edges, timestamp) |
| `MultiPartition` | 多路分割结果 (partitions, cut_value, modularity) |
| `RuvNeuralError::Mincut` | 错误类型 |
| `Result<T>` | 结果类型别名 |
| `Atlas` | 脑图谱枚举 |
| `FrequencyBand` | 频带枚举 |

### 5.3 下游调用方

| 调用方 | 使用方式 |
|-------|---------|
| `ruv-neural-cli` | `info.rs` 第 17 行: 展示 mincut 功能可用性 |
| `ruv-neural-embed` | 拓扑嵌入使用 mincut 特征 |
| `witness.rs` | 第 278-310 行: 能力证明验证 mincut 测试通过 |

### 5.4 算法依赖关系

```
stoer_wagner_mincut (独立)
    ↓
fiedler_decomposition ← spectral_bisection, normalized_cut
    ↓
cheeger_constant (使用 spectral_bisection 作为近似)
    ↓
multiway_cut (使用 normalized_cut 递归)
    ↓
DynamicMincutTracker (使用 stoer_wagner_mincut)
    ↓
CoherenceDetector (使用 DynamicMincutTracker)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知限制与风险

| 风险类别 | 具体描述 | 影响 |
|---------|---------|------|
| **算法复杂度** | Stoer-Wagner O(V³) 在大图上性能急剧下降 | 68 节点图谱 (~300k ops) 可接受，但 1000 节点 (~1B ops) 不可行 |
| **数值稳定性** | 幂迭代可能收敛缓慢或发散 | 当前 max_iter=1000，小图可能不收敛 |
| **内存使用** | 邻接矩阵 O(V²) 存储 | 大图内存占用高，稀疏图浪费空间 |
| **单线程** | 所有算法单线程实现 | 未利用多核 CPU |
| **WASM 限制** | `wasm` feature 未完全验证 | 可能依赖 std 未捕获 |
| **sublinear 预留** | `sublinear` feature 无实际实现 | 功能占位符 |

### 6.2 边界条件

**输入验证**:
- 节点数 < 2: 返回 `RuvNeuralError::Mincut`
- 空图/单边图: 正常处理，割值可能为 0
- 非连通图: 割值为 0，分区为连通分量

**数值边界**:
- 权重为 0 的边: 不影响割值计算
- 负权重: 未明确处理，可能导致非预期行为
- NaN/Inf: 依赖 `BrainGraph::validate()` 前置检查

### 6.3 改进建议

#### 短期 (高优先级)

1. **稀疏图优化**
   ```rust
   // 使用 CSR/CSC 格式替代邻接矩阵
   pub struct SparseGraph {
       row_ptr: Vec<usize>,
       col_idx: Vec<usize>,
       values: Vec<f64>,
   }
   ```

2. **并行化**
   - 使用 `rayon` 并行化 `minimum_cut_phase` 中的最大 key 搜索
   - 多图并行处理 (动态追踪)

3. **更稳定的特征值求解**
   - 实现 Lanczos 算法替代幂迭代
   - 或引入 `nalgebra` 或 `sprs` 进行稀疏特征值分解

#### 中期

4. **近似算法实现 (sublinear feature)**
   - Karger 算法: O(V²) 近似全局最小割
   - 谱聚类近似: 使用采样加速

5. **增量更新**
   - 动态图算法: 边权重变化时增量更新 mincut
   - 避免每次重新计算

6. **GPU 加速**
   - 使用 `cust` (CUDA) 或 `wgpu` 加速矩阵运算
   - 大批量图并行处理

#### 长期

7. **自适应算法选择**
   ```rust
   pub fn adaptive_mincut(graph: &BrainGraph) -> Result<MincutResult> {
       match graph.num_nodes {
           n if n <= 16 => cheeger_constant(graph),  // 精确
           n if n <= 100 => stoer_wagner_mincut(graph),  // O(V³)
           _ => approximate_mincut(graph),  // 近似
       }
   }
   ```

8. **在线算法**
   - 流式图处理: 滑动窗口内的增量 mincut 更新
   - 实时脑状态监测优化

### 6.4 测试覆盖建议

| 测试类型 | 当前状态 | 建议 |
|---------|---------|------|
| 单元测试 | 良好 (46 个测试) | 增加边界条件测试 (n=2, 全连接图) |
| 基准测试 | 基础 | 增加大规模图 (n=100, 200) 基准 |
| 模糊测试 | 无 | 使用 `proptest` 生成随机图测试 |
| 内存测试 | 无 | 使用 `valgrind` 或 `miri` 检查内存安全 |
| WASM 测试 | 无 | 添加 `wasm32-unknown-unknown` 编译测试 |

---

## 7. 附录

### 7.1 版本信息

```toml
version.workspace = true  # 继承 workspace: 0.1.0
edition.workspace = true  # 2021
authors.workspace = true  # ["rUv <ruv@ruv.net>"]
license.workspace = true  # MIT OR Apache-2.0
```

### 7.2 构建配置

```toml
[[bench]]
name = "benchmarks"
harness = false  # 使用 Criterion 而非 libtest
```

运行基准测试:
```bash
cargo bench -p ruv-neural-mincut
```

### 7.3 相关文件引用

| 文件路径 | 描述 |
|---------|------|
| `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/graph.rs` | BrainGraph 定义 (171 行) |
| `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/topology.rs` | MincutResult, MultiPartition 定义 (110 行) |
| `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/error.rs` | RuvNeuralError 定义 (46 行) |
| `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src/commands/info.rs` | CLI 功能展示 (66 行) |
| `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/witness.rs` | 能力证明系统 (543 行) |

---

*文档结束*
