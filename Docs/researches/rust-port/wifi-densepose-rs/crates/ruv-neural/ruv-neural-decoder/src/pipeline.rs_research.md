# pipeline.rs 深度研究文档

## 场景与职责

`pipeline.rs` 实现了端到端的解码器管道系统，是 rUv Neural Decoder crate 的核心集成组件。该模块的主要职责包括：

1. **多解码器集成**：将 KNN、阈值、转移解码器和临床评分器组合成统一的处理管道
2. **集成决策**：通过加权投票机制融合多个解码器的输出
3. **状态管理**：维护解码器配置和运行时状态
4. **临床预警**：整合健康风险评估，生成临床警告标志
5. **输出序列化**：提供结构化的解码输出，支持序列化传输

该管道适用于生产环境的 BCI 系统，能够综合利用多种解码策略的优势，提供更鲁棒的认知状态识别。

## 功能点目的

### 1. DecoderPipeline 结构体
核心管道结构体，采用 Builder 模式设计：

```rust
pub struct DecoderPipeline {
    knn: Option<KnnDecoder>,           // KNN 解码器（可选）
    threshold: Option<ThresholdDecoder>, // 阈值解码器（可选）
    transition: Option<TransitionDecoder>, // 转移解码器（可选）
    clinical: Option<ClinicalScorer>,  // 临床评分器（可选）
    ensemble_weights: [f64; 3],        // 集成权重 [knn, threshold, transition]
}
```

### 2. DecoderOutput 输出结构
统一的结果输出格式：

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DecoderOutput {
    pub state: CognitiveState,           // 解码的认知状态
    pub confidence: f64,                 // 整体置信度 [0, 1]
    pub transition: Option<StateTransition>, // 检测到的状态转移
    pub brain_health_index: Option<f64>, // 大脑健康指数
    pub clinical_flags: Vec<String>,     // 临床警告标志
    pub timestamp: f64,                  // 输入数据时间戳
}
```

### 3. Builder 模式配置
支持链式调用配置管道：
- `with_knn(k)`：添加 KNN 解码器
- `with_thresholds()`：添加阈值解码器
- `with_transitions(window)`：添加转移解码器
- `with_clinical(baseline, std)`：添加临床评分器
- `with_weights(weights)`：设置集成权重

### 4. 加权投票集成
融合多个解码器的预测结果：
- 权重可配置的集成策略
- 归一化置信度输出
- 处理 Unknown 状态的边界情况

## 具体技术实现

### 关键数据结构

**集成权重数组**：
```rust
ensemble_weights: [f64; 3]  // [knn_weight, threshold_weight, transition_weight]
```

默认权重：`[1.0, 1.0, 1.0]`（等权重）

**加权投票候选结构**：
```rust
Vec<(CognitiveState, f64, f64)>  // (state, confidence, weight)
```

### 核心算法流程

#### 1. 管道解码流程
```rust
pub fn decode(
    &mut self,
    embedding: &NeuralEmbedding,
    metrics: &TopologyMetrics,
) -> DecoderOutput {
    let mut candidates: Vec<(CognitiveState, f64, f64)> = Vec::new();

    // 1. KNN 解码器
    if let Some(ref knn) = self.knn {
        let (state, conf) = knn.predict_with_confidence(embedding);
        if state != CognitiveState::Unknown {
            candidates.push((state, conf, self.ensemble_weights[0]));
        }
    }

    // 2. 阈值解码器
    if let Some(ref threshold) = self.threshold {
        let (state, conf) = threshold.decode(metrics);
        if state != CognitiveState::Unknown {
            candidates.push((state, conf, self.ensemble_weights[1]));
        }
    }

    // 3. 转移解码器
    let transition = if let Some(ref mut trans) = self.transition {
        let result = trans.update(metrics.clone());
        if let Some(ref t) = result {
            candidates.push((t.to, t.confidence, self.ensemble_weights[2]));
        }
        result
    } else {
        None
    };

    // 4. 集成投票
    let (state, confidence) = if candidates.is_empty() {
        (CognitiveState::Unknown, 0.0)
    } else {
        weighted_vote(&candidates)
    };

    // 5. 临床评分
    let mut brain_health_index = None;
    let mut clinical_flags = Vec::new();

    if let Some(ref clinical) = self.clinical {
        let health = clinical.brain_health_index(metrics);
        brain_health_index = Some(health);

        let alz = clinical.alzheimer_risk(metrics);
        let epi = clinical.epilepsy_risk(metrics);
        let dep = clinical.depression_risk(metrics);

        // 风险阈值：0.7
        if alz > 0.7 {
            clinical_flags.push(format!("Elevated Alzheimer risk: {:.2}", alz));
        }
        if epi > 0.7 {
            clinical_flags.push(format!("Elevated epilepsy risk: {:.2}", epi));
        }
        if dep > 0.7 {
            clinical_flags.push(format!("Elevated depression risk: {:.2}", dep));
        }
        if health < 0.3 {
            clinical_flags.push(format!("Low brain health index: {:.2}", health));
        }
    }

    DecoderOutput {
        state,
        confidence,
        transition,
        brain_health_index,
        clinical_flags,
        timestamp: metrics.timestamp,
    }
}
```

#### 2. 加权投票算法
```rust
fn weighted_vote(candidates: &[(CognitiveState, f64, f64)]) -> (CognitiveState, f64) {
    use std::collections::HashMap;

    let mut state_scores: HashMap<CognitiveState, f64> = HashMap::new();
    let mut total_weight = 0.0;

    // 累加加权分数
    for &(state, confidence, weight) in candidates {
        let score = confidence * weight;
        *state_scores.entry(state).or_insert(0.0) += score;
        total_weight += score;
    }

    // 找出最高分的认知状态
    let (best_state, best_score) = state_scores
        .into_iter()
        .max_by(|a, b| a.1.partial_cmp(&b.1).unwrap_or(std::cmp::Ordering::Equal))
        .unwrap_or((CognitiveState::Unknown, 0.0));

    // 归一化置信度
    let normalized = if total_weight > 0.0 {
        (best_score / total_weight).clamp(0.0, 1.0)
    } else {
        0.0
    };

    (best_state, normalized)
}
```

**算法说明**：
- 分数计算：`score = confidence * weight`
- 归一化：`normalized = best_score / total_weight`
- 相同状态的多个预测分数累加

#### 3. Builder 模式实现
```rust
impl DecoderPipeline {
    pub fn new() -> Self {
        Self {
            knn: None,
            threshold: None,
            transition: None,
            clinical: None,
            ensemble_weights: [1.0, 1.0, 1.0],
        }
    }

