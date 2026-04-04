# export.rs 深度研究文档

## 1. 场景与职责

`export.rs` 是 rUv Neural CLI 的**脑连接图导出命令模块**，负责将脑连接图（BrainGraph）数据转换为多种外部可视化工具和分析软件兼容的格式。该模块是神经科学数据共享和可视化的关键桥梁，支持从研究环境到生产可视化工具的数据流转。

### 核心职责
- 加载脑连接图 JSON 数据
- 支持多种导出格式：D3.js JSON、Graphviz DOT、GEXF、CSV、RVF
- 生成符合各格式规范的标准化输出
- 提供格式特定的元数据和可视化属性

### 在系统中的位置
```
BrainGraph (JSON) → export.rs → [D3.js/DOT/GEXF/CSV/RVF]
                                    ↓
                         [可视化工具/分析软件]
```

### 支持的导出格式对比

| 格式 | 用途 | 工具支持 | 特点 |
|------|------|----------|------|
| D3.js JSON | Web 可视化 | D3.js, Web 应用 | 包含节点/链接结构，适合力导向图 |
| DOT | 静态图表 | Graphviz | 支持布局算法，可生成 PNG/PDF |
| GEXF | 网络分析 | Gephi, Sigma.js | 标准网络交换格式，支持动态网络 |
| CSV | 数据分析 | Excel, Python/R | 简单的边列表，便于统计分析 |
| RVF | RuVector 生态 | RuView 工具链 | 包含完整邻接矩阵的专用格式 |

## 2. 功能点目的

### 2.1 D3.js JSON 导出 (`export_d3`)
- **目的**：生成适合 D3.js 力导向图渲染的数据
- **结构**：
  ```json
  {
    "nodes": [{"id": 0, "degree": 1.5}, ...],
    "links": [{"source": 0, "target": 1, "weight": 0.8, "metric": "...", "band": "..."}, ...],
    "metadata": {...}
  }
  ```
- **节点属性**：id, degree（加权度）
- **链接属性**：source, target, weight, metric（连接度量类型）, band（频带）
- **元数据**：节点数、边数、密度、总权重、图谱类型、时间戳

### 2.2 Graphviz DOT 导出 (`export_dot`)
- **目的**：生成 Graphviz 可渲染的图描述
- **特性**：
  - 左到右布局（`rankdir=LR`）
  - 节点大小与度成正比（`width = 0.3 + degree * 0.1`）
  - 边线宽与权重成正比（`penwidth = 0.5 + weight * 2.0`）
  - 边标签显示权重值

### 2.3 GEXF 导出 (`export_gexf`)
- **目的**：生成 Gephi 兼容的图交换格式
- **规范**：GEXF 1.3 标准
- **结构**：
  - XML 声明和命名空间
  - 元数据（创建者、描述）
  - 节点列表（id, label）
  - 边列表（id, source, target, weight）

### 2.4 CSV 导出 (`export_csv`)
- **目的**：生成简单的边列表 CSV
- **格式**：`source,target,weight,metric,frequency_band`
- **用途**：数据分析、机器学习输入、电子表格处理

### 2.5 RVF 导出 (`export_rvf`)
- **目的**：RuVector File 格式，RuView 生态系统的专用格式
- **结构**：
  ```json
  {
    "format": "rvf",
    "version": 1,
    "data_type": "BrainGraph",
    "num_nodes": ...,
    "num_edges": ...,
    "atlas": ...,
    "timestamp": ...,
    "window_duration_s": ...,
    "adjacency": [[...], ...]  // 完整邻接矩阵
  }
  ```
- **特点**：包含完整的邻接矩阵，适合需要矩阵运算的场景

## 3. 具体技术实现

### 3.1 主入口函数

```rust
pub fn run(input: &str, format: &str, output: &str) -> Result<(), Box<dyn std::error::Error>>
```

**执行流程：**
1. 读取输入 JSON 文件
2. 解析为 `BrainGraph`
3. 根据格式字符串分发到对应导出函数
4. 写入输出文件
5. 打印导出摘要

