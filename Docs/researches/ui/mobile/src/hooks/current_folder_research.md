# ui/mobile/src/hooks 深度研究文档

## 1. 场景与职责

本目录包含 WiFi-DensePose 移动应用的核心 React Hooks，负责将底层服务与 UI 组件桥接。该应用是一个基于 WiFi CSI (Channel State Information) 的无线感知系统，用于人体姿态估计、生命体征监测和灾难救援场景中的幸存者检测。

### 1.1 业务场景

- **实时姿态流监控**：通过 WebSocket 接收来自 Rust 后端的感知数据流，包括人体关键点、生命体征（呼吸率、心率）和信号场
- **WiFi 信号扫描**：扫描周围 WiFi 网络的 RSSI (Received Signal Strength Indicator)，用于环境感知和定位
- **服务器可达性检测**：定期检测后端服务的健康状态，确保连接稳定性
- **主题/暗色模式**：支持 light/dark/system 三种主题模式，适配不同使用环境

### 1.2 架构定位

Hooks 层位于服务层 (`services/`) 和 UI 层 (`screens/`, `components/`) 之间：

```
UI Components (screens/)
    ↓ 调用
React Hooks (hooks/) ← 你在这里
    ↓ 调用
Services (services/) → Stores (stores/)
    ↓ 调用
External APIs / WebSocket / Native Modules
```

## 2. 功能点目的

### 2.1 usePoseStream - 姿态数据流管理

**目的**：管理 WebSocket 连接，接收实时感知数据帧，处理连接状态和模拟数据。

**核心功能**：
- 自动连接感知服务器（基于用户设置的 serverUrl）
- 订阅 WebSocket 数据帧并分发到 poseStore
- 提供连接状态、最新帧数据、模拟状态给 UI
- 组件卸载时自动取消订阅

**使用场景**：
- `LiveScreen` - 实时 3D 可视化
- `VitalsScreen` - 生命体征仪表盘
- `MATScreen` - 救援任务幸存者检测

### 2.2 useRssiScanner - WiFi 信号扫描

**目的**：扫描周围 WiFi 网络，获取 RSSI 数据用于环境感知。

**核心功能**：
- 根据用户设置 (`rssiScanEnabled`) 控制扫描开关
- 2000ms 间隔轮询扫描（可配置）
- 返回网络列表和扫描状态
- 支持 Android/iOS/Web 三平台（平台特定实现）

**平台差异**：
- Android：使用 `@react-native-wifi-reborn` 获取真实 WiFi 列表
- iOS：返回模拟数据（系统限制）
- Web：返回模拟数据（浏览器限制）

### 2.3 useServerReachability - 服务器健康检测

**目的**：定期检测后端服务器可达性，用于显示连接状态。

**核心功能**：
- 每 10 秒轮询一次 `/api/v1/pose/status`
- 计算请求延迟 (latencyMs)
- 返回可达状态和延迟时间
- 组件卸载时停止检测

### 2.4 useTheme - 主题上下文访问

**目的**：提供对主题上下文的便捷访问。

**核心功能**：
- 封装 `useContext(ThemeContext)`
- 返回 colors、typography、spacing、isDark
- 被 `ThemedView` 和 `ThemedText` 组件使用

### 2.5 useWebViewBridge (空文件)

**状态**：当前为空文件，功能可能已迁移到 `screens/LiveScreen/useGaussianBridge.ts` 和 `screens/MATScreen/useMatBridge.ts`

## 3. 具体技术实现

### 3.1 usePoseStream 实现细节

```typescript
// 文件：ui/mobile/src/hooks/usePoseStream.ts
export interface UsePoseStreamResult {
  connectionStatus: 'disconnected' | 'connecting' | 'connected' | 'simulated';
  lastFrame: SensingFrame | null;
  isSimulated: boolean;
}

export function usePoseStream(): UsePoseStreamResult {
  const connectionStatus = usePoseStore((state) => state.connectionStatus);
  const lastFrame = usePoseStore((state) => state.lastFrame);
  const isSimulated = usePoseStore((state) => state.isSimulated);
  const serverUrl = useSettingsStore((state) => state.serverUrl);

  useEffect(() => {
    const unsubscribe = wsService.subscribe((frame) => {
      usePoseStore.getState().handleFrame(frame);
    });
    wsService.connect(serverUrl);
    return () => { unsubscribe(); };
  }, [serverUrl]);

  return { connectionStatus, lastFrame, isSimulated };
}
```

**关键流程**：
1. 从 `useSettingsStore` 读取 `serverUrl`
2. 组件挂载时调用 `wsService.connect(serverUrl)` 建立连接
3. 订阅 `wsService` 的数据帧，通过 `handleFrame` 存入 `poseStore`
4. 从 `poseStore` 读取 `connectionStatus`、`lastFrame`、`isSimulated`
5. 组件卸载时取消订阅

