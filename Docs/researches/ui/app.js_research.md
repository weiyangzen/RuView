# WiFi DensePose UI - app.js 研究文档

## 场景与职责

`app.js` 是 WiFi DensePose 前端应用的**主入口文件**，负责整个单页应用（SPA）的生命周期管理。该应用是一个基于 WiFi 信号的人体姿态检测系统的 Web 可视化界面，允许用户通过浏览器监控硬件状态、查看实时演示、管理训练任务等。

### 核心职责
1. **应用初始化**：协调所有服务和组件的启动顺序
2. **服务管理**：初始化 API 服务、WebSocket 服务、健康检查服务和感知服务
3. **组件生命周期**：管理标签页组件的创建、销毁和状态切换
4. **全局事件处理**：处理窗口大小变化、页面可见性变化、全局错误等
5. **后端检测与降级**：自动检测后端可用性，在不可用时切换到 Mock 服务器模式

---

## 功能点目的

### 1. 应用初始化流程

```
init() → setupErrorHandling() → initializeServices() → initializeComponents() → setupEventListeners()
```

| 阶段 | 目的 |
|------|------|
| 错误处理设置 | 捕获未处理的错误和 Promise 拒绝，防止应用崩溃 |
| 服务初始化 | 建立与后端的通信通道，检测后端可用性 |
| 组件初始化 | 创建 UI 组件实例并挂载到 DOM |
| 事件监听 | 设置全局事件处理器（resize、visibilitychange、beforeunload）|

### 2. 后端检测与自适应模式

应用支持两种运行模式：
- **真实后端模式**：连接到运行在 `:8000` 端口的 FastAPI 后端
- **Mock 服务器模式**：当后端不可用时，使用客户端 Mock 服务器提供模拟数据

**检测逻辑**（`backendDetector.shouldUseMockServer()`）：
1. 检查 `API_CONFIG.MOCK_SERVER.ENABLED` 是否显式启用
2. 检查 `API_CONFIG.MOCK_SERVER.AUTO_DETECT` 是否启用自动检测
3. 尝试连接 `/health/live` 端点（3秒超时）
4. 根据检测结果决定使用真实后端或 Mock 服务器

### 3. 标签页管理

应用包含 8 个主要标签页：

| 标签页 | 组件 | 初始化方式 | 特殊处理 |
|--------|------|-----------|----------|
| Dashboard | `DashboardTab` | 立即初始化 | 自动更新健康状态 |
| Hardware | `HardwareTab` | 立即初始化 | 可视化始终激活 |
| Live Demo | `LiveDemoTab` | 立即初始化 | 离开标签页时停止演示 |
| Architecture | - | 静态内容 | 无需组件 |
| Performance | - | 静态内容 | 无需组件 |
| Applications | - | 静态内容 | 无需组件 |
| Sensing | `SensingTab` | 延迟初始化 | 首次访问时初始化 |
| Training | `TrainingPanel` + `ModelPanel` | 动态导入 | 失败不影响其他标签页 |

### 4. 全局状态管理

- **页面可见性优化**：当页面隐藏时暂停健康监控，可见时恢复
- **资源清理**：页面卸载前清理 WebSocket 连接和组件资源
- **Canvas 自适应**：窗口大小变化时自动调整 Canvas 尺寸

---

## 具体技术实现

### 关键数据结构

```javascript
// 应用实例状态
class WiFiDensePoseApp {
  components = {}        // 组件实例映射 {dashboard, hardware, demo, sensing, trainingPanel, modelPanel}
  isInitialized = false  // 初始化完成标志
}

// 组件配置映射（隐式）
const TAB_COMPONENTS = {
  dashboard: { class: DashboardTab, containerId: 'dashboard', immediate: true },
  hardware: { class: HardwareTab, containerId: 'hardware', immediate: true },
  demo: { class: LiveDemoTab, containerId: 'demo', immediate: true },
  sensing: { class: SensingTab, containerId: 'sensing', lazy: true },
  training: { classes: [TrainingPanel, ModelPanel], lazy: true, dynamicImport: true }
}
```

### 关键流程

#### 1. 服务初始化流程

