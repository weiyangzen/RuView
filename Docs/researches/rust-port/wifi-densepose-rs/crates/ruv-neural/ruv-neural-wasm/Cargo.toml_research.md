# ruv-neural-wasm Cargo.toml 研究文档

> **研究目标**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-wasm/Cargo.toml`  
> **研究范围**: 代码、配置、测试、依赖关系及实现上下文  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与用途

`ruv-neural-wasm` 是 **rUv Neural** 系统的 WebAssembly 绑定层，专门为浏览器环境提供脑拓扑可视化能力。该 crate 作为 Rust 核心算法与 JavaScript/前端之间的桥梁，使得复杂的脑网络分析算法能够在浏览器中直接运行。

**核心场景**:
- **浏览器端脑图可视化**: 将 `BrainGraph` 数据渲染为 D3.js/Three.js 可用的格式
- **实时流数据处理**: 通过 WebSocket 接收神经数据并进行滑动窗口分析
- **轻量级图算法执行**: 在 WASM 环境中执行最小割、拓扑度量计算等操作
- **RVF 文件格式支持**: 浏览器端的 RuVector 文件加载与导出

### 1.2 架构位置

```
ruv-neural-workspace
├── ruv-neural-core          # 核心类型定义 (被依赖)
├── ruv-neural-graph         # 图算法实现
├── ruv-neural-mincut        # 最小割算法
├── ruv-neural-embed         # 嵌入生成
├── ruv-neural-decoder       # 认知状态解码
└── ruv-neural-wasm          # ← 本 crate (WASM 绑定层)
    ├── src/lib.rs           # WASM 导出函数
    ├── src/graph_wasm.rs    # 图算法 WASM 实现
    ├── src/streaming.rs     # 流数据处理
    └── src/viz_data.rs      # 可视化数据结构
```

**关键设计决策**: 该 crate 被显式排除在 workspace 默认构建之外（见 `ruv-neural/Cargo.toml` 第 19-21 行），以避免破坏 `cargo test --workspace`，需要单独构建：
```bash
cargo build -p ruv-neural-wasm --target wasm32-unknown-unknown --release
```

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能模块 | 源文件 | 导出函数 | 目的 |
|---------|--------|----------|------|
| **初始化** | `lib.rs:34-38` | `init()` | 设置 panic hook，初始化 WASM 模块 |
| **图解析** | `lib.rs:49-54` | `create_brain_graph()` | 从 JSON 解析脑图 |
| **最小割** | `lib.rs:66-72` | `compute_mincut()` | 计算图的全局最小割 |
| **拓扑度量** | `lib.rs:85-91` | `compute_topology_metrics()` | 计算密度、效率、模块度等 |
| **谱嵌入** | `lib.rs:104-110` | `embed_graph()` | 生成图的谱嵌入 |
| **状态解码** | `lib.rs:123-129` | `decode_state()` | 从拓扑度量解码认知状态 |
| **RVF 加载** | `lib.rs:141-146` | `load_rvf()` | 从字节加载 RVF 文件 |
| **RVF 导出** | `lib.rs:157-179` | `export_rvf()` | 将脑图导出为 RVF 格式 |
| **版本查询** | `lib.rs:182-185` | `version()` | 获取 crate 版本 |
| **流处理** | `streaming.rs:44-98` | `StreamProcessor` | 滑动窗口流数据处理 |
| **可视化** | `viz_data.rs:163-169` | `to_viz_graph()` | 生成 D3.js/Three.js 可用数据 |

### 2.2 核心数据结构

**输入数据**:
- `BrainGraph` (来自 `ruv-neural-core`): 脑连接图，包含节点数、边列表、时间戳
- `TopologyMetrics` (来自 `ruv-neural-core`): 拓扑度量集合
- RVF 二进制数据: RuVector 文件格式

**输出数据**:
- `JsValue`: 通过 `serde_wasm_bindgen` 序列化的 JavaScript 对象
- `Vec<u8>`: RVF 二进制数据
- `VizGraph`: 可视化专用数据结构

---

## 3. 具体技术实现

### 3.1 WASM 绑定机制

**依赖链**:
```toml
[dependencies]
ruv-neural-core = { workspace = true }    # 核心类型
wasm-bindgen = { workspace = true }        # WASM/JS 绑定
js-sys = { workspace = true }              # JS 全局对象绑定
web-sys = { workspace = true }             # Web API 绑定
serde = { workspace = true }               # 序列化
serde_json = { workspace = true }          # JSON 处理
serde-wasm-bindgen = "0.6"                 # serde 与 wasm-bindgen 桥接
```

**绑定模式**:
```rust
// lib.rs:49-54
#[wasm_bindgen]
pub fn create_brain_graph(json_data: &str) -> Result<JsValue, JsError> {
    let graph: BrainGraph = serde_json::from_str(json_data)
        .map_err(|e| JsError::new(&e.to_string()))?;
    serde_wasm_bindgen::to_value(&graph)
        .map_err(|e| JsError::new(&e.to_string()))
}
```

**关键技术点**:
1. **serde-wasm-bindgen 0.6**: 提供高效的 Rust/JS 序列化，避免 `wasm-bindgen` 的 `#[wasm_bindgen]` 派生对复杂类型的限制
2. **JsError**: WASM 兼容的错误类型，可在 JavaScript 中捕获为 Error 对象
3. **JsValue**: 表示任意 JavaScript 值的 opaque 类型

