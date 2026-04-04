# MATScreen 模块研究文档

> **研究范围**: `ui/mobile/src/screens/MATScreen` 及其直接依赖  
> **执行器**: kimi (k2p5)  
> **研究时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 业务场景
MATScreen 是 RuView 移动应用中的 **Mass Casualty Triage (大规模伤亡分类)** 功能模块，专为灾难救援场景设计。该屏幕集成 WiFi CSI (Channel State Information) 感知数据，实现：

- **实时幸存者检测**: 通过 WiFi 信号分析检测废墟/建筑内的生命体征
- **可视化区域管理**: 在 Canvas 地图上展示搜救区域和幸存者位置
- **智能分诊系统**: 根据生命体征自动分类伤者优先级 (START 分诊法)
- **实时警报推送**: 高优先级救援需求即时通知

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 数据桥接 | 通过 WebView 与内嵌 HTML5 Canvas 可视化引擎通信 |
| 状态管理 | 管理 survivors/alerts/zones/events 四重核心状态 |
| 实时渲染 | 50% 屏幕高度动态地图 + 幸存者计数器 + 警报列表 |
| 连接感知 | 显示连接状态横幅 (LIVE/SIMULATED/DISCONNECTED) |

---

## 2. 功能点目的

### 2.1 功能架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      MATScreen (index.tsx)                   │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐   │
│  │           ConnectionBanner (连接状态横幅)            │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         SurvivorCounter (幸存者统计面板)             │   │
│  │   Immediate | Delayed | Minimal | Expectant | Unknown│   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              MatWebView (地图可视化)                 │   │
│  │         ┌─────────────────────────┐                 │   │
│  │         │   mat-dashboard.html    │                 │   │
│  │         │  (Canvas 2D 渲染引擎)    │                 │   │
│  │         └─────────────────────────┘                 │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              AlertList (警报列表)                    │   │
│  │         ┌─────────────────────────┐                 │   │
│  │         │     AlertCard (卡片)    │                 │   │
│  │         │  URGENT/HIGH/NORMAL     │                 │   │
│  │         └─────────────────────────┘                 │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    useMatBridge (通信桥)                     │
│         React Native ⟷ WebView 双向消息总线                  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 各子组件功能目的

| 组件 | 文件 | 核心目的 |
|------|------|----------|
| `MATScreen` | `index.tsx` | 容器组件，协调数据流，初始化训练场景 |
| `SurvivorCounter` | `SurvivorCounter.tsx` | 显示幸存者总数及分诊状态分布 (5 类芯片) |
| `MatWebView` | `MatWebView.tsx` | 封装 react-native-webview，加载本地 HTML |
| `AlertList` | `AlertList.tsx` | 可滚动警报列表，空状态显示 "system nominal" |
| `AlertCard` | `AlertCard.tsx` | 单个警报卡片，按优先级显示颜色/图标 |
| `useMatBridge` | `useMatBridge.ts` | 自定义 Hook，管理 WebView 双向通信协议 |

---

## 3. 具体技术实现

### 3.1 关键数据流

```
┌────────────────┐     WebSocket      ┌─────────────────┐
│  SensingServer │◄──────────────────►│   ws.service    │
│  (Rust/ESP32)  │   /ws/sensing      │  (单例服务)      │
└────────────────┘                    └────────┬────────┘
                                               │
                                               ▼
┌────────────────┐                    ┌─────────────────┐
│   poseStore    │◄───────────────────│  usePoseStream  │
│  (Zustand)     │    lastFrame       │    (Hook)       │
└────────────────┘                    └────────┬────────┘
                                               │
                                               ▼
┌────────────────┐     FRAME_UPDATE     ┌──────────────┐
│ mat-dashboard  │◄─────────────────────│  useMatBridge │
│  (HTML/Canvas) │   (JSON via postMessage)  (Hook)    │
└───────┬────────┘                      └──────┬───────┘
        │                                      │
        │ SURVIVOR_DETECTED/ALERT_GENERATED    ▼
        └──────────────────────────────►┌──────────────┐
                                        │   matStore   │
                                        │  (Zustand)   │
                                        └──────┬───────┘
                                               │
                                               ▼
                                        ┌──────────────┐
                                        │  UI Re-render │
                                        │ SurvivorCounter
                                        │ AlertList     │
                                        └──────────────┘
```

