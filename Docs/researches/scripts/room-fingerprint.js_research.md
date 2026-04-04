# room-fingerprint.js 深度研究文档

## 文件信息
- **路径**: `scripts/room-fingerprint.js`
- **大小**: 15,983 bytes
- **类型**: Node.js 脚本 (房间环境指纹识别)
- **关联 ADR**: ADR-018, ADR-039, ADR-077

---

## 一、场景与职责

### 1.1 核心场景
`room-fingerprint.js` 实现房间环境指纹识别 (ADR-077 Application 6)，通过聚类 CSI 特征向量识别不同的房间状态（空房间、工作、睡眠等），跟踪状态转换，并检测异常行为模式。

**应用场景**:
- 智能家居自动化 (根据房间状态触发场景)
- 安全监控 (检测异常活动模式)
- 能源管理 (无人时自动节能)
- 老年人护理 (日常行为模式监测)

### 1.2 系统定位
```
┌─────────────────────────────────────────────────────────────┐
│                  RuView 房间指纹识别系统                     │
├─────────────────────────────────────────────────────────────┤
│  输入层                                                      │
│  ├── ESP32-S3 节点 (2+)                                      │
│  │   ├── Feature 包 (0xC5110003): 8维特征向量                │
│  │   └── Vitals 包 (0xC5110002): 运动能量、存在分数          │
│  └── 录制文件 (.csi.jsonl 回放)                              │
│                          ↓                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ room-fingerprint.js (本脚本)                         │    │
│  │ ├── 在线 K-Means 聚类                                │    │
│  │ ├── 状态标签自动分配                                 │    │
│  │ ├── 状态转换矩阵跟踪                                 │    │
│  │ ├── 异常分数计算                                     │    │
│  │ └── ASCII 时间线可视化                               │    │
│  └─────────────────────────────────────────────────────┘    │
│                          ↓                                   │
│  输出: 当前状态、状态历史、转换矩阵、异常分数                  │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 运行模式
1. **实时模式**: `node scripts/room-fingerprint.js --port 5006`
2. **回放模式**: `node scripts/room-fingerprint.js --replay FILE.csi.jsonl`
3. **JSON 模式**: `node scripts/room-fingerprint.js --json` (程序化接口)

---

## 二、功能点目的

### 2.1 功能清单

| 功能 | 目的 | 算法 |
|------|------|------|
| 在线 K-Means 聚类 | 动态发现房间状态 | EMA 更新质心 |
| 状态标签分配 | 语义化状态名称 | 运动能量启发式 |
| 状态转换跟踪 | 发现行为模式 | 马尔可夫链计数 |
| 异常检测 | 识别罕见/可疑活动 | 历史频率分析 |
| 时间线可视化 | 直观展示状态演变 | Unicode 块字符 |
| 实时/回放 | 支持在线和离线分析 | 统一处理管道 |

### 2.2 状态标签映射

基于运动能量的启发式标签分配：
```javascript
const labels = ['sleeping/empty', 'resting', 'working', 'active', 'highly active'];

