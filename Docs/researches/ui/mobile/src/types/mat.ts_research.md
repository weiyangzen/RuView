# mat.ts 研究文档

## 场景与职责

`mat.ts` 是 RuView 移动端应用的 Mass Casualty Incident (MCI) / Medical Assistance Team (MAT) 模块核心类型定义文件，位于 `ui/mobile/src/types/mat.ts`。它定义了灾难事件管理、扫描区域、幸存者检测和医疗分诊相关的完整数据模型，支持紧急救援场景下的伤员追踪和医疗资源分配。

## 功能点目的

### 1. 枚举类型定义

#### DisasterType (灾难类型)
- **目的**: 标准化灾难事件分类
- **用途**: 用于创建和分类灾难事件
- **取值**:
  - `BuildingCollapse = 0` - 建筑物倒塌
  - `Earthquake = 1` - 地震
  - `Landslide = 2` - 山体滑坡
  - `Avalanche = 3` - 雪崩
  - `Flood = 4` - 洪水
  - `MineCollapse = 5` - 矿难
  - `Industrial = 6` - 工业事故
  - `TunnelCollapse = 7` - 隧道坍塌
  - `Unknown = 8` - 未知类型

#### TriageStatus (分诊状态)
- **目的**: 实现 START/JumpSTART 医疗分诊协议
- **用途**: 根据伤情严重程度优先分配医疗资源
- **取值**:
  - `Immediate = 0` - 立即处理（红色标签）
  - `Delayed = 1` - 延迟处理（黄色标签）
  - `Minor = 2` - 轻伤（绿色标签）
  - `Deceased = 3` - 死亡/濒死（黑色标签）
  - `Unknown = 4` - 未知状态

#### ZoneStatus (区域状态)
- **目的**: 追踪扫描区域的作业状态
- **取值**:
  - `Active = 0` - 活跃扫描中
  - `Paused = 1` - 暂停
  - `Complete = 2` - 扫描完成
  - `Inaccessible = 3` - 无法进入

#### AlertPriority (警报优先级)
- **目的**: 区分警报紧急程度
- **取值**:
  - `Critical = 0` - 危急
  - `High = 1` - 高优先级
  - `Medium = 2` - 中优先级
  - `Low = 3` - 低优先级

### 2. 核心数据接口

#### DisasterEvent (灾难事件)
```typescript
interface DisasterEvent {
  event_id: string;        // 唯一标识符
  disaster_type: DisasterType;
  latitude: number;        // GPS 纬度
  longitude: number;       // GPS 经度
  description: string;     // 事件描述
}
```

#### ScanZone (扫描区域)
- **联合类型**: `RectangleZone | CircleZone`
- **用途**: 定义 WiFi 扫描的地理边界
- **字段**:
  - `id`, `name`: 标识信息
  - `zone_type`: 几何类型标记
  - `status`: ZoneStatus 枚举
  - `scan_count`/`detection_count`: 统计计数
  - `bounds_json`: 边界坐标 JSON 字符串

#### Survivor (幸存者)
```typescript
interface Survivor {
  id: string;
  zone_id: string;              // 所属区域
  x, y: number;                 // 2D 平面坐标
  depth: number;                // 深度/高度
  triage_status: TriageStatus;
  triage_color: string;         // 可视化颜色
  confidence: number;           // 检测置信度 (0-1)
  breathing_rate: number;       // 呼吸频率 (BPM)
  heart_rate: number;           // 心率 (BPM)
  first_detected: string;       // ISO 时间戳
  last_updated: string;         // ISO 时间戳
  is_deteriorating: boolean;    // 生命体征恶化标记
}
```

#### Alert (警报)
```typescript
interface Alert {
  id: string;
  survivor_id: string;          // 关联幸存者
  priority: AlertPriority;
  title: string;
  message: string;
  recommended_action: string;   // 建议操作
  triage_status: TriageStatus;
  location_x, location_y: number;
  created_at: string;           // ISO 时间戳
  priority_color: string;       // 可视化颜色
}
```

## 具体技术实现

### 类型层次结构

```
mat.ts 类型体系
├── 枚举类型
│   ├── DisasterType (9 种灾难类型)
│   ├── TriageStatus (5 种分诊级别)
│   ├── ZoneStatus (4 种区域状态)
│   └── AlertPriority (4 种优先级)
│
├── 实体接口
│   ├── DisasterEvent
│   ├── ScanZone (联合类型)
│   │   ├── RectangleZone
│   │   └── CircleZone
│   ├── Survivor
│   └── Alert
│
└── 业务逻辑
    └── 分诊颜色映射 (红/黄/绿/黑)
```

