# Through-Wall Detector 深度研究文档

## 文件信息
- **路径**: `scripts/through-wall-detector.js`
- **大小**: 19,830 bytes
- **类型**: Node.js 可执行脚本
- **关联 ADR**: ADR-078 (Multi-Frequency Mesh Sensing Applications)

---

## 1. 场景与职责

### 1.1 应用场景

Through-Wall Detector 是 ADR-078 定义的五种多频网格感知应用之一，专注于**利用多频 WiFi 信号穿透墙壁检测后方运动**。它适用于以下场景：

1. **安防监控**: 检测未经授权的入侵者，即使他们在墙后
2. **搜救行动**: 在灾难现场检测被困人员的移动
3. **智能家居**: 检测房间占用情况，优化 HVAC 和照明
4. **隐私保护监控**: 无需摄像头即可检测人员存在
5. **边界监控**: 检测围墙或围栏后方的运动

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 多频道 CSI 采集 | 接收 6 个 WiFi 频道 (1, 3, 5, 6, 9, 11) 的 CSI 数据 |
| 基线校准 | 在无运动期间建立墙壁的频率响应基线 |
| 异常检测 | 检测超出基线的信号变化 |
| 跨频道融合 | 加权融合多个频道的检测结果 |
| 相干性验证 | 验证运动在多个频道上的一致性 |
| 警报生成 | 在检测到运动时触发警报 |

---

## 2. 功能点目的

### 2.1 功能模块分解

```
┌─────────────────────────────────────────────────────────────────┐
│                  Through-Wall Detector                           │
├─────────────────────────────────────────────────────────────────┤
│  CLI Parser → Live UDP / Replay Mode                             │
│                      ↓                                           │
│         ┌─────────────────────────────┐                         │
│         │   ThroughWallDetector       │                         │
│         │  ┌─────────────────────┐    │                         │
│         │  │ ChannelBaseline     │ ×6 │ 每频道基线              │
│         │  │ - calibrate()       │    │                         │
│         │  │ - computeDeviation()│    │                         │
│         │  └─────────────────────┘    │                         │
│         └─────────────────────────────┘                         │
│                      ↓                                           │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Detection Pipeline:                                     │    │
│  │  1. Calibration Phase (30-60s)                           │    │
│  │  2. Per-Channel Deviation Calculation                    │    │
│  │  3. Weighted Fusion (lower freq = higher weight)         │    │
│  │  4. Cross-Channel Coherence Check                        │    │
│  │  5. Alert Logic (consecutive frames)                     │    │
│  └─────────────────────────────────────────────────────────┘    │
│                      ↓                                           │
│  Visualization / JSON Output → Summary Report                    │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点目的详解

#### 2.2.1 物理原理

**为什么多频可以穿墙检测**:

低频 WiFi 信号比高频穿透墙壁更好。在 2.4 GHz 频段：

| 频道 | 频率 (MHz) | 干墙损耗 (dB) | 混凝土损耗 (dB) |
|------|------------|---------------|-----------------|
| 1 | 2412 | 2.5 | 8.0 |
| 6 | 2437 | 2.6 | 8.3 |
| 11 | 2462 | 2.7 | 8.6 |

**关键洞察**:
1. 绝对差异很小 (~0.2 dB)，但可测量
2. 6 个频道提供 6 个独立观测
3. 真实运动在所有频道上相干出现，噪声通常只影响单个频道
4. 频率多样性提供约 2.4x 的 SNR 改善 (√6)

#### 2.2.2 穿透权重 (`PENETRATION_WEIGHT`)

**目的**: 根据频率的穿透能力分配检测权重

```javascript
// scripts/through-wall-detector.js:74-81
const PENETRATION_WEIGHT = {
  1:  1.00,  // 2412 MHz - 最佳穿透
  3:  0.96,
  5:  0.92,
  6:  0.90,
  9:  0.85,
  11: 0.80,  // 2462 MHz - 最差穿透
};
```

**权重计算依据**:
- 基于干墙+立柱结构的近似损耗
- 权重与损耗成反比
- 频道 1 (最低频率) 获得最高权重

#### 2.2.3 频道基线 (`ChannelBaseline`)

**目的**: 使用 Welford 在线算法建立每频道的统计基线

**实现**:
```javascript
// scripts/through-wall-detector.js:93-163
class ChannelBaseline {
  constructor(channel) {
    this.nSub = 0;
    this.count = 0;
    this.mean = null;    // Float64Array
    this.m2 = null;      // Float64Array (用于方差计算)
    this.calibrated = false;
  }

