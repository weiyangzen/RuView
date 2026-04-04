# ruvector_cnn_wasm.js 研究文档

## 文件信息
- **路径**: `ui/pose-fusion/pkg/ruvector_cnn_wasm/ruvector_cnn_wasm.js`
- **大小**: 27,729 bytes (~27KB)
- **类型**: WebAssembly JavaScript 绑定（wasm-bindgen 生成）
- **生成方式**: wasm-pack 从 Rust 源码自动编译生成

---

## 场景与职责

### 定位
`ruvector_cnn_wasm.js` 是 RuVector CNN WASM 模块的 JavaScript 胶水代码，由 wasm-bindgen 工具从 Rust 源码自动生成。它作为浏览器 JavaScript 与 Rust 编译的 WebAssembly 模块之间的桥梁，提供类型安全的 API 封装。

### 核心职责
1. **WASM 模块加载**: 提供 `initSync` 和默认导出 `__wbg_init` 函数，处理 WASM 二进制文件的获取和实例化
2. **内存管理**: 实现堆分配器、FinalizationRegistry 集成，管理 JS 与 WASM 之间的对象生命周期
3. **类型转换**: 处理 `Float32Array`、`Uint8Array`、字符串等类型在 JS 与 WASM 内存之间的转换
4. **API 封装**: 将 Rust 结构体和方法暴露为 JavaScript 类（`WasmCnnEmbedder`、`EmbedderConfig` 等）
5. **错误处理**: 捕获 WASM panic 并转换为 JavaScript 异常

---

## 功能点目的

### 核心类架构

#### 1. EmbedderConfig - CNN 配置类
```javascript
export class EmbedderConfig {
    get embedding_dim()  // 输出嵌入维度
    get input_size()     // 输入图像尺寸（正方形）
    get normalize()      // 是否 L2 归一化
    set embedding_dim(arg0)
    set input_size(arg0)
    set normalize(arg0)
}
```
- **用途**: 配置 CNN 嵌入器的超参数
- **默认值**: 由 Rust 侧在 `embedderconfig_new()` 中设置
- **调用路径**: 
  ```
  cnn-embedder.js:107 → new mod.EmbedderConfig()
                  → wasm.embedderconfig_new()
  ```

#### 2. WasmCnnEmbedder - CNN 嵌入器主类
```javascript
export class WasmCnnEmbedder {
    constructor(config)           // 创建实例
    extract(image_data, w, h)     // 从 RGB 图像提取特征向量
    cosine_similarity(a, b)       // 计算两个嵌入的余弦相似度
    get embedding_dim             // 获取输出维度
}
```
- **用途**: 图像特征提取的核心接口
- **输入**: `Uint8Array` RGB 数据（行优先，范围 0-255）
- **输出**: `Float32Array` 嵌入向量
- **内部流程**:
  ```
  extract() → passArray8ToWasm0() → wasm.wasmcnnembedder_extract()
          → getArrayF32FromWasm0() → 返回 Float32Array
  ```

#### 3. LayerOps - 神经网络层操作
```javascript
export class LayerOps {
    static batch_norm(input, gamma, beta, mean, _var, epsilon)  // 批归一化
    static global_avg_pool(input, height, width, channels)      // 全局平均池化
}
```
- **用途**: 提供底层神经网络层操作，用于自定义网络构建
- **特点**: 静态方法，无需实例化
- **数据流**: 输入 `Float32Array` → WASM 计算 → 输出新的 `Float32Array`

#### 4. SimdOps - SIMD 优化操作
```javascript
export class SimdOps {
    static dot_product(a, b)      // 向量点积
    static l2_normalize(data)     // L2 归一化
    static relu(data)             // ReLU 激活
    static relu6(data)            // ReLU6 激活（限制最大值为6）
}
```
- **用途**: 利用 WebAssembly SIMD128 指令加速向量运算
- **性能**: 相比标量实现，SIMD 版本可达到 2-4 倍加速
- **回退**: 浏览器不支持 SIMD 时，Rust 编译器自动生成标量回退代码

