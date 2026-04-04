# wiflow-model.js 研究文档

## 场景与职责

`wiflow-model.js` 是 ADR-072 (WiFlow Pose Estimation Architecture) 的核心实现，提供纯 JavaScript 的 WiFi-based 人体姿态估计神经网络。该实现基于 arXiv:2602.08661 论文的 WiFlow 架构，针对 ESP32-S3 单 TX/RX 部署场景进行了适配。

**核心职责**:
1. **CSI-to-Pose 推理**: 将 128 子载波 × 20 时间步的 CSI 幅度数据转换为 17 个 COCO 关键点坐标
2. **训练支持**: 提供前向传播、损失计算（SmoothL1 + Bone Constraint）、梯度计算
3. **模型导出**: 支持 SafeTensors、JSON、量化格式（INT8/INT4/INT2）导出
4. **性能评估**: FLOPs 估算、参数量统计、PCK 指标计算

**应用场景**:
- `scripts/train-wiflow.js`: 训练管道主模型
- `scripts/benchmark-wiflow.js`: 性能基准测试
- 浏览器/Node.js 环境下的推理服务

## 功能点目的

### 1. 四阶段架构

```
CSI Amplitude [128, 20]
    ↓
Stage 1: TCN (Temporal ConvNet)
    - 4 个扩张因果卷积块 (dilation=1,2,4,8)
    - 通道: 128 → 256 → 192 → 128 → 128
    - 输出: [128 channels, 20 time]
    ↓
Stage 2: Asymmetric Conv Encoder
    - 4 个非对称卷积块 (1×3, stride=2)
    - 通道: 1 → 32 → 64 → 128 → 256
    - 空间: 128 → 64 → 32 → 16 → 8
    - 输出: [256 channels, 8 height, 20 width]
    ↓
Stage 3: Axial Self-Attention
    - Width Attention (时间轴): 8 heads
    - Height Attention (特征轴): 8 heads
    - 复杂度: O(H²W + HW²) 而非 O(H²W²)
    - 输出: [256, 8, 20]
    ↓
Decoder: Adaptive Avg Pool + Linear
    - Pool: [256, 8, 20] → [2048]
    - Linear: 2048 → 34 (17 keypoints × 2)
    - Activation: Sigmoid → [0, 1]
    ↓
17 COCO Keypoints [x, y]
```

### 2. 关键特性

| 特性 | 实现 | 目的 |
|-----|------|------|
| 纯 JS 实现 | Float32Array | 无 PyTorch/TF 依赖，浏览器兼容 |
| Kaiming 初始化 | `initKaiming()` | ReLU 层稳定训练 |
| Xavier 初始化 | `initXavier()` | Attention 层稳定训练 |
| 确定性 PRNG | xorshift32 | 可复现实验 |
| 批归一化 | `BatchNorm1d` | 训练稳定性 |
| 残差连接 | `TCNBlock`, `AsymmetricConvBlock` | 梯度流动 |

### 3. 损失函数

```
L = L_H + 0.2 × L_B

L_H = SmoothL1(predicted, target, beta=0.1)
    = { 0.5 × (diff)² / beta    if |diff| < beta
      { |diff| - 0.5 × beta     otherwise

L_B = (1/14) × Σ_b (bone_length_b - prior_b)²
```

14 个骨骼连接约束确保解剖学合理性。

## 具体技术实现

### 1. 张量工具函数 (行 44-123)

```javascript
// Kaiming He 初始化 (fan_in)
function initKaiming(fanIn, fanOut, rng) {
  const std = Math.sqrt(2.0 / fanIn);
  const gauss = gaussianRng(rng);
  const arr = new Float32Array(fanIn * fanOut);
  for (let i = 0; i < arr.length; i++) arr[i] = gauss() * std;
  return arr;
}

// ReLU 原地激活
function relu(arr) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] < 0) arr[i] = 0;
  }
  return arr;
}

// Softmax (数值稳定)
function softmax(arr, offset, length) {
  let maxVal = -Infinity;
  for (let i = offset; i < offset + length; i++) {
    if (arr[i] > maxVal) maxVal = arr[i];
  }
  let sum = 0;
  for (let i = offset; i < offset + length; i++) {
    arr[i] = Math.exp(arr[i] - maxVal);
    sum += arr[i];
  }
  if (sum > 0) {
    for (let i = offset; i < offset + length; i++) arr[i] /= sum;
  }
}

// SmoothL1 (Huber) 损失
function smoothL1(predicted, target, beta) {
  beta = beta || 0.1;
  let loss = 0;
  const n = Math.min(predicted.length, target.length);
  for (let i = 0; i < n; i++) {
    const diff = Math.abs(predicted[i] - target[i]);
    if (diff < beta) {
      loss += 0.5 * diff * diff / beta;
    } else {
      loss += diff - 0.5 * beta;
    }
  }
  return loss / n;
}
```

