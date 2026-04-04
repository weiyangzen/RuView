# mincut-person-counter.js 深度研究文档

## 场景与职责

`mincut-person-counter.js` 是 WiFi-DensePose 项目中基于子载波相关图最小割算法的人数统计工具，实现了 ADR-075 中定义的"Min-Cut 人员分离"方案。该脚本解决了 Issue #348 中报告的 `n_persons` 始终返回 4 的问题，通过构建子载波时序相关图并应用 Stoer-Wagner 最小割算法，自动识别独立的人员 Fresnel 区域扰动组。

**核心职责：**
1. 接收并解析多节点 CSI 数据（UDP 实时流或 JSONL 回放）
2. 维护每节点的滑动窗口子载波幅度历史
3. 计算子载波对的皮尔逊相关系数矩阵
4. 构建加权无向图（节点=子载波，边=相关系数）
5. 应用 Stoer-Wagner 算法递归分割图，识别独立人员组
6. 输出准确的人数统计和每人的子载波分配

**算法价值：**
- **阈值无关**: 不依赖固定方差阈值，适应不同环境
- **物理可解释**: 每个人员产生一组时序相关的子载波扰动
- **精确分割**: Stoer-Wagner 保证找到全局最小割

---

## 功能点目的

### 1. 滑动窗口数据管理
- **目的**: 维护近期 CSI 帧用于相关计算
- **机制**: `SubcarrierWindow` 类管理时序数据
- **参数**: 窗口时长 2000ms（可配置），自动淘汰过期帧

### 2. 相关矩阵计算
- **目的**: 量化子载波间的时序相关性
- **算法**: 皮尔逊相关系数
- **优化**: 仅计算活跃子载波（方差 > VAR_FLOOR）
- **输出**: 稀疏相关矩阵（阈值以下置零）

### 3. 图构建
- **目的**: 将相关结构建模为图分割问题
- **节点**: 活跃子载波
- **边**: |correlation| > CORR_THRESHOLD 的节点对
- **权重**: 相关系数绝对值

### 4. Stoer-Wagner 最小割
- **目的**: 找到图的自然分割点
- **算法**: 全局最小割，O(V*E) 复杂度
- **递归**: 对分割后的子图继续应用，直到割权重 > CUT_THRESHOLD
- **结果**: 每个最终子图 = 一个人员的 Fresnel 区域

### 5. 结果输出与转发
- **目的**: 提供人数统计给下游系统
- **格式**: ASCII 可视化或 JSON
- **转发**: 可覆盖 vitals 包中的人数字段（UDP 端口转发）

---

## 具体技术实现

### 关键流程

