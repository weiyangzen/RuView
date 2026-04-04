# ui/mobile/src/components 深度研究报告

## 1. 场景与职责

### 1.1 模块定位
`ui/mobile/src/components` 是 WiFi-DensePose 移动应用的**核心 UI 组件库**，位于 React Native 应用架构的 Presentation Layer。该目录包含 12 个可复用组件，为以下业务场景提供视觉支持：

- **实时感知数据可视化**（Live Screen / Vitals Screen）
- **WiFi CSI 信号场热力图渲染**（Zones Screen）
- **灾难救援 MAT（Mission Action Team）态势显示**
- **连接状态与系统反馈**（跨所有屏幕）

### 1.2 架构层级
```
┌─────────────────────────────────────────────────────────────┐
│  Screens (页面层)                                            │
│  LiveScreen / VitalsScreen / ZonesScreen / MATScreen        │
├─────────────────────────────────────────────────────────────┤
│  Components (组件层) ← 当前研究目录                           │
│  ConnectionBanner / GaugeArc / OccupancyGrid / StatusDot    │
│  ThemedText / ThemedView / LoadingSpinner / ModeBadge       │
│  SignalBar / SparklineChart / ErrorBoundary / HudOverlay    │
├─────────────────────────────────────────────────────────────┤
│  Hooks (逻辑层)                                              │
│  usePoseStream / useTheme / useOccupancyGrid                │
├─────────────────────────────────────────────────────────────┤
│  Services (服务层)                                           │
│  ws.service / simulation.service / api.service              │
├─────────────────────────────────────────────────────────────┤
│  Stores (状态层)                                             │
│  poseStore / matStore / settingsStore                       │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 核心职责

| 组件类别 | 组件 | 职责描述 |
|---------|------|---------|
| **主题系统** | ThemedText, ThemedView | 提供统一的主题色彩、字体、间距封装 |
| **状态指示** | ConnectionBanner, StatusDot, ModeBadge | 显示连接状态、运行模式、系统健康度 |
| **数据可视化** | GaugeArc, OccupancyGrid, SignalBar, SparklineChart | 将 CSI 特征数据、生命体征、信号场转为视觉呈现 |
| **反馈交互** | LoadingSpinner, ErrorBoundary | 加载状态、错误捕获与恢复 |
| **HUD 叠加** | HudOverlay | 实时视频/3D 渲染之上的信息叠加层 |

---

## 2. 功能点目的

### 2.1 主题系统组件

#### ThemedText
- **目的**：统一文本样式，支持预设字体规格（display/label/body/mono）和主题色彩
- **关键特性**：
  - 9 种字体预设（displayXl/Lg/Md, labelLg/Md, bodyLg/Md/Sm, mono）
  - 动态主题色绑定（通过 `useTheme` Hook）
  - 支持颜色键值（ColorKey）覆盖

#### ThemedView
- **目的**：提供带主题背景色的容器组件
- **关键特性**：
  - 使用 `forwardRef` 支持 ref 转发
  - 自动绑定 `colors.bg` 作为默认背景

### 2.2 状态指示组件

#### ConnectionBanner
- **目的**：顶部全局连接状态条，三种状态可视化
- **状态映射**：
  - `connected` → 绿色 (#0F6B2A) + "LIVE STREAM"
  - `disconnected` → 红色 (#8A1E2A) + "DISCONNECTED"
  - `simulated` → 橙色 (#9A5F0C) + "SIMULATED DATA"
- **布局特性**：绝对定位顶部，zIndex: 100

#### StatusDot
- **目的**：紧凑的状态指示点，支持呼吸动画
- **动画机制**：
  - `connecting` 状态：scale 1.0→1.35→1.0（800ms 周期），opacity 1.0→0.4→1.0
  - 其他状态：静态显示，使用 `cancelAnimation` 停止动画
- **颜色映射**：从 `colors` 对象动态解析（connected/success, simulated/warn, disconnected/danger, connecting/warn）

#### ModeBadge
- **目的**：显示当前感知模式标签
- **模式类型**：CSI | RSSI | SIM | LIVE
- **样式策略**：每种模式有独立的背景色、边框色、文字色配置

### 2.3 数据可视化组件

#### GaugeArc
- **目的**：弧形仪表盘，用于心率/呼吸率等生命体征显示
- **技术特点**：
  - 使用 `react-native-svg` 绘制圆弧
  - `react-native-reanimated` 实现弹簧动画（damping: 16, stiffness: 140）
  - 支持渐变色（colorTo 参数实现插值）
  - 270° 圆弧（旋转 -135°），75% 圆周显示
- **安全处理**：`clamp` 函数限制值域，NaN/Infinity 显示为 "--"

#### OccupancyGrid
- **目的**：20×20 热力图网格，显示信号场强度分布
- **核心算法**：
  - 颜色映射：0→0.5 蓝→绿，0.5→1 绿→红（RGB 插值）
  - 动画过渡：500ms 颜色渐变（`withTiming`）
  - 人员标记：青色圆点叠加，带白色描边
- **性能优化**：
  - 使用 `useSharedValue` + `useAnimatedProps` 避免重渲染
  - 400 个 Cell 组件独立动画

#### SignalBar
- **目的**：条形进度指示器，用于信号强度百分比显示
- **动画**：250ms 宽度过渡（`withTiming`）
- **值域处理**：`clamp01` 限制 0-1 范围

#### SparklineChart
- **目的**：迷你折线图，显示 RSSI 历史趋势
- **当前实现**：占位框架，仅渲染边框容器
- **预留扩展**：数据点映射逻辑已存在但未绘制实际线条

### 2.4 反馈交互组件

#### LoadingSpinner
- **目的**：加载状态指示器
- **技术实现**：
  - SVG 双圆环：背景环（20% 透明度）+ 前景环（带 dasharray 缺口）
  - 无限旋转动画：`withRepeat` + `withTiming`（900ms/圈）
  - 动态尺寸：strokeWidth 基于 size 计算（max(4, size*0.14)）

#### ErrorBoundary
- **目的**：React 类组件错误边界，捕获子组件渲染错误
- **恢复机制**：提供 Retry 按钮，重置 `hasError` 状态
- **生命周期**：`getDerivedStateFromError` → `componentDidCatch`

### 2.5 HUD 组件

#### HudOverlay
- **目的**：实时渲染视图（WebView 3D/视频）之上的信息叠加层
- **当前状态**：空文件（0 字节），仅保留模块占位
- **相关实现**：实际 HUD 逻辑在 `screens/LiveScreen/LiveHUD.tsx`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 主题系统类型定义
```typescript
// theme/colors.ts - 20 色设计系统
export const colors = {
  bg: '#0A0E1A',           // 主背景（深蓝黑）
  surface: '#111827',      // 卡片表面
  surfaceAlt: '#1A2233',   // 替代表面
  accent: '#32B8C6',       // 主强调色（青）
  accentDim: '#1A6B73',    // 暗色强调
  danger: '#FF4757',       // 危险/断开
  warn: '#FFA502',         // 警告/模拟
  success: '#2ED573',      // 成功/连接
  textPrimary: '#E2E8F0',  // 主文字
  textSecondary: '#94A3B8',// 次级文字
  // ... 信号强度分级色彩
  signalLow: '#3B82F6',
  signalMid: '#10B981', 
  signalHigh: '#EF4444',
};

