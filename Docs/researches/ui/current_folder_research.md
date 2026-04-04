# UI 目录深度研究报告

> 研究范围: `/home/sansha/Github/RuView/ui`  
> 研究执行器: kimi (k2p5)  
> 生成时间: 2026-04-05

---

## 1. 场景与职责

### 1.1 整体定位

`ui` 目录是 WiFi DensePose 项目的**前端可视化层**，负责将 WiFi CSI (Channel State Information) 信号数据转化为人类可理解的视觉呈现。该系统支持双平台运行：

- **Web 端**: 基于原生 ES Modules + Three.js 的浏览器应用
- **移动端**: 基于 React Native + Expo 的跨平台应用 (iOS/Android)

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **数据可视化** | 将 WiFi 信号特征 (RSSI、方差、运动频带等) 渲染为 3D 高斯点云、热力图、仪表盘 |
| **实时监控** | 通过 WebSocket 接收实时感知数据，支持 ESP32 硬件/模拟数据源自动切换 |
| **姿态检测展示** | 渲染人体姿态估计结果 (关键点、骨骼线、置信度) |
| **区域管理** | 展示多区域 (Zone)  occupancy 热力图和人员计数 |
| **灾难响应 (MAT)** | 支持 Mass Casualty Incident 场景下的幸存者定位和警报管理 |
| **模型管理** | 支持 .rvf 模型加载/卸载、LoRA 配置、A/B 对比视图 |

### 1.3 使用场景

1. **研发调试**: 工程师通过 Sensing Tab 观察 CSI 信号质量和分类结果
2. **现场部署**: 救援人员通过 MAT Screen 查看幸存者位置分布
3. **健康监测**: 通过 Vitals Screen 监测呼吸率、心率等生命体征
4. **模型训练**: 通过 Training Panel 录制数据集、管理训练任务

---

## 2. 功能点目的

### 2.1 Web 端功能模块

```
┌─────────────────────────────────────────────────────────────┐
│                        Web UI 架构                          │
├─────────────────────────────────────────────────────────────┤
│  Dashboard Tab    → 系统健康状态、组件状态、实时统计         │
│  Hardware Tab     → 3×3 天线阵列可视化、CSI 数据展示         │
│  Live Demo Tab    → 姿态检测实时流、模型控制、A/B 对比       │
│  Sensing Tab      → 3D 高斯点云信号场、RSSI 趋势、分类结果   │
│  Training Tab     → 数据录制、模型训练、.rvf 文件管理        │
│  Architecture Tab → 系统架构静态展示                        │
│  Performance Tab  → 性能指标静态展示                        │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 移动端功能模块

```
┌─────────────────────────────────────────────────────────────┐
│                     Mobile UI 架构                          │
├─────────────────────────────────────────────────────────────┤
│  Live Screen      → 3D 实时可视化 (WebView 嵌入 Gaussian)    │
│  Vitals Screen    → 呼吸/心率仪表盘、RSSI 历史、分类置信度   │
│  Zones Screen     → 楼层平面图、occupancy 热力图            │
│  MAT Screen       → 灾难响应地图、幸存者计数、警报列表       │
│  Settings Screen  → 服务器配置、主题切换、RSSI 扫描开关      │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 关键功能详解

#### 2.3.1 数据源自动切换

系统支持四种数据源状态的无缝切换：

| 状态 | 触发条件 | UI 表现 |
|------|----------|---------|
| `live` | WebSocket 连接成功且收到 ESP32 数据 | 绿色 "LIVE" 标识 |
| `server-simulated` | 服务器运行但无硬件，返回模拟数据 | 黄色 "SIMULATED" 标识 |
| `reconnecting` | WebSocket 断开，正在重连 | 橙色 "RECONNECTING" 标识 |
| `simulated` | 重连耗尽，客户端本地模拟 | 红色 "OFFLINE" 标识 |

#### 2.3.2 3D 高斯点云渲染

- **技术**: Three.js Points + 自定义 ShaderMaterial
- **数据**: 20×20 网格的信号场强度值 (0-1)
- **视觉映射**: 
  - 蓝色 (安静) → 青色 → 绿色 (存在) → 黄色 → 红色 (活跃运动)
  - 点大小: 随信号方差动态调整
  - 透明度: 随分类置信度调整

#### 2.3.3 姿态检测模式

支持两种姿态估计模式：

1. **Signal-Derived**: 直接从 CSI 特征推导关键点 (无需模型)
2. **Model Inference**: 使用训练好的神经网络模型 (.rvf 文件)

