# ruvector_attention_wasm_bg.wasm.d.ts 研究文档

## 文件信息
- **路径**: `ui/pose-fusion/pkg/ruvector-attention/ruvector_attention_wasm_bg.wasm.d.ts`
- **大小**: 5,177 bytes (71 行)
- **类型**: TypeScript 类型定义（WASM 内部接口）
- **生成方式**: wasm-bindgen 自动生成

---

## 场景与职责

### 功能定位
`ruvector_attention_wasm_bg.wasm.d.ts` 是 **WASM 模块的低级类型定义文件**，描述编译后的 WebAssembly 二进制文件的原始导出接口。与 `ruvector_attention_wasm.d.ts` 不同，此文件暴露的是：
- **内存对象**: WASM 线性内存的 TypeScript 表示
- **原始函数**: 未经封装的 WASM 函数导出（以 `__wbg_` 或 `wasm` 前缀标识）
- **内部绑定**: wasm-bindgen 运行时的底层接口

### 架构层级
```
┌─────────────────────────────────────────────────────────────┐
│  Application Layer (cnn-embedder.js, fusion-engine.js)      │
├─────────────────────────────────────────────────────────────┤
│  High-level API (ruvector_attention_wasm.d.ts)              │
│  ├── WasmMultiHeadAttention                                 │
│  ├── WasmFlashAttention                                     │
│  └── ... (用户友好的类封装)                                  │
├─────────────────────────────────────────────────────────────┤
│  JS Glue Layer (ruvector_attention_wasm.js)                 │
│  ├── Heap management                                        │
│  ├── Memory views                                           │
│  └── Class wrappers                                         │
├─────────────────────────────────────────────────────────────┤
│  WASM Raw Interface ◄── 本文件描述此层                      │
│  ├── memory: WebAssembly.Memory                             │
│  ├── __wbindgen_export: (a: number, b: number) => number   │
│  └── wasmmultiheadattention_new: (a: number, b: number) => │
├─────────────────────────────────────────────────────────────┤
│  WASM Binary (ruvector_attention_wasm_bg.wasm)              │
│  └── Compiled Rust/WASM code                                │
└─────────────────────────────────────────────────────────────┘
```

### 使用场景
1. **高级用户**: 绕过 JS 胶水层，直接调用 WASM 函数优化性能
2. **工具开发**: 构建替代性 JS 绑定（如更轻量的包装器）
3. **调试分析**: 理解 WASM 模块的内部结构和调用约定
4. **类型检查**: 确保底层 WASM 接口与期望一致

---

## 功能点目的

### 1. WASM 内存导出
```typescript
export const memory: WebAssembly.Memory;
```
- **类型**: `WebAssembly.Memory` - WASM 线性内存对象
- **用途**: 
  - JS 与 WASM 共享数据的缓冲区
  - 存储 `Float32Array`, `Uint8Array` 等传递的数据
  - WASM 堆分配（通过 `__wbindgen_malloc` 等）
- **访问方式**:
  ```typescript
  const wasmMemory = new Float32Array(memory.buffer);
  ```

### 2. 析构函数群
```typescript
export const __wbg_wasmadam_free: (a: number, b: number) => void;
export const __wbg_wasmadamw_free: (a: number, b: number) => void;
export const __wbg_wasmflashattention_free: (a: number, b: number) => void;
export const __wbg_wasmhyperbolicattention_free: (a: number, b: number) => void;
export const __wbg_wasminfonceloss_free: (a: number, b: number) => void;
export const __wbg_wasmlinearattention_free: (a: number, b: number) => void;
export const __wbg_wasmmoeattention_free: (a: number, b: number) => void;
export const __wbg_wasmmultiheadattention_free: (a: number, b: number) => void;
export const __wbg_wasmsgd_free: (a: number, b: number) => void;
export const __wbg_wasmlocalglobalattention_free: (a: number, b: number) => void;
export const __wbg_wasmlrscheduler_free: (a: number, b: number) => void;
```
- **命名模式**: `__wbg_<class>_free`
- **参数**:
  - `a: number` - 对象指针（WASM 堆地址）
  - `b: number` - 标志位（0=手动释放, 1=GC 回调）
