# ui/mobile/src/screens 目录研究文档

## 1. 场景与职责

`ui/mobile/src/screens` 目录是 WiFi-DensePose 移动应用的核心 UI 层，负责实现五大功能屏幕的渲染与交互逻辑。该目录采用 React Native + TypeScript 技术栈，服务于 WiFi 信号感知与人体姿态估计系统的移动端可视化需求。

### 1.1 核心职责

- **实时数据可视化**: 通过 WebSocket 接收 CSI (Channel State Information) 感知数据，实时渲染 3D 人体姿态、生命体征、信号热力图
- **灾难救援辅助 (MAT)**: 提供 Mass Casualty Triage (大规模伤亡分类) 功能，支持幸存者检测、区域划分、警报生成
- **多平台适配**: 支持 iOS/Android 原生平台与 Web 平台的跨平台渲染
- **交互式配置**: 提供服务器连接、RSSI 扫描、主题切换等设置功能

### 1.2 应用场景

| 屏幕 | 应用场景 |
|------|----------|
| LiveScreen | 实时监控 WiFi 信号覆盖区域内的人体姿态与位置 |
| VitalsScreen | 监测呼吸频率、心率等生命体征指标 |
| ZonesScreen | 可视化展示房间 occupancy 热力图与人员分布 |
| MATScreen | 地震/塌方等灾难现场的幸存者搜索与分类救援 |
| SettingsScreen | 应用配置与系统状态管理 |

---

## 2. 功能点目的

### 2.1 LiveScreen - 实时 3D 姿态可视化

**目的**: 通过 3D Gaussian Splatting 技术实时渲染 WiFi 信号感知到的人体姿态

**核心功能**:
- 平台自适应渲染 (Native WebView vs Web Canvas)
- 多人体支持 (最多 3 人同时渲染)
- 实时 FPS 监控与连接状态显示
- 基于 CSI 特征值的姿态动画驱动

**技术亮点**:
- 使用 Three.js 实现 3D 渲染管线
- COCO 骨骼模型 (17 个关键点)
- DensePose 风格的身体部位着色
- 呼吸/运动频带驱动的动画插值

### 2.2 VitalsScreen - 生命体征监测

**目的**: 展示从 WiFi 信号中提取的生命体征数据

**核心功能**:
- 呼吸频率仪表盘 (0-30 BPM)
- 心率代理仪表盘 (40-120 BPM)
- RSSI 历史趋势图
- 信号特征指标展示 (方差、运动频带、呼吸频带、谱熵)

**数据流**:
```
WebSocket Frame -> poseStore -> 特征提取 -> 仪表盘组件
```

### 2.3 ZonesScreen - 区域热力图

**目的**: 2D 平面可视化展示信号覆盖与人员位置

**核心功能**:
- 20x20 网格信号热力图 (颜色映射: 蓝->绿->黄->红)
- 人员位置标记 (圆圈标记)
- 手势拖拽平移交互
- 路由器位置指示

### 2.4 MATScreen - 灾难救援管理

**目的**: 提供灾难现场的数字化救援辅助工具

**核心功能**:
- 灾难事件创建与管理
- 扫描区域划分 (矩形/圆形)
- 幸存者检测与分类 (START 分类法: Immediate/Delayed/Minor/Deceased)
- 实时警报生成与展示
- 幸存者计数与统计

**Triage 分类逻辑**:
- Immediate (红色): 呼吸<10 或 >35, 心率>150
- Delayed (黄色): 呼吸 8-34, 需要救援但不紧急
- Minor (绿色): 生命体征稳定
- Deceased (黑色): 无生命迹象

### 2.5 SettingsScreen - 系统配置

**目的**: 应用参数配置与状态管理

**核心功能**:
- 服务器 URL 配置与连接测试
- RSSI 扫描开关 (Android 原生支持)
- 扫描间隔设置 (1s/2s/5s)
- 主题切换 (light/dark/system)

---

## 3. 具体技术实现

