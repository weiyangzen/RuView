# worker-manager.sh 深度研究文档

> **研究对象**: `.claude/helpers/worker-manager.sh`  
> **项目**: Claude Flow V3  
> **研究时间**: 2026-04-05  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 定位与目标

`worker-manager.sh` 是 **Claude Flow V3** 的核心后台工作进程编排器，负责统一调度 7 类周期性任务 worker。它是整个 V3 监控与度量体系的中枢调度器，确保各类监控、分析、优化任务按既定频率执行，避免资源冲突和重复运行。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **Worker 生命周期管理** | 启动、停止、监控 7 个后台 worker 进程 |
| **调度编排** | 按不同时间间隔（5min-30min）周期性触发 worker |
| **状态聚合** | 收集各 worker 状态并统一展示 |
| **强制触发** | 支持手动强制运行所有 worker（绕过节流控制） |
| **守护进程模式** | 支持作为 daemon 持续运行，自动周期性调度 |

### 1.3 运行场景

1. **开发环境监控**: 开发者运行 `v3 status` 时，后台 worker 持续收集指标
2. **CI/CD 集成**: 在构建流程中强制运行所有检查
3. **实时监控**: daemon 模式持续跟踪系统健康、性能、安全状态
4. **调试诊断**: 手动触发特定 worker 进行问题排查

---

## 2. 功能点目的

### 2.1 管理的 Worker 列表

| Worker 名称 | 脚本文件 | 执行间隔 | 核心功能 |
|-------------|----------|----------|----------|
| `perf` | `perf-worker.sh` | 300s (5min) | 性能基准测试（搜索速度、内存效率、启动时间） |
| `health` | `health-monitor.sh` | 300s (5min) | 系统健康检查（磁盘、内存、CPU、进程） |
| `patterns` | `pattern-consolidator.sh` | 900s (15min) | 学习模式去重、质量衰减、长期模式晋升 |
| `ddd` | `ddd-tracker.sh` | 600s (10min) | DDD 实现进度跟踪（领域、实体、聚合根统计） |
| `adr` | `adr-compliance.sh` | 900s (15min) | ADR 合规性检查（10 条架构决策记录） |
| `security` | `security-scanner.sh` | 1800s (30min) | 安全扫描（密钥泄露、漏洞模式、CVE 跟踪） |
| `learning` | `learning-optimizer.sh` | 1800s (30min) | SONA 学习优化（模式质量提升、交叉传播） |

### 2.2 命令接口

```bash
# 启动 daemon（默认 60s 循环周期）
./worker-manager.sh start [interval]

# 停止 daemon
./worker-manager.sh stop

# 单次运行所有 worker（非阻塞）
./worker-manager.sh run|once

# 强制运行所有 worker（绕过各 worker 的节流控制）
./worker-manager.sh force

# 查看所有 worker 和 daemon 状态
./worker-manager.sh status

# 查看最近日志
./worker-manager.sh logs
```

### 2.3 各 Worker 详细功能

#### 2.3.1 perf-worker.sh

**目的**: 量化 V3 性能目标达成情况

**关键指标**:
- **搜索速度**: 在 v3 代码库中搜索 function/class/interface 的耗时（基准 100ms）
- **内存效率**: Node/agentic 进程内存使用 vs 4GB 基线，计算节省百分比
- **启动时间**: `npx agentic-flow@alpha --version` 响应时间

**技术实现**:
```bash
# 使用 date +%s%3N 获取毫秒级时间戳
local start=$(date +%s%3N)
find "$PROJECT_ROOT/v3" -name "*.ts" -type f | xargs grep -l "function\|class\|interface" | wc -l
local end=$(date +%s%3N)
local duration=$((end - start))
```

**输出**: 更新 `.claude-flow/metrics/performance.json`

#### 2.3.2 health-monitor.sh

**目的**: 系统资源监控，预防资源耗尽

**监控项**:
- 磁盘使用率（>80% warning, >90% critical）
- 内存使用率（>80% warning, >90% critical）
- Node 进程数
- Agentic Flow 进程数
- CPU 负载平均值
- 文件描述符使用

**输出**: 写入 `.claude-flow/metrics/health.json`

#### 2.3.3 pattern-consolidator.sh

**目的**: 维护学习模式数据库的质量和规模

**数据库**: `.claude-flow/learning/patterns.db` (SQLite)

