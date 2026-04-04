# Intelligence Layer (ADR-050) 深度研究

## 场景与职责

`intelligence.cjs` 是 Claude Flow V3 的智能层实现(ADR-050)，通过 PageRank 算法为记忆条目排序，实现任务与相关模式的智能匹配。该模块关闭智能循环，将 PageRank 排名的记忆集成到钩子系统中，为 Claude Code 提供上下文感知的决策支持。

**核心职责：**
- 初始化时从记忆文件构建图结构并计算 PageRank
- 根据用户提示匹配最相关的记忆模式
- 记录编辑和任务反馈，优化模式置信度
- 会话结束时整合洞察，重建图结构
- 提供诊断统计和趋势分析

## 功能点目的

### 1. 图初始化 (init)
**目的：** 构建记忆图并计算 PageRank
**预算：** <200ms
**流程：**
1. 检查 graph-state.json 是否新鲜(60秒内)
2. 如存储为空，从 MEMORY.md 文件引导
3. 构建节点(记忆条目 → 节点属性)
4. 构建边(时间边 + 相似边)
5. 计算 PageRank(阻尼 0.85, 最大 30 迭代)
6. 写入 graph-state.json 和 ranked-context.json

### 2. 上下文获取 (getContext)
**目的：** 根据提示获取相关记忆上下文
**预算：** <15ms
**流程：**
1. 读取 ranked-context.json
2. 对提示进行分词和三元组提取
3. 计算与每个条目的 Jaccard 相似度
4. 综合评分 = 0.6 * 内容匹配 + 0.4 * PageRank
5. 返回前 5 个匹配项的格式化输出
6. 更新 session 中的 lastMatchedPatterns

### 3. 编辑记录 (recordEdit)
**目的：** 记录文件编辑用于后续洞察生成
**预算：** <2ms
**实现：** 追加到 pending-insights.jsonl

### 4. 反馈处理 (feedback)
**目的：** 根据任务结果调整模式置信度
**预算：** <10ms
**机制：**
- 成功：置信度 +0.05
- 失败：置信度 -0.02
- 同时更新 graph-state 和 ranked-context

### 5. 洞察整合 (consolidate)
**目的：** 会话结束时处理累积的洞察
**预算：** <500ms
**流程：**
1. 处理 pending-insights.jsonl
2. 为频繁编辑的文件(≥3次)生成洞察条目
3. 应用置信度衰减(24小时未访问)
4. 重建边和重新计算 PageRank
5. 保存快照用于趋势追踪

### 6. 统计报告 (stats)
**目的：** 诊断智能系统健康状态
**输出：**
- 图统计(节点数、边数、密度)
- 置信度分布(最小、最大、平均、中位数)
- 访问统计(总访问、已访问模式数)
- PageRank 统计(总和、最高节点)
- 边类型分布
- 增量变化(与上次快照对比)
- 趋势分析(多快照方向)

## 具体技术实现

### 核心算法

#### PageRank 计算
```javascript
function computePageRank(nodes, edges, damping = 0.85, maxIter = 30) {
  const ids = Object.keys(nodes);
  const n = ids.length;
  
  // 构建邻接表
  const outLinks = {}, inLinks = {};
  for (const id of ids) { outLinks[id] = []; inLinks[id] = []; }
  for (const edge of edges) {
    outLinks[edge.sourceId].push(edge.targetId);
    inLinks[edge.targetId].push(edge.sourceId);
  }
  
  // 初始化排名
  const ranks = {};
  for (const id of ids) ranks[id] = 1 / n;
  
  // 幂迭代
  for (let iter = 0; iter < maxIter; iter++) {
    const newRanks = {};
    let diff = 0;
    
    // 收集悬挂节点排名
    let danglingSum = 0;
    for (const id of ids) {
      if (outLinks[id].length === 0) danglingSum += ranks[id];
    }
    
    for (const id of ids) {
      let sum = 0;
      for (const src of inLinks[id]) {
        const outCount = outLinks[src].length;
        if (outCount > 0) sum += ranks[src] / outCount;
      }
      // 阻尼 + 悬挂分布 + 随机跳转
      newRanks[id] = (1 - damping) / n + damping * (sum + danglingSum / n);
      diff += Math.abs(newRanks[id] - ranks[id]);
    }
    
    for (const id of ids) ranks[id] = newRanks[id];
    if (diff < 1e-6) break;  // 收敛
  }
  
  return ranks;
}
```

