# LiveScreen 深度研究文档

> 研究范围：`ui/mobile/src/screens/LiveScreen/*`
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 业务场景

LiveScreen 是 WiFi-DensePose 移动应用的**核心实时可视化屏幕**，承担以下业务使命：

- **实时人体姿态可视化**：通过 3D 高斯溅射 (Gaussian Splat) 渲染技术，将 WiFi CSI (Channel State Information) 信号转换为可视化的人体姿态
- **多模式感知展示**：支持 LIVE(实时)、SIM(模拟)、RSSI(信号强度) 三种工作模式的视觉区分
- **生命体征监控**：集成心率、呼吸频率等生命体征数据的可视化展示
- **信号场强可视化**：展示 20x20 网格的信号场分布热力图

### 1.2 架构定位

```
导航层级: MainTabs → Live (Tab图标: wifi)
          ├── LiveScreen (容器/控制器)
          ├── LiveHUD (HUD 覆盖层)
          ├── GaussianSplatWebView (原生WebView渲染器)
          └── GaussianSplatWebViewWeb (Web端渲染器)
```

LiveScreen 位于应用导航的**首个 Tab 位置**，是用户打开应用后的默认主界面。

### 1.3 核心职责

| 职责 | 说明 |
|------|------|
| 数据流管理 | 通过 `usePoseStream` Hook 订阅 WebSocket 感知数据流 |
| 渲染器管理 | 平台适配：Web 端直接使用 Three.js，原生端使用 WebView 桥接 |
| 状态管理 | 管理 ready/fps/error/viewerKey 等 UI 状态 |
| 错误恢复 | 提供错误边界和重试机制 |
| HUD 展示 | 叠加显示连接状态、FPS、RSSI、置信度、人数等信息 |

---

## 2. 功能点目的

### 2.1 功能清单

| 功能点 | 目的 | 用户价值 |
|--------|------|----------|
| **3D 人体姿态渲染** | 将 CSI 特征转换为 17 关节点 COCO 骨架模型 | 直观理解 WiFi 感知到的人体姿态 |
| **多人支持 (MAX_PERSONS=3)** | 同时渲染最多 3 个人的姿态 | 支持多目标场景监控 |
| **呼吸动画** | 根据 breathing_band_power 驱动胸部起伏 | 可视化微动特征 |
| **心跳动画** | 根据 hr_proxy_bpm 驱动胸部光环脉动 | 可视化心率特征 |
| **运动状态动画** | 根据 motion_level 驱动肢体摆动 | 区分静止/活动状态 |
| **信号场热力图** | 20x20 网格颜色映射 signal_field.values | 理解信号空间分布 |
| **ESP32 节点标记** | 3D 空间中标记感知节点位置 | 空间定位参考 |
| **WiFi 脉冲环** | 同心圆扩散动画表示信号传播 | 增强科技感 |
| **FPS 监控** | 实时显示渲染帧率 | 性能透明度 |
| **模式切换** | LIVE/SIM/RSSI 模式视觉区分 | 明确当前数据来源 |

### 2.2 模式定义

```typescript
type LiveMode = 'LIVE' | 'SIM' | 'RSSI';

const getMode = (
  status: ConnectionStatus,
  isSimulated: boolean,
  frame: SensingFrame | null,
): LiveMode => {
  if (isSimulated || frame?.source === 'simulated') return 'SIM';
  if (status === 'connected') return 'LIVE';
  return 'RSSI';
};
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 数据流流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   ws.service    │────▶│   usePoseStream  │────▶│    LiveScreen   │
│  (WebSocket)    │     │   (Zustand订阅)   │     │  (React组件)    │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                           ┌──────────────────────────────┼──────────────┐
                           │                              │              │
                           ▼                              ▼              ▼
                    ┌─────────────┐              ┌──────────────┐  ┌─────────────┐
                    │   LiveHUD   │              │WebLiveViewer │  │NativeViewer │
                    │  (HUD覆盖层) │              │  (Web平台)   │  │ (原生平台)   │
                    └─────────────┘              └──────┬───────┘  └──────┬──────┘
                                                        │                 │
                                                        ▼                 ▼
                                              ┌─────────────────┐  ┌─────────────────┐
                                              │GaussianSplatWeb │  │GaussianSplatWeb │
                                              │   ViewWeb.tsx   │  │   View.tsx      │
                                              │  (Three.js直接)  │  │ (WebView桥接)   │
                                              └─────────────────┘  └─────────────────┘
                                                        │                 │
                                                        ▼                 ▼
                                              ┌─────────────────┐  ┌─────────────────┐
                                              │   Three.js CDN  │  │ gaussian-splats │
                                              │   (r165)        │  │    .html        │
                                              └─────────────────┘  └─────────────────┘
```

