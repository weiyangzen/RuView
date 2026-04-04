# mod.rs 深度研究文档

## 场景与职责

`mod.rs` 是 WiFi-Densepose-MAT crate 中 `domain` 模块的**模块入口和统一导出文件**。作为领域层 (Domain Layer) 的门面，它负责组织和暴露领域层的所有子模块，遵循 Rust 的模块系统和领域驱动设计 (DDD) 的分层架构原则。

该文件在整体架构中的位置：
- **所属 crate**: `wifi-densepose-mat`
- **所属模块**: `domain` (领域层)
- **架构角色**: 模块组织者和统一导出点
- **上下游关系**:
  - 上游：被 `lib.rs` 导入 (`pub mod domain`)
  - 下游：聚合所有领域子模块的具体实现

## 功能点目的

### 1. 模块声明 (`pub mod`)
- **目的**: 声明并公开领域层的所有子模块
- **包含模块**:
  - `alert`: 警报类型和优先级管理
  - `coordinates`: 3D 坐标系统和位置不确定性
  - `disaster_event`: 灾难事件聚合根
  - `events`: 领域事件定义和事件存储
  - `scan_zone`: 扫描区域定义和管理
  - `survivor`: 幸存者实体
  - `triage`: 分诊分类 (START 协议)
  - `vital_signs`: 生命体征值对象

### 2. 统一导出 (`pub use`)
- **目的**: 将所有子模块的公共类型统一导出，简化外部使用
- **导出策略**: 使用 `pub use module::*` 通配符导出，使外部可以直接通过 `domain::TypeName` 访问

### 3. 文档说明
- **目的**: 描述领域层的设计原则和架构概念
- **DDD 概念**:
  - **Entities**: 有身份标识的对象 (Survivor, DisasterEvent, ScanZone)
  - **Value Objects**: 无身份标识的不可变对象 (VitalSignsReading, Coordinates3D)
  - **Domain Events**: 捕获领域重要性的事件
  - **Aggregates**: 一致性边界 (DisasterEvent 是聚合根)

## 具体技术实现

### 模块结构

```rust
// 模块声明
pub mod alert;
pub mod coordinates;
pub mod disaster_event;
pub mod events;
pub mod scan_zone;
pub mod survivor;
pub mod triage;
pub mod vital_signs;

// 统一导出
pub use alert::*;
pub use coordinates::*;
pub use disaster_event::*;
pub use events::*;
pub use scan_zone::*;
pub use survivor::*;
pub use triage::*;
pub use vital_signs::*;
```

### DDD 架构映射

| DDD 概念 | 对应模块 | 核心类型 |
|----------|----------|----------|
| Entity | `survivor.rs` | `Survivor`, `SurvivorId` |
| Entity | `disaster_event.rs` | `DisasterEvent`, `DisasterEventId` |
| Entity | `scan_zone.rs` | `ScanZone`, `ScanZoneId` |
| Entity | `alert.rs` | `Alert`, `AlertId` |
| Value Object | `vital_signs.rs` | `VitalSignsReading`, `BreathingPattern` |
| Value Object | `coordinates.rs` | `Coordinates3D`, `LocationUncertainty` |
| Value Object | `triage.rs` | `TriageStatus` |
| Domain Event | `events.rs` | `DomainEvent`, `DetectionEvent`, `AlertEvent` |
| Aggregate Root | `disaster_event.rs` | `DisasterEvent` |

## 关键代码路径与文件引用

### 当前文件结构

| 行号 | 内容 | 说明 |
|------|------|------|
| 1-8 | 模块文档注释 | DDD 设计原则说明 |
| 9-16 | `pub mod` 声明 | 子模块公开声明 |
| 18-26 | `pub use` 导出 | 统一类型导出 |

### 子模块文件路径

