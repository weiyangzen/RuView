# vitals_screen.yaml 研究文档

## 文件基本信息

- **文件路径**: `ui/mobile/e2e/vitals_screen.yaml`
- **文件类型**: Maestro E2E 测试配置（占位符）
- **关联目录**: `ui/mobile/src/screens/VitalsScreen/`

---

## 场景与职责

`vitals_screen.yaml` 是 Maestro 移动 E2E 测试框架的测试用例占位文件，用于定义 **VitalsScreen（生命体征屏幕）** 的端到端测试流程。

### VitalsScreen 屏幕职责

VitalsScreen 是 WiFi-DensePose 移动应用的生命体征监控专用屏幕，负责：

1. **呼吸率监测**：实时显示呼吸频率（BPM）
2. **心率代理监测**：基于运动频带和呼吸频带估算心率（HR Proxy）
3. **RSSI 历史趋势**：信号强度历史曲线可视化
4. **特征指标展示**：方差、运动频带、呼吸频带、谱熵等 CSI 特征
5. **运动分类显示**：人员存在状态（缺席/静止/活跃）及置信度

---

## 功能点目的

### 1. 呼吸率监测

**目的**：通过 WiFi CSI 信号分析监测被检测人员的呼吸频率

**技术原理**：
- 利用胸部微小位移引起的信号相位变化
- 从呼吸频带（0.1-0.5 Hz，对应 6-30 BPM）提取频率特征
- 当直接 BPM 数据不可用时，使用呼吸频带功率估算

**显示组件**：
- 弧形仪表盘（GaugeArc）
- 范围：0-30 BPM
- 颜色：主题强调色（青色）

### 2. 心率代理监测

**目的**：提供心率估算值（非医疗级，仅作参考）

**技术原理**：
- 心率信号在 CSI 中较微弱，直接提取困难
- 使用运动频带功率（70%权重）+ 呼吸频带功率（30%权重）综合估算
- 范围：40-120 BPM

**显示组件**：
- 弧形仪表盘（GaugeArc）
- 渐变颜色：危险（红色）到正常（绿色）
- 标注 "(estimated)" 提示非精确测量

### 3. RSSI 历史趋势

**目的**：展示信号强度变化趋势，辅助判断检测质量

**技术实现**：
- 使用 RingBuffer 存储最近 60 个 RSSI 值
- SparklineChart 组件绘制迷你趋势图

### 4. 运动分类

**目的**：判断监控区域内人员状态

**分类级别**：
| 级别 | 条件 | 颜色 | 说明 |
|------|------|------|------|
| ABSENT | variance < 0.8 | 灰色 | 无人 |
| PRESENT_STILL | variance >= 0.8 && motion_band < 0.12 | 黄色 | 有人静止 |
| ACTIVE | motion_band >= 0.12 | 绿色 | 有人活动 |

---

## 具体技术实现

### 组件架构

```
VitalsScreen
├── ConnectionBanner (连接状态指示)
├── ScrollView
│   ├── HeaderRow (SIM 模式徽章)
│   ├── GaugesRow
│   │   ├── BreathingGauge (呼吸率仪表盘)
│   │   └── HeartRateGauge (心率代理仪表盘)
│   ├── Section (RSSI HISTORY)
│   │   └── SparklineChart
│   ├── MetricCard (Variance)
│   ├── MetricCard (Motion Band)
│   ├── MetricCard (Breath Band)
│   ├── MetricCard (Spectral Entropy)
│   └── ClassificationSection
│       ├── 分类标签 (ABSENT/PRESENT_STILL/ACTIVE)
│       ├── 徽章 (带颜色边框)
│       └── 置信度进度条 (动画)
```

### 呼吸率仪表盘

