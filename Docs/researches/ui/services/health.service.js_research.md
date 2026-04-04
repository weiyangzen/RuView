# health.service.js 深度研究文档

## 场景与职责

`HealthService` 是 WiFi-DensePose UI 的系统健康监控服务，负责监控后端服务的可用性、系统状态和性能指标。它提供了主动健康检查和被动订阅机制，确保 UI 能够及时感知后端状态变化。

**核心职责：**
1. **健康检查** - 调用后端健康端点获取系统状态
2. **就绪/存活探针** - 支持 Kubernetes 风格的探针检查
3. **周期性监控** - 自动轮询后端健康状态
4. **订阅通知** - 发布-订阅模式通知状态变化
5. **组件状态查询** - 获取特定组件的健康详情

---

## 功能点目的

### 1. 系统健康监控
- **目的**：全面了解后端系统运行状况
- **实现**：调用 `/health/health` 端点获取综合健康报告
- **价值**：快速识别系统故障点

### 2. 自动故障检测
- **目的**：及时发现后端服务不可用
- **实现**：
  - 初始静默检查（不报错，因为 DensePose API 可能未运行）
  - 标记 `_backendUnavailable` 进入感知专用模式
  - 仅当后端可达时才启动轮询
- **价值**：优雅降级，支持仅感知模式运行

### 3. 状态订阅机制
- **目的**：让 UI 组件实时响应健康状态变化
- **实现**：
  - 维护订阅者回调数组
  - 新订阅者立即收到最后已知状态
  - 返回取消订阅函数
- **价值**：解耦健康检查与 UI 更新逻辑

### 4. 组件级健康查询
- **目的**：精确定位故障组件
- **实现**：`getComponentStatus(componentName)` 从健康报告中提取特定组件
- **价值**：精细化故障诊断

---

## 具体技术实现

### 关键流程

#### 1. 健康检查流程
```
getSystemHealth()
  ↓
apiService.get('/health/health')
  ↓
缓存结果到 lastHealthStatus
  ↓
notifySubscribers(health) - 通知所有订阅者
  ↓
返回健康数据
```

#### 2. 监控启动流程
```
startHealthMonitoring(intervalMs = 30000)
  ↓
检查是否已在运行
  ↓
初始静默健康检查
  ↓
如果失败 → _backendUnavailable = true（感知模式）
  ↓
如果成功 → 启动 setInterval 轮询
  ↓
轮询中如失败 → 通知订阅者错误状态
```

#### 3. 订阅通知流程
```
subscribeToHealth(callback)
  ↓
添加 callback 到 healthSubscribers
  ↓
如果存在 lastHealthStatus → 立即调用 callback
  ↓
返回 unsubscribe 函数
```

### 数据结构

#### HealthService 实例状态
```javascript
{
  healthCheckInterval: number | null,    // setInterval 句柄
  healthSubscribers: Function[],         // 订阅者回调数组
  lastHealthStatus: object | null,       // 最后已知健康状态
  _backendUnavailable: boolean           // 后端不可用标记
}
```

#### 健康状态对象（预期后端格式）
```javascript
{
  status: 'healthy' | 'unhealthy' | 'degraded',
  timestamp: '2024-01-15T10:30:00Z',
  components: {
    database: { status: 'healthy', latency_ms: 5 },
    redis: { status: 'healthy', latency_ms: 2 },
    pose_estimator: { status: 'healthy', fps: 30 },
    websocket_server: { status: 'healthy', connections: 5 }
  }
}
```

#### 错误状态通知格式
```javascript
{
  status: 'error',
  error: 'Failed to fetch',
  timestamp: '2024-01-15T10:30:00Z'
}
```

### API 端点映射

