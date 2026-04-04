# dashboard-hud.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
DashboardHUD 是 WiFi-DensePose 3D 可视化系统的**平视显示器 (Head-Up Display)** 组件，提供实时的系统状态、性能指标和检测信息的可视化展示。它以叠加层形式呈现在 3D 场景之上，采用科技感暗色主题设计。

### 1.2 核心职责
- **连接状态显示**: WebSocket 连接状态（已连接/断开/连接中/错误）
- **性能监控**: FPS 计数器、帧时间、延迟测量
- **检测统计**: 检测到的人数、平均置信度
- **数据源标识**: 区分实时数据与模拟数据
- **感知模式**: 显示当前感知模式（CSI/RSSI/Mock）
- **系统运行时间**: 显示连接持续时长

### 1.3 在系统架构中的位置
```
┌─────────────────────────────────────────────────────────────┐
│                WiFi DensePose 3D Visualization              │
├─────────────────────────────────────────────────────────────┤
│  viz.html                                                   │
│       └── #viz-container (主容器)                           │
│               ├── Scene (3D 场景层)                         │
│               │       ├── Environment                       │
│               │       ├── BodyModelManager                  │
│               │       └── SignalVisualization               │
│               │                                             │
│               └── DashboardHUD (HUD 覆盖层)                 │
│                       (pointer-events: none)                │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 调用方
- **viz.html**: 主可视化页面，创建 HUD 实例并传入容器
- **mainUpdate()**: 每帧调用 `tickFPS()` 和 `updateState()`

---

## 2. 功能点目的

### 2.1 UI 布局区域
| 区域 | 位置 | 显示内容 |
|------|------|----------|
| 数据源横幅 | 顶部中央 | MOCK DATA / REAL DATA - LIVE STREAM |
| 连接信息 | 左上 | 状态点、连接状态、延迟、消息数、运行时间 |
| 性能指标 | 右上 | FPS 计数器、帧时间 |
| 检测信息 | 左下 | 人数、置信度条 |
| 感知模式 | 右下 | CSI/RSSI/Mock 模式徽章 |
| 控制提示 | 底部中央 | 鼠标操作提示 |
| 角落装饰 | 四角 | 科技感边框线条 |

### 2.2 状态指示器
| 状态 | 视觉表现 | 含义 |
|------|----------|------|
| connected | 绿色圆点 + 发光 | WebSocket 已连接 |
| disconnected | 灰色圆点 | WebSocket 未连接 |
| connecting | 黄色闪烁圆点 | 正在建立连接 |
| error | 红色发光圆点 | 连接错误 |

### 2.3 FPS 颜色编码
| 范围 | 颜色 | 含义 |
|------|------|------|
| ≥ 50 FPS | 绿色 (#00ff88) | 流畅 |
| 25-49 FPS | 黄色 (#ffaa00) | 可接受 |
| < 25 FPS | 红色 (#ff4444) | 卡顿 |

### 2.4 数据源横幅
| 类型 | 样式 | 用途 |
|------|------|------|
| Mock | 橙色渐变 + 静态 | 本地模拟数据 |
| Real | 绿色渐变 + 脉冲动画 | 真实 CSI 数据 |

---

## 3. 具体技术实现

### 3.1 类结构
```javascript
export class DashboardHUD {
  constructor(container)     // 初始化，构建 DOM，缓存元素引用
  _build()                   // 创建 HUD HTML 结构和样式
  
  updateState(newState)      // 更新状态并重新渲染
  tickFPS()                  // 每帧调用，计算并更新 FPS
  _render()                  // 根据 state 更新 DOM
  
  dispose()                  // 清理 DOM 和事件监听
}
```

### 3.2 状态管理
```javascript
this.state = {
  connectionStatus: 'disconnected',  // connected/disconnected/connecting/error
  isRealData: false,                 // 是否真实数据
  fps: 0,                            // 当前 FPS
  confidence: 0,                     // 平均置信度 [0,1]
  personCount: 0,                    // 检测到的人数
  sensingMode: 'Mock',               // CSI/RSSI/Mock
  latency: 0,                        // 延迟（毫秒）
  messageCount: 0,                   // 接收消息数
  uptime: 0                          // 运行时间（秒）
};

