# UI 目录深度研究文档

## 研究范围

本研究文档针对 `/home/sansha/Github/RuView/ui/` 目录进行深度分析，涵盖 WiFi DensePose 项目的 Web 用户界面实现。

---

## 一、场景与职责

### 1.1 整体定位

UI 目录是 WiFi DensePose 项目的前端可视化层，负责：
- **实时人体姿态检测可视化**：通过 WebSocket 接收后端姿态数据并渲染
- **WiFi 信号感知可视化**：3D 高斯散点图展示 CSI (Channel State Information) 信号场
- **硬件配置交互**：3x3 天线阵列状态模拟与 CSI 数据展示
- **模型训练管理**：CSI 数据录制、模型训练、LoRA 微调
- **系统健康监控**：API 服务、硬件、推理引擎状态监控

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| 实时监控 | 通过 Live Demo 标签页查看实时人体姿态检测 |
| 信号分析 | 通过 Sensing 标签页查看 WiFi 信号场 3D 可视化 |
| 硬件调试 | 通过 Hardware 标签页模拟天线配置 |
| 模型开发 | 通过 Training 标签页进行数据录制和模型训练 |
| 系统集成 | 通过 Dashboard 标签页监控系统整体健康状态 |

### 1.3 架构模式

采用 **组件化 + 服务层** 架构：
```
┌─────────────────────────────────────────────────────────────┐
│                        应用层 (app.js)                       │
│                   WiFiDensePoseApp 主类                     │
├─────────────────────────────────────────────────────────────┤
│                      组件层 (components/)                    │
│  TabManager │ DashboardTab │ LiveDemoTab │ SensingTab      │
│  HardwareTab │ TrainingPanel │ ModelPanel │ PoseDetectionCanvas│
├─────────────────────────────────────────────────────────────┤
│                      服务层 (services/)                      │
│  api.service │ websocket.service │ pose.service │ sensing.service│
│  health.service │ stream.service │ model.service │ training.service│
├─────────────────────────────────────────────────────────────┤
│                      工具层 (utils/)                         │
│  pose-renderer │ backend-detector │ mock-server             │
├─────────────────────────────────────────────────────────────┤
│                      配置层 (config/)                        │
│  api.config.js                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 核心功能模块

#### 2.1.1 Dashboard 仪表板 (`DashboardTab.js`)
- **系统状态监控**：API Server、Hardware、Inference、Streaming、Data Source 五大组件状态
- **系统指标展示**：CPU、内存、磁盘使用率进度条
- **实时统计**：活跃人数、平均置信度、总检测次数
- **区域占用**：Zone Occupancy 热力图

#### 2.1.2 Live Demo 实时演示 (`LiveDemoTab.js`)
- **姿态检测画布**：基于 Canvas 的 2D 姿态渲染（骨架/关键点/热力图/密集模式）
- **数据源指示器**：实时显示数据来源（ESP32 硬件 / 服务器模拟 / 客户端模拟）
- **模型控制面板**：加载/卸载 `.rvf` 模型、LoRA 配置切换
- **A/B 对比视图**：信号派生 vs 模型推理对比
- **训练快捷入口**：快速录制 60 秒数据

#### 2.1.3 Sensing 信号感知 (`SensingTab.js`)
- **3D 信号场可视化**：基于 Three.js 的高斯散点渲染 (`gaussian-splats.js`)
- **实时指标面板**：RSSI、方差、运动频带、呼吸频带、频谱功率
- **分类结果展示**：运动级别（缺席/静止/活跃）及置信度
- **多节点状态**：支持多个 ESP32 节点的实时状态显示

#### 2.1.4 Hardware 硬件配置 (`HardwareTab.js`)
- **3x3 天线阵列交互**：点击切换 TX/RX 天线激活状态
- **CSI 数据模拟**：基于活跃天线数量生成模拟 CSI 数据
- **信号质量计算**：根据 TX/RX 比例计算信号质量百分比

#### 2.1.5 Training 训练管理 (`TrainingPanel.js`)
- **CSI 录制管理**：开始/停止录制、录制列表、删除录制
- **训练配置**：Epochs、Batch Size、Learning Rate、Early Stop Patience
- **训练进度**：实时 Loss/PCK 曲线、ETA 估算
- **多训练模式**：标准训练、预训练、LoRA 微调

#### 2.1.6 Model 模型管理 (`ModelPanel.js`)
- **模型库浏览**：列出所有 `.rvf` 模型文件
- **模型加载/卸载**：动态加载推理模型
- **LoRA 配置**：激活/切换 LoRA 微调配置
- **模型元数据**：版本、PCK 分数、推理延迟

### 2.2 数据源状态机

SensingService 实现了完整的数据源状态管理：

```
┌─────────────┐    connect     ┌─────────────┐
│ disconnected│ ─────────────> │  connecting │
└─────────────┘                └─────────────┘
                                      │
                    onopen            ▼
               ┌─────────────┐   ┌─────────────┐
               │   connected │ <─┤   connected │
               └─────────────┘   └─────────────┘
                      │
        onclose(非1000)│
                      ▼
               ┌─────────────┐
               │ reconnecting│ ──> 5次失败后 ──> ┌─────────────┐
               └─────────────┘                   │  simulated  │
                                                 └─────────────┘
