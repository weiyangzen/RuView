# 研究文档: csi-spectrogram.js

## 场景与职责

`csi-spectrogram.js` 是 ADR-076（CSI 频谱图嵌入管道）的核心实现脚本。它将 CSI（Channel State Information）子载波-时间矩阵视为灰度频谱图图像，通过 CNN 提取 128 维嵌入向量，用于环境指纹、异常检测和相似性搜索。

### 核心职责
1. **CSI 到频谱图转换**: 将原始 CSI 帧序列转换为灰度图像矩阵
2. **CNN 嵌入提取**: 使用 @ruvector/cnn WASM 模块生成 128 维向量
3. **kNN 相似性搜索**: 在内存中维护嵌入库，支持最近邻查询
4. **Cognitum Seed 集成**: 将嵌入向量发送到 Seed 的向量存储
5. **ASCII 可视化**: 终端频谱图渲染用于调试

### 应用场景
- **环境指纹识别**: 识别当前所在的房间/环境
- **活动分类**: 通过频谱图纹理区分行走、坐下、呼吸等活动
- **异常检测**: 检测与历史模式不符的 RF 环境变化
- **跨房间迁移**: 找到与当前环境最相似的训练房间

## 功能点目的

### 1. 频谱图表示
将 CSI 数据视为 2D 图像：
- **X 轴**: 时间（20 帧窗口）
- **Y 轴**: 子载波索引（通常 64）
- **像素值**: 归一化幅度（0-255）

这种表示保留了：
- 频率选择性衰落（金属物体导致的垂直暗带）
- 多普勒特征（人体运动产生的水平波纹）
- 多径结构（房间几何特征）
- 活动指纹（不同活动的独特 2D 纹理）

### 2. CNN 嵌入
使用预训练的 CNN 将 64x20 频谱图映射到 128 维向量：
- 输入: 224x224x3 RGB（最近邻上采样）
- 输出: 128 维 L2 归一化向量
- 延迟: ~5ms/窗口（现代硬件）

### 3. 多模式操作
- **文件模式**: 从 `.csi.jsonl` 录制文件批量处理
- **实时模式**: UDP 监听持续处理
- **ASCII 可视化**: 终端频谱图显示
- **Seed 集成**: HTTPS 向量存储

## 具体技术实现

### 关键数据结构

```javascript
// 频谱图窗口类
class SpectrogramWindow {
  nSubcarriers: number      // 子载波数量
  windowSize: number        // 时间窗口大小（默认 20 帧）
  frames: Float32Array[]    // 环形缓冲区
  totalPushed: number       // 总推送帧数（用于 stride 计算）
}

// 嵌入存储类（内存 kNN）
class EmbeddingStore {
  entries: Array<{
    embedding: Float32Array  // 128 维向量
    timestamp: number
    nodeId: number
    windowIdx: number
  }>
}

// CNN 嵌入器接口
{
  _inner: WasmCnnEmbedder   // WASM 实例
  embeddingDim: number      // 128
  extract(imageData, width, height): Float32Array
  cosineSimilarity(a, b): number
}
```

### 频谱图转换流程

```javascript
SpectrogramWindow.toGrayscale() {
  h = this.nSubcarriers  // 通常 64
  w = this.windowSize    // 默认 20
  pixels = new Uint8Array(h * w)
  
  // 1. 找到全局最小/最大值用于归一化
  min = Infinity, max = -Infinity
  for (t = 0; t < w; t++) {
    for (sc = 0; sc < h; sc++) {
      v = this.frames[t][sc]
      min = min(v, min)
      max = max(v, max)
    }
  }
  
  // 2. 归一化到 0-255
  range = max - min || 1
  for (sc = 0; sc < h; sc++) {
    for (t = 0; t < w; t++) {
      v = this.frames[t][sc]
      pixels[sc * w + t] = round(255 * (v - min) / range)
    }
  }
  
  return { pixels, width: w, height: h }
}

SpectrogramWindow.toCnnInput() {
  // 上采样到 224x224（CNN 输入大小）
  // 最近邻插值保持离散子载波结构
  out = new Uint8Array(224 * 224 * 3)
  
  for (y = 0; y < 224; y++) {
    srcY = floor(y * height / 224)
    for (x = 0; x < 224; x++) {
      srcX = floor(x * width / 224)
      gray = pixels[srcY * width + srcX]
      dstIdx = (y * 224 + x) * 3
      out[dstIdx] = gray      // R
      out[dstIdx + 1] = gray  // G
      out[dstIdx + 2] = gray  // B
    }
  }
  
  return out
}
```

