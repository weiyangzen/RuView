# VitalsScreen/index.tsx 深度研究文档

## 场景与职责

**VitalsScreen** 是 RuView 移动应用的核心屏幕组件，负责展示 WiFi 感知系统采集的生命体征数据。该屏幕整合了呼吸频率、心率代理、信号特征、分类置信度等多维度数据，是用户与感知系统交互的主要界面。

### 核心职责
1. **数据流管理**：通过 `usePoseStream` Hook 建立 WebSocket 连接，实时接收感知数据
2. **状态可视化**：展示连接状态、模拟模式、生命体征仪表盘、信号特征卡片
3. **分类展示**：显示运动级别分类（ABSENT/PRESENT_STILL/ACTIVE）及置信度
4. **历史趋势**：展示 RSSI 历史数据的迷你图
5. **UI 协调**：整合多个子组件（BreathingGauge、HeartRateGauge、MetricCard 等）

---

## 功能点目的

### 1. 实时数据流展示
- **目的**：建立与感知服务器的 WebSocket 连接，实时展示生命体征
- **实现**：`usePoseStream()` Hook 自动管理连接生命周期
- **回退机制**：连接失败时自动切换到模拟数据模式

### 2. 连接状态可视化
- **目的**：清晰告知用户当前数据连接状态
- **状态类型**：
  - `connected`（绿色）：实时数据流
  - `simulated`（橙色）：模拟数据模式
  - `disconnected`（红色）：连接断开
- **组件**：ConnectionBanner 固定在屏幕顶部

### 3. 生命体征仪表盘
- **目的**：直观展示呼吸频率和心率代理
- **布局**：双列并排显示
- **组件**：BreathingGauge（呼吸）、HeartRateGauge（心率代理）

### 4. 信号特征指标
- **目的**：展示原始 CSI 信号处理后的特征数据
- **指标**：方差（Variance）、运动频带功率、呼吸频带功率、谱熵
- **组件**：MetricCard 复用展示

### 5. 运动分类与置信度
- **目的**：告知用户系统检测到的运动状态及可信度
- **分类级别**：
  - `absent`：无人（灰色）
  - `present_still`：有人静止（黄色）
  - `active`：活跃运动（绿色）
- **置信度**：动画进度条展示 0-100%

---

## 具体技术实现

### 关键数据结构

```typescript
// 从 poseStore 获取的完整状态
interface PoseState {
  connectionStatus: 'disconnected' | 'connecting' | 'connected' | 'simulated';
  isSimulated: boolean;
  lastFrame: SensingFrame | null;
  rssiHistory: number[];
  features: FeatureSet | null;
  classification: Classification | null;
}

// 分类数据结构
interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;  // 0-1 范围
}

// 特征集数据结构
interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  spectral_entropy: number;
}
```

### 核心算法流程

#### 1. 置信度归一化

```typescript
const clampPercent = (value: number) => {
  const normalized = Number.isFinite(value) ? value : 0;
  return Math.max(0, Math.min(1, normalized > 1 ? normalized / 100 : normalized));
};
```

**设计原理**：
- 处理后端可能返回百分比（>1）或小数（0-1）的情况
- 统一转换为 0-1 范围供 UI 使用
- 无效值默认为 0

#### 2. 分类颜色映射

```typescript
const classificationColor =
  classification?.motion_level === 'active'
    ? colors.success      // 绿色 - 活跃
    : classification?.motion_level === 'present_still'
      ? colors.warn       // 黄色 - 静止
      : colors.muted;     // 灰色 - 无人
```

**视觉语义**：
- 绿色（success）：活跃状态，需要关注
- 黄色（warn）：静止状态，中等关注
- 灰色（muted）：无人状态，无需关注

#### 3. 连接状态转换

```typescript
type ConnectionBannerState = 'connected' | 'simulated' | 'disconnected';

const bannerStatus: ConnectionBannerState = 
  connectionStatus === 'connected' ? 'connected' 
    : connectionStatus === 'simulated' ? 'simulated' 
    : 'disconnected';
```

