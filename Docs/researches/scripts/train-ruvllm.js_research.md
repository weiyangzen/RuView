# train-ruvllm.js 深度研究报告

> 文件路径: `scripts/train-ruvllm.js`  
> 文件大小: 64,919 bytes (约 1,745 行)  
> 关联 ADR: [ADR-071: ruvllm Training Pipeline](../docs/adr/ADR-071-ruvllm-training-pipeline.md)  
> 研究日期: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`train-ruvllm.js` 是 WiFi-DensePose 项目的 **核心训练管道脚本**，负责将 ESP32 采集的 CSI (Channel State Information) 数据转换为可部署的机器学习模型。它是 ADR-071 决策的技术实现，使用纯 JavaScript 构建完整的 ML 训练生命周期，**完全摆脱 Python/PyTorch 依赖**。

### 1.2 解决的问题

| 问题 | 解决方案 |
|------|----------|
| Python 依赖臃肿 (PyTorch ~2GB) | 纯 Node.js 实现 (~5MB npm 包) |
| 边缘设备部署困难 | TurboQuant 量化 (2/4/8-bit) + SafeTensors 导出 |
| 房间特异性适应 | 每节点 LoRA 适配器 (rank-4, ~2KB/节点) |
| 灾难性遗忘 | EWC (Elastic Weight Consolidation) 保护 |
| 无标注数据训练 | 对比学习 + 弱监督信号融合 |

### 1.3 运行环境

- **训练环境**: macOS/Linux/Windows + Node.js 18+
- **目标推理设备**: 
  - Cognitum Seed (Pi Zero 2W) - 4-bit/8-bit 量化
  - ESP32-S3 - 2-bit 特征提取器
  - 浏览器 WASM - 4-bit 可视化

---

## 2. 功能点目的

### 2.1 五阶段训练流程

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Phase 1: Contrastive Pretraining (对比预训练)                          │
│  ├── 目标: 学习 CSI 状态的相似性嵌入空间                                  │
│  ├── 输入: 8-dim CSI 特征向量                                            │
│  ├── 输出: 128-dim L2 归一化嵌入                                         │
│  └── 损失: Triplet Loss (margin=0.3) + InfoNCE (temp=0.07)              │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 2: Task Head Training (任务头训练)                                │
│  ├── Presence Head (128→1 sigmoid): 人员存在检测                         │
│  ├── Activity Head (128→3 softmax): 静止/移动/空房间                     │
│  └── Vitals Head (128→2 linear): 呼吸/心率估计                          │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 3: LoRA Refinement (LoRA 微调)                                    │
│  ├── 每 ESP32 节点一个 LoRA 适配器                                       │
│  ├── rank=4, alpha=8, dropout=0.1                                       │
│  └── 房间特异性适应，不遗忘基础模型                                       │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 4: Quantization (TurboQuant 量化)                                 │
│  ├── 8-bit: 4x 压缩, RMSE<0.001 (Pi Zero 默认)                          │
│  ├── 4-bit: 8x 压缩, RMSE<0.01 (标准边缘部署)                            │
│  └── 2-bit: 16x 压缩, RMSE<0.05 (ESP32-S3)                              │
├─────────────────────────────────────────────────────────────────────────┤
│  Phase 5: EWC Consolidation (EWC 固化)                                   │
│  ├── Fisher 信息矩阵计算                                                 │
│  ├── 注册基础预训练任务 + 每节点适应任务                                  │
│  └── lambda=2000 (基础), 3000 (节点)                                     │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 数据增强策略 (Fix 5)

| 策略 | 比例 | 实现 |
|------|------|------|
| 时间插值 | 50% | 混合连续帧 (alpha=0.2~0.8) |
| 高斯噪声 | 30% | sigma=0.02 Box-Muller 变换 |
| 跨节点插值 | 20% | 融合 node1/node2 同时刻数据 |

数据增强倍数: `augmentMultiplier=10` (默认将数据集扩展 10 倍)

### 2.3 实时数据收集 (Fix 7)

当数据集 < 500 样本时，自动从 UDP 5006 端口收集实时 CSI 数据：

```javascript
// 监听 ESP32 特征广播
const sock = dgram.createSocket('udp4');
sock.on('message', (msg) => {
  const frame = JSON.parse(msg.toString());
  if (frame.type === 'feature') features.push(frame);
  if (frame.type === 'vitals') vitals.push(frame);
});
```

---

## 3. 具体技术实现

### 3.1 核心类架构

