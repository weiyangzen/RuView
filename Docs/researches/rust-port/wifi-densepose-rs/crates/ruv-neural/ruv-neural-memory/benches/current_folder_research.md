# ruv-neural-memory Benchmarks 深度研究文档

## 执行器信息
- **executor**: kimi
- **model**: k2p5
- **研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-memory/benches/`
- **研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`benches/` 目录包含 **Criterion** 基准测试套件，用于对 `ruv-neural-memory` crate 的核心性能指标进行量化评估。该基准测试专注于**向量搜索性能**，这是神经记忆系统的关键瓶颈。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **性能基准建立** | 建立 HNSW 索引操作的性能基线 |
| **算法对比** | 对比 HNSW 近似搜索与暴力搜索的性能差异 |
| **回归检测** | 通过持续基准测试检测性能退化 |
| **容量扩展性** | 评估不同数据规模（1K/10K）下的性能表现 |

### 1.3 测试目标

基准测试针对 `HnswIndex` 结构体的三个核心操作：
1. **索引构建** (`insert`) - 批量插入向量的性能
2. **近似搜索** (`search`) - HNSW 算法的查询性能
3. **暴力搜索** (`brute_force_knn`) - 线性扫描的基线性能

---

## 2. 功能点目的

### 2.1 基准测试文件结构

```
benches/
└── benchmarks.rs          # 单一基准测试文件 (128行)
```

### 2.2 三大基准测试函数

#### 2.2.1 `bench_hnsw_insert` - HNSW 索引构建基准

**目的**: 测量 HNSW 索引在批量插入时的吞吐量。

**测试参数**:
- 向量维度: `DIM = 64` (固定)
- 数据规模: 1,000 和 10,000 个向量
- HNSW 参数: `m=16`, `ef_construction=200`
- 样本数: 10 (减少高方差测试的样本数)

**关键代码路径**:
```rust
// benches/benchmarks.rs:67-73
b.iter(|| {
    let mut index = HnswIndex::new(16, 200);
    for emb in embeddings.iter() {
        index.insert(black_box(emb));  // 防止编译器优化
    }
    index
})
```

**设计意图**:
- 使用 `black_box` 防止编译器对插入操作进行死码消除
- 每次迭代创建新索引，避免累积效应
- 测试大规模数据下的索引构建性能

#### 2.2.2 `bench_hnsw_search` - HNSW 搜索基准

**目的**: 测量 HNSW 近似最近邻搜索的延迟。

**测试参数**:
- 数据规模: 1,000 和 10,000 个向量
- 查询参数: `k=10` (返回10个最近邻), `ef=50` (搜索宽度)
- 随机查询向量生成

**关键代码路径**:
```rust
// benches/benchmarks.rs:94-95
b.iter(|| index.search(black_box(query), black_box(10), black_box(50)))
```

**设计意图**:
- 预构建索引，隔离搜索性能
- 使用 `black_box` 确保查询向量不会被常量折叠
- 模拟真实场景的 top-k 查询

#### 2.2.3 `bench_brute_force_nn` - 暴力搜索基线

**目的**: 提供线性扫描的性能基线，用于计算 HNSW 的加速比。

**测试参数**:
- 数据规模: 1,000 和 10,000 个向量
- 返回: k=10 个最近邻

**关键代码路径**:
```rust
// benches/benchmarks.rs:42-55
fn brute_force_knn(embeddings: &[Vec<f64>], query: &[f64], k: usize) -> Vec<(usize, f64)> {
    let mut distances: Vec<(usize, f64)> = embeddings
        .iter()
        .enumerate()
        .map(|(i, v)| (i, euclidean_distance(query, v)))
        .collect();
    distances.sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap());
    distances.truncate(k);
    distances
}
```

**设计意图**:
- 实现 O(n log n) 的暴力搜索作为黄金标准
- 用于验证 HNSW 的召回率和计算加速比

### 2.3 辅助函数

| 函数 | 用途 |
|------|------|
| `generate_embeddings` | 生成 [-1.0, 1.0] 范围内的随机浮点向量 |
| `build_hnsw` | 从嵌入向量构建 HNSW 索引 |
| `euclidean_distance` | 计算 L2 欧氏距离 |
| `brute_force_knn` | 暴力 K 近邻搜索实现 |

---

## 3. 具体技术实现

### 3.1 HNSW 索引实现详解

#### 3.1.1 数据结构

**文件**: `src/hnsw.rs:71-84`

```rust
pub struct HnswIndex {
    /// 分层邻接表: layers[layer][node] = [(neighbor_id, distance)]
    layers: Vec<Vec<Vec<(usize, f64)>>>,
    /// 搜索入口点
    entry_point: usize,
    /// 当前最大层数
    max_layer: usize,
    /// 构建时的搜索宽度
    ef_construction: usize,
    /// 每层最大连接数
    m: usize,
    /// 存储的嵌入向量
    embeddings: Vec<Vec<f64>>,
}
```

**设计决策**:
- 使用 `Vec<Vec<Vec<(usize, f64)>>>` 三维结构表示分层图
- 预分配策略: `layers[0]` 始终存在，其他层按需创建
- 距离缓存: 邻接表存储预计算的欧氏距离，避免重复计算

#### 3.1.2 层选择算法

**文件**: `src/hnsw.rs:243-252`

```rust
fn select_layer(&self) -> usize {
    let n = self.embeddings.len();
    let ml = 1.0 / (self.m as f64).ln();
    // 基于节点数的确定性伪随机
    let hash = ((n.wrapping_mul(2654435761)) >> 16) as f64 / 65536.0;
    let level = (-hash.ln() * ml).floor() as usize;
    level.min(4) // 最大4层
}
```

**技术细节**:
- 使用黄金比例哈希 (`2654435761` 是 2^32/φ 的近似值)
- 指数分布决定层分配，确保上层节点稀疏
- 确定性算法保证可重复性，避免测试中的随机波动

#### 3.1.3 分层贪婪搜索

**文件**: `src/hnsw.rs:255-334`

```rust
fn search_layer(&self, query: &[f64], entry: usize, ef: usize, layer: usize) -> Vec<(usize, f64)> {
    // 双堆策略:
    // - candidates: 最小堆 (最近优先探索)
    // - results: 最大堆 (维护 ef 个最近结果)
    
    let mut visited = HashSet::new();
    let mut candidates = BinaryHeap::new();  // ScoredNode (min-heap)
    let mut results = BinaryHeap::new();       // FurthestNode (max-heap)
    
    // 贪婪扩展直到收敛
    while let Some(current) = candidates.pop() {
        if results.len() >= ef && current.distance > results.peek().unwrap().distance {
            break;
        }
        // 扩展邻居...
    }
}
```

**算法复杂度**:
- 时间: O(ef × m × log(ef)) 每层
- 空间: O(ef) 用于维护候选集

#### 3.1.4 双向连接与剪枝

**文件**: `src/hnsw.rs:158-173`

```rust
// 双向连接
for &(neighbor_id, dist) in &selected {
    self.layers[layer][id].push((neighbor_id, dist));
    self.layers[layer][neighbor_id].push((id, dist));
    
    // 剪枝: 超过 2*m 连接时截断
    if self.layers[layer][neighbor_id].len() > self.m * 2 {
        self.layers[layer][neighbor_id].sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap());
        self.layers[layer][neighbor_id].truncate(self.m * 2);
    }
}
```

### 3.2 NeuralMemoryStore 实现

#### 3.2.1 数据结构

**文件**: `src/store.rs:14-25`

```rust
pub struct NeuralMemoryStore {
    /// 所有存储的嵌入 (按插入顺序)
    embeddings: VecDeque<NeuralEmbedding>,
    /// 主题ID到索引的映射
    index: HashMap<String, Vec<usize>>,
    /// 最大容量
    capacity: usize,
    /// 已驱逐元素计数
    evicted_count: usize,
}
```

**设计决策**:
- 使用 `VecDeque` 而非 `Vec` 实现 O(1) 的头部驱逐
- 二级索引加速主题查询
- 逻辑索引 = 物理索引 + evicted_count

#### 3.2.2 驱逐策略

**文件**: `src/store.rs:149-177`

```rust
fn evict_oldest(&mut self) {
    let evicted = self.embeddings.pop_front().unwrap();
    self.evicted_count += 1;
    
    // 增量更新索引 (O(n) 而非 O(n^2))
    if let Some(ref subject_id) = evicted.metadata.subject_id {
        if let Some(indices) = self.index.get_mut(subject_id) {
            indices.retain(|&i| i != 0);
        }
    }
    
    // 所有索引减1
    for indices in self.index.values_mut() {
        for idx in indices.iter_mut() {
            *idx -= 1;
        }
    }
}
```

### 3.3 SessionMemory 实现

**文件**: `src/session.rs:31-42`

```rust
pub struct SessionMemory {
    store: NeuralMemoryStore,
    current_session: Option<String>,
    session_metadata: HashMap<String, SessionMetadata>,
    session_indices: HashMap<String, Vec<usize>>,
    session_counter: u64,
}
```

**功能**:
- 会话生命周期管理 (start/end)
- 自动会话切换 (开始新会话时自动结束旧会话)
- 元数据跟踪 (时间范围、认知状态集合)

### 3.4 LongitudinalTracker 实现

**文件**: `src/longitudinal.rs:21-28`

```rust
pub struct LongitudinalTracker {
    baseline_embeddings: Vec<NeuralEmbedding>,
    current_trajectory: Vec<NeuralEmbedding>,
    drift_threshold: f64,
}
```

**趋势检测算法**:

**文件**: `src/longitudinal.rs:77-123`

```rust
pub fn detect_trend(&self) -> TrendDirection {
    // 分半比较法
    let mid = self.current_trajectory.len() / 2;
    let first_mean = mean(&first_half_distances);
    let second_mean = mean(&second_half_distances);
    
    let diff = second_mean - first_mean;
    
    if diff.abs() < threshold * 0.1 {
        // 检测振荡: 符号变化次数 > 50%
        if sign_changes > diffs.len() / 2 {
            return TrendDirection::Oscillating;
        }
        TrendDirection::Stable
    } else if diff > 0.0 {
        TrendDirection::Degrading
    } else {
        TrendDirection::Improving
    }
}
```

### 3.5 持久化格式

#### 3.5.1 Bincode 格式

**文件**: `src/persistence.rs:22-52`

```rust
#[derive(Serialize, Deserialize)]
struct StoreSnapshot {
    embeddings: Vec<NeuralEmbedding>,
    capacity: usize,
}

