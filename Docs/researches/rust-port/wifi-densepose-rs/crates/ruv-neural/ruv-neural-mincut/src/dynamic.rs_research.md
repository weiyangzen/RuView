# dynamic.rs 深入研究

## 场景与职责

`dynamic.rs` 是 `ruv-neural-mincut` crate 的动态最小割追踪模块，提供对时序脑网络图的最小割演化的追踪和分析能力。该模块是连接静态 mincut 算法和时序相干性检测的桥梁。

### 核心职责

1. **时序追踪**：维护最小割结果的历史记录，支持时间序列分析
2. **拓扑转换检测**：识别网络整合（Integration）与分离（Segregation）事件
3. **动态指标计算**：
   - 变化率（Rate of change）
   - 整合-分离平衡指数（Integration-segregation balance index）
   - 分区稳定性（Partition stability）
4. **基线管理**：支持从静息态数据建立基线，用于相对变化分析

### 应用场景

- **动态功能连接分析**：追踪脑网络随时间的拓扑变化
- **认知任务监测**：实时监测任务执行过程中的网络重组
- **疾病进展追踪**：长期监测神经疾病的网络退化模式
- **药物效应评估**：量化药物对脑网络连接的影响

## 功能点目的

### 1. DynamicMincutTracker 结构体

**核心状态管理**：
```rust
pub struct DynamicMincutTracker {
    history: Vec<MincutResult>,      // 最小割结果历史
    timestamps: Vec<f64>,            // 对应时间戳
    baseline: Option<f64>,           // 静息态基线（可选）
}
```

**设计决策**：
- 分离存储 `history` 和 `timestamps` 而非使用元组，便于独立访问
- `baseline` 为 `Option` 类型，支持延迟设置或无基线模式

### 2. update 方法

**增量更新流程**：
```
输入: BrainGraph
输出: Result<MincutResult>

1. 调用 stoer_wagner_mincut(graph) 计算当前最小割
2. 将时间戳 (graph.timestamp) 添加到 timestamps
3. 将结果克隆添加到 history
4. 返回当前结果
```

**复杂度**：每次更新 O(V³)，来自 Stoer-Wagner 算法

### 3. detect_transitions 方法

**拓扑转换检测算法**：

```
输入: threshold (变化阈值比例)
输出: Vec<TopologyTransition>

1. 确定基线：
   baseline = self.baseline.unwrap_or(mean(cut_values))

2. 计算绝对变化阈值：
   change_threshold = threshold * baseline

3. 遍历相邻时间点：
   对于 i in 1..history.len():
       delta = history[i].cut_value - history[i-1].cut_value
       
       若 |delta| > change_threshold:
           direction = if delta < 0 { Integration } else { Segregation }
           magnitude = |delta| / baseline
           
           创建 TopologyTransition {
               timestamp: timestamps[i],
               mincut_before: history[i-1].cut_value,
               mincut_after: history[i].cut_value,
               direction,
               magnitude,
           }
```

**整合 vs 分离判定**：
- **Integration（整合）**：最小割下降，网络间连接增强，模块合并
- **Segregation（分离）**：最小割上升，网络间连接减弱，模块分化

### 4. rate_of_change 方法

**变化率计算**：
```
对于相邻时间点 i-1 和 i:
    dt = timestamps[i] - timestamps[i-1]
    dcut = history[i].cut_value - history[i-1].cut_value
    rate = dcut / dt
    timestamp = (timestamps[i] + timestamps[i-1]) / 2  // 中点时间
```

**用途**：识别网络重组的剧烈程度，高变化率可能对应认知状态转换

### 5. integration_index 方法

**整合指数计算**：
```
I(t) = 1.0 - mincut(t) / max_mincut

其中：
- max_mincut = max(history[i].cut_value)
- I(t) ∈ [0, 1]
- I(t) ≈ 1: 高度整合状态（最小割接近0，网络高度连接）
- I(t) ≈ 0: 高度分离状态（最小割最大，网络高度分化）
```

**神经科学解释**：
- 高整合指数对应全脑协同工作（如专注任务）
- 低整合指数对应功能特化（如静息态默认模式网络活跃）

### 6. partition_stability 方法

**分区稳定性计算（Jaccard 相似度）**：
```
对于时间点 i:
    prev_a = history[i-1].partition_a (作为集合)
    curr_a = history[i].partition_a (作为集合)
    curr_b = history[i].partition_b (作为集合)
    
    jaccard_aa = |prev_a ∩ curr_a| / |prev_a ∪ curr_a|
    jaccard_ab = |prev_a ∩ curr_b| / |prev_a ∪ curr_b|
    
    stability[i] = max(jaccard_aa, jaccard_ab)
```

**处理分区标签翻转**：
- 由于 mincut 结果的分区标签是任意的（A/B 可互换），计算两种匹配方式的相似度并取最大值

### 7. TopologyTransition 结构体

**转换事件记录**：
```rust
pub struct TopologyTransition {
    pub timestamp: f64,           // 转换发生时间
    pub mincut_before: f64,       // 转换前最小割值
    pub mincut_after: f64,        // 转换后最小割值
    pub direction: TransitionDirection,  // Integration 或 Segregation
    pub magnitude: f64,           // 相对基线的变化幅度
}
```

## 具体技术实现