#### 5. WasmInfoNCELoss - 对比学习损失
```javascript
export class WasmInfoNCELoss {
    constructor(temperature)      // 温度参数 τ
    forward(embeddings, batch_size, dim)  // 计算 InfoNCE 损失
    get temperature
}
```
- **用途**: SimCLR 风格的对比学习损失函数
- **算法**: 对于 batch 中的 2N 个嵌入（N 对正样本），计算对比损失
- **应用场景**: 跨模态（视频-CSI）嵌入对齐训练

#### 6. WasmTripletLoss - 三元组损失
```javascript
export class WasmTripletLoss {
    constructor(margin)           // 边界参数 margin
    forward(anchors, positives, negatives, dim)  // batch 计算
    forward_single(anchor, positive, negative)   // 单样本计算
    get margin
}
```
- **用途**: 度量学习中的三元组损失
- **功能**: 拉近正样本，推远负样本
- **应用**: 姿态相似度学习、跨模态匹配

### 工具函数

#### 内存管理工具
```javascript
// 堆对象管理
function addHeapObject(obj)     // 将 JS 对象添加到堆，返回索引
function getObject(idx)         // 从堆获取对象
function takeObject(idx)        // 获取并从堆移除对象
dropObject(idx)                 // 释放堆槽位

// 数组传递
function passArray8ToWasm0(arg, malloc)   // Uint8Array → WASM
function passArrayF32ToWasm0(arg, malloc) // Float32Array → WASM
function getArrayF32FromWasm0(ptr, len)   // WASM → Float32Array

// 字符串编解码
function passStringToWasm0(arg, malloc, realloc)  // JS 字符串 → WASM
function getStringFromWasm0(ptr, len)             // WASM → JS 字符串
```

#### WASM 初始化
```javascript
export function init()          // 初始化 panic hook，改善错误信息
export function initSync(module)  // 同步初始化（用于非异步上下文）
export default __wbg_init       // 异步初始化（默认导出）
```

---

## 具体技术实现

### 内存布局与缓存策略

#### 缓存视图机制
```javascript
let cachedDataViewMemory0 = null;
let cachedFloat32ArrayMemory0 = null;
let cachedUint8ArrayMemory0 = null;

function getDataViewMemory0() {
    if (cachedDataViewMemory0 === null || 
        cachedDataViewMemory0.buffer.detached === true ||
        cachedDataViewMemory0.buffer !== wasm.memory.buffer) {
        cachedDataViewMemory0 = new DataView(wasm.memory.buffer);
    }
    return cachedDataViewMemory0;
}
```
- **目的**: 避免重复创建 TypedArray 视图
- **检测**: 检查 `buffer.detached` 和 `wasm.memory.buffer` 变化
- **性能**: 显著减少 GC 压力和视图创建开销

#### 堆管理器
```javascript
let heap = new Array(1024).fill(undefined);
heap.push(undefined, null, true, false);
let heap_next = heap.length;
```
- **设计**: 简单的自由列表分配器
- **槽位 0-1023**: 保留给特殊值（undefined, null, true, false）
- **槽位 ≥1024**: 动态分配的对象引用
- **回收**: `dropObject` 将槽位加入自由列表

### FinalizationRegistry 集成

```javascript
const WasmCnnEmbedderFinalization = (typeof FinalizationRegistry === 'undefined')
    ? { register: () => {}, unregister: () => {} }
    : new FinalizationRegistry(ptr => wasm.__wbg_wasmcnnembedder_free(ptr >>> 0, 1));
```

- **作用**: 当 JS 对象被垃圾回收时，自动调用 WASM 的析构函数
- **回退**: 在不支持 FinalizationRegistry 的环境中使用空实现
- **风险**: 回退模式下存在 WASM 内存泄漏风险

### 字符串编码优化

