# disaster_event.rs 深度研究文档

## 场景与职责

`disaster_event.rs` 是 WiFi-DensePose MAT 系统的**灾难事件聚合根 (Aggregate Root)**，负责管理整个灾难救援事件的生命周期、扫描区域、幸存者检测以及事件状态流转。作为领域驱动设计 (DDD) 中的核心聚合根，它维护了一致性边界，确保灾难事件的所有相关数据（扫描区域、幸存者、元数据）保持一致。

该模块在整体架构中的位置：
- **所属 crate**: `wifi-densepose-mat`
- **所属模块**: `domain` (领域层)
- **架构角色**: Aggregate Root（聚合根）
- **上下游关系**:
  - 上游：由 `DisasterResponse` (lib.rs) 创建和管理
  - 下游：聚合 `ScanZone`、`Survivor` 等实体
  - 依赖：使用 `geo::Point` 进行地理定位

## 功能点目的

### 1. 灾难事件身份标识 (`DisasterEventId`)
- **目的**: 为每个灾难事件提供全局唯一标识符
- **实现**: 基于 UUID v4 的 newtype 模式封装
- **特性**: 支持 Display trait 用于日志输出，支持 serde 序列化

### 2. 灾难类型分类 (`DisasterType`)
- **目的**: 分类不同类型的灾难事件，提供场景特定的默认配置
- **支持类型**:
  - `BuildingCollapse`: 建筑倒塌（爆炸、结构失效）
  - `Earthquake`: 地震
  - `Landslide`: 山体滑坡/泥石流
  - `Avalanche`: 雪崩
  - `Flood`: 洪水
  - `MineCollapse`: 矿井倒塌
  - `Industrial`: 工业事故
  - `TunnelCollapse`: 隧道倒塌
  - `Unknown`: 未知或其他

- **场景特定配置**:
  - `typical_debris_profile()`: 每种灾难类型的典型废墟剖面
  - `expected_survival_hours()`: 预期最大生存时间（用于优先级计算）

### 3. 事件状态机 (`EventStatus`)
- **目的**: 跟踪灾难事件从报告到关闭的完整生命周期
- **状态流转**:
  ```
  Initializing → Active → Suspended → SecondarySearch → Closed
                      ↗___________↗
  ```
- **状态说明**:
  - `Initializing`: 刚报告，正在设置
  - `Active`: 活跃搜索和救援
  - `Suspended`: 暂停（天气、安全原因）
  - `SecondarySearch`: 主要救援完成，进行二次搜索
  - `Closed`: 事件关闭

### 4. 灾难事件聚合根 (`DisasterEvent`)
- **目的**: 完整的灾难事件领域对象，作为一致性边界
- **核心职责**:
  - 管理扫描区域集合 (`scan_zones`)
  - 管理幸存者集合 (`survivors`)
  - 处理新检测（去重、更新或创建新幸存者）
  - 跟踪事件元数据
  - 提供分诊统计

### 5. 事件元数据 (`EventMetadata`)
- **目的**: 存储灾难事件的辅助信息
- **字段**:
  - `estimated_occupancy`: 灾难发生时区域内估计人数
  - `confirmed_rescued`: 已确认获救人数
  - `confirmed_deceased`: 已确认死亡人数
  - `weather`: 天气条件
  - `lead_agency`: 主导救援机构
  - `notes`: 审计日志笔记

### 6. 分诊统计 (`TriageCounts`)
- **目的**: 汇总幸存者的分诊状态分布
- **统计维度**: Immediate (红)、Delayed (黄)、Minor (绿)、Deceased (黑)、Unknown
- **聚合计算**: 总数、存活人数

## 具体技术实现

### 关键数据结构

```rust
// 灾难事件ID
pub struct DisasterEventId(Uuid);

// 灾难类型枚举
pub enum DisasterType {
    BuildingCollapse, Earthquake, Landslide, Avalanche,
    Flood, MineCollapse, Industrial, TunnelCollapse, Unknown,
}

// 事件状态枚举
pub enum EventStatus {
    Initializing, Active, Suspended, SecondarySearch, Closed,
}

// 灾难事件聚合根
pub struct DisasterEvent {
    id: DisasterEventId,
    event_type: DisasterType,
    start_time: DateTime<Utc>,
    location: Point<f64>,  // geo::Point (WGS84)
    description: String,
    scan_zones: Vec<ScanZone>,
    survivors: Vec<Survivor>,
    status: EventStatus,
    metadata: EventMetadata,
}

// 事件元数据
pub struct EventMetadata {
    pub estimated_occupancy: Option<u32>,
    pub confirmed_rescued: u32,
    pub confirmed_deceased: u32,
    pub weather: Option<String>,
    pub lead_agency: Option<String>,
    pub notes: Vec<String>,
}

// 分诊统计
pub struct TriageCounts {
    pub immediate: u32,
    pub delayed: u32,
    pub minor: u32,
    pub deceased: u32,
    pub unknown: u32,
}
```

