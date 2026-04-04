# ws.service.ts 深度研究文档

## 场景与职责

`ws.service.ts` 是 WiFi DensePose 移动端应用的核心 WebSocket 服务，负责与后端感知服务器建立实时数据连接。该服务实现了连接管理、自动重连、降级模拟等功能，确保应用在各种网络条件下都能持续接收感知数据。

**核心职责：**
- 管理与后端服务器的 WebSocket 连接
- 实现指数退避重连机制
- 在连接失败时自动降级到模拟数据模式
- 分发接收到的感知数据帧给订阅者
- 维护连接状态并与全局状态同步

## 功能点目的

### 1. WebSocket 连接管理
- 建立与后端 `/ws/sensing` 端点的 WebSocket 连接
- 支持 ws:// 和 wss:// 协议自动选择
- 正确处理连接打开、消息接收、错误和关闭事件

### 2. 智能重连机制
- 指数退避重试策略（1s, 2s, 4s, 8s, 16s）
- 最大重试次数限制（10次）
- 避免重连风暴

### 3. 模拟降级模式
- 连接失败或 URL 为空时自动切换到模拟模式
- 使用 simulation.service 生成合成数据
- 确保离线状态下的应用可用性

### 4. 状态管理集成
- 与 poseStore 同步连接状态
- 支持四种状态：disconnected, connecting, connected, simulated

### 5. 发布-订阅模式
- 支持多组件同时订阅感知数据
- 提供取消订阅机制
- 异常监听器隔离

## 具体技术实现

### 关键流程

#### 连接流程
```
1. 调用 connect(url)
2. 保存目标 URL，设置 active = true
3. 如果 URL 为空：
   - 切换到 simulated 状态
   - 启动模拟数据生成
   - 返回
4. 如果已有连接或正在连接：直接返回
5. 设置 connecting 状态
6. 构建 WebSocket URL（http→ws, https→wss）
7. 创建 WebSocket 实例
8. 设置事件处理器：
   - onopen: 重置重试计数，停止模拟，设置 connected 状态
   - onmessage: 解析 JSON，分发给所有监听器
   - onerror: 交由 onclose 处理
   - onclose: 根据 code 决定是否重连
```

#### 重连流程
```
1. onclose 触发或连接异常
2. 如果 active = false：设置 disconnected，返回
3. 如果 code = 1000（正常关闭）：设置 disconnected，返回
4. 检查重试次数是否超过 MAX_RECONNECT_ATTEMPTS (10)
5. 如果超过：切换到 simulated 状态，启动模拟
6. 计算退避延迟：RECONNECT_DELAYS[attempt]（1s, 2s, 4s, 8s, 16s）
7. 设置定时器，延迟后重新调用 connect()
8. 同时启动模拟模式（降级体验）
```

#### 消息处理流程
```
1. 收到 onmessage 事件
2. 将数据转换为字符串（如果是 Blob 或 ArrayBuffer）
3. 解析 JSON 为 SensingFrame
4. 遍历所有监听器，逐个调用
5. 每个监听器调用包裹 try-catch
```

#### 断开连接流程
```
1. 调用 disconnect()
2. 设置 active = false
3. 清除重连定时器
4. 停止模拟
5. 关闭 WebSocket（code 1000, reason: 'client disconnect'）
6. 设置 disconnected 状态
```

### 数据结构

```typescript
// 连接状态
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';

// WebSocket 服务类
class WsService {
  private ws: WebSocket | null = null;
  private listeners = new Set<FrameListener>();
  private reconnectAttempt = 0;
  private reconnectTimer: ReturnType<typeof setTimeout> | null = null;
  private simulationTimer: ReturnType<typeof setInterval> | null = null;
  private targetUrl = '';
  private active = false;
  private status: ConnectionStatus = 'disconnected';
  
  connect(url: string): void;
  disconnect(): void;
  subscribe(listener: FrameListener): () => void;
  getStatus(): ConnectionStatus;
}

// 帧监听器类型
type FrameListener = (frame: SensingFrame) => void;

// 感知数据帧（来自 @/types/sensing）
interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: string;
  tick?: number;
  nodes: SensingNode[];
  features: FeatureSet;
  classification: Classification;
  signal_field: SignalField;
  vital_signs?: VitalsData;
  // ...
}
```

