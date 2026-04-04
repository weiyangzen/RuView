# cnn-embedder.js 研究报告

## 场景与职责

`CnnEmbedder` 是 RuView 双模态姿态估计系统的核心特征提取模块，负责将图像数据（RGB 帧或 CSI 伪图像）转换为 128 维的密集嵌入向量。该模块实现了双后端架构：优先使用 Rust/WASM 实现的高性能注意力机制，回退到纯 JavaScript 的 CNN 实现。

核心职责：
- 图像特征提取与嵌入生成
- RuVector WASM 注意力模块集成（6 种注意力机制）
- 特征归一化与相似度计算
- 支持 Video 和 CSI 两种输入模态

## 功能点目的

### 1. 双后端特征提取
提供高性能 WASM 和兼容 JS 两种实现，确保在不同环境下的可用性。

**WASM 后端（优先）：**
- 6 阶段注意力管道：Flash Attention → Multi-Head → Hyperbolic → Linear → MoE → Local-Global
- 使用 Rust 实现的优化算法，性能提升显著
- 支持 Flash Attention 的 O(n) 复杂度预筛选

**JS 后端（回退）：**
- 纯 JavaScript 实现的 Conv2D + BatchNorm + ReLU + Pool
- 确定性权重初始化（基于 Mulberry32 PRNG）
- 兼容所有现代浏览器

### 2. 多注意力机制融合
通过 6 种互补的注意力机制捕获不同尺度和语义层次的特征：

| 机制 | 目的 | 复杂度 |
|------|------|--------|
| Flash Attention | 高效预筛选 | O(n) |
| Multi-Head Attention | 全局空间关系 | O(n²) |
| Hyperbolic Attention | 层次化身体结构 | O(n²) |
| Linear Attention | 快速细节优化 | O(n) |
| MoE Attention | 身体区域专家路由 | O(n) |
| Local-Global Attention | 细节+上下文平衡 | O(n) |

### 3. 嵌入空间操作
提供嵌入向量的标准操作：
- L2 归一化
- 余弦相似度计算
- 成对距离矩阵计算

## 具体技术实现

### 关键数据结构

```javascript
// 权重参数
{
  convWeights: Float32Array(3*3*3*16),    // 3x3 卷积核，3→16 通道
  bnGamma: Float32Array(16),               // BatchNorm 缩放
  bnBeta: Float32Array(16),                // BatchNorm 偏移
  bnMean: Float32Array(16),                // BatchNorm 均值
  bnVar: Float32Array(16),                 // BatchNorm 方差
  projWeights: Float32Array(16*128),       // 投影层权重
  attnProjWeights: Float32Array(16*128)    // 注意力投影权重
}

// WASM 模块引用
{
  rvAttention: WasmMultiHeadAttention,     // 多头注意力
  rvFlash: WasmFlashAttention,             // Flash 注意力
  rvHyperbolic: WasmHyperbolicAttention,   // 双曲注意力
  rvMoE: WasmMoEAttention,                 // 混合专家
  rvLinear: WasmLinearAttention,           // 线性注意力
  rvLocalGlobal: WasmLocalGlobalAttention, // 局部-全局注意力
  rvModule: object                         // WASM 模块根对象
}
```

### 关键流程

**初始化流程：**
1. 设置输入尺寸 (56x56) 和嵌入维度 (128)
2. 使用 Mulberry32 PRNG 初始化卷积权重
3. 初始化 BatchNorm 参数 (gamma=1, beta=0, mean=0, var=1)
4. 初始化投影层权重

**WASM 加载流程 (tryLoadWasm):**
1. 尝试加载 `ruvector-attention-wasm`（首选）
2. 若失败，尝试加载 `ruvector-cnn-wasm`（遗留）
3. 初始化所有 6 种注意力机制实例
4. 记录可用机制和版本信息

**特征提取流程 (extract):**
1. 检查 WASM 嵌入器可用性，优先使用
2. 图像预处理（缩放 → ImageNet 归一化）
3. Conv2D 3x3 特征提取
4. BatchNorm + ReLU
5. 若 WASM 可用：6 阶段注意力处理
6. 否则：全局平均池化 + 线性投影
7. L2 归一化

**6 阶段注意力处理 (_extractWithAttention):**
```
输入: convOut (16 通道特征图)
  ↓
空间标记子采样 (最多 64 个)
  ↓
Stage 1: Flash Attention (高效预筛选)
  ↓
Stage 2: Multi-Head Attention (全局推理)
  ↓
Stage 3: Hyperbolic Attention (层次结构)
  ↓
Stage 4: Linear Attention (细节优化)
  ↓
Stage 5: MoE Attention (专家路由)
  ↓
Stage 6: Local-Global Attention (融合)
  ↓
基于能量权重的混合
  ↓
投影到 128 维 + L2 归一化
```

### 核心算法

**Mulberry32 PRNG（确定性随机）：**
```javascript
function mulberry32(seed) {
  return function() {
    let t = (seed += 0x6D2B79F5);
    t = Math.imul(t ^ (t >>> 15), t | 1);
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
```

**ImageNet 归一化：**
```javascript
mean = [0.485, 0.456, 0.406]
std = [0.229, 0.224, 0.225]
output = (input - mean) / std
```

