# events.rs 深度研究文档

## 场景与职责

`events.rs` 是 WiFi-DensePose MAT 系统的**领域事件 (Domain Events) 核心模块**，负责定义和管理系统中所有重要的业务事件。作为事件溯源 (Event Sourcing) 架构的基础，该模块捕获了检测、警报、区域和系统等各个方面的状态变化，支持审计追踪、事件回放和系统解耦。

该模块在整体架构中的位置：
- **所属 crate**: `wifi-densepose-mat`
- **所属模块**: `domain` (领域层)
- **架构角色**: 事件定义与事件存储接口
- **上下游关系**:
  - 上游：由 `DisasterResponse::scan_cycle()`、`Survivor::update_vitals()` 等业务逻辑触发
  - 下游：被 EventStore 持久化，供审计、回放、分析使用
  - 关联：与 `tracking/` 模块的跟踪事件紧密相关

## 功能点目的

### 1. 领域事件总枚举 (`DomainEvent`)
- **目的**: 统一封装系统中所有领域事件类型
- **分类**:
  - `Detection`: 检测相关事件（幸存者检测、生命体征更新等）
  - `Alert`: 警报相关事件（警报生成、确认、升级等）
  - `Zone`: 区域相关事件（区域激活、扫描完成等）
  - `System`: 系统级事件（启动、停止、传感器连接等）
  - `Tracking`: 跟踪相关事件（轨迹出生、丢失、重新识别等）
- **通用接口**: 所有事件支持 `timestamp()` 和 `event_type()` 方法

### 2. 检测事件 (`DetectionEvent`)
- **目的**: 捕获幸存者检测和状态变化的完整生命周期
- **事件类型**:
  - `SurvivorDetected`: 新幸存者被检测到
  - `VitalsUpdated`: 生命体征更新
  - `TriageStatusChanged`: 分诊状态变化
  - `LocationRefined`: 位置被精化
  - `SurvivorLost`: 幸存者信号丢失
  - `SurvivorRescued`: 幸存者被救援
  - `SurvivorDeceased`: 幸存者被标记为死亡
- **关联实体**: 每个事件都关联 `SurvivorId`

### 3. 警报事件 (`AlertEvent`)
- **目的**: 记录警报从生成到解决的完整生命周期
- **事件类型**:
  - `AlertGenerated`: 新警报生成
  - `AlertAcknowledged`: 警报被救援团队确认
  - `AlertEscalated`: 警报优先级升级
  - `AlertResolved`: 警报被解决
  - `AlertCancelled`: 警报被取消
- **关联实体**: 每个事件都关联 `AlertId`

### 4. 区域事件 (`ZoneEvent`)
- **目的**: 跟踪扫描区域的状态变化
- **事件类型**:
  - `ZoneActivated`: 区域被激活
  - `ZoneScanCompleted`: 区域扫描完成
  - `ZonePaused`: 区域暂停
  - `ZoneResumed`: 区域恢复
  - `ZoneCompleted`: 区域标记完成
  - `ZoneDeactivated`: 区域被停用
- **关联实体**: 每个事件都关联 `ScanZoneId`

### 5. 系统事件 (`SystemEvent`)
- **目的**: 记录系统级的重要事件
- **事件类型**:
  - `SystemStarted`: 系统启动
  - `SystemStopped`: 系统停止
  - `SensorConnected`: 传感器连接
  - `SensorDisconnected`: 传感器断开
  - `ConfigChanged`: 配置变更
  - `ErrorOccurred`: 错误发生（带严重级别）

### 6. 跟踪事件 (`TrackingEvent`)
- **目的**: 支持多目标跟踪系统的轨迹生命周期管理
- **事件类型**:
  - `TrackBorn`: 轨迹被确认（Tentative → Active）
  - `TrackLost`: 轨迹信号丢失（Active → Lost）
  - `TrackReidentified`: 丢失轨迹通过指纹重新识别
  - `TrackTerminated`: 轨迹终止（Lost → Terminated）
  - `TrackRescued`: 操作员确认幸存者被救援

### 7. 事件存储接口 (`EventStore`)
- **目的**: 定义事件持久化的抽象接口
- **核心方法**:
  - `append`: 追加事件
  - `all`: 获取所有事件
  - `since`: 获取某时间点后的事件
  - `for_survivor`: 获取特定幸存者的事件

### 8. 内存事件存储实现 (`InMemoryEventStore`)
- **目的**: 提供简单的内存事件存储实现，适用于测试和轻量级部署
- **实现**: 使用 `parking_lot::RwLock<Vec<DomainEvent>>` 保证线程安全

## 具体技术实现

### 关键数据结构