pub fn save_store(store: &NeuralMemoryStore, path: &str) -> Result<()> {
    let bytes = bincode::serialize(&snapshot)?;
    std::fs::write(path, bytes)?;
}
```

#### 3.5.2 RVF (RuVector File) 格式

**文件**: `src/persistence.rs:55-86`

RVF 是一种自定义二进制格式，包含:
- 固定 22 字节头部 (magic + version + data_type + num_entries + embedding_dim + metadata_len)
- JSON 元数据段
- 二进制数据载荷

---

## 4. 关键代码路径与文件引用

### 4.1 基准测试代码路径

```
benches/benchmarks.rs
├── generate_embeddings()        # 行 16-21: 随机向量生成
├── build_hnsw()                 # 行 24-30: 索引构建辅助
├── euclidean_distance()         # 行 33-39: 距离计算
├── brute_force_knn()            # 行 42-55: 暴力搜索
├── bench_hnsw_insert()          # 行 57-79: 插入基准
├── bench_hnsw_search()          # 行 81-100: 搜索基准
└── bench_brute_force_nn()       # 行 102-120: 暴力搜索基准
```

### 4.2 被测代码路径

```
src/
├── lib.rs                       # 模块导出
├── hnsw.rs                      # HNSW 实现 (432行)
│   ├── HnswIndex 结构体         # 行 71-84
│   ├── new()                    # 行 91-100
│   ├── insert()                 # 行 103-186
│   ├── search()                 # 行 194-221
│   ├── select_layer()           # 行 243-252
│   └── search_layer()           # 行 255-334
├── store.rs                     # 内存存储 (374行)
│   ├── NeuralMemoryStore        # 行 14-25
│   ├── store()                  # 行 43-69
│   ├── query_nearest()          # 行 89-102
│   └── evict_oldest()           # 行 153-177
├── session.rs                   # 会话管理 (268行)
├── longitudinal.rs              # 纵向追踪 (268行)
└── persistence.rs               # 持久化 (187行)
```

### 4.3 依赖代码路径

```
../ruv-neural-core/src/
├── embedding.rs                 # NeuralEmbedding 定义
├── topology.rs                  # CognitiveState 枚举
├── error.rs                     # 错误类型
├── traits.rs                    # NeuralMemory trait
└── rvf.rs                       # RVF 格式定义
```

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 配置

**文件**: `Cargo.toml`

```toml
[dependencies]
ruv-neural-core = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
bincode = { workspace = true }
tracing = { workspace = true }

