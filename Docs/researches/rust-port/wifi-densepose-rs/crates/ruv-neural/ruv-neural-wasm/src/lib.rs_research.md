# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `ruv-neural-wasm` crate 的入口模块和 WASM 绑定层，负责将核心的脑网络分析功能暴露给 JavaScript 环境。该 crate 是 Rust 神经网络核心库 (`ruv-neural-core`) 的 WebAssembly 包装器，使浏览器能够直接执行脑拓扑可视化相关的计算任务。

**核心职责：**
1. **WASM 模块初始化**：设置 panic hook 和运行时环境
2. **JS-Rust 桥接**：通过 `wasm_bindgen` 导出函数供 JavaScript 调用
3. **JSON 序列化**：处理 JavaScript 与 Rust 之间的数据交换格式
4. **RVF 文件支持**：加载和导出 RuVector File 格式数据
5. **模块组织**：导出子模块（graph_wasm、streaming、viz_data）

**适用场景：**
- 浏览器端脑网络可视化应用（基于 D3.js/Three.js）
- 无需服务器计算的客户端神经数据分析
- 实时 WebSocket 数据流处理
- 脑网络数据的导入/导出工具

---

## 功能点目的

### 1. 模块初始化 (`init`)

**目的：** 配置 WASM 运行时的 panic 处理，将 Rust panic 转换为浏览器可读的堆栈跟踪。

**特性控制：**
- `console_error_panic_hook` 特性启用时，panic 信息会输出到浏览器控制台
- 使用 `#[wasm_bindgen(start)]` 确保模块加载时自动执行

### 2. 脑图创建 (`create_brain_graph`)

**目的：** 将 JSON 格式的脑网络数据解析为 Rust 的 `BrainGraph` 结构。

**数据流：**
```
JavaScript JSON string → serde_json 解析 → BrainGraph → JsValue 返回
```

### 3. 最小割计算 (`compute_mincut`)

**目的：** 在浏览器中执行脑网络的最小割分析，识别功能模块边界。

**实现：** 调用 `graph_wasm::wasm_mincut`，包装为 JS 可调用的接口。

### 4. 拓扑指标计算 (`compute_topology_metrics`)

**目的：** 计算脑网络的多维度拓扑特征（密度、效率、模块度等）。

**返回值：** `TopologyMetrics` 结构的 JSON 表示。

### 5. 谱嵌入生成 (`embed_graph`)

**目的：** 将脑网络映射到低维向量空间，支持可视化降维和聚类分析。

**参数：**
- `json_graph`: 脑图 JSON 字符串
- `dimension`: 嵌入维度（如 2 或 3 用于可视化）

### 6. 认知状态解码 (`decode_state`)

**目的：** 基于拓扑指标识别认知状态（专注、休息、睡眠等）。

**使用场景：** 实时脑状态监测应用。

### 7. RVF 文件支持 (`load_rvf` / `export_rvf`)

**目的：** 支持 RuVector File (RVF) 格式的二进制数据交换。

**功能：**
- `load_rvf`: 从原始字节解析 RVF 文件
- `export_rvf`: 将脑图序列化为 RVF 格式

### 8. 版本信息 (`version`)

**目的：** 提供 crate 版本号，用于客户端兼容性检查。

---

## 具体技术实现

### 3.1 WASM 绑定机制

**wasm_bindgen 属性使用：**

```rust
#[wasm_bindgen]           // 导出函数/结构体到 JavaScript
#[wasm_bindgen(start)]    // 模块初始化入口
```

**数据转换流程：**

```rust
// 输入：JavaScript 字符串 → Rust &str
pub fn compute_mincut(json_graph: &str) -> Result<JsValue, JsError> {
    // 1. JSON 反序列化
    let graph: BrainGraph = serde_json::from_str(json_graph)
        .map_err(|e| JsError::new(&e.to_string()))?;
    
    // 2. 执行计算
    let result = wasm_mincut(&graph)?;
    
    // 3. 序列化为 JsValue
    serde_wasm_bindgen::to_value(&result)
        .map_err(|e| JsError::new(&e.to_string()))
}
```

### 3.2 错误处理策略

**错误类型映射：**

| Rust 错误 | JavaScript 接收 |
|-----------|-----------------|
| `serde_json::Error` | `JsError` with message |
| `WasmGraphError` | `JsError` with message |
| `RuvNeuralError` | 通过 `?` 自动转换 |

