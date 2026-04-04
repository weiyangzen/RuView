# ruvector_cnn_wasm 研究文档

> 研究对象：`ui/pose-fusion/pkg/ruvector_cnn_wasm/`
> 研究范围：代码、脚本、配置、测试及必要实现上下文
> 生成时间：2026-04-05

---

## 1. 场景与职责

### 1.1 定位

`ruvector_cnn_wasm` 是 RuView 项目中用于**浏览器端 CNN 图像特征提取**的 WebAssembly (WASM) 模块。它是 ruvector-cnn Rust crate 的 wasm-pack 编译输出，为 pose-fusion（双模态姿态估计）演示提供高性能的图像嵌入能力。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **图像特征提取** | 将 RGB 图像转换为固定维度的嵌入向量（默认 128-dim） |
| **CNN 推理** | 在浏览器中执行卷积神经网络前向传播 |
| **相似度计算** | 提供余弦相似度计算用于嵌入向量比较 |
| **对比学习** | 支持 InfoNCE Loss 和 Triplet Loss 用于训练 |
| **SIMD 优化** | 利用 WASM SIMD 指令加速向量运算 |

### 1.3 使用场景

1. **Pose-Fusion 演示**：为视频帧和 CSI 伪图像生成嵌入向量，实现视觉+WiFi 双模态融合
2. **CSI 频谱图嵌入**：在 `scripts/csi-spectrogram.js` 中将 CSI 频谱图转换为 128-dim 向量
3. **浏览器端 ML**：无需后端即可在浏览器中完成 CNN 推理

---

## 2. 功能点目的

### 2.1 导出类与函数

| 类/函数 | 用途 |
|---------|------|
| `WasmCnnEmbedder` | 主 CNN 嵌入器，执行图像→嵌入向量的转换 |
| `EmbedderConfig` | 配置嵌入器参数（输入尺寸、输出维度、归一化） |
| `SimdOps` | SIMD 优化的向量运算（点积、L2 归一化、ReLU） |
| `LayerOps` | 神经网络层操作（BatchNorm、Global Average Pooling） |
| `WasmInfoNCELoss` | InfoNCE 对比损失（SimCLR 风格） |
| `WasmTripletLoss` | Triplet Loss 用于度量学习 |
| `init()` | 初始化 panic hook，提供更好错误信息 |

### 2.2 配置参数

```javascript
// EmbedderConfig 可配置项
{
  embedding_dim: number,  // 输出嵌入维度（默认 128）
  input_size: number,     // 输入图像尺寸（正方形，默认 224）
  normalize: boolean      // 是否 L2 归一化输出
}
```

### 2.3 与 ruvector-attention 的关系

```
┌─────────────────────────────────────────────────────────────┐
│                    Pose-Fusion 架构                          │
├─────────────────────────────────────────────────────────────┤
│  优先级1: ruvector-attention (WASM)                         │
│  - 6 种注意力机制（FlashAttention, MultiHead, Hyperbolic等）│
│  - 用于高级特征提取                                         │
├─────────────────────────────────────────────────────────────┤
│  优先级2: ruvector_cnn_wasm (本模块)                        │
│  - 基础 CNN 嵌入器                                          │
│  - 当 attention WASM 不可用时作为 fallback                  │
├─────────────────────────────────────────────────────────────┤
│  优先级3: JS Fallback                                       │
│  - 纯 JavaScript 实现的 Conv2D + BatchNorm                  │
│  - 当所有 WASM 都失败时使用                                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 文件结构

```
ui/pose-fusion/pkg/ruvector_cnn_wasm/
├── package.json              # NPM 包配置
├── ruvector_cnn_wasm.js      # wasm-bindgen 生成的 JS 绑定 (27KB)
└── ruvector_cnn_wasm_bg.wasm # WASM 二进制文件 (52KB)
```

### 3.2 WASM-JS 绑定机制

```javascript
// 核心绑定模式（来自 ruvector_cnn_wasm.js）

// 1. 内存管理
const heap = new Array(1024).fill(undefined);
let heap_next = heap.length;

// 2. 类型化数组传递
function passArrayF32ToWasm0(arg, malloc) {
    const ptr = malloc(arg.length * 4, 4) >>> 0;
    getFloat32ArrayMemory0().set(arg, ptr / 4);
    WASM_VECTOR_LEN = arg.length;
    return ptr;
}

function passArray8ToWasm0(arg, malloc) {
    const ptr = malloc(arg.length * 1, 1) >>> 0;
    getUint8ArrayMemory0().set(arg, ptr / 1);
    WASM_VECTOR_LEN = arg.length;
    return ptr;
}

// 3. 结果提取
function getArrayF32FromWasm0(ptr, len) {
    ptr = ptr >>> 0;
    return getFloat32ArrayMemory0().subarray(ptr / 4, ptr / 4 + len);
}

