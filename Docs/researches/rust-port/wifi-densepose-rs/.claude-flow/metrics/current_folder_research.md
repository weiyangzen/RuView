# DIR Research: rust-port/wifi-densepose-rs/.claude-flow/metrics

## 1. 场景与职责

### 1.1 目录定位

`rust-port/wifi-densepose-rs/.claude-flow/metrics` 是 Claude Flow V3 智能开发工作流在 Rust 项目 wifi-densepose-rs 子模块中的**指标收集与状态持久化目录**。该目录属于 Claude Flow 运行时系统的数据层组件，负责：

- **运行时指标收集**：记录代码库映射、内存整合、工作器执行统计
- **守护进程状态持久化**：存储 daemon-state.json 中的工作器运行状态
- **趋势缓存**：保存 `.trend-cache.json` 中的智能评分趋势数据

### 1.2 与主项目的关系

该目录是项目级 `.claude-flow/metrics` 的**子模块隔离实例**：

| 层级 | 路径 | 用途 |
|------|------|------|
| 项目根级 | `/.claude-flow/metrics/` | 主 RuView 项目的全局指标 |
| Rust 子模块 | `/rust-port/wifi-densepose-rs/.claude-flow/metrics/` | wifi-densepose-rs 专用指标 |

### 1.3 核心职责

1. **代码库映射缓存** (`codebase-map.json`): 存储项目结构扫描结果，避免重复扫描
2. **内存整合记录** (`consolidation.json`): 跟踪模式整合与重复数据清理
3. **守护进程协调**: 通过 `daemon-state.json` 与上层目录共享工作器调度状态
4. **趋势数据**: 记录智能评分历史，支持学习算法优化

---

## 2. 功能点目的

### 2.1 代码库映射 (Codebase Mapping)

**目的**: 快速识别项目技术栈和结构特征，为 Claude Flow 的智能路由提供上下文。

**文件**: `codebase-map.json`

```json
{
  "timestamp": "2026-02-28T14:40:51.151Z",
  "projectRoot": "/home/user/wifi-densepose/rust-port/wifi-densepose-rs",
  "structure": {
    "hasPackageJson": false,
    "hasTsConfig": false,
    "hasClaudeConfig": false,
    "hasClaudeFlow": true
  },
  "scannedAt": 1772289651152
}
```

**关键字段解析**:
- `hasClaudeFlow`: 标识该子模块已启用 Claude Flow 集成
- `hasPackageJson/hasTsConfig`: 区分 Node.js 与 Rust 项目（此处均为 false，符合 Rust 项目特征）
- `scannedAt`: Unix 时间戳毫秒级精度，用于缓存失效判断

### 2.2 内存整合 (Memory Consolidation)

**目的**: 跟踪模式学习和记忆优化过程，防止记忆膨胀。

**文件**: `consolidation.json`

```json
{
  "timestamp": "2026-02-28T14:17:51.145Z",
  "patternsConsolidated": 0,
  "memoryCleaned": 0,
  "duplicatesRemoved": 0
}
```

**设计意图**:
- 当前实例显示未进行活跃整合（所有计数为 0）
- 由 `consolidate` 工作器定期执行（默认间隔 30 分钟）
- 与项目级 `.claude/memory.db` 协同工作

### 2.3 守护进程状态 (Daemon State)

**目的**: 持久化后台工作器的执行状态和调度信息。

**文件**: `../daemon-state.json`（父目录）

**工作器类型与状态**:

| 工作器 | 运行次数 | 成功 | 失败 | 平均耗时 | 优先级 | 间隔 |
|--------|----------|------|------|----------|--------|------|
| map | 5 | 5 | 0 | 1.6ms | normal | 15min |
| audit | 3 | 0 | 3 | 0ms | critical | 10min |
| optimize | 2 | 0 | 2 | 0ms | high | 15min |
| consolidate | 2 | 2 | 0 | 1ms | low | 30min |
| testgaps | 1 | 0 | 1 | 0ms | normal | 20min |
| predict | 0 | 0 | 0 | - | low | 10min (禁用) |
| document | 0 | 0 | 0 | - | low | 60min (禁用) |

