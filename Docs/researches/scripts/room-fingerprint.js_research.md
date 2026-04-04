# room-fingerprint.js 深度研究文档

## 文件基本信息

| 属性 | 值 |
|------|-----|
| **文件路径** | `scripts/room-fingerprint.js` |
| **文件大小** | 15,983 bytes |
| **语言** | Node.js (JavaScript) |
| **依赖ADR** | ADR-077 (新型RF感知应用) |
| **相关脚本** | `sleep-monitor.js`, `stress-monitor.js`, `gait-analyzer.js` |

---

## 一、场景与职责

### 1.1 核心场景

`room-fingerprint.js` 实现了 **房间环境指纹识别** 系统，通过聚类分析 CSI 特征向量来识别不同的房间状态（空房间、工作、休息、睡眠等），并跟踪状态转换和检测异常。

**核心能力**：
1. **状态识别** - 自动发现房间的不同使用状态
2. **转换跟踪** - 记录状态之间的转换模式
3. **异常检测** - 识别与历史模式不符的异常状态
4. **时间分析** - 生成每日/每周活动模式

### 1.2 应用场景

| 场景 | 典型状态序列 | 应用价值 |
|------|-------------|---------|
| 家庭监控 | empty → working → resting → sleeping | 自动化家居控制 |
| 办公室 | empty → meeting → working → empty | 空间利用率分析 |
| 老人看护 | sleeping → awake → bathroom → awake | 异常行为检测 |
| 安全监控 | empty → intrusion → empty | 入侵检测 |

### 1.3 与项目整体的关系

