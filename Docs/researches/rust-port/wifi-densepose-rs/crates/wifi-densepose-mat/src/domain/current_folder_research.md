# wifi-densepose-mat Domain 模块深度研究文档

## 1. 场景与职责

### 1.1 项目背景

`wifi-densepose-mat` (Mass Casualty Assessment Tool) 是一个基于 WiFi CSI (Channel State Information) 的灾难幸存者检测与定位系统。该系统通过分析 WiFi 信号在废墟、瓦砾或倒塌结构中的变化来检测被困人员的生命体征。

### 1.2 Domain 模块定位

Domain 模块是整个系统的**核心领域层**，遵循**领域驱动设计 (DDD)** 原则，定义了：

- **实体 (Entities)**: 具有唯一标识的对象
- **值对象 (Value Objects)**: 无标识的不可变对象
- **领域事件 (Domain Events)**: 捕获领域重要性的业务事件
- **聚合根 (Aggregates)**: 一致性边界

### 1.3 核心职责

| 职责 | 说明 |
|------|------|
| 灾难事件建模 | 定义灾难类型、事件状态、扫描区域等核心概念 |
| 幸存者实体管理 | 追踪幸存者的位置、生命体征、分诊状态 |
| 警报生命周期 | 从生成、分发、确认到解决的完整流程 |
| 分诊分类 | 基于 START 协议的自动化分诊系统 |
| 3D 坐标系统 | 支持深度估计和位置不确定性计算 |
| 事件溯源 | 记录所有领域事件用于审计和回放 |

---

## 2. 功能点目的

### 2.1 灾难事件管理 (`disaster_event.rs`)

**目的**: 作为系统的**聚合根**，管理整个灾难响应事件的生命周期。

**核心功能**:
- 支持 9 种灾难类型（地震、建筑倒塌、雪崩、洪水等）
- 每种灾难类型预定义典型瓦砾特征和预期生存时间
- 管理扫描区域的增删改查
- 记录幸存者检测和更新

**关键设计**:
```rust
pub struct DisasterEvent {
    id: DisasterEventId,           // 唯一标识
    event_type: DisasterType,      // 灾难类型
    start_time: DateTime<Utc>,     // 开始时间
    location: Point<f64>,          // 地理位置
    scan_zones: Vec<ScanZone>,     // 扫描区域集合
    survivors: Vec<Survivor>,      // 幸存者集合
    status: EventStatus,           // 事件状态
    metadata: EventMetadata,       // 元数据
}
```

### 2.2 幸存者追踪 (`survivor.rs`)

**目的**: 表示检测到的被困人员，维护其完整的历史记录和当前状态。

**核心功能**:
- 自动分诊分类（基于生命体征）
- 生命体征历史记录（最多 100 条）
- 位置更新和不确定性管理
- 状态机转换（Active → Lost → Rescued/Deceased）
- 警报触发决策

**关键设计**:
```rust
pub struct Survivor {
    id: SurvivorId,
    zone_id: ScanZoneId,
    first_detected: DateTime<Utc>,
    last_updated: DateTime<Utc>,
    location: Option<Coordinates3D>,
    vital_signs: VitalSignsHistory,  // 循环缓冲区
    triage_status: TriageStatus,
    status: SurvivorStatus,
    confidence: f64,
    alert_sent: bool,  // 防止重复警报
}
```

### 2.3 分诊系统 (`triage.rs`)

**目的**: 实现 **START (Simple Triage and Rapid Treatment)** 协议，自动对幸存者进行优先级分类。

**分诊等级**:
| 等级 | 颜色 | 优先级 | 描述 |
|------|------|--------|------|
| Immediate | 红 | 1 | 生命威胁，需立即干预 |
| Delayed | 黄 | 2 | 严重但稳定，可等待治疗 |
| Minor | 绿 | 3 | 轻伤，可行走 |
| Deceased | 黑 | 4 | 无生命体征 |
| Unknown | 灰 | 5 | 数据不足 |

**分类逻辑**:
1. 检查呼吸（频率 <10 或 >30 BPM 为 Immediate）
2. 检查运动/反应性（无意识为 Immediate）
3. 组合评估确定最终分诊等级

