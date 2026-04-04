# daemon-state.json 深度研究文档

## 文件基本信息

| 属性 | 值 |
|------|-----|
| **文件路径** | `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/.claude-flow/daemon-state.json` |
| **文件类型** | JSON 状态文件 |
| **所属项目** | wifi-densepose-desktop (Tauri v2 桌面应用) |
| **创建时间** | 2026-03-09T23:56:03.574Z |
| **最后保存** | 2026-03-09T23:56:03.574Z |

---

## 1. 场景与职责

### 1.1 使用场景

`daemon-state.json` 是 **Claude Flow V3** 智能开发工作流系统的核心状态持久化文件，位于 `wifi-densepose-desktop` 子项目（Tauri v2 桌面应用）的 `.claude-flow` 目录中。该文件用于：

1. **Worker 调度管理**：记录 7 类后台工作线程（map/audit/optimize/consolidate/testgaps/predict/document）的运行状态、统计指标和下次执行时间
2. **Daemon 生命周期追踪**：标记 daemon 是否运行 (`running: true/false`)、启动时间 (`startedAt`)
3. **资源阈值监控**：配置 CPU 负载上限 (`maxCpuLoad: 2`) 和内存下限 (`minFreeMemoryPercent: 20`)
4. **会话隔离**：与 `sessions/*.json` 和 `data/pending-insights.jsonl` 协同，实现跨会话的状态恢复

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **状态持久化** | 在进程重启后恢复 worker 调度状态，避免任务丢失 |
| **并发控制** | 通过 `maxConcurrent: 2` 限制同时运行的 worker 数量 |
| **超时保护** | `workerTimeoutMs: 300000` (5分钟) 防止 worker 死锁 |
| **调度编排** | 基于 `intervalMs` 和 `offsetMs` 实现错峰执行，避免资源争抢 |

---

## 2. 功能点目的

### 2.1 Worker 类型与用途

```json
{
  "map":      { "intervalMs": 900000,  "priority": "normal",   "enabled": true },   // 代码库映射 (15min)
  "audit":    { "intervalMs": 600000,  "priority": "critical", "enabled": true },   // 安全分析 (10min)
  "optimize": { "intervalMs": 900000,  "priority": "high",     "enabled": true },   // 性能优化 (15min)
  "consolidate": { "intervalMs": 1800000, "priority": "low",   "enabled": true },   // 内存整理 (30min)
  "testgaps": { "intervalMs": 1200000, "priority": "normal",   "enabled": true },   // 测试覆盖分析 (20min)
  "predict":  { "intervalMs": 600000,  "priority": "low",      "enabled": false },  // 预测预加载 (10min, 禁用)
  "document": { "intervalMs": 3600000, "priority": "low",      "enabled": false }   // 自动文档化 (60min, 禁用)
}
```

### 2.2 优先级调度策略

- **critical**: audit (安全扫描最高优先级)
- **high**: optimize (性能优化)
- **normal**: map, testgaps (代码映射、测试分析)
- **low**: consolidate, predict, document (后台维护任务)

### 2.3 与项目根目录 daemon-state.json 的差异

| 对比项 | 项目根目录 (RuView/.claude-flow/) | wifi-densepose-desktop 子项目 |
|--------|-----------------------------------|-------------------------------|
| **runCount** | 有实际运行数据 (map: 49, audit: 45...) | 全为 0 (新初始化) |
| **路径** | `/Users/cohen/GitHub/ruvnet/RuView/.claude-flow/...` | `/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/.claude-flow/...` |
| **用途** | 主项目 V3 实现进度追踪 | 子项目独立开发会话管理 |
| **启动时间** | 2026-03-09T15:26:00.921Z | 2026-03-09T23:56:03.574Z (晚 8.5 小时) |

---

## 3. 具体技术实现

### 3.1 数据结构定义

```typescript
// 伪代码表示，基于 JSON Schema 推导
interface DaemonState {
  running: boolean;           // Daemon 运行状态
  startedAt: ISO8601String;   // 启动时间戳
  workers: {
    [workerType: string]: WorkerState;
  };
  config: DaemonConfig;
  savedAt: ISO8601String;     // 最后保存时间
}

interface WorkerState {
  runCount: number;           // 总运行次数
  successCount: number;       // 成功次数
  failureCount: number;       // 失败次数
  averageDurationMs: number;  // 平均执行时长
  isRunning: boolean;         // 当前是否运行中
  lastRun?: ISO8601String;    // 上次运行时间 (可选)
  nextRun?: ISO8601String;    // 下次计划运行时间 (可选)
}

interface DaemonConfig {
  autoStart: boolean;
  logDir: string;
  stateFile: string;
  maxConcurrent: number;
  workerTimeoutMs: number;
  resourceThresholds: {
    maxCpuLoad: number;       // 最大 CPU 负载 (核心数)
    minFreeMemoryPercent: number; // 最小空闲内存百分比
  };
  workers: WorkerConfig[];
}

interface WorkerConfig {
  type: string;
  intervalMs: number;         // 执行间隔
  offsetMs: number;           // 首次执行偏移 (实现错峰)
  priority: 'critical' | 'high' | 'normal' | 'low';
  description: string;
  enabled: boolean;
}
```

