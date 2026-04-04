# pose.service.js 深度研究文档

## 场景与职责

`PoseService` 是 WiFi-DensePose UI 的核心姿态估计服务，负责管理姿态数据流、WebSocket 连接、数据验证和性能监控。它是实现实时人体姿态检测可视化的关键组件。

**核心职责：**
1. **姿态数据流管理** - 启动/停止姿态数据 WebSocket 流
2. **事件流管理** - 管理系统事件（如人员进出）的实时流
3. **数据验证** - 验证消息结构和姿态数据完整性
4. **性能监控** - 跟踪消息数量、延迟、错误率等指标
5. **模型模式切换** - 支持模型推理模式（降低置信度阈值）
6. **连接状态管理** - 跟踪 WebSocket 连接状态并提供重连机制

---

## 功能点目的

### 1. 双 WebSocket 流支持
- **目的**：同时支持姿态数据流和系统事件流
- **实现**：
  - `streamConnection` - 姿态数据流（`/api/v1/stream/pose`）
  - `eventConnection` - 系统事件流（`/api/v1/stream/events`）
- **价值**：分离数据与事件通道，优化带宽和处理逻辑

### 2. 智能置信度阈值
- **目的**：适应不同数据源（原始信号 vs 模型推理）
- **实现**：
  - 默认阈值：0.3
  - 模型推理模式：0.15（`confidenceThresholdModelInference`）
  - 通过 `setModelMode()` 切换
- **价值**：模型推理结果更可靠，可使用更低阈值捕获更多姿态

### 3. 数据格式转换
- **目的**：统一 WebSocket zone-based 格式与 REST API 格式
- **实现**：`convertZoneDataToRestFormat()` 方法
- **价值**：前端组件无需关心数据来源格式差异

### 4. 性能指标追踪
- **目的**：监控数据流质量和系统性能
- **实现**：
  - 消息计数
  - 平均延迟（指数移动平均）
  - 错误计数
  - 丢帧统计
- **价值**：实时了解系统健康状况，及时发现性能退化

### 5. 验证与容错
- **目的**：确保数据完整性，优雅处理异常
- **实现**：
  - 消息结构验证（`validatePoseMessage`）
  - 姿态数据验证（`validatePoseData`）
  - 验证错误历史（最多保留 10 条）
- **价值**：防止无效数据导致渲染错误

---

## 具体技术实现

### 关键流程

#### 1. 姿态流启动流程
```
startPoseStream(options)
  ↓
检查是否已有活跃连接
  ↓
重置性能指标
  ↓
验证流选项（zoneIds, minConfidence, maxFps）
  ↓
根据 modelActive 选择默认阈值
  ↓
构建查询参数
  ↓
wsService.connect() 建立 WebSocket
  ↓
设置事件处理器（onOpen/onMessage/onError/onClose）
  ↓
设置连接状态监控
  ↓
返回 connectionId
```

#### 2. 消息处理流程
```
handlePoseMessage(data)
  ↓
记录处理开始时间
  ↓
验证消息结构
  ↓
根据 type 分发处理：
  - 'connection_established': 通知连接成功
  - 'pose_data': 验证姿态数据 → 格式转换 → 通知订阅者
  - 'historical_data': 通知历史数据
  - 'zone_statistics': 通知区域统计
  - 'system_event': 通知系统事件
  - 'pong': 心跳响应
  - default: 警告未知类型
  ↓
更新性能指标
```

#### 3. 数据格式转换流程
```
convertZoneDataToRestFormat(zoneData, zoneId, originalMessage)
  ↓
检查 pose 数据存在性
  ↓
确定 pose_source（用于选择置信度阈值）
  ↓
根据 source 选择阈值（0.3 或 0.15）
  ↓
过滤低置信度人员
  ↓
构建 zone_summary
  ↓
返回标准化对象
```

#### 4. 延迟计算（指数移动平均）
```javascript
updatePerformanceMetrics(startTime, messageTimestamp) {
  const processingTime = performance.now() - startTime;
  
  if (messageTimestamp) {
    const messageTime = new Date(messageTimestamp).getTime();
    const latency = Date.now() - messageTime;
    
    // EMA: 新值权重 10%，历史值权重 90%
    if (this.performanceMetrics.averageLatency === 0) {
      this.performanceMetrics.averageLatency = latency;
    } else {
      this.performanceMetrics.averageLatency = 
        (this.performanceMetrics.averageLatency * 0.9) + (latency * 0.1);
    }
  }
}
```

### 数据结构

