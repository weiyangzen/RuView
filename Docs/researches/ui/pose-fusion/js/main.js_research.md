# main.js 研究报告

## 场景与职责

`main.js` 是 RuView 双模态姿态估计演示的主入口和协调模块，负责初始化所有子系统、管理主渲染循环、处理用户交互，并协调视频、CSI、融合、解码、渲染等模块的数据流。该模块是整个应用的中央控制器。

核心职责：
- 系统初始化和模块实例化
- 主渲染循环 (requestAnimationFrame)
- 用户交互处理（模式切换、相机控制、WebSocket 连接）
- 性能监控和延迟统计
- UI 状态更新和可视化

## 功能点目的

### 1. 系统初始化
协调所有子模块的创建和初始化，建立完整的数据处理管道。

**初始化组件：**
- `VideoCapture`: 摄像头视频捕获
- `CsiSimulator`: CSI 数据生成/接收
- `CnnEmbedder` × 2: Video 和 CSI 特征提取
- `FusionEngine`: 双模态融合
- `PoseDecoder`: 姿态解码
- `CanvasRenderer`: 可视化渲染

**初始化流程：**
1. 创建 Canvas 上下文
2. 初始化所有处理模块
3. 加载 RuVector WASM
4. 尝试自动连接 WebSocket
5. 启动主循环

### 2. 主渲染循环
实现 60fps 的实时渲染循环，协调各模块的数据处理。

**循环阶段：**
1. **Video Pipeline**: 捕获帧 → CNN 提取 → 运动检测
2. **CSI Pipeline**: 生成/接收帧 → 伪图像 → CNN 提取
3. **Fusion**: 融合 Video/CSI 嵌入
4. **Pose Decode**: 解码为关键点
5. **Render**: 骨骼、热图、嵌入空间
6. **UI Update**: FPS、延迟、置信度条

### 3. 用户交互处理
响应用户操作，实现动态模式切换和控制。

**交互功能：**
- 模式切换: dual / video / csi
- 相机启动/暂停
- 置信度阈值调整
- WebSocket 手动连接
- 实时参数调节

### 4. 性能监控
实时跟踪各阶段延迟和系统性能。

**监控指标：**
- 各管道延迟 (video/csi/fusion/total)
- FPS 计算
- 跨模态相似度
- RuVector 注意力统计
- RSSI 信号强度

## 具体技术实现

### 关键数据结构

```javascript
// 全局状态
{
  mode: 'dual',              // 工作模式
  isRunning: false,          // 运行状态
  isPaused: false,           // 暂停状态
  startTime: 0,              // 启动时间戳
  frameCount: 0,             // 帧计数
  fps: 0,                    // 当前 FPS
  confidenceThreshold: 0.3   // 置信度阈值
}

// 延迟统计
{
  video: 0,      // Video 管道延迟 (ms)
  csi: 0,        // CSI 管道延迟 (ms)
  fusion: 0,     // 融合延迟 (ms)
  total: 0       // 总延迟 (ms)
}

// RSSI 历史
{
  rssiHistory: Array<number>,
  RSSI_HISTORY_MAX: 80
}

// 模块实例
{
  videoCapture: VideoCapture,
  csiSimulator: CsiSimulator,
  visualCnn: CnnEmbedder,    // Video CNN
  csiCnn: CnnEmbedder,       // CSI CNN
  fusionEngine: FusionEngine,
  poseDecoder: PoseDecoder,
  renderer: CanvasRenderer
}
```

### 关键流程

**初始化流程 (init):**
```
调整 Canvas 尺寸
  ↓
绑定事件监听器
  ├─ modeSelect.change → 更新模式
  ├─ startCameraBtn.click → 启动相机
  ├─ pauseBtn.click → 暂停/恢复
  ├─ confSlider.input → 调整阈值
  └─ connectWsBtn.click → WebSocket 连接
  ↓
加载 RuVector WASM
  ├─ visualCnn.tryLoadWasm()
  ├─ 共享 WASM 模块给 FusionEngine
  └─ 更新后端标签
  ↓
自动连接 WebSocket
  └─ ws://localhost:8765/ws/sensing
  ↓
启动主循环
```