### 3.1 关键数据流架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        Data Flow Architecture                    │
└─────────────────────────────────────────────────────────────────┘

  ┌──────────────┐     WebSocket      ┌─────────────────────────┐
  │  WS Server   │ ◄────────────────► │      ws.service.ts      │
  │  (Rust/Go)   │   /ws/sensing      │    (单例服务)            │
  └──────────────┘                    └───────────┬─────────────┘
                                                  │
                          ┌───────────────────────┼───────────────────────┐
                          │                       │                       │
                          ▼                       ▼                       ▼
                  ┌───────────────┐      ┌───────────────┐      ┌───────────────┐
                  │   poseStore   │      │   matStore    │      │ settingsStore │
                  │  (Zustand)    │      │  (Zustand)    │      │  (Persist)    │
                  └───────┬───────┘      └───────┬───────┘      └───────────────┘
                          │                       │
          ┌───────────────┼───────────────┐       │
          │               │               │       │
          ▼               ▼               ▼       ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐  ┌──────────┐
    │ LiveScreen│   │VitalsScreen│  │ZonesScreen│  │MATScreen │
    └──────────┘   └──────────┘   └──────────┘  └──────────┘
```

### 3.2 WebSocket 通信协议

**连接管理** (`ws.service.ts`):
```typescript
// 重连策略: 指数退避 [1000, 2000, 4000, 8000, 16000]ms
// 最大重连次数: 10 次
// 降级策略: 连接失败后进入模拟模式

class WsService {
  private ws: WebSocket | null = null;
  private reconnectAttempt = 0;
  private listeners = new Set<FrameListener>();
  
  connect(url: string): void {
    const endpoint = this.buildWsUrl(url); // ws://host/ws/sensing
    // ... 连接逻辑
  }
}
```

**消息格式** (`types/sensing.ts`):
```typescript
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'live' | 'simulated';
  nodes: SensingNode[];           // ESP32 节点数据
  features: FeatureSet;           // CSI 特征
  classification: Classification; // 运动分类
  signal_field: SignalField;      // 信号热力图
  vital_signs?: VitalsData;       // 生命体征
  estimated_persons?: number;     // 估计人数
}
```

### 3.3 WebView Bridge 通信机制

**Native 端** (`useGaussianBridge.ts`):
```typescript
type GaussianBridgeMessageType = 'READY' | 'FPS_TICK' | 'ERROR';

export const useGaussianBridge = (webViewRef: RefObject<WebView | null>) => {
  const sendFrame = useCallback((frame: SensingFrame) => {
    send({ type: 'FRAME_UPDATE', payload: frame });
  }, [send]);
  
  const onMessage = useCallback((event: WebViewMessageEvent) => {
    // 处理来自 WebView 的消息
  }, []);
};
```

**WebView 端** (`gaussian-splats.html`):
```javascript
// 消息路由
const routeMessage = (event) => {
  if (message.type === 'FRAME_UPDATE') {
    renderer.update(payload);
  } else if (message.type === 'RESIZE') {
    renderer.resize(width, height);
  }
};

// FPS 报告
const reportFps = () => {
  postMessageToRN({ type: 'FPS_TICK', payload: { fps } });
};
```

### 3.4 3D 渲染管线 (Web 平台)

**GaussianSplatWebViewWeb.tsx** 实现细节:

```typescript
// 场景初始化
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x080c16);
scene.fog = new THREE.FogExp2(0x080c16, 0.018);

// 相机设置
const camera = new THREE.PerspectiveCamera(45, W() / H(), 0.1, 200);
camera.position.set(0, 1.4, 3.5);

// 多人体渲染 (MAX_PERSONS = 3)
const bodies: BodyGroup[] = Array.from({ length: MAX_PERSONS }, (_, i) =>
  createBodyGroup(scene, i)
);

// 动画循环
const animate = () => {
  // 1. 更新相机位置
  // 2. 计算目标关键点 (基于呼吸/运动频带)
  // 3. 平滑插值 (lerp)
  // 4. 更新骨骼位置
  // 5. 渲染场景
};
```

**关键点插值算法**:
```typescript
// 呼吸动画
const bFreq = 0.25 + bPow * 0.5;
const bAmp = 0.004 + bPow * 0.008;
const bPhase = Math.sin(t * bFreq * Math.PI * 2 + phOff);
if (i >= 5 && i <= 10) ay += bPhase * bAmp; // 上半身

