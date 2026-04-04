# ThemedText.tsx 深度研究

## 场景与职责

**ThemedText** 是 WiFi-DensePose 移动应用中的主题化文本组件，作为所有文本渲染的基础组件。该组件在几乎所有UI组件和页面中被广泛使用：

1. **组件内部**: ConnectionBanner, ErrorBoundary, ModeBadge, SignalBar 等
2. **页面屏幕**: LiveScreen, VitalsScreen, ZonesScreen, MATScreen, SettingsScreen
3. **业务组件**: LiveHUD, MetricCard, AlertCard, SurvivorCounter 等

组件提供统一的文本样式管理，支持预设样式（preset）和主题色彩，确保整个应用的视觉一致性。

## 功能点目的

### 1. 统一文本样式
- 提供预定义的排版预设（display, label, body, mono）
- 确保全应用文本样式一致性
- 简化文本组件的使用

### 2. 主题色彩集成
- 自动接入主题色彩系统
- 支持通过颜色键值（color key）快速应用主题色
- 响应主题切换（暗色/亮色模式）

### 3. 类型安全
- TypeScript 类型定义确保 preset 和 color 的有效性
- 继承 React Native Text 的所有属性
- 提供完善的类型推断

### 4. 样式组合
- 支持预设样式、主题色、自定义样式的层叠组合
- 自定义样式具有最高优先级
- 灵活的样式覆盖机制

## 具体技术实现

### 关键数据结构与类型

```typescript
// 预设类型（来自 typography.ts）
type TextPreset = keyof typeof typography;
// 'displayXl' | 'displayLg' | 'displayMd' | 
// 'labelLg' | 'labelMd' | 
// 'bodyLg' | 'bodyMd' | 'bodySm' | 
// 'mono'

// 颜色键类型（来自 colors.ts）
type ColorKey = keyof typeof colors;
// 'bg' | 'surface' | 'surfaceAlt' | 'accent' | ...

// 组件属性接口
type ThemedTextProps = Omit<ComponentPropsWithoutRef<typeof Text>, 'style'> & {
  preset?: TextPreset;    // 排版预设（默认 'bodyMd'）
  color?: ColorKey;       // 颜色键（默认 'textPrimary'）
  style?: StyleProp<TextStyle>;  // 额外样式
};
```

### 主题 Hook

```typescript
import { useTheme } from '../hooks/useTheme';

export const ThemedText = ({
  preset = 'bodyMd',
  color = 'textPrimary',
  style,
  ...props
}: ThemedTextProps) => {
  // 获取当前主题
  const { colors, typography } = useTheme();

  // 获取预设样式
  const presetStyle = (typography as Record<TextPreset, TextStyle>)[preset];
  
  // 获取颜色样式
  const colorStyle = { color: colors[color] };

  // 组合样式：预设 → 颜色 → 自定义
  return <Text {...props} style={[presetStyle, colorStyle, style]} />;
};
```

### 样式组合优先级

```typescript
// 样式应用顺序（从左到右，右侧覆盖左侧）
style={[presetStyle, colorStyle, style]}

// 1. presetStyle: 基础排版（字体大小、粗细、间距）
// 2. colorStyle:  主题色彩
// 3. style:       自定义覆盖
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/ThemedText.tsx`

### 依赖文件
```typescript
import { ComponentPropsWithoutRef } from 'react';
import { StyleProp, Text, TextStyle } from 'react-native';
import { useTheme } from '../hooks/useTheme';
import { colors } from '../theme/colors';
import { typography } from '../theme/typography';
```

### 主题相关文件
| 文件路径 | 职责 |
|---------|-----|
| `ui/mobile/src/hooks/useTheme.ts` | 主题 Hook，提供 colors 和 typography |
| `ui/mobile/src/theme/ThemeContext.tsx` | 主题上下文和 Provider |
| `ui/mobile/src/theme/colors.ts` | 色彩定义 |
| `ui/mobile/src/theme/typography.ts` | 排版定义 |

### 调用方文件（广泛分布）
| 文件路径 | 使用示例 |
|---------|---------|
| `ui/mobile/src/components/ConnectionBanner.tsx` | `<ThemedText preset="labelMd">` |
| `ui/mobile/src/components/ErrorBoundary.tsx` | `<ThemedText preset="displayMd">` |
| `ui/mobile/src/components/ModeBadge.tsx` | `<ThemedText preset="labelMd">` |
| `ui/mobile/src/components/SignalBar.tsx` | `<ThemedText preset="bodySm">` |
| `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` | 多处使用各种 preset |
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | 多处使用各种 preset |

### 排版预设定义
```typescript
// ui/mobile/src/theme/typography.ts
export const typography = {
  displayXl: { fontSize: 48, fontWeight: '700', letterSpacing: -1 },
  displayLg: { fontSize: 32, fontWeight: '700', letterSpacing: -0.5 },
  displayMd: { fontSize: 24, fontWeight: '600' },
  labelLg: { fontSize: 16, fontWeight: '600', letterSpacing: 0.5, textTransform: 'uppercase' },
  labelMd: { fontSize: 12, fontWeight: '600', letterSpacing: 1, textTransform: 'uppercase' },
  bodyLg: { fontSize: 16, fontWeight: '400' },
  bodyMd: { fontSize: 14, fontWeight: '400' },
  bodySm: { fontSize: 12, fontWeight: '400' },
  mono: { fontFamily: Platform.OS === 'ios' ? 'Courier New' : 'monospace', fontSize: 13 },
};
```

