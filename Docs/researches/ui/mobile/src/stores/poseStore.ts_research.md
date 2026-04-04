# poseStore.ts 深度研究文档

## 文件信息
- **路径**: `ui/mobile/src/stores/poseStore.ts`
- **大小**: 1,932 bytes
- **所属模块**: Mobile UI - State Management

---

## 1. 场景与职责

### 1.1 业务场景
poseStore 是 WiFi-DensePose 移动应用的 **核心感知数据状态管理器**，负责管理从 ESP32 设备通过 WebSocket 接收的实时 CSI (Channel State Information) 感知数据：

- **WiFi 感知数据流**: 接收并处理来自 sensing server 的实时数据帧
- **连接状态管理**: 跟踪与 sensing server 的连接状态（连接中/已连接/断开/模拟模式）
- **生命体征监测**: 存储呼吸率、心率等关键生命体征数据
- **信号可视化**: 为热力图、 occupancy grid 提供信号场数据
- **RSSI 历史追踪**: 维护信号强度历史用于趋势分析

### 1.2 核心职责
1. **实时数据流处理**: 接收 `SensingFrame` 并提取关键特征
2. **连接生命周期管理**: 管理 WebSocket 连接状态的 UI 反映
3. **数据缓存与历史**: 使用 RingBuffer 缓存 RSSI 历史数据
4. **模拟模式支持**: 在无法连接服务器时提供模拟数据
5. **会话统计**: 记录消息计数、运行时间等诊断信息

---

## 2. 功能点目的

### 2.1 状态属性

| 属性 | 类型 | 目的 |
|------|------|------|
| `connectionStatus` | `ConnectionStatus` | WebSocket 连接状态 |
| `isSimulated` | `boolean` | 是否处于模拟数据模式 |
| `lastFrame` | `SensingFrame \| null` | 最新接收的感知帧 |
| `rssiHistory` | `number[]` | RSSI 历史值数组（最多60个） |
| `features` | `FeatureSet \| null` | CSI 特征数据（均值、方差等） |
| `classification` | `Classification \| null` | 运动/存在分类结果 |
| `signalField` | `SignalField \| null` | 3D 信号场数据用于可视化 |
| `messageCount` | `number` | 接收消息计数器 |
| `uptimeStart` | `number \| null` | 首次接收数据的时间戳 |

### 2.2 操作方法

| 方法 | 功能 | 触发场景 |
|------|------|----------|
| `handleFrame` | 处理新的感知帧 | WebSocket 收到数据时 |
| `setConnectionStatus` | 更新连接状态 | WS 连接状态变化时 |
| `reset` | 重置所有状态 | 测试/重新连接时 |

---

## 3. 具体技术实现

### 3.1 技术栈
- **状态管理**: Zustand 5.0.11
- **数据结构**: 自定义 RingBuffer 类
- **语言**: TypeScript

### 3.2 关键流程

#### 3.2.1 数据帧处理流程
```typescript
handleFrame: (frame) => {
  // 1. 提取 RSSI 并更新环形缓冲区
  if (typeof frame.features?.mean_rssi === 'number') {
    rssiHistory.push(frame.features.mean_rssi);
  }

  // 2. 原子更新所有派生状态
  set((state) => ({
    lastFrame: frame,
    features: frame.features,
    classification: frame.classification,
    signalField: frame.signal_field,
    messageCount: state.messageCount + 1,
    uptimeStart: state.uptimeStart ?? Date.now(),  // 首次初始化
    rssiHistory: rssiHistory.toArray(),  // 从 RingBuffer 同步
  }));
}
```

#### 3.2.2 RingBuffer 实现
```typescript
// 模块级单例，容量 60（约 60 秒数据，假设 1fps）
const MAX_RSSI_HISTORY = 60;
const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);
```

**RingBuffer 特性**:
- **固定容量**: 自动淘汰旧数据，防止内存无限增长
- **比较器支持**: 支持 min/max 计算（当前未使用）
- **不可变导出**: `toArray()` 返回副本，避免外部修改

#### 3.2.3 连接状态机
```
'disconnected' → 'connecting' → 'connected'
                      ↓
               'simulated' (回退模式)
```

状态转换逻辑在 `ws.service.ts` 中实现，通过 `setConnectionStatus` 同步到 store。

### 3.3 数据结构定义

#### 3.3.1 类型依赖 (`types/sensing.ts`)
```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';

interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: string;
  tick?: number;
  nodes: SensingNode[];           // ESP32 节点数据
  features: FeatureSet;           // CSI 特征
  classification: Classification; // 运动/存在检测
  signal_field: SignalField;      // 3D 信号场
  vital_signs?: VitalsData;       // 生命体征
  pose_keypoints?: [...];         // 关键点（可选）
  persons?: PersonDetection[];    // 人员检测（可选）
}

interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;     // 运动频段能量
  breathing_band_power: number;  // 呼吸频段能量
  spectral_entropy: number;
  // ... 可选字段
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}

interface SignalField {
  grid_size: [number, number, number];  // [x, y, z]
  values: number[];                      // 展平的 3D 网格值
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
```
poseStore.ts
├── imports
│   ├── zustand (create)
│   ├── @/utils/ringBuffer (RingBuffer)
│   └── @/types/sensing (类型定义)
└── exports
    ├── PoseState (接口)
    └── usePoseStore (Hook)
