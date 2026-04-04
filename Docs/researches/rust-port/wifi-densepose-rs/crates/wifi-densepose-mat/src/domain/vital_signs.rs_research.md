# Vital Signs Domain Model - Research Document

**File**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/vital_signs.rs`  
**Crate**: `wifi-densepose-mat`  
**Module**: `domain`  
**Executor**: kimi  
**Model**: k2p5  
**Date**: 2026-04-05

---

## 1. 场景与职责

### 1.1 核心定位

`vital_signs.rs` 是 WiFi-DensePose MAT (Mass Casualty Assessment Tool) 系统的**核心领域值对象模块**，负责定义和封装从 WiFi CSI (Channel State Information) 信号中检测到的生命体征数据。该模块遵循**领域驱动设计 (DDD)** 原则，定义了不可变的值对象(Value Objects)，用于表示灾难救援场景下受困者的生命状态。

### 1.2 应用场景

| 场景 | 描述 |
|------|------|
| **地震救援** | 检测被埋压幸存者的呼吸、心跳和微动 |
| **建筑坍塌** | 穿透瓦砾检测生命体征，辅助定位 |
| **雪崩搜救** | 在积雪层下检测呼吸引起的微小位移 |
| **矿难救援** | 地下空间的生命信号持续监测 |
| **洪水救援** | 漂浮物或被困建筑内的人员检测 |

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────────┐
│                      应用层 (Application)                        │
│                    DisasterResponse::scan_cycle()               │
└───────────────────────────┬─────────────────────────────────────┘
                            │ 使用
┌───────────────────────────▼─────────────────────────────────────┐
│                      检测层 (Detection)                          │
│   DetectionPipeline ──► BreathingDetector                       │
│                    ──► HeartbeatDetector                        │
│                    ──► MovementClassifier                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │ 生成
┌───────────────────────────▼─────────────────────────────────────┐
│                    领域层 (Domain) ← 本文件位置                   │
│   VitalSignsReading ──► BreathingPattern                        │
│                    ──► HeartbeatSignature                       │
│                    ──► MovementProfile                          │
│                    ──► ConfidenceScore                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │ 用于
┌───────────────────────────▼─────────────────────────────────────┐
│                     服务层 (Services)                            │
│   TriageCalculator ──► 分类救治优先级                            │
│   Survivor ──► 聚合根实体                                        │
│   AlertGenerator ──► 生成救援警报                                │
└─────────────────────────────────────────────────────────────────┘
```

### 1.4 关键职责

1. **数据封装**: 封装 CSI 信号处理后的生命体征检测结果
2. **置信度管理**: 提供标准化的置信度评分机制 (0.0-1.0)
3. **状态判断**: 提供生命体征的医学相关判断方法（如呼吸过速、心动过缓等）
4. **序列化支持**: 支持 serde 序列化用于 API 传输和持久化
5. **领域事件**: 作为 `DomainEvent::SurvivorDetected` 等事件的核心数据载体

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能类型 | 结构体/枚举 | 主要目的 | 医学依据 |
|----------|-------------|----------|----------|
| **置信度评分** | `ConfidenceScore` | 量化检测结果的可靠程度 | 信号处理置信度理论 |
| **综合读数** | `VitalSignsReading` | 整合单次检测的所有生命体征 | 多模态生命监测 |
| **呼吸模式** | `BreathingPattern` | 检测和分类呼吸状态 | 正常成人呼吸频率 12-20 BPM |
| **心跳特征** | `HeartbeatSignature` | 检测和评估心跳状态 | 正常心率 60-100 BPM |
| **运动轮廓** | `MovementProfile` | 检测和分类身体运动 | 意识评估指标 |

### 2.2 功能详细说明

#### 2.2.1 ConfidenceScore (置信度评分)

```rust
pub struct ConfidenceScore(f64);  // 内部封装，强制使用构造函数
```

**设计意图**:
- **值对象模式**: 使用 newtype 模式封装原始 f64，确保值始终处于有效范围 [0.0, 1.0]
- **不可变性**: 一旦创建不可修改，符合值对象语义
- **分类方法**: 提供 `is_high()`/`is_medium()`/`is_low()` 快速判断置信度等级

**阈值设定**:
| 等级 | 阈值 | 业务含义 |
|------|------|----------|
| High | ≥0.8 | 可用于自动触发救援警报 |
| Medium | ≥0.5 | 需要人工复核确认 |
| Low | <0.5 | 仅作参考，不建议采取行动 |

#### 2.2.2 VitalSignsReading (综合生命体征读数)

