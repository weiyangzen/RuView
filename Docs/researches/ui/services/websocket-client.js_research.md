# websocket-client.js 深度研究文档

## 场景与职责

`WebSocketClient` 是 WiFi-DensePose UI 的专用 WebSocket 客户端，专门为 Three.js 可视化场景设计。它提供与 `ws://localhost:8000/ws/pose` 的实时连接，管理姿态数据流的状态、重连和心跳机制。

**核心职责：**
1. **WebSocket 连接管理** - 建立和维护与姿态数据服务器的连接
2. **自动重连机制** - 指数退避重连策略
3. **心跳保活** - 定期 ping/pong 检测连接健康
4. **数据质量检测** - 区分真实数据和模拟数据
5. **性能指标** - 追踪消息计数、延迟、字节数等

---

## 功能点目的

### 1. 可视化专用优化
- **目的**：为 Three.js 场景提供低延迟姿态数据
- **实现**：
  - 专用连接 `ws://localhost:8000/ws/pose`
  - 二进制数据支持（`binaryType = 'arraybuffer'`）
  - 实时状态回调
- **价值**：3D 渲染的流畅性和实时性

### 2. 智能重连策略
- **目的**：网络不稳定时自动恢复连接
- **实现**：
  - 7 级退避：500ms, 1s, 2s, 4s, 8s, 15s, 30s
  - 最大 15 次重试
  - 可配置 `autoReconnect`
- **价值**：用户体验连续性，减少手动干预

### 3. 连接保活机制
- **目的**：检测并处理"僵尸连接"
- **实现**：
  - 每 25 秒发送 ping
  - 跟踪 lastPong 时间
  - 连接超时检测（8 秒）
- **价值**：及时发现连接问题，触发重连

### 4. 数据质量标记
- **目的**：让可视化知道数据来源
- **实现**：
  - 检测 `metadata.mock_data` 和 `metadata.source`
  - `isRealData` 属性
- **价值**：UI 可显示数据来源指示器

---

## 具体技术实现

### 关键流程

#### 1. 连接建立流程
```
connect()
  ↓
检查状态（避免重复连接）
  ↓
设置状态为 'connecting'
  ↓
创建 WebSocket
  ↓
设置 binaryType = 'arraybuffer'
  ↓
绑定事件处理器
  ↓
设置连接超时（8 秒）
```

#### 2. 消息处理流程
```
_handleMessage(event)
  ↓
更新消息计数和时间戳
  ↓
累加字节数
  ↓
解析 JSON（如果是文本）
  ↓
处理 pong 消息
  ↓
处理 connection_established
  ↓
检测 isRealData
  ↓
计算延迟
  ↓
调用 onMessage 回调
```

#### 3. 重连调度流程
```
_scheduleReconnect()
  ↓
检查 autoReconnect
  ↓
检查重试次数
  ↓
计算退避延迟
  ↓
延迟后调用 connect()
```

#### 4. 断开连接流程
```
disconnect()
  ↓
禁用 autoReconnect
  ↓
清除所有定时器
  ↓
移除 onclose 处理器（防止重连）
  ↓
关闭 WebSocket
  ↓
设置状态为 'disconnected'
```

### 数据结构

#### WebSocketClient 实例状态
```javascript
{
  url: string,                         // WebSocket URL
  ws: WebSocket | null,
  state: 'disconnected' | 'connecting' | 'connected' | 'error',
  isRealData: boolean,
  
  // 重连配置
  reconnectAttempts: number,
  maxReconnectAttempts: number,        // 15
  reconnectDelays: number[],           // [500, 1000, 2000, 4000, 8000, 15000, 30000]
  reconnectTimer: number | null,
  autoReconnect: boolean,
  
  // 心跳配置
  heartbeatInterval: number | null,
  heartbeatFrequency: number,          // 25000 ms
  lastPong: number,
  
  // 性能指标
  metrics: {
    messageCount: number,
    errorCount: number,
    connectTime: number | null,
    lastMessageTime: number | null,
    latency: number,
    bytesReceived: number
  },
  
  // 回调函数
  _onMessage: Function,
  _onStateChange: Function,
  _onError: Function
}
```

#### 配置选项
```javascript
{
  url?: string,                        // 默认: 'ws://localhost:8000/ws/pose'
  maxReconnectAttempts?: number,       // 默认: 15
  heartbeatFrequency?: number,         // 默认: 25000 (ms)
  autoReconnect?: boolean,             // 默认: true
  onMessage?: Function,
  onStateChange?: Function,
  onError?: Function
}
```

