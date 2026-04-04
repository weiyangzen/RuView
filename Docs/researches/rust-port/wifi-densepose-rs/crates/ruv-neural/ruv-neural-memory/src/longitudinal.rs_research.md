# longitudinal.rs 深度研究文档

## 场景与职责

`longitudinal.rs` 实现神经嵌入的纵向跟踪和漂移检测功能，用于分析受试者神经状态随时间的演变趋势。该模块是长期神经监测应用的核心组件，能够识别认知状态的渐进变化、异常波动和周期性模式。

**核心职责：**
- 建立基线神经状态参考
- 跟踪观测序列与基线的偏离程度
- 检测趋势方向（改善/恶化/稳定/振荡）
- 计算异常分数用于异常检测

**应用场景：**
- 长期脑机接口 (BCI) 监测
- 神经反馈训练效果评估
- 认知衰退早期检测
- 治疗效果纵向评估
- 睡眠模式长期分析

## 功能点目的

### 1. 趋势方向枚举 (`TrendDirection`)

```rust
pub enum TrendDirection {
    Stable,      // 与基线无显著变化
    Improving,   // 距离基线越来越近（改善）
    Degrading,   // 距离基线越来越远（恶化）
    Oscillating, // 在改善和恶化之间交替
}
```

提供语义化的趋势分类，便于下游应用理解和响应。

### 2. 纵向跟踪器 (`LongitudinalTracker`)

核心结构体，维护基线和当前观测轨迹：

```rust
pub struct LongitudinalTracker {
    baseline_embeddings: Vec<NeuralEmbedding>,  // 参考状态
    current_trajectory: Vec<NeuralEmbedding>,   // 观测序列
    drift_threshold: f64,                       // 漂移判定阈值
}
```

### 3. 漂移计算 (`compute_drift`)

计算当前轨迹相对于基线的平均偏离程度：

```rust
pub fn compute_drift(&self) -> f64
```

算法：对每个观测，计算到最近基线点的欧氏距离，取平均。

### 4. 趋势检测 (`detect_trend`)

基于轨迹前后两半的比较判定趋势方向：

```rust
pub fn detect_trend(&self) -> TrendDirection
```

**判定逻辑：**
1. 需要至少4个观测点
2. 比较前半段和后半段的平均距离
3. 差值小于阈值10% → 检查振荡 → 否则稳定
4. 差值显著为正 → 恶化
5. 差值显著为负 → 改善

### 5. 异常分数 (`anomaly_score`)

基于 Sigmoid 函数将距离映射到 [0,1] 分数：

```rust
pub fn anomaly_score(&self, embedding: &NeuralEmbedding) -> f64
```

公式：`score = 1 - exp(-dist / threshold)`

## 具体技术实现

### 漂移计算算法

```rust
pub fn compute_drift(&self) -> f64 {
    if self.baseline_embeddings.is_empty() || self.current_trajectory.is_empty() {
        return 0.0;
    }

    let total_drift: f64 = self
        .current_trajectory
        .iter()
        .map(|obs| self.min_distance_to_baseline(obs))
        .sum();

    total_drift / self.current_trajectory.len() as f64
}
```

**复杂度**: O(T × B)，T 是轨迹长度，B 是基线大小。

### 趋势检测算法

```rust
pub fn detect_trend(&self) -> TrendDirection {
    if self.current_trajectory.len() < 4 || self.baseline_embeddings.is_empty() {
        return TrendDirection::Stable;
    }

    let mid = self.current_trajectory.len() / 2;
    let first_half: Vec<f64> = self.current_trajectory[..mid]
        .iter()
        .map(|obs| self.min_distance_to_baseline(obs))
        .collect();
    let second_half: Vec<f64> = self.current_trajectory[mid..]
        .iter()
        .map(|obs| self.min_distance_to_baseline(obs))
        .collect();

    let first_mean = mean(&first_half);
    let second_mean = mean(&second_half);
    let diff = second_mean - first_mean;

    if diff.abs() < self.drift_threshold * 0.1 {
        // 检查振荡：统计符号变化次数
        let diffs: Vec<f64> = self
            .current_trajectory
            .windows(2)
            .map(|w| self.min_distance_to_baseline(&w[1]) - self.min_distance_to_baseline(&w[0]))
            .collect();

        let sign_changes = diffs
            .windows(2)
            .filter(|w| w[0].signum() != w[1].signum())
            .count();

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

**振荡检测逻辑**：如果符号变化次数超过差分数组的一半，判定为振荡。

### 异常分数计算

```rust
pub fn anomaly_score(&self, embedding: &NeuralEmbedding) -> f64 {
    if self.baseline_embeddings.is_empty() {
        return 0.0;
    }

    let dist = self.min_distance_to_baseline(embedding);
    1.0 - (-dist / self.drift_threshold).exp()
}
```

使用指数衰减函数将距离映射到概率-like 分数。

### 辅助函数

```rust
fn min_distance_to_baseline(&self, embedding: &NeuralEmbedding) -> f64 {
    self.baseline_embeddings
        .iter()
        .filter_map(|base| base.euclidean_distance(embedding).ok())
        .fold(f64::MAX, f64::min)
}

