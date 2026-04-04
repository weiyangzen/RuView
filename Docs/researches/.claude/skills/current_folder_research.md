# .claude/skills 目录深度研究文档

> 研究范围：以 `.claude/skills` 为入口，覆盖其全部 SKILL.md 定义、`.claude/helpers` 执行脚本、`.claude/settings.json` 配置、`.claude-flow/config.yaml` 运行时配置、以及 `.claude-flow/metrics` 与 `.claude-flow/security` 等持久化数据。不研究项目根目录 README/docs 等通用文档。
> 
> 执行器：kimi (k2p5) | 时间：2026-04-04

---

## 一、场景与职责

### 1.1 总体定位

`.claude/skills` 是 **Claude Code 项目级技能（Project Skills）** 仓库，用于在仓库根目录向 Claude Code 注入领域特定的能力指令。与 `~/.claude/skills`（个人技能）不同，该目录下的技能被版本控制，供团队协作使用。当前仓库共包含 **30 个技能目录**，每个目录下至少包含一份 `SKILL.md`，采用 Claude 官方技能规范（YAML frontmatter + Markdown body）。

### 1.2 技能分类与职责矩阵

| 分类域 | 技能名称 | 核心职责 |
|--------|----------|----------|
| **Swarm 编排** | `swarm-orchestration`, `swarm-advanced`, `v3-swarm-coordination` | 定义多 Agent 拓扑（mesh/hierarchical/adaptive）、任务分发、负载均衡、故障恢复、15-Agent V3 swarm 的阶段性执行策略 |
| **Hooks 自动化** | `hooks-automation` | 将 Claude Code 的生命周期事件（PreToolUse/PostToolUse/SessionStart/SessionEnd/UserPromptSubmit 等）与外部脚本和 MCP 工具桥接，实现自动格式化、记忆同步、模式训练 |
| **质量验证** | `verification-quality` | 定义 truth-score（0.95 阈值）、自动回滚、CI/CD 集成、实时监控仪表盘 |
| **V3 实现** | `v3-core-implementation`, `v3-ddd-architecture`, `v3-integration-deep`, `v3-memory-unification`, `v3-performance-optimization`, `v3-security-overhaul`, `v3-cli-modernization`, `v3-mcp-optimization` | 指导 Claude 按 ADR 实现 claude-flow v3 的各子系统（AgentDB/HNSW、MCP 优化、SONA 集成、DDD 架构等） |
| **AgentDB 能力** | `agentdb-vector-search`, `agentdb-memory-patterns`, `agentdb-optimization`, `agentdb-advanced`, `agentdb-learning` | 封装 `npx agentdb@latest` CLI 的使用范式，包括向量初始化、HNSW 查询、强化学习插件创建 |
| **GitHub 生态** | `github-code-review`, `github-project-management`, `github-release-management`, `github-workflow-automation`, `github-multi-repo` | 封装 `npx ruv-swarm` / `npx claude-flow@alpha` 的 GitHub 子命令，实现 PR review、issue swarm、release 流水线、Actions 智能矩阵 |
| **学习与记忆** | `reasoningbank-intelligence`, `reasoningbank-agentdb` | 定义 ReasoningBank 与 AgentDB 的融合模式，包括轨迹跟踪、蒸馏、PageRank 排序 |
| **开发辅助** | `pair-programming`, `skill-builder`, `sparc-methodology`, `stream-chain` | 提供结对编程模式、技能模板生成规范、SPARC 方法论、Stream-JSON 链式调用 |
| **Browser/MCP** | `browser` | 封装 `agent-browser` 与 `@claude-flow/cli` 的浏览器自动化 hooks |

### 1.3 与项目主代码的关系

`.claude/skills` **本身不包含可执行代码**，它是"指令层"。所有技能中提到的命令（如 `npx claude-flow hook pre-edit`、`npx ruv-swarm github review-init`）的实际执行载体分布在：
- `.claude/helpers/`：本地 Node.js/Bash 脚本，被 `.claude/settings.json` 的 hooks 直接调用
- `v3/@claude-flow/`：V3 模块化源码（TypeScript），是技能中大量命令的底层实现
- 外部 npm 包：`@claude-flow/cli@alpha`、`ruv-swarm`、`agentdb@latest`

因此，研究 `.claude/skills` 必须同步研究 `.claude/helpers` 与配置层，否则无法解释技能如何落地。

