# ui/pose-fusion/pkg 深度研究文档

**研究范围**: `ui/pose-fusion/pkg` 目录及其调用上下文  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  
**文档版本**: 1.0

---

## 1. 场景与职责

### 1.1 目录定位

`ui/pose-fusion/pkg` 是 RuView 双模态姿态估计演示系统的 **WebAssembly (WASM) 核心计算包目录**，位于前端 UI 与底层 Rust 算法之间的关键边界层。该目录包含两个独立的 WASM 模块：

| 子目录 | 模块名称 | 版本 | 二进制大小 | 职责 |
|--------|----------|------|------------|------|
| `ruvector-attention/` | ruvector-attention-wasm | 2.0.5 | ~151KB | 6种注意力机制 + 优化器 + 损失函数 |
| `ruvector_cnn_wasm/` | ruvector-cnn-wasm | 0.1.0 | ~52KB | CNN特征提取 + SIMD操作 + 度量学习损失 |

### 1.2 系统架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                        浏览器前端层                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ pose-fusion │  │  pose-fusion│  │   pose-fusion/js/       │  │
│  │   .html     │──│  /css/      │──│  (main.js, cnn-embedder │  │
│  │             │  │  style.css  │  │   fusion-engine.js...)  │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
│                              │                                   │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              ui/pose-fusion/pkg/ (本研究目标)               │  │
│  │  ┌─────────────────────┐  ┌─────────────────────────────┐ │  │
│  │  │ ruvector-attention/ │  │    ruvector_cnn_wasm/       │ │  │
│  │  │ • 6种注意力机制      │  │  • CNN图像特征提取           │ │  │
│  │  │ • Adam/AdamW/SGD    │  │  • SIMD向量操作              │ │  │
│  │  │ • InfoNCE/Triplet   │  │  • BatchNorm/GlobalPool      │ │  │
│  │  │   损失函数           │  │  • 度量学习损失              │ │  │
│  │  └─────────────────────┘  └─────────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
└──────────────────────────────┼───────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Rust 原生实现层 (wasm-pack构建)                │
│         (vendor/ruvector/crates/ 或外部 crate 依赖)               │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

1. **高性能神经网络推理**: 在浏览器中执行接近原生的神经网络计算，避免 JavaScript 的性能瓶颈
2. **多模态特征融合**: 支持视频 (RGB) 和 CSI (WiFi信道状态信息) 两种模态的嵌入向量提取与融合
3. **注意力机制加速**: 提供 6 种先进的注意力机制实现，用于姿态解码的关键点精确定位
4. **训练支持**: 包含优化器 (Adam/AdamW/SGD) 和对比学习损失函数，支持在线/离线微调

---

## 2. 功能点目的

### 2.1 ruvector-attention-wasm (v2.0.5)

#### 2.1.1 6种注意力机制

| 类名 | 构造函数参数 | 算法复杂度 | 适用场景 |
|------|-------------|-----------|----------|
| `WasmMultiHeadAttention` | `(dim, num_heads)` | O(n²) | 全局空间关系建模 |
| `WasmFlashAttention` | `(dim, block_size)` | O(n) | 高效预筛选，内存优化 |
| `WasmHyperbolicAttention` | `(dim, curvature)` | O(n²) | 层次化身体结构 (Poincaré球) |
| `WasmMoEAttention` | `(dim, num_experts, top_k)` | O(k·n) | 身体区域专家路由 |
| `WasmLinearAttention` | `(dim, num_features)` | O(n) | 快速细节精修 (Performer风格) |
| `WasmLocalGlobalAttention` | `(dim, local_window, global_tokens)` | O(n) | 局部细节+全局上下文平衡 |

#### 2.1.2 优化器

- **WasmAdam**: 自适应矩估计，支持学习率动态调整
- **WasmAdamW**: 解耦权重衰减的 Adam 变体
- **WasmSGD**: 带动量的随机梯度下降

#### 2.1.3 学习率调度

- **WasmLRScheduler**: Warmup + Cosine Decay 调度策略

#### 2.1.4 损失函数

- **WasmInfoNCELoss**: SimCLR 风格的对比学习损失，支持温度参数调节
- (注: ruvector_cnn_wasm 中也包含 TripletLoss)

