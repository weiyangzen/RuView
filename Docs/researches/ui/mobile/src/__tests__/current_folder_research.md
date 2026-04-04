# ui/mobile/src/__tests/ 目录深度研究文档

## 1. 场景与职责

### 1.1 目录定位

`ui/mobile/src/__tests__/` 是 WiFi-DensePose Mobile 应用的**单元测试与集成测试套件**，基于 Jest + React Native Testing Library 构建。该目录与源码目录 `ui/mobile/src/` 平行对应，采用镜像结构组织测试文件。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **组件渲染测试** | 验证 React Native 组件在不同 props 下的渲染行为 |
| **Hook 行为测试** | 验证自定义 React Hooks 的副作用与状态管理 |
| **服务逻辑测试** | 验证 API 服务、WebSocket 服务、扫描服务的业务逻辑 |
| **状态管理测试** | 验证 Zustand Store 的状态变更与持久化 |
| **工具函数测试** | 验证纯函数的输入输出边界与异常处理 |
| **屏幕集成测试** | 验证屏幕组件的集成渲染与交互行为 |

### 1.3 项目上下文

该测试套件服务于 **WiFi-DensePose Mobile** 应用，这是一个基于 WiFi CSI (Channel State Information) 的人体姿态检测与生命体征监测移动应用。应用架构特点：

- **跨平台**：支持 iOS、Android、Web 三端
- **实时数据流**：通过 WebSocket 接收 sensing 数据帧
- **多模式运行**：支持实时连接模式、模拟数据模式、离线模式
- **MAT 功能**：支持灾难场景下的幸存者检测与分类 (Triage)

---

## 2. 功能点目的

### 2.1 测试分类矩阵

```
__tests__/
├── __mocks__/                    # 全局 Mock 定义
│   ├── getBundleUrl.js           # Expo 打包 URL Mock
│   └── importMetaRegistry.js     # Import Meta Mock
│
├── components/                   # 组件测试 (7个)
│   ├── ConnectionBanner.test.tsx # 连接状态横幅
│   ├── GaugeArc.test.tsx         # 弧形仪表盘
│   ├── HudOverlay.test.tsx       # HUD 遮罩层
│   ├── OccupancyGrid.test.tsx    #  occupancy 热力图
│   ├── SignalBar.test.tsx        # 信号强度条
│   ├── SparklineChart.test.tsx   # 迷你趋势图
│   └── StatusDot.test.tsx        # 状态指示点
│
├── hooks/                        # Hook 测试 (3个)
│   ├── usePoseStream.test.ts     # Pose 数据流 Hook
│   ├── useRssiScanner.test.ts    # RSSI 扫描 Hook
│   └── useServerReachability.test.ts # 服务器可达性 Hook
│
├── screens/                      # 屏幕测试 (5个)
│   ├── LiveScreen.test.tsx       # 实时渲染屏幕
│   ├── MATScreen.test.tsx        # 灾难响应屏幕
│   ├── SettingsScreen.test.tsx   # 设置屏幕
│   ├── VitalsScreen.test.tsx     # 生命体征屏幕
│   └── ZonesScreen.test.tsx      # 区域 occupancy 屏幕
│
├── services/                     # 服务测试 (4个)
│   ├── api.service.test.ts       # HTTP API 服务
│   ├── rssi.service.test.ts      # RSSI 扫描服务
│   ├── simulation.service.test.ts # 模拟数据服务
│   └── ws.service.test.ts        # WebSocket 服务
│
├── stores/                       # 状态管理测试 (3个)
│   ├── matStore.test.ts          # MAT 状态存储
│   ├── poseStore.test.ts         # Pose 状态存储
│   └── settingsStore.test.ts     # 设置状态存储
│
├── utils/                        # 工具函数测试 (3个)
│   ├── colorMap.test.ts          # 颜色映射
│   ├── ringBuffer.test.ts        # 环形缓冲区
│   └── urlValidator.test.ts      # URL 验证器
│
└── test-utils.tsx                # 测试工具封装
```

