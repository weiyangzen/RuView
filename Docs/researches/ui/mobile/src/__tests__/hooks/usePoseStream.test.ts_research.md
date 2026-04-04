# usePoseStream.test.ts 深度研究文档

## 场景与职责

`usePoseStream.test.ts` 是 React Native 移动端应用中 `usePoseStream` Hook 的单元测试文件。该测试文件属于 WiFi DensePose 感知系统的 UI 层测试，主要负责验证姿态数据流 Hook 的接口契约、模块导出形状以及与底层服务的集成关系。

**核心职责：**
1. 验证 `usePoseStream` Hook 的模块导出符合预期接口
2. 确保与 WebSocket 服务 (`wsService`) 的订阅机制正常工作
3. 验证与 Zustand 状态管理 (`poseStore`) 的集成
4. 保障姿态数据流在组件生命周期中的正确连接与断开

---

## 功能点目的

### 1. WebSocket 姿态数据流订阅
`usePoseStream` Hook 的核心目的是为 React 组件提供实时的姿态感知数据流。它通过 WebSocket 连接与后端感知服务器通信，接收包含人体姿态关键点、信号场、分类结果等数据的帧信息。

### 2. 连接状态管理
Hook 负责管理 WebSocket 连接的生命周期：
- 自动连接：组件挂载时尝试连接服务器
- 订阅数据：注册帧数据监听器
- 清理卸载：组件卸载时取消订阅

### 3. 模拟数据回退
当服务器不可用时，系统会自动切换到模拟数据模式，保证 UI 始终有数据展示。

---

## 具体技术实现

### 关键流程

#### 1. Hook 初始化流程
```typescript
// usePoseStream.ts 核心逻辑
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

**流程说明：**
1. 从 `usePoseStore` 读取连接状态、最新帧、模拟标志
2. 从 `useSettingsStore` 读取服务器 URL 配置
3. `useEffect` 在挂载时执行：
   - 订阅 `wsService` 的帧数据流
   - 调用 `wsService.connect(serverUrl)` 建立连接
   - 返回清理函数：取消订阅
4. 依赖项 `[serverUrl]` 确保 URL 变更时重新连接

#### 2. WebSocket 服务连接流程 (ws.service.ts)
```typescript
class WsService {
  connect(url: string): void {
    this.targetUrl = url;
    this.active = true;
    this.reconnectAttempt = 0;

    if (!url) {
      this.handleStatusChange('simulated');
      this.startSimulation();
      return;
    }
    // ... WebSocket 连接逻辑
  }
}
```

**连接状态机：**
- `disconnected` → `connecting` → `connected`/`simulated`
- 重连策略：指数退避 (`RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]`)
- 最大重连次数：10 次，超过后切换到模拟模式

#### 3. 帧数据处理流程
```typescript
// poseStore.ts 中的帧处理
handleFrame: (frame: SensingFrame) => {
  if (typeof frame.features?.mean_rssi === 'number') {
    rssiHistory.push(frame.features.mean_rssi);
  }
  set((state) => ({
    lastFrame: frame,
    features: frame.features,
    classification: frame.classification,
    signalField: frame.signal_field,
    messageCount: state.messageCount + 1,
    uptimeStart: state.uptimeStart ?? Date.now(),
    rssiHistory: rssiHistory.toArray(),
  }));
}
```

### 数据结构

#### SensingFrame (感知帧)
```typescript
interface SensingFrame {
  type?: string;              // 'sensing_update'
  timestamp?: number;         // 毫秒时间戳
  source?: string;            // 数据来源
  tick?: number;              // 帧序号
  nodes: SensingNode[];       // 感知节点数据
  features: FeatureSet;       // 特征集
  classification: Classification;  // 分类结果
  signal_field: SignalField;  // 信号场数据
  vital_signs?: VitalsData;   // 生命体征
  pose_keypoints?: [number, number, number, number][];  // 姿态关键点
  persons?: PersonDetection[];
  estimated_persons?: number; // 估计人数
}
```

#### FeatureSet (特征集)
```typescript
interface FeatureSet {
  mean_rssi: number;          // 平均 RSSI (dBm)
  variance: number;           // 方差
  motion_band_power: number;  // 运动频带功率
  breathing_band_power: number;  // 呼吸频带功率
  spectral_entropy: number;   // 谱熵
  std?: number;
  dominant_freq_hz?: number;
  change_points?: number;
  spectral_power?: number;
}
```

#### ConnectionStatus (连接状态)
```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

### 协议与端点

**WebSocket 端点构建：**
```typescript
private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
  return `${proto}//${parsed.host}/ws/sensing`;
}
```

- 协议自动检测：HTTP → WS, HTTPS → WSS
- 固定路径：`/ws/sensing`
- 与 HTTP 共享端口（无需独立 WS 端口）

---

## 关键代码路径与文件引用

### 测试文件
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/__tests__/hooks/usePoseStream.test.ts` | 本测试文件 |

### 被测 Hook
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/hooks/usePoseStream.ts` | 姿态数据流 Hook 实现 |

### 依赖服务
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/services/ws.service.ts` | WebSocket 服务，管理连接、重连、模拟数据 |
| `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成器 |

### 依赖 Store
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/stores/poseStore.ts` | 姿态数据状态管理 |
| `ui/mobile/src/stores/settingsStore.ts` | 应用设置（服务器 URL） |

