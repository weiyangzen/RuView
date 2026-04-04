# 研究报告: scripts/benchmark-wiflow.js

## 场景与职责

`benchmark-wiflow.js` 是 WiFlow 姿态估计架构的综合基准测试工具，实现 **ADR-072: WiFlow Architecture**。该脚本对 WiFlow 模型进行全面的性能评估，包括前向传播延迟、参数量分析、FLOPs 估算、内存使用、量化效果和输出质量验证。

WiFlow 是基于 arXiv:2602.08661 论文的纯 JavaScript 实现，专为单 TX/RX ESP32 部署优化，包含四个阶段：
1. **TCN (Temporal Convolutional Network)**: 扩张因果卷积进行时序建模
2. **Asymmetric Convolution Encoder**: 子载波维度空间特征提取
3. **Axial Self-Attention**: 轴向自注意力机制
4. **Pose Decoder**: 自适应平均池化 + 线性投影到 17 个 COCO 关键点

该工具主要用于：
1. **架构验证**: 验证 WiFlow 实现与论文的一致性
2. **性能评估**: 测量在目标硬件上的推理性能
3. **内存规划**: 评估不同量化级别的内存需求
4. **输出质量**: 验证关键点输出的合理性和约束满足度
5. **架构对比**: 与简单 CsiEncoder 进行对比

## 功能点目的

### 1. 模型初始化与配置
- 支持自定义输入维度（子载波数、时间步）
- 可配置的注意力头数
- 随机种子控制（确保可复现性）
- 训练/推理模式切换

### 2. 参数量分析
- **分阶段统计**: TCN、Spatial Encoder、Axial Attention、Decoder 各自的参数量
- **占比分析**: 每个阶段占总参数的比例
- **与简单编码器对比**: 对比 WiFlow 与 CsiEncoder 的参数效率

### 3. FLOPs 估算
- **分阶段 FLOPs**: 每个计算阶段的浮点运算数
- **总计**: 单次前向传播的总 FLOPs
- **格式友好**: 自动转换为 K/M 单位

### 4. 内存使用分析
- **多精度支持**: FP32、FP16、INT8、INT4、INT2
- **大小计算**: 基于参数量的内存占用估算
- **单位转换**: 自动显示 KB/MB

### 5. 前向传播延迟测试
- **多 Batch Size**: 测试 1、4、8 的延迟
- **统计分布**: Mean、P50、P95、P99
- **吞吐量**: 每秒推理次数
- **Warmup**: 预热消除冷启动效应

### 6. 输出质量分析
- **范围检查**: 验证输出是否在 [0, 1] 范围内
- **骨骼约束**: 检查骨骼长度违反率
- **输出方差**: 验证模型对不同输入的区分能力
- **关键点分布**: 显示平均关键点位置

### 7. 架构对比
生成 WiFlow 与简单 CsiEncoder 的详细对比表格，包括：
- 参数量
- 输入维度
- 输出类型
- 时序/空间建模能力
- 注意力机制
- 骨骼约束
- 内存占用

## 具体技术实现

### 核心架构

```javascript
class WiFlowModel {
  constructor(config = {}) {
    this.inputChannels = config.inputChannels || 128;  // 子载波数
    this.timeSteps = config.timeSteps || 20;           // 时间步
    this.numKeypoints = config.numKeypoints || 17;     // COCO 关键点
    this.numHeads = config.numHeads || 8;              // 注意力头数
    
    // Stage 1: TCN (inputChannels -> 128 channels)
    this.tcn = new TemporalConvNet(this.inputChannels, this.seed);
    
    // Stage 2: Asymmetric Conv (128 -> 8 via stride-2)
    this.spatialEncoder = new AsymmetricConvEncoder(this.seed + 1000);
    
    // Stage 3: Axial Self-Attention on [256, 8, T]
    this.axialAttention = new AxialSelfAttention(256, this.numHeads, this.seed + 2000);
    
    // Stage 4: Decoder (256 * 8 = 2048 -> 17 * 2)
    this.decoder = new PoseDecoder(2048, this.numKeypoints, this.seed + 3000);
  }
}
```

