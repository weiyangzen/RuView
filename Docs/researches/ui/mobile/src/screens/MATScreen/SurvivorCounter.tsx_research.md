# SurvivorCounter.tsx 深度研究文档

## 场景与职责

`SurvivorCounter.tsx` 是 MAT 屏幕中的幸存者统计组件，负责展示检测到的幸存者总数及分类统计。该组件基于 START 检伤分类系统（Simple Triage and Rapid Treatment），为救援人员提供直观的伤亡分布概览。

### 核心职责
1. **总数展示**：显示检测到的幸存者总数
2. **分类统计**：按检伤分类（Immediate/Delayed/Minor/Deceased/Unknown）统计
3. **可视化标识**：使用颜色编码区分不同优先级
4. **响应式布局**：适配不同屏幕尺寸的流式布局

---

## 功能点目的

### 1. 检伤分类统计 (`getBreakdown`)
- **目的**：将幸存者数组按 `triage_status` 分组计数
- **分类标准**：
  - Immediate（立即处理）：红色，生命威胁需立即救治
  - Delayed（延迟处理）：黄色，可短暂等待
  - Minor（轻微）：绿色，可自理或轻伤
  - Deceased/Expectant（死亡/预期死亡）：黑色
  - Unknown（未知）：灰色，状态待确认

### 2. 分类标签组件 (`BreakoutChip`)
- **目的**：展示单个分类的计数
- **视觉设计**：圆角胶囊形状，颜色边框，深色背景

### 3. 响应式布局
- **目的**：适应不同屏幕宽度
- **实现**：`flexDirection: 'row'`, `flexWrap: 'wrap'`

---

## 具体技术实现

### 关键数据结构

```typescript
// 组件 Props
interface SurvivorCounterProps {
  survivors: Survivor[];
}

// 分类统计结果
type Breakdown = {
  immediate: number;
  delayed: number;
  minor: number;
  deceased: number;
  unknown: number;
};

// 芯片组件 Props
interface BreakoutChipProps {
  label: string;
  value: number;
  color: string;
}
```

### 核心算法

#### 分类统计逻辑
```typescript
const getBreakdown = (survivors: Survivor[]): Breakdown => {
  const output = {
    immediate: 0, delayed: 0, minor: 0, deceased: 0, unknown: 0
  };

  survivors.forEach((survivor) => {
    if (survivor.triage_status === TriageStatus.Immediate) {
      output.immediate += 1;
      return;
    }
    if (survivor.triage_status === TriageStatus.Delayed) {
      output.delayed += 1;
      return;
    }
    if (survivor.triage_status === TriageStatus.Minor) {
      output.minor += 1;
      return;
    }
    if (survivor.triage_status === TriageStatus.Deceased) {
      output.deceased += 1;
      return;
    }
    output.unknown += 1;  // 默认归类为 unknown
  });

  return output;
};
```

#### 芯片样式
```typescript
{
  backgroundColor: '#0D1117',           // 深色背景
  borderRadius: 999,                     // 完全圆角（胶囊形）
  borderWidth: 1,
  borderColor: `${color}55`,             // 带透明度的颜色边框
  paddingHorizontal: spacing.sm,         // 8px
  paddingVertical: 4,
  marginRight: spacing.sm,
  marginTop: spacing.sm,
}
```

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/MATScreen/SurvivorCounter.tsx`

### 依赖文件
| 路径 | 用途 |
|------|------|
| `react-native` | View 组件 |
| `@/components/ThemedText` | 主题化文本 |
| `@/theme/colors` | 颜色主题 |
| `@/theme/spacing` | 间距规范 |
| `@/types/mat` | Survivor, TriageStatus 类型 |

### 类型定义详情（来自 @/types/mat）
```typescript
interface Survivor {
  id: string;
  zone_id: string;
  x: number;
  y: number;
  depth: number;
  triage_status: TriageStatus;
  triage_color: string;
  confidence: number;
  breathing_rate: number;
  heart_rate: number;
  first_detected: string;
  last_updated: string;
  is_deteriorating: boolean;
}

