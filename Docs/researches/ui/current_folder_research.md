# UI 目录研究报告

> 研究范围：`/home/sansha/Github/RuView/ui/` 及其子目录
> 研究时间：2026-04-05
> 执行器：kimi (model=k2p5)

---

## 1. 场景与职责

### 1.1 整体定位

`ui/` 目录是 WiFi DensePose 项目的**前端界面层**，负责：
- 可视化 WiFi CSI（Channel State Information）信号数据
- 实时展示人体姿态检测结果
- 提供硬件配置、系统监控、模型训练等交互界面
- 支持多平台部署（Web 浏览器 + React Native 移动端）

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| **实时监控** | 通过 WebSocket 接收 ESP32 硬件或模拟数据，实时渲染人体姿态 |
| **数据分析** | 展示 RSSI 历史、运动分类、生命体征（呼吸/心率）等统计信息 |
| **系统管理** | 配置传感器节点、管理区域、查看系统健康状态 |
| **模型训练** | 录制 CSI 数据、训练姿态估计模型、加载/卸载 RVF 模型 |
| **移动监控** | 通过 React Native 应用在 iOS/Android 上查看实时数据 |

### 1.3 目录结构

```
ui/
├── app.js                    # Web 应用主入口
├── index.html                # Web 主页面（含所有 Tab 布局）
├── style.css                 # Web 全局样式
├── config/
│   └── api.config.js         # API 端点与 WebSocket 配置
├── components/               # Web UI 组件
│   ├── TabManager.js         # Tab 切换管理
│   ├── DashboardTab.js       # 仪表盘（系统状态、指标）
│   ├── LiveDemoTab.js        # 实时演示（姿态检测主界面）
│   ├── PoseDetectionCanvas.js # 姿态检测画布组件
│   ├── SensingTab.js         # 感知数据可视化
│   ├── TrainingPanel.js      # 模型训练面板
│   └── ...
├── services/                 # Web 业务服务层
│   ├── websocket.service.js  # WebSocket 连接管理
│   ├── sensing.service.js    # 感知数据服务（CSI 数据）
│   ├── pose.service.js       # 姿态检测服务
│   ├── api.service.js        # REST API 封装
│   └── ...
├── utils/                    # 工具函数
│   ├── pose-renderer.js      # 姿态渲染器（Canvas 2D）
│   ├── mock-server.js        # 模拟服务器（离线测试）
│   └── backend-detector.js   # 后端可用性检测
├── tests/                    # Web 测试
│   └── test-runner.js        # 测试运行器
├── mobile/                   # React Native 移动端
│   ├── src/
│   │   ├── screens/          # 页面组件（Vitals/Zones/MAT/Settings）
│   │   ├── components/       # 可复用组件
│   │   ├── services/         # 移动端服务层
│   │   ├── stores/           # Zustand 状态管理
│   │   ├── hooks/            # React Hooks
│   │   ├── types/            # TypeScript 类型定义
│   │   └── ...
│   └── package.json          # Expo 项目配置
├── observatory/              # 观测站页面（独立 HTML）
└── pose-fusion/              # 姿态融合页面（WebAssembly）
```

---

## 2. 功能点目的

### 2.1 Web 端功能模块

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| **Tab 管理** | `TabManager.js` | 提供 8 个主要 Tab 的切换逻辑，支持事件回调 |
| **仪表盘** | `DashboardTab.js` | 展示系统健康状态、CPU/内存/磁盘使用率、区域占用统计 |
| **实时演示** | `LiveDemoTab.js` | 核心姿态检测界面，支持模型加载、A/B 对比、调试模式 |
| **姿态画布** | `PoseDetectionCanvas.js` | Canvas 2D 渲染姿态数据，支持骨架/关键点/热力图/密集模式 |
| **感知 Tab** | `SensingTab.js` | 高斯溅射 3D 可视化 CSI 信号场 |
| **硬件 Tab** | `HardwareTab.js` | 3x3 天线阵列配置与 CSI 数据展示 |
| **训练面板** | `TrainingPanel.js` | 录制 CSI 数据、训练模型、管理检查点 |
| **模型面板** | `ModelPanel.js` | 加载/卸载 RVF 模型、LoRA 配置 |

