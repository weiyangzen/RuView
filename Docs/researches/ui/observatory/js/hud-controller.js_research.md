# hud-controller.js 研究文档

## 1. 场景与职责

`hud-controller.js` 是 RuView Observatory 3D 可视化系统的核心 UI 控制器模块，负责管理所有基于 DOM 的 HUD（平视显示器）元素。该模块将 HUD 功能从主场景类中分离，实现关注点分离，提高代码可维护性。

**核心职责：**
- 生命体征数据显示（心率、呼吸率、置信度）
- 信号指标显示（RSSI、方差、运动功率）
- 场景描述和边缘模块徽章管理
- 设置对话框的完整交互逻辑
- 快速场景选择下拉菜单
- 数据源的实时状态指示（LIVE/DEMO）
- RSSI 历史数据的 Sparkline 图表渲染

## 2. 功能点目的

### 2.1 生命体征显示
实现平滑过渡的生命体征可视化：
- **数值显示**：心率（HR）、呼吸率（BR）、置信度（CONF）
- **颜色编码**：根据数值范围自动切换颜色（绿色/琥珀色/红色）
- **进度条**：可视化当前数值相对于最大值的占比
- **平滑过渡**：使用 Lerp 算法实现数值变化的平滑动画

### 2.2 设置对话框
提供完整的可视化参数配置界面：
- **多标签页**：视觉效果、骨骼、环境、相机、数据等分类
- **预设系统**：内置 5 种预设（foundation/cinematic/minimal/neon/tactical/medical）
- **实时预览**：所有调整即时反映在 3D 场景中
- **持久化**：使用 localStorage 保存用户设置

### 2.3 场景管理
- **场景描述**：根据当前场景显示对应的描述文本
- **边缘模块徽章**：显示当前激活的 AI 边缘模块
- **快速切换**：顶部栏提供场景快速选择

### 2.4 数据源管理
- **自动检测**：支持 WebSocket 实时数据自动探测
- **状态指示**：通过颜色点和标签显示当前数据源状态
- **回退机制**：WebSocket 断开时自动回退到演示模式

## 3. 具体技术实现

### 3.1 生命体征颜色编码算法

```javascript
function vitalColor(type, value) {
  if (value <= 0) return 'var(--text-secondary)';
  if (type === 'hr') {
    if (value < 50 || value > 130) return 'var(--red-alert)';
    if (value < 60 || value > 100) return 'var(--amber)';
    return 'var(--green-glow)';
  }
  if (type === 'br') {
    if (value < 8 || value > 28) return 'var(--red-alert)';
    if (value < 12 || value > 20) return 'var(--amber)';
    return 'var(--green-glow)';
  }
  if (type === 'conf') {
    if (value < 40) return 'var(--red-alert)';
    if (value < 70) return 'var(--amber)';
    return 'var(--green-glow)';
  }
}
```

**阈值定义：**
| 指标 | 危险范围 | 警告范围 | 正常范围 |
|------|----------|----------|----------|
| 心率 (HR) | <50 或 >130 | 50-60 或 100-130 | 60-100 |
| 呼吸率 (BR) | <8 或 >28 | 8-12 或 20-28 | 12-20 |
| 置信度 (CONF) | <40 | 40-70 | >70 |

### 3.2 平滑过渡实现

```javascript
// Lerp state for smooth vital-sign transitions
this._lerpHr = 0;
this._lerpBr = 0;
this._lerpConf = 0;

updateHUD(data, demoData) {
  const targetHr = vs.heart_rate_bpm || 0;
  const targetBr = vs.breathing_rate_bpm || 0;
  const targetConf = Math.round((cls.confidence || 0) * 100);
  
  // Smooth lerp transitions (blend 4% per frame toward target — very stable)
  const lerpFactor = 0.04;
  this._lerpHr = targetHr > 0 ? lerp(this._lerpHr, targetHr, lerpFactor) : 0;
  this._lerpBr = targetBr > 0 ? lerp(this._lerpBr, targetBr, lerpFactor) : 0;
  this._lerpConf = targetConf > 0 ? lerp(this._lerpConf, targetConf, lerpFactor) : 0;
}
```

**设计原理：**
- 每帧向目标值混合 4%，约 1 秒内达到 95% 接近
- 避免数值突变造成的视觉闪烁
- 目标值为 0 时直接显示 "--"

### 3.3 Sparkline 图表渲染

