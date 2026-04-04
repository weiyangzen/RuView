# ZonesScreen 深度研究文档

> 研究范围：`ui/mobile/src/screens/ZonesScreen` 及其上下文依赖  
> 执行器：kimi (k2p5)  
> 生成时间：2026-04-05

---

## 1. 场景与职责

### 1.1 功能定位

ZonesScreen 是 RuView 移动应用的核心功能模块之一，属于底部导航栏的 **"Zones"** 标签页（图标：`grid`）。该屏幕负责可视化展示 WiFi CSI（Channel State Information）信号处理后的**空间占用热力图（Occupancy Heatmap）**，实时呈现检测区域内的人员分布与活动强度。

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| **实时监控** | 通过 20×20 网格展示空间占用情况，颜色从蓝色（Quiet）渐变到红色（Active）表示活动强度 |
| **人员定位** | 在网格上标记检测到的人员位置（圆形标记） |
| **设备定位** | 显示 WiFi 路由器/传感器的物理位置（菱形标记） |
| **离线模拟** | 当 WebSocket 连接断开时，自动切换到模拟数据模式 |

### 1.3 架构角色

```
App.tsx
  └── RootNavigator
        └── MainTabs (BottomTabNavigator)
              └── ZonesScreen (Lazy Loaded)
                    ├── FloorPlanSvg (热力图渲染)
                    ├── ZoneLegend (图例)
                    └── useOccupancyGrid (数据转换)
```

---

## 2. 功能点目的

### 2.1 核心功能拆解

| 功能模块 | 源文件 | 目的 |
|----------|--------|------|
| **ZonesScreen** | `index.tsx` | 屏幕容器，整合子组件，管理布局与状态订阅 |
| **FloorPlanSvg** | `FloorPlanSvg.tsx` | 使用 SVG + Reanimated 渲染可交互的热力图网格，支持手势平移 |
| **ZoneLegend** | `ZoneLegend.tsx` | 显示颜色图例（Quiet → Low → Medium → High → Active）|
| **useOccupancyGrid** | `useOccupancyGrid.ts` | 将原始信号场数据转换为网格数值和人员坐标 |

### 2.2 数据流

```
Rust Sensing Server (WebSocket)
         │
         ▼
    ws.service.ts ──► poseStore (Zustand)
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   connectionStatus    signalField      classification
         │                 │                 │
         ▼                 ▼                 ▼
  ConnectionBanner    useOccupancyGrid    personPositions
                            │
                            ▼
                    ┌───────────────┐
                    │  gridValues   │──► FloorPlanSvg (热力图)
                    │  (400 cells)  │
                    └───────────────┘
```

### 2.3 颜色映射语义

| 数值范围 | 颜色 | 标签 | 含义 |
|----------|------|------|------|
| 0.0 | 蓝色 (RGB: 0,0,255) | Quiet | 无活动/空区域 |
| 0.25 | 青绿色 | Low | 低强度活动 |
| 0.5 | 绿色 (RGB: 0,255,0) | Medium | 中等活动 |
| 0.75 | 黄绿色 | High | 高强度活动 |
| 1.0 | 红色 (RGB: 255,0,0) | Active | 活跃/人员存在 |

颜色插值算法：`valueToColor()` 在 `utils/colorMap.ts` 中实现，使用分段线性插值（蓝→绿→红）。

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 热力图渲染流程

```typescript
// FloorPlanSvg.tsx 核心渲染逻辑

// 1. 网格配置
const GRID_SIZE = 20;        // 20×20 网格
const CELL_COUNT = 400;      // 总单元格数

// 2. 数据归一化
const normalizeGrid = (values: number[]): number[] => {
  const normalized = new Array(CELL_COUNT).fill(0);
  for (let i = 0; i < sourceLength; i++) {
    normalized[i] = clamp01(values[i] ?? 0);
  }
  return normalized;
};

// 3. 动画插值（Reanimated SharedValue）
useDerivedValue(() => {
  const interpolated = new Array(CELL_COUNT).fill(0);
  for (let i = 0; i < CELL_COUNT; i++) {
    interpolated[i] = from[i] + (to[i] - from[i]) * progress;
  }
  values.value = interpolated;
});

// 4. 单元格渲染（400个 AnimatedRect）
<AnimatedRect
  x={x} y={y}
  width={cellSize} height={cellSize}
  animatedProps={{ fill: colorToRgba(values.value[index]) }}
/>
```

#### 3.1.2 手势交互流程

