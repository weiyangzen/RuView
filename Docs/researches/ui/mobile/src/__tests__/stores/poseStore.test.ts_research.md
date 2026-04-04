# poseStore.test.ts 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`poseStore.test.ts` 是 RuView 项目移动端 UI 的 Zustand 状态管理库 `poseStore` 的单元测试文件。该 store 负责管理 **WiFi CSI (Channel State Information) 人体姿态感知** 模块的实时数据流状态。

### 1.2 业务场景
poseStore 服务于以下核心场景：
- **实时姿态检测**: 接收并处理来自 ESP32 等设备的 WiFi CSI 数据
- **人员存在检测**: 基于信号特征判断区域内是否有人
- **活动状态分类**: 区分静止、微动、活跃等运动级别
- **生命体征监测**: 追踪呼吸频率、心率等生命体征
- **信号场可视化**: 提供 2D/3D 信号强度场数据用于可视化

### 1.3 测试职责
本测试文件验证 `poseStore` 的：
- 初始状态配置
- 数据帧处理逻辑
- 连接状态管理
- RSSI 历史记录维护
- 状态重置功能

---

## 2. 功能点目的

### 2.1 测试覆盖的功能点

| 功能模块 | 测试用例 | 目的 |
|---------|---------|------|
| **初始状态** | 9 个测试 | 验证 store 创建时的默认值 |
| **handleFrame** | 7 个测试 | 验证数据帧处理逻辑 |
| **setConnectionStatus** | 4 个测试 | 验证连接状态切换及模拟模式标志 |
| **reset** | 1 个测试 | 验证状态重置功能 |

### 2.2 测试数据工厂

```typescript
const makeFrame = (overrides?: Partial<SensingFrame>): SensingFrame => ({
  type: 'sensing_update',
  timestamp: Date.now(),
  source: 'simulated',
  nodes: [{ node_id: 1, rssi_dbm: -45, position: [0, 0, 0] }],
  features: {
    mean_rssi: -45,
    variance: 1.5,
    motion_band_power: 0.1,
    breathing_band_power: 0.05,
    spectral_entropy: 0.8,
  },
  classification: {
    motion_level: 'present_still',
    presence: true,
    confidence: 0.85,
  },
  signal_field: {
    grid_size: [20, 1, 20],
    values: new Array(400).fill(0.5),
  },
  ...overrides,
});
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 PoseState 接口
```typescript
export interface PoseState {
  connectionStatus: ConnectionStatus;  // 'disconnected' | 'connecting' | 'connected' | 'simulated'
  isSimulated: boolean;                // 是否处于模拟模式
  lastFrame: SensingFrame | null;      // 最新数据帧
  rssiHistory: number[];               // RSSI 历史记录（最多 60 条）
  features: FeatureSet | null;         // 信号特征集
  classification: Classification | null; // 分类结果
  signalField: SignalField | null;     // 信号场数据
  messageCount: number;                // 接收消息计数
  uptimeStart: number | null;          // 首次连接时间戳
  handleFrame: (frame: SensingFrame) => void;
  setConnectionStatus: (status: ConnectionStatus) => void;
  reset: () => void;
}
```

#### 3.1.2 SensingFrame 数据帧
```typescript
interface SensingFrame {
  type?: string;              // 'sensing_update'
  timestamp?: number;         // 毫秒时间戳
  source?: string;            // 数据来源标识
  nodes: SensingNode[];       // 感知节点数组
  features: FeatureSet;       // 特征集
  classification: Classification; // 分类结果
  signal_field: SignalField;  // 信号场
  vital_signs?: VitalsData;   // 生命体征
  estimated_persons?: number; // 估计人数
}
```

#### 3.1.3 FeatureSet 特征集
```typescript
interface FeatureSet {
  mean_rssi: number;          // 平均 RSSI (dBm)
  variance: number;           // 信号方差
  motion_band_power: number;  // 运动频段能量
  breathing_band_power: number; // 呼吸频段能量
  spectral_entropy: number;   // 频谱熵
  // 可选扩展字段
  std?: number;
  dominant_freq_hz?: number;
  change_points?: number;
  spectral_power?: number;
}
```

### 3.2 RingBuffer 环形缓冲区

poseStore 使用自定义 `RingBuffer` 管理 RSSI 历史：

```typescript
// ui/mobile/src/utils/ringBuffer.ts
export class RingBuffer<T> {
  private readonly capacity: number;
  private readonly values: T[] = [];
  
