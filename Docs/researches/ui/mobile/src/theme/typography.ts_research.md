# typography.ts 研究文档

## 场景与职责

`typography.ts` 是 WiFi-DensePose 移动端应用的主题系统子模块，定义了统一的**排版设计令牌（Typography Design Tokens）**。它提供了一套标准化的文本样式预设，确保整个应用的字体大小、字重、字间距等排版属性的一致性。

该文件与 `colors.ts`、`spacing.ts` 共同构成主题系统的三大支柱，被 `ThemeContext.tsx` 注入到 React Context 中供全应用消费。特别被 `ThemedText.tsx` 组件大量使用，实现类型安全的文本样式应用。

## 功能点目的

### 1. 排版预设定义

定义 9 个排版预设，覆盖从超大标题到等宽字体的各种文本场景：

| 预设键 | fontSize | fontWeight | letterSpacing | textTransform | 用途 |
|-------|----------|-----------|---------------|---------------|------|
| `displayXl` | 48 | 700 | -1 | - | 超大标题（如应用名） |
| `displayLg` | 32 | 700 | -0.5 | - | 大标题 |
| `displayMd` | 24 | 600 | - | - | 中等标题（如指标数值） |
| `labelLg` | 16 | 600 | 0.5 | uppercase | 大标签（如区块标题） |
| `labelMd` | 12 | 600 | 1 | uppercase | 中标签（如状态标签） |
| `bodyLg` | 16 | 400 | - | - | 大正文 |
| `bodyMd` | 14 | 400 | - | - | 标准正文（默认） |
| `bodySm` | 12 | 400 | - | - | 小正文（如辅助文本） |
| `mono` | 13 | - | - | - | 等宽字体（数据展示） |

### 2. 平台适配的等宽字体

```typescript
mono: {
  fontFamily: Platform.OS === 'ios' ? 'Courier New' : 'monospace',
  fontSize: 13,
},
```

- iOS 使用 `Courier New` 确保等宽效果
- Android 使用通用 `monospace` 回退
- 用于数据值、时间戳等需要等宽对齐的场景

### 3. 排版层级系统

采用三级层级结构：

```
Display（展示层）: displayXl > displayLg > displayMd
  ↓
Label（标签层）: labelLg > labelMd
  ↓
Body（正文层）: bodyLg > bodyMd > bodySm
  ↓
Special（特殊）: mono
```

这种层级确保视觉层次清晰，用户能快速识别信息重要性。

## 具体技术实现

### 数据结构

```typescript
import { Platform } from 'react-native';

export const typography = {
  // Display 层级
  displayXl: { fontSize: 48, fontWeight: '700', letterSpacing: -1 },
  displayLg: { fontSize: 32, fontWeight: '700', letterSpacing: -0.5 },
  displayMd: { fontSize: 24, fontWeight: '600' },
  
  // Label 层级
  labelLg: {
    fontSize: 16,
    fontWeight: '600',
    letterSpacing: 0.5,
    textTransform: 'uppercase',
  },
  labelMd: {
    fontSize: 12,
    fontWeight: '600',
    letterSpacing: 1,
    textTransform: 'uppercase',
  },
  
  // Body 层级
  bodyLg: { fontSize: 16, fontWeight: '400' },
  bodyMd: { fontSize: 14, fontWeight: '400' },
  bodySm: { fontSize: 12, fontWeight: '400' },
  
  // 特殊
  mono: {
    fontFamily: Platform.OS === 'ios' ? 'Courier New' : 'monospace',
    fontSize: 13,
  },
};
```

### 类型推导与使用

`ThemedText.tsx` 利用 `typeof typography` 实现类型安全的预设选择：

```typescript
import { typography } from '../theme/typography';

type TextPreset = keyof typeof typography;  // 'displayXl' | 'displayLg' | ... | 'mono'

type ThemedTextProps = {
  preset?: TextPreset;  // TypeScript 会限制为合法的预设键
  // ...
};

// 使用
typography[preset]  // 类型安全地获取样式对象
```

### 样式对象与 React Native StyleSheet 兼容

每个排版预设返回的对象直接兼容 React Native 的 `TextStyle`：

```typescript
const presetStyle = (typography as Record<TextPreset, TextStyle>)[preset];
// presetStyle 可直接用于 <Text style={presetStyle} />
```

## 关键代码路径与文件引用

### 本文件位置

```
ui/mobile/src/theme/typography.ts (26 行)
```

### 上游调用方（谁使用 typography）

