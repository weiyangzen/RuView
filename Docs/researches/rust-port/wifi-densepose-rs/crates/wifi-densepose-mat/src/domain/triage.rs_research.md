# triage.rs 深度研究文档

## 场景与职责

`triage.rs` 是 WiFi-DensePose MAT 系统的**分诊分类核心模块**，实现了基于 START (Simple Triage and Rapid Treatment) 协议的分诊算法。在灾难救援场景中，分诊系统负责根据幸存者的生命体征快速分类，确定救援优先级，确保有限的救援资源能够优先分配给最需要帮助的幸存者。

该模块在整体架构中的位置：
- **所属 crate**: `wifi-densepose-mat`
- **所属模块**: `domain` (领域层)
- **上下游关系**:
  - 上游：由 `Survivor::new()` 和 `Survivor::update_vitals()` 调用
  - 下游：影响 `Alert` 的优先级生成
  - 关联：与 `vital_signs.rs` 紧密耦合

## 功能点目的

### 1. 分诊状态 (`TriageStatus`)
- **目的**: 实现 START 协议的五级分诊分类
- **分类定义**:
  - `Immediate` (红): 生命威胁，需立即干预
    - RPM: 呼吸 >30 或 <10，或无脉搏，或无法遵循指令
  - `Delayed` (黄): 严重但稳定，可等待治疗
    - RPM: 正常呼吸，有脉搏，遵循指令，非生命威胁
  - `Minor` (绿): 可行走伤员，需最少治疗
    - 可行走，轻伤
  - `Deceased` (黑): 无生命体征，或清理气道后无呼吸
  - `Unknown`: 数据不足无法分类

- **辅助方法**:
  - `priority()`: 返回优先级数值（1 = 最高）
  - `color()`: 返回显示颜色（红/黄/绿/黑/灰）
  - `description()`: 返回人类可读描述
  - `is_urgent()`: 检查是否需要紧急关注

### 2. 分诊计算器 (`TriageCalculator`)
- **目的**: 根据生命体征自动计算分诊状态
- **算法流程**:
  1. 检查是否有任何生命体征
  2. 评估呼吸状态
  3. 评估运动/反应性
  4. 综合评估生成分诊状态

- **呼吸评估**:
  - 正常: 10-30 BPM
  - 过快: >30 BPM
  - 过慢: <10 BPM
  - 濒死: 濒死呼吸模式
  - 无: 无呼吸检测

- **运动评估**:
  - 有反应: 自主有目的的大动作
  - 移动: 移动但不确定是否有反应
  - 最小移动: 仅小动作
  - 仅不自主: 仅震颤/不自主运动
  - 无: 无运动检测

### 3. 内部评估类型
- **目的**: 支持分诊计算器的中间评估结果
- **类型**:
  - `BreathingAssessment`: 呼吸评估结果
  - `MovementAssessment`: 运动评估结果

## 具体技术实现

### 关键数据结构

```rust
// 分诊状态
pub enum TriageStatus {
    Immediate,   // 红 - 立即
    Delayed,     // 黄 - 延迟
    Minor,       // 绿 - 轻微
    Deceased,    // 黑 - 死亡
    Unknown,     // 灰 - 未知
}

// 分诊计算器
pub struct TriageCalculator;

// 呼吸评估（内部）
enum BreathingAssessment {
    Normal,    // 正常
    TooFast,   // 过快
    TooSlow,   // 过慢
    Agonal,    // 濒死
    Absent,    // 无
}

// 运动评估（内部）
enum MovementAssessment {
    Responsive,      // 有反应
    Moving,          // 移动
    MinimalMovement, // 最小移动
    InvoluntaryOnly, // 仅不自主
    None,            // 无
}
```

### 分诊算法流程

```rust
impl TriageCalculator {
    pub fn calculate(vitals: &VitalSignsReading) -> TriageStatus {
        // 步骤 1: 检查是否有任何生命体征
        if !vitals.has_vitals() {
            return TriageStatus::Unknown;
        }

        // 步骤 2: 评估呼吸
        let breathing_status = Self::assess_breathing(vitals);

        // 步骤 3: 评估运动/反应性
        let movement_status = Self::assess_movement(vitals);

        // 步骤 4: 综合评估
        Self::combine_assessments(breathing_status, movement_status)
    }
}
```

### 呼吸评估逻辑

```rust
fn assess_breathing(vitals: &VitalSignsReading) -> BreathingAssessment {
    match &vitals.breathing {
        None => BreathingAssessment::Absent,
        Some(breathing) => {
            // 检查濒死呼吸
            if breathing.pattern_type == BreathingType::Agonal {
                return BreathingAssessment::Agonal;
            }

            // 检查呼吸频率
            if breathing.rate_bpm < 10.0 {
                BreathingAssessment::TooSlow
            } else if breathing.rate_bpm > 30.0 {
                BreathingAssessment::TooFast
            } else {
                BreathingAssessment::Normal
            }
        }
    }
}
```