**状态机**：
- `connecting` 被映射为 `disconnected`（简化 UI 展示）
- 三种最终展示状态对应三种颜色主题

#### 4. 置信度动画实现

```typescript
const confidenceProgress = useSharedValue(0);

useEffect(() => {
  confidenceProgress.value = withSpring(confidence, {
    damping: 16,
    stiffness: 150,
    mass: 1,
  });
}, [confidence, confidenceProgress]);

const animatedConfidenceStyle = useAnimatedStyle(() => ({
  width: `${confidenceProgress.value * 100}%`,
}));
```

**动画参数**：
- 阻尼 16、刚度 150：比 MetricCard 稍柔和
- 宽度百分比绑定：进度条平滑填充

### 组件渲染架构

```tsx
<ThemedView style={styles.screen}>
  {/* 顶部连接状态横幅 */}
  <ConnectionBanner status={bannerStatus} />
  
  <ScrollView contentContainerStyle={styles.content}>
    {/* 模拟模式标识 */}
    <View style={styles.headerRow}>
      {isSimulated ? <ModeBadge mode="SIM" /> : null}
    </View>
    
    {/* 双仪表盘区域 */}
    <View style={styles.gaugesRow}>
      <View style={styles.gaugeCard}>
        <BreathingGauge />
      </View>
      <View style={styles.gaugeCard}>
        <HeartRateGauge />
      </View>
    </View>
    
    {/* RSSI 历史趋势 */}
    <View style={styles.section}>
      <ThemedText>RSSI HISTORY</ThemedText>
      <SparklineChart data={rssiHistory.length > 0 ? rssiHistory : [0]} />
    </View>
    
    {/* 特征指标卡片 */}
    <MetricCard label="Variance" ... />
    <MetricCard label="Motion Band" ... />
    <MetricCard label="Breath Band" ... />
    <MetricCard label="Spectral Entropy" ... />
    
    {/* 分类与置信度 */}
    <View style={styles.classificationSection}>
      <ThemedText>Classification: {badgeLabel}</ThemedText>
      <View style={[styles.badgePill, { borderColor: classificationColor }]}>
        <ThemedText>{badgeLabel}</ThemedText>
      </View>
      <View style={styles.confidenceContainer}>
        <ThemedText>Confidence</ThemedText>
        <View style={styles.confidenceBarTrack}>
          <Animated.View style={[styles.confidenceBarFill, animatedConfidenceStyle]} />
        </View>
        <ThemedText>{Math.round(confidence * 100)}%</ThemedText>
      </View>
    </View>
  </ScrollView>
</ThemedView>
```

---

## 关键代码路径与文件引用

### 文件结构

```
ui/mobile/src/screens/VitalsScreen/
├── index.tsx               # 本文件（主屏幕）
├── BreathingGauge.tsx      # 呼吸仪表盘
├── HeartRateGauge.tsx      # 心率仪表盘
└── MetricCard.tsx          # 指标卡片
```

### 依赖关系图

```
VitalsScreen/index.tsx
├── React (useEffect)
├── react-native (ScrollView, StyleSheet, View)
├── react-native-reanimated (useAnimatedStyle, useSharedValue, withSpring)
├── ./BreathingGauge        # 呼吸频率仪表盘
├── ./HeartRateGauge        # 心率代理仪表盘
├── ./MetricCard            # 特征指标卡片
├── @/components/ConnectionBanner  # 连接状态横幅
├── @/components/ModeBadge         # 模式标识徽章
├── @/components/ThemedText        # 主题文本
├── @/components/ThemedView        # 主题容器
├── @/components/SparklineChart    # 趋势图表
├── @/stores/poseStore             # 全局状态
├── @/hooks/usePoseStream          # WebSocket 数据流
└── @/theme/colors                 # 主题颜色
```

### 外部依赖详解

