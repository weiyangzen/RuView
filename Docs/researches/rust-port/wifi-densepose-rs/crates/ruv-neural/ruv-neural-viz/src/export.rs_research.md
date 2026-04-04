# export.rs 研究报告

## 场景与职责

`export.rs` 是 `ruv-neural-viz` crate 的数据导出模块，负责将脑网络数据转换为多种外部工具和格式。主要应用场景包括：

1. **Web 可视化**：导出 D3.js 兼容的 JSON，支持交互式网络图
2. **图可视化工具**：生成 Graphviz DOT 格式，可用 dot/neato 渲染
3. **网络分析软件**：导出 GEXF 格式，支持 Gephi 等专业工具
4. **数据分析**：CSV 格式导出时序指标，支持 Excel/R/Python 分析
5. **科研出版**：生成可直接插入论文的矢量图

## 功能点目的

### 1. D3.js JSON 导出 (`to_d3_json`)

生成适合 D3.js force-directed 布局的 JSON：
- 节点包含 3D 坐标 (x, y, z)
- 边使用 D3 标准格式 (source, target, weight)
- 支持自定义布局输入

### 2. Graphviz DOT 导出 (`to_dot`)

生成 Graphviz 图描述语言：
- 使用 `neato` 布局引擎
- 节点样式：圆形、填充色
- 边线宽与权重成正比

### 3. CSV 时间线导出 (`timeline_to_csv`)

导出拓扑指标时间序列：
- 标准 CSV 格式，带标题行
- 包含 8 个指标列
- 支持时间戳对齐

### 4. GEXF 导出 (`to_gexf`)

生成 Gephi 交换格式：
- 符合 GEXF 1.3 规范
- 支持静态无向图
- 包含元数据（创建者、描述）

## 具体技术实现

### 1. D3.js JSON 格式

```rust
pub fn to_d3_json(graph: &BrainGraph, layout: &[[f64; 3]]) -> String {
    // 节点格式: {"id": 0, "x": 1.0, "y": 2.0, "z": 3.0}
    let mut nodes = Vec::new();
    for (i, pos) in layout.iter().enumerate() {
        nodes.push(format!(
            r#"    {{"id": {}, "x": {:.6}, "y": {:.6}, "z": {:.6}}}"#,
            i, pos[0], pos[1], pos[2]
        ));
    }
    
    // 边格式: {"source": 0, "target": 1, "weight": 0.5}
    let mut links = Vec::new();
    for edge in &graph.edges {
        links.push(format!(
            r#"    {{"source": {}, "target": {}, "weight": {:.6}}}"#,
            edge.source, edge.target, edge.weight
        ));
    }
    
    // 组装 JSON
    format!(
        "{{\n  \"nodes\": [\n{}\n  ],\n  \"links\": [\n{}\n  ]\n}}",
        nodes.join(",\n"),
        links.join(",\n")
    )
}
```

**输出示例**：
```json
{
  "nodes": [
    {"id": 0, "x": 0.000000, "y": 0.000000, "z": 0.000000},
    {"id": 1, "x": 1.000000, "y": 0.000000, "z": 0.000000}
  ],
  "links": [
    {"source": 0, "target": 1, "weight": 0.800000}
  ]
}
```

### 2. Graphviz DOT 格式

```rust
pub fn to_dot(graph: &BrainGraph) -> String {
    let mut out = String::new();
    out.push_str("graph brain {\n");
    out.push_str("  layout=neato;\n");  // 使用 neato 布局
    out.push_str("  node [shape=circle, style=filled, fillcolor=\"#6699CC\"];\n\n");
    
    // 节点定义
    for i in 0..graph.num_nodes {
        out.push_str(&format!("  n{} [label=\"{}\"];\n", i, i));
    }
    
    // 边定义，线宽与权重成正比
    for edge in &graph.edges {
        out.push_str(&format!(
            "  n{} -- n{} [penwidth={:.2}, label=\"{:.3}\"];\n",
            edge.source,
            edge.target,
            (edge.weight * 3.0).clamp(0.5, 5.0),  // 线宽范围 0.5-5.0
            edge.weight
        ));
    }
    
    out.push_str("}\n");
    out
}
```

