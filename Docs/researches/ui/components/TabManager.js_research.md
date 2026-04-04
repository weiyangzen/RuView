# TabManager.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`TabManager` 是 WiFi-DensePose UI 的**标签页导航管理器**，负责处理多标签页界面的切换逻辑。它是一个轻量级的纯 UI 控制组件，通过 CSS class 切换实现标签页内容的显示/隐藏，并提供回调机制支持外部监听标签页切换事件。

### 1.2 使用场景
- **多视图导航**：在 Dashboard、Sensing、Pose Detection、Settings 等视图间切换
- **状态保持**：切换标签页时保持各视图的状态
- **动态标签控制**：启用/禁用、显示/隐藏特定标签页
- **标签徽章**：显示未读消息数或状态指示
- **程序化导航**：通过代码切换标签页（如错误时自动跳转到设置页）

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────────┐
│                        TabManager                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     Tab Navigation                      │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │   │
│  │  │ Dashboard│ │ Sensing │ │  Pose   │ │Settings │ ...   │   │
│  │  │  [active]│ │         │ │         │ │         │       │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                    ┌─────────┴─────────┐                        │
│                    ▼                   ▼                        │
│           ┌────────────────┐   ┌────────────────┐              │
│           │   Tab Contents │   │   Callbacks    │              │
│           │  (DOM sections)│   │ (onTabChange)  │              │
│           └────────────────┘   └────────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能列表

| 功能模块 | 目的 | 优先级 |
|---------|------|--------|
| **标签切换** | 点击标签切换显示对应内容 | P0 |
| **初始化激活** | 自动激活第一个标签或已标记 active 的标签 | P0 |
| **状态同步** | 同步更新标签和内容区域的 active class | P0 |
| **回调通知** | 标签切换时通知外部监听器 | P1 |
| **程序化切换** | 通过代码切换到指定标签 | P1 |
| **启用/禁用** | 动态控制标签的可用状态 | P2 |
| **显示/隐藏** | 动态控制标签的可见性 | P2 |
| **徽章显示** | 在标签上显示数字徽章 | P2 |

### 2.2 标签状态管理

| 状态 | CSS Class | 说明 |
|------|-----------|------|
| Active | `.active` | 当前选中的标签 |
| Disabled | `.disabled` | 禁用状态，不可点击 |
| Hidden | `display: none` | 隐藏状态，不可见 |
| Badge | `.tab-badge` | 显示徽章数字 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 组件状态
```javascript
{
  container: HTMLElement,        // 容器元素
  tabs: HTMLElement[],           // 所有标签元素 (.nav-tab)
  tabContents: HTMLElement[],    // 所有内容元素 (.tab-content)
  activeTab: string | null,      // 当前激活的标签 ID
  tabChangeCallbacks: Function[] // 标签变更回调数组
}
```

#### 3.1.2 标签 DOM 结构约定
```html
<!-- 标签导航 -->
<nav class="tab-navigation">
  <button class="nav-tab active" data-tab="dashboard">Dashboard</button>
  <button class="nav-tab" data-tab="sensing">Sensing</button>
  <button class="nav-tab" data-tab="pose">Pose Detection</button>
  <button class="nav-tab" data-tab="settings">Settings</button>
</nav>

<!-- 内容区域 -->
<div class="tab-contents">
  <section id="dashboard" class="tab-content active">...</section>
  <section id="sensing" class="tab-content">...</section>
  <section id="pose" class="tab-content">...</section>
  <section id="settings" class="tab-content">...</section>
</div>
```

### 3.2 关键流程

#### 3.2.1 初始化流程
```
constructor(containerElement)
    ↓
init()
    ├── 查找所有 .nav-tab 元素 → this.tabs
    ├── 查找所有 .tab-content 元素 → this.tabContents
    ├── 为每个 tab 绑定 click 事件
    └── 激活初始标签
        ├── 优先激活已有 .active 的标签
        └── 否则激活第一个标签
```

