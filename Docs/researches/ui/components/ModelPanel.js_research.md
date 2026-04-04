# ModelPanel.js 深度研究文档

## 文件信息
- **路径**: `ui/components/ModelPanel.js`
- **大小**: 10,957 bytes
- **类型**: JavaScript UI 组件

---

## 一、场景与职责

ModelPanel 是 WiFi-DensePose UI 系统的**模型管理面板组件**，提供 RVF (RuView Format) 模型的列表展示、加载/卸载、LoRA 配置管理和删除功能。它采用深色主题设计，与系统整体 UI 风格保持一致。

### 核心职责
1. **模型列表展示**: 显示所有可用的 .rvf 模型及其元数据
2. **模型生命周期管理**: 加载、卸载、删除模型
3. **LoRA 配置管理**: 列出并激活 LoRA 微调配置
4. **状态同步**: 实时同步后端模型状态变化

### 典型使用场景
- **模型切换**: 在不同训练好的模型间切换
- **LoRA 微调**: 加载特定场景的 LoRA 配置
- **模型清理**: 删除不再需要的模型文件
- **状态监控**: 查看当前激活模型的性能指标

---

## 二、功能点目的

### 2.1 模型列表展示
| 字段 | 说明 | 显示条件 |
|------|------|----------|
| filename/id | 模型标识 | 始终显示 |
| version | 模型版本 | 存在时显示 |
| size_bytes | 文件大小 | 存在时显示 (自动格式化) |
| pck_score | PCK 准确率 | 存在时显示 |
| lora_profiles | LoRA 配置数量 | 大于0时显示 |

### 2.2 激活模型展示
```javascript
// 第145-184行 _renderActive()
// 显示内容:
// - 模型名称
// - 版本和 PCK 分数 (徽章形式)
// - 推理时间和处理帧数
// - LoRA 配置选择器 (如果有)
// - 卸载按钮
```

### 2.3 文件大小格式化
```javascript
_fmtB(b) {
  return b < 1024 ? b + ' B' 
    : b < 1048576 ? (b / 1024).toFixed(1) + ' KB' 
    : (b / 1048576).toFixed(1) + ' MB';
}
```

---

## 三、具体技术实现

### 3.1 架构设计
```
ModelPanel
├── constructor()          - 初始化状态和样式
├── refresh()              - 刷新模型列表
│   ├── listModels()       - 获取所有模型
│   ├── getActiveModel()   - 获取当前激活模型
│   └── getLoraProfiles()  - 获取 LoRA 配置
├── Actions
│   ├── _load()            - 加载模型
│   ├── _unload()          - 卸载模型
│   ├── _delete()          - 删除模型
│   └── _loraChange()      - 切换 LoRA
├── render()               - 主渲染函数
│   ├── _renderActive()    - 渲染激活模型卡片
│   └── _renderCard()      - 渲染模型列表项
└── Helpers
    ├── _el()              - 创建元素
    ├── _btn()             - 创建按钮
    ├── _tag()             - 创建标签
    └── _injectStyles()    - 注入 CSS
```

### 3.2 状态管理
```javascript
this.state = {
  models: [],           // 模型列表
  activeModel: null,    // 当前激活模型
  loraProfiles: [],     // LoRA 配置列表
  loading: false,       // 加载状态
  error: null           // 错误信息
};
```

### 3.3 关键流程

#### 初始化流程
```javascript
constructor(container) {
  // 1. 解析容器
  this.container = typeof container === 'string'
    ? document.getElementById(container) : container;
  
  // 2. 初始化状态
  this.state = { ... };
  this.unsubs = [];
  
  // 3. 注入样式
  this._injectStyles();
  
  // 4. 初始渲染
  this.render();
  
  // 5. 加载数据
  this.refresh();
  
  // 6. 订阅事件
  this.unsubs.push(
    modelService.on('model-loaded', () => this.refresh()),
    modelService.on('model-unloaded', () => this.refresh()),
    modelService.on('lora-activated', () => this.refresh())
  );
}
```

#### 数据刷新流程
```javascript
async refresh() {
  this._set({ loading: true, error: null });
  
  try {
    // 并行获取模型列表和激活状态
    const [listRes, active] = await Promise.all([
      modelService.listModels().catch(() => ({ models: [] })),
      modelService.getActiveModel().catch(() => null)
    ]);
    
    // 如果有激活模型，获取 LoRA 配置
    let lora = [];
    if (active) {
      lora = await modelService.getLoraProfiles().catch(() => []);
    }
    
    // 更新状态
    this._set({
      models: listRes?.models ?? [],
      activeModel: active,
      loraProfiles: lora,
      loading: false
    });
  } catch (e) {
    this._set({ loading: false, error: e.message });
  }
}
```

