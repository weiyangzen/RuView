# ui/mobile/src/__tests__/screens 研究文档

## 1. 场景与职责

### 1.1 目录定位
`ui/mobile/src/__tests__/screens` 是 WiFi-DensePose Mobile 应用的屏幕组件测试目录，包含 5 个核心屏幕的单元测试文件。该应用是一个基于 WiFi CSI (Channel State Information) 的无线感知系统移动端界面，用于实时人体姿态检测、生命体征监测和灾难救援场景下的幸存者定位。

### 1.2 测试目标
测试覆盖以下 5 个核心屏幕组件：

| 测试文件 | 对应屏幕 | 核心职责 |
|---------|---------|---------|
| `LiveScreen.test.tsx` | LiveScreen | 3D 实时姿态渲染可视化 |
| `MATScreen.test.tsx` | MATScreen | 灾难救援场景下的幸存者检测与警报 |
| `SettingsScreen.test.tsx` | SettingsScreen | 应用配置管理（服务器、扫描、主题） |
| `VitalsScreen.test.tsx` | VitalsScreen | 生命体征数据展示（呼吸、心率） |
| `ZonesScreen.test.tsx` | ZonesScreen | 区域热力图与人员定位 |

### 1.3 架构上下文
```
┌─────────────────────────────────────────────────────────────────┐
│                        Mobile App (Expo)                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────┐ │
│  │ LiveScreen  │  │VitalsScreen │  │ZonesScreen  │  │MATScreen│ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └────┬────┘ │
│         │                │                │              │      │
│         └────────────────┴────────────────┴──────────────┘      │
│                              │                                  │
│                    ┌─────────┴─────────┐                        │
│                    │   usePoseStream   │                        │
│                    └─────────┬─────────┘                        │
│                              │                                  │
│                    ┌─────────┴─────────┐                        │
│                    │    wsService      │                        │
│                    │  (WebSocket/Sim)  │                        │
│                    └─────────┬─────────┘                        │
│                              │                                  │
└──────────────────────────────┼──────────────────────────────────┘
                               │
                    ┌──────────┴──────────┐
                    │  WiFi-DensePose     │
                    │   Backend Server    │
                    └─────────────────────┘
```

---

## 2. 功能点目的

### 2.1 LiveScreen 测试 (`LiveScreen.test.tsx`)

**目的**: 验证 3D 实时渲染屏幕的核心功能

**测试场景**:
- 模块导出验证：确保 `LiveScreen` 组件和默认导出存在
- 渲染稳定性：组件在 ThemeProvider 下能正常渲染不崩溃
- 加载状态：未就绪时显示 "Loading live renderer"

**业务价值**: 
- 该屏幕使用 Three.js 实现 3D Gaussian Splatting 人体渲染
- 支持 Web 和 Native 双平台（通过 `.web.tsx` 和 `.tsx` 分离实现）
- 实时显示 FPS、RSSI、置信度和人员数量

### 2.2 MATScreen 测试 (`MATScreen.test.tsx`)

**目的**: 验证灾难救援管理屏幕的功能

**测试场景**:
- 模块导出验证
- 渲染稳定性
- 连接状态横幅显示（SIMULATED DATA）

**业务价值**:
- MAT = Management and Tracking（管理与追踪）
- 集成 WebView 加载 MAT Dashboard HTML
- 支持幸存者检测、分诊状态（Triage）、警报生成
- 使用 `useMatBridge` 实现 WebView 双向通信

### 2.3 SettingsScreen 测试 (`SettingsScreen.test.tsx`)

**目的**: 验证设置屏幕的配置管理功能

**测试场景**:
- 模块导出验证
- 渲染稳定性
- 分区显示验证：SERVER、SENSING、ABOUT
- 版本信息显示

**业务价值**:
- 服务器 URL 配置与连接测试
- RSSI 扫描开关（Android 原生支持，iOS stub）
- 扫描间隔设置（1s/2s/5s）
- 主题切换（light/dark/system）

### 2.4 VitalsScreen 测试 (`VitalsScreen.test.tsx`)

**目的**: 验证生命体征监测屏幕

**测试场景**:
- 模块导出验证
- 渲染稳定性
- RSSI HISTORY 区域显示
- 分类标签显示（默认 ABSENT）
- 连接状态横幅

