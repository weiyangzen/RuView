# csi-graph-visualizer.js 深度研究文档

## 1. 场景与职责

### 1.1 定位

`csi-graph-visualizer.js` 是 ADR-075 (Min-Cut Based Person Separation) 的**调试可视化工具**，用于实时展示子载波相关性图、人员聚类和相关性热力图。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 实时图可视化 | 显示子载波相关性图和人员聚类 |
| 相关性热力图 | 展示子载波间的 Pearson 相关系数 |
| 频谱可视化 | 按人员聚类着色显示子载波幅度 |
| 图统计信息 | 显示节点数、边数、密度、连通分量 |
| 实时/回放模式 | 支持 UDP 实时流和 `.csi.jsonl` 文件回放 |

### 1.3 使用场景

```bash
# 实时模式 — 从 ESP32 节点接收
node scripts/csi-graph-visualizer.js --port 5006

# 回放模式 — 从记录文件
node scripts/csi-graph-visualizer.js --replay data/recordings/pretrain-1775182186.csi.jsonl

# 仅显示热力图
node scripts/csi-graph-visualizer.js --replay FILE --mode heatmap

# 指定节点和阈值
node scripts/csi-graph-visualizer.js --port 5006 --node 1 --corr-threshold 0.5
```

---

## 2. 功能点目的

### 2.1 解决的核心问题

Issue #348: ESP32 固件的多人计数始终报告 `n_persons = 4`，原因是：
1. 固定阈值分类器将几乎所有子载波标记为"动态"
2. 贪婪匹配器填满所有 4 个槽位
3. 无法确定独立运动者的真实数量

### 2.2 可视化目标

| 视图 | 目的 |
|------|------|
| 相关性热力图 | 验证子载波间的时序相关性 |
| 人员聚类 | 显示 Min-Cut 算法识别出的人员分组 |
| 频谱着色 | 直观显示哪些子载波属于哪个人 |
| 图统计 | 监控图密度和连通性 |

---

## 3. 具体技术实现

### 3.1 滑动窗口机制

```javascript
class SubcarrierWindow {
  constructor(maxAgeMs) {
    this.maxAgeMs = maxAgeMs;  // 默认 2000ms
    this.frames = [];          // { timestamp, amplitudes: Float64Array }
    this.nSubcarriers = 0;
  }

  push(timestamp, amplitudes) {
    this.nSubcarriers = amplitudes.length;
    this.frames.push({ timestamp, amplitudes: Float64Array.from(amplitudes) });
    // 自动清理过期帧
    const cutoff = timestamp - this.maxAgeMs;
    while (this.frames.length > 0 && this.frames[0].timestamp < cutoff) {
      this.frames.shift();
    }
  }
}
```

### 3.2 Pearson 相关系数矩阵计算

```javascript
correlationMatrix() {
  const nFrames = this.frames.length;
  const nSc = this.nSubcarriers;
  
  // 1. 计算均值
  const mean = new Float64Array(nSc);
  for (let f = 0; f < nFrames; f++) {
    const amp = this.frames[f].amplitudes;
    for (let i = 0; i < nSc; i++) mean[i] += amp[i];
  }
  for (let i = 0; i < nSc; i++) mean[i] /= nFrames;
  
  // 2. 计算标准差
  const std = new Float64Array(nSc);
  for (let f = 0; f < nFrames; f++) {
    const amp = this.frames[f].amplitudes;
    for (let i = 0; i < nSc; i++) {
      const d = amp[i] - mean[i];
      std[i] += d * d;
    }
  }
  for (let i = 0; i < nSc; i++) std[i] = Math.sqrt(std[i] / (nFrames - 1));
  
  // 3. 筛选活跃子载波（方差 > VAR_FLOOR）
  const activeIndices = [];
  for (let i = 0; i < nSc; i++) {
    if (std[i] > VAR_FLOOR) activeIndices.push(i);
  }
  
  // 4. 计算相关性矩阵
  const n = activeIndices.length;
  const matrix = new Float64Array(n * n);
  for (let ai = 0; ai < n; ai++) {
    matrix[ai * n + ai] = 1.0;
    const si = activeIndices[ai];
    for (let aj = ai + 1; aj < n; aj++) {
      const sj = activeIndices[aj];
      let cov = 0;
      for (let f = 0; f < nFrames; f++) {
        const amp = this.frames[f].amplitudes;
        cov += (amp[si] - mean[si]) * (amp[sj] - mean[sj]);
      }
      cov /= (nFrames - 1);
      const denom = std[si] * std[sj];
      const r = denom > 1e-10 ? cov / denom : 0;
      matrix[ai * n + aj] = r;
      matrix[aj * n + ai] = r;
    }
  }
  
  return { matrix, n, activeIndices, mean, std };
}
```

