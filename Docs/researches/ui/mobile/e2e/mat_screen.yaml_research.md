# mat_screen.yaml 研究文档

## 文件基本信息

- **文件路径**: `ui/mobile/e2e/mat_screen.yaml`
- **文件类型**: Maestro E2E 测试配置（占位符）
- **关联目录**: `ui/mobile/src/screens/MATScreen/`

---

## 场景与职责

`mat_screen.yaml` 是 Maestro 移动 E2E 测试框架的测试用例占位文件，用于定义 **MATScreen（大规模事故分类屏幕）** 的端到端测试流程。

### MATScreen 屏幕职责

MATScreen（Mass Accident Triage）是 WiFi-DensePose 移动应用的灾难救援场景专用屏幕，负责：

1. **灾难事件管理**：创建和管理地震、塌方等灾难事件
2. **扫描区域定义**：支持矩形和圆形扫描区域的配置
3. **幸存者检测与追踪**：实时显示检测到的幸存者位置与状态
4. **警报系统**：基于生命体征异常自动生成优先级警报
5. **WebView 地图可视化**：集成交互式地图显示扫描区域和幸存者位置

---

## 功能点目的

### 1. 灾难事件初始化

**目的**：为救援行动建立数字化的事件上下文

**功能**：
- 自动创建训练场景（Training Scenario）
- 支持事件类型：地震、塌方、滑坡、雪崩、洪水等
- 地理坐标定位（latitude/longitude）

### 2. 扫描区域管理

**目的**：定义 WiFi CSI 扫描的物理范围

**支持的区域类型**：
| 类型 | 属性 | 用途 |
|------|------|------|
| rectangle | x, y, width, height | 建筑物内部房间 |
| circle | center_x, center_y, radius | 开放区域/广场 |

### 3. 幸存者追踪

**目的**：持续监控被检测人员的生命体征和位置

**追踪数据**：
- 位置坐标（x, y, depth）
- 分诊状态（TriageStatus: Immediate/Delayed/Minor/Deceased/Unknown）
- 生命体征（呼吸率、心率）
- 置信度与恶化趋势检测

### 4. 智能警报

**目的**：自动识别需要紧急干预的情况

**警报优先级**：
```typescript
enum AlertPriority {
  Critical = 0,  // 立即响应
  High = 1,      // 优先处理
  Medium = 2,    // 常规处理
  Low = 3,       // 记录备查
}
```

---

## 具体技术实现

### 关键流程

```
MATScreen 初始化流程:
┌─────────────────────────────────────────────────────────────┐
│  1. usePoseStream() Hook 初始化（与 LiveScreen 共享）        │
│     └─> 建立 WebSocket 连接                                  │
├─────────────────────────────────────────────────────────────┤
│  2. useMatBridge() Hook 初始化                               │
│     └─> 创建 WebView 引用                                    │
│     └─> 设置消息处理器（onSurvivorDetected/onAlertGenerated）│
├─────────────────────────────────────────────────────────────┤
│  3. WebView Ready 后初始化事件                               │
│     ├─> CREATE_EVENT: 创建训练场景                           │
│     ├─> ADD_ZONE: 添加 Zone A（矩形）                        │
│     └─> ADD_ZONE: 添加 Zone B（圆形）                        │
├─────────────────────────────────────────────────────────────┤
│  4. 实时数据流                                               │
│     ├─> 后端 SensingFrame -> FRAME_UPDATE -> WebView         │
│     ├─> WebView <- SURVIVOR_DETECTED <- 幸存者数据           │
│     └─> WebView <- ALERT_GENERATED <- 警报数据               │
├─────────────────────────────────────────────────────────────┤
│  5. 状态更新                                                 │
│     └─> matStore 更新 survivors/alerts -> UI 重渲染          │
└─────────────────────────────────────────────────────────────┘
```

### WebView Bridge 通信协议

**MAT -> WebView（Outgoing）**:
```typescript
type MatBridgeMessageType = 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE';

// 创建事件
{ type: 'CREATE_EVENT', payload: {
  type: 'earthquake',
  latitude: 37.7749,
  longitude: -122.4194,
  name: 'Training Scenario'
}}

// 添加区域
{ type: 'ADD_ZONE', payload: {
  name: 'Zone A',
  zone_type: 'rectangle',
  x: 60, y: 60, width: 180, height: 120
}}

// 帧更新
{ type: 'FRAME_UPDATE', payload: SensingFrame }
```