### 关键代码路径

**URL 构建（协议升级）：**
```typescript
private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
  return `${proto}//${parsed.host}/ws/sensing`;
}
```

**指数退避重连：**
```typescript
private scheduleReconnect(): void {
  if (!this.active) {
    this.handleStatusChange('disconnected');
    return;
  }

  if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
    this.handleStatusChange('simulated');
    this.startSimulation();
    return;
  }

  const delay = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
  this.reconnectAttempt += 1;
  this.clearReconnectTimer();
  this.reconnectTimer = setTimeout(() => {
    this.reconnectTimer = null;
    this.connect(this.targetUrl);
  }, delay);
  this.startSimulation();
}
```

**模拟模式启动：**
```typescript
private startSimulation(): void {
  if (this.simulationTimer) {
    return;
  }
  this.simulationTimer = setInterval(() => {
    this.handleStatusChange('simulated');
    const frame = generateSimulatedData();
    this.listeners.forEach((listener) => {
      listener(frame);
    });
  }, SIMULATION_TICK_INTERVAL_MS);
}
```

**状态变更处理：**
```typescript
private handleStatusChange(status: ConnectionStatus): void {
  if (status === this.status) {
    return;
  }
  this.status = status;
  usePoseStore.getState().setConnectionStatus(status);
}
```

## 关键代码路径与文件引用

### 本文件
- `/home/sansha/Github/RuView/ui/mobile/src/services/ws.service.ts` (165 行)

### 依赖文件
| 路径 | 用途 |
|------|------|
| `@/constants/simulation` | SIMULATION_TICK_INTERVAL_MS 常量 |
| `@/constants/websocket` | WebSocket 路径和重连配置 |
| `@/stores/poseStore` | 全局状态管理（连接状态） |
| `@/services/simulation.service` | 模拟数据生成 |
| `@/types/sensing` | SensingFrame, ConnectionStatus 类型 |

### 调用方
| 路径 | 用途 |
|------|------|
| `App.tsx` | 应用启动时建立连接 |
| `src/hooks/usePoseStream.ts` | React Hook 封装，自动订阅数据 |

### 测试文件
| 路径 | 说明 |
|------|------|
| `src/__tests__/services/ws.service.test.ts` | 单元测试（169行），覆盖 URL构建、连接、订阅、模拟模式 |

### 常量定义
| 路径 | 说明 |
|------|------|
| `src/constants/websocket.ts` | WebSocket 配置常量 |

## 依赖与外部交互

### 外部依赖
- **WebSocket API**: 浏览器/ React Native 提供的 WebSocket
- **@/constants/simulation**: 模拟数据生成间隔（500ms）
- **@/constants/websocket**: WebSocket 路径和重连配置
- **@/stores/poseStore**: Zustand 全局状态存储
- **@/services/simulation.service**: 离线模式数据生成

### 重连配置常量
```typescript
// src/constants/websocket.ts
WS_PATH = '/api/v1/stream/pose';
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];  // 指数退避
MAX_RECONNECT_ATTEMPTS = 10;
```

### 运行时交互
- **后端服务器**: 通过 WebSocket 连接 `/ws/sensing` 端点
- **poseStore**: 同步连接状态到全局状态
- **simulation.service**: 在离线模式下生成模拟数据

### 连接状态转换图
```
                    connect('')
                   ┌──────────┐
                   ▼          │
    ┌────────► simulated ◄───┘
    │              ▲
    │              │ max retries
    │              │
disconnected ──► connecting ──► connected
    ▲                │              │
    │                │ error        │ disconnect()
    └────────────────┴──────────────┘
