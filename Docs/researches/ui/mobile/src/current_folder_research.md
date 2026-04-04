# ui/mobile/src 目录深度研究文档

**研究范围**: `/home/sansha/Github/RuView/ui/mobile/src`  
**研究日期**: 2026-04-05  
**执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 项目定位

`ui/mobile/src` 是 WiFi-DensePose 项目的移动端应用核心源码目录，基于 React Native + TypeScript 构建，支持 iOS、Android 和 Web 三端运行。该应用作为 WiFi 信号感知系统的移动客户端，用于实时可视化 WiFi CSI (Channel State Information) 数据、监测生命体征（呼吸、心率）、显示区域占用热力图以及管理灾难救援场景。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **实时数据流** | 通过 WebSocket 接收后端感知服务器的 CSI 数据帧 |
| **3D 可视化** | 集成 Gaussian Splatting 渲染器展示人体姿态估计 |
| **生命体征监测** | 解析 CSI 特征提取呼吸率、心率代理指标 |
| **区域管理** | 显示 20x20 网格占用热力图，支持手势交互 |
| **灾难救援 (MAT)** | Mass Casualty Triage 场景下的幸存者追踪与警报管理 |
| **WiFi 扫描** | Android 平台原生 WiFi RSSI 扫描（iOS/Web 使用模拟数据）|
| **离线模拟** | 连接失败时自动切换至本地数据模拟模式 |

### 1.3 技术栈

- **框架**: React Native 0.72+ with Expo
- **状态管理**: Zustand (轻量级状态库)
- **导航**: React Navigation (Bottom Tabs)
- **动画**: React Native Reanimated 3.x
- **手势**: React Native Gesture Handler
- **图表**: react-native-svg + 自定义 SVG 组件
- **持久化**: @react-native-async-storage/async-storage
- **网络**: axios (REST) + WebSocket (实时流)
- **原生模块**: react-native-webview, react-native-wifi-reborn (Android)

---

## 2. 功能点目的

### 2.1 五大功能屏幕

```
┌─────────────────────────────────────────────────────────────────┐
│  Live Screen (实时3D视图)                                        │
│  ├── GaussianSplatWebView: WebGL 3D 渲染器 (WebView 桥接)        │
│  ├── LiveHUD: 状态浮层 (RSSI/FPS/置信度/人数)                     │
│  └── 模式切换: LIVE → SIM → RSSI                                 │
├─────────────────────────────────────────────────────────────────┤
│  Vitals Screen (生命体征)                                        │
│  ├── BreathingGauge: 呼吸率仪表盘 (0-30 BPM)                     │
│  ├── HeartRateGauge: 心率代理仪表盘 (40-120 BPM)                 │
│  ├── SparklineChart: RSSI 历史曲线                              │
│  └── MetricCard: 方差/运动频带/呼吸频带/谱熵指标卡片              │
├─────────────────────────────────────────────────────────────────┤
│  Zones Screen (区域热力图)                                       │
│  ├── FloorPlanSvg: 可平移的 20x20 网格 SVG 热力图               │
│  ├── ZoneLegend: 颜色图例 (Quiet → Active)                      │
│  └── useOccupancyGrid: 人员位置检测 Hook                         │
├─────────────────────────────────────────────────────────────────┤
│  MAT Screen (灾难救援管理)                                       │
│  ├── MatWebView: 救援场景 WebView 仪表盘                         │
│  ├── SurvivorCounter: 幸存者计数器 (分诊状态统计)                │
│  ├── AlertList: 实时警报列表                                     │
│  └── useMatBridge: WebView 双向通信桥接                          │
├─────────────────────────────────────────────────────────────────┤
│  Settings Screen (设置)                                          │
│  ├── ServerUrlInput: 服务器地址配置 + 连通性测试                 │
│  ├── RssiToggle: WiFi 扫描开关 (Android only)                   │
│  └── ThemePicker: 主题切换 (light/dark/system)                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 核心服务

| 服务 | 文件 | 功能 |
|------|------|------|
| WebSocket 服务 | `services/ws.service.ts` | 管理 WS 连接、自动重连、模拟数据回退 |
| REST API 服务 | `services/api.service.ts` | Axios 封装、请求重试、错误标准化 |
| RSSI 扫描服务 | `services/rssi.service*.ts` | 平台特定 WiFi 扫描实现 |
| 模拟数据服务 | `services/simulation.service.ts` | 生成高斯分布模拟 CSI 数据 |

### 2.3 状态管理 (Zustand Stores)

```typescript
// poseStore - 感知数据状态
interface PoseState {
  connectionStatus: 'disconnected' | 'connecting' | 'connected' | 'simulated';
  lastFrame: SensingFrame | null;      // 最新数据帧
  rssiHistory: number[];               // 环形缓冲区 RSSI 历史
  features: FeatureSet | null;         // CSI 特征集
  classification: Classification | null; // 运动分类
  signalField: SignalField | null;     // 20x20 信号场
  messageCount: number;                // 接收帧计数
}

