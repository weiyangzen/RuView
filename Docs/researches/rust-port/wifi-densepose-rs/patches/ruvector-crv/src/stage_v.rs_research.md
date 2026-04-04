# stage_v.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/stage_v.rs`
- **大小**: 7,277 bytes
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV Stage V (Interrogation) 引擎 - 可微搜索与交叉引用

---

## 场景与职责

### 业务场景

CRV Stage V 是远程观察的第五阶段，观察者通过**探查性问题**深入信号线：

**探查目标**:
- 验证前期感知的准确性
- 发现目标的新方面
- 解决不同阶段的感知矛盾
- 强化可靠的信号线数据

**典型探查**:
- "Stage II 中描述的纹理与 Stage III 的哪个元素相关？"
- "目标的主要功能是什么？"
- "情感冲击的来源是什么？"

### 技术方案

使用 **Differentiable Search**（可微搜索）：
- **软注意力**: 使用 softmax 权重而非硬选择
- **温度参数**: 控制分布的尖锐程度
- **梯度友好**: 支持基于梯度的查询优化
- **交叉引用**: 发现不同阶段数据间的关联

### 核心职责

`StageVEngine` 负责：
1. 执行可微搜索找到最相关的候选条目
2. 计算软注意力权重
3. 跨阶段交叉引用发现关联
4. 编码探查结果为统一嵌入
5. 评估信号线响应强度

---

## 功能点目的

### 1. 可微搜索探查

```rust
pub fn probe(
    &self,
    query_embedding: &[f32],
    candidates: &[Vec<f32>],
    k: usize,
) -> CrvResult<SignalLineProbe>
```

**算法**:
```rust
let (top_candidates, attention_weights) = 
    differentiable_search(query_embedding, candidates, k, self.temperature);
```

**Differentiable Search 原理**:
1. 计算查询与所有候选的余弦相似度
2. 应用温度缩放的 softmax:
   ```
   weight_i = exp(sim_i / temperature) / Σ_j exp(sim_j / temperature)
   ```
3. 返回 top-k 候选及其注意力权重

**温度参数影响**:
- `temperature → 0`: 近似 argmax（硬选择）
- `temperature → ∞`: 均匀分布
- 默认: 1.0

### 2. 交叉引用分析

```rust
pub fn cross_reference(
    &self,
    from_stage: u8,
    from_entries: &[Vec<f32>],
    to_stage: u8,
    to_entries: &[Vec<f32>],
    threshold: f32,
) -> Vec<CrossReference>
```

**算法**:
1. 双重循环比较所有条目对
2. 计算余弦相似度
3. 过滤超过阈值的匹配
4. 按分数降序排序

**复杂度**: O(n × m)，其中 n=from_entries 数, m=to_entries 数

**用途**: 发现不同阶段的感知是否一致，例如：
- Stage I 的 "Manmade" gestalt 是否与 Stage III 的 "building" 元素对应？

### 3. 探查结果编码

```rust
pub fn encode(&self, data: &StageVData, all_embeddings: &[Vec<f32>]) -> CrvResult<Vec<f32>>
```

**算法**:
1. 初始化零向量
2. 对每个探查结果：
   - 按注意力权重加权累加候选嵌入
3. 按探查数量归一化

**数学**:
```
embedding[i] = Σ_probe Σ_candidate (emb[candidate][i] × weight) / num_probes
```

### 4. 信号强度评估

```rust
pub fn signal_strength(&self, embedding: &[f32]) -> f32
```

**实现**: L2 范数
```rust
embedding.iter().map(|x| x * x).sum::<f32>().sqrt()
```

**解释**:
- 高范数 → 信号线响应强烈
- 低范数 → 信号微弱或模糊

---

## 具体技术实现

### 数据结构