### TCN (Temporal Convolutional Network)

```javascript
class TemporalConvNet {
  constructor(inputCh, seed) {
    // 4 个扩张块，扩张率 (1, 2, 4, 8)
    this.blocks = [
      new TCNBlock(inputCh, 256, 7, 1, seed),      // 扩张率 1
      new TCNBlock(256, 192, 7, 2, seed + 100),    // 扩张率 2
      new TCNBlock(192, 128, 7, 4, seed + 200),    // 扩张率 4
      new TCNBlock(128, 128, 7, 8, seed + 300),    // 扩张率 8
    ];
  }
}

class TCNBlock {
  constructor(inCh, outCh, kernel, dilation, seed) {
    // 扩张因果卷积 -> 批归一化 -> ReLU -> 残差连接
    this.conv = new Conv1d(inCh, outCh, kernel, {
      dilation,
      causal: true,  // 因果卷积（只看过去）
    });
    this.bn = new BatchNorm1d(outCh);
    
    // 1x1 残差投影（如果通道数不同）
    if (inCh !== outCh) {
      this.residual = new Conv1d(inCh, outCh, 1);
    }
  }
}
```

### 不对称卷积编码器

```javascript
class AsymmetricConvEncoder {
  constructor(seed) {
    // 4 个块，通道递进: 1 -> 32 -> 64 -> 128 -> 256
    // 空间下采样: 128 -> 64 -> 32 -> 16 -> 8 (stride=2)
    this.blocks = [
      new AsymmetricConvBlock(1, 32, 3, 2, seed),
      new AsymmetricConvBlock(32, 64, 3, 2, seed + 100),
      new AsymmetricConvBlock(64, 128, 3, 2, seed + 200),
      new AsymmetricConvBlock(128, 256, 3, 2, seed + 300),
    ];
  }
}
```

### 轴向自注意力

```javascript
class AxialSelfAttention {
  constructor(channels, numHeads, seed) {
    // 先在宽度轴（时间）做注意力，再在高度轴（特征）做注意力
    this.widthAttn = new AxialAttention(channels, numHeads, 'width', seed);
    this.heightAttn = new AxialAttention(channels, numHeads, 'height', seed + 500);
  }
  
  forward(input, H, W) {
    const afterWidth = this.widthAttn.forward(input, H, W);
    const afterHeight = this.heightAttn.forward(afterWidth, H, W);
    return afterHeight;
  }
}
```

### 骨骼约束验证

```javascript
// COCO 骨骼连接定义
const BONE_CONNECTIONS = [
  [0, 1], [0, 2],         // 鼻子 -> 眼睛
  [1, 3], [2, 4],         // 眼睛 -> 耳朵
  [5, 7], [7, 9],         // 左臂
  [6, 8], [8, 10],        // 右臂
  [5, 11], [6, 12],       // 躯干
  [11, 13], [13, 15],     // 左腿
  [12, 14], [14, 16],     // 右腿
  [5, 6],                 // 肩宽
];

// 骨骼长度先验（相对于身高的比例）
const BONE_LENGTH_PRIORS = [
  0.06, 0.06,   // 鼻子-眼睛
  0.06, 0.06,   // 眼睛-耳朵
  0.15, 0.13,   // 左上臂、左前臂
  0.15, 0.13,   // 右上臂、右前臂
  0.26, 0.26,   // 躯干
  0.25, 0.25,   // 左腿
  0.25, 0.25,   // 右腿
  0.20,         // 肩宽
];

// 骨骼违反率计算
static boneViolations(output, tolerance) {
  let violations = 0;
  for (let b = 0; b < BONE_CONNECTIONS.length; b++) {
    const [i, j] = BONE_CONNECTIONS[b];
    const dx = output[i * 2] - output[j * 2];
    const dy = output[i * 2 + 1] - output[j * 2 + 1];
    const length = Math.sqrt(dx * dx + dy * dy);
    const prior = BONE_LENGTH_PRIORS[b];
    
    // 检查是否超出容忍范围
    if (length < prior * (1 - tolerance) || length > prior * (1 + tolerance)) {
      violations++;
    }
  }
  return { violationRate: violations / BONE_CONNECTIONS.length };
}
```

