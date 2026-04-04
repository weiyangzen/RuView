# ui/tests 目录深度研究报告

## 1. 场景与职责

### 1.1 目录定位

`ui/tests` 目录是 WiFi-DensePose 项目的 UI 测试基础设施，包含两类测试体系：

1. **Web UI 集成测试** (`ui/tests/` 根目录)
   - 面向传统 Web 前端的手动/自动化测试工具
   - 基于浏览器原生 JavaScript 的测试框架
   - 用于验证 Web UI 组件与模拟后端的集成

2. **React Native 移动端测试** (`ui/mobile/src/__tests__/`)
   - 基于 Jest + React Native Testing Library 的单元/集成测试
   - 覆盖 hooks、services、stores、components、screens、utils
   - 支持 iOS/Android/Web 三端跨平台测试

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| 功能验证 | 验证 UI 组件渲染、用户交互、状态管理 |
| 服务测试 | API 服务、WebSocket 服务、RSSI 扫描服务的逻辑验证 |
| 数据流测试 | Zustand store 的状态更新、持久化、订阅机制 |
| 模拟测试 | 模拟数据生成、离线模式、故障恢复 |
| 跨平台兼容 | Platform.OS 适配、原生模块 mock |

### 1.3 被测系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                        UI Layer                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Screens   │  │ Components  │  │       Hooks         │  │
│  │ LiveScreen  │  │ConnectionBanner│  │ usePoseStream    │  │
│  │VitalsScreen │  │OccupancyGrid │  │ useRssiScanner     │  │
│  │ZonesScreen  │  │GaugeArc      │  │ useServerReachability│ │
│  │MATScreen    │  │SparklineChart│  │                    │  │
│  │SettingsScreen│ │StatusDot     │  │                    │  │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘  │
└─────────┼────────────────┼────────────────────┼─────────────┘
          │                │                    │
          ▼                ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│                      State Management                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  poseStore  │  │ settingsStore│  │      matStore       │  │
│  │ (Zustand)   │  │ (Persisted) │  │    (Zustand)        │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────┐
│                      Service Layer                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ apiService  │  │  wsService  │  │    rssiService      │  │
│  │   (axios)   │  │ (WebSocket) │  │(Platform-specific)  │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────┐
│                    Backend / Simulation                      │
│         Rust Sensing Server  or  Simulation Mode             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 Web 集成测试 (ui/tests/)

#### 2.1.1 test-runner.html + test-runner.js
**目的**：提供浏览器内的自动化测试运行器

**功能点**：
- 测试分类管理：API Config / API Service / WebSocket Service / Pose Service / Health Service / UI Component / Integration
- 断言库：assert, assertEqual, assertNotEqual, assertThrows, assertRejects
- 测试统计：Total / Passed / Failed / Pending 实时统计
- 可视化报告：HTML 渲染的测试结果面板

**测试覆盖**：
```javascript
// API 配置测试
- API_CONFIG 端点结构验证
- buildApiUrl 参数构建与路径替换
- buildWsUrl WebSocket URL 构建

// API 服务测试
- HTTP 方法存在性 (get/post/put/delete)
- 认证令牌设置与请求头构建
- 请求/响应拦截器机制

// WebSocket 服务测试
- 连接方法存在性
- 唯一连接 ID 生成
- 连接状态管理

// Pose 服务测试
- 订阅/取消订阅机制
- Pose 更新通知分发

// Health 服务测试
- 健康状态检查
- 订阅管理
- 系统健康状态判断

// UI 组件测试
- TabManager 实例化与初始化
- Tab 切换事件处理
- Tab 启用/禁用/可见性控制
```

#### 2.1.2 integration-test.html
**目的**：提供完整的集成测试环境，支持 Mock 服务器切换

