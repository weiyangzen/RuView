# ui/mobile/e2e 目录研究报告

> 研究范围：ui/mobile/e2e 及其相关代码依赖
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

## 1. 场景与职责

### 1.1 目录定位

`ui/mobile/e2e` 是 WiFi-DensePose 移动应用的端到端（E2E）测试目录，使用 **Maestro** 作为 E2E 测试框架。该目录位于 React Native (Expo) 移动应用项目的测试层，负责验证应用的核心用户流程和屏幕功能。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| E2E 测试定义 | 定义各屏幕的自动化测试流程（YAML 格式） |
| Maestro 配置 | 配置测试执行环境、应用 ID、执行参数 |
| 用户流程验证 | 验证 Live、Vitals、Zones、MAT、Settings 五大屏幕的功能 |
| 离线场景测试 | 验证离线降级（offline fallback）行为 |

### 1.3 目录结构

```
ui/mobile/e2e/
├── .maestro/
│   └── config.yaml          # Maestro 配置文件（当前为空）
├── live_screen.yaml         # Live 屏幕 E2E 测试（当前为空）
├── vitals_screen.yaml       # Vitals 屏幕 E2E 测试（当前为空）
├── zones_screen.yaml        # Zones 屏幕 E2E 测试（当前为空）
├── mat_screen.yaml          # MAT 屏幕 E2E 测试（当前为空）
├── settings_screen.yaml     # Settings 屏幕 E2E 测试（当前为空）
└── offline_fallback.yaml    # 离线降级测试（当前为空）
```

**重要发现**：当前所有 YAML 测试文件均为空文件（0 字节），E2E 测试尚未实现，仅存在占位文件结构。

---

## 2. 功能点目的

### 2.1 被测应用功能概览

移动应用是 WiFi-DensePose 系统的移动端客户端，通过 WebSocket 与后端传感服务通信，实现以下核心功能：

#### 2.1.1 五大功能屏幕

| 屏幕 | 文件路径 | 功能描述 |
|------|----------|----------|
| **Live** | `src/screens/LiveScreen/index.tsx` | 实时 3D 姿态可视化，使用 WebView 渲染 Gaussian Splat |
| **Vitals** | `src/screens/VitalsScreen/index.tsx` | 生命体征监测（呼吸、心率、RSSI 历史） |
| **Zones** | `src/screens/ZonesScreen/index.tsx` | 区域占用热力图，支持手势平移 |
| **MAT** | `src/screens/MATScreen/index.tsx` | 大规模事故分类（Mass Accident Triage），幸存者检测与警报 |
| **Settings** | `src/screens/SettingsScreen/index.tsx` | 服务器配置、RSSI 扫描开关、主题设置 |

#### 2.1.2 核心数据流

```
┌─────────────────┐     WebSocket      ┌──────────────────┐
│  Sensing Server │ ◄────────────────► │   Mobile App     │
│  (Rust Backend) │   /ws/sensing      │  (React Native)  │
└─────────────────┘                    └──────────────────┘
                                              │
       ┌──────────────────────────────────────┼──────────────────────────────┐
       ▼                                      ▼                              ▼
┌─────────────┐  ┌─────────────────┐  ┌──────────────┐  ┌─────────────┐  ┌──────────┐
│ LiveScreen  │  │  VitalsScreen   │  │  ZonesScreen │  │  MATScreen  │  │ Settings │
│ 3D Gaussian │  │ Breathing/Heart │  │   Heatmap    │  │   Triage    │  │  Config  │
│   Splats    │  │    Gauges       │  │   SVG Grid   │  │   Alerts    │  │   Store  │
└─────────────┘  └─────────────────┘  └──────────────┘  └─────────────┘  └──────────┘
```

### 2.2 E2E 测试预期覆盖场景

基于文件命名和对应屏幕功能，E2E 测试应覆盖：

| 测试文件 | 预期测试场景 |
|----------|--------------|
| `live_screen.yaml` | 启动应用、验证 WebView 加载、检查 HUD 元素（RSSI、FPS、Confidence） |
| `vitals_screen.yaml` | 导航到 Vitals、验证仪表盘渲染、检查 RSSI 历史图表 |
| `zones_screen.yaml` | 验证热力图渲染、手势交互、人员计数显示 |
| `mat_screen.yaml` | 验证 MAT 仪表板加载、幸存者计数、警报列表 |
| `settings_screen.yaml` | 修改服务器 URL、切换 RSSI 扫描、验证持久化 |
| `offline_fallback.yaml` | 断开网络、验证模拟数据模式、重连恢复 |

