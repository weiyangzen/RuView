# UI 目录深度研究文档

> 研究范围：`/home/sansha/Github/RuView/ui/` 及其子目录
> 研究时间：2026-04-05
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 整体定位

UI 目录是 **RuView WiFi DensePose 系统** 的前端展示层，负责：
- **数据可视化**：将后端 sensing-server 传来的 CSI (Channel State Information) 数据转换为人类可理解的视觉呈现
- **实时监控**：提供实时姿态检测、生命体征监测、区域占用分析等功能
- **多平台支持**：
  - Web 端（桌面浏览器）
  - 移动端（React Native / Expo 跨平台应用）
  - 独立可视化工具（Observatory 3D 场景、Pose Fusion 双模态融合演示）

### 1.2 核心使用场景

| 场景 | 描述 | 对应模块 |
|------|------|----------|
| 实时姿态检测 | 通过 WebSocket 接收人体关键点数据，渲染骨骼动画 | `LiveDemoTab`, `PoseDetectionCanvas` |
| 生命体征监测 | 显示呼吸频率、心率代理、运动等级 | `VitalsScreen` (mobile) |
| 区域占用热力图 | 2D 平面热力图展示人员分布 | `ZonesScreen` |
| 灾害救援协调 | MAT (Mission Awareness Tool) 界面， survivors 追踪 | `MATScreen` |
| 3D 场景可视化 | Three.js 驱动的房间级 3D 可视化 | `observatory/` |
| 双模态融合 | 视频 + CSI 信号融合的姿态估计演示 | `pose-fusion/` |

---

## 2. 功能点目的

### 2.1 Web 端核心功能 (`ui/` 根目录)

#### 2.1.1 Tab 导航系统 (`TabManager.js`)
- **目的**：管理多标签页界面切换
- **关键特性**：
  - 懒加载支持（Training tab 动态导入）
  - Tab 状态持久化
  - 禁用/隐藏特定标签能力

#### 2.1.2 Dashboard 监控面板 (`DashboardTab.js`)
- **目的**：系统健康状态与实时统计
- **核心指标**：
  - CPU/内存/磁盘使用率
  - API 健康状态
  - 人员检测数量、平均置信度
  - 数据源状态（ESP32 真实硬件 / 服务器模拟 / 客户端回退）

#### 2.1.3 实时演示面板 (`LiveDemoTab.js`)
- **目的**：主姿态检测可视化界面
- **功能模块**：
  - **模型控制**：加载/卸载 `.rvf` 模型，LoRA 配置
  - **A/B 对比**：Signal-Derived vs Model-Inference 对比视图
  - **训练快捷面板**：60秒快速录制
  - **数据源指示器**：实时显示数据来源类型

#### 2.1.4 姿态检测画布 (`PoseDetectionCanvas.js`)
- **目的**：Canvas 2D 渲染人体姿态
- **渲染模式**：
  - `skeleton`：骨骼连线模式
  - `keypoints`：关键点模式
  - `heatmap`：热力图模式
  - `dense`：稠密分割模式
- **高级特性**：
  - 姿态轨迹拖尾（Trail）
  - 客户端平滑（Lerp 插值）
  - Demo 动画（行走/挥手/舞蹈）

### 2.2 移动端核心功能 (`ui/mobile/`)

#### 2.2.1 状态管理架构
基于 **Zustand** 的轻量级状态管理：

| Store | 职责 | 持久化 |
|-------|------|--------|
| `poseStore` | 连接状态、最新帧数据、RSSI 历史 | 否 |
| `settingsStore` | 服务器 URL、主题、RSSI 扫描开关 | 是 (AsyncStorage) |
| `matStore` | 幸存者列表、警报、事件 | 否 |

#### 2.2.2 核心 Hooks

| Hook | 功能 |
|------|------|
| `usePoseStream` | 自动连接 WebSocket，订阅数据流 |
| `useServerReachability` | 服务器可达性检测 |
| `useRssiScanner` | 原生 WiFi RSSI 扫描（iOS/Android） |

#### 2.2.3 屏幕组件

