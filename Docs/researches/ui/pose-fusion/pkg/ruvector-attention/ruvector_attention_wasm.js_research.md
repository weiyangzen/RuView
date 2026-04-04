# ruvector_attention_wasm.js 研究文档

## 文件信息
- **路径**: `ui/pose-fusion/pkg/ruvector-attention/ruvector_attention_wasm.js`
- **大小**: 48,620 bytes (1,417 行)
- **类型**: CommonJS 模块 (Node.js 入口)
- **生成方式**: wasm-pack --target nodejs

---

## 场景与职责

### 核心定位
`ruvector_attention_wasm.js` 是 wasm-pack 为 **Node.js 环境** 生成的官方绑定文件，与 `ruvector_attention_browser.js` 形成互补：
- **本文件**: Node.js 环境（服务端渲染、CLI 工具、测试）
- **browser.js**: 浏览器环境（通过 fetch 加载 WASM）

### 架构对比
```
Node.js 路径:
  ruvector_attention_wasm.js ──► fs.readFileSync() ──► WASM 二进制
                                    │
                                    ▼
                            WebAssembly.Module
                                    │
                                    ▼
                            WebAssembly.Instance

浏览器路径:
  ruvector_attention_browser.js ──► fetch() ──► WASM 二进制
                                         │
                                         ▼
                            WebAssembly.instantiateStreaming()
```

### 使用场景
1. **服务端推理**: Node.js 服务器运行注意力计算
2. **单元测试**: Jest/Mocha 测试框架中加载 WASM
3. **构建工具**: Webpack/Vite 插件中的预处理
4. **CLI 工具**: 命令行工具集成 ruvector 功能

---

## 功能点目的

### 1. Node.js 专用 WASM 加载
```javascript
const wasmPath = `${__dirname}/ruvector_attention_wasm_bg.wasm`;
const wasmBytes = require('fs').readFileSync(wasmPath);
const wasmModule = new WebAssembly.Module(wasmBytes);
let wasm = new WebAssembly.Instance(wasmModule, __wbg_get_imports()).exports;
wasm.__wbindgen_start();
```
- **同步加载**: `readFileSync` 阻塞读取，确保实例化完成
- **__dirname**: 解析相对于 JS 文件的 WASM 路径
- **Module 缓存**: `WebAssembly.Module` 可复用，但当前每次都新建

### 2. 完整的类实现

#### 优化器类群
```javascript
class WasmAdam {
    __destroy_into_raw() {
        const ptr = this.__wbg_ptr;
        this.__wbg_ptr = 0;
        WasmAdamFinalization.unregister(this);
        return ptr;
    }
    free() {
        const ptr = this.__destroy_into_raw();
        wasm.__wbg_wasmadam_free(ptr, 0);
    }
    // ...
}
```
- **双阶段析构**: `__destroy_into_raw()` 分离指针提取和注销
- **FinalizationRegistry**: 自动垃圾回收兜底

#### 学习率动态调整
```javascript
get learning_rate() {
    const ret = wasm.wasmadam_learning_rate(this.__wbg_ptr);
    return ret;
}
set learning_rate(lr) {
    wasm.wasmadam_set_learning_rate(this.__wbg_ptr, lr);
}
```
- **Getter/Setter**: 模拟属性访问语法
- **WASM 桥接**: 每个访问都是一次 FFI 调用

### 3. 栈帧管理优化
```javascript
constructor(dim, num_heads) {
    try {
        const retptr = wasm.__wbindgen_add_to_stack_pointer(-16);
        wasm.wasmmultiheadattention_new(retptr, dim, num_heads);
        // 提取结果...
    } finally {
        wasm.__wbindgen_add_to_stack_pointer(16);
    }
}
```
- **try/finally 保证**: 即使构造失败也释放栈空间
- **16 字节分配**: 足够存放 4 个 32 位返回值

### 4. 错误处理机制
```javascript
var r0 = getDataViewMemory0().getInt32(retptr + 4 * 0, true);
var r1 = getDataViewMemory0().getInt32(retptr + 4 * 1, true);
var r2 = getDataViewMemory0().getInt32(retptr + 4 * 2, true);
var r3 = getDataViewMemory0().getInt32(retptr + 4 * 3, true);
if (r3) {
    throw takeObject(r2);
}
```
- **返回值布局**:
  - `r0/r1`: 正常返回值（指针/长度）
  - `r2`: 错误对象指针（如果出错）
  - `r3`: 错误标志（非零表示错误）

### 5. 内存管理细节

