# theme/index.ts 研究文档

## 场景与职责

`theme/index.ts` 是 WiFi-DensePose 移动端应用主题模块的**统一出口文件（Barrel File）**，负责将分散在多个子文件中的主题相关导出聚合到一个入口点，简化其他模块的导入路径。

该文件体现了**模块聚合模式（Barrel Pattern）**，是 TypeScript/React 项目中常见的代码组织方式。

## 功能点目的

### 1. 统一导出主题子模块

将四个主题相关文件的所有命名导出重新导出：

```typescript
export * from './colors';
export * from './spacing';
export * from './typography';
export * from './ThemeContext';
```

这使得其他模块可以通过单一导入语句获取所有主题资源：

```typescript
// 方式一：统一导入（推荐）
import { colors, spacing, typography, ThemeProvider, useTheme } from '@/theme';

// 方式二：单独导入（也支持）
import { colors } from '@/theme/colors';
```

### 2. 简化导入路径

配合 `tsconfig.json` 中的路径别名配置：

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

允许使用 `@/theme` 作为主题模块的简洁入口：

```typescript
import { colors, spacing } from '@/theme';
```

## 具体技术实现

### 代码结构

```typescript
// ui/mobile/src/theme/index.ts (4 行)
export * from './colors';
export * from './spacing';
export * from './typography';
export * from './ThemeContext';
```

### 导出内容汇总

| 导出源文件 | 导出内容 | 类型 |
|-----------|---------|------|
| `colors.ts` | `colors` 常量、`ColorKey` 类型 | 值 + 类型 |
| `spacing.ts` | `spacing` 常量 | 值 |
| `typography.ts` | `typography` 常量 | 值 |
| `ThemeContext.tsx` | `ThemeContext`、`ThemeProvider`、`ThemeContextValue`、`ThemeMode` | 值 + 类型 |

### 使用统计

通过代码库搜索，统计各导入方式的使用频率：

| 导入方式 | 使用次数 | 示例文件 |
|---------|---------|---------|
| `from '@/theme'` | 2 | `LiveHUD.tsx`, `MainTabs.tsx` |
| `from '../theme'` | 0 | - |
| `from '../theme/colors'` | 8+ | `StatusDot.tsx`, `SignalBar.tsx`, `ModeBadge.tsx` 等 |
| `from '../theme/spacing'` | 2 | `ThemePicker.tsx`, `SettingsScreen/index.tsx` |
| `from '../theme/typography'` | 1 | `ThemedText.tsx` |
| `from '../theme/ThemeContext'` | 2 | `ThemeContext.tsx` 内部, `useTheme.ts` |

## 关键代码路径与文件引用

### 本文件位置

```
ui/mobile/src/theme/index.ts (4 行)
```

### 上游调用方（谁使用 @/theme）

| 文件路径 | 导入内容 | 说明 |
|---------|---------|------|
| `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` | `colors, spacing` | HUD 界面样式 |
| `ui/mobile/src/navigation/MainTabs.tsx` | `colors` | 导航栏主题色 |

### 下游依赖（index.ts 聚合谁）

| 文件路径 | 说明 |
|---------|------|
| `ui/mobile/src/theme/colors.ts` | 颜色常量 |
| `ui/mobile/src/theme/spacing.ts` | 间距常量 |
| `ui/mobile/src/theme/typography.ts` | 排版常量 |
| `ui/mobile/src/theme/ThemeContext.tsx` | 主题上下文 |

## 依赖与外部交互

### 编译时依赖

- **TypeScript**: 处理 `export *` 语法和路径别名解析
- **tsconfig.json**: `"@/*": ["./src/*"]` 路径映射配置

### 无运行时依赖

该文件是纯导出聚合，不引入任何运行时开销。

## 风险、边界与改进建议

### 已知风险

1. **命名冲突风险**：如果多个子模块导出同名标识符，`export *` 会导致命名冲突
   - 当前各子模块导出名称唯一，无冲突
   - 未来新增模块时需注意命名空间管理

2. **Tree Shaking 友好性**：`export *` 在理论上可能影响 Tree Shaking，但现代打包工具（Metro、Webpack）对此优化良好

3. **使用率低**：统计发现大多数组件仍直接使用子模块路径（如 `from '../theme/colors'`），而非统一入口
   - 可能原因：开发者习惯、代码审查未统一规范

### 边界情况

| 场景 | 行为 |
|-----|------|
| 循环导出 | 各子模块无相互导入，无循环风险 |
| 重复导出 | TypeScript 会报错，编译期可发现 |
| 默认导出 | 当前无默认导出，全为命名导出 |

### 改进建议

1. **统一导入规范**：在团队规范中推荐使用 `@/theme` 统一入口，减少导入路径的多样性

2. **添加默认导出（可选）**：
   ```typescript
   export { colors, spacing, typography, ThemeProvider, useTheme };
   export type { ThemeContextValue, ThemeMode, ColorKey };
   ```

3. **考虑按功能分组导出**：
   ```typescript
   export * as Colors from './colors';
   export * as Spacing from './spacing';
   // 使用：Colors.colors.bg
   ```

4. **ESLint 规则约束**：添加 `no-restricted-imports` 规则，引导开发者使用统一入口：
   ```json
   {
     "rules": {
       "no-restricted-imports": ["error", {
         "patterns": ["*/theme/colors", "*/theme/spacing", "*/theme/typography"]
       }]
     }
   }
   ```
