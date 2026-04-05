# sensing.service.js 深度研究文档

## 1. 场景与职责

### 1.1 定位
`sensing.service.js` 是 WiFi-DensePose UI 的 WiFi 感知服务，专门管理与 Python 感知 WebSocket 服务器（端口 8765）的连接。它提供实时 CSI (Channel State Information) 数据接收、信号特征提取和连接状态管理。

### 1.2 核心职责
- **WebSocket 连接管理**: 建立和维护与感知服务器的连接
- **自动重连**: 指数退避重连策略，最大 20 次尝试
- **模拟数据回退**: 连接失败后切换到客户端模拟数据
- **数据源检测**: 区分真实 ESP32 硬件数据和服务器模拟数据
- **RSSI 历史追踪**: 维护 RSSI 值的历史记录用于可视化
- **信号特征提取**: 解析和分发信号特征数据

### 1.3 使用场景
- Sensing 标签页的实时 WiFi 信号可视化
- 3D 高斯 splat 渲染的数据源
- 仪表盘显示连接状态和数据源类型
- RSSI 历史趋势图

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `start()` | 启动服务，尝试连接 WebSocket |
| `stop()` | 停止服务，清理资源 |
| `onData(callback)` | 订阅感知数据更新 |
| `onStateChange(callback)` | 订阅连接状态变更 |
| `getRssiHistory()` | 获取 RSSI 历史记录 |
| `getPerNodeRssiHistory()` | 获取每个节点的 RSSI 历史 |
| `state` (getter) | 获取当前连接状态 |
| `dataSource` (getter) | 获取当前数据源标签 |
| `serverSource` (getter) | 获取原始服务器数据源标识 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 连接建立流程
```
1. 调用 start() → _connect()
2. 设置状态为 'connecting'
3. 创建 WebSocket 连接到 SENSING_WS_URL
4. onopen: 重置重连计数，停止模拟，设置状态为 'connected'
5. 调用 _detectServerSource() 检测数据源类型
6. onmessage: 解析 JSON，调用 _handleData()
7. onclose: 如果不是正常关闭(1000)，调度重连
```

#### 重连策略
```
1. 检查重连次数是否超过 MAX_RECONNECT_ATTEMPTS (20)
2. 超过限制 → 切换到模拟模式
3. 未超过 → 计算退避延迟（指数退避: 1s, 2s, 4s, 8s, 16s）
4. 设置状态为 'reconnecting'
5. 如果尝试次数 >= SIM_FALLBACK_AFTER_ATTEMPTS (5) → 启动模拟
6. 延迟后重新连接
```

#### 数据源检测流程
```
1. WebSocket 连接成功后，请求 /api/v1/status
2. 解析响应中的 source 字段
3. 映射到 UI 数据源标签：
   - 'esp32', 'wifi', 'live' → 'live'
   - 'simulated', 'simulate' → 'server-simulated'
   - 其他 → 'server-simulated'
4. 后续从 WebSocket 消息中实时检测 source 变化
```

#### 模拟数据生成
```
1. 每 SIMULATION_INTERVAL (500ms) 生成一次
2. 使用正弦波生成变化的数据
3. 包含：RSSI、方差、运动带、呼吸带、分类、信号场
4. 标记 _simulated: true 以便 UI 识别
```

### 3.2 数据结构

#### 连接状态
```javascript
'disconnected' | 'connecting' | 'connected' | 'reconnecting' | 'simulated'
```

#### 数据源标签
```javascript
'live'              // 真实 ESP32 硬件
'server-simulated'  // 服务器模拟（无硬件）
'reconnecting'      // 重连中
'simulated'         // 客户端模拟（服务器不可达）
```

#### 感知数据结构
```javascript
{
  type: 'sensing_update',
  timestamp: number,
  source: 'esp32' | 'simulated' | 'simulate',
  _simulated: boolean,  // 客户端模拟标记
  nodes: [{
    node_id: number,
    rssi_dbm: number,
    position: [x, y, z],
    amplitude: number[],
    subcarrier_count: number
  }],
  features: {
    mean_rssi: number,
    variance: number,
    std: number,
    motion_band_power: number,
    breathing_band_power: number,
    dominant_freq_hz: number,
    change_points: number,
    spectral_power: number,
    range: number,
    iqr: number,
    skewness: number,
    kurtosis: number
  },
  classification: {
    motion_level: 'active' | 'present_still' | 'absent',
    presence: boolean,
    confidence: number
  },
  signal_field: {
    grid_size: [x, y, z],
    values: number[]  // 20x20 网格值
  }
}
```

