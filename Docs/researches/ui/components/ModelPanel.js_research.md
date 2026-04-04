# ModelPanel.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`ModelPanel.js` 是 WiFi-DensePose UI 系统的**模型管理面板组件**，提供 RVF (RuView Format) 模型的列表展示、加载/卸载、LoRA 配置管理等功能的独立可复用组件。

### 1.2 核心职责
- **模型列表展示**: 显示所有可用的 .rvf 模型文件
- **模型加载控制**: 加载选中的模型到推理引擎
- **模型卸载**: 释放当前加载的模型资源
- **LoRA 配置**: 管理低秩适配 (Low-Rank Adaptation) 配置文件
- **模型元数据展示**: 显示版本、PCK 分数、大小等信息
- **模型删除**: 从系统中移除模型文件

### 1.3 使用场景
| 场景 | 说明 |
|------|------|
| 模型切换 | 在不同训练模型间切换以对比效果 |
| LoRA 微调 | 加载特定场景的 LoRA 配置 |
| 模型管理 | 查看、删除不需要的模型文件 |
| 性能监控 | 查看模型的推理性能指标 |

---

## 2. 功能点目的

### 2.1 模型列表管理
```javascript
async refresh() {
  this._set({ loading: true, error: null });
  try {
    const [listRes, active] = await Promise.all([
      modelService.listModels().catch(() => ({ models: [] })),
      modelService.getActiveModel().catch(() => null)
    ]);
    let lora = [];
    if (active) lora = await modelService.getLoraProfiles().catch(() => []);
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
- **目的**: 并发获取模型列表、激活状态和 LoRA 配置
- **容错**: 单个请求失败不影响整体功能

### 2.2 状态管理
```javascript
this.state = { 
  models: [],           // 模型列表
  activeModel: null,    // 当前激活模型
  loraProfiles: [],     // LoRA 配置列表
  loading: false,       // 加载状态
  error: null           // 错误信息
};
```
- **目的**: 集中管理组件状态，统一更新 UI

### 2.3 事件订阅
```javascript
this.unsubs.push(
  modelService.on('model-loaded', () => this.refresh()),
  modelService.on('model-unloaded', () => this.refresh()),
  modelService.on('lora-activated', () => this.refresh())
);
```
- **目的**: 响应外部模型状态变化，自动刷新 UI

---

## 3. 具体技术实现

### 3.1 类结构与初始化

```javascript
export default class ModelPanel {
  constructor(container) {
    // 支持字符串 ID 或 DOM 元素
    this.container = typeof container === 'string'
      ? document.getElementById(container) 
      : container;
    
    if (!this.container) throw new Error('ModelPanel: container element not found');

    this.state = { 
      models: [], 
      activeModel: null, 
      loraProfiles: [], 
      loading: false, 
      error: null 
    };
    
    this.unsubs = [];  // 取消订阅函数数组
    
    this._injectStyles();  // 注入 CSS 样式
    this.render();         // 初始渲染
    this.refresh();        // 加载数据
    this._setupListeners(); // 设置事件监听
  }
}
```

### 3.2 样式注入机制

```javascript
const MP_STYLES = `
.mp-panel{background:rgba(17,24,39,.9);border:1px solid rgba(56,68,89,.6);border-radius:8px;...}
.mp-header{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;...}
...
`;

