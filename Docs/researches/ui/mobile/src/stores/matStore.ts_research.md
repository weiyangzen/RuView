# matStore.ts 深度研究文档

## 文件信息
- **路径**: `ui/mobile/src/stores/matStore.ts`
- **大小**: 1,988 bytes
- **所属模块**: Mobile UI - State Management

---

## 1. 场景与职责

### 1.1 业务场景
matStore 是 WiFi-DensePose 移动应用中的 **MAT (Mission Assessment Tool) 模块状态管理器**，专门用于管理灾害救援场景中的关键数据：

- **灾害事件管理**: 跟踪多个灾害事件（地震、建筑倒塌、山体滑坡等）
- **扫描区域管理**: 管理救援扫描区域（矩形/圆形区域）
- **幸存者追踪**: 记录检测到的幸存者信息及其生命体征
- **告警系统**: 管理实时告警（生命体征异常、需要立即救援等）

### 1.2 核心职责
1. **集中式数据存储**: 作为 MAT 模块的单一数据源 (Single Source of Truth)
2. **实时数据更新**: 支持从 WebView Bridge 接收幸存者检测和告警数据
3. **数据持久化**: 在内存中维护当前会话的救援数据状态
4. **UI 状态同步**: 为 MATScreen 及其子组件提供响应式数据

---

## 2. 功能点目的

### 2.1 状态属性

| 属性 | 类型 | 目的 |
|------|------|------|
| `events` | `DisasterEvent[]` | 存储所有灾害事件列表 |
| `zones` | `ScanZone[]` | 存储扫描区域（矩形或圆形） |
| `survivors` | `Survivor[]` | 存储检测到的幸存者信息 |
| `alerts` | `Alert[]` | 存储系统生成的告警 |
| `selectedEventId` | `string \| null` | 当前选中的事件ID |

### 2.2 操作方法

| 方法 | 功能 | 使用场景 |
|------|------|----------|
| `upsertEvent` | 插入或更新灾害事件 | 创建新事件或更新事件信息 |
| `addZone` | 添加或更新扫描区域 | 定义新的扫描范围 |
| `upsertSurvivor` | 插入或更新幸存者 | WebView 检测到新幸存者 |
| `addAlert` | 添加或更新告警 | 系统生成新的告警通知 |
| `setSelectedEvent` | 设置当前选中事件 | 用户切换查看不同事件 |

---

## 3. 具体技术实现

### 3.1 技术栈
- **状态管理库**: Zustand 5.0.11
- **语言**: TypeScript
- **更新模式**: 不可变更新 (Immutable Updates)

### 3.2 关键流程

#### 3.2.1 Upsert 模式实现
所有更新操作采用 **Upsert（插入或更新）** 模式：

```typescript
upsertEvent: (event) => {
  set((state) => {
    const index = state.events.findIndex((item) => item.event_id === event.event_id);
    if (index === -1) {
      return { events: [...state.events, event] };  // 插入新项
    }
    const events = [...state.events];
    events[index] = event;  // 更新现有项
    return { events };
  });
}
```

**设计理由**:
- 避免重复数据
- 支持实时数据流（同一幸存者多次检测时更新位置/状态）
- 保持数组引用稳定性（配合 React 渲染优化）

#### 3.2.2 数据流架构
```
WebView (MAT Visualization)
    ↓ (postMessage)
useMatBridge hook
    ↓ (onSurvivorDetected / onAlertGenerated)
matStore.upsertSurvivor / matStore.addAlert
    ↓ (Zustand state update)
MATScreen / SurvivorCounter / AlertList (Re-render)
```

### 3.3 数据结构定义

#### 3.3.1 类型依赖 (`types/mat.ts`)
```typescript
// 灾害类型枚举
enum DisasterType {
  BuildingCollapse = 0, Earthquake = 1, Landslide = 2,
  Avalanche = 3, Flood = 4, MineCollapse = 5,
  Industrial = 6, TunnelCollapse = 7, Unknown = 8
}

// 检伤分类状态
enum TriageStatus {
  Immediate = 0,   // 立即处理（红色）
  Delayed = 1,     // 延迟处理（黄色）
  Minor = 2,       // 轻伤（绿色）
  Deceased = 3,    // 死亡（黑色）
  Unknown = 4      // 未知
}

// 扫描区域状态
enum ZoneStatus { Active = 0, Paused = 1, Complete = 2, Inaccessible = 3 }

// 告警优先级
enum AlertPriority { Critical = 0, High = 1, Medium = 2, Low = 3 }
```

