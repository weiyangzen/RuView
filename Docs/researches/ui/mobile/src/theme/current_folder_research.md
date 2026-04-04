# ui/mobile/src/theme 深度研究文档

> 研究范围：ui/mobile/src/theme 目录及其上下文依赖
> 执行器：kimi (k2p5)
> 研究日期：2026-04-05

---

## 1. 场景与职责

### 1.1 定位
`ui/mobile/src/theme` 是 RuView 移动应用（React Native/Expo）的**主题系统设计模块**，负责管理应用的全局视觉样式，包括颜色、间距、字体排版和主题模式（light/dark/system）。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **颜色管理** | 定义应用调色板，包括背景色、表面色、强调色、状态色（连接/模拟/断开）、信号强度色等 |
| **间距系统** | 提供标准化的间距值（xs 到 huge），确保 UI 一致性 |
| **字体排版** | 定义字体大小、字重、字间距等排版规范，支持 iOS/Android 平台差异化字体 |
| **主题模式** | 支持 Light/Dark/System 三种主题模式，通过 React Context 提供主题状态 |
| **跨组件样式共享** | 作为单一数据源，被 20+ 组件和屏幕引用 |

### 1.3 应用场景

- **WiFi-DensePose 移动应用**：实时人体姿态检测系统的移动端监控界面
- **MAT（Mass Accident Triage）**：大规模事故分诊界面
- **Vitals 监控**：生命体征实时监测
- **Zones 区域管理**：多区域人员分布可视化

---

## 2. 功能点目的

### 2.1 colors.ts - 颜色系统

**目的**：建立一套完整的暗色系设计系统，服务于专业监控场景。

