# .claude/helpers 目录深度研究文档

**研究范围**: `.claude/helpers/` 目录下的 41 个脚本/程序文件  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-04  
**文档版本**: v1.0

---

## 1. 场景与职责

### 1.1 整体定位

`.claude/helpers/` 是 **Claude Flow V3** 开发框架的核心辅助脚本集合，作为 Claude Code 编辑器与项目开发流程之间的中间层，提供以下核心能力：

- **Hook 系统执行器**: 响应 Claude Code 的生命周期事件（SessionStart/SessionEnd/PreToolUse/PostToolUse 等）
- **Swarm 协调基础设施**: 多 Agent 协作的消息传递、共识达成、任务交接
- **学习记忆系统**: 基于 HNSW 索引的模式存储、检索与优化
- **进度度量追踪**: V3 开发进度、安全 CVE、DDD 实现、性能基准的实时监控
- **状态可视化**: 终端状态栏生成与实时系统状态展示

### 1.2 使用场景

| 场景 | 触发方式 | 核心脚本 |
|------|----------|----------|
| 会话开始 | Claude Code 自动触发 | `hook-handler.cjs session-restore`, `auto-memory-hook.mjs import` |
| 用户输入路由 | 每次用户提交 Prompt | `hook-handler.cjs route` |
| 文件编辑前 | Write/Edit 工具前 | `guidance-hooks.sh pre-edit` |
| 文件编辑后 | Write/Edit 工具后 | `hook-handler.cjs post-edit` |
| Bash 执行前 | Bash 工具前 | `hook-handler.cjs pre-bash` |
| 会话结束 | SessionEnd/Stop 触发 | `hook-handler.cjs session-end`, `auto-memory-hook.mjs sync` |
| 状态栏渲染 | 终端 PS1/RPROMPT 定时刷新 | `statusline.cjs` |
| 后台监控 | Daemon 定时执行 | `swarm-monitor.sh`, `worker-manager.sh` |

### 1.3 架构角色

