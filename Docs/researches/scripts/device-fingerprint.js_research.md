# device-fingerprint.js 深度研究文档

## 1. 场景与职责

### 1.1 定位

`device-fingerprint.js` 是 ADR-078 (Multi-Frequency Mesh Applications) 中**设备指纹应用**的实现，通过分析多频 WiFi 扫描中的 CSI 模式，识别和跟踪房间内电子设备的 RF 特征。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 设备指纹学习 | 在训练阶段学习已知设备的 CSI 基线特征 |
| 实时设备检测 | 将当前 CSI 与存储的指纹匹配 |
| 活动状态跟踪 | 检测设备从空闲到活跃的状态变化 |
| 多频分析 | 利用 6 个 WiFi 频道的频率多样性 |
| 可视化报告 | 显示设备活动表、时间线和频道活动 |
| 指纹持久化 | 保存/加载训练好的指纹 |

### 1.3 使用场景

```bash
# 实时模式（默认 20 秒学习）
node scripts/device-fingerprint.js

# 自定义端口和学习时间
node scripts/device-fingerprint.js --port 5006 --learn 30

# 回放模式
node scripts/device-fingerprint.js --replay data/recordings/overnight-1775217646.csi.jsonl

# 保存/加载指纹
node scripts/device-fingerprint.js --save-fingerprints fingerprints.json
node scripts/device-fingerprint.js --load-fingerprints fingerprints.json

# JSON 输出
node scripts/device-fingerprint.js --json
```

---

## 2. 功能点目的

### 2.1 解决的核心问题

不同电子设备具有独特的 RF 特征：
- **WiFi AP**: 独特的发射功率、相位噪声、时钟漂移
- **打印机**: 电机 EMI 产生特定的子载波调制
- **微波炉**: 2.45 GHz 磁控管在频道 8-11 产生宽带干扰
- **蓝牙设备**: 跳频产生瞬态尖峰

### 2.2 多频优势

单频道感知只能看到影响该频道的设备，多频扫描（2412-2462 MHz）可以：
- 观察完整的 50 MHz 频段
- 检测任何频道上的设备活动
- 利用频率选择性特征区分设备类型

### 2.3 已知设备列表

```javascript
const KNOWN_DEVICES = [
  { id: 'ruv-net',      ssid: 'ruv.net',                    channel: 5,  signal: 100, type: 'router' },
  { id: 'cohen-guest',  ssid: 'Cohen-Guest',                channel: 5,  signal: 100, type: 'router' },
  { id: 'cogeco-21b20', ssid: 'COGECO-21B20',               channel: 11, signal: 100, type: 'router' },
  { id: 'hp-printer',   ssid: 'DIRECT-fa-HP M255 LaserJet', channel: 5,  signal: 94,  type: 'printer' },
  { id: 'conclusion',   ssid: 'conclusion mesh',            channel: 3,  signal: 44,  type: 'mesh-node' },
  { id: 'netgear72',    ssid: 'NETGEAR72',                  channel: 9,  signal: 42,  type: 'router' },
  { id: 'cogeco-4321',  ssid: 'COGECO-4321',                channel: 11, signal: 30,  type: 'router' },
  { id: 'innanen',      ssid: 'Innanen',                    channel: 6,  signal: 19,  type: 'router' },
];
```

---

## 3. 具体技术实现

### 3.1 设备指纹类

```javascript
class DeviceFingerprint {
  constructor(device) {
    this.device = device;
    this.id = device.id;
    this.channel = device.channel;

    // 学习到的特征
    this.baselineMean = null;     // Float64Array: 每子载波均值
    this.baselineStd = null;      // Float64Array: 每子载波标准差
    this.varianceProfile = null;  // Float64Array: 特征方差模式
    this.nSub = 0;
    this.trainCount = 0;

    // Welford 累加器（训练用）
    this._sum = null;
    this._sumSq = null;
    this._frameAmps = [];  // 存储最近帧用于方差计算

    // 运行时状态
    this.activity = ACTIVITY.UNKNOWN;
    this.lastScore = 0;
    this.lastSeen = 0;
    this.activityHistory = [];
    this.maxHistory = 30;
  }
```

