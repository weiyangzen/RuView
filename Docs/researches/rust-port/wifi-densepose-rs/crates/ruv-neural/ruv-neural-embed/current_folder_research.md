# ruv-neural-embed 深度研究文档

> 研究对象：`rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-embed`
> 研究范围：源代码、测试、配置、依赖关系
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位

`ruv-neural-embed` 是 rUv Neural 脑拓扑分析系统的**图嵌入生成 crate**，负责将脑连接图 (`BrainGraph`) 转换为固定维度的向量表示，供下游的分类、聚类和时序分析使用。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 图嵌入生成 | 将 `BrainGraph` 转换为 `NeuralEmbedding` 向量 |
| 多方法支持 | 提供谱嵌入、拓扑特征、Node2Vec、时序嵌入等多种算法 |
| 嵌入组合 | 支持多方法加权组合生成复合嵌入 |
| 距离度量 | 提供余弦相似度、欧氏距离、DTW 等嵌入比较方法 |
| 格式导出 | 支持 RuVector Format (RVF) 序列化/反序列化 |

### 1.3 在系统中的位置

```
传感器数据 (ruv-neural-sensor)
    ↓
信号处理 (ruv-neural-signal)
    ↓
图构建 (ruv-neural-graph) → BrainGraph
    ↓
[本 crate: ruv-neural-embed] → NeuralEmbedding
    ↓
解码器 (ruv-neural-decoder) → CognitiveState
```

---

## 2. 功能点目的

### 2.1 嵌入方法对比

| 模块 | 算法 | 输出维度 | 适用场景 |
|------|------|----------|----------|
| `spectral_embed.rs` | 谱嵌入 (Laplacian 特征向量) | `dimension * 4` | 捕获图的全局结构、社区划分 |
| `topology_embed.rs` | 手工拓扑特征 | 13 (默认) | 可解释性强，适合临床分析 |
| `node2vec.rs` | 随机游走 + SVD | `dimension * 2` | 捕获局部邻域结构 |
| `temporal.rs` | 时序滑动窗口 | `base_dim * 2` | 捕获动态变化模式 |
| `combined.rs` | 加权组合 | 可配置 | 融合多种方法优势 |

### 2.2 各功能点详细说明

#### 2.2.1 SpectralEmbedder (谱嵌入)

**目的**：利用图拉普拉斯矩阵的特征向量捕获图的全局几何结构。

**核心思想**：
- 计算归一化拉普拉斯矩阵 `L_norm = I - D^{-1/2} A D^{-1/2}`
- 提取前 k 个最小特征向量 (跳过平凡的第一个特征向量)
- 对每个特征向量计算 `[mean, std, min, max]` 统计量作为图级特征

**关键参数**：
- `dimension`: 特征向量数量
- `power_iterations`: 幂迭代次数 (默认 100)

#### 2.2.2 TopologyEmbedder (拓扑嵌入)

**目的**：提取可解释的手工拓扑特征，便于临床理解和分析。

**特征列表** (默认配置下 13 维)：

| 索引范围 | 特征 | 计算方法 |
|----------|------|----------|
| 0 | mincut 估计 | 最小节点度 |
| 1 | modularity 估计 | 贪婪二分区 Newman-Girvan Q |
| 2 | global efficiency | 平均最短路径倒数 |
| 3 | local efficiency | 邻居子图效率均值 |
| 4 | graph entropy | 边权重分布香农熵 |
| 5 | Fiedler value | 拉普拉斯第二小特征值估计 |
| 6-9 | degree stats | mean, std, max, min |
| 10 | density | 实际边数 / 可能边数 |
| 11 | clustering coefficient | 平均聚类系数 |
| 12 | num components | 连通分量数 |

**可配置开关**：`include_mincut`, `include_modularity`, `include_efficiency`, `include_degree_stats`

#### 2.2.3 Node2VecEmbedder

**目的**：通过有偏随机游走捕获图的局部邻域结构。