### 2.4 警报系统 (`alert.rs`)

**目的**: 向救援团队发送优先级化的紧急通知。

**核心功能**:
- 4 级优先级（Critical/High/Medium/Low）
- 完整的生命周期管理（Pending → Acknowledged → InProgress → Resolved）
- 自动升级机制（超时未确认则升级优先级）
- 多种解决类型（Rescued/FalsePositive/Deceased/Superseded）

**升级策略**:
```rust
pub fn escalate(&mut self) {
    self.escalation_count += 1;
    self.priority = match self.priority {
        Priority::Low => Priority::Medium,
        Priority::Medium => Priority::High,
        Priority::High => Priority::Critical,
        Priority::Critical => Priority::Critical,
    };
}
```

### 2.5 扫描区域管理 (`scan_zone.rs`)

**目的**: 定义和管理监控区域的几何边界和扫描参数。

**支持的几何形状**:
- 矩形 (Rectangle)
- 圆形 (Circle)
- 多边形 (Polygon) - 使用射线投射算法判断包含关系

**扫描参数**:
- 灵敏度 (0.0-1.0)
- 最大扫描深度（米）
- 扫描分辨率（Quick/Standard/High/Maximum）
- 增强呼吸检测开关
- 心跳检测开关

### 2.6 3D 坐标系统 (`coordinates.rs`)

**目的**: 支持幸存者定位，包括深度估计和位置不确定性量化。

**核心类型**:
- `Coordinates3D`: 3D 坐标（Z 为负表示地下）
- `LocationUncertainty`: 95% 置信区间的不确定性
- `DepthEstimate`: 深度估计与瓦砾剖面
- `DebrisProfile`: 瓦砾材料特性（影响信号衰减）

**信号衰减计算**:
```rust
pub fn attenuation_factor(&self) -> f64 {
    let base = self.primary_material.attenuation_coefficient();
    let moisture_factor = self.moisture_content.attenuation_multiplier();
    let void_factor = 1.0 - (self.void_fraction * 0.3);
    base * moisture_factor * void_factor
}
```

### 2.7 生命体征 (`vital_signs.rs`)

**目的**: 封装从 CSI 数据分析得到的各类生命体征。

**检测类型**:
- **呼吸模式**: 频率、幅度、规律性、类型（正常/浅/困难/濒死/无）
- **心跳特征**: 心率、变异性、信号强度
- **运动特征**: 类型（无/粗大/精细/震颤/周期性）、强度、是否自主

**置信度计算**:
```rust
fn calculate_confidence(...) -> ConfidenceScore {
    // 呼吸权重 1.5，心跳权重 1.0，运动权重 1.0
    let mut total = 0.0;
    let mut count = 0.0;
    if let Some(b) = breathing { total += b.confidence(); count += 1.5; }
    if let Some(h) = heartbeat { total += h.confidence(); count += 1.0; }
    // ...
    ConfidenceScore::new(total / count)
}
```

### 2.8 领域事件 (`events.rs`)

**目的**: 实现事件溯源模式，记录系统中发生的所有重要业务事件。

**事件分类**:
1. **DetectionEvent**: 幸存者检测、生命体征更新、分诊变化、位置优化、信号丢失
2. **AlertEvent**: 警报生成、确认、升级、解决、取消
3. **ZoneEvent**: 区域激活、扫描完成、暂停/恢复、完成、停用
4. **SystemEvent**: 系统启动/停止、传感器连接/断开、配置变更、错误
5. **TrackingEvent**: 轨迹创建、丢失、重新识别、终止、救援确认

