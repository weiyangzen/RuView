# UI 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/ui`  
**研究执行器**: kimi (k2p5)  
**文档生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 整体定位

`ui` 目录是 WiFi DensePose 系统的**前端可视化与交互层**，负责：
- **实时数据可视化**: 将 WiFi CSI (Channel State Information) 数据转换为人类可理解的视觉呈现
- **姿态检测展示**: 渲染人体姿态估计结果（骨架、关键点、信号场）
- **系统状态监控**: 展示后端服务健康状态、连接状态、性能指标
- **多平台支持**: 提供 Web 端、移动端（React Native）、3D 观测站三种交互界面

### 1.2 子目录职责划分

| 子目录 | 职责 | 技术栈 |
|--------|------|--------|
| `ui/` (根) | Web 主界面 - 仪表盘、实时演示、硬件可视化 | Vanilla JS, WebSocket, Three.js |
| `ui/mobile/` | 移动端应用 - iOS/Android 跨平台支持 | React Native, TypeScript, Zustand |
| `ui/observatory/` | 3D 观测站 - 高级可视化与场景模拟 | Three.js, WebGL, Shader |
| `ui/pose-fusion/` | 双模态融合演示 - 视频+CSI 融合姿态估计 | WebAssembly, Canvas 2D |

### 1.3 核心使用场景

1. **开发调试**: 工程师通过 Web UI 监控 ESP32 节点数据、验证算法输出
2. **现场部署**: 运维人员使用移动端 App 查看区域人员状态、接收告警
3. **演示展示**: 3D Observatory 用于产品演示，展示 WiFi 感知的科幻级可视化效果
4. **算法研究**: Pose Fusion 用于验证视频+CSI 融合算法的有效性

---

## 2. 功能点目的

### 2.1 Web 主界面 (ui/)

#### 2.1.1 标签页系统 (TabManager)
- **目的**: 模块化组织功能视图，支持按需加载
- **功能**: Dashboard、Hardware、Live Demo、Sensing、Training、Architecture、Performance、Applications

#### 2.1.2 Dashboard 标签页
- **目的**: 系统概览与状态监控
- **关键功能**:
  - 数据源状态指示器（ESP32 真实数据 / 服务器模拟 / 客户端模拟 / 重连中）
  - 系统健康度监控（CPU、内存、磁盘使用率）
  - 区域人员统计（Zone Occupancy）
  - API 版本与功能特性展示

#### 2.1.3 Live Demo 标签页
- **目的**: 实时姿态检测演示
- **关键功能**:
  - 姿态画布渲染（PoseDetectionCanvas）
  - 模型控制面板（加载/卸载 .rvf 模型）
  - A/B 对比视图（信号派生 vs 模型推理）
  - 训练快速入口（60秒录制）

#### 2.1.4 Sensing 标签页
- **目的**: WiFi 信号场实时可视化
- **关键功能**:
  - 3D 高斯点云渲染（Gaussian Splat）
  - RSSI 历史曲线（Sparkline）
  - 信号特征仪表盘（方差、运动频带、呼吸频带）
  - 多节点状态监控

### 2.2 移动端 (ui/mobile/)

#### 2.2.1 核心屏幕
| 屏幕 | 目的 |
|------|------|
| LiveScreen | 实时 3D 高斯渲染（WebView 内嵌） |
| VitalsScreen | 生命体征监控（心率、呼吸率） |
| ZonesScreen | 区域占用热力图 |
| MATScreen | 大规模伤亡事件管理（Mass Casualty） |
| SettingsScreen | 服务器配置、主题切换、RSSI 扫描开关 |

#### 2.2.2 状态管理
- **poseStore**: 全局姿态数据状态（Zustand）
- **settingsStore**: 持久化用户设置（AsyncStorage）
- **matStore**: MAT 事件与幸存者计数

### 2.3 3D 观测站 (ui/observatory/)