```javascript
updateSparkline(data) {
  const rssi = data?.features?.mean_rssi;
  if (rssi == null || !this._sparklineCtx) return;
  this._rssiHistory.push(rssi);
  if (this._rssiHistory.length > 60) this._rssiHistory.shift();
  
  const ctx = this._sparklineCtx;
  const w = ctx.canvas.width, h = ctx.canvas.height;
  ctx.clearRect(0, 0, w, h);
  
  ctx.beginPath();
  ctx.strokeStyle = '#2090ff';
  ctx.lineWidth = 1.5;
  ctx.shadowColor = '#2090ff';
  ctx.shadowBlur = 4;
  
  for (let i = 0; i < this._rssiHistory.length; i++) {
    const x = (i / (this._rssiHistory.length - 1)) * w;
    const norm = Math.max(0, Math.min(1, (this._rssiHistory[i] + 80) / 60));
    const y = h - norm * h;
    i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  }
  ctx.stroke();
}
```

**技术细节：**
- 保留最近 60 个数据点（约 1 秒 @ 60fps）
- RSSI 范围映射：-80 dBm 到 -20 dBm 映射到 0-1
- 使用阴影效果增强发光感
- 底部渐变填充增加视觉层次

### 3.4 预设系统实现

```javascript
export const PRESETS = {
  foundation: {},  // 使用 DEFAULTS
  cinematic: {
    bloom: 1.2, bloomRadius: 0.5, bloomThresh: 0.2,
    exposure: 0.8, vignette: 0.7, grain: 0.04, chromatic: 0.002,
    glow: 0.6, trail: 0.8, aura: 0.06, field: 0.4,
    waves: 0.7, ambient: 0.25, reflect: 0.5, fov: 40, orbitSpeed: 0.08,
  },
  minimal: { /* ... */ },
  neon: { /* ... */ },
  tactical: { /* ... */ },
  medical: { /* ... */ },
};
```

**预设特点：**
- `cinematic`：电影级光晕和暗角，适合演示
- `minimal`：简洁线条，减少视觉干扰
- `neon`：高饱和度发光效果，赛博朋克风格
- `tactical`：军事风格，强调功能性
- `medical`：医疗监测风格，冷静色调

### 3.5 场景边缘模块映射

```javascript
const SCENARIO_EDGE_MODULES = {
  auto:              [],
  empty_room:        [],
  single_breathing:  ['VITALS'],
  two_walking:       ['GAIT', 'TRACKING'],
  fall_event:        ['FALL', 'VITALS'],
  sleep_monitoring:  ['VITALS', 'APNEA'],
  intrusion_detect:  ['PRESENCE', 'ALERT'],
  gesture_control:   ['GESTURE', 'DTW'],
  crowd_occupancy:   ['OCCUPANCY'],
  search_rescue:     ['MAT', 'VITALS', 'PRESENCE'],
  elderly_care:      ['GAIT', 'VITALS', 'FALL'],
  fitness_tracking:  ['GESTURE', 'GAIT'],
  security_patrol:   ['PRESENCE', 'ALERT', 'TRACKING'],
};
```

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
ui/observatory/js/hud-controller.js
```

### 4.2 导出接口
```javascript
export const SCENARIO_NAMES = [...];        // 场景名称列表
export const DEFAULTS = {...};              // 默认设置值
export const SETTINGS_VERSION = '6';        // 设置版本号
export const PRESETS = {...};               // 预设配置

export class HudController {
  constructor(observatory)
  initSettings()                            // 初始化设置对话框
  initQuickSelect()                         // 初始化快速选择
  toggleSettings()                          // 切换设置对话框显示
  saveSettings()                            // 保存设置到 localStorage
  applyPreset(preset)                       // 应用预设
  updateSourceBadge(dataSource, ws)         // 更新数据源指示
  updateHUD(data, demoData)                 // 更新 HUD 显示
  updateSparkline(data)                     // 更新 Sparkline 图表
}
```

### 4.3 调用方
**被导入于：**
- `ui/observatory/js/main.js` - 主场景类，创建 HudController 实例

**调用关系：**
```javascript
// main.js
import { HudController, DEFAULTS, SETTINGS_VERSION, PRESETS, SCENARIO_NAMES } from './hud-controller.js';

this._hud = new HudController(this);
this._hud.initSettings();
this._hud.initQuickSelect();

// 在动画循环中
this._hud.updateHUD(data, this._demoData);
this._hud.updateSparkline(data);
```

### 4.4 依赖关系
**导入依赖：**
- 无外部库依赖，纯原生 JavaScript

**HTML/DOM 依赖：**
该模块依赖以下 DOM 元素：
- `settings-overlay` - 设置对话框容器
- `settings-btn`, `settings-close` - 设置按钮
- `stab` (class) - 设置标签页
- `opt-bloom`, `opt-bloom-radius`, ... - 各种设置输入控件
- `hr-value`, `br-value`, `conf-value` - 生命体征显示元素
- `hr-bar`, `br-bar`, `conf-bar` - 进度条元素
- `rssi-sparkline` - Sparkline Canvas
- `scenario-quick-select` - 场景选择下拉框
- `data-source-badge`, `data-source-label` - 数据源指示
- `scenario-description` - 场景描述
- `edge-modules-bar` - 边缘模块徽章容器
- `persons-dots` - 人员数量点状指示

## 5. 依赖与外部交互

### 5.1 Observatory 类交互

`HudController` 通过构造函数接收 `Observatory` 实例，用于访问：

```javascript
this._obs = observatory;

