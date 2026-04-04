# sleep-monitor.js 深度研究文档

## 文件信息
- **路径**: `scripts/sleep-monitor.js`
- **大小**: 14,403 bytes
- **类型**: Node.js 脚本 (CSI 睡眠分期监测)
- **关联 ADR**: ADR-018, ADR-039, ADR-077

---

## 一、场景与职责

### 1.1 核心场景
`sleep-monitor.js` 实现基于 CSI 的睡眠质量监测 (ADR-077 Application 1)，通过分析呼吸率、心率和运动能量的时间序列，使用 5 分钟滑动窗口进行睡眠分期分类，生成睡眠图 (hypnogram) 和睡眠统计摘要。

**应用场景**:
- 消费者级睡眠跟踪 (无需穿戴设备)
- 睡眠障碍筛查辅助
- 睡眠环境优化
- 长期睡眠模式分析

**重要声明**: 这是消费者级信息工具，**不是医疗设备**。不用于临床诊断。如有睡眠问题，请咨询医生。

### 1.2 系统定位
```
┌─────────────────────────────────────────────────────────────┐
│              RuView 睡眠质量监测系统 (ADR-077)                │
├─────────────────────────────────────────────────────────────┤
│  输入层                                                      │
│  ├── ESP32-S3 节点 (2+)                                      │
│  │   └── Vitals 包 (0xC5110002):                             │
│  │       ├── 呼吸率 (BPM)                                    │
│  │       ├── 心率 (BPM)                                      │
│  │       └── 运动能量                                        │
│  └── 录制文件 (.csi.jsonl 回放)                              │
│                          ↓                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ sleep-monitor.js (本脚本)                            │    │
│  │ ├── Vitals 数据缓冲 (滑动窗口)                       │    │
│  │ ├── 睡眠分期分类 (Awake/Light/REM/Deep)              │    │
│  │ ├── 睡眠图生成                                       │    │
│  │ ├── 睡眠统计计算                                     │    │
│  │ └── ASCII 可视化                                     │    │
│  └─────────────────────────────────────────────────────┘    │
│                          ↓                                   │
│  输出: 睡眠分期、睡眠图、睡眠效率、各阶段时长                  │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 运行模式
1. **实时模式**: `node scripts/sleep-monitor.js --port 5006`
2. **回放模式**: `node scripts/sleep-monitor.js --replay FILE.csi.jsonl`
3. **JSON 模式**: `node scripts/sleep-monitor.js --json` (程序化接口)

---

## 二、功能点目的

### 2.1 功能清单

| 功能 | 目的 | 算法 |
|------|------|------|
| 生命体征缓冲 | 管理滑动窗口数据 | 循环缓冲区 |
| 睡眠分期分类 | 识别睡眠阶段 | 阈值层次分类 |
| 睡眠图生成 | 可视化睡眠结构 | Unicode 块字符 |
| 睡眠统计 | 量化睡眠质量 | 时间加权平均 |
| 多节点融合 | 综合多个传感器 | 样本数加权 |
| 实时/回放 | 支持在线和离线分析 | 统一处理管道 |

### 2.2 睡眠分期规则

| 阶段 | 呼吸率 (BPM) | 呼吸方差 | 心率模式 | 运动 |
|------|-------------|----------|----------|------|
| **Deep (N3)** | 6-12 | 很低 (<2.0) | 慢、规律 | 无 |
| **Light (N1/N2)** | 12-18 | 中等 (2.0-8.0) | 正常 | 最小 |
| **REM** | 15-25 | 高 (>8.0), 不规则 | 升高 | 仅眼动 (低 CSI 运动) |
| **Awake** | >18 或 <6 | 任意 | 可变 | 中-高 |

**分类决策树**:
```
运动 > 5.0 OR 呼吸率 > 25 OR 呼吸率 < 3?
  → YES: Awake
  → NO: 呼吸方差 > 8.0 AND 呼吸率 15-25?
    → YES: REM
    → NO: 呼吸率 6-14 AND 方差 < 2.0 AND 运动 < 2.0?
      → YES: Deep
      → NO: 呼吸率 10-20 AND 运动 < 4.0?
        → YES: Light
        → NO: Awake (默认)
