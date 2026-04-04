# SparklineChart.test.tsx 深度研究文档

## 场景与职责

`SparklineChart.test.tsx` 是 `SparklineChart` 组件的单元测试文件，负责验证迷你折线图组件的渲染能力和数据处理逻辑。该组件用于在移动应用中展示时间序列数据的简化趋势图（sparkline）。

**被测组件定位**：`SparklineChart` 是一个轻量级的趋势图组件，用于在有限空间内展示数据变化趋势。

## 功能点目的

测试覆盖以下核心功能点：

1. **基础数据渲染**：验证正常数据点数组的渲染
2. **空数据处理**：验证空数组输入时组件不崩溃
3. **单数据点处理**：验证单个数据点的渲染
4. **自定义颜色**：验证颜色属性正常工作
5. **自定义高度**：验证高度属性响应式行为
6. **无障碍支持**：验证图像角色声明
7. **相同值处理**：验证所有值相同时的渲染

## 具体技术实现

### 测试框架与依赖

| 技术/库 | 用途 |
|---------|------|
| Jest | 测试运行器和断言框架 |
| @testing-library/react-native | React Native 组件测试工具 |
| ThemeProvider | 主题上下文包装器 |

### 测试用例详解

| 用例 | 输入 | 验证目标 |
|------|------|----------|
| renders without crashing with data points | `data=[-50, -45, -48, -42, -47]` | 基础渲染 |
| renders with empty data array | `data=[]` | 空数组处理 |
| renders with single data point | `data=[42]` | 单点处理 |
| renders with custom color | `color="#FF0000"` | 自定义颜色 |
| renders with custom height | `height={100}` | 自定义高度 |
| has an image accessibility role | `accessibilityRole="image"` | 无障碍支持 |
| renders with all identical values | `data=[5, 5, 5, 5, 5]` | 相同值处理 |

### 被测组件实现要点

**SparklineChart.tsx** (`ui/mobile/src/components/SparklineChart.tsx`):

#### 核心算法

```typescript
const defaultHeight = 72;

export const SparklineChart = ({
  data,
  color = colors.accent,
  height = defaultHeight,
  style,
}: SparklineChartProps) => {
  // 空数据保护
  const normalizedData = data.length > 0 ? data : [0];

  // 数据映射为坐标点
  const chartData = useMemo(
    () => normalizedData.map((value, index) => ({ x: index, y: value })),
    [normalizedData]
  );

  // Y 轴范围计算
  const yValues = normalizedData.map((value) => Number(value) || 0);
  const yMin = Math.min(...yValues);
  const yMax = Math.max(...yValues);
  const yPadding = yMax - yMin === 0 ? 1 : (yMax - yMin) * 0.2;
```

#### 组件结构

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
        opacity: 0.2,
        backgroundColor: 'transparent',
      }}
    >
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
        {chartData.map((point) => (
          <View
            key={point.x}
            style={{
              position: 'absolute',
              left: `${(point.x / Math.max(normalizedData.length - 1, 1)) * 100}%`,
            }}
          />
        ))}
      </View>
    </View>
  </View>
);
```

## 关键代码路径与文件引用

### 测试文件
- **当前文件**: `ui/mobile/src/__tests__/components/SparklineChart.test.tsx`

### 被测组件
- **实现**: `ui/mobile/src/components/SparklineChart.tsx`

### 依赖常量
- **colors**: `ui/mobile/src/theme/colors.ts`

## 依赖与外部交互

### 依赖关系图

```
SparklineChart.test.tsx
├── @testing-library/react-native (render)
├── react
├── @/components/SparklineChart
└── @/theme/ThemeContext

SparklineChart.tsx
├── react (useMemo)
├── react-native (View, ViewStyle)
└── @/theme/colors

