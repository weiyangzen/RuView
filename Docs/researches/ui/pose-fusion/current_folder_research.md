# ui/pose-fusion 深度研究文档

**研究范围**: `/home/sansha/Github/RuView/ui/pose-fusion`  
**研究时间**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 功能定位

`ui/pose-fusion` 是 RuView 项目的**双模态姿态估计演示模块**，实现视频（视觉）与 WiFi CSI（信道状态信息）的融合感知。该模块是 RuView 感知系统的浏览器端演示界面，用于展示以下核心能力：

1. **双模态融合**: 同时处理摄像头视频流和 WiFi CSI 数据，实现互补感知
2. **穿墙跟踪**: 当视频丢失时，依靠 CSI 数据维持人体姿态估计
3. **实时姿态估计**: 输出 26 个关键点（17 COCO + 9 扩展）的骨骼姿态
4. **注意力机制可视化**: 展示 RuVector WASM 6 阶段注意力管道的运行状态

### 1.2 典型使用场景

| 场景 | 描述 |
|------|------|
| **双模态模式 (dual)** | 视频 + CSI 同时工作，融合两种模态的嵌入向量，获得最佳精度 |
| **纯视频模式 (video)** | 仅使用摄像头，适用于光线良好、无遮挡场景 |
| **纯 CSI 模式 (csi)** | 仅使用 WiFi CSI，适用于黑暗环境或穿墙场景 |
| **穿墙跟踪** | 人离开视频画面后，CSI 继续维持姿态估计约 10 秒 |

### 1.3 系统角色

在 RuView 架构中，本模块位于**感知层前端**，作为：
- **演示界面**: 向用户展示双模态融合效果
- **调试工具**: 提供 CSI 热力图、嵌入空间可视化、延迟监控
- **算法验证**: 验证 RuVector 注意力 WASM 模块在浏览器中的性能

---

## 2. 功能点目的

### 2.1 核心功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                    Pose Fusion 系统架构                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │ VideoCapture│    │CsiSimulator │    │   FusionEngine      │  │
│  │  (视频捕获)  │    │ (CSI模拟/实采)│    │   (融合引擎)         │  │
│  └──────┬──────┘    └──────┬──────┘    └──────────┬──────────┘  │
│         │                  │                      │             │
│         ▼                  ▼                      ▼             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │ CnnEmbedder │    │ CnnEmbedder │    │   PoseDecoder       │  │
│  │ (视觉CNN)   │    │  (CSI CNN)  │    │   (姿态解码器)       │  │
│  │ 56×56→128   │    │ 56×56→128   │    │   128→26 keypoints  │  │
│  └──────┬──────┘    └──────┬──────┘    └──────────┬──────────┘  │
│         │                  │                      │             │
│         └──────────┬───────┘                      │             │
│                    │                              │             │
│                    ▼                              ▼             │
│         ┌─────────────────────┐    ┌─────────────────────┐      │
│         │   videoEmb (128)    │───▶│   CanvasRenderer    │      │
│         │   csiEmb (128)      │    │   (渲染器)           │      │
│         │   fusedEmb (128)    │    │                     │      │
│         └─────────────────────┘    └─────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各模块职责

| 模块 | 文件 | 职责 |
|------|------|------|
| **VideoCapture** | `js/video-capture.js` | 摄像头访问、帧捕获、运动检测、亮度/运动分数计算 |
| **CsiSimulator** | `js/csi-simulator.js` | CSI 数据生成（模拟模式）或实时采集（WebSocket 模式） |
| **CnnEmbedder** | `js/cnn-embedder.js` | CNN 特征提取 + RuVector 6 阶段注意力处理 |
| **FusionEngine** | `js/fusion-engine.js` | 双模态嵌入融合、置信度计算、跨模态相似度 |
| **PoseDecoder** | `js/pose-decoder.js` | 从融合嵌入解码 26 个关键点、穿墙跟踪 |
| **CanvasRenderer** | `js/canvas-renderer.js` | 骨骼渲染、CSI 热力图、嵌入空间可视化 |
| **Main** | `js/main.js` | 主循环、UI 更新、模块协调 |