### 2. 1D 卷积实现 (行 126-216)

```javascript
class Conv1d {
  constructor(inCh, outCh, kernel, opts = {}) {
    this.inCh = inCh;
    this.outCh = outCh;
    this.kernel = kernel;
    this.dilation = opts.dilation || 1;
    this.stride = opts.stride || 1;
    this.causal = opts.causal !== undefined ? opts.causal : false;
    
    // 权重: [outCh, inCh, kernel]
    this.weight = initKaiming(inCh * kernel, outCh, rng);
    this.bias = this.hasBias ? new Float32Array(outCh) : null;
  }

  forward(input, T) {
    const effectiveK = this.kernel + (this.kernel - 1) * (this.dilation - 1);
    
    // 因果填充: 只填充左侧
    if (this.causal) {
      padLeft = effectiveK - 1;
      padRight = 0;
    }
    
    // 卷积计算: 三重循环 (outCh × T_out × inCh × kernel)
    for (let oc = 0; oc < this.outCh; oc++) {
      for (let t = 0; t < T_out; t++) {
        let sum = this.hasBias ? this.bias[oc] : 0;
        for (let ic = 0; ic < this.inCh; ic++) {
          for (let k = 0; k < this.kernel; k++) {
            const tIdx = tStart + k * this.dilation;
            const wIdx = oc * (this.inCh * this.kernel) + ic * this.kernel + k;
            sum += this.weight[wIdx] * padded[ic * T_padded + tIdx];
          }
        }
        output[oc * T_out + t] = sum;
      }
    }
  }
}
```

### 3. TCN 块实现 (行 291-378)

```javascript
class TCNBlock {
  constructor(inCh, outCh, kernel, dilation, seed) {
    // 扩张因果卷积
    this.conv = new Conv1d(inCh, outCh, kernel, {
      dilation, causal: true, seed
    });
    this.bn = new BatchNorm1d(outCh);
    
    // 1×1 残差投影（通道不匹配时）
    if (inCh !== outCh) {
      this.residual = new Conv1d(inCh, outCh, 1, { seed });
    }
  }

  forward(input, T) {
    const { output: convOut, T_out } = this.conv.forward(input, T);
    const bnOut = this.bn.forward(convOut, T_out);
    relu(bnOut);
    
    // 残差连接
    for (let c = 0; c < outCh; c++) {
      for (let t = 0; t < T_out; t++) {
        bnOut[c * T_out + t] += res[c * T_out + t] || 0;
      }
    }
    return { output: bnOut, T_out };
  }
}

class TemporalConvNet {
  constructor(inputCh, seed) {
    this.blocks = [
      new TCNBlock(inputCh, 256, 7, 1, seed),    // dilation=1
      new TCNBlock(256, 192, 7, 2, seed + 100),  // dilation=2
      new TCNBlock(192, 128, 7, 4, seed + 200),  // dilation=4
      new TCNBlock(128, 128, 7, 8, seed + 300),  // dilation=8
    ];
  }
}
```

### 4. 轴向注意力实现 (行 545-755)