```typescript
// FloorPlanSvg.tsx 手势处理

const panGesture = Gesture.Pan()
  .onStart(() => {
    panStartX.value = translateX.value;
    panStartY.value = translateY.value;
  })
  .onUpdate((event) => {
    translateX.value = panStartX.value + event.translationX;
    translateY.value = panStartY.value + event.translationY;
  });

// 应用动画样式
const panStyle = useAnimatedStyle(() => ({
  transform: [
    { translateX: translateX.value },
    { translateY: translateY.value },
  ],
}));
```

#### 3.1.3 数据转换流程

```typescript
// useOccupancyGrid.ts 数据处理

export const useOccupancyGrid = (signalField: SignalField | null) => {
  // 1. 网格数值归一化（400个单元格）
  const gridValues = useMemo(() => {
    const sourceValues = signalField?.values;
    if (!sourceValues || sourceValues.length === 0) {
      return new Array(CELL_COUNT).fill(0);
    }
    // 将输入值裁剪到 [0,1] 范围
    for (let i = 0; i < sourceLength; i++) {
      normalized[i] = clamp01(parseNumber(sourceValues[i]) ?? 0);
    }
    return normalized;
  }, [signalField?.values]);

  // 2. 人员位置提取与边界限制
  const personPositions = useMemo(() => {
    const positions = readClassificationPositions(classification);
    return positions
      .map(({ x, y }) => ({
        x: Math.max(0, Math.min(GRID_SIZE - 1, x)),  // 限制在 [0,19]
        y: Math.max(0, Math.min(GRID_SIZE - 1, y)),
      }))
      .slice(0, 16);  // 最多显示16人
  }, [classification]);

  return { gridValues, personPositions };
};
```

### 3.2 数据结构

#### 3.2.1 核心类型定义

```typescript
// types/sensing.ts

interface SignalField {
  grid_size: [number, number, number];  // [20, 1, 20] - X, Y(高度), Z
  values: number[];                      // 400个归一化值 [0,1]
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}

interface SensingFrame {
  timestamp?: number;
  signal_field: SignalField;
  classification: Classification;
  persons?: PersonDetection[];
  // ... 其他字段
}

type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';
```

#### 3.2.2 内部数据结构

```typescript
// ZonesScreen 内部类型

type Point = {
  x: number;  // 网格坐标 [0, 19]
  y: number;  // 网格坐标 [0, 19]
};

type FloorPlanSvgProps = {
  gridValues: number[];      // 400个归一化值
  personPositions: Point[];  // 人员位置列表
  size?: number;             // 渲染尺寸（默认320）
  style?: ViewStyle;
};

type LegendStop = {
  label: string;   // 'Quiet', 'Low', 'Medium', 'High', 'Active'
  color: string;   // rgba() 颜色值
};
```

### 3.3 协议与通信

#### 3.3.1 WebSocket 协议

```
Endpoint: ws://<host>/ws/sensing (或 wss://)
Protocol: JSON over WebSocket
Message Type: SensingFrame
```

#### 3.3.2 模拟数据生成

当连接断开或 URL 为空时，自动切换到模拟模式：

