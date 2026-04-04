# ruv-neural-wasm 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-wasm`
> **研究时间**: 2026-04-05
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`ruv-neural-wasm` 是 **rUv Neural** 系统的 WebAssembly 绑定层，专为浏览器环境设计。它作为核心神经拓扑分析能力的 WASM 导出接口，使 JavaScript/TypeScript 应用能够在浏览器中直接进行脑网络图分析、可视化和实时流处理。

### 1.2 核心职责

| 职责领域 | 具体功能 |
|---------|---------|
| **图分析** | 在浏览器中执行最小割 (Stoer-Wagner)、拓扑指标计算、谱嵌入 |
| **可视化数据生成** | 为 D3.js / Three.js 生成带布局的节点/边数据结构 |
| **实时流处理** | WebSocket 集成的滑动窗口流处理器 |
| **数据格式** | RVF (RuVector File) 二进制格式的加载与导出 |
| **认知状态解码** | 基于拓扑指标的启发式认知状态分类 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    Browser (JavaScript)                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  D3.js/     │  │  WebSocket  │  │  Cognitive State    │  │
│  │  Three.js   │  │  Client     │  │  Visualization      │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
└─────────┼────────────────┼────────────────────┼─────────────┘
          │                │                    │
          ▼                ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│              ruv-neural-wasm (WASM bindings)                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  graph_wasm │  │  streaming  │  │     viz_data        │  │
│  │  (算法实现)  │  │ (流处理器)   │  │  (可视化数据结构)    │  │
│  └──────┬──────┘  └─────────────┘  └─────────────────────┘  │
└─────────┼─────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────┐
│                   ruv-neural-core (依赖)                     │
│         BrainGraph, TopologyMetrics, RvfFile, etc.          │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能矩阵

| 功能 | 目的 | 目标用户 |
|-----|------|---------|
| `create_brain_graph` | 从 JSON 解析脑图结构 | 前端应用初始化图数据 |
| `compute_mincut` | 计算全局最小割，识别功能模块边界 | 神经科学研究者 |
| `compute_topology_metrics` | 计算密度、效率、模块度等拓扑指标 | 认知状态分析 |
| `embed_graph` | 谱嵌入降维，用于可视化布局 | 可视化开发者 |
| `decode_state` | 从拓扑指标推断认知状态 | BCI 应用开发者 |
| `load_rvf` / `export_rvf` | RVF 二进制格式读写 | 数据持久化/传输 |
| `to_viz_graph` | 生成带位置/颜色的可视化数据 | 前端可视化库 |
| `StreamProcessor` | 实时流数据的滑动窗口处理 | 实时 BCI 系统 |

### 2.2 设计约束

- **无重型依赖**: 避免 `ndarray-linalg`, `petgraph` 等依赖，保持 WASM 包体积最小
- **节点数限制**: 最小割算法限制 500 节点以内 (O(V³) 复杂度)
- **纯 Rust 实现**: 所有算法使用原生 Rust 实现，无外部 C/Fortran 库

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 最小割计算流程 (Stoer-Wagner)

**文件**: `src/graph_wasm.rs:28-139`

```rust
pub fn wasm_mincut(graph: &BrainGraph) -> Result<MincutResult, WasmGraphError>
```

**算法步骤**:
1. 构建邻接矩阵 `adj[n][n]`
2. 初始化合并追踪 `merged: Vec<Vec<usize>>` 和活跃标记 `active: Vec<bool>`
3. 执行 `n-1` 轮 Minimum Cut Phase:
   - **Maximum Adjacency Ordering**: 每次选择键值最大的节点加入集合
   - 记录阶段割值 `cut_of_phase = w[t]` (最后添加节点的键值)
   - 合并最后两个节点 `s` 和 `t`
4. 返回最优割值和分区

**复杂度**: O(V³)，适用于 n ≤ 500 的脑图

#### 3.1.2 谱嵌入流程 (Power Iteration)

**文件**: `src/graph_wasm.rs:217-340`

```rust
pub fn wasm_embed(graph: &BrainGraph, dimension: usize) -> Result<NeuralEmbedding, WasmGraphError>
```

**算法步骤**:
1. 构建归一化拉普拉斯矩阵 `L = D^(-1/2) * (D - A) * D^(-1/2)`
2. 转换为逆问题: 求 `(I - L)` 的最大特征向量
3. **Power Iteration with Deflation**:
   - 对每维特征向量执行 100 次迭代
   - 使用 Gram-Schmidt 正交化去除已求特征向量分量
   - 归一化向量
