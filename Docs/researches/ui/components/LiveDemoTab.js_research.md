# LiveDemoTab.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`LiveDemoTab.js` 是 WiFi-DensePose UI 系统的**核心实时演示组件**，提供人体姿态检测的实时可视化界面。它是整个系统最重要的用户交互界面，集成了姿态检测、模型控制、训练管理和 A/B 对比等高级功能。

### 1.2 核心职责
- **实时姿态检测**: 通过 WebSocket 接收并可视化人体姿态数据
- **数据源管理**: 自动检测并切换 ESP32 硬件/模拟数据源
- **模型控制**: 加载/卸载训练好的姿态估计模型 (.rvf 格式)
- **LoRA 配置**: 管理模型的 LoRA (Low-Rank Adaptation) 微调配置
- **A/B 对比视图**: 并排对比信号派生和模型推理结果
- **训练管理**: 集成训练面板和快速录制功能
- **性能监控**: 实时显示 FPS、帧数、连接状态等指标

### 1.3 使用场景
| 场景 | 说明 |
|------|------|
| 实时演示 | 向客户展示系统姿态检测能力 |
| 模型评估 | 对比不同模型的检测效果 |
| 数据采集 | 快速录制训练数据 |
| 故障排查 | 通过调试面板诊断连接问题 |
| 算法调优 | A/B 对比优化检测算法 |

---

## 2. 功能点目的

### 2.1 自动启动机制
```javascript
// 检测数据源并自动启动
this._autoStartOnce = false;
const tryAutoStart = () => {
  if (this._autoStartOnce || this.state.isActive) return;
  const ds = sensingService.dataSource;
  if (ds === 'live' || ds === 'server-simulated') {
    this._autoStartOnce = true;
    this.startDemo();
  }
};
setTimeout(tryAutoStart, 2000);
```
- **目的**: 减少用户操作，系统就绪后自动开始检测
- **防护**: `_autoStartOnce` 防止重复启动

### 2.2 数据源状态机
```javascript
state: {
  connectionState: 'disconnected',  // disconnected | connecting | connected | error
  poseSource: 'unknown'             // unknown | signal_derived | model_inference
}
```
- **目的**: 清晰追踪连接和推理状态
- **价值**: 为用户提供准确的系统状态反馈

### 2.3 模型控制流程
```javascript
modelState: {
  models: [],              // 可用模型列表
  activeModelId: null,     // 当前激活模型
  activeModelInfo: null,   // 模型详细信息
  loraProfiles: [],        // LoRA 配置列表
  selectedLoraProfile: null,
  loading: false
}
```
- **目的**: 管理模型生命周期和配置
- **流程**: 获取列表 → 选择模型 → 加载 → 配置 LoRA → 推理

### 2.4 A/B 对比视图
```javascript
splitViewActive: false;  // 是否启用分屏对比

// 左侧: Signal-Derived (信号派生)
// 右侧: Model Inference (模型推理)
```
- **目的**: 直观对比两种检测方法的效果差异
- **价值**: 帮助评估模型改进效果

---

## 3. 具体技术实现

### 3.1 类结构与状态管理

```javascript
export class LiveDemoTab {
  constructor(containerElement) {
    this.container = containerElement;
    
    // 核心状态
    this.state = {
      isActive: false,           // 演示是否运行中
      connectionState: 'disconnected',
      currentZone: 'zone_1',
      debugMode: false,
      autoReconnect: true,
      renderMode: 'skeleton',
      poseSource: 'unknown'
    };
    
    // 组件引用
    this.components = {
      poseCanvas: null,          // PoseDetectionCanvas 实例
      settingsPanel: null
    };
    
    // 性能指标
    this.metrics = {
      startTime: null,
      frameCount: 0,
      errorCount: 0,
      lastUpdate: null,
      connectionAttempts: 0
    };
    
    // 模型状态
    this.modelState = { /* ... */ };
    
    // 训练状态
    this.trainingState = { /* ... */ };
  }
}
```

### 3.2 初始化流程

