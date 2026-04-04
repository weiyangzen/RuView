# animation.rs 研究报告

## 场景与职责

`animation.rs` 是 `ruv-neural-viz` crate 的核心模块之一，负责将时序脑图序列 (`BrainGraphSequence`) 转换为动画帧序列。该模块的主要应用场景包括：

1. **时序脑网络可视化**：将随时间变化的脑功能连接网络转换为可播放的动画帧
2. **神经科学研究**：支持研究者观察脑网络拓扑结构随时间的动态变化
3. **数据导出**：生成可用于 Web 可视化（如 D3.js）的 JSON 格式动画数据

## 功能点目的

### 1. 布局算法选择 (`LayoutType`)

提供三种节点布局策略：
- `ForceDirected`：Fruchterman-Reingold 力导向布局，适合展示网络结构
- `Anatomical`：基于 MNI 解剖坐标的布局（需要脑区分割数据）
- `Circular`：简单的圆形布局，适合快速预览

### 2. 动画帧数据结构

- `AnimatedNode`：包含节点 ID、3D 位置、颜色、大小和模块归属
- `AnimatedEdge`：包含源/目标节点、权重、是否为割边、颜色
- `AnimationFrame`：单帧数据，包含时间戳、节点集、边集和拓扑指标
- `AnimationFrames`：完整的动画序列容器

### 3. 帧生成逻辑

从 `BrainGraphSequence` 生成动画帧的核心流程：
1. 为每个时间点的脑图计算节点布局
2. 根据节点度（加权度数）计算节点大小和颜色
3. 根据边权重计算边颜色
4. 填充拓扑指标（当前为占位值）

## 具体技术实现

### 关键流程

```rust
// 帧生成主流程 (from_graph_sequence)
for graph in graphs.graphs.iter() {
    // 1. 计算布局
    let positions_3d = match layout_type {
        LayoutType::ForceDirected => ForceDirectedLayout::new().compute(graph),
        LayoutType::Anatomical | LayoutType::Circular => circular_layout(n).map(|p| [p[0], p[1], 0.0]),
    };
    
    // 2. 计算节点度并归一化
    let max_degree = (0..n).map(|i| graph.node_degree(i)).fold(0.0_f64, f64::max);
    
    // 3. 构建动画节点
    let nodes = (0..n).map(|i| {
        let norm_degree = graph.node_degree(i) / max_degree;
        AnimatedNode {
            id: i,
            position: positions_3d[i],
            color: colormap.map(norm_degree),  // 使用 cool-warm 色图
            size: 1.0 + norm_degree * 4.0,     // 大小范围 1.0-5.0
            module: 0,  // 默认模块，后续可更新
        }
    }).collect();
    
    // 4. 构建动画边
    let max_weight = graph.edges.iter().map(|e| e.weight).fold(0.0_f64, f64::max);
    let edges = graph.edges.iter().map(|e| {
        AnimatedEdge {
            source: e.source,
            target: e.target,
            weight: e.weight,
            is_cut: false,  // 割边标记，后续可更新
            color: colormap.map(e.weight / max_weight),
        }
    }).collect();
}
```

### 数据结构

```rust
// 动画节点
pub struct AnimatedNode {
    pub id: usize,
    pub position: [f64; 3],    // 3D 坐标
    pub color: [u8; 3],        // RGB 颜色
    pub size: f64,             // 显示大小
    pub module: usize,         // 模块 ID
}

// 动画边
pub struct AnimatedEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub is_cut: bool,          // 是否为最小割边
    pub color: [u8; 3],
}

// 单帧数据
pub struct AnimationFrame {
    pub timestamp: f64,
    pub nodes: Vec<AnimatedNode>,
    pub edges: Vec<AnimatedEdge>,
    pub metrics: TopologyMetrics,  // 来自 ruv_neural_core
}
```

### 序列化支持

使用 `serde` 进行 JSON 序列化：
```rust
pub fn to_json(&self) -> String {
    serde_json::to_string_pretty(&self.frames).unwrap_or_else(|_| "[]".to_string())
}
```

