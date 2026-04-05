# websocket.service.js 深度研究文档

## 场景与职责

`WebSocketService` 是 WiFi-DensePose UI 的通用 WebSocket 管理服务，提供多连接管理、统一的心跳保活、自动重连和连接状态监控。它是所有 WebSocket 连接的基础设施层，被 `pose.service.js` 等多个服务依赖。

**核心职责：**
1. **多连接管理** - 同时管理多个 WebSocket 连接
2. **连接生命周期** - 建立、维护、断开连接
3. **自动重连** - 指数退避重连策略
4. **心跳保活** - 定期 ping/pong 检测连接健康
5. **状态监控** - 连接状态回调和统计信息
6. **消息路由** - 支持消息处理器注册

---

## 功能点目的

### 1. 多连接管理
- **目的**：支持同时连接多个 WebSocket 端点
- **实现**：
  - `connections` Map 存储连接信息
  - 每个连接有唯一 ID
  - 支持按 ID 或 URL 查找连接
- **价值**：姿态流、事件流、训练进度流可同时运行

### 2. 智能重连策略
- **目的**：网络中断后自动恢复
- **实现**：
  - 6 级指数退避：1s, 2s, 4s, 8s, 16s, 30s
  - 最大 10 次重试
  - 保留原始连接参数用于重连
- **价值**：提高系统可用性，减少人工干预

### 3. 统一心跳机制
- **目的**：检测"僵尸连接"
- **实现**：
  - 每 30 秒发送 ping
  - 跟踪 pong 响应
  - 计算连接延迟
- **价值**：及时发现连接问题，触发重连

### 4. 连接状态追踪
- **目的**：让调用方了解连接健康状况
- **实现**：
  - 状态回调注册
  - 连接统计（消息数、错误数、运行时间）
  - 连接状态：connecting, connected, error, closed
- **价值**：UI 可显示连接状态指示器

### 5. 后端自动适配
- **目的**：支持 Mock 服务器和真实后端切换
- **实现**：
  - 通过 `backendDetector` 检测后端可用性
  - 自动替换 URL 中的 host
- **价值**：开发环境和生产环境无缝切换

---

## 具体技术实现

### 关键流程

#### 1. 连接建立流程
```
connect(endpoint, params, handlers)
  ↓
检查是否使用 Mock 服务器
  ↓
构建 WebSocket URL
  ↓
检查是否已存在连接
  ↓
创建连接数据结构
  ↓
createWebSocketWithTimeout() - 带超时的连接
  ↓
setupEventHandlers() - 设置事件处理
  ↓
手动触发 onOpen（因 Promise 已 resolve）
  ↓
startHeartbeat() - 启动心跳
  ↓
返回 connectionId
```

#### 2. 带超时的连接建立
```javascript
async createWebSocketWithTimeout(url) {
  return new Promise((resolve, reject) => {
    const ws = new WebSocket(url);
    const timeout = setTimeout(() => {
      ws.close();
      reject(new Error(`Connection timeout after ${timeout}ms`));
    }, this.config.connectionTimeout);

    ws.onopen = () => {
      clearTimeout(timeout);
      resolve(ws);
    };

    ws.onerror = (error) => {
      clearTimeout(timeout);
      reject(new Error(`WebSocket connection failed`));
    };
  });
}
```

#### 3. 消息处理流程
```
setupEventHandlers() onmessage
  ↓
更新 lastActivity 和 messageCount
  ↓
解析 JSON
  ↓
handleMessage() - 系统消息处理
  ↓
调用注册的 messageHandlers
  ↓
调用 handlers.onMessage
```

#### 4. 重连调度流程
```
scheduleReconnect(url)
  ↓
获取当前重试次数
  ↓
计算退避延迟
  ↓
延迟后：
  - 增加重试计数
  - 提取原始 endpoint 和 params
  - 调用 connect() 重新连接
  ↓
如失败且未超限，再次调度
```

#### 5. 心跳流程
```
startHeartbeat(url)
  ↓
每 30 秒：
  - 检查连接状态
  - 发送 ping 消息
  - 记录 lastPing 时间

handlePong(url)
  ↓
计算延迟 = now - lastPing
  ↓
更新 lastActivity
```

### 数据结构

