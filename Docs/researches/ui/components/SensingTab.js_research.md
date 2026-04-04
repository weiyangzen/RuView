# SensingTab.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`SensingTab` 是 WiFi-DensePose UI 中负责**实时 WiFi 感知可视化**的独立 Tab 组件。它通过 WebSocket 连接到后端感知服务，将 WiFi Channel State Information (CSI) 数据转换为直观的 3D 信号场可视化，同时提供实时指标监控面板。

### 1.2 使用场景
- **WiFi 感知监控**：实时展示 WiFi 信号场中的身体存在检测、呼吸估计、运动检测
- **多节点状态监控**：显示多个 ESP32 节点的 RSSI、信号方差、分类状态
- **3D 信号场可视化**：通过高斯散点渲染展示信号在空间中的分布
- **信号特征分析**：展示方差、运动频带、呼吸频带等信号处理指标

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────┐
│                        SensingTab                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    DOM Structure                        │   │
│  │  ┌─────────────────┐  ┌─────────────────────────────┐  │   │
│  │  │  Status Banner  │  │     3D Viewport             │  │   │
│  │  │  (数据源状态)    │  │  (GaussianSplatRenderer)    │  │   │
│  │  └─────────────────┘  └─────────────────────────────┘  │   │
│  │  ┌──────────────────────────────────────────────────┐  │   │
│  │  │              Side Panel (HUD)                     │  │   │
│  │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐        │  │   │
│  │  │  │Connection│ │  RSSI    │ │ Features │ ...    │  │   │
│  │  │  └──────────┘ └──────────┘ └──────────┘        │  │   │
│  │  └──────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                    ┌─────────┴─────────┐                        │
│                    ▼                   ▼                        │
│           ┌────────────────┐   ┌────────────────┐              │
│           │ sensingService │   │GaussianSplatRenderer│         │
│           │(WebSocket Client)│  │  (Three.js 3D)  │              │
│           └────────────────┘   └────────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能列表

| 功能模块 | 目的 | 优先级 |
|---------|------|--------|
| **3D 信号场渲染** | 使用 Three.js 渲染 WiFi 信号的高斯散点场 | P0 |
| **连接状态管理** | 显示 WebSocket 连接状态和数据源类型 | P0 |
| **实时指标 HUD** | 展示 RSSI、方差、运动/呼吸频带功率等 | P0 |
| **RSSI 历史曲线** | 绘制 RSSI 变化的 sparkline 迷你图 | P1 |
| **多节点状态面板** | 显示每个 ESP32 节点的实时状态 | P1 |
| **信号分类显示** | 展示存在检测/静止/运动分类结果 | P1 |
| **自动重连机制** | WebSocket 断开后自动重连或切换模拟模式 | P2 |

### 2.2 数据源类型

| 数据源 | 描述 | UI 显示 |
|--------|------|---------|
| `live` | 真实 ESP32 硬件数据 | "LIVE — ESP32 HARDWARE" (绿色) |
| `server-simulated` | 服务器运行但使用模拟数据 | "SIMULATED — NO HARDWARE" (黄色) |
| `reconnecting` | WebSocket 断开，正在重连 | "RECONNECTING..." (橙色) |
| `simulated` | 客户端模拟模式（服务器不可达） | "OFFLINE — CLIENT SIMULATION" (灰色) |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 感知数据格式 (SensingData)
```javascript
{
  type: 'sensing_update',
  timestamp: 1234567890.123,
  source: 'esp32' | 'simulated',
  _simulated: boolean,           // 模拟数据标记
  nodes: [{
    node_id: 1,
    rssi_dbm: -45.2,
    position: [2, 0, 1.5],       // [x, y, z] 米
    amplitude: [],
    subcarrier_count: 0
  }],
  features: {
    mean_rssi: -45.2,            // dBm
    variance: 1.5,               // 信号方差
    std: 1.22,                   // 标准差
    motion_band_power: 0.15,     // 运动频带功率
    breathing_band_power: 0.08,  // 呼吸频带功率
    dominant_freq_hz: 0.35,      // 主导频率
    change_points: 2,            // 变化点数量
    spectral_power: 0.25,        // 频谱功率
    range: 4.5,                  // 范围
    iqr: 2.25,                   // 四分位距
    skewness: 0.1,               // 偏度
    kurtosis: 1.2                // 峰度
  },
  classification: {
    motion_level: 'active' | 'present_still' | 'absent',
    presence: true,
    confidence: 0.85             // 置信度 0-1
  },
  signal_field: {
    grid_size: [20, 1, 20],      // [x, y, z] 维度
    values: [0.0, 0.1, ...]      // 400 个归一化信号值
  },
  node_features: [{              // 每个节点的特征
    node_id: 1,
    rssi_dbm: -45.2,
    features: { variance: 1.5 },
    classification: { motion_level: 'active', confidence: 0.85 },
    stale: false                 // 数据是否过期
  }]
}
```

