# material-detector.js 深度研究文档

## 场景与职责

`material-detector.js` 是 WiFi-DensePose 项目中基于 CSI 子载波零值模式的变化检测工具，实现了 ADR-077 中定义的"材料/物体变化检测"应用。该脚本通过监控 CSI 子载波零值（null）模式的时序变化，检测感知区域内物体的引入、移除或移动事件。

**核心职责：**
1. 建立 CSI 子载波幅度的基线模型（Welford 在线均值）
2. 实时检测子载波零值模式的变化（新增/消失/位移）
3. 基于变化特征推断材料类型（金属、水/人体、木材/塑料）
4. 分类变化事件类型（添加、移除、移动、改变）
5. 支持实时 UDP 模式和离线 JSONL 回放模式

**物理基础：**
- **金属物体**: 在特定子载波上产生深零值（全反射）
- **水/人体**: 引起宽频幅度变化（强吸收）
- **木材/塑料**: 产生轻微幅度变化（弱相互作用）
- **零值位移**: 物体移动导致零值在相邻子载波间转移

---

## 功能点目的

### 1. 基线建立
- **目的**: 学习环境的"正常" CSI 模式
- **机制**: Welford 在线算法计算每子载波均值
- **时长**: 可配置（默认 60 秒）
- **输出**: 基线均值向量和基线零值集合

### 2. 变化检测
- **目的**: 识别当前 CSI 模式与基线的显著差异
- **检测类型**:
  - **新增零值**: 物体引入阻挡 RF 路径
  - **消失零值**: 物体移除恢复 RF 路径
  - **零值位移**: 物体移动导致零值位置偏移
  - **幅度变化**: 非零子载波的显著幅度变化

### 3. 材料分类
- **目的**: 基于变化特征推断物体材料
- **启发式规则**:
  - 新增零值数量 ≤ 5 → 小金属物体
  - 新增零值数量 6-15 → 中等金属物体
  - 新增零值数量 > 15 → 大金属物体
  - 宽频幅度变化 > 30% → 水/人体
  - 轻微幅度变化 ≤ 10% → 木材/塑料

### 4. 事件分类
- **目的**: 区分不同类型的环境变化
- **事件类型**:
  - `added`: 新增物体（新增零值 > 消失零值）
  - `removed`: 移除物体（消失零值 > 新增零值）
  - `moved`: 物体移动（检测到零值位移）
  - `changed`: 其他变化

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                   material-detector.js 执行流程                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  初始化                                                          │
│  ├── 解析 CLI 参数（端口、基线时长、阈值等）                       │
│  └── 创建 MaterialDetector 实例                                  │
│                                                                  │
│  基线建立阶段 (BASELINE_SEC, 默认 60s)                           │
│  ├── 持续接收 CSI 帧                                             │
│  ├── 对每个节点:                                                 │
│  │   └── NullPatternTracker.updateBaseline(amplitudes)          │
│  │       └── Welford 在线均值更新                                │
│  │           mean[i] += (amp[i] - mean[i]) / count               │
│  └── 基线完成标记: baselineEstablished = true                   │
│      └── 生成基线零值集合: baselineNulls = {i | mean[i] < 2.0}  │
│                                                                  │
│  检测阶段                                                        │
│  ├── 持续接收 CSI 帧                                             │
│  ├── 指数移动平均更新当前幅度:                                   │
│  │   currentAmps[i] = currentAmps[i] * 0.9 + amp[i] * 0.1       │
│  └── 定期调用 detectChanges():                                   │
│      ├── 生成当前零值集合                                        │
│      ├── 计算差异:                                               │
│      │   ├── newNulls = currentNulls - baselineNulls            │
│      │   ├── removedNulls = baselineNulls - currentNulls        │
│      │   └── shiftedNulls = 检测 1-3 子载波偏移                 │
│      ├── 检测幅度变化（非零子载波）                              │
│      ├── 材料分类                                                │
│      └── 事件类型判断                                            │
│                                                                  │
│  输出                                                            │
│  ├── 实时 ASCII 可视化（终端清屏）                               │
│  │   ├── 零值分布图: _ = 基线零值, X = 新增, O = 消失           │
│  │   └── 最近事件列表                                            │
│  └── JSON 模式（用于下游处理）                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 数据结构

**NullPatternTracker 内部状态:**
```javascript
{
  nSc: 64,                              // 子载波数量
  
  // 基线统计
  baselineMean: Float64Array[256],      // 每子载波均值（Welford）
  baselineCount: Uint32Array[256],      // 每子载波样本数
  baselineEstablished: boolean,         // 基线完成标记
  baselineNulls: Set<number>,           // 基线零值子载波索引
  
  // 当前窗口状态
  currentAmps: Float64Array[256],       // 当前幅度（EMA）
  currentCount: number,                 // 当前帧计数
  
  // 事件历史
  events: Array<Event>,                 // 检测到的变化事件
  startTime: number,                    // 开始时间戳
  lastTime: number                      // 最后更新时间
}
```