  push(v: T): void {
    this.values.push(v);
    if (this.values.length > this.capacity) {
      this.values.shift();  // 超出容量时移除最旧数据
    }
  }
  
  toArray(): T[] { return [...this.values]; }
  clear(): void { this.values.length = 0; }
}
```

**配置参数**:
```typescript
const MAX_RSSI_HISTORY = 60;  // 保存最近 60 个 RSSI 值
const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);
```

### 3.3 数据流处理流程

```
┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│  WebSocket/模拟  │────▶│  ws.service  │────▶│  handleFrame()  │
│   数据源         │     │              │     │                 │
└─────────────────┘     └──────────────┘     └────────┬────────┘
                                                      │
       ┌──────────────────────────────────────────────┘
       ▼
┌─────────────────────────────────────────────────────────────┐
│ 1. 提取 frame.features.mean_rssi → RingBuffer.push()        │
│ 2. 更新 state: lastFrame, features, classification          │
│ 3. 更新 state: signalField ← frame.signal_field             │
│ 4. messageCount++                                           │
│ 5. uptimeStart ??= Date.now() (仅首次)                       │
│ 6. rssiHistory ← RingBuffer.toArray()                       │
└─────────────────────────────────────────────────────────────┘
```

### 3.4 关键测试场景详解

#### 3.4.1 RSSI 历史追踪测试
```typescript
it('tracks RSSI history from mean_rssi', () => {
  usePoseStore.getState().handleFrame(
    makeFrame({ features: { mean_rssi: -40, ... } }),
  );
  usePoseStore.getState().handleFrame(
    makeFrame({ features: { mean_rssi: -50, ... } }),
  );
  const history = usePoseStore.getState().rssiHistory;
  expect(history).toEqual([-40, -50]);
});
```

#### 3.4.2 uptimeStart 仅首次设置
```typescript
it('sets uptimeStart on first frame only', () => {
  usePoseStore.getState().handleFrame(makeFrame());
  const firstUptime = usePoseStore.getState().uptimeStart;
  expect(firstUptime).not.toBeNull();
  
  usePoseStore.getState().handleFrame(makeFrame());
  expect(usePoseStore.getState().uptimeStart).toBe(firstUptime);  // 不变
});
```

#### 3.4.3 模拟模式自动切换
```typescript
it('sets isSimulated true for simulated status', () => {
  usePoseStore.getState().setConnectionStatus('simulated');
  expect(usePoseStore.getState().isSimulated).toBe(true);
});
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
poseStore.test.ts
├── @/stores/poseStore (被测模块)
│   ├── zustand
│   ├── @/utils/ringBuffer
│   └── @/types/sensing
├── @/types/sensing (类型定义)
│   ├── ConnectionStatus
│   ├── SensingFrame
│   ├── FeatureSet
│   ├── Classification
│   └── SignalField
└── @/utils/ringBuffer (环形缓冲区实现)
```

### 4.2 关键文件路径

| 文件 | 路径 | 职责 |
|-----|------|------|
| 测试文件 | `ui/mobile/src/__tests__/stores/poseStore.test.ts` | 本文件 |
| Store 实现 | `ui/mobile/src/stores/poseStore.ts` | Zustand store 实现 |
| 类型定义 | `ui/mobile/src/types/sensing.ts` | 感知模块类型 |
| 环形缓冲区 | `ui/mobile/src/utils/ringBuffer.ts` | RingBuffer 工具类 |
| WebSocket 服务 | `ui/mobile/src/services/ws.service.ts` | 数据流服务 |
| 模拟服务 | `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成 |
| 常量定义 | `ui/mobile/src/constants/simulation.ts` | 模拟参数常量 |
| 常量定义 | `ui/mobile/src/constants/websocket.ts` | WebSocket 常量 |

