# ruv-neural-decoder 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-decoder`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-decoder` 是 rUv Neural 脑网络分析 pipeline 中的**认知状态解码层**，负责将上游生成的神经拓扑嵌入（embeddings）和拓扑指标（topology metrics）转换为可解释的认知状态分类结果。

在整个 pipeline 中的位置：
```
Sensor Data → Signal Processing → Graph Construction → Mincut/Topology Analysis 
                                                                    ↓
                                                    Embedding Generation ←
                                                                    ↓
                                                    [DECODER] → Cognitive State Output
                                                                    ↓
                                                    Clinical Scoring / BCI Control
```

### 1.2 核心职责

1. **认知状态分类**: 将神经嵌入向量映射到预定义的认知状态（Rest, Focused, MotorPlanning 等）
2. **多策略融合**: 集成 KNN、阈值规则、状态转移检测三种解码策略
3. **临床生物标志物检测**: 基于拓扑偏离度评估阿尔茨海默、癫痫、抑郁风险
4. **脑健康指数计算**: 输出 0-1 范围的综合脑健康评分

### 1.3 目标应用场景

- **脑机接口 (BCI)**: 实时认知状态解码用于外部设备控制
- **临床神经监测**: 疾病风险筛查和脑健康评估
- **神经科学研究**: 认知状态转换的时序分析
- **睡眠分期**: 基于拓扑模式的睡眠阶段检测

---

## 2. 功能点目的

### 2.1 KNN 解码器 (`KnnDecoder`)

**目的**: 基于有标签的神经嵌入样本进行最近邻分类。

**工作原理**:
- 存储带标签的 `(NeuralEmbedding, CognitiveState)` 训练样本
- 对查询嵌入计算与所有存储样本的欧氏距离
- 选取 k 个最近邻，按距离加权投票决定分类结果
- 置信度 = 获胜类别的加权票数 / 总加权票数

**适用场景**: 有充足标注数据的监督学习场景。

### 2.2 阈值解码器 (`ThresholdDecoder`)

**目的**: 基于拓扑指标范围的规则匹配，无需训练数据。

**工作原理**:
- 为每种认知状态定义拓扑指标的期望范围（mincut、modularity、efficiency、entropy）
- 对输入指标计算与各状态范围的匹配分数
- 选择匹配分数最高的状态作为输出

**范围评分算法**:
- 值在范围内 → 得分 1.0
- 值在范围外 → 使用指数衰减函数计算距离惩罚得分

**适用场景**: 快速原型、无训练数据、可解释性要求高的场景。

### 2.3 转移解码器 (`TransitionDecoder`)

**目的**: 检测认知状态之间的动态转换。

**工作原理**:
- 维护一个滑动窗口的历史拓扑指标缓冲区
- 计算窗口内指标的变化量（delta）
- 将观察到的变化量与预注册的转移模式进行匹配
- 使用高斯相似度函数评估匹配程度

**转移模式定义**:
```rust
struct TransitionPattern {
    mincut_delta: f64,      // 期望的 mincut 变化量
    modularity_delta: f64,  // 期望的 modularity 变化量
    duration_s: f64,        // 期望的转移持续时间
}
```

**适用场景**: 检测状态转换事件（如从 Rest 到 Focused）。

### 2.4 临床评分器 (`ClinicalScorer`)

**目的**: 基于与健康基线的偏离度评估神经疾病风险。

**核心算法**:
- 计算当前指标相对于健康基线的 z-score
- 使用 sigmoid 函数将 z-score 映射到 0-1 风险分数

**疾病风险模型**:

| 疾病 | 特征模式 | 权重分配 |
|------|----------|----------|
| 阿尔茨海默 | 效率↓、mincut↓、modularity↑、Fiedler↓ | 效率35% + mincut25% + modularity25% + Fiedler15% |
| 癫痫 | mincut↑(高同步)、modularity↓、局部效率↑ | mincut40% + modularity30% + 局部效率30% |
| 抑郁 | 效率↓、Fiedler↓、entropy偏离 | 效率40% + Fiedler35% + entropy25% |

**脑健康指数**:
```
health_index = exp(-0.5 * mean_abs_z_score)
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 解码器 Pipeline

```rust
pub struct DecoderPipeline {
    knn: Option<KnnDecoder>,
    threshold: Option<ThresholdDecoder>,
    transition: Option<TransitionDecoder>,
    clinical: Option<ClinicalScorer>,
    ensemble_weights: [f64; 3],  // [knn, threshold, transition]
}
```

#### 3.1.2 解码器输出

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DecoderOutput {
    pub state: CognitiveState,           // 解码的认知状态
    pub confidence: f64,                 // 整体置信度 [0,1]
    pub transition: Option<StateTransition>, // 检测到的状态转移
    pub brain_health_index: Option<f64>, // 脑健康指数
    pub clinical_flags: Vec<String>,     // 临床警告标志
    pub timestamp: f64,                  // 输入数据时间戳
}
```