_injectStyles() {
  if (document.getElementById('model-panel-styles')) return;
  const s = document.createElement('style');
  s.id = 'model-panel-styles';
  s.textContent = MP_STYLES;
  document.head.appendChild(s);
}
```
- **特点**: 自包含样式，不依赖外部 CSS 文件
- **优化**: 检查是否已注入，避免重复

### 3.3 渲染流程

```
render()
├── 清空容器
├── 创建面板根元素 (.mp-panel)
├── 渲染头部 (标题 + 模型数量徽章)
├── 渲染错误信息 (如果有)
├── 渲染激活模型卡片 (如果有)
├── 渲染模型列表
│   ├── 显示区域标题
│   ├── 过滤掉已激活的模型
│   ├── 遍历渲染模型卡片
│   └── 空状态提示
└── 渲染底部 (刷新按钮)
```

### 3.4 激活模型卡片渲染

```javascript
_renderActive() {
  const am = this.state.activeModel;
  const card = this._el('div', 'mp-active-card');
  card.appendChild(this._el('div', 'mp-active-name', am.model_id || 'Active Model'));

  // 查找完整模型信息
  const full = this.state.models.find(m => m.id === am.model_id);
  if (full) {
    const meta = this._el('div', 'mp-active-meta');
    if (full.version) meta.appendChild(this._tag('v' + full.version));
    if (full.pck_score != null) meta.appendChild(
      this._tag('PCK ' + (full.pck_score * 100).toFixed(1) + '%')
    );
    card.appendChild(meta);
  }

  // 显示推理性能
  if (am.avg_inference_ms != null) {
    const st = this._el('div', 'mp-active-stats');
    st.innerHTML = `<span class="mp-stat-label">Inference:</span> 
      <span class="mp-stat-value">${am.avg_inference_ms.toFixed(1)} ms</span>...`;
    card.appendChild(st);
  }

  // LoRA 配置选择
  if (this.state.loraProfiles.length > 0) {
    const row = this._el('div', 'mp-lora-row');
    const sel = document.createElement('select');
    // 填充选项...
    sel.addEventListener('change', () => this._loraChange(am.model_id, sel.value));
    row.appendChild(sel);
    card.appendChild(row);
  }

  // 卸载按钮
  const ub = this._btn('Unload', 'mp-btn mp-btn-danger', () => this._unload());
  card.appendChild(ub);
  return card;
}
```

### 3.5 模型卡片渲染

```javascript
_renderCard(model) {
  const card = this._el('div', 'mp-model-card');
  card.appendChild(this._el('div', 'mp-card-name', model.filename || model.id));
  
  // 元数据标签
  const meta = this._el('div', 'mp-card-meta');
  if (model.version) meta.appendChild(this._tag('v' + model.version));
  if (model.size_bytes != null) meta.appendChild(this._tag(this._fmtB(model.size_bytes)));
  if (model.pck_score != null) meta.appendChild(
    this._tag('PCK ' + (model.pck_score * 100).toFixed(1) + '%')
  );
  if (model.lora_profiles && model.lora_profiles.length > 0) {
    meta.appendChild(this._tag(model.lora_profiles.length + ' LoRA'));
  }
  card.appendChild(meta);

  // 操作按钮
  const acts = this._el('div', 'mp-card-actions');
  const lb = this._btn('Load', 'mp-btn mp-btn-success', () => this._load(model.id));
  lb.disabled = this.state.loading;
  const db = this._btn('Delete', 'mp-btn mp-btn-muted', () => this._delete(model.id));
  db.disabled = this.state.loading;
  acts.appendChild(lb); 
  acts.appendChild(db);
  card.appendChild(acts);
  return card;
}
```

### 3.6 DOM 辅助方法

```javascript
// 创建元素
_el(tag, cls, txt) { 
  const e = document.createElement(tag); 
  if (cls) e.className = cls; 
  if (txt != null) e.textContent = txt; 
  return e; 
}

// 创建按钮
_btn(txt, cls, fn) { 
  const b = document.createElement('button'); 
  b.className = cls; 
  b.textContent = txt; 
  b.addEventListener('click', fn); 
  return b; 
}

// 创建标签
_tag(txt) { return this._el('span', 'mp-meta-tag', txt); }

// 格式化字节
_fmtB(b) { 
  return b < 1024 ? b + ' B' 
    : b < 1048576 ? (b / 1024).toFixed(1) + ' KB' 
    : (b / 1048576).toFixed(1) + ' MB'; 
}
```

### 3.7 模型操作流程

```javascript
async _load(id) {
  this._set({ loading: true, error: null });
  try { 
    await modelService.loadModel(id); 
    await this.refresh(); 
  }
  catch (e) { 
    this._set({ loading: false, error: `Load failed: ${e.message}` }); 
  }
}

async _unload() {
  this._set({ loading: true, error: null });
  try { 
    await modelService.unloadModel(); 
    await this.refresh(); 
  }
  catch (e) { 
    this._set({ loading: false, error: `Unload failed: ${e.message}` }); 
  }
}

async _delete(id) {
  this._set({ loading: true, error: null });
  try { 
    await modelService.deleteModel(id); 
    await this.refresh(); 
  }
  catch (e) { 
    this._set({ loading: false, error: `Delete failed: ${e.message}` }); 
  }
}