  calibrate(amplitudes) {
    // Welford 在线均值和方差算法
    this.count++;
    for (let i = 0; i < n; i++) {
      const delta = amplitudes[i] - this.mean[i];
      this.mean[i] += delta / this.count;
      const delta2 = amplitudes[i] - this.mean[i];
      this.m2[i] += delta * delta2;
    }
  }

  computeDeviation(amplitudes) {
    // 计算 Z-score: |current - mean| / std
    const z = Math.abs(amplitudes[i] - this.mean[i]) / std[i];
    return mean(z);  // 平均 Z-score
  }
}
```

**Welford 算法优势**:
- 单次遍历，内存效率高
- 数值稳定性好
- 支持在线更新

#### 2.2.4 检测器状态机

**目的**: 管理校准→监测→警报的状态转换

```javascript
const STATUS = {
  CALIBRATING: 'CALIBRATING',  // 建立基线
  MONITORING:  'MONITORING',   // 正常监测
  ALERT:       'ALERT',        // 检测到运动
};
```

**状态转换**:
```
CALIBRATING ──(校准时间到达)──> MONITORING
                                    │
                                    │(融合分数 > 阈值 && 相干性 > 0.4)
                                    ↓
                                 ALERT
                                    │
                                    │(连续帧低于阈值)
                                    ↓
                              MONITORING
```

#### 2.2.5 融合检测算法

**目的**: 综合多个频道的信息，提高检测可靠性

**算法流程**:
```javascript
// scripts/through-wall-detector.js:192-278
ingestFrame(channel, amplitudes, timestamp) {
  // 1. 校准阶段
  if (this.status === STATUS.CALIBRATING) {
    baseline.calibrate(amplitudes);
    if (timestamp - this.startTime >= this.calibrateDuration) {
      this.status = STATUS.MONITORING;
    }
    return;
  }

  // 2. 计算每频道偏差
  const deviation = baseline.computeDeviation(amplitudes);
  const weight = PENETRATION_WEIGHT[channel] || 0.9;
  const weightedScore = deviation * weight;

  // 3. 融合分数 (加权平均)
  let sumWeighted = 0, sumWeights = 0;
  for (const [ch, score] of this.perChannelScores) {
    sumWeighted += score.weighted;
    sumWeights += PENETRATION_WEIGHT[ch] || 0.9;
  }
  this.fusedScore = sumWeights > 0 ? sumWeighted / sumWeights : 0;

  // 4. 跨频道相干性检查
  let agreeCount = 0;
  for (const score of this.perChannelScores.values()) {
    if (score.deviation > this.alertThreshold * 0.5) agreeCount++;
  }
  const coherence = agreeCount / this.perChannelScores.size;

  // 5. 警报逻辑
  if (this.fusedScore > this.alertThreshold && coherence > 0.4) {
    this.alertStreak++;
  } else {
    this.alertStreak = Math.max(0, this.alertStreak - 1);
  }
  this.alertActive = this.alertStreak >= this.consecutiveFrames;
}
```

**关键参数**:
- `alertThreshold`: 默认 2.5 (Z-score)
- `consecutiveFrames`: 默认 3 (减少误报)
- `coherenceThreshold`: 0.4 (40% 频道同意)

#### 2.2.6 频道分配

**目的**: 在回放模式下模拟多频道数据采集

**实现**:
```javascript
// scripts/through-wall-detector.js:346-352
const NODE1_CHANNELS = [1, 6, 11];
const NODE2_CHANNELS = [3, 5, 9];

