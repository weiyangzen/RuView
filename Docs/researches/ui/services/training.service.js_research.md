# training.service.js 深度研究文档

## 场景与职责

`TrainingService` 是 WiFi-DensePose UI 的模型训练管理服务，负责管理模型训练生命周期、训练进度监控和 CSI 数据录制。它支持多种训练模式（标准训练、预训练、LoRA 微调）和录制管理功能。

**核心职责：**
1. **训练生命周期管理** - 启动/停止训练任务
2. **训练模式支持** - 标准训练、预训练、LoRA 微调
3. **进度监控** - WebSocket 实时获取训练进度
4. **CSI 录制管理** - 启动/停止/删除 CSI 数据录制
5. **事件通知** - 训练状态变化的事件发布-订阅

---

## 功能点目的

### 1. 多模式训练支持
- **目的**：支持不同的模型训练场景
- **实现**：
  - `startTraining()` - 标准训练流程
  - `startPretraining()` - 预训练（在大数据集上）
  - `startLoraTraining()` - LoRA 低秩适配微调
- **价值**：灵活适应不同训练需求，从通用到专用

### 2. 实时进度监控
- **目的**：让用户实时了解训练进展
- **实现**：
  - WebSocket 连接 `/ws/train/progress`
  - 事件发射：`progress`, `progress-connected`, `progress-error`
- **价值**：用户体验，及时发现训练问题

### 3. CSI 数据录制
- **目的**：采集 WiFi CSI 数据用于训练
- **实现**：
  - `startRecording()` - 开始录制
  - `stopRecording()` - 停止录制
  - `listRecordings()` - 查看录制列表
  - `deleteRecording()` - 删除录制
- **价值**：数据采集、数据集构建、实验复现

### 4. 结构化事件系统
- **目的**：解耦训练操作与 UI 更新
- **实现**：
  - 自定义事件发射器
  - 事件类型：`training-started`, `training-stopped`, `recording-started`, `recording-stopped`, `progress`
- **价值**：UI 组件可订阅训练事件实现自动刷新

---

## 具体技术实现

### 关键流程

#### 1. 训练启动流程
```
startTraining(config)
  ↓
记录日志 'Starting training'
  ↓
POST /api/v1/train/start { config }
  ↓
发射 'training-started' 事件
  ↓
返回响应数据
```

#### 2. 进度流连接流程
```
connectProgressStream()
  ↓
检查是否已连接
  ↓
buildWsUrl('/ws/train/progress')
  ↓
创建 WebSocket
  ↓
onopen: 发射 'progress-connected'
  ↓
onmessage: 解析 JSON，发射 'progress' 事件
  ↓
onerror: 发射 'progress-error'
  ↓
onclose: 清理，发射 'progress-disconnected'
```

#### 3. 录制管理流程
```
startRecording(config)
  ↓
POST /api/v1/recording/start { config }
  ↓
发射 'recording-started'
  ↓
返回响应

stopRecording()
  ↓
POST /api/v1/recording/stop
  ↓
发射 'recording-stopped'
  ↓
返回响应
```

### 数据结构

#### TrainingService 实例状态
```javascript
{
  progressSocket: WebSocket | null,    // 进度 WebSocket
  listeners: { [event: string]: Function[] },  // 事件监听器
  logger: {                            // 日志对象
    debug: Function,
    info: Function,
    warn: Function,
    error: Function
  }
}
```

#### 训练配置对象
```javascript
{
  model_id?: string,           // 要训练的模型
  dataset_id?: string,         // 数据集 ID
  epochs?: number,             // 训练轮数
  batch_size?: number,         // 批次大小
  learning_rate?: number,      // 学习率
  lora_rank?: number,          // LoRA 秩
  lora_alpha?: number,         // LoRA alpha
  // ... 其他训练参数
}
```

#### 录制配置对象
```javascript
{
  duration?: number,           // 录制时长（秒）
  zone_id?: string,           // 录制区域
  label?: string,             // 录制标签
  metadata?: object           // 额外元数据
}
```