### CNN 初始化（WASM 绑定）

```javascript
async function initCnn() {
  // 加载 WASM 模块
  wasmPath = 'vendor/ruvector/npm/packages/ruvector-cnn/'
  wasmModule = require(wasmPath + 'ruvector_cnn_wasm.js')
  wasmBuffer = fs.readFileSync(wasmPath + 'ruvector_cnn_wasm_bg.wasm')
  await wasmModule.default(wasmBuffer)
  
  // 配置嵌入器
  config = new wasmModule.EmbedderConfig()
  config.input_size = 224
  config.embedding_dim = 128
  config.normalize = true
  
  // 保存维度（构造函数会消耗 config 指针）
  savedDim = 128
  inner = new wasmModule.WasmCnnEmbedder(config)
  
  // 包装为兼容接口
  cnnEmbedder = {
    _inner: inner,
    embeddingDim: savedDim,
    extract(imageData, width, height) {
      return new Float32Array(inner.extract(imageData, width, height))
    },
    cosineSimilarity(a, b) {
      return inner.cosine_similarity(a, b)
    }
  }
}
```

### 嵌入提取流程

```javascript
function extractEmbedding(window) {
  rgbPixels = window.toCnnInput()  // 224x224x3
  return cnnEmbedder.extract(rgbPixels, 224, 224)  // 128-dim
}
```

### kNN 相似性搜索

```javascript
EmbeddingStore.knn(query, k) {
  // 计算与所有历史嵌入的余弦相似度
  scores = this.entries.map((entry, index) => ({
    index,
    similarity: cosineSimilarity(query, entry.embedding),
    ...entry  // 复制元数据
  }))
  
  // 降序排序并取 top-k
  scores.sort((a, b) => b.similarity - a.similarity)
  return scores.slice(0, k)
}

function cosineSimilarity(a, b) {
  dot = 0, normA = 0, normB = 0
  for (i = 0; i < a.length; i++) {
    dot += a[i] * b[i]
    normA += a[i] * a[i]
    normB += b[i] * b[i]
  }
  denom = sqrt(normA) * sqrt(normB)
  return denom > 0 ? dot / denom : 0
}
```

### Cognitum Seed 集成