| 屏幕 | 功能描述 |
|------|----------|
| `VitalsScreen` | 呼吸/心率仪表盘、RSSI 历史折线图、分类置信度 |
| `ZonesScreen` | 2D 平面热力图、人员位置标记 |
| `MATScreen` | WebView 嵌入 MAT 工具、幸存者计数器 |
| `LiveScreen` | Gaussian Splat 3D 可视化 |
| `SettingsScreen` | 服务器配置、主题切换、RSSI 开关 |

### 2.3 3D 可视化 (`ui/observatory/`)

**Observatory** 是基于 Three.js 的房间级 3D 可视化系统：

- **人物池**：4 个人体线框模型，支持 7 种姿态（站立/行走/躺卧/坐姿/跌倒/运动/手势/蹲下）
- **场景道具**：椅子、瑜伽垫、门、碎石墙、屏幕、桌子
- **视觉效果**：
  - 点阵雾气（Dot Matrix Mist）
  - 粒子轨迹（Particle Trail）
  - WiFi 信号波纹
  - 信号场热力点阵
  - 反射地板
- **数据接入**：自动探测 `/ws/sensing` WebSocket，支持实时/演示模式切换

### 2.4 双模态融合 (`ui/pose-fusion/`)

**Pose Fusion** 演示视频 + CSI 信号融合的姿态估计：

- **输入**：Web 摄像头视频流 + CSI 模拟器/实时数据
- **处理流程**：
  ```
  Video → CNN Embedder (56x56 → 128-dim)
  CSI   → CSI Simulator → Pseudo Image → CNN Embedder (56x56 → 128-dim)
  → Fusion Engine (attention-based) → Pose Decoder → Skeleton
  ```
- **WASM 加速**：可选 RuVector WASM 后端加速 CNN 推理

---

## 3. 具体技术实现

### 3.1 WebSocket 通信协议

#### 3.1.1 连接管理 (`websocket.service.js` / `ws.service.ts`)

**连接状态机**：
```
disconnected → connecting → connected
                    ↓
              reconnecting → simulated (fallback)
```

**重连策略**：
- 指数退避： delays = [1000, 2000, 4000, 8000, 16000, 30000] ms
- 最大重连次数：20 次（移动端）/ 10 次（Web）
- 模拟回退：5 次失败后启动客户端模拟数据

**心跳机制**：
- 30 秒间隔 Ping/Pong
- 连接超时：10 秒

#### 3.1.2 消息格式

**SensingFrame 数据结构**（TypeScript 定义）：
```typescript
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'esp32' | 'simulated' | 'wifi';
  nodes: SensingNode[];           // ESP32 节点数据
  features: FeatureSet;           // CSI 特征提取
  classification: Classification; // 运动等级分类
  signal_field: SignalField;      // 2D/3D 信号场
  vital_signs?: VitalsData;       // 生命体征
  persons?: PersonDetection[];    // 检测到的人员
}
```

**FeatureSet 特征集**：
- `mean_rssi`: 平均信号强度 (dBm)
- `variance`: 信号方差（存在检测指标）
- `motion_band_power`: 运动频带能量
- `breathing_band_power`: 呼吸频带能量
- `spectral_entropy`: 频谱熵

**Classification 分类结果**：
- `motion_level`: 'absent' | 'present_still' | 'active'
- `presence`: boolean
- `confidence`: 0-1 置信度

### 3.2 数据模拟系统

#### 3.2.1 模拟数据生成 (`simulation.service.ts` / `sensing.service.js`)

**高斯分布信号场生成**：
```typescript
// 人员位置使用高斯 blob
value += gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);
```

**生命体征模拟**：
- 呼吸频率：12-20 BPM 正弦波动
- 心率代理：60-100 BPM 正弦波动
- 信号质量：随时间轻微抖动

#### 3.2.2 数据源状态管理

| 数据源 | 描述 | 触发条件 |
|--------|------|----------|
| `live` | ESP32 真实硬件 | WebSocket 连接且服务器 source=esp32 |
| `server-simulated` | 服务器模拟数据 | 服务器运行但无硬件 |
| `reconnecting` | 重连中 | WebSocket 断开，尝试重连 |
| `simulated` | 客户端回退 | 最大重连次数耗尽 |

