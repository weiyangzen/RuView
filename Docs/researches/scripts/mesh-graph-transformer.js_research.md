# mesh-graph-transformer.js 深度研究文档

## 场景与职责

`mesh-graph-transformer.js` 是 WiFi-DensePose 项目中实现多节点 CSI 数据图注意力融合的核心组件，实现了 ADR-076 中定义的"CSI 频谱图嵌入 + 图 Transformer"架构。该脚本将多个 ESP32 节点的 CSI 观测构建为图结构，通过图注意力机制融合多视角特征向量，生成统一的多节点感知表示。

**核心职责：**
1. 从多个 ESP32 节点接收 CSI 数据（UDP 实时流或 JSONL 回放）
2. 提取 8 维手工特征或 128 维 CNN 嵌入作为节点特征
3. 计算节点间的皮尔逊相关系数作为边权重
4. 应用多头图注意力机制融合多节点特征
5. 生成融合后的特征向量用于下游任务
6. 可选：将图结构持久化到 @ruvector/graph-wasm 数据库

**架构价值：**
- **多视角融合**: 自动学习信任哪个节点（基于信号质量动态加权）
- **遮挡鲁棒性**: 单节点被遮挡时，其他节点可补偿
- **空间感知**: 边权重编码节点间 CSI 观测的一致性

---

## 功能点目的

### 1. 特征提取
- **目的**: 将原始 CSI 数据转换为固定维度的特征向量
- **模式**:
  - **8-dim 手工特征**: 均值、方差、最大幅度、相位均值、相位方差、带宽、频谱质心、RSSI
  - **128-dim CNN 嵌入**: 通过 @ruvector/cnn 提取频谱图特征（当前为占位实现）

### 2. 图结构构建
- **目的**: 将多节点 CSI 观测建模为图
- **节点**: 每个 ESP32 节点 = 一个图节点，带特征向量
- **边**: 节点对之间的皮尔逊相关系数作为边权重
- **动态更新**: 每 WINDOW_SIZE 帧更新一次图结构

### 3. 图注意力融合
- **目的**: 学习节点间的重要性权重，生成融合表示
- **机制**: GATv2 风格的多头图注意力
- **数学**:
  ```
  attention_ij = softmax(Q_i · K_j / sqrt(d) + edge_weight_bias)
  output_i = sum_j(attention_ij · V_j)
  fused = mean_pooling(output_i for all i)
  ```

### 4. 持久化存储（可选）
- **目的**: 将图结构保存到 @ruvector/graph-wasm 数据库
- **用途**: 历史查询、模式分析、可视化

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                mesh-graph-transformer.js 执行流程                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  初始化                                                          │
│  ├── 解析 CLI 参数 (--file/--live, --dim, --heads, --window)    │
│  ├── 初始化可选的 graph-wasm 数据库                              │
│  └── 创建 MeshGraph 实例                                         │
│      ├── featDim: 8 或 128                                      │
│      ├── numHeads: 默认 4                                        │
│      └── attention: GraphAttentionLayer                          │
│                                                                  │
│  数据接收循环                                                    │
│  ├── Live 模式: UDP 5006 监听                                   │
│  │   ├── 解析 ADR-018 二进制帧                                  │
│  │   │   ├── Magic: 0xC5110001                                  │
│  │   │   ├── Node ID, RSSI, nSubcarriers, freqMhz              │
│  │   │   └── I/Q → 幅度: sqrt(I² + Q²)                         │
│  │   └── 备选: JSON 解析                                        │
│  └── File 模式: JSONL 逐行读取                                  │
│      └── 解析 iq_hex → 幅度                                     │
│                                                                  │
│  特征提取                                                        │
│  ├── IF FEAT_DIM === 8:                                         │
│  │   └── extract8DimFeatures(amplitudes, rssi)                 │
│  │       ├── 统计特征: mean, variance, maxAmp                  │
│  │       ├── 相位特征: phaseMean, phaseVariance (占位)         │
│  │       ├── 频谱特征: bandwidth, centroid                     │
│  │       └── 信号特征: normalized RSSI                         │
│  └── ELSE (128-dim):                                            │
│      └── 8-dim 特征填充到 128 维（CNN 占位）                    │
│                                                                  │
│  图更新                                                          │
│  ├── mesh.updateNode(nodeId, features, amplitudes, rssi, ts)   │
│  └── 每 WINDOW_SIZE 帧执行融合:                                 │
│      └── IF mesh.nodes.size >= 2:                               │
│          └── mesh.fuse()                                        │
│                                                                  │
│  图注意力融合 (mesh.fuse)                                        │
│  ├── 获取排序后的节点 ID 列表                                    │
│  ├── 提取特征向量数组                                            │
│  ├── computeEdgeWeights()                                       │
│  │   └── 对所有节点对计算 pearsonCorrelation()                 │
│  │       └── cov(a,b) / (std(a) * std(b))                      │
│  ├── attention.forward(features, edgeWeights)                  │
│  │   ├── 投影到 Q, K, V: _matvec(Wq/k/v, features)            │
│  │   ├── 多头注意力计算                                         │
│  │   │   ├── scores[j] = dot(Q[i], K[j]) * scale + edge_bias  │
│  │   │   ├── softmax 归一化                                     │
│  │   │   └── headOut = sum(attn[j] * V[j])                    │
│  │   ├── 拼接多头输出                                           │
│  │   ├── 投影回输入维度: _matvec(Wo, concat)                  │
│  │   └── 均值池化生成融合向量                                    │
│  └── 返回: { fused, attentionWeights, nodeIds, edgeWeights }   │
│                                                                  │
│  输出/持久化                                                     │
│  ├── IF JSON_OUTPUT:                                            │
│  │   └── 打印 JSON 格式的融合结果                               │
│  ├── ELSE:                                                      │
│  │   └── 打印 ASCII 可视化                                      │
│  └── persistToGraphDb() (如果 graphDb 可用)                    │
│      ├── 创建/更新节点实体                                       │
│      └── 创建 CSI_CORRELATION 边                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 数据结构

