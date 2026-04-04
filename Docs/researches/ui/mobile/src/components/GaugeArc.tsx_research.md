# GaugeArc.tsx 深度研究

## 场景与职责

**GaugeArc** 是 WiFi-DensePose 移动应用中的高级数据可视化组件，用于以弧形仪表盘形式展示数值型指标。该组件在以下场景中使用：

1. **HeartRateGauge** (`ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx`): 显示心率代理指标 (40-120 BPM)
2. **BreathingGauge** (`ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx`): 显示呼吸频率指标 (0-30 BPM)

组件采用 270° 弧形设计（从 -135° 开始），提供直观的数值可视化，特别适用于生命体征等需要关注数值范围的指标。

## 功能点目的

### 1. 弧形数值可视化
- 以 270° 弧形进度条展示数值在范围内的位置
- 背景轨道显示完整范围，前景弧线显示当前值
- 数值越大，填充的弧长越长

### 2. 动态颜色渐变
- 支持单色或双色渐变 (`color` 到 `colorTo`)
- 使用 `interpolateColor` 实现平滑的颜色过渡
- 适用于表示数值从"正常"到"警告"的渐变（如心率从绿色到红色）

### 3. 弹簧动画效果
- 数值变化时使用弹簧物理动画
- 配置：damping=16, stiffness=140, mass=1
- 提供自然流畅的数值过渡体验

### 4. 数值格式化显示
- 中央显示格式化后的数值和单位
- 处理非数值情况（显示 '--'）
- 自动限制在 min/max 范围内

## 具体技术实现

### 关键数据结构与类型

```typescript
// 组件属性接口
type GaugeArcProps = {
  value: number;      // 当前值
  min?: number;       // 最小值（默认0）
  max: number;        // 最大值
  label: string;      // 标签文本（显示在数值下方）
  unit: string;       // 单位文本
  color: string;      // 起始颜色
  colorTo?: string;   // 结束颜色（可选，启用渐变）
  size?: number;      // 组件尺寸（默认140）
};

// SVG 动画组件
const AnimatedCircle = Animated.createAnimatedComponent(Circle);
```

### 几何计算逻辑

```typescript
// 核心几何计算
const radius = (size - 20) / 2;           // 半径（留出边距）
const circumference = 2 * Math.PI * radius; // 圆周长
const arcLength = circumference * 0.75;    // 270° 弧长（75%圆周）
const strokeWidth = 12;                    // 弧线粗细
```

### 数值归一化

```typescript
const clamp = (value: number, min: number, max: number) => 
  Math.max(min, Math.min(max, value));

const normalized = useMemo(() => {
  const span = max - min;
  const safeSpan = span > 0 ? span : 1;  // 防止除以零
  return clamp((value - min) / safeSpan, 0, 1);
}, [value, min, max]);
```

### 动画实现

```typescript
// 共享值用于动画
const progress = useSharedValue(0);

// 数值变化时触发动画
useEffect(() => {
  progress.value = withSpring(normalized, {
    damping: 16,
    stiffness: 140,
    mass: 1,
  });
}, [normalized, progress]);

// 动画属性绑定
const animatedStroke = useAnimatedProps(() => {
  const dashOffset = arcLength - arcLength * progress.value;
  const strokeColor = colorTo 
    ? interpolateColor(progress.value, [0, 1], [color, colorTo]) 
    : color;

  return {
    strokeDashoffset: dashOffset,
    stroke: strokeColor,
  };
});
```

### SVG 结构

```typescript
<Svg width={size} height={size} viewBox={`0 0 ${size} ${size}`}>
  <G transform={`rotate(-135 ${size / 2} ${size / 2})`}>
    {/* 背景轨道 */}
    <Circle
      cx={size / 2}
      cy={size / 2}
      r={radius}
      strokeWidth={strokeWidth}
      stroke="#1E293B"  // 深色背景
      fill="none"
      strokeDasharray={`${arcLength} ${circumference}`}
      strokeLinecap="round"
    />
    {/* 前景进度弧 */}
    <AnimatedCircle
      cx={size / 2}
      cy={size / 2}
      r={radius}
      strokeWidth={strokeWidth}
      stroke={color}
      fill="none"
      strokeDasharray={`${arcLength} ${circumference}`}
      strokeLinecap="round"
      animatedProps={animatedStroke}
    />
  </G>
  {/* 数值文本 */}
  <SvgText
    x={size / 2}
    y={size / 2 - 8}
    fill="#E2E8F0"
    fontSize={Math.round(size * 0.16)}
    fontFamily="Courier New"
    fontWeight="700"
    textAnchor="middle"
  >
    {displayValue}
  </SvgText>
  {/* 标签文本 */}
  <SvgText
    x={size / 2}
    y={size / 2 + 18}
    fill="#94A3B8"
    fontSize={Math.round(size * 0.085)}
    fontFamily="Courier New"
    textAnchor="middle"
    letterSpacing="0.6"
  >
    {label}
  </SvgText>
</Svg>
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/GaugeArc.tsx`

