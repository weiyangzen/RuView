# sleep-monitor.js 深度研究文档

## 文件基本信息

| 属性 | 值 |
|------|-----|
| **文件路径** | `scripts/sleep-monitor.js` |
| **文件大小** | 14,403 bytes |
| **语言** | Node.js (JavaScript) |
| **依赖ADR** | ADR-077 (新型RF感知应用) |
| **相关脚本** | `apnea-detector.js`, `stress-monitor.js`, `room-fingerprint.js` |

---

## 一、场景与职责

### 1.1 核心场景

`sleep-monitor.js` 实现了 **睡眠质量监测** 系统，基于 CSI 提取的呼吸率、心率和运动能量，使用滑动窗口分析进行睡眠分期（Awake/Light/REM/Deep），生成睡眠图（hypnogram）和睡眠统计报告。

**免责声明**：这是一个消费级信息工具，**不是医疗设备**，不用于临床诊断。如有睡眠问题，请咨询医生。

**核心能力**：
1. **睡眠分期** - 将睡眠分为 Awake/Light/REM/Deep 四个阶段
2. **睡眠图生成** - 可视化显示整夜睡眠阶段变化
3. **睡眠统计** - 总睡眠时间、睡眠效率、各阶段占比
4. **离线分析** - 支持重放录制的 CSI 数据进行回顾分析

### 1.2 睡眠分期算法

基于呼吸率（BR）、心率（HR）和运动能量的启发式规则：

| 阶段 | BR (BPM) | BR 方差 | HR 模式 | 运动 |
|------|----------|---------|---------|------|
| **Deep (N3)** | 6-12 | 很低 (<2.0) | 慢而规律 | 无 |
| **Light (N1/N2)** | 12-18 | 中等 (2.0-8.0) | 正常 | 最小 |
| **REM** | 15-25 | 高 (>8.0), 不规则 | 升高 | 仅眼动（低 CSI 运动） |
| **Awake** | >18 或 <6 | 任意 | 变化 | 中-高 |

### 1.3 应用场景

| 场景 | 使用模式 | 价值 |
|------|---------|------|
| 个人健康追踪 | 夜间自动监测 | 了解睡眠模式 |
| 智能家居联动 | 检测到 Deep 睡眠后调节 HVAC | 节能 + 舒适 |
| 老人看护 | 长期趋势分析 | 检测睡眠模式变化 |
| 睡眠研究 | 导出数据供分析 | 低成本筛查工具 |

### 1.4 与项目整体的关系