```

数据源标签映射：
| 原始源 | UI 显示 | 状态类 |
|--------|---------|--------|
| esp32/wifi/live | LIVE — ESP32 HARDWARE | sensing-source-live |
| simulated/simulate | SIMULATED — NO HARDWARE | sensing-source-server-sim |
| reconnecting | RECONNECTING... | sensing-source-reconnecting |
| client fallback | OFFLINE — CLIENT SIMULATION | sensing-source-simulated |

---

## 三、具体技术实现

### 3.1 WebSocket 通信架构

#### 3.1.1 双 WebSocket 设计

系统使用两个独立的 WebSocket 连接：

1. **Sensing WebSocket** (`sensing.service.js`)
   - 端口：从页面 origin 派生 (`ws://${host}/ws/sensing`)
   - 用途：CSI 信号数据、RSSI、特征值、分类结果
   - 协议：自定义 JSON 协议

2. **Pose Stream WebSocket** (`websocket.service.js`)
   - 端点：`/api/v1/stream/pose`
   - 用途：人体姿态检测结果流
   - 特性：支持 zone 过滤、置信度阈值、FPS 限制

#### 3.1.2 WebSocket 服务实现细节

**WebSocketService** (`websocket.service.js`) 核心机制：

```javascript
// 连接管理
- connections: Map<url, ConnectionData>
- messageHandlers: Map<url, Handler[]>
- reconnectAttempts: Map<url, number>

// 重连策略
- reconnectDelays: [1000, 2000, 4000, 8000, 16000, 30000] // 指数退避
- maxReconnectAttempts: 10
- heartbeatInterval: 30000ms

// 消息类型处理
- pong: 更新连接健康度
- connection_established: 连接确认
- pose_data: 姿态数据帧
- error: 错误消息
```

**SensingService** (`sensing.service.js`) 模拟数据生成：

```javascript
// 模拟数据算法
_generateSimulatedData() {
  const t = Date.now() / 1000;
  const variance = 1.5 + Math.sin(t * 0.1) * 1.0;
  const motionBand = 0.05 + Math.abs(Math.sin(t * 0.3)) * 0.15;
  const breathBand = 0.03 + Math.abs(Math.sin(t * 0.05)) * 0.08;
  
  // 20x20 信号场网格
  const gridSize = 20;
  const values = [];
  for (let iz = 0; iz < gridSize; iz++) {
    for (let ix = 0; ix < gridSize; ix++) {
      // 距离衰减 + 人体 blob
      const dist = Math.sqrt((ix - cx) ** 2 + (iz - cy) ** 2);
      let v = Math.max(0, 1 - dist / (gridSize * 0.7)) * 0.3;
      // 添加人体干扰
      if (isPresent) {
        v += Math.exp(-bodyDist * bodyDist / 8) * (0.3 + motionBand * 3);
      }
    }
  }
}
```

### 3.2 3D 可视化实现

#### 3.2.1 Gaussian Splat 渲染器

**技术栈**：Three.js + 自定义 ShaderMaterial