```javascript
const MAX_SAFARI_DECODE_BYTES = 2146435072;
let numBytesDecoded = 0;

function decodeText(ptr, len) {
    numBytesDecoded += len;
    if (numBytesDecoded >= MAX_SAFARI_DECODE_BYTES) {
        cachedTextDecoder = new TextDecoder('utf-8', { ignoreBOM: true, fatal: true });
        cachedTextDecoder.decode();
        numBytesDecoded = len;
    }
    return cachedTextDecoder.decode(getUint8ArrayMemory0().subarray(ptr, ptr + len));
}
```

- **问题**: Safari 的 TextDecoder 在解码大量数据后会出现性能下降
- **解决**: 累计解码超过 2GB 后重新创建 TextDecoder 实例
- **兼容性**: 仅在 Safari 中需要，其他浏览器无此限制

### WASM 加载流程

```javascript
async function __wbg_init(module_or_path) {
    if (wasm !== undefined) return wasm;  // 已初始化，直接返回

    // 默认路径：相对于当前模块的 WASM 文件
    if (module_or_path === undefined) {
        module_or_path = new URL('ruvector_cnn_wasm_bg.wasm', import.meta.url);
    }
    
    const imports = __wbg_get_imports();
    
    // 支持多种输入类型：URL、Request、Response、ArrayBuffer
    if (typeof module_or_path === 'string' || 
        module_or_path instanceof Request || 
        module_or_path instanceof URL) {
        module_or_path = fetch(module_or_path);
    }
    
    const { instance, module } = await __wbg_load(await module_or_path, imports);
    return __wbg_finalize_init(instance, module);
}
```

#### 加载优化
```javascript
async function __wbg_load(module, imports) {
    // 优先使用 streaming 编译
    if (typeof WebAssembly.instantiateStreaming === 'function') {
        try {
            return await WebAssembly.instantiateStreaming(module, imports);
        } catch (e) {
            // MIME 类型错误时回退到非流式加载
            if (module.headers.get('Content-Type') !== 'application/wasm') {
                console.warn("instantiateStreaming failed, falling back...");
            }
        }
    }
    // 非流式回退
    const bytes = await module.arrayBuffer();
    return await WebAssembly.instantiate(bytes, imports);
}
```

---

## 关键代码路径与文件引用

### 调用方（使用此文件的代码）

| 文件 | 调用方式 | 使用场景 |
|------|----------|----------|
| `ui/pose-fusion/js/cnn-embedder.js:105` | `import(`${wasmPath}/ruvector_cnn_wasm.js`)` | 备用加载路径（当 ruvector-attention 不可用时） |
| `ui/pose-fusion/js/cnn-embedder.js:106` | `await mod.default()` | WASM 异步初始化 |
| `ui/pose-fusion/js/cnn-embedder.js:111` | `new mod.WasmCnnEmbedder(config)` | 创建 CNN 嵌入器实例 |
| `ui/pose-fusion/js/cnn-embedder.js:130` | `wasmEmbedder.extract()` | 图像特征提取 |

### 被调用方（此文件调用的 WASM 导出）

| WASM 导出函数 | 调用位置 | 用途 |
|---------------|----------|------|
| `wasmcnnembedder_new` | line 320 | 创建嵌入器实例 |
| `wasmcnnembedder_extract` | line 293 | 提取图像特征 |
| `wasmcnnembedder_cosine_similarity` | line 261 | 计算余弦相似度 |
| `wasmcnnembedder_embedding_dim` | line 278 | 获取嵌入维度 |
| `embedderconfig_new` | line 16 | 创建配置对象 |
| `__wbg_get_embedderconfig_*` | lines 26, 34, 42 | 获取配置属性 |
| `__wbg_set_embedderconfig_*` | lines 50, 57, 64 | 设置配置属性 |
| `layerops_batch_norm` | line 106 | 批归一化运算 |
| `layerops_global_avg_pool` | line 130 | 全局平均池化 |
| `simdops_dot_product` | line 168 | SIMD 点积 |
| `simdops_l2_normalize` | line 181 | SIMD L2 归一化 |
| `simdops_relu` / `simdops_relu6` | lines 201, 221 | SIMD 激活函数 |
| `wasminfonceloss_new` / `forward` | lines 381, 364 | InfoNCE 损失 |
| `wasmtripletloss_new` / `forward` | lines 481, 428 | 三元组损失 |