---

## 3. 具体技术实现

### 3.1 技术栈

| 层级 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 框架 | React Native + Expo | ~55.0.4 | 跨平台移动开发 |
| 导航 | @react-navigation/bottom-tabs | ^7.15.3 | 底部标签导航 |
| 状态管理 | Zustand | ^5.0.11 | 全局状态管理 |
| 持久化 | @react-native-async-storage | 2.2.0 | 设置持久化 |
| WebSocket | Native WebSocket | - | 实时数据流 |
| WebView | react-native-webview | 13.16.0 | 3D 渲染/仪表板 |
| 动画 | react-native-reanimated | 4.2.1 | 流畅动画 |
| 手势 | react-native-gesture-handler | ~2.30.0 | 手势交互 |
| 图表 | victory-native | ^41.20.2 | 数据可视化 |
| E2E 测试 | Maestro | - | 端到端测试框架 |
| 单元测试 | Jest + React Native Testing Library | ^30.2.0 | 组件/服务测试 |

### 3.2 关键数据结构

#### 3.2.1 SensingFrame（传感帧）

```typescript
// src/types/sensing.ts
interface SensingFrame {
  type?: string;                    // 'sensing_update'
  timestamp?: number;               // 毫秒时间戳
  source?: string;                  // 'live' | 'simulated'
  tick?: number;                    // 帧序号
  nodes: SensingNode[];             // WiFi 节点数据
  features: FeatureSet;             // 特征提取数据
  classification: Classification;   // 分类结果
  signal_field: SignalField;        // 信号场热力图
  vital_signs?: VitalsData;         // 生命体征
  estimated_persons?: number;       // 估计人数
}

interface FeatureSet {
  mean_rssi: number;           // 平均 RSSI (dBm)
  variance: number;            // 信号方差
  motion_band_power: number;   // 运动频段能量
  breathing_band_power: number;// 呼吸频段能量
  spectral_entropy: number;    // 频谱熵
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}
```

#### 3.2.2 MAT 类型定义

```typescript
// src/types/mat.ts
interface Survivor {
  id: string;
  zone_id: string;
  x: number;
  y: number;
  depth: number;
  triage_status: TriageStatus;  // Immediate/Delayed/Minor/Deceased/Unknown
  triage_color: string;
  confidence: number;
  breathing_rate: number;
  heart_rate: number;
}

interface Alert {
  id: string;
  survivor_id: string;
  priority: AlertPriority;      // Critical/High/Medium/Low
  title: string;
  message: string;
  recommended_action: string;
}
```

### 3.3 关键流程

#### 3.3.1 WebSocket 连接与重连流程

```
┌─────────────┐
│   connect   │
└──────┬──────┘
       ▼
┌─────────────────┐     无 URL      ┌─────────────┐
│ 检查 targetUrl  │ ───────────────► │ 模拟模式    │
└─────────────────┘                  └─────────────┘
       │
       ▼ 有 URL
┌─────────────────┐
│ 状态: connecting│
└────────┬────────┘
         ▼
┌─────────────────┐    成功     ┌─────────────┐
│ 创建 WebSocket  │ ───────────► │ 状态: connected│
│  ws://host/ws/  │              │ 停止模拟      │
│    sensing      │              └─────────────┘
└────────┬────────┘
         │ 失败/关闭
         ▼
┌─────────────────┐    超过最大    ┌─────────────┐
│  scheduleReconnect│ ───────────► │ 状态: simulated│
│  指数退避重试    │    重试次数    │ 启动模拟      │
└─────────────────┘                └─────────────┘
```

**关键代码**：`src/services/ws.service.ts`

```typescript
private scheduleReconnect(): void {
  if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
    this.handleStatusChange('simulated');
    this.startSimulation();
    return;
  }
  const delay = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
  // 退避策略: [1000, 2000, 4000, 8000, 16000]ms
}
```

#### 3.3.2 数据模拟流程

当后端不可用时，自动切换到模拟模式：

