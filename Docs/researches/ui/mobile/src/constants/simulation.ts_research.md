# simulation.ts 深度研究文档

## 文件信息
- **路径**: `ui/mobile/src/constants/simulation.ts`
- **大小**: 591 bytes
- **类型**: TypeScript 常量定义文件
- **所属模块**: WiFi-DensePose Mobile UI - 模拟数据层

---

## 场景与职责

### 业务场景
`simulation.ts` 定义了 WiFi-DensePose 移动应用中**模拟数据生成**的所有配置参数。当应用无法连接到真实的后端服务时，会启动模拟模式生成合成数据，确保 UI 可以正常展示和交互。这在以下场景尤为重要：

1. **开发调试**: 无需真实硬件即可开发和测试 UI
2. **演示展示**: 向客户展示产品功能时无需部署完整系统
3. **离线使用**: 网络不可用时提供降级体验
4. **自动化测试**: 提供可预测的数据输入进行 UI 测试

### 核心职责
1. **时间控制**: 定义模拟数据生成的时间间隔
2. **信号参数**: 配置模拟 WiFi CSI 信号的基础值和波动范围
3. **生理参数**: 定义模拟生命体征（呼吸、心率）的合理范围
4. **检测阈值**: 设置存在检测和运动检测的判定阈值

---

## 功能点目的

### 1. 时间控制参数
```typescript
export const SIMULATION_TICK_INTERVAL_MS = 500;
export const SIMULATION_GRID_SIZE = 20;
```

| 常量 | 值 | 说明 |
|------|-----|------|
| `SIMULATION_TICK_INTERVAL_MS` | 500ms | 模拟数据生成频率（2Hz） |
| `SIMULATION_GRID_SIZE` | 20 | 信号场网格大小（20x20） |

**设计考量**:
- 500ms 间隔与真实传感器数据率匹配（CSI 采样率通常为 100-1000Hz，但前端展示不需要那么高频率）
- 20x20 网格提供 400 个数据点，足够展示人体轮廓而不过度消耗计算资源

### 2. RSSI 信号参数
```typescript
export const RSSI_BASE_DBM = -45;
export const RSSI_AMPLITUDE_DBM = 3;
```

| 常量 | 值 | 物理意义 |
|------|-----|----------|
| `RSSI_BASE_DBM` | -45 dBm | 基础信号强度（较强信号） |
| `RSSI_AMPLITUDE_DBM` | 3 dBm | 信号波动幅度 |

**物理背景**:
- RSSI (Received Signal Strength Indicator) 表示接收信号强度
- -45 dBm 是典型的近距离 WiFi 信号强度（-30 到 -50 dBm 为强信号）
- 3 dBm 的波动模拟人体移动对信号的影响

### 3. 方差参数
```typescript
export const VARIANCE_BASE = 1.5;
export const VARIANCE_AMPLITUDE = 1.0;
```

| 常量 | 值 | 说明 |
|------|-----|------|
| `VARIANCE_BASE` | 1.5 | 基础方差值 |
| `VARIANCE_AMPLITUDE` | 1.0 | 方差波动范围 |

**用途**: 方差用于检测环境变化，高方差通常表示有人体活动。

### 4. 频带功率参数
```typescript
export const MOTION_BAND_MIN = 0.05;
export const MOTION_BAND_AMPLITUDE = 0.15;
export const BREATHING_BAND_MIN = 0.03;
export const BREATHING_BAND_AMPLITUDE = 0.08;
```

| 常量 | 值 | 频段 | 用途 |
|------|-----|------|------|
| `MOTION_BAND_MIN` | 0.05 | 运动频段 | 人体大幅度运动检测 |
| `MOTION_BAND_AMPLITUDE` | 0.15 | 运动频段 | 运动强度变化范围 |
| `BREATHING_BAND_MIN` | 0.03 | 呼吸频段 | 呼吸引起的微动检测 |
| `BREATHING_BAND_AMPLITUDE` | 0.08 | 呼吸频段 | 呼吸强度变化范围 |

**信号处理背景**:
- CSI 信号在频域可分为不同频段
- 呼吸频段：约 0.1-0.5 Hz（6-30 次/分钟）
- 运动频段：> 0.5 Hz（人体活动）

### 5. 存在检测阈值
```typescript
export const SIGNAL_FIELD_PRESENCE_LEVEL = 0.8;
```

**判定逻辑**: 当 `variance > SIGNAL_FIELD_PRESENCE_LEVEL` 时，判定为有人存在。

### 6. 生命体征范围
```typescript
export const BREATHING_BPM_MIN = 12;
export const BREATHING_BPM_MAX = 24;
export const HEART_BPM_MIN = 58;
export const HEART_BPM_MAX = 96;
```

| 常量 | 值 | 说明 |
|------|-----|------|
| `BREATHING_BPM_MIN` | 12 | 最低呼吸频率（次/分钟） |
| `BREATHING_BPM_MAX` | 24 | 最高呼吸频率（次/分钟） |
| `HEART_BPM_MIN` | 58 | 最低心率（次/分钟） |
| `HEART_BPM_MAX` | 96 | 最高心率（次/分钟） |

