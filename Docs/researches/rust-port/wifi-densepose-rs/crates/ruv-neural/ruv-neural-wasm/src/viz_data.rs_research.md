# viz_data.rs 深度研究文档

## 场景与职责

`viz_data.rs` 是 `ruv-neural-wasm` crate 的可视化数据转换模块，负责将内部的 `BrainGraph` 结构转换为适合 JavaScript 可视化库（D3.js、Three.js）消费的格式。该模块是连接 Rust 脑网络分析核心与前端可视化的桥梁。

**核心职责：**
1. **数据格式转换**：将 `BrainGraph` 转换为 `VizGraph` 可视化结构
2. **布局计算**：生成初始节点位置（圆形布局），为力导向模拟提供种子
3. **分区可视化**：基于 mincut 结果计算节点分组和割边高亮
4. **视觉属性映射**：将拓扑特征映射为大小、颜色等视觉通道

**适用场景：**
- D3.js 力导向图可视化
- Three.js 3D 脑网络渲染
- 实时拓扑变化动画
- 交互式脑网络探索工具

---

## 功能点目的

### 1. `VizGraph` - 可视化图结构

**目的：** 提供 JavaScript 可视化库友好的数据结构。

**包含内容：**
- `nodes`: 带位置、大小、颜色的节点数组
- `edges`: 带权重、颜色、割边标记的边数组
- `partitions`: 可选的分区信息（节点索引组）
- `cut_edges`: 可选的割边索引数组

### 2. `VizNode` - 可视化节点

**目的：** 封装单个节点的完整视觉属性。

**属性设计：**
- `id`: 节点标识（对应脑区索引）
- `label`: 可读标签（如 "R0"、"R1"）
- `x`, `y`, `z`: 3D 位置坐标
- `group`: 分区归属（用于着色）
- `size`: 节点大小（基于加权度数的对数）
- `color`: 十六进制颜色字符串

### 3. `VizEdge` - 可视化边

**目的：** 封装边的视觉属性。

**属性设计：**
- `source`, `target`: 端点索引
- `weight`: 连接权重
- `is_cut`: 是否为割边（跨分区）
- `color`: 十六进制颜色（割边红色，普通边灰色）

### 4. 分区着色方案

**目的：** 为不同功能模块分配可区分的颜色。

**调色板（8 色）：**
```rust
const GROUP_COLORS: &[&str] = &[
    "#4285f4", // Blue
    "#ea4335", // Red
    "#fbbc05", // Yellow
    "#34a853", // Green
    "#ff6d01", // Orange
    "#46bdc6", // Teal
    "#7b1fa2", // Purple
    "#c2185b", // Pink
];
```

### 5. `to_viz_graph` - WASM 导出函数

**目的：** 提供 JavaScript 可直接调用的转换接口。

---

## 具体技术实现

### 3.1 可视化图构建流程

```rust
pub fn create_viz_graph(graph: &BrainGraph) -> VizGraph {
    let n = graph.num_nodes;
    
    // 1. 计算 mincut 分区（如果图足够小）
    let mincut_result = if n > 0 && n <= 500 {
        wasm_mincut(graph).ok()
    } else {
        None
    };
    
    // 2. 构建分区成员映射
    let mut node_group = vec![0usize; n];
    if let Some(ref mc) = mincut_result {
        for &idx in &mc.partition_b {
            if idx < n {
                node_group[idx] = 1;
            }
        }
    }
    
    // 3. 生成节点（圆形初始布局）
    let mut nodes = Vec::with_capacity(n);
    for i in 0..n {
        let angle = 2.0 * std::f64::consts::PI * (i as f64) / (n.max(1) as f64);
        let radius = 100.0;
        let group = node_group[i];
        let degree = graph.node_degree(i);
        
        nodes.push(VizNode {
            id: i,
            label: format!("R{}", i),
            x: radius * angle.cos(),
            y: radius * angle.sin(),
            z: 0.0,
            group,
            size: (degree + 1.0).ln(),  // 对数缩放
            color: GROUP_COLORS[group % GROUP_COLORS.len()].to_string(),
        });
    }
    
    // 4. 构建割边集合（用于快速查找）
    let cut_edge_set: HashSet<(usize, usize)> = mincut_result
        .as_ref()
        .map(|mc| {
            mc.cut_edges
                .iter()
                .flat_map(|&(s, t, _)| vec![(s, t), (t, s)])
                .collect()
        })
        .unwrap_or_default();
    
    // 5. 生成边（标记割边）
    let mut edges = Vec::with_capacity(graph.edges.len());
    let mut cut_edge_indices = Vec::new();
    
    for (idx, edge) in graph.edges.iter().enumerate() {
        let is_cut = cut_edge_set.contains(&(edge.source, edge.target));
        if is_cut {
            cut_edge_indices.push(idx);
        }
        edges.push(VizEdge {
            source: edge.source,
            target: edge.target,
            weight: edge.weight,
            is_cut,
            color: if is_cut { "#ff0000".to_string() } else { "#999999".to_string() },
        });
    }
    
    // 6. 组装结果
    VizGraph {
        nodes,
        edges,
        partitions: mincut_result.map(|mc| vec![mc.partition_a, mc.partition_b]),
        cut_edges: if cut_edge_indices.is_empty() { None } else { Some(cut_edge_indices) },
    }
}
```