### 使用模式

#### 1. 状态管理 (Zustand Store)

**matStore.ts** 实现了完整的 CRUD 操作：

```typescript
export interface MatState {
  events: DisasterEvent[];
  zones: ScanZone[];
  survivors: Survivor[];
  alerts: Alert[];
  selectedEventId: string | null;
  
  // Actions
  upsertEvent: (event: DisasterEvent) => void;
  addZone: (zone: ScanZone) => void;
  upsertSurvivor: (survivor: Survivor) => void;
  addAlert: (alert: Alert) => void;
  setSelectedEvent: (id: string | null) => void;
}
```

**Upsert 模式**:
- `upsertEvent`: 基于 `event_id` 的插入或更新
- `addZone`: 基于 `id` 的插入或更新
- `upsertSurvivor`: 基于 `id` 的插入或更新
- `addAlert`: 基于 `id` 的插入或更新（去重）

#### 2. WebView 桥接通信

**useMatBridge.ts** 处理与 MAT WebView 的双向通信：

```typescript
type MatBridgeMessageType = 'CREATE_EVENT' | 'ADD_ZONE' | 'FRAME_UPDATE';
type MatIncomingType = 'READY' | 'SURVIVOR_DETECTED' | 'ALERT_GENERATED';

// 传入消息处理
onSurvivorDetected?: (survivor: Survivor) => void;
onAlertGenerated?: (alert: Alert) => void;
```

#### 3. UI 组件渲染

**AlertCard.tsx** - 警报卡片组件：
```typescript
const resolveSeverity = (alert: Alert): SeverityMeta => {
  if (alert.priority === AlertPriority.Critical) {
    return { label: 'URGENT', icon: '‼', color: colors.danger };
  }
  // ... 其他优先级映射
};
```

**SurvivorCounter.tsx** - 幸存者计数器：
```typescript
const getBreakdown = (survivors: Survivor[]): Breakdown => {
  // 按 TriageStatus 分组统计
  survivors.forEach((survivor) => {
    switch (survivor.triage_status) {
      case TriageStatus.Immediate: output.immediate += 1; break;
      // ...
    }
  });
};
```

## 关键代码路径与文件引用

### 被引用文件清单

| 文件路径 | 引用内容 | 用途 |
|---------|---------|------|
| `stores/matStore.ts` | 全部类型 | 状态管理 |
| `screens/MATScreen/useMatBridge.ts` | `Alert`, `Survivor` | WebView 桥接 |
| `screens/MATScreen/index.tsx` | `Alert`, `Survivor`, `ConnectionStatus` | 主屏幕 |
| `screens/MATScreen/AlertCard.tsx` | `AlertPriority`, `Alert` | 警报卡片 |
| `screens/MATScreen/SurvivorCounter.tsx` | `TriageStatus`, `Survivor` | 幸存者统计 |
| `screens/MATScreen/AlertList.tsx` | `Alert` | 警报列表 |
| `__tests__/stores/matStore.test.ts` | 全部类型 | 单元测试 |

### 引用详情

**matStore.ts**:
```typescript
import type { Alert, DisasterEvent, ScanZone, Survivor } from '@/types/mat';
```

**MATScreen/index.tsx**:
```typescript
import { Alert, type Survivor } from '@/types/mat';
import { type ConnectionStatus } from '@/types/sensing';
```

**matStore.test.ts**:
```typescript
import { AlertPriority, TriageStatus, ZoneStatus } from '@/types/mat';
import type { Alert, DisasterEvent, ScanZone, Survivor } from '@/types/mat';
```

## 依赖与外部交互

### 内部依赖

| 依赖文件 | 依赖内容 | 关系 |
|---------|---------|------|
| `types/sensing.ts` | `ConnectionStatus` | MATScreen 使用 |

### 外部系统集成

#### 后端 API 端点

| 类型 | 对应端点 | 说明 |
|-----|---------|------|
| `DisasterEvent` | `/api/v1/mat/events` | 事件管理 |
| `ScanZone` | `/api/v1/pose/zones` | 区域配置 |

#### WebView 通信协议