**核心着色器**：

```glsl
// 顶点着色器 (SPLAT_VERTEX)
attribute float splatSize;
attribute vec3  splatColor;
attribute float splatOpacity;

varying vec3  vColor;
varying float vOpacity;

void main() {
  vColor   = splatColor;
  vOpacity = splatOpacity;
  
  vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
  gl_PointSize = splatSize * (300.0 / -mvPosition.z);
  gl_Position  = projectionMatrix * mvPosition;
}

// 片段着色器 (SPLAT_FRAGMENT)
varying vec3  vColor;
varying float vOpacity;

void main() {
  float dist = length(gl_PointCoord - vec2(0.5));
  if (dist > 0.5) discard;
  float alpha = smoothstep(0.5, 0.2, dist) * vOpacity;
  gl_FragColor = vec4(vColor, alpha);
}
```

**场景构成**：
- 地板网格：20x20 GridHelper
- 房间边界：BoxGeometry + EdgesGeometry 线框
- 信号场：400 个 Points (20x20) + BufferGeometry 动态更新
- 人体干扰 blob：64 个粒子球体分布
- 节点标记：动态 SphereGeometry (支持多节点)

**颜色映射**：
```javascript
// valueToColor: 0-1 映射到蓝->青->绿->黄->红
function valueToColor(v) {
  if (v < 0.5) {
    // 蓝 -> 青 -> 绿
    const t = v * 2;
    return [0, t, 1 - t];
  } else {
    // 绿 -> 黄 -> 红
    const t = (v - 0.5) * 2;
    return [t, 1 - t, 0];
  }
}
```

**交互控制**：
- 鼠标拖拽：方位角/仰角旋转 (Orbit 风格)
- 滚轮：缩放 (8-40 单位距离限制)
- 呼吸脉冲：人体 blob 随呼吸频带动画

### 3.3 姿态渲染引擎

#### 3.3.1 PoseRenderer 架构

**渲染模式**：
1. **skeleton**: 骨架连线 + 关键点 (默认)
2. **keypoints**: 仅关键点 (大尺寸彩色点)
3. **heatmap**: 高斯热力图叠加
4. **dense**: 身体部位填充多边形

**COCO 关键点格式** (17 点)：
```
0: nose          1: left_eye       2: right_eye
3: left_ear      4: right_ear      5: left_shoulder
6: right_shoulder 7: left_elbow    8: right_elbow
9: left_wrist   10: right_wrist   11: left_hip
12: right_hip   13: left_knee     14: right_knee
15: left_ankle  16: right_ankle
```

**骨架连接定义**：
```javascript
skeletonConnections = [
  [15, 13], [13, 11], [16, 14], [14, 12], [11, 12], // 头部
  [5, 11], [6, 12], [5, 6],                          // 躯干
  [5, 7], [6, 8], [7, 9], [8, 10],                   // 手臂
  [11, 13], [12, 14], [13, 15], [14, 16]             // 腿部
];
```

**客户端平滑算法** (Lerp)：
```javascript
_lerpAlpha = 0.25; // 平滑系数

_getSmoothedKeypoints(personIdx, keypoints) {
  const prev = this._smoothedKeypoints.get(personIdx);
  const smoothed = keypoints.map((kp, i) => ({
    ...kp,
    x: this._lerp(prev[i].x, kp.x, this._lerpAlpha),
    y: this._lerp(prev[i].y, kp.y, this._lerpAlpha),
  }));
  this._smoothedKeypoints.set(personIdx, smoothed);
  return smoothed;
}
```

### 3.4 API 服务层

#### 3.4.1 配置中心 (`api.config.js`)

**动态 URL 构建**：
```javascript
// 自动检测后端地址
const _origin = window.location?.origin || 'http://localhost:3000';

// WebSocket URL 协议适配 (https -> wss)
function buildWsUrl(endpoint, params) {
  const isSecure = window.location.protocol === 'https:';
  const protocol = isSecure ? 'wss://' : 'ws://';
  const host = window.location.host;
  return `${protocol}${host}${endpoint}?${new URLSearchParams(params)}`;
}
```