```javascript
async function ingestToSeed(embedding, meta) {
  payload = JSON.stringify({
    store: 'csi-spectrograms',
    vectors: [{
      id: `spectrogram-${meta.nodeId}-${meta.windowIdx}`,
      values: Array.from(embedding),
      metadata: {
        node_id: meta.nodeId,
        timestamp: meta.timestamp,
        window_idx: meta.windowIdx,
        rssi: meta.rssi,
        subcarriers: meta.nSubcarriers
      }
    }]
  })
  
  return new Promise((resolve, reject) => {
    req = https.request({
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}`
      },
      rejectUnauthorized: false  // 自签名证书
    }, (res) => {
      // 处理响应...
    })
    req.write(payload)
    req.end()
  })
}
```

## 关键代码路径与文件引用

### 本文件关键函数

| 函数/类 | 行号 | 职责 |
|---------|------|------|
| `parseIqHex()` | 82-92 | 解析 hex 编码的 I/Q 数据 |
| `parseBinaryFrame()` | 99-121 | 解析 ADR-018 二进制 UDP 包 |
| `SpectrogramWindow` | 127-217 | 频谱图窗口管理 |
| `printAsciiSpectrogram()` | 227-253 | ASCII 频谱图渲染 |
| `initCnn()` | 265-305 | WASM CNN 初始化 |
| `extractEmbedding()` | 312-315 | 提取 128 维嵌入 |
| `EmbeddingStore` | 321-350 | 内存嵌入存储和 kNN |
| `cosineSimilarity()` | 352-361 | 余弦相似度计算 |
| `ingestToSeed()` | 372-421 | Seed 向量存储上传 |
| `processFile()` | 427-537 | 文件模式主循环 |
| `processLive()` | 543-644 | 实时 UDP 模式 |

### 协议与格式

- **ADR-018**: 二进制 CSI 帧（magic 0xC5110001）
- **IQ Hex**: 4 字符/子载波（2 hex I + 2 hex Q）
- **Seed API**: `POST /v1/vectors/upsert`

### 相关 ADR

- **ADR-076**: `docs/adr/ADR-076-csi-spectrogram-embeddings.md` - 本脚本的理论基础
- **ADR-069**: `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` - Seed 集成
- **ADR-018**: `docs/adr/ADR-018-esp32-dev-implementation.md` - 数据包格式

### 相关脚本

- `scripts/mesh-graph-transformer.js` - 多节点图注意力融合
- `scripts/seed_csi_bridge.py` - Seed 桥接（8 维特征）

### 依赖库

- **@ruvector/cnn**: `vendor/ruvector/npm/packages/ruvector-cnn/`
  - WASM 文件: `ruvector_cnn_wasm_bg.wasm`
  - JS 绑定: `ruvector_cnn_wasm.js`

## 依赖与外部交互

### Node.js 内置模块
```javascript
const dgram = require('dgram')       // UDP socket
const fs = require('fs')             // 文件系统
const path = require('path')         // 路径操作
const readline = require('readline') // JSONL 读取
const { parseArgs } = require('util') // CLI 解析
const https = require('https')       // Seed HTTPS API
```

### 外部依赖
- **@ruvector/cnn WASM**: 预训练 CNN 嵌入模型（~900KB）

### 系统交互

```
模式 1: 文件处理
┌─────────────────┐    readline    ┌──────────────────┐
│ *.csi.jsonl     │ ──────────────> │ csi-spectrogram  │
│ (recorded CSI)  │                 │     .js          │
└─────────────────┘                 └────────┬─────────┘
                                             │
                    ┌────────────────────────┼────────────────────────┐
                    │                        │                        │
                    v                        v                        v
            ┌───────────────┐      ┌─────────────────┐      ┌─────────────────┐
            │  ASCII Viz    │      │  kNN Search     │      │  Seed Ingest    │
            │  (terminal)   │      │  (in-memory)    │      │  (HTTPS)        │
            └───────────────┘      └─────────────────┘      └─────────────────┘

模式 2: 实时 UDP
┌─────────────┐     UDP 5006      ┌──────────────────┐
│ ESP32 Node  │ ─────────────────> │ csi-spectrogram  │
│ (CSI data)  │   ADR-018 binary   │     .js          │
└─────────────┘                    └────────┬─────────┘
                                            │
                                            v
                              ┌─────────────────────────┐
                              │ CNN Embedding (WASM)    │
                              │ 64x20 -> 224x224 -> 128 │
                              └─────────────────────────┘
```

### CLI 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--file` | - | 输入录制文件 |
| `--live` | false | 启用 UDP 实时模式 |
| `--port` | 5006 | UDP 端口 |
| `--ascii` | false | 显示 ASCII 频谱图 |
| `--ingest` | false | 发送到 Seed |
| `--knn` | 0 | kNN 搜索的 k 值 |
| `--seed-url` | https://169.254.42.1:8443 | Seed API 地址 |
| `--seed-token` | $SEED_TOKEN | 认证令牌 |
| `--window` | 20 | 频谱图窗口大小（帧） |
| `--stride` | 10 | 窗口滑动步长 |
| `--dim` | 128 | 嵌入维度 |
| `--json` | false | JSON 输出格式 |
| `--limit` | ∞ | 处理帧数上限 |

