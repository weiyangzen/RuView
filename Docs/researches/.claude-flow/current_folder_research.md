# .claude-flow 目录深度研究文档

> **研究范围**: /home/sansha/Github/RuView/.claude-flow  
> **研究时间**: 2026-04-04  
> **执行器**: kimi (k2p5)  

---

## 1. 场景与职责

### 1.1 定位
`.claude-flow` 是 **Claude Flow V3** 运行时的核心配置与状态存储目录。它作为本地持久化层，支持多智能体（Swarm）协调、记忆系统（AgentDB）、神经学习（SONA）以及后台守护进程（Daemon）的运行。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **运行时配置管理** | 存储 `config.yaml`，定义 Swarm 拓扑、记忆后端、神经学习等核心参数 |
| **守护进程状态持久化** | `daemon-state.json` 记录后台 Worker 的执行统计与调度配置 |
| **指标与监控数据** | `metrics/` 目录存储各类运行时指标（代码库映射、学习进度、安全审计等） |
| **安全审计状态** | `security/audit-status.json` 跟踪 CVE 修复进度 |
| **趋势缓存** | `.trend-cache.json` 存储智能趋势数据 |

### 1.3 使用场景

1. **开发环境初始化**: 当开发者运行 `npx @claude-flow/cli@latest init` 时，自动生成此目录结构
2. **守护进程运行**: Daemon 周期性执行 Worker 任务（代码映射、安全审计、性能优化等）
3. **多智能体协调**: Swarm 系统通过此目录共享状态与配置
4. **记忆持久化**: AgentDB 的记忆数据存储在配置的 `persistPath` 指向的位置

---

## 2. 功能点目的

### 2.1 配置管理 (config.yaml)

**目的**: 定义 Claude Flow V3 的运行时行为

**关键配置项**:

```yaml
# Swarm 配置 - 多智能体协调
swarm:
  topology: hierarchical-mesh  # 拓扑结构：分层网格（推荐用于10+智能体）
  maxAgents: 15                # 最大智能体数量
  autoScale: true              # 自动扩缩容
  coordinationStrategy: consensus  # 协调策略：共识机制

# 记忆系统配置 - AgentDB 后端
memory:
  backend: hybrid              # 后端类型：混合模式
  enableHNSW: true             # HNSW 索引：150x-12,500x 搜索加速
  persistPath: .claude-flow/data   # 数据持久化路径
  cacheSize: 100               # 缓存大小
  # ADR-049: 自学习记忆
  learningBridge:
    enabled: true
    sonaMode: balanced
    confidenceDecayRate: 0.005     # 置信度衰减率（每小时）
    accessBoostAmount: 0.03        # 访问增益
    consolidationThreshold: 10     # 合并阈值
  memoryGraph:
    enabled: true
    pageRankDamping: 0.85          # PageRank 阻尼系数
    maxNodes: 5000
    similarityThreshold: 0.8

# 神经网络配置
neural:
  enabled: true
  modelPath: .claude-flow/neural

# Hooks 系统配置
hooks:
  enabled: true
  autoExecute: true

# MCP 服务器配置
mcp:
  autoStart: false
  port: 3000
```

### 2.2 守护进程状态 (daemon-state.json)

**目的**: 持久化后台 Worker 的执行状态与调度信息

**数据结构**:

```typescript
interface DaemonState {
  running: boolean;           // 守护进程运行状态
  startedAt: string;          // ISO 8601 启动时间
  workers: {
    [workerType: string]: {
      runCount: number;       // 总执行次数
      successCount: number;   // 成功次数
      failureCount: number;   // 失败次数
      averageDurationMs: number;  // 平均执行时长
      lastRun: string;        // 上次执行时间
      nextRun: string;        // 下次计划执行时间
      isRunning: boolean;     // 是否正在执行
    }
  };
  config: {
    autoStart: boolean;
    logDir: string;
    stateFile: string;
    maxConcurrent: number;      // 最大并发 Worker 数
    workerTimeoutMs: number;    // Worker 超时时间（5分钟）
    resourceThresholds: {
      maxCpuLoad: number;
      minFreeMemoryPercent: number;
    };
    workers: WorkerConfig[];    // Worker 配置数组
  };
  savedAt: string;
}
```

**Worker 类型定义**:

