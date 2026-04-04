# ui/mobile/src/__tests__/components 深度研究文档

> 研究范围：组件测试目录及其对应实现、依赖关系、调用链路
> 执行器：kimi | 模型：k2p5
> 生成时间：2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`ui/mobile/src/__tests__/components` 是 RuView 移动应用 UI 组件的单元测试目录，与 `ui/mobile/src/components` 源码目录一一对应。该目录包含 7 个测试文件，覆盖核心可视化组件的功能验证。

### 1.2 核心职责

| 维度 | 说明 |
|------|------|
| **测试目标** | 验证 React Native 组件的渲染行为、状态响应、边界条件处理 |
| **测试框架** | Jest + React Native Testing Library (@testing-library/react-native) |
| **Mock 策略** | react-native-svg、react-native-reanimated、react-native-webview 等原生模块 Mock |
| **主题集成** | 所有测试通过 ThemeProvider 包裹，验证主题系统兼容性 |

### 1.3 被测组件业务场景

```
┌─────────────────────────────────────────────────────────────────┐
│                        RuView 移动应用                           │
├─────────────────────────────────────────────────────────────────┤
│  VitalsScreen (生命体征)  │  ZonesScreen (区域热力图)             │
│  ├── GaugeArc (心率/呼吸)  │  ├── OccupancyGrid (占用网格)        │
│  ├── SparklineChart (RSSI) │  └── ConnectionBanner (连接状态)     │
│  ├── SignalBar (信号强度)  │                                      │
│  └── StatusDot (状态点)    │  MATScreen (灾害响应)                │
│                           │  └── ConnectionBanner                │
│  LiveScreen (实时视图)     │                                      │
│  ├── LiveHUD              │  SettingsScreen (设置)               │
│  │   └── StatusDot        │  └── SignalBar (RSSI 扫描)           │
│  └── ConnectionBanner     │                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 测试文件功能矩阵

| 测试文件 | 被测组件 | 核心功能 | 测试重点 |
|---------|---------|---------|---------|
| `ConnectionBanner.test.tsx` | ConnectionBanner | 连接状态横幅 | 三种状态文本渲染、主题兼容 |
| `GaugeArc.test.tsx` | GaugeArc | 弧形仪表盘 | SVG 渲染、渐变颜色、尺寸变化 |
| `HudOverlay.test.tsx` | HudOverlay | HUD 遮罩层 | 空文件导入验证（占位测试） |
| `OccupancyGrid.test.tsx` | OccupancyGrid | 占用网格热力图 | 400 元素数组、人员位置标记、越界处理 |
| `SignalBar.test.tsx` | SignalBar | 信号强度条 | 百分比计算、边界钳制、颜色定制 |
| `SparklineChart.test.tsx` | SparklineChart | 迷你趋势图 | 空数据、单点、等值数据、无障碍 |
| `StatusDot.test.tsx` | StatusDot | 状态指示点 | 四种状态、尺寸定制、动画状态 |

### 2.2 各组件详细功能目的

#### ConnectionBanner
- **目的**：在屏幕顶部显示实时数据连接状态
- **状态映射**：
  - `connected` → 绿色横幅 "LIVE STREAM"
  - `disconnected` → 红色横幅 "DISCONNECTED"  
  - `simulated` → 橙色横幅 "SIMULATED DATA"

#### GaugeArc
- **目的**：以弧形仪表盘形式展示生命体征数值（心率、呼吸频率）
- **特性**：
  - 270° 弧形进度显示（75% 圆周）
  - 支持单色或渐变色（color → colorTo）
  - 弹簧动画过渡（damping: 16, stiffness: 140）
  - 数值归一化与范围钳制

#### OccupancyGrid
- **目的**：20x20 网格热力图展示空间占用情况
- **特性**：
  - 400 单元格颜色插值（蓝→绿→黄→红）
  - 人员位置标记（圆形标记）
  - 500ms 颜色过渡动画
  - 数值自动钳制到 [0,1]

#### SignalBar
- **目的**：水平进度条展示信号强度百分比
- **特性**：
  - 输入值钳制到 [0,1]，显示 0%-100%
  - 250ms 宽度动画过渡
  - 可定制标签和颜色

#### SparklineChart
- **目的**：极简趋势图展示 RSSI 历史数据
- **特性**：
  - 支持空数组回退到 [0]
  - 自动计算 Y 轴范围与 padding
  - 无障碍 image 角色
  - 高度可配置

#### StatusDot
- **目的**：彩色圆点指示连接状态
- **特性**：
  - 四种状态颜色：connected(绿)、disconnected(红)、simulated(橙)、connecting(黄)
  - `connecting` 状态有脉冲缩放动画（scale 1→1.35, opacity 1→0.4）
  - 800ms 循环周期，无限重复

#### HudOverlay
- **目的**：预留的 HUD 遮罩层组件（当前为空实现）
- **现状**：文件大小为 0 字节，仅验证模块可导入

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### ConnectionState 类型
```typescript
// ui/mobile/src/components/ConnectionBanner.tsx
type ConnectionState = 'connected' | 'simulated' | 'disconnected';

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