#### 进度事件数据格式
```javascript
{
  epoch: number,              // 当前轮次
  total_epochs: number,       // 总轮次
  batch: number,              // 当前批次
  total_batches: number,      // 总批次
  loss: number,               // 当前损失
  accuracy?: number,          // 当前准确率
  learning_rate: number,      // 当前学习率
  elapsed_time: number,       // 已用时间（秒）
  estimated_remaining: number // 预计剩余时间（秒）
}
```

### API 端点映射

| 方法 | 端点 | HTTP 方法 | 说明 |
|------|------|-----------|------|
| `startTraining(config)` | `/api/v1/train/start` | POST | 启动训练 |
| `stopTraining()` | `/api/v1/train/stop` | POST | 停止训练 |
| `getTrainingStatus()` | `/api/v1/train/status` | GET | 获取训练状态 |
| `startPretraining(config)` | `/api/v1/train/pretrain` | POST | 启动预训练 |
| `startLoraTraining(config)` | `/api/v1/train/lora` | POST | 启动 LoRA 训练 |
| `listRecordings()` | `/api/v1/recording/list` | GET | 获取录制列表 |
| `startRecording(config)` | `/api/v1/recording/start` | POST | 开始录制 |
| `stopRecording()` | `/api/v1/recording/stop` | POST | 停止录制 |
| `deleteRecording(id)` | `/api/v1/recording/{id}` | DELETE | 删除录制 |

### WebSocket 端点
| 类型 | 端点 | 说明 |
|------|------|------|
| 进度流 | `/ws/train/progress` | 训练进度实时推送 |

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/training.service.js`
- **类**: `TrainingService`
- **单例导出**: `trainingService`

### 依赖文件
| 文件路径 | 用途 |
|----------|------|
| `../config/api.config.js` | WebSocket URL 构建 |
| `./api.service.js` | HTTP 请求执行 |

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 7-11 | 初始化状态 |
| `createLogger()` | 14-21 | 创建日志对象 |
| `on(event, callback)` | 25-31 | 订阅事件 |
| `off(event, callback)` | 33-36 | 取消订阅 |
| `emit(event, data)` | 38-43 | 发射事件 |
| `startTraining()` | 47-57 | 启动训练 |
| `stopTraining()` | 59-69 | 停止训练 |
| `getTrainingStatus()` | 71-79 | 获取训练状态 |
| `startPretraining()` | 81-91 | 启动预训练 |
| `startLoraTraining()` | 93-103 | 启动 LoRA 训练 |
| `listRecordings()` | 107-115 | 获取录制列表 |
| `startRecording()` | 117-127 | 开始录制 |
| `stopRecording()` | 129-139 | 停止录制 |
| `deleteRecording()` | 141-152 | 删除录制 |
| `connectProgressStream()` | 156-194 | 连接进度流 |
| `disconnectProgressStream()` | 196-201 | 断开进度流 |
| `dispose()` | 203-207 | 清理资源 |

### 调用方
- `TrainingPanel.js` - 训练管理面板
- `SettingsPanel.js` - 训练设置
- `DashboardTab.js` - 训练状态显示

---

## 依赖与外部交互

### 外部依赖

#### 1. API_CONFIG (api.config.js)
```javascript
{
  // buildWsUrl 函数用于构建 WebSocket URL
}
```

#### 2. apiService (api.service.js)
```javascript
{
  get(endpoint): Promise<object>,
  post(endpoint, data): Promise<object>,
  delete(endpoint): Promise<object>
}
```

### 浏览器 API
- `WebSocket` - WebSocket 连接
- `JSON.parse()` - 消息解析
- `console.debug/info/warn/error` - 日志输出
- `Date.toISOString()` - 时间戳
- `encodeURIComponent()` - URL 编码

### 后端交互
- **协议**: HTTP REST + WebSocket
- **基础路径**: `/api/v1/train`, `/api/v1/recording`
- **数据格式**: JSON
- **认证**: 通过 apiService 的 Token 机制

---

## 风险、边界与改进建议

### 已知风险

#### 1. 进度流无重连机制
**风险**: WebSocket 断开后不会自动重连
```javascript
// 行 156-194
connectProgressStream() {
  // ...
  ws.onclose = () => {
    this.progressSocket = null;
    this.emit('progress-disconnected', {});
    // 无自动重连逻辑
  };
}
```
**影响**: 训练过程中断网可能导致进度监控丢失
**建议**: 添加自动重连机制，类似 pose.service.js

#### 2. 事件监听器异常未隔离
**风险**: 某个监听器抛出异常会影响其他监听器
```javascript
// 行 38-43
emit(event, data) {
  if (!this.listeners[event]) return;
  this.listeners[event].forEach(cb => {
    try { cb(data); } catch (err) { this.logger.error('Listener error', { event, err }); }
  });
}
```
**影响**: 虽然异常被捕获，但问题监听器持续报错
**建议**: 添加监听器健康检查

#### 3. 无训练任务队列
**风险**: 同时启动多个训练任务可能导致资源冲突
```javascript
// 直接调用 API，无本地状态检查
async startTraining(config) {
  return apiService.post('/api/v1/train/start', config);
}
```
**影响**: 后端可能返回 409 冲突错误
**建议**: 添加本地训练状态跟踪

#### 4. 录制删除无确认
**风险**: `deleteRecording` 直接调用 API，无二次确认
```javascript
// 行 141-152
async deleteRecording(id) {
  return apiService.delete(`/api/v1/recording/${encodeURIComponent(id)}`);
}
```
**影响**: 误操作可能导致数据丢失
**建议**: UI 层添加确认对话框（已在 UI 层处理，但服务层也可添加保护）

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 训练已在运行时启动新训练 | 后端返回 409 | ✅ 后端处理 |
| 未录制时停止录制 | 后端返回 404 | ✅ 后端处理 |
| 进度流连接失败 | 发射 error 事件 | ✅ 合理 |
| 删除不存在的录制 | 后端返回 404 | ✅ 后端处理 |
| WebSocket 消息解析失败 | 警告日志 | ✅ 合理 |
| 组件卸载时未 disconnect | 内存泄漏 | ❌ 需确保调用 dispose |

### 改进建议

#### 1. 添加进度流自动重连
```javascript
constructor() {
  // ... 现有代码 ...
  this._progressReconnectAttempts = 0;
  this._maxProgressReconnectAttempts = 5;
  this._progressReconnectDelays = [1000, 2000, 4000, 8000, 16000];
}

