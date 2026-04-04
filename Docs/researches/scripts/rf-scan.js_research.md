# rf-scan.js 深度研究文档

## 文件基本信息

| 属性 | 值 |
|------|-----|
| **文件路径** | `scripts/rf-scan.js` |
| **文件大小** | 20,083 bytes |
| **语言** | Node.js (JavaScript) |
| **依赖ADR** | ADR-018 (CSI二进制协议), ADR-073 (多频网格扫描) |
| **相关脚本** | `rf-scan-multifreq.js`, `benchmark-rf-scan.js` |

---

## 一、场景与职责

### 1.1 核心场景

`rf-scan.js` 是 RuView 项目的 **RF 房间扫描器**，用于实时分析 ESP32 节点通过 UDP 发送的 CSI (Channel State Information) 数据，构建房间的实时射频地图。该脚本主要用于：

1. **实时频谱分析** - 可视化 WiFi 子载波的幅度分布
2. **环境物体检测** - 识别金属物体（null zones）、静态反射器、动态人体
3. **跨节点关联分析** - 分析多个 ESP32 节点之间的信号相关性
4. **生命体征监控** - 显示呼吸率、心率、运动能量等 vitals 数据

### 1.2 部署场景

- **实验室环境调试** - 快速验证 ESP32 节点 CSI 数据流
- **现场部署监控** - 实时监控房间 RF 环境状态
- **数据采集验证** - 验证多频扫描配置是否正确

### 1.3 与项目整体的关系

```
┌─────────────────┐     UDP      ┌─────────────────┐
│  ESP32-S3 节点   │ ───────────> │   rf-scan.js    │
│  (ADR-018帧)    │   Port 5006  │  (本脚本)        │
└─────────────────┘              └────────┬────────┘
                                          │
                                          ▼
                              ┌─────────────────────┐
                              │  ASCII 频谱可视化    │
                              │  物体分类统计        │
                              │  跨节点相关性分析    │
                              └─────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能清单

| 功能编号 | 功能名称 | 目的 | 优先级 |
|---------|---------|------|--------|
| F1 | CSI 帧解析 | 解析 ESP32 发送的二进制 CSI 数据 | P0 |
| F2 | Vitals 包解析 | 解析生命体征数据包 | P0 |
| F3 | Feature 包解析 | 解析 8 维特征向量包 | P1 |
| F4 | 子载波分类 | 区分 null/dynamic/reflector/wall 类型 | P0 |
| F5 | ASCII 频谱可视化 | 实时显示子载波幅度分布 | P0 |
| F6 | 跨节点相关性分析 | 计算节点间幅度相关性和相位相干性 | P1 |
| F7 | JSON 输出模式 | 支持程序化数据消费 | P1 |
| F8 | 限时扫描模式 | 支持指定时长的扫描任务 | P2 |

### 2.2 核心算法目的

#### 2.2.1 Welford 在线方差算法

用于实时计算每个子载波的幅度方差，无需存储所有历史数据：

```javascript
// Welford's online algorithm
this.ampCount[i]++;
const delta = amplitudes[i] - this.ampMean[i];
this.ampMean[i] += delta / this.ampCount[i];
const delta2 = amplitudes[i] - this.ampMean[i];
this.ampM2[i] += delta * delta2;
```

**目的**：
- 内存效率高（只需存储 count/mean/M2）
- 数值稳定性好（避免大数求和）
- 支持实时更新（每帧 O(n) 复杂度）

#### 2.2.2 子载波分类算法

基于幅度和方差将子载波分类为四种类型：

| 类型 | 符号 | 判定条件 | 物理意义 |
|------|------|---------|---------|
| Null | `_` | amplitude < 2.0 | 金属物体遮挡 |
| Person | `^` | variance > 0.15 | 动态人体/运动 |
| Reflector | `#` | normAmp > 0.85 | 强反射器 |
| Wall | `.` | 其他 | 静态环境 |

**目的**：
- 快速识别环境中的金属物体位置
- 检测人体存在和运动
- 区分静态和动态反射源

#### 2.2.3 Pearson 相关性计算

计算两个节点之间的幅度向量相关性：

```javascript
const denom = Math.sqrt((len * sumX2 - sumX * sumX) * (len * sumY2 - sumY * sumY));
const correlation = denom > 0 ? (len * sumXY - sumX * sumY) / denom : 0;
```

