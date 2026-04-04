# deep-scan.js 深度研究文档

## 1. 场景与职责

### 1.1 定位

`deep-scan.js` 是一个**RF 智能扫描报告工具**，通过监听 ESP32 节点发送的 CSI 数据包，生成关于房间内人员、活动、生命体征、位置、物体和电子设备的综合分析报告。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 多格式包解析 | 解析 ADR-018 原始 CSI、ADR-039 生命体征、ADR-069 特征向量 |
| 人员检测 | 基于存在分数和运动能量判断房间内是否有人 |
| 活动识别 | 根据运动能量和变异性识别活动类型 |
| 生命体征监测 | 分析呼吸率和心率，评估压力状态 |
| 位置估计 | 基于 RSSI 估计距离节点位置 |
| 物体检测 | 通过子载波方差识别金属物体、动态区域和静态环境 |
| 环境稳定性分析 | 分析相位漂移和 RSSI 稳定性 |

### 1.3 使用场景

```bash
# 基本扫描（默认 10 秒）
node scripts/deep-scan.js

# 指定绑定地址和持续时间
node scripts/deep-scan.js --bind 192.168.1.20 --duration 30

# 自定义端口
node scripts/deep-scan.js --port 5006 --duration 60
```

---

## 2. 功能点目的

### 2.1 解决的核心问题

WiFi 信号可以"看见"什么？
- 谁在场（存在检测）
- 他们在做什么（活动识别）
- 他们的生理状态（生命体征）
- 他们在哪里（位置估计）
- 周围有什么物体（环境感知）
- 看不见的物理现象（多径、菲涅尔区）

### 2.2 报告结构

| 章节 | 内容 |
|------|------|
| 📡 WHO IS IN THE ROOM | 存在检测和运动水平 |
| 🏃 ACTIVITY DETECTION | 活动类型识别 |
| ❤️ VITAL SIGNS | 呼吸率、心率、压力指标 |
| 📏 POSITION IN ROOM | 基于 RSSI 的距离和位置 |
| 🪑 OBJECTS DETECTED | 金属、动态、静态子载波分析 |
| 💻 ELECTRONICS | 已知 WiFi 设备列表 |
| 🔬 INVISIBLE PHYSICS | 相位漂移、RSSI 稳定性、菲涅尔区 |
| 🧬 RF FINGERPRINT | 8 维特征向量可视化 |

---

## 3. 具体技术实现

### 3.1 数据收集结构

```javascript
const vitals = {};    // nid -> [{time, br, hr, rssi, persons, motion, presence}]
const features = {};  // nid -> [{time, features}]
const raw = {};       // nid -> [{time, amps, phases, rssi, nSub}]
```

### 3.2 多格式包解析

```javascript
server.on('message', (buf, rinfo) => {
  if (buf.length < 5) return;
  const magic = buf.readUInt32LE(0);
  const nid = buf[4];

  // ADR-018: 原始 CSI 帧 (0xC5110001)
  if (magic === 0xC5110001 && buf.length > 20) {
    const iq = buf.subarray(20);
    const nSub = Math.floor(iq.length / 2);
    const amps = [];
    for (let i = 0; i < nSub * 2 && i < iq.length - 1; i += 2) {
      const I = iq.readInt8(i), Q = iq.readInt8(i + 1);
      amps.push(Math.sqrt(I * I + Q * Q));
    }
    if (!raw[nid]) raw[nid] = [];
    raw[nid].push({ time: Date.now(), amps, rssi: buf.readInt8(5), nSub });
  } 
  // ADR-039: 生命体征包 (0xC5110002)
  else if (magic === 0xC5110002 && buf.length >= 32) {
    const br = buf.readUInt16LE(6) / 100;      // 呼吸率 (BPM)
    const hr = buf.readUInt32LE(8) / 10000;    // 心率 (BPM)
    const rssi = buf.readInt8(12);
    const persons = buf[13];
    const motion = buf.readFloatLE(16);        // 运动能量
    const presence = buf.readFloatLE(20);      // 存在分数
    if (!vitals[nid]) vitals[nid] = [];
    vitals[nid].push({ time: Date.now(), br, hr, rssi, persons, motion, presence });
  } 
  // ADR-069: 特征向量 (0xC5110003)
  else if (magic === 0xC5110003 && buf.length >= 48) {
    const f = [];
    for (let i = 0; i < 8; i++) f.push(buf.readFloatLE(16 + i * 4));
    if (!features[nid]) features[nid] = [];
    features[nid].push({ time: Date.now(), features: f });
  }
});
```

### 3.3 统计工具函数