#### 3.1.2 渲染器初始化流程

**Web 平台 (`GaussianSplatWebViewWeb.tsx`)：**
1. `useEffect` 挂载时初始化 Three.js 场景
2. 创建 Renderer、Scene、Camera、Lights
3. 创建 20x20 信号场 InstancedMesh
4. 创建 8 个 ESP32 节点标记
5. 创建最多 3 个人体 BodyGroup
6. 创建心跳环、呼吸环、WiFi 脉冲环
7. 创建粒子系统和 HUD Canvas
8. 启动 `requestAnimationFrame` 动画循环
9. 通过 `onReady` 回调通知父组件

**原生平台 (`GaussianSplatWebView.tsx`)：**
1. 动态导入 `react-native-webview`
2. 加载 `gaussian-splats.html` 作为 WebView source
3. HTML 内嵌 Three.js (CDN) 和自定义渲染逻辑
4. 通过 `window.ReactNativeWebView.postMessage` 双向通信

#### 3.1.3 帧更新流程

```typescript
// LiveScreen 中帧数据流向
const { lastFrame, connectionStatus, isSimulated } = usePoseStream();

// 1. 帧数据传递给 Viewer
<WebLiveViewer frame={lastFrame} onReady={handleReady} onFps={handleFps} />

// 2. Web Viewer 中通过 ref 更新
frameRef.current = frame; // 动画循环中读取

// 3. 动画循环中解析帧数据
const fr = frameRef.current;
const pres = fr?.classification?.presence ?? false;
const mot = fr?.classification?.motion_level ?? 'absent';
const conf = fr?.classification?.confidence ?? 0;
const mPow = fr?.features?.motion_band_power ?? 0;
const bPow = fr?.features?.breathing_band_power ?? 0;
const rssi = fr?.features?.mean_rssi ?? -80;

// 4. 驱动 3D 模型动画
// - 呼吸：胸部缩放 + 呼吸环动画
// - 心跳：胸部光环脉动
// - 运动：肢体摆动 + 关节点位置插值
// - 信号场：网格颜色更新
```

### 3.2 数据结构

#### 3.2.1 SensingFrame (核心数据帧)

```typescript
// src/types/sensing.ts
interface SensingFrame {
  type?: string;              // 'sensing_update'
  timestamp?: number;         // Unix 时间戳
  source?: string;            // 'live' | 'simulated'
  tick?: number;              // 帧序号
  nodes: SensingNode[];       // ESP32 节点数据
  features: FeatureSet;       // CSI 特征集
  classification: Classification;  // 分类结果
  signal_field: SignalField;  // 信号场数据
  vital_signs?: VitalsData;   // 生命体征
  estimated_persons?: number; // 估计人数 (1-3)
}

interface FeatureSet {
  mean_rssi: number;          // 平均信号强度 (dBm)
  variance: number;           // 方差
  motion_band_power: number;  // 运动频带功率
  breathing_band_power: number;  // 呼吸频带功率
  spectral_entropy: number;   // 谱熵
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;          // 是否有人
  confidence: number;         // 置信度 (0-1)
}
```