- **调用时机**: 
  - 手动: `obj.free()` 调用
  - 自动: `FinalizationRegistry` 回调

### 3. 注意力机制构造函数
```typescript
export const wasmmultiheadattention_new: (a: number, b: number, c: number) => void;
export const wasmflashattention_new: (a: number, b: number) => number;
export const wasmhyperbolicattention_new: (a: number, b: number) => number;
export const wasmmoeattention_new: (a: number, b: number, c: number) => number;
export const wasmlinearattention_new: (a: number, b: number) => number;
export const wasmlocalglobalattention_new: (a: number, b: number, c: number) => number;
```
- **返回值差异**:
  - `WasmMultiHeadAttention`: `void`，通过栈指针返回（3 参数版本）
  - 其他: `number`，直接返回指针
- **参数**: 
  - `a`: 维度 (dim)
  - `b`: heads/block_size/curvature/num_experts/num_features/local_window
  - `c`: num_heads/top_k/global_tokens (部分构造函数)

### 4. 注意力计算方法
```typescript
export const wasmmultiheadattention_compute: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
export const wasmflashattention_compute: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
export const wasmhyperbolicattention_compute: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
export const wasmmoeattention_compute: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
export const wasmlinearattention_compute: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
export const wasmlocalglobalattention_compute: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
```
- **统一签名**: 6 个 `number` 参数
- **参数映射**:
  - `a`: 返回指针（栈偏移）
  - `b`: this 指针（对象地址）
  - `c`: query 指针
  - `d`: query 长度
  - `e`: keys 对象索引（JS 堆）
  - `f`: values 对象索引（JS 堆）

### 5. 属性访问器
```typescript
export const wasmmultiheadattention_dim: (a: number) => number;
export const wasmmultiheadattention_num_heads: (a: number) => number;
export const wasmhyperbolicattention_curvature: (a: number) => number;
export const wasmadam_learning_rate: (a: number) => number;
export const wasmadamw_weight_decay: (a: number) => number;
export const wasmsgd_learning_rate: (a: number) => number;
```
- **只读属性**: 返回对象内部状态
- **参数**: this 指针
- **返回值**: 属性值（f32 或 i32）

### 6. 优化器方法
```typescript
// Adam/AdamW/SGD 通用
export const wasmadam_new: (a: number, b: number) => number;
export const wasmadam_reset: (a: number) => void;
export const wasmadam_step: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
export const wasmadam_set_learning_rate: (a: number, b: number) => void;

// SGD 特有
export const wasmsgd_new: (a: number, b: number, c: number) => number;
```
- **step 参数**:
  - `a`: this 指针
  - `b/c`: params 指针/长度
  - `d`: params JS 对象索引（用于 in-place 修改）
  - `e/f`: gradients 指针/长度

### 7. 学习率调度器
```typescript
export const wasmlrscheduler_new: (a: number, b: number, c: number) => number;
export const wasmlrscheduler_get_lr: (a: number) => number;
export const wasmlrscheduler_reset: (a: number) => void;
export const wasmlrscheduler_step: (a: number) => void;
```
- **new 参数**: `initial_lr`, `warmup_steps`, `total_steps`

### 8. InfoNCE 损失
```typescript
export const wasminfonceloss_compute: (a: number, b: number, c: number, d: number, e: number, f: number, g: number) => void;
export const wasminfonceloss_new: (a: number) => number;
```
- **compute 参数**:
  - `a`: 返回指针
  - `b`: this 指针
  - `c/d`: anchor 指针/长度
  - `e/f`: positive 指针/长度
  - `g`: negatives 对象索引

### 9. 工具函数
```typescript
export const attention_weights: (a: number, b: number, c: number, d: number) => void;
export const available_mechanisms: () => number;
export const batch_normalize: (a: number, b: number, c: number) => void;
export const cosine_similarity: (a: number, b: number, c: number, d: number, e: number) => void;
export const l2_norm: (a: number, b: number) => number;
export const normalize: (a: number, b: number, c: number, d: number) => void;
export const pairwise_distances: (a: number, b: number) => void;
export const random_orthogonal_matrix: (a: number, b: number) => void;
export const scaled_dot_attention: (a: number, b: number, c: number, d: number, e: number, f: number) => void;
export const softmax: (a: number, b: number, c: number) => void;
export const version: (a: number) => void;
```