**目的**：
- 评估节点间观测到的 RF 环境相似度
- 检测 Line-of-Sight (LOS) vs Multipath 条件

---

## 三、具体技术实现

### 3.1 数据包格式

#### 3.1.1 CSI 帧格式 (ADR-018)

```
Offset  Size  Field
0       4     Magic: 0xC5110001 (LE)
4       1     Node ID (0-255)
5       1     Number of antennas
6       2     Number of subcarriers (LE u16)
8       4     Frequency Hz (LE u32)
12      4     Sequence number (LE u32)
16      1     RSSI (i8, dBm)
17      1     Noise floor (i8, dBm)
18      2     Reserved
20      N*2   I/Q pairs: (i8, i8) per subcarrier
```

#### 3.1.2 Vitals 包格式 (ADR-039)

```
Offset  Size  Field
0       4     Magic: 0xC5110002 (VITALS) / 0xC5110004 (FUSED)
4       1     Node ID
5       1     Flags (presence/fall/motion)
6       2     Breathing rate (BPM * 100)
8       4     Heart rate (BPM * 10000)
12      1     RSSI
13      1     Number of persons
16      4     Motion energy (float32)
20      4     Presence score (float32)
24      4     Timestamp ms
```

#### 3.1.3 Feature 包格式 (ADR-069)

```
Offset  Size  Field
0       4     Magic: 0xC5110003
4       1     Node ID
5       1     Reserved
6       2     Sequence number
8       8     Timestamp (microseconds)
16      32    Features[8] (8 x float32)
```

### 3.2 关键类设计

#### 3.2.1 NodeState 类

```javascript
class NodeState {
  constructor(nodeId) {
    this.nodeId = nodeId;
    this.address = null;           // IP 地址
    this.channel = 0;              // WiFi 信道
    this.freqMhz = 0;              // 频率 (MHz)
    this.rssi = 0;                 // 信号强度
    this.noiseFloor = 0;           // 噪声基底
    
    // 子载波状态
    this.amplitudes = new Float64Array(256);
    this.phases = new Float64Array(256);
    
    // 历史缓冲区 (循环队列)
    this.ampHistory = [];          // 幅度历史
    this.phaseHistory = [];        // 相位历史
    this.historyMaxLen = 50;       // ~10 seconds at 5 fps
    
    // Welford 方差计算
    this.ampMean = new Float64Array(256);
    this.ampM2 = new Float64Array(256);
    this.ampCount = new Uint32Array(256);
  }
}
```

### 3.3 关键流程

#### 3.3.1 主处理流程

```
┌─────────────┐
│   main()    │
└──────┬──────┘
       │
       ▼
┌─────────────┐     ┌─────────────┐
│  UDP Socket │────>│ handlePacket│
│   Listener  │     │             │
└─────────────┘     └──────┬──────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌────────────┐  ┌────────────┐  ┌────────────┐
    │CSI_MAGIC   │  │VITALS_MAGIC│  │FEATURE_MAGIC
    │0xC5110001  │  │0xC5110002  │  │0xC5110003  │
    └─────┬──────┘  └─────┬──────┘  └─────┬──────┘
          │               │               │
          ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │parseCSI  │    │parseVitals│   │parseFeature│
    │Frame()   │    │Packet()  │    │Packet()   │
    └────┬─────┘    └────┬─────┘    └────┬─────┘
         │               │               │
         ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │updateAmp │    │node.vitals│   │node.features│
    │litudes() │    │= vitals  │    │= features  │
    └──────────┘    └──────────┘    └──────────┘
```

#### 3.3.2 显示更新流程

```
┌─────────────────┐
│ setInterval()   │ 每 INTERVAL_MS (默认 2000ms)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    display()    │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌────────┐
│render  │ │build   │
│ASCII() │ │Json    │
│        │ │Output()│
└────────┘ └────────┘
```

### 3.4 CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| `--port` | `-p` | 5006 | UDP 监听端口 |
| `--bind` | `-b` | 0.0.0.0 | 绑定地址 |
| `--duration` | `-d` | null | 扫描持续时间（秒） |
| `--interval` | `-i` | 2000 | 显示更新间隔（毫秒） |
| `--json` | | false | JSON 输出模式 |

### 3.5 阈值常量