```javascript
function avg(arr) { 
  return arr.length ? arr.reduce((a, b) => a + b) / arr.length : 0; 
}

function std(arr) { 
  const m = avg(arr); 
  return Math.sqrt(arr.reduce((s, v) => s + (v - m) ** 2, 0) / (arr.length || 1)); 
}
```

### 3.4 存在检测

```javascript
console.log('\n📡 WHO IS IN THE ROOM');
for (const nid of Object.keys(vitals).sort()) {
  const v = vitals[nid];
  const lastP = v[v.length - 1].presence;
  const avgMotion = avg(v.map(x => x.motion));
  const status = lastP > 0.5 ? 'SOMEONE IS HERE' : 'Room may be empty';
  console.log(`  Node ${nid}: presence=${lastP.toFixed(1)} motion=${avgMotion.toFixed(1)} → ${status}`);
}
```

### 3.5 活动识别算法

```javascript
console.log('\n🏃 ACTIVITY DETECTION');
for (const nid of Object.keys(vitals).sort()) {
  const v = vitals[nid];
  const motions = v.map(x => x.motion);
  const avgM = avg(motions);
  const stdM = std(motions);
  
  let activity;
  if (avgM < 1) 
    activity = 'Very still — reading, watching, or sleeping';
  else if (avgM < 3 && stdM < 2) 
    activity = 'Light rhythmic movement — likely TYPING at keyboard';
  else if (avgM < 3 && stdM >= 2) 
    activity = 'Irregular light movement — TALKING or on the phone';
  else if (avgM < 8) 
    activity = 'Moderate activity — gesturing, shifting, reaching';
  else 
    activity = 'High activity — walking, exercising, standing';
  
  console.log(`  Node ${nid}: energy=${avgM.toFixed(1)} variability=${stdM.toFixed(1)} → ${activity}`);
}
```

**活动识别逻辑**:
| 平均运动 | 标准差 | 活动类型 |
|----------|--------|----------|
| < 1 | 任意 | 静止（阅读/观看/睡眠） |
| < 3 | < 2 | 键盘打字（规律性轻运动） |
| < 3 | ≥ 2 | 说话/打电话（不规律轻运动） |
| < 8 | 任意 | 中等活动（手势/移动） |
| ≥ 8 | 任意 | 高强度活动（行走/锻炼） |

### 3.6 生命体征分析

```javascript
console.log('\n❤️  VITAL SIGNS (contactless, through clothes)');
for (const nid of Object.keys(vitals).sort()) {
  const v = vitals[nid];
  const brs = v.map(x => x.br);
  const hrs = v.map(x => x.hr);
  const brAvg = avg(brs), brStd = std(brs);
  const hrAvg = avg(hrs), hrStd = std(hrs);

  // 呼吸状态
  let brState = brStd < 2 ? 'very regular (calm/focused)' : 
                brStd < 5 ? 'normal' : 
                'variable (talking/active)';
  
  // 心率状态
  let hrState = hrAvg < 60 ? 'athletic resting' : 
                hrAvg < 80 ? 'relaxed' : 
                hrAvg < 100 ? 'normal/active' : 
                'elevated';
  
  // 压力指标
  let stressHint = hrStd < 3 ? 'LOW stress (steady HR)' : 
                   hrStd < 8 ? 'MODERATE' : 
                   'HIGH variability (could be relaxed OR stressed)';

  console.log(`  Node ${nid}:`);
  console.log(`    Breathing: ${brAvg.toFixed(0)} BPM (±${brStd.toFixed(1)}) — ${brState}`);
  console.log(`    Heart rate: ${hrAvg.toFixed(0)} BPM (±${hrStd.toFixed(1)}) — ${hrState}`);
  console.log(`    Stress indicator: ${stressHint}`);
}
```

### 3.7 位置估计

```javascript
console.log('\n📏 POSITION IN ROOM');
const distances = {};
for (const nid of Object.keys(vitals).sort()) {
  const rssis = vitals[nid].map(x => x.rssi);
  const avgRssi = avg(rssis);
  // 自由空间路径损耗模型: d = 10^((P_t - P_r)/(10*n))
  // 假设 P_t = -30 dBm (1m 处), n = 2 (路径损耗指数)
  const dist = Math.pow(10, (-30 - avgRssi) / 20);
  distances[nid] = dist;
  console.log(`  Node ${nid}: RSSI=${avgRssi.toFixed(0)} dBm → ~${dist.toFixed(1)}m away`);
}

// 双节点位置估计
const nids = Object.keys(distances).sort();
if (nids.length >= 2) {
  const d1 = distances[nids[0]], d2 = distances[nids[1]];
  const ratio = d1 / (d1 + d2);
  const pos = ratio < 0.4 ? 'closer to Node ' + nids[0] : 
              ratio > 0.6 ? 'closer to Node ' + nids[1] : 
              'CENTERED between nodes';
  console.log(`  Position: ${pos} (ratio: ${(ratio * 100).toFixed(0)}%)`);
}
```