**格式分发：**
```rust
let content = match format {
    "d3" => export_d3(&graph)?,
    "dot" => export_dot(&graph),
    "gexf" => export_gexf(&graph),
    "csv" => export_csv(&graph),
    "rvf" => export_rvf(&graph)?,
    _ => return Err(format!("Unknown format '{format}'...").into()),
};
```

### 3.2 D3.js JSON 实现

```rust
fn export_d3(graph: &BrainGraph) -> Result<String, Box<dyn std::error::Error>> {
    let nodes: Vec<serde_json::Value> = (0..graph.num_nodes)
        .map(|i| serde_json::json!({"id": i, "degree": graph.node_degree(i)}))
        .collect();

    let links: Vec<serde_json::Value> = graph.edges.iter()
        .map(|e| serde_json::json!({
            "source": e.source,
            "target": e.target,
            "weight": e.weight,
            "metric": format!("{:?}", e.metric),
            "band": format!("{:?}", e.frequency_band),
        }))
        .collect();

    let d3 = serde_json::json!({
        "nodes": nodes,
        "links": links,
        "metadata": { /* ... */ }
    });

    Ok(serde_json::to_string_pretty(&d3)?)
}
```

### 3.3 DOT 格式实现

```rust
fn export_dot(graph: &BrainGraph) -> String {
    let mut dot = String::from("graph brain {\n");
    dot.push_str("  rankdir=LR;\n");
    dot.push_str(&format!("  label=\"Brain Graph ({} nodes, {} edges)\";\n", ...));
    dot.push_str("  node [shape=circle];\n\n");

    // 节点定义
    for i in 0..graph.num_nodes {
        let degree = graph.node_degree(i);
        let size = 0.3 + degree * 0.1;
        dot.push_str(&format!("  n{i} [label=\"{i}\", width={size:.2}];\n"));
    }

    // 边定义
    for edge in &graph.edges {
        let penwidth = 0.5 + edge.weight * 2.0;
        dot.push_str(&format!(
            "  n{} -- n{} [penwidth={:.2}, label=\"{:.2}\"];\n",
            edge.source, edge.target, penwidth, edge.weight
        ));
    }

    dot.push_str("}\n");
    dot
}
```

### 3.4 GEXF 格式实现

```rust
fn export_gexf(graph: &BrainGraph) -> String {
    let mut gexf = String::from(r#"<?xml version="1.0" encoding="UTF-8"?>
<gexf xmlns="http://gexf.net/1.3" version="1.3">
  <meta>
    <creator>rUv Neural</creator>
    <description>Brain connectivity graph</description>
  </meta>
  <graph defaultedgetype="undirected">
    <nodes>
"#);

    for i in 0..graph.num_nodes {
        gexf.push_str(&format!("      <node id=\"{i}\" label=\"Region {i}\" />\n"));
    }

    gexf.push_str("    </nodes>\n    <edges>\n");

    for (idx, edge) in graph.edges.iter().enumerate() {
        gexf.push_str(&format!(
            "      <edge id=\"{idx}\" source=\"{}\" target=\"{}\" weight=\"{:.6}\" />\n",
            edge.source, edge.target, edge.weight
        ));
    }

    gexf.push_str("    </edges>\n  </graph>\n</gexf>\n");
    gexf
}
```

### 3.5 CSV 格式实现

```rust
fn export_csv(graph: &BrainGraph) -> String {
    let mut csv = String::from("source,target,weight,metric,frequency_band\n");
    for edge in &graph.edges {
        csv.push_str(&format!(
            "{},{},{:.6},{:?},{:?}\n",
            edge.source, edge.target, edge.weight, edge.metric, edge.frequency_band
        ));
    }
    csv
}
```

### 3.6 RVF 格式实现