// 访问的属性/方法：
this._obs.settings                    // 设置对象
this._obs._postProcessing._bloomPass  // 后期处理效果
this._obs._renderer.toneMappingExposure
this._obs._grid.visible               // 网格可见性
this._obs._roomWire.visible           // 房间线框可见性
this._obs._camera                     // 相机
this._obs._controls                   // 轨道控制器
this._obs._demoData                   // 演示数据生成器
this._obs._applyColors()              // 应用颜色
this._obs._applyPostSettings()        // 应用后期设置
this._obs._connectWS()                // 连接 WebSocket
this._obs._disconnectWS()             // 断开 WebSocket
```

### 5.2 DemoDataGenerator 交互

```javascript
// 从 demoData 获取信息
demoData._autoMode        // 是否自动模式
demoData.currentScenario  // 当前场景
demoData.setCycleDuration(v)  // 设置循环时长
demoData.setScenario(e.target.value)  // 设置场景
```

### 5.3 数据格式

**updateHUD 期望的数据结构：**
```javascript
{
  vital_signs: {
    heart_rate_bpm: number,
    breathing_rate_bpm: number
  },
  features: {
    mean_rssi: number,
    variance: number,
    motion_band_power: number
  },
  classification: {
    confidence: number,      // 0-1
    motion_level: string,    // 'absent' | 'present_still' | 'active'
    presence: boolean,
    fall_detected: boolean
  },
  estimated_persons: number,
  persons: [...]
}
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

1. **DOM 元素依赖风险**
   - 问题：硬编码的 DOM ID，如果 HTML 结构变更会导致功能失效
   - 建议：添加元素存在性检查，提供有意义的错误提示
   ```javascript
   const el = document.getElementById('hr-value');
   if (!el) console.warn('[HudController] Missing element: hr-value');
   ```

2. **localStorage 限制**
   - 问题：设置数据可能超过 localStorage 配额（通常 5MB）
   - 建议：添加 try-catch 和存储空间检查

3. **内存泄漏**
   - 问题：事件监听器未清理（虽然页面刷新时会清理）
   - 建议：添加 `destroy()` 方法用于 SPA 场景

4. **性能问题**
   - 问题：`updateHUD` 每帧调用，频繁操作 DOM
   - 建议：使用 requestAnimationFrame 节流或虚拟 DOM

### 6.2 边界条件

1. **数值边界**
   - 心率/呼吸率：负值处理（显示 "--"）
   - RSSI：-100 以下或 0 以上的异常值
   - 置信度：超过 100% 的截断处理

2. **数据缺失**
   - 部分字段缺失时的降级显示
   - WebSocket 断开时的状态处理

3. **浏览器兼容性**
   - localStorage 被禁用时的降级
   - Canvas 2D 不支持时的降级

### 6.3 改进建议

1. **架构改进**
   ```javascript
   // 建议：使用发布-订阅模式解耦
   class HudController {
     constructor(observatory) {
       this._eventBus = new EventBus();
       observatory.subscribe('data-update', this._onDataUpdate.bind(this));
     }
   }
   ```

2. **性能优化**
   ```javascript
   // 建议：DOM 更新节流
   updateHUD(data, demoData) {
     if (this._throttleTimer) return;
     this._throttleTimer = requestAnimationFrame(() => {
       this._throttleTimer = null;
       this._doUpdateHUD(data, demoData);
     });
   }
   ```

3. **可测试性**
   ```javascript
   // 建议：提取 DOM 操作层
   class HUDRenderer {
     renderVitals(vitals) { /* ... */ }
     renderSparkline(data) { /* ... */ }
   }
   ```

4. **功能增强**
   - 添加历史数据图表（不仅限于 Sparkline）
   - 支持自定义阈值设置
   - 添加警报声音提示
   - 支持多语言国际化

5. **代码质量**
   - 添加 TypeScript 类型定义
   - 添加单元测试（使用 JSDOM）
   - 完善 JSDoc 注释

### 6.4 配置建议

**CSS 变量依赖：**
该模块依赖以下 CSS 变量：
```css
--text-primary
--text-secondary
--green-glow
--amber
--red-alert
--red-heart
--blue-signal
--green-bright
```

确保在 `ui/observatory/index.html` 或相关 CSS 文件中定义这些变量。
