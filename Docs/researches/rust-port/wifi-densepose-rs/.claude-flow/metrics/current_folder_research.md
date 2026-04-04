# 研究文档: rust-port/wifi-densepose-rs/.claude-flow/metrics

## 执行器信息
- **executor**: kimi
- **model**: k2p5
- **研究目标**: `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/.claude-flow/metrics`
- **文档生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位
`rust-port/wifi-densepose-rs/.claude-flow/metrics` 是 Claude Flow V3 智能开发工作流系统在 **wifi-densepose-rs** Rust 项目中的指标收集与持久化子目录。该目录属于 Claude Flow 的本地状态存储体系，用于记录代码库映射、模式整合、工作流统计等元数据。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **代码库结构映射** | 记录项目结构特征（hasPackageJson, hasTsConfig, hasClaudeFlow 等） |
| **工作流状态持久化** | 存储 daemon-state.json 中各 worker 的运行统计（runCount, successCount, failureCount） |
| **模式整合追踪** | 记录 pattern consolidation 的统计信息（patternsConsolidated, memoryCleaned, duplicatesRemoved） |
| **趋势缓存** | 存储 .trend-cache.json 中的智能度评分（intelligence score） |

### 1.3 与项目根目录 metrics 的关系

```
/home/sansha/Github/RuView/
├── .claude-flow/metrics/          # 根级 metrics（V3 主项目）
│   ├── v3-progress.json           # DDD 进度、Swarm 状态
│   ├── security-audit.json        # CVE 修复状态
│   ├── swarm-activity.json        # 代理活动统计
│   ├── learning.json              # 学习系统状态
│   └── performance.json           # 性能基准数据
│
└── rust-port/wifi-densepose-rs/
    └── .claude-flow/metrics/      # 本研究目标（子项目）
        ├── codebase-map.json      # 代码库结构映射
        └── consolidation.json     # 模式整合统计
```

子项目的 metrics 目录结构精简，仅包含核心映射和整合统计，不包含根级 metrics 的完整功能集。

---

## 2. 功能点目的

### 2.1 codebase-map.json

**目的**: 记录项目扫描时的结构特征，用于 Claude Flow 快速判断项目类型和配置状态。

**关键字段**:
```json
{
  "timestamp": "2026-02-28T14:40:51.151Z",    // 扫描时间戳
  "projectRoot": "/home/user/wifi-densepose/rust-port/wifi-densepose-rs",
  "structure": {
    "hasPackageJson": false,    // 无 Node.js 项目配置
    "hasTsConfig": false,       // 无 TypeScript 配置
    "hasClaudeConfig": false,   // 无专用 Claude 配置
    "hasClaudeFlow": true       // 已启用 Claude Flow
  },
  "scannedAt": 1772289651152    // Unix 毫秒时间戳
}
```

**业务价值**:
- 快速识别项目技术栈（此项目为纯 Rust 项目）
- 判断是否需要初始化 Claude Flow 配置
- 追踪项目结构变化历史

### 2.2 consolidation.json

**目的**: 追踪模式整合（Pattern Consolidation）工作流的执行效果。

**关键字段**:
```json
{
  "timestamp": "2026-02-28T14:17:51.145Z",
  "patternsConsolidated": 0,   // 已整合的模式数量
  "memoryCleaned": 0,          // 清理的内存条目数
  "duplicatesRemoved": 0       // 移除的重复项数量
}
```

**业务价值**:
- 评估记忆系统的健康度
- 检测重复知识积累问题
- 触发自动清理工作流

### 2.3 daemon-state.json（父目录）

虽然位于父目录 `.claude-flow/`，但与 metrics 紧密相关，记录 Worker 调度状态：

**Worker 类型与状态**:
| Worker | 用途 | 运行统计 |
|--------|------|----------|
| `map` | 代码库映射 | runCount: 5, successCount: 5 |
| `audit` | 安全分析 | runCount: 3, failureCount: 3 |
| `optimize` | 性能优化 | runCount: 2, failureCount: 2 |
| `consolidate` | 内存整合 | runCount: 2, successCount: 2 |
| `testgaps` | 测试覆盖分析 | runCount: 1, failureCount: 1 |
| `predict` | 预测预加载 | 未运行 |
| `document` | 自动文档 | 未运行 |