**端点定义**：
| 类别 | 端点 | 用途 |
|------|------|------|
| Health | /health/live | 存活检测 |
| Health | /health/health | 完整健康状态 |
| Pose | /api/v1/pose/current | 当前姿态 |
| Pose | /api/v1/pose/zones/summary | 区域汇总 |
| Stream | /api/v1/stream/pose (WS) | 姿态流 |
| Model | /api/v1/models | 模型列表 |
| Model | /api/v1/models/load | 加载模型 |
| Train | /api/v1/train/start | 开始训练 |
| Recording | /api/v1/recording/start | 开始录制 |

#### 3.4.2 拦截器模式

```javascript
class ApiService {
  requestInterceptors = [];
  responseInterceptors = [];
  
  async request(url, options) {
    // 请求拦截
    const processed = await this.processRequest(url, options);
    // 实际请求
    const response = await fetch(processed.url, processed.options);
    // 响应拦截
    return this.processResponse(response, url);
  }
}
```

### 3.5 Mock 服务器

**用途**：无后端时的独立测试

**拦截机制**：
```javascript
// 拦截 fetch
window.fetch = async (url, options) => {
  const key = `${method} ${path}`;
  if (endpoints.has(key)) {
    const handler = endpoints.get(key);
    await delay(Math.random() * 100 + 50); // 模拟网络延迟
    return new Response(JSON.stringify(handler()));
  }
  return originalFetch(url, options);
};

// 拦截 WebSocket
window.WebSocket = class MockWebSocket extends EventTarget {
  // 模拟连接、消息、关闭事件
  // 自动生成模拟姿态数据
};
```

---

## 四、关键代码路径与文件引用

### 4.1 入口与启动流程

```
index.html
    └── app.js (WiFiDensePoseApp)
            ├── initializeServices()
            │       ├── api.service.js
            │       ├── health.service.js
            │       ├── sensing.service.js (启动 WebSocket)
            │       └── backend-detector.js
            ├── initializeComponents()
            │       ├── TabManager.js
            │       ├── DashboardTab.js
            │       ├── LiveDemoTab.js
            │       ├── SensingTab.js (懒加载)
            │       ├── HardwareTab.js
            │       └── TrainingPanel.js + ModelPanel.js (动态导入)
            └── setupEventListeners()
```

### 4.2 关键文件索引

| 文件路径 | 职责 | 关键类/函数 |
|----------|------|-------------|
| `app.js` | 应用主类 | `WiFiDensePoseApp` |
| `config/api.config.js` | API 配置 | `API_CONFIG`, `buildApiUrl`, `buildWsUrl` |
| `services/api.service.js` | HTTP 请求 | `ApiService` |
| `services/websocket.service.js` | WebSocket 管理 | `WebSocketService` |
| `services/sensing.service.js` | 感知数据服务 | `SensingService` |
| `services/pose.service.js` | 姿态数据服务 | `PoseService` |
| `services/health.service.js` | 健康监控 | `HealthService` |
| `services/model.service.js` | 模型管理 | `ModelService` |
| `services/training.service.js` | 训练管理 | `TrainingService` |
| `services/stream.service.js` | 流控制 | `StreamService` |
| `components/TabManager.js` | 标签管理 | `TabManager` |
| `components/DashboardTab.js` | 仪表板 | `DashboardTab` |
| `components/LiveDemoTab.js` | 实时演示 | `LiveDemoTab` |
| `components/SensingTab.js` | 信号感知 | `SensingTab` |
| `components/HardwareTab.js` | 硬件配置 | `HardwareTab` |
| `components/TrainingPanel.js` | 训练面板 | `TrainingPanel` |
| `components/ModelPanel.js` | 模型面板 | `ModelPanel` |
| `components/PoseDetectionCanvas.js` | 姿态画布 | `PoseDetectionCanvas` |
| `components/gaussian-splats.js` | 3D 渲染 | `GaussianSplatRenderer` |
| `utils/pose-renderer.js` | 2D 渲染 | `PoseRenderer` |
| `utils/backend-detector.js` | 后端检测 | `BackendDetector` |
| `utils/mock-server.js` | Mock 服务 | `MockServer` |
| `style.css` | 全局样式 | CSS 变量、组件样式 |
| `start-ui.sh` | 启动脚本 | Python HTTP Server |

