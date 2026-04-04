# ui/services 目录深度研究文档

> 研究范围：`/home/sansha/Github/RuView/ui/services` 及其相关依赖
> 研究日期：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 整体定位

`ui/services` 是 WiFi-DensePose 项目前端的核心服务层，负责与后端 API 和 WebSocket 服务进行通信，管理数据流和状态，为 UI 组件提供统一的数据接口。

### 1.2 架构分层

```
┌─────────────────────────────────────────────────────────────┐
│                     UI Components                            │
│  (DashboardTab, SensingTab, LiveDemoTab, TrainingPanel...)   │
└──────────────────────────┬──────────────────────────────────┘
                           │ uses
┌──────────────────────────▼──────────────────────────────────┐
│                      Services Layer                          │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐ │
│  │ api.service  │ │ws.service    │ │sensing.service       │ │
│  │ (HTTP REST)  │ │(WebSocket)   │ │(Sensing WS)          │ │
│  └──────────────┘ └──────────────┘ └──────────────────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐ │
│  │pose.service  │ │health.service│ │stream/training/model │ │
│  │(Pose Stream) │ │(Health Check)│ │(Domain Specific)     │ │
│  └──────────────┘ └──────────────┘ └──────────────────────┘ │
└──────────────────────────┬──────────────────────────────────┘
                           │ communicates
┌──────────────────────────▼──────────────────────────────────┐
│                      Backend Layer                           │
│         (Rust/Python Sensing Server :8000/:3000)             │
│              ESP32 Hardware / Simulated Data                 │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

| 服务 | 主要职责 | 通信协议 |
|------|----------|----------|
| `api.service` | HTTP REST API 请求封装、认证、拦截器 | HTTP/JSON |
| `websocket.service` | WebSocket 连接管理、心跳、重连 | WebSocket |
| `websocket-client` | 可视化专用的 WebSocket 客户端 | WebSocket |
| `sensing.service` | WiFi 感知数据流管理、数据源检测 | WebSocket |
| `pose.service` | 姿态估计数据流、性能监控 | WebSocket + HTTP |
| `health.service` | 系统健康检查、状态监控 | HTTP |
| `stream.service` | 流控制管理（启动/停止/广播） | HTTP |
| `training.service` | 训练生命周期、进度流、录制管理 | HTTP + WebSocket |
| `model.service` | 模型加载、LoRA 配置管理 | HTTP |
| `data-processor` | 数据转换、演示模式、3D 渲染准备 | 纯客户端处理 |

---

## 2. 功能点目的

### 2.1 api.service.js - HTTP 通信基础

**目的**：提供统一的 HTTP API 调用接口，处理认证、拦截器和错误处理。

**关键功能**：
- 请求/响应拦截器机制（类似 Axios 的 interceptor 模式）
- 自动后端检测（real backend vs mock server）
- Bearer Token 认证支持
- RESTful 方法封装（GET/POST/PUT/DELETE）

**代码路径**：
```javascript
// ui/services/api.service.js:68-108
async request(url, options = {}) {
  // Process request through interceptors
  const processed = await this.processRequest(url, options);
  // Determine the correct base URL (real backend vs mock)
  let finalUrl = processed.url;
  if (processed.url.startsWith(API_CONFIG.BASE_URL)) {
    const baseUrl = await backendDetector.getBaseUrl();
    finalUrl = processed.url.replace(API_CONFIG.BASE_URL, baseUrl);
  }
  // Make the request...
}
```

### 2.2 websocket.service.js - WebSocket 连接管理

**目的**：提供可靠的 WebSocket 连接管理，支持自动重连、心跳检测和多连接管理。

**关键功能**：
- 多连接管理（Map 存储，URL 为 key）
- 指数退避重连策略（delays: 1s, 2s, 4s, 8s, 16s, 30s）
- 心跳机制（30s 间隔 ping/pong）
- 连接状态监控和统计

**重连策略**：
```javascript
// ui/services/websocket.service.js:18-19
reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000], // Exponential backoff
maxReconnectAttempts: 10,
```

### 2.3 sensing.service.js - WiFi 感知数据流

**目的**：管理 ESP32 硬件或模拟数据的实时感知数据流，提供数据源状态检测。

**关键功能**：
- 多数据源支持：`live` (ESP32硬件) / `server-simulated` / `simulated` (客户端回退)
- 智能重连：5 次失败后切换到模拟模式
- RSSI 历史记录（Ring Buffer，最大 60 条）
- 每节点 RSSI 追踪

**数据源状态机**：
```
disconnected → connecting → connected → (live/server-simulated)
                    ↓
              reconnecting (max 20 attempts)
                    ↓
              simulated (fallback after 5 failed attempts)
