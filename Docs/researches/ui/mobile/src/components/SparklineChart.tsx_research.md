# SparklineChart.tsx 深度研究

## 场景与职责

**SparklineChart** 是 WiFi-DensePose 移动应用中的迷你折线图组件，用于在有限空间内展示数据趋势。该组件在以下场景中使用：

1. **VitalsScreen** (`ui/mobile/src/screens/VitalsScreen/index.tsx`): 显示 RSSI 历史趋势
2. **MetricCard** (`ui/mobile/src/screens/VitalsScreen/MetricCard.tsx`): 作为卡片内的趋势指示

组件采用极简设计，仅展示数据点位置（不绘制连线），适合在空间受限的UI元素中快速传达趋势信息。

## 功能点目的

### 1. 趋势快速可视化
- 在紧凑空间内展示数据序列的趋势
- 不显示坐标轴、网格线等冗余元素
- 专注于数据形态的快速识别

### 2. 自适应布局
- 自动适应容器宽度
- 可配置高度（默认72px）
- 数据点沿宽度均匀分布

### 3. 空数据处理
- 空数组时显示默认值 [0]
- 单数据点也能正常渲染
- 防止组件崩溃

### 4. 无障碍支持
- 设置 `accessibilityRole="image"`
- 支持屏幕阅读器识别为图像

## 具体技术实现

### 关键数据结构与类型

```typescript
// 组件属性接口
type SparklineChartProps = {
  data: number[];           // 数据点数组
  color?: string;           // 边框颜色（默认 colors.accent）
  height?: number;          // 高度（默认72）
  style?: ViewStyle;        // 额外样式
};

// 内部数据点结构
interface ChartPoint {
  x: number;  // 索引
  y: number;  // 值
}
```

### 数据处理

```typescript
export const SparklineChart = ({
  data,
  color = colors.accent,
  height = defaultHeight,
  style,
}: SparklineChartProps) => {
  // 确保至少有一个数据点
  const normalizedData = data.length > 0 ? data : [0];

  // 转换为内部格式
  const chartData = useMemo(
    () =>
      normalizedData.map((value, index) => ({
        x: index,
        y: value,
      })),
    [normalizedData],
  );

  // 计算Y轴范围
  const yValues = normalizedData.map((value) => Number(value) || 0);
  const yMin = Math.min(...yValues);
  const yMax = Math.max(...yValues);
  const yPadding = yMax - yMin === 0 ? 1 : (yMax - yMin) * 0.2;  // 20% 内边距

  // ...
};
```

### 渲染实现

```typescript
return (
  <View style={style}>
    <View
      accessibilityRole="image"
      style={{
        height,
        width: '100%',
        borderRadius: 4,
        borderWidth: 1,
        borderColor: color,
        opacity: 0.2,  // 极低透明度
        backgroundColor: 'transparent',
      }}
    >
      <View
        style={{
          flex: 1,
          justifyContent: 'center',
          alignItems: 'center',
        }}
      >
        {chartData.map((point) => (
          <View 
            key={point.x} 
            style={{ 
              position: 'absolute', 
              left: `${(point.x / Math.max(normalizedData.length - 1, 1)) * 100}%` 
            }} 
          />
        ))}
      </View>
    </View>
  </View>
);
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/SparklineChart.tsx`

### 依赖文件
```typescript
import { useMemo } from 'react';
import { View, ViewStyle } from 'react-native';
import { colors } from '../theme/colors';
```

### 调用方文件
| 文件路径 | 使用场景 | 数据类型 |
|---------|---------|---------|
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | RSSI 历史趋势 | number[] (RSSI值) |
| `ui/mobile/src/screens/VitalsScreen/MetricCard.tsx` | 指标趋势 | number[] |

### 使用示例
```typescript
// VitalsScreen.tsx
<View style={styles.section}>
  <ThemedText preset="labelLg" color="textSecondary">
    RSSI HISTORY
  </ThemedText>
  <SparklineChart 
    data={rssiHistory.length > 0 ? rssiHistory : [0]} 
    color={colors.accent} 
  />
</View>

// MetricCard.tsx
{sparklineData && sparklineData.length > 0 && (
  <View style={styles.sparklineWrap}>
    <SparklineChart data={sparklineData} color={color} height={56} />
  </View>
)}
```

### 测试文件
- **单元测试**: `ui/mobile/src/__tests__/components/SparklineChart.test.tsx`
  - 测试数据点渲染
  - 测试空数组处理
  - 测试单数据点
  - 测试自定义颜色和高度
  - 测试无障碍角色

## 依赖与外部交互

### 核心依赖
- **React**: `useMemo` 用于数据转换缓存
- **React Native**: `View` 用于布局
- **主题系统**: `colors.accent` 默认强调色

### 数据流
```
poseStore (rssiHistory/features)
  ↓
VitalsScreen/MetricCard (提取数据)
  ↓
SparklineChart (数据归一化和渲染)
  ↓
View Rendering (数据点定位)
```