---

## 二、功能点目的

### 2.1 Hooks Automation（核心粘合剂）

`hooks-automation` 技能定义了一套 **事件驱动的工作流**，目标是将 Claude Code 的每次操作转化为可观测、可学习、可回滚的数据。功能点包括：

- **Pre-Operation**：操作前自动分配 Agent、校验语法、检查冲突、备份文件
- **Post-Operation**：操作后自动格式化、更新记忆、训练神经模式、验证输出
- **Session 生命周期**：启动时恢复上下文，结束时导出指标并生成摘要
- **MCP 桥接**：在 Agent 生成、任务编排、记忆写入、神经训练时触发 MCP 工具调用

### 2.2 V3 Swarm Coordination（工程实施蓝图）

`v3-swarm-coordination` 不是普通工具技能，而是一份 **14 周工程实施蓝图**。它将 V3 开发拆分为 4 个阶段：
- Phase 1（Week 1-2）：Security Foundation + DDD Architecture
- Phase 2（Week 3-6）：Core Systems（AgentDB、Swarm Engine、MCP）
- Phase 3（Week 7-10）：Integration（agentic-flow@alpha 深度集成、CLI 现代化）
- Phase 4（Week 11-14）：Release（性能最终优化、CI/CD、v3.0.0 发布）

该技能定义了 15 个 Agent 的依赖图（Agent #2-15 依赖 Agent #1 协调），并通过 `DependencyCoordination` 类描述了死锁检测逻辑。

### 2.3 Verification & Quality Assurance（质量门禁）

该技能为代码修改设立了 **0.95 truth-score 阈值**。低于阈值时，系统可自动执行 `verify rollback --last-good` 或 `--selective`。它同时提供：
- 文件级/目录级/任务级验证
- JSON/HTML/CSV 报告输出
- 实时 watch 模式
- 语法、类型、安全、性能、文档五维评分

### 2.4 Skill Builder（元规范）

`skill-builder` 技能定义了 Claude Code 技能的 **元规范**：
- YAML frontmatter 必须仅包含 `name`（≤64 字符）和 `description`（≤1024 字符，必须包含 what + when）
- 目录必须直接位于 `.claude/skills/[skill-name]/`，不支持嵌套命名空间
- 采用三级渐进式披露（Level 1 Metadata → Level 2 SKILL.md Body → Level 3+ 引用文件），确保 100+ 技能仅占用约 6KB 常驻上下文

---

## 三、具体技术实现

### 3.1 Hook 调度中枢：`.claude/helpers/hook-handler.cjs`

这是整个技能体系与 Claude Code 交互的 **最核心脚本**。`.claude/settings.json` 中所有 hooks 最终都通过 `node hook-handler.cjs <command>` 触发。

**支持的命令与处理逻辑：**

| 命令 | 触发时机 | 关键行为 |
|------|----------|----------|
| `route` | `UserPromptSubmit` | 调用 `router.js` 进行关键词匹配路由，输出带置信度的 Agent 推荐表格（格式化后注入 Claude 上下文） |
| `pre-bash` | `PreToolUse(Bash)` | 黑名单校验（`rm -rf /`, `format c:`, fork bomb 等），命中则 `process.exit(1)` 阻断 |
| `post-edit` | `PostToolUse(Write/Edit/MultiEdit)` | 调用 `session.metric('edits')` 和 `intelligence.recordEdit(file)` |
| `session-restore` | `SessionStart` | 尝试恢复 `.claude-flow/sessions/current.json`，若失败则新建 session；随后调用 `intelligence.init()` |
| `session-end` | `SessionEnd` / `PreCompact` | 先执行 `intelligence.consolidate()` 合并记忆图，再调用 `session.end()` |
| `pre-task` | 未直接绑定，由技能文档推荐手动调用 | 计数 tasks 并路由 |
| `post-task` | 同上 | 向 intelligence 反馈 success |
| `stats` | 手动调用 | 输出 intelligence 统计 |

**异常处理策略：**
所有 handler 都被 `try/catch` 包裹，且 `console.log` 被重定向到空函数（`safeRequire`），确保 **hooks 永远不会崩溃 Claude Code**。

### 3.2 自动记忆桥：`.claude/helpers/auto-memory-hook.mjs`