#### WebSocketService 实例状态
```javascript
{
  connections: Map<string, Connection>,  // URL -> 连接数据
  messageHandlers: Map<string, Function[]>,  // URL -> 处理器数组
  reconnectAttempts: Map<string, number>,    // URL -> 重试次数
  connectionStateCallbacks: Map<string, Function[]>,  // URL -> 回调数组
  logger: object,
  
  config: {
    heartbeatInterval: number,      // 30000 ms
    connectionTimeout: number,      // 10000 ms
    maxReconnectAttempts: number,   // 10
    reconnectDelays: number[],      // [1000, 2000, 4000, 8000, 16000, 30000]
    enableDebugLogging: boolean     // true
  }
}
```

#### 连接数据结构
```javascript
{
  id: string,                    // 唯一连接 ID
  ws: WebSocket,                 // WebSocket 实例
  url: string,                   // 连接 URL
  handlers: object,              // 事件处理器
  status: 'connecting' | 'connected' | 'error' | 'closed',
  lastPing: number | null,
  reconnectTimer: number | null,
  connectionTimer: number | null,
  heartbeatTimer: number | null,
  connectionStartTime: number,
  lastActivity: number,
  messageCount: number,
  errorCount: number
}
```

#### 心跳消息格式
```javascript
// 发送
{
  type: 'ping',
  timestamp: number,
  connectionId: string
}

// 接收
{
  type: 'pong'
}
```

### 配置常量
```javascript
{
  heartbeatInterval: 30000,      // 30 秒
  connectionTimeout: 10000,      // 10 秒
  maxReconnectAttempts: 10,
  reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000]
}
```

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/websocket.service.js`
- **类**: `WebSocketService`
- **单例导出**: `wsService`

### 依赖文件
| 文件路径 | 用途 |
|----------|------|
| `../config/api.config.js` | WebSocket URL 构建 |
| `../utils/backend-detector.js` | 后端可用性检测 |

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 6-22 | 初始化状态和配置 |
| `createLogger()` | 24-35 | 创建日志对象 |
| `connect()` | 37-115 | 建立连接 |
| `createWebSocketWithTimeout()` | 117-135 | 带超时的连接 |
| `setupEventHandlers()` | 137-236 | 设置事件处理器 |
| `handleMessage()` | 238-260 | 处理消息 |
| `send()` | 262-279 | 发送消息 |
| `sendCommand()` | 281-288 | 发送命令 |
| `onMessage()` | 290-312 | 注册消息处理器 |
| `disconnect()` | 314-342 | 断开连接 |
| `disconnectAll()` | 344-348 | 断开所有连接 |
| `startHeartbeat()` | 350-365 | 启动心跳 |
| `sendHeartbeat()` | 367-390 | 发送心跳 |
| `handlePong()` | 392-401 | 处理 pong |
| `shouldReconnect()` | 403-409 | 检查是否应重连 |
| `scheduleReconnect()` | 411-454 | 调度重连 |
| `notifyConnectionState()` | 456-468 | 通知状态变化 |
| `onConnectionStateChange()` | 470-490 | 注册状态回调 |
| `cleanupConnection()` | 513-521 | 清理连接 |
| `getConnectionStats()` | 554-572 | 获取连接统计 |
| `forceReconnect()` | 594-606 | 强制重连 |

### 调用方
- `pose.service.js` - 姿态数据流
- `training.service.js` - 训练进度流（独立实现，未使用此服务）
- `sensing.service.js` - 感知数据流（独立实现，未使用此服务）

---

## 依赖与外部交互

### 外部依赖

#### 1. API_CONFIG (api.config.js)
```javascript
{
  WS_PREFIX: 'ws://',
  WSS_PREFIX: 'wss://',
  // buildWsUrl(endpoint, params): string
}
```

#### 2. backendDetector (backend-detector.js)
```javascript
{
  shouldUseMockServer(): Promise<boolean>,
  getBaseUrl(): Promise<string>
}
```

### 浏览器 API
- `WebSocket` - WebSocket 连接
- `setTimeout/clearTimeout` - 定时器
- `setInterval/clearInterval` - 心跳定时器
- `Date.now()` - 时间戳
- `Math.random()` - ID 生成
- `JSON.parse/stringify` - 数据序列化
- `console.debug/info/warn/error` - 日志输出
- `URL` - URL 解析

### 后端交互
- **协议**: WebSocket
- **数据格式**: JSON
- **心跳**: 客户端发起 ping，服务端响应 pong

---

## 风险、边界与改进建议

### 已知风险

#### 1. 连接建立竞态条件
**风险**: `createWebSocketWithTimeout` 中的 `onopen` 和 `setupEventHandlers` 中的 `onopen` 可能冲突
```javascript
// 行 117-135
createWebSocketWithTimeout(url) {
  return new Promise((resolve, reject) => {
    const ws = new WebSocket(url);
    ws.onopen = () => { clearTimeout(timeout); resolve(ws); };  // 第一次设置
    // ...
  });
}

