# live_screen.yaml 研究文档

## 文件基本信息

- **文件路径**: `ui/mobile/e2e/live_screen.yaml`
- **文件类型**: Maestro E2E 测试配置（占位符）
- **关联目录**: `ui/mobile/src/screens/LiveScreen/`

---

## 场景与职责

`live_screen.yaml` 是 Maestro 移动 E2E 测试框架的测试用例占位文件，用于定义 **LiveScreen（实时可视化屏幕）** 的端到端测试流程。

### LiveScreen 屏幕职责

LiveScreen 是 WiFi-DensePose 移动应用的核心功能屏幕，负责：

1. **实时 3D 高斯泼溅渲染**：通过 WebView 加载 Gaussian Splatting 可视化组件，展示 WiFi CSI 信号场的人体姿态估计
2. **多模式状态显示**：支持 LIVE（实时连接）、SIM（模拟数据）、RSSI（仅信号强度）三种模式
3. **实时 HUD 信息展示**：FPS、RSSI、置信度、检测人数等关键指标
4. **连接状态管理**：WebSocket 连接状态的可视化反馈

---

## 功能点目的

### 1. 实时渲染功能

**目的**：将后端传来的 WiFi CSI 信号场数据以 3D 高斯泼溅形式可视化呈现

**关键特性**：
- 跨平台 WebView 实现（原生使用 `react-native-webview`，Web 平台使用动态导入）
- 支持错误边界和加载状态
- FPS 实时计算与显示

### 2. 多模式切换

**目的**：确保应用在不同网络环境下都能提供可用的用户体验

| 模式 | 触发条件 | 行为 |
|------|----------|------|
| LIVE | WebSocket 连接成功 | 显示实时 CSI 数据渲染 |
| SIM | 连接失败超过最大重试次数 | 使用模拟数据生成器 |
| RSSI | 初始连接前/断开状态 | 仅显示 RSSI 指标 |

### 3. 交互式 HUD

**目的**：提供关键信息的快速概览

- 可点击切换显示/隐藏
- 动画过渡效果（react-native-reanimated）
- 实时更新的置信度进度条

---

## 具体技术实现

### 关键流程

```
LiveScreen 渲染流程:
┌─────────────────────────────────────────────────────────────┐
│  1. usePoseStream() Hook 初始化                             │
│     └─> wsService.connect(serverUrl)                        │
│     └─> 订阅 WebSocket 数据帧                                │
├─────────────────────────────────────────────────────────────┤
│  2. 平台检测与 Viewer 加载                                   │
│     ├─> Platform.OS === 'web' ? WebLiveViewer : NativeLiveViewer │
│     ├─> Web: 动态导入 GaussianSplatWebView.web              │
│     └─> Native: require('./GaussianSplatWebView')           │
├─────────────────────────────────────────────────────────────┤
│  3. WebView 通信协议                                         │
│     ├─> WebView -> App: {type: 'READY'}                     │
│     ├─> WebView -> App: {type: 'FPS_TICK', payload: {fps}}  │
│     └─> WebView -> App: {type: 'ERROR', payload: {message}} │
├─────────────────────────────────────────────────────────────┤
│  4. HUD 渲染                                                 │
│     └─> LiveHUD 组件接收 connectionStatus/fps/rssi/confidence │
└─────────────────────────────────────────────────────────────┘
```

### 数据结构

**SensingFrame（感知数据帧）**:
```typescript
interface SensingFrame {
  type?: string;                    // 'sensing_update'
  timestamp?: number;               // 毫秒时间戳
  source?: string;                  // 'simulated' | 'live'
  nodes: SensingNode[];             // CSI 节点数据
  features: FeatureSet;             // 特征集（RSSI、方差等）
  classification: Classification;   // 分类结果（运动级别、置信度）
  signal_field: SignalField;        // 信号场网格数据
  vital_signs?: VitalsData;         // 生命体征（呼吸、心率）
  pose_keypoints?: [...];           // 姿态关键点
  persons?: PersonDetection[];      // 检测到的人体
}
```

**ConnectionStatus（连接状态）**:
```typescript
type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

### WebSocket 服务实现

**ws.service.ts** 核心逻辑：

```typescript
class WsService {
  // 重连策略：指数退避 [1000, 2000, 4000, 8000, 16000]ms
  private reconnectAttempt = 0;
  private readonly MAX_RECONNECT_ATTEMPTS = 10;
  
  // 连接流程
  connect(url: string) {
    if (!url) {
      this.handleStatusChange('simulated');
      this.startSimulation();  // 无 URL 时直接进入模拟模式
      return;
    }
    // 构建 WS URL: ws://host/ws/sensing
    const endpoint = this.buildWsUrl(url);
    // 建立 WebSocket 连接...
  }
  
