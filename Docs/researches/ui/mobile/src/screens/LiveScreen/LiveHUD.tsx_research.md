# LiveHUD.tsx 研究文档

## 场景与职责

`LiveHUD.tsx` 是 WiFi-DensePose 移动端应用的 **实时状态平视显示组件**，在 LiveScreen 的 3D 渲染器之上叠加显示关键的感知系统状态信息。该组件采用 React Native Reanimated 实现流畅的动画效果，提供可折叠的面板交互。

### 核心职责
1. **状态可视化**: 显示连接状态、FPS、RSSI、置信度等关键指标
2. **模式指示**: 通过 ModeBadge 显示当前工作模式（LIVE/SIM/RSSI）
3. **交互控制**: 支持点击切换面板显示/隐藏
4. **主题一致**: 使用应用统一的配色和排版系统

---

## 功能点目的

### 1. 状态指示系统
- **连接状态**: 使用 StatusDot 组件显示连接/模拟/连接中/断开状态
- **FPS 显示**: 实时显示 3D 渲染器的帧率
- **RSSI 显示**: 显示 WiFi 信号强度（dBm）
- **置信度**: 显示人体检测置信度百分比
- **人数统计**: 显示检测到的人数

### 2. 可折叠面板
- **目的**: 减少 UI 对 3D 视图的遮挡
- **实现**: 使用 Reanimated 的 `useSharedValue` 和 `withTiming` 实现 220ms 淡入淡出动画
- **交互**: 点击屏幕任意位置切换面板显示状态

### 3. 模式徽章
- **LIVE 模式**: 绿色，表示实时数据流
- **SIM 模式**: 橙色，表示模拟数据
- **RSSI 模式**: 黄色，表示仅 RSSI 数据（无 CSI）

---

## 具体技术实现

### 关键数据结构

```typescript
// 连接状态类型
 type ConnectionStatus = 'disconnected' | 'connecting' | 'connected' | 'simulated';

// Live 模式类型
type LiveMode = 'LIVE' | 'SIM' | 'RSSI';

// 组件 Props
interface LiveHUDProps {
  rssi?: number;                    // WiFi 信号强度
  connectionStatus: ConnectionStatus;
  fps: number;                      // 帧率
  confidence: number;               // 检测置信度 0-1
  personCount: number;              // 检测到的人数
  mode: LiveMode;                   // 当前模式
}
```

### 状态映射表

```typescript
// 连接状态文本映射
const statusTextMap: Record<ConnectionStatus, string> = {
  connected: 'Connected',
  simulated: 'Simulated',
  connecting: 'Connecting',
  disconnected: 'Disconnected',
};

// StatusDot 状态映射（连接中动画效果）
const statusDotStatusMap: Record<ConnectionStatus, StatusDotStatus> = {
  connected: 'connected',
  simulated: 'simulated',
  connecting: 'connecting',  // 触发脉冲动画
  disconnected: 'disconnected',
};
```

### 动画实现

```typescript
// 共享值
const panelAlpha = useSharedValue(1);  // 面板透明度

// 切换面板
const togglePanel = useCallback(() => {
  const next = !panelVisible;
  setPanelVisible(next);
  panelAlpha.value = withTiming(next ? 1 : 0, { duration: 220 });
}, [panelAlpha, panelVisible]);

// 动画样式
const animatedPanelStyle = useAnimatedStyle(() => ({
  opacity: panelAlpha.value,
}));
```

### 布局结构

```
Pressable (全屏点击区域)
└── Animated.View (可动画面板)
    ├── topLeft: 应用标题 "WiFi-DensePose"
    ├── topRight: 状态指示器 + FPS
    │       ├── StatusDot (颜色状态)
    │       └── 状态文本
    └── bottomPanel (底部信息面板)
            ├── bottomCell: RSSI 数值
            ├── bottomCell: ModeBadge
            └── bottomCellRight: 置信度 + 人数
```

### 样式系统

```typescript
// 底部面板样式
bottomPanel: {
  position: 'absolute',
  left: spacing.sm, right: spacing.sm, bottom: spacing.sm,
  minHeight: 72,
  borderRadius: 12,
  backgroundColor: 'rgba(10,14,26,0.72)',  // 半透明深色背景
  borderWidth: 1,
  borderColor: 'rgba(50,184,198,0.35)',     // 强调色边框
  // ...
}
```

---

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/ui/mobile/src/screens/LiveScreen/LiveHUD.tsx` (164 行)

### 依赖组件

| 文件路径 | 用途 |
|----------|------|
| `@/components/StatusDot` | 状态指示圆点（带动画） |
| `@/components/ModeBadge` | 模式徽章（LIVE/SIM/RSSI） |
| `@/components/ThemedText` | 主题文本组件 |
| `@/utils/formatters` | `formatRssi`, `formatConfidence` |
| `@/theme` | `colors`, `spacing` |

### 依赖类型

| 文件路径 | 用途 |
|----------|------|
| `@/types/sensing` | `ConnectionStatus` 类型 |

### 调用方

| 文件路径 | 调用方式 |
|----------|----------|
| `LiveScreen/index.tsx` | `<LiveHUD {...props} />` |

### 相关测试

| 文件路径 | 说明 |
|----------|------|
| `ui/mobile/src/__tests__/screens/LiveScreen.test.tsx` | 集成测试（间接覆盖） |

---

## 依赖与外部交互

### NPM 依赖

```json
{
  "react-native-reanimated": "~3.10.0"
}
```

### 工具函数

```typescript
// formatters.ts
export function formatRssi(v: number | null | undefined): string {
  if (typeof v !== 'number' || !Number.isFinite(v)) {
    return '-- dBm';
  }
  return `${Math.round(v)} dBm`;
}