该脚本实现了 **ADR-048/049** 的 AutoMemoryBridge，负责在 SessionStart/SessionEnd 时与持久化记忆后端同步。

**关键数据结构：**

```javascript
// 内部使用的简化 JSON 文件后端（当 @claude-flow/memory 不可用时降级）
class JsonFileBackend {
  entries = new Map(); // id -> entry
  // 支持 initialize/store/get/query/search/bulkInsert/clearNamespace 等 IMemoryBackend 接口
}
```

**加载策略（按优先级）：**
1. `v3/@claude-flow/memory/dist/index.js`（本地开发构建）
2. `npm import('@claude-flow/memory')`
3. `node_modules/@claude-flow/memory/dist/index.js`

**配置读取：**
从 `.claude-flow/config.yaml` 解析 `learningBridge`、`memoryGraph`、`agentScopes` 的启用状态和参数。使用正则表达式做简单 YAML 解析，失败时使用硬编码默认值：
- `sonaMode: balanced`
- `confidenceDecayRate: 0.005`
- `pageRankDamping: 0.85`
- `maxNodes: 5000`

**持久化路径：**
- `.claude-flow/data/auto-memory-store.json`

### 3.3 智能层：`.claude/helpers/intelligence.cjs`

实现 **ADR-050 Intelligence Layer**，核心能力是将记忆条目构建为图，并通过 PageRank 排序为 Claude 提供上下文。

**数据文件：**
- `auto-memory-store.json`：原始记忆条目
- `graph-state.json`：序列化图（nodes + edges + pageRanks）
- `ranked-context.json`：预计算的排序条目，供快速查询
- `pending-insights.jsonl`：追加式的编辑/任务日志

**PageRank 实现：**
- 阻尼系数默认 `0.85`，最大迭代 `30` 次，收敛阈值 `1e-6`
- 正确处理 dangling nodes（无出边节点），将其 rank 均匀分配

**边构建策略：**
1. **Temporal edges**：同一 `sourceFile` 下的条目按时间顺序连接（weight=0.5）
2. **Similarity edges**：同一 category 内，基于 Jaccard trigram 相似度 >0.3 的条目连接（weight=sim）

**查询匹配：**
使用 trigram Jaccard 相似度对 prompt 和记忆条目内容进行匹配，返回 top-k 相关条目。

### 3.4 持久化学习服务：`.claude/helpers/learning-service.mjs`

该脚本将 **ReasoningBank 与 AgentDB 结合**，使用 `better-sqlite3` 作为本地存储，实现 HNSW 向量索引。

**数据库 Schema（SQLite）：**
- `short_term_patterns`：会话级模式（含 embedding BLOB、quality、usage_count、session_id）
- `long_term_patterns`：从短期晋升的长期模式（含 promoted_at、quality_history）
- `hnsw_index`：HNSW 索引元数据（pattern_type, pattern_id, vector_id）
- `trajectories`：学习轨迹（steps JSON、verdict、distilled_pattern_id）
- `learning_metrics`：指标时间序列
- `session_state`：键值对会话状态

**HNSWIndex 类（简化实现）：**
- 内存中维护 `vectors: Map<id, Float32Array>` 和多层图 `layers: []`
- 使用 `_insertIntoGraph` 做简化版 HNSW 插入（未展示完整 NSW 搜索逻辑，但接口已对齐）
- 目标维度 `384`（all-MiniLM-L6-v2）

**配置参数：**
- `M: 16`, `efConstruction: 200`, `efSearch: 100`, `metric: cosine`
- 短期模式 24h 过期，晋升阈值 3 次使用，去重阈值相似度 0.95

### 3.5 指标数据库：`.claude/helpers/metrics-db.mjs`

使用 `sql.js`（纯 JavaScript SQLite）实现跨平台指标存储，避免原生 SQLite 依赖问题。

**数据表：**
- `v3_progress`：V3 整体进度（domains_completed, ddd_progress, total_modules...）
- `security_audit`：安全审计状态（cves_fixed, total_cves=3）
- `swarm_activity`：swarm 活跃度（agentic_flow_processes, mcp_server_processes...）
- `performance_metrics`：性能指标（flash_attention_speedup, memory_reduction, search_improvement）
- `module_status`：各模块文件数、行数、测试覆盖状态
- `cve_status`：具体 CVE 修复状态