connectProgressStream() {
  // ... 现有连接逻辑 ...
  
  ws.onclose = () => {
    this.logger.info('Progress stream disconnected');
    this.progressSocket = null;
    this.emit('progress-disconnected', {});
    
    // 自动重连
    if (this._progressReconnectAttempts < this._maxProgressReconnectAttempts) {
      const delay = this._progressReconnectDelays[this._progressReconnectAttempts];
      this._progressReconnectAttempts++;
      
      this.logger.info(`Reconnecting progress stream in ${delay}ms`);
      setTimeout(() => this.connectProgressStream(), delay);
    } else {
      this.logger.error('Max progress stream reconnect attempts reached');
      this.emit('progress-reconnect-failed', {});
    }
  };
  
  ws.onopen = () => {
    this._progressReconnectAttempts = 0;  // 重置计数
    // ... 现有逻辑 ...
  };
}
```

#### 2. 添加训练状态跟踪
```javascript
constructor() {
  // ... 现有代码 ...
  this._trainingState = 'idle';  // idle, training, pretraining, lora_training
  this._currentTrainingId = null;
}

async startTraining(config) {
  if (this._trainingState !== 'idle') {
    throw new Error(`Cannot start training: currently ${this._trainingState}`);
  }
  
  try {
    this._trainingState = 'training';
    const data = await apiService.post('/api/v1/train/start', config);
    this._currentTrainingId = data.training_id;
    this.emit('training-started', data);
    return data;
  } catch (error) {
    this._trainingState = 'idle';
    throw error;
  }
}

async stopTraining() {
  if (this._trainingState === 'idle') {
    console.warn('No training to stop');
    return null;
  }
  
  try {
    const data = await apiService.post('/api/v1/train/stop', {});
    this._trainingState = 'idle';
    this._currentTrainingId = null;
    this.emit('training-stopped', data);
    return data;
  } catch (error) {
    // 即使停止失败，也尝试重置状态
    this._trainingState = 'idle';
    throw error;
  }
}

