# PoseDetectionCanvas.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`PoseDetectionCanvas` 是 WiFi-DensePose UI 的核心可视化组件，负责将人体姿态检测数据实时渲染到 HTML5 Canvas 上。它是整个姿态检测系统的**前端展示层**，连接后端 WebSocket 数据流与用户视觉交互。

### 1.2 使用场景
- **实时监控界面**：在监控面板中展示多区域人体姿态检测画面
- **姿态数据可视化**：将抽象的 WiFi CSI 信号转换为直观的人体骨骼/关键点/热力图/密集姿态
- **调试与演示**：提供 Demo 模式用于离线测试和系统演示
- **姿态轨迹追踪**：支持姿态运动轨迹的连续可视化

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                    PoseDetectionCanvas                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   UI 控制层   │  │  渲染引擎层   │  │  数据管理层   │      │
│  │  (按钮/状态)  │  │(PoseRenderer)│  │(poseService) │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
           ┌────────────────┐   ┌────────────────┐
           │ SettingsPanel  │   │  WebSocket API │
           │  (设置弹窗)     │   │  (后端数据流)   │
           └────────────────┘   └────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能列表

| 功能模块 | 目的 | 优先级 |
|---------|------|--------|
| **姿态渲染** | 将后端姿态数据转换为可视化图形 | P0 |
| **连接状态管理** | 显示 WebSocket 连接状态（连接中/已连接/断开/错误） | P0 |
| **渲染模式切换** | 支持 Skeleton/Keypoints/Heatmap/Dense 四种渲染模式 | P1 |
| **姿态轨迹** | 记录并显示人体关键点运动轨迹 | P1 |
| **Demo 模式** | 离线演示，生成模拟动画数据 | P2 |
| **设置面板** | 集成 SettingsPanel 进行参数配置 | P2 |
| **性能统计** | 显示 FPS、帧数、检测人数等实时指标 | P2 |

### 2.2 渲染模式详解

| 模式 | 描述 | 适用场景 |
|------|------|----------|
| `skeleton` | 绘制人体骨骼连接线 + 关键点 | 标准姿态展示 |
| `keypoints` | 仅显示关键点（带颜色编码） | 关键点精度分析 |
| `heatmap` | 高斯热力图覆盖 | 信号强度可视化 |
| `dense` | 身体部位填充多边形 | 密集姿态估计 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 组件配置 (Config)
```javascript
{
  width: 800,              // Canvas 默认宽度
  height: 600,             // Canvas 默认高度
  autoResize: true,        // 是否自动调整大小
  enableStats: true,       // 是否显示统计信息
  enableControls: true,    // 是否显示控制按钮
  zoneId: 'zone_1',        // 监控区域 ID
  updateInterval: 50       // 更新间隔（毫秒）
}
```

#### 3.1.2 组件状态 (State)
```javascript
{
  isActive: false,              // 是否正在检测
  connectionState: 'disconnected', // 连接状态
  lastPoseData: null,           // 最后一帧姿态数据
  errorMessage: null,           // 错误信息
  frameCount: 0,                // 帧计数
  startTime: Date.now()         // 启动时间
}
```

#### 3.1.3 姿态数据格式 (PoseData)
```javascript
{
  timestamp: "2024-01-01T00:00:00Z",
  frame_id: "ws_frame_123456",
  persons: [{
    person_id: "person_1",
    confidence: 0.95,
    bbox: { x, y, width, height },
    keypoints: [
      { x: 100, y: 200, confidence: 0.98 }, // 0: nose
      { x: 95, y: 195, confidence: 0.96 },  // 1: left_eye
      // ... 17 个 COCO 格式关键点
    ],
    zone_id: "zone_1",
    activity: "walking"
  }],
  zone_summary: { "zone_1": 1 },
  processing_time_ms: 12,
  metadata: { source: "websocket" }
}
```

### 3.2 关键流程

#### 3.2.1 初始化流程
```
constructor()
    ↓
initializeComponent()
    ├── createDOMStructure()      // 创建 HTML 结构
    ├── initializeCanvas()        // 初始化 Canvas 和 Renderer
    ├── setupEventHandlers()      // 绑定按钮事件
    └── setupPoseServiceSubscription()  // 订阅姿态数据
```

#### 3.2.2 数据流处理流程
```
WebSocket 数据到达
    ↓
poseService.handlePoseMessage()
    ↓
notifyPoseSubscribers()
    ↓
PoseDetectionCanvas.handlePoseUpdate()
    ├── 'pose_update' → renderPoseData()
    ├── 'connected' → updateConnectionIndicator()
    ├── 'disconnected' → updateControls()
    └── 'error' → showError()
```

