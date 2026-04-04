# OccupancyGrid.test.tsx 深度研究文档

## 场景与职责

`OccupancyGrid.test.tsx` 是 `OccupancyGrid` 组件的单元测试文件，负责验证占用网格可视化组件的渲染能力和数据处理逻辑。该组件用于在移动应用中展示 20x20 的网格热力图，通常用于空间占用检测、人员定位等场景。

**被测组件定位**：`OccupancyGrid` 是一个基于 SVG 和 Reanimated 的热力图组件，展示 400 个网格单元的占用状态，支持人员位置标记。

## 功能点目的

测试覆盖以下核心功能点：

1. **空数据渲染**：验证空数组输入时组件不崩溃
2. **完整数据渲染**：验证 400 元素数组（20x20 网格）正常渲染
3. **人员位置标记**：验证人员坐标标记正确显示
4. **自定义尺寸**：验证 `size` 属性的响应式行为
5. **边界值处理**：验证超出 0-1 范围的输入值被正确截断

## 具体技术实现

### 测试框架与依赖

| 技术/库 | 用途 |
|---------|------|
| Jest | 测试运行器和断言框架 |
| @testing-library/react-native | React Native 组件测试工具 |
| react-native-svg Mock | 模拟 SVG 组件 |
| ThemeProvider | 主题上下文包装器 |

### SVG Mock 实现

```typescript
jest.mock('react-native-svg', () => {
  const { View } = require('react-native');
  return {
    __esModule: true,
    default: View,
    Svg: View, Circle: View, G: View, Text: View, Rect: View, Line: View, Path: View,
  };
});
```

### 测试用例详解

| 用例 | 输入 | 验证目标 |
|------|------|----------|
| renders without crashing with empty values | `values={[]}` | 空数组处理 |
| renders with a full 400-element values array | `new Array(400).fill(0.5)` | 完整网格渲染 |
| renders with person positions | `personPositions=[{x:5,y:5}, {x:15,y:10}]` | 人员标记 |
| renders with custom size | `size={200}` | 自定义尺寸 |
| handles values outside 0-1 range by clamping | `[-0.5, 0, 0.5, 1.5, NaN, 2, ...]` | 边界值截断 |

### 被测组件实现要点

**OccupancyGrid.tsx** (`ui/mobile/src/components/OccupancyGrid.tsx`):

#### 核心常量

```typescript
const GRID_DIMENSION = 20;  // 20x20 网格
const CELLS = GRID_DIMENSION * GRID_DIMENSION;  // 400 单元格
```

#### 颜色映射算法

```typescript
const toColor = (value: number): string => {
  const clamped = Math.max(0, Math.min(1, value));
  
  if (clamped < 0.5) {
    // 蓝色到绿色渐变 (0-0.5)
    const t = clamped * 2;
    return `rgb(0, ${255 * t}, ${255 * (1 - t)})`;
  } else {
    // 绿色到红色渐变 (0.5-1)
    const t = (clamped - 0.5) * 2;
    return `rgb(${255 * t}, ${255 * (1 - t)}, 0)`;
  }
};
```

#### 数值归一化

```typescript
const normalizeValues = (values: number[]) => {
  const normalized = new Array(CELLS).fill(0);
  for (let i = 0; i < CELLS; i++) {
    const value = values?.[i] ?? 0;
    normalized[i] = Number.isFinite(value) ? Math.max(0, Math.min(1, value)) : 0;
  }
  return normalized;
};
```

#### 动画系统

```typescript
// 使用 useRef 保存颜色状态，避免重渲染
const previousColors = useRef<string[]>(normalizedValues.map(toColor));
const nextColors = useRef<string[]>(normalizedValues.map(toColor));
const progress = useSharedValue(1);

// 500ms 颜色过渡动画
useEffect(() => {
  progress.value = 0;
  progress.value = withTiming(1, { duration: 500 });
}, [values]);
```

#### 人员位置标记

```typescript
const markers = useMemo(() => {
  return personPositions.map(({ x, y }, idx) => {
    const clampedX = Math.max(0, Math.min(GRID_DIMENSION - 1, Math.round(x)));
    const clampedY = Math.max(0, Math.min(GRID_DIMENSION - 1, Math.round(y)));
    const cx = (clampedX + 0.5) * cellSize;
    const cy = (clampedY + 0.5) * cellSize;
    const markerRadius = Math.max(3, cellSize * 0.25);
    
    return (
      <Circle
        key={`person-${idx}`}
        cx={cx} cy={cy} r={markerRadius}
        fill={colors.accent}
        stroke={colors.textPrimary}
        strokeWidth={1}
      />
    );
  });
}, [personPositions, size]);
```