**关键观察**:
- `audit` 和 `optimize` 工作器持续失败（3/3 和 2/2 失败率），可能存在配置或环境问题
- `map` 工作器 100% 成功率，是核心稳定组件
- `maxConcurrent: 2` 限制并行工作器数量，防止资源耗尽

### 2.4 趋势缓存 (Trend Cache)

**目的**: 为学习算法提供历史数据点，支持智能评分趋势分析。

**文件**: `../.trend-cache.json`

```json
{"intelligence":35,"timestamp":1774903706609}
```

**评分机制**:
- 范围: 0-100
- 当前值: 35（中等智能水平）
- 由 `learning.json` 中的路由精度和模式质量计算得出

---

## 3. 具体技术实现

### 3.1 数据流架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    Claude Flow V3 Runtime                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Workers    │───▶│  Daemon Mgr  │───▶│  State Files │      │
│  │  (7 types)   │    │              │    │              │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│         │                                     │                 │
│         ▼                                     ▼                 │
│  ┌──────────────┐                    ┌─────────────────┐       │
│  │  Scheduler   │                    │  metrics/*.json │       │
│  │ (intervalMs) │                    │  daemon-state   │       │
│  └──────────────┘                    └─────────────────┘       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              rust-port/wifi-densepose-rs/.claude-flow            │
├─────────────────────────────────────────────────────────────────┤
│  metrics/codebase-map.json    - 项目结构缓存                     │
│  metrics/consolidation.json   - 内存整合记录                     │
│  daemon-state.json            - 工作器状态（引用父级配置）        │
│  .trend-cache.json            - 智能评分趋势                     │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 WorkerState Schema

```typescript
interface WorkerState {
  runCount: number;           // 总运行次数
  successCount: number;       // 成功次数
  failureCount: number;       // 失败次数
  averageDurationMs: number;  // 平均执行时间
  lastRun: string;            // ISO 8601 时间戳
  nextRun: string;            // 下次计划运行时间
  isRunning: boolean;         // 当前是否执行中
}
```

#### 3.2.2 WorkerConfig Schema

```typescript
interface WorkerConfig {
  type: string;               // 工作器类型标识
  intervalMs: number;         // 执行间隔（毫秒）
  offsetMs: number;           // 首次执行偏移（避免同时启动）
  priority: 'critical' | 'high' | 'normal' | 'low';
  description: string;        // 人类可读描述
  enabled: boolean;           // 是否启用
}
```

#### 3.2.3 CodebaseMap Schema

```typescript
interface CodebaseMap {
  timestamp: string;          // 扫描时间
  projectRoot: string;        // 项目根路径（绝对路径）
  structure: {
    hasPackageJson: boolean;  // Node.js 项目标识
    hasTsConfig: boolean;     // TypeScript 项目标识
    hasClaudeConfig: boolean; // .claude/settings.json 存在性
    hasClaudeFlow: boolean;   // .claude-flow 目录存在性
  };
  scannedAt: number;          // Unix 时间戳（毫秒）
}
```

### 3.3 工作器调度算法

**调度策略**: 固定间隔 + 偏移量（避免 thundering herd）

```javascript
// 伪代码：工作器调度逻辑
function scheduleNextRun(worker, now) {
  const baseInterval = worker.intervalMs;
  const offset = worker.offsetMs;
  
  // 计算下一个执行时间点
  const nextRun = Math.floor((now + offset) / baseInterval) * baseInterval + offset;
  
  return new Date(nextRun);
}
```

**偏移量分配**（当前配置）:
- map: 0ms（立即启动）
- audit: 120000ms（2分钟后）
- optimize: 240000ms（4分钟后）
- consolidate: 360000ms（6分钟后）
- testgaps: 480000ms（8分钟后）

### 3.4 资源阈值控制

```json
{
  "resourceThresholds": {
    "maxCpuLoad": 2,              // 最大 CPU 负载（核心数）
    "minFreeMemoryPercent": 20    // 最小空闲内存百分比
  }
}
```

**保护机制**:
- 当系统负载超过阈值时，新工作器任务会被推迟
- `maxConcurrent: 2` 确保最多同时运行 2 个工作器
- `workerTimeoutMs: 300000`（5分钟）防止任务挂起

---

## 4. 关键代码路径与文件引用

### 4.1 指标收集调用链

#### 4.1.1 代码库映射更新

**触发点**: `.claude/helpers/metrics-db.mjs`

```javascript
// 文件扫描逻辑（metrics-db.mjs:147-185）
function countFilesAndLines(dir, ext = '.ts') {
  let files = 0;
  let lines = 0;
  
  function walk(currentDir) {
    // 路径遍历防护
    if (entry.name.includes('..') || entry.name.includes('/')) {
      continue;
    }
    // ... 递归统计
  }
}
```

**输出**: `codebase-map.json`

#### 4.1.2 工作器状态更新

**触发点**: `.claude/helpers/daemon-manager.sh`

```bash
# 工作器执行状态记录（daemon-manager.sh:30-45）
log() {
    local msg="[$(date '+%Y-%m-%d %H:%M:%S')] $1"
    echo -e "${CYAN}$msg${RESET}"
    echo "$msg" >> "$DAEMON_LOG"
}
```

**状态文件**: `daemon-state.json`

#### 4.1.3 内存整合流程

**触发点**: `.claude/helpers/pattern-consolidator.sh`

```bash
# 整合流程（pattern-consolidator.sh）
# 1. 扫描 .claude/memory.db
# 2. 检测重复模式
# 3. 更新 consolidation.json
```

### 4.2 相关文件清单

| 文件路径 | 类型 | 作用 |
|----------|------|------|
| `codebase-map.json` | JSON | 项目结构快照 |
| `consolidation.json` | JSON | 内存整合统计 |
| `../daemon-state.json` | JSON | 工作器运行时状态 |
| `../.trend-cache.json` | JSON | 智能评分缓存 |
| `../../../.claude/helpers/metrics-db.mjs` | Node.js | SQLite 指标数据库管理 |
| `../../../.claude/helpers/daemon-manager.sh` | Bash | 守护进程生命周期管理 |
| `../../../.claude/helpers/worker-manager.sh` | Bash | 工作器调度协调 |
| `../../../.claude/helpers/swarm-monitor.sh` | Bash | Swarm 活动监控 |
| `../../../.claude/helpers/sync-v3-metrics.sh` | Bash | 指标同步脚本 |
| `../../../.claude/helpers/statusline.cjs` | Node.js | 状态栏生成器 |

### 4.3 跨目录依赖关系

```
.claude-flow/metrics/
    ├── codebase-map.json ◄────── .claude/helpers/metrics-db.mjs
    ├── consolidation.json ◄───── .claude/helpers/pattern-consolidator.sh
    └── (引用) ../daemon-state.json ◄──── .claude/helpers/daemon-manager.sh

.claude/
    ├── helpers/
    │   ├── metrics-db.mjs ──────► 写入 metrics/*.json
    │   ├── daemon-manager.sh ───► 写入 daemon-state.json
    │   └── worker-manager.sh ───► 协调工作器执行
    └── settings.json ───────────► 配置 hooks 和 workers
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 依赖 | 用途 | 版本/要求 |
|------|------|-----------|
| Node.js | 执行 metrics-db.mjs, statusline.cjs | >= 18 |
| sql.js | SQLite 数据库支持（metrics-db.mjs） | ^1.8.0 |
| jq | JSON 处理（update-v3-progress.sh） | >= 1.6 |
| ps | 进程监控（swarm-monitor.sh） | POSIX |
| git | 分支和状态检测（statusline.cjs） | >= 2.30 |

### 5.2 项目内部依赖

#### 5.2.1 与 .claude 目录的交互

```javascript
// statusline.cjs 读取 settings.json（行 100-107）
function getSettings() {
  if (_settingsCache !== undefined) return _settingsCache;
  _settingsCache = readJSON(path.join(CWD, '.claude', 'settings.json'))
                || readJSON(path.join(CWD, '.claude', 'settings.local.json'))
                || null;
  return _settingsCache;
}
```

#### 5.2.2 与 .claude-flow 父目录的交互

```javascript
// statusline.cjs 读取 metrics（行 232-254）
function getV3Progress() {
  const dddData = readJSON(path.join(CWD, '.claude-flow', 'metrics', 'ddd-progress.json'));
  // ... 计算进度
}
```

### 5.3 守护进程通信协议

**PID 文件机制**:
```
.claude-flow/pids/
    ├── swarm-monitor.pid      # Swarm 监控进程 ID
    └── metrics-daemon.pid     # 指标守护进程 ID
```

**日志文件**:
```
.claude-flow/logs/
    ├── daemon.log             # 守护进程主日志
    ├── swarm-monitor.log      # Swarm 监控日志
    └── metrics-daemon.log     # 指标守护日志
```

### 5.4 与 Rust 项目的集成

**特殊处理**: 由于 wifi-densepose-rs 是 Rust 项目而非 Node.js 项目，`metrics-db.mjs` 中的文件统计逻辑需要适配：

```javascript
// metrics-db.mjs:147 - 当前仅统计 .ts 文件
function countFilesAndLines(dir, ext = '.ts') {
  // 对于 Rust 项目，应扩展为 .rs 文件统计
}
```

**当前状态**: `codebase-map.json` 显示 `hasPackageJson: false`，正确识别了 Rust 项目类型。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高失败率工作器

**问题**: `audit` 和 `optimize` 工作器 100% 失败率

```json
{
  "audit": {
    "runCount": 3,
    "successCount": 0,
    "failureCount": 3
  },
  "optimize": {
    "runCount": 2,
    "successCount": 0,
    "failureCount": 2
  }
}
```

**影响**: 
- 安全审计无法执行（CVE 检查缺失）
- 性能优化建议无法生成

**建议**:
1. 检查 `.claude/helpers/security-scanner.sh` 执行权限
2. 验证 `optimize` 工作器依赖的工具链是否安装
3. 添加失败重试机制和告警

#### 6.1.2 路径硬编码风险

**问题**: `daemon-state.json` 包含绝对路径

```json
{
  "config": {
    "logDir": "/home/user/wifi-densepose/rust-port/wifi-densepose-rs/.claude-flow/logs",
    "stateFile": "/home/user/wifi-densepose/rust-port/wifi-densepose-rs/.claude-flow/daemon-state.json"
  }
}
```

**风险**: 路径 `/home/user/...` 与当前环境 `/home/sansha/...` 不匹配，可能导致日志写入失败

**建议**: 使用相对路径或环境变量替换绝对路径

#### 6.1.3 并发控制不足

**问题**: `maxConcurrent: 2` 在资源受限环境可能导致工作器饥饿

**建议**: 根据 CPU 核心数动态调整并发限制

### 6.2 边界条件

#### 6.2.1 时间戳精度

- `scannedAt` 使用毫秒级 Unix 时间戳
- `timestamp` 使用 ISO 8601 格式（带时区）
- **边界**: 跨时区协作时需注意 `timestamp` 的 `Z` 后缀（UTC）

#### 6.2.2 文件大小限制

- `daemon-state.json`: ~3KB（当前）
- `codebase-map.json`: ~300B（当前）
- **边界**: 随着工作器运行次数增加，`daemon-state.json` 中的 `runCount` 字段可能溢出（但需数十亿次运行）

#### 6.2.3 内存阈值

```json
{
  "resourceThresholds": {
    "minFreeMemoryPercent": 20
  }
}
```

**边界**: 在内存 < 4GB 的系统上，20% 空闲内存可能不足以支持大型编译任务

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **修复工作器失败问题**
   ```bash
   # 诊断命令
   bash .claude/helpers/security-scanner.sh check 2>&1 | head -50
   bash .claude/helpers/perf-worker.sh check 2>&1 | head -50
   ```

2. **添加 Rust 文件统计支持**
   ```javascript
   // metrics-db.mjs 修改建议
   const EXTENSIONS = ['.ts', '.tsx', '.rs', '.py', '.go'];
   function countFilesAndLines(dir, exts = EXTENSIONS) {
     // 支持多扩展名统计
   }
   ```

3. **路径动态化**
   ```json
   {
     "config": {
       "logDir": "${PROJECT_ROOT}/.claude-flow/logs",
       "stateFile": "${PROJECT_ROOT}/.claude-flow/daemon-state.json"
     }
   }
   ```

#### 6.3.2 中期改进（中优先级）

1. **指标聚合**
   - 当前每个子模块独立存储指标
   - 建议添加聚合视图，汇总所有子模块状态

2. **健康检查端点**
   ```bash
   # 建议添加
   .claude/helpers/health-check.sh
   # 输出: {"status": "healthy", "failed_workers": [], "last_check": "..."}
   ```

3. **指标保留策略**
   - 当前 `runCount` 无限累积
   - 建议添加滚动窗口或归档机制

#### 6.3.3 长期改进（低优先级）

1. **统一 SQLite 存储**
   - 当前使用 JSON 文件分散存储
   - 建议统一使用 `metrics.db`（sql.js）

2. **分布式指标收集**
   - 支持多主机 Swarm 场景下的指标聚合

3. **可视化仪表板**
   - 基于 `metrics/*.json` 生成 Web 仪表板

### 6.4 监控建议

建议添加以下监控点：

```bash
# 工作器健康检查
if [ $(jq '.workers.audit.failureCount' daemon-state.json) -gt 5 ]; then
  echo "WARNING: Audit worker failing consistently"
fi

# 磁盘空间检查
if [ $(df .claude-flow | tail -1 | awk '{print $5}' | tr -d '%') -gt 90 ]; then
  echo "WARNING: Metrics directory disk space low"
fi

# 指标新鲜度检查
last_update=$(jq -r '.timestamp' metrics/codebase-map.json)
if [ $(( ($(date +%s) - $(date -d "$last_update" +%s)) / 86400 )) -gt 7 ]; then
  echo "WARNING: Codebase map stale (>7 days)"
fi
```

---

## 7. 附录

### 7.1 文件权限检查

```bash
# 推荐权限设置
chmod 644 metrics/*.json
chmod 644 daemon-state.json
chmod 755 .claude-flow/
chmod 755 metrics/
```

### 7.2 手动刷新指标

```bash
# 刷新代码库映射
node .claude/helpers/metrics-db.mjs sync

# 刷新守护进程状态
bash .claude/helpers/daemon-manager.sh status

# 强制运行所有工作器
bash .claude/helpers/worker-manager.sh force
```

### 7.3 调试命令

```bash
# 查看工作器日志
tail -f .claude-flow/logs/daemon.log

# 验证 JSON 格式
jq . rust-port/wifi-densepose-rs/.claude-flow/metrics/codebase-map.json

# 检查守护进程运行状态
ps aux | grep -E "(daemon-manager|swarm-monitor|metrics-db)"
```

---

*研究文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/.claude-flow/metrics 及其依赖上下文*
*执行器: kimi (k2p5)*
