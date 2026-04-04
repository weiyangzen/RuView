# csi-spectrogram.js 深度研究文档

## 1. 场景与职责

### 1.1 定位

`csi-spectrogram.js` 是 ADR-076 (CSI Spectrogram Embeddings) 的实现脚本，将原始 CSI 帧转换为 128 维 CNN 嵌入向量，通过将子载波×时间矩阵视为灰度语谱图图像进行处理。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 语谱图构建 | 将 CSI 帧序列转换为子载波×时间矩阵 |
| CNN 嵌入提取 | 使用 @ruvector/cnn WASM 模块提取 128 维特征 |
| ASCII 可视化 | 在终端显示语谱图 |
| kNN 搜索 | 在内存中存储嵌入并执行相似性搜索 |
| Seed 集成 | 将嵌入向量发送到 Cognitum Seed RVF 存储 |
| 实时/文件模式 | 支持 UDP 实时流和 `.csi.jsonl` 文件处理 |

### 1.3 使用场景

```bash
# 文件模式 + ASCII 可视化
node scripts/csi-spectrogram.js --file data/recordings/pretrain-1775182186.csi.jsonl --ascii

# 实时模式 + Seed 集成
node scripts/csi-spectrogram.js --live --port 5006 --ingest --seed-url https://169.254.42.1:8443

# kNN 搜索
node scripts/csi-spectrogram.js --file data/recordings/pretrain-1775182186.csi.jsonl --knn 5

# JSON 输出
node scripts/csi-spectrogram.js --file FILE --json
```

---

## 2. 功能点目的

### 2.1 解决的核心问题

当前 8 维手工特征向量的局限性：
1. **无子载波级信息** — 无法区分频率选择性衰落与宽带衰落
2. **无时间模式编码** — 步行步态（周期性）与随机运动看起来相同
3. **无 2D 结构** — 房间指纹被压缩为 8 个数字
4. **kNN 区分能力低** — 8 维超球面表面积有限

### 2.2 语谱图嵌入的优势

| 特性 | 8-dim 手工特征 | 128-dim CNN 嵌入 |
|------|---------------|------------------|
| 子载波结构 | 丢失 | 保留 |
| 时间模式 | 丢失 | 保留（20 帧窗口） |
| 计算时间 | ~0.1ms | ~5ms |
| 存储/向量 | 32 字节 | 512 字节 |
| kNN 区分能力 | 低 | 高 |

---

## 3. 具体技术实现

### 3.1 语谱图窗口类

```javascript
class SpectrogramWindow {
  constructor(nSubcarriers, windowSize) {
    this.nSubcarriers = nSubcarriers;  // 子载波数 (通常 64)
    this.windowSize = windowSize;      // 时间帧数 (默认 20)
    this.frames = [];                  // Float32Array[] 环形缓冲区
    this.totalPushed = 0;
  }

  push(amplitudes) {
    // 填充或截断到预期大小
    if (amplitudes.length !== this.nSubcarriers) {
      const padded = new Float32Array(this.nSubcarriers);
      padded.set(amplitudes.subarray(0, Math.min(amplitudes.length, this.nSubcarriers)));
      this.frames.push(padded);
    } else {
      this.frames.push(new Float32Array(amplitudes));
    }
    
    // 保持窗口大小
    if (this.frames.length > this.windowSize) {
      this.frames.shift();
    }
    this.totalPushed++;
  }

  isFull() {
    return this.frames.length >= this.windowSize;
  }
}
```

### 3.2 灰度语谱图生成

```javascript
toGrayscale() {
  const h = this.nSubcarriers;  // 行 = 子载波
  const w = this.windowSize;    // 列 = 时间
  const pixels = new Uint8Array(h * w);

  // 1. 在整个窗口上找到 min/max 进行归一化
  let min = Infinity;
  let max = -Infinity;
  for (let t = 0; t < w; t++) {
    const frame = this.frames[t];
    for (let sc = 0; sc < h; sc++) {
      const v = frame[sc];
      if (v < min) min = v;
      if (v > max) max = v;
    }
  }

  // 2. 归一化到 0-255
  const range = max - min || 1;
  for (let sc = 0; sc < h; sc++) {
    for (let t = 0; t < w; t++) {
      const v = this.frames[t][sc];
      pixels[sc * w + t] = Math.round(255 * (v - min) / range);
    }
  }

  return { pixels, width: w, height: h };
}
```

### 3.3 CNN 输入准备

