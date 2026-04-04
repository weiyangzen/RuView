# 研究文档: csi-graph-visualizer.js

## 场景与职责

`csi-graph-visualizer.js` 是 ADR-075（基于最小割的人分离算法）的调试和可视化工具。该脚本将 CSI（Channel State Information）子载波相关性图以 ASCII 艺术形式实时渲染到终端，帮助开发者理解多人在房间中的信号分离原理。

### 核心职责
1. **实时可视化**: 从 UDP 或录制文件接收 CSI 数据，实时渲染相关性热力图
2. **子载波聚类**: 使用 Stoer-Wagner 最小割算法将子载波分组到不同的人员
3. **频谱展示**: 显示每个子载波的幅度，并按人员聚类着色
4. **图统计**: 展示图的连通性、密度、度分布等统计信息

### 应用场景
- **调试多人数检测**: 验证 min-cut 算法是否正确分离不同人员的信号
- **环境分析**: 理解房间中的 Fresnel 区域分布
- **算法验证**: 对比不同相关性阈值和割阈值的效果
- **教学演示**: 展示 WiFi 感知背后的图论原理

## 功能点目的

### 1. 子载波相关性矩阵计算
通过滑动窗口（默认 2 秒）计算子载波间的皮尔逊相关系数：

```
r(i,j) = cov(amp_i, amp_j) / (std(amp_i) * std(amp_j))
```

物理意义：当两个人独立移动时，他们影响的子载波组之间相关性较低，形成可分离的图组件。

### 2. Stoer-Wagner 最小割算法
经典的全局最小割算法，用于找到图中权重最小的边割集：
- **时间复杂度**: O(V * E) = O(64 * 2000) ≈ 128K 操作
- **迭代应用**: 递归分割直到割权重超过阈值
- **输出**: 每个人员对应的子载波索引组

### 3. 多模式可视化
- **all**: 完整视图（热力图 + 聚类 + 频谱 + 统计）
- **heatmap**: 仅相关性矩阵热力图
- **clusters**: 仅人员聚类信息
- **spectrum**: 仅子载波频谱

## 具体技术实现

### 关键数据结构

```javascript
// 滑动窗口类
class SubcarrierWindow {
  maxAgeMs: number      // 窗口最大年龄（默认 2000ms）
  frames: Array<{       // 帧缓冲区
    timestamp: number
    amplitudes: Float64Array
  }>
  nSubcarriers: number  // 子载波数量（通常 64）
}

// 加权图类
class WeightedGraph {
  n: number             // 节点数（活跃子载波数）
  adj: Array<Map>       // 邻接表，Map<邻居索引, 权重>
  edgeCount: number     // 边数
}

// 相关性矩阵结果
{
  matrix: Float64Array  // n x n 扁平矩阵
  n: number             // 活跃子载波数
  activeIndices: Array  // 原始子载波索引映射
  mean: Float64Array    // 每子载波均值
  std: Float64Array     // 每子载波标准差
}
```

### Stoer-Wagner 算法实现

```javascript
function stoerWagner(graph) {
  // 初始化
  const adj = 深拷贝邻接表
  const groups = 每个节点的独立组
  let activeVertices = [0, 1, ..., n-1]
  let bestCut = Infinity
  
  while (activeVertices.length > 1) {
    // Minimum Cut Phase
    const key = new Float64Array(n)  // 连接到 A 的权重
    const inA = new Uint8Array(n)    // 是否已在 A 中
    let s = -1, t = -1
    
    for (iter = 0; iter < activeVertices.length; iter++) {
      // 找到最紧密连接到 A 的顶点
      best = argmax{key[v] | v ∉ A}
      s = t; t = best; inA[best] = 1
      
      // 更新 key 值
      for (每个邻居 nb of best) {
        if (nb ∈ activeVertices && nb ∉ A) {
          key[nb] += adj[best].get(nb)
        }
      }
    }
    
    // 计算本轮割权重
    cutOfPhase = sum(adj[t].values())
    
    if (cutOfPhase < bestCut) {
      bestCut = cutOfPhase
      bestPartitionSide = groups[t]  // 记录最佳分割
    }
    
    // 合并 s 和 t
    合并 adj[s] 和 adj[t] 的边
    groups[s] = groups[s] ∪ groups[t]
    从 activeVertices 移除 t
  }
  
  return { minCutValue: bestCut, partition: [sideA, sideB] }
}
```

### 相关性矩阵计算流程

