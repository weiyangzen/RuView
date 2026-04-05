# stream.service.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`stream.service.js` 是 WiFi-DensePose UI 的流媒体管理服务，负责管理流媒体的生命周期、客户端连接和广播功能。它提供对后端流媒体 API 的统一访问接口。

### 1.2 核心职责
- **流状态查询**: 获取当前流媒体服务状态
- **流控制**: 启动和停止流媒体服务
- **客户端管理**: 获取连接客户端列表、断开指定客户端
- **广播功能**: 向所有连接客户端广播消息
- **指标收集**: 获取流媒体性能指标

### 1.3 使用场景
- 管理面板控制流媒体服务
- 监控流媒体客户端连接
- 向所有客户端推送通知或配置更新
- 收集流媒体性能数据

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `getStatus()` | 获取流媒体服务当前状态 |
| `start()` | 启动流媒体服务（需认证） |
| `stop()` | 停止流媒体服务（需认证） |
| `getClients()` | 获取所有连接的客户端列表（需认证） |
| `disconnectClient(clientId)` | 断开指定客户端连接（需认证） |
| `broadcast(message, options)` | 向客户端广播消息（需认证） |
| `getMetrics()` | 获取流媒体性能指标 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 获取流状态
```
1. 调用 getStatus()
2. 发送 GET /api/v1/stream/status 请求
3. 返回服务器响应
```

#### 启动/停止流
```
1. 调用 start() / stop()
2. 发送 POST /api/v1/stream/start 或 /stop
3. 返回操作结果
```

#### 广播消息
```
1. 调用 broadcast(message, options)
2. 构建查询参数（stream_type, zone_ids）
3. 发送 POST /api/v1/stream/broadcast
4. 返回广播结果
```

### 3.2 数据结构

#### StreamService 类结构
```javascript
// 极简设计，无实例状态
class StreamService {
  // 所有方法都是纯 API 调用
}
```

#### 广播选项
```javascript
{
  streamType?: string,    // 流类型过滤
  zoneIds?: string[]      // 区域 ID 列表过滤
}
```

### 3.3 API 端点映射

| 方法 | 端点 | HTTP 方法 | 认证 |
|------|------|-----------|------|
| `getStatus()` | `/api/v1/stream/status` | GET | 否 |
| `start()` | `/api/v1/stream/start` | POST | 是 |
| `stop()` | `/api/v1/stream/stop` | POST | 是 |
| `getClients()` | `/api/v1/stream/clients` | GET | 是 |
| `disconnectClient(id)` | `/api/v1/stream/clients/{id}` | DELETE | 是 |
| `broadcast()` | `/api/v1/stream/broadcast` | POST | 是 |
| `getMetrics()` | `/api/v1/stream/metrics` | GET | 否 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/stream.service.js`

### 4.2 依赖关系
```
stream.service.js
├── api.config.js (API_CONFIG)
└── api.service.js (apiService)
```

### 4.3 被调用方
```
DashboardTab.js     → streamService.getStatus(), getClients()
SettingsPanel.js    → streamService.start(), stop()
AdminPanel          → streamService.broadcast(), disconnectClient()
```

### 4.4 关键代码片段

#### 广播方法（行 34-50）
```javascript
async broadcast(message, options = {}) {
  const params = {
    stream_type: options.streamType,
    zone_ids: options.zoneIds?.join(',')
  };

  // Remove undefined values
  Object.keys(params).forEach(key => 
    params[key] === undefined && delete params[key]
  );

  return apiService.post(
    API_CONFIG.ENDPOINTS.STREAM.BROADCAST, 
    message,
    { params }
  );
}
```

#### 客户端断开（行 28-31）
```javascript
async disconnectClient(clientId) {
  const endpoint = API_CONFIG.ENDPOINTS.STREAM.DISCONNECT_CLIENT.replace('{client_id}', clientId);
  return apiService.delete(endpoint);
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 路径 |
|------|------|------|
| `API_CONFIG` | 获取流服务端点配置 | `../config/api.config.js` |
| `apiService` | 执行 HTTP 请求 | `./api.service.js` |

### 5.2 后端交互

#### 流媒体服务 API
- **基础路径**: `/api/v1/stream/*`
- **认证**: 管理操作需要认证
- **响应格式**: JSON

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 无状态管理
- **问题**: 服务完全无状态，每次调用都直接请求后端
- **影响**: 频繁调用可能增加后端负载
- **建议**: 添加简单的状态缓存（如 getStatus 结果缓存 1 秒）

#### 风险 2: 广播消息大小无限制
- **问题**: broadcast 方法未对 message 大小进行限制
- **影响**: 可能发送过大消息导致失败或性能问题
- **建议**: 添加消息大小检查

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| 无权限调用管理操作 | 后端返回 401 | ✅ 合理 |
| 广播空消息 | 允许发送 | ⚠️ 添加空值检查 |
| 断开不存在客户端 | 后端返回 404 | ✅ 合理 |
| 频繁状态查询 | 每次都请求 | ⚠️ 添加缓存 |

### 6.3 改进建议

#### 建议 1: 添加状态缓存
```javascript
constructor() {
  this._cache = new Map();
  this._cacheExpiry = 1000; // 1 秒
}

async getStatus(useCache = true) {
  const cacheKey = 'status';
  if (useCache && this._cache.has(cacheKey)) {
    const { data, time } = this._cache.get(cacheKey);
    if (Date.now() - time < this._cacheExpiry) {
      return data;
    }
  }
  const data = await apiService.get(...);
  this._cache.set(cacheKey, { data, time: Date.now() });
  return data;
}
```

#### 建议 2: 添加批量操作
```javascript
async disconnectClients(clientIds) {
  const results = await Promise.allSettled(
    clientIds.map(id => this.disconnectClient(id))
  );
  return results.map((r, i) => ({
    clientId: clientIds[i],
    success: r.status === 'fulfilled'
  }));
}
```

#### 建议 3: 添加广播确认
```javascript
async broadcast(message, options) {
  const result = await apiService.post(...);
  return {
    success: true,
    recipients: result.recipient_count || 0,
    timestamp: Date.now()
  };
}
```

#### 建议 4: 添加流控制状态机
```javascript
this._state = 'stopped'; // 'stopped' | 'starting' | 'running' | 'stopping'

async start() {
  if (this._state !== 'stopped') {
    throw new Error(`Cannot start from state: ${this._state}`);
  }
  this._state = 'starting';
  try {
    await apiService.post(...);
    this._state = 'running';
  } catch (e) {
    this._state = 'stopped';
    throw e;
  }
}
```

### 6.4 测试覆盖
- **当前**: 无直接单元测试
- **建议**: 添加基础测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |

---

## 8. 相关文档

- [api.service.js 研究](./api.service.js_research.md)
- [api.config.js 研究](./api.config.js_research.md)
- [websocket.service.js 研究](./websocket.service.js_research.md)
