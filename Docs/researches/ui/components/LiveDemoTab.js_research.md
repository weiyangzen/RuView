# LiveDemoTab.js 深度研究文档

## 文件信息
- **路径**: `ui/components/LiveDemoTab.js`
- **大小**: 59,299 bytes
- **类型**: JavaScript UI 组件 (Enhanced Version)

---

## 一、场景与职责

LiveDemoTab 是 WiFi-DensePose UI 系统的**核心实时演示组件**，提供完整的人体姿态检测实时可视化功能。它是系统最重要的用户交互界面，集成了姿态检测、模型控制、训练管理和 A/B 对比等高级功能。

### 核心职责
1. **实时姿态检测可视化**: 通过 PoseDetectionCanvas 展示检测到的姿态数据
2. **数据源管理**: 自动检测并显示数据来源 (ESP32 硬件/模拟数据/离线模式)
3. **模型控制**: 加载/卸载 RVF 模型，切换 LoRA 配置
4. **训练集成**: 快速录制数据，查看训练状态
5. **A/B 对比**: 信号推导 vs 模型推理的并排对比
6. **性能监控**: 实时显示帧率、连接状态、错误统计

### 典型使用场景
- **实时演示**: 向客户展示系统检测能力
- **模型调试**: 对比不同模型的检测效果
- **数据采集**: 快速录制训练数据
- **系统调试**: 查看详细的连接和性能指标

---

## 二、功能点目的

### 2.1 数据源自动检测
```javascript
// 第124-134行
const tryAutoStart = () => {
  if (this._autoStartOnce || this.state.isActive) return;
  const ds = sensingService.dataSource;
  if (ds === 'live' || ds === 'server-simulated') {
    this._autoStartOnce = true;
    this.logger.info('Auto-starting pose detection (data source: ' + ds + ')');
    this.startDemo();
  }
};
```

**设计意图**: 当后端服务可用时自动启动检测，减少用户操作步骤。

### 2.2 姿态来源指示器
```javascript
// 第23-24行
poseSource: 'unknown'  // 'unknown' | 'signal_derived' | 'model_inference'
```

| 来源类型 | 含义 | 显示样式 |
|----------|------|----------|
| signal_derived | 从 CSI 信号特征推导 | 绿色标签 |
| model_inference | 神经网络模型推理 | 蓝色标签 |
| unknown | 等待第一帧数据 | 灰色标签 |

### 2.3 模型控制系统
```javascript
// 第41-48行
this.modelState = {
  models: [],              // 可用模型列表
  activeModelId: null,     // 当前激活模型
  activeModelInfo: null,   // 模型详细信息
  loraProfiles: [],        // LoRA 配置列表
  selectedLoraProfile: null,
  loading: false
};
```

### 2.4 A/B 分屏对比
```javascript
// 第59行
this.splitViewActive = false;  // 控制分屏显示
```

**功能**: 左侧显示信号推导结果，右侧显示模型推理结果，便于直观对比两种方法的差异。

### 2.5 训练快速面板
```javascript
// 第51-56行
this.trainingState = {
  status: 'idle',       // 'idle' | 'training' | 'recording'
  epoch: 0,
  totalEpochs: 0,
  showTrainingPanel: false
};
```

---

## 三、具体技术实现

### 3.1 架构设计
```
LiveDemoTab
├── State Management
│   ├── state (UI 状态)
│   ├── modelState (模型状态)
│   ├── trainingState (训练状态)
│   ├── metrics (性能指标)
│   └── subscriptions (订阅管理)
│
├── Lifecycle
│   ├── init()                    - 初始化
│   ├── createEnhancedStructure() - 创建 DOM
│   ├── setupEnhancedControls()   - 绑定事件
│   ├── setupMonitoring()         - 启动监控
│   └── dispose()                 - 资源清理
│
├── Core Features
│   ├── startDemo() / stopDemo()  - 启停检测
│   ├── Model Control Methods     - 模型管理
│   ├── Split View Methods        - A/B 对比
│   └── Training Methods          - 训练集成
│
└── UI Updates
    ├── updateUI()                - 主更新入口
    ├── updateSourceBanner()      - 数据源横幅
    ├── updateMetricsDisplay()    - 性能指标
    └── updatePoseSourceIndicator() - 来源指示
```

### 3.2 关键数据结构

