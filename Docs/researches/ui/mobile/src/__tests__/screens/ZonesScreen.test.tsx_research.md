# ZonesScreen.test.tsx 研究文档

## 场景与职责

`ZonesScreen.test.tsx` 是 WiFi-DensePose Mobile 应用中 **ZonesScreen（区域监控屏幕）** 的单元测试文件。该屏幕提供空间 occupancy（占用）可视化功能：

- **热力图可视化**: 20×20 网格的实时信号场热力图
- **人员定位**: 在平面图上标记检测到的人员位置
- **交互式平面图**: 支持手势平移（pan）查看不同区域
- **占用统计**: 实时显示检测人员数量和最后更新时间
- **图例说明**: 热力图颜色强度对应的活跃度等级

ZonesScreen 是空间感知的核心展示界面，将 WiFi CSI 信号场数据转化为直观的空间 occupancy 地图，适用于安防监控、人员计数、空间利用分析等场景。

## 功能点目的

### 1. 模块导出验证
- 验证 `ZonesScreen` 命名导出和默认导出的正确性
- 确保组件可以被其他模块正确导入

### 2. 渲染稳定性验证
- 验证组件在 ThemeProvider 上下文中正常渲染
- 确保复杂的 SVG 和动画组件不会导致崩溃

### 3. UI 元素验证
- **平面图标题**: "Floor Plan — Occupancy Heatmap"
- **占用计数**: 显示检测人员数量（默认 0）
- **最后更新**: 显示数据最后更新时间（默认 N/A）

## 具体技术实现

### 测试框架与工具
- **测试框架**: Jest + React Native Testing Library
- **渲染 API**: `render()`, `screen.getByText()`, `toJSON()`
- **状态管理**: `usePoseStore.getState().reset()` 测试隔离

### Mock 策略详解

#### 1. react-native-svg Mock
```typescript
jest.mock('react-native-svg', () => {
  const { View } = require('react-native');
  return {
    __esModule: true,
    default: View,
    Svg: View,
    Circle: View,
    G: View,
    Text: View,
    Rect: View,
    Line: View,
    Path: View,
  };
});
```
- **目的**: FloorPlanSvg 依赖 react-native-svg 渲染网格和标记
- **实现**: 所有 SVG 元素映射为 View 组件

#### 2. FloorPlanSvg Mock
```typescript
jest.mock('@/screens/ZonesScreen/FloorPlanSvg', () => {
  const { View } = require('react-native');
  return {
    FloorPlanSvg: (props: any) => 
      require('react').createElement(View, { testID: 'floor-plan', ...props }),
  };
});
```
- **目的**: 隔离复杂的 SVG 渲染和手势处理
- **保留**: props 传递用于测试验证

#### 3. ZoneLegend Mock
```typescript
jest.mock('@/screens/ZonesScreen/ZoneLegend', () => {
  const { View } = require('react-native');
  return {
    ZoneLegend: () => require('react').createElement(View, { testID: 'zone-legend' }),
  };
});
```
- **目的**: 简化图例组件测试

#### 4. useOccupancyGrid Hook Mock
```typescript
jest.mock('@/screens/ZonesScreen/useOccupancyGrid', () => ({
  useOccupancyGrid: () => ({
    gridValues: new Array(400).fill(0),  // 20×20 网格，初始全 0
    personPositions: [],                  // 无人员
  }),
}));
```
- **目的**: 控制热力图数据输入
- **数据**: 400 个单元格（20×20），初始值为 0（无信号）

### 测试生命周期
```typescript
describe('ZonesScreen', () => {
  beforeEach(() => {
    usePoseStore.getState().reset();  // 每个测试前重置状态
  });
  // ...
});
```
- **状态隔离**: 确保测试间互不干扰
- **清理**: 重置所有 poseStore 状态为初始值

### 被测组件架构