**GraphAttentionLayer 内部状态:**
```javascript
{
  inputDim: 8 | 128,              // 输入特征维度
  numHeads: 4,                    // 注意力头数
  headDim: 2 | 32,                // 每头维度 = floor(inputDim / numHeads)
  
  // 投影权重 (Xavier 初始化)
  Wq: { data: Float32Array, rows: headDim*heads, cols: inputDim },
  Wk: { data: Float32Array, rows: headDim*heads, cols: inputDim },
  Wv: { data: Float32Array, rows: headDim*heads, cols: inputDim },
  Wo: { data: Float32Array, rows: inputDim, cols: headDim*heads },
  
  edgeBiasScale: 0.5              // 边权重偏置系数
}
```

**MeshGraph 内部状态:**
```javascript
{
  featDim: number,                // 特征维度
  nodes: Map<nodeId, {           // 节点存储
    features: Float32Array,       // D-dim 特征向量
    amplitudes: Float32Array,     // 原始幅度（用于相关计算）
    rssi: number,
    timestamp: number
  }>,
  attention: GraphAttentionLayer, // 注意力层实例
  fusionCount: number             // 融合计数
}
```

**融合结果结构:**
```javascript
{
  fused: Float32Array[FEAT_DIM],  // 融合后的特征向量
  attentionWeights: number[][],   // 注意力权重矩阵 [heads][nodes]
  nodeIds: number[],              // 节点 ID 列表
  edgeWeights: Map<string, number> // "i-j" -> 相关系数
}
```

### 核心算法

**1. 8 维特征提取:**
```javascript
function extract8DimFeatures(amplitudes, rssi) {
  const n = amplitudes.length;
  
  // 基本统计
  let sum = 0, sumSq = 0, maxAmp = 0;
  for (let i = 0; i < n; i++) {
    sum += amplitudes[i];
    sumSq += amplitudes[i] ** 2;
    maxAmp = Math.max(maxAmp, amplitudes[i]);
  }
  const mean = sum / n;
  const variance = sumSq / n - mean ** 2;
  
  // 带宽（高于噪声门的子载波比例）
  const noiseFloor = mean * 0.1;
  let bw = 0;
  for (let i = 0; i < n; i++) {
    if (amplitudes[i] > noiseFloor) bw++;
  }
  
  // 频谱质心
  let weightedSum = 0;
  for (let i = 0; i < n; i++) {
    weightedSum += i * amplitudes[i];
  }
  const centroid = sum > 0 ? weightedSum / sum : n / 2;
  
  return new Float32Array([
    mean,
    variance,
    maxAmp,
    0,                    // phaseMean (占位)
    0,                    // phaseVariance (占位)
    bw / n,               // normalized bandwidth
    centroid / n,         // normalized centroid
    Math.abs(rssi) / 100  // normalized RSSI
  ]);
}
```

**2. 皮尔逊相关系数:**
```javascript
function pearsonCorrelation(a, b) {
  const n = Math.min(a.length, b.length);
  
  let sumA = 0, sumB = 0, sumAB = 0, sumA2 = 0, sumB2 = 0;
  for (let i = 0; i < n; i++) {
    sumA += a[i];
    sumB += b[i];
    sumAB += a[i] * b[i];
    sumA2 += a[i] ** 2;
    sumB2 += b[i] ** 2;
  }
  
  const num = n * sumAB - sumA * sumB;
  const den = Math.sqrt((n * sumA2 - sumA ** 2) * (n * sumB2 - sumB ** 2));
  return den > 0 ? num / den : 0;
}
```

