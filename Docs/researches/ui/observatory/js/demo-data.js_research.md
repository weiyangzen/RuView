# DemoDataGenerator 研究文档

## 1. 场景与职责

DemoDataGenerator 是 RuView Observatory 的**演示数据生成器**，用于在没有真实 WiFi 感知硬件的情况下生成合成 CSI（Channel State Information）数据。该模块模拟 12 种真实应用场景，生成符合 `SensingUpdate` 协议的数据，支持自动循环播放和场景间平滑过渡。

### 核心职责
- 生成 12 种不同场景的合成感知数据
- 模拟时序相关的噪声和生理信号（心率、呼吸）
- 提供场景间的余弦交叉淡入淡出过渡
- 支持自动循环和手动场景切换
- 生成符合真实物理特性的信号场和子载波数据

---

## 2. 功能点目的

### 2.1 场景模拟系统
**目的**：覆盖 WiFi 感知技术的主要应用场景，展示系统能力。

| 场景 ID | 场景名称 | 核心特征 | 典型应用 |
|---------|----------|----------|----------|
| 1 | empty_room | 环境噪声、干扰尖峰、日/夜漂移 | 基线校准 |
| 2 | single_breathing | HRV、呼吸性窦性心律不齐 | 健康监测 |
| 3 | two_walking | 碰撞避免、手机暂停、置信度下降 | 多人跟踪 |
| 4 | fall_event | 跌倒前绊倒、冲击尖峰、微动作 | 老人看护 |
| 5 | sleep_monitoring | 睡眠阶段、REM、呼吸暂停 | 睡眠分析 |
| 6 | intrusion_detect | 门压变化、谨慎移动、抽屉搜索 | 安防监控 |
| 7 | gesture_control | 手势签名、识别反馈 | 交互控制 |
| 8 | crowd_occupancy | 聚类、静止人员、进出检测 | 人流统计 |
| 9 | search_rescue | 扫描、误报、三角定位 | 搜救应用 |
| 10 | elderly_care | 步态不对称、逐渐过渡 | 养老护理 |
| 11 | fitness_tracking | 热身、强度递增、休息间隔 | 健身追踪 |
| 12 | security_patrol | 检查点暂停、异常累积 | 安保巡逻 |

### 2.2 噪声生成系统
**目的**：生成时间相关、空间相干的真实感噪声。

**Mulberry32 PRNG**：
- 确定性伪随机数生成器，基于种子可重现
- 实现：行 35-42

**时序相关噪声（1阶 IIR 低通滤波）**：
- 平滑因子：0.90-0.99
- 用途：RSSI、呼吸、心率、运动等通道
- 实现：行 50-63

**谐波噪声（Perlin-like）**：
- 基于正弦谐波的平滑噪声
- 八度数：3，倍频程频率比：2.17
- 用途：子载波变化、空间场噪声
- 实现：行 69-77

### 2.3 场景过渡系统
**目的**：实现场景间的平滑切换，避免突兀跳变。

- 过渡时长：2 秒（`CROSSFADE_DURATION`）
- 混合算法：余弦交叉淡入淡出
- 混合公式：`alpha = 0.5 + 0.5 * cos(π * (1 - t/duration))`
- 可混合字段：features、signal_field.values、vital_signs、nodes[0].amplitude

### 2.4 信号场生成
**目的**：模拟 WiFi 信号在空间中的分布。

**高斯场**：
- 单点存在：`_presenceField(cx, cz, radius, t)`
- 双点叠加：`_twoPresenceField(x1, z1, x2, z2, t)`
- 20x20 网格，值范围 [0, 1]

**特殊场**：
- 空房间：驻波模式 + 干扰尖峰
- 搜救场景：扫描光束 + 目标锁定渐变

---

## 3. 具体技术实现

### 3.1 核心类结构

```javascript
export class DemoDataGenerator {
  // 状态
  _scenarioIndex: number      // 当前场景索引
  _elapsed: number            // 场景内已运行时间
  _paused: boolean            // 暂停状态
  _cycleDuration: number      // 场景周期（默认 30s）
  _autoMode: boolean          // 自动循环模式
  
  // 核心方法
  update(dt) -> SensingUpdate // 每帧调用，返回数据
  _generate(scenarioIdx, t)   // 场景生成器分发
  _blend(a, b, alpha)         // 场景混合
}
```

### 3.2 噪声银行系统

每个场景拥有独立的噪声通道集合，避免场景间干扰：

