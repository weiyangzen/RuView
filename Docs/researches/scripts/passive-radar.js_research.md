# passive-radar.js 深度研究文档

## 文件信息
- **路径**: `scripts/passive-radar.js`
- **大小**: 22,691 bytes
- **类型**: Node.js 应用程序
- **关联 ADR**: ADR-078 (multifreq-mesh-applications)

---

## 一、场景与职责

### 1.1 应用场景
`passive-radar.js` 实现了一个**被动双基地雷达 (Passive Bistatic Radar)** 系统，利用环境中已有的 WiFi AP 信号作为照射源（illuminators of opportunity），通过 ESP32 节点捕获信道状态信息 (CSI) 来检测移动目标。

**核心应用场景包括：**
- **室内人员检测**: 利用邻居 WiFi AP 的信号穿透房间，检测人员移动
- **多频网格扫描**: 2 个 ESP32 节点在 6 个信道（1, 3, 5, 6, 9, 11）之间跳频
- **范围-多普勒映射**: 生成 Range-Doppler 图用于运动目标检测
- **多静态融合**: 结合多个照射源和接收节点的数据，估算目标位置

### 1.2 系统职责
1. **CSI 数据接收**: 通过 UDP 接收来自 ESP32 节点的 CSI 帧数据
2. **多普勒处理**: 计算相位变化率以确定目标速度
3. **距离处理**: 计算子载波间的相位斜率以确定目标距离
4. **多静态融合**: 融合多个照射源-接收节点对的检测结果
5. **可视化输出**: 在终端显示 Range-Doppler 图和检测结果

---

## 二、功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键类/函数 |
|---------|------|------------|
| **CSI 数据解析** | 解析 ESP32 发送的二进制 CSI 帧 | `parseCSIFrame()`, `parseIqHex()` |
| **照射源跟踪** | 为每个 AP 维护相位历史 | `IlluminatorTracker` |
| **Range-Doppler 计算** | 生成距离-多普勒图 | `computeRangeDoppler()` |
| **多静态融合** | 融合多节点检测结果 | `MultiStaticFusion` |
| **可视化渲染** | 终端图形化显示 | `renderRangeDoppler()`, `renderFusion()` |

### 2.2 运行模式

1. **实时模式 (Live Mode)**
   - 监听 UDP 端口（默认 5006）接收 CSI 帧
   - 实时处理并显示 Range-Doppler 图
   - 支持指定持续时间 (`--duration`)

2. **回放模式 (Replay Mode)**
   - 从 JSONL 文件读取历史 CSI 数据
   - 用于离线分析和调试
   - 支持 `--replay` 参数指定文件路径

---

## 三、具体技术实现

### 3.1 CSI 帧格式

```javascript
// CSI 帧头部结构 (20 bytes)
const CSI_MAGIC = 0xC5110001;  // ADR-018 魔数
const HEADER_SIZE = 20;

// 帧结构:
// Offset 0-3:   magic (uint32LE) - 0xC5110001
// Offset 4:     node_id (uint8)
// Offset 6-7:   nSubcarriers (uint16LE)
// Offset 8-11:  freqMhz (uint32LE)
// Offset 16:    rssi (int8)
// Offset 20+:   I/Q 数据 (每个子载波 2 bytes: I, Q)
```

### 3.2 Range-Doppler 算法实现

#### 3.2.1 多普勒处理（速度计算）
```javascript
// 对每个子载波进行线性回归
// fd = d(phase)/dt / (2*pi) -> velocity = fd * wavelength / 2
for (let sc = 0; sc < nSub; sc++) {
    // 相位解卷绕 (phase unwrapping)
    while (phase - prevPhase > Math.PI) phase -= 2 * Math.PI;
    while (phase - prevPhase < -Math.PI) phase += 2 * Math.PI;
    
    // 线性回归计算相位斜率
    const slope = (sumTP - sumT * (sumP / n)) / denom;
    dopplerPerSub[sc] = slope / (2 * Math.PI);
}
```

#### 3.2.2 距离处理
```javascript
// 子载波间隔: 312.5 kHz (OFDM)
const subcarrierSpacing = 312.5e3;

// 时延计算: tau = d(phase)/d(subcarrier_freq) / (2*pi)
const tau = Math.abs(slope) / (2 * Math.PI * subcarrierSpacing);

// 双基地距离: range = c * tau / 2
rangePerFrame[f] = SPEED_OF_LIGHT * tau / 2;
```

### 3.3 多静态融合算法