### 同目录依赖

| 文件 | 关系 | 说明 |
|------|------|------|
| `ruvector_cnn_wasm_bg.wasm` | 运行时加载 | WASM 二进制模块，由 `__wbg_init` 动态获取 |
| `package.json` | 元数据 | 定义此文件为包入口 (`"main": "ruvector_cnn_wasm.js"`) |

---

## 依赖与外部交互

### 浏览器 API 依赖

| API | 使用位置 | 用途 |
|-----|----------|------|
| `WebAssembly.instantiate` / `instantiateStreaming` | `__wbg_load` | WASM 模块实例化 |
| `WebAssembly.Module` / `WebAssembly.Instance` | `initSync` | 同步初始化 |
| `FinalizationRegistry` | 全局 | 自动内存回收 |
| `TextEncoder` / `TextDecoder` | 全局 | 字符串编解码 |
| `fetch` | `__wbg_init` | 获取 WASM 文件 |
| `URL` | `__wbg_init` | 解析相对路径 |
| `DataView` / `Float32Array` / `Uint8Array` | 多处 | 内存访问 |
| `Symbol.dispose` | 类原型 | 支持显式资源管理提案 |

### 无外部 NPM 依赖

此文件是零依赖的纯浏览器代码，所有功能通过原生 Web API 实现。

---

## 风险、边界与改进建议

### 当前风险

#### 1. 内存泄漏风险（旧浏览器）
```javascript
const WasmCnnEmbedderFinalization = (typeof FinalizationRegistry === 'undefined')
    ? { register: () => {}, unregister: () => {} }
    : new FinalizationRegistry(...);
```
- **问题**: 在不支持 FinalizationRegistry 的浏览器（Safari <14, Chrome <84）中，WASM 对象不会被自动释放
- **影响**: 长时间运行可能导致 WASM 内存耗尽
- **缓解**: 提供显式 `free()` 方法，但依赖用户调用

#### 2. WASM 文件路径硬编码
```javascript
module_or_path = new URL('ruvector_cnn_wasm_bg.wasm', import.meta.url);
```
- **问题**: 路径基于当前模块 URL，在某些打包工具中可能解析错误
- **场景**: Webpack/Vite 等工具可能改变资源位置
- **建议**: 允许调用者显式传入 WASM URL

#### 3. 缺乏错误恢复机制
```javascript
wasm.wasmcnnembedder_extract(retptr, this.__wbg_ptr, ...);
var r3 = getDataViewMemory0().getInt32(retptr + 4 * 3, true);
if (r3) {
    throw takeObject(r2);  // 直接抛出，无恢复
}
```
- **问题**: WASM panic 会导致整个模块失效，无法局部恢复
- **建议**: 添加 `init()` 重置功能，允许重新初始化

#### 4. 单例限制
```javascript
if (wasm !== undefined) return wasm;
```
- **问题**: 全局 `wasm` 变量确保单例，但阻止了多实例场景
- **场景**: 需要同时运行多个独立 CNN 实例时受限

### 边界条件

#### 浏览器兼容性矩阵

| 特性 | Chrome | Firefox | Safari | Edge | 降级行为 |
|------|--------|---------|--------|------|----------|
| WebAssembly | 57+ | 52+ | 11+ | 16+ | 无法运行 |
| WASM SIMD128 | 91+ | 89+ | 16.4+ | 91+ | 标量回退 |
| FinalizationRegistry | 84+ | 79+ | 14.1+ | 84+ | 内存泄漏风险 |
| ES Modules | 61+ | 60+ | 10.1+ | 16+ | 需要构建 |
| import.meta.url | 80+ | 75+ | 14.1+ | 80+ | 路径解析失败 |