#### 2.1.5 工具函数

```typescript
// 向量操作
cosine_similarity(a: Float32Array, b: Float32Array): number
normalize(vec: Float32Array): void
l2_norm(vec: Float32Array): number
softmax(vec: Float32Array): void
batch_normalize(vectors: any, epsilon?: number): Float32Array
pairwise_distances(vectors: any): Float32Array

// 注意力计算
scaled_dot_attention(query, keys, values, scale?): Float32Array
attention_weights(scores, temperature?): void
random_orthogonal_matrix(dim): Float32Array
available_mechanisms(): any  // 返回支持的机制列表
version(): string
init(): void  // 初始化 panic hook
```

### 2.2 ruvector-cnn-wasm (v0.1.0)

#### 2.2.1 CNN 特征提取器

- **WasmCnnEmbedder**: 主嵌入器类
  - `extract(image_data, width, height)`: 从 RGB 图像提取特征向量
  - `cosine_similarity(a, b)`: 计算嵌入间相似度
  - 配置项: `embedding_dim`, `input_size`, `normalize`

#### 2.2.2 层操作 (LayerOps)

- `batch_norm(input, gamma, beta, mean, _var, epsilon)`: 批归一化
- `global_avg_pool(input, height, width, channels)`: 全局平均池化

#### 2.2.3 SIMD 操作 (SimdOps)

- `dot_product(a, b)`: 向量点积
- `l2_normalize(data)`: L2 归一化
- `relu(data)`: ReLU 激活
- `relu6(data)`: ReLU6 激活 (移动端优化)

#### 2.2.4 度量学习损失

- **WasmInfoNCELoss**: 批量嵌入对的对比损失
- **WasmTripletLoss**: 三元组损失 (支持批量和单样本)

---

## 3. 具体技术实现

### 3.1 WASM-JS 绑定架构

#### 3.1.1 wasm-bindgen 生成的绑定层

两个模块均使用 `wasm-pack` + `wasm-bindgen` 构建，生成以下文件：

```
ruvector-attention/
├── ruvector_attention_wasm.js      # Node.js CJS 绑定 (主入口)
├── ruvector_attention_wasm.d.ts    # TypeScript 类型定义
├── ruvector_attention_wasm_bg.wasm.d.ts  # WASM 底层类型
├── ruvector_attention_browser.js   # 浏览器 ESM 包装器 (关键!)
└── ruvector_attention_wasm_bg.wasm # 编译后的 WASM 二进制

ruvector_cnn_wasm/
├── ruvector_cnn_wasm.js           # ESM 绑定
└── ruvector_cnn_wasm_bg.wasm      # 编译后的 WASM 二进制
```

#### 3.1.2 浏览器适配策略

**关键发现**: `ruvector_attention_browser.js` 是一个手工编写的浏览器适配层，解决 wasm-pack 默认生成 Node.js 绑定的问题：

```javascript
// ruvector_attention_browser.js 核心逻辑
// 1. 使用 fetch() 而非 fs.readFileSync 加载 WASM
// 2. 通过 IIFE 封装 CJS 模块，避免污染全局作用域
// 3. 提供统一的 ESM 导出接口

export default async function initWasm() {
  const wasmUrl = new URL('ruvector_attention_wasm_bg.wasm', import.meta.url);
  const imports = _mod.__wbg_get_imports();
  
  // 优先使用 streaming instantiation
  if (typeof WebAssembly.instantiateStreaming === 'function') {
    result = await WebAssembly.instantiateStreaming(fetch(wasmUrl), imports);
  } else {
    // Fallback 到 arrayBuffer
    const bytes = await (await fetch(wasmUrl)).arrayBuffer();
    result = await WebAssembly.instantiate(bytes, imports);
  }
  
  _wasm = result.instance.exports;
  _wasm.__wbindgen_start();
}
```

### 3.2 内存管理

#### 3.2.1 FinalizationRegistry 模式

两个模块均使用 `FinalizationRegistry` 实现自动内存释放：