**3. 图注意力前向传播:**
```javascript
forward(nodeFeatures, edgeWeights) {
  const N = nodeFeatures.length;
  const D = this.headDim;
  const H = this.numHeads;
  const scale = 1 / Math.sqrt(D);
  
  // 投影到 Q, K, V
  const queries = nodeFeatures.map(f => this._matvec(this.Wq, f));
  const keys = nodeFeatures.map(f => this._matvec(this.Wk, f));
  const values = nodeFeatures.map(f => this._matvec(this.Wv, f));
  
  // 对每个节点计算注意力输出
  const nodeOutputs = [];
  for (let i = 0; i < N; i++) {
    const headOutputs = [];
    
    for (let h = 0; h < H; h++) {
      const hOff = h * D;
      
      // 计算注意力分数
      const scores = new Float32Array(N);
      for (let j = 0; j < N; j++) {
        let dot = 0;
        for (let d = 0; d < D; d++) {
          dot += queries[i][hOff + d] * keys[j][hOff + d];
        }
        // 添加边权重偏置
        const edgeKey = i < j ? `${i}-${j}` : `${j}-${i}`;
        const ew = edgeWeights.get(edgeKey) || 0;
        scores[j] = dot * scale + ew * this.edgeBiasScale;
      }
      
      // Softmax
      let maxScore = -Infinity;
      for (let j = 0; j < N; j++) maxScore = Math.max(maxScore, scores[j]);
      let sumExp = 0;
      const attn = new Float32Array(N);
      for (let j = 0; j < N; j++) {
        attn[j] = Math.exp(scores[j] - maxScore);
        sumExp += attn[j];
      }
      for (let j = 0; j < N; j++) attn[j] /= sumExp;
      
      // 加权求和
      const headOut = new Float32Array(D);
      for (let j = 0; j < N; j++) {
        for (let d = 0; d < D; d++) {
          headOut[d] += attn[j] * values[j][hOff + d];
        }
      }
      headOutputs.push(headOut);
    }
    
    // 拼接多头并投影
    const concat = new Float32Array(H * D);
    for (let h = 0; h < H; h++) concat.set(headOutputs[h], h * D);
    nodeOutputs.push(this._matvec(this.Wo, concat));
  }
  
  // 均值池化生成最终融合向量
  const fused = new Float32Array(this.inputDim);
  for (let i = 0; i < N; i++) {
    for (let d = 0; d < this.inputDim; d++) {
      fused[d] += nodeOutputs[i][d] / N;
    }
  }
  
  return { fused, attentionWeights };
}
```

---

## 关键代码路径与文件引用

### 核心类

| 类名 | 职责 | 关键方法 |
|------|------|---------|
| `GraphAttentionLayer` | 多头图注意力计算 | `_initWeights()`, `_matvec()`, `forward()` |
| `MeshGraph` | 图结构管理与融合 | `updateNode()`, `computeEdgeWeights()`, `fuse()` |

### 权重初始化（Xavier Uniform）

```javascript
_initWeights(rows, cols) {
  const limit = Math.sqrt(6 / (rows + cols));  // Xavier 初始化边界
  const w = new Float32Array(rows * cols);
  for (let i = 0; i < w.length; i++) {
    w[i] = (Math.random() * 2 - 1) * limit;
  }
  return { data: w, rows, cols };
}
```

### 相关 ADR

- **ADR-076**: CSI Spectrogram Embeddings（CSI 频谱图嵌入）
- **ADR-069**: Cognitum Seed CSI Pipeline
- **ADR-073**: Multi-Frequency Mesh Scan
- **GATv2**: Brody et al., "How Attentive are Graph Attention Networks?" (2021)

### 可选依赖

```javascript
// @ruvector/graph-wasm 持久化（可选）
const graphWasmPath = path.resolve(
  __dirname, '..', 'vendor', 'ruvector', 'npm', 'packages', 'graph-wasm'
);
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 用途 | 必需 |
|------|------|------|------|
| Node.js dgram | 内置 | UDP 通信 | 是 |
| Node.js fs | 内置 | 文件读写 | 是 |
| @ruvector/graph-wasm | 外部 | 图数据库持久化 | 否 |
| @ruvector/cnn | 外部 | CNN 特征提取（占位） | 否 |

### CLI 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--file` | string | - | JSONL 回放文件 |
| `--live` | boolean | false | Live UDP 模式 |
| `--port` | number | 5006 | UDP 端口 |
| `--dim` | number | 8 | 特征维度 (8 或 128) |
| `--heads` | number | 4 | 注意力头数 |
| `--window` | number | 20 | 融合窗口大小（帧数） |
| `--json` | boolean | false | JSON 输出 |
| `--limit` | number | ∞ | 处理帧数限制 |

