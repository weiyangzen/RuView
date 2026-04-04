# .claude-flow/metrics 目录深度研究报告

> 研究范围：`.claude-flow/metrics/` 及其调用方、被调用方、配置、脚本
> 研究时间：2026-04-04
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 目录定位
`.claude-flow/metrics/` 是 Claude Flow V3 运行时指标系统的核心数据存储目录，负责：

- **持久化存储**：保存 V3 开发进度、Swarm 活动、安全审计、学习模式等关键指标
- **实时状态追踪**：为状态栏 (statusline) 和监控工具提供数据源
- **Daemon 工作器协调**：作为后台工作器 (workers) 的数据交换中心
- **跨会话记忆**：在会话之间保持学习进度和模式识别状态

### 1.2 业务场景

| 场景 | 描述 |
|------|------|
| 开发进度可视化 | 实时显示 DDD 领域完成度、模块数量、代码行数 |
| Swarm 协调监控 | 追踪活跃 Agent 数量、MCP 服务器状态、协调活动 |
| 安全合规审计 | 记录 CVE 修复状态、漏洞扫描结果 |
| 性能基准测试 | 存储 Flash Attention 加速比、内存优化指标 |
| 学习模式积累 | 记录短期/长期模式、轨迹数据、质量评分 |

### 1.3 与 V3 架构的关系

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Flow V3 Architecture               │
├─────────────────────────────────────────────────────────────┤
│  CLI Layer → Daemon Manager → Worker Manager → Metrics DB   │
│                     ↓                                        │
│         .claude-flow/metrics/ (JSON + SQLite)               │
│                     ↓                                        │
│  Statusline ← Hook Handlers ← Learning Service ← AgentDB    │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心指标文件

| 文件 | 功能 | 更新频率 |
|------|------|----------|
| `v3-progress.json` | V3 实现进度：领域完成数、DDD 进度、模块统计 | 实时/事件驱动 |
| `swarm-activity.json` | Swarm 活动状态：进程数、Agent 数、协调状态 | 5-30 秒 |
| `security-audit.json` | 安全审计：CVE 状态、扫描结果、风险等级 | 30 分钟 |
| `learning.json` | 学习系统：路由精度、模式数量、会话统计 | 事件驱动 |
| `consolidation.json` | 模式整合：去重统计、内存清理记录 | 15 分钟 |
| `codebase-map.json` | 代码库映射：项目结构扫描结果 | 15 分钟 |

### 2.2 功能目的详解

#### 2.2.1 V3 进度追踪 (`v3-progress.json`)

**目的**：量化 Domain-Driven Design 实现进度

**核心指标**：
- `domains.completed`: 已完成领域数 (目标 5 个)
- `ddd.progress`: DDD 结构完成百分比
- `swarm.activeAgents`: 活跃 Agent 数量
- `learning.patternsLearned`: 学习到的模式数

**数据来源**：
- `.claude/helpers/sync-v3-metrics.sh` - 扫描 `v3/@claude-flow/` 目录结构
- `.claude/helpers/ddd-tracker.sh` - 检查 DDD 分层结构 (domain/application/infrastructure)

#### 2.2.2 Swarm 活动监控 (`swarm-activity.json`)

**目的**：实时监控多 Agent 协调状态

**核心指标**：
```json
{
  "processes": {
    "agentic_flow": 0,    // agentic-flow 进程数
    "mcp_server": 0,      // MCP 服务器进程数
    "estimated_agents": 0  // 估算的 Agent 数量
  },
  "swarm": {
    "active": false,      // Swarm 是否活跃
    "agent_count": 0,     // Agent 计数
    "coordination_active": false  // 协调是否激活
  }
}
```

**检测机制**：
- 通过 `ps aux` 解析进程列表
- 正则匹配 `agentic-flow`, `mcp.*start`, `agent|swarm|coordinator`

#### 2.2.3 安全审计 (`security-audit.json`)

**目的**：追踪 3 个关键 CVE 的修复状态

**CVE 定义**：
| ID | 描述 | 修复文件 | 检查方式 |
|----|------|----------|----------|
| CVE-1 | Input validation bypass | `input-validator.ts` | 文件存在且 >100 行 |
| CVE-2 | Path traversal vulnerability | `path-validator.ts` | 文件存在且 >100 行 |
| CVE-3 | Command injection vulnerability | `safe-executor.ts` | 文件存在且 >100 行 |