### 3.2 关键流程

#### 3.2.1 Worker 调度流程

```
1. Daemon 启动时读取 daemon-state.json
2. 根据 config.workers 初始化调度器
3. 对每个 enabled=true 的 worker:
   a. 计算 nextRun = startedAt + offsetMs + n*intervalMs
   b. 注册到定时器队列
4. 当到达 nextRun:
   a. 检查 maxConcurrent 限制
   b. 检查 resourceThresholds (CPU/内存)
   c. 设置 isRunning=true
   d. 执行 worker 脚本
   e. 更新 runCount/successCount/failureCount
   f. 计算 averageDurationMs
   g. 更新 nextRun = now + intervalMs
   h. 设置 isRunning=false
   i. 持久化到 daemon-state.json
```

#### 3.2.2 状态恢复流程

```
1. 进程重启后读取 daemon-state.json
2. 检查 running 字段:
   - 如果为 true: 继续之前的中断状态
   - 如果为 false: 根据 autoStart 决定是否启动
3. 对每个 worker:
   - 如果 isRunning=true 但进程已不存在: 重置为 false (崩溃恢复)
   - 重新计算 nextRun (基于 savedAt + intervalMs)
```

### 3.3 协议与命令

该文件本身不涉及网络协议，但与之交互的 Worker Manager 支持以下 CLI 命令：

```bash
# 通过 worker-manager.sh 控制 (参考 .claude/helpers/worker-manager.sh)
$ worker-manager.sh start [interval]   # 启动 daemon
$ worker-manager.sh stop               # 停止 daemon
$ worker-manager.sh status             # 查看所有 worker 状态
$ worker-manager.sh force              # 强制立即运行所有 worker

# 通过 daemon-manager.sh 控制 (参考 .claude/helpers/daemon-manager.sh)
$ daemon-manager.sh start              # 启动所有 daemons
$ daemon-manager.sh stop               # 停止所有 daemons
$ daemon-manager.sh status             # 查看 daemon 状态
```

### 3.4 相关文件依赖图

```
daemon-state.json
├── sessions/
│   ├── current.json          # 当前会话元数据 (edits, commands, tasks, errors)
│   ├── session-*.json        # 历史会话记录
│   └── session-*.json        # 已结束会话 (含 duration)
├── data/
│   └── pending-insights.jsonl # 待处理的编辑洞察 (type, file, timestamp, sessionId)
├── logs/                      # 日志目录 (由 config.logDir 指定)
└── 关联脚本:
    ├── .claude/helpers/worker-manager.sh    # Worker 调度管理
    ├── .claude/helpers/daemon-manager.sh    # Daemon 生命周期管理
    ├── .claude/helpers/metrics-db.mjs       # SQLite 指标数据库
    └── .claude/helpers/learning-service.mjs # 学习服务 (HNSW 索引)
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接关联文件

| 文件路径 | 类型 | 关联说明 |
|----------|------|----------|
| `sessions/current.json` | JSON | 当前会话状态，metrics.edits 与 pending-insights.jsonl 中的 edit 事件对应 |
| `sessions/session-1773100562538.json` | JSON | 已结束会话，duration: 673020ms (11分钟) |
| `sessions/session-1773101285009.json` | JSON | 已结束会话，duration: 49225141ms (13.6小时) |
| `data/pending-insights.jsonl` | JSONL | 42 条编辑事件记录，file 字段均为 "unknown" |

### 4.2 调用方代码 (Worker 管理)

**文件**: `.claude/helpers/worker-manager.sh` (170 行)

```bash
# Worker 定义 (第 16-24 行)
WORKERS=(
  "perf:perf-worker.sh:300"           # 5 min
  "health:health-monitor.sh:300"       # 5 min
  "patterns:pattern-consolidator.sh:900"  # 15 min
  "ddd:ddd-tracker.sh:600"             # 10 min
  "adr:adr-compliance.sh:900"          # 15 min
  "security:security-scanner.sh:1800"  # 30 min
  "learning:learning-optimizer.sh:1800" # 30 min
)

