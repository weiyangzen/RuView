# sensing.service.js 深度研究文档

## 场景与职责

`SensingService` 是 WiFi-DensePose UI 的 WiFi 感知数据服务，专门管理与 Python 感知 WebSocket 服务器（端口 8765）的连接。它处理 CSI（Channel State Information）数据、RSSI 信号强度和人体存在检测的实时数据流。

**核心职责：**
1. **WebSocket 连接管理** - 连接/断开感知服务器
2. **自动重连机制** - 指数退避重连策略
3. **模拟数据回退** - 服务器不可用时生成模拟数据
4. **数据源检测** - 区分真实 ESP32 硬件数据和服务器模拟数据
5. **RSSI 历史追踪** - 维护信号强度历史用于可视化
6. **状态管理** - 连接状态和数据源标签管理

---

## 功能点目的

### 1. 智能重连策略
- **目的**：在网络不稳定时保持连接，避免频繁切换
- **实现**：
  - 指数退避：1s, 2s, 4s, 8s, 16s
  - 最大重试次数：20 次
  - 模拟回退阈值：5 次失败后启动模拟
- **价值**：短暂网络抖动不会立即切换到模拟模式

### 2. 数据源透明化
- **目的**：让 UI 清楚知道数据来源
- **实现**：
  - `dataSource` 属性：'live', 'server-simulated', 'reconnecting', 'simulated'
  - 从服务器状态端点检测数据源
  - 每帧数据包含 `_simulated` 标记
- **价值**：用户知情权，调试便利

### 3. 模拟数据生成
- **目的**：服务器不可用时保持 UI 可用
- **实现**：
  - 正弦波动生成 RSSI 值
  - 2D 高斯分布模拟信号场
  - 动态运动/呼吸频带功率
- **价值**：离线开发、演示、故障降级

### 4. 多节点 RSSI 追踪
- **目的**：支持多个 ESP32 节点的信号追踪
- **实现**：
  - 全局 RSSI 历史（`rssiHistory`）
  - 每节点 RSSI 历史（`perNodeRssiHistory`）
  - 环形缓冲区（最大 60 条）
- **价值**：多节点部署的信号可视化

---

## 具体技术实现

### 关键流程

#### 1. 连接启动流程
```
start()
  ↓
_connect()
  ↓
创建 WebSocket (ws://host/ws/sensing)
  ↓
onopen: 重置重试计数，检测服务器数据源
  ↓
onmessage: 解析 JSON，处理数据
  ↓
onclose: 如非正常关闭，调度重连
```

#### 2. 重连调度流程
```
_scheduleReconnect()
  ↓
检查是否超过最大重试次数
  ↓
计算退避延迟（指数增长）
  ↓
设置状态为 'reconnecting'
  ↓
延迟后再次连接
  ↓
如超过 5 次失败，启动模拟模式
```

#### 3. 模拟数据生成流程
```
_fallbackToSimulation()
  ↓
设置状态为 'simulated'
  ↓
每 500ms 生成模拟数据
  ↓
_generateSimulatedData()
  - 计算时间因子 t
  - 生成基础 RSSI (-45dBm + 波动)
  - 生成 20×20 信号场
  - 添加模拟人体存在
  - 计算运动/呼吸频带
  - 返回完整数据包
```

#### 4. 服务器数据源检测
```
_detectServerSource()
  ↓
GET /api/v1/status
  ↓
解析 source 字段
  ↓
_applyServerSource(rawSource)
  - 'esp32'/'wifi'/'live' → 'live'
  - 'simulated'/'simulate' → 'server-simulated'
  - 其他 → 'server-simulated'
```

### 数据结构

