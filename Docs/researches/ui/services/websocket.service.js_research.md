# websocket.service.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`websocket.service.js` 是 WiFi-DensePose UI 的通用 WebSocket 服务管理器，提供多连接管理、统一心跳机制、自动重连和连接状态监控。它是所有 WebSocket 连接的中心化管理组件。

### 1.2 核心职责
- **多连接管理**: 同时管理多个 WebSocket 连接
- **连接生命周期**: 建立、维护、断开、清理连接
- **自动重连**: 指数退避重连策略，最多 10 次尝试
- **心跳机制**: 定期 ping/pong 检测连接健康
- **消息路由**: 支持多处理器注册和消息分发
- **状态监控**: 提供详细的连接状态和性能指标
- **调试支持**: 可切换的详细日志记录

### 1.3 使用场景
- 需要多个独立 WebSocket 连接的复杂应用
- 需要统一心跳和重连策略的场景
- 需要详细连接监控和调试的场景
- pose.service.js 等服务的底层 WebSocket 支持

---

## 2. 功能点目的

### 2.1 连接管理

| 方法 | 目的 |
|------|------|
| `connect(endpoint, params, handlers)` | 建立新的 WebSocket 连接 |
| `disconnect(connectionId)` | 断开指定连接 |
| `disconnectAll()` | 断开所有连接 |
| `send(connectionId, message)` | 发送消息到指定连接 |
| `sendCommand(connectionId, command, payload)` | 发送命令消息 |

### 2.2 消息处理

| 方法 | 目的 |
|------|------|
| `onMessage(connectionId, handler)` | 注册消息处理器 |
| `handleMessage(url, data)` | 内部消息分发 |

### 2.3 状态监控

| 方法 | 目的 |
|------|------|
| `onConnectionStateChange(connectionId, callback)` | 订阅连接状态变更 |
| `getConnectionStatus(connectionId)` | 获取连接状态 |
| `getActiveConnections()` | 获取所有活跃连接 |
| `getConnectionStats(connectionId)` | 获取连接统计 |
| `getAllConnectionStats()` | 获取所有连接统计 |

### 2.4 调试工具

| 方法 | 目的 |
|------|------|
| `enableDebugLogging()` | 启用调试日志 |
| `disableDebugLogging()` | 禁用调试日志 |
| `forceReconnect(connectionId)` | 强制重新连接（测试用） |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 连接建立流程
```
1. 调用 connect(endpoint, params, handlers)
2. 检查 backendDetector 决定是否使用 Mock 服务器
3. 构建完整 WebSocket URL
4. 检查是否已存在相同 URL 的连接
5. 生成唯一 connectionId
6. 创建连接数据结构
7. 调用 createWebSocketWithTimeout() 创建连接（10秒超时）
8. 设置事件处理器
9. 如果连接已打开，手动触发 onOpen 逻辑
10. 启动心跳定时器
11. 返回 connectionId
```

#### 带超时的连接创建
```
1. 创建 WebSocket 实例
2. 设置超时定时器（10秒）
3. onopen: 清除超时，resolve Promise
4. onerror: 清除超时，reject Promise
```

#### 消息处理流程
```
1. 接收 onmessage 事件
2. 更新连接活动时间和消息计数
3. 解析 JSON 数据
4. 调用 handleMessage() 处理系统消息
5. 调用所有注册的 onMessage 处理器
```

#### 心跳机制
```
1. 连接成功后启动心跳定时器（30秒间隔）
2. 发送 ping 消息（含时间戳和 connectionId）
3. 收到 pong 时计算延迟
4. 更新最后活动时间
```

#### 自动重连流程
```
1. onclose 触发（非正常关闭）
2. 检查是否应该重连（未超过最大尝试次数）
3. 计算退避延迟（1s, 2s, 4s, 8s, 16s, 30s）
4. 设置重连定时器
5. 定时器触发时增加尝试计数
6. 重新调用 connect() 建立连接
7. 重连失败且未超限则继续重试
```

### 3.2 数据结构

#### WebSocketService 配置
```javascript
{
  heartbeatInterval: 30000,      // 心跳间隔(ms)
  connectionTimeout: 10000,      // 连接超时(ms)
  maxReconnectAttempts: 10,      // 最大重连次数
  reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000], // 退避延迟
  enableDebugLogging: true       // 调试日志开关
}
```

#### 连接数据结构
```javascript
{
  id: string,                    // 连接唯一ID
  ws: WebSocket,                 // WebSocket 实例
  url: string,                   // 连接URL
  handlers: object,              // 事件处理器（onOpen, onMessage, onError, onClose）
  status: string,                // 连接状态
  lastPing: number,              // 最后ping时间戳
  reconnectTimer: Timer,         // 重连定时器
  connectionTimer: Timer,        // 连接超时定时器
  heartbeatTimer: Timer,         // 心跳定时器
  connectionStartTime: number,   // 连接开始时间
  lastActivity: number,          // 最后活动时间
  messageCount: number,          // 消息计数
  errorCount: number             // 错误计数
}
```