```
CsiEncoder (8 → 64 → 128)
├── 权重初始化: Xavier/Glorot (sqrt(2/(fanIn+fanOut)))
├── 批归一化: 两层 BN (momentum=0.1, eps=1e-5)
├── 激活函数: ReLU (第一层后)
├── 输出归一化: L2 norm
├── encode(): 单样本推理
├── encodeRaw(): 无归一化前向 (用于梯度)
└── encodeBatch(): 批量编码 + BN 统计更新

PresenceHead (128 → 1)
├── 损失: Binary Cross-Entropy
├── 优化: SGD (lr=0.01)
└── 输出: Sigmoid 概率
```

### 3.2 对比学习三元组生成

```javascript
// 六种三元组策略
function generateTriplets(features, vitals, config) {
  // 1. 时间正样本: |t1-t2| ≤ 1s
  // 2. 时间负样本: |t1-t2| ≥ 10s (从 30s 收紧)
  // 3. 跨节点正样本: 同时刻不同节点
  // 4. 跨节点负样本: 不同时刻不同节点
  // 5. 困难负样本: 运动能量突变边界
  // 6. 场景边界负样本: 前半段 vs 后半段
}
```

### 3.3 量化实现 (TurboQuant)

```javascript
function quantizeWeights(weights, bits) {
  const maxVal = 2 ** bits - 1;
  // 1. 计算 min/max 范围
  // 2. 计算 scale = range / maxVal
  // 3. 计算 zeroPoint = round(-min / scale)
  // 4. 量化: q = round((w - min) / scale)
  // 5. 位打包:
  //    - 8-bit: 1 value/byte
  //    - 4-bit: 2 values/byte (high/low nibble)
  //    - 2-bit: 4 values/byte
}
```

### 3.4 关键超参数

```javascript
const CONFIG = {
  // 训练
  epochs: 20,
  batchSize: 32,
  learningRate: 0.001,
  
  // 对比学习
  margin: 0.3,
  temperature: 0.07,
  hardNegativeRatio: 0.7,
  
  // 时间窗口
  positiveWindowSec: 1.0,   // 正样本阈值
  negativeWindowSec: 10.0,  // 负样本阈值 (从 30s 收紧)
  
  // 数据增强
  augmentMultiplier: 10,
  
  // 模型维度
  inputDim: 8,       // CSI 特征维度
  hiddenDim: 64,     // 隐藏层维度
  embeddingDim: 128, // 输出嵌入维度
  
  // LoRA
  loraRank: 4,
  
  // 量化
  quantizeBits: 4,  // 默认 4-bit
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| `CsiEncoder` | 本文件 L191-395 | 8→64→128 编码器 |
| `PresenceHead` | 本文件 L405-451 | 存在检测头 |
| `loadCsiData` | 本文件 L115-164 | CSI JSONL 解析 |
| `generateTriplets` | 本文件 L467-661 | 三元组生成 (6 种策略) |
| `quantizeWeights` | 本文件 L678-747 | TurboQuant 量化 |
| `augmentData` | 本文件 L853-950 | 数据增强 (3 种策略) |
| `collectLiveData` | 本文件 L961-1019 | UDP 实时数据收集 |
| `main` | 本文件 L1025-1654 | 9 步训练主流程 |
| `runBenchmark` | 本文件 L1659-1739 | 推理性能基准测试 |

### 4.2 外部依赖 (ruvllm)

```javascript
const RUVLLM_PATH = path.resolve(__dirname, '..', 'vendor', 'ruvector', 'npm', 'packages', 'ruvllm', 'src');

// 对比学习
const { ContrastiveTrainer, cosineSimilarity, tripletLoss, infoNCELoss, computeGradient } = require(path.join(RUVLLM_PATH, 'contrastive.js'));

// 训练管道
const { TrainingPipeline } = require(path.join(RUVLLM_PATH, 'training.js'));

// LoRA
const { LoraAdapter, LoraManager } = require(path.join(RUVLLM_PATH, 'lora.js'));

// EWC + SONA
const { EwcManager, ReasoningBank, SonaCoordinator } = require(path.join(RUVLLM_PATH, 'sona.js'));

