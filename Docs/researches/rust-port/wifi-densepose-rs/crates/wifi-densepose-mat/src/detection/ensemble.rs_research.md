# ensemble.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`ensemble.rs` 是 WiFi-DensePose MAT (Mass Casualty Assessment Tool) 系统中检测模块的核心组件，位于 `wifi-densepose-mat` crate 的 `detection` 模块内。该文件实现了**集成分类器 (Ensemble Classifier)**，负责将多个独立检测器（呼吸、心跳、运动）的输出融合为统一的幸存者检测置信度和分诊建议。

### 1.2 核心职责
- **多信号融合**：整合呼吸检测、心跳检测和运动分类三个信号源的输出
- **加权投票**：基于可配置的权重对三个信号进行加权平均计算综合置信度
- **分诊决策**：实现 START 分诊协议逻辑，将生理信号转换为医疗分诊等级
- **关键模式识别**：优先识别危险生理模式（濒死呼吸、呼吸暂停、极端心率）

### 1.3 业务场景
在灾难救援场景中，系统需要：
1. 从 WiFi CSI 信号中检测被困人员的生命体征
2. 综合多个信号源降低误报率
3. 根据生命体征严重程度自动分级，指导救援优先级
4. 在信号质量不佳时做出保守决策（宁可误报也不漏报）

---

## 2. 功能点目的

### 2.1 集成配置 (EnsembleConfig)
```rust
pub struct EnsembleConfig {
    pub breathing_weight: f64,        // 默认 0.50
    pub heartbeat_weight: f64,        // 默认 0.30
    pub movement_weight: f64,         // 默认 0.20
    pub min_ensemble_confidence: f64, // 默认 0.3
}
```

**设计意图**：
- 呼吸信号权重最高 (0.50)，因为呼吸是生命体征中最强、最稳定的指标
- 心跳信号次之 (0.30)，检测难度较高但确认价值大
- 运动信号权重最低 (0.20)，用于区分有意识/无意识幸存者
- 最小置信度阈值过滤低质量检测结果

### 2.2 集成结果 (EnsembleResult)
```rust
pub struct EnsembleResult {
    pub confidence: f64,              // 综合置信度 0.0-1.0
    pub recommended_triage: TriageStatus, // 推荐分诊等级
    pub breathing_detected: bool,
    pub heartbeat_detected: bool,
    pub movement_detected: bool,
    pub signal_confidences: SignalConfidences, // 各信号独立置信度
}
```

**设计意图**：
- 提供透明的决策依据（各信号贡献可见）
- 支持下游系统基于分诊等级进行优先级排序
- 记录检测历史用于审计和模型改进

### 2.3 分诊决策逻辑

| 条件组合 | 分诊结果 | 说明 |
|---------|---------|------|
| 濒死呼吸/呼吸暂停 | Immediate (红色) | 生命垂危，需立即干预 |
| 呼吸频率 < 10 或 > 30 BPM | Immediate (红色) | 异常呼吸模式 |
| 无呼吸 + 无运动 | Deceased (黑色) | 无生命体征 |
| 无呼吸 + 有运动 | Immediate (红色) | 可能气道阻塞 |
| 正常呼吸 (12-24 BPM) + 主动运动 | Minor (绿色) | 轻伤，可行走 |
| 正常呼吸 + 无运动 | Delayed (黄色) | 需救治但稳定 |
| 异常呼吸率 + 有运动 | Delayed (黄色) | 有自主活动能力 |
| 异常呼吸率 + 无运动 | Immediate (红色) | 严重但无反应 |

**关键设计原则**：
- **假阴性成本远高于假阳性**：在灾难救援中，错过一个需要救援的幸存者比误报更严重
- 危险模式（濒死呼吸、呼吸暂停、极端频率）无视置信度阈值，直接触发最高优先级

---

## 3. 具体技术实现

### 3.1 加权置信度计算

```rust
pub fn classify(&self, reading: &VitalSignsReading) -> EnsembleResult {
    // 提取各信号置信度
    let breathing_conf = reading.breathing.as_ref().map(|b| b.confidence()).unwrap_or(0.0);
    let heartbeat_conf = reading.heartbeat.as_ref().map(|h| h.confidence()).unwrap_or(0.0);
    let movement_conf = if reading.movement.movement_type != MovementType::None {
        reading.movement.confidence()
    } else { 0.0 };

    // 加权平均（归一化）
    let total_weight = self.config.breathing_weight 
                     + self.config.heartbeat_weight 
                     + self.config.movement_weight;
    
    let ensemble_confidence = if total_weight > 0.0 {
        (breathing_conf * self.config.breathing_weight
            + heartbeat_conf * self.config.heartbeat_weight
            + movement_conf * self.config.movement_weight)
            / total_weight
    } else { 0.0 };
    
    // ... 分诊决策
}
```