```
┌─────────────────────────────────────────────────────────────┐
│                    Vitals 数据流                             │
│  ┌─────────────┐                                            │
│  │ ESP32-S3    │  呼吸率/心率/运动能量 (1Hz)                  │
│  │ 0xC5110002  │  通过 UDP 发送                               │
│  └──────┬──────┘                                            │
│         │ Port 5006                                          │
│         ▼                                                   │
│  ┌───────────────────────────────────────────────────────┐  │
│  │           sleep-monitor.js (本脚本)                    │  │
│  │                                                       │  │
│  │  ┌─────────────────┐    ┌─────────────────────────┐  │  │
│  │  │ VitalsBuffer    │    │ SleepSession            │  │  │
│  │  │ - 滑动窗口缓冲   │    │ - 管理多个节点缓冲      │  │  │
│  │  │ - 统计计算       │    │ - 睡眠图 (hypnogram)    │  │  │
│  │  │ - 分期分类       │    │ - 睡眠统计汇总          │  │  │
│  │  └─────────────────┘    └─────────────────────────┘  │  │
│  │                                                       │  │
│  │  处理流程：                                            │  │
│  │  1. 接收 vitals 包 → 存入对应节点缓冲                  │  │
│  │  2. 定期分析 (默认 5s) → 选择样本最多的节点            │  │
│  │  3. 计算统计 → 应用分期规则                            │  │
│  │  4. 记录到睡眠图 → 更新显示                            │  │
│  │                                                       │  │
│  └───────────────────────────────────────────────────────┘  │
│                              │                               │
│                              ▼                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  输出                                                  │  │
│  │  - 当前睡眠阶段 (Awake/Light/REM/Deep)                 │  │
│  │  - ASCII 睡眠图 (时间线)                               │  │
│  │  - 睡眠统计 (效率/各阶段时长)                          │  │
│  │  - JSON 模式 (程序化接口)                              │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能清单

| 功能编号 | 功能名称 | 目的 | 算法 |
|---------|---------|------|------|
| F1 | Vitals 包解析 | 提取 BR/HR/运动数据 | ADR-039 解析器 |
| F2 | 滑动窗口缓冲 | 维护最近 N 秒数据 | 队列 + 修剪 |
| F3 | 统计分析 | 计算均值/方差/CV | Welford 算法 |
| F4 | 睡眠分期 | 分类到 4 个阶段 | 启发式规则 |
| F5 | 睡眠图生成 | 可视化睡眠阶段变化 | Unicode 字符 |
| F6 | 睡眠统计 | 汇总整夜数据 | 计数 + 百分比 |
| F7 | 重放分析 | 离线分析录制数据 | JSONL 解析 |
| F8 | JSON 输出 | 程序化接口 | 结构化数据 |

### 2.2 核心算法目的

#### 2.2.1 睡眠分期决策树

```javascript
classify() {
  const s = this.stats();
  if (!s) return null;
  
  // 1. 高运动 → Awake
  if (s.motionMean > 5.0 || s.brMean > 25 || s.brMean < 3) {
    return { stage: STAGES.AWAKE, ...s };
  }
  
  // 2. REM: 不规则呼吸 + 正常心率
  if (s.brVar > 8.0 && s.brMean >= 15 && s.brMean <= 25) {
    return { stage: STAGES.REM, ...s };
  }
  
  // 3. Deep: 低呼吸率 + 很规律 + 无运动
  if (s.brMean >= 6 && s.brMean <= 14 && s.brVar < 2.0 && s.motionMean < 2.0) {
    return { stage: STAGES.DEEP, ...s };
  }
  
  // 4. Light: 中等呼吸率和方差
  if (s.brMean >= 10 && s.brMean <= 20 && s.motionMean < 4.0) {
    return { stage: STAGES.LIGHT, ...s };
  }
  
  // 默认 → Awake
  return { stage: STAGES.AWAKE, ...s };
}
```

**目的**：
- 基于生理信号特征进行分期
- 优先级：Awake > REM > Deep > Light
- 保守策略：不确定时归为 Awake

#### 2.2.2 心率变异系数 (CV)

```javascript
// HR 变异系数 = 标准差 / 均值
const hrCV = hrMean > 0 ? Math.sqrt(hrVar) / hrMean : 0;
```

**目的**：
- 衡量心率规律性
- Deep 睡眠时 CV 较低（规律）
- Awake/REM 时 CV 较高（变化）

#### 2.2.3 睡眠效率计算

```javascript
summary() {
  const counts = { Awake: 0, Light: 0, REM: 0, Deep: 0 };
  for (const entry of this.hypnogram) {
    counts[entry.stage]++;
  }
  const total = this.hypnogram.length;
  const sleepEntries = total - counts.Awake;
  const durationMin = (this.lastTime - this.startTime) / 60;
  
  return {
    totalRecordedMin: durationMin,
    totalSleepMin: (sleepEntries / total) * durationMin,
    sleepEfficiency: total > 0 ? ((sleepEntries / total) * 100) : 0,
    // ...
  };
}
```

**目的**：
- 睡眠质量核心指标
- 睡眠效率 = (睡眠时间 / 在床时间) × 100%
- 正常值：85% 以上

---

## 三、具体技术实现

### 3.1 VitalsBuffer 类

```javascript
class VitalsBuffer {
  constructor(maxAgeSec) {
    this.maxAgeSec = maxAgeSec;  // 默认 300s (5分钟)
    this.samples = [];            // { timestamp, br, hr, motion }
  }
  
  push(timestamp, br, hr, motion) {
    this.samples.push({ timestamp, br, hr, motion });
    this._prune(timestamp);
  }
  
  _prune(now) {
    // 移除过期样本
    const cutoff = now - this.maxAgeSec;
    while (this.samples.length > 0 && this.samples[0].timestamp < cutoff) {
      this.samples.shift();
    }
  }
  
