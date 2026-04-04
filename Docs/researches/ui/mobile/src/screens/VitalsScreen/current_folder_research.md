# VitalsScreen 深度研究文档

## 1. 场景与职责

### 1.1 功能定位

VitalsScreen 是 WiFi DensePose 移动应用的核心生命体征监测界面，位于底部导航栏的 "Vitals" 标签页。该屏幕负责可视化展示从 WiFi CSI（Channel State Information）感知系统获取的人体生命体征数据，包括：

- **呼吸频率监测**：显示实时呼吸速率（BPM）
- **心率代理监测**：基于运动频带和呼吸频带估算的心率代理值
- **信号特征展示**：RSSI 历史、方差、运动频带功率、呼吸频带功率、谱熵等
- **人员状态分类**：展示人员存在状态（缺席/静止存在/活跃）及置信度

### 1.2 用户场景

1. **实时监控场景**：救援人员通过移动设备查看受困者的生命体征状态
2. **离线模拟场景**：无网络连接时自动切换到模拟数据模式，用于演示和测试
3. **信号质量评估**：通过 RSSI 历史和各项特征指标评估感知信号质量

### 1.3 架构位置

```
App.tsx
├── RootNavigator
│   └── MainTabs (Bottom Tab Navigator)
│       ├── LiveScreen
│       ├── VitalsScreen ← 当前研究目标
│       ├── ZonesScreen
│       ├── MATScreen
│       └── SettingsScreen
```

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 优先级 |
|---------|------|--------|
| 呼吸仪表盘 (BreathingGauge) | 展示呼吸频率，范围 0-30 BPM | P0 |
| 心率代理仪表盘 (HeartRateGauge) | 展示心率估算值，范围 40-120 BPM | P0 |
| RSSI 历史图表 | 显示信号强度历史趋势 | P1 |
| 特征指标卡片 (MetricCard) | 展示方差、运动/呼吸频带功率、谱熵 | P1 |
| 分类状态展示 | 显示人员存在状态及置信度进度条 | P1 |
| 连接状态横幅 | 实时显示连接/模拟/断开状态 | P0 |

### 2.2 数据可视化设计

- **仪表盘**：使用弧形进度条（GaugeArc）直观展示生命体征数值
- **迷你图**：SparklineChart 展示 RSSI 历史趋势
- **卡片布局**：MetricCard 统一展示各项特征指标
- **状态徽章**：颜色编码区分不同人员状态（活跃/静止/缺席）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 数据流流程

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Sensing Server │────▶│   ws.service    │────▶│   poseStore     │
│   (WebSocket)   │     │  (单例服务)      │     │  (Zustand Store)│
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
                         ┌─────────────────┐           │
                         │  VitalsScreen   │◀──────────┘
                         │  (React组件)     │    usePoseStream()
                         └─────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│BreathingGauge │      │HeartRateGauge │      │  MetricCard   │
└───────────────┘      └───────────────┘      └───────────────┘
```

#### 3.1.2 组件渲染流程

```typescript
// 1. 组件挂载时启动 WebSocket 连接
usePoseStream() // 在组件 mount 时调用

// 2. 从全局 Store 订阅状态
const connectionStatus = usePoseStore((state) => state.connectionStatus)
const features = usePoseStore((state) => state.features)
const classification = usePoseStore((state) => state.classification)

// 3. 计算派生值
const confidence = clampPercent(classification?.confidence ?? 0)
const badgeLabel = (classification?.motion_level ?? 'ABSENT').toUpperCase()

// 4. 动画效果
const confidenceProgress = useSharedValue(0)
useEffect(() => {
  confidenceProgress.value = withSpring(confidence, { damping: 16, stiffness: 150 })
}, [confidence])
```

### 3.2 数据结构

#### 3.2.1 SensingFrame 核心数据结构

```typescript
// src/types/sensing.ts
interface SensingFrame {
  type?: string
  timestamp?: number
  source?: string
  tick?: number
  nodes: SensingNode[]           // 感知节点数据
  features: FeatureSet           // 特征集合
  classification: Classification // 分类结果
  signal_field: SignalField      // 信号场数据
  vital_signs?: VitalsData       // 生命体征数据
  pose_keypoints?: [number, number, number, number][]
  persons?: PersonDetection[]
  posture?: string
  signal_quality_score?: number
  estimated_persons?: number
}