**能量加权混合：**
```javascript
// 计算每阶段输出的 L2 能量
logEnergies[s] = log(L2_norm(stage[s]))
// Softmax 归一化获得权重
weights = softmax(logEnergies)
// 加权混合
blended = Σ(weights[s] * stage[s])
```

**Conv2D 3x3 实现：**
```javascript
// 输入: H×W×Cin, 输出: (H-2)×(W-2)×Cout
for y in 0..outH:
  for x in 0..outW:
    for co in 0..Cout:
      sum = 0
      for ky in 0..3:
        for kx in 0..3:
          for ci in 0..Cin:
            sum += input[(y+ky)*W*Cin + (x+kx)*Cin + ci] * 
                   weights[(ky*3+kx)*Cin*Cout + ci*Cout + co]
      output[(y*outW+x)*Cout + co] = sum
```

## 关键代码路径与文件引用

### 文件结构
```
ui/pose-fusion/
├── js/
│   └── cnn-embedder.js          # 本文件
├── pkg/
│   ├── ruvector-attention/      # 首选 WASM 包
│   │   ├── ruvector_attention_browser.js
│   │   └── ruvector_attention_wasm_bg.wasm
│   └── ruvector_cnn_wasm/       # 遗留 WASM 包
│       ├── ruvector_cnn_wasm.js
│       └── ruvector_cnn_wasm_bg.wasm
```

### 调用关系
**被调用方：**
- `main.js` 创建两个实例：
  - `visualCnn` - 处理视频帧
  - `csiCnn` - 处理 CSI 伪图像

**WASM 导入路径：**
```javascript
// 首选 WASM
new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url)

// 遗留 WASM
`${wasmPath}/ruvector_cnn_wasm.js`
```

### 配置参数
```javascript
{
  inputSize: 56,        // 输入图像尺寸
  embeddingDim: 128,    // 输出嵌入维度
  normalize: true,      // 是否 L2 归一化
  seed: 42              // 权重初始化种子
}
```

## 依赖与外部交互

### WASM 模块接口

**RuVector Attention WASM 导出：**
```javascript
{
  version(): string,
  available_mechanisms(): string[],
  init(): void,
  softmax(Float32Array): void,
  normalize(Float32Array): void,
  cosine_similarity(a, b): number,
  l2_norm(vec): number,
  pairwise_distances(vectors): Float32Array,
  // 注意力类
  WasmMultiHeadAttention(dim, heads),
  WasmFlashAttention(dim, blockSize),
  WasmHyperbolicAttention(dim, curvature),
  WasmMoEAttention(dim, experts, topK),
  WasmLinearAttention(dim, featureDim),
  WasmLocalGlobalAttention(dim, localWindow, globalStride)
}
```

### 浏览器 API
- `navigator.mediaDevices.getUserMedia` (间接，通过 VideoCapture)
- `URL` API 用于模块路径解析
- `import()` 动态导入 WASM

### 模块间依赖
```
cnn-embedder.js
  ↑ imports: WASM from pkg/ruvector-attention/
  ↑ used by: main.js (visualCnn, csiCnn)
  ↑ provides: embeddings to fusion-engine.js
```

## 风险、边界与改进建议

### 已知风险

1. **WASM 加载失败回退**
   - 若 WASM 加载失败，回退到 JS 实现性能显著下降
   - 网络问题或 CORS 限制可能导致 WASM 加载失败
   - 建议添加加载超时和重试机制

2. **内存泄漏风险**
   - WASM 模块引用长期持有，页面卸载时未显式释放
   - 大型 Float32Array 频繁创建，GC 压力较大
   - 建议实现对象池复用缓冲区

3. **数值稳定性**
   - Softmax 计算使用 log-energy 防止溢出，但极端值仍可能不稳定
   - BatchNorm 在单样本情况下退化为零（代码中已跳过）

4. **浏览器兼容性**
   - 依赖 ES6 动态导入 (`import()`)
   - WASM 需要支持 WebAssembly 的浏览器
   - 旧版浏览器完全无法运行

### 边界条件

| 场景 | 行为 |
|------|------|
| WASM 加载失败 | 回退到 JS 实现，性能降低 |
| 输入尺寸不匹配 | 自动缩放至 56x56 |
| 单样本 BatchNorm | 跳过归一化，避免输出为零 |
| 空输入 | 返回零向量或抛出异常 |
| 嵌入维度不匹配 | 循环使用维度索引 |

### 改进建议

1. **性能优化**
   - 使用 WebGL 加速卷积运算
   - 实现 Web Worker 并行处理 Video/CSI 双路
   - 使用 SharedArrayBuffer 减少数据拷贝

2. **内存管理**
   - 实现 Float32Array 对象池
   - 添加 `dispose()` 方法显式释放 WASM 资源
   - 使用 WeakRef 管理 WASM 实例

3. **功能扩展**
   - 支持批量推理（batch inference）
   - 添加模型量化支持（INT8/FP16）
   - 实现动态输入尺寸适配

4. **可观测性**
   - 添加详细性能指标（每阶段耗时）
   - 实现注意力权重可视化
   - 添加嵌入空间分布监控

5. **代码质量**
   - 添加完整的 TypeScript 类型定义
   - 实现单元测试（使用 wasm-mock）
   - 添加详细的 JSDoc 注释