```javascript
class AxialAttention {
  constructor(channels, numHeads, axis, seed) {
    this.channels = channels;
    this.numHeads = numHeads;
    this.headDim = Math.floor(channels / numHeads);
    this.axis = axis; // 'width' 或 'height'
    
    // Q, K, V, O 投影矩阵
    this.Wq = initXavier(channels, channels, rng);
    this.Wk = initXavier(channels, channels, createRng(seed + 1));
    this.Wv = initXavier(channels, channels, createRng(seed + 2));
    this.Wo = initXavier(channels, channels, createRng(seed + 3));
    
    // 可学习位置编码
    this.maxLen = 128;
    this.posEnc = new Float32Array(this.maxLen * channels);
  }

  _multiheadAttention(Q, K, V, N) {
    const scale = 1.0 / Math.sqrt(this.headDim);
    
    // 计算注意力分数: [N, N]
    for (let i = 0; i < N; i++) {
      for (let j = 0; j < N; j++) {
        let dot = 0;
        for (let d = 0; d < this.headDim; d++) {
          dot += Q[i * C + dOff + d] * K[j * C + dOff + d];
        }
        scores[i * N + j] = dot * scale;
      }
      softmax(scores, i * N, N);
    }
    
    // 应用注意力到 V
    for (let i = 0; i < N; i++) {
      for (let d = 0; d < this.headDim; d++) {
        let sum = 0;
        for (let j = 0; j < N; j++) {
          sum += scores[i * N + j] * V[j * C + dOff + d];
        }
        output[i * C + dOff + d] = sum;
      }
    }
  }
}
```

### 5. 姿态解码器 (行 757-860)

```javascript
class PoseDecoder {
  constructor(inFeatures, numKeypoints, seed) {
    this.inFeatures = inFeatures;      // 2048 (256×8)
    this.numKeypoints = numKeypoints;  // 17
    this.outDim = numKeypoints * 2;    // 34
    
    this.weight = initXavier(inFeatures, this.outDim, rng);
    this.bias = new Float32Array(this.outDim);
    
    // 偏置初始化为中心点 (0.5, 0.5)
    for (let k = 0; k < this.numKeypoints; k++) {
      this.bias[k * 2] = 0.5;     // x
      this.bias[k * 2 + 1] = 0.5; // y
    }
  }

  forward(input, channels, H, W) {
    // 自适应平均池化: [channels, H, W] → [channels, H]
    const pooled = new Float32Array(channels * H);
    for (let c = 0; c < channels; c++) {
      for (let h = 0; h < H; h++) {
        let sum = 0;
        for (let w = 0; w < W; w++) sum += input[c * H * W + h * W + w];
        pooled[c * H + h] = sum / W;
      }
    }
    
    // 线性投影 + Sigmoid
    for (let j = 0; j < this.outDim; j++) {
      let sum = this.bias[j];
      for (let i = 0; i < useDim; i++) {
        sum += pooled[i] * this.weight[i * this.outDim + j];
      }
      out[j] = 1.0 / (1.0 + Math.exp(-sum));
    }
  }
}
```

### 6. 损失计算 (行 982-1050)

```javascript
computeLoss(predicted, target, boneConstraints) {
  // L_H: SmoothL1 损失
  const lH = smoothL1(predicted, target, 0.1);
  
  // L_B: 骨骼长度约束
  let lB = 0;
  if (boneConstraints) {
    for (let b = 0; b < BONE_CONNECTIONS.length; b++) {
      const [i, j] = BONE_CONNECTIONS[b];
      const prior = BONE_LENGTH_PRIORS[b];
      
      const dx = predicted[i * 2] - predicted[j * 2];
      const dy = predicted[i * 2 + 1] - predicted[j * 2 + 1];
      const boneLen = Math.sqrt(dx * dx + dy * dy);
      
      const deviation = boneLen - prior;
      lB += deviation * deviation;
    }
    lB /= BONE_CONNECTIONS.length;
  }
  
  return { total: lH + 0.2 * lB, smoothL1: lH, boneLoss: lB };
}
```

### 7. 模型导出 (行 1099-1267)

```javascript
// 导出为扁平权重数组
getAllWeights() {
  const arrays = [];
  // 收集 TCN、Spatial、Attention、Decoder 的所有权重
  // 扁平化为 Float32Array
}

// 导出为命名张量映射 (SafeTensors 格式)
toTensorMap() {
  const tensors = new Map();
  // TCN: tcn.block{i}.conv.weight, tcn.block{i}.bn.gamma, ...
  // Spatial: spatial.block{i}.weight, ...
  // Attention: axial.{width|height}.Wq, Wk, Wv, Wo, ...
  // Decoder: decoder.weight, decoder.bias
  return tensors;
}

// 从张量映射加载
fromTensorMap(tensors) {
  // 按名称匹配并复制权重
}
```

## 关键代码路径与文件引用

