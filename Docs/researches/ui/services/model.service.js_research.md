# model.service.js 深度研究文档

## 场景与职责

`ModelService` 是 WiFi-DensePose UI 的 AI 模型管理服务，负责模型生命周期管理、LoRA（Low-Rank Adaptation）配置和模型推理相关操作。它是连接前端 UI 与后端 ML 模型服务的桥梁。

**核心职责：**
1. **模型列表管理** - 获取可用模型列表和详情
2. **模型加载/卸载** - 控制模型在内存中的生命周期
3. **LoRA 配置管理** - 管理低秩适配配置文件
4. **事件通知** - 模型状态变化的事件发布-订阅
5. **日志记录** - 结构化日志输出便于调试

---

## 功能点目的

### 1. 模型生命周期管理
- **目的**：控制模型加载、激活和卸载，优化内存使用
- **实现**：
  - `loadModel(modelId)` - 加载指定模型到内存
  - `unloadModel()` - 释放当前模型
  - `getActiveModel()` - 查询当前激活模型
- **价值**：支持多模型切换，避免同时加载多个大模型

### 2. LoRA（Low-Rank Adaptation）支持
- **目的**：支持轻量级模型微调配置
- **实现**：
  - `activateLoraProfile()` - 激活特定 LoRA 配置
  - `getLoraProfiles()` - 获取可用 LoRA 配置列表
- **价值**：允许用户切换不同的模型行为（如不同场景、不同人物特征）

### 3. 事件驱动架构
- **目的**：解耦模型操作与 UI 更新
- **实现**：
  - 自定义事件发射器（`on/off/emit`）
  - 事件类型：`model-loaded`, `model-unloaded`, `lora-activated`
- **价值**：UI 组件可订阅模型事件实现自动刷新

### 4. 结构化日志
- **目的**：统一的日志格式便于调试和监控
- **实现**：
  - 带时间戳的前缀日志
  - 分级日志（debug/info/warn/error）
  - 上下文信息（如 modelId、error message）
- **价值**：快速定位问题，支持日志聚合分析

---

## 具体技术实现

### 关键流程

#### 1. 模型加载流程
```
loadModel(modelId)
  ↓
记录日志 'Loading model'
  ↓
POST /api/v1/models/load { model_id }
  ↓
更新 activeModel 状态
  ↓
发射 'model-loaded' 事件
  ↓
返回响应数据
```

#### 2. LoRA 配置激活流程
```
activateLoraProfile(modelId, profileName)
  ↓
记录日志 'Activating LoRA profile'
  ↓
POST /api/v1/models/lora/activate { model_id, profile_name }
  ↓
发射 'lora-activated' 事件
  ↓
返回响应数据
```

#### 3. 事件订阅流程
```
on(event, callback)
  ↓
初始化 listeners[event] 数组
  ↓
添加 callback 到数组
  ↓
返回 unsubscribe 函数 () => off(event, callback)
```

### 数据结构

#### ModelService 实例状态
```javascript
{
  activeModel: { model_id: string } | null,  // 当前激活模型
  listeners: { [event: string]: Function[] }, // 事件监听器映射
  logger: {                                  // 日志对象
    debug: Function,
    info: Function,
    warn: Function,
    error: Function
  }
}
```

#### 事件类型定义
```javascript
const EVENTS = {
  MODEL_LOADED: 'model-loaded',       // { model_id: string }
  MODEL_UNLOADED: 'model-unloaded',   // {}
  LORA_ACTIVATED: 'lora-activated'    // { model_id: string, profile: string }
};
```

#### API 响应格式（预期）
```javascript
// listModels 响应
{
  models: [
    { id: 'densepose_v1', name: 'DensePose v1', size: '500MB' },
    { id: 'densepose_v2', name: 'DensePose v2', size: '750MB' }
  ]
}

// getModel 响应
{
  id: 'densepose_v1',
  name: 'DensePose v1',
  architecture: 'ResNet101',
  input_size: [256, 192],
  supported_formats: ['coco', 'densepose']
}

// LoRA profiles 响应
{
  profiles: [
    { name: 'default', description: 'Default configuration' },
    { name: 'indoor', description: 'Optimized for indoor scenes' }
  ]
}
```

### API 端点映射