**业务价值**:
- 呼吸频率仪表盘（BreathingGauge）
- 心率代理仪表盘（HeartRateGauge）
- 实时 RSSI 历史折线图
- 方差、运动频带、呼吸频带、谱熵等指标卡片

### 2.5 ZonesScreen 测试 (`ZonesScreen.test.tsx`)

**目的**: 验证区域热力图屏幕

**测试场景**:
- 模块导出验证
- 渲染稳定性
- 楼层平面图标题显示
-  occupancy 计数（0 persons detected）
- 最后更新时间显示

**业务价值**:
- 20x20 网格信号场热力图可视化
- 人员位置标记（支持多点）
- 手势平移交互（Pan Gesture）
- 路由器位置标记

---

## 3. 具体技术实现

### 3.1 测试框架与配置

**测试栈**:
```javascript
// jest.config.js
{
  preset: 'jest-expo',
  setupFiles: ['<rootDir>/jest.setup.pre.js'],
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  transformIgnorePatterns: [
    'node_modules/(?!(expo|react-native|react-native-webview|react-native-reanimated|react-native-svg|...)/)',
  ],
}
```

**关键 Mock 配置** (`jest.setup.ts`):
- `@react-native-async-storage/async-storage`: 异步存储 mock
- `react-native-wifi-reborn`: WiFi 扫描模块 mock
- `react-native-reanimated`: 动画库 mock
- `react-native-webview`: WebView 组件 mock

### 3.2 通用 Mock 模式

所有测试文件遵循以下 Mock 模式：

```typescript
// 1. Pose Stream Hook Mock
jest.mock('@/hooks/usePoseStream', () => ({
  usePoseStream: () => ({
    connectionStatus: 'simulated' as const,
    lastFrame: null,
    isSimulated: true,
  }),
}));

// 2. React Native SVG Mock
jest.mock('react-native-svg', () => {
  const { View } = require('react-native');
  return {
    __esModule: true,
    default: View,
    Svg: View,
    Circle: View,
    // ... 其他组件映射到 View
  };
});
```

### 3.3 状态管理架构

**Zustand Store 分层**:

```typescript
// 1. PoseStore - 核心感知数据
interface PoseState {
  connectionStatus: ConnectionStatus;
  lastFrame: SensingFrame | null;
  rssiHistory: number[];
  features: FeatureSet | null;
  classification: Classification | null;
  signalField: SignalField | null;
}

// 2. MatStore - 灾难救援数据
interface MatState {
  events: DisasterEvent[];
  zones: ScanZone[];
  survivors: Survivor[];
  alerts: Alert[];
}

// 3. SettingsStore - 持久化配置
interface SettingsState {
  serverUrl: string;
  rssiScanEnabled: boolean;
  theme: Theme;
  alertSoundEnabled: boolean;
}
```

### 3.4 WebSocket 通信协议

**连接状态机**:
```
disconnected → connecting → connected
                    ↓
              simulated (fallback)
```

**帧数据结构** (`SensingFrame`):
```typescript
interface SensingFrame {
  timestamp: number;
  source: string;
  nodes: SensingNode[];           // ESP32 节点数据
  features: FeatureSet;           // CSI 特征
  classification: Classification; // 分类结果
  signal_field: SignalField;      // 信号场
  vital_signs?: VitalsData;       // 生命体征
  estimated_persons?: number;     // 估计人数
}
```

**自动重连策略**:
- 重连延迟序列: `[1000, 2000, 4000, 8000, 16000]` ms
- 最大重连次数: 10
- 重连耗尽后进入模拟模式

### 3.5 WebView Bridge 协议

**MAT Bridge 消息类型**:
```typescript
//  outgoing (Native → WebView)
type MatOutgoingMessage = 
  | { type: 'CREATE_EVENT'; payload: EventData }
  | { type: 'ADD_ZONE'; payload: ZoneData }
  | { type: 'FRAME_UPDATE'; payload: SensingFrame };

// incoming (WebView → Native)
type MatIncomingMessage = 
  | { type: 'READY' }
  | { type: 'SURVIVOR_DETECTED'; payload: Survivor }
  | { type: 'ALERT_GENERATED'; payload: Alert };
```