```rust
pub struct VitalSignsReading {
    pub breathing: Option<BreathingPattern>,
    pub heartbeat: Option<HeartbeatSignature>,
    pub movement: MovementProfile,
    pub timestamp: DateTime<Utc>,
    pub confidence: ConfidenceScore,
}
```

**设计意图**:
- **可选字段**: 呼吸和心跳为 `Option`，因为 CSI 信号可能只能检测到部分体征
- **自动时间戳**: 创建时自动使用 UTC 当前时间
- **加权置信度计算**: 呼吸权重 1.5，心跳和运动权重 1.0

**置信度计算公式**:
```
if count > 0:
    confidence = (breathing_confidence × 1.5 + heartbeat_confidence × 1.0 + movement_confidence × 1.0) / (1.5 + 1.0 + 1.0)
else:
    confidence = 0.0
```

#### 2.2.3 BreathingPattern (呼吸模式)

**呼吸类型分类** (`BreathingType`):

| 类型 | 判定条件 | 临床意义 |
|------|----------|----------|
| `Normal` | 10 ≤ BPM ≤ 30 且 regularity ≥ 0.4 | 正常呼吸 |
| `Shallow` | BPM < 10 或 (BPM < 6 且 regularity ≥ 0.3) | 浅呼吸，可能意识模糊 |
| `Labored` | BPM > 30 | 呼吸困难，需立即干预 |
| `Irregular` | regularity < 0.4 | 心律不齐，可能存在神经系统问题 |
| `Agonal` | BPM < 6 且 regularity < 0.3 | 濒死喘息，生命垂危 |
| `Apnea` | 无呼吸检测 | 呼吸暂停 |

**置信度计算**:
```rust
pub fn confidence(&self) -> f64 {
    (self.amplitude * self.regularity) as f64
}
```

#### 2.2.4 HeartbeatSignature (心跳特征)

**信号强度分级** (`SignalStrength`):

| 级别 | 阈值条件 | 置信度映射 |
|------|----------|------------|
| `Strong` | strength > 0.5 | 0.9 |
| `Moderate` | strength > 0.2 | 0.7 |
| `Weak` | strength > 0.1 | 0.4 |
| `VeryWeak` | ≤ 0.1 | 0.2 |

**心率异常判定**:
- **Bradycardia** (心动过缓): BPM < 50
- **Tachycardia** (心动过速): BPM > 120
- **Normal**: 60 ≤ BPM ≤ 100

#### 2.2.5 MovementProfile (运动轮廓)

**运动类型** (`MovementType`):

| 类型 | 判定依据 | 临床意义 |
|------|----------|----------|
| `None` | 无显著运动 | 可能无意识或深度昏迷 |
| `Gross` | 大幅度运动 | 可能有意识，肢体活动 |
| `Fine` | 小幅运动 | 可能有意识，手指/头部微动 |
| `Tremor` | 周期性震颤 | 可能癫痫、低血糖或神经系统问题 |
| `Periodic` | 规律性周期运动 | 可能与呼吸相关的被动运动 |

**意识判断**:
```rust
pub fn indicates_consciousness(&self) -> bool {
    self.is_voluntary && self.movement_type == MovementType::Gross
}
```

---

## 3. 具体技术实现

### 3.1 数据结构定义

```rust
// 文件: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/vital_signs.rs

// 行 6-41: ConfidenceScore - 置信度值对象
#[derive(Debug, Clone, Copy, PartialEq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub struct ConfidenceScore(f64);

// 行 43-130: VitalSignsReading - 综合读数
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub struct VitalSignsReading {
    pub breathing: Option<BreathingPattern>,
    pub heartbeat: Option<HeartbeatSignature>,
    pub movement: MovementProfile,
    pub timestamp: DateTime<Utc>,
    pub confidence: ConfidenceScore,
}

// 行 132-166: BreathingPattern - 呼吸模式
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub struct BreathingPattern {
    pub rate_bpm: f32,        // 呼吸频率 (次/分钟)
    pub amplitude: f32,       // 信号幅度
    pub regularity: f32,      // 规律性 (0.0-1.0)
    pub pattern_type: BreathingType,
}

// 行 168-184: BreathingType - 呼吸类型枚举
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum BreathingType {
    Normal, Shallow, Labored, Irregular, Agonal, Apnea,
}

// 行 186-223: HeartbeatSignature - 心跳特征
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub struct HeartbeatSignature {
    pub rate_bpm: f32,        // 心率 (次/分钟)
    pub variability: f32,     // 心率变异性
    pub strength: SignalStrength,
}

// 行 225-237: SignalStrength - 信号强度枚举
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum SignalStrength {
    Strong, Moderate, Weak, VeryWeak,
}

// 行 239-280: MovementProfile - 运动轮廓
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub struct MovementProfile {
    pub movement_type: MovementType,
    pub intensity: f32,       // 强度 (0.0-1.0)
    pub frequency: f32,       // 频率
    pub is_voluntary: bool,   // 是否自主运动
}

// 行 282-296: MovementType - 运动类型枚举
#[derive(Debug, Clone, PartialEq, Eq)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub enum MovementType {
    None, Gross, Fine, Tremor, Periodic,
}
```