| 方法 | 端点 | 方法 | 说明 |
|------|------|------|------|
| `listModels()` | `/api/v1/models` | GET | 获取模型列表 |
| `getModel(id)` | `/api/v1/models/{id}` | GET | 获取模型详情 |
| `loadModel(id)` | `/api/v1/models/load` | POST | 加载模型 |
| `unloadModel()` | `/api/v1/models/unload` | POST | 卸载模型 |
| `getActiveModel()` | `/api/v1/models/active` | GET | 获取当前模型 |
| `activateLoraProfile()` | `/api/v1/models/lora/activate` | POST | 激活 LoRA |
| `getLoraProfiles()` | `/api/v1/models/lora/profiles` | GET | 获取 LoRA 列表 |
| `deleteModel(id)` | `/api/v1/models/{id}` | DELETE | 删除模型 |

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/model.service.js`
- **类**: `ModelService`
- **单例导出**: `modelService`

### 依赖文件
| 文件路径 | 用途 |
|----------|------|
| `./api.service.js` | HTTP 请求执行 |

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 6-11 | 初始化状态和日志 |
| `createLogger()` | 13-20 | 创建带前缀的日志对象 |
| `on(event, callback)` | 24-30 | 订阅事件 |
| `off(event, callback)` | 32-35 | 取消订阅 |
| `emit(event, data)` | 37-42 | 发射事件 |
| `listModels()` | 46-55 | 获取模型列表 |
| `getModel(id)` | 57-65 | 获取模型详情 |
| `loadModel(modelId)` | 67-78 | 加载模型 |
| `unloadModel()` | 80-91 | 卸载模型 |
| `getActiveModel()` | 93-106 | 获取当前激活模型 |
| `activateLoraProfile()` | 108-121 | 激活 LoRA 配置 |
| `getLoraProfiles()` | 123-131 | 获取 LoRA 配置列表 |
| `deleteModel(id)` | 133-142 | 删除模型 |
| `dispose()` | 144-148 | 清理资源 |

### 调用方
- `ModelPanel.js` - 模型管理面板 UI
- `SettingsPanel.js` - 设置页面模型选择
- `TrainingPanel.js` - 训练相关模型操作

---

## 依赖与外部交互

### 外部依赖

#### 1. apiService (api.service.js)
```javascript
{
  get(endpoint): Promise<object>,
  post(endpoint, data): Promise<object>,
  delete(endpoint): Promise<object>
}
```

### 浏览器 API
- `console.debug/info/warn/error` - 日志输出
- `Date.toISOString()` - 时间戳
- `encodeURIComponent()` - URL 编码

### 后端交互
- **协议**: HTTP REST
- **基础路径**: `/api/v1/models`
- **数据格式**: JSON
- **认证**: 通过 apiService 的 Token 机制

---

## 风险、边界与改进建议

### 已知风险

#### 1. 404 处理不一致
**风险**: `getActiveModel()` 对 404 有特殊处理，但其他方法没有
```javascript
// 行 93-106
async getActiveModel() {
  try {
    const data = await apiService.get('/api/v1/models/active');
    this.activeModel = data || null;
    return this.activeModel;
  } catch (error) {
    if (error.status === 404) {  // 特殊处理
      this.activeModel = null;
      return null;
    }
    throw error;
  }
}
```
**影响**: 其他方法遇到 404 会抛出异常，行为不一致
**建议**: 统一错误处理策略，或明确文档化各方法的行为差异

#### 2. 事件监听器异常未隔离
**风险**: 某个监听器抛出异常会影响其他监听器
```javascript
// 行 37-42
emit(event, data) {
  if (!this.listeners[event]) return;
  this.listeners[event].forEach(cb => {
    try { cb(data); } catch (err) { this.logger.error('Listener error', { event, err }); }
  });
}
```
**影响**: 虽然异常被捕获，但问题监听器持续报错
**建议**: 添加监听器健康检查，或提供监听器包装器

#### 3. 内存泄漏风险
**风险**: 未正确取消事件订阅
```javascript
// 行 29
return () => this.off(event, callback);  // 需要调用者保存并执行
```
**影响**: 组件卸载后监听器仍存在，可能导致状态更新错误
**建议**: 提供自动清理机制或 React Hook 封装

#### 4. 无加载状态管理
**风险**: 模型加载是异步操作，但没有 loading 状态
```javascript
// loadModel 直接返回 Promise，无内部状态跟踪
async loadModel(modelId) {
  // ... 直接调用 API
}
```
**影响**: UI 无法显示加载中状态，用户可能重复点击
**建议**: 添加 `isLoading` 状态和相应事件

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| 加载不存在的模型 | 抛出异常 | ✅ 合理 |
| 重复加载同一模型 | 再次调用 API | ⚠️ 应检查是否已加载 |
| 卸载未加载的模型 | 调用 API，可能 404 | ⚠️ 应先检查状态 |
| 网络中断 | 抛出异常，activeModel 未更新 | ✅ 合理 |
| 事件名拼写错误 | 静默无响应 | ⚠️ 应警告未知事件 |
| 删除当前激活模型 | 正常删除，但 activeModel 未清理 | ❌ 状态不一致 |

### 改进建议

#### 1. 添加加载状态管理
```javascript
constructor() {
  // ... 现有代码 ...
  this.loadingState = {
    load: false,
    unload: false,
    lora: false
  };
}

