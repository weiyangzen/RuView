# OccupancyGrid.tsx 深度研究

## 场景与职责

**OccupancyGrid** 是 WiFi-DensePose 移动应用中的核心数据可视化组件，用于以热力图形式展示 20x20 网格的占用/信号强度数据。该组件在以下场景中使用：

1. **ZonesScreen** (`ui/mobile/src/screens/ZonesScreen/index.tsx`): 显示楼层平面图的占用热力图
2. **FloorPlanSvg** (`ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx`): 可能作为底层渲染组件

组件采用 20x20 网格布局，通过颜色渐变从蓝色（低强度）到红色（高强度）直观展示空间占用情况，并支持叠加人员位置标记。

## 功能点目的

### 1. 热力图可视化
- 20x20 网格（共400个单元格）展示空间数据
- 颜色映射：蓝色(低) → 绿色(中) → 黄色 → 红色(高)
- 实时更新支持平滑的颜色过渡动画

### 2. 人员位置标记
- 在网格上叠加显示检测到的人员位置
- 使用圆形标记，带边框增强可见性
- 自动限制最大显示数量（16个）

### 3. 平滑动画过渡
- 数值变化时500ms的颜色过渡动画
- 使用 Reanimated 的 `interpolateColor` 实现
- 避免突兀的视觉跳变

### 4. 数据归一化
- 自动将输入值限制在 [0, 1] 范围
- 处理 NaN 和无效值
- 支持不同长度的输入数组

## 具体技术实现

### 关键数据结构与类型

```typescript
// 坐标点
type Point = {
  x: number;
  y: number;
};

// 组件属性接口
type OccupancyGridProps = {
  values: number[];           // 网格值数组（长度通常为400）
  personPositions?: Point[];  // 人员位置数组
  size?: number;              // 组件尺寸（默认320）
  style?: StyleProp<ViewStyle>;
};

// 单元格属性（内部使用）
type CellProps = {
  index: number;
  size: number;
  progress: SharedValue<number>;
  previousColors: string[];
  nextColors: string[];
};

// 网格维度常量
const GRID_DIMENSION = 20;
const CELLS = GRID_DIMENSION * GRID_DIMENSION;  // 400
```

### 颜色映射算法

```typescript
const toColor = (value: number): string => {
  const clamped = Math.max(0, Math.min(1, value));
  let r: number;
  let g: number;
  let b: number;

  if (clamped < 0.5) {
    // 低值：蓝色 → 绿色
    const t = clamped * 2;  // 归一化到 [0, 1]
    r = Math.round(255 * 0);
    g = Math.round(255 * t);
    b = Math.round(255 * (1 - t));
  } else {
    // 高值：绿色 → 红色
    const t = (clamped - 0.5) * 2;  // 归一化到 [0, 1]
    r = Math.round(255 * t);
    g = Math.round(255 * (1 - t));
    b = 0;
  }

  return `rgb(${r}, ${g}, ${b})`;
};
```

### 数据归一化

```typescript
const normalizeValues = (values: number[]): number[] => {
  const normalized = new Array(CELLS).fill(0);
  for (let i = 0; i < CELLS; i += 1) {
    const value = values?.[i] ?? 0;
    normalized[i] = Number.isFinite(value) ? Math.max(0, Math.min(1, value)) : 0;
  }
  return normalized;
};
```

### 动画实现

```typescript
export const OccupancyGrid = ({
  values,
  personPositions = [],
  size = 320,
  style,
}: OccupancyGridProps) => {
  const normalizedValues = useMemo(() => normalizeValues(values), [values]);
  const previousColors = useRef<string[]>(normalizedValues.map(toColor));
  const nextColors = useRef<string[]>(normalizedValues.map(toColor));
  const progress = useSharedValue(1);

  useEffect(() => {
    const next = normalizeValues(values);
    previousColors.current = normalizedValues.map(toColor);  // 当前颜色作为起始
    nextColors.current = next.map(toColor);                  // 新颜色作为目标
    progress.value = 0;
    progress.value = withTiming(1, { duration: 500 });       // 500ms过渡
  }, [values, normalizedValues, progress]);

  // ...
};
```

### 单元格组件

```typescript
const Cell = ({ index, size, progress, previousColors, nextColors }: CellProps) => {
  const col = index % GRID_DIMENSION;           // 列索引
  const row = Math.floor(index / GRID_DIMENSION); // 行索引
  const cellSize = size / GRID_DIMENSION;       // 单元格尺寸
  const x = col * cellSize;
  const y = row * cellSize;

  // 颜色插值动画
  const animatedProps = useAnimatedProps(() => ({
    fill: interpolateColor(
      progress.value,
      [0, 1],
      [previousColors[index] ?? colors.surfaceAlt, nextColors[index] ?? colors.surfaceAlt],
    ),
  }));

  return (
    <AnimatedRect
      x={x}
      y={y}
      width={cellSize}
      height={cellSize}
      rx={1}  // 圆角
      animatedProps={animatedProps}
    />
  );
};
```

### 人员标记渲染

```typescript
const markers = useMemo(() => {
  const cellSize = size / GRID_DIMENSION;
  return personPositions.map(({ x, y }, idx) => {
    // 限制坐标在网格范围内
    const clampedX = Math.max(0, Math.min(GRID_DIMENSION - 1, Math.round(x)));
    const clampedY = Math.max(0, Math.min(GRID_DIMENSION - 1, Math.round(y)));
    
    // 计算像素坐标（单元格中心）
    const cx = (clampedX + 0.5) * cellSize;
    const cy = (clampedY + 0.5) * cellSize;
    const markerRadius = Math.max(3, cellSize * 0.25);
    
    return (
      <Circle
        key={`person-${idx}`}
        cx={cx}
        cy={cy}
        r={markerRadius}
        fill={colors.accent}
        stroke={colors.textPrimary}
        strokeWidth={1}
      />
    );
  });
}, [personPositions, size]);
```

