# ruv-neural-wasm 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-wasm/src`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-wasm` 是 **rUv Neural** 系统的 WebAssembly 绑定层，负责将 Rust 核心脑拓扑分析能力暴露给浏览器 JavaScript 环境。它是整个神经科学计算栈的**最前端暴露层**，连接高性能 Rust 算法与 Web 可视化生态。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **跨语言桥接** | 通过 `wasm-bindgen` 将 Rust 类型/函数转换为 JavaScript 可调用的接口 |
| **浏览器内脑图分析** | 在客户端直接执行 mincut、拓扑指标计算、谱嵌入，无需服务器往返 |
| **实时流处理** | 提供 WebSocket 友好的流式数据处理器，支持滑动窗口统计 |
| **可视化数据生成** | 将 `BrainGraph` 转换为 D3.js/Three.js 友好的 `VizGraph` 格式 |
| **RVF 文件 I/O** | 支持 RuVector File 格式的浏览器端加载与导出 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                        Browser (JavaScript)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   D3.js     │  │  WebSocket  │  │    Web App (React/Vue)  │  │
│  │  Three.js   │  │   Client    │  │                         │  │
│  └──────┬──────┘  └──────┬──────┘  └────────────┬────────────┘  │
└─────────┼────────────────┼──────────────────────┼───────────────┘
          │                │                      │
          ▼                ▼                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ruv-neural-wasm (WASM)                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  viz_data   │  │  streaming  │  │    graph_wasm + lib     │  │
│  │  (可视化)    │  │  (流处理)    │  │    (核心算法 WASM 适配)  │  │
│  └──────┬──────┘  └──────┬──────┘  └────────────┬────────────┘  │
└─────────┼────────────────┼──────────────────────┼───────────────┘
          │                │                      │
          └────────────────┴──────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ruv-neural-core (Rust)                        │
│         BrainGraph, TopologyMetrics, RvfFile, ...               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能模块概览

| 文件 | 功能 | 暴露的 JS 接口 |
|------|------|----------------|
| `lib.rs` | WASM 模块入口，核心功能聚合 | `init()`, `create_brain_graph()`, `compute_mincut()`, `compute_topology_metrics()`, `embed_graph()`, `decode_state()`, `load_rvf()`, `export_rvf()`, `version()` |
| `graph_wasm.rs` | 轻量级图算法实现 | `wasm_mincut()`, `wasm_topology_metrics()`, `wasm_embed()`, `wasm_decode()` |
| `streaming.rs` | 流式数据处理 | `StreamProcessor` (class) |
| `viz_data.rs` | 可视化数据转换 | `to_viz_graph()` |

### 2.2 各功能点详细说明

#### 2.2.1 脑图创建与解析 (`create_brain_graph`)

- **目的**: 将 JSON 字符串解析为 `BrainGraph` 对象，供后续分析使用
- **输入**: JSON 序列化的脑图数据
- **输出**: JavaScript 对象（通过 `serde_wasm_bindgen` 转换）

#### 2.2.2 最小割计算 (`compute_mincut`)

- **目的**: 计算脑图的全局最小割，识别功能模块边界
- **算法**: 简化的 Stoer-Wagner 算法（O(V³) 复杂度）
- **限制**: 最多支持 500 个节点（WASM 性能边界）
- **输出**: `MincutResult` 包含割值、分区 A/B、割边列表

#### 2.2.3 拓扑指标计算 (`compute_topology_metrics`)

- **目的**: 计算脑网络的全局拓扑特征
- **指标**: 
  - `global_mincut`: 全局最小割值
  - `modularity`: Newman-Girvan 模块度
  - `global_efficiency`: 全局效率（基于 Floyd-Warshall 最短路径）
  - `local_efficiency`: 局部效率（加权聚类系数近似）
  - `graph_entropy`: 图熵（边权重分布的香农熵）
  - `fiedler_value`: Fiedler 值（拉普拉斯矩阵第二小特征值近似）
  - `num_modules`: 检测到的模块数

#### 2.2.4 谱嵌入 (`embed_graph`)