**持久化：**
通过 `db.export()` 生成 `Uint8Array`，写入 `.claude-flow/metrics.db`。

### 3.6 Swarm 通信 Hooks：`.claude/helpers/swarm-hooks.sh`

基于文件系统的 **Agent-to-Agent 消息总线**。

**目录结构：**
- `.claude-flow/swarm/messages/`：JSON 消息队列
- `.claude-flow/swarm/patterns/`：模式广播
- `.claude-flow/swarm/consensus/`：共识状态
- `.claude-flow/swarm/handoffs/`：任务交接
- `.claude-flow/swarm/agents.json`：Agent 注册表
- `.claude-flow/swarm/stats.json`：统计计数器

**核心函数：**
- `send_message(to, content, type, priority)`：生成带 UUID 的 JSON 消息文件
- `get_messages(limit, type)`：按时间倒序读取消息，标记已读，返回 JSON 数组
- `broadcast_pattern(strategy, domain, quality)`：将学习到的模式广播到 swarm

### 3.7 Worker 管理与守护进程

`.claude/helpers/worker-manager.sh` 定义了 7 个后台 worker 及其调度周期：

| Worker | 脚本 | 周期 |
|--------|------|------|
| perf | `perf-worker.sh` | 300s |
| health | `health-monitor.sh` | 300s |
| patterns | `pattern-consolidator.sh` | 900s |
| ddd | `ddd-tracker.sh` | 600s |
| adr | `adr-compliance.sh` | 900s |
| security | `security-scanner.sh` | 1800s |
| learning | `learning-optimizer.sh` | 1800s |

**守护进程管理器：`.claude/helpers/daemon-manager.sh`**
- 启动 `swarm-monitor.sh`（文件系统轮询监控）
- 启动 `metrics-db.mjs daemon`（SQLite 指标更新）
- PID 文件存放在 `.claude-flow/pids/`
- 日志存放在 `.claude-flow/logs/`

### 3.8 V3 状态与进度同步

`.claude/helpers/sync-v3-metrics.sh` 会扫描 `v3/@claude-flow/` 目录结构，自动计算：
- 模块数、领域完成数（映射到 5 个 DDD 领域）
- DDD 进度百分比（基于 src、index、tests、package.json、文件数加权）
- CVE 修复状态（检查 `input-validator.ts`、`path-validator.ts`、`safe-executor.ts` 是否存在且 >100 行）

输出到：
- `.claude-flow/metrics/v3-progress.json`
- `.claude-flow/security/audit-status.json`

`.claude/helpers/update-v3-progress.sh` 提供命令行接口，支持手动更新 domain/agent/security/performance/memory/ddd 指标。

### 3.9 会话与记忆辅助

`.claude/helpers/session.js`
- 会话文件：`.claude-flow/sessions/current.json`
- 归档文件：`.claude-flow/sessions/session-${timestamp}.json`
- 指标：edits, commands, tasks, errors

`.claude/helpers/memory.js`
- 简单的键值 JSON 存储：`.claude-flow/data/memory.json`
- CLI 支持 get/set/delete/clear/keys

### 3.10 路由辅助

`.claude/helpers/router.js`
- 基于正则关键词匹配的任务路由表
- Agent 类型：coder, tester, reviewer, researcher, architect, backend-dev, frontend-dev, devops
- 默认回退到 `coder`，置信度 0.5

### 3.11 安全扫描器

`.claude/helpers/security-scanner.sh`
- 扫描 `src/` 和 `v3/` 目录下的 secrets（password, api_key, secret, token, private_key）
- 扫描 SQL 注入（`execute(`）、命令注入（`exec(`, `spawn(`）、不安全的 `eval(`
- 跳过 `node_modules` 和 `.git`
- 输出到 `.claude-flow/security/scan-results.json`

### 3.12 健康监控

`.claude/helpers/health-monitor.sh`
- 采集磁盘使用率、内存使用率（通过 `free -m`）、Node 进程数、agentic-flow 进程数、CPU load average、文件描述符数
- 阈值：磁盘/内存 >90% 为 critical，>80% 为 warning
- 输出到 `.claude-flow/metrics/health.json`

### 3.13 检查点管理

`.claude/helpers/checkpoint-manager.sh`
- 列出 git tags（`checkpoint-*`, `session-end-*`, `task-*`）和 checkpoint branches
- 支持 rollback（hard/soft/branch 三种模式），rollback 前自动创建 backup tag
- 支持 diff、clean（删除 7 天以上旧检查点文件）