#### 组件状态
```javascript
{
  isActive: boolean,           // 检测是否运行中
  connectionState: string,     // 'disconnected' | 'connecting' | 'connected' | 'error'
  currentZone: string,         // 当前区域 ID
  debugMode: boolean,          // 调试面板显示
  autoReconnect: boolean,      // 自动重连开关
  renderMode: string,          // 'skeleton' | 'keypoints' | 'heatmap' | 'dense'
  poseSource: string           // 姿态数据来源
}
```

#### 性能指标
```javascript
{
  startTime: number,           // 启动时间戳
  frameCount: number,          // 处理帧数
  errorCount: number,          // 错误计数
  lastUpdate: number,          // 最后更新时间
  connectionAttempts: number   // 连接尝试次数
}
```

#### 配置选项
```javascript
{
  defaultZone: 'zone_1',
  reconnectDelay: 3000,        // 重连延迟 (ms)
  healthCheckInterval: 10000,  // 健康检查间隔 (ms)
  maxConnectionAttempts: 5,    // 最大重连次数
  enablePerformanceMonitoring: true
}
```

### 3.3 关键流程

#### 初始化流程
```javascript
async init() {
  // 1. 懒加载可选服务
  await import('../services/model.service.js');
  await import('../services/training.service.js');
  
  // 2. 创建 DOM 结构
  this.createEnhancedStructure();
  
  // 3. 初始化姿态画布
  this.initializePoseCanvas();
  
  // 4. 设置控制和监控
  this.setupEnhancedControls();
  this.setupMonitoring();
  
  // 5. 获取模型列表
  this.fetchModels();
  
  // 6. 设置服务监听
  this.setupServiceListeners();
  
  // 7. 自动启动检测 (如果后端可用)
  setTimeout(tryAutoStart, 2000);
}
```

#### 姿态更新处理流程
```javascript
handlePoseUpdate(data) {
  // 1. 更新计数器
  this.metrics.frameCount++;
  this.metrics.lastUpdate = Date.now();
  
  // 2. 检测姿态来源变化
  if (data.pose_source && data.pose_source !== this.state.poseSource) {
    this.setState({ poseSource: data.pose_source });
  }
  
  // 3. 更新调试输出
  this.updateDebugOutput(`Pose update: ${data.persons?.length || 0} persons`);
}
```

#### 模型加载流程
```javascript
async handleLoadModel() {
  // 1. 获取选中的模型
  const modelId = selector?.value;
  if (!modelId) return;
  
  // 2. 设置加载状态
  this.modelState.loading = true;
  this.setModelStatus('Loading...');
  
  // 3. 调用服务加载
  await modelService.loadModel(modelId);
  
  // 4. 获取模型详情
  const info = await modelService.getModel(modelId);
  
  // 5. 获取 LoRA 配置
  const profiles = await modelService.getLoraProfiles();
  
  // 6. 更新 UI
  this.modelState.activeModelId = modelId;
  this.modelState.activeModelInfo = info;
  this.modelState.loraProfiles = profiles;
  this.updateModelUI();
  
  // 7. 更新姿态来源
  this.setState({ poseSource: 'model_inference' });
}
```

### 3.4 数据源横幅逻辑
```javascript
updateSourceBanner() {
  const ds = sensingService.dataSource;
  const config = {
    'live':             { text: 'LIVE — ESP32 Hardware Connected',       cls: 'demo-source-live' },
    'server-simulated': { text: 'SIMULATED DATA — No Hardware Detected', cls: 'demo-source-sim' },
    'reconnecting':     { text: 'RECONNECTING TO SERVER...',             cls: 'demo-source-reconnecting' },
    'simulated':        { text: 'OFFLINE — Server Unreachable, Local Sim', cls: 'demo-source-offline' },
  };
  // 应用样式和文本
}
```

---

## 四、关键代码路径与文件引用

### 4.1 依赖关系图
```
LiveDemoTab.js
├── PoseDetectionCanvas.js      (姿态可视化)
├── pose.service.js             (姿态数据服务)
├── stream.service.js           (流控制服务)
├── websocket.service.js        (WebSocket 管理)
├── sensing.service.js          (数据源服务)
├── model.service.js            (模型管理) [懒加载]
├── training.service.js         (训练服务) [懒加载]
└── 被调用方:
    └── TabManager.js           (标签页管理)
```

### 4.2 关键代码位置

