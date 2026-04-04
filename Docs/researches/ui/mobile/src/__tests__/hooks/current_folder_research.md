# ui/mobile/src/__tests__/hooks 深度研究文档

**研究范围**: `ui/mobile/src/__tests__/hooks/` 目录下的测试文件及其对应的被测 Hooks 实现、依赖服务和调用方上下文。

**研究执行器**: kimi (k2p5)  
**文档生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`ui/mobile/src/__tests__/hooks/` 是 WiFi DensePose 移动端 UI 项目的 **React Hooks 单元测试目录**，包含 3 个测试文件，对应 5 个业务 Hooks 中的 3 个核心数据流 Hooks：

| 测试文件 | 被测 Hook | 职责领域 |
|---------|----------|---------|
| `usePoseStream.test.ts` | `usePoseStream` | WebSocket 姿态数据流管理 |
| `useRssiScanner.test.ts` | `useRssiScanner` | WiFi RSSI 扫描控制 |
| `useServerReachability.test.ts` | `useServerReachability` | 服务器健康状态检测 |

### 1.2 业务场景

本项目是一个基于 WiFi CSI (Channel State Information) 的无线感知系统移动端应用，核心功能包括：

1. **实时姿态流展示**: 通过 WebSocket 接收服务端传来的感知帧数据（人体姿态、生命体征、信号场）
2. **WiFi 信号扫描**: 扫描周围 WiFi 网络的 RSSI 值用于定位或环境感知
3. **服务器连通性监控**: 定时检测后端服务健康状态，提供连接质量反馈

### 1.3 Hook 架构角色

```
┌─────────────────────────────────────────────────────────────────┐
│                        React Native UI Layer                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ LiveScreen  │  │VitalsScreen │  │      MATScreen          │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
│         │                │                     │                │
│         └────────────────┼─────────────────────┘                │
│                          ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Custom Hooks (被测对象)                      │   │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐ │   │
│  │  │usePoseStream │ │useRssiScanner│ │useServerReachability│ │   │
│  │  └──────┬───────┘ └──────┬───────┘ └────────┬─────────┘ │   │
│  └─────────┼────────────────┼──────────────────┼───────────┘   │
│            ▼                ▼                  ▼                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Service Layer                         │   │
│  │  ┌──────────┐ ┌───────────┐ ┌────────────────────────┐  │   │
│  │  │wsService │ │rssiService│ │      apiService        │  │   │
│  │  └──────────┘ └───────────┘ └────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 usePoseStream - 姿态数据流 Hook

**目的**: 管理 WebSocket 连接生命周期，将实时感知数据流桥接到 React 组件。

**核心功能**:
- 自动建立/断开 WebSocket 连接
- 订阅感知帧数据并更新 Zustand Store
- 提供连接状态、最新帧、模拟模式标识

**返回值** (`UsePoseStreamResult`):
```typescript
{
  connectionStatus: 'disconnected' | 'connecting' | 'connected' | 'simulated';
  lastFrame: SensingFrame | null;
  isSimulated: boolean;
}
```

### 2.2 useRssiScanner - WiFi 扫描 Hook

**目的**: 根据用户设置控制 WiFi RSSI 扫描的启停，暴露扫描结果。

**核心功能**:
- 监听设置 Store 中的 `rssiScanEnabled` 开关
- 启用时启动周期性扫描，禁用时停止
- 返回扫描到的 WiFi 网络列表和扫描状态

**返回值**:
```typescript
{
  networks: WifiNetwork[];  // { ssid, bssid?, level }
  isScanning: boolean;
}
```

### 2.3 useServerReachability - 服务器可达性 Hook

**目的**: 周期性检测后端服务器健康状态，测量网络延迟。

**核心功能**:
- 每 10 秒执行一次健康检查
- 计算请求往返延迟
- 提供可达性状态和延迟毫秒数

**返回值** (`ServerReachability`):
```typescript
{
  reachable: boolean;
  latencyMs: number | null;
}
```

### 2.4 测试文件的设计意图

测试文件采用 **"模块形状测试"** 策略，而非深度集成测试：

- **不测试 React 组件渲染**: 避免复杂的 React Testing Library 配置
- **验证模块导出**: 确保 Hook 函数、接口类型正确导出
- **Mock 外部依赖**: 服务层使用 Jest mock，Store 使用实际实现
- **验证依赖契约**: 确保 Hook 与 Store、Service 的交互契约稳定

---

## 3. 具体技术实现

### 3.1 usePoseStream 实现细节

**文件**: `ui/mobile/src/hooks/usePoseStream.ts`

```typescript
export function usePoseStream(): UsePoseStreamResult {
  const connectionStatus = usePoseStore((state) => state.connectionStatus);
  const lastFrame = usePoseStore((state) => state.lastFrame);
  const isSimulated = usePoseStore((state) => state.isSimulated);
  const serverUrl = useSettingsStore((state) => state.serverUrl);

  useEffect(() => {
    const unsubscribe = wsService.subscribe((frame) => {
      usePoseStore.getState().handleFrame(frame);
    });

    // Auto-connect to sensing server on mount
    wsService.connect(serverUrl);

    return () => {
      unsubscribe();
    };
  }, [serverUrl]);

  return { connectionStatus, lastFrame, isSimulated };
}
```

**关键流程**:
1. 从 `useSettingsStore` 读取 `serverUrl`
2. 从 `usePoseStore` 读取 `connectionStatus`, `lastFrame`, `isSimulated`
3. `useEffect` 在 `serverUrl` 变化时执行：
   - 订阅 `wsService` 的帧数据流
   - 调用 `wsService.connect(serverUrl)` 建立连接
   - Cleanup 时取消订阅（**注意**: 不主动断开连接）

**数据流**:
```
wsService (WebSocket) 
    ↓ subscribe callback