```

### 4.2 调用方（消费者）

#### 4.2.1 直接订阅组件
| 文件路径 | 订阅状态 | 用途 |
|----------|----------|------|
| `screens/ZonesScreen/index.tsx` | `connectionStatus`, `lastFrame`, `signalField` | 热力图可视化 |
| `screens/VitalsScreen/index.tsx` | `connectionStatus`, `isSimulated`, `features`, `classification`, `rssiHistory` | 生命体征仪表盘 |
| `screens/VitalsScreen/HeartRateGauge.tsx` | `lastFrame?.vital_signs`, `features` | 心率 gauge |
| `screens/VitalsScreen/BreathingGauge.tsx` | `features`, `lastFrame?.vital_signs` | 呼吸 gauge |
| `screens/ZonesScreen/useOccupancyGrid.ts` | `classification` | 占用网格计算 |

#### 4.2.2 通过 Hook 间接使用
| 文件路径 | Hook | 用途 |
|----------|------|------|
| `App.tsx` | 直接 `usePoseStore.getState()` | 全局 WS 订阅初始化 |
| `hooks/usePoseStream.ts` | `usePoseStream` | 封装连接管理和帧处理 |

#### 4.2.3 服务层交互
| 文件路径 | 交互方式 | 用途 |
|----------|----------|------|
| `services/ws.service.ts` | `usePoseStore.getState().setConnectionStatus()` | 同步连接状态 |

### 4.3 数据流架构
```
ESP32 Device → Sensing Server → WebSocket
                                      ↓
                              ws.service.ts
                                      ↓
                         listeners (Set<FrameListener>)
                                      ↓
                    ┌─────────────────┼─────────────────┐
                    ↓                 ↓                 ↓
            usePoseStore        usePoseStore        usePoseStore
            .handleFrame        .setConnection      .getState()
                    ↓                 ↓                 ↓
            ZonesScreen       ConnectionBanner    MATScreen
            (热力图)            (连接状态)          (数据转发)
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `zustand` | ^5.0.11 | 状态管理 |
| `@/utils/ringBuffer` | 内部 | RSSI 历史缓存 |
| `@/types/sensing` | 内部 | 类型定义 |

### 5.2 与 ws.service 的交互
```typescript
// ws.service.ts
class WsService {
  private handleStatusChange(status: ConnectionStatus): void {
    if (status === this.status) return;
    this.status = status;
    usePoseStore.getState().setConnectionStatus(status);  // 同步状态
  }
}
```

### 5.3 与 usePoseStream Hook 的交互
```typescript
// hooks/usePoseStream.ts
export function usePoseStream(): UsePoseStreamResult {
  useEffect(() => {
    const unsubscribe = wsService.subscribe((frame) => {
      usePoseStore.getState().handleFrame(frame);  // 帧处理入口
    });
    wsService.connect(serverUrl);
    return () => unsubscribe();
  }, [serverUrl]);
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **RingBuffer 模块级状态** | 中 | 缓冲区在模块级别，reset() 时可能与其他实例冲突 |
| **无数据持久化** | 低 | 历史数据在应用重启后丢失 |
| **RSSI 类型检查** | 低 | 依赖 `typeof` 检查，可能遗漏 NaN 情况 |
| **内存引用问题** | 低 | `lastFrame` 存储原始引用，可能导致意外修改 |

### 6.2 边界情况

1. **首帧处理**: `uptimeStart` 使用 `??` 操作符确保只设置一次
2. **空帧处理**: 所有帧字段都假设存在，实际应添加防御性检查
3. **高频数据**: 假设 1fps，若频率更高 RSSI 历史可能不够

### 6.3 改进建议

#### 6.3.1 短期改进
```typescript
// 1. 添加数据验证
handleFrame: (frame) => {
  if (!frame || typeof frame !== 'object') return;
  // 验证关键字段...
}

// 2. RingBuffer 放入 store 内部
// 当前模块级 RingBuffer 在 HMR 时可能出现问题
```

#### 6.3.2 中期改进
1. **数据采样**: 添加配置控制 RSSI 采样频率
2. **异常检测**: 检测并报告异常数据帧
3. **性能优化**: 使用选择器优化重渲染

```typescript
// 优化示例：使用选择器
const selectFeatures = (state: PoseState) => state.features;
const features = usePoseStore(selectFeatures);  // 仅 features 变化时重渲染
```

#### 6.3.3 长期改进
1. **数据导出**: 支持将感知数据导出为 CSV/JSON
2. **历史回放**: 保存数据用于离线分析和回放
3. **多设备支持**: 支持同时连接多个 sensing server

### 6.4 测试覆盖
- **单元测试**: `__tests__/stores/poseStore.test.ts` (168 行)
- 覆盖场景:
  - 初始状态验证
  - `handleFrame` 数据提取
  - RSSI 历史累积
  - `uptimeStart` 只设置一次
  - 连接状态切换
  - `reset` 功能

---

## 7. 总结

poseStore 是 WiFi-DensePose 应用的数据核心，设计简洁高效。RingBuffer 的使用体现了对内存管理的考虑，但模块级状态可能在热更新场景下出现问题。建议后续版本将 RingBuffer 移入 store 内部，并添加更完善的数据验证机制。

### 关键设计决策
1. **模块级 RingBuffer**: 简单但需要注意 HMR 问题
2. **Upsert 模式**: 适合流式数据（在 matStore 中使用）
3. **状态派生**: `isSimulated` 从 `connectionStatus` 派生，避免状态不一致
4. **不可变更新**: 所有 set 操作都返回新对象，符合 React 最佳实践
