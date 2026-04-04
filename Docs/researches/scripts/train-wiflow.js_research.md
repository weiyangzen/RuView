# train-wiflow.js 深度研究报告

> 文件路径: `scripts/train-wiflow.js`  
> 文件大小: 36,015 bytes (约 1,015 行)  
> 关联 ADR: [ADR-072: WiFlow Pose Estimation Architecture](../docs/adr/ADR-072-wiflow-architecture.md)  
> 研究日期: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`train-wiflow.js` 是 WiFi-DensePose 项目的 **姿态估计专用训练管道**，实现 WiFlow 架构 (arXiv:2602.08661) 的纯 JavaScript 版本。与 `train-ruvllm.js` 的简单编码器不同，本脚本训练一个深度神经网络，直接将原始 CSI (Channel State Information) 振幅数据映射到 17 个 COCO 关键点坐标。

### 1.2 核心差异: WiFlow vs ruvllm

| 特性 | train-ruvllm.js | train-wiflow.js (本脚本) |
|------|-----------------|--------------------------|
| **架构** | 2层 FC (8→64→128) | 4 阶段深度网络 (~1.8M 参数) |
| **输入** | 8-dim CSI 特征向量 | 128-dim 原始 CSI 振幅 |
| **输出** | 128-dim 嵌入 + 任务头 | 17×2 关键点坐标 (x,y) |
| **参数量** | ~9K | ~1.8M (193× 更大) |
| **用途** | 存在检测/活动分类 | 姿态估计/关键点定位 |
| **推理延迟** | <1ms | ~50ms (Pi Zero INT8) |
| **训练数据** | 需要 vitals 标签 | 可生成姿态代理标签 |

### 1.3 设计约束

- **无摄像头监督**: 使用传感器信号生成弱姿态代理标签
- **振幅-only**: 不使用相位信息 (ESP32 相位校准不可靠)
- **单 TX/RX**: 适配 ESP32 单链路部署 (原始 WiFlow 使用 18 链路)
- **边缘部署**: 目标 INT8 量化后 <2MB，适合 Pi Zero

---

## 2. 功能点目的

### 2.1 七阶段训练流程

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Phase 0: CSI 数据加载与振幅提取                                          │
│  ├── 解析 CSI JSONL (raw_csi, feature, vitals)                          │
│  ├── IQ 十六进制解码 → 复数 → 振幅计算                                    │
│  ├── 20 帧滑动窗口构建 [128 subcarriers × 20 time steps]                  │
│  └── 逐子载波归一化 (零均值单位方差)                                       │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 1: 对比预训练 (时序一致性)                                          │
│  ├── 相邻窗口为正样本 (时序连续性)                                         │
│  ├── 远距离窗口为负样本 (>10 窗口间隔)                                     │
│  ├── 使用 ruvllm ContrastiveTrainer                                       │
│  └── 更新 decoder 偏置实现时序一致性                                       │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 2: 监督姿态训练 (SmoothL1 + 骨骼约束)                               │
│  ├── 从 vitals 生成姿态代理标签                                            │
│  ├── SmoothL1 损失 (Huber, beta=0.1)                                      │
│  ├── 骨骼长度约束损失 (14 根骨骼先验)                                       │
│  └── PCK@20 评估 (Percentage of Correct Keypoints)                        │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 3: LoRA 房间适应                                                   │
│  ├── 每节点独立 LoRA 适配器                                               │
│  ├── decoder 输入 2048-dim → 输出 34-dim (17×2)                           │
│  └── rank=4, alpha=8, dropout=0.1                                         │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 4: 量化 (TurboQuant)                                               │
│  ├── 2/4/8-bit 统一量化                                                    │
│  ├── 计算 RMSE 质量指标                                                    │
│  └── 位打包存储                                                            │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 5: 导出                                                            │
│  ├── SafeTensors (HF 兼容)                                                │
│  ├── HuggingFace config.json                                              │
│  ├── RVF manifest (Cognitum Seed)                                         │
│  └── 量化模型二进制                                                        │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 WiFlow 架构详解