#### 2.3.1 高级可视化
- **目的**: 电影级 3D 场景展示 WiFi 感知能力
- **功能**:
  - 多人线框模型池（最多4人）
  - 7种姿态类型（站立、行走、躺卧、坐姿、跌倒、运动、手势、蹲伏）
  - 场景道具系统（椅子、瑜伽垫、瓦砾墙、屏幕、桌子）
  - 点阵雾身体质量效果
  - 粒子轨迹追踪
  - WiFi 波纹扩散效果

#### 2.3.2 实时数据接入
- 自动探测感应服务器（端口 3000/8765）
- WebSocket 实时数据流
- 演示数据生成器（无服务器时）

### 2.4 姿态融合 (ui/pose-fusion/)

#### 2.4.1 双模态融合
- **目的**: 验证视频 + CSI 信号融合的姿态估计算法
- **流水线**:
  1. 视频捕获 → CNN 嵌入器（56x56 输入，128维嵌入）
  2. CSI 模拟器 → 伪图像生成 → CNN 嵌入器
  3. 融合引擎（置信度加权）
  4. 姿态解码器 → 17 关键点输出

#### 2.4.2 WebAssembly 加速
- RuVector Attention WASM 模块集成
- 6 种注意力机制实现
- 跨模态相似度计算

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 WebSocket 连接管理流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   用户操作      │────▶│  wsService.connect │────▶│  创建 WebSocket  │
│  (切换标签页)   │     │  (endpoint, params)│     │   连接          │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                         │
                              ┌──────────────────────────┼──────────┐
                              ▼                          ▼          │
                    ┌─────────────────┐        ┌─────────────────┐  │
                    │   onopen        │        │   onerror       │  │
                    │   状态=connected │        │   调度重连       │──┘
                    └────────┬────────┘        └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │   onmessage     │
                    │   JSON.parse    │
                    │   分发到订阅者   │
                    └─────────────────┘
```

**关键代码路径**:
- `ui/services/websocket.service.js:38-115` - 连接建立流程
- `ui/services/sensing.service.js:109-155` - 感应服务连接管理
- `ui/mobile/src/services/ws.service.ts:19-76` - 移动端 WS 服务

#### 3.1.2 数据模拟降级流程

当 WebSocket 连接失败时，系统自动降级到模拟数据：

```javascript
// ui/services/sensing.service.js:157-181
_scheduleReconnect() {
  if (this._reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
    this._fallbackToSimulation();  // 超过最大重试次数，切换到模拟
    return;
  }
  
  // 延迟重连（指数退避）
  const delay = RECONNECT_DELAYS[Math.min(this._reconnectAttempt, RECONNECT_DELAYS.length - 1)];
  this._reconnectTimer = setTimeout(() => this._connect(), delay);
  
  // 5次失败后启动模拟
  if (this._reconnectAttempt >= SIM_FALLBACK_AFTER_ATTEMPTS) {
    this._fallbackToSimulation();
  }
}
```

#### 3.1.3 3D 渲染流水线 (Gaussian Splat)

```
CSI 数据帧
    │
    ▼
┌─────────────────┐
│ signal_field    │
│ values[400]     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│ 颜色映射        │────▶│ valueToColor()  │
│ (0-1 → B→G→R)  │     │ 蓝→青→绿→黄→红  │
└────────┬────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│ ShaderMaterial  │
│ - vertex: 点大小 │
│ - fragment: 圆形 │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Three.js Points │
│ 400 个 splat    │
└─────────────────┘
```

**关键着色器代码** (`ui/components/gaussian-splats.js:17-46`):

```glsl
// Vertex Shader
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

// Fragment Shader
void main() {
  float dist = length(gl_PointCoord - vec2(0.5));
  if (dist > 0.5) discard;
  float alpha = smoothstep(0.5, 0.2, dist) * vOpacity;
  gl_FragColor = vec4(vColor, alpha);
}
```

### 3.2 数据结构

#### 3.2.1 感应数据帧 (SensingFrame)

```typescript
// ui/mobile/src/types/sensing.ts
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'esp32' | 'simulated' | 'wifi';
  nodes: SensingNode[];           // ESP32 节点数组
  features: FeatureSet;           // 信号特征
  classification: Classification; // 分类结果
  signal_field: SignalField;      // 信号场（20x20 网格）
  vital_signs?: VitalsData;       // 生命体征
  estimated_persons?: number;     // 估计人数
}