// theme/typography.ts - 9 级字体规范
export const typography = {
  displayXl: { fontSize: 48, fontWeight: '700', letterSpacing: -1 },
  displayLg: { fontSize: 32, fontWeight: '700', letterSpacing: -0.5 },
  displayMd: { fontSize: 24, fontWeight: '600' },
  labelLg: { fontSize: 16, fontWeight: '600', letterSpacing: 0.5, textTransform: 'uppercase' },
  labelMd: { fontSize: 12, fontWeight: '600', letterSpacing: 1, textTransform: 'uppercase' },
  bodyLg: { fontSize: 16, fontWeight: '400' },
  bodyMd: { fontSize: 14, fontWeight: '400' },
  bodySm: { fontSize: 12, fontWeight: '400' },
  mono: { fontFamily: Platform.OS === 'ios' ? 'Courier New' : 'monospace', fontSize: 13 },
};
```

#### 感知数据类型
```typescript
// types/sensing.ts
interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: string;
  nodes: SensingNode[];
  features: FeatureSet;
  classification: Classification;
  signal_field: SignalField;
  vital_signs?: VitalsData;
  pose_keypoints?: [number, number, number, number][];
  persons?: PersonDetection[];
}

interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  spectral_entropy: number;
}

interface SignalField {
  grid_size: [number, number, number];
  values: number[];  // 400 元素 (20×20) 归一化强度值
}
```

### 3.2 关键流程

#### WebSocket 数据流
```
ws.service.ts (连接管理)
    ↓ onmessage