```

---

## 三、具体技术实现

### 3.1 VitalsBuffer 类

```javascript
class VitalsBuffer {
  constructor(maxAgeSec) {
    this.maxAgeSec = maxAgeSec;  // 窗口大小 (默认 300s = 5min)
    this.samples = [];           // { timestamp, br, hr, motion }
  }
  
  push(timestamp, br, hr, motion) {
    this.samples.push({ timestamp, br, hr, motion });
    this._prune(timestamp);
  }
  
  _prune(now) {
    // 移除超期样本
    const cutoff = now - this.maxAgeSec;
    while (this.samples.length > 0 && this.samples[0].timestamp < cutoff) {
      this.samples.shift();
    }
  }
}
```

### 3.2 统计计算

```javascript
stats() {
  const n = this.samples.length;
  if (n < 3) return null;
  
  // 均值
  let brSum = 0, hrSum = 0, motionSum = 0;
  for (const s of this.samples) {
    brSum += s.br;
    hrSum += s.hr;
    motionSum += s.motion;
  }
  const brMean = brSum / n;
  const hrMean = hrSum / n;
  const motionMean = motionSum / n;
  
  // 呼吸率方差
  let brVar = 0;
  for (const s of this.samples) {
    brVar += (s.br - brMean) ** 2;
  }
  brVar /= (n - 1);
  
  // 心率变异系数 (CV)
  let hrVar = 0;
  for (const s of this.samples) {
    hrVar += (s.hr - hrMean) ** 2;
  }
  hrVar /= (n - 1);
  const hrCV = hrMean > 0 ? Math.sqrt(hrVar) / hrMean : 0;
  
  return { brMean, brVar, hrMean, hrCV, motionMean, n };
}
```

### 3.3 睡眠分期分类

```javascript
classify() {
  const s = this.stats();
  if (!s) return null;
  
  // 高运动 → Awake
  if (s.motionMean > 5.0 || s.brMean > 25 || s.brMean < 3) {
    return { stage: STAGES.AWAKE, ...s };
  }
  
  // REM: 不规则呼吸 + 心率升高
  if (s.brVar > 8.0 && s.brMean >= 15 && s.brMean <= 25) {
    return { stage: STAGES.REM, ...s };
  }
  
  // Deep: 低呼吸率 + 非常规律 + 低运动
  if (s.brMean >= 6 && s.brMean <= 14 && s.brVar < 2.0 && s.motionMean < 2.0) {
    return { stage: STAGES.DEEP, ...s };
  }
  
  // Light: 中等呼吸率和方差
  if (s.brMean >= 10 && s.brMean <= 20 && s.motionMean < 4.0) {
    return { stage: STAGES.LIGHT, ...s };
  }
  
  // 默认 → Awake
  return { stage: STAGES.AWAKE, ...s };
}
```

### 3.4 SleepSession 类

```javascript
class SleepSession {
  constructor(windowSec) {
    this.windowSec = windowSec;   // 分析窗口 (默认 300s)
    this.buffers = new Map();     // nodeId -> VitalsBuffer
    this.hypnogram = [];          // { timestamp, stage, stats }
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
    // 融合多节点统计 (选择样本数最多的节点)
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

### 3.5 睡眠统计摘要

```javascript
summary() {
  if (this.hypnogram.length === 0) return null;
  
  const counts = { Awake: 0, Light: 0, REM: 0, Deep: 0 };
  for (const entry of this.hypnogram) {
    counts[entry.stage]++;
  }
  
  const total = this.hypnogram.length;
  const sleepEntries = total - counts.Awake;
  const durationSec = this.lastTime - this.startTime;
  const durationMin = durationSec / 60;
  
  return {
    totalRecordedMin: durationMin,
    totalSleepMin: (sleepEntries / total) * durationMin,
    sleepEfficiency: total > 0 ? ((sleepEntries / total) * 100) : 0,
    stageMinutes: {
      Awake: (counts.Awake / total) * durationMin,
      Light: (counts.Light / total) * durationMin,
      REM: (counts.REM / total) * durationMin,
      Deep: (counts.Deep / total) * durationMin,
    },
    stagePercent: {
      Awake: total > 0 ? ((counts.Awake / total) * 100) : 0,
      Light: total > 0 ? ((counts.Light / total) * 100) : 0,
      REM: total > 0 ? ((counts.REM / total) * 100) : 0,
      Deep: total > 0 ? ((counts.Deep / total) * 100) : 0,
    },
    entries: total,
  };
}
```

### 3.6 睡眠图渲染

```javascript
renderHypnogram(width) {
  if (this.hypnogram.length === 0) return 'No data yet.';
  
  const w = width || 60;
  const step = Math.max(1, Math.floor(this.hypnogram.length / w));
  
  let bars = '';
  let labels = '';
  for (let i = 0; i < this.hypnogram.length; i += step) {
    const entry = this.hypnogram[i];
    bars += STAGE_BARS[entry.stage] || ' ';
    labels += STAGE_CHARS[entry.stage] || '?';
  }
  
  return `Hypnogram:\n  ${bars}\n  ${labels}\n  W=Awake L=Light R=REM D=Deep`;
}
```

### 3.7 关键代码路径

```
main()
├── args.replay ? startReplay() : startLive()
│
├── startLive()
│   └── server.on('message')
│       ├── parseVitalsUdp()
│       ├── session.ingest()
│       └── setInterval(analyze, INTERVAL_MS)
│           ├── session.analyze()
│           │   └── VitalsBuffer.classify()
│           └── renderLive()
│               ├── session.renderHypnogram()
│               └── session.summary()
│
└── startReplay()
    └── readline 逐行解析
        ├── parseVitalsJsonl()
        ├── session.ingest()
        └── session.analyze()
```

---

## 四、关键代码路径与文件引用

### 4.1 内部文件引用

| 引用 | 说明 | 行号 |
|------|------|------|
| `VitalsBuffer` | 生命体征缓冲区类 | 61-140 |
| `SleepSession` | 睡眠会话管理类 | 145-234 |
| `parseVitalsJsonl` | JSONL Vitals 解析 | 239-248 |
| `parseVitalsUdp` | UDP Vitals 解析 | 250-262 |
| `renderLive` | 实时显示渲染 | 267-294 |
| `renderHypnogram` | 睡眠图渲染 | 214-233 |
| `summary` | 睡眠统计摘要 | 182-212 |

### 4.2 外部依赖

| 依赖 | 用途 |
|------|------|
| ESP32-S3 固件 | Vitals 数据源 (ADR-039) |
| UDP 端口 5006 | 默认监听端口 |
| .csi.jsonl 文件 | 回放数据源 |

### 4.3 配置参数

```javascript
// 命令行参数
--port, -p      默认: 5006      UDP 监听端口
--replay, -r    可选           回放文件路径
--json          默认: false    JSON 输出模式
--interval, -i  默认: 5000     分析间隔(ms)
--window, -w    默认: 300      滑动窗口大小(秒)

// 常量
STAGES = { AWAKE: 'Awake', LIGHT: 'Light', REM: 'REM', DEEP: 'Deep' }
STAGE_CHARS = { Awake: 'W', Light: 'L', REM: 'R', Deep: 'D' }
STAGE_BARS = { Awake: '▁', Light: '▃', REM: '▅', Deep: '█' }
```

---

## 五、依赖与外部交互

### 5.1 上游依赖

```
ESP32-S3 固件 (ADR-039)
├── CSI 采集 (100 Hz)
├── 边缘 DSP
│   ├── 相位提取
│   ├── 双二阶 IIR 带通滤波
│   │   ├── 呼吸带: 0.1-0.5 Hz
│   │   └── 心率带: 0.8-2.0 Hz
│   ├── 过零 BPM 估计
│   └── 运动能量计算
└── Vitals 包发送 (1 Hz, 0xC5110002)
    ├── 呼吸率 (BPM × 100)
    ├── 心率 (BPM × 10000)
    └── 运动能量 (float)
```

### 5.2 下游消费者

| 消费者 | 交互方式 | 用途 |
|--------|----------|------|
| 用户/患者 | 终端输出 | 睡眠质量反馈 |
| 健康应用 | JSON 输出 | 数据集成 |
| 研究人员 | 睡眠图 | 睡眠研究 |
| 医生 | 统计摘要 | 筛查参考 |

### 5.3 协议交互

```
┌─────────────────────────────────────────────────────────────────┐
│                     睡眠质量监测数据流                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────┐              ┌─────────────┐                   │
│   │  ESP32-1    │              │  ESP32-2    │                   │
│   │(Vitals pkt) │              │(Vitals pkt) │                   │
│   └──────┬──────┘              └──────┬──────┘                   │
│          │                            │                         │
│          └────────────┬───────────────┘                         │
│                       ↓ UDP/5006                                 │
│            ┌─────────────────────┐                              │
│            │ sleep-monitor.js    │                              │
│            │  - 5分钟滑动窗口     │                              │
│            │  - 睡眠分期分类      │                              │
│            │  - 睡眠图生成        │                              │
│            │  - 统计摘要          │                              │
│            └──────────┬──────────┘                              │
│                       ↓                                          │
│            ┌─────────────────────┐                              │
│            │  当前: Deep         │                              │
│            │  睡眠图: ▁▃▅█▇▅▃▂▁  │                              │
│            │  效率: 85%          │                              │
│            │  深睡: 25%          │                              │
│            └─────────────────────┘                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 非医疗级精度 | 高 | 无 EEG，睡眠分期是近似的，消费者级精度 |
| 阈值敏感 | 中 | 分类阈值是硬编码的，个体差异大 |
| 单传感器限制 | 中 | 仅使用样本数最多的节点，可能丢失信息 |
| 运动干扰 | 中 | 床上伴侣、宠物可能造成误判 |
| 用户误解 | 高 | 可能误认为是医疗诊断工具 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 样本数 < 3 | 返回 null，显示 "Collecting data..." |
| 多节点数据 | 选择样本数最多的节点 |
| 窗口无数据 | 分类失败，等待更多数据 |
| 负时间戳 | 正常处理 (相对时间) |
| 极端生命体征 | 按阈值边界分类 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **自适应阈值**
   ```javascript
   // 当前: 硬编码阈值
   // 建议: 基于用户历史数据个性化
   const userBaseline = calculateBaseline(historicalData);
   DEEP_BR_RANGE = [userBaseline.br * 0.8, userBaseline.br * 1.2];
   ```

2. **多传感器融合**
   ```javascript
   // 当前: 选择样本数最多的节点
   // 建议: 加权平均或置信度融合
   const fusedResult = weightedAverage(nodeResults, sampleCounts);
   ```

3. **睡眠事件检测**
   ```javascript
   // 添加觉醒检测、入睡潜伏期计算
   function detectAwakenings(hypnogram) {
     return hypnogram.filter((e, i) => 
       i > 0 && e.stage === 'Awake' && hypnogram[i-1].stage !== 'Awake'
     );
   }
   ```

#### 6.3.2 中优先级

4. **睡眠呼吸暂停筛查**
   ```javascript
   // 集成 ADR-077 Application 2
   // 检测呼吸暂停事件 (BR < 3 BPM >= 10s)
   function detectApneaEvents(brTimeSeries) {
     // 实现呼吸暂停检测算法
   }
   ```

5. **睡眠评分算法**
   ```javascript
   // 综合评分 (0-100)
   const sleepScore = 
     sleepEfficiency * 0.4 +
     deepPercent * 0.3 +
     remPercent * 0.2 +
     (100 - awakePercent) * 0.1;
   ```

6. **趋势分析**
   ```javascript
   // 多日对比
   // 检测睡眠模式变化
   ```

#### 6.3.3 低优先级

7. **机器学习分类**
   - 使用标记数据训练分类器
   - 提高分期准确性

8. **可穿戴设备校准**
   - 与智能手表/手环对比
   - 自动阈值校准

### 6.4 性能特征

| 指标 | 值 |
|------|-----|
| 滑动窗口 | 300 秒 (5 分钟) |
| 分析间隔 | 5 秒 (默认) |
| 分期类别 | 4 (Awake/Light/REM/Deep) |
| 多节点支持 | 是 (样本数加权) |
| 实时延迟 | < 1 秒 |

### 6.5 测试建议

```bash
# 单元测试
1. 睡眠分期分类正确性
2. 统计计算精度
3. 边界条件处理
4. 多节点融合逻辑

# 集成测试
1. 与 ESP32 固件端到端
2. 与多导睡眠图 (PSG) 对比验证
3. 长时间运行稳定性
4. 不同睡眠模式识别

# 临床验证 (如适用)
1. 与医疗级设备对比
2. 敏感性和特异性计算
3. 用户接受度调查
```

---

## 七、附录

### 7.1 运行示例

```bash
# 实时模式
$ node scripts/sleep-monitor.js --port 5006
Sleep Monitor listening on UDP :5006 (window 300s)
DISCLAIMER: Informational only. Not a medical device.

# 回放模式 (过夜数据)
$ node scripts/sleep-monitor.js --replay data/recordings/overnight-1775217646.csi.jsonl

# 自定义窗口大小
$ node scripts/sleep-monitor.js --window 600  # 10分钟窗口

# JSON 输出
$ node scripts/sleep-monitor.js --json > sleep-data.jsonl
```

### 7.2 输出示例

**终端模式:**
```
=== SLEEP QUALITY MONITOR (ADR-077) ===
DISCLAIMER: Informational only. Not a medical device.

Current stage: Deep
  BR: 11.2 BPM (var 0.85)
  HR: 58.3 BPM (CV 4.2%)
  Motion: 0.12
  Window: 287 samples

Hypnogram:
  ▁▃▅█▇▅▃▂▁▁▂▃▄▅▆▇█▇▅▃▂▁▁▂▃▄▅▆▇█▇▅▃▂▁
  WLLLDDDDDLLLLRRRRLLLLDDDLLLLWWLLLDDDD
  W=Awake L=Light R=REM D=Deep

Duration: 480.5 min | Sleep: 412.3 min | Efficiency: 85.8%
  Deep: 22.5% | Light: 48.2% | REM: 15.1% | Awake: 14.2%
```

**JSON 模式:**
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

**摘要输出:**
```json
{
  "type": "summary",
  "totalRecordedMin": 480.5,
  "totalSleepMin": 412.3,
  "sleepEfficiency": 85.8,
  "stageMinutes": {
    "Awake": 68.2,
    "Light": 231.5,
    "REM": 72.6,
    "Deep": 108.2
  },
  "stagePercent": {
    "Awake": 14.2,
    "Light": 48.2,
    "REM": 15.1,
    "Deep": 22.5
  },
  "entries": 5766
}
```

### 7.3 相关文档

- ADR-018: ESP32 CSI 二进制帧格式
- ADR-039: ESP32 边缘智能管道
- ADR-077: 新型 RF 感知应用 (Application 1)
- AASM 睡眠分期手册 (医疗参考)