## 关键代码路径与文件引用

### 组件定义
- **主文件**: `ui/mobile/src/components/OccupancyGrid.tsx`

### 依赖文件
```typescript
import { useEffect, useMemo, useRef } from 'react';
import { StyleProp, ViewStyle } from 'react-native';
import Animated, { interpolateColor, useAnimatedProps, useSharedValue, withTiming, type SharedValue } from 'react-native-reanimated';
import Svg, { Circle, G, Rect } from 'react-native-svg';
import { colors } from '../theme/colors';
```

### 调用方文件
| 文件路径 | 使用场景 | 数据来源 |
|---------|---------|---------|
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | 楼层占用热力图 | `useOccupancyGrid` hook |
| `ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx` | 可能的底层渲染 | - |

### 数据流
```
poseStore (signalField/classification)
  ↓
useOccupancyGrid (数据处理和归一化)
  ↓
OccupancyGrid (可视化和动画)
  ↓
SVG Rendering
```

### 测试文件
- **单元测试**: `ui/mobile/src/__tests__/components/OccupancyGrid.test.tsx`
  - 需要 mock `react-native-svg`
  - 测试空数据、完整数据、人员位置、边界值处理

## 依赖与外部交互

### 核心依赖
- **react-native-reanimated**: 提供颜色过渡动画
  - `useSharedValue`: 创建动画进度值
  - `withTiming`: 定时动画
  - `interpolateColor`: 颜色插值
  - `useAnimatedProps`: 绑定动画到SVG属性
  - `createAnimatedComponent`: 创建可动画的Rect

- **react-native-svg**: SVG 渲染
  - `Svg`: SVG 容器
  - `Rect`: 单元格矩形
  - `Circle`: 人员标记
  - `G`: 图形组

### 数据Hook
- **useOccupancyGrid** (`ui/mobile/src/screens/ZonesScreen/useOccupancyGrid.ts`)
  - 处理信号场数据归一化
  - 提取人员位置信息
  - 返回 `{ gridValues, personPositions }`

## 风险、边界与改进建议

### 当前风险

1. **性能问题**
   - 400个单元格同时渲染和动画
   - 在低端设备上可能存在卡顿
   - 频繁数据更新可能导致动画队列堆积

2. **内存使用**
   - 两个颜色数组（previousColors, nextColors）各400项
   - 每个单元格创建独立的动画属性
   - 长时间运行可能累积内存

3. **颜色映射局限**
   - 仅支持蓝→绿→红的简单渐变
   - 不支持色盲友好的配色方案
   - 颜色值硬编码，不支持主题定制

4. **可访问性缺失**
   - 没有无障碍属性
   - 屏幕阅读器无法描述热力图内容
   - 没有高对比度模式

### 边界情况

1. **数据长度不匹配**
   - 输入数组长度 < 400：剩余单元格填充0
   - 输入数组长度 > 400：超出部分被忽略
   - 已处理但可能导致数据丢失

2. **极端数值**
   - NaN/Infinity 被处理为0
   - 负值被限制为0
   - >1 的值被限制为1

3. **大量人员标记**
   - 人员位置数组未限制长度
   - 大量标记可能导致渲染性能下降
   - 标记重叠时视觉混乱

### 改进建议

1. **性能优化**
```typescript
// 使用 React.memo 避免不必要的重渲染
export const OccupancyGrid = memo((props: OccupancyGridProps) => {
  // ...
});

// 虚拟化：只渲染可见单元格
const visibleCells = useMemo(() => {
  // 根据滚动位置计算可见单元格索引
  return calculateVisibleCells(viewport, GRID_DIMENSION);
}, [viewport]);
```

2. **WebGL 渲染**
```typescript
// 对于大量单元格，考虑使用 WebGL 渲染
// 使用 react-native-webgl 或类似库
// 将热力图渲染为纹理，大幅提升性能
```

3. **可配置颜色映射**
```typescript
type ColorMap = 'default' | 'colorblind' | 'grayscale';

type OccupancyGridProps = {
  // ...
  colorMap?: ColorMap;
};

const colorMaps: Record<ColorMap, (value: number) => string> = {
  default: toColor,
  colorblind: toColorBlindFriendly,
  grayscale: toGrayscale,
};
```

4. **无障碍支持**
```typescript
<Svg
  accessibilityRole="image"
  accessibilityLabel={`占用热力图，检测到 ${personPositions.length} 人`}
>
```

5. **数据验证和警告**
```typescript
useEffect(() => {
  if (values.length !== CELLS) {
    console.warn(`OccupancyGrid: Expected ${CELLS} values, got ${values.length}`);
  }
}, [values]);
```

6. **交互增强**
```typescript
// 添加单元格点击事件
const handleCellPress = (index: number) => {
  const row = Math.floor(index / GRID_DIMENSION);
  const col = index % GRID_DIMENSION;
  onCellPress?.({ row, col, value: values[index] });
};

// 添加手势缩放/平移
import { PinchGestureHandler, PanGestureHandler } from 'react-native-gesture-handler';
```

7. **主题集成**
```typescript
const { colors } = useTheme();

// 使用主题色替代硬编码颜色
const toColor = (value: number): string => {
  // 使用 colors.heatLow, colors.heatMid, colors.heatHigh
};
```

8. **动画优化**
```typescript
// 批量动画而非单个单元格动画
const batchProgress = useSharedValue(0);

// 使用 worklet 在UI线程执行
const animatedProps = useAnimatedProps(() => {
  'worklet';
  // 动画逻辑
});
```