```
init()
├── 懒加载可选服务 (modelService, trainingService)
├── createEnhancedStructure()     // 创建增强版 DOM
├── initializePoseCanvas()        // 初始化姿态画布
├── setupEnhancedControls()       // 设置控制按钮
├── setupMonitoring()             // 设置监控定时器
├── fetchModels()                 // 获取可用模型
├── setupServiceListeners()       // 设置服务事件监听
└── 设置自动启动逻辑
```

### 3.3 PoseDetectionCanvas 集成

```javascript
initializePoseCanvas() {
  this.components.poseCanvas = new PoseDetectionCanvas('pose-detection-main', {
    width: 800,
    height: 600,
    autoResize: true,
    enableStats: true,
    enableControls: false,  // LiveDemoTab 自行处理控制
    zoneId: this.state.currentZone
  });

  // 设置画布回调
  this.components.poseCanvas.setCallback('onStateChange', (state) => {
    this.handleCanvasStateChange(state);
  });
  this.components.poseCanvas.setCallback('onPoseUpdate', (data) => {
    this.handlePoseUpdate(data);
  });
  // ... 更多回调
}
```

### 3.4 数据源横幅更新

```javascript
updateSourceBanner() {
  const banner = this.container.querySelector('#demo-source-banner');
  const ds = sensingService.dataSource;
  
  const config = {
    'live':             { text: 'LIVE — ESP32 Hardware Connected',       cls: 'demo-source-live' },
    'server-simulated': { text: 'SIMULATED DATA — No Hardware Detected', cls: 'demo-source-sim' },
    'reconnecting':     { text: 'RECONNECTING TO SERVER...',             cls: 'demo-source-reconnecting' },
    'simulated':        { text: 'OFFLINE — Server Unreachable, Local Sim', cls: 'demo-source-offline' }
  };
  
  const cfg = config[ds] || config['reconnecting'];
  banner.textContent = cfg.text;
  banner.className = 'demo-source-banner ' + cfg.cls;
}
```

### 3.5 模型加载流程

```javascript
async handleLoadModel() {
  const selector = this.container.querySelector('#model-selector');
  const modelId = selector?.value;
  if (!modelId) {
    this.setModelStatus('Select a model first');
    return;
  }
  
  try {
    this.modelState.loading = true;
    await modelService.loadModel(modelId);
    this.modelState.activeModelId = modelId;
    
    // 获取模型详情
    const info = await modelService.getModel(modelId);
    this.modelState.activeModelInfo = info;
    
    // 获取 LoRA 配置
    const profiles = await modelService.getLoraProfiles();
    this.modelState.loraProfiles = profiles || [];
    
    // 更新姿态源为模型推理
    this.setState({ poseSource: 'model_inference' });
    
  } catch (error) {
    this.setModelStatus(`Error: ${error.message}`);
  }
}
```

### 3.6 姿态源指示器

```javascript
updatePoseSourceIndicator() {
  const badge = this.container.querySelector('#pose-source-badge');
  const description = this.container.querySelector('#pose-source-description');

  if (source === 'model_inference') {
    badge.className = 'pose-source-badge pose-source-model';
    badge.textContent = 'Model Inference';
    description.textContent = 
      'Pose is estimated by a trained neural network ' +
      'loaded from an RVF container.';
  } else if (source === 'signal_derived') {
    badge.className = 'pose-source-badge pose-source-signal';
    badge.textContent = 'Signal-Derived';
    description.textContent = 
      'Keypoints are derived from live CSI signal features ' +
      '(motion power, breathing rate, variance).';
  }
}
```

### 3.7 A/B 分屏实现

```javascript
toggleSplitView() {
  if (!this.modelState.activeModelId) return;
  this.splitViewActive = !this.splitViewActive;
  this.updateSplitViewOverlay();
}

updateSplitViewOverlay() {
  const mainContainer = this.container.querySelector('.pose-detection-container');
  
  // 移除现有覆盖层
  mainContainer.querySelectorAll('.split-view-divider, .split-view-label').forEach(el => el.remove());
  
  if (this.splitViewActive) {
    // 添加分隔线
    const divider = document.createElement('div');
    divider.className = 'split-view-divider';
    mainContainer.appendChild(divider);
    
    // 添加标签
    const leftLabel = document.createElement('div');
    leftLabel.className = 'split-view-label left';
    leftLabel.textContent = 'Signal-Derived';
    mainContainer.appendChild(leftLabel);
    
    const rightLabel = document.createElement('div');
    rightLabel.className = 'split-view-label right';
    rightLabel.textContent = 'Model Inference';
    mainContainer.appendChild(rightLabel);
  }
}
```