- **目的**: 将脑图节点嵌入到低维向量空间，用于可视化或下游 ML
- **算法**: 幂迭代（Power Iteration）+ 放缩（Deflation）
- **优势**: 无需 LAPACK/BLAS 依赖，纯 Rust 实现适合 WASM
- **输出**: `NeuralEmbedding`（扁平化向量，长度 = num_nodes × dimension）

#### 2.2.5 认知状态解码 (`decode_state`)

- **目的**: 从拓扑指标推断认知状态
- **方法**: 基于阈值的启发式规则（非 ML 模型）
- **状态**: `Rest`, `Focused`, `MotorPlanning`, `SpeechProcessing`, `MemoryEncoding`, `MemoryRetrieval`, `Creative`, `Stressed`, `Fatigued`, `Sleep(N1/N2/N3/Rem)`, `Unknown`

#### 2.2.6 RVF 文件 I/O (`load_rvf` / `export_rvf`)

- **目的**: 支持 RuVector File 格式的浏览器端读写
- **格式**: 自定义二进制格式（Magic + Header + JSON Metadata + Payload）
- **用途**: 脑图数据的本地存储/加载、服务器同步

#### 2.2.7 流处理器 (`StreamProcessor`)

- **目的**: 处理实时神经数据流（如 WebSocket 传入的 EEG 样本）
- **机制**: 滑动窗口 + 步进（hop）
- **输出**: `WindowStats`（均值、方差、最小值、最大值、窗口索引）

#### 2.2.8 可视化数据生成 (`to_viz_graph`)

- **目的**: 将 `BrainGraph` 转换为前端可视化库友好的格式
- **特性**:
  - 自动计算 mincut 分区
  - 圆形初始布局（半径 100px）
  - 节点大小基于加权度的对数缩放
  - 割边高亮（红色）
  - 8 色分区调色板

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 WASM 模块结构

```rust
// lib.rs - 模块组织
pub mod graph_wasm;    // 图算法实现
pub mod streaming;     // 流处理
pub mod viz_data;      // 可视化数据
```

#### 3.1.2 核心依赖类型（来自 ruv-neural-core）

```rust
// BrainGraph: 脑连接图
pub struct BrainGraph {
    pub num_nodes: usize,
    pub edges: Vec<BrainEdge>,
    pub timestamp: f64,
    pub window_duration_s: f64,
    pub atlas: Atlas,
}

// BrainEdge: 连接边
pub struct BrainEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub metric: ConnectivityMetric,
    pub frequency_band: FrequencyBand,
}

// TopologyMetrics: 拓扑指标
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

// MincutResult: 最小割结果
pub struct MincutResult {
    pub cut_value: f64,
    pub partition_a: Vec<usize>,
    pub partition_b: Vec<usize>,
    pub cut_edges: Vec<(usize, usize, f64)>,
    pub timestamp: f64,
}
```

#### 3.1.3 WASM 特有类型

```rust
// graph_wasm.rs - 错误类型
pub struct WasmGraphError(pub String);

// streaming.rs - 流处理器
#[wasm_bindgen]
pub struct StreamProcessor {
    buffer: Vec<f64>,
    window_size: usize,
    step_size: usize,
    windows_emitted: u64,
}

// streaming.rs - 窗口统计
pub struct WindowStats {
    pub mean: f64,
    pub variance: f64,
    pub min: f64,
    pub max: f64,
    pub window_size: usize,
    pub window_index: u64,
}

// viz_data.rs - 可视化图
pub struct VizGraph {
    pub nodes: Vec<VizNode>,
    pub edges: Vec<VizEdge>,
    pub partitions: Option<Vec<Vec<usize>>>,
    pub cut_edges: Option<Vec<usize>>,
}

pub struct VizNode {
    pub id: usize,
    pub label: String,
    pub x: f64,
    pub y: f64,
    pub z: f64,
    pub group: usize,
    pub size: f64,
    pub color: String,
}

pub struct VizEdge {
    pub source: usize,
    pub target: usize,
    pub weight: f64,
    pub is_cut: bool,
    pub color: String,
}
```

### 3.2 关键算法流程