```javascript
// ruvector_attention_wasm.js
const WasmMultiHeadAttentionFinalization = 
  typeof FinalizationRegistry !== 'undefined'
    ? new FinalizationRegistry(ptr => wasm.__wbg_wasmmultiheadattention_free(ptr >>> 0, 1))
    : { register: () => {}, unregister: () => {} };

class WasmMultiHeadAttention {
  free() {
    const ptr = this.__wbg_ptr; 
    this.__wbg_ptr = 0;
    WasmMultiHeadAttentionFinalization.unregister(this);
    wasm.__wbg_wasmmultiheadattention_free(ptr, 0);
  }
}
```

#### 3.2.2 堆管理

- **Heap 结构**: 固定大小数组 (ruvector-attention: 128 slots, ruvector-cnn: 1024 slots)
- **对象引用**: 使用索引而非直接引用，支持跨 WASM-JS 边界传递
- **GC 回退**: 当 `FinalizationRegistry` 不可用时，提供空实现避免崩溃

### 3.3 6阶段注意力流水线 (核心算法)

在 `cnn-embedder.js` 中实现的完整流水线：

```javascript
_extractWithAttention(convOut, numTokens, channels) {
  // 1. 空间令牌子采样 (最多64个)
  const maxTokens = 64;
  const step = numTokens > maxTokens ? Math.floor(numTokens / maxTokens) : 1;
  
  // 2. 生成查询令牌
  const numQueries = Math.min(4, tokens.length);
  
  // === Stage 1: Flash Attention (O(n) 预筛选) ===
  const flashOut = this.rvFlash.compute(tokens[0], tokens, tokens);
  
  // === Stage 2: Multi-Head Attention (全局空间推理) ===
  for (let q = 0; q < numQueries; q++) {
    const result = this.rvAttention.compute(queryToken, tokens, tokens);
    mhaOut[c] += result[c] / numQueries;  // 平均池化
  }
  
  // === Stage 3: Hyperbolic Attention (层次化身体结构) ===
  const hyOut = this.rvHyperbolic.compute(mhaOut, tokens, tokens);
  
  // === Stage 4: Linear Attention (O(n) 快速精修) ===
  const linOut = this.rvLinear.compute(hyOut, tokens, tokens);
  
  // === Stage 5: MoE Attention (身体区域专家路由) ===
  const moeOut = this.rvMoE.compute(linOut, tokens, tokens);
  
  // === Stage 6: Local-Global Attention (细节+上下文) ===
  const lgOut = this.rvLocalGlobal.compute(moeOut, tokens, tokens);
  
  // === 混合所有6个阶段输出 ===
  // 使用 log-energy 防止 softmax 溢出
  const logEnergies = stages.map(s => Math.log(this._energy(s)));
  mod.softmax(logEnergies);  // WASM 加速
  
  // 加权混合
  for (let c = 0; c < channels; c++) {
    for (let s = 0; s < 6; s++) {
      blended[c] += logEnergies[s] * stages[s][c];
    }
  }
}
```

### 3.4 数据流与类型转换

#### 3.4.1 JS TypedArray → WASM

```javascript
// Float32Array 传递
function passArrayF32ToWasm0(arg, malloc) {
  const ptr = malloc(arg.length * 4, 4) >>> 0;
  getFloat32ArrayMemory0().set(arg, ptr / 4);
  WASM_VECTOR_LEN = arg.length;
  return ptr;
}

// Uint8Array 传递 (图像数据)
function passArray8ToWasm0(arg, malloc) {
  const ptr = malloc(arg.length * 1, 1) >>> 0;
  getUint8ArrayMemory0().set(arg, ptr / 1);
  WASM_VECTOR_LEN = arg.length;
  return ptr;
}
```

#### 3.4.2 WASM → JS 结果提取

```javascript
function getArrayF32FromWasm0(ptr, len) {
  ptr = ptr >>> 0;
  return getFloat32ArrayMemory0().subarray(ptr / 4, ptr / 4 + len);
}

// 使用 slice() 创建副本，然后立即释放 WASM 内存
const v2 = getArrayF32FromWasm0(r0, r1).slice();
wasm.__wbindgen_export4(r0, r1 * 4, 4);  // 释放
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用方代码路径

#### 4.1.1 主入口: main.js

```javascript
// ui/pose-fusion/js/main.js
// 第125-137行: WASM 加载与初始化

