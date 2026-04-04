# LiveScreen/index.tsx 研究文档

## 场景与职责

`LiveScreen/index.tsx` 是 WiFi-DensePose 移动端应用的 **实时感知可视化主屏幕**，作为 Live 标签页的核心组件，负责协调 3D 渲染器、HUD 显示、数据流连接和错误处理。该组件实现跨平台（Web/Native）的渲染器加载策略，并提供完整的生命周期管理。

### 核心职责
1. **平台适配渲染**: 根据平台自动选择 Web 或 Native 渲染器
2. **数据流集成**: 通过 `usePoseStream` Hook 连接感知数据流
3. **状态管理**: 管理渲染器就绪状态、FPS、错误状态
4. **错误恢复**: 提供错误提示和重试机制
5. **UI 协调**: 整合 3D 渲染器和 HUD 显示

---

## 功能点目的

### 1. 跨平台渲染器加载
- **Web 平台**: 动态导入 `GaussianSplatWebView.web.tsx`，直接使用 Three.js
- **Native 平台**: 动态导入 `GaussianSplatWebView.tsx`，使用 WebView 封装
- **目的**: 最大化各平台的渲染性能

### 2. 模式检测逻辑
```typescript
const getMode = (status, isSimulated, frame): LiveMode => {
  if (isSimulated || frame?.source === 'simulated') return 'SIM';
  if (status === 'connected') return 'LIVE';
  return 'RSSI';  // 默认回退模式
};
```

### 3. 渲染器生命周期管理
- **key 属性**: 使用 `viewerKey` 强制重新挂载渲染器（用于重试）
- **就绪状态**: 跟踪 `ready` 状态显示加载指示器
- **FPS 跟踪**: 接收并显示渲染器的帧率报告

### 4. 错误边界与恢复
- **ErrorBoundary**: 捕获子组件渲染错误
- **错误状态**: 显示友好的错误信息和重试按钮
- **重试机制**: 重置所有状态并强制重新加载渲染器

---

## 具体技术实现

### 关键数据结构

```typescript
// Live 模式类型
type LiveMode = 'LIVE' | 'SIM' | 'RSSI';

// 渲染器 Props 接口
interface ViewerProps {
  frame: SensingFrame | null;       // 当前感知帧
  onReady: () => void;              // 渲染器就绪回调
  onFps: (fps: number) => void;     // FPS 报告回调
  onError: (msg: string) => void;   // 错误报告回调
}
```

### 平台判断

```typescript
const isWeb = Platform.OS === 'web';
```

### Web 渲染器加载

```typescript
const WebLiveViewer = ({ frame, onReady, onFps, onError }: ViewerProps) => {
  const [Viewer, setViewer] = useState<React.ComponentType<any> | null>(null);

  useEffect(() => {
    import('./GaussianSplatWebView.web')
      .then((mod) => setViewer(() => mod.GaussianSplatWebViewWeb))
      .catch(() => onError('Failed to load web viewer'));
  }, [onError]);

  if (!Viewer) return null;
  return <Viewer frame={frame} onReady={onReady} onFps={onFps} onError={onError} />;
};
```

### Native 渲染器加载

```typescript
const NativeLiveViewer = ({ frame, onReady, onFps, onError }: ViewerProps) => {
  const webViewRef = useRef(null);
  const [WVComponent, setWVComponent] = useState<React.ComponentType<any> | null>(null);

  useEffect(() => {
    try {
      const { GaussianSplatWebView } = require('./GaussianSplatWebView');
      setWVComponent(() => GaussianSplatWebView);
    } catch {
      onError('WebView not available on this platform');
    }
  }, [onError]);

  // 消息处理: READY, FPS_TICK, ERROR
  const handleMessage = (event) => {
    const data = JSON.parse(event.nativeEvent.data);
    switch (data.type) {
      case 'READY': onReady(); break;
      case 'FPS_TICK': onFps(data.payload?.fps ?? 0); break;
      case 'ERROR': onError(data.payload?.message ?? 'Unknown error');
    }
  };

  return <WVComponent webViewRef={webViewRef} onMessage={handleMessage} onError={onError} />;
};
```

### 主组件状态管理