  stats() {
    const n = this.samples.length;
    if (n < 3) return null;  // 需要至少 3 个样本
    
    // 计算均值
    let brSum = 0, hrSum = 0, motionSum = 0;
    for (const s of this.samples) {
      brSum += s.br;
      hrSum += s.hr;
      motionSum += s.motion;
    }
    const brMean = brSum / n;
    const hrMean = hrSum / n;
    const motionMean = motionSum / n;
    
    // 计算方差
    let brVar = 0, hrVar = 0;
    for (const s of this.samples) {
      brVar += (s.br - brMean) ** 2;
      hrVar += (s.hr - hrMean) ** 2;
    }
    brVar /= (n - 1);
    hrVar /= (n - 1);
    
    // 心率变异系数
    const hrCV = hrMean > 0 ? Math.sqrt(hrVar) / hrMean : 0;
    
    return { brMean, brVar, hrMean, hrCV, motionMean, n };
  }
}
```

### 3.2 SleepSession 类

```javascript
class SleepSession {
  constructor(windowSec) {
    this.windowSec = windowSec;   // 分析窗口大小
    this.buffers = new Map();      // nodeId -> VitalsBuffer
    this.hypnogram = [];           // 睡眠图记录
    this.startTime = null;
    this.lastTime = null;
  }
  
  ingest(timestamp, nodeId, br, hr, motion) {
    if (!this.startTime) this.startTime = timestamp;
    this.lastTime = timestamp;
    
    if (!this.buffers.has(nodeId)) {
      this.buffers.set(nodeId, new VitalsBuffer(this.windowSec));
    }
    this.buffers.get(nodeId).push(timestamp, br, hr, motion);
  }
  
  analyze(timestamp) {
    // 选择样本最多的节点
    let bestResult = null;
    let bestCount = 0;
    for (const [, buf] of this.buffers) {
      const result = buf.classify();
      if (result && result.n > bestCount) {
        bestResult = result;
        bestCount = result.n;
      }
    }
    
    if (bestResult) {
      this.hypnogram.push({ timestamp, ...bestResult });
    }
    return bestResult;
  }
}
```

### 3.3 数据包解析

#### 3.3.1 JSONL 格式

```javascript
function parseVitalsJsonl(record) {
  if (record.type !== 'vitals') return null;
  return {
    timestamp: record.timestamp,
    nodeId: record.node_id,
    br: record.breathing_bpm || 0,
    hr: record.heartrate_bpm || 0,
    motion: record.motion_energy || 0,
  };
}
```

#### 3.3.2 UDP 二进制格式

```javascript
function parseVitalsUdp(buf) {
  if (buf.length < 32) return null;
  const magic = buf.readUInt32LE(0);
  if (magic !== VITALS_MAGIC && magic !== FUSED_MAGIC) return null;
  
  return {
    timestamp: Date.now() / 1000,
    nodeId: buf.readUInt8(4),
    br: buf.readUInt16LE(6) / 100,      // 原始值 × 100
    hr: buf.readUInt32LE(8) / 10000,    // 原始值 × 10000
    motion: buf.readFloatLE(16),        // float32
  };
}
```

### 3.4 CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| `--port` | `-p` | 5006 | UDP 监听端口 |
| `--replay` | `-r` | null | 重放录制文件路径 |
| `--json` | | false | JSON 输出模式 |
| `--interval` | `-i` | 5000 | 分析间隔（毫秒） |
| `--window` | `-w` | 300 | 滑动窗口大小（秒） |

### 3.5 可视化字符

```javascript
const STAGES = { AWAKE: 'Awake', LIGHT: 'Light', REM: 'REM', DEEP: 'Deep' };
const STAGE_CHARS = { Awake: 'W', Light: 'L', REM: 'R', Deep: 'D' };
const STAGE_BARS  = { Awake: '\u2581', Light: '\u2583', REM: '\u2585', Deep: '\u2588' };