#### 3.2.1 Stoer-Wagner 最小割算法 (`wasm_mincut`)

```rust
// 伪代码表示核心流程
fn wasm_mincut(graph: &BrainGraph) -> Result<MincutResult, WasmGraphError> {
    // 1. 边界检查
    if n == 0 { return Err(...) }
    if n > 500 { return Err("Graph too large") }
    
    // 2. 构建邻接矩阵
    let mut adj = graph.adjacency_matrix();
    let mut merged: Vec<Vec<usize>> = (0..n).map(|i| vec![i]).collect();
    let mut active: Vec<bool> = vec![true; n];
    
    // 3. 执行 n-1 次最小割阶段
    for _ in 0..n-1 {
        // 最大邻接排序 (Maximum Adjacency Ordering)
        let mut in_set = vec![false; n];
        let mut w = vec![0.0f64; n];
        let mut order: Vec<usize> = Vec::with_capacity(active_nodes.len());
        
        for _ in 0..active_nodes.len() {
            // 选择 key 值最大的活跃节点
            let next = active_nodes.iter()
                .filter(|&&v| !in_set[v])
                .max_by(|&&a, &&b| w[a].partial_cmp(&w[b]).unwrap())
                .copied()
                .unwrap();
            
            in_set[next] = true;
            order.push(next);
            
            // 更新邻居 key 值
            for &v in &active_nodes {
                if !in_set[v] { w[v] += adj[next][v]; }
            }
        }
        
        // 4. 记录当前阶段割值
        let t = *order.last().unwrap();
        let cut_of_phase = w[t];
        if cut_of_phase < best_cut {
            best_cut = cut_of_phase;
            best_partition_a = merged[t].clone();
        }
        
        // 5. 合并最后两个节点
        let s = order[order.len() - 2];
        merged[s].extend(merged[t].clone());
        active[t] = false;
        
        // 6. 更新邻接矩阵
        for i in 0..n {
            adj[s][i] += adj[t][i];
            adj[i][s] += adj[i][t];
        }
    }
    
    // 7. 构建结果
    Ok(MincutResult { ... })
}
```

**复杂度分析**:
- 时间: O(V³) - 适合小型图（<500 节点）
- 空间: O(V²) - 邻接矩阵存储

#### 3.2.2 谱嵌入幂迭代 (`wasm_embed`)

```rust
// 伪代码表示核心流程
fn wasm_embed(graph: &BrainGraph, dimension: usize) -> Result<NeuralEmbedding, WasmGraphError> {
    // 1. 构建归一化拉普拉斯矩阵
    let degrees: Vec<f64> = (0..n).map(|i| adj[i].iter().sum()).collect();
    let d_inv_sqrt: Vec<f64> = degrees.iter()
        .map(|&d| if d > 0.0 { 1.0 / d.sqrt() } else { 0.0 })
        .collect();
    
    let mut laplacian = vec![vec![0.0f64; n]; n];
    for i in 0..n {
        for j in 0..n {
            if i == j { laplacian[i][j] = 1.0; }
            else { laplacian[i][j] = -adj[i][j] * d_inv_sqrt[i] * d_inv_sqrt[j]; }
        }
    }
    
    // 2. 转换为求最大特征值问题: inv_l = I - L
    let mut inv_l = vec![vec![0.0f64; n]; n];
    for i in 0..n {
        for j in 0..n {
            inv_l[i][j] = if i == j { 1.0 - laplacian[i][j] } else { -laplacian[i][j] };
        }
    }
    
    // 3. 幂迭代 + 放缩求前 dimension+1 个特征向量
    let mut eigenvectors: Vec<Vec<f64>> = Vec::new();
    for _ in 0..dimension + 1 {
        // 初始化随机向量（基于黄金比例）
        let mut v: Vec<f64> = (0..n)
            .map(|i| ((i as f64 + 1.0) * 0.618033988749895).fract() - 0.5)
            .collect();
        
        // 正交化（Gram-Schmidt）
        for ev in &eigenvectors {
            let dot: f64 = v.iter().zip(ev.iter()).map(|(a, b)| a * b).sum();
            for i in 0..n { v[i] -= dot * ev[i]; }
        }
        
        // 幂迭代（100 次）
        for _ in 0..100 {
            let mut w = vec![0.0f64; n];
            for i in 0..n { for j in 0..n { w[i] += inv_l[i][j] * v[j]; } }
            
            // 再次正交化
            for ev in &eigenvectors {
                let dot: f64 = w.iter().zip(ev.iter()).map(|(a, b)| a * b).sum();
                for i in 0..n { w[i] -= dot * ev[i]; }
            }
            
            // 归一化
            let norm: f64 = w.iter().map(|x| x * x).sum::<f64>().sqrt();
            if norm > 1e-12 { for x in w.iter_mut() { *x /= norm; } }
            
            v = w;
        }
        
        eigenvectors.push(v);
    }
    
    // 4. 跳过第一个特征向量（常数向量），取后续 dimension 个
    let embedding_vectors: Vec<&Vec<f64>> = eigenvectors.iter().skip(1).take(dimension).collect();
    
    // 5. 展平为 NeuralEmbedding
    let mut flat_embedding = Vec::with_capacity(n * dimension);
    for node in 0..n {
        for ev in &embedding_vectors { flat_embedding.push(ev[node]); }
    }
    
    NeuralEmbedding::new(flat_embedding, graph.timestamp, metadata)
}
```