### 关键算法与流程

#### 1. 典型废墟剖面生成
```rust
pub fn typical_debris_profile(&self) -> super::DebrisProfile {
    match self {
        DisasterType::BuildingCollapse => DebrisProfile {
            primary_material: DebrisMaterial::Mixed,
            void_fraction: 0.25,
            moisture_content: MoistureLevel::Dry,
            metal_content: MetalContent::Moderate,
        },
        DisasterType::Avalanche => DebrisProfile {
            primary_material: DebrisMaterial::Snow,
            void_fraction: 0.4,
            moisture_content: MoistureLevel::Wet,
            metal_content: MetalContent::None,
        },
        // ... 其他类型
    }
}
```

#### 2. 预期生存时间
```rust
pub fn expected_survival_hours(&self) -> u32 {
    match self {
        DisasterType::Avalanche => 2,        // 空气有限，低温
        DisasterType::Flood => 6,            // 溺水风险
        DisasterType::MineCollapse => 72,    // 空气供应关键
        DisasterType::BuildingCollapse => 96,
        DisasterType::Earthquake => 120,
        // ...
    }
}
```

#### 3. 幸存者检测去重逻辑
```rust
pub fn record_detection(
    &mut self,
    zone_id: ScanZoneId,
    vitals: VitalSignsReading,
    location: Option<Coordinates3D>,
) -> Result<&Survivor, MatError> {
    // 1. 检查是否可能是现有幸存者（2米范围内）
    let existing_id = if let Some(loc) = &location {
        self.find_nearby_survivor(loc, 2.0).cloned()
    } else {
        None
    };

    if let Some(existing) = existing_id {
        // 2. 更新现有幸存者
        let survivor = self.survivors.iter_mut()
            .find(|s| s.id() == &existing)
            .ok_or_else(|| MatError::Domain("Survivor not found".into()))?;
        survivor.update_vitals(vitals);
        if let Some(l) = location {
            survivor.update_location(l);
        }
        return Ok(survivor);
    }

    // 3. 创建新幸存者
    let survivor = Survivor::new(zone_id, vitals, location);
    self.survivors.push(survivor);
    Ok(self.survivors.last().expect("survivors is non-empty after push"))
}
```

#### 4. 附近幸存者查找
```rust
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

#### 5. 分诊统计聚合
```rust
pub fn triage_counts(&self) -> TriageCounts {
    let mut counts = TriageCounts::default();
    for survivor in &self.survivors {
        match survivor.triage_status() {
            TriageStatus::Immediate => counts.immediate += 1,
            TriageStatus::Delayed => counts.delayed += 1,
            TriageStatus::Minor => counts.minor += 1,
            TriageStatus::Deceased => counts.deceased += 1,
            TriageStatus::Unknown => counts.unknown += 1,
        }
    }
    counts
}
```

#### 6. 添加扫描区域自动激活
```rust
pub fn add_zone(&mut self, zone: ScanZone) {
    self.scan_zones.push(zone);
    
    // 第一个区域添加时自动激活事件
    if self.status == EventStatus::Initializing {
        self.status = EventStatus::Active;
    }
}
```

## 关键代码路径与文件引用

### 当前文件内关键路径

| 行号 | 代码元素 | 说明 |
|------|----------|------|
| 13-40 | `DisasterEventId` | 事件唯一标识符 |
| 42-132 | `DisasterType` | 灾难类型及场景配置 |
| 140-154 | `EventStatus` | 事件状态机 |
| 156-188 | `EventMetadata` | 事件元数据 |
| 189-396 | `DisasterEvent` | 聚合根实现 |
| 398-423 | `TriageCounts` | 分诊统计 |
| 425-495 | Tests | 单元测试 |

### 外部依赖文件

| 文件路径 | 依赖内容 | 用途 |
|----------|----------|------|
| `domain/scan_zone.rs` | `ScanZone`, `ScanZoneId` | 扫描区域管理 |
| `domain/survivor.rs` | `Survivor`, `SurvivorId` | 幸存者管理 |
| `domain/triage.rs` | `TriageStatus` | 分诊状态统计 |
| `domain/coordinates.rs` | `Coordinates3D` | 位置信息 |
| `domain/vital_signs.rs` | `VitalSignsReading` | 生命体征 |
| `lib.rs` | `DisasterResponse` | 主协调器 |

### 调用链

```
DisasterResponse::scan_cycle() (lib.rs:451)
  → DisasterEvent::record_detection() (disaster_event.rs:285)
    → find_nearby_survivor() (行 318)
      → Coordinates3D::distance_to() (coordinates.rs:34)
    → Survivor::update_vitals() (survivor.rs:274)
    → Survivor::new() (survivor.rs:191)
  → DisasterEvent::triage_counts() (disaster_event.rs:381)
