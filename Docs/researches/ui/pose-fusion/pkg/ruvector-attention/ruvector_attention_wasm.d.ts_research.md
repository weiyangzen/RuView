# ruvector_attention_wasm.d.ts 研究文档

## 文件信息
- **路径**: `ui/pose-fusion/pkg/ruvector-attention/ruvector_attention_wasm.d.ts`
- **大小**: 8,531 bytes (359 行)
- **类型**: TypeScript 类型定义文件
- **生成方式**: 由 wasm-bindgen 自动生成

---

## 场景与职责

### 功能定位
`ruvector_attention_wasm.d.ts` 是 RuVector 注意力机制 WASM 包的 **TypeScript 类型定义文件**，为 JavaScript/TypeScript 消费者提供：
1. **类型检查**: 编译时类型验证
2. **IDE 智能提示**: 自动补全、参数提示、文档悬停
3. **接口契约**: 明确模块的公共 API 边界

### 目标用户
1. **RuView 开发者**: 在 `cnn-embedder.js`, `fusion-engine.js` 中使用 WASM 功能
2. **外部集成者**: 将 ruvector-attention 作为独立包使用的第三方开发者
3. **IDE 工具**: VS Code, WebStorm 等提供代码分析支持

### 与实现文件的关系
```
ruvector_attention_wasm.d.ts (类型定义)
         │
         │ 描述
         ▼
ruvector_attention_wasm.js (JS 实现)
         │
         │ 编译自
         ▼
ruvector_attention_wasm_bg.wasm (WASM 二进制)
         │
         │ 编译自
         ▼
Rust 源码 (wasm-bindgen)
```

---

## 功能点目的

### 1. 优化器类型定义

#### WasmAdam (Adam 优化器)
```typescript
export class WasmAdam {
    free(): void;
    [Symbol.dispose](): void;
    constructor(param_count: number, learning_rate: number);
    reset(): void;
    step(params: Float32Array, gradients: Float32Array): void;
    learning_rate: number;
}
```
- **目的**: 提供自适应学习率优化，用于神经网络参数更新
- **Symbol.dispose**: 支持 TypeScript 5.2+ 的 `using` 声明，确保资源释放
- **参数类型**: 
  - `param_count: number` - 参数数量
  - `learning_rate: number` - 初始学习率
  - `params/gradients: Float32Array` - 参数和梯度数组

#### WasmAdamW (Adam with Weight Decay)
```typescript
export class WasmAdamW {
    constructor(param_count: number, learning_rate: number, weight_decay: number);
    readonly weight_decay: number;
    // ... 其他成员
}
```
- **与 Adam 区别**: 解耦权重衰减，避免与学习率耦合
- **适用场景**: Transformer 模型训练，正则化防止过拟合

#### WasmSGD (随机梯度下降)
```typescript
export class WasmSGD {
    constructor(param_count: number, learning_rate: number, momentum?: number | null);
    // ...
}
```
- **momentum 可选**: 支持传统 SGD 和带动量的 SGD

### 2. 注意力机制类型定义

#### WasmFlashAttention
```typescript
export class WasmFlashAttention {
    free(): void;
    [Symbol.dispose](): void;
    compute(query: Float32Array, keys: any, values: any): Float32Array;
    constructor(dim: number, block_size: number);
}
```
- **算法**: IO-aware 精确注意力，通过分块减少 HBM 访问
- **参数**:
  - `dim: number` - 嵌入维度
  - `block_size: number` - 分块大小（影响 SRAM 使用）
- **返回**: `Float32Array` - 注意力输出

#### WasmHyperbolicAttention
```typescript
export class WasmHyperbolicAttention {
    compute(query: Float32Array, keys: any, values: any): Float32Array;
    constructor(dim: number, curvature: number);
    readonly curvature: number;
}
```
- **数学基础**: 庞加莱球模型 (Poincaré Ball Model)
- **curvature**: 负曲率参数，控制层次结构表达能力
- **应用场景**: 树状结构数据、层次化特征学习

#### WasmMoEAttention (Mixture of Experts)
```typescript
export class WasmMoEAttention {
    constructor(dim: number, num_experts: number, top_k: number);
    // ...
}
```
- **参数**:
  - `num_experts` - 专家网络数量
  - `top_k` - 每个输入激活的专家数
- **路由机制**: 门控网络选择 top-k 专家进行计算

#### WasmLinearAttention (Performer-style)
```typescript
export class WasmLinearAttention {
    constructor(dim: number, num_features: number);
    // ...
}
```
- **复杂度**: O(n) 替代 O(n²)，通过核技巧近似 softmax
- **num_features**: 随机特征数量，权衡精度与速度