### 3.3 姿态渲染系统

#### 3.3.1 坐标系转换

**关键点评分坐标映射**（`pose-renderer.js`）：
```javascript
scaleX(x) {
  // 归一化坐标 (0-1) → Canvas 像素坐标
  if (x > 1) {
    return (x / 800) * this.canvas.width;  // 原始 800px 参考系
  }
  return x * this.canvas.width;
}
```

#### 3.3.2 平滑算法

**客户端 Lerp 平滑**（减少抖动）：
```javascript
_lerpAlpha = 0.25;  // 平滑系数

_getSmoothedKeypoints(personIdx, keypoints) {
  const smoothed = keypoints.map((kp, i) => ({
    ...kp,
    x: this._lerp(prev[i].x, kp.x, alpha),
    y: this._lerp(prev[i].y, kp.y, alpha),
  }));
}
```

#### 3.3.3 渲染模式实现

| 模式 | 实现方式 |
|------|----------|
| Skeleton | 使用 COCO 格式 17 关键点，按预定义骨骼连接绘制线段 |
| Keypoints | 大圆点标记关键点，带颜色编码区分身体部位 |
| Heatmap | 每个关键点生成径向渐变高斯 blob |
| Dense | 身体部位分组（头/躯干/四肢），填充多边形区域 |

### 3.4 移动端原生功能

#### 3.4.1 RSSI 扫描服务

**平台特定实现**：
- `rssi.service.ios.ts`: iOS 原生桥接
- `rssi.service.android.ts`: Android 原生桥接
- `rssi.service.web.ts`: Web 平台占位符

**统一接口**：
```typescript
interface RssiService {
  scan(): Promise<RssiScanResult[]>;
  requestPermissions(): Promise<boolean>;
}
```

#### 3.4.2 WebView 桥接 (`useMatBridge.ts`)

**MAT 工具通信协议**：
```typescript
// WebView → React Native
postMessage(JSON.stringify({
  type: 'SURVIVOR_DETECTED' | 'ALERT_GENERATED',
  payload: { ... }
}));

// React Native → WebView
webViewRef.current.injectJavaScript(`
  window.postMessage(${JSON.stringify({
    type: 'FRAME_UPDATE',
    payload: sensingFrame
  })}, '*');
`);
```

### 3.5 3D 渲染技术 (`observatory/`)

#### 3.5.1 Three.js 场景架构

```
Scene
├── NebulaBackground (粒子星空)
├── Room (网格地板 + 线框房间)
├── Router (WiFi 路由器模型 + LED)
├── FigurePool ×4 (人体线框)
├── ScenarioProps (场景道具)
├── DotMatrixMist (点阵雾气 - ShaderMaterial)
├── ParticleTrail (粒子轨迹 - ShaderMaterial)
├── WifiWaves (信号波纹)
└── SignalField (信号场点阵)
```

#### 3.5.2 自定义 Shader

**点阵雾气 Vertex Shader**：
```glsl
attribute float alpha;
varying float vAlpha;
void main() {
  vAlpha = alpha;
  vec4 mv = modelViewMatrix * vec4(position, 1.0);
  gl_PointSize = 3.0 * (200.0 / -mv.z);
  gl_Position = projectionMatrix * mv;
}
```

**Fragment Shader**：
```glsl
uniform vec3 uColor;
varying float vAlpha;
void main() {
  float d = length(gl_PointCoord - 0.5);
  if (d > 0.5) discard;
  float edge = smoothstep(0.5, 0.2, d);
  gl_FragColor = vec4(uColor, edge * vAlpha);
}
```

#### 3.5.3 后处理管线

- **Bloom**：Unreal Bloom Pass
- **Vignette**：暗角效果
- **Film Grain**：胶片颗粒
- **Chromatic Aberration**：色差效果

### 3.6 API 配置与路由

#### 3.6.1 端点定义 (`api.config.js`)