```

**关键代码**：
```javascript
// ui/services/sensing.service.js:17-21
const SIM_FALLBACK_AFTER_ATTEMPTS = 5;  // 短暂中断不立即切换到模拟模式
const MAX_RECONNECT_ATTEMPTS = 20;
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000];
```

### 2.4 pose.service.js - 姿态估计服务

**目的**：管理姿态估计数据流，支持模型推理模式，提供性能监控和验证。

**关键功能**：
- 双模式置信度阈值：
  - 普通模式：`confidenceThreshold: 0.3`
  - 模型推理模式：`confidenceThresholdModelInference: 0.15`
- 消息验证（结构、人员数量、置信度范围）
- 性能指标追踪（消息数、错误数、延迟、丢帧）
- Zone 数据格式转换（WebSocket → REST API 格式）

**消息类型处理**：
```javascript
// ui/services/pose.service.js:297-367
switch (type) {
  case 'connection_established': ...
  case 'pose_data': ...           // 主要数据类型
  case 'historical_data': ...
  case 'zone_statistics': ...
  case 'system_event': ...
  case 'pong': ...                // 心跳响应
}
```

### 2.5 data-processor.js - 数据转换与演示

**目的**：将 API 数据转换为 Three.js 可视化格式，提供演示模式。

**关键功能**：
- COCO 17 关键点格式归一化
- 演示姿势插值（smoothstep 算法）
- 置信度热图生成
- 6 种预定义演示姿势（站立、行走、举手、坐下、挥手）

**演示姿势循环**：
```javascript
// ui/services/data-processor.js:340
return [standing, walkLeft, standing, walkRight, armsUp, standing, sitting, standing, waving, standing];
```

### 2.6 health.service.js - 系统健康监控

**目的**：监控系统健康状态，提供订阅机制通知 UI 更新。

**关键功能**：
- 健康检查端点：system, ready, live, metrics, version
- 周期性健康监控（默认 30s）
- 发布-订阅模式的健康状态通知
- 组件级状态查询

### 2.7 training.service.js - 训练生命周期

**目的**：管理模型训练全流程，包括预训练、LoRA 训练和 CSI 录制。

**关键功能**：
- 训练控制：start/stop/pretrain/lora
- 录制管理：list/start/stop/delete recordings
- 进度流 WebSocket 连接 (`/ws/train/progress`)
- 事件驱动架构（training-started, progress, etc.）

### 2.8 model.service.js - 模型管理

**目的**：管理 AI 模型加载、LoRA 配置和生命周期。

**关键功能**：
- 模型 CRUD：list/get/load/unload/delete
- LoRA 配置：activate/get profiles
- 活动模型追踪
- 带时间戳的日志记录

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 WebSocket 连接建立流程

```
1. connect(endpoint, params, handlers)
   ↓
2. backendDetector.shouldUseMockServer()  [检测后端可用性]
   ↓
3. buildWsUrl(endpoint, params)           [构建 WebSocket URL]
   ↓
4. createWebSocketWithTimeout(url)        [带超时的连接创建]
   ↓
5. setupEventHandlers(url, ws, handlers)  [设置事件处理器]
   ↓
6. startHeartbeat(url)                    [启动心跳]
```

#### 3.1.2 感知数据流处理流程

```
ESP32 Hardware / Server
        ↓
   WebSocket (:8765 or /ws/sensing)
        ↓
 sensing.service._handleData(data)
        ↓
  ├─> 更新 _rssiHistory (Ring Buffer)
  ├─> 更新 _perNodeRssiHistory
  ├─> 检测 data.source 变化
  ↓
 通知所有 _listeners (回调数组)
        ↓
 SensingTab._onSensingData(data)
        ↓
  ├─> splatRenderer.update(data)    [3D 渲染]
  └─> _updateHUD(data)              [UI 更新]
```

#### 3.1.3 姿态数据验证流程

```
pose.service.handlePoseMessage(data)
        ↓
validatePoseMessage(data)           [基础结构验证]
        ↓
validatePoseData(actualData)        [业务逻辑验证]
  ├─> persons 是否为数组
  ├─> persons 数量是否超过 maxPersons (10)
  └─> confidence 是否在 [0,1] 范围
        ↓
convertZoneDataToRestFormat()       [格式转换]
        ↓
