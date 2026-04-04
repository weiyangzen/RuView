# SNN-CSI Processor 深度研究文档

## 文件信息
- **路径**: `scripts/snn-csi-processor.js`
- **大小**: 16,779 bytes
- **类型**: Node.js 可执行脚本
- **关联 ADR**: ADR-074 (Spiking Neural Network for CSI Sensing)

---

## 1. 场景与职责

### 1.1 应用场景

SNN-CSI Processor 是 RuView 项目中实现 **脉冲神经网络 (Spiking Neural Network, SNN)** 实时 CSI 感知的核心组件。它针对以下场景设计：

1. **在线无监督学习**: 部署在新环境时，无需预先收集训练数据或离线训练，SNN 通过 STDP (Spike-Timing-Dependent Plasticity) 机制在运行中自适应学习环境的 RF 特征
2. **低功耗边缘计算**: 事件驱动架构使得在静止房间中几乎不消耗计算资源（无运动 = 极少脉冲）
3. **灾难响应快速部署** (ADR MAT): 在无法预先校准的紧急场景下，30 秒内即可产生可用的感知输出
4. **多模态感知融合**: 与现有的 FC Encoder 并行运行，为 SONA (Self-Optimizing Neural Architecture) 提供自适应信号源

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| CSI 帧接收与解析 | 通过 UDP 接收 ADR-018 二进制格式的 CSI 帧 |
| 幅度变化编码 | 计算子载波幅度差值并转换为脉冲率 |
| SNN 推理 | 运行 128-64-8 三层前馈脉冲神经网络 |
| STDP 在线学习 | 每帧更新突触权重，无需标签 |
| 输出平滑与可视化 | EWMA 平滑 + ASCII 实时可视化 |
| Cognitum Seed 转发 | 可选地将脉冲向量转发到 Seed 节点 |

---

## 2. 功能点目的

### 2.1 功能模块分解