**核心操作**:
1. **去重**: 按 strategy+domain 分组，保留最高质量记录
2. **剪枝**: 删除 7 天以上且质量 < 0.3 的模式
3. **晋升**: 质量 > 0.8 的模式晋升到长期记忆表
4. **衰减**: 1 天未更新的模式质量 ×0.95

**表结构**:
```sql
-- short_term_patterns
-- long_term_patterns
-- 字段: strategy, domain, quality, source, created_at, updated_at
```

#### 2.3.4 ddd-tracker.sh

**目的**: 跟踪 Domain-Driven Design 实现进度

**目标领域**:
```bash
DOMAINS=("agent-lifecycle" "task-execution" "memory-management" "coordination" "shared-kernel")
```

**评分规则** (满分 100):
- 领域目录存在: 20 分
- domain 层存在: 15 分
- application 层存在: 15 分
- infrastructure 层存在: 15 分
- API/interface 层存在: 10 分
- 测试文件存在: 15 分
- index.ts 导出存在: 10 分

**DDD 制品统计**:
- Entities (grep: `class.*Entity\|interface.*Entity`)
- Value Objects (grep: `class.*VO\|ValueObject`)
- Aggregates (grep: `class.*Aggregate\|AggregateRoot`)
- Repositories (grep: `interface.*Repository\|Repository`)
- Services (grep: `class.*Service\|Service`)
- Domain Events (grep: `class.*Event\|DomainEvent`)

#### 2.3.5 adr-compliance.sh

**目的**: 验证 10 条 V3 架构决策记录 (ADR) 的合规性

**ADR 清单**:
| ADR | 标题 | 检查逻辑 |
|-----|------|----------|
| ADR-001 | agentic-flow as core foundation | package.json 依赖 + import 语句数量 |
| ADR-002 | Domain-Driven Design structure | 领域目录 + 限界上下文 + 防腐层 |
| ADR-003 | Single coordination engine | SwarmCoordinator 存在性 + 协调器数量 |
| ADR-004 | Plugin-based architecture | 固定 50% 评分 |
| ADR-005 | MCP-first API design | MCP 目录 + tools 数量 + schema 定义 |
| ADR-006 | Unified memory service | 固定 50% 评分 |
| ADR-007 | Event sourcing for state | 固定 50% 评分 |
| ADR-008 | Vitest over Jest | vitest 存在 + jest 引用数量 |
| ADR-009 | Hybrid memory backend | 固定 75% 评分 |
| ADR-010 | Remove Deno support | 固定 100% 评分 |

#### 2.3.6 security-scanner.sh

**目的**: 安全态势感知

**扫描内容**:
1. **密钥泄露模式**:
   - `password\s*=\s*['"][^'"]+['"]`
   - `api[_-]?key\s*=\s*['"][^'"]+['"]`
   - `secret\s*=\s*['"][^'"]+['"]`
   - `token\s*=\s*['"][^'"]+['"]`
   - `private[_-]?key`

2. **漏洞模式**:
   - SQL 注入: `execute\s*\(`
   - 命令注入: `exec\s*\(|spawn\s*\(`
   - 不安全 eval: `\beval\s*\(`

3. **CVE 跟踪**:
   - CVE-1: Input validation bypass
   - CVE-2: Path traversal vulnerability
   - CVE-3: Command injection vulnerability

**输出**: `.claude-flow/security/scan-results.json`

#### 2.3.7 learning-optimizer.sh

**目的**: SONA (Self-Optimizing Neural Architecture) 微 LoRA 优化

**核心算法**:
1. **质量提升**: 质量 > 0.5 的模式质量 ×1.05（上限 1.0）
2. **交叉传播**: 高质量模式(>0.8)复制到 general 领域，质量 ×0.8
3. **智能评分计算**:
   ```
   pattern_score = min(100, short_count + long_count * 2)
   quality_score = avg_quality * 40
   intel_score = pattern_score * 60 / 100 + quality_score
   ```

**智能等级**:
- < 25%: learning
- 25-50%: developing
- 50-75%: proficient
- > 75%: expert

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 Worker 定义数组

```bash
WORKERS=(
  "perf:perf-worker.sh:300"
  "health:health-monitor.sh:300"
  "patterns:pattern-consolidator.sh:900"
  "ddd:ddd-tracker.sh:600"
  "adr:adr-compliance.sh:900"
  "security:security-scanner.sh:1800"
  "learning:learning-optimizer.sh:1800"
)
```

格式: `name:script:interval_seconds`

#### 3.1.2 路径常量

```bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/../.." && pwd)"
METRICS_DIR="$PROJECT_ROOT/.claude-flow/metrics"
PID_FILE="$METRICS_DIR/worker-manager.pid"
LOG_FILE="$METRICS_DIR/worker-manager.log"
```

### 3.2 关键流程

#### 3.2.1 Worker 执行流程 (run_worker)

```bash
run_worker() {
  local name="$1"
  local script="$2"
  local script_path="$SCRIPT_DIR/$script"

  if [ -x "$script_path" ]; then
    "$script_path" check 2>/dev/null &  # 后台执行，调用 check 子命令
  fi
}
```

**特点**:
- 使用 `check` 子命令（各 worker 内部有节流控制）
- 标准错误重定向到 `/dev/null`
- 后台执行（`&`），非阻塞

#### 3.2.2 Daemon 运行流程 (run_daemon)

```bash
run_daemon() {
  local interval="${1:-60}"
  
  echo $$ > "$PID_FILE"  # 写入 PID 文件
  
  # 信号处理: SIGTERM/SIGINT 时清理 PID 文件并退出
  trap 'log "Shutting down..."; rm -f "$PID_FILE"; exit 0' SIGTERM SIGINT
  
  while true; do
    run_all_workers  # 触发所有 worker
    sleep "$interval"  # 等待下一个周期
  done
}
```

#### 3.2.3 强制运行流程 (force_all)

```bash
force_all() {
  for worker_def in "${WORKERS[@]}"; do
    IFS=':' read -r name script interval <<< "$worker_def"
    "$script_path" force 2>&1 | while read -r line; do
      log "  [$name] $line"  # 捕获并记录输出
    done
  done
}
```

**与 run_all_workers 的区别**:
- 使用 `force` 子命令而非 `check`
- 前台执行，等待完成
- 捕获并记录每个 worker 的输出

### 3.3 各 Worker 节流机制

每个 worker 都有独立的节流控制，防止过于频繁执行：

```bash
# 通用节流模式
should_run() {
  if [ ! -f "$LAST_RUN_FILE" ]; then return 0; fi
  local last_run=$(cat "$LAST_RUN_FILE" 2>/dev/null || echo "0")
  local now=$(date +%s)
  [ $((now - last_run)) -ge $THROTTLE_SECONDS ]
}

# check 子命令逻辑
case "${1:-check}" in
  "check") should_run && run_task || echo "Skipping (throttled)" ;;
  "force") rm -f "$LAST_RUN_FILE"; run_task ;;  # 删除记录强制运行
esac
```

### 3.4 状态展示格式

```
╔══════════════════════════════════════════════════════════════╗
║           Claude Flow V3 - Worker Status                      ║
╠══════════════════════════════════════════════════════════════╣
║ perf       │ Search: 1.5x | Memory: 15% | Startup: 245ms      ║
║ health     │ Status: healthy | Disk: 45% | Memory: 32%        ║
║ patterns   │ Patterns: 42 short-term, 8 long-term             ║
║ ddd        │ Progress: 35% | Domains: 2/5 | Entities: 12      ║
║ adr        │ Compliance: 65% | Compliant: 6/10                ║
║ security   │ Status: clean | Secrets: 0 | Vulns: 0            ║
║ learning   │ Intel: 45% (developing) | Routing: 62%           ║
╠══════════════════════════════════════════════════════════════╣
║ Daemon: RUNNING (PID: 12345)                                  ║
╚══════════════════════════════════════════════════════════════╝
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
worker-manager.sh
├── start → run_daemon → run_all_workers → run_worker
│                                    ├── perf-worker.sh [check|force|status]
│                                    ├── health-monitor.sh [check|force|status]
│                                    ├── pattern-consolidator.sh [check|force|status]
│                                    ├── ddd-tracker.sh [check|force|status]
│                                    ├── adr-compliance.sh [check|force|status]
│                                    ├── security-scanner.sh [check|force|status]
│                                    └── learning-optimizer.sh [check|force|status]
├── stop → kill PID_FILE
├── run/once → run_all_workers
├── force → force_all
├── status → status_all
└── logs → tail LOG_FILE
```

### 4.2 文件依赖树

