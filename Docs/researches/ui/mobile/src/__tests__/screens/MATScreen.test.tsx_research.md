# MATScreen.test.tsx 研究文档

## 场景与职责

`MATScreen.test.tsx` 是 WiFi-DensePose Mobile 应用中 **MATScreen（Mass Casualty Triage / 大规模伤亡分诊屏幕）** 的单元测试文件。该屏幕用于灾难救援场景，提供：

- **幸存者检测与追踪**: 实时显示检测到的幸存者位置、生命体征
- **分诊状态管理**: 根据 START 分诊协议标记伤员优先级（Immediate/Delayed/Minor/Deceased）
- **区域管理**: 定义和管理扫描区域（Zone）
- **告警系统**: 实时显示关键告警信息
- **WebView 集成**: 通过内嵌 WebView 运行 MAT（Mass Casualty Triage）可视化仪表盘

MATScreen 是应急响应人员的核心工具界面，将 WiFi CSI 感知数据转化为可操作的救援信息。

## 功能点目的

### 1. 模块导出验证
- 验证 `MATScreen` 命名导出和默认导出的可用性
- 确保组件符合模块接口契约

### 2. 渲染稳定性验证
- 验证组件在 ThemeProvider 上下文中正常渲染
- 确保 WebView 集成不会导致测试崩溃

### 3. 连接状态横幅验证
- 验证根据模拟状态正确显示 "SIMULATED DATA" 横幅
- 确保用户清楚当前数据模式

## 具体技术实现

### 测试框架与工具
- **测试框架**: Jest + React Native Testing Library
- **核心 API**: `render()`, `toJSON()`, `getByText()`

### Mock 策略详解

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
- 模拟感知数据流为模拟模式
- 避免测试时建立真实 WebSocket 连接

#### 2. react-native-svg Mock
```typescript
jest.mock('react-native-svg', () => {
  const { View } = require('react-native');
  return {
    __esModule: true,
    default: View,
    Svg: View,
    // ... SVG 组件映射为 View
  };
});
```
- SVG 组件在测试环境需要 mock
- 所有 SVG 元素替换为可渲染的 View

#### 3. MatWebView Mock
```typescript
jest.mock('@/screens/MATScreen/MatWebView', () => {
  const { View } = require('react-native');
  return {
    MatWebView: (props: any) => 
      require('react').createElement(View, { testID: 'mat-webview', ...props }),
  };
});
```
- 隔离 WebView 原生依赖
- 保留 props 传递能力用于测试验证

#### 4. useMatBridge Hook Mock
```typescript
jest.mock('@/screens/MATScreen/useMatBridge', () => ({
  useMatBridge: () => ({
    webViewRef: { current: null },
    ready: false,
    onMessage: jest.fn(),
    sendFrameUpdate: jest.fn(),
    postEvent: jest.fn(() => jest.fn()),
  }),
}));
```
- 模拟 WebView 与 React Native 的双向通信桥
- `ready: false` 模拟初始未就绪状态
- `postEvent` 返回函数以支持柯里化调用

### 被测组件架构

#### MATScreen 组件 (`ui/mobile/src/screens/MATScreen/index.tsx`)
```typescript
export const MATScreen = () => {
  // 1. 获取感知数据流
  const { connectionStatus, lastFrame } = usePoseStream();
  
  // 2. 获取 MAT 状态管理
  const survivors = useMatStore((state) => state.survivors);
  const alerts = useMatStore((state) => state.alerts);
  
  // 3. 初始化 WebView 通信桥
  const { webViewRef, ready, onMessage, sendFrameUpdate, postEvent } = useMatBridge({
    onSurvivorDetected: (survivor) => { /* ... */ },
    onAlertGenerated: (alert) => { /* ... */ },
  });
  
  // 4. 初始化训练场景（仅一次）
  useEffect(() => {
    if (!ready || seededRef.current) return;
    // CREATE_EVENT, ADD_ZONE 初始化
  }, [postEvent, upsertEvent, ready]);
  
  // 5. 发送帧数据到 WebView
  useEffect(() => {
    if (ready && lastFrame) {
      sendFrameUpdate(lastFrame);
    }
  }, [lastFrame, ready, sendFrameUpdate]);
  
  return (
    <ThemedView>
      <ConnectionBanner status={resolveBannerState(connectionStatus)} />
      <SurvivorCounter survivors={survivors} />
      <MatWebView webViewRef={webViewRef} onMessage={onMessage} />
      <AlertList alerts={alerts} />
    </ThemedView>
  );
};
```

