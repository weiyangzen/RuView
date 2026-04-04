# survivor.rs 深度研究文档

## 场景与职责

`survivor.rs` 是 WiFi-DensePose MAT 系统的**幸存者实体核心模块**，负责定义和管理被检测到的幸存者。作为领域驱动设计中的核心实体，Survivor 具有唯一身份标识，维护着从首次检测到最终救援（或确认死亡）的完整生命周期状态，包括生命体征历史、位置估计、分诊状态等关键信息。

该模块在整体架构中的位置：
- **所属 crate**: `wifi-densepose-mat`
- **所属模块**: `domain` (领域层)
- **架构角色**: Entity（实体）
- **上下游关系**:
  - 上游：由 `DisasterEvent::record_detection()` 创建和更新
  - 下游：被 `alert.rs` 用于生成警报，被 `tracking/` 模块用于轨迹跟踪
  - 关联：与 `triage.rs` 紧密耦合进行分诊计算

## 功能点目的

### 1. 幸存者身份标识 (`SurvivorId`)
- **目的**: 为每个检测到的幸存者提供全局唯一标识符
- **实现**: 基于 UUID v4 的 newtype 模式封装
- **特性**: 支持从现有 UUID 创建，支持 Display trait

### 2. 幸存者状态 (`SurvivorStatus`)
- **目的**: 跟踪幸存者在救援过程中的状态流转
- **状态定义**:
  - `Active`: 正在被跟踪
  - `Rescued`: 已确认获救
  - `Lost`: 信号丢失，可能需要重新检测
  - `Deceased`: 已确认死亡
  - `FalsePositive`: 确定为误报

### 3. 幸存者元数据 (`SurvivorMetadata`)
- **目的**: 存储幸存者的附加信息
- **字段**:
  - `estimated_age_category`: 基于生命体征模式估计的年龄类别
  - `notes`: 救援团队的笔记
  - `tags`: 组织标签
  - `assigned_team`: 分配的救援团队ID

### 4. 年龄类别 (`AgeCategory`)
- **目的**: 估计幸存者的年龄范围
- **分类**:
  - `Infant`: 0-2 岁
  - `Child`: 2-12 岁
  - `Adult`: 12-65 岁
  - `Elderly`: 65+ 岁
  - `Unknown`: 无法确定

### 5. 生命体征历史 (`VitalSignsHistory`)
- **目的**: 维护幸存者生命体征读数的时间序列
- **功能**:
  - 固定大小历史记录（默认 100 条）
  - 自动淘汰旧记录（FIFO）
  - 计算平均置信度
  - 检测生命体征恶化趋势
- **恶化检测逻辑**:
  - 检查最近 3 条记录
  - 呼吸频率下降趋势
  - 置信度下降趋势

### 6. 幸存者实体 (`Survivor`)
- **目的**: 完整的幸存者领域对象
- **核心职责**:
  - 维护身份和位置信息
  - 管理生命体征历史
  - 自动计算分诊状态
  - 状态转换管理
  - 警报生成决策

## 具体技术实现

### 关键数据结构

```rust
// 幸存者ID
pub struct SurvivorId(Uuid);

// 幸存者状态
pub enum SurvivorStatus {
    Active, Rescued, Lost, Deceased, FalsePositive,
}

// 年龄类别
pub enum AgeCategory {
    Infant, Child, Adult, Elderly, Unknown,
}

// 幸存者元数据
pub struct SurvivorMetadata {
    pub estimated_age_category: Option<AgeCategory>,
    pub notes: Vec<String>,
    pub tags: Vec<String>,
    pub assigned_team: Option<String>,
}

// 生命体征历史
pub struct VitalSignsHistory {
    readings: Vec<VitalSignsReading>,
    max_history: usize,
}

// 幸存者实体
pub struct Survivor {
    id: SurvivorId,
    zone_id: ScanZoneId,
    first_detected: DateTime<Utc>,
    last_updated: DateTime<Utc>,
    location: Option<Coordinates3D>,
    vital_signs: VitalSignsHistory,
    triage_status: TriageStatus,
    status: SurvivorStatus,
    confidence: f64,
    metadata: SurvivorMetadata,
    alert_sent: bool,
}
```

### 关键算法

