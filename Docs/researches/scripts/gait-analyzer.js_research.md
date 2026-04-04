# Gait Analyzer (步态分析器) 研究文档

## 场景与职责

`gait-analyzer.js` 是 ADR-077 (Novel RF Sensing Applications) 的第四项应用实现，用于从 WiFi CSI 数据中提取步态特征，包括行走节奏、步幅规律性、不对称性和震颤指标。该工具适用于医疗健康监测和运动障碍筛查。

**核心职责：**
1. 从 CSI 运动能量和相位方差时间序列中提取步态特征
2. 检测行走节奏 (Cadence) 和步态规律性
3. 识别双节点间的不对称步态
4. 检测震颤频率（用于帕金森等运动障碍筛查）
5. 提供实时 UDP 监听和离线 JSONL 回放两种模式

**适用场景：**
- 老年人跌倒风险评估
- 帕金森病早期筛查（震颤检测）
- 康复训练效果评估
- 运动科学研究

**重要声明**：脚本包含医疗免责声明，明确说明这不是医疗设备，不能用于临床诊断。

---

## 功能点目的

### 1. 步态特征提取

| 特征 | 算法 | 输出 |
|------|------|------|
| **Cadence (步频)** | FFT 峰值检测 (0.8-2.5 Hz) | 步/分钟 |
| **Stride Regularity (步幅规律性)** | 自相关分析 | 0-1 分数 |
| **Asymmetry (不对称性)** | 双节点频率比较 | 0-1 指数 |
| **Tremor Score (震颤分数)** | 高频 FFT (3-8 Hz) | 0-1 归一化 |

### 2. 状态分类

基于运动能量和频率特征，将状态分类为：

```javascript
if (mean_motion < 1.0) state = 'stationary';
else if (peakFreq >= 0.8 && peakFreq <= 2.0 && regularity > 0.1) state = 'walking';
else if (peakFreq > 2.0 && regularity > 0.1) state = 'running';
else state = 'moving (irregular)';
```

### 3. 健康指标标记

当检测到以下情况时输出警告标记：
- `HIGH ASYMMETRY`: 不对称指数 > 0.3
- `TREMOR DETECTED`: 震颤分数 > 0.3
- `SLOW CADENCE`: 步频 < 50 步/分钟

---

## 具体技术实现

### FFT 实现

脚本包含完整的 radix-2 DIT FFT 实现，无需外部依赖：

```javascript
function fft(re, im) {
  // 位反转重排
  for (let i = 1, j = 0; i < n; i++) {
    // 位反转逻辑...
  }
  
  // Cooley-Tukey 蝶形运算
  for (let len = 2; len <= n; len *= 2) {
    const angle = -2 * Math.PI / len;
    const wRe = Math.cos(angle);
    const wIm = Math.sin(angle);
    // 蝶形运算...
  }
}
```

**FFT 参数：**
- 窗口大小：下一个 2 的幂（最少 32 点）
- 窗函数：Hann 窗（减少频谱泄漏）
- 采样率：从时间戳动态计算

### 步态分析算法

```
GaitAnalyzer.analyze(timestamp)
├── 对每个节点的运动能量缓冲区
│   ├── 计算采样率: fs = samples / duration
│   ├── 应用 Hann 窗
│   ├── FFT 变换
│   ├── 在 0.8-2.5 Hz 范围找峰值 → cadence
│   ├── 计算规律性: peak_power / total_power
│   └── 自相关分析 → stride_regularity
├── 跨节点不对称性计算
│   └── asymmetry = |f1 - f2| / mean(f1, f2)
└── 相位方差震颤检测
    ├── 对相位方差信号 FFT
    ├── 在 3-8 Hz 范围找峰值
    └── 归一化震颤分数
```

### 数据包解析

支持两种输入格式：

| 格式 | Magic | 内容 |
|------|-------|------|
| Vitals UDP | 0xC5110002 | motion_energy, breathing_rate |
| CSI UDP | 0xC5110001 | I/Q 数据，用于相位方差计算 |
| JSONL | - | 离线回放格式 |

**CSI 相位方差计算：**
```javascript
for (let sc = 0; sc < nSc; sc++) {
  const I = bytes[offset];      // 有符号 8-bit
  const Q = bytes[offset + 1];
  const phase = Math.atan2(Q, I);
  phaseSum += phase;
  phaseSqSum += phase * phase;
}
const phaseVar = (phaseSqSum / count) - (phaseMean ** 2);
```

---

## 关键代码路径与文件引用