usePoseStore.handleFrame(frame)
    ↓ Zustand update
Components re-render with new state
```

### 3.2 useRssiScanner 实现细节

**文件**: `ui/mobile/src/hooks/useRssiScanner.ts`

```typescript
export function useRssiScanner(): { networks: WifiNetwork[]; isScanning: boolean } {
  const enabled = useSettingsStore((state) => state.rssiScanEnabled);
  const [networks, setNetworks] = useState<WifiNetwork[]>([]);
  const [isScanning, setIsScanning] = useState(false);

  useEffect(() => {
    if (!enabled) {
      rssiService.stopScanning();
      setIsScanning(false);
      return;
    }

    const unsubscribe = rssiService.subscribe((result) => {
      setNetworks(result);
    });
    rssiService.startScanning(2000);
    setIsScanning(true);

    return () => {
      unsubscribe();
      rssiService.stopScanning();
      setIsScanning(false);
    };
  }, [enabled]);

  return { networks, isScanning };
}
```

**关键流程**:
1. 从 `useSettingsStore` 读取 `rssiScanEnabled`
2. 使用本地 `useState` 管理 `networks` 和 `isScanning`
3. `useEffect` 在 `enabled` 变化时执行：
   - 禁用时：停止扫描，更新状态
   - 启用时：订阅结果、启动扫描（2000ms 间隔）、更新状态
   - Cleanup：取消订阅并停止扫描

**平台适配**:
`rssiService` 是平台特定的实现：
- Android: `rssi.service.android.ts` - 使用 `@react-native-wifi-reborn`
- iOS: `rssi.service.ios.ts` - 返回模拟数据（iOS 限制）
- Web: `rssi.service.web.ts` - 返回固定模拟数据

### 3.3 useServerReachability 实现细节

**文件**: `ui/mobile/src/hooks/useServerReachability.ts`

```typescript
const POLL_MS = 10000;

