# store.rs 深度研究文档

## 场景与职责

`store.rs` 实现 `NeuralMemoryStore`，是 `ruv-neural-memory` crate 的基础存储组件。提供内存中的神经嵌入存储，支持基于内容的查询（最近邻、状态、受试者、时间范围）和 LRU 淘汰策略。

**核心职责：**
- 存储神经嵌入向量及其元数据
- 提供多种查询模式（最近邻、状态、受试者、时间）
- 实现固定容量的 LRU 淘汰
- 实现 `NeuralMemory` trait 与管道集成

**应用场景：**
- 实时神经数据缓存
- 短期记忆缓冲区
- 批处理数据暂存
- 查询服务的后端存储

## 功能点目的

### 1. 内存存储结构 (`NeuralMemoryStore`)

```rust
pub struct NeuralMemoryStore {
    embeddings: VecDeque<NeuralEmbedding>,  // 存储主体
    index: HashMap<String, Vec<usize>>,     // subject_id → 索引
    capacity: usize,                        // 最大容量
    evicted_count: usize,                   // 淘汰计数（逻辑索引偏移）
}
```

使用 `VecDeque` 实现 O(1) 的头部淘汰，避免 `Vec::remove(0)` 的 O(n) 开销。

### 2. 固定容量管理

当存储达到容量上限时，自动淘汰最旧的嵌入：

```rust
pub fn store(&mut self, embedding: NeuralEmbedding) -> Result<usize> {
    if self.embeddings.len() >= self.capacity {
        self.evict_oldest();
    }
    // ...
}
```

### 3. 多维度查询

| 查询类型 | 方法 | 实现方式 |
|----------|------|----------|
| 最近邻 | `query_nearest` | 暴力欧氏距离计算 |
| 按状态 | `query_by_state` | 线性扫描过滤 |
| 按受试者 | `query_by_subject` | HashMap 索引 |
| 按时间 | `query_time_range` | 线性扫描过滤 |

### 4. Trait 实现

实现 `ruv_neural_core::traits::NeuralMemory`，与管道其他组件集成：

```rust
impl NeuralMemory for NeuralMemoryStore {
    fn store(&mut self, embedding: &NeuralEmbedding) -> Result<()>;
    fn query_nearest(&self, embedding: &NeuralEmbedding, k: usize) 
        -> Result<Vec<NeuralEmbedding>>;
    fn query_by_state(&self, state: CognitiveState) -> Result<Vec<NeuralEmbedding>>;
}
```

## 具体技术实现

### 存储操作

```rust
pub fn store(&mut self, embedding: NeuralEmbedding) -> Result<usize> {
    // 1. 维度一致性检查
    if let Some(first) = self.embeddings.front() {
        if embedding.dimension != first.dimension {
            return Err(RuvNeuralError::DimensionMismatch {
                expected: first.dimension,
                got: embedding.dimension,
            });
        }
    }

    // 2. 容量检查与淘汰
    if self.embeddings.len() >= self.capacity {
        self.evict_oldest();
    }

    // 3. 计算索引并更新 subject 索引
    let idx = self.embeddings.len();
    if let Some(ref subject_id) = embedding.metadata.subject_id {
        self.index
            .entry(subject_id.clone())
            .or_default()
            .push(idx);
    }

    // 4. 存储嵌入
    self.embeddings.push_back(embedding);
    Ok(idx)
}
```

### 淘汰机制

```rust
fn evict_oldest(&mut self) {
    if self.embeddings.is_empty() {
        return;
    }

    // 1. O(1) 头部移除
    let evicted = self.embeddings.pop_front().unwrap();
    self.evicted_count += 1;

    // 2. 从 subject 索引中移除
    if let Some(ref subject_id) = evicted.metadata.subject_id {
        if let Some(indices) = self.index.get_mut(subject_id) {
            indices.retain(|&i| i != 0);
        }
    }

    // 3. 调整所有索引（因为头部被移除）
    for indices in self.index.values_mut() {
        for idx in indices.iter_mut() {
            *idx -= 1;
        }
    }

    // 4. 清理空条目
    self.index.retain(|_, v| !v.is_empty());
}
```

**关键点**：通过递减所有索引来维护一致性，避免重建整个索引。

### 暴力最近邻搜索

