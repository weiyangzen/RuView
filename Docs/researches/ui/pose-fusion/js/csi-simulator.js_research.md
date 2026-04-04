# csi-simulator.js 研究报告

## 场景与职责

`CsiSimulator` 是 RuView 双模态姿态估计系统的 WiFi CSI (Channel State Information) 数据生成与处理模块。该模块支持双模式运行：演示模式下生成与视频运动相关的合成 CSI 数据，实时模式下通过 WebSocket 连接真实的 ESP32 传感服务器。

核心职责：
- 合成 CSI 数据生成（基于人体运动模型）
- WebSocket 实时数据接收与解析
- CSI 数据缓冲与热图构建
- 3 通道伪图像生成（幅度/相位/时域差分）
- 穿墙跟踪状态管理

## 功能点目的

### 1. 双模式 CSI 数据源
支持演示和实时两种工作模式，确保系统在无硬件环境下仍可运行。

**演示模式 (demo)：**
- 基于人体运动参数生成合成 CSI
- 模拟菲涅尔区身体反射模型
- 包含呼吸调制 (0.2-0.3 Hz) 和运动波动
- 支持穿墙持久化（视频检测不到时 CSI 仍维持）

**实时模式 (live)：**
- WebSocket 连接 ESP32 传感服务器
- 支持 ADR-018 二进制帧格式
- 支持 JSON 文本帧格式
- 自动重连和降级处理

### 2. 人体运动感知模型
通过视频运动检测驱动 CSI 生成，实现双模态数据关联。

**更新参数：**
- `personPresence`: 人体存在置信度
- `personX/Y`: 人体位置（归一化）
- `personMotion`: 运动强度

**穿墙持久化：**
- 视频检测不到后，CSI 维持约 10 秒
- 置信度以 15%/秒 速率衰减
- 模拟 WiFi 穿墙感知能力

### 3. 伪图像生成
将 CSI 时频数据转换为 CNN 可处理的 3 通道图像。

**通道定义：**
- R 通道：幅度 (Amplitude) [0-255]
- G 通道：相位 (Phase) [0-255]
- B 通道：时域差分 (Temporal Diff)

## 具体技术实现

### 关键数据结构

```javascript
// CSI 帧格式
{
  amplitude: Float32Array(52),  // 52 个子载波幅度
  phase: Float32Array(52),      // 52 个子载波相位
  snr: number                   // 信噪比 (dB)
}

// ADR-018 二进制帧头
{
  magic: 0xC5110001,            // 魔数标识
  version: uint16,
  flags: uint16,
  numSubcarriers: uint16,
  timestamp: uint32,
  // 后跟 numSubcarriers × (int16 real, int16 imag)
}

// 热图数据
{
  data: Float32Array,
  width: number,   // 子载波数 (52)
  height: number   // 时间帧数 (≤56)
}

// 内部状态
{
  amplitudeBuffer: Array<Float32Array>,  // 循环缓冲区
  phaseBuffer: Array(Float32Array),
  _noiseState: Float32Array(52),         // 噪声状态（相关噪声）
  _baseAmplitude: Float32Array(52),      // 基础信道响应
  _basePhase: Float32Array(52)
}
```

### 关键流程

**初始化流程：**
1. 设置子载波数 (52，对应 802.11n HT20)
2. 设置时间窗口 (56 帧滑动窗口)
3. 初始化基础信道响应（正弦模型）
4. 初始化噪声状态

**演示帧生成流程 (_generateDemoFrame):**
```
输入: elapsed (秒)
  ↓
基础信道响应 + 相位旋转
  ↓
环境相关噪声（一阶 AR 模型）
  ↓
环境时域漂移（多径衰落）
  ↓
人体反射（若 presence > 0.1）
  ├─ 菲涅尔区模型: exp(-freqOffset²)
  ├─ 运动波动: sin(elapsed × 3.5)
  └─ 呼吸调制: sin(elapsed × 1.5)
  ↓
幅度限制 [0, 1]，相位累加
```

**实时帧解析流程 (_handleLiveFrame):**
```
输入: ArrayBuffer/Blob/String
  ↓
类型检测
  ├─ String → JSON 解析 → _handleJsonFrame
  ├─ Blob → arrayBuffer() → 递归处理
  └─ ArrayBuffer → ADR-018 解析
       ↓
    魔数检查 (0xC5110001)
       ↓
    子载波数读取
       ↓
    I/Q 数据解析
       ↓
    幅度 = √(real² + imag²) / 2048
    相位 = atan2(imag, real)
```

**伪图像生成流程 (buildPseudoImage):**
```
输入: targetSize (56)
  ↓
检查缓冲区长度 (≥2)
  ↓
双重循环遍历像素
  ├─ y → 时间帧索引
  └─ x → 子载波索引
       ↓
    R = amplitude[frame][subcarrier] × 255
    G = phase[frame][subcarrier] 归一化 × 255
    B = |amplitude[frame] - amplitude[frame-1]| × 500
  ↓
返回 Uint8Array(targetSize² × 3)
```

### 核心算法

