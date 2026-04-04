# VitalsScreen.test.tsx 研究文档

## 场景与职责

`VitalsScreen.test.tsx` 是 WiFi-DensePose Mobile 应用中 **VitalsScreen（生命体征屏幕）** 的单元测试文件。该屏幕是应用的健康监测中心，用于展示从 WiFi CSI 数据中提取的生命体征信息：

- **呼吸监测**: 呼吸频率（BPM）可视化仪表盘
- **心率估算**: 基于运动频带和呼吸频带的代理心率（HR Proxy）
- **RSSI 历史**: 信号强度历史趋势图
- **特征指标**: 方差、运动频带、呼吸频带、谱熵等 CSI 特征
- **分类结果**: 人员存在状态（Absent/Present Still/Active）及置信度

VitalsScreen 将复杂的 WiFi 信号处理结果转化为直观的健康指标，适用于医疗监测、老年人看护、睡眠质量分析等场景。

## 功能点目的

### 1. 模块导出验证
- 验证 `VitalsScreen` 默认导出的正确性
- 确保组件可以被正确导入和使用

### 2. 渲染稳定性验证
- 验证组件在 ThemeProvider 上下文中正常渲染
- 确保复杂的动画和图表组件不会导致崩溃

### 3. UI 区块验证
- **RSSI HISTORY**: 信号强度历史趋势图显示
- **分类标签**: 默认状态显示 "ABSENT"
- **连接横幅**: 根据模拟状态显示 "SIMULATED DATA"

## 具体技术实现

### 测试框架与工具
- **测试框架**: Jest + React Native Testing Library
- **渲染 API**: `render()`, `screen.getByText()`
- **查询方式**: 文本查询验证 UI 元素存在

### Mock 策略详解

#### 1. usePoseStream Hook Mock
```typescript
jest.mock('@/hooks/usePoseStream', () => ({
  usePoseStream: () => ({
    connectionStatus: 'simulated' as const,
    lastFrame: null,
    isSimulated: true,
  }),
}));
```
- **目的**: 隔离 WebSocket 依赖
- **模拟状态**: 'simulated' 模式，无历史数据

#### 2. react-native-svg Mock
```typescript
jest.mock('react-native-svg', () => {
  const { View } = require('react-native');
  return {
    __esModule: true,
    default: View,
    Svg: View,
    Circle: View,
    // ... 所有 SVG 组件映射为 View
  };
});
```
- **目的**: 仪表盘组件依赖 SVG 渲染
- **实现**: 统一映射为 View 避免原生依赖

### 被测组件架构

#### VitalsScreen 组件 (`ui/mobile/src/screens/VitalsScreen/index.tsx`)
```typescript
export default function VitalsScreen() {
  // 1. 初始化数据流订阅
  usePoseStream();
  
  // 2. 从全局状态获取数据
  const connectionStatus = usePoseStore((state) => state.connectionStatus);
  const isSimulated = usePoseStore((state) => state.isSimulated);
  const features = usePoseStore((state) => state.features);
  const classification = usePoseStore((state) => state.classification);
  const rssiHistory = usePoseStore((state) => state.rssiHistory);
  
  // 3. 计算置信度（0-1 范围）
  const confidence = clampPercent(classification?.confidence ?? 0);
  const badgeLabel = (classification?.motion_level ?? 'ABSENT').toUpperCase();
  
  // 4. 动画状态
  const confidenceProgress = useSharedValue(0);
  useEffect(() => {
    confidenceProgress.value = withSpring(confidence, {
      damping: 16,
      stiffness: 150,
      mass: 1,
    });
  }, [confidence]);
  
  // 5. 分类颜色映射
  const classificationColor =
    classification?.motion_level === 'active' ? colors.success :
    classification?.motion_level === 'present_still' ? colors.warn :
    colors.muted;
  
  return (
    <ThemedView style={styles.screen}>
      <ConnectionBanner status={bannerStatus} />
      
      <ScrollView>
        {/* 模拟模式徽章 */}
        {isSimulated ? <ModeBadge mode="SIM" /> : null}
        
        {/* 双仪表盘行 */}
        <View style={styles.gaugesRow}>
          <BreathingGauge />    {/* 呼吸频率 */}
          <HeartRateGauge />    {/* 心率代理 */}
        </View>
        
        {/* RSSI 历史趋势 */}
        <SparklineChart data={rssiHistory.length > 0 ? rssiHistory : [0]} />
        
        {/* 特征指标卡片 */}
        <MetricCard label="Variance" value={features?.variance ?? 0} />
        <MetricCard label="Motion Band" value={features?.motion_band_power ?? 0} />
        <MetricCard label="Breath Band" value={features?.breathing_band_power ?? 0} />
        <MetricCard label="Spectral Entropy" value={features?.spectral_entropy ?? 0} />
        
        {/* 分类结果 */}
        <View>
          <ThemedText>Classification: {badgeLabel}</ThemedText>
          <Animated.View style={animatedConfidenceStyle} />
        </View>
      </ScrollView>
    </ThemedView>
  );
}
```

