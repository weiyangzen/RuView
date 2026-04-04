# Gait Analysis / Movement Disorder Detection 研究文档

## 文件信息
- **路径**: `scripts/gait-analyzer.js`
- **大小**: 17,136 bytes
- **类型**: Node.js 分析工具
- **关联 ADR**: ADR-077 (Novel RF Sensing Applications)

---

## 1. 场景与职责

### 1.1 使用场景

`gait-analyzer.js` 是一个基于 CSI (Channel State Information) 数据的步态分析工具，实现 ADR-077 中定义的新型射频感知应用。主要应用场景：

1. **健康监测**: 分析行走节奏、步态规律性、不对称性
2. **运动障碍筛查**: 检测震颤指标（3-8 Hz 范围）
3. **康复评估**: 量化步态改善进度
4. **实时分析**: 通过 UDP 接收实时 CSI 数据流
5. **离线回放**: 分析录制的 CSI 数据文件

**重要声明**: 该工具仅用于信息目的，**不是医疗设备**，不可用于临床诊断。

### 1.2 核心职责

- 从 CSI 数据中提取运动能量和相位方差时间序列
- 使用 FFT 分析频域特征（0.8-2.5 Hz 行走频段）
- 计算步频（Cadence）、规律性（Regularity）、不对称性（Asymmetry）
- 检测震颤频率（3-8 Hz）
- 状态分类：静止/行走/奔跑/不规则移动

---

## 2. 功能点目的

### 2.1 信号处理流程

```
原始 CSI 数据
    ↓
[解析] → IQ 样本提取
    ↓
[运动能量计算] → 幅度变化
    ↓
[相位方差计算] → 子载波间相位差异
    ↓
[5 秒滑动窗口] → 时间序列缓冲
    ↓
[FFT 分析] → 频域特征
    ↓
[指标计算] → 步态参数
```

### 2.2 核心指标定义

| 指标 | 定义 | 健康范围 |
|------|------|----------|
| **Cadence** | 步频，单位 steps/min | 90-120 (正常行走) |
| **Regularity** | 主导频率功率 / 总功率 | >0.1 表示规律性步态 |
| **Stride Regularity** | 自相关峰值 | 接近 1 表示稳定步态 |
| **Asymmetry** | 双节点步频差异比 | <0.3 为正常 |
| **Tremor Score** | 3-8 Hz 频段功率 | <0.3 为正常 |
| **Tremor Freq** | 震颤主导频率 | 4-6 Hz (帕金森典型) |

### 2.3 状态分类规则

```javascript
if (mean_motion < 1.0) → 'stationary'
else if (0.8 ≤ peak_freq ≤ 2.0 && regularity > 0.1) → 'walking'
else if (peak_freq > 2.0 && regularity > 0.1) → 'running'
else → 'moving (irregular)'
```

---

## 3. 具体技术实现

### 3.1 FFT 实现

脚本包含一个完整的 radix-2 DIT (Decimation-In-Time) FFT 实现：

```javascript
function fft(re, im) {
  // 1. 位反转置换 (Bit-reversal permutation)
  for (let i = 1, j = 0; i < n; i++) {
    // 计算位反转索引
  }
  
  // 2. 蝶形运算 (Butterfly operations)
  for (let len = 2; len <= n; len *= 2) {
    const angle = -2 * Math.PI / len;
    const wRe = Math.cos(angle);
    const wIm = Math.sin(angle);  // 旋转因子
    
    for (each butterfly) {
      // 复数乘法: t = w * x[i+j+half]
      // 蝶形: x[i+j] = u + t
      //       x[i+j+half] = u - t
    }
  }
}
```

**特性**:
- 时间复杂度: O(n log n)
- 使用汉宁窗 (Hanning window) 减少频谱泄漏
- 零填充到最近的 2 的幂次

### 3.2 GaitAnalyzer 类架构

```javascript
class GaitAnalyzer {
  // 数据缓冲区（5 秒滑动窗口）
  motionBuffers: Map<nodeId, Array<{timestamp, motion}>>
  phaseVarBuffers: Map<nodeId, Array<{timestamp, phaseVar}>>
  maxAge: 5.0  // 秒
  
  // 核心方法
  pushMotion(nodeId, timestamp, motion)     // 添加运动能量样本
  pushPhaseVar(nodeId, timestamp, phaseVar) // 添加相位方差样本
  analyze(timestamp) → GaitResult           // 执行分析
  _autocorrelation(values) → number         // 计算自相关
  _overallState(perNode) → string           // 确定整体状态
}
```

### 3.3 数据包解析

支持两种输入格式：

**1. JSONL 文件格式** (回放模式)
```json
{"type": "vitals", "timestamp": 1234567890, "node_id": 1, "motion_energy": 2.5}
{"type": "raw_csi", "timestamp": 1234567890, "node_id": 1, "iq_hex": "...", "subcarriers": 64}
```

**2. UDP 二进制格式** (实时模式)
```
[0-3]   uint32: Magic (0xC5110001=CSI, 0xC5110002=Vitals, 0xC5110004=Fused)
[4]     uint8:  Node ID
[6-7]   uint16: Num subcarriers
[20+]   int8[]: I/Q samples (2 bytes per subcarrier)
```

### 3.4 相位方差计算

```javascript
for each subcarrier:
  I = bytes[offset] (signed)
  Q = bytes[offset+1] (signed)
  phase = atan2(Q, I)
  
phaseMean = sum(phase) / count
phaseVar = sum(phase²)/count - phaseMean²
```

---

## 4. 关键代码路径与文件引用

### 4.1 脚本内部结构