### 3.2 训练阶段

```javascript
/** 摄入训练帧 */
train(amplitudes) {
  const n = amplitudes.length;
  if (!this._sum) {
    this.nSub = n;
    this._sum = new Float64Array(n);
    this._sumSq = new Float64Array(n);
  }

  this.trainCount++;
  for (let i = 0; i < n && i < this.nSub; i++) {
    this._sum[i] += amplitudes[i];
    this._sumSq[i] += amplitudes[i] * amplitudes[i];
  }

  // 保留最近 10 帧用于方差特征
  this._frameAmps.push(new Float64Array(amplitudes));
  if (this._frameAmps.length > 10) this._frameAmps.shift();
}

/** 完成训练 */
finalizeTrain() {
  if (this.trainCount < 3 || !this._sum) return false;

  // 计算均值和标准差
  this.baselineMean = new Float64Array(this.nSub);
  this.baselineStd = new Float64Array(this.nSub);

  for (let i = 0; i < this.nSub; i++) {
    this.baselineMean[i] = this._sum[i] / this.trainCount;
    const variance = (this._sumSq[i] / this.trainCount) - (this.baselineMean[i] ** 2);
    this.baselineStd[i] = Math.sqrt(Math.max(0, variance));
    if (this.baselineStd[i] < 0.1) this.baselineStd[i] = 0.1;  // 防止除零
  }

  // 计算方差特征
  if (this._frameAmps.length >= 3) {
    this.varianceProfile = new Float64Array(this.nSub);
    for (let i = 0; i < this.nSub; i++) {
      let sum = 0, sumSq = 0;
      for (const frame of this._frameAmps) {
        sum += frame[i];
        sumSq += frame[i] * frame[i];
      }
      const n = this._frameAmps.length;
      const mean = sum / n;
      this.varianceProfile[i] = (sumSq / n) - (mean * mean);
    }
  }

  // 清理训练数据
  this._sum = null;
  this._sumSq = null;
  this._frameAmps = [];

  return true;
}
```

### 3.3 相似度评分

```javascript
/**
 * 评分新帧与设备指纹的匹配度
 * 返回相似度分数 (0 = 不匹配, 1 = 完美匹配)
 */
score(amplitudes) {
  if (!this.baselineMean) return 0;

  const n = Math.min(amplitudes.length, this.nSub);
  let matchScore = 0;
  let count = 0;

  for (let i = 0; i < n; i++) {
    // 与基线的归一化差异
    const diff = Math.abs(amplitudes[i] - this.baselineMean[i]);
    const normalizedDiff = diff / this.baselineStd[i];

    // 分数：在 1 个标准差内为 1.0，超出后递减
    const subScore = Math.exp(-0.5 * normalizedDiff * normalizedDiff);
    matchScore += subScore;
    count++;
  }

  return count > 0 ? matchScore / count : 0;
}
```

**评分函数说明**:
```
score = exp(-0.5 * (diff / std)²)

- diff = 0      → score = 1.0  (完美匹配)
- diff = std    → score = exp(-0.5) ≈ 0.6
- diff = 2*std  → score = exp(-2) ≈ 0.14
- diff = 3*std  → score = exp(-4.5) ≈ 0.01
```

### 3.4 活动检测