const wasmBase = new URL('../pkg/ruvector-attention', import.meta.url).href;
visualCnn.tryLoadWasm(wasmBase).then((ok) => {
  if (visualCnn.rvModule) fusionEngine.setWasmModule(visualCnn.rvModule);
  // 更新 UI 后端标签
  const backendEl = document.getElementById('cnn-backend');
  if (backendEl) {
    backendEl.textContent = ok && visualCnn.useRuVector
      ? `RuVector WASM v${visualCnn.rvModule.version()} — 6 attention mechanisms`
      : 'ruvector-cnn (JS fallback)';
  }
});
```

#### 4.1.2 CNN 嵌入器: cnn-embedder.js

```javascript
// ui/pose-fusion/js/cnn-embedder.js
// 第77-118行: WASM 加载策略 (双重回退)

async tryLoadWasm(wasmPath) {
  // 第一优先: RuVector Attention WASM (浏览器 ESM 构建)
  try {
    const attnBase = new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url).href;
    const mod = await import(attnBase);
    await mod.default();  // 异步 WASM 初始化
    mod.init();
    
    // 创建全部6种注意力机制实例
    this.rvAttention = new mod.WasmMultiHeadAttention(16, 4);
    this.rvFlash = new mod.WasmFlashAttention(16, 8);
    this.rvHyperbolic = new mod.WasmHyperbolicAttention(16, -1.0);
    this.rvMoE = new mod.WasmMoEAttention(16, 3, 2);
    this.rvLinear = new mod.WasmLinearAttention(16, 16);
    this.rvLocalGlobal = new mod.WasmLocalGlobalAttention(16, 4, 2);
    this.useRuVector = true;
    return true;
  } catch (e) { /* 回退到 legacy */ }
  
  // 第二优先: ruvector-cnn-wasm (传统路径)
  try {
    const mod = await import(`${wasmPath}/ruvector_cnn_wasm.js`);
    await mod.default();
    this.wasmEmbedder = new mod.WasmCnnEmbedder(config);
    return true;
  } catch (e) { /* 使用 JS 回退 */ }
}
```

#### 4.1.3 融合引擎: fusion-engine.js

```javascript
// ui/pose-fusion/js/fusion-engine.js
// 使用 WASM 进行向量归一化和余弦相似度计算

fuse(videoEmb, csiEmb, mode = 'dual') {
  // ... 加权融合逻辑 ...
  
  // 使用 WASM 归一化
  if (this.wasmModule) {
    try { this.wasmModule.normalize(fused); } 
    catch (_) { this._jsNormalize(fused); }
  }
}

getCrossModalSimilarity() {
  if (this.wasmModule) {
    try { return this.wasmModule.cosine_similarity(v, c); } 
    catch (_) { /* JS 回退 */ }
  }
}
```

### 4.2 被调用方 (WASM 导出函数)

#### 4.2.1 ruvector-attention WASM 导出 (来自 .d.ts)

```typescript
// 注意力机制
wasmmultiheadattention_new(a: number, b: number, c: number): void;
wasmmultiheadattention_compute(a: number, b: number, c: number, d: number, e: number, f: number): void;
wasmflashattention_new(a: number, b: number): number;
wasmflashattention_compute(a: number, b: number, c: number, d: number, e: number, f: number): void;
// ... (其他注意力机制类似)

// 优化器
wasmadam_new(a: number, b: number): number;
wasmadam_step(a: number, b: number, c: number, d: number, e: number, f: number): void;
// ... (AdamW, SGD 类似)

