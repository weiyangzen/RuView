# transition_decoder.rs 深度研究文档

## 场景与职责

`transition_decoder.rs` 实现了基于时序拓扑动态的认知状态转移检测解码器。该模块是 rUv Neural Decoder crate 的时序分析组件，主要功能包括：

1. **状态转移检测**：识别认知状态之间的转换（如 Rest → Focused）
2. **滑动窗口分析**：维护最近拓扑指标的历史记录
3. **模式匹配**：将观察到的拓扑变化与预定义的转移模式匹配
4. **时序动态建模**：捕捉大脑网络拓扑的时间演化特征

该解码器适用于需要检测认知状态变化的场景，如任务切换检测、警觉度变化监测、睡眠阶段转换识别等。

## 功能点目的

### 1. TransitionDecoder 结构体
转移解码器的核心实现：

```rust
pub struct TransitionDecoder {
    current_state: CognitiveState,           // 当前认知状态
    transition_patterns: HashMap<(CognitiveState, CognitiveState), TransitionPattern>,
    history: Vec<TopologyMetrics>,           // 拓扑指标历史
    window_size: usize,                      // 滑动窗口大小
}
```

### 2. TransitionPattern 转移模式
描述状态转移期间的预期拓扑变化：

```rust
pub struct TransitionPattern {
    pub mincut_delta: f64,       // 全局最小割的预期变化
    pub modularity_delta: f64,   // 模块度的预期变化
    pub duration_s: f64,         // 预期转移持续时间（秒）
}
```

### 3. StateTransition 检测结果
检测到的状态转移记录：

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct StateTransition {
    pub from: CognitiveState,    // 转移前状态
    pub to: CognitiveState,      // 转移后状态
    pub confidence: f64,         // 检测置信度 [0, 1]
    pub timestamp: f64,          // 检测时间戳
}
```

### 4. 高斯匹配评分
使用高斯函数评估观察到的变化与预期模式的匹配程度。

## 具体技术实现

### 关键数据结构

**滑动窗口管理**：
```rust
pub fn update(&mut self, metrics: TopologyMetrics) -> Option<StateTransition> {
    self.history.push(metrics);

    // 修剪历史到窗口大小
    if self.history.len() > self.window_size {
        let excess = self.history.len() - self.window_size;
        self.history.drain(..excess);
    }

    // 需要至少 2 个样本计算变化
    if self.history.len() < 2 {
        return None;
    }

    // ... 检测逻辑
}
```

### 核心算法流程

#### 1. 变化量计算
```rust
let oldest = &self.history[0];
let newest = self.history.last().unwrap();