**主循环流程 (mainLoop):**
```
requestAnimationFrame 回调
  ↓
检查暂停状态
  ↓
记录总开始时间
  ↓
┌─────────────────────────────────────────────────────────────┐
│ Video Pipeline (mode !== 'csi' 且 camera 激活)              │
│   captureFrame(56, 56) → RGB 数据                           │
│   visualCnn.extract() → videoEmb                            │
│   detectMotionRegion() → motionRegion                       │
│   csiSimulator.updatePersonState() → 更新 CSI 状态          │
│   fusionEngine.updateConfidence() → 视频置信度              │
└─────────────────────────────────────────────────────────────┘
  ↓
┌─────────────────────────────────────────────────────────────┐
│ CSI Pipeline (mode !== 'video')                             │
│   csiSimulator.nextFrame() → CSI 帧                         │
│   buildPseudoImage(56) → 3 通道图像                         │
│   csiCnn.extract() → csiEmb                                 │
│   fusionEngine.updateConfidence() → CSI 置信度              │
│   getHeatmapData() → 热图数据                               │
│   renderer.drawCsiHeatmap()                                 │
└─────────────────────────────────────────────────────────────┘
  ↓
融合: fusionEngine.fuse(videoEmb, csiEmb, mode) → fusedEmb
  ↓
姿态解码: poseDecoder.decode(fusedEmb, motionRegion, elapsed, csiState)
  ↓
渲染:
  ├─ renderer.drawSkeleton()      // 骨骼
  ├─ renderer.drawEmbeddingSpace() // 嵌入空间
  └─ updateRssi()                 // RSSI 可视化
  ↓
UI 更新:
  ├─ FPS 计算和显示
  ├─ 置信度条更新
  ├─ 延迟显示
  ├─ 跨模态相似度
  └─ RuVector 统计
```

**模式切换逻辑 (updateModeUI):**
```javascript
const needsVideo = mode !== 'csi';
if (needsVideo && !videoCapture.isActive) {
  show camera prompt;
}

// 模式标签映射
{
  dual: 'DUAL FUSION',
  video: 'VIDEO ONLY',
  csi: 'CSI ONLY'
}
```

**RSSI 可视化流程 (updateRssi):**
```
输入: dbm (信号强度 dBm)
  ↓
限制范围: [-100, -30]
  ↓
计算百分比: (dbm + 100) / 70 × 100%
  ↓
更新进度条宽度
  ↓
确定质量标签:
  > -50: Excellent
  > -60: Good
  > -70: Fair
  > -80: Weak
  else: Poor
  ↓
更新颜色 (绿/琥珀/红)
  ↓
添加到历史数组
  ↓
drawRssiSparkline() // 绘制迷你图
```

### 核心算法

**FPS 计算：**
```javascript
// 每 500ms 更新一次
if (timestamp - lastFpsTime > 500) {
  fps = Math.round(frameCount × 1000 / (timestamp - lastFpsTime));
  lastFpsTime = timestamp;
  frameCount = 0;
}
```

**延迟测量：**
```javascript
const t0 = performance.now();
// ... 执行操作
latency.video = performance.now() - t0;
```

**Canvas 尺寸自适应：**
```javascript
function resizeCanvases() {
  // 骨骼 Canvas 跟随视频面板
  const rect = videoPanel.getBoundingClientRect();
  skeletonCanvas.width = rect.width;
  skeletonCanvas.height = rect.height;
  
  // CSI 和嵌入 Canvas 有最小宽度
  csiCanvas.width = Math.max(200, parent.clientWidth);
  embeddingCanvas.width = Math.max(200, parent.clientWidth);
}
```

**错误处理：**
```javascript
try {
  // 主循环逻辑
} catch (err) {
  if (!_loopErrorShown) {
    _loopErrorShown = true;
    console.error('[MainLoop]', err);
    // 创建视觉错误提示
    const errDiv = document.createElement('div');
    errDiv.style.cssText = '...';
    errDiv.textContent = `[MainLoop Error] ${err.message}...`;
    document.body.appendChild(errDiv);
  }
}
```

## 关键代码路径与文件引用

### 模块导入
```javascript
import { VideoCapture } from './video-capture.js?v=13';
import { CsiSimulator } from './csi-simulator.js?v=13';
import { CnnEmbedder } from './cnn-embedder.js?v=13';
import { FusionEngine } from './fusion-engine.js?v=13';
import { PoseDecoder } from './pose-decoder.js?v=13';
import { CanvasRenderer } from './canvas-renderer.js?v=13';
```

