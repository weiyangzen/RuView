# model.service.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`model.service.js` 是 WiFi-DensePose UI 的模型管理服务，负责与后端模型 API 交互，管理模型加载/卸载、LoRA 配置文件激活以及模型生命周期事件。

### 1.2 核心职责
- **模型列表管理**: 获取可用模型列表
- **模型生命周期**: 加载、卸载、删除模型
- **活跃模型追踪**: 维护当前活跃模型状态
- **LoRA 配置管理**: 支持 LoRA (Low-Rank Adaptation) 配置文件激活和查询
- **事件通知**: 通过事件机制通知模型状态变更

### 1.3 使用场景
- 训练标签页的模型管理面板
- 模型切换时的加载/卸载操作
- LoRA 微调的配置文件管理
- 模型状态实时同步

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `listModels()` | 获取所有可用模型列表 |
| `getModel(id)` | 获取特定模型详情 |
| `loadModel(modelId)` | 加载指定模型到内存 |
| `unloadModel()` | 卸载当前活跃模型 |
| `getActiveModel()` | 查询当前活跃模型 |
| `activateLoraProfile()` | 激活指定的 LoRA 配置文件 |
| `getLoraProfiles()` | 获取所有可用 LoRA 配置文件 |
| `deleteModel(id)` | 删除指定模型 |
| `on/off/emit()` | 事件订阅/取消/触发机制 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 模型加载流程
```
1. 调用 loadModel(modelId)
2. 发送 POST /api/v1/models/load 请求
3. 更新 activeModel 状态
4. 触发 'model-loaded' 事件
5. 返回服务器响应
```

#### LoRA 激活流程
```
1. 调用 activateLoraProfile(modelId, profileName)
2. 发送 POST /api/v1/models/lora/activate 请求
3. 触发 'lora-activated' 事件
4. 返回服务器响应
```

#### 事件订阅流程
```
1. 调用 on(event, callback)
2. 将 callback 添加到 listeners[event] 数组
3. 返回 unsubscribe 函数
4. emit(event, data) 时遍历调用所有回调
```

### 3.2 数据结构

#### ModelService 类结构
```javascript
{
  activeModel: { model_id: string } | null,  // 当前活跃模型
  listeners: { [event]: Function[] },        // 事件监听器映射
  logger: { debug, info, warn, error }       // 日志记录器
}
```

#### 支持的事件类型
| 事件 | 触发时机 | 数据 |
|------|----------|------|
| `model-loaded` | 模型加载成功 | `{ model_id }` |
| `model-unloaded` | 模型卸载成功 | `{}` |
| `lora-activated` | LoRA 配置激活 | `{ model_id, profile }` |

#### API 端点映射
| 方法 | 端点 | HTTP 方法 |
|------|------|-----------|
| `listModels()` | `/api/v1/models` | GET |
| `getModel(id)` | `/api/v1/models/{id}` | GET |
| `loadModel()` | `/api/v1/models/load` | POST |
| `unloadModel()` | `/api/v1/models/unload` | POST |
| `getActiveModel()` | `/api/v1/models/active` | GET |
| `activateLoraProfile()` | `/api/v1/models/lora/activate` | POST |
| `getLoraProfiles()` | `/api/v1/models/lora/profiles` | GET |
| `deleteModel(id)` | `/api/v1/models/{id}` | DELETE |

### 3.3 错误处理

所有 API 方法遵循统一的错误处理模式：
```javascript
try {
  const data = await apiService.xxx(...);
  this.logger.info('Success', { ... });
  return data;
} catch (error) {
  this.logger.error('Failed', { error: error.message });
  throw error;  // 向上传播
}
```

特殊处理：`getActiveModel()` 对 404 状态码特殊处理，返回 `null` 而非抛出错误。

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/model.service.js`

### 4.2 依赖关系
```
model.service.js
└── api.service.js (apiService)
```

### 4.3 被调用方
```
ModelPanel.js       → modelService.loadModel(), getLoraProfiles(), etc.
TrainingPanel.js    → modelService (可能使用)
```

### 4.4 关键代码片段

#### 事件系统实现（行 24-42）
```javascript
on(event, callback) {
  if (!this.listeners[event]) {
    this.listeners[event] = [];
  }
  this.listeners[event].push(callback);
  return () => this.off(event, callback);
}