**BreathingGauge.tsx**:
```typescript
const BREATHING_MIN_BPM = 0;
const BREATHING_MAX_BPM = 30;
const BREATHING_BAND_MAX = 0.3;

const deriveBreathingValue = (
  breathingBand?: number,
  breathingBpm?: number,
): number => {
  // 优先使用直接 BPM 值
  if (typeof breathingBpm === 'number' && Number.isFinite(breathingBpm)) {
    return clamp(breathingBpm, BREATHING_MIN_BPM, BREATHING_MAX_BPM);
  }
  
  // 否则从呼吸频带功率估算
  const bandValue = typeof breathingBand === 'number' && Number.isFinite(breathingBand) 
    ? breathingBand 
    : 0;
  const normalized = clamp(bandValue / BREATHING_BAND_MAX, 0, 1);
  return normalized * BREATHING_MAX_BPM;
};

export const BreathingGauge = () => {
  const breathingBand = usePoseStore((state) => state.features?.breathing_band_power);
  const breathingBpm = usePoseStore((state) => state.lastFrame?.vital_signs?.breathing_bpm);
  
  const value = useMemo(
    () => deriveBreathingValue(breathingBand, breathingBpm),
    [breathingBand, breathingBpm]
  );
  
  return (
    <GaugeArc 
      value={value} 
      min={BREATHING_MIN_BPM} 
      max={BREATHING_MAX_BPM}
      unit="BPM"
      color={colors.accent}
    />
  );
};
```

### 心率代理仪表盘

**HeartRateGauge.tsx**:
```typescript
const HEART_MIN_BPM = 40;
const HEART_MAX_BPM = 120;
const MOTION_BAND_MAX = 0.5;
const BREATH_BAND_MAX = 0.3;

const deriveHeartRate = (
  heartbeat?: number,
  motionBand?: number,
  breathingBand?: number,
): number => {
  // 优先使用直接心率值
  if (typeof heartbeat === 'number' && Number.isFinite(heartbeat)) {
    return clamp(heartbeat, HEART_MIN_BPM, HEART_MAX_BPM);
  }
  
  // 使用运动频带和呼吸频带综合估算
  const motionValue = typeof motionBand === 'number' 
    ? clamp(motionBand / MOTION_BAND_MAX, 0, 1) 
    : 0;
  const breathValue = typeof breathingBand === 'number'
    ? clamp(breathingBand / BREATH_BAND_MAX, 0, 1)
    : 0;
  
  // 加权平均：运动 70%，呼吸 30%
  const normalized = 0.7 * motionValue + 0.3 * breathValue;
  return HEART_MIN_BPM + normalized * (HEART_MAX_BPM - HEART_MIN_BPM);
};

export const HeartRateGauge = () => {
  const heartProxyBpm = usePoseStore((state) => state.lastFrame?.vital_signs?.hr_proxy_bpm);
  const motionBand = usePoseStore((state) => state.features?.motion_band_power);
  const breathingBand = usePoseStore((state) => state.features?.breathing_band_power);
  
  const value = useMemo(
    () => deriveHeartRate(heartProxyBpm, motionBand, breathingBand),
    [heartProxyBpm, motionBand, breathingBand]
  );
  
  return (
    <GaugeArc
      value={value}
      min={HEART_MIN_BPM}
      max={HEART_MAX_BPM}
      unit="BPM"
      color={colors.danger}
      colorTo={colors.success}  // 渐变效果
    />
  );
};
```

### 置信度动画进度条