let observed_mincut_delta = newest.global_mincut - oldest.global_mincut;
let observed_modularity_delta = newest.modularity - oldest.modularity;
let observed_duration = newest.timestamp - oldest.timestamp;
```

**计算内容**：
- 最小割变化量（Δmincut）
- 模块度变化量（Δmodularity）
- 时间跨度（duration）

#### 2. 模式匹配评分
```rust
fn pattern_match_score(
    observed_mincut_delta: f64,
    observed_modularity_delta: f64,
    observed_duration: f64,
    pattern: &TransitionPattern,
) -> f64 {
    // 最小割评分
    let mincut_score = if pattern.mincut_delta.abs() < 1e-10 {
        if observed_mincut_delta.abs() < 0.5 {
            1.0
        } else {
            0.5
        }
    } else {
        let ratio = observed_mincut_delta / pattern.mincut_delta;
        gaussian_score(ratio, 1.0, 0.5)
    };

    // 模块度评分
    let modularity_score = if pattern.modularity_delta.abs() < 1e-10 {
        if observed_modularity_delta.abs() < 0.05 {
            1.0
        } else {
            0.5
        }
    } else {
        let ratio = observed_modularity_delta / pattern.modularity_delta;
        gaussian_score(ratio, 1.0, 0.5)
    };

    // 持续时间评分
    let duration_score = if pattern.duration_s.abs() < 1e-10 {
        1.0
    } else {
        let ratio = observed_duration / pattern.duration_s;
        gaussian_score(ratio, 1.0, 0.5)
    };

    (mincut_score + modularity_score + duration_score) / 3.0
}
```

**评分逻辑**：
- 预期变化为 0 时：观察变化小于阈值得 1.0，否则 0.5
- 预期变化非 0 时：计算观察/预期比率，用高斯函数评分
- 最终分数：三个维度平均分

#### 3. 高斯评分函数
```rust
fn gaussian_score(value: f64, center: f64, sigma: f64) -> f64 {
    let diff = value - center;
    (-0.5 * (diff / sigma).powi(2)).exp()
}
```

**特性**：
- 中心在 `center`（比率为 1.0 时满分）
- 宽度由 `sigma` 控制（默认 0.5）
- 值偏离中心时指数衰减

#### 4. 转移检测决策
```rust
pub fn update(&mut self, metrics: TopologyMetrics) -> Option<StateTransition> {
    // ... 历史更新和变化计算 ...

    let mut best_match: Option<(CognitiveState, f64)> = None;

    for (&(from, to), pattern) in &self.transition_patterns {
        // 只考虑从当前状态开始的模式
        if from != self.current_state {
            continue;
        }

        let score = pattern_match_score(
            observed_mincut_delta,
            observed_modularity_delta,
            observed_duration,
            pattern,
        );

        // 阈值：0.5
        if score > 0.5 {
            if let Some((_, best_score)) = &best_match {
                if score > *best_score {
                    best_match = Some((to, score));
                }
            } else {
                best_match = Some((to, score));
            }
        }
    }

    if let Some((to_state, confidence)) = best_match {
        let transition = StateTransition {
            from: self.current_state,
            to: to_state,
            confidence: confidence.clamp(0.0, 1.0),
            timestamp: newest.timestamp,
        };
        self.current_state = to_state;  // 更新当前状态
        Some(transition)
    } else {
        None
    }
}
```

**决策逻辑**：
- 仅匹配从当前状态开始的模式
- 匹配分数 > 0.5 视为候选
- 选择最高分的候选
- 检测成功后更新当前状态

#### 5. 窗口大小处理
```rust
pub fn new(window_size: usize) -> Self {
    let window_size = if window_size < 2 { 2 } else { window_size };
    Self {
        current_state: CognitiveState::Unknown,
        transition_patterns: HashMap::new(),
        history: Vec::new(),
        window_size,
    }
}
```

**边界处理**：
- 最小窗口大小为 2（需要至少 2 点计算变化）
- 历史超过窗口大小时自动修剪

## 关键代码路径与文件引用

### 内部依赖
- `lib.rs`：模块导出，暴露 `TransitionDecoder`, `TransitionPattern`, `StateTransition`
- `pipeline.rs`：集成 TransitionDecoder 到解码器管道

### 外部依赖
- `ruv_neural_core::topology::{CognitiveState, TopologyMetrics}`
- `serde::{Deserialize, Serialize}`：StateTransition 的序列化

### 调用关系
```
pipeline.rs:decode()
  └── transition.update(metrics.clone())
        ├── history.push(metrics)
        ├── 计算变化量 (oldest vs newest)
        ├── pattern_match_score()  // 对每个匹配的模式
        │     └── gaussian_score()
        └── 返回 StateTransition (如果检测到)

用户代码
  └── decoder.register_pattern(from, to, pattern)
```

### 测试覆盖
模块包含 5 个单元测试：

1. `test_detect_state_transition`：验证能检测到符合模式的状态转移
2. `test_no_transition_without_pattern`：无匹配模式时不应检测到转移
3. `test_window_trimming`：验证滑动窗口正确修剪
4. `test_single_sample_no_transition`：单样本时不应检测（需要至少 2 个）

## 依赖与外部交互

### 依赖 crate
- `ruv-neural-core`：CognitiveState, TopologyMetrics
- `serde`：StateTransition 的序列化/反序列化
- `std::collections::HashMap`：模式存储

### 序列化格式
StateTransition 支持 serde 序列化：
```json
{
  "from": "Rest",
  "to": "Focused",
  "confidence": 0.85,
  "timestamp": 1234567890.5
}
```

### 模式注册示例
```rust
let mut decoder = TransitionDecoder::new(5);
decoder.set_current_state(CognitiveState::Rest);

