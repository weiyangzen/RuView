# health.service.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`health.service.js` 是 WiFi-DensePose UI 的系统健康监控服务，负责与后端健康检查端点通信，提供系统状态查询、周期性健康监控和订阅通知机制。

### 1.2 核心职责
- **健康检查**: 查询系统健康、就绪、存活状态
- **指标收集**: 获取系统指标和版本信息
- **周期性监控**: 定时轮询健康状态
- **状态订阅**: 支持订阅健康状态变更通知
- **组件状态查询**: 查询特定组件的健康状态

### 1.3 使用场景
- 应用启动时检查后端可用性
- 仪表盘显示系统状态
- 后台持续监控并在异常时通知用户
- 调试时获取系统详细信息

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `getSystemHealth()` | 获取完整系统健康状态 |
| `checkReadiness()` | 检查系统是否就绪（依赖服务正常） |
| `checkLiveness()` | 检查系统是否存活（进程运行中） |
| `getSystemMetrics()` | 获取系统性能指标 |
| `getVersion()` | 获取 API 版本信息 |
| `getApiInfo()` | 获取 API 基本信息 |
| `getApiStatus()` | 获取 API 状态 |
| `startHealthMonitoring()` | 启动周期性健康检查（默认 30 秒） |
| `stopHealthMonitoring()` | 停止健康监控 |
| `subscribeToHealth()` | 订阅健康状态更新 |
| `isSystemHealthy()` | 判断系统是否健康 |
| `getComponentStatus()` | 获取特定组件状态 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 周期性健康监控流程
```
1. 调用 startHealthMonitoring(intervalMs)
2. 执行初始健康检查（静默失败）
3. 如果后端不可用，设置 _backendUnavailable 标志
4. 设置定时器，每 intervalMs 执行一次检查
5. 如果 _backendUnavailable 为 true，跳过检查
6. 检查失败时通知所有订阅者
```

#### 订阅通知流程
```
1. 调用 subscribeToHealth(callback)
2. 将 callback 添加到 healthSubscribers 数组
3. 如果有上次状态，立即调用 callback
4. 返回 unsubscribe 函数
5. 状态更新时遍历所有订阅者调用 callback
```

### 3.2 数据结构

#### HealthService 类结构
```javascript
{
  healthCheckInterval: number | null,  // 定时器 ID
  healthSubscribers: Function[],        // 订阅者回调数组
  lastHealthStatus: object | null,      // 上次健康状态
  _backendUnavailable: boolean          // 后端不可用标志
}
```

#### 健康状态响应结构（预期）
```javascript
{
  status: 'healthy' | 'unhealthy' | 'degraded',
  components: {
    [componentName]: {
      status: 'healthy' | 'unhealthy',
      details: object
    }
  },
  timestamp: string
}
```

### 3.3 端点映射