### 2.2 移动端功能模块

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| **生命体征** | `VitalsScreen/index.tsx` | 呼吸/心率仪表盘、RSSI 历史图表、运动分类 |
| **区域监控** | `ZonesScreen/index.tsx` | 2D 平面图热力图、人员位置标记 |
| **MAT 界面** | `MATScreen/index.tsx` | 灾难响应场景，WebView 集成幸存者检测 |
| **设置** | `SettingsScreen/index.tsx` | 服务器地址、主题、RSSI 扫描开关 |

### 2.3 核心服务层

| 服务 | 文件 | 功能目的 |
|------|------|----------|
| **WebSocket 服务** | `websocket.service.js` | 统一 WebSocket 连接管理，支持自动重连、心跳检测 |
| **感知服务** | `sensing.service.js` | 管理 CSI 数据流，区分实时/模拟数据源 |
| **姿态服务** | `pose.service.js` | 姿态数据流管理，支持信号派生/模型推理两种模式 |
| **API 服务** | `api.service.js` | REST API 封装，支持拦截器、错误处理 |

---

## 3. 具体技术实现

### 3.1 WebSocket 通信协议

#### 3.1.1 连接管理（`websocket.service.js`）

```javascript
// 核心配置
const config = {
  heartbeatInterval: 30000,    // 30s 心跳
  connectionTimeout: 10000,    // 10s 连接超时
  maxReconnectAttempts: 10,    // 最大重连次数
  reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000]  // 指数退避
};

// 连接状态机
// disconnected → connecting → connected
//      ↑___________________________|
//              (onclose, 自动重连)
```

#### 3.1.2 消息协议

```typescript
// 客户端 → 服务器
interface ClientMessage {
  type: 'ping' | 'update_config' | 'get_status';
  payload?: any;
  timestamp: string;
}

// 服务器 → 客户端
interface ServerMessage {
  type: 'pong' | 'pose_data' | 'sensing_update' | 'connection_established' | 'error';
  payload?: any;
  zone_id?: string;
  timestamp?: string;
}
```

#### 3.1.3 数据源状态机（`sensing.service.js`）

```
┌─────────────┐     connect      ┌─────────────┐
│ disconnected│ ───────────────→ │  connecting │
└─────────────┘                  └──────┬──────┘
                                        │ onopen
                                        ▼
┌─────────────┐   onclose(code≠1000)  ┌─────────────┐
│  simulated  │ ←──────────────────── │   connected │
│  (fallback) │                       │   (live)    │
└─────────────┘                       └─────────────┘
```

数据源标签：
- `live`: ESP32 硬件实时数据
- `server-simulated`: 服务器运行但无硬件（模拟数据）
- `reconnecting`: WebSocket 断开，正在重连
- `simulated`: 客户端模拟数据（服务器不可达）

### 3.2 姿态渲染技术

#### 3.2.1 渲染模式（`pose-renderer.js`）

| 模式 | 描述 | 适用场景 |
|------|------|----------|
| `skeleton` | 骨架连线 + 关键点 | 默认模式，清晰展示姿态结构 |
| `keypoints` | 仅关键点（大圆点） | 简化视图 |
| `heatmap` | 高斯热力图 | 信号强度可视化 |
| `dense` | 身体部位填充区域 | 密集姿态展示 |

#### 3.2.2 关键点平滑算法

```javascript
// 线性插值平滑（减少视觉抖动）
_lerp(current, target, alpha) {
  return current + (target - current) * alpha;
}

// 每帧应用平滑
const smoothed = keypoints.map((kp, i) => ({
  ...kp,
  x: this._lerp(prev[i].x, kp.x, 0.25),
  y: this._lerp(prev[i].y, kp.y, 0.25),
}));
```

#### 3.2.3 COCO 骨架连接定义

```javascript
skeletonConnections = [
  [15, 13], [13, 11], [16, 14], [14, 12], [11, 12], // 头部
  [5, 11], [6, 12], [5, 6],                         // 躯干
  [5, 7], [6, 8], [7, 9], [8, 10],                  // 手臂
  [11, 13], [12, 14], [13, 15], [14, 16]            // 腿部
];
```

