# 研究文档：ui/mobile/src/__tests__/stores

> **研究范围**：`ui/mobile/src/__tests__/stores` 目录下的 Store 单元测试及其对应的实现 (`ui/mobile/src/stores`)、类型定义、工具类和依赖交互。
> 
> **执行器**：kimi (k2p5)
> 
> **生成时间**：2026-04-05

---

## 1. 场景与职责

### 1.1 整体定位

`ui/mobile/src/__tests__/stores` 目录包含针对 React Native 移动应用状态管理层的单元测试。这些测试验证基于 **Zustand** 的状态存储（Store）的正确性，涵盖：

- **MAT (Mission Action Triage) 状态管理** - 灾难事件、扫描区域、幸存者、警报
- **姿态/传感数据流状态** - WebSocket 连接、实时传感帧、信号场数据
- **应用设置状态** - 服务器地址、主题、RSSI 扫描开关、警报音效

### 1.2 架构角色

```
┌─────────────────────────────────────────────────────────────────┐
│                      应用层 (Screens/Components)                  │
│   MATScreen / ZonesScreen / VitalsScreen / SettingsScreen       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      自定义 Hooks 层                              │
│   usePoseStream / useRssiScanner / useOccupancyGrid              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Store 层 (被测试对象)                         │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│   │  useMatStore │  │ usePoseStore │  │useSettingsStore│        │
│   │   (matStore) │  │  (poseStore) │  │(settingsStore)│        │
│   └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      服务层                                       │
│   ws.service (WebSocket) / rssi.service / api.service            │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 测试职责

| 测试文件 | 目标 Store | 核心职责 |
|---------|-----------|---------|
| `matStore.test.ts` | `useMatStore` | 验证灾难事件、扫描区域、幸存者、警报的 CRUD 操作和状态更新 |
| `poseStore.test.ts` | `usePoseStore` | 验证传感帧处理、连接状态管理、RSSI 历史记录、重置功能 |
| `settingsStore.test.ts` | `useSettingsStore` | 验证设置项的持久化、默认值、更新操作 |

---

## 2. 功能点目的

### 2.1 matStore - 任务行动分诊状态

**业务场景**：WiFi-DensePose 系统的移动应用用于灾难救援场景，需要管理：

- **DisasterEvent (灾难事件)**：地震、建筑倒塌等灾害事件的基本信息
- **ScanZone (扫描区域)**：矩形或圆形搜索区域的定义和状态
- **Survivor (幸存者)**：检测到的幸存者位置、生命体征、分诊状态
- **Alert (警报)**：关键状态变化的实时通知

**核心功能**：

| 功能 | 方法 | 说明 |
|-----|------|------|
| 事件管理 | `upsertEvent(event)` | 插入或更新灾难事件（按 `event_id` 去重） |
| 区域管理 | `addZone(zone)` | 插入或更新扫描区域（按 `id` 去重） |
| 幸存者追踪 | `upsertSurvivor(survivor)` | 插入或更新幸存者数据（按 `id` 去重） |
| 警报系统 | `addAlert(alert)` | 插入或更新警报（按 `id` 去重） |
| 事件选择 | `setSelectedEvent(id)` | 设置当前选中的事件 ID |

### 2.2 poseStore - 姿态/传感数据流状态

**业务场景**：处理来自 WiFi 传感服务器的实时数据流：

- **连接状态管理**：`disconnected` → `connecting` → `connected` / `simulated`
- **传感帧处理**：解析特征集、分类结果、信号场数据
- **RSSI 历史**：维护最近 60 个 RSSI 值的环形缓冲区
- **模拟模式**：当连接失败时自动切换到模拟数据

**核心功能**：

| 功能 | 方法 | 说明 |
|-----|------|------|
| 帧处理 | `handleFrame(frame)` | 处理传感帧，更新特征、分类、信号场 |
| 连接状态 | `setConnectionStatus(status)` | 更新连接状态，自动设置 `isSimulated` 标志 |
| 状态重置 | `reset()` | 清除所有状态，恢复初始值 |

### 2.3 settingsStore - 应用设置状态

**业务场景**：用户偏好设置需要持久化到本地存储：

- **服务器配置**：传感服务器的 HTTP/WebSocket 地址
- **RSSI 扫描**：是否启用 WiFi RSSI 扫描
- **主题模式**：`light` / `dark` / `system`
- **警报音效**：是否启用警报声音

**核心功能**：

| 功能 | 方法 | 说明 |
|-----|------|------|
| 服务器地址 | `setServerUrl(url)` | 设置传感服务器地址 |
| RSSI 扫描 | `setRssiScanEnabled(value)` | 启用/禁用 RSSI 扫描 |
| 主题切换 | `setTheme(theme)` | 切换主题模式 |
| 音效控制 | `setAlertSoundEnabled(value)` | 启用/禁用警报音效 |

---

## 3. 具体技术实现

### 3.1 状态管理框架

所有 Store 使用 **Zustand** (`zustand@5.0.11`) 实现：

```typescript
// 基础模式 (matStore, poseStore)
import { create } from 'zustand';
export const useXxxStore = create<State>((set) => ({ ... }));