enum TriageStatus {
  Immediate = 0,
  Delayed = 1,
  Minor = 2,
  Deceased = 3,
  Unknown = 4,
}
```

### 颜色映射
| 分类 | 标签 | 颜色值 | 含义 |
|------|------|--------|------|
| Immediate | Immediate | `colors.danger` (#FF4757) | 红色 - 立即处理 |
| Delayed | Delayed | `colors.warn` (#FFA502) | 黄色 - 延迟处理 |
| Minor | Minimal | `colors.success` (#2ED573) | 绿色 - 轻微伤 |
| Deceased | Expectant | `colors.textSecondary` (#94A3B8) | 灰色 - 死亡/预期死亡 |
| Unknown | Unknown | `#a0aec0` | 浅灰 - 未知 |

### 调用方
- `MATScreen/index.tsx` - 传入 survivors 数组

---

## 依赖与外部交互

### 运行时依赖
- **React Native**: View
- **主题系统**: ThemedText, colors, spacing

### 数据流
```
matStore (Zustand)
  ↓ useMatStore selector (survivors)
MATScreen (index.tsx)
  ↓ props (survivors array)
SurvivorCounter
  ↓ 计算
breakdown 统计对象
  ↓ 渲染
BreakoutChip 组件列表
```

### 主题集成
- 使用 `displayLg` 预设显示总数（32px, bold）
- 使用 `bodySm` 预设显示芯片标签（12px, regular）

---

## 风险、边界与改进建议

### 当前风险

1. **标签命名不一致**
   - 问题：代码中 `Minor` 显示为 "Minimal"，`Deceased` 显示为 "Expectant"
   - 影响：可能造成理解混淆
   - 建议：统一命名或添加注释说明

2. **硬编码颜色**
   - 问题：`#a0aec0`（Unknown 颜色）未使用主题系统
   - 建议：添加到 colors 主题或使用现有颜色

3. **性能问题 - 每次渲染重新计算**
   - 问题：`getBreakdown` 在每次渲染时重新执行
   - 影响：幸存者数量大时可能影响性能
   - 建议：使用 `useMemo` 缓存计算结果

4. **缺少零值过滤**
   - 问题：显示所有分类，即使计数为 0
   - 建议：可选过滤零值分类，减少视觉噪音

### 边界情况

1. **空数组**：显示 "0 SURVIVORS DETECTED"，所有芯片为 0
2. **大量幸存者**：布局自动换行，但可能占用过多垂直空间
3. **未知状态幸存者**：正确归类到 unknown
4. **无效 triage_status**：默认归入 unknown

### 改进建议

1. **性能优化**
   ```typescript
   const breakdown = useMemo(() => getBreakdown(survivors), [survivors]);
   ```

2. **零值过滤选项**
   ```typescript
   {breakdown.immediate > 0 && (
     <BreakoutChip label="Immediate" value={breakdown.immediate} color={colors.danger} />
   )}
   ```

3. **动画效果**
   - 数字变化时添加计数动画
   - 新幸存者检测到时高亮对应芯片

4. **可访问性**
   ```typescript
   <View accessibilityRole="summary" accessibilityLabel={`${total} survivors detected`}>
   ```

5. **国际化**
   - 标签文本需要 i18n 支持
   - 数字格式化（千分位分隔符）

6. **点击交互**
   - 点击芯片过滤列表（只显示该分类幸存者）
   - 长按显示该分类详细信息

### 测试建议
- 测试空数组渲染
- 测试各分类计数正确性
- 测试无效 triage_status 处理
- 测试大量数据性能
- 测试响应式布局

### 相关标准
- **START 检伤分类**：Simple Triage and Rapid Treatment
- **颜色标准**：国际通用的检伤分类颜色编码
  - 红色 = 立即（Immediate）
  - 黄色 = 延迟（Delayed）
  - 绿色 = 轻微（Minor）
  - 黑色 = 死亡（Deceased/Expectant）