```typescript
// src/services/simulation.service.ts
export function generateSimulatedData(timeMs = Date.now()): SensingFrame {
  const t = timeMs / 1000;
  
  // 使用正弦波生成周期性数据
  const baseRssi = RSSI_BASE_DBM + Math.sin(t * 0.5) * RSSI_AMPLITUDE_DBM;
  const variance = VARIANCE_BASE + Math.sin(t * 0.1) * VARIANCE_AMPLITUDE;
  
  // 生成 20x20 热力图网格
  const grid = SIMULATION_GRID_SIZE; // 20
  const values: number[] = [];
  for (let z = 0; z < grid; z++) {
    for (let x = 0; x < grid; x++) {
      // 高斯分布模拟人体位置
      value += gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
      values.push(clamp(value, 0, 1));
    }
  }
  
  return { type: 'sensing_update', timestamp: timeMs, ... };
}
```

#### 3.3.3 WebView Bridge 通信协议

LiveScreen 和 MATScreen 使用 WebView 加载内嵌 HTML，通过 postMessage/injectJavaScript 进行双向通信：

**协议消息类型**：

```typescript
// LiveScreen - Gaussian Bridge
 type GaussianBridgeMessageType = 'READY' | 'FPS_TICK' | 'ERROR';
 
 // MATScreen - MAT Bridge
 type MatBridgeMessageType = 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE';
 type MatIncomingType = 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED';
```

**通信流程**：

```
Mobile App                    WebView
    │      injectJavaScript      │
    │ ─────────────────────────► │
    │   {type: 'FRAME_UPDATE'}   │
    │                            │
    │      onMessage (postMessage)│
    │ ◄───────────────────────── │
    │   {type: 'READY'}          │
```

### 3.4 状态管理

使用 Zustand 实现三个主要 Store：

#### 3.4.1 PoseStore（传感数据）

```typescript
// src/stores/poseStore.ts
interface PoseState {
  connectionStatus: 'disconnected' | 'connecting' | 'connected' | 'simulated';
  isSimulated: boolean;
  lastFrame: SensingFrame | null;
  rssiHistory: number[];        // RingBuffer 存储最近 60 个值
  features: FeatureSet | null;
  classification: Classification | null;
  signalField: SignalField | null;
}
```

#### 3.4.2 SettingsStore（持久化设置）

```typescript
// src/stores/settingsStore.ts
interface SettingsState {
  serverUrl: string;            // 默认: 'http://localhost:3000'
  rssiScanEnabled: boolean;     // 默认: false
  theme: 'light' | 'dark' | 'system';
  alertSoundEnabled: boolean;
}
// 使用 persist 中间件持久化到 AsyncStorage
```

#### 3.4.3 MatStore（MAT 数据）

```typescript
// src/stores/matStore.ts
interface MatState {
  events: DisasterEvent[];
  zones: ScanZone[];
  survivors: Survivor[];
  alerts: Alert[];
  selectedEventId: string | null;
}
```

### 3.5 RSSI 扫描服务（平台适配）

```
┌─────────────────────────────────────────────────────────────┐
│                    rssi.service.ts (入口)                    │
└──────────────────────┬──────────────────────────────────────┘
                       │ Platform.OS 动态加载
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
┌──────────────┐ ┌──────────┐ ┌──────────────┐
│   Android    │ │   iOS    │ │     Web      │
│ rssi.service.│ │ rssi.serv│ │ rssi.service.│
│ android.ts   │ │ ice.ios. │ │ web.ts       │
│              │ │ ts       │ │              │
│ WifiManager  │ │ 模拟数据  │ │ 模拟数据      │
│ loadWifiList │ │ -60 dBm  │ │ -55/-72 dBm  │
└──────────────┘ └──────────┘ └──────────────┘
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心服务层

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/services/ws.service.ts` | WebSocket 连接管理、重连策略、模拟数据 | `wsService: WsService` |
| `src/services/api.service.ts` | REST API 客户端 | `apiService: ApiService` |
| `src/services/simulation.service.ts` | 模拟数据生成 | `generateSimulatedData()` |
| `src/services/rssi.service.ts` | RSSI 扫描入口 | `rssiService: RssiService` |
| `src/services/rssi.service.android.ts` | Android WiFi 扫描实现 | `AndroidRssiService` |
| `src/services/rssi.service.ios.ts` | iOS 模拟实现 | `IosRssiService` |
| `src/services/rssi.service.web.ts` | Web 模拟实现 | `WebRssiService` |