```rust
// 领域事件总枚举
pub enum DomainEvent {
    Detection(DetectionEvent),
    Alert(AlertEvent),
    Zone(ZoneEvent),
    System(SystemEvent),
    Tracking(TrackingEvent),
}

// 检测事件
pub enum DetectionEvent {
    SurvivorDetected { survivor_id, zone_id, vital_signs, location, timestamp },
    VitalsUpdated { survivor_id, previous_triage, current_triage, confidence, timestamp },
    TriageStatusChanged { survivor_id, previous, current, reason, timestamp },
    LocationRefined { survivor_id, previous, current, uncertainty_reduced, timestamp },
    SurvivorLost { survivor_id, last_detection, reason, timestamp },
    SurvivorRescued { survivor_id, rescue_team, timestamp },
    SurvivorDeceased { survivor_id, timestamp },
}

// 警报事件
pub enum AlertEvent {
    AlertGenerated { alert_id, survivor_id, priority, timestamp },
    AlertAcknowledged { alert_id, acknowledged_by, timestamp },
    AlertEscalated { alert_id, previous_priority, new_priority, reason, timestamp },
    AlertResolved { alert_id, resolution, timestamp },
    AlertCancelled { alert_id, reason, timestamp },
}

// 区域事件
pub enum ZoneEvent {
    ZoneActivated { zone_id, zone_name, timestamp },
    ZoneScanCompleted { zone_id, detections_found, scan_duration_ms, timestamp },
    ZonePaused { zone_id, reason, timestamp },
    ZoneResumed { zone_id, timestamp },
    ZoneCompleted { zone_id, total_survivors_found, timestamp },
    ZoneDeactivated { zone_id, reason, timestamp },
}

// 系统事件
pub enum SystemEvent {
    SystemStarted { version, timestamp },
    SystemStopped { reason, timestamp },
    SensorConnected { sensor_id, zone_id, timestamp },
    SensorDisconnected { sensor_id, reason, timestamp },
    ConfigChanged { setting, previous_value, new_value, timestamp },
    ErrorOccurred { error_type, message, severity, timestamp },
}

// 跟踪事件
pub enum TrackingEvent {
    TrackBorn { track_id, survivor_id, zone_id, timestamp },
    TrackLost { track_id, survivor_id, last_position, timestamp },
    TrackReidentified { track_id, survivor_id, gap_secs, fingerprint_distance, timestamp },
    TrackTerminated { track_id, survivor_id, lost_duration_secs, timestamp },
    TrackRescued { track_id, survivor_id, timestamp },
}

// 错误严重级别
pub enum ErrorSeverity {
    Warning, Error, Critical,
}

// 信号丢失原因
pub enum LostReason {
    Rescued, FalsePositive, SignalLost, ZoneDeactivated, SensorFailure, Unknown,
}
```

### 关键流程

#### 1. 事件时间戳提取
```rust
impl DomainEvent {
    pub fn timestamp(&self) -> DateTime<Utc> {
        match self {
            DomainEvent::Detection(e) => e.timestamp(),
            DomainEvent::Alert(e) => e.timestamp(),
            DomainEvent::Zone(e) => e.timestamp(),
            DomainEvent::System(e) => e.timestamp(),
            DomainEvent::Tracking(e) => e.timestamp(),
        }
    }
}
```

#### 2. 事件类型名称提取
```rust
impl DomainEvent {
    pub fn event_type(&self) -> &'static str {
        match self {
            DomainEvent::Detection(e) => e.event_type(),
            DomainEvent::Alert(e) => e.event_type(),
            // ...
        }
    }
}
```

#### 3. 幸存者事件过滤
```rust
impl EventStore for InMemoryEventStore {
    fn for_survivor(&self, survivor_id: &SurvivorId) -> Result<Vec<DomainEvent>, MatError> {
        Ok(self
            .events
            .read()
            .iter()
            .filter(|e| {
                if let DomainEvent::Detection(de) = e {
                    de.survivor_id() == survivor_id
                } else {
                    false
                }
            })
            .cloned()
            .collect())
    }
}
```

#### 4. 事件生成流程（以幸存者检测为例）
```rust
// 在 DisasterResponse::scan_cycle() 中
let _ = self.event_store.append(DomainEvent::Detection(
    DetectionEvent::SurvivorDetected {
        survivor_id: survivor.id().clone(),
        zone_id,
        vital_signs,
        location,
        timestamp: chrono::Utc::now(),
    },
));
```

## 关键代码路径与文件引用

### 当前文件内关键路径

| 行号 | 代码元素 | 说明 |
|------|----------|------|
| 11-48 | `DomainEvent` | 领域事件总枚举 |
| 50-151 | `DetectionEvent` | 检测事件定义及方法 |
| 153-169 | `LostReason` | 信号丢失原因 |
| 171-247 | `AlertEvent` | 警报事件定义及方法 |
| 249-332 | `ZoneEvent` | 区域事件定义及方法 |
| 334-417 | `SystemEvent`/`ErrorSeverity` | 系统事件及错误级别 |
| 419-480 | `TrackingEvent` | 跟踪事件定义及方法 |
| 482-545 | `EventStore`/`InMemoryEventStore` | 事件存储接口及实现 |
| 547-564 | Tests | 单元测试 |

### 外部依赖文件