| 方法 | 端点 | 说明 |
|------|------|------|
| `getSystemHealth()` | `/health/health` | 完整健康状态 |
| `checkReadiness()` | `/health/ready` | 就绪检查 |
| `checkLiveness()` | `/health/live` | 存活检查 |
| `getSystemMetrics()` | `/health/metrics` | 系统指标 |
| `getVersion()` | `/health/version` | 版本信息 |
| `getApiInfo()` | `/api/v1/info` | API 信息 |
| `getApiStatus()` | `/api/v1/status` | API 状态 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/health.service.js`

### 4.2 依赖关系
```
health.service.js
├── api.config.js (API_CONFIG)
└── api.service.js (apiService)
```

### 4.3 被调用方
```
app.js              → healthService.checkLiveness(), startHealthMonitoring()
test-runner.js      → healthService (测试用例)
```

### 4.4 关键代码片段

#### 静默初始检查（行 58-62）
```javascript
// Initial check (silent on failure — DensePose API may not be running)
this.getSystemHealth().catch(() => {
  // DensePose API not running — sensing-only mode, skip polling
  this._backendUnavailable = true;
});
```

#### 订阅通知（行 86-101）
```javascript
subscribeToHealth(callback) {
  this.healthSubscribers.push(callback);
  
  // Send last known status if available
  if (this.lastHealthStatus) {
    callback(this.lastHealthStatus);
  }
  
  // Return unsubscribe function
  return () => {
    const index = this.healthSubscribers.indexOf(callback);
    if (index > -1) {
      this.healthSubscribers.splice(index, 1);
    }
  };
}
```

#### 组件状态查询（行 122-128）
```javascript
getComponentStatus(componentName) {
  if (!this.lastHealthStatus?.components) {
    return null;
  }
  return this.lastHealthStatus.components[componentName];
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 路径 |
|------|------|------|
| `API_CONFIG` | 获取健康检查端点配置 | `../config/api.config.js` |
| `apiService` | 执行 HTTP 请求 | `./api.service.js` |

### 5.2 后端交互

#### 健康检查端点
- **路径**: `/health/*`
- **方法**: GET
- **响应**: JSON 健康状态

#### 典型响应示例
```json
{
  "status": "healthy",
  "components": {
    "sensing_server": { "status": "healthy" },
    "pose_estimator": { "status": "healthy" },
    "websocket_server": { "status": "healthy" }
  },
  "timestamp": "2024-01-01T00:00:00Z"
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 静默失败机制
- **问题**: 行 59-62 的初始检查静默失败，用户无法感知后端不可用
- **影响**: 用户可能误以为系统正常工作
- **建议**: 添加 UI 提示或日志记录，告知用户进入 sensing-only 模式

#### 风险 2: 订阅者异常未隔离
- **问题**: 行 105-111 的 `notifySubscribers` 中，单个订阅者异常不影响其他订阅者，但没有错误日志
- **影响**: 订阅者异常被静默忽略，难以调试
- **建议**: 添加更详细的错误日志，包括订阅者标识

#### 风险 3: 内存泄漏风险
- **问题**: 如果订阅者未正确取消订阅，且持有 DOM 引用，可能导致内存泄漏
- **影响**: 长期运行的单页应用可能内存增长
- **建议**: 添加弱引用或使用 WeakMap，或添加自动清理机制

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| 后端完全不可用 | 设置 _backendUnavailable，停止轮询 | ✅ 合理 |
| 网络间歇性故障 | 每次检查都失败，持续通知 | ⚠️ 添加防抖或聚合 |
| 重复启动监控 | 控制台警告，不创建新定时器 | ✅ 合理 |
| 无订阅者时状态更新 | 仅更新 lastHealthStatus | ✅ 合理 |
| 组件不存在查询 | 返回 null | ✅ 合理 |

### 6.3 改进建议

#### 建议 1: 添加健康状态缓存策略
```javascript
// 添加缓存时间和过期检查
this._cacheExpiry = 5000; // 5 秒
getSystemHealth() {
  if (this._cachedHealth && Date.now() - this._cacheTime < this._cacheExpiry) {
    return Promise.resolve(this._cachedHealth);
  }
  // ... 请求并缓存
}
```

#### 建议 2: 添加健康状态历史
```javascript
// 保留最近 N 次健康状态用于趋势分析
this.healthHistory = [];
this.maxHistorySize = 10;
```

#### 建议 3: 添加自动重试机制
```javascript
// 失败后自动重试，避免单次网络波动导致状态变更
async getSystemHealth(retries = 3) {
  for (let i = 0; i < retries; i++) {
    try {
      return await apiService.get(...);
    } catch (e) {
      if (i === retries - 1) throw e;
      await delay(1000 * (i + 1));
    }
  }
}
```

#### 建议 4: 添加健康状态聚合
```javascript
// 聚合短时间内的多次状态变更
notifySubscribers(health) {
  clearTimeout(this._notifyDebounce);
  this._pendingHealth = health;
  this._notifyDebounce = setTimeout(() => {
    this._doNotify(this._pendingHealth);
  }, 100);
}
```

#### 建议 5: 添加订阅者自动清理
```javascript
// 使用 WeakRef 避免内存泄漏
subscribeToHealth(callback, options = {}) {
  const ref = new WeakRef(callback);
  this.healthSubscribers.push({ ref, id: options.id });
  
  // 定期清理失效引用
  this._scheduleCleanup();
}
```

### 6.4 测试覆盖
- **单元测试**: `test-runner.js` 包含基础测试
- **测试缺口**: 缺少轮询逻辑测试、错误场景测试、并发订阅测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加 sensing-only 模式支持 | - |
| 2024 | 添加 _backendUnavailable 标志 | - |

---

## 8. 相关文档

- [api.service.js 研究](./api.service.js_research.md)
- [api.config.js 研究](./api.config.js_research.md)
- [app.js 研究](../app.js_research.md)