**扫描逻辑** (`.claude/helpers/security-scanner.sh`):
- 密钥模式匹配：`password=`, `api_key=`, `secret=`, `token=`
- 漏洞模式：`execute(`, `spawn(`, `eval(`
- NPM 审计：`npm audit` (当前禁用，因速度问题)

#### 2.2.4 学习系统 (`learning.json`)

**目的**：追踪 ReasoningBank + AgentDB 学习效果

**核心指标**：
- `routing.accuracy`: 路由决策精度
- `patterns.shortTerm`: 短期模式数量
- `patterns.longTerm`: 长期模式数量
- `patterns.quality`: 平均质量分数

**数据流**：
```
Session Start → learning-hooks.sh session_start
     ↓
Learning Service (learning-service.mjs)
     ↓
HNSW Index + SQLite (patterns.db)
     ↓
Session End → Consolidation → metrics/learning.json
```

---

## 3. 具体技术实现

### 3.1 数据存储架构

#### 3.1.1 双存储模式

| 存储类型 | 用途 | 文件位置 |
|----------|------|----------|
| JSON 文件 | 配置、状态快照、向后兼容 | `.claude-flow/metrics/*.json` |
| SQLite | 高性能查询、大量数据、关系数据 | `.claude-flow/metrics.db` |
| 专用 DB | 学习模式、轨迹数据 | `.claude-flow/learning/patterns.db` |

#### 3.1.2 SQLite 数据库 Schema (metrics-db.mjs)

```sql
-- V3 进度表
CREATE TABLE v3_progress (
  id INTEGER PRIMARY KEY,
  domains_completed INTEGER DEFAULT 0,
  domains_total INTEGER DEFAULT 5,
  ddd_progress INTEGER DEFAULT 0,
  total_modules INTEGER DEFAULT 0,
  total_files INTEGER DEFAULT 0,
  total_lines INTEGER DEFAULT 0,
  last_updated TEXT
);

-- 安全审计表
CREATE TABLE security_audit (
  id INTEGER PRIMARY KEY,
  status TEXT DEFAULT 'PENDING',
  cves_fixed INTEGER DEFAULT 0,
  total_cves INTEGER DEFAULT 3,
  last_audit TEXT
);

-- Swarm 活动表
CREATE TABLE swarm_activity (
  id INTEGER PRIMARY KEY,
  agentic_flow_processes INTEGER DEFAULT 0,
  mcp_server_processes INTEGER DEFAULT 0,
  estimated_agents INTEGER DEFAULT 0,
  swarm_active INTEGER DEFAULT 0,
  coordination_active INTEGER DEFAULT 0,
  last_updated TEXT
);

-- 模块状态表
CREATE TABLE module_status (
  name TEXT PRIMARY KEY,
  files INTEGER DEFAULT 0,
  lines INTEGER DEFAULT 0,
  progress INTEGER DEFAULT 0,
  has_src INTEGER DEFAULT 0,
  has_tests INTEGER DEFAULT 0,
  last_updated TEXT
);

-- CVE 状态表
CREATE TABLE cve_status (
  id TEXT PRIMARY KEY,
  description TEXT,
  severity TEXT DEFAULT 'critical',
  status TEXT DEFAULT 'pending',
  fixed_by TEXT,
  last_updated TEXT
);
```

### 3.2 关键流程

#### 3.2.1 指标同步流程 (`sync-v3-metrics.sh`)

```bash
# 1. 扫描 V3 模块目录
for dir in "$V3_DIR/@claude-flow"/*/; do
    calculate_module_progress "$name"  # 基于文件结构计算进度
done

# 2. 检查安全文件状态
check_security_status() {
    # 检查 input-validator.ts, path-validator.ts, safe-executor.ts
    [ $(wc -l < "$file") -gt 100 ] && ((cves_fixed++))
}

# 3. 计算 DDD 进度
# - src/domain 存在: +30%
# - src/application 存在: +30%
# - src 存在: +10%
# - index.ts 存在: +10%
# - __tests__ 存在: +10%
# - package.json 存在: +10%

# 4. 写入 JSON 文件
cat > "$METRICS_DIR/v3-progress.json" << EOF
{...}
EOF
```

#### 3.2.2 Daemon 工作器调度 (`daemon-manager.sh`)