#### 输入数据约束

| 参数 | 约束 | 越界行为 |
|------|------|----------|
| `image_data` (extract) | Uint8Array, length = width × height × 3 | WASM panic → JS 异常 |
| `width`, `height` | 正整数，建议 ≤224 | 内存不足或计算错误 |
| `embedding_dim` | 配置时设定，运行时只读 | 不可变 |
| `temperature` (InfoNCE) | 正浮点数 | 数值不稳定 |
| `margin` (TripletLoss) | 正浮点数 | 训练不收敛 |

### 改进建议

#### 1. 添加 TypeScript 类型定义
当前构建使用 `--no-typescript`，建议：
```bash
# 修改 build.sh，保留类型定义
wasm-pack build ...  # 移除 --no-typescript
```

#### 2. 实现 Worker 支持
当前在主线程运行 CNN 推理，建议添加 Worker 封装：
```javascript
// 新增 ruvector_cnn_worker.js
self.importScripts('ruvector_cnn_wasm.js');
// 在 Worker 中运行推理，避免阻塞主线程
```

#### 3. 添加内存使用监控
```javascript
export function memoryUsage() {
    return {
        wasmMemory: wasm.memory.buffer.byteLength,
        heapUsed: heap.length - heap_next,
        heapTotal: heap.length
    };
}
```

#### 4. 支持批量推理
当前 `extract()` 每次处理单张图像，建议添加批量接口：
```rust
// Rust 侧添加
pub fn extract_batch(&self, images: &[u8], widths: &[u32], heights: &[u32]) -> Vec<f32>
```

#### 5. 优化 SIMD 检测
```javascript
// 添加 SIMD 支持检测
export function hasSimdSupport() {
    return WebAssembly.validate(new Uint8Array([
        0x00, 0x61, 0x73, 0x6d, 0x01, 0x00, 0x00, 0x00,
        0x01, 0x05, 0x01, 0x60, 0x00, 0x00, 0x03, 0x02,
        0x01, 0x00, 0x07, 0x08, 0x01, 0x04, 0x74, 0x65,
        0x73, 0x74, 0x00, 0x00, 0x0a, 0x0a, 0x01, 0x08,
        0x00, 0xfd, 0x0f, 0x00, 0x00, 0x00, 0x00, 0x0b
    ]));
}
```

#### 6. 改进错误信息
当前错误仅抛出异常对象，建议添加错误码：
```javascript
const ErrorCodes = {
    WASM_INIT_FAILED: 'E001',
    INVALID_IMAGE_SIZE: 'E002',
    MEMORY_EXHAUSTED: 'E003',
    // ...
};
```

---

## 与 ruvector-attention 的关系

根据 `cnn-embedder.js` 的代码，存在两个 WASM 加载路径：

### 主路径：ruvector-attention（优先）
```javascript
const attnBase = new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url).href;
const mod = await import(attnBase);
```
- 提供 6 种注意力机制（Multi-Head、Flash、Hyperbolic、MoE、Linear、Local-Global）
- 更现代的架构，性能更优

### 备用路径：ruvector-cnn-wasm（本文件）
```javascript
const mod = await import(`${wasmPath}/ruvector_cnn_wasm.js`);
```
- 当 attention 模块不可用时回退
- 提供基础 CNN 功能

**注意**: 当前 `cnn-embedder.js` 中主路径成功后即返回，备用路径实际上很少被执行。本文件主要作为遗留兼容和降级方案存在。

---

## 性能特征

| 操作 | 预估耗时 (224×224) | 优化策略 |
|------|-------------------|----------|
| `extract()` | 10-20ms | SIMD128、MobileNet-V3 轻量架构 |
| `cosine_similarity()` | <0.1ms | SIMD 点积 |
| `SimdOps.relu()` | <1ms | 向量化激活 |
| `LayerOps.batch_norm()` | 2-5ms | 融合乘加运算 |

*注：实际性能取决于浏览器 WASM 引擎优化程度和硬件 SIMD 支持*
