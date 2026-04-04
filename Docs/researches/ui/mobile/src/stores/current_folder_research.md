# ui/mobile/src/stores 目录深度研究文档

## 研究范围

本研究覆盖 `ui/mobile/src/stores` 目录下的三个核心状态管理模块：
- `matStore.ts` - MAT（Mission Awareness Terminal）状态管理
- `poseStore.ts` - 姿态/感知数据流状态管理
- `settingsStore.ts` - 应用设置持久化状态管理

---

## 一、场景与职责

### 1.1 整体架构定位

stores 目录是 WiFi-DensePose 移动端应用的核心状态管理层，基于 **Zustand** 状态管理库构建。三个 Store 分别对应不同的业务领域：

| Store | 业务领域 | 数据特性 | 持久化 |
|-------|----------|----------|--------|
| `useSettingsStore` | 应用配置 | 静态、用户可配置 | ✅ AsyncStorage |
| `usePoseStore` | 实时感知数据 | 高频流式数据 | ❌ 内存 |
| `useMatStore` | 救援任务数据 | 结构化业务实体 | ❌ 内存 |

### 1.2 各 Store 职责详解

#### settingsStore - 应用配置中心
- **职责**：管理用户可配置的应用设置
- **场景**：服务器地址配置、主题切换、RSSI扫描开关、警报声音开关
- **特点**：使用 Zustand persist 中间件实现跨会话持久化

#### poseStore - 实时数据流中枢
- **职责**：管理来自 WebSocket 的实时感知数据流
- **场景**：WiFi CSI 信号处理、人体姿态检测、生命体征监测
- **特点**：高频数据更新（500ms 间隔）、环形缓冲区管理 RSSI 历史

#### matStore - 救援任务数据管理
- **职责**：管理灾难救援场景下的结构化业务数据
- **场景**：灾难事件管理、扫描区域追踪、幸存者信息、警报系统
- **特点**：支持 UPSERT 语义（插入或更新）、关联数据建模

---

## 二、功能点目的

### 2.1 settingsStore 功能点

```typescript
// 核心状态
serverUrl: string           // 后端服务器地址，默认 http://localhost:3000
rssiScanEnabled: boolean    // WiFi RSSI 扫描开关，默认 false
theme: Theme                // 主题模式：light | dark | system，默认 system
alertSoundEnabled: boolean  // 警报声音开关，默认 true

// 操作方法
setServerUrl(url: string): void
setRssiScanEnabled(value: boolean): void
setTheme(theme: Theme): void
setAlertSoundEnabled(value: boolean): void
```

**设计目的**：
- 提供集中式的应用配置管理
- 支持跨会话配置持久化
- 实现主题系统的状态驱动

### 2.2 poseStore 功能点

```typescript
// 核心状态
connectionStatus: ConnectionStatus  // disconnected | connecting | connected | simulated
isSimulated: boolean               // 是否处于模拟模式
lastFrame: SensingFrame | null     // 最新感知帧数据
rssiHistory: number[]              // RSSI 历史数据（环形缓冲，最大60条）
features: FeatureSet | null        // 特征集（均值、方差、频带功率等）
classification: Classification | null  // 分类结果（运动级别、存在性、置信度）
signalField: SignalField | null    // 信号场数据（网格化热力图）
messageCount: number               // 接收消息计数
uptimeStart: number | null         // 连接启动时间戳

// 操作方法
handleFrame(frame: SensingFrame): void    // 处理新感知帧
setConnectionStatus(status: ConnectionStatus): void
reset(): void                             // 重置所有状态
```

**设计目的**：
- 作为 WebSocket 数据流的中央接收站
- 维护 RSSI 历史用于趋势图表展示
- 追踪连接状态和运行时间
- 支持模拟/真实数据源切换

### 2.3 matStore 功能点

```typescript
// 核心状态
events: DisasterEvent[]      // 灾难事件列表
zones: ScanZone[]            // 扫描区域列表
survivors: Survivor[]        // 幸存者列表
alerts: Alert[]              // 警报列表
selectedEventId: string | null  // 当前选中事件ID

// 操作方法（均支持 UPSERT 语义）
upsertEvent(event: DisasterEvent): void
addZone(zone: ScanZone): void
upsertSurvivor(survivor: Survivor): void
addAlert(alert: Alert): void
setSelectedEvent(id: string | null): void
```

**设计目的**：
- 支持灾难救援场景的核心业务实体管理
- 实现 survivor 和 alert 的实时更新
- 提供事件-区域-幸存者-警报的关联数据模型

---

## 三、具体技术实现

### 3.1 技术栈与依赖