### 3.2 useRssiScanner 实现细节

```typescript
// 文件：ui/mobile/src/hooks/useRssiScanner.ts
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

**关键流程**：
1. 监听 `rssiScanEnabled` 设置项
2. 禁用时立即停止扫描
3. 启用时订阅 `rssiService` 并启动 2000ms 间隔扫描
4. 使用本地 state 管理 networks 和 isScanning（而非全局 store）

### 3.3 useServerReachability 实现细节

```typescript
// 文件：ui/mobile/src/hooks/useServerReachability.ts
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
        setState({ reachable: true, latencyMs: Date.now() - started });
      } catch {
        if (!active) return;
        setState({ reachable: false, latencyMs: null });
      }
    };

    void check();
    const timer = setInterval(check, POLL_MS);

    return () => { active = false; clearInterval(timer); };
  }, []);

  return state;
}
```

**关键流程**：
1. 使用 `active` 标志防止竞态条件
2. 立即执行一次检测，然后每 10 秒轮询
3. 计算请求延迟时间
4. 异常时标记为不可达

### 3.4 useTheme 实现细节

```typescript
// 文件：ui/mobile/src/hooks/useTheme.ts
export const useTheme = (): ThemeContextValue => useContext(ThemeContext);
```

**关键流程**：
- 简单封装 React Context
- 依赖 `ThemeContext` 提供的值：colors、typography、spacing、isDark

### 3.5 依赖服务实现

#### 3.5.1 WebSocket 服务 (ws.service.ts)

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
    // 建立 WebSocket 连接，处理重连逻辑
  }

  private scheduleReconnect(): void {
    if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
      this.handleStatusChange('simulated');
      this.startSimulation();
      return;
    }
    // 指数退避重连
  }

  private startSimulation(): void {
    // 生成模拟数据
    this.simulationTimer = setInterval(() => {
      const frame = generateSimulatedData();
      this.listeners.forEach((listener) => listener(frame));
    }, SIMULATION_TICK_INTERVAL_MS);
  }
}
```

**重连策略**：
- 重连延迟序列：`[1000, 2000, 4000, 8000, 16000]` ms
- 最大重连次数：10 次
- 超过最大次数后切换到模拟模式

#### 3.5.2 RSSI 服务多平台实现

**Android** (`rssi.service.android.ts`)：
```typescript
private async scanOnce(): Promise<void> {
  const results = await WifiManager.loadWifiList();
  const mapped = results.map((item) => ({
    ssid: item.SSID || '',
    bssid: item.BSSID,
    level: typeof item.level === 'number' ? item.level : -100,
  }));
  this.broadcast(mapped.filter((n) => n.ssid.length > 0));
}
```

**iOS** (`rssi.service.ios.ts`)：
- 由于 iOS 系统限制，返回固定模拟数据 `{ ssid: 'WiFi-DensePose', level: -60 }`

**Web** (`rssi.service.web.ts`)：
- 返回模拟数据列表，包含多个网络

#### 3.5.3 API 服务 (api.service.ts)

```typescript
class ApiService {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      timeout: 5000,
      headers: { Accept: 'application/json', 'Content-Type': 'application/json' },
    });
  }

  private async requestWithRetry<T>(config: AxiosRequestConfig, retriesLeft: number): Promise<T> {
    try {
      const response = await this.client.request<T>(config);
      return response.data;
    } catch (error) {
      if (retriesLeft > 0) {
        return this.requestWithRetry<T>(config, retriesLeft - 1);
      }
      throw this.normalizeError(error);
    }
  }

  getStatus(): Promise<PoseStatus> {
    return this.get<PoseStatus>('/api/v1/pose/status');
  }
}
```

**重试策略**：
- 默认重试 2 次
- 超时时间：5000ms

### 3.6 数据流结构

#### 3.6.1 SensingFrame (感知数据帧)

```typescript
interface SensingFrame {
  type?: string;              // 'sensing_update'
  timestamp?: number;         // Unix 时间戳
  source?: string;            // 'real' | 'simulated'
  tick?: number;              // 帧序号
  nodes: SensingNode[];       // 传感器节点数据
  features: FeatureSet;       // 特征集（RSSI、方差、频带功率等）
  classification: Classification;  // 分类结果（运动级别、存在性）
  signal_field: SignalField;  // 信号场（20x20 网格）
  vital_signs?: VitalsData;   // 生命体征（呼吸率、心率）
  pose_keypoints?: [number, number, number, number][];  // 姿态关键点
  persons?: PersonDetection[];  // 检测到的人体
  estimated_persons?: number;   // 估计人数
}
```

#### 3.6.2 ConnectionStatus (连接状态)

