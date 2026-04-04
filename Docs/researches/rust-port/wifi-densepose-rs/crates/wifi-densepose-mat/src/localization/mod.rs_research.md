# mod.rs 定位模块接口研究文档

## 场景与职责

`mod.rs` 是 WiFi-DensePose MAT 定位子系统的**模块入口与接口定义文件**，负责：

1. **模块组织**：声明三角定位、深度估计、位置融合三个子模块
2. **接口统一**：重新导出公共类型，提供简洁的对外 API
3. **功能开关**：通过条件编译控制高级功能（如 `ruvector` 特征）

该文件本身不包含实现逻辑，但作为模块的**门面（Facade）**，决定了外部代码如何与定位子系统交互。

## 功能点目的

### 1. 子模块声明
将定位功能划分为三个独立子模块：
- `triangulation`: 2D/3D 三角定位算法
- `depth`: 通过废墟的深度估计
- `fusion`: 多源位置融合

### 2. 公共接口导出
选择性导出类型，隐藏实现细节：
- 核心配置类型：`TriangulationConfig`, `DepthEstimatorConfig`
- 核心服务类型：`Triangulator`, `DepthEstimator`, `PositionFuser`, `LocalizationService`
- 高级功能：`solve_tdoa_triangulation`（需 `ruvector` 特征）

### 3. 条件编译支持
通过 `#[cfg(feature = "ruvector")]` 控制高级求解器的可用性：
- 默认启用，支持 TDoA（到达时间差）三角定位
- 禁用时可减少依赖，适用于资源受限环境

## 具体技术实现

### 模块声明

```rust
mod triangulation;  // 三角定位子模块
mod depth;          // 深度估计子模块
mod fusion;         // 位置融合子模块
```

**文件组织**：
```
localization/
├── mod.rs           # 本文件 - 模块入口
├── triangulation.rs # 三角定位实现
├── depth.rs         # 深度估计实现
└── fusion.rs        # 位置融合实现
```

### 公共接口导出

```rust
// 无条件导出 - 核心功能
pub use triangulation::{Triangulator, TriangulationConfig};
pub use depth::{DepthEstimator, DepthEstimatorConfig};
pub use fusion::{PositionFuser, LocalizationService};

// 条件导出 - 高级功能（需 ruvector 特征）
#[cfg(feature = "ruvector")]
pub use triangulation::solve_tdoa_triangulation;
```

### 特征门控设计

```rust
#[cfg(feature = "ruvector")]
```

**设计意图**：
- `ruvector` 特征启用时，包含 `ruvector-solver` 依赖
- 提供基于 Neumann 级数的高性能 TDoA 求解器
- 禁用时可减少编译时间和二进制大小

**Cargo.toml 对应配置**：
```toml
[features]
default = ["std", "api", "ruvector"]
ruvector = ["dep:ruvector-solver", "dep:ruvector-temporal-tensor"]

[dependencies]
ruvector-solver = { workspace = true, optional = true }
ruvector-temporal-tensor = { workspace = true, optional = true }
```

## 关键代码路径与文件引用

### 模块依赖图

```
localization/mod.rs
├── triangulation.rs
│   ├── Triangulator (pub)
│   ├── TriangulationConfig (pub)
│   └── solve_tdoa_triangulation (pub, cfg)
├── depth.rs
│   ├── DepthEstimator (pub)
│   └── DepthEstimatorConfig (pub)
└── fusion.rs
    ├── PositionFuser (pub)
    └── LocalizationService (pub)
```

### 外部使用点

| 文件 | 使用方式 | 说明 |
|-----|---------|------|
| `lib.rs` | `pub mod localization;` | 将定位模块公开为 crate API |
| `lib.rs` | `pub use localization::{...}` | 重导出到 crate 根 |

### 公开 API 汇总

通过 `lib.rs` 重导出后，最终用户可见的 API：

```rust
// 从 wifi_densepose_mat::localization 导入
pub use localization::{
    Triangulator, TriangulationConfig,
    DepthEstimator, DepthEstimatorConfig,
    PositionFuser, LocalizationService,
};

// 条件可用
#[cfg(feature = "ruvector")]
pub use localization::solve_tdoa_triangulation;
```

## 依赖与外部交互

### 编译时特征依赖

| 特征 | 依赖 | 影响 |
|-----|------|------|
| `ruvector` | `ruvector-solver`, `ruvector-temporal-tensor` | 启用 TDoA 求解器 |
| 默认 | 无 | 基础三角定位、深度估计、融合 |

### 模块间依赖

```
localization/
├── triangulation.rs  [无内部依赖]
├── depth.rs          [无内部依赖]
└── fusion.rs         [依赖 triangulation, depth]
    ├── use super::{Triangulator, TriangulationConfig}
    └── use super::{DepthEstimator, DepthEstimatorConfig}
```

**注意**：`fusion.rs` 通过 `super` 引用兄弟模块，这是 Rust 模块系统的标准做法。

## 风险、边界与改进建议

### 当前限制

#### 1. 模块可见性粒度较粗
**问题**：所有公共类型都直接暴露在 `localization` 命名空间下

**影响**：
- 命名空间可能变得拥挤
- 难以区分配置类型与服务类型

**建议**：
```rust
// 考虑按功能组织子模块
pub mod config {
    pub use super::triangulation::TriangulationConfig;
    pub use super::depth::DepthEstimatorConfig;
}

pub mod service {
    pub use super::triangulation::Triangulator;
    pub use super::depth::DepthEstimator;
    pub use super::fusion::{PositionFuser, LocalizationService};
}

// 使用方式
use wifi_densepose_mat::localization::config::TriangulationConfig;
use wifi_densepose_mat::localization::service::LocalizationService;
```

#### 2. 缺少模块级文档
**问题**：模块文档仅三行注释，未说明使用场景和示例

**建议**：
```rust
//! # Localization Module
//!
//! Provides 3D survivor localization capabilities:
//!
//! ## Quick Start
//!
//! ```rust
//! use wifi_densepose_mat::localization::LocalizationService;
//!
//! let service = LocalizationService::new();
//! let position = service.estimate_position(&vitals, &zone);
//! ```
//!
//! ## Features
//!
//! - `ruvector`: Enable high-performance TDoA solver (enabled by default)
```

#### 3. 条件编译功能单一
**问题**：仅 `solve_tdoa_triangulation` 使用条件编译

**建议扩展**：
```rust
// 可考虑添加更多条件功能
#[cfg(feature = "async")]
pub use fusion::AsyncLocalizationService;

#[cfg(feature = "gpu")]
pub use triangulation::GpuAcceleratedTriangulator;

#[cfg(all(test, feature = "mock"))]
pub use depth::MockDepthEstimator;
```

### 改进方向

1. **添加模块级预lude**：
   ```rust
   pub mod prelude {
       pub use super::{LocalizationService, PositionFuser};
   }
   ```

2. **版本兼容性标记**：
   ```rust
   #[doc(alias = "Locator")]  // 搜索别名
   pub use triangulation::Triangulator;
   
   #[deprecated(since = "0.4.0", note = "Use LocalizationService instead")]
   pub use fusion::PositionFuser;
   ```

3. **重新导出策略文档**：
   在模块文档中说明为什么某些类型被重新导出，而其他类型没有。
