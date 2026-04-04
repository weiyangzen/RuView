# FloorPlanSvg.tsx 研究文档

## 场景与职责

`FloorPlanSvg.tsx` 是 RuView 移动端应用的核心可视化组件，负责渲染 WiFi CSI（Channel State Information）信号场的热力图可视化。该组件在 ZonesScreen 中使用，用于展示室内空间的占用情况（Occupancy Heatmap），通过颜色编码显示不同区域的信号强度/活动水平。

### 核心职责
1. **热力图渲染**：将 20x20 网格的信号值渲染为彩色热力图
2. **人员位置标记**：在网格上标记检测到的人员位置
3. **路由器位置标记**：显示 WiFi 路由器/信号源的位置
4. **手势交互**：支持平移（Pan）手势查看热力图不同区域
5. **平滑动画**：网格颜色变化时提供 500ms 的平滑过渡动画

## 功能点目的

### 1. 热力图可视化
- **目的**：将抽象的 CSI 信号数据转化为直观的视觉表示
- **颜色映射**：使用蓝-绿-红渐变（通过 `valueToColor` 工具函数）
  - 0.0（蓝色）= 安静/无活动
  - 0.5（绿色）= 中等活动
  - 1.0（红色）= 高活动/活跃

### 2. 人员检测标记
- **目的**：在热力图上精确定位检测到的人员
- **视觉呈现**：青色圆点（使用 `colors.accent`），带白色边框

### 3. 路由器标记
- **目的**：标识信号源位置，帮助用户理解信号传播
- **视觉呈现**：菱形标记，位于网格坐标 (5.5, 17.5)

### 4. 手势平移
- **目的**：允许用户探索超出屏幕范围的热力图区域
- **实现**：使用 `react-native-gesture-handler` 的 Pan 手势

## 具体技术实现

### 关键数据结构

```typescript
// 网格配置
const GRID_SIZE = 20;           // 20x20 网格
const CELL_COUNT = 400;         // 总单元格数

// 组件 Props
type FloorPlanSvgProps = {
  gridValues: number[];         // 400个 0-1 范围的信号值
  personPositions: Point[];     // 人员位置坐标数组
  size?: number;                // SVG 尺寸（默认 320）
  style?: ViewStyle;            // 容器样式
};

// 坐标点
type Point = { x: number; y: number };
```

### 关键流程

#### 1. 数据规范化流程 (`normalizeGrid`)
```
输入: gridValues (任意长度的 number 数组)
  ↓
创建 400 个元素的数组，初始填充 0
  ↓
遍历输入值，使用 clamp01 限制到 [0, 1] 范围
  ↓
处理 NaN/非数字值，默认为 0
  ↓
输出: 规范化的 400 元素数组
```

#### 2. 动画更新流程
```
gridValues prop 变化
  ↓
useEffect 触发
  ↓
保存当前值为 previousValues
  ↓
设置新值为 targetValues
  ↓
重置 progress 为 0
  ↓
启动 withTiming 动画到 1（500ms）
  ↓
useDerivedValue 计算插值
  ↓
values.value = interpolated (每帧更新)
  ↓
Cell 组件通过 useAnimatedProps 响应变化
```

#### 3. 颜色计算流程 (`colorToRgba`)
```
输入: 0-1 范围的值
  ↓
调用 valueToColor(value) 获取 [r, g, b] (0-1 范围)
  ↓
转换为 0-255 整数
  ↓
输出: rgba(r, g, b, 1) 字符串
```

### 核心算法

#### 动画插值算法
```typescript
useDerivedValue(() => {
  const interpolated = new Array(CELL_COUNT).fill(0);
  const from = previousValues.value;
  const to = targetValues.value;
  const p = progress.value;  // 0-1 动画进度

  for (let i = 0; i < CELL_COUNT; i += 1) {
    const start = from[i] ?? 0;
    const end = to[i] ?? 0;
    interpolated[i] = start + (end - start) * p;  // 线性插值
  }
  values.value = interpolated;
});
```

#### 单元格位置计算
```typescript
const cellSize = size / GRID_SIZE;
const x = (index % GRID_SIZE) * cellSize;        // 列位置
const y = Math.floor(index / GRID_SIZE) * cellSize;  // 行位置
```

#### 人员标记位置计算
```typescript
const cx = (Math.max(0, Math.min(GRID_SIZE - 1, point.x)) + 0.5) * cellSize;
const cy = (Math.max(0, Math.min(GRID_SIZE - 1, point.y)) + 0.5) * cellSize;
const radius = Math.max(2.8, cellSize * 0.22);
```