// 平滑插值
const lerpA = 0.04;
lerp3(body.smoothKps[i], body.targetKps[i], lerpA);
```

### 3.5 热力图渲染 (ZonesScreen)

**数据转换** (`useOccupancyGrid.ts`):
```typescript
const GRID_SIZE = 20;
const CELL_COUNT = GRID_SIZE * GRID_SIZE;

export const useOccupancyGrid = (signalField: SignalField | null) => {
  const gridValues = useMemo(() => {
    // 将信号值归一化到 [0, 1]
    return normalized;
  }, [signalField?.values]);
  
  const personPositions = useMemo(() => {
    // 从 classification 提取人员位置
    return positions.slice(0, 16); // 最多 16 人
  }, [classification]);
};
```

**颜色映射** (`colorMap.ts`):
```typescript
export function valueToColor(v: number): [number, number, number] {
  const clamped = Math.max(0, Math.min(1, v));
  if (clamped < 0.5) {
    // 蓝色 -> 青色 -> 绿色
    const t = clamped * 2;
    return [0, t, 1 - t];
  } else {
    // 绿色 -> 黄色 -> 红色
    const t = (clamped - 0.5) * 2;
    return [t, 1 - t, 0];
  }
}
```

### 3.6 MAT 数据模型

**类型定义** (`types/mat.ts`):
```typescript
export enum TriageStatus {
  Immediate = 0,  // 红色 - 立即救援
  Delayed = 1,    // 黄色 - 延迟救援
  Minor = 2,      // 绿色 - 轻伤
  Deceased = 3,   // 黑色 - 死亡
  Unknown = 4,    // 灰色 - 未知
}

export interface Survivor {
  id: string;
  zone_id: string;
  x: number;
  y: number;
  depth: number;
  triage_status: TriageStatus;
  confidence: number;
  breathing_rate: number;
  heart_rate: number;
}

