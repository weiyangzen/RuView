# lib.rs 研究报告

## 场景与职责

`lib.rs` 是 `ruv-neural-viz` crate 的库入口文件，承担以下核心职责：

1. **模块组织**：声明并导出所有子模块（animation、ascii、colormap、export、layout）
2. **公共 API 暴露**：通过 `pub use` 将关键类型提升到 crate 根级别
3. **文档说明**：提供 crate 级别的概述和使用指南
4. **功能开关**：与 Cargo.toml 中的 features 配合（如 `ascii` feature）

该 crate 是 `ruv-neural` 工作空间的可视化层，为脑网络拓扑分析提供多格式输出和渲染能力。

## 功能点目的

### 1. 模块声明

```rust
pub mod animation;   // 时序动画帧生成
pub mod ascii;       // 终端 ASCII 渲染
pub mod colormap;    // 颜色映射
pub mod export;      // 多格式数据导出
pub mod layout;      // 图布局算法
```

每个模块对应一个独立的 `.rs` 文件，实现特定的可视化功能。

### 2. 公共 API 导出

```rust
pub use animation::{AnimatedEdge, AnimatedNode, AnimationFrame, AnimationFrames, LayoutType};
pub use colormap::ColorMap;
pub use layout::{AnatomicalLayout, ForceDirectedLayout};
```

这些类型是 crate 的主要公共接口，用户可以直接通过 `ruv_neural_viz::ColorMap` 等方式使用。

### 3. Crate 文档

模块级文档说明了 crate 提供的五大功能类别：
- **布局算法**：力导向、解剖（MNI）、圆形
- **颜色映射**：cool-warm、viridis、模块颜色
- **ASCII 渲染**：终端友好的图、割、sparkline、仪表板
- **导出格式**：D3.js JSON、Graphviz DOT、GEXF、CSV
- **动画生成**：从时序脑图序列生成帧

## 具体技术实现

### 模块架构

```
ruv-neural-viz (crate)
├── lib.rs (本文件)
│   ├── 模块声明
│   └── 公共 API 导出
│
├── animation.rs
│   ├── LayoutType (enum)
│   ├── AnimatedNode/AnimatedEdge (struct)
│   ├── AnimationFrame (struct)
│   └── AnimationFrames (struct)
│
├── ascii.rs
│   ├── render_ascii_graph()
│   ├── render_ascii_mincut()
│   ├── render_sparkline()
│   └── render_dashboard()
│
├── colormap.rs
│   ├── ColorMap (struct)
│   ├── lerp_u8() [private]
│   └── hsv_to_rgb() [private]
│
├── export.rs
│   ├── to_d3_json()
│   ├── to_dot()
│   ├── timeline_to_csv()
│   └── to_gexf()
│
└── layout.rs
    ├── ForceDirectedLayout (struct)
    ├── AnatomicalLayout (struct)
    └── circular_layout()
```

### 依赖关系

```
lib.rs
├── animation.rs
│   ├── ruv_neural_core::graph::BrainGraphSequence
│   ├── ruv_neural_core::topology::TopologyMetrics
│   ├── crate::colormap::ColorMap
│   └── crate::layout::{circular_layout, ForceDirectedLayout}
│
├── ascii.rs
│   ├── ruv_neural_core::graph::BrainGraph
│   └── ruv_neural_core::topology::{CognitiveState, MincutResult, TopologyMetrics}
│
├── colormap.rs
│   └── (无外部依赖)
│
├── export.rs
│   ├── ruv_neural_core::graph::BrainGraph
│   └── ruv_neural_core::topology::TopologyMetrics
│
└── layout.rs
    ├── ruv_neural_core::graph::BrainGraph
    └── ruv_neural_core::brain::Parcellation
```

### 外部 Crate 依赖

根据 `Cargo.toml`：

```toml
[dependencies]
ruv-neural-core = { workspace = true }    # 核心数据类型
ruv-neural-graph = { workspace = true }   # 图算法（未在代码中直接使用）
ruv-neural-mincut = { workspace = true }  # 最小割（未在代码中直接使用）
serde = { workspace = true }              # 序列化
serde_json = { workspace = true }         # JSON 支持
tracing = { workspace = true }            # 日志/追踪
```

## 关键代码路径与文件引用

### 文件结构

| 文件 | 路径 | 大小 | 职责 |
|------|------|------|------|
| lib.rs | `src/lib.rs` | 18 行 | 模块声明和导出 |
| animation.rs | `src/animation.rs` | 277 行 | 动画帧生成 |
| ascii.rs | `src/ascii.rs` | 356 行 | ASCII 渲染 |
| colormap.rs | `src/colormap.rs` | 200 行 | 颜色映射 |
| export.rs | `src/export.rs` | 230 行 | 数据导出 |
| layout.rs | `src/layout.rs` | 233 行 | 布局算法 |

### 公共 API 清单