| Worker | 间隔 | 优先级 | 用途 |
|--------|------|--------|------|
| `map` | 15分钟 | normal | 代码库映射 |
| `audit` | 10分钟 | critical | 安全分析 |
| `optimize` | 15分钟 | high | 性能优化 |
| `consolidate` | 30分钟 | low | 记忆合并 |
| `testgaps` | 20分钟 | normal | 测试覆盖率分析 |
| `predict` | 10分钟 | low | 预测性预加载（禁用）|
| `document` | 60分钟 | low | 自动文档（禁用）|

### 2.3 指标收集 (metrics/)

**目的**: 存储各类运行时指标，支持监控与分析

#### 2.3.1 codebase-map.json
```json
{
  "timestamp": "2026-02-28T16:13:19.193Z",
  "projectRoot": "/home/user/wifi-densepose",
  "structure": {
    "hasPackageJson": false,
    "hasTsConfig": false,
    "hasClaudeConfig": true,
    "hasClaudeFlow": true
  },
  "scannedAt": 1772295199193  // Unix 时间戳（毫秒）
}
```

#### 2.3.2 v3-progress.json
```json
{
  "version": "3.0.0",
  "initialized": "2026-02-28T16:04:10.841Z",
  "domains": {
    "completed": 0,
    "total": 5,
    "status": "INITIALIZING"  // 领域驱动设计进度
  },
  "ddd": {
    "progress": 0,
    "modules": 0,
    "totalFiles": 0,
    "totalLines": 0
  },
  "swarm": {
    "activeAgents": 0,
    "maxAgents": 15,
    "topology": "hierarchical-mesh"
  },
  "learning": {
    "status": "READY",
    "patternsLearned": 0,
    "sessionsCompleted": 0
  }
}
```

#### 2.3.3 security-audit.json
```json
{
  "timestamp": "2026-03-06T13:17:27.368Z",
  "mode": "local",  // 审计模式：local/remote
  "checks": {
    "envFilesProtected": true,
    "gitIgnoreExists": true,
    "noHardcodedSecrets": true
  },
  "riskLevel": "low",
  "recommendations": []
}
```

#### 2.3.4 learning.json
```json
{
  "initialized": "2026-02-28T16:04:10.843Z",
  "routing": {
    "accuracy": 0,      // 路由准确率
    "decisions": 0      // 决策次数
  },
  "patterns": {
    "shortTerm": 0,     // 短期记忆模式数
    "longTerm": 0,      // 长期记忆模式数
    "quality": 0        // 模式质量评分
  },
  "sessions": {
    "total": 0,
    "current": null
  }
}
```

#### 2.3.5 swarm-activity.json
```json
{
  "timestamp": "2026-02-28T16:04:10.842Z",
  "processes": {
    "agentic_flow": 0,   // agentic-flow 进程数
    "mcp_server": 0,     // MCP 服务器进程数
    "estimated_agents": 0  // 估计智能体数
  },
  "swarm": {
    "active": false,
    "agent_count": 0,
    "coordination_active": false
  },
  "integration": {
    "agentic_flow_active": false,
    "mcp_active": false
  }
}
```

#### 2.3.6 consolidation.json
```json
{
  "timestamp": "2026-02-28T16:05:19.091Z",
  "patternsConsolidated": 0,
  "memoryCleaned": 0,
  "duplicatesRemoved": 0
}
```

### 2.4 安全审计 (security/audit-status.json)

**目的**: 跟踪安全漏洞（CVE）的修复进度

```json
{
  "initialized": "2026-02-28T16:04:10.843Z",
  "status": "PENDING",     // PENDING/RUNNING/COMPLETED
  "cvesFixed": 0,
  "totalCves": 3,          // 已知 CVE 数量
  "lastScan": null
}
```

### 2.5 趋势缓存 (.trend-cache.json)

**目的**: 存储智能趋势数据，用于预测与优化