// 行 81-84
const ws = await this.createWebSocketWithTimeout(url);
// ...
this.setupEventHandlers(url, ws, handlers);  // 第二次设置 onopen

// 行 92-102 - 手动触发 onOpen
if (ws.readyState === WebSocket.OPEN) {
  // WebSocket 已打开，但新的 onopen 不会触发
  // 所以手动调用 handlers.onOpen
}
```
**影响**: 代码复杂，容易出错
**建议**: 重构连接建立流程，避免双重 onopen 设置

#### 2. 重连时参数提取可能失败
**风险**: 从 URL 提取参数进行重连可能不准确
```javascript
// 行 433-436
const urlObj = new URL(url);
const params = Object.fromEntries(urlObj.searchParams);
const endpoint = urlObj.pathname;
```
**影响**: 复杂参数（如嵌套对象）无法通过 URL 传递
**建议**: 保存原始参数对象

#### 3. 内存泄漏风险（消息处理器）
**风险**: 消息处理器可能未正确清理
```javascript
// 行 290-312
onMessage(connectionId, handler) {
  // ...
  this.messageHandlers.get(connection.url).push(handler);
  // ...
}
```
**影响**: 组件卸载后处理器仍存在
**建议**: 确保 disconnect 时清理所有处理器

#### 4. 日志级别不可配置
**风险**: 生产环境可能产生过多日志
```javascript
// 行 26-29
debug: (...args) => {
  if (this.config.enableDebugLogging) {
    console.debug('[WS-DEBUG]', new Date().toISOString(), ...args);
  }
}
```
**影响**: 高频数据流下日志量巨大
**建议**: 添加更细粒度的日志级别控制

#### 5. 无连接池限制
**风险**: 可创建无限数量的连接
```javascript
// 无最大连接数限制
```
**影响**: 资源耗尽，浏览器限制 WebSocket 数量
**建议**: 添加最大连接数限制

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 同一 URL 重复连接 | 警告并返回现有 ID | ✅ 合理 |
| 发送消息时连接已断开 | 抛出异常 | ✅ 合理 |
| 重连超过最大次数 | 清理连接，不再重试 | ✅ 合理 |
| 心跳发送失败 | 记录错误，不触发重连 | ⚠️ 应触发重连 |
| 组件卸载时未 disconnect | 连接保持，可能内存泄漏 | ❌ 需确保清理 |
| URL 参数包含特殊字符 | 依赖 URLSearchParams 编码 | ✅ 合理 |

### 改进建议

#### 1. 重构连接建立流程
```javascript
async connect(endpoint, params = {}, handlers = {}) {
  // ... URL 构建 ...
  
  // 创建连接数据结构
  const connectionId = this.generateId();
  const connectionData = {
    id: connectionId,
    url,
    handlers,
    status: 'connecting',
    // ... 其他字段
  };
  
  this.connections.set(url, connectionData);
  
  try {
    // 创建 WebSocket，但不在 Promise 中设置 onopen
    const ws = new WebSocket(url);
    connectionData.ws = ws;
    
    // 设置统一的处理器
    this._setupWebSocketHandlers(connectionData);
    
    // 等待连接建立（使用 Promise 包装）
    await this._waitForConnection(connectionData);
    
    return connectionId;
  } catch (error) {
    this.connections.delete(url);
    throw error;
  }
}

_setupWebSocketHandlers(connection) {
  const { ws, handlers } = connection;
  
  ws.onopen = (event) => {
    connection.status = 'connected';
    this.reconnectAttempts.set(connection.url, 0);
    this.startHeartbeat(connection.url);
    
    if (handlers.onOpen) {
      try { handlers.onOpen(event); } 
      catch (e) { this.logger.error('onOpen error', e); }
    }
  };
  
  // ... 其他处理器
}

