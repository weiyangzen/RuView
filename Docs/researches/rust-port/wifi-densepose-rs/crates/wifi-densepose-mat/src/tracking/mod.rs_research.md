# mod.rs 深度研究文档

## 场景与职责

`mod.rs` 是 `tracking` 模块的入口文件，负责组织和导出跟踪子系统的所有公共组件。作为模块的根节点，它提供了统一的公共API接口，隐藏内部实现细节，使外部使用者能够以简洁的方式访问跟踪功能。

**核心职责：**
1. 声明并组织四个子模块：kalman、fingerprint、lifecycle、tracker
2. 重新导出（re-export）公共类型，提供统一入口
3. 提供模块级文档和示例代码
4. 定义模块的公共接口边界

---

## 功能点目的

### 1. 模块组织

```rust
pub mod kalman;       // 卡尔曼滤波器（位置估计）
pub mod fingerprint;  // 生物特征指纹（重识别）
pub mod lifecycle;    // 生命周期状态机
pub mod tracker;      // 跟踪器聚合根
```

**设计 rationale：**
- 所有子模块均为 `pub`，允许外部直接访问（灵活性优先）
- 同时通过 `pub use` 在模块根提供快捷访问
- 符合 Rust 的模块系统最佳实践

### 2. 公共接口导出

```rust
pub use kalman::KalmanState;
pub use fingerprint::CsiFingerprint;
pub use lifecycle::{TrackState, TrackLifecycle, TrackerConfig};
pub use tracker::{
    TrackId, TrackedSurvivor, SurvivorTracker,
    DetectionObservation, AssociationResult,
};
```

**导出类型分类：**

| 类别 | 导出类型 | 用途 |
|------|---------|------|
| 核心算法 | `KalmanState` | 位置滤波 |
| 核心算法 | `CsiFingerprint` | 生物识别 |
| 状态管理 | `TrackState`, `TrackLifecycle` | 生命周期 |
| 配置 | `TrackerConfig` | 参数配置 |
| 聚合根 | `SurvivorTracker` | 主入口 |
| 领域对象 | `TrackId`, `TrackedSurvivor` | 实体标识 |
| 数据传输 | `DetectionObservation` | 观测输入 |
| 结果 | `AssociationResult` | 更新结果 |

### 3. 文档与示例

模块文档提供了：
- 架构概览：四个协作组件的关系
- 使用示例：基本初始化与调用模式
- 代码示例：可运行的Rust代码片段

---

## 具体技术实现

### 模块结构图

```
tracking/
├── mod.rs (本文件)
│   ├── 模块声明
│   ├── 公共导出
│   └── 文档注释
│
├── kalman.rs
│   └── KalmanState (6维恒定速度滤波器)
│
├── fingerprint.rs
│   └── CsiFingerprint (生物特征指纹)
│
├── lifecycle.rs
│   ├── TrackState (状态枚举)
│   ├── TrackLifecycle (状态机控制器)
│   └── TrackerConfig (配置)
│
└── tracker.rs
    ├── TrackId (UUID包装)
    ├── DetectionObservation (观测DTO)
    ├── AssociationResult (结果DTO)
    ├── TrackedSurvivor (聚合实体)
    └── SurvivorTracker (聚合根)
```

### 依赖关系

```
SurvivorTracker (tracker.rs)
    ├── KalmanState ← kalman.rs
    ├── CsiFingerprint ← fingerprint.rs
    └── TrackLifecycle ← lifecycle.rs
        └── TrackerConfig ← lifecycle.rs
```

---

## 关键代码路径与文件引用

### 外部使用方式

**方式1：通过模块根导入（推荐）**
```rust
use wifi_densepose_mat::tracking::{
    SurvivorTracker, TrackerConfig, DetectionObservation
};

let mut tracker = SurvivorTracker::with_defaults();
```

**方式2：直接访问子模块（灵活）**
```rust
use wifi_densepose_mat::tracking::kalman::KalmanState;
use wifi_densepose_mat::tracking::fingerprint::CsiFingerprint;
```

### 被调用方

模块在以下场景被使用：

```rust
// 1. CLI工具初始化跟踪器
// crates/wifi-densepose-cli/src/mat.rs
use wifi_densepose_mat::tracking::SurvivorTracker;

// 2. API层创建观测
// crates/wifi-densepose-mat/src/api/dto.rs
use wifi_densepose_mat::tracking::DetectionObservation;

// 3. 测试直接使用子模块
// crates/wifi-densepose-mat/src/tracking/*.rs
use super::*;  // 通过mod.rs的导出
```

---

## 依赖与外部交互

### 编译依赖

**内部依赖：**
- `domain` 模块：Survivor, Coordinates3D, VitalSignsReading, ScanZoneId
- `uuid` crate：TrackId 使用 UUID v4
- `std::time`：Instant 用于生命周期计时

**Cargo.toml 依赖（间接）：**
```toml
[dependencies]
uuid = { version = "1.0", features = ["v4"] }
```

### 运行时数据流

```
外部系统（CLI/API）
    │
    ▼
tracking::SurvivorTracker
    │
    ├──► kalman::KalmanState ──► 位置估计
    ├──► fingerprint::CsiFingerprint ──► 重识别
    └──► lifecycle::TrackLifecycle ──► 状态管理
```

---

## 风险、边界与改进建议

### 已知风险

**1. 模块可见性过于开放**
- **风险**：所有子模块均为 `pub`，内部实现细节暴露
- **当前状态**：kalman/fingerprint/lifecycle 的实现细节可被外部直接访问
- **潜在问题**：未来重构可能破坏外部依赖

**2. 缺少模块级预lude**
- **风险**：常用类型需要多个 import 语句
- **当前状态**：用户需要显式导入每个类型

### 改进建议

**1. 限制内部模块可见性（中优先级）**
```rust
// 当前
pub mod kalman;

// 建议：仅导出公共类型，隐藏模块结构
mod kalman;
pub use kalman::KalmanState;

// 如果用户需要内部访问，提供feature gate
#[cfg(feature = "internal")]
pub mod kalman;
```

**2. 添加prelude模块（低优先级）**
```rust
// tracking/prelude.rs
pub use super::{
    SurvivorTracker, TrackerConfig, DetectionObservation,
    TrackId, AssociationResult,
};

// 使用方式
use wifi_densepose_mat::tracking::prelude::*;
```

**3. 增强文档（低优先级）**
```rust
//! # 跟踪模块
//!
//! ## 架构
//! ```text
//! [观测输入] → [SurvivorTracker] → [结果输出]
//!                │
//!    ┌───────────┼───────────┐
//!    ▼           ▼           ▼
//! [Kalman]   [Fingerprint] [Lifecycle]
//! ```
//!
//! ## 快速开始
//! ```rust
//! use wifi_densepose_mat::tracking::{SurvivorTracker, TrackerConfig};
//!
//! let config = TrackerConfig::default();
//! let tracker = SurvivorTracker::new(config);
//! ```
```

### 性能特征

本文件为纯声明性代码，无运行时开销：
- 无函数实现
- 无静态初始化
- 编译时仅影响模块解析

### 测试覆盖

本文件无需直接测试，但应验证：
- 所有公共导出类型可正常导入
- 文档中的示例代码可编译运行