### 4.3 数据流图

```
┌─────────────────────────────────────────────────────────────────────┐
│                          数据流向                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ESP32 Hardware ──┐                                                │
│                    ▼                                                │
│   Python Backend ──> WebSocket Server ──> /ws/sensing ──> SensingService
│                    │                              │                 │
│                    │                              ▼                 │
│                    │                    ┌─────────────────┐         │
│                    │                    │  SensingTab     │         │
│                    │                    │  - GaussianSplat│         │
│                    │                    │  - HUD Metrics  │         │
│                    │                    └─────────────────┘         │
│                    │                                                │
│                    ├──> /api/v1/stream/pose ──> PoseService         │
│                    │                              │                 │
│                    │                              ▼                 │
│                    │                    ┌─────────────────┐         │
│                    │                    │  LiveDemoTab    │         │
│                    │                    │  - PoseDetection│         │
│                    │                    │  - Model Control│         │
│                    │                    └─────────────────┘         │
│                    │                                                │
│                    └──> REST API ──> ApiService ──> DashboardTab    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖 | 类型 | 用途 | 加载方式 |
|------|------|------|----------|
| Three.js r128 | CDN | 3D 渲染 | 动态脚本注入 |
| Browser WebSocket | Native | 实时通信 | 原生 API |
| Browser Canvas 2D | Native | 2D 渲染 | 原生 API |
| ResizeObserver | Native | 响应式布局 | 原生 API |

### 5.2 后端服务依赖

| 服务 | 端口 | 协议 | 用途 |
|------|------|------|------|
| FastAPI Backend | 8000 | HTTP/WebSocket | 姿态检测、模型管理 |
| Sensing Server | 3000 (proxy) | WebSocket | CSI 信号数据 |
| Static File Server | 3000 | HTTP | UI 资源服务 |

### 5.3 跨域与代理

```javascript
// WebSocket URL 自动适配
const _wsProto = window.location.protocol === 'https:' ? 'wss:' : 'ws:';
const _wsHost = window.location.host;
const SENSING_WS_URL = `${_wsProto}//${_wsHost}/ws/sensing`;

// 支持 Docker/LAN/本地开发多环境
```

### 5.4 移动端支持

`mobile/` 子目录包含 React Native 实现的移动端应用：
- **平台支持**：iOS、Android、Web
- **技术栈**：React Native + TypeScript + Expo
- **核心功能**：
  - LiveScreen: 实时姿态查看
  - MATScreen: 搜救模式 (Mass Casualty Triage)
  - VitalsScreen: 生命体征监测
  - ZonesScreen: 区域占用热力图
  - SettingsScreen: 服务器配置、RSSI 扫描

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险点 | 影响 | 缓解措施 |
|--------|------|----------|
| 3D 渲染内存泄漏 | 长时间运行后浏览器崩溃 | `dispose()` 方法释放资源，但需确保调用 |
| Canvas 重绘频繁 | 高 FPS 下 CPU 占用高 | 限制 maxFps=30，使用 requestAnimationFrame |
| WebSocket 重连风暴 | 后端不可用时频繁重连 | 指数退避策略，最大 20 次重试 |
| 内存中的轨迹数据 | 长时间轨迹导致内存增长 | 限制 maxTrailLength=10 |

#### 6.1.2 兼容性风险

| 风险点 | 影响 | 缓解措施 |
|--------|------|----------|
| Three.js CDN 加载失败 | 3D 可视化不可用 | 加载失败显示降级提示 |
| 旧浏览器不支持 ResizeObserver | 响应式布局失效 | 检查 API 存在性 |
| WebSocket 被防火墙拦截 | 实时功能不可用 | 提供模拟数据回退 |

#### 6.1.3 安全风险

| 风险点 | 影响 | 缓解措施 |
|--------|------|----------|
| XSS (innerHTML 使用) | 潜在的脚本注入 | 已部分改为 textContent，但仍有遗留 |
| WebSocket 无认证 | 数据被未授权访问 | 依赖后端认证，前端 token 传递 |

### 6.2 边界条件

#### 6.2.1 数据边界

```javascript
// 置信度阈值边界
confidenceThreshold: 0.3           // 人物检测
confidenceThresholdModelInference: 0.15  // 模型推理模式
keypointConfidenceThreshold: 0.1   // 关键点显示