**统一错误格式：**
```rust
.map_err(|e| JsError::new(&e.to_string()))?
```

### 3.3 RVF 文件格式处理

**RVF 结构（来自 ruv-neural-core）：**

```rust
pub struct RvfFile {
    pub header: RvfHeader,      // 22 字节固定头部
    pub metadata: serde_json::Value,  // JSON 元数据
    pub data: Vec<u8>,          // 二进制载荷
}
```

**导出流程：**
```rust
pub fn export_rvf(json_graph: &str) -> Result<Vec<u8>, JsError> {
    // 1. 解析脑图
    let graph: BrainGraph = serde_json::from_str(json_graph)?;
    
    // 2. 序列化为 JSON 字节
    let graph_json = serde_json::to_vec(&graph)?;
    
    // 3. 构建 RVF 文件
    let mut rvf = RvfFile::new(RvfDataType::BrainGraph);
    rvf.header.num_entries = 1;
    rvf.metadata = serde_json::json!({
        "num_nodes": graph.num_nodes,
        "num_edges": graph.edges.len(),
        "timestamp": graph.timestamp,
    });
    rvf.data = graph_json;
    
    // 4. 写入缓冲区
    let mut buf = Vec::new();
    rvf.write_to(&mut buf)?;
    Ok(buf)
}
```

### 3.4 模块组织结构

```rust
pub mod graph_wasm;   // 图算法实现
pub mod streaming;    // WebSocket 流处理
pub mod viz_data;     // 可视化数据结构
```

**使用模式：**
- `graph_wasm` 提供底层算法
- `lib.rs` 提供 WASM 绑定包装
- `streaming` 和 `viz_data` 提供专用功能模块

---

## 关键代码路径与文件引用

### 导出函数清单

| 函数 | 行号 | 输入 | 输出 | 依赖模块 |
|------|------|------|------|----------|
| `init` | 34-38 | - | - | console_error_panic_hook |
| `create_brain_graph` | 50-54 | `&str` (JSON) | `JsValue` | serde_json |
| `compute_mincut` | 67-72 | `&str` (JSON) | `JsValue` | graph_wasm |
| `compute_topology_metrics` | 86-91 | `&str` (JSON) | `JsValue` | graph_wasm |
| `embed_graph` | 105-110 | `&str`, `usize` | `JsValue` | graph_wasm |
| `decode_state` | 124-129 | `&str` (JSON) | `JsValue` | graph_wasm |
| `load_rvf` | 142-146 | `&[u8]` | `JsValue` | ruv_neural_core::rvf |
| `export_rvf` | 158-179 | `&str` (JSON) | `Vec<u8>` | ruv_neural_core::rvf |
| `version` | 183-185 | - | `String` | env! macro |

### 依赖类型定义

| 类型 | 来源 | 用途 |
|------|------|------|
| `BrainGraph` | `ruv_neural_core::graph` | 脑网络数据结构 |
| `TopologyMetrics` | `ruv_neural_core::topology` | 拓扑指标结果 |
| `RvfFile` | `ruv_neural_core::rvf` | RVF 文件格式 |
| `RvfDataType` | `ruv_neural_core::rvf` | RVF 数据类型枚举 |
| `JsValue` | `wasm_bindgen` | JavaScript 值包装 |
| `JsError` | `wasm_bindgen` | JavaScript 错误 |

### 内部模块依赖

```
lib.rs
├── graph_wasm
│   ├── wasm_mincut
│   ├── wasm_topology_metrics
│   ├── wasm_embed
│   └── wasm_decode
├── streaming (独立模块)
└── viz_data (独立模块)
```

---

## 依赖与外部交互

### Cargo.toml 依赖配置

```toml
[dependencies]
ruv-neural-core = { workspace = true }    # 核心类型
wasm-bindgen = { workspace = true }       # WASM 绑定
js-sys = { workspace = true }             # JS 全局对象
web-sys = { workspace = true }            # Web API
serde = { workspace = true }              # 序列化
serde_json = { workspace = true }         # JSON 处理
serde-wasm-bindgen = "0.6"                # serde-wasm 桥接

[features]
console_error_panic_hook = []             # 可选 panic hook
```

### 与 JavaScript 的交互契约