// 4. FinalizationRegistry 自动内存回收
const WasmCnnEmbedderFinalization = 
    new FinalizationRegistry(ptr => wasm.__wbg_wasmcnnembedder_free(ptr >>> 0, 1));
```

### 3.3 关键调用流程

#### 3.3.1 初始化流程

```javascript
// 来自 cnn-embedder.js
async tryLoadWasm(wasmPath) {
    // 第二优先级：加载 ruvector-cnn-wasm
    const mod = await import(`${wasmPath}/ruvector_cnn_wasm.js`);
    await mod.default();  // 初始化 WASM 模块
    
    const config = new mod.EmbedderConfig();
    config.input_size = this.inputSize;      // 56
    config.embedding_dim = this.embeddingDim; // 128
    config.normalize = this.normalize;        // true
    
    this.wasmEmbedder = new mod.WasmCnnEmbedder(config);
}
```

#### 3.3.2 图像嵌入流程

```javascript
// 来自 ruvector_cnn_wasm.js
extract(image_data, width, height) {
    const retptr = wasm.__wbindgen_add_to_stack_pointer(-16);
    const ptr0 = passArray8ToWasm0(image_data, wasm.__wbindgen_export2);
    const len0 = WASM_VECTOR_LEN;
    
    wasm.wasmcnnembedder_extract(
        retptr, this.__wbg_ptr, ptr0, len0, width, height
    );
    
    // 从 WASM 内存读取结果
    var r0 = getDataViewMemory0().getInt32(retptr + 4 * 0, true);
    var r1 = getDataViewMemory0().getInt32(retptr + 4 * 1, true);
    var v2 = getArrayF32FromWasm0(r0, r1).slice();
    
    wasm.__wbindgen_export(r0, r1 * 4, 4);  // 释放 WASM 内存
    return v2;  // Float32Array
}
```

#### 3.3.3 余弦相似度计算

```javascript
cosine_similarity(a, b) {
    const retptr = wasm.__wbindgen_add_to_stack_pointer(-16);
    const ptr0 = passArrayF32ToWasm0(a, wasm.__wbindgen_export2);
    const ptr1 = passArrayF32ToWasm0(b, wasm.__wbindgen_export2);
    
    wasm.wasmcnnembedder_cosine_similarity(retptr, this.__wbg_ptr, ptr0, len0, ptr1, len1);
    
    var r0 = getDataViewMemory0().getFloat32(retptr + 4 * 0, true);  // 结果
    return r0;
}
```

### 3.4 数据结构

#### 3.4.1 输入数据格式

```javascript
// RGB 图像数据（Uint8Array）
{
    image_data: Uint8Array,  // H * W * 3 字节，行优先
    width: number,           // 图像宽度（像素）
    height: number           // 图像高度（像素）
}

