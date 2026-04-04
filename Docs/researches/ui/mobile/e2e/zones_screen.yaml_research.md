# zones_screen.yaml 研究文档

## 文件基本信息

- **文件路径**: `ui/mobile/e2e/zones_screen.yaml`
- **文件类型**: Maestro E2E 测试配置（占位符）
- **关联目录**: `ui/mobile/src/screens/ZonesScreen/`

---

## 场景与职责

`zones_screen.yaml` 是 Maestro 移动 E2E 测试框架的测试用例占位文件，用于定义 **ZonesScreen（区域监控屏幕）** 的端到端测试流程。

### ZonesScreen 屏幕职责

ZonesScreen 是 WiFi-DensePose 移动应用的空间可视化屏幕，负责：

1. **占用热力图显示**：将 WiFi CSI 信号场数据渲染为 20x20 网格热力图
2. **人员位置标记**：在热力图上标记检测到的人员位置
3. **路由器位置指示**：显示 WiFi 路由器/AP 的位置
4. **手势交互支持**：支持平移手势查看不同区域
5. **实时更新与动画**：平滑过渡的信号场变化动画

---

## 功能点目的

### 1. 占用热力图

**目的**：直观展示 WiFi 信号场强度分布，反映人员占用情况

**技术原理**：
- 后端提供 20x20 网格的信号场数值（0-1 范围）
- 使用颜色映射将数值转换为可视化热力图
- 高值区域（暖色）表示可能存在人员

**颜色映射**：
```typescript
// valueToColor 函数将 0-1 值映射到 RGB 颜色
// 0.0 -> 深色（低信号）
// 0.5 -> 过渡色
// 1.0 -> 青色/高亮（高信号）
```

### 2. 人员位置标记

**目的**：精确定位检测到的人员在物理空间中的位置

**数据来源**：
- `classification.persons` - 人员检测数组
- `classification.personPositions` - 位置坐标数组
- 支持多种数据结构的后向兼容

**视觉表现**：
- 青色圆点标记
- 白色边框高亮
- 半径根据网格大小自适应

### 3. 手势交互

**目的**：允许用户探索超出屏幕显示范围的区域

**支持手势**：
- 平移（Pan）：拖动查看不同区域
- 惯性滚动（通过 react-native-gesture-handler）

### 4. 实时动画

**目的**：平滑展示信号场的动态变化

**动画机制**：
- 使用 Reanimated 的 `useSharedValue` 和 `useDerivedValue`
- 500ms 线性插值过渡
- 避免突兀的数值跳变

---

## 具体技术实现

### 组件架构

```
ZonesScreen
├── ConnectionBanner (连接状态指示)
├── ScrollView
│   ├── Floor Plan 标题
│   ├── FloorPlanSvg (核心可视化)
│   │   ├── GestureDetector (手势检测)
│   │   │   └── AnimatedContainer (可平移容器)
│   │   │       └── Svg
│   │   │           ├── Cell[400] (20x20 网格单元)
│   │   │           └── Markers
│   │   │               ├── PersonMarker[] (人员标记)
│   │   │               └── RouterMarker (路由器标记)
│   │   └── ZoneLegend (图例)
│   └── Status Bar
│       ├── Occupancy count
│       └── Last update time
```

### FloorPlanSvg 核心实现

**FloorPlanSvg.tsx**:
```typescript
const GRID_SIZE = 20;
const CELL_COUNT = GRID_SIZE * GRID_SIZE;  // 400 单元格

export const FloorPlanSvg = ({ gridValues, personPositions, size = 320 }) => {
  // 归一化网格值到 0-1 范围
  const normalizedValues = useMemo(() => normalizeGrid(gridValues), [gridValues]);
  
  // Reanimated 共享值
  const values = useSharedValue(normalizedValues);
  const previousValues = useSharedValue(normalizedValues);
  const targetValues = useSharedValue(normalizedValues);
  const progress = useSharedValue(1);
  
  // 平移手势
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);
  
  const panGesture = Gesture.Pan()
    .onStart(() => {
      panStartX.value = translateX.value;
      panStartY.value = translateY.value;
    })
    .onUpdate((event) => {
      translateX.value = panStartX.value + event.translationX;
      translateY.value = panStartY.value + event.translationY;
    });
  
  // 值变化时触发动画
  useEffect(() => {
    const next = normalizeGrid(normalizedValues);
    previousValues.value = values.value;
    targetValues.value = next;
    progress.value = 0;
    progress.value = withTiming(1, { duration: 500 });
  }, [normalizedValues]);
  
  // 派生值：插值计算
  useDerivedValue(() => {
    const interpolated = new Array(CELL_COUNT).fill(0);
    const from = previousValues.value;
    const to = targetValues.value;
    const p = progress.value;
    
    for (let i = 0; i < CELL_COUNT; i++) {
      const start = from[i] ?? 0;
      const end = to[i] ?? 0;
      interpolated[i] = start + (end - start) * p;
    }
    values.value = interpolated;
  });
  
  return (
    <GestureDetector gesture={panGesture}>
      <AnimatedContainer style={panStyle}>
        <Svg width={size} height={size}>
          {Array.from({ length: CELL_COUNT }).map((_, index) => (
            <Cell key={`cell-${index}`} index={index} size={size} values={values} progress={progress} />
          ))}
          {markers}
        </Svg>
      </AnimatedContainer>
    </GestureDetector>
  );
};
```