---

## 3. 具体技术实现

### 3.1 关键技术栈

#### Web 端

| 技术 | 用途 | 版本/来源 |
|------|------|-----------|
| Vanilla JS (ES2020+) | 核心逻辑 | Native |
| Three.js | 3D 渲染 | r128 (CDN) |
| WebSocket | 实时数据流 | Native API |
| CSS3 | 样式、动画 | Native |

#### 移动端

| 技术 | 用途 | 版本 |
|------|------|------|
| React Native | 跨平台框架 | 0.83.2 |
| Expo | 开发/构建工具 | ~55.0.4 |
| TypeScript | 类型安全 | ~5.9.2 |
| Zustand | 状态管理 | ^5.0.11 |
| React Navigation | 页面导航 | ^7.1.31 |
| React Native WebView | 嵌入 3D 渲染 | 13.16.0 |
| react-native-reanimated | 动画 | 4.2.1 |
| victory-native | 图表 | ^41.20.2 |

### 3.2 关键流程

#### 3.2.1 WebSocket 连接与重连流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────────┐
│   connect   │────→│  onopen     │────→│ 状态=connected  │
└─────────────┘     └─────────────┘     └─────────────────┘
       │
       ↓ 失败
┌─────────────┐     ┌─────────────────────────────────────┐
│ schedule    │────→│ 指数退避重连: 1s, 2s, 4s, 8s, 16s   │
│ reconnect   │     │ 最大重试: 20 次 (sensing) / 10 次   │
└─────────────┘     │ 重试耗尽 → 切换到 simulation 模式   │
                    └─────────────────────────────────────┘
```

**关键代码路径**:
- Web: `ui/services/websocket.service.js` (通用), `ui/services/sensing.service.js` (感知专用)
- Mobile: `ui/mobile/src/services/ws.service.ts`

#### 3.2.2 数据流处理流程

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  WebSocket   │───→│  JSON Parse  │───→│  sensingStore│───→│  UI 组件     │
│  原始数据    │    │  验证        │    │  状态更新    │    │  重渲染      │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                                              │
                                              ↓
                                       ┌──────────────┐
                                       │ RingBuffer   │
                                       │ RSSI 历史    │
                                       └──────────────┘
```

#### 3.2.3 模拟数据生成流程

当服务器不可用时，客户端自动生成模拟数据：

```javascript
// 核心算法 (ui/mobile/src/services/simulation.service.ts)
function generateSimulatedData(timeMs) {
  const t = timeMs / 1000;
  
  // 基础 RSSI 波动
  const baseRssi = RSSI_BASE_DBM + Math.sin(t * 0.5) * RSSI_AMPLITUDE_DBM;
  
  // 方差 (模拟人体存在)
  const variance = VARIANCE_BASE + Math.sin(t * 0.1) * VARIANCE_AMPLITUDE;
  
  // 运动频带 (模拟动作)
  const motionBand = MOTION_BAND_MIN + Math.abs(Math.sin(t * 0.3)) * MOTION_BAND_AMPLITUDE;
  
  // 呼吸频带 (模拟呼吸)
  const breathingBand = BREATHING_BAND_MIN + Math.abs(Math.sin(t * 0.05)) * BREATHING_BAND_AMPLITUDE;
  
  // 20×20 信号场网格
  const values = generateSignalField(grid, bodyX, bodyY, motionBand);
  
  return { type: 'sensing_update', nodes, features, classification, signal_field };
}
```

### 3.3 数据结构

#### 3.3.1 SensingFrame (核心数据帧)

```typescript
// ui/mobile/src/types/sensing.ts
interface SensingFrame {
  type?: string;              // "sensing_update"
  timestamp?: number;         // 毫秒时间戳
  source?: string;            // "esp32" | "simulated"
  nodes: SensingNode[];       // ESP32 节点数组
  features: FeatureSet;       // 信号特征
  classification: Classification;  // 分类结果
  signal_field: SignalField;  // 3D 信号场
  vital_signs?: VitalsData;   // 生命体征
  pose_keypoints?: [...];     // 姿态关键点
  persons?: PersonDetection[];// 检测到的人员
}

interface FeatureSet {
  mean_rssi: number;          // 平均信号强度 (dBm)
  variance: number;           // 方差 (人体存在指标)
  motion_band_power: number;  // 运动频带功率
  breathing_band_power: number; // 呼吸频带功率
  spectral_entropy: number;   // 频谱熵
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}
```

