# ruv-neural-viz 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz`
> 
> **研究时间**: 2026-04-05
> 
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位

`ruv-neural-viz` 是 rUv Neural 脑拓扑分析系统的**可视化子系统**，负责将脑连接图（Brain Graph）数据转换为人类可读或可交互的格式。它位于数据处理管道的末端，承接 `ruv-neural-graph` 和 `ruv-neural-mincut` 的输出，为研究人员和临床医生提供直观的脑网络状态展示。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **布局计算** | 将抽象的图结构转换为 2D/3D 空间坐标（力导向、解剖学、圆形布局） |
| **颜色映射** | 将数值属性（连接强度、节点度等）映射到颜色空间 |
| **ASCII 渲染** | 在终端环境下提供轻量级可视化 |
| **格式导出** | 支持 D3.js、Graphviz DOT、GEXF、CSV 等标准格式 |
| **动画生成** | 从时序图数据生成动画帧序列 |

### 1.3 在系统中的位置

```
传感器数据 (ruv-neural-sensor)
    ↓
信号处理 (ruv-neural-signal)
    ↓
图构建 (ruv-neural-graph)
    ↓
最小割分析 (ruv-neural-mincut)
    ↓
【可视化】← ruv-neural-viz ← 你在这里
    ↓
终端 / Web / 外部工具
```

---

## 2. 功能点目的

### 2.1 功能模块概览

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| `layout` | `src/layout.rs` | 图布局算法（力导向、解剖学、圆形） |
| `colormap` | `src/colormap.rs` | 颜色映射方案（Cool-Warm、Viridis、模块色） |
| `ascii` | `src/ascii.rs` | 终端 ASCII 艺术渲染 |
| `export` | `src/export.rs` | 多格式数据导出 |
| `animation` | `src/animation.rs` | 时序图动画帧生成 |

### 2.2 各功能点详细目的

#### 2.2.1 布局算法 (layout.rs)

**目的**: 解决"节点放在哪里"的问题，使图结构在视觉上可理解。

- **ForceDirectedLayout**: 使用 Fruchterman-Reingold 算法，让连接的节点相互吸引，所有节点相互排斥，自然形成社区结构
- **AnatomicalLayout**: 使用 MNI（Montreal Neurological Institute）标准坐标，将节点放置在实际脑区位置
- **CircularLayout**: 简单环形布局，作为后备方案

#### 2.2.2 颜色映射 (colormap.rs)

**目的**: 解决"用什么颜色表示"的问题，增强视觉编码效果。

- **Cool-Warm**: 发散色图，蓝→白→红，适合表示有正负意义的值（如连接强度偏差）
- **Viridis**: 顺序色图，紫→黄， perceptually uniform，适合表示连续数值
- **Module Colors**: 为不同模块分配区分色，用于社区可视化

#### 2.2.3 ASCII 渲染 (ascii.rs)

**目的**: 在终端/日志环境中提供零依赖的轻量级可视化。

- **Graph View**: 节点用 `O` 表示，边用 `.` 连接
- **Mincut View**: 显示分区 A/B 和割边列表
- **Sparkline**: 使用 Unicode 方块字符（`▁▂▃▄▅▆▇█`）绘制迷你图
- **Dashboard**: 综合状态面板，显示认知状态和拓扑指标

#### 2.2.4 格式导出 (export.rs)

**目的**: 与外部工具和平台互操作。

- **D3.js JSON**: 用于 Web 交互式可视化
- **Graphviz DOT**: 用于生成高质量的矢量图
- **GEXF**: Gephi 图分析软件的标准格式
- **CSV Timeline**: 时序指标数据，用于统计分析和绘图

#### 2.2.5 动画生成 (animation.rs)

**目的**: 支持时序脑网络的动态可视化。

- 将 `BrainGraphSequence` 转换为逐帧动画数据
- 每帧包含节点位置、颜色、大小，边权重和割状态
- 输出 JSON 格式，可直接被 Web 播放器使用

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 布局配置

```rust
// src/layout.rs
pub struct ForceDirectedLayout {
    pub iterations: usize,    // 默认 100 次迭代
    pub repulsion: f64,       // 斥力常数 1000.0
    pub attraction: f64,      // 引力常数 0.01
    pub damping: f64,         // 阻尼系数 0.95
}
```