# Daemon 模式 (第 52-64 行)
run_daemon() {
  local interval="${1:-60}"
  echo $$ > "$PID_FILE"
  trap 'rm -f "$PID_FILE"; exit 0' SIGTERM SIGINT
  while true; do
    run_all_workers
    sleep "$interval"
  done
}
```

**文件**: `.claude/helpers/daemon-manager.sh` (252 行)

```bash
# 启动 metrics daemon (第 80-99 行)
start_metrics_daemon() {
  local interval="${1:-60}"
  nohup node "$SCRIPT_DIR/metrics-db.mjs" daemon "$interval" >> "$LOG_DIR/metrics-daemon.log" 2>&1 &
}

# 状态检查 (第 154-205 行)
show_status() {
  # 显示 Swarm Monitor、Metrics Daemon、MCP Server、Agentic Flow 状态
  # 读取 METRICS_DIR/swarm-activity.json 获取最新指标
}
```

### 4.3 被调用方代码 (指标与学习)

**文件**: `.claude/helpers/metrics-db.mjs` (513 行)

```javascript
// SQLite 数据库表结构 (第 43-99 行)
CREATE TABLE v3_progress (...);      // V3 实现进度
CREATE TABLE security_audit (...);   // 安全审计状态
CREATE TABLE swarm_activity (...);   // Swarm 活动统计
CREATE TABLE performance_metrics (...); // 性能指标
CREATE TABLE module_status (...);    // 模块状态
CREATE TABLE cve_status (...);       // CVE 修复状态

// Daemon 模式 (第 493-506 行)
case 'daemon':
  setInterval(async () => {
    await syncMetrics();
    exportToJSON();  // 导出到 .claude-flow/metrics/*.json
  }, interval * 1000);
```

**文件**: `.claude/helpers/learning-service.mjs` (1144 行)

```javascript
// HNSW 索引实现 (第 171-444 行)
class HNSWIndex {
  add(patternId, embedding) {...}
  search(queryEmbedding, k = 5) {...}  // <1ms 搜索
  remove(patternId) {...}
}

// 学习服务 (第 570-980 行)
class LearningService {
  async storePattern(strategy, domain, metadata) {...}
  async searchPatterns(query, k) {...}
  async consolidate() {...}  // 内存整理 (对应 consolidate worker)
}
```

### 4.4 wifi-densepose-desktop 项目上下文

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/main.rs`

```rust
fn main() {
    wifi_densepose_desktop::run();
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/lib.rs`

```rust
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_dialog::init())
        .manage(state::AppState::default())
        .invoke_handler(tauri::generate_handler![...])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/state.rs`

```rust
/// Top-level application state managed by Tauri.
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,
    pub server: Mutex<ServerState>,    // 管理 sensing-server 子进程
    pub flash: Mutex<FlashState>,
    pub ota: Mutex<OtaState>,
    pub settings: Mutex<SettingsState>,
}
```

**注意**: `daemon-state.json` 位于 `.claude-flow/` 目录，与 Tauri 应用状态 (`AppState`) 是独立的两套状态系统。前者用于 Claude Flow 开发工具链，后者用于运行时应用状态。

---

## 5. 依赖与外部交互

### 5.1 文件系统依赖

```
/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/.claude-flow/
├── daemon-state.json          # 本文件
├── logs/                      # 日志输出目录
├── sessions/                  # 会话状态目录
└── data/                      # 数据文件目录
```

### 5.2 进程依赖

| 进程 | 来源 | 交互方式 |
|------|------|----------|
| `metrics-db.mjs daemon` | `.claude/helpers/` | Node.js SQLite 指标收集 |
| `swarm-monitor.sh` | `.claude/helpers/` | Bash 进程监控 |
| `learning-service.mjs` | `.claude/helpers/` | HNSW 索引与模式学习 |
| `sensing-server` | `wifi-densepose-sensing-server` crate | Tauri 管理的子进程 |

### 5.3 外部工具依赖

- **Node.js**: 运行 `.mjs` 脚本 (metrics-db, learning-service)
- **SQLite**: `sql.js` (WASM 版本) 和 `better-sqlite3` 用于数据持久化
- **Bash**: Worker 调度脚本
- **Tauri CLI**: 桌面应用构建和运行

### 5.4 与主项目的关系

