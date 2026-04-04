# 研究报告: scripts/benchmark-ruvllm.js

## 场景与职责

`benchmark-ruvllm.js` 是 WiFi-DensePose 项目的 ruvllm CSI 模型综合基准测试工具，实现 **ADR-071: ruvllm Training Pipeline** 的性能评估。该脚本对训练好的 ruvllm CSI 模型进行多维度性能评估，包括推理延迟、吞吐量、内存使用、量化效果和嵌入质量。

该工具主要用于：
1. **模型性能评估**: 测量推理延迟和吞吐量
2. **量化效果分析**: 评估 2/4/8-bit 量化的压缩率和质量损失
3. **嵌入质量验证**: 通过对比学习指标验证嵌入空间质量
4. **任务头精度**: 评估存在检测等下游任务的准确性
5. **框架对比**: 与 PyTorch、ONNX Runtime、TensorFlow Lite 进行性能对比

## 功能点目的

### 1. 推理延迟基准测试
- **Warmup**: 100 次预热迭代
- **单样本延迟**: 测量单次推理的延迟分布
- **统计指标**: 均值、标准差、P50、P95、P99
- **吞吐量**: 每秒嵌入数

### 2. 批量吞吐量测试
- 测试不同 batch size（1, 8, 32, 64）的吞吐量
- 评估批处理对性能的提升
- 帮助确定最优 batch size

### 3. 量化内存分析
- **FP32 基线**: 全精度模型大小
- **8-bit 量化**: 4x 压缩
- **4-bit 量化**: 8x 压缩（半字节打包）
- **2-bit 量化**: 16x 压缩（每字节 4 个权重）
- **质量损失**: 通过余弦相似度测量量化影响

### 4. 嵌入质量评估
- **正样本对**: 时间间隔 < 1s 的同节点样本
- **负样本对**: 时间间隔 > 10s 的样本
- **跨节点正样本**: 不同节点同时采集的样本
- **分离边界**: 正负样本对的余弦相似度差异

### 5. 存在检测精度
- **二分类评估**: 准确率、精确率、召回率、F1
- **混淆矩阵**: TP、FP、TN、FN
- **阈值**: presence_score > 0.3 为正样本

### 6. 框架对比
提供与主流框架的估算对比：
- PyTorch（估算 3x 慢）
- ONNX Runtime（估算 1.5x 慢）
- TensorFlow Lite（估算 2x 慢）

## 具体技术实现

### 核心架构组件

```javascript
// CsiEncoder: CSI 特征编码器
class CsiEncoder {
  constructor(inputDim, hiddenDim, outputDim, seed = 42) {
    this.inputDim = inputDim;      // 输入维度 (默认 8)
    this.hiddenDim = hiddenDim;    // 隐藏层维度 (默认 64)
    this.outputDim = outputDim;    // 输出嵌入维度 (默认 128)
    
    // 权重初始化 (Xavier)
    this.w1 = this._initXavier(inputDim, hiddenDim, rng);
    this.b1 = new Float64Array(hiddenDim);
    this.w2 = this._initXavier(hiddenDim, outputDim, rng);
    this.b2 = new Float64Array(outputDim);
    
    // 批归一化参数
    this.bn1_gamma = new Float64Array(hiddenDim).fill(1.0);
    this.bn1_beta = new Float64Array(hiddenDim);
    this.bn1_runMean = new Float64Array(hiddenDim);
    this.bn1_runVar = new Float64Array(hiddenDim).fill(1.0);
    // ... bn2 类似
  }
  
  encode(input) {
    // 前向传播: Linear -> BN -> ReLU -> Linear -> BN -> L2 Normalize
  }
}

// PresenceHead: 存在检测头
class PresenceHead {
  constructor(inputDim, seed = 123) {
    this.weights = new Float64Array(inputDim);
    this.bias = 0;
  }
  
  forward(embedding) {
    // 线性 + Sigmoid
    return 1.0 / (1.0 + Math.exp(-z));
  }
}
```

