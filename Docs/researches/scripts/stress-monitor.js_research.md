# Stress Monitor 深度研究文档

## 文件信息
- **路径**: `scripts/stress-monitor.js`
- **大小**: 13,463 bytes
- **类型**: Node.js 可执行脚本
- **关联 ADR**: ADR-077 (Novel RF Sensing Applications)

---

## 1. 场景与职责

### 1.1 应用场景

Stress Monitor 是 ADR-077 定义的六种新型 RF 感知应用之一，专注于**基于心率变异性 (HRV) 的压力检测**。它适用于以下场景：

1. **健康监测**: 长期跟踪用户的压力水平，识别高压力时段
2. **工作环境优化**: 检测工作环境对用户生理状态的影响
3. **睡眠质量关联**: 分析睡眠期间的压力变化，与睡眠阶段关联
4. **运动恢复评估**: 监测运动后的心率恢复速度

**重要免责声明**: 该工具仅用于信息性健康监测，**不是医疗设备**，不能用于临床诊断。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 心率数据采集 | 从 vitals 数据包 (0xC5110002) 接收心率时间序列 |
| HRV 分析 | 计算 RMSSD 和 LF/HF 比值 |
| 压力评分 | 综合 RMSSD 和 LF/HF 生成 0-100 的压力分数 |
| 趋势可视化 | ASCII 图表显示压力变化趋势 |
| 活动关联 | 将压力水平与运动能量关联分析 |

---

## 2. 功能点目的

### 2.1 功能模块分解

