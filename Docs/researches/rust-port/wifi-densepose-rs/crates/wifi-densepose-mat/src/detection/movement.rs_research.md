# movement.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`movement.rs` 是 WiFi-DensePose MAT 系统中**运动检测与分类模块**的实现，位于 `wifi-densepose-mat` crate 的 `detection` 模块内。该模块负责从 WiFi CSI（Channel State Information）信号变化中检测人体运动，并进一步分类运动类型，是幸存者状态评估的重要维度。

### 1.2 核心职责
- **运动检测**：识别 CSI 信号中是否存在显著变化，判断是否有运动发生
- **运动分类**：将检测到的运动细分为粗大运动、精细运动、震颤、周期性运动等类型
- **运动特征提取**：计算运动强度、频率、自主性等特征
- **意识状态推断**：基于运动特征推断受困者是否有意识（自主运动 vs 非自主运动）

### 1.3 业务场景
在灾难救援场景中，运动检测用于：
1. **意识评估**：自主的粗大运动表明受困者可能有意识，能配合救援
2. **伤情推断**：震颤可能表明低温、休克或神经系统损伤
3. **生命确认**：即使呼吸和心跳信号微弱，运动检测可提供独立的生命确认
4. **分诊辅助**：结合运动类型和自主性，辅助 START 分诊协议决策

**技术特点**：
- 运动引起的信号变化通常比呼吸更明显，但模式更复杂
- 需要区分环境噪声、设备振动和真实人体运动
- 周期性运动可能与呼吸相关，需要与呼吸检测器协同

---

## 2. 功能点目的

### 2.1 运动分类器配置 (MovementClassifierConfig)
```rust
pub struct MovementClassifierConfig {
    pub movement_threshold: f64,       // 默认 0.1，运动检测阈值
    pub gross_movement_threshold: f64, // 默认 0.5，粗大运动阈值
    pub window_size: usize,            // 默认 100，方差计算窗口
    pub periodicity_threshold: f64,    // 默认 0.3，周期性检测阈值
}
```

**设计意图**：
- `movement_threshold`: 区分无运动和微弱运动的边界
- `gross_movement_threshold`: 区分精细运动和粗大运动的边界
- `window_size`: 平衡响应速度和检测稳定性
- `periodicity_threshold`: 区分随机运动和周期性运动（如呼吸相关运动）

### 2.2 运动类型枚举 (MovementType)
```rust
pub enum MovementType {
    None,      // 无运动
    Gross,     // 粗大运动（肢体、躯干）
    Fine,      // 精细运动（手指、头部）
    Tremor,    // 震颤（非自主）
    Periodic,  // 周期性运动（可能与呼吸相关）
}
```

**设计意图**：
- `Gross` + `is_voluntary=true`: 表明受困者有意识，能进行有目的的大幅度动作
- `Tremor`: 可能表明生理异常（低温、休克、神经系统问题）
- `Periodic`: 可能与呼吸相关，用于与呼吸检测器交叉验证
- `None`: 无运动可能是昏迷、被困无法移动或已遇难

### 2.3 运动特征档案 (MovementProfile)
```rust
pub struct MovementProfile {
    pub movement_type: MovementType,
    pub intensity: f32,      // 0.0-1.0，运动强度
    pub frequency: f32,      // 运动频率（次/秒）
    pub is_voluntary: bool,  // 是否自主运动
}
```

**设计意图**：
- `intensity`: 量化运动幅度，用于分诊决策（高强度可能表明活跃状态）
- `frequency`: 区分快速震颤和缓慢运动
- `is_voluntary`: 关键的分诊指标，自主运动表明意识清醒

---

## 3. 具体技术实现

### 3.1 信号处理流程

```
CSI Signal
    │
    ▼
[方差计算] ──► 衡量信号波动程度
    │
    ▼
[最大变化计算] ──► 检测突变事件
    │
    ▼
[周期性分析] ──► 自相关函数检测周期性
    │
    ▼
[运动类型决策] ──► 基于阈值和特征组合判断
    │
    ▼
[特征计算] ──► 强度、频率、自主性
```

### 3.2 方差计算

```rust
fn calculate_variance(&self, signal: &[f64]) -> f64 {
    let mean = signal.iter().sum::<f64>() / signal.len() as f64;
    signal.iter()
        .map(|x| (x - mean).powi(2))
        .sum::<f64>() / signal.len() as f64
}
```

**用途**：
- 方差衡量信号的整体波动程度
- 高方差表明信号变化剧烈，可能存在运动
- 低方差表明信号平稳，可能无运动或仅有微弱运动