#### 3.3.2 状态管理结构 (Zustand)

```typescript
// ui/mobile/src/stores/poseStore.ts
interface PoseState {
  connectionStatus: 'disconnected' | 'connecting' | 'connected' | 'simulated';
  isSimulated: boolean;
  lastFrame: SensingFrame | null;
  rssiHistory: number[];      // 最近 60 个 RSSI 值
  features: FeatureSet | null;
  classification: Classification | null;
  signalField: SignalField | null;
  messageCount: number;
  uptimeStart: number | null;
}
```

### 3.4 协议与通信

#### 3.4.1 WebSocket 协议

**连接端点**:
- Web: `ws://{host}/ws/sensing` (自动从页面 origin 推导)
- Mobile: `ws://{host}/ws/sensing`

**消息格式**:
```json
{
  "type": "sensing_update",
  "timestamp": 1712304000000,
  "source": "esp32",
  "nodes": [{"node_id": 1, "rssi_dbm": -45, "position": [2, 0, 1.5]}],
  "features": {
    "mean_rssi": -45.2,
    "variance": 2.5,
    "motion_band_power": 0.15,
    "breathing_band_power": 0.08
  },
  "classification": {
    "motion_level": "active",
    "presence": true,
    "confidence": 0.85
  },
  "signal_field": {
    "grid_size": [20, 1, 20],
    "values": [0.1, 0.2, ...]  // 400 个浮点数
  }
}
```

#### 3.4.2 REST API 端点

```
GET  /api/v1/status              → 服务器状态
GET  /api/v1/pose/current        → 当前姿态
GET  /api/v1/pose/frames?limit=N → 历史帧
GET  /api/v1/pose/zones          → 区域配置
GET  /health/live                → 存活检查
GET  /health/health              → 系统健康
```

### 3.5 命令与脚本

#### 3.5.1 Web 端启动

```bash
# ui/start-ui.sh
python -m http.server 3000
```

服务启动在 `:3000`，与后端 `:8000` 分离避免冲突。

#### 3.5.2 Mobile 端启动

```bash
cd ui/mobile
npm start          # Expo 开发服务器
npm run android    # Android 模拟器/设备
npm run ios        # iOS 模拟器/设备
npm run web        # Web 预览
npm test           # Jest 测试
```

---

## 4. 关键代码路径与文件引用

### 4.1 Web 端核心文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `ui/app.js` | 应用入口、服务初始化 | `WiFiDensePoseApp` |
| `ui/config/api.config.js` | API 配置、URL 构建 | `API_CONFIG`, `buildApiUrl`, `buildWsUrl` |
| `ui/services/websocket.service.js` | 通用 WebSocket 管理 | `WebSocketService`, `wsService` |
| `ui/services/sensing.service.js` | 感知数据专用服务 | `SensingService`, `sensingService` |
| `ui/services/api.service.js` | REST API 封装 | `ApiService`, `apiService` |
| `ui/services/health.service.js` | 健康检查轮询 | `HealthService`, `healthService` |
| `ui/components/TabManager.js` | 标签页切换管理 | `TabManager` |
| `ui/components/DashboardTab.js` | 仪表盘标签页 | `DashboardTab` |
| `ui/components/SensingTab.js` | 感知可视化标签页 | `SensingTab` |
| `ui/components/LiveDemoTab.js` | 实时演示标签页 | `LiveDemoTab` |
| `ui/components/gaussian-splats.js` | 3D 高斯点云渲染 | `GaussianSplatRenderer` |
| `ui/utils/backend-detector.js` | 后端可用性检测 | `BackendDetector`, `backendDetector` |

### 4.2 Mobile 端核心文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `ui/mobile/App.tsx` | 应用根组件 | `App` (default) |
| `ui/mobile/src/services/api.service.ts` | Axios API 封装 | `ApiService`, `apiService` |
| `ui/mobile/src/services/ws.service.ts` | WebSocket 管理 | `WsService`, `wsService` |
| `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成 | `generateSimulatedData` |
| `ui/mobile/src/services/rssi.service.ts` | WiFi RSSI 扫描 | `RssiService`, `rssiService` |
| `ui/mobile/src/stores/poseStore.ts` | 姿态状态管理 | `usePoseStore` |
| `ui/mobile/src/stores/settingsStore.ts` | 设置持久化 | `useSettingsStore` |
| `ui/mobile/src/stores/matStore.ts` | MAT 事件管理 | `useMatStore` |
| `ui/mobile/src/navigation/MainTabs.tsx` | 底部导航栏 | `MainTabs` |
| `ui/mobile/src/screens/LiveScreen/index.tsx` | 实时可视化页面 | `LiveScreen` |
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | 生命体征页面 | `VitalsScreen` |
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | 区域热力图页面 | `ZonesScreen` |
| `ui/mobile/src/screens/MATScreen/index.tsx` | 灾难响应页面 | `MATScreen` |
| `ui/mobile/src/hooks/usePoseStream.ts` | 数据流 Hook | `usePoseStream` |

### 4.3 3D 渲染实现细节

**Shader 代码** (`ui/components/gaussian-splats.js`):

```glsl
// Vertex Shader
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

