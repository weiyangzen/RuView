# ThemePicker.tsx 研究文档

## 场景与职责

`ThemePicker.tsx` 是 WiFi-DensePose Mobile 应用设置界面中的主题选择组件，负责提供应用外观主题（浅色/深色/系统）的切换功能。

该组件位于 `ui/mobile/src/screens/SettingsScreen/` 目录下，作为 `SettingsScreen/index.tsx` 的组成部分，属于 APPEARANCE（外观）配置卡片内的核心控件。

### 业务背景
- 应用支持三种主题模式：浅色(light)、深色(dark)、跟随系统(system)
- 深色主题为默认和主要使用场景（配色方案以深色为主）
- 主题设置需要持久化保存并在应用重启后恢复

---

## 功能点目的

### 核心功能
1. **主题选项展示**：以按钮组形式展示三个主题选项
2. **当前状态指示**：高亮显示当前选中的主题
3. **主题切换**：点击选项切换应用主题

### 用户交互流程
1. 用户查看当前主题（高亮按钮）
2. 用户点击目标主题按钮
3. 组件通过 `onChange` 回调通知父组件
4. 父组件更新主题状态并触发主题上下文更新
5. 应用界面根据新主题重新渲染

---

## 具体技术实现

### 组件接口定义

```typescript
import { ThemeMode } from '@/theme/ThemeContext';

type ThemePickerProps = {
  value: ThemeMode;           // 当前选中的主题
  onChange: (value: ThemeMode) => void;  // 主题变更回调
};

// ThemeMode 定义
type ThemeMode = 'light' | 'dark' | 'system';
```

### 选项配置

```typescript
const OPTIONS: ThemeMode[] = ['light', 'dark', 'system'];
```

### 渲染结构

```jsx
<View style={{ flexDirection: 'row', gap: spacing.sm, marginTop: spacing.sm }}>
  {OPTIONS.map((option) => {
    const isActive = option === value;
    return (
      <Pressable
        key={option}
        onPress={() => onChange(option)}
        style={{
          flex: 1,                    // 三等分宽度
          borderRadius: 8,
          borderWidth: 1,
          borderColor: isActive ? colors.accent : colors.border,
          backgroundColor: isActive ? `${colors.accent}22` : '#0D1117',
          paddingVertical: 10,
          alignItems: 'center',
        }}
      >
        <ThemedText
          preset="labelMd"
          style={{ color: isActive ? colors.accent : colors.textSecondary }}
        >
          {option.toUpperCase()}      // LIGHT / DARK / SYSTEM
        </ThemedText>
      </Pressable>
    );
  })}
</View>
```

### 样式状态映射