#### 3.2.2 标签切换流程
```
用户点击标签 / switchToTab(tabId)
    ↓
switchTab(tabElement)
    ├── 检查是否已是当前标签 → 提前返回
    ├── 更新所有标签状态
    │   └── tab.classList.toggle('active', tab === tabElement)
    ├── 更新所有内容区域状态
    │   └── content.classList.toggle('active', content.id === tabId)
    ├── 更新 activeTab
    └── 通知所有回调
        └── callback(newTab, previousTab)
```

#### 3.2.3 回调订阅流程
```
onTabChange(callback)
    ├── 将 callback 添加到 tabChangeCallbacks 数组
    └── 返回取消订阅函数
        └── () => 从数组中移除 callback
```

### 3.3 核心算法

#### 3.3.1 标签切换算法
```javascript
switchTab(tabElement) {
  const tabId = tabElement.getAttribute('data-tab');
  
  // 1. 避免重复切换
  if (tabId === this.activeTab) return;
  
  // 2. 记录前一个标签
  const previousTab = this.activeTab;
  
  // 3. 更新标签状态
  this.tabs.forEach(tab => {
    tab.classList.toggle('active', tab === tabElement);
  });
  
  // 4. 更新内容状态
  this.tabContents.forEach(content => {
    content.classList.toggle('active', content.id === tabId);
  });
  
  // 5. 更新当前标签
  this.activeTab = tabId;
  
  // 6. 通知回调
  this.notifyTabChange(tabId, previousTab);
}
```

#### 3.3.2 徽章管理算法
```javascript
setTabBadge(tabId, badge) {
  const tab = this.tabs.find(t => t.getAttribute('data-tab') === tabId);
  if (!tab) return;
  
  // 1. 移除现有徽章
  const existingBadge = tab.querySelector('.tab-badge');
  if (existingBadge) existingBadge.remove();
  
  // 2. 添加新徽章（如果有值）
  if (badge) {
    const badgeElement = document.createElement('span');
    badgeElement.className = 'tab-badge';
    badgeElement.textContent = badge;
    tab.appendChild(badgeElement);
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部方法调用图

```
TabManager
├── 初始化
│   ├── constructor(containerElement)
│   └── init()
│
├── 标签切换
│   ├── switchTab(tabElement)
│   └── switchToTab(tabId)
│
├── 状态控制
│   ├── setTabEnabled(tabId, enabled)
│   └── setTabVisible(tabId, visible)
│
├── 徽章管理
│   └── setTabBadge(tabId, badge)
│
├── 回调管理
│   ├── onTabChange(callback): unsubscribe
│   └── notifyTabChange(newTab, previousTab)
│
├── 查询
│   └── getActiveTab(): string
│
└── 清理
    └── dispose()
```

### 4.2 外部依赖

| 依赖类型 | 说明 |
|---------|------|
| DOM API | `querySelectorAll`, `classList`, `addEventListener` |
| 无外部 JS 依赖 | 纯原生 JavaScript 实现 |

### 4.3 关键代码段

#### 4.3.1 初始化逻辑
```javascript
// 文件: ui/components/TabManager.js:12-29
init() {
  // Find all tabs and contents
  this.tabs = Array.from(this.container.querySelectorAll('.nav-tab'));
  this.tabContents = Array.from(this.container.querySelectorAll('.tab-content'));
  
  // Set up event listeners
  this.tabs.forEach(tab => {
    tab.addEventListener('click', () => this.switchTab(tab));
  });

  // Activate first tab if none active
  const activeTab = this.tabs.find(tab => tab.classList.contains('active'));
  if (activeTab) {
    this.activeTab = activeTab.getAttribute('data-tab');
  } else if (this.tabs.length > 0) {
    this.switchTab(this.tabs[0]);
  }
}
```

#### 4.3.2 标签切换核心逻辑
```javascript
// 文件: ui/components/TabManager.js:32-55
switchTab(tabElement) {
  const tabId = tabElement.getAttribute('data-tab');
  
  if (tabId === this.activeTab) {
    return;
  }

  // Update tab states
  this.tabs.forEach(tab => {
    tab.classList.toggle('active', tab === tabElement);
  });

  // Update content visibility
  this.tabContents.forEach(content => {
    content.classList.toggle('active', content.id === tabId);
  });

  // Update active tab
  const previousTab = this.activeTab;
  this.activeTab = tabId;

  // Notify callbacks
  this.notifyTabChange(tabId, previousTab);
}
```

#### 4.3.3 回调订阅与通知
```javascript
// 文件: ui/components/TabManager.js:66-87
onTabChange(callback) {
  this.tabChangeCallbacks.push(callback);
  
  // Return unsubscribe function
  return () => {
    const index = this.tabChangeCallbacks.indexOf(callback);
    if (index > -1) {
      this.tabChangeCallbacks.splice(index, 1);
    }
  };
}

