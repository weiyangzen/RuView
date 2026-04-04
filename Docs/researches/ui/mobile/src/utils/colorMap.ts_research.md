# colorMap.ts 研究文档

## 场景与职责

`colorMap.ts` 是 WiFi-DensePose 移动端 UI 的核心可视化工具模块，负责将数值（0-1 范围）映射到 RGB 颜色空间。该模块在热力图渲染、信号场可视化、区域活跃度展示等场景中发挥关键作用，为用户提供直观的视觉反馈。

主要应用场景：
- **ZoneLegend 组件**：在区域图例中展示从 Quiet 到 Active 的五个颜色梯度
- **FloorPlanSvg 组件**：将 20x20 网格的信号场数值转换为颜色填充
- **3D Gaussian Splats WebView**：在 Three.js 渲染器中实现信号场颜色映射

## 功能点目的

### `valueToColor(v: number): [number, number, number]`

将输入数值 `v` 转换为 RGB 三元组，实现蓝→绿→红的渐变映射：

| 输入值 | 输出颜色 | 含义 |
|--------|----------|------|
| 0 | `[0, 0, 1]` 纯蓝 | Quiet/低活跃度 |
| 0.25 | `[0, 0.5, 0.5]` 青色 | Low |
| 0.5 | `[0, 1, 0]` 纯绿 | Medium/中等活跃度 |
| 0.75 | `[0.5, 0.5, 0]` 黄色 | High |
| 1 | `[1, 0, 0]` 纯红 | Active/高活跃度 |

该颜色方案遵循热力图的标准语义：冷色表示低值，暖色表示高值。

## 具体技术实现

### 核心算法

```typescript
export function valueToColor(v: number): [number, number, number] {
  const clamped = Math.max(0, Math.min(1, v));  // 边界钳制

  let r: number;
  let g: number;
  let b: number;

  if (clamped < 0.5) {
    // 第一阶段：蓝(0) → 绿(0.5)
    const t = clamped * 2;  // t 范围 [0, 1]
    r = 0;
    g = t;                  // 绿色从 0 增加到 1
    b = 1 - t;              // 蓝色从 1 减少到 0
  } else {
    // 第二阶段：绿(0.5) → 红(1)
    const t = (clamped - 0.5) * 2;  // t 范围 [0, 1]
    r = t;                  // 红色从 0 增加到 1
    g = 1 - t;              // 绿色从 1 减少到 0
    b = 0;
  }

  return [r, g, b];
}
```

### 算法特点

1. **分段线性插值**：将 [0,1] 区间分为两段，每段使用线性插值
2. **边界钳制**：使用 `Math.max(0, Math.min(1, v))` 确保输入值始终在有效范围内
3. **纯函数设计**：无副作用，相同输入始终产生相同输出，便于测试和缓存
4. **归一化输出**：RGB 分量均为 [0, 1] 范围的浮点数，便于后续转换为各种颜色格式

### 颜色转换工具函数

调用方通常需要配合转换函数使用：

```typescript
// ZoneLegend.tsx / FloorPlanSvg.tsx
function colorToRgba(value: number): string {
  const [r, g, b] = valueToColor(clamp01(value));
  return `rgba(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)}, 1)`;
}
```

## 关键代码路径与文件引用

### 实现文件
- `/home/sansha/Github/RuView/ui/mobile/src/utils/colorMap.ts` - 核心实现（21 行）

### 调用方
- `/home/sansha/Github/RuView/ui/mobile/src/screens/ZonesScreen/ZoneLegend.tsx` - 区域图例颜色渲染
- `/home/sansha/Github/RuView/ui/mobile/src/screens/ZonesScreen/FloorPlanSvg.tsx` - 楼层平面图热力图
- `/home/sansha/Github/RuView/ui/mobile/src/assets/webview/gaussian-splats.html` - 3D 高斯渲染器（内嵌 JavaScript 实现）

### 测试文件
- `/home/sansha/Github/RuView/ui/mobile/src/__tests__/utils/colorMap.test.ts` - 单元测试（71 行）

测试覆盖：
- 边界值（0, 0.5, 1）的颜色验证
- 越界值钳制（-0.5, 1.5）
- 中间值插值（0.25, 0.75）
- 输出格式验证（3 元素元组）
- 所有通道范围验证 [0, 1]

## 依赖与外部交互

### 无外部依赖

该模块为纯工具函数，不依赖任何外部库或模块。

### 调用关系

```
colorMap.ts
├── ZoneLegend.tsx (import { valueToColor } from '@/utils/colorMap')
├── FloorPlanSvg.tsx (import { valueToColor } from '@/utils/colorMap')
└── gaussian-splats.html (内嵌 JavaScript 实现，非导入)
```

### 类型定义

返回类型 `[number, number, number]` 为 TypeScript 元组类型，表示 RGB 三个分量。

## 风险、边界与改进建议

### 当前风险

1. **颜色空间限制**：当前仅支持蓝-绿-红渐变，无法自定义配色方案
2. **硬编码分段点**：0.5 分段点固定，无法调整颜色过渡位置
3. **无 Alpha 通道**：需要调用方自行处理透明度
4. **WebView 重复实现**：`gaussian-splats.html` 中内嵌了相同的 JavaScript 实现，存在代码重复

### 边界情况

| 输入 | 行为 | 测试覆盖 |
|------|------|----------|
| `v < 0` | 钳制为 0（蓝色） | ✅ |
| `v > 1` | 钳制为 1（红色） | ✅ |
| `NaN` | `Math.min/max` 返回 NaN，输出 `[NaN, NaN, NaN]` | ❌ |
| `Infinity` | 钳制为 1（红色） | 间接覆盖 |
| `null/undefined` | 运行时错误 | ❌ |

### 改进建议

1. **添加 NaN 处理**：
```typescript
export function valueToColor(v: number): [number, number, number] {
  if (!Number.isFinite(v)) {
    return [0.5, 0.5, 0.5]; // 灰色表示无效值
  }
  // ...
}
```

2. **支持自定义颜色映射**：
```typescript
export interface ColorStop {
  value: number;
  color: [number, number, number];
}

export function valueToColorWithStops(v: number, stops: ColorStop[]): [number, number, number] {
  // 支持任意颜色停止点
}
```

3. **统一 WebView 实现**：
   - 考虑通过 React Native WebView 的 `injectedJavaScript` 方式注入共享代码
   - 或构建时复制 `colorMap.ts` 转译后的代码到 HTML 文件

4. **添加 Alpha 通道支持**：
```typescript
export function valueToColorWithAlpha(v: number, alpha: number): [number, number, number, number] {
  const [r, g, b] = valueToColor(v);
  return [r, g, b, Math.max(0, Math.min(1, alpha))];
}
```

5. **性能优化**：
   - 对于高频调用场景（如 60fps 动画），可考虑预计算查找表（LUT）
   - 256 级 LUT 可将计算开销降至 O(1)