#### SensingService 实例状态
```javascript
{
  _ws: WebSocket | null,
  _listeners: Set<Function>,           // 数据订阅者
  _stateListeners: Set<Function>,      // 状态订阅者
  _reconnectAttempt: number,           // 当前重试次数
  _reconnectTimer: number | null,
  _simTimer: number | null,
  _state: 'disconnected' | 'connecting' | 'connected' | 'reconnecting' | 'simulated',
  _dataSource: 'live' | 'server-simulated' | 'reconnecting' | 'simulated',
  _serverSource: string | null,        // 原始服务器 source 值
  _lastMessage: object | null,
  _rssiHistory: number[],              // 全局 RSSI 历史
  _maxHistory: 60,
  _perNodeRssiHistory: { [nodeId]: number[] }
}
```

#### 模拟数据格式
```javascript
{
  type: 'sensing_update',
  timestamp: number,                   // 秒级时间戳
  source: 'simulated',
  _simulated: true,                    // 机器可读标记
  nodes: [{
    node_id: number,
    rssi_dbm: number,                  // 基础 RSSI + 正弦波动
    position: [x, y, z],
    amplitude: [],
    subcarrier_count: 0
  }],
  features: {
    mean_rssi: number,
    variance: number,                  // 1.5 + sin(t*0.1)*1.0
    std: number,
    motion_band_power: number,         // 运动频带功率
    breathing_band_power: number,      // 呼吸频带功率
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
    grid_size: [20, 1, 20],
    values: number[]                    // 400 个归一化值 (20×20)
  }
}
```

#### 信号场生成算法
```javascript
_generateSimulatedData() {
  const gridSize = 20;
  const values = [];
  
  for (let iz = 0; iz < gridSize; iz++) {
    for (let ix = 0; ix < gridSize; ix++) {
      const cx = gridSize / 2, cy = gridSize / 2;
      const dist = Math.sqrt((ix - cx) ** 2 + (iz - cy) ** 2);
      
      // 基础衰减场
      let v = Math.max(0, 1 - dist / (gridSize * 0.7)) * 0.3;
      
      // 模拟人体（高斯 blob）
      const bx = cx + 3 * Math.sin(t * 0.2);
      const by = cy + 2 * Math.cos(t * 0.15);
      const bodyDist = Math.sqrt((ix - bx) ** 2 + (iz - by) ** 2);
      
      if (isPresent) {
        v += Math.exp(-bodyDist * bodyDist / 8) * (0.3 + motionBand * 3);
      }
      
      values.push(Math.min(1, Math.max(0, v + Math.random() * 0.05)));
    }
  }
}
```

### 配置常量
```javascript
const SENSING_WS_URL = 'ws://{host}/ws/sensing';  // 动态从页面 origin 派生
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
const MAX_RECONNECT_ATTEMPTS = 20;
const SIM_FALLBACK_AFTER_ATTEMPTS = 5;
const SIMULATION_INTERVAL = 500;  // ms
```

---

## 关键代码路径与文件引用

### 核心实现
- **文件**: `/home/sansha/Github/RuView/ui/services/sensing.service.js`
- **类**: `SensingService`
- **单例导出**: `sensingService`

### 关键方法行号
| 方法 | 行号 | 说明 |
|------|------|------|
| `constructor()` | 24-48 | 初始化状态 |
| `start()` | 52-55 | 启动服务 |
| `stop()` | 57-65 | 停止服务 |
| `onData()` | 67-73 | 订阅数据 |
| `onStateChange()` | 75-80 | 订阅状态变化 |
| `getRssiHistory()` | 82-85 | 获取 RSSI 历史 |
| `getPerNodeRssiHistory()` | 87-90 | 获取每节点历史 |
| `_connect()` | 109-155 | 建立 WebSocket |
| `_scheduleReconnect()` | 157-181 | 调度重连 |
| `_fallbackToSimulation()` | 185-195 | 切换到模拟模式 |
| `_stopSimulation()` | 197-202 | 停止模拟 |
| `_generateSimulatedData()` | 204-270 | 生成模拟数据 |
| `_detectServerSource()` | 278-291 | 检测服务器数据源 |
| `_applyServerSource()` | 296-306 | 应用数据源标签 |
| `_handleData()` | 315-357 | 处理接收数据 |
| `_setState()` | 361-367 | 设置连接状态 |
| `_setDataSource()` | 374-382 | 设置数据源标签 |
| `_clearTimers()` | 384-390 | 清理定时器 |

