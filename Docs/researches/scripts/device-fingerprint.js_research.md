# 研究文档: device-fingerprint.js

## 场景与职责

`device-fingerprint.js` 是 ADR-078（多频网格感知应用）中"设备指纹"功能的实现。它通过分析 WiFi 信号中的子载波模式，识别房间内的电子设备（路由器、打印机、微波炉等）并检测它们的活动状态。该脚本利用多频扫描（ADR-073）提供的跨信道数据，实现单信道感知无法完成的设备识别。

### 核心职责
1. **设备指纹学习**: 在训练阶段学习已知设备的 CSI 特征签名
2. **实时活动检测**: 将当前 CSI 模式与存储的指纹匹配，识别活跃设备
3. **多信道分析**: 利用 6 个 WiFi 信道（1, 3, 5, 6, 9, 11）的频率多样性
4. **可视化报告**: 实时显示设备活动状态和转换历史
5. **指纹持久化**: 支持保存和加载训练好的指纹

### 应用场景
- **设备监控**: 检测打印机、微波炉等设备何时被使用
- **入侵检测**: 识别未授权的新设备
- **能耗分析**: 跟踪设备使用模式
- **智能家居**: 基于设备活动触发自动化规则

## 功能点目的

### 1. 设备指纹原理
每个电子设备都有独特的 RF 特征：

| 设备类型 | 特征来源 | CSI 影响 |
|---------|---------|---------|
| WiFi AP | 发射功率、相位噪声、时钟漂移 | 特定信道的稳定模式 |
| 打印机 | 电机 EMI | 打印时子载波 20-40 的调制 |
| 微波炉 | 2.45 GHz 磁控管 | 信道 8-11 的宽带干扰 |
| 蓝牙设备 | 跳频 | 跨信道的瞬态尖峰 |

### 2. 学习阶段
- 记录每个设备在其工作信道上的 CSI 基线
- 计算每子载波的均值和方差
- 建立方差特征（设备活动时方差增加）

### 3. 检测阶段
- 将当前 CSI 与所有设备指纹比较
- 使用高斯相似度评分（1.0 = 完美匹配）
- 根据阈值判断活动状态：ACTIVE (>0.7)、CHANGED (0.4-0.7)、IDLE (<0.4)

### 4. 多频优势
- 不同设备影响不同信道
- 多频扫描捕获全频段 2412-2462 MHz
- 跨信道验证减少误报

## 具体技术实现

### 关键数据结构

```javascript
// 设备指纹类
class DeviceFingerprint {
  device: {
    id: string,        // 设备标识符
    ssid: string,      // WiFi 名称
    channel: number,   // 工作信道
    type: string       // 设备类型
  }
  
  // 训练得到的签名
  baselineMean: Float64Array   // 每子载波均值
  baselineStd: Float64Array    // 每子载波标准差
  varianceProfile: Float64Array // 特征方差模式
  nSub: number                  // 子载波数量
  trainCount: number            // 训练帧数
  
  // 运行时状态
  activity: string     // 当前活动状态
  lastScore: number    // 最新相似度分数
  lastSeen: number     // 最后检测时间
  activityHistory: []   // 状态转换历史
}

// 指纹管理器
class FingerprintManager {
  learnDuration: number           // 学习时长（秒）
  fingerprints: Map<id, DeviceFingerprint>
  learning: boolean               // 是否在学习阶段
  startTime: number               // 开始时间
  totalFrames: number             // 处理帧总数
}
```

### 训练流程（Welford 算法）

