# rf-scan.js 深度研究文档

## 文件信息
- **路径**: `scripts/rf-scan.js`
- **大小**: 20,083 bytes
- **类型**: Node.js 脚本 (UDP CSI 频谱分析器)
- **关联 ADR**: ADR-018, ADR-039, ADR-073, ADR-077

---

## 一、场景与职责

### 1.1 核心场景
`rf-scan.js` 是 RuView RF 房间扫描器，用于实时可视化 WiFi CSI (Channel State Information) 频谱数据。它监听来自 ESP32 节点的 UDP 数据包，构建房间的实时 RF 地图，识别：
- **Null 区域**: 金属物体造成的频率选择性衰落
- **静态反射体**: 墙壁、家具等固定障碍物
- **动态子载波**: 人体运动造成的相位/幅度变化
- **跨节点相关性**: 多节点间的信号一致性分析

### 1.2 系统定位
```
┌─────────────────────────────────────────────────────────────┐
│                    RuView 感知系统架构                        │
├─────────────────────────────────────────────────────────────┤
│  ESP32-S3 节点 (2+)                                          │
│  ├── CSI 采集 (100 Hz)                                       │
│  ├── 边缘 DSP (ADR-039)                                      │
│  └── UDP 发送 (端口 5006)                                     │
│                          ↓                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ rf-scan.js (本脚本)                                  │    │
│  │ ├── UDP 监听                                         │    │
│  │ ├── 数据包解析 (ADR-018)                             │    │
│  │ ├── 子载波分类 (null/dynamic/reflector/wall)         │    │
│  │ ├── 跨节点相关性计算                                  │    │
│  │ └── ASCII/JSON 可视化输出                             │    │
│  └─────────────────────────────────────────────────────┘    │
│                          ↓                                   │
│  下游: rf-tomography.js, room-fingerprint.js, sleep-monitor.js│
└─────────────────────────────────────────────────────────────┘
```

### 1.3 运行模式
1. **实时模式**: `node scripts/rf-scan.js` - 监听 UDP 端口 5006
2. **定时模式**: `node scripts/rf-scan.js --duration 30` - 扫描 30 秒后自动退出
3. **JSON 模式**: `node scripts/rf-scan.js --json` - 输出结构化 JSON 数据

---

## 二、功能点目的

### 2.1 功能清单

| 功能 | 目的 | 实现复杂度 |
|------|------|-----------|
| UDP CSI 帧接收 | 从 ESP32 接收二进制 CSI 数据 | 低 |
| 多包类型解析 | 支持 CSI/Vitals/Feature/Fused 四种包 | 中 |
| 子载波分类 | 识别 null/dynamic/reflector/wall 类型 | 中 |
| Welford 在线方差 | 实时计算子载波幅度方差 | 中 |
| 跨节点相关性 | 计算节点间皮尔逊相关系数 | 中 |
| 相位相干性检测 | 判断视距(LOS) vs 多径传播 | 中 |
| ASCII 频谱图 | 终端实时可视化 | 低 |
| JSON 输出 | 程序化接口 | 低 |

### 2.2 子载波分类算法

分类基于三个阈值：
```javascript
const NULL_THRESHOLD      = 2.0;    // 幅度低于此值 = null 子载波
const DYNAMIC_VAR_THRESH  = 0.15;   // 方差高于此值 = 动态(人体)
const STRONG_AMP_THRESH   = 0.85;   // 归一化幅度高于此值 = 强反射体
const COHERENCE_THRESH    = 0.7;    // 相位相干性高于此值 = 视距传播
```

分类决策树：
```
幅度 < NULL_THRESHOLD? 
  → YES: null (金属阻挡)
  → NO: 方差 > DYNAMIC_VAR_THRESH?
    → YES: dynamic (人体/运动)
    → NO: 归一化幅度 > STRONG_AMP_THRESH?
      → YES: reflector (强反射体)
      → NO: wall (静态背景)
```

---

## 三、具体技术实现

### 3.1 数据包格式 (ADR-018)

**CSI 帧 (magic: 0xC5110001)**
```
Offset  Size  Field
0       4     Magic (0xC5110001 LE)
4       1     Node ID
5       1     天线数量
6       2     子载波数量 (LE u16)
8       4     频率 MHz (LE u32)
12      4     序列号 (LE u32)
16      1     RSSI (i8, dBm)
17      1     噪声底 (i8, dBm)
18      2     保留
20      N*2   I/Q 对: (i8, i8) 每子载波
```

**Vitals 包 (magic: 0xC5110002)**
```
Offset  Size  Field
0       4     Magic (0xC5110002 LE)
4       1     Node ID
5       1     Flags (bit0=presence, bit1=fall, bit2=motion)
6       2     呼吸率 (BPM × 100)
8       4     心率 (BPM × 10000)
12      1     RSSI
13      1     人数
16      4     运动能量 (float LE)
20      4     存在分数 (float LE)
24      4     时间戳 ms
```