### 3.2 布局算法

**圆形初始布局：**

```rust
let angle = 2.0 * PI * (i as f64) / (n.max(1) as f64);
x = radius * angle.cos();
y = radius * angle.sin();
z = 0.0;
```

**设计考量：**
- 提供一致的初始位置，便于 D3.js 力导向模拟收敛
- 圆形布局避免初始重叠
- 固定半径 100.0，与 D3.js 默认尺度匹配

**大小映射：**
```rust
size = (degree + 1.0).ln()
```
- 使用对数缩放避免高度数节点过大
- +1.0 确保零度节点也有可见大小

### 3.3 割边检测优化

**双向哈希集合：**

```rust
// 存储 (source, target) 和 (target, source) 两种方向
mc.cut_edges
    .iter()
    .flat_map(|&(s, t, _)| vec![(s, t), (t, s)])
    .collect::<HashSet<_>>()
```

**目的：** O(1) 时间复杂度判断任意方向的边是否为割边。

### 3.4 WASM 绑定

```rust
#[wasm_bindgen]
pub fn to_viz_graph(json_graph: &str) -> Result<JsValue, JsError> {
    let graph: BrainGraph = serde_json::from_str(json_graph)
        .map_err(|e| JsError::new(&e.to_string()))?;
    let viz = create_viz_graph(&graph);
    serde_wasm_bindgen::to_value(&viz)
        .map_err(|e| JsError::new(&e.to_string()))
}
```

---

## 关键代码路径与文件引用

### 类型定义

| 类型 | 行号 | 字段 | 说明 |
|------|------|------|------|
| `VizGraph` | 15-24 | nodes, edges, partitions, cut_edges | 顶层可视化结构 |
| `VizNode` | 27-45 | id, label, x, y, z, group, size, color | 节点视觉属性 |
| `VizEdge` | 48-60 | source, target, weight, is_cut, color | 边视觉属性 |

### 常量定义

| 常量 | 行号 | 值 | 说明 |
|------|------|-----|------|
| `GROUP_COLORS` | 63-72 | 8 色数组 | 分区调色板 |

### 函数清单

| 函数 | 行号 | 输入 | 输出 | 说明 |
|------|------|------|------|------|
| `create_viz_graph` | 75-160 | `&BrainGraph` | `VizGraph` | 核心转换函数 |
| `to_viz_graph` | 163-169 | `&str` (JSON) | `Result<JsValue, JsError>` | WASM 绑定 |

### 内部依赖

```
viz_data.rs
└── graph_wasm::wasm_mincut    [用于分区计算]
```

### 外部类型依赖

| 类型 | 来源 | 用途 |
|------|------|------|
| `BrainGraph` | `ruv_neural_core::graph` | 输入数据结构 |
| `MincutResult` | `ruv_neural_core::topology` (通过 graph_wasm) | 分区信息 |

---

## 依赖与外部交互

### 与 JavaScript 可视化库的交互

**D3.js 使用示例：**

```javascript
import { to_viz_graph } from './ruv_neural_wasm.js';

// 转换脑图数据
const vizData = to_viz_graph(brainGraphJson);

// D3.js 力导向模拟
const simulation = d3.forceSimulation(vizData.nodes)
    .force("link", d3.forceLink(vizData.edges).id(d => d.id))
    .force("charge", d3.forceManyBody())
    .force("center", d3.forceCenter(width / 2, height / 2));

// 渲染节点（使用预计算的颜色和大小）
const node = svg.selectAll(".node")
    .data(vizData.nodes)
    .enter().append("circle")
    .attr("r", d => d.size)
    .attr("fill", d => d.color);

// 高亮割边
const link = svg.selectAll(".link")
    .data(vizData.edges)
    .enter().append("line")
    .attr("stroke", d => d.color)
    .attr("stroke-width", d => d.is_cut ? 3 : 1);
```

