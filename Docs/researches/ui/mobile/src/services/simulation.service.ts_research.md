# simulation.service.ts 深度研究文档

## 场景与职责

`simulation.service.ts` 是 WiFi DensePose 移动端应用的传感器数据模拟服务。当无法连接到真实的后端服务器时，该服务生成合成的感知数据帧（SensingFrame），用于应用演示、开发和测试。

**核心职责：**
- 生成逼真的 CSI（信道状态信息）感知数据帧
- 模拟人体存在检测、姿态估计和生命体征
- 提供连续的数据流用于 UI 展示
- 支持离线模式下的完整应用功能

## 功能点目的

### 1. 离线数据生成
- 无需真实硬件或后端服务器
- 生成与真实数据格式一致的 SensingFrame

### 2. 多维度模拟
- **信号场（Signal Field）**: 20x20 网格的空间信号分布
- **生命体征**: 呼吸频率、心率代理
- **运动检测**: 运动等级分类（缺席/静止/活跃）
- **存在检测**: 人员存在状态和置信度

### 3. 时间动态性
- 基于时间的正弦波生成动态数据
- 模拟呼吸、心跳的周期性变化
- 人员位置的平滑移动

### 4. 数据一致性
- 生成的数据符合 `SensingFrame` 类型定义
- 可被所有 UI 组件正常消费

## 具体技术实现

### 关键流程

#### 数据生成流程
```
1. 接收可选的 timeMs 参数（默认 Date.now()）
2. 计算时间因子 t = timeMs / 1000
3. 生成基础信号特征：
   - baseRssi: RSSI_BASE_DBM + sin(t * 0.5) * RSSI_AMPLITUDE_DBM
   - variance: VARIANCE_BASE + sin(t * 0.1) * VARIANCE_AMPLITUDE
   - motionBand: MOTION_BAND_MIN + |sin(t * 0.3)| * MOTION_BAND_AMPLITUDE
   - breathingBand: BREATHING_BAND_MIN + |sin(t * 0.05)| * BREATHING_BAND_AMPLITUDE
4. 计算存在/运动状态
5. 生成 20x20 信号场网格（使用高斯分布）
6. 计算生命体征（呼吸 BPM、心率代理）
7. 组装完整的 SensingFrame
```

#### 信号场生成算法
```
对于每个网格点 (x, z):
  1. 基础衰减场：基于到中心的距离
  2. 人体高斯分布：在 (bodyX, bodyY) 位置
  3. 呼吸高斯分布：在 (breathX, breathY) 位置
  4. 如果人员缺席，整体衰减 0.7
  5. 将值限制在 [0, 1] 范围
```

### 数据结构

```typescript
// 生成的感知数据帧
interface SensingFrame {
  type: 'sensing_update';
  timestamp: number;
  source: 'simulated';
  tick: number;                    // 模拟时钟 tick
  nodes: SensingNode[];            // 传感器节点数据
  features: FeatureSet;            // 特征集合
  classification: Classification;  // 分类结果
  signal_field: SignalField;       // 20x20 信号场
  vital_signs: VitalsData;         // 生命体征
  estimated_persons: number;       // 估计人数
}

// 传感器节点
interface SensingNode {
  node_id: number;
  rssi_dbm: number;
  position: [number, number, number];  // [x, y, z] 米
  amplitude: number[];
  subcarrier_count: number;
}

// 特征集合
interface FeatureSet {
  mean_rssi: number;
  variance: number;
  motion_band_power: number;
  breathing_band_power: number;
  spectral_entropy: number;
  std: number;
  dominant_freq_hz: number;
  change_points: number;
  spectral_power: number;
}

// 分类结果
interface Classification {
  motion_level: 'absent' | 'present_still' | 'active';
  presence: boolean;
  confidence: number;
}

// 信号场
interface SignalField {
  grid_size: [number, number, number];  // [20, 1, 20]
  values: number[];                     // 400 个值 (20*20)
}

// 生命体征
interface VitalsData {
  breathing_bpm: number;
  hr_proxy_bpm: number;
  confidence: number;
}
```

### 关键代码路径

**高斯分布函数：**
```typescript
function gaussian(x: number, y: number, cx: number, cy: number, sigma: number): number {
  const dx = x - cx;
  const dy = y - cy;
  return Math.exp(-(dx * dx + dy * dy) / (2 * sigma * sigma));
}
```

**信号场生成：**
```typescript
const values: number[] = [];
for (let z = 0; z < grid; z += 1) {
  for (let x = 0; x < grid; x += 1) {
    let value = Math.max(0, 1 - Math.sqrt((x - cx) ** 2 + (z - cy) ** 2) / (grid * 0.7)) * 0.3;
    value += gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);
    value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);
    if (!isPresent) {
      value *= 0.7;
    }
    values.push(clamp(value, 0, 1));
  }
}
```

**生命体征计算：**
```typescript
const breathingBpm = BREATHING_BPM_MIN + ((Math.sin(t * 0.07) + 1) * 0.5) * (BREATHING_BPM_MAX - BREATHING_BPM_MIN);
const hrProxy = HEART_BPM_MIN + ((Math.sin(t * 0.09) + 1) * 0.5) * (HEART_BPM_MAX - HEART_BPM_MIN);
```

**运动等级分类：**
```typescript
const isPresent = variance > SIGNAL_FIELD_PRESENCE_LEVEL;  // 0.8
const isActive = motionBand > 0.12;
const motionLevel = isActive ? 'active' : isPresent ? 'present_still' : 'absent';
```

## 关键代码路径与文件引用

### 本文件
- `/home/sansha/Github/RuView/ui/mobile/src/services/simulation.service.ts` (108 行)