### 2.2 各功能点详细目的

#### 2.2.1 组件测试

| 组件 | 测试目的 | 关键验证点 |
|------|----------|------------|
| ConnectionBanner | 验证连接状态可视化 | 三种状态文本渲染、颜色主题适配 |
| GaugeArc | 验证仪表盘弧形渲染 | SVG 弧形计算、动画属性、渐变支持 |
| HudOverlay | 验证空模块兼容性 | 模块存在性检查（该组件为空文件） |
| OccupancyGrid | 验证热力图网格渲染 | 400 单元格渲染、人员位置标记、边界值处理 |
| SignalBar | 验证信号强度条 | 百分比计算、数值钳制、颜色自定义 |
| SparklineChart | 验证趋势图 | 数据点映射、空数据处理、无障碍属性 |
| StatusDot | 验证状态指示点 | 四种状态颜色、动画效果、尺寸自定义 |

#### 2.2.2 Hook 测试

| Hook | 测试目的 | 关键验证点 |
|------|----------|------------|
| usePoseStream | 验证 Pose 数据流订阅 | WebSocket 订阅、状态同步、自动连接 |
| useRssiScanner | 验证 RSSI 扫描控制 | 开关控制、扫描状态、网络列表更新 |
| useServerReachability | 验证服务器健康检查 | 可达性检测、延迟计算、轮询机制 |

#### 2.2.3 服务测试

| 服务 | 测试目的 | 关键验证点 |
|------|----------|------------|
| api.service | 验证 HTTP 通信 | URL 构建、重试机制、错误规范化 |
| rssi.service | 验证 WiFi 扫描 | 平台适配、订阅模式、合成数据生成 |
| simulation.service | 验证模拟数据 | 数据帧结构、时间序列、高斯分布计算 |
| ws.service | 验证 WebSocket 连接 | URL 转换、重连策略、模拟模式切换 |

#### 2.2.4 Store 测试

| Store | 测试目的 | 关键验证点 |
|-------|----------|------------|
| matStore | 验证 MAT 数据管理 | 事件/区域/幸存者/告警 CRUD |
| poseStore | 验证 Pose 数据管理 | 帧处理、RSSI 历史、连接状态 |
| settingsStore | 验证设置持久化 | 默认值、状态变更、AsyncStorage 集成 |

#### 2.2.5 工具函数测试

| 工具 | 测试目的 | 关键验证点 |
|------|----------|------------|
| colorMap | 验证数值到颜色映射 | 蓝-绿-红渐变、边界钳制、插值计算 |
| ringBuffer | 验证环形缓冲区 | 容量限制、FIFO 淘汰、最大/最小值计算 |
| urlValidator | 验证 URL 格式校验 | 协议白名单、格式验证、错误提示 |

---

## 3. 具体技术实现

### 3.1 测试框架配置

#### 3.1.1 Jest 配置 (package.json)

```json
{
  "scripts": {
    "test": "jest"
  },
  "devDependencies": {
    "@testing-library/jest-native": "^5.4.3",
    "@testing-library/react-native": "^13.3.3",
    "jest": "^30.2.0",
    "jest-expo": "^55.0.9"
  }
}
```

#### 3.1.2 Jest Setup 文件 (jest.setup.ts)

```typescript
// 1. AsyncStorage Mock
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);

// 2. WiFi 扫描模块 Mock
jest.mock('react-native-wifi-reborn', () => ({
  loadWifiList: jest.fn(async () => []),
}));

// 3. 动画库 Mock
jest.mock('react-native-reanimated', () =>
  require('react-native-reanimated/mock')
);

// 4. WebView Mock
jest.mock('react-native-webview', () => {
  const React = require('react');
  const { View } = require('react-native');
  const MockWebView = (props: unknown) => React.createElement(View, props);
  return {
    __esModule: true,
    default: MockWebView,
    WebView: MockWebView,
  };
});
```

### 3.2 测试工具封装 (test-utils.tsx)