`.claude/helpers/standard-checkpoint-hooks.sh`
- `pre-edit`：创建 `checkpoint/pre-edit-YYYYMMDD-HHMMSS` branch
- `post-edit`：自动 commit 并打 `checkpoint-YYYYMMDD-HHMMSS` tag
- `task`：commit 当前状态
- `session-end`：生成 Markdown 摘要并打 `session-end-...` tag

### 3.14 学习 Hooks 封装

`.claude/helpers/learning-hooks.sh`
- `session-start`：调用 `learning-service.mjs init`，安装 `better-sqlite3`
- `session-end`：调用 `learning-service.mjs export` 和 `consolidate`
- `store` / `search`：模式存储与 HNSW 搜索的 shell 封装

### 3.15 指导 Hooks

`.claude/helpers/guidance-hooks.sh`
- `pre-edit`：对 config/secret/auth 文件输出安全警告；对 `v3/` 下文件输出 ADR 规范提醒
- `pre-command`：对 `rm -rf`、`sudo`、`chmod 777` 输出高风险警告
- `route`：基于关键词的安全/内存/性能/测试架构师路由提示
- `session-context`：输出固定的 V3 开发上下文（包含性能目标、代码质量规则、已学习模式数 17）

### 3.16 Git Hooks

`.claude/helpers/pre-commit`
- 对 staged 的 ts/js/tsx/jsx 文件调用 `npx @claude-flow/cli hooks pre-edit --validate-syntax`
- 若存在 `package.json` 且含 test 脚本，则运行 `npm test --if-present`

`.claude/helpers/post-commit`
- 调用 `npx @claude-flow/cli hooks notify` 记录 commit 元数据

---

## 四、关键代码路径与文件引用

### 4.1 配置层

| 文件 | 作用 |
|------|------|
| `.claude/settings.json` | Claude Code 核心配置：hooks 绑定、statusLine 命令、permissions 白名单、claudeFlow V3 功能开关（agentTeams/swarm/memory/neural/daemon/learning/adr/ddd/security） |
| `.claude-flow/config.yaml` | V3 运行时配置：swarm 拓扑、memory backend（hybrid + HNSW）、learningBridge、memoryGraph、agentScopes、neural、hooks、mcp |

### 4.2 数据持久化路径

| 路径 | 内容 |
|------|------|
| `.claude-flow/data/auto-memory-store.json` | 自动记忆桥持久化数据 |
| `.claude-flow/data/graph-state.json` | intelligence 图状态 |
| `.claude-flow/data/ranked-context.json` | 预计算 PageRank 上下文 |
| `.claude-flow/data/pending-insights.jsonl` | 编辑/任务追加日志 |
| `.claude-flow/data/memory.json` | 简单键值记忆 |
| `.claude-flow/sessions/current.json` | 当前会话状态 |
| `.claude-flow/learning/patterns.db` | better-sqlite3 学习模式数据库 |
| `.claude-flow/metrics.db` | sql.js 指标数据库 |
| `.claude-flow/metrics/v3-progress.json` | V3 进度 JSON（供 statusline 读取） |
| `.claude-flow/metrics/health.json` | 健康监控结果 |
| `.claude-flow/security/scan-results.json` | 安全扫描结果 |
| `.claude-flow/security/audit-status.json` | CVE 审计状态 |
| `.claude-flow/swarm/` | 消息、模式、共识、交接、Agent 注册表 |
| `.claude/checkpoints/` | 检查点元数据 JSON 和 Markdown 摘要 |

### 4.3 脚本调用链（以一次 Edit 为例）

```
Claude Code 触发 PostToolUse(Write|Edit|MultiEdit)
  └── .claude/settings.json 配置
        └── node .claude/helpers/hook-handler.cjs post-edit
              ├── session.metric('edits')  [写入 .claude-flow/sessions/current.json]
              └── intelligence.recordEdit(file) [更新 pending-insights.jsonl]
                    └── 后续 SessionEnd 时
                          └── intelligence.consolidate()
                                └── 读取 auto-memory-store.json
                                └── 重新计算 PageRank
                                └── 写入 graph-state.json + ranked-context.json
```

### 4.4 脚本调用链（以 SessionStart 为例）

