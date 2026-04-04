# RuView Pose Fusion JS 模块研究文档

**研究范围**: `ui/pose-fusion/js/`  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05  
**文档版本**: v1.0

---

## 1. 场景与职责

### 1.1 模块定位

`ui/pose-fusion/js/` 是 RuView 双模态姿态估计演示系统的核心前端实现，负责在浏览器中实时融合**视频（视觉）**和**WiFi CSI（射频信号）**两种传感器数据，实现人体姿态估计与可视化。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **双模态数据采集** | 通过 WebRTC 获取摄像头视频流，通过 WebSocket 接收 CSI 数据 |
| **特征提取** | 使用 CNN + RuVector Attention 机制提取视频和 CSI 的嵌入向量 |
| **多模态融合** | 动态加权融合视频和 CSI 嵌入，基于信号质量调整置信度 |
| **姿态解码** | 将融合嵌入映射为 26 个关键点（17 COCO + 9 扩展） |
| **实时渲染** | 绘制骨骼叠加层、CSI 热力图、嵌入空间可视化 |
| **穿墙跟踪** | 当目标离开视频视野时，依靠 CSI 维持姿态估计 |

### 1.3 运行模式

系统支持三种运行模式：
- **dual** (默认): 视频 + CSI 双模态融合
- **video**: 仅视频模式（CSI 不参与）
- **csi**: 仅 CSI 模式（无需摄像头，实现穿墙感知）

---

## 2. 功能点目的

### 2.1 模块功能矩阵

| 文件 | 功能点 | 目的 |
|------|--------|------|
| `main.js` | 主控循环 | 协调各组件，管理生命周期，驱动渲染循环 |
| `video-capture.js` | 视频捕获 | 获取摄像头帧，计算亮度和运动分数，检测运动区域 |
| `csi-simulator.js` | CSI 模拟/接收 | 生成合成 CSI 数据或接收实时 WebSocket 数据 |
| `cnn-embedder.js` | 特征嵌入 | 提取图像/CSI 的 128 维嵌入向量 |
| `fusion-engine.js` | 嵌入融合 | 注意力加权融合，计算跨模态相似度 |
| `pose-decoder.js` | 姿态解码 | 从融合嵌入生成 26 个关键点坐标 |
| `canvas-renderer.js` | 画布渲染 | 绘制骨骼、热力图、嵌入空间可视化 |

### 2.2 关键功能详解

#### 2.2.1 运动区域检测 (`video-capture.js`)

**目的**: 从视频帧中定位人体运动区域，为姿态解码提供空间先验。

**实现要点**:
- 使用 10×8 网格对帧进行分区
- 计算每个单元的运动强度（帧间像素差）
- 识别运动质心，检测退出方向（用于穿墙跟踪）
- 输出: `{x, y, w, h, motionGrid, exitDirection}`

#### 2.2.2 CSI 数据处理 (`csi-simulator.js`)

**目的**: 提供 WiFi 信道状态信息，支持穿墙感知。

**双模式架构**:
```
Demo 模式: 基于视频运动生成合成 CSI（用于演示）
Live 模式: 通过 WebSocket 接收 ESP32 实时 CSI 数据
```

**ADR-018 协议支持**:
- Magic: `0xC5110001`
- 支持二进制帧和 JSON 帧
- 子载波数量: 52 (802.11n HT20)
- 时间窗口: 56 帧滑动窗口

#### 2.2.3 RuVector 注意力机制 (`cnn-embedder.js`)

**目的**: 使用 6 阶段注意力机制提取高质量特征嵌入。

**6 阶段流水线**:
1. **Flash Attention**: O(n) 高效预筛选
2. **Multi-Head Attention**: 全局空间推理
3. **Hyperbolic Attention**: 层级人体结构（Poincaré 球）
4. **Linear Attention**: O(n) 快速细节优化（手部/末端）
5. **MoE Attention**: 身体区域专家路由
6. **Local-Global Attention**: 局部细节 + 全局上下文

**WASM 加速**:
- 优先加载 `ruvector-attention-wasm` (v2.0.5)
- 降级到 `ruvector-cnn-wasm` (传统路径)
- 纯 JS 回退实现

#### 2.2.4 双模态融合 (`fusion-engine.js`)