### 网络协议

```
ESP32 Node 1 ──UDP 5006──┐
                          ├──► mesh-graph-transformer.js
ESP32 Node 2 ──UDP 5006──┘
                                │
                                ▼
                         ┌──────────────┐
                         │  Graph Fuse  │
                         │  Attention   │
                         └──────┬───────┘
                                │
                    ┌───────────┼───────────┐
                    ▼           ▼           ▼
              Cognitum    @ruvector/    Downstream
                 Seed      graph-wasm      Tasks
```

---

## 风险、边界与改进建议

### 风险分析

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| 单节点数据 | 无法融合（需≥2节点） | 中 | 检测并提示用户 |
| 节点时间不同步 | 相关计算偏差 | 低 | 添加时间对齐缓冲 |
| 128-dim CNN 未实现 | 高维特征为占位 | 高 | 集成 @ruvector/cnn |
| 注意力权重不稳定 | 融合质量波动 | 中 | 添加层归一化 |
| 内存泄漏 | 长期运行崩溃 | 低 | 定期清理旧节点数据 |

### 边界条件

1. **最小节点数**: 需要至少 2 个节点才能构建边
2. **特征维度**: 8-dim 必须能被 heads 整除（默认 8/4=2）
3. **窗口大小**: 默认 20 帧，太小导致融合频繁，太大导致延迟
4. **相关系数**: 边权重范围 [-1, 1]，但注意力机制可处理任意值

### 改进建议

1. **真正的 CNN 特征提取**
   ```javascript
   // 集成 @ruvector/cnn
   const { CnnEmbedder } = require('@ruvector/cnn');
   const embedder = new CnnEmbedder({ dim: 128 });
   const spectrogram = buildSpectrogram(amplitudesWindow);
   const features = embedder.embed(spectrogram);
   ```

2. **时间注意力**
   ```javascript
   // 添加时间维度注意力，处理时序 CSI 数据
   class TemporalGraphAttention {
     forward(nodeFeatures, temporalWindows) {
       // 同时考虑空间（节点间）和时间（历史帧）注意力
     }
   }
   ```

3. **动态图更新**
   ```javascript
   // 根据信号质量动态添加/移除节点
   if (node.rssi < -80) {
     this.nodes.delete(nodeId);  // 移除弱信号节点
   }
   ```

4. **注意力可视化**
   ```javascript
   // 生成注意力热力图
   function renderAttentionHeatmap(attentionWeights, nodeIds) {
     // ASCII 或 WebGL 可视化
   }
   ```

5. **增量学习**
   ```javascript
   // 在线更新注意力权重
   if (groundTruthAvailable) {
     this.attention.backward(loss);  // 反向传播更新
   }
   ```

6. **多跳邻居**
   ```javascript
   // 支持多跳邻居（当前仅直接邻居）
   const multiHopEdges = computeMultiHopAdjacency(adjMatrix, hops=2);
   ```

---

## 附录：使用示例

```bash
# Live 模式（8-dim 特征）
node scripts/mesh-graph-transformer.js --live --port 5006

# Live 模式（128-dim CNN 特征，占位实现）
node scripts/mesh-graph-transformer.js --live --port 5006 --dim 128 --heads 8

# File 模式（回放历史数据）
node scripts/mesh-graph-transformer.js --file data/recordings/pretrain-1775182186.csi.jsonl

# JSON 输出（用于下游处理）
node scripts/mesh-graph-transformer.js --live --json

# 限制处理帧数
node scripts/mesh-graph-transformer.js --file data.csi.jsonl --limit 1000
```

**输出示例:**
```
[live] Mesh graph transformer on UDP 0.0.0.0:5006
[live] Feature dim: 8, heads: 4, window: 20

[fusion 1] Graph: 2 nodes [1, 2]
  Edge 1->2: correlation=0.8234
  Attention (head 0): [0.512, 0.488]
  Fused: [0.4521, 0.1234, 0.7890, 0.3456, ...] (dim=8)

[fusion 2] nodes=1,2 corr=0.7912
```

**JSON 输出示例:**
```json
{
  "type": "fusion",
  "fusionIdx": 1,
  "nodeIds": [1, 2],
  "edgeWeights": {"0-1": 0.8234},
  "attentionWeights": [[0.512, 0.488]],
  "fused": [0.4521, 0.1234, 0.789, 0.3456, 0.5678, 0.9012, 0.2345, 0.6789]
}
```
