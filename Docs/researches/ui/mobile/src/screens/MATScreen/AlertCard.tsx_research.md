# AlertCard.tsx 深度研究文档

## 场景与职责

`AlertCard.tsx` 是 MAT（移动援助工具）屏幕中的警报卡片组件，负责在移动端 UI 中以视觉化方式展示单个警报信息。该组件属于应急救援场景下的信息展示层，主要用于显示幸存者检测系统生成的各类警报，帮助救援人员快速识别优先级和关键信息。

### 核心职责
1. **警报可视化**：将警报数据转换为人类可读的卡片界面
2. **优先级标识**：通过颜色、图标和标签区分紧急程度（URGENT/HIGH/NORMAL）
3. **时间展示**：格式化显示警报创建时间
4. **信息聚合**：整合警报消息、优先级、时间等关键字段

---

## 功能点目的

### 1. 严重级别解析 (`resolveSeverity`)
- **目的**：将 `AlertPriority` 枚举值映射为 UI 展示元数据
- **映射规则**：
  - `Critical` → URGENT（红色 ‼）
  - `High` → HIGH（橙色 ⚠）
  - 其他 → NORMAL（青色 •）

### 2. 时间格式化 (`formatTime`)
- **目的**：将 ISO 时间字符串转换为本地化时间显示
- **容错处理**：对无效时间返回 "Unknown"

### 3. 卡片渲染
- **目的**：提供一致的视觉呈现，包括：
  - 深色背景 (`#111827`)
  - 优先级对应的颜色边框
  - 圆角和间距规范

---

## 具体技术实现

### 关键数据结构

```typescript
// 组件 Props
interface AlertCardProps {
  alert: Alert;  // 来自 @/types/mat 的警报类型
}

// 严重级别元数据
type SeverityMeta = {
  label: 'URGENT' | 'HIGH' | 'NORMAL';
  icon: string;   // Unicode 图标字符
  color: string;  // 主题色值
};
```

### 核心算法

#### 严重级别解析逻辑
```typescript
const resolveSeverity = (alert: Alert): SeverityMeta => {
  if (alert.priority === AlertPriority.Critical) {
    return { label: 'URGENT', icon: '‼', color: colors.danger };
  }
  if (alert.priority === AlertPriority.High) {
    return { label: 'HIGH', icon: '⚠', color: colors.warn };
  }
  return { label: 'NORMAL', icon: '•', color: colors.accent };
};
```

#### 时间格式化
```typescript
const formatTime = (value?: string): string => {
  if (!value) return 'Unknown';
  try {
    return new Date(value).toLocaleTimeString();
  } catch {
    return 'Unknown';
  }
};
```

### 样式实现

使用 React Native 内联样式（非 StyleSheet）：
- **背景**：`#111827`（surface 色）
- **边框**：`${severity.color}55`（带透明度的优先级色）
- **圆角**：10px
- **间距**：使用 `spacing.md` (12px) 和 `spacing.sm` (8px)

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/MATScreen/AlertCard.tsx`

### 依赖文件
| 路径 | 用途 |
|------|------|
| `@/components/ThemedText` | 主题化文本组件 |
| `@/theme/colors` | 颜色主题（danger, warn, accent） |
| `@/theme/spacing` | 间距规范（md, sm） |
| `@/types/mat` | Alert 类型定义和 AlertPriority 枚举 |

### 类型定义详情（来自 @/types/mat）
```typescript
interface Alert {
  id: string;
  survivor_id: string;
  priority: AlertPriority;
  title: string;
  message: string;
  recommended_action: string;
  triage_status: TriageStatus;
  location_x: number;
  location_y: number;
  created_at: string;
  priority_color: string;
}

enum AlertPriority {
  Critical = 0,
  High = 1,
  Medium = 2,
  Low = 3,
}
```

### 调用方
- `AlertList.tsx` - 作为 FlatList 的 renderItem 组件使用

---

## 依赖与外部交互

### 运行时依赖
- **React Native**: `View`, `Text` 组件
- **主题系统**: ThemedText, colors, spacing

### 数据流
```
MATScreen (index.tsx)
  ↓ props
AlertList
  ↓ props (alert item)
AlertCard
  ↓ 读取
alert 对象: { id, priority, message, created_at, ... }
```

### 主题集成
- 颜色来自 `@/theme/colors`：
  - `danger`: `#FF4757` (红色)
  - `warn`: `#FFA502` (橙色)
  - `accent`: `#32B8C6` (青色)

---

## 风险、边界与改进建议

### 当前风险

1. **类型安全**
   - 问题：`SeverityLevel` 类型与 `SeverityMeta.label` 重复定义，存在维护风险
   - 建议：统一使用 `SeverityMeta.label` 的类型推导

2. **样式硬编码**
   - 问题：背景色 `#111827` 硬编码，未使用主题系统
   - 建议：使用 `colors.surface` 保持一致性

3. **时间格式化局限**
   - 问题：仅显示时间，不显示日期，跨天警报可能产生歧义
   - 建议：根据时间差智能选择格式（今天/昨天/具体日期）

4. **图标可访问性**
   - 问题：使用 Unicode 字符作为图标，屏幕阅读器支持有限
   - 建议：配合 `accessibilityLabel` 或改用图标字体

### 边界情况

1. **空数据**：`created_at` 为空时显示 "Unknown"
2. **无效时间**：捕获异常并返回 "Unknown"
3. **未知优先级**：默认降级为 NORMAL

### 改进建议

1. **性能优化**
   - 使用 `React.memo` 避免不必要的重渲染
   - 当 alerts 数组频繁更新时尤为重要

2. **功能增强**
   - 添加点击/长按交互（查看详情、标记已读）
   - 支持优先级颜色动画（URGENT 闪烁提醒）
   - 添加相对时间显示（"5分钟前"）

3. **可访问性**
   ```typescript
   <View accessible accessibilityRole="alert" accessibilityLabel={`${severity.label} alert: ${alert.message}`}>
   ```

4. **国际化**
   - 标签文本（URGENT/HIGH/NORMAL）需要 i18n 支持
   - 时间格式应根据用户区域设置

### 测试建议
- 单元测试覆盖所有优先级级别的渲染
- 测试无效时间输入的容错
- 测试长文本消息的布局适应性