### 量化实现

```javascript
// 权重量化 (支持 2/4/8-bit)
function quantizeWeights(weights, bits) {
  const maxVal = 2 ** bits - 1;
  
  // 计算 min/max 确定量化范围
  let wMin = Infinity, wMax = -Infinity;
  for (let i = 0; i < weights.length; i++) {
    if (weights[i] < wMin) wMin = weights[i];
    if (weights[i] > wMax) wMax = weights[i];
  }
  
  const range = wMax - wMin || 1e-10;
  const scale = range / maxVal;
  const zeroPoint = Math.round(-wMin / scale);
  
  // 量化到整数
  const qValues = new Uint8Array(weights.length);
  for (let i = 0; i < weights.length; i++) {
    let q = Math.round((weights[i] - wMin) / scale);
    qValues[i] = Math.max(0, Math.min(maxVal, q));
  }
  
  // 位打包
  let packed;
  if (bits === 8) {
    packed = new Uint8Array(weights.length);
    for (let i = 0; i < weights.length; i++) packed[i] = qValues[i];
  } else if (bits === 4) {
    // 每字节 2 个 4-bit 值
    packed = new Uint8Array(Math.ceil(weights.length / 2));
    for (let i = 0; i < weights.length; i += 2) {
      const hi = qValues[i] & 0x0F;
      const lo = (i + 1 < weights.length) ? (qValues[i + 1] & 0x0F) : 0;
      packed[i >> 1] = (hi << 4) | lo;
    }
  } else if (bits === 2) {
    // 每字节 4 个 2-bit 值
    packed = new Uint8Array(Math.ceil(weights.length / 4));
    for (let i = 0; i < weights.length; i += 4) {
      let byte = 0;
      for (let k = 0; k < 4; k++) {
        const val = (i + k < weights.length) ? (qValues[i + k] & 0x03) : 0;
        byte |= val << (6 - k * 2);
      }
      packed[Math.floor(i / 4)] = byte;
    }
  }
  
  return { quantized: packed, scale, zeroPoint, bits, numWeights: weights.length };
}

// 反量化
function dequantizeWeights(packed, scale, zeroPoint, bits, numWeights) {
  const result = new Float32Array(numWeights);
  if (bits === 8) {
    for (let i = 0; i < numWeights; i++) result[i] = (packed[i] - zeroPoint) * scale;
  } else if (bits === 4) {
    for (let i = 0; i < numWeights; i++) {
      const byteIdx = i >> 1;
      const nibble = (i % 2 === 0) ? (packed[byteIdx] >> 4) & 0x0F : packed[byteIdx] & 0x0F;
      result[i] = (nibble - zeroPoint) * scale;
    }
  } else if (bits === 2) {
    for (let i = 0; i < numWeights; i++) {
      const byteIdx = Math.floor(i / 4);
      const shift = 6 - (i % 4) * 2;
      const val = (packed[byteIdx] >> shift) & 0x03;
      result[i] = (val - zeroPoint) * scale;
    }
  }
  return result;
}
```

### 余弦相似度

```javascript
// 来自 vendor/ruvector/npm/packages/ruvllm/src/contrastive.js
function cosineSimilarity(a, b) {
  let dot = 0, normA = 0, normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  return dot / (Math.sqrt(normA) * Math.sqrt(normB) + 1e-8);
}
```

### SafeTensors 加载

```javascript
// 从 SafeTensors 格式加载模型权重
const stBuffer = new Uint8Array(fs.readFileSync(safetensorsPath));
const reader = new SafeTensorsReader(stBuffer);

// 加载编码器权重
const w1 = reader.getTensor('encoder.w1');
const b1 = reader.getTensor('encoder.b1');
const w2 = reader.getTensor('encoder.w2');
const b2 = reader.getTensor('encoder.b2');

// 加载批归一化参数
const bn1g = reader.getTensor('encoder.bn1_gamma');
const bn1b = reader.getTensor('encoder.bn1_beta');
// ...

// 加载 PresenceHead
const phW = reader.getTensor('presence_head.weights');
const phB = reader.getTensor('presence_head.bias');
```