[dev-dependencies]
approx = { workspace = true }
rand = { workspace = true }
criterion = { workspace = true }

[[bench]]
name = "benchmarks"
harness = false
```

### 5.2 外部依赖分析

| 依赖 | 用途 | 版本来源 |
|------|------|----------|
| `criterion` | 基准测试框架 | workspace |
| `rand` | 随机向量生成 | workspace |
| `ruv-neural-core` | 核心类型定义 | workspace |
| `bincode` | 二进制序列化 | workspace |
| `serde` | 序列化框架 | workspace |

### 5.3 跨 crate 依赖关系

```
ruv-neural-memory
├── depends on: ruv-neural-core
│   ├── NeuralEmbedding
│   ├── CognitiveState
│   ├── RuvNeuralError
│   ├── NeuralMemory trait
│   └── RVF types
└── benches depend on: HnswIndex (pub export from lib.rs)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前实现的风险

#### 6.1.1 HNSW 实现风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **单线程限制** | 中 | `HnswIndex` 未实现 `Sync`，无法并发修改 |
| **无删除操作** | 中 | 仅支持插入，不支持向量删除或更新 |
| **层数硬编码** | 低 | `level.min(4)` 限制最大层数为4，可能限制大规模数据集性能 |
| **距离计算重复** | 低 | `search_layer` 中每次查询都重新计算距离，无缓存 |
| **f64 比较** | 低 | 使用 `partial_cmp().unwrap()` 可能在 NaN 时 panic |