```javascript
/** 检测活动变化 */
detectActivity(amplitudes, timestamp) {
  const similarity = this.score(amplitudes);
  this.lastScore = similarity;
  this.lastSeen = timestamp;

  // 活动阈值
  const prevActivity = this.activity;
  if (similarity > 0.7) {
    this.activity = ACTIVITY.ACTIVE;    // 高相似度 = 设备活跃
  } else if (similarity > 0.4) {
    this.activity = ACTIVITY.CHANGED;   // 中等相似度 = 状态变化
  } else {
    this.activity = ACTIVITY.IDLE;      // 低相似度 = 设备空闲
  }

  // 记录状态转换
  if (prevActivity !== this.activity && prevActivity !== ACTIVITY.UNKNOWN) {
    this.activityHistory.push({
      timestamp,
      from: prevActivity,
      to: this.activity,
      score: similarity.toFixed(3),
    });
    if (this.activityHistory.length > this.maxHistory) {
      this.activityHistory.shift();
    }
  }

  return {
    id: this.id,
    ssid: this.device.ssid,
    type: this.device.type,
    channel: this.channel,
    activity: this.activity,
    similarity: similarity.toFixed(3),
    changed: prevActivity !== this.activity && prevActivity !== ACTIVITY.UNKNOWN,
  };
}
```

**活动状态定义**:
```javascript
const ACTIVITY = {
  UNKNOWN:  'unknown',   // 初始状态
  ACTIVE:   'active',    // 相似度 > 0.7
  IDLE:     'idle',      // 相似度 < 0.4
  CHANGED:  'changed',   // 0.4 <= 相似度 <= 0.7
};
```

### 3.5 指纹管理器

```javascript
class FingerprintManager {
  constructor(learnDuration) {
    this.learnDuration = learnDuration;  // 学习持续时间（秒）
    this.fingerprints = new Map();        // id -> DeviceFingerprint
    this.learning = true;
    this.startTime = null;
    this.totalFrames = 0;

    // 为已知设备初始化指纹
    for (const device of KNOWN_DEVICES) {
      this.fingerprints.set(device.id, new DeviceFingerprint(device));
    }
  }

  ingestFrame(channel, amplitudes, timestamp) {
    this.totalFrames++;
    if (!this.startTime) this.startTime = timestamp;

    // 学习阶段：训练该频道上的设备指纹
    if (this.learning) {
      for (const fp of this.fingerprints.values()) {
        if (fp.channel === channel) {
          fp.train(amplitudes);
        }
      }

      if (timestamp - this.startTime >= this.learnDuration) {
        // 完成所有指纹的训练
        let trained = 0;
        for (const fp of this.fingerprints.values()) {
          if (fp.finalizeTrain()) trained++;
        }
        this.learning = false;
        return { event: 'learn_complete', trained, total: this.fingerprints.size };
      }

      return { event: 'learning', elapsed: timestamp - this.startTime, duration: this.learnDuration };
    }

    // 检测阶段：对该频道上的所有设备评分
    const results = [];
    for (const fp of this.fingerprints.values()) {
      if (fp.channel === channel) {
        const result = fp.detectActivity(amplitudes, timestamp);
        results.push(result);
      }
    }

    return { event: 'detect', results };
  }
```

### 3.6 CSI 帧解析

```javascript
function parseCSIFrame(buf) {
  if (buf.length < HEADER_SIZE) return null;
  const magic = buf.readUInt32LE(0);
  if (magic !== CSI_MAGIC) return null;

  const nodeId = buf.readUInt8(4);
  const nSubcarriers = buf.readUInt16LE(6);
  const freqMhz = buf.readUInt32LE(8);

  // 解析 I/Q 数据为幅度
  const amplitudes = new Float64Array(nSubcarriers);
  for (let sc = 0; sc < nSubcarriers; sc++) {
    const offset = HEADER_SIZE + sc * 2;
    if (offset + 1 >= buf.length) break;
    const I = buf.readInt8(offset);
    const Q = buf.readInt8(offset + 1);
    amplitudes[sc] = Math.sqrt(I * I + Q * Q);
  }

  // 从频率计算频道号
  let channel = 0;
  if (freqMhz >= 2412 && freqMhz <= 2484) {
    channel = freqMhz === 2484 ? 14 : Math.round((freqMhz - 2412) / 5) + 1;
  }

  return { nodeId, nSubcarriers, freqMhz, amplitudes, channel };
}
```

### 3.7 频道分配（回放模式）

