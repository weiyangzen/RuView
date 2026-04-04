# lib.rs 研究文档

## 场景与职责

`lib.rs` 是 `ruv-neural-graph` crate 的库入口文件，负责模块组织和公共接口导出。该 crate 是 rUv Neural 系统的脑连接图构建与分析组件，提供从神经信号到图结构的完整转换能力，以及丰富的图论指标计算功能。

**核心职责：**
1. 声明并导出 crate 的所有公共模块
2. 提供统一的公共 API 接口
3. 组织模块间的依赖关系
4. 作为文档入口，描述 crate 整体架构

## 功能点目的

### 1. 模块声明
声明六个核心模块：
- `atlas`: 脑图谱定义（Desikan-Killiany 68 区域）
- `constructor`: 图构建（矩阵/时间序列 → 脑图）
- `petgraph_bridge`: 与 petgraph 库的互操作
- `metrics`: 图论指标计算（效率、聚类、中心性等）
- `spectral`: 谱图理论（Laplacian、Fiedler 值）
- `dynamics`: 时序拓扑追踪与状态转换检测

### 2. 公共接口导出
从各模块选择性导出核心类型和函数：
- `atlas`: `load_atlas`, `AtlasType`
- `constructor`: `BrainGraphConstructor`
- `dynamics`: `TopologyTracker`
- `metrics`: 8 个图论指标函数
- `petgraph_bridge`: `from_petgraph`, `to_petgraph`
- `spectral`: 4 个谱分析函数

## 具体技术实现

### 模块组织

```rust
// 模块声明
pub mod atlas;
pub mod constructor;
pub mod dynamics;
pub mod metrics;
pub mod petgraph_bridge;
pub mod spectral;

// 选择性导出
pub use atlas::{load_atlas, AtlasType};
pub use constructor::BrainGraphConstructor;
pub use dynamics::TopologyTracker;
pub use metrics::{
    betweenness_centrality, clustering_coefficient, degree_distribution, global_efficiency,
    graph_density, local_efficiency, modularity, node_degree, small_world_index,
};
pub use petgraph_bridge::{from_petgraph, to_petgraph};
pub use spectral::{fiedler_value, graph_laplacian, normalized_laplacian, spectral_gap};
```

### 架构层次

```
ruv-neural-graph
├── atlas (数据层)
│   └── 脑图谱定义与加载
├── constructor (构建层)
│   └── 信号/矩阵 → 脑图转换
├── metrics (分析层)
│   └── 图论指标计算
├── spectral (分析层)
│   └── 谱图理论分析
├── dynamics (时序层)
│   └── 拓扑演化追踪
└── petgraph_bridge (互操作层)
    └── 与 petgraph 生态集成
```

## 关键代码路径与文件引用

### 模块文件映射
- `atlas` → `src/atlas.rs` (299 行)
- `constructor` → `src/constructor.rs` (300 行)
- `dynamics` → `src/dynamics.rs` (262 行)
- `metrics` → `src/metrics.rs` (517 行)
- `petgraph_bridge` → `src/petgraph_bridge.rs` (161 行)
- `spectral` → `src/spectral.rs` (317 行)

### 关键代码位置
- 行 1-15: 模块级文档注释
- 行 16-21: 模块声明
- 行 23-31: 公共接口导出

## 依赖与外部交互

### 上游依赖（外部 crate）
- `ruv-neural-core`: 提供基础类型和 trait
  - `brain::{Atlas, BrainRegion, Hemisphere, Lobe, Parcellation}`
  - `graph::{BrainEdge, BrainGraph, BrainGraphSequence, ConnectivityMetric}`
  - `signal::{FrequencyBand, MultiChannelTimeSeries}`
  - `traits::GraphConstructor`
  - `error::{Result, RuvNeuralError}`
- `ruv-neural-signal`: 信号处理（通过 workspace 依赖声明）
- `petgraph`: 图算法库（通过 petgraph_bridge 使用）
- `ndarray`: 数值计算
- `serde`: 序列化支持

### 下游调用方
- 其他 rUv Neural crates
- 外部应用通过 `ruv_neural_graph::*` 使用本 crate

### Cargo.toml 依赖
```toml
[dependencies]
ruv-neural-core = { workspace = true }
ruv-neural-signal = { workspace = true }
petgraph = { workspace = true }
ndarray = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
tracing = { workspace = true }
num-traits = { workspace = true }
```

## 风险、边界与改进建议

### 当前限制

1. **模块粒度**: 所有模块平级组织，未按功能分组
2. **导出粒度**: 部分模块内部功能未完全导出（如 `metrics` 中的辅助函数）
3. **文档覆盖**: 模块级文档较简略，缺少使用示例
4. **特性门控**: 未使用 `cfg` 条件编译，所有功能强制启用

### 边界条件

1. **编译依赖**: 所有模块编译时强依赖 `ruv-neural-core`
2. **运行时依赖**: `petgraph` 功能仅在调用 bridge 函数时实际使用
3. **版本兼容性**: 通过 workspace 统一管理版本

### 改进建议

1. **特性门控**
   ```toml
   [features]
   default = ["atlas", "metrics"]
   atlas = []
   spectral = ["ndarray/linalg"]
   dynamics = ["metrics", "spectral"]
   petgraph = ["dep:petgraph"]
   ```

2. **预lude 模块**
   ```rust
   pub mod prelude {
       pub use crate::{BrainGraphConstructor, TopologyTracker};
       pub use crate::metrics::*;
       pub use crate::atlas::{AtlasType, load_atlas};
   }
   ```

3. **重导出优化**
   ```rust
   // 重导出 core 类型，避免用户直接依赖 core
   pub use ruv_neural_core::graph::{BrainGraph, BrainEdge, BrainGraphSequence};
   pub use ruv_neural_core::signal::FrequencyBand;
   ```

4. **文档示例**
   ```rust
   //! # 快速开始
   //!
   //! ```
   //! use ruv_neural_graph::{BrainGraphConstructor, AtlasType, load_atlas};
   //! use ruv_neural_core::signal::MultiChannelTimeSeries;
   //!
   //! let constructor = BrainGraphConstructor::new(
   //!     AtlasType::DesikanKilliany,
   //!     ConnectivityMetric::PhaseLockingValue,
   //!     FrequencyBand::Alpha,
   //! );
   //! ```
   ```

5. **版本声明**
   ```rust
   #![doc(html_root_url = "https://docs.rs/ruv-neural-graph/0.1.0")]
   #![warn(missing_docs)]
   #![warn(missing_debug_implementations)]
   ```

6. **模块可见性优化**
   ```rust
   // 内部实现细节设为 pub(crate)
   pub(crate) mod utils;
   
   // 仅导出必要类型
   mod atlas;
   pub use atlas::{load_atlas, AtlasType, Parcellation};
   ```