```
┌─────────────────────────────────────────────────────────────────┐
│                      Stress Monitor                              │
├─────────────────────────────────────────────────────────────────┤
│  CLI Parser → Live UDP / Replay Mode                             │
│                      ↓                                           │
│              ┌───────────────┐                                   │
│              │ HRVAnalyzer   │                                   │
│              │ - push()      │ ← 接收心率样本                    │
│              │ - analyze()   │ ← 执行 HRV 分析                   │
│              │ - renderTrend │ ← 生成趋势图                      │
│              └───────────────┘                                   │
│                      ↓                                           │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Analysis Pipeline:                                      │    │
│  │  1. RR 间隔计算 (60000 / HR)                              │    │
│  │  2. RMSSD 计算                                           │    │
│  │  3. FFT 频谱分析 → LF/HF                                 │    │
│  │  4. 压力评分合成                                         │    │
│  └─────────────────────────────────────────────────────────┘    │
│                      ↓                                           │
│  Visualization / JSON Output → Summary Report                    │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点目的详解

#### 2.2.1 数据采集 (`parseVitalsUdp` / `parseVitalsJsonl`)

**目的**: 从两种数据源提取心率和运动能量

**UDP 实时模式** (ADR-018 二进制):
```javascript
// scripts/stress-monitor.js:249-259
function parseVitalsUdp(buf) {
  const magic = buf.readUInt32LE(0);
  if (magic !== VITALS_MAGIC && magic !== FUSED_MAGIC) return null;
  return {
    timestamp: Date.now() / 1000,
    nodeId: buf.readUInt8(4),
    hr: buf.readUInt32LE(8) / 10000,  // 心率 (BPM)
    motion: buf.readFloatLE(16),       // 运动能量
  };
}
```

**JSONL 回放模式**:
```javascript
function parseVitalsJsonl(record) {
  if (record.type !== 'vitals') return null;
  return {
    timestamp: record.timestamp,
    nodeId: record.node_id,
    hr: record.heartrate_bpm || 0,
    motion: record.motion_energy || 0,
  };
}
```

#### 2.2.2 HRV 分析引擎 (`HRVAnalyzer`)

**目的**: 在滑动窗口上执行完整的 HRV 分析

**窗口配置**:
- 默认窗口: 300 秒 (5 分钟)
- 分析间隔: 5000 毫秒 (5 秒，可配置)
- 最大历史: 500 个分析结果

**分析流程**:

```
┌─────────────────────────────────────────────────────────────┐
│                    HRV Analysis Flow                         │
├─────────────────────────────────────────────────────────────┤
│  Input: HR samples (timestamp, hr, motion)                   │
│                      ↓                                       │
│  Step 1: RR Interval Calculation                             │
│    RR_ms = 60000 / HR_BPM                                    │
│    Filter: 20 < HR < 200 (去除异常值)                        │
│                      ↓                                       │
│  Step 2: RMSSD Calculation                                   │
│    diff[i] = RR[i] - RR[i-1]                                 │
│    RMSSD = sqrt(mean(diff²))                                 │
│                      ↓                                       │
│  Step 3: FFT Spectral Analysis                               │
│    - Resample to 1 Hz                                        │
│    - Apply Hann window                                       │
│    - Radix-2 FFT (Cooley-Tukey)                              │
│    - Calculate LF (0.04-0.15 Hz) and HF (0.15-0.40 Hz) power │
│    - LF/HF = LF_power / HF_power                             │
│                      ↓                                       │
│  Step 4: Stress Score Calculation                            │
│    RMSSD_norm = min(RMSSD / 100, 1.0)                        │
│    LFHF_norm = min(LFHF / 4.0, 1.0)                          │
│    stress = 50 * (1 - RMSSD_norm) + 50 * LFHF_norm           │
│                      ↓                                       │
│  Output: {timestamp, rmssd, lfhf, stress, hrMean, ...}       │
└─────────────────────────────────────────────────────────────┘
```

#### 2.2.3 FFT 实现

**目的**: 计算心率变异的频谱成分

**实现细节**:
```javascript
// scripts/stress-monitor.js:54-95
function fft(re, im) {
  const n = re.length;
  // 1. Bit-reversal permutation
  for (let i = 1, j = 0; i < n; i++) {
    // ... bit reversal logic
  }
  // 2. Cooley-Tukey butterfly operations
  for (let len = 2; len <= n; len *= 2) {
    // ... butterfly computation
  }
}
```

**特点**:
- 纯 JavaScript 实现，零外部依赖
- 要求输入长度为 2 的幂次
- 使用 `nextPow2()` 函数自动补齐

#### 2.2.4 压力评分算法

**目的**: 将 HRV 指标转换为直观的 0-100 压力分数

**生理基础**:
- **高 RMSSD**: 副交感神经主导 → 放松状态 → 低压力
- **高 LF/HF**: 交感神经主导 → 应激状态 → 高压力

**评分公式**:
```javascript
const maxRmssd = 100; // 典型最大 RMSSD (ms)
const rmssdNorm = Math.min(rmssd / maxRmssd, 1.0);
const lfhfNorm = Math.min(lfhf / 4.0, 1.0);
const stress = Math.round(50 * (1 - rmssdNorm) + 50 * lfhfNorm);
```

**压力等级划分**:
```javascript
stressLabel(score) {
  if (score < 20) return 'Very relaxed';
  if (score < 40) return 'Relaxed';
  if (score < 60) return 'Moderate';
  if (score < 80) return 'Stressed';
  return 'Very stressed';
}
```

#### 2.2.5 趋势可视化

**目的**: 提供压力变化的直观表示

**实现**:
```javascript
// scripts/stress-monitor.js:219-233
renderTrend(width) {
  const bars = ['\u2581', '\u2582', '\u2583', '\u2584', '\u2585', '\u2586', '\u2587', '\u2588'];
  for (let i = 0; i < this.history.length; i += step) {
    const s = this.history[i].stress;
    const idx = Math.min(7, Math.floor(s / 12.5));
    line += bars[idx];
  }
  return `Stress trend: ${line}  (low)\u2581\u2582\u2583\u2584\u2585\u2586\u2587\u2588(high)`;
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 实时模式流程

```javascript
// scripts/stress-monitor.js:361-405
function startLive() {
  const analyzer = new HRVAnalyzer(WINDOW_SEC);
  const server = dgram.createSocket('udp4');
  
  // 接收 UDP 数据包
  server.on('message', (buf) => {
    const v = parseVitalsUdp(buf);
    if (v) analyzer.push(v.timestamp, v.hr, v.motion);
  });
  
  // 定时分析
  setInterval(() => {
    const result = analyzer.analyze(Date.now() / 1000);
    // 输出结果 (JSON 或可视化)
  }, INTERVAL_MS);
  
  server.bind(PORT);
}
```

#### 3.1.2 回放模式流程

```javascript
// scripts/stress-monitor.js:264-356
async function startReplay(filePath) {
  const analyzer = new HRVAnalyzer(WINDOW_SEC);
  const rl = readline.createInterface({
    input: fs.createReadStream(filePath),
  });
  
  for await (const line of rl) {
    const record = JSON.parse(line);
    const v = parseVitalsJsonl(record);
    if (!v) continue;
    
    analyzer.push(v.timestamp, v.hr, v.motion);
    
    // 每 INTERVAL_MS 执行一次分析
    if (tsMs - lastAnalysisTs >= INTERVAL_MS) {
      const result = analyzer.analyze(v.timestamp);
      // 输出结果
    }
  }
  
  // 输出最终汇总
  printSummary(analyzer);
}
```

### 3.2 数据结构

#### 3.2.1 心率样本

```javascript
{
  timestamp: number,  // 秒级时间戳
  hr: number,         // 心率 (BPM)
  motion: number      // 运动能量 (0-∞)
}
```

#### 3.2.2 分析结果

```javascript
{
  timestamp: number,    // 分析时间戳
  rmssd: number,        // RMSSD (ms), 保留 2 位小数
  lfPower: number,      // 低频功率
  hfPower: number,      // 高频功率
  lfhf: number,         // LF/HF 比值, 保留 3 位小数
  stress: number,       // 压力分数 (0-100)
  hrMean: number,       // 平均心率
  motionMean: number,   // 平均运动能量
  samples: number       // 窗口内样本数
}
```

### 3.3 协议与命令

#### 3.3.1 CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| `--port` | `-p` | 5006 | UDP 监听端口 |
| `--replay` | `-r` | - | 回放文件路径 |
| `--json` | - | false | JSON 输出模式 |
| `--interval` | `-i` | 5000 | 分析间隔 (毫秒) |
| `--window` | `-w` | 300 | 分析窗口 (秒) |

#### 3.3.2 使用示例

```bash
# 实时监测
node scripts/stress-monitor.js --port 5006

# 回放分析
node scripts/stress-monitor.js --replay data/recordings/overnight-1775217646.csi.jsonl

# JSON 输出
node scripts/stress-monitor.js --replay FILE --json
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
| CLI 参数解析 | 29-43 | `util.parseArgs` 解析 |
| FFT 实现 | 54-95 | 基 2 Cooley-Tukey 算法 |
| HRVAnalyzer 类 | 106-234 | 核心分析引擎 |
| Vitals UDP 解析 | 249-259 | ADR-018 二进制解析 |
| Vitals JSONL 解析 | 239-247 | 录制文件解析 |
| 回放模式 | 264-356 | 文件回放逻辑 |
| 实时模式 | 361-405 | UDP 监听逻辑 |

### 4.3 输出示例

**实时可视化**:
```
=== STRESS MONITOR (ADR-077) ===
DISCLAIMER: Informational only. Not a medical device.

Stress: 45/100 █████████  Moderate
RMSSD: 52.34 ms | LF/HF: 1.234
HR: 72.5 BPM | Motion: 0.523
Window: 287 samples

Stress trend: ▃▄▅▆▇█▇▅▃▂▁▂▃▄▅▆▇█  (low)▁▂▃▄▅▆▇█(high)
```

**JSON 输出**:
```json
{
  "timestamp": 1712345678.123,
  "rmssd": 52.34,
  "lfPower": 1234.56,
  "hfPower": 987.65,
  "lfhf": 1.234,
  "stress": 45,
  "hrMean": 72.5,
  "motionMean": 0.523,
  "samples": 287
}
```

**汇总报告**:
```
======================================================================
STRESS ANALYSIS SUMMARY
DISCLAIMER: Informational only. Not a medical device.
======================================================================
Average stress: 42/100 (Moderate)
Range:          15 - 78
Windows:        156

Stress trend: ▃▄▅▆▇█▇▅▃▂▁▂▃▄▅▆▇█▇▅▃▂▁▂▃▄▅▆▇█▇▅▃▂▁▂▃▄▅▆▇█▇▅▃▂▁▂▃▄▅▆▇█

Activity correlation:
  Active periods (motion > 3):  avg stress 67 (23 windows)
  Rest periods (motion < 1):    avg stress 28 (89 windows)

Processed 15234 vitals packets
```

---

## 5. 依赖与外部交互

### 5.1 输入依赖

| 来源 | 协议 | 端口/格式 | 数据内容 |
|------|------|-----------|----------|
| ESP32 CSI 节点 | UDP | 5006, ADR-018 | Vitals 数据包 (0xC5110002) |
| 录制文件 | 文件 | `.csi.jsonl` | 历史 vitals 记录 |

### 5.2 Vitals 数据包格式

**UDP 二进制格式**:
```
Offset  Size  Field
0       4     Magic: 0xC5110002 (vitals) 或 0xC5110004 (fused)
4       1     Node ID
5       3     保留
8       4     心率 × 10000 (uint32)
12      4     保留
16      4     运动能量 (float32)
20+     -     扩展数据
```

### 5.3 上游调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| 用户 | 直接执行 | 健康监测 |
| CI/CD | 自动化测试 | 验证 HRV 算法 |
| 研究分析 | 回放模式 | 离线数据分析 |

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

#### 6.1.1 心率采样率限制

**风险**: ESP32 提供的心率数据约 1 Hz，远低于医疗级 ECG 的 250+ Hz

**影响**:
- HRV 高频成分 (HF: 0.15-0.40 Hz) 可能欠采样
- RMSSD 计算精度受限

**缓解**:
- 使用较长的分析窗口 (5 分钟) 提高统计可靠性
- 明确标注为"信息性"而非诊断性

#### 6.1.2 运动伪影

**风险**: 身体运动会产生 CSI 信号变化，可能被误判为心率变化

**当前缓解**:
- 记录运动能量，在报告中显示活动相关性
- 高运动时段的压力分数仅供参考

#### 6.1.3 个体差异

**风险**: RMSSD 和 LF/HF 的正常范围因人而异

**当前处理**:
- 使用固定的归一化参数 (max RMSSD = 100, max LF/HF = 4)
- 可能不适用于所有人群

### 6.2 边界条件

| 边界 | 行为 | 建议 |
|------|------|------|
| 窗口样本 < 10 | 返回 null，跳过分析 | 文档化最小数据要求 |
| RR 样本 < 5 | 返回 null | 同上 |
| HR < 20 或 > 200 | 过滤为异常值 | 合理的生理范围过滤 |
| HF 功率 ≈ 0 | LF/HF 设为 0 | 避免除零错误 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **个性化基线**: 添加 `--calibrate` 选项，根据用户历史数据建立个人基线
2. **运动过滤**: 添加 `--motion-threshold` 参数，高运动时暂停分析
3. **实时警报**: 添加 `--alert-threshold` 参数，压力超过阈值时发出警报

#### 6.3.2 中期改进

1. **多节点融合**: 利用多个 ESP32 节点的心率估计，提高准确性
2. **机器学习校准**: 使用有标签数据训练校准模型，将 RF 特征映射到压力水平
3. **频谱图分析**: 结合 ADR-076 的 CSI 频谱图，提高 HRV 估计精度

#### 6.3.3 长期改进

1. **医疗级验证**: 与医疗级 HRV 设备并行测试，量化准确性
2. **长期趋势分析**: 添加周/月级别的趋势分析和异常检测
3. **干预建议**: 基于压力模式提供个性化的放松建议

### 6.4 测试建议

| 测试类型 | 方法 | 通过标准 |
|----------|------|----------|
| 算法准确性 | 与医疗级 HRV 设备对比 | RMSSD 相关系数 > 0.8 |
| 实时性能 | 连续运行 24 小时 | 无内存泄漏，延迟 < 100ms |
| 边界条件 | 输入极端 HR 值 | 正确处理，不崩溃 |
| 回放一致性 | 同一文件多次回放 | 结果差异 < 1% |

### 6.5 相关应用

Stress Monitor 是 ADR-077 定义的六种应用之一，与其他应用的关系：

| 应用 | 输入 | 与 Stress Monitor 的关系 |
|------|------|--------------------------|
| Sleep Monitor | BR/HR 时间序列 | 共享数据采集，压力可作为睡眠质量的输入 |
| Apnea Detector | BR 时间序列 | 共享 vitals 数据，呼吸暂停影响 HRV |
| Gait Analyzer | 运动能量 | 运动信息可用于过滤压力分析的伪影 |
| Material Detector | CSI 幅度 | 环境变化可能影响 HRV 估计 |
| Room Fingerprint | 特征向量 | 房间状态可作为压力分析的上下文 |

---

## 7. 相关文档与参考

- **ADR-077**: Novel RF Sensing Applications
- **ADR-018**: ESP32 Dev Implementation (二进制帧格式)
- **ADR-073**: Multi-frequency Mesh Scan
- **HRV 理论基础**:
  - Task Force of the European Society of Cardiology (1996). "Heart rate variability: standards of measurement, physiological interpretation and clinical use." Circulation, 93(5), 1043-1065.
- **LF/HF 生理意义**:
  - Malliani, A. et al. (1991). "Cardiovascular neural regulation explored in the frequency domain." Circulation, 84(2), 482-492.