**Feature 包 (magic: 0xC5110003)**
```
Offset  Size  Field
0       4     Magic (0xC5110003 LE)
4       1     Node ID
6       2     序列号 (LE u16)
12      32    8×float 特征向量
```

### 3.2 核心类: NodeState

```javascript
class NodeState {
  constructor(nodeId) {
    this.nodeId = nodeId;
    this.amplitudes = new Float64Array(256);    // 当前幅度
    this.phases = new Float64Array(256);        // 当前相位
    this.ampHistory = [];                       // 历史快照 (循环缓冲区)
    this.phaseHistory = [];
    
    // Welford 在线方差计算
    this.ampMean  = new Float64Array(256);
    this.ampM2    = new Float64Array(256);
    this.ampCount = new Uint32Array(256);
  }
}
```

### 3.3 Welford 在线方差算法

用于实时计算子载波幅度的方差，无需存储所有历史值：
```javascript
updateAmplitudes(amplitudes, phases) {
  for (let i = 0; i < n; i++) {
    this.ampCount[i]++;
    const delta = amplitudes[i] - this.ampMean[i];
    this.ampMean[i] += delta / this.ampCount[i];
    const delta2 = amplitudes[i] - this.ampMean[i];
    this.ampM2[i] += delta * delta2;  // M2 = sum of squares of differences
  }
}

getVariance(i) {
  return this.ampCount[i] > 1 ? this.ampM2[i] / (this.ampCount[i] - 1) : 0;
}
```

### 3.4 跨节点相关性计算

使用皮尔逊相关系数：
```javascript
function computeCrossNodeCorrelation() {
  // Pearson correlation: r = (n*sum(xy) - sum(x)*sum(y)) / sqrt(...)
  let sumXY = 0, sumX = 0, sumY = 0, sumX2 = 0, sumY2 = 0;
  for (let i = 0; i < len; i++) {
    const x = n0.amplitudes[i];
    const y = n1.amplitudes[i];
    sumX += x; sumY += y;
    sumXY += x * y;
    sumX2 += x * x;
    sumY2 += y * y;
  }
  const denom = Math.sqrt((len * sumX2 - sumX * sumX) * (len * sumY2 - sumY * sumY));
  const correlation = denom > 0 ? (len * sumXY - sumX * sumY) / denom : 0;
  
  // 相位相干性
  let coherenceSum = 0;
  for (let i = 0; i < len; i++) {
    const phaseDiff = n0.phases[i] - n1.phases[i];
    coherenceSum += Math.cos(phaseDiff);
  }
  const phaseCoherence = len > 0 ? coherenceSum / len : 0;
}
```

### 3.5 关键代码路径

```
main()
  └── server.bind(PORT, args.bind)
      └── server.on('message', handlePacket)
          ├── parseCSIFrame() → NodeState.updateAmplitudes()
          ├── parseVitalsPacket() → node.vitals = ...
          └── parseFeaturePacket() → node.features = ...
      └── setInterval(display, INTERVAL_MS)
          ├── renderASCII()
          │   ├── node.getSpectrumBar()
          │   ├── node.getTypeMap()
          │   ├── node.classify()
          │   └── computeCrossNodeCorrelation()
          └── buildJsonOutput()
```

---

## 四、关键代码路径与文件引用

### 4.1 内部文件引用

| 引用 | 说明 |
|------|------|
| `dgram` | Node.js UDP 套接字 |
| `util.parseArgs` | CLI 参数解析 |
| `NodeState` | 节点状态管理类 (行 69-208) |
| `parseCSIFrame` | CSI 帧解析 (行 220-254) |
| `parseVitalsPacket` | Vitals 包解析 (行 256-281) |
| `parseFeaturePacket` | Feature 包解析 (行 283-297) |
| `computeCrossNodeCorrelation` | 跨节点分析 (行 357-401) |
| `renderASCII` | ASCII 可视化 (行 412-492) |
| `buildJsonOutput` | JSON 输出构建 (行 494-540) |

### 4.2 外部依赖

| 依赖 | 用途 |
|------|------|
| ESP32-S3 固件 | CSI 数据源 (ADR-018/039) |
| UDP 端口 5006 | 默认监听端口 |
| 终端/控制台 | ASCII 可视化输出 |

### 4.3 配置参数

```javascript
// 命令行参数
--port, -p      默认: 5006      UDP 监听端口
--bind, -b      默认: 0.0.0.0   绑定地址
--duration, -d  可选           扫描持续时间(秒)
--interval, -i  默认: 2000     显示更新间隔(ms)
--json          默认: false    JSON 输出模式
```

---

## 五、依赖与外部交互

### 5.1 上游依赖

```
ESP32-S3 固件
├── CSI 采集 (wifi_csi_info_t)
├── 边缘处理 (edge_processing.c, ADR-039)
└── UDP 发送 (stream_sender.c)
    └── 目标: 主机 IP:5006
```

### 5.2 下游消费者