// 按平均运动排序后分配:
// 最低运动 -> sleeping/empty
// 最高运动 -> highly active
```

---

## 三、具体技术实现

### 3.1 OnlineKMeans 类

```javascript
class OnlineKMeans {
  constructor(maxK, featureDim, newClusterThreshold) {
    this.maxK = maxK;                    // 最大聚类数 (默认 5)
    this.dim = featureDim;               // 特征维度 (8)
    this.threshold = newClusterThreshold; // 新聚类阈值 (默认 2.0)
    
    this.centroids = [];                 // { center: Float64Array, count, label }
    this.alpha = 0.01;                   // EMA 更新率
  }
}
```

### 3.2 在线聚类算法

```javascript
assign(features) {
  if (this.centroids.length === 0) {
    // 第一个点创建第一个聚类
    this.centroids.push({
      center: Float64Array.from(features),
      count: 1,
      label: `State-0`,
    });
    return { clusterId: 0, distance: 0 };
  }
  
  // 找到最近的质心
  let bestDist = Infinity;
  let bestIdx = 0;
  for (let i = 0; i < this.centroids.length; i++) {
    const d = this._distance(features, this.centroids[i].center);
    if (d < bestDist) {
      bestDist = d;
      bestIdx = i;
    }
  }
  
  // 如果距离所有聚类都太远，创建新聚类
  if (bestDist > this.threshold && this.centroids.length < this.maxK) {
    const newIdx = this.centroids.length;
    this.centroids.push({
      center: Float64Array.from(features),
      count: 1,
      label: `State-${newIdx}`,
    });
    return { clusterId: newIdx, distance: 0 };
  }
  
  // 通过 EMA 更新质心
  const c = this.centroids[bestIdx];
  c.count++;
  for (let i = 0; i < this.dim; i++) {
    c.center[i] = c.center[i] * (1 - this.alpha) + features[i] * this.alpha;
  }
  
  return { clusterId: bestIdx, distance: bestDist };
}
```

### 3.3 欧氏距离计算

```javascript
_distance(a, b) {
  let sum = 0;
  const len = Math.min(a.length, b.length);
  for (let i = 0; i < len; i++) {
    sum += (a[i] - b[i]) ** 2;
  }
  return Math.sqrt(sum);
}
```

### 3.4 RoomFingerprinter 类

```javascript
class RoomFingerprinter {
  constructor(maxK, featureDim, newClusterThreshold) {
    this.kmeans = new OnlineKMeans(maxK, featureDim, newClusterThreshold);
    this.featureDim = featureDim;
    
    // 状态跟踪
    this.currentState = null;
    this.stateHistory = [];     // { timestamp, clusterId, label, distance }
    this.transitions = {};      // "from->to" -> count
    
    // Vitals 相关性
    this.clusterMotionSum = {};   // clusterId -> sum
    this.clusterMotionCount = {}; // clusterId -> count
    
    // 最新数据缓冲区
    this.latestFeatures = new Map(); // nodeId -> { timestamp, features }
    this.latestVitals = new Map();   // nodeId -> { timestamp, motion, presence }
  }
}
```

### 3.5 异常分数计算

```javascript
anomalyScore() {
  // 异常 = 当前状态在此时段很少见
  if (this.stateHistory.length < 10) return 0;
  
  const currentCluster = this.currentState;
  // 统计最近 20 个窗口中当前状态的出现次数
  const recentCount = this.stateHistory
    .slice(-20)
    .filter(e => e.clusterId === currentCluster)
    .length;
  
  // 低计数 = 高异常
  return 1 - (recentCount / 20);
}
```

### 3.6 状态分析流程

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
  
  if (!bestFeature) return null;
  
  // 2. 分配到聚类
  const { clusterId, distance } = this.kmeans.assign(features);
  
  // 3. 计算平均运动 (用于标签)
  let avgMotion = 0;
  let motionCount = 0;
  for (const [, v] of this.latestVitals) {
    avgMotion += v.motion;
    motionCount++;
  }
  avgMotion = motionCount > 0 ? avgMotion / motionCount : 0;
  
  // 4. 更新聚类运动统计
  this.clusterMotionSum[clusterId] = 
    (this.clusterMotionSum[clusterId] || 0) + avgMotion;
  this.clusterMotionCount[clusterId] = 
    (this.clusterMotionCount[clusterId] || 0) + 1;
  
  // 5. 重新标签聚类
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
  const prevState = this.currentState;
  this.currentState = clusterId;
  
  return {
    timestamp,
    clusterId,
    label: this.kmeans.centroids[clusterId]?.label || `State-${clusterId}`,
    distance: +distance.toFixed(4),
    motion: +avgMotion.toFixed(3),
    transitioned: prevState !== null && prevState !== clusterId,
    prevState,
    totalClusters: this.kmeans.centroids.length,
  };
}
```

### 3.7 关键代码路径

```
main()
├── args.replay ? startReplay() : startLive()
│
├── startLive()
│   └── server.on('message')
│       ├── parseFeatureUdp() / parseVitalsUdp()
│       ├── fingerprinter.pushFeature() / pushVitals()
│       └── setInterval(analyze, INTERVAL_MS)
│           └── fingerprinter.analyze()
│               ├── kmeans.assign()
│               ├── labelClusters()
│               └── renderTimeline()
│
└── startReplay()
    └── readline 逐行解析
        ├── parseFeatureJsonl() / parseVitalsJsonl()
        └── fingerprinter.analyze()
```