```bash
# 工作器配置 (daemon-state.json)
WORKERS=(
  "map:codebase-map:900000"        # 15 min - 代码库映射
  "audit:security-audit:600000"    # 10 min - 安全审计
  "optimize:perf-optimize:900000"  # 15 min - 性能优化
  "consolidate:memory-consolidate:1800000"  # 30 min - 内存整合
  "testgaps:test-coverage:1200000" # 20 min - 测试覆盖
)

# 启动流程
start_all() {
    start_swarm_monitor "${1:-30}"    # 30s 间隔
    start_metrics_daemon "${2:-60}"   # 60s 间隔 (SQLite 后端)
}
```

#### 3.2.3 学习服务流程 (`learning-service.mjs`)

```javascript
// 初始化流程
async initialize(sessionId) {
  // 1. 连接 SQLite 数据库
  this.db = new Database(DB_PATH);
  
  // 2. 初始化 Embedding 服务 (ONNX via agentic-flow)
  this.embeddingService = new EmbeddingService(CONFIG);
  await this.embeddingService.initialize();
  
  // 3. 加载 HNSW 索引
  this.shortTermIndex = new HNSWIndex(CONFIG);
  this.longTermIndex = new HNSWIndex(CONFIG);
  await this._loadIndexes();
}

// 模式存储流程
async storePattern(strategy, domain, metadata) {
  // 1. 生成 Embedding
  const embedding = await this.embeddingService.embed(strategy);
  
  // 2. 检查重复 (相似度 > 0.95)
  const { results } = this.shortTermIndex.search(embedding, 1);
  if (results[0]?.similarity > CONFIG.patterns.dedupThreshold) {
    return updateExisting(results[0].patternId);
  }
  
  // 3. 存储到 SQLite
  db.prepare(`INSERT INTO short_term_patterns ...`).run(...);
  
  // 4. 添加到 HNSW 索引
  this.shortTermIndex.add(id, embedding);
}

// 模式搜索流程
async searchPatterns(query, k = 5) {
  // 1. 生成查询 Embedding
  const embedding = await this.embeddingService.embed(query);
  
  // 2. 搜索长期记忆 (高质量)
  const longTermResults = this.longTermIndex.search(embedding, k);
  
  // 3. 搜索短期记忆
  const shortTermResults = this.shortTermIndex.search(embedding, k);
  
  // 4. 合并、去重、排序
  return mergeAndDedupe(longTermResults, shortTermResults);
}
```

### 3.3 数据结构

#### 3.3.1 HNSW 索引实现

```javascript
class HNSWIndex {
  constructor(config) {
    this.vectors = new Map();      // vectorId -> Float32Array
    this.idToVector = new Map();   // patternId -> vectorId
    this.vectorToId = new Map();   // vectorId -> patternId
    this.layers = [];              // 多层图结构
    this.entryPoint = null;
    
    // 配置参数
    this.M = 16;                   // 每层最大连接数
    this.efConstruction = 200;     // 构建时搜索深度
    this.efSearch = 100;           // 查询时搜索深度
  }
  
  // 余弦相似度计算
  _cosineSimilarity(a, b) {
    let dot = 0, normA = 0, normB = 0;
    for (let i = 0; i < a.length; i++) {
      dot += a[i] * b[i];
      normA += a[i] * a[i];
      normB += b[i] * b[i];
    }
    return dot / (Math.sqrt(normA) * Math.sqrt(normB));
  }
}
```

#### 3.3.2 配置常量

```javascript
const CONFIG = {
  hnsw: {
    M: 16,
    efConstruction: 200,
    efSearch: 100,
    metric: 'cosine',
  },
  patterns: {
    shortTermMaxAge: 24 * 60 * 60 * 1000,  // 24 小时
    promotionThreshold: 3,                  // 使用 3 次晋升长期
    qualityThreshold: 0.6,
    maxShortTerm: 500,
    maxLongTerm: 2000,
    dedupThreshold: 0.95,
  },
  embedding: {
    dimension: 384,           // MiniLM-L6
    model: 'all-MiniLM-L6-v2',
    batchSize: 32,
  },
  consolidation: {
    interval: 30 * 60 * 1000,  // 30 分钟
    pruneAge: 30 * 24 * 60 * 60 * 1000,  // 30 天
  },
};
```

### 3.4 协议与接口

#### 3.4.1 CLI 命令接口