get trainingState() {
  return this._trainingState;
}
```

#### 3. 添加录制状态跟踪
```javascript
constructor() {
  // ... 现有代码 ...
  this._recordingState = 'idle';  // idle, recording
  this._currentRecordingId = null;
}

async startRecording(config) {
  if (this._recordingState === 'recording') {
    throw new Error('Recording already in progress');
  }
  
  try {
    const data = await apiService.post('/api/v1/recording/start', config);
    this._recordingState = 'recording';
    this._currentRecordingId = data.recording_id;
    this.emit('recording-started', data);
    return data;
  } catch (error) {
    this._recordingState = 'idle';
    throw error;
  }
}

async stopRecording() {
  if (this._recordingState === 'idle') {
    console.warn('No recording to stop');
    return null;
  }
  
  try {
    const data = await apiService.post('/api/v1/recording/stop', {});
    this._recordingState = 'idle';
    this._currentRecordingId = null;
    this.emit('recording-stopped', data);
    return data;
  } catch (error) {
    this._recordingState = 'idle';
    throw error;
  }
}
```

#### 4. 提供 React Hook 封装
```javascript
// training.hooks.js
import { useEffect, useState, useCallback } from 'react';
import { trainingService } from '../services/training.service.js';

export function useTraining() {
  const [status, setStatus] = useState(null);
  const [progress, setProgress] = useState(null);
  const [isTraining, setIsTraining] = useState(false);
  
  useEffect(() => {
    // 获取初始状态
    trainingService.getTrainingStatus().then(setStatus);
    
    // 订阅事件
    const unsubStart = trainingService.on('training-started', () => {
      setIsTraining(true);
      trainingService.connectProgressStream();
    });
    
    const unsubStop = trainingService.on('training-stopped', () => {
      setIsTraining(false);
      setProgress(null);
      trainingService.disconnectProgressStream();
    });
    
    const unsubProgress = trainingService.on('progress', setProgress);
    
    return () => {
      unsubStart();
      unsubStop();
      unsubProgress();
      trainingService.disconnectProgressStream();
    };
  }, []);
  
  const startTraining = useCallback((config) => {
    return trainingService.startTraining(config);
  }, []);
  
  return { status, progress, isTraining, startTraining, stopTraining: trainingService.stopTraining };
}

export function useRecordings() {
  const [recordings, setRecordings] = useState([]);
  const [isRecording, setIsRecording] = useState(false);
  
  const refresh = useCallback(async () => {
    const data = await trainingService.listRecordings();
    setRecordings(data);
  }, []);
  
  useEffect(() => {
    refresh();
    
    const unsubStart = trainingService.on('recording-started', () => setIsRecording(true));
    const unsubStop = trainingService.on('recording-stopped', () => {
      setIsRecording(false);
      refresh();
    });
    
    return () => {
      unsubStart();
      unsubStop();
    };
  }, [refresh]);
  
  return { recordings, isRecording, refresh, startRecording: trainingService.startRecording, stopRecording: trainingService.stopRecording };
}
```

#### 5. 添加批量录制操作
```javascript
async deleteRecordings(ids) {
  const results = await Promise.allSettled(
    ids.map(id => this.deleteRecording(id))
  );
  
  return {
    succeeded: results.filter(r => r.status === 'fulfilled').length,
    failed: results.filter(r => r.status === 'rejected').length,
    errors: results
      .map((r, i) => r.status === 'rejected' ? { id: ids[i], error: r.reason } : null)
      .filter(Boolean)
  };
}
```

### 测试覆盖
- **单元测试**: 无直接测试
- **建议测试**: 
  - 训练启动/停止流程
  - 进度流连接/断开
  - 录制管理
  - 事件系统

### 性能考虑
- **WebSocket 连接**: 训练期间保持长连接
- **进度事件频率**: 取决于后端推送频率
- **录制存储**: 大文件录制可能影响存储