```
Input: [128 subcarriers, 20 time steps] CSI Amplitude

Stage 1: Temporal ConvNet (TCN)
┌────────────────────────────────────────────────────────────┐
│ Block 1: 128 → 256,  kernel=7, dilation=1, causal          │
│ Block 2: 256 → 192,  kernel=7, dilation=2, causal          │
│ Block 3: 192 → 128,  kernel=7, dilation=4, causal          │
│ Block 4: 128 → 128,  kernel=7, dilation=8, causal          │
│ 每个块: DilatedConv → BN → ReLU → Residual                 │
└────────────────────────────────────────────────────────────┘
                              ↓
Stage 2: Asymmetric Conv Encoder
┌────────────────────────────────────────────────────────────┐
│ 输入: [1, 128, T] (从 TCN 输出 reshape)                     │
│ Block 1: 1 → 32,   kernel=1×3, stride=(1,2): [32, 64, T]   │
│ Block 2: 32 → 64,  kernel=1×3, stride=(1,2): [64, 32, T]   │
│ Block 3: 64 → 128, kernel=1×3, stride=(1,2): [128, 16, T]  │
│ Block 4: 128 → 256, kernel=1×3, stride=(1,2): [256, 8, T]  │
└────────────────────────────────────────────────────────────┘
                              ↓
Stage 3: Axial Self-Attention
┌────────────────────────────────────────────────────────────┐
│ Width Attention (时序轴):  8 heads, 沿 W (time) 维度        │
│ Height Attention (特征轴): 8 heads, 沿 H (subcarrier) 维度  │
│ 复杂度: O(H²W + HW²) 而非 O(H²W²)                          │
│ 输出: [256, 8, T]                                          │
└────────────────────────────────────────────────────────────┘
                              ↓
Stage 4: Pose Decoder
┌────────────────────────────────────────────────────────────┐
│ Adaptive Average Pool: [256, 8, T] → [256×8] = [2048]      │
│ Linear: 2048 → 34 (17 keypoints × 2 coordinates)           │
│ Sigmoid: 输出归一化到 [0, 1]                               │
└────────────────────────────────────────────────────────────┘

Output: [17, 2] COCO keypoints (x, y)
```

### 2.3 姿态代理标签生成 (Camera-Free)

```javascript
function generatePoseProxy(timestamp, nodeId, vitals, rng) {
  // 1. 找到最近 vitals
  // 2. 如果 presenceScore ≤ 0.1: 返回 null (无人)
  // 3. 基础站立骨架 (COCO 17 关键点归一化坐标)
  // 4. 根据 motionEnergy 添加随机扰动
  // 5. 根据 breathingBpm 添加躯干微振荡
  // 6. 返回 { keypoints, confidence, isProxy: true }
}
```

**COCO 17 关键点定义**:
```
0: nose          1: left_eye       2: right_eye
3: left_ear      4: right_ear      5: left_shoulder
6: right_shoulder 7: left_elbow    8: right_elbow
9: left_wrist    10: right_wrist   11: left_hip
12: right_hip    13: left_knee     14: right_knee
15: left_ankle   16: right_ankle
```

### 2.4 损失函数

```
L = L_H + 0.2 × L_B

L_H: SmoothL1(predicted, target, beta=0.1)
     - 对异常值不敏感的回归损失
     - beta 阈值内使用 L2，之外使用 L1

L_B: Bone Length Constraint (14 根骨骼)
     - 计算预测骨骼长度与先验的均方误差
     - 骨骼先验归一化到人体高度
```

---

## 3. 具体技术实现

### 3.1 CSI 数据处理流程