### 类型守卫函数
```typescript
const isAlert = (value: unknown): value is Alert => {
  const record = value as Record<string, unknown>;
  return typeof record.id === 'string' && typeof record.message === 'string';
};

const isSurvivor = (value: unknown): value is Survivor => {
  const record = value as Record<string, unknown>;
  return typeof record.id === 'string' && typeof record.zone_id === 'string';
};
```
- 运行时类型检查确保 WebView 消息数据安全
- TypeScript 类型谓词（type predicate）提供类型收窄

### 状态映射
```typescript
const resolveBannerState = (status: ConnectionStatus): 'connected' | 'simulated' | 'disconnected' => {
  if (status === 'connecting') return 'disconnected';
  return status;
};
```
- `connecting` 状态映射为 UI 显示的 `disconnected`
- 简化用户感知的连接状态

## 关键代码路径与文件引用

### 测试文件
- **路径**: `ui/mobile/src/__tests__/screens/MATScreen.test.tsx`
- **大小**: 79 行

### 被测组件
- **主组件**: `ui/mobile/src/screens/MATScreen/index.tsx` (136 行)
- **子组件**:
  - `ui/mobile/src/screens/MATScreen/MatWebView.tsx` (26 行)
  - `ui/mobile/src/screens/MATScreen/AlertList.tsx` (41 行)
  - `ui/mobile/src/screens/MATScreen/AlertCard.tsx` (84 行)
  - `ui/mobile/src/screens/MATScreen/SurvivorCounter.tsx` (89 行)

### 核心 Hooks
- `ui/mobile/src/screens/MATScreen/useMatBridge.ts` (118 行)
  - WebView ↔ React Native 双向通信桥
  - 消息队列管理（ready 前缓存消息）
  - 类型安全的消息协议

### 状态管理
- `ui/mobile/src/stores/matStore.ts` (74 行)
  - Zustand store 管理 MAT 状态
  - survivors, alerts, zones, events

### 类型定义
- `ui/mobile/src/types/mat.ts` (93 行)
  - DisasterType, TriageStatus, ZoneStatus 枚举
  - Survivor, Alert, ScanZone 接口

### 依赖服务
- `ui/mobile/src/services/ws.service.ts` - WebSocket 连接
- `ui/mobile/src/hooks/usePoseStream.ts` - 感知数据流

## 依赖与外部交互

### 组件依赖树
```
MATScreen
├── usePoseStream Hook
│   └── wsService
├── useMatStore (Zustand)
├── useMatBridge Hook
│   ├── webViewRef (WebView ref)
│   ├── ready state
│   ├── onMessage (WebView → RN)
│   ├── sendFrameUpdate (RN → WebView)
│   └── postEvent (RN → WebView)
├── ConnectionBanner Component
├── SurvivorCounter Component
│   └── ThemedText
├── MatWebView Component
│   └── react-native-webview
└── AlertList Component
    └── AlertCard
```

### WebView 通信协议