### DOM 元素引用
```javascript
// Canvas 元素
const skeletonCanvas = document.getElementById('skeleton-canvas');
const csiCanvas = document.getElementById('csi-canvas');
const embeddingCanvas = document.getElementById('embedding-canvas');

// UI 控件
const modeSelect = document.getElementById('mode-select');
const startCameraBtn = document.getElementById('start-camera-btn');
const pauseBtn = document.getElementById('pause-btn');
const confSlider = document.getElementById('confidence-slider');
const connectWsBtn = document.getElementById('connect-ws-btn');
```

### 调用关系
**调用方：**
- `pose-fusion.html` 通过 `<script type="module" src="js/main.js">` 加载

**被调用模块：**
```
main.js
  ├── VideoCapture (video-capture.js)
  ├── CsiSimulator (csi-simulator.js)
  ├── CnnEmbedder × 2 (cnn-embedder.js)
  ├── FusionEngine (fusion-engine.js)
  ├── PoseDecoder (pose-decoder.js)
  └── CanvasRenderer (canvas-renderer.js)
```

## 依赖与外部交互

### 浏览器 API
- `navigator.mediaDevices.getUserMedia`: 摄像头访问
- `requestAnimationFrame`: 动画循环
- `performance.now()`: 高精度时间戳
- `WebSocket`: CSI 实时数据
- `URL`: WASM 路径解析
- `import()`: 动态模块加载

### 外部资源
```
WASM 路径: ../pkg/ruvector-attention/ruvector_attention_browser.js
WebSocket: ws://localhost:8765/ws/sensing
CSS: css/style.css
HTML: pose-fusion.html
```

### 模块版本控制
```javascript
// 使用查询参数强制缓存刷新
import { VideoCapture } from './video-capture.js?v=13';
```

### 全局数据流
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Webcam    │────→│ VideoCapture│────→│  visualCnn  │────┐
└─────────────┘     └─────────────┘     └─────────────┘    │
                                                            │
┌─────────────┐     ┌─────────────┐     ┌─────────────┐    │    ┌─────────────┐
│  ESP32 CSI  │────→│CsiSimulator │────→│   csiCnn    │────┼───→│FusionEngine │
└─────────────┘     └─────────────┘     └─────────────┘    │    └──────┬──────┘
                                                            │           │
                                                            │    ┌──────┴──────┐
                                                            │    │PoseDecoder  │
                                                            │    └──────┬──────┘
                                                            │           │
                                                            │    ┌──────┴──────┐
                                                            └───→│CanvasRenderer │
                                                                 └─────────────┘
```

## 风险、边界与改进建议

### 已知风险

1. **单线程阻塞**
   - 所有处理在主线程执行，大数据量时可能掉帧
   - CNN 推理和渲染竞争 CPU 资源
   - 建议将 CNN 推理移至 Web Worker

2. **内存泄漏风险**
   - 循环引用可能导致模块无法 GC
   - Canvas 上下文长期持有
   - 建议添加页面卸载清理逻辑

3. **错误恢复不足**
   - 主循环错误仅显示一次，不自动恢复
   - WASM 加载失败后无重试机制
   - 建议实现分级错误恢复

4. **浏览器兼容性**
   - 依赖 ES6 模块和动态导入
   - `getUserMedia` 需要 HTTPS 或 localhost
   - 建议添加特性检测和降级提示

### 边界条件

| 场景 | 行为 |
|------|------|
| 相机访问被拒绝 | 显示提示，建议切换到 CSI 模式 |
| WebSocket 连接失败 | 自动降级到演示模式 |
| WASM 加载失败 | 使用 JS 回退，性能降低 |
| 浏览器标签页后台 | requestAnimationFrame 暂停，恢复后可能跳帧 |
| 窗口大小改变 | Canvas 自动调整，但内容可能变形 |
| 长时间运行 | 内存占用逐渐增加，建议定期刷新 |

### 改进建议

1. **性能优化**
   - 使用 Web Worker 并行处理 Video/CSI 管道
   - 实现 WebGL 加速 CNN 推理
   - 添加帧率自适应（低性能设备降帧）

2. **架构改进**
   - 实现模块化插件系统
   - 添加状态管理（Redux/Vuex 风格）
   - 使用 TypeScript 增强类型安全

3. **用户体验**
   - 添加加载进度指示器
   - 实现首次使用引导
   - 添加键盘快捷键支持

4. **可观测性**
   - 实现详细性能分析面板
   - 添加数据流可视化
   - 支持导出性能报告

5. **可靠性**
   - 实现自动错误恢复
   - 添加离线模式支持
   - 实现会话状态持久化