```
┌─────────────────────────────────────────────────────────────────┐
│                        Claude Code Editor                        │
└────────────────────┬────────────────────────────────────────────┘
                     │ settings.json hooks
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                     .claude/helpers/                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Hook Handler │  │ Statusline   │  │ Background Workers   │  │
│  │ hook-handler │  │ statusline   │  │ worker-manager.sh    │  │
│  │ .cjs         │  │ .cjs         │  │ swarm-monitor.sh     │  │
│  └──────┬───────┘  └──────────────┘  └──────────────────────┘  │
│         │                                                        │
│  ┌──────▼───────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Intelligence │  │ Learning     │  │ Swarm Comms          │  │
│  │ intelligence │  │ learning-    │  │ swarm-hooks.sh       │  │
│  │ .cjs         │  │ service.mjs  │  │ swarm-comms.sh       │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│              .claude-flow/ (数据与状态持久化)                     │
│  metrics/, security/, learning/, data/, swarm/                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能分类矩阵

| 类别 | 功能点 | 目的 | 关键文件 |
|------|--------|------|----------|
| **Hook 系统** | 生命周期管理 | 在 Claude Code 关键节点插入自定义逻辑 | `hook-handler.cjs`, `guidance-hooks.sh` |
| | 任务路由 | 根据用户输入智能路由到不同 Agent | `router.js`, `hook-handler.cjs route` |
| | 安全检查 | 拦截危险命令、敏感文件操作 | `security-scanner.sh`, `hook-handler.cjs pre-bash` |
| **Swarm 协调** | Agent 消息传递 | 支持点对点、广播、优先级队列 | `swarm-hooks.sh`, `swarm-comms.sh` |
| | 共识达成 | 多 Agent 投票决策机制 | `swarm-hooks.sh consensus` |
| | 任务交接 | Agent 间上下文传递与任务转移 | `swarm-hooks.sh handoff` |
| **学习记忆** | 模式存储 | 存储代码模式与解决策略 | `learning-service.mjs`, `learning-hooks.sh` |
| | HNSW 检索 | 快速相似模式检索（目标 <1ms） | `learning-service.mjs` HNSWIndex |
| | 智能整合 | Session 结束时的模式去重与优化 | `learning-service.mjs consolidate()` |
| | 自动记忆桥接 | 与 MEMORY.md 双向同步 | `auto-memory-hook.mjs` |
| **进度追踪** | DDD 进度 | 统计领域驱动设计实现进度 | `ddd-tracker.sh` |
| | ADR 合规 | 检查架构决策记录实施状态 | `adr-compliance.sh` |
| | 安全审计 | CVE 修复状态跟踪 | `security-scanner.sh` |
| | 性能基准 | Flash Attention、内存优化度量 | `perf-worker.sh` |
| **状态展示** | 状态栏生成 | 实时多维度状态可视化 | `statusline.cjs`, `statusline.js` |
| | 快速状态 | 简洁的进度概览 | `v3-quick-status.sh` |
| **开发工具** | V3 主控 | 统一入口管理所有 V3 操作 | `v3.sh` |
| | 配置验证 | 环境完整性检查 | `validate-v3-config.sh` |
| | 检查点管理 | Git 检查点创建与回滚 | `checkpoint-manager.sh`, `standard-checkpoint-hooks.sh` |
| | 自动提交 | 自动 git add/commit/push | `auto-commit.sh` |
| **后台服务** | Worker 管理 | 定时任务调度（性能、健康、学习等） | `worker-manager.sh` |
| | Daemon 管理 | 守护进程生命周期管理 | `daemon-manager.sh` |
| | Swarm 监控 | 进程级 Swarm 活动检测 | `swarm-monitor.sh` |

### 2.2 核心功能详解

#### 2.2.1 Intelligence Layer (ADR-050)

**目的**: 实现 PageRank 算法的记忆排名系统，让 Claude Code 能根据历史模式智能推荐

**核心机制**:
- 从 `auto-memory-store.json` 加载记忆条目
- 构建图结构：节点=记忆条目，边=时间关系/相似关系
- 使用 Jaccard 相似度（基于 trigram）计算文本相似性
- PageRank 迭代计算（阻尼系数 0.85，最大 30 次迭代）
- 生成 `ranked-context.json` 供快速查询

**数据流**:
```
MEMORY.md / auto-memory files → bootstrapFromMemoryFiles() → 
auto-memory-store.json → init() → graph-state.json + ranked-context.json
```

#### 2.2.2 Learning Service (HNSW 索引)

**目的**: 提供高性能的向量相似度搜索，支持模式学习

**技术参数**:
- 向量维度: 384 (MiniLM-L6)
- HNSW 参数: M=16, efConstruction=200, efSearch=100
- 距离度量: Cosine Similarity
- 性能目标: 搜索 <1ms，嵌入生成 <10ms

**双存储架构**:
- **Short-term patterns**: 24h 生命周期，最大 500 条，session 级别
- **Long-term patterns**: 30天+ 生命周期，最大 2000 条，跨 session
- 晋升条件: usage_count >= 3 且 quality >= 0.6

#### 2.2.3 Swarm Communications

**目的**: 支持多 Agent 协作的底层通信基础设施

**通信原语**:
- `send`: 点对点消息
- `broadcast`: 全 Agent 广播
- `consensus`: 投票决策（带超时自动解决）
- `handoff`: 任务交接（带上下文传递）

**优化特性**:
- 非阻塞消息队列（基于文件系统）
- 批量处理（BATCH_SIZE=10）
- 优先级分级（Critical/High/Normal/Low）
- 连接池复用

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 Session 生命周期流程

```
SessionStart
├── hook-handler.cjs session-restore
│   ├── session.js restore()           # 恢复 session 状态
│   └── intelligence.cjs init()        # 构建 PageRank 图
├── auto-memory-hook.mjs import        # 导入记忆到 backend
│   ├── 读取 config.yaml
│   ├── 初始化 JsonFileBackend
│   └── 调用 AutoMemoryBridge.importFromAutoMemory()
└── 输出: 恢复的状态 + 智能上下文

SessionEnd / Stop
├── hook-handler.cjs session-end
│   ├── intelligence.cjs consolidate() # 整合洞察，重建图
│   └── session.js end()               # 归档 session
└── auto-memory-hook.mjs sync          # 同步回 MEMORY.md
    └── 调用 AutoMemoryBridge.syncToAutoMemory()