#### 1. 生命体征历史管理
```rust
impl VitalSignsHistory {
    pub fn add(&mut self, reading: VitalSignsReading) {
        if self.readings.len() >= self.max_history {
            self.readings.remove(0);  // FIFO 淘汰
        }
        self.readings.push(reading);
    }

    pub fn average_confidence(&self) -> f64 {
        if self.readings.is_empty() {
            return 0.0;
        }
        let sum: f64 = self.readings.iter()
            .map(|r| r.confidence.value())
            .sum();
        sum / self.readings.len() as f64
    }
}
```

#### 2. 生命体征恶化检测
```rust
pub fn is_deteriorating(&self) -> bool {
    if self.readings.len() < 3 {
        return false;
    }

    let recent: Vec<_> = self.readings.iter().rev().take(3).collect();

    // 检查呼吸趋势
    let breathing_declining = recent.windows(2).all(|w| {
        match (&w[0].breathing, &w[1].breathing) {
            (Some(a), Some(b)) => a.rate_bpm < b.rate_bpm,
            _ => false,
        }
    });

    // 检查置信度趋势
    let confidence_declining = recent.windows(2).all(|w| {
        w[0].confidence.value() < w[1].confidence.value()
    });

    breathing_declining || confidence_declining
}
```

#### 3. 幸存者创建与分诊计算
```rust
impl Survivor {
    pub fn new(
        zone_id: ScanZoneId,
        initial_vitals: VitalSignsReading,
        location: Option<Coordinates3D>,
    ) -> Self {
        let now = Utc::now();
        let confidence = initial_vitals.confidence.value();
        let triage_status = TriageCalculator::calculate(&initial_vitals);  // 自动分诊

        let mut vital_signs = VitalSignsHistory::new(100);
        vital_signs.add(initial_vitals);

        Self {
            id: SurvivorId::new(),
            zone_id,
            first_detected: now,
            last_updated: now,
            location,
            vital_signs,
            triage_status,
            status: SurvivorStatus::Active,
            confidence,
            metadata: SurvivorMetadata::default(),
            alert_sent: false,
        }
    }
}
```

#### 4. 生命体征更新与分诊变化日志
```rust
pub fn update_vitals(&mut self, reading: VitalSignsReading) {
    let previous_triage = self.triage_status.clone();
    self.vital_signs.add(reading.clone());
    self.confidence = self.vital_signs.average_confidence();
    self.triage_status = TriageCalculator::calculate(&reading);
    self.last_updated = Utc::now();

    // 分诊变化审计日志
    if previous_triage != self.triage_status {
        tracing::info!(
            survivor_id = %self.id,
            previous = ?previous_triage,
            current = ?self.triage_status,
            "Triage status changed"
        );
    }
}
```

#### 5. 警报生成决策
```rust
pub fn should_alert(&self) -> bool {
    if self.alert_sent {
        return false;
    }

    // 高优先级分诊且置信度足够
    matches!(
        self.triage_status,
        TriageStatus::Immediate | TriageStatus::Delayed
    ) && self.confidence >= 0.5
}
```

## 关键代码路径与文件引用

### 当前文件内关键路径

| 行号 | 代码元素 | 说明 |
|------|----------|------|
| 11-43 | `SurvivorId` | 幸存者唯一标识符 |
| 45-59 | `SurvivorStatus` | 幸存者状态枚举 |
| 61-89 | `SurvivorMetadata`/`AgeCategory` | 元数据和年龄类别 |
| 91-170 | `VitalSignsHistory` | 生命体征历史管理 |
| 172-356 | `Survivor` | 幸存者实体实现 |
| 358-424 | Tests | 单元测试 |

### 外部依赖文件

| 文件路径 | 依赖内容 | 用途 |
|----------|----------|------|
| `domain/triage.rs` | `TriageStatus`, `TriageCalculator` | 分诊计算 |
| `domain/coordinates.rs` | `Coordinates3D` | 位置信息 |
| `domain/scan_zone.rs` | `ScanZoneId` | 区域关联 |
| `domain/vital_signs.rs` | `VitalSignsReading` | 生命体征数据 |
| `domain/disaster_event.rs` | `Survivor` | 聚合根管理 |
| `domain/alert.rs` | `should_alert()` | 警报决策 |

### 调用链