### 子组件详解

#### 1. BreathingGauge (`ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx`)
```typescript
const BREATHING_MIN_BPM = 0;
const BREATHING_MAX_BPM = 30;
const BREATHING_BAND_MAX = 0.3;

const deriveBreathingValue = (breathingBand?: number, breathingBpm?: number): number => {
  // 优先使用直接测量的 BPM
  if (typeof breathingBpm === 'number' && Number.isFinite(breathingBpm)) {
    return clamp(breathingBpm, BREATHING_MIN_BPM, BREATHING_MAX_BPM);
  }
  // 否则从呼吸频带功率估算
  const bandValue = typeof breathingBand === 'number' ? breathingBand : 0;
  const normalized = clamp(bandValue / BREATHING_BAND_MAX, 0, 1);
  return normalized * BREATHING_MAX_BPM;
};
```
- **双源融合**: 优先使用 `breathing_bpm`，否则从 `breathing_band_power` 估算
- **量程**: 0-30 BPM（正常成人静息呼吸频率 12-20 BPM）

#### 2. HeartRateGauge (`ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx`)
```typescript
const HEART_MIN_BPM = 40;
const HEART_MAX_BPM = 120;
const MOTION_BAND_MAX = 0.5;
const BREATH_BAND_MAX = 0.3;

const deriveHeartRate = (heartbeat?: number, motionBand?: number, breathingBand?: number): number => {
  // 优先使用直接测量的心率
  if (typeof heartbeat === 'number' && Number.isFinite(heartbeat)) {
    return clamp(heartbeat, HEART_MIN_BPM, HEART_MAX_BPM);
  }
  // 从运动频带和呼吸频带加权估算
  const motionValue = typeof motionBand === 'number' ? clamp(motionBand / MOTION_BAND_MAX, 0, 1) : 0;
  const breathValue = typeof breathingBand === 'number' ? clamp(breathingBand / BREATH_BAND_MAX, 0, 1) : 0;
  const normalized = 0.7 * motionValue + 0.3 * breathValue;
  return HEART_MIN_BPM + normalized * (HEART_MAX_BPM - HEART_MIN_BPM);
};
```
- **代理心率**: 由于 WiFi CSI 难以直接测量心率，使用代理算法
- **权重分配**: 运动频带 70%，呼吸频带 30%
- **量程**: 40-120 BPM（覆盖正常心率范围）

#### 3. MetricCard (`ui/mobile/src/screens/VitalsScreen/MetricCard.tsx`)
```typescript
type MetricCardProps = {
  label: string;
  value: number | string;
  unit?: string;
  color?: string;
  sparklineData?: number[];
};
```
- **动画效果**: 使用 `react-native-reanimated` 的 `withSpring` 实现数值变化动画
- **迷你图**: 可选的 sparkline 数据展示历史趋势
- **格式化**: 根据数值大小自动调整小数位（大数值 0 位，中等 2 位，小数值 3 位）