| 功能 | 行号 | 说明 |
|------|------|------|
| 状态定义 | 16-72 | 组件所有状态初始化 |
| Logger | 74-81 | 带时间戳的日志工具 |
| init() | 84-140 | 主初始化函数 |
| createEnhancedStructure() | 142-329 | DOM 结构创建 |
| addEnhancedStyles() | 331-986 | 内联 CSS 样式 |
| initializePoseCanvas() | 988-1021 | 姿态画布初始化 |
| setupEnhancedControls() | 1023-1078 | 控制按钮事件绑定 |
| setupMonitoring() | 1080-1111 | 监控定时器设置 |
| startDemo() | 1143-1171 | 启动检测 |
| stopDemo() | 1174-1197 | 停止检测 |
| Model Control | 1500-1665 | 模型加载/卸载/LoRA |
| Split View | 1667-1719 | A/B 对比功能 |
| Training | 1721-1796 | 训练集成 |
| dispose() | 1851-1885 | 资源清理 |

### 4.3 外部 API 调用

```javascript
// pose.service.js
poseService.startPoseStream({ zoneIds, minConfidence, maxFps })
poseService.stopPoseStream()
poseService.reconnectStream()
poseService.healthCheck()
poseService.clearValidationErrors()
poseService.getPerformanceMetrics()

// model.service.js (懒加载)
modelService.listModels()
modelService.getActiveModel()
modelService.loadModel(modelId)
modelService.unloadModel()
modelService.getModel(modelId)
modelService.getLoraProfiles()
modelService.activateLoraProfile(modelId, profileName)

// training.service.js (懒加载)
trainingService.startRecording(config)

// sensing.service.js
sensingService.dataSource
sensingService.onStateChange(callback)
sensingService.onData(callback)

// websocket.service.js
wsService.getAllConnectionStats()
```

---

## 五、依赖与外部交互

### 5.1 依赖服务

| 服务 | 路径 | 用途 | 加载方式 |
|------|------|------|----------|
| PoseDetectionCanvas | `./PoseDetectionCanvas.js` | 姿态可视化 | 同步导入 |
| poseService | `../services/pose.service.js` | 姿态数据 | 同步导入 |
| streamService | `../services/stream.service.js` | 流控制 | 同步导入 |
| wsService | `../services/websocket.service.js` | WebSocket | 同步导入 |
| sensingService | `../services/sensing.service.js` | 数据源 | 同步导入 |
| modelService | `../services/model.service.js` | 模型管理 | 懒加载 |
| trainingService | `../services/training.service.js` | 训练 | 懒加载 |

### 5.2 DOM 结构

组件创建复杂的 DOM 结构，主要包括：
```html
<div class="live-demo-enhanced">
  <div id="demo-source-banner">...</div>        <!-- 数据源横幅 -->
  <div class="demo-header">...</div>            <!-- 标题和控制 -->
  <div class="demo-content">
    <div class="demo-main">
      <div id="pose-detection-main">...</div>   <!-- 姿态画布容器 -->
    </div>
    <div class="demo-sidebar">
      <div class="metrics-panel">...</div>      <!-- 性能指标 -->
      <div class="pose-source-panel">...</div>  <!-- 来源指示 -->
      <div class="model-control-panel">...</div><!-- 模型控制 -->
      <div class="split-view-panel">...</div>   <!-- A/B 对比 -->
      <div class="training-quick-panel">...</div><!-- 训练面板 -->
      <div class="setup-guide-panel">...</div>  <!-- 设置指南 -->
      <div class="health-panel">...</div>       <!-- 健康检查 -->
      <div class="debug-panel">...</div>        <!-- 调试面板 -->
    </div>
  </div>
</div>
```

### 5.3 事件订阅