interface FeatureSet {
  mean_rssi: number;              // 平均 RSSI (dBm)
  variance: number;               // 信号方差
  motion_band_power: number;      // 运动频带功率
  breathing_band_power: number;   // 呼吸频带功率
  spectral_entropy: number;       // 频谱熵
  dominant_freq_hz?: number;      // 主导频率
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}
```

#### 3.2.2 姿态数据格式

```typescript
// ui/mobile/src/types/sensing.ts
interface PersonDetection {
  id?: number;
  confidence: number;
  keypoints: PoseKeypoint[];  // 17 个 COCO 格式关键点
}

interface PoseKeypoint {
  name?: string;  // nose, left_eye, right_shoulder...
  x: number;      // 归一化坐标 0-1
  y: number;
  z: number;
  confidence: number;
}
```

### 3.3 通信协议

#### 3.3.1 WebSocket 消息协议

**客户端 → 服务器**:
```json
{
  "type": "ping",
  "timestamp": 1712304000000,
  "connectionId": "ws_1712304000000_abc123"
}
```

**服务器 → 客户端**:
```json
{
  "type": "sensing_update",
  "timestamp": 1712304000000,
  "source": "esp32",
  "nodes": [{"node_id": 1, "rssi_dbm": -45, "position": [2, 0, 1.5]}],
  "features": {
    "mean_rssi": -45.2,
    "variance": 2.1,
    "motion_band_power": 0.15,
    "breathing_band_power": 0.08
  },
  "classification": {
    "motion_level": "present_still",
    "presence": true,
    "confidence": 0.85
  },
  "signal_field": {
    "grid_size": [20, 1, 20],
    "values": [0.0, 0.1, 0.3, ...]  // 400 个浮点数
  }
}
```

#### 3.3.2 REST API 端点

```javascript
// ui/config/api.config.js
ENDPOINTS: {
  HEALTH: {
    SYSTEM: '/health/health',
    READY: '/health/ready',
    LIVE: '/health/live'
  },
  POSE: {
    CURRENT: '/api/v1/pose/current',
    ZONES_SUMMARY: '/api/v1/pose/zones/summary',
    STATS: '/api/v1/pose/stats'
  },
  STREAM: {
    WS_POSE: '/api/v1/stream/pose',
    WS_EVENTS: '/api/v1/stream/events'
  }
}
```

### 3.4 命令与脚本

#### 3.4.1 启动命令

```bash
# Web UI 启动 (端口 3000)
./ui/start-ui.sh

# 内部实现
python -m http.server 3000
```

#### 3.4.2 移动端构建

```bash
# iOS 构建
cd ui/mobile && npx expo run:ios

# Android 构建
cd ui/mobile && npx expo run:android

# EAS 构建 (云构建)
npx eas build --platform ios
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心服务层

| 功能 | 文件路径 | 关键函数/类 |
|------|----------|-------------|
| API 服务 | `ui/services/api.service.js` | `ApiService.request()`, `buildApiUrl()` |
| WebSocket 服务 | `ui/services/websocket.service.js` | `WebSocketService.connect()`, `sendHeartbeat()` |
| 感应服务 | `ui/services/sensing.service.js` | `SensingService._connect()`, `_generateSimulatedData()` |
| 健康服务 | `ui/services/health.service.js` | `HealthService.getSystemHealth()` |
| 姿态服务 | `ui/services/pose.service.js` | `PoseService.startPoseStream()`, `convertZoneDataToRestFormat()` |

### 4.2 组件层

