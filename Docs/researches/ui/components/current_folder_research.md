# ui/components 目录深度研究文档

**研究范围**: `ui/components/*` - WiFi DensePose 前端 UI 组件库  
**执行器**: kimi (k2p5)  
**研究时间**: 2026-04-05  

---

## 1. 场景与职责

### 1.1 整体定位

`ui/components` 是 WiFi DensePose 项目的前端组件库，负责实现基于 WiFi CSI (Channel State Information) 信号的人体姿态检测与可视化系统的用户界面。该系统通过 ESP32 硬件采集 WiFi 信号，利用深度学习模型推断人体姿态，并在 Web 界面中实时展示。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **姿态可视化** | 将后端推断的人体骨骼关键点渲染为 2D/3D 可视化效果 |
| **实时数据流** | 通过 WebSocket 接收实时 CSI 数据和姿态推断结果 |
| **硬件状态监控** | 展示 ESP32 节点连接状态、信号质量、RSSI 等指标 |
| **模型管理** | 支持加载/卸载训练好的姿态推断模型 (.rvf 格式) |
| **训练数据录制** | 提供 CSI 数据录制功能用于模型训练 |
| **系统健康监测** | 监控后端 API 和 WebSocket 连接健康状态 |

### 1.3 应用场景

1. **实时监控模式**: 连接 ESP32 硬件，实时展示检测到的姿态
2. **模拟演示模式**: 无硬件时使用客户端模拟数据进行演示
3. **模型训练模式**: 录制 CSI 数据并训练新的姿态推断模型
4. **A/B 对比模式**: 同时对比信号派生和模型推断两种姿态估计方式

---

## 2. 功能点目的

### 2.1 组件功能矩阵

| 组件 | 核心功能 | 主要用户 |
|------|----------|----------|
| `DashboardTab` | 系统概览、健康状态、统计指标 | 运维人员 |
| `LiveDemoTab` | 实时姿态检测主界面、模型控制 | 演示用户 |
| `PoseDetectionCanvas` | 姿态渲染画布、多种渲染模式 | 终端用户 |
| `SensingTab` | WiFi 信号 3D 可视化、CSI 特征展示 | 技术用户 |
| `HardwareTab` | 天线阵列模拟、CSI 值展示 | 硬件调试 |
| `SettingsPanel` | 渲染参数、连接配置、训练配置 | 高级用户 |
| `ModelPanel` | 模型库管理、LoRA 配置 | 模型开发者 |
| `TrainingPanel` | 数据录制、训练进度监控 | 算法工程师 |
| `TabManager` | 标签页导航管理 | - |

### 2.2 3D 可视化组件功能

| 组件 | 3D 功能 | 技术依赖 |
|------|---------|----------|
| `body-model.js` | 人体骨骼 3D 模型、DensePose 24 部位映射 | Three.js |
| `environment.js` | 房间环境、AP/RX 标记、检测区域、热力图 | Three.js |
| `scene.js` | Three.js 场景管理、相机控制、光照 | Three.js |
| `gaussian-splats.js` | 高斯点云信号场可视化 | Three.js ShaderMaterial |
| `signal-viz.js` | CSI 幅度热力图、相位图、多普勒频谱 | Three.js |
| `dashboard-hud.js` | HUD 叠加层、FPS、置信度指示器 | DOM + CSS |

---

## 3. 具体技术实现

### 3.1 架构模式

```
┌─────────────────────────────────────────────────────────────┐
│                      WiFiDensePoseApp                       │
│                    (ui/app.js - 入口)                        │
└───────────────────────┬─────────────────────────────────────┘
                        │
    ┌───────────────────┼───────────────────┐
    ▼                   ▼                   ▼
┌──────────┐     ┌──────────┐     ┌────────────────┐
│ Tab 组件  │     │ Service  │     │ 3D/2D 渲染组件  │
├──────────┤     ├──────────┤     ├────────────────┤
│Dashboard │     │pose      │     │PoseDetection   │
│LiveDemo  │◄───►│sensing   │◄───►│Canvas          │
│Sensing   │     │health    │     │GaussianSplat   │
│Hardware  │     │stream    │     │Renderer        │
│Training  │     │websocket │     │BodyModel       │
└──────────┘     └──────────┘     └────────────────┘
```

### 3.2 关键数据流

#### 3.2.1 实时姿态数据流