### 10. wasm-bindgen 运行时函数
```typescript
export const __wbindgen_export: (a: number, b: number) => number;      // malloc
export const __wbindgen_export2: (a: number, b: number, c: number, d: number) => number;  // realloc
export const __wbindgen_export3: (a: number) => void;                  // throw
export const __wbindgen_export4: (a: number, b: number, c: number) => void;  // free
export const __wbindgen_add_to_stack_pointer: (a: number) => number;
export const __wbindgen_start: () => void;
```
- **内存管理**:
  - `export`: 分配内存（类似 malloc）
  - `export2`: 重新分配（类似 realloc）
  - `export4`: 释放内存（类似 free）
- **异常处理**: `export3` 用于抛出 JS 异常到 WASM
- **栈管理**: `__wbindgen_add_to_stack_pointer` 分配/释放栈空间
- **初始化**: `__wbindgen_start` 模块启动钩子

### 11. 日志函数
```typescript
export const log: (a: number, b: number) => void;
export const log_error: (a: number, b: number) => void;
```
- **参数**: 字符串指针和长度
- **用途**: WASM 内部打印调试信息

### 12. 初始化函数
```typescript
export const init: () => void;
```
- **用途**: 设置 panic hook，初始化全局状态
- **调用时机**: WASM 实例化后、首次使用前

---

## 具体技术实现

### 调用约定分析

#### 返回值处理模式
WASM 函数无法直接返回多个值或复杂结构，使用以下模式：

1. **栈返回**（多值返回）:
   ```typescript
   // 调用前分配栈空间
   const retptr = wasm.__wbindgen_add_to_stack_pointer(-16);
   
   // 调用函数，结果写入栈
   wasm.wasmmultiheadattention_new(retptr, dim, num_heads);
   
   // 从栈读取结果
   const ptr = getInt32(retptr + 0);
   const len = getInt32(retptr + 4);
   const error = getInt32(retptr + 8);
   
   // 释放栈空间
   wasm.__wbindgen_add_to_stack_pointer(16);
   ```

2. **直接返回**（单指针）:
   ```typescript
   const ptr = wasm.wasmflashattention_new(dim, block_size);
   ```

3. **in-place 修改**:
   ```typescript
   // params 数组被直接修改
   wasm.wasmadam_step(ptr, paramsPtr, paramsLen, paramsObjIdx, gradsPtr, gradsLen);
   ```

#### 对象索引系统
```typescript
// JS 对象通过索引在 WASM 中引用
export const available_mechanisms: () => number;
// 返回的是 JS 堆索引，需要通过 takeObject() 解析
```

### 内存布局
```
WASM Linear Memory:
┌─────────────────────────────────────────────────────┐
│  0x0000 - 0x00FF: 保留（null, undefined, true, false）│
├─────────────────────────────────────────────────────┤
│  0x0100 - 0x3FFF: 栈（Stack）                        │
├─────────────────────────────────────────────────────┤
│  0x4000 - ...    : 堆（Heap）                        │
│                   - 分配的数组                        │
│                   - 对象实例                          │
│                   - 字符串数据                        │
└─────────────────────────────────────────────────────┘
```

---

## 关键代码路径与文件引用

### 内部调用链
```
High-level API Call
    │
    ├──► JS Wrapper (ruvector_attention_wasm.js)
    │       │
    │       ├──► Data preparation (passArrayF32ToWasm0)
    │       │
    │       ├──► Stack allocation (__wbindgen_add_to_stack_pointer)
    │       │
    │       └──► WASM Function Call (本文件定义的接口)
    │               │
    │               ├──► WASM Binary Execution
    │               │
    │               └──► Result extraction
    │
    └──► Return to caller
```

### 与上层文件的映射