#### 3.1.3 认知状态枚举

```rust
pub enum CognitiveState {
    Rest,
    Focused,
    MotorPlanning,
    SpeechProcessing,
    MemoryEncoding,
    MemoryRetrieval,
    Creative,
    Stressed,
    Fatigued,
    Sleep(SleepStage),  // N1, N2, N3, REM, Wake
    Unknown,
}
```

#### 3.1.4 拓扑指标

```rust
pub struct TopologyMetrics {
    pub global_mincut: f64,      // 全局最小割值
    pub modularity: f64,         // Newman-Girvan 模块度
    pub global_efficiency: f64,  // 全局效率（逆路径长度）
    pub local_efficiency: f64,   // 平均局部效率
    pub graph_entropy: f64,      // 图熵（边权重分布）
    pub fiedler_value: f64,      // Fiedler值（代数连通性）
    pub num_modules: usize,      // 检测到的模块数
    pub timestamp: f64,
}
```

### 3.2 关键流程

#### 3.2.1 Pipeline 解码流程

```rust
pub fn decode(&mut self, embedding: &NeuralEmbedding, metrics: &TopologyMetrics) -> DecoderOutput {
    // 1. 收集各解码器的候选结果
    let mut candidates: Vec<(CognitiveState, f64, f64)> = Vec::new();
    
    // 2. KNN 解码
    if let Some(ref knn) = self.knn {
        let (state, conf) = knn.predict_with_confidence(embedding);
        candidates.push((state, conf, self.ensemble_weights[0]));
    }
    
    // 3. 阈值解码
    if let Some(ref threshold) = self.threshold {
        let (state, conf) = threshold.decode(metrics);
        candidates.push((state, conf, self.ensemble_weights[1]));
    }
    
    // 4. 转移解码
    let transition = if let Some(ref mut trans) = self.transition {
        trans.update(metrics.clone())
    } else { None };
    
    // 5. 加权投票融合
    let (state, confidence) = weighted_vote(&candidates);
    
    // 6. 临床评分
    let (brain_health_index, clinical_flags) = if let Some(ref clinical) = self.clinical {
        (Some(clinical.brain_health_index(metrics)), compute_flags(clinical, metrics))
    } else { (None, vec![]) };
    
    DecoderOutput { state, confidence, transition, brain_health_index, clinical_flags, timestamp }
}
```

#### 3.2.2 加权投票算法

```rust
fn weighted_vote(candidates: &[(CognitiveState, f64, f64)]) -> (CognitiveState, f64) {
    // 按状态累加加权置信度
    let mut state_scores: HashMap<CognitiveState, f64> = HashMap::new();
    for &(state, confidence, weight) in candidates {
        let score = confidence * weight;
        *state_scores.entry(state).or_insert(0.0) += score;
    }
    
    // 选择得分最高的状态
    let (best_state, best_score) = state_scores.into_iter()
        .max_by(|a, b| a.1.partial_cmp(&b.1).unwrap_or(Equal))
        .unwrap_or((Unknown, 0.0));
    
    // 归一化置信度
    let normalized = (best_score / total_weight).clamp(0.0, 1.0);
    (best_state, normalized)
}
```

#### 3.2.3 KNN 距离加权投票

```rust
fn predict_with_confidence(&self, embedding: &NeuralEmbedding) -> (CognitiveState, f64) {
    // 计算与所有训练样本的欧氏距离
    let mut distances: Vec<(f64, &CognitiveState)> = self.labeled_embeddings
        .iter()
        .map(|(stored, state)| (euclidean_distance(&embedding.vector, &stored.vector), state))
        .collect();
    
    // 排序并取 top-k
    distances.sort_by(|a, b| a.0.partial_cmp(&b.0).unwrap_or(Equal));
    let neighbors = &distances[..self.k.min(distances.len())];
    
    // 逆距离加权投票
    let mut vote_counts: HashMap<CognitiveState, f64> = HashMap::new();
    for (dist, state) in neighbors {
        let weight = 1.0 / (dist + 1e-10);  // 避免除零
        *vote_counts.entry(**state).or_insert(0.0) += weight;
    }
    
    // 计算置信度
    let total_weight: f64 = vote_counts.values().sum();
    let (best_state, best_weight) = vote_counts.into_iter().max_by(...).unwrap_or(...);
    let confidence = (best_weight / total_weight).clamp(0.0, 1.0);
    
    (best_state, confidence)
}
```