### FLOPs 估算

```javascript
function estimateFLOPs({ inputChannels, timeSteps }) {
  // TCN: 每个卷积层 ~ 2 * kernel_size * in_ch * out_ch * T
  const tcn = 2 * 7 * (inputChannels * 256 + 256 * 192 + 192 * 128 + 128 * 128) * timeSteps;
  
  // Spatial Encoder: 不对称卷积
  const spatialEncoder = 2 * 3 * (1 * 32 * 64 + 32 * 64 * 32 + 64 * 128 * 16 + 128 * 256 * 8) * timeSteps;
  
  // Axial Attention: O(H^2W + HW^2)
  const H = 8, W = timeSteps, C = 256;
  const axialAttention = 2 * C * (H * H * W + H * W * W);
  
  // Decoder: 线性投影
  const decoder = 2 * 2048 * 34;  // 2048 -> 34 (17 keypoints * 2)
  
  return { tcn, spatialEncoder, axialAttention, decoder, total: tcn + spatialEncoder + axialAttention + decoder };
}
```

### CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| --model | -m | - | 模型目录路径（加载训练权重） |
| --data | -d | - | CSI JSONL 数据文件 |
| --samples | -n | 200 | 延迟测试样本数 |
| --warmup | - | 20 | 预热迭代次数 |
| --json | - | false | 输出 JSON 格式 |
| --subcarriers | - | 128 | 输入子载波数 |
| --time-steps | - | 20 | 输入时间步 |

## 关键代码路径与文件引用

### 入口点
```
benchmark-wiflow.js:73-305 (main 函数)
```

### 模型架构（依赖文件）
```
scripts/wiflow-model.js - WiFlow 模型完整实现
  - createRng, gaussianRng (lines 24-41)
  - Conv1d, BatchNorm1d (lines 134-288)
  - TCNBlock, TemporalConvNet (lines 297-378)
  - AsymmetricConvBlock, AsymmetricConvEncoder (lines 392-543)
  - AxialAttention, AxialSelfAttention (lines 553-755)
  - PoseDecoder (lines 798-860)
  - WiFlowModel (lines 866-1000+)
```

### 基准测试流程
```
benchmark-wiflow.js:79-101 (模型初始化)
benchmark-wiflow.js:104-125 (参数量统计)
benchmark-wiflow.js:128-148 (FLOPs 估算)
benchmark-wiflow.js:151-171 (内存使用分析)
benchmark-wiflow.js:174-211 (延迟测试)
benchmark-wiflow.js:214-264 (输出质量分析)
benchmark-wiflow.js:267-282 (架构对比)
```

### 相关 ADR
```
docs/adr/ADR-072-wiflow-architecture.md - WiFlow 架构设计
```

## 依赖与外部交互

### 运行时依赖
- **Node.js**: 需要 `util.parseArgs` (Node.js 18+)
- **内置模块**: `fs`, `path`, `util`
- **外部模块**: `wiflow-model.js`（同目录）

### 输入文件格式

1. **模型权重** (可选):
   ```
   models/wiflow-v1/
   ├── model.safetensors  # SafeTensors 格式权重
   └── model.json         # JSON 格式导出
   ```

2. **CSI JSONL** (可选):
   ```json
   {"type": "csi", "timestamp": 1234567890, "subcarriers": [0.1, 0.2, ...]}
   ```

### 输出格式

1. **控制台输出**:
   ```
   === WiFlow Pose Estimation Benchmark ===
   [1/6] Initializing model...
   [2/6] Parameter count by stage:
   [3/6] FLOPs estimate per stage:
   [4/6] Memory usage by quantization level:
   [5/6] Forward pass latency:
   [6/6] Output quality analysis:
   --- Comparison: WiFlow vs Simple CsiEncoder ---
   ```