#### GaugeArc 动画参数
```typescript
// ui/mobile/src/components/GaugeArc.tsx
const arcLength = circumference * 0.75;  // 270° 弧形
const strokeWidth = 12;

// 弹簧动画配置
progress.value = withSpring(normalized, {
  damping: 16,
  stiffness: 140,
  mass: 1,
});

// 颜色插值
strokeColor = colorTo 
  ? interpolateColor(progress.value, [0, 1], [color, colorTo]) 
  : color;
```

#### OccupancyGrid 颜色映射算法
```typescript
// ui/mobile/src/components/OccupancyGrid.tsx
const toColor = (value: number): string => {
  const clamped = Math.max(0, Math.min(1, value));
  if (clamped < 0.5) {
    const t = clamped * 2;
    r = 0;
    g = Math.round(255 * t);        // 0 → 255
    b = Math.round(255 * (1 - t));  // 255 → 0
  } else {
    const t = (clamped - 0.5) * 2;
    r = Math.round(255 * t);        // 0 → 255
    g = Math.round(255 * (1 - t));  // 255 → 0
    b = 0;
  }
  return `rgb(${r}, ${g}, ${b})`;
};
```

#### StatusDot 脉冲动画
```typescript
// ui/mobile/src/components/StatusDot.tsx
useEffect(() => {
  if (isConnecting) {
    scale.value = withRepeat(
      withSequence(
        withTiming(1.35, { duration: 800, easing: Easing.out(Easing.cubic) }),
        withTiming(1, { duration: 800, easing: Easing.in(Easing.cubic) }),
      ),
      -1,  // 无限重复
    );
    opacity.value = withRepeat(
      withSequence(
        withTiming(0.4, { duration: 800, easing: Easing.out(Easing.quad) }),
        withTiming(1, { duration: 800, easing: Easing.in(Easing.quad) }),
      ),
      -1,
    );
  }
}, [isConnecting]);
```

### 3.2 测试 Mock 配置

#### Jest 配置 (`ui/mobile/jest.config.js`)
```javascript
module.exports = {
  preset: 'jest-expo',
  setupFiles: ['<rootDir>/jest.setup.pre.js'],
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  transformIgnorePatterns: [
    'node_modules/(?!(expo|expo-.+|react-native|@react-native|react-native-webview|react-native-reanimated|react-native-svg|...)/)',
  ],
};
```

#### SVG Mock (`ui/mobile/jest.setup.ts`)
```typescript
jest.mock('react-native-svg', () => {
  const { View } = require('react-native');
  return {
    __esModule: true,
    default: View,
    Svg: View,
    Circle: View,
    G: View,
    Text: View,
    Rect: View,
    Line: View,
    Path: View,
  };
});
```

#### Reanimated Mock
```typescript
jest.mock('react-native-reanimated', () =>
  require('react-native-reanimated/mock')
);
```

### 3.3 测试工具函数

```typescript
// ui/mobile/src/__tests__/test-utils.tsx
const renderWithProviders = (
  ui: React.ReactElement,
  { withNavigation, ...options }: RenderWithProvidersOptions = {},
) => {
  return render(ui, {
    ...options,
    wrapper: withNavigation ? TestProvidersWithNavigation : TestProviders,
  });
};

// 组件测试中使用
const renderWithTheme = (ui: React.ReactElement) =>
  render(<ThemeProvider>{ui}</ThemeProvider>);
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图谱

```
ui/mobile/src/__tests__/components/
├── ConnectionBanner.test.tsx
│   └── imports: @/components/ConnectionBanner
│       └── imports: ./ThemedText → @/hooks/useTheme, @/theme/colors
├── GaugeArc.test.tsx
│   └── imports: @/components/GaugeArc
│       └── imports: react-native-svg, react-native-reanimated
├── HudOverlay.test.tsx
│   └── imports: @/components/HudOverlay (空文件)
├── OccupancyGrid.test.tsx
│   └── imports: @/components/OccupancyGrid
│       └── imports: react-native-svg, react-native-reanimated, @/theme/colors
├── SignalBar.test.tsx
│   └── imports: @/components/SignalBar
│       └── imports: ./ThemedText, @/theme/colors, react-native-reanimated
├── SparklineChart.test.tsx
│   └── imports: @/components/SparklineChart
│       └── imports: @/theme/colors
└── StatusDot.test.tsx
    └── imports: @/components/StatusDot
        └── imports: @/theme/colors, react-native-reanimated