```javascript
toCnnInput() {
  const { pixels, width, height } = this.toGrayscale();
  const out = new Uint8Array(CNN_INPUT_SIZE * CNN_INPUT_SIZE * 3);

  // 最近邻上采样到 224x224
  for (let y = 0; y < CNN_INPUT_SIZE; y++) {
    const srcY = Math.min(Math.floor(y * height / CNN_INPUT_SIZE), height - 1);
    for (let x = 0; x < CNN_INPUT_SIZE; x++) {
      const srcX = Math.min(Math.floor(x * width / CNN_INPUT_SIZE), width - 1);
      const gray = pixels[srcY * width + srcX];
      const dstIdx = (y * CNN_INPUT_SIZE + x) * 3;
      out[dstIdx] = gray;      // R
      out[dstIdx + 1] = gray;  // G
      out[dstIdx + 2] = gray;  // B
    }
  }

  return out;
}
```

### 3.4 CNN 嵌入器初始化

```javascript
async function initCnn() {
  if (cnnInitialized) return;

  // 直接从 vendor 加载 WASM 绑定
  const wasmPath = path.resolve(
    __dirname, '..', 'vendor', 'ruvector', 'npm', 'packages', 'ruvector-cnn'
  );
  const wasmModule = require(path.join(wasmPath, 'ruvector_cnn_wasm.js'));
  const wasmBuffer = fs.readFileSync(path.join(wasmPath, 'ruvector_cnn_wasm_bg.wasm'));
  await wasmModule.default(wasmBuffer);

  // 配置嵌入器
  const config = new wasmModule.EmbedderConfig();
  config.input_size = CNN_INPUT_SIZE;    // 224
  config.embedding_dim = EMBED_DIM;      // 128
  config.normalize = true;

  // 保存维度（构造函数会消耗 config）
  const savedDim = EMBED_DIM;
  const inner = new wasmModule.WasmCnnEmbedder(config);

  // 包装为兼容接口
  cnnEmbedder = {
    _inner: inner,
    embeddingDim: savedDim,
    extract(imageData, width, height) {
      return new Float32Array(inner.extract(imageData, width, height));
    },
    cosineSimilarity(a, b) {
      return inner.cosine_similarity(a, b);
    },
  };

  cnnInitialized = true;
}
```

### 3.5 嵌入提取

```javascript
function extractEmbedding(window) {
  const rgbPixels = window.toCnnInput();  // 224x224x3 = 150,528 bytes
  return cnnEmbedder.extract(rgbPixels, CNN_INPUT_SIZE, CNN_INPUT_SIZE);
}
```

### 3.6 嵌入存储与 kNN 搜索

```javascript
class EmbeddingStore {
  constructor() {
    this.entries = [];  // { embedding: Float32Array, timestamp, nodeId, windowIdx }
  }

  add(embedding, meta) {
    this.entries.push({ embedding, ...meta });
  }

  knn(query, k) {
    const scores = this.entries.map((entry, index) => ({
      index,
      similarity: cosineSimilarity(query, entry.embedding),
      timestamp: entry.timestamp,
      nodeId: entry.nodeId,
      windowIdx: entry.windowIdx,
    }));
    scores.sort((a, b) => b.similarity - a.similarity);
    return scores.slice(0, k);
  }
}

function cosineSimilarity(a, b) {
  let dot = 0, normA = 0, normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  const denom = Math.sqrt(normA) * Math.sqrt(normB);
  return denom > 0 ? dot / denom : 0;
}
```

### 3.7 Cognitum Seed 集成