fn mean(values: &[f64]) -> f64 {
    if values.is_empty() {
        return 0.0;
    }
    values.iter().sum::<f64>() / values.len() as f64
}
```

## 关键代码路径与文件引用

### API 方法映射

| 方法 | 功能 | 行号 |
|------|------|------|
| `new` | 创建跟踪器 | 30-38 |
| `set_baseline` | 设置基线 | 40-43 |
| `add_observation` | 添加观测 | 45-48 |
| `num_observations` | 获取观测数 | 50-53 |
| `compute_drift` | 计算漂移 | 55-72 |
| `detect_trend` | 检测趋势 | 74-123 |
| `anomaly_score` | 异常分数 | 125-138 |
| `min_distance_to_baseline` | 最小距离 | 140-146 |

### 测试覆盖

| 测试用例 | 验证内容 | 行号 |
|----------|----------|------|
| `empty_tracker_returns_zero_drift` | 空状态处理 | 179-183 |
| `no_drift_when_same_as_baseline` | 基线匹配零漂移 | 185-192 |
| `detects_known_drift` | 漂移检测正确性 | 194-207 |
| `degrading_trend_detected` | 恶化趋势识别 | 209-224 |
| `improving_trend_detected` | 改善趋势识别 | 226-244 |
| `anomaly_score_increases_with_distance` | 异常分数单调性 | 246-260 |
| `anomaly_score_zero_without_baseline` | 无基线时零异常 | 262-267 |

### 测试辅助函数

```rust
fn make_embedding(vector: Vec<f64>, timestamp: f64) -> NeuralEmbedding {
    NeuralEmbedding::new(
        vector,
        timestamp,
        EmbeddingMetadata {
            subject_id: Some("subj1".to_string()),
            session_id: None,
            cognitive_state: Some(CognitiveState::Rest),
            source_atlas: Atlas::Schaefer100,
            embedding_method: "test".to_string(),
        },
    ).unwrap()
}
```

## 依赖与外部交互

### 外部依赖

```rust
use ruv_neural_core::embedding::NeuralEmbedding;
```

仅依赖核心嵌入类型，保持最小耦合。

### 核心类型使用

| 类型 | 来源 | 用途 |
|------|------|------|
| `NeuralEmbedding` | `ruv_neural_core::embedding` | 神经嵌入向量 |
| `Atlas` | `ruv_neural_core::brain` | 测试数据构造 |
| `EmbeddingMetadata` | `ruv_neural_core::embedding` | 测试元数据 |
| `CognitiveState` | `ruv_neural_core::topology` | 测试状态 |

### 调用关系

**被调用方：**
- 通过 `lib.rs` 公开：`pub use longitudinal::{LongitudinalTracker, TrendDirection}`
- 下游应用可用于实时监测和报告生成

**与其他模块协作：**
```
SessionMemory (提供时间序列数据)
    ↓
LongitudinalTracker (分析趋势)
    ↓
应用层 (生成警报/报告)
```

## 风险、边界与改进建议

### 已知限制

1. **计算复杂度**: O(T×B) 的漂移计算在基线大时可能成为瓶颈
2. **内存占用**: 同时保存基线和轨迹，内存使用线性增长
3. **阈值敏感**: 漂移阈值需要领域知识调优
4. **趋势检测延迟**: 需要至少4个观测点才能检测趋势
5. **无时间权重**: 所有观测等权重，不支持近期加权

### 边界条件

| 场景 | 行为 |
|------|------|
| 空基线 | drift=0, anomaly_score=0, trend=Stable |
| 空轨迹 | drift=0 |
| 轨迹 < 4 | trend=Stable |
| 距离计算失败 | 跳过该基线点（filter_map） |

### 改进建议

1. **性能优化**:
   ```rust
   // 使用 HNSW 索引加速最近邻搜索
   pub struct LongitudinalTracker {
       baseline_index: HnswIndex,
       // ...
   }
   ```

2. **时间加权**:
   ```rust
   pub fn compute_drift_weighted(&self, half_life: f64) -> f64 {
       // 近期观测赋予更高权重
   }
   ```

3. **滑动窗口**:
   ```rust
   pub fn set_trajectory_window(&mut self, max_size: usize) {
       // 限制轨迹长度，旧数据自动淘汰
   }
   ```

4. **统计置信度**:
   ```rust
   pub fn drift_confidence_interval(&self, confidence: f64) -> (f64, f64) {
       // 返回漂移估计的置信区间
   }
   ```

5. **多基线支持**:
   ```rust
   pub struct MultiBaselineTracker {
       baselines: HashMap<String, Vec<NeuralEmbedding>>,
       // 支持不同条件/时间段的多个基线
   }
   ```

6. **序列化支持**:
   ```rust
   #[derive(Serialize, Deserialize)]
   pub struct LongitudinalTracker {
       // 添加 serde 支持以便持久化
   }
   ```

### 算法局限性

当前趋势检测使用简单的前后比较，可能的问题：
- 对非单调趋势敏感（如先改善后恶化）
- 不考虑时间间隔（不均匀采样）
- 振荡检测可能产生假阳性

建议引入更稳健的统计方法：
- Mann-Kendall 趋势检验
- 季节性分解 (STL)
- 变点检测 (CPD)