4. 跳过第一个平凡特征向量，取后续 `dimension` 个
5. 展平为 `n * dimension` 的向量返回

#### 3.1.3 流处理流程

**文件**: `src/streaming.rs:44-119`

```rust
#[wasm_bindgen]
impl StreamProcessor {
    pub fn push_samples(&mut self, samples: &[f64]) -> Option<JsValue>
}
```

**处理逻辑**:
```
输入样本 → 累积到 buffer → 检查是否达到 window_size
    ↓ 达到
计算统计量 (mean, variance, min, max) → 返回 WindowStats
    ↓
从 buffer  drain step_size 个样本 (滑动窗口)
```

### 3.2 关键数据结构

#### 3.2.1 可视化图结构

**文件**: `src/viz_data.rs:14-60`

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct VizGraph {
    pub nodes: Vec<VizNode>,           // 带位置的节点
    pub edges: Vec<VizEdge>,           // 带视觉属性的边
    pub partitions: Option<Vec<Vec<usize>>>,  // 分区分配
    pub cut_edges: Option<Vec<usize>>, // 割边索引
}

pub struct VizNode {
    pub id: usize,
    pub label: String,
    pub x: f64, pub y: f64, pub z: f64,  // 3D 位置
    pub group: usize,                    // 分区组
    pub size: f64,                       // 对数缩放的度中心性
    pub color: String,                   // Hex 颜色
}
```

**布局算法**: 初始圆形布局 (半径 100px)，JavaScript 端通常使用 D3 force 模拟重新布局

#### 3.2.2 窗口统计

**文件**: `src/streaming.rs:27-42`

```rust
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
pub struct WindowStats {
    pub mean: f64,
    pub variance: f64,
    pub min: f64,
    pub max: f64,
    pub window_size: usize,
    pub window_index: u64,  // 序列号，用于追踪
}
```

### 3.3 协议与接口

#### 3.3.1 WASM 导出函数

**文件**: `src/lib.rs:34-185`

| 函数 | 输入 | 输出 | 用途 |
|-----|------|------|------|
| `init()` | - | - | 初始化 panic hook |
| `create_brain_graph(json)` | JSON string | `JsValue` (BrainGraph) | 解析图 |
| `compute_mincut(json)` | JSON string | `JsValue` (MincutResult) | 最小割 |
| `compute_topology_metrics(json)` | JSON string | `JsValue` (TopologyMetrics) | 拓扑指标 |
| `embed_graph(json, dim)` | JSON string, usize | `JsValue` (NeuralEmbedding) | 谱嵌入 |
| `decode_state(json)` | JSON string | `JsValue` (CognitiveState) | 状态解码 |
| `load_rvf(bytes)` | `&[u8]` | `JsValue` (RvfFile) | 加载 RVF |
| `export_rvf(json)` | JSON string | `Vec<u8>` | 导出 RVF |
| `version()` | - | `String` | 版本信息 |

#### 3.3.2 RVF 文件格式

**依赖**: `ruv-neural-core/src/rvf.rs`

```rust
// Header: 22 bytes
pub struct RvfHeader {
    pub magic: [u8; 4],        // b"RVF\x01"
    pub version: u8,           // 1
    pub data_type: RvfDataType, // BrainGraph, NeuralEmbedding, etc.
    pub num_entries: u64,
    pub embedding_dim: u32,
    pub metadata_json_len: u32,
}

// Layout: [Header 22B][Metadata JSON][Payload Data]
```

### 3.4 认知状态解码规则

**文件**: `src/graph_wasm.rs:346-399`

| 条件 | 状态 |
|------|------|
| modularity > 0.5 && efficiency < 0.3 && entropy < 1.0 | `Sleep(N3)` |
| modularity > 0.5 && efficiency < 0.3 | `Rest` |
| modularity < 0.3 && efficiency > 0.6 && fiedler > 0.5 | `Focused` |
| modularity < 0.3 && efficiency > 0.6 | `Creative` |
| entropy > 3.0 && efficiency > 0.5 | `MemoryRetrieval` |
| entropy > 3.0 | `MemoryEncoding` |
| 0.3 < modularity < 0.5 && efficiency > 0.5 | `MotorPlanning` |
| 0.3 < modularity < 0.5 | `SpeechProcessing` |
| fiedler > 0.7 && entropy < 1.5 | `Stressed` |
| fiedler < 0.2 && entropy < 1.5 | `Fatigued` |
| 默认 | `Unknown` |

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ruv-neural-wasm/
├── Cargo.toml           # 包配置: cdylib + rlib 双目标
├── src/
│   ├── lib.rs           # WASM 导出函数 + 集成测试
│   ├── graph_wasm.rs    # 核心算法: mincut, topology, embed, decode
│   ├── viz_data.rs      # 可视化数据结构 + 布局
│   └── streaming.rs     # StreamProcessor 流处理
```