```
.claude/helpers/worker-manager.sh
├── .claude/helpers/perf-worker.sh
│   └── .claude-flow/metrics/performance.json
├── .claude/helpers/health-monitor.sh
│   └── .claude-flow/metrics/health.json
├── .claude/helpers/pattern-consolidator.sh
│   └── .claude-flow/learning/patterns.db
├── .claude/helpers/ddd-tracker.sh
│   ├── .claude-flow/metrics/ddd-progress.json
│   └── .claude-flow/metrics/v3-progress.json
├── .claude/helpers/adr-compliance.sh
│   └── .claude-flow/metrics/adr-compliance.json
├── .claude/helpers/security-scanner.sh
│   └── .claude-flow/security/scan-results.json
└── .claude/helpers/learning-optimizer.sh
    ├── .claude-flow/learning/patterns.db
    └── .claude-flow/metrics/learning.json
```

### 4.3 关键代码行号

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| Worker 定义 | 16-24 | WORKERS 数组 |
| 日志函数 | 26-28 | log() 带时间戳 |
| Worker 执行 | 30-38 | run_worker() |
| 批量执行 | 40-50 | run_all_workers() |
| Daemon 模式 | 52-64 | run_daemon() |
| 状态展示 | 66-91 | status_all() |
| 强制运行 | 93-109 | force_all() |
| 命令路由 | 111-170 | case 语句 |

---

## 5. 依赖与外部交互

### 5.1 外部命令依赖

| 命令 | 用途 | 必需 |
|------|------|------|
| `date` | 时间戳生成 | 是 |
| `tee` | 日志追加 | 是 |
| `kill` | 进程终止 | 是 (stop 命令) |
| `tail` | 日志查看 | 是 (logs 命令) |
| `ps` | 进程检查 | 是 (status) |
| `jq` | JSON 处理 | 否 (各 worker 使用) |
| `sqlite3` | 数据库操作 | 否 (patterns/learning worker) |
| `bc` | 浮点计算 | 否 (perf worker) |

### 5.2 相关脚本交互

#### 5.2.1 daemon-manager.sh

`daemon-manager.sh` 是更高层级的守护进程管理器，管理:
- swarm-monitor.sh (进程监控)
- metrics-db.mjs (SQLite 指标数据库)

**与 worker-manager.sh 的关系**:
- `worker-manager.sh` 是**任务调度器**，管理业务逻辑 worker
- `daemon-manager.sh` 是**基础设施管理器**，管理系统级 daemon
- 两者独立运行，但共享 `.claude-flow/metrics` 目录

#### 5.2.2 swarm-monitor.sh

`swarm-monitor.sh` 在 `check_once` 函数中会调用 `perf-worker.sh`:

```bash
# Line 167-169 in swarm-monitor.sh
if [ -x "$SCRIPT_DIR/perf-worker.sh" ]; then
    "$SCRIPT_DIR/perf-worker.sh" check 2>/dev/null &
fi
```

#### 5.2.3 metrics-db.mjs

Node.js 实现的 SQLite 指标数据库，提供:
- 比 bash/JSON 快 10.5x 的指标存储
- 多表结构: v3_progress, security_audit, swarm_activity, performance_metrics, module_status, cve_status
- daemon 模式持续同步

**数据流**:
```
worker-manager.sh → worker scripts → JSON files
                                       ↓
metrics-db.mjs (daemon) ← sync ← read JSON
         ↓
    metrics.db (SQLite)
         ↓
    exportToJSON()
         ↓
    JSON files (updated)
```

### 5.3 配置文件依赖

| 文件 | 用途 |
|------|------|
| `.claude-flow/config.yaml` | V3 运行时配置 (swarm/memory/neural/hooks/mcp) |
| `.claude-flow/metrics/*.json` | 各 worker 输出指标 |
| `.claude-flow/security/*.json` | 安全扫描结果 |
| `.claude-flow/learning/patterns.db` | 学习模式数据库 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 并发风险

**问题**: `run_all_workers` 使用 `&` 后台执行，如果多个 worker 同时写入同一文件可能产生竞争条件。

**当前缓解**: 各 worker 写入不同文件，无直接冲突。

**潜在问题**: 
- `ddd-tracker.sh` 和 `sync-v3-metrics.sh` 都更新 `v3-progress.json`
- `security-scanner.sh` 和 `sync-v3-metrics.sh` 都更新安全相关文件

#### 6.1.2 资源泄漏风险

**问题**: Daemon 模式下，如果 worker 进程挂起，可能累积僵尸进程。

**代码位置**:
```bash
# Line 36-37: 启动后无跟踪
"$script_path" check 2>/dev/null &
```

#### 6.1.3 错误处理不足