```
┌─────────────────────────────────────────────────────────────────┐
│                     SNN-CSI Processor                            │
├─────────────────────────────────────────────────────────────────┤
│  CLI Parser → Frame Parser → DeltaTracker → Rate Encoding        │
│                                      ↓                          │
│                         ┌─────────────────────┐                 │
│                         │   SNN (128-64-8)    │                 │
│                         │  - LIF Neurons      │                 │
│                         │  - STDP Learning    │                 │
│                         │  - Lateral Inhibit  │                 │
│                         └─────────────────────┘                 │
│                                      ↓                          │
│  OutputSmoother → Visualization / JSON → Seed Forwarding        │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点目的详解

#### 2.2.1 ADR-018 帧解析 (`parseFrame`)

**目的**: 从 UDP 数据包中提取 CSI 子载波幅度信息

**支持格式**:
- Magic: `0xC5110001` (raw CSI), `0xC5110002` (vitals), `0xC5110003` (features)
- Header: 20 bytes (magic, version, flags, timestamp, frequency, RSSI, noise floor, subcarrier count, node ID, sequence number)
- Payload: I/Q 数据 (每子载波 4 bytes) 或仅幅度 (每子载波 2 bytes)

**关键代码路径**:
```javascript
// scripts/snn-csi-processor.js:103-145
function parseFrame(buf) {
  const magic = buf.readUInt32LE(0);
  // ... validation
  const amplitudes = new Float32Array(numSubcarriers);
  for (let i = 0; i < numSubcarriers; i++) {
    const real = buf.readInt16LE(offset);
    const imag = buf.readInt16LE(offset + 2);
    amplitudes[i] = Math.sqrt(real * real + imag * imag);
  }
  return { timestamp, frequency, rssi, noiseFloor, numSubcarriers, nodeId, seqNum, amplitudes };
}
```

#### 2.2.2 幅度差值跟踪 (`DeltaTracker`)

**目的**: 将绝对幅度转换为变化量，突出运动信息

**算法**:
1. 计算当前帧与前一帧的绝对差值: `delta[i] = |amp[i] - prev_amp[i]|`
2. 自适应归一化: 使用 EWMA 跟踪最大差值 `ewmaMaxDelta = 0.95 * ewmaMaxDelta + 0.05 * frameMax`
3. 输出归一化到 [0, 1]: `norm[i] = min(delta[i] / maxDelta, 1.0)`

**设计考量**:
- 第一帧返回全零（无参考基准）
- 自适应归一化使系统对环境变化鲁棒

#### 2.2.3 SNN 网络架构 (`createCSISnn`)

**目的**: 实现事件驱动的在线特征学习

**网络参数**:

| 参数 | 值 | 说明 |
|------|-----|------|
| 输入层 | 128 神经元 | 对应 128 个 CSI 子载波 |
| 隐藏层 | 64 神经元 (可配置) | LIF 神经元，tau=20ms |
| 输出层 | 8 神经元 | 对应 8 种感知模态 |
| 突触总数 | 8,704 | 输入→隐藏: 8,192; 隐藏→输出: 512 |
| 内存占用 | ~34 KB | 权重 + 神经元状态 |

**LIF (Leaky Integrate-and-Fire) 参数**:
```javascript
{
  dt: 1.0,           // 时间步长 1ms
  tau: 20.0,         // 膜时间常数 20ms
  v_rest: -70.0,     // 静息电位 -70mV
  v_reset: -75.0,    // 复位电位 -75mV
  v_thresh: -50.0,   // 发放阈值 -50mV
  resistance: 10.0,  // 膜电阻 10MΩ
}
```

**STDP 学习规则**:
- LTP (长时程增强): 突触前神经元先于突触后神经元发放 → 权重增加 `a_plus * exp(-dt/tau_stdp)`
- LTD (长时程抑制): 突触后神经元先于突触前神经元发放 → 权重减少 `a_minus * exp(-dt/tau_stdp)`
- 不对称性: `a_minus = a_plus * 0.6`，确保网络稳定

**侧向抑制**:
- 输出层使用 Winner-Take-All 机制
- 抑制强度: 15.0
- 目的: 强制输出神经元专业化，每个神经元学习不同的感知模态

#### 2.2.4 输出映射 (`OUTPUT_LABELS`)

**目的**: 将 8 个输出神经元映射到可解释的感知指标

```javascript
const OUTPUT_LABELS = [
  'presence',      // 存在检测
  'motion',        // 运动检测
  'breathing',     // 呼吸率
  'heart_rate',    // 心率
  'phase_var',     // 相位方差
  'persons',       // 人数估计
  'fall',          // 跌倒检测
  'rssi'           // RSSI 趋势
];
```

**注意**: 神经元到标签的映射不是固定的，而是通过观察学习得到。在环境变化时，映射可能重新分配。

#### 2.2.5 输出平滑 (`OutputSmoother`)

**目的**: 减少脉冲发放的随机性，提供稳定的输出

**算法**: EWMA (指数加权移动平均)
```javascript
smoothed[i] = alpha * raw[i] + (1 - alpha) * smoothed[i];
// alpha = 0.3 (默认)
```

#### 2.2.6 Cognitum Seed 转发

**目的**: 将 SNN 学习到的特征向量发送到 Seed 节点进行进一步处理

**协议**:
- Magic: `0x534E` ('SN')
- 格式: 4-byte header + 8 × float32 (输出神经元活动度)
- 目标: 默认 `localhost:5007`

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 主处理循环

```javascript
// scripts/snn-csi-processor.js:302-475
function main() {
  // 1. 初始化 SNN
  const snn = createCSISnn(opts);
  const deltaTracker = new DeltaTracker(INPUT_NEURONS);
  const smoother = new OutputSmoother(OUTPUT_NEURONS, 0.3);
  
  // 2. 创建 UDP 服务器
  const server = dgram.createSocket('udp4');
  
  server.on('message', (msg, rinfo) => {
    // 3. 解析 CSI 帧
    const frame = parseFrame(msg);
    
    // 4. 计算幅度差值
    const deltas = deltaTracker.update(frame.amplitudes);
    
    // 5. 运行 SNN 仿真 (每帧 5 个时间步)
    for (let t = 0; t < SIM_STEPS_PER_FRAME; t++) {
      const inputSpikes = rateEncoding(deltas, 1.0, opts.maxRate);
      frameSpikes += snn.step(inputSpikes);
      // 累加输出
    }
    
    // 6. 平滑输出
    const smoothed = smoother.update(outputAccum);
    
    // 7. 可视化或 JSON 输出
    if (opts.quiet) {
      console.log(JSON.stringify(result));
    } else {
      renderVisualization(smoothed, stats, frameCount, opts);
    }
    
    // 8. 转发到 Seed (可选)
    if (seedSocket) {
      seedSocket.send(vectorBuf, opts.seedPort, opts.seedHost);
    }
  });
}
```

#### 3.1.2 仿真步进流程

每接收一帧 CSI 数据，SNN 运行 5 个仿真时间步（5ms）:

```
For each simulation step (1ms):
  1. Rate Encoding: deltas -> Poisson spike train
  2. LIF Update: update membrane potential for all neurons
  3. Spike Detection: neurons with V > V_thresh fire
  4. STDP Learning: update weights based on spike timing
  5. Lateral Inhibition: suppress non-winning output neurons
  6. Output Accumulation: collect output layer spike counts
