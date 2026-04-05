# websocket-client.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`websocket-client.js` 是 WiFi-DensePose UI 的专用 WebSocket 客户端，专门为 Three.js 可视化组件设计。它提供与后端姿态数据流的直接连接，支持自动重连、心跳检测和性能指标收集。

### 1.2 核心职责
- **WebSocket 连接管理**: 建立和维护与姿态数据流的连接
- **自动重连**: 指数退避重连策略，最多 15 次尝试
- **心跳检测**: 定期发送 ping 消息检测连接健康
- **数据解析**: 解析 WebSocket 消息，检测真实/模拟数据
- **性能指标**: 收集消息计数、延迟、字节数等指标
- **状态管理**: 维护连接状态机（disconnected/connecting/connected/error）

### 1.3 使用场景
- Three.js 可视化组件的实时数据接收
- 需要独立 WebSocket 连接的场景（不共享 wsService）
- 需要详细性能指标的场景
- 需要自定义重连策略的场景

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `connect()` | 建立 WebSocket 连接 |
| `disconnect()` | 断开连接，清理资源 |
| `send(data)` | 发送消息到服务器 |
| `getMetrics()` | 获取连接性能指标 |
| `isConnected()` | 检查连接状态 |
| `dispose()` | 完全清理资源 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 连接建立流程
```
1. 调用 connect()
2. 检查状态，避免重复连接
3. 设置状态为 'connecting'
4. 创建 WebSocket 实例
5. 设置 binaryType 为 'arraybuffer'
6. 绑定事件处理器（onopen, onmessage, onerror, onclose）
7. 设置连接超时（8 秒）
8. onopen: 清除超时，重置重连计数，启动心跳
9. 发送初始状态请求
```

#### 消息处理流程
```
1. 接收 onmessage 事件
2. 更新指标（消息计数、字节数、最后消息时间）
3. 解析 JSON 数据
4. 处理特殊消息类型：
   - pong: 更新 lastPong，计算延迟
   - connection_established: 日志记录
5. 检测真实/模拟数据（通过 metadata.mock_data）
6. 计算消息延迟（通过 timestamp 字段）
7. 调用 _onMessage 回调
```

#### 重连策略
```
1. onclose 触发（非主动断开）
2. 检查 autoReconnect 标志
3. 检查重连次数是否超过 maxReconnectAttempts (15)
4. 超过限制 → 设置状态为 'error'
5. 未超过 → 计算退避延迟（500ms, 1s, 2s, 4s, 8s, 15s, 30s）
6. 延迟后调用 connect()
```

#### 心跳机制
```
1. 连接成功后启动
2. 每 25 秒发送一次 ping 消息（含时间戳）
3. 收到 pong 时计算往返延迟
4. 可用于检测连接健康
```

### 3.2 数据结构

#### 构造函数选项
```javascript
{
  url?: string,                    // WebSocket URL，默认 ws://localhost:8000/ws/pose
  maxReconnectAttempts?: number,   // 最大重连次数，默认 15
  reconnectDelays?: number[],      // 退避延迟数组
  autoReconnect?: boolean,         // 是否自动重连，默认 true
  heartbeatFrequency?: number,     // 心跳间隔(ms)，默认 25000
  onMessage?: Function,            // 消息回调
  onStateChange?: Function,        // 状态变更回调
  onError?: Function               // 错误回调
}
```

#### 性能指标
```javascript
{
  messageCount: number,      // 接收消息总数
  errorCount: number,        // 错误计数
  connectTime: number,       // 连接时间戳
  lastMessageTime: number,   // 最后消息时间戳
  latency: number,           // 当前延迟(ms)
  bytesReceived: number      // 接收字节总数
}
```

#### 连接状态
```javascript
'disconnected' | 'connecting' | 'connected' | 'error'
```

### 3.3 配置常量