**事件存储接口**:
```rust
pub trait EventStore: Send + Sync {
    fn append(&self, event: DomainEvent) -> Result<(), MatError>;
    fn all(&self) -> Result<Vec<DomainEvent>, MatError>;
    fn since(&self, timestamp: DateTime<Utc>) -> Result<Vec<DomainEvent>, MatError>;
    fn for_survivor(&self, survivor_id: &SurvivorId) -> Result<Vec<DomainEvent>, MatError>;
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构关系

```
DisasterEvent (Aggregate Root)
├── DisasterEventId (UUID)
├── DisasterType (enum)
├── EventStatus (enum)
├── ScanZone[] (Entity)
│   ├── ScanZoneId (UUID)
│   ├── ZoneBounds (Rectangle/Circle/Polygon)
│   ├── ScanParameters
│   └── ZoneStatus (enum)
└── Survivor[] (Entity)
    ├── SurvivorId (UUID)
    ├── ScanZoneId (reference)
    ├── VitalSignsHistory (Value Object)
    │   └── VitalSignsReading[]
    │       ├── BreathingPattern
    │       ├── HeartbeatSignature
    │       └── MovementProfile
    ├── Coordinates3D (Value Object)
    │   └── LocationUncertainty
    └── TriageStatus (enum)

Alert (Entity)
├── AlertId (UUID)
├── SurvivorId (reference)
├── Priority (enum)
├── AlertPayload (Value Object)
│   ├── title, message
│   ├── TriageStatus
│   ├── Coordinates3D (optional)
│   └── metadata
└── AlertStatus (enum)
```

### 3.2 关键流程

#### 3.2.1 幸存者检测流程

```rust
// 1. DisasterEvent::record_detection()
pub fn record_detection(&mut self, zone_id, vitals, location) -> Result<&Survivor, MatError> {
    // 检查是否是已有幸存者（2米范围内）
    let existing_id = self.find_nearby_survivor(&location, 2.0);
    
    if let Some(existing) = existing_id {
        // 更新现有幸存者
        survivor.update_vitals(vitals);
        survivor.update_location(location);
    } else {
        // 创建新幸存者
        let survivor = Survivor::new(zone_id, vitals, location);
        self.survivors.push(survivor);
    }
}
```

#### 3.2.2 分诊计算流程

```rust
// TriageCalculator::calculate()
pub fn calculate(vitals: &VitalSignsReading) -> TriageStatus {
    // Step 1: 检查是否有生命体征
    if !vitals.has_vitals() {
        return TriageStatus::Unknown;
    }
    
    // Step 2: 评估呼吸
    let breathing_status = assess_breathing(vitals);
    // - 濒死呼吸 → Immediate
    // - 频率 <10 或 >30 → Immediate
    
    // Step 3: 评估运动/反应性
    let movement_status = assess_movement(vitals);
    // - 自主粗大运动 → Responsive
    // - 无运动 → None
    
    // Step 4: 组合评估
    combine_assessments(breathing_status, movement_status)
}
```

#### 3.2.3 警报生成流程

```rust
// AlertGenerator::generate()
pub fn generate(&self, survivor: &Survivor) -> Result<Alert, MatError> {
    // 从分诊状态映射优先级
    let priority = Priority::from_triage(survivor.triage_status());
    
    // 创建载荷
    let payload = AlertPayload::new(title, message, survivor.triage_status().clone())
        .with_action(recommended_action)
        .with_metadata("zone_id", survivor.zone_id().to_string());
    
    Ok(Alert::new(survivor.id().clone(), priority, payload))
}