// 注册 Rest -> Focused 的转移模式
decoder.register_pattern(
    CognitiveState::Rest,
    CognitiveState::Focused,
    TransitionPattern {
        mincut_delta: 3.0,       // 最小割增加 3
        modularity_delta: 0.2,   // 模块度增加 0.2
        duration_s: 2.0,         // 持续约 2 秒
    },
);
```

### 与其他解码器的关系

| 解码器 | 时间维度 | 输出类型 | 主要用途 |
|--------|----------|----------|----------|
| KnnDecoder | 无 | CognitiveState | 单点分类 |
| ThresholdDecoder | 无 | CognitiveState | 单点分类 |
| TransitionDecoder | 有 | StateTransition | 变化检测 |

TransitionDecoder 的独特价值在于捕捉**状态变化过程**，而非静态状态。

## 风险、边界与改进建议

### 当前风险与边界

1. **硬编码阈值**：
   - 匹配分数阈值 0.5 是硬编码的
   - 不同应用场景可能需要不同敏感度
   - 无自适应阈值机制

2. **固定高斯参数**：
   - sigma = 0.5 对所有模式固定
   - 不同转移类型可能需要不同容忍度
   - 无 per-pattern 参数

3. **零变化处理**：
   - 预期变化为 0 时的阈值（0.5 和 0.05）是经验值
   - 可能过于严格或宽松

4. **状态更新副作用**：
   - `update()` 方法会修改 `current_state`
   - 误检测会导致状态错误跳转
   - 无回滚机制

5. **单模式假设**：
   - 假设一次只发生一种转移
   - 快速连续转移可能丢失
   - 无复合转移检测

6. **窗口大小敏感**：
   - 窗口大小影响变化量计算
   - 过快或过慢的转移可能检测不到
   - 无自适应窗口

7. **模式覆盖不全**：
   - 只考虑从当前状态出发的模式
   - 未考虑双向或多步转移

### 改进建议

1. **可配置检测阈值**：
   ```rust
   pub struct TransitionConfig {
       pub match_threshold: f64,      // 默认 0.5
       pub zero_delta_threshold: f64, // 默认 0.5 (mincut), 0.05 (modularity)
   }
   ```

2. **Per-pattern 参数**：
   ```rust
   pub struct TransitionPattern {
       pub mincut_delta: f64,
       pub modularity_delta: f64,
       pub duration_s: f64,
       pub sigma: f64,              // 每个模式的容忍度
       pub weight: f64,             // 模式优先级权重
   }
   ```

3. **自适应窗口**：
   ```rust
   pub fn update_adaptive(&mut self, metrics: TopologyMetrics) -> Option<StateTransition> {
       // 根据最近的变化率动态调整窗口大小
       // 变化快时缩小窗口，变化慢时扩大窗口
   }
   ```

4. **状态机验证**：
   ```rust
   pub struct ValidTransitions {
       pub allowed: HashSet<(CognitiveState, CognitiveState)>,
   }
   
   // 只注册和匹配允许的状态转移
   ```

5. **复合转移检测**：
   ```rust
   pub struct CompositeTransition {
       pub steps: Vec<(CognitiveState, TransitionPattern)>,
       pub total_duration_range: (f64, f64),
   }
   ```

6. **置信度历史**：
   ```rust
   pub struct TransitionDecoder {
       // ...
       pub confidence_history: VecDeque<f64>,
       pub min_consecutive_detections: usize,  // 需要连续多次检测才确认
   }
   ```

7. **双向转移支持**：
   ```rust
   pub fn register_bidirectional_pattern(
       &mut self,
       state_a: CognitiveState,
       state_b: CognitiveState,
       pattern_a_to_b: TransitionPattern,
       pattern_b_to_a: TransitionPattern,
   );
   ```

8. **转移概率模型**：
   ```rust
   pub struct MarkovTransitionModel {
       pub transition_probs: HashMap<(CognitiveState, CognitiveState), f64>,
   }
   
   // 结合先验概率和观察分数
   pub fn update_with_prior(&mut self, metrics: TopologyMetrics, prior: &MarkovTransitionModel);
   ```

9. **延迟确认机制**：
   ```rust
   pub fn update(&mut self, metrics: TopologyMetrics) -> Option<StateTransition> {
       // 检测到候选转移后，等待更多数据确认
       // 减少误检测
   }
   ```

10. **转移持续时间估计**：
    ```rust
    pub struct StateTransition {
        // ...
        pub estimated_duration: f64,  // 估计的转移持续时间
        pub completion_percentage: f64,  // 转移完成百分比
    }
    ```
