# training.service.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`training.service.js` 是 WiFi-DensePose UI 的训练管理服务，负责管理模型训练生命周期、训练进度流和 CSI 数据录制。它提供完整的训练流程控制和录制数据管理功能。

### 1.2 核心职责
- **训练生命周期管理**: 启动、停止、查询训练状态
- **训练模式支持**: 支持标准训练、预训练、LoRA 微调
- **进度流监控**: WebSocket 实时接收训练进度
- **录制管理**: CSI 数据录制的启动、停止、列表、删除
- **事件通知**: 通过事件机制通知训练状态变更

### 1.3 使用场景
- 训练标签页的训练控制面板
- 模型微调（LoRA）配置
- CSI 数据采集和录制管理
- 训练进度实时监控

---

## 2. 功能点目的

### 2.1 训练 API 方法

| 方法 | 目的 |
|------|------|
| `startTraining(config)` | 启动标准训练 |
| `stopTraining()` | 停止当前训练 |
| `getTrainingStatus()` | 获取训练状态 |
| `startPretraining(config)` | 启动预训练 |
| `startLoraTraining(config)` | 启动 LoRA 微调训练 |

### 2.2 录制 API 方法

| 方法 | 目的 |
|------|------|
| `listRecordings()` | 获取所有录制列表 |
| `startRecording(config)` | 启动 CSI 数据录制 |
| `stopRecording()` | 停止录制 |
| `deleteRecording(id)` | 删除指定录制 |

### 2.3 WebSocket 进度流

| 方法 | 目的 |
|------|------|
| `connectProgressStream()` | 连接训练进度 WebSocket |
| `disconnectProgressStream()` | 断开进度流 |

### 2.4 事件系统

| 事件 | 触发时机 |
|------|----------|
| `training-started` | 训练启动成功 |
| `training-stopped` | 训练停止成功 |
| `recording-started` | 录制启动成功 |
| `recording-stopped` | 录制停止成功 |
| `progress` | 收到进度更新 |
| `progress-connected` | 进度流连接成功 |
| `progress-disconnected` | 进度流断开 |
| `progress-error` | 进度流错误 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 启动训练流程
```
1. 调用 startTraining(config)
2. 发送 POST /api/v1/train/start 请求
3. 触发 'training-started' 事件
4. 返回服务器响应
```

#### 连接进度流流程
```
1. 调用 connectProgressStream()
2. 检查是否已有连接
3. 构建 WebSocket URL: /ws/train/progress
4. 创建 WebSocket 连接
5. 设置事件处理器（onopen, onmessage, onerror, onclose）
6. 触发相应事件
```

#### 录制管理流程
```
1. 调用 startRecording(config)
2. 发送 POST /api/v1/recording/start 请求
3. 触发 'recording-started' 事件
4. 返回录制信息
```

### 3.2 数据结构

#### TrainingService 类结构
```javascript
{
  progressSocket: WebSocket | null,  // 进度流连接
  listeners: { [event]: Function[] }, // 事件监听器
  logger: { debug, info, warn, error } // 日志记录器
}
```

#### 训练配置结构
```javascript
{
  // 标准训练配置
  epochs?: number,
  batch_size?: number,
  learning_rate?: number,
  // ... 其他训练参数
}
```

#### 录制配置结构
```javascript
{
  duration?: number,      // 录制时长（秒）
  label?: string,         // 录制标签
  metadata?: object       // 额外元数据
}
```

#### 进度数据结构（预期）
```javascript
{
  epoch: number,          // 当前轮次
  total_epochs: number,   // 总轮次
  loss: number,           // 当前损失
  accuracy?: number,      // 当前准确率
  progress: number,       // 总进度 (0-1)
  eta_seconds?: number    // 预计剩余时间
}
```

### 3.3 API 端点映射

| 方法 | 端点 | HTTP 方法 |
|------|------|-----------|
| `startTraining()` | `/api/v1/train/start` | POST |
| `stopTraining()` | `/api/v1/train/stop` | POST |
| `getTrainingStatus()` | `/api/v1/train/status` | GET |
| `startPretraining()` | `/api/v1/train/pretrain` | POST |
| `startLoraTraining()` | `/api/v1/train/lora` | POST |
| `listRecordings()` | `/api/v1/recording/list` | GET |
| `startRecording()` | `/api/v1/recording/start` | POST |
| `stopRecording()` | `/api/v1/recording/stop` | POST |
| `deleteRecording(id)` | `/api/v1/recording/{id}` | DELETE |

### 3.4 WebSocket 端点

| 功能 | 端点 |
|------|------|
| 训练进度流 | `/ws/train/progress` |

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/training.service.js`

### 4.2 依赖关系
```
training.service.js
├── api.config.js (buildWsUrl)
└── api.service.js (apiService)
```

### 4.3 被调用方
```
TrainingPanel.js    → trainingService.startTraining(), connectProgressStream(), etc.
```

### 4.4 关键代码片段

#### 事件系统实现（行 25-43）
```javascript
on(event, callback) {
  if (!this.listeners[event]) {
    this.listeners[event] = [];
  }
  this.listeners[event].push(callback);
  return () => this.off(event, callback);
}

off(event, callback) {
  if (!this.listeners[event]) return;
  this.listeners[event] = this.listeners[event].filter(cb => cb !== callback);
}