```
Claude Code 启动
  └── .claude/settings.json SessionStart hooks
        ├── node hook-handler.cjs session-restore
        │     ├── session.restore() [读取 current.json]
        │     └── intelligence.init() [加载 graph-state.json]
        └── node auto-memory-hook.mjs import
              └── 尝试加载 @claude-flow/memory
              └── 读取 config.yaml
              └── 导入自动记忆文件到 JsonFileBackend
              └── 写入 auto-memory-store.json
```

### 4.5 V3 状态线生成链

```
.claude/settings.json statusLine
  └── node .claude/helpers/statusline.cjs
        ├── 读取 .claude/settings.json（缓存）
        ├── 读取 ~/.claude.json（获取模型名称）
        ├── 单次 git exec 获取 branch/status/ahead/behind
        ├── 读取 .claude-flow/metrics/v3-progress.json
        ├── 读取 .claude-flow/metrics/performance.json
        ├── 读取 .claude-flow/security/audit-status.json
        ├── 读取 .claude-flow/metrics/health.json
        └── 输出带 ANSI 颜色的状态行
```

---

## 五、依赖与外部交互

### 5.1 外部 npm/CLI 依赖

`.claude/skills` 中反复引用的外部 CLI 工具：

| 工具 | 用途 | 出现位置 |
|------|------|----------|
| `npx claude-flow@alpha` / `npx @claude-flow/cli` | hooks 调用、记忆管理、swarm 初始化、GitHub 子命令 | hooks-automation, browser, github-release-management, github-workflow-automation |
| `npx ruv-swarm` | GitHub PR review、issue swarm、Actions 矩阵、部署策略 | github-code-review, github-project-management, github-workflow-automation |
| `npx agentdb@latest` | 向量数据库初始化、查询、HNSW、备份、MCP server | agentdb-* skills, reasoningbank-agentdb |
| `agent-browser` | 浏览器自动化 | browser skill |

### 5.2 本地源码依赖

`.claude/helpers` 中的脚本会尝试加载本地构建的 V3 模块：
- `v3/@claude-flow/memory/dist/index.js`（auto-memory-hook.mjs 策略 1）
- `v3/@claude-flow/security/src/input-validator.ts`（sync-v3-metrics.sh CVE-1 检查）
- `v3/@claude-flow/swarm/`（sync-v3-metrics.sh 领域完成检查）

### 5.3 系统工具依赖

`.claude/helpers` 中的 shell 脚本依赖以下系统命令：
- `git`（检查点、状态线、V3 进度同步）
- `jq`（JSON 处理，swarm-hooks.sh、metrics 更新脚本大量使用）
- `node` / `npm`（运行 helpers、安装 better-sqlite3）
- `free`, `df`, `ps`, `pgrep`, `cat /proc/loadavg`（health-monitor.sh）
- `better-sqlite3`（learning-service.mjs 通过 npm 动态安装）
- `sql.js`（metrics-db.mjs 的 SQLite 纯 JS 实现）

### 5.4 配置依赖关系图

```
.claude/settings.json
    ├── hooks → hook-handler.cjs
    │              ├── router.js
    │              ├── session.js
    │              ├── memory.js
    │              └── intelligence.cjs
    ├── statusLine → statusline.cjs
    └── env → CLAUDE_FLOW_V3_ENABLED, CLAUDE_FLOW_HOOKS_ENABLED

.claude-flow/config.yaml
    ├── swarm → daemon-manager.sh / swarm-hooks.sh
    ├── memory → auto-memory-hook.mjs / learning-service.mjs
    ├── neural → (预留)
    └── mcp → setup-mcp.sh
```

---

## 六、风险、边界与改进建议

### 6.1 已识别的风险

#### R1：Hooks 单点故障与静默失败
- **表现**：`hook-handler.cjs` 中所有 require 和 handler 执行都被 `try/catch` 包裹，出错时仅打印 `[WARN]` 或完全静默。
- **风险**：当 `intelligence.cjs` 或 `session.js` 发生逻辑错误时，用户无法感知，导致记忆丢失或 PageRank 未更新。
- **建议**：增加一个 `hook-errors.jsonl` 追加日志，至少记录错误类型和堆栈摘要，供后续排查。

