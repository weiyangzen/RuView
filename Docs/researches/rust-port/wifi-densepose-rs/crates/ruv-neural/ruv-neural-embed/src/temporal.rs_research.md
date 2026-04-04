# temporal.rs 深度研究文档

## 场景与职责

`temporal.rs` 实现了**时序图嵌入生成器**，通过整合历史上下文信息增强脑图序列的表示。该模块是神经嵌入管道的**时序建模层**，捕获脑连接模式的动态演变特征，适用于分析脑状态转换和时序模式识别。

### 核心使用场景
1. **脑状态转换检测**：识别认知状态随时间的变化
2. **时序聚类**：发现重复出现的脑活动模式序列
3. **预测建模**：基于历史嵌入预测未来脑状态
4. **异常检测**：识别偏离正常时序模式的异常活动

### 时序建模特点
- **滑动窗口**：使用最近 N 个历史嵌入作为上下文
- **指数衰减**：近期历史权重更高，远期逐渐遗忘
- **增量计算**：支持在线流式处理

---

## 功能点目的

### 1. 时序上下文编码 (embed_with_context)
- **目的**：将单个图嵌入与其历史上下文结合
- **输出格式**：[当前嵌入 | 历史加权平均]
- **优势**：输出维度固定（2 * base_dim），与历史长度无关

### 2. 序列嵌入 (embed_sequence)
- **目的**：处理完整的脑图时间序列
- **机制**：顺序处理，维护历史状态
- **输出**：`EmbeddingTrajectory`（嵌入轨迹）

### 3. 指数衰减加权 (compute_context)
- **目的**：实现可配置的遗忘曲线
- **公式**：weight_i = decay^i，i 为距离当前的时间步
- **参数**：decay ∈ (0.01, 1.0]，默认 0.8

---

## 具体技术实现

### 关键数据结构

```rust
pub struct TemporalEmbedder {
    base_embedder: Box<dyn EmbeddingGenerator>,  // 基础嵌入器
    window_size: usize,                          // 历史窗口大小
    decay: f64,                                  // 指数衰减因子
}
```

**设计决策**：
- 使用 `Box<dyn>` 允许任意基础嵌入器
- 窗口大小在构造时确定，不可动态调整
- 衰减因子可通过 `with_decay()` 链式设置

### 核心算法详解

#### 1. 序列嵌入流程
```rust
pub fn embed_sequence(&self, sequence: &BrainGraphSequence) -> Result<EmbeddingTrajectory> {
    let mut history: Vec<NeuralEmbedding> = Vec::new();
    let mut embeddings = Vec::with_capacity(sequence.graphs.len());
    let mut timestamps = Vec::with_capacity(sequence.graphs.len());

    for graph in &sequence.graphs {
        // 使用当前历史生成上下文嵌入
        let emb = self.embed_with_context(graph, &history)?;
        timestamps.push(graph.timestamp);
        
        // 将当前图的基础嵌入加入历史
        history.push(self.base_embedder.embed(graph)?);
        embeddings.push(emb);
    }

    Ok(EmbeddingTrajectory { embeddings, timestamps })
}
```

**关键点**：
- 历史不包含当前图（避免信息泄露）
- 基础嵌入和历史更新使用相同的 `base_embedder.embed()` 调用
- 时间戳取自原始图，保持一致性

#### 2. 上下文计算
```rust
fn compute_context(&self, history: &[NeuralEmbedding], dim: usize) -> Vec<f64> {
    if history.is_empty() {
        return vec![0.0; dim];  // 零填充
    }

    // 截取最近 window_size 个历史
    let window_start = if history.len() > self.window_size {
        history.len() - self.window_size
    } else {
        0
    };
    let window = &history[window_start..];

    // 指数加权平均
    let mut context = vec![0.0; dim];
    let mut total_weight = 0.0;

    for (i, emb) in window.iter().rev().enumerate() {
        let w = self.decay.powi(i as i32);  // decay^0, decay^1, ...
        total_weight += w;
        let usable_dim = dim.min(emb.dimension);
        for j in 0..usable_dim {
            context[j] += w * emb.vector[j];
        }
    }

    // 归一化
    if total_weight > 1e-12 {
        for v in &mut context {
            *v /= total_weight;
        }
    }

    context
}
```