**算法要点**：
- 使用 `unwrap_or(0.0)` 处理缺失信号（信号未检测到时不影响其他信号）
- 权重归一化确保总和为 1，避免配置错误导致异常
- 运动信号仅在检测到非 None 类型时才计入

### 3.2 分诊决策实现

```rust
fn determine_triage(&self, reading: &VitalSignsReading, confidence: f64) -> TriageStatus {
    // 第一层：危险模式检查（无视置信度）
    if let Some(ref breathing) = reading.breathing {
        match breathing.pattern_type {
            BreathingType::Agonal | BreathingType::Apnea => {
                return TriageStatus::Immediate;
            }
            _ => {}
        }
        let rate = breathing.rate_bpm;
        if rate < 10.0 || rate > 30.0 {
            return TriageStatus::Immediate;
        }
    }

    // 第二层：置信度阈值检查
    if confidence < self.config.min_ensemble_confidence {
        return TriageStatus::Unknown;
    }

    // 第三层：基于信号组合的分诊
    let has_breathing = reading.breathing.is_some();
    let has_movement = reading.movement.movement_type != MovementType::None;

    if !has_breathing && !has_movement {
        return TriageStatus::Deceased;
    }
    if !has_breathing && has_movement {
        return TriageStatus::Immediate;
    }

    // 有呼吸时的进一步细分...
}
```

**决策层级**：
1. **危险模式层**：濒死呼吸、呼吸暂停、极端频率 → 立即红色
2. **置信度层**：低于阈值 → 未知（数据不足）
3. **信号组合层**：基于呼吸+运动的存在性判断
4. **呼吸质量层**：基于呼吸频率和运动的细分

### 3.3 数据结构依赖

```
VitalSignsReading
├── breathing: Option<BreathingPattern>
│   ├── rate_bpm: f32
│   ├── pattern_type: BreathingType (Normal/Shallow/Labored/Irregular/Agonal/Apnea)
│   ├── amplitude: f32
│   └── regularity: f32
│   └── confidence() -> f64 = amplitude * regularity
├── heartbeat: Option<HeartbeatSignature>
│   ├── rate_bpm: f32
│   ├── variability: f32
│   ├── strength: SignalStrength (Strong/Moderate/Weak/VeryWeak)
│   └── confidence() -> f64 (基于 strength 映射: 0.9/0.7/0.4/0.2)
└── movement: MovementProfile
    ├── movement_type: MovementType (None/Gross/Fine/Tremor/Periodic)
    ├── intensity: f32
    ├── is_voluntary: bool
    └── confidence() -> f64 (基于类型映射: None=0, Gross=0.9, Fine=0.7, Tremor=0.6, Periodic=0.5)
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
DisasterResponse::scan_cycle() [lib.rs:451]
    ├── detection_pipeline.process_zone(zone).await
    ├── ensemble_classifier.classify(&vital_signs) [本文件:83]
    │   ├── determine_triage() [本文件:150]
    │   └── 返回 EnsembleResult
    └── 基于 ensemble_result.confidence 决定是否记录检测
```

### 4.2 模块依赖

```rust
// 本文件导入
crate::domain::{
    BreathingType,      // domain/vital_signs.rs:169
    MovementType,       // domain/vital_signs.rs:283
    TriageStatus,       // domain/triage.rs:9
    VitalSignsReading,  // domain/vital_signs.rs:44
}

// VitalSignsReading 依赖
crate::domain::{
    BreathingPattern,   // domain/vital_signs.rs:133
    HeartbeatSignature, // domain/vital_signs.rs:187
    MovementProfile,    // domain/vital_signs.rs:240
}
```

### 4.3 测试覆盖