### 运动评估逻辑

```rust
fn assess_movement(vitals: &VitalSignsReading) -> MovementAssessment {
    match vitals.movement.movement_type {
        MovementType::Gross if vitals.movement.is_voluntary => {
            MovementAssessment::Responsive  // 自主有目的的大动作
        }
        MovementType::Gross => MovementAssessment::Moving,
        MovementType::Fine => MovementAssessment::MinimalMovement,
        MovementType::Tremor => MovementAssessment::InvoluntaryOnly,
        MovementType::Periodic => MovementAssessment::MinimalMovement,
        MovementType::None => MovementAssessment::None,
    }
}
```

### 综合评估决策矩阵

```rust
fn combine_assessments(
    breathing: BreathingAssessment,
    movement: MovementAssessment,
) -> TriageStatus {
    match (breathing, movement) {
        // 无呼吸 + 无运动 = 死亡
        (BreathingAssessment::Absent, MovementAssessment::None) => {
            TriageStatus::Deceased
        }
        // 濒死呼吸 = 立即
        (BreathingAssessment::Agonal, _) => TriageStatus::Immediate,
        // 无呼吸但有运动 = 可能气道阻塞，立即
        (BreathingAssessment::Absent, _) => TriageStatus::Immediate,
        // 异常呼吸频率 = 立即
        (BreathingAssessment::TooFast, _) => TriageStatus::Immediate,
        (BreathingAssessment::TooSlow, _) => TriageStatus::Immediate,
        // 正常呼吸 + 有反应 = 轻微
        (BreathingAssessment::Normal, MovementAssessment::Responsive) => {
            TriageStatus::Minor
        }
        // 正常呼吸 + 移动/最小移动 = 延迟
        (BreathingAssessment::Normal, MovementAssessment::Moving) => {
            TriageStatus::Delayed
        }
        (BreathingAssessment::Normal, MovementAssessment::MinimalMovement) => {
            TriageStatus::Delayed
        }
        // 正常呼吸 + 仅不自主/无运动 = 不遵循指令，立即
        (BreathingAssessment::Normal, MovementAssessment::InvoluntaryOnly) => {
            TriageStatus::Immediate
        }
        (BreathingAssessment::Normal, MovementAssessment::None) => {
            TriageStatus::Immediate
        }
    }
}
```

### 分诊升级逻辑

```rust
impl TriageCalculator {
    /// 检查是否应该升级分诊状态
    pub fn should_upgrade(current: &TriageStatus, is_deteriorating: bool) -> bool {
        if !is_deteriorating {
            return false;
        }
        // 如果尚未达到最高优先级，则升级
        matches!(current, TriageStatus::Delayed | TriageStatus::Minor)
    }

    /// 获取升级后的分诊状态
    pub fn upgrade(current: &TriageStatus) -> TriageStatus {
        match current {
            TriageStatus::Minor => TriageStatus::Delayed,
            TriageStatus::Delayed => TriageStatus::Immediate,
            other => other.clone(),
        }
    }
}
```

## 关键代码路径与文件引用

### 当前文件内关键路径

| 行号 | 代码元素 | 说明 |
|------|----------|------|
| 8-69 | `TriageStatus` | 分诊状态枚举及方法 |
| 71-81 | `Display` 实现 | 用户友好显示 |
| 83-209 | `TriageCalculator` | 分诊计算器实现 |
| 211-229 | 内部评估类型 | BreathingAssessment, MovementAssessment |
| 231-350 | Tests | 单元测试 |

### 外部依赖文件

| 文件路径 | 依赖内容 | 用途 |
|----------|----------|------|
| `domain/vital_signs.rs` | `VitalSignsReading`, `BreathingPattern`, `BreathingType`, `MovementProfile`, `MovementType` | 生命体征数据 |
| `domain/survivor.rs` | `TriageCalculator::calculate()` | 创建和更新幸存者时调用 |
| `domain/alert.rs` | `Priority::from_triage()` | 分诊转优先级 |

### 调用链

