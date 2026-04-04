# package.json 研究文档

## 文件信息
- **路径**: `ui/pose-fusion/pkg/ruvector-attention/package.json`
- **大小**: 744 bytes
- **类型**: NPM 包配置文件
- **版本**: 2.0.5

---

## 场景与职责

### 功能定位
此 `package.json` 是 `ruvector-attention-wasm` WebAssembly 包的 NPM 配置文件，定义了 RuVector 注意力机制 WASM 模块的元数据、入口点和分发配置。该包是 RuView 项目中 pose-fusion 双模态姿态估计系统的核心计算组件，提供高性能的注意力机制实现。

### 所属系统架构
- **父系统**: RuView 姿态估计与 WiFi 感知融合平台
- **直接使用者**: `ui/pose-fusion/js/cnn-embedder.js` (CNN 特征提取器)
- **间接使用者**: 
  - `ui/pose-fusion/js/fusion-engine.js` (融合引擎)
  - `ui/pose-fusion/js/main.js` (主应用入口)
  - `ui/pose-fusion/js/pose-decoder.js` (姿态解码器)

### 部署场景
1. **浏览器环境**: 通过 ESM 模块加载，支持现代浏览器的 WebAssembly 运行时
2. **Node.js 环境**: 通过 `main` 字段指定的 CJS 入口点支持服务端渲染或测试

---

## 功能点目的

### 1. 包元数据定义
```json
{
  "name": "ruvector-attention-wasm",
  "version": "2.0.5",
  "description": "High-performance WebAssembly attention mechanisms..."
}
```
- **目的**: 唯一标识包版本，提供语义化版本控制
- **版本策略**: 遵循 SemVer，当前 2.0.5 表示稳定版本

### 2. 入口点配置
```json
{
  "main": "ruvector_attention_wasm.js",
  "types": "ruvector_attention_wasm.d.ts"
}
```
- **main**: Node.js 环境的 CommonJS 入口
- **types**: TypeScript 类型定义文件路径
- **设计意图**: 支持双模式运行（Node.js + 浏览器）

### 3. 文件分发控制
```json
{
  "files": [
    "ruvector_attention_wasm_bg.wasm",
    "ruvector_attention_wasm.js",
    "ruvector_attention_wasm.d.ts"
  ]
}
```
- **WASM 二进制**: `ruvector_attention_wasm_bg.wasm` 是编译后的 Rust/WASM 核心
- **JS 胶水代码**: `ruvector_attention_wasm.js` 提供 JS/WASM 互操作
- **类型定义**: `.d.ts` 文件提供 IDE 智能提示支持

### 4. 关键词标签
```json
{
  "keywords": ["wasm", "attention", "transformer", "flash-attention", "llm"]
}
```
- **技术定位**: WebAssembly、注意力机制、Transformer 架构
- **应用场景**: Flash Attention 优化、LLM 推理加速

---

## 具体技术实现

### 构建工具链推断
基于文件内容和目录结构，该 WASM 包使用 **wasm-pack** 构建：
- `wasm-pack --target nodejs` 生成 Node.js 兼容的 CJS 输出
- `wasm-pack --target web` 或 `--target bundler` 生成浏览器 ESM 输出
- 浏览器包装器 `ruvector_attention_browser.js` 是手动创建的 ESM 适配层

### 模块导出结构
```
ruvector_attention_wasm.js (Node.js/CJS)
├── WasmMultiHeadAttention 类
├── WasmFlashAttention 类
├── WasmHyperbolicAttention 类
├── WasmMoEAttention 类
├── WasmLinearAttention 类
├── WasmLocalGlobalAttention 类
├── WasmAdam/WasmAdamW 优化器
├── WasmSGD 优化器
├── WasmLRScheduler 学习率调度器
└── 工具函数 (cosine_similarity, normalize, softmax 等)
```

### 版本兼容性
- **当前版本**: 2.0.5
- **许可证**: MIT（宽松的开源许可）
- **仓库**: https://github.com/ruvnet/ruvector

---

## 关键代码路径与文件引用

### 同目录文件依赖
```
ui/pose-fusion/pkg/ruvector-attention/
├── package.json                    # 本文件
├── ruvector_attention_wasm.js      # Node.js 入口 (CJS)
├── ruvector_attention_browser.js   # 浏览器入口 (ESM wrapper)
├── ruvector_attention_wasm.d.ts    # TypeScript 类型定义
├── ruvector_attention_wasm_bg.wasm.d.ts  # WASM 内部类型
└── ruvector_attention_wasm_bg.wasm # WASM 二进制 (编译产物，非源码)
```