    pub fn with_knn(mut self, k: usize) -> Self {
        self.knn = Some(KnnDecoder::new(k));
        self
    }

    pub fn with_thresholds(mut self) -> Self {
        self.threshold = Some(ThresholdDecoder::new());
        self
    }

    pub fn with_transitions(mut self, window: usize) -> Self {
        self.transition = Some(TransitionDecoder::new(window));
        self
    }

    pub fn with_clinical(mut self, baseline: TopologyMetrics, std: TopologyMetrics) -> Self {
        self.clinical = Some(ClinicalScorer::new(baseline, std));
        self
    }

    pub fn with_weights(mut self, weights: [f64; 3]) -> Self {
        self.ensemble_weights = weights;
        self
    }
}
```

#### 4. 可变引用访问
```rust
pub fn knn_mut(&mut self) -> Option<&mut KnnDecoder> {
    self.knn.as_mut()
}

pub fn threshold_mut(&mut self) -> Option<&mut ThresholdDecoder> {
    self.threshold.as_mut()
}

pub fn transition_mut(&mut self) -> Option<&mut TransitionDecoder> {
    self.transition.as_mut()
}

pub fn clinical_mut(&mut self) -> Option<&mut ClinicalScorer> {
    self.clinical.as_mut()
}
```

**用途**：
- 训练 KNN 解码器：`pipeline.knn_mut().unwrap().train(data)`
- 配置阈值：`pipeline.threshold_mut().unwrap().set_threshold(...)`
- 注册转移模式：`pipeline.transition_mut().unwrap().register_pattern(...)`

## 关键代码路径与文件引用

### 内部依赖
- `lib.rs`：模块导出，暴露 `DecoderPipeline` 和 `DecoderOutput`
- `clinical.rs`：ClinicalScorer 实现
- `knn_decoder.rs`：KnnDecoder 实现
- `threshold_decoder.rs`：ThresholdDecoder 实现
- `transition_decoder.rs`：TransitionDecoder 和 StateTransition 实现

### 外部依赖
- `ruv_neural_core::embedding::NeuralEmbedding`：神经嵌入输入
- `ruv_neural_core::topology::{CognitiveState, TopologyMetrics}`：认知状态和拓扑指标
- `serde::{Deserialize, Serialize}`：序列化支持

### 调用关系
```
应用程序
  └── DecoderPipeline::new()
        ├── with_knn(3)
        ├── with_thresholds()
        ├── with_transitions(5)
        └── with_clinical(baseline, std)
              
  └── pipeline.decode(embedding, metrics)
        ├── knn.predict_with_confidence()
        ├── threshold.decode()
        ├── transition.update()
        ├── weighted_vote()
        └── clinical 评分
              ├── brain_health_index()
              ├── alzheimer_risk()
              ├── epilepsy_risk()
              └── depression_risk()
