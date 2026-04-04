# ModeBadge.tsx 深度研究

## 场景与职责

**ModeBadge** 是 WiFi-DensePose 移动应用中的模式标识徽章组件，用于清晰标识当前应用的工作模式。该组件在以下场景中使用：

1. **LiveHUD** (`ui/mobile/src/screens/LiveScreen/LiveHUD.tsx`): 显示当前感知模式（LIVE/SIM/RSSI）
2. **VitalsScreen** (`ui/mobile/src/screens/VitalsScreen/index.tsx`): 显示模拟模式标识

组件采用胶囊形状的徽章设计，通过颜色和文字直观区分不同的工作模式。

## 功能点目的

### 1. 模式状态可视化
- **CSI**: 信道状态信息模式（青色主题）
- **RSSI**: 信号强度指示模式（橙色主题）
- **SIM**: 模拟数据模式（红色主题）
- **LIVE**: 实时数据模式（绿色主题）

### 2. 色彩编码系统
每种模式有独特的视觉标识：
- 背景色：半透明主题色
- 边框色：纯色主题色
- 文字色：纯色主题色

### 3. 胶囊形状设计
- 大圆角（borderRadius: 999）创建胶囊形状
- 统一内边距确保视觉平衡
- 大写字母和字间距增强可读性

## 具体技术实现

### 关键数据结构与类型

```typescript
// 模式类型
type Mode = 'CSI' | 'RSSI' | 'SIM' | 'LIVE';

// 样式配置结构
interface ModeStyle {
  background: string;  // 背景色（带透明度）
  border: string;      // 边框色
  color: string;       // 文字色
}

// 组件属性接口
type ModeBadgeProps = {
  mode: Mode;
};

// 样式映射表
const modeStyle: Record<Mode, ModeStyle> = {
  CSI: {
    background: 'rgba(50, 184, 198, 0.25)',   // 青色半透明
    border: colors.accent,                     // 青色
    color: colors.accent,
  },
  RSSI: {
    background: 'rgba(255, 165, 2, 0.2)',     // 橙色半透明
    border: colors.warn,                       // 橙色
    color: colors.warn,
  },
  SIM: {
    background: 'rgba(255, 71, 87, 0.18)',    // 红色半透明
    border: colors.simulated,                  // 红色
    color: colors.simulated,
  },
  LIVE: {
    background: 'rgba(46, 213, 115, 0.18)',   // 绿色半透明
    border: colors.connected,                  // 绿色
    color: colors.connected,
  },
};
```

### 样式系统

```typescript
const styles = StyleSheet.create({
  badge: {
    paddingHorizontal: 10,
    paddingVertical: 4,
    borderRadius: 999,      // 胶囊形状
    borderWidth: 1,
    overflow: 'hidden',
    letterSpacing: 1,       // 字母间距
    textAlign: 'center',
  },
});
```

### 渲染逻辑

```typescript
export const ModeBadge = ({ mode }: ModeBadgeProps) => {
  const style = modeStyle[mode];  // 根据模式获取样式配置

  return (
    <ThemedText
      preset="labelMd"  // 使用标签中等预设
      style={[
        styles.badge,
        {
          backgroundColor: style.background,
          borderColor: style.border,
          color: style.color,
        },
      ]}
    >
      {mode}  // 直接显示模式名称
    </ThemedText>
  );
};
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/ModeBadge.tsx`

### 依赖文件
```typescript
import { StyleSheet } from 'react-native';
import { ThemedText } from './ThemedText';
import { colors } from '../theme/colors';
```

### 调用方文件
| 文件路径 | 使用场景 | 模式值 |
|---------|---------|--------|
| `ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` | HUD 状态面板 | LIVE / SIM / RSSI |
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | 模拟模式指示 | SIM |

### 使用示例
```typescript
// LiveHUD.tsx
<ModeBadge mode={mode} />  // mode: 'LIVE' | 'SIM' | 'RSSI'

// VitalsScreen.tsx
{isSimulated ? <ModeBadge mode="SIM" /> : null}
```

## 依赖与外部交互

### 内部依赖
- **ThemedText**: 主题化文本组件，使用 `labelMd` 预设
- **colors**: 主题色彩配置
  - `colors.accent`: #32B8C6 (青色)
  - `colors.warn`: #FFA502 (橙色)
  - `colors.simulated`: #FFA502 (橙色)
  - `colors.connected`: #2ED573 (绿色)

