# statusline.cjs 深度研究报告

## 文件信息
- **路径**: `.claude/helpers/statusline.cjs`
- **大小**: 29,451 bytes
- **类型**: Node.js CommonJS 模块
- **用途**: Claude Flow V3 优化版状态栏生成器

---

## 场景与职责

### 核心场景
`statusline.cjs` 是 Claude Flow V3 系统的**实时状态展示引擎**，在以下场景发挥作用：

1. **开发环境状态监控**: 作为 VS Code / Claude Code 集成状态栏的数据源
2. **V3 实现进度追踪**: 展示 DDD 领域驱动设计各域完成度
3. **Swarm 集群状态可视化**: 显示活跃 Agent 数量、协调状态
4. **安全审计状态**: 展示 CVE 修复进度
5. **性能指标监控**: AgentDB 向量数量、HNSW 索引加速比

### 主要职责
- 收集并聚合多维度系统状态数据
- 生成 ANSI 彩色终端输出或 JSON 格式数据
- 从 stdin 接收 Claude Code 会话数据（模型、上下文、成本）
- 提供 `--json` 和 `--compact` 命令行选项支持

---

## 功能点目的

### 1. Git 信息聚合
**目的**: 在单行状态栏中展示分支、变更、同步状态
- 通过单次 shell 调用获取: user.name、branch、porcelain status、upstream diff
- 解析 porcelain 状态计算 staged/modified/untracked 数量
- 计算 ahead/behind 提交数

### 2. 模型检测
**目的**: 识别当前使用的 Claude 模型版本
- 首选从 stdin JSON 解析 `model.display_name`
- 回退到 `~/.claude.json` 项目配置解析
- 回退到 `settings.json` 中的 model 字段
- 映射模型 ID 到友好名称 (Opus 4.6 / Sonnet 4.6 / Haiku 4.5)

### 3. V3 进度追踪
**目的**: 量化 DDD 领域实现进度
- 从 `ddd-progress.json` 读取进度百分比
- 根据学习模式数量推算领域完成度:
  - 500+ patterns = 5/5 domains
  - 200+ patterns = 4/5 domains
  - 100+ patterns = 3/5 domains
  - 50+ patterns = 2/5 domains
  - 10+ patterns = 1/5 domains

### 4. 安全状态监控
**目的**: 追踪 CVE 修复状态
- 从 `audit-status.json` 读取状态
- 扫描 `.claude/security-scans/` 目录中的 JSON 文件数估算修复进度
- 状态分级: CLEAN (3/3)、IN_PROGRESS (1-2/3)、PENDING (0/3)

### 5. Swarm 状态检测
**目的**: 监控 Agent 集群活动
- 从 `swarm-activity.json` 读取 agent_count 和 coordination_active
- 从 `v3-progress.json` 读取 swarm 数据作为回退

### 6. AgentDB 统计
**目的**: 展示向量数据库规模
- 扫描多个路径的 memory.db 文件大小估算向量数量
- 检测 HNSW 索引文件 (`hnsw.index`)
- 计算加速比: 10x (基础) / 150x (>1000 向量) / 12500x (>10000 向量)

### 7. 测试统计
**目的**: 量化测试覆盖
- 递归扫描测试目录统计测试文件数量
- 估算测试用例数 (文件数 × 4)

---

## 具体技术实现

### 关键数据结构

```javascript
// 配置常量
CONFIG = { maxAgents: 15 }

// ANSI 颜色映射表
c = {
  reset: '\x1b[0m',
  bold: '\x1b[1m',
  dim: '\x1b[2m',
  red: '\x1b[0;31m',
  green: '\x1b[0;32m',
  // ... 更多颜色
}

// Git 信息结构
{
  name: string,        // git user.name
  gitBranch: string,   // 当前分支
  modified: number,    // 修改文件数
  untracked: number,   // 未跟踪文件数
  staged: number,      // 暂存文件数
  ahead: number,       // 领先上游提交数
  behind: number       // 落后上游提交数
}

// V3 进度结构
{
  domainsCompleted: number,    // 已完成领域数
  totalDomains: number,        // 总领域数 (5)
  dddProgress: number,         // DDD 进度百分比
  patternsLearned: number,     // 学习模式数
  sessionsCompleted: number    // 完成会话数
}

// AgentDB 统计
{
  vectorCount: number,   // 向量数量
  dbSizeKB: number,      // 数据库大小 KB
  namespaces: number,    // 命名空间数
  hasHnsw: boolean       // 是否有 HNSW 索引
}
```