```typescript
// 核心依赖
import { create } from 'zustand';                    // 状态管理核心
import { createJSONStorage, persist } from 'zustand/middleware';  // 持久化中间件
import AsyncStorage from '@react-native-async-storage/async-storage';  // RN 存储

// 内部依赖
import { RingBuffer } from '@/utils/ringBuffer';     // 环形缓冲区工具
import type { ... } from '@/types/mat';              // 类型定义
import type { ... } from '@/types/sensing';          // 类型定义
```

### 3.2 settingsStore 实现细节

**持久化配置**：
```typescript
export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({ ... }),
    {
      name: 'wifi-densepose-settings',           // AsyncStorage 键名
      storage: createJSONStorage(() => AsyncStorage),  // 使用 RN AsyncStorage
    },
  ),
);
```

**关键实现点**：
- 使用 Zustand 的 `persist` 中间件实现自动持久化
- 存储键名为 `wifi-densepose-settings`
- JSON 序列化/反序列化由中间件自动处理

### 3.3 poseStore 实现细节

**环形缓冲区集成**：
```typescript
const MAX_RSSI_HISTORY = 60;
const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);

// 在 handleFrame 中更新
handleFrame: (frame) => {
  if (typeof frame.features?.mean_rssi === 'number') {
    rssiHistory.push(frame.features.mean_rssi);
  }
  set((state) => ({
    rssiHistory: rssiHistory.toArray(),  // 转换为普通数组存储
    // ... 其他更新
  }));
}
```

**状态更新逻辑**：
1. RSSI 值推入模块级环形缓冲区（模块外不可见）
2. 缓冲区内容转换为数组存入状态（供 React 订阅）
3. `uptimeStart` 使用 `??` 操作符确保只设置一次
4. `messageCount` 递增追踪数据流健康度

**重置机制**：
```typescript
reset: () => {
  rssiHistory.clear();  // 清空环形缓冲区
  set({ ...initialState });  // 重置所有状态
}
```

### 3.4 matStore 实现细节

**UPSERT 模式实现**（以 upsertEvent 为例）：
```typescript
upsertEvent: (event) => {
  set((state) => {
    const index = state.events.findIndex((item) => item.event_id === event.event_id);
    if (index === -1) {
      return { events: [...state.events, event] };  // 新增
    }
    const events = [...state.events];
    events[index] = event;  // 更新
    return { events };
  });
}
```

**数据一致性策略**：
- 所有更新操作返回新数组（不可变更新）
- 使用 `findIndex` 进行 O(n) 查找
- 数组复制使用展开运算符保证引用变化

### 3.5 RingBuffer 工具类

**实现位置**：`ui/mobile/src/utils/ringBuffer.ts`

```typescript
export class RingBuffer<T> {
  private readonly capacity: number;
  private readonly compare?: (a: T, b: T) => number;
  private readonly values: T[] = [];

  push(v: T): void {
    this.values.push(v);
    if (this.values.length > this.capacity) {
      this.values.shift();  // 超出容量时移除最旧数据
    }
  }

  toArray(): T[] { return [...this.values]; }
  clear(): void { this.values.length = 0; }
  get max(): T | null { ... }  // 需比较器
  get min(): T | null { ... }  // 需比较器
}
```

---

## 四、关键代码路径与文件引用

### 4.1 Store 定义文件

| 文件 | 行数 | 导出 |
|------|------|------|
| `ui/mobile/src/stores/settingsStore.ts` | 47 | `useSettingsStore`, `Theme`, `SettingsState` |
| `ui/mobile/src/stores/poseStore.ts` | 71 | `usePoseStore`, `PoseState` |
| `ui/mobile/src/stores/matStore.ts` | 74 | `useMatStore`, `MatState` |

### 4.2 类型定义文件

| 文件 | 说明 |
|------|------|
| `ui/mobile/src/types/sensing.ts` | `ConnectionStatus`, `SensingFrame`, `FeatureSet`, `Classification`, `SignalField` |
| `ui/mobile/src/types/mat.ts` | `DisasterEvent`, `ScanZone`, `Survivor`, `Alert`, 枚举类型 |

### 4.3 调用方分布

#### settingsStore 调用方

```
ui/mobile/src/screens/SettingsScreen/index.tsx
  - 读取: serverUrl, rssiScanEnabled, theme
  - 写入: setServerUrl, setRssiScanEnabled, setTheme

ui/mobile/src/hooks/usePoseStream.ts
  - 读取: serverUrl (用于 WebSocket 连接)

ui/mobile/src/hooks/useRssiScanner.ts
  - 读取: rssiScanEnabled

ui/mobile/src/theme/ThemeContext.tsx
  - 读取: theme (动态导入，避免循环依赖)
```