#### 堆实现
```javascript
let heap = new Array(1024).fill(undefined);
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
- **初始大小**: 1024 槽位（比 browser 版本的 128 更大）
- **空闲列表**: `heap_next` 指向第一个空闲槽位
- **增长策略**: 自动扩容，无上限（潜在内存泄漏风险）

#### 对象释放阈值
```javascript
function dropObject(idx) {
    if (idx < 1028) return;  // 保留前 1028 个槽位
    heap[idx] = heap_next;
    heap_next = idx;
}
```
- **保留槽位**: 1024 + 4 = 1028（undefined, null, true, false）
- **browser 版本**: 132（128 + 4）

### 6. 字符串处理优化
```javascript
function passStringToWasm0(arg, malloc, realloc) {
    if (realloc === undefined) {
        // 快速路径：无重新分配
        const buf = cachedTextEncoder.encode(arg);
        const ptr = malloc(buf.length, 1) >>> 0;
        getUint8ArrayMemory0().subarray(ptr, ptr + buf.length).set(buf);
        WASM_VECTOR_LEN = buf.length;
        return ptr;
    }
    // 慢速路径：需要重新分配...
}
```
- **双路径优化**: 小字符串直接分配，大字符串支持增长
- **ASCII 快速路径**: 单字节字符优化复制

---

## 具体技术实现

### 完整类层次结构

```
WasmAdam
├── free() / [Symbol.dispose]()
├── reset()
├── step(params, gradients)
└── learning_rate (getter/setter)

WasmAdamW (extends pattern)
├── weight_decay (readonly)
└── ...

WasmSGD
├── momentum support
└── ...

WasmMultiHeadAttention
├── dim/num_heads (readonly)
├── compute(query, keys, values)
└── ...

WasmFlashAttention
├── block_size configuration
└── ...

WasmHyperbolicAttention
├── curvature (readonly)
└── ...

WasmMoEAttention
├── num_experts/top_k configuration
└── ...

WasmLinearAttention
├── num_features configuration
└── ...

WasmLocalGlobalAttention
├── local_window/global_tokens
└── ...

WasmInfoNCELoss
├── temperature-based contrastive loss
└── ...

WasmLRScheduler
├── warmup + cosine decay
├── get_lr() / step() / reset()
└── ...
```

### 工具函数实现对比

| 函数 | 实现特点 | 复杂度 |
|------|----------|--------|
| `cosine_similarity` | 双数组输入，单浮点输出 | O(n) |
| `normalize` | in-place 修改，无返回值 | O(n) |
| `l2_norm` | 单数组输入，单浮点输出 | O(n) |
| `softmax` | in-place 修改，数值稳定 | O(n) |
| `batch_normalize` | 批处理，epsilon 可选 | O(batch × dim) |
| `pairwise_distances` | 矩阵输出 | O(n²) |
| `scaled_dot_attention` | 完整注意力计算 | O(n² × d) |
| `attention_weights` | in-place softmax | O(n) |
| `random_orthogonal_matrix` | QR 分解初始化 | O(n³) |

### 内存视图缓存策略
```javascript
let cachedDataViewMemory0 = null;
function getDataViewMemory0() {
    if (cachedDataViewMemory0 === null || 
        cachedDataViewMemory0.buffer.detached === true ||
        (cachedDataViewMemory0.buffer.detached === undefined && 
         cachedDataViewMemory0.buffer !== wasm.memory.buffer)) {
        cachedDataViewMemory0 = new DataView(wasm.memory.buffer);
    }
    return cachedDataViewMemory0;
}
```
- **detached 检查**: 处理 ArrayBuffer 转移后的失效
- **undefined 回退**: 兼容旧环境

---

## 关键代码路径与文件引用

### 文件加载时序
```
require('ruvector_attention_wasm.js')
    │
    ├──► 模块级代码执行
    │       │
    │       ├──► heap 初始化 (new Array(1024))
    │       │
    │       ├──► TextEncoder/TextDecoder 初始化
    │       │
    │       ├──► __wbg_get_imports() 定义
    │       │
    │       └──► wasm 实例化
    │               │
    │               ├──► fs.readFileSync(WASM_PATH)
    │               ├──► WebAssembly.Module(bytes)
    │               ├──► WebAssembly.Instance(module, imports)
    │               └──► wasm.__wbindgen_start()
    │
    └──► 导出对象准备完成
```

### 调用方引用
**注意**: 在 RuView 项目中，此文件**未被直接使用**，而是使用 `ruvector_attention_browser.js`。

潜在使用场景：
```javascript
// Node.js 测试文件
const rv = require('./ruvector_attention_wasm.js');