#### 3.2.2 BodyGroup (3D 人体模型)

```typescript
// GaussianSplatWebViewWeb.tsx
interface BodyGroup {
  head: THREE.Mesh;           // 头部球体
  headGlow: THREE.Mesh;       // 头部光晕
  eyeL, eyeR: THREE.Mesh;     // 眼睛
  pupilL, pupilR: THREE.Mesh; // 瞳孔
  neck: THREE.Mesh;           // 颈部
  torso: THREE.Mesh;          // 躯干
  torsoGlow: THREE.Mesh;      // 躯干光晕
  handL, handR: THREE.Mesh;   // 手
  footL, footR: THREE.Mesh;   // 脚
  limbs: THREE.Mesh[];        // 肢体胶囊 (12个)
  limbGlows: THREE.Mesh[];    // 肢体光晕
  jDots: THREE.Mesh[];        // 关节点 (17个)
  skelLines: { line: THREE.Line; a: number; b: number }[];  // 骨架线
  smoothKps: THREE.Vector3[]; // 平滑后的关键点
  targetKps: THREE.Vector3[]; // 目标关键点
  fadeIn: number;             // 淡入因子 (0-1)
  allMeshes: THREE.Object3D[]; // 所有网格引用
}
```

#### 3.2.3 COCO 17 关节点定义

```typescript
// 索引: 关节名称
const COCO_KEYPOINTS = [
  0: 'nose',           1: 'left_eye',      2: 'right_eye',
  3: 'left_ear',       4: 'right_ear',     5: 'left_shoulder',
  6: 'right_shoulder', 7: 'left_elbow',    8: 'right_elbow',
  9: 'left_wrist',    10: 'right_wrist',  11: 'left_hip',
  12: 'right_hip',    13: 'left_knee',    14: 'right_knee',
  15: 'left_ankle',   16: 'right_ankle',
];

// 骨骼连接定义 (用于骨架线渲染)
const BONES: [number, number][] = [
  [0,1],[0,2],[1,3],[2,4],[5,6],[5,7],[7,9],[6,8],[8,10],
  [5,11],[6,12],[11,12],[11,13],[13,15],[12,14],[14,16],
];

// 基准姿态 (站立姿势，单位: 米，Y轴向上)
const BASE_POSE: [number, number, number][] = [
  [0.00, 1.72, 0.04],   // 0 nose
  [-0.03, 1.76, 0.05],  // 1 left eye
  // ... 共17个点
];
```

### 3.3 协议与通信

#### 3.3.1 WebSocket 协议

```typescript
// 连接端点: ws://<host>/ws/sensing
// 消息格式: JSON (SensingFrame)

// 重连策略 (src/constants/websocket.ts)
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]; // 指数退避
const MAX_RECONNECT_ATTEMPTS = 10;
```

#### 3.3.2 WebView 桥接协议 (原生平台)

```typescript
// Native → WebView (通过 injectJavaScript)
interface FrameUpdateMessage {
  type: 'FRAME_UPDATE';
  payload: SensingFrame;
}

interface ResizeMessage {
  type: 'RESIZE';
  payload: { width: number; height: number };
}

interface DisposeMessage {
  type: 'DISPOSE';
}

// WebView → Native (通过 onMessage)
interface BridgeMessage {
  type: 'READY' | 'FPS_TICK' | 'ERROR';
  payload?: {
    fps?: number;
    message?: string;
  };
}
```

#### 3.3.3 JavaScript 注入格式

```typescript
// useGaussianBridge.ts
const toJsonScript = (message: unknown): string => {
  const serialized = JSON.stringify(message);
  return `window.dispatchEvent(new MessageEvent('message', { data: ${JSON.stringify(serialized)} })); true;`;
};

// 实际注入的 JS 代码示例:
// window.dispatchEvent(new MessageEvent('message', { data: "{\"type\":\"FRAME_UPDATE\",...}" })); true;
```

