# spacing.ts 研究文档

## 场景与职责

`spacing.ts` 是 WiFi-DensePose 移动端应用的主题系统子模块，定义了统一的**间距设计令牌（Spacing Design Tokens）**。它提供了一套标准化的间距值，确保整个应用的布局一致性，避免"魔法数字"散落在各组件的样式定义中。

该文件与 `colors.ts`、`typography.ts` 共同构成主题系统的三大支柱，被 `ThemeContext.tsx` 注入到 React Context 中供全应用消费。

## 功能点目的

### 1. 间距常量定义

定义 8 个间距等级，覆盖从微小间距到大块留白的需求：

| 间距键 | 值 (dp/px) | 典型用途 |
|-------|-----------|---------|
| `xs` | 4 | 图标与文本间距、紧凑内边距 |
| `sm` | 8 | 小组件间距、列表项间隙 |
| `md` | 12 | 卡片内边距、标准间距 |
| `lg` | 16 | 区块间距、表单字段间距 |
| `xl` | 20 | 大区块间距 |
| `xxl` | 24 | 屏幕边缘内边距、大卡片间距 |
| `xxxl` | 32 | 区块分隔、标题下方间距 |
| `huge` | 48 | 大留白、页面级间距 |

### 2. 间距系统设计原则

采用**4pt 网格系统**（4-point grid system），所有间距值都是 4 的倍数：

```
4, 8, 12, 16, 20, 24, 32, 48
  ↑   ↑   ↑   ↑   ↑   ↑   ↑
 4×1 4×2 4×3 4×4 4×5 4×6 4×8 4×12
```

这种设计确保：
- 视觉节奏的一致性
- 与 React Native 的密度无关像素（dp）系统兼容
- 设计师与开发者使用同一套语言

## 具体技术实现

### 数据结构

```typescript
export const spacing = {
  xs: 4,
  sm: 8,
  md: 12,
  lg: 16,
  xl: 20,
  xxl: 24,
  xxxl: 32,
  huge: 48,
};
```

### 使用模式

在组件中的典型使用方式：

```typescript
import { spacing } from '../theme/spacing';

// 1. 内边距
style={{ padding: spacing.md }}

// 2. 外边距
style={{ marginBottom: spacing.sm }}

// 3. Flex 间隙
style={{ gap: spacing.md }}

// 4. 组合使用
style={{
  paddingHorizontal: spacing.md,
  paddingVertical: spacing.sm,
  gap: spacing.xs,
}}
```

### 实际使用案例

| 文件 | 使用方式 | 场景 |
|-----|---------|------|
| `ThemePicker.tsx` | `gap: spacing.sm`, `marginTop: spacing.sm` | 主题选择器按钮间距 |
| `SettingsScreen/index.tsx` | `padding: spacing.md`, `marginBottom: spacing.md` | 设置卡片间距 |
| `ZonesScreen/index.tsx` | `padding: spacing.md`, `paddingBottom: spacing.xxl` | 区域页面布局 |
| `LiveHUD.tsx` | `top: spacing.md`, `left: spacing.md` | HUD 定位 |
| `AlertCard.tsx` | `padding: spacing.md`, `marginBottom: spacing.sm` | 警报卡片间距 |
| `MainTabs.tsx` | 未直接使用 | 导航栏样式使用硬编码值 |

## 关键代码路径与文件引用

### 本文件位置

```
ui/mobile/src/theme/spacing.ts (9 行)
```

### 上游调用方（谁使用 spacing）

| 文件路径 | 使用方式 | 说明 |
|---------|---------|------|
| `ui/mobile/src/theme/ThemeContext.tsx` | `import { spacing }` | 注入 Context |
| `ui/mobile/src/theme/index.ts` | `export * from './spacing'` | 统一导出 |
| `ui/mobile/src/screens/SettingsScreen/ThemePicker.tsx` | `import { spacing }` | 按钮间距 |
| `ui/mobile/src/screens/SettingsScreen/index.tsx` | `import { spacing }` | 卡片间距 |
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | `import { spacing }` | 页面布局 |
| `ui/mobile/src/screens/MATScreen/AlertCard.tsx` | `import { spacing }` | 警报卡片 |
| `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` | `import { spacing }` | HUD 定位 |

### 下游依赖

该文件无运行时依赖，是纯常量定义文件。

## 依赖与外部交互

### 编译时依赖

- **TypeScript**: 提供类型推导
- **React Native**: 间距值最终作为数字传递给 StyleSheet

### 无运行时依赖

`spacing.ts` 是纯数据文件，不依赖任何第三方库。

## 风险、边界与改进建议

### 已知风险

1. **缺少类型导出**：与 `colors.ts` 的 `ColorKey` 不同，`spacing.ts` 没有导出 `SpacingKey` 类型
   - 影响：无法对组件的 `spacing` prop 进行类型约束
   - 示例：无法定义 `padding?: SpacingKey`

2. **命名规范不一致**：使用 `xxl`、`xxxl` 这样的命名，在可读性上不如 `2xl`、`3xl` 或 `xl2`、`xl3`

3. **使用范围有限**：相比 `colors` 被 20+ 文件引用，`spacing` 仅被 6 个文件直接使用
   - 许多组件仍使用硬编码数字（如 `padding: 12` 而非 `padding: spacing.md`）

### 边界情况

| 场景 | 当前行为 |
|-----|---------|
| 负间距 | 未定义，需自行处理 |
| 百分比间距 | 未定义，需使用百分比字符串 |
| 响应式间距 | 未实现，所有间距为固定值 |

### 改进建议

1. **添加类型导出**
   ```typescript
   export type SpacingKey = keyof typeof spacing;
   ```

2. **考虑响应式间距**
   ```typescript
   import { Dimensions } from 'react-native';
   
   const { width } = Dimensions.get('window');
   const isSmallScreen = width < 360;
   
   export const spacing = {
     xs: isSmallScreen ? 2 : 4,
     sm: isSmallScreen ? 6 : 8,
     // ...
   };
   ```

3. **统一命名规范**
   ```typescript
   // 考虑改为
   export const spacing = {
     '2xs': 2,   // 新增更小的间距
     xs: 4,
     sm: 8,
     md: 12,
     lg: 16,
     xl: 20,
     '2xl': 24,  // 替代 xxl
     '3xl': 32,  // 替代 xxxl
     '4xl': 48,  // 替代 huge
   };
   ```

4. **创建间距工具函数**
   ```typescript
   export const createSpacing = (multiplier: number) => multiplier * 4;
   // 使用：createSpacing(10) → 40
   ```

5. **推广使用规范**：在代码审查中鼓励使用 `spacing` 常量替代硬编码数字