**距离估算公式**:
```
d = 10^((-30 - RSSI) / 20)

其中:
- -30 dBm: 1 米处的参考信号强度
- 20: 路径损耗指数 n=2 时的分母 (10*n)
```

### 3.8 物体检测算法

```javascript
console.log('\n🪑 OBJECTS DETECTED (metal = null subcarriers, furniture = stable, you = dynamic)');
for (const nid of Object.keys(raw).sort()) {
  const frames = raw[nid];
  if (!frames.length) continue;
  const nSub = frames[0].nSub;

  // 计算每子载波均值和方差
  const ampMeans = new Float64Array(nSub);
  const ampVars = new Float64Array(nSub);
  for (const f of frames) {
    for (let i = 0; i < Math.min(nSub, f.amps.length); i++) ampMeans[i] += f.amps[i];
  }
  for (let i = 0; i < nSub; i++) ampMeans[i] /= frames.length;
  
  for (const f of frames) {
    for (let i = 0; i < Math.min(nSub, f.amps.length); i++) {
      ampVars[i] += (f.amps[i] - ampMeans[i]) ** 2;
    }
  }
  for (let i = 0; i < nSub; i++) ampVars[i] = Math.sqrt(ampVars[i] / frames.length);

  // 分类子载波
  let nullCount = 0, dynamicCount = 0, staticCount = 0;
  const overallMean = ampMeans.reduce((a, b) => a + b) / nSub;
  for (let i = 0; i < nSub; i++) {
    if (ampMeans[i] < overallMean * 0.15) nullCount++;           // 金属（深零陷）
    else if (ampVars[i] > 1.0) dynamicCount++;                   // 动态（人在移动）
    else staticCount++;                                           // 静态（墙壁/家具）
  }

  console.log(`  Node ${nid} (${nSub} subcarriers, ${frames.length} frames):`);
  console.log(`    🔩 Metal objects: ${nullCount} null subcarriers (${(100 * nullCount / nSub).toFixed(0)}%)`);
  console.log(`    🧑 You/movement:  ${dynamicCount} dynamic subcarriers (${(100 * dynamicCount / nSub).toFixed(0)}%)`);
  console.log(`    🧱 Walls/furniture: ${staticCount} static (${(100 * staticCount / nSub).toFixed(0)}%)`);
}
```

**物体检测阈值**:
| 类型 | 条件 | 物理意义 |
|------|------|----------|
| 金属 | 幅度 < 15% 均值 | 完全反射，深零陷 |
| 动态 | 方差 > 1.0 | 人在移动造成变化 |
| 静态 | 其他 | 墙壁、天花板、家具 |

### 3.9 环境稳定性分析

```javascript
console.log('\n🔬 INVISIBLE PHYSICS');
for (const nid of Object.keys(raw).sort()) {
  const frames = raw[nid];
  if (frames.length < 2) continue;

  // 相位稳定性 = 房间稳定性
  const first = frames[0], last = frames[frames.length - 1];
  const nCommon = Math.min(first.amps.length, last.amps.length);
  let phaseShift = 0;
  for (let i = 0; i < nCommon; i++) {
    const ampChange = Math.abs(last.amps[i] - first.amps[i]);
    phaseShift += ampChange;
  }
  phaseShift /= nCommon;

  const rssis = frames.map(f => f.rssi);
  const rssiStd = std(rssis);

  console.log(`  Node ${nid}:`);
  console.log(`    Amplitude drift: ${phaseShift.toFixed(2)} over ${((last.time - first.time) / 1000).toFixed(0)}s — ${
    phaseShift < 1 ? 'STABLE environment' : 
    phaseShift < 3 ? 'minor movement' : 
    'active changes'}`);
  console.log(`    RSSI stability: ±${rssiStd.toFixed(1)} dB — ${
    rssiStd < 2 ? 'nobody walking between you and router' : 
    'movement in the WiFi path'}`);
  console.log(`    Fresnel zones: ${nCommon > 100 ? '128+ subcarriers = 5cm resolution potential' : nCommon + ' subcarriers'}`);
}
```

### 3.10 RF 指纹可视化