**Three.js 使用示例：**

```javascript
// 3D 节点位置直接使用 vizData.nodes 的 x, y, z
vizData.nodes.forEach(node => {
    const geometry = new THREE.SphereGeometry(node.size, 32, 32);
    const material = new THREE.MeshBasicMaterial({ color: node.color });
    const sphere = new THREE.Mesh(geometry, material);
    sphere.position.set(node.x, node.y, node.z);
    scene.add(sphere);
});
```

### 数据流

```
BrainGraph (Rust)
    ↓ create_viz_graph
VizGraph (Rust)
    ↓ serde_wasm_bindgen::to_value
JsValue (WASM)
    ↓ JavaScript 访问
JavaScript Object
    ↓ D3.js/Three.js 渲染
可视化输出
```

---

## 风险、边界与改进建议

### 已知风险

1. **mincut 计算开销**
   - 每次调用都重新计算 mincut，O(V³) 复杂度
   - 大图（接近 500 节点）可能导致 UI 卡顿
   - **缓解：** 添加缓存机制；支持异步计算

2. **固定调色板限制**
   - 仅支持 8 种颜色，多分区场景下颜色重复
   - **场景：** 多尺度模块度检测可能产生 >8 个模块
   - **缓解：** 动态生成颜色；使用色轮算法

3. **布局初始化局限**
   - 圆形布局可能不是最优初始状态
   - 复杂拓扑结构下力导向模拟收敛慢
   - **缓解：** 实现谱布局作为初始位置

4. **内存分配**
   - 每个节点/边都分配新的 `String` 用于颜色
   - 大图场景下 GC 压力
   - **缓解：** 使用颜色索引而非字符串；预分配容量

### 边界条件

| 边界 | 行为 |
|------|------|
| 空图（n=0） | 返回空 nodes/edges，partitions=None |
| 单节点图 | 节点位于 (radius, 0, 0)，无割边 |
| 图 >500 节点 | mincut 跳过，所有节点 group=0 |
| 无边图 | 所有边列表为空，cut_edges=None |
| 全连通图 | 无割边（mincut 值为 0） |

### 改进建议

1. **布局算法增强**
   - 实现谱布局（使用 `graph_wasm::wasm_embed` 的 2D/3D 坐标）
   - 支持力导向模拟的初始温度配置
   - 添加基于解剖位置的布局（使用 MNI 坐标）

2. **视觉编码扩展**
   - 支持边粗细映射（基于权重）
   - 添加节点透明度通道（基于置信度）
   - 实现动态颜色映射（基于激活水平）

3. **性能优化**
   - 添加 `VizGraph` 缓存，避免重复计算
   - 实现增量更新（仅更新变化的部分）
   - 使用 `&str` 替代 `String` 减少分配

4. **功能扩展**
   - 支持时序动画（`BrainGraphSequence` → `VizGraph` 序列）
   - 添加交互状态（选中、悬停、高亮）
   - 实现层次化可视化（多尺度脑网络）

5. **API 改进**
   - 添加配置选项（调色板、布局参数、大小范围）
   - 支持部分更新（仅重新计算布局或颜色）
   - 添加元数据传递（节点标签、解剖名称）

### 测试覆盖分析

现有测试（171-247 行）覆盖：
- ✅ 基本图转换
- ✅ JSON 序列化
- ✅ 节点位置生成
- ✅ 割边标记

**缺失测试：**
- 大图（>500 节点）处理
- 空图边界
- 颜色分配正确性（多分区）
- 性能基准（大图的转换时间）
- 与 D3.js/Three.js 的集成测试

### 与前端框架的集成建议

1. **React/Vue 组件**
   - 封装 `to_viz_graph` 调用为 hook/composable
   - 使用 `useMemo` 缓存转换结果
   - 响应式更新 on graph change

2. **实时更新优化**
   - 使用 `requestAnimationFrame` 节流更新
   - 实现平滑过渡动画（tweening）
   - 考虑使用 Web Worker 后台计算

3. **可访问性**
   - 添加 ARIA 标签支持
   - 提供键盘导航
   - 支持高对比度模式
