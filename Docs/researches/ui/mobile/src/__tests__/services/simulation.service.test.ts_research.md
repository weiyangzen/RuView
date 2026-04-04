# simulation.service.test.ts 深度研究文档

## 文件基本信息
- **文件路径**: `ui/mobile/src/__tests__/services/simulation.service.test.ts`
- **文件大小**: 3,504 bytes
- **测试目标**: `ui/mobile/src/services/simulation.service.ts`
- **测试框架**: Jest

---

## 场景与职责

### 测试场景
本测试文件针对 **感知数据模拟服务** 进行单元测试。该服务在无法连接真实感知服务器时生成合成数据，用于：
1. 前端开发和 UI 调试
2. 演示模式（Demo Mode）
3. Web 端测试（无真实硬件支持）
4. 连接失败后的降级体验

### 核心职责
1. **生成合成感知帧**: 模拟 `SensingFrame` 数据结构
2. **时间驱动动画**: 基于时间戳生成周期性变化的数据
3. **物理合理性**: 模拟信号传播、人体运动、呼吸等物理现象
4. **数据完整性**: 确保所有必要字段都存在且符合类型约束

---

## 功能点目的

### 1. SensingFrame 结构验证
**目的**: 确保生成的模拟数据符合 `SensingFrame` 类型定义，可被下游组件正常消费。

**测试覆盖**:
- 基础字段: `type`, `timestamp`, `source`, `tick`
- 节点数组: `nodes` 包含至少一个节点
- 特征集: `features` 包含所有数值字段
- 分类结果: `classification` 包含运动级别和置信度
- 信号场: `signal_field` 包含网格尺寸和数值数组

### 2. 信号场数据验证
**目的**: 验证 3D 信号场数据的空间分布和数值范围。

**测试覆盖**:
- 网格尺寸: `[20, 1, 20]` 表示 20x20 的平面网格
- 数值数量: 400 个值（20x20）
- 数值范围: 所有值在 [0, 1] 范围内

### 3. 时变特性验证
**目的**: 验证数据随时间变化，模拟真实场景的动态性。

**测试覆盖**:
- 不同时间戳产生不同 RSSI 值
- 支持自定义时间参数

### 4. 生命体征数据
**目的**: 模拟呼吸和心率数据，支持健康监测场景。

**测试覆盖**:
- `vital_signs` 对象存在
- 呼吸频率、心率代理、置信度字段存在且为数值

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                   SimulationService 架构                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   generateSimulatedData(timeMs = Date.now())                     │
│                    │                                             │
│                    ▼                                             │
│   ┌─────────────────────────────────────────┐                   │
│   │  时间归一化: t = timeMs / 1000 (秒)      │                   │
│   └─────────────────┬───────────────────────┘                   │
│                     │                                            │
│        ┌────────────┼────────────┬────────────┐                 │
│        ▼            ▼            ▼            ▼                 │
│   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐           │
│   │ 基础RSSI │  │  方差   │  │运动频带 │  │呼吸频带 │           │
│   │ sin(0.5t)│  │sin(0.1t)│  │sin(0.3t)│  │sin(0.05t)│          │
│   └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘           │
│        │            │            │            │                 │
│        └────────────┴────────────┴────────────┘                 │
│                     │                                            │
│                     ▼                                            │
│   ┌─────────────────────────────────────────┐                   │
│   │       信号场生成 (20x20 网格)            │                   │
│   │  - 基础场: 距离中心衰减                  │                   │
│   │  - 人体高斯分布: σ=3.4, 位置随时间移动   │                   │
│   │  - 呼吸高斯分布: σ=6, 独立运动           │                   │
│   └─────────────────┬───────────────────────┘                   │
│                     │                                            │
│                     ▼                                            │
│   ┌─────────────────────────────────────────┐                   │
│   │         组装 SensingFrame               │                   │
│   │  - 存在检测: variance > 0.8             │                   │
│   │  - 运动级别: motionBand > 0.12          │                   │
│   │  - 生命体征: 呼吸 12-24 BPM             │                   │
│   │  - 心率代理: 58-96 BPM                  │                   │
│   └─────────────────────────────────────────┘                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 核心算法

#### 高斯分布函数
```typescript
function gaussian(x: number, y: number, cx: number, cy: number, sigma: number): number {
  const dx = x - cx;
  const dy = y - cy;
  return Math.exp(-(dx * dx + dy * dy) / (2 * sigma * sigma));
}
// 用途: 模拟人体和呼吸信号的空间分布
```

#### 信号场合成
```typescript
// 基础场: 从中心向外衰减
let value = Math.max(0, 1 - distance / (grid * 0.7)) * 0.3;

// 人体信号: 随时间移动的高斯分布
value += gaussian(x, z, bodyX, bodyY, 3.4) * (0.3 + motionBand * 3);

// 呼吸信号: 独立移动的高斯分布
value += gaussian(x, z, breathX, breathY, 6) * (0.15 + breathingBand * 2);

// 不存在时整体衰减
if (!isPresent) value *= 0.7;
```

### 数据结构