**颜色分类**：
- **基础色**：`bg` (#0A0E1A) 深色背景，`surface` (#111827) 卡片表面
- **强调色**：`accent` (#32B8C6) 青绿色主强调色，用于高亮和交互元素
- **语义色**：`danger` (红)、`warn` (橙)、`success` (绿) 用于状态指示
- **文本色**：`textPrimary` (浅灰白)、`textSecondary` (中灰)、`muted` (深灰)
- **状态色**：`connected`/`simulated`/`disconnected` 对应连接状态
- **信号色**：`signalLow`/`signalMid`/`signalHigh` 用于 RSSI 信号强度可视化

### 2.2 spacing.ts - 间距系统

**目的**：提供 8 级标准化间距，确保 UI 元素间距的一致性。

| 名称 | 值 | 用途 |
|------|-----|------|
| xs | 4 | 微小间隙 |
| sm | 8 | 小间隙/内边距 |
| md | 12 | 中等间距 |
| lg | 16 | 大间距/卡片内边距 |
| xl | 20 | 超大间距 |
| xxl | 24 | 章节间距 |
| xxxl | 32 | 屏幕级间距 |
| huge | 48 | 特大间距 |

### 2.3 typography.ts - 排版系统

**目的**：定义 9 种文本预设样式，覆盖从超大标题到正文的全部场景。

**预设分类**：
- **Display 系列**：`displayXl` (48px)、`displayLg` (32px)、`displayMd` (24px) 用于大数值展示
- **Label 系列**：`labelLg`、`labelMd` 用于标签和按钮文字，带大写转换
- **Body 系列**：`bodyLg`、`bodyMd`、`bodySm` 用于正文内容
- **Mono**：等宽字体，用于技术数据展示（自动适配 iOS/Android 平台字体）

### 2.4 ThemeContext.tsx - 主题状态管理

**目的**：提供 React Context 方式的主题状态管理，支持动态主题切换。

**核心功能**：
- 支持 `light`/`dark`/`system` 三种模式
- 自动读取 `settingsStore` 中保存的主题偏好
- 响应系统颜色方案变化（`useColorScheme`）
- 提供 `isDark` 布尔值供组件条件渲染

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 颜色类型定义
```typescript
// colors.ts
export const colors = {
  bg: '#0A0E1A',
  surface: '#111827',
  // ... 17 个颜色定义
};

export type ColorKey = keyof typeof colors;  // 类型推导：联合类型 'bg' | 'surface' | ...
```

#### 3.1.2 主题上下文值类型
```typescript
// ThemeContext.tsx
export type ThemeContextValue = {
  colors: typeof colors;      // 运行时颜色对象
  typography: typeof typography;  // 运行时排版对象
  spacing: typeof spacing;    // 运行时间距对象
  isDark: boolean;            // 当前是否为暗色模式
};
```

#### 3.1.3 主题模式类型
```typescript
export type ThemeMode = 'light' | 'dark' | 'system';
```

### 3.2 关键流程

#### 3.2.1 主题初始化流程

```
App.tsx 启动
    │
    ▼
ThemeProvider 挂载
    │
    ├── useState('system') 初始化 themeMode
    │
    ├── useEffect 触发
    │       │
    │       ▼
    │   readThemeFromSettings()
    │       │
    │       ├── 动态导入 settingsStore
    │       ├── 尝试 useSettingsStore.getState()
    │       ├── 尝试 useStore.getState()
    │       └── 返回保存的主题模式或 'system'
    │
    ├── setThemeMode(读取到的值)
    │
    └── 计算 isDark = themeMode === 'dark' || (themeMode === 'system' && systemScheme === 'dark')
```

**关键代码**（ThemeContext.tsx:29-50）：
```typescript
const readThemeFromSettings = async (): Promise<ThemeMode> => {
  try {
    const settingsStore = (await import('../stores/settingsStore')) as Record<string, unknown>;
    const stateAccessors = [settingsStore.useSettingsStore, (settingsStore as { useStore?: unknown }).useStore].filter(
      (candidate): candidate is { getState: () => { theme?: unknown } } =>
        typeof candidate === 'function' &&
        typeof (candidate as { getState?: unknown }).getState === 'function',
    );

    for (const accessor of stateAccessors) {
      const state = accessor.getState?.() as { theme?: unknown } | undefined;
      const candidateTheme = state?.theme;
      if (isValidThemeMode(candidateTheme)) {
        return candidateTheme;
      }
    }
  } catch {
    // No-op if store is unavailable during bootstrap.
  }

  return 'system';
};
```

#### 3.2.2 主题消费流程

```
组件渲染
    │
    ▼
useTheme() Hook 调用
    │
    ▼
useContext(ThemeContext) 获取当前主题值
    │
    ├── colors: 颜色对象
    ├── typography: 排版对象
    ├── spacing: 间距对象
    └── isDark: 当前模式布尔值
```

**关键代码**（useTheme.ts）：
```typescript
export const useTheme = (): ThemeContextValue => useContext(ThemeContext);
```

#### 3.2.3 ThemedText 组件使用流程

```typescript
// 使用预设和颜色
<ThemedText preset="displayMd" color="accent">
  123
</ThemedText>

// 内部实现
const ThemedText = ({ preset = 'bodyMd', color = 'textPrimary', style, ...props }) => {
  const { colors, typography } = useTheme();
  const presetStyle = typography[preset];
  const colorStyle = { color: colors[color] };
  return <Text {...props} style={[presetStyle, colorStyle, style]} />;
};
```

### 3.3 协议与约定

#### 3.3.1 导入路径约定

| 导入方式 | 使用场景 | 示例 |
|----------|----------|------|
| `@/theme` | 统一导入所有主题导出 | `import { colors, spacing } from '@/theme'` |
| `@/theme/colors` | 仅导入颜色 | `import { colors } from '@/theme/colors'` |
| `@/theme/spacing` | 仅导入间距 | `import { spacing } from '@/theme/spacing'` |
| `@/theme/ThemeContext` | 导入 Context 和 Provider | `import { ThemeProvider, ThemeMode } from '@/theme/ThemeContext'` |

**路径映射配置**（tsconfig.json）：
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

#### 3.3.2 主题值使用模式

1. **直接导入使用**（静态样式）：
   ```typescript
   import { colors, spacing } from '@/theme';
   
   const styles = StyleSheet.create({
     container: {
       backgroundColor: colors.surface,
       padding: spacing.md,
     },
   });
   ```

2. **Hook 动态获取**（需要响应主题变化）：
   ```typescript
   const { colors, isDark } = useTheme();
   
   return <View style={{ backgroundColor: isDark ? colors.bg : colors.surface }} />;
   ```

3. **ThemedText 预设使用**：
   ```typescript
   <ThemedText preset="labelLg" color="accent">Label</ThemedText>
   ```

---

## 4. 关键代码路径与文件引用

### 4.1 主题模块文件结构

```
ui/mobile/src/theme/
├── index.ts           # 统一导出入口 (4 行)
├── colors.ts          # 颜色定义 (22 行)
├── spacing.ts         # 间距定义 (10 行)
├── typography.ts      # 排版定义 (26 行)
└── ThemeContext.tsx   # 主题上下文 (74 行)
```

### 4.2 核心文件详细分析

#### 4.2.1 index.ts - 统一导出
```typescript
export * from './colors';
export * from './spacing';
export * from './typography';
export * from './ThemeContext';
```

#### 4.2.2 colors.ts - 颜色定义
```typescript
export const colors = {
  bg: '#0A0E1A',           // 主背景色
  surface: '#111827',      // 卡片表面
  surfaceAlt: '#1A2233',   // 替代表面色
  accent: '#32B8C6',       // 强调色（青绿）
  accentDim: '#1A6B73',    // 淡化强调色
  danger: '#FF4757',       // 危险/错误
  warn: '#FFA502',         // 警告
  success: '#2ED573',      // 成功
  textPrimary: '#E2E8F0',  // 主文本
  textSecondary: '#94A3B8', // 次要文本
  muted: '#475569',        // 静音/禁用
  border: '#1E293B',       // 边框
  connected: '#2ED573',    // 连接状态
  simulated: '#FFA502',    // 模拟状态
  disconnected: '#FF4757', // 断开状态
  signalLow: '#3B82F6',    // 信号弱
  signalMid: '#10B981',    // 信号中
  signalHigh: '#EF4444',   // 信号强
};

export type ColorKey = keyof typeof colors;
```

#### 4.2.3 spacing.ts - 间距定义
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

#### 4.2.4 typography.ts - 排版定义
```typescript
import { Platform } from 'react-native';

export const typography = {
  displayXl: { fontSize: 48, fontWeight: '700', letterSpacing: -1 },
  displayLg: { fontSize: 32, fontWeight: '700', letterSpacing: -0.5 },
  displayMd: { fontSize: 24, fontWeight: '600' },
  labelLg: { fontSize: 16, fontWeight: '600', letterSpacing: 0.5, textTransform: 'uppercase' },
  labelMd: { fontSize: 12, fontWeight: '600', letterSpacing: 1, textTransform: 'uppercase' },
  bodyLg: { fontSize: 16, fontWeight: '400' },
  bodyMd: { fontSize: 14, fontWeight: '400' },
  bodySm: { fontSize: 12, fontWeight: '400' },
  mono: {
    fontFamily: Platform.OS === 'ios' ? 'Courier New' : 'monospace',
    fontSize: 13,
  },
};
```

#### 4.2.5 ThemeContext.tsx - 主题上下文
```typescript
// 类型定义
export type ThemeMode = 'light' | 'dark' | 'system';
export type ThemeContextValue = {
  colors: typeof colors;
  typography: typeof typography;
  spacing: typeof spacing;
  isDark: boolean;
};

// Fallback 值
const fallbackThemeValue: ThemeContextValue = {
  colors, typography, spacing, isDark: true,
};

// Context 创建
export const ThemeContext = React.createContext<ThemeContextValue>(fallbackThemeValue);

// Provider 组件
export const ThemeProvider = ({ children }: PropsWithChildren<object>) => {
  const [themeMode, setThemeMode] = useState<ThemeMode>('system');
  const systemScheme = useColorScheme() ?? 'light';

  useEffect(() => {
    void readThemeFromSettings().then(setThemeMode);
  }, []);

  const isDark = themeMode === 'dark' || (themeMode === 'system' && systemScheme === 'dark');

  return (
    <ThemeContext.Provider value={{ colors, typography, spacing, isDark }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

### 4.3 调用方文件引用统计

#### 4.3.1 直接导入 colors
- `src/navigation/MainTabs.tsx` - Tab 导航栏样式
- `src/components/ModeBadge.tsx` - 模式徽章
- `src/components/LoadingSpinner.tsx` - 加载动画
- `src/components/OccupancyGrid.tsx` -  occupancy 网格
- `src/components/SignalBar.tsx` - 信号强度条
- `src/components/ThemedText.tsx` - 主题文本
- `src/components/StatusDot.tsx` - 状态指示点
- `src/components/SparklineChart.tsx` - 迷你图表

#### 4.3.2 直接导入 spacing
- `src/screens/LiveScreen/index.tsx`
- `src/screens/LiveScreen/LiveHUD.tsx`
- `src/screens/SettingsScreen/RssiToggle.tsx`
- `src/screens/SettingsScreen/ServerUrlInput.tsx`
- `src/screens/MATScreen/AlertList.tsx`
- `src/screens/MATScreen/SurvivorCounter.tsx`
- `src/screens/MATScreen/AlertCard.tsx`
- `src/screens/MATScreen/index.tsx`
- `src/screens/SettingsScreen/index.tsx`
- `src/screens/ZonesScreen/index.tsx`
- `src/screens/SettingsScreen/ThemePicker.tsx`
- `src/screens/ZonesScreen/FloorPlanSvg.tsx`
- `src/screens/ZonesScreen/ZoneLegend.tsx`

#### 4.3.3 使用 ThemeProvider
- `App.tsx` - 应用根组件
- `src/__tests__/test-utils.tsx` - 测试工具封装
- 12 个测试文件使用 ThemeProvider 包裹组件

#### 4.3.4 使用 useTheme Hook
- `src/hooks/useTheme.ts` - 主题 Hook 封装
- `src/components/ThemedText.tsx` - 动态获取主题值

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本 |
|------|------|------|
| react | React Context API | 19.2.0 |
| react-native | useColorScheme, Platform | 0.83.2 |

### 5.2 内部依赖

| 被依赖模块 | 依赖方式 | 用途 |
|------------|----------|------|
| `src/stores/settingsStore.ts` | 动态导入 | 读取保存的主题偏好 |

### 5.3 依赖关系图

```
┌─────────────────────────────────────────────────────────────┐
│                        App.tsx                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   ThemeProvider                        │  │
│  │  ┌─────────────────────────────────────────────────┐  │  │
│  │  │              ThemeContext                        │  │  │
│  │  │  ┌───────────────────────────────────────────┐  │  │  │
│  │  │  │  ┌─────────┐ ┌───────────┐ ┌──────────┐  │  │  │  │
│  │  │  │  │ colors  │ │ spacing   │ │typography│  │  │  │  │
│  │  │  │  └─────────┘ └───────────┘ └──────────┘  │  │  │  │
│  │  │  └───────────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│   useTheme    │    │  直接导入使用  │    │  ThemedText   │
│    (Hook)     │    │ (colors/      │    │  (组件封装)    │
│               │    │  spacing)     │    │               │
└───────────────┘    └───────────────┘    └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              ▼
              ┌───────────────────────────────┐
              │     20+ 组件和屏幕             │
              │  (MainTabs, LiveScreen,       │
              │   VitalsScreen, etc.)         │
              └───────────────────────────────┘
```

### 5.4 与 settingsStore 的交互

```
ThemeContext.tsx
       │
       ├── 动态导入 ──▶ settingsStore.ts
       │                    │
       │                    ├── useSettingsStore (Zustand)
       │                    │       └── getState().theme
       │                    │
       │                    └── useStore (备选访问方式)
       │                            └── getState().theme
       │
       └── 验证 theme 值 ──▶ isValidThemeMode()
               │
               └── 'light' | 'dark' | 'system'
```

**settingsStore.ts 相关定义**：
```typescript
export type Theme = 'light' | 'dark' | 'system';

export interface SettingsState {
  theme: Theme;
  setTheme: (theme: Theme) => void;
  // ... 其他状态
}

export const useSettingsStore = create<SettingsState>()(
  persist(
    (set) => ({
      theme: 'system',
      setTheme: (theme) => set({ theme }),
      // ...
    }),
    {
      name: 'wifi-densepose-settings',
      storage: createJSONStorage(() => AsyncStorage),
    },
  ),
);
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 主题模式实现不完整

**问题**：虽然 ThemeContext 支持 `light`/`dark`/`system` 三种模式，但 `colors.ts` 只定义了一套颜色值（暗色系），没有为 Light 模式提供对应的颜色配置。

**影响**：
- 当用户选择 Light 模式时，界面仍然显示暗色颜色
- `isDark` 布尔值虽然正确，但颜色值没有相应切换

**代码证据**（ThemeContext.tsx:60）：
```typescript
const isDark = themeMode === 'dark' || (themeMode === 'system' && systemScheme === 'dark');
// isDark 仅用于 Context 值，colors 对象始终使用暗色值
```

#### 6.1.2 循环依赖风险

**问题**：`ThemeContext.tsx` 动态导入 `settingsStore`，而 `settingsStore` 可能间接依赖 theme 相关类型。

**当前缓解**：使用动态导入 `await import('../stores/settingsStore')` 避免编译时循环依赖。

#### 6.1.3 类型推导性能

**问题**：`ColorKey` 类型使用 `keyof typeof colors` 推导，在大型项目中可能导致类型检查性能下降。

**当前规模**：17 个颜色键，目前无性能问题。

### 6.2 边界情况

#### 6.2.1 主题读取失败回退

**场景**：settingsStore 初始化失败或存储损坏

**处理**：返回 `'system'` 默认值

```typescript
} catch {
  // No-op if store is unavailable during bootstrap.
}
return 'system';
```

#### 6.2.2 无效主题值处理

**场景**：存储中的 theme 值被篡改或版本升级导致不兼容

**处理**：`isValidThemeMode()` 类型守卫过滤无效值

```typescript
const isValidThemeMode = (value: unknown): value is ThemeMode => {
  return value === 'light' || value === 'dark' || value === 'system';
};
```

#### 6.2.3 Context 未包裹回退

**场景**：组件在 ThemeProvider 外使用 useTheme

**处理**：提供 `fallbackThemeValue` 默认值

```typescript
const fallbackThemeValue: ThemeContextValue = {
  colors, typography, spacing, isDark: true,
};
```

### 6.3 改进建议

#### 6.3.1 实现完整的 Light/Dark 主题切换

**建议方案**：
```typescript
// colors.ts
export const lightColors = {
  bg: '#FFFFFF',
  surface: '#F8FAFC',
  // ... 其他 Light 模式颜色
};

export const darkColors = {
  bg: '#0A0E1A',
  surface: '#111827',
  // ... 当前 colors 定义
};

// ThemeContext.tsx
const getColors = (isDark: boolean) => isDark ? darkColors : lightColors;
```

#### 6.3.2 添加主题变化监听

**建议**：当 settingsStore 中的 theme 变化时，ThemeProvider 应该响应更新。

**当前问题**：只在 mount 时读取一次，后续变化不响应。

**改进代码**：
```typescript
export const ThemeProvider = ({ children }: PropsWithChildren<object>) => {
  const [themeMode, setThemeMode] = useState<ThemeMode>('system');
  const systemScheme = useColorScheme() ?? 'light';
  
  // 添加订阅监听
  useEffect(() => {
    const unsubscribe = useSettingsStore.subscribe(
      (state) => state.theme,
      (theme) => isValidThemeMode(theme) && setThemeMode(theme)
    );
    return unsubscribe;
  }, []);
  
  // ...
};
```

#### 6.3.3 添加主题切换动画

**建议**：在 Light/Dark 切换时添加过渡动画，提升用户体验。

**实现方式**：
```typescript
import Animated, { useAnimatedStyle, withTiming } from 'react-native-reanimated';

const AnimatedView = Animated.createAnimatedComponent(View);

// 在主题变化时插值过渡背景色
const animatedStyle = useAnimatedStyle(() => ({
  backgroundColor: withTiming(isDark ? colors.bg : lightColors.bg),
}));
```

#### 6.3.4 统一颜色命名规范

**建议**：当前颜色命名混合了语义化（`success`, `danger`）和具体值（`signalLow`），建议统一规范：

```typescript
// 建议分层命名
export const colors = {
  // 基础色板
  palette: {
    cyan: { 500: '#32B8C6', 700: '#1A6B73' },
    red: { 500: '#FF4757' },
    // ...
  },
  // 语义层
  semantic: {
    success: '#2ED573',
    danger: '#FF4757',
    warning: '#FFA502',
  },
  // 应用层
  app: {
    bg: '#0A0E1A',
    surface: '#111827',
    // ...
  },
};
```

#### 6.3.5 添加 TypeScript 严格类型

**建议**：为 spacing 和 typography 也导出 key 类型：

```typescript
// spacing.ts
export type SpacingKey = keyof typeof spacing;

// typography.ts
export type TypographyPreset = keyof typeof typography;
```

#### 6.3.6 单元测试覆盖

**当前状态**：无专门针对 theme 模块的单元测试。

**建议测试用例**：
- ThemeProvider 正确初始化
- 主题模式切换逻辑
- 无效主题值过滤
- Context fallback 值正确性
- useTheme Hook 返回值结构

---

## 7. 附录

### 7.1 文件引用汇总

| 文件路径 | 行数 | 核心功能 |
|----------|------|----------|
| `ui/mobile/src/theme/index.ts` | 4 | 统一导出 |
| `ui/mobile/src/theme/colors.ts` | 22 | 颜色定义 |
| `ui/mobile/src/theme/spacing.ts` | 10 | 间距定义 |
| `ui/mobile/src/theme/typography.ts` | 26 | 排版定义 |
| `ui/mobile/src/theme/ThemeContext.tsx` | 74 | 主题上下文 |
| `ui/mobile/src/hooks/useTheme.ts` | 4 | 主题 Hook |
| `ui/mobile/App.tsx` | 74 | 应用入口 |
| `ui/mobile/src/stores/settingsStore.ts` | 47 | 设置存储 |
| `ui/mobile/src/__tests__/test-utils.tsx` | 36 | 测试工具 |

### 7.2 使用统计

- **直接引用 colors**：12 个文件
- **直接引用 spacing**：13 个文件
- **直接引用 typography**：1 个文件
- **使用 ThemeProvider**：14 个文件（1 生产 + 13 测试）
- **使用 useTheme Hook**：1 个文件
- **导入 ThemeMode 类型**：1 个文件

### 7.3 技术栈

- **框架**：React Native 0.83.2 + Expo ~55.0.4
- **状态管理**：Zustand ^5.0.11
- **持久化**：@react-native-async-storage/async-storage 2.2.0
- **动画**：react-native-reanimated 4.2.1
- **类型**：TypeScript ~5.9.2