export function useServerReachability(): ServerReachability {
  const [state, setState] = useState<ServerReachability>({
    reachable: false,
    latencyMs: null,
  });

  useEffect(() => {
    let active = true;

    const check = async () => {
      const started = Date.now();
      try {
        await apiService.getStatus();
        if (!active) return;
        setState({
          reachable: true,
          latencyMs: Date.now() - started,
        });
      } catch {
        if (!active) return;
        setState({
          reachable: false,
          latencyMs: null,
        });
      }
    };

    void check();
    const timer = setInterval(check, POLL_MS);

    return () => {
      active = false;
      clearInterval(timer);
    };
  }, []);

  return state;
}
```

**关键流程**:
1. 使用本地 `useState` 管理可达性状态
2. `useEffect` 在组件挂载时执行：
   - 立即执行一次检查
   - 设置 10 秒间隔定时器
   - 计算请求延迟（`Date.now()` 差值）
   - Cleanup 时清除定时器并标记 `active = false` 防止竞态

### 3.4 测试实现技术

**文件**: `ui/mobile/src/__tests__/hooks/usePoseStream.test.ts`

```typescript
// Mock 策略：完全替换服务模块
jest.mock('@/services/ws.service', () => ({
  wsService: {
    subscribe: jest.fn(() => jest.fn()),
    connect: jest.fn(),
    disconnect: jest.fn(),
    getStatus: jest.fn(() => 'disconnected'),
  },
}));

// 测试用例设计
describe('usePoseStream', () => {
  beforeEach(() => {
    usePoseStore.getState().reset();
  });

  it('module exports usePoseStream function', () => {
    const mod = require('@/hooks/usePoseStream');
    expect(typeof mod.usePoseStream).toBe('function');
  });

  it('hook depends on rssiScanEnabled from settings store', () => {
    expect(useSettingsStore.getState()).toHaveProperty('rssiScanEnabled');
  });
});
```

**测试策略特点**:
- **Mock 外部服务**: 使用 `jest.mock` 拦截模块导入
- **验证 Store 契约**: 确保 Hook 依赖的 Store 字段存在
- **验证服务接口**: 确保服务方法签名符合预期
- **避免 React 渲染测试**: 不调用 `renderHook`，仅验证模块形状

### 3.5 关键数据结构

#### SensingFrame (感知帧)
```typescript
interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: string;
  tick?: number;
  nodes: SensingNode[];
  features: FeatureSet;
  classification: Classification;
  signal_field: SignalField;
  vital_signs?: VitalsData;
  pose_keypoints?: [number, number, number, number][];
  persons?: PersonDetection[];
  estimated_persons?: number;
}
```

#### ConnectionStatus (连接状态)
```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

#### WifiNetwork (WiFi 网络)
```typescript
interface WifiNetwork {
  ssid: string;
  bssid?: string;
  level: number;
}
```

### 3.6 服务层实现

#### wsService (WebSocket 服务)
**文件**: `ui/mobile/src/services/ws.service.ts`

核心机制：
- **单例模式**: 导出 `wsService` 实例
- **重连策略**: 指数退避 (`RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]`)
- **最大重连次数**: 10 次
- **降级模拟**: 重连失败后进入模拟模式，生成合成数据
- **URL 构建**: `ws://host/ws/sensing` 或 `wss://host/ws/sensing`

```typescript
class WsService {
  private ws: WebSocket | null = null;
  private listeners = new Set<FrameListener>();
  private reconnectAttempt = 0;
  private simulationTimer: ReturnType<typeof setInterval> | null = null;
  
  connect(url: string): void {
    if (!url) {
      this.handleStatusChange('simulated');
      this.startSimulation();
      return;
    }
    // ... WebSocket 连接逻辑
  }
  
  private scheduleReconnect(): void {
    if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
      this.handleStatusChange('simulated');
      this.startSimulation();
      return;
    }
    const delay = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
    // ... 定时重连
  }
}
```

#### rssiService (RSSI 服务)
**文件**: `ui/mobile/src/services/rssi.service.ts`

平台分发策略：
```typescript
function getPlatformService(): RssiService {
  if (Platform.OS === 'android') {
    return require('./rssi.service.android').rssiService;
  } else if (Platform.OS === 'ios') {
    return require('./rssi.service.ios').rssiService;
  } else {
    return require('./rssi.service.web').rssiService;
  }
}
```

#### apiService (API 服务)
**文件**: `ui/mobile/src/services/api.service.ts`

- 基于 Axios
- 请求重试机制（默认 2 次重试）
- 超时设置：5000ms
- 统一错误处理

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件 → 被测 Hook 映射