### 数据流
```
LiveScreen/VitalsScreen (业务逻辑确定模式)
  ↓
mode: Mode (作为 props 传递)
  ↓
ModeBadge (根据 mode 查找样式配置)
  ↓
ThemedText (渲染带样式的徽章)
```

### 模式映射关系
在 LiveScreen 中，模式由以下逻辑确定：
```typescript
const getMode = (
  status: ConnectionStatus,
  isSimulated: boolean,
  frame: SensingFrame | null,
): LiveMode => {
  if (isSimulated || frame?.source === 'simulated') return 'SIM';
  if (status === 'connected') return 'LIVE';
  return 'RSSI';
};
```

## 风险、边界与改进建议

### 当前风险

1. **硬编码透明度值**
   - 各模式的背景透明度不一致（0.25, 0.2, 0.18）
   - 缺乏设计系统一致性
   - 难以维护和调整

2. **模式类型不匹配**
   - `Mode` 类型包含 'CSI' 但当前未被使用
   - `LiveMode` 类型（在 LiveHUD.tsx 中）与 `Mode` 类型不完全一致
   - 类型定义分散，可能导致不一致

3. **可访问性缺失**
   - 没有无障碍属性
   - 颜色对比度可能不足（特别是半透明背景）
   - 屏幕阅读器无法识别模式状态

4. **扩展性限制**
   - 新增模式需要修改组件源码
   - 不支持动态主题或自定义颜色
   - 不支持不同尺寸

### 边界情况

1. **无效模式值**
   - 如果传递未定义的模式，会返回 `undefined` 样式
   - 可能导致渲染错误或视觉异常

2. **长文本溢出**
   - 当前模式名称都是短缩写（3-4字符）
   - 如果模式名称变长，可能需要调整布局

3. **主题切换**
   - 当前颜色来自静态 `colors` 对象
   - 动态主题切换时不会自动更新

### 改进建议

1. **统一透明度规范**
```typescript
const TRANSPARENCY = {
  background: 0.2,  // 统一使用 20% 透明度
};

const modeStyle: Record<Mode, ModeStyle> = {
  CSI: {
    background: withAlpha(colors.accent, TRANSPARENCY.background),
    border: colors.accent,
    color: colors.accent,
  },
  // ...
};
```

2. **类型安全增强**
```typescript
// 统一模式类型定义
export type AppMode = 'CSI' | 'RSSI' | 'SIM' | 'LIVE';

// 在调用方使用相同类型
import type { AppMode } from '@/components/ModeBadge';

const getMode = (status: ConnectionStatus, ...): AppMode => {
  // ...
};
```

3. **无障碍支持**
```typescript
<ThemedText
  preset="labelMd"
  style={[...]}
  accessibilityRole="status"
  accessibilityLabel={`当前模式: ${mode}`}
>
  {mode}
</ThemedText>
```

4. **配置化设计**
```typescript
type ModeBadgeProps = {
  mode: Mode;
  size?: 'sm' | 'md' | 'lg';  // 支持不同尺寸
  variant?: 'filled' | 'outlined';  // 不同变体
};

const sizeStyles = {
  sm: { paddingHorizontal: 6, paddingVertical: 2, fontSize: 10 },
  md: { paddingHorizontal: 10, paddingVertical: 4, fontSize: 12 },
  lg: { paddingHorizontal: 14, paddingVertical: 6, fontSize: 14 },
};
```

5. **主题集成增强**
```typescript
const { colors, mode } = useTheme();

// 根据当前主题动态调整
const getModeStyle = (modeKey: Mode) => {
  const baseStyle = modeStyle[modeKey];
  if (mode === 'dark') {
    return baseStyle;
  }
  // 亮色主题使用不同的透明度
  return {
    ...baseStyle,
    background: adjustAlpha(baseStyle.background, 0.1),
  };
};
```

6. **动画效果**
```typescript
// 模式切换时添加过渡动画
import Animated, { withSpring } from 'react-native-reanimated';

const scale = useSharedValue(1);

useEffect(() => {
  scale.value = withSequence(
    withSpring(1.1, { damping: 10 }),
    withSpring(1, { damping: 10 })
  );
}, [mode]);
```

7. **文档和示例**
```typescript
/**
 * 模式徽章组件
 * @example
 * <ModeBadge mode="LIVE" />  // 实时模式
 * <ModeBadge mode="SIM" />   // 模拟模式
 */
export const ModeBadge = ({ mode }: ModeBadgeProps) => {
  // ...
};
```
