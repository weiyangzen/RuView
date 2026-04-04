# ruv-neural-viz Crate Research Document

## 1. 场景与职责

### 1.1 定位
`ruv-neural-viz` 是 rUv Neural 脑拓扑分析系统的**可视化子系统**，负责将脑网络拓扑数据（BrainGraph、MincutResult 等）转换为人类可读的视觉表示。该 crate 位于 `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-viz/`，是 12 个 rUv Neural 子 crate 之一。

### 1.2 核心职责
1. **布局计算**：为脑网络节点计算 2D/3D 空间位置（力导向、解剖学 MNI 坐标、圆形布局）
2. **颜色映射**：将标量值映射到 RGB 颜色（cool-warm 发散色谱、viridis 连续色谱、模块颜色）
3. **ASCII 渲染**：终端友好的图形渲染（图结构、mincut 分区、sparkline、仪表盘）
4. **格式导出**：支持 D3.js JSON、Graphviz DOT、GEXF、CSV 时间线等标准格式
5. **动画生成**：从时序脑图序列生成动画帧数据

### 1.3 使用场景
- **CLI 工具**：`ruv-neural-cli` 调用本 crate 实现终端可视化输出
- **Web 可视化**：导出 D3.js JSON/GEXF 供前端渲染
- **科研分析**：生成 CSV 时间线用于统计分析
- **嵌入式环境**：ASCII 渲染适用于无图形界面的 ESP32 设备

---

## 2. 功能点目的

### 2.1 功能特性矩阵

| Feature Flag | 说明 | 默认启用 |
|--------------|------|----------|
| `std` | 标准库支持 | ✓ |
| `ascii` | ASCII 艺术渲染（终端输出） | ✗ |

### 2.2 模块功能详解

#### 2.2.1 `layout` - 布局算法
- **目的**：计算节点在可视化空间中的位置
- **算法**：
  - `ForceDirectedLayout`：Fruchterman-Reingold 力导向算法（100 次迭代，斥力 1000.0，引力 0.01，阻尼 0.95）
  - `AnatomicalLayout`：基于 MNI 坐标的解剖学布局（需 `Parcellation` 数据）
  - `circular_layout`：简单圆形布局（单位圆上均匀分布）

#### 2.2.2 `colormap` - 颜色映射
- **目的**：将归一化标量值 [0,1] 映射到 RGB 颜色
- **色谱**：
  - `cool_warm`：蓝(59,76,192) → 白(221,221,221) → 红(180,4,38)，用于发散数据
  - `viridis`：深紫 → 蓝紫 → 青绿 → 绿 → 黄，用于连续数据
  - `module_colors`：HSV 色轮均匀分布，用于模块区分

#### 2.2.3 `ascii` - ASCII 渲染
- **目的**：无图形环境下的可视化
- **功能**：
  - `render_ascii_graph`：网格布局 + Bresenham 线条绘制
  - `render_ascii_mincut`：分区 A/B 列表 + 割边信息
  - `render_sparkline`：Unicode 方块字符 (U+2581-U+2588) 迷你图
  - `render_dashboard`：带进度条的拓扑指标仪表盘

#### 2.2.4 `export` - 格式导出
- **目的**：与外部工具集成
- **格式**：
  - `to_d3_json`：D3.js force-directed 布局兼容的 JSON
  - `to_dot`：Graphviz DOT 格式（neato 布局，带权重标签）
  - `to_gexf`：Gephi 图交换格式 (GEXF 1.3)
  - `timeline_to_csv`：8 列 CSV（timestamp + 7 个拓扑指标）

#### 2.2.5 `animation` - 动画帧生成
- **目的**：从时序脑图生成动画数据
- **数据结构**：
  - `AnimatedNode`：id + position[3] + color[3] + size + module
  - `AnimatedEdge`：source + target + weight + is_cut + color[3]
  - `AnimationFrame`：timestamp + nodes + edges + metrics
  - `AnimationFrames`：帧序列集合，支持 JSON 序列化

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 力导向布局参数
pub struct ForceDirectedLayout {
    pub iterations: usize,   // 100
    pub repulsion: f64,      // 1000.0
    pub attraction: f64,     // 0.01
    pub damping: f64,        // 0.95
}

