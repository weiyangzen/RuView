# hnsw.rs 深度研究文档

## 场景与职责

`hnsw.rs` 实现了 HNSW (Hierarchical Navigable Small World) 近似最近邻搜索算法，是 `ruv-neural-memory` crate 的核心高性能组件。该模块专门用于在神经嵌入向量空间中进行高效的相似性搜索，支持高达约10万个向量的中等规模存储。

**核心职责：**
- 提供高维向量空间的近似最近邻搜索 (ANN)
- 支持动态插入和实时查询
- 在搜索精度和性能之间提供可配置的权衡
- 为神经记忆系统提供底层向量索引能力

**应用场景：**
- 神经状态嵌入的快速检索
- 相似脑拓扑模式的查找
- 纵向轨迹分析中的邻居查询
- 作为 `NeuralMemoryStore` 的高性能索引后端

## 功能点目的

### 1. HNSW 索引结构 (`HnswIndex`)

构建分层图结构，通过多层导航实现亚线性时间复杂度的最近邻搜索：

- **分层架构**: 使用概率层分配，高层提供粗粒度导航，底层提供精细搜索
- **小世界特性**: 利用图的导航性，从任意节点出发通过局部贪心搜索可达目标
- **动态插入**: 支持在线构建索引，无需预先知道所有向量

### 2. 贪心分层搜索

```rust
pub fn search(&self, query: &[f64], k: usize, ef: usize) -> Vec<(usize, f64)>
```

- 从顶层开始贪心导航到最近入口点
- 在底层使用 beam search (ef 参数控制搜索宽度)
- 返回 k 个最近邻及其欧氏距离

### 3. 动态插入与连接管理

```rust
pub fn insert(&mut self, vector: &[f64]) -> usize
```

- 使用指数分布确定插入层数
- 在每层建立双向连接（最多 M 个邻居）
- 自动剪枝维护连接数上限 (2*M)

## 具体技术实现

### 关键数据结构

```rust
pub struct HnswIndex {
    /// 邻接表: layers[layer][node] = [(neighbor_id, distance)]
    layers: Vec<Vec<Vec<(usize, f64)>>>,
    /// 搜索入口点
    entry_point: usize,
    /// 当前最大层数
    max_layer: usize,
    /// 构建时搜索宽度
    ef_construction: usize,
    /// 每层最大连接数
    m: usize,
    /// 存储的嵌入向量
    embeddings: Vec<Vec<f64>>,
}
```

### 优先级队列实现

使用两个互补的堆结构实现高效的 beam search：

```rust
/// 最小堆节点（距离最近优先）
struct ScoredNode { id: usize, distance: f64 }

impl Ord for ScoredNode {
    fn cmp(&self, other: &Self) -> Ordering {
        // 反向排序实现最小堆
        other.distance.partial_cmp(&self.distance).unwrap_or(Ordering::Equal)
    }
}

/// 最大堆节点（距离最远优先）
struct FurthestNode { id: usize, distance: f64 }

impl Ord for FurthestNode {
    fn cmp(&self, other: &Self) -> Ordering {
        // 正向排序实现最大堆
        self.distance.partial_cmp(&other.distance).unwrap_or(Ordering::Equal)
    }
}
```

### 层选择算法

使用基于节点数量的确定性伪随机层分配：

```rust
fn select_layer(&self) -> usize {
    let n = self.embeddings.len();
    let ml = 1.0 / (self.m as f64).ln();
    // 使用哈希-like 方案实现可复现的层分配
    let hash = ((n.wrapping_mul(2654435761)) >> 16) as f64 / 65536.0;
    let level = (-hash.ln() * ml).floor() as usize;
    level.min(4) // 限制最大5层
}
```

该算法基于论文中的指数分布，但使用确定性哈希确保可复现性。

### 单层搜索算法 (`search_layer`)

核心 beam search 实现：

1. **初始化**: 从入口点开始，计算到查询点的距离
2. **候选队列**: 使用最小堆存储待探索节点（按距离排序）
3. **结果集合**: 使用最大堆维护当前最佳的 ef 个结果
4. **贪心扩展**: 
   - 弹出最近的候选节点
   - 如果比当前最差结果还远且结果集已满，停止
   - 否则探索所有邻居，将更优的邻居加入候选队列

```rust
while let Some(ScoredNode { id: current, distance: current_dist }) = candidates.pop() {
    // 剪枝条件
    if let Some(worst) = results.peek() {
        if current_dist > worst.distance && results.len() >= ef {
            break;
        }
    }
    // 探索邻居...
}
```

### 欧氏距离计算

```rust
fn distance(a: &[f64], b: &[f64]) -> f64 {
    a.iter()
        .zip(b.iter())
        .map(|(x, y)| (x - y) * (x - y))
        .sum::<f64>()
        .sqrt()
}
```