**变化事件结构:**
```javascript
{
  timestamp: 1775217646.789,
  changeDetected: true,
  eventType: 'added',                   // added/removed/moved/changed
  material: 'metal (medium)',           // 推断的材料类型
  newNulls: 8,                          // 新增零值数量
  removedNulls: 2,                      // 消失零值数量
  shiftedNulls: 0,                      // 位移零值对数
  ampChanges: 12,                       // 幅度变化子载波数
  newNullRange: [10, 17],               // 新增零值范围
  removedNullRange: [45, 46],           // 消失零值范围
  currentNullCount: 15,                 // 当前零值总数
  baselineNullCount: 9,                 // 基线零值总数
  nullDelta: +6                         // 零值变化量
}
```

### 核心算法

**1. Welford 在线均值计算:**
```javascript
updateBaseline(amplitudes) {
  const n = amplitudes.length;
  this.nSc = n;
  for (let i = 0; i < n; i++) {
    this.baselineCount[i]++;
    const delta = amplitudes[i] - this.baselineMean[i];
    this.baselineMean[i] += delta / this.baselineCount[i];
  }
}
```

**2. 指数移动平均（EMA）:**
```javascript
updateCurrent(amplitudes) {
  const alpha = 0.1;  // 平滑因子
  if (this.currentCount === 0) {
    for (let i = 0; i < n; i++) this.currentAmps[i] = amplitudes[i];
  } else {
    for (let i = 0; i < n; i++) {
      this.currentAmps[i] = this.currentAmps[i] * (1 - alpha) + amplitudes[i] * alpha;
    }
  }
  this.currentCount++;
}
```

**3. 零值位移检测:**
```javascript
// 检测新增零值和消失零值之间的邻近关系
for (const newSc of newNulls) {
  for (const rmSc of removedNulls) {
    if (Math.abs(newSc - rmSc) <= 3) {  // 3 子载波范围内
      shiftedNulls.push({ from: rmSc, to: newSc });
    }
  }
}
```

**4. 材料分类启发式:**
```javascript
let material = 'unknown';
if (newNulls.length > 0) {
  if (newNulls.length <= 5) material = 'metal (small object)';
  else if (newNulls.length <= 15) material = 'metal (medium)';
  else material = 'metal (large)';
} else if (ampChanges.length > this.nSc * 0.3) {
  const avgRatio = ampChanges.reduce((s, c) => s + c.ratio, 0) / ampChanges.length;
  material = avgRatio < 1 ? 'water/human (absorption)' : 'reflective surface';
} else if (ampChanges.length > 0 && ampChanges.length <= this.nSc * 0.1) {
  material = 'wood/plastic (minimal)';
}
```

**5. 事件类型判断:**
```javascript
let eventType;
if (shiftedNulls.length > 0) eventType = 'moved';
else if (newNulls.length > removedNulls.length) eventType = 'added';
else if (removedNulls.length > newNulls.length) eventType = 'removed';
else eventType = 'changed';
```

---

## 关键代码路径与文件引用

### 核心类

| 类名 | 职责 | 关键方法 |
|------|------|---------|
| `NullPatternTracker` | 单节点零值模式跟踪 | `updateBaseline()`, `updateCurrent()`, `detectChanges()`, `renderNullMap()` |
| `MaterialDetector` | 多节点协调管理 | `ingestCSI()`, `analyze()` |

### 可视化字符映射

```javascript
renderNullMap() {
  const chars = [];
  for (let i = 0; i < this.nSc; i++) {
    if (this.currentAmps[i] < NULL_THRESHOLD) {
      if (this.baselineNulls.has(i)) chars.push('_');  // 基线零值
      else chars.push('X');                            // 新增零值
    } else if (this.baselineNulls.has(i)) {
      chars.push('O');                                 // 消失零值
    } else {
      chars.push('\u2581');                            // 正常（Unicode 下块）
    }
  }
  return chars.join('');
}
```

### 相关 ADR

- **ADR-077**: Novel RF Sensing Applications（新颖 RF 感知应用）
- **ADR-018**: ESP32 Dev Implementation（二进制帧格式）
- **ADR-073**: Multi-Frequency Mesh Scan（多频网格扫描）

### 依赖模块

