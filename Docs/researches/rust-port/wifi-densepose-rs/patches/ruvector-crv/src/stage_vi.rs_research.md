# stage_vi.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/patches/ruvector-crv/src/stage_vi.rs`
- **大小**: 12,969 bytes
- **所属 crate**: ruvector-crv v0.1.1
- **用途**: CRV Stage VI (3D Model) 建模器 - MinCut 图分割

---

## 场景与职责

### 业务场景

CRV Stage VI 是远程观察的最终阶段，构建目标的**综合3D模型**：

**综合目标**:
- 整合所有前期阶段的数据（I-V）
- 识别目标的不同方面/组件
- 分离独立的感知聚类
- 生成整体目标描述

**挑战**: 多个阶段的数据可能描述目标的不同方面，需要自动发现这些自然分组。

### 技术方案

使用 **MinCut (最小割)** 图分割算法：
- **节点**: 所有会话条目（各阶段的嵌入）
- **边**: 基于余弦相似度的加权连接
- **MinCut**: 找到最小代价的图分割
- **分区**: 每个连通分量代表目标的一个方面

### 核心职责

`StageVIModeler` 负责：
1. 从嵌入构建相似度图
2. 执行 MinCut 分割
3. 识别目标的不同方面（partitions）
4. 计算每个分区的质心和分离强度
5. 编码分区结果为统一嵌入

---

## 功能点目的

### 1. 相似度图构建

```rust
fn build_similarity_graph(&self, embeddings: &[Vec<f32>]) -> Vec<(u64, u64, f64)>
```

**算法**:
1. 对每对嵌入 (i, j):
   - 计算余弦相似度
   - 如果相似度 > `edge_threshold` (0.2):
     - 添加边 (i+1, j+1, similarity)

**注意**: 使用 1-based 索引（MinCut 算法要求）

**边权重设计**:
- 阈值 0.2 较低，捕获弱关系
- 高相似度 = 强连接 = 难分割
- 低相似度 = 弱连接 = 易分割

### 2. MinCut 分割

```rust
pub fn partition(
    &self,
    embeddings: &[Vec<f32>],
    stage_labels: &[(u8, usize)],
) -> CrvResult<StageVIData>
```

**算法流程**:

1. **边界情况处理**:
   - 0 个嵌入 → 返回空分区
   - 1 个嵌入 → 单分区

2. **构建图**:
   ```rust
   let edges = self.build_similarity_graph(embeddings);
   ```

3. **无边情况**:
   - 如果 edges 为空（所有相似度 < 0.2）
   - 每个嵌入作为独立分区

4. **MinCut 计算**:
   ```rust
   let mincut = MinCutBuilder::new()
       .exact()
       .with_edges(edges.clone())
       .build()?;
   
   let cut_value = mincut.min_cut_value();
   ```

5. **二分分割**:
   ```rust
   let (group_a, group_b) = self.bisect_by_similarity(embeddings);
   ```

6. **构建分区**:
   - 计算每组的质心
   - 记录成员条目的阶段标签
   - 设置分离强度 = cut_value

### 3. 基于相似度的二分

```rust
fn bisect_by_similarity(&self, embeddings: &[Vec<f32>]) -> (Vec<usize>, Vec<usize>)
```

**算法**:
1. 找到最不相似的一对嵌入作为种子
   ```rust
   for i in 0..n {
       for j in (i+1)..n {
           if similarity(i, j) < min_sim {
               seed_a = i; seed_b = j;
           }
       }
   }
   ```

2. 将其他嵌入分配到更近的种子
   ```rust
   for i in 0..n {
       if sim(i, seed_a) >= sim(i, seed_b) {
           group_a.push(i);
       } else {
           group_b.push(i);
       }
   }
   ```

**目的**: 最大化组间差异，最小化组内差异

### 4. 质心计算

```rust
fn compute_centroid(&self, embeddings: &[&[f32]]) -> Vec<f32>
```

**算法**: 简单均值
```rust
for emb in embeddings {
    for (i, &v) in emb.iter().enumerate() {
        centroid[i] += v;
    }
}
for v in &mut centroid {
    *v /= n as f32;
}
```

### 5. 分区编码