**WebView -> MAT（Incoming）**:
```typescript
type MatIncomingType = 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED';

// WebView 就绪
{ type: 'READY' }

// 检测到幸存者
{ type: 'SURVIVOR_DETECTED', payload: Survivor }

// 生成警报
{ type: 'ALERT_GENERATED', payload: Alert }
```

### 消息队列机制

**useMatBridge.ts** 实现了消息队列确保消息不丢失：

```typescript
export const useMatBridge = (options) => {
  const webViewRef = useRef<WebView | null>(null);
  const isReadyRef = useRef(false);
  const queuedMessages = useRef<string[]>([]);  // 消息队列
  
  const sendMessage = useCallback((message) => {
    const payload = JSON.stringify(message);
    if (isReadyRef.current && webViewRef.current) {
      // WebView 就绪，直接发送
      webViewRef.current.postMessage(payload);
      return;
    }
    // WebView 未就绪，加入队列
    queuedMessages.current.push(payload);
  }, []);
  
  const flush = useCallback(() => {
    // WebView Ready 后刷新队列
    while (queuedMessages.current.length > 0) {
      const payload = queuedMessages.current.shift();
      webViewRef.current?.postMessage(payload);
    }
  }, []);
  
  const onMessage = useCallback((event) => {
    const message = safeParseJson(event.nativeEvent.data);
    if (message.type === 'READY') {
      isReadyRef.current = true;
      flush();  // 刷新队列
    }
    // ...处理其他消息类型
  }, [flush]);
  
  return { webViewRef, ready, onMessage, sendFrameUpdate, postEvent };
};
```

### 状态管理

**matStore.ts（Zustand）**:
```typescript
export interface MatState {
  events: DisasterEvent[];      // 灾难事件列表
  zones: ScanZone[];            // 扫描区域列表
  survivors: Survivor[];        // 幸存者列表
  alerts: Alert[];              // 警报列表
  selectedEventId: string | null;
  
  upsertEvent: (event: DisasterEvent) => void;
  addZone: (zone: ScanZone) => void;
  upsertSurvivor: (survivor: Survivor) => void;
  addAlert: (alert: Alert) => void;
  setSelectedEvent: (id: string | null) => void;
}
```

### 类型守卫

**MATScreen/index.tsx** 使用类型守卫确保数据安全：

```typescript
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

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `ui/mobile/src/screens/MATScreen/index.tsx` | MATScreen 主组件，事件初始化与数据流协调 |
| `ui/mobile/src/screens/MATScreen/useMatBridge.ts` | WebView Bridge Hook，消息队列管理 |
| `ui/mobile/src/screens/MATScreen/MatWebView.tsx` | WebView 组件封装 |
| `ui/mobile/src/screens/MATScreen/SurvivorCounter.tsx` | 幸存者计数器 UI |
| `ui/mobile/src/screens/MATScreen/AlertList.tsx` | 警报列表组件 |
| `ui/mobile/src/screens/MATScreen/AlertCard.tsx` | 单个警报卡片 |
| `ui/mobile/src/stores/matStore.ts` | MAT 状态管理（Zustand） |

### 类型定义

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/types/mat.ts` | DisasterEvent、Survivor、Alert、ScanZone 等类型 |
| `ui/mobile/src/types/sensing.ts` | SensingFrame 类型（共享） |

### 枚举定义

```typescript
// ui/mobile/src/types/mat.ts

enum DisasterType {
  BuildingCollapse = 0,
  Earthquake = 1,
  Landslide = 2,
  Avalanche = 3,
  Flood = 4,
  MineCollapse = 5,
  Industrial = 6,
  TunnelCollapse = 7,
  Unknown = 8,
}

enum TriageStatus {
  Immediate = 0,   // 红色 - 立即处理
  Delayed = 1,     // 黄色 - 延迟处理
  Minor = 2,       // 绿色 - 轻微伤
  Deceased = 3,    // 黑色 - 死亡
  Unknown = 4,     // 未知
}

enum AlertPriority {
  Critical = 0,
  High = 1,
  Medium = 2,
  Low = 3,
}

enum ZoneStatus {
  Active = 0,
  Paused = 1,
  Complete = 2,
  Inaccessible = 3,
}
```