#### PoseService 实例状态
```javascript
{
  streamConnection: string | null,      // 姿态流连接 ID
  eventConnection: string | null,       // 事件流连接 ID
  poseSubscribers: Function[],          // 姿态数据订阅者
  eventSubscribers: Function[],         // 事件订阅者
  connectionState: 'disconnected' | 'connecting' | 'connected' | 'error',
  lastPoseData: object | null,          // 最后姿态数据
  performanceMetrics: {
    messageCount: number,
    errorCount: number,
    lastUpdateTime: number | null,
    averageLatency: number,             // EMA 延迟（ms）
    droppedFrames: number
  },
  validationErrors: Array<{ error, timestamp, messageCount }>,
  modelActive: boolean,                 // 模型推理模式
  config: {
    enableValidation: boolean,
    enablePerformanceTracking: boolean,
    maxValidationErrors: number,        // 10
    confidenceThreshold: number,        // 0.3
    confidenceThresholdModelInference: number,  // 0.15
    maxPersons: number,                 // 10
    timeoutMs: number                   // 5000
  }
}
```

#### 消息类型定义
```javascript
// WebSocket 消息格式
{
  type: 'pose_data' | 'historical_data' | 'zone_statistics' | 
        'system_event' | 'connection_established' | 'pong',
  payload?: object,      // 旧格式
  data?: object,         // 新格式
  zone_id?: string,
  timestamp?: string,
  pose_source?: 'model_inference' | 'signal_derived'
}

// 转换后的 REST API 格式
{
  timestamp: string,
  frame_id: string,
  persons: Array<{
    id: string,
    confidence: number,
    keypoints: Array<{x, y, confidence}>,
    bbox: Array<number> | null,
    body_parts: object | null
  }>,
  zone_summary: { [zoneId]: number },
  processing_time_ms: number,
  pose_source: string | null,
  metadata: {
    mock_data: boolean,
    source: string,
    zone_id: string,
    confidence: number,
    activity: string
  }
}
```

#### 流选项验证规则
```javascript
{
  zoneIds: Array<string>,           // 必须是数组
  minConfidence: number (0-1),      // 必须在 [0, 1] 范围
  maxFps: number (1-60)             // 必须在 [1, 60] 范围
}
```

### API 端点映射

| 方法 | 端点 | 说明 |
|------|------|------|
| `getCurrentPose()` | `GET /api/v1/pose/current` | 获取当前姿态 |
| `analyzePose()` | `POST /api/v1/pose/analyze` | 分析姿态（需认证）|
| `getZoneOccupancy()` | `GET /api/v1/pose/zones/{zone_id}/occupancy` | 区域占用 |
| `getZonesSummary()` | `GET /api/v1/pose/zones/summary` | 区域汇总 |
| `getHistoricalData()` | `POST /api/v1/pose/historical` | 历史数据（需认证）|
| `getActivities()` | `GET /api/v1/pose/activities` | 最近活动 |
| `calibrate()` | `POST /api/v1/pose/calibrate` | 系统校准（需认证）|
| `getCalibrationStatus()` | `GET /api/v1/pose/calibration/status` | 校准状态 |
| `getStats()` | `GET /api/v1/pose/stats` | 统计数据 |

