# usePoseStream.ts 深度研究文档

## 场景与职责

`usePoseStream` 是 WiFi-DensePose 移动端应用的核心 React Hook，负责管理人体姿态感知数据流的订阅与连接。它作为 UI 组件与底层 WebSocket 服务之间的桥梁，提供实时的姿态帧数据、连接状态和模拟模式标识。

### 核心职责
1. **WebSocket 连接管理**：在组件挂载时自动建立与感知服务器的 WebSocket 连接
2. **姿态帧数据订阅**：订阅来自 `wsService` 的实时姿态帧数据并更新到全局状态
3. **连接状态同步**：将 WebSocket 连接状态（connected/disconnected/connecting/simulated）暴露给 UI
4. **服务器 URL 响应式更新**：当用户在设置中修改服务器地址时，自动重新连接

## 功能点目的

### 1. 自动连接机制
- **目的**：确保用户在打开应用时无需手动操作即可开始接收姿态数据
- **实现**：通过 `useEffect` 在组件挂载时调用 `wsService.connect(serverUrl)`

### 2. 数据流订阅
- **目的**：将 WebSocket 接收到的原始帧数据转换为 React 状态，驱动 UI 渲染
- **实现**：使用 `wsService.subscribe()` 注册回调，将帧数据通过 `poseStore.handleFrame()` 处理

### 3. 模拟模式检测
- **目的**：告知 UI 当前数据是否来自真实传感器还是模拟数据
- **实现**：从 `poseStore` 读取 `isSimulated` 标志，该标志由连接状态自动推导

### 4. 清理与生命周期管理
- **目的**：防止内存泄漏和重复连接
- **实现**：在 `useEffect` 返回的清理函数中调用 `unsubscribe()`

## 具体技术实现

### 关键流程

```
组件挂载
    │
    ▼
useEffect 执行
    │
    ├──► wsService.subscribe(callback) ──► 注册帧监听器
    │
    └──► wsService.connect(serverUrl) ──► 建立 WebSocket 连接
                │
                ├──► 成功连接 ──► 接收真实传感器数据
                │
                └──► 连接失败 ──► 自动重试 ──► 超过阈值后进入模拟模式
                │                                    │
                │                                    ▼
                │                           wsService.startSimulation()
                │                                    │
                ▼                                    ▼
         帧数据通过回调传递 ◄────────── 生成模拟数据
                │
                ▼
    poseStore.handleFrame(frame)
                │
                ▼
    更新 lastFrame, features, classification 等状态
                │
                ▼
    UI 组件通过 usePoseStream() 获取最新数据
```

### 数据结构

#### UsePoseStreamResult 接口
```typescript
export interface UsePoseStreamResult {
  connectionStatus: 'disconnected' | 'connecting' | 'connected' | 'simulated';
  lastFrame: SensingFrame | null;
  isSimulated: boolean;
}
```

#### SensingFrame 核心字段
```typescript
interface SensingFrame {
  type?: string;
  timestamp?: number;
  nodes: SensingNode[];           // 传感器节点数据
  features: FeatureSet;           // CSI 特征（RSSI、方差、频带功率等）
  classification: Classification; // 分类结果（运动级别、存在检测）
  signal_field: SignalField;      // 信号场可视化数据
  vital_signs?: VitalsData;       // 生命体征（呼吸、心率）
  pose_keypoints?: [...];         // 人体关键点坐标
  persons?: PersonDetection[];    // 检测到的人体
}
```

### 协议与通信

#### WebSocket 端点
- **路径**：`/ws/sensing`（通过 `ws.service.ts` 中的 `buildWsUrl` 构建）
- **协议**：根据服务器 URL 自动选择 `ws://` 或 `wss://`
- **消息格式**：JSON 序列化的 `SensingFrame` 对象

#### 连接状态机
```
disconnected ──► connecting ──► connected
     ▲                              │
     │                              │
     └── simulated ◄───────────────┘ (连接失败超过重试阈值)
```

## 关键代码路径与文件引用

### 直接依赖
| 文件 | 作用 |
|------|------|
| `ui/mobile/src/services/ws.service.ts` | WebSocket 服务实现，管理连接、重连、模拟数据生成 |
| `ui/mobile/src/stores/poseStore.ts` | Zustand 全局状态，存储帧数据和连接状态 |
| `ui/mobile/src/stores/settingsStore.ts` | 用户设置，提供 serverUrl |