```json
{
  "intelligence": 7,       // 智能评分（0-10）
  "timestamp": 1774922079152  // Unix 时间戳
}
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 Worker 调度流程

```
┌─────────────────────────────────────────────────────────────┐
│                      Daemon 调度器                           │
├─────────────────────────────────────────────────────────────┤
│  1. 加载 daemon-state.json 获取上次执行状态                   │
│  2. 遍历 workers 配置，检查是否到达执行时间                     │
│  3. 检查资源阈值（CPU 负载、内存使用率）                        │
│  4. 按优先级排序，选择可执行的 Worker                          │
│  5. 检查 maxConcurrent，确保不超限                            │
│  6. 执行 Worker 任务                                          │
│  7. 更新执行统计（runCount, successCount, failureCount）      │
│  8. 计算下次执行时间（currentTime + intervalMs + offsetMs）    │
│  9. 保存状态到 daemon-state.json                              │
└─────────────────────────────────────────────────────────────┘
```

#### 3.1.2 记忆学习流程（ADR-049）

```
┌─────────────────────────────────────────────────────────────┐
│                  LearningBridge 学习流程                     │
├─────────────────────────────────────────────────────────────┤
│  RETRIEVE → JUDGE → DISTILL → CONSOLIDATE                   │
│                                                             │
│  1. RETRIEVE: HNSW 向量搜索检索相关记忆                       │
│  2. JUDGE: 评估成功/失败，更新置信度                          │
│     - 访问时: confidence += accessBoostAmount (0.03)         │
│     - 每小时: confidence -= confidenceDecayRate (0.005)      │
│  3. DISTILL: LoRA 学习提取，生成模式                          │
│  4. CONSOLIDATE: EWC++ 防止灾难性遗忘                         │
│     - 合并阈值: consolidationThreshold (10)                  │
└─────────────────────────────────────────────────────────────┘
```

#### 3.1.3 知识图谱构建流程

```
┌─────────────────────────────────────────────────────────────┐
│                    MemoryGraph 构建流程                      │
├─────────────────────────────────────────────────────────────┤
│  1. 从记忆条目构建节点（maxNodes: 5000）                      │
│  2. 基于相似度创建边（similarityThreshold: 0.8）              │
│  3. 执行 PageRank 算法（damping: 0.85）                       │
│  4. 社区检测，分组相关知识                                    │
│  5. 图感知排序：混合向量相似度 + 结构评分                     │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 数据结构

#### 3.2.1 时间戳格式

所有时间戳使用 **ISO 8601** 格式（UTC）:
```
2026-02-28T16:04:10.841Z
```

部分指标使用 **Unix 时间戳**（毫秒）:
```
1772295199193
```

#### 3.2.2 Worker 优先级枚举

```typescript
type WorkerPriority = 'critical' | 'high' | 'normal' | 'low';
```

#### 3.2.3 Swarm 拓扑枚举

```typescript
type SwarmTopology = 
  | 'hierarchical'      // 分层：Queen 直接控制 Workers
  | 'mesh'              // 网格：全连接对等网络
  | 'hierarchical-mesh' // 分层网格：V3 推荐（10+ 智能体）
  | 'ring'              // 环形：顺序工作流
  | 'star'              // 星形：中央协调器
  | 'adaptive';         // 自适应：基于负载动态调整
```

#### 3.2.4 协调策略枚举

```typescript
type CoordinationStrategy = 
  | 'consensus'    // 共识机制
  | 'balanced'     // 均衡分配
  | 'specialized'  // 专业化：明确角色，无重叠（防漂移）
  | 'adaptive';    // 自适应：动态任务路由
```

### 3.3 协议与接口

#### 3.3.1 MCP (Model Context Protocol)

- **端口**: 3000（可配置）
- **启动方式**: 手动（`autoStart: false`）
- **集成命令**:
  ```bash
  claude mcp add claude-flow -- npx -y @claude-flow/cli@latest
  ```

#### 3.3.2 CLI 命令接口

核心命令类别（26 个命令，140+ 子命令）:

| 类别 | 命令数 | 用途 |
|------|--------|------|
| Core | 12 | 初始化、智能体、Swarm、记忆、MCP、任务、会话、配置、状态、工作流、Hooks、Hive-Mind |
| Advanced | 14 | 守护进程、神经、安全、性能、提供商、插件、部署、嵌入、声明、迁移、进程、诊断、补全 |

### 3.4 文件组织约定