```rust
#[derive(Debug, Clone)]
pub struct StageVEngine {
    dim: usize,           // 嵌入维度
    temperature: f32,     // 可微搜索温度
}

// 探查结果
pub struct SignalLineProbe {
    pub query: String,              // 探查问题
    pub target_stage: u8,           // 目标阶段
    pub attention_weights: Vec<f32>, // 注意力权重
    pub top_candidates: Vec<usize>, // top-k 候选索引
}

// 交叉引用
pub struct CrossReference {
    pub from_stage: u8,     // 源阶段
    pub from_entry: usize,  // 源条目索引
    pub to_stage: u8,       // 目标阶段
    pub to_entry: usize,    // 目标条目索引
    pub score: f32,         // 相似度分数
}

// Stage V 数据汇总
pub struct StageVData {
    pub probes: Vec<SignalLineProbe>,
    pub cross_references: Vec<CrossReference>,
}
```

### 外部依赖

```rust
use ruvector_gnn::search::{cosine_similarity, differentiable_search};
```

| 函数 | 来源 | 用途 |
|------|------|------|
| `differentiable_search` | ruvector-gnn | 可微搜索核心算法 |
| `cosine_similarity` | ruvector-gnn | 相似度计算 |

### 配置参数

```rust
// CrvConfig
pub struct CrvConfig {
    pub dimensions: usize,           // 嵌入维度
    pub search_temperature: f32,     // 搜索温度 (默认 1.0)
    pub convergence_threshold: f32,  // 交叉引用阈值 (默认 0.75)
    // ...
}
```

---

## 关键代码路径与文件引用

### 调用链

```
CrvSessionManager::run_stage_v (session.rs:165)
└── StageVEngine::probe (stage_v.rs:40)
    └── differentiable_search (ruvector-gnn)
        └── softmax with temperature scaling

CrvSessionManager::run_stage_v (交叉引用部分)
└── StageVEngine::cross_reference (stage_v.rs:68)
    └── cosine_similarity (ruvector-gnn)

CrvSessionManager::run_stage_v (编码部分)
└── StageVEngine::encode (stage_v.rs:110)
```

### 会话管理器集成

在 `session.rs:165-241` 中，`run_stage_v` 方法：

1. **筛选候选**: 按目标阶段过滤条目
   ```rust
   let stage_entries: Vec<Vec<f32>> = session.entries
       .iter()
       .filter(|e| e.stage == *target_stage)
       .map(|e| e.embedding.clone())
       .collect();
   ```

2. **执行探查**: 对每个查询调用 `probe`

3. **交叉引用**: 对所有阶段对 (1-2, 1-3, 1-4, 2-3, 2-4, 3-4) 调用 `cross_reference`

4. **编码结果**: 调用 `encode` 生成 Stage V 嵌入

---

## 依赖与外部交互

### 输入数据流

```
探查查询: [(query_text, target_stage, query_embedding)]
    ↓
StageVEngine::probe
    ├── query_embedding (来自外部查询编码)
    ├── candidates (来自 session.entries 筛选)
    └── k (top-k 参数)
        ↓
SignalLineProbe {
    query: query_text,
    target_stage: target_stage,
    attention_weights: [0.5, 0.3, 0.2, ...],  // softmax 输出
    top_candidates: [0, 5, 2, ...],           // 按权重排序的索引
}
```

### 交叉引用数据流

```
from_entries (Stage X) ──┐
                         ├──> cross_reference ──> Vec<CrossReference>
to_entries (Stage Y) ────┘
```

---

## 风险、边界与改进建议

### 当前风险

1. **温度敏感性**: 默认温度 1.0 可能不适合所有数据分布
2. **阈值硬编码**: 交叉引用阈值来自配置，但可能阶段依赖
3. **无查询编码**: 假设 query_embedding 已预计算，无内置查询编码器
4. **暴力交叉引用**: O(n×m) 复杂度，大规模数据时性能问题

### 边界情况

