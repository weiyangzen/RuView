# ui/mobile 深度研究文档

**研究范围**: `/home/sansha/Github/RuView/ui/mobile`  
**研究执行器**: kimi (k2p5)  
**文档生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 项目定位
`ui/mobile` 是 **WiFi-DensePose** 系统的移动端应用实现，基于 React Native + Expo 构建，支持 iOS、Android 和 Web 三端。该应用作为 WiFi 感知系统的可视化终端，实时展示人体姿态估计、生命体征监测和灾难救援场景下的幸存者定位。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **实时数据可视化** | 通过 WebSocket 接收感知数据，渲染 3D 高斯泼溅 (Gaussian Splat) 场景 |
| **生命体征监测** | 显示呼吸频率、心率代理、运动状态等生理指标 |
| **区域热力图** | 20x20 网格的占用热力图，展示人员位置分布 |
| **MAT 救援协调** | 灾难事件管理、区域划分、幸存者检测与分级 (Triage) |
| **RSSI 扫描** | 原生 WiFi 信号强度扫描 (Android 真机支持) |
| **离线模拟** | 无服务器连接时自动生成模拟数据 |

### 1.3 目标用户
- 现场救援人员 (MAT - Multi-Agency Team)
- 系统调试工程师
- 训练场景操作员

---

## 2. 功能点目的

### 2.1 五大功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                        Bottom Tab Navigator                      │
├─────────────┬─────────────┬─────────────┬─────────────┬─────────┤
│    Live     │   Vitals    │    Zones    │     MAT     │ Settings│
│  (实时视图)  │  (生命体征)  │  (区域热力)  │  (救援协调)  │ (设置)  │
└─────────────┴─────────────┴─────────────┴─────────────┴─────────┘
```

#### 2.1.1 Live 屏幕 - 实时 3D 可视化
- **目的**: 使用 Three.js 渲染 3D 高斯泼溅场景，展示 WiFi 信号场和人体干扰
- **技术方案**: WebView 嵌入 HTML/Three.js，通过 RN-WebView Bridge 通信
- **关键交互**: 支持拖拽旋转、缩放视角

#### 2.1.2 Vitals 屏幕 - 生命体征仪表盘
- **目的**: 展示呼吸频率、心率代理、RSSI 历史趋势、运动分类
- **核心组件**: 
  - `BreathingGauge`: 呼吸频率仪表盘 (0-30 BPM)
  - `HeartRateGauge`: 心率代理仪表盘 (40-120 BPM)
  - `SparklineChart`: RSSI 历史折线图
  - `MetricCard`: 方差/运动带/呼吸带/谱熵指标卡片

#### 2.1.3 Zones 屏幕 - 区域占用热力图
- **目的**: 2D 俯视图展示 20x20 网格的占用热力分布
- **技术实现**: `react-native-svg` + `react-native-reanimated` 动画
- **交互**: 支持手势拖拽平移

#### 2.1.4 MAT 屏幕 - 救援协调系统
- **目的**: 灾难事件管理、幸存者检测、告警生成
- **核心功能**:
  - 创建灾难事件 (地震、塌方等)
  - 划分扫描区域 (矩形/圆形)
  - 幸存者检测与 Triage 分级 (Immediate/Delayed/Minor/Deceased)
  - 实时告警列表

#### 2.1.5 Settings 屏幕 - 配置管理
- **目的**: 服务器配置、RSSI 扫描开关、主题切换
- **配置项**:
  - 服务器 URL (支持 http/https/ws/wss)
  - RSSI 扫描开关 (Android 原生支持)
  - 扫描间隔 (1s/2s/5s)
  - 主题模式 (light/dark/system)

### 2.2 连接状态管理

| 状态 | 颜色 | 说明 |
|------|------|------|
| `connected` | 绿色 | WebSocket 连接正常，接收实时数据 |
| `simulated` | 橙色 | 连接失败，使用模拟数据 |
| `connecting` | 黄色 | 正在尝试连接 |
| `disconnected` | 红色 | 断开连接 |

---

## 3. 具体技术实现

### 3.1 架构概览

```
┌─────────────────────────────────────────────────────────────────────┐
│                         React Native App                             │
├─────────────────────────────────────────────────────────────────────┤
│  Screens (Live/Vitals/Zones/MAT/Settings)                           │
├─────────────────────────────────────────────────────────────────────┤
│  Components (GaugeArc/SparklineChart/OccupancyGrid/...)             │
├─────────────────────────────────────────────────────────────────────┤
│  Hooks (usePoseStream/useRssiScanner/useServerReachability)         │
├─────────────────────────────────────────────────────────────────────┤
│  Stores (Zustand: poseStore/settingsStore/matStore)                 │
├─────────────────────────────────────────────────────────────────────┤
│  Services (api.service/ws.service/rssi.service/simulation.service)  │
├─────────────────────────────────────────────────────────────────────┤
│  Native Modules (react-native-wifi-reborn)                          │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 SensingFrame - 感知数据帧
```typescript
// src/types/sensing.ts
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'live' | 'simulated';
  tick: number;
  nodes: SensingNode[];           // ESP32 节点数据
  features: FeatureSet;           // CSI 特征
  classification: Classification; // 运动分类
  signal_field: SignalField;      // 20x20 信号场
  vital_signs?: VitalsData;       // 生命体征
  estimated_persons?: number;     // 估计人数
}

interface FeatureSet {
  mean_rssi: number;              // 平均 RSSI (dBm)
  variance: number;               // 信号方差
  motion_band_power: number;      // 运动带功率
  breathing_band_power: number;   // 呼吸带功率
  spectral_entropy: number;       // 谱熵
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}

interface SignalField {
  grid_size: [number, number, number];  // [20, 1, 20]
  values: number[];                     // 400 个 0-1 值
}
```

