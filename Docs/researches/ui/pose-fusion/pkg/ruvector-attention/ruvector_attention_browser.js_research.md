# ruvector_attention_browser.js 研究文档

## 文件信息
- **路径**: `ui/pose-fusion/pkg/ruvector-attention/ruvector_attention_browser.js`
- **大小**: 27,442 bytes (642 行)
- **类型**: ESM 浏览器包装器
- **版本**: 2.0.5 (与 package.json 一致)

---

## 场景与职责

### 核心定位
`ruvector_attention_browser.js` 是 `ruvector-attention-wasm` 包的**浏览器 ESM 适配层**，解决上游 wasm-pack 生成的 Node.js 专用代码（使用 `fs.readFileSync`）无法在浏览器直接运行的问题。

### 架构角色
```
┌─────────────────────────────────────────────────────────────┐
│                    Browser Environment                      │
├─────────────────────────────────────────────────────────────┤
│  Your App (cnn-embedder.js)                                 │
│       │                                                     │
│       ▼                                                     │
│  ruvector_attention_browser.js  ◄── 本文件 (ESM Wrapper)    │
│       │                                                     │
│       ▼                                                     │
│  fetch() / WebAssembly.instantiateStreaming()               │
│       │                                                     │
│       ▼                                                     │
│  ruvector_attention_wasm_bg.wasm  (WASM Binary)             │
└─────────────────────────────────────────────────────────────┘
```

### 解决的问题
1. **Node.js 依赖**: 上游 `ruvector_attention_wasm.js` 使用 `require('fs')` 读取 WASM 文件
2. **路径解析**: Node.js 的 `__dirname` 在浏览器中不存在
3. **加载方式**: 浏览器需要通过 `fetch()` 而非文件系统读取 WASM

---

## 功能点目的

### 1. WASM 堆管理 (Heap Management)
```javascript
const heap = new Array(128).fill(undefined);
heap.push(undefined, null, true, false);
let heap_next = heap.length;
```
- **目的**: 管理 JS 对象与 WASM 之间的引用映射
- **机制**: 使用数组索引作为句柄，避免直接传递 JS 对象到 WASM
- **关键函数**:
  - `addHeapObject(obj)`: 将 JS 对象加入堆，返回索引
  - `getObject(idx)`: 通过索引获取对象
  - `dropObject(idx)`: 释放堆槽位，回收复用

### 2. 内存视图缓存 (Memory View Caching)
```javascript
let cachedDataViewMemory0 = null;
let cachedUint8ArrayMemory0 = null;
let cachedFloat32ArrayMemory0 = null;

function getDataViewMemory0() {
  if (cachedDataViewMemory0 === null || cachedDataViewMemory0.buffer !== wasm().memory.buffer)
    cachedDataViewMemory0 = new DataView(wasm().memory.buffer);
  return cachedDataViewMemory0;
}
```
- **目的**: 优化 WASM 内存访问性能
- **缓存失效检测**: 检查 `buffer !== wasm().memory.buffer`，处理 WASM 内存增长后的重新绑定

### 3. 类型化数组传递
```javascript
function passArrayF32ToWasm0(arg, malloc) {
  const ptr = malloc(arg.length * 4, 4) >>> 0;
  getFloat32ArrayMemory0().set(arg, ptr / 4);
  WASM_VECTOR_LEN = arg.length;
  return ptr;
}

function getArrayF32FromWasm0(ptr, len) {
  ptr = ptr >>> 0;
  return getFloat32ArrayMemory0().subarray(ptr / 4, ptr / 4 + len);
}
```
- **Float32Array**: 用于神经网络权重和激活值传递
- **Uint8Array**: 用于图像数据和字符串编码
- **零拷贝优化**: 使用 `subarray` 而非 `slice` 避免数据复制

### 4. 字符串编解码
```javascript
const cachedTextEncoder = new TextEncoder();
const cachedTextDecoder = new TextDecoder('utf-8', { ignoreBOM: true, fatal: true });

function passStringToWasm0(arg, malloc, realloc) {
  const buf = cachedTextEncoder.encode(arg);
  const ptr = malloc(buf.length, 1) >>> 0;
  // ... 处理多字节字符和重新分配
}
```
- **编码**: UTF-8 编码 JS 字符串到 WASM 内存
- **解码**: 从 WASM 内存读取 UTF-8 字符串
- **重新分配**: 处理超出初始分配长度的字符串

### 5. FinalizationRegistry 集成
```javascript
const FR = typeof FinalizationRegistry !== 'undefined'
  ? FinalizationRegistry
  : class { register() {} unregister() {} };

const WasmMultiHeadAttentionFinalization = new FR(ptr => 
  wasm().__wbg_wasmmultiheadattention_free(ptr >>> 0, 1));
```
- **目的**: 自动释放 WASM 对象，防止内存泄漏
- **降级方案**: 不支持 FinalizationRegistry 的环境使用空操作桩