```
┌─────────────────────────────────────────────────────────────────┐
│                mincut-person-counter.js 执行流程                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  初始化                                                          │
│  ├── 解析 CLI 参数                                               │
│  │   ├── --port: UDP 端口 (5006)                                │
│  │   ├── --corr-threshold: 相关阈值 (0.3)                       │
│  │   ├── --cut-threshold: 分割阈值 (2.0)                        │
│  │   ├── --var-floor: 方差下限 (0.5)                           │
│  │   ├── --max-persons: 最大人数 (8)                           │
│  │   └── --forward: 转发端口（可选）                            │
│  └── 创建 PersonCounter 实例                                     │
│      └── windows: Map<nodeId, SubcarrierWindow>                │
│                                                                  │
│  数据接收                                                        │
│  ├── Live 模式: UDP 监听                                         │
│  │   └── parseUdpPacket()                                       │
│  │       ├── 验证 Magic: 0xC5110001                            │
│  │       ├── 解析头部: nodeId, nAntennas, nSubcarriers         │
│  │       ├── 解析 RSSI, freqMhz                                │
│  │       └── I/Q → 幅度: sqrt(I² + Q²)                         │
│  └── Replay 模式: JSONL 读取                                     │
│      └── parseIqHex()                                           │
│                                                                  │
│  窗口更新                                                        │
│  ├── window.push(timestamp, amplitudes)                         │
│  └── _prune(): 移除超过 maxAgeMs 的旧帧                        │
│                                                                  │
│  定期分析（每 INTERVAL_MS）                                      │
│  └── counter.analyze()                                          │
│      ├── 对每个节点的窗口:                                       │
│      │   └── window.correlationMatrix()                         │
│      │       ├── 计算每子载波均值和方差                          │
│      │       ├── 过滤低方差子载波（静态/零值）                   │
│      │       ├── 计算活跃子载波对的皮尔逊相关                    │
│      │       └── 返回: { matrix, n, activeIndices }            │
│      │                                                          │
│      ├── 构建相关图                                              │
│      │   └── WeightedGraph.fromCorrelation()                   │
│      │       └── 添加边: weight = |correlation| > threshold    │
│      │                                                          │
│      ├── 递归人员分离                                            │
│      │   └── separatePersons(graph, cutThreshold, maxPersons)  │
│      │       ├── 获取连通分量                                    │
│      │       └── 对每个分量:                                     │
│      │           └── _splitComponent()                          │
│      │               ├── 提取子图                                │
│      │               ├── stoerWagner(subgraph)                  │
│      │               │   ├── minimumCutPhase(): 找到割 (s,t)   │
│      │               │   ├── 记录最佳割                          │
│      │               │   └── 合并 s,t 继续迭代                   │
│      │               ├── IF minCutValue < threshold:            │
│      │               │   └── 递归分割两边                        │
│      │               └── ELSE: 添加到结果列表                    │
│      │                                                          │
│      ├── 映射回原始子载波索引                                    │
│      └── 汇总每节点和总人数                                      │
│                                                                  │
│  输出                                                            │
│  ├── ASCII: 人数、每节点详情、子载波分配                         │
│  ├── JSON: 结构化结果                                            │
│  └── 转发: 覆盖 vitals 包人数字段（如果配置 --forward）         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 数据结构

**SubcarrierWindow 内部状态:**
```javascript
{
  maxAgeMs: 2000,                    // 窗口最大时长
  frames: Array<{                    // CSI 帧队列
    timestamp: number,
    amplitudes: Float64Array
  }>,
  nSubcarriers: number               // 子载波数量（64 或 128）
}
```

**WeightedGraph 内部状态:**
```javascript
{
  n: number,                         // 顶点数
  adj: Array<Map<number, number>>,   // 邻接表: adj[i].get(j) = weight
  edgeCount: number                  // 边数统计
}
```

**PersonCounter 分析结果:**
```javascript
{
  personCount: 2,                    // 总人数
  groups: [                          // 每人的子载波组
    [10, 11, 12, 13, 14, 15],        // Person 1 的子载波
    [45, 46, 47, 48, 49]             // Person 2 的子载波
  ],
  perNode: {                         // 每节点详情
    "1": {
      personCount: 2,
      activeSubcarriers: 45,
      totalSubcarriers: 64,
      groups: [[10,11,12,13,14,15], [45,46,47,48,49]],
      edges: 892,
      frames: 42
    }
  },
  timestamp: 1775217646.789,
  analysisIndex: 15
}
```

### 核心算法

**1. Stoer-Wagner 最小割算法:**

```javascript
function stoerWagner(graph) {
  const n = graph.n;
  if (n <= 1) return { minCutValue: Infinity, partition: [[0], []] };
  
  // 构建可变邻接表
  const adj = new Array(n);
  for (let i = 0; i < n; i++) adj[i] = new Map(graph.adj[i]);
  
  // 跟踪超顶点包含的原始顶点
  const groups = new Array(n);
  for (let i = 0; i < n; i++) groups[i] = [i];
  
  let activeVertices = Array.from({length: n}, (_, i) => i);
  let bestCut = Infinity;
  let bestPartitionSide = null;
  
  while (activeVertices.length > 1) {
    // 执行一次最小割阶段
    const { s, t, cutOfPhase } = minimumCutPhase(n, adj, activeVertices);
    
    if (s === -1 || t === -1) break;
    
    // 更新最佳割
    if (cutOfPhase < bestCut) {
      bestCut = cutOfPhase;
      bestPartitionSide = [...groups[t]];
    }
    
    // 合并 t 到 s
    for (const [neighbor, weight] of adj[t]) {
      if (neighbor === s) continue;
      const existing = adj[s].get(neighbor) || 0;
      adj[s].set(neighbor, existing + weight);
      adj[neighbor].delete(t);
      adj[neighbor].set(s, existing + weight);
    }
    adj[s].delete(t);
    
    // 更新组归属
    groups[s] = groups[s].concat(groups[t]);
    groups[t] = [];
    
    // 移除 t 从活跃顶点
    activeVertices = activeVertices.filter(v => v !== t);
  }
  
  // 构建最终分割
  const sideSet = new Set(bestPartitionSide);
  const sideA = [], sideB = [];
  for (let i = 0; i < n; i++) {
    if (sideSet.has(i)) sideA.push(i);
    else sideB.push(i);
  }
  
  return { minCutValue: bestCut, partition: [sideA, sideB] };
}
```

**2. 最小割阶段（Minimum Cut Phase）:**

```javascript
function minimumCutPhase(n, adj, activeVertices) {
  const key = new Float64Array(n);      // 连接到 A 的权重和
  const inA = new Uint8Array(n);        // 是否已在 A 中
  const active = new Uint8Array(n);
  for (const v of activeVertices) active[v] = 1;
  
  let s = -1, t = -1;
  
  for (let iter = 0; iter < activeVertices.length; iter++) {
    // 找到最紧密连接的顶点
    let best = -1, bestKey = -Infinity;
    for (const v of activeVertices) {
      if (!inA[v] && key[v] > bestKey) {
        bestKey = key[v];
        best = v;
      }
    }
    
    // 首次迭代处理全零情况
    if (best === -1) {
      for (const v of activeVertices) {
        if (!inA[v]) { best = v; break; }
      }
    }
    
    s = t;
    t = best;
    inA[best] = 1;
    
    // 更新 key 值
    if (adj[best]) {
      for (const [neighbor, weight] of adj[best]) {
        if (active[neighbor] && !inA[neighbor]) {
          key[neighbor] += weight;
        }
      }
    }
  }
  
  // 计算阶段割权重
  let cutOfPhase = 0;
  if (adj[t]) {
    for (const [neighbor, weight] of adj[t]) {
      if (active[neighbor] && neighbor !== t) {
        cutOfPhase += weight;
      }
    }
  }
  
  return { s, t, cutOfPhase };
}
```

**3. 递归人员分离:**

```javascript
function separatePersons(graph, cutThreshold, maxPersons) {
  // 从连通分量开始
  const components = graph.connectedComponents();
  const personGroups = [];
  
  for (const comp of components) {
    if (comp.length < 2) continue;  // 单顶点不构成人员
    _splitComponent(graph, comp, cutThreshold, maxPersons, personGroups);
  }
  
  return personGroups;
}