// Survivor::should_alert() - 决定是否触发警报
pub fn should_alert(&self) -> bool {
    if self.alert_sent { return false; }
    
    // 仅对 Immediate 或 Delayed 分诊且置信度 >= 0.5 的幸存者发送警报
    matches!(self.triage_status, TriageStatus::Immediate | TriageStatus::Delayed)
        && self.confidence >= 0.5
}
```

### 3.3 协议与接口

#### 3.3.1 Serde 序列化支持

所有领域类型都支持可选的 Serde 序列化（通过 `api` feature）:

```rust
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
pub struct Alert { ... }
```

#### 3.3.2 与 Tracking 模块的集成

```rust
// tracking/tracker.rs
pub struct TrackedSurvivor {
    pub id: TrackId,
    pub survivor: Survivor,  // 直接使用 domain::Survivor
    pub kalman: KalmanState,
    pub fingerprint: CsiFingerprint,
    pub lifecycle: TrackLifecycle,
}
```

Tracking 模块通过 `SurvivorTracker` 聚合根管理所有轨迹，与 Domain 模块紧密协作：
- 使用 `Survivor::new()` 创建新幸存者实体
- 调用 `survivor.update_vitals()` 更新生命体征
- 调用 `survivor.update_location()` 更新位置

---

## 4. 关键代码路径与文件引用

### 4.1 核心领域文件

| 文件 | 行数 | 核心内容 |
|------|------|----------|
| `mod.rs` | 26 | 模块导出和 re-export |
| `disaster_event.rs` | 495 | 灾难事件聚合根、分诊计数 |
| `survivor.rs` | 424 | 幸存者实体、生命体征历史 |
| `alert.rs` | 459 | 警报实体、优先级、生命周期 |
| `triage.rs` | 350 | START 分诊协议实现 |
| `scan_zone.rs` | 494 | 扫描区域、几何边界 |
| `coordinates.rs` | 371 | 3D 坐标、深度估计、瓦砾剖面 |
| `vital_signs.rs` | 375 | 生命体征读数、置信度 |
| `events.rs` | 564 | 领域事件、事件存储接口 |

### 4.2 调用方代码路径

| 调用方 | 调用内容 | 用途 |
|--------|----------|------|
| `lib.rs:DisasterResponse` | `DisasterEvent`, `Survivor`, `Alert`, `ScanZone` | 主协调器 |
| `alerting/dispatcher.rs` | `Alert`, `AlertId`, `Priority` | 警报分发 |
| `alerting/generator.rs` | `Alert`, `AlertPayload`, `Survivor`, `TriageStatus` | 警报生成 |
| `api/handlers.rs` | 所有领域类型 | REST API 端点 |
| `api/dto.rs` | 领域枚举的 From/Into 转换 | DTO 转换 |
| `api/state.rs` | `DisasterEvent`, `Alert`, `EventStore` | 应用状态 |
| `tracking/tracker.rs` | `Survivor`, `SurvivorId`, `Coordinates3D`, `ScanZoneId`, `VitalSignsReading` | 轨迹跟踪 |
| `detection/pipeline.rs` | `VitalSignsReading`, `ScanZone` | 检测管道 |

### 4.3 关键代码片段

#### 4.3.1 幸存者更新时触发分诊重新计算

```rust
// survivor.rs:274-290
pub fn update_vitals(&mut self, reading: VitalSignsReading) {
    let previous_triage = self.triage_status.clone();
    self.vital_signs.add(reading.clone());
    self.confidence = self.vital_signs.average_confidence();
    self.triage_status = TriageCalculator::calculate(&reading);  // 重新计算分诊
    self.last_updated = Utc::now();

    // 记录分诊变化用于审计
    if previous_triage != self.triage_status {
        tracing::info!(...);
    }
}
```

#### 4.3.2 灾难事件中的邻近幸存者检测

```rust
// disaster_event.rs:318-327
fn find_nearby_survivor(&self, location: &Coordinates3D, radius: f64) -> Option<&SurvivorId> {
    for survivor in &self.survivors {
        if let Some(loc) = survivor.location() {
            if loc.distance_to(location) < radius {
                return Some(survivor.id());
            }
        }
    }
    None
}
```

#### 4.3.3 警报超时升级检查

```rust
// alert.rs:364-369
pub fn needs_escalation(&self, max_pending_seconds: i64) -> bool {
    if !self.is_pending() {
        return false;
    }
    self.age().num_seconds() > max_pending_seconds
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 时间戳处理（DateTime<Utc>） |
| `uuid` | 唯一标识符生成 |
| `geo` | 地理坐标（Point<f64>） |
| `serde` | 序列化支持（可选 feature） |
| `parking_lot` | 并发原语（RwLock） |
| `tracing` | 结构化日志 |

### 5.2 内部模块依赖

```
domain/
├── 被依赖方:
│   ├── lib.rs (DisasterResponse)
│   ├── alerting/ (AlertDispatcher, AlertGenerator)
│   ├── api/ (handlers, dto, state)
│   ├── tracking/ (SurvivorTracker)
│   └── detection/ (DetectionPipeline)
│
└── 依赖方:
    └── 无（领域层是最底层，不依赖其他业务模块）
```

### 5.3 Workspace 依赖

| Crate | 用途 |
|-------|------|
| `wifi-densepose-core` | 核心类型共享 |
| `wifi-densepose-signal` | 信号处理错误类型 |
| `wifi-densepose-nn` | 神经网络相关 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 数据一致性风险

**问题**: `DisasterEvent` 作为聚合根，直接暴露内部集合的可变引用：

```rust
pub fn zones_mut(&mut self) -> &mut [ScanZone] { ... }
pub fn survivors_mut(&mut self) -> &mut [Survivor] { ... }
```

**风险**: 调用方可以直接修改集合内容，绕过领域规则验证。

**建议**: 使用更严格的封装，通过领域方法进行所有修改。

#### 6.1.2 内存使用风险

**问题**: `VitalSignsHistory` 使用固定大小的循环缓冲区（默认 100 条），但在高频率检测场景下可能占用较多内存。

```rust
pub struct VitalSignsHistory {
    readings: Vec<VitalSignsReading>,
    max_history: usize,  // 默认 100
}
```

**建议**: 考虑使用压缩或采样策略减少历史数据内存占用。

#### 6.1.3 并发访问风险

**问题**: `InMemoryEventStore` 使用 `parking_lot::RwLock`，但在高并发写入场景下可能成为瓶颈。

```rust
pub struct InMemoryEventStore {
    events: parking_lot::RwLock<Vec<DomainEvent>>,
}
```

**建议**: 考虑使用无锁数据结构或分片存储。

### 6.2 边界情况

#### 6.2.1 分诊边界

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 呼吸频率恰好为 10 或 30 BPM | 正常呼吸 | 边界值可能需要更严格的处理 |
| 仅有心跳无呼吸 | 根据心跳判断 | 可能与实际医疗分诊标准不一致 |
| 信号强度极弱但存在 | 可能分类为 Unknown | 可能漏检真实幸存者 |

#### 6.2.2 位置估计边界

```rust
// coordinates.rs:49-56
pub fn depth(&self) -> f64 {
    -self.z.min(0.0)  // 仅当 z < 0 时返回深度
}

pub fn is_buried(&self) -> bool {
    self.z < 0.0
}
```

**边界**: Z 坐标恰好为 0 时，不被视为地下，这可能在地表检测场景中造成歧义。

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增强测试覆盖**
   - 添加更多边界值测试（呼吸频率恰好为 10/30 BPM）
   - 添加并发访问测试

2. **完善文档**
   - 为所有公共方法添加示例代码
   - 添加架构决策记录 (ADR)

3. **性能优化**
   - 使用 `SmallVec` 替代 `Vec` 存储小集合
   - 考虑使用 `arc-swap` 实现无锁配置更新

#### 6.3.2 中期改进

1. **持久化支持**
   - 实现基于数据库的 `EventStore`（当前仅内存实现）
   - 添加快照机制减少事件回放时间

2. **领域规则增强**
   - 添加更多业务规则验证（如：已救援幸存者不应再更新生命体征）
   - 实现领域事件处理器（Event Handler）

3. **可观测性**
   - 添加领域指标（分诊分布、检测延迟等）
   - 实现结构化日志关联

#### 6.3.3 长期改进

1. **分布式支持**
   - 考虑使用事件溯源框架（如 EventStoreDB）
   - 实现跨节点的领域事件同步

2. **机器学习集成**
   - 使用历史数据训练分诊模型
   - 实现自适应阈值调整

3. **安全加固**
   - 添加领域级别的访问控制
   - 实现审计日志完整性验证

---

## 7. 总结

Domain 模块是 `wifi-densepose-mat` 系统的核心，通过清晰的 DDD 分层实现了：

1. **清晰的领域模型**: 实体、值对象、领域事件职责分明
2. **完整的业务逻辑**: 从检测到警报的完整流程覆盖
3. **可扩展的架构**: 通过 trait 和泛型支持多种实现

主要改进方向应关注：数据一致性封装、持久化支持、以及性能优化。