### 3.3 移动端状态管理

#### 3.3.1 Zustand Store 架构

```typescript
// poseStore.ts - 核心数据状态
interface PoseState {
  connectionStatus: 'disconnected' | 'connecting' | 'connected' | 'simulated';
  isSimulated: boolean;
  lastFrame: SensingFrame | null;
  rssiHistory: number[];        // RingBuffer 实现
  features: FeatureSet | null;
  classification: Classification | null;
  signalField: SignalField | null;
  messageCount: number;
  uptimeStart: number | null;
}

// matStore.ts - MAT 场景状态
interface MatState {
  survivors: Survivor[];
  alerts: Alert[];
  events: MatEvent[];
}

// settingsStore.ts - 用户配置
interface SettingsState {
  serverUrl: string;
  theme: 'dark' | 'light';
  rssiScanEnabled: boolean;
}
```

#### 3.3.2 WebSocket Hook（`usePoseStream.ts`）

```typescript
export function usePoseStream(): UsePoseStreamResult {
  const serverUrl = useSettingsStore((state) => state.serverUrl);
  
  useEffect(() => {
    const unsubscribe = wsService.subscribe((frame) => {
      usePoseStore.getState().handleFrame(frame);
    });
    wsService.connect(serverUrl);  // 自动连接
    return () => unsubscribe();
  }, [serverUrl]);
  
  return { connectionStatus, lastFrame, isSimulated };
}
```

### 3.4 数据类型定义

#### 3.4.1 感知数据帧（`types/sensing.ts`）

```typescript
interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: string;              // 'esp32' | 'simulated'
  nodes: SensingNode[];         // 传感器节点数据
  features: FeatureSet;         // CSI 特征提取结果
  classification: Classification;  // 运动分类
  signal_field: SignalField;    // 3D 信号场
  vital_signs?: VitalsData;     // 生命体征
  pose_keypoints?: [number, number, number, number][];  // 姿态关键点
  estimated_persons?: number;   // 估计人数
}

interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;    // 运动频带能量
  breathing_band_power: number; // 呼吸频带能量
  spectral_entropy: number;
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}
```

### 3.5 模拟数据生成

#### 3.5.1 客户端模拟（`sensing.service.js`）

```javascript
_generateSimulatedData() {
  const t = Date.now() / 1000;
  return {
    type: 'sensing_update',
    source: 'simulated',
    _simulated: true,  // 机器可读标记
    nodes: [{
      node_id: 1,
      rssi_dbm: -45 + Math.sin(t * 0.5) * 3,
      position: [2, 0, 1.5]
    }],
    features: {
      mean_rssi: -45 + Math.sin(t * 0.5) * 3,
      variance: 1.5 + Math.sin(t * 0.1) * 1.0,
      motion_band_power: 0.05 + Math.abs(Math.sin(t * 0.3)) * 0.15,
      breathing_band_power: 0.03 + Math.abs(Math.sin(t * 0.05)) * 0.08
    },
    classification: {
      motion_level: variance > 0.8 ? 'active' : 'present_still',
      presence: variance > 0.8,
      confidence: 0.75 + Math.random() * 0.2
    },
    signal_field: {
      grid_size: [20, 1, 20],
      values: [...]  // 20x20 信号强度网格
    }
  };
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 Web 端核心流程

#### 启动流程
```
index.html → app.js (WiFiDensePoseApp)
    ├── initializeServices()
    │   ├── backendDetector.shouldUseMockServer()
    │   ├── healthService.checkLiveness()
    │   └── sensingService.start()
    ├── initializeComponents()
    │   ├── TabManager.init()
    │   ├── DashboardTab.init()
    │   └── LiveDemoTab.init()
    │       └── PoseDetectionCanvas.initializeComponent()
    └── setupEventListeners()
