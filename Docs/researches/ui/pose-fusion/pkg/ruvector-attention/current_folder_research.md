# ruvector-attention WASM 包研究文档

> 研究对象: `/home/sansha/Github/RuView/ui/pose-fusion/pkg/ruvector-attention`
> 研究时间: 2026-04-05
> 执行器: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与用途

`ruvector-attention` 是一个 **WebAssembly (WASM) 编译的注意力机制库**，专门为浏览器端的姿态估计（Pose Estimation）应用提供高性能的神经网络注意力计算能力。它是 RuVector 生态系统的一部分，版本号为 **v2.0.5**。

### 1.2 核心场景

该包主要服务于以下场景：

1. **双模态姿态融合 (Dual-Modal Pose Fusion)**: 在 `ui/pose-fusion` 项目中，结合视频（视觉）和 CSI（WiFi信号）两种模态的数据进行人体姿态估计
2. **浏览器端实时推理**: 通过 WASM 在浏览器中直接执行注意力计算，无需后端服务器
3. **多注意力机制支持**: 提供 6 种不同的注意力机制，用于不同的特征提取阶段

### 1.3 架构位置

```
ui/pose-fusion/
├── js/
│   ├── cnn-embedder.js      # 调用方: 使用 ruvector-attention 进行特征提取
│   ├── fusion-engine.js     # 调用方: 使用向量运算工具函数
│   ├── pose-decoder.js      # 调用方: 使用注意力统计功能
│   └── main.js              # 调用方: 初始化 WASM 模块
├── pkg/
│   └── ruvector-attention/  # 本研究对象
│       ├── ruvector_attention_wasm.js          # Node.js/CJS 入口
│       ├── ruvector_attention_browser.js       # 浏览器 ESM 包装器
│       ├── ruvector_attention_wasm_bg.wasm     # WASM 二进制 (154KB)
│       ├── ruvector_attention_wasm.d.ts        # TypeScript 类型定义
│       └── package.json
```

---

## 2. 功能点目的

### 2.1 注意力机制类 (6种)

| 类名 | 用途 | 算法特点 |
|------|------|----------|
| `WasmMultiHeadAttention` | 全局空间推理 | 标准多头注意力，捕捉长距离依赖 |
| `WasmFlashAttention` | 高效预筛选 | O(n) 复杂度，分块计算减少内存访问 |
| `WasmHyperbolicAttention` | 层次化身体结构 | 在庞加莱球模型上计算，适合树状结构 |
| `WasmLinearAttention` | 快速细节优化 | Performer 风格，O(n) 线性复杂度 |
| `WasmMoEAttention` | 身体区域专家路由 | Mixture of Experts，不同身体部位使用不同专家 |
| `WasmLocalGlobalAttention` | 局部细节+全局上下文 | 结合局部窗口和全局 token |

### 2.2 优化器类 (3种)

| 类名 | 用途 |
|------|------|
| `WasmAdam` | Adam 优化器，用于训练时的参数更新 |
| `WasmAdamW` | AdamW (解耦权重衰减)，更稳定的训练 |
| `WasmSGD` | 带动量的 SGD 优化器 |

### 2.3 学习率调度器

| 类名 | 用途 |
|------|------|
| `WasmLRScheduler` | 带 warmup 和余弦衰减的学习率调度 |

### 2.4 损失函数

| 类名 | 用途 |
|------|------|
| `WasmInfoNCELoss` | 对比学习损失，用于训练嵌入空间 |

### 2.5 工具函数

| 函数名 | 用途 |
|--------|------|
| `scaled_dot_attention` | 缩放点积注意力计算 |
| `softmax` | Softmax 归一化 |
| `normalize` | L2 归一化 |
| `l2_norm` | 计算 L2 范数 |
| `cosine_similarity` | 余弦相似度计算 |
| `batch_normalize` | 批归一化 |
| `pairwise_distances` | 向量间成对距离计算 |
| `attention_weights` | 从分数计算注意力权重 |
| `random_orthogonal_matrix` | 生成随机正交矩阵（用于初始化） |
| `available_mechanisms` | 获取可用的注意力机制列表 |
| `init` | 初始化 WASM 模块 |
| `version` | 获取版本信息 |

---

## 3. 具体技术实现

### 3.1 WASM 绑定架构