### 3.3 加权图构建

```javascript
class WeightedGraph {
  constructor(n) {
    this.n = n;
    this.adj = new Array(n);
    for (let i = 0; i < n; i++) this.adj[i] = new Map();
    this.edgeCount = 0;
  }
  
  addEdge(u, v, w) {
    if (u === v) return;
    if (!this.adj[u].has(v)) this.edgeCount++;
    this.adj[u].set(v, w);
    this.adj[v].set(u, w);
  }
  
  static fromCorrelation(matrix, n, threshold) {
    const g = new WeightedGraph(n);
    for (let i = 0; i < n; i++) {
      for (let j = i + 1; j < n; j++) {
        const r = Math.abs(matrix[i * n + j]);
        if (r > threshold) g.addEdge(i, j, r);
      }
    }
    return g;
  }
}
```

### 3.4 Stoer-Wagner Min-Cut 算法

```javascript
function stoerWagner(graph) {
  const n = graph.n;
  if (n <= 1) return { minCutValue: Infinity, partition: [...] };
  
  const adj = new Array(n);
  for (let i = 0; i < n; i++) adj[i] = new Map(graph.adj[i]);
  const groups = new Array(n);
  for (let i = 0; i < n; i++) groups[i] = [i];
  
  let activeVertices = Array.from({length: n}, (_, i) => i);
  let bestCut = Infinity;
  let bestPartitionSide = null;
  
  while (activeVertices.length > 1) {
    // Minimum Cut Phase
    const key = new Float64Array(n);
    const inA = new Uint8Array(n);
    let s = -1, t = -1;
    
    for (let iter = 0; iter < activeVertices.length; iter++) {
      // 找到与 A 连接最紧密的顶点
      let best = -1, bestKey = -Infinity;
      for (const v of activeVertices) {
        if (!inA[v] && key[v] > bestKey) { bestKey = key[v]; best = v; }
      }
      s = t; t = best; inA[best] = 1;
      
      // 更新 key 值
      if (adj[best]) {
        for (const [nb, w] of adj[best]) {
          if (activeVertices.includes(nb) && !inA[nb]) key[nb] += w;
        }
      }
    }
    
    // 计算当前阶段的割值
    let cutOfPhase = 0;
    if (adj[t]) {
      for (const [nb, w] of adj[t]) {
        if (activeVertices.includes(nb) && nb !== t) cutOfPhase += w;
      }
    }
    
    // 更新最佳割
    if (cutOfPhase < bestCut) {
      bestCut = cutOfPhase;
      bestPartitionSide = [...groups[t]];
    }
    
    // 合并 s 和 t
    if (adj[t]) {
      for (const [nb, w] of adj[t]) {
        if (nb === s) continue;
        const ex = adj[s].get(nb) || 0;
        adj[s].set(nb, ex + w);
        adj[nb].delete(t);
        adj[nb].set(s, ex + w);
      }
    }
    adj[s].delete(t);
    groups[s] = groups[s].concat(groups[t]);
    groups[t] = [];
    activeVertices = activeVertices.filter(v => v !== t);
  }
  
  return { minCutValue: bestCut, partition: [sideA, sideB] };
}
```

### 3.5 递归人员分离

```javascript
function separatePersons(graph, cutThreshold, maxPersons) {
  const components = graph.connectedComponents();
  const personGroups = [];
  for (const comp of components) {
    if (comp.length < 2) continue;
    _split(graph, comp, cutThreshold, maxPersons, personGroups);
  }
  return personGroups;
}

function _split(graph, vertices, cutThreshold, maxPersons, result) {
  if (vertices.length < 2 || result.length >= maxPersons) {
    if (vertices.length >= 2) result.push(vertices);
    return;
  }
  
  const { graph: sub, mapping } = graph.subgraph(vertices);
  const { minCutValue, partition } = stoerWagner(sub);
  
  // 如果割值高于阈值，停止分割
  if (minCutValue >= cutThreshold || partition[0].length === 0 || partition[1].length === 0) {
    result.push(vertices);
    return;
  }
  
  // 递归分割
  _split(graph, partition[0].map(i => mapping[i]), cutThreshold, maxPersons, result);
  _split(graph, partition[1].map(i => mapping[i]), cutThreshold, maxPersons, result);
}
```