### 核心类与方法

| 类/函数 | 行号 | 职责 |
|---------|------|------|
| `GaitAnalyzer` | 100-296 | 主分析引擎 |
| `pushMotion()` | 109-115 | 添加运动能量样本 |
| `pushPhaseVar()` | 117-123 | 添加相位方差样本 |
| `analyze()` | 125-261 | 执行完整分析 |
| `_autocorrelation()` | 263-287 | 步幅规律性计算 |
| `fft()` | 54-89 | 快速傅里叶变换 |
| `parseCsiUdp()` | 349-373 | UDP CSI 包解析 |
| `parseVitalsUdp()` | 338-347 | UDP Vitals 包解析 |

### 依赖文件

| 文件 | 路径 | 关系 |
|------|------|------|
| ADR-077 | `docs/adr/ADR-077-novel-rf-sensing-applications.md` | 算法规范 |
| 示例数据 | `data/recordings/overnight-*.csi.jsonl` | 测试数据 |

### 相关脚本

| 脚本 | 功能 |
|------|------|
| `sleep-monitor.js` | 睡眠质量监测（同 ADR-077） |
| `apnea-detector.js` | 呼吸暂停检测（同 ADR-077） |
| `stress-monitor.js` | 压力检测（同 ADR-077） |
| `material-detector.js` | 材料变化检测（同 ADR-077） |
| `room-fingerprint.js` | 房间状态指纹（同 ADR-077） |

---

## 依赖与外部交互

### Node.js 内置模块

| 模块 | 用途 |
|------|------|
| `dgram` | UDP 套接字监听 |
| `fs` | 文件系统操作 |
| `readline` | JSONL 逐行读取 |
| `util.parseArgs` | 命令行参数解析 |

### 外部系统交互

```
┌─────────────────┐     UDP 5006    ┌─────────────────┐
│  gait-analyzer  │ <────────────── │   ESP32-S3      │
│   (Node.js)     │   Vitals/CSI    │  CSI Sensor     │
└─────────────────┘                 └─────────────────┘
        │
        │ --replay FILE
        ▼
┌─────────────────┐
│  .csi.jsonl     │
│  Recording      │
└─────────────────┘
```

### 输入数据格式

**Vitals JSONL 记录：**
```json
{
  "type": "vitals",
  "timestamp": 1775217646.123,
  "node_id": 1,
  "motion_energy": 2.5,
  "breathing_rate": 15.2
}
```

**CSI JSONL 记录：**
```json
{
  "type": "raw_csi",
  "timestamp": 1775217646.123,
  "node_id": 1,
  "iq_hex": "c511000101...",
  "subcarriers": 64
}
```

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 低采样率 | 频率分辨率不足 | 使用 5 秒窗口保证 ≥100 样本 |
| 多径干扰 | 虚假频率峰值 | 结合运动能量验证 |
| 节点位置变化 | 不对称性误报 | 固定节点位置 |
| 非步态运动 | 误判为行走 | 规律性阈值过滤 |

### 边界条件

1. **最低样本数**：需要至少 5 个运动能量样本才能分析
2. **FFT 长度**：自动扩展到下一个 2 的幂，最少 32 点
3. **震颤检测**：需要至少 10 个相位方差样本
4. **双节点不对称**：仅在 2+ 节点数据可用时计算

### 算法局限性

1. **频率分辨率**：Δf = fs/N，对于 22fps、32 点 FFT，Δf ≈ 0.7 Hz
2. **震颤频段**：3-8 Hz 可能包含其他生理信号（如心率）
3. **静态阈值**：0.8-2.5 Hz 行走频段可能不适用于所有人群

### 改进建议

1. **算法增强**
   - 实现自适应频段检测（根据个体调整）
   - 添加步态周期分割（ heel-strike 检测）
   - 引入机器学习分类器提高准确性

2. **功能扩展**
   - 支持更多节点（3+）的步态分析
   - 添加步长估计（结合 CSI 相位）
   - 实现多步态模式识别（正常、跛行、拖拽）

3. **输出改进**
   - 生成可视化图表（时频图、步态周期图）
   - 导出为医学标准格式（如 EDF）
   - 添加历史趋势分析

4. **性能优化**
   - 使用 Web Workers 进行 FFT 计算
   - 实现滑动窗口增量更新
   - 添加 WebSocket 实时推送

5. **临床验证**
   - 与金标准步态分析系统对比
   - 建立正常人群基线数据库
   - 进行临床试验验证敏感性/特异性