### 3.2 核心数据结构

#### 3.2.1 MAT 领域类型 (`src/types/mat.ts`)

```typescript
// 分诊状态 (START 分诊法)
enum TriageStatus {
  Immediate = 0,   // 红色 - 立即救治
  Delayed = 1,     // 黄色 - 延迟救治
  Minor = 2,       // 绿色 - 轻伤
  Deceased = 3,    // 黑色 - 死亡/濒死
  Unknown = 4,     // 灰色 - 未知
}

// 警报优先级
enum AlertPriority {
  Critical = 0,    // 关键
  High = 1,        // 高
  Medium = 2,      // 中
  Low = 3,         // 低
}

// 幸存者实体
interface Survivor {
  id: string;
  zone_id: string;
  x: number;                    // 地图坐标
  y: number;
  depth: number;                // 深度 (负值表示地下)
  triage_status: TriageStatus;
  triage_color: string;         // 可视化颜色
  confidence: number;           // 检测置信度
  breathing_rate: number;
  heart_rate: number;
  first_detected: string;       // ISO8601
  last_updated: string;
  is_deteriorating: boolean;    // 生命体征恶化标记
}

// 警报实体
interface Alert {
  id: string;
  survivor_id: string;
  priority: AlertPriority;
  title: string;
  message: string;
  recommended_action: string;
  triage_status: TriageStatus;
  location_x: number;
  location_y: number;
  created_at: string;
  priority_color: string;
}
```

#### 3.2.2 WebView 通信协议

**Outgoing Messages (RN → WebView)**:
```typescript
type MatOutgoingMessage = {
  type: 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE';
  payload?: unknown;
}

// FRAME_UPDATE payload (SensingFrame)
{
  type: 'sensing_update',
  timestamp: number,
  nodes: [...],
  features: {
    mean_rssi: number,
    variance: number,
    motion_band_power: number,
    breathing_band_power: number,
    ...
  },
  classification: {
    motion_level: 'absent' | 'present_still' | 'active',
    presence: boolean,
    confidence: number
  },
  vital_signs: {
    breathing_bpm?: number,
    hr_proxy_bpm?: number
  }
}
```

**Incoming Messages (WebView → RN)**:
```typescript
type MatIncomingMessage = {
  type: 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED';
  payload?: unknown;
}

// SURVIVOR_DETECTED payload -> Survivor 对象
// ALERT_GENERATED payload -> Alert 对象
```

### 3.3 关键算法实现

#### 3.3.1 分诊推断算法 (`mat-dashboard.html`)

```javascript
// 基于生命体征自动推断分诊级别
inferTriage(vitalSigns, confidence) {
  const breathing = vitalSigns?.breathing_rate ?? 14;
  const heart = vitalSigns?.heart_rate ?? 70;
  
  // 高置信度 + 异常生命体征 = Immediate (红色)
  if (confidence > 0.82) {
    if (breathing < 10 || breathing > 35 || heart > 150) {
      return TRIAGE.Immediate;  // 红色
    }
    if (breathing >= 8 && breathing <= 34) {
      return TRIAGE.Delayed;    // 黄色
    }
  }
  
  // 正常范围 = Minimal (绿色)
  if (breathing >= 6 && breathing <= 28 && heart > 45 && heart < 180) {
    return TRIAGE.Minimal;
  }
  
  // 其他情况 = Expectant (黑色)
  return TRIAGE.Expectant;
}
```

#### 3.3.2 消息队列机制 (`useMatBridge.ts`)

