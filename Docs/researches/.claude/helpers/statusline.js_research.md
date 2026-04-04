# statusline.js 深度研究报告

## 文件信息
- **路径**: `.claude/helpers/statusline.js`
- **大小**: 10,343 bytes
- **类型**: Node.js CommonJS 模块
- **用途**: Claude Flow V3 基础状态栏生成器

---

## 场景与职责

### 核心场景
`statusline.js` 是 `statusline.cjs` 的**简化版本**，作为早期/备用状态栏实现：

1. **基础状态展示**: 在终端显示 Claude Flow V3 核心指标
2. **轻量级监控**: 不依赖复杂文件结构的快速状态检查
3. **向后兼容**: 为不支持 `.cjs` 扩展名的环境提供回退

### 主要职责
- 收集基础系统指标（学习统计、安全状态、Swarm 状态）
- 生成简化版 ANSI 彩色状态栏
- 提供 `--json` 和 `--compact` 输出选项
- 通过 `ps aux` 检测活跃进程

---

## 功能点目的

### 1. 用户信息获取 (getUserInfo)
**目的**: 识别当前用户和 Git 上下文
- 执行 `git config user.name` 获取用户名
- 执行 `git branch --show-current` 获取当前分支
- 默认模型名称为 "Opus 4.5"

### 2. 学习统计 (getLearningStats)
**目的**: 估算系统学习进度
- 扫描多个路径的 `memory.db` 文件:
  - `.swarm/memory.db`
  - `.claude/memory.db`
  - `data/memory.db`
- 通过文件大小估算 patterns 数量 (sizeKB / 2)
- 扫描 `.claude/sessions/*.json` 统计会话数

### 3. V3 进度计算 (getV3Progress)
**目的**: 基于学习数据推算 DDD 领域完成度
- 根据 patterns 数量映射到 domains:
  - 500+ → 5 domains
  - 200+ → 4 domains
  - 100+ → 3 domains
  - 50+ → 2 domains
  - 10+ → 1 domain
- 计算 DDD 进度百分比

### 4. 安全状态 (getSecurityStatus)
**目的**: 检查 CVE 修复进度
- 扫描 `.claude/security-scans/*.json` 文件数
- 扫描 `.swarm/security/*audit*` 文件
- 状态分级: CLEAN (3/3)、IN_PROGRESS (1-2/3)、PENDING (0/3)

### 5. Swarm 状态 (getSwarmStatus)
**目的**: 检测 Agent 集群活动
- 执行 `ps aux | grep -c agentic-flow` 统计进程数
- 计算活跃 Agent 数量 (进程数 - 1，排除 grep 自身)

### 6. 系统指标 (getSystemMetrics)
**目的**: 收集资源使用和学习指标
- 通过 `ps aux` 统计 node/agentic/claude 进程内存使用
- 回退到 `process.memoryUsage().heapUsed`
- 计算 intelligencePct: min(100, patterns / 10)
- 计算 contextPct: min(100, sessions * 5)

---

## 具体技术实现

### 关键数据结构

```javascript
// 配置对象
CONFIG = {
  enabled: true,
  showProgress: true,
  showSecurity: true,
  showSwarm: true,
  showHooks: true,
  showPerformance: true,
  refreshInterval: 30000,    // 30秒刷新间隔
  maxAgents: 15,
  topology: 'hierarchical-mesh'
}

// ANSI 颜色映射
const c = {
  reset: '\x1b[0m',
  bold: '\x1b[1m',
  dim: '\x1b[2m',
  red: '\x1b[0;31m',
  green: '\x1b[0;32m',
  yellow: '\x1b[0;33m',
  blue: '\x1b[0;34m',
  purple: '\x1b[0;35m',
  cyan: '\x1b[0;36m',
  brightRed: '\x1b[1;31m',
  brightGreen: '\x1b[1;32m',
  brightYellow: '\x1b[1;33m',
  brightBlue: '\x1b[1;34m',
  brightPurple: '\x1b[1;35m',
  brightCyan: '\x1b[1;36m',
  brightWhite: '\x1b[1;37m'
}
```

### 关键流程

#### 1. 进度条渲染
```javascript
function progressBar(current, total) {
  const width = 5;
  const filled = Math.round((current / total) * width);
  const empty = width - filled;
  return '[' + '●'.repeat(filled) + '○'.repeat(empty) + ']';
}
// 输出示例: [●●●○○]
```

