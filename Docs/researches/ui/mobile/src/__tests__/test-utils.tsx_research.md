# test-utils.tsx 深度研究文档

> 目标文件：`ui/mobile/src/__tests__/test-utils.tsx`  
> 研究范围：ui/mobile 模块内的代码、配置、测试及依赖上下文  
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 文件定位

`test-utils.tsx` 是 WiFi-DensePose Mobile 应用的**测试基础设施文件**，位于 `__tests__` 目录下，专门为 React Native 组件测试提供统一的渲染封装。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **Provider 封装** | 为被测组件包裹必要的 React Context Provider，避免每个测试重复编写模板代码 |
| **导航集成** | 提供可选的 NavigationContainer 包装，支持测试依赖导航的组件 |
| **渲染统一** | 基于 `@testing-library/react-native` 提供一致的 `render` API |

### 1.3 使用场景

该工具函数主要服务于以下测试场景：

1. **组件单元测试** - 测试独立 UI 组件（如 `ConnectionBanner`, `SignalBar`）
2. **屏幕集成测试** - 测试完整屏幕组件（如 `LiveScreen`, `SettingsScreen`）
3. **Hook 测试支持** - 为使用 Theme 或其他 Context 的 Hook 提供测试环境

---

## 2. 功能点目的

### 2.1 TestProviders 组件

```typescript
const TestProviders = ({ children }: TestProvidersProps) => (
  <GestureHandlerRootView style={{ flex: 1 }}>
    <SafeAreaProvider>
      <ThemeProvider>{children}</ThemeProvider>
    </SafeAreaProvider>
  </GestureHandlerRootView>
);
```

**目的**：提供基础运行环境

- **GestureHandlerRootView**: 支持 `react-native-gesture-handler` 的手势事件处理
- **SafeAreaProvider**: 提供安全区域上下文，避免刘海屏/手势条遮挡
- **ThemeProvider**: 注入主题上下文（颜色、字体、间距），被测组件可使用 `useTheme()` Hook

### 2.2 TestProvidersWithNavigation 组件

```typescript
const TestProvidersWithNavigation = ({ children }: TestProvidersProps) => (
  <TestProviders>
    <NavigationContainer>{children}</NavigationContainer>
  </TestProviders>
);
```

**目的**：扩展基础 Provider，添加 React Navigation 支持

- **NavigationContainer**: 提供导航上下文，支持 `useNavigation()`、`useRoute()` 等 Hook

### 2.3 renderWithProviders 函数

```typescript
export const renderWithProviders = (
  ui: React.ReactElement,
  { withNavigation, ...options }: RenderWithProvidersOptions = {},
) => {
  return render(ui, {
    ...options,
    wrapper: withNavigation ? TestProvidersWithNavigation : TestProviders,
  });
};
```

**目的**：统一渲染入口

- 封装 `@testing-library/react-native` 的 `render` 函数
- 根据 `withNavigation` 选项自动选择包装器
- 透传其他 `RenderOptions` 参数（如 `initialState`）

---

## 3. 具体技术实现

### 3.1 关键流程

```
测试文件调用
    ↓
renderWithProviders(ui, options)
    ↓
解析 withNavigation 选项
    ├── false/undefined → 使用 TestProviders
    └── true → 使用 TestProvidersWithNavigation
    ↓
调用 @testing-library/react-native 的 render
    ↓
返回 { getByText, queryByTestId, toJSON, ... }
```

### 3.2 数据结构

#### TestProvidersProps
```typescript
type TestProvidersProps = PropsWithChildren<object>;
// 等价于: { children?: ReactNode }
```

#### RenderWithProvidersOptions
```typescript
interface RenderWithProvidersOptions extends Omit<RenderOptions, 'wrapper'> {
  withNavigation?: boolean;  // 是否启用导航容器
}
```

### 3.3 Provider 层级结构

```
GestureHandlerRootView (flex: 1)
└── SafeAreaProvider
    └── ThemeProvider
        └── [NavigationContainer] (可选)
            └── {children} (被测组件)
```

### 3.4 依赖库版本

| 库 | 版本 | 用途 |
|----|------|------|
| `@testing-library/react-native` | ^13.3.3 | 核心测试渲染 API |
| `@react-navigation/native` | ^7.1.31 | 导航容器 |
| `react-native-gesture-handler` | ~2.30.0 | 手势处理根视图 |
| `react-native-safe-area-context` | ~5.6.2 | 安全区域上下文 |

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

```
test-utils.tsx
├── imports
│   ├── react (PropsWithChildren)
│   ├── @testing-library/react-native (render, RenderOptions)
│   ├── @react-navigation/native (NavigationContainer)
│   ├── react-native-gesture-handler (GestureHandlerRootView)
│   ├── react-native-safe-area-context (SafeAreaProvider)
│   └── @/theme/ThemeContext (ThemeProvider)
```

### 4.2 ThemeProvider 依赖链

```
@/theme/ThemeContext
├── @/theme/colors      - 颜色定义
├── @/theme/spacing     - 间距定义
├── @/theme/typography  - 字体定义
└── @/stores/settingsStore - 主题持久化状态
```

### 4.3 相关测试文件（调用方）

当前代码库中 **没有测试文件实际导入 `test-utils.tsx`**。各测试文件采用各自独立的渲染封装：