```

### 测试覆盖
模块包含 6 个单元测试：

1. `test_empty_pipeline`：空管道应返回 Unknown 状态
2. `test_pipeline_with_knn`：验证 KNN 解码器集成
3. `test_pipeline_with_thresholds`：验证阈值解码器集成
4. `test_pipeline_with_clinical`：验证临床评分器集成
5. `test_pipeline_all_decoders`：验证所有解码器协同工作
6. `test_decoder_output_serialization`：验证输出可序列化

## 依赖与外部交互

### 依赖 crate
- `ruv-neural-core`：NeuralEmbedding, CognitiveState, TopologyMetrics
- `serde`：DecoderOutput 的序列化/反序列化

### 序列化格式
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DecoderOutput {
    pub state: CognitiveState,
    pub confidence: f64,
    pub transition: Option<StateTransition>,
    pub brain_health_index: Option<f64>,
    pub clinical_flags: Vec<String>,
    pub timestamp: f64,
}
```

支持 JSON、MessagePack 等 serde 兼容格式。

### 临床预警阈值
| 指标 | 阈值 | 警告级别 |
|------|------|----------|
| Alzheimer 风险 | > 0.7 | 高风险 |
| 癫痫风险 | > 0.7 | 高风险 |
| 抑郁风险 | > 0.7 | 高风险 |
| 大脑健康指数 | < 0.3 | 低健康 |

## 风险、边界与改进建议

### 当前风险与边界

1. **权重配置复杂性**：
   - 权重数组 `[f64; 3]` 缺乏语义，容易混淆顺序
   - 无权重自动优化机制
   - 权重和不为 1.0 时的行为不明确

2. **临床阈值硬编码**：
   - 风险阈值 0.7 和健康阈值 0.3 是硬编码的
   - 不同应用场景可能需要不同阈值
   - 无动态阈值调整机制

3. **转移解码器状态管理**：
   - `transition.update()` 需要 `&mut self`，但其他解码器不需要
   - 导致 `decode()` 方法需要 `&mut self`
   - 限制了并发使用

4. **Unknown 状态处理**：
   - Unknown 状态的预测被排除在投票外
   - 所有解码器都返回 Unknown 时，无备用策略

5. **临床标志累积**：
   - 标志只增不减，长期运行可能累积大量标志
   - 无标志过期或清理机制

6. **浮点精度问题**：
   - `weighted_vote` 使用 `partial_cmp` 处理 NaN
   - 极端情况下可能产生非确定性结果

### 改进建议

1. **语义化权重配置**：
   ```rust
   pub struct EnsembleWeights {
       pub knn: f64,
       pub threshold: f64,
       pub transition: f64,
   }
   
   impl DecoderPipeline {
       pub fn with_weights(mut self, weights: EnsembleWeights) -> Self {
           self.ensemble_weights = [weights.knn, weights.threshold, weights.transition];
           self
       }
   }
   ```

2. **可配置临床阈值**：
   ```rust
   pub struct ClinicalThresholds {
       pub risk_threshold: f64,      // 默认 0.7
       pub health_threshold: f64,    // 默认 0.3
   }
   ```

3. **权重自动优化**：
   ```rust
   pub fn optimize_weights(&mut self, validation_data: &[(Embedding, Metrics, CognitiveState)]) {
       // 使用网格搜索或贝叶斯优化
   }
   ```

4. **并发安全重构**：
   ```rust
   // 将转移解码器状态分离
   pub struct DecoderPipeline {
       // ...
       transition_state: Arc<Mutex<TransitionState>>,
   }
   
   pub fn decode(&self, ...) -> DecoderOutput  // 改为 &self
   ```

5. **置信度校准**：
   ```rust
   // 使用温度缩放或 Platt 缩放校准置信度
   pub fn calibrate_confidence(&mut self, calibration_data: &[...]) {
       // 实现置信度校准
   }
   ```

6. **临床标志管理**：
   ```rust
   pub struct ClinicalFlag {
       pub message: String,
       pub timestamp: f64,
       pub severity: Severity,
   }
   
   // 自动清理过期标志
   pub fn prune_flags_older_than(&mut self, duration_secs: f64);
   ```

7. **异步解码支持**：
   ```rust
   pub async fn decode_async(&mut self, ...) -> DecoderOutput {
       // 并行执行各解码器
       let (knn_result, threshold_result) = tokio::join!(
           tokio::task::spawn_blocking(|| self.knn.predict(...)),
           tokio::task::spawn_blocking(|| self.threshold.decode(...)),
       );
       // ...
   }
   ```

8. **解码历史追踪**：
   ```rust
   pub struct DecoderHistory {
       pub recent_outputs: VecDeque<DecoderOutput>,
       pub max_history_size: usize,
   }
   
   // 提供平滑输出（移动平均）
   pub fn smoothed_state(&self, window_size: usize) -> CognitiveState;
   ```