export function formatConfidence(v: number | null | undefined): string {
  if (typeof v !== 'number' || !Number.isFinite(v)) {
    return '--';
  }
  const normalized = v > 1 ? v / 100 : v;  // 支持 0-100 和 0-1 两种输入
  return `${Math.round(Math.max(0, Math.min(1, normalized)) * 100)}%`;
}
```

### 主题系统

```typescript
// colors.ts
export const colors = {
  bg: '#0A0E1A',
  accent: '#32B8C6',
  textPrimary: '#E2E8F0',
  connected: '#2ED573',
  simulated: '#FFA502',
  disconnected: '#FF4757',
  // ...
};

// spacing.ts
export const spacing = {
  xs: 4, sm: 8, md: 12, lg: 16, xl: 20, // ...
};
```

### StatusDot 组件接口

```typescript
type StatusType = 'connected' | 'simulated' | 'disconnected' | 'connecting';

interface StatusDotProps {
  status: StatusType;
  size?: number;
  style?: ViewStyle;
}

// 特殊行为: 'connecting' 状态触发脉冲缩放动画
```

### ModeBadge 组件接口

```typescript
type Mode = 'CSI' | 'RSSI' | 'SIM' | 'LIVE';

interface ModeBadgeProps {
  mode: Mode;
}

// 每种模式有预定义的配色方案
```

---

## 风险、边界与改进建议

### 当前风险

1. **personCount 计算逻辑不完整**
   - 当前 LiveScreen 传递的是 `presence ? 1 : 0`
   - 未使用 `estimated_persons` 字段
   - **建议**: 更新 LiveScreen 以支持多人显示

2. **pointerEvents 设置**
   - `pointerEvents="none"` 使面板不接收触摸事件
   - 这可能导致面板内的按钮（如果有）无法点击
   - **当前**: 无此问题，因为面板纯展示

3. **动画性能**
   - 使用 Reanimated 性能良好
   - 但在低端设备上 220ms 动画可能卡顿
   - **建议**: 添加 `reduceMotion` 无障碍支持

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| rssi = undefined | 显示 '-- dBm' | formatRssi 处理 |
| confidence = NaN | 显示 '--' | formatConfidence 处理 |
| fps = 0 | 隐藏 FPS 显示 | 条件渲染 `{fps > 0 && ...}` |
| personCount = 0 | 显示 "People: 0" | 正常显示 |

### 改进建议

1. **无障碍支持**
   ```typescript
   // 添加屏幕阅读器支持
   <Pressable 
     accessibilityRole="button"
     accessibilityLabel={panelVisible ? "Hide HUD" : "Show HUD"}
     accessibilityHint="Double tap to toggle HUD visibility"
   >
   ```

2. **减少动画偏好**
   ```typescript
   import { AccessibilityInfo } from 'react-native';
   
   const [reduceMotion, setReduceMotion] = useState(false);
   useEffect(() => {
     AccessibilityInfo.isReduceMotionEnabled().then(setReduceMotion);
   }, []);
   
   panelAlpha.value = withTiming(next ? 1 : 0, { 
     duration: reduceMotion ? 0 : 220 
   });
   ```

3. **多人显示增强**
   ```typescript
   // 当人数 > 1 时改变颜色提示
   <ThemedText 
     preset="bodySm" 
     color={personCount > 1 ? 'accent' : 'textPrimary'}
   >
     People: {personCount}
   </ThemedText>
   ```

4. **历史趋势指示**
   - 添加 RSSI 历史趋势小图表
   - 使用 Sparkline 组件显示最近 10 个值

5. **测试覆盖**
   ```typescript
   // 建议添加的测试
   it('toggles panel visibility on press', () => {
     const { getByTestId } = render(<LiveHUD {...props} />);
     fireEvent.press(getByTestId('hud-container'));
     // 验证动画状态
   });
   ```

### 架构关系图

```
LiveScreen/index.tsx
    └── LiveHUD
            ├── StatusDot
            │       └── Animated.View (脉冲动画)
            ├── ModeBadge
            │       └── ThemedText (样式化徽章)
            ├── ThemedText (多处)
            │       └── Text (主题样式)
            └── formatters
                    ├── formatRssi
                    └── formatConfidence
```

### 样式层次

```
StyleSheet
├── topLeft (应用标题定位)
├── topRight (状态/FPS 定位)
├── bottomPanel (主面板)
│       ├── bottomCell (RSSI + Mode)
│       └── bottomCellRight (置信度 + 人数)
├── row (水平布局)
├── bigValue (RSSI 大字体)
└── metaText (元数据样式)
```