### Jaccard 相似度计算
```rust
fn jaccard_similarity(a: &HashSet<usize>, b: &HashSet<usize>) -> f64 {
    let intersection = a.intersection(b).count() as f64;
    let union = a.union(b).count() as f64;
    if union == 0.0 { 1.0 } else { intersection / union }
}
```

### 基线处理策略

| 场景 | 处理方式 |
|------|----------|
| 用户设置了基线 | 使用用户指定值 |
| 未设置基线 | 使用历史平均 |
| 基线 ≤ 0 | 返回空结果（避免除零） |

### 时间戳对齐

- 变化率使用相邻时间戳的中点，表示变化发生的"代表时刻"
- 转换检测使用转换后的时间戳，表示新状态的起点

## 关键代码路径与文件引用

### 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `stoer_wagner_mincut` | `crate::stoer_wagner` | 核心 mincut 计算 |

### 外部依赖（ruv-neural-core）
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraph` | `ruv_neural_core::graph` | 输入图类型 |
| `MincutResult` | `ruv_neural_core::topology` | 最小割结果类型 |
| `Result` | `ruv_neural_core` | 错误处理 |

### 调用关系图
```
DynamicMincutTracker::update
    └── stoer_wagner_mincut

DynamicMincutTracker::detect_transitions
    ├── Self::baseline (或计算平均值)
    └── 遍历 history 比较相邻值

DynamicMincutTracker::rate_of_change
    └── 遍历 history 计算差分

DynamicMincardTracker::integration_index
    └── 遍历 history 找最大值

DynamicMincutTracker::partition_stability
    └── jaccard_similarity (多次调用)
```

## 依赖与外部交互

### Crate 依赖
- **ruv-neural-core**: 核心数据类型和错误处理
- **serde**: 转换事件的序列化支持

### 标准库使用
- `std::collections::HashSet`: 用于 Jaccard 相似度计算

### 测试覆盖

| 测试用例 | 目的 |
|----------|------|
| `test_tracker_basic` | 基本追踪功能 |
| `test_tracker_timeseries` | 时间序列提取 |
| `test_detect_transitions` | 转换检测 |
| `test_rate_of_change` | 变化率计算 |
| `test_integration_index` | 整合指数 |
| `test_partition_stability` | 分区稳定性 |
| `test_default_tracker` | Default trait |
| `test_transition_direction` | 方向判定 |

## 风险、边界与改进建议

### 当前风险

1. **内存线性增长**
   - `history` 和 `timestamps` 随时间线性增长
   - 长期运行可能导致内存耗尽
   - 建议：添加滑动窗口或历史压缩机制

2. **Jaccard 计算开销**
   - 每次 `partition_stability` 调用都重建 HashSet
   - 建议：缓存分区集合表示

3. **基线漂移**
   - 使用历史平均作为基线时，基线会随新数据漂移
   - 建议：支持固定基线或指数移动平均

4. **无异常值处理**
   - 单次异常值可能导致错误的转换检测
   - 建议：添加中值滤波或异常值检测

### 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| 单点历史 | 返回空向量 | 符合预期 |
| 恒定序列 | 无转换检测 | 符合预期 |
| 基线 = 0 | 返回空向量 | 静默失败，应报错 |
| dt = 0 | 跳过变化率计算 | 可能导致数据丢失 |

### 改进建议

1. **滑动窗口支持**
   ```rust
   pub struct DynamicMincutTracker {
       // ... 现有字段
       max_history_size: Option<usize>,  // 限制历史长度
   }
   
   impl DynamicMincutTracker {
       pub fn with_capacity(max_size: usize) -> Self { ... }
       
       fn trim_history(&mut self) {
           if let Some(max) = self.max_history_size {
               while self.history.len() > max {
                   self.history.remove(0);
                   self.timestamps.remove(0);
               }
           }
       }
   }
   ```

2. **增量基线更新**
   ```rust
   pub fn update_baseline_ema(&mut self, alpha: f64) {
       if let Some(last) = self.history.last() {
           let new_baseline = alpha * last.cut_value + 
                             (1.0 - alpha) * self.baseline.unwrap_or(last.cut_value);
           self.baseline = Some(new_baseline);
       }
   }
   ```

3. **批量更新优化**
   ```rust
   pub fn update_batch(&mut self, graphs: &[BrainGraph]) -> Result<Vec<MincutResult>> {
       // 批量处理，减少重复分配
       graphs.iter().map(|g| self.update(g)).collect()
   }
   ```

4. **持久化支持**
   ```rust
   impl DynamicMincutTracker {
       pub fn save_to_file(&self, path: &Path) -> Result<()> { ... }
       pub fn load_from_file(path: &Path) -> Result<Self> { ... }
   }
   ```

5. **并行分析**
   ```rust
   // 使用 rayon 并行计算多个指标
   pub fn compute_all_metrics(&self) -> (Vec<_>, Vec<_>, Vec<_>) {
       rayon::join(
           || self.rate_of_change(),
           || self.integration_index(),
           || self.partition_stability(),
       )
   }
   ```

6. **统计摘要**
   ```rust
   pub struct TrackerSummary {
       pub mean_mincut: f64,
       pub std_mincut: f64,
       pub num_transitions: usize,
       pub mean_stability: f64,
   }
   
   impl DynamicMincutTracker {
       pub fn summarize(&self) -> TrackerSummary { ... }
   }
   ```