```
.claude-flow/
├── config.yaml           # 运行时配置（必需）
├── daemon-state.json     # 守护进程状态（运行时生成）
├── CAPABILITIES.md       # 能力参考文档（生成）
├── .gitignore           # Git 忽略规则
├── .trend-cache.json    # 趋势缓存
├── metrics/             # 指标数据
│   ├── codebase-map.json
│   ├── v3-progress.json
│   ├── security-audit.json
│   ├── learning.json
│   ├── swarm-activity.json
│   └── consolidation.json
├── security/            # 安全数据
│   └── audit-status.json
├── data/                # 记忆存储（Git 忽略）
├── logs/                # 操作日志（Git 忽略）
├── sessions/            # 会话状态（Git 忽略）
├── neural/              # 神经网络模型（Git 忽略）
├── hooks/               # 自定义 Hooks（可选）
├── agents/              # 智能体配置（可选）
└── workflows/           # 工作流模板（可选）
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心配置文件

| 文件路径 | 用途 | 关键字段 |
|----------|------|----------|
| `/home/sansha/Github/RuView/.claude-flow/config.yaml` | 运行时配置 | swarm.topology, memory.backend, neural.enabled |
| `/home/sansha/Github/RuView/.claude-flow/daemon-state.json` | 守护进程状态 | workers, config.workers, running |

### 4.2 指标文件

| 文件路径 | 用途 | 消费方 |
|----------|------|--------|
| `/home/sansha/Github/RuView/.claude-flow/metrics/codebase-map.json` | 代码库结构映射 | map Worker |
| `/home/sansha/Github/RuView/.claude-flow/metrics/v3-progress.json` | V3 实现进度 | status 命令 |
| `/home/sansha/Github/RuView/.claude-flow/metrics/security-audit.json` | 安全审计结果 | audit Worker |
| `/home/sansha/Github/RuView/.claude-flow/metrics/learning.json` | 学习系统状态 | neural 命令 |
| `/home/sansha/Github/RuView/.claude-flow/metrics/swarm-activity.json` | Swarm 活动监控 | swarm status 命令 |
| `/home/sansha/Github/RuView/.claude-flow/metrics/consolidation.json` | 记忆合并统计 | consolidate Worker |

### 4.3 安全文件

| 文件路径 | 用途 | 关键字段 |
|----------|------|----------|
| `/home/sansha/Github/RuView/.claude-flow/security/audit-status.json` | CVE 修复状态 | status, cvesFixed, totalCves |

### 4.4 缓存文件

| 文件路径 | 用途 | 数据格式 |
|----------|------|----------|
| `/home/sansha/Github/RuView/.claude-flow/.trend-cache.json` | 智能趋势缓存 | {intelligence: number, timestamp: number} |

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 版本 | 用途 |
|------|------|------|
| `@claude-flow/cli` | 3.0.0 | CLI 工具，读写本目录所有文件 |
| `agentic-flow` | 3.0.0-alpha.1 | 核心协调 + ReasoningBank + Router |
| `agentdb` | 3.0.0-alpha.10 | 向量数据库 + 8 控制器 |
| `@ruvector/attention` | 0.1.3 | Flash Attention 实现 |
| `@ruvector/sona` | 0.1.5 | 神经学习（SONA）|

### 5.2 外部工具交互

| 工具 | 交互方式 | 用途 |
|------|----------|------|
| `claude` (Claude Code CLI) | MCP 协议 | AI 驱动的代码操作 |
| `npx` | 命令执行 | 运行 Claude Flow CLI |
| `git` | 文件监控 | 代码库变更检测（map Worker）|

### 5.3 项目内部依赖

| 依赖方 | 依赖关系 | 说明 |
|--------|----------|------|
| `.claude/` 目录 | 记忆作用域 | AgentMemoryScope 使用 `.claude/agent-memory/` 等路径 |
| 项目根目录 | 代码库映射 | map Worker 扫描项目结构 |

### 5.4 网络交互

| 场景 | 协议 | 端口 | 说明 |
|------|------|------|------|
| MCP 服务器 | MCP | 3000 | 可选，需手动启动 |
| 安全审计 | HTTPS | 443 | 远程模式时连接安全服务 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数据一致性风险
- **风险**: `daemon-state.json` 在并发写入时可能损坏
- **现状**: 无文件锁机制
- **影响**: 守护进程状态丢失，Worker 调度异常

#### 6.1.2 资源耗尽风险
- **风险**: Worker 任务长时间运行占用资源
- **现状**: 虽有 `workerTimeoutMs: 300000`（5分钟），但 `maxConcurrent: 2` 可能不足
- **影响**: 高优先级 Worker（audit）被阻塞

#### 6.1.3 路径硬编码风险
- **风险**: `daemon-state.json` 中 `logDir` 和 `stateFile` 使用绝对路径
- **现状**: `/Users/cohen/GitHub/ruvnet/RuView/.claude-flow/...`
- **影响**: 目录迁移后路径失效

#### 6.1.4 Worker 失败累积
- **现状**: audit Worker 45 次执行全部失败，optimize Worker 34 次执行全部失败
- **影响**: 安全审计和性能优化功能实际不可用

### 6.2 边界条件

#### 6.2.1 文件大小边界
- **metrics 文件**: 当前均为小文件（<1KB），无滚动机制
- **data/ 目录**: 记忆数据可能增长，受 `maxNodes: 5000` 限制

#### 6.2.2 时间边界
- **Worker 调度**: 使用系统时间，无时区处理
- **时间戳精度**: 毫秒级，满足需求

#### 6.2.3 并发边界
- **maxConcurrent**: 2 个 Worker 同时运行
- **资源阈值**: CPU 负载 < 2，内存使用率 > 20%

### 6.3 改进建议

#### 6.3.1 高优先级改进

1. **修复 Worker 失败问题**
   ```yaml
   # 建议：添加错误重试与告警机制
   workers:
     - type: audit
       retryOnFailure: true
       maxRetries: 3
       alertAfterConsecutiveFailures: 5
   ```

2. **实现文件锁机制**
   ```typescript
   // 建议：写入 daemon-state.json 时使用文件锁
   import { lock } from 'proper-lockfile';
   await lock(stateFilePath);
   await writeFile(stateFilePath, data);
   await unlock(stateFilePath);
   ```

3. **路径相对化**
   ```json
   // 建议：使用相对于项目根目录的路径
   {
     "logDir": ".claude-flow/logs",
     "stateFile": ".claude-flow/daemon-state.json"
   }
   ```

#### 6.3.2 中优先级改进

4. **指标数据滚动**
   ```yaml
   # 建议：配置指标文件滚动策略
   metrics:
     rotation:
       enabled: true
       maxSize: 10MB
       maxFiles: 5
   ```

5. **Worker 优先级动态调整**
   ```typescript
   // 建议：根据失败率自动调整优先级
   if (failureRate > 0.5) {
     priority = Math.max(priority - 1, 'low');
   }
   ```

#### 6.3.3 低优先级改进

6. **配置验证**
   ```typescript
   // 建议：启动时验证配置Schema
   import { validate } from 'jsonschema';
   validate(config, claudeFlowSchema);
   ```

7. **指标可视化**
   ```yaml
   # 建议：添加指标导出端点
   metrics:
     export:
       enabled: true
       format: prometheus
       port: 9090
   ```

### 6.4 监控建议

| 监控项 | 阈值 | 告警方式 |
|--------|------|----------|
| Worker 失败率 | > 20% | 日志 + CLI 提示 |
| 磁盘使用率 | > 80% | 日志 |
| 内存使用率 | < 20% | 暂停低优先级 Worker |
| 状态文件大小 | > 1MB | 日志（可能异常）|

---

## 7. 附录

### 7.1 文件清单

```
/home/sansha/Github/RuView/.claude-flow/
├── .gitignore                    # Git 忽略规则
├── .trend-cache.json            # 趋势缓存（1行JSON）
├── CAPABILITIES.md              # 能力参考文档（403行）
├── config.yaml                  # 运行时配置（43行）
├── daemon-state.json            # 守护进程状态（135行）
├── metrics/
│   ├── codebase-map.json        # 代码库映射（11行）
│   ├── consolidation.json       # 合并统计（6行）
│   ├── learning.json            # 学习状态（17行）
│   ├── security-audit.json      # 安全审计（12行）
│   ├── swarm-activity.json      # Swarm 活动（18行）
│   └── v3-progress.json         # V3 进度（26行）
└── security/
    └── audit-status.json        # 审计状态（8行）
```

### 7.2 版本信息

- **Claude Flow Version**: 3.0.0
- **Config Generated**: 2026-02-28T16:04:10.837Z
- **Last Daemon Start**: 2026-03-09T15:26:00.921Z

### 7.3 相关文档

| 文档 | 路径 | 说明 |
|------|------|------|
| CLAUDE.md | `/home/sansha/Github/RuView/CLAUDE.md` | 项目级 Claude 配置 |
| Skills | `/home/sansha/Github/RuView/.claude/skills/` | 技能定义 |
