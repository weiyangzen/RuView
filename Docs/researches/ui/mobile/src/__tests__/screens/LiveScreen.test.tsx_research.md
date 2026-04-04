# LiveScreen.test.tsx 研究文档

## 场景与职责

`LiveScreen.test.tsx` 是 WiFi-DensePose Mobile 应用中 **LiveScreen（实时视图屏幕）** 的单元测试文件。该测试文件负责验证 LiveScreen 组件的核心功能，包括模块导出、渲染行为以及加载状态显示。

LiveScreen 是应用的核心功能屏幕之一，用于展示实时的 WiFi CSI（Channel State Information）感知数据可视化，包括：
- 实时 3D 高斯点云渲染（Gaussian Splatting）
- 连接状态显示（Live/Simulated/RSSI 模式）
- FPS 帧率监控
- RSSI 信号强度显示
- 人员检测计数

## 功能点目的

### 1. 模块导出验证
- 验证 `LiveScreen` 组件是否正确导出
- 验证默认导出（default export）是否可用
- 确保组件可以被其他模块正确导入

### 2. 渲染稳定性验证
- 验证组件在 ThemeProvider 包裹下能够正常渲染
- 确保组件不会因渲染错误而崩溃
- 验证 toJSON() 输出不为 null

### 3. 加载状态验证
- 验证当实时渲染器未就绪时显示 "Loading live renderer" 提示
- 确保用户体验在初始化阶段有明确反馈

## 具体技术实现

### 测试框架与工具
- **测试框架**: Jest + React Native Testing Library (`@testing-library/react-native`)
- **渲染函数**: `render()` 用于渲染组件
- **匹配器**: `toBeDefined()`, `toBe()`, `toBeNull()`, `toBeTruthy()`

### Mock 策略

#### 1. usePoseStream Hook Mock
```typescript
jest.mock('@/hooks/usePoseStream', () => ({
  usePoseStream: () => ({
    connectionStatus: 'simulated' as const,
    lastFrame: null,
    isSimulated: true,
  }),
}));
```
- **目的**: 隔离 WebSocket 连接依赖，避免测试时建立真实网络连接
- **返回值**: 模拟为 "simulated" 模式，表示使用模拟数据

#### 2. react-native-svg Mock
```typescript
jest.mock('react-native-svg', () => {
  const { View } = require('react-native');
  return {
    __esModule: true,
    default: View,
    Svg: View,
    Circle: View,
    // ... 其他组件映射为 View
  };
});
```
- **目的**: SVG 组件在测试环境中需要被模拟，因为它们依赖原生模块
- **实现**: 将所有 SVG 组件映射为普通的 React Native View 组件

### 测试用例详解

| 测试用例 | 目的 | 验证点 |
|---------|------|--------|
| `module exports LiveScreen component` | 命名导出验证 | `mod.LiveScreen` 存在且为函数 |
| `default export is also available` | 默认导出验证 | `mod.default` 存在 |
| `renders without crashing` | 渲染稳定性 | `toJSON()` 不为 null |
| `renders loading state when not ready` | 加载状态 | 显示 "Loading live renderer" 文本 |

### 依赖的组件上下文

#### LiveScreen 组件结构 (`ui/mobile/src/screens/LiveScreen/index.tsx`)
```
LiveScreen/
├── index.tsx              # 主组件
├── LiveHUD.tsx            # 头部信息展示
├── GaussianSplatWebView.tsx      # Native WebView 渲染器
└── GaussianSplatWebView.web.tsx  # Web 平台渲染器
```

#### 核心状态管理
- **usePoseStream Hook**: 提供 `connectionStatus`, `lastFrame`, `isSimulated`
- **内部 State**: `ready`, `fps`, `error`, `viewerKey`
- **平台判断**: `isWeb = Platform.OS === 'web'`

#### 渲染模式
| 模式 | 条件 | 说明 |
|-----|------|------|
| LIVE | `status === 'connected' && !isSimulated` | 实时数据流 |
| SIM | `isSimulated || frame?.source === 'simulated'` | 模拟数据 |
| RSSI | 其他情况 | 仅 RSSI 信号 |

## 关键代码路径与文件引用