### 动画实现

#### 置信度进度条动画
```typescript
const confidenceProgress = useSharedValue(0);

useEffect(() => {
  confidenceProgress.value = withSpring(confidence, {
    damping: 16,      // 阻尼系数，控制振荡衰减
    stiffness: 150,   // 刚度系数，控制弹簧强度
    mass: 1,          // 质量
  });
}, [confidence, confidenceProgress]);

const animatedConfidenceStyle = useAnimatedStyle(() => ({
  width: `${confidenceProgress.value * 100}%`,
}));
```
- **物理动画**: 使用弹簧物理模型，自然流畅
- **参数调优**: damping=16, stiffness=150 提供快速响应但不过度振荡

### 数据流

```
WebSocket Server (WiFi CSI Data)
    ↓
ws.service.ts
    ↓
usePoseStream Hook
    ↓
poseStore (Zustand)
    ├── connectionStatus
    ├── isSimulated
    ├── features: {
    │     mean_rssi, variance,
    │     motion_band_power,
    │     breathing_band_power,
    │     spectral_entropy
    │   }
    ├── classification: {
    │     motion_level: 'absent' | 'present_still' | 'active',
    │     presence: boolean,
    │     confidence: number
    │   }
    ├── rssiHistory: number[]
    └── lastFrame?.vital_signs: {
          breathing_bpm,
          hr_proxy_bpm
        }
    ↓
VitalsScreen
    ├── BreathingGauge (breathing_bpm / breathing_band_power)
    ├── HeartRateGauge (hr_proxy_bpm / motion+breathing band)
    ├── SparklineChart (rssiHistory)
    └── MetricCard[] (features)
```

## 关键代码路径与文件引用

### 测试文件
- **路径**: `ui/mobile/src/__tests__/screens/VitalsScreen.test.tsx`
- **大小**: 75 行

### 被测组件
- **主组件**: `ui/mobile/src/screens/VitalsScreen/index.tsx` (206 行)
- **子组件**:
  - `ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx` (63 行)
  - `ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx` (76 行)
  - `ui/mobile/src/screens/VitalsScreen/MetricCard.tsx` (111 行)

### 依赖组件
- `ui/mobile/src/components/ConnectionBanner.tsx` (70 行)
- `ui/mobile/src/components/ModeBadge.tsx`
- `ui/mobile/src/components/SparklineChart.tsx` (64 行)
- `ui/mobile/src/components/ThemedText.tsx`
- `ui/mobile/src/components/ThemedView.tsx`
- `ui/mobile/src/components/GaugeArc.tsx` (仪表盘弧形组件)

### 状态管理
- `ui/mobile/src/stores/poseStore.ts` (71 行)
- `ui/mobile/src/hooks/usePoseStream.ts` (32 行)

### 类型定义
- `ui/mobile/src/types/sensing.ts` (75 行)
  - `ConnectionStatus`, `FeatureSet`, `Classification`, `SensingFrame`

## 依赖与外部交互

### 组件依赖树
```
VitalsScreen
├── usePoseStream Hook
│   └── poseStore
├── poseStore (Zustand)
│   ├── connectionStatus
│   ├── isSimulated
│   ├── features
│   ├── classification
│   └── rssiHistory
├── ConnectionBanner
├── ModeBadge (conditional)
├── BreathingGauge
│   ├── usePoseStore
│   └── GaugeArc
├── HeartRateGauge
│   ├── usePoseStore
│   └── GaugeArc
├── SparklineChart
├── MetricCard × 4
│   ├── SparklineChart (optional)
│   └── react-native-reanimated
└── react-native-reanimated
    ├── useSharedValue
    ├── useAnimatedStyle
    └── withSpring
```