interface FeatureSet {
  mean_rssi: number              // 平均 RSSI
  variance: number               // 方差
  motion_band_power: number      // 运动频带功率
  breathing_band_power: number   // 呼吸频带功率
  spectral_entropy: number       // 谱熵
  std?: number
  dominant_freq_hz?: number
  change_points?: number
  spectral_power?: number
}

interface Classification {
  motion_level: 'absent' | 'present_still' | 'active'
  presence: boolean
  confidence: number
}

interface VitalsData {
  breathing_bpm?: number
  hr_proxy_bpm?: number
  breathing_rate_bpm?: number
  breathing_confidence?: number
  heart_rate_bpm?: number
  heart_confidence?: number
  confidence?: number
}
```

#### 3.2.2 PoseState Store 结构

```typescript
// src/stores/poseStore.ts
interface PoseState {
  connectionStatus: ConnectionStatus  // 'disconnected' | 'connecting' | 'connected' | 'simulated'
  isSimulated: boolean
  lastFrame: SensingFrame | null
  rssiHistory: number[]               // 环形缓冲区数据（最多60个）
  features: FeatureSet | null
  classification: Classification | null
  signalField: SignalField | null
  messageCount: number
  uptimeStart: number | null
  handleFrame: (frame: SensingFrame) => void
  setConnectionStatus: (status: ConnectionStatus) => void
  reset: () => void
}
```

### 3.3 协议与通信

#### 3.3.1 WebSocket 通信协议

```typescript
// src/services/ws.service.ts
class WsService {
  // 连接端点: ws://{host}/ws/sensing
  private buildWsUrl(rawUrl: string): string {
    const parsed = new URL(rawUrl)
    const proto = parsed.protocol === 'https:' || parsed.protocol === 'wss:' ? 'wss:' : 'ws:'
    return `${proto}//${parsed.host}/ws/sensing`
  }

  // 重连策略: 指数退避 [1000, 2000, 4000, 8000, 16000]ms
  // 最大重连次数: 10 次，之后切换到模拟模式
}
```

#### 3.3.2 连接状态机

```
disconnected ──▶ connecting ──▶ connected
    │                              │
    │                              ▼
    └─────────────────────────▶ simulated
