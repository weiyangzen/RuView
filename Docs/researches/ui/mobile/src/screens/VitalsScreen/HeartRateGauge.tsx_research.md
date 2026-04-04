# HeartRateGauge.tsx 深度研究文档

## 场景与职责

**HeartRateGauge** 是 RuView 移动应用生命体征监测模块中的心率代理仪表盘组件，负责可视化展示用户的心率估算值（Heart Rate Proxy BPM）。该组件与 BreathingGauge 并列展示在 VitalsScreen 中，构成生命体征监测的核心 UI。

### 核心职责
1. 从全局状态获取心率相关数据（hr_proxy_bpm、motion_band_power、breathing_band_power）
2. 实现多数据源融合算法，优先使用真实心率，回退到基于运动/呼吸频带的估算
3. 使用 GaugeArc 组件渲染带渐变色效果的半圆形仪表盘
4. 明确标识估算数据，避免用户误解

---

## 功能点目的

### 1. 心率代理估算可视化
- **目的**：在无法直接测量心率的情况下，通过 CSI 信号特征估算心率
- **显示范围**：40-120 BPM（正常成人心率范围）
- **适用场景**：WiFi 感知监测、非接触式健康监测、睡眠监测

### 2. 多数据源融合
- **优先使用**：`hr_proxy_bpm` - 由感知服务器计算的心率代理值
- **回退估算**：基于 `motion_band_power`（70% 权重）和 `breathing_band_power`（30% 权重）的融合算法
- **目的**：提供连续的心率指示，即使精确心率不可用

### 3. 渐变色视觉反馈
- **设计**：从红色（danger，40 BPM）渐变到绿色（success，120 BPM）
- **目的**：直观指示心率状态，低心率偏红警示，正常心率偏绿

### 4. 估算状态透明化
- **设计**：显示 "(estimated)" 标签
- **目的**：明确告知用户当前显示的是估算值，非医疗级精确测量

---

## 具体技术实现

### 关键数据结构

```typescript
// 从 poseStore 获取的数据结构
interface PoseState {
  features?: {
    motion_band_power?: number;     // 运动频带功率
    breathing_band_power?: number;  // 呼吸频带功率
  };
  lastFrame?: {
    vital_signs?: {
      hr_proxy_bpm?: number;        // 心率代理值
    };
  };
}
```

### 核心算法流程

#### 1. 数据推导函数 `deriveHeartRate`

```typescript
const deriveHeartRate = (
  heartbeat?: number,      // 心率代理值（优先数据源）
  motionBand?: number,     // 运动频带功率
  breathingBand?: number,  // 呼吸频带功率
): number => {
  // 优先级1：使用真实的 hr_proxy_bpm
  if (typeof heartbeat === 'number' && Number.isFinite(heartbeat)) {
    return clamp(heartbeat, HEART_MIN_BPM, HEART_MAX_BPM);
  }

  // 优先级2：基于运动/呼吸频带的融合估算
  const motionValue = typeof motionBand === 'number' && Number.isFinite(motionBand) 
    ? clamp(motionBand / MOTION_BAND_MAX, 0, 1) 
    : 0;
  const breathValue = typeof breathingBand === 'number' && Number.isFinite(breathingBand) 
    ? clamp(breathingBand / BREATH_BAND_MAX, 0, 1) 
    : 0;

  // 加权融合：运动占70%，呼吸占30%
  const normalized = 0.7 * motionValue + 0.3 * breathValue;
  return HEART_MIN_BPM + normalized * (HEART_MAX_BPM - HEART_MIN_BPM);
};
```

**算法解析**：
1. **优先检查**：首先检查 `heartbeat` 是否为有效数字
2. **双频带归一化**：
   - `motion_band_power` 除以 0.5 归一化到 0-1
   - `breathing_band_power` 除以 0.3 归一化到 0-1
3. **加权融合**：运动频带权重更高（70%），因为心率与运动相关性更强
4. **范围映射**：将 0-1 的归一化值映射到 40-120 BPM 范围

#### 2. 权重设计原理

```typescript
const normalized = 0.7 * motionValue + 0.3 * breathValue;
```

**工程考量**：
- **运动频带 70%**：心率主要受身体活动影响，运动强度与心率高度相关
- **呼吸频带 30%**：呼吸与心率存在生理耦合（呼吸性窦性心律不齐），但相关性较弱
- **权重比例**：基于 CSI 信号特征的经验性设计，实际可能需要根据场景调整

#### 3. 归一化参数