### 调用方引用路径
1. **cnn-embedder.js** (行 80-98):
   ```javascript
   const attnBase = new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url).href;
   const mod = await import(attnBase);
   await mod.default();  // async WASM init
   ```

2. **fusion-engine.js** (行 14-16, 37):
   ```javascript
   this.wasmModule = opts.wasmModule || null;
   setWasmModule(mod) { this.wasmModule = mod; }
   ```

### 加载时序
1. `main.js` 初始化时调用 `visualCnn.tryLoadWasm(wasmBase)`
2. `cnn-embedder.js` 动态导入 `ruvector_attention_browser.js`
3. 浏览器通过 `fetch()` 加载 `.wasm` 二进制
4. `WebAssembly.instantiateStreaming()` 编译并实例化
5. 初始化完成后，通过 `fusionEngine.setWasmModule()` 共享模块引用

---

## 依赖与外部交互

### 运行时依赖
| 依赖项 | 类型 | 说明 |
|--------|------|------|
| WebAssembly API | 浏览器原生 | `WebAssembly.instantiateStreaming`, `WebAssembly.Memory` |
| Fetch API | 浏览器原生 | 用于加载 `.wasm` 文件 |
| FinalizationRegistry | 浏览器原生 | WASM 对象垃圾回收 |

### 无外部 NPM 依赖
该包是零依赖的纯 WASM 包，所有功能通过 Rust 编译实现：
- 无 `dependencies` 字段
- 无 `devDependencies` 字段
- 无 `peerDependencies` 字段

### 上游 Rust 源码推断
基于关键词和模块结构，WASM 包由以下 Rust crate 编译：
- `ruvector-attention` - 核心注意力机制实现
- `wasm-bindgen` - JS/WASM 绑定生成

---

## 风险、边界与改进建议

### 风险点

#### 1. 版本锁定风险
```json
"version": "2.0.5"
```
- **风险**: 硬编码版本号，升级需要同步更新所有引用点
- **缓解**: 使用 `^2.0.5` 语义化范围（但当前未配置）

#### 2. 浏览器兼容性
- **风险**: `WebAssembly.instantiateStreaming` 需要正确的 MIME 类型 (`application/wasm`)
- **边界**: 部分服务器配置可能返回错误的 `Content-Type`，导致 streaming 失败
- **回退**: `ruvector_attention_browser.js` 已实现 arrayBuffer fallback

#### 3. 文件分发完整性
```json
"files": ["ruvector_attention_wasm_bg.wasm", "ruvector_attention_wasm.js", "ruvector_attention_wasm.d.ts"]
```
- **风险**: 未包含 `ruvector_attention_browser.js`，该文件是手动维护的
- **影响**: NPM 发布时可能遗漏浏览器入口文件

### 边界条件

#### 1. 内存限制
- WASM 默认内存限制为 2GB（32 位索引）
- 大规模注意力计算可能触发 `RangeError: WebAssembly.Memory(): could not allocate memory`

#### 2. 并发限制
- WASM 实例非线程安全
- 多线程场景需要 `WebAssembly.Memory` 的 `shared: true` 配置

### 改进建议

#### 1. 添加 exports 字段（Node.js 14+）
```json
{
  "exports": {
    ".": {
      "import": "./ruvector_attention_browser.js",
      "require": "./ruvector_attention_wasm.js",
      "types": "./ruvector_attention_wasm.d.ts"
    }
  }
}
```

#### 2. 添加 engines 字段
```json
{
  "engines": {
    "node": ">=14.0.0"
  }
}
```

#### 3. 添加 sideEffects 标记
```json
{
  "sideEffects": false
}
```
优化 Tree-shaking，减少打包体积。

#### 4. 类型定义分离
建议将浏览器入口的类型定义单独维护，当前 `ruvector_attention_browser.js` 缺少对应的 `.d.ts` 文件。

### 监控指标
- WASM 加载时间: `performance.now()` 在 `initWasm()` 前后测量
- 内存使用: `wasm.memory.buffer.byteLength`
- 实例化失败率: 捕获 `WebAssembly.instantiateStreaming` 异常