```javascript
console.log('\n🧬 YOUR RF FINGERPRINT RIGHT NOW');
for (const nid of Object.keys(features).sort()) {
  const f = features[nid];
  if (!f.length) continue;
  const last = f[f.length - 1].features;
  const names = ['Presence', 'Motion', 'Breathing', 'HeartRate', 'PhaseVar', 'Persons', 'Fall', 'RSSI'];
  console.log(`  Node ${nid}:`);
  for (let i = 0; i < 8; i++) {
    console.log(`    ${names[i].padStart(10)}: ${bar(last[i])} ${last[i].toFixed(2)}`);
  }
}

// 条形图生成
function bar(v, max = 20) {
  return '█'.repeat(Math.min(Math.round(v * max), max)) + 
         '░'.repeat(Math.max(max - Math.round(v * max), 0));
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 关键功能 |
|------|------|----------|
| `scripts/deep-scan.js` | 235 | 主脚本 |
| `scripts/rf-scan.js` | ~400 | 相关 RF 扫描工具 |

### 4.2 关键函数路径

```
main
├── dgram.createSocket('udp4')     # 创建 UDP 服务器
├── server.on('message', ...)      # 包解析和存储
│   ├── 0xC5110001: 原始 CSI       # raw[]
│   ├── 0xC5110002: 生命体征       # vitals[]
│   └── 0xC5110003: 特征向量       # features[]
├── setTimeout(report, DUR)        # 定时生成报告
└── report()                       # 生成综合分析报告
    ├── WHO IS IN THE ROOM         # 存在检测
    ├── ACTIVITY DETECTION         # 活动识别
    ├── VITAL SIGNS                # 生命体征
    ├── POSITION IN ROOM           # 位置估计
    ├── OBJECTS DETECTED           # 物体检测
    ├── ELECTRONICS                # 电子设备列表
    ├── INVISIBLE PHYSICS          # 物理现象
    └── RF FINGERPRINT             # 特征可视化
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
| ADR-039 | `docs/adr/ADR-039-esp32-edge-intelligence.md` | 生命体征包格式 |
| ADR-069 | `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` | 特征向量格式 |

### 5.3 网络交互

```
ESP32 Node(s) ──UDP 5006──> deep-scan.js
                                   │
                                   v
                         终端报告输出
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 距离估算不准确 | 位置估计误差大 | 使用多节点三角测量 |
| 活动识别误判 | 键盘打字 vs 说话混淆 | 增加更多特征（频率分析） |
| 静态人体检测 | 无法检测静止人员 | 结合呼吸检测 |
| 环境依赖 | 阈值可能不适用于所有环境 | 自适应阈值校准 |

### 6.2 边界条件

| 边界 | 当前行为 | 建议 |
|------|----------|------|
| 无数据包 | 空报告 | 添加"无数据"提示 |
| 单节点 | 无法定位 | 提示需要多节点 |
| 扫描时间过短 | 统计不显著 | 添加最小时间警告 |
| 子载波数不一致 | 使用第一个帧的 nSub | 动态适应 |

### 6.3 改进建议

1. **多节点三角测量**: 使用 3+ 节点进行 2D/3D 定位
2. **机器学习活动分类**: 用分类器替代规则判断
3. **历史趋势**: 显示生命体征的时间序列变化
4. **房间地图**: 生成房间物体布局图
5. **实时模式**: 持续更新而非单次报告
6. **导出功能**: 生成 JSON/CSV 报告文件

### 6.4 扩展功能

```javascript
// 实时模式
function startRealtimeMode(intervalMs = 1000) {
  setInterval(() => {
    process.stdout.write('\x1b[2J\x1b[H');  // 清屏
    report();  // 重新生成报告
  }, intervalMs);
}

// 异常检测
function detectAnomalies(vitals, raw) {
  const anomalies = [];
  // 检测心率异常
  const hrAvg = avg(vitals.map(v => v.hr));
  if (hrAvg > 120) anomalies.push('High heart rate detected');
  // 检测突然运动
  const motionStd = std(vitals.map(v => v.motion));
  if (motionStd > 10) anomalies.push('Sudden movement detected');
  return anomalies;
}
```

### 6.5 科学准确性改进

| 当前方法 | 改进方法 | 参考 |
|----------|----------|------|
| 简单 RSSI 距离 | 对数距离路径损耗模型 | IEEE 802.11 标准 |
| 固定阈值活动识别 | HMM/CRF 序列模型 | WiFi 感知文献 |
| 方差物体检测 | 机器学习分类器 | 材料识别研究 |
| 简单呼吸检测 | 峰值检测 + 滤波 | 医学信号处理 |