### 6. 异步 WASM 初始化
```javascript
export default async function initWasm() {
  if (_initialized) return;
  const wasmUrl = new URL('ruvector_attention_wasm_bg.wasm', import.meta.url);
  const imports = _mod.__wbg_get_imports();
  
  let result;
  if (typeof WebAssembly.instantiateStreaming === 'function') {
    try {
      result = await WebAssembly.instantiateStreaming(fetch(wasmUrl), imports);
    } catch (e) {
      // Fallback to arrayBuffer
      const bytes = await (await fetch(wasmUrl)).arrayBuffer();
      result = await WebAssembly.instantiate(bytes, imports);
    }
  }
  // ...
}
```
- **Streaming 实例化**: 优先使用 `instantiateStreaming` 实现流水线编译
- **MIME 类型容错**: 服务器返回错误 MIME 时自动降级到 arrayBuffer 模式
- **相对路径解析**: 使用 `import.meta.url` 确保 WASM 文件正确相对路径

---

## 具体技术实现

### 类封装结构

#### WasmMultiHeadAttention (多头注意力)
```javascript
class WasmMultiHeadAttention {
  constructor(dim, num_heads) {
    const retptr = wasm().__wbindgen_add_to_stack_pointer(-16);
    wasm().wasmmultiheadattention_new(retptr, dim, num_heads);
    // 错误处理 + 指针提取
    this.__wbg_ptr = r0 >>> 0;
    WasmMultiHeadAttentionFinalization.register(this, this.__wbg_ptr, this);
  }
  
  compute(query, keys, values) {
    const retptr = wasm().__wbindgen_add_to_stack_pointer(-16);
    const ptr0 = passArrayF32ToWasm0(query, wasm().__wbindgen_export);
    // ... 调用 WASM + 结果提取
    var v1 = getArrayF32FromWasm0(r0, r1).slice();
    wasm().__wbindgen_export4(r0, r1 * 4, 4);  // 释放 WASM 内存
    return v1;
  }
}
```

#### 其他注意力机制类
| 类名 | 构造参数 | 用途 |
|------|----------|------|
| `WasmFlashAttention` | `(dim, block_size)` | O(n) 高效注意力计算 |
| `WasmHyperbolicAttention` | `(dim, curvature)` | 双曲空间层次结构建模 |
| `WasmMoEAttention` | `(dim, num_experts, top_k)` | 专家混合路由 |
| `WasmLinearAttention` | `(dim, num_features)` | Performer 风格线性注意力 |
| `WasmLocalGlobalAttention` | `(dim, local_window, global_tokens)` | 局部-全局上下文融合 |

### 栈指针管理
```javascript
wasm().__wbindgen_add_to_stack_pointer(-16)  // 分配 16 字节栈空间
// ... 执行操作 ...
wasm().__wbindgen_add_to_stack_pointer(16)   // 释放栈空间
```
- **用途**: WASM 函数返回多个值时，通过栈传递结果指针
- **分配策略**: 每个调用分配 16 字节（4 个 32 位整数）

### 错误处理模式
```javascript
var r2 = getDataViewMemory0().getInt32(retptr + 8, true);
var r3 = getDataViewMemory0().getInt32(retptr + 12, true);
if (r3) throw takeObject(r2);
```
- **错误标志**: `r3` 非零表示发生错误
- **错误对象**: `r2` 是堆中错误对象的索引
- **传播**: 转换为 JS Error 抛出

---

## 关键代码路径与文件引用

### 内部调用图
```
initWasm()
    │
    ├──► fetch(wasmUrl)
    │
    ├──► WebAssembly.instantiateStreaming() / WebAssembly.instantiate()
    │
    ├──► _wasm = result.instance.exports
    │
    └──► _wasm.__wbindgen_start()

WasmMultiHeadAttention.compute(query, keys, values)
    │
    ├──► passArrayF32ToWasm0(query) → WASM 内存分配 + 数据拷贝
    │
    ├──► addHeapObject(keys/values) → JS 堆引用
    │
    ├──► wasm().wasmmultiheadattention_compute()
    │
    ├──► getArrayF32FromWasm0() → 提取结果
    │
    └──► wasm().__wbindgen_export4() → 释放临时内存
```

### 外部调用方
1. **cnn-embedder.js** (行 77-118):
   ```javascript
   async tryLoadWasm(wasmPath) {
     const attnBase = new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url).href;
     const mod = await import(attnBase);
     await mod.default();  // 调用 initWasm()
     mod.init();
     
     // 创建注意力实例
     this.rvAttention = new mod.WasmMultiHeadAttention(16, 4);
     this.rvFlash = new mod.WasmFlashAttention(16, 8);
     // ... 其他实例
   }
   ```