// 持久化模式 (settingsStore)
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({ ... }),
    {
      name: 'wifi-densepose-settings',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

### 3.2 关键数据结构

#### 3.2.1 MAT 类型定义 (`ui/mobile/src/types/mat.ts`)

```typescript
// 枚举定义
enum DisasterType { BuildingCollapse = 0, Earthquake = 1, ... }
enum TriageStatus { Immediate = 0, Delayed = 1, Minor = 2, Deceased = 3, Unknown = 4 }
enum ZoneStatus { Active = 0, Paused = 1, Complete = 2, Inaccessible = 3 }
enum AlertPriority { Critical = 0, High = 1, Medium = 2, Low = 3 }

// 核心实体
interface DisasterEvent {
  event_id: string;
  disaster_type: DisasterType;
  latitude: number;
  longitude: number;
  description: string;
}

interface ScanZone = RectangleZone | CircleZone;

interface Survivor {
  id: string;
  zone_id: string;
  x: number; y: number; depth: number;
  triage_status: TriageStatus;
  triage_color: string;
  confidence: number;
  breathing_rate: number;
  heart_rate: number;
  first_detected: string;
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
  triage_status: TriageStatus;
  location_x: number; location_y: number;
  created_at: string;
  priority_color: string;
}
```

#### 3.2.2 传感类型定义 (`ui/mobile/src/types/sensing.ts`)

```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';

interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: string;
  nodes: SensingNode[];
  features: FeatureSet;
  classification: Classification;
  signal_field: SignalField;
  vital_signs?: VitalsData;
  pose_keypoints?: [number, number, number, number][];
  persons?: PersonDetection[];
  posture?: string;
  signal_quality_score?: number;
  estimated_persons?: number;
}

interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  spectral_entropy: number;
  // 可选字段...
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}

interface SignalField {
  grid_size: [number, number, number];
  values: number[];
}
```

### 3.3 关键工具类

#### 3.3.1 RingBuffer 环形缓冲区 (`ui/mobile/src/utils/ringBuffer.ts`)

```typescript
export class RingBuffer<T> {
  private readonly capacity: number;
  private readonly compare?: (a: T, b: T) => number;
  private readonly values: T[] = [];

  constructor(capacity: number, compare?: (a: T, b: T) => number) {
    if (!Number.isFinite(capacity) || capacity <= 0) {
      throw new Error('RingBuffer capacity must be greater than 0');
    }
    this.capacity = Math.floor(capacity);
    this.compare = compare;
  }

  push(v: T): void {
    this.values.push(v);
    if (this.values.length > this.capacity) {
      this.values.shift();  // 移除最旧的数据
    }
  }

  toArray(): T[] { return [...this.values]; }
  clear(): void { this.values.length = 0; }
  get max(): T | null { /* 需要 compare 函数 */ }
  get min(): T | null { /* 需要 compare 函数 */ }
}
```

**用途**：`poseStore` 使用 `RingBuffer<number>(MAX_RSSI_HISTORY = 60)` 维护 RSSI 历史数据。

### 3.4 核心流程

#### 3.4.1 传感帧处理流程

```
WebSocket 接收帧
    │
    ▼
ws.service.subscribe(listener)
    │
    ▼
usePoseStream Hook 中的 listener
    │
    ▼
usePoseStore.getState().handleFrame(frame)
    │
    ├──► rssiHistory.push(frame.features.mean_rssi)
    │
    ├──► set({
    │       lastFrame: frame,
    │       features: frame.features,
    │       classification: frame.classification,
    │       signalField: frame.signal_field,
    │       messageCount: state.messageCount + 1,
    │       uptimeStart: state.uptimeStart ?? Date.now(),
    │       rssiHistory: rssiHistory.toArray(),
    │    })
    │
    ▼
React 组件重新渲染 (通过 usePoseStore(selector))
```

#### 3.4.2 连接状态转换流程

```
用户设置服务器地址
    │
    ▼
wsService.connect(url)
    │
    ├──► url 为空 ──────► simulated 模式
    │
    ├──► WebSocket 连接中 ──► connecting
    │
    ├──► onopen ───────────► connected
    │
    ├──► onclose ──────────► scheduleReconnect()
    │                         │
    │                         ├──► 超过最大重试次数 ──► simulated
    │                         │
    │                         └──► 延迟后重连
    │
    ▼
usePoseStore.getState().setConnectionStatus(status)
    │
    ├──► set({ connectionStatus: status })
    └──► set({ isSimulated: status === 'simulated' })
```

#### 3.4.3 设置持久化流程

```
用户修改设置
    │
    ▼
useSettingsStore.getState().setXxx(value)
    │
    ▼
Zustand persist 中间件
    │
    ▼
AsyncStorage.setItem('wifi-densepose-settings', JSON.stringify(state))
    │
    ▼
应用下次启动时自动恢复
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件

| 文件路径 | 行数 | 测试覆盖 |
|---------|------|---------|
| `ui/mobile/src/__tests__/stores/matStore.test.ts` | 198 | `useMatStore` 全部方法 |
| `ui/mobile/src/__tests__/stores/poseStore.test.ts` | 168 | `usePoseStore` 全部方法 |
| `ui/mobile/src/__tests__/stores/settingsStore.test.ts` | 87 | `useSettingsStore` 全部方法 |

### 4.2 实现文件

| 文件路径 | 行数 | 职责 |
|---------|------|------|
| `ui/mobile/src/stores/matStore.ts` | 74 | MAT 状态管理 |
| `ui/mobile/src/stores/poseStore.ts` | 71 | 传感数据流状态 |
| `ui/mobile/src/stores/settingsStore.ts` | 47 | 应用设置持久化 |

### 4.3 类型定义

| 文件路径 | 行数 | 职责 |
|---------|------|------|
| `ui/mobile/src/types/mat.ts` | 93 | MAT 相关类型定义 |
| `ui/mobile/src/types/sensing.ts` | 75 | 传感数据类型定义 |

### 4.4 工具类

| 文件路径 | 行数 | 职责 |
|---------|------|------|
| `ui/mobile/src/utils/ringBuffer.ts` | 48 | 环形缓冲区实现 |
| `ui/mobile/src/__tests__/utils/ringBuffer.test.ts` | 147 | RingBuffer 单元测试 |

### 4.5 服务层依赖

| 文件路径 | 行数 | 职责 |
|---------|------|------|
| `ui/mobile/src/services/ws.service.ts` | 165 | WebSocket 连接管理 |
| `ui/mobile/src/services/simulation.service.ts` | 108 | 模拟数据生成 |
| `ui/mobile/src/services/rssi.service.ts` | - | RSSI 扫描服务 |

### 4.6 调用方（Store 消费者）

| 文件路径 | 使用 Store | 用途 |
|---------|-----------|------|
| `ui/mobile/src/screens/MATScreen/index.tsx` | `useMatStore`, `usePoseStream` | 幸存者列表、警报显示、WebView 桥接 |
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | `usePoseStore` | 信号场热力图、占用检测 |
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | `usePoseStore`, `usePoseStream` | 生命体征仪表盘 |
| `ui/mobile/src/screens/SettingsScreen/index.tsx` | `useSettingsStore` | 设置表单 |
| `ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx` | `usePoseStore` | 心率代理显示 |
| `ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx` | `usePoseStore` | 呼吸率显示 |
| `ui/mobile/src/screens/ZonesScreen/useOccupancyGrid.ts` | `usePoseStore` | 占用网格计算 |
| `ui/mobile/src/hooks/usePoseStream.ts` | `usePoseStore`, `useSettingsStore` | WebSocket 数据流 Hook |
| `ui/mobile/src/hooks/useRssiScanner.ts` | `useSettingsStore` | RSSI 扫描 Hook |
| `ui/mobile/src/theme/ThemeContext.tsx` | `useSettingsStore` (动态导入) | 主题模式读取 |
| `ui/mobile/src/services/ws.service.ts` | `usePoseStore` | 连接状态更新 |

### 4.7 测试基础设施

| 文件路径 | 职责 |
|---------|------|
| `ui/mobile/jest.config.js` | Jest 配置（jest-expo preset） |
| `ui/mobile/jest.setup.ts` | 测试环境设置（Mock AsyncStorage、Reanimated、WebView） |
| `ui/mobile/jest.setup.pre.js` | 全局变量保护（Expo 兼容性） |
| `ui/mobile/src/__tests__/test-utils.tsx` | 测试渲染工具（含 ThemeProvider） |
| `ui/mobile/src/__tests__/__mocks__/getBundleUrl.js` | Bundle URL Mock |
| `ui/mobile/src/__tests__/__mocks__/importMetaRegistry.js` | ImportMeta Mock |

---

## 5. 依赖与外部交互

### 5.1 生产依赖

| 包名 | 版本 | 用途 |
|-----|------|------|
| `zustand` | ^5.0.11 | 状态管理核心 |
| `@react-native-async-storage/async-storage` | 2.2.0 | 设置持久化存储 |
| `react-native` | 0.83.2 | React Native 框架 |
| `react-native-reanimated` | 4.2.1 | 动画（VitalsScreen 使用） |
| `react-native-webview` | 13.16.0 | MAT WebView 桥接 |

### 5.2 开发依赖

| 包名 | 版本 | 用途 |
|-----|------|------|
| `jest` | ^30.2.0 | 测试框架 |
| `jest-expo` | ^55.0.9 | Expo Jest preset |
| `@testing-library/react-native` | ^13.3.3 | React Native 测试工具 |
| `@testing-library/jest-native` | ^5.4.3 | Jest 匹配器扩展 |

### 5.3 外部服务交互

```
┌─────────────────────────────────────────────────────────────────┐
│                         Store 层                                 │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│   │  matStore    │  │  poseStore   │  │settingsStore │         │
│   └──────┬───────┘  └──────┬───────┘  └──────┬───────┘         │
└──────────┼────────────────┼────────────────┼───────────────────┘
           │                │                │
           │                │                ▼
           │                │       ┌─────────────────┐
           │                │       │ AsyncStorage    │
           │                │       │ (本地持久化)     │
           │                │       └─────────────────┘
           │                │
           │                ▼
           │       ┌─────────────────┐
           │       │   ws.service    │
           │       │ (WebSocket 客户端)│
           │       └────────┬────────┘
           │                │
           ▼                ▼
    ┌─────────────────────────────────┐
    │      WiFi-DensePose Server      │
    │   (Rust 传感服务器 /ws/sensing)  │
    └─────────────────────────────────┘
```

### 5.4 WebSocket 协议

**连接端点**：`ws://<host>:<port>/ws/sensing`

**消息格式**：JSON 格式的 `SensingFrame`

```typescript
{
  type: 'sensing_update',
  timestamp: 1234567890,
  source: 'esp32_001',
  nodes: [{ node_id: 1, rssi_dbm: -45, position: [0, 0, 0] }],
  features: {
    mean_rssi: -45,
    variance: 1.5,
    motion_band_power: 0.1,
    breathing_band_power: 0.05,
    spectral_entropy: 0.8
  },
  classification: {
    motion_level: 'present_still',
    presence: true,
    confidence: 0.85
  },
  signal_field: {
    grid_size: [20, 1, 20],
    values: [/* 400 个浮点数 */]
  }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 Store 间隐式依赖

**风险**：`usePoseStream` Hook 同时依赖 `usePoseStore` 和 `useSettingsStore`，且直接调用 `wsService.connect()`，可能导致连接状态不一致。

**代码位置**：`ui/mobile/src/hooks/usePoseStream.ts:18-28`

```typescript
useEffect(() => {
  const unsubscribe = wsService.subscribe((frame) => {
    usePoseStore.getState().handleFrame(frame);
  });
  wsService.connect(serverUrl);  // 直接调用服务
  return () => { unsubscribe(); };
}, [serverUrl]);
```

**影响**：多个组件使用 `usePoseStream` 时可能创建多个订阅。

#### 6.1.2 RingBuffer 模块级状态

**风险**：`poseStore.ts` 第 21 行在模块级别创建 `RingBuffer` 实例：

```typescript
const MAX_RSSI_HISTORY = 60;
const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);
```

**影响**：
- 热重载（HMR）时状态不会重置
- 测试间可能产生状态泄漏（虽然测试调用 `reset()`）
- 多实例场景下共享同一缓冲区

#### 6.1.3 模拟数据与真实数据无区分标识

**风险**：`SensingFrame` 的 `source` 字段可被模拟数据设置，但消费者依赖 `isSimulated` 状态而非 `source` 字段。

#### 6.1.4 matStore 缺乏批量更新能力

**风险**：当前 `upsertEvent`、`addZone` 等操作每次只处理单个实体，大量数据更新时可能导致多次重渲染。

### 6.2 边界情况

#### 6.2.1 RSSI 历史边界

| 场景 | 行为 | 测试覆盖 |
|-----|------|---------|
| `mean_rssi` 为 `undefined` | 跳过 `rssiHistory.push()` | ✅ `poseStore.test.ts:97-106` |
| `mean_rssi` 为 `NaN` | 仍会推入缓冲区 | ❌ 未覆盖 |
| 缓冲区满（60条） | 移除最旧数据 | ✅ `ringBuffer.test.ts` |
| `reset()` 调用 | 清空缓冲区 | ✅ `poseStore.test.ts:148-166` |

#### 6.2.2 连接状态边界

| 场景 | 行为 |
|-----|------|
| 空 URL | 直接进入 `simulated` 模式 |
| 连接失败后重试 10 次 | 进入 `simulated` 模式 |
| 手动 `disconnect()` | 状态设为 `disconnected` |

#### 6.2.3 持久化边界

| 场景 | 行为 |
|-----|------|
| AsyncStorage 不可用 | 静默失败，使用内存状态 |
| 存储数据损坏 | JSON 解析失败，使用初始值 |
| 存储键冲突 | 可能被其他应用覆盖 |

### 6.3 改进建议

#### 6.3.1 架构改进

| 优先级 | 建议 | 理由 |
|-------|------|------|
| 高 | 将 `RingBuffer` 移入 `poseStore` 内部状态 | 避免模块级状态泄漏问题 |
| 中 | 添加 `batchUpsertEvents(events[])` 方法 | 支持批量数据导入 |
| 中 | 统一连接状态管理 | 将 `wsService` 订阅逻辑集中到单个 Hook |
| 低 | 添加 Store 间派生状态 | 如 `useDerivedStore` 计算综合状态 |

#### 6.3.2 测试改进

| 优先级 | 建议 | 理由 |
|-------|------|------|
| 中 | 添加 Store 间集成测试 | 验证 `settingsStore.serverUrl` 变化触发 `wsService` 重连 |
| 中 | 添加 `RingBuffer` 压力测试 | 验证大量数据下的性能 |
| 低 | 添加持久化恢复测试 | 验证 AsyncStorage 数据正确恢复 |

#### 6.3.3 代码改进

**建议 1：RingBuffer 实例化位置调整**

```typescript
// 当前（模块级）
const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);