colors.ts
└── accent: '#32B8C6' (默认颜色)
```

### 数据结构

```typescript
type SparklineChartProps = {
  data: number[];           // 数据点数组
  color?: string;           // 线条/边框颜色
  height?: number;          // 图表高度
  style?: ViewStyle;        // 容器样式
};
```

## 风险、边界与改进建议

### 当前风险

1. **实现不完整**：当前实现仅渲染占位容器，未实际绘制折线
   - 数据点映射为空的 `View` 组件
   - 无实际的 SVG 路径或线条绘制
   - 组件功能与命名不符

2. **无障碍支持不足**：
   - 仅声明 `accessibilityRole="image"`
   - 无 `accessibilityLabel` 描述图表内容
   - 屏幕阅读器用户无法感知数据

3. **数值处理风险**：
   - `Number(value) || 0` 可能产生意外结果
   - `Infinity`、`-Infinity` 未处理

### 边界情况分析

| 边界场景 | 组件处理 | 测试覆盖 |
|----------|----------|----------|
| data = [] | 替换为 [0] | 已测试 |
| data = [x] | 避免除零 (max(..., 1)) | 已测试 |
| 所有值相同 | yPadding = 1 | 已测试 |
| data 包含 NaN | 转为 0 | 未测试 |
| data 包含 Infinity | Infinity 传播 | 未测试 |
| 超大数组 | 未优化 | 未测试 |

### 改进建议

1. **完成组件实现**
   ```typescript
   // 建议：使用 react-native-svg 实现真实折线
   import Svg, { Path, Polyline } from 'react-native-svg';
   
   const points = chartData.map((p, i) => {
     const x = (i / (chartData.length - 1)) * width;
     const y = height - ((p.y - yMin + yPadding) / (yRange + 2 * yPadding)) * height;
     return `${x},${y}`;
   }).join(' ');
   
   return (
     <Svg width={width} height={height}>
       <Polyline points={points} fill="none" stroke={color} strokeWidth={2} />
     </Svg>
   );
   ```

2. **增强无障碍支持**
   ```typescript
   it('provides descriptive accessibility label', () => {
     const { getByRole } = renderWithTheme(
       <SparklineChart data={[1, 2, 3]} accessibilityLabel="Temperature trend" />
     );
     expect(getByRole('image')).toHaveProp('accessibilityLabel', 'Temperature trend');
   });
   ```

3. **增强边界测试**
   ```typescript
   it('handles NaN in data array', () => {
     const { toJSON } = renderWithTheme(
       <SparklineChart data={[1, NaN, 3]} />
     );
     expect(toJSON()).not.toBeNull();
   });
   
   it('handles Infinity in data array', () => {
     const { toJSON } = renderWithTheme(
       <SparklineChart data={[1, Infinity, 3]} />
     );
     expect(toJSON()).not.toBeNull();
   });
   ```

4. **添加交互功能**
   ```typescript
   type SparklineChartProps = {
     // ... existing props
     onPointPress?: (index: number, value: number) => void;
     selectedIndex?: number;
   };
   ```

5. **性能优化**
   - 大数据集时使用数据抽样
   - 使用 `React.memo` 避免不必要重渲染
   - 添加 `useMemo` 缓存路径计算

### 潜在问题

1. **功能缺失**：当前实现仅为占位符，无实际图表功能
2. **无动画支持**：数据变化时无过渡动画
3. **无网格/坐标轴**：无法读取具体数值
4. **无工具提示**：无法查看具体数据点值
5. **响应式宽度**：使用 `width: '100%'` 但未监听布局变化

### 重构建议

考虑以下架构改进：

```typescript
// 分离数据处理和渲染逻辑
const useSparklineData = (data: number[]) => {
  // 数据归一化、抽样、统计计算
};

const SparklinePath = ({ points, color }: PathProps) => {
  // SVG 路径渲染
};

const SparklineChart = (props: SparklineChartProps) => {
  const { normalizedPoints, stats } = useSparklineData(props.data);
  return (
    <View>
      <SparklinePath points={normalizedPoints} color={props.color} />
      {/* 可选：坐标轴、网格、工具提示 */}
    </View>
  );
};
```

### 与相关组件对比

| 组件 | 复杂度 | 动画 | 用途 |
|------|--------|------|------|
| SparklineChart | 低（当前） | 无 | 占位符 |
| GaugeArc | 高 | 有 | 仪表盘 |
| SignalBar | 中 | 有 | 进度条 |
| OccupancyGrid | 高 | 有 | 热力图 |

建议 `SparklineChart` 参考 `GaugeArc` 的实现方式，使用 `react-native-svg` 完成真实渲染。