### 3.4 CSS-in-JS 实现
组件使用内联 CSS 字符串定义样式：
```javascript
const MP_STYLES = `
  .mp-panel { ... }
  .mp-header { ... }
  .mp-title { ... }
  // ... 约40行CSS
`;

_injectStyles() {
  if (document.getElementById('model-panel-styles')) return;
  const s = document.createElement('style');
  s.id = 'model-panel-styles';
  s.textContent = MP_STYLES;
  document.head.appendChild(s);
}
```

**设计优点**:
- 组件自包含，不依赖外部 CSS 文件
- 样式只注入一次，避免重复
- 类名前缀 `mp-` 避免命名冲突

---

## 四、关键代码路径与文件引用

### 4.1 依赖关系图
```
ModelPanel.js
├── model.service.js       (模型管理 API)
└── 被调用方:
    ├── LiveDemoTab.js     (Live Demo 标签页)
    └── TabManager.js      (标签页管理)
```

### 4.2 关键代码位置

| 方法 | 行号 | 说明 |
|------|------|------|
| MP_STYLES | 6-40 | CSS 样式定义 |
| constructor | 42-58 | 初始化 |
| refresh | 62-73 | 数据刷新 |
| _load | 77-81 | 加载模型 |
| _unload | 83-87 | 卸载模型 |
| _delete | 89-93 | 删除模型 |
| _loraChange | 95-100 | LoRA 切换 |
| _set | 102 | 状态更新 |
| render | 106-143 | 主渲染 |
| _renderActive | 145-184 | 激活模型卡片 |
| _renderCard | 186-204 | 模型列表项 |
| Helpers | 206-211 | 工具函数 |
| _injectStyles | 213-219 | 样式注入 |
| destroy/dispose | 221-229 | 资源清理 |

### 4.3 外部 API 调用

```javascript
// model.service.js
modelService.listModels()              // GET /api/v1/models
modelService.getActiveModel()          // GET /api/v1/models/active
modelService.loadModel(id)             // POST /api/v1/models/load
modelService.unloadModel()             // POST /api/v1/models/unload
modelService.deleteModel(id)           // DELETE /api/v1/models/{id}
modelService.getLoraProfiles()         // GET /api/v1/models/lora/profiles
modelService.activateLoraProfile()     // POST /api/v1/models/lora/activate

// 事件订阅
modelService.on('model-loaded', callback)
modelService.on('model-unloaded', callback)
modelService.on('lora-activated', callback)
```

---

## 五、依赖与外部交互

### 5.1 依赖服务

| 服务 | 路径 | 用途 | 耦合度 |
|------|------|------|--------|
| modelService | `../services/model.service.js` | 模型管理 API | 高 |

### 5.2 事件订阅

```javascript
this.unsubs.push(
  modelService.on('model-loaded', () => this.refresh()),
  modelService.on('model-unloaded', () => this.refresh()),
  modelService.on('lora-activated', () => this.refresh())
);
```

**设计模式**: 使用事件驱动实现状态同步，避免轮询。

### 5.3 DOM 结构