```rust
pub fn encode(&self, data: &StageVIData) -> CrvResult<Vec<f32>>
```

**算法**:
1. 按置信度和成员数加权
   ```rust
   weight = confidence * member_entries.len() as f32
   ```

2. 加权累加各分区质心

3. 归一化

**目的**: 生成代表整体目标综合视图的嵌入

---

## 具体技术实现

### 数据结构

```rust
#[derive(Debug, Clone)]
pub struct StageVIModeler {
    dim: usize,              // 嵌入维度
    edge_threshold: f32,     // 边创建阈值 (0.2)
}

// 分区结果
pub struct TargetPartition {
    pub label: String,                    // 分区标签
    pub member_entries: Vec<(u8, usize)>, // (阶段, 条目索引) 列表
    pub centroid: Vec<f32>,               // 质心嵌入
    pub separation_strength: f32,         // MinCut 值
}

// Stage VI 数据汇总
pub struct StageVIData {
    pub partitions: Vec<TargetPartition>,
    pub composite_description: String,
    pub partition_confidence: Vec<f32>,
}
```

### 外部依赖

```rust
use ruvector_gnn::search::cosine_similarity;
use ruvector_mincut::prelude::*;
```

| 类型 | 来源 | 用途 |
|------|------|------|
| `cosine_similarity` | ruvector-gnn | 相似度计算 |
| `MinCutBuilder` | ruvector-mincut | MinCut 算法构建器 |
| `MinCut` | ruvector-mincut | MinCut 实例 |

### MinCut 使用

```rust
let mincut_result = MinCutBuilder::new()
    .exact()           // 精确算法
    .with_edges(edges) // 添加边
    .build();          // 构建 MinCut 实例

match mincut_result {
    Ok(mc) => {
        let cut_value = mc.min_cut_value();
        // 使用 cut_value...
    }
    Err(_) => {
        // 回退：单分区
    }
}
```

---

## 关键代码路径与文件引用

### 调用链

```
CrvSessionManager::run_stage_vi (session.rs:245)
└── StageVIModeler::partition (stage_vi.rs:86)
    ├── build_similarity_graph (stage_vi.rs:42)
    │   └── cosine_similarity (ruvector-gnn)
    ├── MinCutBuilder::new() (ruvector-mincut)
    │   ├── .exact()
    │   ├── .with_edges(edges)
    │   └── .build()
    ├── bisect_by_similarity (stage_vi.rs:228)
    │   └── cosine_similarity
    ├── compute_centroid (stage_vi.rs:61)
    └── 构建 StageVIData

CrvSessionManager::run_stage_vi (编码部分)
└── StageVIModeler::encode (stage_vi.rs:284)
```

### 会话管理器集成

在 `session.rs:245-266` 中，`run_stage_vi` 方法：

1. **收集数据**:
   ```rust
   let embeddings: Vec<Vec<f32>> = session.entries
       .iter()
       .map(|e| e.embedding.clone())
       .collect();
   
   let labels: Vec<(u8, usize)> = session.entries
       .iter()
       .map(|e| (e.stage, e.entry_index))
       .collect();
   ```

2. **执行分区**:
   ```rust
   let stage_vi_data = self.stage_vi.partition(&embeddings, &labels)?;
   ```

3. **编码结果**:
   ```rust
   let embedding = self.stage_vi.encode(&stage_vi_data)?;
   self.add_entry(session_id, 6, embedding, HashMap::new())?;
   ```

---

## 依赖与外部交互

### 配置参数

```rust
impl StageVIModeler {
    pub fn new(config: &CrvConfig) -> Self {
        Self {
            dim: config.dimensions,
            edge_threshold: 0.2,  // 硬编码
        }
    }
}
```

### 数据流

```
embeddings[] ──┐
               ├──> partition() ──> StageVIData
stage_labels[]─┘           │
                           ▼
              ┌──────────────────────┐
              │ 相似度图              │
              │ 节点: embeddings      │
              │ 边: similarity > 0.2  │
              └──────────────────────┘
                           │
                           ▼
              ┌──────────────────────┐
              │ MinCut 分割           │
              │ cut_value             │
              └──────────────────────┘
                           │
                           ▼
              ┌──────────────────────┐
              │ bisect_by_similarity  │
              │ group_a, group_b      │
              └──────────────────────┘
                           │
                           ▼
              ┌──────────────────────┐
              │ TargetPartition[]     │
              │ - primary-aspect      │
              │ - secondary-aspect    │
              └──────────────────────┘
```