### 类型定义
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/types/sensing.ts` | SensingFrame、FeatureSet 等类型 |

### 常量配置
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/constants/websocket.ts` | WebSocket 路径、重连延迟配置 |
| `ui/mobile/src/constants/simulation.ts` | 模拟数据参数 |

### 工具类
| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/utils/ringBuffer.ts` | 环形缓冲区（RSSI 历史） |

---

## 依赖与外部交互

### 测试依赖 (Mock)

```typescript
// usePoseStream.test.ts
jest.mock('@/services/ws.service', () => ({
  wsService: {
    subscribe: jest.fn(() => jest.fn()),  // 返回取消订阅函数
    connect: jest.fn(),
    disconnect: jest.fn(),
    getStatus: jest.fn(() => 'disconnected'),
  },
}));
```

### 运行时依赖

| 依赖 | 用途 |
|-----|------|
| `react` | useEffect Hook |
| `zustand` | 状态管理 |
| `@react-native-async-storage/async-storage` | 设置持久化 |

### 外部服务交互

| 服务 | 交互方式 | 数据格式 |
|-----|---------|---------|
| 感知服务器 (Rust/Node) | WebSocket | JSON (SensingFrame) |

### 测试框架配置

**Jest 配置：** `ui/mobile/jest.config.js`
- Preset: `jest-expo`
- 转换忽略模式：支持 React Native 模块
- Setup 文件：预配置 mocks

---

## 风险、边界与改进建议

### 已知风险

#### 1. 内存泄漏风险
**问题：** 测试中使用 `jest.fn()` 返回的取消订阅函数可能无法正确验证清理逻辑。

**代码位置：**
```typescript
// ws.service.ts
subscribe(listener: FrameListener): () => void {
  this.listeners.add(listener);
  return () => { this.listeners.delete(listener); };
}
```

**建议：** 测试应验证组件卸载时 `listeners` 集合是否正确清理。

#### 2. 状态竞争条件
**问题：** `usePoseStream` 直接调用 `usePoseStore.getState().handleFrame()`，如果在组件卸载后仍有帧到达，可能导致状态更新在已卸载组件上执行。

**建议：** 在 Hook 中添加 `active` 标志检查：
```typescript
useEffect(() => {
  let active = true;
  const unsubscribe = wsService.subscribe((frame) => {
    if (active) usePoseStore.getState().handleFrame(frame);
  });
  // ...
  return () => { active = false; unsubscribe(); };
}, [serverUrl]);
```

#### 3. URL 变更时的连接处理
**问题：** 当 `serverUrl` 变更时，旧连接可能未完全关闭就建立新连接。

**建议：** 在 `useEffect` 清理函数中显式调用 `wsService.disconnect()`。

### 边界情况

| 场景 | 当前行为 | 期望行为 |
|-----|---------|---------|
| serverUrl 为空字符串 | 切换到模拟模式 | ✅ 正确 |
| WebSocket 连接失败 | 指数退避重连，10次后模拟 | ✅ 正确 |
| 组件快速挂载/卸载 | 可能遗留定时器 | ⚠️ 需验证 |
| 收到畸形 JSON 帧 | 静默忽略 | ✅ 正确 |

### 改进建议

#### 1. 增强测试覆盖
当前测试仅验证模块形状，建议增加：
- 验证 `useEffect` 生命周期行为
- 测试 `serverUrl` 变更时的重新连接
- 验证帧数据正确流入 store
- 测试错误边界（畸形数据、网络错误）

#### 2. 添加连接超时处理
```typescript
// ws.service.ts
private connectionTimeout: ReturnType<typeof setTimeout> | null = null;

connect(url: string): void {
  // ...
  this.connectionTimeout = setTimeout(() => {
    socket.close();
    this.scheduleReconnect();
  }, CONNECTION_TIMEOUT_MS);
  
  socket.onopen = () => {
    clearTimeout(this.connectionTimeout!);
    // ...
  };
}
```

#### 3. 心跳机制
WebSocket 连接缺乏心跳检测，建议添加 ping/pong：
```typescript
private heartbeat(): void {
  if (this.ws?.readyState === WebSocket.OPEN) {
    this.ws.send(JSON.stringify({ type: 'ping' }));
  }
}
```

#### 4. 类型安全增强
`SensingFrame` 中的可选字段过多，建议区分 `IncomingFrame` 和 `ValidatedFrame`：
```typescript
type ValidatedFrame = Required<Pick<SensingFrame, 'timestamp' | 'nodes' | 'features'>> & SensingFrame;
```

### 性能考虑

| 指标 | 当前值 | 建议 |
|-----|-------|------|
| 模拟数据间隔 | 500ms | 可配置化 |
| RSSI 历史长度 | 60 | 根据设备性能动态调整 |
| 重连延迟 | 指数退避 1-16s | 考虑添加抖动避免惊群 |

---

## 总结

`usePoseStream.test.ts` 作为接口契约测试，验证了 Hook 与底层服务的集成边界。实际 Hook 实现通过 Zustand 实现高效状态管理，通过 WebSocket 服务实现实时数据流，具备完整的连接状态机和模拟数据回退机制。建议增强测试的深度覆盖，特别是生命周期和错误处理场景。
