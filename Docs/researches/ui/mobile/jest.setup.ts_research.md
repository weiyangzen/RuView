# jest.setup.ts 研究文档

## 场景与职责

`jest.setup.ts` 是 Jest 测试的环境后置设置文件，在测试框架初始化完成后执行。它负责配置模块 mock、替换原生模块实现，确保测试在隔离、可预测的环境中运行。

## 功能点目的

1. **模块 Mock**：替换原生模块为测试友好实现
2. **存储 Mock**：模拟 AsyncStorage 避免持久化副作用
3. **原生功能 Mock**：模拟 WiFi、动画、WebView 等原生功能
4. **测试环境隔离**：确保测试间无状态泄漏

## 具体技术实现

### AsyncStorage Mock
```typescript
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);
```

**实现细节**：
- 使用官方提供的 mock 实现
- 数据存储在内存中，测试结束后自动清理
- 支持所有 AsyncStorage API（getItem, setItem, removeItem 等）

### WiFi 管理 Mock
```typescript
jest.mock('react-native-wifi-reborn', () => ({
  loadWifiList: jest.fn(async () => []),
}));
```

**Mock 行为**：
- `loadWifiList` 返回空数组
- 异步函数，模拟真实 API 签名
- 可在测试中覆盖返回值

**使用示例**：
```typescript
import WifiManager from 'react-native-wifi-reborn';

it('should scan WiFi networks', async () => {
  (WifiManager.loadWifiList as jest.Mock).mockResolvedValue([
    { SSID: 'TestNetwork', level: -50 }
  ]);
  
  const networks = await scanNetworks();
  expect(networks).toHaveLength(1);
});
```

### Reanimated Mock
```typescript
jest.mock('react-native-reanimated', () =>
  require('react-native-reanimated/mock')
);
```

**Mock 内容**：
- 动画值直接同步执行
- `useSharedValue` 返回普通对象
- `useAnimatedStyle` 直接返回样式对象
- 所有 worklet 函数在 JS 线程同步执行

**限制**：
- 无法测试真实动画行为
- 布局动画不生效
- 手势处理简化

### WebView Mock
```typescript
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

**实现细节**：
- 使用 RN `View` 组件替代真实 WebView
- 保留所有 props 传递
- 支持命名导出和默认导出
- TypeScript 类型兼容

## 关键代码路径与文件引用

### 被引用方
| 文件 | 引用方式 |
|------|----------|
| `jest.config.js` | `setupFilesAfterEnv: ['<rootDir>/jest.setup.ts']` |

### Mock 的模块
| 模块 | 来源 | 用途 |
|------|------|------|
| `@react-native-async-storage/async-storage` | 官方 mock | 存储模拟 |
| `react-native-wifi-reborn` | 自定义 mock | WiFi 扫描模拟 |
| `react-native-reanimated` | 官方 mock | 动画模拟 |
| `react-native-webview` | 自定义 mock | WebView 模拟 |

### 执行时机
```
Jest 启动
├── 初始化测试环境
├── 执行 setupFilesAfterEnv (jest.setup.ts) ← 当前文件
│   ├── 注册模块 mock
│   ├── 替换原生实现
│   └── 配置全局测试工具
└── 运行测试文件
```

## 依赖与外部交互

### Mock 层次
```
测试代码
├── 导入 react-native-wifi-reborn
├── Jest 拦截导入
├── 返回 mock 实现
└── 测试使用模拟数据
```

### 相关测试工具
| 工具 | 用途 |
|------|------|
| `@testing-library/react-native` | 组件测试工具 |
| `@testing-library/jest-native` | 自定义匹配器 |

## 风险、边界与改进建议

### 风险
1. **Mock 不完整**：新增原生模块需要手动添加 mock
2. **行为差异**：mock 与真实实现行为可能不同
3. **类型丢失**：mock 可能丢失 TypeScript 类型信息
4. **测试虚假通过**：mock 可能掩盖真实问题

### 边界
1. **仅测试环境**：不影响生产代码
2. **Jest 特定**：使用 Jest 的 mock API
3. **全局影响**：影响所有测试文件

### 改进建议

1. **添加更多常用 Mock**：
```typescript
// 网络请求
jest.mock('axios');

// 导航
jest.mock('@react-navigation/native', () => ({
  useNavigation: () => ({
    navigate: jest.fn(),
    goBack: jest.fn(),
  }),
  useRoute: () => ({
    params: {},
  }),
}));

// 安全区域
jest.mock('react-native-safe-area-context', () => ({
  SafeAreaProvider: ({ children }: { children: React.ReactNode }) => children,
  useSafeAreaInsets: () => ({ top: 0, left: 0, right: 0, bottom: 0 }),
}));

// 矢量图标
jest.mock('@expo/vector-icons', () => ({
  Ionicons: 'Ionicons',
}));
```

2. **添加全局测试工具**：
```typescript
// 扩展 expect
import '@testing-library/jest-native/extend-expect';

// 全局测试工具
global.flushPromises = () => new Promise(resolve => setImmediate(resolve));

// 静音 console 警告
global.suppressConsole = () => {
  jest.spyOn(console, 'warn').mockImplementation(() => {});
  jest.spyOn(console, 'error').mockImplementation(() => {});
};
```

3. **添加 Mock 清理**：
```typescript
afterEach(() => {
  jest.clearAllMocks();
});

afterAll(() => {
  jest.restoreAllMocks();
});
```

4. **类型安全改进**：
```typescript
// 为 mock 添加类型
type Mocked<T> = T & {
  [K in keyof T]: T[K] extends (...args: any[]) => any 
    ? jest.Mock<ReturnType<T[K]>, Parameters<T[K]>> 
    : T[K];
};

declare global {
  function flushPromises(): Promise<void>;
}
```

5. **模块化 Mock 配置**：
```typescript
// 将 mock 分离到单独文件
import './mocks/asyncStorage';
import './mocks/wifi';
import './mocks/reanimated';
import './mocks/webview';
```

6. **条件 Mock**：
```typescript
// 根据环境选择 mock 深度
const DEEP_MOCK = process.env.DEEP_MOCK === 'true';

if (DEEP_MOCK) {
  jest.mock('./src/services/api.service', () => ({
    apiService: {
      get: jest.fn(),
      post: jest.fn(),
    },
  }));
}
```

7. **添加缺失的 Mock**：
```typescript
// 模拟 Expo 模块
jest.mock('expo-status-bar', () => ({
  StatusBar: () => null,
}));

// 模拟手势处理
jest.mock('react-native-gesture-handler', () => ({
  GestureHandlerRootView: ({ children }: { children: React.ReactNode }) => children,
  PanGestureHandler: 'PanGestureHandler',
}));

// 模拟 Zustand persist
jest.mock('zustand/middleware', () => ({
  persist: (config: any) => config,
  createJSONStorage: () => ({
    getItem: jest.fn(),
    setItem: jest.fn(),
    removeItem: jest.fn(),
  }),
}));
```
