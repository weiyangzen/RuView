# 研究文档：`scripts/train-camera-free.js`

> **研究范围**：仅分析代码、脚本、配置、测试及必要实现上下文。不涉及 README、docs、Docs 等文档内容。  
> **执行器**：kimi (k2p5)  
> **日期**：2026-04-05

---

## 1. 场景与职责

### 1.1 定位

`scripts/train-camera-free.js` 是 **WiFi-DensePose 项目的无摄像头（Camera-Free）姿态估计训练流水线**。它在 `scripts/train-ruvllm.js` 的基础上进行扩展，核心差异在于：**完全摒弃摄像头提供的 ground-truth 关键点标注**，转而利用多模态环境传感器（Cognitum Seed 设备上的 PIR、BME280、Reed Switch、Vibration 等）以及 CSI 信号本身的时序特性，生成**弱监督标签（weak labels）**，从而训练出从 8 维 CSI 特征到 5 关键点、再到 COCO 17 关键点的姿态解码模型。

### 1.2 职责边界

| 职责 | 说明 |
|------|------|
| **数据加载与增强** | 解析 CSI JSONL 数据（`feature`/`vitals`/`raw_csi`），支持 glob 匹配；数据不足时自动尝试 UDP 5006 端口实时采集；10x 数据增强（时序插值、高斯噪声、跨节点融合）。 |
| **多模态数据融合** | 通过 HTTPS/SSE 与 Cognitum Seed 通信，采集传感器流（PIR、温湿度、压力、Reed、Vibration）、边界脆弱性（boundary fragility）、相干相位（coherence phase）、漂移状态、向量库 kNN 查询结果等，构建同步时间线（timeline）。 |
| **弱标签生成** | 基于 10 种监督信号（或 CSI-only 回退时的 3 种）生成 presence、position (5×5 grid)、activity (4-class)、occupancy、body region、entry/exit、breathing zone、pose proxy (5 keypoints) 等弱标签。 |
| **对比学习预训练** | 生成 6 类三元组（temporal、cross-node、transition-hard、scenario-boundary、sensor-verified、activity-boundary、cross-modal），使用 `ContrastiveTrainer` 进行 triplet loss 预训练，并手动对 `CsiEncoder.w2` 层进行梯度更新。 |
| **任务头训练** | 使用 `LoraAdapter` + `TrainingPipeline` 训练 presence + activity + vitals 任务头；单独训练 `PresenceHead`（128→1 sigmoid）。 |
| **姿态解码器训练** | 训练 `PoseDecoder5`（128→64→10，sigmoid 输出），以弱标签 `poseProxy5` 为 target，并引入骨骼物理约束（skeleton penalty）防止不合法骨长。 |
| **5→17 关键点插值** | 通过几何启发式插值（head/shoulder/elbow/hip/knee/ankle/face）将 5 个粗粒度关键点扩展为 COCO 17 格式，并迭代施加骨长约束。 |
| **自精炼（Self-Refinement）** | 多轮 pseudo-labeling：利用 pose decoder 的高置信度预测（confidence > 0.8）作为伪标签，重新训练 pose decoder，学习率逐轮衰减。 |
| **LoRA 微调 + 量化 + EWC** | 每节点训练 LoRA adapter；对合并后的权重进行 2/4/8-bit 量化（TurboQuant）；使用 EWC（Elastic Weight Consolidation）防止灾难性遗忘。 |
| **模型导出** | 导出 SafeTensors、HuggingFace config、JSON model、RVF manifest、量化模型、LoRA adapters、training metrics。 |
| **Benchmark** | 可选的推理延迟、embedding quality、presence accuracy、pose prediction 评估。 |

---

## 2. 功能点目的

### 2.1 核心功能点