  // 重连调度
  private scheduleReconnect() {
    if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
      this.handleStatusChange('simulated');
      this.startSimulation();  // 超过重试次数后进入模拟模式
      return;
    }
    const delay = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
    setTimeout(() => this.connect(this.targetUrl), delay);
  }
}
```

### 模拟数据生成

**simulation.service.ts** 使用正弦波叠加生成逼真的模拟数据：

```typescript
export function generateSimulatedData(timeMs = Date.now()): SensingFrame {
  const t = timeMs / 1000;
  
  // 基础 RSSI: -45dBm ± 3dBm 波动
  const baseRssi = RSSI_BASE_DBM + Math.sin(t * 0.5) * RSSI_AMPLITUDE_DBM;
  
  // 方差: 基础值 1.5 ± 1.0
  const variance = VARIANCE_BASE + Math.sin(t * 0.1) * VARIANCE_AMPLITUDE;
  
  // 运动/呼吸频带功率
  const motionBand = MOTION_BAND_MIN + Math.abs(Math.sin(t * 0.3)) * MOTION_BAND_AMPLITUDE;
  const breathingBand = BREATHING_BAND_MIN + Math.abs(Math.sin(t * 0.05)) * BREATHING_BAND_AMPLITUDE;
  
  // 信号场网格（20x20）使用高斯分布模拟人体位置
  const values: number[] = [];
  for (let z = 0; z < grid; z++) {
    for (let x = 0; x < grid; x++) {
      let value = gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
      value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);
      values.push(clamp(value, 0, 1));
    }
  }
  
  return { /* SensingFrame */ };
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `ui/mobile/src/screens/LiveScreen/index.tsx` | LiveScreen 主组件，平台适配与 Viewer 加载 |
| `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` | HUD 覆盖层组件，状态与指标显示 |
| `ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.tsx` | 原生平台 WebView 封装 |
| `ui/mobile/src/screens/LiveScreen/GaussianSplatWebView.web.tsx` | Web 平台 Viewer 实现 |
| `ui/mobile/src/hooks/usePoseStream.ts` | Pose 数据流 Hook，连接管理 |
| `ui/mobile/src/services/ws.service.ts` | WebSocket 服务，重连与模拟逻辑 |
| `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成器 |
| `ui/mobile/src/stores/poseStore.ts` | Pose 状态管理（Zustand） |

### 类型定义

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/types/sensing.ts` | SensingFrame、FeatureSet、Classification 等类型 |

### 常量配置

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/constants/websocket.ts` | WS_PATH、重连延迟、最大重试次数 |
| `ui/mobile/src/constants/simulation.ts` | 模拟参数（RSSI 基准、频带范围等） |

---

## 依赖与外部交互

### 外部依赖

```json
{
  "react-native-webview": "WebView 组件",
  "react-native-reanimated": "动画效果",
  "zustand": "状态管理",
  "react-native-svg": "SVG 图表组件"
}
```

### 后端交互

**WebSocket 端点**: `ws://<host>/ws/sensing`

**数据流向**:
```
后端 CSI 处理服务
    │
    ▼
WebSocket /ws/sensing
    │
    ▼
ws.service.ts (前端)
    │
    ▼
poseStore (Zustand)
    │
    ▼
LiveScreen / LiveHUD / GaussianSplatWebView
```

### WebView 通信协议

**WebView -> React Native**:
```typescript
// READY 事件
{ type: 'READY' }

// FPS 更新
{ type: 'FPS_TICK', payload: { fps: number } }

// 错误报告
{ type: 'ERROR', payload: { message: string } }
```

---

## 风险、边界与改进建议

### 已知风险

1. **WebView 内存泄漏**
   - 风险：长时间运行可能导致 WebView 内存累积
   - 缓解：已使用 `viewerKey` 机制支持重新加载

2. **重连风暴**
   - 风险：网络抖动时频繁重连
   - 缓解：指数退避策略，最大 10 次重试后进入模拟模式

3. **模拟数据与真实数据切换闪烁**
   - 风险：连接状态切换时 UI 可能出现短暂不一致
   - 缓解：使用 react-native-reanimated 平滑过渡

### 边界条件

| 场景 | 行为 |
|------|------|
| serverUrl 为空 | 直接进入模拟模式 |
| WebSocket 连接失败 | 指数退避重试，最终进入模拟模式 |
| WebView 加载失败 | 显示错误界面，提供重试按钮 |
| 数据帧解析失败 | 静默忽略，继续接收下一帧 |

### 改进建议

1. **E2E 测试完善**
   - 当前 `live_screen.yaml` 为空占位符
   - 建议添加 Maestro 测试流程：
     ```yaml
     # 示例测试流程
     appId: com.wifidensepose.mobile
     ---
     - launchApp
     - tapOn: "Live"
     - assertVisible: "WiFi-DensePose"
     - assertVisible: "LIVE STREAM" # 或 "SIMULATED DATA"
     ```

2. **离线模式优化**
   - 当前离线直接切换到模拟模式
   - 建议添加本地缓存的最后已知状态显示

3. **性能优化**
   - WebView 渲染可考虑使用 `react-native-fast-webview`
   - 大数据帧可考虑使用二进制协议替代 JSON

4. **可访问性**
   - 当前 HUD 信息对屏幕阅读器不够友好
   - 建议添加 `accessibilityLabel` 和 `accessibilityRole`
