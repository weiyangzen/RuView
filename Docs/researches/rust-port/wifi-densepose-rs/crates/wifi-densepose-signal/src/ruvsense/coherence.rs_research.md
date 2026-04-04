# coherence.rs 深度研究文档

## 场景与职责

`coherence.rs` 实现 RuView 系统的**相干性度量计算**（ADR-029 Section 2.5）。该模块负责量化当前 CSI 观测与运行参考模板之间的一致性，是区分环境漂移（environmental drift）和人体运动（body motion）的关键组件。

### 核心应用场景
1. **信号质量评估**：判断当前 CSI 帧是否可靠
2. **环境漂移检测**：识别温度、湿度变化导致的基线偏移
3. **动态/静态分解**：将信号分解为环境分量和人体运动分量
4. **自适应滤波**：为下游 Kalman 滤波器提供测量噪声估计

### 在 RuvSense 管道中的位置
```
multiband.rs → phase_align.rs → multistatic.rs → 
    coherence.rs → coherence_gate.rs → pose_tracker.rs
```

### 核心设计思想
- **低方差子载波主导**：稳定子载波对相干分数贡献更大
- **高方差容忍**：人体运动导致的子载波波动不会显著影响分数
- **EMA 参考更新**：指数移动平均自适应跟踪环境变化

---

## 功能点目的

### 1. 相干性分数计算 (Coherence Score)
**目的**：量化当前观测与参考模板的匹配程度

**数学公式**：
```
score = Σ(w_i * exp(-0.5 * z_i²)) / Σ(w_i)

其中：
- z_i = |current_i - reference_i| / √variance_i  （z-score）
- w_i = 1 / (variance_i + ε)  （方差倒数权重）
```

**特性**：
- 分数范围 [0.0, 1.0]，1.0 表示完全匹配
- 低方差子载波（稳定环境）权重更高
- 高方差子载波（人体运动）权重较低

### 2. 漂移轮廓分类 (Drift Profile Classification)
**目的**：区分不同类型的环境变化

| 类型 | 条件 | 含义 |
|------|------|------|
| `Stable` | score ≥ 0.85 | 环境稳定，无显著基线漂移 |
| `StepChange` | score < 0.85 && stale < 10 | 突变（门打开、家具移动） |
| `Linear` | score < 0.85 && stale ≥ 10 | 线性漂移（温度、湿度变化） |

### 3. 参考模板更新 (Reference Update)
**目的**：自适应跟踪环境变化

**EMA 更新公式**：
```
reference_new = decay * reference_old + (1 - decay) * observation
variance_new = decay * variance_old + (1 - decay) * (obs - ref_old)²
```

- 默认 `decay = 0.95`（对应约 20 帧时间常数 @ 20Hz）
- 仅当相干性分数 ≥ accept_threshold 时更新

### 4. 异常子载波识别 (Outlier Detection)
**目的**：诊断哪些子载波导致相干性下降

- 计算每个子载波的 z-score
- 识别 z-score 超过阈值的异常子载波
- 用于调试和频谱分析

---

## 具体技术实现

### 关键数据结构

```rust
/// 相干性错误类型
#[derive(Debug, thiserror::Error)]
pub enum CoherenceError {
    #[error("Empty input for coherence computation")]
    EmptyInput,
    
    #[error("Length mismatch: current={current}, reference={reference}, variance={variance}")]
    LengthMismatch { current: usize, reference: usize, variance: usize },
    
    #[error("Invalid EMA decay rate: {0} (must be in (0, 1))")]
    InvalidDecay(f32),
}

/// 漂移轮廓分类
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum DriftProfile {
    Stable,      // 环境稳定
    Linear,      // 慢速线性漂移
    StepChange,  // 突变
}

/// 相干性状态（聚合根）
#[derive(Debug, Clone)]
pub struct CoherenceState {
    reference: Vec<f32>,        // 每子载波参考幅度（EMA）
    variance: Vec<f32>,         // 每子载波方差
    decay: f32,                 // EMA 衰减率（默认 0.95）
    current_score: f32,         // 当前相干性分数
    stale_count: u64,           // 上次接受测量后的帧数
    drift_profile: DriftProfile,// 当前漂移轮廓
    accept_threshold: f32,      // 接受阈值
    initialized: bool,          // 是否已初始化
}
```

### 核心算法流程

#### 1. 状态初始化
```rust
pub fn new(n_subcarriers: usize, accept_threshold: f32) -> Self {
    Self {
        reference: vec![0.0; n_subcarriers],
        variance: vec![1.0; n_subcarriers],  // 初始方差为 1
        decay: 0.95,
        current_score: 1.0,
        stale_count: 0,
        drift_profile: DriftProfile::Stable,
        accept_threshold,
        initialized: false,
    }
}

pub fn with_decay(n_subcarriers: usize, accept_threshold: f32, decay: f32) 
    -> Result<Self, CoherenceError> {
    if decay <= 0.0 || decay >= 1.0 {
        return Err(CoherenceError::InvalidDecay(decay));
    }
    // ...
}
```