| 类型 | 来源模块 | 用途 |
|------|----------|------|
| `LayoutType` | animation | 布局算法选择枚举 |
| `AnimatedNode` | animation | 动画帧节点 |
| `AnimatedEdge` | animation | 动画帧边 |
| `AnimationFrame` | animation | 单帧数据 |
| `AnimationFrames` | animation | 帧序列容器 |
| `ColorMap` | colormap | 颜色映射器 |
| `ForceDirectedLayout` | layout | 力导向布局 |
| `AnatomicalLayout` | layout | 解剖布局 |

### 内部 API（模块级）

| 函数 | 模块 | 用途 |
|------|------|------|
| `render_ascii_graph` | ascii | 脑图 ASCII 渲染 |
| `render_ascii_mincut` | ascii | 割结果 ASCII 渲染 |
| `render_sparkline` | ascii | 趋势迷你图 |
| `render_dashboard` | ascii | 状态仪表板 |
| `to_d3_json` | export | D3.js JSON 导出 |
| `to_dot` | export | Graphviz DOT 导出 |
| `timeline_to_csv` | export | CSV 时间线导出 |
| `to_gexf` | export | Gephi GEXF 导出 |
| `circular_layout` | layout | 圆形布局函数 |

## 依赖与外部交互

### 上游依赖（输入）

| Crate | 模块 | 提供的数据 |
|-------|------|-----------|
| `ruv-neural-core` | `graph` | `BrainGraph`, `BrainGraphSequence`, `BrainEdge` |
| `ruv-neural-core` | `topology` | `TopologyMetrics`, `MincutResult`, `CognitiveState` |
| `ruv-neural-core` | `brain` | `Parcellation`, `BrainRegion` |

### 下游使用（输出）

该 crate 的公共 API 主要被以下场景使用：

1. **CLI 工具**：命令行可视化工具
2. **Web 服务**：生成 D3.js 可视化数据
3. **分析脚本**：导出 CSV 进行统计分析
4. **日志系统**：ASCII 渲染用于调试输出

### 工作空间关系

```
ruv-neural (workspace)
├── ruv-neural-core     # 基础数据类型
├── ruv-neural-graph    # 图算法
├── ruv-neural-mincut   # 最小割算法
└── ruv-neural-viz      # 本 crate：可视化
```

## 风险、边界与改进建议

### 当前风险

1. **未使用的依赖**：`Cargo.toml` 声明了 `ruv-neural-graph` 和 `ruv-neural-mincut` 依赖，但代码中未直接使用
   - 可能用于未来的功能扩展
   - 建议：移除未使用的依赖或添加 TODO 注释

2. **feature 不完整**：`Cargo.toml` 定义了 `ascii` feature，但代码中未使用条件编译
   ```toml
   [features]
   ascii = []  # ASCII art rendering for terminal
   ```

3. **API 一致性**：`circular_layout` 是函数，而 `ForceDirectedLayout` 和 `AnatomicalLayout` 是 struct
   - 使用方式不一致：`circular_layout(n)` vs `ForceDirectedLayout::new().compute(graph)`

### 边界条件

1. **模块可见性**：所有子模块都是 `pub`，内部实现细节完全暴露
2. **无错误处理**：公共 API 大多返回 `String`，错误处理通过 `unwrap_or` 等

### 改进建议

1. **统一布局 API**
   ```rust
   pub trait Layout {
       fn compute(&self, graph: &BrainGraph) -> Vec<[f64; 3]>;
   }
   
   impl Layout for ForceDirectedLayout { ... }
   impl Layout for AnatomicalLayout { ... }
   
   pub struct CircularLayout;
   impl Layout for CircularLayout { ... }
   ```

2. **完善 feature 门控**
   ```rust
   #[cfg(feature = "ascii")]
   pub mod ascii;
   
   #[cfg(feature = "ascii")]
   pub use ascii::{render_ascii_graph, ...};
   ```

3. **添加错误类型**
   ```rust
   pub enum VizError {
       InvalidGraph(&'static str),
       LayoutError(String),
       ExportError(std::io::Error),
   }
   
   pub type Result<T> = std::result::Result<T, VizError>;
   ```

4. **模块文档完善**
   ```rust
   /// ASCII rendering for terminal visualization.
   /// 
   /// Requires the `ascii` feature to be enabled.
   /// 
   /// # Example
   /// ```
   /// use ruv_neural_viz::ascii::render_ascii_graph;
   /// # fn example(graph: &BrainGraph) -> String {
   /// render_ascii_graph(graph, 80, 24)
   /// # }
   /// ```
   #[cfg(feature = "ascii")]
   pub mod ascii;
   ```

5. **添加 prelude 模块**
   ```rust
   pub mod prelude {
       pub use crate::{ColorMap, LayoutType, AnimationFrames};
       pub use crate::layout::{ForceDirectedLayout, AnatomicalLayout};
   }
   ```

6. **版本兼容性声明**
   ```rust
   #![doc(html_root_url = "https://docs.rs/ruv-neural-viz/0.1.0")]
   #![warn(missing_docs)]
   #![warn(missing_debug_implementations)]
   ```

7. **重新导出常用类型**
   ```rust
   // 从依赖 crate 重新导出常用类型，减少用户依赖
   pub use ruv_neural_core::graph::BrainGraph;
   pub use ruv_neural_core::topology::TopologyMetrics;
   ```