**菲涅尔区身体反射模型：**
```javascript
// 基于人体位置 x 的频率偏移
freqOffset = (i - subcarriers × px) / (subcarriers × 0.3)
bodyReflection = presence × 0.25 × exp(-freqOffset²)
```

**相关噪声生成（一阶 AR）：**
```javascript
noiseState[i] = 0.95 × noiseState[i] + 0.05 × (random() × 2 - 1) × 0.03
```

**多径衰落模型：**
```javascript
drift = 0.06 × sin(elapsed × 0.7 + i × 0.25)
      + 0.04 × sin(elapsed × 1.3 - i × 0.18)
      + 0.03 × cos(elapsed × 2.1 + i × 0.4)
```

**穿墙置信度衰减：**
```javascript
if (person exits frame) {
  elapsed = (now - lastSeenTime) / 1000
  decayRate = 0.15  // 15% per second
  personPresence = max(0, 1.0 - elapsed × decayRate)
}
```

**SNR 计算：**
```javascript
signalPower = Σ(amplitude²)
noisePower = Σ(noiseState²)
snr = 10 × log10(signalPower / noisePower)
```

## 关键代码路径与文件引用

### 调用关系
**被调用方：**
- `main.js` 主循环每帧调用：
  - `csiSimulator.nextFrame(elapsed)` - 获取下一帧
  - `csiSimulator.buildPseudoImage(56)` - 生成 CNN 输入
  - `csiSimulator.getHeatmapData()` - 获取可视化数据
  - `csiSimulator.updatePersonState(...)` - 更新运动状态

**WebSocket 连接：**
- 默认连接 `ws://localhost:8765/ws/sensing`
- 支持自定义 URL 通过 UI 输入

### 配置参数
```javascript
{
  subcarriers: 52,      // 802.11n HT20 子载波数
  timeWindow: 56,       // 滑动窗口大小
  seed: 7               // 噪声生成种子
}
```

### 版本标识
```javascript
static VERSION = 'v4-drift'  // 用于缓存破坏验证
```

## 依赖与外部交互

### 浏览器 API
- `WebSocket`: 实时数据连接
- `performance.now()`: 高精度时间戳
- `DataView`: 二进制数据解析
- `Math.imul()`: 32 位整数乘法（PRNG）

### 外部协议

**ADR-018 二进制帧格式：**
```
Offset  Size  Description
0       4     Magic (0xC5110001, little-endian)
4       2     Version
6       2     Flags
8       2     NumSubcarriers
10      4     Timestamp
14      6     Reserved
20      N×4   I/Q pairs (int16 real, int16 imag)
```

**JSON 帧格式：**
```json
{
  "type": "sensing_update",
  "nodes": [{
    "amplitude": [...],
    "phase": [...],
    "iq": [...],
    "rssi_dbm": -65
  }],
  "classification": {
    "presence": true,
    "confidence": 0.85
  },
  "features": {
    "mean_rssi": -65
  }
}
```

### 模块间依赖
```
csi-simulator.js
  ↑ used by: main.js
  ↑ provides: csiEmb to fusion-engine.js
  ↑ provides: heatmap to canvas-renderer.js
```

## 风险、边界与改进建议

### 已知风险

1. **WebSocket 连接不稳定**
   - 无自动重连机制，断开后需手动重连
   - 3 秒超时可能过短，弱网环境下易失败
   - 建议实现指数退避重连策略

2. **内存泄漏**
   - 循环缓冲区无限增长（实际有上限 56）
   - WebSocket 消息处理中创建大量临时数组
   - 建议实现对象池复用

3. **数值精度问题**
   - I/Q 数据除以 2048 归一化，可能丢失精度
   - 相位计算使用 `atan2`，边界处可能跳变
   - 建议添加相位解缠绕 (unwrap) 处理

4. **同步问题**
   - 视频和 CSI 数据不同步，融合时可能存在时延差
   - 无时间戳对齐机制
   - 建议添加帧时间戳和同步缓冲

### 边界条件

| 场景 | 行为 |
|------|------|
| WebSocket 连接失败 | 自动降级到演示模式 |
| 缓冲区不足 2 帧 | 返回零填充的伪图像 |
| 魔数不匹配 | 丢弃帧，无错误提示 |
| 子载波数不匹配 | 截断或补零处理 |
| 穿墙超时 (>10s) | 置信度归零，停止跟踪 |
| RSSI 超出范围 | 限制在 [-100, -30] dBm |

### 改进建议

1. **连接稳定性**
   - 实现指数退避自动重连
   - 添加连接状态心跳检测
   - 支持多个传感节点负载均衡

2. **数据质量**
   - 实现卡尔曼滤波平滑 CSI 数据
   - 添加异常值检测和剔除
   - 实现相位解缠绕算法

3. **性能优化**
   - 使用 Web Worker 处理 CSI 数据
   - 实现 SIMD 优化的数组运算
   - 使用 Transferable Objects 避免拷贝

4. **功能扩展**
   - 支持 802.11ac/ax 更多子载波
   - 添加多天线 MIMO 支持
   - 实现 CSI 数据录制和回放

5. **可观测性**
   - 添加 CSI 质量指标监控
   - 实现频谱分析可视化
   - 添加数据丢包率统计