### 3.3 配置常量

```javascript
const SENSING_WS_URL = 'ws://localhost:8765/ws/sensing';  // WebSocket URL
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]; // 退避延迟
const MAX_RECONNECT_ATTEMPTS = 20;                         // 最大重连次数
const SIM_FALLBACK_AFTER_ATTEMPTS = 5;                     // 模拟回退阈值
const SIMULATION_INTERVAL = 500;                           // 模拟数据间隔(ms)
const MAX_HISTORY = 60;                                    // RSSI 历史长度
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**: `/home/sansha/Github/RuView/ui/services/sensing.service.js`

### 4.2 被调用方
```
app.js              → sensingService.start()
SensingTab.js       → sensingService.onData(), onStateChange(), start()
```

### 4.3 关键代码片段

#### WebSocket URL 动态构建（行 14-16）
```javascript
const _wsProto = (typeof window !== 'undefined' && window.location.protocol === 'https:') ? 'wss:' : 'ws:';
const _wsHost  = (typeof window !== 'undefined' && window.location.host) ? window.location.host : 'localhost:3000';
const SENSING_WS_URL = `${_wsProto}//${_wsHost}/ws/sensing`;
```

#### 指数退避重连（行 157-181）
```javascript
_scheduleReconnect() {
  if (this._reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
    this._fallbackToSimulation();
    return;
  }

  const delay = RECONNECT_DELAYS[Math.min(this._reconnectAttempt, RECONNECT_DELAYS.length - 1)];
  this._reconnectAttempt++;

  this._setState('reconnecting');
  this._setDataSource('reconnecting');

  this._reconnectTimer = setTimeout(() => {
    this._connect();
  }, delay);

  if (this._reconnectAttempt >= SIM_FALLBACK_AFTER_ATTEMPTS && this._state !== 'simulated') {
    this._fallbackToSimulation();
  }
}
```

#### 服务器数据源检测（行 278-306）
```javascript
async _detectServerSource() {
  try {
    const resp = await fetch('/api/v1/status');
    if (resp.ok) {
      const json = await resp.json();
      this._applyServerSource(json.source);
    } else {
      this._setDataSource('live');
    }
  } catch {
    this._setDataSource('live');
  }
}

