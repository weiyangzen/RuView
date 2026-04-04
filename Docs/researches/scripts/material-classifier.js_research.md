# material-classifier.js 深度研究文档

## 场景与职责

`material-classifier.js` 是 WiFi-DensePose 项目中基于多频 CSI 数据的材料分类工具，实现了 ADR-078 中定义的"频率选择性材料分类"应用。该脚本利用不同材料对 WiFi 信号的频率依赖性吸收特性，通过分析 6 个 WiFi 信道的 CSI 零值/衰减模式来识别环境中的材料类型。

**核心职责：**
1. 接收并解析多频 CSI 数据（UDP 实时流或 JSONL 回放）
2. 按信道聚合子载波幅度数据
3. 计算频率选择性指标（平坦度比率、斜率、均值水平）
4. 基于决策树算法分类材料类型（金属、水、人体、木材、玻璃、空气）
5. 可视化材料分布图和频率响应曲线

**物理基础：**
- **金属**: 全频段均匀阻挡（频率平坦的深零值）
- **水/人体**: 强吸收，随频率增加而增强（介电损耗 ~ f²）
- **木材**: 轻度衰减，随频率增加（含水量影响）
- **玻璃**: 低衰减，接近频率平坦
- **人体**: 60-70% 含水量，强频率依赖性吸收

---

## 功能点目的

### 1. 多频数据采集与解析
- **目的**: 从 ESP32 节点接收跨 6 个信道的 CSI 数据
- **信道分配**: 
  - Node 1: 信道 1, 6, 11 (2412, 2437, 2462 MHz)
  - Node 2: 信道 3, 5, 9 (2422, 2432, 2452 MHz)
- **数据格式**: ADR-018 二进制协议或 JSONL 回放

### 2. 子载波幅度聚合
- **目的**: 为每个信道计算子载波幅度的统计特征
- **算法**: Welford 在线均值计算，支持滑动窗口更新
- **输出**: 每个信道的平均幅度向量、方差向量

### 3. 频率选择性分析
- **目的**: 量化幅度随频率的变化特性
- **指标**:
  - **平坦度比率**: std/mean（低 = 频率平坦）
  - **频率斜率**: 幅度 vs 频率的线性回归斜率
  - **均值水平**: 整体衰减程度

### 4. 材料分类决策树
- **目的**: 基于频率响应特征识别材料类型
- **决策逻辑**:
  ```
  IF 所有信道零值 → 金属
  ELSE IF 平坦度 < 0.15 AND 均值 < 3.0 → 金属
  ELSE IF 平坦度 < 0.15 AND 均值 > 10.0 → 空气
  ELSE IF 平坦度 < 0.15 AND 均值 > 6.0 → 玻璃
  ELSE IF 斜率 < -0.005 AND 均值 < 5.0 → 人体
  ELSE IF 斜率 < -0.003 AND 均值 < 8.0 → 水
  ELSE IF 斜率 < -0.001 AND 均值 >= 5.0 → 木材
  ELSE IF 平坦度 > 0.5 → 复杂/混合
  ELSE → 空气
  ```

### 5. 可视化输出
- **材料分布图**: ASCII 字符图显示每个子载波的材料类型
- **频率响应曲线**: 各信道的幅度条形图
- **趋势分析**: 整体频率响应斜率指示

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                  material-classifier.js 执行流程                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  启动模式选择                                                    │
│  ├── Live 模式: UDP 端口 5006 监听                              │
│  └── Replay 模式: 读取 .csi.jsonl 文件                          │
│                                                                  │
│  CSI 数据解析                                                    │
│  ├── 二进制 UDP (ADR-018):                                      │
│  │   ├── Magic: 0xC5110001                                      │
│  │   ├── Node ID, 子载波数, 频率(MHz)                            │
│  │   └── I/Q 数据 → 幅度计算: sqrt(I² + Q²)                     │
│  └── JSONL 回放:                                                 │
│      ├── 解析 iq_hex 字段                                       │
│      └── 模拟信道分配 (轮询 NODE1/2_CHANNELS)                   │
│                                                                  │
│  ChannelAccumulator 聚合                                         │
│  ├── 按信道累加幅度和与平方和                                     │
│  ├── 计算每子载波均值和方差                                      │
│  └── 获取活跃信道列表（按频率排序）                               │
│                                                                  │
│  MaterialClassifier 分类                                         │
│  ├── 对每个子载波:                                               │
│  │   ├── 收集跨信道幅度                                          │
│  │   ├── 计算统计特征                                            │
│  │   │   ├── 均值、标准差、平坦度比率                             │
│  │   │   └── 频率斜率（线性回归）                                 │
│  │   └── 决策树分类                                              │
│  └── 统计各材料类型数量                                          │
│                                                                  │
│  可视化输出                                                      │
│  ├── 材料分布 ASCII 图                                           │
│  ├── 频率响应条形图                                              │
│  └── 详细子载波列表（高选择性子载波）                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 数据结构