**算法流程**：
1. **随机游走**：从每个节点开始执行 `num_walks` 次长度为 `walk_length` 的游走
2. **偏置策略**：使用 p (返回参数) 和 q (进出参数) 控制游走偏向
3. **共现矩阵**：构建 skip-gram 风格的节点共现矩阵
4. **PPMI 变换**：对数变换 `log(1 + cooc)`
5. **SVD 降维**：使用幂迭代提取前 k 个左奇异向量
6. **聚合**：对每个奇异向量计算 `[mean, std]` 作为图级特征

**关键参数**：
- `walk_length`: 游走长度 (默认 20)
- `num_walks`: 每节点游走次数 (默认 10)
- `p`, `q`: 偏置参数 (默认 1.0)
- `seed`: 随机种子 (默认 42)

#### 2.2.4 TemporalEmbedder (时序嵌入)

**目的**：为图序列添加历史上下文，捕获动态演化模式。

**算法**：
- 基础嵌入器生成当前图嵌入
- 维护最近 `window_size` 个历史嵌入
- 计算指数衰减加权平均作为上下文向量
- 输出拼接：`[current_embedding, context_embedding]`

**衰减公式**：`weight = decay^i` (i 为历史距离)

#### 2.2.5 CombinedEmbedder (组合嵌入)

**目的**：灵活组合多种嵌入方法，加权融合不同视角的特征。

**特性**：
- 支持任意 `EmbeddingGenerator` 的动态组合
- 每个子嵌入器可配置独立权重
- 输出维度为所有子嵌入器维度之和

#### 2.2.6 Distance Metrics (距离度量)

**提供的度量**：

| 函数 | 说明 | 复杂度 |
|------|------|--------|
| `cosine_similarity` | 余弦相似度 [-1, 1] | O(n) |
| `euclidean_distance` | 欧氏距离 (L2) | O(n) |
| `manhattan_distance` | 曼哈顿距离 (L1) | O(n) |
| `k_nearest` | K 近邻搜索 | O(m*n) |
| `trajectory_distance` | DTW 距离 (时序对齐) | O(n*m) |

#### 2.2.7 RVF Export (格式导出)

**目的**：与 RuVector 生态系统互操作。

**数据结构**：
```rust
RvfDocument {
    header: RvfHeader { version, count, dimension, method },
    records: Vec<RvfRecord> { index, timestamp, values, subject_id, session_id }
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 核心类型依赖 (来自 ruv-neural-core)

```rust
// 输入
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,
    pub window_duration_s: f64,
    pub atlas: Atlas,
}

// 输出
pub struct NeuralEmbedding {
    pub vector: Vec<f64>,
    pub dimension: usize,
    pub timestamp: f64,
    pub metadata: EmbeddingMetadata,
}

// 元数据
pub struct EmbeddingMetadata {
    pub subject_id: Option<String>,
    pub session_id: Option<String>,
    pub cognitive_state: Option<CognitiveState>,
    pub source_atlas: Atlas,
    pub embedding_method: String,
}

// 时序轨迹
pub struct EmbeddingTrajectory {
    pub embeddings: Vec<NeuralEmbedding>,
    pub timestamps: Vec<f64>,
}
```

#### 3.1.2 本 crate 定义的结构

```rust
// 谱嵌入器
pub struct SpectralEmbedder {
    pub dimension: usize,
    pub power_iterations: usize,
}

// Node2Vec 嵌入器
pub struct Node2VecEmbedder {
    pub walk_length: usize,
    pub num_walks: usize,
    pub embedding_dim: usize,
    pub p: f64,  // 返回参数
    pub q: f64,  // 进出参数
    pub seed: u64,
}

// 拓扑嵌入器
pub struct TopologyEmbedder {
    pub include_mincut: bool,
    pub include_modularity: bool,
    pub include_efficiency: bool,
    pub include_degree_stats: bool,
}

// 时序嵌入器
pub struct TemporalEmbedder {
    base_embedder: Box<dyn EmbeddingGenerator>,
    window_size: usize,
    decay: f64,
}

// 组合嵌入器
pub struct CombinedEmbedder {
    embedders: Vec<Box<dyn EmbeddingGenerator>>,
    weights: Vec<f64>,
}
```

### 3.2 关键算法流程

#### 3.2.1 谱嵌入算法流程

```
输入: BrainGraph, dimension
输出: NeuralEmbedding (维度 = dimension * 4)