```rust
fn export_rvf(graph: &BrainGraph) -> Result<String, Box<dyn std::error::Error>> {
    let rvf = serde_json::json!({
        "format": "rvf",
        "version": 1,
        "data_type": "BrainGraph",
        "num_nodes": graph.num_nodes,
        "num_edges": graph.edges.len(),
        "atlas": format!("{:?}", graph.atlas),
        "timestamp": graph.timestamp,
        "window_duration_s": graph.window_duration_s,
        "adjacency": graph.adjacency_matrix(),
    });
    Ok(serde_json::to_string_pretty(&rvf)?)
}
```

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BrainGraph` | `ruv_neural_core::graph::BrainGraph` | 核心图数据结构 |
| `serde_json` | 外部 crate | JSON 序列化 |

### 4.2 调用链

```
main.rs (CLI 解析)
  └── commands::export::run()
        ├── fs::read_to_string()          [标准库]
        ├── serde_json::from_str()        [serde]
        ├── export_d3/export_dot/...      [本地函数]
        └── fs::write()                   [标准库]
```

### 4.3 测试覆盖

**测试函数**：
- `export_d3_valid_json`：验证 D3 JSON 结构有效性
- `export_dot_format`：验证 DOT 语法
- `export_gexf_format`：验证 GEXF XML 结构
- `export_csv_format`：验证 CSV 格式
- `export_rvf_valid_json`：验证 RVF 结构
- `export_all_formats`：集成测试，验证所有格式

## 5. 依赖与外部交互

### 5.1 外部 Crate 依赖

| Crate | 用途 |
|-------|------|
| `std::fs` | 文件读写 |
| `serde_json` | JSON 序列化 |
| `ruv_neural_core` | BrainGraph 类型定义 |

### 5.2 格式规范参考

- **D3.js**：https://d3js.org/
- **Graphviz DOT**：https://graphviz.org/doc/info/lang.html
- **GEXF**：https://gephi.org/gexf/format/
- **RVF**：RuVector 项目内部规范

### 5.3 与 core crate 的交互

```rust
// BrainGraph 方法使用
impl BrainGraph {
    pub fn node_degree(&self, node: usize) -> f64;  // DOT 节点大小
    pub fn adjacency_matrix(&self) -> Vec<Vec<f64>>; // RVF 导出
}
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **格式字符串大小写敏感**
   - **风险**：用户可能输入 "D3" 或 "Dot" 导致失败
   - **建议**：统一转小写处理

2. **RVF 格式内存消耗**
   - **风险**：`adjacency_matrix()` 构建稠密矩阵，大图时内存消耗大
   - **缓解**：当前实现依赖 BrainGraph 的方法

3. **DOT 标签转义**
   - **风险**：如果节点 ID 或标签包含特殊字符（如引号），可能破坏 DOT 语法
   - **当前状态**：未进行转义处理

4. **GEXF ID 冲突**
   - **风险**：边 ID 使用枚举索引，在合并多个 GEXF 文件时可能冲突
   - **建议**：添加命名空间或哈希

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 空图（num_nodes = 0） | 生成空结构的有效格式文件 |
| 无边图 | 生成只有节点没有边的文件 |
| 单节点图 | DOT 生成单个节点，其他格式相应处理 |
| 超大图 | RVF 格式可能因邻接矩阵而内存溢出 |

### 6.3 改进建议

1. **格式名称大小写不敏感**
   ```rust
   let format = format.to_lowercase();
   match format.as_str() { ... }
   ```

2. **添加更多格式**
   - GraphML（另一种标准 XML 格式）
   - Pajek .net 格式
   - Cytoscape JSON

3. **DOT 安全转义**
   ```rust
   fn escape_dot_label(s: &str) -> String {
       s.replace('"', "\\\"").replace('\\', "\\\\")
   }
   ```

4. **流式 CSV 导出**
   - 对于大图，使用 `BufWriter` 流式写入
   - 避免一次性构建大字符串

5. **压缩支持**
   - 添加 `.gz` 自动压缩
   - 对 RVF 格式尤其有用（矩阵数据可压缩性好）

6. **元数据增强**
   - 添加导出时间戳
   - 添加软件版本信息
   - 添加导出参数记录

### 6.4 安全考虑

- **路径遍历**：未对输出路径进行验证，依赖操作系统权限
- **JSON 注入**：`serde_json` 自动处理特殊字符转义
- **XML 注入**：GEXF 导出使用格式化字符串，需确保节点/边 ID 为数字