**CSI 帧结构 (ADR-018):**
```
Offset  Size  Field
0       4     Magic (0xC5110001)
4       1     Node ID
5       1     Reserved
6       2     nSubcarriers
8       4     freqMhz
12      4     Timestamp
16      4     Reserved
20      2*n   I/Q pairs (int8)
```

**ChannelAccumulator 内部状态:**
```javascript
{
  channels: Map<channel, {
    sum: Float64Array[nSub],      // 幅度累加和
    sumSq: Float64Array[nSub],    // 幅度平方累加和
    count: number,                // 帧计数
    nSub: number                  // 子载波数
  }>
}
```

**分类结果结构:**
```javascript
{
  channels: [1, 3, 5, 6, 9, 11],           // 活跃信道
  nSubcarriers: 64,                        // 子载波数
  frameCount: 1523,                        // 处理帧数
  materialCounts: {                        // 材料统计
    Metal: 12, Water: 45, Human: 128,
    Wood: 89, Glass: 234, Air: 156, Complex: 23
  },
  classifications: [{                      // 每子载波分类
    subcarrier: 0,
    material: "Human",
    char: "@",
    meanAmp: "4.5",
    flatRatio: "0.234",
    slopePerMHz: "-0.00823",
    amps: ["5.2", "4.8", "4.1", "3.9", "3.2", "2.8"]  // 每信道幅度
  }, ...]
}
```

### 核心算法

**1. I/Q 到幅度转换:**
```javascript
function parseIqHex(iqHex, nSubcarriers) {
  const bytes = Buffer.from(iqHex, 'hex');
  const amplitudes = new Float64Array(nSubcarriers);
  for (let sc = 0; sc < nSubcarriers; sc++) {
    const offset = 2 + sc * 2;  // 跳过2字节头部
    let I = bytes[offset];
    let Q = bytes[offset + 1];
    if (I > 127) I -= 256;      // 有符号转换
    if (Q > 127) Q -= 256;
    amplitudes[sc] = Math.sqrt(I * I + Q * Q);
  }
  return amplitudes;
}
```

**2. 频率斜率计算（线性回归）:**
```javascript
// 幅度 vs 频率的线性回归
let sumF = 0, sumA = 0, sumFF = 0, sumFA = 0;
for (let i = 0; i < channels.length; i++) {
  sumF += freqs[i];           // 频率累加
  sumA += amps[i];            // 幅度累加
  sumFF += freqs[i] * freqs[i];
  sumFA += freqs[i] * amps[i];
}
const nCh = channels.length;
const meanF = sumF / nCh;
const denomF = sumFF - sumF * meanF;
const slope = Math.abs(denomF) > 1e-6
  ? (sumFA - sumF * (sumA / nCh)) / denomF
  : 0;
```

**3. 决策树分类:**
```javascript
const NULL_THRESHOLD = 2.0;

let material;
if (allNull) {
  material = MATERIAL.METAL;
} else if (flatRatio < 0.15 && meanAmp < 3.0) {
  material = MATERIAL.METAL;
} else if (flatRatio < 0.15 && meanAmp > 10.0) {
  material = MATERIAL.AIR;
} else if (flatRatio < 0.15 && meanAmp > 6.0) {
  material = MATERIAL.GLASS;
} else if (slopePerMHz < -0.005 && meanAmp < 5.0) {
  material = MATERIAL.HUMAN;  // 幅度随频率降低 = 水/有机吸收
} else if (slopePerMHz < -0.003 && meanAmp < 8.0) {
  material = MATERIAL.WATER;
} else if (slopePerMHz < -0.001 && meanAmp >= 5.0) {
  material = MATERIAL.WOOD;
} else if (flatRatio > 0.5) {
  material = MATERIAL.COMPLEX;
} else {
  material = MATERIAL.AIR;
}
```

---

## 关键代码路径与文件引用

### 核心类

| 类名 | 职责 | 关键方法 |
|------|------|---------|
| `ChannelAccumulator` | 按信道聚合幅度数据 | `ingest()`, `getMeans()`, `getVariances()` |
| `MaterialClassifier` | 材料分类主逻辑 | `ingestFrame()`, `classify()` |

### 材料类型定义

```javascript
const MATERIAL = {
  METAL:   { name: 'Metal',   char: '#', desc: 'Total block, frequency-flat' },
  WATER:   { name: 'Water',   char: '~', desc: 'Strong absorption, freq-dependent' },
  HUMAN:   { name: 'Human',   char: '@', desc: '60-70% water, strong freq-dependent' },
  WOOD:    { name: 'Wood',    char: '|', desc: 'Mild attenuation, freq-increasing' },
  GLASS:   { name: 'Glass',   char: ':', desc: 'Low attenuation, frequency-flat' },
  AIR:     { name: 'Air',     char: '.', desc: 'Minimal attenuation' },
  COMPLEX: { name: 'Complex', char: '?', desc: 'Mixed/unclassifiable' },
};
```