```typescript
// 解决 WebView 加载时序问题
const queuedMessages = useRef<string[]>([]);

const sendMessage = useCallback((message: MatOutgoingMessage) => {
  const payload = JSON.stringify(message);
  if (isReadyRef.current && webViewRef.current) {
    webViewRef.current.postMessage(payload);  // 直接发送
    return;
  }
  queuedMessages.current.push(payload);  // 入队等待
}, []);

// WebView 就绪后刷新队列
const flush = useCallback(() => {
  while (queuedMessages.current.length > 0) {
    const payload = queuedMessages.current.shift();
    webViewRef.current?.postMessage(payload);
  }
}, []);
```

### 3.4 初始化训练场景

MATScreen 挂载后自动创建训练数据：

```typescript
useEffect(() => {
  if (!ready || seededRef.current) return;
  
  // 1. 创建灾难事件
  postEvent('CREATE_EVENT')({
    type: 'earthquake',
    latitude: 37.7749,
    longitude: -122.4194,
    name: 'Training Scenario',
  });
  
  // 2. 添加扫描区域
  postEvent('ADD_ZONE')({ name: 'Zone A', zone_type: 'rectangle', x: 60, y: 60, width: 180, height: 120 });
  postEvent('ADD_ZONE')({ name: 'Zone B', zone_type: 'circle', center_x: 300, center_y: 170, radius: 60 });
  
  // 3. 同步到本地状态
  upsertEvent({ event_id: 'training-scenario', ... });
  
  seededRef.current = true;
}, [postEvent, upsertEvent, ready]);
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图谱

```
ui/mobile/src/screens/MATScreen/
├── index.tsx ...................... 主入口，协调所有子组件
│   ├── usePoseStream() ........... @/hooks/usePoseStream
│   ├── useMatStore() ............. @/stores/matStore
│   ├── ConnectionBanner .......... @/components/ConnectionBanner
│   ├── ThemedView ................ @/components/ThemedView
│   ├── SurvivorCounter ........... ./SurvivorCounter
│   ├── MatWebView ................ ./MatWebView
│   └── AlertList ................. ./AlertList
│
├── useMatBridge.ts ................ WebView 通信 Hook
│   └── types: SensingFrame ....... @/types/sensing
│
├── MatWebView.tsx ................. WebView 封装
│   └── MAT_DASHBOARD_HTML ........ @/assets/webview/mat-dashboard.html
│
├── SurvivorCounter.tsx ............ 幸存者统计组件
│   └── types: TriageStatus ....... @/types/mat
│
├── AlertList.tsx .................. 警报列表组件
│   └── AlertCard ................. ./AlertCard
│
└── AlertCard.tsx .................. 警报卡片组件
    └── formatTime() .............. 本地时间格式化
```

### 4.2 关键文件清单

| 路径 | 行数 | 说明 |
|------|------|------|
| `src/screens/MATScreen/index.tsx` | 136 | 主屏幕组件，集成所有子模块 |
| `src/screens/MATScreen/useMatBridge.ts` | 118 | WebView 双向通信 Hook |
| `src/screens/MATScreen/MatWebView.tsx` | 26 | WebView 封装组件 |
| `src/screens/MATScreen/SurvivorCounter.tsx` | 89 | 幸存者统计与分诊分布 |
| `src/screens/MATScreen/AlertList.tsx` | 41 | 警报列表容器 |
| `src/screens/MATScreen/AlertCard.tsx` | 84 | 单个警报卡片 UI |
| `src/assets/webview/mat-dashboard.html` | 505 | Canvas 可视化引擎 (内嵌) |
| `src/stores/matStore.ts` | 74 | MAT 领域状态管理 (Zustand) |
| `src/types/mat.ts` | 93 | MAT 领域类型定义 |
| `src/__tests__/screens/MATScreen.test.tsx` | 79 | 单元测试 |

### 4.3 外部依赖引用

```typescript
// 来自 usePoseStream (数据输入)
const { connectionStatus, lastFrame } = usePoseStream();

// 来自 matStore (状态管理)
const survivors = useMatStore((state) => state.survivors);
const alerts = useMatStore((state) => state.alerts);
const upsertSurvivor = useMatStore((state) => state.upsertSurvivor);
const addAlert = useMatStore((state) => state.addAlert);
const upsertEvent = useMatStore((state) => state.upsertEvent);