### 3.8 健康检查机制

```javascript
async performHealthCheck() {
  // 检查姿态服务健康
  const poseHealth = await poseService.healthCheck();
  this.updateHealthDisplay('pose-service-health', poseHealth.healthy);
  
  // 检查 WebSocket 健康
  const wsStats = wsService.getAllConnectionStats();
  const wsHealthy = wsStats.connections.some(conn => conn.status === 'connected');
  this.updateHealthDisplay('websocket-health', wsHealthy);
  
  // 检查 API 健康
  this.updateHealthDisplay('api-health', poseHealth.apiHealthy);
}
```

### 3.9 性能指标更新

```javascript
updateMetricsDisplay() {
  const elements = {
    connectionStatus: this.container.querySelector('#connection-status'),
    frameCount: this.container.querySelector('#frame-count'),
    uptime: this.container.querySelector('#uptime'),
    errorCount: this.container.querySelector('#error-count'),
    lastUpdate: this.container.querySelector('#last-update')
  };

  // 连接状态标签映射
  const dsLabels = {
    'live':              'Connected — ESP32',
    'server-simulated':  'Connected — Simulated',
    'reconnecting':      'Reconnecting...',
    'simulated':         'Offline — Simulated'
  };
  
  // 计算运行时间
  const uptime = this.metrics.startTime ? 
    Math.round((Date.now() - this.metrics.startTime) / 1000) : 0;
  elements.uptime.textContent = `${uptime}s`;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖关系

```
LiveDemoTab.js
├── components/PoseDetectionCanvas.js    # 姿态检测画布
├── components/SettingsPanel.js          # 设置面板
├── services/pose.service.js             # 姿态服务
├── services/stream.service.js           # 流服务
├── services/websocket.service.js        # WebSocket 服务
├── services/sensing.service.js          # 感知服务
├── services/model.service.js (懒加载)   # 模型服务
└── services/training.service.js (懒加载) # 训练服务
```

### 4.2 关键方法调用链

| 功能 | 调用链 | 触发条件 |
|------|--------|----------|
| 启动检测 | startDemo → poseCanvas.start → poseService.startPoseStream | 用户点击 Start |
| 停止检测 | stopDemo → poseCanvas.stop → poseService.stopPoseStream | 用户点击 Stop |
| 模型加载 | handleLoadModel → modelService.loadModel → updateModelUI | 用户选择模型 |
| LoRA 切换 | handleLoraProfileChange → modelService.activateLoraProfile | 用户选择配置 |
| 分屏切换 | toggleSplitView → updateSplitViewOverlay | 用户点击切换 |
| 健康检查 | performHealthCheck → poseService.healthCheck | 定时器 10s |
| 指标更新 | updateMetricsDisplay → 计算各项指标 | 定时器 1s |

### 4.3 DOM 结构关键元素

```javascript
// 主容器
'.live-demo-enhanced'

// 数据源横幅
'#demo-source-banner'

// 控制按钮
'#start-enhanced-demo'
'#stop-enhanced-demo'
'#run-offline-demo'
'#toggle-debug'
'#zone-selector'

// 画布容器
'#pose-detection-main'

// 指标面板
'#connection-status'
'#frame-count'
'#uptime'
'#error-count'
'#last-update'

// 姿态源指示
'#pose-source-badge'
'#pose-source-description'

// 模型控制
'#model-selector'
'#model-active-info'
'#lora-profile-selector'
'#load-model-btn'
'#unload-model-btn'
'#split-view-toggle'

// 训练面板
'#training-status-badge'
'#open-training-panel-btn'
'#quick-record-btn'