**输出示例**：
```dot
graph brain {
  layout=neato;
  node [shape=circle, style=filled, fillcolor="#6699CC"];

  n0 [label="0"];
  n1 [label="1"];

  n0 -- n1 [penwidth=2.40, label="0.800"];
}
```

### 3. CSV 时间线格式

```rust
pub fn timeline_to_csv(timeline: &[(f64, TopologyMetrics)]) -> String {
    let mut out = String::new();
    // 标题行
    out.push_str(
        "timestamp,global_mincut,modularity,global_efficiency,\
         local_efficiency,graph_entropy,fiedler_value,num_modules\n"
    );
    
    // 数据行
    for (t, m) in timeline {
        out.push_str(&format!(
            "{:.6},{:.6},{:.6},{:.6},{:.6},{:.6},{:.6},{}\n",
            t,
            m.global_mincut,
            m.modularity,
            m.global_efficiency,
            m.local_efficiency,
            m.graph_entropy,
            m.fiedler_value,
            m.num_modules,
        ));
    }
    out
}
```

**输出示例**：
```csv
imestamp,global_mincut,modularity,global_efficiency,local_efficiency,graph_entropy,fiedler_value,num_modules
0.000000,1.000000,0.500000,0.400000,0.300000,2.000000,0.100000,3
1.000000,1.500000,0.600000,0.450000,0.350000,2.100000,0.120000,4
```

### 4. GEXF 格式

```rust
pub fn to_gexf(graph: &BrainGraph) -> String {
    let mut out = String::new();
    out.push_str("<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n");
    out.push_str("<gexf xmlns=\"http://gexf.net/1.3\" version=\"1.3\">\n");
    out.push_str("  <meta>\n");
    out.push_str("    <creator>ruv-neural-viz</creator>\n");
    out.push_str("    <description>Brain connectivity graph</description>\n");
    out.push_str("  </meta>\n");
    out.push_str("  <graph mode=\"static\" defaultedgetype=\"undirected\">\n");
    
    // 节点列表
    out.push_str("    <nodes>\n");
    for i in 0..graph.num_nodes {
        out.push_str(&format!(
            "      <node id=\"{}\" label=\"region_{}\"/>\n",
            i, i
        ));
    }
    out.push_str("    </nodes>\n");
    
    // 边列表
    out.push_str("    <edges>\n");
    for (idx, edge) in graph.edges.iter().enumerate() {
        out.push_str(&format!(
            "      <edge id=\"{}\" source=\"{}\" target=\"{}\" weight=\"{:.6}\"/>\n",
            idx, edge.source, edge.target, edge.weight
        ));
    }
    out.push_str("    </edges>\n");
    
    out.push_str("  </graph>\n");
    out.push_str("</gexf>\n");
    out
}
```

**输出示例**：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<gexf xmlns="http://gexf.net/1.3" version="1.3">
  <meta>
    <creator>ruv-neural-viz</creator>
    <description>Brain connectivity graph</description>
  </meta>
  <graph mode="static" defaultedgetype="undirected">
    <nodes>
      <node id="0" label="region_0"/>
    </nodes>
    <edges>
      <edge id="0" source="0" target="1" weight="0.800000"/>
    </edges>
  </graph>
</gexf>
```

## 关键代码路径与文件引用

### 外部依赖

| Crate | 模块 | 用途 |
|-------|------|------|
| `ruv-neural-core` | `graph::BrainGraph` | 输入脑图数据 |
| `ruv-neural-core` | `topology::TopologyMetrics` | 时序指标数据 |

### 数据结构引用

```rust
// 来自 ruv-neural-core/src/graph.rs
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,
    pub window_duration_s: f64,
    pub atlas: Atlas,
}

pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,
    pub frequency_band: FrequencyBand,
}

// 来自 ruv-neural-core/src/topology.rs
pub struct TopologyMetrics {
    pub global_mincut: f64,
    pub modularity: f64,
    pub global_efficiency: f64,
    pub local_efficiency: f64,
    pub graph_entropy: f64,
    pub fiedler_value: f64,
    pub num_modules: usize,
    pub timestamp: f64,
}
```

### 方法调用关系

```
to_d3_json()
  ├── BrainGraph::edges.iter()
  └── layout: &[[f64; 3]] (外部传入)

to_dot()
  ├── BrainGraph::num_nodes
  └── BrainGraph::edges.iter()