#### 3.2.2 MAT 类型定义
```typescript
// src/types/mat.ts
enum TriageStatus {
  Immediate = 0,   // 红色 - 立即救援
  Delayed = 1,     // 黄色 - 延迟救援
  Minor = 2,       // 绿色 - 轻伤
  Deceased = 3,    // 黑色 - 死亡
  Unknown = 4,     // 灰色 - 未知
}

interface Survivor {
  id: string;
  zone_id: string;
  x: number;
  y: number;
  depth: number;           // 深度 (负值)
  triage_status: TriageStatus;
  triage_color: string;
  confidence: number;
  breathing_rate: number;
  heart_rate: number;
  is_deteriorating: boolean;
}

interface Alert {
  id: string;
  survivor_id: string;
  priority: AlertPriority;
  title: string;
  message: string;
  recommended_action: string;
  location_x: number;
  location_y: number;
  created_at: string;
}
```

### 3.3 关键流程

#### 3.3.1 WebSocket 连接与数据流

```
App.tsx
  │
  ├── useEffect #1: 初始化 WebSocket
  │     wsService.connect(serverUrl)
  │     wsService.subscribe(handleFrame)
  │
  └── useEffect #2: RSSI 扫描控制
        rssiService.startScanning(2000ms)

ws.service.ts
  │
  ├── connect(url)
  │     ├─ url 为空 → 进入 simulation 模式
  │     └─ url 有效 → new WebSocket(ws://host/ws/sensing)
  │
  ├── onopen → status = 'connected', stopSimulation()
  ├── onmessage → parse JSON → notify listeners
  └── onclose → scheduleReconnect() (指数退避)

poseStore.ts
  │
  └── handleFrame(frame)
        ├─ 更新 features/classification/signalField
        ├─ 推入 rssiHistory (RingBuffer, max 60)
        └─ messageCount++, uptimeStart
```

**重连策略**:
- 重试间隔: `[1000, 2000, 4000, 8000, 16000]` ms
- 最大重试: 10 次
- 超过最大重试 → 自动切换到 simulation 模式

#### 3.3.2 WebView Bridge 通信协议

**Live 屏幕 (Gaussian Splat)**:
```typescript
// RN → WebView
{
  type: 'FRAME_UPDATE',
  payload: SensingFrame
}

// WebView → RN
{
  type: 'READY' | 'FPS_TICK' | 'ERROR',
  payload?: { fps?: number, message?: string }
}
```

**MAT 屏幕 (Dashboard)**:
```typescript
// RN → WebView
{
  type: 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE',
  payload: unknown
}

// WebView → RN
{
  type: 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED',
  payload: Survivor | Alert
}
```

#### 3.3.3 RSSI 扫描服务 (平台适配)

```typescript
// src/services/rssi.service.ts
// Metro 自动解析平台文件:
//   - rssi.service.android.ts  → Android
//   - rssi.service.ios.ts      → iOS  
//   - rssi.service.web.ts      → Web

// Android 实现 (使用 react-native-wifi-reborn)
class AndroidRssiService {
  async scanOnce() {
    const results = await WifiManager.loadWifiList();
    return results.map(item => ({
      ssid: item.SSID,
      bssid: item.BSSID,
      level: item.level || item.levelDbm || -100
    }));
  }
}

// iOS/Web 实现 (模拟数据)
class IosRssiService {
  startScanning() {
    // iOS 限制，返回固定模拟数据
    broadcast([{ ssid: 'WiFi-DensePose', level: -60 }]);
  }
}
```