**输入约定：**
- 所有脑图参数为 JSON 字符串，格式符合 `BrainGraph` 结构
- RVF 数据为原始字节数组 (`Uint8Array`)

**输出约定：**
- 成功：返回序列化的 JavaScript 对象
- 失败：抛出 `JsError`，message 包含错误详情

**示例 JavaScript 调用：**
```javascript
import init, { create_brain_graph, compute_mincut, version } from './ruv_neural_wasm.js';

await init();

const graphJson = JSON.stringify({
    num_nodes: 3,
    edges: [
        { source: 0, target: 1, weight: 0.8, metric: 'Coherence', frequency_band: 'Alpha' }
    ],
    timestamp: 1000.0,
    window_duration_s: 1.0,
    atlas: { Custom: 3 }
});

const graph = create_brain_graph(graphJson);
const mincut = compute_mincut(graphJson);
console.log(`Cut value: ${mincut.cut_value}`);
```

### 与 ruv-neural-core 的交互

**使用模式：**
- 所有核心类型通过 `ruv_neural_core` crate 导入
- 不直接实现算法，仅提供 WASM 绑定层
- 依赖 core 的错误类型实现 `std::error::Error`

---

## 风险、边界与改进建议

### 已知风险

1. **JSON 序列化开销**
   - 所有数据交换都经过 JSON 序列化/反序列化
   - 大图数据可能导致性能瓶颈
   - **缓解：** 使用 RVF 二进制格式传输大数据

2. **单线程执行限制**
   - WASM 在浏览器主线程执行，计算密集型任务会阻塞 UI
   - 500 节点图的 O(V³) 算法可能导致卡顿
   - **缓解：** 使用 Web Workers；实现增量算法

3. **内存管理风险**
   - Rust-WASM 边界需要手动管理内存生命周期
   - 大向量返回给 JS 后，Rust 侧释放可能导致悬垂指针
   - **缓解：** `serde_wasm_bindgen` 自动处理复制；避免返回大缓冲区引用

4. **错误信息丢失**
   - 所有错误统一转换为字符串，丢失结构化信息
   - 难以在 JavaScript 端进行程序化错误处理

### 边界条件

| 边界 | 行为 |
|------|------|
| 无效 JSON 输入 | 返回 `JsError`，包含 serde 错误信息 |
| 空字符串输入 | serde_json 解析失败，返回错误 |
| 超大 RVF 文件 | 受 `MAX_PAYLOAD_LEN` (256MB) 限制 |
| 浏览器不支持 WASM | 加载失败，需在 HTML 中检测 |

### 改进建议

1. **性能优化**
   - 实现直接二进制数据交换，避免 JSON 中间层
   - 使用 `js-sys` 的 `Uint8Array` 视图共享内存
   - 添加 Web Worker 支持，后台执行计算

2. **API 设计改进**
   - 添加批量处理接口，减少多次调用开销
   - 实现流式 API，支持增量数据更新
   - 添加进度回调，用于长时间计算

3. **错误处理增强**
   - 定义结构化错误类型，包含错误码和上下文
   - 在 JavaScript 端提供错误分类工具
   - 添加输入验证，提前发现格式错误

4. **功能扩展**
   - 添加时序图序列支持（`BrainGraphSequence`）
   - 实现 WebSocket 直接集成（目前由 streaming 模块处理）
   - 支持更多导出格式（如 GraphML、GEXF）

5. **开发者体验**
   - 添加 TypeScript 类型定义生成
   - 提供 JavaScript 包装库，简化调用
   - 添加浏览器兼容性检测和降级方案

### 测试覆盖分析

现有测试（187-305 行）覆盖：
- ✅ JSON 解析成功/失败场景
- ✅ mincut 计算基础功能
- ✅ RVF 格式往返测试
- ✅ 版本号返回
- ✅ 状态解码
- ✅ 嵌入维度验证

**缺失测试：**
- WASM 绑定本身的测试（需要 wasm-bindgen-test）
- 大输入数据处理
- 并发调用场景
- 内存泄漏检测
- 浏览器环境集成测试

### 安全考虑

1. **输入验证**
   - 依赖 `serde_json` 的类型安全，但大输入可能导致内存分配失败
   - 建议添加输入大小限制

2. **DoS 防护**
   - 复杂图计算可能导致长时间阻塞
   - 建议添加计算超时或复杂度限制
