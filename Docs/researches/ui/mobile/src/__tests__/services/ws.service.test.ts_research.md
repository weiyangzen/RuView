# ws.service.test.ts 深度研究文档

## 文件基本信息
- **文件路径**: `ui/mobile/src/__tests__/services/ws.service.test.ts`
- **文件大小**: 5,113 bytes
- **测试目标**: `ui/mobile/src/services/ws.service.ts`
- **测试框架**: Jest (jsdom 环境)

---

## 场景与职责

### 测试场景
本测试文件针对 **WebSocket 连接服务** 进行单元测试。该服务是移动端应用与感知服务器实时通信的核心组件，负责：
1. 建立和维护 WebSocket 连接
2. 实时接收感知数据帧（SensingFrame）
3. 连接失败时自动降级到模拟数据
4. 管理连接状态和重连逻辑

### 核心职责
1. **连接管理**: 建立、断开、重连 WebSocket 连接
2. **协议升级**: HTTP URL 自动转换为 WebSocket URL
3. **状态管理**: 维护 `disconnected` | `connecting` | `connected` | `simulated` 四种状态
4. **数据分发**: 通过发布-订阅模式分发接收到的数据帧
5. **优雅降级**: 连接失败时自动切换到模拟数据模式

---

## 功能点目的

### 1. buildWsUrl - WebSocket URL 构建
**目的**: 将用户输入的 HTTP/HTTPS URL 转换为对应的 WebSocket URL。

**关键修复验证**:
- 使用与 HTTP 相同的端口（而非硬编码 3001）
- 支持 HTTP → WS、HTTPS → WSS 自动升级
- 支持直接输入 WS/WSS URL
- 默认端口（443）正确处理

**测试覆盖**:
- `http://host:3000` → `ws://host:3000/ws/sensing`
- `https://host:8080` → `wss://host:8080/ws/sensing`
- `https://host:443` → `wss://host/ws/sensing`（省略默认端口）
- `wss://host` → `wss://host/ws/sensing`
- 验证无硬编码 `:3001`

### 2. 空 URL 处理 - 模拟模式
**目的**: 当用户未指定服务器地址时，自动进入模拟模式，确保应用可用性。

**测试覆盖**:
- 空字符串 URL 触发模拟模式
- 状态变为 `simulated`

### 3. subscribe / unsubscribe - 数据订阅
**目的**: 支持多组件同时接收实时感知数据。

**测试覆盖**:
- 订阅返回取消订阅函数
- 模拟模式下监听器接收数据帧
- 取消订阅后不再接收数据

### 4. disconnect - 连接清理
**目的**: 彻底清理连接资源，避免内存泄漏。

**测试覆盖**:
- 断开连接后状态变为 `disconnected`
- 清理 WebSocket 实例和定时器

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      WsService 架构                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   connect(url)                                                   │
│       │                                                          │
│       ├── url === '' ──▶ startSimulation() ──▶ status: simulated│
       │                                                          │
│       └── url !== ''                                             │
│               │                                                  │
│               ▼                                                  │
│       ┌─────────────────┐                                        │
│       │  buildWsUrl()   │  http: ▶ ws:, https: ▶ wss:           │
│       │  + /ws/sensing  │                                        │
│       └────────┬────────┘                                        │
│                │                                                 │
│                ▼                                                 │
│       ┌─────────────────┐                                        │
│       │  new WebSocket  │                                        │
│       └────────┬────────┘                                        │
│                │                                                 │
│    ┌───────────┼───────────┐                                    │
│    ▼           ▼           ▼                                    │
│ ┌──────┐   ┌──────┐   ┌──────┐                                 │
│ │onopen│   │onmsg │   │onclose│                                │
│ └──┬───┘   └──┬───┘   └──┬───┘                                 │
│    │          │          │                                     │
│    ▼          ▼          ▼                                     │
│ stopSim    broadcast  scheduleReconnect                        │
│ status:    listeners  or startSimulation                       │
│ connected                                                      │
│                                                                  │
│   scheduleReconnect()                                            │
│       ├── attempt < MAX ──▶ setTimeout ──▶ connect()            │
│       └── attempt >= MAX ──▶ startSimulation()                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 连接状态机