### 2.4 .trend-cache.json（父目录）

```json
{"intelligence":35,"timestamp":1774903706609}
```

存储智能度评分（0-100），反映 Claude Flow 对项目的理解深度。

---

## 3. 具体技术实现

### 3.1 数据持久化协议

**文件格式**: JSON（纯文本，无加密）
**编码**: UTF-8
**换行**: Unix 风格（LF）

**写入模式**:
1. **原子写入**: 先写入临时文件，再重命名（避免半写状态）
2. **时间戳同步**: 所有文件使用 ISO-8601 格式时间戳
3. **双时间戳**: 同时记录人类可读格式和 Unix 毫秒格式

### 3.2 关键数据结构

#### WorkerStats（daemon-state.json 中的 worker 统计）
```typescript
interface WorkerStats {
  runCount: number;           // 总运行次数
  successCount: number;       // 成功次数
  failureCount: number;       // 失败次数
  averageDurationMs: number;  // 平均执行时长（毫秒）
  lastRun: string;            // ISO-8601 最后运行时间
  nextRun: string;            // ISO-8601 下次计划运行时间
  isRunning: boolean;         // 当前是否正在运行
}
```

#### WorkerConfig（daemon-state.json 中的 worker 配置）
```typescript
interface WorkerConfig {
  type: string;               // worker 类型标识
  intervalMs: number;         // 执行间隔（毫秒）
  offsetMs: number;           // 首次执行偏移（毫秒）
  priority: 'critical' | 'high' | 'normal' | 'low';
  description: string;        // 人类可读描述
  enabled: boolean;           // 是否启用
}
```

### 3.3 工作流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Worker 调度器  │────▶│   执行具体任务    │────▶│  更新 metrics   │
│  (daemon-state) │     │  (map/audit/...) │     │  (JSON 文件)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
         │                                               │
         │                                               ▼
         │                                      ┌─────────────────┐
         │                                      │  触发下游 hooks  │
         │                                      │ (learning-hooks) │
         │                                      └─────────────────┘
         ▼
┌─────────────────┐
│  计算 nextRun   │
│ (当前时间+interval)
└─────────────────┘
```

### 3.4 与根级 metrics 的差异

| 特性 | 根级 metrics (RuView) | 子项目 metrics (wifi-densepose-rs) |
|------|----------------------|-----------------------------------|
| 数据库后端 | SQLite (metrics.db) | 无（纯 JSON） |
| 实时更新 | 是（daemon 进程） | 否（按需扫描） |
| 安全审计 | 完整 CVE 追踪 | 无 |
| 性能基准 | Flash Attention 等 | 无 |
| Swarm 协调 | 15 代理层级网格 | 无 |
| DDD 进度 | 5 域完整追踪 | 无 |

---

## 4. 关键代码路径与文件引用

### 4.1 直接文件清单

| 文件路径 | 类型 | 大小 | 说明 |
|---------|------|------|------|
| `codebase-map.json` | JSON | 282 B | 代码库结构映射 |
| `consolidation.json` | JSON | 122 B | 模式整合统计 |

### 4.2 关联文件（父目录）

| 文件路径 | 类型 | 大小 | 说明 |
|---------|------|------|------|
| `../daemon-state.json` | JSON | 3.4 KB | Worker 调度状态 |
| `../.trend-cache.json` | JSON | 45 B | 智能度缓存 |
| `../daemon.pid` | TEXT | 5 B | Daemon 进程 ID |

### 4.3 调用方代码路径

**Bash 脚本调用**（来自根级 `.claude/helpers/`）:

1. **worker-manager.sh** (行 9, 11)
   ```bash
   METRICS_DIR="$PROJECT_ROOT/.claude-flow/metrics"
   PID_FILE="$METRICS_DIR/worker-manager.pid"
   LOG_FILE="$METRICS_DIR/worker-manager.log"
   ```

2. **sync-v3-metrics.sh** (行 8-9)
   ```bash
   METRICS_DIR="$PROJECT_ROOT/.claude-flow/metrics"
   SECURITY_DIR="$PROJECT_ROOT/.claude-flow/security"
   ```

3. **v3-quick-status.sh** (行 25-38)
   ```bash
   if [ -f ".claude-flow/metrics/v3-progress.json" ]; then
     DOMAINS=$(jq -r '.domains.completed // 0' ".claude-flow/metrics/v3-progress.json")
   fi
   ```

4. **perf-worker.sh** (行 9-12)
   ```bash
   METRICS_DIR="$PROJECT_ROOT/.claude-flow/metrics"
   PERF_FILE="$METRICS_DIR/performance.json"
   LAST_RUN_FILE="$METRICS_DIR/.perf-last-run"
   ```

**Node.js 调用**（metrics-db.mjs）:

```javascript
const DB_PATH = join(PROJECT_ROOT, '.claude-flow', 'metrics.db');
const metricsDir = join(PROJECT_ROOT, '.claude-flow/metrics');