```bash
# 指标数据库管理
node .claude/helpers/metrics-db.mjs [sync|export|status|daemon [interval]]

# 学习服务
node .claude/helpers/learning-service.mjs [init|store|search|consolidate|stats]

# V3 快捷命令
.claude/helpers/v3.sh [status|progress|validate|statusline|update|init]
```

#### 3.4.2 Hook 接口

```bash
# 会话生命周期
.claude/helpers/learning-hooks.sh session-start [id]
.claude/helpers/learning-hooks.sh session-end

# 模式操作
.claude/helpers/learning-hooks.sh store "<strategy>" [domain] [quality]
.claude/helpers/learning-hooks.sh search "<query>" [k]
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心脚本文件

| 文件路径 | 职责 | 调用关系 |
|----------|------|----------|
| `.claude/helpers/metrics-db.mjs` | SQLite 指标数据库管理 | 被 daemon-manager.sh 调用 |
| `.claude/helpers/sync-v3-metrics.sh` | V3 进度同步 | 被 worker-manager.sh 调度 |
| `.claude/helpers/learning-service.mjs` | 学习服务核心 | 被 learning-hooks.sh 调用 |
| `.claude/helpers/daemon-manager.sh` | Daemon 生命周期管理 | 用户手动或 MCP 调用 |
| `.claude/helpers/worker-manager.sh` | 工作器调度器 | 被 daemon 调用 |
| `.claude/helpers/swarm-monitor.sh` | Swarm 活动监控 | 被 daemon-manager.sh 调用 |
| `.claude/helpers/ddd-tracker.sh` | DDD 进度追踪 | 被 worker-manager.sh 调度 |
| `.claude/helpers/security-scanner.sh` | 安全扫描 | 被 worker-manager.sh 调度 |
| `.claude/helpers/perf-worker.sh` | 性能基准测试 | 被 swarm-monitor.sh 调用 |
| `.claude/helpers/pattern-consolidator.sh` | 模式整合 | 被 worker-manager.sh 调度 |
| `.claude/helpers/health-monitor.sh` | 系统健康检查 | 被 worker-manager.sh 调度 |
| `.claude/helpers/adr-compliance.sh` | ADR 合规检查 | 被 worker-manager.sh 调度 |

### 4.2 配置文件引用

| 配置文件 | 引用方 | 用途 |
|----------|--------|------|
| `.claude-flow/config.yaml` | metrics-db.mjs, daemon-manager.sh | 读取 Swarm 拓扑、内存后端配置 |
| `.claude-flow/daemon-state.json` | daemon-manager.sh, statusline.js | Daemon 运行状态、工作器统计 |
| `.claude-flow/metrics/*.json` | statusline.js, v3-quick-status.sh | 状态显示数据源 |
| `.claude-flow/learning/patterns.db` | learning-service.mjs | 学习模式持久化 |

### 4.3 调用链示例

#### 4.3.1 完整指标更新链

```
User/Timer
    ↓
daemon-manager.sh start
    ↓
start_metrics_daemon(60s interval)
    ↓
node metrics-db.mjs daemon 60
    ↓ (every 60s)
syncMetrics()
    ├── countFilesAndLines(v3/@claude-flow/*)
    ├── calculateModuleProgress()  [DDD 结构检查]
    ├── checkSecurityFile()        [CVE 文件检查]
    ├── countProcesses()           [ps aux 解析]
    ↓
exportToJSON()
    ├── v3-progress.json
    ├── swarm-activity.json
    └── security/audit-status.json
```

#### 4.3.2 学习模式存储链

```
Hook Trigger (post-edit)
    ↓
learning-hooks.sh store "fix auth bug" "security" 0.8
    ↓
node learning-service.mjs store "fix auth bug" "security"
    ↓
EmbeddingService.embed()
    ├── 尝试 ONNX (agentic-flow)
    └── 回退到 hash-based
    ↓
HNSWIndex.search()  [检查重复]
    ↓
SQLite INSERT short_term_patterns
    ↓
HNSWIndex.add()  [更新内存索引]
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 类型 | 用途 | 降级方案 |
|------|------|------|----------|
| `sql.js` | NPM | 浏览器/Node SQLite | 原生 SQLite3 |
| `better-sqlite3` | NPM | 高性能 SQLite | sql.js |
| `agentic-flow@alpha` | NPM | ONNX Embedding | hash-based 嵌入 |
| `jq` | 系统 | JSON 处理 | 纯 Bash 解析 |
| `ps` | 系统 | 进程监控 | /proc 读取 |
| `bc` | 系统 | 数值计算 | awk |

### 5.2 目录依赖

```
.claude-flow/metrics/
    ├── 读取 ← .claude-flow/config.yaml (配置)
    ├── 读取 ← v3/@claude-flow/*/ (模块源码)
    ├── 读取 ← .claude-flow/learning/patterns.db (学习数据)
    ├── 写入 → .claude-flow/daemon-state.json (Daemon 状态)
    └── 写入 → .claude-flow/security/audit-status.json (安全状态)