| 功能点 | 目的 |
|--------|------|
| **SeedClient** | 封装与 Cognitum Seed 的 HTTPS REST API 通信（自签名证书、Bearer Token、SSE 流），提供传感器数据、边界分析、向量查询、认知快照等能力。 |
| **多模态时间线构建** | 将 CSI 特征帧与 Seed 传感器事件按时间戳最近邻匹配（<2s 阈值），形成统一的 `MultiModalFrame`，为弱标签生成提供多源输入。 |
| **弱标签生成 (`generateWeakLabels`)** | 在不依赖摄像头的情况下，利用传感器融合规则推断人体存在、位置、活动类型、姿态代理等标签，是 camera-free 训练的核心创新。 |
| **PoseDecoder5 + 骨骼约束** | 从 128 维 embedding 直接回归 5 个关键点（head, L_hand, R_hand, L_foot, R_foot），通过 MSE loss + 骨骼物理惩罚项防止生成不可能的姿态。 |
| **5→17 插值 (`interpolateTo17Keypoints`)** | 利用人体解剖学先验（shoulder=0.3*head+0.7*hand, elbow=midpoint 等）将 5 关键点扩展为 COCO 17 标准格式，满足下游可视化/评估需求。 |
| **自精炼循环** | 通过模型自身的高置信度预测生成伪标签，迭代优化 pose decoder，缓解弱标签噪声问题，是半监督/自监督思想的工程实现。 |
| **多模态三元组 (`generateMultiModalTriplets`)** | 利用 Seed 传感器的二元状态（PIR on/off）和边界脆弱性事件生成 hard negative，增强对比学习的判别能力。 |
| **TurboQuant 量化** | 支持 2/4/8-bit 对称量化，实际 bit-packing 存储，实现 4x~16x 压缩，适配边缘部署。 |
| **EWC 保护** | 注册任务权重到 `EwcManager`，计算 Fisher 信息矩阵，防止新任务训练时覆盖旧知识。 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主流程（12 步）

```
[1/12]  Load CSI data (JSONL) → resolveGlob + loadCsiData
[1b/12] Live UDP supplement (if <500 features) → collectLiveData(5006, 60s)
[1c/12] Data augmentation → augmentData (10x)
[2/12]  Phase 0: Multi-modal collection → SeedClient.probe → collectMultiModalData
[3/12]  Phase 1: Weak label generation → generateWeakLabels (per frame)
[4/12]  Generate triplets → generateTriplets + generateMultiModalTriplets
[5/12]  Encode features → CsiEncoder.encodeBatch (batch=64, update BN stats)
[6/12]  Phase 2: Contrastive pretraining → ContrastiveTrainer + manual w2 gradient update
[7/12]  Task head training → LoraAdapter + TrainingPipeline + PresenceHead
[8/12]  Phase 3: Pose proxy training → PoseDecoder5.trainStep (MSE + skeleton penalty)
[9/12]  Phase 4: 5→17 interpolation → interpolateTo17Keypoints + applyBoneLengthConstraints
[10/12] Phase 5: Self-refinement → pseudo-labeling loop (confidence > 0.8)
[11/12] LoRA + Quantization + EWC → per-node adapters, 2/4/8-bit quant, EWC register
[12/12] Export → SafeTensors, HF config, JSON, RVF, quantized, LoRA, metrics
```

#### 3.1.2 弱标签生成规则（`generateWeakLabels`）

| 标签类型 | 规则 |
|----------|------|
| **presence** | `PIR=1` OR `CSI presenceScore > 0.3` OR `temp rising > 0.1°C/min` |
| **position** | RSSI 差分映射到 5×5 grid：`x = round((rssiDiff+30)/60*4)`, `y = round((avgRSSI+80)/60*4)` |
| **activity** | `presence<0.5` → empty; `csiVariance<0.1` → stationary; `periodic (autocorr>0.5)` → walking; else → gesture |
| **occupancy** | `max(nPersons)` from vitals within ±2s |
| **bodyRegion** | 前 4 子载波能量 > 0.2 → upperActive；后 4 子载波能量 > 0.2 → lowerActive |
| **entryExit** | Reed=1 + PIR 0→1 → entry; PIR 1→0 → exit; boundary_fragility>0.7 → regime_change |
| **breathingZone** | 湿度变化率 > 0.05% 且位置已知 → 标记为 breathing zone |
| **poseProxy5** | head=(posNormX, posNormY-0.05); hands=head±0.1±energyAsymmetry; feet=head±footSpread, headY+0.35 |
| **confidence** | 活跃信号数 / 10（PIR, temp, humidity, reed, vibration, RSSI diff, CSI presence, boundary, embedding, otherNode）|