### 间接依赖
| 文件 | 作用 |
|------|------|
| `ui/mobile/src/constants/websocket.ts` | WebSocket 配置（重连延迟、最大重试次数） |
| `ui/mobile/src/constants/simulation.ts` | 模拟数据生成参数（网格大小、BPM 范围等） |
| `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成算法（高斯分布、正弦波动） |
| `ui/mobile/src/types/sensing.ts` | TypeScript 类型定义 |

### 调用关系图
```
usePoseStream.ts
    ├──► ws.service.ts ──► simulation.service.ts (fallback)
    │              └──► constants/websocket.ts
    │
    ├──► poseStore.ts ──► ringBuffer.ts (RSSI 历史)
    │
    └──► settingsStore.ts ──► AsyncStorage (持久化)
```

## 依赖与外部交互

### 外部依赖

#### React / React Native
- `useEffect`：管理副作用和生命周期
- `useContext`（间接通过 Zustand）：状态管理

#### Zustand
- `usePoseStore`：订阅姿态数据状态
- `useSettingsStore`：读取服务器配置

#### 服务层
- `wsService`：单例模式的 WebSocket 服务
  - `subscribe(listener)`：订阅帧数据
  - `connect(url)`：建立连接
  - 自动处理重连和降级到模拟模式

### 配置依赖
```typescript
// 来自 settingsStore
serverUrl: string  // 默认 'http://localhost:3000'

// 来自 websocket constants
MAX_RECONNECT_ATTEMPTS = 10
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]
```

## 风险、边界与改进建议

### 已知风险

#### 1. 连接状态竞争条件
**风险**：在 `serverUrl` 快速变化时，可能出现多个并发的 WebSocket 连接。
**当前缓解**：`wsService` 内部检查 `readyState` 避免重复连接，但快速切换仍可能导致瞬态问题。

#### 2. 内存泄漏隐患
**风险**：如果组件卸载时 `wsService` 已被其他代码断开，`unsubscribe` 可能无法正确清理。
**当前缓解**：`wsService.subscribe` 返回的取消订阅函数是可靠的。

#### 3. 模拟模式静默降级
**风险**：用户无法直观感知已进入模拟模式，可能误判数据真实性。
**当前缓解**：返回 `isSimulated` 标志供 UI 显示指示器。

### 边界情况

| 场景 | 行为 |
|------|------|
| `serverUrl` 为空字符串 | `wsService` 直接进入模拟模式 |
| 网络断开 | 自动重连，超过阈值后进入模拟模式 |
| 服务器返回畸形数据 | `wsService` 捕获异常并忽略该帧 |
| 组件快速挂载/卸载 | 清理函数确保取消订阅 |

### 改进建议

#### 1. 连接错误暴露
**建议**：将连接错误信息暴露给 UI，帮助用户诊断问题。
```typescript
// 可能的扩展
interface UsePoseStreamResult {
  // ... existing fields
  lastError?: Error;
  reconnectAttempt: number;
}
```

#### 2. 手动重连控制
**建议**：提供手动重连函数，允许用户在失败后主动触发。
```typescript
return { ..., reconnect: () => wsService.connect(serverUrl) };
```

#### 3. 连接质量指标
**建议**：统计帧率、延迟等指标，帮助评估连接质量。
```typescript
// 在 poseStore 中扩展
interface PoseState {
  // ... existing fields
  fps: number;
  avgLatencyMs: number;
}
```

#### 4. URL 变更防抖
**建议**：对 `serverUrl` 变化添加防抖，避免用户输入过程中频繁重连。
```typescript
// 使用 useDebounce hook
const debouncedUrl = useDebounce(serverUrl, 500);
useEffect(() => { ... }, [debouncedUrl]);
```

#### 5. 类型安全增强
**建议**：`UsePoseStreamResult` 中的 `connectionStatus` 类型可以显式定义而非依赖 `ReturnType`。
```typescript
// 当前（间接推导）
connectionStatus: ReturnType<typeof usePoseStore.getState>['connectionStatus'];

// 建议（显式定义）
connectionStatus: ConnectionStatus; // 'disconnected' | 'connecting' | 'connected' | 'simulated'
```