#### 3.2.4 阈值范围评分

```rust
fn range_score(value: f64, (lo, hi): (f64, f64)) -> f64 {
    if value >= lo && value <= hi {
        return 1.0;  // 在范围内，满分
    }
    
    let range_width = (hi - lo).abs().max(1e-10);
    let distance = if value < lo { lo - value } else { value - hi };
    
    // 指数衰减：距离越远，得分越低
    (-distance / range_width).exp()
}
```

#### 3.2.5 转移模式匹配

```rust
fn pattern_match_score(
    observed_mincut_delta: f64,
    observed_modularity_delta: f64,
    observed_duration: f64,
    pattern: &TransitionPattern,
) -> f64 {
    // 对每个维度计算高斯相似度
    let mincut_score = gaussian_score(
        observed_mincut_delta / pattern.mincut_delta, 
        center=1.0, sigma=0.5
    );
    let modularity_score = gaussian_score(
        observed_modularity_delta / pattern.modularity_delta,
        center=1.0, sigma=0.5
    );
    let duration_score = gaussian_score(
        observed_duration / pattern.duration_s,
        center=1.0, sigma=0.5
    );
    
    (mincut_score + modularity_score + duration_score) / 3.0
}
```

### 3.3 协议与接口

#### 3.3.1 StateDecoder Trait 实现

`KnnDecoder` 实现了 `ruv-neural-core` 中定义的 `StateDecoder` trait：

```rust
impl StateDecoder for KnnDecoder {
    fn decode(&self, embedding: &NeuralEmbedding) -> Result<CognitiveState>;
    fn decode_with_confidence(&self, embedding: &NeuralEmbedding) 
        -> Result<(CognitiveState, f64)>;
}
```

#### 3.3.2 序列化支持

主要输出类型支持 `serde` 序列化：
- `DecoderOutput`: JSON 序列化用于 API 响应
- `StateTransition`: 序列化用于存储和传输
- `TopologyThreshold`: 序列化用于配置持久化

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-decoder/
├── Cargo.toml           # 包配置
├── src/
│   ├── lib.rs           # 模块导出 (23 lines)
│   ├── pipeline.rs      # 集成 Pipeline (369 lines)
│   ├── knn_decoder.rs   # KNN 解码器 (222 lines)
│   ├── threshold_decoder.rs  # 阈值解码器 (240 lines)
│   ├── transition_decoder.rs # 转移解码器 (298 lines)
│   └── clinical.rs      # 临床评分器 (357 lines)
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号 | 函数/结构 |
|------|------|------|-----------|
| Pipeline 构建器 | pipeline.rs | 42-102 | `DecoderPipeline::new`, `with_knn`, `with_thresholds`, `with_transitions`, `with_clinical` |
| 集成解码流程 | pipeline.rs | 104-180 | `DecoderPipeline::decode` |
| 加权投票 | pipeline.rs | 189-217 | `weighted_vote` |
| KNN 预测 | knn_decoder.rs | 45-89 | `KnnDecoder::predict_with_confidence` |
| 欧氏距离 | knn_decoder.rs | 120-129 | `euclidean_distance` |
| 阈值学习 | threshold_decoder.rs | 60-92 | `ThresholdDecoder::learn_thresholds` |
| 范围评分 | threshold_decoder.rs | 143-159 | `range_score` |
| 阈值解码 | threshold_decoder.rs | 94-115 | `ThresholdDecoder::decode` |
| 转移检测 | transition_decoder.rs | 78-142 | `TransitionDecoder::update` |
| 模式匹配 | transition_decoder.rs | 155-194 | `pattern_match_score` |
| 高斯评分 | transition_decoder.rs | 196-200 | `gaussian_score` |
| 基线学习 | clinical.rs | 26-83 | `ClinicalScorer::learn_baseline` |
| z-score 计算 | clinical.rs | 167-203 | `ClinicalScorer::z_scores` |
| 阿尔茨海默风险 | clinical.rs | 93-114 | `ClinicalScorer::alzheimer_risk` |
| 癫痫风险 | clinical.rs | 116-134 | `ClinicalScorer::epilepsy_risk` |
| 抑郁风险 | clinical.rs | 136-154 | `ClinicalScorer::depression_risk` |
| 脑健康指数 | clinical.rs | 156-165 | `ClinicalScorer::brain_health_index` |

