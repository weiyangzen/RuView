# pose.service.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`pose.service.js` 是 WiFi-DensePose UI 的核心姿态服务，负责姿态估计数据的获取、WebSocket 流管理、数据验证和性能监控。它是连接后端姿态估计引擎和前端可视化的关键桥梁。

### 1.2 核心职责
- **REST API 查询**: 获取当前姿态、区域占用、历史数据等
- **WebSocket 流管理**: 建立和维护姿态数据实时流
- **数据验证**: 验证 WebSocket 消息结构和姿态数据
- **性能监控**: 跟踪消息计数、延迟、错误率等指标
- **事件订阅**: 支持姿态更新和系统事件的订阅通知
- **模型模式切换**: 支持模型推理模式（降低置信度阈值）

### 1.3 使用场景
- 3D 可视化组件获取实时姿态数据
- 仪表盘显示区域占用统计
- 历史数据回放和分析
- 系统校准和状态监控

---

## 2. 功能点目的

### 2.1 REST API 方法

| 方法 | 目的 |
|------|------|
| `getCurrentPose(options)` | 获取当前姿态估计（支持区域、置信度过滤） |
| `analyzePose(request)` | 分析特定姿态（需认证） |
| `getZoneOccupancy(zoneId)` | 获取指定区域的人员占用数 |
| `getZonesSummary()` | 获取所有区域的汇总统计 |
| `getHistoricalData(request)` | 获取历史姿态数据（需认证） |
| `getActivities(options)` | 获取最近活动记录 |
| `calibrate()` | 触发系统校准（需认证） |
| `getCalibrationStatus()` | 获取校准状态 |
| `getStats(hours)` | 获取姿态统计信息 |

### 2.2 WebSocket 流方法

| 方法 | 目的 |
|------|------|
| `startPoseStream(options)` | 启动姿态数据 WebSocket 流 |
| `stopPoseStream()` | 停止姿态数据流 |
| `startEventStream(options)` | 启动系统事件流 |
| `stopEventStream()` | 停止事件流 |
| `reconnectStream()` | 强制重新连接流 |

### 2.3 订阅与通知

| 方法 | 目的 |
|------|------|
| `subscribeToPoseUpdates(callback)` | 订阅姿态更新 |
| `subscribeToEvents(callback)` | 订阅系统事件 |

### 2.4 配置与管理

| 方法 | 目的 |
|------|------|
| `updateConfig(newConfig)` | 更新服务配置 |
| `setModelMode(active)` | 设置模型推理模式 |
| `getPerformanceMetrics()` | 获取性能指标 |
| `clearValidationErrors()` | 清除验证错误 |
| `healthCheck()` | 执行健康检查 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 启动姿态流流程
```
1. 调用 startPoseStream(options)
2. 验证流选项（zoneIds, minConfidence, maxFps）
3. 根据 modelActive 选择默认置信度阈值
4. 构建查询参数（zone_ids, min_confidence, max_fps, token）
5. 调用 wsService.connect() 建立 WebSocket 连接
6. 设置连接状态监控
7. 返回连接 ID
```

#### WebSocket 消息处理流程
```
1. 接收 WebSocket 消息
2. 验证消息结构（type 字段必须存在）
3. 根据消息类型分发处理：
   - connection_established: 通知连接成功
   - pose_data: 验证姿态数据，转换格式，通知订阅者
   - historical_data: 通知历史数据
   - zone_statistics: 通知区域统计
   - system_event: 通知系统事件
   - pong: 心跳响应
4. 更新性能指标
```

#### 数据格式转换
```javascript
// WebSocket 区域格式 → REST API 格式
convertZoneDataToRestFormat(zoneData, zoneId, originalMessage)
  → {
    timestamp, frame_id, persons, zone_summary,
    processing_time_ms, pose_source, metadata
  }
```

### 3.2 数据结构

#### PoseService 配置
```javascript
{
  enableValidation: true,           // 启用数据验证
  enablePerformanceTracking: true,  // 启用性能跟踪
  maxValidationErrors: 10,          // 最大保留验证错误数
  confidenceThreshold: 0.3,         // 默认置信度阈值
  confidenceThresholdModelInference: 0.15,  // 模型推理模式阈值
  maxPersons: 10,                   // 最大检测人数
  timeoutMs: 5000                   // 超时时间
}
```

#### 性能指标
```javascript
{
  messageCount: number,      // 消息总数
  errorCount: number,        // 错误数
  lastUpdateTime: number,    // 最后更新时间
  averageLatency: number,    // 平均延迟（EMA）
  droppedFrames: number      // 丢帧数
}
```