### 3.4 模拟数据生成

```typescript
// src/services/simulation.service.ts
function generateSimulatedData(timeMs: number): SensingFrame {
  const t = timeMs / 1000;
  
  // 正弦波模拟生理节律
  const baseRssi = RSSI_BASE_DBM + Math.sin(t * 0.5) * RSSI_AMPLITUDE_DBM;
  const breathingBpm = BREATHING_BPM_MIN + ((Math.sin(t * 0.07) + 1) * 0.5) * (BREATHING_BPM_MAX - BREATHING_BPM_MIN);
  const hrProxy = HEART_BPM_MIN + ((Math.sin(t * 0.09) + 1) * 0.5) * (HEART_BPM_MAX - HEART_BPM_MIN);
  
  // 高斯分布生成 20x20 信号场
  const values: number[] = [];
  for (let z = 0; z < 20; z++) {
    for (let x = 0; x < 20; x++) {
      let value = gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
      value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);
      values.push(clamp(value, 0, 1));
    }
  }
  
  return { type: 'sensing_update', source: 'simulated', /* ... */ };
}
```

### 3.5 状态管理 (Zustand)

#### 3.5.1 poseStore - 感知数据状态
```typescript
// src/stores/poseStore.ts
export const usePoseStore = create<PoseState>((set) => ({
  connectionStatus: 'disconnected',
  isSimulated: false,
  lastFrame: null,
  rssiHistory: [],
  features: null,
  classification: null,
  signalField: null,
  messageCount: 0,
  uptimeStart: null,

  handleFrame: (frame) => {
    if (frame.features?.mean_rssi) {
      rssiHistory.push(frame.features.mean_rssi);  // RingBuffer
    }
    set((state) => ({
      lastFrame: frame,
      features: frame.features,
      classification: frame.classification,
      signalField: frame.signal_field,
      messageCount: state.messageCount + 1,
      rssiHistory: rssiHistory.toArray(),
    }));
  },
  
  setConnectionStatus: (status) => set({ 
    connectionStatus: status, 
    isSimulated: status === 'simulated' 
  }),
  
  reset: () => { /* 重置所有状态 */ }
}));
```