```
ui/mobile/src/__tests__/hooks/
├── usePoseStream.test.ts ───────→ ui/mobile/src/hooks/usePoseStream.ts
├── useRssiScanner.test.ts ──────→ ui/mobile/src/hooks/useRssiScanner.ts
└── useServerReachability.test.ts → ui/mobile/src/hooks/useServerReachability.ts
```

### 4.2 Hook → 依赖服务/Store 映射

```
usePoseStream
├── @/services/ws.service ────────→ ui/mobile/src/services/ws.service.ts
├── @/stores/poseStore ───────────→ ui/mobile/src/stores/poseStore.ts
└── @/stores/settingsStore ───────→ ui/mobile/src/stores/settingsStore.ts

useRssiScanner
├── @/services/rssi.service ──────→ ui/mobile/src/services/rssi.service.ts
│   ├── .android.ts ─────────────→ Android 实现 (@react-native-wifi-reborn)
│   ├── .ios.ts ────────────────→ iOS 实现 (模拟数据)
│   └── .web.ts ────────────────→ Web 实现 (模拟数据)
└── @/stores/settingsStore ───────→ ui/mobile/src/stores/settingsStore.ts

useServerReachability
└── @/services/api.service ───────→ ui/mobile/src/services/api.service.ts
```

### 4.3 Hook → 调用方组件映射

```
usePoseStream
├── LiveScreen ───────────────────→ ui/mobile/src/screens/LiveScreen/index.tsx
├── VitalsScreen ─────────────────→ ui/mobile/src/screens/VitalsScreen/index.tsx
└── MATScreen ────────────────────→ ui/mobile/src/screens/MATScreen/index.tsx

useRssiScanner
└── (未发现直接调用组件，可能通过设置页面控制)

useServerReachability
└── (可能用于连接状态指示器组件)
```

### 4.4 关键类型定义

```
@/types/sensing ──────────────────→ ui/mobile/src/types/sensing.ts
├── ConnectionStatus
├── SensingFrame
├── SensingNode
├── FeatureSet
├── Classification
└── SignalField

@/types/api ──────────────────────→ ui/mobile/src/types/api.ts
├── PoseStatus
├── ZoneConfig
└── HistoricalFrames

@/types/mat ──────────────────────→ ui/mobile/src/types/mat.ts
├── DisasterEvent
├── ScanZone
├── Survivor
└── Alert
```

### 4.5 配置与常量

```
@/constants/websocket ────────────→ ui/mobile/src/constants/websocket.ts
├── WS_PATH = '/api/v1/stream/pose'
├── RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]
└── MAX_RECONNECT_ATTEMPTS = 10

@/constants/simulation ───────────→ ui/mobile/src/constants/simulation.ts
├── SIMULATION_TICK_INTERVAL_MS = 500
├── SIMULATION_GRID_SIZE = 20
└── RSSI/方差/运动/呼吸 相关常量

@/constants/api ──────────────────→ ui/mobile/src/constants/api.ts
└── 各 API 端点路径定义
```

### 4.6 Store 实现

```
@/stores/poseStore ───────────────→ ui/mobile/src/stores/poseStore.ts
├── 使用 Zustand create
├── RingBuffer 管理 RSSI 历史 (容量 60)
└── 状态: connectionStatus, isSimulated, lastFrame, rssiHistory, features, classification, signalField

@/stores/settingsStore ───────────→ ui/mobile/src/stores/settingsStore.ts
├── 使用 Zustand + persist 中间件
├── AsyncStorage 持久化
└── 状态: serverUrl, rssiScanEnabled, theme, alertSoundEnabled

@/stores/matStore ────────────────→ ui/mobile/src/stores/matStore.ts
└── MAT (Mission Awareness Tool) 相关状态
```

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 包名 | 用途 | 相关 Hook |
|-----|------|----------|
| `react` | React 核心、Hooks API | 全部 |
| `zustand` | 状态管理 | usePoseStream, useRssiScanner |
| `axios` | HTTP 客户端 | useServerReachability (via apiService) |
| `@react-native-async-storage/async-storage` | 持久化存储 | settingsStore |
| `@react-native-wifi-reborn` | Android WiFi 扫描 | useRssiScanner (Android) |
| `react-native-reanimated` | 动画 (VitalsScreen) | usePoseStream 消费者 |