---

## 风险、边界与改进建议

### 当前风险

1. **硬编码边阈值**: 0.2 可能不适合所有数据分布
2. **固定二分**: 始终分为两组，无法发现更多方面
3. **MinCut 失败回退**: 失败时返回单分区，可能丢失信息
4. **质心简单平均**: 未考虑嵌入的方向性（在超球面上）

### 边界情况

| 场景 | 行为 | 评估 |
|------|------|------|
| 0 个嵌入 | 返回单分区（空质心） | ✅ 合理 |
| 1 个嵌入 | 返回单分区 | ✅ 合理 |
| 所有相似度 < 0.2 | 每个嵌入独立分区 | ⚠️ 可能过度分割 |
| MinCut 构建失败 | 回退到单分区 | ⚠️ 信息丢失 |
| 空 partitions | 编码返回错误 | ✅ 合理 |

### 数值考虑

**置信度计算**:
```rust
let conf = if total_edges > 0.0 {
    (cut_value as f32 / total_edges).min(1.0)
} else {
    0.5
};
```

- 高 cut_value / edges 比 → 高置信度（强分离）
- 问题：cut_value 和 edges 的量纲不同

### 改进建议

1. **自适应边阈值**:
   ```rust
   pub fn estimate_threshold(&self, embeddings: &[Vec<f32>]) -> f32 {
       // 基于相似度分布的百分位数
       let similarities = compute_all_pairs_similarity(embeddings);
       percentile(&similarities, 25.0)  // 25th percentile
   }
   ```

2. **多分区支持**:
   ```rust
   pub fn partition_multi(
       &self,
       embeddings: &[Vec<f32>],
       stage_labels: &[(u8, usize)],
       num_partitions: usize,
   ) -> CrvResult<StageVIData> {
       // 使用谱聚类或层次聚类
   }
   ```

3. **超球面质心**:
   ```rust
   fn compute_centroid_hyperbolic(&self, embeddings: &[&[f32]]) -> Vec<f32> {
       // 使用 Stage I 的 frechet_mean 在双曲空间计算
   }
   ```

4. **迭代分割**:
   ```rust
   pub fn partition_recursive(
       &self,
       embeddings: &[Vec<f32>],
       max_depth: usize,
   ) -> Vec<TargetPartition> {
       // 递归二分直到满足停止条件
   }
   ```

5. **图可视化**:
   ```rust
   #[cfg(feature = "viz")]
   pub fn visualize_graph(&self, embeddings: &[Vec<f32>]) -> Vec<u8> {
       // 生成图可视化，显示边权重和分区
   }
   ```

6. **一致性检查**:
   ```rust
   pub fn validate_partition(&self, partition: &StageVIData) -> Vec<String> {
       // 检查分区的合理性
       // - 每个分区至少有一个条目
       // - 阶段分布合理
       // - 分离强度在合理范围
   }
   ```

7. **动态分区标签**:
   ```rust
   fn generate_partition_label(&self, partition: &TargetPartition) -> String {
       // 基于阶段组成生成描述性标签
       // e.g., "Stage-I-II-composite", "Stage-III-IV-spatial-emotional"
   }
   ```

8. **不确定性量化**:
   ```rust
   pub fn partition_with_uncertainty(
       &self,
       embeddings: &[Vec<f32>],
   ) -> (StageVIData, Vec<f32>) {
       // 多次运行（带扰动），返回均值和方差
   }
   ```

9. **与 Stage V 集成**:
   ```rust
   pub fn partition_guided(
       &self,
       embeddings: &[Vec<f32>],
       probes: &[SignalLineProbe],  // 来自 Stage V
   ) -> StageVIData {
       // 使用探查结果指导分区
   }
   ```

10. **增量更新**:
    ```rust
    pub fn update_partition(
        &mut self,
        existing: &StageVIData,
        new_embeddings: &[Vec<f32>],
    ) -> StageVIData {
        // 增量更新分区，而非重新计算
    }
    ```