| 消费者 | 交互方式 | 用途 |
|--------|----------|------|
| rf-tomography.js | 独立运行 | RF 断层成像 |
| room-fingerprint.js | 独立运行 | 房间状态指纹 |
| sleep-monitor.js | 独立运行 | 睡眠质量监测 |
| 用户/操作员 | 终端输出 | 实时监控 |
| 外部系统 | JSON 输出 | 数据集成 |

### 5.3 协议交互

```
┌─────────────┐      UDP/5006      ┌─────────────┐
│  ESP32-S3   │ ─────────────────> │  rf-scan.js │
│  (节点 1)   │   CSI 帧 (0xC5110001) │  (主机)     │
└─────────────┘                    └─────────────┘
                                          │
                                          │ 分析/可视化
                                          ↓
                                   ┌─────────────┐
                                   │  终端输出    │
                                   │  JSON 输出   │
                                   └─────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 单通道限制 | 中 | 仅分析单一 WiFi 通道，无法利用频率分集 |
| 阈值敏感 | 中 | 分类阈值 (NULL_THRESHOLD 等) 是硬编码的，可能需要根据环境调整 |
| 内存增长 | 低 | NodeState 历史缓冲区固定 50 帧，但节点数量无上限 |
| UDP 丢包 | 低 | 无重传机制，依赖 CSI 的高频采样冗余 |
| Windows 防火墙 | 低 | 绑定 0.0.0.0 可能被防火墙阻止 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 无数据 | 显示 "no data yet" 等待提示 |
| 单节点 | 跳过跨节点相关性分析 |
| 子载波数不匹配 | 取最小长度进行相关性计算 |
| 幅度全零 | 防止除零，maxAmp 设为 1 |
| 历史不足 | 方差计算返回 0 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **自适应阈值**
   ```javascript
   // 建议: 基于环境噪声动态调整阈值
   NULL_THRESHOLD = noiseFloor + 3 * noiseStd;
   ```

2. **多通道支持**
   - 参考 `rf-scan-multifreq.js` (ADR-073) 实现频率分集
   - 融合 6 个通道的数据进行 null 填充

3. **持久化存储**
   - 添加 `--output` 选项保存原始 CSI 数据
   - 支持后续离线分析

#### 6.3.2 中优先级

4. **Web 可视化**
   - 将 ASCII 可视化升级为 WebSocket 实时图表
   - 使用 D3.js 或 Chart.js 绘制频谱图

5. **异常检测**
   - 添加统计异常检测 (3-sigma 规则)
   - 识别突发的 RF 干扰

6. **配置热加载**
   - 支持 SIGHUP 信号重新加载阈值配置
   - 无需重启即可调整参数

#### 6.3.3 低优先级

7. **多播支持**
   - 支持监听多播地址，实现多客户端同时接收

8. **性能优化**
   - 使用 TypedArray 批量操作替代循环
   - 考虑 WebAssembly 加速相关性计算

### 6.4 测试建议

```bash
# 单元测试场景
1. 模拟 CSI 帧注入测试
2. 边界条件测试 (空数据、单节点、最大子载波)
3. 长时间运行稳定性测试 (内存泄漏)
4. 多节点并发测试

# 集成测试场景
1. 与 ESP32 固件端到端测试
2. 与 rf-tomography.js 数据一致性验证
3. 与 room-fingerprint.js 特征提取对比
```

---

## 七、附录

### 7.1 运行示例

```bash
# 基本用法
$ node scripts/rf-scan.js
RuView RF Scanner listening on 0.0.0.0:5006
Waiting for CSI frames from ESP32 nodes...

# 30 秒定时扫描
$ node scripts/rf-scan.js --duration 30 --json > scan-result.json

# 指定端口和绑定地址
$ node scripts/rf-scan.js --port 5007 --bind 192.168.1.20
```

### 7.2 输出示例

**ASCII 模式:**
```
=== RUVIEW RF SCAN -- Channel 5 (2432 MHz) ===
Node 1 (192.168.1.105) | 12.5 fps | RSSI -45 dBm | Noise -95 dBm
Spectrum: ▁▂▃▄▅▆▇█▇▅▃▁_▁▃▅▆█▇▅▃▁▁▃▅▆█▇▅▃▁▁▃▅▆█▇▅▃▁
Type:     ........^^..____..^^#^^..____..^^....^^#^^..____
          . wall  ^ person  # reflector  _ null(metal)

Objects: 5 null zones (metal) | 3 dynamic (person/motion) | 2 strong reflectors | 45 static
```

**JSON 模式:**
```json
{
  "timestamp": "2026-04-05T07:35:40.585Z",
  "elapsedMs": 15000,
  "totalFrames": 187,
  "nodes": [{
    "nodeId": 1,
    "channel": 5,
    "freqMhz": 2432,
    "fps": 12.47,
    "classification": {
      "nullCount": 5,
      "dynamicCount": 3,
      "reflectorCount": 2,
      "staticCount": 45
    }
  }]
}
```

### 7.3 相关文档

- ADR-018: ESP32 CSI 二进制帧格式
- ADR-039: ESP32 边缘智能管道
- ADR-073: 多频网格扫描
- ADR-077: 新型 RF 感知应用
