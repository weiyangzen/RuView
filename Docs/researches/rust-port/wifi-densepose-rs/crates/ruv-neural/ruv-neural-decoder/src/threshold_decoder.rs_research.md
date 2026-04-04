# threshold_decoder.rs 深度研究文档

## 场景与职责

`threshold_decoder.rs` 实现了基于规则的阈值解码器，用于从拓扑指标中解码认知状态。该模块是 rUv Neural Decoder crate 的规则基础组件，主要特点包括：

1. **可解释性强**：基于明确的阈值范围规则，决策过程透明
2. **实时性高**：无需训练，计算复杂度低
3. **专家知识集成**：支持手动设置阈值，便于领域专家介入
4. **自动阈值学习**：可从标注数据自动学习阈值范围

该解码器适用于需要快速、可解释决策的场景，如临床监测、实时 BCI 反馈等。

## 功能点目的

### 1. ThresholdDecoder 结构体
阈值解码器的核心实现：

```rust
pub struct ThresholdDecoder {
    thresholds: HashMap<CognitiveState, TopologyThreshold>,
}
```

使用 HashMap 存储每个认知状态的阈值配置。

### 2. TopologyThreshold 阈值配置
定义认知状态的拓扑指标期望范围：

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TopologyThreshold {
    pub mincut_range: (f64, f64),       // 全局最小割值范围
    pub modularity_range: (f64, f64),   // 模块度范围
    pub efficiency_range: (f64, f64),   // 全局效率范围
    pub entropy_range: (f64, f64),      // 图熵范围
}
```

### 3. 范围匹配评分
计算输入指标与阈值范围的匹配程度：
- 范围内：得分为 1.0
- 范围外：按距离指数衰减

### 4. 自动阈值学习
从标注数据自动计算阈值范围：
- 按认知状态分组
- 计算各指标的最小/最大值
- 添加 10% 边距

## 具体技术实现

### 关键数据结构

**范围评分函数**：
```rust
fn range_score(value: f64, (lo, hi): (f64, f64)) -> f64 {
    if value >= lo && value <= hi {
        return 1.0;
    }
    let range_width = (hi - lo).abs().max(1e-10);
    if value < lo {
        let distance = lo - value;
        (-distance / range_width).exp()
    } else {
        let distance = value - hi;
        (-distance / range_width).exp()
    }
}
```

**评分特性**：
- 范围内：满分 1.0
- 范围外：指数衰减，衰减率与范围宽度相关
- 避免除零：使用 `max(1e-10)`

### 核心算法流程

#### 1. 阈值评分算法
```rust
impl TopologyThreshold {
    fn score(&self, metrics: &TopologyMetrics) -> f64 {
        let scores = [
            range_score(metrics.global_mincut, self.mincut_range),
            range_score(metrics.modularity, self.modularity_range),
            range_score(metrics.global_efficiency, self.efficiency_range),
            range_score(metrics.graph_entropy, self.entropy_range),
        ];
        scores.iter().sum::<f64>() / scores.len() as f64
    }
}
```

**评分逻辑**：
- 对 4 个关键指标分别评分
- 取平均分作为整体匹配度
- 结果范围：[0.0, 1.0]

#### 2. 解码算法
```rust
pub fn decode(&self, metrics: &TopologyMetrics) -> (CognitiveState, f64) {
    if self.thresholds.is_empty() {
        return (CognitiveState::Unknown, 0.0);
    }

    let mut best_state = CognitiveState::Unknown;
    let mut best_score = -1.0_f64;

    // 遍历所有状态的阈值，找出最佳匹配
    for (state, threshold) in &self.thresholds {
        let score = threshold.score(metrics);
        if score > best_score {
            best_score = score;
            best_state = *state;
        }
    }

    (best_state, best_score.clamp(0.0, 1.0))
}
```

**特点**：
- 返回得分最高的认知状态
- 置信度即为匹配分数
- 空阈值表时返回 Unknown

#### 3. 范围计算（带边距）
```rust
fn compute_range(values: impl Iterator<Item = f64>) -> (f64, f64) {
    let vals: Vec<f64> = values.collect();
    if vals.is_empty() {
        return (0.0, 0.0);
    }

    let min = vals.iter().cloned().fold(f64::INFINITY, f64::min);
    let max = vals.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    let margin = (max - min).abs() * 0.1;  // 10% 边距

    (min - margin, max + margin)
}
```

**边距目的**：
- 增加对新数据的容忍度
- 避免过拟合训练数据
- 10% 是经验值

#### 4. 自动阈值学习
```rust
pub fn learn_thresholds(&mut self, labeled_data: &[(TopologyMetrics, CognitiveState)]) {
    // 按状态分组
    let mut grouped: HashMap<CognitiveState, Vec<&TopologyMetrics>> = HashMap::new();
    for (metrics, state) in labeled_data {
        grouped.entry(*state).or_default().push(metrics);
    }

    // 为每个状态计算阈值
    for (state, metrics_vec) in grouped {
        if metrics_vec.is_empty() {
            continue;
        }

        let mincut_range = compute_range(metrics_vec.iter().map(|m| m.global_mincut));
        let modularity_range = compute_range(metrics_vec.iter().map(|m| m.modularity));
        let efficiency_range = compute_range(metrics_vec.iter().map(|m| m.global_efficiency));
        let entropy_range = compute_range(metrics_vec.iter().map(|m| m.graph_entropy));

        self.thresholds.insert(
            state,
            TopologyThreshold {
                mincut_range,
                modularity_range,
                efficiency_range,
                entropy_range,
            },
        );
    }
}
```

**学习流程**：
1. 按认知状态分组
2. 对每个状态的每组指标计算范围
3. 添加 10% 边距
4. 存储到阈值表

## 关键代码路径与文件引用

### 内部依赖
- `lib.rs`：模块导出，暴露 `ThresholdDecoder` 和 `TopologyThreshold`
- `pipeline.rs`：集成 ThresholdDecoder 到解码器管道

### 外部依赖
- `ruv_neural_core::topology::{CognitiveState, TopologyMetrics}`
- `serde::{Deserialize, Serialize}`：TopologyThreshold 的序列化

### 调用关系
```
pipeline.rs:decode()
  └── threshold.decode(metrics)
        └── TopologyThreshold::score()
              └── range_score()  // 对每个指标