```javascript
async initializeServices() {
  // 1. 添加响应拦截器（处理 401 认证错误）
  apiService.addResponseInterceptor(...)
  
  // 2. 检测后端可用性
  const useMock = await backendDetector.shouldUseMockServer()
  
  if (useMock) {
    // 3a. 启动 Mock 服务器
    const { mockServer } = await import('./utils/mock-server.js')
    mockServer.start()
  } else {
    // 3b. 检查后端健康状态
    const health = await healthService.checkLiveness()
    // 4. 启动感知 WebSocket 服务
    sensingService.start()
  }
}
```

#### 2. 标签页切换处理

```javascript
handleTabChange(newTab, oldTab) {
  // 离开 Live Demo 标签页时停止演示
  if (oldTab === 'demo' && this.components.demo) {
    this.components.demo.stopDemo()
  }
  
  switch (newTab) {
    case 'sensing':
      // 延迟初始化感知标签页
      if (!this.components.sensing.splatRenderer) {
        this.components.sensing.init()
      }
      break
    case 'training':
      // 刷新训练面板
      this.components.trainingPanel?.refresh()
      break
  }
}
```

#### 3. 延迟加载实现

```javascript
async initTrainingTab() {
  // 使用 Promise.all 并行加载两个面板组件
  const [{ default: TrainingPanel }, { default: ModelPanel }] = await Promise.all([
    import('./components/TrainingPanel.js'),
    import('./components/ModelPanel.js')
  ])
  
  // 创建组件实例
  this.components.trainingPanel = new TrainingPanel(trainingContainer)
  this.components.modelPanel = new ModelPanel(modelContainer)
}
```

### 关键配置参数

| 参数 | 值 | 说明 |
|------|-----|------|
| Mock 服务器显式开关 | `API_CONFIG.MOCK_SERVER.ENABLED` | 默认 `false` |
| 自动检测开关 | `API_CONFIG.MOCK_SERVER.AUTO_DETECT` | 默认 `false` |
| 后端检测超时 | 3000ms | `backendDetector.checkBackendAvailability()` |
| 健康监控间隔 | 30000ms | `healthService.startHealthMonitoring()` |
| Toast 显示时间 | 3000ms (success) / 8000ms (warning/error) | `showBackendStatus()` |

---

## 关键代码路径与文件引用

### 导入依赖图

```
app.js
├── components/
│   ├── TabManager.js       # 标签页管理器
│   ├── DashboardTab.js     # 仪表板标签页
│   ├── HardwareTab.js      # 硬件配置标签页
│   ├── LiveDemoTab.js      # 实时演示标签页
│   ├── SensingTab.js       # 感知标签页（延迟加载）
│   ├── TrainingPanel.js    # 训练面板（动态导入）
│   └── ModelPanel.js       # 模型面板（动态导入）
├── services/
│   ├── api.service.js      # HTTP API 服务
│   ├── websocket.service.js # WebSocket 连接管理
│   ├── health.service.js   # 健康检查服务
│   └── sensing.service.js  # 感知数据服务
├── utils/
│   ├── backend-detector.js # 后端可用性检测
│   └── mock-server.js      # Mock 服务器（动态导入）
└── config/
    └── api.config.js       # API 配置
```

### 关键代码位置

| 功能 | 行号 | 代码 |
|------|------|------|
| 应用类定义 | 14-342 | `class WiFiDensePoseApp` |
| 初始化入口 | 21-44 | `async init()` |
| 服务初始化 | 47-84 | `async initializeServices()` |
| 组件初始化 | 87-105 | `initializeComponents()` |
| 标签页组件初始化 | 108-146 | `initializeTabComponents()` |
| 训练标签页延迟加载 | 149-168 | `async initTrainingTab()` |
| 标签页切换处理 | 171-211 | `handleTabChange(newTab, oldTab)` |
| 全局错误处理 | 259-273 | `setupErrorHandling()` |
| 后端状态提示 | 276-295 | `showBackendStatus(message, type)` |
| 资源清理 | 317-332 | `cleanup()` |
| DOM 就绪初始化 | 345-348 | `document.addEventListener('DOMContentLoaded', ...)` |

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| `window.fetch` | Browser API | HTTP 请求（被 Mock 服务器拦截） |
| `window.WebSocket` | Browser API | WebSocket 连接（被 Mock 服务器拦截） |
| `document` / `window` | Browser API | DOM 操作和全局事件 |
| ES6 Modules | JS 特性 | 代码组织和动态导入 |

