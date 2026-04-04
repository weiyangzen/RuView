# MATScreen/index.tsx 深度研究文档

## 场景与职责

`MATScreen/index.tsx` 是移动援助工具（Mobile Assistance Tool）的主屏幕组件，是应急救援场景下的核心界面。该组件整合 WiFi 感知数据流、WebView 可视化仪表盘和警报系统，为救援人员提供实时的幸存者检测和监控能力。

### 核心职责
1. **数据流整合**：连接 WiFi 感知 WebSocket 服务，接收实时数据
2. **状态管理**：协调 Zustand store 中的幸存者、警报和事件数据
3. **WebView 协调**：管理嵌入式 MAT 仪表盘的初始化和通信
4. **场景初始化**：创建训练场景、定义扫描区域
5. **UI 布局**：组织幸存者计数器、地图和警报列表的页面布局

---

## 功能点目的

### 1. 类型守卫函数
- **`isAlert`**：验证未知值是否符合 Alert 接口
- **`isSurvivor`**：验证未知值是否符合 Survivor 接口
- **目的**：确保从 WebView 接收的数据类型安全

### 2. 连接状态映射 (`resolveBannerState`)
- **目的**：将内部 ConnectionStatus 映射为 ConnectionBanner 接受的格式
- **映射规则**：`connecting` → `disconnected`

### 3. 场景种子数据
- **目的**：在 WebView 就绪后初始化训练场景
- **内容**：
  - 创建地震事件（旧金山坐标）
  - 添加矩形区域 Zone A
  - 添加圆形区域 Zone B
  - 同步到 matStore

### 4. 实时数据同步
- **目的**：将 poseStream 的最新帧数据转发到 WebView
- **触发时机**：WebView ready 且 lastFrame 更新时

---

## 具体技术实现

### 关键数据结构

```typescript
// 类型守卫
const isAlert = (value: unknown): value is Alert => {
  if (!value || typeof value !== 'object') return false;
  const record = value as Record<string, unknown>;
  return typeof record.id === 'string' && typeof record.message === 'string';
};

const isSurvivor = (value: unknown): value is Survivor => {
  if (!value || typeof value !== 'object') return false;
  const record = value as Record<string, unknown>;
  return typeof record.id === 'string' && typeof record.zone_id === 'string';
};
```

### 核心 Hook 使用

```typescript
// 数据流 Hook
const { connectionStatus, lastFrame } = usePoseStream();

// Store 选择器
const survivors = useMatStore((state) => state.survivors);
const alerts = useMatStore((state) => state.alerts);
const upsertSurvivor = useMatStore((state) => state.upsertSurvivor);
const addAlert = useMatStore((state) => state.addAlert);
const upsertEvent = useMatStore((state) => state.upsertEvent);

// WebView 桥接
const { webViewRef, ready, onMessage, sendFrameUpdate, postEvent } = useMatBridge({
  onSurvivorDetected: (survivor) => {
    if (isSurvivor(survivor)) upsertSurvivor(survivor);
  },
  onAlertGenerated: (alert) => {
    if (isAlert(alert)) addAlert(alert);
  },
});
```

### 场景初始化 Effect

```typescript
useEffect(() => {
  if (!ready || seededRef.current) return;

  // 创建事件
  const createEvent = postEvent('CREATE_EVENT');
  createEvent({
    type: 'earthquake',
    latitude: 37.7749,
    longitude: -122.4194,
    name: 'Training Scenario',
  });

  // 添加区域
  const addZone = postEvent('ADD_ZONE');
  addZone({ name: 'Zone A', zone_type: 'rectangle', x: 60, y: 60, width: 180, height: 120 });
  addZone({ name: 'Zone B', zone_type: 'circle', center_x: 300, center_y: 170, radius: 60 });

  // 同步到 store
  upsertEvent({
    event_id: 'training-scenario',
    disaster_type: 1,  // Earthquake
    latitude: 37.7749,
    longitude: -122.4194,
    description: 'Training Scenario',
  });

  seededRef.current = true;
}, [postEvent, upsertEvent, ready]);
```

### 帧数据同步 Effect

```typescript
useEffect(() => {
  if (ready && lastFrame) {
    sendFrameUpdate(lastFrame);
  }
}, [lastFrame, ready, sendFrameUpdate]);
```

### 布局计算

```typescript
const { height } = useWindowDimensions();
const webHeight = Math.max(240, Math.floor(height * 0.5));  // 至少 240px，最多 50% 屏幕高度
```

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/MATScreen/index.tsx`

### 依赖文件
| 路径 | 用途 |
|------|------|
| `react` | useEffect, useRef |
| `react-native` | useWindowDimensions, View |
| `@/components/ConnectionBanner` | 连接状态横幅 |
| `@/components/ThemedView` | 主题化容器 |
| `@/theme/colors` | 颜色主题 |
| `@/theme/spacing` | 间距规范 |
| `@/hooks/usePoseStream` | WiFi 感知数据流 |
| `@/stores/matStore` | MAT 状态管理 |
| `@/types/sensing` | ConnectionStatus, SensingFrame |
| `@/types/mat` | Alert, Survivor |
| `./AlertList` | 警报列表组件 |
| `./MatWebView` | WebView 容器 |
| `./SurvivorCounter` | 幸存者计数器 |
| `./useMatBridge` | WebView 通信桥接 |

### 数据流架构

```
┌─────────────────────────────────────────────────────────────┐
│                        Data Sources                         │
├─────────────────────────────────────────────────────────────┤
│  WebSocket (ws.service)        Simulation (fallback)        │
│       ↓                              ↓                      │
│  usePoseStream Hook            generateSimulatedData        │
│       ↓                              ↓                      │
└───────┬──────────────────────────────┬──────────────────────┘
        │                              │
        ↓                              ↓