```typescript
const MOTION_BAND_MAX = 0.5;   // 运动频带功率最大值参考
const BREATH_BAND_MAX = 0.3;   // 呼吸频带功率最大值参考
```

**设计原理**：
- 这些阈值是基于 WiFi CSI 信号处理的经验值
- 当频带功率达到最大值时，对应心率范围的上限（120 BPM）

### 性能优化

```typescript
const value = useMemo(
  () => deriveHeartRate(heartProxyBpm, motionBand, breathingBand),
  [heartProxyBpm, motionBand, breathingBand],
);
```

- 使用 `useMemo` 缓存复杂计算
- 仅在任一数据源变化时重新计算
- 避免每次渲染都执行浮点运算和条件判断

---

## 关键代码路径与文件引用

### 组件文件结构

```
ui/mobile/src/screens/VitalsScreen/
├── HeartRateGauge.tsx      # 本文件（心率仪表盘）
├── BreathingGauge.tsx      # 呼吸仪表盘（并行组件）
├── MetricCard.tsx          # 指标卡片组件
└── index.tsx               # VitalsScreen 主屏幕
```

### 依赖关系图

```
HeartRateGauge.tsx
├── React (useMemo)
├── react-native (StyleSheet, View)
├── @/stores/poseStore      # 全局状态管理
├── @/components/GaugeArc   # 仪表盘弧形组件
├── @/theme/colors          # 主题颜色
└── @/components/ThemedText # 主题文本组件
```

### 外部依赖详解

| 依赖 | 路径 | 用途 |
|------|------|------|
| poseStore | `src/stores/poseStore.ts` | 提供心率代理值、运动/呼吸频带功率 |
| GaugeArc | `src/components/GaugeArc.tsx` | 渲染 SVG 弧形仪表盘，支持渐变色 |
| colors | `src/theme/colors.ts` | 使用 `danger`（#FF4757）和 `success`（#2ED573） |
| ThemedText | `src/components/ThemedText.tsx` | 统一文本样式 |

### 数据流

```
感知服务器 (Rust)
    ↓ WebSocket
ws.service.ts
    ↓ 解析 SensingFrame
poseStore.handleFrame()
    ↓ 更新状态
HeartRateGauge (usePoseStore selector)
    ↓ 融合算法 deriveHeartRate
GaugeArc 渲染（带渐变色）
```

---

## 依赖与外部交互

### 状态管理

```typescript
// 从 poseStore 订阅三个数据源
const heartProxyBpm = usePoseStore((state) => state.lastFrame?.vital_signs?.hr_proxy_bpm);
const motionBand = usePoseStore((state) => state.features?.motion_band_power);
const breathingBand = usePoseStore((state) => state.features?.breathing_band_power);
```

**性能考虑**：
- 订阅三个独立字段，任一变化都会触发重渲染
- 使用 `useMemo` 减少不必要的计算
- Zustand 的选择器模式确保细粒度更新

### GaugeArc 组件接口

```typescript
interface GaugeArcProps {
  value: number;       // 当前值（40-120）
  min?: number;        // 最小值（40）
  max: number;         // 最大值（120）
  label: string;       // 内部标签（空字符串）
  unit: string;        // 单位（"BPM"）
  color: string;       // 起始颜色（colors.danger - 红色）
  colorTo?: string;    // 结束颜色（colors.success - 绿色）
  size?: number;       // 大小（默认 140）
}
```

**渐变色实现**：
- GaugeArc 内部使用 `interpolateColor` 根据进度值在 `color` 和 `colorTo` 之间插值
- 实现从红到绿的平滑渐变效果

---

## 风险、边界与改进建议

### 已知风险

#### 1. 估算准确性问题
- **风险**：基于运动/呼吸频带的心率估算是间接方法，准确性有限
- **场景**：
  - 高强度运动时，运动频带占主导，可能高估心率
  - 静息状态时，信号微弱，可能低估心率
  - 多人在场时，信号混合，估算偏差大
- **影响**：用户可能获得误导性心率信息

#### 2. 硬编码权重
- **风险**：70/30 的权重比例是经验值，未针对不同场景优化
- **建议**：
  - 根据运动强度动态调整权重
  - 或提供场景选择（静息/运动/睡眠）

#### 3. 频带功率阈值固定
- **风险**：`MOTION_BAND_MAX = 0.5` 和 `BREATH_BAND_MAX = 0.3` 是固定值
- **场景**：不同环境、不同设备、不同距离下，信号强度差异大
- **建议**：支持动态校准或配置化