// 导出到 JSON（向后兼容）
writeFileSync(join(metricsDir, 'v3-progress.json'), ...);
writeFileSync(join(metricsDir, 'swarm-activity.json'), ...);
```

### 4.4 Rust 代码中的 metrics 引用

在 `wifi-densepose-rs` 子项目中，metrics 目录本身**不被 Rust 代码直接引用**。但项目内的相关 metrics 功能分布在以下 Rust 模块：

1. **crates/ruv-neural/ruv-neural-graph/src/metrics.rs**
   - 脑网络分析指标（global_efficiency, clustering_coefficient, betweenness_centrality 等）
   - 与 `.claude-flow/metrics` 无直接关联

2. **crates/wifi-densepose-sensing-server/src/trainer.rs**
   - 训练指标（PCK, OKS, loss components）
   - Checkpoint 保存/加载（与 consolidation 概念相关）

3. **crates/wifi-densepose-wasm-edge/src/lrn_ewc_lifelong.rs**
   - EWC（Elastic Weight Consolidation）终身学习指标
   - Fisher Information 更新、任务边界检测

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 具体依赖 | 用途 |
|---------|---------|------|
| 运行时 | Node.js (>=18) | 执行 metrics-db.mjs |
| 包管理 | npm/sql.js | SQLite 数据库支持 |
| 包管理 | npm/better-sqlite3 | 学习服务数据库 |
| 系统工具 | jq | JSON 查询处理 |
| 系统工具 | ps | 进程计数 |
| 系统工具 | bc | 数值计算 |

### 5.2 上游调用方

```
Claude Flow CLI (npx @claude-flow/cli)
    │
    ├──▶ daemon-manager.sh ──▶ worker-manager.sh
    │                              │
    │                              ├──▶ perf-worker.sh
    │                              ├──▶ pattern-consolidator.sh
    │                              ├──▶ ddd-tracker.sh
    │                              └──▶ ...
    │
    └──▶ metrics-db.mjs (Node.js daemon)
            │
            ├──▶ 读取 v3/ 目录结构
            ├──▶ 更新 SQLite (metrics.db)
            └──▶ 导出 JSON 到 metrics/
```

### 5.3 下游消费方

1. **statusline.cjs** - 状态栏实时显示
2. **learning-hooks.sh** - 学习系统状态同步
3. **v3-quick-status.sh** - 快速状态查询
4. **GitHub Actions** - CI/CD 状态报告（潜在）

### 5.4 文件系统交互

```
.claude-flow/
├── metrics/
│   ├── codebase-map.json      ◀─── 由 map worker 写入
│   ├── consolidation.json     ◀─── 由 consolidate worker 写入
│   ├── v3-progress.json       ◀─── 由 metrics-db.mjs 导出
│   ├── swarm-activity.json    ◀─── 由 metrics-db.mjs 导出
│   ├── performance.json       ◀─── 由 perf-worker.sh 写入
│   ├── learning.json          ◀─── 由 learning-hooks.sh 写入
│   ├── security-audit.json    ◀─── 由 security-scanner.sh 写入
│   └── .perf-last-run         ◀─── 节流控制文件
│
├── metrics.db                 ◀─── SQLite 主数据库
├── daemon-state.json          ◀─── Worker 调度状态
├── .trend-cache.json          ◀─── 智能度缓存
└── logs/
    ├── daemon.log
    ├── metrics-daemon.log
    └── worker-manager.log
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 风险描述 | 影响 |
|---------|---------|------|
| **中** | JSON 文件无并发控制 | 多 Worker 同时写入可能导致数据损坏 |
| **中** | 无数据验证模式 | 字段类型错误可能导致解析失败 |
| **低** | 时间戳使用字符串 | 时区处理可能存在歧义 |
| **低** | 无历史版本控制 | 无法回溯 metrics 变化历史 |
| **低** | 硬编码路径 | 项目迁移时需要手动更新路径 |