```

## 依赖与外部交互

### 外部 crate 依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 时间戳处理 |
| `uuid` | UUID 生成 |
| `geo` | 地理坐标 (`Point<f64>`) |
| `serde` (optional) | 序列化支持 |

### 内部模块依赖

```rust
use super::{
    Survivor, SurvivorId, ScanZone, ScanZoneId,
    VitalSignsReading, Coordinates3D,
};
use crate::MatError;
```

### 特征实现

- `Debug`: 所有类型的调试输出
- `Clone`: 深拷贝支持
- `PartialEq`/`Eq`/`Hash`: 用于比较和集合
- `Display`: 用户友好的字符串表示
- `Default`: 合理默认值

## 风险、边界与改进建议

### 当前风险

1. **幸存者去重半径固定**
   - 当前硬编码 2 米作为去重阈值
   - 风险：不同场景下最优阈值不同（密集废墟可能需要更大阈值）
   - 建议：使阈值可配置，或基于定位不确定性动态计算

2. **幸存者集合线性查找**
   - `find_nearby_survivor` 和 `get_survivor` 使用线性扫描
   - 风险：大规模事件（数百幸存者）性能下降 O(n)
   - 建议：添加空间索引（如 R-tree）或 ID 哈希索引

3. **状态机验证不足**
   - 状态转换没有严格的规则验证
   - 风险：可能从 Closed 直接转到 Active
   - 建议：实现严格的状态转换矩阵

4. **时间精度**
   - `elapsed_time()` 使用 `Utc::now()` 计算
   - 风险：时钟调整可能导致负值
   - 建议：使用单调时钟或记录固定时间点

### 边界情况

1. **无位置信息的检测**
   - `record_detection` 接受 `Option<Coordinates3D>`
   - 边界：位置为 None 时无法去重，总是创建新幸存者
   - 建议：添加基于生命体征指纹的去重机制

2. **空扫描区域列表**
   - `zones()` 和 `zones_mut()` 返回空切片
   - 边界：事件可以处于 Active 状态但没有扫描区域
   - 建议：添加验证确保 Active 事件至少有一个区域

3. **元数据并发更新**
   - `metadata_mut()` 提供可变访问
   - 边界：多线程环境下可能产生数据竞争
   - 当前：通过 `DisasterResponse` 的互斥访问间接保护

### 改进建议

1. **空间索引优化**
   ```rust
   pub struct DisasterEvent {
       // ... 现有字段
       survivor_spatial_index: RTree<SurvivorPosition>,  // 添加空间索引
   }
   
   impl DisasterEvent {
       pub fn find_nearby_survivor_fast(&self, location: &Coordinates3D, radius: f64) 
           -> Option<&SurvivorId> {
           self.survivor_spatial_index.within_distance(location, radius)
       }
   }
   ```

2. **严格状态机**
   ```rust
   impl EventStatus {
       pub fn can_transition_to(&self, new_status: EventStatus) -> bool {
           match (self, new_status) {
               (Initializing, Active) => true,
               (Active, Suspended) | (Active, SecondarySearch) | (Active, Closed) => true,
               (Suspended, Active) | (Suspended, Closed) => true,
               (SecondarySearch, Closed) => true,
               _ => false,
           }
       }
   }
   ```

3. **批量操作支持**
   ```rust
   impl DisasterEvent {
       pub fn record_detections_batch(
           &mut self,
           detections: Vec<(ScanZoneId, VitalSignsReading, Option<Coordinates3D>)>
       ) -> Vec<Result<&Survivor, MatError>> {
           // 批量处理提高效率
       }
   }
   ```

4. **事件快照/持久化**
   ```rust
   impl DisasterEvent {
       pub fn snapshot(&self) -> DisasterEventSnapshot;
       pub fn restore(snapshot: DisasterEventSnapshot) -> Self;
   }
   ```

5. **增强统计功能**
   ```rust
   impl TriageCounts {
       pub fn survival_rate(&self) -> f64;
       pub fn rescue_priority_score(&self) -> f64;  // 综合评分
       pub fn time_critical_count(&self) -> u32;    // 需要立即救援的数量
   }
   ```

6. **测试覆盖增强**
   - 当前：基本创建、区域激活、检测记录、生存时间
   - 缺失：状态机转换、大规模幸存者场景、并发场景、边界条件
