# useTheme.ts 深度研究文档

## 场景与职责

`useTheme` 是 WiFi-DensePose 移动端应用中最简洁的 React Hook 之一，负责提供对主题上下文的访问。它作为 `ThemeContext` 的封装器，使组件能够便捷地获取当前主题配置（颜色、字体、间距、暗/亮模式状态）。

### 核心职责
1. **主题上下文访问**：封装 `useContext(ThemeContext)` 调用
2. **类型安全**：提供 `ThemeContextValue` 类型的返回值
3. **简化 API**：为组件提供简洁的主题消费方式

## 功能点目的

### 1. 主题数据获取
- **目的**：让组件能够访问统一的主题配置
- **实现**：简单的 `useContext` 封装
- **返回值**：包含颜色、字体、间距和暗模式标志的对象

### 2. 类型安全封装
- **目的**：确保 TypeScript 类型推断正确
- **实现**：显式声明返回类型 `ThemeContextValue`

## 具体技术实现

### 关键流程

```
组件调用 useTheme()
    │
    ▼
useContext(ThemeContext)
    │
    ▼
返回 ThemeContextValue
    │
    ├──► colors: ColorPalette
    ├──► typography: TypographyStyles  
    ├──► spacing: SpacingScale
    └──► isDark: boolean
```

### 数据结构

#### ThemeContextValue 接口
```typescript
export type ThemeContextValue = {
  colors: typeof colors;        // 颜色调色板
  typography: typeof typography; // 字体样式
  spacing: typeof spacing;      // 间距规范
  isDark: boolean;              // 当前是否为暗模式
};
```

#### 颜色调色板（colors）
```typescript
{
  bg: '#0A0E1A',           // 背景色
  surface: '#111827',      // 表面色
  surfaceAlt: '#1A2233',   // 替代表面色
  accent: '#32B8C6',       // 强调色
  accentDim: '#1A6B73',    // 暗强调色
  danger: '#FF4757',       // 危险/错误色
  warn: '#FFA502',         // 警告色
  success: '#2ED573',      // 成功色
  textPrimary: '#E2E8F0',  // 主文本色
  textSecondary: '#94A3B8', // 次文本色
  muted: '#475569',        // 静音/禁用色
  border: '#1E293B',       // 边框色
  // ... 信号强度颜色等
}
```

#### 字体样式（typography）
```typescript
{
  displayXl: { fontSize: 48, fontWeight: '700', ... },
  displayLg: { fontSize: 32, fontWeight: '700', ... },
  displayMd: { fontSize: 24, fontWeight: '600' },
  labelLg: { fontSize: 16, fontWeight: '600', textTransform: 'uppercase', ... },
  labelMd: { fontSize: 12, fontWeight: '600', textTransform: 'uppercase', ... },
  bodyLg: { fontSize: 16, fontWeight: '400' },
  bodyMd: { fontSize: 14, fontWeight: '400' },
  bodySm: { fontSize: 12, fontWeight: '400' },
  mono: { fontFamily: Platform.OS === 'ios' ? 'Courier New' : 'monospace', ... },
}
```

#### 间距规范（spacing）
```typescript
{
  xs: 4,     // 超小间距
  sm: 8,     // 小间距
  md: 12,    // 中间距
  lg: 16,    // 大间距
  xl: 20,    // 超大间距
  xxl: 24,   // 2倍超大
  xxxl: 32,  // 3倍超大
  huge: 48,  // 巨大间距
}
```

## 关键代码路径与文件引用

### 直接依赖
| 文件 | 作用 |
|------|------|
| `ui/mobile/src/theme/ThemeContext.tsx` | 主题上下文定义和 Provider 实现 |

### 间接依赖
| 文件 | 作用 |
|------|------|
| `ui/mobile/src/theme/colors.ts` | 颜色调色板定义 |
| `ui/mobile/src/theme/typography.ts` | 字体样式定义 |
| `ui/mobile/src/theme/spacing.ts` | 间距规范定义 |
| `ui/mobile/src/stores/settingsStore.ts` | 主题模式持久化存储 |

### 调用关系图
```
useTheme.ts
    │
    └──► ThemeContext.tsx
            │
            ├──► colors.ts
            ├──► typography.ts
            ├──► spacing.ts
            └──► settingsStore.ts (读取主题模式)
```

## 依赖与外部交互

### 外部依赖

#### React / React Native
- `useContext`：访问上下文
- `useColorScheme`（在 ThemeContext 中）：检测系统主题

#### 主题系统架构
```
ThemeProvider (ThemeContext.tsx)
    │
    ├──► 读取系统颜色方案 (useColorScheme)
    │
    ├──► 读取用户设置 (settingsStore.theme)
    │       │
    │       ├──► 'light' ──► isDark = false
    │       ├──► 'dark' ──► isDark = true
    │       └──► 'system' ──► 跟随系统
    │
    └──► 提供 ThemeContextValue
```

## 风险、边界与改进建议

### 已知风险

#### 1. 无默认值保护
**风险**：如果在 `ThemeProvider` 外使用 `useTheme`，会抛出错误。
**当前状态**：React 默认行为，无额外保护。
**缓解措施**：确保应用根组件包裹 `ThemeProvider`。

### 边界情况

| 场景 | 行为 |
|------|------|
| 在 ThemeProvider 内使用 | 正常返回主题值 |
| 在 ThemeProvider 外使用 | 抛出 "useContext(...) is null" 错误 |
| 系统主题切换 | 若用户设置为 'system'，自动响应变化 |
| 用户手动切换主题 | 通过 settingsStore 持久化，ThemeProvider 响应更新 |

### 改进建议

#### 1. 添加 Provider 检查
```typescript
// 建议添加运行时检查
export const useTheme = (): ThemeContextValue => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
};
```

#### 2. 提供样式辅助函数
```typescript
// 建议扩展 Hook 功能
export const useTheme = () => {
  const theme = useContext(ThemeContext);
  
  // 辅助函数：根据信号强度获取颜色
  const getSignalColor = (level: number) => {
    if (level >= -50) return theme.colors.signalHigh;
    if (level >= -70) return theme.colors.signalMid;
    return theme.colors.signalLow;
  };
  
  return { ...theme, getSignalColor };
};
```

#### 3. 支持样式组合
```typescript
// 建议添加样式创建辅助
export const useTheme = () => {
  const theme = useContext(ThemeContext);
  
  const createStyle = (styleFn: (theme: ThemeContextValue) => object) => {
    return styleFn(theme);
  };
  
  return { ...theme, createStyle };
};

// 使用示例
const styles = useTheme().createStyle(theme => ({
  container: {
    backgroundColor: theme.colors.bg,
    padding: theme.spacing.md,
  },
}));
```

### 总结

`useTheme` 是一个极简但关键的 Hook，遵循 React 的 "单一职责" 原则。它的简洁性使得主题系统易于理解和维护，同时通过 TypeScript 类型确保了开发时的安全性。虽然代码量极少，但它是整个应用 UI 一致性的基石。
