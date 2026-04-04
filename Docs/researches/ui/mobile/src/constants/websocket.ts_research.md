# websocket.ts 深度研究文档

## 文件信息
- **路径**: `ui/mobile/src/constants/websocket.ts`
- **大小**: 153 bytes
- **类型**: TypeScript 常量定义文件
- **所属模块**: WiFi-DensePose Mobile UI - WebSocket 连接层

---

## 场景与职责

### 业务场景
`websocket.ts` 定义了 WiFi-DensePose 移动应用中 WebSocket 连接的核心配置参数。该应用通过 WebSocket 接收实时的姿态检测数据流，包括：

1. **实时姿态数据**: 人体关键点坐标、置信度
2. **信号场数据**: WiFi CSI 信号强度分布图
3. **生命体征**: 呼吸频率、心率估计值
4. **分类状态**: 存在检测、运动级别判定

WebSocket 连接在以下场景至关重要：
- **实时监控**: 护理人员需要实时查看被监测者状态
- **低延迟要求**: 姿态检测需要 < 500ms 的端到端延迟
- **持续数据流**: HTTP 轮询不适合高频数据更新

### 核心职责
1. **端点定义**: 定义 WebSocket 连接路径
2. **重连策略**: 配置指数退避重连机制
3. **容错边界**: 设置最大重连次数防止无限重试
4. **降级触发**: 重连耗尽后触发模拟数据模式

---

## 功能点目的

### 1. WebSocket 端点路径
```typescript
export const WS_PATH = '/api/v1/stream/pose';
```

| 属性 | 值 | 说明 |
|------|-----|------|
| 协议 | WebSocket (ws:// / wss://) | 根据环境自动选择 |
| 路径 | `/api/v1/stream/pose` | 姿态数据流端点 |
| API 版本 | v1 | 与 REST API 版本一致 |

**注意**: 实际代码中 `ws.service.ts` 使用的是 `/ws/sensing` 端点，而非此常量定义的路径。这是一个**不一致问题**。

### 2. 重连延迟序列
```typescript
export const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
```

| 尝试次数 | 延迟时间 | 累计等待 |
|----------|----------|----------|
| 1 | 1s | 1s |
| 2 | 2s | 3s |
| 3 | 4s | 7s |
| 4 | 8s | 15s |
| 5 | 16s | 31s |
| 6+ | 16s (最大) | 47s+ |

**算法**: 指数退避 (Exponential Backoff)
- 公式: `delay = min(1000 * 2^attempt, 16000)`
- 目的: 避免对故障服务器造成"重试风暴"
- 优势: 早期快速重试，后期逐渐放缓

### 3. 最大重连次数
```typescript
export const MAX_RECONNECT_ATTEMPTS = 10;
```

**计算**:
- 前 5 次使用递增延迟（1s, 2s, 4s, 8s, 16s）
- 后 5 次使用最大延迟（16s）
- 总等待时间: 1+2+4+8+16 + 16*5 = **111 秒**（约 2 分钟）

**行为**: 达到最大次数后，应用切换到**模拟模式**（simulated mode）。

---

## 具体技术实现

### 重连调度算法

**文件**: `ui/mobile/src/services/ws.service.ts`

```typescript
private scheduleReconnect(): void {
  if (!this.active) {
    this.handleStatusChange('disconnected');
    return;
  }

  // 检查是否超过最大重连次数
  if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
    this.handleStatusChange('simulated');  // 切换到模拟模式
    this.startSimulation();
    return;
  }

  // 计算延迟（使用指数退避）
  const delay = RECONNECT_DELAYS[
    Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)
  ];
  
  this.reconnectAttempt += 1;
  this.clearReconnectTimer();
  
  // 设置重连定时器
  this.reconnectTimer = setTimeout(() => {
    this.reconnectTimer = null;
    this.connect(this.targetUrl);
  }, delay);
  
  // 同时启动模拟数据（保证 UI 不卡顿）
  this.startSimulation();
}
```

### 连接状态机

```
                    connect()
    ┌─────────────────────────────────────┐
    │                                     ▼
┌─────────┐    连接失败    ┌──────────┐  成功  ┌──────────┐
│disconnected│ ───────────▶ │connecting│ ─────▶ │ connected │
└─────────┘               └──────────┘        └──────────┘
    ▲                          │                    │
    │                          │ 连接断开            │ 断开
    │                          ▼                    │
    │                   scheduleReconnect()         │
    │                          │                    │
    │                          │ 重试耗尽           │
    │                          ▼                    │
    └───────────────────── │simulated │ ◀──────────┘
                           └──────────┘
```

### WebSocket URL 构建

```typescript
private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
  // 注意：实际使用的是 /ws/sensing，而非 WS_PATH 常量
  return `${proto}//${parsed.host}/ws/sensing`;
}
```

**协议选择逻辑**:
- HTTP → WS (ws://)
- HTTPS → WSS (wss://，加密传输)

---

## 关键代码路径与文件引用

### 引用关系图

```
websocket.ts
├── ws.service.ts (WebSocket 服务)
│   ├── MAX_RECONNECT_ATTEMPTS → 重连次数限制
│   ├── RECONNECT_DELAYS → 重连延迟计算
│   └── WS_PATH (仅导入但未实际使用)
└── SettingsScreen/index.tsx (设置页面)
    └── WS_PATH → 显示当前 WebSocket 路径