#### 3.2.3 流处理器滑动窗口 (`StreamProcessor`)

```rust
// 伪代码表示核心流程
impl StreamProcessor {
    pub fn push_samples_native(&mut self, samples: &[f64]) -> Option<WindowStats> {
        // 1. 追加样本到缓冲区
        self.buffer.extend_from_slice(samples);
        
        // 2. 检查是否达到窗口大小
        if self.buffer.len() >= self.window_size {
            let window = &self.buffer[..self.window_size];
            
            // 3. 计算窗口统计
            let stats = compute_window_stats(window, self.windows_emitted);
            self.windows_emitted += 1;
            
            // 4. 滑动窗口（移除 step_size 个样本）
            let drain_count = self.step_size.min(self.buffer.len());
            self.buffer.drain(..drain_count);
            
            Some(stats)
        } else {
            None
        }
    }
}

fn compute_window_stats(window: &[f64], window_index: u64) -> WindowStats {
    let n = window.len() as f64;
    let sum: f64 = window.iter().sum();
    let mean = sum / n;
    let variance = window.iter().map(|x| (x - mean).powi(2)).sum::<f64>() / n;
    let min = window.iter().cloned().fold(f64::INFINITY, f64::min);
    let max = window.iter().cloned().fold(f64::NEG_INFINITY, f64::max);
    
    WindowStats { mean, variance, min, max, window_size: window.len(), window_index }
}
```

#### 3.2.4 可视化数据生成 (`create_viz_graph`)

```rust
// 伪代码表示核心流程
fn create_viz_graph(graph: &BrainGraph) -> VizGraph {
    // 1. 计算 mincut 分区（如果图足够小）
    let mincut_result = if n > 0 && n <= 500 { wasm_mincut(graph).ok() } else { None };
    
    // 2. 构建节点分组映射
    let mut node_group = vec![0usize; n];
    if let Some(ref mc) = mincut_result {
        for &idx in &mc.partition_b { if idx < n { node_group[idx] = 1; } }
    }
    
    // 3. 生成节点（圆形布局）
    let mut nodes = Vec::with_capacity(n);
    for i in 0..n {
        let angle = 2.0 * PI * (i as f64) / (n.max(1) as f64);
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
            color: GROUP_COLORS[group % 8].to_string(),
        });
    }
    
    // 4. 构建边（标记割边）
    let cut_edge_set: HashSet<(usize, usize)> = mincut_result.as_ref()
        .map(|mc| mc.cut_edges.iter().flat_map(|&(s, t, _)| vec![(s, t), (t, s)]).collect())
        .unwrap_or_default();
    
    let mut edges = Vec::with_capacity(graph.edges.len());
    let mut cut_edge_indices = Vec::new();
    
    for (idx, edge) in graph.edges.iter().enumerate() {
        let is_cut = cut_edge_set.contains(&(edge.source, edge.target));
        if is_cut { cut_edge_indices.push(idx); }
        
        edges.push(VizEdge {
            source: edge.source,
            target: edge.target,
            weight: edge.weight,
            is_cut,
            color: if is_cut { "#ff0000".to_string() } else { "#999999".to_string() },
        });
    }
    
    VizGraph { nodes, edges, partitions, cut_edges: ... }
}
```