**算法细节**:
1. 初始化：节点按 3D 网格排列（间距 10.0）
2. 迭代计算：
   - 对所有节点对计算库仑斥力 `F = k_r / d²`
   - 对边连接节点计算胡克引力 `F = k_a * w * d`
   - 应用速度阻尼 `v = (v + F) * damping`
   - 更新位置 `p = p + v`

#### 3.1.2 颜色映射

```rust
// src/colormap.rs
pub struct ColorMap {
    stops: Vec<(f64, [u8; 3])>,  // (位置, RGB) 控制点
}
```

**插值算法**:
- 分段线性插值（Piecewise-linear interpolation）
- 输入值 clamp 到 [0, 1]
- 在相邻控制点之间线性插值 RGB 分量

#### 3.1.3 动画帧

```rust
// src/animation.rs
pub struct AnimationFrame {
    pub timestamp: f64,
    pub nodes: Vec<AnimatedNode>,    // 位置、颜色、大小、模块
    pub edges: Vec<AnimatedEdge>,    // 权重、割状态、颜色
    pub metrics: TopologyMetrics,    // 拓扑指标快照
}
```

### 3.2 关键流程

#### 3.2.1 图到 ASCII 渲染流程

```
BrainGraph
    ↓
计算网格布局 (sqrt(n) 列)
    ↓
放置节点标记 'O' + 编号
    ↓
Bresenham 画线算法绘制边
    ↓
重新绘制节点（覆盖边线）
    ↓
字符画布 → String
```

**画线算法** (`draw_line`):
- 计算 dx, dy
- steps = max(dx, dy)
- 线性插值每一步的坐标
- 在空白位置绘制 '.'

#### 3.2.2 时序图到动画流程

```
BrainGraphSequence
    ↓
对每个 BrainGraph:
    ├─ 计算布局 (ForceDirected/Circular/Anatomical)
    ├─ 计算节点度 → 大小和颜色
    ├─ 归一化边权重 → 颜色
    └─ 构建 AnimationFrame
    ↓
AnimationFrames (Vec<AnimationFrame>)
    ↓
serde_json::to_string_pretty → JSON
```

#### 3.2.3 导出流程

**D3.js JSON**:
```rust
{
  "nodes": [{"id": 0, "x": 1.0, "y": 2.0, "z": 3.0}, ...],
  "links": [{"source": 0, "target": 1, "weight": 0.5}, ...]
}
```

**Graphviz DOT**:
- 使用 `neato` 布局引擎
- 节点样式：`shape=circle, style=filled`
- 边线宽：`penwidth = weight * 3.0`

**GEXF**:
- 符合 GEXF 1.3 规范
- 静态图模式，无向边

**CSV Timeline**:
- 列：timestamp, global_mincut, modularity, global_efficiency, local_efficiency, graph_entropy, fiedler_value, num_modules

### 3.3 HSV 到 RGB 转换

```rust
// src/colormap.rs
fn hsv_to_rgb(h: f64, s: f64, v: f64) -> [u8; 3]
```