timeline_to_csv()
  └── TopologyMetrics 字段访问

to_gexf()
  ├── BrainGraph::num_nodes
  └── BrainGraph::edges.iter()
```

## 依赖与外部交互

### 输入接口

| 函数 | 输入类型 | 说明 |
|------|----------|------|
| `to_d3_json` | `&BrainGraph, &[[f64; 3]]` | 脑图 + 3D 布局坐标 |
| `to_dot` | `&BrainGraph` | 脑图（自包含布局） |
| `timeline_to_csv` | `&[(f64, TopologyMetrics)]` | 时间戳+指标元组序列 |
| `to_gexf` | `&BrainGraph` | 脑图 |

### 输出格式

| 函数 | 格式 | 用途 |
|------|------|------|
| `to_d3_json` | JSON | D3.js 可视化 |
| `to_dot` | DOT | Graphviz 渲染 |
| `timeline_to_csv` | CSV | 数据分析 |
| `to_gexf` | XML/GEXF | Gephi 分析 |

### 测试覆盖

| 测试 | 验证内容 |
|------|----------|
| `d3_json_valid` | JSON 可解析性、节点/边数量 |
| `dot_valid_format` | DOT 语法结构、边定义 |
| `csv_header_and_rows` | CSV 标题行、数据行数量 |
| `gexf_valid_structure` | XML 结构、节点/边标签 |

## 风险、边界与改进建议

### 当前风险

1. **手动 JSON 构造**：使用 `format!` 手动构造 JSON，存在注入风险
   ```rust
   // 当前实现：如果标签包含特殊字符可能出错
   format!(r#"{{"id": {}, "x": {:.6}, ...}}"#, i, pos[0])
   ```

2. **无布局回退**：`to_d3_json` 要求外部提供布局，无默认策略

3. **DOT 编码问题**：节点标签未转义 `"` 等特殊字符

4. **GEXF 不完整**：未包含节点/边的可视化属性（颜色、大小等）

5. **浮点精度**：所有浮点使用 `{:.6}` 格式化，可能丢失精度或产生尾随零

### 边界条件

1. **空图处理**：所有函数正确处理空节点/边列表
2. **单节点图**：DOT/GEXF 生成有效但无边的图
3. **CSV 空序列**：生成仅包含标题行的 CSV

### 改进建议

1. **使用 serde 序列化 JSON**
   ```rust
   #[derive(Serialize)]
   struct D3Node { id: usize, x: f64, y: f64, z: f64 }
   #[derive(Serialize)]
   struct D3Graph { nodes: Vec<D3Node>, links: Vec<D3Edge> }
   
   pub fn to_d3_json(graph: &BrainGraph, layout: &[[f64; 3]]) -> String {
       let graph = D3Graph { ... };
       serde_json::to_string_pretty(&graph).unwrap()
   }
   ```

2. **添加更多导出格式**
   ```rust
   pub fn to_graphml(graph: &BrainGraph) -> String;  // GraphML 格式
   pub fn to_pajek(graph: &BrainGraph) -> String;    // Pajek .net 格式
   pub fn to_matrix_market(graph: &BrainGraph) -> String;  // Matrix Market
   ```

3. **支持节点/边属性**
   ```rust
   pub fn to_d3_json_with_attrs(
       graph: &BrainGraph,
       layout: &[[f64; 3]],
       node_colors: &[[u8; 3]],
       node_sizes: &[f64],
   ) -> String;
   ```

4. **流式 CSV 导出**
   ```rust
   pub fn timeline_to_csv_writer<W: Write>(
       timeline: &[(f64, TopologyMetrics)],
       writer: &mut W
   ) -> Result<()>;
   ```

5. **布局集成**
   ```rust
   pub fn to_d3_json_auto_layout(graph: &BrainGraph) -> String {
       let layout = ForceDirectedLayout::new().compute(graph);
       to_d3_json(graph, &layout)
   }
   ```

6. **批量导出 API**
   ```rust
   pub fn export_sequence(
       sequence: &BrainGraphSequence,
       format: ExportFormat,
       output_dir: &Path,
   ) -> Result<Vec<PathBuf>>;
   ```

7. **压缩支持**
   ```rust
   pub fn to_gexf_gz(graph: &BrainGraph) -> Result<Vec<u8>>;  // gzip 压缩
   ```