| 场景 | 行为 | 评估 |
|------|------|------|
| candidates 为空 | 返回 `EmptyInput` 错误 | ✅ 合理 |
| k > candidates.len() | `differentiable_search` 处理 | ⚠️ 依赖外部实现 |
| 查询与候选维度不匹配 | 在 `differentiable_search` 中处理 | ⚠️ 依赖外部实现 |
| from/to entries 为空 | 返回空向量 | ✅ 合理 |
| 所有相似度 < threshold | 返回空向量 | ✅ 合理 |
| probes 为空 | 编码返回 `EmptyInput` 错误 | ✅ 合理 |

### 数值考虑

**Softmax 数值稳定性**:
```rust
// differentiable_search 内部可能实现
let max_sim = similarities.iter().max();
let exp_sims: Vec<f32> = similarities
    .iter()
    .map(|s| ((s - max_sim) / temperature).exp())
    .collect();
```

### 改进建议

1. **自适应温度**:
   ```rust
   pub fn probe_with_auto_temperature(
       &self,
       query: &[f32],
       candidates: &[Vec<f32>],
       k: usize,
   ) -> CrvResult<SignalLineProbe> {
       // 基于候选分布的熵自动调整温度
       let entropy = compute_entropy(&similarities);
       let temperature = if entropy > threshold { 2.0 } else { 0.5 };
       // ...
   }
   ```

2. **查询编码器**:
   ```rust
   pub struct StageVEngine {
       // ...
       query_encoder: Box<dyn Fn(&str) -> Vec<f32>>,
   }
   
   pub fn probe_text(&self, query_text: &str, candidates: &[Vec<f32>], k: usize) 
       -> CrvResult<SignalLineProbe> {
       let query_embedding = (self.query_encoder)(query_text);
       self.probe(&query_embedding, candidates, k)
   }
   ```

3. **近似交叉引用**:
   ```rust
   pub fn cross_reference_fast(
       &self,
       from_entries: &[Vec<f32>],
       to_entries: &[Vec<f32>],
       threshold: f32,
   ) -> Vec<CrossReference> {
       // 使用 HNSW 索引加速
       let index = HnswIndex::new(to_entries);
       for from_emb in from_entries {
           let neighbors = index.search(from_emb, k=10);
           // 过滤阈值...
       }
   }
   ```

4. **多跳推理**:
   ```rust
   pub fn multi_hop_probe(
       &self,
       initial_query: &[f32],
       candidates: &[Vec<f32>],
       hops: usize,
   ) -> Vec<SignalLineProbe> {
       // 迭代探查：使用上一跳结果作为下一跳查询
   }
   ```

5. **注意力可视化**:
   ```rust
   #[cfg(feature = "viz")]
   pub fn visualize_attention(&self, probe: &SignalLineProbe) -> Vec<u8> {
       // 生成注意力热力图
   }
   ```

6. **批量探查**:
   ```rust
   pub fn probe_batch(
       &self,
       queries: &[&[f32]],
       candidates: &[Vec<f32>],
       k: usize,
   ) -> Vec<CrvResult<SignalLineProbe>> {
       // 并行处理多个查询
   }
   ```

7. **阶段特定阈值**:
   ```rust
   pub struct CrossReferenceConfig {
       pub thresholds: HashMap<(u8, u8), f32>,  // (from, to) -> threshold
   }
   ```

8. **不确定性估计**:
   ```rust
   pub struct SignalLineProbe {
       // ...
       pub confidence: f32,  // 基于注意力熵的置信度
   }
   ```

9. **对比学习支持**:
   ```rust
   pub fn contrastive_probe(
       &self,
       positive_query: &[f32],
       negative_queries: &[Vec<f32>],
       candidates: &[Vec<f32>],
   ) -> SignalLineProbe {
       // 对比正负查询优化注意力分布
   }
   ```

10. **解释性输出**:
    ```rust
    pub fn explain_probe(&self, probe: &SignalLineProbe) -> String {
        format!("Query '{}' most relevant to entries {:?} with confidence {:.2}",
            probe.query, probe.top_candidates, probe.attention_weights[0])
    }
    ```