```

### 5.3 与 AgentDB 的集成

```javascript
// learning-service.mjs 中的 AgentDB 集成
const agenticFlowPath = join(PROJECT_ROOT, 'node_modules/agentic-flow/dist/embeddings/optimized-embedder.js');

if (existsSync(agenticFlowPath)) {
  const { getOptimizedEmbedder } = await import(agenticFlowPath);
  this.embedder = getOptimizedEmbedder({
    modelId: 'all-MiniLM-L6-v2',
    dimension: 384,
    cacheSize: 256,
  });
  this.useAgenticFlow = true;
} else {
  // Fallback to hash-based embeddings
  this.useAgenticFlow = false;
}
```

### 5.4 MCP 集成

```yaml
# .claude-flow/config.yaml
mcp:
  autoStart: false
  port: 3000

# Daemon 通过 MCP 协议暴露指标查询接口
# CLI 通过 npx @claude-flow/cli@latest 访问
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数据一致性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| JSON/SQLite 双写不一致 | metrics-db.mjs 同时写入两种存储 | exportToJSON() 在事务后执行 |
| Daemon 崩溃状态丢失 | daemon-state.json 可能损坏 | 定期备份、启动时验证 |
| 并发写入冲突 | 多进程同时写入 SQLite | better-sqlite3 的 WAL 模式 |

#### 6.1.2 安全风险

| 风险 | 描述 | 位置 |
|------|------|------|
| 路径遍历 | `countFilesAndLines` 中的 `entry.name` 检查 | metrics-db.mjs:158-168 |
| 命令注入 | `execSync('ps aux ...')` 的参数未过滤 | metrics-db.mjs:253 |
| 文件名注入 | `checkSecurityFile` 的 filename 验证 | metrics-db.mjs:225-236 |

**现有防护**：
```javascript
// 路径遍历防护
if (entry.name.includes('..') || entry.name.includes('/') || entry.name.includes('\\')) {
  continue;
}
const resolvedPath = resolve(fullPath);
const resolvedCurrentDir = resolve(currentDir);
if (!resolvedPath.startsWith(resolvedCurrentDir)) {
  continue;
}
```

#### 6.1.3 性能风险

| 风险 | 描述 | 影响 |
|------|------|------|
| HNSW 索引内存占用 | 大索引时内存增长 | 5000 节点约 50MB |
| SQLite 文件膨胀 | 长期运行后数据库变大 | 需定期 VACUUM |
| 进程扫描开销 | `ps aux` 频繁执行 | 每次约 10-50ms |

### 6.2 边界条件

#### 6.2.1 文件大小边界

```javascript
// patterns.db 大小限制
maxShortTerm: 500      // 短期模式上限
maxLongTerm: 2000      // 长期模式上限
pruneAge: 30 days      // 清理阈值

// metrics.db 预估
// 每个模块 ~1KB，100 个模块 ~100KB
```

#### 6.2.2 数值边界