**VitalsScreen/index.tsx**:
```typescript
export default function VitalsScreen() {
  const classification = usePoseStore((state) => state.classification);
  const confidence = clampPercent(classification?.confidence ?? 0);
  
  // 使用 Reanimated 共享值
  const confidenceProgress = useSharedValue(0);
  
  // 置信度变化时触发动画
  useEffect(() => {
    confidenceProgress.value = withSpring(confidence, {
      damping: 16,
      stiffness: 150,
      mass: 1,
    });
  }, [confidence, confidenceProgress]);
  
  // 动画样式
  const animatedConfidenceStyle = useAnimatedStyle(() => ({
    width: `${confidenceProgress.value * 100}%`,
  }));
  
  // 根据运动级别选择颜色
  const classificationColor =
    classification?.motion_level === 'active'
      ? colors.success
      : classification?.motion_level === 'present_still'
        ? colors.warn
        : colors.muted;
  
  return (
    <View style={styles.classificationSection}>
      <ThemedText>Classification: {badgeLabel}</ThemedText>
      <View style={[styles.badgePill, { borderColor: classificationColor }]}>
        <ThemedText style={{ color: classificationColor }}>{badgeLabel}</ThemedText>
      </View>
      <View style={styles.confidenceBarTrack}>
        <Animated.View style={[styles.confidenceBarFill, animatedConfidenceStyle]} />
      </View>
      <ThemedText>{Math.round(confidence * 100)}%</ThemedText>
    </View>
  );
}
```

### RSSI 历史存储

**poseStore.ts**:
```typescript
const MAX_RSSI_HISTORY = 60;  // 存储最近 60 个数据点
const rssiHistory = new RingBuffer<number>(MAX_RSSI_HISTORY, (a, b) => a - b);

export const usePoseStore = create<PoseState>((set) => ({
  // ...
  rssiHistory: [],
  
  handleFrame: (frame) => {
    if (typeof frame.features?.mean_rssi === 'number') {
      rssiHistory.push(frame.features.mean_rssi);
    }
    
    set((state) => ({
      // ...
      rssiHistory: rssiHistory.toArray(),
    }));
  },
}));
```

### 数据格式化

**utils/formatters.ts**（推断）:
```typescript
// 格式化 RSSI 值
export const formatRssi = (rssi?: number): string => {
  if (!Number.isFinite(rssi)) return '--';
  return `${Math.round(rssi)} dBm`;
};

// 格式化置信度
export const formatConfidence = (confidence: number): string => {
  return `${Math.round(confidence * 100)}%`;
};
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `ui/mobile/src/screens/VitalsScreen/index.tsx` | VitalsScreen 主组件 |
| `ui/mobile/src/screens/VitalsScreen/BreathingGauge.tsx` | 呼吸率仪表盘 |
| `ui/mobile/src/screens/VitalsScreen/HeartRateGauge.tsx` | 心率代理仪表盘 |
| `ui/mobile/src/screens/VitalsScreen/MetricCard.tsx` | 指标卡片组件 |
| `ui/mobile/src/hooks/usePoseStream.ts` | Pose 数据流 Hook |
| `ui/mobile/src/stores/poseStore.ts` | Pose 状态管理 |
| `ui/mobile/src/components/GaugeArc.tsx` | 弧形仪表盘组件 |
| `ui/mobile/src/components/SparklineChart.tsx` | 迷你趋势图组件 |
| `ui/mobile/src/components/ConnectionBanner.tsx` | 连接状态指示 |

### 工具类

| 文件路径 | 职责 |
|----------|------|
| `ui/mobile/src/utils/ringBuffer.ts` | 环形缓冲区（RSSI 历史） |
| `ui/mobile/src/utils/formatters.ts` | 数据格式化（推断） |
| `ui/mobile/src/utils/colorMap.ts` | 数值到颜色映射 |

### 类型定义

| 文件路径 | 内容 |
|----------|------|
| `ui/mobile/src/types/sensing.ts` | FeatureSet、Classification、VitalsData 类型 |

---

## 依赖与外部交互

### 外部依赖

```json
{
  "react-native-reanimated": "动画效果（useSharedValue、withSpring）",
  "zustand": "状态管理",
  "react-native-svg": "SVG 仪表盘组件"
}
```

### 数据流向

```
后端 CSI 处理服务
    │
    ▼
WebSocket /ws/sensing
    │
    ▼
ws.service.ts
    │
    ▼
