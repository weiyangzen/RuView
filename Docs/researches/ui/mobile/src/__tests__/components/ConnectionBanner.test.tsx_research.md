# ConnectionBanner.test.tsx 深度研究文档

## 场景与职责

`ConnectionBanner.test.tsx` 是 `ConnectionBanner` 组件的单元测试文件，位于 `ui/mobile/src/__tests__/components/` 目录下。该测试文件负责验证连接状态横幅组件的渲染行为，确保在不同连接状态下正确显示对应的文本标签。

**被测组件定位**：`ConnectionBanner` 是一个 React Native 展示型组件，用于在移动应用顶部显示当前设备的连接状态（实时流传输、模拟数据、断开连接）。

## 功能点目的

测试覆盖以下核心功能点：

1. **状态文本渲染验证**：验证三种连接状态对应的文本标签正确渲染
   - `connected` → "LIVE STREAM"
   - `disconnected` → "DISCONNECTED"
   - `simulated` → "SIMULATED DATA"

2. **组件稳定性验证**：验证组件在所有状态下都能正常挂载和卸载，不会崩溃

## 具体技术实现

### 测试框架与工具

| 技术/库 | 用途 |
|---------|------|
| Jest | 测试运行器和断言框架 |
| @testing-library/react-native | React Native 组件测试工具 |
| ThemeProvider | 主题上下文包装器，为被测组件提供主题依赖 |

### 关键测试模式

```typescript
// 主题包装器模式 - 所有测试使用统一的渲染包装
const renderWithTheme = (ui: React.ReactElement) =>
  render(<ThemeProvider>{ui}</ThemeProvider>);
```

### 测试用例详解

| 用例 | 断言 | 验证目标 |
|------|------|----------|
| renders LIVE STREAM text when connected | `getByText('LIVE STREAM').toBeTruthy()` | 连接状态文本匹配 |
| renders DISCONNECTED text when disconnected | `getByText('DISCONNECTED').toBeTruthy()` | 断开状态文本匹配 |
| renders SIMULATED DATA text when simulated | `getByText('SIMULATED DATA').toBeTruthy()` | 模拟状态文本匹配 |
| renders without crashing for each status | 循环挂载/卸载 | 组件生命周期稳定性 |

### 被测组件实现要点

**ConnectionBanner.tsx** (`ui/mobile/src/components/ConnectionBanner.tsx`):

```typescript
// 状态类型定义
type ConnectionState = 'connected' | 'simulated' | 'disconnected';

// 状态解析函数 - 核心映射逻辑
const resolveState = (status: ConnectionState) => {
  if (status === 'connected') {
    return { label: 'LIVE STREAM', backgroundColor: '#0F6B2A', textColor: '#E2FFEA' };
  }
  if (status === 'disconnected') {
    return { label: 'DISCONNECTED', backgroundColor: '#8A1E2A', textColor: '#FFE3E7' };
  }
  return { label: 'SIMULATED DATA', backgroundColor: '#9A5F0C', textColor: '#FFF3E1' };
};
```

组件特性：
- 使用 `absolute` 定位固定在屏幕顶部 (`top: 0`)
- `zIndex: 100` 确保显示在最上层
- 通过 `ThemedText` 组件渲染文本，使用 `labelMd` 预设样式
- 字母间距 2px，字重 700，增强视觉识别度

## 关键代码路径与文件引用

### 测试文件
- **当前文件**: `ui/mobile/src/__tests__/components/ConnectionBanner.test.tsx`

### 被测组件
- **实现**: `ui/mobile/src/components/ConnectionBanner.tsx`
- **依赖组件**: `ui/mobile/src/components/ThemedText.tsx`

### 主题依赖
- **ThemeProvider**: `ui/mobile/src/theme/ThemeContext.tsx`
- **颜色定义**: `ui/mobile/src/theme/colors.ts`
- **排版定义**: `ui/mobile/src/theme/typography.ts`

### 测试配置
- **Jest Setup**: `ui/mobile/jest.setup.ts`
- **Package.json**: `ui/mobile/package.json`

## 依赖与外部交互

### 直接依赖

```
ConnectionBanner.test.tsx
├── @testing-library/react-native (render, screen)
├── react
├── @/components/ConnectionBanner (被测组件)
└── @/theme/ThemeContext (主题上下文)
```

### 被测组件依赖

```
ConnectionBanner.tsx
├── react-native (StyleSheet, View)
├── @/components/ThemedText (文本组件)
└── @/theme/colors (颜色常量 - 通过 ThemedText 间接使用)
```

### 主题系统依赖链

```
ThemeContext.tsx
├── react
├── react-native (useColorScheme)
├── @/theme/colors
├── @/theme/spacing
├── @/theme/typography
└── @/stores/settingsStore (动态主题读取)
```

## 风险、边界与改进建议

### 当前风险

1. **视觉回归风险**：测试仅验证文本内容，未验证颜色、样式等视觉属性
   - 背景色、文字色错误不会触发测试失败
   - 建议：添加样式断言或截图对比测试

2. **状态覆盖不完整**：未测试边界状态值（如空字符串、null、undefined）
   - TypeScript 类型检查在编译期捕获，但运行时仍可能传入非法值

3. **主题依赖耦合**：测试依赖 ThemeProvider，若主题系统故障会导致测试误失败

### 边界情况

| 边界场景 | 当前处理 | 建议 |
|----------|----------|------|
| 非法状态值 | TypeScript 编译错误 | 添加运行时防御性检查 |
| 主题加载失败 | 使用 fallback 值 | 测试应验证降级行为 |
| 屏幕尺寸变化 | 未测试 | 添加响应式布局测试 |

### 改进建议

1. **增强测试覆盖**
   ```typescript
   // 建议添加：样式验证
   it('applies correct background color for connected status', () => {
     const { getByTestId } = renderWithTheme(<ConnectionBanner status="connected" />);
     expect(getByTestId('banner')).toHaveStyle({ backgroundColor: '#0F6B2A' });
   });
   ```

2. **添加无障碍测试**
   ```typescript
   // 验证屏幕阅读器可正确识别状态
   expect(screen.getByRole('status')).toHaveTextContent('LIVE STREAM');
   ```

3. **性能测试**
   - 测量组件渲染时间，确保不会阻塞主线程
   - 验证快速状态切换时的渲染稳定性

4. **主题隔离测试**
   - 测试在主题切换时组件是否正确更新
   - 验证深色/浅色模式下的对比度合规性

### 相关 CVE/安全考虑

- 无直接安全风险，但颜色对比度应满足 WCAG 2.1 AA 标准
- 文本标签应支持国际化（i18n），当前硬编码英文