### 依赖文件
```typescript
import { useEffect, useMemo } from 'react';
import { StyleSheet, View } from 'react-native';
import Animated, { interpolateColor, useAnimatedProps, useSharedValue, withSpring } from 'react-native-reanimated';
import Svg, { Circle, G, Text as SvgText } from 'react-native-svg';
```

### 调用方文件
| 文件路径 | 用途 | 配置参数 |
|---------|-----|---------|
| `ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx` | 心率代理显示 | min=40, max=120, color=danger, colorTo=success |
| `ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx` | 呼吸频率显示 | min=0, max=30, color=accent |

### 测试文件
- **单元测试**: `ui/mobile/src/__tests__/components/GaugeArc.test.tsx`
  - 需要 mock `react-native-svg` 和 `react-native-reanimated`
  - 测试基本渲染、渐变效果、自定义尺寸

## 依赖与外部交互

### 核心依赖
- **react-native-reanimated**: 提供流畅的动画能力
  - `useSharedValue`: 创建动画值
  - `withSpring`: 弹簧动画
  - `useAnimatedProps`: 绑定动画属性到原生组件
  - `interpolateColor`: 颜色插值
  - `createAnimatedComponent`: 创建可动画的SVG组件

- **react-native-svg**: SVG 渲染
  - `Svg`: SVG 容器
  - `Circle`: 圆弧基础图形
  - `G`: 图形组（用于旋转）
  - `Text`: SVG 文本

### 数据流
```
poseStore (vital_signs/features)
  ↓
HeartRateGauge/BreathingGauge (derive value)
  ↓
GaugeArc (normalized + animation)
  ↓
SVG Rendering
```

## 风险、边界与改进建议

### 当前风险

1. **SVG 依赖较重**
   - 需要 `react-native-svg` 原生模块
   - 在某些平台上可能需要额外配置
   - 增加了包体积

2. **动画性能**
   - 使用 Reanimated 的 `useAnimatedProps` 在 SVG 上
   - 在低端设备上可能存在性能问题
   - 快速连续更新可能导致动画队列堆积

3. **数值边界处理**
   - `safeSpan` 处理除以零的情况，但返回 1 可能不符合预期
   - 非数值输入显示 '--' 但没有视觉警告

4. **可访问性缺失**
   - 没有无障碍属性
   - 屏幕阅读器无法读取当前值
   - 没有高对比度模式支持

### 边界情况

1. **极端尺寸**
   - size < 40 时文本可能重叠
   - size > 300 时线条可能显得过细

2. **数值范围**
   - value 远超 max 时显示 max 值但动画可能不自然
   - NaN/Infinity 值已处理（显示 '--'）

3. **颜色渐变**
   - colorTo 未提供时回退到单色
   - 无效颜色值可能导致渲染错误

### 改进建议

1. **性能优化**
```typescript
// 使用 React.memo 避免不必要的重渲染
export const GaugeArc = memo(({ value, ...props }: GaugeArcProps) => {
  // ...
});

// 添加 shouldComponentUpdate 或比较函数
```

2. **无障碍支持**
```typescript
<View 
  style={styles.wrapper}
  accessibilityRole="progressbar"
  accessibilityValue={{
    min: min,
    max: max,
    now: value,
  }}
  accessibilityLabel={`${label}: ${displayValue}`}
>
  <Svg ...>
</View>
```

3. **数值验证增强**
```typescript
const displayValue = useMemo(() => {
  if (!Number.isFinite(value)) {
    console.warn(`GaugeArc: Invalid value ${value}`);
    return '--';
  }
  // 添加数值范围警告
  if (value < min || value > max) {
    console.warn(`GaugeArc: Value ${value} out of range [${min}, ${max}]`);
  }
  return `${Math.max(min, Math.min(max, value)).toFixed(1)} ${unit}`;
}, [max, min, unit, value]);
```

4. **添加刻度标记**
```typescript
// 在弧形上添加刻度标记，增强可读性
const renderTicks = () => {
  const tickCount = 5;
  return Array.from({ length: tickCount }).map((_, i) => {
    const angle = -135 + (270 * i / (tickCount - 1));
    // 计算刻度位置并渲染
  });
};
```

5. **主题集成**
```typescript
// 使用主题颜色而非硬编码
import { useTheme } from '../hooks/useTheme';

const { colors } = useTheme();
// 使用 colors.surfaceAlt 替代硬编码 #1E293B
```

6. **动画配置可定制**
```typescript
type GaugeArcProps = {
  // ... 现有属性
  animationConfig?: SpringConfig;  // 允许自定义动画参数
};

// 默认配置
const defaultSpringConfig = {
  damping: 16,
  stiffness: 140,
  mass: 1,
};
```
