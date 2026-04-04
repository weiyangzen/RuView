# ThemeContext.tsx 研究文档

## 场景与职责

`ThemeContext.tsx` 是 WiFi-DensePose 移动端应用的主题系统核心，负责：

1. **主题模式管理**：支持 `light` / `dark` / `system` 三种主题模式，其中 `system` 模式跟随操作系统深色/浅色设置
2. **主题上下文提供**：通过 React Context 向整个组件树注入统一的主题值（颜色、排版、间距、深色状态）
3. **与设置存储集成**：从 `settingsStore` 读取用户持久化的主题偏好，并在应用启动时恢复
4. **导航主题同步**：在 `App.tsx` 中配合 `@react-navigation/native` 的 `DarkTheme` 进行导航栏主题定制

该文件是主题系统的"心脏"，所有 UI 组件通过 `useTheme()` hook 或直接使用 `colors`/`spacing`/`typography` 常量访问主题值。

## 功能点目的

### 1. 主题模式类型定义 (`ThemeMode`)
```typescript
export type ThemeMode = 'light' | 'dark' | 'system';
```
- 明确限定三种合法主题模式，为类型安全提供基础
- 被 `settingsStore.ts` 和 `ThemePicker.tsx` 共同引用

### 2. 主题上下文值类型 (`ThemeContextValue`)
```typescript
export type ThemeContextValue = {
  colors: typeof colors;
  typography: typeof typography;
  spacing: typeof spacing;
  isDark: boolean;
};
```
- 聚合所有主题相关数据，提供统一的访问接口
- 使用 `typeof` 推导确保类型与源文件同步

### 3. 回退主题值 (`fallbackThemeValue`)
- 作为 `React.createContext` 的默认值
- 默认 `isDark: true`，确保在 Provider 未挂载时（如测试环境）仍有一致的外观

### 4. 主题模式校验 (`isValidThemeMode`)
- 运行时类型守卫，防止非法值进入状态
- 在 `readThemeFromSettings` 中用于过滤存储中的脏数据

### 5. 设置存储读取 (`readThemeFromSettings`)
- 通过动态 `import()` 延迟加载 `settingsStore`，避免循环依赖
- 支持两种状态访问器模式（`useSettingsStore` / `useStore`），提供向后兼容性
- 在 `useEffect` 中异步执行，不阻塞渲染

### 6. 主题提供者组件 (`ThemeProvider`)
- 使用 `useColorScheme()` 监听系统主题变化
- 根据 `themeMode` 和 `systemScheme` 计算最终的 `isDark` 布尔值
- 将 `colors`、`typography`、`spacing`、`isDark` 注入 Context

## 具体技术实现

### 关键流程：主题初始化

```
App.tsx 渲染
  └── ThemeProvider 挂载
        ├── useState('system') 初始化 themeMode
        ├── useEffect 触发
        │     └── readThemeFromSettings()
        │           ├── 动态 import('../stores/settingsStore')
        │           ├── 尝试 useSettingsStore.getState().theme
        │           └── 返回存储值或 'system'
        └── setThemeMode(存储值)
  └── 重新渲染，isDark 根据 themeMode + systemScheme 计算
```

### 关键流程：深色模式计算逻辑

```typescript
const isDark = themeMode === 'dark' || (themeMode === 'system' && systemScheme === 'dark');
```

| themeMode | systemScheme | isDark |
|-----------|-------------|--------|
| dark      | any         | true   |
| light     | any         | false  |
| system    | dark        | true   |
| system    | light       | false  |

### 数据结构

```typescript
// 上下文对象结构
interface ThemeContextValue {
  colors: { bg: '#0A0E1A', surface: '#111827', ... }  // 15个颜色键
  typography: { displayXl: {...}, bodyMd: {...}, ... } // 9个排版预设
  spacing: { xs: 4, sm: 8, md: 12, ... }               // 8个间距等级
  isDark: boolean
}
```

### 协议/接口

- **React Context API**: `React.createContext<ThemeContextValue>`
- **React Native API**: `useColorScheme()` from `'react-native'`
- **Zustand 集成**: 通过 `getState()` 读取持久化存储

## 关键代码路径与文件引用

### 本文件内部结构

```
ui/mobile/src/theme/ThemeContext.tsx
├── 类型定义 (L1-L18)
│   ├── ThemeMode
│   ├── ThemeContextValue
│   └── fallbackThemeValue
├── 工具函数 (L20-L45)
│   ├── isValidThemeMode
│   └── readThemeFromSettings
└── 组件定义 (L47-L70)
    └── ThemeProvider
```

### 上游调用方（谁使用 ThemeContext）