**功能点**：
- Mock 模式切换：一键切换真实后端与模拟数据
- 后端状态检测：自动检测后端可用性
- API 测试：Health API / Pose API 独立测试
- WebSocket 测试：实时流数据接收验证
- 错误模拟：模拟 500/503 等服务器错误
- 系统状态面板：实时显示 API/Hardware/Inference/Streaming 组件状态

### 2.2 React Native 单元测试 (ui/mobile/src/__tests__/)

#### 2.2.1 Hooks 测试

| Hook | 测试目的 | 关键验证点 |
|------|----------|------------|
| usePoseStream | 姿态数据流管理 | 模块导出、store 数据形状、wsService 订阅 |
| useRssiScanner | WiFi RSSI 扫描 | 模块导出、settings 依赖、服务方法存在性 |
| useServerReachability | 服务器可达性检测 | 模块导出、apiService.getStatus 调用、延迟计算 |

#### 2.2.2 Services 测试

**api.service.test.ts** (185 行)
- `setBaseUrl`: URL 存储、null 处理
- `buildUrl`: 基础 URL 拼接、尾部斜杠处理、绝对路径处理
- `get/post`: HTTP 方法、请求体重建
- 错误规范化：Axios 错误、通用 Error、未知错误类型
- 重试逻辑：最多 2 次重试、成功恢复

**rssi.service.test.ts** (96 行)
- 订阅/取消订阅机制
- 扫描启动/停止数据流控制
- Web 平台合成数据验证

**simulation.service.test.ts** (88 行)
- `generateSimulatedData` 返回数据结构验证
- nodes 数组、features 对象、classification 对象
- signal_field 网格数据 (20x20=400 元素)
- vital_signs 生命体征数据
- 时间参数影响数据变化

**ws.service.test.ts** (169 行)
- `buildWsUrl`: HTTP→WS 协议升级、端口保持、WSS 支持
- 空 URL 回退到模拟模式
- 订阅/取消订阅消息分发
- 连接状态管理

#### 2.2.3 Stores 测试

**poseStore.test.ts** (168 行)
- 初始状态：disconnected, isSimulated=false, lastFrame=null
- `handleFrame`: features/classification/signalField 更新
- RSSI 历史追踪 (RingBuffer 60 条)
- 消息计数递增
- 启动时间记录 (uptimeStart)
- `setConnectionStatus`: 状态映射到 isSimulated
- `reset`: 完整状态重置

**settingsStore.test.ts** (87 行)
- 默认值验证：serverUrl, rssiScanEnabled, theme, alertSoundEnabled
- URL 设置、空字符串处理
- RSSI 扫描开关
- 主题切换 (light/dark/system)
- 警报声音开关

**matStore.test.ts** (198 行)
- 灾难事件管理 (upsertEvent)
- 扫描区域管理 (addZone)
- 幸存者追踪 (upsertSurvivor)
- 警报管理 (addAlert)
- 事件选择 (setSelectedEvent)

#### 2.2.4 Utils 测试

**colorMap.test.ts** (71 行)
- `valueToColor`: 0→蓝色, 0.5→绿色, 1→红色
- 边界值钳制 (<0, >1)
- 插值计算 (0.25, 0.75)
- RGB 通道范围验证 [0,1]

**ringBuffer.test.ts** (147 行)
- 容量验证：正整数、小数取整、零/负数/NaN/Infinity 抛出
- push: 顺序添加、超出容量淘汰最旧
- toArray: 返回副本
- clear: 清空
- max/min: 需要比较器、空返回 null

**urlValidator.test.ts** (76 行)
- 有效 URL: http/https/ws/wss
- 无效输入: 空字符串、空白、null、undefined、数字
- 错误协议: ftp/file 拒绝
- 格式错误: 无 host 的 URL

#### 2.2.5 Components 测试