// 睡眠图示例：
// Hypnogram:
//   ▁▃▅█▇▅▃▁▁▃▅▆▇█▇▅▃▂▁▁▂▃▄▅▆▇█
//   WWWWWLLLRRRRDDDDDDDLLLRRWWWWW
//   W=Awake L=Light R=REM D=Deep
```

---

## 四、关键代码路径与文件引用

### 4.1 核心代码路径

| 代码路径 | 行号 | 功能 |
|---------|------|------|
| `VitalsBuffer.constructor()` | 61-65 | 缓冲区初始化 |
| `VitalsBuffer.push()` | 67-69 | 样本添加 |
| `VitalsBuffer._prune()` | 72-77 | 过期修剪 |
| `VitalsBuffer.stats()` | 81-111 | 统计分析 |
| `VitalsBuffer.classify()` | 113-139 | 睡眠分期 |
| `SleepSession.constructor()` | 145-152 | 会话初始化 |
| `SleepSession.ingest()` | 154-161 | 数据摄入 |
| `SleepSession.analyze()` | 164-180 | 分析流程 |
| `SleepSession.summary()` | 182-212 | 统计汇总 |
| `SleepSession.renderHypnogram()` | 214-233 | 睡眠图渲染 |

### 4.2 外部文件引用

| 引用 | 类型 | 说明 |
|------|------|------|
| `docs/adr/ADR-077-novel-rf-sensing-applications.md` | ADR | 睡眠监测应用定义 |
| `docs/adr/ADR-039-esp32-edge-intelligence.md` | ADR | Vitals 包格式 |
| `data/recordings/overnight-*.csi.jsonl` | 数据 | 夜间录制数据 |

### 4.3 相关脚本

| 脚本 | 关系 | 说明 |
|------|------|------|
| `apnea-detector.js` | 同级 | 呼吸暂停检测 |
| `stress-monitor.js` | 同级 | 压力监测 (HRV 分析) |
| `room-fingerprint.js` | 同级 | 房间状态指纹识别 |
| `gait-analyzer.js` | 同级 | 步态分析 |

---

## 五、依赖与外部交互

### 5.1 运行时依赖

```javascript
// Node.js 内置模块
const dgram = require('dgram');        // UDP 通信
const fs = require('fs');              // 文件系统
const readline = require('readline');  // 逐行读取
const { parseArgs } = require('util'); // CLI 参数解析
```

### 5.2 输入依赖

| 来源 | 协议/格式 | 数据内容 |
|------|----------|---------|
| ESP32 节点 | UDP (0xC5110002) | BR/HR/Motion |
| 录制文件 | JSONL | vitals 记录 |

### 5.3 Vitals 包格式

```
Offset  Size  Field
0       4     Magic: 0xC5110002 (VITALS) / 0xC5110004 (FUSED)
4       1     Node ID
5       1     Flags
6       2     Breathing rate (BPM × 100)
8       4     Heart rate (BPM × 10000)
12      1     RSSI
13      1     Number of persons
16      4     Motion energy (float32)
20      4     Presence score (float32)
24      4     Timestamp ms
```

### 5.4 输出格式

#### 5.4.1 ASCII 输出示例

```
=== SLEEP QUALITY MONITOR (ADR-077) ===
DISCLAIMER: Informational only. Not a medical device.

Current stage: Deep
  BR: 11.2 BPM (var 0.85)
  HR: 58.3 BPM (CV 4.2%)
  Motion: 0.12
  Window: 45 samples

Hypnogram:
  ▁▃▅▇█▇▅▃▁▁▃▅▆▇█▇▅▃▂▁▁▂▃▄▅▆▇█▇▅▃▁▁▃▅▆▇█▇▅▃▂▁
  WWWWWLLLRRRRDDDDDDDDDDLLLRRWWWWWLLLRRRDDDDDDDDD
  W=Awake L=Light R=REM D=Deep

Duration: 480.0 min | Sleep: 412.5 min | Efficiency: 85.9%
  Deep: 18.5% | Light: 52.3% | REM: 14.2% | Awake: 15.0%