```javascript
DeviceFingerprint.train(amplitudes) {
  const n = amplitudes.length
  
  // 初始化累加器
  if (!this._sum) {
    this.nSub = n
    this._sum = new Float64Array(n)
    this._sumSq = new Float64Array(n)
  }
  
  // 累加和与平方和
  this.trainCount++
  for (let i = 0; i < n; i++) {
    this._sum[i] += amplitudes[i]
    this._sumSq[i] += amplitudes[i] * amplitudes[i]
  }
  
  // 保留最近 10 帧用于方差特征
  this._frameAmps.push(new Float64Array(amplitudes))
  if (this._frameAmps.length > 10) {
    this._frameAmps.shift()
  }
}

DeviceFingerprint.finalizeTrain() {
  if (this.trainCount < 3) return false
  
  // 计算均值和标准差
  this.baselineMean = new Float64Array(this.nSub)
  this.baselineStd = new Float64Array(this.nSub)
  
  for (let i = 0; i < this.nSub; i++) {
    this.baselineMean[i] = this._sum[i] / this.trainCount
    const variance = (this._sumSq[i] / this.trainCount) - 
                     (this.baselineMean[i] ** 2)
    this.baselineStd[i] = Math.sqrt(Math.max(0, variance))
    
    // 防止除零
    if (this.baselineStd[i] < 0.1) this.baselineStd[i] = 0.1
  }
  
  // 计算方差特征
  if (this._frameAmps.length >= 3) {
    this.varianceProfile = new Float64Array(this.nSub)
    for (let i = 0; i < this.nSub; i++) {
      let sum = 0, sumSq = 0
      for (const frame of this._frameAmps) {
        sum += frame[i]
        sumSq += frame[i] * frame[i]
      }
      const n = this._frameAmps.length
      const mean = sum / n
      this.varianceProfile[i] = (sumSq / n) - (mean * mean)
    }
  }
  
  return true
}
```

### 相似度评分

```javascript
DeviceFingerprint.score(amplitudes) {
  if (!this.baselineMean) return 0
  
  const n = Math.min(amplitudes.length, this.nSub)
  let matchScore = 0
  let count = 0
  
  for (let i = 0; i < n; i++) {
    // 归一化差异
    const diff = Math.abs(amplitudes[i] - this.baselineMean[i])
    const normalizedDiff = diff / this.baselineStd[i]
    
    // 高斯评分：在 1 std 内得 1.0，超出后递减
    const subScore = Math.exp(-0.5 * normalizedDiff * normalizedDiff)
    matchScore += subScore
    count++
  }
  
  return count > 0 ? matchScore / count : 0
}
```

### 活动检测

```javascript
DeviceFingerprint.detectActivity(amplitudes, timestamp) {
  const similarity = this.score(amplitudes)
  this.lastScore = similarity
  this.lastSeen = timestamp
  
  const prevActivity = this.activity
  
  // 阈值判断
  if (similarity > 0.7) {
    this.activity = ACTIVITY.ACTIVE
  } else if (similarity > 0.4) {
    this.activity = ACTIVITY.CHANGED
  } else {
    this.activity = ACTIVITY.IDLE
  }
  
  // 记录状态转换
  if (prevActivity !== this.activity && 
      prevActivity !== ACTIVITY.UNKNOWN) {
    this.activityHistory.push({
      timestamp,
      from: prevActivity,
      to: this.activity,
      score: similarity.toFixed(3)
    })
    if (this.activityHistory.length > this.maxHistory) {
      this.activityHistory.shift()
    }
  }
  
  return {
    id: this.id,
    ssid: this.device.ssid,
    type: this.device.type,
    channel: this.channel,
    activity: this.activity,
    similarity: similarity.toFixed(3),
    changed: prevActivity !== this.activity && 
             prevActivity !== ACTIVITY.UNKNOWN
  }
}
```

### 信道分配（回放模式）

```javascript
// 已知设备列表及其工作信道
const KNOWN_DEVICES = [
  { id: 'ruv-net', ssid: 'ruv.net', channel: 5, type: 'router' },
  { id: 'hp-printer', ssid: 'DIRECT-fa-HP M255 LaserJet', 
    channel: 5, type: 'printer' },
  { id: 'cogeco-21b20', ssid: 'COGECO-21B20', 
    channel: 11, type: 'router' },
  // ...
]

// 回放模式下的信道分配（模拟多频扫描）
const NODE1_CHANNELS = [1, 6, 11]
const NODE2_CHANNELS = [3, 5, 9]
const nodeChannelIdx = { 1: 0, 2: 0 }

function assignChannel(nodeId) {
  const channels = nodeId === 1 ? NODE1_CHANNELS : NODE2_CHANNELS
  const ch = channels[nodeChannelIdx[nodeId] % channels.length]
  nodeChannelIdx[nodeId]++
  return ch
}
```

## 关键代码路径与文件引用

### 本文件关键函数