```typescript
export const LiveScreen = () => {
  // 数据流
  const { lastFrame, connectionStatus, isSimulated } = usePoseStream();
  
  // 本地状态
  const [ready, setReady] = useState(false);
  const [fps, setFps] = useState(0);
  const [error, setError] = useState<string | null>(null);
  const [viewerKey, setViewerKey] = useState(0);  // 用于强制重载

  // 事件处理
  const handleReady = useCallback(() => { setReady(true); setError(null); }, []);
  const handleFps = useCallback((f: number) => setFps(Math.max(0, Math.floor(f))), []);
  const handleError = useCallback((msg: string) => { setError(msg); setReady(false); }, []);
  
  // 重试: 重置所有状态并强制重新挂载
  const handleRetry = useCallback(() => {
    setError(null);
    setReady(false);
    setFps(0);
    setViewerKey((v) => v + 1);
  }, []);

  // 派生数据
  const rssi = lastFrame?.features?.mean_rssi;
  const personCount = lastFrame?.classification?.presence ? 1 : 0;  // TODO: 使用 estimated_persons
  const mode = getMode(connectionStatus, isSimulated, lastFrame);

  // 错误状态 UI
  if (error) {
    return (
      <ThemedView style={styles.fallbackWrap}>
        <ThemedText>Live visualization failed</ThemedText>
        <ThemedText color="textSecondary">{error}</ThemedText>
        <Button title="Retry" onPress={handleRetry} />
      </ThemedView>
    );
  }

  // 正常状态 UI
  return (
    <ErrorBoundary>
      <View style={styles.container}>
        {isWeb ? (
          <WebLiveViewer key={viewerKey} ... />
        ) : (
          <NativeLiveViewer key={viewerKey} ... />
        )}
        <LiveHUD ... />
        {!ready && <LoadingOverlay />}
      </View>
    </ErrorBoundary>
  );
};
```

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/LiveScreen/index.tsx` (142 行)

### 依赖组件

| 文件路径 | 用途 |
|----------|------|
| `@/components/ErrorBoundary` | 错误边界捕获 |
| `@/components/LoadingSpinner` | 加载指示器 |
| `@/components/ThemedText` | 主题文本 |
| `@/components/ThemedView` | 主题视图 |
| `@/hooks/usePoseStream` | 感知数据流 Hook |
| `@/theme` | 主题配置 |
| `./LiveHUD` | 状态 HUD |
| `./GaussianSplatWebView` (动态) | Native 渲染器 |
| `./GaussianSplatWebView.web` (动态) | Web 渲染器 |

### 依赖类型

| 文件路径 | 用途 |
|----------|------|
| `@/types/sensing` | `ConnectionStatus`, `SensingFrame` |

### 调用方

| 文件路径 | 调用方式 |
|----------|----------|
| 导航配置 | 作为 Live 标签页屏幕 |

### 测试文件

| 文件路径 | 说明 |
|----------|------|
| `ui/mobile/src/__tests__/screens/LiveScreen.test.tsx` | 基础渲染测试 |

---

## 依赖与外部交互

### 数据流架构

```
ws.service.ts
    └── WebSocket 连接
            ├── 真实数据 → SensingFrame
            └── 模拟数据 → SensingFrame
                    └── usePoseStream()
                            └── LiveScreen
                                    └── Viewer 组件
```

### usePoseStream Hook

```typescript
interface UsePoseStreamResult {
  connectionStatus: ConnectionStatus;  // 'disconnected' | 'connecting' | 'connected' | 'simulated'
  lastFrame: SensingFrame | null;
  isSimulated: boolean;
}