emit(event, data) {
  if (!this.listeners[event]) return;
  this.listeners[event].forEach(cb => {
    try { cb(data); } catch (err) { this.logger.error('Listener error', { event, err }); }
  });
}
```

#### 进度流连接（行 156-194）
```javascript
connectProgressStream() {
  if (this.progressSocket) {
    this.logger.warn('Progress stream already connected');
    return this.progressSocket;
  }

  const url = buildWsUrl('/ws/train/progress');
  this.logger.info('Connecting progress stream', { url });

  const ws = new WebSocket(url);

  ws.onopen = () => {
    this.logger.info('Progress stream connected');
    this.emit('progress-connected', {});
  };

  ws.onmessage = (event) => {
    try {
      const data = JSON.parse(event.data);
      this.emit('progress', data);
    } catch (err) {
      this.logger.warn('Failed to parse progress message', { error: err.message });
    }
  };

  ws.onerror = (error) => {
    this.logger.error('Progress stream error', { error });
    this.emit('progress-error', { error });
  };

  ws.onclose = () => {
    this.logger.info('Progress stream disconnected');
    this.progressSocket = null;
    this.emit('progress-disconnected', {});
  };

  this.progressSocket = ws;
  return ws;
}
```

#### 录制列表（行 107-115）
```javascript
async listRecordings() {
  try {
    const data = await apiService.get('/api/v1/recording/list');
    return data?.recordings ?? [];
  } catch (error) {
    this.logger.error('Failed to list recordings', { error: error.message });
    throw error;
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 路径 |
|------|------|------|
| `buildWsUrl` | 构建 WebSocket URL | `../config/api.config.js` |
| `apiService` | 执行 HTTP 请求 | `./api.service.js` |

### 5.2 后端交互

#### 训练 API
- **基础路径**: `/api/v1/train/*`
- **认证**: 需要

#### 录制 API
- **基础路径**: `/api/v1/recording/*`
- **认证**: 需要

#### WebSocket 进度流
- **路径**: `/ws/train/progress`
- **协议**: WebSocket + JSON

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 进度流无重连机制
- **问题**: WebSocket 断开后不会自动重连
- **影响**: 网络中断后需要手动重新连接
- **建议**: 添加自动重连机制，类似 websocket.service.js

#### 风险 2: 并发训练操作
- **问题**: 没有机制防止并发启动多个训练任务
- **影响**: 可能导致后端资源冲突
- **建议**: 添加训练状态检查或客户端锁

#### 风险 3: 录制删除无确认
- **问题**: `deleteRecording` 直接执行删除，无二次确认
- **影响**: 误操作可能导致数据丢失
- **建议**: 在 UI 层添加确认对话框（已在 UI 实现）

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| 重复连接进度流 | 返回已有连接 | ✅ 合理 |
| 断开未连接流 | 静默处理 | ✅ 合理 |
| 解析无效进度消息 | 警告日志，忽略 | ✅ 合理 |
| 训练已在运行时启动 | 后端处理 | ⚠️ 添加状态检查 |
| 录制列表为空 | 返回空数组 | ✅ 合理 |

### 6.3 改进建议

#### 建议 1: 添加自动重连
```javascript
// 添加重连配置
this._reconnectConfig = {
  maxAttempts: 5,
  delays: [1000, 2000, 4000, 8000, 16000]
};

// 在 onclose 中触发重连
ws.onclose = () => {
  this.progressSocket = null;
  this.emit('progress-disconnected', {});
  this._scheduleReconnect();
};
```

#### 建议 2: 添加训练状态缓存
```javascript
// 缓存训练状态，减少重复查询
this._trainingStatus = null;
this._statusExpiry = 0;

async getTrainingStatus(useCache = true) {
  if (useCache && this._trainingStatus && Date.now() < this._statusExpiry) {
    return this._trainingStatus;
  }
  const data = await apiService.get('/api/v1/train/status');
  this._trainingStatus = data;
  this._statusExpiry = Date.now() + 5000; // 5 秒缓存
  return data;
}
```

#### 建议 3: 添加批量录制操作
```javascript
async deleteRecordings(ids) {
  const results = await Promise.allSettled(
    ids.map(id => this.deleteRecording(id))
  );
  return results.map((r, i) => ({
    id: ids[i],
    success: r.status === 'fulfilled',
    error: r.status === 'rejected' ? r.reason : null
  }));
}
```

#### 建议 4: 添加训练历史记录
```javascript
// 持久化训练历史到 localStorage
this._trainingHistory = JSON.parse(localStorage.getItem('training_history') || '[]');

addTrainingHistory(record) {
  this._trainingHistory.push({
    ...record,
    timestamp: Date.now()
  });
  localStorage.setItem('training_history', JSON.stringify(
    this._trainingHistory.slice(-100) // 保留最近 100 条
  ));
}
```

#### 建议 5: 添加进度预测
```javascript
// 基于历史进度预测完成时间
predictCompletion(progressData) {
  const { epoch, total_epochs, elapsed_seconds } = progressData;
  const rate = epoch / elapsed_seconds; // epochs per second
  const remaining = (total_epochs - epoch) / rate;
  return {
    estimated_completion: Date.now() + remaining * 1000,
    confidence: this._calculateConfidence(rate)
  };
}
```

### 6.4 测试覆盖
- **当前**: 无直接单元测试
- **建议**: 添加 Mock apiService 和 WebSocket 测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加 LoRA 训练支持 | - |
| 2024 | 添加录制管理 | - |

---

## 8. 相关文档

- [api.service.js 研究](./api.service.js_research.md)
- [model.service.js 研究](./model.service.js_research.md)
- [TrainingPanel.js 研究](../components/TrainingPanel.js_research.md)
