# dashboard-hud.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
DashboardHUD 是 WiFi DensePose 3D 可视化系统的 HUD (Heads-Up Display) 叠加层组件，提供：
- 实时连接状态指示
- 系统性能监控 (FPS、延迟)
- 检测统计 (人数、置信度)
- 感知模式标识 (CSI/RSSI/Mock)

### 1.2 在系统中的位置
- **调用方**: `ui/viz.html` - 3D 可视化主页面
- **依赖**: 无外部库依赖，纯原生 DOM API
- **相关组件**: `scene.js`, `body-model.js`, `environment.js`

### 1.3 核心职责
| 职责 | 说明 |
|------|------|
| 数据源标识 | 区分真实数据(CSI)和模拟数据(Mock) |
| 连接状态 | 显示 WebSocket 连接状态 |
| 性能监控 | FPS 计数器、帧时间、消息计数 |
| 检测统计 | 检测到的人数、平均置信度 |
| 系统运行时间 | 显示会话持续时间 |

---

## 2. 功能点目的

### 2.1 数据源横幅 (Data Source Banner)
区分真实数据和模拟数据，防止用户混淆：
- **真实数据**: 绿色横幅 "REAL DATA - LIVE STREAM"
- **模拟数据**: 橙色横幅 "MOCK DATA - DEMO MODE"