### LoRA 适配器

```javascript
// 加载 LoRA 适配器
let adapter = new LoraAdapter({ rank: 4, alpha: 8, dropout: 0.0 }, embeddingDim, embeddingDim);
const loraDir = path.join(modelDir, 'lora');
if (fs.existsSync(loraDir)) {
  const loraFiles = fs.readdirSync(loraDir).filter(f => f.endsWith('.json'));
  if (loraFiles.length > 0) {
    adapter = LoraAdapter.fromJSON(fs.readFileSync(path.join(loraDir, loraFiles[0]), 'utf-8'));
  }
}

// 合并 LoRA 权重用于量化分析
const mergedWeights = adapter.merge();
```

### CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| --model | -m | - | 模型目录路径（必需） |
| --data | -d | - | CSI JSONL 文件路径（必需） |
| --samples | -n | 1000 | 测试样本数 |
| --warmup | - | 100 | 预热迭代次数 |
| --json | - | false | 输出 JSON 结果文件 |

## 关键代码路径与文件引用

### 入口点
```
benchmark-ruvllm.js:277-627 (main 函数)
```

### 模型加载
```
benchmark-ruvllm.js:280-370 (模型配置和权重加载)
benchmark-ruvllm.js:313-354 (SafeTensors 加载)
benchmark-ruvllm.js:357-369 (LoRA 适配器加载)
```

### 延迟测试
```
benchmark-ruvllm.js:391-423 (单样本延迟)
benchmark-ruvllm.js:426-444 (批量吞吐量)
```

### 量化分析
```
benchmark-ruvllm.js:447-486 (内存使用和量化质量)
benchmark-ruvllm.js:186-231 (quantizeWeights)
benchmark-ruvllm.js:233-254 (dequantizeWeights)
```

### 嵌入质量
```
benchmark-ruvllm.js:489-539 (时序对相似度)
benchmark-ruvllm.js:541-583 (存在检测精度)
```

### 依赖文件
```
vendor/ruvector/npm/packages/ruvllm/src/contrastive.js - 余弦相似度
vendor/ruvector/npm/packages/ruvllm/src/lora.js - LoRA 适配器
vendor/ruvector/npm/packages/ruvllm/src/export.js - SafeTensors 读取
```

### 相关 ADR
```
docs/adr/ADR-071-ruvllm-training-pipeline.md - 训练管道架构
```

## 依赖与外部交互

### 运行时依赖
- **Node.js**: 需要 `util.parseArgs` (Node.js 18+)
- **内置模块**: `fs`, `path`
- **外部模块** (从 vendor 加载):
  - `ruvllm/contrastive.js`: 余弦相似度计算
  - `ruvllm/lora.js`: LoRA 适配器
  - `ruvllm/export.js`: SafeTensors 格式解析

### 输入文件格式

1. **模型目录结构**:
   ```
   models/csi-ruvllm/
   ├── config.json          # 模型配置
   ├── model.json           # 模型架构
   ├── model.safetensors    # 权重文件
   ├── presence-head.json   # 存在检测头
   └── lora/                # LoRA 适配器
       └── adapter.json
   ```

2. **config.json**:
   ```json
   {
     "name": "csi-encoder",
     "version": "1.0",
     "architecture": "csi-encoder-8-64-128",
     "custom": {
       "inputDim": 8,
       "hiddenDim": 64,
       "embeddingDim": 128
     }
   }
   ```

3. **CSI JSONL**:
   ```json
   {"type": "feature", "timestamp": 1234567890, "node_id": 1, "features": [0.1, 0.2, ...]}
   {"type": "vitals", "timestamp": 1234567890, "node_id": 1, "presence_score": 0.8, ...}
   ```

### 输出格式