#### 6.1.2 基准测试风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **样本数过低** | 中 | `sample_size(10)` 对插入测试可能导致高方差 |
| **无召回率测试** | 高 | 基准测试未验证 HNSW 搜索结果的正确性 |
| **固定维度** | 低 | 仅测试 64 维，未覆盖其他维度 |
| **无并发基准** | 中 | 未测试多线程查询性能 |
| **内存未预热** | 低 | 未考虑 CPU 缓存对结果的影响 |

#### 6.1.3 存储层风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **索引不一致** | 中 | 驱逐后索引更新逻辑复杂，可能存在边界错误 |
| **无持久化事务** | 中 | 持久化操作非原子性，崩溃可能导致数据损坏 |
| **RVF 版本兼容** | 低 | 未实现 RVF 版本迁移机制 |

### 6.2 边界条件

#### 6.2.1 HNSW 边界

```rust
// 空索引搜索
if self.embeddings.is_empty() { return Vec::new(); }

// 入口点越界检查
if self.entry_point >= self.embeddings.len() { return Vec::new(); }

// 层数边界
level.min(4)  // 硬编码上限
```

#### 6.2.2 存储边界

```rust
// 容量边界
if self.embeddings.len() >= self.capacity { self.evict_oldest(); }

// 维度一致性检查
if embedding.dimension != first.dimension { return Err(...); }
```