### 4.2 关键代码路径

#### 4.2.1 最小割算法

```
lib.rs:67 compute_mincut()
    └── graph_wasm.rs:28 wasm_mincut()
        ├── graph.adjacency_matrix()  [core]
        ├── Maximum Adjacency Ordering (lines 66-89)
        ├── Merge nodes (lines 103-114)
        └── Build MincutResult
```

#### 4.2.2 拓扑指标计算

```
lib.rs:86 compute_topology_metrics()
    └── graph_wasm.rs:145 wasm_topology_metrics()
        ├── graph_entropy (lines 161-177)
        ├── compute_global_efficiency() (lines 404-449)
        │   └── Floyd-Warshall shortest paths
        ├── approximate_fiedler() (lines 453-523)
        │   └── Power iteration on Laplacian
        ├── wasm_mincut() → modularity
        └── compute_local_efficiency() (lines 565-606)
```

#### 4.2.3 可视化数据生成

```
lib.rs (via viz_data module)
    └── viz_data.rs:164 to_viz_graph()
        └── viz_data.rs:75 create_viz_graph()
            ├── wasm_mincut() → partitions
            ├── Circular layout (lines 97-114)
            ├── Cut edge detection (lines 117-125)
            └── Color assignment (GROUP_COLORS)
```

### 4.3 测试覆盖

**单元测试分布**:

| 文件 | 测试数量 | 关键测试 |
|------|---------|---------|
| `lib.rs` | 7 | `test_rvf_round_trip`, `test_decode_state_from_metrics` |
| `graph_wasm.rs` | 7 | `test_wasm_mincut_finds_cut`, `test_wasm_embed` |
| `viz_data.rs` | 5 | `test_viz_graph_creation`, `test_cut_edges_marked` |
| `streaming.rs` | 6 | `test_stream_processor_emits_on_full_window` |

---

## 5. 依赖与外部交互

### 5.1 依赖图

```
ruv-neural-wasm
├── ruv-neural-core (workspace)
│   ├── BrainGraph, BrainEdge
│   ├── TopologyMetrics, MincutResult, CognitiveState
│   ├── NeuralEmbedding, EmbeddingMetadata
│   └── RvfFile, RvfDataType
├── wasm-bindgen 0.2
│   └── #[wasm_bindgen] 宏导出
├── js-sys 0.3
├── web-sys 0.3
│   └── console feature
├── serde (workspace)
├── serde_json (workspace)
└── serde-wasm-bindgen 0.6
    └── Rust ↔ JS 值转换
```

### 5.2 外部交互

#### 5.2.1 JavaScript 调用接口

```javascript
// 典型使用模式
import init, { 
    create_brain_graph, 
    compute_mincut, 
    to_viz_graph,
    StreamProcessor 
} from './ruv_neural_wasm.js';

await init();

// 图分析
const graph = create_brain_graph(jsonString);
const mincut = compute_mincut(jsonString);

// 可视化
const vizData = to_viz_graph(jsonString);
// vizData = { nodes: [...], edges: [...], partitions: [...] }

// 流处理
const processor = new StreamProcessor(1000, 500); // window, step
const stats = processor.push_samples(new Float64Array([...]));
```

#### 5.2.2 上游数据流

```
传感器数据 (NV Diamond / OPM / EEG)
    ↓
ruv-neural-sensor → ruv-neural-signal
    ↓
Connectivity metrics (PLV, Coherence, etc.)
    ↓
BrainGraph (JSON)
    ↓
ruv-neural-wasm (浏览器中分析)
    ↓
可视化 / 认知状态显示
```

---

## 6. 风险、边界与改进建议

### 6.1 已知限制