```

### 核心调用链路

**链路 1**: 连接断开 → 重连调度
```
ws.service.ts:onclose()
  → scheduleReconnect()
    → 检查 MAX_RECONNECT_ATTEMPTS
    → 从 RECONNECT_DELAYS 获取延迟
    → setTimeout() 调度下一次连接
```

**链路 2**: 重试耗尽 → 模拟模式
```
ws.service.ts:scheduleReconnect()
  → reconnectAttempt >= MAX_RECONNECT_ATTEMPTS (10)
    → handleStatusChange('simulated')
      → startSimulation()
        → 使用 SIMULATION_TICK_INTERVAL_MS 生成模拟数据
```

**链路 3**: 用户查看连接信息
```
SettingsScreen/index.tsx
  → 显示 WS_PATH 在 ABOUT 卡片中
    → 用于调试和用户确认连接端点
```

### 状态管理交互

**文件**: `ui/mobile/src/stores/poseStore.ts`

```typescript
export interface PoseState {
  connectionStatus: ConnectionStatus;  // 'disconnected' | 'connecting' | 'connected' | 'simulated'
  isSimulated: boolean;
  // ...
}
```

WebSocket 服务通过 `setConnectionStatus()` 更新全局状态，触发 UI 重渲染。

---

## 依赖与外部交互

### 内部依赖

| 文件 | 依赖类型 | 说明 |
|------|----------|------|
| `ws.service.ts` | 主要消费者 | 使用重连配置实现容错连接 |
| `SettingsScreen/index.tsx` | 信息展示 | 显示 WS_PATH 供用户参考 |
| `simulation.ts` | 降级依赖 | 重连耗尽后使用模拟数据 |
| `poseStore.ts` | 状态管理 | 存储和共享连接状态 |

### 外部依赖（后端服务）

| 端点 | 预期服务 | 协议 |
|------|----------|------|
| `/ws/sensing` | WiFi-DensePose 后端 WebSocket 服务 | WebSocket |

**注意**: 后端实际端点是 `/ws/sensing`，而非 `WS_PATH` 定义的 `/api/v1/stream/pose`。

### 类型定义关联

**文件**: `ui/mobile/src/types/sensing.ts`

```typescript
export type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';

export interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: 'simulated' | string;  // 标记数据来源
  // ...
}
```

---

## 风险、边界与改进建议

### 当前风险

#### 1. 路径常量与实际使用不一致 ⚠️ 严重
```typescript
// websocket.ts
export const WS_PATH = '/api/v1/stream/pose';

// ws.service.ts:buildWsUrl()
return `${proto}//${parsed.host}/ws/sensing`;  // 硬编码，不使用 WS_PATH
```

**风险**:
- 用户在设置页面看到的路径 (`/api/v1/stream/pose`) 与实际连接的路径 (`/ws/sensing`) 不一致
- 如果后端变更端点，需要修改两处
- 造成调试困惑

**建议修复**:
```typescript
// ws.service.ts
import { WS_PATH } from '@/constants/websocket';