### 3.2 关键算法流程

#### 3.2.1 综合置信度计算流程

```rust
// 行 79-107: VitalSignsReading::calculate_confidence()
fn calculate_confidence(
    breathing: &Option<BreathingPattern>,
    heartbeat: &Option<HeartbeatSignature>,
    movement: &MovementProfile,
) -> ConfidenceScore {
    let mut total = 0.0;
    let mut count = 0.0;

    // 呼吸权重更高 (1.5x)，因为呼吸在 CSI 中信号更强
    if let Some(b) = breathing {
        total += b.confidence();
        count += 1.5;
    }

    if let Some(h) = heartbeat {
        total += h.confidence();
        count += 1.0;
    }

    // 只有检测到运动时才计入
    if movement.movement_type != MovementType::None {
        total += movement.confidence();
        count += 1.0;
    }

    if count > 0.0 {
        ConfidenceScore::new(total / count)
    } else {
        ConfidenceScore::new(0.0)
    }
}
```

#### 3.2.2 运动置信度映射

```rust
// 行 266-274: MovementProfile::confidence()
pub fn confidence(&self) -> f64 {
    match self.movement_type {
        MovementType::None => 0.0,
        MovementType::Gross => 0.9,    // 大幅度运动置信度高
        MovementType::Fine => 0.7,     // 小幅运动置信度中等
        MovementType::Tremor => 0.6,   // 震颤可能误判
        MovementType::Periodic => 0.5, // 周期性可能是呼吸伪影
    }
}
```

### 3.3 测试覆盖

```rust
// 行 298-375: 单元测试模块
#[cfg(test)]
mod tests {
    // 测试置信度截断
    #[test]
    fn test_confidence_score_clamping() {
        assert_eq!(ConfidenceScore::new(1.5).value(), 1.0);
        assert_eq!(ConfidenceScore::new(-0.5).value(), 0.0);
        assert_eq!(ConfidenceScore::new(0.7).value(), 0.7);
    }

    // 测试呼吸模式医学阈值
    #[test]
    fn test_breathing_pattern_rates() {
        // 正常呼吸: 16 BPM
        let normal = BreathingPattern { rate_bpm: 16.0, ... };
        assert!(normal.is_normal_rate());
        
        // 呼吸过缓: 8 BPM
        let slow = BreathingPattern { rate_bpm: 8.0, ... };
        assert!(slow.is_bradypnea());
        
        // 呼吸过速: 35 BPM
        let fast = BreathingPattern { rate_bpm: 35.0, ... };
        assert!(fast.is_tachypnea());
    }

    // 测试综合读数创建
    #[test]
    fn test_vital_signs_reading() {
        let reading = VitalSignsReading::new(
            Some(breathing),
            None,
            MovementProfile::default(),
        );
        assert!(reading.has_vitals());
        assert!(reading.has_breathing());
        assert!(!reading.has_heartbeat());
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
vital_signs.rs
    │
    ├── 被创建 ──► detection/pipeline.rs (324行)
    │              DetectionPipeline::detect_from_buffer()
    │              整合呼吸、心跳、运动检测结果
    │
    ├── 被使用 ──► detection/breathing.rs (178行)
    │              BreathingDetector::detect() -> Option<BreathingPattern>
    │
    ├── 被使用 ──► detection/heartbeat.rs (190行)
    │              HeartbeatDetector::detect() -> Option<HeartbeatSignature>
    │
    ├── 被使用 ──► detection/movement.rs (69行)
    │              MovementClassifier::classify() -> MovementProfile
    │
    ├── 被使用 ──► domain/survivor.rs (191-216行)
    │              Survivor::new() 使用 VitalSignsReading 创建幸存者
    │              Survivor::update_vitals() 更新生命体征历史
    │
    ├── 被使用 ──► domain/triage.rs (93-108行)
    │              TriageCalculator::calculate() 基于生命体征计算分诊等级
    │
    ├── 被使用 ──► ml/vital_signs_classifier.rs (266-280行)
    │              ClassifierOutput::to_vital_signs_reading() ML分类结果转换
    │
    ├── 被使用 ──► tracking/tracker.rs (62-68行)
    │              DetectionObservation::vital_signs 字段类型
    │
    ├── 被使用 ──► alerting/triage_service.rs (13-15行)
    │              TriageService::calculate_triage() 分诊计算服务
    │
    ├── 被使用 ──► integration/signal_adapter.rs (85-115行)
    │              SignalAdapter::to_breathing_pattern() 信号特征转换
    │
    └── 被使用 ──► api/dto.rs (377-396行)
                   VitalSignsSummaryDto 用于 API 响应序列化
```