notifyPoseSubscribers()             [通知订阅者]
```

### 3.2 数据结构

#### 3.2.1 COCO 17 关键点格式

```javascript
// ui/services/data-processor.js:99-113
_normalizeKeypoints(keypoints) {
  return keypoints.map(kp => {
    if (Array.isArray(kp)) {
      return { x: kp[0], y: kp[1], confidence: kp[2] || 0.5 };
    }
    return {
      x: kp.x !== undefined ? kp.x : 0,
      y: kp.y !== undefined ? kp.y : 0,
      confidence: kp.confidence !== undefined ? kp.confidence : (kp.score || 0.5)
    };
  });
}

// 关键点索引定义（COCO 格式）
const COCO_KEYPOINTS = [
  0: 'nose',           1: 'left_eye',      2: 'right_eye',
  3: 'left_ear',       4: 'right_ear',     5: 'left_shoulder',
  6: 'right_shoulder', 7: 'left_elbow',    8: 'right_elbow',
  9: 'left_wrist',    10: 'right_wrist',  11: 'left_hip',
  12: 'right_hip',    13: 'left_knee',    14: 'right_knee',
  15: 'left_ankle',   16: 'right_ankle'
];
```

#### 3.2.2 SensingFrame 数据结构

```typescript
// ui/mobile/src/types/sensing.ts:59-75
interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: string;           // 'esp32' | 'simulated' | 'live'
  tick?: number;
  nodes: SensingNode[];      // ESP32 节点数据
  features: FeatureSet;      // CSI 特征
  classification: Classification;  // 分类结果
  signal_field: SignalField; // 3D 信号场
  vital_signs?: VitalsData;  // 生命体征
  estimated_persons?: number;
}

interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  spectral_entropy: number;
  dominant_freq_hz?: number;
  change_points?: number;
}
```

#### 3.2.3 连接状态枚举

```javascript
// WebSocket 连接状态
const WS_STATES = {
  disconnected: 'disconnected',
  connecting: 'connecting',
  connected: 'connected',
  error: 'error',
  closed: 'closed',
  reconnecting: 'reconnecting',
  simulated: 'simulated'     // 客户端模拟模式
};

// 数据源状态（sensing.service）
const DATA_SOURCES = {
  live: 'live',                    // ESP32 硬件
  serverSimulated: 'server-simulated',  // 服务器模拟
  reconnecting: 'reconnecting',    // 重连中
  simulated: 'simulated'           // 客户端回退模拟
};
```

### 3.3 协议与命令

#### 3.3.1 WebSocket 消息协议

**客户端 → 服务器**：
```javascript
// 心跳
{ type: 'ping', timestamp: 1234567890, connectionId: 'ws_xxx' }

// 获取状态
{ type: 'get_status', timestamp: 1234567890 }

// 更新配置
{ type: 'update_config', payload: { ... }, timestamp: 'ISO8601' }
```

**服务器 → 客户端**：
```javascript
// 连接确认
{ type: 'connection_established', payload: { client_id: '...', ... } }

// 姿态数据
{ 
  type: 'pose_data',
  zone_id: 'zone_1',
  timestamp: '2026-01-01T00:00:00Z',
  data: {
    pose: { persons: [...] },
    metadata: { frame_id: '...', processing_time_ms: 8 }
  }
}

// 心跳响应
{ type: 'pong', timestamp: 1234567890 }