// matStore - 灾难救援状态
interface MatState {
  events: DisasterEvent[];
  zones: ScanZone[];
  survivors: Survivor[];
  alerts: Alert[];
  selectedEventId: string | null;
}

// settingsStore - 持久化设置
interface SettingsState {
  serverUrl: string;                   // 默认: http://localhost:3000
  rssiScanEnabled: boolean;
  theme: 'light' | 'dark' | 'system';
  alertSoundEnabled: boolean;
}
```

---

## 3. 具体技术实现

### 3.1 WebSocket 连接管理

**文件**: `services/ws.service.ts`

```typescript
class WsService {
  private ws: WebSocket | null = null;
  private reconnectAttempt = 0;
  private status: ConnectionStatus = 'disconnected';
  
  // 重连策略: 指数退避 [1s, 2s, 4s, 8s, 16s]
  private scheduleReconnect(): void {
    if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
      this.handleStatusChange('simulated');
      this.startSimulation();  // 回退到模拟模式
      return;
    }
    const delay = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
    this.reconnectTimer = setTimeout(() => this.connect(this.targetUrl), delay);
  }
}
```

**关键流程**:
1. `connect(url)` - 建立 WS 连接或启动模拟模式
2. `onmessage` - 解析 JSON 帧数据，广播给所有监听器
3. `onclose` - 非主动断开时触发重连
4. 重连 10 次失败后自动切换至模拟模式

### 3.2 模拟数据生成算法

**文件**: `services/simulation.service.ts`

```typescript
export function generateSimulatedData(timeMs = Date.now()): SensingFrame {
  const t = timeMs / 1000;
  
  // 正弦波生成各项特征
  const baseRssi = RSSI_BASE_DBM + Math.sin(t * 0.5) * RSSI_AMPLITUDE_DBM;
  const variance = VARIANCE_BASE + Math.sin(t * 0.1) * VARIANCE_AMPLITUDE;
  const motionBand = MOTION_BAND_MIN + Math.abs(Math.sin(t * 0.3)) * MOTION_BAND_AMPLITUDE;
  const breathingBand = BREATHING_BAND_MIN + Math.abs(Math.sin(t * 0.05)) * BREATHING_BAND_AMPLITUDE;
  
  // 20x20 信号场高斯分布
  const values: number[] = [];
  for (let z = 0; z < grid; z++) {
    for (let x = 0; x < grid; x++) {
      let value = gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
      value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);
      values.push(clamp(value, 0, 1));
    }
  }
  
  return {
    type: 'sensing_update',
    timestamp: timeMs,
    source: 'simulated',
    nodes: [{ node_id: 1, rssi_dbm: baseRssi, position: [2, 0, 1.5], ... }],
    features: { mean_rssi: baseRssi, variance, motion_band_power: motionBand, ... },
    classification: { motion_level: isActive ? 'active' : 'present_still', presence: isPresent, confidence },
    signal_field: { grid_size: [20, 1, 20], values },
    vital_signs: { breathing_bpm: breathingBpm, hr_proxy_bpm: hrProxy, confidence },
    estimated_persons: isPresent ? 1 : 0,
  };
}
```

### 3.3 平台特定 RSSI 扫描

**文件**: `services/rssi.service.ts` (入口) + `.android.ts` / `.ios.ts` / `.web.ts`

```typescript
// rssi.service.ts - 平台分发入口
function getPlatformService(): RssiService {
  if (Platform.OS === 'android') {
    return require('./rssi.service.android').rssiService;
  } else if (Platform.OS === 'ios') {
    return require('./rssi.service.ios').rssiService;
  } else {
    return require('./rssi.service.web').rssiService;
  }
}

// rssi.service.android.ts - 真实扫描
class AndroidRssiService implements RssiService {
  private async scanOnce(): Promise<void> {
    const results = await WifiManager.loadWifiList();
    const mapped = results.map(item => ({
      ssid: item.SSID || '',
      bssid: item.BSSID,
      level: item.level ?? item.levelDbm ?? -100,
    }));
    this.broadcast(mapped.filter(n => n.ssid.length > 0));
  }
}