```javascript
// 每个照射源提供到目标的距离测量
// 目标位于以 TX (照射源) 和 RX (ESP32 节点) 为焦点的椭圆上
// 多个椭圆的交点给出目标位置

// 当前实现: 基于强度的质心法
let sumX = 0, sumY = 0, sumW = 0;
for (const det of detections) {
    const mx = (det.txPos[0] + det.rxPos[0]) / 2;
    const my = (det.txPos[1] + det.rxPos[1]) / 2;
    const w = det.intensity;
    sumX += mx * w;
    sumY += my * w;
    sumW += w;
}
const fusedPosition = { x: sumX / sumW, y: sumY / sumW };
```

### 3.4 数据结构

#### 3.4.1 照射源配置
```javascript
const ILLUMINATORS = [
    { ssid: 'ruv.net', channel: 5, signal: 100, pos: [1.5, 3.5], freq: 2432e6 },
    { ssid: 'Cohen-Guest', channel: 5, signal: 100, pos: [2.0, 3.8], freq: 2432e6 },
    // ... 更多 AP
];
```

#### 3.4.2 节点位置
```javascript
const NODE_POS = {
    1: [0, 2.0],
    2: [NODE_DISTANCE, 2.0],  // 默认 3.0m
};
```

#### 3.4.3 信道分配
```javascript
const NODE1_CHANNELS = [1, 6, 11];
const NODE2_CHANNELS = [3, 5, 9];
```

---

## 四、关键代码路径与文件引用

### 4.1 内部代码结构

```
passive-radar.js
├── CLI 参数解析 (parseArgs)
├── 常量定义 (CSI_MAGIC, CHANNEL_FREQ, etc.)
├── IlluminatorTracker 类
│   ├── ingest() - 摄入 CSI 帧
│   ├── computeRangeDoppler() - 计算 RD 图
│   └── getDominantDoppler() - 获取主导检测
├── MultiStaticFusion 类
│   ├── ingestFrame() - 摄入帧数据
│   ├── computeAll() - 计算所有 RD 图
│   └── fuseDetections() - 融合检测结果
├── CSI 解析函数
│   ├── parseIqHex() - 解析十六进制 I/Q
│   └── parseCSIFrame() - 解析二进制帧
├── 可视化函数
│   ├── renderRangeDoppler() - 渲染 RD 图
│   └── renderFusion() - 渲染融合结果
├── 运行模式
│   ├── startLive() - 实时模式
│   └── startReplay() - 回放模式
└── 入口点
```

### 4.2 外部依赖

| 依赖 | 用途 | 版本要求 |
|-----|------|---------|
| `dgram` | UDP 套接字通信 | Node.js 内置 |
| `fs` | 文件系统操作 | Node.js 内置 |
| `readline` | 逐行读取日志文件 | Node.js 内置 |
| `util.parseArgs` | CLI 参数解析 | Node.js 18+ |

### 4.3 相关 ADR 文档

- **ADR-078**: `docs/adr/ADR-078-multifreq-mesh-applications.md` - 多频网格应用架构
- **ADR-018**: CSI 帧格式规范 (magic: 0xC5110001)
- **ADR-073**: 多频网格扫描实现

---

## 五、依赖与外部交互

### 5.1 输入接口

#### 5.1.1 UDP 数据接收
```javascript
const sock = dgram.createSocket('udp4');
sock.bind(PORT, callback);
```

**预期数据格式:**
- 二进制 CSI 帧，符合 ADR-018 规范
- 帧头包含 node_id、信道频率、子载波数量
- 有效载荷为 I/Q 采样数据

#### 5.1.2 JSONL 回放文件
```javascript
// 每行一个 JSON 对象
{
    "type": "raw_csi",
    "node_id": 1,
    "timestamp": 1775217646.123,
    "subcarriers": 64,
    "iq_hex": "...",
    "channel": 6
}
```

### 5.2 输出接口

#### 5.2.1 终端可视化
- Range-Doppler 热力图（使用 Unicode 块字符）
- 多静态融合结果
- 检测到的目标位置、速度、距离

#### 5.2.2 JSON 输出 (`--json`)
```javascript
{
    "timestamp": 1775217646.789,
    "bistaticPairs": 8,
    "detections": [...],
    "fusedPosition": { "x": "1.23", "y": "2.34", "confidence": "0.75" }
}
```

### 5.3 与 ESP32 固件的交互