### 3.2 图算法 WASM 实现

**文件**: `src/graph_wasm.rs` (738 行)

#### 3.2.1 Stoer-Wagner 最小割算法

**算法复杂度**: O(V³)，适用于最多 500 节点的图

**实现要点** (`graph_wasm.rs:28-139`):
```rust
pub fn wasm_mincut(graph: &BrainGraph) -> Result<MincutResult, WasmGraphError> {
    let n = graph.num_nodes;
    if n > 500 {
        return Err(WasmGraphError(format!(
            "Graph too large for WASM mincut: {} nodes (max 500)", n
        )));
    }
    // ... Stoer-Wagner 实现
}
```

**算法流程**:
1. 构建邻接矩阵 (`graph.adjacency_matrix()`)
2. 初始化合并追踪数组 (`merged: Vec<Vec<usize>>`)
3. 执行 n-1 轮最小割相位:
   - 最大邻接排序 (Maximum Adjacency Ordering)
   - 记录当前相位割值
   - 合并最后两个节点
4. 重建割边集合

**关键优化**: 使用 `Vec<Vec<f64>>` 表示稠密邻接矩阵，避免 `petgraph` 依赖，适配 `wasm32-unknown-unknown` 目标。

#### 3.2.2 拓扑度量计算

**计算指标** (`graph_wasm.rs:145-210`):
- **图熵**: 基于边权重分布的香农熵
- **全局效率**: Floyd-Warshall 最短路径的倒数平均
- **Fiedler 值**: 拉普拉斯矩阵第二小特征值的幂迭代近似
- **模块度**: Newman-Girvan 模块度的简化估计
- **局部效率**: 加权聚类系数近似

**Fiedler 值近似算法** (`graph_wasm.rs:453-523`):
```rust
fn approximate_fiedler(adj: &[Vec<f64>], n: usize) -> f64 {
    // 构建拉普拉斯矩阵 L = D - A
    // 使用幂迭代求第二小特征值
    // 通过 Rayleigh 商计算特征值近似
}
```

#### 3.2.3 谱嵌入生成

**算法** (`graph_wasm.rs:217-340`): 归一化拉普拉斯的幂迭代

**流程**:
1. 构建归一化拉普拉斯矩阵: L = D^(-1/2) * (D - A) * D^(-1/2)
2. 问题转换: 求 (I - L) 的最大特征向量
3. 幂迭代 + 收缩 (deflation) 求前 k 个特征向量
4. 跳过第一个平凡特征向量，返回后续 `dimension` 个

**输出格式**: 扁平化向量，长度为 `num_nodes * dimension`

#### 3.2.4 认知状态解码

**启发式规则** (`graph_wasm.rs:346-399`):

| 条件 | 状态 |
|------|------|
| modularity > 0.5 && efficiency < 0.3 && entropy < 1.0 | Sleep(N3) |
| modularity > 0.5 && efficiency < 0.3 | Rest |
| modularity < 0.3 && efficiency > 0.6 && fiedler > 0.5 | Focused |
| modularity < 0.3 && efficiency > 0.6 | Creative |
| entropy > 3.0 && efficiency > 0.5 | MemoryRetrieval |
| entropy > 3.0 | MemoryEncoding |
| fiedler > 0.7 && entropy < 1.5 | Stressed |
| fiedler < 0.2 && entropy < 1.5 | Fatigued |
| 其他 | Unknown |