| 函数/类 | 行号 | 职责 |
|---------|------|------|
| `DeviceFingerprint` | 93-265 | 单个设备的指纹学习和检测 |
| `train()` | 122-139 | 训练阶段数据累积 |
| `finalizeTrain()` | 142-176 | 完成训练，计算统计特征 |
| `score()` | 182-201 | 计算 CSI 与指纹的相似度 |
| `detectActivity()` | 207-242 | 检测设备活动状态变化 |
| `FingerprintManager` | 270-371 | 管理所有设备指纹 |
| `ingestFrame()` | 284-319 | 处理每帧 CSI 数据 |
| `getSummary()` | 322-343 | 生成状态摘要 |
| `parseCSIFrame()` | 393-417 | 解析 ADR-018 二进制包 |
| `renderDeviceTable()` | 430-470 | 设备活动表格渲染 |
| `startLive()` | 559-604 | UDP 实时模式 |
| `startReplay()` | 609-706 | 录制文件回放模式 |

### 活动状态定义

```javascript
const ACTIVITY = {
  UNKNOWN: 'unknown',   // 初始状态
  ACTIVE: 'active',     // 相似度 > 0.7
  IDLE: 'idle',         // 相似度 < 0.4
  CHANGED: 'changed'    // 0.4 <= 相似度 <= 0.7
}
```

### 相关 ADR

- **ADR-078**: `docs/adr/ADR-078-multifreq-mesh-applications.md` - 本脚本的理论基础
- **ADR-073**: `docs/adr/ADR-073-multifrequency-mesh-scan.md` - 多频扫描架构
- **ADR-018**: `docs/adr/ADR-018-esp32-dev-implementation.md` - 数据包格式

### 相关脚本

- `scripts/rf-tomography.js` - RF 断层成像
- `scripts/passive-radar.js` - 被动双基地雷达
- `scripts/material-classifier.js` - 材料分类
- `scripts/through-wall-detector.js` - 穿墙检测

## 依赖与外部交互

### Node.js 内置模块
```javascript
const dgram = require('dgram')       // UDP socket
const fs = require('fs')             // 文件系统
const readline = require('readline') // JSONL 读取
const { parseArgs } = require('util') // CLI 解析
```

### 外部依赖
- **无外部 npm 依赖** - 纯 Node.js 标准库实现

### 系统交互

```
模式 1: 实时 UDP
┌─────────────┐     UDP Port 5006     ┌──────────────────────┐
│ ESP32 Node  │ ─────────────────────> │ device-fingerprint   │
│ (CSI data)  │   ADR-018 binary       │       .js            │
│ Multi-freq  │   (channels 1,3,5,6,   │                      │
│   hopping)  │    9,11)               │  ┌─────────────────┐ │
└─────────────┘                        │  │ Fingerprint     │ │
                                       │  │ Learning/Detect │ │
                                       │  └─────────────────┘ │
                                       └──────────┬───────────┘
                                                  │
                                                  v
                                        ┌─────────────────┐
                                        │ Terminal Output │
                                        │ (Device Table)  │
                                        └─────────────────┘

模式 2: 录制回放
┌─────────────────┐                    ┌──────────────────────┐
│ *.csi.jsonl     │ ─────────────────> │ device-fingerprint   │
│ (recorded CSI)  │                    │       .js            │
└─────────────────┘                    └──────────────────────┘
```

### CLI 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--port` | 5006 | UDP 端口 |
| `--duration` | - | 运行时长（秒），默认无限 |
| `--replay` | - | 回放文件路径 |
| `--interval` | 5000 | 显示更新间隔（毫秒） |
| `--learn` | 20 | 学习阶段时长（秒） |
| `--json` | false | JSON 输出格式 |
| `--save-fingerprints` | - | 保存指纹到文件 |
| `--load-fingerprints` | - | 从文件加载指纹 |

## 风险、边界与改进建议

### 已知风险

1. **硬编码设备列表**
   - `KNOWN_DEVICES` 是硬编码的（第 71-80 行）
   - 不包含用户环境中的所有设备
   - 缓解: 从 WiFi 扫描动态构建列表

2. **信道分配模拟**
   - 回放模式下信道是轮询分配的
   - 可能与实际信道不一致
   - 缓解: 使用录制文件中的信道字段