```javascript
const NODE1_CHANNELS = [1, 6, 11];
const NODE2_CHANNELS = [3, 5, 9];
const nodeChannelIdx = { 1: 0, 2: 0 };

function assignChannel(nodeId) {
  const channels = nodeId === 1 ? NODE1_CHANNELS : NODE2_CHANNELS;
  const ch = channels[nodeChannelIdx[nodeId] % channels.length];
  nodeChannelIdx[nodeId]++;
  return ch;
}
```

### 3.8 可视化渲染

**设备活动表**:
```javascript
function renderDeviceTable(manager) {
  const summary = manager.getSummary();
  const lines = [];

  if (summary.learning) {
    const elapsed = manager.startTime ? Date.now() / 1000 - manager.startTime : 0;
    const progress = Math.min(100, (elapsed / manager.learnDuration) * 100);
    const barLen = Math.floor(progress / 2);
    const bar = '\u2588'.repeat(barLen) + '\u2591'.repeat(50 - barLen);
    lines.push(`  Learning device signatures: [${bar}] ${progress.toFixed(0)}%`);
  }

  // 活动符号
  const activitySymbol = {
    [ACTIVITY.ACTIVE]:  '[ON] ',
    [ACTIVITY.IDLE]:    '[off]',
    [ACTIVITY.CHANGED]: '[CHG]',
    [ACTIVITY.UNKNOWN]: '[ ? ]',
  };

  lines.push('  Device                         Type       Ch  Similarity  Status');
  lines.push('  ' + '-'.repeat(65));

  for (const dev of summary.devices) {
    const status = activitySymbol[dev.activity] || '[ ? ]';
    const trained = dev.trained ? '' : ' (untrained)';
    lines.push(
      `  ${dev.ssid.substring(0, 28).padEnd(30)} ${dev.type.padEnd(10)} ${String(dev.channel).padStart(2)}  ` +
      `${dev.similarity.padStart(7)}     ${status}${trained}`
    );
  }

  return lines.join('\n');
}
```

**活动时间线**:
```javascript
function renderTimeline(manager) {
  const summary = manager.getSummary();
  const lines = [];

  lines.push('  Activity Transitions:');
  lines.push('  ' + '-'.repeat(50));

  let hasTransitions = false;
  for (const dev of summary.devices) {
    const fp = manager.fingerprints.get(dev.id);
    if (fp && fp.activityHistory.length > 0) {
      hasTransitions = true;
      const recent = fp.activityHistory.slice(-3);
      for (const t of recent) {
        const time = new Date(t.timestamp * 1000).toISOString().substring(11, 19);
        lines.push(`    ${time}  ${dev.ssid.substring(0, 20).padEnd(20)}  ${t.from} -> ${t.to}  (score=${t.score})`);
      }
    }
  }

  if (!hasTransitions) {
    lines.push('    (no transitions detected yet)');
  }

  return lines.join('\n');
}
```

**频道活动**:
```javascript
function renderChannelActivity(manager) {
  const summary = manager.getSummary();
  const lines = [];

  lines.push('  Per-Channel Device Activity:');

  const channels = [...new Set(summary.devices.map(d => d.channel))].sort((a, b) => a - b);
  for (const ch of channels) {
    const devs = summary.devices.filter(d => d.channel === ch);
    const activeCount = devs.filter(d => d.activity === ACTIVITY.ACTIVE).length;
    lines.push(`    ch${ch} (${CHANNEL_FREQ[ch]} MHz): ${activeCount}/${devs.length} devices active`);
    for (const dev of devs) {
      const bar = '\u2588'.repeat(Math.floor(parseFloat(dev.similarity) * 20));
      lines.push(`      ${dev.ssid.substring(0, 18).padEnd(18)} ${bar} ${dev.similarity}`);
    }
  }

  return lines.join('\n');
}
```

### 3.9 指纹持久化