1. 构建邻接矩阵 A (n x n)
2. 计算度矩阵 D
3. 计算归一化拉普拉斯 L_norm = I - D^{-1/2} A D^{-1/2}
4. 使用 deflated power iteration 提取前 (dimension+1) 个最小特征向量
   - 通过 Gershgorin bound 估计最大特征值
   - 构造 shifted matrix: M = max_eig * I - L
   - 对 M 进行幂迭代得到最大特征向量 (对应 L 的最小特征向量)
   - 逐个 deflate 已找到的特征向量
5. 跳过第一个平凡特征向量，对其余每个特征向量计算统计量
6. 拼接 [mean, std, min, max] 作为输出
```

**代码位置**: `src/spectral_embed.rs:148-187`

#### 3.2.2 Node2Vec 随机游走算法

```
输入: 邻接矩阵 adj, 起始节点 start, 随机数生成器 rng
输出: 游走序列 (Vec<usize>)

1. 将 start 加入游走序列
2. 第一步：按边权重随机选择邻居
3. 后续步骤 (t >= 2):
   - 当前节点 current = walk[t-1]
   - 前一节点 prev = walk[t-2]
   - 对每个邻居 j 计算偏置权重:
     * 如果 j == prev: bias = 1/p (返回前一节点)
     * 如果 adj[prev][j] > 0: bias = 1 (保持在同一社区)
     * 否则: bias = 1/q (探索新节点)
   - 按偏置权重随机选择下一个节点
4. 重复直到达到 walk_length
```

**代码位置**: `src/node2vec.rs:46-129`

#### 3.2.3 截断 SVD (幂迭代实现)

```
输入: 矩阵 matrix (n x n), 目标维度 k
输出: k 个左奇异向量 (每个长度为 n)

对于每个特征向量索引 col 从 0 到 k-1:
    1. 初始化随机向量 v (使用 sin 函数生成)
    2. 归一化 v
    3. 对之前已找到的所有特征向量进行 deflate
    4. 幂迭代 (最多 100 次):
       - u = M * v
       - new_v = M^T * u
       - deflate against previous eigenvectors
       - 归一化 new_v
       - 如果收敛则退出
    5. 计算 sigma * u = M * v 作为结果
```

**代码位置**: `src/node2vec.rs:161-243`

#### 3.2.4 时序上下文计算

```
输入: 历史嵌入列表 history, 目标维度 dim
输出: 上下文向量 (长度 dim)

1. 如果 history 为空，返回零向量
2. 取最近 window_size 个历史嵌入
3. 逆序遍历 (从最近到最远):
   - weight = decay^i
   - 累加加权嵌入到上下文向量
4. 除以总权重进行归一化
```

**代码位置**: `src/temporal.rs:91-122`

### 3.3 协议与接口

#### 3.3.1 EmbeddingGenerator Trait

```rust
pub trait EmbeddingGenerator {
    /// 生成嵌入向量
    fn embed(&self, graph: &BrainGraph) -> Result<NeuralEmbedding>;
    