```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

- `disconnected`：未连接
- `connecting`：正在连接
- `connected`：已连接，接收真实数据
- `simulated`：模拟模式，接收生成的模拟数据

## 4. 关键代码路径与文件引用

### 4.1 Hooks 文件

| 文件 | 行数 | 导出 | 测试文件 |
|------|------|------|----------|
| `usePoseStream.ts` | 32 | `usePoseStream`, `UsePoseStreamResult` | `__tests__/hooks/usePoseStream.test.ts` |
| `useRssiScanner.ts` | 31 | `useRssiScanner` | `__tests__/hooks/useRssiScanner.test.ts` |
| `useServerReachability.ts` | 52 | `useServerReachability` | `__tests__/hooks/useServerReachability.test.ts` |
| `useTheme.ts` | 4 | `useTheme` | 无（通过组件测试覆盖） |
| `useWebViewBridge.ts` | 0 | 空文件 | 无 |

### 4.2 依赖服务文件

| 文件 | 职责 |
|------|------|
| `services/ws.service.ts` | WebSocket 连接管理、重连逻辑、模拟数据生成 |
| `services/api.service.ts` | HTTP API 调用、错误处理、重试逻辑 |
| `services/rssi.service.ts` | RSSI 服务接口定义和平台分发 |
| `services/rssi.service.android.ts` | Android WiFi 扫描实现 |
| `services/rssi.service.ios.ts` | iOS 模拟实现 |
| `services/rssi.service.web.ts` | Web 模拟实现 |
| `services/simulation.service.ts` | 模拟数据生成算法 |

### 4.3 依赖 Store 文件

| 文件 | 职责 |
|------|------|
| `stores/poseStore.ts` | 姿态数据全局状态管理（Zustand） |
| `stores/settingsStore.ts` | 用户设置持久化存储 |
| `stores/matStore.ts` | MAT（救援任务）状态管理 |

### 4.4 依赖类型定义

| 文件 | 职责 |
|------|------|
| `types/sensing.ts` | 感知数据类型定义 |
| `types/api.ts` | API 响应类型定义 |
| `types/mat.ts` | MAT 相关类型定义 |

### 4.5 常量定义

| 文件 | 关键常量 |
|------|----------|
| `constants/websocket.ts` | `WS_PATH`, `RECONNECT_DELAYS`, `MAX_RECONNECT_ATTEMPTS` |
| `constants/api.ts` | API 路径常量 |
| `constants/simulation.ts` | 模拟数据参数（RSSI_BASE_DBM, SIMULATION_TICK_INTERVAL_MS 等） |

### 4.6 调用方（使用者）

| Hook | 使用组件/屏幕 |
|------|---------------|
| `usePoseStream` | `LiveScreen/index.tsx`, `VitalsScreen/index.tsx`, `MATScreen/index.tsx` |
| `useRssiScanner` | `SettingsScreen/RssiToggle.tsx`（通过设置启用） |
| `useServerReachability` | 未在代码中直接找到调用方，可能用于 ConnectionBanner |
| `useTheme` | `ThemedView.tsx`, `ThemedText.tsx` |

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 包名 | 用途 |
|------|------|
| `react` | React Hooks API (useEffect, useState, useContext) |
| `react-native` | React Native API (Platform, useColorScheme) |
| `zustand` | 全局状态管理 |
| `axios` | HTTP 客户端 |
| `@react-native-async-storage/async-storage` | 设置持久化 |
| `@react-native-wifi-reborn` | Android WiFi 扫描（仅 Android） |
| `react-native-webview` | WebView 通信（间接依赖） |
| `react-native-reanimated` | 动画（VitalsScreen 使用） |

### 5.2 后端 API 接口

| 端点 | 方法 | 用途 |
|------|------|------|
| `/api/v1/pose/status` | GET | 服务器健康检测 |
| `/api/v1/pose/frames?limit=N` | GET | 获取历史帧数据 |
| `/api/v1/pose/zones` | GET | 获取区域配置 |
| `/ws/sensing` | WebSocket | 实时感知数据流 |

### 5.3 WebSocket 协议

**连接 URL 构建**：
```typescript
const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
return `${proto}//${parsed.host}/ws/sensing`;
```

**数据帧格式**：JSON 序列化的 `SensingFrame` 对象

### 5.4 模块别名配置

项目使用 TypeScript 路径别名：
```json
{
  "@/hooks/*": ["src/hooks/*"],
  "@/services/*": ["src/services/*"],
  "@/stores/*": ["src/stores/*"],
  "@/types/*": ["src/types/*"],
  "@/theme/*": ["src/theme/*"],
  "@/components/*": ["src/components/*"],
  "@/utils/*": ["src/utils/*"],
  "@/constants/*": ["src/constants/*"]
}
```

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 usePoseStream 风险

1. **Store 直接调用风险**：
   ```typescript
   usePoseStore.getState().handleFrame(frame);
   ```
   - 在 `useEffect` 回调中直接调用 store 方法，如果 store 未初始化会报错
   - **建议**：添加空值检查或错误边界

2. **serverUrl 变更处理**：
   - 当 `serverUrl` 变化时，会重新连接，但没有断开旧连接的显式调用
   - **建议**：在 `useEffect` cleanup 中添加 `wsService.disconnect()`

3. **内存泄漏风险**：
   - `wsService.subscribe` 返回的取消订阅函数在 cleanup 中调用，但如果组件快速卸载/挂载，可能存在竞态条件

#### 6.1.2 useRssiScanner 风险

1. **平台差异未在 Hook 层处理**：
   - iOS 和 Web 返回模拟数据，但 UI 层可能无法区分
   - **建议**：在返回类型中添加 `isSimulated` 标志

2. **扫描间隔硬编码**：
   - `2000ms` 间隔在代码中硬编码
   - **建议**：从 settingsStore 读取用户配置

3. **权限处理缺失**：
   - Android 需要 `ACCESS_FINE_LOCATION` 权限，但 Hook 层未处理权限请求
   - **建议**：添加权限检查和请求逻辑

#### 6.1.3 useServerReachability 风险

1. **竞态条件**：
   - 使用 `active` 标志防止竞态，但如果请求在 `active = false` 后完成，仍可能设置状态
   - **建议**：使用 AbortController 取消未完成的请求

2. **轮询间隔固定**：
   - `10000ms` 固定间隔，无法根据网络状况自适应
   - **建议**：实现自适应轮询（连接稳定时延长间隔）

3. **无重试机制**：
   - 单次请求失败即标记为不可达
   - **建议**：添加单次检测内的重试逻辑

#### 6.1.4 useTheme 风险

1. **Context 未找到时无默认值**：
   - 如果 `ThemeProvider` 未包裹，会返回 undefined
   - **建议**：添加默认值或报错提示

### 6.2 边界条件

| 场景 | 当前行为 | 期望行为 |
|------|----------|----------|
| serverUrl 为空字符串 | 进入模拟模式 | 正确，但应提示用户 |
| WebSocket 连接失败 10 次 | 切换到模拟模式 | 正确，但应提示用户 |
| RSSI 扫描时权限被拒绝 | 返回空数组 | 应提示用户开启权限 |
| 网络切换时 | 无特殊处理 | 应自动重连 |
| 应用后台运行时 | 继续轮询/扫描 | 应暂停以节省电量 |
| 服务器返回畸形 JSON | 忽略该帧 | 正确，但应记录日志 |

### 6.3 改进建议

#### 6.3.1 代码结构改进

1. **统一错误处理**：
   ```typescript
   // 建议添加错误回调
   export interface UsePoseStreamResult {
     connectionStatus: ConnectionStatus;
     lastFrame: SensingFrame | null;
     isSimulated: boolean;
     error: Error | null;
   }
   ```

2. **提取通用轮询 Hook**：
   ```typescript
   // usePolling.ts
   function usePolling<T>(fetcher: () => Promise<T>, interval: number): UsePollingResult<T>
   ```

3. **添加 Hook 组合**：
   ```typescript
   // useSensing.ts - 组合 poseStream 和 rssiScanner
   export function useSensing() {
     const pose = usePoseStream();
     const rssi = useRssiScanner();
     return { pose, rssi };
   }
   ```

#### 6.3.2 性能优化

1. **选择性订阅**：
   - `usePoseStream` 订阅整个 store，即使只需要部分字段
   - 使用 Zustand 的选择器优化重渲染

2. **防抖处理**：
   - RSSI 扫描结果变化频繁，可添加防抖
   - WebSocket 帧率过高时，可添加节流

3. **懒加载**：
   - `useServerReachability` 在后台页面仍运行
   - 使用 `useFocusEffect` 替代 `useEffect` 实现页面聚焦时才检测

#### 6.3.3 可测试性改进

1. **依赖注入**：
   ```typescript
   export function usePoseStream(deps = { wsService, usePoseStore }) {
     // 便于测试时注入 mock
   }
   ```

2. **增加集成测试**：
   - 当前测试主要是单元测试，缺少 WebSocket 连接、重连逻辑的集成测试

#### 6.3.4 空文件处理

`useWebViewBridge.ts` 为空文件，建议：
- 删除该文件，或
- 将 `useGaussianBridge` 和 `useMatBridge` 的通用逻辑提取到该文件

### 6.4 监控与日志建议

1. **添加性能监控**：
   - WebSocket 连接耗时
   - 帧处理延迟
   - 渲染帧率

2. **添加错误上报**：
   - WebSocket 错误
   - API 请求失败
   - 解析错误

3. **添加调试日志**：
   - 连接状态变更
   - 扫描开始/停止
   - 模拟模式切换