| 文件路径 | 使用方式 | 说明 |
|---------|---------|------|
| `ui/mobile/src/theme/ThemeContext.tsx` | `import { typography }` | 注入 Context |
| `ui/mobile/src/theme/index.ts` | `export * from './typography'` | 统一导出 |
| `ui/mobile/src/components/ThemedText.tsx` | `import { typography }` | 核心消费者，类型推导来源 |
| `ui/mobile/src/components/ThemedView.tsx` | 未直接使用 | 仅使用 colors |
| `ui/mobile/src/screens/SettingsScreen/ThemePicker.tsx` | 通过 ThemedText 间接使用 | `preset="labelMd"` |
| `ui/mobile/src/screens/VitalsScreen/MetricCard.tsx` | 通过 ThemedText 间接使用 | `preset="labelMd"`, `preset="displayMd"` |
| `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` | 通过 ThemedText 间接使用 | `preset="labelLg"`, `preset="labelMd"` |

### 下游依赖

| 模块 | 说明 |
|-----|------|
| `react-native` (Platform) | 平台检测，用于等宽字体选择 |

## 依赖与外部交互

### 运行时依赖

```typescript
import { Platform } from 'react-native';
```

- **react-native**: 提供 `Platform.OS` 用于 iOS/Android 平台区分

### 项目内部依赖

该文件被 `ThemeContext.tsx` 和 `ThemedText.tsx` 导入，但自身无项目内部依赖（除 `react-native`）。

### 测试依赖

测试文件通过 `renderWithTheme` 使用 `ThemedText`，间接依赖 `typography`：

```typescript
// StatusDot.test.tsx, SignalBar.test.tsx 等
const renderWithTheme = (ui: React.ReactElement) =>
  render(<ThemeProvider>{ui}</ThemeProvider>);
```

## 风险、边界与改进建议

### 已知风险

1. **缺少类型导出**：与 `colors.ts` 有 `ColorKey` 不同，`typography.ts` 没有导出 `TypographyPreset` 类型
   - 虽然 `ThemedText.tsx` 通过 `keyof typeof typography` 推导，但其他文件无法直接引用该类型

2. **Platform 导入增加耦合**：`typography.ts` 是主题常量文件，但引入了 `react-native` 依赖
   - 这使得该文件无法在纯 Web 环境（如 Storybook）中使用
   - 建议将平台相关逻辑抽离

3. **fontWeight 使用字符串**：React Native 在 Android 上对字符串 `fontWeight` 支持有限，可能需要使用数字（400、600、700）
   - 当前使用 `'400'`、`'600'`、`'700'` 字符串形式

4. **无行高（lineHeight）定义**：所有预设缺少 `lineHeight`，依赖 React Native 默认值
   - 可能导致不同平台文本垂直对齐不一致

### 边界情况

| 场景 | 当前行为 |
|-----|---------|
| 非法 preset 键 | TypeScript 编译期报错 |
| 动态 preset 名称 | 需类型断言，可能运行时错误 |
| 自定义字体加载失败 | 回退到系统默认字体 |
| 大字号可访问性 | 依赖系统设置，未做额外适配 |

### 改进建议

1. **添加类型导出**
   ```typescript
   export type TypographyPreset = keyof typeof typography;
   export type TypographyStyle = typeof typography[TypographyPreset];
   ```

2. **解耦 Platform 依赖**
   ```typescript
   // 创建 platform.ts
   export const monoFontFamily = Platform.OS === 'ios' ? 'Courier New' : 'monospace';
   
   // typography.ts
   import { monoFontFamily } from './platform';
   mono: { fontFamily: monoFontFamily, fontSize: 13 }
   ```

3. **添加行高定义**
   ```typescript
   bodyMd: { 
     fontSize: 14, 
     fontWeight: '400',
     lineHeight: 20,  // 约 1.43 倍行高
   },
   ```

4. **支持动态字体缩放**
   ```typescript
   import { PixelRatio } from 'react-native';
   
   const scale = PixelRatio.getFontScale();
   
   export const typography = {
     bodyMd: { fontSize: 14 * scale, fontWeight: '400' },
     // ...
   };
   ```

5. **添加字体回退栈**
   ```typescript
   mono: {
     fontFamily: Platform.select({
       ios: 'Courier New',
       android: 'monospace',
       default: 'monospace',
     }),
     fontSize: 13,
   }
   ```

6. **考虑添加更多预设**
   ```typescript
   // 可能需要的补充
   caption: { fontSize: 10, fontWeight: '400' },
   overline: { fontSize: 10, fontWeight: '600', letterSpacing: 1.5, textTransform: 'uppercase' },
   button: { fontSize: 14, fontWeight: '600', letterSpacing: 0.5, textTransform: 'uppercase' },
   ```