#### 3.1.2 组件状态
```javascript
{
  container: HTMLElement,           // 容器元素
  splatRenderer: GaussianSplatRenderer,  // 3D 渲染器
  _unsubData: Function,             // 数据订阅取消函数
  _unsubState: Function,            // 状态订阅取消函数
  _resizeObserver: ResizeObserver,  // 尺寸观察器
  _threeLoaded: boolean             // Three.js 是否加载完成
}
```

### 3.2 关键流程

#### 3.2.1 初始化流程
```
constructor(container)
    ↓
init()
    ├── _buildDOM()              // 构建 DOM 结构
    ├── _loadThree()             // 异步加载 Three.js
    ├── _initSplatRenderer()     // 初始化 3D 渲染器
    ├── _connectService()        // 连接感知服务
    └── _setupResize()           // 设置尺寸监听
```

#### 3.2.2 数据流处理流程
```
WebSocket 数据到达 (sensingService)
    ↓
_handleData(data)
    ↓
notify listeners → _onSensingData(data)
    ├── splatRenderer.update(data)    // 更新 3D 视图
    ├── _updateHUD(data)              // 更新 HUD 面板
    └── _updateNodePanels(data)       // 更新节点状态
```

#### 3.2.3 状态变更流程
```
WebSocket 状态变更
    ↓
_onStateChange(state)
    ├── 更新状态指示器 (dot + text)
    └── 更新数据源横幅 (banner)
        ├── 'live' → 绿色 "LIVE — ESP32 HARDWARE"
        ├── 'server-simulated' → 黄色 "SIMULATED — NO HARDWARE"
        ├── 'reconnecting' → 橙色 "RECONNECTING..."
        └── 'simulated' → 灰色 "OFFLINE — CLIENT SIMULATION"
```

### 3.3 3D 渲染技术细节

#### 3.3.1 Gaussian Splat 渲染原理
使用 Three.js 的 `Points` 配合自定义 `ShaderMaterial` 实现：

**顶点着色器 (SPLAT_VERTEX)**:
```glsl
attribute float splatSize;
attribute vec3  splatColor;
attribute float splatOpacity;

varying vec3  vColor;
varying float vOpacity;

void main() {
  vColor   = splatColor;
  vOpacity = splatOpacity;
  
  // 透视投影下的点大小计算
  vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
  gl_PointSize = splatSize * (300.0 / -mvPosition.z);
  gl_Position  = projectionMatrix * mvPosition;
}
```

**片元着色器 (SPLAT_FRAGMENT)**:
```glsl
varying vec3  vColor;
varying float vOpacity;

void main() {
  // 圆形软边圆盘
  float dist = length(gl_PointCoord - vec2(0.5));
  if (dist > 0.5) discard;  // 裁剪圆形外区域
  float alpha = smoothstep(0.5, 0.2, dist) * vOpacity;
  gl_FragColor = vec4(vColor, alpha);
}
```

#### 3.3.2 信号场颜色映射
```javascript
// 值 0-1 映射到蓝->青->绿->黄->红
function valueToColor(v) {
  const clamped = Math.max(0, Math.min(1, v));
  if (clamped < 0.5) {
    const t = clamped * 2;
    return [0, t, 1 - t];      // 蓝 -> 青 -> 绿
  } else {
    const t = (clamped - 0.5) * 2;
    return [t, 1 - t, 0];      // 绿 -> 黄 -> 红
  }
}
```