```javascript
const NULL_THRESHOLD      = 2.0;    // 幅度低于此值 = null subcarrier
const DYNAMIC_VAR_THRESH  = 0.15;   // 方差高于此值 = 动态（人体/运动）
const STRONG_AMP_THRESH   = 0.85;   // 归一化幅度高于此值 = 强反射器
const COHERENCE_THRESH    = 0.7;    // 相位相干性高于此值 = 视距
```

---

## 四、关键代码路径与文件引用

### 4.1 核心代码路径

| 代码路径 | 行号 | 功能 |
|---------|------|------|
| `NodeState.classify()` | 144-176 | 子载波分类算法 |
| `parseCSIFrame()` | 220-254 | CSI 帧解析 |
| `parseVitalsPacket()` | 256-281 | Vitals 包解析 |
| `computeCrossNodeCorrelation()` | 357-401 | 跨节点相关性计算 |
| `renderASCII()` | 412-492 | ASCII 可视化渲染 |
| `buildJsonOutput()` | 494-540 | JSON 输出构建 |

### 4.2 外部文件引用

| 引用 | 类型 | 说明 |
|------|------|------|
| `docs/adr/ADR-073-multifrequency-mesh-scan.md` | ADR | 多频扫描架构 |
| `docs/adr/ADR-018-esp32-dev-implementation.md` | ADR | CSI 二进制协议 |
| `docs/adr/ADR-039-esp32-edge-intelligence.md` | ADR | Vitals 包格式 |
| `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` | ADR | Feature 包格式 |

### 4.3 相关脚本

| 脚本 | 关系 | 说明 |
|------|------|------|
| `rf-scan-multifreq.js` | 扩展 | 多频扫描版本 |
| `benchmark-rf-scan.js` | 测试 | 性能基准测试 |
| `room-fingerprint.js` | 消费者 | 使用 feature 包进行房间指纹识别 |
| `sleep-monitor.js` | 消费者 | 使用 vitals 包进行睡眠监测 |

---

## 五、依赖与外部交互

### 5.1 运行时依赖

```javascript
// Node.js 内置模块
const dgram = require('dgram');        // UDP 通信
const { parseArgs } = require('util'); // CLI 参数解析
```

**无外部 npm 依赖** - 纯 Node.js 内置模块实现

### 5.2 输入依赖

| 来源 | 协议 | 端口 | 数据格式 |
|------|------|------|---------|
| ESP32-S3 节点 | UDP | 5006 (可配置) | ADR-018 二进制帧 |

### 5.3 输出格式

#### 5.3.1 ASCII 模式输出示例

```
=== RUVIEW RF SCAN -- Channel 5 (2432 MHz) ===
Node 1 (192.168.1.105) | 12.5 fps | RSSI -45 dBm | Noise -95 dBm
Spectrum: ▁▂▃▄▅▆▇█▇▅▃▁▁▃▅▆█▇▅▃▁▁▃▅▆█▇▅▃▁▁▃▅▆█▇▅▃
Type:     . . . . . . . ^ _ _ ^ . . . . # # . . .
          . wall  ^ person  # reflector  _ null(metal)

Objects: 2 null zones (metal) | 3 dynamic (person/motion) | 5 strong reflectors | 45 static
Nulls:   4% of subcarriers blocked

Person:  CENTERED | BR 16 BPM | HR 72 BPM | Motion LOW
Vitals:  ████████░░ 0.85 presence | ███░░░░░░░ 0.32 motion | 1 person(s)

--- Cross-Node Analysis ---
Correlation: 0.823 | Phase coherence: 0.912 | LINE-OF-SIGHT
Nulls: 1 shared | 1 node-0-only | 0 node-1-only

Elapsed: 120s | Total frames: 1500 | Nodes: 2
```

#### 5.3.2 JSON 模式输出示例

