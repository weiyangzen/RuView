# colors.ts 研究文档

## 场景与职责

`colors.ts` 是 WiFi-DensePose 移动端应用的**颜色设计系统（Design Token）**，定义了应用中所有 UI 元素使用的颜色常量。它是主题系统的视觉基础，被 `ThemeContext.tsx` 注入到 React Context 中，供全应用统一消费。

该文件采用**单一深色配色方案**（Dark-First Design），所有颜色值针对深色背景优化，符合 WiFi-DensePose 作为数据可视化/监控类应用的专业、科技感定位。

## 功能点目的

### 1. 颜色常量定义

定义 15 个具名颜色常量，覆盖应用所有视觉场景：

| 颜色键 | 值 | 用途场景 |
|-------|-----|---------|
| `bg` | `#0A0E1A` | 应用主背景色（最深） |
| `surface` | `#111827` | 卡片、面板背景 |
| `surfaceAlt` | `#1A2233` | 替代表面色（输入框、轨道背景） |
| `accent` | `#32B8C6` | 主强调色（品牌色，青绿色） |
| `accentDim` | `#1A6B73` | 淡化强调色（悬停、次要状态） |
| `danger` | `#FF4757` | 危险/错误状态 |
| `warn` | `#FFA502` | 警告状态 |
| `success` | `#2ED573` | 成功/连接状态 |
| `textPrimary` | `#E2E8F0` | 主要文本 |
| `textSecondary` | `#94A3B8` | 次要文本、占位符 |
| `muted` | `#475569` | 禁用、淡化元素 |
| `border` | `#1E293B` | 边框、分割线 |
| `connected` | `#2ED573` | 连接状态指示（复用 success） |
| `simulated` | `#FFA502` | 模拟数据状态指示（复用 warn） |
| `disconnected` | `#FF4757` | 断开连接状态指示（复用 danger） |

### 2. 信号强度颜色分级

```typescript
signalLow: '#3B82F6',   // 蓝色 - 低信号
signalMid: '#10B981',   // 绿色 - 中等信号
signalHigh: '#EF4444',  // 红色 - 高信号（可能过载）
```

这组颜色用于 RSSI 信号强度可视化，采用**反向语义设计**（高信号用红色表示警告/过载），符合监控类应用的数据表达习惯。

### 3. 类型导出 (`ColorKey`)

```typescript
export type ColorKey = keyof typeof colors;
```

提供类型安全的颜色键访问，被 `ThemedText.tsx` 等组件用于限制 `color` prop 的合法值：

```typescript
type ThemedTextProps = {
  color?: ColorKey;  // 只能传入 colors 中定义的键
};
```

## 具体技术实现

### 数据结构

```typescript
const colors = {
  // 背景层级
  bg: '#0A0E1A',
  surface: '#111827',
  surfaceAlt: '#1A2233',
  
  // 功能色
  accent: '#32B8C6',
  accentDim: '#1A6B73',
  danger: '#FF4757',
  warn: '#FFA502',
  success: '#2ED573',
  
  // 文本色
  textPrimary: '#E2E8F0',
  textSecondary: '#94A3B8',
  muted: '#475569',
  
  // 结构色
  border: '#1E293B',
  
  // 状态别名
  connected: '#2ED573',    // → success
  simulated: '#FFA502',    // → warn
  disconnected: '#FF4757', // → danger
  
  // 信号分级
  signalLow: '#3B82F6',
  signalMid: '#10B981',
  signalHigh: '#EF4444',
} as const;
```

### 颜色设计原则