#### WasmLocalGlobalAttention
```typescript
export class WasmLocalGlobalAttention {
    constructor(dim: number, local_window: number, global_tokens: number);
    // ...
}
```
- **混合策略**: 局部滑动窗口 + 全局 token 聚合
- **适用**: 长序列建模，平衡局部细节与全局上下文

#### WasmMultiHeadAttention
```typescript
export class WasmMultiHeadAttention {
    constructor(dim: number, num_heads: number);
    readonly dim: number;
    readonly num_heads: number;
    // ...
}
```
- **标准 Transformer**: 多头自注意力机制
- **只读属性**: 运行时查询配置参数

### 3. 训练工具类型

#### WasmInfoNCELoss (对比学习损失)
```typescript
export class WasmInfoNCELoss {
    compute(anchor: Float32Array, positive: Float32Array, negatives: any): number;
    constructor(temperature: number);
}
```
- **用途**: 自监督学习、对比学习
- **temperature**: 温度参数控制分布锐度

#### WasmLRScheduler (学习率调度器)
```typescript
export class WasmLRScheduler {
    get_lr(): number;
    constructor(initial_lr: number, warmup_steps: number, total_steps: number);
    reset(): void;
    step(): void;
}
```
- **策略**: Warmup + Cosine Decay
- **使用模式**: 每个训练 step 调用 `step()` 更新学习率

### 4. 工具函数类型

#### 向量操作
```typescript
export function cosine_similarity(a: Float32Array, b: Float32Array): number;
export function normalize(vec: Float32Array): void;
export function l2_norm(vec: Float32Array): number;
export function softmax(vec: Float32Array): void;
```
- **in-place 操作**: `normalize`, `softmax` 直接修改输入数组
- **纯函数**: `cosine_similarity`, `l2_norm` 返回新值

#### 批处理操作
```typescript
export function batch_normalize(vectors: any, epsilon?: number | null): Float32Array;
export function pairwise_distances(vectors: any): Float32Array;
```
- **epsilon**: 数值稳定性的小常数，默认 1e-5

#### 注意力计算
```typescript
export function scaled_dot_attention(
    query: Float32Array, 
    keys: any, 
    values: any, 
    scale?: number | null
): Float32Array;

export function attention_weights(scores: Float32Array, temperature?: number | null): void;
```
- **scale**: 可选缩放因子，默认 1/√dim

#### 矩阵初始化
```typescript
export function random_orthogonal_matrix(dim: number): Float32Array;
```
- **用途**: 正交初始化，改善深层网络训练稳定性

#### 元数据查询
```typescript
export function available_mechanisms(): any;
export function version(): string;
export function init(): void;
```
- **available_mechanisms**: 返回支持的注意力机制列表
- **init**: 初始化 WASM 运行时（设置 panic hook）

---

## 具体技术实现

### 类型注解细节

#### `any` 类型的使用
```typescript
compute(query: Float32Array, keys: any, values: any): Float32Array;
```
- **原因**: WASM 绑定接受 `Vec<Float32Array>` 或 `Float32Array[]`，TypeScript 难以精确表达
- **实际约束**: 应为 `Float32Array[]` 或 `ArrayLike<Float32Array>`

#### 可选参数语法
```typescript
export function batch_normalize(vectors: any, epsilon?: number | null): Float32Array;
```
- `?`: 参数可省略
- `| null`: 显式允许 null 值
- **调用方式**:
  - `batch_normalize(vecs)` - 使用默认 epsilon
  - `batch_normalize(vecs, 1e-6)` - 自定义 epsilon
  - `batch_normalize(vecs, null)` - 显式传递 null

#### 只读属性
```typescript
readonly dim: number;
readonly num_heads: number;
readonly curvature: number;
readonly weight_decay: number;
```
- **编译时检查**: 防止意外修改
- **运行时**: 实际为 getter 属性

### Symbol.dispose 支持
```typescript
[Symbol.dispose](): void;
```
- **TC39 提案**: Explicit Resource Management
- **TypeScript 5.2+**: 支持 `using` 关键字
- **使用示例**:
  ```typescript
  using attn = new WasmMultiHeadAttention(128, 8);
  // 自动调用 attn.free() 释放资源
  ```

---

## 关键代码路径与文件引用

### 类型使用示例

#### cnn-embedder.js (隐式类型使用)
```javascript
// 实际代码是 JS，但开发时可参考类型定义
this.rvAttention = new mod.WasmMultiHeadAttention(16, 4);
this.rvFlash = new mod.WasmFlashAttention(16, 8);
this.rvHyperbolic = new mod.WasmHyperbolicAttention(16, -1.0);
```
- **类型检查**: 如果传入错误参数类型，TypeScript 会报错