// rssi.service.ios.ts / .web.ts - 模拟数据
class IosRssiService implements RssiService {
  startScanning(intervalMs: number): void {
    console.warn('iOS RSSI scanning not available; returning synthetic network data.');
    this.broadcast([{ ssid: 'WiFi-DensePose', bssid: undefined, level: -60 }]);
  }
}
```

### 3.4 热力图渲染实现

**文件**: `screens/ZonesScreen/FloorPlanSvg.tsx`

```typescript
const GRID_SIZE = 20;
const CELL_COUNT = GRID_SIZE * GRID_SIZE;

// 颜色映射: 0.0 (蓝) → 0.5 (绿) → 1.0 (红)
const colorToRgba = (value: number): string => {
  const [r, g, b] = valueToColor(clamp01(value));
  return `rgba(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)}, 1)`;
};

// 手势平移支持
const panGesture = Gesture.Pan()
  .onStart(() => { panStartX.value = translateX.value; })
  .onUpdate((event) => { translateX.value = panStartX.value + event.translationX; })
  .onEnd(() => { panStartX.value = translateX.value; });

// 动画插值 (500ms 过渡)
useEffect(() => {
  previousValues.value = values.value;
  targetValues.value = next;
  progress.value = 0;
  progress.value = withTiming(1, { duration: 500 });
}, [normalizedValues]);
```

### 3.5 WebView 桥接协议

**MAT 屏幕桥接** (`screens/MATScreen/useMatBridge.ts`):

```typescript
type MatBridgeMessageType = 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE';
type MatIncomingType = 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED';

// 消息队列机制 (WebView 未就绪时缓存消息)
const sendMessage = useCallback((message: MatOutgoingMessage) => {
  const payload = JSON.stringify(message);
  if (isReadyRef.current && webViewRef.current) {
    webViewRef.current.postMessage(payload);
    return;
  }
  queuedMessages.current.push(payload);  // 入队
}, []);

const flush = useCallback(() => {
  while (queuedMessages.current.length > 0) {
    const payload = queuedMessages.current.shift();
    webViewRef.current?.postMessage(payload);
  }
}, []);
```

**Live 屏幕桥接** (`screens/LiveScreen/useGaussianBridge.ts`):

```typescript
// 通过 injectJavaScript 向 WebView 发送数据
const toJsonScript = (message: unknown): string => {
  const serialized = JSON.stringify(message);
  return `window.dispatchEvent(new MessageEvent('message', { data: ${JSON.stringify(serialized)} })); true;`;
};

webView.injectJavaScript(toJsonScript({ type: 'FRAME_UPDATE', payload: frame }));
```

### 3.6 环形缓冲区实现

**文件**: `utils/ringBuffer.ts`

```typescript
export class RingBuffer<T> {
  private readonly capacity: number;
  private readonly values: T[] = [];

  push(v: T): void {
    this.values.push(v);
    if (this.values.length > this.capacity) {
      this.values.shift();  // O(n) 移除最旧元素
    }
  }

  toArray(): T[] {
    return [...this.values];  // 返回副本
  }

  get max(): T | null {
    return this.values.reduce((acc, value) => 
      this.compare!(value, acc) > 0 ? value : acc, this.values[0]
    );
  }
}
```

**使用场景**: `poseStore.ts` 中存储最近 60 个 RSSI 值用于历史曲线显示

---

## 4. 关键代码路径与文件引用

### 4.1 数据流完整路径

```
Backend (Rust/Python)
    │
    ▼ WebSocket /ws/sensing
services/ws.service.ts
    │
    ├──► usePoseStream.ts (Hook 订阅)
    │         │
    │         ▼
    │    stores/poseStore.ts (Zustand 状态)
    │         │
    │         ├──► LiveScreen/index.tsx (3D 渲染)
    │         ├──► VitalsScreen/index.tsx (仪表盘)
    │         └──► ZonesScreen/index.tsx (热力图)
    │
    └──► 连接失败 → simulation.service.ts (模拟数据)