```
                    connect(url)
    ┌─────────────────────────────────────────────┐
    │                                             │
    ▼                                             │
┌──────────┐    连接成功      ┌──────────┐       │
│connecting│ ───────────────▶ │connected │       │
└────┬─────┘                  └────┬─────┘       │
     │                             │             │
     │ 连接失败/断开               │ disconnect  │
     ▼                             ▼             │
┌──────────┐    重试耗尽        ┌──────────┐     │
│simulated │ ◀───────────────── │disconnected│ ◀──┘
└──────────┘                    └──────────┘
     ▲
     │
   url === ''
```

### 重连策略

```typescript
// constants/websocket.ts
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];  // 指数退避
MAX_RECONNECT_ATTEMPTS = 10;

// 实际延迟计算
const delay = RECONNECT_DELAYS[
  Math.min(attempt, RECONNECT_DELAYS.length - 1)
];
// attempt 0: 1000ms
// attempt 1: 2000ms
// attempt 2: 4000ms
// attempt 3: 8000ms
// attempt 4+: 16000ms
```

### WebSocket URL 构建逻辑

```typescript
private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' 
    ? 'wss:' 
    : 'ws:';
  return `${proto}//${parsed.host}/ws/sensing`;
}

// 示例转换:
// http://192.168.1.10:3000    → ws://192.168.1.10:3000/ws/sensing
// https://secure.example.com  → wss://secure.example.com/ws/sensing
// wss://server.com:8443       → wss://server.com:8443/ws/sensing
```

---

## 关键代码路径与文件引用

### 被测文件
```
ui/mobile/src/services/ws.service.ts
```

### 依赖文件
| 路径 | 用途 |
|------|------|
| `ui/mobile/src/constants/websocket.ts` | WebSocket 路径和重连配置 |
| `ui/mobile/src/constants/simulation.ts` | 模拟数据生成间隔 |
| `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成 |
| `ui/mobile/src/stores/poseStore.ts` | 连接状态全局存储 |
| `ui/mobile/src/types/sensing.ts` | SensingFrame 和 ConnectionStatus 类型 |

### 依赖常量
```typescript
// websocket.ts
WS_PATH = '/api/v1/stream/pose';           // 注意：实际使用 /ws/sensing
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
MAX_RECONNECT_ATTEMPTS = 10;

// simulation.ts
SIMULATION_TICK_INTERVAL_MS = 500;          // 模拟数据帧率 2fps
```

### 调用方
- **连接配置组件**: 调用 `connect(url)` 建立连接
- **可视化组件**: 调用 `subscribe()` 接收数据帧
- **状态显示组件**: 调用 `getStatus()` 获取连接状态

### 被调用方（后端）
- **Rust 感知服务器**: WebSocket 端点 `/ws/sensing`
- **协议**: 文本帧，JSON 格式 SensingFrame

---

## 依赖与外部交互

### 运行时依赖
| 依赖 | 用途 |
|------|------|
| WebSocket (全局) | 浏览器/Node 提供的 WebSocket API |
| zustand (via poseStore) | 全局状态管理 |

### 与 poseStore 的交互
```typescript
// 状态变更时同步到全局 store
private handleStatusChange(status: ConnectionStatus): void {
  if (status === this.status) return;
  this.status = status;
  usePoseStore.getState().setConnectionStatus(status);
}
```

### 数据流
```
┌──────────────┐     WebSocket      ┌──────────────┐
│  感知服务器   │ ◀────────────────▶ │  WsService   │
└──────────────┘                    └──────┬───────┘
                                          │
                              subscribe() │
                                          ▼
                              ┌──────────────────────┐
                              │   FrameListener[]    │
                              │  (UI 组件回调)        │
                              └──────────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 硬编码端点路径不一致
**风险**: 常量定义 `WS_PATH = '/api/v1/stream/pose'` 但实际使用 `/ws/sensing`
```typescript
// constants/websocket.ts
export const WS_PATH = '/api/v1/stream/pose';  // 未使用