### 单元格渲染

**Cell 组件**:
```typescript
const Cell = ({ index, size, values, progress }) => {
  const cellSize = size / GRID_SIZE;
  const x = (index % GRID_SIZE) * cellSize;
  const y = Math.floor(index / GRID_SIZE) * cellSize;
  
  // 动画属性
  const animatedProps = useAnimatedProps(() => {
    const fill = colorToRgba(values.value[index] ?? 0);
    return {
      fill,
      opacity: 0.95 + (progress.value - 1) * 0.05,
    };
  }, [index]);
  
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

### 颜色映射

**colorMap.ts**:
```typescript
// 将 0-1 值映射到 RGB 颜色数组
export const valueToColor = (value: number): [number, number, number] => {
  const clamped = Math.max(0, Math.min(1, value));
  
  // 颜色映射：深色 -> 青色高亮
  // 可根据主题调整
  const r = clamped * 0.2;
  const g = clamped * 0.7 + 0.1;
  const b = clamped * 0.8 + 0.2;
  
  return [r, g, b];
};

const colorToRgba = (value: number): string => {
  const [r, g, b] = valueToColor(clamp01(value));
  return `rgba(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)}, 1)`;
};
```

### 人员位置解析

**useOccupancyGrid.ts**:
```typescript
const readClassificationPositions = (classification: Classification | undefined): Point[] => {
  const source = classification as unknown as Record<string, unknown>;
  
  // 支持多种数据结构的后向兼容
  return (
    collectPositions(source?.persons) ??
    collectPositions(source?.personPositions) ??
    collectPositions(source?.positions) ??
    []
  );
};