**Gaussian Bridge 消息类型**:
```typescript
type GaussianBridgeMessage = 
  | { type: 'READY' }
  | { type: 'FPS_TICK'; payload: { fps: number } }
  | { type: 'ERROR'; payload: { message: string } }
  | { type: 'FRAME_UPDATE'; payload: SensingFrame }; // outgoing
```

### 3.6 3D 渲染技术细节

**Web 平台** (`GaussianSplatWebView.web.tsx`):
- 基于 Three.js 的完整 3D 场景
- 多人体支持（MAX_PERSONS = 3）
- DensePose 风格的身体部位着色
- 实时动画：呼吸、心跳、运动
- 相机交互：拖拽旋转、滚轮缩放

**Native 平台** (`GaussianSplatWebView.tsx`):
- 使用 `react-native-webview` 加载 HTML
- 通过 `injectJavaScript` 发送帧数据
- 消息通过 `onMessage` 回调接收

### 3.7 热力图渲染技术

**FloorPlanSvg 实现**:
```typescript
// 20x20 网格，共 400 个单元格
const GRID_SIZE = 20;
const CELL_COUNT = 400;

// 颜色映射：蓝 → 青 → 绿 → 黄 → 红
function valueToColor(v: number): [r, g, b] {
  if (v < 0.5) {
    return [0, v * 2, 1 - v * 2];  // 蓝到青
  } else {
    return [(v - 0.5) * 2, 1 - (v - 0.5) * 2, 0];  // 青到红
  }
}
```

**动画实现**:
- 使用 `react-native-reanimated` 的 `useSharedValue`
- 500ms 过渡动画 (`withTiming`)
- 手势支持：`react-native-gesture-handler` 的 Pan

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件清单

```
ui/mobile/src/__tests__/screens/
├── LiveScreen.test.tsx      # 60 lines, 4 test cases
├── MATScreen.test.tsx       # 79 lines, 4 test cases
├── SettingsScreen.test.tsx  # 85 lines, 6 test cases
├── VitalsScreen.test.tsx    # 75 lines, 5 test cases
└── ZonesScreen.test.tsx     # 98 lines, 6 test cases
```

### 4.2 被测组件清单

```
ui/mobile/src/screens/
├── LiveScreen/
│   ├── index.tsx                    # 主组件 (142 lines)
│   ├── LiveHUD.tsx                  # HUD  overlay (164 lines)
│   ├── GaussianSplatWebView.tsx     # Native WebView (41 lines)
│   ├── GaussianSplatWebView.web.tsx # Web 3D渲染 (747 lines)
│   └── useGaussianBridge.ts         # Bridge Hook (97 lines)
├── MATScreen/
│   ├── index.tsx                    # 主组件 (136 lines)
│   ├── MatWebView.tsx               # WebView 包装 (26 lines)
│   ├── AlertList.tsx                # 警报列表 (41 lines)
│   ├── AlertCard.tsx                # 警报卡片 (84 lines)
│   ├── SurvivorCounter.tsx          # 幸存者计数 (89 lines)
│   └── useMatBridge.ts              # Bridge Hook (118 lines)
├── SettingsScreen/
│   ├── index.tsx                    # 主组件 (170 lines)
│   ├── ServerUrlInput.tsx           # URL输入 (102 lines)
│   ├── RssiToggle.tsx               # RSSI开关 (36 lines)
│   └── ThemePicker.tsx              # 主题选择 (47 lines)
├── VitalsScreen/
│   ├── index.tsx                    # 主组件 (206 lines)
│   ├── BreathingGauge.tsx           # 呼吸仪表盘 (63 lines)
│   ├── HeartRateGauge.tsx           # 心率仪表盘 (76 lines)
│   └── MetricCard.tsx               # 指标卡片 (111 lines)
└── ZonesScreen/
    ├── index.tsx                    # 主组件 (82 lines)
    ├── FloorPlanSvg.tsx             # 热力图SVG (201 lines)
    ├── ZoneLegend.tsx               # 图例 (54 lines)
    └── useOccupancyGrid.ts          # 网格数据Hook (109 lines)
```

### 4.3 核心依赖文件