### 4.2 核心代码路径

| 路径 | 行号 | 功能描述 |
|------|------|----------|
| `domain/vital_signs.rs` | 1-375 | 本文件：生命体征值对象定义 |
| `domain/mod.rs` | 16, 26 | 模块导出：`pub mod vital_signs; pub use vital_signs::*;` |
| `domain/survivor.rs` | 91-170 | VitalSignsHistory 管理读数历史 |
| `domain/triage.rs` | 83-209 | TriageCalculator 基于生命体征分诊 |
| `detection/pipeline.rs` | 289-327 | DetectionPipeline 创建 VitalSignsReading |
| `lib.rs` | 95-98 | 库公共导出 |

### 4.3 数据流向

```
CSI 原始数据
    │
    ▼
┌─────────────────┐
│ detection/      │
│ pipeline.rs     │
│ - 信号预处理     │
└────────┬────────┘
         │
    ┌────┴────┬────────────┐
    ▼         ▼            ▼
┌────────┐ ┌────────┐  ┌────────┐
│Breathing│ │Heartbeat│ │Movement│
│Detector │ │Detector │ │Classifier
└────┬────┘ └────┬────┘  └────┬────┘
     │           │            │
     └───────────┼────────────┘
                 ▼
        ┌─────────────────┐
        │ VitalSignsReading │ ← 本文件核心结构
        │ - 综合读数        │
        │ - 自动计算置信度   │
        └────────┬────────┘
                 │
        ┌────────┼────────┐
        ▼        ▼        ▼
   ┌────────┐ ┌────────┐ ┌────────┐
   │Survivor│ │Triage  │ │Alert   │
   │Entity  │ │Calculator│ │Generator│
   └────────┘ └────────┘ └────────┘
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `chrono::DateTime<Utc>` | chrono crate | 时间戳记录 |
| `serde` (optional) | serde crate | API 序列化支持 (feature = "serde") |

### 5.2 内部模块依赖

```rust
// domain/mod.rs 中的模块组织
pub mod vital_signs;  // 本模块
pub use vital_signs::*;

// 依赖关系:
vital_signs.rs ──► (被使用) survivor.rs
              ──► (被使用) triage.rs
              ──► (被使用) events.rs (DetectionEvent)
```

### 5.3 外部 crate 依赖

```toml
# Cargo.toml 相关依赖
[dependencies]
chrono = { version = "0.4", features = ["serde"] }
serde = { version = "1.0", features = ["derive"], optional = true }