**数学表达**：
```
context[j] = Σ(w_i * emb_i[j]) / Σ(w_i)
where w_i = decay^i, i = 0, 1, ..., window_size-1
```

**设计特点**：
- `iter().rev().enumerate()`：从最近历史开始，i=0 对应最新
- `usable_dim`：处理维度不匹配（基础嵌入器输出变化）
- 数值稳定性阈值 1e-12

#### 3. 上下文嵌入构建
```rust
pub fn embed_with_context(
    &self,
    graph: &BrainGraph,
    history: &[NeuralEmbedding],
) -> Result<NeuralEmbedding> {
    let current = self.base_embedder.embed(graph)?;
    let base_dim = current.dimension;

    let context = self.compute_context(history, base_dim);

    // 拼接：当前嵌入 + 上下文
    let mut values = Vec::with_capacity(base_dim * 2);
    values.extend_from_slice(&current.vector);
    values.extend_from_slice(&context);

    let meta = default_metadata("temporal", graph.atlas);
    NeuralEmbedding::new(values, graph.timestamp, meta)
}
```

**输出结构**：
```
[ v_0, v_1, ..., v_{d-1} | c_0, c_1, ..., c_{d-1} ]
  └─ 当前嵌入 (d 维) ─┘   └─ 上下文 (d 维) ─┘
```

---

## 关键代码路径与文件引用

### 调用关系图
```
embed_sequence()
    └── 对每个图调用 embed_with_context()
        ├── base_embedder.embed()     // 当前图嵌入
        ├── compute_context()         // 历史加权
        │   └── 指数衰减计算
        └── NeuralEmbedding::new()    // 拼接结果
```

### 依赖关系
| 依赖 | 来源 | 用途 |
|------|------|------|
| `EmbeddingGenerator` | `ruv_neural_core` | Trait 约束 |
| `BrainGraph` | `ruv_neural_core` | 输入 |
| `BrainGraphSequence` | `ruv_neural_core` | 序列输入 |
| `NeuralEmbedding` | `ruv_neural_core` | 输出 |
| `EmbeddingTrajectory` | `ruv_neural_core` | 序列输出 |
| `TopologyEmbedder` | `crate::topology_embed` | 测试使用 |

---

## 依赖与外部交互

### 外部 crate
| Crate | 用途 |
|-------|------|
| `ruv-neural-core` | 核心类型定义 |

### 参数调优指南

| 参数 | 默认值 | 调优建议 |
|------|--------|----------|
| `window_size` | 用户指定 | 短序列：3-5；长序列：10-20 |
| `decay` | 0.8 | 快速变化：0.5-0.7；缓慢变化：0.9-0.95 |

**衰减因子效果**：
- decay=0.5：仅最近 2-3 步有显著贡献
- decay=0.8：最近 5-6 步有显著贡献
- decay=0.95：长期记忆，约 20 步后权重减半

---

## 风险、边界与改进建议

### 已知风险

#### 1. 冷启动问题
- **问题**：序列前几个图的历史为空或不足
- **当前处理**：零填充上下文
- **影响**：前 window_size 个嵌入质量较低
- **建议**：
  - 使用全局统计（如训练集均值）填充
  - 标记低置信度预测

#### 2. 维度不匹配
- **问题**：`compute_context` 中 `usable_dim` 处理
- **风险**：基础嵌入器输出维度变化时，上下文被截断
- **建议**：添加警告日志或严格模式（要求维度一致）

