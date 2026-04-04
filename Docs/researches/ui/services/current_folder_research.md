# ui/services 目录深度研究文档

> 研究范围：`ui/services/` 及其相关依赖（配置、类型、测试、调用方）
> 研究日期：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 目录定位

`ui/services/` 是 WiFi-DensePose 项目的前端服务层，负责与后端 API 和 WebSocket 服务进行通信。该目录包含两个层级的服务实现：

1. **Web UI 服务层** (`ui/services/*.js`)：用于 Three.js 可视化 Web 界面
2. **移动端服务层** (`ui/mobile/src/services/*.ts`)：用于 React Native 移动应用

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **API 通信** | HTTP REST API 调用封装，统一错误处理、重试机制、拦截器支持 |
| **WebSocket 管理** | 实时数据流连接管理，包括自动重连、心跳检测、连接状态监控 |
| **数据转换** | 将后端原始数据转换为前端可视化所需格式（COCO 关键点格式、信号场数据等） |
| **模拟数据生成** | 当后端不可用时，生成合成数据以保证 UI 可用性 |
| **健康监控** | 系统健康状态轮询和订阅机制 |
| **模型生命周期** | 模型加载、卸载、LoRA 配置管理 |
| **训练管理** | 训练任务启停、进度流监听、CSI 录音管理 |

### 1.3 使用场景

- **实时监控场景**：通过 WebSocket 接收 WiFi CSI 信号并渲染人体姿态
- **离线演示场景**：后端不可用时使用模拟数据展示功能
- **移动设备场景**：React Native 应用通过 RSSI 扫描和 WebSocket 连接感知服务器
- **模型训练场景**：管理训练任务生命周期，监听训练进度

---

## 2. 功能点目的

### 2.1 Web UI 服务层 (ui/services/)

#### api.service.js
- **目的**：提供统一的 HTTP 客户端封装
- **核心功能**：
  - 请求/响应拦截器链
  - JWT Token 认证支持
  - 自动后端检测与 URL 切换（真实后端 vs Mock）
  - 统一的错误处理（静默处理连接拒绝）

#### websocket.service.js
- **目的**：管理多个 WebSocket 连接的生命周期
- **核心功能**：
  - 连接池管理（Map 存储）
  - 指数退避重连策略（1s, 2s, 4s, 8s, 16s, 30s）
  - 心跳检测（30s 间隔 ping/pong）
  - 连接状态通知机制

#### websocket-client.js
- **目的**：专门用于 Three.js 可视化的 WebSocket 客户端
- **核心功能**：
  - 实时姿态数据接收
  - 真实数据 vs 模拟数据检测
  - 延迟计算和性能指标统计

#### pose.service.js
- **目的**：姿态估计服务的高阶封装
- **核心功能**：
  - REST API 调用（当前姿态、区域占用、历史数据等）
  - WebSocket 流管理（姿态流、事件流）
  - 消息验证和性能指标跟踪
  - 模型推理模式切换（动态调整置信度阈值）

#### sensing.service.js
- **目的**：Python 感知 WebSocket 服务器连接管理（ws://localhost:8765）
- **核心功能**：
  - 多级数据源状态：`live` | `server-simulated` | `reconnecting` | `simulated`
  - 20 次最大重连尝试，5 次失败后进入模拟模式
  - RSSI 历史环形缓冲区（60 个样本）
  - 服务器数据源检测（通过 `/api/v1/status`）

#### data-processor.js
- **目的**：将 API 数据转换为 Three.js 几何更新
- **核心功能**：
  - COCO 17 关键点格式归一化
  - 演示模式：10 个预录姿态循环插值（站立、行走、举手、坐下、挥手）
  - 置信度热图生成
  - 区域占用统计

#### health.service.js
- **目的**：系统健康状态监控
- **核心功能**：
  - 健康端点轮询（/health/health, /health/ready, /health/live）
  - 订阅者模式状态推送
  - 组件级健康状态查询

#### model.service.js
- **目的**：AI 模型生命周期管理
- **核心功能**：
  - 模型列表、加载、卸载
  - LoRA 配置文件激活
  - 事件发射器模式（model-loaded, model-unloaded, lora-activated）