```

### 3.2 数据结构

#### 3.2.1 CSI Frame

```javascript
{
  timestamp: number,        // 毫秒级时间戳
  frequency: number,        // WiFi 频率 (MHz)
  rssi: number,             // 接收信号强度 (dBm)
  noiseFloor: number,       // 噪声基底 (dBm)
  numSubcarriers: number,   // 子载波数量 (通常 52-128)
  nodeId: number,           // 发送节点 ID
  seqNum: number,           // 序列号
  amplitudes: Float32Array  // 子载波幅度数组
}
```

#### 3.2.2 SNN 状态 (来自 @ruvector/spiking-neural)

```javascript
// 网络统计信息
{
  layers: [
    {
      neurons: { spike_count: number },
      synapses: { mean: number, min: number, max: number }
    },
    // ...
  ]
}
```

### 3.3 外部依赖

#### 3.3.1 @ruvector/spiking-neural

**解析顺序**:
1. 尝试 npm 包: `require('@ruvector/spiking-neural')`
2. 回退到 vendor: `vendor/ruvector/npm/packages/spiking-neural/src/index.js`
3. 最终回退: `vendor/ruvector/npm/packages/spiking-neural/bin/cli.js`

**提供的 API**:
- `createFeedforwardSNN(layers, params)`: 创建前馈 SNN
- `rateEncoding(values, dt, maxRate)`: 率编码
- `SIMDOps`: SIMD 优化运算
- `version`: 库版本

---

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `@ruvector/spiking-neural` | npm / vendor | SNN 核心库 |

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| CLI 参数解析 | 58-98 | `--port`, `--hidden`, `--learning-rate` 等 |
| ADR-018 帧解析 | 103-145 | 二进制协议解析 |
| DeltaTracker 类 | 181-225 | 幅度差值跟踪与自适应归一化 |
| SNN 创建 | 158-176 | 网络架构与参数配置 |
| 主处理循环 | 302-475 | UDP 接收、SNN 推理、输出 |
| ASCII 可视化 | 248-297 | 实时状态显示 |

### 4.3 输出示例

**JSON 模式** (`--quiet`):
```json
{
  "frame": 1523,
  "timestamp": 1712345678,
  "nodeId": 1,
  "channel": 6,
  "subcarriers": 64,
  "rssi": -45,
  "spikes": 47,
  "output": {
    "presence": 0.823,
    "motion": 0.456,
    "breathing": 0.123,
    "heart_rate": 0.089,
    "phase_var": 0.234,
    "persons": 0.567,
    "fall": 0.012,
    "rssi": 0.345
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 输入依赖

| 来源 | 协议 | 端口 | 格式 |
|------|------|------|------|
| ESP32 CSI 节点 | UDP | 5006 (可配置) | ADR-018 二进制 |
| 录制文件 | 文件系统 | N/A | `.csi.jsonl` (通过外部工具转发) |

### 5.2 输出交互

| 目标 | 协议 | 端口 | 格式 |
|------|------|------|------|
| 控制台 | stdout | N/A | ASCII 可视化 / JSON |
| Cognitum Seed | UDP | 5007 (可配置) | 自定义二进制 (magic: 0x534E) |

### 5.3 上游调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| 用户/CI | 直接执行 | 实时 CSI 感知 |
| SONA Adapter | UDP 接收 | 多模态信号融合 |
| 测试框架 | 子进程 | 集成测试 |

### 5.4 下游依赖

| 依赖 | 用途 |
|------|------|
| `@ruvector/spiking-neural` | SNN 核心功能 |
| Node.js `dgram` | UDP 通信 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 权重漂移 (Weight Drift)

**风险**: STDP 持续学习，在稳定环境中权重可能过度拟合当前 RF 景观

**当前缓解**:
- 权重钳制在 [0.0, 1.0] 范围
- `a_minus = a_plus * 0.6` 的不对称设计

**建议改进**:
```javascript
// 实现权重衰减 (当前代码中已预留位置，第 439-445 行)
setInterval(() => {
  // 每秒钟将所有权重乘以 0.999
  snn.applyWeightDecay(0.999);
}, 1000);
```

#### 6.1.2 输出神经元重分配

**风险**: 环境显著变化时，输出神经元可能重新专业化，导致标签映射失效

**建议改进**:
- 实现映射追踪器，检测重分配事件
- 添加校准模式，通过已知动作建立神经元-标签映射

#### 6.1.3 学习率敏感性

**风险**: `a_plus` 和 `a_minus` 过高导致振荡，过低导致收敛缓慢

**当前默认值**: 0.005

**建议改进**:
- 实现自适应学习率，根据输出稳定性动态调整
- 添加收敛检测，稳定后降低学习率

### 6.2 边界条件

| 边界 | 行为 | 建议 |
|------|------|------|
| 第一帧 | DeltaTracker 返回全零 | 文档化此行为 |
| 空房间 | 脉冲率接近零 | 正常，事件驱动优势 |
| 高运动 | 脉冲率可能饱和 | 考虑动态调整 maxRate |
| 节点切换 | 子载波数量变化 | 当前实现会截断或零填充 |

### 6.3 性能边界

| 指标 | 目标 | 实际 |
|------|------|------|
| 每帧延迟 | <0.1ms | 依赖 @ruvector/spiking-neural |
| 收敛时间 | <30 秒 | 依赖环境复杂度 |
| 内存占用 | <50 KB | ~34 KB |
| 空闲脉冲率 | <10/帧 | 依赖环境稳定性 |

### 6.4 改进建议

#### 6.4.1 短期改进

1. **权重衰减实现**: 完成第 439-445 行的预留代码
2. **配置持久化**: 支持将学习到的权重保存/加载，避免每次重启重新学习
3. **多节点支持**: 当前仅处理单节点数据，扩展以支持多节点融合

#### 6.4.2 中期改进

1. **自适应学习率**: 根据输出方差动态调整 `a_plus`/`a_minus`
2. **神经元映射追踪**: 检测并报告输出神经元重分配事件
3. **与 FC Encoder 的显式融合**: 实现 SONA 适配器，而非仅转发到 Seed

#### 6.4.3 长期改进

1. **ESP32 原生实现**: 将 SNN 推理移植到 ESP32-S3 (WASM 或原生 C)
2. **多频率 SNN**: 扩展输入层以同时处理多频道数据 (ADR-073)
3. **在线评估指标**: 实现无监督的质量评估，量化当前输出的置信度

### 6.5 测试建议

| 测试类型 | 方法 | 通过标准 |
|----------|------|----------|
| 收敛测试 | 在新环境中运行 5 分钟 | 输出稳定性方差 < 0.1 |
| 适应性测试 | 移动家具后观察 | 5 分钟内重新收敛 |
| 空闲测试 | 空房间运行 10 分钟 | 平均脉冲率 < 5/帧 |
| 压力测试 | 多人同时运动 | 输出不崩溃，响应延迟 < 100ms |

---

## 7. 相关文档与参考

- **ADR-074**: Spiking Neural Network for CSI Sensing
- **ADR-018**: ESP32 Dev Implementation (二进制帧格式)
- **ADR-069**: Cognitum Seed CSI Pipeline
- **ADR-073**: Multi-frequency Mesh Scan
- **@ruvector/spiking-neural**: 内部 SNN 库文档