2. **JSON 输出**:
   ```json
   {
     "model": "wiflow",
     "params": { "tcn": 1234567, "spatialEncoder": 2345678, "axialAttention": 3456789, "decoder": 69632, "total": 7067766 },
     "flops": { "tcn": 123000000, "spatialEncoder": 234000000, "axialAttention": 345000000, "decoder": 139264, "total": 702139264 },
     "memory": { "fp32": 28271064, "fp16": 14135532, "int8": 7067766, "int4": 3533883, "int2": 1766942 },
     "comparison": { "wiflow_params": 7067766, "csiencoder_params": 9344 }
   }
   ```

### 调用方
- 手动执行用于模型评估
- CI/CD 中的性能回归测试
- 部署前的资源规划

## 风险、边界与改进建议

### 已知风险

1. **权重加载不完整**: 当前仅检查文件存在性，未实际解析 SafeTensors
   ```javascript
   // 当前代码仅检查文件存在
   if (fs.existsSync(safetensorsPath)) {
     // 未实际加载权重
   }
   ```
   - 建议: 完成 SafeTensors 解析和权重加载

2. **FLOPs 估算简化**: 未考虑批归一化、激活函数等操作
   - 实际 FLOPs 可能高于估算值

3. **随机输入测试**: 使用随机输入验证输出质量，可能与真实数据分布不同
   - 建议: 使用真实 CSI 数据进行质量评估

4. **PCK 未实现**: 未实现 PCK（Percentage of Correct Keypoints）精度指标
   - 需要标注数据才能计算

### 边界条件

1. **最小 Batch Size**: 延迟测试支持 1, 4, 8，更大的 batch 需要修改代码
2. **固定关键点数**: 仅支持 17 个 COCO 关键点
3. **输入形状限制**: 子载波数和时间步在初始化时固定
4. **内存估算**: 仅基于参数量，未考虑激活值和中间结果

### 改进建议

1. **真实权重加载**:
   ```javascript
   // 从 SafeTensors 加载权重
   const { SafeTensorsReader } = require('vendor/ruvector/npm/packages/ruvllm/src/export.js');
   const stBuffer = fs.readFileSync(safetensorsPath);
   const reader = new SafeTensorsReader(stBuffer);
   model.tcn.blocks[0].conv.weight = reader.getTensor('tcn.blocks.0.conv.weight');
   // ... 加载所有权重
   ```

2. **PCK 评估**:
   ```javascript
   // 添加 PCK 计算
   function computePCK(predictions, groundTruth, threshold = 0.2) {
     const distances = [];
     for (let i = 0; i < predictions.length; i++) {
       const pred = predictions[i];
       const gt = groundTruth[i];
       const torsoDiameter = computeTorsoDiameter(gt);
       let correct = 0;
       for (let k = 0; k < 17; k++) {
         const dx = pred[k*2] - gt[k*2];
         const dy = pred[k*2+1] - gt[k*2+1];
         const dist = Math.sqrt(dx*dx + dy*dy);
         if (dist < threshold * torsoDiameter) correct++;
       }
       distances.push(correct / 17);
     }
     return mean(distances);
   }
   ```

3. **动态形状支持**:
   ```javascript
   // 支持可变输入形状
   class WiFlowModel {
     forwardDynamic(input, inputChannels, timeSteps) {
       // 动态调整内部状态
     }
   }
   ```

4. **内存分析增强**:
   ```javascript
   // 使用 performance.memory (Chrome/Node.js)
   const before = performance.memory.usedJSHeapSize;
   model.forward(input);
   const after = performance.memory.usedJSHeapSize;
   const peakMemory = after - before;
   ```

5. **可视化输出**:
   ```javascript
   // 生成姿态可视化
   function visualizePose(keypoints) {
     // 使用 ASCII 艺术或导出图像
   }
   ```

6. **多线程推理**:
   ```javascript
   // 使用 Worker Threads 进行并行推理
   const { Worker } = require('worker_threads');
   const worker = new Worker('./wiflow-worker.js');
   ```

### 测试建议

1. 使用已知输出的测试向量验证前向传播正确性
2. 对比 PyTorch 实现输出，确保数值一致性
3. 测试极端输入（全零、全一、随机噪声）
4. 长时间运行测试检查内存泄漏
5. 在不同 Node.js 版本上测试兼容性