JSON.parse(raw) → SensingFrame
    ↓ 遍历 listeners
usePoseStream Hook
    ↓ usePoseStore.getState().handleFrame
poseStore (Zustand)
    ↓ 更新状态
Components 订阅重渲染
```

#### OccupancyGrid 渲染流程
```
props.values (number[])
    ↓ normalizeValues()
400 元素归一化数组 [0-1]
    ↓ toColor()
RGB 颜色数组（previousColors / nextColors）
    ↓ useAnimatedProps
interpolateColor(progress, [prev, next])
    ↓ AnimatedRect
400 个独立动画单元格
    ↓ markers 叠加
人员位置圆点 + 路由器标记
```

#### GaugeArc 动画流程
```
props.value
    ↓ useMemo normalized
[0-1] 归一化值
    ↓ useEffect
withSpring(normalized, {damping: 16, stiffness: 140})
    ↓ useAnimatedProps
strokeDashoffset + interpolateColor
    ↓ AnimatedCircle
SVG 圆弧动画渲染
```

### 3.3 动画协议

所有动画基于 `react-native-reanimated` v4：

| 组件 | 动画类型 | 配置参数 | 说明 |
|------|---------|---------|------|
| GaugeArc | Spring | damping: 16, stiffness: 140, mass: 1 | 物理弹簧效果 |
| LoadingSpinner | Timing + Repeat | duration: 900ms, easing: linear | 无限旋转 |
| StatusDot (connecting) | Sequence + Repeat | 800ms 周期，in/out easing | 呼吸效果 |
| SignalBar | Timing | duration: 250ms | 平滑宽度变化 |
| OccupancyGrid | Timing | duration: 500ms | 颜色渐变过渡 |

### 3.4 颜色插值算法

```typescript
// OccupancyGrid toColor()
function toColor(value: number): string {
  const clamped = Math.max(0, Math.min(1, value));
  if (clamped < 0.5) {
    const t = clamped * 2;
    return `rgb(0, ${255*t}, ${255*(1-t)})`;  // 蓝→绿
  } else {
    const t = (clamped - 0.5) * 2;
    return `rgb(${255*t}, ${255*(1-t)}, 0)`;  // 绿→红
  }
}