## 关键代码路径与文件引用

### 测试文件
- **当前文件**: `ui/mobile/src/__tests__/components/OccupancyGrid.test.tsx`

### 被测组件
- **实现**: `ui/mobile/src/components/OccupancyGrid.tsx`

### 依赖组件
- **Cell 子组件**: 内部定义的动画单元格组件
- **颜色常量**: `ui/mobile/src/theme/colors.ts`

### 外部依赖
- **react-native-svg**: SVG 渲染
- **react-native-reanimated**: 动画系统

## 依赖与外部交互

### 依赖关系图

```
OccupancyGrid.test.tsx
├── @testing-library/react-native
├── react
├── react-native-svg (Mock)
├── @/components/OccupancyGrid
└── @/theme/ThemeContext

OccupancyGrid.tsx
├── react (useEffect, useMemo, useRef)
├── react-native (StyleProp, ViewStyle)
├── react-native-reanimated
│   ├── Animated
│   ├── interpolateColor
│   ├── useAnimatedProps
│   ├── useSharedValue
│   └── withTiming
├── react-native-svg (Svg, Circle, G, Rect)
└── @/theme/colors
```

### 颜色系统

```typescript
// 来自 colors.ts
{
  accent: '#32B8C6',      // 人员标记填充色
  textPrimary: '#E2E8F0', // 人员标记边框色
  surfaceAlt: '#1A2233',  // 默认单元格色
}
```

## 风险、边界与改进建议

### 当前风险

1. **性能风险**：400 个 AnimatedRect 组件同时动画可能导致低端设备卡顿
   - 建议：实现虚拟化或降低动画复杂度

2. **内存风险**：`useRef` 存储颜色数组，频繁更新可能导致内存增长
   - 建议：添加清理逻辑或限制历史状态

3. **Mock 限制**：SVG Mock 无法验证真实渲染效果
   - 建议：添加 E2E 测试验证视觉输出

### 边界情况分析

| 边界场景 | 组件处理 | 测试覆盖 |
|----------|----------|----------|
| values.length < 400 | 缺失值填充 0 | 部分覆盖（空数组） |
| values.length > 400 | 忽略超出部分 | 未测试 |
| NaN/Infinity | 替换为 0 | 已测试 |
| 负数坐标 | clamp 到 0 | 未测试 |
| 超大坐标 | clamp 到 19 | 未测试 |
| 大量人员标记 | 全部渲染 | 未测试性能 |

### 改进建议

1. **增强边界测试**
   ```typescript
   it('handles oversized values array', () => {
     const values = new Array(500).fill(0.5);
     const { toJSON } = renderWithTheme(<OccupancyGrid values={values} />);
     expect(toJSON()).not.toBeNull();
   });
   
   it('clamps person positions to grid bounds', () => {
     const positions = [{ x: -5, y: 25 }];  // 越界坐标
     const { toJSON } = renderWithTheme(
       <OccupancyGrid values={new Array(400).fill(0)} personPositions={positions} />
     );
     expect(toJSON()).not.toBeNull();
   });
   ```

2. **性能优化测试**
   ```typescript
   it('renders efficiently with many updates', async () => {
     // 测试快速数据更新时的渲染性能
   });
   ```

3. **无障碍支持**
   ```typescript
   it('provides accessibility information', () => {
     // 验证屏幕阅读器可读取网格状态
   });
   ```

4. **颜色对比度验证**
   - 验证热力图颜色在深色背景下的可读性
   - 确保人员标记与背景有足够对比度

5. **交互测试**
   ```typescript
   it('responds to touch events on cells', () => {
     // 如果支持交互，测试点击/触摸行为
   });
   ```

### 潜在问题

1. **硬编码网格尺寸**：20x20 网格无法动态调整
2. **固定动画时长**：500ms 可能不适合所有场景
3. **无错误边界**：非法输入可能导致异常
4. **无加载状态**：大数据集初始化时无反馈

### 架构建议

考虑将 `OccupancyGrid` 拆分为：
- `GridCell`: 单个单元格组件
- `PersonMarker`: 人员标记组件
- `ColorScale`: 颜色映射工具

以提升可测试性和可复用性。