**目的**: 动态结合视频和 CSI 嵌入，获得比单模态更鲁棒的结果。

**置信度计算**:
```javascript
videoConfidence = min(1, brightness * 1.5) * 0.7 + min(1, motion * 3) * 0.3
csiConfidence = csiActive ? min(1, snr / 25) : 0
fusedConfidence = sqrt(video² + csi²)  // 融合增益
```

**注意力加权融合**:
```javascript
alpha = attentionWeights[i] * videoWeight + (1 - attentionWeights[i]) * (1 - videoWeight)
fused[i] = alpha * videoEmb[i] + (1 - alpha) * csiEmb[i]
```

#### 2.2.5 姿态解码 (`pose-decoder.js`)

**目的**: 从融合嵌入生成人体关键点坐标。

**26 关键点定义**:
- 0-16: COCO 17 关键点（鼻、眼、耳、肩、肘、腕、髋、膝、踝）
- 17-22: 手部扩展（左右拇指、食指、小指）
- 23-24: 足部扩展（左右脚尖）
- 25: 颈部（双肩中点）

**嵌入映射**:
- 维度 0-77: 26 关节 × 3 (dx, dy, confidence_mod)
- 维度 78-81: 全局姿态参数（尺度、旋转、倾斜）
- 维度 82-127: 跨模态融合特征

**穿墙跟踪**:
- 当视频检测不到运动时，进入 "ghost" 模式
- 基于 CSI 存在感和退出方向维持姿态估计
- 置信度随时间衰减，CSI 存在感可维持置信度

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主循环流程 (`main.js`)

```
┌─────────────────────────────────────────────────────────────┐
│  requestAnimationFrame(mainLoop)                            │
│                         │                                   │
│    ┌────────────────────┼────────────────────┐             │
│    ▼                    ▼                    ▼             │
│ Video Pipeline      CSI Pipeline         Fusion            │
│    │                    │                    │             │
│ captureFrame()    nextFrame()          fuse()             │
│    │                    │                    │             │
│ extract()           buildPseudoImage()      │             │
│ (CNN+Attention)     extract()               │             │
│    │                    │                    │             │
│    └────────────────────┴────────────────────┘             │
│                         │                                   │
│                         ▼                                   │
│                   poseDecoder.decode()                      │
│                         │                                   │
│    ┌────────────────────┼────────────────────┐             │
│    ▼                    ▼                    ▼             │
│ drawSkeleton()    drawCsiHeatmap()    drawEmbeddingSpace() │
│                         │                                   │
│                   UI Updates (FPS, latency, etc.)           │
└─────────────────────────────────────────────────────────────┘
```

#### 3.1.2 CNN 嵌入提取流程 (`cnn-embedder.js`)

```
Input RGB (56×56×3)
    │
    ▼
ImageNet Normalization
    │
    ▼
Conv2D 3×3 (3→16 channels)
    │
    ▼
BatchNorm + ReLU
    │
    ▼
┌─────────────────────────────────────┐
│  RuVector Attention (6 stages)      │
│  ├─ Flash Attention                 │
│  ├─ Multi-Head Attention            │
│  ├─ Hyperbolic Attention            │
│  ├─ Linear Attention                │
│  ├─ MoE Attention                   │
│  └─ Local-Global Attention          │
│                                     │
│  Softmax blending of 6 outputs      │
└─────────────────────────────────────┘
    │
    ▼
Project → 128-dim embedding
    │
    ▼
L2 Normalize (WASM or JS)
```

#### 3.1.3 CSI 数据生成流程 (`csi-simulator.js`)

**Demo 模式合成**:
```
Base CSI Profile (empty room)
    │
    ├── Environmental noise (correlated across subcarriers)
    ├── Ambient temporal drift (multipath fading)
    │
    └── Person-induced perturbation (if presence > 0.1)
            ├── Body reflection (Fresnel zone model)
            ├── Motion fluctuation
            └── Breathing modulation (0.2-0.3 Hz)
```

**Live 模式处理**:
```
WebSocket Frame
    │
    ├── Binary (ADR-018) → Parse amplitude/phase from I/Q
    ├── JSON → Extract from nodes[0].amplitude
    └── Blob → Convert to ArrayBuffer → Re-process
```