```
DisasterEvent::record_detection() (disaster_event.rs:285)
  → Survivor::new() (survivor.rs:191)
    → TriageCalculator::calculate() (triage.rs:93)
  → OR Survivor::update_vitals() (survivor.rs:274)
    → TriageCalculator::calculate()
    → tracing::info!() (分诊变化日志)

DisasterResponse::scan_cycle() (lib.rs:515)
  → survivor.should_alert() (survivor.rs:325)
    → AlertDispatcher::generate_alert()
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 时间戳处理 |
| `uuid` | UUID 生成 |
| `serde` (optional) | 序列化支持 |
| `tracing` | 结构化日志 |

### 内部模块依赖

```rust
use super::{
    Coordinates3D, TriageStatus, VitalSignsReading, ScanZoneId,
    triage::TriageCalculator,
};
```

### 特征实现

- `Debug`: 所有类型的调试输出
- `Clone`: 深拷贝支持
- `PartialEq`/`Eq`/`Hash`: `SurvivorId` 用于集合
- `Display`: `SurvivorId` 的用户友好表示
- `Default`: 合理的默认值

## 风险、边界与改进建议

### 当前风险

1. **生命体征历史大小固定**
   - `max_history` 硬编码为 100
   - 风险：高频检测场景下历史记录时间窗口过短
   - 建议：使历史大小可配置，或基于时间窗口而非数量

2. **恶化检测算法简化**
   - 仅检查最近 3 条记录的单调趋势
   - 风险：可能产生误报或漏报
   - 建议：使用更复杂的趋势分析（如滑动平均、变化率阈值）

3. **警报一次性机制**
   - `alert_sent` 布尔值确保只生成一次警报
   - 风险：分诊升级后不会生成新警报
   - 建议：在分诊升级时重置 `alert_sent` 或生成升级警报

4. **位置更新无验证**
   - `update_location()` 接受任意坐标
   - 风险：异常位置可能导致定位错误
   - 建议：添加位置合理性验证（如移动速度限制）

### 边界情况

1. **历史记录不足**
   - `is_deteriorating()` 在历史少于 3 条时返回 false
   - 边界：新检测幸存者不会触发恶化警报

2. **置信度阈值**
   - `should_alert()` 要求置信度 >= 0.5
   - 边界：低置信度高优先级幸存者不会生成警报

3. **状态转换不可逆**
   - `mark_rescued()`, `mark_deceased()` 等没有撤销机制
   - 边界：误操作需要创建新幸存者记录

4. **时间计算**
   - `time_since_update()` 和 `is_stale()` 使用 `Utc::now()`
   - 边界：时钟调整可能导致异常值

### 改进建议

1. **可配置历史大小**
   ```rust
   impl Survivor {
       pub fn with_history_size(mut self, size: usize) -> Self {
           self.vital_signs = VitalSignsHistory::new(size);
           self
       }
   }
   ```

2. **分诊升级警报**
   ```rust
   pub fn update_vitals(&mut self, reading: VitalSignsReading) -> Option<TriageChange> {
       let previous = self.triage_status.clone();
       // ... 更新逻辑
       
       if previous.priority() > self.triage_status.priority() {
           self.alert_sent = false;  // 重置警报标志，允许新警报
           Some(TriageChange::Upgraded { from: previous, to: self.triage_status.clone() })
       } else {
           None
       }
   }
   ```

3. **位置合理性验证**
   ```rust
   pub fn update_location(&mut self, location: Coordinates3D) -> Result<(), LocationError> {
       if let Some(current) = &self.location {
           let distance = current.distance_to(&location);
           let time_secs = self.time_since_update().num_seconds() as f64;
           let speed = distance / time_secs.max(1.0);
           
           if speed > MAX_HUMAN_SPEED {
               return Err(LocationError::UnrealisticMovement { speed });
           }
       }
       
       self.location = Some(location);
       self.last_updated = Utc::now();
       Ok(())
   }
   ```

4. **幸存者状态机**
   ```rust
   impl SurvivorStatus {
       pub fn can_transition_to(&self, new_status: SurvivorStatus) -> bool {
           match (self, new_status) {
               (Active, Rescued | Lost | Deceased | FalsePositive) => true,
               (Lost, Active | Rescued | Deceased) => true,
               _ => false,
           }
       }
   }
   ```

5. **生命体征预测**
   ```rust
   impl VitalSignsHistory {
       pub fn predict_next(&self) -> Option<VitalSignsReading> {
           // 基于历史趋势预测下一个读数
           // 用于提前预警
       }
   }
   ```

6. **增强测试覆盖**
   - 当前：创建、历史、警报、状态标记
   - 缺失：恶化检测边界、分诊变化、位置更新、并发场景