#### poseStore 调用方

```
ui/mobile/src/services/ws.service.ts
  - 写入: setConnectionStatus (连接状态变更)

ui/mobile/src/hooks/usePoseStream.ts
  - 写入: handleFrame (帧数据处理)
  - 读取: connectionStatus, lastFrame, isSimulated

ui/mobile/src/screens/VitalsScreen/index.tsx
  - 读取: connectionStatus, isSimulated, features, classification, rssiHistory

ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx
  - 读取: features?.breathing_band_power, lastFrame?.vital_signs?.breathing_bpm

ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx
  - 读取: lastFrame?.vital_signs?.hr_proxy_bpm, features?.motion_band_power, features?.breathing_band_power

ui/mobile/src/screens/ZonesScreen/index.tsx
  - 读取: connectionStatus, lastFrame, signalField

ui/mobile/src/screens/ZonesScreen/useOccupancyGrid.ts
  - 读取: classification

ui/mobile/src/navigation/MainTabs.tsx
  - 读取: (无直接引用，通过组件间接使用)
```

#### matStore 调用方

```
ui/mobile/src/navigation/MainTabs.tsx
  - 读取: alerts.length (Tab 徽章计数)

ui/mobile/src/screens/MATScreen/index.tsx
  - 读取: survivors, alerts
  - 写入: upsertSurvivor, addAlert, upsertEvent (通过 WebView Bridge)
```

### 4.4 数据流图

```
┌─────────────────┐     WebSocket      ┌──────────────┐
│  Sensing Server │◄──────────────────►│  ws.service  │
└─────────────────┘                    └──────┬───────┘
                                              │
                              ┌───────────────┼───────────────┐
                              ▼               ▼               ▼
                    ┌─────────────┐   ┌─────────────┐   ┌──────────┐
                    │ handleFrame │   │setConnection│   │simulate  │
                    │  (poseStore)│   │   Status    │   │  (fallback)
                    └──────┬──────┘   └──────┬──────┘   └──────────┘
                           │                 │
                           ▼                 ▼
                    ┌─────────────────────────────┐
                    │        usePoseStream        │
                    │         (React Hook)        │
                    └─────────────┬───────────────┘
                                  │
           ┌──────────────────────┼──────────────────────┐
           ▼                      ▼                      ▼
    ┌─────────────┐       ┌─────────────┐       ┌─────────────┐
    │VitalsScreen │       │ZonesScreen  │       │LiveScreen   │
    │  (生命体征)  │       │  (热力图)   │       │ (3D可视化)  │
    └─────────────┘       └─────────────┘       └─────────────┘
```

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖包 | 用途 | 版本约束 |
|--------|------|----------|
| `zustand` | 状态管理核心 | ^4.x |
| `@react-native-async-storage/async-storage` | 持久化存储 | ^1.x |
| `react-native-reanimated` | 动画（通过 BreathingGauge 等间接使用）| ^3.x |

### 5.2 内部模块依赖

```
stores/
├── settingsStore.ts
│   └── 依赖: zustand, @react-native-async-storage/async-storage
│
├── poseStore.ts
│   ├── 依赖: zustand
│   └── 依赖: @/utils/ringBuffer
│   └── 依赖: @/types/sensing
│
└── matStore.ts
    ├── 依赖: zustand
    └── 依赖: @/types/mat
```

### 5.3 服务层交互

**WebSocket 服务** (`ws.service.ts`)：
- 调用 `usePoseStore.getState().setConnectionStatus()` 报告连接状态
- 通过 `subscribe` 模式将帧数据传递给 `handleFrame`

**API 服务** (`api.service.ts`)：
- 使用 `useSettingsStore.getState().serverUrl` 获取服务器地址
- 独立实例，不直接依赖 Store

**RSSI 服务** (`rssi.service.ts`)：
- 由 `useRssiScanner` Hook 根据 `rssiScanEnabled` 控制启停

### 5.4 主题系统集成

**特殊处理**：`ThemeContext.tsx` 使用动态导入避免循环依赖