```

#### 数据流流程
```
ESP32/WiFi → WebSocket (/ws/sensing)
    ├── sensing.service.js _handleData()
    │   └── _listeners (callback set)
    ├── LiveDemoTab.handlePoseUpdate()
    ├── PoseDetectionCanvas.renderPoseData()
    └── pose-renderer.js render()
        ├── renderSkeletonMode()
        │   ├── renderSkeleton()  // 连线
        │   └── renderKeypoints() // 关键点
        └── renderDebugInfo()
```

#### 姿态检测启动流程
```
LiveDemoTab.startDemo()
    ├── poseService.startPoseStream({ zoneIds, minConfidence, maxFps })
    │   ├── wsService.connect(API_CONFIG.ENDPOINTS.STREAM.WS_POSE)
    │   └── setupConnectionStateMonitoring()
    └── components.poseCanvas.start()
        └── poseService.startPoseStream()
```

### 4.2 移动端核心流程

#### 启动流程
```
App.tsx → usePoseStream()
    ├── wsService.connect(serverUrl)
    │   ├── buildWsUrl() → ws://{host}/ws/sensing
    │   ├── socket.onopen → handleStatusChange('connected')
    │   └── socket.onmessage → listeners.forEach()
    └── usePoseStore.getState().handleFrame(frame)
        └── rssiHistory.push(frame.features.mean_rssi)
```

#### 页面渲染流程
```
VitalsScreen
    ├── usePoseStream()  // 订阅数据
    ├── ConnectionBanner // 连接状态指示
    ├── BreathingGauge   // 呼吸率仪表盘
    ├── HeartRateGauge   // 心率仪表盘
    └── SparklineChart   // RSSI 历史曲线

ZonesScreen
    ├── useOccupancyGrid(signalField)  // 信号场处理
    ├── FloorPlanSvg                   // 2D 平面图
    └── ZoneLegend                     // 图例

MATScreen
    ├── MatWebView        // WebView 集成
    ├── useMatBridge()    // JS Bridge
    └── AlertList         // 警报列表
```

### 4.3 关键文件索引

| 类别 | 文件路径 | 职责 |
|------|----------|------|
| **Web 入口** | `ui/app.js` | 应用初始化、服务启动、组件挂载 |
| **Web 配置** | `ui/config/api.config.js` | API 端点、WebSocket URL 构建 |
| **Tab 管理** | `ui/components/TabManager.js` | Tab 切换、事件回调 |
| **实时演示** | `ui/components/LiveDemoTab.js` | 核心姿态检测界面（1886 行） |
| **姿态画布** | `ui/components/PoseDetectionCanvas.js` | Canvas 渲染、控制按钮 |
| **姿态渲染器** | `ui/utils/pose-renderer.js` | 2D 渲染核心（753 行） |
| **WS 服务** | `ui/services/websocket.service.js` | WebSocket 管理（610 行） |
| **感知服务** | `ui/services/sensing.service.js` | CSI 数据流（394 行） |
| **姿态服务** | `ui/services/pose.service.js` | 姿态数据流（750 行） |
| **移动入口** | `ui/mobile/src/screens/VitalsScreen/index.tsx` | 移动端主页面 |
| **移动 WS** | `ui/mobile/src/services/ws.service.ts` | 移动端 WebSocket |
| **移动 Store** | `ui/mobile/src/stores/poseStore.ts` | Zustand 状态管理 |
| **移动 Hook** | `ui/mobile/src/hooks/usePoseStream.ts` | 数据流 Hook |
| **类型定义** | `ui/mobile/src/types/sensing.ts` | TypeScript 类型 |
| **测试** | `ui/tests/test-runner.js` | 单元测试、集成测试 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 Web 端运行时依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| WebSocket API | 浏览器原生 | 实时数据通信 |
| Canvas 2D API | 浏览器原生 | 姿态渲染 |
| ResizeObserver | 浏览器原生 | 画布自适应 |
| Fetch API | 浏览器原生 | REST API 调用 |

#### 5.1.2 移动端运行时依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| react | 19.2.0 | UI 框架 |
| react-native | 0.83.2 | 跨平台移动开发 |
| expo | ~55.0.4 | 开发/构建工具 |
| zustand | ^5.0.11 | 状态管理 |
| axios | ^1.13.6 | HTTP 客户端 |
| react-native-reanimated | 4.2.1 | 动画 |
| react-native-webview | 13.16.0 | WebView 组件 |
| victory-native | ^41.20.2 | 图表 |
| three | ^0.183.2 | 3D 渲染 |

### 5.2 后端交互接口

#### 5.2.1 REST API

```javascript
// API 端点配置（api.config.js）
ENDPOINTS: {
  POSE: {
    CURRENT: '/api/v1/pose/current',           // 当前姿态
    ANALYZE: '/api/v1/pose/analyze',           // 姿态分析
    ZONES_SUMMARY: '/api/v1/pose/zones/summary', // 区域汇总
    STATS: '/api/v1/pose/stats',               // 统计信息
  },
  STREAM: {
    WS_POSE: '/api/v1/stream/pose',            // 姿态 WebSocket
    WS_EVENTS: '/api/v1/stream/events',        // 事件 WebSocket
  },
  HEALTH: {
    LIVE: '/health/live',                      // 存活检测
    READY: '/health/ready',                    // 就绪检测
  }
}
```

#### 5.2.2 WebSocket 端点

| 端点 | 协议 | 用途 |
|------|------|------|
| `/ws/sensing` | ws/wss | CSI 感知数据流 |
| `/api/v1/stream/pose` | ws/wss | 姿态检测结果流 |
| `/api/v1/stream/events` | ws/wss | 系统事件流 |

### 5.3 模块间依赖关系

```
┌─────────────────────────────────────────────────────────────┐
│                        Web 应用层                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ DashboardTab │  │ LiveDemoTab  │  │  SensingTab  │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼─────────────────┼─────────────────┼──────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────┐
│                      组件/服务层                             │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │PoseDetectionCanvas│ │ SettingsPanel  │                   │
│  └────────┬────────┘  └─────────────────┘                   │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐  ┌─────────────────┐                   │
│  │  pose-renderer  │  │  sensing.service │                   │
│  │   (Canvas 2D)   │  │                 │                   │
│  └─────────────────┘  └────────┬────────┘                   │
│                                │                            │
└────────────────────────────────┼────────────────────────────┘
                                 │
          ┌──────────────────────┼──────────────────────┐
          ▼                      ▼                      ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  pose.service   │    │ wsService (WebSocket) │    │  api.service   │