### 6.3 改进建议

#### 6.3.1 基准测试改进

1. **添加召回率验证基准**:
```rust
fn bench_hnsw_recall(c: &mut Criterion) {
    // 对比 HNSW 与暴力搜索的召回率
    let recall = compute_recall(&hnsw_results, &brute_force_results);
    assert!(recall > 0.95, "Recall {} below threshold", recall);
}
```

2. **扩展测试维度**:
   - 添加 128D, 256D, 512D 维度测试
   - 添加 100K, 1M 规模测试
   - 添加不同 `ef` 参数的影响分析

3. **并发基准**:
```rust
fn bench_concurrent_search(c: &mut Criterion) {
    // 使用 rayon 测试并发查询性能
}
```

#### 6.3.2 HNSW 实现改进

1. **添加删除支持**:
```rust
pub fn delete(&mut self, id: usize) -> Result<()> {
    // 标记删除 + 延迟清理
}
```

2. **并行构建**:
```rust
pub fn parallel_insert(&mut self, vectors: &[Vec<f64>]) {
    // 使用分块并行插入
}
```

3. **距离缓存优化**:
```rust
// 使用 LRU 缓存频繁查询的距离计算
```

#### 6.3.3 存储层改进

1. **事务性持久化**:
```rust
pub fn save_store_atomic(&self, path: &str) -> Result<()> {
    let temp_path = format!("{}.tmp", path);
    save_store(self, &temp_path)?;
    std::fs::rename(temp_path, path)?;
    Ok(())
}
```

2. **增量持久化**:
```rust
pub fn append_store(&self, path: &str, new_embeddings: &[NeuralEmbedding]) -> Result<()> {
    // 仅追加新数据，避免全量重写
}
```

### 6.4 性能优化机会

| 优化点 | 预期收益 | 实现复杂度 |
|--------|----------|------------|
| SIMD 距离计算 | 2-4x | 中 |
| 内存池分配 | 10-20% | 低 |
| 分层索引压缩 | 30-50% 内存节省 | 高 |
| 批量查询 API | 2-3x 吞吐提升 | 中 |
| 量化存储 (f64→f32) | 50% 内存节省 | 低 |

---

## 7. 测试覆盖分析

### 7.1 单元测试分布

| 模块 | 测试数量 | 覆盖率 |
|------|----------|--------|
| `hnsw.rs` | 5 | 基础功能 + 召回率测试 |
| `store.rs` | 7 | CRUD + 驱逐 + 查询 |
| `session.rs` | 5 | 生命周期 + 多会话 |
| `longitudinal.rs` | 6 | 趋势检测 + 异常评分 |
| `persistence.rs` | 2 | Bincode + RVF 往返 |

### 7.2 测试缺口

1. **无并发测试**: 未测试多线程环境下的安全性
2. **无大容量测试**: 未测试 100K+ 向量场景
3. **无错误注入测试**: 未测试 IO 错误处理
4. **无内存压力测试**: 未测试内存不足场景

---

## 8. 总结

`ruv-neural-memory/benches/` 目录提供了一个专注于 HNSW 向量搜索性能的基准测试套件。该套件使用 Criterion 框架，通过对比 HNSW 近似搜索与暴力搜索的性能，为系统性能优化提供了量化依据。

当前实现是一个**简化但功能完整**的 HNSW 索引，适用于中等规模（~100K 向量）的神经嵌入存储场景。主要限制包括缺乏并发支持、删除操作和高级优化（如 SIMD）。

基准测试本身存在召回率验证缺失和样本数过低的问题，建议在生产使用前进行增强。

---

*文档结束*