```javascript
{
  url: 'ws://localhost:8000/ws/pose',
  maxReconnectAttempts: 15,
  reconnectDelays: [500, 1000, 2000, 4000, 8000, 15000, 30000],
  autoReconnect: true,
  heartbeatFrequency: 25000
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/websocket-client.js`

### 4.2 被调用方
```
PoseDetectionCanvas.js  → new WebSocketClient(options)
LiveDemoTab.js          → WebSocketClient (可能使用)
```

### 4.3 关键代码片段

#### 连接超时处理（行 59-66）
```javascript
// Connection timeout
this._connectTimeout = setTimeout(() => {
  if (this.state === 'connecting') {
    console.warn('[WS-VIZ] Connection timeout');
    this.ws.close();
    this._setState('error');
    this._scheduleReconnect();
  }
}, 8000);
```

#### 消息处理（行 119-166）
```javascript
_handleMessage(event) {
  this.metrics.messageCount++;
  this.metrics.lastMessageTime = Date.now();

  const rawSize = typeof event.data === 'string' ? event.data.length : event.data.byteLength;
  this.metrics.bytesReceived += rawSize;

  try {
    const data = typeof event.data === 'string' ? JSON.parse(event.data) : event.data;

    // Handle pong
    if (data.type === 'pong') {
      this.lastPong = Date.now();
      if (data.timestamp) {
        this.metrics.latency = Date.now() - data.timestamp;
      }
      return;
    }

    // Detect real vs mock data from metadata
    if (data.data && data.data.metadata) {
      this.isRealData = data.data.metadata.mock_data === false && data.data.metadata.source !== 'mock';
    } else if (data.metadata) {
      this.isRealData = data.metadata.mock_data === false;
    }

    // Calculate latency from message timestamp
    if (data.timestamp) {
      const msgTime = new Date(data.timestamp).getTime();
      if (!isNaN(msgTime)) {
        this.metrics.latency = Date.now() - msgTime;
      }
    }

    // Forward to callback
    this._onMessage(data);

  } catch (err) {
    this.metrics.errorCount++;
    console.error('[WS-VIZ] Failed to parse message:', err);
  }
}
```

#### 心跳实现（行 197-211）
```javascript
_startHeartbeat() {
  this._stopHeartbeat();
  this.heartbeatInterval = setInterval(() => {
    if (this.ws && this.ws.readyState === WebSocket.OPEN) {
      this.send({ type: 'ping', timestamp: Date.now() });
    }
  }, this.heartbeatFrequency);
}

_stopHeartbeat() {
  if (this.heartbeatInterval) {
    clearInterval(this.heartbeatInterval);
    this.heartbeatInterval = null;
  }
}
```

#### 重连调度（行 213-230）
```javascript
_scheduleReconnect() {
  if (!this.autoReconnect) return;
  if (this.reconnectAttempts >= this.maxReconnectAttempts) {
    console.error('[WS-VIZ] Max reconnect attempts reached');
    this._setState('error');
    return;
  }

  const delayIdx = Math.min(this.reconnectAttempts, this.reconnectDelays.length - 1);
  const delay = this.reconnectDelays[delayIdx];
  this.reconnectAttempts++;

  console.log(`[WS-VIZ] Reconnecting in ${delay}ms (attempt ${this.reconnectAttempts}/${this.maxReconnectAttempts})`);

  this.reconnectTimer = setTimeout(() => {
    this.connect();
  }, delay);
}
```