```javascript
// 1. WebSocket 连接建立 (pose.service.js:119-198)
wsService.connect(API_CONFIG.ENDPOINTS.STREAM.WS_POSE, params, handlers)

// 2. 消息处理流程 (pose.service.js:268-379)
handlePoseMessage(data) {
  // - 验证消息结构
  // - 转换 zone-based 数据到 REST API 格式
  // - 通知订阅者
}

// 3. 数据转换 (pose.service.js:491-544)
convertZoneDataToRestFormat(zoneData, zoneId, originalMessage) {
  // 提取 persons 数组
  // 创建 zone_summary
  // 保留 pose_source 标记 (signal_derived | model_inference)
}

// 4. 渲染流程 (pose-renderer.js:117-163)
render(poseData, metadata) {
  // 根据 mode 选择渲染方式
  // - skeleton: 骨骼连线
  // - keypoints: 关键点
  // - heatmap: 高斯热力图
  // - dense: 身体部位填充
}
```

#### 3.2.2 CSI 信号数据流

```javascript
// 1. SensingService 连接 (sensing.service.js:109-155)
WebSocket 连接到 ws://${host}/ws/sensing

// 2. 数据源检测 (sensing.service.js:278-306)
_detectServerSource() {
  // 查询 /api/v1/status 确定数据源
  // esp32/wifi/live → 'live'
  // simulated/simulate → 'server-simulated'
}

// 3. 数据分发 (sensing.service.js:315-356)
_handleData(data) {
  // 更新 RSSI 历史
  // 通知所有监听器
}

// 4. 3D 可视化更新 (gaussian-splats.js:305-416)
update(data) {
  // 更新信号场 splats
  // 更新身体干扰 blob
  // 更新节点标记位置
}
```

### 3.3 关键数据结构

#### 3.3.1 姿态数据格式 (COCO 17 关键点)

```javascript
// 关键点索引定义 (COCO format)
const COCO_KEYPOINTS = [
  0: 'nose',
  1: 'left_eye', 2: 'right_eye',
  3: 'left_ear', 4: 'right_ear',
  5: 'left_shoulder', 6: 'right_shoulder',
  7: 'left_elbow', 8: 'right_elbow',
  9: 'left_wrist', 10: 'right_wrist',
  11: 'left_hip', 12: 'right_hip',
  13: 'left_knee', 14: 'right_knee',
  15: 'left_ankle', 16: 'right_ankle'
];

// 骨骼连接定义 (pose-renderer.js:52-57)
const SKELETON_CONNECTIONS = [
  [15, 13], [13, 11], [16, 14], [14, 12], [11, 12], // 头部/躯干
  [5, 11], [6, 12], [5, 6],                          // 躯干
  [5, 7], [6, 8], [7, 9], [8, 10],                   // 手臂
  [11, 13], [12, 14], [13, 15], [14, 16]             // 腿部
];

// PoseData 结构
{
  timestamp: "2026-04-05T04:30:00Z",
  frame_id: "ws_frame_1234567890",
  persons: [{
    person_id: "person_0",
    confidence: 0.85,
    keypoints: [
      { x: 0.5, y: 0.3, confidence: 0.92 }, // nose
      // ... 16 more keypoints
    ],
    bbox: { x: 100, y: 50, width: 200, height: 400 }
  }],
  zone_summary: { "zone_1": 1 },
  pose_source: "signal_derived" | "model_inference",
  processing_time_ms: 12.5
}
```

#### 3.3.2 CSI 信号数据结构

```javascript
// SensingUpdate 结构
{
  type: "sensing_update",
  timestamp: 1712280000,
  source: "esp32" | "simulated",
  nodes: [{
    node_id: 1,
    rssi_dbm: -45.5,
    position: [2, 0, 1.5]
  }],
  features: {
    mean_rssi: -45.5,
    variance: 2.3,
    motion_band_power: 0.15,
    breathing_band_power: 0.08,
    dominant_freq_hz: 0.35,
    change_points: 2
  },
  classification: {
    motion_level: "active" | "present_still" | "absent",
    presence: true,
    confidence: 0.85
  },
  signal_field: {
    grid_size: [20, 1, 20],
    values: [/* 400 floats, 0-1 */]
  }
}
```

### 3.4 渲染技术细节

#### 3.4.1 4 种渲染模式实现

```javascript
// 1. Skeleton 模式 (pose-renderer.js:177-220)
// - 绘制骨骼连线 (16 条连接线)
// - 绘制关键点 (17 个点)
// - 支持置信度阈值过滤
// - 渐变颜色和发光效果

// 2. Keypoints 模式 (pose-renderer.js:223-243)
// - 仅绘制关键点
// - 增强模式显示标签
// - 彩色编码不同部位

// 3. Heatmap 模式 (pose-renderer.js:246-285)
// - 每个关键点渲染径向渐变
// - 高斯分布模拟
// - 半透明叠加

// 4. Dense 模式 (pose-renderer.js:288-348)
// - 身体部位分组填充
// - 6 个部位: head, torso, left_arm, right_arm, left_leg, right_leg
// - 多边形填充 + 描边
```