### 3.3 协议与接口

#### 3.3.1 WASM-JS 绑定协议

| Rust 装饰器 | JavaScript 映射 | 说明 |
|-------------|-----------------|------|
| `#[wasm_bindgen(start)]` | 模块初始化时自动调用 | 设置 panic hook |
| `#[wasm_bindgen]` | 全局函数 | 暴露为模块方法 |
| `#[wasm_bindgen(constructor)]` | JavaScript `new` | 类构造函数 |
| `JsValue` | JavaScript 任意值 | 通过 `serde_wasm_bindgen` 序列化 |
| `JsError` | JavaScript Error | 错误传递 |

#### 3.3.2 RVF 文件格式协议

```
┌─────────────────────────────────────────────────────────────────┐
│                        RVF File Format                           │
├─────────────────────────────────────────────────────────────────┤
│  Offset  │  Size  │  Field                                       │
├─────────────────────────────────────────────────────────────────┤
│  0       │  4     │  Magic: b"RVF\x01"                          │
│  4       │  1     │  Version (u8)                                │
│  5       │  1     │  Data Type Tag (u8)                          │
│  6       │  8     │  Num Entries (u64 LE)                        │
│  14      │  4     │  Embedding Dim (u32 LE)                      │
│  18      │  4     │  Metadata JSON Length (u32 LE)               │
├─────────────────────────────────────────────────────────────────┤
│  22      │  var   │  JSON Metadata                               │
├─────────────────────────────────────────────────────────────────┤
│  22+meta │  var   │  Binary Payload                              │
└─────────────────────────────────────────────────────────────────┘
```

**Data Type Tags**:
- `0`: BrainGraph
- `1`: NeuralEmbedding
- `2`: TopologyMetrics
- `3`: MincutResult
- `4`: TimeSeriesChunk

#### 3.3.3 认知状态解码规则