#### ZonesScreen 组件 (`ui/mobile/src/screens/ZonesScreen/index.tsx`)
```typescript
export const ZonesScreen = () => {
  // 1. 从全局状态获取数据
  const connectionStatus = usePoseStore((state) => state.connectionStatus);
  const lastFrame = usePoseStore((state) => state.lastFrame);
  const signalField = usePoseStore((state) => state.signalField);
  
  // 2. 计算 occupancy 网格和人员位置
  const { gridValues, personPositions } = useOccupancyGrid(signalField);
  
  // 3. 响应式尺寸计算
  const { width } = useWindowDimensions();
  const mapSize = useMemo(
    () => Math.max(240, Math.min(width - spacing.md * 2, 520)),
    [width]
  );
  
  return (
    <ThemedView style={{ flex: 1, backgroundColor: colors.bg }}>
      <ScrollView>
        <ConnectionBanner status={resolveBannerState(connectionStatus)} />
        
        <ThemedText preset="labelLg">
          Floor Plan — Occupancy Heatmap
        </ThemedText>
        
        {/* 热力图 SVG */}
        <FloorPlanSvg
          gridValues={gridValues}
          personPositions={personPositions}
          size={mapSize}
        />
        
        <ZoneLegend />
        
        {/* 统计信息 */}
        <View style={{ flexDirection: 'row', justifyContent: 'space-between' }}>
          <ThemedText>Occupancy: {personPositions.length} persons detected</ThemedText>
          <ThemedText>Last update: {getLastUpdateSeconds(lastFrame?.timestamp)}</ThemedText>
        </View>
      </ScrollView>
    </ThemedView>
  );
};
```

### 核心子组件

#### 1. FloorPlanSvg (`ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx`)
```typescript
type FloorPlanSvgProps = {
  gridValues: number[];      // 400 个 0-1 范围的值
  personPositions: Point[];  // 人员坐标数组
  size?: number;             // 画布尺寸（默认 320）
};

// 核心功能：
// 1. 20×20 网格热力图渲染
// 2. 人员位置标记（圆点）
// 3. 路由器位置标记（菱形）
// 4. 手势平移支持（react-native-gesture-handler）
// 5. 颜色插值动画（react-native-reanimated）
```

**动画实现**:
```typescript
// 值变化时的平滑过渡
useEffect(() => {
  const next = normalizeGrid(normalizedValues);
  previousValues.value = values.value;
  targetValues.value = next;
  progress.value = 0;
  progress.value = withTiming(1, { duration: 500 });  // 500ms 过渡
}, [normalizedValues]);

// 插值计算
useDerivedValue(() => {
  const interpolated = new Array(CELL_COUNT).fill(0);
  for (let i = 0; i < CELL_COUNT; i++) {
    interpolated[i] = from[i] + (to[i] - from[i]) * progress.value;
  }
  values.value = interpolated;
});
```

**手势处理**:
```typescript
const panGesture = Gesture.Pan()
  .onStart(() => {
    panStartX.value = translateX.value;
    panStartY.value = translateY.value;
  })
  .onUpdate((event) => {
    translateX.value = panStartX.value + event.translationX;
    translateY.value = panStartY.value + event.translationY;
  });
```

#### 2. useOccupancyGrid Hook (`ui/mobile/src/screens/ZonesScreen/useOccupancyGrid.ts`)
```typescript
const GRID_SIZE = 20;
const CELL_COUNT = GRID_SIZE * GRID_SIZE;  // 400

export const useOccupancyGrid = (signalField: SignalField | null) => {
  const classification = usePoseStore((state) => state.classification);
  
  // 1. 网格值归一化
  const gridValues = useMemo(() => {
    const sourceValues = signalField?.values;
    if (!sourceValues || sourceValues.length === 0) {
      return new Array(CELL_COUNT).fill(0);
    }
    // 归一化到 0-1 范围
    const normalized = new Array(CELL_COUNT).fill(0);
    for (let i = 0; i < Math.min(CELL_COUNT, sourceValues.length); i++) {
      normalized[i] = clamp01(sourceValues[i] ?? 0);
    }
    return normalized;
  }, [signalField?.values]);
  
  // 2. 人员位置提取
  const personPositions = useMemo(() => {
    const positions = readClassificationPositions(classification);
    return positions
      .map(({ x, y }) => ({
        x: Math.max(0, Math.min(GRID_SIZE - 1, x)),
        y: Math.max(0, Math.min(GRID_SIZE - 1, y)),
      }))
      .slice(0, 16);  // 最多显示 16 人
  }, [classification]);
  
  return { gridValues, personPositions };
};
```

