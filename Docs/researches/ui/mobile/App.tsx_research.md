# App.tsx 研究文档

## 场景与职责

`App.tsx` 是 WiFi DensePose 移动应用的根组件，作为应用的入口点。它负责：
- 初始化全局服务（API、WebSocket、RSSI 扫描）
- 提供主题和导航容器
- 管理应用生命周期和状态同步
- 设置全局样式和布局

## 功能点目的

### 1. 服务初始化与生命周期管理
- 根据用户设置配置 API 基础 URL
- 建立 WebSocket 连接接收实时感知数据
- 管理 RSSI WiFi 扫描的启停

### 2. 主题系统
- 提供深色主题导航
- 自定义品牌色彩方案

### 3. 布局结构
- 手势处理根视图
- 安全区域适配
- 导航容器包装

### 4. 性能监控
- 记录应用启动时间用于性能分析

## 具体技术实现

### 核心依赖注入
```typescript
import { apiService } from '@/services/api.service';
import { rssiService } from '@/services/rssi.service';
import { wsService } from '@/services/ws.service';
```

### 状态管理集成
```typescript
const serverUrl = useSettingsStore((state) => state.serverUrl);
const rssiScanEnabled = useSettingsStore((state) => state.rssiScanEnabled);
```
使用 Zustand 选择器订阅特定状态，避免不必要的重渲染。

### WebSocket 连接管理
```typescript
useEffect(() => {
  apiService.setBaseUrl(serverUrl);
  const unsubscribe = wsService.subscribe(usePoseStore.getState().handleFrame);
  wsService.connect(serverUrl);

  return () => {
    unsubscribe();
    wsService.disconnect();
  };
}, [serverUrl]);
```
**关键流程**：
1. 设置 API 基础 URL
2. 订阅 WebSocket 帧数据到 poseStore
3. 建立 WebSocket 连接
4. 清理时取消订阅并断开连接

### RSSI 扫描管理
```typescript
useEffect(() => {
  if (!rssiScanEnabled) {
    rssiService.stopScanning();
    return;
  }
  const unsubscribe = rssiService.subscribe(() => {});
  rssiService.startScanning(2000);
  // ...cleanup
}, [rssiScanEnabled]);
```
扫描间隔：2000ms

### 性能监控
```typescript
useEffect(() => {
  (globalThis as { __appStartTime?: number }).__appStartTime = Date.now();
}, []);
```
将启动时间挂载到 globalThis 供其他模块访问。

### 导航主题配置
```typescript
const navigationTheme = {
  ...DarkTheme,
  colors: {
    ...DarkTheme.colors,
    background: '#0A0E1A',    // 深色背景
    card: '#0D1117',          // 卡片背景
    text: '#E2E8F0',          // 主文本
    border: '#1E293B',        // 边框
    primary: '#32B8C6',       // 品牌主色（青绿色）
  },
};
```

### 组件层次结构
```tsx
<GestureHandlerRootView>      // 手势处理
  <SafeAreaProvider>          // 安全区域
    <ThemeProvider>           // 主题上下文
      <NavigationContainer>   // 导航容器
        <RootNavigator />     // 根导航器
      </NavigationContainer>
    </ThemeProvider>
  </SafeAreaProvider>
  <StatusBar style="light" /> // 状态栏
</GestureHandlerRootView>
```

## 关键代码路径与文件引用

### 直接依赖
| 路径 | 用途 |
|------|------|
| `@/services/api.service` | HTTP API 客户端 |
| `@/services/rssi.service` | WiFi RSSI 扫描服务 |
| `@/services/ws.service` | WebSocket 连接管理 |
| `./src/theme/ThemeContext` | 主题上下文提供者 |
| `./src/stores/poseStore` | 姿态数据状态管理 |
| `./src/stores/settingsStore` | 用户设置状态管理 |
| `./src/navigation/RootNavigator` | 根导航组件 |

### 外部库依赖
| 库 | 用途 |
|----|----|
| `@react-navigation/native` | 导航容器和主题 |
| `react-native-gesture-handler` | 手势处理根视图 |
| `expo-status-bar` | 状态栏控制 |
| `react-native-safe-area-context` | 安全区域适配 |

## 依赖与外部交互

### 服务交互图
```
App.tsx
├── apiService (HTTP API)
│   └── 依赖 serverUrl (settingsStore)
├── wsService (WebSocket)
│   ├── 依赖 serverUrl
│   └── 推送数据到 poseStore.handleFrame
└── rssiService (WiFi 扫描)
    └── 依赖 rssiScanEnabled
```

### 状态流
```
settingsStore.serverUrl ──> apiService.setBaseUrl()
                        ──> wsService.connect()
                        
settingsStore.rssiScanEnabled ──> rssiService.start/stop()

wsService ──> poseStore.handleFrame(frame)
```

## 风险、边界与改进建议

### 风险
1. **内存泄漏风险**：useEffect 清理函数是否正确执行取决于组件卸载
2. **竞态条件**：serverUrl 快速变化可能导致多个 WebSocket 连接
3. **错误边界缺失**：没有 ErrorBoundary 捕获子组件错误
4. **RSSI 订阅空函数**：`rssiService.subscribe(() => {})` 是空实现，可能遗漏功能

### 边界
1. **单例服务假设**：所有服务都是单例模式，不支持多实例
2. **同步初始化**：服务在 effect 中初始化，可能有短暂延迟
3. **无重连 UI**：WebSocket 断开时无视觉反馈（由子组件处理）

### 改进建议

1. **添加错误边界**：
```typescript
import { ErrorBoundary } from './src/components/ErrorBoundary';

<ErrorBoundary>
  <RootNavigator />
</ErrorBoundary>
```

2. **优化 RSSI 订阅**：
```typescript
// 当前空订阅应替换为实际处理逻辑
const unsubscribe = rssiService.subscribe((networks) => {
  // 处理 WiFi 网络数据，如上传到服务器
  apiService.uploadRssiNetworks(networks);
});
```

3. **添加连接状态指示器**：
```typescript
const connectionStatus = usePoseStore((state) => state.connectionStatus);
// 在 StatusBar 或导航栏显示连接状态
```

4. **延迟加载优化**：
```typescript
// 使用 React.lazy 延迟加载非关键服务
const LazyRssiService = React.lazy(() => import('./src/services/rssi.service'));
```

5. **添加应用状态监听**：
```typescript
import { AppState } from 'react-native';

useEffect(() => {
  const subscription = AppState.addEventListener('change', (nextAppState) => {
    if (nextAppState === 'background') {
      wsService.disconnect();
      rssiService.stopScanning();
    } else if (nextAppState === 'active') {
      wsService.connect(serverUrl);
    }
  });
  return () => subscription.remove();
}, [serverUrl]);
```

6. **主题持久化同步优化**：
```typescript
// 当前 ThemeProvider 独立读取 settingsStore
// 建议通过 props 传递避免重复读取
const theme = useSettingsStore((state) => state.theme);
<ThemeProvider initialTheme={theme}>
```