## 关键代码路径与文件引用

### 内部依赖
| 路径 | 用途 |
|------|------|
| `@/theme/colors` | 主题颜色（accent, border 等） |
| `@/theme/spacing` | 间距常量 |
| `@/utils/colorMap` | valueToColor 颜色映射函数 |

### 外部库依赖
| 库 | 用途 |
|----|----|
| `react-native-svg` | SVG 渲染（Svg, Circle, Polygon, Rect） |
| `react-native-reanimated` | 高性能动画（useSharedValue, useAnimatedProps, withTiming） |
| `react-native-gesture-handler` | 手势处理（Gesture.Pan） |

### 调用关系
```
ZonesScreen/index.tsx
  ↓ 导入并渲染
FloorPlanSvg
  ↓ 导入
├── Cell (内部组件)
├── RouterMarker (内部组件)
├── valueToColor (@/utils/colorMap)
├── colors (@/theme/colors)
└── spacing (@/theme/spacing)
```

### 被调用方
- `ZonesScreen/index.tsx`：作为主可视化组件使用

## 依赖与外部交互

### Props 接口
| Prop | 类型 | 必需 | 描述 |
|------|------|------|------|
| gridValues | number[] | 是 | 400个信号强度值（0-1） |
| personPositions | Point[] | 是 | 人员位置坐标数组 |
| size | number | 否 | SVG 尺寸，默认 320 |
| style | ViewStyle | 否 | 容器样式 |

### 与父组件的数据流
```
ZonesScreen
  ↓ signalField (来自 poseStore)
useOccupancyGrid hook
  ↓ { gridValues, personPositions }
FloorPlanSvg
```

### 动画性能优化
- 使用 `useSharedValue` 在 UI 线程直接操作，避免 JS 线程阻塞
- `useDerivedValue` 自动管理依赖，只在值变化时重新计算
- `useAnimatedProps` 直接绑定到原生属性，无桥接开销

## 风险、边界与改进建议

### 已知风险

1. **内存占用**
   - 400 个 Cell 组件同时渲染，每个都有独立的 animated props
   - 风险：低端设备可能出现性能问题
   - 缓解：当前使用 500ms 动画，避免频繁更新

2. **手势冲突**
   - Pan 手势与 ScrollView 可能产生冲突
   - 位置：`ZonesScreen` 使用 ScrollView 包裹 FloorPlanSvg
   - 当前处理：无特殊处理，依赖系统默认行为

3. **数据越界**
   - `gridValues` 长度可能不等于 400
   - 当前处理：`normalizeGrid` 函数会截断或填充
   - 风险：数据异常时可能显示不正确的热力图

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| gridValues 为空数组 | 显示全黑网格 | 可接受 |
| gridValues 长度 > 400 | 截断多余数据 | 需警告 |
| gridValues 包含 NaN | 视为 0 | 合理 |
| personPositions 为空 | 仅显示路由器标记 | 可接受 |
| 人员坐标越界 | clamp 到 0-19 | 安全 |
| size = 0 | 渲染异常 | 需防护 |

### 改进建议

1. **性能优化**
   ```typescript
   // 建议：虚拟化渲染，只渲染可见单元格
   // 或使用 Canvas API 替代 400 个 SVG Rect
   ```

2. **数据验证**
   ```typescript
   // 建议添加开发环境警告
   if (__DEV__ && gridValues.length !== CELL_COUNT) {
     console.warn(`FloorPlanSvg: expected ${CELL_COUNT} values, got ${gridValues.length}`);
   }
   ```

3. **手势改进**
   ```typescript
   // 建议：添加边界限制，防止平移出可视区域
   .onUpdate((event) => {
     const maxTranslate = size * 0.3;
     translateX.value = clamp(panStartX.value + event.translationX, -maxTranslate, maxTranslate);
     // ...
   })
   ```

4. **可访问性**
   - 当前无屏幕阅读器支持
   - 建议：添加语义标签，描述当前 occupancy 数量

5. **颜色配置**
   - 当前颜色映射硬编码在 `valueToColor`
   - 建议：支持主题配置或色盲友好模式

### 相关测试
- 测试文件：`ui/mobile/src/__tests__/screens/ZonesScreen.test.tsx`
- FloorPlanSvg 被 mock，测试主要验证集成渲染
- 独立组件测试缺失，建议补充

### 代码质量评估
- **类型安全**：良好，所有 Props 和内部函数都有类型定义
- **可维护性**：中等，动画逻辑较复杂但注释清晰
- **性能**：需关注低端设备表现
- **可测试性**：较差，动画和 SVG 依赖难以 mock