[features]
api = ["dep:serde", "chrono/serde"]
serde = ["dep:serde", "chrono/serde"]
```

### 5.4 跨 crate 依赖

| 依赖 Crate | 用途 |
|------------|------|
| `wifi-densepose-signal` | CSI 信号处理，提供原始数据 |
| `wifi-densepose-nn` | ONNX 推理，ML 增强分类 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 医学阈值硬编码风险

**问题**: 呼吸和心率的正常范围阈值是硬编码的，可能不适用于所有人群。

```rust
// 行 148-159: 硬编码阈值
pub fn is_normal_rate(&self) -> bool {
    self.rate_bpm >= 12.0 && self.rate_bpm <= 20.0  // 成人标准
}
```

**影响**: 
- 儿童 (2-12岁) 正常呼吸频率 18-30 BPM，可能被误判为异常
- 运动员静息心率可能低于 50 BPM，被误判为心动过缓

**建议**: 
```rust
// 建议添加年龄类别参数
pub fn is_normal_rate_for_age(&self, age_category: AgeCategory) -> bool {
    match age_category {
        AgeCategory::Infant => self.rate_bpm >= 25.0 && self.rate_bpm <= 50.0,
        AgeCategory::Child => self.rate_bpm >= 18.0 && self.rate_bpm <= 30.0,
        AgeCategory::Adult => self.rate_bpm >= 12.0 && self.rate_bpm <= 20.0,
        AgeCategory::Elderly => self.rate_bpm >= 12.0 && self.rate_bpm <= 20.0,
    }
}
```

#### 6.1.2 浮点数精度风险

**问题**: 使用 f32/f64 进行医学阈值比较，可能存在精度问题。

```rust
// 行 28-29
pub fn is_medium(&self) -> bool {
    self.0 >= 0.5  // 浮点数比较
}
```

**建议**: 使用 epsilon 比较或定点数表示。

#### 6.1.3 时区处理风险

**问题**: 使用 `Utc::now()` 自动设置时间戳，但在离线设备上可能不准确。

```rust
// 行 73
timestamp: Utc::now(),  // 依赖系统时钟
```

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| 所有体征均为 None | confidence = 0.0 | 应该返回 None 而不是无效读数 |
| 呼吸频率 = 0 BPM | 被分类为 Apnea | 可能是信号丢失而非真正呼吸暂停 |
| 置信度 > 1.0 | clamp 到 1.0 | 信号处理算法可能有问题 |
| 置信度 < 0.0 | clamp 到 0.0 | 同上 |

### 6.3 改进建议

#### 6.3.1 添加数据验证

```rust
impl VitalSignsReading {
    /// 验证读数的医学合理性
    pub fn is_medically_plausible(&self) -> bool {
        // 检查呼吸和心跳是否同时存在矛盾
        if let (Some(b), Some(h)) = (&self.breathing, &self.heartbeat) {
            // 如果心跳很快但呼吸很慢，可能是误判
            if h.rate_bpm > 120.0 && b.rate_bpm < 8.0 {
                return false;
            }
        }
        true
    }
}
```

#### 6.3.2 添加趋势分析

```rust
// 在 survivor.rs 的 VitalSignsHistory 中已有基础实现
// 建议扩展到本模块
impl VitalSignsReading {
    /// 计算与上一次读数的变化趋势
    pub fn trend_since(&self, previous: &Self) -> VitalTrend {
        VitalTrend {
            breathing_delta: self.breathing.as_ref().zip(previous.breathing.as_ref())
                .map(|(c, p)| c.rate_bpm - p.rate_bpm),
            // ...
        }
    }
}
```

#### 6.3.3 添加配置化阈值

```rust
pub struct VitalSignsThresholds {
    pub normal_breathing_range: (f32, f32),
    pub normal_heartbeat_range: (f32, f32),
    pub bradypnea_threshold: f32,
    pub tachypnea_threshold: f32,
}

impl BreathingPattern {
    pub fn is_normal_rate_with_threshold(&self, thresholds: &VitalSignsThresholds) -> bool {
        self.rate_bpm >= thresholds.normal_breathing_range.0 
            && self.rate_bpm <= thresholds.normal_breathing_range.1
    }
}
```

### 6.4 性能考虑

| 方面 | 现状 | 建议 |
|------|------|------|
| 内存占用 | 结构体包含多个 f32/f64 | 考虑使用 `#[repr(C)]` 优化布局 |
| 克隆开销 | 实现 Clone，但结构体较大 | 考虑使用 Arc<VitalSignsReading> 共享 |
| 序列化 | 条件编译 serde | 考虑添加 MessagePack 或 Protobuf 支持 |

### 6.5 测试覆盖缺口

当前测试 (行 298-375) 覆盖了：
- ✅ 置信度截断
- ✅ 呼吸模式医学阈值
- ✅ 综合读数创建
- ✅ 信号强度置信度映射

**缺失测试**:
- ❌ 边界条件测试 (所有 None 的情况)
- ❌ 浮点数精度边界测试
- ❌ 大规模数据压力测试
- ❌ 序列化/反序列化一致性测试

---

## 7. 附录

### 7.1 相关 ADR 参考

- **ADR-017**: Tiered Temporal Compression (ruvector feature) - 影响检测层数据存储
- **ADR-001**: Deep agentic-flow@alpha integration - 影响整体架构设计

### 7.2 医学参考

| 参数 | 正常范围 | 来源 |
|------|----------|------|
| 成人呼吸频率 | 12-20 BPM | American Thoracic Society |
| 成人静息心率 | 60-100 BPM | American Heart Association |
| 儿童呼吸频率 | 18-30 BPM | WHO Guidelines |
| 心动过缓 | < 50 BPM | ACC/AHA Guidelines |
| 心动过速 | > 120 BPM | ACC/AHA Guidelines |

### 7.3 文件元数据

```
文件路径: rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/domain/vital_signs.rs
文件大小: 375 行
模块类型: Domain Value Objects
依赖数量: 2 个外部 crate (chrono, serde)
测试覆盖率: ~20% (估计)
最后修改: 未追踪
```

---

*文档结束*