// 颜色映射停止点
pub struct ColorMap {
    stops: Vec<(f64, [u8; 3])>,  // (position, RGB)
}

// 动画帧节点
pub struct AnimatedNode {
    pub id: usize,
    pub position: [f64; 3],
    pub color: [u8; 3],
    pub size: f64,
    pub module: usize,
}

// 布局类型枚举
pub enum LayoutType {
    ForceDirected,
    Anatomical,
    Circular,
}
```

### 3.2 关键算法流程

#### 3.2.1 力导向布局算法（Fruchterman-Reingold）
```
输入: BrainGraph, iterations=100
输出: Vec<[f64; 3]> 节点位置

1. 初始化：3D 网格布局（间距 10.0）
2. 对于每次迭代：
   a. 计算斥力：所有节点对之间的库仑斥力（F = k/r²）
   b. 计算引力：边连接的节点间胡克引力（F = k·weight·distance）
   c. 应用速度阻尼：velocity *= 0.95
   d. 更新位置：position += velocity
3. 返回最终位置
```

#### 3.2.2 颜色映射插值
```
输入: value ∈ [0,1], ColorMap.stops
输出: [u8; 3] RGB

1. 边界截断：value = clamp(value, 0.0, 1.0)
2. 查找包围停止点 (p0, c0) 和 (p1, c1)
3. 计算插值参数：t = (value - p0) / (p1 - p0)
4. 线性插值：c = c0 * (1-t) + c1 * t
5. 返回取整后的 RGB
```

#### 3.2.3 ASCII 图形渲染
```
输入: BrainGraph, width, height
输出: String（多行 ASCII 艺术）

1. 创建空白画布：vec![vec![' '; width]; height]
2. 网格布局节点：cols = ceil(sqrt(n))
3. 绘制节点标记 'O' 和数字标签
4. Bresenham 线条绘制边（使用 '.' 字符）
5. 重新绘制节点覆盖边线
6. 行拼接为字符串返回
```

### 3.3 外部协议与接口

#### 3.3.1 依赖接口
| 依赖 Crate | 使用类型 | 用途 |
|------------|----------|------|
| `ruv-neural-core` | `BrainGraph`, `BrainGraphSequence`, `MincutResult`, `TopologyMetrics`, `CognitiveState`, `Atlas`, `Parcellation` | 核心数据结构 |
| `ruv-neural-graph` | 间接依赖（通过 core） | 图构建算法 |
| `ruv-neural-mincut` | 间接依赖（通过 core） | 最小割结果 |
| `serde` | `Serialize`, `Deserialize` | 动画帧 JSON 序列化 |
| `serde_json` | `to_string_pretty` | JSON 导出 |
| `tracing` | 日志宏 | 调试输出（预留） |

#### 3.3.2 导出格式规范

**D3.js JSON 格式：**
```json
{
  "nodes": [{"id": 0, "x": 1.0, "y": 2.0, "z": 3.0}, ...],
  "links": [{"source": 0, "target": 1, "weight": 0.5}, ...]
}
```

**CSV 时间线格式：**
```csv
timestamp,global_mincut,modularity,global_efficiency,local_efficiency,graph_entropy,fiedler_value,num_modules
0.000000,1.000000,0.500000,0.400000,0.300000,2.000000,0.100000,3
```

**GEXF 1.3 格式：**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<gexf xmlns="http://gexf.net/1.3" version="1.3">
  <graph mode="static" defaultedgetype="undirected">
    <nodes><node id="0" label="region_0"/></nodes>
    <edges><edge id="0" source="0" target="1" weight="0.8"/></edges>
  </graph>
</gexf>
```

---

## 4. 关键代码路径与文件引用