// 工具函数
cosine_similarity(a: number, b: number, c: number, d: number, e: number): void;
normalize(a: number, b: number, c: number, d: number): void;
softmax(a: number, b: number, c: number): void;
```

### 4.3 关键文件清单

| 文件路径 | 类型 | 行数 | 职责 |
|---------|------|------|------|
| `pkg/ruvector-attention/ruvector_attention_browser.js` | JS (手工) | 642 | 浏览器 ESM 适配层 |
| `pkg/ruvector-attention/ruvector_attention_wasm.js` | JS (生成) | 1417 | wasm-bindgen Node.js 绑定 |
| `pkg/ruvector-attention/ruvector_attention_wasm.d.ts` | TS 类型 | 359 | TypeScript 类型定义 |
| `pkg/ruvector-attention/ruvector_attention_wasm_bg.wasm.d.ts` | TS 类型 | 71 | WASM 底层类型 |
| `pkg/ruvector-attention/ruvector_attention_wasm_bg.wasm` | 二进制 | - | 编译后的 WASM (~151KB) |
| `pkg/ruvector_cnn_wasm/ruvector_cnn_wasm.js` | JS (生成) | 802 | ESM 绑定 |
| `pkg/ruvector_cnn_wasm/ruvector_cnn_wasm_bg.wasm` | 二进制 | - | 编译后的 WASM (~52KB) |
| `../js/cnn-embedder.js` | JS (调用方) | 443 | CNN 特征提取器 |
| `../js/fusion-engine.js` | JS (调用方) | 183 | 嵌入融合引擎 |
| `../js/main.js` | JS (调用方) | 472 | 主程序入口 |
| `../build.sh` | Shell | 30 | WASM 构建脚本 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 构建时依赖

```bash
# build.sh 要求的工具链
wasm-pack  # cargo install wasm-pack
```

#### 5.1.2 运行时依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| WebAssembly API | 浏览器原生 | `WebAssembly.instantiateStreaming`, `WebAssembly.Memory` |
| FinalizationRegistry | 浏览器原生 | 自动内存管理 (ES2021+) |
| Fetch API | 浏览器原生 | WASM 二进制加载 |
| TextEncoder/TextDecoder | 浏览器原生 | 字符串编解码 |

#### 5.1.3 上游 Rust 源码

```
# 预期路径 (实际构建时)
vendor/ruvector/crates/ruvector-cnn-wasm/     → pkg/ruvector_cnn_wasm/
vendor/ruvector/crates/ruvector-attention-wasm/ → pkg/ruvector-attention/
```

**注意**: 当前仓库中 `vendor/ruvector` 目录不存在，WASM 文件是预构建提交的。

### 5.2 下游调用方

```
ui/pose-fusion/js/main.js           # 主程序，初始化 WASM
ui/pose-fusion/js/cnn-embedder.js   # CNN 特征提取，6阶段注意力
ui/pose-fusion/js/fusion-engine.js  # 嵌入融合，使用 cosine_similarity
ui/pose-fusion/js/pose-decoder.js   # 姿态解码，注意力统计
```

### 5.3 数据契约

#### 5.3.1 输入数据格式

```typescript
// 图像输入 (CNN)
interface ImageInput {
  rgbData: Uint8Array;  // RGB 像素数据，长度 = width * height * 3
  width: number;
  height: number;
}

// 注意力输入
interface AttentionInput {
  query: Float32Array;   // 查询向量，长度 = dim
  keys: Float32Array[];  // 键向量数组，每个长度 = dim
  values: Float32Array[]; // 值向量数组，每个长度 = dim
}
```

#### 5.3.2 输出数据格式

```typescript
// 嵌入向量
interface Embedding {
  vector: Float32Array;  // 长度 = embeddingDim (默认128)
  normalized: boolean;   // 是否已L2归一化
}