### 数据点定位算法
```typescript
// X轴定位：按索引均匀分布
left: `${(point.x / Math.max(normalizedData.length - 1, 1)) * 100}%`

// 示例：10个数据点
// 索引0: 0%
// 索引5: 55.5%
// 索引9: 100%
```

## 风险、边界与改进建议

### 当前风险

1. **功能不完整**
   - 当前仅渲染空的定位点，不显示实际图形
   - 没有绘制折线、面积填充或数据点标记
   - 透明度仅0.2，几乎不可见

2. **性能问题**
   - 每个数据点创建一个 `View` 组件
   - 大量数据点时可能影响性能
   - 使用百分比定位可能导致布局计算

3. **可访问性不足**
   - 虽然设置了 `accessibilityRole="image"`
   - 但没有 `accessibilityLabel` 描述内容
   - 屏幕阅读器用户无法获取数据信息

4. **Y轴范围处理**
   - 计算了 yMin/yMax/yPadding 但未使用
   - 数据点没有根据值进行垂直定位
   - 所有点都在同一水平线上

### 边界情况

1. **空数据**
   - 空数组时显示默认值 [0]
   - 渲染单个空定位点

2. **单数据点**
   - 分母使用 `Math.max(normalizedData.length - 1, 1)` 防止除以零
   - 单点定位在 0% 位置

3. **大量数据**
   - 未限制数据点数量
   - 数百个数据点可能创建大量 View 组件

4. **无效数据**
   - `Number(value) || 0` 处理非数值
   - 但 `NaN` 会被当作 0 处理

### 改进建议

1. **实现实际绘图**
```typescript
// 使用 SVG 绘制折线
import Svg, { Polyline, Circle } from 'react-native-svg';

const SparklineChart = ({ data, color, height }: SparklineChartProps) => {
  // ...
  
  // 计算坐标点
  const points = chartData.map((point, index) => {
    const x = (index / (chartData.length - 1)) * width;
    const y = height - ((point.y - yMin) / (yMax - yMin)) * height;
    return `${x},${y}`;
  }).join(' ');

  return (
    <Svg width={width} height={height}>
      <Polyline
        points={points}
        fill="none"
        stroke={color}
        strokeWidth={2}
      />
    </Svg>
  );
};
```

2. **添加面积填充**
```typescript
// 创建闭合路径用于面积填充
const areaPoints = `${points} ${width},${height} 0,${height}`;

<Path
  d={`M ${areaPoints} Z`}
  fill={color}
  fillOpacity={0.2}
  stroke="none"
/>
```

3. **数据点标记**
```typescript
// 在关键数据点（最高、最低、最新）显示标记
{chartData.map((point, index) => (
  <Circle
    key={index}
    cx={x}
    cy={y}
    r={isSignificant(point) ? 4 : 0}
    fill={color}
  />
))}
```

4. **性能优化**
```typescript
// 数据降采样
const downsample = (data: number[], maxPoints: number): number[] => {
  if (data.length <= maxPoints) return data;
  const step = Math.ceil(data.length / maxPoints);
  return data.filter((_, i) => i % step === 0);
};

// 使用 Canvas 替代大量 View
import { Canvas, Path as SkiaPath } from '@shopify/react-native-skia';
```

5. **无障碍增强**
```typescript
<View
  accessibilityRole="image"
  accessibilityLabel={`趋势图，共 ${data.length} 个数据点，范围 ${yMin} 到 ${yMax}`}
  accessibilityHint="数据趋势可视化"
>
```

6. **交互功能**
```typescript
// 添加触摸显示具体数值
import { Gesture, GestureDetector } from 'react-native-gesture-handler';

const panGesture = Gesture.Pan()
  .onUpdate((event) => {
    const index = Math.floor((event.x / width) * data.length);
    const value = data[index];
    // 显示 tooltip
  });
```

7. **动画效果**
```typescript
// 使用 Reanimated 实现绘制动画
import Animated, { useAnimatedProps, withTiming } from 'react-native-reanimated';

const progress = useSharedValue(0);

useEffect(() => {
  progress.value = withTiming(1, { duration: 500 });
}, []);

const animatedProps = useAnimatedProps(() => ({
  strokeDashoffset: totalLength * (1 - progress.value),
}));
```

8. **主题集成**
```typescript
const { colors, isDark } = useTheme();

// 根据主题自动调整
const chartColor = color || colors.accent;
const backgroundColor = isDark ? colors.surface : colors.surfaceAlt;
```

9. **更多配置选项**
```typescript
type SparklineChartProps = {
  // ...
  showArea?: boolean;        // 是否显示面积填充
  showDots?: boolean;        // 是否显示数据点
  curve?: 'linear' | 'smooth';  // 曲线类型
  maxPoints?: number;        // 最大数据点数（自动降采样）
  onPointPress?: (index: number, value: number) => void;  // 点击回调
};
```