| 依赖 | 路径 | 用途 |
|------|------|------|
| BreathingGauge | `./BreathingGauge` | 呼吸频率仪表盘 |
| HeartRateGauge | `./HeartRateGauge` | 心率代理仪表盘 |
| MetricCard | `./MetricCard` | 特征指标展示 |
| ConnectionBanner | `@/components/ConnectionBanner` | 连接状态横幅 |
| ModeBadge | `@/components/ModeBadge` | 模式标识（SIM/LIVE 等） |
| ThemedText | `@/components/ThemedText` | 主题文本组件 |
| ThemedView | `@/components/ThemedView` | 主题容器组件 |
| SparklineChart | `@/components/SparklineChart` | RSSI 历史趋势图 |
| usePoseStream | `@/hooks/usePoseStream` | WebSocket 连接管理 |
| poseStore | `@/stores/poseStore` | 全局状态订阅 |
| colors | `@/theme/colors` | 颜色主题 |

### 数据流架构

```
┌─────────────────┐
│  Rust 感知服务器 │
│  (WebSocket)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ws.service.ts  │
│  WebSocket 管理  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  usePoseStream  │
│  Hook 封装      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   poseStore     │
│  Zustand 状态   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  VitalsScreen   │
│  组件订阅/展示   │
└─────────────────┘
```

---

## 依赖与外部交互

### usePoseStream Hook

```typescript
// 自动管理 WebSocket 连接
export function usePoseStream(): UsePoseStreamResult {
  const connectionStatus = usePoseStore((state) => state.connectionStatus);
  const lastFrame = usePoseStore((state) => state.lastFrame);
  const isSimulated = usePoseStore((state) => state.isSimulated);
  const serverUrl = useSettingsStore((state) => state.serverUrl);

  useEffect(() => {
    const unsubscribe = wsService.subscribe((frame) => {
      usePoseStore.getState().handleFrame(frame);
    });
    
    wsService.connect(serverUrl);  // 自动连接
    
    return () => {
      unsubscribe();  // 清理订阅
    };
  }, [serverUrl]);

  return { connectionStatus, lastFrame, isSimulated };
}
```

**关键行为**：
- 组件挂载时自动连接
- 组件卸载时自动清理
- 依赖 `serverUrl` 变化时重新连接

### poseStore 状态订阅

```typescript
// 细粒度状态订阅
const connectionStatus = usePoseStore((state) => state.connectionStatus);
const isSimulated = usePoseStore((state) => state.isSimulated);
const features = usePoseStore((state) => state.features);
const classification = usePoseStore((state) => state.classification);
const rssiHistory = usePoseStore((state) => state.rssiHistory);
```

**性能优化**：
- 使用 Zustand 选择器模式
- 每个字段独立订阅，避免不必要的重渲染

---

## 风险、边界与改进建议

### 已知风险

#### 1. 数据缺失处理
- **风险**：当 `features` 或 `classification` 为 null 时，使用 `?? 0` 可能掩盖数据问题
- **场景**：连接刚建立时、数据解析失败时
- **影响**：用户看到全零数据，可能误以为传感器故障

#### 2. ScrollView 性能
- **风险**：大量数据更新时，ScrollView 内所有子组件都可能重渲染
- **场景**：高频数据流（30Hz）+ 复杂图表
- **建议**：使用 `React.memo` 包装子组件，或使用 `FlashList` 替代

#### 3. 置信度动画累积
- **风险**：连续快速更新置信度时，弹簧动画可能产生累积效应
- **场景**：信号质量波动时
- **影响**：进度条显示滞后于实际值

#### 4. RSSI 历史数据空值
- **风险**：`rssiHistory.length > 0 ? rssiHistory : [0]` 在空数组时显示 0
- **影响**：SparklineChart 可能显示误导性的零值趋势

#### 5. 连接状态映射简化
- **风险**：`connecting` 被映射为 `disconnected`，用户无法区分连接中状态
- **影响**：连接过程中用户可能误以为已断开

### 边界情况