```

### 4.2 关键文件索引

| 类别 | 文件路径 | 职责 |
|------|----------|------|
| **入口** | `navigation/MainTabs.tsx` | 底部导航配置、懒加载屏幕 |
| **入口** | `navigation/RootNavigator.tsx` | 根导航器 (当前仅包裹 MainTabs) |
| **服务** | `services/ws.service.ts` | WebSocket 连接、重连、模拟回退 |
| **服务** | `services/api.service.ts` | REST API、Axios 配置 |
| **服务** | `services/rssi.service.ts` | RSSI 扫描平台抽象 |
| **服务** | `services/simulation.service.ts` | 模拟 CSI 数据生成 |
| **状态** | `stores/poseStore.ts` | 感知数据全局状态 |
| **状态** | `stores/matStore.ts` | MAT 救援场景状态 |
| **状态** | `stores/settingsStore.ts` | 用户设置持久化 |
| **Hook** | `hooks/usePoseStream.ts` | WebSocket 订阅封装 |
| **Hook** | `hooks/useRssiScanner.ts` | RSSI 扫描开关控制 |
| **Hook** | `hooks/useServerReachability.ts` | 服务器可达性检测 |
| **屏幕** | `screens/LiveScreen/index.tsx` | 实时 3D 视图主屏幕 |
| **屏幕** | `screens/VitalsScreen/index.tsx` | 生命体征仪表盘 |
| **屏幕** | `screens/ZonesScreen/index.tsx` | 区域热力图 |
| **屏幕** | `screens/MATScreen/index.tsx` | 灾难救援管理 |
| **屏幕** | `screens/SettingsScreen/index.tsx` | 应用设置 |
| **组件** | `components/ConnectionBanner.tsx` | 连接状态横幅 |
| **组件** | `components/GaugeArc.tsx` | 弧形仪表盘 (SVG) |
| **组件** | `components/OccupancyGrid.tsx` | 20x20 网格热力图 |
| **组件** | `components/SparklineChart.tsx` | 迷你趋势图 |
| **工具** | `utils/ringBuffer.ts` | 环形缓冲区 |
| **工具** | `utils/colorMap.ts` | 数值到 RGB 颜色映射 |
| **工具** | `utils/formatters.ts` | 数值格式化 (RSSI/BPM/置信度) |
| **工具** | `utils/urlValidator.ts` | URL 格式验证 |
| **常量** | `constants/api.ts` | API 端点路径 |
| **常量** | `constants/websocket.ts` | WS 路径、重连延迟配置 |
| **常量** | `constants/simulation.ts` | 模拟数据参数 |
| **类型** | `types/sensing.ts` | CSI 数据帧类型定义 |
| **类型** | `types/api.ts` | API 响应类型定义 |
| **类型** | `types/mat.ts` | MAT 场景类型定义 |
| **主题** | `theme/ThemeContext.tsx` | 主题上下文、明暗切换 |
| **主题** | `theme/colors.ts` | 颜色常量 |
| **测试** | `__tests__/test-utils.tsx` | 测试工具函数 |

### 4.3 API 端点映射

```typescript
// constants/api.ts
const API_POSE_STATUS_PATH = '/api/v1/pose/status';     // GET 服务健康状态
const API_POSE_FRAMES_PATH = '/api/v1/pose/frames';     // GET 历史帧数据
const API_POSE_ZONES_PATH = '/api/v1/pose/zones';       // GET 区域配置
const API_MAT_EVENTS_PATH = '/api/v1/mat/events';       // GET/POST MAT 事件

// constants/websocket.ts
const WS_PATH = '/api/v1/stream/pose';                  // WebSocket 实时流
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

```json
{
  "核心框架": [
    "react", "react-native", "expo",
    "@react-navigation/native", "@react-navigation/bottom-tabs"
  ],
  "状态与存储": [
    "zustand", "@react-native-async-storage/async-storage"
  ],
  "动画与手势": [
    "react-native-reanimated", "react-native-gesture-handler"
  ],
  "图形与可视化": [
    "react-native-svg"
  ],
  "网络": [
    "axios"
  ],
  "原生模块": [
    "react-native-webview",
    "@react-native-wifi-reborn"  // Android WiFi 扫描
  ],
  "图标": [
    "@expo/vector-icons"
  ]
}
```

### 5.2 外部系统交互

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Mobile                     │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  Sensing    │  │   REST API  │  │   WebView Assets    │ │
│  │  Server     │  │   Server    │  │                     │ │
│  │  (Rust)     │  │  (Python)   │  │  gaussian-splats.html│ │
│  │             │  │             │  │  mat-dashboard.html │ │
│  │  WS /ws/    │  │  /api/v1/   │  │                     │ │
│  │  sensing    │  │  /health    │  │  (本地 HTML 文件)    │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         │                │                    │            │
│         ▼                ▼                    ▼            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │              ui/mobile/src 应用层                    │  │
│  └─────────────────────────────────────────────────────┘  │
│         │                │                    │            │
│         ▼                ▼                    ▼            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  Android    │  │  iOS        │  │  Web (Browser)      │ │
│  │  WiFiManager│  │  (受限)      │  │  (受限)              │ │
│  │  loadWifiList│  │             │  │                     │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 WebView 内嵌资源