```rust
pub fn query_nearest(&self, query: &NeuralEmbedding, k: usize) 
    -> Vec<(usize, f64)> {
    let mut distances: Vec<(usize, f64)> = self
        .embeddings
        .iter()
        .enumerate()
        .filter_map(|(i, emb)| {
            emb.euclidean_distance(query).ok().map(|d| (i, d))
        })
        .collect();

    distances.sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap_or(std::cmp::Ordering::Equal));
    distances.truncate(k);
    distances
}
```

**复杂度**: O(N × D + N log N)，N 是存储大小，D 是维度。

### 状态查询

```rust
pub fn query_by_state(&self, state: CognitiveState) -> Vec<&NeuralEmbedding> {
    self.embeddings
        .iter()
        .filter(|e| e.metadata.cognitive_state == Some(state))
        .collect()
}
```

### 受试者查询（索引优化）

```rust
pub fn query_by_subject(&self, subject_id: &str) -> Vec<&NeuralEmbedding> {
    match self.index.get(subject_id) {
        Some(indices) => indices
            .iter()
            .filter_map(|&i| self.embeddings.get(i))
            .collect(),
        None => Vec::new(),
    }
}
```

使用预建的 HashMap 索引，避免全表扫描。

### 时间范围查询

```rust
pub fn query_time_range(&self, start: f64, end: f64) -> Vec<&NeuralEmbedding> {
    self.embeddings
        .iter()
        .filter(|e| e.timestamp >= start && e.timestamp <= end)
        .collect()
}
```

### Trait 实现细节

```rust
impl NeuralMemory for NeuralMemoryStore {
    fn store(&mut self, embedding: &NeuralEmbedding) -> Result<()> {
        NeuralMemoryStore::store(self, embedding.clone())?;
        Ok(())
    }

    fn query_nearest(&self, embedding: &NeuralEmbedding, k: usize) 
        -> Result<Vec<NeuralEmbedding>> {
        let results = NeuralMemoryStore::query_nearest(self, embedding, k);
        Ok(results.into_iter().filter_map(|(i, _)| self.get(i).cloned()).collect())
    }

    fn query_by_state(&self, state: CognitiveState) -> Result<Vec<NeuralEmbedding>> {
        Ok(NeuralMemoryStore::query_by_state(self).into_iter().cloned().collect())
    }
}
```

注意：trait 方法返回克隆的向量，而直接方法返回引用。

## 关键代码路径与文件引用

### API 方法映射

| 方法 | 功能 | 行号 |
|------|------|------|
| `new` | 创建存储 | 27-36 |
| `store` | 存储嵌入 | 38-69 |
| `get` | 按索引获取 | 71-74 |
| `len` / `is_empty` | 大小查询 | 76-84 |
| `query_nearest` | 最近邻查询 | 86-102 |
| `query_by_state` | 状态查询 | 104-110 |
| `query_by_subject` | 受试者查询 | 112-121 |
| `query_time_range` | 时间范围查询 | 123-129 |
| `embeddings_iter` / `embeddings` | 迭代器访问 | 131-142 |
| `capacity` | 容量查询 | 144-147 |
| `evict_oldest` | 淘汰最旧 | 149-177 |

### Trait 实现

| Trait | 方法 | 行号 |
|-------|------|------|
| `NeuralMemory` | `store` | 180-184 |
| `NeuralMemory` | `query_nearest` | 186-196 |
| `NeuralMemory` | `query_by_state` | 198-204 |

### 测试覆盖

| 测试用例 | 验证内容 | 行号 |
|----------|----------|------|
| `store_and_retrieve` | 基本存储和检索 | 246-256 |
| `nearest_neighbor_returns_correct_results` | 最近邻正确性 | 258-277 |
| `query_by_state_filters_correctly` | 状态过滤 | 279-309 |
| `query_by_subject` | 受试者查询 | 311-332 |
| `query_time_range` | 时间范围查询 | 334-353 |
| `capacity_eviction` | 容量淘汰 | 355-373 |

### 测试辅助函数

```rust
fn make_embedding(vector: Vec<f64>, subject: &str, timestamp: f64) -> NeuralEmbedding
fn make_embedding_with_state(vector: Vec<f64>, state: CognitiveState, timestamp: f64) 
    -> NeuralEmbedding
```

## 依赖与外部交互

### 外部依赖

```rust
use std::collections::{HashMap, VecDeque};
use ruv_neural_core::embedding::NeuralEmbedding;
use ruv_neural_core::error::Result;
use ruv_neural_core::topology::CognitiveState;
use ruv_neural_core::traits::NeuralMemory;
```

### 核心类型使用