```

#### 3.1.2 任务路由流程

```
UserPromptSubmit
└── hook-handler.cjs route
    ├── intelligence.cjs getContext(prompt)  # 获取相关记忆
    │   ├── 读取 ranked-context.json
    │   ├── trigram 分词 + Jaccard 相似度
    │   └── 返回 Top-5 相关模式
    ├── router.js routeTask(prompt)          # 关键词匹配
    │   ├── 正则匹配 TASK_PATTERNS
    │   └── 返回推荐 Agent + 置信度
    └── 格式化输出（供 Claude Code 显示）
```

#### 3.1.3 后台 Worker 调度流程

```
worker-manager.sh (daemon 模式)
├── 每 60s 触发一次 run_all_workers()
├── 并行启动（非阻塞）:
│   ├── perf-worker.sh:300s        → 性能基准
│   ├── health-monitor.sh:300s     → 系统健康
│   ├── pattern-consolidator.sh:900s → 模式去重
│   ├── ddd-tracker.sh:600s        → DDD 进度
│   ├── adr-compliance.sh:900s     → ADR 合规
│   ├── security-scanner.sh:1800s  → 安全扫描
│   └── learning-optimizer.sh:1800s → 学习优化
└── 每个 worker 内部有 should_run() 节流控制
```

### 3.2 关键数据结构

#### 3.2.1 Intelligence Graph Schema

```typescript
// graph-state.json
{
  version: 1,
  updatedAt: number,
  nodeCount: number,
  nodes: {
    [id: string]: {
      id: string,
      category: string,      // namespace 或 type
      confidence: number,    // 0-1
      accessCount: number,
      createdAt: number
    }
  },
  edges: [
    {
      sourceId: string,
      targetId: string,
      type: 'temporal' | 'similar',
      weight: number
    }
  ],
  pageRanks: {
    [id: string]: number    // PageRank 得分
  }
}

// ranked-context.json
{
  version: 1,
  computedAt: number,
  entries: [
    {
      id: string,
      content: string,
      summary: string,
      category: string,
      confidence: number,
      pageRank: number,
      accessCount: number,
      words: string[]        // 分词结果（缓存）
    }
  ]
}
```

#### 3.2.2 Learning Service DB Schema

```sql
-- patterns.db (SQLite)

-- 短期模式（session 级别）
CREATE TABLE short_term_patterns (
  id TEXT PRIMARY KEY,
  strategy TEXT NOT NULL,
  domain TEXT DEFAULT 'general',
  embedding BLOB NOT NULL,      -- Float32Array (384维)
  quality REAL DEFAULT 0.5,
  usage_count INTEGER DEFAULT 0,
  success_count INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  session_id TEXT,
  trajectory_id TEXT,
  metadata TEXT                 -- JSON
);

-- 长期模式（跨 session）
CREATE TABLE long_term_patterns (
  id TEXT PRIMARY KEY,
  strategy TEXT NOT NULL,
  domain TEXT DEFAULT 'general',
  embedding BLOB NOT NULL,
  quality REAL DEFAULT 0.5,
  usage_count INTEGER DEFAULT 0,
  success_count INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  promoted_at INTEGER,
  source_pattern_id TEXT,
  quality_history TEXT,
  metadata TEXT
);

-- HNSW 索引元数据
CREATE TABLE hnsw_index (
  id INTEGER PRIMARY KEY,
  pattern_type TEXT NOT NULL,
  pattern_id TEXT NOT NULL,
  vector_id INTEGER NOT NULL,
  created_at INTEGER NOT NULL
);

-- 学习轨迹
CREATE TABLE trajectories (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL,
  domain TEXT DEFAULT 'general',
  steps TEXT NOT NULL,          -- JSON
  quality_score REAL,
  verdict TEXT,
  started_at INTEGER NOT NULL,
  ended_at INTEGER,
  distilled_pattern_id TEXT
);
```

#### 3.2.3 Swarm Message Schema

```typescript
// $SWARM_DIR/messages/<msg_id>.json
{
  id: string,           // msg_<timestamp>_<random>
  from: string,         // AGENT_ID
  fromName: string,     // AGENT_NAME
  to: string,           // agent_id 或 * (广播)
  type: 'context' | 'result' | 'consensus' | 'handoff' | 'event',
  content: string,      // 消息内容
  priority: 'critical' | 'high' | 'normal' | 'low',
  timestamp: number,
  read: boolean
}