MAT WebView 通过 postMessage 与原生层交换数据：

**原生 → WebView**:
```typescript
{ type: 'CREATE_EVENT', payload: DisasterEvent }
{ type: 'ADD_ZONE', payload: ScanZone }
{ type: 'FRAME_UPDATE', payload: SensingFrame }
```

**WebView → 原生**:
```typescript
{ type: 'SURVIVOR_DETECTED', payload: Survivor }
{ type: 'ALERT_GENERATED', payload: Alert }
{ type: 'READY' }
```

### 常量定义

相关常量定义在 `constants/api.ts`:
```typescript
export const API_MAT_EVENTS_PATH = '/api/v1/mat/events';
```

## 风险、边界与改进建议

### 潜在风险

1. **bounds_json 字符串类型风险**:
   - 使用 JSON 字符串存储边界数据，失去类型安全
   - 运行时解析可能失败
   - **建议**: 使用结构化类型替代字符串，或使用 Zod 验证

2. **时间戳格式不一致**:
   - `first_detected`, `last_updated`, `created_at` 都是 string 类型
   - 未明确格式要求（ISO 8601？Unix 毫秒？）
   - **建议**: 使用 branded type 或 Date 对象

3. **坐标系不明确**:
   - `Survivor.x/y` 和 `Alert.location_x/y` 未说明坐标系
   - 像素坐标？米？相对坐标？
   - **建议**: 添加坐标系说明和单位注释

4. **triage_color 与 TriageStatus 可能不一致**:
   - `triage_color` 是自由字符串
   - 可能与 `TriageStatus` 的标准颜色不匹配
   - **建议**: 使用颜色映射函数替代存储

### 边界情况

1. **心率/呼吸率为 0**:
   - 可能表示检测失败或生命体征消失
   - UI 需要特殊处理（显示 "--" 或 "N/A"）

2. **confidence 为 NaN 或超出 [0,1]**:
   - 需要运行时验证和截断

3. **depth 为负值**:
   - 可能表示地面以上高度
   - 需要文档说明正负值的含义

4. **空字符串 ID**:
   - `event_id`, `zone_id` 等为空字符串时可能导致逻辑错误
   - **建议**: 添加非空验证

### 改进建议

1. **使用 branded types 增强类型安全**:
   ```typescript
   type EventId = string & { __brand: 'EventId' };
   type ZoneId = string & { __brand: 'ZoneId' };
   type ISOTimestamp = string & { __brand: 'ISO8601' };
   
   interface DisasterEvent {
     event_id: EventId;
     // ...
     timestamp: ISOTimestamp;
   }
   ```

2. **规范化颜色处理**:
   ```typescript
   // 移除 triage_color 字段，使用函数映射
   const getTriageColor = (status: TriageStatus): string => {
     const colors: Record<TriageStatus, string> = {
       [TriageStatus.Immediate]: '#FF0000',
       [TriageStatus.Delayed]: '#FFFF00',
       [TriageStatus.Minor]: '#00FF00',
       [TriageStatus.Deceased]: '#000000',
       [TriageStatus.Unknown]: '#808080',
     };
     return colors[status];
   };
   ```

3. **添加 Zod schema 验证**:
   ```typescript
   import { z } from 'zod';
   
   const SurvivorSchema = z.object({
     id: z.string().min(1),
     confidence: z.number().min(0).max(1),
     breathing_rate: z.number().min(0),
     heart_rate: z.number().min(0),
     // ...
   });
   ```

4. **坐标系文档化**:
   ```typescript
   interface Survivor {
     /**
      * X coordinate in zone-local coordinate system (meters from zone origin)
      * Range: [0, zone_width]
      */
     x: number;
     /**
      * Y coordinate in zone-local coordinate system (meters from zone origin)
      * Range: [0, zone_height]
      * Positive: North, Negative: South
      */
     y: number;
     /**
      * Depth below ground level (meters)
      * Positive: Below ground, Negative: Above ground
      */
     depth: number;
   }
   ```

5. **添加 PolygonZone 支持**:
   ```typescript
   interface PolygonZone {
     id: string;
     name: string;
     zone_type: 'polygon';
     status: ZoneStatus;
     scan_count: number;
     detection_count: number;
     vertices: Array<{ x: number; y: number }>;
   }
   
   export type ScanZone = RectangleZone | CircleZone | PolygonZone;
   ```