### 3.4 HUD 面板实现

#### 3.4.1 RSSI Sparkline 绘制
```javascript
_drawSparkline() {
  const ctx = canvas.getContext('2d');
  const history = sensingService.getRssiHistory();  // 最近 60 个值
  
  const min = Math.min(...history) - 2;
  const max = Math.max(...history) + 2;
  const range = max - min || 1;
  
  ctx.beginPath();
  ctx.strokeStyle = '#32b8c6';
  
  for (let i = 0; i < history.length; i++) {
    const x = (i / (history.length - 1)) * width;
    const y = height - ((history[i] - min) / range) * height;
    if (i === 0) ctx.moveTo(x, y);
    else ctx.lineTo(x, y);
  }
  ctx.stroke();
}
```

#### 3.4.2 进度条更新
```javascript
_setBar(barId, value, maxVal, valId, displayVal) {
  const bar = this.container.querySelector('#' + barId);
  if (bar) {
    const pct = Math.min(100, Math.max(0, ((value || 0) / maxVal) * 100));
    bar.style.width = pct + '%';
  }
  // 同时更新数值显示
  if (valId && displayVal != null) {
    const el = this.container.querySelector('#' + valId);
    if (el) el.textContent = displayVal;
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部方法调用图

```
SensingTab
├── 初始化
│   ├── constructor(container)
│   ├── init()
│   ├── _buildDOM()
│   ├── _loadThree()
│   ├── _initSplatRenderer()
│   ├── _connectService()
│   └── _setupResize()
│
├── 数据处理
│   ├── _onSensingData(data)
│   ├── _updateHUD(data)
│   ├── _updateNodePanels(data)
│   └── _drawSparkline()
│
├── 状态管理
│   └── _onStateChange(state)
│
├── 工具方法
│   ├── _setText(id, text)
│   ├── _setBar(barId, value, maxVal, valId, displayVal)
│   └── dispose()
│
└── 样式
    └── (内联 CSS，通过 _buildDOM 注入)
```

### 4.2 外部依赖文件

| 文件路径 | 用途 | 导入方式 |
|---------|------|----------|
| `../services/sensing.service.js` | WiFi 感知数据服务 | `import { sensingService }` |
| `./gaussian-splats.js` | 3D 高斯散点渲染器 | `import { GaussianSplatRenderer }` |
| `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js` | Three.js 3D 库 | 动态加载 |

### 4.3 关键代码段

#### 4.3.1 Three.js 动态加载
```javascript
// 文件: ui/components/SensingTab.js:147-163
async _loadThree() {
  if (window.THREE) {
    this._threeLoaded = true;
    return;
  }

  return new Promise((resolve, reject) => {
    const script = document.createElement('script');
    script.src = 'https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js';
    script.onload = () => {
      this._threeLoaded = true;
      resolve();
    };
    script.onerror = () => reject(new Error('Failed to load Three.js'));
    document.head.appendChild(script);
  });
}
```

#### 4.3.2 服务连接与订阅
```javascript
// 文件: ui/components/SensingTab.js:187-205
_connectService() {
  sensingService.start();
  
  this._unsubData = sensingService.onData((data) => this._onSensingData(data));
  this._unsubState = sensingService.onStateChange((state) => this._onStateChange(state));
}