notifyTabChange(newTab, previousTab) {
  this.tabChangeCallbacks.forEach(callback => {
    try {
      callback(newTab, previousTab);
    } catch (error) {
      console.error('Error in tab change callback:', error);
    }
  });
}
```

---

## 5. 依赖与外部交互

### 5.1 对外接口

| 方法 | 参数 | 返回值 | 说明 |
|------|------|--------|------|
| `init()` | - | - | 初始化标签管理器 |
| `switchTab(tabElement)` | HTMLElement | - | 切换到指定标签元素 |
| `switchToTab(tabId)` | string | - | 通过 ID 切换标签 |
| `onTabChange(callback)` | Function | Function | 订阅标签变更，返回取消订阅函数 |
| `getActiveTab()` | - | string | 获取当前激活的标签 ID |
| `setTabEnabled(tabId, enabled)` | string, boolean | - | 启用/禁用标签 |
| `setTabVisible(tabId, visible)` | string, boolean | - | 显示/隐藏标签 |
| `setTabBadge(tabId, badge)` | string, string/number | - | 设置标签徽章 |
| `dispose()` | - | - | 清理资源 |

### 5.2 回调函数签名

```javascript
// 标签变更回调
type TabChangeCallback = (newTab: string, previousTab: string | null) => void;

// 使用示例
tabManager.onTabChange((newTab, previousTab) => {
  console.log(`Switched from ${previousTab} to ${newTab}`);
  
  // 根据标签执行不同逻辑
  if (newTab === 'sensing') {
    sensingTab.init();
  } else if (newTab === 'pose') {
    poseCanvas.start();
  }
});
```

### 5.3 DOM 约定

#### 5.3.1 标签元素要求
```html
<!-- 必须包含 data-tab 属性，值为对应内容区域的 ID -->
<button class="nav-tab" data-tab="tab-id">Tab Label</button>

<!-- 可选：初始激活状态 -->
<button class="nav-tab active" data-tab="tab-id">Tab Label</button>

<!-- 可选：禁用状态 -->
<button class="nav-tab disabled" data-tab="tab-id" disabled>Tab Label</button>
```

#### 5.3.2 内容区域要求
```html
<!-- ID 必须与标签的 data-tab 属性匹配 -->
<section id="tab-id" class="tab-content">Content</section>

<!-- 可选：初始激活状态 -->
<section id="tab-id" class="tab-content active">Content</section>
```

#### 5.3.3 推荐 CSS
```css
/* 标签样式 */
.nav-tab {
  /* 基础样式 */
}
.nav-tab.active {
  /* 激活状态样式 */
}
.nav-tab.disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* 内容区域样式 */
.tab-content {
  display: none;
}
.tab-content.active {
  display: block;
}