// 导出
const { SafeTensorsWriter, ModelExporter, DatasetExporter } = require(path.join(RUVLLM_PATH, 'export.js'));
```

**注意**: 根据文件系统检查，`vendor/ruvector/npm/packages/ruvllm/src/` 目录目前为空或不存在。这可能意味着：
1. ruvllm 包尚未被正确安装/同步
2. 这是一个设计占位符，实际运行时需要手动安装
3. 依赖通过其他方式提供

### 4.3 输入数据格式

**CSI JSONL 文件** (`*.csi.jsonl`):

```jsonl
{"type": "feature", "timestamp": 1775182186.123, "node_id": 1, "features": [0.1, 0.2, ..., 0.8], "rssi": -45, "seq": 100}
{"type": "vitals", "timestamp": 1775182186.123, "node_id": 1, "breathing_bpm": 16, "heartrate_bpm": 72, "n_persons": 1, "motion_energy": 1.5, "presence_score": 0.85}
{"type": "raw_csi", "timestamp": 1775182186.123, "node_id": 1, "subcarriers": 128, "iq_hex": "a1b2c3d4...", "rssi": -45}
```

### 4.4 输出文件结构

```
models/csi-ruvllm/
├── model.safetensors          # SafeTensors 格式 (HF 兼容)
├── config.json                # HuggingFace 配置
├── model.json                 # 完整模型状态 (JSON)
├── model.rvf.jsonl            # RVF manifest (Cognitum Seed)
├── training-metrics.json      # 训练指标和配置
├── presence-head.json         # PresenceHead 权重
├── contrastive/
│   ├── triplets.jsonl         # 训练三元组
│   ├── triplets.csv           # CSV 格式
│   └── embeddings.json        # 嵌入矩阵
├── quantized/
│   ├── model-q2.bin           # 2-bit 量化 (ESP32)
│   ├── model-q4.bin           # 4-bit 量化 (默认)
│   └── model-q8.bin           # 8-bit 量化 (高质量)
└── lora/
    ├── node-1.json            # 节点 1 LoRA 适配器
    └── node-2.json            # 节点 2 LoRA 适配器
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| Node.js 内置 `fs` | 内置 | 文件读写 |
| Node.js 内置 `path` | 内置 | 路径处理 |
| Node.js 内置 `util` (parseArgs) | 内置 | CLI 参数解析 |
| Node.js 内置 `dgram` | 内置 | UDP 实时数据收集 |
| ruvllm (vendored) | 外部 | ML 训练基础设施 |

### 5.2 CLI 接口

```bash
node scripts/train-ruvllm.js \
  --data <glob-pattern> \        # 必需: CSI JSONL 文件路径
  --output <dir> \               # 默认: models/csi-ruvllm
  --benchmark \                  # 启用基准测试模式
  --epochs <n> \                 # 默认: 20
  --batch-size <n> \             # 默认: 32
  --lora-rank <n> \              # 默认: 4
  --quantize-bits <2|4|8> \      # 默认: 4
  --verbose                      # 详细输出
```

### 5.3 网络交互

| 协议 | 端口 | 用途 |
|------|------|------|
| UDP | 5006 | 接收 ESP32 实时 CSI 特征广播 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **ruvllm 依赖缺失** | 🔴 高 | vendor 目录为空，脚本无法运行 | 需要安装/同步 ruvllm 包 |
| **无 GPU 加速** | 🟡 中 | 纯 JS 训练循环，无 CUDA | 模型小 (~9K params)，M4 Pro 上 <5min |
| **简化反向传播** | 🟡 中 | LoRA 和对比学习使用近似梯度 | 足够小模型，SONA 可补偿 |
| **仅训练后量化** | 🟡 中 | 无量化感知训练 (QAT) | 4/8-bit 质量可接受，2-bit 可能需要 QAT |
| **质量天花板** | 🟡 中 | 可能比 PyTorch 训练精度低 | SONA 适应可补偿，必要时可切 PyTorch |

### 6.2 边界条件

```javascript
// 数据量边界
if (allFeatures.length < 500) {
  // 自动触发 UDP 实时数据收集
}

// 三元组生成边界
if (triplets.length === 0) {
  // 数据可能缺乏时间多样性 (<30s 跨度)
  process.exit(1);
}

// 训练数据边界
if (taskTrainingData.length === 0) {
  // 无标注数据可用，跳过任务头训练
}

// 量化边界
for (const bits of [2, 4, 8]) {
  // 计算 RMSE 验证质量
}
```

### 6.3 改进建议

#### 短期 (立即)

1. **修复 ruvllm 依赖**
   ```bash
   # 需要确保 vendor/ruvector/npm/packages/ruvllm/src/ 存在且包含:
   # - contrastive.js
   # - training.js
   # - lora.js
   # - sona.js
   # - export.js
   ```

2. **添加输入验证**
   - 验证 CSI JSONL 格式版本
   - 检查特征维度是否匹配 (8-dim)
   - 验证时间戳单调性

3. **增强错误处理**
   - UDP 端口占用时优雅降级
   - 文件权限错误提示
   - 内存不足预警 (大数据集)