| 场景 | 状态 | 当前行为 | 潜在问题 |
|------|------|----------|----------|
| 首次加载 | features=null | 显示 0 | 用户困惑 |
| 高频更新 | 30Hz 数据 | 全量重渲染 | 性能问题 |
| 信号丢失 | connection=disconnected | 红色横幅 | 正确 |
| 模拟模式 | isSimulated=true | 显示 SIM 徽章 | 正确 |
| 置信度>1 | confidence=85 | 除以100 | 正确 |
| 空 RSSI | [] | 显示 [0] | 误导性 |

### 改进建议

#### 1. 数据加载状态
```typescript
// 建议：添加加载状态指示
const isLoading = !features && connectionStatus === 'connecting';

{isLoading && (
  <View style={styles.loadingContainer}>
    <ActivityIndicator />
    <ThemedText>Connecting to sensor...</ThemedText>
  </View>
)}
```

#### 2. 子组件记忆化
```typescript
// 建议：使用 React.memo 减少重渲染
const MemoizedMetricCard = React.memo(MetricCard);

// 在 VitalsScreen 中使用
<MemoizedMetricCard label="Variance" value={features?.variance ?? 0} ... />
```

#### 3. 连接状态细化
```typescript
// 建议：保留 connecting 状态展示
type BannerState = 'connected' | 'connecting' | 'simulated' | 'disconnected';

const bannerStatus: BannerState = connectionStatus;  // 直接使用
```

#### 4. 空数据优化
```typescript
// 建议：RSSI 空值时显示占位符
<SparklineChart 
  data={rssiHistory.length > 0 ? rssiHistory : []} 
  placeholder="No data"
/>
```

#### 5. 错误边界
```typescript
// 建议：添加错误边界捕获渲染错误
class VitalsErrorBoundary extends React.Component {
  state = { hasError: false };
  
  static getDerivedStateFromError() {
    return { hasError: true };
  }
  
  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    return this.props.children;
  }
}
```

#### 6. 性能监控
```typescript
// 建议：添加渲染性能监控
const renderCount = useRef(0);
useEffect(() => {
  renderCount.current++;
  if (renderCount.current > 100) {
    console.warn('VitalsScreen rendering too frequently');
  }
});
```

#### 7. 数据刷新控制
```typescript
// 建议：添加手动刷新按钮
const handleRefresh = () => {
  wsService.disconnect();
  wsService.connect(serverUrl);
};

<Button onPress={handleRefresh} title="Reconnect" />
```

### 单元测试建议

```typescript
describe('VitalsScreen', () => {
  it('should map connection states correctly', () => {
    expect(mapConnectionStatus('connected')).toBe('connected');
    expect(mapConnectionStatus('connecting')).toBe('disconnected');
    expect(mapConnectionStatus('simulated')).toBe('simulated');
  });

  it('should normalize confidence values', () => {
    expect(clampPercent(0.85)).toBe(0.85);
    expect(clampPercent(85)).toBe(0.85);  // >1 时除以 100
    expect(clampPercent(NaN)).toBe(0);
    expect(clampPercent(1.5)).toBe(1);     // clamp 到 1
  });

  it('should determine classification colors', () => {
    expect(getClassificationColor('active')).toBe(colors.success);
    expect(getClassificationColor('present_still')).toBe(colors.warn);
    expect(getClassificationColor('absent')).toBe(colors.muted);
  });
});
```

### 相关文件引用

- **子组件**：
  - `ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx`
  - `ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx`
  - `ui/mobile/src/screens/VitalsScreen/MetricCard.tsx`
- **全局组件**：
  - `ui/mobile/src/components/ConnectionBanner.tsx`
  - `ui/mobile/src/components/ModeBadge.tsx`
  - `ui/mobile/src/components/ThemedText.tsx`
  - `ui/mobile/src/components/ThemedView.tsx`
  - `ui/mobile/src/components/SparklineChart.tsx`
- **数据层**：
  - `ui/mobile/src/hooks/usePoseStream.ts`
  - `ui/mobile/src/stores/poseStore.ts`
  - `ui/mobile/src/services/ws.service.ts`
  - `ui/mobile/src/types/sensing.ts`
- **主题**：
  - `ui/mobile/src/theme/colors.ts`
