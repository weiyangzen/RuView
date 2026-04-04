# DashboardTab.js 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`DashboardTab.js` 是 WiFi-DensePose UI 系统的**仪表盘标签页组件**，负责展示系统整体健康状态、实时统计数据和硬件连接状态。它是用户进入系统后首先看到的核心监控界面。

### 1.2 核心职责
- **系统健康监控**: 展示 API、流服务、硬件等组件的健康状态
- **实时统计数据**: 显示检测人数、准确率、采样率等关键指标
- **数据源指示**: 区分 ESP32 实时数据、服务器模拟数据和离线模式
- **系统资源监控**: 展示 CPU、内存、磁盘使用率
- **区域统计**: 显示各检测区域的人员分布

### 1.3 使用场景
| 场景 | 说明 |
|------|------|
| 系统概览 | 用户快速了解系统运行状态 |
| 故障排查 | 通过健康状态指示器定位问题组件 |
| 性能监控 | 实时查看系统资源使用情况 |
| 数据源确认 | 确认当前数据来源是硬件还是模拟 |

---

## 2. 功能点目的

### 2.1 健康状态展示
```javascript
// 组件状态映射
const componentMap = {
  'pose': 'inference',      // 姿态估计推理服务
  'stream': 'streaming',    // 数据流服务
  'hardware': 'hardware'    // 硬件连接状态
};
```
- **目的**: 将后端组件状态映射为前端可理解的 UI 状态
- **价值**: 帮助用户快速识别故障组件

### 2.2 数据源指示器
```javascript
const config = {
  'live':             { text: 'ESP32',     status: 'healthy', msg: 'Real hardware connected' },
  'server-simulated': { text: 'SIMULATED', status: 'warning', msg: 'Server running without hardware' },
  'reconnecting':     { text: 'RECONNECTING', status: 'degraded', msg: 'Attempting to connect...' },
  'simulated':        { text: 'OFFLINE',   status: 'unhealthy', msg: 'Server unreachable, local fallback' }
};
```
- **目的**: 清晰区分四种数据源状态
- **价值**: 避免用户混淆真实数据和模拟数据

### 2.3 实时统计更新
- **5秒周期更新**: `statsInterval = setInterval(() => this.updateLiveStats(), 5000)`
- **数据来源**: `poseService.getCurrentPose()` 和 `poseService.getZonesSummary()`
- **目的**: 提供近实时的检测统计

---

## 3. 具体技术实现

### 3.1 类结构与初始化流程

```javascript
export class DashboardTab {
  constructor(containerElement) {
    this.container = containerElement;
    this.statsElements = {};        // DOM 元素缓存
    this.healthSubscription = null; // 健康状态订阅
    this.statsInterval = null;      // 统计更新定时器
  }

  async init() {
    this.cacheElements();           // 1. 缓存 DOM 元素
    await this.loadInitialData();   // 2. 加载初始数据
    this.startMonitoring();         // 3. 启动监控
  }
}
```

### 3.2 关键数据流

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  healthService  │────▶│ subscribeToHealth│────▶│ updateHealthStatus
│  (健康服务)      │     │ (订阅健康更新)    │     │ (更新UI状态)     │
└─────────────────┘     └──────────────────┘     └─────────────────┘

┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ sensingService  │────▶│ onStateChange    │────▶│ updateDataSourceIndicator
│ (感知服务)       │     │ (状态变更监听)    │     │ (更新数据源指示)  │
└─────────────────┘     └──────────────────┘     └─────────────────┘

┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  poseService    │────▶│  getStats(1)     │────▶│   updateStats   
│ (姿态服务)       │     │ (获取统计数据)    │     │ (更新统计展示)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

### 3.3 健康状态处理逻辑