#### 4. 医疗免责声明缺失
- **风险**：虽然显示 "(estimated)"，但缺少明确的医疗免责声明
- **建议**：在设置或首次使用时显示非医疗级监测声明

### 边界情况

| 场景 | 输入 | 输出 | 行为 |
|------|------|------|------|
| 无数据 | undefined | 40 | 显示最低心率（40 BPM）|
| 仅运动信号 | motion=0.5, breath=0 | 96 | 40 + 0.7*1*80 = 96 |
| 仅呼吸信号 | motion=0, breath=0.3 | 64 | 40 + 0.3*1*80 = 64 |
| 信号饱和 | motion=1.0, breath=1.0 | 120 | 达到最大值 |
| 负值 | -0.5 | 40 | clamp 到最小值 |

### 改进建议

#### 1. 自适应权重算法
```typescript
const deriveHeartRateAdaptive = (
  heartbeat: number | undefined,
  motionBand: number | undefined,
  breathingBand: number | undefined,
  motionLevel: 'absent' | 'present_still' | 'active'
): number => {
  // 根据运动级别动态调整权重
  const weights = {
    absent: { motion: 0.3, breath: 0.7 },      // 静息：呼吸权重更高
    present_still: { motion: 0.5, breath: 0.5 }, // 静止：均衡
    active: { motion: 0.8, breath: 0.2 },       // 运动：运动权重更高
  };
  // ...
};
```

#### 2. 历史平滑处理
```typescript
// 使用指数移动平均减少瞬时波动
const useSmoothedHeartRate = (current: number, alpha: number = 0.3) => {
  const smoothed = useRef(current);
  smoothed.current = alpha * current + (1 - alpha) * smoothed.current;
  return smoothed.current;
};
```

#### 3. 置信度评分
```typescript
// 添加估算置信度指标
const calculateConfidence = (
  motionBand: number,
  breathingBand: number,
  hasRealHeartbeat: boolean
): number => {
  if (hasRealHeartbeat) return 1.0;
  const signalStrength = Math.max(motionBand || 0, breathingBand || 0);
  return Math.min(signalStrength / 0.3, 1.0);
};
```

#### 4. 动态阈值校准
```typescript
// 根据历史数据自动调整最大值
const useAdaptiveThresholds = () => {
  const [motionMax, setMotionMax] = useState(0.5);
  const [breathMax, setBreathMax] = useState(0.3);
  
  useEffect(() => {
    // 基于最近 N 个样本的 95 百分位数
  }, [history]);
  
  return { motionMax, breathMax };
};
```

#### 5. 增加趋势指示
```typescript
// 显示心率上升/下降趋势
const TrendIndicator = ({ current, previous }: { current: number; previous: number }) => {
  const diff = current - previous;
  if (Math.abs(diff) < 2) return <NeutralIcon />;
  return diff > 0 ? <RisingIcon color="warn" /> : <FallingIcon color="success" />;
};
```

### 单元测试建议

```typescript
describe('deriveHeartRate', () => {
  it('should prioritize real heartbeat over estimation', () => {
    expect(deriveHeartRate(80, 0.5, 0.3)).toBe(80);
  });

  it('should calculate weighted estimation when no heartbeat', () => {
    // 0.7 * (0.5/0.5) + 0.3 * (0.3/0.3) = 1.0
    // 40 + 1.0 * 80 = 120
    expect(deriveHeartRate(undefined, 0.5, 0.3)).toBe(120);
  });

  it('should clamp to min/max bounds', () => {
    expect(deriveHeartRate(undefined, -1, -1)).toBe(40);
    expect(deriveHeartRate(200, 0, 0)).toBe(120);
  });

  it('should handle partial data', () => {
    // 只有运动信号：0.7 * 1 + 0.3 * 0 = 0.7
    expect(deriveHeartRate(undefined, 0.5, undefined)).toBe(96);
  });
});
```

### 相关文件引用

- **类型定义**：`ui/mobile/src/types/sensing.ts` - `VitalsData`, `FeatureSet`, `Classification`
- **状态管理**：`ui/mobile/src/stores/poseStore.ts` - 全局状态定义
- **父组件**：`ui/mobile/src/screens/VitalsScreen/index.tsx` - 引用 HeartRateGauge
- **仪表盘组件**：`ui/mobile/src/components/GaugeArc.tsx` - 渐变色实现
- **对比组件**：`ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx` - 类似架构