**人员位置解析**:
```typescript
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
- 兼容多种可能的数据字段名

#### 3. ZoneLegend (`ui/mobile/src/screens/ZonesScreen/ZoneLegend.tsx`)
```typescript
const LEGEND_STOPS: LegendStop[] = [
  { label: 'Quiet', color: colorToRgba(0) },      // 蓝色: rgba(0, 0, 255, 1)
  { label: 'Low', color: colorToRgba(0.25) },    // 青蓝过渡
  { label: 'Medium', color: colorToRgba(0.5) },  // 绿色: rgba(0, 255, 0, 1)
  { label: 'High', color: colorToRgba(0.75) },   // 黄绿过渡
  { label: 'Active', color: colorToRgba(1) },    // 红色: rgba(255, 0, 0, 1)
];
```
- 颜色映射: 蓝(低) → 绿(中) → 红(高)
- 对应 `valueToColor` 函数实现

### 颜色映射算法
```typescript
// ui/mobile/src/utils/colorMap.ts
export function valueToColor(v: number): [number, number, number] {
  const clamped = Math.max(0, Math.min(1, v));
  
  if (clamped < 0.5) {
    const t = clamped * 2;
    return [0, t, 1 - t];  // 蓝到绿
  } else {
    const t = (clamped - 0.5) * 2;
    return [t, 1 - t, 0];  // 绿到红
  }
}
```

### 数据流
```
WebSocket Server
    ↓
ws.service.ts
    ↓
poseStore (Zustand)
    ├── connectionStatus
    ├── lastFrame
    │   ├── timestamp
    │   └── signal_field: { grid_size, values }
    └── classification
        └── persons/personPositions/positions
    ↓
ZonesScreen
    ↓
useOccupancyGrid Hook
    ├── gridValues (400 cells, normalized 0-1)
    └── personPositions (max 16 points)
    ↓
FloorPlanSvg
    ├── 20×20 AnimatedRect cells (color interpolation)
    ├── Circle markers for persons
    └── Polygon marker for router
```

## 关键代码路径与文件引用

### 测试文件
- **路径**: `ui/mobile/src/__tests__/screens/ZonesScreen.test.tsx`
- **大小**: 98 行

### 被测组件
- **主组件**: `ui/mobile/src/screens/ZonesScreen/index.tsx` (82 行)
- **子组件**:
  - `ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx` (201 行)
  - `ui/mobile/src/screens/ZonesScreen/ZoneLegend.tsx` (54 行)

### 核心 Hooks
- `ui/mobile/src/screens/ZonesScreen/useOccupancyGrid.ts` (109 行)

### 依赖组件
- `ui/mobile/src/components/ConnectionBanner.tsx` (70 行)
- `ui/mobile/src/components/ThemedText.tsx`
- `ui/mobile/src/components/ThemedView.tsx`

### 工具函数
- `ui/mobile/src/utils/colorMap.ts` (21 行)

### 状态管理
- `ui/mobile/src/stores/poseStore.ts` (71 行)

### 类型定义
- `ui/mobile/src/types/sensing.ts` (75 行)
  - `SignalField`, `Classification`, `ConnectionStatus`

## 依赖与外部交互

### 组件依赖树
```
ZonesScreen
├── usePoseStore (Zustand)
│   ├── connectionStatus
│   ├── lastFrame
│   └── signalField
├── useOccupancyGrid Hook
│   ├── usePoseStore (classification)
│   ├── gridValues: number[400]
│   └── personPositions: Point[]
├── ConnectionBanner
├── ThemedText
├── FloorPlanSvg
│   ├── react-native-svg (Svg, Rect, Circle, Polygon)
│   ├── react-native-reanimated
│   │   ├── useSharedValue
│   │   ├── useAnimatedProps
│   │   ├── useDerivedValue
│   │   └── withTiming
│   └── react-native-gesture-handler
│       └── Gesture.Pan()
└── ZoneLegend
    └── valueToColor (util)
```

### 外部库依赖
- **react-native-svg**: SVG 渲染
- **react-native-reanimated**: 高性能动画
- **react-native-gesture-handler**: 手势处理

### 性能关键路径
```
SignalField Update
    ↓
useOccupancyGrid (useMemo)
    ↓
FloorPlanSvg Re-render
    ├── 400 Cell components
    │   └── useAnimatedProps (per cell)
    ├── Marker recomputation
    └── Gesture handler update