### 3.2 数据结构

#### 3.2.1 核心数据类型

```typescript
// 视频帧捕获结果
interface VideoFrame {
  rgb: Uint8Array;        // H×W×3
  width: number;
  height: number;
  motion: number;         // [0,1] 运动分数
  brightness: number;     // [0,1] 亮度分数
}

// 运动区域检测
interface MotionRegion {
  detected: boolean;
  x: number;              // 归一化 [0,1]
  y: number;
  w: number;
  h: number;
  motionGrid: Float32Array[][];  // 10×8 网格
  gridCols: number;
  gridRows: number;
  motionCx: number;       // 运动质心 X
  motionCy: number;       // 运动质心 Y
  exitDirection: 'left'|'right'|'up'|'down'|null;
}

// CSI 帧
interface CsiFrame {
  amplitude: Float32Array;  // 52 subcarriers
  phase: Float32Array;
  snr: number;              // dB
}

// 关键点
interface Keypoint {
  x: number;        // 归一化 [0,1]
  y: number;
  confidence: number;
  name: string;
}

// 嵌入点（可视化用）
interface EmbeddingPoints {
  video: [number, number][];
  csi: [number, number][];
  fused: [number, number][];
}
```

#### 3.2.2 类结构

```typescript
class VideoCapture {
  constructor(videoElement: HTMLVideoElement)
  async start(constraints?: MediaStreamConstraints): Promise<boolean>
  captureFrame(targetW?: number, targetH?: number): VideoFrame|null
  detectMotionRegion(targetW?: number, targetH?: number): MotionRegion
}

class CsiSimulator {
  static VERSION = 'v4-drift'
  constructor(opts: { subcarriers?: number, timeWindow?: number, seed?: number })
  async connectLive(url: string): Promise<boolean>
  nextFrame(elapsed: number): CsiFrame
  buildPseudoImage(targetSize?: number): Uint8Array
  getHeatmapData(): { data: Float32Array, width: number, height: number }
  updatePersonState(presence: number, x: number, y: number, motion: number): void
}

class CnnEmbedder {
  constructor(opts: { inputSize?: number, embeddingDim?: number, seed?: number })
  async tryLoadWasm(wasmPath: string): Promise<boolean>
  extract(rgbData: Uint8Array, width: number, height: number): Float32Array
  cosineSim(a: Float32Array, b: Float32Array): number
}

class FusionEngine {
  constructor(embeddingDim?: number, opts?: { wasmModule?: object })
  updateConfidence(videoBrightness: number, videoMotion: number, csiSnr: number, csiActive: boolean): void
  fuse(videoEmb: Float32Array|null, csiEmb: Float32Array|null, mode: string): Float32Array
  getEmbeddingPoints(): EmbeddingPoints
  getCrossModalSimilarity(): number
}

class PoseDecoder {
  constructor(embeddingDim?: number)
  decode(embedding: Float32Array, motionRegion: MotionRegion|null, elapsed: number, csiState: object): Keypoint[]
}

class CanvasRenderer {
  constructor()
  drawSkeleton(ctx: CanvasRenderingContext2D, keypoints: Keypoint[], width: number, height: number, opts?: object): void
  drawCsiHeatmap(ctx: CanvasRenderingContext2D, heatmap: object, canvasW: number, canvasH: number): void
  drawEmbeddingSpace(ctx: CanvasRenderingContext2D, points: EmbeddingPoints, w: number, h: number): void
}
```

### 3.3 协议与格式

#### 3.3.1 ADR-018 CSI 帧格式

```c
// Binary frame header (20 bytes)
struct CsiFrameHeader {
  uint32_t magic;        // 0xC5110001
  uint16_t version;
  uint16_t flags;
  uint16_t num_subcarriers;
  uint16_t reserved;
  uint32_t timestamp;
  uint32_t sequence_num;
};

// Subcarrier data (4 bytes each)
struct SubcarrierData {
  int16_t real;
  int16_t imag;
};

// Amplitude = sqrt(real² + imag²) / 2048
// Phase = atan2(imag, real)
```

#### 3.3.2 JSON 帧格式