// Fragment Shader
varying vec3  vColor;
varying float vOpacity;

void main() {
  float dist = length(gl_PointCoord - vec2(0.5));
  if (dist > 0.5) discard;
  float alpha = smoothstep(0.5, 0.2, dist) * vOpacity;
  gl_FragColor = vec4(vColor, alpha);
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 运行时依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| WiFi DensePose Backend | 必需 | 提供 `/api/v1/*` REST API 和 `/ws/sensing` WebSocket |
| ESP32 Hardware | 可选 | 真实数据源，无则使用模拟数据 |
| Three.js (CDN) | Web 必需 | 3D 渲染库，动态加载 |
| React Native | Mobile 必需 | 跨平台运行时 |

#### 开发依赖

| 依赖 | 用途 |
|------|------|
| Expo CLI | Mobile 开发/构建/发布 |
| Jest | 单元测试 |
| ESLint | 代码规范 |
| TypeScript | 类型检查 |

### 5.2 与其他目录的交互

```
┌─────────────────────────────────────────────────────────────────┐
│                        项目交互图                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────┐      HTTP/WebSocket       ┌──────────────┐      │
│   │   ui/    │◄─────────────────────────►│  v1/ (后端)  │      │
│   │          │      /api/v1/*            │  Python API  │      │
│   │          │      /ws/sensing          │              │      │
│   └──────────┘                           └──────────────┘      │
│         │                                                           │
│         │ 读取配置                        ┌──────────────┐      │
│         └───────────────────────────────►│ firmware/    │      │
│                                          │ ESP32 固件   │      │
│                                          └──────────────┘      │
│                                                                 │
│   注: ui/ 与 wifi_densepose/ (Python 包) 无直接代码依赖，       │
│       仅通过 HTTP/WebSocket 协议交互。                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 配置依赖

**Web 端配置** (`ui/config/api.config.js`):
- `BASE_URL`: 自动从 `window.location.origin` 推导
- `WS_CONFIG`: 重连延迟、心跳间隔、最大重试次数

**Mobile 端配置** (`ui/mobile/src/constants/`):
- `api.ts`: API 路径常量
- `websocket.ts`: WebSocket 配置
- `simulation.ts`: 模拟数据参数

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **WebSocket 连接不稳定** | 高 | 已实现指数退避重连，最大 20 次重试 |
| **Three.js CDN 加载失败** | 高 | 需要离线降级方案 (当前无) |
| **内存泄漏 (Mobile)** | 中 | WebView 未正确释放，需验证 dispose 调用 |
| **模拟数据与真实数据差异** | 中 | 模拟算法需定期与真实数据校准 |
| **RSSI 扫描权限 (Mobile)** | 中 | Android/iOS 需要位置权限，用户可能拒绝 |

### 6.2 边界条件

1. **最大节点数**: 代码中 `NODE_MARKER_COLORS` 支持 8 色循环，暗示设计上限 8 个 ESP32 节点
2. **RSSI 历史**: `MAX_RSSI_HISTORY = 60`，约 60 秒历史 (假设 1Hz 采样)
3. **信号场网格**: 固定 20×20 = 400 点，不支持动态调整
4. **重连超时**: WebSocket 连接超时 10 秒，可能不适用于弱网环境

### 6.3 改进建议

#### 短期 (1-2 周)

1. **添加离线模式支持**
   - 将 Three.js 打包到本地，避免 CDN 依赖
   - 添加 Service Worker 缓存静态资源

2. **优化重连策略**
   - 根据网络类型 (WiFi/4G/5G) 动态调整重连参数
   - 添加网络状态监听 (`navigator.onLine`)

3. **增强错误处理**
   - 添加用户友好的错误提示 (当前仅控制台输出)
   - 添加重试按钮和手动刷新机制

#### 中期 (1-2 月)

1. **性能优化**
   - 3D 渲染使用 InstancedMesh 替代 Points (提升 10x 性能)
   - 信号场数据使用 Web Worker 解码
   - 添加 FPS 监控和自动降级 (高负载时降低网格精度)

2. **代码重构**
   - Web 端引入 TypeScript (与 Mobile 保持一致)
   - 提取共享类型定义到独立包 (`@wifi-densepose/types`)
   - 统一 Web/Mobile 的模拟数据生成逻辑

3. **测试覆盖**
   - 添加 E2E 测试 (Playwright for Web, Detox for Mobile)
   - 添加可视化回归测试

#### 长期 (3-6 月)

1. **功能增强**
   - 支持多房间/多楼层 3D 导航
   - 添加历史数据回放功能
   - 支持自定义着色器配置

2. **架构演进**
   - 考虑使用 WebRTC 替代 WebSocket (降低延迟)
   - 探索 WebAssembly 用于信号处理
   - 添加 PWA 支持 (离线访问、推送通知)

3. **可访问性**
   - 添加屏幕阅读器支持 (ARIA 标签)
   - 支持高对比度模式
   - 添加键盘导航支持

### 6.4 技术债务

| 位置 | 问题 | 优先级 |
|------|------|--------|
| `ui/components/LiveDemoTab.js` | 1887 行，职责过多 | 高 |
| `ui/services/websocket.service.js` | 与 `sensing.service.js` 部分逻辑重复 | 中 |
| Web 端 | 无类型定义，维护困难 | 中 |
| Mobile | `any` 类型滥用 (如 `event.nativeEvent.data`) | 低 |

---

## 附录: 文件清单

### Web 端完整文件树

```
ui/
├── app.js                    # 应用入口
├── index.html                # 主页面
├── start-ui.sh               # 启动脚本
├── viz.html                  # 独立可视化页面
├── observatory.html          # 观测站页面
├── pose-fusion.html          # 姿态融合页面
├── config/
│   └── api.config.js         # API 配置
├── services/
│   ├── api.service.js        # REST API
│   ├── websocket.service.js  # WebSocket 管理
│   ├── sensing.service.js    # 感知数据服务
│   ├── health.service.js     # 健康检查
│   ├── pose.service.js       # 姿态服务
│   ├── stream.service.js     # 流服务
│   ├── model.service.js      # 模型管理
│   └── training.service.js   # 训练服务
├── components/
│   ├── TabManager.js         # 标签管理
│   ├── DashboardTab.js       # 仪表盘
│   ├── SensingTab.js         # 感知可视化
│   ├── LiveDemoTab.js        # 实时演示
│   ├── HardwareTab.js        # 硬件配置
│   ├── TrainingPanel.js      # 训练面板
│   ├── ModelPanel.js         # 模型面板
│   ├── gaussian-splats.js    # 3D 渲染
│   └── PoseDetectionCanvas.js # 姿态画布
├── utils/
│   ├── backend-detector.js   # 后端检测
│   └── mock-server.js        # 模拟服务器
└── tests/
    ├── test-runner.html
    └── integration-test.html
```

### Mobile 端完整文件树

```
ui/mobile/
├── App.tsx                   # 根组件
├── package.json              # 依赖配置
├── app.config.ts             # Expo 配置
├── src/
│   ├── services/
│   │   ├── api.service.ts    # REST API
│   │   ├── ws.service.ts     # WebSocket
│   │   ├── simulation.service.ts # 模拟数据
│   │   └── rssi.service.*.ts # 平台特定 RSSI
│   ├── stores/
│   │   ├── poseStore.ts      # 姿态状态
│   │   ├── settingsStore.ts  # 设置状态
│   │   └── matStore.ts       # MAT 状态
│   ├── screens/
│   │   ├── LiveScreen/       # 实时页面
│   │   ├── VitalsScreen/     # 生命体征
│   │   ├── ZonesScreen/      # 区域热力图
│   │   ├── MATScreen/        # 灾难响应
│   │   └── SettingsScreen/   # 设置
│   ├── components/           # 共享组件
│   ├── hooks/                # 自定义 Hooks
│   ├── navigation/           # 导航配置
│   ├── theme/                # 主题配置
│   ├── types/                # TypeScript 类型
│   ├── constants/            # 常量定义
│   └── utils/                # 工具函数
└── e2e/                      # E2E 测试配置
```

---

*报告结束*