```json
{
  "timestamp": "2026-04-05T07:24:40.733Z",
  "elapsedMs": 120000,
  "totalFrames": 1500,
  "nodes": [
    {
      "nodeId": 1,
      "address": "192.168.1.105",
      "channel": 5,
      "freqMhz": 2432,
      "rssi": -45,
      "noiseFloor": -95,
      "fps": 12.5,
      "nSubcarriers": 64,
      "frameCount": 1500,
      "classification": {
        "nullCount": 2,
        "dynamicCount": 3,
        "reflectorCount": 5,
        "staticCount": 45,
        "nullPercent": 4.0
      },
      "vitals": {
        "presence": true,
        "presenceScore": 0.85,
        "motionEnergy": 0.32,
        "breathingRate": 16.0,
        "heartrate": 72.0,
        "nPersons": 1,
        "fall": false
      }
    }
  ],
  "crossNode": {
    "correlation": "0.823",
    "phaseCoherence": "0.912",
    "los": "LINE-OF-SIGHT",
    "sharedNulls": 1,
    "uniqueNulls0": 1,
    "uniqueNulls1": 0
  }
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|---------|------|---------|
| R1 - 单线程处理 | 中 | UDP 包处理在主线程，高帧率时可能丢包 | 已实现 50 帧历史缓冲区 |
| R2 - 内存增长 | 中 | NodeState 历史缓冲区无上限 | historyMaxLen = 50 限制 |
| R3 - 时钟漂移 | 低 | 多节点时间戳可能不同步 | 使用相对时间计算 FPS |
| R4 - 防火墙阻挡 | 中 | Windows 可能阻挡 0.0.0.0 绑定 | CLI 提供 --bind 参数 |

### 6.2 边界条件

| 边界 | 限制值 | 超出行为 |
|------|--------|---------|
| 最大子载波数 | 256 | 数组预分配大小 |
| 历史缓冲区长度 | 50 帧 | 循环覆盖旧数据 |
| 最大节点数 | 无硬限制 | Map 动态增长 |
| 最小包大小 | 4 bytes | 魔术数检查失败 |

### 6.3 改进建议

#### 6.3.1 短期改进 (Low-hanging fruit)

1. **添加 WebSocket 输出模式**
   ```javascript
   // 建议添加 --websocket 参数
   // 支持浏览器实时可视化
   ```

2. **支持配置文件**
   ```javascript
   // 建议支持 --config 参数
   // 阈值常量可配置化
   ```

3. **添加数据导出功能**
   ```javascript
   // 建议添加 --output 参数
   // 支持保存为 .csi.jsonl 格式
   ```

#### 6.3.2 中期改进

1. **多线程处理**
   - 使用 Worker Threads 处理 CSI 解析
   - 避免主线程阻塞影响 UDP 接收

2. **持久化存储**
   - 集成 SQLite 存储历史数据
   - 支持时间序列查询

3. **增强可视化**
   - 集成 blessed-contrib 图表库
   - 实时频谱瀑布图

#### 6.3.3 长期改进

1. **与 rf-scan-multifreq.js 合并**
   - 统一代码库，通过参数切换模式
   - 减少维护负担

2. **Web 界面**
   - 内嵌 HTTP 服务器
   - 浏览器访问实时仪表板

### 6.4 测试建议

```bash
# 单元测试建议
npm test -- rf-scan.test.js

# 集成测试建议
node scripts/rf-scan.js --duration 30 --json > test_output.json
jq '.nodes | length' test_output.json

# 性能测试建议
node scripts/benchmark-rf-scan.js --mode throughput
```

---

## 七、附录

### 7.1 相关 ADR 摘要

#### ADR-018: CSI 二进制帧格式
- 定义了 0xC5110001 魔术数
- 20 字节头部 + I/Q 数据
- 小端字节序

#### ADR-073: 多频网格扫描
- 6 信道扫描 (1, 3, 5, 6, 9, 11)
- 250ms 驻留时间
- 频率分集消除 null zones

#### ADR-039: ESP32 边缘智能
- Vitals 包格式 (0xC5110002)
- 呼吸率/心率/运动能量提取
- 1Hz 发送频率

#### ADR-069: Cognitum Seed CSI 管道
- Feature 包格式 (0xC5110003)
- 8 维特征向量
- 支持 kNN 搜索

### 7.2 术语表

| 术语 | 说明 |
|------|------|
| CSI | Channel State Information，信道状态信息 |
| RSSI | Received Signal Strength Indicator，接收信号强度指示 |
| I/Q | In-phase/Quadrature，同相/正交分量 |
| OFDM | Orthogonal Frequency Division Multiplexing，正交频分复用 |
| Null Zone | 信号衰减区域，通常由金属物体造成 |
| LOS | Line of Sight，视距传播 |