function _splitComponent(graph, vertices, cutThreshold, maxPersons, result) {
  if (vertices.length < 2 || result.length >= maxPersons) {
    if (vertices.length >= 2) result.push(vertices);
    return;
  }
  
  // 提取子图
  const { graph: sub, mapping } = graph.subgraph(vertices);
  
  // 运行 Stoer-Wagner
  const { minCutValue, partition } = stoerWagner(sub);
  
  // 如果割权重高于阈值，这是一个相干组（一个人）
  if (minCutValue >= cutThreshold || 
      partition[0].length === 0 || 
      partition[1].length === 0) {
    result.push(vertices);
    return;
  }
  
  // 映射回原始索引并递归
  const groupA = partition[0].map(i => mapping[i]);
  const groupB = partition[1].map(i => mapping[i]);
  
  _splitComponent(graph, groupA, cutThreshold, maxPersons, result);
  _splitComponent(graph, groupB, cutThreshold, maxPersons, result);
}
```

---

## 关键代码路径与文件引用

### 核心类

| 类名 | 职责 | 关键方法 |
|------|------|---------|
| `SubcarrierWindow` | 滑动窗口管理 | `push()`, `correlationMatrix()` |
| `WeightedGraph` | 图结构操作 | `addEdge()`, `fromCorrelation()`, `connectedComponents()`, `subgraph()` |
| `PersonCounter` | 人数统计协调 | `ingestFrame()`, `analyze()` |

### 算法函数

| 函数 | 职责 | 复杂度 |
|------|------|--------|
| `stoerWagner()` | 全局最小割 | O(V * E) |
| `minimumCutPhase()` | 单次割阶段 | O(V²) |
| `separatePersons()` | 递归人员分离 | O(k * V * E) |
| `pearsonCorrelation()` | 相关系数计算 | O(n) |

### 相关 ADR

- **ADR-075**: Min-Cut Based Person Separation（基于最小割的人员分离）
- **ADR-018**: ESP32 Dev Implementation
- **ADR-073**: Multi-Frequency Mesh Scan

**学术参考:**
- Stoer, M. & Wagner, F. (1997). "A Simple Min-Cut Algorithm." JACM 44(4).

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| Node.js dgram | 内置 | UDP 通信 |
| Node.js fs | 内置 | 文件读写 |
| ESP32 CSI 节点 | 硬件 | CSI 数据源 |

### CLI 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--port` | number | 5006 | UDP 监听端口 |
| `--replay` | string | - | JSONL 回放文件 |
| `--json` | boolean | false | JSON 输出 |
| `--forward` | number | - | 转发端口（覆盖人数） |
| `--interval` | number | 2000 | 分析间隔（毫秒） |
| `--window` | number | 2000 | 滑动窗口时长（毫秒） |
| `--corr-threshold` | number | 0.3 | 相关图边阈值 |
| `--cut-threshold` | number | 2.0 | 最小割分割阈值 |
| `--var-floor` | number | 0.5 | 子载波方差下限 |
| `--max-persons` | number | 8 | 最大人数限制 |

### 网络协议

**UDP 输入:**
```
ESP32 Node 1 ──► UDP 5006 ──┐
                             ├──► mincut-person-counter.js
ESP32 Node 2 ──► UDP 5006 ──┘
```