_onSensingData(data) {
  if (this.splatRenderer) {
    this.splatRenderer.update(data);  // 更新 3D 视图
  }
  this._updateHUD(data);              // 更新 HUD
  this._updateNodePanels(data);       // 更新节点面板
}
```

#### 4.3.3 数据源横幅更新
```javascript
// 文件: ui/components/SensingTab.js:224-236
_onStateChange(state) {
  const dataSource = sensingService.dataSource;
  const bannerConfig = {
    'live':             { text: 'LIVE — ESP32 HARDWARE',        cls: 'sensing-source-live' },
    'server-simulated': { text: 'SIMULATED — NO HARDWARE',      cls: 'sensing-source-server-sim' },
    'reconnecting':     { text: 'RECONNECTING...',              cls: 'sensing-source-reconnecting' },
    'simulated':        { text: 'OFFLINE — CLIENT SIMULATION',  cls: 'sensing-source-simulated' }
  };
  const cfg = bannerConfig[dataSource] || bannerConfig.reconnecting;
  banner.textContent = cfg.text;
  banner.className = 'sensing-source-banner ' + cfg.cls;
}
```

---

## 5. 依赖与外部交互

### 5.1 依赖服务接口

#### 5.1.1 SensingService (sensing.service.js)
```javascript
// 服务控制
sensingService.start(): void
sensingService.stop(): void

// 数据订阅
sensingService.onData(callback): () => void
sensingService.onStateChange(callback): () => void

// 数据获取
sensingService.getRssiHistory(): number[]
sensingService.getPerNodeRssiHistory(): { [nodeId]: number[] }

// 状态属性
sensingService.state: 'disconnected' | 'connecting' | 'connected' | 'reconnecting' | 'simulated'
sensingService.dataSource: 'live' | 'server-simulated' | 'reconnecting' | 'simulated'
sensingService.serverSource: string | null
```

#### 5.1.2 GaussianSplatRenderer (gaussian-splats.js)
```javascript
constructor(container, { width, height })

// 数据更新
update(data: SensingData): void

// 尺寸调整
resize(width, height): void

// 清理
dispose(): void
```

### 5.2 WebSocket 连接配置

```javascript
// 动态推导 WebSocket URL
const _wsProto = window.location.protocol === 'https:' ? 'wss:' : 'ws:';
const _wsHost  = window.location.host || 'localhost:3000';
const SENSING_WS_URL = `${_wsProto}//${_wsHost}/ws/sensing`;

// 重连配置
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];  // 指数退避
const MAX_RECONNECT_ATTEMPTS = 20;
const SIM_FALLBACK_AFTER_ATTEMPTS = 5;  // 5 次失败后切换到模拟
const SIMULATION_INTERVAL = 500;  // 模拟数据间隔 (ms)
```

### 5.3 DOM 结构

```html
<div id="sensing">
  <h2>Live WiFi Sensing</h2>
  
  <!-- 数据源状态横幅 -->
  <div id="sensingSourceBanner" class="sensing-source-banner sensing-source-reconnecting">
    RECONNECTING...
  </div>
  
  <div class="sensing-layout">
    <!-- 3D 视口 -->
    <div class="sensing-viewport" id="sensingViewport">
      <div class="sensing-loading">Loading 3D engine...</div>
    </div>
    
    <!-- 侧面面板 -->
    <div class="sensing-panel">
      <!-- Connection -->
      <div class="sensing-card">
        <div class="sensing-card-title">Connection</div>
        <div class="sensing-connection">
          <span class="sensing-dot" id="sensingDot"></span>
          <span id="sensingState">Connecting...</span>
          <span class="sensing-source" id="sensingSource"></span>
        </div>
      </div>
      
      <!-- RSSI -->
      <div class="sensing-card">
        <div class="sensing-card-title">RSSI</div>
        <div class="sensing-big-value" id="sensingRssi">-- dBm</div>
        <canvas id="sensingSparkline" width="200" height="40"></canvas>
      </div>
      
      <!-- Signal Features -->
      <div class="sensing-card">
        <div class="sensing-card-title">Signal Features</div>
        <div class="sensing-meters">
          <div class="sensing-meter">
            <label>Variance</label>
            <div class="sensing-bar"><div class="sensing-bar-fill" id="barVariance"></div></div>
            <span class="sensing-meter-val" id="valVariance">0</span>
          </div>
          <!-- ... 其他指标 ... -->
        </div>
      </div>
      
      <!-- Classification -->
      <div class="sensing-card">
        <div class="sensing-card-title">Classification</div>
        <div class="sensing-classification" id="sensingClassification">
          <div class="sensing-class-label" id="classLabel">ABSENT</div>
          <!-- ... -->
        </div>
      </div>
      
      <!-- Node Status -->
      <div class="sensing-card" id="sensingNodeCards">
        <div class="sensing-card-title">NODE STATUS</div>
        <div id="nodeStatusContainer"></div>
      </div>
      
      <!-- ... 其他卡片 ... -->
    </div>
  </div>
