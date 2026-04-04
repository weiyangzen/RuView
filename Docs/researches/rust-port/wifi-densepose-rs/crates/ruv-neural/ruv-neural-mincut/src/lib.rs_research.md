# lib.rs 深入研究

## 场景与职责

`lib.rs` 是 `ruv-neural-mincut` crate 的库入口文件，承担模块组织和公共 API 导出的核心职责。作为整个 crate 的 facade，它定义了外部使用者可见的所有功能接口。

### 核心职责

1. **模块声明**：声明 crate 内的所有子模块
2. **公共 API 导出**：通过 `pub use` 重新导出核心类型和函数，提供统一访问入口
3. **文档组织**：提供 crate 级别的文档说明，包括算法概述和使用指南
4. **依赖聚合**：聚合来自 `ruv-neural-core` 的公共类型，减少使用者的依赖管理负担

### 架构定位

```
┌─────────────────────────────────────────────────────────────┐
│                    ruv-neural-mincut                        │
│                      (lib.rs - facade)                      │
├─────────────┬─────────────┬─────────────┬───────────────────┤
│ stoer_wagner│ normalized  │  spectral   │     dynamic       │
│   (全局最小割) │  (归一化割)  │   (谱方法)   │   (动态追踪)       │
├─────────────┼─────────────┼─────────────┼───────────────────┤
│  multiway   │  coherence  │  benchmark  │                   │
│  (多路分割)   │  (相干性检测) │   (基准测试)  │                   │
└─────────────┴─────────────┴─────────────┴───────────────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ ruv-neural-core │
                  │  (核心数据类型)  │
                  └─────────────────┘
```

## 功能点目的

### 1. Crate 文档（模块级注释）

**文档内容结构**：
- **标题和简介**：说明 crate 用途（动态最小割分析）
- **算法清单**：列出支持的四种核心算法
- **动态分析功能**：介绍时序分析能力

**算法说明表**：

| 算法 | 时间复杂度 | 适用场景 |
|------|-----------|----------|
| Stoer-Wagner | O(V³) | 全局最小割，精确解 |
| Normalized Cut | O(V³)（谱分解） | 平衡分割，图像/网络分割 |
| Multiway Cut | O(k·V³) | K 模块检测 |
| Spectral Cut | O(V³) | 谱聚类，Cheeger 边界分析 |

### 2. 模块声明

```rust
pub mod benchmark;    // 性能基准测试
pub mod coherence;    // 神经相干性检测
pub mod dynamic;      // 动态最小割追踪
pub mod multiway;     // 多路图分割
pub mod normalized;   // 归一化割（Shi-Malik）
pub mod spectral_cut; // 谱方法（Fiedler 向量）
pub mod stoer_wagner; // Stoer-Wagner 算法
```

**设计决策**：
- 所有模块均为 `pub`，允许用户直接访问子模块
- 模块命名使用 snake_case，符合 Rust 规范

### 3. 主要公共 API 导出

**第一类：核心算法函数**
```rust
pub use stoer_wagner::stoer_wagner_mincut;           // 全局最小割
pub use normalized::normalized_cut;                  // 归一化割
pub use multiway::{detect_modules, multiway_cut};    // 多路分割
pub use spectral_cut::{cheeger_bound, cheeger_constant, spectral_bisection}; // 谱方法
```

**第二类：动态分析类型**
```rust
pub use coherence::{CoherenceDetector, CoherenceEvent, CoherenceEventType};  // 相干性检测
pub use dynamic::{DynamicMincutTracker, TopologyTransition, TransitionDirection}; // 动态追踪
```

**第三类：核心数据类型（来自 ruv-neural-core）**
```rust
pub use ruv_neural_core::graph::{BrainGraph, BrainGraphSequence};  // 图类型
pub use ruv_neural_core::topology::{MincutResult, MultiPartition}; // 结果类型
pub use ruv_neural_core::{Result, RuvNeuralError};                 // 错误处理
```

### 4. API 设计模式

**分层导出策略**：
- **直接使用层**：通过 `pub use` 将常用类型提升到 crate 根
- **深度访问层**：通过模块路径访问专业功能（如 `crate::benchmark::run_benchmark_suite`）
- **依赖透明层**：重新导出 `ruv-neural-core` 类型，使用者无需直接依赖核心 crate

## 具体技术实现

### 重新导出模式