// 数量边界
maxPersons: 10                     // 最大检测人数
maxTrailLength: 10                 // 轨迹长度
maxReconnectAttempts: 20           // 最大重连次数
maxHistory: 60                     // RSSI 历史记录

// 时间边界
heartbeatInterval: 30000           // 心跳间隔
connectionTimeout: 10000           // 连接超时
reconnectDelays: [1000, ..., 30000] // 重连延迟
```

#### 6.2.2 渲染边界

```javascript
// Canvas 尺寸边界
width: 800, height: 600            // 默认
autoResize: true                   // 响应式
aspectRatio: 4:3                   // 保持比例

// 3D 场景边界
camera.position.clampLength(8, 40) // 缩放限制
elevation: [15, 85]                // 仰角限制
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **状态管理统一**
   - 现状：各服务独立维护状态，存在数据不一致风险
   - 建议：引入集中式状态管理 (如 Zustand/Pinia)

2. **类型安全**
   - 现状：纯 JavaScript，无类型检查
   - 建议：迁移到 TypeScript (mobile/ 已使用 TS)

3. **测试覆盖**
   - 现状：仅有基础单元测试 (`tests/test-runner.js`)
   - 建议：增加 E2E 测试 (Cypress/Playwright)

#### 6.3.2 性能优化

1. **WebWorker 卸载**
   - 将姿态数据解析移至 Worker 线程
   - 减少主线程阻塞

2. **虚拟滚动**
   - 录制列表、模型列表大数据量时启用虚拟滚动

3. **WebGL 降级**
   - 检测 GPU 性能，低性能设备自动降级到 2D 渲染

#### 6.3.3 功能增强

1. **离线支持**
   - 使用 Service Worker 缓存静态资源
   - IndexedDB 存储历史数据

2. **多语言支持**
   - 提取文本到 i18n 文件
   - 支持中英文切换

3. **可访问性 (a11y)**
   - 增加 ARIA 标签
   - 键盘导航支持
   - 高对比度模式

#### 6.3.4 代码质量

1. **消除 innerHTML**
   - 全面审查并替换为安全的 DOM API
   
2. **错误边界**
   - 添加 React Error Boundary 风格的全局错误捕获

3. **日志级别控制**
   - 生产环境禁用 debug 日志
   - 支持远程日志上报

---

## 七、附录

### 7.1 文件统计

```
ui/
├── JavaScript 文件: ~35 个
├── 样式文件: 1 个 (style.css)
├── HTML 文件: 4 个 (index.html, viz.html, pose-fusion.html, observatory.html)
├── 测试文件: 2 个 (test-runner.html, integration-test.html)
├── 移动端子项目: 1 个 (mobile/)
│   ├── TypeScript 文件: ~50 个
│   ├── 测试文件: ~20 个
│   └── 配置文件: ~10 个
└── 总代码行数估算: ~15000 行
```

### 7.2 关键常量定义

```javascript
// API_CONFIG 核心常量
BASE_URL: window.location.origin
API_VERSION: '/api/v1'
WS_CONFIG: {
  RECONNECT_DELAY: 5000,
  MAX_RECONNECT_ATTEMPTS: 5,
  PING_INTERVAL: 30000,
  MESSAGE_TIMEOUT: 10000
}
RATE_LIMITS: {
  REQUESTS_PER_MINUTE: 60,
  BURST_LIMIT: 10
}
```

### 7.3 调试命令

```javascript
// 浏览器控制台调试
window.wifiDensePoseApp          // 访问应用实例
wifiDensePoseApp.getComponent('sensing')  // 获取组件
sensingService.dataSource        // 查看数据源
poseService.getPerformanceMetrics()  // 查看性能指标
wsService.getAllConnectionStats()    // 查看 WebSocket 状态
```

---

*研究完成时间: 2026-04-05*  
*研究执行器: kimi (k2p5)*