│                 │    │  - 自动重连          │    │  - REST API    │
│  - 数据验证      │    │  - 心跳检测          │    │  - 拦截器      │
│  - 性能指标      │    │  - 连接状态          │    │  - 错误处理    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **Canvas 渲染瓶颈** | 高分辨率下 2D Canvas 渲染大量关键点时 FPS 下降 | 动画卡顿 |
| **内存泄漏** | WebSocket 重连时未清理事件监听器 | 内存持续增长 |
| **频繁重渲染** | Zustand 订阅导致 React 组件频繁更新 | UI 卡顿 |

#### 6.1.2 可靠性风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **WebSocket 断连** | 网络波动导致连接中断 | 数据丢失 |
| **模拟数据误判** | 客户端模拟数据与真实数据难以区分 | 决策错误 |
| **跨域问题** | 开发环境 CORS 配置不当 | API 调用失败 |

#### 6.1.3 安全风险

| 风险 | 描述 | 影响 |
|------|------|------|
| **XSS 漏洞** | innerHTML 直接插入用户输入 | 代码注入 |
| **Token 泄露** | WebSocket URL 中明文传递 token | 认证信息泄露 |

### 6.2 边界条件

#### 6.2.1 数据边界

```javascript
// 最大重连次数
const MAX_RECONNECT_ATTEMPTS = 20;  // sensing.service.js
const MAX_RECONNECT_ATTEMPTS = 10;  // websocket.service.js

// RSSI 历史长度
const MAX_RSSI_HISTORY = 60;  // poseStore.ts

// 姿态关键点置信度阈值
const confidenceThreshold = 0.3;           // 信号派生
const confidenceThresholdModelInference = 0.15;  // 模型推理

// 最大检测人数
const maxPersons = 10;  // pose.service.js
```

#### 6.2.2 网络边界