```json
{
  "type": "sensing_update",
  "nodes": [{
    "amplitude": [0.5, 0.6, ...],
    "phase": [0.1, 0.2, ...],
    "subcarrier_count": 52,
    "rssi_dbm": -65
  }],
  "classification": {
    "presence": true,
    "confidence": 0.85
  },
  "features": {
    "mean_rssi": -65.2
  }
}
```

### 3.4 关键算法

#### 3.4.1 稀疏随机投影（嵌入可视化）

```javascript
// 将 128 维嵌入投影到 2D 空间
function project(emb) {
  const x = emb[0]*3.2 - emb[3]*2.8 + emb[7]*2.1 - emb[12]*1.9
          + (emb[29]*1.5 - emb[31]*1.3)
          + (emb[55]*1.1 - emb[60]*0.9);
  const y = emb[1]*3.0 - emb[5]*2.5 + emb[9]*2.3 - emb[15]*1.7
          + (emb[37]*1.4 - emb[42]*1.2)
          + (emb[73]*1.0 - emb[80]*0.8);
  return [x, y];
}
```

#### 3.4.2 区域质心跟踪

```javascript
// 6 个身体区域定义（相对于检测框的归一化坐标）
const zones = {
  head:     { rMin: 0,    rMax: 0.2,  cMin: 0.25, cMax: 0.75 },
  leftArm:  { rMin: 0.1,  rMax: 0.6,  cMin: 0,    cMax: 0.35 },
  rightArm: { rMin: 0.1,  rMax: 0.6,  cMin: 0.65, cMax: 1.0 },
  torso:    { rMin: 0.15, rMax: 0.55, cMin: 0.3,  cMax: 0.7 },
  leftLeg:  { rMin: 0.5,  rMax: 1.0,  cMin: 0.1,  cMax: 0.5 },
  rightLeg: { rMin: 0.5,  rMax: 1.0,  cMin: 0.5,  cMax: 0.9 }
};

// 加权质心计算
const centroid = {
  x: z.wt > 0.01 ? z.wx / z.wt : defaultX,
  y: z.wt > 0.01 ? z.wy / z.wt : defaultY
};
```

#### 3.4.3 穿墙跟踪状态机

```
State: ACTIVE_TRACKING
  └─ Condition: motionRegion.detected === false && csiPresence > 0.1
      └─ Transition → GHOST_TRACKING

State: GHOST_TRACKING
  ├─ Action: 基于 _ghostVelocity 漂移关键点位置
  ├─ Action: 置信度 = 原置信度 × _ghostConfidence × (0.5 + csiPresence×0.5)
  └─ Condition: motionRegion.detected === true
      └─ Transition → ACTIVE_TRACKING
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件 | 行数 | 职责 | 导出 |
|------|------|------|------|
| `main.js` | 472 | 主控、事件绑定、渲染循环 | - |
| `video-capture.js` | 235 | 视频捕获与运动检测 | `VideoCapture` |
| `csi-simulator.js` | 363 | CSI 模拟与实时接收 | `CsiSimulator` |
| `cnn-embedder.js` | 443 | CNN + Attention 特征提取 | `CnnEmbedder` |
| `fusion-engine.js` | 183 | 双模态嵌入融合 | `FusionEngine` |
| `pose-decoder.js` | 553 | 姿态解码与穿墙跟踪 | `PoseDecoder`, `SKELETON_CONNECTIONS` |
| `canvas-renderer.js` | 307 | 可视化渲染 | `CanvasRenderer` |

### 4.2 关键代码引用

#### 4.2.1 主循环入口
```javascript
// main.js:209-378
function mainLoop(timestamp) {
  // Video Pipeline (lines 219-244)
  // CSI Pipeline (lines 246-266)
  // Fusion (lines 268-271)
  // Pose Decode (lines 273-295)
  // Render (lines 297-307)
  // UI Update (lines 309-365)
}
```

#### 4.2.2 RuVector WASM 加载
```javascript
// main.js:124-137
const wasmBase = new URL('../pkg/ruvector-attention', import.meta.url).href;
visualCnn.tryLoadWasm(wasmBase).then((ok) => {
  if (visualCnn.rvModule) fusionEngine.setWasmModule(visualCnn.rvModule);
  // Update UI backend label
});
```

#### 4.2.3 6 阶段注意力流水线
```javascript
// cnn-embedder.js:220-344
_extractWithAttention(convOut, numTokens, channels) {
  // Stage 1: Flash Attention (line 238-246)
  // Stage 2: Multi-Head Attention (line 248-258)
  // Stage 3: Hyperbolic Attention (line 260-267)
  // Stage 4: Linear Attention (line 269-276)
  // Stage 5: MoE Attention (line 278-285)
  // Stage 6: Local-Global Attention (line 287-294)
  // Blend with softmax weights (line 296-317)
}
```

#### 4.2.4 穿墙跟踪实现
```javascript
// pose-decoder.js:514-552
_trackThroughWall(elapsed, csiState) {
  // Initialize ghost state (lines 521-524)
  // Update ghost confidence with CSI boost (lines 527-528)
  // Drift keypoints by velocity (lines 531-548)
  // Apply breathing animation (line 535)
}
```

### 4.3 依赖关系图

```
main.js
├── VideoCapture ← video-capture.js
├── CsiSimulator ← csi-simulator.js
├── CnnEmbedder ← cnn-embedder.js (×2: visual + csi)
├── FusionEngine ← fusion-engine.js
├── PoseDecoder ← pose-decoder.js
└── CanvasRenderer ← canvas-renderer.js