```javascript
_noiseBanks[scenario] = {
  rssi:    _makeCorrelatedNoise(base + 1, 0.97, 1.5),
  breath:  _makeCorrelatedNoise(base + 2, 0.92, 0.3),
  hr:      _makeCorrelatedNoise(base + 3, 0.94, 1.0),
  motion:  _makeCorrelatedNoise(base + 4, 0.90, 0.5),
  field:   _makeCorrelatedNoise(base + 5, 0.96, 0.2),
  pos1/2:  _makeCorrelatedNoise(base + 6/7, 0.98, 0.15),
  env:     _makeCorrelatedNoise(base + 8, 0.99, 1.0),
  spike:   _makeCorrelatedNoise(base + 9, 0.80, 1.0),
}
```

### 3.3 数据契约（SensingUpdate）

```javascript
{
  type: 'sensing_update',
  timestamp: number,           // Unix 时间戳（秒）
  source: 'demo',
  scenario: string,            // 当前场景名称
  
  nodes: [{
    node_id: number,
    rssi_dbm: number,
    position: [x, y, z],
    amplitude: Float32Array(64),  // 64 子载波幅度
    subcarrier_count: 64
  }],
  
  features: {
    mean_rssi: number,
    variance: number,
    std: number,
    motion_band_power: number,
    breathing_band_power: number,
    dominant_freq_hz: number,
    spectral_power: number
  },
  
  classification: {
    motion_level: 'absent' | 'present_still' | 'active',
    presence: boolean,
    confidence: number,
    fall_detected?: boolean,
    // ... 场景特定字段
  },
  
  signal_field: {
    grid_size: [20, 1, 20],
    values: Array(400)  // 0-1 浮点数
  },
  
  vital_signs: {
    breathing_rate_bpm: number,
    heart_rate_bpm: number,
    breathing_confidence: number,
    heart_rate_confidence: number,
    hrv_ms?: number,
    rsa_active?: boolean
  },
  
  persons: [{
    id: string,
    position: [x, y, z],
    motion_score: number,  // 0-255
    pose: string,
    facing: number,        // 弧度
    // ... 场景特定字段
  }],
  
  estimated_persons: number,
  
  edge_modules: {
    // 场景特定的边缘模块输出
    [moduleName]: { ... }
  },
  
  _observatory: {
    subcarrier_iq: Array,
    per_subcarrier_variance: Float32Array(64)
  }
}
```

### 3.4 典型场景实现详解

#### 跌倒事件场景（_fallEvent）
时间线设计：
```
0-3s:   正常行走（preStumble）
3-5s:   绊倒阶段（stumbling），步态不稳
5-5.8s: 跌倒过程（inFall），冲击尖峰
5.8-8s: 跌倒后微动作（microMovement），尝试起身
8s+:    静止状态（postFall）
```

心率变化模拟：
```javascript
let hrRate = 72;
if (stumbling) hrRate = 72 + stumbleIntensity * 15;  // 焦虑上升
else if (inFall) hrRate = 90 + impactSpike * 30;      // 冲击时飙升
else if (postFall) hrRate = 108 - _smoothstep(...) * 30;  // 逐渐恢复
```

#### 睡眠监测场景（_sleepMonitoring）
30 秒压缩周期模拟完整睡眠循环：
```
0-4s:   浅睡眠（light）
4-10s:  深睡眠（deep）
10-14s: REM 睡眠，眼动伪影
14-16s: 体位变换
16-18s: 回到浅睡眠
18-22s: 呼吸暂停前兆（呼吸不规则）
22-26s: 完全呼吸暂停
26-30s: 恢复（喘息后正常化）
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
- **主文件**：`ui/observatory/js/demo-data.js` (1794 行)

### 4.2 核心方法索引

```javascript
// 构造函数与公共 API（行 121-158）
constructor()
currentScenario getter
paused getter/setter
cycleScenario()
setScenario(name)
setCycleDuration(seconds)
update(dt)

// 场景生成器（行 191-208）
_generate(scenarioIdx, t)

// 12 个场景实现（行 234-1675）
_emptyRoom(t)           // 行 235-290
_singleBreathing(t)     // 行 296-356
_twoWalking(t)          // 行 362-438
_fallEvent(t)           // 行 444-565
_sleepMonitoring(t)     // 行 571-709
_intrusionDetect(t)     // 行 715-846
_gestureControl(t)      // 行 852-963
_crowdOccupancy(t)      // 行 969-1115
_searchRescue(t)        // 行 1121-1241
_elderlyCare(t)         // 行 1247-1381
_fitnessTracking(t)     // 行 1387-1515
_securityPatrol(t)      // 行 1521-1675