### 4.2 状态管理层

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/stores/poseStore.ts` | 传感数据状态 | `usePoseStore` |
| `src/stores/settingsStore.ts` | 应用设置（持久化） | `useSettingsStore` |
| `src/stores/matStore.ts` | MAT 数据状态 | `useMatStore` |

### 4.3 屏幕层

| 文件 | 职责 | 关键组件/Hook |
|------|------|---------------|
| `src/screens/LiveScreen/index.tsx` | 实时可视化主屏幕 | `LiveScreen`, `getMode()` |
| `src/screens/LiveScreen/LiveHUD.tsx` | 实时 HUD 覆盖层 | `LiveHUD` |
| `src/screens/LiveScreen/GaussianSplatWebView.tsx` | WebView 包装器 | `GaussianSplatWebView` |
| `src/screens/LiveScreen/useGaussianBridge.ts` | Gaussian Bridge Hook | `useGaussianBridge` |
| `src/screens/VitalsScreen/index.tsx` | 生命体征屏幕 | `VitalsScreen` |
| `src/screens/VitalsScreen/BreathingGauge.tsx` | 呼吸仪表盘 | `BreathingGauge` |
| `src/screens/VitalsScreen/HeartRateGauge.tsx` | 心率仪表盘 | `HeartRateGauge` |
| `src/screens/ZonesScreen/index.tsx` | 区域热力图屏幕 | `ZonesScreen` |
| `src/screens/ZonesScreen/FloorPlanSvg.tsx` | SVG 热力图渲染 | `FloorPlanSvg` |
| `src/screens/ZonesScreen/useOccupancyGrid.ts` | 占用网格 Hook | `useOccupancyGrid` |
| `src/screens/MATScreen/index.tsx` | MAT 主屏幕 | `MATScreen` |
| `src/screens/MATScreen/MatWebView.tsx` | MAT WebView | `MatWebView` |
| `src/screens/MATScreen/useMatBridge.ts` | MAT Bridge Hook | `useMatBridge` |
| `src/screens/SettingsScreen/index.tsx` | 设置屏幕 | `SettingsScreen` |

### 4.4 导航层

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/navigation/MainTabs.tsx` | 底部标签导航 | `MainTabs` |
| `src/navigation/RootNavigator.tsx` | 根导航器 | `RootNavigator` |
| `src/navigation/types.ts` | 导航类型定义 | `MainTabsParamList` |

### 4.5 常量定义

| 文件 | 职责 | 关键常量 |
|------|------|----------|
| `src/constants/api.ts` | API 路径 | `API_POSE_STATUS_PATH`, `API_POSE_FRAMES_PATH` |
| `src/constants/websocket.ts` | WebSocket 配置 | `WS_PATH`, `RECONNECT_DELAYS`, `MAX_RECONNECT_ATTEMPTS` |
| `src/constants/simulation.ts` | 模拟参数 | `SIMULATION_TICK_INTERVAL_MS`, `SIMULATION_GRID_SIZE` |

### 4.6 测试层

| 文件 | 职责 | 测试范围 |
|------|------|----------|
| `src/__tests__/screens/LiveScreen.test.tsx` | LiveScreen 单元测试 | 渲染、加载状态 |
| `src/__tests__/screens/VitalsScreen.test.tsx` | VitalsScreen 单元测试 | RSSI 历史、分类显示 |
| `src/__tests__/screens/MATScreen.test.tsx` | MATScreen 单元测试 | 渲染、连接状态 |
| `src/__tests__/screens/ZonesScreen.test.tsx` | ZonesScreen 单元测试 | 平面图、占用计数 |
| `src/__tests__/screens/SettingsScreen.test.tsx` | SettingsScreen 单元测试 | 各设置区块渲染 |
| `src/__tests__/services/ws.service.test.ts` | WebSocket 服务测试 | 连接、重连、消息处理 |
| `src/__tests__/services/api.service.test.ts` | API 服务测试 | GET/POST、错误处理 |
| `src/__tests__/services/rssi.service.test.ts` | RSSI 服务测试 | 扫描、订阅 |
| `src/__tests__/services/simulation.service.test.ts` | 模拟服务测试 | 数据生成 |
| `src/__tests__/stores/*.test.ts` | Store 测试 | 状态更新、持久化 |

### 4.7 E2E 测试层（目标目录）

| 文件 | 预期职责 | 当前状态 |
|------|----------|----------|
| `e2e/.maestro/config.yaml` | Maestro 全局配置 | 空文件 |
| `e2e/live_screen.yaml` | Live 屏幕 E2E 测试 | 空文件 |
| `e2e/vitals_screen.yaml` | Vitals 屏幕 E2E 测试 | 空文件 |
| `e2e/zones_screen.yaml` | Zones 屏幕 E2E 测试 | 空文件 |
| `e2e/mat_screen.yaml` | MAT 屏幕 E2E 测试 | 空文件 |
| `e2e/settings_screen.yaml` | Settings 屏幕 E2E 测试 | 空文件 |
| `e2e/offline_fallback.yaml` | 离线降级 E2E 测试 | 空文件 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 运行时依赖

