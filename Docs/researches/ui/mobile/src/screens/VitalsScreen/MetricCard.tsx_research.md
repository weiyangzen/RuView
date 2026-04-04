# MetricCard.tsx 深度研究文档

## 场景与职责

**MetricCard** 是 RuView 移动应用生命体征监测模块中的通用指标卡片组件，用于展示各类数值型指标（如方差、频带功率、谱熵等）。该组件在 VitalsScreen 中被多次复用，提供统一的数值展示和可选的趋势图表功能。

### 核心职责
1. 接收并格式化数值数据，自动处理无效值（显示 "--"）
2. 根据数值大小智能选择小数位数（自适应精度）
3. 使用 Reanimated 实现数值变化的平滑弹簧动画
4. 可选集成 SparklineChart 展示历史趋势
5. 提供可配置的颜色主题和标签

---

## 功能点目的

### 1. 数值格式化与显示
- **目的**：统一各类指标的显示格式，提升可读性
- **策略**：
  - 无效值显示 "--"
  - 大数值（≥100）显示整数
  - 中等数值（10-100）显示 2 位小数
  - 小数值（<10）显示 3 位小数

### 2. 数值变化动画
- **目的**：提供流畅的视觉反馈，减少数值跳变带来的突兀感
- **实现**：使用 Reanimated 的 `withSpring` 实现弹簧动画
- **参数**：阻尼 18，刚度 160，质量 1

### 3. 趋势图表集成
- **目的**：展示指标的历史变化趋势
- **实现**：可选渲染 SparklineChart 组件
- **场景**：方差、RSSI 等需要观察变化的指标

### 4. 可配置样式
- **目的**：支持不同指标使用不同颜色主题
- **配置**：标签、单位、颜色、sparkline 数据均可定制

---

## 具体技术实现

### 关键数据结构

```typescript
interface MetricCardProps {
  label: string;           // 指标名称（如 "Variance"）
  value: number | string;  // 当前值
  unit?: string;          // 单位（可选）
  color?: string;         // 主题颜色（默认 colors.accent）
  sparklineData?: number[]; // 历史数据（可选）
}
```

### 核心算法流程

#### 1. 数值格式化函数 `formatMetricValue`

```typescript
const formatMetricValue = (value: number, unit?: string) => {
  // 无效值处理
  if (!Number.isFinite(value)) {
    return '--';
  }
  
  // 自适应小数位数
  const decimals = Math.abs(value) >= 100 ? 0    // 大数：整数
    : Math.abs(value) >= 10 ? 2                   // 中数：2位小数
    : 3;                                          // 小数：3位小数
  
  const text = value.toFixed(decimals);
  return unit ? `${text} ${unit}` : text;
};
```

**设计原理**：
- **大数值（≥100）**：如 RSSI（-50 到 -30），整数足够精确
- **中等数值（10-100）**：如方差，2 位小数平衡精度和可读性
- **小数值（<10）**：如频带功率，需要 3 位小数展示细微变化

#### 2. 动画系统架构

```typescript
// 共享动画值
const valueAnimation = useSharedValue(numericValue ?? 0);

// 数值变化时触发动画
useEffect(() => {
  if (numericValue === null) {
    setDisplayValue(String(value ?? '--'));
    return;
  }
  
  valueAnimation.value = withSpring(finalValue, {
    damping: 18,      // 阻尼系数：控制振荡衰减
    stiffness: 160,   // 刚度：控制弹簧强度
    mass: 1,          // 质量：影响惯性
  });
}, [finalValue, numericValue, value, valueAnimation]);

// 监听动画值变化，更新显示
useAnimatedReaction(
  () => valueAnimation.value,
  (current) => {
    runOnJS(setDisplayValue)(formatMetricValue(current, unit));
  },
  [unit]
);
```

**技术要点**：
- `useSharedValue`：创建可在 UI 线程和 JS 线程共享的值
- `withSpring`：创建弹簧物理动画
- `useAnimatedReaction`：在动画值变化时执行副作用
- `runOnJS`：确保状态更新在 JS 线程执行

#### 3. 弹簧动画参数调优

```typescript
{
  damping: 18,     // 较高阻尼 → 快速稳定，较少振荡
  stiffness: 160,  // 较高刚度 → 快速响应
  mass: 1,         // 标准质量
}
```