```rust
#[cfg(test)]
mod tests {
    // 测试用例：正常呼吸+运动 → Minor 分诊
    fn test_normal_breathing_with_movement_is_minor()
    
    // 测试用例：濒死呼吸 → Immediate 分诊（无视置信度）
    fn test_agonal_breathing_is_immediate()
    
    // 测试用例：正常呼吸+无运动 → Delayed 分诊
    fn test_normal_breathing_no_movement_is_delayed()
    
    // 测试用例：无生命体征 → Deceased 分诊
    fn test_no_vitals_is_deceased()
    
    // 测试用例：权重配置验证
    fn test_ensemble_confidence_weighting()
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|---------|------|------|
| domain::vital_signs | domain/vital_signs.rs | BreathingPattern, HeartbeatSignature, MovementProfile, VitalSignsReading |
| domain::triage | domain/triage.rs | TriageStatus 枚举和分诊逻辑 |

### 5.2 外部 crate 依赖

本模块无直接外部 crate 依赖，但依赖的 domain 模块使用了：
- `chrono`: 时间戳处理
- `serde`: 序列化支持（可选 feature）
- `uuid`: ScanZoneId 等标识符

### 5.3 调用方

| 调用方 | 路径 | 调用方式 |
|-------|------|---------|
| DisasterResponse | lib.rs:471 | ensemble_classifier.classify(&vital_signs) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：权重配置不合理导致决策偏差
**问题**：如果用户配置了极端权重（如 breathing_weight=0.0, movement_weight=1.0），可能导致对静止但有呼吸的幸存者漏检。

**当前缓解**：权重归一化确保计算正确，但无法阻止不合理的权重分配。

**建议改进**：
```rust
impl EnsembleConfig {
    pub fn validate(&self) -> Result<(), String> {
        if self.breathing_weight < 0.1 {
            return Err("Breathing weight too low, may miss stationary survivors".into());
        }
        Ok(())
    }
}
```

#### 风险 2：危险模式检查在信号缺失时失效
**问题**：濒死呼吸检查仅在 `reading.breathing.is_some()` 时执行。如果检测器未能识别出濒死模式（返回 None），集成分类器不会触发 Immediate。

**当前缓解**：呼吸检测器中的模式分类逻辑应识别濒死模式，但跨模块依赖存在风险。

**建议改进**：在呼吸检测器中添加明确的濒死模式强制检测路径。

#### 风险 3：置信度阈值与分诊决策的耦合
**问题**：低于 `min_ensemble_confidence` 时返回 Unknown，但危险模式检查在此之前执行。这可能导致低置信度的危险信号被正确识别，但边界情况复杂。

**当前实现**：
```rust
// 危险模式检查（无视置信度）
if breathing.pattern_type == BreathingType::Agonal {
    return TriageStatus::Immediate;
}
// 置信度检查
if confidence < self.config.min_ensemble_confidence {
    return TriageStatus::Unknown;
}
```

**分析**：当前实现正确，危险模式优先级高于置信度阈值。

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| 所有信号均为 None | confidence=0, 若低于阈值则 Unknown |
| 权重总和为 0 | 避免除零，返回 confidence=0 |
| 呼吸频率恰好为 10.0 或 30.0 | 边界值属于 Immediate（<10 或 >30）|
| 同时存在呼吸和心跳 | 两者置信度均计入加权平均 |

### 6.3 改进建议

#### 建议 1：添加历史上下文感知
当前分类器仅基于单帧数据决策。建议添加时间维度，基于多帧趋势判断：
```rust
pub struct EnsembleClassifier {
    config: EnsembleConfig,
    history: Vec<EnsembleResult>, // 最近 N 次分类结果
}
```

#### 建议 2：自适应权重调整
根据信号质量动态调整权重：
```rust
fn adaptive_weights(&self, reading: &VitalSignsReading) -> (f64, f64, f64) {
    let breathing_quality = reading.breathing.as_ref().map(|b| b.regularity).unwrap_or(0.0);
    let heartbeat_quality = reading.heartbeat.as_ref().map(|h| h.variability).unwrap_or(0.0);
    // 质量高的信号获得更高权重
}
```

#### 建议 3：添加不确定性量化
当前置信度是点估计，建议添加置信区间：
```rust
pub struct EnsembleResult {
    pub confidence: f64,
    pub confidence_interval: (f64, f64), // 95% 置信区间
}
```

#### 建议 4：配置持久化与热加载
支持从配置文件加载 EnsembleConfig，并支持运行时热更新：
```rust
impl EnsembleClassifier {
    pub fn reload_config(&mut self, path: &Path) -> Result<(), MatError> {
        let config = load_config(path)?;
        self.config = config;
        Ok(())
    }
}
```

### 6.4 测试缺口

当前测试覆盖了主要分诊路径，但缺少：
1. 边界权重配置测试（如 breathing_weight=1.0, others=0.0）
2. 极端生理参数测试（rate_bpm 恰好为 10.0 或 30.0）
3. 多信号组合全覆盖测试（2^3=8 种信号存在性组合）
4. 性能基准测试（分类操作应在微秒级完成）

---

## 7. 总结

`ensemble.rs` 是 WiFi-DensePose MAT 系统中承上启下的关键模块，将底层信号检测与高层救援决策连接起来。其核心设计原则（假阴性成本高于假阳性）符合灾难救援场景的需求。模块实现简洁清晰，但仍有改进空间，特别是在历史上下文感知和自适应权重方面。