#### 3.1.3 自精炼流程

```
for round in 0..selfRefineRounds-1:
    1. 对所有 encodedFeatures 运行 presenceHead + poseDecoder
    2. 过滤 presence < 0.3 的空帧
    3. 计算每帧与邻近帧（±0.5s）的 pose variance
    4. confidence = 1 / (1 + variance * 100)
    5. 收集 confidence > 0.8 的预测作为 pseudo-labels
    6. 若 < 5 个，停止精炼
    7. 用 pseudo-labels 重新训练 poseDecoder，lr = base_lr * 0.1 / (round+1)
```

### 3.2 数据结构

#### 3.2.1 CSI JSONL 帧格式（输入）

```json
{"timestamp": 1775182186.957, "node_id": 2, "type": "feature", "features": [f0,..,f7], "rssi": -45, "seq": 100}
{"timestamp": 1775182186.958, "node_id": 1, "type": "vitals", "breathing_bpm": 16, "heartrate_bpm": 72, "n_persons": 1, "motion_energy": 0.5, "presence_score": 0.8, "rssi": -50}
{"timestamp": 1775182186.997, "node_id": 1, "type": "raw_csi", "iq_hex": "...", "subcarriers": 64, "rssi": -48}
```

#### 3.2.2 MultiModalFrame（内部）

```javascript
{
  timestamp: number,
  csi_features: number[8],
  nodeId: number,
  rssi: number,
  seed_embedding: number[45] | null,      // Seed 45-dim 向量
  seed_sensors: {
    temp: number | null,
    humidity: number | null,
    pressure: number | null,
    pir: 0|1|null,
    reed: 0|1|null,
    vibration: 0|1|null,
  } | null,
  boundary_fragility: number | null,       // 边界脆弱性分数
  coherence_phase: string | null,          // 相干相位边界
  vitals: VitalsFrame | null,              // CSI-only 回退时
}
```

#### 3.2.3 WeakLabels（内部）

```javascript
{
  presence: 0|1,
  position: { gridX, gridY, gridIdx },
  posNormX, posNormY: number,             // [0,1] 归一化位置
  activity: 'stationary'|'walking'|'gesture'|'empty',
  activityVec: number[4],                  // one-hot
  occupancy: number,
  bodyRegion: { upperActive, lowerActive, upperEnergy, lowerEnergy },
  entryExit: 'none'|'entry'|'exit'|'regime_change',
  breathingZone: { gridX, gridY, gridIdx } | null,
  poseProxy5: number[10] | null,           // [headX, headY, LhandX, LhandY, ...]
  confidence: number,                      // [0,1]
}
```

#### 3.2.4 Triplet（对比学习）

```javascript
{
  anchor: number[8],       // CSI feature vector
  positive: number[8],
  negative: number[8],
  isHard: boolean,
  type: 'temporal'|'cross-node'|'transition-hard'|'scenario-boundary'|'sensor-verified'|'activity-boundary'|'cross-modal',
  anchorLabel, posLabel, negLabel: string,
}
```

### 3.3 协议与命令

#### 3.3.1 Seed HTTPS API（Cognitum Seed）

| Endpoint | Method | 用途 |
|----------|--------|------|
| `/api/v1/sensor/list` | GET | 探测 Seed 可用性，获取传感器列表 |
| `/api/v1/sensor/embedding/latest` | GET | 获取最新 45-dim 传感器嵌入向量 |
| `/api/v1/boundary` | GET | 获取边界脆弱性分数 |
| `/api/v1/coherence/profile` | GET | 获取相干相位边界 |
| `/api/v1/sensor/drift/status` | GET | 漂移检测状态 |
| `/api/v1/store/query` | POST | kNN 向量查询 |
| `/api/v1/cognitive/snapshot` | GET | 认知快照（谱图分析） |
| `/api/v1/boundary/recompute` | POST | 触发边界重计算 |
| `/api/v1/sensor/stream` | GET (SSE) | 传感器实时流（durationMs 后断开） |