### 调用方
- `scripts/train-wiflow.js` (行 580-587): 模型初始化
  ```javascript
  const model = new WiFlowModel({
    inputChannels: targetSc,
    timeSteps: CONFIG.timeSteps,
    numKeypoints: 17,
    numHeads: 8,
    seed: CONFIG.seed,
  });
  ```
- `scripts/benchmark-wiflow.js` (行 80-86): 基准测试

### 被调用方/依赖
- `vendor/ruvector/npm/packages/ruvllm/src/contrastive.js`: 对比学习训练器
- `vendor/ruvector/npm/packages/ruvllm/src/training.js`: 训练管道
- `vendor/ruvector/npm/packages/ruvllm/src/lora.js`: LoRA 适配器
- `vendor/ruvector/npm/packages/ruvllm/src/export.js`: 模型导出

### 常量定义
```javascript
const COCO_KEYPOINTS = [
  'nose', 'left_eye', 'right_eye', 'left_ear', 'right_ear',
  'left_shoulder', 'right_shoulder', 'left_elbow', 'right_elbow',
  'left_wrist', 'right_wrist', 'left_hip', 'right_hip',
  'left_knee', 'right_knee', 'left_ankle', 'right_ankle',
];

const BONE_CONNECTIONS = [
  [0, 1], [0, 2],         // nose -> eyes
  [1, 3], [2, 4],         // eyes -> ears
  [5, 7], [7, 9],         // left arm
  [6, 8], [8, 10],        // right arm
  [5, 11], [6, 12],       // torso
  [11, 13], [13, 15],     // left leg
  [12, 14], [14, 16],     // right leg
  [5, 6],                 // shoulder width
];
```

## 依赖与外部交互

### 外部依赖
1. **Node.js**: fs、path、util (parseArgs)
2. **ruvllm**: ContrastiveTrainer、TrainingPipeline、LoraManager、ModelExporter
3. **无 ML 框架**: 无 PyTorch、TensorFlow、ONNX Runtime 依赖

### 数据流
```
CSI JSONL (raw_csi)
    ↓
parseIqHex() → extractAmplitude()
    ↓
createWindows() → normalizeAmplitude()
    ↓
WiFlowModel.forward()
    ├── TCN (4 blocks)
    ├── AsymmetricConv (4 blocks)
    ├── AxialAttention (width + height)
    └── PoseDecoder
        ↓
17×2 keypoints [0,1]
```

### 性能指标

| 指标 | 值 | 备注 |
|-----|-----|------|
| 总参数量 | ~1.8M | 适配单链路 |
| FP32 大小 | ~7.2 MB | 原始 |
| INT8 大小 | ~1.8 MB | 量化后 |
| TCN 占比 | 54% | 969K 参数 |
| Attention 占比 | 33% | 592K 参数 |
| FLOPs | ~200M | 单前向 |

## 风险、边界与改进建议

### 风险
1. **性能瓶颈**: 纯 JS 实现比原生/C++ 慢 10-100 倍，不适合实时推理
2. **数值精度**: Float32 在某些边缘情况下精度不足
3. **内存碎片**: 大量小 Float32Array 分配可能导致 GC 压力
4. **单线程**: 无 Worker/多线程支持，阻塞主线程

### 边界条件
- **输入尺寸**: 固定 128×20，其他尺寸需预处理
- **批大小**: 内存限制，大 batch 可能 OOM
- **关键点数**: 硬编码 17 (COCO)，不支持其他骨架格式
- **浏览器兼容**: IE11 不支持 Float32Array 部分方法

### 改进建议
1. **WebAssembly**: 将核心计算（卷积、注意力）移至 WASM
2. **WebGL/WebGPU**: 利用 GPU 加速矩阵运算
3. **模型剪枝**: 基于注意力权重的结构化剪枝
4. **动态量化**: 运行时 INT8 量化，减少内存占用
5. **流式处理**: 支持滑动窗口流式推理
6. **多骨架支持**: 抽象关键点定义，支持 MPII、OpenPose 等格式

### 代码优化
```javascript
// 当前：三重嵌套循环卷积
// 优化：im2col + 矩阵乘法（利用 BLAS）

// 当前：每次 forward 创建新数组
// 优化：使用张量池复用内存

// 当前：逐元素循环
// 优化：使用 TypedArray 批量操作
```
