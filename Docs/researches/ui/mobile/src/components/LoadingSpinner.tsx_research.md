# LoadingSpinner.tsx 深度研究

## 场景与职责

**LoadingSpinner** 是 WiFi-DensePose 移动应用中的加载指示器组件，用于在异步操作期间提供视觉反馈。该组件在以下场景中使用：

1. **LiveScreen** (`ui/mobile/src/screens/LiveScreen/index.tsx`): WebView 渲染器加载时显示
2. **数据加载状态**: 任何需要等待异步操作的场景

组件采用旋转的环形进度条设计，提供清晰且不显眼的加载状态指示。

## 功能点目的

### 1. 旋转动画指示
- 360° 无限旋转动画
- 900ms 每圈，线性缓动
- 提供即时的"进行中"视觉反馈

### 2. 进度环设计
- 使用 SVG 绘制双环结构
- 背景环：半透明白色（20%透明度）
- 前景环：主题强调色，带圆角端点
- 30% 填充，70% 间隙的虚线效果

### 3. 可定制外观
- 支持自定义尺寸（默认36px）
- 支持自定义颜色（默认主题强调色）
- 支持自定义样式覆盖

### 4. 非交互性
- `pointerEvents="none"` 确保不拦截用户操作
- 可作为覆盖层显示在内容之上

## 具体技术实现

### 关键数据结构与类型

```typescript
// 组件属性接口
type LoadingSpinnerProps = {
  size?: number;      // 尺寸（默认36）
  color?: string;     // 颜色（默认colors.accent）
  style?: ViewStyle;  // 额外样式
};
```

### 几何计算

```typescript
const strokeWidth = Math.max(4, size * 0.14);  // 线条粗细（最小4px）
const center = size / 2;                        // 中心点
const radius = center - strokeWidth;            // 半径（考虑线条宽度）
const circumference = 2 * Math.PI * radius;     // 圆周长
```

### 动画实现

```typescript
// 创建旋转动画值
const rotation = useSharedValue(0);

useEffect(() => {
  rotation.value = withRepeat(
    withTiming(360, { 
      duration: 900,      // 900ms 每圈
      easing: Easing.linear  // 线性匀速
    }), 
    -1  // 无限循环
  );
}, [rotation]);

// 绑定旋转样式
const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ rotateZ: `${rotation.value}deg` }],
}));
```

### SVG 结构

```typescript
<Svg width={size} height={size} viewBox={`0 0 ${size} ${size}`}>
  {/* 背景轨道环 */}
  <Circle
    cx={center}
    cy={center}
    r={radius}
    stroke="rgba(255,255,255,0.2)"  // 半透明白色
    strokeWidth={strokeWidth}
    fill="none"
  />
  {/* 前景进度环 */}
  <Circle
    cx={center}
    cy={center}
    r={radius}
    stroke={color}  // 主题强调色
    strokeWidth={strokeWidth}
    fill="none"
    strokeLinecap="round"  // 圆角端点
    strokeDasharray={`${circumference * 0.3} ${circumference * 0.7}`}  // 30% 填充
    strokeDashoffset={circumference * 0.2}  // 偏移创建旋转效果
  />
</Svg>
```

### 容器结构

```typescript
<Animated.View 
  style={[
    styles.container, 
    { width: size, height: size }, 
    style, 
    animatedStyle
  ]} 
  pointerEvents="none"  // 不拦截点击
>
  <Svg ... />
</Animated.View>
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/LoadingSpinner.tsx`

### 依赖文件
```typescript
import { useEffect } from 'react';
import { StyleSheet, ViewStyle } from 'react-native';
import Animated, { Easing, useAnimatedStyle, useSharedValue, withRepeat, withTiming } from 'react-native-reanimated';
import Svg, { Circle } from 'react-native-svg';
import { colors } from '../theme/colors';
```

### 调用方文件
| 文件路径 | 使用场景 | 配置 |
|---------|---------|-----|
| `ui/mobile/src/screens/LiveScreen/index.tsx` | WebView 加载等待 | 默认配置 |

### 使用示例
```typescript
{!ready && (
  <View style={styles.loadingWrap}>
    <LoadingSpinner />
    <ThemedText preset="bodyMd" style={styles.loadingText}>
      Loading live renderer
    </ThemedText>
  </View>
)}
```