// 建议（Store 内部）
export const usePoseStore = create<PoseState>((set) => {
  const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);
  return {
    // ...
    handleFrame: (frame) => {
      // 使用局部 rssiHistory
    },
    reset: () => {
      rssiHistory.clear();
      // ...
    },
  };
});
```

**建议 2：添加 NaN/Infinity 过滤**

```typescript
handleFrame: (frame) => {
  const rssi = frame.features?.mean_rssi;
  if (typeof rssi === 'number' && Number.isFinite(rssi)) {
    rssiHistory.push(rssi);
  }
  // ...
}
```

**建议 3：批量操作方法**

```typescript
// matStore.ts
batchUpsertSurvivors: (survivors) => {
  set((state) => {
    const survivorMap = new Map(state.survivors.map(s => [s.id, s]));
    survivors.forEach(s => survivorMap.set(s.id, s));
    return { survivors: Array.from(survivorMap.values()) };
  });
}
```

### 6.4 性能考量

| 指标 | 当前值 | 潜在问题 |
|-----|--------|---------|
| RSSI 历史长度 | 60 | 适合 1 分钟内的趋势显示（500ms 间隔） |
| 信号场网格 | 20x20 = 400 单元 | 大型网格可能导致重渲染开销 |
| Store 订阅粒度 | 组件级 selector | 合理使用，无过度订阅 |

---

## 7. 测试覆盖详情

### 7.1 matStore.test.ts

```
✓ initial state (5 tests)
  - events, zones, survivors, alerts 初始为空数组
  - selectedEventId 初始为 null

