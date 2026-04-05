# stream.service.js 深度研究文档

## 场景与职责

`StreamService` 是 WiFi-DensePose UI 的流控制服务，负责管理数据流的生命周期、客户端连接和广播功能。它提供了对后端流服务的 REST API 控制接口。

**核心职责：**
1. **流状态管理** - 查询和控制数据流的启停状态
2. **客户端管理** - 查看和管理连接的客户端
3. **消息广播** - 向所有或特定客户端广播消息
4. **指标监控** - 获取流服务的性能指标

---

## 功能点目的

### 1. 流生命周期控制
- **目的**：控制数据流的启动和停止
- **实现**：
  - `start()` - 启动数据流服务
  - `stop()` - 停止数据流服务
  - `getStatus()` - 查询当前流状态
- **价值**：管理员可手动控制数据流，节省资源或进行维护

### 2. 客户端连接管理
- **目的**：监控和管理活跃的客户端连接
- **实现**：
  - `getClients()` - 获取所有连接客户端列表
  - `disconnectClient(clientId)` - 强制断开特定客户端
- **价值**：资源管理、安全控制、故障排查

### 3. 消息广播
- **目的**：向客户端群发通知或控制指令
- **实现**：
  - `broadcast(message, options)` - 支持按流类型和区域过滤
- **价值**：系统通知、配置更新、紧急广播

### 4. 性能监控
- **目的**：了解流服务的运行状况
- **实现**：
  - `getMetrics()` - 获取流服务指标
- **价值**：性能调优、容量规划、问题诊断

---

## 具体技术实现

### 关键流程

#### 1. 流控制流程
```
start() / stop()
  ↓
POST /api/v1/stream/start 或 /stop
  ↓
返回操作结果
```

#### 2. 客户端断开流程
```
disconnectClient(clientId)
  ↓
替换路径参数 {client_id}
  ↓
DELETE /api/v1/stream/clients/{client_id}
  ↓
返回操作结果
```

#### 3. 广播流程
```
broadcast(message, options)
  ↓
构建查询参数：
  - stream_type: options.streamType
  - zone_ids: options.zoneIds?.join(',')
  ↓
过滤 undefined 值
  ↓
POST /api/v1/stream/broadcast
  ↓
返回广播结果
```

### 数据结构

#### StreamService 实例状态
```javascript
// StreamService 是无状态服务，仅封装 API 调用
{
  // 无实例属性
}
```

#### 广播选项
```javascript
{
  streamType?: string,    // 流类型过滤
  zoneIds?: string[]      // 区域 ID 列表过滤
}
```

#### 预期 API 响应格式
```javascript
// getStatus 响应
{
  status: 'running' | 'stopped' | 'error',
  uptime_seconds: number,
  active_streams: number,
  total_clients: number
}

// getClients 响应
{
  clients: [{
    id: string,
    connected_at: string,
    ip_address: string,
    user_agent: string,
    subscribed_streams: string[]
  }]
}

// getMetrics 响应
{
  messages_per_second: number,
  bytes_per_second: number,
  total_messages: number,
  total_bytes: number,
  error_count: number,
  latency_p50: number,
  latency_p99: number
}
```

### API 端点映射