**连接特性**：
- 默认地址：`https://169.254.42.1:8443`（USB link-local）
- 自签名证书：`rejectUnauthorized: false`
- 认证：可选 Bearer Token（`SEED_TOKEN` 环境变量或 `--seed-token`）
- SSE 流：手动解析 `data: ` 前缀的 JSON 行，超时后 `req.destroy()`

#### 3.3.2 UDP 实时采集

- 端口：`5006`
- 协议：JSON over UDP
- 帧类型：同 JSONL 输入（`feature`、`vitals`）
- 触发条件：加载的 feature 帧数 < 500

---

## 4. 关键代码路径与文件引用

### 4.1 内部文件依赖

| 被依赖文件 | 依赖方式 | 用途 |
|------------|----------|------|
| `scripts/train-ruvllm.js` | 代码复用/扩展 | `train-camera-free.js` 大量复用 `train-ruvllm.js` 的函数：`loadCsiData`、`resolveGlob`、`CsiEncoder`、`PresenceHead`、`generateTriplets`、`quantizeWeights`、`dequantizeWeights`、`quantizationQuality`、`augmentData`、`collectLiveData`、`createLabels`。`train-camera-free.js` 在这些基础上增加了 Seed 相关功能、弱标签、PoseDecoder5、插值、自精炼等。 |
| `scripts/train-wiflow.js` | 概念参考 | `train-wiflow.js` 也是 camera-free 流水线，但基于 WiFlow 框架；`train-camera-free.js` 基于 ruvllm 框架，两者独立。 |
| `scripts/seed_csi_bridge.py` | API 参考 | 同样实现了 `SeedClient` 类，HTTPS API 端点一致，可作为 Seed 协议的对照实现。 |
| `scripts/benchmark-ruvllm.js` | 工具复用 | 复用 `cosineSimilarity` 等 ruvllm 工具函数进行 embedding quality 评估。 |
| `scripts/wiflow-model.js` | 架构参考 | 内含另一个 `PoseDecoder` 实现（2048→numKeypoints），`train-camera-free.js` 的 `PoseDecoder5` 是独立实现的简化版（128→10）。 |
| `ui/pose-fusion/js/pose-decoder.js` | 架构参考 | UI 层的 PoseDecoder，使用类似的 128-dim embedding 输入。 |

### 4.2 外部依赖（vendor/ruvector）

`train-camera-free.js` 从 `vendor/ruvector/npm/packages/ruvllm/src/` 导入以下模块：

| 模块 | 文件 | 用途 |
|------|------|------|
| `ContrastiveTrainer` | `contrastive.js` | 对比学习训练器，管理三元组、计算 triplet loss、导出训练数据 |
| `cosineSimilarity` | `contrastive.js` | 向量余弦相似度计算 |
| `tripletLoss` | `contrastive.js` | triplet margin loss 计算 |
| `infoNCELoss` | `contrastive.js` | InfoNCE loss（未直接使用，但已导入） |
| `computeGradient` | `contrastive.js` | triplet loss 梯度计算 |
| `TrainingPipeline` | `training.js` | 通用训练流水线，支持 cosine scheduler、warmup、early stopping、EWC |
| `LoraAdapter` | `lora.js` | LoRA 低秩适配器实现 |
| `LoraManager` | `lora.js` | 多 LoRA 适配器管理 |
| `EwcManager` | `sona.js` | 弹性权重整合，防止灾难性遗忘 |
| `ReasoningBank` | `sona.js` | 推理银行（已导入但未直接使用） |
| `SonaCoordinator` | `sona.js` | SONA 协调器（已导入但未直接使用） |
| `SafeTensorsWriter` | `export.js` | SafeTensors 格式写入 |
| `ModelExporter` | `export.js` | 模型导出（SafeTensors、HuggingFace、JSON、RVF） |
| `DatasetExporter` | `export.js` | 数据集导出（已导入但未直接使用） |