```typescript
// 核心封装：提供带主题/导航的渲染器
export const renderWithProviders = (
  ui: React.ReactElement,
  { withNavigation, ...options }: RenderWithProvidersOptions = {},
) => {
  return render(ui, {
    ...options,
    wrapper: withNavigation ? TestProvidersWithNavigation : TestProviders,
  });
};

// Provider 层级结构：
// GestureHandlerRootView -> SafeAreaProvider -> ThemeProvider -> NavigationContainer
```

### 3.3 关键测试模式

#### 3.3.1 模块 Mock 模式

```typescript
// 模式1: 自动 Mock (推荐)
jest.mock('@/services/ws.service', () => ({
  wsService: {
    subscribe: jest.fn(() => jest.fn()),
    connect: jest.fn(),
    disconnect: jest.fn(),
    getStatus: jest.fn(() => 'disconnected'),
  },
}));

// 模式2: 条件 Mock (平台相关)
jest.mock('react-native', () => {
  const RN = jest.requireActual('react-native');
  return {
    ...RN,
    Platform: { ...RN.Platform, OS: 'web' },
  };
});

// 模式3: 隔离模块 (状态重置)
jest.isolateModules(() => {
  rssiService = require('@/services/rssi.service').rssiService;
});
```

#### 3.3.2 Store 测试模式

```typescript
// Zustand Store 测试标准流程
describe('usePoseStore', () => {
  beforeEach(() => {
    usePoseStore.getState().reset();  // 重置到初始状态
  });

  it('handles frame data', () => {
    const frame = makeFrame();  // 工厂函数创建测试数据
    usePoseStore.getState().handleFrame(frame);
    expect(usePoseStore.getState().features).toEqual(frame.features);
  });
});
```

#### 3.3.3 异步测试模式

```typescript
// 使用 Fake Timers 控制异步
beforeEach(() => {
  jest.useFakeTimers();
});

afterEach(() => {
  jest.useRealTimers();
});

it('delivers data on interval', () => {
  rssiService.startScanning(1000);
  jest.advanceTimersByTime(3000);
  expect(listener).toHaveBeenCalledTimes(4); // 初始 + 3次间隔
});
```

### 3.4 测试数据结构

#### 3.4.1 SensingFrame 工厂函数

```typescript
const makeFrame = (overrides: Partial<SensingFrame> = {}): SensingFrame => ({
  type: 'sensing_update',
  timestamp: Date.now(),
  source: 'simulated',
  nodes: [{ node_id: 1, rssi_dbm: -45, position: [0, 0, 0] }],
  features: {
    mean_rssi: -45,
    variance: 1.5,
    motion_band_power: 0.1,
    breathing_band_power: 0.05,
    spectral_entropy: 0.8,
  },
  classification: {
    motion_level: 'present_still',
    presence: true,
    confidence: 0.85,
  },
  signal_field: {
    grid_size: [20, 1, 20],
    values: new Array(400).fill(0.5),
  },
  ...overrides,
});
```

#### 3.4.2 MAT 数据工厂函数