#### 连接状态
```javascript
'connecting' | 'connected' | 'error' | 'closed' | 'failed'
```

### 3.3 系统消息类型

| 类型 | 处理逻辑 |
|------|----------|
| `pong` | 调用 handlePong() 计算延迟 |
| `connection_established` | 控制台日志 |
| `error` | 控制台错误日志 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/websocket.service.js`

### 4.2 依赖关系
```
websocket.service.js
├── api.config.js (API_CONFIG, buildWsUrl)
└── backend-detector.js (backendDetector)
```

### 4.3 被调用方
```
pose.service.js     → wsService.connect(), disconnect(), sendCommand()
test-runner.js      → wsService (测试用例)
```

### 4.4 关键代码片段

#### 连接创建与手动触发（行 81-114）
```javascript
try {
  const ws = await this.createWebSocketWithTimeout(url);
  connectionData.ws = ws;
  this.setupEventHandlers(url, ws, handlers);

  // The WebSocket is already open at this point (createWebSocketWithTimeout
  // resolved on the original onopen). setupEventHandlers replaced onopen, so
  // the new handler never fires. Manually trigger the connected path now.
  if (ws.readyState === WebSocket.OPEN) {
    connectionData.status = 'connected';
    connectionData.lastActivity = Date.now();
    this.reconnectAttempts.set(url, 0);
    this.notifyConnectionState(url, 'connected');
    if (handlers.onOpen) {
      try { handlers.onOpen(new Event('open')); } catch (e) {
        this.logger.error('Error in onOpen handler', { url, error: e.message });
      }
    }
  }

  this.startHeartbeat(url);
  return connectionId;
} catch (error) {
  this.logger.error('Failed to create WebSocket connection', { url, error: error.message });
  this.connections.delete(url);
  this.notifyConnectionState(url, 'failed', error);
  throw error;
}
```

#### 带超时的连接创建（行 117-135）
```javascript
async createWebSocketWithTimeout(url) {
  return new Promise((resolve, reject) => {
    const ws = new WebSocket(url);
    const timeout = setTimeout(() => {
      ws.close();
      reject(new Error(`Connection timeout after ${this.config.connectionTimeout}ms`));
    }, this.config.connectionTimeout);

    ws.onopen = () => {
      clearTimeout(timeout);
      resolve(ws);
    };

    ws.onerror = (error) => {
      clearTimeout(timeout);
      reject(new Error(`WebSocket connection failed: ${error.message || 'Unknown error'}`));
    };
  });
}
```

#### 心跳发送（行 367-390）
```javascript
sendHeartbeat(url) {
  const connection = this.connections.get(url);
  if (!connection || connection.status !== 'connected') {
    return;
  }

  try {
    connection.lastPing = Date.now();
    const heartbeatMessage = {
      type: 'ping',
      timestamp: connection.lastPing,
      connectionId: connection.id
    };
    
    connection.ws.send(JSON.stringify(heartbeatMessage));
    this.logger.debug('Heartbeat sent', { url, timestamp: connection.lastPing });
  } catch (error) {
    this.logger.error('Failed to send heartbeat', { url, error: error.message });
    if (connection.ws.readyState !== WebSocket.OPEN) {
      this.logger.warn('Heartbeat failed - connection not open', { url, readyState: connection.ws.readyState });
    }
  }
}
```

#### 重连调度（行 411-454）
```javascript
scheduleReconnect(url) {
  const connection = this.connections.get(url);
  if (!connection) return;

  const attempts = this.reconnectAttempts.get(url) || 0;
  const delayIndex = Math.min(attempts, this.config.reconnectDelays.length - 1);
  const delay = this.config.reconnectDelays[delayIndex];

  this.logger.info(`Scheduling reconnect`, { url, attempt: attempts + 1, delay });

  connection.reconnectTimer = setTimeout(async () => {
    this.reconnectAttempts.set(url, attempts + 1);
    
    try {
      const urlObj = new URL(url);
      const params = Object.fromEntries(urlObj.searchParams);
      const endpoint = urlObj.pathname;
      
      await this.connect(endpoint, params, connection.handlers);
    } catch (error) {
      this.logger.error('Reconnection failed', { url, error: error.message });
      
      if (this.shouldReconnect(url)) {
        this.scheduleReconnect(url);
      } else {
        this.logger.error('Max reconnection attempts reached', { url });
        this.cleanupConnection(url);
      }
    }
  }, delay);
}
```

#### 连接统计（行 554-572）
```javascript
getConnectionStats(connectionId) {
  const connection = this.findConnectionById(connectionId);
  if (!connection) return null;

  return {
    id: connection.id,
    url: connection.url,
    status: connection.status,
    messageCount: connection.messageCount || 0,
    errorCount: connection.errorCount || 0,
    lastActivity: connection.lastActivity,
    connectionStartTime: connection.connectionStartTime,
    uptime: connection.connectionStartTime ? Date.now() - connection.connectionStartTime : null,
    reconnectAttempts: this.reconnectAttempts.get(connection.url) || 0,
    readyState: connection.ws ? connection.ws.readyState : null
  };
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 路径 |
|------|------|------|
| `API_CONFIG` | WebSocket 配置常量 | `../config/api.config.js` |
| `buildWsUrl` | WebSocket URL 构建 | `../config/api.config.js` |
| `backendDetector` | 后端检测，决定使用 Mock 或真实后端 | `../utils/backend-detector.js` |

### 5.2 浏览器 API
- `WebSocket`: WebSocket 连接
- `setTimeout/clearTimeout`: 定时器管理
- `setInterval/clearInterval`: 心跳定时器
- `Date.now()`: 时间戳
- `URL/URLSearchParams`: URL 解析
- `Event`: 事件对象

### 5.3 后端交互

#### WebSocket 服务器
- **地址**: 动态构建（基于 backendDetector 结果）
- **协议**: JSON
- **心跳**: ping/pong

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 内存泄漏（连接未清理）
- **问题**: 如果连接异常终止且未触发 onclose，资源可能未清理
- **影响**: 内存泄漏，连接残留
- **建议**: 添加定期清理任务，检查僵尸连接

#### 风险 2: 重连 URL 参数丢失
- **问题**: 行 434-436 从 URL 解析参数，但可能丢失复杂参数
- **影响**: 重连后参数不完整
- **建议**: 在连接数据结构中保存原始参数

#### 风险 3: 心跳无 pong 超时检测
- **问题**: 只发送 ping，不验证 pong 是否收到
- **影响**: 半开连接无法及时发现
- **建议**: 添加 pong 超时检测

#### 风险 4: 并发连接限制
- **问题**: 浏览器通常限制每个域 6 个并发 WebSocket 连接
- **影响**: 超过限制时连接失败
- **建议**: 添加连接池管理和限制提示

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| 相同 URL 重复连接 | 返回已有连接 ID | ✅ 合理 |
| 发送消息到已断开连接 | 抛出错误 | ✅ 合理 |
| 处理器异常 | 捕获并记录，不影响其他处理器 | ✅ 合理 |
| 无效 connectionId | 抛出错误或返回 null | ✅ 合理 |
| 浏览器休眠后恢复 | 可能检测到断开并重连 | ⚠️ 添加页面可见性处理 |

### 6.3 改进建议

#### 建议 1: 添加连接池限制
```javascript
constructor() {
  this.maxConnections = 6; // 浏览器限制
}

async connect(...) {
  if (this.connections.size >= this.maxConnections) {
    throw new Error(`Maximum connections (${this.maxConnections}) reached`);
  }
  // ...
}
```

#### 建议 2: 添加 pong 超时检测
```javascript
startHeartbeat(url) {
  // ... 现有代码
  
  // 添加 pong 超时检测
  connection.pongCheckTimer = setInterval(() => {
    if (connection.lastPing && Date.now() - connection.lastPing > this.config.heartbeatInterval * 2) {
      this.logger.warn('Pong timeout, closing connection', { url });
      connection.ws.close();
    }
  }, this.config.heartbeatInterval);
}
```

#### 建议 3: 添加连接保活
```javascript
// 页面可见性变化时保持连接
document.addEventListener('visibilitychange', () => {
  if (!document.hidden) {
    // 检查所有连接，必要时发送 ping
    this.connections.forEach((conn, url) => {
      if (conn.status === 'connected') {
        this.sendHeartbeat(url);
      }
    });
  }
});
```

#### 建议 4: 添加连接优先级
```javascript
// 当接近连接限制时，根据优先级断开低优先级连接
setConnectionPriority(connectionId, priority) {
  const conn = this.findConnectionById(connectionId);
  if (conn) {
    conn.priority = priority;
  }
}
```

#### 建议 5: 添加连接共享
```javascript
// 相同端点但不同参数的连接可以共享底层连接
// 通过消息路由实现多路复用
shareConnection(endpoint, params, handlers) {
  const baseUrl = this._buildBaseUrl(endpoint);
  if (this._sharedConnections.has(baseUrl)) {
    // 复用现有连接，添加路由规则
    return this._addRoute(baseUrl, params, handlers);
  }
  // ... 创建新连接
}
```

### 6.4 测试覆盖
- **单元测试**: `test-runner.js` 包含基础测试
- **测试缺口**: 缺少重连逻辑测试、并发连接测试、错误场景测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加 backendDetector 集成 | - |
| 2024 | 添加连接超时处理 | - |
| 2024 | 添加手动触发 onOpen 修复 | - |

---

## 8. 相关文档

- [api.config.js 研究](./api.config.js_research.md)
- [backend-detector.js 研究](../utils/backend-detector.js_research.md)
- [pose.service.js 研究](./pose.service.js_research.md)
- [websocket-client.js 研究](./websocket-client.js_research.md)