#### 3.2.3 渲染流程（含轨迹）
```
renderPoseData(poseData)
    ↓
showTrail && poseTrail.length > 1?
    ├── YES: clearCanvas() → renderTrail() → renderCurrentFrameNoClean()
    └── NO:  renderer.render(poseData)
                ├── renderSkeletonMode() / renderKeypointsMode() / 
                │   renderHeatmapMode() / renderDenseMode()
                └── renderDebugInfo() (if enabled)
```

### 3.3 Demo 动画生成算法

组件内置三种模拟动画：

#### 3.3.1 行走动画 (Walking)
```javascript
// 使用正弦波模拟步态周期
const walkCycle = Math.sin(time) * 0.3;      // 身体摆动
const stepPhase = Math.sin(time * 2) * 0.2;  // 步伐相位

// 关键点计算：头部轻微上下摆动
{ x: centerX, y: centerY - 80 + Math.sin(time * 4) * 2, confidence: 0.95 }

// 手臂摆动：与步伐相反相位
{ x: centerX - 25 + walkCycle * 20, y: centerY + 10 + walkCycle * 10 }
```

#### 3.3.2 挥手动画 (Waving)
```javascript
const wavePhase = Math.sin(time) * 0.8;      // 挥手相位
const armWave = Math.sin(time * 1.5) * 30;   // 手臂摆动幅度

// 右手腕大幅摆动
{ x: centerX + 45 + armWave, y: centerY - 30 - Math.abs(armWave) * 0.8 }
```

#### 3.3.3 舞蹈动画 (Dancing)
```javascript
const dancePhase1 = Math.sin(time * 1.2) * 0.6;
const bodyBob = Math.sin(time * 3) * 8;      // 身体上下跳动
const hipSway = Math.sin(time * 1.5) * 15;   // 臀部摇摆
```

### 3.4 轨迹渲染技术

#### 3.4.1 轨迹数据结构
```javascript
poseTrail = [
  [  // Frame 0
    [ {x, y, confidence}, {x, y, confidence}, ... ], // Person 0 keypoints
    [ {x, y, confidence}, ... ]  // Person 1 keypoints
  ],
  [  // Frame 1
    ...
  ]
]
maxTrailLength = 10  // 最大保存帧数
```

#### 3.4.2 轨迹渲染算法
```javascript
// 渐隐效果：早期帧透明度低，近期帧透明度高
const alpha = 0.1 + (frameIdx / totalFrames) * 0.7;

// 绘制关键点轨迹点
ctx.globalAlpha = alpha * 0.6;
ctx.fillStyle = color;
ctx.arc(x, y, 2.5, 0, Math.PI * 2);

// 绘制帧间连接线
ctx.globalAlpha = alpha * 0.4;
ctx.moveTo(x, y);
ctx.lineTo(nx, ny);  // 同一关键点在下一帧的位置
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部方法调用图

```
PoseDetectionCanvas
├── 初始化
│   ├── constructor(containerId, options)
│   ├── initializeComponent()
│   ├── createDOMStructure()
│   ├── initializeCanvas()
│   ├── setupEventHandlers()
│   └── setupPoseServiceSubscription()
│
├── 数据流处理
│   ├── handlePoseUpdate(update)
│   ├── renderPoseData(poseData)
│   ├── updateTrail(poseData)
│   └── renderTrail(ctx)
│
├── 控制方法
│   ├── start() / stop() / reconnect()
│   ├── setRenderMode(mode)
│   └── toggleTrail() / toggleDemo()
│
├── Demo 模式
│   ├── runDemo() / stopDemo()
│   ├── generateAnimatedPoseData(time)
│   ├── generateWalkingPerson() / generateWavingPerson() / generateDancingPerson()
│   └── calculateBoundingBox(keypoints)
│
├── 设置面板
│   ├── showSettings()
│   ├── createSettingsModal()
│   └── handleSettingsChange(data)
│
└── 工具方法
    ├── updateConnectionIndicator()
    ├── updateControls()
    ├── updateStats()
    ├── showError() / clearError()
    └── dispose()