```javascript
// 姿态服务订阅
poseService.subscribeToPoseUpdates()

// 感知服务订阅
sensingService.onStateChange()
sensingService.onData()

// 模型服务事件
modelService.on('model-loaded', ...)
modelService.on('model-unloaded', ...)

// 训练服务事件
trainingService.on('progress', ...)
trainingService.on('training-stopped', ...)

// 画布回调
poseCanvas.setCallback('onStateChange', ...)
poseCanvas.setCallback('onPoseUpdate', ...)
poseCanvas.setCallback('onError', ...)
poseCanvas.setCallback('onConnectionChange', ...)
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 风险1: 懒加载服务失败处理
```javascript
// 第89-96行
try {
  const mod = await import('../services/model.service.js');
  modelService = mod.modelService;
} catch (e) { /* model features disabled */ }
```

**问题**: 服务加载失败被静默忽略，用户不知道模型功能不可用。

**建议**:
```javascript
catch (e) {
  this.logger.warn('Model service unavailable', e);
  this.showServiceUnavailable('model');
}
```

#### 风险2: 定时器累积
```javascript
// 第1083-1086行, 1089-1091行
this.healthCheckInterval = setInterval(...);
this.uiUpdateInterval = setInterval(...);
```

**问题**: 如果 init() 被多次调用，会创建多个定时器。

**建议**: 在设置前检查并清理已有定时器。

#### 风险3: 自动启动竞态条件
```javascript
// 第121-134行
setTimeout(tryAutoStart, 2000);
this._autoStartUnsub = sensingService.onStateChange(tryAutoStart);
```

**问题**: 如果 2 秒内连接状态变化，可能触发两次启动。

**建议**: 加强 `_autoStartOnce` 检查逻辑。

#### 风险4: 内存泄漏
```javascript
// 第1851-1885行 dispose()
```

**问题**: 虽然取消了大部分订阅，但某些 DOM 事件监听器可能未完全清理。

**建议**: 使用 AbortController 统一管理事件监听。

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 模型加载超时 | 无超时处理 | 可能长时间卡在 loading 状态 |
| 训练服务不可用 | 静默失败 | 用户点击训练按钮无响应 |
| 画布初始化失败 | 抛出错误 | 整个组件初始化失败 |
| 快速切换区域 | 可能中断连接 | 需要更好的状态管理 |
| 长时间运行 | 内存累积 | metrics 和日志持续增长 |

### 6.3 改进建议

#### 建议1: 添加超时处理
```javascript
async handleLoadModel() {
  const TIMEOUT = 30000; // 30秒
  const timeoutPromise = new Promise((_, reject) => 
    setTimeout(() => reject(new Error('Load timeout')), TIMEOUT)
  );
  
  try {
    await Promise.race([
      modelService.loadModel(modelId),
      timeoutPromise
    ]);
  } catch (error) {
    this.setModelStatus(`Timeout: ${error.message}`);
  }
}
```

#### 建议2: 性能优化
```javascript
// 使用 requestAnimationFrame 批量更新
scheduleUIUpdate() {
  if (this._uiUpdateScheduled) return;
  this._uiUpdateScheduled = true;
  
  requestAnimationFrame(() => {
    this._uiUpdateScheduled = false;
    this.updateMetricsDisplay();
  });
}
```

#### 建议3: 错误恢复机制
```javascript
handleCanvasError(error) {
  this.metrics.errorCount++;
  
  // 自动重连逻辑
  if (this.metrics.errorCount < this.config.maxConnectionAttempts) {
    setTimeout(() => this.forceReconnect(), this.config.reconnectDelay);
  } else {
    this.showError('Max errors reached. Please refresh.');
  }
}
```

#### 建议4: 可访问性改进
```javascript
// 为控制按钮添加 ARIA 属性
setupEnhancedControls() {
  const startBtn = this.container.querySelector('#start-enhanced-demo');
  startBtn.setAttribute('aria-label', 'Start pose detection');
  startBtn.setAttribute('aria-pressed', 'false');
  
  // 为状态指示添加 live region
  const statusBanner = this.container.querySelector('#demo-source-banner');
  statusBanner.setAttribute('role', 'status');
  statusBanner.setAttribute('aria-live', 'polite');
}
```

#### 建议5: 配置持久化
```javascript
// 保存用户偏好
saveUserPreferences() {
  const prefs = {
    debugMode: this.state.debugMode,
    currentZone: this.state.currentZone,
    renderMode: this.state.renderMode
  };
  localStorage.setItem('liveDemoPrefs', JSON.stringify(prefs));
}

// 恢复用户偏好
loadUserPreferences() {
  const prefs = JSON.parse(localStorage.getItem('liveDemoPrefs') || '{}');
  this.state = { ...this.state, ...prefs };
}
```

### 6.4 代码组织建议

当前文件接近 1900 行，建议拆分为：
```
LiveDemoTab/
├── index.js              - 主组件
├── ModelController.js    - 模型控制逻辑
├── TrainingController.js - 训练集成逻辑
├── UIUpdater.js          - UI 更新逻辑
└── constants.js          - 配置和常量
```

---

## 七、总结

LiveDemoTab 是 WiFi-DensePose 系统最复杂的 UI 组件，功能丰富但代码量较大。组件设计考虑了多种运行模式和用户场景，提供了完整的姿态检测演示体验。主要改进方向包括：代码拆分、错误处理增强、性能优化和可访问性改进。

### 关键指标
- **代码复杂度**: 高
- **外部依赖**: 7 个服务
- **功能完整性**: 高
- **维护风险**: 中 (代码量较大)
- **性能要求**: 高 (实时渲染)
