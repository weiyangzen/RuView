# StatusBadge.tsx 组件研究文档

## 场景与职责

`StatusBadge.tsx` 是 RuView Desktop 应用中的通用状态指示组件，用于可视化展示系统组件的健康状态。该组件采用徽章（Badge）形式，通过颜色编码和发光效果直观传达在线、离线、降级等状态信息。

**主要使用场景：**
- 节点列表中的健康状态展示（`Nodes.tsx`）
- 仪表板节点卡片的状态指示（`Dashboard.tsx`）
- 服务器运行状态显示
- 任何需要状态可视化的 UI 场景

**核心职责：**
- 将 `HealthStatus` 类型转换为视觉表示
- 提供统一的状态颜色编码（在线=绿色，离线=红色，降级=黄色，未知=灰色）
- 支持多种尺寸以适应不同布局需求
- 通过发光效果增强视觉层次（在线状态强发光，降级状态弱发光）

## 功能点目的

### 1. 状态颜色编码
- **目的**：建立直观的状态-颜色映射关系
- **映射表**：
  | 状态 | 颜色变量 | 视觉含义 |
  |------|----------|----------|
  | online | `--status-online` (#3fb950) | 正常运行 |
  | offline | `--status-error` (#f85149) | 故障/不可用 |
  | degraded | `--status-warning` (#d29922) | 性能下降 |
  | unknown | `--text-muted` (#484f58) | 状态未知 |

### 2. 发光效果
- **目的**：增强在线状态的视觉突出性
- **实现**：CSS box-shadow 发光
- **差异化**：
  - online：双层强发光（4px + 8px 模糊）
  - degraded：单层弱发光（4px 模糊）
  - offline/unknown：无发光

### 3. 尺寸适配
- **目的**：适应不同容器的空间约束
- **尺寸选项**：
  - sm（默认）：适合表格行、紧凑布局
  - md：适合卡片、详情面板
  - lg：适合仪表板、突出显示

### 4. 标签本地化
- **目的**：将技术状态值转换为用户友好的显示文本
- **映射**：online → "Online", offline → "Offline" 等

## 具体技术实现

### 关键数据结构

```typescript
// 来自 types.ts 的健康状态类型
type HealthStatus = "online" | "offline" | "degraded" | "unknown";

// 组件 Props 接口
interface StatusBadgeProps {
  status: HealthStatus;    // 健康状态值
  size?: "sm" | "md" | "lg";  // 尺寸变体，默认 "sm"
}
```

### 样式配置表

#### 状态样式映射
```typescript
const STATUS_STYLES: Record<HealthStatus, { color: string; label: string }> = {
  online:   { color: "var(--status-online)",  label: "Online" },
  offline:  { color: "var(--status-error)",   label: "Offline" },
  degraded: { color: "var(--status-warning)", label: "Degraded" },
  unknown:  { color: "var(--text-muted)",     label: "Unknown" },
};
```

#### 尺寸样式映射
```typescript
const SIZE_STYLES: Record<string, { fontSize: number; padding: string; dot: number }> = {
  sm: { fontSize: 11, padding: "2px 8px",  dot: 6 },   // 小圆点 6px
  md: { fontSize: 13, padding: "4px 12px", dot: 8 },   // 中圆点 8px
  lg: { fontSize: 15, padding: "6px 16px", dot: 10 },  // 大圆点 10px
};
```

### 发光效果实现

```typescript
// 状态指示圆点的发光效果
<span
  style={{
    boxShadow: status === "online"
      ? `0 0 4px ${color}, 0 0 8px ${color}`  // 在线：双层发光
      : status === "degraded"
        ? `0 0 4px ${color}`                   // 降级：单层发光
        : "none",                              // 其他：无发光
  }}
/>
```

### 布局结构

```
┌─────────────────────────┐
│ ●  Online               │  ← 圆点指示器 + 文本标签
│                         │
│ 结构：                   │
│ <span>                  │
│   <span/>  ← 状态圆点    │
│   "Online" ← 标签文本    │
│ </span>                 │
└─────────────────────────┘
```

### 样式细节

```typescript
// 徽章容器样式
{
  display: "inline-flex",      // 行内弹性布局
  alignItems: "center",        // 垂直居中
  gap: 6,                      // 圆点与文本间距
  color,                       // 状态对应颜色
  fontSize: s.fontSize,        // 尺寸对应字号
  fontWeight: 600,             // 半粗体
  fontFamily: "var(--font-sans)",
  padding: s.padding,          // 尺寸对应内边距
  borderRadius: 9999,          // 完全圆角（胶囊形）
  lineHeight: 1,               // 紧凑行高
  whiteSpace: "nowrap",        // 禁止换行
  background: "rgba(255, 255, 255, 0.04)",  // 微透明背景
}

// 状态圆点样式
{
  width: s.dot,                // 尺寸对应直径
  height: s.dot,
  borderRadius: "50%",         // 圆形
  backgroundColor: color,      // 状态对应颜色
  flexShrink: 0,               // 禁止收缩
}
```

## 关键代码路径与文件引用

### 组件定义文件
- **当前文件**：`rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/components/StatusBadge.tsx`

### 依赖文件
| 路径 | 用途 |
|------|------|
| `../types` | 导入 `HealthStatus` 类型定义 |
| `../design-system.css` | CSS 变量主题定义 |

### 调用方文件
| 路径 | 使用场景 |
|------|----------|
| `../pages/Nodes.tsx` | 节点表格中的状态列（第191行） |
| `../pages/Dashboard.tsx` | 节点卡片和统计面板（第125行、334行） |

### 类型定义文件
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/types.ts`（第11行 HealthStatus 类型）

## 依赖与外部交互

### 内部依赖

1. **类型系统**
   - 路径：`../types.ts`
   - 导入：`HealthStatus` 联合类型

2. **设计系统**
   - 路径：`../design-system.css`
   - 依赖CSS变量：
     ```css
     --status-online:  #3fb950;   /* 绿色 */
     --status-warning: #d29922;   /* 黄色 */
     --status-error:   #f85149;   /* 红色 */
     --text-muted:     #484f58;   /* 灰色 */
     --font-sans: 'Inter', sans-serif;
     ```

### 外部交互

该组件为纯展示组件，无外部 API 调用或副作用。数据流完全通过 Props：

```
父组件
    ↓ Props: status, size?
StatusBadge
    ↓ 渲染
视觉徽章
```

### 使用示例

```typescript
// 基础使用（默认小尺寸）
<StatusBadge status="online" />

// 指定尺寸
<StatusBadge status="offline" size="md" />
<StatusBadge status="degraded" size="lg" />

// 在表格中使用
<td><StatusBadge status={node.health} /></td>

// 在卡片中使用
<div>
  <span>{node.hostname}</span>
  <StatusBadge status={node.health} size="sm" />
</div>
```

## 风险、边界与改进建议

### 已知风险

1. **硬编码样式值**
   - **现状**：发光效果的模糊半径（4px, 8px）和间距值硬编码
   - **风险**：与设计系统不一致，难以全局调整
   - **建议**：提取为 CSS 变量或配置常量

2. **无加载/过渡状态**
   - **现状**：状态切换时无过渡动画
   - **建议**：添加颜色过渡动画提升体验

3. **颜色对比度**
   - **现状**：黄色警告色（#d29922）在浅色背景上可能对比度不足
   - **建议**：进行可访问性审核，确保 WCAG 合规

### 边界情况

| 场景 | 当前行为 | 评估 |
|------|----------|------|
| status = "online", size = "sm" | 正常渲染 | ✅ |
| status = "unknown" | 显示灰色 "Unknown" | ✅ |
| 无效的 status 值 | TypeScript 编译错误 | ✅ 类型安全 |
| size 未指定 | 使用默认值 "sm" | ✅ |
| 容器宽度不足 | 文本可能溢出（whiteSpace: nowrap） | ⚠️ 需要父容器处理 |

### 改进建议

1. **添加过渡动画**
   ```typescript
   style={{
     transition: "color 0.2s ease, background-color 0.2s ease",
     // 圆点添加颜色过渡
   }}
   ```

2. **支持更多变体**
   ```typescript
   interface StatusBadgeProps {
     status: HealthStatus;
     size?: "sm" | "md" | "lg";
     variant?: "default" | "outline" | "solid";  // 新增
     animated?: boolean;  // 脉冲动画
   }
   ```

3. **脉冲动画效果（在线状态）**
   ```typescript
   // 添加 pulse 动画
   const pulseAnimation = status === "online" && animated
     ? "pulse 2s infinite"
     : undefined;
   
   // CSS
   @keyframes pulse {
     0%, 100% { opacity: 1; }
     50% { opacity: 0.6; }
   }
   ```

4. **图标支持**
   ```typescript
   // 可选：用图标替代/补充圆点
   const STATUS_ICONS = {
     online: <CheckIcon />,
     offline: <XIcon />,
     degraded: <AlertIcon />,
     unknown: <QuestionIcon />,
   };
   ```

5. **工具提示支持**
   ```typescript
   <span title={`Status: ${label}`}>
     {/* 徽章内容 */}
   </span>
   ```

6. **React.memo 优化**
   ```typescript
   export const StatusBadge = React.memo(function StatusBadge({
     status,
     size = "sm",
   }: StatusBadgeProps) {
     // ...
   });
   ```

7. **CSS 变量化**
   ```typescript
   // 将硬编码值提取
   const GLOW_INTENSITY = {
     online: { inner: "4px", outer: "8px" },
     degraded: { inner: "4px", outer: null },
   };
   ```

### 可访问性改进

```typescript
// 添加 ARIA 属性
<span
  role="status"
  aria-live="polite"
  aria-label={`Status: ${label}`}
>
  <span aria-hidden="true" /> {/* 圆点装饰性，隐藏于屏幕阅读器 */}
  {label}
</span>
```

### 测试建议

```typescript
describe('StatusBadge', () => {
  it('renders correct label for each status');
  it('applies correct color for each status');
  it('renders correct size based on size prop');
  it('applies glow effect for online status');
  it('applies reduced glow for degraded status');
  it('has no glow for offline status');
  it('uses default size when size prop not provided');
  it('renders with circular dot indicator');
});
```

### 设计系统一致性

当前组件与 `design-system.css` 中的 `.status-dot` 类有功能重叠：

```css
/* design-system.css 中已有 */
.status-dot--online {
  background: var(--status-online);
  box-shadow: 0 0 6px rgba(63, 185, 80, 0.5), 0 0 12px rgba(63, 185, 80, 0.2);
}
```

**建议**：考虑统一使用 CSS 类或保持组件内联样式的灵活性。组件方式更适合动态尺寸和 React 生态，CSS 类更适合静态场景。
