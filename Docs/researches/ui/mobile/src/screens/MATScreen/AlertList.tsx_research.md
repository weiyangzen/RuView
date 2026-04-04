# AlertList.tsx 深度研究文档

## 场景与职责

`AlertList.tsx` 是 MAT 屏幕中的警报列表容器组件，负责管理和展示警报集合的呈现逻辑。该组件作为数据到视图的中间层，处理空状态展示和列表渲染优化。

### 核心职责
1. **列表渲染**：使用 FlatList 高效渲染大量警报卡片
2. **空状态处理**：当无警报时展示系统正常提示
3. **布局管理**：控制列表间距和滚动行为
4. **性能优化**：通过 FlatList 的虚拟化机制优化长列表性能

---

## 功能点目的

### 1. 空状态展示
- **目的**：在无警报时提供积极的系统状态反馈
- **视觉设计**：带边框的居中卡片，深灰背景
- **文案**："No alerts — system nominal"

### 2. 列表渲染
- **目的**：高效展示可变数量的警报
- **技术选型**：使用 React Native FlatList 而非 ScrollView
- **原因**：FlatList 提供虚拟化、懒加载和内存优化

### 3. 滚动优化
- `showsVerticalScrollIndicator={false}`：隐藏滚动条保持界面简洁
- `removeClippedSubviews={false}`：保留离屏视图（权衡内存与快速滚动体验）

---

## 具体技术实现

### 关键数据结构

```typescript
// 组件 Props
interface AlertListProps {
  alerts: Alert[];  // 来自父组件的警报数组
}
```

### 渲染逻辑

```typescript
export const AlertList = ({ alerts }: AlertListProps) => {
  // 空状态分支
  if (alerts.length === 0) {
    return (
      <View style={emptyStateStyle}>
        <ThemedText preset="bodyMd">No alerts — system nominal</ThemedText>
      </View>
    );
  }

  // 列表渲染分支
  return (
    <FlatList
      data={alerts}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => <AlertCard alert={item} />}
      contentContainerStyle={{ paddingBottom: spacing.md }}
      showsVerticalScrollIndicator={false}
      removeClippedSubviews={false}
    />
  );
};
```

### FlatList 配置分析

| 属性 | 值 | 说明 |
|------|-----|------|
| `keyExtractor` | `item.id` | 使用警报唯一标识作为 key |
| `renderItem` | `<AlertCard alert={item} />` | 渲染单条警报卡片 |
| `contentContainerStyle` | `paddingBottom: 12` | 底部留白避免遮挡 |
| `showsVerticalScrollIndicator` | `false` | 隐藏垂直滚动条 |
| `removeClippedSubviews` | `false` | 不卸载离屏视图 |

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/MATScreen/AlertList.tsx`

### 依赖文件
| 路径 | 用途 |
|------|------|
| `react-native` | FlatList, View 组件 |
| `@/components/ThemedText` | 主题化文本 |
| `@/theme/colors` | 边框颜色 |
| `@/theme/spacing` | 间距规范 |
| `@/types/mat` | Alert 类型 |
| `./AlertCard` | 单条警报卡片组件 |

### 调用方
- `MATScreen/index.tsx` - 主屏幕组件传入 alerts 数据

### 数据流
```
matStore (Zustand)
  ↓ useMatStore selector
MATScreen (index.tsx)
  ↓ props (alerts array)
AlertList
  ↓ props (single alert)
AlertCard
```

---

## 依赖与外部交互

### 运行时依赖
- **React Native**: FlatList, View
- **主题系统**: ThemedText, colors, spacing
- **子组件**: AlertCard

### 样式规范

#### 空状态样式
```typescript
{
  alignItems: 'center',
  justifyContent: 'center',
  padding: spacing.md,      // 12px
  borderWidth: 1,
  borderColor: colors.border, // #1E293B
  borderRadius: 12,
  backgroundColor: '#111827', // surface 色
}
```

---

## 风险、边界与改进建议

### 当前风险

1. **removeClippedSubviews 设置**
   - 问题：设为 `false` 会保留所有视图在内存中
   - 影响：警报数量极多时（>1000）可能导致内存压力
   - 建议：根据实际数据量评估，或提供分页加载

2. **缺少列表优化配置**
   - 问题：未设置 `initialNumToRender`、`maxToRenderPerBatch` 等
   - 影响：初始渲染和滚动性能可能不理想
   - 建议：添加性能优化参数

3. **无滚动位置保持**
   - 问题：新警报添加到列表顶部时，用户视图会跳动
   - 建议：使用 `maintainVisibleContentPosition` 或手动控制滚动

4. **缺少列表操作**
   - 问题：无法删除、标记已读或排序警报
   - 建议：添加滑动操作或长按菜单

### 边界情况

1. **空数组**：正确展示空状态
2. **单条警报**：正常渲染，无异常
3. **重复 ID**：FlatList 依赖 id 作为 key，重复会导致渲染问题
4. **大量数据**：未分页，全部加载到内存

### 改进建议

1. **性能优化**
   ```typescript
   <FlatList
     initialNumToRender={10}
     maxToRenderPerBatch={10}
     windowSize={5}
     getItemLayout={(data, index) => ({
       length: ITEM_HEIGHT,
       offset: ITEM_HEIGHT * index,
       index,
     })}
   />
   ```

2. **功能增强**
   - 添加下拉刷新：检查新警报
   - 添加上拉加载：分页加载历史警报
   - 添加搜索/过滤：按优先级或时间筛选

3. **动画效果**
   - 新警报进入动画（淡入/滑入）
   - 空状态过渡动画

4. **可访问性**
   ```typescript
   <FlatList
     accessibilityRole="list"
     accessibilityLabel={`Alert list with ${alerts.length} items`}
   />
   ```

5. **代码优化**
   - 使用 `useMemo` 缓存 alerts 数组（如果父组件频繁重渲染）
   - 提取空状态为独立组件

### 测试建议
- 测试空状态渲染
- 测试长列表滚动性能
- 测试警报添加/删除时的列表更新
- 测试边界值（0, 1, 100, 1000 条警报）