该包使用 **wasm-bindgen** 从 Rust 源码编译生成，包含两种使用模式：

#### 3.1.1 Node.js/CJS 模式 (`ruvector_attention_wasm.js`)

```javascript
// 同步加载 WASM 文件
const wasmPath = `${__dirname}/ruvector_attention_wasm_bg.wasm`;
const wasmBytes = require('fs').readFileSync(wasmPath);
const wasmModule = new WebAssembly.Module(wasmBytes);
let wasm = new WebAssembly.Instance(wasmModule, __wbg_get_imports()).exports;
```

#### 3.1.2 浏览器 ESM 模式 (`ruvector_attention_browser.js`)

```javascript
// 异步 fetch 加载 WASM
export default async function initWasm() {
  const wasmUrl = new URL('ruvector_attention_wasm_bg.wasm', import.meta.url);
  const imports = _mod.__wbg_get_imports();
  let result;
  if (typeof WebAssembly.instantiateStreaming === 'function') {
    try {
      result = await WebAssembly.instantiateStreaming(fetch(wasmUrl), imports);
    } catch (e) {
      // Fallback
      const bytes = await (await fetch(wasmUrl)).arrayBuffer();
      result = await WebAssembly.instantiate(bytes, imports);
    }
  }
  _wasm = result.instance.exports;
  _wasm.__wbindgen_start();
}
```

### 3.2 内存管理

#### 3.2.1 JS 堆管理

```javascript
// 128 个 slot 的堆，用于管理 JS 对象引用
const heap = new Array(128).fill(undefined);
heap.push(undefined, null, true, false);
let heap_next = heap.length;

function addHeapObject(obj) {
  if (heap_next === heap.length) heap.push(heap.length + 1);
  const idx = heap_next;
  heap_next = heap[idx];
  heap[idx] = obj;
  return idx;
}
```

#### 3.2.2 FinalizationRegistry

使用 `FinalizationRegistry` 自动释放 WASM 对象：

```javascript
const WasmMultiHeadAttentionFinalization = new FR(
  ptr => wasm().__wbg_wasmmultiheadattention_free(ptr >>> 0, 1)
);
```

#### 3.2.3 内存视图缓存

```javascript
let cachedDataViewMemory0 = null;
let cachedUint8ArrayMemory0 = null;
let cachedFloat32ArrayMemory0 = null;

function getDataViewMemory0() {
  if (cachedDataViewMemory0 === null || 
      cachedDataViewMemory0.buffer !== wasm().memory.buffer)
    cachedDataViewMemory0 = new DataView(wasm().memory.buffer);
  return cachedDataViewMemory0;
}
```

### 3.3 6 阶段注意力管道 (CNN Embedder 使用)

在 `cnn-embedder.js` 中实现的完整处理流程：

```
输入: Conv2D 输出 (spatial tokens)
  │
  ▼
┌─────────────────────────────────────────────────────────────┐
│ Stage 1: Flash Attention                                     │
│   - 用途: 高效 O(n) 预筛选                                    │
│   - 参数: block_size = 8                                     │
│   - 输出: flashOut[16]                                       │
├─────────────────────────────────────────────────────────────┤
│ Stage 2: Multi-Head Attention                                │
│   - 用途: 全局空间推理                                        │
│   - 参数: num_heads = 4                                      │
│   - 输出: mhaOut[16]                                         │
├─────────────────────────────────────────────────────────────┤
│ Stage 3: Hyperbolic Attention                                │
│   - 用途: 层次化身体结构 (Poincaré ball)                      │
│   - 参数: curvature = -1.0                                   │
│   - 输出: hyOut[16]                                          │
├─────────────────────────────────────────────────────────────┤
│ Stage 4: Linear Attention                                    │
│   - 用途: O(n) 快速细节优化 (手脚等 extremities)              │
│   - 参数: num_features = 16                                  │
│   - 输出: linOut[16]                                         │
├─────────────────────────────────────────────────────────────┤
│ Stage 5: MoE Attention                                       │
│   - 用途: 身体区域专家路由                                    │
│   - 参数: num_experts = 3, top_k = 2                         │
│   - 输出: moeOut[16]                                         │
├─────────────────────────────────────────────────────────────┤
│ Stage 6: Local-Global Attention                              │
│   - 用途: 局部细节 + 全局上下文融合                           │
│   - 参数: local_window = 4, global_tokens = 2                │
│   - 输出: lgOut[16]                                          │
└─────────────────────────────────────────────────────────────┘
  │
  ▼
混合: 使用 softmax 对 6 个阶段输出进行加权混合
  │
  ▼
输出: 128 维嵌入向量
```