### 关键流程

#### 1. 安全命令执行 (safeExec)
```javascript
function safeExec(cmd, timeoutMs = 2000) {
  // 1. 验证命令类型为字符串
  // 2. 检查危险字符: ; & | ` $ ( ) { } [ ] < > ' " \
  // 3. 允许 sh -c '...' 安全模式
  // 4. 执行并捕获输出，失败返回空字符串
}
```

#### 2. Git 信息批量获取
```bash
# 单次 shell 调用获取所有 git 信息
git config user.name 2>/dev/null || echo user
echo "---SEP---"
git branch --show-current 2>/dev/null
echo "---SEP---"
git status --porcelain 2>/dev/null
echo "---SEP---"
git rev-list --left-right --count HEAD...@{upstream} 2>/dev/null || echo "0 0"
```

#### 3. Stdin 数据解析 (Claude Code 集成)
```javascript
function getStdinData() {
  // 1. 检查 process.stdin.isTTY (手动运行则跳过)
  // 2. 同步读取 fd 0 (Buffer.alloc(4096) 循环读取)
  // 3. 解析 JSON 提取 model/context/cost 信息
}
```

#### 4. 状态栏渲染流程
```javascript
function generateStatusline() {
  // 1. 收集所有数据 (git, model, progress, security, swarm, system, adrs, hooks, agentdb, tests, session, integration)
  // 2. 构建 Header (用户、分支、模型、会话时长、成本)
  // 3. 渲染 DDD Domains 进度条
  // 4. 渲染 Swarm + Security + Memory + Intelligence 行
  // 5. 渲染 Architecture (ADR + DDD + Security) 行
  // 6. 渲染 AgentDB + Tests + Integration 行
}
```

### 文件搜索路径优先级

#### Memory DB 搜索路径
1. `.swarm/memory.db`
2. `.claude-flow/memory.db`
3. `.claude/memory.db`
4. `data/memory.db`
5. `.agentdb/memory.db`

#### HNSW 索引搜索路径
1. `.swarm/hnsw.index`
2. `.claude-flow/hnsw.index`

#### ADR 文件搜索路径
1. `v3/implementation/adrs/`
2. `docs/adrs/`
3. `.claude-flow/adrs/`

---

## 关键代码路径与文件引用

### 读取的文件
| 文件路径 | 用途 |
|---------|------|
| `~/.claude.json` | 模型使用历史 |
| `.claude/settings.json` | 模型配置、Hooks 状态 |
| `.claude/settings.local.json` | 本地设置覆盖 |
| `.claude-flow/metrics/ddd-progress.json` | DDD 进度 |
| `.claude-flow/metrics/swarm-activity.json` | Swarm 活动 |
| `.claude-flow/metrics/v3-progress.json` | V3 进度 |
| `.claude-flow/metrics/learning.json` | 学习统计 |
| `.claude-flow/security/audit-status.json` | 安全审计状态 |
| `.claude/sessions/*.json` | 会话文件计数 |
| `.claude/security-scans/*.json` | 安全扫描计数 |

### 生成的输出格式

#### 终端状态栏 (默认)
```
▊ Claude Flow V3 ● username  │  ⎇ branch +1~2  │  Sonnet 4.6  │  ⏱ 15m  │  ● 45% ctx  │  $0.25
─────────────────────────────────────────────────────
🏗️  DDD Domains    [●●●○○]  3/5    ⚡ HNSW 150x
🤖 Swarm  ◉ [ 8/15]  👥 3    🔴 CVE 1/3    💾 128MB    🧠  75%
🔧 Architecture    ADRs ●2/3  │  DDD ● 60%  │  Security ●IN_PROGRESS
📊 AgentDB    Vectors ●5000⚡  │  Size 2.5MB  │  Tests ●12 (~48 cases)  │  MCP ●1/1  ◆DB  ◆API
```

#### JSON 输出 (`--json`)
```json
{
  "user": { "name": "...", "gitBranch": "...", "modelName": "..." },
  "v3Progress": { "domainsCompleted": 3, "totalDomains": 5, ... },
  "security": { "status": "IN_PROGRESS", "cvesFixed": 1, "totalCves": 3 },
  "swarm": { "activeAgents": 8, "maxAgents": 15, "coordinationActive": true },
  "system": { "memoryMB": 128, "contextPct": 45, "intelligencePct": 75, "subAgents": 3 },
  "adrs": { "count": 3, "implemented": 2, "compliance": 67 },
  "hooks": { "enabled": 5, "total": 17 },
  "agentdb": { "vectorCount": 5000, "dbSizeKB": 2560, "namespaces": 1, "hasHnsw": true },
  "tests": { "testFiles": 12, "testCases": 48 },
  "git": { "modified": 2, "untracked": 0, "staged": 1, "ahead": 1, "behind": 0 },
  "lastUpdated": "2026-04-05T05:43:32.232Z"
}
```

---

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|-----|------|
| `node` | 运行时环境 |
| `git` | 版本控制信息 |
| `jq` | (可选) JSON 处理 (被调用方可能使用) |

### Node.js 内置模块
| 模块 | 用途 |
|-----|------|
| `fs` | 文件系统操作 |
| `path` | 路径处理 |
| `child_process.execSync` | 同步执行 shell 命令 |
| `os` | 获取用户主目录 |

### 被调用方式
1. **Claude Code 状态栏**: 通过 `.claude/settings.json` 配置:
   ```json
   "statusLine": {
     "type": "command",
     "command": "node \"$CLAUDE_PROJECT_DIR/.claude/helpers/statusline.cjs\""
   }
   ```
2. **手动执行**: `node .claude/helpers/statusline.cjs [--json|--compact]`
3. **其他脚本调用**: 如 `v3.sh` 通过 `statusline.sh` 间接调用

---

## 风险、边界与改进建议

### 潜在风险

1. **命令注入风险** (已缓解)
   - 风险: `safeExec` 处理用户输入可能导致命令注入
   - 现状: 已实现危险字符检查 `[;&|`$(){}[\]<>]'"\\]`
   - 建议: 考虑使用参数化命令而非字符串拼接

2. **文件系统竞争条件**
   - 风险: 多进程同时读写 metrics JSON 文件
   - 现状: 使用简单的 read/write，无文件锁
   - 建议: 使用原子写入模式或文件锁

3. **内存泄漏风险**
   - 风险: `_settingsCache` 和 `_stdinData` 缓存无过期机制
   - 现状: 进程退出前缓存持续存在
   - 建议: 长驻进程场景下添加缓存 TTL

4. **Git 解析脆弱性**
   - 风险: 依赖 `---SEP---` 分隔符，若 git 输出包含该字符串会解析错误
   - 建议: 使用更稳健的分隔符或 JSON 输出格式

### 边界情况

1. **无 Git 仓库**: `safeExec` 返回空，所有 git 相关字段为默认值
2. **无 Claude Code stdin**: 自动检测 `isTTY`，回退到文件检测
3. **缺失 metrics 文件**: 每个 `readJSON` 都有 null 检查，提供合理默认值
4. **超大仓库**: 测试文件扫描限制深度为 2，避免递归过深

### 改进建议

1. **性能优化**
   - 添加文件修改时间缓存，避免重复读取未变更的 JSON
   - 使用 `fs.watch` 监听 metrics 文件变化实现增量更新

2. **功能增强**
   - 添加 WebSocket 模式支持实时推送状态更新
   - 支持自定义主题/配色方案
   - 添加历史趋势数据展示

3. **健壮性提升**
   - 添加 JSON Schema 验证读取的 metrics 文件
   - 实现文件锁机制避免并发写入冲突
   - 添加更详细的错误日志

4. **代码重构**
   - 将数据收集逻辑拆分为独立模块
   - 使用 TypeScript 添加类型安全
   - 添加单元测试覆盖核心逻辑