#### training.service.js
- **目的**：训练任务和 CSI 录音管理
- **核心功能**：
  - 训练启停（普通训练、预训练、LoRA 训练）
  - WebSocket 进度流监听（/ws/train/progress）
  - CSI 录音管理（列表、开始、停止、删除）

#### stream.service.js
- **目的**：流服务管理
- **核心功能**：
  - 流状态查询、启停
  - 客户端管理（列表、断开连接）
  - 广播消息发送

### 2.2 移动端服务层 (ui/mobile/src/services/)

#### api.service.ts
- **目的**：基于 Axios 的 TypeScript API 客户端
- **核心功能**：
  - 基础 URL 动态配置
  - 自动重试（最多 2 次）
  - Axios 错误标准化

#### ws.service.ts
- **目的**：React Native WebSocket 服务
- **核心功能**：
  - 与 Web UI 类似的连接管理
  - Zustand store 集成（poseStore）
  - 模拟数据回退

#### rssi.service.ts / .android.ts / .ios.ts / .web.ts
- **目的**：跨平台 RSSI 扫描服务
- **核心功能**：
  - Android：使用 `@react-native-wifi-reborn` 进行真实 WiFi 扫描
  - iOS：预留接口
  - Web：返回合成网络数据

#### simulation.service.ts
- **目的**：生成模拟感知数据帧
- **核心功能**：
  - 基于高斯分布的信号场生成
  - 呼吸/心率代理数据
  - 运动级别分类（absent/present_still/active）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 WebSocket 连接建立流程

```
调用方 (usePoseStream/usePoseStream.ts)
    ↓
wsService.connect(url) (ws.service.ts / websocket.service.js)
    ↓
1. 构建 WebSocket URL (buildWsUrl)
   - 协议匹配：http → ws, https → wss
   - 使用页面 host，支持任意端口
    ↓
2. 创建 WebSocket 实例
    ↓
3. 设置事件处理器
   - onopen: 重置重连计数，启动心跳
   - onmessage: 解析 JSON，分发到订阅者
   - onerror: 记录错误，触发重连
   - onclose: 清理资源，调度重连
    ↓
4. 启动心跳定时器 (30s 间隔)
   - 发送 ping，等待 pong
   - 计算延迟
```

#### 3.1.2 模拟数据回退流程

```
连接失败
    ↓
scheduleReconnect()
    ↓
重连尝试计数 >= MAX_RECONNECT_ATTEMPTS (10 次移动端 / 20 次 Web)
    ↓
进入 simulated 状态
    ↓
启动模拟定时器 (500ms 间隔)
    ↓
generateSimulatedData() / _generateSimulatedData()
    ↓
生成 SensingFrame 数据
    ↓
分发给所有订阅者
```

#### 3.1.3 姿态数据处理流程

```
WebSocket 收到 pose_data 消息
    ↓
poseService.handlePoseMessage()
    ↓
1. 消息结构验证
2. 性能指标更新
    ↓
convertZoneDataToRestFormat()
   - 提取人员数据
   - 应用置信度阈值（模型模式 0.15 / 普通 0.3）
   - 生成区域汇总
    ↓
dataProcessor.processMessage()
   - 归一化关键点坐标
   - 提取信号数据（幅度、相位、多普勒）
    ↓
通知订阅者 (notifyPoseSubscribers)
    ↓
Three.js 渲染更新
```

### 3.2 数据结构

#### 3.2.1 SensingFrame（感知数据帧）

```typescript
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'esp32' | 'simulated' | 'wifi';
  tick?: number;
  nodes: SensingNode[];
  features: FeatureSet;
  classification: Classification;
  signal_field: SignalField;
  vital_signs?: VitalsData;
  pose_keypoints?: [number, number, number, number][];
  persons?: PersonDetection[];
  estimated_persons?: number;
}

interface FeatureSet {
  mean_rssi: number;           // 平均 RSSI (dBm)
  variance: number;            // 信号方差
  motion_band_power: number;   // 运动频段能量
  breathing_band_power: number;// 呼吸频段能量
  spectral_entropy: number;    // 谱熵
  std?: number;
  dominant_freq_hz?: number;
  change_points?: number;
  spectral_power?: number;
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}

interface SignalField {
  grid_size: [number, number, number]; // [x, y, z] 网格尺寸
  values: number[];                    // 归一化信号强度值 [0,1]
}
```