pose-decoder.js ──→ exports SKELETON_CONNECTIONS ──→ canvas-renderer.js

cnn-embedder.js ──→ imports WASM from ../pkg/ruvector-attention/
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 类型 | 用途 | 路径 |
|------|------|------|------|
| RuVector Attention WASM | WASM | 6 阶段注意力计算 | `../pkg/ruvector-attention/` |
| RuVector CNN WASM | WASM | 传统 CNN 嵌入（降级） | `../pkg/ruvector_cnn_wasm/` |
| WebRTC | Browser API | 摄像头访问 | `navigator.mediaDevices` |
| WebSocket | Browser API | CSI 实时数据 | `ws://localhost:8765/ws/sensing` |
| Canvas 2D | Browser API | 渲染 | `CanvasRenderingContext2D` |

### 5.2 WASM 模块接口

#### 5.2.1 RuVector Attention WASM (v2.0.5)

```typescript
// 注意力机制类
class WasmMultiHeadAttention { constructor(dim: number, heads: number); compute(q: Float32Array, k: Float32Array[], v: Float32Array[]): Float32Array; }
class WasmFlashAttention { constructor(dim: number, block_size: number); compute(q, k, v): Float32Array; }
class WasmHyperbolicAttention { constructor(dim: number, curvature: number); compute(q, k, v): Float32Array; }
class WasmMoEAttention { constructor(dim: number, num_experts: number, top_k: number); compute(q, k, v): Float32Array; }
class WasmLinearAttention { constructor(dim: number, num_features: number); compute(q, k, v): Float32Array; }
class WasmLocalGlobalAttention { constructor(dim: number, local_window: number, global_tokens: number); compute(q, k, v): Float32Array; }

// 工具函数
cosine_similarity(a: Float32Array, b: Float32Array): number
normalize(vec: Float32Array): void
l2_norm(vec: Float32Array): number
softmax(vec: Float32Array): void
batch_normalize(vectors: Float32Array[], epsilon?: number): Float32Array
pairwise_distances(vectors: Float32Array[]): Float32Array
available_mechanisms(): string[]
version(): string
```

### 5.3 外部服务接口

#### 5.3.1 CSI Sensing Server WebSocket

```
Endpoint: ws://localhost:8765/ws/sensing (默认)
Protocol: 支持二进制 (ADR-018) 和 JSON
Connection: 自动重连，3 秒超时
```

#### 5.3.2 摄像头约束

```javascript
{
  video: {
    width: { ideal: 640 },
    height: { ideal: 480 },
    facingMode: 'user',
    frameRate: { ideal: 30 }
  },
  audio: false
}
```

### 5.4 相关外部模块