### 依赖文件
| 路径 | 用途 |
|------|------|
| `@/constants/simulation` | 模拟参数常量（频率、振幅、范围等） |
| `@/types/sensing` | SensingFrame 类型定义 |

### 调用方
| 路径 | 用途 |
|------|------|
| `src/services/ws.service.ts` | WebSocket 服务在离线/模拟模式下调用 |
| `src/__tests__/services/simulation.service.test.ts` | 单元测试 |

### 测试文件
| 路径 | 说明 |
|------|------|
| `src/__tests__/services/simulation.service.test.ts` | 单元测试（88行），验证数据格式和范围 |

### 常量定义
| 路径 | 说明 |
|------|------|
| `src/constants/simulation.ts` | 模拟参数常量 |

## 依赖与外部交互

### 外部依赖
- **@/constants/simulation**: 定义模拟参数
- **@/types/sensing**: 定义数据类型

### 模拟参数常量
```typescript
// 时间间隔
SIMULATION_TICK_INTERVAL_MS = 500;  // 每 500ms 生成一帧
SIMULATION_GRID_SIZE = 20;          // 20x20 信号场网格

// RSSI 模拟
RSSI_BASE_DBM = -45;        // 基础 RSSI
RSSI_AMPLITUDE_DBM = 3;     // RSSI 波动幅度

// 方差模拟
VARIANCE_BASE = 1.5;
VARIANCE_AMPLITUDE = 1.0;

// 运动频带
MOTION_BAND_MIN = 0.05;
MOTION_BAND_AMPLITUDE = 0.15;

// 呼吸频带
BREATHING_BAND_MIN = 0.03;
BREATHING_BAND_AMPLITUDE = 0.08;

// 存在检测阈值
SIGNAL_FIELD_PRESENCE_LEVEL = 0.8;

// 生命体征范围
BREATHING_BPM_MIN = 12;
BREATHING_BPM_MAX = 24;
HEART_BPM_MIN = 58;
HEART_BPM_MAX = 96;
```

### 运行时交互
- **ws.service.ts**: 在连接失败或 URL 为空时启动模拟模式
- **UI 组件**: 消费生成的 SensingFrame 数据展示热力图、生命体征等

## 风险、边界与改进建议

### 风险点

1. **数据真实性**
   - 模拟数据基于简单正弦波，与真实 CSI 数据差异较大
   - 可能掩盖真实场景下的算法问题
   - **建议**: 添加真实数据采样和回放功能

2. **性能问题**
   - 每次调用生成 400 个网格点的信号场
   - 高频调用（如 100ms 间隔）可能导致性能问题
   - **建议**: 添加缓存机制或 Web Worker 支持

3. **时间同步**
   - 使用 `Date.now()` 可能导致不同设备时间不一致
   - **建议**: 支持传入外部时间源

4. **随机性不足**
   - 纯确定性正弦波，缺乏真实噪声
   - **建议**: 添加 Perlin 噪声或真实噪声采样

### 边界情况

1. **时间参数边界**
   - `timeMs` 为负数或极大值时，sin 计算仍正常
   - 但 tick 计算可能溢出

2. **网格边界**
   - 人员位置计算使用 `grid / 2` 为中心
   - 移动范围通过 sin/cos 限制在合理范围

3. **数值范围**
   - 所有输出值通过 `clamp()` 限制在 [0, 1] 或指定范围
   - 避免异常值导致 UI 渲染问题

### 改进建议

1. **添加噪声模拟**
```typescript
function perlinNoise(x: number, y: number): number {
  // 使用 Simplex 噪声或 Perlin 噪声
  // 增加数据真实感
}

// 在信号场生成中添加噪声
value += perlinNoise(x * 0.1, z * 0.1) * 0.05;
```

2. **支持多场景模拟**
```typescript
export type SimulationScenario = 'normal' | 'empty' | 'active' | 'sleeping';

export function generateSimulatedData(timeMs = Date.now(), scenario: SimulationScenario = 'normal'): SensingFrame {
  switch (scenario) {
    case 'empty':
      return generateEmptyRoom(timeMs);
    case 'active':
      return generateActiveMovement(timeMs);
    // ...
  }
}
```

3. **性能优化**
```typescript
// 使用缓存避免重复计算
const signalFieldCache = new Map<number, number[]>();

function getCachedSignalField(tick: number): number[] {
  if (!signalFieldCache.has(tick)) {
    signalFieldCache.set(tick, generateSignalField(tick));
  }
  return signalFieldCache.get(tick)!;
}
```

4. **真实数据回放**
```typescript
export function createPlaybackService(recording: SensingFrame[]) {
  let index = 0;
  return {
    next(): SensingFrame {
      return recording[index++ % recording.length];
    }
  };
}
```

5. **可配置参数**
```typescript
export interface SimulationConfig {
  gridSize?: number;
  breathingRate?: number;
  motionLevel?: number;
  noiseLevel?: number;
}

export function generateSimulatedData(timeMs = Date.now(), config: SimulationConfig = {}): SensingFrame {
  const { gridSize = 20, breathingRate = 0.07 } = config;
  // 使用配置参数
}
```

6. **添加更多传感器节点**
```typescript
// 当前只有 1 个节点，可以模拟多节点部署
nodes: [
  { node_id: 1, rssi_dbm: baseRssi, position: [2, 0, 1.5], ... },
  { node_id: 2, rssi_dbm: baseRssi - 10, position: [-2, 0, 1.5], ... },
  { node_id: 3, rssi_dbm: baseRssi - 5, position: [0, 0, -1.5], ... },
]
```

7. **导出用于测试的辅助函数**
```typescript
// 导出内部函数供单元测试使用
export { gaussian, clamp };

// 添加更多测试场景
export function generateStaticFrame(): SensingFrame {
  // 生成静态帧用于快照测试
}
```