### 相关 ADR

- **ADR-078**: Multi-Frequency Mesh Applications（多频网格应用）
- **ADR-073**: Multi-Frequency Mesh Scan（多频网格扫描）
- **ADR-018**: ESP32 Dev Implementation（二进制帧格式）

### 依赖模块

```javascript
const dgram = require('dgram');      // UDP 网络通信
const fs = require('fs');             // 文件系统
const readline = require('readline'); // JSONL 逐行读取
const { parseArgs } = require('util'); // CLI 参数解析
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| Node.js dgram | 内置模块 | UDP 套接字通信 |
| Node.js fs | 内置模块 | 文件读写 |
| Node.js readline | 内置模块 | 流式行读取 |
| ESP32 CSI 节点 | 硬件 | CSI 数据源（UDP 5006）|

### 网络协议

**UDP 数据接收:**
```
ESP32 Node 1 ──► UDP 5006 ──┐
                             ├──► material-classifier.js
ESP32 Node 2 ──► UDP 5006 ──┘
```

**数据包格式:**
- Magic: `0xC5110001` (4 bytes, little-endian)
- Header: 20 bytes 固定头部
- Payload: I/Q 数据（每子载波 2 bytes）

### 输入数据格式

**JSONL 回放格式:**
```json
{
  "timestamp": 1775217646.123,
  "node_id": 1,
  "type": "raw_csi",
  "iq_hex": "00000f030d030e040d030d030d030c020d020d01...",
  "subcarriers": 64,
  "rssi": -45
}
```

---

## 风险、边界与改进建议

### 风险分析

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| 单信道数据不足 | 无法分类（需≥2信道） | 中 | 检查并提示用户启用多频扫描 |
| 阈值不适应环境 | 分类准确率下降 | 中 | 提供 `--calibrate` 模式自适应调整 |
| 信道跳变同步丢失 | 信道标记错误 | 低 | 从二进制帧解析频率字段 |
| 计算资源不足 | 实时性下降 | 低 | 优化聚合算法，使用 WebGL 加速 |

### 边界条件

1. **最小信道数**: 需要至少 2 个信道才能计算频率斜率
2. **子载波对齐**: 不同信道的子载波数必须一致（通常 64）
3. **时间同步**: 跨信道数据需在时间窗口内聚合（默认 5 秒）
4. **动态范围**: 幅度值需在 0-255 范围内（ESP32 CSI 限制）

### 改进建议

1. **自适应阈值**
   ```javascript
   // 根据环境噪声自动调整 NULL_THRESHOLD
   const noiseFloor = computeNoiseFloor(calibrationData);
   const NULL_THRESHOLD = noiseFloor * 2;
   ```

2. **机器学习分类器**
   ```javascript
   // 用训练好的模型替代决策树
   const classifier = await tf.loadLayersModel('file://material-model.json');
   const prediction = classifier.predict(features);
   ```

3. **多帧平滑**
   ```javascript
   // 添加时间维度平滑减少抖动
   class TemporalSmoother {
     constructor(windowSize = 10) { this.buffer = []; }
     smooth(classification) {
       this.buffer.push(classification);
       if (this.buffer.length > windowSize) this.buffer.shift();
       return majorityVote(this.buffer);
     }
   }
   ```

4. **可视化增强**
   ```javascript
   // 添加 WebGL 热力图显示
   // 集成 Three.js 3D 材料分布可视化
   ```

5. **校准模式**
   ```bash
   # 添加校准命令
   node scripts/material-classifier.js --calibrate --material metal --duration 60
   ```

---

## 附录：使用示例

```bash
# Live 模式（实时接收 ESP32 数据）
node scripts/material-classifier.js --port 5006 --duration 60

# Replay 模式（分析录制的数据）
node scripts/material-classifier.js --replay data/recordings/overnight-1775217646.csi.jsonl

# JSON 输出（用于下游处理）
node scripts/material-classifier.js --replay data.csi.jsonl --json > material-log.jsonl

# 自定义窗口大小
node scripts/material-classifier.js --port 5006 --window 50 --interval 3000
```

**输出示例:**
```
  FREQUENCY-SELECTIVE MATERIAL CLASSIFICATION
  =======================================================

  Subcarrier Material Map (1 char = 1 subcarrier):
  ........................##########......................
  ........@@@@@@..........................................
  ~~~~~~~~~~~~~~~~~~~~....................................
  ...........................................||||||||||...

  Legend:
    # = Metal    (15.2%) Total block, frequency-flat
    ~ = Water    (8.5%) Strong absorption, freq-dependent
    @ = Human    (25.0%) 60-70% water, strong freq-dependent
    | = Wood     (12.3%) Mild attenuation, freq-increasing
    : = Glass    (18.8%) Low attenuation, frequency-flat
    . = Air      (20.2%) Minimal attenuation
```