**效果**：
- 响应迅速但不过于敏感
- 轻微过冲后快速稳定
- 适合数值指标的平滑过渡

### 组件渲染结构

```tsx
<View style={[styles.card, dynamicStyles]} accessibilityRole="summary">
  {/* 标签 */}
  <ThemedText preset="labelMd" style={styles.label}>
    {label}
  </ThemedText>
  
  {/* 数值（动画更新） */}
  <ThemedText preset="displayMd" style={styles.value}>
    {displayValue}
  </ThemedText>
  
  {/* 可选的趋势图 */}
  {sparklineData && sparklineData.length > 0 && (
    <View style={styles.sparklineWrap}>
      <SparklineChart data={sparklineData} color={color} height={56} />
    </View>
  )}
</View>
```

---

## 关键代码路径与文件引用

### 组件文件结构

```
ui/mobile/src/screens/VitalsScreen/
├── MetricCard.tsx          # 本文件（指标卡片）
├── BreathingGauge.tsx      # 呼吸仪表盘
├── HeartRateGauge.tsx      # 心率仪表盘
└── index.tsx               # VitalsScreen 主屏幕（使用 MetricCard）
```

### 依赖关系图

```
MetricCard.tsx
├── React (useEffect, useMemo, useState)
├── react-native (StyleSheet, View)
├── react-native-reanimated
│   ├── runOnJS
│   ├── useAnimatedReaction
│   ├── useSharedValue
│   └── withSpring
├── @/components/SparklineChart  # 趋势图表
├── @/components/ThemedText      # 主题文本
└── @/theme/colors               # 主题颜色
```

### 外部依赖详解

| 依赖 | 路径 | 用途 |
|------|------|------|
| SparklineChart | `src/components/SparklineChart.tsx` | 渲染历史趋势图 |
| ThemedText | `src/components/ThemedText.tsx` | 统一文本样式 |
| colors | `src/theme/colors.ts` | 主题颜色系统 |

### 在 VitalsScreen 中的使用

```typescript
// VitalsScreen/index.tsx
<MetricCard label="Variance" value={features?.variance ?? 0} unit="" sparklineData={rssiHistory} color={colors.accent} />
<MetricCard label="Motion Band" value={features?.motion_band_power ?? 0} unit="" color={colors.success} />
<MetricCard label="Breath Band" value={features?.breathing_band_power ?? 0} unit="" color={colors.warn} />
<MetricCard label="Spectral Entropy" value={features?.spectral_entropy ?? 0} unit="" color={colors.connected} />
```

---

## 依赖与外部交互

### Reanimated 依赖

该组件重度依赖 `react-native-reanimated` v3+：

```typescript
import {
  runOnJS,
  useAnimatedReaction,
  useSharedValue,
  withSpring,
} from 'react-native-reanimated';
```

**版本要求**：
- 需要 Reanimated 3.x 以支持 `useAnimatedReaction` 等 API
- 需要正确的 Babel 插件配置
- 需要 Native 代码链接

### SparklineChart 接口

```typescript
interface SparklineChartProps {
  data: number[];        // 历史数据点
  color?: string;        // 线条颜色
  height?: number;       // 图表高度（默认 72）
  style?: ViewStyle;     // 额外样式
}
```

**注意**：当前 SparklineChart 实现较为简单，仅渲染占位容器，实际图表功能可能待完善。

---

## 风险、边界与改进建议

### 已知风险

#### 1. 动画性能问题
- **风险**：高频数据更新可能导致动画队列堆积
- **场景**：当数据以高频率（如 30Hz）更新时，弹簧动画可能跟不上
- **影响**：UI 线程负载增加，可能导致卡顿

#### 2. 字符串/数字混合处理
- **风险**：`value: number | string` 类型允许传入字符串，但动画系统只处理数字
- **场景**：传入非数字字符串时，动画系统行为未定义
- **当前处理**：`numericValue = typeof value === 'number' ? value : null`

#### 3. SparklineChart 功能不完整
- **风险**：当前 SparklineChart 仅渲染空容器，无实际图表
- **影响**：用户可能期望看到趋势图但实际无内容