### 外部库依赖
- **react-native-reanimated**: 高性能动画（v2/v3 API）
- **@testing-library/react-native**: 测试工具

### 数据转换流程
```
Raw CSI Data
    ↓ FFT / Signal Processing
Feature Extraction
    ├── mean_rssi
    ├── variance
    ├── motion_band_power (0.1-2 Hz)
    ├── breathing_band_power (0.1-0.5 Hz)
    └── spectral_entropy
    ↓
Classification Algorithm
    ├── motion_level: absent | present_still | active
    ├── presence: boolean
    └── confidence: 0-1
    ↓
Vitals Derivation
    ├── BreathingGauge: breathing_bpm || f(breathing_band)
    └── HeartRateGauge: hr_proxy_bpm || f(motion, breathing)
```

## 风险、边界与改进建议

### 当前风险

1. **数据依赖测试不足**
   - 仅测试了默认状态（null/空数据）
   - 未测试真实数据流入时的 UI 更新
   - 未测试各种 `motion_level` 状态的显示差异

2. **动画测试缺失**
   - `react-native-reanimated` 动画未验证
   - 置信度进度条动画未测试
   - 数值变化的 spring 动画未测试

3. **边界值未覆盖**
   - 极值数据（confidence=0, confidence=1）
   - 空 rssiHistory 处理
   - features 部分缺失的情况

4. **交互测试缺失**
   - ScrollView 滚动行为
   - 无用户交互元素测试

### 边界情况

1. **数据边界**
   - `classification.motion_level` 为 undefined
   - `features` 对象部分字段缺失
   - `rssiHistory` 为空数组
   - 极大/极小的特征值

2. **动画边界**
   - 快速连续的数据更新
   - 组件卸载时动画清理
   - 后台恢复后的动画状态

3. **性能边界**
   - 高频数据更新（>30fps）
   - 长时间运行的 RSSI 历史累积
   - 多个 MetricCard 同时更新

### 改进建议

1. **添加数据流测试**
```typescript
// 建议添加
it('updates breathing gauge with new data', () => {
  const { getByText } = render(
    <ThemeProvider><VitalsScreen /></ThemeProvider>
  );
  
  // 模拟数据更新
  act(() => {
    usePoseStore.getState().handleFrame({
      features: { breathing_band_power: 0.15 },
      vital_signs: { breathing_bpm: 16 },
      // ...
    } as SensingFrame);
  });
  
  expect(getByText('16')).toBeTruthy();
});

it('displays correct classification color', () => {
  // 测试不同 motion_level 的颜色显示
});
```

2. **添加边界测试**
```typescript
// 建议添加
it('handles missing features gracefully', () => {
  act(() => {
    usePoseStore.getState().handleFrame({
      features: null,
      classification: null,
    } as any);
  });
  
  // 验证不崩溃，显示默认值
  expect(screen.getByText('Classification: ABSENT')).toBeTruthy();
});
```

3. **性能优化建议**
   - MetricCard 使用 `React.memo` 避免不必要的重渲染
   - SparklineChart 数据点限制（最多显示最近 N 个）
   - 考虑使用 `useMemo` 缓存计算值

4. **可访问性改进**
```typescript
// 建议添加
it('has accessibility labels for vital signs', () => {
  const { getByA11yLabel } = render(/* ... */);
  expect(getByA11yLabel('Breathing rate gauge')).toBeTruthy();
  expect(getByA11yLabel('Heart rate proxy gauge')).toBeTruthy();
});
```

5. **错误处理增强**
   - 添加数据异常时的 fallback UI
   - 特征值超出预期范围时的警告提示
   - 长时间无数据时的状态提示

6. **测试覆盖率提升**
   - 测试 `deriveBreathingValue` 和 `deriveHeartRate` 工具函数
   - 测试 `clampPercent` 边界处理
   - 测试颜色映射逻辑