---

## 四、关键代码路径与文件引用

### 4.1 内部文件引用

| 引用 | 说明 | 行号 |
|------|------|------|
| `OnlineKMeans` | 在线 K-Means 聚类类 | 54-129 |
| `RoomFingerprinter` | 房间指纹识别器类 | 134-269 |
| `parseFeatureJsonl` | JSONL Feature 解析 | 274-281 |
| `parseVitalsJsonl` | JSONL Vitals 解析 | 283-291 |
| `parseFeatureUdp` | UDP Feature 解析 | 293-304 |
| `parseVitalsUdp` | UDP Vitals 解析 | 306-316 |
| `renderTimeline` | ASCII 时间线渲染 | 241-255 |
| `renderTransitionMatrix` | 转换矩阵渲染 | 257-268 |

### 4.2 外部依赖

| 依赖 | 用途 |
|------|------|
| ESP32-S3 固件 | Feature/Vitals 数据源 (ADR-039) |
| UDP 端口 5006 | 默认监听端口 |
| .csi.jsonl 文件 | 回放数据源 |

### 4.3 配置参数

```javascript
// 命令行参数
--port, -p              默认: 5006      UDP 监听端口
--replay, -r            可选           回放文件路径
--json                  默认: false    JSON 输出模式
--interval, -i          默认: 10000    分析间隔(ms)
--k                     默认: 5        最大聚类数
--new-cluster-threshold 默认: 2.0      新聚类距离阈值
```

---

## 五、依赖与外部交互

### 5.1 上游依赖

```
ESP32-S3 固件 (ADR-039)
├── Feature 包 (0xC5110003)
│   └── 8维特征向量:
│       [0] 存在分数 (0-1)
│       [1] 运动能量 (0-1)
│       [2] 呼吸率 (0-1)
│       [3] 心率 (0-1)
│       [4] 相位方差 (0-1)
│       [5] 人数 (0-1)
│       [6] 跌倒检测 (0/1)
│       [7] RSSI 归一化 (0-1)
│
└── Vitals 包 (0xC5110002)
    ├── 运动能量
    ├── 存在分数
    └── 其他生命体征
```

### 5.2 下游消费者

| 消费者 | 交互方式 | 用途 |
|--------|----------|------|
| 智能家居系统 | JSON 输出 | 自动化触发 |
| 安全监控系统 | 异常分数 | 异常警报 |
| 研究人员 | 状态历史 | 行为分析 |
| 用户/操作员 | 终端输出 | 实时监控 |

### 5.3 协议交互