```rust
// 决策树逻辑（简化表示）
if modularity > 0.5 && efficiency < 0.3 {
    if entropy < 1.0 { Sleep(N3) }
    else { Rest }
} else if modularity < 0.3 && efficiency > 0.6 {
    if fiedler > 0.5 { Focused }
    else { Creative }
} else if entropy > 3.0 {
    if efficiency > 0.5 { MemoryRetrieval }
    else { MemoryEncoding }
} else if modularity > 0.3 && modularity < 0.5 {
    if efficiency > 0.5 { MotorPlanning }
    else { SpeechProcessing }
} else if fiedler > 0.7 && entropy < 1.5 { Stressed }
else if fiedler < 0.2 && entropy < 1.5 { Fatigued }
else { Unknown }
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-wasm/
├── Cargo.toml              # 包配置：cdylib/rlib 双模式
├── src/
│   ├── lib.rs              # 305 行：WASM 入口，8 个暴露函数
│   ├── graph_wasm.rs       # 738 行：4 个核心算法 + 4 个辅助函数
│   ├── streaming.rs        # 217 行：StreamProcessor 实现
│   └── viz_data.rs         # 247 行：可视化数据转换
└── README.md               # 使用文档
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号范围 | 关键函数/结构 |
|------|------|----------|---------------|
| 模块初始化 | `lib.rs` | 34-38 | `init()` |
| 脑图创建 | `lib.rs` | 49-54 | `create_brain_graph()` |
| 最小割计算 | `lib.rs` | 66-72 | `compute_mincut()` → `wasm_mincut()` |
| 拓扑指标 | `lib.rs` | 85-91 | `compute_topology_metrics()` → `wasm_topology_metrics()` |
| 谱嵌入 | `lib.rs` | 104-110 | `embed_graph()` → `wasm_embed()` |
| 状态解码 | `lib.rs` | 123-129 | `decode_state()` → `wasm_decode()` |
| RVF 加载 | `lib.rs` | 141-146 | `load_rvf()` |
| RVF 导出 | `lib.rs` | 157-179 | `export_rvf()` |
| Stoer-Wagner | `graph_wasm.rs` | 28-139 | `wasm_mincut()` |
| 全局效率 | `graph_wasm.rs` | 404-449 | `compute_global_efficiency()` |
| Fiedler 近似 | `graph_wasm.rs` | 453-523 | `approximate_fiedler()` |
| 模块度估计 | `graph_wasm.rs` | 526-562 | `estimate_modularity()` |
| 局部效率 | `graph_wasm.rs` | 565-606 | `compute_local_efficiency()` |
| 流处理器构造 | `streaming.rs` | 51-60 | `StreamProcessor::new()` |
| 样本推送 | `streaming.rs` | 68-71, 102-118 | `push_samples()` / `push_samples_native()` |
| 窗口统计 | `streaming.rs` | 122-146 | `compute_window_stats()` |
| 可视化生成 | `viz_data.rs` | 75-160 | `create_viz_graph()` |
| JS 可视化接口 | `viz_data.rs` | 163-169 | `to_viz_graph()` |

### 4.3 测试覆盖

| 文件 | 测试数量 | 关键测试 |
|------|----------|----------|
| `lib.rs` | 8 个 | `test_rvf_round_trip`, `test_decode_state_from_metrics`, `test_embed_graph_produces_correct_dimensions` |
| `graph_wasm.rs` | 7 个 | `test_wasm_mincut_finds_cut`, `test_wasm_mincut_empty_graph`, `test_wasm_embed` |
| `streaming.rs` | 6 个 | `test_stream_processor_emits_on_full_window`, `test_multiple_windows` |
| `viz_data.rs` | 4 个 | `test_viz_graph_creation`, `test_cut_edges_marked` |

---

## 5. 依赖与外部交互

### 5.1 依赖关系图

```
ruv-neural-wasm
│
├─► ruv-neural-core (workspace)
│   ├─► BrainGraph, BrainEdge
│   ├─► TopologyMetrics, MincutResult, CognitiveState
│   ├─► NeuralEmbedding, EmbeddingMetadata
│   ├─► RvfFile, RvfDataType
│   ├─► Atlas, FrequencyBand
│   └─► RuvNeuralError
│
├─► wasm-bindgen 0.2
│   └─► #[wasm_bindgen], JsValue, JsError
│
├─► serde-wasm-bindgen 0.6
│   └─► to_value(), from_value()
│
├─► serde (workspace)
│   └─► Serialize, Deserialize
│
├─► serde_json (workspace)
│   └─► JSON 序列化
│
├─► js-sys (workspace)
│   └─► JavaScript 互操作
│
└─► web-sys (workspace)
    └─► Web API 绑定
```

### 5.2 外部调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| 浏览器 JavaScript | `wasm_bindgen` 生成绑定 | 前端可视化应用 |
| Node.js (潜在) | WASM 模块加载 | 服务端渲染/测试 |
| `ruv-neural-viz` | 可能复用 `viz_data` 逻辑 | 可视化数据生成 |

### 5.3 被调用方（下游依赖）

该 crate 为叶节点 crate，无下游 Rust 依赖。输出通过 WASM 接口被 JavaScript 消费。

### 5.4 配置与构建

**Cargo.toml 关键配置**:
```toml
[lib]
crate-type = ["cdylib", "rlib"]  # 同时支持 WASM 动态库和 Rust 静态库

[features]
default = []
console_error_panic_hook = []    # 可选：panic 时输出到浏览器控制台
```

**构建命令**:
```bash
# WASM 目标构建
cargo build -p ruv-neural-wasm --target wasm32-unknown-unknown --release