async _loraChange(modelId, profile) {
  if (!profile) return;
  this._set({ loading: true, error: null });
  try { 
    await modelService.activateLoraProfile(modelId, profile); 
    await this.refresh(); 
  }
  catch (e) { 
    this._set({ loading: false, error: `LoRA failed: ${e.message}` }); 
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖关系

```
ModelPanel.js
├── services/model.service.js    # 模型服务
└── (无其他外部依赖)
```

### 4.2 关键方法调用链

| 方法 | 调用路径 | 触发条件 |
|------|----------|----------|
| `refresh` | constructor → refresh | 初始化 |
| `refresh` | _load/_unload/_delete/_loraChange → refresh | 操作完成后 |
| `render` | _set → render | 状态变更后 |
| `_load` | Load 按钮点击 | 用户操作 |
| `_unload` | Unload 按钮点击 | 用户操作 |
| `_delete` | Delete 按钮点击 | 用户操作 |
| `_loraChange` | LoRA 选择变更 | 用户操作 |

### 4.3 DOM 查询选择器

```javascript
// 容器
this.container  // 构造函数传入

// 动态创建的元素 (通过 render 生成)
'.mp-panel'           // 面板根元素
'.mp-header'          // 头部
'.mp-title'           // 标题
'.mp-badge'           // 模型数量徽章
'.mp-error'           // 错误信息
'.mp-active-card'     // 激活模型卡片
'.mp-list-section'    // 模型列表区域
'.mp-model-card'      // 模型卡片
'.mp-footer'          // 底部区域
```

### 4.4 CSS 类名体系

| 类名 | 用途 | 层级 |
|------|------|------|
| `mp-panel` | 面板容器 | 根 |
| `mp-header` | 头部区域 | 头 |
| `mp-title` | 标题 | 头 |
| `mp-badge` | 数量徽章 | 头 |
| `mp-error` | 错误提示 | 内容 |
| `mp-active-card` | 激活模型卡片 | 内容 |
| `mp-active-name` | 模型名称 | 卡片 |
| `mp-active-meta` | 元数据容器 | 卡片 |
| `mp-active-stats` | 统计信息 | 卡片 |
| `mp-lora-row` | LoRA 行 | 卡片 |
| `mp-lora-select` | LoRA 选择器 | 行 |
| `mp-list-section` | 列表区域 | 内容 |
| `mp-section-title` | 区域标题 | 列表 |
| `mp-model-card` | 模型卡片 | 列表 |
| `mp-card-name` | 卡片名称 | 卡片 |
| `mp-card-meta` | 卡片元数据 | 卡片 |
| `mp-card-actions` | 卡片操作区 | 卡片 |
| `mp-meta-tag` | 元数据标签 | 元数据 |
| `mp-footer` | 底部 | 底 |
| `mp-btn` | 按钮基础 | 按钮 |
| `mp-btn-success` | 加载按钮 | 按钮 |
| `mp-btn-danger` | 卸载按钮 | 按钮 |
| `mp-btn-secondary` | 刷新按钮 | 按钮 |
| `mp-btn-muted` | 删除按钮 | 按钮 |

---

## 5. 依赖与外部交互

### 5.1 服务依赖

| 服务 | 用途 | 关键方法 |
|------|------|----------|
| `modelService` | 模型管理 | `listModels()`, `loadModel()`, `unloadModel()`, `deleteModel()`, `getActiveModel()`, `getLoraProfiles()`, `activateLoraProfile()` |

### 5.2 API 端点

```javascript
// model.service.js
GET    /api/v1/models                    // 列出模型
GET    /api/v1/models/:id                 // 获取模型详情
POST   /api/v1/models/load                // 加载模型
POST   /api/v1/models/unload              // 卸载模型
DELETE /api/v1/models/:id                 // 删除模型
GET    /api/v1/models/active              // 获取激活模型
GET    /api/v1/models/lora/profiles       // 获取 LoRA 配置
POST   /api/v1/models/lora/activate       // 激活 LoRA 配置
```

### 5.3 事件系统

```javascript
// 模型服务事件监听
modelService.on('model-loaded', () => this.refresh())
modelService.on('model-unloaded', () => this.refresh())
modelService.on('lora-activated', () => this.refresh())

// 取消订阅
destroy() {
  this.unsubs.forEach(fn => fn());
  this.unsubs = [];
}
```

### 5.4 数据结构

```typescript
// 模型对象
interface Model {
  id: string;
  filename?: string;
  name?: string;
  version?: string;
  size_bytes?: number;
  pck_score?: number;  // Percentage of Correct Keypoints
  lora_profiles?: string[];
}

// 激活模型对象
interface ActiveModel {
  model_id: string;
  avg_inference_ms?: number;
  frames_processed?: number;
}

// LoRA 配置
interface LoraProfile {
  name: string;
  // ... 其他配置
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 影响 | 当前处理 |
|--------|------|----------|
| 容器元素不存在 | 构造函数抛出错误 | 显式检查并抛出描述性错误 |
| 样式重复注入 | 内存泄漏 | _injectStyles 检查已存在 |
| 事件监听器泄漏 | 内存泄漏 | destroy() 取消所有订阅 |
| 并发操作冲突 | 状态不一致 | loading 状态禁用按钮 |
| XSS 风险 | 安全漏洞 | 使用 textContent 替代 innerHTML |

### 6.2 边界情况

```javascript
// 1. 容器参数处理
constructor(container) {
  this.container = typeof container === 'string'
    ? document.getElementById(container) 
    : container;
  if (!this.container) throw new Error('ModelPanel: container element not found');
}

// 2. 空模型列表
if (models.length === 0 && !this.state.loading) {
  ls.appendChild(this._el('div', 'mp-empty', 
    'No .rvf models found. Train a model or place .rvf files in data/models/'));
}

// 3. 模型信息不完整
if (full) {  // 只有找到完整信息才显示元数据
  const meta = this._el('div', 'mp-active-meta');
  if (full.version) meta.appendChild(this._tag('v' + full.version));
  // ...
}

// 4. 无 LoRA 配置
if (this.state.loraProfiles.length > 0) {
  // 显示 LoRA 选择器
} else {
  // 不显示 LoRA 行
}

// 5. 操作失败处理
catch (e) { 
  this._set({ loading: false, error: `Load failed: ${e.message}` }); 
}
```

### 6.3 改进建议

#### 6.3.1 加载状态可视化
```javascript
// 建议: 添加骨架屏或加载动画
_renderSkeleton() {
  const skeleton = this._el('div', 'mp-skeleton');
  for (let i = 0; i < 3; i++) {
    skeleton.appendChild(this._el('div', 'mp-skeleton-card'));
  }
  return skeleton;
}
```

#### 6.3.2 搜索和过滤
```javascript
// 建议: 添加模型搜索功能
setupSearch() {
  const searchInput = this._el('input', 'mp-search');
  searchInput.placeholder = 'Search models...';
  searchInput.addEventListener('input', (e) => {
    const term = e.target.value.toLowerCase();
    this.filteredModels = this.state.models.filter(m => 
      m.id.toLowerCase().includes(term) || 
      m.filename?.toLowerCase().includes(term)
    );
    this.render();
  });
}
```

#### 6.3.3 模型预览
```javascript
// 建议: 添加模型预览功能
async _previewModel(modelId) {
  const preview = await modelService.getModelPreview(modelId);
  const modal = this._createModal();
  modal.appendChild(this._renderPreviewCanvas(preview));
  document.body.appendChild(modal);
}
```

#### 6.3.4 批量操作
```javascript
// 建议: 支持批量删除
state = {
  selectedModels: new Set(),
  // ...
};

toggleSelection(modelId) {
  if (this.state.selectedModels.has(modelId)) {
    this.state.selectedModels.delete(modelId);
  } else {
    this.state.selectedModels.add(modelId);
  }
  this.render();
}

async deleteSelected() {
  for (const id of this.state.selectedModels) {
    await this._delete(id);
  }
  this.state.selectedModels.clear();
}
```

#### 6.3.5 拖拽上传
```javascript
// 建议: 支持拖拽上传模型文件
setupDropZone() {
  const dropZone = this._el('div', 'mp-drop-zone');
  dropZone.addEventListener('drop', async (e) => {
    e.preventDefault();
    const files = Array.from(e.dataTransfer.files)
      .filter(f => f.name.endsWith('.rvf'));
    for (const file of files) {
      await modelService.uploadModel(file);
    }
    this.refresh();
  });
}
```

#### 6.3.6 排序功能
```javascript
// 建议: 支持按不同字段排序
const SORT_OPTIONS = {
  name: (a, b) => (a.filename || a.id).localeCompare(b.filename || b.id),
  size: (a, b) => (b.size_bytes || 0) - (a.size_bytes || 0),
  pck: (a, b) => (b.pck_score || 0) - (a.pck_score || 0),
  date: (a, b) => new Date(b.created_at) - new Date(a.created_at)
};

sortModels(field) {
  this.state.models.sort(SORT_OPTIONS[field]);
  this.render();
}
```

### 6.4 测试建议

```javascript
describe('ModelPanel', () => {
  it('should throw error if container not found', () => {});
  it('should render empty state when no models', () => {});
  it('should display model metadata correctly', () => {});
  it('should handle load operation', async () => {});
  it('should handle unload operation', async () => {});
  it('should handle delete operation', async () => {});
  it('should handle LoRA profile change', async () => {});
  it('should clean up event listeners on destroy', () => {});
  it('should format bytes correctly', () => {
    expect(panel._fmtB(512)).toBe('512 B');
    expect(panel._fmtB(1024)).toBe('1.0 KB');
    expect(panel._fmtB(1048576)).toBe('1.0 MB');
  });
});
```

---

## 7. 总结

`ModelPanel.js` 是一个设计精良的独立组件，具有以下特点：

1. **自包含设计**: 内置样式，不依赖外部 CSS
2. **清晰的架构**: 状态驱动渲染，职责分离明确
3. **安全的设计**: 使用安全 DOM 方法，防止 XSS
4. **完善的错误处理**: 操作失败有明确的错误提示
5. **资源管理**: 正确清理事件监听器，避免内存泄漏

主要改进方向：
- 搜索和过滤功能
- 模型预览功能
- 批量操作支持
- 拖拽上传模型
- 排序功能

该组件可以作为独立模块在其他页面或应用中复用，只需提供符合接口的 modelService 即可。