const attn = new rv.WasmMultiHeadAttention(128, 8);
const query = new Float32Array(128).fill(0.1);
const keys = [new Float32Array(128).fill(0.2)];
const values = [new Float32Array(128).fill(0.3)];

const result = attn.compute(query, keys, values);
console.log(result);  // Float32Array(128)

attn.free();
```

---

## 依赖与外部交互

### Node.js 内置模块
```javascript
const wasmPath = `${__dirname}/ruvector_attention_wasm_bg.wasm`;
const wasmBytes = require('fs').readFileSync(wasmPath);
```
- **fs**: 同步文件读取
- **__dirname**: 模块路径解析
- **require**: CommonJS 模块系统

### 全局对象依赖
| 对象 | 用途 | Node.js 版本 |
|------|------|--------------|
| `WebAssembly` | WASM 运行时 | 8.0+ |
| `FinalizationRegistry` | 自动 GC | 14.6+ |
| `TextEncoder` | 字符串编码 | 11.0+ (global) |
| `TextDecoder` | 字符串解码 | 11.0+ (global) |

### WASM 导入表
```javascript
__wbg_get_imports() {
    return {
        "./ruvector_attention_wasm_bg.js": {
            __wbg_Error_...: (arg0, arg1) => { ... },
            __wbg_log_...: (arg0) => console.log(...),
            __wbg_random_...: () => Math.random(),
            // ... 共 40+ 个导入函数
        }
    };
}
```

---

## 风险、边界与改进建议

### 高风险点

#### 1. 同步加载阻塞
```javascript
const wasmBytes = require('fs').readFileSync(wasmPath);
```
- **风险**: 大 WASM 文件（数 MB）会阻塞事件循环
- **影响**: 启动时间延迟，无法并行加载其他模块
- **缓解**: 使用 `readFile` + 异步实例化（需要重构为 async API）

#### 2. 单例 WASM 实例
```javascript
let wasm = new WebAssembly.Instance(wasmModule, __wbg_get_imports()).exports;
```
- **风险**: 模块级单例，多线程/Worker 共享冲突
- **现状**: 无实例隔离，全局状态竞争

#### 3. 路径硬编码
```javascript
const wasmPath = `${__dirname}/ruvector_attention_wasm_bg.wasm`;
```
- **风险**: 打包工具（Webpack, esbuild）可能改变文件位置
- **失败场景**: WASM 文件未复制到输出目录

### 边界条件

#### 1. 内存增长处理
```javascript
if (cachedDataViewMemory0.buffer.detached === true ||
    cachedDataViewMemory0.buffer !== wasm.memory.buffer)
```
- **触发**: WASM 内存超过 64KB 页边界
- **处理**: 重新创建所有缓存视图

#### 2. 堆溢出
```javascript
if (heap_next === heap.length) heap.push(heap.length + 1);
```
- **无限增长**: 无最大堆大小限制
- **泄漏场景**: 循环创建对象而不释放

### 改进建议

#### 1. 异步 API 支持
```javascript
// 当前
const rv = require('ruvector_attention_wasm');

// 建议
const rv = await import('ruvector_attention_wasm');
await rv.init();  // 异步初始化
```

#### 2. 多实例支持
```javascript
export async function createInstance() {
    const wasmBytes = await fs.promises.readFile(wasmPath);
    const wasmModule = new WebAssembly.Module(wasmBytes);
    const wasm = new WebAssembly.Instance(wasmModule, imports);
    return new RuVectorContext(wasm);  // 实例隔离
}
```

#### 3. 路径可配置
```javascript
const wasmPath = process.env.RUVECTOR_WASM_PATH || 
                 `${__dirname}/ruvector_attention_wasm_bg.wasm`;
```

#### 4. 加载进度回调
```javascript
const wasmBytes = await fs.promises.readFile(wasmPath);
// 大文件分块读取，支持进度报告
```

#### 5. 内存监控 API
```javascript
export function getMemoryStats() {
    return {
        wasmMemoryBytes: wasm.memory.buffer.byteLength,
        jsHeapSize: heap.length,
        jsHeapUsed: heap.filter(x => x !== undefined).length
    };
}
```

### 测试建议
```javascript
// 压力测试
for (let i = 0; i < 10000; i++) {
    const attn = new WasmMultiHeadAttention(128, 8);
    // 不调用 free()，测试 FinalizationRegistry
}
gc();  // 强制垃圾回收
// 检查内存是否稳定
```