#### 指标计算（行 238-246）
```javascript
getMetrics() {
  return {
    ...this.metrics,
    state: this.state,
    isRealData: this.isRealData,
    reconnectAttempts: this.reconnectAttempts,
    uptime: this.metrics.connectTime ? (Date.now() - this.metrics.connectTime) / 1000 : 0
  };
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
- **无 ES6 导入**: 纯独立模块，无外部依赖

### 5.2 浏览器 API
- `WebSocket`: WebSocket 连接
- `setTimeout/clearTimeout`: 定时器管理
- `setInterval/clearInterval`: 心跳定时器
- `Date.now()`: 时间戳
- `JSON.parse/stringify`: 数据序列化
- `performance.now()`: 高精度时间（可选）

### 5.3 后端交互

#### WebSocket 服务器
- **默认地址**: `ws://localhost:8000/ws/pose`
- **协议**: JSON
- **消息类型**: 
  - `ping/pong`: 心跳
  - `get_status`: 状态请求
  - `pose_data`: 姿态数据

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 二进制数据解析
- **问题**: 行 51 设置 `binaryType = 'arraybuffer'`，但 `_handleMessage` 主要处理字符串
- **影响**: 如果服务器发送二进制数据，解析可能失败
- **建议**: 添加二进制数据处理分支

#### 风险 2: 心跳无超时检测
- **问题**: 只发送 ping，不检测 pong 超时
- **影响**: 半开连接无法及时发现
- **建议**: 添加 pong 超时检测，超时后强制重连

#### 风险 3: 重连延迟数组越界
- **问题**: 行 222 使用 `Math.min` 防止越界，但代码分散
- **影响**: 维护困难
- **建议**: 封装为独立方法

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| 连接时调用 connect() | 警告日志，忽略 | ✅ 合理 |
| 断开时调用 disconnect() | 正常处理 | ✅ 合理 |
| 无效 JSON 消息 | 增加 errorCount，忽略 | ✅ 合理 |
| 无效时间戳 | 延迟计算跳过 | ✅ 合理 |
| 网络瞬间中断 | 重连 | ✅ 合理 |

### 6.3 改进建议

#### 建议 1: 添加 pong 超时检测
```javascript
_startHeartbeat() {
  // ... 现有代码
  this._pongTimeout = setInterval(() => {
    if (Date.now() - this.lastPong > this.heartbeatFrequency * 2) {
      console.warn('[WS-VIZ] Pong timeout, forcing reconnect');
      this.ws.close();
    }
  }, this.heartbeatFrequency);
}
```

#### 建议 2: 添加连接质量评分
```javascript
calculateConnectionQuality() {
  const { messageCount, errorCount, latency } = this.metrics;
  const errorRate = errorCount / Math.max(messageCount, 1);
  const latencyScore = Math.max(0, 1 - latency / 1000);
  return {
    score: (1 - errorRate) * 0.5 + latencyScore * 0.5,
    errorRate,
    latencyScore
  };
}
```

#### 建议 3: 添加消息队列
```javascript
// 连接断开时缓存消息，恢复后发送
this._messageQueue = [];

send(data) {
  if (!this.ws || this.ws.readyState !== WebSocket.OPEN) {
    this._messageQueue.push(data);
    return false;
  }
  // ... 发送逻辑
}

_handleOpen() {
  // ... 现有代码
  // 发送队列中的消息
  while (this._messageQueue.length > 0) {
    this.send(this._messageQueue.shift());
  }
}
```

#### 建议 4: 添加连接统计持久化
```javascript
// 持久化连接统计到 localStorage
_persistStats() {
  const stats = {
    totalMessages: this.metrics.messageCount,
    totalErrors: this.metrics.errorCount,
    totalUptime: this.metrics.connectTime ? Date.now() - this.metrics.connectTime : 0,
    timestamp: Date.now()
  };
  localStorage.setItem('ws_client_stats', JSON.stringify(stats));
}
```

### 6.4 测试覆盖
- **当前**: 无直接单元测试
- **建议**: 添加 Mock WebSocket 测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加性能指标收集 | - |
| 2024 | 添加心跳机制 | - |

---

## 8. 相关文档

- [websocket.service.js 研究](./websocket.service.js_research.md)
- [pose.service.js 研究](./pose.service.js_research.md)
- [PoseDetectionCanvas.js 研究](../components/PoseDetectionCanvas.js_research.md)