```javascript
updateHealthStatus(health) {
  // 1. 更新整体状态
  const overallStatus = this.container.querySelector('.overall-health');
  overallStatus.className = `overall-health status-${health.status}`;
  
  // 2. 更新各组件状态
  Object.entries(health.components).forEach(([component, status]) => {
    this.updateComponentStatus(component, status);
  });
  
  // 3. 更新系统指标
  if (health.metrics) {
    this.updateSystemMetrics(health.metrics);
  }
}
```

### 3.4 系统指标解析

```javascript
updateSystemMetrics(metrics) {
  // 支持两种数据结构
  // 后端返回: system_metrics.cpu.percent
  // Mock返回: metrics.cpu_percent
  const systemMetrics = metrics.system_metrics || metrics;
  const cpuPercent = systemMetrics.cpu?.percent || systemMetrics.cpu_percent;
  const memoryPercent = systemMetrics.memory?.percent || systemMetrics.memory_percent;
  const diskPercent = systemMetrics.disk?.percent || systemMetrics.disk_percent;
  
  // 更新进度条样式
  fill.className = `progress-fill ${this.getProgressClass(percent)}`;
}

getProgressClass(percent) {
  if (percent >= 90) return 'critical';  // 红色
  if (percent >= 75) return 'warning';   // 黄色
  return 'normal';                        // 绿色
}
```

### 3.5 区域统计渲染

```javascript
updateZonesDisplay(zonesSummary) {
  // 处理两种区域数据格式
  let zones = {};
  if (zonesSummary && zonesSummary.zones) {
    zones = zonesSummary.zones;
  } else if (zonesSummary && typeof zonesSummary === 'object') {
    zones = zonesSummary;
  }
  
  // 使用安全 DOM 方法防止 XSS
  const zoneNameSpan = document.createElement('span');
  zoneNameSpan.className = 'zone-name';
  zoneNameSpan.textContent = zoneId;  // 使用 textContent 而非 innerHTML
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖关系

```
DashboardTab.js
├── services/health.service.js    # 健康检查服务
├── services/pose.service.js      # 姿态检测服务
└── services/sensing.service.js   # 感知数据服务
```

### 4.2 关键方法调用链

| 方法 | 调用路径 | 触发频率 |
|------|----------|----------|
| `updateHealthStatus` | healthService.subscribeToHealth → callback | 30秒/次 |
| `updateLiveStats` | setInterval → poseService.getCurrentPose | 5秒/次 |
| `updateDataSourceIndicator` | sensingService.onStateChange → callback | 实时 |
| `updateSystemMetrics` | updateHealthStatus → 解析 metrics | 30秒/次 |

### 4.3 DOM 查询选择器

```javascript
// 系统统计元素
'.system-stats [data-stat="body-regions"] .stat-value'
'.system-stats [data-stat="sampling-rate"] .stat-value'
'.system-stats [data-stat="accuracy"] .stat-value'
'.system-stats [data-stat="hardware-cost"] .stat-value'

// 状态指示器
'#dashboard-datasource'
'.api-status', '.stream-status', '.hardware-status'

// 资源使用进度条
'.progress-bar[data-type="cpu"]'
'.progress-bar[data-type="memory"]'
'.progress-bar[data-type="disk"]'
```

---

## 5. 依赖与外部交互

### 5.1 服务依赖

| 服务 | 用途 | 关键方法 |
|------|------|----------|
| `healthService` | 系统健康监控 | `subscribeToHealth()`, `startHealthMonitoring()` |
| `poseService` | 获取检测统计 | `getStats()`, `getCurrentPose()`, `getZonesSummary()` |
| `sensingService` | 数据源状态 | `onStateChange()`, `onData()`, `dataSource` |

### 5.2 API 端点

```javascript
// health.service.js 中定义
ENDPOINTS.HEALTH.SYSTEM  // GET /health/health
ENDPOINTS.INFO           // GET /api/v1/info