| 文件路径 | 使用方式 | 说明 |
|---------|---------|------|
| `ui/mobile/App.tsx` | `<ThemeProvider>` 包裹根组件 | 应用入口挂载 |
| `ui/mobile/src/hooks/useTheme.ts` | `useContext(ThemeContext)` | 自定义 hook 封装 |
| `ui/mobile/src/components/ThemedText.tsx` | `useTheme()` | 主题化文本组件 |
| `ui/mobile/src/components/ThemedView.tsx` | `useTheme()` | 主题化视图组件 |
| `ui/mobile/src/__tests__/components/*.test.tsx` | `<ThemeProvider>` 包裹测试组件 | 测试辅助 |

### 下游依赖（ThemeContext 依赖谁）

| 文件路径 | 依赖内容 | 说明 |
|---------|---------|------|
| `ui/mobile/src/theme/colors.ts` | `colors` 对象 | 颜色常量 |
| `ui/mobile/src/theme/spacing.ts` | `spacing` 对象 | 间距常量 |
| `ui/mobile/src/theme/typography.ts` | `typography` 对象 | 排版常量 |
| `ui/mobile/src/stores/settingsStore.ts` | `useSettingsStore` | 动态导入 |

## 依赖与外部交互

### 运行时依赖

```typescript
import React, { PropsWithChildren, useEffect, useState } from 'react';
import { useColorScheme } from 'react-native';
```

- **react**: React 核心库，提供 Context、Hook API
- **react-native**: 提供 `useColorScheme` 系统主题检测

### 项目内部依赖

| 模块 | 导入方式 | 用途 |
|-----|---------|------|
| `colors.ts` | 静态 import | 颜色常量注入 Context |
| `spacing.ts` | 静态 import | 间距常量注入 Context |
| `typography.ts` | 静态 import | 排版常量注入 Context |
| `settingsStore.ts` | 动态 import() | 延迟加载避免循环依赖 |

### 测试依赖

所有组件测试通过 `renderWithTheme` 辅助函数包裹被测组件：

```typescript
const renderWithTheme = (ui: React.ReactElement) =>
  render(<ThemeProvider>{ui}</ThemeProvider>);
```

测试文件：`OccupancyGrid.test.tsx`, `SparklineChart.test.tsx`, `StatusDot.test.tsx`, `SignalBar.test.tsx`, `ConnectionBanner.test.tsx`

## 风险、边界与改进建议

### 已知风险

1. **颜色常量非响应式**：`colors` 是静态导入的常量对象，当前实现不支持真正的亮色/暗色两套配色方案切换。虽然 `isDark` 被计算出来，但 `colors` 始终是同一套深色配色。
   - 影响：用户选择 `light` 模式后，UI 仍然是深色外观
   - 缓解：当前设计本身就是深色优先，light 模式仅作为占位

2. **动态导入失败静默**：`readThemeFromSettings` 中 `catch` 块为空，如果 `settingsStore` 加载失败，回退到 `system` 模式，但无日志记录
   - 影响：调试主题加载问题时缺乏线索

3. **Context 默认值风险**：`fallbackThemeValue` 使用静态 `colors`，如果 `colors.ts` 被修改但 Provider 未挂载，测试可能通过不一致的值渲染

### 边界情况

| 场景 | 行为 |
|-----|------|
| settingsStore 不存在 | 回退到 `system` 模式 |
| settingsStore.theme 为非法值 | 回退到 `system` 模式（通过 `isValidThemeMode` 过滤）|
| useColorScheme() 返回 null | 回退到 `light`（`?? 'light'`）|
| 服务端渲染（SSR）| `useColorScheme` 可能不可用，需额外处理 |

### 改进建议

1. **实现真正的亮色配色方案**
   ```typescript
   // 建议：创建 colors.light.ts 和 colors.dark.ts
   const colorSchemes = { light: lightColors, dark: darkColors };
   const activeColors = colorSchemes[isDark ? 'dark' : 'light'];
   ```

2. **添加主题加载日志**
   ```typescript
   catch (err) {
     console.warn('[ThemeContext] Failed to read theme from settings:', err);
   }
   ```

3. **支持主题切换动画**：在 `isDark` 变化时，可以配合 `react-native-reanimated` 实现平滑过渡

4. **考虑使用 React Native 的 Appearance API 事件监听**：当前 `useColorScheme` 已经处理了系统主题变化，但如果需要更细粒度控制，可以订阅 `Appearance.addChangeListener`

5. **Context 拆分优化**：如果性能成为问题，可以将 `colors`、`typography`、`spacing`、`isDark` 拆分为独立的 Context，避免不必要的重渲染