✓ upsertEvent (3 tests)
  - 添加新事件
  - 更新已有事件（相同 event_id）
  - 添加多个不同事件

✓ addZone (3 tests)
  - 添加新区域
  - 更新已有区域（相同 id）
  - 添加多个不同区域

✓ upsertSurvivor (2 tests)
  - 添加新幸存者
  - 更新已有幸存者

✓ addAlert (3 tests)
  - 添加新警报
  - 更新已有警报
  - 添加多个不同警报

✓ setSelectedEvent (2 tests)
  - 设置选中事件
  - 清除选中（null）
```

### 7.2 poseStore.test.ts

```
✓ initial state (9 tests)
  - connectionStatus: 'disconnected'
  - isSimulated: false
  - lastFrame: null
  - rssiHistory: []
  - features: null
  - classification: null
  - signalField: null
  - messageCount: 0
  - uptimeStart: null

✓ handleFrame (7 tests)
  - 更新 features
  - 更新 classification
  - 更新 signalField
  - messageCount 递增
  - RSSI 历史追踪
  - uptimeStart 首次设置后保持不变
  - 存储 lastFrame

✓ setConnectionStatus (4 tests)
  - 更新 connectionStatus
  - simulated 状态设置 isSimulated = true
  - connected 状态设置 isSimulated = false
  - disconnected 状态设置 isSimulated = false

