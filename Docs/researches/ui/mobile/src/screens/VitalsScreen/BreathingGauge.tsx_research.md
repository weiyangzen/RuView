# BreathingGauge.tsx 深度研究文档

## 场景与职责

**BreathingGauge** 是 RuView 移动应用生命体征监测模块中的呼吸频率仪表盘组件，负责可视化展示用户的呼吸频率（Breathing BPM）。该组件属于 VitalsScreen 屏幕的子组件，与 HeartRateGauge 并列展示，构成生命体征监测的核心 UI。

### 核心职责
1. 从全局状态获取呼吸相关数据（breathing_bpm 或 breathing_band_power）
2. 将原始数据转换为标准化的 BPM 值（0-30 范围）
3. 使用 GaugeArc 组件渲染半圆形仪表盘
4. 提供数据回退机制，确保 UI 始终有有效值显示

---

## 功能点目的

### 1. 呼吸频率可视化
- **目的**：实时展示用户呼吸频率，帮助用户了解自身呼吸状态
- **显示范围**：0-30 BPM（每分钟呼吸次数）
- **适用场景**：睡眠监测、冥想训练、呼吸训练、健康监测

### 2. 双数据源支持
- **优先使用**：`breathing_bpm` - 由感知服务器直接计算的真实呼吸频率
- **回退方案**：`breathing_band_power` - 呼吸频带功率，通过归一化计算估算 BPM
- **目的**：确保即使服务器未提供精确 BPM 时，UI 仍能基于信号特征显示估算值

### 3. 数值限制与保护
- **最小值**：0 BPM（呼吸停止/无数据）
- **最大值**：30 BPM（剧烈运动/异常呼吸）
- **目的**：防止异常数据导致 UI 显示异常，符合正常人类呼吸频率范围（12-20 BPM 正常，睡眠 8-12 BPM）

---

## 具体技术实现

### 关键数据结构

```typescript
// 从 poseStore 获取的数据结构
interface PoseState {
  features?: {
    breathing_band_power?: number;  // 呼吸频带功率值
  };
  lastFrame?: {
    vital_signs?: {
      breathing_bpm?: number;       // 真实呼吸频率
    };
  };
}
```

### 核心算法流程

#### 1. 数据推导函数 `deriveBreathingValue`

```typescript
const deriveBreathingValue = (
  breathingBand?: number,    // 呼吸频带功率（备选数据源）
  breathingBpm?: number,     // 真实呼吸频率（优先数据源）
): number => {
  // 优先级1：使用真实的 breathing_bpm
  if (typeof breathingBpm === 'number' && Number.isFinite(breathingBpm)) {
    return clamp(breathingBpm, BREATHING_MIN_BPM, BREATHING_MAX_BPM);
  }

  // 优先级2：从 breathing_band_power 估算
  const bandValue = typeof breathingBand === 'number' && Number.isFinite(breathingBand) 
    ? breathingBand 
    : 0;
  const normalized = clamp(bandValue / BREATHING_BAND_MAX, 0, 1);
  return normalized * BREATHING_MAX_BPM;
};
```

**算法解析**：
1. **优先检查**：首先检查 `breathingBpm` 是否为有效数字
2. **回退逻辑**：若无有效 BPM，使用 `breathing_band_power / 0.3` 进行归一化
3. **范围限制**：使用 `clamp` 函数确保结果在 0-30 范围内

#### 2. 归一化计算

```typescript
const BREATHING_BAND_MAX = 0.3;  // 呼吸频带功率最大值参考
const normalized = clamp(bandValue / 0.3, 0, 1);  // 0-1 范围
const bpm = normalized * 30;  // 映射到 0-30 BPM
```

**设计原理**：
- `BREATHING_BAND_MAX = 0.3` 是基于 CSI 信号特征的工程经验值
- 当呼吸频带功率达到 0.3 时，认为对应 30 BPM（极快呼吸）
- 线性映射简化了计算，实际场景可能需要非线性映射

### 性能优化

```typescript
const value = useMemo(
  () => deriveBreathingValue(breathingBand, breathingBpm),
  [breathingBand, breathingBpm],
);
```

- 使用 `useMemo` 缓存计算结果
- 仅在依赖数据变化时重新计算
- 避免每次渲染都执行浮点运算

---

## 关键代码路径与文件引用

### 组件文件结构

```
ui/mobile/src/screens/VitalsScreen/
├── BreathingGauge.tsx      # 本文件（呼吸仪表盘）
├── HeartRateGauge.tsx      # 心率仪表盘（并行组件）
├── MetricCard.tsx          # 指标卡片组件
└── index.tsx               # VitalsScreen 主屏幕
```

### 依赖关系图

