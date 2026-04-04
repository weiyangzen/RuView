# benchmark.rs 深入研究

## 场景与职责

`benchmark.rs` 是 `ruv-neural-mincut` crate 的性能基准测试模块，专门用于评估和对比不同 mincut 算法在随机脑网络图上的执行性能。该模块的核心职责包括：

1. **算法性能测量**：提供标准化的性能测试框架，测量 Stoer-Wagner 算法和 Normalized Cut 算法在随机图上的 wall-clock 执行时间
2. **可复现测试数据生成**：使用确定性 LCG（线性同余生成器）生成随机图，确保测试结果可复现
3. **性能报告生成**：生成结构化的性能报告，包含节点数、边数、图密度、执行时间和割值等关键指标
4. **基准测试套件**：提供预配置的测试配置组合，用于系统性的算法性能评估

该模块主要用于：
- 算法优化前后的性能对比
- 不同规模脑网络的处理能力评估
- 算法选择决策支持（Stoer-Wagner vs Normalized Cut）

## 功能点目的

### 1. BenchmarkReport 结构体
**目的**：标准化性能测试结果的输出格式

**字段说明**：
- `algorithm`: 算法名称（"Stoer-Wagner" 或 "Normalized-Cut"）
- `num_nodes`: 测试图的节点数（脑区数量）
- `num_edges`: 测试图的边数（连接数）
- `density`: 图密度（0-1范围，1.0表示完全图）
- `elapsed`: 算法执行的 wall-clock 时间
- `cut_value`: 找到的最小割值

**Display trait 实现**：提供人类可读的格式化输出，时间以毫秒为单位显示

### 2. benchmark_stoer_wagner 函数
**目的**：对 Stoer-Wagner 全局最小割算法进行性能基准测试

**流程**：
1. 根据参数生成随机图
2. 记录开始时间
3. 执行 `stoer_wagner_mincut` 算法
4. 计算执行耗时
5. 返回完整的 BenchmarkReport

### 3. benchmark_normalized_cut 函数
**目的**：对 Normalized Cut（谱聚类）算法进行性能基准测试

**流程与 `benchmark_stoer_wagner` 类似，但调用 `normalized_cut` 算法**

### 4. generate_random_graph 函数
**目的**：生成确定性的随机无向加权图用于测试

**技术细节**：
- 使用 LCG 随机数生成器：`state = state * 6364136223846793005 + 1`
- 种子值确保测试结果完全可复现
- 边权重范围：[0.1, 1.0]
- 边生成概率由 `density` 参数控制
- 所有边使用 `ConnectivityMetric::Coherence` 和 `FrequencyBand::Alpha`

### 5. run_benchmark_suite 函数
**目的**：执行完整的基准测试套件

**预配置测试场景**：
| 节点数 | 密度 | 说明 |
|--------|------|------|
| 10 | 0.5 | 小规模密集图 |
| 20 | 0.3 | 中等规模中等密度 |
| 30 | 0.2 | 较大规模稀疏图 |
| 50 | 0.1 | 大规模稀疏图 |

每种配置同时测试两种算法，共生成 8 份报告

## 具体技术实现

### LCG 随机数生成器
```rust
// 乘数来自 Numerical Recipes 推荐值
rng_state = rng_state.wrapping_mul(6364136223846793005).wrapping_add(1);
// 取高 31 位并归一化到 [0, 1)
let rand_val = (rng_state >> 33) as f64 / (1u64 << 31) as f64;
```

### 边权重生成
- 使用第二个 LCG 状态生成权重
- 权重公式：`rand * 0.9 + 0.1`，确保最小权重为 0.1
- 避免零权重边，确保图连通性分析的稳定性

### 时间测量
- 使用 `std::time::Instant` 进行高精度时间测量
- 返回 `Duration` 类型，支持纳秒级精度

## 关键代码路径与文件引用

### 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `stoer_wagner_mincut` | `crate::stoer_wagner` | Stoer-Wagner 算法实现 |
| `normalized_cut` | `crate::normalized` | Normalized Cut 算法实现 |

### 外部依赖（ruv-neural-core）
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `Atlas` | `ruv_neural_core::brain` | 脑图谱类型 |
| `BrainEdge` | `ruv_neural_core::graph` | 脑网络边类型 |
| `BrainGraph` | `ruv_neural_core::graph` | 脑网络图类型 |
| `ConnectivityMetric` | `ruv_neural_core::graph` | 连接度量类型 |
| `FrequencyBand` | `ruv_neural_core::signal` | 频率带类型 |

### 调用关系图
```
benchmark_stoer_wagner/normalized_cut
    └── generate_random_graph
            └── BrainGraph::new
    └── stoer_wagner_mincut/normalized_cut
            └── BrainGraph::adjacency_matrix

run_benchmark_suite
    ├── benchmark_stoer_wagner (x4)
    └── benchmark_normalized_cut (x4)
```

## 依赖与外部交互

### Crate 依赖
- **ruv-neural-core**: 提供核心数据类型（BrainGraph, BrainEdge 等）
- **serde**: 序列化支持（通过核心类型间接依赖）

### 标准库依赖
- `std::time::{Duration, Instant}`: 高精度时间测量

### 测试依赖
- 内置 `#[cfg(test)]` 模块提供单元测试
- 测试覆盖：单算法基准、随机图确定性、报告格式化、完整套件执行

## 风险、边界与改进建议

### 当前风险

1. **LCG 周期限制**
   - 当前 LCG 在大量测试时可能出现周期重复
   - 建议：对于超大规模测试，考虑使用更强大的 RNG（如 PCG 或 ChaCha）

2. **内存使用随规模平方增长**
   - 完全密集图（density=1.0）的边数为 O(n²)
   - 当 n=1000 时，边数约 50 万，内存占用显著
   - 建议：添加内存使用监控或大图警告

3. **单线程执行**
   - 当前实现为单线程，无法利用多核 CPU
   - 建议：考虑使用 `rayon` 进行并行基准测试

4. **固定随机种子**
   - 所有测试使用种子 42，可能无法代表真实随机图的性能分布
   - 建议：支持多种子测试并报告统计分布

### 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| density = 0 | 生成无边图 | 添加警告，无边图可能导致算法错误 |
| density = 1 | 生成完全图 | 确保内存足够 |
| num_nodes = 0 | 生成空图 | 添加验证，拒绝无效输入 |
| num_nodes = 1 | 生成单节点图 | 算法可能报错，需处理 |

### 改进建议

1. **扩展算法覆盖**
   ```rust
   // 建议添加
   pub fn benchmark_multiway_cut(num_nodes: usize, k: usize, density: f64, seed: u64) -> BenchmarkReport
   pub fn benchmark_spectral_cut(num_nodes: usize, density: f64, seed: u64) -> BenchmarkReport
   ```

2. **统计报告增强**
   - 添加多次运行的均值、标准差、百分位数
   - 支持置信区间计算

3. **内存效率优化**
   - 对于稀疏图，使用 CSR/CSC 格式而非邻接矩阵
   - 支持流式生成大图

4. **配置外部化**
   - 支持从配置文件加载测试场景
   - 支持命令行参数覆盖

5. **性能回归检测**
   - 添加基准结果持久化
   - 支持历史对比和回归告警