```
gait-analyzer.js
├── CLI 参数解析 (lines 28-37)
│   └── --port, --replay, --json, --interval
├── ADR-018 包常量 (lines 44-49)
│   └── CSI_MAGIC, VITALS_MAGIC, FUSED_MAGIC
├── FFT 实现 (lines 54-95)
│   ├── fft()
│   └── nextPow2()
├── GaitAnalyzer 类 (lines 100-296)
│   ├── 构造函数 (缓冲区初始化)
│   ├── pushMotion() / pushPhaseVar()
│   ├── analyze() (核心算法)
│   ├── _autocorrelation()
│   └── _overallState()
├── 数据包解析 (lines 301-373)
│   ├── parseVitalsJsonl()
│   ├── parseCsiJsonl()
│   ├── parseVitalsUdp()
│   └── parseCsiUdp()
├── 显示格式化 (lines 378-399)
├── 回放模式 (lines 404-488)
├── 实时 UDP 模式 (lines 493-525)
└── 入口点 (lines 530-534)
```

### 4.2 依赖的外部文件

| 文件 | 用途 |
|------|------|
| `docs/adr/ADR-077-novel-rf-sensing-applications.md` | 架构设计文档 |
| `docs/adr/ADR-018-csi-packet-format.md` | 数据包格式规范 |
| `data/recordings/*.csi.jsonl` | CSI 录制数据文件 |

### 4.3 输出格式

**控制台输出**:
```
[12:34:56] WALKING
  Cadence:    105.2 steps/min
  Regularity: 0.342
  Asymmetry:  0.05
  Tremor:     0.012 (0.00 Hz)
  Node 1: walking | 105.2 spm | regularity 0.342 | 110 samples @ 22.0 fps
```

**JSON 输出** (`--json`):
```json
{
  "timestamp": 1234567890,
  "cadence": 105.2,
  "regularity": 0.342,
  "asymmetry": 0.05,
  "tremorScore": 0.012,
  "tremorFreqHz": 0.00,
  "perNode": {...},
  "overallState": "walking"
}
```

---

## 5. 依赖与外部交互

### 5.1 Node.js 内置模块

```javascript
const dgram = require('dgram');      // UDP 服务器
const fs = require('fs');            // 文件系统
const readline = require('readline'); // 行读取
const { parseArgs } = require('util'); // 参数解析
```

### 5.2 外部系统交互

| 系统 | 协议 | 端口 | 用途 |
|------|------|------|------|
| ESP32/传感器 | UDP | 5006 (可配置) | 实时数据接收 |
| 文件系统 | - | - | CSI 录制文件读取 |

### 5.3 数据流架构

```
┌─────────────┐     UDP      ┌─────────────────┐
│ ESP32 节点  │ ───────────→ │ gait-analyzer.js│
│ (CSI 数据)  │              │  (实时分析)      │
└─────────────┘              └─────────────────┘
                                    ↓
┌─────────────┐              ┌─────────────────┐
│ .csi.jsonl  │ ───────────→ │ gait-analyzer.js│
│ 录制文件    │   (回放模式)  │  (离线分析)      │
└─────────────┘              └─────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 采样率估计误差 | 频率计算偏差 | 使用足够长的窗口 (5秒) |
| 多径干扰 | 运动能量计算失真 | 多节点数据融合 |
| 非行走运动 | 误判为异常步态 | 状态分类过滤 |
| 数据包丢失 | 时间序列不连续 | 容忍最小样本数检查 |

### 6.2 边界条件

1. **最小样本数**: 运动分析需 ≥5 个样本，震颤分析需 ≥10 个样本
2. **FFT 长度**: 零填充到 ≥32 点
3. **行走频段**: 0.8-2.5 Hz (48-150 steps/min)
4. **震颤频段**: 3-8 Hz (帕金森/特发性震颤典型范围)
5. **窗口时长**: 5 秒滑动窗口

### 6.3 算法限制

1. **FFT 分辨率**: `fs / nfft`，短窗口导致频率分辨率有限
2. **自相关滞后**: 仅检查 `n/4` 到 `n/2` 滞后范围
3. **震颤检测**: 简单的功率阈值，无机器学习分类
4. **不对称性**: 仅支持双节点比较

### 6.4 改进建议

1. **机器学习增强**:
   - 集成轻量级分类器（如随机森林）区分正常/异常步态
   - 添加跌倒检测模式识别

2. **信号处理优化**:
   - 实现自适应滤波器去除环境干扰
   - 添加多普勒频移分析
   - 使用小波变换替代 FFT 提高时频分辨率

3. **多节点融合**:
   - 实现卡尔曼滤波融合多节点数据
   - 添加空间定位功能

4. **实时性能**:
   - 使用 Web Workers 进行后台 FFT 计算
   - 实现流式处理减少延迟

5. **可视化增强**:
   - 添加 Web 界面实时显示频谱图
   - 实现趋势图表显示长期变化

6. **医疗合规**:
   - 添加更详细的免责声明
   - 实现数据加密存储
   - 添加审计日志

### 6.5 测试建议

```bash
# 基本功能测试
node scripts/gait-analyzer.js --replay data/recordings/test.csi.jsonl

# JSON 输出测试
node scripts/gait-analyzer.js --replay data/recordings/test.csi.jsonl --json

# 实时模式测试
node scripts/gait-analyzer.js --port 5006

# 自定义分析间隔
node scripts/gait-analyzer.js --replay test.csi.jsonl --interval 3000
```

---

## 附录: 命令行用法

```bash
# 回放录制文件
node scripts/gait-analyzer.js --replay data/recordings/overnight-1775217646.csi.jsonl

# JSON 输出（用于下游处理）
node scripts/gait-analyzer.js --replay FILE --json

# 实时 UDP 监听
node scripts/gait-analyzer.js --port 5006

# 自定义分析间隔（毫秒）
node scripts/gait-analyzer.js --replay FILE --interval 3000
```