### 6.2 边界条件

1. **文件大小限制**: 当前 JSON 文件均小于 1KB，无大文件风险
2. **Worker 失败处理**: `audit` 和 `optimize` worker 当前 failureCount > 0，需要调查
3. **时区假设**: 时间戳使用 UTC（Z 后缀），但部分脚本可能使用本地时间
4. **权限边界**: 假设运行用户对 `.claude-flow/` 目录有读写权限

### 6.3 改进建议

#### 短期（高优先级）

1. **添加文件锁机制**
   ```bash
   # 写入前获取锁
   flock "$METRICS_DIR/.lock" -c 'echo "$data" > "$file"'
   ```

2. **统一使用 SQLite 后端**
   - 子项目 metrics 当前使用纯 JSON
   - 建议复用根级的 `metrics-db.mjs` 实现

3. **修复失败 Worker**
   ```bash
   # 调查 audit 和 optimize worker 的失败原因
   cat .claude-flow/logs/worker-manager.log | grep -E "(audit|optimize)"
   ```

#### 中期（中优先级）

4. **添加数据验证**
   - 使用 JSON Schema 验证写入的数据
   - 在 metrics-db.mjs 中添加类型检查

5. **历史版本追踪**
   ```javascript
   // 在 metrics.db 中添加 history 表
   CREATE TABLE metrics_history (
     id INTEGER PRIMARY KEY AUTOINCREMENT,
     table_name TEXT,
     record_id TEXT,
     old_value TEXT,
     new_value TEXT,
     changed_at TEXT
   );
   ```

6. **路径配置化**
   ```javascript
   // 使用环境变量或配置文件
   const METRICS_DIR = process.env.CLAUDE_FLOW_METRICS_DIR 
     || join(PROJECT_ROOT, '.claude-flow/metrics');
   ```

#### 长期（低优先级）

7. **与 Rust 项目深度集成**
   - 在 `wifi-densepose-rs` 中添加 metrics 导出端点
   - 使用 `metrics` crate（如 `metrics-rs`）实现内部指标收集
   - 通过 WebSocket 或 HTTP 将 Rust 运行时指标同步到 Claude Flow

8. **可视化仪表板**
   - 基于 `wifi-densepose-desktop` 的 Tauri UI
   - 添加 metrics 可视化组件
   - 实时显示训练指标、代码库健康度等

### 6.4 监控检查清单

```bash
# 每日检查
- [ ] daemon-state.json 中无异常高的 failureCount
- [ ] metrics 文件大小无异常增长（>10KB）
- [ ] 时间戳保持更新（非陈旧数据）

# 每周检查
- [ ] consolidation.json 中 patternsConsolidated 合理增长
- [ ] .trend-cache.json 中 intelligence 分数趋势
- [ ] 日志文件无 ERROR 级别条目

# 每月检查
- [ ] 清理旧的 session-export 文件
- [ ] 压缩或归档历史 metrics 数据
- [ ] 评估 Worker 间隔配置是否合理
```

---

## 7. 附录：相关代码片段

### 7.1 daemon-state.json Worker 配置详解

```json
{
  "workers": [
    {
      "type": "map",
      "intervalMs": 900000,      // 15 分钟
      "offsetMs": 0,
      "priority": "normal",
      "description": "Codebase mapping",
      "enabled": true
    },
    {
      "type": "audit",
      "intervalMs": 600000,      // 10 分钟
      "offsetMs": 120000,        // 首次延迟 2 分钟
      "priority": "critical",
      "description": "Security analysis",
      "enabled": true
    }
  ]
}
```

### 7.2 资源阈值配置

```json
{
  "resourceThresholds": {
    "maxCpuLoad": 2,             // 最大 CPU 负载（核心数）
    "minFreeMemoryPercent": 20   // 最小空闲内存百分比
  }
}
```

---

*文档结束*