```javascript
ENDPOINTS: {
  POSE: {
    CURRENT: '/api/v1/pose/current',
    ANALYZE: '/api/v1/pose/analyze',
    ZONE_OCCUPANCY: '/api/v1/pose/zones/{zone_id}/occupancy',
    ZONES_SUMMARY: '/api/v1/pose/zones/summary',
    HISTORICAL: '/api/v1/pose/historical',
  },
  STREAM: {
    WS_POSE: '/api/v1/stream/pose',
    WS_EVENTS: '/api/v1/stream/events',
  },
  HEALTH: {
    SYSTEM: '/health/health',
    READY: '/health/ready',
    LIVE: '/health/live',
  }
}
```

#### 3.6.2 URL 构建器

**动态参数替换**：
```javascript
function buildApiUrl(endpoint, params = {}) {
  // 替换路径参数 {zone_id}
  Object.keys(params).forEach(key => {
    if (url.includes(`{${key}}`)) {
      url = url.replace(`{${key}}`, params[key]);
      delete params[key];
    }
  });
  // 添加查询参数
  const queryParams = new URLSearchParams(params);
  return url + `?${queryParams.toString()}`;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 Web 端核心文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `app.js` | 应用入口，服务初始化 | `WiFiDensePoseApp` |
| `config/api.config.js` | API 端点配置 | `API_CONFIG`, `buildApiUrl`, `buildWsUrl` |
| `services/websocket.service.js` | WebSocket 管理 | `WebSocketService`, `wsService` |
| `services/pose.service.js` | 姿态数据服务 | `PoseService`, `poseService` |
| `services/sensing.service.js` | Sensing 数据服务 | `SensingService`, `sensingService` |
| `components/LiveDemoTab.js` | 实时演示主界面 | `LiveDemoTab` |
| `components/PoseDetectionCanvas.js` | 姿态渲染画布 | `PoseDetectionCanvas` |
| `components/DashboardTab.js` | 仪表板 | `DashboardTab` |
| `utils/pose-renderer.js` | 2D 渲染引擎 | `PoseRenderer` |

### 4.2 移动端核心文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `mobile/src/services/ws.service.ts` | WebSocket 服务 | `WsService`, `wsService` |
| `mobile/src/services/api.service.ts` | HTTP API 服务 | `ApiService`, `apiService` |
| `mobile/src/services/simulation.service.ts` | 模拟数据生成 | `generateSimulatedData` |
| `mobile/src/stores/poseStore.ts` | 姿态状态管理 | `usePoseStore` |
| `mobile/src/stores/settingsStore.ts` | 设置状态管理 | `useSettingsStore` |
| `mobile/src/hooks/usePoseStream.ts` | 数据流 Hook | `usePoseStream` |
| `mobile/src/screens/VitalsScreen/index.tsx` | 生命体征界面 | `VitalsScreen` |
| `mobile/src/screens/ZonesScreen/index.tsx` | 区域热力图 | `ZonesScreen` |
| `mobile/src/screens/MATScreen/index.tsx` | MAT 工具 | `MATScreen` |
| `mobile/src/types/sensing.ts` | 类型定义 | `SensingFrame`, `FeatureSet`, `Classification` |

### 4.3 3D 可视化文件

| 文件路径 | 职责 |
|----------|------|
| `observatory/js/main.js` | Three.js 场景主控制器 |
| `observatory/js/figure-pool.js` | 人体线框对象池 |
| `observatory/js/pose-system.js` | 姿态系统（7种姿态） |
| `observatory/js/hud-controller.js` | HUD 控制器 |
| `observatory/js/scenario-props.js` | 场景道具管理 |

### 4.4 双模态融合文件

| 文件路径 | 职责 |
|----------|------|
| `pose-fusion/js/main.js` | 主循环与管线编排 |
| `pose-fusion/js/video-capture.js` | 摄像头捕获与预处理 |
| `pose-fusion/js/csi-simulator.js` | CSI 数据模拟/实时接入 |
| `pose-fusion/js/cnn-embedder.js` | CNN 特征提取 |
| `pose-fusion/js/fusion-engine.js` | 双模态融合引擎 |
| `pose-fusion/js/pose-decoder.js` | 姿态解码器 |
| `pose-fusion/js/canvas-renderer.js` | Canvas 渲染 |

### 4.5 测试文件

| 文件路径 | 测试范围 |
|----------|----------|
| `tests/test-runner.js` | Web 端单元测试与集成测试 |
| `mobile/src/__tests__/services/ws.service.test.ts` | WebSocket 服务测试 |
| `mobile/src/__tests__/stores/poseStore.test.ts` | 状态管理测试 |
| `mobile/src/__tests__/hooks/usePoseStream.test.ts` | Hook 测试 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 Web 端依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| Three.js | r128+ | 3D 渲染 (Observatory) |
| OrbitControls | Three.js addon | 相机控制 |

#### 5.1.2 移动端依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| React | 19.2.0 | UI 框架 |
| React Native | 0.83.2 | 跨平台原生 |
| Expo | ~55.0.4 | 开发工具链 |
| Zustand | ^5.0.11 | 状态管理 |
| Axios | ^1.13.6 | HTTP 客户端 |
| react-native-reanimated | 4.2.1 | 动画 |
| react-native-webview | 13.16.0 | WebView 组件 |
| react-native-wifi-reborn | ^4.13.6 | WiFi RSSI 扫描 |
| victory-native | ^41.20.2 | 图表 |
| three | ^0.183.2 | 3D 渲染 |

### 5.2 后端服务交互

#### 5.2.1 服务发现流程

```
1. 探测 /health 端点
   ↓
