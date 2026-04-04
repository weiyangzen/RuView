# UI Services 深度研究文档

**研究范围**: `ui/services/` 目录及其依赖上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 架构定位

`ui/services/` 是 WiFi DensePose 前端应用的核心服务层，负责：
- **后端通信**: HTTP REST API 调用与 WebSocket 实时数据流
- **状态管理**: 连接状态、健康监控、数据订阅/发布模式
- **数据转换**: 原始 CSI/RSSI 数据到可视化格式的转换
- **降级策略**: 后端不可用时自动切换到模拟数据模式

### 1.2 业务场景

| 场景 | 描述 | 涉及服务 |
|------|------|----------|
| 实时姿态检测 | 从 WebSocket 接收人体关键点数据并渲染 | `pose.service.js`, `websocket.service.js` |
| WiFi 信号感知 | ESP32 硬件 CSI 数据采集与可视化 | `sensing.service.js` |
| 系统健康监控 | 后端服务健康检查与状态展示 | `health.service.js` |
| 模型管理 | AI 模型加载/卸载、LoRA 配置 | `model.service.js` |
| 训练流程 | 训练任务生命周期管理与进度流 | `training.service.js` |
| 流控制 | 广播、客户端管理、流指标 | `stream.service.js` |

### 1.3 目录结构

```
ui/services/
├── api.service.js           # HTTP API 基础服务 (150 lines)
├── websocket.service.js     # WebSocket 连接管理 (610 lines)
├── websocket-client.js      # Three.js 可视化专用 WS 客户端 (258 lines)
├── pose.service.js          # 姿态检测业务服务 (750 lines)
├── sensing.service.js       # WiFi 感知数据服务 (394 lines)
├── health.service.js        # 系统健康监控 (139 lines)
├── model.service.js         # AI 模型生命周期管理 (152 lines)
├── training.service.js      # 训练流程管理 (211 lines)
├── stream.service.js        # 流控制服务 (59 lines)
└── data-processor.js        # 数据转换与演示模式 (380 lines)
```

---

## 2. 功能点目的

### 2.1 api.service.js - HTTP API 基础层

**核心功能**:
- 统一 HTTP 请求封装 (GET/POST/PUT/DELETE)
- 请求/响应拦截器机制
- JWT Token 认证管理
- 后端可用性自动检测与 URL 切换

**关键设计**:
```javascript
// 后端检测与自动切换
async request(url, options = {}) {
  let finalUrl = processed.url;
  if (processed.url.startsWith(API_CONFIG.BASE_URL)) {
    const baseUrl = await backendDetector.getBaseUrl();
    finalUrl = processed.url.replace(API_CONFIG.BASE_URL, baseUrl);
  }
  // ...
}
```

### 2.2 websocket.service.js - WebSocket 连接管理

**核心功能**:
- 多连接管理 (Map 存储)
- 指数退避重连策略 (1s, 2s, 4s, 8s, 16s, 30s)
- 心跳保活机制 (30s 间隔)
- 连接状态订阅/通知

**重连策略配置**:
```javascript
config = {
  heartbeatInterval: 30000,      // 30秒心跳
  connectionTimeout: 10000,      // 10秒连接超时
  maxReconnectAttempts: 10,      // 最大重连10次
  reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000]
}
```

### 2.3 pose.service.js - 姿态检测核心业务

**核心功能**:
- 姿态数据 REST API 调用
- WebSocket 实时流管理
- 数据验证与性能指标追踪
- 模型推理模式切换 (动态置信度阈值)

**双模式置信度阈值**:
```javascript
config = {
  confidenceThreshold: 0.3,              // 默认模式
  confidenceThresholdModelInference: 0.15  // 模型推理模式 (更低阈值)
}
```

**消息类型处理**:
- `pose_data`: 姿态数据更新
- `historical_data`: 历史数据
- `zone_statistics`: 区域统计
- `system_event`: 系统事件
- `pong`: 心跳响应

### 2.4 sensing.service.js - WiFi 感知数据服务

**核心功能**:
- ESP32 硬件数据 WebSocket 连接
- 智能降级策略 (5次重连失败后切换模拟)
- 数据源状态追踪 (live/server-simulated/reconnecting/simulated)
- RSSI 历史数据环形缓冲区