| 本文件函数 | 上层封装 | 使用位置 |
|-----------|----------|----------|
| `wasmmultiheadattention_new` | `WasmMultiHeadAttention.constructor` | cnn-embedder.js:86 |
| `wasmmultiheadattention_compute` | `WasmMultiHeadAttention.compute` | cnn-embedder.js:253 |
| `cosine_similarity` | `cosine_similarity` | fusion-engine.js:151 |
| `normalize` | `normalize` | fusion-engine.js:104 |
| `__wbindgen_export` | `malloc` (内部) | 所有数组传递 |

---

## 依赖与外部交互

### WASM 模块依赖
此类型定义文件描述的是 WASM 模块的导出，因此依赖：
- **WASM 运行时**: V8, SpiderMonkey, JavaScriptCore 的 WebAssembly 实现
- **JS 胶水代码**: `ruvector_attention_wasm.js` 或 `ruvector_attention_browser.js`

### 类型系统依赖
- **TypeScript**: 3.0+（支持 `export const` 语法）
- **lib.dom.d.ts**: 提供 `WebAssembly.Memory` 类型定义

### 无运行时依赖
此文件纯类型定义，不产生运行时开销。

---

## 风险、边界与改进建议

### 风险点

#### 1. 函数签名不稳定
```typescript
export const wasmmultiheadattention_new: (a: number, b: number, c: number) => void;
// 参数含义：a=retptr, b=dim, c=num_heads
```
- **风险**: wasm-bindgen 生成，Rust 代码变更后签名可能改变
- **影响**: 需要同步更新 JS 胶水代码

#### 2. 类型信息丢失
```typescript
export const available_mechanisms: () => number;
// 实际返回 string[]，但类型定义为 number（堆索引）
```
- **风险**: 类型系统无法表达复杂返回类型
- **缓解**: 依赖 JS 胶水层进行类型转换

#### 3. 内存安全问题
```typescript
export const memory: WebAssembly.Memory;
```
- **风险**: 直接操作内存可能导致越界访问
- **责任**: 调用方确保指针和长度正确

### 边界条件

#### 1. 指针有效性
- WASM 内存增长后，旧指针可能失效
- 需要重新获取 `memory.buffer` 并创建新视图

#### 2. 栈溢出
- `__wbindgen_add_to_stack_pointer(-16)` 嵌套调用可能耗尽栈空间
- 当前实现无栈溢出检查

#### 3. 整数溢出
```typescript
export const __wbindgen_export: (a: number, b: number) => number;
// a, b 是 32 位无符号整数，但 TypeScript 类型为 number（64 位浮点）
```

### 改进建议

#### 1. 添加 JSDoc 注释
```typescript
/**
 * Allocate WASM memory
 * @param size - Number of bytes to allocate
 * @param align - Alignment requirement (must be power of 2)
 * @returns Pointer to allocated memory (0 if failed)
 */
export const __wbindgen_export: (a: number, b: number) => number;
```

#### 2. 使用 branded types
```typescript
type WasmPtr = number & { __brand: 'wasm_ptr' };
type JsHeapIdx = number & { __brand: 'js_heap_idx' };

export const wasmmultiheadattention_compute: (
    retptr: WasmPtr,
    thisPtr: WasmPtr,
    queryPtr: WasmPtr,
    queryLen: number,
    keysIdx: JsHeapIdx,
    valuesIdx: JsHeapIdx
) => void;
```

#### 3. 常量定义
```typescript
export const WASM_PAGE_SIZE = 65536;
export const STACK_SIZE = 0x4000;  // 16KB
```

#### 4. 错误码枚举
```typescript
export const enum WasmError {
    SUCCESS = 0,
    OUT_OF_MEMORY = 1,
    INVALID_ARGUMENT = 2,
    // ...
}
```

#### 5. 内存统计接口
```typescript
export const memory_size: () => number;  // 当前内存页数
export const memory_grow: (a: number) => number;  // 增长指定页数
```

### 使用建议
- **普通用户**: 使用 `ruvector_attention_wasm.d.ts` 提供的高级 API
- **高级用户**: 在性能关键路径可直接使用本文件定义的接口
- **调试**: 结合 `wasm2wat` 工具分析 WASM 二进制，对照类型定义理解行为