// 自动连接逻辑
useEffect(() => {
  const unsubscribe = wsService.subscribe((frame) => {
    usePoseStore.getState().handleFrame(frame);
  });
  wsService.connect(serverUrl);  // 组件挂载时自动连接
  return () => unsubscribe();
}, [serverUrl]);
```

### SensingFrame 数据结构

```typescript
interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: string;           // 'simulated' | 其他
  nodes: SensingNode[];      // ESP32 节点数据
  features: {
    mean_rssi: number;
    motion_band_power: number;
    breathing_band_power: number;
    // ...
  };
  classification: {
    presence: boolean;
    motion_level: 'absent' | 'present_still' | 'active';
    confidence: number;
  };
  signal_field: SignalField;
  vital_signs?: {
    hr_proxy_bpm?: number;
    breathing_bpm?: number;
  };
  estimated_persons?: number;  // Issue #97 多人支持
}
```

### 渲染器通信协议

| 消息类型 | 方向 | 数据 | 说明 |
|----------|------|------|------|
| `READY` | Viewer → Screen | - | 渲染器初始化完成 |
| `FPS_TICK` | Viewer → Screen | `{ fps: number }` | 每秒帧率报告 |
| `ERROR` | Viewer → Screen | `{ message: string }` | 错误报告 |
| `FRAME_UPDATE` | Screen → Viewer (Native) | `SensingFrame` | 数据帧更新 |

---

## 风险、边界与改进建议

### 当前风险

1. **personCount 计算不准确**
   - 当前: `presence ? 1 : 0`
   - 问题: 未使用 `estimated_persons` 字段，不支持多人显示
   - **修复**:
     ```typescript
     const personCount = lastFrame?.classification?.presence 
       ? (lastFrame?.estimated_persons ?? 1) 
       : 0;
     ```

2. **动态导入错误处理不完整**
   - Web 导入失败仅调用 `onError`，无重试机制
   - **建议**: 添加指数退避重试

3. **WebView 消息解析无类型检查**
   - Native 渲染器的消息解析使用 `any` 类型
   - **建议**: 添加 Zod 或 io-ts 运行时类型验证

4. **ErrorBoundary 与错误状态重复**
   - 同时存在 React ErrorBoundary 和本地 error 状态
   - **建议**: 统一错误处理策略

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| frame = null | 渲染器处理 | Viewer 接收 null frame |
| connectionStatus = 'connecting' | 显示加载 | 持续显示 LoadingSpinner |
| 渲染器崩溃 | ErrorBoundary 捕获 | 显示错误界面 |
| 快速重试 | viewerKey 递增 | 强制重新挂载 |

### 改进建议

1. **多人支持完整实现**
   ```typescript
   // 更新 personCount 计算
   const personCount = useMemo(() => {
     if (!lastFrame?.classification?.presence) return 0;
     return Math.min(
       lastFrame?.estimated_persons ?? 1,
       lastFrame?.persons?.length ?? 1
     );
   }, [lastFrame]);
   ```

2. **渲染器预加载**
   ```typescript
   // 在应用启动时预加载渲染器代码
   useEffect(() => {
     if (isWeb) {
       import('./GaussianSplatWebView.web');  // 预加载
     }
   }, []);
   ```

3. **FPS 历史显示**
   ```typescript
   const [fpsHistory, setFpsHistory] = useState<number[]>([]);
   const handleFps = useCallback((f: number) => {
     setFps(f);
     setFpsHistory(prev => [...prev.slice(-30), f]);  // 保留 30 秒
   }, []);
   ```

4. **连接状态可视化增强**
   - 在加载状态显示连接进度（WebSocket 握手、首帧接收等）

5. **测试覆盖**
   ```typescript
   // 建议添加的测试
   it('retries viewer on error', () => {
     const { getByText } = render(<LiveScreen />);
     // 模拟错误
     // 点击重试
     // 验证 viewerKey 变化
   });
   
   it('switches mode based on connection status', () => {
     // 测试模式切换逻辑
   });
   ```

### 架构关系图

```
LiveScreen (index.tsx)
    ├── usePoseStream
    │       └── ws.service
    │               └── WebSocket / Simulation
    ├── Platform.OS === 'web' ?
    │       ├── true → WebLiveViewer
    │       │               └── import('./GaussianSplatWebView.web')
    │       │                       └── GaussianSplatWebViewWeb
    │       │                               └── Three.js (原生 WebGL)
    │       └── false → NativeLiveViewer
    │                       └── require('./GaussianSplatWebView')
    │                               └── GaussianSplatWebView
    │                                       └── react-native-webview
    │                                               └── gaussian-splats.html
    ├── LiveHUD
    │       ├── StatusDot
    │       ├── ModeBadge
    │       └── formatters
    ├── ErrorBoundary
    └── LoadingSpinner (条件渲染)
```

### 状态流转图

```
初始状态
    │
    ▼
┌─────────────┐
│  Loading    │ ← 显示 LoadingSpinner
│  (ready=false)│
└──────┬──────┘
       │
       ├── onReady() ──► ┌─────────┐
       │                   │  Ready  │ ← 隐藏 LoadingSpinner
       │                   │(ready=true)│
       │                   └────┬────┘
       │                        │
       ├── onError() ──► ┌──────────┐
       │                   │  Error   │ ← 显示错误界面 + 重试按钮
       │                   │(error=msg)│
       │                   └────┬─────┘
       │                        │
       └── handleRetry() ───────┘
              (viewerKey++, 重置状态)
```