// 调试面板
'#debug-panel'
'#debug-output'
'#force-reconnect'
'#clear-errors'
'#export-logs'
```

### 4.4 CSS 类名体系

| 类名前缀 | 用途 | 示例 |
|----------|------|------|
| `demo-*` | 演示相关 | `demo-header`, `demo-content` |
| `pose-source-*` | 姿态源状态 | `pose-source-model`, `pose-source-signal` |
| `btn-ld` | LiveDemo 按钮 | `btn-ld-accent`, `btn-ld-muted` |
| `setting-row-ld` | 设置行 | `setting-row-ld` |
| `ld-*` | LiveDemo 元素 | `ld-label`, `ld-select` |
| `split-view-*` | 分屏视图 | `split-view-divider`, `split-view-label` |
| `training-*` | 训练相关 | `training-status-badge`, `training-panel-overlay` |

---

## 5. 依赖与外部交互

### 5.1 服务依赖

| 服务 | 用途 | 关键方法 |
|------|------|----------|
| `poseService` | 姿态检测流 | `startPoseStream()`, `stopPoseStream()`, `healthCheck()` |
| `sensingService` | 数据源检测 | `dataSource`, `onStateChange()`, `onData()` |
| `modelService` | 模型管理 | `listModels()`, `loadModel()`, `unloadModel()`, `getLoraProfiles()` |
| `trainingService` | 训练控制 | `startRecording()`, `startTraining()` |
| `wsService` | WebSocket 管理 | `getAllConnectionStats()` |
| `streamService` | 流控制 | (预留) |

### 5.2 API 端点

```javascript
// model.service.js
GET    /api/v1/models              // 列出模型
POST   /api/v1/models/load         // 加载模型
POST   /api/v1/models/unload       // 卸载模型
GET    /api/v1/models/active       // 获取激活模型
POST   /api/v1/models/lora/activate // 激活 LoRA
GET    /api/v1/models/lora/profiles // 获取 LoRA 配置

// training.service.js
POST   /api/v1/train/start         // 开始训练
POST   /api/v1/train/stop          // 停止训练
GET    /api/v1/train/status        // 训练状态
POST   /api/v1/recording/start     // 开始录制
POST   /api/v1/recording/stop      // 停止录制

// pose.service.js (WebSocket)
WS     /api/v1/stream/pose         // 姿态数据流
```

### 5.3 事件订阅管理

```javascript
setupServiceListeners() {
  if (modelService) {
    const unsub1 = modelService.on('model-loaded', (data) => {
      this.logger.info('Model loaded event', data);
    });
    const unsub2 = modelService.on('model-unloaded', () => {
      this.modelState.activeModelId = null;
      this.updateModelUI();
    });
    this.subscriptions.push(unsub1, unsub2);
  }

  if (trainingService) {
    const unsub3 = trainingService.on('progress', (data) => {
      this.trainingState.epoch = data.epoch;
      this.updateTrainingStatus();
    });
    this.subscriptions.push(unsub3);
  }
}
```

### 5.4 定时器管理

```javascript
// 健康检查定时器
this.healthCheckInterval = setInterval(() => {
  this.performHealthCheck();
}, this.config.healthCheckInterval);  // 10s

// UI 更新定时器
this.uiUpdateInterval = setInterval(() => {
  this.updateMetricsDisplay();
}, 1000);

// 数据源横幅节流更新
let lastBannerUpdate = 0;
this._sensingDataUnsub = sensingService.onData(() => {
  const now = Date.now();
  if (now - lastBannerUpdate > 2000) {  // 2s 节流
    lastBannerUpdate = now;
    this.updateSourceBanner();
  }
});
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 影响 | 当前处理 |
|--------|------|----------|
| 服务懒加载失败 | 功能不可用 | try-catch 静默处理 |
| WebSocket 断开 | 检测中断 | 自动重连机制 |
| 模型加载失败 | 推理失败 | 错误状态显示 |
| 内存泄漏 | 性能下降 | dispose() 清理所有资源 |
| XSS 攻击 | 安全漏洞 | textContent 替代 innerHTML |

### 6.2 边界情况