// $SWARM_DIR/consensus/<cons_id>.json
{
  id: string,
  initiator: string,
  initiatorName: string,
  question: string,
  options: string[],
  votes: { [agentId: string]: string },
  deadline: number,     // Unix timestamp
  status: 'pending' | 'resolved',
  result?: {
    winner: string,
    confidence: number,
    totalVotes: number
  }
}

// $SWARM_DIR/handoffs/<ho_id>.json
{
  id: string,
  fromAgent: string,
  fromAgentName: string,
  toAgent: string,
  description: string,
  context: {
    filesModified: string[],
    patternsUsed: string[],
    decisions: string[],
    blockers: string[],
    nextSteps: string[]
  },
  status: 'pending' | 'accepted' | 'completed',
  timestamp: number,
  acceptedAt?: number,
  completedAt?: number,
  result?: any
}
```

### 3.3 协议与命令

#### 3.3.1 Hook Handler CLI 协议

```bash
# 命令格式
node hook-handler.cjs <command> [args...]

# 支持的命令
route              # 任务路由（从 PROMPT 环境变量读取输入）
pre-bash           # Bash 执行前安全检查
post-edit          # 编辑后记录（更新 metrics）
session-restore    # Session 开始/恢复
session-end        # Session 结束
pre-task           # 任务开始前
post-task          # 任务完成后
stats              # 输出 intelligence 统计

# 环境变量依赖
PROMPT              # 当前用户输入
TOOL_INPUT_command  # 工具输入（fallback）
TOOL_INPUT_file_path # 编辑的文件路径
```

#### 3.3.2 Swarm Hooks CLI 协议

```bash
# 消息传递
./swarm-hooks.sh send <to> <content> [type] [priority]
./swarm-hooks.sh messages [limit] [type]
./swarm-hooks.sh broadcast <content>

# 模式广播
./swarm-hooks.sh broadcast-pattern <strategy> [domain] [quality]
./swarm-hooks.sh patterns [domain] [min-quality] [limit]
./swarm-hooks.sh import-pattern <broadcast-id>

# 共识
./swarm-hooks.sh consensus <question> <options> [timeout_ms]
./swarm-hooks.sh vote <consensus-id> <vote>
./swarm-hooks.sh resolve-consensus <consensus-id>
./swarm-hooks.sh consensus-status [consensus-id]

# 任务交接
./swarm-hooks.sh handoff <to-agent> <description> [context-json]
./swarm-hooks.sh accept-handoff <handoff-id>
./swarm-hooks.sh complete-handoff <handoff-id> [result-json]
./swarm-hooks.sh pending-handoffs

# 状态
./swarm-hooks.sh agents      # 列出注册 Agent
./swarm-hooks.sh stats       # Swarm 统计
```

#### 3.3.3 Learning Service CLI 协议

```bash
# 初始化
node learning-service.mjs init [session-id]

# 模式操作
node learning-service.mjs store <strategy> <domain> [quality]
node learning-service.mjs search <query> [k]
node learning-service.mjs record-usage <pattern-id> [success]

# 会话管理
node learning-service.mjs consolidate
node learning-service.mjs export

# 统计
node learning-service.mjs stats
node learning-service.mjs benchmark
```

### 3.4 配置协议

#### 3.4.1 settings.json Hook 配置

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/hook-handler.cjs\" pre-bash",
        "timeout": 5000
      }]
    }],
    "PostToolUse": [{
      "matcher": "Write|Edit|MultiEdit",
      "hooks": [{
        "type": "command",
        "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/hook-handler.cjs\" post-edit",
        "timeout": 10000
      }]
    }],
    "UserPromptSubmit": [{
      "hooks": [{
        "type": "command",
        "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/hook-handler.cjs\" route",
        "timeout": 10000
      }]
    }],
    "SessionStart": [{
      "hooks": [
        {
          "type": "command",
          "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/hook-handler.cjs\" session-restore",
          "timeout": 15000
        },
        {
          "type": "command",
          "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/auto-memory-hook.mjs\" import",
          "timeout": 8000
        }
      ]
    }],
    "SessionEnd": [{
      "hooks": [{
        "type": "command",
        "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/hook-handler.cjs\" session-end",
        "timeout": 10000
      }]
    }],
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/auto-memory-hook.mjs\" sync",
        "timeout": 10000
      }]
    }]
  },
  "statusLine": {
    "type": "command",
    "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/statusline.cjs\""
  }
}
```