| 文件 | 用途 | 通信方式 |
|------|------|----------|
| `assets/webview/gaussian-splats.html` | 3D Gaussian Splatting 渲染器 | `injectJavaScript` + `onMessage` |
| `assets/webview/mat-dashboard.html` | 救援场景仪表盘 | `postMessage` + `onMessage` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **RingBuffer O(n) 移除** | 中 | `shift()` 操作在 60 元素缓冲区可接受，但大容量时性能下降 |
| **iOS RSSI 扫描受限** | 高 | iOS 不允许直接扫描 WiFi，使用模拟数据，功能降级 |
| **WebView 内存泄漏** | 中 | WebView 未使用 `react-native-webview` 的清理 API |
| **WebSocket 无心跳** | 中 | 依赖 TCP 超时检测，可能延迟发现连接中断 |
| **模拟数据固定种子** | 低 | `generateSimulatedData` 使用 `Date.now()`，无确定性种子 |
| **类型断言过多** | 低 | `as unknown as Type` 模式在多处使用，类型安全降低 |

### 6.2 边界条件

```typescript
// 1. WebSocket 重连边界
MAX_RECONNECT_ATTEMPTS = 10;  // 超过后进入模拟模式
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];  // 最大 16s 间隔

// 2. 数据缓冲区边界
MAX_RSSI_HISTORY = 60;  // RSSI 历史保留 60 个点

// 3. 网格边界
GRID_SIZE = 20;  // 20x20 = 400 单元格
CELL_COUNT = 400;

// 4. 心率/呼吸率边界
HEART_MIN_BPM = 40; HEART_MAX_BPM = 120;
BREATHING_MIN_BPM = 0; BREATHING_MAX_BPM = 30;

// 5. 人员检测上限
personPositions.slice(0, 16);  // 最多显示 16 个人员标记
```

### 6.3 改进建议

#### 高优先级

1. **WebSocket 心跳机制**
   ```typescript
   // 建议: 添加 ping/pong 心跳检测
   private heartbeatInterval: NodeJS.Timeout | null = null;
   private startHeartbeat(): void {
     this.heartbeatInterval = setInterval(() => {
       if (this.ws?.readyState === WebSocket.OPEN) {
         this.ws.send(JSON.stringify({ type: 'ping' }));
       }
     }, 30000);  // 30s 心跳
   }
   ```

2. **RingBuffer 优化为循环数组**
   ```typescript
   // 当前: O(n) shift()
   // 建议: 使用头尾指针实现 O(1) 操作
   private head = 0;
   private tail = 0;
   private count = 0;
   ```

3. **WebView 资源清理**
   ```typescript
   // 在组件卸载时清理 WebView
   useEffect(() => {
     return () => {
       webViewRef.current?.injectJavaScript('window.cleanup && window.cleanup();');
     };
   }, []);
   ```

#### 中优先级

4. **错误边界增强**
   - 当前 `ErrorBoundary` 仅捕获渲染错误
   - 建议添加异步错误处理和错误上报

5. **API 请求取消**
   ```typescript
   // 使用 AbortController 支持请求取消
   private abortController = new AbortController();
   // 组件卸载时取消进行中的请求
   ```

6. **单元测试覆盖率**
   - 当前测试主要覆盖 stores 和 services
   - 建议添加组件快照测试和集成测试

#### 低优先级

7. **主题系统完善**
   - 当前仅支持 dark 主题 (colors.ts 硬编码)
   - light/system 模式未完整实现

8. **国际化 (i18n)**
   - 当前所有文本硬编码为英文
   - 建议添加 react-i18next 支持

9. **性能监控**
   - 添加 FPS 监控、内存使用追踪
   - 集成 Sentry 或类似错误追踪服务

### 6.4 代码质量指标

| 指标 | 当前状态 | 建议目标 |
|------|----------|----------|
| TypeScript 严格模式 | 未启用 (存在 `any`) | 启用 strict 模式 |
| 单元测试覆盖率 | ~40% | > 80% |
| 组件复杂度 | LiveScreen 142 行可接受 | 保持 < 200 行 |
| 重复代码 | `colorToRgba` 在多处定义 | 提取到统一工具函数 |
| 注释覆盖率 | 核心算法有注释 | 增加 JSDoc |