#### 2. 相干性分数计算
```rust
pub fn coherence_score(
    current: &[f32],
    reference: &[f32],
    variance: &[f32],
) -> f32 {
    let n = current.len().min(reference.len()).min(variance.len());
    if n == 0 { return 0.0; }

    let epsilon = 1e-6_f32;
    let mut weighted_sum = 0.0_f32;
    let mut weight_sum = 0.0_f32;

    for i in 0..n {
        let var = variance[i].max(epsilon);
        let z = (current[i] - reference[i]).abs() / var.sqrt();
        let weight = 1.0 / (var + epsilon);
        let likelihood = (-0.5 * z * z).exp();  // 高斯似然
        weighted_sum += likelihood * weight;
        weight_sum += weight;
    }

    if weight_sum < epsilon { return 0.0; }
    (weighted_sum / weight_sum).clamp(0.0, 1.0)
}
```

#### 3. 状态更新流程
```rust
pub fn update(&mut self, current: &[f32]) -> Result<f32, CoherenceError> {
    // 1. 空输入检查
    if current.is_empty() {
        return Err(CoherenceError::EmptyInput);
    }

    // 2. 首次观测初始化
    if !self.initialized {
        self.initialize(current);
        return Ok(1.0);
    }

    // 3. 维度检查
    if current.len() != self.reference.len() {
        return Err(CoherenceError::LengthMismatch { ... });
    }

    // 4. 计算相干性分数
    let score = coherence_score(current, &self.reference, &self.variance);
    self.current_score = score;

    // 5. 条件更新参考模板
    if score >= self.accept_threshold {
        self.update_reference(current);
        self.stale_count = 0;
    } else {
        self.stale_count += 1;
    }

    // 6. 更新漂移轮廓
    self.drift_profile = classify_drift(score, self.stale_count);

    Ok(score)
}
```

#### 4. 参考模板 EMA 更新
```rust
fn update_reference(&mut self, observation: &[f32]) {
    let alpha = 1.0 - self.decay;  // 0.05 for decay=0.95
    for i in 0..self.reference.len() {
        let old_ref = self.reference[i];
        
        // EMA 更新参考值
        self.reference[i] = self.decay * old_ref + alpha * observation[i];

        // Welford 风格方差更新
        let diff = observation[i] - old_ref;
        self.variance[i] = self.decay * self.variance[i] + alpha * diff * diff;
        
        // 防止方差坍缩到零
        if self.variance[i] < 1e-6 {
            self.variance[i] = 1e-6;
        }
    }
}
```

#### 5. 漂移轮廓分类
```rust
fn classify_drift(score: f32, stale_count: u64) -> DriftProfile {
    if score >= 0.85 {
        DriftProfile::Stable
    } else if stale_count < 10 {
        // 短暂相干性丢失 → 可能是突变（门打开）
        DriftProfile::StepChange
    } else {
        // 持续低相干性 → 线性漂移
        DriftProfile::Linear
    }
}
```

#### 6. 诊断函数
```rust
/// 计算每子载波 z-score
pub fn per_subcarrier_zscores(
    current: &[f32],
    reference: &[f32],
    variance: &[f32],
) -> Vec<f32> {
    let n = current.len().min(reference.len()).min(variance.len());
    (0..n)
        .map(|i| {
            let var = variance[i].max(1e-6);
            (current[i] - reference[i]).abs() / var.sqrt()
        })
        .collect()
}

/// 识别异常子载波
pub fn outlier_subcarriers(
    current: &[f32],
    reference: &[f32],
    variance: &[f32],
    z_threshold: f32,
) -> Vec<usize> {
    let z_scores = per_subcarrier_zscores(current, reference, variance);
    z_scores
        .iter()
        .enumerate()
        .filter(|(_, &z)| z > z_threshold)
        .map(|(i, _)| i)
        .collect()
}
```

---

## 关键代码路径与文件引用

### 文件内关键函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `CoherenceState::new` | 78-89 | 创建相干性状态 |
| `CoherenceState::with_decay` | 92-103 | 自定义 EMA 衰减率创建 |
| `initialize` | 139-145 | 校准初始化 |
| `update` | 151-188 | 主更新流程 |
| `update_reference` | 191-205 | EMA 参考模板更新 |
| `coherence_score` | 224-252 | 计算相干性分数 |
| `classify_drift` | 255-265 | 漂移轮廓分类 |
| `per_subcarrier_zscores` | 270-282 | 诊断：z-score 计算 |
| `outlier_subcarriers` | 287-300 | 诊断：异常子载波识别 |

### 默认参数

```rust
// EMA 衰减率
decay: 0.95  // 对应时间常数 τ ≈ 20 帧 @ 20Hz = 1 秒

// 漂移分类阈值
STABLE_THRESHOLD: 0.85
STALE_STEP_CHANGE: 10 帧  // 0.5 秒 @ 20Hz

// 数值稳定性
epsilon: 1e-6  // 防止除零
MIN_VARIANCE: 1e-6  // 最小方差
```