### 4.3 Store 实现核心逻辑

```typescript
export const usePoseStore = create<PoseState>((set) => ({
  connectionStatus: 'disconnected',
  isSimulated: false,
  lastFrame: null,
  rssiHistory: [],
  features: null,
  classification: null,
  signalField: null,
  messageCount: 0,
  uptimeStart: null,

  handleFrame: (frame: SensingFrame) => {
    // 1. 更新 RingBuffer
    if (typeof frame.features?.mean_rssi === 'number') {
      rssiHistory.push(frame.features.mean_rssi);
    }

    // 2. 批量更新状态
    set((state) => ({
      lastFrame: frame,
      features: frame.features,
      classification: frame.classification,
      signalField: frame.signal_field,
      messageCount: state.messageCount + 1,
      uptimeStart: state.uptimeStart ?? Date.now(),
      rssiHistory: rssiHistory.toArray(),
    }));
  },

  setConnectionStatus: (status: ConnectionStatus) => {
    set({
      connectionStatus: status,
      isSimulated: status === 'simulated',
    });
  },

  reset: () => {
    rssiHistory.clear();
    set({ /* 初始状态 */ });
  },
}));
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 版本 | 用途 |
|-----|------|------|
| zustand | ^5.0.11 | 状态管理 |

### 5.2 内部依赖

| 模块 | 路径 | 交互方式 |
|-----|------|---------|
| RingBuffer | `utils/ringBuffer.ts` | 实例化用于 RSSI 历史 |
| WebSocket Service | `services/ws.service.ts` | 调用 `handleFrame()` |
| usePoseStream Hook | `hooks/usePoseStream.ts` | 订阅 store 状态 |

### 5.3 数据流交互

```
┌─────────────────────────────────────────────────────────────┐
│                      Data Flow Architecture                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │ ESP32 Device │───▶│  WS Server   │───▶│ ws.service   │  │
│  │  (WiFi CSI)  │    │  (Rust/Node) │    │              │  │
│  └──────────────┘    └──────────────┘    └──────┬───────┘  │
│                                                  │          │
│                              ┌───────────────────┘          │
│                              ▼                              │
│                         ┌──────────┐                        │
│                         │ handleFrame                       │
│                         └────┬─────┘                        │
│                              ▼                              │
│                         ┌──────────┐                        │
│                         │ poseStore  │                      │
│                         └────┬─────┘                        │
│                              ▼                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  UI Components│◀──│ usePoseStream │◀──│  store state  │  │
│  │  (Visualization)│   │   (Hook)     │    │              │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 usePoseStream Hook 集成