```javascript
// 1. 加载原始 CSI
const { rawCsi, features, vitals } = loadCsiData(filePath);

// 2. IQ 十六进制解析
function parseIqHex(hexStr) {
  // 每 2 字符 = 1 字节
  // 有符号字节转换: val > 127 ? val - 256 : val
}

// 3. 振幅提取 (跳过第一个 IQ 对 - DC offset)
function extractAmplitude(iqBytes, nSubcarriers) {
  const amp = new Float32Array(nSubcarriers);
  for (let sc = 0; sc < nSubcarriers; sc++) {
    const I = iqBytes[2 + sc * 2];
    const Q = iqBytes[2 + sc * 2 + 1];
    amp[sc] = Math.sqrt(I * I + Q * Q);
  }
  return amp;
}

// 4. 逐子载波归一化
function normalizeAmplitude(window) {
  // window: [T, nSc] 数组
  // 每子载波计算 mean, std
  // 返回归一化窗口
}

// 5. 滑动窗口构建
function createWindows(rawCsi, nSubcarriers, timeSteps) {
  // stride=1，生成 (nFrames - timeSteps + 1) 个窗口
  // 输出: [{ input: Float32Array[nSc * T], timestamp, nodeId }]
}
```

### 3.2 子载波重采样

当 CSI 数据的子载波数与配置不匹配时 (如 64 vs 128)，进行线性插值：

```javascript
const resampledCsi = allRawCsi.map(f => {
  if (f.subcarriers === targetSc) return f;
  
  // 线性插值振幅到目标子载波数
  const resampled = new Float32Array(targetSc);
  for (let i = 0; i < targetSc; i++) {
    const srcIdx = (i / targetSc) * f.subcarriers;
    const lo = Math.floor(srcIdx);
    const hi = Math.min(lo + 1, f.subcarriers - 1);
    const frac = srcIdx - lo;
    resampled[i] = amp[lo] * (1 - frac) + amp[hi] * frac;
  }
  
  // 重新编码为假 IQ 数据 (I=振幅, Q=0)
  // 用于保持与后续处理流程的兼容性
});
```

### 3.3 关键超参数

```javascript
const CONFIG = {
  // 数据
  dataGlob: 'data/recordings/*.csi.jsonl',
  maxSamples: 0,  // 0 = 无限制
  timeSteps: 20,
  subcarriers: 128,
  
  // 训练
  epochs: 30,
  batchSize: 8,  // 较小以适应大模型
  learningRate: 0.001,
  
  // 对比学习
  margin: 0.3,
  temperature: 0.07,
  contrastiveEpochs: 3,
  
  // LoRA
  loraRank: 4,
  
  // 量化
  quantizeBits: 8,  // 默认 8-bit (姿态任务需要更高精度)
  
  // 骨骼约束
  boneWeight: 0.2,
  
  // 随机种子
  seed: 42,
};
```

### 3.4 早停机制

```javascript
let bestLoss = Infinity;
let patience = 10;
let patienceCounter = 0;

for (let epoch = 0; epoch < CONFIG.epochs; epoch++) {
  const totalLoss = epochLossH + 0.2 * epochLossB;
  
  if (totalLoss < bestLoss) {
    bestLoss = totalLoss;
    patienceCounter = 0;
  } else {
    patienceCounter++;
    if (patienceCounter >= patience) {
      console.log(`Early stopping at epoch ${epoch + 1}`);
      break;
    }
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部函数

| 函数/类 | 行号 | 描述 |
|---------|------|------|
| `loadCsiData` | L130-174 | 解析 CSI JSONL 文件 |
| `parseIqHex` | L180-188 | IQ 十六进制字符串解码 |
| `extractAmplitude` | L195-208 | 从 IQ 计算振幅 (跳过 DC) |
| `normalizeAmplitude` | L213-238 | 逐子载波 Z-score 归一化 |
| `createWindows` | L244-286 | 构建滑动时间窗口 |
| `generatePoseProxy` | L299-362 | 从 vitals 生成姿态代理标签 |
| `resolveGlob` | L367-378 | 简单 glob 模式匹配 |
| `quantizeWeights` | L384-434 | TurboQuant 量化实现 |
| `dequantizeWeights` | L436-455 | 反量化 |
| `quantizationQuality` | L457-462 | RMSE 质量评估 |
| `shuffleArray` | L468-477 | 确定性 Fisher-Yates 洗牌 |
| `main` | L483-884 | 7 步主训练流程 |
| `exportModel` | L889-1001 | 模型导出 (SafeTensors/RVF) |

### 4.2 外部依赖

```javascript
const RUVLLM_PATH = path.resolve(__dirname, '..', 'vendor', 'ruvector', 'npm', 'packages', 'ruvllm', 'src');