### 5.2 外部服务交互

#### WebSocket 协议
```
Client (wsService) ──WebSocket──→ Server
                                   ↓
                              /ws/sensing
                                   ↓
                        SensingFrame (JSON)
```

#### HTTP API
```
apiService.getStatus() ──GET──→ /api/v1/pose/status
                                   ↓
                            PoseStatus (JSON)
```

#### WiFi 扫描 (Android)
```
AndroidRssiService.scanOnce() ──→ WifiManager.loadWifiList()
                                       ↓
                             NativeWifiNetwork[]
                                       ↓
                                  映射为 WifiNetwork
```

### 5.3 组件间数据流

```
┌────────────────────────────────────────────────────────────────────┐
│                          数据流向图                                 │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌─────────────┐     WebSocket      ┌─────────────┐               │
│  │  Sensing    │◄───────────────────│   Backend   │               │
│  │   Server    │    SensingFrame    │   Server    │               │
│  └──────┬──────┘                    └─────────────┘               │
│         │                                                          │
│         ▼ wsService.subscribe()                                    │
│  ┌─────────────┐     handleFrame()    ┌─────────────┐             │
│  │ usePoseStore│──────────────────────►│  poseStore  │             │
│  └──────┬──────┘                       └──────┬──────┘             │
│         │                                     │                    │
│         │ usePoseStream()                     │ state change       │
│         ▼                                     ▼                    │
│  ┌─────────────────────────────────────────────────────────┐      │
│  │  LiveScreen / VitalsScreen / MATScreen                  │      │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │      │
│  │  │ Gaussian    │  │  Breathing  │  │   Connection    │  │      │
│  │  │ Splat View  │  │   Gauge     │  │     Banner      │  │      │
│  │  └─────────────┘  └─────────────┘  └─────────────────┘  │      │
│  └─────────────────────────────────────────────────────────┘      │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已识别风险

#### R1: usePoseStream 连接泄漏风险
**问题**: Hook 的 cleanup 只取消订阅，不调用 `wsService.disconnect()`。

```typescript
// 当前实现
return () => {
  unsubscribe();  // 只取消订阅
  // 注意：没有 wsService.disconnect()
};
```

**影响**: 组件卸载后 WebSocket 连接仍保持，可能导致：
- 内存泄漏
- 不必要的网络流量
- 多个组件同时订阅时的状态竞争

**建议**: 评估是否需要在 cleanup 中断开连接，或提供显式的连接管理 API。

#### R2: useServerReachability 竞态条件
**问题**: 虽然使用了 `active` 标志，但 `setState` 调用在异步检查后：

```typescript
const check = async () => {
  const started = Date.now();
  try {
    await apiService.getStatus();
    if (!active) return;  // 检查在 await 之后
    setState({ reachable: true, latencyMs: Date.now() - started });
  } catch {
    if (!active) return;
    setState({ reachable: false, latencyMs: null });
  }
};
```

**当前处理**: 已使用 `active` 标志防护，但延迟计算可能包含其他操作的时间。

#### R3: RSSI 扫描权限未处理
**问题**: `useRssiScanner` 和 `rssiService` 未处理 Android 位置权限。

**影响**: 在 Android 6+ 上，WiFi 扫描需要 `ACCESS_FINE_LOCATION` 权限，未处理权限请求会导致扫描失败。

#### R4: WebSocket URL 构建硬编码路径
**问题**: `wsService.buildWsUrl()` 硬编码 `/ws/sensing`：

```typescript
private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
  return `${proto}//${parsed.host}/ws/sensing`;  // 硬编码路径
}
```

**影响**: 服务端路径变更需要客户端同步修改。

### 6.2 边界情况

| 场景 | 当前行为 | 评估 |
|-----|---------|------|
| serverUrl 为空字符串 | 进入模拟模式 | ✅ 合理 |
| WebSocket 连接失败 | 指数退避重连，10次后降级模拟 | ✅ 合理 |
| RSSI 扫描在 iOS | 返回固定模拟数据 | ⚠️ 需用户知晓 |
| RSSI 扫描在 Web | 返回固定模拟数据 | ⚠️ 需用户知晓 |
| 组件快速挂载/卸载 | 可能残留定时器/连接 | ⚠️ 需验证 |
| apiService.getStatus 超时 | 标记为不可达 | ✅ 合理 |

### 6.3 改进建议

#### I1: 统一 Hook 的清理策略
当前三个 Hook 的清理策略不一致：
- `usePoseStream`: 只取消订阅
- `useRssiScanner`: 取消订阅 + 停止扫描
- `useServerReachability`: 清除定时器

建议统一并完善：
```typescript
// usePoseStream 改进建议
useEffect(() => {
  const unsubscribe = wsService.subscribe(/* ... */);
  wsService.connect(serverUrl);
  
  return () => {
    unsubscribe();
    // 可选：如果这是最后一个订阅者，断开连接
    if (wsService.getSubscriberCount() === 0) {
      wsService.disconnect();
    }
  };
}, [serverUrl]);
```

#### I2: 增强测试覆盖
当前测试仅验证模块形状，建议增加：
- Hook 行为测试（使用 `@testing-library/react-hooks`）
- 服务集成测试
- 边界情况测试（空 URL、网络错误等）

#### I3: RSSI 权限处理
在 `useRssiScanner` 或 `rssiService` 中增加权限检查：
```typescript
const [permissionGranted, setPermissionGranted] = useState(false);