```typescript
// hooks/usePoseStream.ts
export function usePoseStream(): UsePoseStreamResult {
  const connectionStatus = usePoseStore((state) => state.connectionStatus);
  const lastFrame = usePoseStore((state) => state.lastFrame);
  const isSimulated = usePoseStore((state) => state.isSimulated);
  const serverUrl = useSettingsStore((state) => state.serverUrl);

  useEffect(() => {
    const unsubscribe = wsService.subscribe((frame) => {
      usePoseStore.getState().handleFrame(frame);
    });
    wsService.connect(serverUrl);
    return () => { unsubscribe(); };
  }, [serverUrl]);

  return { connectionStatus, lastFrame, isSimulated };
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 RingBuffer 实例共享风险
- **问题**: `rssiHistory` 是模块级单例，在测试中被共享
- **影响**: 测试隔离性依赖 `beforeEach(() => usePoseStore.getState().reset())`
- **代码**:
  ```typescript
  const MAX_RSSI_HISTORY = 60;
  const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);
  ```
- **缓解**: 当前通过 `reset()` 清除，但模块级状态仍有风险

#### 6.1.2 内存泄漏风险
- **问题**: `rssiHistory` 在 store 外部定义，生命周期与模块绑定
- **场景**: 长时间运行应用，RingBuffer 持续累积数据
- **缓解**: 容量限制 60 条，但需确保 `reset()` 被正确调用

#### 6.1.3 时间戳精度问题
- **问题**: `uptimeStart` 使用 `Date.now()`，受系统时间影响
- **风险**: 系统时间调整可能导致异常统计
- **建议**: 考虑使用 `performance.now()` 或单调时钟

### 6.2 测试覆盖缺口

| 缺口 | 风险等级 | 说明 |
|-----|---------|------|
| 无 RingBuffer 边界测试 | 中 | 未测试超过 60 条时的淘汰行为 |
| 无无效帧处理测试 | 高 | 未测试 features 为 null/undefined |
| 无并发帧测试 | 低 | 未测试高频数据接收 |
| 无状态订阅测试 | 低 | 未测试 React 组件订阅 |

### 6.3 改进建议

#### 6.3.1 短期改进

**1. 添加 RingBuffer 边界测试**:
```typescript
it('maintains max 60 rssi entries', () => {
  for (let i = 0; i < 70; i++) {
    usePoseStore.getState().handleFrame(makeFrame({ 
      features: { mean_rssi: i, ... } 
    }));
  }
  expect(usePoseStore.getState().rssiHistory).toHaveLength(60);
  expect(usePoseStore.getState().rssiHistory[0]).toBe(10);  // 最旧的被移除
});
```

**2. 添加无效数据处理测试**:
```typescript
it('handles frame without features gracefully', () => {
  const frame = makeFrame();
  delete (frame as any).features;
  expect(() => usePoseStore.getState().handleFrame(frame)).not.toThrow();
});
```

**3. 统一 reset 测试**:
当前 reset 测试验证所有字段，但 `rssiHistory.clear()` 效果未单独验证。

#### 6.3.2 中期改进

**1. RingBuffer 实例化优化**:
考虑将 RingBuffer 移入 store 内部，避免模块级状态：
```typescript
export const usePoseStore = create<PoseState>((set) => {
  const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);
  
  return {
    // ... state
    handleFrame: (frame) => { /* use rssiHistory */ },
    reset: () => { rssiHistory.clear(); /* ... */ },
  };
});
```

**2. 添加数据验证**:
```typescript
handleFrame: (frame: SensingFrame) => {
  // 添加输入验证
  if (!frame || typeof frame !== 'object') {
    console.warn('Invalid frame received');
    return;
  }
  // ...
}
```

**3. 性能监控**:
```typescript
interface PoseState {
  // ...
  frameProcessingTime?: number;  // 最后帧处理耗时
}
```

#### 6.3.3 长期改进

**1. 数据持久化**: 考虑对关键统计数据持久化
**2. 数据压缩**: 长时间运行的 RSSI 历史可考虑压缩存储
**3. 多设备支持**: 当前设计针对单设备，未来可能需支持多 ESP32 节点

### 6.4 架构改进建议

当前 poseStore 职责较重，可考虑拆分：

```
poseStore (核心状态)
├── connectionStore (连接管理)
├── metricsStore (统计数据)
└── visualizationStore (可视化数据)
```

---

## 7. 总结

`poseStore.test.ts` 为 WiFi CSI 姿态感知模块提供了全面的单元测试覆盖，验证了数据流处理、连接状态管理和历史记录维护等核心功能。

**主要优点**:
- 测试覆盖所有公共 API
- 验证了 RingBuffer 与状态的正确集成
- 测试了连接状态与模拟模式的联动

**主要不足**:
- 缺乏 RingBuffer 容量边界测试
- 缺乏无效输入处理测试
- 模块级 RingBuffer 实例存在共享风险

**建议优先级**: P1 - 添加边界测试 | P2 - RingBuffer 实例化优化 | P3 - 输入验证