#### 3.3.2 核心接口
```typescript
interface DisasterEvent {
  event_id: string;
  disaster_type: DisasterType;
  latitude: number;
  longitude: number;
  description: string;
}

interface Survivor {
  id: string;
  zone_id: string;
  x: number; y: number; depth: number;
  triage_status: TriageStatus;
  triage_color: string;
  confidence: number;
  breathing_rate: number;
  heart_rate: number;
  first_detected: string;  // ISO timestamp
  last_updated: string;
  is_deteriorating: boolean;
}

interface Alert {
  id: string;
  survivor_id: string;
  priority: AlertPriority;
  title: string;
  message: string;
  recommended_action: string;
  location_x: number; location_y: number;
  created_at: string;
  priority_color: string;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
```
matStore.ts
├── imports
│   ├── zustand (create)
│   └── types/mat.ts (类型定义)
└── exports
    ├── MatState (接口)
    └── useMatStore (Hook)
```

### 4.2 调用方（消费者）

| 文件路径 | 使用方式 | 用途 |
|----------|----------|------|
| `screens/MATScreen/index.tsx` | `useMatStore((state) => state.survivors/alerts/upsertSurvivor/addAlert/upsertEvent)` | 主界面数据展示与更新 |
| `navigation/MainTabs.tsx` | `useMatStore((state) => state.alerts.length)` | 底部导航栏告警计数徽章 |

### 4.3 数据流入路径
```
MATScreen/useMatBridge.ts
├── WebView 消息解析
│   ├── 'SURVIVOR_DETECTED' → upsertSurvivor()
│   └── 'ALERT_GENERATED' → addAlert()
└── 初始数据注入
    └── CREATE_EVENT → upsertEvent()
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `zustand` | ^5.0.11 | 轻量级状态管理 |
| `@/types/mat` | 内部 | 类型定义 |

### 5.2 与 WebView 的交互
matStore 通过 `useMatBridge` hook 与内嵌 WebView 通信：

```typescript
// MATScreen/index.tsx
const { onMessage } = useMatBridge({
  onSurvivorDetected: (survivor) => {
    if (isSurvivor(survivor)) upsertSurvivor(survivor);
  },
  onAlertGenerated: (alert) => {
    if (isAlert(alert)) addAlert(alert);
  },
});
```

### 5.3 与 poseStore 的关系
- **poseStore**: 管理实时感知数据流（CSI 信号、生命体征）
- **matStore**: 管理聚合后的救援业务数据（幸存者、告警）
- 两者通过 MATScreen 协调：`lastFrame` 从 poseStore 流向 WebView 进行可视化

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **内存泄漏** | 中 | 数据数组无限增长，长时间运行可能占用大量内存 |
| **无持久化** | 中 | 应用重启后所有救援数据丢失 |
| **无数据清理** | 低 | 缺少清空特定事件/区域数据的方法 |
| **类型守卫不足** | 低 | 依赖运行时类型检查（isSurvivor/isAlert） |

### 6.2 边界情况

1. **重复 ID 处理**: Upsert 逻辑确保同一 ID 的数据会被更新而非重复添加
2. **空数组操作**: 所有查找操作在空数组时返回 -1，安全处理
3. **并发更新**: Zustand 的 set 函数保证状态更新原子性

### 6.3 改进建议

#### 6.3.1 短期改进
```typescript
// 建议添加数据清理方法
removeEvent: (eventId: string) => set((state) => ({
  events: state.events.filter(e => e.event_id !== eventId)
}));

clearAll: () => set({
  events: [], zones: [], survivors: [], alerts: [], selectedEventId: null
});
```

#### 6.3.2 中期改进
1. **数据持久化**: 使用 Zustand persist 中间件将数据保存到 AsyncStorage
2. **数据分页**: 对 survivors/alerts 实现虚拟滚动或分页加载
3. **数据过期**: 添加时间戳检查，自动清理过期数据

#### 6.3.3 长期改进
1. **服务端同步**: 与后端 API 同步，支持多设备数据共享
2. **离线支持**: 实现离线队列，网络恢复后同步数据
3. **数据压缩**: 对大量历史数据进行压缩存储

### 6.4 测试覆盖
- **单元测试**: `__tests__/stores/matStore.test.ts` (198 行)
- 覆盖场景: 初始状态、upsert 逻辑、多数据项管理
- 测试建议: 添加边界测试（空ID、特殊字符、大数据量）

---

## 7. 总结

matStore 是 MAT 模块的核心数据中心，采用简洁的 Zustand 实现，支持灾害救援场景下的实时数据管理。其 Upsert 模式设计适合流式数据更新，但缺乏持久化和数据清理机制，建议在后续版本中逐步完善。