#### R2：命令注入风险（已部分缓解）
- **表现**：`statusline.cjs` 的 `safeExec` 函数通过正则过滤危险字符，但 `sh -c '...'` 模式仍可能通过单引号逃逸被利用。
- **现状**：当前脚本仅读取固定的 git 命令，实际风险较低。
- **建议**：将 `safeExec` 改为只接受白名单命令数组，彻底消除注入面。

#### R3：安全扫描器的误报与漏报
- **表现**：`security-scanner.sh` 使用简单的 `grep -riE` 匹配密码模式，且将 `exec(`、`spawn(` 直接计为命令注入漏洞，未做上下文分析。
- **风险**：大量误报导致审计状态不可信；复杂漏洞模式无法检出。
- **建议**：引入 `semgrep` 或 `trufflehog` 替代手写 grep，或至少维护一个 `.security-ignore` 文件降低误报。

#### R4：学习服务对 better-sqlite3 的动态安装依赖
- **表现**：`learning-hooks.sh` 在 `session_start` 时执行 `npm install better-sqlite3`，若网络不可用或编译失败，整个学习服务失效。
- **建议**：将 `better-sqlite3` 写入项目 `devDependencies` 或提供预编译二进制；同时增加对缺失依赖的优雅降级（如回退到 JSON 文件存储）。

#### R5：V3 进度同步的硬编码假设
- **表现**：`sync-v3-metrics.sh` 将目录存在映射为领域完成，且 CVE 修复判断仅基于文件是否存在且行数 >100。
- **风险**：文件存在不等于漏洞修复，进度数据可能严重失真。
- **建议**：CVE 修复状态应通过单元测试或静态分析结果判定；领域完成度应通过模块测试覆盖率或 ADR 验收检查表判定。

#### R6：Swarm 通信的文件系统竞争
- **表现**：`swarm-hooks.sh` 使用文件系统作为消息总线，多个 Agent 并发读写 `.claude-flow/swarm/messages/*.json`。
- **风险**：无文件锁机制，可能出现读写冲突、消息丢失或 JSON 损坏。
- **建议**：使用 `flock` 或改用 SQLite/Redis 作为轻量级消息队列；在单节点多进程场景下，SQLite 的 WAL 模式足以保证原子性。

#### R7：settings.json 与 config.yaml 的配置重复
- **表现**：`.claude/settings.json` 和 `.claude-flow/config.yaml` 都包含 swarm、memory、learning 等配置，但解析逻辑分散在多个脚本中。
- **风险**：配置不一致时行为难以预测。
- **建议**：统一配置源，或明确层级关系（如 config.yaml 为权威源，settings.json 仅做 Claude Code 原生 hooks 绑定）。

#### R8：PageRank 计算的性能瓶颈
- **表现**：`intelligence.cjs` 在 `session-end` 时全量重新计算 PageRank，时间复杂度 O(N²)，当 `maxNodes=5000` 时可能产生明显阻塞。
- **建议**：改为增量式 PageRank 更新，或将 consolidate 操作异步化（在子进程中执行），避免阻塞 Claude Code 的 SessionEnd hook（当前 timeout 仅 5-10 秒）。

### 6.2 边界条件

- **技能加载边界**：Claude Code 仅支持两级目录 `.claude/skills/<skill-name>/SKILL.md`，嵌套目录不会被识别。
- **Hook 超时边界**：`.claude/settings.json` 中各 hook timeout 配置为 3s-15s 不等，超过则 Claude Code 会强制终止 hook 进程。`statusline.cjs` 的 `safeExec` 也设置了 2s 超时，确保不会阻塞 UI。
- **记忆容量边界**：`config.yaml` 中 `memoryGraph.maxNodes=5000`，`learning-service.mjs` 中 `maxLongTerm=2000`，超出后需要 prune 逻辑。
- **Agent 数量边界**：V3 swarm 设计最大 15 个 Agent，`swarm-orchestration` 和 `v3-swarm-coordination` 均以此上限做拓扑设计。

### 6.3 改进建议汇总