## 依赖与外部交互

### 核心依赖
- **React**: `ComponentPropsWithoutRef` 用于属性继承
- **React Native**: `Text`, `StyleProp`, `TextStyle`
- **useTheme Hook**: 提供主题上下文访问

### 数据流
```
ThemeContext (colors, typography)
  ↓
useTheme Hook
  ↓
ThemedText (样式组合)
  ↓
Text Rendering
```

### 主题切换流程
```
用户切换主题
  ↓
settingsStore (持久化)
  ↓
ThemeContext (更新状态)
  ↓
useTheme (提供新主题值)
  ↓
ThemedText (使用新颜色重新渲染)
```

## 风险、边界与改进建议

### 当前风险

1. **性能考虑**
   - 每个文本组件都调用 `useTheme` Hook
   - 大量文本可能导致频繁的上下文读取
   - 主题切换时触发大量重渲染

2. **类型定义分散**
   - `TextPreset` 和 `ColorKey` 类型依赖外部文件
   - 如果 typography 或 colors 变更，类型可能不同步

3. **样式覆盖复杂性**
   - 三层样式组合可能导致意外的优先级问题
   - 自定义样式可能无意中覆盖重要样式

4. **无障碍支持**
   - 没有默认的无障碍属性
   - 依赖调用方正确设置 accessibilityLabel

### 边界情况

1. **无效 Preset**
   - 如果传入无效的 preset 值，`presetStyle` 会是 `undefined`
   - 可能导致样式异常

2. **无效 Color**
   - 如果传入无效的 color 键值，`colors[color]` 会是 `undefined`
   - 文本可能不可见

3. **样式数组**
   - 传入的 style 可能是数组
   - React Native 的 StyleSheet.flatten 会自动处理

### 改进建议

1. **属性验证**
```typescript
export const ThemedText = ({
  preset = 'bodyMd',
  color = 'textPrimary',
  style,
  ...props
}: ThemedTextProps) => {
  const { colors, typography } = useTheme();

  // 验证 preset 有效性
  const presetStyle = (typography as Record<TextPreset, TextStyle>)[preset];
  if (__DEV__ && !presetStyle) {
    console.warn(`ThemedText: Invalid preset "${preset}"`);
  }

  // 验证 color 有效性
  const colorValue = colors[color];
  if (__DEV__ && !colorValue) {
    console.warn(`ThemedText: Invalid color "${color}"`);
  }

  const colorStyle = { color: colorValue || colors.textPrimary };

  return <Text {...props} style={[presetStyle, colorStyle, style]} />;
};
```

2. **无障碍增强**
```typescript
// 添加默认无障碍支持
<Text
  {...props}
  style={[presetStyle, colorStyle, style]}
  accessibilityRole={props.accessibilityRole || 'text'}
  // 如果子元素是字符串，自动设置 accessibilityLabel
  accessibilityLabel={props.accessibilityLabel || (typeof props.children === 'string' ? props.children : undefined)}
/>
```

3. **性能优化**
```typescript
// 使用 React.memo 避免不必要的重渲染
export const ThemedText = memo(({
  preset = 'bodyMd',
  color = 'textPrimary',
  style,
  ...props
}: ThemedTextProps) => {
  // ...
}, (prev, next) => {
  // 自定义比较，忽略 style 对象的引用变化
  return prev.preset === next.preset &&
         prev.color === next.color &&
         prev.children === next.children;
});
```

4. **样式缓存**
```typescript
// 缓存预设样式组合
const useThemedStyles = (preset: TextPreset, color: ColorKey) => {
  const { colors, typography } = useTheme();
  
  return useMemo(() => {
    const presetStyle = (typography as Record<TextPreset, TextStyle>)[preset];
    const colorStyle = { color: colors[color] };
    return [presetStyle, colorStyle];
  }, [colors, typography, preset, color]);
};
```

5. **更多预设支持**
```typescript
// 添加更多实用的排版预设
export const typography = {
  // ... 现有预设
  caption: { fontSize: 10, fontWeight: '400', color: colors.textSecondary },
  overline: { fontSize: 10, fontWeight: '600', letterSpacing: 1.5, textTransform: 'uppercase' },
  button: { fontSize: 14, fontWeight: '600', letterSpacing: 0.5 },
  link: { fontSize: 14, fontWeight: '400', textDecorationLine: 'underline' },
};
```

6. **动态字体缩放**
```typescript
import { useWindowDimensions, PixelRatio } from 'react-native';

const useScaledTypography = () => {
  const { fontScale } = useWindowDimensions();
  const { typography } = useTheme();
  
  return useMemo(() => {
    return Object.entries(typography).reduce((acc, [key, style]) => {
      acc[key] = {
        ...style,
        fontSize: (style.fontSize || 14) * fontScale,
      };
      return acc;
    }, {} as typeof typography);
  }, [typography, fontScale]);
};
```

7. **主题变体支持**
```typescript
type ThemedTextProps = {
  preset?: TextPreset;
  color?: ColorKey;
  style?: StyleProp<TextStyle>;
  variant?: 'default' | 'muted' | 'emphasis';  // 变体快捷方式
};

const variantStyles = {
  default: {},
  muted: { opacity: 0.6 },
  emphasis: { fontWeight: '700' },
};
```