```typescript
// services/simulation.service.ts

export function generateSimulatedData(timeMs = Date.now()): SensingFrame {
  // 使用高斯分布模拟人体位置
  value += gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
  value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);
  
  // 模拟呼吸和心跳信号
  const breathingBpm = BREATHING_BPM_MIN + ((Math.sin(t * 0.07) + 1) * 0.5) * (BREATHING_BPM_MAX - BREATHING_BPM_MIN);
  const hrProxy = HEART_BPM_MIN + ((Math.sin(t * 0.09) + 1) * 0.5) * (HEART_BPM_MAX - HEART_BPM_MIN);
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | 82 | 主屏幕组件，整合所有子模块 |
| `ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx` | 201 | SVG 热力图渲染，手势交互，动画 |
| `ui/mobile/src/screens/ZonesScreen/ZoneLegend.tsx` | 54 | 颜色图例组件 |
| `ui/mobile/src/screens/ZonesScreen/useOccupancyGrid.ts` | 109 | 数据转换 Hook |
| `ui/mobile/src/__tests__/screens/ZonesScreen.test.tsx` | 98 | 单元测试 |

### 4.2 依赖文件

| 文件路径 | 被依赖方 | 用途 |
|----------|----------|------|
| `ui/mobile/src/stores/poseStore.ts` | ZonesScreen, useOccupancyGrid | 全局状态管理（Zustand）|
| `ui/mobile/src/types/sensing.ts` | useOccupancyGrid | 类型定义 |
| `ui/mobile/src/utils/colorMap.ts` | FloorPlanSvg, ZoneLegend | 数值到颜色映射 |
| `ui/mobile/src/theme/colors.ts` | 所有组件 | 主题颜色 |
| `ui/mobile/src/theme/spacing.ts` | 所有组件 | 间距常量 |
| `ui/mobile/src/components/ConnectionBanner.tsx` | ZonesScreen | 连接状态横幅 |
| `ui/mobile/src/components/ThemedText.tsx` | 所有组件 | 主题文本 |
| `ui/mobile/src/components/ThemedView.tsx` | 所有组件 | 主题视图容器 |
| `ui/mobile/src/navigation/MainTabs.tsx` | MainTabs | 导航注册 |

### 4.3 关键代码引用

#### 4.3.1 网格渲染核心

```typescript
// FloorPlanSvg.tsx:59-83
const Cell = ({ index, size, values, progress }) => {
  const cellSize = size / GRID_SIZE;
  const x = (index % GRID_SIZE) * cellSize;
  const y = Math.floor(index / GRID_SIZE) * cellSize;

  const animatedProps = useAnimatedProps(() => {
    const fill = colorToRgba(values.value[index] ?? 0);
    return { fill, opacity: 0.95 + (progress.value - 1) * 0.05 };
  }, [index]);

  return <AnimatedRect x={x} y={y} width={cellSize} height={cellSize} rx={1} animatedProps={animatedProps} />;
};
```

#### 4.3.2 人员位置解析

```typescript
// useOccupancyGrid.ts:58-67
const readClassificationPositions = (classification: Classification | undefined): Point[] => {
  const source = classification as unknown as Record<string, unknown>;
  return (
    collectPositions(source?.persons) ??
    collectPositions(source?.personPositions) ??
    collectPositions(source?.positions) ??
    []
  );
};
```

#### 4.3.3 路由器标记渲染

```typescript
// FloorPlanSvg.tsx:85-98
const RouterMarker = ({ cellSize }: { cellSize: number }) => {
  const cx = cellSize * 5.5;   // 固定位置 X
  const cy = cellSize * 17.5;  // 固定位置 Y
  const radius = cellSize * 0.35;

  return (
    <Polygon
      points={`${cx},${cy - radius} ${cx + radius},${cy} ${cx},${cy + radius} ${cx - radius},${cy}`}
      fill="rgba(50, 184, 198, 0.25)"
      stroke={colors.accent}
      strokeWidth={2}
    />
  );
};
```

---

## 5. 依赖与外部交互

### 5.1 第三方依赖

| 包名 | 版本 | 用途 |
|------|------|------|
| `react-native-svg` | 15.15.3 | SVG 渲染（网格、标记）|
| `react-native-reanimated` | 4.2.1 | 高性能动画（SharedValue, useAnimatedProps）|
| `react-native-gesture-handler` | ~2.30.0 | 手势识别（Pan 手势）|
| `zustand` | ^5.0.11 | 状态管理 |
| `@react-navigation/bottom-tabs` | ^7.15.3 | 底部导航 |

### 5.2 项目内部依赖图

```
ZonesScreen
├── poseStore (Zustand Store)
│   ├── connectionStatus: ConnectionStatus
│   ├── lastFrame: SensingFrame
│   ├── signalField: SignalField
│   └── classification: Classification
├── Theme System
│   ├── colors (bg, accent, textSecondary...)
│   ├── spacing (xs, sm, md, lg, xl, xxl)
│   └── typography (labelLg, bodyMd, bodySm)
├── Utils
│   ├── colorMap (valueToColor)
│   └── ringBuffer (RSSI 历史)
└── Components
    ├── ConnectionBanner
    ├── ThemedText
    └── ThemedView
```

### 5.3 测试依赖

```typescript
// ZonesScreen.test.tsx 中的 Mock

jest.mock('react-native-svg', () => {
  const { View } = require('react-native');
  return { Svg: View, Circle: View, Rect: View, ... };
});

jest.mock('@/screens/ZonesScreen/FloorPlanSvg', () => ({
  FloorPlanSvg: (props: any) => <View testID="floor-plan" {...props} />
}));