// 错误
{ type: 'error', payload: { message: '...' } }
```

#### 3.3.2 REST API 端点

```javascript
// ui/config/api.config.js:22-69
ENDPOINTS: {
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
    WS_POSE: '/api/v1/stream/pose',
    WS_EVENTS: '/api/v1/stream/events'
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心服务文件

| 文件 | 行数 | 导出 | 单例实例 |
|------|------|------|----------|
| `ui/services/api.service.js` | 150 | `ApiService` class | `apiService` |
| `ui/services/websocket.service.js` | 610 | `WebSocketService` class | `wsService` |
| `ui/services/websocket-client.js` | 258 | `WebSocketClient` class | 无（实例化使用） |
| `ui/services/sensing.service.js` | 394 | `SensingService` class | `sensingService` |
| `ui/services/pose.service.js` | 750 | `PoseService` class | `poseService` |
| `ui/services/health.service.js` | 139 | `HealthService` class | `healthService` |
| `ui/services/stream.service.js` | 59 | `StreamService` class | `streamService` |
| `ui/services/training.service.js` | 211 | `TrainingService` class | `trainingService` |
| `ui/services/model.service.js` | 152 | `ModelService` class | `modelService` |
| `ui/services/data-processor.js` | 380 | `DataProcessor` class | 无（实例化使用） |

### 4.2 Mobile 端服务文件

| 文件 | 行数 | 技术栈 | 说明 |
|------|------|--------|------|
| `ui/mobile/src/services/api.service.ts` | 92 | TypeScript, Axios | 带重试的 HTTP 客户端 |
| `ui/mobile/src/services/ws.service.ts` | 165 | TypeScript | WebSocket + 模拟数据 |
| `ui/mobile/src/services/simulation.service.ts` | 108 | TypeScript | 模拟数据生成器 |
| `ui/mobile/src/services/rssi.service.ts` | 33 | TypeScript | 平台抽象（Android/iOS/Web） |

### 4.3 配置文件

| 文件 | 内容 |
|------|------|
| `ui/config/api.config.js` | API 端点、URL 构建函数、WS 配置 |
| `ui/utils/backend-detector.js` | 后端可用性检测、Mock 模式切换 |
| `ui/mobile/src/constants/api.ts` | Mobile API 路径常量 |
| `ui/mobile/src/constants/websocket.ts` | WebSocket 配置常量 |
| `ui/mobile/src/constants/simulation.ts` | 模拟数据参数 |

### 4.4 调用方组件

```
ui/app.js                          → apiService, wsService, healthService, sensingService
ui/components/DashboardTab.js      → healthService, poseService, sensingService
ui/components/SensingTab.js        → sensingService
ui/components/LiveDemoTab.js       → poseService, streamService, wsService, sensingService
ui/components/SettingsPanel.js     → poseService, wsService
ui/components/PoseDetectionCanvas.js → poseService
ui/components/ModelPanel.js        → modelService
ui/components/TrainingPanel.js     → trainingService
ui/tests/test-runner.js            → apiService, wsService, poseService, healthService
ui/viz.html                        → WebSocketClient, DataProcessor
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖关系

```
api.service
  └─> backend-detector.js
  └─> api.config.js

websocket.service
  └─> api.config.js (buildWsUrl)
  └─> backend-detector.js

sensing.service
  └─> 无直接依赖（原生 WebSocket）
  └─> 通过 fetch('/api/v1/status') 检测服务器源

pose.service
  └─> api.service
  └─> websocket.service
  └─> api.config.js

health.service
  └─> api.service
  └─> api.config.js

stream.service
  └─> api.service
  └─> api.config.js

training.service
  └─> api.service
  └─> api.config.js (buildWsUrl)

model.service
  └─> api.service

data-processor
  └─> 纯客户端处理，无外部依赖
```

### 5.2 外部后端依赖

| 服务 | 后端地址 | 协议 | 用途 |
|------|----------|------|------|
| Rust Sensing Server | `:8000` / `:3000` | HTTP + WebSocket | CSI 数据处理、姿态估计 |
| DensePose API | `:8000` | HTTP REST | 健康检查、统计信息 |
| ESP32 Hardware | 通过服务器转发 | WebSocket | 原始 CSI 数据 |
| Training Server | `:8000` | HTTP + WS | 模型训练、进度流 |

### 5.3 Mobile 特有依赖

```
ws.service (mobile)
  └─> simulation.service (generateSimulatedData)
  └─> poseStore (Zustand 状态管理)
  └─> constants/websocket, constants/simulation

api.service (mobile)
  └─> axios
  └─> constants/api
  └─> types/api, types/sensing
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 连接状态竞争条件

**风险**：`websocket.service.js:91-102` 中存在连接状态竞争条件。

```javascript
// 问题代码
if (ws.readyState === WebSocket.OPEN) {
  connectionData.status = 'connected';
  // ... 手动触发 onOpen
  if (handlers.onOpen) {
    try { handlers.onOpen(new Event('open')); } catch (e) { ... }
  }
}
```

**影响**：在快速重连场景下可能导致状态不一致。

#### 6.1.2 内存泄漏风险

**风险**：`pose.service.js` 中的订阅者数组在组件卸载时可能未正确清理。

```javascript
// 需要确保 unsubscribe 被调用
const unsubscribe = poseService.subscribeToPoseUpdates(callback);
// 如果组件异常卸载，unsubscribe 可能未被调用
```

#### 6.1.3 模拟数据与真实数据混淆

**风险**：`sensing.service.js` 在重连失败后切换到模拟模式，但 UI 可能未及时感知数据源变化。

**缓解**：通过 `dataSource` getter 和状态回调通知 UI。

### 6.2 边界情况

| 场景 | 处理方式 | 代码位置 |
|------|----------|----------|
| 后端完全不可用 | 切换到 Mock 模式或模拟数据 | `backend-detector.js:48-59` |
| WebSocket 连接超时 | 10s 超时后触发重连 | `websocket.service.js:117-135` |
| 消息解析失败 | 记录错误，继续处理 | `websocket.service.js:175-187` |
| 验证错误过多 | 只保留最近 10 条 | `pose.service.js:455-468` |
| 人员数量超过限制 | 拒绝处理，记录错误 | `pose.service.js:412-414` |
| 浏览器隐身模式 | localStorage 不可用，降级处理 | 需检查 |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一服务接口**
   - 建议所有服务实现统一的 `Service` 接口：
   ```typescript
   interface Service {
     start(): void;
     stop(): void;
     dispose(): void;
     getStatus(): ConnectionStatus;
   }
   ```

2. **状态管理集中化**
   - 当前状态分散在各服务中，建议引入集中式状态管理（如 Zustand、Redux Toolkit）
   - Mobile 端已使用 Zustand，Web 端可考虑统一

3. **错误处理标准化**
   - 建议统一错误类型和错误码：
   ```typescript
   class ServiceError extends Error {
     code: 'CONNECTION_FAILED' | 'TIMEOUT' | 'VALIDATION_ERROR' | ...;
     service: string;
     retryable: boolean;
   }
   ```

#### 6.3.2 性能优化

1. **消息批处理**
   - 高频率姿态数据可考虑批处理或节流（throttle）
   - 当前 `pose.service` 每条消息都触发订阅者回调

2. **WebWorker 卸载**
   - `data-processor.js` 的数据转换可考虑移至 WebWorker
   - 特别是 `generateConfidenceHeatmap` 计算密集型操作

3. **连接池优化**
   - `websocket.service` 当前每个 URL 只维护一个连接
   - 考虑支持连接池以支持多 zone 并发

#### 6.3.3 可观测性

1. **指标收集**
   - 当前只有基础的 messageCount/errorCount
   - 建议增加：
     - 端到端延迟直方图
     - 重连频率统计
     - 数据新鲜度指标

2. **结构化日志**
   - 当前使用 `console.debug/info/warn/error`
   - 建议引入结构化日志库（如 `loglevel` 或 `pino`）

#### 6.3.4 代码质量

1. **类型安全**
   - Web 端服务使用原生 JS，建议迁移到 TypeScript
   - 与 Mobile 端统一类型定义

2. **单元测试覆盖**
   - 当前只有 `test-runner.js` 的基础测试
   - 建议为每个服务添加独立测试套件

3. **文档完善**
   - 为每个公共方法添加 JSDoc
   - 记录事件类型和 payload 结构

### 6.4 技术债务

| 位置 | 问题 | 优先级 |
|------|------|--------|
| `pose.service.js:492` | `console.log` 调试代码未清理 | 低 |
| `websocket.service.js:91-102` | 手动触发 onOpen 的 hack | 中 |
| `sensing.service.js:278-291` | `_detectServerSource` 使用裸 fetch | 中 |
| `data-processor.js:211-341` | 演示姿势硬编码 | 低 |
| `api.service.js:102-106` | 错误处理中静默忽略 'Failed to fetch' | 中 |

---

## 7. 附录

### 7.1 文件清单

```
ui/services/
├── api.service.js           # HTTP API 服务
├── data-processor.js        # 数据转换处理器
├── health.service.js        # 健康检查服务
├── model.service.js         # 模型管理服务
├── pose.service.js          # 姿态估计服务
├── sensing.service.js       # WiFi 感知服务
├── stream.service.js        # 流控制服务
├── training.service.js      # 训练生命周期服务
├── websocket-client.js      # 可视化 WebSocket 客户端
└── websocket.service.js     # WebSocket 连接管理

ui/mobile/src/services/
├── api.service.ts           # Mobile HTTP 服务 (Axios)
├── rssi.service.ts          # RSSI 扫描服务抽象
├── rssi.service.android.ts  # Android 实现
├── rssi.service.ios.ts      # iOS 实现
├── rssi.service.web.ts      # Web 实现
├── simulation.service.ts    # 模拟数据生成
└── ws.service.ts            # Mobile WebSocket 服务
```

### 7.2 相关配置与工具

```
ui/config/api.config.js      # API 配置
ui/utils/backend-detector.js # 后端检测
ui/utils/mock-server.js      # Mock 服务器
ui/tests/test-runner.js      # 测试运行器

ui/mobile/src/constants/
├── api.ts                   # API 路径常量
├── simulation.ts            # 模拟参数常量
└── websocket.ts             # WebSocket 常量

ui/mobile/src/types/
├── api.ts                   # API 类型定义
└── sensing.ts               # 感知数据类型
```

---

*文档结束*