/* 徽章样式 */
.tab-badge {
  display: inline-block;
  padding: 2px 6px;
  border-radius: 10px;
  background: #ff4444;
  color: white;
  font-size: 12px;
  margin-left: 4px;
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 严重程度 | 描述 | 缓解措施 |
|--------|---------|------|----------|
| **DOM 结构依赖** | 中 | 依赖特定的 class 名和 data 属性 | 文档化约定，添加校验 |
| **事件未清理** | 低 | dispose 中移除事件监听可能不彻底 | 使用 bind 保存引用 |
| **回调异常** | 低 | 用户回调函数抛出异常 | 使用 try-catch 包裹 |
| **ID 冲突** | 低 | data-tab 值与内容 ID 不匹配 | 初始化时添加校验 |

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| 无标签元素 | 正常初始化，但无法切换 |
| 无内容元素 | 标签切换时内容区域无变化 |
| data-tab 与内容 ID 不匹配 | 内容区域无变化 |
| 切换到禁用标签 | 可以切换（需外部控制禁用逻辑） |
| 快速连续切换 | 正常处理，每次切换都触发回调 |
| 回调中再次切换 | 可能导致递归，需谨慎使用 |

### 6.3 改进建议

#### 6.3.1 功能增强
```javascript
// 建议：添加标签动画过渡
// 建议：支持懒加载（首次激活时初始化内容）
// 建议：添加标签拖拽排序
// 建议：支持嵌套标签页
// 建议：添加标签历史记录（前进/后退）
// 建议：支持键盘导航（左右箭头切换）
```

#### 6.3.2 代码重构
```javascript
// 建议：使用 TypeScript 添加类型定义
// 建议：添加配置选项对象
// 建议：支持自定义 class 名
// 建议：提取为独立 npm 包
// 建议：添加单元测试
```

#### 6.3.3 错误处理增强
```javascript
// 建议：初始化时校验 DOM 结构
// 建议：添加开发模式警告
// 建议：提供更详细的错误信息
```

### 6.4 使用示例

#### 6.4.1 基础用法
```javascript
import { TabManager } from './TabManager.js';

const container = document.querySelector('.tab-container');
const tabManager = new TabManager(container);
tabManager.init();

// 监听标签切换
tabManager.onTabChange((newTab, prevTab) => {
  console.log(`Switched from ${prevTab} to ${newTab}`);
});
```

#### 6.4.2 动态控制
```javascript
// 禁用某个标签
tabManager.setTabEnabled('settings', false);

// 隐藏某个标签
tabManager.setTabVisible('advanced', false);

// 添加徽章
tabManager.setTabBadge('notifications', 5);

// 程序化切换
tabManager.switchToTab('pose');
```

#### 6.4.3 与业务逻辑集成
```javascript
// 根据标签初始化不同组件
tabManager.onTabChange((newTab) => {
  // 清理前一个标签的资源
  if (currentTabInstance) {
    currentTabInstance.dispose();
  }
  
  // 初始化新标签
  switch (newTab) {
    case 'sensing':
      currentTabInstance = new SensingTab(document.getElementById('sensing'));
      currentTabInstance.init();
      break;
    case 'pose':
      currentTabInstance = new PoseDetectionCanvas('pose-canvas', {
        zoneId: 'zone_1'
      });
      break;
    // ...
  }
});
```

---

## 7. 附录

### 7.1 设计模式

| 模式 | 应用 |
|------|------|
| **发布-订阅** | onTabChange / notifyTabChange |
| **命令模式** | switchTab / switchToTab |
| **状态模式** | activeTab 状态管理 |

### 7.2 性能考虑

| 方面 | 说明 |
|------|------|
| 内存占用 | 极小，仅保存 DOM 引用和回调数组 |
| 事件监听 | 每个标签一个 click 监听器 |
| 切换性能 | 仅操作 classList，无重排重绘 |
| 可扩展性 | 支持任意数量的标签 |

### 7.3 文件统计

- **总行数**: ~138 行
- **代码行数**: ~110 行
- **注释行数**: ~15 行
- **空行**: ~13 行
- **主要方法**: 11
- **依赖**: 0 个外部 JS 依赖