jest.mock('@/screens/ZonesScreen/useOccupancyGrid', () => ({
  useOccupancyGrid: () => ({
    gridValues: new Array(400).fill(0),
    personPositions: [],
  })
}));
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| **内存泄漏** | 中 | FloorPlanSvg 创建 400 个 AnimatedRect，每个都有 useAnimatedProps 监听 SharedValue，频繁更新可能导致性能问题 |
| **手势冲突** | 低 | Pan 手势与 ScrollView 滚动可能冲突，目前通过 GestureDetector 嵌套处理 |
| **数据越界** | 低 | `slice(0, 16)` 限制人员数量，但超出时无提示 |
| **硬编码位置** | 低 | RouterMarker 位置固定为 (5.5, 17.5)，不适应不同布局 |

### 6.2 边界条件

| 边界 | 处理方式 |
|------|----------|
| `signalField.values` 为空 | 返回 400 个 0 的数组（全蓝）|
| `signalField.values` 长度 < 400 | 剩余单元格填充 0 |
| `signalField.values` 长度 > 400 | 截断到 400 |
| 人员坐标超出 [0,19] | `Math.max(0, Math.min(GRID_SIZE - 1, x))` 强制限制 |
| 人员数量 > 16 | `slice(0, 16)` 截断 |
| 数值包含 NaN/Infinity | `clamp01` 和 `parseNumber` 过滤为 0 |

### 6.3 改进建议

#### 6.3.1 性能优化

```typescript
// 建议：虚拟化网格渲染，仅渲染可视区域
// 当前：400 个 AnimatedRect 同时渲染
// 优化：使用 Canvas 或 Sprite 批量渲染

// 方案 A：使用 react-native-skia 替代 SVG
import { Canvas, Rect } from '@shopify/react-native-skia';

// 方案 B：降低网格分辨率
const GRID_SIZE = 10; // 100 cells instead of 400
```

#### 6.3.2 代码重构

```typescript
// 建议：统一颜色映射逻辑
// 当前：FloorPlanSvg.tsx 和 ZoneLegend.tsx 各自实现 colorToRgba
// 优化：提取到共享工具函数

// utils/colorMap.ts
export function valueToRgba(value: number, alpha = 1): string {
  const [r, g, b] = valueToColor(value);
  return `rgba(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)}, ${alpha})`;
}
```

#### 6.3.3 功能增强

| 建议 | 优先级 | 实现思路 |
|------|--------|----------|
| 缩放支持 | 中 | 添加 PinchGestureHandler，支持双指缩放 |
| 动态路由器位置 | 低 | 从配置读取路由器坐标，而非硬编码 |
| 历史轨迹 | 低 | 保存人员位置历史，显示移动轨迹 |
| 区域告警 | 中 | 在特定区域活动强度超过阈值时触发告警 |
| 3D 视图 | 低 | 使用 three.js 渲染 3D 热力图 |

#### 6.3.4 测试覆盖

```typescript
// 建议添加的测试用例

describe('FloorPlanSvg', () => {
  it('handles pan gesture correctly', () => {
    // 测试手势平移
  });
  
  it('animates color transitions smoothly', () => {
    // 测试颜色过渡动画
  });
  
  it('renders with maximum 16 person markers', () => {
    // 测试人员标记上限
  });
});

describe('useOccupancyGrid', () => {
  it('clamps out-of-bounds coordinates', () => {
    // 测试坐标边界处理
  });
  
  it('handles malformed classification data', () => {
    // 测试异常数据容错
  });
});
```

### 6.4 监控指标

建议在生产环境监控以下指标：

| 指标 | 说明 |
|------|------|
| `zones_render_time` | 热力图渲染耗时 |
| `grid_update_frequency` | 网格数据更新频率 |
| `person_detection_count` | 检测到的人员数量 |
| `gesture_interaction_count` | 用户手势交互次数 |

---

## 附录：完整文件树

```
ui/mobile/src/screens/ZonesScreen/
├── index.tsx              # 主屏幕组件 (82 lines)
├── FloorPlanSvg.tsx       # 热力图 SVG 渲染 (201 lines)
├── ZoneLegend.tsx         # 颜色图例 (54 lines)
├── useOccupancyGrid.ts    # 数据转换 Hook (109 lines)
└── [测试]
    └── __tests__/screens/ZonesScreen.test.tsx (98 lines)

相关依赖：
├── stores/poseStore.ts
├── types/sensing.ts
├── utils/colorMap.ts
├── utils/ringBuffer.ts
├── theme/colors.ts
├── theme/spacing.ts
├── theme/typography.ts
├── components/ConnectionBanner.tsx
├── components/ThemedText.tsx
├── components/ThemedView.tsx
├── navigation/MainTabs.tsx
├── services/ws.service.ts
└── services/simulation.service.ts
```

---

*文档结束*