```

### 4.2 外部依赖文件

| 文件路径 | 用途 | 导入方式 |
|---------|------|----------|
| `../utils/pose-renderer.js` | 姿态渲染引擎 | `import { PoseRenderer }` |
| `../services/pose.service.js` | 姿态数据服务 | `import { poseService }` |
| `../components/SettingsPanel.js` | 设置面板组件 | `import { SettingsPanel }` |

### 4.3 关键代码段

#### 4.3.1 姿态数据订阅与处理
```javascript
// 文件: ui/components/PoseDetectionCanvas.js:461-513
setupPoseServiceSubscription() {
  const unsubscribePose = poseService.subscribeToPoseUpdates((update) => {
    this.handlePoseUpdate(update);
  });
  this.unsubscribeFunctions.push(unsubscribePose);
}

handlePoseUpdate(update) {
  switch (update.type) {
    case 'pose_update':
      this.state.lastPoseData = update.data;
      this.state.frameCount++;
      this.updateTrail(update.data);
      this.renderPoseData(update.data);
      this.updateStats();
      break;
    // ... 其他状态处理
  }
}
```

#### 4.3.2 带轨迹的渲染逻辑
```javascript
// 文件: ui/components/PoseDetectionCanvas.js:515-555
renderPoseData(poseData) {
  if (this.showTrail && this.poseTrail.length > 1) {
    this.renderer.clearCanvas();
    this.renderTrail(this.renderer.ctx);
    this.renderCurrentFrameNoClean(poseData);  // 不清除直接渲染
  } else {
    this.renderer.render(poseData, { frameCount, connectionState });
  }
}

renderCurrentFrameNoClean(poseData) {
  // 临时禁用 clearCanvas 方法
  const origClear = this.renderer.clearCanvas.bind(this.renderer);
  this.renderer.clearCanvas = () => {};
  try {
    this.renderer.render(poseData, ...);
  } finally {
    this.renderer.clearCanvas = origClear;  // 恢复原方法
  }
}
```

#### 4.3.3 Demo 动画数据生成
```javascript
// 文件: ui/components/PoseDetectionCanvas.js:897-938
generateAnimatedPoseData(time) {
  const persons = [];
  persons.push(this.generateWalkingPerson(150, 250, time * 2));
  persons.push(this.generateWavingPerson(350, 270, time * 3));
  persons.push(this.generateDancingPerson(550, 260, time * 2.5));
  
  return {
    timestamp: new Date().toISOString(),
    frame_id: `demo_frame_${frameCount}`,
    persons: persons,
    zone_summary: { demo_zone: persons.length },
    metadata: { mock_data: true, source: 'animated_demo' }
  };
}
```

---

## 5. 依赖与外部交互

### 5.1 依赖服务接口

#### 5.1.1 PoseService (pose.service.js)
```javascript
// 订阅姿态更新
poseService.subscribeToPoseUpdates(callback): () => void

// 控制数据流
poseService.startPoseStream(options): Promise<connectionId>
poseService.stopPoseStream(): void
poseService.reconnectStream(): Promise<void>

// 配置更新
poseService.updateConfig(config): void
```

#### 5.1.2 PoseRenderer (pose-renderer.js)
```javascript
// 渲染方法
renderer.render(poseData, metadata): void
renderer.clearCanvas(): void
renderer.setMode(mode): void
renderer.updateConfig(config): void
renderer.resize(width, height): void

// 性能指标
renderer.getPerformanceMetrics(): { averageFps, renderTime, frameCount }
```

#### 5.1.3 SettingsPanel (SettingsPanel.js)
```javascript
// 回调设置
settingsPanel.setCallback('onSettingsChange', callback)
settingsPanel.setCallback('onRenderModeChange', callback)

// 公共方法
settingsPanel.show() / settingsPanel.hide()
settingsPanel.dispose()
```

### 5.2 WebSocket 消息协议

#### 5.2.1 订阅消息类型
| 消息类型 | 数据结构 | 说明 |
|---------|---------|------|
| `pose_update` | `{ type, data: PoseData }` | 姿态数据更新 |
| `connected` | `{ type, data: { status } }` | 连接成功 |
| `disconnected` | `{ type, event }` | 连接断开 |
| `error` | `{ type, error }` | 错误信息 |
| `connection_state` | `{ type, state }` | 连接状态变更 |

### 5.3 DOM 结构

```html
<div class="pose-detection-canvas-wrapper">
  <div class="pose-canvas-header">
    <div class="pose-canvas-title">
      <h3>Human Pose Detection</h3>
      <div class="connection-status">
        <span class="status-indicator" id="status-indicator-{id}"></span>
        <span class="status-text" id="status-text-{id}">Disconnected</span>
      </div>
    </div>
    <div class="pose-canvas-controls" id="controls-{id}">
      <button class="btn btn-start" id="start-btn-{id}">▶ Start</button>
      <button class="btn btn-stop" id="stop-btn-{id}">■ Stop</button>
      <button class="btn btn-reconnect" id="reconnect-btn-{id}">↻ Reconnect</button>
      <button class="btn btn-demo" id="demo-btn-{id}">⚙ Demo</button>
      <select class="mode-select" id="mode-select-{id}">
        <option value="skeleton">Skeleton</option>
        <option value="keypoints">Keypoints</option>
        <option value="heatmap">Heatmap</option>
        <option value="dense">Dense</option>
      </select>
      <button class="btn btn-trail" id="trail-btn-{id}">◯ Trail</button>
      <button class="btn btn-settings" id="settings-btn-{id}">⚙ Settings</button>
    </div>
  </div>
  <div class="pose-canvas-container">
    <canvas id="pose-canvas-{id}" class="pose-canvas"></canvas>
    <div class="pose-canvas-overlay" id="overlay-{id}">
      <div class="pose-stats" id="stats-{id}"></div>
      <div class="pose-error" id="error-{id}"></div>
    </div>
  </div>