#### 边构建
```javascript
function buildEdges(entries) {
  const edges = [];
  
  // 1. 时间边：同一 sourceFile 的条目按顺序连接
  const byFile = groupBy(entries, e => e.metadata?.sourceFile);
  for (const file of Object.keys(byFile)) {
    const group = byFile[file];
    for (let i = 0; i < group.length - 1; i++) {
      edges.push({
        sourceId: group[i].id,
        targetId: group[i + 1].id,
        type: 'temporal',
        weight: 0.5,
      });
    }
  }
  
  // 2. 相似边：同一类别内 Jaccard > 0.3 的条目
  const byCategory = groupBy(entries, e => e.namespace || e.type);
  for (const cat of Object.keys(byCategory)) {
    const group = byCategory[cat];
    for (let i = 0; i < group.length; i++) {
      const triA = trigrams(tokenize(group[i].content));
      for (let j = i + 1; j < group.length; j++) {
        const triB = trigrams(tokenize(group[j].content));
        const sim = jaccardSimilarity(triA, triB);
        if (sim > 0.3) {
          edges.push({
            sourceId: group[i].id,
            targetId: group[j].id,
            type: 'similar',
            weight: sim,
          });
        }
      }
    }
  }
  
  return edges;
}
```

#### 文本相似度
```javascript
function tokenize(text) {
  return text.toLowerCase()
    .replace(/[^a-z0-9\s-]/g, ' ')
    .split(/\s+/)
    .filter(w => w.length > 2 && !STOP_WORDS.has(w));
}

function trigrams(words) {
  const t = new Set();
  for (const w of words) {
    for (let i = 0; i <= w.length - 3; i++) {
      t.add(w.slice(i, i + 3));
    }
  }
  return t;
}

function jaccardSimilarity(setA, setB) {
  if (setA.size === 0 && setB.size === 0) return 0;
  let intersection = 0;
  for (const item of setA) {
    if (setB.has(item)) intersection++;
  }
  return intersection / (setA.size + setB.size - intersection);
}
```

### 数据结构

#### 节点结构
```javascript
{
  id: string,
  category: string,      // namespace 或 type
  confidence: number,    // 0-1，默认 0.5
  accessCount: number,   // 访问次数
  createdAt: number,     // 创建时间戳
}
```

#### 边结构
```javascript
{
  sourceId: string,
  targetId: string,
  type: 'temporal' | 'similar',
  weight: number,        // temporal: 0.5, similar: Jaccard 相似度
}
```

#### 排名条目结构
```javascript
{
  id: string,
  content: string,
  summary: string,
  category: string,
  confidence: number,
  pageRank: number,
  accessCount: number,
  words: string[],       // 分词结果(缓存)
}
```

### 文件布局

```
.claude-flow/data/
├── auto-memory-store.json     # 原始记忆条目
├── graph-state.json           # 图结构 + PageRank
├── ranked-context.json        # 预计算的排名条目
├── pending-insights.jsonl     # 追加式编辑/任务日志
└── intelligence-snapshot.json # 历史快照(最多50个)
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/intelligence.cjs`
- **数据目录：** `.claude-flow/data/`
- **会话目录：** `.claude-flow/sessions/`

### 调用关系
```
hook-handler.cjs
  ├── session-restore
  │   └── intelligence.init()
  ├── route
  │   └── intelligence.getContext(prompt)
  ├── post-edit
  │   └── intelligence.recordEdit(file)
  ├── post-task
  │   └── intelligence.feedback(true)
  └── session-end
      └── intelligence.consolidate()

CLI Usage:
  node intelligence.cjs init
  node intelligence.cjs stats [--json]
  node intelligence.cjs consolidate
```