#### 3.4.2 3D 高斯点云渲染

```javascript
// 自定义 Shader (gaussian-splats.js:17-46)
const SPLAT_VERTEX = `
  attribute float splatSize;
  attribute vec3  splatColor;
  attribute float splatOpacity;
  varying vec3  vColor;
  varying float vOpacity;
  void main() {
    vColor   = splatColor;
    vOpacity = splatOpacity;
    vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
    gl_PointSize = splatSize * (300.0 / -mvPosition.z);
    gl_Position  = projectionMatrix * mvPosition;
  }
`;

const SPLAT_FRAGMENT = `
  varying vec3  vColor;
  varying float vOpacity;
  void main() {
    float dist = length(gl_PointCoord - vec2(0.5));
    if (dist > 0.5) discard;
    float alpha = smoothstep(0.5, 0.2, dist) * vOpacity;
    gl_FragColor = vec4(vColor, alpha);
  }
`;
```

### 3.5 状态管理

```javascript
// LiveDemoTab 状态机 (LiveDemoTab.js:14-71)
state = {
  isActive: false,           // 是否正在运行
  connectionState: 'disconnected',
  currentZone: 'zone_1',
  debugMode: false,
  autoReconnect: true,
  renderMode: 'skeleton',
  poseSource: 'unknown'      // unknown | signal_derived | model_inference
};

// SensingService 数据源状态 (sensing.service.js:35-40)
_dataSource = 'reconnecting' | 'live' | 'server-simulated' | 'simulated';

// 状态转换:
// 1. 启动时 → 'reconnecting'
// 2. WebSocket 连接成功 → 等待服务器状态
// 3. 服务器返回 esp32 → 'live'
// 4. 服务器返回 simulated → 'server-simulated'
// 5. 重试 5 次后失败 → 'simulated' (客户端模拟)
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心组件文件

| 文件 | 行数 | 关键类/函数 |
|------|------|-------------|
| `DashboardTab.js` | 437 | `DashboardTab` - 系统仪表盘 |
| `LiveDemoTab.js` | 1886 | `LiveDemoTab` - 实时演示主界面 |
| `PoseDetectionCanvas.js` | 1553 | `PoseDetectionCanvas` - 姿态检测画布 |
| `SensingTab.js` | 402 | `SensingTab` - WiFi 感知可视化 |
| `SettingsPanel.js` | 972 | `SettingsPanel` - 设置面板 |
| `ModelPanel.js` | 230 | `ModelPanel` - 模型管理 |
| `TrainingPanel.js` | 419 | `TrainingPanel` - 训练面板 |
| `TabManager.js` | 138 | `TabManager` - 标签管理 |
| `HardwareTab.js` | 174 | `HardwareTab` - 硬件模拟 |

### 4.2 3D/渲染组件文件

| 文件 | 行数 | 关键类/函数 |
|------|------|-------------|
| `body-model.js` | 645 | `BodyModel`, `BodyModelManager` |
| `environment.js` | 476 | `Environment` - 房间环境 |
| `scene.js` | 196 | `Scene` - Three.js 场景管理 |
| `gaussian-splats.js` | 452 | `GaussianSplatRenderer` |
| `signal-viz.js` | 467 | `SignalVisualization` |
| `dashboard-hud.js` | 429 | `DashboardHUD` |

### 4.3 关键代码路径

#### 4.3.1 姿态渲染流程

```
1. ui/components/PoseDetectionCanvas.js:471-512
   handlePoseUpdate(update) → 处理不同类型的姿态更新

2. ui/components/PoseDetectionCanvas.js:515-555
   renderPoseData(poseData) → 调用渲染器

3. ui/utils/pose-renderer.js:117-163
   render(poseData, metadata) → 主渲染入口

4. ui/utils/pose-renderer.js:177-220
   renderSkeletonMode(poseData, metadata) → 骨骼模式

5. ui/utils/pose-renderer.js:351-398
   renderSkeleton(keypoints, confidence) → 绘制骨骼连线

6. ui/utils/pose-renderer.js:401-453
   renderKeypoints(keypoints, confidence) → 绘制关键点
```

#### 4.3.2 WebSocket 数据流

```
1. ui/services/websocket.service.js:38-114
   connect(endpoint, params, handlers) → 建立 WebSocket 连接