| 模块名 | 文件路径 | 大小 | 主要职责 |
|--------|----------|------|----------|
| alert | `domain/alert.rs` | ~12.7KB | 警报类型、优先级、生命周期 |
| coordinates | `domain/coordinates.rs` | ~11.2KB | 3D坐标、不确定性、废墟剖面 |
| disaster_event | `domain/disaster_event.rs` | ~14.5KB | 灾难事件聚合根 |
| events | `domain/events.rs` | ~17KB | 领域事件定义、事件存储 |
| scan_zone | `domain/scan_zone.rs` | ~13.6KB | 扫描区域定义 |
| survivor | `domain/survivor.rs` | ~11.8KB | 幸存者实体 |
| triage | `domain/triage.rs` | ~11.8KB | START分诊协议 |
| vital_signs | `domain/vital_signs.rs` | ~13.7KB | 生命体征值对象 |

### 外部引用关系

```
lib.rs
  └── pub mod domain
        └── mod.rs (本文件)
              ├── alert.rs ───────┐
              ├── coordinates.rs ─┤
              ├── disaster_event.rs┤
              ├── events.rs ──────┤──→ 被 lib.rs 通过 domain::Type 引用
              ├── scan_zone.rs ───┤
              ├── survivor.rs ────┤
              ├── triage.rs ──────┤
              └── vital_signs.rs ─┘
```

## 依赖与外部交互

### 无直接外部依赖

本文件作为纯模块组织文件，没有直接的 `use` 语句。所有依赖关系通过子模块各自的导入处理。

### 间接依赖传递

通过 `pub use` 导出，以下外部 crate 的类型被间接暴露：

| Crate | 通过模块 | 暴露类型 |
|-------|----------|----------|
| `chrono` | events, survivor, alert | `DateTime<Utc>` |
| `uuid` | survivor, alert, disaster_event, scan_zone | `Uuid` (封装后) |
| `geo` | disaster_event | `Point<f64>` |
| `serde` | 所有模块 | 序列化派生 |

## 风险、边界与改进建议

### 当前风险

1. **通配符导出可能暴露内部类型**
   - 使用 `pub use module::*` 可能意外导出模块内部类型
   - 风险：API 表面不可控，可能暴露实现细节
   - 建议：显式列出要导出的类型

2. **模块加载顺序依赖**
   - 子模块间存在相互依赖（如 events 依赖 alert 中的类型）
   - 风险：Rust 的模块加载顺序可能导致编译问题
   - 当前：Rust 的模块系统处理此问题，但需要注意循环依赖

3. **文档分散**
   - 模块级文档在 mod.rs，但详细实现在各子文件
   - 风险：开发者可能遗漏重要文档
   - 建议：在 mod.rs 添加更多跨模块架构说明

### 边界情况

1. **空模块导出**
   - 如果子模块没有公共类型，`pub use module::*` 不产生效果
   - 边界：无实际影响

2. **命名冲突**
   - 多个模块可能定义同名类型
   - 当前：无冲突，各模块类型命名空间隔离良好

### 改进建议

1. **显式导出替代通配符**
   ```rust
   // 当前
   pub use alert::*;
   
   // 建议
   pub use alert::{Alert, AlertId, AlertPayload, Priority, AlertStatus};
   ```

2. **添加模块特性门控**
   ```rust
   #[cfg(feature = "full-domain")]
   pub mod ml;
   
   #[cfg(feature = "events")]
   pub mod events;
   ```

3. **添加架构图文档**
   ```rust
   //! ## Domain Architecture
   //!
   //! ```text
   //! ┌─────────────────────────────────────────┐
   //! │           DisasterEvent (Aggregate)     │
   //! │  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
   //! │  │Survivor │  │ScanZone │  │  Alert  │  │
   //! │  └────┬────┘  └────┬────┘  └────┬────┘  │
   //! │       └────────────┴────────────┘       │
   //! │              Domain Events              │
   //! └─────────────────────────────────────────┘
   //! ```
   ```

4. **添加模块版本信息**
   ```rust
   /// Domain module version for API compatibility
   pub const DOMAIN_VERSION: &str = "1.0.0";
   ```

5. **预lude 模块**
   ```rust
   /// Common types for domain operations
   pub mod prelude {
       pub use super::{SurvivorId, DisasterEventId, ScanZoneId, AlertId};
       pub use super::{TriageStatus, Coordinates3D, VitalSignsReading};
   }
   ```