### 3.3 流数据处理

**文件**: `src/streaming.rs` (217 行)

**StreamProcessor 结构** (`streaming.rs:15-26`):
```rust
#[wasm_bindgen]
pub struct StreamProcessor {
    buffer: Vec<f64>,           // 内部样本缓冲
    window_size: usize,         // 窗口大小
    step_size: usize,           // 步进大小
    windows_emitted: u64,       // 已发射窗口计数
}
```

**WindowStats 输出** (`streaming.rs:28-42`):
```rust
pub struct WindowStats {
    pub mean: f64,
    pub variance: f64,
    pub min: f64,
    pub max: f64,
    pub window_size: usize,
    pub window_index: u64,
}
```

**使用模式**:
```rust
// JavaScript 侧调用
let processor = new StreamProcessor(1024, 512);  // 窗口1024，步进512
let stats = processor.push_samples(new Float64Array([...]));
if (stats) {
    // 处理窗口统计
}
```

### 3.4 可视化数据结构

**文件**: `src/viz_data.rs` (247 行)

**VizGraph 结构** (`viz_data.rs:14-25`):
```rust
pub struct VizGraph {
    pub nodes: Vec<VizNode>,
    pub edges: Vec<VizEdge>,
    pub partitions: Option<Vec<Vec<usize>>>,
    pub cut_edges: Option<Vec<usize>>,
}
```

**VizNode 属性** (`viz_data.rs:27-45`):
- `id`: 节点索引
- `label`: 显示标签 (如 "R0", "R1")
- `x, y, z`: 布局坐标 (初始为圆形布局)
- `group`: 分区归属 (0/1，基于最小割)
- `size`: 对数缩放的节点重要性
- `color`: 十六进制颜色字符串

**布局算法** (`viz_data.rs:95-114`):
```rust
// 简单的圆形初始布局
let angle = 2.0 * std::f64::consts::PI * (i as f64) / (n.max(1) as f64);
let radius = 100.0;
// x = radius * cos(angle), y = radius * sin(angle)
```

**颜色方案** (`viz_data.rs:63-72`):
```rust
const GROUP_COLORS: &[&str] = &[
    "#4285f4", // Blue
    "#ea4335", // Red
    "#fbbc05", // Yellow
    "#34a853", // Green
    // ... 共8色
];
```

---

## 4. 关键代码路径与文件引用

### 4.1 源码文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/lib.rs` | 305 | WASM 导出函数、单元测试 |
| `src/graph_wasm.rs` | 738 | 图算法 WASM 实现 |
| `src/streaming.rs` | 217 | 流数据处理 |
| `src/viz_data.rs` | 247 | 可视化数据结构 |

### 4.2 核心代码路径

**初始化流程**:
```
lib.rs:34 init()
    └── [cfg(feature = "console_error_panic_hook")]
        └── console_error_panic_hook::set_once()
```

**最小割计算流程**:
```
lib.rs:66 compute_mincut(json_graph)
    ├── serde_json::from_str() 解析输入
    ├── graph_wasm.rs:28 wasm_mincut()
    │   ├── BrainGraph::adjacency_matrix()
    │   ├── Stoer-Wagner 算法实现
    │   └── 构建 MincutResult
    └── serde_wasm_bindgen::to_value() 序列化输出
```

**拓扑度量计算流程**:
```
lib.rs:85 compute_topology_metrics(json_graph)
    ├── serde_json::from_str() 解析输入
    ├── graph_wasm.rs:145 wasm_topology_metrics()
    │   ├── 计算图熵
    │   ├── graph_wasm.rs:404 compute_global_efficiency() [Floyd-Warshall]
    │   ├── graph_wasm.rs:453 approximate_fiedler() [幂迭代]
    │   ├── wasm_mincut() [用于模块度估计]
    │   └── graph_wasm.rs:565 compute_local_efficiency()
    └── serde_wasm_bindgen::to_value() 序列化输出
```