### 4.1 源文件结构
```
ruv-neural-viz/src/
├── lib.rs          # 模块导出，公共 API 声明
├── layout.rs       # 力导向/解剖学/圆形布局算法 (233 lines)
├── colormap.rs     # 颜色映射与 HSV/RGB 转换 (200 lines)
├── ascii.rs        # ASCII 艺术渲染与仪表盘 (356 lines)
├── export.rs       # D3/DOT/GEXF/CSV 导出 (230 lines)
└── animation.rs    # 动画帧生成与序列化 (277 lines)
```

### 4.2 关键代码路径

#### 4.2.1 力导向布局核心
- **文件**：`src/layout.rs:44-126`
- **函数**：`ForceDirectedLayout::compute`
- **复杂度**：O(iterations × (n² + e))，n 为节点数，e 为边数

#### 4.2.2 颜色映射插值
- **文件**：`src/colormap.rs:62-94`
- **函数**：`ColorMap::map`
- **关键代码**：`lerp_u8` 线性插值 + `hsv_to_rgb` 色彩空间转换

#### 4.2.3 ASCII 图形渲染
- **文件**：`src/ascii.rs:9-70`
- **函数**：`render_ascii_graph`
- **线条算法**：`draw_line` 使用线性插值（Bresenham-like）

#### 4.2.4 动画帧生成
- **文件**：`src/animation.rs:76-175`
- **函数**：`AnimationFrames::from_graph_sequence`
- **流程**：图序列 → 布局计算 → 节点/边构建 → 指标计算 → 帧序列

### 4.3 测试覆盖

所有模块均包含内联单元测试（`#[cfg(test)]`）：

| 模块 | 测试函数 | 验证内容 |
|------|----------|----------|
| `layout` | `force_directed_positions_within_bounds` | 位置有限性 |
| `layout` | `circular_layout_on_unit_circle` | 单位圆约束 |
| `colormap` | `cool_warm_blue_at_zero` | 边界颜色正确性 |
| `colormap` | `map_hex_format` | HEX 格式输出 |
| `ascii` | `sparkline_renders_known_values` | Unicode 块字符 |
| `ascii` | `dashboard_renders` | 仪表盘格式 |
| `ascii` | `ascii_graph_renders` | 图渲染非空 |
| `export` | `d3_json_valid` | JSON 可解析性 |
| `export` | `csv_header_and_rows` | CSV 行列数 |
| `animation` | `animation_frame_count_matches` | 帧数匹配 |
| `animation` | `animation_to_json_valid` | JSON 序列化 |

---

## 5. 依赖与外部交互

### 5.1 Cargo.toml 依赖分析

```toml
[dependencies]
ruv-neural-core = { workspace = true }    # 核心类型
ruv-neural-graph = { workspace = true }   # 图算法（间接使用）
ruv-neural-mincut = { workspace = true }  # 最小割（间接使用）
serde = { workspace = true }              # 序列化
serde_json = { workspace = true }         # JSON 导出
tracing = { workspace = true }            # 日志

[dev-dependencies]
approx = { workspace = true }             # 浮点近似比较
```

### 5.2 调用方分析

**直接调用者：**
- `ruv-neural-cli`：通过 `Cargo.toml` 依赖，用于 `info` 命令展示功能列表

**潜在调用者（通过 API）：**
- WASM 前端（未直接依赖，通过导出格式间接使用）
- ESP32 嵌入式（通过 `no_std` 兼容的 ASCII 渲染）

### 5.3 被调用方（上游依赖）分析

| 上游 Crate | 提供功能 | 本 crate 使用方式 |
|------------|----------|-------------------|
| `ruv-neural-core` | `BrainGraph`, `BrainEdge`, `BrainGraphSequence`, `MincutResult`, `TopologyMetrics`, `CognitiveState`, `Atlas`, `Parcellation`, `BrainRegion` | 直接导入使用 |
| `ruv-neural-graph` | 图构建算法 | 间接依赖（通过 core 类型） |
| `ruv-neural-mincut` | 最小割计算 | 间接依赖（通过 core 类型） |

### 5.4 版本管理