### 3.4 数据流与类型

#### 3.4.1 输入数据格式

```typescript
// Query 向量
query: Float32Array  // 长度 = dim (通常是 16)

// Keys 和 Values 数组
keys: Float32Array[]   // 数组长度 = num_tokens
values: Float32Array[] // 数组长度 = num_tokens
```

#### 3.4.2 构造函数参数

```typescript
// WasmMultiHeadAttention
constructor(dim: number, num_heads: number)

// WasmFlashAttention  
constructor(dim: number, block_size: number)

// WasmHyperbolicAttention
constructor(dim: number, curvature: number)

// WasmMoEAttention
constructor(dim: number, num_experts: number, top_k: number)

// WasmLinearAttention
constructor(dim: number, num_features: number)

// WasmLocalGlobalAttention
constructor(dim: number, local_window: number, global_tokens: number)
```

### 3.5 WASM 导出函数 (底层接口)

```typescript
// ruvector_attention_wasm_bg.wasm.d.ts
export const memory: WebAssembly.Memory;

// 类析构函数
export const __wbg_wasmmultiheadattention_free: (a: number, b: number) => void;
export const __wbg_wasmflashattention_free: (a: number, b: number) => void;
// ... 其他类的析构函数

// 类构造函数
export const wasmmultiheadattention_new: (a: number, b: number, c: number) => void;
export const wasmflashattention_new: (a: number, b: number) => number;
// ...

// 类方法
export const wasmmultiheadattention_compute: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
export const wasmflashattention_compute: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
// ...

// 工具函数
export const softmax: (a: number, b: number, c: number) => void;
export const normalize: (a: number, b: number, c: number, d: number) => void;
export const cosine_similarity: (a: number, b: number, c: number, d: number, e: number) => void;
export const available_mechanisms: () => number;
export const version: (a: number) => void;

// wasm-bindgen 内部导出
export const __wbindgen_export: (a: number, b: number) => number;
export const __wbindgen_add_to_stack_pointer: (a: number) => number;
export const __wbindgen_start: () => void;
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用方代码路径

#### 4.1.1 CNN Embedder (`ui/pose-fusion/js/cnn-embedder.js`)

```javascript
// 第 77-118 行: WASM 加载
async tryLoadWasm(wasmPath) {
  const attnBase = new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url).href;
  const mod = await import(attnBase);
  await mod.default();  // 异步初始化
  mod.init();

  // 创建所有 6 种注意力机制实例
  this.rvAttention = new mod.WasmMultiHeadAttention(16, 4);
  this.rvFlash = new mod.WasmFlashAttention(16, 8);
  this.rvHyperbolic = new mod.WasmHyperbolicAttention(16, -1.0);
  this.rvMoE = new mod.WasmMoEAttention(16, 3, 2);
  this.rvLinear = new mod.WasmLinearAttention(16, 16);
  this.rvLocalGlobal = new mod.WasmLocalGlobalAttention(16, 4, 2);
}

// 第 220-344 行: 6 阶段注意力管道
_extractWithAttention(convOut, numTokens, channels) {
  // Stage 1: Flash Attention
  const flashOut = new Float32Array(channels);
  const result = this.rvFlash.compute(tokens[0], tokens, tokens);
  
  // Stage 2-6: 其他注意力机制...
  
  // 混合所有阶段输出
  const blended = new Float32Array(channels);
  mod.softmax(logEnergies);
}
```

#### 4.1.2 Fusion Engine (`ui/pose-fusion/js/fusion-engine.js`)

```javascript
// 第 103-107 行: 使用 WASM 归一化
if (this.wasmModule) {
  try { this.wasmModule.normalize(fused); } 
  catch (_) { this._jsNormalize(fused); }
}