</div>
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 严重程度 | 描述 | 缓解措施 |
|--------|---------|------|----------|
| **Three.js 加载失败** | 高 | CDN 不可用或网络问题 | 添加本地 fallback |
| **WebGL 不支持** | 高 | 浏览器/硬件不支持 WebGL | 检测并提供降级方案 |
| **内存泄漏** | 中 | ResizeObserver 未清理 | 确保调用 `dispose()` |
| **高频数据更新** | 中 | 数据过快导致渲染卡顿 | 使用 requestAnimationFrame 节流 |
| **节点过多** | 低 | 大量 ESP32 节点导致面板溢出 | 添加滚动或分页 |

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| Three.js 加载失败 | 显示 "3D rendering unavailable" |
| WebSocket 断开 | 显示重连状态，5次失败后切换到模拟 |
| 无节点数据 | 显示 "No nodes detected" |
| RSSI 历史不足 | Sparkline 不绘制 |
| 容器尺寸为 0 | 使用默认尺寸 800x500 |
| 浏览器后台运行 | 可能降低更新频率 |

### 6.3 改进建议

#### 6.3.1 性能优化
```javascript
// 建议：使用 Web Worker 处理信号数据
// 建议：实现数据节流（throttle）避免过于频繁的渲染
// 建议：添加 FPS 限制器
// 建议：使用 OffscreenCanvas 进行后台渲染
```

#### 6.3.2 功能增强
```javascript
// 建议：添加历史数据回放功能
// 建议：支持多房间/多区域切换
// 建议：添加信号强度热力图叠加
// 建议：支持手势识别结果显示
// 建议：添加数据导出功能（CSV/JSON）
```

#### 6.3.3 可访问性改进
```javascript
// 建议：添加 ARIA 标签支持屏幕阅读器
// 建议：支持键盘导航
// 建议：添加高对比度模式
// 建议：支持色盲友好的配色方案
```

#### 6.3.4 错误处理增强
```javascript
// 建议：添加 Three.js 加载超时处理
// 建议：添加 WebGL 上下文丢失恢复
// 建议：添加网络状态监控
// 建议：添加性能监控和告警
```

### 6.4 配置调优建议

| 参数 | 当前值 | 建议值 | 说明 |
|------|--------|--------|------|
| `gridSize` | 20x20 | 可调 10-40 | 根据性能调整分辨率 |
| `_maxHistory` | 60 | 100-200 | 更长的历史曲线 |
| `SIMULATION_INTERVAL` | 500ms | 100-1000ms | 根据需求调整模拟频率 |
| `MAX_RECONNECT_ATTEMPTS` | 20 | 10-30 | 根据网络环境调整 |

---

## 7. 附录

### 7.1 信号特征说明

| 特征 | 物理意义 | 典型值范围 |
|------|---------|-----------|
| `mean_rssi` | 平均信号强度 | -80 ~ -30 dBm |
| `variance` | 信号方差（波动程度） | 0 ~ 10 |
| `motion_band_power` | 运动频带功率 | 0 ~ 1 |
| `breathing_band_power` | 呼吸频带功率 | 0 ~ 1 |
| `dominant_freq_hz` | 主导频率 | 0.1 ~ 2 Hz |
| `change_points` | 信号突变点数量 | 0 ~ 10 |

### 7.2 分类状态说明

| motion_level | 描述 | 触发条件 |
|--------------|------|---------|
| `absent` | 无人 | variance < threshold |
| `present_still` | 有人静止 | variance > threshold, motion_band < threshold |
| `active` | 有人活动 | motion_band > threshold |

### 7.3 文件统计

- **总行数**: ~402 行
- **代码行数**: ~320 行
- **注释行数**: ~40 行
- **空行**: ~40 行
- **主要方法**: 15+