```typescript
const makeSurvivor = (overrides: Partial<Survivor> = {}): Survivor => ({
  id: 'surv-1',
  zone_id: 'zone-1',
  x: 100, y: 150, depth: 2.5,
  triage_status: TriageStatus.Immediate,
  triage_color: '#FF0000',
  confidence: 0.9,
  breathing_rate: 16,
  heart_rate: 80,
  first_detected: '2024-01-01T00:00:00Z',
  last_updated: '2024-01-01T00:01:00Z',
  is_deteriorating: false,
  ...overrides,
});
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试到源码的映射关系

| 测试文件 | 被测源码 | 依赖文件 |
|----------|----------|----------|
| `components/ConnectionBanner.test.tsx` | `components/ConnectionBanner.tsx` | `theme/ThemeContext.tsx` |
| `components/GaugeArc.test.tsx` | `components/GaugeArc.tsx` | `react-native-svg`, `react-native-reanimated` |
| `components/OccupancyGrid.test.tsx` | `components/OccupancyGrid.tsx` | `theme/colors.ts` |
| `components/SignalBar.test.tsx` | `components/SignalBar.tsx` | `theme/colors.ts`, `react-native-reanimated` |
| `components/SparklineChart.test.tsx` | `components/SparklineChart.tsx` | `theme/colors.ts` |
| `components/StatusDot.test.tsx` | `components/StatusDot.tsx` | `theme/colors.ts`, `react-native-reanimated` |
| `hooks/usePoseStream.test.ts` | `hooks/usePoseStream.ts` | `services/ws.service.ts`, `stores/poseStore.ts` |
| `hooks/useRssiScanner.test.ts` | `hooks/useRssiScanner.ts` | `services/rssi.service.ts`, `stores/settingsStore.ts` |
| `hooks/useServerReachability.test.ts` | `hooks/useServerReachability.ts` | `services/api.service.ts` |
| `services/api.service.test.ts` | `services/api.service.ts` | `constants/api.ts`, `types/api.ts` |
| `services/rssi.service.test.ts` | `services/rssi.service.ts` -> `rssi.service.web.ts` | `react-native` (Platform) |
| `services/simulation.service.test.ts` | `services/simulation.service.ts` | `constants/simulation.ts`, `types/sensing.ts` |
| `services/ws.service.test.ts` | `services/ws.service.ts` | `constants/websocket.ts`, `stores/poseStore.ts` |
| `stores/matStore.test.ts` | `stores/matStore.ts` | `types/mat.ts` |
| `stores/poseStore.test.ts` | `stores/poseStore.ts` | `utils/ringBuffer.ts`, `types/sensing.ts` |
| `stores/settingsStore.test.ts` | `stores/settingsStore.ts` | `@react-native-async-storage/async-storage` |
| `utils/colorMap.test.ts` | `utils/colorMap.ts` | - |
| `utils/ringBuffer.test.ts` | `utils/ringBuffer.ts` | - |
| `utils/urlValidator.test.ts` | `utils/urlValidator.ts` | - |
| `screens/LiveScreen.test.tsx` | `screens/LiveScreen/index.tsx` | `hooks/usePoseStream.ts`, `theme/ThemeContext.tsx` |
| `screens/MATScreen.test.tsx` | `screens/MATScreen/index.tsx` | `hooks/usePoseStream.ts`, `stores/matStore.ts` |
| `screens/SettingsScreen.test.tsx` | `screens/SettingsScreen/index.tsx` | `stores/settingsStore.ts`, `services/ws.service.ts` |
| `screens/VitalsScreen.test.tsx` | `screens/VitalsScreen/index.tsx` | `hooks/usePoseStream.ts`, `stores/poseStore.ts` |
| `screens/ZonesScreen.test.tsx` | `screens/ZonesScreen/index.tsx` | `stores/poseStore.ts`, `screens/ZonesScreen/useOccupancyGrid.ts` |

### 4.2 核心数据流路径

```
[WebSocket Server] 
       ↓
[ws.service.ts] --subscribe()--> [usePoseStream Hook]
       ↓                              ↓
[poseStore.ts]                 [LiveScreen/VitalsScreen/ZonesScreen]
       ↓
