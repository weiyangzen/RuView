# mod.rs 深度研究文档

## 场景与职责

`mod.rs` 是 `viewpoint` 模块的**入口点和公共接口定义文件**。作为 Rust 模块系统的标准实践，它负责：

1. **子模块声明**：声明并公开 `viewpoint` 下的四个子模块
2. **类型重导出**：将核心类型提升到模块根，简化外部调用
3. **模块文档**：提供模块级文档，说明整体架构和设计意图

### 在系统中的位置

- **所属 crate**: `wifi-densepose-ruvector`
- **模块路径**: `crate::viewpoint`
- **被依赖**: `lib.rs` 通过 `pub mod viewpoint` 公开
- **ADR 参考**: ADR-031（ViewpointFusion 架构决策记录）

---

## 功能点目的

### 1. 子模块组织

```rust
pub mod attention;
pub mod coherence;
pub mod fusion;
pub mod geometry;
```

**设计意图**：
- 按关注点分离（Separation of Concerns）组织代码
- 每个子模块负责融合流水线的一个方面

**模块职责矩阵**：

| 子模块 | 核心职责 | 主要类型 |
|--------|----------|----------|
| `attention` | 跨视角注意力机制 | `CrossViewpointAttention`, `GeometricBias` |
| `geometry` | 几何质量评估 | `GeometricDiversityIndex`, `CramerRaoBound` |
| `coherence` | 相干门控 | `CoherenceGate`, `CoherenceState` |
| `fusion` | 流水线编排 | `MultistaticArray`, `FusedEmbedding` |

### 2. 类型重导出

```rust
pub use attention::{CrossViewpointAttention, GeometricBias};
pub use coherence::{CoherenceGate, CoherenceState};
pub use fusion::{FusedEmbedding, FusionConfig, MultistaticArray, ViewpointEmbedding};
pub use geometry::{CramerRaoBound, GeometricDiversityIndex};
```

**设计意图**：
- 提供符合人体工程学的导入路径
- 外部调用者可使用 `use viewpoint::MultistaticArray` 而非 `use viewpoint::fusion::MultistaticArray`

### 3. 架构文档

**模块级文档**（行 1-16）详细说明：
- 模块整体目标：跨视角嵌入融合
- 各子模块的功能概述
- 与 ADR-031 的关联

---

## 具体技术实现

### 代码结构

```rust
//! 模块文档（行 1-16）

// 子模块声明（行 18-21）
pub mod attention;
pub mod coherence;
pub mod fusion;
pub mod geometry;

// 类型重导出（行 23-27）
pub use attention::{...};
pub use coherence::{...};
pub use fusion::{...};
pub use geometry::{...};
```

### 重导出类型清单

| 类型 | 来源模块 | 用途 |
|------|----------|------|
| `CrossViewpointAttention` | `attention` | 跨视角注意力计算 |
| `GeometricBias` | `attention` | 几何偏置参数 |
| `CoherenceGate` | `coherence` | 相干门控 |
| `CoherenceState` | `coherence` | 相干状态跟踪 |
| `FusedEmbedding` | `fusion` | 融合结果 |
| `FusionConfig` | `fusion` | 融合配置 |
| `MultistaticArray` | `fusion` | 聚合根 |
| `ViewpointEmbedding` | `fusion` | 视角嵌入 |
| `CramerRaoBound` | `geometry` | 克拉美-罗界 |
| `GeometricDiversityIndex` | `geometry` | 几何多样性指数 |

---

## 关键代码路径与文件引用

### 文件位置

| 元素 | 代码位置 |
|------|----------|
| 模块文档 | 行 1-16 |
| 子模块声明 | 行 18-21 |
| 类型重导出 | 行 23-27 |

### 文件引用关系

```
lib.rs
  └── pub mod viewpoint
        └── mod.rs
              ├── pub mod attention → attention.rs
              ├── pub mod coherence → coherence.rs
              ├── pub mod fusion → fusion.rs
              ├── pub mod geometry → geometry.rs
              └── pub use ...（类型重导出）
```

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 关系 | 说明 |
|--------|------|------|
| `attention.rs` | 子模块 | 被声明并重导出类型 |
| `coherence.rs` | 子模块 | 被声明并重导出类型 |
| `fusion.rs` | 子模块 | 被声明并重导出类型 |
| `geometry.rs` | 子模块 | 被声明并重导出类型 |

### 外部依赖

| 依赖项 | 关系 | 说明 |
|--------|------|------|
| `lib.rs` | 父模块 | 声明 `pub mod viewpoint` |
| 外部调用者 | 使用者 | 通过 `use viewpoint::...` 导入类型 |

---

## 风险、边界与改进建议

### 已知风险

1. **重导出类型与原始模块的同步风险**
   - 当子模块添加新公共类型时，需要手动更新 `mod.rs` 的重导出
   - 遗漏可能导致外部调用者无法使用符合人体工程学的导入路径

2. **文档与实现不一致风险**
   - 模块级文档（行 1-16）需要随子模块功能变化而更新
   - 过时文档会误导使用者

3. **循环依赖风险**
   - 当前子模块间通过 `use crate::viewpoint::xxx` 相互引用
   - 需要确保不形成循环依赖

### 边界条件

| 边界情况 | 说明 |
|----------|------|
| 子模块编译失败 | 会导致整个 `viewpoint` 模块无法使用 |
| 重导出名称冲突 | 两个子模块导出同名类型会导致编译错误 |
| 文档测试失败 | 模块文档中的代码示例需要保持可运行 |

### 改进建议

1. **自动化重导出检查**
   ```rust
   // 建议：添加 CI 检查确保子模块的 pub 类型都被重导出
   // 或使用宏自动生成重导出
   ```

2. **文档增强**
   ```rust
   //! # 示例
   //!
   //! ```rust
   //! use wifi_densepose_ruvector::viewpoint::{MultistaticArray, FusionConfig};
   //!
   //! let array = MultistaticArray::with_defaults(1);
   //! ```
   ```

3. **特性门控（Feature Gates）**
   ```rust
   // 建议：为不同功能添加特性开关
   #[cfg(feature = "crb")]
   pub mod geometry;
   #[cfg(feature = "crb")]
   pub use geometry::{CramerRaoBound, GeometricDiversityIndex};
   ```

4. **内部模块组织**
   ```rust
   // 建议：如果子模块增多，考虑嵌套组织
   pub mod core {
       pub use super::attention::*;
       pub use super::coherence::*;
   }
   pub mod pipeline {
       pub use super::fusion::*;
   }
   pub mod analysis {
       pub use super::geometry::*;
   }
   ```

5. **版本兼容性标记**
   ```rust
   // 建议：标记 API 稳定性
   #[stable(feature = "viewpoint_fusion", since = "2.0.0")]
   pub use fusion::MultistaticArray;
   ```

### 当前实现评估

**优点**：
- 简洁清晰，符合 Rust 惯例
- 重导出类型选择合理，覆盖主要使用场景
- 文档完整，与 ADR-031 关联明确

**可改进点**：
- 可考虑添加更多使用示例到模块文档
- 可考虑添加 `prelude` 子模块方便批量导入

```rust
// 建议：添加 prelude
pub mod prelude {
    pub use super::{
        CrossViewpointAttention, MultistaticArray, FusionConfig,
        FusedEmbedding, GeometricDiversityIndex,
    };
}
```