async loadModel(modelId) {
  if (this.loadingState.load) {
    throw new Error('Model load already in progress');
  }
  
  if (this.activeModel?.model_id === modelId) {
    this.logger.warn('Model already loaded', { modelId });
    return { status: 'already_loaded' };
  }
  
  this.loadingState.load = true;
  this.emit('loading-start', { operation: 'load', modelId });
  
  try {
    const data = await apiService.post('/api/v1/models/load', { model_id: modelId });
    this.activeModel = { model_id: modelId };
    this.emit('model-loaded', { model_id: modelId });
    return data;
  } finally {
    this.loadingState.load = false;
    this.emit('loading-end', { operation: 'load' });
  }
}

isLoading(operation) {
  return this.loadingState[operation] || false;
}
```

#### 2. 统一错误处理
```javascript
// 创建统一的错误处理装饰器
_handleApiError(error, context) {
  if (error.status === 404) {
    this.logger.warn('Resource not found', { context, error: error.message });
    return null;
  }
  if (error.status === 409) {
    this.logger.warn('Conflict', { context, error: error.message });
    throw new Error(`Conflict: ${error.message}`);
  }
  this.logger.error('API error', { context, error: error.message });
  throw error;
}

async getActiveModel() {
  try {
    const data = await apiService.get('/api/v1/models/active');
    this.activeModel = data || null;
    return this.activeModel;
  } catch (error) {
    return this._handleApiError(error, 'getActiveModel');
  }
}
```

#### 3. 删除模型时清理状态
```javascript
async deleteModel(id) {
  try {
    this.logger.info('Deleting model', { id });
    
    // 如果删除的是当前激活模型，先卸载
    if (this.activeModel?.model_id === id) {
      this.logger.info('Unloading active model before deletion');
      await this.unloadModel();
    }
    
    const data = await apiService.delete(`/api/v1/models/${encodeURIComponent(id)}`);
    this.emit('model-deleted', { model_id: id });
    return data;
  } catch (error) {
    this.logger.error('Failed to delete model', { id, error: error.message });
    throw error;
  }
}
```

#### 4. 提供 React Hook 封装
```javascript
// model.hooks.js
import { useEffect, useState, useCallback } from 'react';
import { modelService } from '../services/model.service.js';

export function useModel() {
  const [activeModel, setActiveModel] = useState(modelService.activeModel);
  const [models, setModels] = useState([]);
  const [loading, setLoading] = useState(false);
  
  useEffect(() => {
    const unsubscribeLoaded = modelService.on('model-loaded', ({ model_id }) => {
      setActiveModel({ model_id });
      setLoading(false);
    });
    
    const unsubscribeUnloaded = modelService.on('model-unloaded', () => {
      setActiveModel(null);
      setLoading(false);
    });
    
    // 加载初始列表
    modelService.listModels().then(data => setModels(data?.models || []));
    modelService.getActiveModel().then(data => setActiveModel(data));
    
    return () => {
      unsubscribeLoaded();
      unsubscribeUnloaded();
    };
  }, []);
  
  const loadModel = useCallback(async (modelId) => {
    setLoading(true);
    try {
      return await modelService.loadModel(modelId);
    } finally {
      setLoading(false);
    }
  }, []);
  
  return { activeModel, models, loading, loadModel, unloadModel: modelService.unloadModel };
}

export function useLoraProfiles() {
  const [profiles, setProfiles] = useState([]);
  const [activeProfile, setActiveProfile] = useState(null);
  
  useEffect(() => {
    modelService.getLoraProfiles().then(data => setProfiles(data));
    
    const unsubscribe = modelService.on('lora-activated', ({ profile }) => {
      setActiveProfile(profile);
    });
    
    return unsubscribe;
  }, []);
  
  return { profiles, activeProfile, activate: modelService.activateLoraProfile };
}
```

#### 5. 添加模型缓存
```javascript
constructor() {
  // ... 现有代码 ...
  this._modelCache = new Map();
  this._cacheExpiry = 5 * 60 * 1000; // 5 分钟
}

async getModel(id, useCache = true) {
  const cacheKey = `model_${id}`;
  
  if (useCache && this._modelCache.has(cacheKey)) {
    const { data, timestamp } = this._modelCache.get(cacheKey);
    if (Date.now() - timestamp < this._cacheExpiry) {
      return data;
    }
  }
  
  try {
    const data = await apiService.get(`/api/v1/models/${encodeURIComponent(id)}`);
    this._modelCache.set(cacheKey, { data, timestamp: Date.now() });
    return data;
  } catch (error) {
    this.logger.error('Failed to get model', { id, error: error.message });
    throw error;
  }
}

clearCache() {
  this._modelCache.clear();
}
```

### 测试覆盖
- **单元测试**: `ui/tests/test-runner.js` 无直接测试
- **建议测试**: 
  - 模型加载/卸载流程
  - 事件订阅/取消订阅
  - 错误处理路径
  - LoRA 配置切换

### 性能考虑
- **模型加载**: 大模型加载可能耗时数秒，需要 loading 状态
- **缓存策略**: 模型列表变化不频繁，适合缓存
- **内存管理**: 确保 unload 正确释放后端资源