**医学参考**:
- 正常成人呼吸频率：12-20 次/分钟
- 正常成人心率：60-100 次/分钟
- 设置略宽的范围以覆盖边缘情况

---

## 具体技术实现

### 数据生成算法

**文件**: `ui/mobile/src/services/simulation.service.ts`

模拟数据生成使用**正弦波叠加**算法，模拟真实信号的周期性特征：

```typescript
function generateSimulatedData(timeMs = Date.now()): SensingFrame {
  const t = timeMs / 1000;

  // 基础信号（缓慢变化）
  const baseRssi = RSSI_BASE_DBM + Math.sin(t * 0.5) * RSSI_AMPLITUDE_DBM;
  const variance = VARIANCE_BASE + Math.sin(t * 0.1) * VARIANCE_AMPLITUDE;
  
  // 频带功率（不同频率的正弦波）
  const motionBand = MOTION_BAND_MIN + Math.abs(Math.sin(t * 0.3)) * MOTION_BAND_AMPLITUDE;
  const breathingBand = BREATHING_BAND_MIN + Math.abs(Math.sin(t * 0.05)) * BREATHING_BAND_AMPLITUDE;

  // 存在/活动检测
  const isPresent = variance > SIGNAL_FIELD_PRESENCE_LEVEL;
  const isActive = motionBand > 0.12;

  // 信号场生成（高斯分布模拟人体位置）
  const values: number[] = [];
  for (let z = 0; z < SIMULATION_GRID_SIZE; z++) {
    for (let x = 0; x < SIMULATION_GRID_SIZE; x++) {
      let value = /* 高斯分布计算 */;
      value += gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
      value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);
      values.push(clamp(value, 0, 1));
    }
  }

  // 生命体征（在合理范围内波动）
  const breathingBpm = BREATHING_BPM_MIN + ((Math.sin(t * 0.07) + 1) * 0.5) * (BREATHING_BPM_MAX - BREATHING_BPM_MIN);
  const hrProxy = HEART_BPM_MIN + ((Math.sin(t * 0.09) + 1) * 0.5) * (HEART_BPM_MAX - HEART_BPM_MIN);

  return { /* SensingFrame 对象 */ };
}
```

### 高斯分布函数
```typescript
function gaussian(x: number, y: number, cx: number, cy: number, sigma: number): number {
  const dx = x - cx;
  const dy = y - cy;
  return Math.exp(-(dx * dx + dy * dy) / (2 * sigma * sigma));
}
```
**作用**: 模拟人体在空间中对 WiFi 信号的影响，中心强、边缘弱。

### 数值限制函数
```typescript
function clamp(v: number, min: number, max: number): number {
  return Math.max(min, Math.min(max, v));
}
```

---

## 关键代码路径与文件引用

### 引用关系图

```
simulation.ts
├── simulation.service.ts (数据生成器)
│   ├── SIMULATION_TICK_INTERVAL_MS → 定时器间隔
│   ├── SIMULATION_GRID_SIZE → 信号场网格
│   ├── RSSI_* → 信号强度模拟
│   ├── VARIANCE_* → 方差模拟
│   ├── MOTION_BAND_* → 运动检测
│   ├── BREATHING_BAND_* → 呼吸检测
│   ├── SIGNAL_FIELD_PRESENCE_LEVEL → 存在判定
│   └── *_BPM_* → 生命体征范围
├── ws.service.ts (WebSocket 服务)
│   └── SIMULATION_TICK_INTERVAL_MS → 模拟模式定时器
├── HeartRateGauge.tsx (心率仪表盘)
│   └── 使用 BPM 范围进行显示
└── BreathingGauge.tsx (呼吸仪表盘)
    └── 使用 BPM 范围进行显示
```

### 核心调用链路

**链路 1**: WebSocket 服务 → 模拟模式
```
ws.service.ts:connect()
  → url 为空时启动模拟
    → startSimulation()
      → setInterval(SIMULATION_TICK_INTERVAL_MS)
        → generateSimulatedData()
          → 使用 simulation.ts 所有常量
```

**链路 2**: WebSocket 重连失败 → 降级模拟
```
ws.service.ts:scheduleReconnect()
  → reconnectAttempt >= MAX_RECONNECT_ATTEMPTS
    → handleStatusChange('simulated')
      → startSimulation()
```

---

## 依赖与外部交互

### 内部依赖

| 文件 | 依赖类型 | 说明 |
|------|----------|------|
| `simulation.service.ts` | 主要消费者 | 使用所有常量生成模拟数据 |
| `ws.service.ts` | 定时器配置 | 使用 `SIMULATION_TICK_INTERVAL_MS` |
| `HeartRateGauge.tsx` | 显示范围 | 使用 `HEART_BPM_*` 定义显示范围 |
| `BreathingGauge.tsx` | 显示范围 | 使用 `BREATHING_BPM_*` 定义显示范围 |

### 类型定义关联

**文件**: `ui/mobile/src/types/sensing.ts`