### 在 RuvSensePipeline 中的集成
```rust
// mod.rs
pub struct RuvSensePipeline {
    coherence_state: CoherenceState,
    // ...
}

impl RuvSensePipeline {
    pub fn with_config(config: RuvSenseConfig) -> Self {
        let n_sub = 56;  // 标准子载波数
        Self {
            coherence_state: CoherenceState::new(n_sub, config.coherence_accept),
            // ...
        }
    }
}
```

---

## 依赖与外部交互

### 模块依赖图
```
coherence.rs
├── thiserror (错误处理)
└── mod.rs (被集成到 RuvSensePipeline)
    └── coherence_gate.rs (下游消费者)
```

### 与 coherence_gate.rs 的交互
```rust
// coherence_gate.rs 使用相干性分数做门控决策
pub fn evaluate(&mut self, coherence_score: f32, stale_count: u64) -> GateDecision {
    if stale_count >= self.max_stale_frames {
        GateDecision::Recalibrate { stale_frames: stale_count }
    } else if coherence_score >= self.accept_threshold {
        GateDecision::Accept { noise_multiplier: 1.0 }
    } else if coherence_score >= self.reject_threshold {
        GateDecision::PredictOnly
    } else {
        GateDecision::Reject
    }
}
```

### 与 ruvector-solver 的集成（文档引用）
```rust
//! # RuVector Integration
//! Uses `ruvector-solver` concepts for static/dynamic decomposition
//! of the CSI signal into environmental drift and body motion components.
```

### 测试覆盖

| 测试 | 行号 | 验证内容 |
|------|------|---------|
| `perfect_coherence` | 307-313 | 完全匹配时分数 ≈ 1.0 |
| `zero_coherence_large_deviation` | 316-322 | 大偏差时分数 ≈ 0 |
| `empty_input_gives_zero` | 325-327 | 空输入返回 0 |
| `state_initialize_and_score` | 330-336 | 初始化后分数为 1.0 |
| `state_update_accepted` | 339-345 | 小偏差被接受，stale=0 |
| `state_update_rejected` | 348-353 | 大偏差被拒绝，stale 增加 |
| `auto_initialize_on_first_update` | 356-361 | 首次 update 自动初始化 |
| `drift_classification_*` | 401-413 | 漂移轮廓分类 |
| `outlier_subcarriers_detected` | 427-436 | 异常子载波识别 |

---

## 风险、边界与改进建议

### 已知风险

1. **EMA 参数敏感性**
   - `decay = 0.95` 在快速变化环境中可能过慢
   - 在稳定环境中可能过快更新，丢失历史信息

2. **阈值硬编码**
   - `STABLE_THRESHOLD = 0.85` 可能不适用于所有场景
   - 不同房间/布局可能需要不同阈值

3. **方差初始化**
   - 初始方差为 1.0 可能不反映真实环境
   - 需要足够校准帧才能收敛

4. **漂移分类简化**
   - 仅基于 `stale_count < 10` 区分 StepChange/Linear
   - 无法检测周期性漂移或组合漂移模式

### 边界条件

| 边界 | 处理 |
|------|------|
| 空输入 | 返回 `CoherenceError::EmptyInput` |
| 维度不匹配 | 返回 `CoherenceError::LengthMismatch` |
| 首次观测 | 自动初始化，返回分数 1.0 |
| 方差坍缩 | 强制最小值 1e-6 |
| 权重和为零 | 返回分数 0.0 |

### 改进建议

1. **自适应 EMA 衰减**
   ```rust
   pub struct AdaptiveEMA {
       base_decay: f32,
       fast_decay: f32,    // 用于快速变化环境
       slow_decay: f32,    // 用于稳定环境
       
       pub fn adapt(&mut self, recent_variance: f32) {
           // 根据近期方差动态调整衰减率
       }
   }
   ```

2. **多尺度相干性**
   ```rust
   pub struct MultiscaleCoherence {
       short_term: CoherenceState,   // 高时间分辨率
       long_term: CoherenceState,    // 低时间分辨率
       
       pub fn combined_score(&self) -> f32 {
           // 结合多尺度信息
       }
   }
   ```

3. **机器学习增强**
   - 使用自编码器学习正常 CSI 流形
   - 基于重构误差计算相干性分数
   - 比高斯假设更鲁棒

4. **频域分析**
   ```rust
   pub fn coherence_score_frequency_domain(
       &self,
       current: &[Complex<f32>],
       reference: &[Complex<f32>],
   ) -> f32 {
       // 在频域计算相干性，更敏感于特定频率变化
   }
   ```

5. **与 SONA/AETHER 集成**
   - 当检测到 `Linear` 漂移时，触发 SONA 环境适应
   - 当检测到 `StepChange` 时，触发 AETHER 快速重校准

6. **不确定性量化**
   ```rust
   pub struct CoherenceResult {
       pub score: f32,
       pub uncertainty: f32,  // 基于方差估计的不确定性
       pub confidence_interval: (f32, f32),
   }
   ```

### 性能考虑
- 每帧计算复杂度：O(n_subcarriers)
- 内存占用：O(n_subcarriers) × 2（reference + variance）
- 标准子载波数 56，计算开销可忽略