```javascript
// 连接超时
const connectionTimeout = 10000;  // 10s

// 心跳间隔
const heartbeatInterval = 30000;  // 30s

// 模拟数据间隔
const SIMULATION_INTERVAL = 500;  // 500ms
const SIMULATION_TICK_INTERVAL_MS = 500;  // mobile
```

### 6.3 改进建议

#### 6.3.1 架构改进

| 优先级 | 建议 | 理由 |
|--------|------|------|
| **高** | 统一 Web 和移动端的 WebSocket 实现 | 当前存在两套相似代码，维护成本高 |
| **高** | 引入 WebWorker 处理 CSI 数据解析 | 避免阻塞主线程，提升渲染性能 |
| **中** | 使用 WebGL 替代 Canvas 2D 渲染 | 支持更多人数、更高帧率 |
| **中** | 实现数据缓存层（IndexDB） | 支持历史数据回放 |
| **低** | 迁移到 TypeScript | 提升代码可维护性 |

#### 6.3.2 性能优化

```javascript
// 建议 1: 虚拟列表优化大数据量
// 当前: 所有历史数据一次性渲染
// 优化: 使用 react-window 或类似方案

// 建议 2: 防抖/节流高频事件
// 当前: 每帧都触发状态更新
// 优化:
const throttledUpdate = throttle((frame) => {
  usePoseStore.getState().handleFrame(frame);
}, 100);  // 10fps 上限

// 建议 3: 选择性订阅
// 当前: 组件订阅整个 store
// 优化: 只订阅需要的字段
const rssiHistory = usePoseStore((state) => state.rssiHistory);  // 已部分实现
```

#### 6.3.3 可靠性增强

```javascript
// 建议 1: 添加数据校验中间层
const validateFrame = (frame: unknown): SensingFrame | null => {
  // 使用 zod 或类似库进行运行时校验
};

// 建议 2: 实现断点续传
// 记录最后接收的 timestamp，重连后请求缺失数据

// 建议 3: 添加健康检查 Dashboard
// 监控丢帧率、延迟、重连次数等指标
```

#### 6.3.4 安全加固

```javascript
// 建议 1: 使用 textContent 替代 innerHTML
// 当前代码:
element.innerHTML = `<div>${userInput}</div>`;  // 危险
// 安全做法:
const div = document.createElement('div');
div.textContent = userInput;
element.appendChild(div);

// 建议 2: WebSocket Token 改为 Header 传递
// 当前: ws://host/ws/sensing?token=xxx
// 优化: 使用 Sec-WebSocket-Protocol 或连接后发送认证消息
```

### 6.4 测试覆盖建议

| 测试类型 | 覆盖范围 | 优先级 |
|----------|----------|--------|
| **单元测试** | pose-renderer.js 的渲染函数 | 高 |
| **单元测试** | sensing.service.js 的状态机 | 高 |
| **集成测试** | WebSocket 重连逻辑 | 高 |
| **E2E 测试** | 完整数据流（模拟 → 渲染） | 中 |
| **性能测试** | 10+ 人数时的 FPS | 中 |
| **兼容性测试** | 移动端 WebView 行为 | 中 |

---

## 7. 附录

### 7.1 代码统计

| 目录 | 文件数 | 代码行数（估算） |
|------|--------|------------------|
| `ui/components/` | 11 | ~3500 |
| `ui/services/` | 9 | ~2800 |
| `ui/utils/` | 3 | ~1200 |
| `ui/mobile/src/` | 40+ | ~4500 |
| **总计** | **60+** | **~12000** |

### 7.2 相关文档

- 项目 README: `/home/sansha/Github/RuView/README.md`
- 测试报告: `/home/sansha/Github/RuView/ui/TEST_REPORT.md`
- 移动端 README: `/home/sansha/Github/RuView/ui/mobile/README.md`

### 7.3 开发命令

```bash
# Web 端（静态文件，直接打开或任意 HTTP 服务器）
cd /home/sansha/Github/RuView/ui
python3 -m http.server 8080

# 移动端（Expo）
cd /home/sansha/Github/RuView/ui/mobile
npm install
npx expo start
```

---

*文档结束*