### 与后端服务的交互

| 服务 | 协议 | 端点 | 用途 |
|------|------|------|------|
| FastAPI Backend | HTTP | `:8000/health/live` | 健康检查 |
| FastAPI Backend | HTTP | `:8000/api/v1/info` | API 信息 |
| Sensing Server | WebSocket | `:8765/ws/sensing` | 实时感知数据 |

### 与 UI 组件的交互

```javascript
// 通过 TabManager 管理标签页状态
this.components.tabManager.onTabChange((newTab, oldTab) => {
  this.handleTabChange(newTab, oldTab)
})

// 各标签页组件通过以下方式与 app.js 交互：
// - 构造函数接收 containerElement
// - init() 方法用于初始化
// - dispose() 方法用于资源清理
// - refresh() 方法用于刷新数据（TrainingTab）
// - stopDemo() 方法用于停止演示（LiveDemoTab）
```

---

## 风险、边界与改进建议

### 已知风险

1. **Mock 服务器残留状态**
   - 风险：Mock 服务器启动后会修改全局 `window.fetch` 和 `window.WebSocket`
   - 影响：如果应用切换到真实后端，需要刷新页面才能恢复原始 API
   - 位置：`mock-server.js` 第 235-276 行

2. **训练标签页加载失败静默处理**
   - 风险：`initTrainingTab()` 使用 try-catch 静默捕获所有错误
   - 影响：用户无法感知训练功能是否可用
   - 位置：第 165-167 行

3. **感知标签页延迟初始化竞态条件**
   - 风险：如果用户快速切换标签页，`sensing.init()` 可能被多次调用
   - 影响：`splatRenderer` 可能被重复初始化
   - 位置：第 195-199 行

4. **全局错误提示过于笼统**
   - 风险：`showGlobalError()` 只显示 "An unexpected error occurred"
   - 影响：不利于调试和用户问题定位
   - 位置：第 298-314 行

### 边界条件

| 场景 | 行为 |
|------|------|
| 后端完全不可用 | 自动切换到 Mock 服务器模式，显示警告 Toast |
| 后端在运行中崩溃 | 依赖各服务的重连机制，Dashboard 会显示降级状态 |
| 用户快速切换标签页 | `handleTabChange` 会正确停止/启动相应功能 |
| 页面隐藏/可见 | 自动暂停/恢复健康监控，节省资源 |
| 浏览器刷新 | 重新执行完整初始化流程 |
| 训练组件加载失败 | 其他标签页不受影响，训练标签页为空 |

### 改进建议

1. **添加 Mock 服务器状态管理**
   ```javascript
   // 建议：添加显式的 Mock 服务器停止和清理方法
   async switchToRealBackend() {
     mockServer.stop()
     this.forceBackendRecheck()
     window.location.reload() // 或实现热切换
   }
   ```

2. **训练标签页加载失败提示**
   ```javascript
   // 建议：添加用户可见的错误提示
   catch (error) {
     console.error('Failed to load Training tab components:', error)
     this.showTrainingLoadError(error.message)
   }
   ```

3. **感知标签页初始化状态锁**
   ```javascript
   // 建议：添加初始化状态锁防止竞态
   if (this.components.sensing && !this.components.sensing._initializing) {
     this.components.sensing._initializing = true
     await this.components.sensing.init()
   }
   ```

4. **更详细的错误信息展示**
   ```javascript
   // 建议：在开发环境显示详细错误
   showGlobalError(message, details = null) {
     if (process.env.NODE_ENV === 'development' && details) {
       message += ` (${details})`
     }
     // ...
   }
   ```

5. **添加应用状态持久化**
   ```javascript
   // 建议：保存/恢复用户当前标签页
   saveState() {
     localStorage.setItem('wifiDensePoseState', JSON.stringify({
       activeTab: this.components.tabManager.getActiveTab()
     }))
   }
   ```

6. **性能优化：组件懒加载**
   ```javascript
   // 建议：除 Dashboard 外，其他标签页都使用动态导入
   async initHardwareTab() {
     const { default: HardwareTab } = await import('./components/HardwareTab.js')
     // ...
   }
   ```