---

## 依赖与外部交互

### 外部依赖

```json
{
  "react-native-webview": "WebView 组件",
  "zustand": "状态管理",
  "react-native-svg": "SVG 图表组件"
}
```

### 数据模型

**Survivor（幸存者）**:
```typescript
interface Survivor {
  id: string;                    // 唯一标识
  zone_id: string;               // 所属区域
  x: number;                     // X 坐标
  y: number;                     // Y 坐标
  depth: number;                 // 深度（用于塌方场景）
  triage_status: TriageStatus;   // 分诊状态
  triage_color: string;          // 状态颜色（红/黄/绿/黑）
  confidence: number;            // 检测置信度
  breathing_rate: number;        // 呼吸率
  heart_rate: number;            // 心率
  first_detected: string;        // ISO 时间戳
  last_updated: string;          // ISO 时间戳
  is_deteriorating: boolean;     // 生命体征恶化趋势
}
```

**Alert（警报）**:
```typescript
interface Alert {
  id: string;                    // 唯一标识
  survivor_id: string;           // 关联幸存者
  priority: AlertPriority;       // 优先级
  title: string;                 // 标题
  message: string;               // 详细消息
  recommended_action: string;    // 建议行动
  triage_status: TriageStatus;   // 当前分诊状态
  location_x: number;            // 位置 X
  location_y: number;            // 位置 Y
  created_at: string;            // ISO 时间戳
  priority_color: string;        // 优先级颜色
}
```

### 与 ZonesScreen 的关系

MATScreen 和 ZonesScreen 共享 `signalField` 数据，但关注点不同：

| 屏幕 | 关注点 | 主要可视化 |
|------|--------|-----------|
| MATScreen | 救援操作、幸存者追踪、警报管理 | WebView 地图 + 警报列表 |
| ZonesScreen | 占用热力图、人员位置 | SVG 热力图 + 楼层平面图 |

---

## 风险、边界与改进建议

### 已知风险

1. **WebView 消息队列溢出**
   - 风险：如果 WebView 长时间未就绪，消息队列可能无限增长
   - 缓解：建议添加队列长度限制和超时清理

2. **幸存者 ID 冲突**
   - 风险：不同区域可能生成相同 ID 的幸存者
   - 缓解：建议使用 `zone_id + local_id` 复合键

3. **警报风暴**
   - 风险：异常生命体征可能生成大量重复警报
   - 当前缓解：`addAlert` 使用 ID 去重，但同一幸存者的不同问题可能产生多个警报

### 边界条件

| 场景 | 行为 |
|------|------|
| WebView 加载失败 | 幸存者计数器和警报列表仍可用，地图显示空白 |
| 无幸存者检测 | 显示 "0 survivors detected" |
| 大量警报（>100） | 列表性能可能下降，建议虚拟化 |
| 模拟模式 | 使用模拟数据生成幸存者位置 |

### 改进建议

1. **E2E 测试完善**
   - 当前 `mat_screen.yaml` 为空占位符
   - 建议添加测试流程：
     ```yaml
     appId: com.wifidensepose.mobile
     ---
     - launchApp
     - tapOn: "MAT"
     - assertVisible: "Survivors"
     - assertVisible: "Zone A"
     - assertVisible: "Zone B"
     ```

2. **消息队列优化**
   ```typescript
   // 建议添加队列限制
   const MAX_QUEUE_SIZE = 100;
   const sendMessage = useCallback((message) => {
     if (queuedMessages.current.length >= MAX_QUEUE_SIZE) {
       queuedMessages.current.shift();  // 丢弃最旧消息
     }
     queuedMessages.current.push(payload);
   }, []);
   ```

3. **警报去重增强**
   - 当前仅基于 ID 去重
   - 建议添加基于幸存者 ID + 警报类型的去重

4. **离线支持**
   - 当前依赖 WebSocket 实时数据
   - 建议添加本地缓存和同步机制

5. **可访问性**
   - 警报列表应支持屏幕阅读器
   - 建议添加 `accessibilityLabel` 描述优先级和行动建议