```rust
// 模式 1：直接重新导出函数
pub use stoer_wagner::stoer_wagner_mincut;

// 模式 2：批量重新导出模块内容
pub use coherence::{CoherenceDetector, CoherenceEvent, CoherenceEventType};

// 模式 3：重新导出外部 crate 类型
pub use ruv_neural_core::graph::{BrainGraph, BrainGraphSequence};
```

### 模块可见性设计

| 项目 | 可见性 | 理由 |
|------|--------|------|
| 模块本身 | `pub` | 允许深度访问 |
| 核心算法 | `pub use` | 常用功能快捷访问 |
| 辅助函数 | 模块内 `pub` | 通过模块路径访问 |
| 测试模块 | `#[cfg(test)]` | 仅测试时编译 |

## 关键代码路径与文件引用

### 模块文件映射

| 模块名 | 文件路径 | 功能 |
|--------|----------|------|
| `benchmark` | `src/benchmark.rs` | 性能测试 |
| `coherence` | `src/coherence.rs` | 相干性事件检测 |
| `dynamic` | `src/dynamic.rs` | 动态追踪 |
| `multiway` | `src/multiway.rs` | 多路分割 |
| `normalized` | `src/normalized.rs` | 归一化割 |
| `spectral_cut` | `src/spectral_cut.rs` | 谱方法 |
| `stoer_wagner` | `src/stoer_wagner.rs` | Stoer-Wagner |

### 依赖关系图

```
lib.rs (facade)
    ├── stoer_wagner ─────┐
    ├── normalized ───────┤
    ├── spectral_cut ─────┼──► ruv-neural-core
    ├── multiway ─────────┤      ├── graph::{BrainGraph, BrainGraphSequence}
    │       └── normalized─┤      ├── topology::{MincutResult, MultiPartition}
    ├── dynamic ──────────┤      └── {Result, RuvNeuralError}
    │       └── stoer_wagner
    ├── coherence ────────┤
    │       └── dynamic ───┘
    └── benchmark
            ├── stoer_wagner
            └── normalized
```

## 依赖与外部交互

### 直接依赖
- **ruv-neural-core**: 唯一的外部 crate 依赖，提供核心数据类型

### 间接依赖（通过 ruv-neural-core）
- **serde**: 序列化支持
- **thiserror**: 错误处理

### 标准库
- 无直接标准库依赖（通过子模块间接使用）

## 风险、边界与改进建议

### 当前风险

1. **API 稳定性**
   - 当前为早期版本，公共 API 可能频繁变化
   - 建议：遵循语义化版本控制，重大变更时升级主版本号

2. **文档覆盖**
   - lib.rs 文档较简略，缺少使用示例
   - 建议：添加 `# Examples` 章节和代码示例

3. **功能标志缺失**
   - 所有算法强制编译，无法选择子集
   - 建议：添加 feature flags（如 `stoer-wagner`, `spectral` 等）

### 边界条件

| 边界 | 当前处理 | 建议 |
|------|----------|------|
| 空 crate 使用 | 正常 | 添加 `# Panics` 文档 |
| 模块重名 | 编译器处理 | 确保模块名唯一性 |

### 改进建议

1. **增强文档**
   ```rust
   //! ## 使用示例
   //!
   //! ```rust
   //! use ruv_neural_mincut::{stoer_wagner_mincut, BrainGraph};
   //!
   //! let graph = BrainGraph { ... };
   //! let result = stoer_wagner_mincut(&graph).unwrap();
   //! println!("最小割值: {}", result.cut_value);
   //! ```
   ```

2. **Feature Flags**
   ```toml
   # Cargo.toml
   [features]
   default = ["stoer-wagner", "normalized"]
   stoer-wagner = []
   normalized = ["spectral"]
   spectral = []
   multiway = ["normalized"]
   dynamic = ["stoer-wagner"]
   coherence = ["dynamic"]
   benchmark = ["stoer-wagner", "normalized"]
   ```

3. **版本兼容性声明**
   ```rust
   //! ## 版本兼容性
   //!
   //! - v0.1.x: 初始版本，API 可能变化
   //! - 计划 v0.2: 稳定核心 API
   ```

4. **性能提示**
   ```rust
   //! ## 性能注意事项
   //!
   //! - Stoer-Wagner: O(V³)，适合 V < 1000
   //! - 对于大图，考虑使用 `sublinear` feature 的近似算法
   ```

5. **模块重导出优化**
   ```rust
   // 考虑添加 prelude 模块
   pub mod prelude {
       pub use crate::{stoer_wagner_mincut, normalized_cut, CoherenceDetector};
       pub use ruv_neural_core::{BrainGraph, MincutResult};
   }
   ```