// FloorPlanSvg 使用 valueToColor()
export function valueToColor(v: number): [number, number, number] {
  const clamped = Math.max(0, Math.min(1, v));
  if (clamped < 0.5) {
    return [0, clamped * 2, 1 - clamped * 2];
  }
  return [(clamped - 0.5) * 2, 1 - (clamped - 0.5) * 2, 0];
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件清单

| 文件 | 行数 | 导出 | 依赖数 |
|------|------|------|--------|
| ConnectionBanner.tsx | 70 | ConnectionBanner | 2 |
| ErrorBoundary.tsx | 66 | ErrorBoundary | 4 |
| GaugeArc.tsx | 117 | GaugeArc | 4 |
| HudOverlay.tsx | 0 | (空) | - |
| LoadingSpinner.tsx | 60 | LoadingSpinner | 4 |
| ModeBadge.tsx | 71 | ModeBadge | 3 |
| OccupancyGrid.tsx | 147 | OccupancyGrid | 5 |
| SignalBar.tsx | 62 | SignalBar | 4 |
| SparklineChart.tsx | 64 | SparklineChart | 2 |
| StatusDot.tsx | 83 | StatusDot | 2 |
| ThemedText.tsx | 28 | ThemedText | 5 |
| ThemedView.tsx | 24 | ThemedView | 3 |

### 4.2 核心依赖链

```
components/
├── ThemedText
│   └── hooks/useTheme.ts → theme/ThemeContext.tsx
├── ThemedView
│   └── hooks/useTheme.ts → theme/ThemeContext.tsx
├── ConnectionBanner
│   └── ThemedText
├── StatusDot
│   └── theme/colors.ts
├── ModeBadge
│   ├── ThemedText
│   └── theme/colors.ts
├── GaugeArc
│   └── react-native-svg, react-native-reanimated
├── OccupancyGrid
│   ├── react-native-svg, react-native-reanimated
│   └── theme/colors.ts
├── SignalBar
│   ├── ThemedText
│   ├── theme/colors.ts
│   └── react-native-reanimated
├── LoadingSpinner
│   ├── theme/colors.ts
│   ├── react-native-svg
│   └── react-native-reanimated
├── SparklineChart
│   └── theme/colors.ts
└── ErrorBoundary
    ├── ThemedText
    └── ThemedView
```

### 4.3 调用方分布

```typescript
// 被 screens 引用情况（通过 Grep 分析）

// ConnectionBanner
screens/VitalsScreen/index.tsx      import { ConnectionBanner }
screens/MATScreen/index.tsx         import { ConnectionBanner }
screens/ZonesScreen/index.tsx       import { ConnectionBanner }

// ThemedText / ThemedView
screens/*/index.tsx                 所有屏幕广泛使用
navigation/MainTabs.tsx             import { ThemedText, ThemedView }

// GaugeArc
screens/VitalsScreen/BreathingGauge.tsx   import { GaugeArc }
screens/VitalsScreen/HeartRateGauge.tsx   import { GaugeArc }

// ModeBadge / StatusDot
screens/LiveScreen/LiveHUD.tsx      import { ModeBadge, StatusDot }
screens/VitalsScreen/index.tsx      import { ModeBadge }

// LoadingSpinner
screens/LiveScreen/index.tsx        import { LoadingSpinner }

// ErrorBoundary
screens/LiveScreen/index.tsx        import { ErrorBoundary }
```

### 4.4 测试覆盖

| 组件 | 测试文件 | 覆盖率要点 |
|------|---------|-----------|
| ConnectionBanner | ConnectionBanner.test.tsx | 3 种状态文本渲染 |
| GaugeArc | GaugeArc.test.tsx | 基本渲染、min/max、渐变色、自定义尺寸 |
| OccupancyGrid | OccupancyGrid.test.tsx | 空数组、400 元素、人员位置、越界值处理 |
| SignalBar | SignalBar.test.tsx | 标签/百分比显示、负值/超界值钳制 |
| SparklineChart | SparklineChart.test.tsx | 数据点、空数组、单点、自定义颜色/高度 |
| StatusDot | StatusDot.test.tsx | 4 种状态、自定义尺寸 |
| HudOverlay | HudOverlay.test.tsx | 空模块导入验证 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

```json
// package.json 关键依赖
{
  "react-native": "0.83.2",
  "react-native-reanimated": "4.2.1",    // 动画引擎
  "react-native-svg": "15.15.3",         // SVG 渲染
  "react-native-gesture-handler": "~2.30.0", // 手势（FloorPlanSvg 使用）
  "zustand": "^5.0.11",                  // 状态管理
  "expo": "~55.0.4"
}
```

### 5.2 外部服务交互

| 服务 | 交互方式 | 相关组件 |
|------|---------|---------|
| WebSocket Sensing Server | ws.service.ts → poseStore | ConnectionBanner, StatusDot, GaugeArc 等所有数据展示组件 |
| Simulation Service | simulation.service.ts | 离线时生成模拟数据 |
| AsyncStorage | settingsStore.ts | ThemeProvider 读取主题设置 |

### 5.3 主题系统集成

```typescript
// ThemeContext.tsx 提供全局主题
const fallbackThemeValue: ThemeContextValue = {
  colors,      // 来自 colors.ts
  typography,  // 来自 typography.ts
  spacing,     // 来自 spacing.ts
  isDark: true,
};

// 动态主题模式：light | dark | system
// 通过 useColorScheme() 响应系统主题变化
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：HudOverlay 空实现
- **问题**：`HudOverlay.tsx` 为 0 字节空文件，但存在测试和导入引用
- **影响**：实际 HUD 逻辑分散在 `LiveHUD.tsx`，架构不一致
- **建议**：合并或删除空文件，统一 HUD 实现

#### 风险 2：SparklineChart 功能不完整
- **问题**：仅渲染边框容器，未实现实际折线绘制
- **影响**：RSSI 历史趋势无法直观展示
- **代码位置**：`SparklineChart.tsx:36-61`
- **建议**：集成 `victory-native` 或自定义 SVG Path 实现

#### 风险 3：OccupancyGrid 性能瓶颈
- **问题**：400 个独立 AnimatedRect 组件，每帧更新
- **影响**：低端设备可能出现掉帧
- **建议**：考虑使用 Canvas 或纹理渲染替代 400 个独立节点

#### 风险 4：颜色硬编码
- **问题**：部分组件（ConnectionBanner、GaugeArc）使用硬编码颜色值
- **影响**：主题切换时颜色不一致
- **代码示例**：
  ```typescript
  // ConnectionBanner.tsx:14
  backgroundColor: '#0F6B2A',  // 应使用 colors.success
  ```

### 6.2 边界条件处理

| 组件 | 边界条件 | 处理策略 |
|------|---------|---------|
| GaugeArc | value = NaN/Infinity | 显示 "--" |
| GaugeArc | min >= max | safeSpan = 1 避免除零 |
| OccupancyGrid | values.length < 400 | 剩余填充 0 |
| OccupancyGrid | values 包含负数/>1 | clamp01 钳制 |
| SignalBar | value < 0 或 > 1 | clamp01 钳制到 0-100% |
| SparklineChart | data.length = 0 | 默认 [0] 避免崩溃 |
| SparklineChart | 所有值相同 | yPadding = 1 避免除零 |

### 6.3 改进建议

#### 建议 1：统一颜色系统
```typescript
// 当前硬编码示例
backgroundColor: '#0F6B2A'

// 建议改为
type ConnectionStateColors = {
  [K in ConnectionState]: {
    bg: keyof typeof colors;
    text: keyof typeof colors;
  }
};
```

#### 建议 2：SparklineChart 完整实现
```typescript
// 使用 victory-native 或自定义 SVG Path
import { VictoryLine, VictoryChart } from 'victory-native';

// 或纯 SVG 实现
<Svg>
  <Path d={generatePath(data)} stroke={color} fill="none" />
</Svg>
```

#### 建议 3：组件文档与 Storybook
- 当前无组件级文档
- 建议添加 Storybook React Native 用于组件独立开发和测试

#### 建议 4：无障碍支持增强
```typescript
// 当前仅 SparklineChart 有 accessibilityRole
// 建议为所有状态组件添加：
<StatusDot 
  status={status} 
  accessibilityLabel={`Connection ${status}`}
  accessibilityRole="image"
/>
```

#### 建议 5：删除/合并冗余组件
- `HudOverlay`（空文件）→ 删除或合并 `LiveHUD` 逻辑
- `OccupancyGrid` 与 `FloorPlanSvg` 功能重叠 → 考虑统一

### 6.4 测试改进

| 组件 | 当前测试 | 缺失测试 |
|------|---------|---------|
| ThemedText | 无 | 主题切换、预设样式 |
| ThemedView | 无 | ref 转发、主题背景 |
| LoadingSpinner | 无 | 动画状态、尺寸变化 |
| ModeBadge | 无 | 4 种模式渲染 |
| ErrorBoundary | 无 | 错误捕获、重试逻辑 |

---

## 7. 附录：文件引用速查

### 7.1 目录结构
```
ui/mobile/src/components/
├── ConnectionBanner.tsx      # 连接状态横幅
├── ErrorBoundary.tsx         # 错误边界
├── GaugeArc.tsx              # 弧形仪表盘
├── HudOverlay.tsx            # HUD 叠加层（空）
├── LoadingSpinner.tsx        # 加载动画
├── ModeBadge.tsx             # 模式标签
├── OccupancyGrid.tsx         # 20×20 热力图
├── SignalBar.tsx             # 信号条
├── SparklineChart.tsx        # 迷你折线图（占位）
├── StatusDot.tsx             # 状态指示点
├── ThemedText.tsx            # 主题文本
└── ThemedView.tsx            # 主题容器
```

### 7.2 关键常量
```typescript
// constants/simulation.ts
SIMULATION_TICK_INTERVAL_MS = 500
SIMULATION_GRID_SIZE = 20

// constants/websocket.ts
WS_PATH = '/api/v1/stream/pose'
MAX_RECONNECT_ATTEMPTS = 10
RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]

// stores/poseStore.ts
MAX_RSSI_HISTORY = 60
```

---

*研究完成时间：2026-04-05*  
*研究范围：ui/mobile/src/components/*  
*代码版本：基于当前工作目录 HEAD*