[Component Props]
```

### 4.3 关键测试断言示例

#### WebSocket URL 构建测试 (ws.service.test.ts)

```typescript
// 关键 bug-fix 验证：确保不使用硬编码端口 3001
it('uses the same port as the HTTP URL', () => {
  ws.connect('http://192.168.1.10:3000');
  expect(capturedUrls.pop()).toBe('ws://192.168.1.10:3000/ws/sensing');
  
  ws2.connect('http://myserver.local:8080');
  expect(capturedUrls.pop()).toBe('ws://myserver.local:8080/ws/sensing');
  
  // 验证没有硬编码 3001
  for (const url of capturedUrls) {
    expect(url).not.toContain(':3001');
  }
});
```

#### API 重试机制测试 (api.service.test.ts)

```typescript
// 验证 1 次初始 + 2 次重试 = 3 次调用
it('retries up to 2 times on failure then throws', async () => {
  mockRequest.mockRejectedValue(new Error('fail'));
  await expect(apiService.get('/flaky')).rejects.toEqual(
    expect.objectContaining({ message: 'fail' })
  );
  expect(mockRequest).toHaveBeenCalledTimes(3);
});
```

---

## 5. 依赖与外部交互

### 5.1 测试依赖矩阵

| 依赖类型 | 依赖包 | 用途 |
|----------|--------|------|
| 测试框架 | `jest@^30.2.0` | 测试运行器 |
| 测试框架 | `jest-expo@^55.0.9` | Expo 集成 |
| React 测试 | `@testing-library/react-native@^13.3.3` | 组件渲染与查询 |
| React 测试 | `@testing-library/jest-native@^5.4.3` | 自定义匹配器 |
| 类型定义 | `@types/jest@^30.0.0` | TypeScript 支持 |
| 动画 Mock | `react-native-reanimated/mock` | Reanimated 动画 Mock |

### 5.2 被 Mock 的外部模块

| 模块 | Mock 位置 | Mock 策略 |
|------|-----------|-----------|
| `@react-native-async-storage/async-storage` | `jest.setup.ts` | 官方提供的 mock |
| `react-native-wifi-reborn` | `jest.setup.ts` | 空实现 |
| `react-native-reanimated` | `jest.setup.ts` | 官方 mock |
| `react-native-webview` | `jest.setup.ts` | View 组件替换 |
| `react-native-svg` | 各测试文件 | View 组件替换 |

### 5.3 运行时依赖

| 被测模块 | 运行时依赖 | 说明 |
|----------|------------|------|
| `api.service.ts` | `axios` | HTTP 客户端 |
| `ws.service.ts` | `global.WebSocket` | 原生 WebSocket |
| `rssi.service.ts` | `react-native-wifi-reborn` | WiFi 扫描 (native) |
| `settingsStore.ts` | `@react-native-async-storage/async-storage` | 持久化存储 |
| `poseStore.ts` | `zustand` | 状态管理 |
| `matStore.ts` | `zustand` | 状态管理 |

### 5.4 平台适配测试策略

```typescript
// RSSI 服务根据平台加载不同实现
// Jest 环境 (jsdom/node) 默认加载 web 实现

