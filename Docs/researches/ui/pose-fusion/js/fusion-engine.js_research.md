# fusion-engine.js 研究报告

## 场景与职责

`FusionEngine` 是 RuView 双模态姿态估计系统的核心融合模块，负责将视觉 (Video) 和 WiFi (CSI) 两种模态的嵌入向量进行动态融合。该模块实现了基于置信度的注意力加权融合机制，支持三种工作模式：双模态融合、仅视频、仅 CSI。

核心职责：
- 双模态嵌入向量的动态融合
- 基于信号质量的置信度计算与平滑
- 嵌入历史记录与可视化投影
- 跨模态相似度计算

## 功能点目的

### 1. 动态置信度计算
根据输入信号质量动态评估各模态的可靠性。

**视频置信度因素：**
- 亮度质量 (videoBrightness): 低亮度降低置信度
- 运动检测 (videoMotion): 检测到运动提升置信度
- 权重分配: 亮度 70%，运动 30%

**CSI 置信度因素：**
- 信噪比 (csiSnr): 25dB 为满置信度
- 连接状态 (csiActive): 未连接时置信度为 0

**融合置信度：**
- 使用平方和开方计算: `sqrt(vc² + cc²)`
- 体现融合优于单模态的假设

### 2. 注意力加权融合
实现可学习的注意力权重机制，动态调整各维度的重要性。

**融合公式：**
```
alpha[i] = attnWeights[i] × videoWeight + (1 - attnWeights[i]) × (1 - videoWeight)
fused[i] = alpha[i] × videoEmb[i] + (1 - alpha[i]) × csiEmb[i]
```

**权重平滑：**
- 使用指数移动平均 (EMA) 平滑置信度变化
- 平滑系数: 0.85（保留 85% 历史值）

### 3. 嵌入空间可视化
将高维嵌入投影到 2D 平面，支持实时轨迹可视化。

**投影方法：**
- 稀疏随机投影：选取 8 个维度进行线性组合
- 固定系数避免随机性导致的闪烁
- 支持不同嵌入长度（自动适应）

## 具体技术实现

### 关键数据结构

```javascript
// 融合引擎状态
{
  embeddingDim: 128,           // 嵌入维度
  wasmModule: object,          // WASM 模块引用
  
  // 可学习参数
  attentionWeights: Float32Array(128),  // 各维度注意力权重，初始 0.5
  
  // 置信度状态
  videoConfidence: 1.0,        // 视频置信度 [0,1]
  csiConfidence: 0.0,          // CSI 置信度 [0,1]
  fusedConfidence: 0.5,        // 融合置信度 [0,1]
  _smoothAlpha: 0.85,          // 平滑系数
  
  // 历史记录（用于可视化）
  recentVideoEmbeddings: Array<Float32Array>,
  recentCsiEmbeddings: Array<Float32Array>,
  recentFusedEmbeddings: Array<Float32Array>,
  maxHistory: 50               // 最大历史长度
}
```

### 关键流程

**置信度更新流程 (updateConfidence):**
```
输入: videoBrightness, videoMotion, csiSnr, csiActive
  ↓
计算视频原始置信度:
  vc = (min(1, brightness × 1.5) × 0.7 + min(1, motion × 3) × 0.3) if brightness > 0.05 else 0
  ↓
计算 CSI 原始置信度:
  cc = min(1, snr / 25) if csiActive else 0
  ↓
EMA 平滑:
  videoConfidence = 0.85 × old + 0.15 × vc
  csiConfidence = 0.85 × old + 0.15 × cc
  ↓
计算融合置信度:
  fusedConfidence = min(1, sqrt(vc² + cc²))
```

**融合流程 (fuse):**
```
输入: videoEmb, csiEmb, mode
  ↓
模式判断:
  ├─ 'video' 或 csiEmb 为 null → 返回 videoEmb
  ├─ 'csi' 或 videoEmb 为 null → 返回 csiEmb
  └─ 'dual' → 继续融合
       ↓
    计算视频权重:
      videoWeight = videoConfidence / (videoConfidence + csiConfidence)
       ↓
    逐维度融合:
      for i in 0..dim:
        alpha = attnWeights[i] × videoWeight + (1 - attnWeights[i]) × (1 - videoWeight)
        fused[i] = alpha × videoEmb[i] + (1 - alpha) × csiEmb[i]
       ↓
    L2 归一化 (WASM 优先)
       ↓
    记录到历史缓冲区
```

**2D 投影流程 (getEmbeddingPoints):**
```
输入: embedding (Float32Array)
  ↓
稀疏投影计算:
  x = emb[0] × 3.2 - emb[3] × 2.8 + emb[7] × 2.1 - emb[12] × 1.9
      + (dim>30 ? emb[29] × 1.5 - emb[31] × 1.3 : 0)
      + (dim>60 ? emb[55] × 1.1 - emb[60] × 0.9 : 0)
  
  y = emb[1] × 3.0 - emb[5] × 2.5 + emb[9] × 2.3 - emb[15] × 1.7
      + (dim>40 ? emb[37] × 1.4 - emb[42] × 1.2 : 0)
      + (dim>80 ? emb[73] × 1.0 - emb[80] × 0.8 : 0)
  ↓
返回 [x, y]
```

### 核心算法

**指数移动平均 (EMA):**
```javascript
newValue = alpha × oldValue + (1 - alpha) × currentValue
// alpha = 0.85 表示保留 85% 历史值，15% 新值
```