### 3.3 最大变化计算

```rust
fn calculate_max_change(&self, signal: &[f64]) -> f64 {
    signal.windows(2)
        .map(|w| (w[1] - w[0]).abs())
        .fold(0.0, f64::max)
}
```

**用途**：
- 检测信号中的突变事件
- 粗大运动通常表现为大的瞬时变化
- 与方差结合使用，区分持续波动和瞬时冲击

### 3.4 周期性分析（自相关）

```rust
fn calculate_periodicity(&self, signal: &[f64], _sample_rate: f64) -> f64 {
    let n = signal.len();
    let mean = signal.iter().sum::<f64>() / n as f64;
    let centered: Vec<f64> = signal.iter().map(|x| x - mean).collect();
    let variance: f64 = centered.iter().map(|x| x * x).sum();

    if variance == 0.0 { return 0.0; }

    // 计算自相关，寻找最大相关性（排除 lag=0）
    let max_lag = n / 2;
    let mut max_corr = 0.0;

    for lag in 1..max_lag {
        let corr: f64 = centered.iter()
            .take(n - lag)
            .zip(centered.iter().skip(lag))
            .map(|(a, b)| a * b)
            .sum();
        let normalized_corr = corr / variance;
        if normalized_corr > max_corr {
            max_corr = normalized_corr;
        }
    }

    max_corr.max(0.0)
}
```

**原理**：
- 自相关函数衡量信号与自身的相似性（时移后）
- 周期性信号在特定时移（周期）处会出现相关峰值
- 最大自相关值（排除 lag=0）反映信号的周期性程度

**应用**：
- `periodicity > 0.3`: 认为信号具有周期性
- 周期性 + 低方差: 可能是呼吸相关运动
- 周期性 + 高方差: 可能是震颤

### 3.5 运动类型决策逻辑

```rust
fn determine_movement_type(
    &self,
    variance: f64,
    max_change: f64,
    periodicity: f64,
) -> (MovementType, bool) {
    // 1. 无显著运动
    if variance < self.config.movement_threshold * 0.5
        && max_change < self.config.movement_threshold
    {
        return (MovementType::None, false);
    }

    // 2. 粗大运动检查
    if max_change > self.config.gross_movement_threshold
        && variance > self.config.movement_threshold
    {
        // 低周期性表明有目的的运动（非周期性）
        let is_voluntary = periodicity < self.config.periodicity_threshold;
        return (MovementType::Gross, is_voluntary);
    }

    // 3. 周期性运动检查
    if periodicity > self.config.periodicity_threshold {
        if variance < self.config.movement_threshold * 2.0 {
            return (MovementType::Periodic, false); // 呼吸相关
        }
        return (MovementType::Tremor, false); // 震颤
    }

    // 4. 精细运动
    if variance > self.config.movement_threshold * 0.5 {
        let is_voluntary = periodicity < 0.2;
        return (MovementType::Fine, is_voluntary);
    }

    (MovementType::None, false)
}
```

**决策树**：
```
方差 < 阈值×0.5 且 最大变化 < 阈值?
├── 是 → None
└── 否 → 最大变化 > 粗大阈值 且 方差 > 阈值?
    ├── 是 → Gross (is_voluntary = 周期性 < 阈值)
    └── 否 → 周期性 > 阈值?
        ├── 是 → 方差 < 阈值×2?
        │   ├── 是 → Periodic
        │   └── 否 → Tremor
        └── 否 → 方差 > 阈值×0.5?
            ├── 是 → Fine (is_voluntary = 周期性 < 0.2)
            └── 否 → None
```

### 3.6 运动强度计算

```rust
fn calculate_intensity(&self, variance: f64, max_change: f64) -> f32 {
    // 方差评分（归一化到粗大阈值的2倍）
    let variance_score = (variance / (self.config.gross_movement_threshold * 2.0)).min(1.0);
    
    // 最大变化评分（归一化到粗大阈值）
    let change_score = (max_change / self.config.gross_movement_threshold).min(1.0);
    
    // 加权组合（方差权重60%，最大变化40%）
    ((variance_score * 0.6 + change_score * 0.4) as f32).min(1.0)
}
```

**权重设计**：
- 方差权重更高（60%）：反映整体活动水平
- 最大变化权重较低（40%）：避免瞬时尖峰过度影响

### 3.7 运动频率计算（过零率）