```javascript
// 1. 演示已运行时再次启动
async startDemo() {
  if (this.state.isActive) {
    this.logger.warn('Demo already active');
    return;
  }
  // ...
}

// 2. 无模型时禁用分屏
toggleSplitView() {
  if (!this.modelState.activeModelId) return;
  // ...
}

// 3. 服务不可用时的降级
async init() {
  try {
    const mod = await import('../services/model.service.js');
    modelService = mod.modelService;
  } catch (e) { /* model features disabled */ }
  // ...
}

// 4. 日志导出时的数据完整性
exportLogs() {
  const logs = {
    timestamp: new Date().toISOString(),
    state: this.state,
    metrics: this.metrics,
    poseServiceMetrics: poseService.getPerformanceMetrics(),
    wsServiceStats: wsService.getAllConnectionStats(),
    canvasStats: this.components.poseCanvas?.getPerformanceMetrics()
  };
  // ...
}
```

### 6.3 改进建议

#### 6.3.1 性能优化
```javascript
// 建议: 使用 requestAnimationFrame 优化渲染
updateMetricsDisplay() {
  if (this._metricsRaf) cancelAnimationFrame(this._metricsRaf);
  this._metricsRaf = requestAnimationFrame(() => {
    // 执行 DOM 更新
  });
}

// 建议: 虚拟滚动处理大量帧数据
import { VirtualScroller } from '../utils/virtual-scroll.js';
```

#### 6.3.2 错误恢复增强
```javascript
// 建议: 指数退避重连
async reconnectWithBackoff() {
  const maxRetries = 5;
  for (let i = 0; i < maxRetries; i++) {
    try {
      await this.forceReconnect();
      break;
    } catch (error) {
      const delay = Math.min(1000 * Math.pow(2, i), 30000);
      await sleep(delay);
    }
  }
}
```

#### 6.3.3 可访问性改进
```javascript
// 建议: 添加键盘快捷键
setupKeyboardShortcuts() {
  document.addEventListener('keydown', (e) => {
    if (e.key === ' ' && e.target === document.body) {
      e.preventDefault();
      this.state.isActive ? this.stopDemo() : this.startDemo();
    }
    if (e.key === 'd' && e.ctrlKey) {
      this.toggleDebugMode();
    }
  });
}
```

#### 6.3.4 数据持久化
```javascript
// 建议: 保存用户偏好
savePreferences() {
  const prefs = {
    currentZone: this.state.currentZone,
    debugMode: this.state.debugMode,
    renderMode: this.state.renderMode
  };
  localStorage.setItem('liveDemoPrefs', JSON.stringify(prefs));
}

// 建议: 恢复上次会话
restoreSession() {
  const saved = localStorage.getItem('liveDemoSession');
  if (saved) {
    const session = JSON.parse(saved);
    this.metrics = { ...this.metrics, ...session.metrics };
  }
}
```

#### 6.3.5 高级可视化
```javascript
// 建议: 添加性能图表
import { Chart } from 'chart.js';

renderPerformanceChart() {
  const ctx = this.container.querySelector('#performance-chart');
  new Chart(ctx, {
    type: 'line',
    data: {
      labels: this.metrics.history.map(m => m.timestamp),
      datasets: [{
        label: 'FPS',
        data: this.metrics.history.map(m => m.fps)
      }]
    }
  });
}
```

### 6.4 测试建议

```javascript
describe('LiveDemoTab', () => {
  it('should auto-start when data source is live', async () => {});
  it('should update source banner on data source change', () => {});
  it('should handle model load/unload correctly', () => {});
  it('should toggle split view only when model is active', () => {});
  it('should export logs with all required fields', () => {});
  it('should clean up all resources on dispose', () => {});
  it('should handle service initialization failures gracefully', () => {});
});
```

---

## 7. 总结

`LiveDemoTab.js` 是 WiFi-DensePose 系统的核心组件，具有以下特点：

1. **功能丰富**: 集成姿态检测、模型控制、训练管理、A/B 对比等多种功能
2. **架构清晰**: 状态管理、服务依赖、UI 更新分层明确
3. **用户体验**: 自动启动、实时反馈、清晰的视觉指示
4. **健壮性**: 完善的错误处理、资源清理、降级策略

主要改进方向：
- 性能优化（节流、虚拟滚动）
- 可访问性增强（键盘导航、ARIA 属性）
- 数据持久化（用户偏好、会话恢复）
- 高级可视化（性能图表、历史趋势）