**注意力加权融合：**
```javascript
// 视频权重基于置信度比例
const totalConf = videoConfidence + csiConfidence;
const videoWeight = totalConf > 0 ? videoConfidence / totalConf : 0.5;

// 逐维度融合
for (let i = 0; i < dim; i++) {
  // alpha 混合：结合可学习权重和模态置信度
  const alpha = attentionWeights[i] * videoWeight + 
                (1 - attentionWeights[i]) * (1 - videoWeight);
  fused[i] = alpha * videoEmb[i] + (1 - alpha) * csiEmb[i];
}
```

**余弦相似度计算：**
```javascript
cosineSim(a, b) = dot(a, b) / (norm(a) × norm(b))

// WASM 优先实现
if (wasmModule) {
  return wasmModule.cosine_similarity(v, c);
}

// JS 回退实现
let dot = 0, na = 0, nb = 0;
for (let i = 0; i < v.length; i++) {
  dot += v[i] * c[i];
  na += v[i] * v[i];
  nb += c[i] * c[i];
}
return dot / (Math.sqrt(na) * Math.sqrt(nb));
```

**L2 归一化：**
```javascript
_jsNormalize(vec) {
  let norm = 0;
  for (let i = 0; i < vec.length; i++) norm += vec[i] * vec[i];
  norm = Math.sqrt(norm);
  if (norm > 1e-8) for (let i = 0; i < vec.length; i++) vec[i] /= norm;
}
```

## 关键代码路径与文件引用

### 调用关系
**被调用方：**
- `main.js` 主循环每帧调用：
  - `fusionEngine.updateConfidence(...)` - 更新置信度
  - `fusionEngine.fuse(videoEmb, csiEmb, mode)` - 融合嵌入
  - `fusionEngine.getEmbeddingPoints()` - 获取可视化点
  - `fusionEngine.getCrossModalSimilarity()` - 获取相似度

**WASM 依赖：**
- 通过 `setWasmModule()` 注入 WASM 模块
- 使用 `wasmModule.normalize()` 和 `cosine_similarity()`

### 配置参数
```javascript
{
  embeddingDim: 128,    // 嵌入维度
  wasmModule: null      // 可选 WASM 模块
}
```

### 初始化状态
```javascript
// 可学习注意力权重（初始平衡）
attentionWeights = Float32Array(128).fill(0.5);

// 置信度初始值
videoConfidence = 1.0;   // 视频初始高置信度
csiConfidence = 0.0;     // CSI 初始低置信度
fusedConfidence = 0.5;   // 融合初始中等置信度
```

## 依赖与外部交互

### WASM 模块接口
```javascript
// 使用的 WASM 方法
{
  normalize(Float32Array): void,      // L2 归一化
  cosine_similarity(a, b): number     // 余弦相似度
}
```

### 模块间依赖
```
fusion-engine.js
  ↑ receives: videoEmb from cnn-embedder.js (visualCnn)
  ↑ receives: csiEmb from cnn-embedder.js (csiCnn)
  ↑ receives: wasmModule from main.js (via setWasmModule)
  ↑ provides: fusedEmb to pose-decoder.js
  ↑ provides: embeddingPoints to canvas-renderer.js
```

### 数据流
```
Video Frame → visualCnn.extract() → videoEmb ─┐
                                              ├──→ fusionEngine.fuse() → fusedEmb
CSI Frame → csiCnn.extract() → csiEmb ────────┘
                                              ↓
                    confidence ← updateConfidence()
                                              ↓
                                    embeddingPoints → canvas-renderer
```

## 风险、边界与改进建议

### 已知风险

1. **注意力权重未训练**
   - 当前注意力权重初始化为固定值 0.5，未经过训练
   - 实际融合效果可能不如预期
   - 建议添加在线学习或预训练权重

2. **置信度计算简单**
   - 仅基于亮度和 SNR，未考虑更多质量因素
   - 视频运动检测可能被噪声触发
   - 建议添加更多特征（如模糊度、遮挡检测）

3. **WASM 依赖可选**
   - 归一化和相似度计算依赖 WASM，但为可选
   - JS 回退实现性能较低
   - 建议明确 WASM 为必需依赖

4. **历史记录内存占用**
   - 保留 50 帧历史，每帧 128 维 Float32
   - 内存占用: 50 × 128 × 4 × 3 ≈ 76KB
   - 长期运行可能累积内存压力

### 边界条件

| 场景 | 行为 |
|------|------|
| videoEmb 为 null | 返回 csiEmb 或零向量 |
| csiEmb 为 null | 返回 videoEmb 或零向量 |
| 两者都为 null | 返回零填充向量 |
| 嵌入维度不匹配 | 按最小维度处理，无错误提示 |
| WASM 未加载 | 使用 JS 实现回退 |
| 置信度全为零 | 视频权重默认为 0.5 |

### 改进建议

1. **注意力机制优化**
   - 实现在线学习更新注意力权重
   - 添加基于梯度的权重优化
   - 支持预训练权重加载

2. **置信度模型改进**
   - 添加视频模糊度检测
   - 实现 CSI 多径干扰检测
   - 使用机器学习预测融合权重

3. **多模态扩展**
   - 支持更多传感器模态（雷达、LiDAR）
   - 实现自适应模态选择
   - 添加模态缺失补偿机制

4. **性能优化**
   - 使用 SIMD 优化向量运算
   - 实现 Web Worker 并行融合
   - 使用 SharedArrayBuffer 零拷贝

5. **可解释性**
   - 添加注意力权重可视化
   - 实现融合决策日志
   - 支持融合过程回放分析