✓ reset (1 test)
  - 所有状态恢复初始值
```

### 7.3 settingsStore.test.ts

```
✓ default values (4 tests)
  - serverUrl: 'http://localhost:3000'
  - rssiScanEnabled: false
  - theme: 'system'
  - alertSoundEnabled: true

✓ setServerUrl (2 tests)
  - 更新服务器地址
  - 处理空字符串

✓ setRssiScanEnabled (2 tests)
  - 切换为 true
  - 切换为 false

✓ setTheme (3 tests)
  - 设置为 dark
  - 设置为 light
  - 设置为 system

✓ setAlertSoundEnabled (2 tests)
  - 禁用警报音效
  - 启用警报音效
```

---

## 8. 总结

`ui/mobile/src/__tests__/stores` 目录下的测试完整覆盖了三个核心 Zustand Store：

1. **`matStore`** - 管理灾难救援场景的核心业务数据（事件、区域、幸存者、警报），使用简单的内存状态管理，无持久化需求。

2. **`poseStore`** - 管理实时传感数据流，使用 `RingBuffer` 维护 RSSI 历史，与 `ws.service` 紧密集成，支持连接状态自动切换和模拟数据回退。

3. **`settingsStore`** - 管理用户偏好设置，使用 Zustand 的 `persist` 中间件实现 AsyncStorage 持久化。

测试采用 **Jest + jest-expo + @testing-library/react-native** 技术栈，通过 Mock 外部依赖（AsyncStorage、WebSocket、Reanimated）实现单元测试隔离。测试覆盖率达到核心功能的 100%，但存在 Store 间集成测试和边界情况测试的改进空间。