```
┌─────────────────────────────────────────────────────────────────┐
│                      房间指纹识别数据流                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────┐              ┌─────────────┐                   │
│   │  ESP32-1    │              │  ESP32-2    │                   │
│   │(Feature pkt)│              │(Feature pkt)│                   │
│   └──────┬──────┘              └──────┬──────┘                   │
│          │                            │                         │
│          └────────────┬───────────────┘                         │
│                       ↓ UDP/5006                                 │
│            ┌─────────────────────┐                              │
│            │ room-fingerprint.js │                              │
│            │  - 在线 K-Means      │                              │
│            │  - 状态跟踪          │                              │
│            │  - 异常检测          │                              │
│            └──────────┬──────────┘                              │
│                       ↓                                          │
│            ┌─────────────────────┐                              │
│            │  当前状态: working   │                              │
│            │  时间线: ▁▂▃▄▅▆▇█   │                              │
│            │  异常分数: 0.15      │                              │
│            └─────────────────────┘                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 聚类数限制 | 中 | maxK=5 可能不足以捕捉复杂环境的所有状态 |
| 阈值敏感 | 中 | newClusterThreshold=2.0 是硬编码，可能需要调整 |
| EMA 更新率 | 低 | alpha=0.01 固定，可能收敛过慢或过快 |
| 单节点特征 | 低 | 仅使用最新节点特征，可能丢失多节点信息 |
| 标签启发式 | 低 | 基于运动的标签可能不准确 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| 无特征数据 | 返回 null，显示 "Collecting data..." |
| 单聚类 | 所有状态标记为 State-0 |
| 历史不足 (<10) | 异常分数返回 0 |
| 特征维度不匹配 | 截断或填充到 8 维 |
| 聚类满 (k=maxK) | 新点强制分配到最近聚类 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **自适应聚类数**
   ```javascript
   // 建议: 使用 DBSCAN 或 HDBSCAN 替代 K-Means
   // 自动确定最佳聚类数
   ```

2. **多节点特征融合**
   ```javascript
   // 当前: 仅使用最新节点特征
   // 建议: 加权平均或拼接多节点特征
   const fusedFeatures = weightedAverage(node1Features, node2Features);
   ```

3. **时间上下文**
   ```javascript
   // 添加时间特征 (小时、星期几)
   // 同一物理状态在不同时段可能有不同含义
   features.push(hourOfDay / 24);
   features.push(dayOfWeek / 7);
   ```

#### 6.3.2 中优先级

4. **预测性状态转换**
   ```javascript
   // 基于马尔可夫链预测下一个状态
   // 提前触发自动化场景
   const nextStateProb = transitionMatrix[currentState];
   ```

5. **异常根因分析**
   ```javascript
   // 不仅检测异常，还分析哪个特征维度异常
   const anomalyDimensions = features.map((f, i) => ({
     dim: i,
     zscore: Math.abs(f - centroid[i]) / std[i]
   })).sort((a, b) => b.zscore - a.zscore);
   ```

6. **增量模型保存/加载**
   ```javascript
   // 保存训练好的聚类模型
   // 重启后快速恢复，无需重新学习
   fs.writeFileSync('fingerprint-model.json', JSON.stringify({
     centroids: this.kmeans.centroids,
     transitions: this.transitions
   }));
   ```

#### 6.3.3 低优先级

7. **深度聚类**
   - 使用自编码器学习非线性特征表示
   - 提高复杂场景的区分度

8. **联邦学习**
   - 多房间模型聚合
   - 保护隐私的集体学习

### 6.4 性能特征

| 指标 | 值 |
|------|-----|
| 特征维度 | 8 |
| 最大聚类数 | 5 (可配置) |
| EMA 更新率 | 0.01 |
| 分析间隔 | 10 秒 (默认) |
| 历史窗口 | 最近 20 个状态 (异常检测) |
| 距离度量 | 欧氏距离 |

### 6.5 测试建议

```bash
# 单元测试
1. OnlineKMeans 聚类正确性
2. 距离计算精度
3. EMA 更新验证
4. 异常分数计算

# 集成测试
1. 与 ESP32 固件端到端
2. 长时间运行稳定性
3. 状态转换跟踪准确性
4. 异常检测灵敏度

# 场景测试
1. 空房间 -> 进入 -> 工作 -> 离开
2. 多人场景状态识别
3. 快速状态切换
4. 夜间低活动模式
```

---

## 七、附录

### 7.1 运行示例

```bash
# 实时模式
$ node scripts/room-fingerprint.js --port 5006
Room Fingerprint listening on UDP :5006 (k=5)

# 回放模式
$ node scripts/room-fingerprint.js --replay data/recordings/overnight.csi.jsonl

# 自定义聚类参数
$ node scripts/room-fingerprint.js --k 7 --new-cluster-threshold 1.5

# JSON 输出
$ node scripts/room-fingerprint.js --json > fingerprint-output.jsonl
```

### 7.2 输出示例

**终端模式:**
```
=== ROOM FINGERPRINT (ADR-077) ===

Current state: Cluster 2 (working)
Distance: 0.3421 | Motion: 0.125
Clusters: 4

State timeline: ▁▂▃▄▅▆▇█▇▅▃▂▁▁▂▃▄▅▆▇█▇▅▃▂▁

Transition matrix:
  sleeping/empty -> resting: 12
  resting -> working: 8
  working -> active: 3
  active -> working: 5

Anomaly score: 0.15
```

**JSON 模式:**
```json
{
  "timestamp": 1775217646.123,
  "clusterId": 2,
  "label": "working",
  "distance": 0.3421,
  "motion": 0.125,
  "transitioned": false,
  "totalClusters": 4
}
```

### 7.3 相关文档

- ADR-018: ESP32 CSI 二进制帧格式
- ADR-039: ESP32 边缘智能管道
- ADR-077: 新型 RF 感知应用 (Application 6)