**问题**: 大多数错误被重定向到 `/dev/null`，失败静默。

```bash
# Line 36-37
if [ -x "$script_path" ]; then
  "$script_path" check 2>/dev/null &  # 错误被隐藏
fi
```

#### 6.1.4 PID 文件竞争

**问题**: `start` 命令的 PID 写入和 daemon 内部的 PID 写入可能不一致。

```bash
# Line 117: 写入的是 $! (daemon 的 PID)
run_daemon "${2:-60}" &
echo "Worker manager started (PID: $!)"

# Line 56: daemon 内部也写入 $$
echo $$ > "$PID_FILE"
```

实际上 `$!` 和 `$$` 在 daemon 中是相同的（都是 daemon 的 PID），但设计上略显冗余。

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| Worker 脚本不存在 | 静默跳过（`[ -x "$script_path" ]` 检查） |
| PID 文件存在但进程已死 | `kill -0` 检测，允许重新启动 |
| 日志文件过大 | 无轮转机制，`logs` 命令只显示最后 50 行 |
| 系统时间回退 | 节流机制可能失效（`date +%s` 比较） |
| 磁盘满 | 日志写入失败（`tee -a` 报错到 stderr） |

### 6.3 改进建议

#### 6.3.1 增加健康检查

```bash
# 建议添加
health_check() {
  local zombie_count=$(ps aux | grep -c "<defunct>")
  [ "$zombie_count" -gt 10 ] && log "WARNING: High zombie process count: $zombie_count"
}
```

#### 6.3.2 日志轮转

```bash
# 建议添加 rotate_logs()
if [ -f "$LOG_FILE" ] && [ $(stat -f%z "$LOG_FILE" 2>/dev/null || stat -c%s "$LOG_FILE" 2>/dev/null) -gt 10485760 ]; then
  mv "$LOG_FILE" "$LOG_FILE.$(date +%Y%m%d)"
  touch "$LOG_FILE"
fi
```

#### 6.3.3 Worker 超时控制

```bash
# 建议修改 run_worker
timeout 300 "$script_path" check 2>/dev/null &
```

#### 6.3.4 统一数据库写入

当前各 worker 直接写入 JSON 文件，建议统一通过 `metrics-db.mjs` 写入 SQLite，避免竞争:

```bash
# 替代方案
node "$SCRIPT_DIR/metrics-db.mjs" update "$name" "$data"
```

#### 6.3.5 配置化 Worker 列表

当前 Worker 列表硬编码，建议从配置文件读取:

```yaml
# .claude-flow/workers.yaml
workers:
  - name: perf
    script: perf-worker.sh
    interval: 300
    enabled: true
```

#### 6.3.6 依赖检查

```bash
# 建议添加初始化检查
check_dependencies() {
  local deps=("date" "tee" "kill" "tail")
  for dep in "${deps[@]}"; do
    if ! command -v "$dep" &>/dev/null; then
      echo "ERROR: Required command '$dep' not found"
      exit 1
    fi
  done
}
```

### 6.4 性能优化建议

| 优化点 | 当前实现 | 建议 |
|--------|----------|------|
| Worker 启动 | 串行循环 | 可并行化（当前已后台化） |
| 状态收集 | 逐个调用 worker status | 可缓存上次结果 |
| 日志写入 | 每个 worker 单独写 | 统一通过 syslog |
| JSON 更新 | 各 worker 独立操作 | 统一通过 metrics-db.mjs |

---

## 7. 总结

`worker-manager.sh` 是 Claude Flow V3 监控体系的核心调度器，通过统一的接口管理 7 类周期性任务。其设计简洁，采用 bash 实现便于维护和调试，但存在以下特点:

**优势**:
- 接口统一，易于使用
- 非阻塞设计，不影响主流程
- 各 worker 独立节流，避免资源浪费
- 与 V3 架构目标（ADR、DDD、Security）深度集成

**局限**:
- 错误处理较为简单
- 无内置日志轮转
- Worker 间可能产生文件竞争
- 依赖外部 JSON/SQLite 存储，无统一事务

**使用建议**:
- 开发环境: 使用 `worker-manager.sh start` 持续监控
- CI/CD: 使用 `worker-manager.sh force` 强制全量检查
- 调试: 使用 `worker-manager.sh status` 和 `logs` 查看状态
- 生产: 建议配合 `daemon-manager.sh` 和 `metrics-db.mjs` 使用

---

*文档结束*