```

## 风险、边界与改进建议

### 风险点

1. **重试次数过多**
   - 最大 10 次重试，最长等待 16s * 5 + ... ≈ 94s
   - 用户可能需要长时间等待才能进入模拟模式
   - **建议**: 减少 MAX_RECONNECT_ATTEMPTS 到 5 次

2. **内存泄漏风险**
   - WebSocket 实例在重连时可能被覆盖
   - 旧连接的 onclose 可能触发不必要的重连
   - **建议**: 添加连接 ID 或标记验证

3. **消息解析异常**
   - JSON.parse 可能抛出异常
   - 当前已捕获但静默忽略
   - **建议**: 添加错误日志和统计

4. **状态竞争条件**
   - connect() 和 disconnect() 可能并发调用
   - 快速切换 URL 可能导致状态不一致
   - **建议**: 添加连接序列号或锁机制

5. **模拟模式延迟**
   - 重连期间启动模拟，但重连成功后立即停止
   - 可能导致数据闪烁（模拟→真实→模拟）

### 边界情况

1. **URL 格式边界**
   - 支持 http/https/ws/wss 协议
   - 自动处理端口（URL 解析保留端口信息）
   - 测试验证：端口 3000, 8080, 443 均正确

2. **WebSocket 状态边界**
   - CONNECTING (0): 连接中，不重复创建
   - OPEN (1): 已连接，直接返回
   - CLOSING (2): 关闭中，等待 onclose
   - CLOSED (3): 已关闭，可以重建

3. **重连边界**
   - 重试次数超过数组长度时，使用最后一个延迟（16s）
   - 重连定时器需要清理避免重复

4. **模拟模式边界**
   - 模拟定时器 500ms 间隔固定
   - 如果生成数据耗时过长可能堆积

### 改进建议

1. **添加连接健康检查**
```typescript
private heartbeatTimer: NodeJS.Timeout | null = null;

private startHeartbeat(): void {
  this.heartbeatTimer = setInterval(() => {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify({ type: 'ping' }));
    }
  }, 30000);  // 30s 心跳
}
```

2. **优化重连策略**
```typescript
// 区分可重试和不可重试错误
private isRetryableCloseCode(code: number): boolean {
  // 1000: 正常关闭，不重试
  // 1006: 异常关闭，重试
  // 1011: 服务器错误，重试
  return code !== 1000 && code !== 1001;
}
```

3. **添加连接统计**
```typescript
interface ConnectionStats {
  connectAttempts: number;
  successfulConnections: number;
  totalMessages: number;
  lastError?: string;
  averageLatency: number;
}
```

4. **支持可配置重连**
```typescript
interface WsConfig {
  maxReconnectAttempts?: number;
  reconnectDelays?: number[];
  enableSimulation?: boolean;
  simulationDelay?: number;
}

connect(url: string, config?: WsConfig): void {
  this.config = { ...DEFAULT_CONFIG, ...config };
  // ...
}
```

5. **改进消息处理**
```typescript
socket.onmessage = (evt) => {
  try {
    const raw = typeof evt.data === 'string' ? evt.data : JSON.stringify(evt.data);
    const frame = JSON.parse(raw) as SensingFrame;
    
    // 验证数据格式
    if (!this.isValidFrame(frame)) {
      console.warn('[WsService] Invalid frame received');
      return;
    }
    
    this.listeners.forEach((listener) => listener(frame));
  } catch (err) {
    console.error('[WsService] Failed to parse message:', err);
  }
};
```

6. **添加连接 ID**
```typescript
private connectId = 0;

connect(url: string): void {
  const currentConnectId = ++this.connectId;
  
  socket.onclose = (evt) => {
    // 验证连接 ID，避免旧连接触发重连
    if (this.connectId !== currentConnectId) {
      return;
    }
    // ...
  };
}
```

7. **支持重连事件**
```typescript
type WsEventType = 'connecting' | 'connected' | 'disconnected' | 'reconnecting' | 'simulated';

subscribeToEvents(handler: (event: WsEventType) => void): () => void {
  this.eventListeners.add(handler);
  return () => this.eventListeners.delete(handler);
}
```

8. **优化模拟模式切换**
```typescript
// 添加过渡状态，避免频繁切换
private transitionToSimulated(): void {
  if (this.status === 'connected') {
    // 延迟切换到模拟，给重连机会
    setTimeout(() => {
      if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
        this.handleStatusChange('simulated');
      }
    }, 5000);
  }
}
```