// rssi.service.ts 中的平台分发逻辑:
function getPlatformService(): RssiService {
  if (Platform.OS === 'android') {
    return require('./rssi.service.android').rssiService;
  } else if (Platform.OS === 'ios') {
    return require('./rssi.service.ios').rssiService;
  } else {
    return require('./rssi.service.web').rssiService;  // Jest 加载此实现
  }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险点

#### 6.1.1 测试覆盖盲区

| 风险项 | 严重程度 | 说明 |
|--------|----------|------|
| `HudOverlay.tsx` 为空文件 | 低 | 组件实际为空，测试仅验证模块存在性 |
| 原生平台代码未测试 | 中 | `rssi.service.android.ts` / `rssi.service.ios.ts` 无测试 |
| WebView 交互未深度测试 | 中 | 仅 Mock 渲染，未测试 JS Bridge 通信 |
| 动画时序测试不足 | 低 | Reanimated 动画仅验证渲染，未验证时序 |
| 网络错误场景覆盖有限 | 中 | API 测试主要覆盖超时，未覆盖网络断开 |

#### 6.1.2 测试稳定性风险

| 风险项 | 说明 | 建议 |
|--------|------|------|
| 定时器依赖 | 多个测试使用 `jest.useFakeTimers()`，可能相互影响 | 确保每个测试独立清理 |
| 全局状态污染 | Store 测试依赖 `reset()` 方法 | 验证所有 Store 都有 reset 方法 |
| 模块缓存 | `jest.isolateModules` 使用不当可能导致状态泄漏 | 审查所有 isolateModules 用法 |

### 6.2 边界条件处理

#### 6.2.1 已验证的边界条件

```typescript
// RingBuffer 边界测试
- 容量为 0 (抛出错误)
- 容量为负数 (抛出错误)
- 容量为 NaN (抛出错误)
- 容量为 Infinity (抛出错误)
- 容量为小数 (向下取整)

// OccupancyGrid 边界测试
- 空 values 数组
- 400 元素完整数组
- 超出 0-1 范围的值 (钳制处理)
- NaN 值处理

// SignalBar 边界测试
- 负数输入 (钳制到 0)
- 大于 1 输入 (钳制到 100%)
- 0 值显示
- 1 值显示

// URL Validator 边界测试
- 空字符串
- 仅空白字符
- null/undefined
- 数字输入
- 非法协议 (ftp, file)
- 无 host 的 URL
```

#### 6.2.2 未覆盖的边界条件

- 超大数组性能测试 (OccupancyGrid values > 10000)
- 特殊字符 SSID (RSSI 扫描)
- WebSocket 消息格式异常
- AsyncStorage 存储满异常

### 6.3 改进建议

#### 6.3.1 测试覆盖增强

| 优先级 | 建议 | 预期收益 |
|--------|------|----------|
| P1 | 添加 `rssi.service.android.ts` / `rssi.service.ios.ts` 的集成测试 | 覆盖原生平台代码 |
| P1 | 添加 WebView Bridge 的 E2E 测试 | 验证 JS 通信协议 |
| P2 | 添加组件交互测试 (fireEvent) | 验证用户交互流程 |
| P2 | 添加性能测试 (渲染时间、内存使用) | 发现性能回归 |
| P3 | 添加截图对比测试 | 防止 UI 回归 |

#### 6.3.2 测试架构优化

```typescript
// 建议1: 统一工厂函数位置
// 当前：各测试文件重复定义 makeFrame, makeSurvivor
// 建议：提取到 test-utils.tsx 或单独 factories.ts

// 建议2: 添加测试数据生成器 (faker)
import { faker } from '@faker-js/faker';
const makeRandomFrame = (): SensingFrame => ({
  timestamp: faker.date.recent().getTime(),
  nodes: faker.helpers.multiple(makeNode, { count: { min: 1, max: 5 } }),
  // ...
});

// 建议3: 添加 API 契约测试
// 验证前后端 API 协议一致性
```

#### 6.3.3 CI/CD 集成建议

```yaml
# 建议的 GitHub Actions 配置
name: Mobile Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      - name: Install dependencies
        run: cd ui/mobile && npm ci
      - name: Run tests
        run: cd ui/mobile && npm test -- --coverage
      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

### 6.4 技术债务追踪

| 债务项 | 位置 | 建议处理方案 |
|--------|------|--------------|
| HudOverlay 为空实现 | `components/HudOverlay.tsx` | 补充实现或移除组件 |
| 测试文件中的重复 Mock | 多个测试文件 | 提取到 `__mocks__` 目录 |
| 硬编码的测试数据 | 各测试文件 | 使用 faker 生成随机数据 |
| 缺少 E2E 测试 | 整个项目 | 引入 Detox 或 Appium |

---

## 7. 附录

### 7.1 测试执行命令

```bash
# 运行所有测试
cd ui/mobile && npm test

# 运行特定测试文件
npm test -- stores/poseStore.test.ts

# 运行带覆盖率报告
npm test -- --coverage

# 运行并监听文件变化
npm test -- --watch
```

### 7.2 测试文件统计

| 类别 | 文件数 | 测试用例数 (估算) |
|------|--------|-------------------|
| 组件测试 | 7 | ~35 |
| Hook 测试 | 3 | ~15 |
| 服务测试 | 4 | ~45 |
| Store 测试 | 3 | ~50 |
| 工具测试 | 3 | ~35 |
| 屏幕测试 | 5 | ~25 |
| **总计** | **25** | **~205** |

### 7.3 相关文档引用

- Jest 官方文档: https://jestjs.io/
- React Native Testing Library: https://callstack.github.io/react-native-testing-library/
- Zustand 测试指南: https://docs.pmnd.rs/zustand/guides/testing