```

### 4.2 核心源码文件路径

| 组件 | 源码路径 | 测试路径 |
|------|---------|---------|
| ConnectionBanner | `src/components/ConnectionBanner.tsx` | `src/__tests__/components/ConnectionBanner.test.tsx` |
| GaugeArc | `src/components/GaugeArc.tsx` | `src/__tests__/components/GaugeArc.test.tsx` |
| HudOverlay | `src/components/HudOverlay.tsx` | `src/__tests__/components/HudOverlay.test.tsx` |
| OccupancyGrid | `src/components/OccupancyGrid.tsx` | `src/__tests__/components/OccupancyGrid.test.tsx` |
| SignalBar | `src/components/SignalBar.tsx` | `src/__tests__/components/SignalBar.test.tsx` |
| SparklineChart | `src/components/SparklineChart.tsx` | `src/__tests__/components/SparklineChart.test.tsx` |
| StatusDot | `src/components/StatusDot.tsx` | `src/__tests__/components/StatusDot.test.tsx` |

### 4.3 调用方链路

```
ConnectionBanner
├── VitalsScreen (src/screens/VitalsScreen/index.tsx:60)
├── ZonesScreen (src/screens/ZonesScreen/index.tsx:45)
└── MATScreen (src/screens/MATScreen/index.tsx:118)

GaugeArc
├── HeartRateGauge (src/screens/VitalsScreen/HeartRateGauge.tsx:46)
└── BreathingGauge (src/screens/VitalsScreen/BreathingGauge.tsx:41)

StatusDot
└── LiveHUD (src/screens/LiveScreen/LiveHUD.tsx:66)

SparklineChart
├── VitalsScreen (src/screens/VitalsScreen/index.tsx:78)
└── MetricCard (src/screens/VitalsScreen/MetricCard.tsx:74)

SignalBar
└── 当前无活跃调用（RssiToggle 中预留）

OccupancyGrid
└── 当前无直接调用（被 FloorPlanSvg 替代）
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

```json
// ui/mobile/package.json (相关依赖)
{
  "dependencies": {
    "react": "19.2.0",
    "react-native": "0.83.2",
    "react-native-reanimated": "4.2.1",
    "react-native-svg": "15.15.3",
    "expo": "~55.0.4"
  },
  "devDependencies": {
    "@testing-library/react-native": "^13.3.3",
    "jest": "^30.2.0",
    "jest-expo": "^55.0.9"
  }
}
```

### 5.2 主题系统依赖

```typescript
// 主题上下文链
ThemeContext (src/theme/ThemeContext.tsx)
├── colors (src/theme/colors.ts)
├── typography (src/theme/typography.ts)
└── spacing (src/theme/spacing.ts)

// 颜色定义
export const colors = {
  bg: '#0A0E1A',
  surface: '#111827',
  accent: '#32B8C6',
  connected: '#2ED573',
  simulated: '#FFA502',
  disconnected: '#FF4757',
  // ... 其他颜色
};
```

### 5.3 状态管理依赖

```typescript
// PoseStore (被调用方组件使用)
export const usePoseStore = create<PoseState>((set) => ({
  connectionStatus: 'disconnected',
  isSimulated: false,
  lastFrame: null,
  rssiHistory: [],
  features: null,
  classification: null,
  signalField: null,
  // ... actions
}));
```

### 5.4 测试基础设施

| 模块 | 用途 |
|------|------|
| `jest.setup.pre.js` | 预定义全局变量，防止 Expo 运行时冲突 |
| `jest.setup.ts` | Mock AsyncStorage、WiFi、Reanimated、WebView |
| `test-utils.tsx` | 提供 ThemeProvider 包装器、导航容器 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 高风险
1. **HudOverlay 空实现**：组件文件大小为 0 字节，仅为占位符，可能导致运行时错误如果被意外调用
2. **OccupancyGrid 与 FloorPlanSvg 功能重复**：两者都实现 20x20 热力图，但 ZonesScreen 实际使用 FloorPlanSvg，OccupancyGrid 可能已废弃

#### 中风险
3. **SparklineChart 实现不完整**：当前仅渲染边框容器，内部无实际折线绘制逻辑
4. **SignalBar 无活跃调用**：组件实现完整但未被使用，可能已废弃或预留

#### 低风险
5. **SVG Mock 简化**：测试中使用 View 替代 SVG 元素，无法验证实际 SVG 渲染问题
6. **颜色硬编码**：ConnectionBanner 中使用硬编码颜色值，未使用主题系统