function assignChannel(nodeId) {
  const channels = nodeId === 1 ? NODE1_CHANNELS : NODE2_CHANNELS;
  const ch = channels[nodeChannelIdx[nodeId] % channels.length];
  nodeChannelIdx[nodeId]++;
  return ch;
}
```

**说明**:
- 节点 1 使用非重叠频道: 1, 6, 11
- 节点 2 使用交错频道: 3, 5, 9
- 模拟 ADR-073 的多频扫描行为

### 2.3 可视化

**目的**: 提供直观的实时状态显示

**显示内容**:
1. 当前状态 (CALIBRATING / MONITORING / ALERT)
2. 融合分数仪表
3. 每频道详细数据 (频率、权重、偏差、加权分数)
4. 分数时间线 (Sparkline)
5. 警报历史

**示例输出**:
```
  THROUGH-WALL MOTION DETECTOR
  ========================================================

  [ MONITORING  ] Watching for through-wall motion

  Fused score: [████████████████████████████████░░░░░░░░] 1.85
                ^ threshold=2.5

  Per-Channel Deviation (weighted by penetration quality):
  --------------------------------------------------------
  Ch  Freq(MHz)  Weight  Deviation  Weighted   Status
   1    2412      1.00     2.34      2.34     <--
   3    2422      0.96     1.87      1.80
   5    2432      0.92     0.45      0.41
   6    2437      0.90     0.23      0.21
   9    2452      0.85     0.12      0.10
  11    2462      0.80     0.08      0.06

  Score Timeline (last 30 readings):
  ▃▄▅▆▇█▇▅▃▂▁▂▃▄▅▆▇█▇▅▃▂▁▂▃▄▅▆▇█

  Alert history: 2 alert(s)
  Consecutive frames above threshold: 0/3
  Calibrated channels: 1, 3, 5, 6, 9, 11
  Total frames: 15234
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 实时模式流程

```javascript
// scripts/through-wall-detector.js:466-498
function startLive() {
  const sock = dgram.createSocket('udp4');
  
  sock.on('message', (buf) => {
    const frame = parseCSIFrame(buf);
    if (!frame) return;
    
    detector.ingestFrame(frame.channel, frame.amplitudes, Date.now() / 1000);
    
    // 定时更新显示
    if (now - lastDisplayMs >= INTERVAL_MS) {
      displayUpdate();
      lastDisplayMs = now;
    }
  });
  
  sock.bind(PORT);
}
```

#### 3.1.2 回放模式流程

```javascript
// scripts/through-wall-detector.js:503-586
async function startReplay(filePath) {
  const rl = readline.createInterface({
    input: fs.createReadStream(filePath),
  });
  
  for await (const line of rl) {
    const record = JSON.parse(line);
    if (record.type !== 'raw_csi' || !record.iq_hex) continue;
    
    const amplitudes = parseIqHex(record.iq_hex, record.subcarriers || 64);
    const channel = record.channel || assignChannel(record.node_id);
    
    detector.ingestFrame(channel, amplitudes, record.timestamp);
    
    // 定时输出分析结果
    if (tsMs - lastAnalysisTs >= INTERVAL_MS) {
      const state = detector.getState();
      // 输出结果
    }
  }
  
  // 输出最终汇总
  printSummary();
}
```

### 3.2 数据结构

#### 3.2.1 CSI 帧

```javascript
{
  nodeId: number,        // 节点 ID
  nSubcarriers: number,  // 子载波数量
  freqMhz: number,       // 频率 (MHz)
  amplitudes: Float64Array,  // 子载波幅度
  channel: number        // WiFi 频道 (1-14)
}
```

#### 3.2.2 检测器状态

```javascript
{
  status: 'CALIBRATING' | 'MONITORING' | 'ALERT',
  fusedScore: number,           // 融合分数
  alertActive: boolean,         // 当前是否警报
  alertStreak: number,          // 连续警报帧数
  totalFrames: number,          // 总帧数
  calibratedChannels: number[], // 已校准频道列表
  perChannelScores: Array<{     // 每频道分数
    ch: number,
    deviation: string,
    weighted: string
  }>,
  alertCount: number,           // 警报次数
  scoreHistory: Array<{         // 分数历史
    timestamp: number,
    fusedScore: number,
    coherence: number,
    perChannel: Array<{ ch, dev, weight }>
  }>
}
```