## 依赖与外部交互

### 核心依赖
- **react-native-reanimated**: 提供流畅的旋转动画
  - `useSharedValue`: 创建动画值
  - `withRepeat`: 无限循环
  - `withTiming`: 定时动画
  - `Easing.linear`: 线性缓动
  - `useAnimatedStyle`: 绑定动画到样式

- **react-native-svg**: SVG 图形渲染
  - `Svg`: SVG 容器
  - `Circle`: 环形基础图形

- **主题系统**
  - `colors.accent`: 默认强调色（#32B8C6）

### 动画参数
| 参数 | 值 | 说明 |
|-----|---|-----|
| duration | 900ms | 每圈旋转时间 |
| easing | linear | 匀速旋转 |
| iterations | -1 | 无限循环 |
| strokeDasharray | 30% / 70% | 填充/间隙比例 |

## 风险、边界与改进建议

### 当前风险

1. **动画性能**
   - 使用 JavaScript 线程驱动动画
   - 在低端设备上可能不够流畅
   - 多个 Spinner 同时显示可能消耗资源

2. **可访问性缺失**
   - 没有 `accessibilityRole` 或 `accessibilityLabel`
   - 屏幕阅读器用户无法感知加载状态
   - 没有减少动画选项（对前庭功能障碍用户不友好）

3. **自定义能力有限**
   - 不支持自定义动画速度
   - 不支持自定义填充比例
   - 不支持不同的视觉风格（如脉冲、弹跳）

4. **主题集成不足**
   - 仅支持单色，不支持主题渐变
   - 背景色固定为半透明白色

### 边界情况

1. **极小尺寸**
   - size < 16 时 strokeWidth 计算可能为 0
   - 当前使用 `Math.max(4, size * 0.14)` 保护

2. **零尺寸**
   - 如果 size=0，SVG 渲染可能出错
   - 建议添加最小尺寸限制

3. **频繁挂载/卸载**
   - 每次挂载启动新动画
   - 频繁切换可能导致动画累积

### 改进建议

1. **无障碍支持**
```typescript
<Animated.View
  style={[...]}
  pointerEvents="none"
  accessibilityRole="progressbar"
  accessibilityLabel="加载中"
  accessibilityValue={{ min: 0, max: 100, now: 50 }}
  importantForAccessibility="yes"
>
```

2. **减少动画选项**
```typescript
import { AccessibilityInfo } from 'react-native';

const [reduceMotion, setReduceMotion] = useState(false);

useEffect(() => {
  AccessibilityInfo.isReduceMotionEnabled().then(setReduceMotion);
  const subscription = AccessibilityInfo.addEventListener(
    'reduceMotionChanged',
    setReduceMotion
  );
  return () => subscription.remove();
}, []);

// 如果 reduceMotion 为 true，使用静态指示器
```

3. **更多自定义选项**
```typescript
type LoadingSpinnerProps = {
  size?: number;
  color?: string;
  style?: ViewStyle;
  // 新增
  duration?: number;           // 自定义动画时长
  fillRatio?: number;          // 填充比例（默认0.3）
  strokeWidth?: number;        // 自定义线条粗细
  variant?: 'spin' | 'pulse' | 'bounce';  // 不同动画风格
};
```

4. **使用原生驱动动画**
```typescript
// 确保使用原生驱动以获得最佳性能
const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ rotateZ: `${rotation.value}deg` }],
}), []);  // 空依赖数组优化
```

5. **添加加载进度支持**
```typescript
type LoadingSpinnerProps = {
  // ...
  progress?: number;  // 0-1，如果提供则显示为进度环而非无限旋转
};

// 根据 progress 计算 strokeDashoffset
const progressOffset = progress !== undefined 
  ? circumference * (1 - progress)
  : circumference * 0.2;
```

6. **性能优化**
```typescript
// 使用 React.memo 避免不必要的重渲染
export const LoadingSpinner = memo(({ size, color, style }: LoadingSpinnerProps) => {
  // ...
});

// 动画值使用 useRef 而非 useState
const rotation = useRef(new Animated.Value(0)).current;
```

7. **主题集成增强**
```typescript
const { colors, isDark } = useTheme();

// 根据主题自动调整背景色
const trackColor = isDark ? 'rgba(255,255,255,0.2)' : 'rgba(0,0,0,0.1)';
```