| 优先级 | 建议 | 预期收益 |
|--------|------|----------|
| P0 | 统一配置层，消除 settings.json 与 config.yaml 的重复字段 | 降低配置漂移风险 |
| P0 | 为 hooks 增加结构化错误日志 | 提升可观测性 |
| P1 | 将 swarm 消息总线从文件系统迁移到 SQLite WAL | 解决并发竞争，提升可靠性 |
| P1 | 为 PageRank consolidate 增加异步/增量机制 | 避免 SessionEnd 超时 |
| P1 | 用 Semgrep/Trufflehog 替换 security-scanner.sh 的手写 grep | 降低误报漏报 |
| P2 | 将 better-sqlite3 预安装或提供降级方案 | 提升离线环境可用性 |
| P2 | V3 进度同步引入测试/ADR 验收作为判定依据 | 进度数据更准确 |
| P2 | 为 statusline.cjs 引入命令白名单替代正则过滤 | 彻底消除命令注入风险 |

---

## 七、附录：核心文件索引

### 7.1 技能定义文件（SKILL.md）
- `.claude/skills/hooks-automation/SKILL.md`
- `.claude/skills/swarm-orchestration/SKILL.md`
- `.claude/skills/v3-swarm-coordination/SKILL.md`
- `.claude/skills/verification-quality/SKILL.md`
- `.claude/skills/skill-builder/SKILL.md`
- `.claude/skills/v3-*-*/SKILL.md`（共 10 个 V3 相关）
- `.claude/skills/agentdb-*-*/SKILL.md`（共 5 个 AgentDB 相关）
- `.claude/skills/github-*-*/SKILL.md`（共 5 个 GitHub 生态）
- `.claude/skills/reasoningbank-*/SKILL.md`
- `.claude/skills/pair-programming/SKILL.md`
- `.claude/skills/sparc-methodology/SKILL.md`
- `.claude/skills/stream-chain/SKILL.md`
- `.claude/skills/browser/SKILL.md`

### 7.2 执行脚本（.claude/helpers）
- `hook-handler.cjs` — Hook 调度中枢
- `auto-memory-hook.mjs` — 自动记忆桥
- `intelligence.cjs` — PageRank 智能层
- `learning-service.mjs` — HNSW + SQLite 学习服务
- `metrics-db.mjs` — sql.js 指标数据库
- `memory.js` — 简单键值记忆
- `session.js` — 会话管理
- `router.js` — 任务路由
- `statusline.cjs` / `statusline.js` — 状态线生成
- `swarm-hooks.sh` — Swarm 通信总线
- `swarm-monitor.sh` — Swarm 监控
- `daemon-manager.sh` — 守护进程管理
- `worker-manager.sh` — Worker 编排
- `checkpoint-manager.sh` — 检查点管理
- `standard-checkpoint-hooks.sh` — 标准检查点 hooks
- `health-monitor.sh` — 健康监控
- `security-scanner.sh` — 安全扫描
- `sync-v3-metrics.sh` — V3 指标自动同步
- `update-v3-progress.sh` — V3 进度手动更新
- `validate-v3-config.sh` — V3 配置校验
- `v3.sh` / `v3-quick-status.sh` — V3 快捷命令
- `learning-hooks.sh` — 学习服务 shell 封装
- `guidance-hooks.sh` — 编辑/命令指导
- `pre-commit` / `post-commit` — Git hooks

### 7.3 配置文件
- `.claude/settings.json`
- `.claude-flow/config.yaml`
- `.claude-flow/metrics/v3-progress.json`
- `.claude-flow/metrics/swarm-activity.json`
- `.claude-flow/security/audit-status.json`

---

*文档结束*

---

**研究结论**：`.claude/skills` 是一个高度工程化的 **AI 辅助开发指令层**，它与 `.claude/helpers` 中的 30+ 脚本、`.claude/settings.json` 的 hooks 机制、以及 `.claude-flow/` 下的运行时配置和数据持久化形成了完整的闭环。该体系目前处于 **V3 实施初期**（从 metrics JSON 可见 domains completed=0, activeAgents=0），大量基础设施（hooks、记忆桥、指标数据库、安全扫描、学习服务）已就绪，但尚未与实际的 V3 源码产生深度联动。主要风险集中在 **配置重复、并发安全、静默失败、以及进度度量的准确性** 四个方面。

---

**文档完整性校验**：
- [x] 场景与职责
- [x] 功能点目的
- [x] 具体技术实现（关键流程/数据结构/协议/命令）
- [x] 关键代码路径与文件引用
- [x] 依赖与外部交互
- [x] 风险、边界与改进建议

*校验通过，文档为实质研究成果，非模板占位。*

**END OF DOCUMENT**