## 关键代码路径与文件引用

### 核心算法路径

| 功能 | 函数 | 行号范围 |
|------|------|----------|
| 索引创建 | `HnswIndex::new` | 86-100 |
| 向量插入 | `HnswIndex::insert` | 102-186 |
| 最近邻搜索 | `HnswIndex::search` | 188-221 |
| 层选择 | `HnswIndex::select_layer` | 242-252 |
| 单层搜索 | `HnswIndex::search_layer` | 254-334 |
| 距离计算 | `HnswIndex::distance` | 233-240 |

### 插入流程

```
insert(vector)
├── select_layer() → 确定插入层数
├── 确保层结构存在
├── 如果是第一个节点 → 设为入口点
├── 从顶层向下贪心导航到插入层
│   └── search_layer(query, entry, 1, layer)
├── 在插入层及所有下层建立连接
│   ├── search_layer(query, entry, ef_construction, layer)
│   ├── 选择最近的 M 个邻居
│   ├── 建立双向连接
│   └── 剪枝超额连接 (保留 2*M)
└── 如果插入层 > 当前最大层 → 更新入口点
```

### 搜索流程

```
search(query, k, ef)
├── 空检查
├── 从顶层向下贪心导航
│   └── search_layer(query, entry, 1, layer)
├── 在底层执行完整搜索
│   └── search_layer(query, entry, ef.max(k), 0)
└── 返回排序后的前 k 个结果
```

### 测试覆盖

| 测试用例 | 目的 | 行号 |
|----------|------|------|
| `insert_and_search_basic` | 基本插入和搜索功能 | 341-353 |
| `empty_index_returns_empty` | 空索引边界处理 | 355-360 |
| `single_element` | 单元素场景 | 362-370 |
| `hnsw_recall_vs_brute_force` | 召回率验证 (>90%) | 372-425 |
| `distance_is_euclidean` | 距离计算正确性 | 427-431 |

## 依赖与外部交互

### 外部依赖

| 依赖 | 用途 |
|------|------|
| `std::collections::BinaryHeap` | 优先级队列实现 |
| `std::collections::HashSet` | 访问标记去重 |
| `rand` (dev) | 测试数据生成 |

### 被调用关系

该模块通过 `lib.rs` 公开：

```rust
pub mod hnsw;
pub use hnsw::HnswIndex;
```

**调用方：**
- 下游应用可直接使用 `HnswIndex` 进行向量索引
- 未来可能集成到 `NeuralMemoryStore` 作为可选索引后端

### 基准测试

`benches/benchmarks.rs` 提供性能测试：

```rust
// HNSW 插入性能 (1K/10K 向量)
bench_hnsw_insert

// HNSW 查询性能 k=10 (1K/10K 向量)
bench_hnsw_search

// 暴力搜索基线对比
bench_brute_force_nn
```

## 风险、边界与改进建议

### 已知限制

1. **单线程限制**: 当前实现非线程安全，无并发控制
2. **内存存储**: 所有向量保存在内存中，不支持磁盘溢出
3. **层数限制**: 硬编码最大5层，限制大规模数据集性能
4. **距离度量**: 仅支持欧氏距离，不支持余弦相似度等其他度量
5. **删除操作**: 不支持向量删除，只能重建索引

### 边界条件

| 边界 | 处理方式 |
|------|----------|
| 空索引搜索 | 返回空 Vec |
| 入口点越界 | 返回空 Vec |
| 层数越界 | 返回空 Vec |
| 维度不一致 | 由调用方保证（不检查） |
| NaN 距离 | 使用 `unwrap_or(Ordering::Equal)` 处理 |

### 性能特征

- **插入**: O(M * log(N)) 平均，其中 M 是连接数，N 是向量数
- **搜索**: O(log(N)) 近似，受 ef 参数影响
- **内存**: O(N * M * L)，L 是平均层数

### 改进建议

1. **并发安全**: 添加 `RwLock` 或采用无锁数据结构支持并发读
2. **增量持久化**: 与 `persistence.rs` 集成支持索引快照
3. **距离度量扩展**: 通过泛型参数支持自定义距离函数
4. **动态层数**: 根据数据规模自动调整最大层数
5. **向量压缩**: 实现标量/乘积量化减少内存占用
6. **批量插入**: 优化批量构建性能（当前是逐个插入）
7. **删除支持**: 实现软删除标记和索引重建机制

### 与原始 HNSW 论文的差异

当前实现是简化版，与 Malkov & Yashunin (2016) 的原始论文相比：

- ❌ 缺少多线程构建支持
- ❌ 缺少启发式邻居选择（heuristic selection）
- ❌ 缺少邻居质量优化
- ✅ 保持核心分层导航结构
- ✅ 保持贪心搜索策略