## 关键代码路径与文件引用

### 内部依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| `colormap` | `crate::colormap::ColorMap` | 颜色映射 |
| `layout` | `crate::layout::{circular_layout, ForceDirectedLayout}` | 布局计算 |

### 外部依赖

| Crate | 模块 | 用途 |
|-------|------|------|
| `ruv-neural-core` | `graph::BrainGraphSequence` | 输入数据结构 |
| `ruv-neural-core` | `topology::TopologyMetrics` | 拓扑指标 |
| `serde` | `Serialize, Deserialize` | 序列化支持 |

### 关键方法路径

```
AnimationFrames::from_graph_sequence()
  ├── layout::ForceDirectedLayout::compute()  [layout.rs]
  ├── layout::circular_layout()               [layout.rs]
  ├── colormap::ColorMap::cool_warm()         [colormap.rs]
  ├── colormap::ColorMap::map()               [colormap.rs]
  ├── BrainGraph::node_degree()               [ruv-neural-core/src/graph.rs]
  └── TopologyMetrics { ... }                 [ruv-neural-core/src/topology.rs]
```

## 依赖与外部交互

### 输入数据

- **BrainGraphSequence**: 来自 `ruv-neural-core`，包含时序脑图数据
  - `graphs: Vec<BrainGraph>` - 脑图序列
  - `window_step_s: f64` - 时间窗口步长

- **BrainGraph**: 单时间点的脑连接图
  - `num_nodes: usize` - 节点数量
  - `edges: Vec<BrainEdge>` - 边列表
  - `timestamp: f64` - 时间戳
  - `node_degree(i)` - 计算节点加权度数

### 输出数据

- **JSON 格式**: 可直接用于 D3.js 等 Web 可视化库
- **帧访问**: 支持按索引访问单帧数据

### 测试依赖

测试中使用 `ruv-neural-core` 的以下类型：
- `brain::Atlas`
- `graph::{BrainEdge, BrainGraph, BrainGraphSequence, ConnectivityMetric}`
- `signal::FrequencyBand`

## 风险、边界与改进建议

### 当前风险

1. **拓扑指标占位**: `TopologyMetrics` 的所有字段都被硬编码为 0.0 或默认值，未实际计算
   ```rust
   let metrics = TopologyMetrics {
       global_mincut: 0.0,
       modularity: 0.0,
       // ... 全部占位
   };
   ```

2. **模块归属未实现**: `AnimatedNode.module` 始终为 0，未集成社区检测算法

3. **割边标记未实现**: `AnimatedEdge.is_cut` 始终为 false，未集成最小割计算

4. **位置越界处理**: 使用硬编码的 `[0.0, 0.0, 0.0]` 回退，可能导致节点重叠

### 边界条件

1. **空序列处理**: 正确处理空 `BrainGraphSequence`，返回空帧列表
2. **零节点图**: 力导向布局返回空位置向量
3. **颜色映射**: 使用 `cool_warm()` 色图，值域 [0, 1] 外会被 clamp

### 改进建议

1. **集成拓扑分析**: 从 `ruv-neural-graph` 或 `ruv-neural-mincut` 引入实际计算
   ```rust
   // 建议：使用实际的拓扑分析模块
   use ruv_neural_graph::metrics::compute_metrics;
   use ruv_neural_mincut::stoer_wagner::mincut;
   ```

2. **支持模块可视化**: 集成社区检测，为不同模块分配不同颜色
   ```rust
   // 建议：添加模块颜色支持
   let module_colors = ColorMap::module_colors(num_modules);
   ```

3. **动画插值**: 支持帧间插值，生成更平滑的动画
   ```rust
   // 建议：添加插值方法
   pub fn interpolate_frames(&self, fps: f64) -> AnimationFrames;
   ```

4. **性能优化**: 对大型图（>1000节点）考虑并行布局计算

5. **导出格式扩展**: 支持更多格式如 MP4、GIF 或 WebM

6. **配置化**: 将色图选择、大小范围等参数暴露为配置选项