### 3.4 关键算法

#### 3.4.1 平滑插值 (Lerp)

```typescript
function lerp3(out: THREE.Vector3, target: THREE.Vector3, alpha: number) {
  out.x += (target.x - out.x) * alpha;
  out.y += (target.y - out.y) * alpha;
  out.z += (target.z - out.z) * alpha;
}

// 使用: lerp3(body.smoothKps[i], body.targetKps[i], 0.04);
// alpha=0.04 表示每帧向目标位置移动 4%
```

#### 3.4.2 呼吸动画算法

```typescript
const bFreq = 0.25 + bPow * 0.5;  // 呼吸频率 (0.25-0.75 Hz)
const bAmp = 0.004 + bPow * 0.008; // 呼吸幅度
const bPhase = Math.sin(t * bFreq * Math.PI * 2 + phOff);

// 上半身关节点受呼吸影响
if (i >= 5 && i <= 10) ay += bPhase * bAmp;  // 肩膀到手腕
if (i <= 4) ay += bPhase * bAmp * 0.3;       // 头部
```

#### 3.4.3 心跳动画算法

```typescript
const hrBpm = Number(vs?.hr_proxy_bpm ?? vs?.heart_rate_bpm ?? 0);
const bp = (t * (hrBpm / 60) * Math.PI * 2) % (Math.PI * 2);
const beat = Math.pow(Math.max(0, Math.sin(bp)), 10);  // 尖锐的脉冲
hrMat.opacity = beat * 0.5 * bodies[0].fadeIn;
hrRing.scale.setScalar(1 + beat * 0.12);
```

#### 3.4.4 运动动画算法

```typescript
if (mot === 'active') {
  const ws = 1.8 + mPow * 2;    // 摆动速度
  const wa = 0.03 + mPow * 0.06; // 摆动幅度
  const ph = t * ws + phOff;
  
  // 膝盖弯曲
  if (i === 13) { az += Math.sin(ph) * wa * 0.7; ay -= Math.abs(Math.sin(ph)) * 0.015; }
  if (i === 14) { az += Math.sin(ph + Math.PI) * wa * 0.7; ay -= Math.abs(Math.sin(ph + Math.PI)) * 0.015; }
  
  // 脚踝摆动
  if (i === 15) az += Math.sin(ph - 0.2) * wa * 0.8;
  if (i === 16) az += Math.sin(ph + Math.PI - 0.2) * wa * 0.8;
  
  // 手肘/手腕摆动
  if (i === 7) az += Math.sin(ph + Math.PI) * wa * 0.35;
  if (i === 8) az += Math.sin(ph) * wa * 0.35;
  if (i === 9) az += Math.sin(ph + Math.PI) * wa * 0.45;
  if (i === 10) az += Math.sin(ph) * wa * 0.45;
}
```

#### 3.4.5 信号场颜色映射

```typescript
// 值范围 0-1 映射到颜色渐变
if (v < 0.25) hc.setRGB(0.03, 0.05 + v * 1.8, 0.08 + v * 1.8);      // 深蓝
else if (v < 0.5) hc.setRGB(0.03, 0.2 + (v - 0.25) * 2.4, 0.5 - (v - 0.25) * 1.2); // 青
else if (v < 0.75) hc.setRGB((v - 0.5) * 4, 0.7 + (v - 0.5) * 0.6, 0.1); // 黄
else hc.setRGB(1, 1 - (v - 0.75) * 3, 0.05);  // 红
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
ui/mobile/src/screens/LiveScreen/
├── index.tsx                    # 主入口，平台适配分发
├── LiveHUD.tsx                  # HUD 覆盖层组件
├── useGaussianBridge.ts         # WebView 桥接 Hook
├── GaussianSplatWebView.tsx     # 原生 WebView 渲染器
└── GaussianSplatWebView.web.tsx # Web 端 Three.js 渲染器

依赖文件:
├── src/hooks/usePoseStream.ts   # 数据流订阅 Hook
├── src/stores/poseStore.ts      # Zustand 状态管理
├── src/services/ws.service.ts   # WebSocket 服务
├── src/services/simulation.service.ts  # 模拟数据生成
├── src/types/sensing.ts         # 类型定义
├── src/assets/webview/gaussian-splats.html  # WebView HTML 内容
```