useEffect(() => {
  if (enabled && Platform.OS === 'android') {
    requestLocationPermission().then(setPermissionGranted);
  }
}, [enabled]);
```

#### I4: 可配置的 WebSocket 路径
将路径提取到配置中：
```typescript
// constants/websocket.ts
export const WS_PATH = '/ws/sensing';  // 可配置
```

#### I5: 连接状态持久化
考虑将连接状态与设置分离，避免用户切换页面时重置连接。

### 6.4 测试改进建议

当前测试文件使用相对简单的验证策略，建议增强：

```typescript
// 示例：更完整的 usePoseStream 测试
import { renderHook } from '@testing-library/react-hooks';

describe('usePoseStream behavior', () => {
  it('should connect to wsService on mount', () => {
    const { result } = renderHook(() => usePoseStream());
    expect(wsService.connect).toHaveBeenCalled();
  });

  it('should update when store changes', () => {
    const { result } = renderHook(() => usePoseStream());
    act(() => {
      usePoseStore.getState().setConnectionStatus('connected');
    });
    expect(result.current.connectionStatus).toBe('connected');
  });

  it('should unsubscribe on unmount', () => {
    const unsubscribe = jest.fn();
    (wsService.subscribe as jest.Mock).mockReturnValue(unsubscribe);
    
    const { unmount } = renderHook(() => usePoseStream());
    unmount();
    
    expect(unsubscribe).toHaveBeenCalled();
  });
});
```

---

## 7. 总结

`ui/mobile/src/__tests__/hooks/` 目录包含 WiFi DensePose 移动端应用的 3 个核心 React Hooks 的单元测试。这些 Hooks 负责管理：

1. **WebSocket 姿态数据流** (`usePoseStream`): 桥接服务端感知数据到 UI
2. **WiFi RSSI 扫描** (`useRssiScanner`): 控制 WiFi 扫描并暴露结果
3. **服务器健康检测** (`useServerReachability`): 监控后端服务可达性

测试采用 **模块形状验证** 策略，确保 Hooks 与其依赖（Zustand Store、Service 层）的契约稳定。实际业务逻辑主要由底层 Service 和 Store 处理，Hooks 主要承担 **状态桥接** 和 **生命周期管理** 职责。

**关键依赖链**:
```
Hooks → Zustand Stores → AsyncStorage (持久化)
      → Service Layer → WebSocket / HTTP / Native Modules
```

**主要风险**: 连接生命周期管理、平台权限处理、测试覆盖深度。