// 典型输入尺寸
const INPUT_SIZES = {
    pose_fusion: 56,         // pose-fusion 使用 56x56
    csi_spectrogram: 224     // csi-spectrogram.js 使用 224x224
};
```

#### 3.4.2 输出嵌入格式

```javascript
// 嵌入向量（Float32Array）
{
    embedding: Float32Array,  // 长度 = embedding_dim（默认 128）
    normalized: boolean       // 根据 config.normalize 决定
}
```

#### 3.4.3 InfoNCE Loss 输入

```javascript
// 来自 ruvector_cnn_wasm.js 注释
{
    embeddings: Float32Array,  // [2N, D] 扁平化数组
    batch_size: number,        // N（正样本对数）
    dim: number                // D（嵌入维度）
}
// 其中 (i, i+N) 构成正样本对
```

### 3.5 SIMD 优化操作

```javascript
// SimdOps 类提供的优化操作
class SimdOps {
    static dot_product(a, b)           // 向量点积
    static l2_normalize(data)          // L2 归一化
    static relu(data)                  // ReLU 激活
    static relu6(data)                 // ReLU6 激活（限制在 [0,6]）
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 角色 | 关键代码 |
|------|------|----------|
| `ruvector_cnn_wasm.js` | WASM-JS 绑定 | 导出 5 个类和 1 个初始化函数 |
| `ruvector_cnn_wasm_bg.wasm` | WASM 二进制 | 实际 CNN 推理逻辑 |
| `package.json` | NPM 配置 | type: "module", main 指向 JS 绑定 |

### 4.2 调用方文件

| 文件 | 调用方式 | 用途 |
|------|----------|------|
| `ui/pose-fusion/js/cnn-embedder.js:104-117` | 动态 import | 作为 ruvector-attention 的 fallback |
| `scripts/csi-spectrogram.js:265-305` | require() | CSI 频谱图嵌入（Node.js 环境） |

### 4.3 构建脚本

| 文件 | 作用 |
|------|------|
| `ui/pose-fusion/build.sh` | wasm-pack 构建脚本，输出到 pkg/ruvector_cnn_wasm/ |

### 4.4 关键代码片段

#### 4.4.1 cnn-embedder.js 中的 fallback 逻辑

```javascript
// ui/pose-fusion/js/cnn-embedder.js:77-118
async tryLoadWasm(wasmPath) {
    // 第一优先级：RuVector Attention WASM
    try {
        const attnBase = new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url).href;
        const mod = await import(attnBase);
        await mod.default();
        // ... 初始化 6 种注意力机制
        this.useRuVector = true;
        return true;
    } catch (e) {
        console.log('[CNN] RuVector Attention WASM not available:', e.message);
    }

    // 第二优先级：ruvector-cnn-wasm（本模块）
    try {
        const mod = await import(`${wasmPath}/ruvector_cnn_wasm.js`);
        await mod.default();
        const config = new mod.EmbedderConfig();
        config.input_size = this.inputSize;
        config.embedding_dim = this.embeddingDim;
        config.normalize = this.normalize;
        this.wasmEmbedder = new mod.WasmCnnEmbedder(config);
        return true;
    } catch (e) {
        console.log('[CNN] WASM CNN not available, using JS fallback:', e.message);
        return false;
    }
}
```

#### 4.4.2 csi-spectrogram.js 中的使用

```javascript
// scripts/csi-spectrogram.js:265-305
async function initCnn() {
    const wasmPath = path.resolve(__dirname, '..', 'vendor', 'ruvector', 'npm', 'packages', 'ruvector-cnn');
    const wasmModule = require(path.join(wasmPath, 'ruvector_cnn_wasm.js'));
    const wasmBuffer = fs.readFileSync(path.join(wasmPath, 'ruvector_cnn_wasm_bg.wasm'));
    await wasmModule.default(wasmBuffer);

    const config = new wasmModule.EmbedderConfig();
    config.input_size = CNN_INPUT_SIZE;  // 224
    config.embedding_dim = EMBED_DIM;     // 128
    config.normalize = true;

    const savedDim = EMBED_DIM;
    const inner = new wasmModule.WasmCnnEmbedder(config);

    // 包装为统一接口
    cnnEmbedder = {
        _inner: inner,
        embeddingDim: savedDim,
        extract(imageData, width, height) {
            return new Float32Array(inner.extract(imageData, width, height));
        },
        cosineSimilarity(a, b) {
            return inner.cosine_similarity(a, b);
        },
    };
}
```

---

## 5. 依赖与外部交互

### 5.1 上游依赖（构建时）

```
ruvector-cnn-wasm (Rust crate)
    └── wasm-pack build --target web
        └── pkg/ruvector_cnn_wasm/
```

### 5.2 下游依赖（运行时）

| 组件 | 依赖方式 | 说明 |
|------|----------|------|
| `cnn-embedder.js` | 动态 import | 第二优先级 fallback |
| `csi-spectrogram.js` | require() | Node.js 环境下的 CSI 处理 |
| `fusion-engine.js` | 间接 | 使用嵌入向量进行融合 |

### 5.3 浏览器 API 依赖

```javascript
// WASM 初始化依赖
WebAssembly.instantiateStreaming()  // 优先
WebAssembly.instantiate()           // fallback

// 内存管理
FinalizationRegistry                // 自动释放 WASM 对象

// 类型化数组
Float32Array, Uint8Array, DataView  // 数据交换
```

### 5.4 与 ruvector-attention 的互操作

```javascript
// fusion-engine.js 使用 ruvector-attention 的函数
setWasmModule(mod) { 
    this.wasmModule = mod; 
}

// 在 fuse() 中使用
if (this.wasmModule) {
    try { 
        this.wasmModule.normalize(fused); 
    } catch (_) { 
        this._jsNormalize(fused); 
    }
}

// 在 getCrossModalSimilarity() 中使用
if (this.wasmModule) {
    try { 
        return this.wasmModule.cosine_similarity(v, c); 
    } catch (_) { /* fallback */ }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **内存泄漏** | 中 | WASM 对象依赖 FinalizationRegistry，旧浏览器可能不支持 |
| **MIME 类型问题** | 低 | 服务器必须提供 `application/wasm` MIME 类型才能使用 streaming 编译 |
| **指针消耗 bug** | 已修复 | csi-spectrogram.js 中提到的 EmbedderConfig 指针在构造后被消耗的问题 |
| **浏览器兼容性** | 低 | 需要 WebAssembly MVP 支持，IE11 不兼容 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 输入尺寸不匹配 | WASM 内部会处理，但可能影响精度 |
| 非 RGB 输入 | 期望 RGB 格式，RGBA 需要预处理 |
| 空图像 | 返回零向量或随机向量（取决于实现） |
| 并发调用 | WASM 单线程，需要序列化调用 |
| 内存限制 | 浏览器 WASM 内存通常限制在 2-4GB |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加 TypeScript 类型定义**
   ```typescript
   // 建议添加 ruvector_cnn_wasm.d.ts
   export class WasmCnnEmbedder {
       constructor(config: EmbedderConfig);
       extract(imageData: Uint8Array, width: number, height: number): Float32Array;
       cosine_similarity(a: Float32Array, b: Float32Array): number;
       get embedding_dim(): number;
   }
   ```

2. **错误处理增强**
   ```javascript
   // 当前代码使用 try-catch 但缺乏详细错误信息
   // 建议添加错误码和描述
   ```

3. **内存使用监控**
   ```javascript
   // 添加 WASM 内存使用统计
   function getWasmMemoryStats() {
       return {
           used: wasm.memory.buffer.byteLength,
           stack: wasm.__wbindgen_add_to_stack_pointer(0)
       };
   }
   ```

#### 6.3.2 长期改进

1. **Worker 线程支持**
   - 将 CNN 推理移至 Web Worker，避免阻塞主线程
   - 使用 SharedArrayBuffer 进行零拷贝数据传输

2. **量化支持**
   - 添加 INT8 量化模型支持，减少 WASM 文件大小
   - 当前 WASM 52KB，量化后可降至 13KB

3. **批处理 API**
   ```javascript
   // 当前：逐张处理
   for (const img of images) {
       emb = embedder.extract(img);
   }
   
