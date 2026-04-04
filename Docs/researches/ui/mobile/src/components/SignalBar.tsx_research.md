# SignalBar.tsx 深度研究

## 场景与职责

**SignalBar** 是 WiFi-DensePose 移动应用中的信号强度可视化组件，以水平进度条形式展示 0-100% 的数值。该组件在以下场景中使用：

1. **VitalsScreen** (`ui/mobile/src/screens/VitalsScreen/index.tsx`): 显示置信度进度条
2. **MATScreen** (`ui/mobile/src/screens/MATScreen/SurvivorCounter.tsx`): 可能用于显示救援进度
3. **通用指标展示**: 任何需要百分比可视化的场景

组件采用简洁的水平条设计，左侧显示标签，中间是进度轨道，右侧显示百分比数值。

## 功能点目的

### 1. 百分比可视化
- 将 0-1 范围的数值转换为百分比显示
- 自动限制在 [0, 100]% 范围
- 右侧显示整数百分比数值

### 2. 平滑动画过渡
- 数值变化时 250ms 的平滑过渡
- 使用 Reanimated 的 `withTiming` 实现
- 提供流畅的视觉反馈

### 3. 可定制外观
- 支持自定义填充颜色（默认主题强调色）
- 轨道使用主题 surfaceAlt 颜色
- 标签和百分比使用主题文字色

### 4. 响应式布局
- 垂直堆叠布局（标签、轨道、百分比）
- 自动适应容器宽度
- 固定轨道高度 8px，圆角设计

## 具体技术实现

### 关键数据结构与类型

```typescript
// 组件属性接口
type SignalBarProps = {
  value: number;       // 当前值（0-1 或 0-100）
  label: string;       // 标签文本
  color?: string;      // 填充颜色（默认 colors.accent）
};

// 数值限制函数
const clamp01 = (value: number) => Math.max(0, Math.min(1, value));
```

### 动画实现

```typescript
export const SignalBar = ({ value, label, color = colors.accent }: SignalBarProps) => {
  // 初始化动画值
  const progress = useSharedValue(clamp01(value));

  // 数值变化时触发动画
  useEffect(() => {
    progress.value = withTiming(clamp01(value), { duration: 250 });
  }, [value, progress]);

  // 绑定动画样式
  const animatedFill = useAnimatedStyle(() => ({
    width: `${progress.value * 100}%`,
  }));

  // ...
};
```

### 布局结构

```typescript
<View style={styles.container}>
  {/* 标签 */}
  <ThemedText preset="bodySm" style={styles.label}>
    {label}
  </ThemedText>
  
  {/* 进度轨道 */}
  <View style={styles.track}>
    <Animated.View 
      style={[styles.fill, { backgroundColor: color }, animatedFill]} 
    />
  </View>
  
  {/* 百分比数值 */}
  <ThemedText preset="bodySm" style={styles.percent}>
    {Math.round(clamp01(value) * 100)}%
  </ThemedText>
</View>
```

### 样式系统

```typescript
const styles = StyleSheet.create({
  container: {
    gap: 6,  // 元素间距
  },
  label: {
    marginBottom: 4,
  },
  track: {
    height: 8,
    borderRadius: 4,  // 圆角
    backgroundColor: colors.surfaceAlt,
    overflow: 'hidden',  // 裁剪填充条
  },
  fill: {
    height: '100%',
    borderRadius: 4,
  },
  percent: {
    textAlign: 'right',
    color: colors.textSecondary,
  },
});
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/SignalBar.tsx`

### 依赖文件
```typescript
import { useEffect } from 'react';
import { StyleSheet, View } from 'react-native';
import Animated, { useAnimatedStyle, useSharedValue, withTiming } from 'react-native-reanimated';
import { ThemedText } from './ThemedText';
import { colors } from '../theme/colors';
```

### 调用方文件
| 文件路径 | 使用场景 | 标签示例 |
|---------|---------|---------|
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | 分类置信度 | "Confidence" |

### 使用示例
```typescript
// VitalsScreen.tsx 中的置信度条
<View style={styles.confidenceContainer}>
  <ThemedText preset="bodySm" color="textSecondary">
    Confidence
  </ThemedText>
  <View style={styles.confidenceBarTrack}>
    <Animated.View style={[styles.confidenceBarFill, animatedConfidenceStyle]} />
  </View>
  <ThemedText preset="bodySm">{Math.round(confidence * 100)}%</ThemedText>
</View>

// 注意：VitalsScreen 中直接实现了类似功能，未使用 SignalBar 组件
```