1. **控制台输出**:
   ```
   === WiFi-DensePose CSI Model Benchmark (ruvllm) ===
   --- Inference Latency ---
   --- Batch Throughput ---
   --- Memory Usage by Quantization Level ---
   --- Embedding Quality (Temporal Pairs) ---
   --- Task Head Accuracy (Presence Detection) ---
   --- Comparison Table: ruvllm vs Alternatives ---
   ```

2. **JSON 输出** (`benchmark-results.json`):
   ```json
   {
     "model": "csi-encoder",
     "timestamp": "2024-01-01T00:00:00Z",
     "latency": { "mean": 0.5, "std": 0.1, "p50": 0.48, "p95": 0.7, "p99": 0.9 },
     "throughput": { "embeddingsPerSec": 2000 },
     "quality": { "separationMargin": 0.35 },
     "accuracy": { "accuracy": 0.92, "precision": 0.89, "recall": 0.95 }
   }
   ```

### 调用方
- `scripts/mac-mini-train.sh` - 训练后自动执行
- 手动模型评估
- CI/CD 性能回归测试

## 风险、边界与改进建议

### 已知风险

1. **框架对比估算不准确**: PyTorch/ONNX/TFLite 的性能数据是基于 ruvllm 结果的估算，非实际测量
   - 建议: 添加实际运行对比或明确标注为估算

2. **量化质量测量简化**: 使用原始适配器输出作为参考，而非真实量化后推理
   - 实际部署时应使用真实量化模型

3. **时间对阈值固定**: 正负样本对的时间阈值硬编码（1s / 10s）
   - 建议: 作为 CLI 参数可配置

4. **Presence 阈值固定**: presence_score > 0.3 作为正样本
   - 建议: 支持 ROC 曲线分析确定最优阈值

### 边界条件

1. **最小样本数**: 需要足够样本进行统计（默认 1000）
2. **数据对齐**: features 和 vitals 需要按时间戳对齐
3. **单节点假设**: 嵌入质量测试假设数据来自同一环境
4. **内存限制**: 大量样本可能占用较多内存

### 改进建议

1. **ROC/AUC 分析**:
   ```javascript
   // 添加 ROC 曲线计算
   function computeROC(scores, labels) {
     const thresholds = [0.1, 0.2, ..., 0.9];
     const rocPoints = thresholds.map(t => ({
       fpr: computeFPR(scores, labels, t),
       tpr: computeTPR(scores, labels, t)
     }));
     const auc = computeAUC(rocPoints);
     return { rocPoints, auc };
   }
   ```

2. **校准曲线**:
   ```javascript
   // 检查概率校准
   function computeCalibrationCurve(predictions, labels, nBins = 10) {
     // 计算置信度分箱的准确率
   }
   ```

3. **多分类支持**:
   ```javascript
   // 支持多类分类评估（如活动识别）
   class MultiClassEvaluator {
     computeConfusionMatrix() { }
     computePerClassMetrics() { }
   }
   ```

4. **模型可解释性**:
   ```javascript
   // 特征重要性分析
   function computeFeatureImportance(encoder, testFeatures) {
     // 使用置换重要性或梯度分析
   }
   ```

5. **动态 batch size 搜索**:
   ```javascript
   // 自动搜索最优 batch size
   function findOptimalBatchSize(encoder, maxMemoryMB) {
     for (let bs = 1; bs <= 256; bs *= 2) {
       const memory = estimateMemoryUsage(bs);
       const throughput = measureThroughput(bs);
       // 选择吞吐量最高的可行 batch size
     }
   }
   ```

6. **并发测试**:
   ```javascript
   // 模拟多客户端并发请求
   async function benchmarkConcurrent(clients, requestsPerClient) {
     const promises = Array(clients).fill().map(() => 
       runClientRequests(requestsPerClient)
     );
     return Promise.all(promises);
   }
   ```

### 测试建议

1. 使用已知性能的参考模型验证测量准确性
2. 测试不同量化级别对精度的实际影响
3. 验证嵌入空间的线性可分性
4. 长时间运行测试检查内存泄漏