| 方法 | 端点 | HTTP 方法 | 说明 |
|------|------|-----------|------|
| `getStatus()` | `/api/v1/stream/status` | GET | 获取流状态 |
| `start()` | `/api/v1/stream/start` | POST | 启动流服务 |
| `stop()` | `/api/v1/stream/stop` | POST | 停止流服务 |
| `getClients()` | `/api/v1/stream/clients` | GET | 获取客户端列表 |
| `disconnectClient(id)` | `/api/v1/stream/clients/{id}` | DELETE | 断开客户端 |
| `broadcast(msg, opts)` | `/api/v1/stream/broadcast` | POST | 广播消息 |
| `getMetrics()` | `/api/v1/stream/metrics` | GET | 获取指标 |

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/stream.service.js`
- **类**: `StreamService`
- **单例导出**: `streamService`

### 依赖文件
| 文件路径 | 用途 |
|----------|------|
| `../config/api.config.js` | API 端点配置 |
| `./api.service.js` | HTTP 请求执行 |

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `getStatus()` | 7-9 | 获取流状态 |
| `start()` | 12-14 | 启动流 |
| `stop()` | 17-19 | 停止流 |
| `getClients()` | 22-24 | 获取客户端列表 |
| `disconnectClient()` | 27-31 | 断开客户端 |
| `broadcast()` | 34-50 | 广播消息 |
| `getMetrics()` | 52-55 | 获取指标 |

### 调用方
- `SettingsPanel.js` - 流控制设置
- `DashboardTab.js` - 流状态显示
- `AdminPanel.js`（如存在）- 管理功能

---

## 依赖与外部交互

### 外部依赖

#### 1. API_CONFIG (api.config.js)
```javascript
{
  ENDPOINTS: {
    STREAM: {
      STATUS: '/api/v1/stream/status',
      START: '/api/v1/stream/start',
      STOP: '/api/v1/stream/stop',
      CLIENTS: '/api/v1/stream/clients',
      DISCONNECT_CLIENT: '/api/v1/stream/clients/{client_id}',
      BROADCAST: '/api/v1/stream/broadcast',
      METRICS: '/api/v1/stream/metrics'
    }
  }
}
```

#### 2. apiService (api.service.js)
```javascript
{
  get(endpoint, params?): Promise<object>,
  post(endpoint, data?, options?): Promise<object>,
  delete(endpoint): Promise<object>
}
```

### 浏览器 API
- `Object.keys()` - 对象键遍历
- `Array.prototype.forEach()` - 数组遍历

### 后端交互
- **协议**: HTTP REST
- **基础路径**: `/api/v1/stream`
- **数据格式**: JSON
- **认证**: 通过 apiService 的 Token 机制（部分端点需要）

---

## 风险、边界与改进建议

### 已知风险

#### 1. 无状态管理
**风险**: StreamService 是无状态的，不缓存任何流状态
```javascript
// 每次调用都直接请求后端
async getStatus() {
  return apiService.get(API_CONFIG.ENDPOINTS.STREAM.STATUS);
}
```
**影响**: 频繁调用可能导致不必要的网络请求
**建议**: 添加可选的缓存层或状态订阅机制

#### 2. 广播参数处理简单
**风险**: 参数过滤逻辑简单，可能产生意外行为
```javascript
// 行 40-43
Object.keys(params).forEach(key => 
  params[key] === undefined && delete params[key]
);
```
**影响**: `null` 值不会被过滤，可能被错误传递
**建议**: 明确处理 `null` 和空数组

#### 3. 无错误重试机制
**风险**: 网络抖动可能导致操作失败
```javascript
// 直接返回 Promise，无重试逻辑
async start() {
  return apiService.post(API_CONFIG.ENDPOINTS.STREAM.START);
}
```
**影响**: 临时网络问题需要用户手动重试
**建议**: 对关键操作添加自动重试

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 流已在运行时再调用 start | 后端返回 409 | ✅ 后端处理 |
| 流已停止时再调用 stop | 后端返回 409 | ✅ 后端处理 |
| 断开不存在的客户端 | 后端返回 404 | ✅ 后端处理 |
| zoneIds 为空数组 | 传递空字符串 | ⚠️ 应不传参数 |
| message 为大对象 | 正常发送 | ⚠️ 应检查大小 |

### 改进建议

#### 1. 添加状态缓存和订阅
```javascript
export class StreamService {
  constructor() {
    this._status = null;
    this._statusListeners = new Set();
    this._pollInterval = null;
  }
  
  subscribeToStatus(callback) {
    this._statusListeners.add(callback);
    if (this._status) callback(this._status);
    
    // 自动启动轮询
    if (!this._pollInterval) {
      this._startPolling();
    }
    
    return () => {
      this._statusListeners.delete(callback);
      if (this._statusListeners.size === 0) {
        this._stopPolling();
      }
    };
  }
  
  async _startPolling() {
    this._pollInterval = setInterval(async () => {
      try {
        const status = await this.getStatus();
        if (JSON.stringify(status) !== JSON.stringify(this._status)) {
          this._status = status;
          this._notifyListeners(status);
        }
      } catch (error) {
        console.error('Failed to poll stream status:', error);
      }
    }, 5000);
  }
}
```

#### 2. 增强参数验证
```javascript
broadcast(message, options = {}) {
  // 验证 message
  if (!message || typeof message !== 'object') {
    throw new Error('Message must be an object');
  }
  
  const params = {};
  
  if (options.streamType && typeof options.streamType === 'string') {
    params.stream_type = options.streamType;
  }
  
  if (Array.isArray(options.zoneIds) && options.zoneIds.length > 0) {
    params.zone_ids = options.zoneIds.join(',');
  }
  
  // 检查消息大小
  const messageSize = JSON.stringify(message).length;
  if (messageSize > 1024 * 1024) {  // 1MB
    console.warn('Broadcast message is large:', messageSize);
  }
  
  return apiService.post(
    API_CONFIG.ENDPOINTS.STREAM.BROADCAST,
    message,
    { params }
  );
}
```

#### 3. 添加操作重试
```javascript
async _retryableOperation(operation, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await operation();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      if (error.status >= 500 || error.message.includes('network')) {
        await this._delay(1000 * Math.pow(2, i));  // 指数退避
      } else {
        throw error;
      }
    }
  }
}

async start() {
  return this._retryableOperation(() => 
    apiService.post(API_CONFIG.ENDPOINTS.STREAM.START)
  );
}

_delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

#### 4. 批量客户端操作
```javascript
async disconnectClients(clientIds) {
  const results = await Promise.allSettled(
    clientIds.map(id => this.disconnectClient(id))
  );
  
  return {
    succeeded: results.filter(r => r.status === 'fulfilled').length,
    failed: results.filter(r => r.status === 'rejected').length,
    errors: results
      .map((r, i) => r.status === 'rejected' ? { clientId: clientIds[i], error: r.reason } : null)
      .filter(Boolean)
  };
}
```

### 测试覆盖
- **单元测试**: 无直接测试
- **建议测试**: 
  - 各 API 方法调用
  - 参数处理
  - 错误处理

### 性能考虑
- **无本地状态**: 每次调用都产生网络请求
- **简单实现**: 无复杂计算，性能开销小