```
┌─────────────────────────────────────────────────────────────┐
│                    CSI 特征数据流                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Feature包   │  │ Vitals包    │  │ 8维特征向量         │  │
│  │ 0xC5110003  │  │ 0xC5110002  │  │ [presence, motion,  │  │
│  │ 1Hz         │  │ 1Hz         │  │  breathing, hr,     │  │
│  └──────┬──────┘  └──────┬──────┘  │  phase_var, persons,│  │
│         │                │         │  fall, rssi]        │  │
│         └────────────────┘         └─────────────────────┘  │
│                      │                                       │
│                      ▼                                       │
│         ┌─────────────────────┐                              │
│         │   特征提取与合并     │                              │
│         │  - 选择最新节点特征  │                              │
│         │  - 截断/填充到8维    │                              │
│         └──────────┬──────────┘                              │
│                    │                                         │
│                    ▼                                         │
│  ┌───────────────────────────────────────────────────────┐  │
│  │           room-fingerprint.js (本脚本)                 │  │
│  │                                                       │  │
│  │  ┌─────────────────┐    ┌─────────────────────────┐  │  │
│  │  │ OnlineKMeans    │    │ RoomFingerprinter       │  │  │
│  │  │ - 在线聚类       │    │ - 状态跟踪              │  │  │
│  │  │ - EMA更新        │    │ - 转换矩阵              │  │  │
│  │  │ - 动态创建簇     │    │ - 异常评分              │  │  │
│  │  └─────────────────┘    └─────────────────────────┘  │  │
│  │                                                       │  │
│  └───────────────────────────────────────────────────────┘  │
│                              │                               │
│                              ▼                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  输出                                                  │  │
│  │  - 当前状态 (Cluster ID + 标签)                        │  │
│  │  - 状态时间线 (ASCII)                                  │  │
│  │  - 转换矩阵                                            │  │
│  │  - 异常评分                                            │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能清单

| 功能编号 | 功能名称 | 目的 | 算法 |
|---------|---------|------|------|
| F1 | 在线 K-Means | 实时聚类特征向量 | EMA 更新 |
| F2 | 动态簇创建 | 自动发现新状态 | 距离阈值 |
| F3 | 状态标记 | 为簇分配语义标签 | 运动能量排序 |
| F4 | 转换跟踪 | 记录状态转换历史 | 转移矩阵 |
| F5 | 异常检测 | 识别罕见状态 | 近期频率分析 |
| F6 | 时间线可视化 | 显示状态演变 | Unicode 字符 |
| F7 | 重放分析 | 离线分析录制数据 | JSONL 解析 |
| F8 | JSON 输出 | 程序化接口 | 结构化数据 |

### 2.2 核心算法目的

#### 2.2.1 在线 K-Means

**目的**：实时聚类流式特征向量，无需存储所有历史数据

**算法特点**：
- 增量更新：每个新点立即更新最近的质心
- EMA (指数移动平均)：`center = center * (1-α) + point * α`
- 动态扩展：距离超过阈值时创建新簇

```javascript
assign(features) {
  // 找到最近的质心
  let bestDist = Infinity;
  let bestIdx = 0;
  for (let i = 0; i < this.centroids.length; i++) {
    const d = this._distance(features, this.centroids[i].center);
    if (d < bestDist) { bestDist = d; bestIdx = i; }
  }
  
  // 距离太远且未达到最大簇数：创建新簇
  if (bestDist > this.threshold && this.centroids.length < this.maxK) {
    // 创建新簇...
  }
  
  // 更新质心
  for (let i = 0; i < this.dim; i++) {
    c.center[i] = c.center[i] * (1 - this.alpha) + features[i] * this.alpha;
  }
}
```

#### 2.2.2 状态标签分配

**目的**：为聚类结果赋予语义含义

```javascript
labelClusters(clusterMotion) {
  // 按平均运动能量排序
  const sorted = Object.entries(clusterMotion).sort((a, b) => a[1] - b[1]);
  
  const labels = ['sleeping/empty', 'resting', 'working', 'active', 'highly active'];
  for (let i = 0; i < sorted.length; i++) {
    const clusterId = parseInt(sorted[i][0], 10);
    this.centroids[clusterId].label = labels[Math.min(i, labels.length - 1)];
  }
}
```

**原理**：
- 运动能量最低 = 睡眠/空房间
- 运动能量最高 = 高度活跃

#### 2.2.3 异常评分

**目的**：检测与历史模式不符的状态

```javascript
anomalyScore() {
  // 异常 = 当前状态在特定时段很少出现
  if (this.stateHistory.length < 10) return 0;
  
  const currentCluster = this.currentState;
  // 统计最近 20 个窗口中当前状态的出现次数
  const recentCount = this.stateHistory.slice(-20)
    .filter(e => e.clusterId === currentCluster).length;
  
  // 出现次数越少，异常分数越高
  return 1 - (recentCount / 20);
}
```

---

## 三、具体技术实现

### 3.1 OnlineKMeans 类

```javascript
class OnlineKMeans {
  constructor(maxK, featureDim, newClusterThreshold) {
    this.maxK = maxK;                    // 最大簇数 (默认 5)
    this.dim = featureDim;               // 特征维度 (8)
    this.threshold = newClusterThreshold; // 新簇阈值 (默认 2.0)
    
    this.centroids = [];                 // 质心数组
    this.alpha = 0.01;                   // EMA 更新率
  }
  