### 调用方
- `SensingTab.js` - 感知数据可视化标签
- `signal-viz.js` - 信号可视化组件
- `dashboard-hud.js` - HUD 信号显示

---

## 依赖与外部交互

### 外部依赖
- **无直接服务依赖** - 独立 WebSocket 实现

### 浏览器 API
- `WebSocket` - WebSocket 连接
- `fetch()` - 检测服务器数据源
- `setTimeout/setInterval/clearTimeout/clearInterval` - 定时器
- `console.info/warn/error` - 日志输出

### 后端交互
| 类型 | 端点 | 说明 |
|------|------|------|
| WebSocket | `/ws/sensing` | 实时感知数据流 |
| HTTP | `/api/v1/status` | 服务器状态检测 |

### 数据交互
| 方向 | 格式 | 说明 |
|------|------|------|
| 输入 | WebSocket JSON | 感知数据帧 |
| 输出 | Standardized Object | 统一格式的感知数据 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. WebSocket URL 硬编码派生逻辑
**风险**: URL 派生依赖 `window.location`，在 SSR 或非浏览器环境会失败
```javascript
// 行 14-16
const _wsProto = (typeof window !== 'undefined' && window.location.protocol === 'https:') ? 'wss:' : 'ws:';
const _wsHost  = (typeof window !== 'undefined' && window.location.host) ? window.location.host : 'localhost:3000';
const SENSING_WS_URL = `${_wsProto}//${_wsHost}/ws/sensing`;
```
**影响**: Node.js 环境或测试环境可能无法正确连接
**建议**: 支持配置覆盖，提供环境变量注入

#### 2. 模拟数据与真实数据格式可能不一致
**风险**: `_generateSimulatedData` 生成的数据格式可能与真实后端不完全一致
```javascript
// 行 232-269 模拟数据格式
// 真实后端可能包含额外字段
```
**影响**: 依赖特定字段的组件可能在模拟模式下出错
**建议**: 与后端团队对齐数据 schema，添加版本标记

#### 3. 服务器数据源检测竞态条件
**风险**: `_detectServerSource` 是异步的，可能在第一帧数据到达后才完成
```javascript
// 行 278-291
async _detectServerSource() {
  try {
    const resp = await fetch('/api/v1/status');
    // ...
  } catch {
    this._setDataSource('live');  // 默认假设 live
  }
}
```
**影响**: 前几帧数据可能显示错误的数据源标签
**建议**: 初始状态设为 'detecting'，检测完成后再更新

#### 4. 无连接保活机制
**风险**: 长时间无数据时无法检测连接是否仍活跃
```javascript
// 当前实现无心跳或 ping/pong
```
**影响**: "僵尸连接" 可能持续存在而不被检测
**建议**: 添加客户端心跳或超时检测

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| WebSocket 构造失败 | 立即切换到模拟 | ✅ 合理 |
| 服务器返回无效 JSON | 警告，丢弃消息 | ✅ 合理 |
| 20 次重连都失败 | 永久模拟模式 | ⚠️ 应提供手动重试 |
| 页面切到后台 | 连接保持 | ✅ 合理 |
| 网络从 WiFi 切到 4G | 触发重连 | ✅ 合理 |
| 服务器 source 字段变化 | 实时更新标签 | ✅ 合理 |
| 订阅者抛出异常 | 中断其他订阅者 | ❌ 应隔离异常 |

### 改进建议

#### 1. 支持配置化 URL
```javascript
class SensingService {
  constructor(options = {}) {
    // ... 现有代码 ...
    this._wsUrl = options.wsUrl || this._deriveDefaultUrl();
    this._statusEndpoint = options.statusEndpoint || '/api/v1/status';
  }
  