// 来自 useMatBridge (通信能力)
const { webViewRef, ready, onMessage, sendFrameUpdate, postEvent } = useMatBridge({
  onSurvivorDetected: (survivor) => { ... },
  onAlertGenerated: (alert) => { ... },
});
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `react-native-webview` | 13.16.0 | 内嵌 Canvas 可视化引擎 |
| `zustand` | 5.0.11 | 状态管理 |
| `react-native` | 0.83.2 | 核心框架 |
| `expo` | ~55.0.4 | 开发运行时 |
| `@react-navigation/bottom-tabs` | ^7.15.3 | 底部导航集成 |

### 5.2 与导航系统的集成

```typescript
// src/navigation/MainTabs.tsx
const MATScreen = wrapLazy(() => import('../screens/MATScreen'), 'MAT');

// 导航配置
<Tab.Screen
  name="MAT"
  component={MATScreen}
  options={{
    tabBarBadge: matAlertCount > 0 ? matAlertCount : undefined,  // 警报角标
    tabBarIcon: ({ color, size }) => (
      <Ionicons name="shield-checkmark" size={size} color={color} />
    ),
  }}
/>
```

### 5.3 与感知数据流的集成

```
┌─────────────────────────────────────────────────────────────┐
│                     数据流架构                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ESP32/Rust 感知服务器                                     │
│        │                                                    │
│        ▼ WebSocket (/ws/sensing)                           │
│   ┌─────────────┐                                           │
│   │ ws.service  │  ◄── 单例，管理连接/重连/模拟数据         │
│   └──────┬──────┘                                           │
│          │                                                  │
│          ▼                                                  │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│   │  LiveScreen │    │ VitalsScreen│    │  MATScreen  │    │
│   │  (3D 点云)   │    │ (生命体征)   │    │ (分诊地图)   │    │
│   └─────────────┘    └─────────────┘    └─────────────┘    │
│                                          (本研究对象)       │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 WebView 内嵌引擎

`mat-dashboard.html` 是一个完整的 Canvas 2D 渲染引擎，包含：

- **MatDashboard 类**: 核心逻辑，管理 zones/survivors/alerts
- **渲染循环**: `requestAnimationFrame` 驱动，60fps
- **网格系统**: 40px 网格线，深色背景 (#0a0e1a)
- **区域渲染**: 矩形/圆形区域，蓝色边框
- **幸存者渲染**: 菱形标记 + 深度标注
- **消息桥接**: `window.ReactNativeWebView.postMessage`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **类型安全漏洞** | 中 | `isAlert`/`isSurvivor` 类型守卫仅检查部分字段，可能通过恶意构造数据 |
| **WebView 内存泄漏** | 中 | `removeClippedSubviews={false}` 在 AlertList 中可能导致大列表内存问题 |
| **消息队列无限增长** | 低 | 如果 WebView 长期不 ready，queuedMessages 可能无限增长 |
| **硬编码训练数据** | 低 | 经纬度、区域坐标等硬编码，生产环境需移除 |
| **XSS 风险** | 低 | `originWhitelist={["*"]}` 和 `mixedContentMode="always"` 放宽安全限制 |

### 6.2 边界条件

```typescript
// 1. 连接状态映射边界
const resolveBannerState = (status: ConnectionStatus) => {
  if (status === 'connecting') {
    return 'disconnected';  // connecting 显示为 disconnected
  }
  return status;
};

// 2. WebView 高度计算边界
const webHeight = Math.max(240, Math.floor(height * 0.5));  // 最小 240px

// 3. 幸存者位置边界 (Canvas 内)
survivor.x = Math.max(5, Math.min(560, x));  // 硬编码边界
survivor.y = Math.max(5, Math.min(280, y));

