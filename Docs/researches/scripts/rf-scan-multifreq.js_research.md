# rf-scan-multifreq.js 研究文档

## 场景与职责

`rf-scan-multifreq.js` 是 RuView 项目中的多频 RF 房间扫描器，是 `rf-scan.js` 的扩展版本。该脚本监听 ESP32 节点通过 UDP 发送的 ADR-018 CSI 帧，支持多信道数据采集和宽频频谱合并分析，实现 **ADR-073** 规范中定义的多频网格扫描功能。

**核心职责：**
- 接收并解析多类型数据包（CSI、Vitals、Features、Fused）
- 按信道跟踪 CSI 数据，支持信道跳变场景
- 计算 Null 多样性（null diversity）- 多信道的核心优势
- 识别频率依赖型散射体（材料分类）
- 计算每信道穿透质量评分
- 生成宽频合并频谱视图
- 提供 ASCII 可视化界面和 JSON 输出模式

---

## 功能点目的

### 1. 多信道 CSI 跟踪
当 ESP32 节点启用信道跳变（`provision.py --hop-channels`）时，脚本能够分别跟踪每个信道的 CSI 数据，实现更全面的频谱感知。

### 2. Null 多样性分析
核心创新点：利用不同信道的 Null（深衰落）位置不同，通过多信道融合降低整体 Null 率，提高检测可靠性。

### 3. 频率依赖型散射体识别
检测在某些信道可见但在其他信道不可见的散射体，用于材料分类和物体识别。

### 4. 穿透质量评分
基于平均幅度、Null 率和频谱平坦度，为每个信道计算穿透质量评分，帮助选择最佳工作信道。