```typescript
const readThemeFromSettings = async (): Promise<ThemeMode> => {
  try {
    const settingsStore = await import('../stores/settingsStore');
    // 安全地读取 theme 值
  } catch {
    return 'system';
  }
};
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: RSSI 历史内存泄漏
- **问题**：`rssiHistory` RingBuffer 是模块级变量，在 poseStore 重置时虽然调用 `clear()`，但组件订阅的 `rssiHistory` 数组仍保持引用
- **影响**：低（仅60个数字）
- **缓解**：`reset()` 方法已正确处理

#### 风险 2: matStore 大数据集性能
- **问题**：`upsertSurvivor` 等使用 O(n) 查找，当幸存者数量很大时性能下降
- **影响**：中（灾难场景可能有大量幸存者）
- **代码位置**：`matStore.ts:48-58`

#### 风险 3: settingsStore 持久化失败静默
- **问题**：AsyncStorage 写入失败时无错误处理
- **影响**：低（用户配置可能丢失）
- **代码位置**：`settingsStore.ts:42-45`

### 6.2 边界条件

| 边界 | 行为 | 测试覆盖 |
|------|------|----------|
| RSSI 历史满60条 | 自动淘汰最旧数据 | ✅ |
| WebSocket 断开 | 自动进入模拟模式 | ✅ |
| serverUrl 为空 | 强制使用模拟数据 | ✅ |
| 重复 survivor ID | UPSERT 更新现有记录 | ✅ |
| 重复 alert ID | UPSERT 更新现有记录 | ✅ |

### 6.3 改进建议

#### 建议 1: 优化 matStore 查找性能
```typescript
// 当前实现 O(n)
const index = state.survivors.findIndex((item) => item.id === survivor.id);

// 建议：使用 Map 结构 O(1)
// 或者使用 zustand 的 subscribe 配合 selector 优化
```

#### 建议 2: 添加数据验证
```typescript
// 在 handleFrame 中添加数据验证
handleFrame: (frame) => {
  if (!frame || typeof frame !== 'object') {
    console.warn('Invalid frame received');
    return;
  }
  // ... 现有逻辑
}
```

#### 建议 3: 添加持久化错误处理
```typescript
// settingsStore.ts
{
  name: 'wifi-densepose-settings',
  storage: createJSONStorage(() => AsyncStorage),
  onError: (error) => {
    console.error('Settings persistence failed:', error);
  },
}
```

#### 建议 4: 考虑使用 Immer
当前手动展开数组的方式在大型更新时容易出错：
```typescript
// 当前
const events = [...state.events];
events[index] = event;
return { events };

// 使用 Immer 后
import { produce } from 'immer';
set(produce((draft) => {
  draft.events[index] = event;
}));
```

#### 建议 5: 添加 Store 间通信机制
当前 Store 间无直接通信，建议通过事件总线或 Zustand 的 subscribe 模式实现：
```typescript
// 示例：settings 变化时自动重置 pose
useSettingsStore.subscribe(
  (state) => state.serverUrl,
  (serverUrl) => {
    usePoseStore.getState().reset();
  }
);
```

### 6.4 测试覆盖分析

| Store | 测试文件 | 覆盖率 | 缺失场景 |
|-------|----------|--------|----------|
| settingsStore | `__tests__/stores/settingsStore.test.ts` | 高 | 持久化失败、边界值 |
| poseStore | `__tests__/stores/poseStore.test.ts` | 高 | 大数据量、并发更新 |
| matStore | `__tests__/stores/matStore.test.ts` | 高 | 大批量 UPSERT |

---

## 七、附录

### 7.1 文件清单

```
ui/mobile/src/stores/
├── matStore.ts              # 74 lines
├── poseStore.ts             # 71 lines
├── settingsStore.ts         # 47 lines

ui/mobile/src/__tests__/stores/
├── matStore.test.ts         # 198 lines
├── poseStore.test.ts        # 168 lines
└── settingsStore.test.ts    # 87 lines
```

### 7.2 相关常量

```typescript
// ui/mobile/src/constants/simulation.ts
SIMULATION_TICK_INTERVAL_MS = 500
SIMULATION_GRID_SIZE = 20
RSSI_BASE_DBM = -45

// ui/mobile/src/constants/websocket.ts
WS_PATH = '/api/v1/stream/pose'
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]
MAX_RECONNECT_ATTEMPTS = 10
```

### 7.3 枚举定义

```typescript
// ConnectionStatus (sensing.ts)
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';

// DisasterType (mat.ts)
enum DisasterType { BuildingCollapse, Earthquake, Landslide, ... }

// TriageStatus (mat.ts)
enum TriageStatus { Immediate, Delayed, Minor, Deceased, Unknown }

// ZoneStatus (mat.ts)
enum ZoneStatus { Active, Paused, Complete, Inaccessible }

// AlertPriority (mat.ts)
enum AlertPriority { Critical, High, Medium, Low }
```

---

*文档生成时间: 2026-04-05*
*研究范围: ui/mobile/src/stores 目录及其直接依赖*
*执行器: kimi (k2p5)*