```typescript
export interface SensingFrame {
  type?: string;
  timestamp?: number;
  source?: 'simulated' | string;  // 标记数据来源
  tick?: number;
  nodes: SensingNode[];
  features: FeatureSet;
  classification: Classification;
  signal_field: SignalField;
  vital_signs?: VitalsData;
  estimated_persons?: number;
}

export interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  spectral_entropy: number;
  // ...
}
```

---

## 风险、边界与改进建议

### 当前风险

#### 1. 硬编码参数缺乏配置化
所有参数都是编译时常量，无法根据设备或环境调整。

**风险场景**:
- 不同房间大小需要不同的 `SIMULATION_GRID_SIZE`
- 不同人群（婴儿/老人）需要不同的 BPM 范围
- 不同 WiFi 环境需要不同的 RSSI 基准

**建议**: 将关键参数移至可配置状态：
```typescript
// 建议改为从 settings store 读取
const simulationConfig = useSettingsStore((state) => state.simulationConfig);
```

#### 2. 模拟数据过于规律
当前使用简单正弦波，真实 CSI 信号包含更多噪声和随机性。

**改进方向**:
```typescript
// 添加随机噪声
const noise = (Math.random() - 0.5) * NOISE_AMPLITUDE;
const baseRssi = RSSI_BASE_DBM + Math.sin(t * 0.5) * RSSI_AMPLITUDE_DBM + noise;
```

#### 3. 与真实数据差异明显
模拟数据缺少真实 CSI 的某些特征（如子载波差异、相位信息）。

**建议**: 添加"真实数据录制回放"模式，使用真实采集的数据样本。

#### 4. 常量分散导致不一致
`HeartRateGauge.tsx` 和 `BreathingGauge.tsx` 中定义了独立的显示范围：

```typescript
// HeartRateGauge.tsx (本地定义)
const HEART_MIN_BPM = 40;
const HEART_MAX_BPM = 120;

// simulation.ts
export const HEART_BPM_MIN = 58;
export const HEART_BPM_MAX = 96;
```

**风险**: 模拟生成的心率（58-96）与仪表盘显示范围（40-120）不一致，可能导致 UI 显示异常。

**建议**: 统一 BPM 范围定义：
```typescript
// constants/vitals.ts
export const VITALS_RANGES = {
  HEART: { MIN: 40, MAX: 120, NORMAL_MIN: 58, NORMAL_MAX: 96 },
  BREATHING: { MIN: 0, MAX: 30, NORMAL_MIN: 12, NORMAL_MAX: 24 },
} as const;
```

### 边界情况

#### 1. 模拟模式与真实数据切换
当 WebSocket 连接恢复时，应用需要从模拟数据平滑过渡到真实数据：

```typescript
// ws.service.ts
socket.onopen = () => {
  this.reconnectAttempt = 0;
  this.stopSimulation();  // 停止模拟
  this.handleStatusChange('connected');
};
```

**潜在问题**: 切换时可能出现数据跳变。

#### 2. 多实例冲突
`ws.service.ts` 和 `simulation.service.ts` 都使用 `SIMULATION_TICK_INTERVAL_MS`，但由不同定时器控制，可能产生竞态。

### 改进建议

#### 1. 参数配置化
```typescript
// stores/settingsStore.ts
interface SettingsState {
  simulationConfig: {
    tickIntervalMs: number;
    gridSize: number;
    rssiBaseDbm: number;
    breathingBpmRange: [number, number];
    heartBpmRange: [number, number];
  };
}
```

#### 2. 添加数据真实性标记
```typescript
export interface SensingFrame {
  source: 'simulated' | 'real';
  simulationParams?: {
    seed: number;
    version: string;
  };
}
```

#### 3. 场景预设
```typescript
export const SIMULATION_PRESETS = {
  NORMAL: { /* 正常成人参数 */ },
  INFANT: { /* 婴儿参数 */ },
  ELDERLY: { /* 老人参数 */ },
  EMPTY: { /* 无人场景 */ },
} as const;
```

#### 4. 性能优化
对于低端设备，可以降低 `SIMULATION_GRID_SIZE` 或减少计算复杂度。

---

## 附录：完整源码

```typescript
export const SIMULATION_TICK_INTERVAL_MS = 500;
export const SIMULATION_GRID_SIZE = 20;

export const RSSI_BASE_DBM = -45;
export const RSSI_AMPLITUDE_DBM = 3;

export const VARIANCE_BASE = 1.5;
export const VARIANCE_AMPLITUDE = 1.0;

export const MOTION_BAND_MIN = 0.05;
export const MOTION_BAND_AMPLITUDE = 0.15;
export const BREATHING_BAND_MIN = 0.03;
export const BREATHING_BAND_AMPLITUDE = 0.08;

export const SIGNAL_FIELD_PRESENCE_LEVEL = 0.8;

export const BREATHING_BPM_MIN = 12;
export const BREATHING_BPM_MAX = 24;
export const HEART_BPM_MIN = 58;
export const HEART_BPM_MAX = 96;
```