```javascript
async function ingestToSeed(embedding, meta) {
  const seedUrl = args['seed-url'];
  const token = args['seed-token'] || process.env.SEED_TOKEN;
  
  const payload = JSON.stringify({
    store: 'csi-spectrograms',
    vectors: [{
      id: `spectrogram-${meta.nodeId}-${meta.windowIdx}`,
      values: Array.from(embedding),
      metadata: {
        node_id: meta.nodeId,
        timestamp: meta.timestamp,
        window_idx: meta.windowIdx,
        rssi: meta.rssi,
        subcarriers: meta.nSubcarriers,
      },
    }],
  });

  return new Promise((resolve, reject) => {
    const url = new URL('/v1/vectors/upsert', seedUrl);
    const req = https.request(url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}`,
        'Content-Length': Buffer.byteLength(payload),
      },
      rejectUnauthorized: false,  // 自签名证书
    }, (res) => {
      let body = '';
      res.on('data', (chunk) => body += chunk);
      res.on('end', () => {
        if (res.statusCode >= 200 && res.statusCode < 300) {
          resolve(JSON.parse(body));
        } else {
          reject(new Error(`Seed HTTP ${res.statusCode}: ${body}`));
        }
      });
    });
    req.on('error', reject);
    req.write(payload);
    req.end();
  });
}
```

### 3.8 ASCII 语谱图可视化

```javascript
function printAsciiSpectrogram(window, meta = {}) {
  const { pixels, width, height } = window.toGrayscale();

  // 下采样行以适应终端（最大 32 行）
  const maxRows = Math.min(height, 32);
  const rowStep = Math.ceil(height / maxRows);

  // 8 级强度字符
  const BARS = [' ', '\u2581', '\u2582', '\u2583', '\u2584', '\u2585', '\u2586', '\u2587', '\u2588'];

  const lines = [];
  lines.push(`--- Spectrogram [${height}sc x ${width}t] node=${meta.nodeId || '?'} rssi=${meta.rssi || '?'} ---`);

  for (let r = 0; r < maxRows; r++) {
    const sc = r * rowStep;
    const label = String(sc).padStart(3);
    let row = `sc${label} |`;
    for (let t = 0; t < width; t++) {
      const v = pixels[sc * width + t];
      const level = Math.min(Math.floor(v / 29), BARS.length - 1);
      row += BARS[level];
    }
    row += '|';
    lines.push(row);
  }

  lines.push(`       ${''.padStart(width + 2, '-')}`);
  lines.push(`       t=0${''.padStart(width - 6)}t=${width - 1}`);
  console.log(lines.join('\n'));
}
```

### 3.9 文件处理流程

```javascript
async function processFile(filePath) {
  await initCnn();
  const store = new EmbeddingStore();
  const windows = new Map();  // nodeId -> SpectrogramWindow

  const rl = readline.createInterface({
    input: fs.createReadStream(filePath),
    crlfDelay: Infinity,
  });

  for await (const line of rl) {
    let frame = JSON.parse(line);
    const nodeId = frame.node_id || 0;
    const nSubcarriers = frame.subcarriers || 64;
    const iqHex = frame.iq_hex || '';

    // 解析 I/Q 数据
    const amplitudes = parseIqHex(iqHex, nSubcarriers);

    // 获取或创建窗口
    if (!windows.has(nodeId)) {
      windows.set(nodeId, new SpectrogramWindow(nSubcarriers, WINDOW_SIZE));
    }
    const win = windows.get(nodeId);
    win.push(amplitudes);

    // 窗口满且满足步长条件时处理
    if (win.isFull() && (win.totalPushed - WINDOW_SIZE) % STRIDE === 0) {
      const t0 = Date.now();
      const embedding = extractEmbedding(win);
      const embedMs = Date.now() - t0;

      const meta = { timestamp: frame.timestamp, nodeId, windowIdx, ... };
      store.add(embedding, meta);

      // ASCII 可视化
      if (args.ascii) printAsciiSpectrogram(win, meta);

      // kNN 搜索
      if (KNN_K > 0 && store.size > 1) {
        const neighbors = store.knn(embedding, KNN_K + 1);
        const results = neighbors.filter(n => n.windowIdx !== windowCount).slice(0, KNN_K);
      }

      // Seed 集成
      if (args.ingest) {
        await ingestToSeed(embedding, meta);
      }

      windowCount++;
    }
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 关键功能 |
|------|------|----------|
| `scripts/csi-spectrogram.js` | 672 | 主脚本 |
| `vendor/ruvector/npm/packages/ruvector-cnn/` | - | CNN WASM 模块 |
| `docs/adr/ADR-076-csi-spectrogram-embeddings.md` | 259 | 算法 ADR |

### 4.2 关键类与函数

```
SpectrogramWindow
├── push(amplitudes)              # 添加帧到窗口
├── isFull()                      # 检查窗口是否满
├── toGrayscale()                 # 生成灰度语谱图
└── toCnnInput()                  # 上采样到 224x224 RGB

initCnn()                         # 初始化 WASM CNN
extractEmbedding(window)          # 提取 128-dim 嵌入

EmbeddingStore
├── add(embedding, meta)          # 存储嵌入
└── knn(query, k)                 # kNN 搜索

ingestToSeed(embedding, meta)     # 发送到 Cognitum Seed

parseIqHex(iqHex, nSub)           # 解析 I/Q 十六进制
parseBinaryFrame(buf)             # 解析 ADR-018 二进制帧
printAsciiSpectrogram(window)     # ASCII 可视化
```

### 4.3 数据流

```
CSI Frames (UDP/JSONL)
       │
       v
┌─────────────────┐
│ SpectrogramWindow│  20-frame sliding window
│   64sc x 20t    │
└────────┬────────┘
         │
         v
┌─────────────────┐
│  toGrayscale()   │  Normalize to 0-255
│   64 x 20        │
└────────┬────────┘
         │
         v
┌─────────────────┐
│   toCnnInput()   │  Upsample to 224x224
│  224 x 224 x 3   │  Nearest neighbor
└────────┬────────┘
         │
         v
┌─────────────────┐
│  CNN Embedder    │  @ruvector/cnn WASM
│   128-dim output │  ~5ms latency
└────────┬────────┘
         │
    ┌────┴────┐
    v         v
Embedding   Seed Ingest
Store       (HTTPS)
(kNN)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 类型 |
|------|------|------|
| Node.js | 运行时 | 系统 |
| @ruvector/cnn | CNN 嵌入 | 内部 vendor |
| ESP32 节点 | CSI 数据源 | 硬件 |
| Cognitum Seed | 向量存储 | 硬件/服务 |

### 5.2 协议依赖

| 协议/格式 | 来源 | 说明 |
|-----------|------|------|
| ADR-018 | `docs/adr/ADR-018-esp32-dev-implementation.md` | 原始 CSI 二进制帧 |
| ADR-069 | `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` | Seed 集成 |
| ADR-076 | `docs/adr/ADR-076-csi-spectrogram-embeddings.md` | 语谱图嵌入规范 |

### 5.3 相关脚本

| 脚本 | 关系 |
|------|------|
| `scripts/csi-graph-visualizer.js` | 共享 CSI 解析逻辑 |
| `scripts/device-fingerprint.js` | 共享嵌入存储模式 |
| `scripts/seed_csi_bridge.py` | 共享 Seed 集成逻辑 |

### 5.4 网络交互

```
ESP32 Node(s) ──UDP 5006──> csi-spectrogram.js
                                    │
                    ┌───────────────┼───────────────┐
                    v               v               v
              ASCII Output    Embedding Store    Seed HTTPS
              (Terminal)      (In-memory kNN)    (169.254.42.1:8443)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| WASM 初始化延迟 | 首次调用慢 | 预初始化，缓存实例 |
| CNN 模型大 (900KB) | 下载时间 | 本地缓存，离线使用 |
| 上采样失真 | 64x20 → 224x224 信息损失 | 使用最近邻保留离散结构 |
| Seed 证书验证 | 自签名证书问题 | `rejectUnauthorized: false` |
| 内存增长 | 嵌入存储无上限 | 定期清理或限制条目数 |

### 6.2 边界条件

| 边界 | 当前行为 | 建议 |
|------|----------|------|
| 窗口未满 | 跳过处理 | 正确 |
| I/Q 数据缺失 | 跳过帧 | 正确 |
| 子载波数不匹配 | 填充/截断 | 添加警告日志 |
| Seed 不可达 | 报错但继续 | 添加重试和队列 |
| 嵌入维度不匹配 | 运行时错误 | 预检查维度 |

### 6.3 改进建议

1. **原生尺寸 CNN**: 训练 64x20 输入的专用 CNN，避免上采样
2. **增量嵌入**: 使用滑动窗口的增量更新，避免重复计算
3. **GPU 加速**: 使用 WebGL/WebGPU 加速 CNN 推理
4. **持久化存储**: 将嵌入存储到 SQLite 或 LevelDB
5. **批量 Seed 上传**: 累积多个嵌入后批量上传
6. **嵌入压缩**: 使用量化（FP16/INT8）减少存储

### 6.4 性能优化

| 优化点 | 当前 | 目标 |
|--------|------|------|
| CNN 推理 | ~5ms | <2ms (GPU) |
| 上采样 | O(224²) | 跳过（原生 CNN） |
| 余弦相似度 | O(n×d) | 使用 HNSW 索引 |
| 内存使用 | 无限制 | LRU 缓存 |

### 6.5 扩展应用

```javascript
// 异常检测
function detectAnomaly(embedding, store, threshold = 0.3) {
  const neighbors = store.knn(embedding, 5);
  const avgSimilarity = neighbors.reduce((s, n) => s + n.similarity, 0) / neighbors.length;
  return avgSimilarity < threshold;  // 低相似度 = 异常
}

// 房间指纹识别
function fingerprintRoom(embeddings) {
  // 计算嵌入的中心点
  const centroid = new Float32Array(EMBED_DIM);
  for (const emb of embeddings) {
    for (let i = 0; i < EMBED_DIM; i++) centroid[i] += emb[i];
  }
  for (let i = 0; i < EMBED_DIM; i++) centroid[i] /= embeddings.length;
  return centroid;
}
```

### 6.6 与图 Transformer 的集成

ADR-076 提到的多节点融合：

```javascript
// scripts/mesh-graph-transformer.js（规划中）
// 两个节点的嵌入融合
function fuseEmbeddings(emb1, emb2, correlation) {
  // 图注意力机制
  const edgeWeight = correlation;  // 跨节点相关性
  // 使用 @ruvector/graph-wasm 进行注意力计算
}
```