export const useOccupancyGrid = (signalField: SignalField | null) => {
  const classification = usePoseStore((state) => state.classification);
  
  const gridValues = useMemo(() => {
    const sourceValues = signalField?.values;
    if (!sourceValues || sourceValues.length === 0) {
      return new Array(CELL_COUNT).fill(0);
    }
    
    // 归一化到 0-1
    const normalized = new Array(CELL_COUNT).fill(0);
    for (let i = 0; i < Math.min(CELL_COUNT, sourceValues.length); i++) {
      normalized[i] = clamp01(sourceValues[i] ?? 0);
    }
    return normalized;
  }, [signalField?.values]);
  
  const personPositions = useMemo(() => {
    const positions = readClassificationPositions(classification);
    
    if (positions.length > 0) {
      return positions
        .map(({ x, y }) => ({
          // 限制在网格范围内
          x: Math.max(0, Math.min(GRID_SIZE - 1, x)),
          y: Math.max(0, Math.min(GRID_SIZE - 1, y)),
        }))
        .slice(0, 16);  // 最多显示 16 人
    }
    
    return [];
  }, [classification]);
  
  return { gridValues, personPositions };
};
```

### 路由器标记

**RouterMarker 组件**:
```typescript
const RouterMarker = ({ cellSize }) => {
  // 固定位置：网格坐标 (5.5, 17.5)
  const cx = cellSize * 5.5;
  const cy = cellSize * 17.5;
  const radius = cellSize * 0.35;
  
  // 菱形标记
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

### 人员标记渲染

```typescript
const markers = useMemo(() => {
  const cellSize = size / GRID_SIZE;
  
  return personPositions
    .map((point, idx) => {
      // 网格坐标转换为像素坐标
      const cx = (Math.max(0, Math.min(GRID_SIZE - 1, point.x)) + 0.5) * cellSize;
      const cy = (Math.max(0, Math.min(GRID_SIZE - 1, point.y)) + 0.5) * cellSize;
      const radius = Math.max(2.8, cellSize * 0.22);
      
      return (
        <Circle
          key={`person-${idx}`}
          cx={cx}
          cy={cy}
          r={radius}
          fill={colors.accent}
          stroke="#FFFFFF"
          strokeWidth={1.8}
        />
      );
    })
    .concat(<RouterMarker key="router" cellSize={cellSize} />);
}, [personPositions, size]);
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `ui/mobile/src/screens/ZonesScreen/index.tsx` | ZonesScreen 主组件 |
| `ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx` | 热力图 SVG 可视化 |
| `ui/mobile/src/screens/ZonesScreen/useOccupancyGrid.ts` | 占用网格数据处理 Hook |
| `ui/mobile/src/screens/ZonesScreen/ZoneLegend.tsx` | 图例组件 |
| `ui/mobile/src/hooks/usePoseStream.ts` | Pose 数据流 Hook |
| `ui/mobile/src/stores/poseStore.ts` | Pose 状态管理 |
| `ui/mobile/src/components/ConnectionBanner.tsx` | 连接状态指示 |

### 工具类

| 文件路径 | 职责 |
|----------|------|
| `ui/mobile/src/utils/colorMap.ts` | 数值到颜色映射 |

### 类型定义

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/types/sensing.ts` | SignalField、Classification 类型 |

---

## 依赖与外部交互

### 外部依赖

```json
{
  "react-native-reanimated": "动画效果（useSharedValue、useDerivedValue、withTiming）",
  "react-native-gesture-handler": "手势处理（Gesture.Pan）",
  "react-native-svg": "SVG 组件（Svg、Rect、Circle、Polygon）",
  "zustand": "状态管理"
}
```

### 数据流向

```
后端 CSI 处理服务
    │
    ▼
WebSocket /ws/sensing
    │
    ▼
ws.service.ts
    │
    ▼
poseStore.handleFrame(frame)
    │
    ├──> signal_field (SignalField)
    │       ├──> grid_size: [20, 1, 20]
    │       └──> values: number[400]  -> useOccupancyGrid -> FloorPlanSvg
    │
    ├──> classification (Classification)
    │       └──> persons/personPositions -> useOccupancyGrid -> FloorPlanSvg (markers)
    │
    ├──> connectionStatus -> ConnectionBanner
    │
    └──> lastFrame.timestamp -> "Last update" 显示
```

### 与 MATScreen 的关系

| 特性 | ZonesScreen | MATScreen |
|------|-------------|-----------|
| 可视化方式 | SVG 热力图 | WebView 地图 |
| 数据源 | signal_field | signal_field (通过 Bridge) |
| 人员标记 | SVG Circle | WebView 内部渲染 |
| 交互 | 平移手势 | WebView 内部交互 |
| 使用场景 | 实时监控 | 救援操作 |

---

## 风险、边界与改进建议

### 已知风险

1. **性能问题（400 个动画单元格）**
   - 风险：20x20 网格的 400 个单元格同时动画可能导致低端设备卡顿
   - 缓解：使用 Reanimated 在 UI 线程执行，避免 JS 线程阻塞
   - 改进：
     - 考虑使用 Canvas 替代 SVG
     - 或实现虚拟化，只渲染可视区域

2. **手势与滚动冲突**
   - 风险：FloorPlanSvg 的平移手势可能与 ScrollView 滚动冲突
   - 当前处理：ScrollView 作为外层容器
   - 改进：添加手势互斥处理

3. **内存占用**
   - 风险：400 个 Cell 组件可能占用较多内存
   - 缓解：使用单例数组避免重复创建
   - 改进：考虑使用更轻量的渲染方式

### 边界条件

| 场景 | 当前行为 | 建议改进 |
|------|----------|----------|
| signal_field 为 null | 显示空白网格 | 添加加载状态 |
| values 数组长度 < 400 | 剩余单元格填充 0 | 添加数据质量指示 |
| 人员位置超出网格 | 限制在 0-19 范围 | 添加边界警告 |
| 超过 16 人 | 截断显示 | 添加 "+N more" 提示 |
| 模拟模式 | 显示模拟热力图 | 添加模拟模式指示器 |

### 改进建议

1. **E2E 测试完善**
   - 当前 `zones_screen.yaml` 为空占位符
   - 建议添加测试流程：
     ```yaml
     appId: com.wifidensepose.mobile
     ---
     - launchApp
     - tapOn: "Zones"
     
     # 测试1: 验证热力图显示
     - assertVisible: "Floor Plan — Occupancy Heatmap"
     - assertVisible: "0 persons detected"  # 或具体人数
     
     # 测试2: 验证图例
     - assertVisible: "ZoneLegend"
     
     # 测试3: 手势交互（Maestro 可能有限制）
     # - swipeLeft
     # - assertVisible: "平移后的内容"
     
     # 测试4: 验证更新
     - assertVisible: "Last update"
     ```

2. **性能优化**
   ```typescript
   // 使用 Canvas 替代 SVG 的示例
   import { Canvas, Rect } from '@shopify/react-native-skia';
   
   const FloorPlanCanvas = ({ gridValues, size }) => {
     return (
       <Canvas style={{ width: size, height: size }}>
         {gridValues.map((value, index) => (
           <Rect
             key={index}
             x={(index % GRID_SIZE) * cellSize}
             y={Math.floor(index / GRID_SIZE) * cellSize}
             width={cellSize}
             height={cellSize}
             color={valueToColor(value)}
           />
         ))}
       </Canvas>
     );
   };
   ```

3. **缩放支持**
   - 添加捏合缩放手势
   - 允许用户放大查看细节

4. **多楼层支持**
   - 当前仅支持单层 2D 视图
   - 未来支持 3D 信号场可视化

5. **历史回放**
   - 添加时间轴滑块
   - 支持查看历史占用情况

6. **区域配置**
   - 允许用户在热力图上标记感兴趣区域
   - 与 MATScreen 的区域定义同步

7. **导出功能**
   - 支持导出热力图为图片
   - 支持导出原始数据为 CSV

8. **颜色主题**
   - 当前使用固定青色主题
   - 支持根据应用主题调整热力图颜色