### 3.3 协议与命令

#### 3.3.1 CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| `--port` | `-p` | 5006 | UDP 监听端口 |
| `--duration` | `-d` | - | 运行时长 (秒) |
| `--replay` | `-r` | - | 回放文件路径 |
| `--interval` | `-i` | 1000 | 显示更新间隔 (毫秒) |
| `--calibrate` | `-c` | 30 | 校准时间 (秒) |
| `--threshold` | `-t` | 2.5 | 警报阈值 (Z-score) |
| `--consecutive-frames` | - | 3 | 触发警报的连续帧数 |
| `--json` | - | false | JSON 输出模式 |

#### 3.3.2 使用示例

```bash
# 实时检测 (60秒校准)
node scripts/through-wall-detector.js --calibrate 60

# 指定阈值和运行时长
node scripts/through-wall-detector.js --port 5006 --duration 300 --threshold 3.0

# 回放模式
node scripts/through-wall-detector.js --replay data/recordings/overnight-1775217646.csi.jsonl
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `data/recordings/*.csi.jsonl` | 文件系统 | 回放模式数据源 |

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| CLI 参数解析 | 36-56 | `util.parseArgs` 解析 |
| 频道频率映射 | 64-65 | 2412 + (ch-1) × 5 |
| 穿透权重定义 | 74-81 | 6 频道权重表 |
| ChannelBaseline 类 | 93-163 | Welford 在线统计 |
| ThroughWallDetector 类 | 168-298 | 核心检测逻辑 |
| IQ 十六进制解析 | 303-318 | JSONL 数据解析 |
| CSI 帧解析 | 320-344 | UDP 二进制解析 |
| 频道分配 | 346-352 | 回放模式频道模拟 |
| 状态渲染 | 357-435 | ASCII 可视化 |
| 实时模式 | 466-498 | UDP 监听 |
| 回放模式 | 503-586 | 文件回放 |

### 4.3 输出示例

**JSON 输出**:
```json
{
  "timestamp": 1712345678.123,
  "status": "ALERT",
  "fusedScore": 3.45,
  "alertActive": true,
  "perChannel": [
    {"ch": 1, "deviation": "3.21", "weighted": "3.21"},
    {"ch": 3, "deviation": "2.87", "weighted": "2.76"},
    {"ch": 5, "deviation": "0.45", "weighted": "0.41"}
  ],
  "alertCount": 5
}
```

**汇总报告**:
```
============================================================
THROUGH-WALL DETECTION SUMMARY
============================================================
  Total frames: 15234
  Analysis windows: 1523
  Calibrated channels: 1, 3, 5, 6, 9, 11
  Alert windows: 45 / 1523 (3.0%)
  Total alerts: 5
  First alert at: t=342.5s
  Threshold: 2.5, Consecutive frames: 3
```

---

## 5. 依赖与外部交互

### 5.1 输入依赖

| 来源 | 协议 | 端口/格式 | 数据内容 |
|------|------|-----------|----------|
| ESP32 CSI 节点 | UDP | 5006, ADR-018 | 原始 CSI 帧 (0xC5110001) |
| 录制文件 | 文件 | `.csi.jsonl` | 历史 CSI 记录 |

### 5.2 CSI 数据包格式

**UDP 二进制格式**:
```
Offset  Size  Field
0       4     Magic: 0xC5110001
4       1     Node ID
5       1     保留
6       2     子载波数量 (n)
8       4     频率 (MHz)
12      8     保留
20      n×2   I/Q 数据 (每子载波 2 bytes)
```

### 5.3 上游调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| 用户 | 直接执行 | 实时穿墙检测 |
| 安全系统 | 子进程 | 集成到安防系统 |
| 研究人员 | 回放模式 | 算法验证 |

### 5.4 下游依赖

| 依赖 | 用途 |
|------|------|
| Node.js `dgram` | UDP 通信 |
| Node.js `fs` | 文件读取 |
| Node.js `readline` | 逐行读取 JSONL |
| Node.js `util.parseArgs` | CLI 参数解析 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 墙壁类型依赖

**风险**: 穿透权重基于干墙+立柱结构，其他墙壁类型（混凝土、砖墙）可能有不同的频率响应

**当前处理**:
- 使用可配置的权重表
- 校准阶段适应具体环境

**建议改进**:
- 添加 `--wall-type` 参数 (drywall/concrete/brick)
- 根据墙壁类型加载不同的权重配置

#### 6.1.2 多径干扰

**风险**: 室内多径反射可能导致信号变化被误判为运动

**当前缓解**:
- 跨频道相干性检查 (真实运动在多个频道上相干)
- 连续帧要求 (减少瞬时干扰导致的误报)

**建议改进**:
- 实现自适应阈值，根据环境噪声动态调整
- 添加多径抑制算法

#### 6.1.3 静态物体移动

**风险**: 墙壁后方的静态物体（家具、窗帘）移动可能被检测为人员运动

**建议改进**:
- 实现运动模式识别，区分人体运动和其他运动
- 结合其他传感器（如 PIR）进行验证

### 6.2 边界条件

| 边界 | 行为 | 建议 |
|------|------|------|
| 校准期间运动 | 基线建立不准确 | 添加运动检测，校准时警告用户 |
| 单频道数据 | 融合分数仅基于可用频道 | 降低单频道时的检测灵敏度 |
| 频道切换延迟 | 频道间时间差 | 考虑时间同步校准 |
| 墙壁太厚 | 信号衰减过大 | 添加信号质量评估，低质量时警告 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **自适应校准**: 检测校准期间的运动，自动延长校准时间
2. **灵敏度配置**: 添加 `--sensitivity` 参数 (low/medium/high)
3. **日志记录**: 将警报事件记录到文件，便于后续分析

#### 6.3.2 中期改进

1. **机器学习分类**: 使用历史数据训练分类器，区分人体运动和其他变化
2. **多墙支持**: 支持检测多个独立墙壁后方的运动
3. **方向估计**: 利用多节点数据估计运动方向

#### 6.3.3 长期改进

1. **3D 定位**: 结合多个 ESP32 节点实现墙壁后方人员的三维定位
2. **人数估计**: 估计墙壁后方的人数
3. **活动分类**: 区分行走、站立、坐下等不同活动

### 6.4 测试建议

| 测试类型 | 方法 | 通过标准 |
|----------|------|----------|
| 检测准确性 | 已知运动/静止序列 | 真阳性 > 90%，假阳性 < 10% |
| 校准稳定性 | 多次校准比较 | 基线标准差 < 10% |
| 跨频道一致性 | 同一运动在多频道上的表现 | 相干性 > 0.6 |
| 长时间稳定性 | 24 小时连续运行 | 无内存泄漏，基线不漂移 |

### 6.5 与其他应用的关系

Through-Wall Detector 是 ADR-078 定义的五种多频应用之一：

| 应用 | 与 Through-Wall Detector 的关系 |
|------|----------------------------------|
| RF Tomography | 共享多频道数据，穿墙检测可作为断层成像的输入 |
| Passive Radar | 共享频道扫描，穿墙检测关注低频优势，雷达关注多静态几何 |
| Material Classifier | 材料分类可辅助判断墙壁类型，优化穿墙检测参数 |
| Device Fingerprinting | 设备指纹可识别干扰源，减少误报 |

---

## 7. 相关文档与参考

- **ADR-078**: Multi-Frequency Mesh Sensing Applications
- **ADR-073**: Multi-frequency Mesh Scan
- **ADR-018**: ESP32 Dev Implementation (二进制帧格式)
- **Adib & Katabi (2013)**: "See Through Walls with WiFi!" ACM SIGCOMM
- **Wilson & Patwari (2010)**: "Radio Tomographic Imaging with Wireless Networks"