```
RuView/                           # 主项目
├── .claude-flow/
│   └── daemon-state.json         # 主项目 V3 进度 (49 map runs, 45 audit runs...)
├── .claude/helpers/              # 共享脚本
└── rust-port/wifi-densepose-rs/
    └── crates/
        └── wifi-densepose-desktop/
            └── .claude-flow/
                └── daemon-state.json   # 子项目状态 (本文件, 全 0)
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **路径硬编码** | 中 | 文件使用 macOS 用户路径 `/Users/cohen/...`，在其他环境需适配 |
| **并发写入冲突** | 中 | 多个进程同时写入 daemon-state.json 可能导致数据损坏 |
| **Worker 死锁** | 低 | 虽然设置了 5 分钟超时，但复杂任务可能超时失败 |
| **会话 ID 为 null** | 低 | `pending-insights.jsonl` 中 sessionId 均为 null，影响追踪 |
| **文件字段缺失** | 低 | `pending-insights.jsonl` 中 file 字段全为 "unknown" |

### 6.2 边界条件

1. **maxConcurrent=2**: 当多个 worker 同时触发时，只有 2 个能并行执行，其余需排队
2. **resourceThresholds**: 
   - CPU 负载 > 2 (核心数) 时暂停新 worker
   - 空闲内存 < 20% 时暂停新 worker
3. **Worker 间隔**: 最小间隔 10 分钟 (audit)，最大 60 分钟 (document)
4. **Offset 错峰**: 各 worker 首次执行时间错开 2 分钟 (0, 2, 4, 6, 8 分钟...)

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加文件锁机制**
   ```javascript
   // 写入前获取锁
   const lockFile = `${stateFile}.lock`;
   if (existsSync(lockFile)) {
     // 等待或重试
   }
   writeFileSync(lockFile, process.pid.toString());
   // ... 写入 daemon-state.json ...
   unlinkSync(lockFile);
   ```

2. **修复 sessionId 追踪**
   ```javascript
   // 在 pending-insights.jsonl 中正确记录 sessionId
   { "type": "edit", "file": "...", "timestamp": ..., "sessionId": "session-1773101285009" }
   ```

3. **路径抽象化**
   ```json
   {
     "config": {
       "logDir": "${PROJECT_ROOT}/.claude-flow/logs",
       "stateFile": "${PROJECT_ROOT}/.claude-flow/daemon-state.json"
     }
   }
   ```

#### 6.3.2 中期改进

1. **与 Tauri AppState 集成**
   - 将 daemon-state.json 的 worker 状态暴露为 Tauri command
   - 在桌面应用 UI 中显示 worker 运行状态

2. **统一 SQLite 存储**
   - 将 daemon-state.json 迁移到 `metrics.db` (由 metrics-db.mjs 管理)
   - 利用 SQLite 的事务和并发控制

3. **健康检查端点**
   ```rust
   // 在 wifi-densepose-desktop 中添加
   #[tauri::command]
   pub async fn claude_flow_status() -> Result<DaemonStatus, String> {
       // 读取并返回 daemon-state.json 状态
   }
   ```

#### 6.3.3 长期改进

1. **分布式 Worker 调度**
   - 支持跨多个 wifi-densepose-desktop 实例的 worker 协调
   - 使用 consensus 算法 (与 config.yaml 中的 `coordinationStrategy: consensus` 对齐)

2. **自适应调度**
   - 根据历史执行时间动态调整 `intervalMs`
   - 根据系统负载动态调整 `maxConcurrent`

3. **与 ReasoningBank 集成**
   - 将 worker 执行结果作为学习轨迹存储
   - 使用 HNSW 索引优化 worker 调度决策

---

## 7. 附录：配置对比

### 7.1 当前文件 vs 项目根目录文件

| Worker | 子项目 (本文件) | 主项目 (根目录) |
|--------|-----------------|-----------------|
| map | runCount: 0 | runCount: 49, successCount: 49 |
| audit | runCount: 0 | runCount: 45, successCount: 0, failureCount: 45 |
| optimize | runCount: 0 | runCount: 34, failureCount: 34 |
| consolidate | runCount: 0 | runCount: 23, successCount: 23 |
| testgaps | runCount: 0 | runCount: 27, failureCount: 27 |

**分析**: 子项目的 daemon-state.json 是新初始化的状态（全 0），而主项目已有大量运行历史。这表明子项目可能是新创建的开发环境或独立工作空间。

### 7.2 与 config.yaml 的关联

```yaml
# .claude-flow/config.yaml
memory:
  backend: hybrid
  enableHNSW: true
  learningBridge:
    enabled: true
    consolidationThreshold: 10  # 对应 consolidate worker

swarm:
  topology: hierarchical-mesh
  maxAgents: 15  # 与 daemon-state.json 中的 maxConcurrent 相关
```

---

## 8. 总结

`daemon-state.json` 是 Claude Flow V3 开发工具链的核心状态文件，负责管理 7 类后台 worker 的调度、统计和持久化。在 `wifi-densepose-desktop` 子项目中，该文件处于新初始化状态，与主项目的活跃状态形成对比。

该文件与 Tauri 桌面应用的核心状态 (`AppState`) 是独立的两套系统，前者服务于开发工具链，后者服务于运行时应用。未来的改进方向包括文件锁机制、SQLite 统一存储、以及与桌面应用 UI 的深度集成。