#### 验证错误
```javascript
{
  error: string,             // 错误描述
  timestamp: number,         // 发生时间
  messageCount: number       // 发生时的消息计数
}
```

#### 连接状态
```javascript
'disconnected' | 'connecting' | 'connected' | 'error' | 'failed'
```

### 3.3 消息类型处理

| 类型 | 处理逻辑 |
|------|----------|
| `connection_established` | 日志记录，通知连接成功 |
| `pose_data` | 验证数据 → 转换格式 → 更新 lastPoseData → 通知订阅者 |
| `historical_data` | 直接通知订阅者 |
| `zone_statistics` | 直接通知订阅者 |
| `system_event` | 直接通知订阅者 |
| `pong` | 心跳响应，日志记录 |
| 其他 | 警告日志，通知 unknown_message |

### 3.4 数据验证规则

#### 消息结构验证
- 必须是对象
- 必须包含 `type` 字符串字段

#### 姿态数据验证
- 必须是对象
- `pose.persons` 必须是数组
- 人数不能超过 `maxPersons`
- 每人必须有有效的 `confidence`（0-1 范围）

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/pose.service.js`

### 4.2 依赖关系
```
pose.service.js
├── api.config.js (API_CONFIG)
├── api.service.js (apiService)
└── websocket.service.js (wsService)
```

### 4.3 被调用方
```
DashboardTab.js     → poseService.startPoseStream(), subscribeToPoseUpdates()
LiveDemoTab.js      → poseService.getCurrentPose()
PoseDetectionCanvas → poseService
```

### 4.4 关键代码片段

#### 流选项验证（行 200-223）
```javascript
validateStreamOptions(options) {
  const errors = [];

  if (options.zoneIds && !Array.isArray(options.zoneIds)) {
    errors.push('zoneIds must be an array');
  }

  if (options.minConfidence !== undefined) {
    if (typeof options.minConfidence !== 'number' || 
        options.minConfidence < 0 || options.minConfidence > 1) {
      errors.push('minConfidence must be a number between 0 and 1');
    }
  }

  if (options.maxFps !== undefined) {
    if (typeof options.maxFps !== 'number' || 
        options.maxFps <= 0 || options.maxFps > 60) {
      errors.push('maxFps must be a number between 1 and 60');
    }
  }

  return { valid: errors.length === 0, errors };
}
```

#### 延迟计算（EMA）（行 435-453）
```javascript
updatePerformanceMetrics(startTime, messageTimestamp) {
  const processingTime = performance.now() - startTime;
  this.performanceMetrics.lastUpdateTime = Date.now();

  if (messageTimestamp) {
    const messageTime = new Date(messageTimestamp).getTime();
    const currentTime = Date.now();
    const latency = currentTime - messageTime;
    
    // Update average latency (simple moving average)
    if (this.performanceMetrics.averageLatency === 0) {
      this.performanceMetrics.averageLatency = latency;
    } else {
      this.performanceMetrics.averageLatency = 
        (this.performanceMetrics.averageLatency * 0.9) + (latency * 0.1);
    }
  }
}
```

#### 模型模式置信度阈值（行 509-516）
```javascript
// Choose confidence threshold based on pose source
const threshold = (poseSource === 'model_inference' || this.modelActive)
  ? this.config.confidenceThresholdModelInference
  : this.config.confidenceThreshold;