**注意**：`vendor/ruvector/npm/packages/ruvllm/src/` 目录在文件系统中为空（仅存在目录结构），实际模块可能在构建时生成或作为 git submodule 存在。代码中通过 `require()` 动态加载，运行时依赖这些模块的存在。

### 4.3 输出文件结构

执行后会在 `CONFIG.outputDir`（默认 `models/csi-camerafree`）生成：

```
models/csi-camerafree/
├── model.safetensors          # SafeTensors 格式模型权重
├── config.json                # HuggingFace 配置
├── model.json                 # JSON 格式模型
├── presence-head.json         # PresenceHead 权重
├── pose-decoder.json          # PoseDecoder5 权重
├── model.rvf.jsonl            # RuVector Format 清单
├── training-metrics.json      # 训练指标
├── quantized/
│   ├── model-q2.bin           # 2-bit 量化模型
│   ├── model-q4.bin           # 4-bit 量化模型
│   └── model-q8.bin           # 8-bit 量化模型
└── lora/
    ├── node-{id}.json         # 每节点 LoRA 适配器
    └── ...
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| Node.js `fs` | 内置 | 文件读写 |
| Node.js `path` | 内置 | 路径解析 |
| Node.js `https` | 内置 | Seed HTTPS 通信 |
| Node.js `util.parseArgs` | 内置 (Node ≥18.3) | CLI 参数解析 |
| Node.js `dgram` | 内置 | UDP 实时采集（可选） |
| `vendor/ruvector/npm/packages/ruvllm/src/*` | 外部 | ruvllm 训练框架（contrastive/training/lora/sona/export） |
| Cognitum Seed 设备 | 硬件/网络 | 通过 `https://169.254.42.1:8443` 提供传感器数据（可选，CSI-only 回退时不需要） |
| CSI JSONL 数据文件 | 数据 | `data/recordings/*.csi.jsonl`，包含 `feature`/`vitals`/`raw_csi` 帧 |

### 5.2 外部交互图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    scripts/train-camera-free.js                         │
├─────────────────────────────────────────────────────────────────────────┤
│  Input:                                                                 │
│    • CSI JSONL files (data/recordings/*.csi.jsonl)                      │
│    • Optional: UDP 5006 live stream                                     │
│    • Optional: Cognitum Seed HTTPS API (169.254.42.1:8443)              │
│                                                                         │
│  Processing:                                                            │
│    • loadCsiData() → features[], vitals[], rawCsi[]                     │
│    • SeedClient.probe() → streamSensors() / getBoundary() / getCoherence│
│    • collectMultiModalData() → timeline[]                               │
│    • generateWeakLabels() → weak labels (presence, poseProxy5, ...)     │
│    • generateTriplets() + generateMultiModalTriplets() → triplets[]     │
│    • CsiEncoder.encodeBatch() → embeddings[]                            │
│    • ContrastiveTrainer.train() + manual gradient update                │
│    • LoraAdapter + TrainingPipeline → task heads                        │
│    • PoseDecoder5.trainStep() → 5 keypoints                             │
│    • interpolateTo17Keypoints() → COCO 17                               │
│    • Self-refinement loop → pseudo-labels                               │
│    • LoraManager + quantizeWeights() + EwcManager                       │
│                                                                         │
│  Output:                                                                │
│    • models/csi-camerafree/ (SafeTensors, JSON, RVF, quantized, LoRA)   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **vendor/ruvector 模块缺失** | 🔴 高 | `vendor/ruvector/npm/packages/ruvllm/src/` 目录为空，运行时会因 `require()` 失败而崩溃。需要确认 git submodule 是否已初始化或模块是否已构建。 |
| **弱标签噪声** | 🟡 中 | `generateWeakLabels` 基于启发式规则，PIR 误触发、温湿度漂移、RSSI 多径效应都会导致错误标签，影响 pose decoder 训练质量。 |
| **自精炼收敛性不确定** | 🟡 中 | pseudo-labeling 可能放大初始模型的偏差（confirmation bias），若初始 pose decoder 质量差，精炼可能适得其反。 |
| **骨骼约束硬编码** | 🟡 中 | `CONFIG.skeleton` 中的骨长基于 5m 房间假设，不同房间尺寸下约束可能过紧或过松。 |
| **Seed 连接失败静默回退** | 🟢 低 | Seed 不可用时自动回退 CSI-only 模式，但用户可能未意识到丢失了 7 个监督信号（从 10 降到 3）。 |
| **量化误差累积** | 🟢 低 | 2-bit 量化 RMSE 可能较大，对 pose 回归这种精细任务影响更明显。 |
| **SSE 流解析脆弱** | 🟢 低 | `streamSensors` 手动解析 SSE 数据行，若 Seed 返回格式变化会静默丢失事件。 |
| **内存泄漏风险** | 🟢 低 | `collectMultiModalData` 中 `sensorEvents`、`boundarySnapshots`、`coherenceSnapshots` 全部驻留内存，长时间采集（如 120s）可能累积大量数据。 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 无数据文件 | `resolveGlob` 返回空数组 → `console.error` + `process.exit(1)` |
| feature 帧数 < 500 | 自动尝试 UDP 5006 采集 60s，失败则继续 |
| Seed 不可达 | 静默回退 `buildCsiOnlyTimeline`，仅使用 3 个监督信号 |
| 无 triplet 生成 | `process.exit(1)` |
| pose 训练样本 < 10 | 跳过 pose decoder 训练和自精炼 |
| 自精炼 confident predictions < 5 | 提前终止精炼循环 |
| 单节点数据 | cross-node triplet 和 cross-node augmentation 自动跳过 |

### 6.3 改进建议

| 优先级 | 建议 | 理由 |
|--------|------|------|
| **P0** | 修复 vendor/ruvector 依赖 | 当前目录为空，脚本无法运行。建议检查 `.gitmodules` 并执行 `git submodule update --init`。 |
| **P1** | 增加弱标签质量评估 | 目前仅统计 `confidence > 0.3` 的帧数，建议增加与人工标注子集的对比验证（如 mAP、presence accuracy）。 |
| **P1** | 引入不确定性估计 | 为 `PoseDecoder5` 输出增加不确定性（如 Monte Carlo Dropout 或 ensemble variance），帮助过滤低质量 pseudo-labels。 |
| **P2** | 自适应骨骼约束 | 根据房间实际尺寸（可从 Seed 配置或校准数据获取）动态调整 `CONFIG.skeleton` 中的骨长参数。 |
| **P2** | Seed 数据缓存机制 | 多次运行训练时，可缓存 Seed 传感器数据到本地 JSON，避免重复 HTTPS 请求。 |
| **P2** | 量化感知训练 (QAT) | 当前是训练后量化（PTQ），建议在 `PoseDecoder5` 训练中模拟量化噪声，提升低 bit-width 下的 pose 精度。 |
| **P3** | 并行化三元组生成 | `generateTriplets` 和 `generateMultiModalTriplets` 是 CPU 密集型 O(n²) 操作，可考虑 Worker Threads 并行化。 |
| **P3** | 增加单元测试 | 当前无测试覆盖，建议为 `generateWeakLabels`、`interpolateTo17Keypoints`、`quantizeWeights` 等核心函数添加测试。 |

---

## 7. 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | ~2489 行 |
| 函数/类数量 | ~25 个（含 5 个 class：SeedClient、CsiEncoder、PresenceHead、PoseDecoder5） |
| 主流程步骤 | 12 步 |
| CLI 参数 | 12 个（含 `--no-seed`、`--seed-url`、`--seed-token`、`--self-refine` 等 camera-free 专用参数） |
| 弱标签信号源 | 10 种（Seed 模式）/ 3 种（CSI-only 模式） |
| 三元组类型 | 7 种 |
| 量化档位 | 3 种（2/4/8-bit） |

---

*文档结束*