### 2.2 连接状态指示
四种状态的可视化：
| 状态 | 颜色 | 动画 |
|------|------|------|
| Connected | 绿色 (#00ff66) | 常亮 + 发光 |
| Disconnected | 灰色 (#666) | 常亮 |
| Connecting | 黄色 (#ffaa00) | 闪烁动画 |
| Error | 红色 (#ff3344) | 常亮 + 发光 |

### 2.3 FPS 监控
- **高 FPS** (≥50): 绿色显示
- **中 FPS** (25-49): 黄色显示
- **低 FPS** (<25): 红色显示

### 2.4 置信度条
- 颜色渐变: 红色(低) → 黄色(中) → 绿色(高)
- HSL 色彩空间: `hue = confidence * 120` (0=红, 60=黄, 120=绿)

---

## 3. 具体技术实现

### 3.1 组件架构
```
DashboardHUD
├── State (状态对象)
├── HUD Element (DOM 容器)
├── Cached DOM References (缓存的 DOM 引用)
└── FPS Tracking (FPS 追踪)
```

### 3.2 状态管理
```javascript
this.state = {
  connectionStatus: 'disconnected',  // connected/disconnected/connecting/error
  isRealData: false,                 // 是否真实数据
  fps: 0,                            // 当前 FPS
  confidence: 0,                     // 检测置信度
  personCount: 0,                    // 检测到的人数
  sensingMode: 'Mock',               // CSI/RSSI/Mock
  latency: 0,                        // 网络延迟(ms)
  messageCount: 0,                   // 接收消息数
  uptime: 0                          // 运行时间(秒)
};
```

### 3.3 FPS 计算算法
```javascript
tickFPS() {
  const now = performance.now();
  this._fpsFrames.push(now);
  
  // 保留最近 1 秒的帧记录
  while (this._fpsFrames.length > 0 && this._fpsFrames[0] < now - 1000) {
    this._fpsFrames.shift();
  }
  
  // 限制更新频率（最多 4 次/秒）
  if (now - this._lastFpsUpdate > 250) {
    this.state.fps = this._fpsFrames.length;
    const frameTime = this._fpsFrames.length > 1
      ? (now - this._fpsFrames[0]) / (this._fpsFrames.length - 1)
      : 0;
    // 更新 DOM...
  }
}
```

### 3.4 UI 布局结构
```
viz-hud (绝对定位覆盖层)
├── hud-banner (顶部数据源横幅)
├── hud-corner (四角装饰线)
│   ├── tl (左上)
│   ├── tr (右上)
│   ├── bl (左下)
│   └── br (右下)
├── hud-top-left (左上信息区)
│   ├── 连接状态
│   ├── 延迟
│   ├── 消息数
│   └── 运行时间
├── hud-top-right (右上 FPS)
│   ├── FPS 数值
│   └── 帧时间
├── hud-bottom-left (左下检测信息)
│   ├── 人数
│   ├── 置信度百分比
│   └── 置信度进度条
├── hud-bottom-right (右下模式)
│   ├── 感知模式徽章
│   └── 产品名称
└── hud-controls-hint (底部控制提示)
```

### 3.5 样式系统
CSS-in-JS 方式，内联在组件中：
- 使用 `pointer-events: none` 确保不阻挡 3D 场景交互
- 等宽字体 (`'Courier New', 'Consolas', monospace`) 营造科技感
- 绝对定位覆盖整个容器
- 半透明背景和发光效果

### 3.6 运行时间格式化
```javascript
const uptimeSec = Math.floor(state.uptime);
if (uptimeSec < 60) {
  return `${uptimeSec}s`;           // 秒
} else if (uptimeSec < 3600) {
  return `${Math.floor(uptimeSec / 60)}m ${uptimeSec % 60}s`;  // 分:秒
} else {
  return `${h}h ${m}m`;             // 时:分
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
/home/sansha/Github/RuView/ui/components/dashboard-hud.js
```

### 4.2 关键类和方法

| 方法 | 行号 | 用途 |
|------|------|------|
| `constructor` | 5-27 | 初始化状态和构建 UI |
| `_build` | 29-331 | 创建 DOM 结构和样式 |
| `updateState` | 334-337 | 更新状态并触发渲染 |
| `tickFPS` | 340-364 | 计算和更新 FPS |
| `_render` | 366-422 | 根据状态更新 DOM |
| `dispose` | 424-428 | 清理 DOM 元素 |

### 4.3 导出接口
```javascript
export class DashboardHUD { ... }
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 类型 | 说明 |
|------|------|------|
| Browser APIs | 原生 | performance.now(), ResizeObserver |
| DOM APIs | 原生 | document.createElement, querySelector |

### 5.2 输入数据格式

#### 状态更新对象
```javascript
{
  connectionStatus: 'connected',  // string
  isRealData: true,               // boolean
  fps: 60,                        // number
  confidence: 0.85,               // number (0-1)
  personCount: 2,                 // number
  sensingMode: 'CSI',             // 'CSI'|'RSSI'|'Mock'
  latency: 25,                    // number (ms)
  messageCount: 1523,             // number
  uptime: 360                     // number (seconds)
}
```

### 5.3 使用示例
```javascript
import { DashboardHUD } from './components/dashboard-hud.js';

const hud = new DashboardHUD(container);

// 每帧调用
hud.tickFPS();

// 更新状态
hud.updateState({
  connectionStatus: 'connected',
  isRealData: true,
  personCount: 2,
  confidence: 0.85
});

// 清理
hud.dispose();
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 高频状态更新 | DOM 操作频繁导致性能下降 | 使用 requestAnimationFrame 批量更新 |
| FPS 计算不准 | 后台标签页 FPS 为 0 | 使用 Page Visibility API 检测 |
| 内存泄漏 | 重复创建 HUD 不清理 | dispose() 方法移除 DOM |
| 样式冲突 | 与其他组件 CSS 冲突 | 使用特定 ID 前缀 |

### 6.2 边界条件

1. **FPS 为 0**: 显示 "-- FPS"
2. **延迟为 0**: 显示 "-- ms"
3. **置信度为 0**: 进度条宽度 0%，显示 "0%"
4. **人数为 0**: 灰色显示，大于 0 时绿色
5. **运行时间为 0**: 显示 "0s"

### 6.3 改进建议

#### 6.3.1 性能优化
- **批量更新**: 使用 requestAnimationFrame 合并多次状态更新
- **虚拟 DOM**: 引入轻量级虚拟 DOM 库
- **CSS 变量**: 使用 CSS 自定义属性减少内联样式操作

#### 6.3.2 功能增强
- **历史图表**: 添加 FPS、延迟、置信度的历史趋势图
- **警报阈值**: 可配置的 FPS/延迟警报
- **性能分析**: 集成 Performance API 收集详细指标
- **导出报告**: 导出会话性能报告

#### 6.3.3 可访问性
- **ARIA 标签**: 添加屏幕阅读器支持
- **高对比度**: 支持高对比度模式
- **字体大小**: 支持字体大小调整

#### 6.3.4 代码改进
- **TypeScript**: 添加类型定义
- **配置化**: 将样式和阈值提取为配置
- **单元测试**: 添加渲染测试
- **主题系统**: 支持亮色/暗色主题切换

### 6.4 技术债务
1. CSS 全部内联，难以维护和覆盖
2. 缺乏配置选项，所有阈值硬编码
3. 没有错误边界，状态更新失败无处理
4. FPS 计算在后台标签页不准确
5. 缺少对触摸设备的手势支持

### 6.5 设计改进
- 考虑使用 CSS Grid 替代绝对定位
- 添加动画过渡效果使状态变化更平滑
- 支持自定义布局配置
- 添加迷你图表展示趋势