| 状态 | 边框颜色 | 背景色 | 文本颜色 |
|------|---------|--------|---------|
| 选中 (isActive) | `colors.accent` (#32B8C6) | `${colors.accent}22` (20%透明度青色) | `colors.accent` |
| 未选中 | `colors.border` (#1E293B) | `#0D1117` (硬编码深色) | `colors.textSecondary` (#94A3B8) |

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `ui/mobile/src/screens/SettingsScreen/ThemePicker.tsx`
- **大小**: 1,363 bytes
- **导出**: 具名导出 `ThemePicker`

### 导入依赖

| 导入路径 | 类型 | 用途 |
|---------|------|------|
| `react-native` (Pressable, View) | RN 核心组件 | 可点击按钮、布局容器 |
| `@/theme/ThemeContext` | 类型定义 | ThemeMode 类型 |
| `@/components/ThemedText` | 业务组件 | 主题化文本渲染 |
| `@/theme/colors` | 常量 | 颜色系统 |
| `@/theme/spacing` | 常量 | 间距系统 |

### 类型定义来源

```typescript
// @/theme/ThemeContext.tsx
export type ThemeMode = 'light' | 'dark' | 'system';
```

### 调用方

| 调用文件 | 调用方式 | 上下文 |
|---------|---------|--------|
| `SettingsScreen/index.tsx` | `<ThemePicker value={theme} onChange={setTheme} />` | APPEARANCE 卡片内 |

### 主题状态流

```
ThemePicker (UI 组件)
    ↓ onChange 回调
SettingsScreen/index.tsx
    ↓ setTheme
useSettingsStore (Zustand store)
    ↓ persist middleware
AsyncStorage (本地持久化)
    ↓ 应用启动时读取
ThemeProvider (主题上下文)
    ↓ React Context
ThemedText/ThemedView (主题消费组件)
```

### 主题上下文实现

```typescript
// @/theme/ThemeContext.tsx
export const ThemeProvider = ({ children }: PropsWithChildren<object>) => {
  const [themeMode, setThemeMode] = useState<ThemeMode>('system');
  const systemScheme = useColorScheme() ?? 'light';

  useEffect(() => {
    void readThemeFromSettings().then(setThemeMode);
  }, []);

  // 计算实际是否深色
  const isDark = themeMode === 'dark' || (themeMode === 'system' && systemScheme === 'dark');

  return (
    <ThemeContext.Provider value={{ colors, typography, spacing, isDark }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

---

## 依赖与外部交互

### 主题系统架构

```
ThemeContext.tsx (提供者)
    ├── colors.ts (配色常量)
    ├── spacing.ts (间距常量)
    ├── typography.ts (字体常量)
    └── useTheme.ts (消费 Hook)
```

### 颜色系统

```typescript
// @/theme/colors.ts
export const colors = {
  bg: '#0A0E1A',
  surface: '#111827',
  surfaceAlt: '#1A2233',
  accent: '#32B8C6',        // 主题强调色
  accentDim: '#1A6B73',
  danger: '#FF4757',
  textPrimary: '#E2E8F0',
  textSecondary: '#94A3B8',
  border: '#1E293B',
  // ...
};
```

### 状态管理

```typescript
// @/stores/settingsStore.ts
export type Theme = 'light' | 'dark' | 'system';

export interface SettingsState {
  theme: Theme;
  setTheme: (theme: Theme) => void;
  // ...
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
    }
  )
);
```

### React Native API
- `Pressable`: 跨平台可点击组件
  - `onPress`: 点击回调
  - `style`: 支持函数或对象形式
- `View`: 布局容器
  - `flexDirection: 'row'`: 水平排列
  - `gap`: 子元素间距

---

## 风险、边界与改进建议

### 已知限制

1. **背景色硬编码**
   - 未选中状态的背景色 `#0D1117` 是硬编码值
   - 与 `colors.surface` (#111827) 接近但不一致
   - 建议：使用主题系统中的 `colors.surface` 或 `colors.bg`

2. **无动画过渡**
   - 主题切换时无视觉过渡效果
   - 建议：添加 `LayoutAnimation` 或 `Animated` 实现平滑过渡

3. **无预览效果**
   - 用户无法在选择前预览主题效果
   - 建议：添加小型预览区域或实时预览

### 潜在风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| 硬编码颜色值 | 低 | 未选中背景色 `#0D1117` 不在主题系统中 |
| 无无障碍支持 | 中 | Pressable 缺少 accessibility 属性 |
| 无确认机制 | 低 | 主题立即切换，无法撤销 |
| 文本大写转换 | 低 | `toUpperCase()` 可能对某些本地化不友好 |

### 改进建议

1. **修复硬编码颜色**
```typescript
backgroundColor: isActive ? `${colors.accent}22` : colors.surface,
// 或
backgroundColor: isActive ? `${colors.accent}22` : colors.surfaceAlt,
```

2. **添加无障碍支持**
```tsx
<Pressable
  key={option}
  onPress={() => onChange(option)}
  accessibilityLabel={`${option} theme`}
  accessibilityRole="radio"
  accessibilityState={{ checked: isActive }}
  // ...
>
```

3. **添加切换动画**
```typescript
import { LayoutAnimation } from 'react-native';

const handlePress = (option: ThemeMode) => {
  LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
  onChange(option);
};
```

4. **图标增强（可选）**
   - 为每个主题选项添加对应图标（太阳/月亮/显示器）
   - 提升视觉识别度

### 测试覆盖

相关测试文件：`ui/mobile/src/__tests__/screens/SettingsScreen.test.tsx`

当前测试覆盖：
- 组件渲染验证
- APPEARANCE 区域存在性检查

建议补充：
- 主题切换交互测试
- 高亮状态验证
- 无障碍属性测试
- 主题持久化验证