```javascript
// 进度计算
progress = Math.min(progress, 100);  // 强制上限 100%

// Agent 计数
activeAgents = Math.max(0, parseInt(ps.trim()) - 1);  // 排除 grep 自身

// 内存计算
memoryMB = parseInt(mem.trim()) || 0;  // 失败时回退到 0
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **统一存储层**
   ```javascript
   // 当前：JSON + SQLite 双写
   // 建议：SQLite 为主，JSON 为缓存视图
   class MetricsStore {
     async get(key) {
       // 优先读 SQLite，缓存到内存
     }
     async set(key, value) {
       // 写 SQLite，异步更新 JSON
     }
   }
   ```

2. **增量更新机制**
   ```javascript
   // 当前：全量扫描 v3/@claude-flow/*
   // 建议：基于文件系统事件 (fs.watch 或 inotify)
   const watcher = fs.watch(v3Dir, (eventType, filename) => {
     if (filename.endsWith('.ts')) {
       debouncedUpdateMetrics();
     }
   });
   ```

3. **CVE 检查增强**
   ```bash
   # 当前：仅检查文件存在性和行数
   # 建议：AST 解析检查关键函数导出
   grep -E "export.*function.*(validateInput|sanitizePath|safeExec)"
   ```

#### 6.3.2 中优先级

4. **指标历史趋势**
   ```sql
   -- 新增时间序列表
   CREATE TABLE v3_progress_history (
     timestamp INTEGER,
     domains_completed INTEGER,
     ddd_progress INTEGER,
     -- 用于趋势分析
   );
   ```

5. **健康检查告警**
   ```javascript
   // 在 health-monitor.sh 中添加阈值告警
   if (disk_usage > 90) {
     notifyUser('critical', 'Disk usage exceeded 90%');
   }
   ```

6. **测试覆盖**
   ```bash
   # 当前：无单元测试
   # 建议：为关键函数添加测试
   __tests__/metrics-db.test.mjs
   __tests__/learning-service.test.mjs
   ```

#### 6.3.3 低优先级

7. **配置热重载**
   ```javascript
   // 监听 config.yaml 变化
   fs.watchFile(CONFIG_PATH, () => {
     reloadConfig();
   });
   ```

8. **指标导出格式**
   ```javascript
   // 支持 Prometheus 格式
   /metrics/prometheus - 返回 Prometheus 指标
   ```

### 6.4 监控建议

```bash
# 建议添加的监控指标
1. metrics-db.mjs 执行时间 p99
2. HNSW 搜索延迟分布
3. SQLite 查询慢日志 (>100ms)
4. 文件描述符使用量
5. Daemon 工作器失败率
```

---

## 7. 附录

### 7.1 文件清单

```
.claude-flow/metrics/
├── codebase-map.json          # 代码库结构快照
├── consolidation.json         # 模式整合统计
├── learning.json              # 学习系统状态
├── security-audit.json        # 安全审计结果
├── swarm-activity.json        # Swarm 活动状态
└── v3-progress.json           # V3 实现进度

.claude-flow/
├── config.yaml                # 运行时配置
├── daemon-state.json          # Daemon 状态
├── .trend-cache.json          # 趋势缓存
├── CAPABILITIES.md            # 功能文档
├── .gitignore                 # Git 忽略规则
└── security/
    └── audit-status.json      # 审计状态
```

### 7.2 相关脚本清单

```
.claude/helpers/
├── metrics-db.mjs             # 指标数据库 (513 行)
├── learning-service.mjs       # 学习服务 (1000+ 行)
├── daemon-manager.sh          # Daemon 管理 (252 行)
├── worker-manager.sh          # 工作器调度 (170 行)
├── sync-v3-metrics.sh         # V3 指标同步 (245 行)
├── swarm-monitor.sh           # Swarm 监控 (211 行)
├── learning-hooks.sh          # 学习钩子 (329 行)
├── ddd-tracker.sh             # DDD 追踪 (144 行)
├── security-scanner.sh        # 安全扫描 (127 行)
├── perf-worker.sh             # 性能工作器 (160 行)
├── pattern-consolidator.sh    # 模式整合 (86 行)
├── health-monitor.sh          # 健康监控 (108 行)
├── adr-compliance.sh          # ADR 合规 (186 行)
├── update-v3-progress.sh      # 进度更新 (166 行)
├── v3-quick-status.sh         # 快速状态 (58 行)
├── v3.sh                      # V3 快捷命令 (111 行)
├── statusline.js              # 状态栏生成 (316 行)
└── ... (其他辅助脚本)
```

### 7.3 配置参考

```yaml
# .claude-flow/config.yaml 关键配置
version: "3.0.0"

swarm:
  topology: hierarchical-mesh  # 拓扑结构
  maxAgents: 15                # 最大 Agent 数
  autoScale: true
  coordinationStrategy: consensus

memory:
  backend: hybrid              # 内存后端类型
  enableHNSW: true             # HNSW 索引启用
  persistPath: .claude-flow/data
  cacheSize: 100
  learningBridge:
    enabled: true
    sonaMode: balanced
    confidenceDecayRate: 0.005
    accessBoostAmount: 0.03
```

---

*文档生成时间：2026-04-04*
*研究范围：代码、脚本、配置、测试及实现上下文*