private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' ? 'wss:' : 'ws:';
  return `${proto}//${parsed.host}${WS_PATH}`;  // 使用常量
}
```

#### 2. 重连延迟配置与模拟间隔耦合
当连接断开时，`scheduleReconnect()` 同时启动模拟数据：

```typescript
this.reconnectTimer = setTimeout(() => {
  this.connect(this.targetUrl);
}, delay);
this.startSimulation();  // 同时启动模拟
```

**风险**: 如果重连很快成功，模拟数据和真实数据可能冲突。

**建议**: 添加短暂延迟再启动模拟，或确保切换时清理数据。

#### 3. 缺乏网络状态检测
当前实现仅在 WebSocket 断开时触发重连，缺乏对网络可用性的主动检测。

**建议**: 添加网络状态监听：
```typescript
NetInfo.addEventListener(state => {
  if (state.isConnected && this.status === 'disconnected') {
    this.connect(this.targetUrl);
  }
});
```

#### 4. 重连次数不可配置
`MAX_RECONNECT_ATTEMPTS` 是编译时常量，无法根据用户偏好调整。

**建议**: 移至设置存储：
```typescript
// stores/settingsStore.ts
interface SettingsState {
  maxReconnectAttempts: number;
  reconnectDelayBase: number;
}
```

### 边界情况

#### 1. 应用后台/前台切换
当应用进入后台时，WebSocket 可能断开；返回前台时需要重新连接。

**当前处理**: 无特殊处理，依赖自动重连机制。

**潜在问题**: iOS/Android 对后台 WebSocket 支持不同，可能导致行为不一致。

#### 2. 网络类型切换 (WiFi ↔ 蜂窝)
网络切换时 WebSocket 连接会断开，需要重新建立。

**建议**: 添加网络类型变化监听，主动触发重连。

#### 3. 服务器重启场景
服务器重启后，WebSocket 连接断开，客户端需要：
1. 检测到断开（onclose 事件）
2. 按指数退避策略重连
3. 重试 10 次后进入模拟模式

**问题**: 如果服务器重启时间超过 2 分钟，客户端将永久停留在模拟模式。

**建议**: 添加"手动重试"按钮或定期探测机制。

### 改进建议

#### 1. 修复路径不一致
```typescript
// 方案 A: 统一使用 WS_PATH
// ws.service.ts
return `${proto}//${parsed.host}${WS_PATH}`;

// 方案 B: 分离 REST 和 WebSocket 路径
// constants/websocket.ts
export const WS_STREAM_PATH = '/ws/sensing';
export const WS_REST_PATH = '/api/v1/stream/pose';  // 如果 REST 端点需要
```

#### 2. 添加连接质量指标
```typescript
interface ConnectionMetrics {
  connectAttempts: number;
  lastConnectTime: number;
  averageLatency: number;
  reconnectCount: number;
}
```

#### 3. 智能重连策略
```typescript
// 根据网络类型调整策略
const RECONNECT_DELAYS_WIFI = [1000, 2000, 4000, 8000, 16000];
const RECONNECT_DELAYS_CELLULAR = [2000, 4000, 8000, 16000, 30000];
```

#### 4. 心跳机制
当前实现缺乏 WebSocket 心跳检测，无法及时发现"僵尸连接"。

```typescript
// 建议添加
private heartbeatInterval: NodeJS.Timeout | null = null;

private startHeartbeat() {
  this.heartbeatInterval = setInterval(() => {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify({ type: 'ping' }));
    }
  }, 30000);  // 30s 心跳
}
```

#### 5. 重连熔断机制
连续失败多次后，应暂停重连并提示用户检查网络或服务器地址。

```typescript
if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
  // 当前：自动切换到模拟模式
  // 建议：显示提示，让用户选择重试或继续模拟
  this.showReconnectExhaustedAlert();
}
```

---

## 附录：完整源码

```typescript
export const WS_PATH = '/api/v1/stream/pose';
export const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
export const MAX_RECONNECT_ATTEMPTS = 10;
```

### 使用示例

```typescript
// ws.service.ts 中的实际使用
import { MAX_RECONNECT_ATTEMPTS, RECONNECT_DELAYS, WS_PATH } from '@/constants/websocket';

class WsService {
  private scheduleReconnect(): void {
    if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
      this.handleStatusChange('simulated');
      this.startSimulation();
      return;
    }

    const delay = RECONNECT_DELAYS[
      Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)
    ];
    
    this.reconnectTimer = setTimeout(() => {
      this.connect(this.targetUrl);
    }, delay);
  }
}
```

```typescript
// SettingsScreen/index.tsx 中的展示使用
import { WS_PATH } from '@/constants/websocket';

<GlowCard title="ABOUT">
  <ThemedText preset="bodySm">WebSocket: {WS_PATH}</ThemedText>
</GlowCard>
```