| 文件路径 | 依赖内容 | 用途 |
|----------|----------|------|
| `domain/alert.rs` | `AlertId`, `Priority`, `AlertResolution` | 警报事件字段 |
| `domain/survivor.rs` | `SurvivorId` | 检测/跟踪事件字段 |
| `domain/scan_zone.rs` | `ScanZoneId` | 区域事件字段 |
| `domain/triage.rs` | `TriageStatus` | 分诊状态变更事件 |
| `domain/coordinates.rs` | `Coordinates3D` | 位置信息 |
| `domain/vital_signs.rs` | `VitalSignsReading` | 生命体征 |
| `lib.rs` | `DisasterResponse::scan_cycle()` | 主要事件生成点 |

### 调用链

```
DisasterResponse::scan_cycle() (lib.rs:451)
  → event_store.append(DomainEvent::Zone(...)) (lib.rs:485)
  → event_store.append(DomainEvent::Detection(...)) (lib.rs:504)
  → event_store.append(DomainEvent::Alert(...)) (lib.rs:522)
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 时间戳处理 |
| `serde` (optional) | 序列化支持 |
| `parking_lot` | 读写锁 (`InMemoryEventStore`) |

### 内部模块依赖

```rust
use super::{
    AlertId, Coordinates3D, Priority, ScanZoneId, SurvivorId,
    TriageStatus, VitalSignsReading, AlertResolution,
};
```

### 特征实现

- `Debug`: 所有类型的调试输出
- `Clone`: 深拷贝支持（事件不可变）
- `PartialEq`/`Eq`: 用于比较
- `Send`/`Sync`: `EventStore` 要求线程安全

## 风险、边界与改进建议

### 当前风险

1. **内存存储无限增长**
   - `InMemoryEventStore` 使用无界 Vec
   - 风险：长时间运行导致内存耗尽
   - 建议：实现事件截断或持久化存储

2. **事件查询效率**
   - `for_survivor` 和 `since` 使用线性扫描
   - 风险：大量事件时查询性能下降 O(n)
   - 建议：添加索引（按幸存者ID、时间戳）

3. **事件丢失风险**
   - `append` 返回值被 `_` 忽略
   - 风险：存储失败时事件丢失
   - 建议：添加错误处理和重试机制

4. **序列化兼容性**
   - 使用枚举变体，新增变体可能导致反序列化失败
   - 风险：版本升级时的数据兼容性
   - 建议：添加版本标记或使用扁平化结构

### 边界情况

1. **时间戳精度**
   - 使用 `chrono::Utc::now()` 生成时间戳
   - 边界：系统时钟调整可能导致事件乱序
   - 建议：考虑使用单调时钟或向量时钟

2. **事件顺序保证**
   - `InMemoryEventStore` 按追加顺序存储
   - 边界：多线程环境下事件顺序可能不一致
   - 当前：`RwLock` 保证互斥，但跨操作无原子性

3. **空事件查询**
   - `for_survivor` 可能返回空 Vec
   - 边界：需要调用方处理无事件情况

### 改进建议

1. **持久化事件存储**
   ```rust
   pub struct PersistentEventStore {
       db: sled::Db,  // 或 SQLite, PostgreSQL
       cache: InMemoryEventStore,
   }
   
   impl EventStore for PersistentEventStore {
       fn append(&self, event: DomainEvent) -> Result<(), MatError> {
           // 1. 写入持久化存储
           // 2. 更新内存缓存
           // 3. 返回结果
       }
   }
   ```

2. **事件索引优化**
   ```rust
   pub struct IndexedEventStore {
       events: RwLock<Vec<DomainEvent>>,
       by_survivor: RwLock<HashMap<SurvivorId, Vec<usize>>>,  // 幸存者ID -> 事件索引
       by_time: RwLock<BTreeMap<DateTime<Utc>, Vec<usize>>>,  // 时间 -> 事件索引
   }
   ```

3. **事件流订阅**
   ```rust
   pub trait EventSubscriber: Send + Sync {
       fn on_event(&self, event: &DomainEvent);
   }
   
   impl EventStore for ObservableEventStore {
       fn append(&self, event: DomainEvent) -> Result<(), MatError> {
           // 存储事件
           // 通知所有订阅者
           for subscriber in &self.subscribers {
               subscriber.on_event(&event);
           }
       }
   }
   ```

4. **事件快照支持**
   ```rust
   pub trait EventStore {
       // ... 现有方法
       
       fn snapshot(&self, survivor_id: &SurvivorId) -> Result<SurvivorSnapshot, MatError>;
       fn restore(&self, snapshot: &SurvivorSnapshot) -> Result<Vec<DomainEvent>, MatError>;
   }
   ```

5. **事件验证**
   ```rust
   impl DomainEvent {
       pub fn validate(&self) -> Result<(), ValidationError> {
           // 验证时间戳合理性
           // 验证字段完整性
           // 验证业务规则（如 AlertResolved 必须在 AlertGenerated 之后）
       }
   }
   ```

6. **增强测试覆盖**
   - 当前：仅测试内存存储的基本追加和查询
   - 缺失：事件序列化、并发场景、边界条件、性能测试