#### 3.4.2 config.yaml 运行时配置

```yaml
version: "3.0.0"

swarm:
  topology: hierarchical-mesh
  maxAgents: 15
  autoScale: true
  coordinationStrategy: consensus

memory:
  backend: hybrid
  enableHNSW: true
  persistPath: .claude-flow/data
  cacheSize: 100
  learningBridge:
    enabled: true
    sonaMode: balanced
    confidenceDecayRate: 0.005
    accessBoostAmount: 0.03
    consolidationThreshold: 10
  memoryGraph:
    enabled: true
    pageRankDamping: 0.85
    maxNodes: 5000
    similarityThreshold: 0.8
  agentScopes:
    enabled: true
    defaultScope: project

neural:
  enabled: true
  modelPath: .claude-flow/neural

hooks:
  enabled: true
  autoExecute: true

mcp:
  autoStart: false
  port: 3000
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心入口文件

| 文件 | 职责 | 被调用方 |
|------|------|----------|
| `hook-handler.cjs` | Hook 系统中央调度器 | settings.json 所有 hooks |
| `statusline.cjs` | 状态栏生成（优化版） | settings.json statusLine |
| `v3.sh` | V3 主控 CLI | 开发者手动调用 |
| `worker-manager.sh` | 后台 Worker 调度 | daemon-manager.sh |

### 4.2 功能模块文件

| 模块 | 主文件 | 辅助文件 |
|------|--------|----------|
| **Intelligence** | `intelligence.cjs` | - |
| **Learning** | `learning-service.mjs` | `learning-hooks.sh`, `learning-optimizer.sh` |
| **Swarm** | `swarm-hooks.sh` | `swarm-comms.sh`, `swarm-monitor.sh` |
| **Memory** | `auto-memory-hook.mjs` | `memory.js` |
| **Metrics** | `metrics-db.mjs` | `update-v3-progress.sh`, `sync-v3-metrics.sh` |
| **Security** | `security-scanner.sh` | - |
| **DDD** | `ddd-tracker.sh` | - |
| **ADR** | `adr-compliance.sh` | - |
| **Checkpoint** | `checkpoint-manager.sh` | `standard-checkpoint-hooks.sh` |
| **Git** | `auto-commit.sh` | `github-safe.js`, `github-setup.sh` |

### 4.3 关键代码片段

#### 4.3.1 PageRank 计算 (intelligence.cjs:109-157)

```javascript
function computePageRank(nodes, edges, damping, maxIter) {
  damping = damping || 0.85;
  maxIter = maxIter || 30;

  const ids = Object.keys(nodes);
  const n = ids.length;
  if (n === 0) return {};

  // Build adjacency
  const outLinks = {};
  const inLinks = {};
  for (const id of ids) { outLinks[id] = []; inLinks[id] = []; }
  for (const edge of edges) {
    if (outLinks[edge.sourceId]) outLinks[edge.sourceId].push(edge.targetId);
    if (inLinks[edge.targetId]) inLinks[edge.targetId].push(edge.sourceId);
  }

  // Initialize ranks
  const ranks = {};
  for (const id of ids) ranks[id] = 1 / n;

  // Power iteration
  for (let iter = 0; iter < maxIter; iter++) {
    const newRanks = {};
    let diff = 0;

    // Dangling node redistribution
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
      newRanks[id] = (1 - damping) / n + damping * (sum + danglingSum / n);
      diff += Math.abs(newRanks[id] - ranks[id]);
    }

    for (const id of ids) ranks[id] = newRanks[id];
    if (diff < 1e-6) break;
  }

  return ranks;
}
```

#### 4.3.2 HNSW 搜索 (learning-service.mjs:296-360)

```javascript
_searchGraph(query, k) {
  if (this.vectors.size <= k) {
    // Brute force for small index
    return Array.from(this.vectors.entries())
      .map(([vectorId, vector]) => ({
        vectorId,
        distance: this._cosineDistance(query, vector),
      }))
      .sort((a, b) => a.distance - b.distance);
  }

  // Greedy search from entry point
  const visited = new Set();
  const candidates = new Map();
  const results = [];

  let current = this.entryPoint;
  let currentDist = this._cosineDistance(query, this.vectors.get(current));

  candidates.set(current, currentDist);
  results.push({ vectorId: current, distance: currentDist });

  const layer = this.layers[0];
  let improved = true;
  let iterations = 0;
  const maxIterations = this.config.hnsw.efSearch;

  while (improved && iterations < maxIterations) {
    improved = false;
    iterations++;

    // Get best unvisited candidate
    let bestCandidate = null;
    let bestDist = Infinity;

    for (const [id, dist] of candidates) {
      if (!visited.has(id) && dist < bestDist) {
        bestDist = dist;
        bestCandidate = id;
      }
    }

    if (bestCandidate === null) break;

    visited.add(bestCandidate);
    const neighbors = layer.get(bestCandidate) || new Set();

    for (const neighborId of neighbors) {
      if (visited.has(neighborId)) continue;
      const neighborVector = this.vectors.get(neighborId);
      if (!neighborVector) continue;
      const dist = this._cosineDistance(query, neighborVector);

      if (!candidates.has(neighborId) || candidates.get(neighborId) > dist) {
        candidates.set(neighborId, dist);
        results.push({ vectorId: neighborId, distance: dist });
        improved = true;
      }
    }
  }

  return results.sort((a, b) => a.distance - b.distance).slice(0, k);
}
```

#### 4.3.3 安全命令检查 (hook-handler.cjs:107-118)

```javascript
'pre-bash': () => {
  const cmd = prompt.toLowerCase();
  const dangerous = ['rm -rf /', 'format c:', 'del /s /q c:\\', ':(){:|:&};:'];
  for (const d of dangerous) {
    if (cmd.includes(d)) {
      console.error(`[BLOCKED] Dangerous command detected: ${d}`);
      process.exit(1);
    }
  }
  console.log('[OK] Command validated');
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 安装方式 |
|------|------|----------|
| `jq` | JSON 处理 | 系统包管理器 |
| `bc` | 数值计算 | 系统包管理器 |
| `sqlite3` | 数据库 CLI | 系统包管理器 |
| `better-sqlite3` | Node.js SQLite | npm install |
| `sql.js` | 纯 JS SQLite | npm install |
| `agentic-flow@alpha` | 核心框架 | npm install |
| `@claude-flow/memory` | 记忆系统 | npm install (可选) |

### 5.2 目录依赖

```
.claude/helpers/              # 本目录（脚本）
├── 读取/写入 → .claude-flow/
│   ├── metrics/              # 进度指标 JSON
│   ├── security/             # 安全审计状态
│   ├── learning/             # 学习数据库 (patterns.db)
│   ├── data/                 # 记忆存储、图状态
│   ├── swarm/                # Swarm 通信文件
│   ├── sessions/             # Session 状态
│   └── logs/                 # Daemon 日志
├── 读取/写入 → .claude/
│   ├── settings.json         # Hook 配置
│   ├── sessions/             # Session 文件
│   └── checkpoints/          # Git 检查点元数据
├── 读取 → v3/                # V3 实现代码
│   └── @claude-flow/         # 各模块源码
└── 读取 → src/               # 项目源码（备用）
```

### 5.3 进程间交互

```
Claude Code (主进程)
    │
    ├─spawn→ hook-handler.cjs (短期进程)
    ├─spawn→ statusline.cjs (短期进程，频繁)
    │
    ├─spawn→ daemon-manager.sh start
    │           │
    │           └─spawn→ swarm-monitor.sh monitor (长期)
    │           └─spawn→ metrics-db.mjs daemon (长期)
    │
    └─spawn→ worker-manager.sh start
                │
                └─spawn→ [各 worker].sh check (定期短期)
```

### 5.4 文件锁与并发

- **无显式文件锁**: 依赖文件系统原子操作
- **节流机制**: 每个 worker 通过 `should_run()` + `LAST_RUN_FILE` 实现时间节流
- **PID 文件**: `daemon-manager.sh`, `worker-manager.sh` 使用 PID 文件防止重复启动
- **非阻塞设计**: `worker-manager.sh` 使用 `&` 后台执行所有 worker

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 位置 | 缓解措施 |
|------|------|------|----------|
| **命令注入** | 高危 | `safeExec()` 在 `statusline.cjs` | 已添加危险字符检测，但正则 `[;&|`\\$(){}[\]<>'"\\]` 可能绕过 |
| **路径遍历** | 中危 | `parseMemoryDir()` 在 `intelligence.cjs` | 已添加 `..` 和路径解析检查 |
| **JSON 解析失败** | 低危 | 多处 `JSON.parse()` | 使用 try-catch，但静默忽略可能导致数据丢失 |
| **资源泄漏** | 中危 | `learning-service.mjs` DB 连接 | 依赖 `close()` 被调用，但异常时可能未执行 |
| **并发写入冲突** | 中危 | `swarm-hooks.sh` 消息文件 | 无文件锁，依赖文件系统原子性 |
| **敏感信息泄露** | 低危 | `security-scanner.sh` | 扫描模式可能误报，但不存储实际密钥 |

### 6.2 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| **最大 Agents** | 15 | 配置在 `settings.json` 和 `config.yaml` |
| **Short-term patterns** | 500 | 达到后触发质量最低的模式删除 |
| **Long-term patterns** | 2000 | 达到后触发去重与剪枝 |
| **HNSW 向量维度** | 384 | MiniLM-L6 固定维度 |
| **PageRank 迭代** | 30 次 | 或收敛（diff < 1e-6） |
| **Session 导出历史** | 50 条 | `intelligence-snapshot.json` 上限 |
| **Worker 节流间隔** | 5-30 分钟 | 各 worker 不同 |
| **消息队列优先级** | 4 级 | Critical/High/Normal/Low |
| **批量大小** | 10 条 | `swarm-comms.sh` BATCH_SIZE |

### 6.3 改进建议

#### 6.3.1 安全性改进

1. **强化命令注入防护**
   - 当前: 正则匹配危险字符
   - 建议: 使用 `child_process.spawn()` 参数数组方式，避免 shell 解析

2. **添加文件锁机制**
   ```bash
   # 建议实现
   flock -n "$LOCK_FILE" -c "command" || exit 0
   ```

3. **敏感数据扫描增强**
   - 当前: 简单正则匹配
   - 建议: 集成 `git-secrets` 或 `truffleHog` 进行深度扫描

#### 6.3.2 性能改进

1. **HNSW 索引持久化**
   - 当前: 每次启动从 DB 重建
   - 建议: 序列化 `HNSWIndex` 到磁盘，启动时快速加载

2. **批量 Worker 执行优化**
   - 当前: 顺序 spawn + 后台化
   - 建议: 使用 `Promise.all()` 并行，设置超时控制

3. **状态栏缓存**
   - 当前: 每次执行都重新计算
   - 建议: 添加 1-2 秒缓存，减少文件 IO

#### 6.3.3 可靠性改进

1. **数据库连接池**
   - 当前: 单连接，异常时可能泄漏
   - 建议: 使用连接池，添加自动重连

2. **Hook 超时处理**
   - 当前: 依赖 Claude Code 超时
   - 建议: 内部实现 `Promise.race()` 超时，优雅降级

3. **日志轮转**
   - 当前: 单日志文件无限增长
   - 建议: 按日期分割，保留最近 N 天

#### 6.3.4 功能扩展

1. **Swarm 可视化**
   - 建议: 添加 `swarm-visualize.sh` 生成 Agent 关系图（Mermaid/Graphviz）

2. **模式冲突检测**
   - 建议: 在 `consolidate()` 中检测并报告冲突模式

3. **多项目支持**
   - 当前: 单项目数据存储
   - 建议: 支持项目隔离的命名空间

---

## 7. 附录

### 7.1 文件清单

| # | 文件名 | 类型 | 行数 | 主要功能 |
|---|--------|------|------|----------|
| 1 | `README.md` | 文档 | 97 | 使用说明 |
| 2 | `adr-compliance.sh` | Bash | 186 | ADR 合规检查 |
| 3 | `auto-commit.sh` | Bash | 178 | 自动 Git 提交 |
| 4 | `auto-memory-hook.mjs` | Node ESM | 350 | 自动记忆桥接 |
| 5 | `checkpoint-manager.sh` | Bash | 251 | 检查点管理 |
| 6 | `daemon-manager.sh` | Bash | 252 | Daemon 管理 |
| 7 | `ddd-tracker.sh` | Bash | 144 | DDD 进度追踪 |
| 8 | `github-safe.js` | Node CJS | 106 | 安全 GitHub CLI |
| 9 | `github-setup.sh` | Bash | 28 | GitHub 集成设置 |
| 10 | `guidance-hook.sh` | Bash | 13 | 简单引导 Hook |
| 11 | `guidance-hooks.sh` | Bash | 102 | 引导 Hook 集合 |
| 12 | `health-monitor.sh` | Bash | 108 | 系统健康监控 |
| 13 | `hook-handler.cjs` | Node CJS | 232 | Hook 中央处理器 |
| 14 | `intelligence.cjs` | Node CJS | 928 | PageRank 智能层 |
| 15 | `learning-hooks.sh` | Bash | 329 | 学习 Hook 包装 |
| 16 | `learning-optimizer.sh` | Bash | 127 | 学习优化 Worker |
| 17 | `learning-service.mjs` | Node ESM | 1000+ | HNSW 学习服务 |
| 18 | `memory.js` | Node CJS | 83 | 简单 KV 存储 |
| 19 | `metrics-db.mjs` | Node ESM | 513 | SQLite 指标数据库 |
| 20 | `pattern-consolidator.sh` | Bash | 86 | 模式去重 Worker |
| 21 | `perf-worker.sh` | Bash | 160 | 性能基准 Worker |
| 22 | `post-commit` | Bash | 16 | Git post-commit Hook |
| 23 | `pre-commit` | Bash | 26 | Git pre-commit Hook |
| 24 | `quick-start.sh` | Bash | 19 | 快速开始指南 |
| 25 | `router.js` | Node CJS | 66 | 任务路由器 |
| 26 | `security-scanner.sh` | Bash | 127 | 安全扫描 Worker |
| 27 | `session.js` | Node CJS | 135 | Session 管理 |
| 28 | `setup-mcp.sh` | Bash | 18 | MCP 设置 |
| 29 | `standard-checkpoint-hooks.sh` | Bash | 189 | 标准检查点 Hook |
| 30 | `statusline-hook.sh` | Bash | 21 | 状态栏 Hook 设置 |
| 31 | `statusline.cjs` | Node CJS | 777 | 优化版状态栏 |
| 32 | `statusline.js` | Node CJS | 316 | 基础版状态栏 |
| 33 | `swarm-comms.sh` | Bash | 353 | Swarm 通信优化 |
| 34 | `swarm-hooks.sh` | Bash | 761 | Swarm Hook 集合 |
| 35 | `swarm-monitor.sh` | Bash | 211 | Swarm 监控 Worker |
| 36 | `sync-v3-metrics.sh` | Bash | 245 | V3 指标同步 |
| 37 | `update-v3-progress.sh` | Bash | 166 | 进度更新 CLI |
| 38 | `v3-quick-status.sh` | Bash | 58 | 快速状态显示 |
| 39 | `v3.sh` | Bash | 111 | V3 主控 CLI |
| 40 | `validate-v3-config.sh` | Bash | 216 | 配置验证 |
| 41 | `worker-manager.sh` | Bash | 170 | Worker 调度器 |

### 7.2 调用关系图

```
settings.json
├── PreToolUse/Bash → hook-handler.cjs pre-bash
├── PostToolUse/Write|Edit → hook-handler.cjs post-edit
├── UserPromptSubmit → hook-handler.cjs route
│   ├── intelligence.cjs getContext()
│   └── router.js routeTask()
├── SessionStart
│   ├── hook-handler.cjs session-restore
│   │   ├── session.js restore()
│   │   └── intelligence.cjs init()
│   └── auto-memory-hook.mjs import
│       └── AutoMemoryBridge.importFromAutoMemory()
├── SessionEnd → hook-handler.cjs session-end
│   ├── intelligence.cjs consolidate()
│   └── session.js end()
└── Stop → auto-memory-hook.mjs sync
    └── AutoMemoryBridge.syncToAutoMemory()

v3.sh
├── v3-quick-status.sh
├── update-v3-progress.sh
├── validate-v3-config.sh
└── statusline.cjs

daemon-manager.sh
├── swarm-monitor.sh monitor
└── metrics-db.mjs daemon

worker-manager.sh
├── perf-worker.sh
├── health-monitor.sh
├── pattern-consolidator.sh
├── ddd-tracker.sh
├── adr-compliance.sh
├── security-scanner.sh
└── learning-optimizer.sh
```

---

**文档结束**