```javascript
/** 保存指纹到文件 */
saveFingerprints(filePath) {
  const data = {};
  for (const [id, fp] of this.fingerprints) {
    if (fp.baselineMean) {
      data[id] = fp.exportFingerprint();
    }
  }
  fs.writeFileSync(filePath, JSON.stringify(data, null, 2));
  return Object.keys(data).length;
}

/** 从文件加载指纹 */
loadFingerprints(filePath) {
  if (!fs.existsSync(filePath)) return 0;
  const data = JSON.parse(fs.readFileSync(filePath, 'utf8'));
  let loaded = 0;
  for (const [id, fpData] of Object.entries(data)) {
    if (this.fingerprints.has(id)) {
      this.fingerprints.get(id).importFingerprint(fpData);
      loaded++;
    }
  }
  if (loaded > 0) this.learning = false;
  return loaded;
}
```

### 3.10 实时模式实现

```javascript
function startLive() {
  const sock = dgram.createSocket('udp4');

  sock.on('message', (buf) => {
    if (buf.length < 4) return;
    const magic = buf.readUInt32LE(0);
    if (magic !== CSI_MAGIC) return;

    const frame = parseCSIFrame(buf);
    if (!frame) return;

    const result = manager.ingestFrame(frame.channel, frame.amplitudes, Date.now() / 1000);

    // 宣布学习完成
    if (result && result.event === 'learn_complete' && !JSON_OUTPUT) {
      console.log(`\nLearning complete! Trained ${result.trained}/${result.total} device fingerprints`);
    }

    // 定期更新显示
    const now = Date.now();
    if (now - lastDisplayMs >= INTERVAL_MS) {
      displayUpdate();
      lastDisplayMs = now;
    }
  });

  sock.bind(PORT, () => {
    console.log(`Device Fingerprinter listening on UDP port ${PORT}`);
    console.log(`Learning duration: ${LEARN_DURATION}s`);
    console.log(`Known devices: ${KNOWN_DEVICES.length}`);
  });
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 关键功能 |
|------|------|----------|
| `scripts/device-fingerprint.js` | 715 | 主脚本 |
| `docs/adr/ADR-078-multifreq-mesh-applications.md` | 354 | 多频应用 ADR |
| `scripts/rf-scan-multifreq.js` | ~400 | 相关多频扫描工具 |

### 4.2 关键类与函数

```
DeviceFingerprint
├── train(amplitudes)              # 训练帧摄入
├── finalizeTrain()                # 完成训练
├── score(amplitudes)              # 相似度评分
├── detectActivity()               # 活动检测
├── exportFingerprint()            # 导出指纹
└── importFingerprint(data)        # 导入指纹

FingerprintManager
├── ingestFrame(ch, amps, ts)      # 摄入帧
├── getSummary()                   # 获取状态摘要
├── saveFingerprints(path)         # 保存指纹
└── loadFingerprints(path)         # 加载指纹

parseCSIFrame(buf)                 # 解析 CSI 帧
assignChannel(nodeId)              # 频道分配
renderDeviceTable(manager)         # 设备表渲染
renderTimeline(manager)            # 时间线渲染
renderChannelActivity(manager)     # 频道活动渲染
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 类型 |
|------|------|------|
| Node.js | 运行时 | 系统 |
| ESP32 节点 | CSI 数据源 | 硬件 |

### 5.2 协议依赖

| 协议/格式 | 来源 | 说明 |
|-----------|------|------|
| ADR-018 | `docs/adr/ADR-018-esp32-dev-implementation.md` | 原始 CSI 二进制帧 |
| ADR-073 | `docs/adr/ADR-073-multifrequency-mesh-scan.md` | 多频扫描规范 |
| ADR-078 | `docs/adr/ADR-078-multifreq-mesh-applications.md` | 设备指纹应用规范 |

### 5.3 相关脚本

| 脚本 | 关系 |
|------|------|
| `scripts/rf-scan-multifreq.js` | 共享多频扫描逻辑 |
| `scripts/passive-radar.js` | 同属于 ADR-078 应用 |
| `scripts/material-classifier.js` | 同属于 ADR-078 应用 |
| `scripts/through-wall-detector.js` | 同属于 ADR-078 应用 |
| `scripts/rf-tomography.js` | 同属于 ADR-078 应用 |