```
ui/mobile/src/
├── hooks/
│   └── usePoseStream.ts             # WebSocket 订阅 Hook (32 lines)
├── stores/
│   ├── poseStore.ts                 # 感知数据状态 (71 lines)
│   ├── matStore.ts                  # MAT状态 (74 lines)
│   └── settingsStore.ts             # 设置状态 (47 lines)
├── services/
│   ├── ws.service.ts                # WebSocket服务 (165 lines)
│   ├── api.service.ts               # HTTP API服务 (92 lines)
│   └── simulation.service.ts        # 模拟数据生成
├── types/
│   ├── sensing.ts                   # 感知类型定义 (75 lines)
│   └── mat.ts                       # MAT类型定义 (93 lines)
├── components/
│   ├── ConnectionBanner.tsx         # 连接状态横幅 (70 lines)
│   ├── SparklineChart.tsx           # 迷你图表 (64 lines)
│   └── GaugeArc.tsx                 # 仪表盘弧形 (117 lines)
└── utils/
    ├── colorMap.ts                  # 颜色映射 (21 lines)
    ├── formatters.ts                # 格式化函数 (34 lines)
    └── ringBuffer.ts                # 环形缓冲区 (48 lines)
```

### 4.4 配置文件

```
ui/mobile/
├── jest.config.js                   # Jest 配置
├── jest.setup.ts                    # 测试初始化 (24 lines)
├── jest.setup.pre.js                # 预初始化 (38 lines)
├── tsconfig.json                    # TypeScript 配置
└── package.json                     # 依赖定义
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 版本 | 用途 |
|-----|------|------|
| react-native | 0.83.2 | 核心框架 |
| expo | ~55.0.4 | 开发平台 |
| react-native-webview | 13.16.0 | WebView 组件 |
| react-native-reanimated | 4.2.1 | 动画引擎 |
| react-native-svg | 15.15.3 | SVG 渲染 |
| react-native-gesture-handler | ~2.30.0 | 手势处理 |
| zustand | ^5.0.11 | 状态管理 |
| axios | ^1.13.6 | HTTP 客户端 |
| three | ^0.183.2 | 3D 渲染 (Web) |
| @react-navigation/bottom-tabs | ^7.15.3 | 导航 |

### 5.2 测试依赖

| 依赖 | 版本 | 用途 |
|-----|------|------|
| jest | ^30.2.0 | 测试框架 |
| jest-expo | ^55.0.9 | Expo Jest 预设 |
| @testing-library/react-native | ^13.3.3 | 组件测试工具 |
| @testing-library/jest-native | ^5.4.3 | 自定义匹配器 |

### 5.3 外部服务接口

**WebSocket 端点**:
```
ws://{host}/ws/sensing
```

**REST API 端点**:
```
GET  /api/v1/pose/status      # 服务状态
GET  /api/v1/pose/frames      # 历史帧数据
GET  /api/v1/pose/zones       # 区域配置
GET  /health                  # 健康检查
```

### 5.4 原生模块依赖

**Android**:
- `react-native-wifi-reborn`: WiFi RSSI 扫描

**iOS**:
- WiFi 扫描受限，使用 stub 数据

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖不足

| 风险项 | 严重程度 | 描述 |
|-------|---------|------|
| 无交互测试 | 中 | 所有测试仅验证渲染，无用户交互测试 |
| 无 WebSocket 测试 | 高 | 核心数据流未测试，依赖 Mock |
| 无错误边界测试 | 中 | ErrorBoundary 行为未验证 |
| 无动画测试 | 低 | Reanimated 动画依赖 Mock |

#### 6.1.2 代码级风险

**WebView Bridge 风险**:
```typescript
// 风险：JSON 解析失败未处理
const onMessage = (event: WebViewMessageEvent) => {
  const data = JSON.parse(event.nativeEvent.data); // 可能抛出
};
```

**内存泄漏风险**:
```typescript
// LiveScreen 中 useEffect 缺少 cleanup
useEffect(() => {
  import('./GaussianSplatWebView.web').then((mod) => {
    setViewer(() => mod.GaussianSplatWebViewWeb);
  });
}, [onError]); // 动态导入无取消机制
```

**类型安全漏洞**:
```typescript
// MATScreen 中的类型守卫仅检查部分字段
const isAlert = (value: unknown): value is Alert => {
  return typeof record.id === 'string' && typeof record.message === 'string';
  // 未验证其他必填字段
};
```

### 6.2 边界条件

#### 6.2.1 数据边界

| 边界条件 | 当前处理 | 潜在问题 |
|---------|---------|---------|
| RSSI = -100 dBm | 显示 "-- dBm" | 无 |
| 人数 > 3 | 截断至 MAX_PERSONS | 无提示 |
| 网格值 > 400 | 截断处理 | FloorPlanSvg 可能越界 |
| WebSocket 断连 | 自动降级到模拟模式 | 用户无感知 |

#### 6.2.2 平台边界

| 平台 | 限制 |
|-----|------|
| iOS | WiFi 扫描不可用，使用 stub |
| Web | 完整 3D 渲染支持 |
| Android | 需要位置权限 for WiFi 扫描 |

### 6.3 改进建议

#### 6.3.1 测试改进

```typescript
// 建议 1: 添加交互测试
it('toggles HUD visibility on press', () => {
  const { getByTestId } = render(<LiveScreen />);
  const hud = getByTestId('hud-container');
  fireEvent.press(hud);
  expect(hud).toHaveStyle({ opacity: 0 });
});