### 5. 邻居网络照明器跟踪
跟踪已知邻居 AP（如 `ruv.net`, `Cohen-Guest` 等）作为照明源，分析多源 CSI 采集场景。

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────┐
│  1. UDP 服务器启动                                           │
│     ─────────────────                                        │
│     绑定到指定端口（默认 5006）                              │
│     监听 CSI/Vitals/Features/Fused 数据包                    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  2. 数据包解析                                               │
│     ────────────────                                         │
│     根据 Magic Number 识别包类型：                           │
│     - 0xC5110001: CSI 帧                                     │
│     - 0xC5110002: Vitals 包                                  │
│     - 0xC5110003: Features 包                                │
│     - 0xC5110004: Fused 包                                   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  3. 按节点/信道状态更新                                      │
│     ────────────────────────                                 │
│     NodeState → ChannelState 层级结构                        │
│     每个信道独立维护：幅度、相位、Welford 方差统计           │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  4. 多频分析计算                                             │
│     ────────────────                                         │
│     - computeNullDiversity(): Null 多样性分析                │
│     - findFrequencyDependentObjects(): 频率依赖散射体        │
│     - computePenetrationScores(): 穿透质量评分               │
│     - buildWidebandSpectrum(): 宽频合并视图                  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│  5. 显示输出                                                 │
│     ────────────                                             │
│     ASCII 模式: 清屏 + 频谱条 + 分类统计                     │
│     JSON 模式: 结构化数据输出                                │
└─────────────────────────────────────────────────────────────┘
```

### 核心数据结构

**ChannelState 类：**
```javascript
class ChannelState {
  constructor(channel) {
    this.channel = channel;
    this.freqMhz = CHANNEL_FREQ[channel] || 0;
    this.nSubcarriers = 0;
    this.frameCount = 0;
    
    // 当前帧数据
    this.amplitudes = new Float64Array(256);
    this.phases = new Float64Array(256);
    
    // Welford 在线方差计算
    this.ampMean  = new Float64Array(256);
    this.ampM2    = new Float64Array(256);
    this.ampCount = new Uint32Array(256);
    
    // 该信道上的照明器
    this.illuminators = KNOWN_ILLUMINATORS.filter(n => n.channel === channel);
  }
}
```

**NodeState 类：**
```javascript
class NodeState {
  constructor(nodeId) {
    this.nodeId = nodeId;
    this.channels = new Map();  // channel -> ChannelState
    this.totalFrames = 0;
    this.vitals = null;
    this.features = null;
  }
}
```

**Magic Numbers（ADR-018 协议）：**
```javascript
const CSI_MAGIC     = 0xC5110001;  // CSI 帧
const VITALS_MAGIC  = 0xC5110002;  // 生命体征
const FEATURE_MAGIC = 0xC5110003;  // 特征向量
const FUSED_MAGIC   = 0xC5110004;  // 融合数据
const HEADER_SIZE   = 20;          // 包头大小
```

### CSI 帧解析

```javascript
function parseCSIFrame(buf) {
  const magic = buf.readUInt32LE(0);
  if (magic !== CSI_MAGIC) return null;

  const nodeId       = buf.readUInt8(4);
  const nAntennas    = buf.readUInt8(5) || 1;
  const nSubcarriers = buf.readUInt16LE(6);
  const freqMhz      = buf.readUInt32LE(8);
  const seq          = buf.readUInt32LE(12);
  const rssi         = buf.readInt8(16);
  const noiseFloor   = buf.readInt8(17);

  // 从 I/Q 对计算幅度和相位
  const amplitudes = new Float64Array(nSubcarriers);
  const phases = new Float64Array(nSubcarriers);
  
  for (let sc = 0; sc < nSubcarriers; sc++) {
    const offset = HEADER_SIZE + sc * 2;
    const I = buf.readInt8(offset);
    const Q = buf.readInt8(offset + 1);
    amplitudes[sc] = Math.sqrt(I * I + Q * Q);
    phases[sc] = Math.atan2(Q, I);
  }
  
  // 从频率推导信道
  let channel = 0;
  if (freqMhz >= 2412 && freqMhz <= 2484) {
    channel = freqMhz === 2484 ? 14 : Math.round((freqMhz - 2412) / 5) + 1;
  }
  
  return { nodeId, nSubcarriers, freqMhz, rssi, amplitudes, phases, channel };
}
```

### Null 多样性算法

```javascript
function computeNullDiversity() {
  // 收集所有信道的 ChannelState
  const allChannelStates = [];
  for (const node of nodes.values()) {
    for (const cs of node.channels.values()) {
      if (cs.frameCount > 0) allChannelStates.push(cs);
    }
  }
  
  // 获取每个信道的 Null 集合
  const channelNulls = new Map();
  for (const cs of allChannelStates) {
    channelNulls.set(cs.channel, {
      channel: cs.channel,
      nulls: new Set(cs.getNulls()),
      nSub: cs.nSubcarriers
    });
  }
  
  // 计算两两之间的 Null 互补性
  const pairwise = [];
  for (let i = 0; i < channels.length; i++) {
    for (let j = i + 1; j < channels.length; j++) {
      const c1 = channelNulls.get(channels[i]);
      const c2 = channelNulls.get(channels[j]);
      
      // c1 上为 Null 但 c2 上非 Null 的子载波数
      let c1ResolvedByC2 = 0;
      for (const idx of c1.nulls) {
        if (!c2.nulls.has(idx)) c1ResolvedByC2++;
      }
      
      pairwise.push({ ch1: channels[i], ch2: channels[j], 
                      c1ResolvedByC2, c2ResolvedByC1, ... });
    }
  }
  
  // 计算全局多样性增益
  const diversityGain = ((1 - fusedNulls / singleChannelNulls) * 100).toFixed(1);
  
  return { channels, pairwise, singleChannelNulls, fusedNulls, diversityGain };
}
```

### 穿透质量评分算法

```javascript
function computePenetrationScores() {
  for (const cs of node.channels.values()) {
    // 平均幅度（越高越好）
    const meanAmp = sumAmp / cs.nSubcarriers;
    
    // Null 率（越低越好）
    const nullPct = cs.getNullPercent();
    
    // 频谱平坦度 = 几何平均 / 算术平均
    const geoMean = Math.exp(logSum / count);
    const flatness = geoMean / meanAmp;
    
    // 综合质量评分
    const quality = (meanAmp / 20) * 0.4 + 
                    (1 - nullPct / 100) * 0.3 + 
                    flatness * 0.3;
  }
}
```

### 频率依赖型散射体检测

```javascript
function findFrequencyDependentObjects() {
  for (let i = 0; i < nSub; i++) {
    const amps = allChannelStates.map(cs => cs.amplitudes[i]);
    const maxAmp = Math.max(...amps);
    const minAmp = Math.min(...amps);
    
    // 跨信道幅度差异大 = 频率依赖散射体
    if (maxAmp > 0 && (maxAmp - minAmp) / maxAmp > 0.5) {
      results.push({
        subcarrier: i,
        bestChannel: allChannelStates[amps.indexOf(maxAmp)].channel,
        worstChannel: allChannelStates[amps.indexOf(minAmp)].channel,
        spread: ((maxAmp - minAmp) / maxAmp * 100).toFixed(0)
      });
    }
  }
}
```

### 已知照明器配置

```javascript
const KNOWN_ILLUMINATORS = [
  { ssid: 'ruv.net',                    channel: 5,  freq: 2432, signal: 100 },
  { ssid: 'Cohen-Guest',                channel: 5,  freq: 2432, signal: 100 },
  { ssid: 'COGECO-21B20',               channel: 11, freq: 2462, signal: 100 },
  { ssid: 'DIRECT-fa-HP M255 LaserJet', channel: 5,  freq: 2432, signal: 94  },
  { ssid: 'conclusion mesh',            channel: 3,  freq: 2422, signal: 44  },
  { ssid: 'NETGEAR72',                  channel: 9,  freq: 2452, signal: 42  },
  { ssid: 'NETGEAR72-Guest',            channel: 9,  freq: 2452, signal: 42  },
  { ssid: 'COGECO-4321',                channel: 11, freq: 2462, signal: 30  },
  { ssid: 'Innanen',                    channel: 6,  freq: 2437, signal: 19  },
];
```

---

## 关键代码路径与文件引用

### 本脚本内部类与函数

| 名称 | 类型 | 行号 | 功能 |
|------|------|------|------|
| `ChannelState` | class | 88-193 | 单信道状态管理 |
| `NodeState` | class | 198-228 | 单节点多信道状态 |
| `parseCSIFrame()` | function | 240-279 | CSI 帧解析 |
| `parseVitalsPacket()` | function | 281-300 | Vitals 包解析 |
| `parseFeaturePacket()` | function | 302-310 | Features 包解析 |
| `handlePacket()` | function | 312-353 | 包分发处理 |
| `computeNullDiversity()` | function | 364-446 | Null 多样性分析 |
| `findFrequencyDependentObjects()` | function | 452-487 | 频率依赖散射体 |
| `computePenetrationScores()` | function | 494-540 | 穿透质量评分 |
| `buildWidebandSpectrum()` | function | 545-591 | 宽频合并视图 |
| `renderASCII()` | function | 602-720 | ASCII 可视化 |
| `buildJsonOutput()` | function | 722-765 | JSON 输出构建 |

### 相关文件

| 文件路径 | 关系 |
|----------|------|
| `scripts/rf-scan.js` | 基础版本，单信道支持 |
| `docs/adr/ADR-073-multifrequency-mesh-scan.md` | 架构设计文档 |
| `firmware/esp32-csi-node/provision.py` | 信道跳变配置工具 |

### CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| `--port` | `-p` | `5006` | UDP 监听端口 |
| `--duration` | `-d` | 无 | 扫描时长（秒） |
| `--json` | 无 | `false` | JSON 输出模式 |
| `--interval` | `-i` | `2000` | 显示刷新间隔（毫秒） |

---

## 依赖与外部交互

### Node.js 依赖

| 模块 | 用途 |
|------|------|
| `dgram` | UDP 套接字通信 |
| `util.parseArgs` | 命令行参数解析 |

### 外部数据依赖

| 数据源 | 说明 |
|--------|------|
| ESP32 CSI 节点 | 通过 UDP 发送 CSI 帧 |
| `provision.py --hop-channels` | 启用信道跳变功能 |

### 网络协议

```
ESP32 Node (UDP Client)  →  rf-scan-multifreq.js (UDP Server)
     :5005 (default)              :5006 (default)