1. **深色优先**：所有背景色使用深蓝/近黑色调，减少视觉疲劳，适合长时间监控场景
2. **高对比度文本**：`textPrimary` (#E2E8F0) 在 `bg` (#0A0E1A) 上对比度约 11:1，远超 WCAG AAA 标准
3. **语义一致性**：`connected`/`simulated`/`disconnected` 与 `success`/`warn`/`danger` 一一对应，确保状态指示的一致性
4. **品牌识别**：`accent` (#32B8C6) 青绿色作为品牌主色，在深色背景上具有高辨识度

### 颜色使用模式

在组件中常见的颜色使用模式：

```typescript
// 1. 直接导入使用（大多数组件）
import { colors } from '../theme/colors';
style={{ backgroundColor: colors.surface }}

// 2. 通过 ThemeContext 使用（ThemedText/ThemedView）
const { colors } = useTheme();

// 3. 透明度叠加（ThemePicker 等）
backgroundColor: isActive ? `${colors.accent}22` : '#0D1117'
// 其中 '22' 是 13% 透明度的十六进制表示
```

## 关键代码路径与文件引用

### 本文件位置

```
ui/mobile/src/theme/colors.ts (18 行)
```

### 上游调用方（谁使用 colors）

| 文件路径 | 使用方式 | 说明 |
|---------|---------|------|
| `ui/mobile/src/theme/ThemeContext.tsx` | `import { colors }` | 注入 Context |
| `ui/mobile/src/theme/index.ts` | `export * from './colors'` | 统一导出 |
| `ui/mobile/src/components/StatusDot.tsx` | `import { colors }` | 状态点颜色 |
| `ui/mobile/src/components/SignalBar.tsx` | `import { colors }` | 信号条颜色 |
| `ui/mobile/src/components/ModeBadge.tsx` | `import { colors }` | 模式徽章颜色 |
| `ui/mobile/src/components/LoadingSpinner.tsx` | `import { colors }` | 加载动画颜色 |
| `ui/mobile/src/components/OccupancyGrid.tsx` | `import { colors }` | 热力图标记颜色 |
| `ui/mobile/src/components/SparklineChart.tsx` | `import { colors }` | 图表颜色 |
| `ui/mobile/src/components/ThemedText.tsx` | `import { colors }` | 文本颜色 |
| `ui/mobile/src/components/ThemedView.tsx` | `import { colors }` | 视图背景色 |
| `ui/mobile/src/components/GaugeArc.tsx` | 硬编码 `#E2E8F0` | SVG 文本颜色（应与 colors.textPrimary 同步） |
| `ui/mobile/src/screens/SettingsScreen/ThemePicker.tsx` | `import { colors }` | 主题选择器 |
| `ui/mobile/src/screens/SettingsScreen/index.tsx` | `import { colors }` | 设置页面 |
| `ui/mobile/src/screens/VitalsScreen/MetricCard.tsx` | `import { colors }` | 指标卡片 |
| `ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx` | `import { colors }` | 呼吸仪表盘 |
| `ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx` | `import { colors }` | 心率仪表盘 |
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | `import { colors }` | 区域监控页面 |
| `ui/mobile/src/screens/MATScreen/AlertCard.tsx` | `import { colors }` | 警报卡片 |
| `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` | `import { colors }` | HUD 界面 |
| `ui/mobile/src/navigation/MainTabs.tsx` | `import { colors }` | 导航栏主题 |
| `ui/mobile/App.tsx` | 硬编码颜色值 | 导航主题配置 |

### 下游依赖

该文件无运行时依赖，是纯常量定义文件。

## 依赖与外部交互

### 编译时依赖

- **TypeScript**: 提供 `as const` 断言和类型推导
- **React Native**: 颜色值最终传递给 React Native 的 StyleSheet

### 无运行时依赖

`colors.ts` 是纯数据文件，不依赖任何第三方库或 React API。

## 风险、边界与改进建议

### 已知风险

1. **单色方案限制**：当前只有一套深色配色，不支持真正的亮色模式切换
   - `ThemeContext.tsx` 中计算的 `isDark` 无法影响 `colors` 的值
   - 用户选择 `light` 模式后，UI 外观不会改变

2. **GaugeArc.tsx 硬编码颜色**：`GaugeArc.tsx` 中 SVG 文本颜色使用硬编码 `#E2E8F0` 和 `#94A3B8`，而非引用 `colors.textPrimary` / `colors.textSecondary`
   - 风险：如果颜色常量修改，SVG 文本不会同步更新

3. **App.tsx 导航主题硬编码**：导航主题颜色在 `App.tsx` 中硬编码，与 `colors.ts` 不同源
   - 风险：维护时需要同时修改两处

4. **透明度魔法值**：多处使用 `${colors.accent}22` 这样的透明度叠加，魔法值 `22`（约13%透明度）散落在各组件中

### 边界情况

| 场景 | 当前行为 |
|-----|---------|
| 非法 ColorKey 传入 | TypeScript 编译期报错 |
| 运行时动态颜色键 | 可能返回 `undefined`，组件需自行处理 |
| 颜色对比度 | 所有文本/背景组合均满足 WCAG AA 标准 |

### 改进建议

1. **实现亮色配色方案**
   ```typescript
   export const lightColors = { ... };
   export const darkColors = { ... };
   export const colors = darkColors; // 默认深色
   ```

2. **统一透明度常量**
   ```typescript
   export const opacity = {
     hover: '22',      // ~13%
     active: '35',     // ~21%
     disabled: '40',   // ~25%
   };
   ```

3. **修复 GaugeArc 硬编码颜色**
   ```typescript
   // 将 GaugeArc.tsx 中的
   fill="#E2E8F0"
   // 改为
   fill={colors.textPrimary}
   ```

4. **创建颜色工具函数**
   ```typescript
   export const withOpacity = (color: string, opacityHex: string) => `${color}${opacityHex}`;
   ```

5. **添加颜色文档注释**
   为每个颜色键添加 JSDoc 注释，说明用途和推荐搭配：
   ```typescript
   /** 主背景色，用于应用根容器。推荐搭配 textPrimary */
   bg: '#0A0E1A',
   ```