### 4.2 关键代码路径

#### 4.2.1 数据入口

```
入口: src/services/ws.service.ts:47 (socket.onmessage)
  ↓
解析: JSON.parse(raw) as SensingFrame
  ↓
分发: listeners.forEach(listener => listener(frame))
  ↓
订阅: src/hooks/usePoseStream.ts:19 (wsService.subscribe)
  ↓
状态: src/stores/poseStore.ts:34 (handleFrame)
  ↓
消费: src/screens/LiveScreen/index.tsx:80 (usePoseStream)
```

#### 4.2.2 渲染路径 (Web)

```
入口: GaussianSplatWebViewWeb.tsx:277 (GaussianSplatWebViewWeb)
  ↓
初始化: useEffect (line 298)
  ├── 创建 Renderer (line 306)
  ├── 创建 Scene/Camera (line 316-322)
  ├── 创建 Lights (line 325-340)
  ├── 创建 Ground/Grid (line 343-348)
  ├── 创建 Signal Field (line 351-365)
  ├── 创建 ESP32 Nodes (line 368-373)
  ├── 创建 Body Groups (line 376-378)
  ├── 创建 Heart/Breathing Rings (line 381-390)
  └── 启动动画循环: animate() (line 447)
  ↓
帧更新: animate() 中读取 frameRef.current
  ├── 更新 Camera (line 453-455)
  ├── 解析帧数据 (line 457-462)
  ├── 更新 Body Groups (line 473-610)
  ├── 更新 Heart Ring (line 612-626)
  ├── 更新 Breathing Rings (line 629-640)
  ├── 更新 WiFi Rings (line 643-647)
  ├── 更新 ESP32 Nodes (line 650-658)
  ├── 更新 Signal Field (line 661-673)
  └── 渲染: renderer.render() (line 716)
```

#### 4.2.3 渲染路径 (Native)

```
入口: GaussianSplatWebView.tsx:13 (GaussianSplatWebView)
  ↓
WebView: react-native-webview
  ↓
HTML: src/assets/webview/gaussian-splats.html
  ↓
JS: GaussianSplatRenderer 类 (line 121)
  ├── 初始化场景 (constructor line 123)
  ├── 创建 Room (line 191)
  ├── 创建 Field Splats (line 208)
  ├── 创建 Node Markers (line 250)
  ├── 创建 Body Blob (line 266)
  └── 启动动画 (line 397)
  ↓
消息处理: routeMessage (line 461)
  ├── FRAME_UPDATE → renderer.update() (line 481)
  ├── RESIZE → renderer.resize() (line 500)
  └── DISPOSE → renderer.dispose() (line 521)
```

### 4.3 配置参数

```typescript
// src/constants/simulation.ts
SIMULATION_TICK_INTERVAL_MS = 500;  // 模拟数据间隔
SIMULATION_GRID_SIZE = 20;           // 信号场网格大小
RSSI_BASE_DBM = -45;                 // 基准信号强度
VARIANCE_BASE = 1.5;                 // 基准方差
MOTION_BAND_MIN = 0.05;              // 运动频带最小值
BREATHING_BAND_MIN = 0.03;           // 呼吸频带最小值

// LiveScreen 渲染参数
MAX_PERSONS = 3;                     // 最大支持人数
personSpacing = 0.9;                 // 多人间距 (米)
lerpA = 0.04;                        // 平滑插值系数
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| react-native-webview | ^13.x | 原生平台 3D 渲染容器 |
| three | ^0.165.0 | Web 端 3D 渲染引擎 |
| react-native-reanimated | ^3.x | HUD 动画效果 |
| zustand | ^4.x | 全局状态管理 |
| @expo/vector-icons | latest | Tab 图标 |

### 5.2 CDN 依赖 (WebView HTML)

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r165/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.165.0/examples/js/controls/OrbitControls.js"></script>
```

