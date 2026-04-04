# coherence_gate.rs 深度研究文档

## 场景与职责

`coherence_gate.rs` 实现 RuView 系统的**相干性门控策略**（ADR-029 Section 2.6）。该模块基于 `coherence.rs` 计算的相干性分数，做出门控决策，控制下游 Kalman 滤波器的更新行为。

### 核心应用场景
1. **测量质量门控**：根据相干性决定是否接受 CSI 测量
2. **噪声自适应**：低相干性时增加测量噪声估计，避免滤波器发散
3. **环境变化响应**：长时间低相干性触发重校准流程
4. **系统鲁棒性**：在恶劣信号条件下保持跟踪稳定性

### 在 RuvSense 管道中的位置
```
coherence.rs → coherence_gate.rs → pose_tracker.rs (Kalman filter)
                ↓
         SONA/AETHER (重校准)
```

### 门控决策类型

| 决策 | 条件 | Kalman 行为 | 噪声处理 |
|------|------|------------|---------|
| `Accept` | coherence > 0.85 | 完整测量更新 | 名义噪声 (1x) |
| `PredictOnly` | 0.5 < coherence ≤ 0.85 | 仅预测步 | 噪声膨胀 3x（如使用） |
| `Reject` | coherence ≤ 0.5 | 丢弃测量 | - |
| `Recalibrate` | stale > 200 帧 (10s) | 冻结输出 | 触发重校准 |

---

## 功能点目的

### 1. 阈值门控 (Threshold Gating)
**目的**：基于相干性分数的离散决策

**阈值层次**：
```
1.0 ┤ Accept
    │
0.85├─ 阈值 ─ Accept/PredictOnly 边界
    │
    │ PredictOnly
    │
0.5 ├─ 阈值 ─ PredictOnly/Reject 边界
    │
0.0 ┤ Reject
```

### 2. 自适应噪声膨胀 (Adaptive Noise Inflation)
**目的**：在 `PredictOnly` 区域平滑过渡噪声估计

**线性插值公式**：
```
noise = 1.0 + t × (max_inflation - 1.0)
其中 t = (accept - coherence) / (accept - reject)
```

### 3. 重校准触发 (Recalibration Trigger)
**目的**：长时间低相干性时触发环境重校准

**触发条件**：
- `stale_count >= max_stale_frames` (默认 200 帧 = 10s @ 20Hz)
- 优先于所有其他决策

**响应动作**：
- 冻结输出在最后一个已知良好姿态
- 启动 SONA/AETHER TTT 适应周期

### 4. 连续低相干性计数
**目的**：跟踪信号质量趋势

- 每次 `PredictOnly` 或 `Reject` 增加计数
- `Accept` 时重置计数
- 用于趋势分析和调试

---

## 具体技术实现

### 关键数据结构

```rust
/// 门控决策枚举
#[derive(Debug, Clone, PartialEq)]
pub enum GateDecision {
    /// 高相干性：完整 Kalman 测量更新
    Accept {
        noise_multiplier: f32,  // 1.0 = 名义噪声
    },
    
    /// 中等相干性：仅 Kalman 预测步
    PredictOnly,
    
    /// 低相干性：完全丢弃测量
    Reject,
    
    /// 持续低相干性：触发环境重校准
    Recalibrate {
        stale_frames: u64,
    },
}

impl GateDecision {
    /// 是否允许测量更新
    pub fn allows_update(&self) -> bool {
        matches!(self, GateDecision::Accept { .. })
    }
    
    /// 是否为拒绝或重校准
    pub fn is_rejected(&self) -> bool {
        matches!(self, GateDecision::Reject | GateDecision::Recalibrate { .. })
    }
    
    /// 获取噪声乘数（仅 Accept 有效）
    pub fn noise_multiplier(&self) -> Option<f32> {
        match self {
            GateDecision::Accept { noise_multiplier } => Some(*noise_multiplier),
            _ => None,
        }
    }
}

/// 门控策略配置
#[derive(Debug, Clone)]
pub struct GatePolicyConfig {
    pub accept_threshold: f32,      // 接受阈值（默认 0.85）
    pub reject_threshold: f32,      // 拒绝阈值（默认 0.5）
    pub max_stale_frames: u64,      // 最大 stale 帧数（默认 200）
    pub predict_only_noise: f32,    // PredictOnly 噪声膨胀因子（默认 3.0）
    pub adaptive: bool,             // 是否使用自适应阈值（默认 false）
}

/// 门控策略状态机
#[derive(Debug, Clone)]
pub struct GatePolicy {
    accept_threshold: f32,
    reject_threshold: f32,
    max_stale_frames: u64,
    predict_only_noise: f32,
    consecutive_low: u64,           // 连续低相干性计数
    last_decision: Option<GateDecision>,
}
```

### 核心算法流程