```javascript
const dgram = require('dgram');      // UDP 通信
const fs = require('fs');             // 文件系统
const readline = require('readline'); // JSONL 读取
const { parseArgs } = require('util'); // CLI 解析
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| Node.js dgram | 内置模块 | UDP 套接字 |
| Node.js fs | 内置模块 | 文件读写 |
| ESP32 CSI 节点 | 硬件 | CSI 数据源 |

### CLI 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--port` | number | 5006 | UDP 监听端口 |
| `--replay` | string | - | JSONL 回放文件路径 |
| `--json` | boolean | false | JSON 输出模式 |
| `--interval` | number | 5000 | 分析间隔（毫秒） |
| `--baseline-time` | number | 60 | 基线建立时长（秒） |
| `--null-threshold` | number | 2.0 | 零值判定阈值 |
| `--change-threshold` | number | 3 | 最小变化子载波数 |

### 输入数据格式

**二进制 UDP (ADR-018):**
```
Magic (4) | NodeId (1) | Reserved (1) | nSubcarriers (2) | freqMhz (4) | ... | I/Q data
```

**JSONL:**
```json
{
  "timestamp": 1775217646.123,
  "node_id": 1,
  "type": "raw_csi",
  "iq_hex": "00000f030d030e040d030d030d030c020d020d01...",
  "subcarriers": 64
}
```

---

## 风险、边界与改进建议

### 风险分析

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| 基线污染 | 检测灵敏度下降 | 中 | 添加基线重置命令 `--reset-baseline` |
| 阈值不适应 | 误报/漏报 | 中 | 自适应阈值根据环境噪声调整 |
| 多人同时移动 | 事件混淆 | 中 | 添加空间聚类分析 |
| 缓慢变化 | 无法检测渐变 | 低 | 定期基线更新机制 |
| 静态人体 | 无法检测 | 高 | 结合呼吸检测作为辅助 |

### 边界条件

1. **基线时长**: 默认 60 秒，环境复杂时需要更长
2. **变化阈值**: 默认 3 个子载波，小物体可能漏检
3. **位移范围**: 仅检测 1-3 子载波范围内的位移
4. **幅度比率**: 0.5x-2.0x 视为显著变化

### 改进建议

1. **自适应基线**
   ```javascript
   // 定期更新基线以适应缓慢环境变化
   if (Date.now() - lastBaselineUpdate > 3600000) {
     this.baselineMean = weightedBlend(this.baselineMean, this.currentAmps, 0.01);
   }
   ```

2. **空间聚类**
   ```javascript
   // 对新增零值进行空间聚类，区分多个独立物体
   const clusters = dbscan(newNulls, eps=5, minPts=2);
   for (const cluster of clusters) {
     events.push({ type: 'added', material: classifyCluster(cluster) });
   }
   ```

3. **轨迹跟踪**
   ```javascript
   // 跟踪零值随时间的移动轨迹
   class NullTracker {
     track(nullPositions) {
       // 使用卡尔曼滤波预测和更新零值位置
     }
   }
   ```

4. **多模态融合**
   ```javascript
   // 结合 PIR、雷达等其他传感器确认变化
   if (changeDetected && pirSensor.active) {
     confidence *= 1.5;
   }
   ```

5. **历史对比**
   ```javascript
   // 与历史基线对比检测长期变化
   const historicalBaselines = loadHistoricalBaselines();
   const anomalyScore = compareToHistory(currentPattern, historicalBaselines);
   ```

---

## 附录：使用示例

```bash
# Live 模式（60秒基线建立）
node scripts/material-detector.js --port 5006

# Replay 模式（快速分析历史数据）
node scripts/material-detector.js --replay data/recordings/overnight-1775217646.csi.jsonl

# JSON 输出（用于自动化处理）
node scripts/material-detector.js --replay data.csi.jsonl --json

# 自定义基线时长和阈值
node scripts/material-detector.js --port 5006 --baseline-time 120 --change-threshold 5
```

**输出示例:**
```
=== MATERIAL/OBJECT DETECTOR (ADR-077) ===

Node 1: ___XXXX___________________________OOOO____________
  Baseline: 9 nulls | Current: 15 nulls

Node 2: _______________XX________________________________
  Baseline: 5 nulls | Current: 7 nulls

Recent events:
  [14:32:15] added | metal (medium) | delta +6
  [14:35:42] moved | metal (small object) | delta +1

Total events: 2
```

**JSON 输出示例:**
```json
{
  "timestamp": 1775217646.789,
  "changeDetected": true,
  "eventType": "added",
  "material": "metal (medium)",
  "newNulls": 8,
  "removedNulls": 2,
  "shiftedNulls": 0,
  "ampChanges": 12,
  "nodeId": 1
}
```