**RVF 文件导出流程**:
```
lib.rs:157 export_rvf(json_graph)
    ├── serde_json::from_str() 解析脑图
    ├── serde_json::to_vec() 序列化为 JSON
    ├── ruv_neural_core::rvf::RvfFile::new(BrainGraph)
    ├── 设置 header.num_entries = 1
    ├── 设置 metadata (节点数、边数、时间戳)
    ├── RvfFile::write_to() 写入二进制
    └── 返回 Vec<u8>
```

**可视化数据生成流程**:
```
viz_data.rs:163 to_viz_graph(json_graph)
    ├── serde_json::from_str() 解析脑图
    ├── viz_data.rs:75 create_viz_graph()
    │   ├── wasm_mincut() [计算分区]
    │   ├── 构建节点圆形布局
    │   ├── 标记割边
    │   └── 构建 VizGraph
    └── serde_wasm_bindgen::to_value() 序列化输出
```

### 4.3 测试覆盖

**单元测试分布**:

| 测试文件 | 测试数量 | 覆盖功能 |
|----------|----------|----------|
| `lib.rs` (内联) | 8 | 图解析、最小割、RVF 往返、版本、状态解码、嵌入 |
| `graph_wasm.rs` (内联) | 7 | 最小割、拓扑度量、嵌入、状态解码、边界条件 |
| `streaming.rs` (内联) | 6 | 流处理器累积、窗口发射、重置、统计计算 |
| `viz_data.rs` (内联) | 5 | 可视化图创建、序列化、节点位置、割边标记 |

**关键测试用例**:
- `test_wasm_mincut_finds_cut`: 验证 4 节点图的最小割值为 0.1
- `test_wasm_mincut_empty_graph`: 验证空图返回错误
- `test_rvf_round_trip`: 验证 RVF 文件读写一致性
- `test_stream_processor_emits_on_full_window`: 验证滑动窗口行为
- `test_cut_edges_marked`: 验证割边正确标记为红色

---

## 5. 依赖与外部交互

### 5.1 依赖图谱

**直接依赖** (来自 Cargo.toml):
```
ruv-neural-wasm
├── ruv-neural-core (workspace)     # 核心类型
├── wasm-bindgen (workspace)        # 0.2.x
├── js-sys (workspace)              # 0.3.x
├── web-sys (workspace)             # 0.3.x
├── serde (workspace)               # 1.0
├── serde_json (workspace)          # 1.0
└── serde-wasm-bindgen = "0.6"      # 固定版本
```

**dev-dependencies**:
```
wasm-bindgen-test = "0.3"          # WASM 测试框架
```

### 5.2 核心依赖详解

#### ruv-neural-core

**路径**: `../ruv-neural-core`

**使用的类型**:
| 类型 | 来源模块 | 用途 |
|------|----------|------|
| `BrainGraph` | `graph.rs:44` | 脑连接图输入 |
| `BrainEdge` | `graph.rs:29` | 边结构 |
| `ConnectivityMetric` | `graph.rs:10` | 连接度量类型 |
| `TopologyMetrics` | `topology.rs:92` | 拓扑度量输出 |
| `MincutResult` | `topology.rs:6` | 最小割结果 |
| `CognitiveState` | `topology.rs:66` | 认知状态枚举 |
| `SleepStage` | `topology.rs:83` | 睡眠阶段 |
| `RvfFile` | `rvf.rs:149` | RVF 文件格式 |
| `RvfDataType` | `rvf.rs:20` | RVF 数据类型 |
| `RvfHeader` | `rvf.rs:63` | RVF 文件头 |
| `NeuralEmbedding` | `embedding.rs:11` | 神经嵌入 |
| `EmbeddingMetadata` | `embedding.rs:85` | 嵌入元数据 |
| `Atlas` | `brain.rs` | 脑图谱 |
| `FrequencyBand` | `signal.rs` | 频段枚举 |

#### wasm-bindgen 生态系统

**wasm-bindgen**:
- 提供 `#[wasm_bindgen]` 属性宏
- `JsValue`, `JsError` 类型
- `wasm_bindgen(start)` 初始化钩子

**js-sys**:
- JavaScript 全局对象绑定 (Math, Date, JSON 等)
- 本 crate 中主要用于潜在的未来扩展

**web-sys**:
- Web API 绑定 (DOM, WebSocket, Console 等)
- 本 crate 中间接通过 `console_error_panic_hook` 使用