**数据源状态机**:
```
disconnected → connecting → connected (live/server-simulated)
                    ↓
            reconnecting (重连中，不发射数据)
                    ↓
            simulated (最大重连次数耗尽，客户端模拟)
```

**模拟数据生成**:
- 信号场网格 (20x20)
- 人体位置高斯分布模拟
- 呼吸/运动频带功率计算
- 分类结果 (absent/present_still/active)

### 2.5 health.service.js - 系统健康监控

**核心功能**:
- 健康检查端点轮询 (/health/health, /health/ready, /health/live)
- 订阅模式健康状态推送
- 组件级健康状态查询
- 感知模式自动降级 (DensePose API 不可用时)

### 2.6 model.service.js - AI 模型管理

**核心功能**:
- 模型列表/详情查询
- 模型加载/卸载
- LoRA 配置文件激活
- 事件发射器模式 (model-loaded, model-unloaded, lora-activated)

**API 端点**:
- `GET /api/v1/models` - 列表
- `POST /api/v1/models/load` - 加载
- `POST /api/v1/models/unload` - 卸载
- `POST /api/v1/models/lora/activate` - LoRA 激活

### 2.7 training.service.js - 训练流程管理

**核心功能**:
- 训练任务启停控制
- 预训练与 LoRA 微调
- CSI 录制管理 (开始/停止/列表/删除)
- 训练进度 WebSocket 流

**进度流端点**: `ws://host/ws/train/progress`

### 2.8 stream.service.js - 流控制服务

**核心功能**:
- 流状态查询
- 客户端管理 (列表/断开)
- 广播消息发送
- 流指标获取

### 2.9 data-processor.js - 数据转换与演示

**核心功能**:
- WebSocket 消息到可视化格式的转换
- COCO 17 关键点格式归一化
- 演示模式 (10种预设姿态循环插值)
- 置信度热力图生成

**演示姿态序列**:
```javascript
[standing, walkLeft, standing, walkRight, armsUp, 
 standing, sitting, standing, waving, standing]
```

### 2.10 websocket-client.js - Three.js 专用客户端

**定位**: 可视化场景专用的轻量级 WebSocket 客户端

**特性**:
- 独立连接状态管理
- 实时数据/模拟数据自动检测
- 延迟计算与指标追踪
- 15次重连限制

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 服务初始化流程 (app.js)

```
1. 创建 ApiService 实例 (单例)
2. 检测后端可用性 (backendDetector)
   ├─ 可用: 连接真实后端
   └─ 不可用: 启动 Mock Server
3. 启动 HealthService 监控
4. 启动 SensingService WebSocket
5. 初始化各 Tab 组件
```

#### 3.1.2 WebSocket 连接建立流程

```javascript
// websocket.service.js
async connect(endpoint, params, handlers) {
  // 1. 检查是否使用 Mock Server
  const useMock = await backendDetector.shouldUseMockServer();
  
  // 2. 构建 URL
  const url = buildWsUrl(endpoint, params);
  
  // 3. 检查现有连接
  if (this.connections.has(url)) return existingId;
  
  // 4. 创建连接数据结构
  const connectionId = this.generateId();
  const connectionData = { id, ws: null, url, handlers, status: 'connecting', ... };
  
  // 5. 创建 WebSocket (带超时)
  const ws = await this.createWebSocketWithTimeout(url);
  
  // 6. 设置事件处理器
  this.setupEventHandlers(url, ws, handlers);
  
  // 7. 启动心跳
  this.startHeartbeat(url);
  
  return connectionId;
}
```

#### 3.1.3 感知数据流处理流程

```
SensingService._handleData(data)
    │
    ├─ 1. 缓存最后消息: this._lastMessage = data
    ├─ 2. 检测数据源变化: _applyServerSource(data.source)
    ├─ 3. 更新 RSSI 历史: _rssiHistory.push(data.features.mean_rssi)
    ├─ 4. 更新节点 RSSI: _perNodeRssiHistory[node_id].push(...)
    └─ 5. 通知所有监听器: _listeners.forEach(cb => cb(data))
```

#### 3.1.4 姿态数据格式转换流程

```javascript
// pose.service.js: convertZoneDataToRestFormat
zoneData (WebSocket格式) → REST API格式

输入: {
  pose: { persons: [...] },
  metadata: { frame_id, processing_time_ms },
  confidence, activity
}

输出: {
  timestamp,
  frame_id,
  persons: [过滤后的人员列表],
  zone_summary: { zoneId: count },
  processing_time_ms,
  pose_source,
  metadata: { mock_data, source, zone_id, ... }
}
```