组件生成的 DOM 结构：
```html
<div class="mp-panel">
  <div class="mp-header">
    <span class="mp-title">Model Library</span>
    <span class="mp-badge">{count}</span>
  </div>
  
  <!-- 错误提示 (如果有) -->
  <div class="mp-error">...</div>
  
  <!-- 激活模型卡片 (如果有) -->
  <div class="mp-active-card">
    <div class="mp-active-name">...</div>
    <div class="mp-active-meta">...</div>
    <div class="mp-active-stats">...</div>
    <div class="mp-lora-row">
      <select class="mp-lora-select">...</select>
    </div>
    <button class="mp-btn mp-btn-danger">Unload</button>
  </div>
  
  <!-- 模型列表 -->
  <div class="mp-list-section">
    <div class="mp-section-title">Available Models</div>
    <div class="mp-model-card">
      <div class="mp-card-name">...</div>
      <div class="mp-card-meta">
        <span class="mp-meta-tag">...</span>
      </div>
      <div class="mp-card-actions">
        <button class="mp-btn mp-btn-success">Load</button>
        <button class="mp-btn mp-btn-muted">Delete</button>
      </div>
    </div>
  </div>
  
  <!-- 底部 -->
  <div class="mp-footer">
    <button class="mp-btn mp-btn-secondary">Refresh</button>
  </div>
</div>
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 风险1: 错误处理过于简化
```javascript
// 第66-67行
const [listRes, active] = await Promise.all([
  modelService.listModels().catch(() => ({ models: [] })),
  modelService.getActiveModel().catch(() => null)
]);
```

**问题**: 错误被静默捕获，用户不知道请求失败。

**建议**:
```javascript
const [listRes, active] = await Promise.all([
  modelService.listModels().catch(e => {
    this.logger.warn('Failed to list models', e);
    return { models: [] };
  }),
  // ...
]);
```

#### 风险2: 重复渲染
```javascript
// 第102行
_set(p) { Object.assign(this.state, p); this.render(); }
```

**问题**: 每次状态更新都触发完整重新渲染，可能影响性能。

**建议**: 使用虚拟 DOM 或细粒度更新。

#### 风险3: 内存泄漏隐患
```javascript
// 第221-229行
destroy() {
  this.unsubs.forEach(fn => fn());
  this.unsubs = [];
  if (this.container) this.container.innerHTML = '';
}
```

**问题**: 虽然取消了事件订阅，但 DOM 引用可能仍然存在。

**建议**:
```javascript
destroy() {
  this.unsubs.forEach(fn => fn());
  this.unsubs = [];
  if (this.container) {
    this.container.innerHTML = '';
    this.container = null;  // 释放引用
  }
}
```

### 6.2 边界情况

| 场景 | 当前行为 | 潜在问题 |
|------|----------|----------|
| 无模型文件 | 显示 "No .rvf models found" | 良好 |
| 容器元素不存在 | 抛出错误 | 需要更友好的错误处理 |
| 网络中断 | 静默失败 | 用户不知道加载失败 |
| 快速点击操作 | 可能触发多次请求 | 需要防抖或加载状态锁定 |
| 模型加载超时 | 无超时处理 | 可能长时间卡住 |

### 6.3 改进建议

#### 建议1: 添加加载骨架屏
```javascript
render() {
  if (this.state.loading) {
    return this._renderSkeleton();
  }
  // ...
}

_renderSkeleton() {
  // 返回骨架屏 HTML
}
```

#### 建议2: 添加搜索和过滤
```javascript
constructor() {
  this.state = {
    // ...
    searchQuery: '',
    sortBy: 'name' // 'name' | 'date' | 'pck'
  };
}

getFilteredModels() {
  return this.state.models
    .filter(m => m.name?.toLowerCase().includes(this.state.searchQuery))
    .sort((a, b) => /* 排序逻辑 */);
}
```

#### 建议3: 添加模型详情弹窗
```javascript
_showModelDetails(model) {
  // 显示模型架构、训练参数、性能图表等详细信息
}
```

#### 建议4: 批量操作
```javascript
// 支持多选删除
this.state.selectedModels = new Set();

async _deleteSelected() {
  for (const id of this.state.selectedModels) {
    await this._delete(id);
  }
}
```

#### 建议5: 可访问性改进
```javascript
_el(tag, cls, txt, attrs = {}) {
  const e = document.createElement(tag);
  if (cls) e.className = cls;
  if (txt != null) e.textContent = txt;
  
  // 添加 ARIA 属性
  Object.entries(attrs).forEach(([key, val]) => {
    e.setAttribute(key, val);
  });
  
  return e;
}

// 使用示例
_btn('Load', 'mp-btn mp-btn-success', () => this._load(model.id), {
  'aria-label': `Load model ${model.name}`,
  'data-model-id': model.id
});
```

#### 建议6: 添加模型导入功能
```javascript
async _importModel(file) {
  const formData = new FormData();
  formData.append('model', file);
  
  await apiService.post('/api/v1/models/import', formData, {
    headers: { 'Content-Type': 'multipart/form-data' }
  });
  
  await this.refresh();
}
```

### 6.4 性能优化建议

1. **虚拟滚动**: 如果模型数量很多 (>50)，使用虚拟列表
2. **图片懒加载**: 如果有模型预览图，延迟加载
3. **防抖刷新**: 对快速连续的状态变化进行防抖

---

## 七、总结

ModelPanel 是一个设计简洁、功能专注的模型管理组件。采用自包含的 CSS-in-JS 方案，便于维护和复用。主要改进方向包括：错误处理增强、加载状态优化、可访问性改进和功能扩展（搜索、批量操作等）。

### 关键指标
- **代码复杂度**: 低-中
- **外部依赖**: 1 个服务
- **可复用性**: 高
- **维护风险**: 低