| 功能 | 文件路径 | 关键函数/类 |
|------|----------|-------------|
| 标签管理 | `ui/components/TabManager.js` | `TabManager.switchTab()`, `onTabChange()` |
| 仪表盘 | `ui/components/DashboardTab.js` | `DashboardTab.updateDataSourceIndicator()` |
| 实时演示 | `ui/components/LiveDemoTab.js` | `LiveDemoTab.startDemo()`, `createEnhancedStructure()` |
| 感应标签 | `ui/components/SensingTab.js` | `SensingTab._initSplatRenderer()`, `_updateHUD()` |
| 高斯渲染 | `ui/components/gaussian-splats.js` | `GaussianSplatRenderer.update()`, `valueToColor()` |

### 4.3 移动端核心

| 功能 | 文件路径 | 关键函数/类 |
|------|----------|-------------|
| 应用入口 | `ui/mobile/App.tsx` | `App` 组件，副作用初始化 |
| API 服务 | `ui/mobile/src/services/api.service.ts` | `ApiService.requestWithRetry()` |
| WS 服务 | `ui/mobile/src/services/ws.service.ts` | `WsService.connect()`, `scheduleReconnect()` |
| 模拟服务 | `ui/mobile/src/services/simulation.service.ts` | `generateSimulatedData()` |
| 状态管理 | `ui/mobile/src/stores/poseStore.ts` | `usePoseStore`, `handleFrame()` |

### 4.4 配置与工具

| 功能 | 文件路径 | 关键配置 |
|------|----------|----------|
| API 配置 | `ui/config/api.config.js` | `API_CONFIG`, `WS_CONFIG` |
| 后端探测 | `ui/utils/backend-detector.js` | `BackendDetector.checkBackendAvailability()` |
| 模拟服务器 | `ui/utils/mock-server.js` | `MockServer.interceptFetch()` |
| 测试运行器 | `ui/tests/test-runner.js` | `TestRunner.runAllTests()` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 Web 端依赖

| 依赖 | 用途 | 来源 |
|------|------|------|
| Three.js (r128) | 3D 渲染 | CDN |
| OrbitControls | 相机控制 | Three.js addons |
| WebSocket | 实时通信 | 浏览器原生 |
| Fetch API | HTTP 请求 | 浏览器原生 |

#### 5.1.2 移动端依赖

```json
// ui/mobile/package.json 关键依赖
{
  "dependencies": {
    "react-native": "~0.74.0",
    "expo": "~51.0.0",
    "zustand": "^4.5.0",           // 状态管理
    "axios": "^1.6.0",             // HTTP 客户端
    "react-native-wifi-reborn": "^4.8.0",  // WiFi RSSI 扫描
    "react-native-webview": "^13.8.0",     // 嵌入 3D 渲染
    "@react-navigation/native": "^6.1.0"   // 导航
  }
}
```

#### 5.1.3 Pose Fusion 依赖

| 依赖 | 用途 |
|------|------|
| RuVector Attention WASM | 注意力机制加速 |
| Canvas 2D API | 骨架渲染、热力图 |
| Webcam API | 视频捕获 |

### 5.2 与后端服务的交互

```
┌─────────────────────────────────────────────────────────────────┐
│                           UI 前端层                              │
├─────────────────────────────────────────────────────────────────┤
│  Web UI (端口 3000)  │  Mobile App  │  Observatory (端口 3000)  │
└──────────┬───────────┴──────────────┴────────────┬──────────────┘
           │                                       │
           │ WebSocket / REST                      │ WebSocket
           ▼                                       ▼
┌─────────────────────┐                 ┌─────────────────────┐
│  Rust Sensing Server │                 │  Python DensePose   │
│  (端口 8765/3000)   │◀───────────────▶│  API (端口 8000)    │
│  - CSI 数据处理      │                 │  - 姿态估计          │
│  - WebSocket 流     │                 │  - 区域管理          │
└──────────┬──────────┘                 └─────────────────────┘
           │
           │ ESP32 WiFi CSI
           ▼
┌─────────────────────┐
│   ESP32 节点        │
│  - 数据包注入        │
│  - RSSI 采集        │
└─────────────────────┘
```

### 5.3 数据流向