| 类型 | 来源 | 用途 |
|------|------|------|
| `NeuralEmbedding` | `ruv_neural_core::embedding` | 存储数据单元 |
| `CognitiveState` | `ruv_neural_core::topology` | 查询条件 |
| `NeuralMemory` | `ruv_neural_core::traits` | Trait 实现 |
| `RuvNeuralError` | `ruv_neural_core::error` | 错误处理 |

### 调用关系

**公开接口：**
```rust
// lib.rs
pub use store::NeuralMemoryStore;
```

**使用示例：**
```rust
use ruv_neural_memory::NeuralMemoryStore;

let mut store = NeuralMemoryStore::new(1000);

// 存储
let idx = store.store(embedding)?;

// 查询
let nearest = store.query_nearest(&query, 10);
let by_subject = store.query_by_subject("subject-001");
let by_state = store.query_by_state(CognitiveState::Focused);
let by_time = store.query_time_range(0.0, 100.0);
```

**被调用方：**
- `SessionMemory`: 作为底层存储
- `persistence`: 序列化/反序列化
- 下游应用: 直接使用

## 风险、边界与改进建议

### 已知限制

1. **查询性能**: 暴力最近邻 O(N) 复杂度，大数据集性能差
2. **时间查询**: 线性扫描，无时间索引
3. **状态查询**: 线性扫描，无状态索引
4. **单线程**: 无并发控制
5. **内存限制**: 纯内存存储，无磁盘溢出

### 边界条件

| 场景 | 行为 |
|------|------|
| 维度不匹配 | 返回 `RuvNeuralError::DimensionMismatch` |
| 空存储查询 | 返回空结果 |
| 容量为0 | 无法存储任何数据 |
| 淘汰后索引访问 | 返回 `None`（索引失效） |
| k > N 最近邻 | 返回所有 N 个结果 |

### 改进建议

1. **HNSW 集成**:
   ```rust
   pub struct NeuralMemoryStore {
       embeddings: VecDeque<NeuralEmbedding>,
       index: HashMap<String, Vec<usize>>,
       hnsw: Option<HnswIndex>,  // 可选的 HNSW 索引
       // ...
   }
   
   pub fn build_hnsw_index(&mut self) {
       // 构建 HNSW 索引加速查询
   }
   ```

2. **时间索引**:
   ```rust
   time_index: BTreeMap<f64, Vec<usize>>,  // 时间戳 → 索引
   
   pub fn query_time_range(&self, start: f64, end: f64) -> Vec<&NeuralEmbedding> {
       // 使用 BTreeMap 范围查询 O(log N + M)
   }
   ```

3. **状态索引**:
   ```rust
   state_index: HashMap<CognitiveState, Vec<usize>>,
   ```

4. **并发安全**:
   ```rust
   pub struct NeuralMemoryStore {
       embeddings: RwLock<VecDeque<NeuralEmbedding>>,
       index: RwLock<HashMap<String, Vec<usize>>>,
       // ...
   }
   ```

5. **磁盘溢出**:
   ```rust
   pub struct NeuralMemoryStore {
       // ...
       disk_backend: Option<DiskBackend>,
       hot_data_threshold: usize,
   }
   ```

6. **批量操作**:
   ```rust
   pub fn store_batch(&mut self, embeddings: Vec<NeuralEmbedding>) 
       -> Result<Vec<usize>> {
       // 批量插入优化
   }
   ```

7. **索引持久化**:
   ```rust
   pub struct StoreSnapshot {
       embeddings: Vec<NeuralEmbedding>,
       index: HashMap<String, Vec<usize>>,  // 同时保存索引
       capacity: usize,
   }
   ```

### 性能优化路径

| 优化 | 当前 | 目标 | 方法 |
|------|------|------|------|
| 最近邻 | O(N) | O(log N) | HNSW 索引 |
| 时间查询 | O(N) | O(log N + M) | BTreeMap |
| 状态查询 | O(N) | O(1) | HashMap 索引 |
| 内存使用 | 100% | 50% | 量化压缩 |

### 架构建议

考虑将存储和索引分离：

```rust
pub trait Index {
    fn insert(&mut self, id: usize, embedding: &NeuralEmbedding);
    fn search(&self, query: &NeuralEmbedding, k: usize) -> Vec<usize>;
}

pub struct NeuralMemoryStore<I: Index> {
    embeddings: VecDeque<NeuralEmbedding>,
    index: I,
    // ...
}

// 使用示例
type BruteForceStore = NeuralMemoryStore<BruteForceIndex>;
type HnswStore = NeuralMemoryStore<HnswIndex>;
```