#### 3.5.2 settingsStore - 持久化设置
```typescript
// src/stores/settingsStore.ts
export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      serverUrl: 'http://localhost:3000',
      rssiScanEnabled: false,
      theme: 'system',
      alertSoundEnabled: true,
      // ... actions
    }),
    {
      name: 'wifi-densepose-settings',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

### 3.6 颜色映射算法

```typescript
// src/utils/colorMap.ts
// 将 0-1 值映射到蓝-青-绿-黄-红渐变
export function valueToColor(v: number): [number, number, number] {
  const clamped = Math.max(0, Math.min(1, v));
  
  if (clamped < 0.5) {
    // 蓝色 (0) → 青色 (0.25) → 绿色 (0.5)
    const t = clamped * 2;
    return [0, t, 1 - t];
  } else {
    // 绿色 (0.5) → 黄色 (0.75) → 红色 (1.0)
    const t = (clamped - 0.5) * 2;
    return [t, 1 - t, 0];
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 类别 | 文件路径 | 职责 |
|------|----------|------|
| **入口** | `App.tsx` | 应用根组件，初始化 WebSocket 和 RSSI 扫描 |
| **入口** | `index.ts` | Expo 根组件注册 |
| **导航** | `src/navigation/MainTabs.tsx` | 底部 Tab 导航配置 |
| **导航** | `src/navigation/RootNavigator.tsx` | 根导航器 (当前仅包裹 MainTabs) |
| **服务** | `src/services/api.service.ts` | HTTP API 封装 (Axios) |
| **服务** | `src/services/ws.service.ts` | WebSocket 连接管理 |
| **服务** | `src/services/rssi.service.ts` | RSSI 扫描服务入口 (平台分发) |
| **服务** | `src/services/rssi.service.android.ts` | Android WiFi 扫描实现 |
| **服务** | `src/services/rssi.service.ios.ts` | iOS 模拟实现 |
| **服务** | `src/services/rssi.service.web.ts` | Web 模拟实现 |
| **服务** | `src/services/simulation.service.ts` | 模拟数据生成器 |
| **状态** | `src/stores/poseStore.ts` | 感知数据状态管理 |
| **状态** | `src/stores/settingsStore.ts` | 用户设置 (持久化) |
| **状态** | `src/stores/matStore.ts` | MAT 救援数据状态 |
| **屏幕** | `src/screens/LiveScreen/index.tsx` | 实时 3D 可视化主屏 |
| **屏幕** | `src/screens/LiveScreen/GaussianSplatWebView.tsx` | WebView 封装 |
| **屏幕** | `src/screens/LiveScreen/useGaussianBridge.ts` | WebView Bridge Hook |
| **屏幕** | `src/screens/VitalsScreen/index.tsx` | 生命体征仪表盘 |
| **屏幕** | `src/screens/VitalsScreen/BreathingGauge.tsx` | 呼吸频率仪表盘 |
| **屏幕** | `src/screens/VitalsScreen/HeartRateGauge.tsx` | 心率代理仪表盘 |
| **屏幕** | `src/screens/ZonesScreen/index.tsx` | 区域热力图 |
| **屏幕** | `src/screens/ZonesScreen/FloorPlanSvg.tsx` | SVG 热力图渲染 |
| **屏幕** | `src/screens/ZonesScreen/useOccupancyGrid.ts` | 占用网格数据处理 |
| **屏幕** | `src/screens/MATScreen/index.tsx` | 救援协调主屏 |
| **屏幕** | `src/screens/MATScreen/useMatBridge.ts` | MAT WebView Bridge |
| **屏幕** | `src/screens/SettingsScreen/index.tsx` | 设置主屏 |
| **组件** | `src/components/GaugeArc.tsx` | 弧形仪表盘 (SVG) |
| **组件** | `src/components/SparklineChart.tsx` | 迷你折线图 |
| **组件** | `src/components/OccupancyGrid.tsx` | 占用网格组件 |
| **组件** | `src/components/ConnectionBanner.tsx` | 连接状态横幅 |
| **组件** | `src/components/StatusDot.tsx` | 状态指示点 (带动画) |
| **Hook** | `src/hooks/usePoseStream.ts` | 感知数据流 Hook |
| **Hook** | `src/hooks/useRssiScanner.ts` | RSSI 扫描 Hook |
| **工具** | `src/utils/ringBuffer.ts` | 环形缓冲区实现 |
| **工具** | `src/utils/colorMap.ts` | 数值到颜色映射 |
| **工具** | `src/utils/urlValidator.ts` | URL 验证器 |
| **类型** | `src/types/sensing.ts` | 感知数据类型定义 |
| **类型** | `src/types/mat.ts` | MAT 类型定义 |
| **类型** | `src/types/api.ts` | API 响应类型定义 |
| **常量** | `src/constants/api.ts` | API 路径常量 |
| **常量** | `src/constants/websocket.ts` | WebSocket 配置 |
| **常量** | `src/constants/simulation.ts` | 模拟数据参数 |
| **主题** | `src/theme/colors.ts` | 颜色系统 |
| **主题** | `src/theme/ThemeContext.tsx` | 主题上下文 |
| **资源** | `src/assets/webview/gaussian-splats.html` | 3D 渲染器 HTML |
| **资源** | `src/assets/webview/mat-dashboard.html` | MAT 仪表盘 HTML |

### 4.2 API 端点

```typescript
// src/constants/api.ts
const API_ROOT = '/api/v1';

// 感知数据
GET  /api/v1/pose/status    // 服务健康状态
GET  /api/v1/pose/frames    // 历史帧数据
GET  /api/v1/pose/zones     // 区域配置
GET  /api/v1/pose/current   // 当前帧

// 流式数据
WS   /ws/sensing            // WebSocket 实时流

// 健康检查
GET  /health
GET  /health/health
GET  /health/ready
GET  /health/live
```

### 4.3 测试覆盖

| 测试文件 | 覆盖范围 |
|----------|----------|
| `src/__tests__/services/api.service.test.ts` | API 服务 (URL 构建、重试、错误处理) |
| `src/__tests__/services/ws.service.test.ts` | WebSocket 服务 (连接、重连、模拟模式) |
| `src/__tests__/stores/poseStore.test.ts` | Pose 状态管理 |
| `src/__tests__/stores/settingsStore.test.ts` | 设置状态管理 |
| `src/__tests__/stores/matStore.test.ts` | MAT 状态管理 |
| `src/__tests__/utils/ringBuffer.test.ts` | 环形缓冲区 |
| `src/__tests__/utils/urlValidator.test.ts` | URL 验证 |
| `src/__tests__/components/*.test.tsx` | 组件渲染测试 |

---

## 5. 依赖与外部交互

### 5.1 核心依赖

```json
// package.json (关键依赖)
{
  "dependencies": {
    "expo": "~55.0.4",                    // Expo SDK
    "react-native": "0.83.2",              // RN 框架
    "react": "19.2.0",
    "axios": "^1.13.6",                    // HTTP 客户端
    "zustand": "^5.0.11",                  // 状态管理
    "react-native-webview": "13.16.0",     // WebView 组件
    "react-native-wifi-reborn": "^4.13.6", // WiFi 扫描 (Android)
    "react-native-reanimated": "4.2.1",    // 动画引擎
    "react-native-svg": "15.15.3",         // SVG 支持
    "victory-native": "^41.20.2",          // 图表库
    "@react-navigation/bottom-tabs": "^7.15.3", // 导航
    "three": "^0.183.2"                    // 3D 渲染 (WebView 内)
  }
}
```

### 5.2 外部系统交互

```
┌─────────────────────────────────────────────────────────────────┐
│                        ui/mobile                                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  WiFi Sensing │   │  HTTP API     │   │  WebSocket    │
│  Server       │   │  (Axios)      │   │  (Native WS)  │
│               │   │               │   │               │
│  - /api/v1/*  │   │  - GET status │   │  - /ws/sensing│
│  - /ws/sensing│   │  - GET frames │   │  - SensingFrame│
│               │   │  - GET zones  │   │    streaming  │
└───────────────┘   └───────────────┘   └───────────────┘
        │
        ▼
┌───────────────┐
│  WiFi Hardware│
│  (Android)    │
│               │
│  - RSSI scan  │
│  - BSSID/SSID │
└───────────────┘
```

### 5.3 原生模块依赖

| 模块 | 平台 | 用途 |
|------|------|------|
| `react-native-wifi-reborn` | Android | WiFi 扫描 (需要 `ACCESS_FINE_LOCATION` 权限) |
| `react-native-webview` | All | 嵌入 3D 渲染器 |
| `react-native-reanimated` | All | 流畅动画 (worklet) |
| `react-native-svg` | All | SVG 热力图 |
| `@react-native-async-storage/async-storage` | All | 设置持久化 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 平台差异风险
| 风险点 | 影响 | 现状 |
|--------|------|------|
| iOS WiFi 扫描受限 | 无法获取真实 RSSI | 使用模拟数据，控制台警告 |
| Web 平台无原生 WiFi | 无法扫描 | 使用模拟数据 |
| Android 权限要求 | 需要位置权限 | 需在 AndroidManifest 声明 |

#### 6.1.2 WebView 安全风险
```typescript
// GaussianSplatWebView.tsx - 当前配置
<WebView
  originWhitelist={['*']}        // 允许所有来源 (风险)
  javaScriptEnabled              // 启用 JS
  allowFileAccess={false}        // 禁用文件访问
/>

// MatWebView.tsx - 更宽松的配置
<WebView
  originWhitelist={["*"]}
  mixedContentMode="always"      // 允许混合内容 (HTTP/HTTPS)
  domStorageEnabled              // 启用 DOM Storage
/>
```
**建议**: 限制 `originWhitelist` 到具体 CDN 域名，移除不必要的 `mixedContentMode`。

#### 6.1.3 内存泄漏风险
- **RingBuffer**: 固定容量 60，不会无限增长
- **WebSocket 监听器**: 使用 `Set` 管理，unsubscribe 时删除
- **动画**: `useEffect` 返回清理函数，但需验证 `requestAnimationFrame` 是否正确取消

#### 6.1.4 重连风暴风险
```typescript
// ws.service.ts - 当前重连策略
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
MAX_RECONNECT_ATTEMPTS = 10;
```
- 10 次重试后切换到 simulation 模式，避免无限重连
- 指数退避策略合理

### 6.2 边界情况

#### 6.2.1 数据边界
| 边界 | 处理 |
|------|------|
| RSSI 历史满 60 条 | RingBuffer 自动丢弃最旧 |
| SignalField values 长度 ≠ 400 | 取 `min(400, actual)`，不足补 0 |
| WebSocket 消息解析失败 | `try-catch` 静默忽略 |
| 模拟数据生成 | 使用 `Date.now()` 作为时间种子 |

#### 6.2.2 UI 边界
| 边界 | 处理 |
|------|------|
| 屏幕尺寸变化 | `useWindowDimensions` 响应式 |
| 深色/浅色模式 | `useColorScheme` + ThemeContext |
| 离线状态 | 自动切换到 simulation 模式 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **WebView 安全加固**
   ```typescript
   // 建议修改
   originWhitelist={['https://cdnjs.cloudflare.com', 'https://cdn.jsdelivr.net']}
   // 移除 mixedContentMode="always" (如非必要)
   ```

2. **iOS WiFi 扫描支持**
   - 调研 `NEHotspotHelper` 或 `CoreWLAN` (Mac Catalyst)
   - 或接入 Apple 的 `CLBeaconRegion` 进行 BLE 辅助定位

3. **错误上报**
   - 当前仅 `console.error`，建议接入 Sentry 或 Firebase Crashlytics

#### 6.3.2 中优先级

4. **性能优化**
   - `OccupancyGrid` 使用 `React.memo` 避免不必要的重渲染
   - WebView 通信使用二进制数据而非 JSON (大数据帧时)

5. **可访问性**
   - 添加屏幕阅读器支持 (`accessibilityLabel`, `accessibilityRole`)
   - 当前仅 `SparklineChart` 有 `accessibilityRole="image"`

6. **测试覆盖**
   - E2E 测试文件 (`e2e/*.yaml`) 目前为空，建议填充 Maestro 测试流

#### 6.3.3 低优先级

7. **代码组织**
   - `HudOverlay.tsx` 为空文件，建议删除
   - `useWebViewBridge.ts` 为空文件，建议删除

8. **国际化**
   - 当前硬编码英文，建议接入 `i18next` 支持多语言

9. **功能增强**
   - 添加截图/录屏功能分享感知结果
   - 支持多个服务器配置快速切换
   - 添加声音告警 (当检测到 Immediate Triage 时)

### 6.4 依赖升级建议

| 依赖 | 当前版本 | 建议 | 原因 |
|------|----------|------|------|
| `expo` | 55.0.4 | 保持 | 最新稳定版 |
| `react-native` | 0.83.2 | 保持 | 匹配 Expo SDK |
| `three` | 0.183.2 | 关注 | 检查 r165 CDN 兼容性 |
| `react-native-wifi-reborn` | 4.13.6 | 关注 | 检查 Android 14 权限变更 |

---

## 7. 附录

### 7.1 文件树

```
ui/mobile/
├── App.tsx                          # 应用入口
├── index.ts                         # Expo 注册
├── package.json                     # 依赖配置
├── tsconfig.json                    # TypeScript 配置
├── app.config.ts                    # Expo 配置
├── eas.json                         # EAS 构建配置
├── jest.config.js                   # Jest 测试配置
├── metro.config.js                  # Metro 打包配置
├── babel.config.js                  # Babel 转译配置
├── src/
│   ├── navigation/                  # 导航配置
│   │   ├── MainTabs.tsx
│   │   ├── RootNavigator.tsx
│   │   └── types.ts
│   ├── screens/                     # 五大功能屏
│   │   ├── LiveScreen/              # 实时 3D 可视化
│   │   ├── VitalsScreen/            # 生命体征
│   │   ├── ZonesScreen/             # 区域热力图
│   │   ├── MATScreen/               # 救援协调
│   │   └── SettingsScreen/          # 设置
│   ├── components/                  # 可复用组件
│   ├── services/                    # 业务服务
│   ├── stores/                      # 状态管理
│   ├── hooks/                       # 自定义 Hooks
│   ├── utils/                       # 工具函数
│   ├── theme/                       # 主题系统
│   ├── types/                       # 类型定义
│   ├── constants/                   # 常量定义
│   ├── assets/webview/              # WebView 资源
│   └── __tests__/                   # 测试套件
└── e2e/                             # E2E 测试 (Maestro)
```

### 7.2 关键常量

```typescript
// src/constants/simulation.ts
SIMULATION_TICK_INTERVAL_MS = 500;  // 模拟数据生成间隔
SIMULATION_GRID_SIZE = 20;           // 网格尺寸
RSSI_BASE_DBM = -45;                 // 基础 RSSI
BREATHING_BPM_MIN = 12;              // 呼吸频率范围
BREATHING_BPM_MAX = 24;
HEART_BPM_MIN = 58;                  // 心率范围
HEART_BPM_MAX = 96;

// src/constants/websocket.ts
MAX_RECONNECT_ATTEMPTS = 10;
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
```

---

*文档结束*