// ws.service.ts
return `${proto}//${parsed.host}/ws/sensing`;  // 硬编码
```
**建议**: 统一使用常量或移除未使用的常量

#### 2. 消息解析错误静默处理
**风险**:  malformed JSON 被静默忽略，可能导致数据丢失
```typescript
socket.onmessage = (evt) => {
  try {
    const frame = JSON.parse(raw) as SensingFrame;
    this.listeners.forEach((listener) => listener(frame));
  } catch {
    // ignore malformed frames  ← 静默忽略
  }
};
```
**建议**: 添加日志记录或错误上报

#### 3. 重连时模拟数据不中断
**风险**: `scheduleReconnect()` 中先 `startSimulation()`，重连成功后停止，可能导致闪烁
```typescript
private scheduleReconnect(): void {
  // ...
  this.startSimulation();  // 立即开始模拟
  this.reconnectTimer = setTimeout(() => {
    this.connect(this.targetUrl);  // 稍后尝试重连
  }, delay);
}
```
**建议**: 延迟模拟启动，或添加视觉指示

#### 4. 无连接保活机制
**风险**: 长时间无数据时无法检测连接实际状态
**建议**: 添加 WebSocket ping/pong 或应用层心跳

### 边界情况

| 场景 | 当前行为 | 风险等级 |
|------|----------|----------|
| 重复调用 connect() | 检查 readyState，避免重复连接 | 低 |
| connect('') 后 connect(url) | 需要手动 disconnect 再连接 | 中 |
| 组件卸载未取消订阅 | 内存泄漏，回调执行错误 | 中 |
| 浏览器休眠恢复 | WebSocket 可能已断开但状态未更新 | 高 |
| 网络切换（WiFi ▶ 4G） | 连接中断，触发重连 | 中 |

### 改进建议

#### 1. 添加心跳机制
```typescript
private heartbeatTimer: NodeJS.Timeout | null = null;

private startHeartbeat(): void {
  this.heartbeatTimer = setInterval(() => {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify({ type: 'ping' }));
    }
  }, 30000);  // 30秒心跳
}
```

#### 2. 提供 React Hook 封装
```typescript
export function useWebSocket(url: string) {
  const [status, setStatus] = useState<ConnectionStatus>('disconnected');
  const [frame, setFrame] = useState<SensingFrame | null>(null);

  useEffect(() => {
    const unsubStatus = wsService.onStatusChange(setStatus);
    const unsubFrame = wsService.subscribe(setFrame);
    wsService.connect(url);
    
    return () => {
      unsubStatus();
      unsubFrame();
      wsService.disconnect();
    };
  }, [url]);

  return { status, frame };
}
```

#### 3. 添加连接质量指标
```typescript
interface ConnectionQuality {
  latency: number;        // 往返延迟
  messageRate: number;    // 每秒消息数
  errorRate: number;      // 错误率
  reconnectCount: number; // 重连次数
}
```

#### 4. 支持自动重连配置
```typescript
interface ConnectOptions {
  autoReconnect?: boolean;
  maxReconnectAttempts?: number;
  reconnectDelays?: number[];
  fallbackToSimulation?: boolean;
}
```

#### 5. 修复端点路径
```typescript
// 统一使用常量
import { WS_SENSING_PATH } from '@/constants/websocket';
// WS_SENSING_PATH = '/ws/sensing'
```

### 测试改进建议
1. **添加重连测试**: 验证重连次数和延迟递增
2. **添加并发测试**: 多组件订阅/取消订阅
3. **添加错误场景测试**: 网络断开、服务器错误、超时
4. **添加性能测试**: 高频消息处理（100fps）
5. **添加浏览器兼容性测试**: React Native WebSocket 差异

---

## 总结

`ws.service.test.ts` 重点验证了 WebSocket URL 构建的关键修复（移除硬编码 3001 端口）和基本连接功能。该服务实现了完整的连接生命周期管理，但存在端点路径不一致和缺乏心跳机制的问题。建议添加连接质量监控和 React Hook 封装，提升开发体验和连接稳定性。