#### SensingFrame 完整结构
```typescript
{
  type: 'sensing_update',
  timestamp: number,           // 输入时间戳
  source: 'simulated',
  tick: number,                // 时间计数器
  nodes: [{
    node_id: 1,
    rssi_dbm: number,          // 基础 RSSI (正弦变化)
    position: [2, 0, 1.5],     // 固定位置
    amplitude: [number],
    subcarrier_count: 1,
  }],
  features: {
    mean_rssi: number,
    variance: number,
    motion_band_power: number,
    breathing_band_power: number,
    spectral_entropy: number,
    std: number,
    dominant_freq_hz: number,
    change_points: number,
    spectral_power: number,
  },
  classification: {
    motion_level: 'absent' | 'present_still' | 'active',
    presence: boolean,
    confidence: number,
  },
  signal_field: {
    grid_size: [20, 1, 20],
    values: number[],          // 400 个 [0,1] 值
  },
  vital_signs: {
    breathing_bpm: number,     // 12-24 范围
    hr_proxy_bpm: number,      // 58-96 范围
    confidence: number,        // 0.6-1.0
  },
  estimated_persons: number,   // 0 或 1
}
```

### 模拟参数常量

```typescript
// ui/mobile/src/constants/simulation.ts
SIMULATION_TICK_INTERVAL_MS = 500;   // 模拟帧率
SIMULATION_GRID_SIZE = 20;            // 信号场网格大小

RSSI_BASE_DBM = -45;                  // 基础 RSSI
RSSI_AMPLITUDE_DBM = 3;               // RSSI 变化幅度

VARIANCE_BASE = 1.5;                  // 基础方差
VARIANCE_AMPLITUDE = 1.0;             // 方差变化幅度

MOTION_BAND_MIN = 0.05;               // 运动频带最小值
MOTION_BAND_AMPLITUDE = 0.15;         // 运动频带幅度

BREATHING_BPM_MIN = 12;               // 最小呼吸频率
BREATHING_BPM_MAX = 24;               // 最大呼吸频率

SIGNAL_FIELD_PRESENCE_LEVEL = 0.8;    // 存在检测阈值
```

---

## 关键代码路径与文件引用

### 被测文件
```
ui/mobile/src/services/simulation.service.ts
```

### 依赖文件
| 路径 | 用途 |
|------|------|
| `ui/mobile/src/constants/simulation.ts` | 模拟参数常量 |
| `ui/mobile/src/types/sensing.ts` | SensingFrame 类型定义 |

### 调用方
- **ws.service.ts**: 连接失败或空 URL 时启动模拟模式
- **测试/开发**: 用于 UI 组件开发和测试

---

## 依赖与外部交互

### 无外部运行时依赖
该服务为纯计算模块，不依赖：
- 网络连接
- 原生模块
- 浏览器 API
- 文件系统

### 数学运算依赖
仅使用 JavaScript 标准 Math 库：
- `Math.sin()` / `Math.cos()`: 周期性变化
- `Math.exp()`: 高斯分布
- `Math.sqrt()`: 距离计算
- `Math.max()` / `Math.min()`: 数值裁剪

---

## 风险、边界与改进建议

### 已知风险

#### 1. 模拟数据与真实数据差异
**风险**: 模拟数据过于理想化，可能导致 UI 在真实场景下表现异常
**差异点**:
- 真实 RSSI 有噪声和突发变化
- 真实多径效应更复杂
- 真实设备有丢包和延迟

**建议**: 添加噪声生成器和随机丢包模拟

#### 2. 性能问题（大规模网格）
**风险**: 当前 20x20 网格生成 400 个点，若增大网格会导致计算量平方增长
**当前复杂度**: O(n²) 每帧
**建议**: 考虑使用 Web Worker 或简化算法

#### 3. 时间戳依赖
**风险**: 使用 `Date.now()` 在测试时可能导致非确定性结果
**当前处理**: 测试传入固定时间戳
**建议**: 始终要求显式传入时间参数

### 边界情况

| 场景 | 当前行为 | 风险等级 |
|------|----------|----------|
| 负时间戳 | 正常计算 | 低 |
| 极大时间戳 | 正弦函数周期性处理 | 低 |
| timeMs = 0 | 产生确定性的初始状态 | 低 |
| timeMs = undefined | 使用 Date.now() | 低 |

### 改进建议

#### 1. 添加噪声生成
```typescript
function addNoise(value: number, snr: number): number {
  const noise = (Math.random() - 0.5) * 2 / snr;
  return value + noise;
}
```

#### 2. 支持多节点模拟
```typescript
// 当前只有 node_id: 1
// 建议支持配置节点数量和位置
interface SimulationConfig {
  nodeCount: number;
  nodePositions: [number, number, number][];
}
```

#### 3. 场景预设
```typescript
const SCENARIOS = {
  empty: { presence: false, motion: false },
  sleeping: { presence: true, motion: false, breathing: true },
  working: { presence: true, motion: true, breathing: true },
  multiPerson: { estimatedPersons: 2 },
};
```

#### 4. 性能优化
```typescript
// 使用缓存避免重复计算
const signalFieldCache = new Map<number, number[]>();

function generateSignalField(seed: number): number[] {
  if (signalFieldCache.has(seed)) {
    return signalFieldCache.get(seed)!;
  }
  // ... 计算
  signalFieldCache.set(seed, result);
  return result;
}
```

### 测试改进建议
1. **添加性能测试**: 验证 1000 次调用的执行时间
2. **添加随机性测试**: 验证不同时间戳产生不同结果
3. **添加数值范围测试**: 验证所有数值在预期范围内
4. **添加场景测试**: 验证 presence/motion 状态转换

---

## 总结

`simulation.service.test.ts` 全面验证了模拟数据生成服务的正确性。该服务使用数学模型生成逼真的感知数据，支持开发和演示场景。当前实现简洁高效，但可以考虑添加噪声模拟和多场景支持，使其更接近真实数据特征。