    /// 输出维度
    fn embedding_dim(&self) -> usize;
}
```

**实现者**：
- `SpectralEmbedder`
- `TopologyEmbedder`
- `Node2VecEmbedder`
- `CombinedEmbedder`

#### 3.3.2 RVF 文件格式

**JSON 结构**：
```json
{
  "header": {
    "version": "1.0",
    "count": 100,
    "dimension": 64,
    "method": "spectral"
  },
  "records": [
    {
      "index": 0,
      "timestamp": 0.0,
      "values": [1.0, 2.0, ...],
      "subject_id": "sub-01",
      "session_id": "ses-01"
    }
  ]
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-embed/
├── Cargo.toml              # 依赖配置
├── src/
│   ├── lib.rs              # 模块导出、基础测试
│   ├── spectral_embed.rs   # 谱嵌入实现 (306 行)
│   ├── topology_embed.rs   # 拓扑特征嵌入 (491 行)
│   ├── node2vec.rs         # Node2Vec 嵌入 (367 行)
│   ├── temporal.rs         # 时序嵌入 (217 行)
│   ├── combined.rs         # 组合嵌入 (180 行)
│   ├── distance.rs         # 距离度量 (247 行)
│   └── rvf_export.rs       # RVF 格式导出 (210 行)
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号范围 |
|------|------|----------|
| 谱嵌入核心算法 | `spectral_embed.rs` | 34-187 |
| 拉普拉斯矩阵计算 | `spectral_embed.rs` | 34-55 |
| 特征向量提取 | `spectral_embed.rs` | 59-145 |
| Node2Vec 随机游走 | `node2vec.rs` | 46-129 |
| 共现矩阵构建 | `node2vec.rs` | 144-158 |
| 截断 SVD | `node2vec.rs` | 161-243 |
| 拓扑特征计算 | `topology_embed.rs` | 37-366 |
| 全局效率计算 | `topology_embed.rs` | 83-115 |
| 局部效率计算 | `topology_embed.rs` | 117-148 |
| Fiedler 值估计 | `topology_embed.rs` | 171-247 |
| 时序上下文计算 | `temporal.rs` | 72-122 |
| 组合嵌入生成 | `combined.rs` | 48-66 |
| 距离度量实现 | `distance.rs` | 14-114 |
| DTW 距离 | `distance.rs` | 92-114 |
| RVF 导出 | `rvf_export.rs` | 55-61 |
| RVF 导入 | `rvf_export.rs` | 67-72 |

### 4.3 测试覆盖

| 模块 | 测试数量 | 关键测试 |
|------|----------|----------|
| `lib.rs` | 3 | embedding 创建、范数计算、轨迹操作 |
| `spectral_embed.rs` | 3 | 完全图嵌入、二聚类分离、小图错误处理 |
| `topology_embed.rs` | 3 | 三角形图特征、已知特征验证、空图处理 |
| `node2vec.rs` | 3 | 游走覆盖、嵌入生成、小图错误处理 |
| `temporal.rs` | 3 | 无历史上下文、序列嵌入、空序列错误 |
| `combined.rs` | 3 | 拼接正确性、权重缩放、空嵌入器错误 |
| `distance.rs` | 7 | 余弦相似度、欧氏距离、KNN、DTW |
| `rvf_export.rs` | 3 | 字符串往返、文件往返、空列表错误 |

---

## 5. 依赖与外部交互

### 5.1 依赖关系

#### 5.1.1 Cargo.toml 依赖

```toml
[dependencies]
ruv-neural-core = { workspace = true }  # 核心类型定义
ndarray = { workspace = true }           # 未直接使用 (预留)
serde = { workspace = true }             # 序列化
serde_json = { workspace = true }        # JSON 处理
tracing = { workspace = true }           # 日志追踪
num-traits = { workspace = true }        # 数值 trait
rand = { workspace = true }              # 随机数生成

[dev-dependencies]
approx = { workspace = true }            # 近似相等断言
```

#### 5.1.2 内部依赖

| 依赖 crate | 用途 |
|------------|------|
| `ruv-neural-core` | `BrainGraph`, `NeuralEmbedding`, `EmbeddingGenerator` trait, 错误类型 |

#### 5.1.3 核心类型导入路径

```rust
// 来自 ruv-neural-core
pub use ruv_neural_core::embedding::{EmbeddingMetadata, EmbeddingTrajectory, NeuralEmbedding};
pub use ruv_neural_core::graph::{BrainGraph, BrainGraphSequence};
pub use ruv_neural_core::traits::EmbeddingGenerator;
```

### 5.2 调用方分析

#### 5.2.1 被调用场景

| 调用方 | 使用方式 |
|--------|----------|
| `ruv-neural-decoder` | 使用 `NeuralEmbedding` 作为解码器输入 |
| `ruv-neural-cli` | 通过命令行暴露嵌入功能 (规划中) |
| 集成测试 (`tests/integration.rs`) | 验证端到端 pipeline |

#### 5.2.2 集成测试中的使用

```rust
// tests/integration.rs:388-398
let feature_vec = vec![
    result.cut_value,
    result.balance_ratio(),
    result.num_cut_edges() as f64,
    graph.density(),
    graph.total_weight(),
];
let embedding = ruv_neural_embed::NeuralEmbedding::new(
    feature_vec, 
    data.timestamp_start, 
    "topology"
).expect("embedding failed");
```

### 5.3 特征标志

```toml
[features]
default = ["std"]
std = []          # 标准库支持
wasm = []         # WebAssembly 支持 (预留)
rvf = []          # RVF 格式支持 (预留)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法风险

| 风险 | 影响 | 位置 |
|------|------|------|
| 幂迭代收敛问题 | 特征向量计算可能不收敛 | `spectral_embed.rs:116-139` |
| 随机游走覆盖不足 | 小图或稀疏图可能无法覆盖所有节点 | `node2vec.rs:132-141` |
| SVD 近似误差 | 截断 SVD 使用幂迭代，精度有限 | `node2vec.rs:161-243` |
| 时序窗口边界 | 初始窗口的上下文为零填充 | `temporal.rs:92-94` |

#### 6.1.2 性能风险

| 风险 | 影响 | 建议 |
|------|------|------|
| O(n³) 矩阵操作 | 大图 (n>1000) 性能下降 | 使用稀疏矩阵表示 |
| DTW O(n*m) | 长轨迹比较缓慢 | 实现快速 DTW 近似 |
| 重复邻接矩阵构建 | 每次嵌入都重建矩阵 | 缓存或引用传递 |

#### 6.1.3 数值稳定性

```rust
// 多处使用硬编码 epsilon
if denom < 1e-12 { return 0.0; }  // distance.rs:31
if norm < 1e-12 { break; }        // node2vec.rs:222
if total < 1e-12 { break; }       // node2vec.rs:113
```

**风险**：不同量级的数据可能需要不同的 epsilon。

### 6.2 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 空图 (n=0) | 返回错误 |
| 单节点图 (n=1) | 谱嵌入/Node2Vec 返回错误，拓扑嵌入返回零值 |
| 无边图 | 拓扑嵌入返回零值，谱嵌入正常计算 |
| 空嵌入列表 | `to_rvf_string` 返回错误 |
| 维度不匹配 | 距离计算取最小公共维度 |

### 6.3 改进建议

#### 6.3.1 算法优化

1. **稀疏矩阵支持**
   - 当前使用 `Vec<Vec<f64>>` 稠密矩阵
   - 建议：对大图使用 CSR/CSC 稀疏格式

2. **并行化**
   - Node2Vec 随机游走可并行化
   - 谱嵌入的多个特征向量计算可并行

3. **增量更新**
   - 时序嵌入可支持增量更新，避免重新计算

#### 6.3.2 API 改进

1. **Builder 模式统一**
   - `TemporalEmbedder` 使用 `with_decay()`
   - `CombinedEmbedder` 使用 `add()`
   - 建议统一为 Builder 模式

2. **配置序列化**
   - 嵌入器参数支持从配置文件加载

3. **维度验证**
   - 在组合嵌入时验证维度兼容性

#### 6.3.3 测试增强

1. **基准测试**
   - 添加不同规模图的嵌入性能基准

2. **精度测试**
   - 与已知参考实现对比 (如 scikit-learn SpectralEmbedding)

3. **模糊测试**
   - 对随机图进行嵌入稳定性测试

#### 6.3.4 文档改进

1. **算法引用**
   - 添加 Node2Vec、谱聚类等原始论文引用

2. **复杂度说明**
   - 明确标注各算法的时间和空间复杂度

3. **使用示例**
   - 添加更多实际使用场景的示例代码

---

## 7. 总结

`ruv-neural-embed` 是一个功能完整的图嵌入 crate，提供了多种脑连接图嵌入方法。其核心优势包括：

1. **多方法支持**：谱嵌入、拓扑特征、Node2Vec、时序嵌入、组合嵌入
2. **统一接口**：通过 `EmbeddingGenerator` trait 实现可互换性
3. **完整生态**：与 rUv Neural 其他 crate 无缝集成
4. **格式兼容**：支持 RVF 格式导出

主要改进方向为性能优化 (稀疏矩阵、并行化) 和算法精度提升 (收敛保证、数值稳定性)。