### 测试文件
- **路径**: `ui/mobile/src/__tests__/screens/LiveScreen.test.tsx`
- **大小**: 60 行

### 被测组件
- **主组件**: `ui/mobile/src/screens/LiveScreen/index.tsx`
- **子组件**: 
  - `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx`
  - `ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.tsx`
  - `ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.web.tsx`

### 依赖的 Hooks
- `ui/mobile/src/hooks/usePoseStream.ts` - WebSocket 数据流管理

### 依赖的 Store
- `ui/mobile/src/stores/poseStore.ts` - 姿态/感知数据状态管理

### 依赖的服务
- `ui/mobile/src/services/ws.service.ts` - WebSocket 服务
- `ui/mobile/src/services/simulation.service.ts` - 模拟数据生成

### 依赖的类型
- `ui/mobile/src/types/sensing.ts` - SensingFrame, ConnectionStatus 等类型定义

## 依赖与外部交互

### 运行时依赖
```
LiveScreen.test.tsx
├── @/hooks/usePoseStream (mocked)
├── react-native-svg (mocked)
├── @/screens/LiveScreen (被测组件)
├── @/theme/ThemeContext (ThemeProvider)
└── @testing-library/react-native
```

### 被测组件依赖树
```
LiveScreen
├── usePoseStream Hook
│   └── wsService (WebSocket)
├── LiveHUD Component
│   ├── StatusDot
│   ├── ModeBadge
│   └── ThemedText
├── WebLiveViewer / NativeLiveViewer
│   └── GaussianSplatWebView
└── ErrorBoundary
```

### 数据流
```
ws.service.ts (WebSocket/Simulation)
    ↓
usePoseStream Hook
    ↓
LiveScreen Component
    ↓
LiveHUD / GaussianSplatWebView
```

## 风险、边界与改进建议

### 当前风险

1. **Mock 覆盖不完整**
   - 仅 mock 了 `usePoseStream` 和 `react-native-svg`
   - `GaussianSplatWebView` 内部的 WebView 交互未测试
   - 平台特定代码（web vs native）分支覆盖不足

2. **交互测试缺失**
   - 未测试点击 "Retry" 按钮的错误恢复流程
   - 未测试 LiveHUD 的点击切换面板功能
   - 未测试 FPS 更新逻辑

3. **状态转换未验证**
   - 未测试从 loading 到 ready 的状态转换
   - 未测试 error 状态的渲染
   - 未测试不同 connectionStatus 下的 UI 差异

### 边界情况

1. **WebView 加载失败**
   - 当前测试使用模拟的 SVG，但 WebView 错误处理路径未覆盖
   - `handleError` 回调的触发场景未测试

2. **数据流边界**
   - `lastFrame` 为 null 的情况已测试
   - 但 `lastFrame` 包含不完整数据的情况未测试

3. **平台差异**
   - Web 平台和 Native 平台的渲染路径不同
   - 测试仅在 Node 环境运行，未覆盖真实 Native 环境

### 改进建议

1. **增加交互测试**
```typescript
// 建议添加
it('retries loading when error occurs', () => {
  // 模拟 WebView 错误，测试 Retry 按钮
});

it('toggles HUD panel on press', () => {
  // 测试 LiveHUD 面板的显示/隐藏切换
});
```

2. **增加状态转换测试**
```typescript
// 建议添加
it('transitions from loading to ready', () => {
  // 测试 ready 状态变化后的 UI 更新
});

it('renders error state correctly', () => {
  // 测试错误状态的 UI 渲染
});
```

3. **完善 Mock**
```typescript
// 建议添加 GaussianSplatWebView 的 mock
jest.mock('@/screens/LiveScreen/GaussianSplatWebView', () => {
  return {
    GaussianSplatWebView: (props: any) => {
      // 模拟 onReady/onError 回调触发
      useEffect(() => {
        setTimeout(() => props.onReady?.(), 100);
      }, []);
      return <View testID="gaussian-splat-webview" />;
    }
  };
});
```

4. **集成测试建议**
   - 考虑使用 Detox 或 Appium 进行 E2E 测试
   - 测试真实的 WebView 渲染行为
   - 验证与后端 WebSocket 的集成

5. **性能测试**
   - FPS 渲染性能基准测试
   - 内存泄漏检测（WebView 实例管理）