export interface Alert {
  id: string;
  priority: AlertPriority;
  message: string;
  triage_status: TriageStatus;
  location_x: number;
  location_y: number;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 屏幕组件文件结构

```
ui/mobile/src/screens/
├── LiveScreen/
│   ├── index.tsx                    # 主屏幕组件
│   ├── LiveHUD.tsx                  # HUD 叠加层
│   ├── GaussianSplatWebView.tsx     # Native WebView 封装
│   ├── GaussianSplatWebView.web.tsx # Web 平台 3D 渲染
│   └── useGaussianBridge.ts         # WebView 通信 Hook
├── MATScreen/
│   ├── index.tsx                    # 主屏幕组件
│   ├── AlertCard.tsx                # 警报卡片
│   ├── AlertList.tsx                # 警报列表
│   ├── MatWebView.tsx               # MAT 地图 WebView
│   ├── SurvivorCounter.tsx          # 幸存者计数器
│   └── useMatBridge.ts              # MAT 通信 Hook
├── VitalsScreen/
│   ├── index.tsx                    # 主屏幕组件
│   ├── BreathingGauge.tsx           # 呼吸仪表盘
│   ├── HeartRateGauge.tsx           # 心率仪表盘
│   └── MetricCard.tsx               # 指标卡片
├── ZonesScreen/
│   ├── index.tsx                    # 主屏幕组件
│   ├── FloorPlanSvg.tsx             # SVG 热力图
│   ├── ZoneLegend.tsx               # 图例组件
│   └── useOccupancyGrid.ts          # 网格数据 Hook
└── SettingsScreen/
    ├── index.tsx                    # 主屏幕组件
    ├── RssiToggle.tsx               # RSSI 开关
│   ├── ServerUrlInput.tsx           # 服务器输入
│   └── ThemePicker.tsx              # 主题选择
```

### 4.2 核心依赖文件

```
ui/mobile/src/
├── hooks/
│   └── usePoseStream.ts             # WebSocket 数据流 Hook
├── stores/
│   ├── poseStore.ts                 # 姿态数据状态管理
│   ├── matStore.ts                  # MAT 数据状态管理
│   └── settingsStore.ts             # 设置状态管理
├── services/
│   ├── ws.service.ts                # WebSocket 服务
│   ├── api.service.ts               # HTTP API 服务
│   └── simulation.service.ts        # 模拟数据生成
├── types/
│   ├── sensing.ts                   # 感知数据类型
│   └── mat.ts                       # MAT 数据类型
└── components/
    ├── ConnectionBanner.tsx         # 连接状态横幅
    ├── GaugeArc.tsx                 # 仪表盘弧形
    ├── SparklineChart.tsx           # 迷你图表
    ├── ModeBadge.tsx                # 模式徽章
    └── StatusDot.tsx                # 状态指示点
```

### 4.3 关键代码引用

**LiveScreen 渲染流程**:
```typescript
// LiveScreen/index.tsx
export const LiveScreen = () => {
  const { lastFrame, connectionStatus, isSimulated } = usePoseStream();
  
  // 平台自适应渲染
  return (
    <View style={styles.container}>
      {isWeb ? (
        <WebLiveViewer frame={lastFrame} ... />
      ) : (
        <NativeLiveViewer frame={lastFrame} ... />
      )}
      <LiveHUD connectionStatus={connectionStatus} ... />
    </View>
  );
};
```

**MATScreen 初始化流程**:
```typescript
// MATScreen/index.tsx
useEffect(() => {
  if (!ready || seededRef.current) return;
  
  // 创建训练事件
  createEvent({ type: 'earthquake', ... });
  
  // 添加扫描区域
  addZone({ name: 'Zone A', zone_type: 'rectangle', ... });
  addZone({ name: 'Zone B', zone_type: 'circle', ... });
  
  seededRef.current = true;
}, [ready]);
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 版本 | 用途 |
|------|------|------|
| react-native | 0.72+ | 核心框架 |
| react-native-webview | 13.x | WebView 渲染 |
| react-native-reanimated | 3.x | 动画引擎 |
| react-native-gesture-handler | 2.x | 手势处理 |
| react-native-svg | 14.x | SVG 渲染 |
| @react-navigation/bottom-tabs | 6.x | 底部导航 |
| zustand | 4.x | 状态管理 |
| three | 0.165+ | 3D 渲染 (Web) |
| axios | 1.x | HTTP 请求 |

### 5.2 原生模块依赖

**Android**:
- `react-native-wifi-reborn`: WiFi RSSI 扫描
- `react-native-async-storage`: 本地存储

**iOS**:
- 受限的 RSSI 扫描能力 (使用 stub 数据)
- 与 Android 共享相同的 TypeScript 接口

### 5.3 后端服务交互

**WebSocket 端点**:
```
ws://{host}/ws/sensing
```

**REST API 端点**:
```
GET  /api/v1/pose/status    # 服务状态
GET  /api/v1/pose/frames    # 历史帧数据
GET  /api/v1/pose/zones     # 区域配置
GET  /health                # 健康检查
```

### 5.4 模块间依赖关系

```
screens/*
  ├──► hooks/usePoseStream
  │     └──► services/ws.service
  │           └──► services/simulation.service (fallback)
  ├──► stores/poseStore (Zustand)
  ├──► stores/matStore (Zustand)
  ├──► stores/settingsStore (Zustand + Persist)
  ├──► components/* (共享 UI 组件)
  └──► theme/* (主题配置)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 WebView 内存泄漏风险

**问题**: `GaussianSplatWebViewWeb.tsx` 中 Three.js 场景未完全清理

**代码位置**:
```typescript
// GaussianSplatWebView.web.tsx:284-296
const cleanup = useCallback(() => {
  const s = sceneRef.current;
  if (!s) return;
  cancelAnimationFrame(s.animId);
  s.renderer.dispose();
  // 缺少: 材质/几何体遍历清理
}, []);
```

**建议**:
```typescript
// 添加完整清理逻辑
scene.traverse((obj) => {
  if (obj.geometry) obj.geometry.dispose();
  if (obj.material) {
    const mats = Array.isArray(obj.material) ? obj.material : [obj.material];
    mats.forEach(m => m.dispose());
  }
});
```

#### 6.1.2 WebSocket 重连风暴

**问题**: 网络不稳定时可能产生频繁重连

**缓解措施**: 已实现指数退避策略，但最大重连次数 (10 次) 后直接进入模拟模式，可能掩盖真实连接问题。

#### 6.1.3 类型安全边界

**问题**: MAT 消息处理存在类型断言

**代码位置**:
```typescript
// MATScreen/index.tsx:16-32
const isAlert = (value: unknown): value is Alert => {
  // 运行时类型检查，可能遗漏字段验证
};
```

### 6.2 性能边界

| 指标 | 当前值 | 边界说明 |
|------|--------|----------|
| 最大渲染人数 | 3 人 | LiveScreen 硬编码限制 |
| 热力图网格 | 20x20 | 400 个单元格，受限于 SVG 性能 |
| RSSI 历史 | 60 点 | RingBuffer 容量限制 |
| WebSocket 重连 | 10 次 | 超过后进入模拟模式 |
| 模拟帧率 | 100ms | SIMULATION_TICK_INTERVAL_MS |

### 6.3 平台差异

| 功能 | Android | iOS | Web |
|------|---------|-----|-----|
| RSSI 扫描 | ✅ 完整 | ⚠️ Stub | ❌ 不支持 |
| WebView 3D | ✅ 支持 | ✅ 支持 | ✅ 原生 Three.js |
| 原生手势 | ✅ 支持 | ✅ 支持 | ⚠️ 鼠标/触摸 |
| 后台运行 | ⚠️ 受限 | ⚠️ 受限 | ❌ 不支持 |

### 6.4 改进建议

#### 6.4.1 架构层面

1. **引入 React Query/SWR**: 替换直接使用 Zustand 的异步数据管理，提供更好的缓存与重试机制

2. **Web Worker 卸载**: 将 Three.js 渲染逻辑移至 Web Worker，避免阻塞主线程

3. **虚拟列表优化**: MATScreen 的 AlertList 在长列表场景下需要虚拟化

#### 6.4.2 功能增强

1. **多语言支持**: 当前仅支持英文，需引入 i18n 框架

2. **离线模式**: 添加数据本地缓存，支持离线查看历史数据

3. **导出功能**: 支持将感知数据导出为 CSV/JSON

#### 6.4.3 代码质量

1. **测试覆盖率**: 当前测试主要为冒烟测试，需增加单元测试与集成测试

2. **Storybook**: 引入组件文档与可视化测试

3. **E2E 测试**: 使用 Detox 或 Appium 进行端到端测试

#### 6.4.4 安全加固

1. **WebView CSP**: 当前 CSP 配置较宽松，需收紧脚本来源

2. **证书校验**: WebSocket 连接应支持证书固定 (Certificate Pinning)

3. **输入验证**: ServerUrlInput 需要更严格的 URL 校验，防止 SSRF

### 6.5 监控与诊断

建议添加以下监控指标:

```typescript
// 建议添加到 ws.service.ts
interface ConnectionMetrics {
  connectionAttempts: number;
  successfulConnections: number;
  averageLatency: number;
  frameDropRate: number;
  lastError?: string;
}
```

---

## 7. 附录

### 7.1 文件清单

**Screens 目录** (28 个文件):
- LiveScreen/: 5 个文件
- MATScreen/: 6 个文件
- VitalsScreen/: 4 个文件
- ZonesScreen/: 4 个文件
- SettingsScreen/: 4 个文件

**测试覆盖**:
- LiveScreen.test.tsx
- MATScreen.test.tsx
- VitalsScreen.test.tsx
- ZonesScreen.test.tsx
- SettingsScreen.test.tsx

### 7.2 关键配置常量

```typescript
// constants/simulation.ts
export const SIMULATION_TICK_INTERVAL_MS = 100;
export const SIMULATION_GRID_SIZE = 20;

// constants/websocket.ts
export const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
export const MAX_RECONNECT_ATTEMPTS = 10;

// stores/poseStore.ts
const MAX_RSSI_HISTORY = 60;
```

---

*文档生成时间: 2026-04-05*
*研究范围: ui/mobile/src/screens 及其直接依赖*
*执行器: kimi (k2p5)*