## 风险、边界与改进建议

### 已知风险

1. **WASM 初始化延迟**
   - 首次加载 ~900KB WASM 文件需要数百毫秒
   - 缓解: 预初始化，不在请求时加载

2. **上采样计算浪费**
   - 64x20 -> 224x224 产生大量重复像素
   - ~95% 的计算浪费在重复数据上
   - 缓解: 训练原生 64x20 输入的轻量 CNN

3. **内存增长无界**
   - EmbeddingStore 持续增长直到进程退出
   - 长时间运行可能 OOM
   - 缓解: 实现 LRU 淘汰或定期清理

4. **Seed 证书验证**
   - `rejectUnauthorized: false` 禁用 TLS 验证
   - 存在中间人攻击风险
   - 缓解: 配置正确的 CA 证书

5. **单线程处理**
   - CNN 推理阻塞事件循环
   - 高帧率时可能丢包
   - 缓解: 使用 Worker Threads

### 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 最小窗口 | 1 帧 | 无法构建有意义的频谱图 |
| 最大子载波 | 256 | WASM 内存限制 |
| 嵌入维度 | 可配置 | 默认 128，支持 64-512 |
| Seed 批量 | 单次请求 | 当前逐条发送，效率低 |
| kNN 复杂度 | O(n) | 线性搜索，n>10000 时缓慢 |

### 改进建议

1. **批量 Seed 上传**
   ```javascript
   // 累积多个嵌入后批量上传
   batch = []
   if (batch.length >= 10) {
     await ingestBatch(batch)
     batch = []
   }
   ```

2. **近似 kNN 索引**
   ```javascript
   // 使用 HNSW 或 Annoy 替代线性搜索
   // 从 O(n) 降到 O(log n)
   const index = new HNSWIndex(128, 'cosine')
   ```

3. **流式窗口管理**
   ```javascript
   // 使用环形缓冲区避免频繁的 shift
   class RingBuffer {
     buffer = new Float32Array(maxSize * nSubcarriers)
     head = 0, tail = 0
     // O(1) push/pop
   }
   ```

4. **多线程 CNN**
   ```javascript
   // 使用 Worker Threads
   const { Worker } = require('worker_threads')
   const cnnWorker = new Worker('./cnn-worker.js')
   cnnWorker.postMessage({ imageData, width, height })
   ```

5. **增量频谱图更新**
   ```javascript
   // 只更新变化的列，而非重建整个窗口
   // 减少 toGrayscale 计算量
   ```

6. **对比学习微调**
   ```javascript
   // 在 CSI 数据上微调 CNN
   // 正样本: 同房间不同时间
   // 负样本: 不同房间
   // 损失: InfoNCE
   ```

### 测试建议

```bash
# 文件模式测试
node scripts/csi-spectrogram.js \
  --file data/recordings/pretrain-1775182186.csi.jsonl \
  --ascii \
  --knn 5

# 实时模式测试
node scripts/csi-spectrogram.js --live --port 5006 --ingest

# JSON 输出（用于管道）
node scripts/csi-spectrogram.js --file FILE --json > embeddings.jsonl

# 性能基准
node scripts/csi-spectrogram.js --file FILE --limit 1000 --json
```

### 性能基准

| 指标 | 目标值 | 说明 |
|------|--------|------|
| CNN 延迟 | < 10ms | 单窗口嵌入提取 |
| 文件处理 | > 100 窗口/秒 | 批量模式 |
| 内存占用 | < 500MB | 10K 嵌入存储 |
| kNN 查询 | < 100ms | 10K 嵌入库 |

---

**研究日期**: 2026-04-05  
**文件版本**: 基于仓库 HEAD  
**相关 ADR**: ADR-076, ADR-069, ADR-018  
**CNN 模型**: @ruvector/cnn v0.1.0