#### 中期 (1-2 周)

4. **添加量化感知训练 (QAT)**
   ```javascript
   // 模拟量化前向传播用于训练
   function fakeQuantize(weights, bits) {
     const q = quantizeWeights(weights, bits);
     return dequantizeWeights(q.quantized, q.scale, q.zeroPoint, bits, q.numWeights);
   }
   ```

5. **实现学习率调度可视化**
   - 导出学习率曲线到 metrics
   - 支持 TensorBoard 格式

6. **添加交叉验证**
   - k-fold 验证支持
   - 节点留一验证 (leave-one-node-out)

#### 长期 (1 月+)

7. **多模态融合**
   - 集成 RSSI、温度、湿度传感器
   - 参考 `train-camera-free.js` 实现

8. **分布式训练**
   - 多节点数据并行
   - 联邦学习支持

9. **AutoML 超参搜索**
   - 贝叶斯优化 LoRA rank、learning rate
   - 神经架构搜索 (NAS) 轻量变体

### 6.4 性能基准

根据代码中的 `runBenchmark` 函数，训练完成后自动测量：

| 指标 | 测量方法 |
|------|----------|
| 推理延迟 | `process.hrtime.bigint()` 微秒级计时 |
| P95/P99 延迟 | 排序后取百分位数 |
| 吞吐量 | 1000 / mean_latency |
| 嵌入质量 | 时间正/负样本余弦相似度 |
| 存在检测准确率 | PresenceHead 阈值 0.5 分类 |
| 量化质量 | 原始 vs 反量化权重 RMSE |

---

## 7. 代码质量分析

### 7.1 优点

- ✅ **模块化设计**: 清晰的阶段分离 (9 步训练流程)
- ✅ **确定性**: 种子化随机数生成器，可复现训练
- ✅ **内存效率**: 使用 Float64Array/Float32Array，避免 JS number 对象开销
- ✅ **渐进增强**: 数据不足时自动收集，无数据时优雅降级
- ✅ **完整文档**: 详细的 JSDoc 注释和 ADR 引用

### 7.2 技术债务

- ⚠️ **魔法数字**: 多处硬编码阈值 (如 `500` 样本、`0.3` presence 阈值)
- ⚠️ **重复代码**: `shuffleArray` 逻辑在多处重复实现
- ⚠️ **深层嵌套**: `generateTriplets` 函数嵌套过深，可读性下降
- ⚠️ **无单元测试**: 核心函数缺乏独立测试
- ⚠️ **类型安全**: 纯 JS，无 TypeScript 类型检查

### 7.3 安全考虑

- ⚠️ **UDP 绑定**: `sock.bind(port)` 无访问控制，可能接收恶意数据
- ⚠️ **文件写入**: `fs.writeFileSync` 无路径遍历防护
- ⚠️ **JSON 解析**: `JSON.parse(msg.toString())` 无大小限制，可能 OOM

---

## 8. 相关文件索引

| 文件 | 关系 | 描述 |
|------|------|------|
| `scripts/train-wiflow.js` | 兄弟脚本 | WiFlow 姿态估计训练 (更深架构) |
| `scripts/wiflow-model.js` | 被依赖 | WiFlow 神经网络架构实现 |
| `scripts/benchmark-ruvllm.js` | 配套脚本 | 独立基准测试工具 |
| `scripts/train-camera-free.js` | 扩展脚本 | 多模态无摄像头训练 |
| `docs/adr/ADR-071-ruvllm-training-pipeline.md` | 设计文档 | 架构决策记录 |
| `docs/adr/ADR-072-wiflow-architecture.md` | 设计文档 | WiFlow 架构决策 |
| `vendor/ruvector/npm/packages/ruvllm/src/*.js` | 外部依赖 | ruvllm 库 (当前缺失) |

---

## 9. 总结

`train-ruvllm.js` 是一个**设计精良、功能完整的 ML 训练管道**，实现了从原始 CSI 数据到部署就绪模型的端到端流程。其核心创新在于：

1. **纯 JavaScript ML 栈**: 零 Python 依赖，适合 Node.js 生态
2. **边缘优先设计**: 2/4/8-bit 量化支持从 ESP32 到 Pi Zero 的部署
3. **持续学习**: EWC + LoRA 实现无遗忘的房间适应
4. **弱监督训练**: 对比学习 + 传感器信号融合，无需摄像头标注

**当前主要阻塞**: `vendor/ruvector/npm/packages/ruvllm/` 目录缺失，需要补充 ruvllm 依赖才能实际运行。