   // 建议：批处理
   embs = embedder.extractBatch(images);  // 更高效
   ```

4. **与 ruvector-attention 合并**
   - 当前两个 WASM 模块有功能重叠
   - 建议统一为单个模块，减少加载开销

### 6.4 测试建议

```javascript
// 建议添加的测试用例

describe('WasmCnnEmbedder', () => {
    test('should extract consistent embeddings for same input', async () => {
        const embedder = await createEmbedder();
        const img = generateTestImage(56, 56);
        const emb1 = embedder.extract(img, 56, 56);
        const emb2 = embedder.extract(img, 56, 56);
        expect(cosineSimilarity(emb1, emb2)).toBeCloseTo(1.0);
    });
    
    test('should handle different input sizes', async () => {
        const embedder = await createEmbedder({ inputSize: 224 });
        const img = generateTestImage(224, 224);
        const emb = embedder.extract(img, 224, 224);
        expect(emb.length).toBe(128);
    });
    
    test('should normalize output when configured', async () => {
        const embedder = await createEmbedder({ normalize: true });
        const img = generateTestImage(56, 56);
        const emb = embedder.extract(img, 56, 56);
        const norm = Math.sqrt(emb.reduce((a, b) => a + b*b, 0));
        expect(norm).toBeCloseTo(1.0);
    });
});
```

---

## 7. 附录

### 7.1 WASM 导出函数清单

```
# 从 ruvector_cnn_wasm_bg.wasm 分析

## 内存管理
__wbindgen_export_0  - malloc
__wbindgen_export_1  - realloc
__wbindgen_export_2  - free
__wbindgen_add_to_stack_pointer

## WasmCnnEmbedder
wasmcnnembedder_new
wasmcnnembedder_extract
wasmcnnembedder_cosine_similarity
wasmcnnembedder_embedding_dim
__wbg_wasmcnnembedder_free

## EmbedderConfig
embedderconfig_new
__wbg_get_embedderconfig_embedding_dim
__wbg_set_embedderconfig_embedding_dim
__wbg_get_embedderconfig_input_size
__wbg_set_embedderconfig_input_size
__wbg_get_embedderconfig_normalize
__wbg_set_embedderconfig_normalize
__wbg_embedderconfig_free

## SimdOps
simdops_dot_product
simdops_l2_normalize
simdops_relu
simdops_relu6
__wbg_simdops_free

## LayerOps
layerops_batch_norm
layerops_global_avg_pool
__wbg_layerops_free

## WasmInfoNCELoss
wasminfonceloss_new
wasminfonceloss_forward
wasminfonceloss_temperature
__wbg_wasminfonceloss_free

## WasmTripletLoss
wasmtripletloss_new
wasmtripletloss_forward
wasmtripletloss_forward_single
wasmtripletloss_margin
__wbg_wasmtripletloss_free

## 初始化
init
__wbindgen_start
```

### 7.2 相关 ADR

- ADR-058: ruvector-wasm-browser-pose-example
- ADR-076: csi-spectrogram-embeddings

### 7.3 版本信息

```json
{
  "name": "ruvector-cnn-wasm",
  "version": "0.1.0",
  "license": "MIT OR Apache-2.0",
  "repository": "https://github.com/ruvnet/ruvector"
}
```

---

*文档结束*