**serde-wasm-bindgen 0.6**:
- 关键桥接库，将 serde 序列化与 wasm-bindgen 结合
- `to_value()`: Rust 类型 → JsValue
- `from_value()`: JsValue → Rust 类型 (本 crate 未使用)

### 5.3 构建配置

**crate-type** (`Cargo.toml:10`):
```toml
[lib]
crate-type = ["cdylib", "rlib"]
```
- `cdylib`: 生成动态库供 JavaScript 加载 (wasm32 目标)
- `rlib`: 生成 Rust 静态库供其他 Rust crate 依赖

**Features** (`Cargo.toml:12-14`):
```toml
[features]
default = []
console_error_panic_hook = []
```
- `console_error_panic_hook`: 启用时，Rust panic 会输出到浏览器控制台

### 5.4 版本继承

**Workspace 继承**:
```toml
version.workspace = true      # 0.1.0 (来自 ruv-neural workspace)
edition.workspace = true      # 2021
authors.workspace = true      # ["rUv <ruv@ruv.net>"]
license.workspace = true      # "MIT OR Apache-2.0"
```

---

## 6. 风险、边界与改进建议

### 6.1 已知限制与边界

#### 6.1.1 图规模限制

**最小割算法** (`graph_wasm.rs:33-38`):
```rust
if n > 500 {
    return Err(WasmGraphError(format!(
        "Graph too large for WASM mincut: {} nodes (max 500)", n
    )));
}
```
- **限制原因**: O(V³) 复杂度，500 节点约需 1.25 亿次操作
- **风险**: 大图谱需要预处理降维或使用服务端计算

#### 6.1.2 算法近似性

**Fiedler 值**: 使用幂迭代近似而非精确特征值分解
- 迭代次数固定为 50 次 (`graph_wasm.rs:480`)
- 对于病态矩阵可能收敛缓慢或不准确

**全局效率**: Floyd-Warshall 算法 O(V³)
- 仅适用于稠密矩阵表示
- 500 节点图需要 125MB 内存存储距离矩阵

#### 6.1.3 认知状态解码

**启发式规则局限** (`graph_wasm.rs:346-399`):
- 基于硬编码阈值，未经过大规模数据训练验证
- 注释明确说明: "For production use, the trained decoder from `ruv-neural-decoder` is recommended"
- 可能产生误分类，尤其是边界情况

#### 6.1.4 序列化开销

**JSON 往返**:
- 所有 WASM 函数都经过 `serde_json::from_str` 和 `serde_wasm_bindgen::to_value`
- 大图的序列化/反序列化可能成为性能瓶颈
- 未使用二进制格式直接传递 (如 CBOR、MessagePack)

### 6.2 潜在风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| **浮点精度** | 中 | WASM 的 f64 与原生 Rust 可能行为略有差异，幂迭代收敛判断依赖 epsilon |
| **内存增长** | 中 | 稠密邻接矩阵 O(V²) 内存，500 节点约 2MB，1000 节点约 8MB |
| **单线程阻塞** | 高 | WASM 在浏览器主线程执行，大图计算会阻塞 UI |
| **panic 处理** | 低 | 未启用 `console_error_panic_hook` 时，panic 信息难以调试 |
| **RVF 版本兼容** | 低 | RVF 格式版本硬编码为 1，未来版本升级需要兼容处理 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **Web Workers 支持**:
   ```rust
   // 建议添加 Web Worker 入口点
   #[wasm_bindgen]
   pub fn compute_mincut_worker(data: &[u8]) -> Vec<u8> {
       // 接收/返回二进制数据，避免主线程阻塞
   }
   ```

2. **稀疏矩阵表示**:
   ```rust
   // 使用 CSR/CSC 格式替代稠密矩阵
   pub struct SparseAdjacency {
       row_ptr: Vec<usize>,
       col_idx: Vec<usize>,
       values: Vec<f64>,
   }
   ```

3. **增量计算**:
   - 对于流数据，支持增量更新拓扑度量而非全量重算

#### 6.3.2 功能扩展

1. **更多布局算法**:
   ```rust
   // 添加 ForceAtlas2、Fruchterman-Reingold 等布局
   pub enum LayoutAlgorithm {
       Circular,
       ForceDirected { iterations: usize },
       Spectral,
   }
   ```