```rust
fn calculate_movement_frequency(&self, signal: &[f64], sample_rate: f64) -> f32 {
    // 去均值
    let mean = signal.iter().sum::<f64>() / signal.len() as f64;
    let centered: Vec<f64> = signal.iter().map(|x| x - mean).collect();

    // 计算过零次数
    let zero_crossings: usize = centered.windows(2)
        .filter(|w| (w[0] >= 0.0) != (w[1] >= 0.0))
        .count();

    // 每次过零是半周期
    let duration = signal.len() as f64 / sample_rate;
    let frequency = zero_crossings as f64 / (2.0 * duration);

    frequency as f32
}
```

**原理**：
- 过零率（Zero Crossing Rate）是信号处理中常用的频率估计方法
- 每两次过零构成一个完整周期
- 适用于近似正弦的信号，对震颤和运动频率估计有效

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
DetectionPipeline::detect_from_buffer() [pipeline.rs:289]
    ├── breathing_detector.detect()
    ├── heartbeat_detector.detect()
    └── movement_classifier.classify() [本文件:46] ← 入口
        ├── calculate_variance() [本文件:78]
        ├── calculate_max_change() [本文件:92]
        ├── calculate_periodicity() [本文件:103]
        ├── determine_movement_type() [本文件:139]
        ├── calculate_intensity() [本文件:182]
        └── calculate_movement_frequency() [本文件:191]
```

### 4.2 模块依赖

```rust
// 本文件导入
crate::domain::{
    MovementProfile,  // domain/vital_signs.rs:240
    MovementType,     // domain/vital_signs.rs:283
}
```

### 4.3 测试覆盖

```rust
#[cfg(test)]
mod tests {
    // 测试无运动场景
    fn test_no_movement()
    
    // 测试粗大运动检测
    fn test_gross_movement()
    
    // 测试周期性运动检测
    fn test_periodic_movement()
    