### 测试文件
- **单元测试**: `ui/mobile/src/__tests__/components/SignalBar.test.tsx`
  - 测试标签渲染
  - 测试百分比计算和限制
  - 测试负值和超界值处理
  - 测试自定义颜色

## 依赖与外部交互

### 核心依赖
- **react-native-reanimated**: 提供流畅的宽度动画
  - `useSharedValue`: 创建动画值
  - `withTiming`: 定时动画
  - `useAnimatedStyle`: 绑定动画到样式

- **内部组件**
  - `ThemedText`: 主题化文本渲染
  - `colors`: 主题色彩配置

### 数据流
```
父组件 (业务逻辑计算百分比)
  ↓
value: number (0-1 范围)
  ↓
SignalBar (动画和渲染)
  ↓
Animated.View (宽度动画)
```

### 数值处理
```typescript
// 输入值处理流程
rawValue (可能 >1 或 <0)
  ↓ clamp01
clampedValue (0-1 范围)
  ↓ *100
percentage (0-100 整数)
```

## 风险、边界与改进建议

### 当前风险

1. **使用不一致**
   - VitalsScreen 中直接实现了类似功能，未使用 SignalBar 组件
   - 代码重复，维护困难
   - 视觉风格可能不一致

2. **动画性能**
   - 使用 `width` 属性动画
   - 在低端设备上可能触发布局计算
   - 建议使用 `transform: scaleX` 优化

3. **可访问性缺失**
   - 没有 `accessibilityRole` 或 `accessibilityValue`
   - 屏幕阅读器无法读取进度值
   - 没有减少动画选项

4. **功能局限**
   - 不支持分段颜色（如低/中/高不同颜色）
   - 不支持缓冲进度（如视频加载）
   - 不支持垂直方向

### 边界情况

1. **极端数值**
   - 负值：限制为 0%
   - >1 的值：限制为 100%
   - NaN/Infinity：未明确处理，可能显示异常

2. **空标签**
   - 如果 label 为空字符串，仍然渲染标签区域
   - 可能导致不必要的间距

3. **频繁更新**
   - 250ms 动画时长可能跟不上高频更新
   - 可能导致动画队列堆积

### 改进建议

1. **统一使用**
```typescript
// VitalsScreen.tsx 应该使用 SignalBar 替代自定义实现
<SignalBar 
  value={confidence} 
  label="Confidence" 
  color={colors.success}
/>
```

2. **性能优化**
```typescript
// 使用 transform 替代 width 动画
const animatedFill = useAnimatedStyle(() => ({
  transform: [{ scaleX: progress.value }],
  width: '100%',  // 固定宽度，通过 scale 控制显示
}));
```

3. **无障碍支持**
```typescript
<Animated.View
  style={[styles.fill, { backgroundColor: color }, animatedFill]}
  accessibilityRole="progressbar"
  accessibilityValue={{
    min: 0,
    max: 100,
    now: Math.round(clamp01(value) * 100),
  }}
/>
```

4. **分段颜色支持**
```typescript
type SignalBarProps = {
  // ...
  segments?: { threshold: number; color: string }[];
};

// 示例：低红、中黄、高绿
segments={[
  { threshold: 0.3, color: colors.danger },
  { threshold: 0.7, color: colors.warn },
  { threshold: 1, color: colors.success },
]}
```

5. **更多自定义选项**
```typescript
type SignalBarProps = {
  // ...
  height?: number;           // 自定义高度
  borderRadius?: number;     // 自定义圆角
  showPercentage?: boolean;  // 是否显示百分比
  formatValue?: (value: number) => string;  // 自定义格式化
  animated?: boolean;        // 是否启用动画
};
```

6. **减少动画支持**
```typescript
import { AccessibilityInfo } from 'react-native';

const [reduceMotion, setReduceMotion] = useState(false);

useEffect(() => {
  AccessibilityInfo.isReduceMotionEnabled().then(setReduceMotion);
}, []);

// 动画配置
const animationConfig = reduceMotion 
  ? { duration: 0 } 
  : { duration: 250 };

progress.value = withTiming(clamp01(value), animationConfig);
```

7. **数值验证**
```typescript
const clamp01 = (value: number) => {
  if (!Number.isFinite(value)) {
    console.warn(`SignalBar: Invalid value ${value}`);
    return 0;
  }
  return Math.max(0, Math.min(1, value));
};
```

8. **React.memo 优化**
```typescript
export const SignalBar = memo(({ value, label, color }: SignalBarProps) => {
  // ...
}, (prev, next) => {
  // 自定义比较函数
  return prev.value === next.value && 
         prev.label === next.label && 
         prev.color === next.color;
});
```