| 测试文件 | 当前做法 |
|----------|----------|
| `ConnectionBanner.test.tsx` | 内联定义 `renderWithTheme` |
| `SignalBar.test.tsx` | 内联定义 `renderWithTheme` |
| `LiveScreen.test.tsx` | 直接使用 `ThemeProvider` 包裹 |
| `SettingsScreen.test.tsx` | 直接使用 `ThemeProvider` 包裹 |
| `MATScreen.test.tsx` | 直接使用 `ThemeProvider` 包裹 |
| `VitalsScreen.test.tsx` | 直接使用 `ThemeProvider` 包裹 |

### 4.4 Jest 配置链

```
jest.config.js
├── preset: 'jest-expo'
├── setupFiles: ['jest.setup.pre.js', ...expoPreset.setupFiles]
├── setupFilesAfterEnv: ['jest.setup.ts']
└── transformIgnorePatterns: [node_modules 白名单]

jest.setup.pre.js  - 全局变量保护（Expo 兼容性）
jest.setup.ts      - 全局 Mock 定义
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

```typescript
// React Native 核心
import React, { PropsWithChildren } from 'react';

// 测试库
import { render, type RenderOptions } from '@testing-library/react-native';

// 导航
import { NavigationContainer } from '@react-navigation/native';

// 手势处理
import { GestureHandlerRootView } from 'react-native-gesture-handler';

// 安全区域
import { SafeAreaProvider } from 'react-native-safe-area-context';

// 项目内部 - 主题系统
import { ThemeProvider } from '@/theme/ThemeContext';
```

### 5.2 主题系统集成

`ThemeProvider` 通过 React Context 提供以下值：

```typescript
type ThemeContextValue = {
  colors: typeof colors;      // 18 个颜色常量
  typography: typeof typography;  // 7 种字体预设
  spacing: typeof spacing;    // 5 档间距值
  isDark: boolean;           // 当前是否为深色模式
};
```

### 5.3 路径别名配置

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

### 5.4 与 Expo 的集成

- 使用 `jest-expo` preset 提供 React Native 测试环境
- 需要特殊处理 `transformIgnorePatterns` 以支持 Expo 模块
- `jest.setup.pre.js` 解决 Expo 全局变量与 Jest 30 的兼容性问题

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| **零使用率** | 中 | 文件存在但未被任何测试导入，成为"死代码" |
| **重复实现** | 中 | 各测试文件重复编写 `renderWithTheme`，增加维护成本 |
| **Provider 不完整** | 低 | 缺少 Zustand Store、WebSocket 等全局状态 Provider |
| **类型安全** | 低 | `PropsWithChildren<object>` 可优化为更具体的类型 |

### 6.2 边界情况

1. **异步初始化**: `ThemeProvider` 内部异步读取 `settingsStore`，测试时可能触发异步更新
2. **平台差异**: `GestureHandlerRootView` 在 Web 平台可能行为不同
3. **内存泄漏**: 长时间运行的测试可能累积 Provider 实例

### 6.3 改进建议

#### 建议 1: 推广使用（高优先级）

将现有测试文件中的内联 `renderWithTheme` 替换为 `renderWithProviders`：

```typescript
// 替换前 (ConnectionBanner.test.tsx)
const renderWithTheme = (ui: React.ReactElement) =>
  render(<ThemeProvider>{ui}</ThemeProvider>);

// 替换后
import { renderWithProviders } from './test-utils';
const renderWithTheme = (ui: React.ReactElement) =>
  renderWithProviders(ui);
```

#### 建议 2: 扩展 Provider 支持（中优先级）

添加 Store 和 Service Mock 支持：

```typescript
interface RenderWithProvidersOptions extends Omit<RenderOptions, 'wrapper'> {
  withNavigation?: boolean;
  withMockStores?: boolean;  // 自动注入 Mock Zustand stores
  withMockServices?: boolean; // 自动 Mock API/WebSocket 服务
}
```

#### 建议 3: 添加测试辅助函数（低优先级）

```typescript
// 添加常用测试工具
export const waitForAnimation = () => 
  act(async () => { await new Promise(r => setTimeout(r, 0)); });

export const createMockFrame = (overrides?: Partial<SensingFrame>): SensingFrame => ({
  // 默认模拟数据
  ...overrides
});
```

#### 建议 4: 类型优化（低优先级）

```typescript
// 更严格的类型定义
type TestProvidersProps = PropsWithChildren<Record<string, never>>;
// 或
type TestProvidersProps = { children: React.ReactNode };
```

### 6.4 与项目架构的关系

```
ui/mobile/src/__tests__/
├── test-utils.tsx          # 测试基础设施（本文件）
├── components/             # 组件测试
├── screens/                # 屏幕测试
├── hooks/                  # Hook 测试
├── services/               # 服务测试
└── stores/                 # 状态管理测试
```

`test-utils.tsx` 应作为测试层的**单一事实来源**，统一测试环境配置，但目前处于"有设施不用"的状态。

---

## 7. 总结

`test-utils.tsx` 是一个设计良好的测试基础设施文件，提供了：

1. **分层 Provider 架构** - 从基础手势处理到主题系统的完整包裹
2. **可选导航支持** - 通过 `withNavigation` 参数灵活控制
3. **类型安全** - TypeScript 类型定义完整

然而，当前项目实践中**没有测试文件使用该工具**，各测试文件采用重复的内联实现。建议：

1. 统一测试文件使用 `renderWithProviders`
2. 根据测试需求扩展 Provider 支持
3. 考虑添加更多测试辅助函数

---

*文档生成时间: 2026-04-05*  
*研究范围: ui/mobile/src 及其测试配置*