#### 1. 门控策略初始化
```rust
impl GatePolicy {
    pub fn new(accept: f32, reject: f32, max_stale: u64) -> Self {
        Self {
            accept_threshold: accept,
            reject_threshold: reject,
            max_stale_frames: max_stale,
            predict_only_noise: 3.0,
            consecutive_low: 0,
            last_decision: None,
        }
    }
    
    pub fn from_config(config: &GatePolicyConfig) -> Self {
        Self {
            accept_threshold: config.accept_threshold,
            reject_threshold: config.reject_threshold,
            max_stale_frames: config.max_stale_frames,
            predict_only_noise: config.predict_only_noise,
            consecutive_low: 0,
            last_decision: None,
        }
    }
}
```

#### 2. 门控评估流程
```rust
pub fn evaluate(&mut self, coherence_score: f32, stale_count: u64) -> GateDecision {
    // 优先级 1：重校准触发（最高优先级）
    let decision = if stale_count >= self.max_stale_frames {
        GateDecision::Recalibrate {
            stale_frames: stale_count,
        }
    } 
    // 优先级 2：接受区域
    else if coherence_score >= self.accept_threshold {
        self.consecutive_low = 0;  // 重置计数
        GateDecision::Accept {
            noise_multiplier: 1.0,
        }
    } 
    // 优先级 3：PredictOnly 区域
    else if coherence_score >= self.reject_threshold {
        self.consecutive_low += 1;
        GateDecision::PredictOnly
    } 
    // 优先级 4：拒绝区域
    else {
        self.consecutive_low += 1;
        GateDecision::Reject
    };

    self.last_decision = Some(decision.clone());
    decision
}
```

#### 3. 自适应噪声计算
```rust
pub fn adaptive_noise_multiplier(
    coherence: f32,
    accept: f32,
    reject: f32,
    max_inflation: f32,
) -> f32 {
    // 接受区域：名义噪声
    if coherence >= accept {
        return 1.0;
    }
    // 拒绝区域：最大膨胀
    if coherence <= reject {
        return max_inflation;
    }
    // PredictOnly 区域：线性插值
    let range = accept - reject;
    if range < 1e-6 {
        return max_inflation;
    }
    let t = (accept - coherence) / range;  // 0.0 在 accept，1.0 在 reject
    1.0 + t * (max_inflation - 1.0)
}
```

#### 4. 状态重置
```rust
pub fn reset(&mut self) {
    self.consecutive_low = 0;
    self.last_decision = None;
}
```

---

## 关键代码路径与文件引用

### 文件内关键函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `GateDecision::allows_update` | 44-46 | 判断是否允许测量更新 |
| `GateDecision::is_rejected` | 49-51 | 判断是否为拒绝状态 |
| `GateDecision::noise_multiplier` | 54-59 | 获取噪声乘数 |
| `GatePolicy::new` | 108-117 | 基础构造函数 |
| `GatePolicy::from_config` | 120-129 | 从配置构造 |
| `GatePolicy::evaluate` | 132-152 | 主评估逻辑 |
| `GatePolicy::reset` | 175-178 | 重置状态 |
| `adaptive_noise_multiplier` | 191-209 | 自适应噪声计算 |

### 默认配置值

```rust
impl Default for GatePolicyConfig {
    fn default() -> Self {
        Self {
            accept_threshold: 0.85,
            reject_threshold: 0.5,
            max_stale_frames: 200,    // 10s @ 20Hz
            predict_only_noise: 3.0,
            adaptive: false,
        }
    }
}
```

### 在 RuvSensePipeline 中的集成
```rust
// mod.rs
pub struct RuvSensePipeline {
    gate_policy: GatePolicy,
    coherence_state: CoherenceState,
    // ...
}

impl RuvSensePipeline {
    pub fn with_config(config: RuvSenseConfig) -> Self {
        Self {
            gate_policy: GatePolicy::new(
                config.coherence_accept,
                config.coherence_drift,
                config.max_stale_frames,
            ),
            coherence_state: CoherenceState::new(n_sub, config.coherence_accept),
            // ...
        }
    }
}

// 使用示例（概念性）
fn process_frame(&mut self, csi_frame: CsiFrame) {
    // 1. 计算相干性
    let coherence = self.coherence_state.update(&csi_frame.amplitudes).unwrap();
    let stale = self.coherence_state.stale_count();
    
    // 2. 门控决策
    let decision = self.gate_policy.evaluate(coherence, stale);
    
    // 3. 根据决策处理
    match decision {
        GateDecision::Accept { noise_multiplier } => {
            // 完整 Kalman 更新
            self.kalman.update(measurement, noise * noise_multiplier);
        }
        GateDecision::PredictOnly => {
            // 仅预测步
            self.kalman.predict();
        }
        GateDecision::Reject => {
            // 丢弃测量
        }
        GateDecision::Recalibrate { .. } => {
            // 触发重校准
            self.trigger_recalibration();
        }
    }
}
```

---

## 依赖与外部交互

### 模块依赖图
```
coherence_gate.rs
├── coherence.rs (上游)
│   └── CoherenceState::score()
│   └── CoherenceState::stale_count()
├── pose_tracker.rs (下游)
│   └── Kalman filter update
├── thiserror (错误处理)
└── mod.rs (集成到 RuvSensePipeline)
```

### 与 coherence.rs 的协作
```rust
// 典型使用模式
let coherence_score = coherence_state.score();
let stale_count = coherence_state.stale_count();
let decision = gate_policy.evaluate(coherence_score, stale_count);
```