```

## 风险、边界与改进建议

### 当前风险

1. **复杂组件 Mock 过度**
   - FloorPlanSvg 被完全 mock，未测试核心可视化逻辑
   - 手势交互未验证
   - 动画效果未测试

2. **数据流测试不足**
   - 仅测试了初始空状态
   - 未测试真实 signalField 数据流入
   - 未测试人员位置更新

3. **边界条件未覆盖**
   - 超过 16 人时的截断逻辑
   - 网格值越界处理
   - 极大/极小尺寸适配

4. **交互测试缺失**
   - 平移手势未测试
   - ScrollView 与 Pan 手势冲突未验证

### 边界情况

1. **数据边界**
   - `signalField.values` 长度 ≠ 400
   - `personPositions` 超过 16 人
   - 人员坐标超出 0-19 范围
   - `classification` 为 null

2. **渲染边界**
   - 屏幕尺寸极小（<240px）
   - 屏幕尺寸极大（>520px）
   - 快速连续数据更新

3. **手势边界**
   - 快速平移（惯性滚动）
   - 边界外平移限制
   - 多指触摸处理

4. **动画边界**
   - 数据高频更新时的动画队列
   - 组件卸载时动画清理

### 改进建议

1. **添加可视化测试**
```typescript
// 建议添加
it('renders heatmap with actual grid values', () => {
  // 解除 FloorPlanSvg mock，测试真实渲染
  jest.unmock('@/screens/ZonesScreen/FloorPlanSvg');
  
  const { getByTestId } = render(
    <ThemeProvider><ZonesScreen /></ThemeProvider>
  );
  
  // 更新数据
  act(() => {
    usePoseStore.getState().handleFrame({
      signal_field: {
        grid_size: [20, 1, 20],
        values: new Array(400).fill(0).map((_, i) => i / 400),
      },
    } as SensingFrame);
  });
  
  const floorPlan = getByTestId('floor-plan');
  expect(floorPlan).toBeTruthy();
});
```

2. **添加人员标记测试**
```typescript
// 建议添加
it('displays person markers correctly', () => {
  act(() => {
    usePoseStore.getState().handleFrame({
      classification: {
        persons: [
          { x: 10, y: 10 },
          { x: 5, y: 15 },
        ],
      },
    } as any);
  });
  
  expect(screen.getByText('2 persons detected')).toBeTruthy();
});
```

3. **添加边界测试**
```typescript
// 建议添加
it('clamps person positions to grid bounds', () => {
  act(() => {
    usePoseStore.getState().handleFrame({
      classification: {
        persons: [
          { x: 100, y: -50 },  // 超出边界
        ],
      },
    } as any);
  });
  
  // 验证位置被限制在 0-19 范围内
});

it('limits person markers to 16', () => {
  act(() => {
    usePoseStore.getState().handleFrame({
      classification: {
        persons: new Array(20).fill({ x: 5, y: 5 }),
      },
    } as any);
  });
  
  // 验证只显示 16 个标记
});
```

4. **性能优化建议**
   - FloorPlanSvg 使用 `React.memo` 避免不必要的重渲染
   - 考虑使用 `react-native-skia` 替代 SVG 提升渲染性能
   - 大数据集时使用虚拟渲染（只渲染可视区域）

5. **可访问性改进**
```typescript
// 建议添加
it('has accessibility information', () => {
  const { getByA11yLabel } = render(/* ... */);
  expect(getByA11yLabel('Occupancy heatmap')).toBeTruthy();
  expect(getByA11yLabel('2 persons detected')).toBeTruthy();
});
```

6. **手势测试建议**
```typescript
// 建议添加（需要配合 react-native-gesture-handler 测试工具）
it('responds to pan gesture', () => {
  const { getByTestId } = render(/* ... */);
  const floorPlan = getByTestId('floor-plan');
  
  // 模拟平移手势
  fireGestureHandler(floorPlan, [
    { translationX: 50, translationY: 30 },
  ]);
  
  // 验证位置变化
});
```

7. **测试策略改进**
   - 分离单元测试和集成测试
   - 单元测试：测试 useOccupancyGrid 逻辑
   - 集成测试：测试完整渲染流程
   - 使用快照测试验证 SVG 输出