### 2.3 功能点详细说明

#### 2.3.1 视频管道 (Video Pipeline)

```javascript
// main.js:219-244
if (mode !== 'csi' && videoCapture.isActive) {
  const frame = videoCapture.captureFrame(56, 56);  // 捕获 56×56 帧
  videoEmb = visualCnn.extract(frame.rgb, frame.width, frame.height);  // CNN 提取
  motionRegion = videoCapture.detectMotionRegion(56, 56);  // 运动区域检测
  csiSimulator.updatePersonState(...);  // 同步到 CSI 模拟器
  fusionEngine.updateConfidence(frame.brightness, frame.motion, ...);
}
```

**关键参数**:
- 输入分辨率: 56×56（为速度优化）
- 输出嵌入: 128 维 Float32Array
- 运动检测阈值: 25（RGB 差值）
- 最小检测像素: 2% 帧面积

#### 2.3.2 CSI 管道 (CSI Pipeline)

```javascript
// main.js:246-266
if (mode !== 'video') {
  const csiFrame = csiSimulator.nextFrame(elapsed);  // 生成/获取 CSI 帧
  const pseudoImage = csiSimulator.buildPseudoImage(56);  // 构建伪图像
  csiEmb = csiCnn.extract(pseudoImage, 56, 56);  // CNN 提取
  fusionEngine.updateConfidence(..., csiFrame.snr, true);
  renderer.drawCsiHeatmap(csiCtx, heatmap, ...);  // 渲染热力图
}
```

**CSI 伪图像格式**:
- R 通道: 幅度 (amplitude)
- G 通道: 相位 (phase)
- B 通道: 时间差分 (temporal diff)

#### 2.3.3 融合引擎 (Fusion Engine)

```javascript
// fusion-engine.js:76-111
fuse(videoEmb, csiEmb, mode = 'dual') {
  // 双模态模式: 注意力加权融合
  const totalConf = this.videoConfidence + this.csiConfidence;
  const videoWeight = totalConf > 0 ? this.videoConfidence / totalConf : 0.5;
  
  for (let i = 0; i < dim; i++) {
    const alpha = this.attentionWeights[i] * videoWeight +
                  (1 - this.attentionWeights[i]) * (1 - videoWeight);
    fused[i] = alpha * videoEmb[i] + (1 - alpha) * csiEmb[i];
  }
  
  // WASM L2 归一化
  if (this.wasmModule) {
    this.wasmModule.normalize(fused);
  }
}
```

**置信度计算**:
- 视频置信度: `min(1, brightness * 1.5) * 0.7 + min(1, motion * 3) * 0.3`
- CSI 置信度: `min(1, snr / 25)`（25dB = 满置信度）
- 平滑系数: 0.85（防止抖动）

#### 2.3.4 RuVector 6 阶段注意力 (CnnEmbedder)

```javascript
// cnn-embedder.js:220-344
_extractWithAttention(convOut, numTokens, channels) {
  // Stage 1: Flash Attention - O(n) 预筛选
  const flashOut = this.rvFlash.compute(tokens[0], tokens, tokens);
  
  // Stage 2: Multi-Head Attention - 全局空间推理
  const mhaOut = this.rvAttention.compute(queryToken, tokens, tokens);
  
  // Stage 3: Hyperbolic Attention - 层次化身体结构（Poincaré 球）
  const hyOut = this.rvHyperbolic.compute(mhaOut, tokens, tokens);
  
  // Stage 4: Linear Attention - O(n) 快速细化（手部/末端）
  const linOut = this.rvLinear.compute(hyOut, tokens, tokens);
  
  // Stage 5: MoE Attention - 身体区域专家路由
  const moeOut = this.rvMoE.compute(linOut, tokens, tokens);
  
  // Stage 6: Local-Global Attention - 局部细节 + 全局上下文
  const lgOut = this.rvLocalGlobal.compute(moeOut, tokens, tokens);
  
  // 混合: 基于能量软最大化加权
  const blended = this._blendStages([flashOut, mhaOut, hyOut, linOut, moeOut, lgOut]);
}
```