---

## 7. 附录

### 7.1 文件树结构

```
ui/mobile/src/
├── __tests__/
│   ├── __mocks__/
│   ├── components/
│   ├── hooks/
│   ├── screens/
│   ├── services/
│   ├── stores/
│   └── utils/
├── assets/
│   ├── images/
│   └── webview/
│       ├── gaussian-splats.html
│       └── mat-dashboard.html
├── components/
│   ├── ConnectionBanner.tsx
│   ├── ErrorBoundary.tsx
│   ├── GaugeArc.tsx
│   ├── HudOverlay.tsx
│   ├── LoadingSpinner.tsx
│   ├── ModeBadge.tsx
│   ├── OccupancyGrid.tsx
│   ├── SignalBar.tsx
│   ├── SparklineChart.tsx
│   ├── StatusDot.tsx
│   ├── ThemedText.tsx
│   └── ThemedView.tsx
├── constants/
│   ├── api.ts
│   ├── simulation.ts
│   └── websocket.ts
├── hooks/
│   ├── usePoseStream.ts
│   ├── useRssiScanner.ts
│   ├── useServerReachability.ts
│   ├── useTheme.ts
│   └── useWebViewBridge.ts
├── navigation/
│   ├── MainTabs.tsx
│   ├── RootNavigator.tsx
│   └── types.ts
├── screens/
│   ├── LiveScreen/
│   │   ├── GaussianSplatWebView.tsx
│   │   ├── GaussianSplatWebView.web.tsx
│   │   ├── LiveHUD.tsx
│   │   ├── index.tsx
│   │   └── useGaussianBridge.ts
│   ├── MATScreen/
│   │   ├── AlertCard.tsx
│   │   ├── AlertList.tsx
│   │   ├── MatWebView.tsx
│   │   ├── SurvivorCounter.tsx
│   │   ├── index.tsx
│   │   └── useMatBridge.ts
│   ├── SettingsScreen/
│   │   ├── RssiToggle.tsx
│   │   ├── ServerUrlInput.tsx
│   │   ├── ThemePicker.tsx
│   │   └── index.tsx
│   ├── VitalsScreen/
│   │   ├── BreathingGauge.tsx
│   │   ├── HeartRateGauge.tsx
│   │   ├── MetricCard.tsx
│   │   └── index.tsx
│   └── ZonesScreen/
│       ├── FloorPlanSvg.tsx
│       ├── ZoneLegend.tsx
│       ├── index.tsx
│       └── useOccupancyGrid.ts
├── services/
│   ├── api.service.ts
│   ├── rssi.service.ts
│   ├── rssi.service.android.ts
│   ├── rssi.service.ios.ts
│   ├── rssi.service.web.ts
│   ├── simulation.service.ts
│   └── ws.service.ts
├── stores/
│   ├── matStore.ts
│   ├── poseStore.ts
│   └── settingsStore.ts
├── theme/
│   ├── ThemeContext.tsx
│   ├── colors.ts
│   ├── index.ts
│   ├── spacing.ts
│   └── typography.ts
├── types/
│   ├── api.ts
│   ├── html.d.ts
│   ├── mat.ts
│   ├── navigation.ts
│   ├── react-native-wifi-reborn.d.ts
│   └── sensing.ts
└── utils/
    ├── colorMap.ts
    ├── formatters.ts
    ├── ringBuffer.ts
    └── urlValidator.ts
```

### 7.2 类型定义速查

```typescript
// sensing.ts - 核心数据帧
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'live' | 'simulated';
  nodes: SensingNode[];           // WiFi 节点数据
  features: FeatureSet;           // CSI 特征
  classification: Classification; // 运动分类
  signal_field: SignalField;      // 20x20 信号场
  vital_signs?: VitalsData;       // 生命体征
  estimated_persons?: number;     // 估计人数
}

// mat.ts - 救援场景
interface Survivor {
  id: string;
  zone_id: string;
  x, y, depth: number;
  triage_status: TriageStatus;    // Immediate/Delayed/Minor/Deceased/Unknown
  triage_color: string;
  confidence: number;
  breathing_rate: number;
  heart_rate: number;
}

interface Alert {
  id: string;
  survivor_id: string;
  priority: AlertPriority;        // Critical/High/Medium/Low
  title: string;
  message: string;
  recommended_action: string;
}
```

---

*文档生成时间: 2026-04-05*  
*研究执行器: kimi (k2p5)*