| 限制 | 影响 | 位置 |
|------|------|------|
| 最大 500 节点 | 大型脑图 (Schaefer400+) 无法处理 | `graph_wasm.rs:33-38` |
| O(V³) 复杂度 | 接近 500 节点时性能急剧下降 | `graph_wasm.rs:60` |
| 无 LAPACK | 谱嵌入使用 power iteration，收敛慢 | `graph_wasm.rs:217` |
| 启发式解码 | 认知状态分类可能不准确 | `graph_wasm.rs:346` |
| 单线程 | WASM 无多线程支持 | 整体设计 |

### 6.2 潜在风险

#### 风险 1: 浮点精度累积误差

**位置**: `graph_wasm.rs:287-313` (power iteration)

**问题**: 多次矩阵乘法可能导致特征向量漂移

**缓解**: 已实施正交化和归一化，但迭代次数固定为 100，可能不足或过度

#### 风险 2: 内存分配失败

**位置**: `graph_wasm.rs:244` `vec![vec![0.0f64; n]; n]`

**问题**: 500 节点图的邻接矩阵分配 500×500×8 = 2MB，浏览器可能限制

#### 风险 3: JSON 解析无深度限制

**位置**: `lib.rs:51-52`

**问题**: 恶意构造的深层嵌套 JSON 可能导致栈溢出

### 6.3 改进建议

#### 建议 1: 添加 Web Worker 支持

```rust
// 新增 wasm_bindgen 函数
#[wasm_bindgen]
pub fn compute_mincut_worker(json_graph: &str) -> js_sys::Promise {
    // 使用 wasm-bindgen-futures 和 web-sys 的 Worker API
    // 在后台线程执行 mincut，避免阻塞 UI
}
```

#### 建议 2: 实现渐进式谱嵌入

```rust
// 当前: 固定 100 次迭代
// 建议: 基于收敛检测的自适应迭代
let tolerance = 1e-6;
for iter in 0..max_iter {
    let new_v = matrix_vector_mul(&inv_l, &v);
    if relative_change(&v, &new_v) < tolerance {
        break;
    }
    v = new_v;
}
```

#### 建议 3: 添加图大小预检查

```rust
// 在 lib.rs 导出函数中添加
pub fn check_graph_feasible(json_graph: &str) -> Result<bool, JsError> {
    let graph: BrainGraph = serde_json::from_str(json_data)?;
    Ok(graph.num_nodes <= 500 && graph.edges.len() <= 10000)
}
```

#### 建议 4: 流处理器添加频域特征

```rust
// streaming.rs: WindowStats 扩展
pub struct WindowStats {
    // ... existing fields
    pub dominant_frequency: Option<f64>,
    pub spectral_entropy: Option<f64>,
}
```

#### 建议 5: 使用 wee_alloc 减少 WASM 体积

```toml
# Cargo.toml
[dependencies]
wee_alloc = "0.4"

[lib]
crate-type = ["cdylib"]
```

```rust
// lib.rs
#[global_allocator]
static ALLOC: wee_alloc::WeeAlloc = wee_alloc::WeeAlloc::INIT;
```

### 6.4 性能优化方向

| 优化 | 预期收益 | 复杂度 |
|------|---------|--------|
| 稀疏矩阵表示 | 2-5x 内存减少 | 中 |
| SIMD 向量化 | 2-4x 计算加速 | 中 |
| 增量 mincut | 10-100x 动态图更新 | 高 |
| WebGPU 加速 | 50-100x 大规模图 | 高 |

---

## 7. 附录

### 7.1 代码统计

```
Language: Rust
Files: 4
Lines of Code: ~1,500
Test Coverage: 25 个单元测试
```

### 7.2 构建配置

```toml
# Cargo.toml 关键配置
[lib]
crate-type = ["cdylib", "rlib"]  # cdylib for WASM, rlib for tests

[features]
console_error_panic_hook = []  # 可选: 更好的 panic 信息
```

**构建命令**:
```bash
cargo build -p ruv-neural-wasm --target wasm32-unknown-unknown --release
wasm-pack build --target web
```

### 7.3 相关文档

- 上游核心类型: `ruv-neural-core/src/{graph,topology,embedding,rvf}.rs`
- 工作空间配置: `ruv-neural/Cargo.toml`
- 安全审查: `ruv-neural/SECURITY_REVIEW.md`

---

*文档生成时间: 2026-04-05 | 研究执行器: kimi (k2p5)*