  _distance(a, b) {
    // 欧几里得距离
    let sum = 0;
    for (let i = 0; i < len; i++) {
      sum += (a[i] - b[i]) ** 2;
    }
    return Math.sqrt(sum);
  }
}
```

### 3.2 RoomFingerprinter 类

```javascript
class RoomFingerprinter {
  constructor(maxK, featureDim, newClusterThreshold) {
    this.kmeans = new OnlineKMeans(maxK, featureDim, newClusterThreshold);
    this.featureDim = featureDim;
    
    // 状态跟踪
    this.currentState = null;
    this.stateHistory = [];     // { timestamp, clusterId, label, distance }
    this.transitions = {};      // "from->to" -> count
    
    // Vitals 关联
    this.clusterMotionSum = {};   // clusterId -> sum
    this.clusterMotionCount = {}; // clusterId -> count
    
    // 最新数据缓冲
    this.latestFeatures = new Map(); // nodeId -> { timestamp, features }
    this.latestVitals = new Map();   // nodeId -> { timestamp, motion, presence }
  }
}
```

### 3.3 分析流程

```javascript
analyze(timestamp) {
  // 1. 获取最新特征向量
  let bestFeature = null;
  let bestTs = 0;
  for (const [, entry] of this.latestFeatures) {
    if (entry.timestamp > bestTs) {
      bestTs = entry.timestamp;
      bestFeature = entry.features;
    }
  }
  
  // 2. 标准化特征维度
  const features = new Float64Array(this.featureDim);
  for (let i = 0; i < this.featureDim && i < bestFeature.length; i++) {
    features[i] = bestFeature[i];
  }
  
  // 3. 分配到簇
  const { clusterId, distance } = this.kmeans.assign(features);
  
  // 4. 更新运动统计
  let avgMotion = 0;
  for (const [, v] of this.latestVitals) { avgMotion += v.motion; }
  avgMotion /= motionCount;
  
  this.clusterMotionSum[clusterId] = (this.clusterMotionSum[clusterId] || 0) + avgMotion;
  this.clusterMotionCount[clusterId] = (this.clusterMotionCount[clusterId] || 0) + 1;
  
  // 5. 更新标签
  const clusterMotion = {};
  for (const id of Object.keys(this.clusterMotionCount)) {
    clusterMotion[id] = this.clusterMotionSum[id] / this.clusterMotionCount[id];
  }
  this.kmeans.labelClusters(clusterMotion);
  
  // 6. 跟踪转换
  if (this.currentState !== null && this.currentState !== clusterId) {
    const key = `${this.currentState}->${clusterId}`;
    this.transitions[key] = (this.transitions[key] || 0) + 1;
  }
  
  // 7. 记录历史
  this.stateHistory.push({
    timestamp, clusterId, label, distance, motion: avgMotion,
    transitioned: prevState !== null && prevState !== clusterId,
    prevState, totalClusters: this.kmeans.centroids.length,
  });
}
```

### 3.4 CLI 参数

| 参数 | 短选项 | 默认值 | 说明 |
|------|--------|--------|------|
| `--port` | `-p` | 5006 | UDP 监听端口 |
| `--replay` | `-r` | null | 重放录制文件路径 |
| `--json` | | false | JSON 输出模式 |
| `--interval` | `-i` | 10000 | 分析间隔（毫秒） |
| `--k` | `-k` | 5 | 最大簇数 |
| `--new-cluster-threshold` | | 2.0 | 新簇距离阈值 |

### 3.5 数据包解析

#### 3.5.1 JSONL Feature 格式

```javascript
function parseFeatureJsonl(record) {
  if (record.type !== 'feature' || !record.features) return null;
  return {
    timestamp: record.timestamp,
    nodeId: record.node_id,
    features: record.features,  // 8维数组
  };
}
```

#### 3.5.2 JSONL Vitals 格式

```javascript
function parseVitalsJsonl(record) {
  if (record.type !== 'vitals') return null;
  return {
    timestamp: record.timestamp,
    nodeId: record.node_id,
    motion: record.motion_energy || 0,
    presence: record.presence_score || 0,
  };
}
```

#### 3.5.3 UDP Feature 格式

```javascript
function parseFeatureUdp(buf) {
  if (buf.length < 48) return null;
  const magic = buf.readUInt32LE(0);
  if (magic !== FEATURE_MAGIC) return null;
  
  const nodeId = buf.readUInt8(4);
  const features = [];
  for (let i = 0; i < 8; i++) {
    features.push(buf.readFloatLE(12 + i * 4));
  }
  return { timestamp: Date.now() / 1000, nodeId, features };
}
```

---

## 四、关键代码路径与文件引用

### 4.1 核心代码路径

| 代码路径 | 行号 | 功能 |
|---------|------|------|
| `OnlineKMeans.constructor()` | 54-61 | 在线 K-Means 初始化 |
| `OnlineKMeans.assign()` | 73-114 | 聚类分配与更新 |
| `OnlineKMeans.labelClusters()` | 116-128 | 状态标签分配 |
| `RoomFingerprinter.constructor()` | 134-153 | 指纹识别器初始化 |
| `RoomFingerprinter.analyze()` | 164-230 | 主分析流程 |
| `RoomFingerprinter.anomalyScore()` | 232-239 | 异常评分计算 |
| `RoomFingerprinter.renderTimeline()` | 241-255 | 时间线可视化 |
| `RoomFingerprinter.renderTransitionMatrix()` | 257-268 | 转换矩阵渲染 |

### 4.2 外部文件引用

| 引用 | 类型 | 说明 |
|------|------|------|
| `docs/adr/ADR-077-novel-rf-sensing-applications.md` | ADR | 房间指纹识别应用定义 |
| `docs/adr/ADR-018-esp32-dev-implementation.md` | ADR | 数据包格式 |
| `docs/adr/ADR-069-cognitum-seed-csi-pipeline.md` | ADR | 8维特征向量定义 |

### 4.3 相关脚本

| 脚本 | 关系 | 说明 |
|------|------|------|
| `sleep-monitor.js` | 同级 | 睡眠质量监测 |
| `apnea-detector.js` | 同级 | 呼吸暂停检测 |
| `stress-monitor.js` | 同级 | 压力检测 |
| `gait-analyzer.js` | 同级 | 步态分析 |
| `material-detector.js` | 同级 | 材料检测 |

---

## 五、依赖与外部交互

### 5.1 运行时依赖

```javascript
// Node.js 内置模块
const dgram = require('dgram');        // UDP 通信
const fs = require('fs');              // 文件系统
const readline = require('readline');  // 逐行读取
const { parseArgs } = require('util'); // CLI 参数解析
```

### 5.2 输入依赖

| 来源 | 协议/格式 | 数据内容 |
|------|----------|---------|
| ESP32 节点 | UDP (0xC5110003) | 8维特征向量 |
| ESP32 节点 | UDP (0xC5110002) | Vitals (motion/presence) |
| 录制文件 | JSONL | feature + vitals 记录 |

### 5.3 8维特征向量定义

| 维度 | 特征 | 范围 | 物理意义 |
|------|------|------|---------|
| 0 | Presence score | 0.0-1.0 | 存在检测置信度 |
| 1 | Motion energy | 0.0-1.0 | 运动能量水平 |
| 2 | Breathing rate | 0.0-1.0 | 呼吸率 (归一化) |
| 3 | Heart rate | 0.0-1.0 | 心率 (归一化) |
| 4 | Phase variance | 0.0-1.0 | 相位方差 |
| 5 | Person count | 0.0-1.0 | 人数估计 |
| 6 | Fall detected | 0.0/1.0 | 跌倒检测标志 |
| 7 | RSSI | 0.0-1.0 | 信号强度 (归一化) |

### 5.4 输出格式

#### 5.4.1 ASCII 输出示例

```
=== ROOM FINGERPRINT (ADR-077) ===