poseStore.handleFrame(frame)
    │
    ├──> features (FeatureSet)
    │       ├──> variance -> MetricCard
    │       ├──> motion_band_power -> HeartRateGauge/MetricCard
    │       ├──> breathing_band_power -> BreathingGauge/MetricCard
    │       └──> spectral_entropy -> MetricCard
    │
    ├──> classification (Classification)
    │       ├──> motion_level -> 分类徽章颜色
    │       └──> confidence -> 进度条动画
    │
    ├──> vital_signs (VitalsData)
    │       ├──> breathing_bpm -> BreathingGauge
    │       └──> hr_proxy_bpm -> HeartRateGauge
    │
    ├──> rssiHistory -> SparklineChart
    │
    └──> connectionStatus -> ConnectionBanner
```

### 与 LiveScreen 的关系

| 特性 | VitalsScreen | LiveScreen |
|------|--------------|------------|
| 主要可视化 | 数字仪表盘、趋势图 | 3D 高斯泼溅 |
| 数据关注点 | 生命体征、CSI 特征 | 姿态、位置 |
| 更新频率 | 与数据帧同步 | 与数据帧同步 |
| 共享状态 | poseStore | poseStore |

---

## 风险、边界与改进建议

### 已知风险

1. **心率代理准确性**
   - 风险：心率估算基于间接指标，准确性有限
   - 缓解：明确标注 "(estimated)"，使用渐变颜色提示风险
   - 改进：添加免责声明，强调非医疗用途

2. **呼吸率数据源不一致**
   - 风险：后端可能提供 `breathing_bpm` 或 `breathing_rate_bpm` 不同字段
   - 当前处理：VitalsData 类型定义包含多种字段名
   - 改进：统一后端字段命名

3. **动画性能**
   - 风险：频繁的数据更新可能导致动画性能问题
   - 缓解：使用 Reanimated 在 UI 线程执行动画
   - 改进：添加数据节流或批量更新

### 边界条件

| 场景 | 当前行为 | 建议改进 |
|------|----------|----------|
| 数据为 null/undefined | 显示 '--' 或 0 | 添加加载状态指示 |
| 置信度为 0 | 进度条宽度为 0 | 添加最小宽度或特殊提示 |
| RSSI 历史为空 | Sparkline 显示 [0] | 添加空状态提示 |
| 模拟模式 | 显示模拟数据 | 添加模拟模式指示器 |

### 改进建议

1. **E2E 测试完善**
   - 当前 `vitals_screen.yaml` 为空占位符
   - 建议添加测试流程：
     ```yaml
     appId: com.wifidensepose.mobile
     ---
     - launchApp
     - tapOn: "Vitals"
     
     # 测试1: 验证仪表盘显示
     - assertVisible: "BREATHING"
     - assertVisible: "HR PROXY"
     
     # 测试2: 验证分类显示
     - assertVisible: "Classification"
     - assertVisible: "ABSENT"  # 或 PRESENT_STILL / ACTIVE
     
     # 测试3: 验证指标卡片
     - assertVisible: "Variance"
     - assertVisible: "Motion Band"
     - assertVisible: "Breath Band"
     - assertVisible: "Spectral Entropy"
     
     # 测试4: 验证 RSSI 历史
     - assertVisible: "RSSI HISTORY"
     ```

2. **健康提示**
   - 添加免责声明："本应用提供的数据仅供参考，不构成医疗建议"
   - 心率异常时（>100 或 <50）添加视觉警告

3. **数据导出**
   - 添加生命体征历史数据导出功能
   - 支持 CSV 或 JSON 格式

4. **阈值配置**
   - 当前 BPM 范围是硬编码的
   - 建议添加到设置中，允许用户自定义正常范围

5. **趋势分析**
   - 当前仅显示实时值
   - 建议添加平均值、最大值、最小值统计

6. **多人员支持**
   - 当前假设单人员检测
   - 未来支持多人员时，需要重构为列表视图

7. **呼吸波形显示**
   - 当前仅显示 BPM 数值
   - 建议添加呼吸波形实时显示（类似心电图）