用户代码
  └── decoder.learn_thresholds(&labeled_data)
        └── compute_range()  // 对每个状态的每个指标
```

### 测试覆盖
模块包含 4 个单元测试：

1. `test_learn_thresholds`：验证从标注数据自动学习阈值
2. `test_set_threshold`：验证手动设置阈值
3. `test_empty_decoder_returns_unknown`：空解码器返回 Unknown
4. `test_confidence_in_range`：验证置信度在 [0, 1] 范围内

## 依赖与外部交互

### 依赖 crate
- `ruv-neural-core`：CognitiveState, TopologyMetrics
- `serde`：TopologyThreshold 的序列化/反序列化
- `std::collections::HashMap`：阈值存储

### 序列化格式
TopologyThreshold 支持 serde 序列化：
```json
{
  "mincut_range": [4.0, 6.0],
  "modularity_range": [0.3, 0.5],
  "efficiency_range": [0.2, 0.4],
  "entropy_range": [1.5, 2.5]
}
```

便于阈值配置的持久化和共享。

### 与 KNN 解码器对比

| 特性 | ThresholdDecoder | KnnDecoder |
|------|------------------|------------|
| 训练需求 | 可选（可手动设置） | 必需 |
| 计算复杂度 | O(N_states) | O(N_samples) |
| 可解释性 | 高（明确规则） | 低（黑盒） |
| 适用场景 | 专家知识丰富 | 数据驱动 |
| 内存占用 | 低 | 高 |

## 风险、边界与改进建议

### 当前风险与边界

1. **指标覆盖不全**：
   - 仅使用 4 个指标（mincut, modularity, efficiency, entropy）
   - 未使用 local_efficiency, fiedler_value, num_modules
   - 可能丢失重要信息

2. **硬编码边距**：
   - 10% 边距是经验值
   - 不同指标可能需要不同边距
   - 无自适应边距机制

3. **范围重叠问题**：
   - 多个状态的阈值范围可能重叠
   - 重叠区域解码不确定性高
   - 无冲突解决机制

4. **指数衰减参数**：
   - 范围外衰减率固定
   - 无参数控制衰减速度
   - 可能过于严格或宽松

5. **空范围处理**：
   - 单一样本时范围宽度为 0
   - 边距计算可能产生异常结果
   - 无最小范围限制

6. **无权重机制**：
   - 4 个指标等权重平均
   - 不同指标对状态的区分度不同
   - 无法突出关键指标

### 改进建议

1. **扩展指标覆盖**：
   ```rust
   pub struct TopologyThreshold {
       // 现有字段...
       pub local_efficiency_range: (f64, f64),
       pub fiedler_range: (f64, f64),
       pub num_modules_range: (usize, usize),  // 注意类型
   }
   ```

2. **可配置边距**：
   ```rust
   pub fn learn_thresholds_with_margin(
       &mut self,
       labeled_data: &[(TopologyMetrics, CognitiveState)],
       margin_ratio: f64,  // 可配置，默认 0.1
   );
   ```

3. **指标权重**：
   ```rust
   pub struct TopologyThreshold {
       pub ranges: ThresholdRanges,
       pub weights: [f64; 4],  // 各指标权重
   }
   
   fn score(&self, metrics: &TopologyMetrics) -> f64 {
       let scores = [/* ... */];
       scores.iter().zip(self.weights.iter())
           .map(|(s, w)| s * w)
           .sum::<f64>() / self.weights.iter().sum::<f64>()
   }
   ```

4. **模糊阈值**：
   ```rust
   pub struct FuzzyThreshold {
       pub core_range: (f64, f64),      // 完全匹配范围
       pub support_range: (f64, f64),   // 部分匹配范围
   }
   ```

5. **范围冲突检测**：
   ```rust
   pub fn check_conflicts(&self) -> Vec<(CognitiveState, CognitiveState, f64)> {
       // 返回重叠的状态对及重叠度
   }
   ```

6. **自适应学习**：
   ```rust
   pub fn learn_thresholds_optimized(&mut self, labeled_data: &[...]) {
       // 使用优化算法（如遗传算法）寻找最佳阈值
       // 最大化类间距离，最小化类内方差
   }
   ```

7. **置信度校准**：
   ```rust
   // 基于历史解码结果校准置信度
   pub fn calibrate(&mut self, validation_data: &[...]) {
       // 实现 Platt 缩放或等渗回归
   }
   ```

8. **多分辨率阈值**：
   ```rust
   pub struct HierarchicalThreshold {
       pub coarse: TopologyThreshold,   // 粗粒度分类
       pub fine: HashMap<CognitiveState, TopologyThreshold>,  // 细粒度
   }
   ```