emit(event, data) {
  if (!this.listeners[event]) return;
  this.listeners[event].forEach(cb => {
    try { cb(data); } catch (err) { this.logger.error('Listener error', { event, err }); }
  });
}
```

#### 日志记录器（行 13-20）
```javascript
createLogger() {
  return {
    debug: (...args) => console.debug('[MODEL-DEBUG]', new Date().toISOString(), ...args),
    info: (...args) => console.info('[MODEL-INFO]', new Date().toISOString(), ...args),
    warn: (...args) => console.warn('[MODEL-WARN]', new Date().toISOString(), ...args),
    error: (...args) => console.error('[MODEL-ERROR]', new Date().toISOString(), ...args)
  };
}
```

#### 404 特殊处理（行 93-106）
```javascript
async getActiveModel() {
  try {
    const data = await apiService.get('/api/v1/models/active');
    this.activeModel = data || null;
    return this.activeModel;
  } catch (error) {
    if (error.status === 404) {
      this.activeModel = null;
      return null;
    }
    this.logger.error('Failed to get active model', { error: error.message });
    throw error;
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 路径 |
|------|------|------|
| `apiService` | 执行 HTTP 请求 | `./api.service.js` |

### 5.2 后端交互

#### 模型管理 API
- **基础路径**: `/api/v1/models`
- **认证**: 需要（部分操作）
- **响应格式**: JSON

#### LoRA 支持
LoRA (Low-Rank Adaptation) 是一种参数高效的微调技术，允许在不修改基础模型的情况下注入领域特定知识。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 事件监听器内存泄漏
- **问题**: 如果组件卸载时未调用返回的 unsubscribe 函数，监听器会持续存在
- **影响**: 内存泄漏，且回调可能操作已卸载的组件
- **建议**: 在组件 dispose 中确保取消订阅，或使用 WeakRef

#### 风险 2: 并发操作冲突
- **问题**: 没有机制防止并发加载多个模型
- **影响**: 可能导致状态不一致或后端错误
- **建议**: 添加加载状态锁或队列

#### 风险 3: activeModel 状态同步问题
- **问题**: activeModel 在客户端维护，可能与服务器实际状态不一致
- **影响**: UI 显示与实际状态不符
- **建议**: 定期同步或添加状态验证

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| 加载不存在的模型 | 抛出错误 | ✅ 合理 |
| 卸载时已无活跃模型 | 正常执行，emit 事件 | ⚠️ 添加警告日志 |
| 删除当前活跃模型 | 允许删除 | ⚠️ 先卸载再删除 |
| LoRA 激活失败 | 抛出错误 | ✅ 合理 |
| 网络超时 | 抛出错误 | ✅ 合理 |

### 6.3 改进建议

#### 建议 1: 添加加载状态管理
```javascript
this.loadingState = {
  loading: false,
  operation: null,  // 'load', 'unload', 'delete'
  modelId: null
};

async loadModel(modelId) {
  if (this.loadingState.loading) {
    throw new Error('Another operation in progress');
  }
  this.loadingState = { loading: true, operation: 'load', modelId };
  try {
    // ... 加载逻辑
  } finally {
    this.loadingState.loading = false;
  }
}
```

#### 建议 2: 添加模型缓存
```javascript
// 缓存模型列表，减少重复请求
this._modelsCache = null;
this._cacheExpiry = 0;

async listModels(useCache = true) {
  if (useCache && this._modelsCache && Date.now() < this._cacheExpiry) {
    return this._modelsCache;
  }
  const data = await apiService.get('/api/v1/models');
  this._modelsCache = data;
  this._cacheExpiry = Date.now() + 60000; // 1 分钟缓存
  return data;
}
```

#### 建议 3: 添加批量操作支持
```javascript
async deleteModels(modelIds) {
  const results = await Promise.allSettled(
    modelIds.map(id => this.deleteModel(id))
  );
  return results.map((r, i) => ({
    modelId: modelIds[i],
    success: r.status === 'fulfilled',
    error: r.status === 'rejected' ? r.reason : null
  }));
}
```

#### 建议 4: 添加模型验证
```javascript
async validateModel(modelId) {
  try {
    const model = await this.getModel(modelId);
    return {
      valid: true,
      model
    };
  } catch (error) {
    return {
      valid: false,
      error: error.message
    };
  }
}
```

#### 建议 5: 添加进度事件（用于大模型）
```javascript
// 如果后端支持进度通知
connectProgressStream() {
  const ws = new WebSocket('/ws/model/progress');
  ws.onmessage = (e) => {
    const data = JSON.parse(e.data);
    this.emit('progress', data);
  };
}
```

### 6.4 测试覆盖
- **当前**: 无直接单元测试
- **建议**: 添加 Mock apiService 的单元测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加 LoRA 支持 | - |
| 2024 | 添加事件系统 | - |

---

## 8. 相关文档

- [api.service.js 研究](./api.service.js_research.md)
- [training.service.js 研究](./training.service.js_research.md)
- [ModelPanel.js 研究](../components/ModelPanel.js_research.md)