用于生成模块区分色，色相在 0-360° 均匀分布，固定饱和度 0.7 和明度 0.9。

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-viz/
├── Cargo.toml              # 包配置
├── src/
│   ├── lib.rs              # 模块导出
│   ├── layout.rs           # 布局算法 (233 lines)
│   ├── colormap.rs         # 颜色映射 (200 lines)
│   ├── ascii.rs            # ASCII 渲染 (356 lines)
│   ├── export.rs           # 格式导出 (230 lines)
│   └── animation.rs        # 动画生成 (277 lines)
└── README.md               # 文档
```

### 4.2 关键代码引用

#### 4.2.1 力导向布局核心循环

**文件**: `src/layout.rs:65-123`

```rust
for _iter in 0..self.iterations {
    let mut forces = vec![[0.0_f64; 3]; n];
    
    // 斥力计算 (O(n²))
    for i in 0..n {
        for j in (i + 1)..n {
            let dist_sq = dx * dx + dy * dy + dz * dz;
            let force = self.repulsion / dist_sq.max(0.01);
            // ...
        }
    }
    
    // 引力计算 (O(|E|))
    for edge in &graph.edges {
        let force = self.attraction * edge.weight * dist;
        // ...
    }
    
    // 应用力和阻尼
    for i in 0..n {
        velocities[i][d] = (velocities[i][d] + forces[i][d]) * self.damping;
        positions[i][d] += velocities[i][d];
    }
}
```

#### 4.2.2 颜色映射插值

**文件**: `src/colormap.rs:62-94`

```rust
pub fn map(&self, value: f64) -> [u8; 3] {
    let v = value.clamp(0.0, 1.0);
    
    // 边界处理
    if v <= self.stops[0].0 { return self.stops[0].1; }
    if v >= self.stops[last].0 { return self.stops[last].1; }
    
    // 线性插值
    for w in self.stops.windows(2) {
        let t = (v - p0) / (p1 - p0);
        return [
            lerp_u8(c0[0], c1[0], t),
            lerp_u8(c0[1], c1[1], t),
            lerp_u8(c0[2], c1[2], t),
        ];
    }
}
```

#### 4.2.3 ASCII 画线

**文件**: `src/ascii.rs:73-97`

```rust
fn draw_line(canvas: &mut [Vec<char>], x1: usize, y1: usize, x2: usize, y2: usize, ...) {
    let dx = (x2 as isize - x1 as isize).abs();
    let dy = (y2 as isize - y1 as isize).abs();
    let steps = dx.max(dy);
    
    for step in 1..steps {
        let t = step as f64 / steps as f64;
        let x = (x1 as f64 + t * (x2 as f64 - x1 as f64)).round() as usize;
        let y = (y1 as f64 + t * (y2 as f64 - y1 as f64)).round() as usize;
        if canvas[y][x] == ' ' {
            canvas[y][x] = '.';
        }
    }
}
```

#### 4.2.4 Sparkline 渲染

**文件**: `src/ascii.rs:154-190`

```rust
pub fn render_sparkline(values: &[f64], width: usize) -> String {
    let blocks = ['▁', '▂', '▃', '▄', '▅', '▆', '▇', '█'];
    let min = values.iter().cloned().fold(f64::INFINITY, f64::min);
    let max = values.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    let range = max - min;
    
    // 重采样到目标宽度
    let resampled: Vec<f64> = if values.len() <= width { ... }
    
    resampled.iter().map(|&v| {
        let normalized = ((v - min) / range).clamp(0.0, 1.0);
        let idx = (normalized * 7.0).round() as usize;
        blocks[idx.min(7)]
    }).collect()
}
```

---

## 5. 依赖与外部交互

### 5.1 依赖关系

```toml
# Cargo.toml
[dependencies]
ruv-neural-core = { workspace = true }      # 核心类型
ruv-neural-graph = { workspace = true }     # 图算法
ruv-neural-mincut = { workspace = true }    # 最小割结果
serde = { workspace = true }                # 序列化
serde_json = { workspace = true }           # JSON 导出
tracing = { workspace = true }              # 日志追踪
```

### 5.2 上游依赖（被调用方）

| Crate | 使用的类型 | 用途 |
|-------|-----------|------|
| `ruv-neural-core` | `BrainGraph`, `BrainGraphSequence` | 输入数据结构 |
| `ruv-neural-core` | `BrainEdge`, `ConnectivityMetric` | 边数据访问 |
| `ruv-neural-core` | `TopologyMetrics`, `MincutResult` | 指标显示 |
| `ruv-neural-core` | `CognitiveState` | 状态标签 |
| `ruv-neural-core` | `Parcellation`, `BrainRegion` | 解剖学布局 |
| `ruv-neural-core` | `FrequencyBand`, `Atlas` | 测试数据构建 |

### 5.3 下游调用方

| Crate | 使用方式 |
|-------|----------|
| `ruv-neural-cli` | `info.rs` 中列出 viz 功能可用性 |
| `ruv-neural-wasm` | 可能通过 WebAssembly 调用（未直接依赖） |

### 5.4 外部工具交互

| 格式 | 外部工具 | 用途 |
|------|----------|------|
| D3.js JSON | Web 浏览器 | 交互式力导向图 |
| Graphviz DOT | `dot` / `neato` 命令 | 生成 PDF/SVG 图 |
| GEXF | Gephi | 大规模图分析 |
| CSV | Python/R/MATLAB | 统计分析 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险点 | 影响 | 说明 |
|--------|------|------|
| 力导向布局 O(n²) | 大图的性能瓶颈 | 100 次迭代 × n(n-1)/2 斥力计算，n>1000 时明显变慢 |
| 动画帧独立计算 | 时序不一致性 | 每帧独立计算布局，节点位置在帧间可能跳跃 |
| 无并行化 | 未利用多核 | 斥力计算可并行但未实现 |

#### 6.1.2 功能边界

| 边界 | 当前行为 | 潜在问题 |
|------|----------|----------|
| AnatomicalLayout | 回退到 CircularLayout | 无实际 MNI 数据时失去解剖学意义 |
| 动画模块分配 | 固定为 0 | 未集成社区检测算法 |
| 边割状态 | 固定为 false | 未实际计算割边 |
| ASCII 图大小 | 固定网格 | 大图时节点重叠 |

#### 6.1.3 代码质量

```rust
// animation.rs:154 - 硬编码的零值指标
let metrics = TopologyMetrics {
    global_mincut: 0.0,
    modularity: 0.0,
    global_efficiency: 0.0,
    local_efficiency: 0.0,
    graph_entropy: 0.0,
    fiedler_value: 0.0,
    num_modules: 1,
    timestamp: graph.timestamp,
};
```

**问题**: 动画帧中的拓扑指标是占位符，未实际计算。

### 6.2 改进建议

#### 6.2.1 短期改进（低投入）

1. **集成真实指标计算**
   ```rust
   // 在 AnimationFrame 构建时调用 ruv-neural-graph 的 metrics 模块
   let metrics = compute_topology_metrics(graph)?;
   ```

2. **添加模块检测支持**
   ```rust
   // 使用 ruv-neural-mincut::detect_modules 分配模块颜色
   let modules = detect_modules(graph)?;
   ```

3. **修复割边标记**
   ```rust
   // 在生成动画时标记割边
   let mincut = stoer_wagner_mincut(graph)?;
   for edge in &mut edges {
       edge.is_cut = mincut.cut_edges.contains(&(edge.source, edge.target));
   }
   ```

#### 6.2.2 中期改进（中等投入）

1. **布局算法优化**
   - 实现 Barnes-Hut 近似算法，将斥力计算降至 O(n log n)
   - 添加布局稳定性：使用前帧位置作为初始位置

2. **增量动画**
   ```rust
   pub struct IncrementalAnimation {
       base_layout: Vec<[f64; 3]>,  // 第一帧的完整计算
       delta_frames: Vec<DeltaFrame>, // 后续帧只存储变化
   }
   ```

3. **交互式导出**
   - 添加 D3.js 完整 HTML 模板导出
   - 支持时间轴播放控制

#### 6.2.3 长期改进（高投入）

1. **GPU 加速布局**
   - 使用 compute shader 并行计算力
   - 适用于 >10K 节点的场景

2. **3D 渲染支持**
   - 导出 WebGL/Three.js 格式
   - 支持脑表面叠加

3. **实时流式可视化**
   ```rust
   pub struct StreamingViz {
       buffer: RingBuffer<AnimationFrame>,
       renderer: Box<dyn VizBackend>,
   }
   ```

### 6.3 测试覆盖

当前测试覆盖情况：

| 模块 | 测试数 | 覆盖点 |
|------|--------|--------|
| layout | 4 | 空图、力导向边界、圆形布局 |
| colormap | 8 | 边界值、Hex 格式、模块色 |
| ascii | 7 | Sparkline、Dashboard、Mincut、空图 |
| export | 4 | D3 JSON、DOT、CSV、GEXF |
| animation | 6 | 帧计数、JSON 序列化、空序列 |

**测试缺口**:
- 无性能基准测试
- 无大图的边界测试
- 无颜色感知一致性测试（色盲友好性）

---

## 7. 附录

### 7.1 代码统计

```
Language    Files    Lines    Code    Comments    Blank
Rust            5     1296    1012         183      101
TOML            1       23      18           3        2
```

### 7.2 关键常量

| 常量 | 值 | 位置 | 说明 |
|------|-----|------|------|
| 默认迭代次数 | 100 | layout.rs:32 | 力导向布局 |
| 斥力常数 | 1000.0 | layout.rs:33 | 力导向布局 |
| 引力常数 | 0.01 | layout.rs:34 | 力导向布局 |
| 阻尼系数 | 0.95 | layout.rs:35 | 力导向布局 |
| Cool-Warm 蓝 | [59, 76, 192] | colormap.rs:24 | 色图端点 |
| Cool-Warm 红 | [180, 4, 38] | colormap.rs:26 | 色图端点 |

### 7.3 相关文档

- 父级 README: `rust-port/wifi-densepose-rs/crates/ruv-neural/README.md`
- 核心类型: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-core/src/`
- 集成测试: `rust-port/wifi-densepose-rs/crates/ruv-neural/tests/integration.rs`

---

*文档生成时间: 2026-04-05*
*研究完成*