```

#### 5.4.2 JSON 输出示例

```json
{
  "timestamp": 1775217646.123,
  "stage": "Deep",
  "br_mean": 11.2,
  "br_var": 0.85,
  "hr_mean": 58.3,
  "hr_cv": 0.042,
  "motion_mean": 0.12
}
```

#### 5.4.3 汇总输出示例

```json
{
  "type": "summary",
  "totalRecordedMin": 480.0,
  "totalSleepMin": 412.5,
  "sleepEfficiency": 85.9,
  "stageMinutes": {
    "Awake": 72.0,
    "Light": 251.0,
    "REM": 68.2,
    "Deep": 88.8
  },
  "stagePercent": {
    "Awake": 15.0,
    "Light": 52.3,
    "REM": 14.2,
    "Deep": 18.5
  },
  "entries": 5760
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|---------|------|---------|
| R1 - 非医疗级 | 高 | 非临床诊断工具 | 免责声明 |
| R2 - 无 EEG | 中 | 无法区分 N1/N2 | 合并为 Light |
| R3 - 低采样率 | 中 | 1Hz 可能错过短暂觉醒 | 5分钟窗口平滑 |
| R4 - 多径干扰 | 中 | 可能影响 HR/BR 精度 | 多节点融合 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|------|--------|------|
| 最小窗口样本 | 3 | stats() 返回 null |
| 窗口大小 | 默认 300s | 可配置 |
| 分析间隔 | 默认 5s | 可配置 |
| BR 范围 | 3-25 BPM | 有效范围 |
| HR 范围 | 假设 40-120 BPM | 有效范围 |

### 6.3 改进建议

#### 6.3.1 算法改进

1. **机器学习分期**
   ```javascript
   // 当前：启发式规则
   // 建议：使用睡眠数据集训练分类器
   // 输入：BR/HR/Motion + 历史特征
   // 输出：睡眠阶段概率
   ```

2. **觉醒检测**
   ```javascript
   // 当前：5分钟窗口可能平滑掉短暂觉醒
   // 建议：添加微觉醒检测（突然运动 + HR 升高）
   ```

3. **睡眠起始检测**
   ```javascript
   // 添加专门的入睡检测算法
   // 基于 BR 下降 + 运动减少模式
   ```

#### 6.3.2 功能改进

1. **睡眠呼吸暂停筛查**
   ```javascript
   // 与 apnea-detector.js 集成
   // 报告 AHI (呼吸暂停低通气指数)
   ```

2. **周期性肢体运动检测**
   ```javascript
   // 检测周期性运动模式
   // 提示可能的 PLMD
   ```

3. **睡眠日记集成**
   ```javascript
   // 允许用户输入主观感受
   // 关联客观数据和主观评价
   ```

#### 6.3.3 工程改进

1. **数据导出**
   ```javascript
   // 支持导出到 SleepScore/Oura 等格式
   // 与医生分享报告
   ```

2. **实时警报**
   ```javascript
   // 长时间无呼吸警报
   // 异常心率警报
   ```

### 6.4 准确性提升

```javascript
// 当前：单节点分析
// 建议：多节点融合

analyzeMultiNode(timestamp) {
  // 收集所有节点的分类结果
  const results = [];
  for (const [nodeId, buf] of this.buffers) {
    const result = buf.classify();
    if (result) results.push({ nodeId, ...result });
  }
  
  // 投票或加权平均
  if (results.length >= 2) {
    // 选择置信度最高的结果
    // 或基于节点位置加权
  }
}
```

---

## 七、附录

### 7.1 睡眠分期背景

#### 7.1.1 正常睡眠结构

```
典型夜间睡眠周期（90-110分钟/周期）：

Awake → N1 → N2 → N3 → N2 → REM → N2 → N3 → N2 → REM ...

- N1 (Light): 入睡期，5-10分钟
- N2 (Light): 浅睡眠，45-55分钟
- N3 (Deep): 慢波睡眠，15-30分钟
- REM: 快速眼动期，10-30分钟

正常比例：
- N1: 5%
- N2: 45-55%
- N3: 15-20%
- REM: 20-25%
- Awake: <5%
```

#### 7.1.2 与多导睡眠图 (PSG) 对比

| 特征 | PSG (金标准) | 本脚本 (RF) |
|------|-------------|------------|
| EEG | ✓ | ✗ |
| EOG | ✓ | ✗ |
| EMG | ✓ | ✗ (CSI 运动替代) |
| ECG | ✓ | ✓ (CSI 心率) |
| 呼吸 | ✓ | ✓ (CSI 呼吸) |
| 准确性 | >90% | ~70-80% (估计) |

### 7.2 术语表

| 术语 | 说明 |
|------|------|
| Hypnogram | 睡眠图，显示整夜睡眠阶段变化 |
| Sleep Efficiency | 睡眠效率 = 睡眠时间 / 在床时间 |
| BR | Breathing Rate，呼吸率 |
| HR | Heart Rate，心率 |
| CV | Coefficient of Variation，变异系数 |
| REM | Rapid Eye Movement，快速眼动期 |
| N1/N2/N3 | NREM 睡眠的 3 个阶段 |
| AHI | Apnea-Hypopnea Index，呼吸暂停低通气指数 |