### 4.3 测试覆盖

每个模块包含内联测试（`#[cfg(test)]`）：

| 测试文件 | 测试数量 | 关键测试 |
|----------|----------|----------|
| pipeline.rs | 6 | `test_empty_pipeline`, `test_pipeline_with_knn`, `test_pipeline_with_thresholds`, `test_pipeline_with_clinical`, `test_pipeline_all_decoders`, `test_decoder_output_serialization` |
| knn_decoder.rs | 5 | `test_knn_classifies_correctly`, `test_knn_empty_returns_unknown`, `test_confidence_in_range`, `test_state_decoder_trait`, `test_state_decoder_empty_errors` |
| threshold_decoder.rs | 4 | `test_learn_thresholds`, `test_set_threshold`, `test_empty_decoder_returns_unknown`, `test_confidence_in_range` |
| transition_decoder.rs | 4 | `test_detect_state_transition`, `test_no_transition_without_pattern`, `test_window_trimming`, `test_single_sample_no_transition` |
| clinical.rs | 6 | `test_healthy_deviation_near_zero`, `test_abnormal_deviation_high`, `test_brain_health_healthy`, `test_brain_health_abnormal`, `test_disease_risks_in_range`, `test_learn_baseline`, `test_health_index_range` |

---

## 5. 依赖与外部交互

### 5.1 依赖关系

#### 5.1.1 Cargo.toml 依赖

```toml
[dependencies]
ruv-neural-core = { workspace = true }  # 核心类型定义
serde = { workspace = true }             # 序列化
serde_json = { workspace = true }        # JSON 支持
tracing = { workspace = true }           # 日志追踪
rand = { workspace = true }              # 随机数
num-traits = { workspace = true }        # 数值 trait

[dev-dependencies]
approx = { workspace = true }            # 浮点比较测试
```

#### 5.1.2 内部依赖

| 依赖 crate | 使用内容 |
|------------|----------|
| `ruv-neural-core` | `NeuralEmbedding`, `TopologyMetrics`, `CognitiveState`, `StateDecoder` trait, `RuvNeuralError` |

### 5.2 被调用方

#### 5.2.1 ruv-neural-cli

- **文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src/commands/info.rs`
- **引用**: 在系统信息输出中列出 decoder 功能可用性
- **方式**: 仅信息展示，无直接调用

#### 5.2.2 ruv-neural-wasm

- **文件**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-wasm/src/lib.rs`, `graph_wasm.rs`
- **引用**: WASM 模块提供简化的 `wasm_decode` 函数
- **说明**: WASM 版本使用独立的启发式解码逻辑，不直接调用本 crate，但功能对应

```rust
// graph_wasm.rs:346-399
pub fn wasm_decode(metrics: &TopologyMetrics) -> Result<CognitiveState, WasmGraphError> {
    // 简化的阈值分类，与本 crate 的 ThresholdDecoder 逻辑类似
    if modularity > 0.5 && efficiency < 0.3 {
        if entropy < 1.0 { return Ok(CognitiveState::Sleep(N3)); }
        return Ok(CognitiveState::Rest);
    }
    // ... 其他规则
}
```

### 5.3 调用方（上游数据流）

| 上游模块 | 输出数据 | 本 crate 使用 |
|----------|----------|---------------|
| `ruv-neural-embed` | `NeuralEmbedding` | KNN 解码器输入 |
| `ruv-neural-mincut` | `TopologyMetrics` | 阈值/转移解码器输入 |
| `ruv-neural-graph` | `BrainGraph` → metrics | 拓扑分析基础 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性

| 位置 | 风险 | 现状 |
|------|------|------|
| `euclidean_distance` | 大向量可能导致溢出 | 未检查，依赖 f64 范围 |
| `range_score` | 极小 range_width 导致除零 | 使用 `max(1e-10)` 保护 |
| `z_score` | 零标准差导致除零 | 使用 `1e-10` 阈值保护 |
| `sigmoid` | 大输入导致 exp 溢出 | 未处理，依赖 f64 范围 |

#### 6.1.2 算法局限性

1. **KNN 解码器**:
   - 无距离索引（kd-tree），每次预测 O(N) 扫描
   - 训练数据全部驻留内存，无持久化机制
   - 无增量学习，必须一次性加载所有样本

2. **阈值解码器**:
   - 阈值范围需手动设置或从数据学习
   - 学习算法使用简单 min/max + 10% margin，无统计稳健性
   - 各指标权重相等，无特征重要性区分