```

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 内存泄漏 | 长时间运行可能 OOM | 定期清理历史数据（已实现 50 帧限制） |
| UDP 丢包 | 数据不完整 | 序列号跟踪，但当前未实现重传 |
| 时钟漂移 | 多节点时间不同步 | 依赖 ESP32 时间戳，但当前未校准 |
| 信道识别错误 | 频率到信道映射错误 | 2.4GHz/5GHz 分别处理 |

### 边界条件

1. **子载波数量限制**：固定分配 256 长度数组，超过会截断
2. **信道数量限制**：硬编码 2.4GHz 1-14 信道，5GHz 36-177
3. **照明器硬编码**：`KNOWN_ILLUMINATORS` 需要手动更新
4. **单进程限制**：无法同时监听多个端口
5. **终端宽度限制**：频谱条显示截断到 80/100 字符

### 改进建议

1. **动态照明器发现**：从 WiFi 扫描自动发现邻居 AP
2. **实时频谱图**：使用 canvas/terminal-image 生成热图
3. **数据持久化**：支持将 CSI 数据保存为 HDF5/CSV
4. **多接收器支持**：同时监听多个 UDP 端口
5. **Web 界面**：使用 WebSocket 实时推送数据到浏览器
6. **机器学习集成**：实时异常检测和分类
7. **时间同步**：添加 NTP/PTP 时间同步支持
8. **数据压缩**：对历史数据进行压缩存储
9. **分布式部署**：支持多机协同扫描大范围区域
10. **信道推荐算法**：基于质量评分自动推荐最佳信道