2. ui/services/pose.service.js:119-198
   startPoseStream(options) → 启动姿态流

3. ui/services/pose.service.js:268-379
   handlePoseMessage(data) → 处理姿态消息

4. ui/services/sensing.service.js:132-154
   WebSocket onmessage → 处理 CSI 数据
```

#### 4.3.3 模型加载流程

```
1. ui/components/LiveDemoTab.js:1502-1518
   fetchModels() → 获取可用模型列表

2. ui/components/LiveDemoTab.js:1536-1583
   handleLoadModel() → 加载模型

3. ui/components/LiveDemoTab.js:1585-1601
   handleUnloadModel() → 卸载模型

4. ui/components/ModelPanel.js:62-73
   refresh() → 刷新模型列表
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 加载方式 |
|------|------|----------|
| **Three.js** | 3D 渲染 (r128) | CDN 动态加载 |
| **OrbitControls** | 相机轨道控制 | CDN (与 Three.js 一起) |

### 5.2 内部依赖关系

```
ui/components/
├── DashboardTab.js
│   └── services: health.service.js, pose.service.js, sensing.service.js
├── LiveDemoTab.js
│   ├── components: PoseDetectionCanvas.js
│   └── services: pose.service.js, stream.service.js, websocket.service.js, sensing.service.js
│   └── lazy: model.service.js, training.service.js
├── PoseDetectionCanvas.js
│   ├── utils: pose-renderer.js
│   └── components: SettingsPanel.js
├── SensingTab.js
│   ├── services: sensing.service.js
│   └── components: gaussian-splats.js
├── SettingsPanel.js
│   └── services: pose.service.js, websocket.service.js
├── ModelPanel.js
│   └── services: model.service.js
├── TrainingPanel.js
│   └── services: training.service.js
└── HardwareTab.js
    └── (无外部依赖，纯模拟)
```

### 5.3 后端 API 交互

#### 5.3.1 REST API 端点

```javascript
// ui/config/api.config.js
ENDPOINTS: {
  POSE: {
    CURRENT: '/api/v1/pose/current',
    ANALYZE: '/api/v1/pose/analyze',
    ZONE_OCCUPANCY: '/api/v1/pose/zones/{zone_id}/occupancy',
    ZONES_SUMMARY: '/api/v1/pose/zones/summary',
    STATS: '/api/v1/pose/stats'
  },
  STREAM: {
    STATUS: '/api/v1/stream/status',
    START: '/api/v1/stream/start',
    STOP: '/api/v1/stream/stop'
  },
  HEALTH: {
    SYSTEM: '/health/health',
    READY: '/health/ready',
    LIVE: '/health/live'
  }
}
```

#### 5.3.2 WebSocket 端点

```javascript
// WebSocket 连接
WS_POSE: '/api/v1/stream/pose'      // 姿态数据流
WS_EVENTS: '/api/v1/stream/events'  // 系统事件流
/ws/sensing                          // CSI 感知数据流 (端口 8765)
```

### 5.4 硬件交互