```json
// package.json 关键依赖
{
  "expo": "~55.0.4",
  "react-native": "0.83.2",
  "react": "19.2.0",
  "@react-navigation/native": "^7.1.31",
  "@react-navigation/bottom-tabs": "^7.15.3",
  "zustand": "^5.0.11",
  "axios": "^1.13.6",
  "react-native-webview": "13.16.0",
  "react-native-reanimated": "4.2.1",
  "react-native-gesture-handler": "~2.30.0",
  "react-native-wifi-reborn": "^4.13.6",
  "@react-native-async-storage/async-storage": "2.2.0",
  "victory-native": "^41.20.2"
}
```

#### 5.1.2 开发依赖

```json
{
  "jest": "^30.2.0",
  "jest-expo": "^55.0.9",
  "@testing-library/react-native": "^13.3.3",
  "@testing-library/jest-native": "^5.4.3",
  "typescript": "~5.9.2"
}
```

### 5.2 与后端服务的交互

#### 5.2.1 WebSocket API

| 端点 | 方向 | 数据格式 | 描述 |
|------|------|----------|------|
| `ws://host/ws/sensing` | Server → Client | `SensingFrame` JSON | 实时传感帧流 |

#### 5.2.2 REST API

| 端点 | 方法 | 响应类型 | 描述 |
|------|------|----------|------|
| `/api/v1/pose/status` | GET | `PoseStatus` | 服务健康状态 |
| `/api/v1/pose/frames?limit=N` | GET | `HistoricalFrames` | 历史帧数据 |
| `/api/v1/pose/zones` | GET | `ZoneConfig[]` | 区域配置 |
| `/health` | GET | - | 健康检查 |

### 5.3 与原生平台的交互

| 平台 | 模块 | 用途 |
|------|------|------|
| Android | `react-native-wifi-reborn` | WiFi RSSI 扫描 (`loadWifiList`) |
| iOS | 模拟实现 | 返回固定值 (-60 dBm) |
| Web | 模拟实现 | 返回固定值 (-55, -72 dBm) |
| All | `react-native-webview` | 内嵌 HTML 渲染 |
| All | `react-native-reanimated` | 流畅动画（Worklet） |
| All | `react-native-gesture-handler` | 手势识别 |

### 5.4 项目内依赖

```
ui/mobile/e2e/
    │
    ├── 被测代码 ───────────────────────────────────────────────┐
    │                                                            │
    ▼                                                            ▼
ui/mobile/src/screens/* ◄────── ui/mobile/src/services/*
         │                              │
         │         ┌────────────────────┘
         │         │
         ▼         ▼
ui/mobile/src/stores/* ◄────── ui/mobile/src/types/*
         │
         ▼
ui/mobile/src/navigation/*
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 E2E 测试缺失（高优先级）

| 风险 | 影响 | 说明 |
|------|------|------|
| 所有 E2E 测试文件为空 | 无法验证用户流程 | 7 个 YAML 文件均为 0 字节 |
| 无 Maestro 配置 | 无法执行 E2E 测试 | `config.yaml` 为空 |
| 回归风险 | 代码变更可能破坏功能 | 无自动化保护 |

#### 6.1.2 测试覆盖不足

| 组件 | 单元测试 | E2E 测试 | 风险 |
|------|----------|----------|------|
| LiveScreen | ✅ 基础渲染 | ❌ 缺失 | WebView 交互未验证 |
| VitalsScreen | ✅ 基础渲染 | ❌ 缺失 | 仪表盘动画未验证 |
| ZonesScreen | ✅ 基础渲染 | ❌ 缺失 | 手势交互未验证 |
| MATScreen | ✅ 基础渲染 | ❌ 缺失 | WebView Bridge 未验证 |
| SettingsScreen | ✅ 基础渲染 | ❌ 缺失 | 持久化未 E2E 验证 |
| WebSocket 服务 | ✅ 已覆盖 | ❌ 缺失 | 真实连接未验证 |

#### 6.1.3 平台差异风险

| 平台 | 功能差异 | 风险 |
|------|----------|------|
| iOS | RSSI 扫描为模拟数据 | 真实环境行为未验证 |
| Web | RSSI 扫描为模拟数据 | 真实环境行为未验证 |
| Android | 需要 `ACCESS_FINE_LOCATION` 权限 | 权限拒绝处理未 E2E 测试 |

### 6.2 边界情况

#### 6.2.1 WebSocket 连接边界

```typescript
// ws.service.ts 边界处理
- 空 URL → 直接进入模拟模式
- 连接失败 → 指数退避重试（最大 5 级退避）
- 超过 10 次重试 → 永久切换到模拟模式
- 手动 disconnect → 关闭码 1000，停止重连
```

#### 6.2.2 数据边界

```typescript
// poseStore.ts
- RSSI 历史: RingBuffer 容量 60（约 30 秒 @ 500ms 间隔）
- 热力图网格: 20x20 = 400 单元格
- 人员位置: 最多 16 个（FloorPlanSvg 中 slice(0, 16)）
```

#### 6.2.3 WebView 边界

```typescript
// GaussianSplatWebView.tsx / MatWebView.tsx
- HTML 内嵌在 bundle 中（通过 metro require）
- 无外部网络依赖
- originWhitelist: ['*'] 允许所有来源
```

### 6.3 改进建议

#### 6.3.1 立即执行（高优先级）

1. **实现 Maestro E2E 测试**

```yaml
# e2e/live_screen.yaml 建议实现
appId: com.wifidensepose.mobile
---
- launchApp
- assertVisible: "WiFi-DensePose"
- assertVisible: "Loading live renderer"
- waitForAnimationToEnd:
    timeout: 10000