// Extract persons from zone data, applying source-aware filtering
const rawPersons = zoneData.pose.persons || [];
const persons = rawPersons.filter(p => p.confidence === undefined || p.confidence >= threshold);
```

#### 强制重连（行 705-734）
```javascript
async reconnectStream() {
  if (!this.streamConnection) {
    throw new Error('No active stream connection to reconnect');
  }

  this.logger.info('Forcing stream reconnection');
  
  // Get current connection stats to preserve options
  const stats = wsService.getConnectionStats(this.streamConnection);
  
  // Extract original options from URL parameters
  const url = new URL(stats.url);
  const params = Object.fromEntries(url.searchParams);
  
  const options = {
    zoneIds: params.zone_ids ? params.zone_ids.split(',') : undefined,
    minConfidence: params.min_confidence ? parseFloat(params.min_confidence) : undefined,
    maxFps: params.max_fps ? parseInt(params.max_fps) : undefined,
    token: params.token
  };

  // Stop current stream
  this.stopPoseStream();

  // Start new stream with same options
  return this.startPoseStream(options);
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 路径 |
|------|------|------|
| `API_CONFIG` | 获取端点配置 | `../config/api.config.js` |
| `apiService` | REST API 请求 | `./api.service.js` |
| `wsService` | WebSocket 连接管理 | `./websocket.service.js` |

### 5.2 后端交互

#### REST 端点
- **基础路径**: `/api/v1/pose/*`
- **认证**: 部分操作需要

#### WebSocket 端点
- **路径**: `/api/v1/stream/pose`
- **协议**: WebSocket
- **查询参数**: `zone_ids`, `min_confidence`, `max_fps`, `token`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 验证错误缓冲区溢出
- **问题**: 行 455-468 的 `addValidationError` 保留最近 10 条错误，但频繁的验证失败可能掩盖早期重要错误
- **影响**: 调试困难，可能丢失关键错误信息
- **建议**: 添加错误分类和聚合，或增加持久化存储

#### 风险 2: EMA 延迟计算初始值问题
- **问题**: 行 446-447 的延迟 EMA 初始化为第一个值，可能因异常值导致偏差
- **影响**: 初始延迟统计不准确
- **建议**: 使用固定窗口平均或丢弃前 N 个样本

#### 风险 3: 重连时的竞态条件
- **问题**: `reconnectStream()` 中先停止再启动，期间可能丢失消息
- **影响**: 数据不连续
- **建议**: 使用原子操作或消息队列缓冲

#### 风险 4: 订阅者异常传播
- **问题**: 行 547-555 的 `notifyPoseSubscribers` 捕获单个订阅者异常，但不记录详细信息
- **影响**: 难以定位问题订阅者
- **建议**: 添加订阅者标识到错误日志

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| WebSocket 消息无 timestamp | 跳过延迟计算 | ✅ 合理 |
| 置信度阈值过滤后无人 | 返回空 persons 数组 | ✅ 合理 |
| 同时启动多个流 | 返回已有连接 ID | ✅ 合理 |
| 无效消息类型 | 警告日志，通知 unknown_message | ✅ 合理 |
| 解析错误 | 增加 errorCount，通知 error | ✅ 合理 |

### 6.3 改进建议

#### 建议 1: 添加自适应置信度阈值
```javascript
// 根据历史检测质量动态调整阈值
adaptConfidenceThreshold() {
  const recentDetections = this._getRecentDetections(100);
  const avgConfidence = recentDetections.reduce((a, b) => a + b.confidence, 0) / recentDetections.length;
  if (avgConfidence < 0.5) {
    this.config.confidenceThreshold *= 0.9; // 降低阈值
  }
}
```

#### 建议 2: 添加数据流恢复机制
```javascript
// 检测丢帧并请求重传
detectDroppedFrames(currentFrameId) {
  if (this._lastFrameId && currentFrameId - this._lastFrameId > 1) {
    const dropped = currentFrameId - this._lastFrameId - 1;
    this.performanceMetrics.droppedFrames += dropped;
    // 请求重传或插值填充
  }
  this._lastFrameId = currentFrameId;
}
```

#### 建议 3: 添加多区域流支持
```javascript
// 同时监控多个独立区域
startMultiZoneStream(zoneConfigs) {
  return Promise.all(
    zoneConfigs.map(config => this.startPoseStream(config))
  );
}
```

#### 建议 4: 添加数据持久化
```javascript
// 将姿态数据持久化到 IndexedDB
persistPoseData(data) {
  if (this.config.enablePersistence) {
    this._db.put('poses', {
      timestamp: Date.now(),
      data
    });
  }
}
```

#### 建议 5: 添加性能预警
```javascript
// 当性能指标异常时触发预警
checkPerformanceAlerts() {
  const metrics = this.getPerformanceMetrics();
  if (metrics.averageLatency > 1000) {
    this.emit('performance-alert', { type: 'high_latency', value: metrics.averageLatency });
  }
  if (metrics.errorCount / metrics.messageCount > 0.1) {
    this.emit('performance-alert', { type: 'high_error_rate' });
  }
}
```

### 6.4 测试覆盖
- **单元测试**: `test-runner.js` 包含基础测试
- **测试缺口**: 缺少 WebSocket 流测试、验证逻辑测试、性能指标测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加模型模式支持 | - |
| 2024 | 添加数据格式转换 | - |
| 2024 | 添加强制重连功能 | - |

---

## 8. 相关文档

- [api.service.js 研究](./api.service.js_research.md)
- [websocket.service.js 研究](./websocket.service.js_research.md)
- [DashboardTab.js 研究](../components/DashboardTab.js_research.md)