### 5.3 内部模块依赖图

```
LiveScreen/index.tsx
├── @/components/ErrorBoundary
├── @/components/LoadingSpinner
├── @/components/ThemedText
├── @/components/ThemedView
├── @/hooks/usePoseStream ───────┐
├── @/theme (colors, spacing)    │
├── @/types/sensing              │
├── ./LiveHUD ──────────────────┤
├── ./GaussianSplatWebView      │
└── ./GaussianSplatWebView.web  │
                                │
usePoseStream.ts ◄──────────────┤
├── @/services/ws.service ──────┤
├── @/stores/poseStore ◄────────┤
└── @/stores/settingsStore      │
                                │
ws.service.ts ◄─────────────────┤
├── @/constants/simulation      │
├── @/constants/websocket       │
├── @/stores/poseStore          │
└── @/services/simulation.service

LiveHUD.tsx
├── @/components/StatusDot
├── @/components/ModeBadge
├── @/utils/formatters
└── react-native-reanimated
```

### 5.4 服务接口

#### 5.4.1 WebSocket 服务

```typescript
// src/services/ws.service.ts
class WsService {
  connect(url: string): void;
  disconnect(): void;
  subscribe(listener: FrameListener): () => void;
  getStatus(): ConnectionStatus;
}
export const wsService = new WsService();
```

#### 5.4.2 Pose Store