#### 3.2.2 COCO 17 关键点格式

```javascript
// 人体姿态关键点索引定义
const COCO_KEYPOINTS = [
  0: 'nose',
  1: 'left_eye',
  2: 'right_eye',
  3: 'left_ear',
  4: 'right_ear',
  5: 'left_shoulder',
  6: 'right_shoulder',
  7: 'left_elbow',
  8: 'right_elbow',
  9: 'left_wrist',
  10: 'right_wrist',
  11: 'left_hip',
  12: 'right_hip',
  13: 'left_knee',
  14: 'right_knee',
  15: 'left_ankle',
  16: 'right_ankle'
];

// 归一化格式
{
  x: number,        // [0, 1] 归一化坐标
  y: number,        // [0, 1] 归一化坐标
  confidence: number // [0, 1] 检测置信度
}
```

#### 3.2.3 WebSocket 连接状态机

```
disconnected → connecting → connected → [reconnecting] → [simulated]
                  ↓              ↓
               error          closed
                  ↓              ↓
              [reconnecting]  disconnected
```

状态说明：
- `disconnected`: 初始状态或主动断开
- `connecting`: 正在建立连接
- `connected`: 连接成功，正常接收数据
- `reconnecting`: 连接断开，正在重连
- `simulated`: 重连失败，使用模拟数据
- `error`: 连接错误

### 3.3 协议与命令

#### 3.3.1 HTTP API 端点

| 端点 | 方法 | 服务 | 说明 |
|-----|------|------|------|
| `/api/v1/pose/current` | GET | pose | 获取当前姿态 |
| `/api/v1/pose/zones/summary` | GET | pose | 区域汇总 |
| `/api/v1/pose/stats` | GET | pose | 统计数据 |
| `/api/v1/stream/start` | POST | stream | 启动流 |
| `/api/v1/stream/stop` | POST | stream | 停止流 |
| `/api/v1/models` | GET | model | 模型列表 |
| `/api/v1/models/load` | POST | model | 加载模型 |
| `/api/v1/train/start` | POST | training | 开始训练 |
| `/api/v1/recording/list` | GET | training | 录音列表 |
| `/health/live` | GET | health | 存活检查 |
| `/health/ready` | GET | health | 就绪检查 |

#### 3.3.2 WebSocket 消息类型

**客户端 → 服务器：**
```javascript
{ type: 'ping', timestamp: number }
{ type: 'get_status', timestamp: number }
{ type: 'update_config', payload: object }
```

**服务器 → 客户端：**
```javascript
// 连接确认
{ type: 'connection_established', payload: {...} }

// 姿态数据
{ type: 'pose_data', data: {...}, zone_id: string, timestamp: string }

// 心跳响应
{ type: 'pong', timestamp: number }

// 历史数据
{ type: 'historical_data', data: {...} }

// 区域统计
{ type: 'zone_statistics', data: {...} }

// 系统事件
{ type: 'system_event', data: {...} }

// 错误
{ type: 'error', payload: {...} }
```

### 3.4 关键算法

#### 3.4.1 指数退避重连

```javascript
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000, 30000];
const delay = RECONNECT_DELAYS[Math.min(attempts, RECONNECT_DELAYS.length - 1)];
```

#### 3.4.2 平滑插值（演示模式）

```javascript
// smoothstep 插值
const smoothT = t * t * (3 - 2 * t);
const interpolated = current + (next - current) * smoothT;
```

#### 3.4.3 高斯信号场生成

```javascript
function gaussian(x, y, cx, cy, sigma) {
  const dx = x - cx;
  const dy = y - cy;
  return Math.exp(-(dx * dx + dy * dy) / (2 * sigma * sigma));
}
```

#### 3.4.4 置信度热图

```javascript
// 基于高斯衰减的置信度分布
const conf = Math.exp(-dist * dist * 0.5) * personConfidence;
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心服务文件

```
ui/services/
├── api.service.js              # HTTP 客户端封装
├── websocket.service.js        # WebSocket 连接管理器
├── websocket-client.js         # Three.js 专用 WS 客户端
├── pose.service.js             # 姿态估计服务
├── sensing.service.js          # 感知数据服务
├── data-processor.js           # 数据转换处理器
├── health.service.js           # 健康监控服务
├── model.service.js            # AI 模型管理
├── training.service.js         # 训练任务管理
└── stream.service.js           # 流服务管理