┌─────────────────────────────────────────────────────────────┐
│                      PoseStore (Zustand)                    │
│  - connectionStatus                                          │
│  - lastFrame (SensingFrame)                                  │
│  - isSimulated                                               │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                        MATScreen                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Effect: Frame Sync                                   │  │
│  │  lastFrame → sendFrameUpdate() → WebView              │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Effect: Scene Initialization                         │  │
│  │  ready → CREATE_EVENT / ADD_ZONE → WebView            │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Callbacks: WebView → Native                          │  │
│  │  SURVIVOR_DETECTED → upsertSurvivor → matStore        │  │
│  │  ALERT_GENERATED → addAlert → matStore                │  │
│  └───────────────────────────────────────────────────────┘  │
└───────────────────────────┬─────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ↓                   ↓                   ↓
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│ SurvivorCounter│  │  MatWebView   │  │   AlertList   │
│               │  │               │  │               │
│ survivors[]   │  │  Canvas Map   │  │   alerts[]    │
└───────────────┘  └───────────────┘  └───────────────┘
```

---

## 依赖与外部交互

### 核心依赖

#### 1. usePoseStream Hook
```typescript
// @/hooks/usePoseStream
export interface UsePoseStreamResult {
  connectionStatus: ConnectionStatus;  // 'disconnected' | 'connecting' | 'connected' | 'simulated'
  lastFrame: SensingFrame | null;
  isSimulated: boolean;
}
```

#### 2. matStore (Zustand)
```typescript
// @/stores/matStore
interface MatState {
  events: DisasterEvent[];
  zones: ScanZone[];
  survivors: Survivor[];
  alerts: Alert[];
  upsertEvent: (event: DisasterEvent) => void;
  upsertSurvivor: (survivor: Survivor) => void;
  addAlert: (alert: Alert) => void;
}
```

#### 3. useMatBridge Hook
```typescript
// ./useMatBridge
type MatBridgeMessageType = 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE';
type MatIncomingType = 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED';

interface UseMatBridgeResult {
  webViewRef: RefObject<WebView | null>;
  ready: boolean;
  onMessage: (event: WebViewMessageEvent) => void;
  sendFrameUpdate: (frame: SensingFrame) => void;
  postEvent: (type: 'CREATE_EVENT' | 'ADD_ZONE') => (payload: unknown) => void;
}
```

### WebSocket 服务
- **服务类**: `ws.service.ts`
- **端点**: `/ws/sensing`
- **重连策略**: 指数退避（1s, 2s, 4s, 8s, 16s）
- **降级**: 10 次重连失败后切换到模拟数据

---

## 风险、边界与改进建议

### 当前风险

1. **硬编码场景数据**
   - 问题：训练场景的坐标、区域参数硬编码
   - 影响：无法动态配置不同训练场景
   - 建议：从配置或 API 加载场景定义

2. **类型守卫局限**
   - 问题：`isAlert` 和 `isSurvivor` 仅检查基本字段
   - 影响：部分有效但结构不完整的数据可能通过检查
   - 建议：使用更严格的验证（如 zod）

3. **重复状态管理**
   - 问题：事件数据同时发送到 WebView 和 matStore
   - 影响：可能导致状态不一致
   - 建议：统一状态源，WebView 从 store 订阅

4. **内存泄漏风险**
   - 问题：Effect 依赖项较多，可能意外触发
   - 建议：审查依赖数组，使用 eslint-plugin-react-hooks

5. **错误处理缺失**
   - 问题：无 WebView 通信错误处理
   - 影响：消息发送失败静默
   - 建议：添加重试机制和错误提示

### 边界情况

1. **WebView 未就绪**：场景初始化等待 ready 状态
2. **重复初始化**：使用 `seededRef` 防止多次种子数据注入
3. **连接中断**：自动降级到模拟数据
4. **屏幕旋转**：动态计算 WebView 高度

### 改进建议

1. **场景配置化**
   ```typescript
   interface ScenarioConfig {
     id: string;
     name: string;
     disasterType: DisasterType;
     location: { lat: number; lng: number };
     zones: ZoneConfig[];
   }
   ```

2. **严格类型验证**
   ```typescript
   import { z } from 'zod';
   const SurvivorSchema = z.object({
     id: z.string(),
     zone_id: z.string(),
     // ...
   });
   ```

3. **错误边界**
   ```typescript
   <ErrorBoundary fallback={<ErrorScreen />}>
     <MatWebView ... />
   </ErrorBoundary>
   ```

4. **性能优化**
   - 使用 `useShallow` 优化 store 选择器
   - 帧数据节流（throttle）避免过度更新

5. **功能增强**
   - 场景切换 UI
   - 手动刷新按钮
   - 连接诊断信息
   - 离线模式指示

### 测试建议
- 集成测试：WebSocket 连接/断开/重连流程
- 单元测试：类型守卫函数
- E2E 测试：完整场景初始化流程
- 性能测试：大量幸存者/警报时的渲染性能

### 相关文件扩展
- `/home/sansha/Github/RuView/ui/mobile/src/services/ws.service.ts` - WebSocket 服务实现
- `/home/sansha/Github/RuView/ui/mobile/src/assets/webview/mat-dashboard.html` - WebView 内嵌页面