| 组件 | 测试内容 |
|------|----------|
| ConnectionBanner | 三种状态文本渲染 (LIVE STREAM/DISCONNECTED/SIMULATED DATA) |
| GaugeArc | 渲染不崩溃、渐变颜色、自定义尺寸 |
| HudOverlay | 空文件导入不报错 |
| OccupancyGrid | 空值、400元素数组、人员位置标记、尺寸定制 |
| SignalBar | 标签/百分比渲染、值钳制 (0-100%)、自定义颜色 |
| SparklineChart | 数据点渲染、空数组、单点、自定义颜色/高度、image role |
| StatusDot | 四种状态渲染、自定义尺寸 |

#### 2.2.6 Screens 测试

| 屏幕 | 测试内容 |
|------|----------|
| LiveScreen | 模块导出、默认导出、渲染不崩溃、加载状态文本 |
| MATScreen | 模块导出、默认导出、渲染不崩溃、连接横幅显示 |
| SettingsScreen | 模块导出、默认导出、渲染不崩溃、SERVER/SENSING/ABOUT 区块 |
| VitalsScreen | 默认导出、渲染不崩溃、RSSI HISTORY 区块、分类标签、连接横幅 |
| ZonesScreen | 模块导出、默认导出、渲染不崩溃、平面图标题、占用计数、更新时间 |

---

## 3. 具体技术实现

### 3.1 Web 测试框架实现

#### 3.1.1 TestRunner 类架构
```javascript
class TestRunner {
  tests: Array<{name, category, fn, status, error}>
  results: {total, passed, failed, pending}
  output: string[]
  
  // 核心方法
  test(name, category, testFn)     // 注册测试
  runAllTests()                    // 执行所有
  runTestsByCategory(category)     // 按分类执行
  runSingleTest(test)              // 单测试执行
  
  // 断言 API
  assert(condition, message)
  assertEqual(actual, expected)
  assertNotEqual(actual, unexpected)
  assertThrows(fn)
  assertRejects(promise)
}
```

#### 3.1.2 测试分类映射
```javascript
const categoryMapping = {
  'apiConfig': 'apiConfigTests',
  'apiService': 'apiServiceTests',
  'websocketService': 'websocketServiceTests',
  'poseService': 'poseServiceTests',
  'healthService': 'healthServiceTests',
  'uiComponent': 'uiComponentTests',
  'integration': 'integrationTests'
}
```

### 3.2 Jest 配置实现

#### 3.2.1 jest.config.js
```javascript
module.exports = {
  preset: 'jest-expo',
  setupFiles: ['<rootDir>/jest.setup.pre.js'],
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  testPathIgnorePatterns: ['/node_modules/', '/__mocks__/'],
  transformIgnorePatterns: [
    'node_modules/(?!(expo|expo-.+|react-native|@react-native|...)/)'
  ]
}
```

#### 3.2.2 jest.setup.ts (Mock 配置)
```typescript
// AsyncStorage mock
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);

// WiFi Reborn mock
jest.mock('react-native-wifi-reborn', () => ({
  loadWifiList: jest.fn(async () => [])
}));

// Reanimated mock
jest.mock('react-native-reanimated', () =>
  require('react-native-reanimated/mock')
);

// WebView mock
jest.mock('react-native-webview', () => {
  const React = require('react');
  const { View } = require('react-native');
  const MockWebView = (props) => React.createElement(View, props);
  return { __esModule: true, default: MockWebView, WebView: MockWebView };
});
```

### 3.3 测试工具实现

#### 3.3.1 test-utils.tsx (React Native)
```typescript
// 测试包装器组件
const TestProviders = ({ children }) => (
  <GestureHandlerRootView style={{ flex: 1 }}>
    <SafeAreaProvider>
      <ThemeProvider>{children}</ThemeProvider>
    </SafeAreaProvider>
  </GestureHandlerRootView>
);

const TestProvidersWithNavigation = ({ children }) => (
  <TestProviders>
    <NavigationContainer>{children}</NavigationContainer>
  </TestProviders>
);

// 渲染辅助函数
export const renderWithProviders = (ui, { withNavigation, ...options } = {}) =>
  render(ui, {
    ...options,
    wrapper: withNavigation ? TestProvidersWithNavigation : TestProviders
  });
```