### 与 pose_tracker.rs 的交互（概念性）
```rust
// pose_tracker.rs 中的 Kalman 更新逻辑
match gate_decision {
    GateDecision::Accept { noise_multiplier } => {
        let R = self.measurement_noise * noise_multiplier;
        self.kalman.update(z, R);
    }
    GateDecision::PredictOnly => {
        self.kalman.predict();
        // 不更新状态估计，但协方差继续增长
    }
    // ...
}
```

### 重校准流程触发
```rust
// 当 Recalibrate 决策时
GateDecision::Recalibrate { stale_frames } => {
    // 1. 冻结输出
    self.freeze_output();
    
    // 2. 启动 SONA/AETHER TTT 适应
    self.sona_adapter.start_ttt_cycle();
    
    // 3. 重置门控状态
    self.gate_policy.reset();
    
    // 4. 等待重校准完成
    while !self.sona_adapter.is_ready() {
        thread::sleep(Duration::from_millis(100));
    }
}
```

### 测试覆盖

| 测试 | 行号 | 验证内容 |
|------|------|---------|
| `accept_high_coherence` | 216-222 | 高相干性触发 Accept |
| `predict_only_moderate_coherence` | 225-231 | 中等相干性触发 PredictOnly |
| `reject_low_coherence` | 234-240 | 低相干性触发 Reject |
| `recalibrate_after_stale_timeout` | 243-248 | 超时触发 Recalibrate |
| `recalibrate_overrides_accept` | 251-256 | Recalibrate 优先级最高 |
| `consecutive_low_counter` | 259-267 | 连续低相干性计数 |
| `adaptive_noise_*` | 300-318 | 自适应噪声计算 |

---

## 风险、边界与改进建议

### 已知风险

1. **阈值硬编码**
   - `accept = 0.85`, `reject = 0.5` 可能不适用于所有环境
   - 不同房间布局、硬件配置可能需要不同阈值

2. **固定时间阈值**
   - `max_stale_frames = 200`（10秒）可能过长或过短
   - 快速变化环境需要更快响应
   - 稳定环境可能容忍更长超时

3. **噪声膨胀线性假设**
   - 线性插值 `adaptive_noise_multiplier` 可能不符合实际
   - 可能需要指数或 S 曲线映射

4. **缺乏历史趋势利用**
   - 仅基于当前帧决策，未利用历史趋势
   - 可能错过渐进式信号退化

### 边界条件

| 边界 | 处理 |
|------|------|
| stale_count >= max_stale_frames | 强制 Recalibrate，无视相干性 |
| coherence == accept_threshold | Accept（边界包含） |
| coherence == reject_threshold | PredictOnly（边界包含） |
| accept == reject | coherence >= accept 返回 1.0，否则返回 max_inflation |
| range < 1e-6 | 返回 max_inflation |

### 改进建议

1. **自适应阈值**
   ```rust
   pub struct AdaptiveThresholds {
       base_accept: f32,
       base_reject: f32,
       
       pub fn adapt(&mut self, recent_scores: &[f32]) {
           // 根据近期分数分布动态调整阈值
           // 例如：accept = mean + 0.5 * std
       }
   }
   ```

2. **趋势感知门控**
   ```rust
   pub struct TrendAwareGate {
       score_history: VecDeque<f32>,
       
       pub fn evaluate_with_trend(&self, score: f32) -> GateDecision {
           let trend = self.compute_trend();
           if trend.is_degrading() && score > self.accept_threshold {
               // 即使当前可接受，但趋势恶化，采取保守策略
               GateDecision::PredictOnly
           } else {
               self.evaluate(score)
           }
       }
   }
   ```

3. **多级噪声模型**
   ```rust
   pub enum NoiseModel {
       Constant(f32),           // 固定噪声
       Linear { slope: f32 },   // 线性增长
       Exponential { base: f32 }, // 指数增长
       Adaptive { window: usize }, // 基于历史自适应
   }
   ```

4. **智能重校准**
   ```rust
   pub struct SmartRecalibration {
       pub fn should_recalibrate(&self, history: &[GateDecision]) -> bool {
           // 不仅看 stale_count，还看决策模式
           // 例如：频繁 Accept→Reject 切换可能表示间歇性问题
       }
   }
   ```

5. **与 pose_tracker 深度集成**
   ```rust
   // 根据跟踪质量反馈调整门控
   pub fn adjust_based_on_tracking_quality(&mut self, quality: f32) {
       if quality < 0.5 {
           // 跟踪质量差，提高接受阈值
           self.accept_threshold *= 0.9;
       }
   }
   ```

6. **配置热更新**
   ```rust
   impl GatePolicy {
       pub fn update_thresholds(&mut self, accept: f32, reject: f32) {
           // 运行时更新阈值，无需重启
           self.accept_threshold = accept;
           self.reject_threshold = reject;
       }
   }
   ```

### 性能考虑
- 每次评估复杂度：O(1)
- 内存占用：O(1)（仅几个标量状态）
- 无堆分配，适合实时系统