#### 3. 累积误差
- **问题**：历史嵌入基于之前的上下文嵌入
- **风险**：误差可能随序列累积
- **当前**：使用基础嵌入器的原始输出作为历史（正确设计）

#### 4. 内存增长
- **问题**：`embed_sequence` 中 `history` 向量持续增长
- **影响**：长序列内存占用 O(sequence_length * base_dim)
- **建议**：仅保留最近 window_size 个

```rust
// 优化：限制历史大小
if history.len() > self.window_size {
    history.remove(0);
}
```

### 边界条件

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 空序列 | 返回错误 | 合理 |
| window_size = 0 | 上下文恒为零 | 退化为基础嵌入器 |
| decay = 1.0 | 等权重平均 | 无遗忘，可能过时 |
| decay < 0.01 | 被 clamp 到 0.01 | 保护机制 |
| 维度不匹配 | 截断处理 | 应添加警告 |

### 改进建议

#### 1. 注意力机制（高优先级）
```rust
// 用可学习的注意力替代固定指数衰减
fn compute_context_attention(&self, history: &[NeuralEmbedding], current: &NeuralEmbedding) -> Vec<f64> {
    // 计算当前与历史的相似度作为注意力权重
    let similarities: Vec<f64> = history.iter()
        .map(|h| cosine_similarity(current, h))
        .collect();
    //  softmax 归一化后加权
}
```

#### 2. 双向上下文（中优先级）
```rust
pub struct BidirectionalTemporalEmbedder {
    forward: TemporalEmbedder,
    backward: TemporalEmbedder,
}

// 结合前向和后向历史
```

#### 3. 多尺度时序（中优先级）
```rust
pub struct MultiscaleTemporalEmbedder {
    scales: Vec<(usize, f64)>,  // (window_size, decay) 列表
}

// 捕获不同时间尺度的模式
```

#### 4. 状态检测与重置（中优先级）
```rust
pub fn embed_sequence_with_reset(
    &self,
    sequence: &BrainGraphSequence,
    reset_detector: impl Fn(&BrainGraph, &BrainGraph) -> bool,
) -> Result<EmbeddingTrajectory> {
    // 检测到状态突变时清空历史
}
```

#### 5. 异步/流式处理（低优先级）
```rust
impl TemporalEmbedder {
    pub async fn embed_stream(
        &mut self,
        mut receiver: mpsc::Receiver<BrainGraph>,
    ) -> Result<()> {
        // 实时处理流式图数据
    }
}
```

### 测试覆盖分析

当前测试：
- ✅ 无历史时的零填充
- ✅ 序列嵌入基本功能
- ✅ 空序列错误处理
- ❌ 不同 decay 值效果对比
- ❌ 长序列内存测试
- ❌ 维度不匹配处理
- ❌ 并发安全（多线程共享 embedder）

### 性能优化

#### 当前瓶颈
1. `compute_context` 每次重新计算所有历史权重
2. 向量拼接分配新内存

#### 优化方案
```rust
// 增量更新上下文
struct IncrementalContext {
    sum_weighted: Vec<f64>,
    sum_weights: f64,
}

impl IncrementalContext {
    fn update(&mut self, new_emb: &NeuralEmbedding, decay: f64) {
        // O(d) 更新而非 O(window * d)
        self.sum_weighted.iter_mut().for_each(|v| *v *= decay);
        self.sum_weighted += new_emb.vector;
        self.sum_weights = self.sum_weights * decay + 1.0;
    }
}
```

---

## 总结

`temporal.rs` 提供了一个简洁有效的时序嵌入方案，通过指数加权历史信息增强当前表示。主要改进方向：

1. **表达能力**：注意力机制、双向上下文、多尺度
2. **效率**：增量计算、流式处理
3. **健壮性**：冷启动处理、维度检查、状态重置
4. **功能**：异步支持、实时处理

当前实现适合批处理场景，流式/实时场景需要进一步优化。