```
BreathingGauge.tsx
├── React (useMemo)
├── react-native (View, StyleSheet)
├── @/stores/poseStore      # 全局状态管理
├── @/components/GaugeArc   # 仪表盘弧形组件
├── @/theme/colors          # 主题颜色
└── @/components/ThemedText # 主题文本组件
```

### 外部依赖详解

| 依赖 | 路径 | 用途 |
|------|------|------|
| poseStore | `src/stores/poseStore.ts` | 提供呼吸频率和频带功率数据 |
| GaugeArc | `src/components/GaugeArc.tsx` | 渲染 SVG 弧形仪表盘 |
| colors | `src/theme/colors.ts` | 使用 `accent` 颜色（#32B8C6） |
| ThemedText | `src/components/ThemedText.tsx` | 统一文本样式 |

### 数据流

```
感知服务器 (Rust)
    ↓ WebSocket
ws.service.ts
    ↓ 解析 SensingFrame
poseStore.handleFrame()
    ↓ 更新状态
BreathingGauge (usePoseStore selector)
    ↓ 计算 deriveBreathingValue
GaugeArc 渲染
```

---

## 依赖与外部交互

### 状态管理

```typescript
// 从 poseStore 订阅特定字段
const breathingBand = usePoseStore((state) => state.features?.breathing_band_power);
const breathingBpm = usePoseStore((state) => state.lastFrame?.vital_signs?.breathing_bpm);
```

**性能考虑**：
- 使用 Zustand 的选择器模式，仅订阅需要的字段
- 避免不必要的重渲染
- 组件只在其订阅的数据变化时更新

### GaugeArc 组件接口

```typescript
interface GaugeArcProps {
  value: number;      // 当前值（0-30）
  min?: number;       // 最小值（0）
  max: number;        // 最大值（30）
  label: string;      // 内部标签（空字符串）
  unit: string;       // 单位（"BPM"）
  color: string;      // 主色调（colors.accent）
  colorTo?: string;   // 渐变色（未使用）
  size?: number;      // 大小（默认 140）
}
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 估算精度问题
- **风险**：当使用 `breathing_band_power` 回退计算时，结果是线性估算，可能与真实 BPM 有偏差
- **场景**：CSI 信号质量差、多径干扰、用户距离传感器较远
- **影响**：显示值可能偏离实际呼吸频率

#### 2. 硬编码阈值
- **风险**：`BREATHING_BAND_MAX = 0.3` 是经验值，可能不适用于所有环境
- **建议**：考虑根据环境动态校准或配置化

#### 3. 数据类型检查
- **风险**：`Number.isFinite` 检查可能过于宽松，NaN 和 Infinity 被过滤但其他异常值仍可能通过
- **建议**：增加合理的生理范围验证（如 < 5 或 > 25 时标记为异常）

### 边界情况

| 场景 | 输入 | 输出 | 行为 |
|------|------|------|------|
| 无数据 | undefined | 0 | 显示 0 BPM |
| 负值 | -5 | 0 | clamp 到最小值 |
| 超范围 | 50 | 30 | clamp 到最大值 |
| NaN | NaN | 0（估算） | 使用 band power |
| 信号极弱 | 0.01 | 1 | 0.01/0.3*30 = 1 |

### 改进建议

#### 1. 动态校准机制
```typescript
// 建议：支持根据环境动态调整 BREATHING_BAND_MAX
const useCalibratedMax = () => {
  const [maxBand, setMaxBand] = useState(0.3);
  // 根据历史数据动态调整...
};
```

#### 2. 置信度指示
```typescript
// 建议：添加数据来源标识
const isEstimated = breathingBpm === undefined;
// UI 上显示估算标记，类似 HeartRateGauge 的 "(estimated)"
```

#### 3. 异常值过滤
```typescript
// 建议：增加生理合理性检查
const isPhysiologicallyValid = (bpm: number) => bpm >= 4 && bpm <= 40;
```

#### 4. 平滑处理
```typescript
// 建议：使用滑动平均减少抖动
const useSmoothedValue = (value: number, windowSize: number = 5) => {
  // 实现滑动窗口平均...
};
```

#### 5. 单元测试覆盖
建议添加以下测试用例：
- 双数据源优先级测试
- 边界值 clamp 测试
- 无效数据回退测试
- 性能测试（高频数据更新）

### 相关文件引用

- **类型定义**：`ui/mobile/src/types/sensing.ts` - `VitalsData`, `FeatureSet`
- **状态管理**：`ui/mobile/src/stores/poseStore.ts` - 全局状态定义
- **父组件**：`ui/mobile/src/screens/VitalsScreen/index.tsx` - 引用 BreathingGauge
- **仪表盘组件**：`ui/mobile/src/components/GaugeArc.tsx` - 可视化实现