### WebSocket 端点
| 流类型 | 端点 |
|--------|------|
| 姿态流 | `/api/v1/stream/pose` |
| 事件流 | `/api/v1/stream/events` |

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/pose.service.js`
- **类**: `PoseService`
- **单例导出**: `poseService`

### 依赖文件
| 文件路径 | 用途 |
|----------|------|
| `../config/api.config.js` | API 端点配置 |
| `./api.service.js` | HTTP 请求执行 |
| `./websocket.service.js` | WebSocket 连接管理 |

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 7-38 | 初始化状态和配置 |
| `createLogger()` | 40-47 | 创建日志对象 |
| `getCurrentPose()` | 49-65 | 获取当前姿态 |
| `startPoseStream()` | 118-198 | 启动姿态流 |
| `validateStreamOptions()` | 200-223 | 验证流选项 |
| `handlePoseMessage()` | 267-380 | 处理姿态消息 |
| `validatePoseMessage()` | 382-398 | 验证消息结构 |
| `validatePoseData()` | 400-433 | 验证姿态数据 |
| `convertZoneDataToRestFormat()` | 490-544 | 数据格式转换 |
| `setModelMode()` | 674-680 | 设置模型模式 |
| `reconnectStream()` | 704-734 | 强制重连 |
| `dispose()` | 736-746 | 清理资源 |

### 调用方
- `scene.js` - 3D 场景姿态渲染
- `body-model.js` - 人体模型更新
- `dashboard-hud.js` - HUD 姿态显示
- `LiveDemoTab.js` - 实时演示标签

---

## 依赖与外部交互

### 外部依赖

#### 1. API_CONFIG (api.config.js)
```javascript
{
  ENDPOINTS: {
    POSE: { CURRENT, ANALYZE, ZONE_OCCUPANCY, ... },
    STREAM: { WS_POSE, WS_EVENTS }
  }
}
```

#### 2. apiService (api.service.js)
```javascript
{
  get(endpoint, params): Promise<object>,
  post(endpoint, data): Promise<object>,
  authToken: string
}
```

#### 3. wsService (websocket.service.js)
```javascript
{
  connect(endpoint, params, handlers): Promise<string>,
  disconnect(connectionId): void,
  sendCommand(connectionId, command, payload): void,
  onConnectionStateChange(connectionId, callback): Function
}
```

### 浏览器 API
- `performance.now()` - 高精度时间戳
- `Date.now()` / `new Date().toISOString()` - 时间处理
- `console.debug/info/warn/error` - 日志输出

### 后端交互
- **协议**: HTTP REST + WebSocket
- **数据格式**: JSON
- **认证**: JWT Token 通过 URL 参数传递

---

## 风险、边界与改进建议

### 已知风险

#### 1. 内存泄漏风险（验证错误历史）
**风险**: 验证错误数组可能无限增长
```javascript
// 行 455-468
addValidationError(error) {
  this.validationErrors.push({...});
  // 虽然有限制，但 slice 操作创建新数组，旧数组可能被闭包引用
  if (this.validationErrors.length > this.config.maxValidationErrors) {
    this.validationErrors = this.validationErrors.slice(-this.config.maxValidationErrors);
  }
}
```
**影响**: 频繁的 slice 操作和数组创建影响性能
**建议**: 使用固定大小的循环缓冲区

#### 2. 重连逻辑可能丢失原始选项
**风险**: `reconnectStream()` 依赖 URL 参数解析
```javascript
// 行 718-727
const url = new URL(stats.url);
const params = Object.fromEntries(url.searchParams);
const options = {
  zoneIds: params.zone_ids ? params.zone_ids.split(',') : undefined,
  // ...
};
```
**影响**: 复杂选项（如嵌套对象）无法通过 URL 参数传递
**建议**: 保存原始 options 对象

#### 3. 订阅者异常未完全隔离
**风险**: 某个订阅者抛出异常可能影响其他订阅者
```javascript
// 行 546-555
notifyPoseSubscribers(update) {
  this.poseSubscribers.forEach(callback => {
    try {
      callback(update);
    } catch (error) {
      console.error('Error in pose subscriber:', error);
    }
  });
}
```
**影响**: 虽然异常被捕获，但问题订阅者可能持续报错
**建议**: 添加订阅者健康检查

#### 4. 日志输出在生产环境可能过多
**风险**: `convertZoneDataToRestFormat` 包含多个 `console.log`
```javascript
// 行 492, 495, 517, 524, 542
console.log('🔧 Converting zone data:', {...});
console.log('⚠️ No pose data...');
// ...
```
**影响**: 高频数据流下控制台被淹没
**建议**: 使用分级日志，生产环境禁用 debug 日志

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 同时启动多个流 | 警告并返回现有连接 | ✅ 合理 |
| 消息类型未知 | 警告并通知订阅者 | ✅ 合理 |
| 人员数超过 maxPersons | 验证失败，丢弃消息 | ⚠️ 应截断而非丢弃 |
| 关键点为空数组 | 正常处理 | ✅ 合理 |
| 负延迟计算 | 可能产生负值 | ❌ 应检查时间戳有效性 |
| WebSocket 突然断开 | 触发重连逻辑 | ✅ 合理 |

### 改进建议

#### 1. 优化验证错误缓冲区
```javascript
constructor() {
  // ... 现有代码 ...
  this._validationErrorIndex = 0;  // 循环缓冲区索引
}