    // 测试强度计算（低强度 vs 高强度）
    fn test_intensity_calculation()
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|---------|------|------|
| domain::vital_signs | domain/vital_signs.rs | MovementProfile, MovementType |

### 5.2 外部 crate 依赖

本模块无外部 crate 依赖，仅使用 Rust 标准库。

### 5.3 调用方

| 调用方 | 路径 | 调用方式 |
|-------|------|---------|
| DetectionPipeline | pipeline.rs:313 | movement_classifier.classify(&amplitudes, sample_rate) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：环境振动干扰
**问题**：救援现场的机械振动、风声、余震等可能被误判为人体运动。

**当前缓解**：
- 周期性检查可过滤部分环境噪声（通常非周期性）
- 强度阈值过滤微弱振动

**建议改进**：
```rust
// 添加环境基线学习
pub struct MovementClassifier {
    config: MovementClassifierConfig,
    ambient_baseline: Option<BaselineStats>, // 环境基线统计
}

impl MovementClassifier {
    pub fn calibrate(&mut self, ambient_signal: &[f64]) {
        // 学习环境噪声的方差和周期性特征
        self.ambient_baseline = Some(BaselineStats {
            variance: self.calculate_variance(ambient_signal),
            periodicity: self.calculate_periodicity(ambient_signal, 100.0),
        });
    }
    
    fn is_above_ambient(&self, variance: f64) -> bool {
        match self.ambient_baseline {
            Some(baseline) => variance > baseline.variance * 2.0,
            None => variance > self.config.movement_threshold,
        }
    }
}
```

#### 风险 2：周期性运动与呼吸的区分
**问题**：周期性运动分类可能与呼吸检测器的结果冲突或重复计算。

**当前缓解**：
- 周期性运动标记为 `is_voluntary=false`
- 集成分类器中呼吸信号权重更高

**建议改进**：
```rust
// 与呼吸检测器协同，避免重复计算
fn classify_with_breathing_context(
    &self,
    csi_signal: &[f64],
    sample_rate: f64,
    breathing_rate: Option<f64>, // 来自呼吸检测器
) -> MovementProfile {
    let mut profile = self.classify(csi_signal, sample_rate);
    
    // 如果检测到周期性运动且频率接近呼吸频率，标记为呼吸相关
    if let Some(br) = breathing_rate {
        if profile.movement_type == MovementType::Periodic {
            let expected_freq = br / 60.0;
            let actual_freq = profile.frequency;
            if (actual_freq - expected_freq as f32).abs() < 0.1 {
                profile.is_breathing_related = true;
            }
        }
    }
    profile
}
```

#### 风险 3：自主性判断的可靠性
**问题**：基于周期性的自主性判断（`is_voluntary`）可能不准确，某些自主运动也可能呈现周期性。

**当前实现**：
```rust
let is_voluntary = periodicity < self.config.periodicity_threshold;
```

**分析**：
- 该假设基于"有目的的运动通常非周期性"
- 但某些自主运动（如点头、摇晃）可能呈现周期性
- 可能导致误判有意识幸存者为无意识

**建议改进**：
```rust
// 结合多种特征判断自主性
fn assess_voluntariness(
    &self,
    periodicity: f64,
    intensity: f32,
    frequency: f32,
) -> bool {
    // 高周期性 → 可能非自主
    if periodicity > self.config.periodicity_threshold {
        return false;
    }
    
    // 极高频率（>5Hz）→ 可能震颤，非自主
    if frequency > 5.0 {
        return false;
    }
    
    // 低强度 + 低频率 → 可能非自主的微弱运动
    if intensity < 0.3 && frequency < 0.5 {
        return false;
    }
    
    true
}
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 信号长度 < window_size | 返回默认 MovementProfile (None) | 合理，但可能错过短促运动 |
| 方差恰好等于阈值 | 取决于具体比较运算符 | 边界值可能不稳定 |
| 周期性恰好等于 0.3 | 落入非周期性分支 | 边界值敏感 |
| 全零信号 | variance=0, max_change=0 → None | 正确 |
| 常数非零信号 | variance=0, max_change=0 → None | 正确，无变化 |

### 6.3 改进建议

#### 建议 1：添加运动轨迹跟踪
当前仅基于单窗口分类，建议添加时间维度：
```rust
pub struct MovementTracker {
    recent_classifications: VecDeque<MovementType>,
    recent_intensities: VecDeque<f32>,
}

impl MovementTracker {
    pub fn trend(&self) -> MovementTrend {
        // 分析运动趋势：增强/减弱/稳定
        // 检测运动开始和结束
    }
}
```

#### 建议 2：多轴运动分析
当前仅处理一维信号，建议支持多天线/多子载波：
```rust
pub struct MultiChannelMovementClassifier {
    classifiers: Vec<MovementClassifier>,
}

impl MultiChannelMovementClassifier {
    pub fn classify_multi_channel(&self, channels: &[Vec<f64>]) -> MovementProfile {
        // 融合多通道信息，提高检测可靠性
        // 空间分析：判断运动方向和位置
    }
}
```

#### 建议 3：机器学习增强分类
对于复杂场景，可添加 ML 分类器：
```rust
pub struct MlEnhancedMovementClassifier {
    traditional: MovementClassifier,
    ml_model: Option<MovementModel>,
}

impl MlEnhancedMovementClassifier {
    pub fn classify(&self, csi_signal: &[f64]) -> MovementProfile {
        let traditional = self.traditional.classify(csi_signal);
        
        if let Some(ref model) = self.ml_model {
            let ml_result = model.predict(csi_signal);
            // 融合传统和 ML 结果
            self.fuse_results(traditional, ml_result)
        } else {
            traditional
        }
    }
}
```

#### 建议 4：实时性能优化
当前实现每次分类都重新计算所有统计量，建议添加滑动窗口：
```rust
pub struct StreamingMovementClassifier {
    config: MovementClassifierConfig,
    window: VecDeque<f64>, // 滑动窗口
    running_stats: RunningStats, // 增量统计
}

impl StreamingMovementClassifier {
    pub fn push_sample(&mut self, sample: f64) -> Option<MovementProfile> {
        self.window.push_back(sample);
        self.running_stats.update(sample);
        
        if self.window.len() >= self.config.window_size {
            Some(self.classify_from_stats())
        } else {
            None
        }
    }
}
```

### 6.4 测试缺口

当前测试覆盖：
- ✅ 无运动场景
- ✅ 粗大运动检测
- ✅ 周期性运动检测
- ✅ 强度计算

缺失测试：
1. 震颤检测测试（高周期性 + 高方差）
2. 精细运动检测测试
3. 边界条件测试（恰好等于阈值）
4. 噪声鲁棒性测试
5. 多类型连续变化测试
6. 自主性判断准确性测试
7. 性能基准测试（实时性）

---

## 7. 总结

`movement.rs` 实现了基于 CSI 信号变化的运动检测与分类功能，是系统中相对轻量但重要的模块。其核心算法基于经典的信号处理技术（方差、自相关、过零率），实现简洁高效。

该模块的主要价值在于：
1. 提供独立于呼吸/心跳的生命确认手段
2. 通过 `is_voluntary` 字段支持意识状态评估
3. 运动类型分类为分诊决策提供额外维度

主要改进方向包括环境基线学习、与呼吸检测器的协同、以及多通道融合，以提升复杂救援现场的检测可靠性。