```
Survivor::new() (survivor.rs:191)
  → TriageCalculator::calculate() (triage.rs:93)
    → assess_breathing() (行 111)
    → assess_movement() (行 133)
    → combine_assessments() (行 147)

Survivor::update_vitals() (survivor.rs:274)
  → TriageCalculator::calculate()

Survivor::is_deteriorating() (survivor.rs:343)
  → 可能触发 TriageCalculator::should_upgrade()
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `serde` (optional) | 序列化支持 |

### 内部模块依赖

```rust
use super::{VitalSignsReading, BreathingType, MovementType};
```

### 特征实现

- `Debug`: 所有类型的调试输出
- `Clone`: 深拷贝支持
- `PartialEq`/`Eq`/`Hash`: 用于比较和集合
- `Display`: 用户友好的字符串表示

## 风险、边界与改进建议

### 当前风险

1. **简化 RPM 评估**
   - 当前仅评估呼吸和运动，缺少灌注（Perfusion）评估
   - 风险：可能遗漏需要立即干预的病例
   - 建议：添加心率/脉搏评估作为灌注代理

2. **固定阈值**
   - 呼吸频率阈值固定（10/30 BPM）
   - 风险：不同人群（儿童、老人）的正常范围不同
   - 建议：基于年龄类别调整阈值

3. **无历史上下文**
   - 分诊仅基于单次生命体征读数
   - 风险：可能因瞬时异常产生误判
   - 建议：结合历史趋势进行综合评估

4. **濒死呼吸识别依赖模式类型**
   - 依赖 `BreathingType::Agonal` 的准确分类
   - 风险：下层检测模块的错误会直接影响分诊
   - 建议：添加多层验证

### 边界情况

1. **无生命体征**
   - `has_vitals()` 返回 false 时返回 `Unknown`
   - 边界：不直接返回 `Deceased`，避免误报

2. **正常呼吸 + 无运动**
   - 分类为 `Immediate`（不遵循指令）
   - 边界：可能是昏迷或睡眠状态

3. **升级限制**
   - `upgrade()` 对 `Immediate` 和 `Deceased` 返回原值
   - 边界：无法升级到比 Immediate 更高的优先级

4. **儿童分诊**
   - 当前使用成人阈值（10-30 BPM）
   - 边界：儿童正常呼吸频率更高（20-30 BPM）

### 改进建议

1. **年龄适应性阈值**
   ```rust
   impl TriageCalculator {
       pub fn calculate_with_age(vitals: &VitalSignsReading, age: Option<AgeCategory>) -> TriageStatus {
           let (min_rate, max_rate) = match age {
               Some(AgeCategory::Infant) => (20.0, 40.0),
               Some(AgeCategory::Child) => (15.0, 30.0),
               _ => (10.0, 30.0),  // 成人默认
           };
           // ... 使用适应性阈值
       }
   }
   ```

2. **历史趋势加权**
   ```rust
   impl TriageCalculator {
       pub fn calculate_with_history(
           current: &VitalSignsReading,
           history: &VitalSignsHistory,
       ) -> TriageStatus {
           let current_status = Self::calculate(current);
           let trend_confidence = history.trend_confidence();
           
           // 如果趋势显示恶化，升级分诊
           if trend_confidence > 0.7 && history.is_deteriorating() {
               Self::upgrade(&current_status)
           } else {
               current_status
           }
       }
   }
   ```

3. **置信度加权分诊**
   ```rust
   pub fn calculate_with_confidence(vitals: &VitalSignsReading) -> (TriageStatus, f64) {
       let base_status = Self::calculate(vitals);
       let confidence = vitals.confidence.value();
       
       // 低置信度时降级到 Unknown
       if confidence < 0.3 {
           (TriageStatus::Unknown, confidence)
       } else {
           (base_status, confidence)
       }
   }
   ```

4. **多参数灌注评估**
   ```rust
   fn assess_perfusion(vitals: &VitalSignsReading) -> PerfusionAssessment {
       match (&vitals.heartbeat, &vitals.breathing) {
           (Some(hb), Some(br)) => {
               let pulse_pressure = hb.variability;
               if pulse_pressure < 0.2 && br.rate_bpm > 30.0 {
                   PerfusionAssessment::Poor
               } else {
                   PerfusionAssessment::Adequate
               }
           }
           _ => PerfusionAssessment::Unknown,
       }
   }
   ```

5. **分诊解释功能**
   ```rust
   impl TriageCalculator {
       pub fn explain(vitals: &VitalSignsReading) -> TriageExplanation {
           let breathing = Self::assess_breathing(vitals);
           let movement = Self::assess_movement(vitals);
           let status = Self::combine_assessments(breathing, movement);
           
           TriageExplanation {
               status,
               breathing_assessment: format!("{:?}", breathing),
               movement_assessment: format!("{:?}", movement),
               reasoning: Self::generate_reasoning(breathing, movement),
           }
       }
   }
   ```

6. **增强测试覆盖**
   - 当前：基本分诊、无生命体征、正常/异常呼吸、濒死呼吸
   - 缺失：边界阈值（9.9/10.0/10.1 BPM）、组合场景、升级逻辑