| 方法 | 端点 | 说明 |
|------|------|------|
| `getSystemHealth()` | `GET /health/health` | 综合健康状态 |
| `checkReadiness()` | `GET /health/ready` | 就绪探针 |
| `checkLiveness()` | `GET /health/live` | 存活探针 |
| `getSystemMetrics()` | `GET /health/metrics` | 系统指标 |
| `getVersion()` | `GET /health/version` | 版本信息 |
| `getApiInfo()` | `GET /api/v1/info` | API 信息 |
| `getApiStatus()` | `GET /api/v1/status` | API 状态 |

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/health.service.js`
- **类**: `HealthService`
- **单例导出**: `healthService`

### 依赖文件
| 文件路径 | 用途 |
|----------|------|
| `../config/api.config.js` | 健康检查端点配置 |
| `./api.service.js` | HTTP 请求执行 |

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 6-11 | 初始化状态 |
| `getSystemHealth()` | 13-19 | 获取系统健康状态 |
| `checkReadiness()` | 21-24 | 就绪检查 |
| `checkLiveness()` | 26-29 | 存活检查 |
| `getSystemMetrics()` | 31-34 | 获取指标 |
| `getVersion()` | 36-39 | 获取版本 |
| `getApiInfo()` | 41-44 | API 信息 |
| `getApiStatus()` | 46-49 | API 状态 |
| `startHealthMonitoring()` | 51-75 | 启动监控 |
| `stopHealthMonitoring()` | 77-83 | 停止监控 |
| `subscribeToHealth()` | 85-101 | 订阅健康更新 |
| `notifySubscribers()` | 103-112 | 通知订阅者 |
| `isSystemHealthy()` | 114-120 | 健康状态判断 |
| `getComponentStatus()` | 122-128 | 组件状态查询 |
| `dispose()` | 130-136 | 清理资源 |

### 调用方
- `DashboardTab.js` - 仪表盘健康指示器
- `SettingsPanel.js` - 系统状态显示
- `app.js` - 应用启动时初始化监控

---

## 依赖与外部交互

### 外部依赖

#### 1. API_CONFIG (api.config.js)
```javascript
{
  ENDPOINTS: {
    HEALTH: {
      SYSTEM: '/health/health',
      READY: '/health/ready',
      LIVE: '/health/live',
      METRICS: '/health/metrics',
      VERSION: '/health/version'
    },
    INFO: '/api/v1/info',
    STATUS: '/api/v1/status'
  }
}
```

#### 2. apiService (api.service.js)
```javascript
{
  get(endpoint): Promise<object>  // GET 请求封装
}
```

### 浏览器 API
- `setInterval/clearInterval` - 轮询定时器
- `Date.toISOString()` - 时间戳生成

### 后端交互
- **协议**: HTTP REST
- **端点**: `/health/*`, `/api/v1/info`, `/api/v1/status`
- **方法**: GET
- **响应**: JSON 健康报告

---

## 风险、边界与改进建议

### 已知风险

#### 1. 静默失败可能导致状态不一致
**风险**: 初始检查失败后设置 `_backendUnavailable`，但后端后来恢复时不会自动重新检测
```javascript
// 行 59-62
this.getSystemHealth().catch(() => {
  this._backendUnavailable = true;  // 永久标记，除非重启监控
});
```
**影响**: 后端恢复后仍需手动重启监控才能恢复轮询
**建议**: 定期尝试重新检测，或提供手动刷新方法

#### 2. 订阅者异常影响其他订阅者
**风险**: 某个订阅者抛出异常会中断通知循环
```javascript
// 行 105-111
notifySubscribers(health) {
  this.healthSubscribers.forEach(callback => {
    try {
      callback(health);
    } catch (error) {
      console.error('Error in health subscriber:', error);
      // 异常被捕获，继续执行，但可能已影响状态
    }
  });
}
```
**影响**: 虽然异常被捕获，但问题订阅者可能持续报错
**建议**: 添加订阅者健康检查，多次异常后自动退订

#### 3. 内存泄漏风险
**风险**: 未正确取消订阅可能导致回调引用无法释放
```javascript
// 订阅后如不调用返回的函数，回调永久存在于数组中
const unsubscribe = healthService.subscribeToHealth(callback);
// 组件卸载时如忘记调用 unsubscribe()...
```
**影响**: 组件卸载后回调仍被调用，可能导致状态更新错误
**建议**: 提供 React Hook 封装或弱引用机制

#### 4. 轮询间隔不可动态调整
**风险**: 固定间隔无法适应不同场景需求
```javascript
// 行 52
startHealthMonitoring(intervalMs = 30000)
```
**影响**: 开发时需要频繁状态，生产需要低频轮询
**建议**: 支持运行时动态调整间隔

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 后端返回非 200 | 抛出异常，通知错误状态 | ✅ 合理 |
| 订阅时已有状态 | 立即推送最后已知状态 | ✅ 合理 |
| 重复启动监控 | 警告并返回 | ✅ 合理 |
| 无订阅者时状态变化 | 仅更新缓存 | ✅ 合理 |
| 组件状态不存在 | 返回 null | ✅ 合理 |
| 网络抖动 | 每次失败都通知 | ⚠️ 可能过于频繁 |

### 改进建议

#### 1. 添加后端恢复自动检测
```javascript
startHealthMonitoring(intervalMs = 30000) {
  // ... 现有代码 ...
  
  this.healthCheckInterval = setInterval(() => {
    // 如果之前标记为不可用，尝试恢复检测
    if (this._backendUnavailable) {
      this._attemptRecovery();
      return;
    }
    // ... 现有轮询逻辑 ...
  }, intervalMs);
}

async _attemptRecovery() {
  try {
    await this.getSystemHealth();
    this._backendUnavailable = false;
    console.log('Backend recovered, resuming normal monitoring');
  } catch {
    // 仍不可用，保持静默
  }
}
```

#### 2. 添加退避策略避免频繁通知
```javascript
constructor() {
  // ... 现有代码 ...
  this._consecutiveErrors = 0;
  this._maxErrorNotifications = 3;  // 最多连续通知 3 次错误
}

notifySubscribers(health) {
  if (health.status === 'error') {
    this._consecutiveErrors++;
    if (this._consecutiveErrors > this._maxErrorNotifications) {
      return;  // 静默处理后续错误
    }
  } else {
    this._consecutiveErrors = 0;
  }
  
  // ... 现有通知逻辑 ...
}
```

#### 3. 提供 React Hook 封装
```javascript
// health.hooks.js
import { useEffect, useState } from 'react';
import { healthService } from '../services/health.service.js';

export function useSystemHealth() {
  const [health, setHealth] = useState(healthService.lastHealthStatus);
  const [isHealthy, setIsHealthy] = useState(healthService.isSystemHealthy());
  
  useEffect(() => {
    const unsubscribe = healthService.subscribeToHealth((newHealth) => {
      setHealth(newHealth);
      setIsHealthy(newHealth.status === 'healthy');
    });
    
    return unsubscribe;  // 自动清理
  }, []);
  
  return { health, isHealthy };
}

export function useComponentHealth(componentName) {
  const [status, setStatus] = useState(null);
  
  useEffect(() => {
    const unsubscribe = healthService.subscribeToHealth((health) => {
      setStatus(healthService.getComponentStatus(componentName));
    });
    
    return unsubscribe;
  }, [componentName]);
  
  return status;
}
```

#### 4. 支持动态调整轮询间隔
```javascript
updateMonitoringInterval(newIntervalMs) {
  if (this.healthCheckInterval) {
    this.stopHealthMonitoring();
    this.startHealthMonitoring(newIntervalMs);
  }
}

// 根据网络状态自适应
_adaptInterval() {
  const connection = navigator.connection;
  if (connection) {
    if (connection.saveData) {
      return 60000;  // 省流量模式：60秒
    }
    if (connection.effectiveType === '4g') {
      return 15000;  // 高速网络：15秒
    }
  }
  return 30000;  // 默认：30秒
}
```

#### 5. 添加健康历史记录
```javascript
constructor() {
  // ... 现有代码 ...
  this._healthHistory = [];
  this._maxHistorySize = 100;
}

getSystemHealth() {
  // ... 现有逻辑 ...
  
  // 记录历史
  this._healthHistory.push({
    timestamp: Date.now(),
    status: health.status,
    error: health.error
  });
  
  if (this._healthHistory.length > this._maxHistorySize) {
    this._healthHistory.shift();
  }
  
  return health;
}

getHealthHistory(durationMs = 3600000) {
  const cutoff = Date.now() - durationMs;
  return this._healthHistory.filter(h => h.timestamp > cutoff);
}

getUptimePercentage(durationMs = 3600000) {
  const history = this.getHealthHistory(durationMs);
  if (history.length === 0) return null;
  
  const healthyCount = history.filter(h => h.status === 'healthy').length;
  return (healthyCount / history.length) * 100;
}
```

### 测试覆盖
- **单元测试**: `ui/tests/test-runner.js` 包含基础健康服务测试
- **测试范围**: 方法存在性、订阅管理、健康状态判断
- **缺失测试**: 轮询逻辑、错误处理、组件状态查询

### 性能考虑
- **轮询开销**: 30 秒间隔对后端压力较小
- **订阅者数量**: 线性遍历，大量订阅者可能影响通知延迟
- **状态缓存**: 避免重复解析健康报告