```typescript
// src/stores/poseStore.ts
interface PoseState {
  connectionStatus: ConnectionStatus;
  isSimulated: boolean;
  lastFrame: SensingFrame | null;
  rssiHistory: number[];
  handleFrame: (frame: SensingFrame) => void;
  setConnectionStatus: (status: ConnectionStatus) => void;
  reset: () => void;
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **WebView CDN 依赖** | 高 | gaussian-splats.html 依赖 CDN 加载 Three.js，网络不可用时渲染失败 | 内联 Three.js 或添加离线缓存 |
| **内存泄漏** | 中 | 动画循环和 Three.js 对象未正确清理可能导致内存泄漏 | 确保 dispose() 被调用，清理 geometry/material |
| **多人性能** | 中 | MAX_PERSONS=3 时，每帧需更新 3x(17关节点+12肢体+17关节点) | 使用 InstancedMesh 优化，LOD 降级 |
| **帧率不稳定** | 低 | 复杂场景下 FPS 可能低于 30 | 动态调整粒子数量、阴影质量 |
| **桥接消息丢失** | 中 | WebView 桥接在快速切换时可能丢失消息 | 添加消息队列和确认机制 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| `frame === null` | 显示 "Loading live renderer" |
| `connectionStatus === 'disconnected'` | StatusDot 红色，模式显示 RSSI |
| `isSimulated === true` | 模式显示 SIM，StatusDot 橙色 |
| `presence === false` | 人体模型淡出 (fadeIn → 0) |
| `estimated_persons > MAX_PERSONS` | 截断到 3 人 |
| `fps === 0` | HUD 不显示 FPS |
| WebView 加载失败 | 显示错误边界，提供 Retry 按钮 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **InstancedMesh 优化人体渲染**
   - 当前：每肢体一个 Mesh (12 Mesh/person × 3 = 36 Mesh)
   - 建议：使用 InstancedMesh 合并相同几何体的渲染

2. **LOD (Level of Detail) 系统**
   ```typescript
   // 根据距离/性能动态调整细节
   if (fps < 30) {
     // 减少粒子数量
     // 降低阴影质量
     // 简化人体模型 (减少关节点)
   }
   ```

3. **Web Worker 卸载计算**
   - 将骨骼动画计算移至 Web Worker
   - 主线程仅负责渲染

#### 6.3.2 可靠性改进

1. **离线资源缓存**
   ```typescript
   // 使用 expo-asset 或 react-native-fs 缓存 Three.js
   const THREE_JS_BUNDLE = Asset.fromModule(require('./three.min.js')).uri;
   ```

2. **消息队列机制**
   ```typescript
   // useGaussianBridge.ts 增强
   const pendingMessages: unknown[] = [];
   const flushPending = () => {
     if (isReady) {
       pendingMessages.forEach(send);
       pendingMessages.length = 0;
     }
   };
   ```

3. **连接状态可视化增强**
   - 添加重连倒计时显示
   - 显示当前连接的服务器地址

#### 6.3.3 功能扩展

1. **手势交互**
   - 双指缩放调整视角
   - 长按暂停/恢复动画
   - 双击切换视角 (正面/侧面/俯视)

2. **历史轨迹**
   - 显示人体移动轨迹
   - 热力图叠加历史信号分布

3. **多房间支持**
   - 切换不同 ESP32 节点组
   - 房间布局配置

#### 6.3.4 代码质量

1. **类型安全**
   - gaussian-splats.html 中的 JS 添加 JSDoc 类型
   - 提取共享类型到独立包

2. **测试覆盖**
   - 当前测试仅验证组件渲染
   - 建议添加：
     - 桥接协议单元测试
     - 动画算法单元测试
     - WebView 集成测试 (使用 detox)

3. **错误处理细化**
   ```typescript
   // 区分错误类型
   type RenderError = 
     | { type: 'WEBVIEW_INIT_FAILED'; message: string }
     | { type: 'THREE_JS_LOAD_FAILED'; message: string }
     | { type: 'BRIDGE_TIMEOUT'; message: string }
     | { type: 'RENDER_LOOP_ERROR'; message: string };
   ```

---

## 7. 附录

### 7.1 文件引用速查

| 功能 | 文件路径 |
|------|----------|
| 主组件 | `ui/mobile/src/screens/LiveScreen/index.tsx` |
| HUD 组件 | `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` |
| WebView 桥接 | `ui/mobile/src/screens/LiveScreen/useGaussianBridge.ts` |
| 原生渲染器 | `ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.tsx` |
| Web 渲染器 | `ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.web.tsx` |
| WebView HTML | `ui/mobile/src/assets/webview/gaussian-splats.html` |
| 数据流 Hook | `ui/mobile/src/hooks/usePoseStream.ts` |
| WebSocket 服务 | `ui/mobile/src/services/ws.service.ts` |
| 状态管理 | `ui/mobile/src/stores/poseStore.ts` |
| 类型定义 | `ui/mobile/src/types/sensing.ts` |
| 单元测试 | `ui/mobile/src/__tests__/screens/LiveScreen.test.tsx` |

### 7.2 关键常量

```typescript
// 渲染参数
const MAX_PERSONS = 3;
const GS = 20;  // 信号场网格大小
const NP = 400; // 粒子数量

// 动画参数
const lerpA = 0.04;           // 平滑系数
const personSpacing = 0.9;    // 多人间距
const fadeInSpeed = 0.015;    // 淡入速度
const fadeOutSpeed = 0.008;   // 淡出速度

// 颜色 (DensePose 风格)
const DENSEPOSE_COLORS = {
  head: 0xf4a582, neck: 0xd6604d, torsoFront: 0x92c5de,
  torsoSide: 0x4393c3, pelvis: 0x2166ac, lUpperArm: 0xd73027,
  rUpperArm: 0xf46d43, lForearm: 0xfdae61, rForearm: 0xfee090,
  lHand: 0xffffbf, rHand: 0xffffbf, lThigh: 0xa6d96a,
  rThigh: 0x66bd63, lShin: 0x1a9850, rShin: 0x006837,
  lFoot: 0x762a83, rFoot: 0x9970ab,
};
```

---

*文档结束*