</div>
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 严重程度 | 描述 | 缓解措施 |
|--------|---------|------|----------|
| **内存泄漏** | 中 | ResizeObserver 和 animationFrame 未正确清理 | 确保调用 `dispose()` |
| **性能瓶颈** | 中 | 高帧率下频繁 Canvas 重绘 | 限制 FPS，使用 requestAnimationFrame |
| **轨迹内存** | 低 | poseTrail 数组持续增长 | 限制 maxTrailLength |
| **XSS 风险** | 低 | 使用 textContent 替代 innerHTML | 已修复（updateStats 方法） |
| **回调异常** | 低 | 用户回调函数抛出异常 | 使用 try-catch 包裹 |

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| Canvas 容器不存在 | 抛出 `Error: Container with ID 'xxx' not found` |
| poseData 为空/格式错误 | 显示 "No pose data available" 提示 |
| 所有关键点置信度 < threshold | 不渲染该人员 |
| WebSocket 断开 | 显示断开状态，禁用控制按钮 |
| 浏览器标签页后台运行 | 可能降低帧率（浏览器策略） |
| 同时多个实例 | 每个实例独立工作，共享 poseService |

### 6.3 改进建议

#### 6.3.1 性能优化
```javascript
// 建议：使用 OffscreenCanvas 进行后台渲染
// 建议：实现 Web Worker 处理数据转换
// 建议：添加 FPS 自适应降级（复杂场景自动降低渲染质量）
```

#### 6.3.2 功能增强
```javascript
// 建议：支持多人姿态轨迹区分（不同颜色）
// 建议：添加姿态录制与回放功能
// 建议：支持手势识别结果叠加显示
// 建议：添加姿态异常检测告警
```

#### 6.3.3 代码重构
```javascript
// 建议：将 Demo 动画生成器提取为独立类 DemoPoseGenerator
// 建议：使用 TypeScript 添加类型定义
// 建议：将样式提取为 CSS 文件，减少内联样式
// 建议：添加单元测试（Jest + Canvas Mock）
```

#### 6.3.4 可访问性改进
```javascript
// 建议：添加 ARIA 标签支持屏幕阅读器
// 建议：支持键盘快捷键控制
// 建议：添加高对比度模式
```

### 6.4 配置调优建议

| 参数 | 默认值 | 建议值 | 说明 |
|------|--------|--------|------|
| `updateInterval` | 50ms | 33ms (30fps) | 平衡流畅度与性能 |
| `maxTrailLength` | 10 | 15-20 | 更长轨迹但更多内存 |
| `confidenceThreshold` | 0.3 | 0.2-0.4 | 根据场景调整 |
| `maxFps` | 30 | 25-60 | 根据硬件能力调整 |

---

## 7. 附录

### 7.1 COCO 关键点索引对照

| 索引 | 关键点 | 索引 | 关键点 |
|------|--------|------|--------|
| 0 | nose | 9 | right_wrist |
| 1 | left_eye | 10 | left_hip |
| 2 | right_eye | 11 | right_hip |
| 3 | left_ear | 12 | left_knee |
| 4 | right_ear | 13 | right_knee |
| 5 | left_shoulder | 14 | left_ankle |
| 6 | right_shoulder | 15 | right_ankle |
| 7 | left_elbow | 16 | - |
| 8 | right_elbow | | |

### 7.2 文件统计

- **总行数**: ~1553 行
- **代码行数**: ~1200 行
- **注释行数**: ~150 行
- **空行**: ~200 行
- **主要方法**: 45+