addValidationError(error) {
  const entry = {
    error,
    timestamp: Date.now(),
    messageCount: this.performanceMetrics.messageCount
  };
  
  // 使用循环缓冲区避免频繁创建数组
  if (this.validationErrors.length < this.config.maxValidationErrors) {
    this.validationErrors.push(entry);
  } else {
    this.validationErrors[this._validationErrorIndex] = entry;
    this._validationErrorIndex = (this._validationErrorIndex + 1) % this.config.maxValidationErrors;
  }
  
  this.logger.warn('Validation error', { error });
}
```

#### 2. 保存原始流选项
```javascript
startPoseStream(options = {}) {
  // ... 现有代码 ...
  
  // 保存原始选项用于重连
  this._lastStreamOptions = { ...options };
  
  // ...
}

async reconnectStream() {
  if (!this._lastStreamOptions) {
    throw new Error('No previous stream options available');
  }
  
  this.stopPoseStream();
  return this.startPoseStream(this._lastStreamOptions);
}
```

#### 3. 添加订阅者健康检查
```javascript
constructor() {
  // ... 现有代码 ...
  this._subscriberErrors = new Map();  // callback -> errorCount
}

notifyPoseSubscribers(update) {
  this.poseSubscribers.forEach(callback => {
    try {
      callback(update);
      this._subscriberErrors.delete(callback);  // 重置错误计数
    } catch (error) {
      const errorCount = (this._subscriberErrors.get(callback) || 0) + 1;
      this._subscriberErrors.set(callback, errorCount);
      
      console.error('Error in pose subscriber:', error);
      
      // 多次错误后自动退订
      if (errorCount >= 5) {
        console.warn('Removing unhealthy subscriber after 5 errors');
        this._removeSubscriber(callback);
      }
    }
  });
}

_removeSubscriber(callback) {
  const index = this.poseSubscribers.indexOf(callback);
  if (index > -1) {
    this.poseSubscribers.splice(index, 1);
  }
  this._subscriberErrors.delete(callback);
}
```

#### 4. 使用结构化日志替代 console.log
```javascript
convertZoneDataToRestFormat(zoneData, zoneId, originalMessage) {
  this.logger.debug('Converting zone data', { zoneData, zoneId, originalMessage });
  
  if (!zoneData || !zoneData.pose) {
    this.logger.warn('No pose data in zone data, returning empty result');
    // ...
  }
  
  // ...
  
  this.logger.debug('Extracted persons', { 
    count: persons.length, 
    rawCount: rawPersons.length, 
    threshold 
  });
  
  // ...
  
  this.logger.debug('Zone data conversion complete', { 
    personsCount: result.persons.length,
    zones: Object.keys(result.zone_summary)
  });
  
  return result;
}
```

#### 5. 添加自适应置信度阈值
```javascript
updateConfig(newConfig) {
  this.config = { ...this.config, ...newConfig };
  
  // 根据环境光/噪声自适应调整阈值
  if (newConfig.ambientNoise !== undefined) {
    const baseThreshold = this.modelActive ? 0.15 : 0.3;
    const noiseFactor = Math.min(newConfig.ambientNoise / 100, 0.5);
    this.config.adaptiveThreshold = baseThreshold + noiseFactor * 0.2;
  }
  
  this.logger.info('Configuration updated', { config: this.config });
}
```

#### 6. 批量消息处理
```javascript
// 添加消息队列处理高频数据
constructor() {
  // ... 现有代码 ...
  this._messageQueue = [];
  this._processingInterval = null;
}

handlePoseMessage(data) {
  if (this.config.batchProcessing) {
    this._messageQueue.push({ data, timestamp: performance.now() });
    return;
  }
  
  this._processMessageImmediate(data);
}

startBatchProcessing(batchSize = 5, intervalMs = 100) {
  this._processingInterval = setInterval(() => {
    if (this._messageQueue.length === 0) return;
    
    const batch = this._messageQueue.splice(0, batchSize);
    const latestData = batch[batch.length - 1].data;  // 只处理最新帧
    
    this._processMessageImmediate(latestData);
    
    // 记录丢帧
    this.performanceMetrics.droppedFrames += batch.length - 1;
  }, intervalMs);
}
```

### 测试覆盖
- **单元测试**: `ui/tests/test-runner.js` 包含基础测试
- **测试范围**: 方法存在性、订阅管理、消息处理
- **缺失测试**: 
  - 数据验证逻辑
  - 格式转换
  - 性能指标计算
  - 重连流程
  - 模型模式切换

### 性能考虑
- **消息频率**: 30fps 数据流下，每帧处理时间需 < 33ms
- **验证开销**: 每次消息都进行完整验证，可考虑抽样
- **内存使用**: 验证错误历史、订阅者列表需定期清理
- **渲染解耦**: 消息处理与 3D 渲染应分离，避免阻塞