// 第 150-152 行: 使用 WASM 余弦相似度
if (this.wasmModule) {
  try { return this.wasmModule.cosine_similarity(v, c); } 
  catch (_) { /* fallback */ }
}
```

#### 4.1.3 Main Entry (`ui/pose-fusion/js/main.js`)

```javascript
// 第 125-136 行: 初始化 WASM 并共享模块
const wasmBase = new URL('../pkg/ruvector-attention', import.meta.url).href;
visualCnn.tryLoadWasm(wasmBase).then((ok) => {
  if (visualCnn.rvModule) fusionEngine.setWasmModule(visualCnn.rvModule);
});
```

### 4.2 Rust 源码引用

虽然 WASM 包是预编译的，但其 Rust 源码依赖可以在以下位置找到：

```
rust-port/wifi-densepose-rs/
├── Cargo.toml  # 定义 ruvector-attention = "2.0.4" 依赖
├── crates/
│   ├── wifi-densepose-ruvector/
│   │   └── src/
│   │       ├── signal/bvp.rs          # 使用 ScaledDotProductAttention
│   │       └── viewpoint/attention.rs # 跨视角注意力实现
│   ├── wifi-densepose-signal/
│   │   └── src/bvp.rs                 # 注意力加权 BVP
│   ├── wifi-densepose-train/
│   │   └── src/model.rs               # 训练模型使用注意力
│   └── wifi-densepose-signal/
│       └── src/ruvsense/              # 姿态追踪使用注意力
```

### 4.3 文件清单

| 文件 | 大小 | 用途 |
|------|------|------|
| `ruvector_attention_wasm.js` | 48KB | Node.js/CJS 入口，同步加载 |
| `ruvector_attention_browser.js` | 27KB | 浏览器 ESM 包装器，异步加载 |
| `ruvector_attention_wasm_bg.wasm` | 154KB | WASM 二进制代码 |
| `ruvector_attention_wasm.d.ts` | 8.5KB | TypeScript 类型定义（高层） |
| `ruvector_attention_wasm_bg.wasm.d.ts` | 5KB | WASM 底层绑定类型定义 |
| `package.json` | 0.7KB | npm 包配置 |
| `LICENSE` | 1KB | MIT 许可证 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖 (编译时)

```
ruvector-attention v2.0.4 (Rust crate)
  ├── wasm-bindgen v0.2 (WASM/JS 绑定)
  ├── js-sys v0.3 (JS API 绑定)
  └── web-sys v0.3 (Web API 绑定)
```

### 5.2 下游调用方

```
ui/pose-fusion/
├── js/cnn-embedder.js      # 主要调用方，使用全部 6 种注意力
├── js/fusion-engine.js     # 使用工具函数 (normalize, cosine_similarity)
├── js/pose-decoder.js      # 使用注意力统计
└── js/main.js              # 初始化入口
```

### 5.3 外部系统交互

| 交互对象 | 方式 | 目的 |
|----------|------|------|
| WebAssembly.Memory | 内存共享 | JS 和 WASM 之间传递数据 |
| FinalizationRegistry | 自动垃圾回收 | WASM 对象自动释放 |
| fetch API | 加载 WASM 文件 | 浏览器模式下获取 .wasm 文件 |
| console | 日志输出 | `log()` 和 `log_error()` 函数 |

### 5.4 与 Rust 后端的关联

```
Rust 后端 (crates.io)
  │
  ├── ruvector-attention v2.0.4
  │     └── 被 wifi-densepose-signal 依赖
  │     └── 被 wifi-densepose-train 依赖
  │     └── 被 wifi-densepose-ruvector 依赖
  │
  └── 编译为 WASM
        │
        ▼
  ui/pose-fusion/pkg/ruvector-attention/
        │
        └── 被浏览器 JS 调用
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存安全风险

```javascript
// 风险: WASM 内存缓冲区在调用后可能被释放
// ruvector_attention_wasm.js 第 183-184 行
var v2 = getArrayF32FromWasm0(r0, r1).slice();
wasm.__wbindgen_export4(r0, r1 * 4, 4);  // 释放内存
```

**缓解**: 使用 `.slice()` 创建副本，避免使用已释放的内存。

#### 6.1.2 异常处理边界

```javascript
// cnn-embedder.js 中的防御式编程
try {
  const result = this.rvFlash.compute(tokens[0], tokens, tokens);
} catch (_) {
  flashOut.set(tokens[0]);  // fallback
}
```

每个注意力阶段都有 try-catch 包装，但异常原因未记录。

#### 6.1.3 单例初始化风险