### 数据流
```
MEMORY.md / auto-memory-store.json
  └── init()
      ├── buildEdges() ──> temporal + similar edges
      ├── computePageRank() ──> pageRanks
      └── writeJSON() ──> graph-state.json + ranked-context.json

User Prompt
  └── getContext()
      ├── tokenize() + trigrams()
      ├── jaccardSimilarity() with each entry
      └── return top-5 formatted

Edit/Task Events
  └── recordEdit() / feedback()
      └── append ──> pending-insights.jsonl

Session End
  └── consolidate()
      ├── read pending-insights.jsonl
      ├── generate insight entries (3+ edits)
      ├── apply confidence decay
      ├── rebuild edges + recompute PageRank
      └── saveSnapshot()
```

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `node` | CommonJS 执行环境 | 是 |
| `fs` | 文件系统操作 | 是 |
| `path` | 路径处理 | 是 |
| `os` | 用户主目录 | 是(引导时) |

### 被依赖方
- `hook-handler.cjs` - 主要调用者
- 手动 CLI 使用

## 风险、边界与改进建议

### 已知风险

1. **内存占用**
   - 所有条目加载到内存进行 PageRank 计算
   - 大规模记忆可能导致内存压力
   - **缓解：** 实现分页或采样机制

2. **图构建复杂度**
   - 相似边构建为 O(n²) 复杂度
   - 条目增多时性能下降
   - **缓解：** 使用 LSH 或 HNSW 近似相似度

3. **文件损坏**
   - JSON 文件损坏会导致初始化失败
   - **缓解：** 备份机制和损坏检测

4. **并发访问**
   - 无文件锁，多实例可能冲突
   - **缓解：** 使用原子写入或文件锁

### 边界条件

| 场景 | 行为 |
|------|------|
| 存储为空 | 从 MEMORY.md 文件引导 |
| 图状态新鲜(<60s) | 返回缓存命中，跳过重建 |
| 无匹配条目 | getContext 返回 null |
| pending-insights 为空 | consolidate 跳过洞察生成 |
| 文件不存在 | 创建新文件 |
| 快照超过50个 | 保留最近50个 |

### 改进建议

1. **增量 PageRank**
   ```javascript
   // 只更新变化的节点，而非全量重算
   function incrementalPageRank(nodes, edges, changedNodeIds) {
     // 仅对受影响节点进行局部迭代
   }
   ```

2. **并行相似度计算**
   ```javascript
   // 使用 Worker Threads 并行计算相似边
   const { Worker } = require('worker_threads');
   ```

3. **持久化存储**
   ```javascript
   // 使用 SQLite 替代 JSON 文件
   const sqlite3 = require('better-sqlite3');
   ```

4. **向量索引**
   ```javascript
   // 集成 HNSW 进行快速相似度搜索
   const hnsw = require('hnswlib-node');
   ```

5. **配置化参数**
   ```javascript
   // 从配置文件读取
   const config = {
     damping: 0.85,
     maxIter: 30,
     similarityThreshold: 0.3,
     topK: 5,
   };
   ```

6. **可视化**
   ```javascript
   // 生成图可视化
   function exportGraphviz() {
     return `digraph G { ${edges.map(e => 
       `"${e.sourceId}" -> "${e.targetId}"`
     ).join(';')} }`;
   }
   ```

### 性能特征

- **init()：** ~100-500ms (取决于条目数)
- **getContext()：** ~5-15ms
- **recordEdit()：** ~1-2ms
- **consolidate()：** ~200-500ms
- **内存：** 与条目数成正比

### 调试建议

```bash
# 初始化并查看统计
node .claude/helpers/intelligence.cjs init
node .claude/helpers/intelligence.cjs stats

# 查看图结构
cat .claude-flow/data/graph-state.json | jq '.nodes | length'
cat .claude-flow/data/graph-state.json | jq '.edges | length'

# 查看排名上下文
cat .claude-flow/data/ranked-context.json | jq '.entries[0:3]'

# 查看待处理洞察
wc -l .claude-flow/data/pending-insights.jsonl
```