####  outgoing 消息 (RN → WebView)
```typescript
type MatBridgeMessageType = 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE';

// CREATE_EVENT
{
  type: 'CREATE_EVENT',
  payload: {
    type: 'earthquake',
    latitude: 37.7749,
    longitude: -122.4194,
    name: 'Training Scenario'
  }
}

// ADD_ZONE
{
  type: 'ADD_ZONE',
  payload: {
    name: 'Zone A',
    zone_type: 'rectangle' | 'circle',
    // ... 几何参数
  }
}

// FRAME_UPDATE
{
  type: 'FRAME_UPDATE',
  payload: SensingFrame
}
```

#### incoming 消息 (WebView → RN)
```typescript
type MatIncomingType = 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED';

// READY
{ type: 'READY' }

// SURVIVOR_DETECTED
{
  type: 'SURVIVOR_DETECTED',
  payload: Survivor
}

// ALERT_GENERATED
{
  type: 'ALERT_GENERATED',
  payload: Alert
}
```

### 数据流
```
WebSocket Server
    ↓
ws.service.ts
    ↓
usePoseStream Hook
    ↓
MATScreen
    ├──→ sendFrameUpdate → MatWebView (HTML/JS)
    ←─── onMessage ←────── MatWebView
    │
    ↓
useMatStore (survivors, alerts)
    ↓
SurvivorCounter / AlertList
```

## 风险、边界与改进建议

### 当前风险

1. **WebView 集成测试不足**
   - 仅 mock 了 MatWebView，未测试真实通信
   - `onMessage` 回调的多种消息类型未覆盖
   - `ready` 状态变化流程未验证

2. **业务逻辑测试缺失**
   - `isAlert` 和 `isSurvivor` 类型守卫未测试
   - 幸存者/告警的 upsert 逻辑未验证
   - 训练场景初始化逻辑未测试

3. **错误处理未覆盖**
   - WebView 加载失败场景
   - 消息解析错误处理
   - 无效 survivor/alert 数据过滤

### 边界情况

1. **消息队列边界**
   - `useMatBridge` 在 `ready=false` 时缓存消息
   - 大量消息堆积时的内存管理
   - 消息 flush 顺序保证

2. **WebView 生命周期**
   - 组件卸载时 WebView 清理
   - 内存泄漏风险（ref 管理）

3. **数据同步边界**
   - `lastFrame` 高频更新时的性能
   - 多次 `sendFrameUpdate` 调用频率控制

### 改进建议

1. **增强通信协议测试**
```typescript
// 建议添加
it('handles READY message from WebView', () => {
  const { getByTestId } = render(<MATScreen />);
  const webView = getByTestId('mat-webview');
  
  // 模拟 WebView 发送 READY 消息
  fireEvent(webView, 'message', {
    nativeEvent: { data: JSON.stringify({ type: 'READY' }) }
  });
  
  // 验证 ready 状态变化后的行为
});

it('processes SURVIVOR_DETECTED message', () => {
  // 测试幸存者检测消息处理
});

it('processes ALERT_GENERATED message', () => {
  // 测试告警生成消息处理
});
```

2. **添加类型守卫测试**
```typescript
// 建议添加
it('validates survivor data structure', () => {
  // 测试 isSurvivor 类型守卫
  expect(isSurvivor({ id: '1', zone_id: 'A' })).toBe(true);
  expect(isSurvivor({ id: 1, zone_id: 'A' })).toBe(false);
  expect(isSurvivor(null)).toBe(false);
});
```

3. **完善状态管理测试**
```typescript
// 建议添加
it('updates survivor count when new survivor detected', () => {
  // 验证 matStore 状态更新
});

it('adds alert to list when generated', () => {
  // 验证告警列表更新
});
```

4. **性能优化建议**
   - `sendFrameUpdate` 添加节流（throttle）控制
   - 考虑使用 `requestAnimationFrame` 协调渲染
   - 大列表（alerts）使用虚拟滚动

5. **安全考虑**
   - WebView `originWhitelist` 当前为 `["*"]`，生产环境应限制
   - 消息 payload 应增加更严格的验证
   - 考虑添加消息签名验证