```
ESP32 节点 → WiFi CSI 数据 → 后端 Python 服务 → WebSocket → SensingTab/GaussianSplatRenderer
                    ↓
              DensePose 模型推断 → 姿态数据 → LiveDemoTab/PoseDetectionCanvas
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 代码位置 |
|------|------|----------|
| **内存泄漏** | 3D 场景未正确释放 | `gaussian-splats.js`, `body-model.js` 的 dispose 方法 |
| **WebSocket 重连风暴** | 高频重连导致服务器压力 | `websocket.service.js:404-454` 重连逻辑 |
| **Canvas 尺寸溢出** | 窗口 resize 时渲染异常 | `PoseDetectionCanvas.js:407-425` ResizeObserver |
| **模拟数据误判** | 客户端模拟与服务器模拟混淆 | `sensing.service.js:185-195` _fallbackToSimulation |
| **XSS 风险** | innerHTML 使用 | 多处使用 textContent 替代，但需持续审计 |

### 6.2 边界条件

| 边界 | 处理策略 | 代码位置 |
|------|----------|----------|
| 无硬件连接 | 自动降级到客户端模拟 | `sensing.service.js:177-181` |
| 后端不可达 | 静默失败，显示离线状态 | `DashboardTab.js:54-58` |
| 多人检测 (>10) | 截断并警告 | `pose.service.js:412-414` |
| 低置信度检测 | 阈值过滤 (0.3 默认) | `pose-renderer.js:185-188` |
| 浏览器标签隐藏 | 暂停健康检查 | `app.js:246-256` |
| 移动端适配 | 响应式布局 | `LiveDemoTab.js:331-986` CSS media queries |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **Web Worker 卸载**: 将 CSI 数据解析和姿态平滑计算移至 Web Worker
   ```javascript
   // 建议: 创建 csi-processor.worker.js
   // 当前在主线程处理: pose-renderer.js:59-98 (lerp smoothing)
   ```

2. **虚拟滚动**: 训练面板录制列表长时优化
   ```javascript
   // TrainingPanel.js:197-228 _renderRecordings
   // 建议: 使用虚拟滚动处理大量录制项
   ```

3. **Canvas 离屏渲染**: 3D 场景使用 OffscreenCanvas
   ```javascript
   // gaussian-splats.js:100-103
   // 建议: 检测支持后使用 OffscreenCanvas + requestAnimationFrame
   ```

#### 6.3.2 可靠性改进

1. **连接状态机重构**: 当前状态分散在多个服务中
   ```javascript
   // 建议: 统一状态管理
   // 当前: sensingService._dataSource, poseService.connectionState, wsService.connections
   ```

2. **错误边界**: 添加 React/Vue 风格的错误边界
   ```javascript
   // 建议: 在 app.js 中添加全局组件错误捕获
   // 当前: 各组件自行 try-catch
   ```

3. **数据验证强化**: 使用 JSON Schema 验证后端数据
   ```javascript
   // 当前: 手动验证 (pose.service.js:382-432)
   // 建议: 引入 zod 或 ajv 进行运行时类型检查
   ```

#### 6.3.3 功能扩展

1. **录制回放**: 支持录制数据的回放和导出
   ```javascript
   // 建议: 在 TrainingPanel 添加 playback 功能
   // 依赖: 需要后端支持录制文件流式读取
   ```

2. **多房间支持**: 当前 zone 系统较为简单
   ```javascript
   // 建议: 支持动态区域配置和拖拽调整
   // 当前: environment.js:28-32 硬编码 3 个 zone
   ```

3. **模型热切换**: 无中断切换不同模型
   ```javascript
   // 建议: 添加模型预加载和 A/B 测试框架
   // 当前: LiveDemoTab.js:1667-1719 基础 split-view
   ```

### 6.4 代码质量指标

| 指标 | 当前状态 | 建议 |
|------|----------|------|
| 测试覆盖率 | 无单元测试 | 添加 Jest + Testing Library |
| 类型安全 | 纯 JavaScript | 迁移到 TypeScript |
| 文档注释 | 部分 JSDoc | 统一使用 TypeScript 类型 |
| 代码重复 | CSS 样式重复 | 提取共享 CSS 变量 |
| 依赖管理 | CDN 加载 Three.js | 使用 npm 管理版本 |

---

## 7. 附录

### 7.1 文件清单

```
ui/components/
├── DashboardTab.js          # 437 lines
├── HardwareTab.js           # 174 lines
├── LiveDemoTab.js           # 1886 lines
├── ModelPanel.js            # 230 lines
├── PoseDetectionCanvas.js   # 1553 lines
├── SensingTab.js            # 402 lines
├── SettingsPanel.js         # 972 lines
├── TabManager.js            # 138 lines
├── TrainingPanel.js         # 419 lines
├── body-model.js            # 645 lines
├── dashboard-hud.js         # 429 lines
├── environment.js           # 476 lines
├── gaussian-splats.js       # 452 lines
├── scene.js                 # 196 lines
└── signal-viz.js            # 467 lines
```

### 7.2 关键常量

```javascript
// 渲染模式
const RENDER_MODES = ['skeleton', 'keypoints', 'heatmap', 'dense'];

// 数据源状态
const DATA_SOURCES = ['live', 'server-simulated', 'reconnecting', 'simulated'];

// 置信度阈值
const CONFIDENCE_THRESHOLDS = {
  DEFAULT: 0.3,
  MODEL_INFERENCE: 0.15,
  KEYPOINT: 0.1
};

// WebSocket 重连配置
const WS_CONFIG = {
  MAX_RECONNECT_ATTEMPTS: 10,
  RECONNECT_DELAYS: [1000, 2000, 4000, 8000, 16000, 30000],
  HEARTBEAT_INTERVAL: 30000
};
```

### 7.3 调试技巧

```javascript
// 启用调试日志
wsService.enableDebugLogging();
poseService.logger.debug = console.debug;

// 检查连接状态
wsService.getAllConnectionStats();
sensingService.dataSource;

// 导出日志
// LiveDemoTab 界面点击 "Export Logs" 按钮
```

---

*文档生成完成 - 研究执行器: kimi (k2p5)*