  _deriveDefaultUrl() {
    if (typeof window === 'undefined') {
      return 'ws://localhost:3000/ws/sensing';
    }
    const proto = window.location.protocol === 'https:' ? 'wss:' : 'ws:';
    return `${proto}//${window.location.host}/ws/sensing`;
  }
}
```

#### 2. 添加连接保活机制
```javascript
constructor() {
  // ... 现有代码 ...
  this._heartbeatInterval = null;
  this._heartbeatTimeout = 30000;  // 30s
  this._lastPong = 0;
}

_connect() {
  // ... 现有代码 ...
  
  this._ws.onopen = () => {
    // ... 现有代码 ...
    this._startHeartbeat();
  };
  
  this._ws.onmessage = (evt) => {
    // ... 现有代码 ...
    if (data.type === 'pong') {
      this._lastPong = Date.now();
    }
  };
}

_startHeartbeat() {
  this._heartbeatInterval = setInterval(() => {
    if (this._ws?.readyState === WebSocket.OPEN) {
      // 检查上次 pong 时间
      if (Date.now() - this._lastPong > this._heartbeatTimeout * 2) {
        console.warn('[Sensing] Heartbeat timeout, reconnecting');
        this._ws.close();
        return;
      }
      
      this._ws.send(JSON.stringify({ type: 'ping', timestamp: Date.now() }));
    }
  }, this._heartbeatTimeout);
}
```

#### 3. 添加手动重试机制
```javascript
// 在模拟模式下提供手动重试按钮支持
attemptReconnect() {
  if (this._state !== 'simulated') {
    console.warn('[Sensing] Not in simulated mode');
    return false;
  }
  
  console.info('[Sensing] Manual reconnect attempt');
  this._reconnectAttempt = 0;  // 重置计数
  this._stopSimulation();
  this._connect();
  return true;
}

get canAttemptReconnect() {
  return this._state === 'simulated';
}
```

#### 4. 隔离订阅者异常
```javascript
_handleData(data) {
  this._lastMessage = data;
  
  // ... 数据源检测和 RSSI 历史更新 ...
  
  // 通知所有订阅者，异常隔离
  for (const cb of this._listeners) {
    try {
      cb(data);
    } catch (e) {
      console.error('[Sensing] Listener error:', e);
      // 继续通知其他订阅者
    }
  }
}
```

#### 5. 添加数据 Schema 验证
```javascript
_validateSensingData(data) {
  const requiredFields = ['type', 'timestamp', 'features'];
  for (const field of requiredFields) {
    if (!(field in data)) {
      console.warn(`[Sensing] Missing required field: ${field}`);
      return false;
    }
  }
  
  if (data.features && typeof data.features.mean_rssi !== 'number') {
    console.warn('[Sensing] Invalid mean_rssi');
    return false;
  }
  
  return true;
}

_handleData(data) {
  if (!this._validateSensingData(data)) {
    return;
  }
  
  // ... 现有处理逻辑 ...
}
```

#### 6. 支持数据压缩
```javascript
// 如果后端支持，请求压缩数据
_connect() {
  // ... 现有代码 ...
  
  // 在 URL 中添加压缩参数
  const compressedUrl = `${this._wsUrl}?compression=permessage-deflate`;
  this._ws = new WebSocket(compressedUrl);
  
  // ...
}
```

### 测试覆盖
- **单元测试**: 无直接测试
- **建议测试**: 
  - 重连逻辑
  - 模拟数据生成
  - 数据源检测
  - 状态转换
  - RSSI 历史管理

### 性能考虑
- **重连频率**: 指数退避避免服务器压力
- **模拟数据生成**: 每 500ms 生成，20×20 网格 = 400 次计算
- **RSSI 历史**: 固定 60 条，内存占用可控
- **订阅者数量**: Set 遍历，订阅者过多可能影响延迟