# 注意：该 crate 被排除在默认 workspace 测试外（避免破坏 cargo test --workspace）
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **节点数量限制** | 中 | `wasm_mincut` 硬限制 500 节点，大图会返回错误 |
| **幂迭代收敛** | 中 | `wasm_embed` 固定 100 次迭代，可能不收敛或收敛慢 |
| **浮点精度** | 低 | WASM 浮点与原生 Rust 可能有微小差异 |
| **内存限制** | 中 | 浏览器 WASM 内存通常限制 2-4GB，大图可能导致 OOM |
| **单线程** | 中 | WASM 目前单线程，大图计算会阻塞 UI |
| **认知状态解码准确性** | 高 | 基于启发式规则，非训练模型，准确性有限 |

### 6.2 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 空图 (n=0) | 返回错误 | `graph_wasm.rs:30-32` |
| 单节点图 (n=1) | 返回 cut_value=0 | `graph_wasm.rs:39-47` |
| 大图 (n>500) | 返回错误 | `graph_wasm.rs:33-38` |
| 零维度嵌入 | 返回错误 | `graph_wasm.rs:225-227` |
| 维度 >= 节点数 | 返回错误 | `graph_wasm.rs:228-233` |
| 零步长 | 默认为 1 | `streaming.rs:53` |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **并行化**: 使用 Web Workers + WASM threads 支持多线程图计算
   ```rust
   // 潜在改进：使用 rayon 的 WASM 线程支持
   #[cfg(target_arch = "wasm32")]
   use wasm_bindgen_rayon::init_thread_pool;
   ```

2. **稀疏矩阵**: 对大图使用稀疏邻接表替代稠密矩阵
   ```rust
   // 当前: Vec<Vec<f64>> (O(V²) 空间)
   // 建议: CSR/CSC 稀疏格式 (O(E) 空间)
   ```

3. **增量计算**: 对时序图序列复用前一帧计算结果

#### 6.3.2 功能扩展

1. **更多布局算法**: 除圆形布局外，支持力导向、谱布局
   ```rust
   pub enum LayoutAlgorithm {
       Circular,
       ForceDirected { iterations: usize },
       Spectral,
   }
   ```

2. **交互式分区**: 支持用户手动调整分区后重新计算指标

3. **WebGL 加速**: 对大规模图使用 GPU 加速矩阵运算

#### 6.3.3 健壮性提升

1. **收敛检测**: 幂迭代添加收敛判断，避免固定迭代次数
   ```rust
   // 当前
   for _ in 0..max_iter { ... }
   
   // 建议
   for _ in 0..max_iter {
       ...
       if (norm - prev_norm).abs() < 1e-10 { break; }
   }
   ```

2. **输入验证**: 增加对 JSON 输入的 Schema 验证

3. **错误上下文**: 使用 `thiserror` 提供更详细的错误链

#### 6.3.4 代码质量

1. **文档**: 增加更多算法复杂度分析和数学公式注释
2. **基准测试**: 添加 WASM 性能基准，对比原生 Rust 性能
3. **模糊测试**: 对图算法使用 `proptest` 进行模糊测试

### 6.4 安全考虑

| 风险 | 缓解措施 |
|------|----------|
| 恶意 JSON 输入 | 使用 `serde_json` 的默认限制，依赖 `BrainGraph::validate()` |
| 超大 RVF 文件 | `MAX_METADATA_LEN` (16 MiB) 和 `MAX_PAYLOAD_LEN` (256 MiB) 限制 |
| 无限循环 | 所有迭代算法有固定上限 |
| 内存耗尽 | 节点数限制间接控制内存使用 |

---

## 7. 总结

`ruv-neural-wasm` 是一个设计精良的 WebAssembly 绑定层，成功将复杂的脑拓扑分析算法暴露给浏览器环境。其核心优势在于：

1. **零重型依赖**: 避免了 LAPACK/BLAS，使用纯 Rust 实现适合 WASM
2. **完整功能覆盖**: 从图解析、分析到可视化数据生成一站式解决
3. **良好的类型安全**: 利用 Rust 类型系统和 `wasm-bindgen` 保证 JS 接口安全
4. **合理的性能权衡**: 500 节点限制和 O(V³) 算法适合浏览器实时交互场景

主要限制在于算法复杂度和单线程执行，未来可通过 Web Workers 和稀疏矩阵优化进一步提升性能。

---

*文档结束*