### 5.4 网络交互

```
ESP32 Node 1 (ch 1,6,11) ──┐
                            ├──> device-fingerprint.js
ESP32 Node 2 (ch 3,5,9) ────┘
                                   │
                    ┌──────────────┴──────────────┐
                    v                             v
            终端可视化输出                  fingerprints.json
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 频道跳变同步 | 频道分配可能不准确 | 使用二进制帧中的 freqMhz 字段 |
| 相似设备混淆 | 同类型设备特征相似 | 增加更多特征（相位、时间模式） |
| 环境变化 | 训练后环境变化导致误报 | 定期重新训练 |
| 多径干扰 | 多径效应改变特征 | 多节点验证 |

### 6.2 边界条件

| 边界 | 当前行为 | 建议 |
|------|----------|------|
| 训练帧不足 (<3) | 拒绝训练 | 添加警告 |
| 未知设备 | 无法检测 | 添加"未知设备"检测 |
| 单节点 | 频道分配受限 | 提示需要多节点 |
| 所有设备空闲 | 正常显示 | 添加环境基线学习 |

### 6.3 改进建议

1. **动态设备发现**: 自动发现未在 KNOWN_DEVICES 中的设备
2. **时间模式分析**: 分析设备活动的时间规律（打印机使用模式）
3. **多节点融合**: 结合多个 ESP32 的观测提高准确性
4. **在线学习**: 运行时持续更新指纹
5. **异常检测**: 检测与所有已知设备都不匹配的异常信号
6. **设备分类器**: 用机器学习替代规则判断设备类型

### 6.4 扩展功能

```javascript
// 未知设备检测
function detectUnknownDevice(amplitudes, channel, fingerprints) {
  const scores = fingerprints.map(fp => ({
    id: fp.id,
    score: fp.score(amplitudes)
  }));
  scores.sort((a, b) => b.score - a.score);
  
  // 如果最高分数低于阈值，标记为未知
  if (scores[0].score < 0.3) {
    return { type: 'unknown', confidence: 1 - scores[0].score };
  }
  return null;
}

// 设备使用统计
function generateUsageReport(fingerprints, timeRange) {
  const report = {};
  for (const fp of fingerprints.values()) {
    const activePeriods = fp.activityHistory.filter(
      h => h.to === ACTIVITY.ACTIVE && 
           h.timestamp >= timeRange.start && 
           h.timestamp <= timeRange.end
    );
    report[fp.id] = {
      totalActiveTime: calculateActiveTime(activePeriods),
      activationCount: activePeriods.length,
      averageSessionDuration: calculateAverageSession(activePeriods),
    };
  }
  return report;
}
```

### 6.5 与 ADR-078 其他应用的关系

ADR-078 定义了 5 个多频应用：

| 应用 | 脚本 | 本脚本关系 |
|------|------|-----------|
| RF 断层成像 | `rf-tomography.js` | 共享 CSI 解析 |
| 被动双基地雷达 | `passive-radar.js` | 共享 CSI 解析 |
| 材料分类 | `material-classifier.js` | 共享 CSI 解析 |
| 穿墙检测 | `through-wall-detector.js` | 共享 CSI 解析 |
| 设备指纹 | `device-fingerprint.js` | 本脚本 |

### 6.6 科学基础

设备指纹的物理基础：

| 设备类型 | RF 特征来源 | 检测方法 |
|----------|-------------|----------|
| WiFi AP | 发射功率、相位噪声、时钟漂移 | 子载波均值模式 |
| 打印机 | 电机 EMI、加热元件 | 方差特征、瞬态检测 |
| 微波炉 | 2.45 GHz 磁控管泄漏 | 宽带干扰检测 |
| 蓝牙设备 | 跳频模式 | 瞬态尖峰检测 |
| 人体 | 多径反射、吸收 | 动态子载波分析 |