### 3.6 可视化渲染

**热力图渲染**:
```javascript
function renderHeatmap(corr, width) {
  const { matrix, n, activeIndices } = corr;
  
  // 下采样以适应终端宽度
  const maxCols = Math.min(n, width - 8);
  const step = Math.max(1, Math.ceil(n / maxCols));
  const displayN = Math.ceil(n / step);
  
  // 11 级灰度强度
  const HEAT = [' ', '\u2591', '\u2591', '\u2592', '\u2592', '\u2593', '\u2593', '\u2588', '\u2588', '\u2588', '\u2588'];
  
  for (let i = 0; i < displayN; i++) {
    for (let j = 0; j < displayN; j++) {
      const val = Math.abs(matrix[ii * n + jj]);
      const level = Math.min(10, Math.floor(val * 10));
      // 高相关性用黄色突出
      if (val > CORR_THRESHOLD) {
        row += `\x1b[33m${HEAT[level]}\x1b[0m `;
      } else {
        row += `${DIM}${HEAT[level]}\x1b[0m `;
      }
    }
  }
}
```

**频谱着色**:
```javascript
function renderSpectrum(window, personGroups, activeIndices) {
  // 建立子载波到人员的映射
  const scToPerson = new Int8Array(nSc).fill(-1);
  for (let p = 0; p < personGroups.length; p++) {
    for (const graphIdx of personGroups[p]) {
      if (graphIdx < activeIndices.length) {
        scToPerson[activeIndices[graphIdx]] = p;
      }
    }
  }
  
  // 使用 ANSI 颜色为每个人分配不同颜色
  const PERSON_COLORS = [
    '\x1b[31m', '\x1b[32m', '\x1b[34m', '\x1b[33m',
    '\x1b[35m', '\x1b[36m', '\x1b[91m', '\x1b[92m'
  ];
  
  // 渲染幅度条
  for (let i = 0; i < nSc; i++) {
    const level = Math.floor((amp[i] / maxAmp) * 7.99);
    const ch = BARS[Math.max(0, Math.min(7, level))];
    const personIdx = scToPerson[i];
    if (personIdx >= 0) {
      bar += PERSON_COLORS[personIdx] + ch + RESET;
    } else {
      bar += DIM + ch + RESET;
    }
  }
}
```

### 3.7 UDP 包解析

```javascript
function parseUdpPacket(buf) {
  if (buf.length < HEADER_SIZE) return null;
  const magic = buf.readUInt32LE(0);
  if (magic !== CSI_MAGIC) return null;
  
  const nodeId = buf.readUInt8(4);
  const nSubcarriers = buf.readUInt16LE(6);
  
  // 解析 I/Q 数据为幅度
  const amplitudes = new Float64Array(nSubcarriers);
  for (let sc = 0; sc < nSubcarriers; sc++) {
    const offset = HEADER_SIZE + sc * 2;
    const I = buf.readInt8(offset);
    const Q = buf.readInt8(offset + 1);
    amplitudes[sc] = Math.sqrt(I * I + Q * Q);
  }
  
  return { nodeId, nSubcarriers, amplitudes, timestamp: Date.now() };
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 关键功能 |
|------|------|----------|
| `scripts/csi-graph-visualizer.js` | 674 | 主脚本 |
| `scripts/mincut-person-counter.js` | ~500 | 生产环境人数计数器 |
| `docs/adr/ADR-075-mincut-person-separation.md` | 195 | 算法 ADR |

### 4.2 关键类与函数

```
SubcarrierWindow
├── push(timestamp, amplitudes)     # 添加帧并清理过期数据
├── correlationMatrix()             # 计算 Pearson 相关矩阵
└── latestAmplitudes()              # 获取最新幅度

WeightedGraph
├── addEdge(u, v, w)                # 添加边
├── fromCorrelation(matrix, n, thr) # 从相关矩阵构建图
├── connectedComponents()           # BFS 连通分量
└── subgraph(vertices)              # 提取子图

stoerWagner(graph)                   # Stoer-Wagner 最小割
separatePersons(graph, thr, max)     # 递归人员分离

render(window, nodeId)               # 主渲染函数
├── renderSpectrum()                 # 频谱着色
├── renderClusters()                 # 人员聚类
├── renderHeatmap()                  # 热力图
└── renderGraphStats()               # 图统计
```

### 4.3 算法复杂度

| 操作 | 复杂度 | 典型值 (n=64) |
|------|--------|---------------|
| 相关矩阵计算 | O(F × n²) | 40 × 4096 = 163K |
| 图构建 | O(n²) | 4K |
| Stoer-Wagner | O(n × E) | 64 × 2000 = 128K |
| 递归分割 (max 4) | O(4 × n × E) | 512K |
| **总计** | | **< 1ms** |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 类型 |
|------|------|------|
| Node.js | 运行时 | 系统 |
| ESP32 节点 | CSI 数据源 | 硬件 |

### 5.2 协议依赖

| 协议/格式 | 来源 | 说明 |
|-----------|------|------|
| ADR-018 | `docs/adr/ADR-018-esp32-dev-implementation.md` | 原始 CSI 二进制帧 |
| ADR-075 | `docs/adr/ADR-075-mincut-person-separation.md` | Min-Cut 算法规范 |

### 5.3 相关脚本

| 脚本 | 关系 |
|------|------|
| `scripts/mincut-person-counter.js` | 生产环境使用相同算法 |
| `scripts/csi-spectrogram.js` | 共享 CSI 解析逻辑 |
| `scripts/seed_csi_bridge.py` | 数据流向 Seed |

### 5.4 网络交互

```
ESP32 Node(s) ──UDP 5006──> csi-graph-visualizer.js
                                    │
                                    v
                         终端 ASCII 可视化输出
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 静止人员无法检测 | 漏报 | 这是相关性算法的固有限制，需结合其他传感器 |
| 同步运动误判 | 将两人计为一人 | 增加时间窗口或使用多节点验证 |
| 方差阈值敏感 | 环境依赖 | VAR_FLOOR 参数可调 |
| 终端宽度限制 | 热力图显示不全 | 自动下采样 |

### 6.2 边界条件

| 边界 | 当前行为 | 建议 |
|------|----------|------|
| 空房间 | 0 活跃子载波 → 0 人 | 正确 |
| 单个子载波活跃 | 无法分割 | 正确（至少需要 2 个） |
| 超过 8 人 | 截断到 MAX_PERSONS | 增加警告提示 |
| 窗口帧数不足 (<5) | 返回 null | 显示等待提示 |

### 6.3 改进建议

1. **Web 可视化**: 将 ASCII 输出升级为 WebSocket + Canvas 实时图表
2. **3D 图可视化**: 使用 Three.js 展示子载波相关性图
3. **历史趋势**: 记录人数变化趋势，显示时间序列图
4. **多节点融合**: 结合两个 ESP32 的图结果进行交叉验证
5. **置信度分数**: 为人数估计添加置信度指标
6. **自适应阈值**: 根据环境噪声自动调整 CORR_THRESHOLD

### 6.4 算法变体建议

```javascript
// 自适应阈值
function adaptiveThreshold(corrMatrix, n) {
  // 基于相关分布自动选择阈值
  const correlations = [];
  for (let i = 0; i < n; i++) {
    for (let j = i + 1; j < n; j++) {
      correlations.push(Math.abs(corrMatrix[i * n + j]));
    }
  }
  correlations.sort((a, b) => a - b);
  // 使用 75 分位数作为阈值
  return correlations[Math.floor(correlations.length * 0.75)];
}
```

### 6.5 性能优化

| 优化点 | 当前 | 目标 |
|--------|------|------|
| 相关矩阵计算 | O(F×n²) | 使用增量更新 O(n²) |
| 内存分配 | 每帧分配 | 预分配 Float64Array |
| 图构建 | 全量重建 | 增量边更新 |
| 渲染 | 全屏刷新 | 差异更新 |

### 6.6 与生产代码的关系

`csi-graph-visualizer.js` 与 `mincut-person-counter.js` 共享核心算法：
- `SubcarrierWindow` 类相同
- `stoerWagner()` 函数相同
- `separatePersons()` 逻辑相同

区别：
- visualizer: 专注于可视化调试
- counter: 专注于生产环境的人数输出（支持 JSON 输出和转发）