| 模块 | 路径 | 关联 |
|------|------|------|
| `train-camera-free.js` | `scripts/train-camera-free.js` | 使用类似的 PoseDecoder5 架构 |
| `wiflow-model.js` | `scripts/wiflow-model.js` | WiFlow 姿态估计架构参考 |
| `csi-spectrogram.js` | `scripts/csi-spectrogram.js` | CSI 可视化相关 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重性 | 描述 | 缓解措施 |
|------|--------|------|----------|
| **WASM 加载失败** | 中 | 网络或 MIME 类型问题导致 WASM 无法加载 | 有纯 JS 回退实现 |
| **摄像头权限拒绝** | 低 | 用户拒绝摄像头访问 | 自动切换到 CSI-only 模式 |
| **WebSocket 连接失败** | 低 | CSI 服务器不可用 | 降级到 Demo 模式 |
| **主循环异常** | 高 | 未捕获异常导致渲染停止 | try-catch + 视觉错误提示 |
| **内存泄漏** | 中 | 嵌入历史数组无限增长 | maxHistory=50 限制 |

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 视频亮度 < 0.05 | videoConfidence = 0 |
| CSI SNR < 5dB | csiConfidence 接近 0 |
| 运动像素 < 2% | motionRegion.detected = false |
| 嵌入维度 < 78 | 姿态解码使用模运算回绕 |
| Ghost 置信度 < 0.05 | 停止穿墙跟踪 |
| RSSI < -100dBm | 钳制到 -100dBm |

### 6.3 性能瓶颈

| 组件 | 瓶颈 | 优化方向 |
|------|------|----------|
| CNN 嵌入 | JS 卷积 O(n²) | 完全依赖 WASM 加速 |
| 注意力计算 | 空间令牌数量 | 限制 maxTokens=64 |
| 姿态解码 | 区域质心计算 | 已使用网格优化 |
| 渲染 | 每帧清除重绘 | 使用 requestAnimationFrame |

### 6.4 改进建议

#### 6.4.1 架构层面

1. **Web Worker 卸载**
   - 将 CNN 嵌入计算移至 Web Worker，避免阻塞主线程
   - 使用 OffscreenCanvas 进行渲染

2. **模型量化**
   - 当前权重使用 Float32，可探索 INT8 量化减少内存占用
   - 参考 `train-camera-free.js` 中的量化实现

3. **训练数据闭环**
   - 当前使用随机初始化权重，应接入训练管道
   - 参考 `scripts/train-camera-free.js` 的弱监督训练

#### 6.4.2 功能增强

1. **多目标跟踪**
   - 当前仅支持单目标，需扩展至多目标场景
   - 需要改进 `motionRegion` 为数组结构

2. **姿态平滑优化**
   - 当前使用简单指数平滑 (alpha=0.25)
   - 可引入卡尔曼滤波或 One Euro Filter

3. **CSI 质量评估**
   - 当前仅使用 SNR，可增加多径指标、相位一致性等

#### 6.4.3 代码质量

1. **类型安全**
   - 添加 TypeScript 类型定义
   - 当前 JSDoc 注释已较完善，可自动生成 .d.ts

2. **单元测试**
   - 当前无测试覆盖
   - 建议为每个模块添加 Jest 测试

3. **错误处理**
   - 部分 WASM 调用使用空 catch 块
   - 应添加更详细的错误日志

#### 6.4.4 安全考虑

1. **WebSocket 安全**
   - 当前默认使用 ws:// (非加密)
   - 生产环境应使用 wss://

2. **CSP 兼容**
   - WASM 加载使用 `eval` 等操作可能触发 CSP
   - 需要测试 Content-Security-Policy 兼容性

---

## 7. 附录

### 7.1 版本信息

| 组件 | 版本 |
|------|------|
| RuVector Attention WASM | 2.0.5 |
| CsiSimulator | v4-drift |
| PoseFusion JS | v4 |

### 7.2 相关 ADR

- ADR-018: CSI Frame Format
- ADR-058: RuVector WASM Browser Pose Example
- ADR-071: RuVLLM Training Pipeline (Camera-Free Supervision)
- ADR-072: WiFlow Architecture
- ADR-076: CSI Spectrogram Embeddings

### 7.3 文件哈希参考

```
main.js           : 472 lines
video-capture.js  : 235 lines
csi-simulator.js  : 363 lines
cnn-embedder.js   : 443 lines
fusion-engine.js  : 183 lines
pose-decoder.js   : 553 lines
canvas-renderer.js: 307 lines
```

---

*文档结束*