3. **转移解码器**:
   - 仅支持单一步骤转移检测
   - 模式匹配使用固定高斯参数（sigma=0.5）
   - 无转移概率的时间建模（如 HMM）

4. **临床评分器**:
   - 疾病风险权重为硬编码启发式，非数据驱动
   - 基线学习假设健康样本独立同分布
   - 无年龄/性别等人口学因素调整

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| KNN 无训练数据 | 返回 `Unknown` (confidence=0.0) 或 Error |
| 阈值解码器无阈值 | 返回 `(Unknown, 0.0)` |
| 转移解码器单样本 | 返回 `None`（需要至少2个样本计算 delta） |
| 临床评分器零标准差 | z-score 返回 0.0（视为正常） |
| Pipeline 全 decoder 为 None | 返回 `Unknown` (confidence=0.0) |
| 空 embedding 向量 | `NeuralEmbedding::new` 返回 Error |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **KNN 索引**: 实现 kd-tree 或 ball-tree，将查询复杂度从 O(N) 降至 O(log N)
2. **SIMD 加速**: 对欧氏距离计算使用 SIMD 指令
3. **批处理 API**: 支持批量解码，摊销开销

#### 6.3.2 功能增强

1. **在线学习**: 支持增量添加训练样本
2. **模型持久化**: 支持从文件加载/保存训练好的 decoder 状态
3. **概率输出**: 输出完整的后验概率分布，而非仅点估计
4. **不确定性量化**: 添加置信区间或预测方差

#### 6.3.3 算法改进

1. **阈值学习**: 使用高斯混合模型或核密度估计替代简单 min/max
2. **转移检测**: 引入隐马尔可夫模型 (HMM) 或条件随机场 (CRF)
3. **临床评分**: 基于真实临床数据校准风险权重
4. **集成方法**: 支持堆叠 (stacking) 或提升 (boosting) 多解码器

#### 6.3.4 代码质量

1. **错误处理**: 统一使用 `Result` 类型，避免混合 panic/Error/Option
2. **文档**: 添加更多算法参考论文链接
3. **基准测试**: 添加 criterion 基准测试，追踪性能回归
4. **模糊测试**: 对解码器输入使用 proptest 进行模糊测试

### 6.4 安全考虑

1. **反序列化**: `DecoderOutput` 和 `TopologyThreshold` 使用 serde，需确保输入可信
2. **除零保护**: 多处使用 epsilon 保护，但值选择（1e-10）缺乏理论依据
3. **资源限制**: KNN 训练数据无大小限制，可能被恶意输入耗尽内存

---

## 7. 附录

### 7.1 类型对照表

| 本 crate 类型 | 来源 crate | 定义位置 |
|---------------|------------|----------|
| `NeuralEmbedding` | `ruv-neural-core` | `src/embedding.rs:11-20` |
| `TopologyMetrics` | `ruv-neural-core` | `src/topology.rs:92-110` |
| `CognitiveState` | `ruv-neural-core` | `src/topology.rs:66-79` |
| `StateDecoder` | `ruv-neural-core` | `src/traits.rs:57-66` |
| `RuvNeuralError` | `ruv-neural-core` | `src/error.rs:6-43` |

### 7.2 算法复杂度

| 操作 | 时间复杂度 | 空间复杂度 |
|------|------------|------------|
| KNN 训练 | O(N) | O(N × D) |
| KNN 预测 | O(N × D) | O(1) |
| 阈值解码 | O(S) | O(1) |
| 阈值学习 | O(N) | O(S) |
| 转移更新 | O(P) | O(W) |
| 临床评分 | O(1) | O(1) |
| Pipeline 解码 | O(N×D + S + P) | O(1) |

其中：N=训练样本数, D=嵌入维度, S=状态数, P=转移模式数, W=窗口大小

### 7.3 默认阈值（启发式）

WASM 简化解码器使用的默认阈值规则：

```rust
// High modularity + low efficiency => segregated processing
if modularity > 0.5 && efficiency < 0.3 {
    if entropy < 1.0 { Sleep(N3) } else { Rest }
}

// Low modularity + high efficiency => integrated processing  
if modularity < 0.3 && efficiency > 0.6 {
    if fiedler > 0.5 { Focused } else { Creative }
}

// High entropy => complex distributed processing
if entropy > 3.0 {
    if efficiency > 0.5 { MemoryRetrieval } else { MemoryEncoding }
}
```

---

*文档结束*