2. **fusion-engine.js** (行 103-107):
   ```javascript
   if (this.wasmModule) {
     try { this.wasmModule.normalize(fused); } catch (_) { ... }
   }
   ```

---

## 依赖与外部交互

### 浏览器 API 依赖
| API | 用途 | 兼容性 |
|-----|------|--------|
| `WebAssembly` | WASM 模块实例化 | Chrome 57+, Firefox 52+, Safari 11+ |
| `fetch` | 加载 WASM 文件 | Chrome 42+, Firefox 39+, Safari 10.1+ |
| `FinalizationRegistry` | 自动内存管理 | Chrome 84+, Firefox 79+, Safari 15+ |
| `TextEncoder/TextDecoder` | 字符串编解码 | Chrome 38+, Firefox 19+, Safari 10.1+ |
| `URL` | 相对路径解析 | 普遍支持 |

### WASM 导入对象
```javascript
exports.__wbg_get_imports = function() {
  const import0 = {
    __wbg_error_a6fa202b58aa1cd3: (arg0, arg1) => { console.error(...) },
    __wbg_log_3c5e4b64af29e724: (arg0) => console.log(...),
    __wbg_random_2b7bed8995d680fb: () => Math.random(),
    // ... 更多导入
  };
  return { "./ruvector_attention_wasm_bg.js": import0 };
};
```
- **控制台桥接**: WASM 中的 `println!` 映射到 `console.log`
- **随机数**: WASM 调用 `Math.random()` 获取随机性
- **错误处理**: WASM panic 映射到 `console.error`

---

## 风险、边界与改进建议

### 高风险点

#### 1. 内存泄漏风险
```javascript
// 当前实现：.slice() 创建新数组，但依赖调用者释放
var v1 = getArrayF32FromWasm0(r0, r1).slice();
wasm().__wbindgen_export4(r0, r1 * 4, 4);
```
- **风险**: 如果 `__wbindgen_export4` 未正确调用，WASM 内存泄漏
- **缓解**: 使用 `try/finally` 确保释放（已实现）

#### 2. 堆索引溢出
```javascript
function dropObject(idx) {
  if (idx < 132) return;  // 保留槽位保护
  heap[idx] = heap_next;
  heap_next = idx;
}
```
- **边界**: 堆数组初始大小 128 + 4 个保留值 = 132
- **风险**: 大量对象创建可能导致堆无限增长

#### 3. 并发安全问题
```javascript
let _wasm;  // 单例 WASM 实例
let _initialized = false;
```
- **风险**: 多线程/Worker 环境共享 `_wasm` 实例可能导致数据竞争
- **现状**: 未实现 `SharedArrayBuffer` 或 Atomics 保护

### 边界条件

#### 1. WASM 内存增长
```javascript
if (cachedDataViewMemory0 === null || 
    cachedDataViewMemory0.buffer !== wasm().memory.buffer)
```
- **触发**: WASM 内存超过初始 64KB/1MB 页时自动增长
- **处理**: 缓存失效检测并重新创建视图

#### 2. 大数组传递
```javascript
const ptr = malloc(arg.length * 4, 4) >>> 0;
```
- **限制**: 受 WASM 内存上限约束（默认 2GB）
- **溢出**: `arg.length * 4` 可能超过 32 位整数范围

### 改进建议

#### 1. 添加 Worker 支持
```javascript
// 检测 Worker 环境
const isWorker = typeof WorkerGlobalScope !== 'undefined';
const wasmUrl = isWorker 
  ? 'ruvector_attention_wasm_bg.wasm'  // Worker 中相对路径不同
  : new URL('ruvector_attention_wasm_bg.wasm', import.meta.url);
```

#### 2. 内存使用监控
```javascript
export function getMemoryStats() {
  return {
    heapSize: heap.length,
    heapUsed: heap.filter(x => x !== undefined).length,
    wasmMemoryPages: _wasm.memory.buffer.byteLength / (64 * 1024)
  };
}
```

#### 3. 批量操作优化
当前每个 `compute()` 调用都进行独立的内存分配/释放，建议添加批量 API：
```javascript
WasmMultiHeadAttention.computeBatch(queries, keys, values) {
  // 单次 WASM 调用处理多个 query，减少 FFI 开销
}
```

#### 4. 类型安全增强
添加运行时类型检查：
```javascript
function passArrayF32ToWasm0(arg, malloc) {
  if (!(arg instanceof Float32Array)) {
    throw new TypeError('Expected Float32Array');
  }
  // ...
}
```

### 性能优化点
1. **减少 FFI 调用**: 批量处理多个 attention head 的计算
2. **内存池**: 预分配常用大小的缓冲区，减少 `malloc/free` 频率
3. **SIMD 检测**: 检查 `WebAssembly.validate()` 支持 SIMD 指令集