// 4. 警报去重边界
addAlert: (alert) => {
  if (state.alerts.some((item) => item.id === alert.id)) {
    return { alerts: state.alerts.map((item) => 
      item.id === alert.id ? alert : item
    )};
  }
  return { alerts: [...state.alerts, alert] };
}
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **分离训练模式与生产模式**
   ```typescript
   // 建议添加环境判断
   const isTrainingMode = process.env.NODE_ENV === 'development';
   useEffect(() => {
     if (!isTrainingMode || !ready || seededRef.current) return;
     // 仅开发环境初始化训练数据
   }, []);
   ```

2. **WebView 加载状态管理**
   ```typescript
   // 建议添加加载超时处理
   const [loadState, setLoadState] = useState<'loading' | 'ready' | 'error'>('loading');
   useEffect(() => {
     const timer = setTimeout(() => {
       if (loadState === 'loading') setLoadState('error');
     }, 10000);
     return () => clearTimeout(timer);
   }, []);
   ```

3. **类型守卫强化**
   ```typescript
   // 建议完整字段校验
   const isSurvivor = (value: unknown): value is Survivor => {
     if (!value || typeof value !== 'object') return false;
     const s = value as Record<string, unknown>;
     return (
       typeof s.id === 'string' &&
       typeof s.zone_id === 'string' &&
       typeof s.x === 'number' &&
       typeof s.y === 'number' &&
       typeof s.triage_status === 'number' &&
       s.triage_status >= 0 && s.triage_status <= 4
     );
   };
   ```

#### 6.3.2 性能优化

1. **AlertList 虚拟化**
   ```typescript
   // 当前使用 FlatList 但未启用虚拟化优化
   // 建议添加：
   <FlatList
     maxToRenderPerBatch={10}
     windowSize={5}
     getItemLayout={(data, index) => ({ 
       length: ALERT_CARD_HEIGHT, 
       offset: ALERT_CARD_HEIGHT * index, 
       index 
     })}
   />
   ```

2. **Canvas 渲染优化**
   ```javascript
   // mat-dashboard.html 中
   // 当前：每帧全量重绘
   // 建议：脏矩形检测，仅重绘变化区域
   ```

#### 6.3.3 可测试性

1. **当前测试覆盖**
   - 模块导出检查 ✓
   - 基础渲染测试 ✓
   - 连接横幅显示 ✓

2. **建议补充测试**
   ```typescript
   // 1. WebView 消息处理测试
   it('handles SURVIVOR_DETECTED message', () => {
     const { result } = renderHook(() => useMatBridge({
       onSurvivorDetected: mockCallback
     }));
     act(() => {
       result.current.onMessage({ 
         nativeEvent: { data: JSON.stringify({ 
           type: 'SURVIVOR_DETECTED', 
           payload: mockSurvivor 
         })}
       });
     });
     expect(mockCallback).toHaveBeenCalledWith(mockSurvivor);
   });

   // 2. 消息队列刷新测试
   it('flushes queued messages when ready', () => {
     // 验证队列机制
   });

   // 3. 训练场景初始化测试
   it('seeds training data on mount', () => {
     // 验证 postEvent 调用
   });
   ```

### 6.4 监控与调试

建议添加以下调试能力：

```typescript
// useMatBridge.ts 中添加调试日志
const DEBUG = __DEV__;
const sendMessage = useCallback((message: MatOutgoingMessage) => {
  if (DEBUG) console.log('[MATBridge] →', message.type);
  // ...
}, []);

const onMessage = useCallback((event: WebViewMessageEvent) => {
  const payload = safeParseJson(event.nativeEvent.data);
  if (DEBUG) console.log('[MATBridge] ←', payload?.type);
  // ...
}, []);
```

---

## 7. 附录

### 7.1 相关 ADR

- **ADR-034**: expo-mobile-app - 移动应用技术选型决策

### 7.2 相关文档

- `ui/mobile/README.md` - 移动端整体说明
- `docs/adr/ADR-034-expo-mobile-app.md` - 技术架构决策记录

### 7.3 测试命令

```bash
cd ui/mobile
npm test -- --testPathPattern=MATScreen
npm test -- --testPathPattern=matStore
```

---

*文档结束*
