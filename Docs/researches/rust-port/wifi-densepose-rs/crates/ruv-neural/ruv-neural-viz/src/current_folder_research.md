# ruv-neural-viz 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/src`  
**执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-viz` 是 rUv Neural 脑拓扑分析系统的**可视化与导出层**，位于整个处理流水线的末端：

```
Sensor → Signal → Graph → Mincut → Embed → Decode → [VIZ]
```

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **布局计算** | 为脑连接图计算2D/3D节点位置（力导向、解剖坐标、圆形布局） |
| **颜色映射** | 将标量值（连接强度、节点度）映射到RGB颜色 |
| **ASCII渲染** | 终端友好的图形、mincut分区、sparkline、仪表板视图 |
| **格式导出** | D3.js JSON、Graphviz DOT、GEXF、CSV时间线 |
| **动画生成** | 从时序脑图序列生成动画帧 |

### 1.3 使用场景

1. **科研可视化**: 将脑连接图导出为D3.js格式用于网页交互可视化
2. **终端调试**: 使用ASCII渲染在CLI中快速查看图结构
3. **时序分析**: 生成动画帧观察脑网络随时间的演化
4. **数据交换**: 导出GEXF格式供Gephi等工具进一步分析

---

## 2. 功能点目的

### 2.1 功能模块概览

```
ruv-neural-viz/src/
├── lib.rs        # 模块聚合与公共API导出
├── layout.rs     # 图布局算法（力导向、解剖、圆形）
├── colormap.rs   # 颜色映射（Cool-Warm、Viridis、模块色）
├── ascii.rs      # ASCII艺术渲染
├── export.rs     # 多格式导出
└── animation.rs  # 动画帧生成
```

### 2.2 各功能点详细说明

#### 2.2.1 布局算法 (`layout.rs`)

| 算法 | 类型 | 用途 |
|-----|------|------|
| `ForceDirectedLayout` | Fruchterman-Reingold力导向 | 通用图可视化，自动排列 |
| `AnatomicalLayout` | MNI坐标映射 | 基于真实脑解剖位置的可视化 |
| `circular_layout()` | 圆形排列 | 简单快速，无需迭代 |

**关键参数**:
- `iterations: 100` - 力导向迭代次数
- `repulsion: 1000.0` - 节点间斥力常数
- `attraction: 0.01` - 边吸引力常数
- `damping: 0.95` - 速度阻尼因子

#### 2.2.2 颜色映射 (`colormap.rs`)

| 色图 | 类型 | 用途 |
|-----|------|------|
| `cool_warm()` | 发散型（蓝-白-红） | 双向数据（如正负相关） |
| `viridis()` | 顺序型（紫-黄） | 单向连续数据 |
| `module_colors()` | 分类色 | 模块/分区着色 |

**技术实现**: 分段线性插值 + HSV到RGB转换

#### 2.2.3 ASCII渲染 (`ascii.rs`)

| 函数 | 输出 |
|-----|------|
| `render_ascii_graph()` | 节点为`O`，边为`.`的简单图 |
| `render_ascii_mincut()` | 分区A/B列表和割边详情 |
| `render_sparkline()` | Unicode块字符迷你图 |
| `render_dashboard()` | 带认知状态的指标仪表板 |

#### 2.2.4 格式导出 (`export.rs`)

| 格式 | 函数 | 用途 |
|-----|------|------|
| D3.js JSON | `to_d3_json()` | Web可视化 |
| Graphviz DOT | `to_dot()` | 矢量图生成 |
| GEXF | `to_gexf()` | Gephi导入 |
| CSV | `timeline_to_csv()` | 时间序列分析 |

#### 2.2.5 动画生成 (`animation.rs`)

- 输入: `BrainGraphSequence`（时序图序列）
- 输出: `AnimationFrames`（带位置、颜色、大小的帧序列）
- 支持布局类型: `ForceDirected`, `Anatomical`, `Circular`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 动画帧结构

```rust
// animation.rs
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AnimationFrame {
    pub timestamp: f64,              // 时间戳
    pub nodes: Vec<AnimatedNode>,    // 动画节点
    pub edges: Vec<AnimatedEdge>,    // 动画边
    pub metrics: TopologyMetrics,    // 拓扑指标
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AnimatedNode {
    pub id: usize,                   // 节点索引
    pub position: [f64; 3],          // 3D位置
    pub color: [u8; 3],              // RGB颜色
    pub size: f64,                   // 显示大小（与度成正比）
    pub module: usize,               // 模块分配
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AnimatedEdge {
    pub source: usize,               // 源节点
    pub target: usize,               // 目标节点
    pub weight: f64,                 // 边权重
    pub is_cut: bool,                // 是否属于最小割
    pub color: [u8; 3],              // RGB颜色
}
```

#### 3.1.2 颜色映射结构

```rust
// colormap.rs
#[derive(Debug, Clone)]
pub struct ColorMap {
    /// 排序的颜色停止点: (位置, [r, g, b])
    stops: Vec<(f64, [u8; 3])>,
}
```

#### 3.1.3 力导向布局配置

```rust
// layout.rs
#[derive(Debug, Clone)]
pub struct ForceDirectedLayout {
    pub iterations: usize,    // 迭代次数（默认100）
    pub repulsion: f64,       // 斥力常数（默认1000.0）
    pub attraction: f64,      // 吸引力常数（默认0.01）
    pub damping: f64,         // 阻尼因子（默认0.95）
}
```

### 3.2 关键流程

#### 3.2.1 力导向布局计算流程

```
1. 初始化: 节点按3D网格排列
   - cols = sqrt(n)
   - pos[i] = [(i%cols)*10, (i/cols)*10, (i/cols²)*10]

2. 迭代计算（默认100次）:
   a. 计算斥力（所有节点对）:
      - force = repulsion / distance²
      - 方向: 从j指向i的单位向量
   
   b. 计算吸引力（沿边）:
      - force = attraction * weight * distance
      - 方向: 沿边方向
   
   c. 更新速度和位置:
      - velocity = (velocity + force) * damping
      - position += velocity

3. 返回最终位置
```

**代码路径**: `layout.rs:44-126`

#### 3.2.2 动画帧生成流程

```
输入: BrainGraphSequence + LayoutType

对每个图g in graphs:
  1. 计算布局位置
     - ForceDirected → ForceDirectedLayout::compute(g)
     - Anatomical → circular_layout (fallback)
     - Circular → circular_layout
  
  2. 计算节点度并归一化
     - max_degree = max(node_degree(i) for i in 0..n)
     - norm_degree = degree / max_degree
  
  3. 构建AnimatedNode列表
     - position = 布局计算的位置
     - color = colormap.map(norm_degree)
     - size = 1.0 + norm_degree * 4.0
  
  4. 构建AnimatedEdge列表
     - max_weight = max(edge.weight)
     - norm_weight = weight / max_weight
     - color = colormap.map(norm_weight)
  
  5. 构建TopologyMetrics（占位值）

输出: AnimationFrames { frames }
```

**代码路径**: `animation.rs:76-175`

#### 3.2.3 颜色映射插值流程

```
输入: value in [0, 1]

1. 钳制到[0, 1]范围
2. 找到包围value的两个色标(p0, c0)和(p1, c1)
3. 计算插值因子: t = (value - p0) / (p1 - p0)
4. 对每个通道线性插值:
   - result = c0 * (1-t) + c1 * t
5. 返回[u8; 3] RGB值
```

**代码路径**: `colormap.rs:62-94`

### 3.3 协议与格式规范

#### 3.3.1 D3.js JSON格式

```json
{
  "nodes": [
    {"id": 0, "x": 1.0, "y": 2.0, "z": 3.0}
  ],
  "links": [
    {"source": 0, "target": 1, "weight": 0.5}
  ]
}
```

#### 3.3.2 Graphviz DOT格式

```dot
graph brain {
  layout=neato;
  node [shape=circle, style=filled, fillcolor="#6699CC"];
  n0 [label="0"];
  n0 -- n1 [penwidth=1.5, label="0.500"];
}
```

#### 3.3.3 GEXF格式

```xml
<?xml version="1.0" encoding="UTF-8"?>
<gexf xmlns="http://gexf.net/1.3" version="1.3">
  <meta>
    <creator>ruv-neural-viz</creator>
  </meta>
  <graph mode="static" defaultedgetype="undirected">
    <nodes><node id="0" label="region_0"/></nodes>
    <edges><edge id="0" source="0" target="1" weight="0.5"/></edges>
  </graph>
</gexf>
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心API导出

**文件**: `lib.rs`

```rust
pub mod animation;
pub mod ascii;
pub mod colormap;
pub mod export;
pub mod layout;

pub use animation::{AnimatedEdge, AnimatedNode, AnimationFrame, AnimationFrames, LayoutType};
pub use colormap::ColorMap;
pub use layout::{AnatomicalLayout, ForceDirectedLayout};
```

### 4.2 关键实现文件

| 文件 | 行数 | 核心功能 |
|-----|------|---------|
| `animation.rs` | 277 | 动画帧生成、序列化 |
| `ascii.rs` | 356 | 终端渲染、sparkline、仪表板 |
| `colormap.rs` | 200 | 颜色插值、HSV转换 |
| `export.rs` | 230 | 多格式导出实现 |
| `layout.rs` | 233 | 力导向算法、圆形布局 |

### 4.3 关键函数索引

| 函数 | 文件 | 行号 | 说明 |
|-----|------|------|------|
| `AnimationFrames::from_graph_sequence` | animation.rs | 76 | 核心动画生成入口 |
| `ForceDirectedLayout::compute` | layout.rs | 44 | 力导向布局实现 |
| `circular_layout` | layout.rs | 142 | 圆形布局函数 |
| `ColorMap::map` | colormap.rs | 62 | 颜色映射核心 |
| `hsv_to_rgb` | colormap.rs | 110 | HSV到RGB转换 |
| `render_ascii_graph` | ascii.rs | 9 | ASCII图渲染 |
| `render_sparkline` | ascii.rs | 154 | Sparkline渲染 |
| `render_dashboard` | ascii.rs | 193 | 仪表板渲染 |
| `to_d3_json` | export.rs | 15 | D3.js导出 |
| `to_dot` | export.rs | 40 | DOT格式导出 |
| `to_gexf` | export.rs | 92 | GEXF格式导出 |

---

## 5. 依赖与外部交互

### 5.1 Crate依赖图

```
ruv-neural-viz
├── ruv-neural-core (核心类型)
│   ├── graph::{BrainGraph, BrainGraphSequence, BrainEdge}
│   ├── topology::{TopologyMetrics, MincutResult, CognitiveState}
│   ├── brain::{Parcellation, Atlas}
│   └── signal::FrequencyBand
├── ruv-neural-graph (图算法)
│   └── 通过core间接使用
├── ruv-neural-mincut (割算法)
│   └── 通过core间接使用
├── serde (序列化)
└── serde_json (JSON处理)
```

### 5.2 Cargo.toml依赖

```toml
[dependencies]
ruv-neural-core = { workspace = true }
ruv-neural-graph = { workspace = true }
ruv-neural-mincut = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
tracing = { workspace = true }

[dev-dependencies]
approx = { workspace = true }
```

### 5.3 调用方分析

#### 5.3.1 主要调用方: ruv-neural-cli

**文件**: `ruv-neural-cli/src/commands/`

| 命令 | 使用方式 | 说明 |
|-----|---------|------|
| `analyze` | 直接ASCII渲染 | `print_ascii_graph()`本地实现 |
| `mincut` | 直接ASCII渲染 | `print_partition_ascii()`本地实现 |
| `export` | 独立导出逻辑 | 与viz crate并行实现 |
| `pipeline` | 可能使用dashboard | 引用`render_dashboard` |

**注意**: CLI模块中`export.rs`和`analyze.rs`实现了与viz crate**功能重叠但独立**的导出/渲染逻辑。

#### 5.3.2 潜在调用方

- `ruv-neural-wasm`: Web可视化绑定可能使用D3导出
- 外部科研工具: 通过GEXF/CSV交换数据

### 5.4 与core类型的交互

```rust
// 输入类型（来自ruv-neural-core）
use ruv_neural_core::graph::{BrainGraph, BrainGraphSequence};
use ruv_neural_core::topology::{TopologyMetrics, MincutResult, CognitiveState};
use ruv_neural_core::brain::Parcellation;

// 输出类型（本crate定义）
pub struct AnimationFrames { ... }
pub struct ColorMap { ... }
pub enum LayoutType { ... }
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 功能重复风险

**问题**: CLI crate中的`export.rs`和`analyze.rs`实现了与viz crate**几乎相同**的导出功能。

**证据**:
- `viz/src/export.rs:to_d3_json()` vs `cli/src/commands/export.rs:export_d3()`
- `viz/src/export.rs:to_dot()` vs `cli/src/commands/export.rs:export_dot()`
- `viz/src/export.rs:to_gexf()` vs `cli/src/commands/export.rs:export_gexf()`

**风险**: 维护负担、行为不一致

#### 6.1.2 力导向算法局限性

**问题**: 当前实现使用简化的Fruchterman-Reingold变体

**局限**:
- 固定迭代次数（100），不收敛检测
- 无温度退火机制
- 初始位置为简单网格，可能影响最终布局质量
- 3D布局但z轴初始化为0（圆形布局）

**代码**: `layout.rs:44-126`

#### 6.1.3 动画指标占位

**问题**: `AnimationFrame::metrics`使用硬编码占位值

```rust
// animation.rs:154-163
let metrics = TopologyMetrics {
    global_mincut: 0.0,      // 未计算
    modularity: 0.0,         // 未计算
    global_efficiency: 0.0,  // 未计算
    local_efficiency: 0.0,   // 未计算
    graph_entropy: 0.0,      // 未计算
    fiedler_value: 0.0,      // 未计算
    num_modules: 1,          // 硬编码
    timestamp: graph.timestamp,
};
```

#### 6.1.4 解剖布局Fallback

**问题**: `LayoutType::Anatomical`实际回退到圆形布局

```rust
// animation.rs:94-97
LayoutType::Anatomical => {
    // Fallback to circular if no parcellation data available
    let pos2d = circular_layout(n);
    pos2d.iter().map(|p| [p[0], p[1], 0.0]).collect()
}
```

### 6.2 边界条件

| 边界 | 处理方式 | 代码位置 |
|-----|---------|---------|
| 空图 | 返回空Vec或"(empty graph)" | layout.rs:46, ascii.rs:12 |
| 单节点 | 力导向返回[[0.0,0.0,0.0]] | layout.rs:50-61 |
| 颜色越界 | clamp到[0,1] | colormap.rs:63 |
| 等值sparkline | 返回中间块字符 | ascii.rs:182 |
| 零宽度 | 返回空字符串 | ascii.rs:156 |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一导出逻辑**
   - 将CLI的导出实现迁移到viz crate
   - CLI通过调用viz crate的API实现导出
   - 减少代码重复，确保行为一致

2. **提取布局算法为独立trait**
   ```rust
   pub trait LayoutAlgorithm {
       fn compute(&self, graph: &BrainGraph) -> Vec<[f64; 3]>;
   }
   impl LayoutAlgorithm for ForceDirectedLayout { ... }
   impl LayoutAlgorithm for AnatomicalLayout { ... }
   ```

#### 6.3.2 算法层面

1. **改进力导向布局**
   - 添加收敛检测（位置变化<阈值）
   - 实现温度退火机制
   - 支持 Barnes-Hut 近似加速大图的O(n log n)计算

2. **完善解剖布局**
   - 实现从`Parcellation`读取MNI坐标
   - 添加坐标系转换（MNI到视图空间）

3. **计算真实拓扑指标**
   - 集成`ruv-neural-graph`的指标计算
   - 或集成`ruv-neural-mincut`的割计算

#### 6.3.3 功能扩展

1. **新增导出格式**
   - PNG/SVG图像导出（需引入图形库）
   - VTK格式用于3D可视化工具
   - Cytoscape JSON

2. **交互式可视化**
   - 基于`ratatui`的终端交互界面
   - 实时动画播放控制

3. **性能优化**
   - 动画帧并行生成（Rayon）
   - 增量布局（时序图之间复用位置）

#### 6.3.4 测试增强

当前测试覆盖：
- 单元测试: 每个模块都有`#[cfg(test)]`模块
- 集成测试: 通过CLI命令间接测试

建议添加：
- 视觉回归测试（参考图像比较）
- 性能基准测试（大图布局时间）
- 模糊测试（随机图输入）

---

## 7. 附录

### 7.1 测试统计

| 文件 | 测试数量 | 主要测试场景 |
|-----|---------|-------------|
| animation.rs | 6 | 帧计数、JSON序列化、空序列处理 |
| ascii.rs | 6 | sparkline、仪表板、mincut、空图 |
| colormap.rs | 8 | 色图边界、HEX格式、模块颜色 |
| export.rs | 5 | D3、DOT、CSV、GEXF格式验证 |
| layout.rs | 5 | 力导向边界、空图、圆形布局 |

### 7.2 性能特征（估算）

| 操作 | 时间复杂度 | 空间复杂度 |
|-----|-----------|-----------|
| 力导向布局 | O(iterations × (n² + m)) | O(n) |
| 圆形布局 | O(n) | O(n) |
| 颜色映射 | O(1) | O(1) |
| 动画生成 | O(frames × (layout + n)) | O(frames × (n + m)) |
| ASCII渲染 | O(n² + m) | O(width × height) |

其中 n=节点数, m=边数

### 7.3 相关文件索引

**本crate**:
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/src/lib.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/src/layout.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/src/colormap.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/src/ascii.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/src/export.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/src/animation.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/Cargo.toml`

**依赖crate**:
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/graph.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/topology.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/brain.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/signal.rs`

**调用方**:
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src/commands/export.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src/commands/analyze.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src/commands/mincut.rs`
- `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-cli/src/commands/info.rs`

---

*文档结束*