### 3.2 数据结构

#### 3.2.1 COCO 17 关键点格式

```javascript
// data-processor.js
keypoint = {
  x: number,        // 归一化 [0, 1]
  y: number,        // 归一化 [0, 1]
  confidence: number // [0, 1]
}

// 关键点索引
0: nose
1-2: left_eye, right_eye
3-4: left_ear, right_ear
5-6: left_shoulder, right_shoulder
7-8: left_elbow, right_elbow
9-10: left_wrist, right_wrist
11-12: left_hip, right_hip
13-14: left_knee, right_knee
15-16: left_ankle, right_ankle
```

#### 3.2.2 感知数据帧格式

```javascript
// sensing.service.js
SensingFrame = {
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
    motion_level: 'absent' | 'present_still' | 'active',
    presence: boolean,
    confidence: number
  },
  signal_field: {
    grid_size: [number, number, number],
    values: number[]  // 归一化 [0, 1]
  }
}
```

#### 3.2.3 连接状态枚举

```javascript
// 连接状态
connectionState = 'disconnected' | 'connecting' | 'connected' | 'reconnecting' | 'error' | 'failed' | 'closed'

// 数据源标签 (sensing.service.js)
dataSource = 'live'              // 真实 ESP32 硬件
           | 'server-simulated'  // 服务器模拟 (无硬件)
           | 'reconnecting'      // 重连中
           | 'simulated'         // 客户端模拟 (服务器不可达)
```

### 3.3 协议与命令

#### 3.3.1 WebSocket 消息协议

**客户端 → 服务器**:
```javascript
{ type: 'ping', timestamp: number, connectionId: string }
{ type: 'get_status', timestamp: number }
{ type: 'update_config', payload: object }
```

**服务器 → 客户端**:
```javascript
{ type: 'pong', timestamp: number }
{ type: 'connection_established', payload: object }
{ type: 'pose_data', data: object, zone_id: string, timestamp: string }
{ type: 'error', payload: object }
{ type: 'historical_data', data: object }
{ type: 'zone_statistics', data: object }
{ type: 'system_event', data: object }
```

#### 3.3.2 REST API 端点

```javascript
// API_CONFIG.ENDPOINTS
{
  HEALTH: {
    SYSTEM: '/health/health',
    READY: '/health/ready',
    LIVE: '/health/live',
    METRICS: '/health/metrics',
    VERSION: '/health/version'
  },
  POSE: {
    CURRENT: '/api/v1/pose/current',
    ANALYZE: '/api/v1/pose/analyze',
    ZONE_OCCUPANCY: '/api/v1/pose/zones/{zone_id}/occupancy',
    ZONES_SUMMARY: '/api/v1/pose/zones/summary',
    HISTORICAL: '/api/v1/pose/historical',
    ACTIVITIES: '/api/v1/pose/activities',
    CALIBRATE: '/api/v1/pose/calibrate',
    CALIBRATION_STATUS: '/api/v1/pose/calibration/status',
    STATS: '/api/v1/pose/stats'
  },
  STREAM: {
    STATUS: '/api/v1/stream/status',
    START: '/api/v1/stream/start',
    STOP: '/api/v1/stream/stop',
    CLIENTS: '/api/v1/stream/clients',
    DISCONNECT_CLIENT: '/api/v1/stream/clients/{client_id}',
    BROADCAST: '/api/v1/stream/broadcast',
    METRICS: '/api/v1/stream/metrics',
    WS_POSE: '/api/v1/stream/pose',
    WS_EVENTS: '/api/v1/stream/events'
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 服务层调用关系

```
┌─────────────────────────────────────────────────────────────────┐
│                         UI Components                            │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐  │
│  │ DashboardTab│ │ LiveDemoTab │ │  SensingTab │ │ModelPanel │  │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ └─────┬─────┘  │
└─────────┼───────────────┼───────────────┼──────────────┼────────┘
          │               │               │              │
          ▼               ▼               ▼              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Services Layer                           │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐  │
│  │pose.service │ │health.service│ │sensing.svc │ │model.svc  │  │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ └─────┬─────┘  │
│         │               │               │              │        │
│         └───────────────┴───────┬───────┴──────────────┘        │
│                                 ▼                                │
│                    ┌─────────────────────┐                       │
│                    │   api.service.js    │                       │
│                    │  (HTTP 请求基础层)   │                       │
│                    └──────────┬──────────┘                       │
│                               │                                  │
│                    ┌──────────┴──────────┐                       │
│                    ▼                     ▼                       │
│         ┌─────────────────┐  ┌─────────────────────┐             │
│         │websocket.service│  │ websocket-client.js │             │
│         │   (连接管理)     │  │  (Three.js 专用)    │             │
│         └─────────────────┘  └─────────────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 关键文件引用矩阵

| 调用方 | 被调用服务 | 用途 |
|--------|-----------|------|
| `app.js` | api.service, ws.service, health.service, sensing.service | 应用初始化与服务启动 |
| `DashboardTab.js` | health.service, pose.service, sensing.service | 仪表板状态监控 |
| `SensingTab.js` | sensing.service | 3D 感知可视化 |
| `LiveDemoTab.js` | pose.service, stream.service, ws.service, sensing.service | 实时演示 |
| `ModelPanel.js` | model.service | 模型管理 UI |
| `TrainingPanel.js` | training.service | 训练控制面板 |
| `PoseDetectionCanvas.js` | pose.service | 姿态检测画布 |
| `SettingsPanel.js` | pose.service, ws.service | 设置面板 |
| `viz.html` | WebSocketClient, DataProcessor | Three.js 可视化场景 |

### 4.3 核心配置依赖

```
ui/services/*.js
    ├── import from '../config/api.config.js'
    │       ├── API_CONFIG (端点、头部、限流、WS配置)
    │       ├── buildApiUrl() (URL 构建)
    │       └── buildWsUrl() (WebSocket URL 构建)
    │
    └── import from '../utils/backend-detector.js'
            ├── BackendDetector.checkBackendAvailability()
            ├── shouldUseMockServer()
            └── getBaseUrl()
```

### 4.4 测试覆盖

**测试文件**: `ui/tests/test-runner.js`

**测试类别**:
- `apiConfig`: API 配置测试 (4 项)
- `apiService`: API 服务测试 (4 项)
- `websocketService`: WebSocket 服务测试 (3 项)
- `poseService`: 姿态服务测试 (3 项)
- `healthService`: 健康服务测试 (3 项)
- `uiComponent`: UI 组件测试 (5 项)
- `integration`: 集成测试 (3 项)

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 名称 | 用途 |
|----------|------|------|
| Browser API | WebSocket | 实时双向通信 |
| Browser API | fetch | HTTP 请求 |
| Browser API | performance.now() | 高精度计时 |
| Browser API | ResizeObserver | 响应式布局 |
| CDN | three.js (r128) | 3D 可视化 (SensingTab) |
| Mobile | axios | React Native HTTP 客户端 |

### 5.2 后端服务依赖

| 服务 | 协议 | 端点 | 用途 |
|------|------|------|------|
| DensePose API | HTTP | :8000 | 姿态检测、模型管理 |
| DensePose API | WebSocket | :8000/ws/pose | 实时姿态流 |
| Sensing Server | WebSocket | :3000/ws/sensing | ESP32 CSI 数据 |
| Training API | HTTP | :8000/api/v1/train | 训练任务管理 |
| Training API | WebSocket | :8000/ws/train/progress | 训练进度 |

### 5.3 移动端服务层

`ui/mobile/src/services/` 提供 React Native 兼容实现:

| 文件 | 对应桌面版 | 差异 |
|------|-----------|------|
| `api.service.ts` | `api.service.js` | 使用 axios 替代 fetch |
| `ws.service.ts` | `websocket.service.js` | 集成 Zustand 状态管理 |
| `simulation.service.ts` | `sensing.service.js` 模拟部分 | 提取为独立服务 |
| `rssi.service.ts` | - | 移动端 WiFi 扫描原生能力 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 连接状态竞争条件

**风险**: `websocket.service.js` 中 `createWebSocketWithTimeout` 使用 Promise 包装 WebSocket，但 `setupEventHandlers` 会替换原始 `onopen` 处理器，导致竞态条件。

**代码位置**: `websocket.service.js:81-114`

**缓解措施**: 手动检查 `ws.readyState === WebSocket.OPEN` 并触发 onOpen 回调。