// 建议 2: 添加 WebSocket 集成测试
it('receives and displays frame data', async () => {
  const mockFrame = createMockFrame({ rssi: -50 });
  wsService.emit('message', mockFrame);
  await waitFor(() => {
    expect(screen.getByText('-50 dBm')).toBeTruthy();
  });
});

// 建议 3: 添加错误边界测试
it('displays error fallback on WebView crash', () => {
  jest.spyOn(console, 'error').mockImplementation(() => {});
  const { getByText } = render(<LiveScreen />);
  // 模拟 WebView 错误
  expect(getByText('Live visualization failed')).toBeTruthy();
});
```

#### 6.3.2 代码改进

**改进 1: 增强类型守卫**
```typescript
// 建议：使用 zod 进行运行时验证
import { z } from 'zod';

const AlertSchema = z.object({
  id: z.string(),
  survivor_id: z.string(),
  priority: z.nativeEnum(AlertPriority),
  title: z.string(),
  message: z.string(),
  // ... 其他字段
});

const isAlert = (value: unknown): value is Alert => {
  return AlertSchema.safeParse(value).success;
};
```

**改进 2: 添加加载超时处理**
```typescript
// LiveScreen 中添加超时逻辑
useEffect(() => {
  const timeout = setTimeout(() => {
    if (!ready) {
      setError('Renderer initialization timeout');
    }
  }, 10000);
  return () => clearTimeout(timeout);
}, [ready]);
```

**改进 3: 优化重连策略**
```typescript
// ws.service.ts 中添加指数退避 jitter
private getReconnectDelay(): number {
  const base = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
  const jitter = Math.random() * 1000;
  return base + jitter;
}
```

#### 6.3.3 架构改进

| 改进项 | 优先级 | 描述 |
|-------|-------|------|
| E2E 测试 | 高 | 使用 Detox 或 Appium 添加端到端测试 |
| 性能测试 | 中 | 3D 渲染帧率监控、内存泄漏检测 |
| 可视化回归测试 | 中 | 使用 Loki 或 Chromatic |
| 测试数据工厂 | 中 | 使用 factory.ts 生成 Mock 数据 |
| 契约测试 | 低 | 验证前后端 API 契约 |

### 6.4 监控建议

```typescript
// 建议添加性能监控
const usePerformanceMonitor = (componentName: string) => {
  useEffect(() => {
    const start = performance.now();
    return () => {
      const duration = performance.now() - start;
      analytics.track('component_lifecycle', {
        component: componentName,
        duration,
      });
    };
  }, [componentName]);
};
```

---

## 7. 总结

`ui/mobile/src/__tests__/screens` 目录包含 WiFi-DensePose Mobile 应用 5 个核心屏幕的基础单元测试。测试主要验证组件渲染稳定性和模块导出正确性，但缺乏交互测试、集成测试和错误场景测试。

**核心发现**:
1. 测试覆盖率有限，主要聚焦渲染测试
2. WebSocket 和 WebView 通信依赖 Mock，未测试真实交互
3. 状态管理使用 Zustand，架构清晰
4. 跨平台支持完善（Web/Native 分离实现）
5. 3D 渲染和热力图可视化实现复杂

**建议优先级**:
1. 添加用户交互测试
2. 添加 WebSocket 集成测试
3. 使用运行时类型验证（zod）
4. 添加 E2E 测试覆盖核心用户流程
5. 实施性能监控