```javascript
SubcarrierWindow.correlationMatrix() {
  // 1. 计算均值
  for (每帧 f) {
    for (每个子载波 i) {
      mean[i] += f.amplitudes[i]
    }
  }
  mean[i] /= nFrames
  
  // 2. 计算标准差
  for (每帧 f) {
    for (每个子载波 i) {
      d = f.amplitudes[i] - mean[i]
      std[i] += d * d
    }
  }
  std[i] = sqrt(std[i] / (nFrames - 1))
  
  // 3. 筛选活跃子载波（std > VAR_FLOOR）
  activeIndices = { i | std[i] > 0.5 }
  
  // 4. 计算相关性矩阵
  for (每对活跃子载波 (ai, aj)) {
    si = activeIndices[ai], sj = activeIndices[aj]
    cov = 0
    for (每帧 f) {
      cov += (f.amp[si] - mean[si]) * (f.amp[sj] - mean[sj])
    }
    cov /= (nFrames - 1)
    r = cov / (std[si] * std[sj])
    matrix[ai * n + aj] = r
    matrix[aj * n + ai] = r
  }
}
```

### 可视化渲染

```javascript
// 热力图渲染（降采样到终端宽度）
function renderHeatmap(corr, width) {
  maxCols = min(n, width - 8)
  step = ceil(n / maxCols)
  displayN = ceil(n / step)
  
  for (i = 0; i < displayN; i++) {
    for (j = 0; j < displayN; j++) {
      val = abs(matrix[i*step * n + j*step])
      level = floor(val * 10)  // 0-10 强度级别
      ch = HEAT[level]         // Unicode 块字符
      
      if (val > CORR_THRESHOLD) {
        使用黄色高亮
      }
    }
  }
}

// 频谱渲染（按人员着色）
function renderSpectrum(window, personGroups, activeIndices) {
  // 构建子载波到人员的映射
  scToPerson = new Int8Array(nSc).fill(-1)
  for (每个人员 p) {
    for (每个图索引 graphIdx of personGroups[p]) {
      scToPerson[activeIndices[graphIdx]] = p
    }
  }
  
  // 渲染幅度条
  for (每个子载波 i) {
    level = floor((amp[i] / maxAmp) * 7.99)
    ch = BARS[level]
    if (scToPerson[i] >= 0) {
      使用 PERSON_COLORS[scToPerson[i]] 着色
    }
  }
}
```

## 关键代码路径与文件引用

### 本文件关键函数

| 函数/类 | 行号 | 职责 |
|---------|------|------|
| `SubcarrierWindow` | 85-161 | 滑动窗口管理和相关性计算 |
| `WeightedGraph` | 166-219 | 加权无向图实现 |
| `stoerWagner()` | 221-287 | Stoer-Wagner 最小割算法 |
| `separatePersons()` | 289-312 | 迭代分割直到达到阈值 |
| `renderHeatmap()` | 322-361 | 相关性热力图 ASCII 渲染 |
| `renderSpectrum()` | 366-421 | 频谱条和人员着色 |
| `renderClusters()` | 426-461 | 人员聚类统计 |
| `render()` | 493-537 | 主渲染函数，组合所有视图 |
| `startLive()` | 576-604 | UDP 实时模式 |
| `startReplay()` | 609-665 | 录制文件回放模式 |

### 协议与格式

- **UDP 数据包**: ADR-018 二进制格式（magic 0xC5110001）
- **录制文件**: `.csi.jsonl`（JSON Lines 格式）
- **IQ Hex 解析**: 4 字符/子载波（2 hex I + 2 hex Q）

### 相关 ADR

- **ADR-075**: `docs/adr/ADR-075-mincut-person-separation.md` - 本脚本的理论基础
- **ADR-018**: `docs/adr/ADR-018-esp32-dev-implementation.md` - 数据包格式

### 相关脚本

- `scripts/mincut-person-counter.js` - 生产环境的人计数器（使用相同算法）
- `scripts/seed_csi_bridge.py` - 将校正后的人计数发送到 Seed

## 依赖与外部交互

### Node.js 内置模块
```javascript
const dgram = require('dgram')      // UDP socket
const fs = require('fs')            // 文件系统
const readline = require('readline') // 逐行读取 JSONL
const { parseArgs } = require('util') // CLI 参数解析
```

### 外部依赖
- **无外部 npm 依赖** - 纯 Node.js 标准库实现

### 系统交互

```
模式 1: 实时 UDP
┌─────────────┐     UDP Port 5006     ┌─────────────────────┐
│ ESP32 Node  │ ─────────────────────> │ csi-graph-visualizer │
│ (CSI data)  │   ADR-018 binary       │     .js             │
└─────────────┘                        └──────────┬──────────┘
                                                  │
                                                  v
                                        ┌─────────────────┐
                                        │ Terminal ASCII  │
                                        │ Visualization   │
                                        └─────────────────┘

模式 2: 录制回放
┌─────────────────┐                    ┌─────────────────────┐
│ *.csi.jsonl     │ ─────────────────> │ csi-graph-visualizer │
│ (recorded data) │   File read        │     .js             │
└─────────────────┘                    └──────────┬──────────┘
                                                  │
                                                  v
                                        ┌─────────────────┐
                                        │ Terminal ASCII  │
                                        │ Visualization   │
                                        └─────────────────┘
```