```

### 3.4 核心算法

#### 3.4.1 心率代理计算算法

```typescript
// src/screens/VitalsScreen/HeartRateGauge.tsx
const deriveHeartRate = (
  heartbeat?: number,
  motionBand?: number,
  breathingBand?: number,
): number => {
  // 优先使用服务器提供的心率值
  if (typeof heartbeat === 'number' && Number.isFinite(heartbeat)) {
    return clamp(heartbeat, HEART_MIN_BPM, HEART_MAX_BPM)
  }

  // 否则基于运动频带和呼吸频带估算
  const motionValue = typeof motionBand === 'number' && Number.isFinite(motionBand) 
    ? clamp(motionBand / MOTION_BAND_MAX, 0, 1) 
    : 0
  const breathValue = typeof breathingBand === 'number' && Number.isFinite(breathingBand) 
    ? clamp(breathingBand / BREATH_BAND_MAX, 0, 1) 
    : 0

  // 加权计算: 运动频带权重 0.7，呼吸频带权重 0.3
  const normalized = 0.7 * motionValue + 0.3 * breathValue
  return HEART_MIN_BPM + normalized * (HEART_MAX_BPM - HEART_MIN_BPM)
}
```

#### 3.4.2 呼吸频率计算算法

```typescript
// src/screens/VitalsScreen/BreathingGauge.tsx
const deriveBreathingValue = (
  breathingBand?: number,
  breathingBpm?: number,
): number => {
  // 优先使用服务器提供的呼吸频率
  if (typeof breathingBpm === 'number' && Number.isFinite(breathingBpm)) {
    return clamp(breathingBpm, BREATHING_MIN_BPM, BREATHING_MAX_BPM)
  }

  // 否则基于呼吸频带功率估算
  const bandValue = typeof breathingBand === 'number' && Number.isFinite(breathingBand) 
    ? breathingBand 
    : 0
  const normalized = clamp(bandValue / BREATHING_BAND_MAX, 0, 1)
  return normalized * BREATHING_MAX_BPM
}
```

#### 3.4.3 置信度归一化

```typescript
// src/screens/VitalsScreen/index.tsx
const clampPercent = (value: number) => {
  const normalized = Number.isFinite(value) ? value : 0
  return Math.max(0, Math.min(1, normalized > 1 ? normalized / 100 : normalized))
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 职责 | 代码行数 |
|---------|------|---------|
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | 主屏幕组件 | 206 |
| `ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx` | 心率仪表盘 | 76 |
| `ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx` | 呼吸仪表盘 | 63 |
| `ui/mobile/src/screens/VitalsScreen/MetricCard.tsx` | 指标卡片组件 | 111 |
| `ui/mobile/src/stores/poseStore.ts` | 全局状态管理 | 71 |
| `ui/mobile/src/hooks/usePoseStream.ts` | WebSocket 数据流 Hook | 32 |
| `ui/mobile/src/services/ws.service.ts` | WebSocket 服务 | 165 |
| `ui/mobile/src/services/simulation.service.ts` | 模拟数据生成 | 108 |
| `ui/mobile/src/types/sensing.ts` | 感知数据类型定义 | 75 |
| `ui/mobile/src/components/GaugeArc.tsx` | 弧形仪表盘组件 | 117 |
| `ui/mobile/src/components/SparklineChart.tsx` | 迷你图组件 | 64 |
| `ui/mobile/src/components/ConnectionBanner.tsx` | 连接状态横幅 | 70 |
| `ui/mobile/src/components/ModeBadge.tsx` | 模式徽章 | 71 |

### 4.2 测试文件

| 文件路径 | 职责 | 代码行数 |
|---------|------|---------|
| `ui/mobile/src/__tests__/screens/VitalsScreen.test.tsx` | 组件单元测试 | 75 |

### 4.3 配置文件

| 文件路径 | 职责 |
|---------|------|
| `ui/mobile/src/constants/websocket.ts` | WebSocket 常量配置 |
| `ui/mobile/src/constants/simulation.ts` | 模拟数据常量配置 |
| `ui/mobile/src/theme/colors.ts` | 主题颜色定义 |
| `ui/mobile/src/theme/typography.ts` | 字体样式定义 |
| `ui/mobile/tsconfig.json` | TypeScript 路径别名配置 (`@/*` → `./src/*`) |

### 4.4 关键代码引用

#### 4.4.1 主屏幕组件结构

```typescript
// ui/mobile/src/screens/VitalsScreen/index.tsx (L23-L122)
export default function VitalsScreen() {
  usePoseStream()  // 启动数据流

  const connectionStatus = usePoseStore((state) => state.connectionStatus)
  const isSimulated = usePoseStore((state) => state.isSimulated)
  const features = usePoseStore((state) => state.features)
  const classification = usePoseStore((state) => state.classification)
  const rssiHistory = usePoseStore((state) => state.rssiHistory)

  // 渲染结构:
  // - ConnectionBanner (连接状态横幅)
  // - ScrollView
  //   - ModeBadge (SIM 模式徽章，条件渲染)
  //   - gaugesRow (仪表盘行: BreathingGauge + HeartRateGauge)
  //   - RSSI HISTORY + SparklineChart
  //   - MetricCard x4 (Variance, Motion Band, Breath Band, Spectral Entropy)
  //   - classificationSection (分类状态 + 置信度进度条)
}
```

#### 4.4.2 数据流 Hook

```typescript
// ui/mobile/src/hooks/usePoseStream.ts (L12-L32)
export function usePoseStream(): UsePoseStreamResult {
  const connectionStatus = usePoseStore((state) => state.connectionStatus)
  const lastFrame = usePoseStore((state) => state.lastFrame)
  const isSimulated = usePoseStore((state) => state.isSimulated)
  const serverUrl = useSettingsStore((state) => state.serverUrl)

  useEffect(() => {
    const unsubscribe = wsService.subscribe((frame) => {
      usePoseStore.getState().handleFrame(frame)
    })
    wsService.connect(serverUrl)
    return () => { unsubscribe() }
  }, [serverUrl])

  return { connectionStatus, lastFrame, isSimulated }
}
```

#### 4.4.3 Store 数据处理

```typescript
// ui/mobile/src/stores/poseStore.ts (L34-L48)
handleFrame: (frame: SensingFrame) => {
  if (typeof frame.features?.mean_rssi === 'number') {
    rssiHistory.push(frame.features.mean_rssi)  // 环形缓冲区
  }

  set((state) => ({
    lastFrame: frame,
    features: frame.features,
    classification: frame.classification,
    signalField: frame.signal_field,
    messageCount: state.messageCount + 1,
    uptimeStart: state.uptimeStart ?? Date.now(),
    rssiHistory: rssiHistory.toArray(),
  }))
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 核心运行时依赖

| 包名 | 版本 | 用途 |
|-----|------|------|
| `react` | 19.2.0 | UI 框架 |
| `react-native` | 0.83.2 | 移动端运行时 |
| `zustand` | ^5.0.11 | 状态管理 |
| `react-native-reanimated` | 4.2.1 | 动画效果 |
| `react-native-svg` | 15.15.3 | SVG 仪表盘渲染 |
| `@react-navigation/bottom-tabs` | ^7.15.3 | 底部导航 |
| `@expo/vector-icons` | ^15.0.2 | 图标 |

#### 5.1.2 开发依赖

| 包名 | 版本 | 用途 |
|-----|------|------|
| `@testing-library/react-native` | ^13.3.3 | 组件测试 |
| `jest` | ^30.2.0 | 测试框架 |
| `typescript` | ~5.9.2 | 类型检查 |

### 5.2 内部模块依赖

```
VitalsScreen/index.tsx
├── ./BreathingGauge
├── ./HeartRateGauge
├── ./MetricCard
├── @/components/ConnectionBanner
├── @/components/ModeBadge
├── @/components/ThemedText
├── @/components/ThemedView
├── @/components/SparklineChart
├── @/stores/poseStore
├── @/hooks/usePoseStream
└── @/theme/colors

HeartRateGauge.tsx
├── @/stores/poseStore
├── @/components/GaugeArc
├── @/theme/colors
└── @/components/ThemedText

BreathingGauge.tsx
├── @/stores/poseStore
├── @/components/GaugeArc
├── @/theme/colors
└── @/components/ThemedText

MetricCard.tsx
├── @/components/SparklineChart
├── @/components/ThemedText
├── @/theme/colors
└── react-native-reanimated

usePoseStream.ts
├── @/services/ws.service
├── @/stores/poseStore
└── @/stores/settingsStore

poseStore.ts
├── zustand
├── @/utils/ringBuffer
└── @/types/sensing

ws.service.ts
├── @/constants/simulation
├── @/constants/websocket
├── @/stores/poseStore
└── @/services/simulation.service
```

### 5.3 外部服务交互

#### 5.3.1 WebSocket 服务端点

```typescript
// 协议: WebSocket (ws:// 或 wss://)
// 端点: /ws/sensing
// 数据格式: JSON (SensingFrame)
// 默认服务器: http://localhost:3000
```

#### 5.3.2 模拟数据生成

当 WebSocket 连接失败或用户未配置服务器时，自动切换到模拟模式：

```typescript
// src/services/simulation.service.ts
// 生成基于正弦波的生命体征模拟数据
// 呼吸频率: 12-24 BPM
// 心率代理: 58-96 BPM
// RSSI 基准: -45 dBm ± 3 dBm
// 更新间隔: 500ms
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数据可靠性风险

| 风险点 | 影响 | 当前缓解措施 |
|-------|------|-------------|
| 心率代理为估算值 | 医疗决策风险 | 标注 "(estimated)" 提示 |
| 模拟数据与真实数据混淆 | 误判现场情况 | ConnectionBanner 状态提示 |
| WebSocket 断连无感知 | 数据中断 | 自动重连 + 模拟模式降级 |
| 数值格式化精度丢失 | 小数值显示为 0 | 动态精度算法 (formatMetricValue) |

#### 6.1.2 代码风险

```typescript
// 风险: clampPercent 函数逻辑复杂，边界情况多
// 文件: VitalsScreen/index.tsx (L18-L21)
const clampPercent = (value: number) => {
  const normalized = Number.isFinite(value) ? value : 0
  // 问题: 同时处理 0-1 和 0-100 两种范围的输入
  return Math.max(0, Math.min(1, normalized > 1 ? normalized / 100 : normalized))
}

// 风险: SparklineChart 当前为占位实现
// 文件: components/SparklineChart.tsx (L36-L63)
// 问题: 仅渲染边框，无实际数据曲线
```

### 6.2 边界条件

#### 6.2.1 数据边界

| 边界条件 | 处理方式 |
|---------|---------|
| features 为 null | 显示默认值 0 或 '--' |
| classification 为 null | 默认 'ABSENT' |
| rssiHistory 为空数组 | 传递 [0] 给 SparklineChart |
| confidence > 1 | 自动除以 100 归一化 |
| 非数值输入 | 显示 '--' |

#### 6.2.2 性能边界

- **RSSI 历史上限**: 60 个数据点（RingBuffer 容量）
- **动画帧率**: 依赖 react-native-reanimated 原生驱动
- **WebSocket 重连**: 最大 10 次尝试后进入模拟模式

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **完善 SparklineChart 实现**
   ```typescript
   // 当前为占位实现，建议集成 victory-native 或 react-native-svg-charts
   // 实现真正的数据曲线渲染
   ```

2. **添加数据有效性校验**
   ```typescript
   // 建议添加 stale data 检测
   const dataAge = Date.now() - (lastFrame?.timestamp ?? 0)
   const isStale = dataAge > 5000  // 5秒无数据视为过期
   ```

3. **心率代理算法优化**
   ```typescript
   // 当前简单加权算法可优化为基于生理模型的估算
   // 考虑添加置信度阈值，低于阈值时显示 "--"
   ```

#### 6.3.2 中优先级改进

1. **添加历史数据持久化**
   ```typescript
   // 使用 AsyncStorage 缓存最近 N 分钟的数据
   // 支持离线后查看历史趋势
   ```

2. **支持多人员显示**
   ```typescript
   // persons 数组当前未使用
   // 可扩展为支持多个人员的生命体征卡片
   ```

3. **添加报警阈值配置**
   ```typescript
   // 允许用户配置心率/呼吸频率的报警上下限
   // 超出范围时视觉/声音提示
   ```

#### 6.3.3 低优先级改进

1. **UI 动画优化**
   - 仪表盘数值变化时添加平滑过渡
   - 分类状态切换时添加颜色渐变

2. **可访问性增强**
   - 为视障用户添加屏幕阅读器支持
   - MetricCard 已添加 `accessibilityRole="summary"`

3. **主题适配**
   - 当前为固定深色主题
   - 支持跟随系统主题切换

### 6.4 测试覆盖建议

```typescript
// 当前测试仅覆盖基础渲染，建议补充:

// 1. 数据流测试
it('updates display when new frame arrives', () => {})

// 2. 边界条件测试
it('handles null features gracefully', () => {})
it('clamps confidence values correctly', () => {})

// 3. 交互测试
it('shows simulated badge when in simulated mode', () => {})

// 4. 性能测试
it('renders efficiently with large rssiHistory', () => {})
```

---

## 7. 附录

### 7.1 常量定义

```typescript
// src/constants/simulation.ts
const SIMULATION_TICK_INTERVAL_MS = 500
const BREATHING_BPM_MIN = 12
const BREATHING_BPM_MAX = 24
const HEART_BPM_MIN = 58
const HEART_BPM_MAX = 96

// src/constants/websocket.ts
const MAX_RECONNECT_ATTEMPTS = 10
const RECONNECT_DELAYS = [1000, 2000, 4000, 8000, 16000]
```

### 7.2 颜色定义

```typescript
// src/theme/colors.ts
const colors = {
  bg: '#0A0E1A',
  surface: '#111827',
  accent: '#32B8C6',      // 主题色（青蓝色）
  danger: '#FF4757',      // 危险/心率
  warn: '#FFA502',        // 警告/呼吸
  success: '#2ED573',     // 成功/活跃状态
  textPrimary: '#E2E8F0',
  textSecondary: '#94A3B8',
}
```

### 7.3 文件变更历史

- **初始版本**: 2026-04-05 创建完整研究文档

---

*文档生成时间: 2026-04-05*
*研究范围: ui/mobile/src/screens/VitalsScreen 及其依赖*
*执行器: kimi (k2p5)*