// FPS 计算内部状态
this._fpsFrames = [];       // 最近 1 秒的帧时间戳数组
this._lastFpsUpdate = 0;    // 上次 FPS 更新时间
```

### 3.3 关键算法

#### 3.3.1 FPS 计算
```javascript
tickFPS() {
  const now = performance.now();
  this._fpsFrames.push(now);
  
  // 清理超过 1 秒的帧记录
  while (this._fpsFrames.length > 0 && this._fpsFrames[0] < now - 1000) {
    this._fpsFrames.shift();
  }
  
  // 限制更新频率（最多 4 次/秒）
  if (now - this._lastFpsUpdate > 250) {
    this.state.fps = this._fpsFrames.length;
    
    // 计算平均帧时间
    const frameTime = this._fpsFrames.length > 1
      ? (now - this._fpsFrames[0]) / (this._fpsFrames.length - 1)
      : 0;
    
    this._lastFpsUpdate = now;
    
    // 更新 DOM
    this._els.fps.textContent = `${this.state.fps} FPS`;
    this._els.fps.className = 'hud-fps ' + (
      this.state.fps >= 50 ? 'high' : 
      this.state.fps >= 25 ? 'mid' : 'low'
    );
    this._els.frameTime.textContent = `${frameTime.toFixed(1)} ms`;
  }
}
```

#### 3.3.2 运行时间格式化
```javascript
// 输入: uptime (秒)
// 输出: 格式化字符串
const uptimeSec = Math.floor(state.uptime);

if (uptimeSec < 60) {
  return `${uptimeSec}s`;           // 例如: "45s"
} else if (uptimeSec < 3600) {
  const m = Math.floor(uptimeSec / 60);
  const s = uptimeSec % 60;
  return `${m}m ${s}s`;             // 例如: "5m 30s"
} else {
  const h = Math.floor(uptimeSec / 3600);
  const m = Math.floor((uptimeSec % 3600) / 60);
  return `${h}h ${m}m`;             // 例如: "2h 15m"
}
```

#### 3.3.3 置信度条颜色映射
```javascript
// 颜色温度：红色(低) -> 黄色(中) -> 绿色(高)
const confHue = state.confidence * 120;  // 0=红色, 60=黄色, 120=绿色
this._els.confidenceFill.style.background = `hsl(${confHue}, 100%, 45%)`;
```

### 3.4 DOM 结构
```html
<div id="viz-hud">
  <!-- 数据源横幅 -->
  <div class="hud-banner mock" id="hud-banner">MOCK DATA</div>
  
  <!-- 角落装饰 -->
  <div class="hud-corner tl"></div>
  <div class="hud-corner tr"></div>
  <div class="hud-corner bl"></div>
  <div class="hud-corner br"></div>
  
  <!-- 左上：连接信息 -->
  <div class="hud-top-left">
    <div class="hud-row">
      <span class="hud-status-dot disconnected" id="hud-status-dot"></span>
      <span class="hud-value" id="hud-conn-status">Disconnected</span>
    </div>
    <div class="hud-row">
      <span class="hud-label">Latency</span>
      <span class="hud-value" id="hud-latency">-- ms</span>
    </div>
    <!-- ... -->
  </div>
  
  <!-- 右上：FPS -->
  <div class="hud-top-right">
    <div class="hud-fps high" id="hud-fps">-- FPS</div>
    <!-- ... -->
  </div>
  
  <!-- 左下：检测信息 -->
  <div class="hud-bottom-left">
    <div class="hud-row">
      <span class="hud-label">Persons</span>
      <span class="hud-person-count hud-value" id="hud-person-count">0</span>
    </div>
    <!-- ... -->
  </div>
  
  <!-- 右下：感知模式 -->
  <div class="hud-bottom-right">
    <div class="hud-mode-badge mock" id="hud-mode-badge">MOCK</div>
    <!-- ... -->
  </div>
  
  <!-- 控制提示 -->
  <div class="hud-controls-hint">
    Drag to orbit | Scroll to zoom | Right-click to pan
  </div>
</div>
```

### 3.5 样式系统

#### 3.5.1 CSS 变量策略
组件使用内联 `<style>` 标签注入所有样式，采用：
- **绝对定位**: 所有区域使用 `position: absolute` 布局
- **pointer-events: none**: 允许点击穿透到 3D 场景
- **CSS 动画**: `@keyframes pulse-green` 实现脉冲效果
- **HSL 颜色**: 动态计算置信度条颜色

#### 3.5.2 关键样式类
```css
/* 状态点 */
.hud-status-dot.connected {
  background: #00ff66;
  box-shadow: 0 0 6px #00ff66;
}
.hud-status-dot.connecting {
  background: #ffaa00;
  animation: blink 1s infinite;
}