```
ESP32 CSI 数据
      │
      ▼
┌─────────────────┐
│ Rust Sensing    │
│ Server          │
│ (ws_server.rs)  │
└────────┬────────┘
         │ WebSocket /ws/sensing
         ▼
┌─────────────────┐     ┌─────────────────┐
│ UI WebSocket    │────▶│ sensingService  │
│ Client          │     │ (ui/services/)  │
└─────────────────┘     └────────┬────────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
            ┌──────────┐  ┌──────────┐  ┌──────────┐
            │Dashboard │  │ Sensing  │  │ LiveDemo │
            │  标签页   │  │  标签页   │  │  标签页   │
            └──────────┘  └──────────┘  └──────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 连接稳定性风险

**问题**: WebSocket 重连机制在弱网环境下可能频繁触发模拟降级

**代码位置**: `ui/services/sensing.service.js:157-181`

**风险等级**: 中

**建议**:
```javascript
// 当前：5次失败后降级
const SIM_FALLBACK_AFTER_ATTEMPTS = 5;

// 建议：根据网络状况动态调整
const getAdaptiveThreshold = () => {
  const connection = navigator.connection;
  if (connection) {
    return connection.effectiveType === '4g' ? 3 : 8;
  }
  return 5;
};
```

#### 6.1.2 内存泄漏风险

**问题**: Three.js 场景未正确清理可能导致 GPU 内存泄漏

**代码位置**: `ui/components/gaussian-splats.js:443-451`

**风险等级**: 中

**建议**:
```javascript
// 当前实现
dispose() {
  if (this._animFrame) cancelAnimationFrame(this._animFrame);
  this.renderer.dispose();
  // 缺少：geometry.dispose(), material.dispose()
}

// 建议补充
this.fieldPoints.geometry.dispose();
this.fieldPoints.material.dispose();
this.bodyBlob.geometry.dispose();
this.bodyBlob.material.dispose();
```

#### 6.1.3 XSS 风险

**问题**: 部分 DOM 操作使用 `innerHTML` 插入动态内容

**代码位置**: `ui/components/LiveDemoTab.js:147-326`

**风险等级**: 低（当前内容为静态模板）

#### 6.1.4 移动端电量消耗

**问题**: 持续 WebSocket 连接和 RSSI 扫描会快速消耗电量

**风险等级**: 中

### 6.2 边界限制

#### 6.2.1 并发连接限制

| 限制项 | 当前值 | 说明 |
|--------|--------|------|
| WebSocket 重连次数 | 20次 | `MAX_RECONNECT_ATTEMPTS = 20` |
| 重连延迟 | 指数退避 | 1s, 2s, 4s, 8s, 16s, 30s |
| 心跳间隔 | 30秒 | `heartbeatInterval = 30000` |
| 连接超时 | 10秒 | `connectionTimeout = 10000` |

#### 6.2.2 渲染性能边界

| 场景 | 最大帧率 | 瓶颈 |
|------|----------|------|
| Gaussian Splat (20x20) | 60 FPS | GPU 像素填充率 |
| Observatory (4人+特效) | 30 FPS | 粒子系统计算 |
| Pose Fusion (双模态) | 15 FPS | WASM 推理延迟 |

#### 6.2.3 数据量边界

```javascript
// 信号场数据量计算
const gridSize = 20;
const valuesCount = gridSize * gridSize; // 400 floats
const bytesPerFrame = 400 * 4; // 1.6 KB
const framesPerSecond = 10;
const bandwidthNeeded = 1.6 * 10; // 16 KB/s
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **引入 Service Worker 缓存**
   - 缓存静态资源（Three.js、WASM 模块）
   - 支持离线访问基础功能

2. **实现连接池管理**
   - 多 ESP32 节点连接负载均衡
   - 节点故障自动切换

3. **添加数据压缩**
   - 信号场数据使用量化压缩（Float32 → Uint8）
   - 预期节省 75% 带宽

#### 6.3.2 代码层面

1. **类型安全增强**
   - Web 端迁移到 TypeScript
   - 统一与移动端共享类型定义

2. **单元测试覆盖**
   - 当前测试覆盖率较低
   - 建议核心服务达到 80%+ 覆盖率