// 辅助方法（行 1679-1793）
_flatField(base)
_presenceField(cx, cz, radius, t)
_twoPresenceField(x1, z1, x2, z2, t)
_searchRescueField(t, scanning, detected, confidence)
_generateIQ(count, scale, t)
_generateVariance(count, scale, t)
_blend(a, b, alpha)
```

### 4.3 工具函数

```javascript
// 行 35-94
_mulberry32(seed)           // 确定性 PRNG
_makeCorrelatedNoise(...)   // 时序相关噪声
_harmonicNoise(t, seed)     // 谐波噪声
_smoothstep(edge0, edge1, x)
_clamp(v, lo, hi)
_lerp(a, b, t)
_gaussian(d, sigma)         // 高斯函数
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
该模块为纯 JavaScript 实现，无外部依赖。

### 5.2 调用方（上游依赖）

**主调用方**：`ui/observatory/js/main.js`
```javascript
// 行 93-99
this._demoData = new DemoDataGenerator();
this._demoData.setCycleDuration(this.settings.cycle || 30);
if (this.settings.scenario && this.settings.scenario !== 'auto') {
  this._demoData.setScenario(this.settings.scenario);
}

// 行 512
this._currentData = this._demoData.update(dt);
```

**HUD 控制器**：`ui/observatory/js/hud-controller.js`
- 读取 `currentScenario` 显示当前场景名称
- 调用 `cycleScenario()` 响应用户切换

### 5.3 数据消费者

生成数据被以下模块消费：
- `FigurePool`：渲染人体骨架
- `ConvergenceEngine`：显示统计图表
- `NebulaBackground`：调整背景效果
- `ScenarioProps`：渲染场景道具
- `HudController`：更新 HUD 显示

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **状态累积风险**
   - `_noiseBanks` 是模块级全局变量，长期运行可能累积内存
   - **建议**：添加清理机制，在场景切换时释放不用的噪声银行

2. **数值稳定性**
   - 部分场景使用 `Math.sin(elapsed * frequency)`，长时间运行后 `elapsed` 增大可能导致精度损失
   - **建议**：对 `elapsed` 取模或使用增量计算

3. **混合算法局限**
   - `_blend()` 使用 `JSON.parse(JSON.stringify(b))` 深拷贝，性能开销大
   - **建议**：实现专门的混合函数，避免序列化开销

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|----------|----------|------|
| dt 过大（>0.5s） | 噪声步进可能过大 | 添加 dt 上限限制 |
| setScenario 传入无效名称 | 静默忽略 | 添加警告日志 |
| 快速连续切换场景 | 可能跳过过渡 | 添加过渡中锁定 |
| 暂停后恢复 | 时间跳跃 | 记录暂停偏移量 |

### 6.3 改进建议

1. **性能优化**
   - 预计算场景模板，减少实时计算
   - 使用 Web Worker 将数据生成移到后台线程
   - 信号场生成可使用 GPU 加速（Shader）

2. **功能扩展**
   - 添加自定义场景编辑器
   - 支持场景参数实时调整（呼吸率、心率等）
   - 添加录音/回放功能，保存特定数据序列

3. **真实感提升**
   - 添加多径效应模拟
   - 模拟不同墙体材质的信号衰减
   - 添加设备间干扰模拟

4. **可测试性**
   - 添加确定性模式（固定种子）
   - 导出数据为 CSV/JSON 格式
   - 添加场景断言验证数据合理性

### 6.4 代码质量建议

```javascript
// 当前：硬编码的 64 子载波
const amplitude = new Float32Array(64);

// 建议：参数化
const DEFAULT_SUBCARRIER_COUNT = 64;
constructor(options = {}) {
  this.subcarrierCount = options.subcarrierCount || DEFAULT_SUBCARRIER_COUNT;
}

// 当前：场景切换时立即重置 _elapsed
setScenario(name) {
  this._elapsed = 0;  // 突兀
}

// 建议：平滑过渡
setScenario(name) {
  this._targetScenario = name;
  this._transitioning = true;
}
```

### 6.5 文档化建议

- 为每个场景添加预期数据范围的文档
- 添加 SensingUpdate 协议的 JSON Schema
- 提供场景时间线的可视化图表