```
┌─────────────┐      UDP      ┌─────────────────┐
│ ESP32 Node 1│ ─────────────> │                 │
│ (Ch 1,6,11) │   CSI Frames   │  passive-radar  │
└─────────────┘                │     .js         │
                               │  (Aggregator)   │
┌─────────────┐                │                 │
│ ESP32 Node 2│ ─────────────> │                 │
│ (Ch 3,5,9)  │   CSI Frames   │                 │
└─────────────┘                └─────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 算法局限性
| 风险 | 描述 | 影响 |
|-----|------|------|
| **简化融合算法** | 使用质心法而非椭圆交点计算 | 定位精度受限 |
| **固定照射源** | AP 位置和信号强度硬编码 | 环境变化时需要重新配置 |
| **相位解卷绕** | 简单加减 2π 可能失效 | 高速目标可能产生混叠 |
| **无卡尔曼滤波** | 缺少跟踪平滑 | 检测结果可能抖动 |

#### 6.1.2 运行时风险
| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **UDP 丢包** | 网络不稳定导致帧丢失 | 使用环形缓冲区，容忍丢失 |
| **时钟同步** | 多节点时间戳可能不同步 | 依赖单节点时间戳 |
| **内存增长** | 相位历史无限制增长 | maxHistory = 64 限制 |

### 6.2 边界条件

```javascript
// 算法参数边界
const maxDoppler = 5.0;     // Hz (~0.3 m/s at 2.4 GHz)
const maxRange = 10.0;      // meters
const maxHistory = 64;      // 相位历史帧数
const DOPPLER_BINS = 16;    // 多普勒分辨率
const RANGE_BINS = 12;      // 距离分辨率

// 最小数据要求
if (n < 4) return null;     // 至少需要 4 帧
if (nSub < 4) return null;  // 至少需要 4 个子载波
```

### 6.3 改进建议

#### 6.3.1 算法优化
1. **实现椭圆交点算法**: 替换质心法，使用非线性优化求解目标位置
2. **添加卡尔曼滤波**: 平滑目标轨迹，提高跟踪稳定性
3. **自适应阈值**: 根据环境噪声动态调整检测阈值
4. **多目标跟踪**: 支持同时跟踪多个目标

#### 6.3.2 工程改进
1. **动态 AP 发现**: 通过扫描自动发现环境中的 AP
2. **配置文件支持**: 将照射源配置外置到 YAML/JSON
3. **Web 可视化**: 使用 WebSocket + Canvas 替代终端显示
4. **数据持久化**: 将检测结果写入数据库

#### 6.3.3 测试建议
```bash
# 基础功能测试
node scripts/passive-radar.js --duration 60

# 回放测试
node scripts/passive-radar.js --replay data/recordings/test.csi.jsonl

# JSON 输出测试
node scripts/passive-radar.js --json --duration 30 | jq .

# 不同节点距离测试
node scripts/passive-radar.js --node-distance 5.0
```

### 6.4 性能考虑

| 指标 | 当前值 | 优化方向 |
|-----|-------|---------|
| 内存使用 | O(maxHistory * nSubcarriers) | 可配置历史长度 |
| 计算复杂度 | O(nFrames * nSubcarriers) | Web Worker 并行化 |
| 更新频率 | 3 秒 (INTERVAL_MS) | 可配置或自适应 |
| 显示限制 | 前 3 个照射源 | 可配置显示数量 |

---

## 七、调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                      passive-radar.js                        │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   startLive  │  │ startReplay  │  │  displayUpdate│      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                  │              │
│         ▼                 ▼                  ▼              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              processFrame / ingestFrame              │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                 │
│         ┌─────────────────┼─────────────────┐              │
│         ▼                 ▼                 ▼              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │Illuminator │  │Illuminator  │  │Illuminator  │        │
│  │Tracker #1  │  │Tracker #2   │  │Tracker #N   │        │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘        │
│         │                │                │               │
│         ▼                ▼                ▼               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │           MultiStaticFusion.computeAll()            │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                 │
│                           ▼                                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │          MultiStaticFusion.fuseDetections()         │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 八、总结

`passive-radar.js` 是 RuView 项目中实现被动雷达功能的核心工具，利用 WiFi CSI 信号进行无源目标检测。其实现了：

1. **完整的信号处理流程**: 从原始 I/Q 数据到 Range-Doppler 图
2. **多静态融合**: 支持多节点、多照射源的数据融合
3. **实时与回放双模式**: 适应不同测试和调试场景
4. **终端可视化**: 直观显示检测结果

该脚本与 ESP32 固件、ADR-078 架构紧密配合，是 WiFi 感知系统的重要组成部分。