// pose.service.js 中定义
ENDPOINTS.POSE.CURRENT        // GET /api/v1/pose/current
ENDPOINTS.POSE.ZONES_SUMMARY  // GET /api/v1/pose/zones/summary
ENDPOINTS.POSE.STATS          // GET /api/v1/pose/stats
```

### 5.3 事件订阅管理

```javascript
startMonitoring() {
  // 健康状态订阅
  this.healthSubscription = healthService.subscribeToHealth(health => {
    this.updateHealthStatus(health);
  });
  
  // 感知服务状态订阅
  this._sensingUnsub = sensingService.onStateChange(() => {
    this.updateDataSourceIndicator();
  });
  
  // 感知数据订阅（捕获流中数据源变化）
  this._sensingDataUnsub = sensingService.onData(() => {
    this.updateDataSourceIndicator();
  });
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 影响 | 当前处理 |
|--------|------|----------|
| DensePose API 未启动 | 初始化失败 | try-catch 静默处理，记录日志 |
| 数据结构不一致 | 指标解析错误 | 兼容两种数据结构（嵌套/扁平） |
| XSS 攻击 | 安全漏洞 | 使用 textContent 替代 innerHTML |
| 内存泄漏 | 组件卸载后定时器残留 | dispose() 方法清理所有订阅 |

### 6.2 边界情况

```javascript
// 1. 无区域数据时显示默认区域
if (Object.keys(zones).length === 0) {
  ['zone_1', 'zone_2', 'zone_3', 'zone_4'].forEach(zoneId => {
    // 显示 undefined 占位
  });
}

// 2. 无姿态数据时
if (!poseData.persons || poseData.persons.length === 0) {
  avgConfidence.textContent = '0%';
}

// 3. 健康状态为空
if (!health) return;
```

### 6.3 改进建议

#### 6.3.1 性能优化
```javascript
// 建议: 添加防抖处理，避免频繁 DOM 操作
import { debounce } from '../utils/debounce.js';

this.updateHealthStatus = debounce(this._updateHealthStatus.bind(this), 100);
```

#### 6.3.2 错误处理增强
```javascript
// 建议: 添加重试机制和错误边界
async loadInitialData() {
  const maxRetries = 3;
  for (let i = 0; i < maxRetries; i++) {
    try {
      const info = await healthService.getApiInfo();
      this.updateApiInfo(info);
      break;
    } catch (error) {
      if (i === maxRetries - 1) {
        this.showError(`Failed to load dashboard data: ${error.message}`);
      }
      await delay(1000 * (i + 1));
    }
  }
}
```

#### 6.3.3 可访问性改进
```javascript
// 建议: 添加 ARIA 属性
updateDataSourceIndicator() {
  const el = this.container.querySelector('#dashboard-datasource');
  el.setAttribute('role', 'status');
  el.setAttribute('aria-live', 'polite');
  el.setAttribute('aria-label', `Data source: ${cfg.text}`);
}
```

#### 6.3.4 数据可视化增强
- 建议添加历史趋势图表（使用 Chart.js 或 D3.js）
- 建议添加资源使用的实时曲线图
- 建议添加检测准确率的历史趋势

### 6.4 测试建议

```javascript
// 单元测试要点
describe('DashboardTab', () => {
  it('should handle missing API gracefully', () => {});
  it('should update health status correctly', () => {});
  it('should format large numbers correctly', () => {});
  it('should clean up subscriptions on dispose', () => {});
  it('should handle XSS in zone names', () => {});
});
```

---

## 7. 总结

`DashboardTab.js` 是一个设计良好的监控组件，通过清晰的分层架构实现了系统状态的实时展示。其核心优势包括：

1. **健壮的错误处理**: 对 DensePose API 不可用的场景做了优雅降级
2. **安全的设计**: 使用 textContent 防止 XSS 攻击
3. **清晰的职责分离**: 数据获取、状态管理、UI 更新各司其职
4. **完善的资源清理**: dispose() 方法确保无内存泄漏

主要改进方向应聚焦于性能优化（防抖/节流）、可访问性增强和可视化能力提升。