2. **交互式查询**:
   ```rust
   // 添加节点/边查询接口
   #[wasm_bindgen]
   pub fn query_neighbors(node_id: usize, hops: usize) -> JsValue;
   ```

3. **动画支持**:
   ```rust
   // 支持时序图的插值动画
   pub struct GraphAnimation {
       frames: Vec<BrainGraph>,
       interpolation: InterpolationMethod,
   }
   ```

#### 6.3.3 代码质量

1. **错误类型细化**:
   ```rust
   // 当前使用单一 WasmGraphError，建议细分
   pub enum GraphError {
       InvalidInput { field: String, reason: String },
       GraphTooLarge { nodes: usize, max: usize },
       ComputationFailed { algorithm: String, reason: String },
   }
   ```

2. **配置参数暴露**:
   ```rust
   // 允许 JavaScript 调整算法参数
   #[wasm_bindgen]
   pub struct MincutConfig {
       pub max_iterations: usize,
       pub convergence_threshold: f64,
   }
   ```

3. **基准测试**:
   ```rust
   // 添加 WASM 专用 benchmark
   #[wasm_bindgen]
   pub fn benchmark_mincut(node_count: usize) -> f64;
   ```

#### 6.3.4 安全加固

1. **输入验证增强**:
   ```rust
   // 在 serde 反序列化后增加语义验证
   impl BrainGraph {
       pub fn validate_wasm(&self) -> Result<(), WasmGraphError> {
           // 检查边索引范围、权重 NaN/Infinity、自环等
       }
   }
   ```

2. **资源限制**:
   ```rust
   // 添加计算超时或指令计数限制
   pub struct ComputationLimits {
       max_milliseconds: u64,
       max_memory_mb: usize,
   }
   ```

---

## 7. 附录

### 7.1 完整 Cargo.toml

```toml
[package]
name = "ruv-neural-wasm"
description = "rUv Neural — WebAssembly bindings for browser-based brain topology visualization"
version.workspace = true
edition.workspace = true
authors.workspace = true
license.workspace = true

[lib]
crate-type = ["cdylib", "rlib"]

[features]
default = []
console_error_panic_hook = []

[dependencies]
ruv-neural-core = { workspace = true }
wasm-bindgen = { workspace = true }
js-sys = { workspace = true }
web-sys = { workspace = true }
serde = { workspace = true }
serde_json = { workspace = true }
serde-wasm-bindgen = "0.6"

[dev-dependencies]
wasm-bindgen-test = "0.3"
```

### 7.2 构建命令

```bash
# 开发构建
cargo build -p ruv-neural-wasm --target wasm32-unknown-unknown

# 发布构建 (优化)
cargo build -p ruv-neural-wasm --target wasm32-unknown-unknown --release

# 运行测试 (需要 wasm-bindgen-test 环境)
wasm-pack test --headless --firefox

# 生成 wasm-pack 包
wasm-pack build -p ruv-neural-wasm --target web --out-dir pkg
```

### 7.3 JavaScript 使用示例

```javascript
import init, { 
    create_brain_graph, 
    compute_mincut, 
    compute_topology_metrics,
    to_viz_graph,
    StreamProcessor 
} from './pkg/ruv_neural_wasm.js';

async function main() {
    await init();
    
    // 创建脑图
    const graphJson = JSON.stringify({
        num_nodes: 3,
        edges: [
            { source: 0, target: 1, weight: 0.8, metric: 'Coherence', frequency_band: 'Alpha' },
            { source: 1, target: 2, weight: 0.5, metric: 'Coherence', frequency_band: 'Beta' }
        ],
        timestamp: 1000.0,
        window_duration_s: 1.0,
        atlas: { Custom: 3 }
    });
    
    const graph = create_brain_graph(graphJson);
    
    // 计算最小割
    const mincut = compute_mincut(graphJson);
    console.log('Cut value:', mincut.cut_value);
    
    // 计算拓扑度量
    const metrics = compute_topology_metrics(graphJson);
    console.log('Modularity:', metrics.modularity);
    
    // 生成可视化数据
    const vizData = to_viz_graph(graphJson);
    renderWithD3(vizData);
    
    // 流数据处理
    const processor = new StreamProcessor(1024, 512);
    const stats = processor.push_samples(new Float64Array([1.0, 2.0, ...]));
}
```

---

*文档结束*