### 状态机
```
                    connect()
    ┌─────────────────────────────────────────┐
    │                                         ▼
disconnected ◄──────┬─────────────────────► connecting
    ▲               │ onClose (clean)          │
    │               │                          │ onOpen
    │               │                          ▼
    │               └─────────────────────► connected
    │                                         │
    │               onError                   │ send ping
    │               ┌─────────────────────────┤
    │               │                         │
    ▼               ▼                         │
 error ◄─────────────────────────────────────┘
    │
    │ autoReconnect && attempts < max
    └────────────────────────────────────────►
```

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/websocket-client.js`
- **类**: `WebSocketClient`
- **无单例导出** - 由调用方实例化

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 4-37 | 初始化状态和配置 |
| `connect()` | 39-74 | 建立连接 |
| `disconnect()` | 76-91 | 断开连接 |
| `send()` | 93-103 | 发送消息 |
| `_handleOpen()` | 105-117 | 连接成功处理 |
| `_handleMessage()` | 119-166 | 消息处理 |
| `_handleError()` | 168-172 | 错误处理 |
| `_handleClose()` | 174-188 | 关闭处理 |
| `_setState()` | 190-195 | 状态更新 |
| `_startHeartbeat()` | 197-204 | 启动心跳 |
| `_stopHeartbeat()` | 206-211 | 停止心跳 |
| `_scheduleReconnect()` | 213-230 | 调度重连 |
| `_clearTimers()` | 232-236 | 清理定时器 |
| `getMetrics()` | 238-246 | 获取指标 |
| `isConnected()` | 248-250 | 连接状态检查 |
| `dispose()` | 252-257 | 清理资源 |

### 调用方
- `scene.js` - 3D 场景 WebSocket 连接
- `body-model.js` - 人体模型数据更新
- `PoseDetectionCanvas.js` - 姿态检测画布

---

## 依赖与外部交互

### 外部依赖
- **无直接服务依赖** - 独立 WebSocket 实现

### 浏览器 API
- `WebSocket` - WebSocket 连接
- `setTimeout/clearTimeout` - 定时器
- `setInterval/clearInterval` - 心跳定时器
- `Date.now()` - 时间戳
- `JSON.parse/stringify` - 数据序列化
- `console.log/warn/error` - 日志输出

### 后端交互
| 类型 | 端点 | 说明 |
|------|------|------|
| WebSocket | `ws://localhost:8000/ws/pose` | 姿态数据流 |

### 消息协议
```javascript
// 客户端发送
{ type: 'ping', timestamp: number }
{ type: 'get_status', timestamp: number }

// 服务器响应
{ type: 'pong', timestamp: number }
{ type: 'connection_established', payload: object }
{ type: 'pose_data', data: object, timestamp: string, metadata: object }
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 硬编码默认 URL
**风险**: 默认 URL `ws://localhost:8000/ws/pose` 可能不适用于所有部署场景
```javascript
// 行 6
this.url = options.url || 'ws://localhost:8000/ws/pose';
```
**影响**: Docker、远程部署或不同端口配置时需要显式传入 URL
**建议**: 支持从环境变量或配置文件读取

#### 2. 心跳机制单向
**风险**: 只发送 ping，不检查 pong 是否按时返回
```javascript
// 行 197-204
_startHeartbeat() {
  this.heartbeatInterval = setInterval(() => {
    if (this.ws && this.ws.readyState === WebSocket.OPEN) {
      this.send({ type: 'ping', timestamp: Date.now() });
    }
  }, this.heartbeatFrequency);
}
```
**影响**: 网络单向中断时无法及时检测
**建议**: 添加 pong 超时检测

#### 3. 重连次数无持久化
**风险**: 页面刷新后重连计数重置
```javascript
// reconnectAttempts 是实例属性，页面刷新后归零
```
**影响**: 长期网络问题可能导致无限重连循环
**建议**: 使用 sessionStorage 持久化重连计数

#### 4. 消息解析异常处理简单
**风险**: 二进制消息处理可能不完整
```javascript
// 行 127
const data = typeof event.data === 'string' ? JSON.parse(event.data) : event.data;
```
**影响**: ArrayBuffer 数据直接传递，可能不符合上层期望
**建议**: 添加二进制数据解析逻辑

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 连接时网络断开 | 超时后触发重连 | ✅ 合理 |
| 连接后立即断开 | 触发重连 | ✅ 合理 |
| 发送消息时连接断开 | 警告日志，返回 false | ✅ 合理 |
| 收到非 JSON 文本 | 作为原始数据传递 | ⚠️ 应尝试解析 |
| 收到二进制数据 | 直接传递 ArrayBuffer | ⚠️ 应解析处理 |
| 回调函数抛出异常 | 未捕获，可能导致问题 | ❌ 应添加 try-catch |
| 页面隐藏（切后台） | 连接保持 | ✅ 合理 |

### 改进建议