// ruvllm 核心模块
const { ContrastiveTrainer, cosineSimilarity, tripletLoss, infoNCELoss, computeGradient } = require(path.join(RUVLLM_PATH, 'contrastive.js'));
const { TrainingPipeline } = require(path.join(RUVLLM_PATH, 'training.js'));
const { LoraAdapter, LoraManager } = require(path.join(RUVLLM_PATH, 'lora.js'));
const { EwcManager } = require(path.join(RUVLLM_PATH, 'sona.js'));
const { SafeTensorsWriter, ModelExporter } = require(path.join(RUVLLM_PATH, 'export.js'));

// WiFlow 架构实现
const { WiFlowModel, COCO_KEYPOINTS, BONE_CONNECTIONS, BONE_LENGTH_PRIORS, smoothL1, createRng, gaussianRng, estimateFLOPs } = require(path.join(__dirname, 'wiflow-model.js'));
```

### 4.3 依赖文件: wiflow-model.js

| 导出项 | 类型 | 描述 |
|--------|------|------|
| `WiFlowModel` | Class | 完整 WiFlow 模型 (TCN + AsymConv + Axial + Decoder) |
| `TemporalConvNet` | Class | 4 块扩张因果卷积网络 |
| `AsymmetricConvEncoder` | Class | 4 块非对称卷积编码器 |
| `AxialSelfAttention` | Class | 双轴自注意力 (width + height) |
| `AxialAttention` | Class | 单轴注意力实现 |
| `PoseDecoder` | Class | 自适应池化 + 线性投影 |
| `COCO_KEYPOINTS` | Array | 17 个关键点名称 |
| `BONE_CONNECTIONS` | Array | 14 根骨骼连接关系 |
| `BONE_LENGTH_PRIORS` | Array | 骨骼长度先验 (归一化) |
| `smoothL1` | Function | Huber 损失实现 |
| `estimateFLOPs` | Function | FLOPs 估算 |

### 4.4 输出文件结构

```
models/wiflow-v1/
├── model.safetensors          # SafeTensors 格式
├── config.json                # HuggingFace 配置
├── model.json                 # JSON 模型状态
├── model.rvf.jsonl            # RVF manifest
├── training-metrics.json      # 训练指标
├── quantized/
│   ├── wiflow-q2.bin          # 2-bit 量化
│   ├── wiflow-q4.bin          # 4-bit 量化
│   └── wiflow-q8.bin          # 8-bit 量化
└── lora/
    └── wiflow-node-{id}.json  # 每节点 LoRA 适配器
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| `fs` | Node.js 内置 | 文件读写 |
| `path` | Node.js 内置 | 路径处理 |
| `util` (parseArgs) | Node.js 内置 | CLI 参数解析 |
| ruvllm | 外部 (vendored) | ML 训练基础设施 |
| wiflow-model.js | 内部 | WiFlow 架构实现 |

### 5.2 CLI 接口