3. **性能优化**
   ```javascript
   // 建议：使用 OffscreenCanvas 进行 3D 渲染
   // 避免阻塞主线程
   const worker = new Worker('renderer-worker.js');
   const canvas = document.getElementById('sensing-canvas');
   const offscreen = canvas.transferControlToOffscreen();
   worker.postMessage({ canvas: offscreen }, [offscreen]);
   ```

#### 6.3.3 用户体验

1. **添加连接质量指示器**
   - 延迟、抖动、丢包率可视化

2. **实现智能降级**
   - 根据设备性能自动调整渲染质量
   - 低端设备禁用粒子效果

3. **增加手势支持**
   - 移动端 3D 场景支持手势旋转/缩放

---

## 7. 附录：文件索引

### 7.1 Web 核心文件

```
ui/
├── app.js                          # 应用入口
├── start-ui.sh                     # 启动脚本
├── index.html                      # 主页面
├── style.css                       # 全局样式
├── config/
│   └── api.config.js               # API 配置
├── components/
│   ├── TabManager.js               # 标签管理
│   ├── DashboardTab.js             # 仪表盘
│   ├── LiveDemoTab.js              # 实时演示
│   ├── SensingTab.js               # 感应可视化
│   ├── gaussian-splats.js          # 3D 渲染器
│   └── PoseDetectionCanvas.js      # 姿态画布
├── services/
│   ├── api.service.js              # HTTP 服务
│   ├── websocket.service.js        # WebSocket 服务
│   ├── sensing.service.js          # 感应服务
│   ├── pose.service.js             # 姿态服务
│   └── health.service.js           # 健康服务
├── utils/
│   ├── backend-detector.js         # 后端探测
│   └── mock-server.js              # 模拟服务器
└── tests/
    └── test-runner.js              # 测试运行器
```

### 7.2 移动端文件

```
ui/mobile/
├── App.tsx                         # 应用入口
├── package.json                    # 依赖配置
├── src/
│   ├── services/
│   │   ├── api.service.ts          # API 服务
│   │   ├── ws.service.ts           # WebSocket 服务
│   │   ├── simulation.service.ts   # 模拟服务
│   │   └── rssi.service.ts         # RSSI 扫描
│   ├── stores/
│   │   ├── poseStore.ts            # 姿态状态
│   │   ├── settingsStore.ts        # 设置状态
│   │   └── matStore.ts             # MAT 状态
│   ├── screens/
│   │   ├── LiveScreen/             # 实时屏幕
│   │   ├── VitalsScreen/           # 生命体征
│   │   ├── ZonesScreen/            # 区域屏幕
│   │   ├── MATScreen/              # MAT 屏幕
│   │   └── SettingsScreen/         # 设置屏幕
│   ├── components/                 # 共享组件
│   ├── hooks/                      # 自定义 Hooks
│   ├── types/                      # TypeScript 类型
│   └── constants/                  # 常量定义
```

### 7.3 3D 观测站文件

```
ui/observatory/
├── observatory.html                # 页面
└── js/
    ├── main.js                     # 主场景
    ├── figure-pool.js              # 人物模型池
    ├── pose-system.js              # 姿态系统
    ├── scenario-props.js           # 场景道具
    ├── hud-controller.js           # HUD 控制
    ├── nebula-background.js        # 星云背景
    └── post-processing.js          # 后处理
```

### 7.4 姿态融合文件

```
ui/pose-fusion/
├── pose-fusion.html                # 页面
├── build.sh                        # 构建脚本
└── js/
    ├── main.js                     # 主逻辑
    ├── video-capture.js            # 视频捕获
    ├── csi-simulator.js            # CSI 模拟
    ├── cnn-embedder.js             # CNN 嵌入
    ├── fusion-engine.js            # 融合引擎
    ├── pose-decoder.js             # 姿态解码
    └── canvas-renderer.js          # 画布渲染
└── pkg/
    ├── ruvector-attention/         # WASM 模块
    └── ruvector_cnn_wasm/          # CNN WASM
```

---

**文档结束**