#### fusion-engine.js
```javascript
// 使用工具函数
this.wasmModule.normalize(fused);
const sim = this.wasmModule.cosine_similarity(v, c);
```
- **类型安全**: `normalize` 要求 `Float32Array`，传入其他类型会编译错误

### 类型定义层级
```
ruvector_attention_wasm.d.ts (公共 API)
    │
    ├── 类定义 (10 个 WASM 类)
    ├── 函数定义 (12 个工具函数)
    └── 类型导出

ruvector_attention_wasm_bg.wasm.d.ts (内部实现)
    │
    ├── WASM 内存导出
    ├── 底层函数签名
    └── wasm-bindgen 内部接口
```

---

## 依赖与外部交互

### TypeScript 版本要求
- **最低版本**: 3.0+ (支持 `unknown`, 改进的类型推断)
- **推荐版本**: 5.2+ (支持 `using` 和 `Symbol.dispose`)

### 编译器配置建议
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": false  // 建议检查库类型
  }
}
```

### 与 JavaScript 的互操作
类型定义文件对纯 JavaScript 项目也有价值：
1. **JSDoc 注解**: 通过 `// @ts-check` 启用类型检查
2. **IDE 支持**: VS Code 等使用 `.d.ts` 提供智能提示

---

## 风险、边界与改进建议

### 风险点

#### 1. `any` 类型泛滥
```typescript
export function available_mechanisms(): any;
export function batch_normalize(vectors: any, ...): Float32Array;
```
- **风险**: 失去类型安全，编译器无法检查错误
- **实际类型**: 
  - `available_mechanisms()` 返回 `string[]`
  - `vectors` 应为 `Float32Array[]`

#### 2. 缺少泛型支持
```typescript
// 当前
export function pairwise_distances(vectors: any): Float32Array;

// 理想
export function pairwise_distances<T extends Float32Array>(vectors: T[]): Float32Array;
```

#### 3. 文档注释不完整
- 类型定义缺少 JSDoc 格式的详细文档
- 参数单位、取值范围未明确标注

### 边界条件

#### 1. 数组长度约束
```typescript
constructor(param_count: number, learning_rate: number);
```
- **隐含约束**: `param_count` 必须与 `params` 数组长度匹配
- **未检查**: 类型系统无法验证运行时数组长度

#### 2. 数值范围
```typescript
constructor(dim: number, curvature: number);
```
- **curvature**: 应为负数（双曲空间）
- **类型系统**: 无法表达 `number & < 0`

### 改进建议

#### 1. 精确化 `any` 类型
```typescript
// 改进前
export function batch_normalize(vectors: any, epsilon?: number | null): Float32Array;

// 改进后
export type VectorArray = Float32Array | Float32Array[];
export function batch_normalize(vectors: VectorArray, epsilon?: number | null): Float32Array;
```

#### 2. 添加 branded types
```typescript
type PositiveNumber = number & { __brand: 'positive' };
type NegativeNumber = number & { __brand: 'negative' };

export class WasmHyperbolicAttention {
    constructor(dim: PositiveNumber, curvature: NegativeNumber);
}
```

#### 3. 添加结果类型
```typescript
export type AttentionResult = {
    output: Float32Array;
    attentionWeights?: Float32Array;
};
```

#### 4. 完善 JSDoc
```typescript
/**
 * Compute multi-head attention
 * @param query - Query vector of shape [dim]
 * @param keys - Array of key vectors, shape [seq_len, dim]
 * @param values - Array of value vectors, shape [seq_len, dim]
 * @returns Attention output of shape [dim]
 * @throws If dimensions don't match
 */
compute(query: Float32Array, keys: Float32Array[], values: Float32Array[]): Float32Array;
```

#### 5. 添加常量枚举
```typescript
export const enum AttentionMechanism {
    MultiHead = 'multi_head',
    Flash = 'flash',
    Hyperbolic = 'hyperbolic',
    MoE = 'moe',
    Linear = 'linear',
    LocalGlobal = 'local_global'
}

export function available_mechanisms(): AttentionMechanism[];
```

### 类型测试建议
添加类型测试文件确保定义准确性：
```typescript
// types.test.ts
import { WasmMultiHeadAttention, cosine_similarity } from './ruvector_attention_wasm';

// 正确用法
const attn = new WasmMultiHeadAttention(128, 8);
const result = attn.compute(
    new Float32Array(128),
    [new Float32Array(128)],
    [new Float32Array(128)]
);

// @ts-expect-error - 错误：参数类型不匹配
attn.compute(new Float32Array(64), [], []);
```