```bash
node scripts/train-wiflow.js \
  --data <glob-pattern> \           # 必需: CSI JSONL 文件
  --output <dir> \                  # 默认: models/wiflow-v1
  --epochs <n> \                    # 默认: 30
  --batch-size <n> \                # 默认: 8
  --learning-rate <float> \         # 默认: 0.001
  --lora-rank <n> \                 # 默认: 4
  --quantize-bits <2|4|8> \         # 默认: 8
  --contrastive-only \              # 仅对比预训练
  --max-samples <n> \               # 限制样本数 (快速迭代)
  --time-steps <n> \                # 默认: 20
  --subcarriers <n> \               # 默认: 128
  --seed <n> \                      # 默认: 42
  --verbose                         # 详细输出
```

### 5.3 输入数据格式

与 `train-ruvllm.js` 相同，但 **必须使用 `raw_csi` 类型帧**：

```jsonl
{"type": "raw_csi", "timestamp": 1775182186.123, "node_id": 1, "subcarriers": 128, "iq_hex": "a1b2c3d4...", "rssi": -45}
{"type": "vitals", "timestamp": 1775182186.123, "node_id": 1, "presence_score": 0.85, "motion_energy": 1.5, "breathing_bpm": 16, "heartrate_bpm": 72, "n_persons": 1}
```

**关键检查** (L517-520):
```javascript
if (allRawCsi.length === 0) {
  console.error('No raw CSI frames found. WiFlow requires raw IQ data (type="raw_csi").');
  process.exit(1);
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **ruvllm 依赖缺失** | 🔴 高 | vendor 目录为空 | 同 train-ruvllm.js |
| **单链路空间信息不足** | 🔴 高 | 原始 WiFlow 使用 18 链路 | 2 节点多静态补偿 |
| **代理标签质量低** | 🟡 中 | 无摄像头真值 | 骨骼约束 + 对比预训练 |
| **训练数据量小** | 🟡 中 | ~5K 帧易过拟合 | 时序增强 + 噪声 + 跨节点插值 |
| **纯 JS 性能** | 🟡 中 | 比 C++/CUDA 慢 | INT8 量化 + Axial 注意力优化 |
| **PCK 无法评估** | 🟡 中 | 无真值标签 | 仅能用代理标签自评 |

### 6.2 边界条件

```javascript
// 数据检查
if (allRawCsi.length === 0) process.exit(1);  // 无原始 CSI
if (windows.length === 0) process.exit(1);    // 窗口不足

// 子载波兼容性检查
const scCounts = new Map();
for (const f of allRawCsi) {
  scCounts.set(f.subcarriers, (scCounts.get(f.subcarriers) || 0) + 1);
}
// 自动重采样到 targetSc

// 样本数限制
if (CONFIG.maxSamples > 0 && labeledWindows.length > CONFIG.maxSamples) {
  labeledWindows.length = CONFIG.maxSamples;
}