### 3.4 关键数据结构

#### 3.4.1 SensingFrame (感知数据帧)
```typescript
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'simulated' | 'live';
  tick?: number;
  nodes: SensingNode[];           // RSSI 节点数据
  features: FeatureSet;           // 特征提取结果
  classification: Classification; // 分类结果
  signal_field: SignalField;      // 20x20 信号场
  vital_signs?: VitalsData;       // 生命体征
  estimated_persons?: number;     // 估计人数
}
```

#### 3.4.2 FeatureSet (特征集合)
```typescript
interface FeatureSet {
  mean_rssi: number;           // 平均 RSSI (dBm)
  variance: number;            // 方差
  motion_band_power: number;   // 运动频带功率
  breathing_band_power: number;// 呼吸频带功率
  spectral_entropy: number;    // 谱熵
  std?: number;                // 标准差
  dominant_freq_hz?: number;   // 主导频率
}
```

#### 3.4.3 Classification (分类结果)
```typescript
interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;  // 0-1
}
```

### 3.5 模拟数据生成算法

#### 3.5.1 高斯分布计算
```typescript
function gaussian(x: number, y: number, cx: number, cy: number, sigma: number): number {
  const dx = x - cx;
  const dy = y - cy;
  return Math.exp(-(dx * dx + dy * dy) / (2 * sigma * sigma));
}
```

#### 3.5.2 信号场生成
```typescript
// 20x20 网格，400 个值
for (let z = 0; z < 20; z++) {
  for (let x = 0; x < 20; x++) {
    let value = baseField(x, z);
    value += gaussian(x, z, bodyX, bodyY, 3.4) * motionFactor;
    value += gaussian(x, z, breathX, breathY, 6) * breathFactor;
    values.push(clamp(value, 0, 1));
  }
}
```

### 3.6 WebSocket 连接管理

#### 3.6.1 URL 构建逻辑
```typescript
private buildWsUrl(rawUrl: string): string {
  const parsed = new URL(rawUrl);
  const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:';
  return `${proto}//${parsed.host}/ws/sensing`;  // 关键：保持 HTTP 端口
}
```

#### 3.6.2 重连策略
```typescript
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]; // 指数退避
const MAX_RECONNECT_ATTEMPTS = 10;