ui/mobile/src/services/
├── api.service.ts              # Axios API 客户端
├── ws.service.ts               # React Native WebSocket
├── rssi.service.ts             # RSSI 服务入口（平台分发）
├── rssi.service.android.ts     # Android WiFi 扫描
├── rssi.service.ios.ts         # iOS WiFi 扫描（预留）
├── rssi.service.web.ts         # Web 模拟 RSSI
└── simulation.service.ts       # 模拟数据生成
```

### 4.2 配置文件

```
ui/config/
└── api.config.js               # API 端点配置、URL 构建函数

ui/mobile/src/constants/
├── api.ts                      # API 路径常量
├── websocket.ts                # WebSocket 常量
└── simulation.ts               # 模拟参数常量
```

### 4.3 类型定义

```
ui/mobile/src/types/
├── sensing.ts                  # SensingFrame、FeatureSet 等类型
├── api.ts                      # API 响应类型
└── mat.ts                      # MAT（Microchip Analysis Tool）类型
```

### 4.4 状态管理

```
ui/mobile/src/stores/
├── poseStore.ts                # 姿态数据状态（Zustand）
├── settingsStore.ts            # 应用设置状态
└── matStore.ts                 # MAT 数据状态
```

### 4.5 调用方（Hooks & 组件）

```
ui/mobile/src/hooks/
├── usePoseStream.ts            # 姿态流 Hook
├── useRssiScanner.ts           # RSSI 扫描 Hook
├── useServerReachability.ts    # 服务器可达性检查
└── useTheme.ts                 # 主题 Hook

ui/mobile/src/screens/
├── LiveScreen/
│   └── useGaussianBridge.ts   # 高斯桥接
├── MATScreen/
│   └── useMatBridge.ts        # MAT 桥接
└── ZonesScreen/
    └── useOccupancyGrid.ts    # 占用网格
```

### 4.6 测试文件

```
ui/mobile/src/__tests__/services/
├── api.service.test.ts         # API 服务测试（Axios 模拟）
├── ws.service.test.ts          # WebSocket 服务测试
├── rssi.service.test.ts        # RSSI 服务测试
└── simulation.service.test.ts  # 模拟数据测试
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 文件 |
|------|------|------|
| `axios` | HTTP 客户端（移动端） | api.service.ts |
| `zustand` | 状态管理 | poseStore.ts, settingsStore.ts |
| `@react-native-wifi-reborn` | Android WiFi 扫描 | rssi.service.android.ts |
| `react-native` | 跨平台框架 | 所有 .ts 文件 |

### 5.2 后端服务交互

```
┌─────────────────┐     HTTP      ┌─────────────────┐
│  ui/services/   │ ◄────────────► │  DensePose API  │
│  api.service.js │                │  (Port 8000)    │
└─────────────────┘                └─────────────────┘
         │
         │ WebSocket
         ▼
┌─────────────────┐                ┌─────────────────┐
│ websocket.      │ ◄────────────► │  Sensing WS     │
│ service.js      │                │  (Port 8765)    │
└─────────────────┘                └─────────────────┘
```

### 5.3 内部模块依赖图