- tapOn: "Live"
- assertVisible: "RSSI"
- assertVisible: "LIVE"  # 或 SIMULATED
```

2. **配置 Maestro 环境**

```yaml
# e2e/.maestro/config.yaml 建议实现
appId: com.wifidensepose.mobile
name: WiFi-DensePose E2E
```

#### 6.3.2 短期改进（中优先级）

| 建议 | 目标文件 | 预期收益 |
|------|----------|----------|
| 添加屏幕截图对比测试 | `e2e/*.yaml` | 防止 UI 回归 |
| 实现离线/在线切换测试 | `e2e/offline_fallback.yaml` | 验证降级逻辑 |
| 添加 MAT 警报流程测试 | `e2e/mat_screen.yaml` | 验证关键业务 |
| 实现设置持久化验证 | `e2e/settings_screen.yaml` | 验证 AsyncStorage |

#### 6.3.3 长期改进（低优先级）

| 建议 | 说明 |
|------|------|
| 集成 CI/CD | 在 GitHub Actions 中运行 Maestro 测试 |
| 性能基准测试 | 测量 FPS、内存使用、启动时间 |
| 跨平台 E2E | 在 iOS Simulator 和 Android Emulator 上运行 |
| 视觉回归测试 | 使用 Percy 或 Chromatic 对比截图 |
| 测试数据工厂 | 创建可重复的测试数据生成器 |

#### 6.3.4 代码质量建议

| 文件 | 建议 | 优先级 |
|------|------|--------|
| `e2e/*.yaml` | 实现所有占位测试文件 | 高 |
| `src/services/ws.service.ts` | 添加连接质量指标（延迟、丢包） | 中 |
| `src/screens/*/index.tsx` | 添加错误边界和重试 UI | 中 |
| `src/stores/settingsStore.ts` | 添加设置验证（URL 格式） | 低 |

---

## 7. 附录

### 7.1 文件大小统计

```
ui/mobile/e2e/
├── .maestro/config.yaml          0 bytes
├── live_screen.yaml              0 bytes
├── vitals_screen.yaml            0 bytes
├── zones_screen.yaml             0 bytes
├── mat_screen.yaml               0 bytes
├── settings_screen.yaml          0 bytes
└── offline_fallback.yaml         0 bytes

总计: 0 字节（全部为空文件）
```

### 7.2 测试执行命令

```bash
# 单元测试
cd ui/mobile && npm test

# E2E 测试（需要实现后）
cd ui/mobile && maestro test e2e/

# 特定屏幕 E2E
cd ui/mobile && maestro test e2e/live_screen.yaml
```

### 7.3 相关文档

- Maestro 文档: https://maestro.mobile.dev/
- Expo Testing: https://docs.expo.dev/develop/unit-testing/
- React Native Testing Library: https://callstack.github.io/react-native-testing-library/

---

*文档生成时间: 2026-04-05*
*研究范围: ui/mobile/e2e 及其代码依赖*
*排除范围: README、docs、Docs 等文档目录*