### 6.2 边界条件处理

| 组件 | 边界条件 | 处理方式 |
|------|---------|---------|
| GaugeArc | value 超出 [min, max] | clamp 归一化，显示钳制后的值 |
| GaugeArc | 非有限数值 | 显示 "--" |
| OccupancyGrid | values 长度 < 400 | 剩余单元格填充 0 |
| OccupancyGrid | values 包含 NaN/Infinity | 钳制为 0 |
| SignalBar | value < 0 或 > 1 | clamp01 钳制，显示 0% 或 100% |
| SparklineChart | 空数组 | 回退到 [0] |
| SparklineChart | 所有值相同 | yPadding 设为 1 防止除零 |

### 6.3 改进建议

#### 短期（立即执行）

1. **删除或实现 HudOverlay**
   ```typescript
   // 建议：如果暂时不需要，删除空文件和测试
   // 或添加基础实现
   export const HudOverlay: React.FC = () => null;
   ```

2. **统一热力图组件**
   - 评估 OccupancyGrid 和 FloorPlanSvg 的差异
   - 保留 FloorPlanSvg（支持手势交互）
   - 删除或标记 OccupancyGrid 为废弃

3. **完成 SparklineChart 实现**
   ```typescript
   // 当前仅渲染边框，应添加 SVG Path 绘制折线
   <Svg>
     <Path d={generatePath(chartData)} stroke={color} fill="none" />
   </Svg>
   ```

#### 中期（版本迭代）

4. **增强测试覆盖**
   - 添加交互测试（press、longPress）
   - 添加动画完成状态验证
   - 添加可访问性属性测试

5. **主题一致性**
   ```typescript
   // ConnectionBanner 应使用主题颜色
   const resolveState = (status: ConnectionState, theme: Theme) => ({
     backgroundColor: theme.colors[status], // 而非硬编码
   });
   ```

6. **性能优化**
   - OccupancyGrid/FloorPlanSvg 的 400 个 Cell 组件可考虑使用 react-native-skia 或原生模块优化
   - 使用 React.memo 包装 Cell 组件减少重渲染

#### 长期（架构演进）

7. **组件库抽离**
   - 将 GaugeArc、SparklineChart 等通用可视化组件抽离到独立包
   - 支持 Web/React Native 双端

8. **测试策略升级**
   - 引入视觉回归测试（Storybook + Chromatic）
   - 添加性能基准测试（渲染时间、FPS）

### 6.4 测试维护建议

```typescript
// 建议添加的测试模式

// 1. 快照测试（验证 UI 稳定性）
it('matches snapshot', () => {
  const tree = renderWithTheme(<Component />).toJSON();
  expect(tree).toMatchSnapshot();
});

// 2. 可访问性测试
it('has correct accessibility props', () => {
  const { getByRole } = renderWithTheme(<Component />);
  expect(getByRole('progressbar')).toBeTruthy();
});

// 3. 动画完成测试
it('completes animation', async () => {
  jest.useFakeTimers();
  renderWithTheme(<Component />);
  act(() => jest.advanceTimersByTime(500));
  // 验证动画后状态
});
```

---

## 7. 附录

### 7.1 目录结构

```
ui/mobile/src/
├── components/                    # 被测组件源码
│   ├── ConnectionBanner.tsx
│   ├── GaugeArc.tsx
│   ├── HudOverlay.tsx            # 空文件
│   ├── OccupancyGrid.tsx
│   ├── SignalBar.tsx
│   ├── SparklineChart.tsx
│   ├── StatusDot.tsx
│   └── ... (其他组件)
├── __tests__/
│   ├── components/               # 本研究目录
│   │   ├── ConnectionBanner.test.tsx
│   │   ├── GaugeArc.test.tsx
│   │   ├── HudOverlay.test.tsx
│   │   ├── OccupancyGrid.test.tsx
│   │   ├── SignalBar.test.tsx
│   │   ├── SparklineChart.test.tsx
│   │   └── StatusDot.test.tsx
│   ├── screens/                  # 屏幕测试
│   ├── hooks/                    # Hook 测试
│   ├── services/                 # 服务测试
│   ├── stores/                   # 状态测试
│   └── utils/                    # 工具测试
├── theme/                        # 主题系统
├── screens/                      # 屏幕组件（调用方）
└── stores/                       # 状态管理
```

### 7.2 测试执行命令

```bash
# 执行所有测试
cd ui/mobile && npm test

# 执行特定组件测试
npm test -- ConnectionBanner.test.tsx

# 带覆盖率报告
npm test -- --coverage

# 监视模式
npm test -- --watch
```

---

*文档结束*