---

## 3. 具体技术实现

### 3.1 关键数据流

```
┌────────────────────────────────────────────────────────────────────────┐
│                           主循环数据流 (mainLoop)                        │
├────────────────────────────────────────────────────────────────────────┤
│  1. VideoCapture.captureFrame(56, 56)                                  │
│     ├── 绘制到离屏 canvas                                              │
│     ├── RGBA → RGB 转换                                                │
│     ├── 亮度计算: L = 0.299R + 0.587G + 0.114B                        │
│     └── 运动检测: 与 prevFrame 差分                                    │
│                                                                        │
│  2. CnnEmbedder.extract(rgb, 56, 56)                                   │
│     ├── 图像归一化 (ImageNet mean/std)                                 │
│     ├── Conv2D 3×3 (3→16 channels)                                     │
│     ├── BatchNorm + ReLU                                               │
│     ├── 空间 token 子采样 (max 64 tokens)                              │
│     ├── 6 阶段 RuVector Attention (WASM)                               │
│     └── 投影到 128 维 + L2 归一化                                      │
│                                                                        │
│  3. CsiSimulator.nextFrame(elapsed)                                    │
│     ├── 模拟模式: 基于 personPresence 生成 CSI 扰动                    │
│     └── 实时模式: WebSocket 接收 ADR-018 格式帧                        │
│                                                                        │
│  4. FusionEngine.fuse(videoEmb, csiEmb, mode)                          │
│     ├── 置信度加权                                                     │
│     ├── 注意力权重融合                                                 │
│     └── WASM L2 归一化                                                 │
│                                                                        │
│  5. PoseDecoder.decode(fusedEmb, motionRegion, elapsed, csiState)      │
│     ├── 运动网格分析 → 身体区域质心                                    │
│     ├── 26 关键点位置计算（基于人体比例模型）                          │
│     ├── 穿墙跟踪模式（视频丢失时）                                     │
│     └── 时序平滑 (alpha = 0.25)                                        │
│                                                                        │
│  6. CanvasRenderer.drawSkeleton()                                      │
│     ├── 绘制骨骼连接（基于 SKELETON_CONNECTIONS）                      │
│     ├── 关键点渲染（颜色区分身体部位）                                 │
│     └── 置信度标签                                                     │
└────────────────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 关键点定义 (26 个)

```javascript
// pose-decoder.js:13-23
const KEYPOINT_NAMES = [
  'nose', 'left_eye', 'right_eye', 'left_ear', 'right_ear',  // 0-4 (头部)
  'left_shoulder', 'right_shoulder', 'left_elbow', 'right_elbow',  // 5-8
  'left_wrist', 'right_wrist', 'left_hip', 'right_hip',  // 9-12
  'left_knee', 'right_knee', 'left_ankle', 'right_ankle',  // 13-16 (COCO 17)
  'left_thumb', 'left_index', 'left_pinky',  // 17-19 (左手)
  'right_thumb', 'right_index', 'right_pinky',  // 20-22 (右手)
  'left_foot_index', 'right_foot_index',  // 23-24 (脚趾)
  'neck',  // 25 (颈/中肩)
];
```

#### 3.2.2 骨骼连接定义

```javascript
// pose-decoder.js:26-41
const SKELETON_CONNECTIONS = [
  [0, 1], [0, 2], [1, 3], [2, 4],  // 头部
  [0, 25],  // 鼻 → 颈
  [25, 5], [25, 6],  // 颈 → 肩
  [5, 7], [7, 9],  // 左臂
  [6, 8], [8, 10],  // 右臂
  [5, 11], [6, 12],  // 躯干
  [11, 12],  // 髋
  [11, 13], [13, 15],  // 左腿
  [12, 14], [14, 16],  // 右腿
  [9, 17], [9, 18], [9, 19],  // 左手
  [10, 20], [10, 21], [10, 22],  // 右手
  [15, 23], [16, 24],  // 脚
];
```

#### 3.2.3 嵌入映射 (128 维分配)

```javascript
// pose-decoder.js:104-123
// 26 关节 × 3 维 (dx, dy, confidence_mod) = 78 维
// 剩余 50 维用于全局姿态特征
const embeddingMap = {
  joints: [
    { dxDim: 0, dyDim: 1, confDim: 2 },   // nose
    { dxDim: 3, dyDim: 4, confDim: 5 },   // left_eye
    // ... 26 joints
  ],
  scaleDim: 78,    // 身体缩放因子
  rotDim: 79,      // 身体旋转
  leanXDim: 80,    // 侧倾
  leanYDim: 81,    // 前后倾
};
```

### 3.3 协议与格式

#### 3.3.1 ADR-018 CSI 帧格式 (二进制)

```c
// csi-simulator.js:278-294
struct CsiFrame {
  uint32_t magic;        // 0xC5110001 (ADR-018)
  uint16_t version;      // 格式版本
  uint16_t flags;        // 标志位
  uint16_t numSub;       // 子载波数量
  uint16_t reserved;
  uint32_t timestamp;    // 时间戳
  //  followed by I/Q pairs: int16 real, int16 imag
};
```

#### 3.3.2 WebSocket JSON 格式

```javascript
// csi-simulator.js:297-353
{
  "type": "sensing_update",
  "nodes": [{
    "amplitude": [/* 52 floats */],
    "phase": [/* 52 floats */],
    "subcarrier_count": 52,
    "rssi_dbm": -65
  }],
  "classification": {
    "presence": true,
    "confidence": 0.85
  },
  "features": {
    "mean_rssi": -65
  }
}
```

### 3.4 核心算法

#### 3.4.1 穿墙跟踪算法

```javascript
// pose-decoder.js:514-552
_trackThroughWall(elapsed, csiState) {
  const dt = elapsed - this._lastBodyState.time;
  const csiPresence = csiState.csiPresence || 0;
  
  // 初始化 ghost 状态
  if (this._ghostConfidence <= 0.05) {
    this._ghostConfidence = 0.8;
    this._ghostState = this._lastBodyState.keypoints.map(kp => ({...kp}));
  }
  
  // CSI 存在度维持 ghost 置信度
  const csiBoost = Math.min(0.7, csiPresence * 0.8);
  this._ghostConfidence = Math.max(0.05, 
    this._ghostConfidence * 0.995 - 0.001 + csiBoost * 0.002
  );
  
  // 沿出口方向漂移
  const vx = this._ghostVelocity.x;
  const vy = this._ghostVelocity.y;
  
  return this._ghostState.map((kp, i) => ({
    x: kp.x + vx * dt * 0.3,
    y: kp.y + vy * dt * 0.3,
    confidence: kp.confidence * this._ghostConfidence * (0.5 + csiPresence * 0.5),
    name: kp.name
  }));
}
```

#### 3.4.2 运动区域质心计算

```javascript
// pose-decoder.js:456-508
_findZoneCentroids(grid, cols, rows, bx, by, bw, bh) {
  // 6 个身体区域定义（归一化坐标）
  const zones = {
    head:     { rMin: 0,    rMax: 0.2,  cMin: 0.25, cMax: 0.75 },
    leftArm:  { rMin: 0.1,  rMax: 0.6,  cMin: 0,    cMax: 0.35 },
    rightArm: { rMin: 0.1,  rMax: 0.6,  cMin: 0.65, cMax: 1.0 },
    torso:    { rMin: 0.15, rMax: 0.55, cMin: 0.3,  cMax: 0.7 },
    leftLeg:  { rMin: 0.5,  rMax: 1.0,  cMin: 0.1,  cMax: 0.5 },
    rightLeg: { rMin: 0.5,  rMax: 1.0,  cMin: 0.5,  cMax: 0.9 },
  };
  
  // 加权质心计算
  for (const z of Object.values(zones)) {
    z.x = z.wt > 0.01 ? z.wx / z.wt : defaultX;
    z.y = z.wt > 0.01 ? z.wy / z.wt : defaultY;
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
ui/pose-fusion/
├── build.sh                          # WASM 构建脚本
├── css/
│   └── style.css                     # 样式表 (536 行，暗色主题)
├── js/
│   ├── main.js                       # 主入口 (472 行)
│   ├── video-capture.js              # 视频捕获 (235 行)
│   ├── csi-simulator.js              # CSI 模拟/采集 (363 行)
│   ├── cnn-embedder.js               # CNN + RuVector (443 行)
│   ├── fusion-engine.js              # 融合引擎 (183 行)
│   ├── pose-decoder.js               # 姿态解码器 (553 行)
│   └── canvas-renderer.js            # 渲染器 (307 行)
└── pkg/
    ├── ruvector-attention/           # RuVector 注意力 WASM
    │   ├── ruvector_attention_browser.js   # 浏览器 ESM 包装器 (642 行)
    │   ├── ruvector_attention_wasm_bg.wasm # WASM 二进制
    │   └── package.json
    └── ruvector_cnn_wasm/            # 传统 CNN WASM (备用)
        ├── ruvector_cnn_wasm.js      # JS 绑定 (802 行)
        └── ruvector_cnn_wasm_bg.wasm # WASM 二进制
```

### 4.2 关键代码路径

| 功能 | 文件 | 行号 | 函数/代码块 |
|------|------|------|-------------|
| 主循环 | `js/main.js` | 209-378 | `mainLoop(timestamp)` |
| 视频捕获 | `js/video-capture.js` | 66-114 | `captureFrame(targetW, targetH)` |
| 运动检测 | `js/video-capture.js` | 133-227 | `detectMotionRegion(targetW, targetH)` |
| CSI 帧生成 | `js/csi-simulator.js` | 119-155 | `nextFrame(elapsed)` |
| CSI 伪图像 | `js/csi-simulator.js` | 162-195 | `buildPseudoImage(targetSize)` |
| CNN 提取 | `js/cnn-embedder.js` | 127-135 | `extract(rgbData, width, height)` |
| 6 阶段注意力 | `js/cnn-embedder.js` | 220-344 | `_extractWithAttention(convOut, numTokens, channels)` |
| 融合 | `js/fusion-engine.js` | 76-111 | `fuse(videoEmb, csiEmb, mode)` |
| 置信度更新 | `js/fusion-engine.js` | 46-67 | `updateConfidence(videoBrightness, videoMotion, csiSnr, csiActive)` |
| 姿态解码 | `js/pose-decoder.js` | 133-182 | `decode(embedding, motionRegion, elapsed, csiState)` |
| 运动网格跟踪 | `js/pose-decoder.js` | 188-400 | `_trackFromMotionGrid(region, embedding, elapsed)` |
| 穿墙跟踪 | `js/pose-decoder.js` | 514-552 | `_trackThroughWall(elapsed, csiState)` |
| 骨骼渲染 | `js/canvas-renderer.js` | 33-136 | `drawSkeleton(ctx, keypoints, width, height, opts)` |
| CSI 热力图 | `js/canvas-renderer.js` | 145-178 | `drawCsiHeatmap(ctx, heatmap, canvasW, canvasH)` |
| 嵌入空间 | `js/canvas-renderer.js` | 187-289 | `drawEmbeddingSpace(ctx, points, w, h)` |

### 4.3 WASM 接口

```javascript
// ruvector-attention 导出 (ruvector_attention_browser.js:621-642)
export const WasmMultiHeadAttention = _mod.WasmMultiHeadAttention;      // 多头注意力
export const WasmFlashAttention = _mod.WasmFlashAttention;              // Flash 注意力
export const WasmHyperbolicAttention = _mod.WasmHyperbolicAttention;    // 双曲注意力
export const WasmMoEAttention = _mod.WasmMoEAttention;                  // 混合专家
export const WasmLinearAttention = _mod.WasmLinearAttention;            // 线性注意力
export const WasmLocalGlobalAttention = _mod.WasmLocalGlobalAttention;  // 局部-全局
export const cosine_similarity = _mod.cosine_similarity;
export const normalize = _mod.normalize;
export const l2_norm = _mod.l2_norm;
export const softmax = _mod.softmax;
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖 | 路径 | 用途 |
|------|------|------|
| RuVector WASM | `pkg/ruvector-attention/` | 6 阶段注意力机制 |
| RuVector CNN WASM | `pkg/ruvector_cnn_wasm/` | 备用 CNN 实现 |
| HTML 入口 | `../pose-fusion.html` | 页面结构 |

### 5.2 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| WebRTC/getUserMedia | 浏览器 API | 摄像头访问 |
| WebSocket | 浏览器 API | 实时 CSI 数据采集 |
| WebAssembly | 浏览器 API | RuVector 加速 |
| Canvas 2D API | 浏览器 API | 渲染 |
| Google Fonts | CDN | Inter + JetBrains Mono 字体 |

### 5.3 外部服务交互

```
┌─────────────────────────────────────────────────────────────┐
│                    外部服务交互图                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────────┐      WebSocket      ┌─────────────────┐  │
│   │  pose-fusion │  ◄────────────────►  │  Sensing Server │  │
│   │  (浏览器端)   │   ws://host:8765    │  (ESP32/后端)   │  │
│   └──────────────┘                     └─────────────────┘  │
│          │                                                   │
│          │ getUserMedia                                      │
│          ▼                                                   │
│   ┌──────────────┐                                           │
│   │   Webcam     │                                           │
│   └──────────────┘                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**默认 WebSocket 端点**: `ws://localhost:8765/ws/sensing`

### 5.4 模块导入关系

```javascript
// main.js:7-12
import { VideoCapture } from './video-capture.js?v=13';
import { CsiSimulator } from './csi-simulator.js?v=13';
import { CnnEmbedder } from './cnn-embedder.js?v=13';
import { FusionEngine } from './fusion-engine.js?v=13';
import { PoseDecoder } from './pose-decoder.js?v=13';
import { CanvasRenderer } from './canvas-renderer.js?v=13';

// canvas-renderer.js:6
import { SKELETON_CONNECTIONS } from './pose-decoder.js';

// cnn-embedder.js:77-81
const attnBase = new URL('../pkg/ruvector-attention/ruvector_attention_browser.js', import.meta.url).href;
const mod = await import(attnBase);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **WASM 加载失败** | 中 | RuVector WASM 加载失败时回退到 JS 实现，性能下降 | 已实现自动回退 (`tryLoadWasm`) |
| **摄像头权限拒绝** | 中 | 用户拒绝摄像头访问时，仅 CSI 模式可用 | UI 提示切换到 CSI 模式 |
| **WebSocket 连接失败** | 低 | 实时 CSI 服务器不可用时回退到模拟模式 | 自动回退到 `demo` 模式 |
| **单帧处理超时** | 中 | 复杂场景下可能丢帧 | 使用 requestAnimationFrame，已设置错误捕获 |
| **内存泄漏** | 低 | 嵌入历史缓冲区固定大小 (50) | 循环缓冲区自动清理 |

### 6.2 边界条件

```javascript
// 输入边界
const INPUT_BOUNDS = {
  videoResolution: { min: '56x56', ideal: '640x480' },
  csiSubcarriers: 52,  // 802.11n HT20
  csiTimeWindow: 56,   // 帧
  embeddingDim: 128,   // 固定
  maxHistory: 50,      // 嵌入历史
  confidenceThreshold: { min: 0, max: 1, default: 0.3 },
  rssiRange: { min: -100, max: -30 },  // dBm
};

// 性能边界
const PERF_BOUNDS = {
  targetFps: 30,
  frameProcessing: '< 33ms',
  wasmFallback: 'JS 实现约慢 5-10x',
};
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **Web Worker 卸载**
   - 当前 CNN 推理在主线程执行，复杂场景可能阻塞 UI
   - 建议: 将 `CnnEmbedder.extract()` 移至 Web Worker

2. **WASM SIMD 优化**
   - 当前 CNN 卷积使用纯 JS 实现
   - 建议: 扩展 WASM 模块包含 Conv2D 操作

3. **帧率自适应**
   - 当前固定处理每帧
   - 建议: 根据设备性能动态调整 CNN 输入分辨率

#### 6.3.2 功能增强

1. **模型训练支持**
   - 当前嵌入权重为随机初始化
   - 建议: 支持加载预训练模型权重

2. **多目标跟踪**
   - 当前仅支持单目标
   - 建议: 扩展至多目标检测与跟踪

3. **手势识别**
   - 当前手指关键点为启发式生成
   - 建议: 训练专用手势识别模型

#### 6.3.3 代码质量

1. **类型安全**
   - 当前为纯 JS，无类型检查
   - 建议: 迁移到 TypeScript

2. **单元测试**
   - 当前无测试覆盖
   - 建议: 添加 Jest + Puppeteer 测试

3. **错误处理**
   - 部分错误仅打印到控制台
   - 建议: 统一错误处理与上报机制

### 6.4 监控指标

```javascript
// 当前已收集的指标 (main.js:25, 310-360)
const metrics = {
  latency: {
    video: 'ms',      // 视频 CNN 延迟
    csi: 'ms',        // CSI CNN 延迟
    fusion: 'ms',     // 融合延迟
    total: 'ms',      // 总处理延迟
  },
  quality: {
    videoConfidence: '0-1',
    csiConfidence: '0-1',
    fusedConfidence: '0-1',
    crossModalSimilarity: 'cosine',
  },
  signal: {
    rssiDbm: '-100 to -30',
    snr: '0-40 dB',
  },
  attention: {
    energy: 'L2 norm',
    refinementMag: 'pixels',
    maxDim: 'max activation',
  },
  fps: 'frames per second',
};
```

---

## 7. 附录

### 7.1 版本信息

- **CsiSimulator VERSION**: `'v4-drift'`
- **缓存版本**: `?v=13` (JS 模块)
- **RuVector WASM**: v2.0.5

### 7.2 相关文档

| 文档 | 路径 | 说明 |
|------|------|------|
| 入口页面 | `ui/pose-fusion.html` | 完整 UI 结构 |
| 构建脚本 | `ui/pose-fusion/build.sh` | WASM 构建说明 |
| 样式表 | `ui/pose-fusion/css/style.css` | 暗色主题样式 |

### 7.3 调试技巧

```javascript
// 浏览器控制台调试
// 1. 检查 WASM 加载状态
visualCnn.useRuVector  // true = WASM 模式, false = JS 回退

// 2. 查看当前模式
mode  // 'dual' | 'video' | 'csi'

// 3. 检查 CSI 状态
csiSimulator.mode      // 'demo' | 'live'
csiSimulator.isLive    // boolean
csiSimulator.rssiDbm   // 当前 RSSI

// 4. 查看融合置信度
fusionEngine.videoConfidence  // 视频置信度
fusionEngine.csiConfidence    // CSI 置信度
fusionEngine.fusedConfidence  // 融合置信度

// 5. 检查延迟
latency  // { video, csi, fusion, total }
```

---

*文档结束*