```
                    ┌─────────────────┐
                    │   api.config.js │
                    │  (配置/URL构建)  │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ api.service.js│    │ws.service.js  │    │backend-detector
│  (HTTP 客户端) │    │(WebSocket管理)│    │  (后端检测)    │
└───────┬───────┘    └───────┬───────┘    └───────────────┘
        │                    │
        │    ┌───────────────┘
        │    │
        ▼    ▼
┌───────────────────────────────────────┐
│         pose.service.js               │
│  (姿态API + WebSocket流 + 数据验证)     │
└───────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────┐
│       data-processor.js               │
│     (数据转换/演示模式)                 │
└───────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 连接状态竞争条件

**风险描述**：在 `websocket.service.js` 中，`createWebSocketWithTimeout` 使用 Promise 包装 WebSocket，但 `setupEventHandlers` 会替换原始事件处理器，可能导致 `onopen` 事件丢失。

**代码位置**：`ui/services/websocket.service.js:81-102`

**缓解措施**：代码中已手动检查 `ws.readyState === WebSocket.OPEN` 并触发连接成功路径。

#### 6.1.2 内存泄漏风险

**风险描述**：`sensing.service.js` 中的 `_listeners` 和 `_stateListeners` 使用 Set 存储回调，如果组件未正确取消订阅，可能导致内存泄漏。

**代码位置**：`ui/services/sensing.service.js:28-29`

**缓解措施**：所有订阅方法都返回取消订阅函数，但需要调用方正确使用。

#### 6.1.3 模拟数据与真实数据混淆

**风险描述**：当后端从 `esp32` 切换到 `simulated` 时，UI 需要正确显示数据源状态，但 `_applyServerSource` 的映射逻辑可能不够精确。

**代码位置**：`ui/services/sensing.service.js:296-306`

#### 6.1.4 重连风暴

**风险描述**：当后端完全不可用时，多个 WebSocket 连接可能同时触发重连，造成客户端资源浪费。

**缓解措施**：已实现指数退避，但缺少连接间的协调机制。

### 6.2 边界条件

| 边界条件 | 当前处理 | 潜在问题 |
|---------|---------|---------|
| 空 URL 连接 | 移动端进入模拟模式 | Web 端可能行为不一致 |
| 最大重连次数 | 10 次（移动端）/ 20 次（Web） | 次后永久进入模拟模式，无自动恢复 |
| 消息大小限制 | 无显式限制 | 大消息可能导致性能问题 |
| 并发连接数 | 无限制 | 可能超出浏览器限制 |
| 心跳超时 | 无超时检测 | 仅依赖 pong 响应，无超时处理 |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一服务层**：当前 Web UI 和移动端有重复实现，建议抽象共享核心逻辑
   ```
   建议结构：
   ui/shared/services/     # 平台无关核心逻辑
   ui/web/services/        # Web 特定实现
   ui/mobile/services/     # Mobile 特定实现
   ```

2. **引入状态机**：使用 XState 等库管理复杂的 WebSocket 状态转换

3. **请求去重**：实现请求去重机制，避免重复 API 调用

#### 6.3.2 性能优化

1. **WebWorker 处理**：将数据解析和转换移至 WebWorker，避免阻塞主线程

2. **增量更新**：当前每次接收完整姿态数据，建议支持增量更新协议

3. **虚拟列表**：历史数据展示使用虚拟列表，避免大量 DOM 节点

#### 6.3.3 可靠性增强

1. **连接池健康检查**：定期检查连接健康，主动关闭异常连接

2. **自动恢复机制**：从模拟模式定期尝试恢复真实连接

3. **离线队列**：网络中断时缓存操作，恢复后重放

#### 6.3.4 可观测性

1. **性能指标上报**：将性能指标（延迟、丢帧率）上报到监控系统

2. **结构化日志**：统一日志格式，支持日志级别动态配置

3. **错误边界**：在关键流程添加错误边界，防止级联故障

#### 6.3.5 安全性

1. **Token 刷新**：实现 JWT Token 自动刷新机制

2. **请求签名**：敏感操作添加请求签名验证

3. **CSP 兼容**：确保 WebSocket URL 构建符合 CSP 策略

### 6.4 代码质量建议

1. **类型安全**：Web 服务层（.js 文件）迁移到 TypeScript

2. **单元测试覆盖**：增加 `data-processor.js` 和 `sensing.service.js` 的测试

3. **文档注释**：为公共 API 添加 JSDoc/TSDoc 注释

4. **错误码标准化**：统一错误码体系，便于问题定位

---

## 7. 附录

### 7.1 术语表

| 术语 | 说明 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| RSSI | Received Signal Strength Indicator，接收信号强度指示 |
| COCO | Common Objects in Context，目标检测/姿态估计数据集格式 |
| LoRA | Low-Rank Adaptation，低秩适配（模型微调技术） |
| DensePose | 密集人体姿态估计 |
| MAT | Microchip Analysis Tool，微芯片分析工具 |

### 7.2 相关文档

- `ui/config/api.config.js` - API 配置详情
- `ui/mobile/src/types/sensing.ts` - 数据类型定义
- `ui/mobile/src/constants/simulation.ts` - 模拟参数

---

*文档生成时间：2026-04-05*
*研究范围：ui/services/ 及相关代码*