private scheduleReconnect(): void {
  if (this.reconnectAttempt >= MAX_RECONNECT_ATTEMPTS) {
    this.handleStatusChange('simulated');  // 切换到模拟模式
    this.startSimulation();
    return;
  }
  const delay = RECONNECT_DELAYS[Math.min(this.reconnectAttempt, RECONNECT_DELAYS.length - 1)];
  this.reconnectTimer = setTimeout(() => this.connect(this.targetUrl), delay);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 Web 测试文件

| 文件 | 路径 | 功能 |
|------|------|------|
| test-runner.html | `ui/tests/test-runner.html` | 测试运行器 HTML 界面 |
| test-runner.js | `ui/tests/test-runner.js` | TestRunner 类与测试用例定义 |
| integration-test.html | `ui/tests/integration-test.html` | 集成测试页面，含 Mock 服务器控制 |

### 4.2 React Native 测试配置

| 文件 | 路径 | 功能 |
|------|------|------|
| jest.config.js | `ui/mobile/jest.config.js` | Jest 主配置 |
| jest.setup.ts | `ui/mobile/jest.setup.ts` | 全局 mock 设置 |
| jest.setup.pre.js | `ui/mobile/jest.setup.pre.js` | 预加载设置 |
| test-utils.tsx | `ui/mobile/src/__tests__/test-utils.tsx` | 测试渲染辅助 |

### 4.3 Hooks 测试

| 文件 | 被测文件 | 路径 |
|------|----------|------|
| usePoseStream.test.ts | usePoseStream.ts | `ui/mobile/src/hooks/` |
| useRssiScanner.test.ts | useRssiScanner.ts | `ui/mobile/src/hooks/` |
| useServerReachability.test.ts | useServerReachability.ts | `ui/mobile/src/hooks/` |

### 4.4 Services 测试

| 测试文件 | 被测文件 | 路径 |
|----------|----------|------|
| api.service.test.ts | api.service.ts | `ui/mobile/src/services/` |
| ws.service.test.ts | ws.service.ts | `ui/mobile/src/services/` |
| rssi.service.test.ts | rssi.service.ts + rssi.service.web.ts | `ui/mobile/src/services/` |
| simulation.service.test.ts | simulation.service.ts | `ui/mobile/src/services/` |

### 4.5 Stores 测试

| 测试文件 | 被测文件 | 路径 |
|----------|----------|------|
| poseStore.test.ts | poseStore.ts | `ui/mobile/src/stores/` |
| settingsStore.test.ts | settingsStore.ts | `ui/mobile/src/stores/` |
| matStore.test.ts | matStore.ts | `ui/mobile/src/stores/` |

### 4.6 Utils 测试

| 测试文件 | 被测文件 | 路径 |
|----------|----------|------|
| colorMap.test.ts | colorMap.ts | `ui/mobile/src/utils/` |
| ringBuffer.test.ts | ringBuffer.ts | `ui/mobile/src/utils/` |
| urlValidator.test.ts | urlValidator.ts | `ui/mobile/src/utils/` |

### 4.7 Components 测试

| 测试文件 | 被测文件 | 路径 |
|----------|----------|------|
| ConnectionBanner.test.tsx | ConnectionBanner.tsx | `ui/mobile/src/components/` |
| GaugeArc.test.tsx | GaugeArc.tsx | `ui/mobile/src/components/` |
| HudOverlay.test.tsx | HudOverlay.tsx | `ui/mobile/src/components/` |
| OccupancyGrid.test.tsx | OccupancyGrid.tsx | `ui/mobile/src/components/` |
| SignalBar.test.tsx | SignalBar.tsx | `ui/mobile/src/components/` |
| SparklineChart.test.tsx | SparklineChart.tsx | `ui/mobile/src/components/` |
| StatusDot.test.tsx | StatusDot.tsx | `ui/mobile/src/components/` |

### 4.8 Screens 测试

| 测试文件 | 被测文件 | 路径 |
|----------|----------|------|
| LiveScreen.test.tsx | LiveScreen/index.tsx | `ui/mobile/src/screens/LiveScreen/` |
| MATScreen.test.tsx | MATScreen/index.tsx | `ui/mobile/src/screens/MATScreen/` |
| SettingsScreen.test.tsx | SettingsScreen/index.tsx | `ui/mobile/src/screens/SettingsScreen/` |
| VitalsScreen.test.tsx | VitalsScreen/index.tsx | `ui/mobile/src/screens/VitalsScreen/` |
| ZonesScreen.test.tsx | ZonesScreen/index.tsx | `ui/mobile/src/screens/ZonesScreen/` |

### 4.9 常量与类型定义

| 文件 | 路径 | 内容 |
|------|------|------|
| api.ts | `ui/mobile/src/constants/api.ts` | API 路径常量 |
| simulation.ts | `ui/mobile/src/constants/simulation.ts` | 模拟参数常量 |
| websocket.ts | `ui/mobile/src/constants/websocket.ts` | WebSocket 配置 |
| sensing.ts | `ui/mobile/src/types/sensing.ts` | 感知数据类型 |
| api.ts | `ui/mobile/src/types/api.ts` | API 响应类型 |
| mat.ts | `ui/mobile/src/types/mat.ts` | MAT 类型定义 |

---

## 5. 依赖与外部交互

### 5.1 Web 测试依赖

```
ui/tests/test-runner.js
├── ../config/api.config.js      # API 配置
├── ../services/api.service.js   # API 服务
├── ../services/websocket.service.js  # WebSocket 服务
├── ../services/pose.service.js  # Pose 服务
├── ../services/health.service.js # Health 服务
└── ../components/TabManager.js  # Tab 管理组件
```

### 5.2 React Native 测试依赖

#### 5.2.1 核心依赖
| 包名 | 版本 | 用途 |
|------|------|------|
| jest | ^30.2.0 | 测试框架 |
| jest-expo | ^55.0.9 | Expo Jest 预设 |
| @testing-library/react-native | ^13.3.3 | RN 组件测试 |
| @testing-library/jest-native | ^5.4.3 | 自定义匹配器 |

#### 5.2.2 被测依赖
| 包名 | 用途 |
|------|------|
| axios | API 请求 |
| zustand | 状态管理 |
| react-native-reanimated | 动画 |
| react-native-svg | SVG 渲染 |
| react-native-webview | WebView |
| react-native-wifi-reborn | WiFi 扫描 |
| @react-native-async-storage/async-storage | 持久化存储 |

### 5.3 原生模块 Mock 策略

```typescript
// Platform 检测
jest.mock('react-native', () => {
  const RN = jest.requireActual('react-native');
  return {
    ...RN,
    Platform: { ...RN.Platform, OS: 'web' }  // 强制 web 模式测试
  };
});

// 服务隔离
jest.isolateModules(() => {
  rssiService = require('@/services/rssi.service').rssiService;
});

// Store mock
jest.mock('@/stores/poseStore', () => ({
  usePoseStore: {
    getState: jest.fn(() => ({
      setConnectionStatus: jest.fn()
    }))
  }
}));
```

### 5.4 后端接口契约

#### 5.4.1 REST API
```
GET  /api/v1/pose/status     -> PoseStatus
GET  /api/v1/pose/frames     -> HistoricalFrames
GET  /api/v1/pose/zones      -> ZoneConfig[]
GET  /api/v1/pose/current    -> SensingFrame
GET  /health/health          -> { status: 'healthy' }
GET  /health/ready           -> readiness probe
GET  /health/live            -> liveness probe
```

#### 5.4.2 WebSocket
```
ws://host/ws/sensing

// 下行消息 (Server -> Client)
{
  type: 'sensing_update',
  timestamp: 1700000000000,
  source: 'live',
  nodes: [...],
  features: {...},
  classification: {...},
  signal_field: {...}
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖盲区
| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 无 E2E 测试 | 高 | 缺少真实设备/模拟器上的端到端测试 |
| 无视觉回归测试 | 中 | 组件样式变更无法自动检测 |
| 无性能测试 | 中 | 大数据量下的渲染性能未验证 |
| 无网络故障测试 | 中 | 弱网/断网场景覆盖不足 |
| HudOverlay 为空 | 低 | 组件文件 0 字节，仅验证导入不报错 |

#### 6.1.2 Mock 依赖风险
```typescript
// 问题：过度 mock 导致测试与实现脱节
jest.mock('@/services/ws.service', () => ({
  wsService: {
    subscribe: jest.fn(() => jest.fn()),
    connect: jest.fn(),
    // ... 实际行为可能与 mock 不符
  }
}));
```

#### 6.1.3 平台差异风险
- `rssi.service` 有 `.android.ts`, `.ios.ts`, `.web.ts` 三个实现
- 测试仅在 web 模式下运行，原生平台逻辑未验证
- `Platform.OS` 的 mock 可能掩盖平台特定 bug

### 6.2 边界情况

#### 6.2.1 RingBuffer 边界
```typescript
// 已测试：容量边界验证
new RingBuffer(0)      // 抛出 Error
new RingBuffer(-1)     // 抛出 Error
new RingBuffer(NaN)    // 抛出 Error
new RingBuffer(Infinity) // 抛出 Error
new RingBuffer(3.9)    // 容量取整为 3
```

#### 6.2.2 URL 验证边界
```typescript
// 已测试：各种无效输入
validateServerUrl('')           // { valid: false }
validateServerUrl('   ')        // { valid: false }
validateServerUrl(null)         // { valid: false }
validateServerUrl(123)          // { valid: false }
validateServerUrl('ftp://...')  // { valid: false }
validateServerUrl('not-a-url')  // { valid: false }
```

#### 6.2.3 模拟数据边界
```typescript
// signal_field.values 长度验证
expect(signal_field.values.length).toBe(20 * 20); // 400

// 值范围验证
for (const v of frame.signal_field.values) {
  expect(v).toBeGreaterThanOrEqual(0);
  expect(v).toBeLessThanOrEqual(1);
}
```

### 6.3 改进建议

#### 6.3.1 测试覆盖率提升
```typescript
// 建议 1：添加快照测试
it('matches snapshot', () => {
  const tree = renderWithTheme(<ConnectionBanner status="connected" />).toJSON();
  expect(tree).toMatchSnapshot();
});

// 建议 2：添加交互测试
it('handles button press', async () => {
  const onPress = jest.fn();
  render(<Button onPress={onPress} title="Test" />);
  await userEvent.press(screen.getByText('Test'));
  expect(onPress).toHaveBeenCalled();
});

// 建议 3：添加异步流测试
it('receives WebSocket frames', async () => {
  const frames: SensingFrame[] = [];
  wsService.subscribe((f) => frames.push(f));
  wsService.connect('ws://test');
  await waitFor(() => expect(frames.length).toBeGreaterThan(0));
});
```

#### 6.3.2 测试架构改进
```typescript
// 建议：创建 MSW (Mock Service Worker) 服务器
// 替代简单的 jest.mock，提供更真实的 API 模拟

import { setupServer } from 'msw/native';
import { handlers } from './handlers';

const server = setupServer(...handlers);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

#### 6.3.3 CI/CD 集成
```yaml
# 建议：GitHub Actions 工作流
name: UI Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Mobile Tests
        working-directory: ui/mobile
        run: |
          npm ci
          npm test -- --coverage
      - name: Upload Coverage
        uses: codecov/codecov-action@v3
```

#### 6.3.4 性能测试建议
```typescript
// 建议：添加渲染性能测试
it('renders large grid within budget', async () => {
  const start = performance.now();
  render(<OccupancyGrid values={new Array(400).fill(0.5)} />);
  const duration = performance.now() - start;
  expect(duration).toBeLessThan(100); // 100ms 预算
});
```

#### 6.3.5 类型安全改进
```typescript
// 建议：使用 strict 类型检查测试
// tsconfig.test.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true
  }
}
```

### 6.4 已知问题与限制

1. **Web 测试依赖外部文件**：`test-runner.js` 依赖 `../services/*.js`，若源文件重构会导致测试失效
2. **模拟数据硬编码**：`simulation.service.ts` 中的参数分散在多个常量文件中，修改需同步更新测试预期
3. **时区敏感测试**：`generateSimulatedData` 使用 `Date.now()`，测试时可能需要 `jest.useFakeTimers()`
4. **SVG 组件 mock 简化**：`react-native-svg` 被 mock 为普通 `View`，无法验证实际 SVG 渲染

---

## 7. 附录：测试执行命令

```bash
# Web 测试 (浏览器打开)
open ui/tests/test-runner.html
open ui/tests/integration-test.html

# React Native 测试
cd ui/mobile
npm test                    # 运行所有测试
npm test -- --coverage     # 带覆盖率报告
npm test -- --watch        # 监视模式
npm test -- --testPathPattern=poseStore  # 只运行 poseStore 测试
```

---

*文档生成时间：2026-04-05*
*研究范围：ui/tests/ 目录及其依赖的源代码*
*执行器：kimi (model=k2p5)*