**UDP 转发（可选）:**
```
mincut-person-counter.js ──► UDP FORWARD_PORT ──► seed_csi_bridge.py
（覆盖 vitals 包中的 n_persons 字段）
```

**Vitals 包格式（Magic: 0xC5110002）:**
```
Magic (4) | ... | nPersons (1 byte @ offset 13) | ...
```

---

## 风险、边界与改进建议

### 风险分析

| 风险 | 影响 | 概率 | 缓解措施 |
|------|------|------|---------|
| 同步运动 | 多人被计为一人 | 中 | 添加运动方向/速度估计 |
| 静止人员 | 无法检测（无信号变化） | 高 | 结合呼吸检测 |
| 阈值敏感 | 不同环境需要调参 | 中 | 自适应阈值学习 |
| 计算开销 | 大窗口导致延迟 | 低 | 优化 Stoer-Wagner 实现 |
| 边缘设备 | ESP32 无法运行 | 中 | 提供 C 语言移植版本 |

### 边界条件

1. **最小活跃子载波**: 需要至少 2 个活跃子载波才能构建图
2. **窗口大小**: 默认 2 秒，太小导致统计不稳定，太大增加延迟
3. **最大人数**: 默认 8 人，防止过度分割
4. **相关阈值**: 0.3 是经验值，低信噪比环境可能需要降低

### 改进建议

1. **自适应阈值**
   ```javascript
   // 基于环境噪声自动调整阈值
   const noiseLevel = estimateNoise(csiData);
   const CORR_THRESHOLD = 0.2 + noiseLevel * 0.2;
   const CUT_THRESHOLD = 1.5 + noiseLevel;
   ```

2. **时序一致性**
   ```javascript
   // 添加时序平滑避免人数抖动
   class TemporalSmoother {
     smooth(currentCount) {
       this.history.push(currentCount);
       if (this.history.length > 5) this.history.shift();
       return median(this.history);
     }
   }
   ```

3. **空间定位**
   ```javascript
   // 结合子载波频率特性估计人员位置
   const positions = estimatePositions(personGroups, subcarrierFreqs);
   ```

4. **多模态融合**
   ```javascript
   // 结合 PIR、雷达确认人数
   if (pirCount > 0 && csiCount === 0) {
     return { personCount: pirCount, source: 'PIR fallback' };
   }
   ```

5. **在线学习**
   ```javascript
   // 根据用户反馈优化阈值
   if (userCorrection) {
     this.cutThreshold *= (userCorrection / currentEstimate);
   }
   ```

6. **C 语言移植**
   ```c
   // 为 ESP32-S3 提供轻量级实现
   // 目标: < 0.5ms @ 240MHz
   float stoer_wagner_min_cut(float* adj_matrix, int n);
   ```

---

## 附录：使用示例

```bash
# Live 模式（实时统计）
node scripts/mincut-person-counter.js --port 5006

# Replay 模式（分析历史数据）
node scripts/mincut-person-counter.js --replay data/recordings/pretrain-1775182186.csi.jsonl

# JSON 输出（用于自动化）
node scripts/mincut-person-counter.js --replay data.csi.jsonl --json

# 转发修正后的人数到 seed bridge
node scripts/mincut-person-counter.js --port 5006 --forward 5007

# 自定义阈值（嘈杂环境）
node scripts/mincut-person-counter.js --port 5006 --corr-threshold 0.2 --cut-threshold 1.5
```

**输出示例:**
```
ADR-075 Min-Cut Person Counter (live UDP)
────────────────────────────────────────────────────────────
[14:32:15] Persons: 2  (analysis #15)
  Node 1: 2 person(s) | 45/64 active subcarriers | 892 edges | 42 frames
    Person 1: subcarriers [10,11,12,13,14,15] (6 sc)
    Person 2: subcarriers [45,46,47,48,49] (5 sc)
  Node 2: 2 person(s) | 38/64 active subcarriers | 756 edges | 40 frames
    Person 1: subcarriers [8,9,10,11,12,13,14] (7 sc)
    Person 2: subcarriers [42,43,44,45,46] (5 sc)
────────────────────────────────────────────────────────────
Thresholds: corr=0.3 cut=2.0 var-floor=0.5
```

**JSON 输出示例:**
```json
{
  "personCount": 2,
  "groups": [[10,11,12,13,14,15], [45,46,47,48,49]],
  "perNode": {
    "1": {
      "personCount": 2,
      "activeSubcarriers": 45,
      "totalSubcarriers": 64,
      "groups": [[10,11,12,13,14,15], [45,46,47,48,49]],
      "edges": 892,
      "frames": 42
    }
  },
  "timestamp": 1775217646.789,
  "analysisIndex": 15
}
```