// 注意力输出
interface AttentionOutput {
  result: Float32Array;  // 长度 = dim
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存管理风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| FinalizationRegistry 兼容性 | 中 | Safari <14 不支持，但已提供空实现回退 |
| WASM 内存泄漏 | 低 | 所有类都有 `free()` 方法，但依赖开发者正确调用 |
| 堆溢出 | 低 | 固定大小堆 (128/1024 slots)，极端情况下可能耗尽 |

#### 6.1.2 性能风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| WASM 初始化失败 | 中 | 服务器必须设置 `application/wasm` MIME 类型 |
| Streaming instantiation 回退 | 低 | MIME 类型错误时回退到 slower `instantiate` |
| 6阶段注意力计算开销 | 中 | 每帧执行6次注意力计算，高分辨率时可能成为瓶颈 |

#### 6.1.3 兼容性风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| 浏览器不支持 WASM | 低 | 已有纯 JS 回退实现 |
| BigInt64Array 缺失 | 低 | 旧版浏览器可能不支持某些内存操作 |
| import.meta.url | 低 | 旧版打包工具可能不支持 |

### 6.2 边界条件

#### 6.2.1 输入边界

```javascript
// 图像尺寸限制
const MAX_INPUT_SIZE = 224;  // 典型值，实际取决于模型训练
const MIN_INPUT_SIZE = 28;

// 令牌数量限制 (cnn-embedder.js)
const MAX_TOKENS = 64;  // 注意力机制输入上限

// 嵌入维度
const EMBEDDING_DIM = 128;  // 固定值
```

#### 6.2.2 数值边界

```javascript
// Softmax 温度参数
const DEFAULT_TEMPERATURE = 1.0;
const MIN_TEMPERATURE = 0.01;  // 防止除零

// 学习率范围
const LR_BOUNDS = [1e-6, 1.0];

// 余弦相似度输出范围
const COSINE_RANGE = [-1.0, 1.0];
```

### 6.3 改进建议

#### 6.3.1 短期优化 (高优先级)

1. **添加 WASM 加载超时机制**
   ```javascript
   const loadWasmWithTimeout = (url, timeout = 5000) => {
     return Promise.race([
       loadWasm(url),
       new Promise((_, reject) => 
         setTimeout(() => reject(new Error('WASM load timeout')), timeout)
       )
     ]);
   };
   ```

2. **实现 Worker 线程卸载**
   - 当前所有计算在主线程执行，UI 可能卡顿
   - 建议将 CNN 推理和注意力计算移至 Web Worker

3. **添加内存使用监控**
   ```javascript
   // 定期报告 WASM 内存使用情况
   const memoryInfo = wasm.memory && wasm.memory.buffer 
     ? wasm.memory.buffer.byteLength 
     : 0;
   ```

#### 6.3.2 中期优化

1. **量化支持**
   - 当前使用 Float32，可考虑 INT8 量化减少 75% 内存占用
   - 需要 Rust 端支持量化推理

2. **模型分片加载**
   - 当前 WASM 文件较大 (~151KB + ~52KB)
   - 可按需加载特定注意力机制

3. **缓存策略优化**
   ```javascript
   // 使用 Cache API 缓存编译后的 WASM Module
   const cache = await caches.open('wasm-cache');
   const cached = await cache.match(wasmUrl);
   if (cached) {
     const bytes = await cached.arrayBuffer();
     return WebAssembly.instantiate(bytes, imports);
   }
   ```

#### 6.3.3 长期架构改进

1. **WASM-SIMD 优化**
   - 当前代码已检测 SIMD 支持，但未充分利用
   - 建议 Rust 端启用 `target-feature=+simd128`

2. **多线程 WASM (WASM Threads)**
   - 使用 `SharedArrayBuffer` 实现并行注意力计算
   - 需要 COOP/COEP 响应头支持

3. **WebGPU 后端**
   - 对于大规模注意力计算，WebGPU 可能比 WASM 快 10-100x
   - 可作为第3级回退: WebGPU → WASM → JS

### 6.4 测试建议

```javascript
// 建议的单元测试覆盖点
describe('WASM Module', () => {
  test('all attention mechanisms instantiate', () => {});
  test('memory cleanup on free()', () => {});
  test('graceful fallback on WASM failure', () => {});
  test('cosine_similarity accuracy', () => {});
  test('batch_normalize numerical stability', () => {});
  test('6-stage pipeline produces valid output', () => {});
});
```

---

## 7. 附录

### 7.1 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.0.5 | - | ruvector-attention-wasm 当前版本，添加 6 种注意力机制 |
| 0.1.0 | - | ruvector-cnn-wasm 初始版本 |

### 7.2 相关 ADR

- ADR-058: ruvector-wasm-browser-pose-example
- ADR-067: ruvector-v2.0.5-upgrade
- ADR-016: ruvector-integration

### 7.3 调试命令

```bash
# 检查 WASM 文件有效性
wasm-validate pkg/ruvector-attention/ruvector_attention_wasm_bg.wasm

# 查看 WASM 导出函数
wasm2wat pkg/ruvector-attention/ruvector_attention_wasm_bg.wasm | grep "(export"

# 检查文件大小
ls -lh pkg/*/ *.wasm
```

---

*文档结束*