2. 若可用，建立 WebSocket 连接 /ws/sensing
   ↓
3. 查询 /api/v1/status 确定数据源类型
   ↓
4. 开始接收 SensingFrame 数据
```

#### 5.2.2 降级策略

| 层级 | 条件 | 行为 |
|------|------|------|
| L1 | 服务器可达，ESP32 连接 | 真实数据流 |
| L2 | 服务器可达，无 ESP32 | 服务器模拟数据 |
| L3 | 服务器不可达 | 客户端模拟数据 |

### 5.3 原生模块交互

#### 5.3.1 iOS 桥接

```typescript
// rssi.service.ios.ts
import { NativeModules } from 'react-native';
const { WifiManager } = NativeModules;

async scan(): Promise<RssiScanResult[]> {
  return WifiManager.scanNetworks();
}
```

#### 5.3.2 Android 桥接

```typescript
// rssi.service.android.ts
import { NativeModules, PermissionsAndroid } from 'react-native';
const { WifiManager } = NativeModules;

async requestPermissions(): Promise<boolean> {
  const result = await PermissionsAndroid.request(
    PermissionsAndroid.PERMISSIONS.ACCESS_FINE_LOCATION
  );
  return result === PermissionsAndroid.RESULTS.GRANTED;
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 连接稳定性风险

**问题**：WebSocket 在弱网环境下频繁断开
- **影响**：用户体验中断，数据丢失
- **当前缓解**：指数退避重连 + 模拟数据回退
- **建议改进**：
  - 实现消息队列缓存，重连后补发
  - 添加连接质量评分，动态调整重连策略
  - 考虑使用 WebTransport 替代 WebSocket（更低延迟）

#### 6.1.2 内存泄漏风险

**问题**：长时间运行后内存增长
- **潜在点**：
  - `PoseRenderer._smoothedKeypoints` Map 无上限增长
  - `RingBuffer` 历史数据累积
  - Three.js 场景对象未正确释放
- **建议改进**：
  ```javascript
  // 添加人员离开检测，清理平滑缓存
  _cleanupStaleTracks(currentPersonIds) {
    for (const [id, _] of this._smoothedKeypoints) {
      if (!currentPersonIds.has(id)) {
        this._smoothedKeypoints.delete(id);
      }
    }
  }
  ```

#### 6.1.3 跨平台兼容性风险

**问题**：WebView 桥接在不同 RN 版本表现不一致
- **影响**：MAT 功能在部分设备失效
- **建议改进**：
  - 统一使用 `react-native-webview` 的 `window.ReactNativeWebView.postMessage`
  - 添加桥接健康检测机制

### 6.2 边界限制

#### 6.2.1 性能边界

| 指标 | 当前限制 | 瓶颈 |
|------|----------|------|
| 同时检测人数 | 10 人 | PoseService.config.maxPersons |
| 渲染帧率 | 30 FPS | Canvas 2D 性能 |
| RSSI 历史 | 60 点 | RingBuffer 容量 |
| 3D 场景人物 | 4 人 | FigurePool 固定大小 |

#### 6.2.2 功能边界

- **不支持**：多人身份识别（仅检测存在，不识别是谁）
- **不支持**：跨房间追踪（每个 zone 独立）
- **不支持**：离线模式数据持久化（仅实时流）

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一数据层**：
   - 当前 Web 端和移动端有独立的 WebSocket 实现
   - 建议抽取共享的 `@ruview/sensing-client` 包

2. **状态管理优化**：
   - 使用 React Query / SWR 替代部分 Zustand 逻辑
   - 实现乐观更新和后台同步

3. **测试覆盖**：
   - 当前测试主要集中在服务层
   - 建议添加 E2E 测试（Maestro 已配置但未充分利用）

#### 6.3.2 功能层面

1. **增强可视化**：
   - 添加时间轴回放功能
   - 支持导出检测视频
   - 3D 场景支持 VR 模式

2. **智能告警**：
   - 基于规则的告警（跌倒检测、长时间静止）
   - 告警抑制（避免重复通知）

3. **配置管理**：
   - 当前配置分散在多个文件
   - 建议集中配置中心，支持运行时热更新

#### 6.3.3 性能优化

1. **渲染优化**：
   ```javascript
   // 使用 OffscreenCanvas 在 Worker 中渲染
   const offscreen = canvas.transferControlToOffscreen();
   const worker = new Worker('renderer.worker.js');
   worker.postMessage({ canvas: offscreen }, [offscreen]);
   ```

2. **数据压缩**：
   - WebSocket 使用二进制格式（MessagePack）替代 JSON
   - 预计减少 30-40% 带宽

3. **懒加载**：
   - Observatory Three.js 场景按需加载
   - 减少初始 bundle 大小

---

## 7. 附录

### 7.1 目录结构总览

```
ui/
├── app.js                    # Web 应用入口
├── index.html                # 主 HTML
├── style.css                 # 全局样式
├── config/
│   └── api.config.js         # API 配置
├── services/                 # Web 端服务层
│   ├── websocket.service.js
│   ├── pose.service.js
│   ├── sensing.service.js
│   └── ...
├── components/               # Web 端组件
│   ├── LiveDemoTab.js
│   ├── PoseDetectionCanvas.js
│   └── ...
├── utils/                    # 工具函数
│   ├── pose-renderer.js
│   └── mock-server.js
├── tests/                    # Web 端测试
├── mobile/                   # React Native 应用
│   ├── src/
│   │   ├── services/         # 移动端服务
│   │   ├── screens/          # 屏幕组件
│   │   ├── components/       # 共享组件
│   │   ├── hooks/            # 自定义 Hooks
│   │   ├── stores/           # Zustand 状态
│   │   ├── types/            # TypeScript 类型
│   │   └── __tests__/        # 测试
│   └── package.json
├── observatory/              # Three.js 3D 可视化
│   ├── js/
│   └── css/
└── pose-fusion/              # 双模态融合演示
    ├── js/
    ├── css/
    └── pkg/                  # WASM 模块
```

### 7.2 关键配置项

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `WS_CONFIG.RECONNECT_DELAY` | 5000ms | WebSocket 重连延迟 |
| `WS_CONFIG.MAX_RECONNECT_ATTEMPTS` | 5 | 最大重连次数 |
| `confidenceThreshold` | 0.3 | 人员检测置信度阈值 |
| `maxPersons` | 10 | 最大检测人数 |
| `SIMULATION_TICK_INTERVAL_MS` | 500ms | 模拟数据生成间隔 |
| `MAX_RSSI_HISTORY` | 60 | RSSI 历史记录长度 |

---

*文档结束*