#### 1. 添加 pong 超时检测
```javascript
constructor(options = {}) {
  // ... 现有代码 ...
  this._pongTimeout = options.pongTimeout || 35000;  // 35 秒
  this._pongTimer = null;
}

_startHeartbeat() {
  this._stopHeartbeat();
  
  this.heartbeatInterval = setInterval(() => {
    if (this.ws && this.ws.readyState === WebSocket.OPEN) {
      this.send({ type: 'ping', timestamp: Date.now() });
      
      // 设置 pong 超时
      this._pongTimer = setTimeout(() => {
        console.warn('[WS-VIZ] Pong timeout, forcing reconnect');
        this.ws.close();
      }, this._pongTimeout);
    }
  }, this.heartbeatFrequency);
}

_handleMessage(event) {
  // ... 现有代码 ...
  
  if (data.type === 'pong') {
    this.lastPong = Date.now();
    clearTimeout(this._pongTimer);  // 清除超时
    // ...
    return;
  }
  
  // ...
}

_stopHeartbeat() {
  if (this.heartbeatInterval) {
    clearInterval(this.heartbeatInterval);
    this.heartbeatInterval = null;
  }
  if (this._pongTimer) {
    clearTimeout(this._pongTimer);
    this._pongTimer = null;
  }
}
```

#### 2. 添加二进制数据解析
```javascript
_handleMessage(event) {
  this.metrics.messageCount++;
  this.metrics.lastMessageTime = Date.now();
  
  const rawSize = typeof event.data === 'string' ? event.data.length : event.data.byteLength;
  this.metrics.bytesReceived += rawSize;
  
  try {
    let data;
    
    if (typeof event.data === 'string') {
      data = JSON.parse(event.data);
    } else if (event.data instanceof ArrayBuffer) {
      // 尝试解析二进制数据（如 MessagePack 或自定义格式）
      data = this._parseBinaryData(event.data);
    } else {
      data = event.data;
    }
    
    // ... 现有处理逻辑 ...
  } catch (err) {
    // ...
  }
}

_parseBinaryData(buffer) {
  // 假设数据格式：| type (1 byte) | length (4 bytes) | payload (length bytes) |
  const view = new DataView(buffer);
  const type = view.getUint8(0);
  const length = view.getUint32(1, true);  // little-endian
  
  // 根据类型解析
  switch (type) {
    case 0x01:  // pose data
      return this._parsePoseBinary(view, 5, length);
    default:
      throw new Error(`Unknown binary message type: ${type}`);
  }
}
```

#### 3. 回调异常隔离
```javascript
_setState(newState) {
  if (this.state === newState) return;
  const oldState = this.state;
  this.state = newState;
  
  try {
    this._onStateChange(newState, oldState);
  } catch (error) {
    console.error('[WS-VIZ] Error in state change callback:', error);
  }
}

_handleMessage(event) {
  // ... 解析逻辑 ...
  
  try {
    this._onMessage(data);
  } catch (error) {
    console.error('[WS-VIZ] Error in message callback:', error);
  }
}
```

#### 4. 持久化重连计数
```javascript
_getReconnectAttempts() {
  try {
    const stored = sessionStorage.getItem('ws_client_reconnect_attempts');
    return stored ? parseInt(stored, 10) : 0;
  } catch {
    return 0;
  }
}

_setReconnectAttempts(attempts) {
  try {
    sessionStorage.setItem('ws_client_reconnect_attempts', attempts.toString());
  } catch {
    // 忽略存储错误
  }
}

_scheduleReconnect() {
  const attempts = this._getReconnectAttempts();
  
  if (attempts >= this.maxReconnectAttempts) {
    // ...
    return;
  }
  
  this._setReconnectAttempts(attempts + 1);
  // ...
}

_handleOpen() {
  this._setReconnectAttempts(0);  // 重置计数
  // ...
}
```

#### 5. 添加连接质量评分
```javascript
getConnectionQuality() {
  const metrics = this.getMetrics();
  
  if (!this.isConnected()) {
    return { score: 0, label: 'disconnected' };
  }
  
  // 基于延迟评分
  let latencyScore = 100;
  if (metrics.latency > 100) latencyScore = 80;
  if (metrics.latency > 300) latencyScore = 50;
  if (metrics.latency > 1000) latencyScore = 20;
  
  // 基于错误率评分
  const errorRate = metrics.messageCount > 0 
    ? metrics.errorCount / metrics.messageCount 
    : 0;
  let errorScore = 100 - (errorRate * 100);
  
  // 综合评分
  const score = (latencyScore + errorScore) / 2;
  
  let label = 'excellent';
  if (score < 80) label = 'good';
  if (score < 60) label = 'fair';
  if (score < 40) label = 'poor';
  
  return { score, label, latency: metrics.latency, errorRate };
}
```

### 测试覆盖
- **单元测试**: 无直接测试
- **建议测试**: 
  - 连接/断开流程
  - 重连逻辑
  - 心跳机制
  - 消息处理
  - 状态转换

### 性能考虑
- **消息频率**: 30fps 姿态数据需要高效处理
- **内存使用**: 无消息缓存，实时处理
- **重连退避**: 避免服务器过载
- **心跳间隔**: 25 秒平衡及时性和开销