#### 2. 状态栏生成流程
```javascript
function generateStatusline() {
  // 1. 收集数据
  const user = getUserInfo();
  const progress = getV3Progress();
  const security = getSecurityStatus();
  const swarm = getSwarmStatus();
  const system = getSystemMetrics();
  
  // 2. 构建 Header
  // 格式: ▊ Claude Flow V3 ● username │ ⎇ branch │ Opus 4.5
  
  // 3. 渲染 DDD Domains 行
  // 格式: 🏗️  DDD Domains [●●●○○] 3/5 ⚡ 1.0x → 2.49x-7.47x
  
  // 4. 渲染 Swarm + Security + Memory 行
  // 格式: 🤖 Swarm ◉ [ 8/15] 👥 3 🟢 CVE 2/3 💾 128MB 📂 45% 🧠 75%
  
  // 5. 渲染 Architecture 行
  // 格式: 🔧 Architecture DDD ●60% │ Security ●CLEAN │ Memory ●AgentDB │ Integration ●
}
```

#### 3. JSON 输出结构
```javascript
function generateJSON() {
  return {
    user: getUserInfo(),
    v3Progress: getV3Progress(),
    security: getSecurityStatus(),
    swarm: getSwarmStatus(),
    system: getSystemMetrics(),
    performance: {
      flashAttentionTarget: '2.49x-7.47x',
      searchImprovement: '150x-12,500x',
      memoryReduction: '50-75%'
    },
    lastUpdated: new Date().toISOString()
  };
}
```

---

## 关键代码路径与文件引用

### 读取的文件
| 文件路径 | 用途 |
|---------|------|
| `.swarm/memory.db` | 学习模式估算 |
| `.claude/memory.db` | 学习模式估算 |
| `data/memory.db` | 学习模式估算 |
| `.claude/sessions/*.json` | 会话计数 |
| `.claude/security-scans/*.json` | CVE 修复计数 |
| `.swarm/security/*audit*` | 安全审计计数 |

### 执行的命令
| 命令 | 用途 |
|-----|------|
| `git config user.name` | 获取用户名 |
| `git branch --show-current` | 获取当前分支 |
| `ps aux \| grep -c agentic-flow` | 统计 Agent 进程 |
| `ps aux \| grep -E "(node\|agentic\|claude)"` | 统计内存使用 |
| `ps aux \| grep -c "claude-flow.*agent"` | 统计子 Agent |

---

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|-----|------|------|
| `node` | 运行时 | 是 |
| `git` | 版本控制信息 | 否 (容错) |
| `ps` | 进程统计 | 否 (有回退) |

### Node.js 内置模块
| 模块 | 用途 |
|-----|------|
| `fs` | 文件系统检查 |
| `path` | 路径拼接 |
| `child_process.execSync` | 执行 shell 命令 |

### 调用方式
```bash
# 终端输出
node statusline.js

# JSON 输出
node statusline.js --json

# 紧凑 JSON
node statusline.js --compact
```

---

## 风险、边界与改进建议

### 与 statusline.cjs 的差异

| 特性 | statusline.js | statusline.cjs |
|-----|---------------|----------------|
| 大小 | 10KB | 29KB |
| Git 调用 | 2 次独立调用 | 1 次批量调用 |
| ps aux 调用 | 3 次 | 0 次 (纯文件读取) |
| Stdin 支持 | 无 | 有 (Claude Code 集成) |
| AgentDB 统计 | 无 | 有 |
| ADR 状态 | 无 | 有 |
| Hooks 状态 | 无 | 有 |
| 测试统计 | 无 | 有 |
| MCP 集成 | 无 | 有 |
| 安全超时 | 无 | 2 秒严格超时 |

### 潜在风险

1. **进程检测不可靠**
   - `ps aux | grep -c` 模式可能误报/漏报
   - 建议: 使用进程文件锁或专用 PID 文件

2. **同步执行阻塞**
   - `execSync` 无超时设置可能永久阻塞
   - 建议: 添加超时参数

3. **文件大小估算不准确**
   - patterns = sizeKB / 2 是粗略估算
   - 建议: 读取实际数据库记录数

### 改进建议

1. **功能对齐**: 建议统一使用 `statusline.cjs`，废弃此版本
2. **添加超时**: 为所有 `execSync` 添加 `timeout` 选项
3. **错误处理**: 添加更详细的错误日志而非静默忽略
4. **缓存机制**: 添加结果缓存避免频繁执行 ps/git 命令

### 适用场景

- 极简环境（无法使用 `.cjs` 扩展名）
- 快速诊断（代码量少，易读）
- 教学演示（逻辑简单清晰）