#### 4. 内存泄漏风险
- **风险**：`useAnimatedReaction` 未显式清理
- **分析**：Reanimated 3 自动管理清理，但复杂场景下可能有问题

### 边界情况

| 场景 | 输入 | 行为 |
|------|------|------|
| NaN | value=NaN | 显示 "--"，无动画 |
| Infinity | value=Infinity | 显示 "--"，无动画 |
| 字符串 | value="error" | 显示 "error"，无动画 |
| 空 sparkline | sparklineData=[] | 不渲染图表区域 |
| 负数 | value=-123.456 | 显示 "-123.46" |
| 极大值 | value=1e10 | 显示 "10000000000" |

### 改进建议

#### 1. 动画节流/防抖
```typescript
// 建议：使用节流控制动画触发频率
const useThrottledValue = (value: number, throttleMs: number = 100) => {
  const [throttled, setThrottled] = useState(value);
  
  useEffect(() => {
    const timer = setTimeout(() => setThrottled(value), throttleMs);
    return () => clearTimeout(timer);
  }, [value, throttleMs]);
  
  return throttled;
};
```

#### 2. 更严格的类型检查
```typescript
// 建议：分离数字和字符串的处理逻辑
type MetricCardProps = 
  | { label: string; value: number; unit?: string; /* ... */ }
  | { label: string; value: string; unit?: never; animated?: false; /* ... */ };
```

#### 3. 完成 SparklineChart 实现
```typescript
// 建议：使用 react-native-svg 实现真正的迷你图
import Svg, { Polyline } from 'react-native-svg';

const SparklineChart = ({ data, color, height }: SparklineChartProps) => {
  const points = useMemo(() => {
    // 计算 SVG 路径点...
  }, [data]);
  
  return (
    <Svg height={height} width="100%">
      <Polyline points={points} fill="none" stroke={color} strokeWidth={2} />
    </Svg>
  );
};
```

#### 4. 添加数值变化指示
```typescript
// 建议：显示上升/下降箭头
const TrendArrow = ({ current, previous }: { current: number; previous: number }) => {
  if (previous === 0) return null;
  const change = ((current - previous) / previous) * 100;
  return (
    <ThemedText style={{ color: change > 0 ? colors.success : colors.danger }}>
      {change > 0 ? '↑' : '↓'} {Math.abs(change).toFixed(1)}%
    </ThemedText>
  );
};
```

#### 5. 可配置动画参数
```typescript
// 建议：允许父组件自定义动画行为
interface MetricCardProps {
  // ... existing props
  animationConfig?: {
    damping?: number;
    stiffness?: number;
    mass?: number;
    enabled?: boolean;
  };
}
```

#### 6. 无障碍改进
```typescript
// 建议：增强屏幕阅读器支持
<View 
  accessibilityRole="summary"
  accessibilityLabel={`${label}: ${displayValue}`}
  accessibilityLiveRegion="polite"
>
```

### 单元测试建议

```typescript
describe('formatMetricValue', () => {
  it('should format large numbers with 0 decimals', () => {
    expect(formatMetricValue(123.456)).toBe('123');
  });

  it('should format medium numbers with 2 decimals', () => {
    expect(formatMetricValue(50.1234)).toBe('50.12');
  });

  it('should format small numbers with 3 decimals', () => {
    expect(formatMetricValue(5.12345)).toBe('5.123');
  });

  it('should handle invalid values', () => {
    expect(formatMetricValue(NaN)).toBe('--');
    expect(formatMetricValue(Infinity)).toBe('--');
  });

  it('should append unit when provided', () => {
    expect(formatMetricValue(100, 'dBm')).toBe('100 dBm');
  });
});
```

### 相关文件引用

- **父组件**：`ui/mobile/src/screens/VitalsScreen/index.tsx` - 使用 MetricCard
- **趋势图表**：`ui/mobile/src/components/SparklineChart.tsx` - 待完善的图表组件
- **主题文本**：`ui/mobile/src/components/ThemedText.tsx` - 文本样式封装
- **主题系统**：`ui/mobile/src/theme/colors.ts` - 颜色定义
- **类型定义**：`ui/mobile/src/types/sensing.ts` - `FeatureSet` 数据结构