Current state: Cluster 2 (working)
Distance: 0.2341 | Motion: 0.45
Clusters: 4

State timeline: ▁▂▃▄▅▆▇█▇▅▃▂▁▁▂▃▄▅▆▇█

Transition matrix:
  sleeping/empty -> working: 12
  working -> resting: 8
  resting -> sleeping/empty: 15
  working -> active: 3

Anomaly score: 0.050
```

#### 5.4.2 JSON 输出示例

```json
{
  "timestamp": 1775217646.123,
  "clusterId": 2,
  "label": "working",
  "distance": 0.2341,
  "motion": 0.45,
  "transitioned": true,
  "prevState": 1,
  "totalClusters": 4
}
```

#### 5.4.3 汇总输出示例

```json
{
  "type": "summary",
  "clusters": 4,
  "windows": 150,
  "transitions": 6,
  "anomaly": 0.05
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|---------|------|---------|
| R1 - 簇漂移 | 中 | EMA 更新导致质心漂移 | α=0.01 较小，变化缓慢 |
| R2 - 标签不准确 | 中 | 运动能量排序可能不符合实际 | 支持手动标签覆盖 |
| R3 - 冷启动 | 低 | 初始簇分配可能不稳定 | 前 10 个样本不用于异常检测 |
| R4 - 维度灾难 | 低 | 8维空间稀疏 | 特征已归一化到 0-1 |

### 6.2 边界条件

| 边界 | 限制值 | 说明 |
|------|--------|------|
| 最小样本数 | 10 | 异常检测需要的历史长度 |
| 最大簇数 | 5 (可配置) | 防止过拟合 |
| 新簇阈值 | 2.0 | 欧几里得距离 |
| EMA 更新率 | 0.01 | 较小的学习率 |
| 异常窗口 | 20 | 近期历史长度 |

### 6.3 改进建议

#### 6.3.1 算法改进

1. **自适应阈值**
   ```javascript
   // 当前：固定阈值 2.0
   // 建议：基于数据分布动态调整
   this.threshold = median(pairwise_distances) * 1.5;
   ```

2. **时序特征**
   ```javascript
   // 当前：仅使用瞬时特征
   // 建议：添加变化率特征
   features.push(current_motion - prev_motion);
   ```

3. **层次聚类**
   ```javascript
   // 当前：扁平 K-Means
   // 建议：日间/夜间分别建模
   if (isNighttime()) { useNightModel(); }
   ```

#### 6.3.2 功能改进

1. **日历集成**
   ```javascript
   // 与日历 API 集成
   // 区分工作日/周末模式
   ```

2. **预测功能**
   ```javascript
   // 基于转换矩阵预测下一个状态
   // 用于预调节 HVAC/照明
   ```

3. **多房间关联**
   ```javascript
   // 跨房间状态关联
   // 人员移动轨迹追踪
   ```

#### 6.3.3 工程改进

1. **模型持久化**
   ```javascript
   // 保存/加载聚类模型
   // 避免每次重启重新学习
   ```

2. **Web 界面**
   ```javascript
   // 实时状态仪表板
   // 历史趋势图表
   ```

### 6.4 性能优化

```javascript
// 当前：每次分析遍历所有历史
// 优化：使用滑动窗口

class SlidingWindowBuffer {
  constructor(maxSize) {
    this.buffer = new Array(maxSize);
    this.head = 0;
    this.size = 0;
  }
  
  push(item) {
    this.buffer[this.head] = item;
    this.head = (this.head + 1) % this.buffer.length;
    if (this.size < this.buffer.length) this.size++;
  }
  
  *iter() {
    for (let i = 0; i < this.size; i++) {
      yield this.buffer[(this.head - this.size + i + this.buffer.length) % this.buffer.length];
    }
  }
}
```

---

## 七、附录

### 7.1 理论基础

#### 7.1.1 在线聚类

参考：Liberty, E., et al. (2016). "Stratified Sampling meets Machine Learning." ICML.

**在线 K-Means 特性**：
- 单次遍历：每个点只处理一次
- 内存恒定：不存储所有历史点
- 近似保证：与离线 K-Means 的误差有界

#### 7.1.2 异常检测

**基于频率的异常检测**：
```
异常分数 = 1 - (状态在最近 N 个窗口中的频率)

解释：
- 0.0 = 状态很常见（正常）
- 1.0 = 状态从未出现（高度异常）
```

### 7.2 术语表

| 术语 | 说明 |
|------|------|
| Online K-Means | 在线 K-Means，流式聚类算法 |
| EMA | Exponential Moving Average，指数移动平均 |
| Cluster | 簇，相似数据点的集合 |
| Centroid | 质心，簇的中心点 |
| Transition Matrix | 转换矩阵，状态间转移频率 |
| Anomaly Score | 异常分数，偏离正常模式的程度 |