3. **相似度阈值固定**
   - 0.7/0.4 的阈值是经验值
   - 不同环境可能需要调整
   - 缓解: 添加自适应阈值校准

4. **单节点限制**
   - 当前主要处理单节点数据
   - 未充分利用多节点空间多样性
   - 缓解: 添加跨节点指纹融合

5. **无设备发现**
   - 只能识别预定义列表中的设备
   - 无法检测未知设备
   - 缓解: 添加异常检测模式

### 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 最小训练帧 | 3 帧 | finalizeTrain 要求 |
| 方差窗口 | 10 帧 | _frameAmps 大小限制 |
| 历史记录 | 30 条 | activityHistory 上限 |
| 已知设备 | 8 个 | KNOWN_DEVICES 长度 |
| 信道数 | 6 个 | 多频扫描配置 |

### 改进建议

1. **动态设备发现**
   ```javascript
   // 集成 WiFi 扫描
   const wifiScan = require('./wifi-scan')
   const networks = await wifiScan.scan()
   const devices = networks.map(n => ({
     id: n.bssid,
     ssid: n.ssid,
     channel: n.channel,
     type: classifyDevice(n)
   }))
   ```

2. **自适应阈值**
   ```javascript
   // 基于训练数据分布自动设置阈值
   const scores = trainingData.map(d => score(d))
   const mean = avg(scores)
   const std = std(scores)
   ACTIVE_THRESHOLD = mean + 0.5 * std
   IDLE_THRESHOLD = mean - 0.5 * std
   ```

3. **跨节点融合**
   ```javascript
   // 多节点指纹投票
   function fusedScore(nodeScores) {
     // 加权平均或取最大
     return Math.max(...nodeScores) * 0.7 + 
            avg(nodeScores) * 0.3
   }
   ```

4. **异常检测**
   ```javascript
   // 检测未知设备
   function detectAnomaly(amplitudes) {
     const maxScore = Math.max(...fingerprints.map(f => f.score(amplitudes)))
     if (maxScore < 0.2) {
       return 'Unknown device detected'
     }
   }
   ```

5. **时间序列模型**
   ```javascript
   // 使用 HMM 或 RNN 建模设备状态转换
   // 提高状态转换的平滑性
   class DeviceStateHMM {
     transitionMatrix: [[0.9, 0.1], [0.2, 0.8]]  // IDLE->ACTIVE, etc.
     emitProb: (state, observation) => probability
   }
   ```

6. **Web 仪表板**
   ```javascript
   // 添加 HTTP 服务器
   const http = require('http')
   // 实时设备状态页面
   // 历史活动图表
   ```

7. **指纹版本控制**
   ```javascript
   // 支持指纹增量更新
   // 版本哈希验证
   exportFingerprint() {
     return {
       ...data,
       version: '1.0',
       hash: sha256(data)
     }
   }
   ```

### 测试建议

```bash
# 实时模式测试
node scripts/device-fingerprint.js --port 5006 --duration 120

# 回放模式测试
node scripts/device-fingerprint.js \
  --replay data/recordings/overnight-1775217646.csi.jsonl \
  --learn 30

# 保存和加载指纹
node scripts/device-fingerprint.js --duration 60 \
  --save-fingerprints fingerprints.json

node scripts/device-fingerprint.js \
  --load-fingerprints fingerprints.json \
  --json
```

### 算法验证

```javascript
// 测试相似度计算
function testScore() {
  const fp = new DeviceFingerprint(KNOWN_DEVICES[0])
  
  // 训练数据
  for (let i = 0; i < 10; i++) {
    fp.train(new Float64Array(64).fill(10 + Math.random()))
  }
  fp.finalizeTrain()
  
  // 测试：与训练数据相似的数据应得高分
  const similarData = new Float64Array(64).fill(10.5)
  const score1 = fp.score(similarData)
  assert(score1 > 0.8)
  
  // 测试：差异大的数据应得低分
  const differentData = new Float64Array(64).fill(100)
  const score2 = fp.score(differentData)
  assert(score2 < 0.5)
}
```

---

**研究日期**: 2026-04-05  
**文件版本**: 基于仓库 HEAD  
**相关 ADR**: ADR-078, ADR-073, ADR-018  
**物理原理**: 设备 EMI、频率选择性衰落、子载波相关性