- **版本**：继承 workspace 版本 `0.1.0`
- **Edition**：2021
- **License**：MIT OR Apache-2.0

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险
| 风险点 | 影响 | 位置 |
|--------|------|------|
| 力导向算法 O(n²) 复杂度 | 节点数 > 1000 时性能急剧下降 | `layout.rs:69-88` 双重循环 |
| 动画帧全量计算 | 长时序序列内存占用高 | `animation.rs:82-172` 无流式处理 |
| 无 GPU 加速 | 大规模图布局计算慢 | 整个 `layout` 模块 |

#### 6.1.2 功能边界
- **AnatomicalLayout 未完全实现**：`animation.rs:94-97` 中回退到圆形布局
- **模块分配硬编码**：`animation.rs:125` 中 `module: 0`，未实际使用 mincut 分区
- **颜色映射固定**：无运行时自定义色谱配置接口

#### 6.1.3 兼容性风险
- **ASCII 渲染依赖 Unicode**：`render_sparkline` 使用 U+2581-U+2588，老旧终端可能显示异常
- **JSON 序列化可能 panic**：`animation.rs:179` 使用 `unwrap_or_else`，虽不会 panic 但可能返回空数组

### 6.2 改进建议

#### 6.2.1 性能优化
1. **空间索引优化力导向**：使用 Barnes-Hut 算法将复杂度降至 O(n log n)
   ```rust
   // 建议：实现 barnes_hut.rs
   pub struct BarnesHutLayout { theta: f64, ... }
   ```

2. **增量布局计算**：时序序列中相邻帧布局相似，可复用上一帧位置作为初始值
   ```rust
   // 建议：AnimationFrames::from_graph_sequence_with_warm_start
   ```

3. **并行化**：使用 `rayon` 并行计算斥力
   ```rust
   // 建议：forces.par_iter_mut().for_each(...)
   ```

#### 6.2.2 功能扩展
1. **完成 AnatomicalLayout**：
   - 加载标准脑图谱（Desikan-Killiany、Schaefer）的 MNI 坐标
   - 实现 `Parcellation` 数据文件解析

2. **动态模块着色**：
   ```rust
   // 建议：接受 MultiPartition 参数
   pub fn from_graph_sequence_with_partition(
       graphs: &BrainGraphSequence,
       partitions: &[MultiPartition],  // 新增
       layout_type: LayoutType,
   ) -> Self
   ```

3. **WebGL 导出**：
   - 添加 `to_webgl_json` 导出 Three.js 兼容格式
   - 支持纹理坐标和法线

#### 6.2.3 健壮性改进
1. **错误处理**：将 `unwrap_or_else` 改为返回 `Result` 类型
2. **配置化**：添加 `ColorMapConfig` 支持运行时自定义色谱
3. **测试增强**：
   - 添加性能基准测试（criterion）
   - 添加可视化回归测试（与参考图像比较）

### 6.3 架构建议

当前 crate 职责清晰，但可考虑以下拆分：

```
ruv-neural-viz/
├── ruv-neural-layout/     # 布局算法（可独立优化/替换）
├── ruv-neural-render/     # 渲染后端（ASCII/WebGL/PNG）
└── ruv-neural-export/     # 格式导出（可扩展更多格式）
```

这种拆分有利于：
- 布局算法专家独立优化
- 渲染后端针对不同平台（WASM、Native、Embedded）分别实现
- 导出格式支持作为可选特性（feature flags）

---

## 7. 总结

`ruv-neural-viz` 是一个功能完整的脑网络可视化 crate，提供了从布局计算到多格式导出的全链路支持。其核心优势在于：

1. **零依赖渲染**：ASCII 模块仅依赖标准库，适用于嵌入式环境
2. **标准格式兼容**：D3.js、Gephi、Graphviz 生态无缝对接
3. **类型安全**：充分利用 Rust 类型系统，Serde 序列化可靠

主要改进方向为性能优化（Barnes-Hut 算法）和功能完善（解剖学布局、动态模块着色）。

---

*研究文档生成时间：2026-04-05*
*研究范围：Cargo.toml + src/*.rs + 依赖 crate 核心类型*
*执行器：kimi (k2p5)*