_waitForConnection(connection) {
  return new Promise((resolve, reject) => {
    const timeout = setTimeout(() => {
      reject(new Error('Connection timeout'));
    }, this.config.connectionTimeout);
    
    const checkConnection = () => {
      if (connection.status === 'connected') {
        clearTimeout(timeout);
        resolve();
      } else if (connection.status === 'error') {
        clearTimeout(timeout);
        reject(new Error('Connection failed'));
      } else {
        setTimeout(checkConnection, 100);
      }
    };
    
    checkConnection();
  });
}
```

#### 2. 保存原始连接参数
```javascript
async connect(endpoint, params = {}, handlers = {}) {
  // ...
  
  const connectionData = {
    id: connectionId,
    url,
    endpoint,        // 保存原始 endpoint
    params,          // 保存原始 params
    handlers,
    // ...
  };
  
  // ...
}

scheduleReconnect(url) {
  const connection = this.connections.get(url);
  if (!connection) return;
  
  // 使用保存的原始参数
  const { endpoint, params, handlers } = connection;
  
  connection.reconnectTimer = setTimeout(async () => {
    this.reconnectAttempts.set(url, attempts + 1);
    
    try {
      await this.connect(endpoint, params, handlers);
    } catch (error) {
      // ...
    }
  }, delay);
}
```

#### 3. 添加连接池限制
```javascript
constructor() {
  // ...
  this.config.maxConnections = 10;
}

async connect(endpoint, params = {}, handlers = {}) {
  if (this.connections.size >= this.config.maxConnections) {
    throw new Error(`Max connections (${this.config.maxConnections}) reached`);
  }
  
  // ...
}
```

#### 4. 心跳失败触发重连
```javascript
sendHeartbeat(url) {
  const connection = this.connections.get(url);
  if (!connection || connection.status !== 'connected') return;
  
  try {
    connection.lastPing = Date.now();
    connection.ws.send(JSON.stringify({
      type: 'ping',
      timestamp: connection.lastPing,
      connectionId: connection.id
    }));
    
    // 设置 pong 超时
    setTimeout(() => {
      if (connection.lastPing && !this._receivedPongSince(connection, connection.lastPing)) {
        this.logger.warn('Heartbeat timeout, closing connection');
        connection.ws.close();
      }
    }, this.config.heartbeatInterval * 2);
    
  } catch (error) {
    this.logger.error('Failed to send heartbeat', error);
    // 发送失败可能表示连接已断开
    connection.ws.close();
  }
}

_receivedPongSince(connection, pingTime) {
  // 检查是否收到过 pingTime 之后的 pong
  return connection.lastActivity > pingTime;
}
```

#### 5. 更细粒度的日志控制
```javascript
constructor() {
  // ...
  this.config.logLevel = 'info';  // 'debug', 'info', 'warn', 'error', 'silent'
}

createLogger() {
  const levels = { debug: 0, info: 1, warn: 2, error: 3, silent: 4 };
  const currentLevel = levels[this.config.logLevel] || 1;
  
  return {
    debug: (...args) => {
      if (currentLevel <= 0) console.debug('[WS-DEBUG]', ...args);
    },
    info: (...args) => {
      if (currentLevel <= 1) console.info('[WS-INFO]', ...args);
    },
    warn: (...args) => {
      if (currentLevel <= 2) console.warn('[WS-WARN]', ...args);
    },
    error: (...args) => {
      if (currentLevel <= 3) console.error('[WS-ERROR]', ...args);
    }
  };
}
```

#### 6. 添加连接健康评分
```javascript
getConnectionHealth(connectionId) {
  const stats = this.getConnectionStats(connectionId);
  if (!stats) return null;
  
  // 基于错误率评分
  const errorRate = stats.messageCount > 0 
    ? stats.errorCount / stats.messageCount 
    : 0;
  
  // 基于活跃度评分
  const inactiveTime = Date.now() - stats.lastActivity;
  const isStale = inactiveTime > this.config.heartbeatInterval * 3;
  
  let health = 'healthy';
  if (errorRate > 0.1 || isStale) health = 'degraded';
  if (errorRate > 0.5 || inactiveTime > 60000) health = 'unhealthy';
  
  return {
    status: health,
    errorRate,
    inactiveTime,
    uptime: stats.uptime
  };
}
```

### 测试覆盖
- **单元测试**: `ui/tests/test-runner.js` 包含基础测试
- **测试范围**: 方法存在性、ID 生成、连接状态管理
- **缺失测试**: 
  - 重连逻辑
  - 心跳机制
  - 消息路由
  - 多连接场景
  - 错误处理

### 性能考虑
- **连接数**: 建议最多 5-10 个并发连接
- **心跳频率**: 30 秒平衡及时性和开销
- **消息处理**: 同步处理，大量消息可能阻塞
- **内存**: 连接数据、处理器、回调占用内存