_applyServerSource(rawSource) {
  this._serverSource = rawSource;
  if (rawSource === 'esp32' || rawSource === 'wifi' || rawSource === 'live') {
    this._setDataSource('live');
  } else if (rawSource === 'simulated' || rawSource === 'simulate') {
    this._setDataSource('server-simulated');
  } else {
    this._setDataSource('server-simulated');
  }
}
```

#### 模拟数据生成（行 204-269）
```javascript
_generateSimulatedData() {
  const t = Date.now() / 1000;
  const baseRssi = -45;
  const variance = 1.5 + Math.sin(t * 0.1) * 1.0;
  const motionBand = 0.05 + Math.abs(Math.sin(t * 0.3)) * 0.15;
  const breathBand = 0.03 + Math.abs(Math.sin(t * 0.05)) * 0.08;
  
  // Generate 20x20 signal field
  const gridSize = 20;
  const values = [];
  for (let iz = 0; iz < gridSize; iz++) {
    for (let ix = 0; ix < gridSize; ix++) {
      // ... Gaussian blob calculation
    }
  }

  return {
    type: 'sensing_update',
    timestamp: t,
    source: 'simulated',
    _simulated: true,  // Machine-readable marker
    // ... features, classification, signal_field
  };
}
```

#### RSSI 历史更新（行 327-347）
```javascript
_handleData(data) {
  // Update RSSI history for sparkline
  if (data.features && data.features.mean_rssi != null) {
    this._rssiHistory.push(data.features.mean_rssi);
    if (this._rssiHistory.length > this._maxHistory) {
      this._rssiHistory.shift();
    }
  }

  // Per-node RSSI tracking
  if (data.node_features) {
    for (const nf of data.node_features) {
      if (!this._perNodeRssiHistory[nf.node_id]) {
        this._perNodeRssiHistory[nf.node_id] = [];
      }
      this._perNodeRssiHistory[nf.node_id].push(nf.rssi_dbm);
      // ... limit history
    }
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
- **无 ES6 导入**: 纯独立模块，无外部依赖

### 5.2 浏览器 API
- `WebSocket`: WebSocket 连接
- `fetch()`: 服务器状态检测
- `setTimeout/clearTimeout`: 定时器管理
- `setInterval/clearInterval`: 模拟数据生成

### 5.3 后端交互

#### WebSocket 服务器
- **地址**: `ws://localhost:8765/ws/sensing`（或相对路径 `/ws/sensing`）
- **协议**: 自定义 JSON 协议
- **消息类型**: `sensing_update`

#### HTTP 状态端点
- **路径**: `/api/v1/status`
- **用途**: 检测服务器数据源类型

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: WebSocket URL 硬编码
- **问题**: 行 16 的 `SENSING_WS_URL` 在 SSR 环境下可能出错
- **影响**: 服务端渲染时 `window` 未定义
- **建议**: 添加更完善的 SSR 检测，或从配置注入

#### 风险 2: 模拟数据延迟启动
- **问题**: 行 178-180 在 5 次失败后启动模拟，但用户可能希望立即看到数据
- **影响**: 初始 5-10 秒内无数据显示
- **建议**: 添加配置选项控制延迟时间

#### 风险 3: 状态检测竞态条件
- **问题**: `_detectServerSource()` 和 WebSocket 消息可能同时更新数据源
- **影响**: 短暂的状态不一致
- **建议**: 添加状态锁或优先级机制

#### 风险 4: 内存泄漏（监听器）
- **问题**: `_listeners` 和 `_stateListeners` 使用 Set，但组件卸载时可能未清理
- **影响**: 长期运行可能内存增长
- **建议**: 添加弱引用或自动清理机制

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|------|----------|------|
| WebSocket 构造失败 | 立即切换到模拟 | ✅ 合理 |
| 无效 JSON 消息 | 警告日志，忽略 | ✅ 合理 |
| 网络瞬间中断 | 重连，5次后模拟 | ✅ 合理 |
| 服务器切换数据源 | 实时检测并更新 | ✅ 合理 |
| 多节点数据 | 分别追踪 RSSI | ✅ 合理 |
| 节点数据缺失 | 使用默认值 | ⚠️ 添加缺失标记 |

### 6.3 改进建议

#### 建议 1: 添加连接质量指标
```javascript
// 跟踪连接质量
this._connectionQuality = {
  reconnectRate: 0,      // 重连频率
  messageLatency: [],    // 消息延迟历史
  dropRate: 0            // 丢包率
};
```

#### 建议 2: 添加数据验证
```javascript
// 验证感知数据完整性
_validateSensingData(data) {
  const required = ['type', 'timestamp', 'features', 'classification'];
  return required.every(field => data.hasOwnProperty(field));
}
```

#### 建议 3: 添加数据压缩支持
```javascript
// 如果后端支持二进制数据
ws.binaryType = 'arraybuffer';
ws.onmessage = (evt) => {
  if (evt.data instanceof ArrayBuffer) {
    const data = this._decompress(evt.data);
  }
};
```

#### 建议 4: 添加离线模式
```javascript
// 完全离线时使用本地存储的数据
_enableOfflineMode() {
  const cached = localStorage.getItem('sensing_cache');
  if (cached) {
    this._replayCachedData(JSON.parse(cached));
  }
}
```

#### 建议 5: 添加多服务器支持
```javascript
// 支持故障转移到备用服务器
this._servers = ['ws://primary:8765', 'ws://backup:8765'];
this._currentServerIndex = 0;

_connect() {
  const url = this._servers[this._currentServerIndex];
  // ... 连接逻辑，失败时切换到下一个
}
```

### 6.4 测试覆盖
- **当前**: 无直接单元测试
- **建议**: 添加 Mock WebSocket 测试

---

## 7. 版本与变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| 2024 | 添加模拟数据回退 | - |
| 2024 | 添加数据源检测 | - |
| 2024 | 添加每节点 RSSI 追踪 | - |

---

## 8. 相关文档

- [SensingTab.js 研究](../components/SensingTab.js_research.md)
- [gaussian-splats.js 研究](../components/gaussian-splats.js_research.md)
- [app.js 研究](../app.js_research.md)