### CLI 参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--port` | 5006 | UDP 监听端口 |
| `--replay` | - | 回放文件路径 |
| `--interval` | 2000 | 渲染间隔（毫秒） |
| `--window` | 2000 | 滑动窗口大小（毫秒） |
| `--mode` | all | 视图模式 |
| `--node` | 0 | 目标节点 ID（0=所有） |
| `--corr-threshold` | 0.3 | 相关性图边阈值 |
| `--cut-threshold` | 2.0 | 最小割分割阈值 |
| `--var-floor` | 0.5 | 活跃子载波方差下限 |
| `--width` | 80 | 终端宽度 |

## 风险、边界与改进建议

### 已知风险

1. **相关系数计算开销**
   - 64 子载波需要计算 2016 对相关系数
   - 每帧 O(n²) 复杂度，高帧率时可能延迟
   - 缓解: 使用 Float64Array 和优化循环

2. **Stoer-Wagner 数值稳定性**
   - 浮点精度可能导致割权重计算误差
   - 极端情况下可能产生空分割
   - 缓解: 检查分割非空后再递归

3. **终端显示限制**
   - 标准终端 80x24 无法显示完整 64x64 热力图
   - 降采样导致细节丢失
   - 缓解: 提供 `--width` 参数适应大屏

4. **颜色支持依赖**
   - ANSI 颜色代码在不支持终端显示为乱码
   - Windows CMD 默认不支持 256 色
   - 缓解: 可添加 `--no-color` 选项

### 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 最小窗口帧数 | 5 帧 | 少于 5 帧无法计算相关性 |
| 活跃子载波 | ≥ 2 | 少于 2 个无法构建图 |
| 最大人员数 | 8 | PERSON_COLORS 数组长度限制 |
| 递归深度 | 3 | 2³ = 8 人员，防止栈溢出 |
| UDP 包大小 | 4096 | 与 ESP32 发送大小匹配 |

### 改进建议

1. **性能优化**
   ```javascript
   // 使用 Web Workers 进行相关性计算
   // 避免阻塞主线程
   const worker = new Worker('./correlation-worker.js')
   ```

2. **交互功能**
   ```javascript
   // 添加键盘控制
   // 'q' - 退出
   // 'p' - 暂停/继续
   // 's' - 保存当前帧为图片
   // '1-9' - 切换阈值
   ```

3. **Web 界面**
   - 使用 Canvas 或 WebGL 渲染热力图
   - 支持缩放和平移
   - 实时折线图显示人员数量变化

4. **数据导出**
   ```javascript
   // 添加 --export 选项
   // 导出分割结果到 JSON
   // 用于后续分析和验证
   ```

5. **算法增强**
   - 实现谱聚类作为对比
   - 添加时序一致性约束（避免人员数跳变）
   - 支持多节点联合分割

6. **配置持久化**
   ```javascript
   // 支持 .csi-visualizerrc 配置文件
   // 保存常用阈值设置
   ```

### 测试建议

```bash
# 使用录制文件测试
node scripts/csi-graph-visualizer.js \
  --replay data/recordings/pretrain-1775182186.csi.jsonl \
  --mode heatmap \
  --interval 1000

# 实时模式测试（需要 ESP32）
node scripts/csi-graph-visualizer.js --port 5006 --width 120

# 不同阈值对比
node scripts/csi-graph-visualizer.js --replay FILE --corr-threshold 0.5
node scripts/csi-graph-visualizer.js --replay FILE --cut-threshold 1.5
```

### 算法验证

```javascript
// 单元测试: Stoer-Wagner 正确性
function testStoerWagner() {
  // 构建已知割的测试图
  // 4 个节点，边: 0-1(3), 0-2(1), 1-2(3), 2-3(2)
  // 最小割应为 2（分割 {0,1,2} | {3}）
  const g = new WeightedGraph(4)
  g.addEdge(0, 1, 3)
  g.addEdge(0, 2, 1)
  g.addEdge(1, 2, 3)
  g.addEdge(2, 3, 2)
  
  const result = stoerWagner(g)
  assert(result.minCutValue === 2)
  assert(result.partition[1].includes(3))
}
```

---

**研究日期**: 2026-04-05  
**文件版本**: 基于仓库 HEAD  
**相关 ADR**: ADR-075, ADR-018  
**算法参考**: Stoer & Wagner (1997) "A Simple Min-Cut Algorithm"