/* 数据源横幅 */
.hud-banner.mock {
  background: linear-gradient(90deg, rgba(180,100,0,0.85)..., ...);
  border-bottom: 2px solid #ff8800;
}
.hud-banner.real {
  background: linear-gradient(90deg, rgba(0,120,60,0.85)..., ...);
  animation: pulse-green 2s ease-in-out infinite;
}

/* 模式徽章 */
.hud-mode-badge.csi { background: rgba(0, 100, 200, 0.7); border-color: #0088ff; }
.hud-mode-badge.rssi { background: rgba(100, 0, 200, 0.7); border-color: #8800ff; }
.hud-mode-badge.mock { background: rgba(120, 80, 0, 0.7); border-color: #ff8800; }
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图
```
dashboard-hud.js
└── viz.html (调用方)
    ├── WebSocketClient (websocket-client.js)
    ├── BodyModelManager (body-model.js)
    └── DataProcessor (data-processor.js)
```

### 4.2 关键代码位置

| 功能 | 行号 | 代码片段 |
|------|------|----------|
| 构造函数 | 5-27 | `constructor(container)` |
| DOM 构建 | 29-331 | `_build()` |
| 状态更新 | 334-337 | `updateState(newState)` |
| FPS 计算 | 340-364 | `tickFPS()` |
| 渲染逻辑 | 366-422 | `_render()` |
| 元素缓存 | 317-330 | `this._els = {...}` |
| 清理 | 424-428 | `dispose()` |

### 4.3 调用链
```
viz.html
    │
    ├── import { DashboardHUD } from './components/dashboard-hud.js'
    │
    └── init()
            │
            ├── state.hud = new DashboardHUD(container)
            │
            └── mainUpdate(delta, elapsed)
                    │
                    ├── state.hud.tickFPS()
                    │
                    └── state.hud.updateState({
                            connectionStatus: state.wsClient.state,
                            isRealData: state.wsClient.isRealData && !state.isDemoMode,
                            latency: wsMetrics.latency,
                            messageCount: wsMetrics.messageCount,
                            uptime: wsMetrics.uptime,
                            personCount: state.bodyModelManager.getActiveCount(),
                            confidence: state.bodyModelManager.getAverageConfidence(),
                            sensingMode: state.isDemoMode ? 'Mock' : 'CSI'
                        })
```

### 4.4 数据映射

| State 字段 | 数据来源 | 说明 |
|------------|----------|------|
| connectionStatus | `wsClient.state` | WebSocket 连接状态 |
| isRealData | `wsClient.isRealData` | 是否真实数据（非模拟） |
| latency | `wsClient.getMetrics().latency` | 网络延迟 |
| messageCount | `wsClient.getMetrics().messageCount` | 接收消息总数 |
| uptime | `wsClient.getMetrics().uptime` | 连接持续时间 |
| personCount | `bodyModelManager.getActiveCount()` | 活跃人体模型数 |
| confidence | `bodyModelManager.getAverageConfidence()` | 平均检测置信度 |
| sensingMode | 派生 | 根据 isDemoMode 决定 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 用途 |
|------|------|------|
| DOM API | 浏览器原生 | 创建元素、操作样式 |
| performance.now() | 浏览器原生 | 高精度时间戳用于 FPS 计算 |
| ResizeObserver | 浏览器原生 | 监听容器尺寸变化（父组件使用） |

### 5.2 输入数据格式
```javascript
// updateState 接受的 state 对象
{
  connectionStatus: 'connected' | 'disconnected' | 'connecting' | 'error',
  isRealData: boolean,
  fps: number,
  confidence: number,      // 0.0 - 1.0
  personCount: number,
  sensingMode: 'CSI' | 'RSSI' | 'Mock',
  latency: number,         // 毫秒
  messageCount: number,
  uptime: number           // 秒
}
```

### 5.3 数据流
```
┌─────────────────────────────────────────────────────────────┐
│                    Data Sources                             │
│  ┌────────────────┐  ┌────────────────┐                     │
│  │ WebSocketClient │  │ BodyModelManager│                    │
│  │                │  │                │                     │
│  │ - state        │  │ - models       │                     │
│  │ - isRealData   │  │ - getActiveCount()                 │
│  │ - getMetrics() │  │ - getAverageConfidence()           │
│  └───────┬────────┘  └───────┬────────┘                     │
└──────────┼──────────────────┼───────────────────────────────┘
           │                  │
           ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│                    mainUpdate()                             │
│              (viz.html, 每帧调用)                           │
│                                                             │
│  hud.tickFPS();                                             │
│  hud.updateState({...});                                    │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                   DashboardHUD                              │
│              (dashboard-hud.js)                             │
│                                                             │
│  _render() ──► DOM 更新                                     │
│    ├── 更新横幅 (mock/real)                                 │
│    ├── 更新状态点 (connected/disconnected/...)             │
│    ├── 更新 FPS 显示                                        │
│    ├── 更新人数和置信度                                     │
│    └── 更新模式徽章                                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能问题
```javascript
// 当前：_render() 每次调用都更新多个 DOM 元素
// 风险：高频更新（60fps）可能导致布局抖动

// 建议：使用 requestAnimationFrame 批量更新
// 或使用虚拟 DOM 差异比较
```

#### 6.1.2 内存泄漏
```javascript
// dispose() 只移除 DOM 元素
// 但 FPS 计算中的数组可能未清理

// 建议：
dispose() {
  this._fpsFrames = [];  // 清空帧历史
  // ... 现有清理逻辑
}
```

#### 6.1.3 时区问题
```javascript
// uptime 基于 Date.now() 计算
// 如果系统时间被调整，uptime 会异常

// 建议：使用 performance.now() 或 monotonic clock
```

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| FPS 计算开始时 | 显示 "-- FPS" | 正常 |
| 置信度 > 1 或 < 0 | HSL 计算异常 | 颜色显示错误 |
| 长时间运行 (>24h) | 显示 "24h+" | 可能溢出 |
| 容器尺寸为 0 | 布局异常 | 文字重叠 |
| 快速状态切换 | DOM 频繁更新 | 性能下降 |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **历史图表**: 添加 FPS 和延迟的历史趋势图
   ```javascript
   // 使用 Canvas 绘制迷你图表
   this._drawMiniChart(canvas, historyData);
   ```

2. **告警系统**: 低 FPS 或高延迟时视觉告警
   ```javascript
   if (fps < 20 || latency > 500) {
     this._showAlert('Performance degraded');
   }
   ```

3. **可配置布局**: 允许用户自定义显示哪些指标
   ```javascript
   // 配置对象
   this.config = {
     showFPS: true,
     showLatency: true,
     showPersonCount: true,
     // ...
   };
   ```

4. **键盘快捷键显示**: 扩展控制提示，显示快捷键
   ```javascript
   // "R: Reset Camera | D: Toggle Demo | C: Reconnect"
   ```

#### 6.3.2 性能优化
1. **节流更新**: 限制 _render 调用频率
   ```javascript
   _renderThrottled = throttle(this._render.bind(this), 100); // 最多 10fps
   ```

2. **CSS 变量**: 使用 CSS 自定义属性减少 JS 样式操作
   ```css
   :root {
     --hud-fps-color: #00ff88;
     --hud-confidence: 0.75;
   }
   ```

3. **Web Workers**: FPS 计算移至 Worker 线程
   ```javascript
   // fps-worker.js
   self.onmessage = (e) => {
     const fps = calculateFPS(e.data.timestamps);
     self.postMessage({ fps });
   };
   ```

#### 6.3.3 代码质量
1. **TypeScript 迁移**
   ```typescript
   type ConnectionStatus = 'connected' | 'disconnected' | 'connecting' | 'error';
   type SensingMode = 'CSI' | 'RSSI' | 'Mock';
   
   interface HUDState {
     connectionStatus: ConnectionStatus;
     sensingMode: SensingMode;
     // ...
   }
   ```

2. **单元测试**
   ```javascript
   test('FPS calculation with 60 frames in 1 second', () => {
     // 模拟 60 帧，间隔 16.67ms
     // 期望 FPS = 60
   });
   ```

3. **主题系统**
   ```javascript
   const THEMES = {
     dark: { bg: '#0a0a1a', text: '#88ccff' },
     light: { bg: '#ffffff', text: '#333333' },
     highContrast: { ... }
   };
   ```

### 6.4 相关文档
- **ui/README.md**: UI 组件概述
- **ui/viz.html**: 主可视化页面

---

## 附录：代码统计

| 指标 | 数值 |
|------|------|
| 总行数 | 429 行 |
| JavaScript | ~185 行 |
| CSS (内联) | ~215 行 |
| HTML (内联) | ~70 行 |
| 方法数 | 5 个 |
| 外部依赖 | 0 个（纯原生 API） |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