// 三元组上限
triplets.length > 5000  // 硬限制避免 OOM
```

### 6.3 改进建议

#### 短期 (立即)

1. **修复 ruvllm 依赖** (同 train-ruvllm.js)

2. **添加数据验证**
   ```javascript
   // 检查时间戳单调性
   // 检查 IQ 数据范围
   // 检查子载波数一致性
   ```

3. **实现 PCK 真值评估模式**
   ```javascript
   // 添加 --ground-truth 参数支持带标注的数据集
   // 实现 MPJPE (Mean Per Joint Position Error)
   ```

#### 中期 (1-2 周)

4. **多节点姿态融合**
   ```javascript
   // 不同视角的 2D 姿态 → 3D 三角化
   // 参考 ADR-029 (Multistatic Sensing)
   ```

5. **时序平滑**
   ```javascript
   // 指数移动平均 (EMA) 减少抖动
   // Kalman 滤波跟踪关键点轨迹
   ```

6. **在线难例挖掘 (OHEM)**
   ```javascript
   // 每 epoch 选择损失最高的 30% 样本
   // 提高训练效率
   ```

#### 长期 (1 月+)

7. **蒸馏到轻量模型**
   ```javascript
   // WiFlow (1.8M) → MobileNet-style (300K)
   // 保持精度同时减少 6× 参数
   ```

8. **强化学习姿态细化**
   ```javascript
   // 使用骨骼物理约束作为奖励
   // PPO 算法微调姿态输出
   ```

9. **多任务学习**
   ```javascript
   // 联合训练: 姿态 + 存在检测 + 活动识别
   // 共享 TCN 编码器
   ```

### 6.4 性能目标 vs 现状

| 指标 | 目标 | 当前状态 |
|------|------|----------|
| PCK@20 | > 80% | 未测量 (无真值) |
| 推理延迟 (Pi Zero) | < 50ms | 未测量 |
| 模型大小 (INT8) | < 2 MB | ~1.7 MB (估算) |
| 骨骼违反率 | < 10% | 未测量 |
| 时序抖动 | < 3cm | 未测量 |

---

## 7. 代码质量分析

### 7.1 优点

- ✅ **清晰的阶段分离**: 7 步训练流程，每步有明确输入输出
- ✅ **与 train-ruvllm.js 一致性**: 共享 ruvllm 接口和量化实现
- ✅ **模块化设计**: 核心架构在独立文件 (wiflow-model.js)
- ✅ **确定性**: 种子化随机数，可复现
- ✅ **相机无关**: 创新的代理标签生成策略

### 7.2 技术债务

- ⚠️ **代码重复**: `quantizeWeights` 等函数与 train-ruvllm.js 重复
- ⚠️ **硬编码常数**: `5000` 三元组上限、`0.3` presence 阈值等
- ⚠️ **无梯度检查点**: 大模型训练可能 OOM
- ⚠️ **简化反向传播**: 仅更新 decoder，不更新 TCN/Attention
- ⚠️ **无学习率调度**: 固定 LR，无 warmup/decay

### 7.3 与 train-ruvllm.js 的代码重复

建议提取公共模块：

```javascript
// utils/quantization.js
export { quantizeWeights, dequantizeWeights, quantizationQuality };

// utils/data.js
export { resolveGlob, shuffleArray, loadCsiData };

// utils/training.js
export { createPoseProxy, createLabels };
```

---

## 8. 相关文件索引

| 文件 | 关系 | 描述 |
|------|------|------|
| `scripts/train-ruvllm.js` | 兄弟脚本 | 简单编码器训练 (存在/活动分类) |
| `scripts/wiflow-model.js` | 核心依赖 | WiFlow 神经网络架构 (1,366 行) |
| `scripts/benchmark-wiflow.js` | 配套脚本 | WiFlow 专用基准测试 |
| `docs/adr/ADR-072-wiflow-architecture.md` | 设计文档 | WiFlow 架构决策 |
| `docs/adr/ADR-071-ruvllm-training-pipeline.md` | 设计文档 | 共享训练基础设施 |

---

## 9. 总结

`train-wiflow.js` 实现了 **WiFi 姿态估计的完整训练管道**，将学术论文 (WiFlow) 适配到资源受限的边缘设备。其核心贡献：

1. **纯 JS SOTA 架构**: 首个纯 JavaScript 的 WiFi 姿态估计实现
2. **无摄像头训练**: 创新的传感器融合代理标签生成
3. **边缘部署就绪**: INT8 量化后 <2MB，适合 Pi Zero
4. **模块化设计**: 清晰的阶段分离，易于扩展

**关键限制**:
- 依赖 ruvllm 包 (当前缺失)
- 单链路空间信息有限 (需多节点补偿)
- 无真值评估 (仅代理标签)

**与 train-ruvllm.js 的关系**: 两者形成 **互补的训练工具链**：
- `train-ruvllm.js`: 轻量、快速、适合存在/活动/生命体征任务
- `train-wiflow.js`: 深度、精确、适合姿态估计任务

两者共享 ruvllm 基础设施，输出格式兼容 (SafeTensors/RVF)，可统一部署到 Cognitum Seed。