```javascript
// ruvector_attention_browser.js 第 599-619 行
let _initialized = false;
export default async function initWasm() {
  if (_initialized) return;  // 防止重复初始化
  // ...
}
```

如果初始化失败，`_initialized` 仍为 false，允许重试。

### 6.2 性能边界

| 指标 | 数值 | 说明 |
|------|------|------|
| WASM 文件大小 | 154KB | 需要网络下载 |
| 堆初始大小 | 128 slots | JS 对象引用管理 |
| 最大 Token 数 | 64 | cnn-embedder.js 中硬编码限制 |
| 嵌入维度 | 16 (内部) → 128 (输出) | 注意力计算使用 16 维 |
| 注意力头数 | 4 | Multi-Head Attention 配置 |

### 6.3 兼容性边界

| 环境 | 支持状态 | 说明 |
|------|----------|------|
| Chrome/Edge | ✅ 支持 | WebAssembly.instantiateStreaming |
| Firefox | ✅ 支持 | 需要正确的 MIME 类型 |
| Safari | ⚠️ 部分 | 可能需要 fetch fallback |
| Node.js | ✅ 支持 | 使用 ruvector_attention_wasm.js |
| 旧浏览器 | ❌ 不支持 | 无 WebAssembly 支持 |

### 6.4 改进建议

#### 6.4.1 短期改进

1. **添加加载超时处理**
   ```javascript
   // 当前没有超时机制
   const result = await WebAssembly.instantiateStreaming(fetch(wasmUrl), imports);
   ```

2. **增加初始化状态反馈**
   ```javascript
   // 建议添加进度回调
   initWasm({ onProgress: (p) => console.log(`${p}% loaded`) })
   ```

3. **异常信息增强**
   ```javascript
   // 当前: catch (_) { ... }
   // 建议: catch (e) { console.warn('[RuVector] FlashAttention failed:', e); }
   ```

#### 6.4.2 中期改进

1. **Worker 线程支持**
   - 当前在主线程执行，可能阻塞 UI
   - 建议添加 Web Worker 包装器

2. **量化支持**
   - 使用 int8 量化减少 WASM 文件大小
   - 参考项目中的 `v3-performance-optimization` skill

3. **Streaming 优化**
   - 支持渐进式加载
   - 优先加载核心注意力机制，延迟加载其他

#### 6.4.3 长期改进

1. **WebGPU 后端**
   - 当前使用 CPU 计算
   - 添加 WebGPU 计算着色器支持大规模并行

2. **模型热更新**
   - 支持运行时加载新注意力权重
   - 无需重新初始化整个 WASM 模块

3. **与 Rust 后端统一**
   - 当前浏览器和 Rust 后端使用不同代码路径
   - 建议通过共享 WASM 核心实现统一

### 6.5 测试建议

```javascript
// 建议添加的单元测试

describe('RuVector Attention WASM', () => {
  test('all 6 attention mechanisms are available', async () => {
    const mechs = mod.available_mechanisms();
    expect(mechs).toContain('multi-head');
    expect(mechs).toContain('flash');
    expect(mechs).toContain('hyperbolic');
    expect(mechs).toContain('linear');
    expect(mechs).toContain('moe');
    expect(mechs).toContain('local-global');
  });

  test('memory does not leak after 1000 iterations', async () => {
    const initialMemory = wasm.memory.buffer.byteLength;
    for (let i = 0; i < 1000; i++) {
      const attn = new mod.WasmMultiHeadAttention(16, 4);
      attn.compute(query, keys, values);
      attn.free();
    }
    // 强制 GC 后检查内存
  });

  test('graceful fallback when WASM fails', async () => {
    // 模拟 WASM 加载失败
    // 验证 JS fallback 是否正常工作
  });
});
```

---

## 7. 附录

### 7.1 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.0.5 | 当前 | 本研究对象版本 |
| 2.0.4 | 之前 | Rust 后端依赖版本 |

### 7.2 相关 ADR

- **ADR-017**: RuVector 集成点定义
- **ADR-031**: 跨视角注意力与几何偏置
- **ADR-040**: WASM edge crate 架构

### 7.3 参考资料

- `CLAUDE.md` 第 V3 性能优化章节
- `.claude/skills/v3-performance-optimization/SKILL.md`
- `docs/build-guide.md` WASM 构建指南
