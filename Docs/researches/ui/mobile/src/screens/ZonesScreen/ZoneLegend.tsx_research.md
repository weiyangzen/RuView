# ZoneLegend.tsx 研究文档

## 场景与职责

`ZoneLegend.tsx` 是 RuView 移动端应用中 ZonesScreen 的辅助组件，负责渲染热力图的颜色图例（Legend）。它为用户提供颜色编码的语义解释，帮助用户理解 FloorPlanSvg 热力图中不同颜色代表的活动强度级别。

### 核心职责
1. **颜色语义映射**：将热力图颜色与文字标签关联（Quiet → Active）
2. **视觉一致性**：使用与 FloorPlanSvg 相同的颜色计算逻辑
3. **响应式布局**：水平排列，自适应屏幕宽度

## 功能点目的

### 1. 五级图例系统
- **目的**：将连续的 0-1 信号值离散化为 5 个易理解的级别
- **级别定义**：
  | 标签 | 数值 | 颜色 |
  |------|------|------|
  | Quiet | 0.0 | 蓝色 (rgb(0, 0, 255)) |
  | Low | 0.25 | 蓝绿色 |
  | Medium | 0.5 | 绿色 (rgb(0, 255, 0)) |
  | High | 0.75 | 黄绿色 |
  | Active | 1.0 | 红色 (rgb(255, 0, 0)) |

### 2. 视觉标识
- **目的**：每个级别提供统一的可视化标识
- **设计**：14x14 圆角矩形色块 + 文字标签

## 具体技术实现

### 关键数据结构

```typescript
// 图例停点定义
type LegendStop = {
  label: string;    // 显示标签
  color: string;    // rgba 颜色字符串
};

// 预定义的 5 个级别
const LEGEND_STOPS: LegendStop[] = [
  { label: 'Quiet',  color: colorToRgba(0) },      // 蓝色
  { label: 'Low',    color: colorToRgba(0.25) },   // 蓝绿
  { label: 'Medium', color: colorToRgba(0.5) },    // 绿色
  { label: 'High',   color: colorToRgba(0.75) },   // 黄绿
  { label: 'Active', color: colorToRgba(1) },      // 红色
];
```

### 颜色转换函数

```typescript
function colorToRgba(value: number): string {
  const [r, g, b] = valueToColor(value);  // 获取 [0-1] 范围的 RGB
  return `rgba(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)}, 1)`;
}
```

### 渲染结构

```
View (flexDirection: 'row', justifyContent: 'space-between')
  └── LEGEND_STOPS.map(stop =>
      View (flexDirection: 'row', alignItems: 'center', gap: 6)
        ├── View (色块: 14x14, borderRadius: 3, backgroundColor: stop.color)
        └── ThemedText (preset: 'bodySm', color: colors.textSecondary)
              └── stop.label
  )
```

## 关键代码路径与文件引用

### 内部依赖
| 路径 | 用途 |
|------|------|
| `@/components/ThemedText` | 主题化文本组件 |
| `@/theme/colors` | 主题颜色（textSecondary, border） |
| `@/theme/spacing` | 间距常量（md） |
| `@/utils/colorMap` | valueToColor 颜色映射函数 |

### 调用关系
```
ZonesScreen/index.tsx
  ↓ 导入并渲染
ZoneLegend
  ↓ 导入
├── ThemedText (@/components/ThemedText)
├── colors (@/theme/colors)
├── spacing (@/theme/spacing)
└── valueToColor (@/utils/colorMap)
```

### 颜色映射工具
- **文件**：`ui/mobile/src/utils/colorMap.ts`
- **函数**：`valueToColor(v: number): [number, number, number]`
- **算法**：
  - v < 0.5: 蓝色到绿色渐变 (r=0, g=2v, b=1-2v)
  - v >= 0.5: 绿色到红色渐变 (r=2(v-0.5), g=1-2(v-0.5), b=0)

## 依赖与外部交互

### 无 Props 设计
ZoneLegend 是一个纯展示组件，无外部 Props，所有配置内部硬编码：
- 5 个级别定义在 `LEGEND_STOPS` 常量中
- 样式通过 theme 系统获取

### 样式依赖
| 样式属性 | 来源 | 值 |
|----------|------|-----|
| 容器 marginTop | spacing.md | 12 |
| 色块尺寸 | 硬编码 | 14x14 |
| 色块圆角 | 硬编码 | 3 |
| 标签颜色 | colors.textSecondary | '#94A3B8' |
| 标签尺寸 | preset 'bodySm' | fontSize: 12 |
| 色块边框 | colors.border | '#1E293B' |

### 与 FloorPlanSvg 的关联
```
FloorPlanSvg.tsx                    ZoneLegend.tsx
     ↓                                    ↓
valueToColor(index)               valueToColor(stopValue)
     ↓                                    ↓
rgba() 单元格颜色                 rgba() 图例色块
```

两者共享相同的颜色映射逻辑，确保视觉一致性。

## 风险、边界与改进建议

### 已知风险

1. **硬编码级别**
   - 5 个级别固定，无法动态调整
   - 风险：业务需求变化时需修改代码

2. **颜色计算重复**
   - `colorToRgba` 函数与 FloorPlanSvg.tsx 中的实现重复
   - 位置：FloorPlanSvg.tsx 第 38-41 行有相同函数
   - 风险：颜色逻辑变更时需多处修改，易遗漏

3. **无国际化支持**
   - 标签硬编码为英文（'Quiet', 'Low' 等）
   - 风险：多语言支持时需重构

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| valueToColor 返回异常 | 显示异常颜色 | 依赖工具函数稳定性 |
| 屏幕宽度不足 | 自动压缩间距 | space-between 布局 |
| 深色/浅色主题 | 使用相同颜色 | 颜色映射与主题无关 |

### 改进建议

1. **代码复用**
   ```typescript
   // 建议：将 colorToRgba 提取到 utils/colorMap.ts
   // 与 valueToColor 放在一起，避免重复实现
   export function valueToRgba(v: number): string {
     const [r, g, b] = valueToColor(v);
     return `rgba(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)}, 1)`;
   }
   ```

2. **配置化级别**
   ```typescript
   // 建议：支持通过 props 自定义级别
   type ZoneLegendProps = {
     stops?: LegendStop[];
     showLabels?: boolean;
   };
   ```

3. **国际化支持**
   ```typescript
   // 建议：使用 i18n 系统
   const LEGEND_STOPS = [
     { label: t('legend.quiet'), value: 0 },
     // ...
   ];
   ```

4. **响应式优化**
   ```typescript
   // 建议：小屏幕下使用垂直布局或滚动
   <ScrollView horizontal showsHorizontalScrollIndicator={false}>
     {/* legend items */}
   </ScrollView>
   ```

5. **可访问性增强**
   ```typescript
   // 建议：添加语义标签
   <View accessibilityLabel={`${stop.label} activity level`} 
         accessibilityRole="image">
   ```

### 相关测试
- 测试文件：`ui/mobile/src/__tests__/screens/ZonesScreen.test.tsx`
- ZoneLegend 被 mock 为简单 View 组件
- 无独立单元测试，建议补充：
  - 验证 5 个级别正确渲染
  - 验证颜色计算正确性
  - 验证标签文本显示

### 代码质量评估
- **类型安全**：良好，LegendStop 类型定义清晰
- **可维护性**：中等，颜色逻辑重复
- **性能**：优秀，纯展示组件无状态
- **可测试性**：良好，无复杂依赖

### 文件大小
- 源码：54 行
- 逻辑复杂度：低
- 建议：保持简洁，重点优化代码复用