#### 6.1.2 内存泄漏风险

**风险点**:
1. `pose.service.js` 中 `poseSubscribers` 和 `eventSubscribers` 数组在组件卸载时可能未正确清理
2. `sensing.service.js` 中 `_listeners` Set 可能累积无效回调

**建议**: 所有订阅方法返回的 unsubscribe 函数必须被调用。

#### 6.1.3 模拟数据状态混淆

**风险**: `sensing.service.js` 中 `_dataSource` 有 4 种状态，但 `_simulated` 标记仅在客户端模拟时设置，服务器模拟时依赖 `source` 字段，容易混淆。

### 6.2 边界情况

#### 6.2.1 后端检测超时

**场景**: `backend-detector.js` 中健康检查使用 3 秒超时，在网络波动时可能误判。

**边界**: `checkInterval = 30000` 意味着误判后 30 秒内不会重新检测。

#### 6.2.2 WebSocket 重连风暴

**场景**: 网络中断时，多个服务同时重连可能导致服务器压力。

**当前限制**: 
- `websocket.service.js`: maxReconnectAttempts = 10
- `sensing.service.js`: MAX_RECONNECT_ATTEMPTS = 20
- `websocket-client.js`: maxReconnectAttempts = 15

#### 6.2.3 姿态数据格式兼容

**场景**: `pose.service.js` 同时处理两种数据格式:
- 旧格式: `message.payload`
- 新格式: `message.data`

**代码**: `const actualData = payload || messageData;`

### 6.3 改进建议

#### 6.3.1 统一连接管理

**现状**: 存在两个 WebSocket 服务 (`websocket.service.js` 和 `websocket-client.js`) 功能重叠。

**建议**: 合并为统一服务，通过配置区分通用连接和 Three.js 专用连接。

#### 6.3.2 状态管理迁移

**现状**: 各服务维护独立状态，跨组件同步困难。

**建议**: 考虑引入 Zustand (已在 mobile 中使用) 或 Redux 统一状态管理。

#### 6.3.3 类型安全

**现状**: JavaScript 实现缺乏类型检查，mobile 版本使用 TypeScript 但类型定义分散。

**建议**: 
1. 为核心数据结构 (SensingFrame, PoseData) 创建共享类型定义
2. 逐步迁移到 TypeScript

#### 6.3.4 错误处理增强

**现状**: 部分错误仅通过 `console.error` 输出，用户无感知。

**建议**: 建立统一的错误通知机制，区分技术错误和用户可操作的错误。

#### 6.3.5 性能优化

**建议**:
1. `data-processor.js` 中 `generateConfidenceHeatmap` 使用双重循环，可考虑 Web Worker  offload
2. `sensing.service.js` 中 RSSI 历史使用数组 `shift()`，可改为环形缓冲区
3. 姿态数据验证 (`validatePoseData`) 每次消息都执行，可添加采样率控制

#### 6.3.6 测试覆盖

**现状**: 测试主要集中在配置和方法存在性验证，缺乏端到端测试。

**建议**:
1. 添加 WebSocket  Mock 测试
2. 添加服务集成测试
3. 添加降级策略测试

---

## 7. 附录

### 7.1 文件大小统计

| 文件 | 行数 | 功能复杂度 |
|------|------|-----------|
| pose.service.js | 750 | 高 |
| websocket.service.js | 610 | 高 |
| data-processor.js | 380 | 中 |
| sensing.service.js | 394 | 高 |
| websocket-client.js | 258 | 中 |
| training.service.js | 211 | 中 |
| model.service.js | 152 | 中 |
| health.service.js | 139 | 低 |
| api.service.js | 150 | 中 |
| stream.service.js | 59 | 低 |

### 7.2 关键常量汇总

```javascript
// 重连策略
MAX_RECONNECT_ATTEMPTS = 10 / 15 / 20  // 依服务而异
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000, 30000]
SIM_FALLBACK_AFTER_ATTEMPTS = 5

// 心跳配置
heartbeatInterval = 30000  // 30s
heartbeatFrequency = 25000 // 25s

// 数据阈值
confidenceThreshold = 0.3
confidenceThresholdModelInference = 0.15
maxPersons = 10

// 模拟配置
SIMULATION_INTERVAL = 500  // ms
demoPoseCycleTime = 4      // seconds
```

---

*文档结束*
