# 研究文档: `daemon-state.json`

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/.claude-flow/daemon-state.json`
- **大小**: 3433 bytes
- **格式**: JSON
- **所属系统**: Claude Flow V3 Daemon 运行时状态

---

## 场景与职责

### 使用场景
`daemon-state.json` 是 Claude Flow V3 后台守护进程（Daemon）的**运行时状态持久化文件**。该文件位于 `rust-port/wifi-densepose-rs` 子项目中，用于：

1. **Daemon 状态恢复**: 系统重启后恢复 Daemon 运行状态
2. **Worker 调度管理**: 记录各 Worker 的执行历史和下次调度时间
3. **配置持久化**: 保存 Daemon 和 Worker 的配置信息
4. **运行时监控**: 提供 Daemon 和 Worker 的实时状态查询

### 核心职责
| 职责 | 说明 |
|------|------|
| 状态持久化 | 保存 Daemon 启动时间、运行状态 |
| Worker 追踪 | 记录每个 Worker 的执行次数、成功率、耗时 |
| 调度管理 | 计算下次执行时间，支持定时任务 |
| 配置管理 | 存储 Worker 配置（间隔、优先级、启用状态） |
| 资源阈值 | 定义 CPU、内存等资源限制 |

---

## 功能点目的

### 1. Daemon 运行时状态
```json
{
  "running": true,
  "startedAt": "2026-02-28T14:10:51.128Z",
  "savedAt": "2026-02-28T14:40:51.152Z"
}
```

| 字段 | 值 | 说明 |
|------|-----|------|
| `running` | `true` | Daemon 当前正在运行 |
| `startedAt` | ISO 8601 时间 | Daemon 启动时间（2026-02-28 14:10:51 UTC） |
| `savedAt` | ISO 8601 时间 | 状态最后保存时间（2026-02-28 14:40:51 UTC） |

**运行时长**: 约 30 分钟（从启动到最后保存）

### 2. Worker 执行统计
系统配置了 7 种 Worker，每种负责不同的代码库维护任务：

| Worker | 用途 | 执行次数 | 成功 | 失败 | 平均耗时 | 状态 |
|--------|------|---------|------|------|---------|------|
| `map` | 代码库映射 | 5 | 5 | 0 | 1.6ms | ✅ 健康 |
| `audit` | 安全分析 | 3 | 0 | 3 | 0ms | ❌ 全部失败 |
| `optimize` | 性能优化 | 2 | 0 | 2 | 0ms | ❌ 全部失败 |
| `consolidate` | 内存整合 | 2 | 2 | 0 | 1ms | ✅ 健康 |
| `testgaps` | 测试覆盖分析 | 1 | 0 | 1 | 0ms | ❌ 失败 |
| `predict` | 预测性预加载 | 0 | 0 | 0 | 0ms | ⏸️ 未运行 |
| `document` | 自动文档生成 | 0 | 0 | 0 | 0ms | ⏸️ 未运行 |

**关键观察**:
- `audit` 和 `optimize` Worker 全部失败，可能存在配置或依赖问题
- `map` 和 `consolidate` Worker 运行良好
- `predict` 和 `document` 未启用（见配置部分）

### 3. 调度时间管理
每个 Worker 记录下次执行时间：

```json
{
  "map": { "nextRun": "2026-02-28T14:40:51.149Z" },
  "audit": { "nextRun": "2026-02-28T14:42:51.146Z" },
  "optimize": { "nextRun": "2026-02-28T14:54:51.146Z" }
}
```

调度间隔由 `config.workers[].intervalMs` 决定。

### 4. 配置管理
```json
{
  "config": {
    "autoStart": false,
    "logDir": "/home/user/wifi-densepose/rust-port/wifi-densepose-rs/.claude-flow/logs",
    "stateFile": "/home/user/wifi-densepose/rust-port/wifi-densepose-rs/.claude-flow/daemon-state.json",
    "maxConcurrent": 2,
    "workerTimeoutMs": 300000
  }
}
```

| 配置项 | 值 | 说明 |
|--------|-----|------|
| `autoStart` | `false` | 不自动启动 Daemon（需手动启动） |
| `maxConcurrent` | 2 | 最多同时运行 2 个 Worker |
| `workerTimeoutMs` | 300000 (5分钟) | Worker 执行超时时间 |
| `maxCpuLoad` | 2 | CPU 负载阈值（2核） |
| `minFreeMemoryPercent` | 20 | 最小空闲内存百分比 |

### 5. Worker 配置详情

| Worker | 间隔 | 偏移 | 优先级 | 描述 | 启用 |
|--------|------|------|--------|------|------|
| `map` | 15分钟 | 0ms | normal | 代码库映射 | ✅ |
| `audit` | 10分钟 | 2分钟 | critical | 安全分析 | ✅ |
| `optimize` | 15分钟 | 4分钟 | high | 性能优化 | ✅ |
| `consolidate` | 30分钟 | 6分钟 | low | 内存整合 | ✅ |
| `testgaps` | 20分钟 | 8分钟 | normal | 测试覆盖分析 | ✅ |
| `predict` | 10分钟 | 0ms | low | 预测性预加载 | ❌ |
| `document` | 60分钟 | 0ms | low | 自动文档生成 | ❌ |

**偏移设计**: 各 Worker 有不同的 `offsetMs`，避免同时启动造成资源竞争。

---

## 具体技术实现

### 数据结构定义

```typescript
interface DaemonState {
  running: boolean;
  startedAt: string;  // ISO 8601
  workers: {
    [workerType: string]: WorkerState;
  };
  config: DaemonConfig;
  savedAt: string;  // ISO 8601
}

interface WorkerState {
  runCount: number;
  successCount: number;
  failureCount: number;
  averageDurationMs: number;
  lastRun: string;   // ISO 8601
  nextRun: string;   // ISO 8601
  isRunning: boolean;
}

interface DaemonConfig {
  autoStart: boolean;
  logDir: string;
  stateFile: string;
  maxConcurrent: number;
  workerTimeoutMs: number;
  resourceThresholds: {
    maxCpuLoad: number;
    minFreeMemoryPercent: number;
  };
  workers: WorkerConfig[];
}

interface WorkerConfig {
  type: string;
  intervalMs: number;
  offsetMs: number;
  priority: 'critical' | 'high' | 'normal' | 'low';
  description: string;
  enabled: boolean;
}
```

### 关键流程

#### 1. Daemon 启动流程
```
读取 daemon-state.json
    ↓
检查 running 字段
    ↓
如果是 true，尝试恢复之前的状态
    ↓
更新 startedAt 为当前时间
    ↓
初始化所有 Worker 的 nextRun
    ↓
启动调度循环
```

#### 2. Worker 调度流程
```
调度循环（每秒检查）
    ↓
获取当前时间
    ↓
遍历所有 enabled=true 的 Worker
    ↓
检查 isRunning（避免重复执行）
    ↓
检查 nextRun <= 当前时间
    ↓
检查资源阈值（CPU、内存）
    ↓
检查并发数 < maxConcurrent
    ↓
启动 Worker 进程
    ↓
更新 isRunning = true
```

#### 3. Worker 完成流程
```
Worker 进程结束
    ↓
收集执行结果（成功/失败、耗时）
    ↓
更新 WorkerState:
  - runCount++
  - successCount++ 或 failureCount++
  - 重新计算 averageDurationMs
  - lastRun = 当前时间
  - nextRun = 当前时间 + intervalMs
  - isRunning = false
    ↓
保存 daemon-state.json
```

#### 4. 状态保存流程
```
任何状态变更
    ↓
更新 savedAt = 当前时间
    ↓
原子写入 daemon-state.json.tmp
    ↓
重命名为 daemon-state.json
    ↓
（可选）同步到磁盘
```

### 调度算法

```javascript
function calculateNextRun(worker, now) {
  const baseTime = worker.lastRun || daemon.startedAt;
  const interval = worker.config.intervalMs;
  const offset = worker.config.offsetMs;
  
  // 计算下一个理论执行点
  let nextRun = baseTime + interval;
  
  // 如果已经过期，从当前时间计算
  while (nextRun <= now) {
    nextRun += interval;
  }
  
  // 添加偏移量（避免多个 Worker 同时启动）
  nextRun += offset;
  
  return nextRun;
}
```

---

## 关键代码路径与文件引用

### 直接相关文件
| 文件 | 路径 | 关系 |
|------|------|------|
| `daemon.pid` | 同目录 | Daemon 进程 ID 文件 |
| `.trend-cache.json` | 同目录 | 趋势缓存（由 Worker 更新） |
| `metrics/` | 同目录 | Worker 生成的指标数据 |

### 调用方（消费者）

#### 1. Daemon 管理脚本
| 脚本 | 路径 | 功能 |
|------|------|------|
| `daemon-manager.sh` | `.claude/helpers/daemon-manager.sh` | 启动/停止/重启 Daemon |
| `worker-manager.sh` | `.claude/helpers/worker-manager.sh` | 管理 Worker 执行 |
| `swarm-monitor.sh` | `.claude/helpers/swarm-monitor.sh` | 监控 Swarm 状态 |

#### 2. CLI 工具
```bash
# 查看 Daemon 状态
npx claude-flow daemon status

# 启动 Daemon
npx claude-flow daemon start

# 停止 Daemon
npx claude-flow daemon stop
```

### 被调用方（生产者）

#### 1. Worker 实现
Worker 是独立的脚本或程序，由 Daemon 调用：

| Worker | 可能的实现 | 输出 |
|--------|-----------|------|
| `map` | `claude-flow map` 命令 | 代码库结构映射 |
| `audit` | 安全扫描脚本 | 漏洞报告 |
| `optimize` | 性能分析工具 | 优化建议 |
| `consolidate` | 内存整合脚本 | 清理报告 |
| `testgaps` | 测试覆盖工具 | 覆盖率报告 |

#### 2. 项目级配置
根项目的 `.claude/settings.json` 定义了全局 Daemon 配置：
```json
{
  "claudeFlow": {
    "daemon": {
      "autoStart": true,
      "workers": ["map", "audit", "optimize", "consolidate", "testgaps"]
    }
  }
}
```

### 跨项目引用
```
RuView/
├── .claude-flow/
│   ├── daemon-state.json          # 根项目状态
│   └── ...
└── rust-port/wifi-densepose-rs/
    └── .claude-flow/
        ├── daemon-state.json      # 本文件（子项目状态）
        ├── .trend-cache.json
        └── ...
```

---

## 依赖与外部交互

### 依赖的系统组件

#### 1. Claude Flow V3 运行时
- **安装**: `npm install -g claude-flow@alpha`
- **配置**: `.claude/settings.json`
- **环境变量**:
  ```bash
  CLAUDE_FLOW_V3_ENABLED=true
  CLAUDE_FLOW_HOOKS_ENABLED=true
  ```

#### 2. 文件系统
| 路径 | 用途 |
|------|------|
| `logDir` | 存储 Worker 日志 |
| `stateFile` | 本文件的位置 |
| `metrics/` | 存储生成的指标 JSON |

#### 3. 进程管理
```bash
# Daemon 进程
ps aux | grep claude-flow

# Worker 进程
ps aux | grep -E "(map|audit|optimize|consolidate|testgaps)"
```

### 外部交互图
```
┌─────────────────────────────────────────────────────────────┐
│                      Daemon 生命周期                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐    start     ┌──────────────────┐        │
│  │   Stopped    │ ───────────→ │     Running      │        │
│  │              │              │  ┌────────────┐  │        │
│  │ daemon-state │              │  │  Worker    │  │        │
│  │  {running:   │              │  │  Scheduler │  │        │
│  │    false}    │              │  └─────┬──────┘  │        │
│  └──────────────┘              │        │         │        │
│       ↑                        │   spawn │ workers │        │
│       │ stop                   │        ↓         │        │
│       └─────────────────────── │  ┌────────────┐  │        │
│                                │  │   Worker   │  │        │
│                                │  │  Processes │  │        │
│                                │  └────────────┘  │        │
│                                └──────────────────┘        │
│                                        │                    │
│                                        ↓ save state         │
│                                ┌──────────────┐            │
│                                │ daemon-state │            │
│                                │  {running:   │            │
│                                │    true}     │            │
│                                └──────────────┘            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 风险、边界与改进建议

### 风险分析

#### 1. Worker 失败风险（高优先级）
- **现象**: `audit` 和 `optimize` Worker 全部失败（3/3 和 2/2）
- **影响**: 安全漏洞和性能问题无法被检测
- **根因可能**:
  - 缺少必要的依赖工具（如安全扫描器）
  - Worker 脚本权限问题
  - 配置错误（如路径不正确）
- **建议**:
  ```bash
  # 检查 Worker 日志
  tail -f rust-port/wifi-densepose-rs/.claude-flow/logs/*.log
  
  # 手动运行 Worker 调试
  cd rust-port/wifi-densepose-rs
  npx claude-flow worker audit --verbose
  ```

#### 2. 单点故障风险
- **风险**: 所有状态存储在单个 JSON 文件，损坏后无法恢复
- **影响**: Daemon 无法启动，Worker 调度历史丢失
- **缓解**:
  - 定期备份: `cp daemon-state.json daemon-state.json.bak`
  - 使用 SQLite 替代 JSON（如 `.claude/helpers/metrics-db.mjs`）

#### 3. 资源竞争风险
- **风险**: `maxConcurrent: 2` 可能不足以处理所有 Worker
- **影响**: 高优先级 Worker（如 `audit`）被低优先级 Worker 阻塞
- **建议**: 根据优先级动态调整并发数

#### 4. 时间漂移风险
- **风险**: 系统时间变更可能导致调度异常
- **影响**: Worker 不再按计划执行
- **缓解**: 使用单调时钟（monotonic clock）计算间隔

### 边界条件

| 边界条件 | 当前值 | 限制 |
|---------|--------|------|
| Worker 数量 | 7 | 理论上无限制，但过多会影响性能 |
| 状态文件大小 | 3433 bytes | JSON 格式，随 Worker 数量增长 |
| 执行超时 | 5 分钟 | 长任务可能被中断 |
| 并发限制 | 2 | 可配置，但受 CPU/内存限制 |
| 调度精度 | 秒级 | 依赖事件循环，非实时系统 |

### 改进建议

#### 1. 短期改进

**1.1 修复失败的 Worker**
```bash
# 添加 Worker 失败重试机制
{
  "workers": {
    "audit": {
      "retryCount": 3,
      "retryDelayMs": 60000
    }
  }
}
```

**1.2 添加健康检查端点**
```json
{
  "health": {
    "status": "degraded",
    "failedWorkers": ["audit", "optimize", "testgaps"],
    "lastCheck": "2026-02-28T14:40:51.152Z"
  }
}
```

#### 2. 中期改进

**2.1 迁移到 SQLite**
参考 `.claude/helpers/metrics-db.mjs`，使用 SQLite 存储状态：
```sql
CREATE TABLE workers (
  type TEXT PRIMARY KEY,
  run_count INTEGER,
  success_count INTEGER,
  failure_count INTEGER,
  last_run TIMESTAMP,
  next_run TIMESTAMP
);
```

**2.2 Worker 依赖管理**
```json
{
  "workers": [
    {
      "type": "optimize",
      "dependsOn": ["map"],
      "description": "性能优化（依赖代码库映射）"
    }
  ]
}
```

**2.3 动态调度**
根据系统负载动态调整 Worker 间隔：
```javascript
if (cpuLoad > maxCpuLoad) {
  worker.nextRun += 60000; // 延迟 1 分钟
}
```

#### 3. 长期改进

**3.1 分布式调度**
支持多节点 Daemon 协调：
```json
{
  "coordination": {
    "mode": "distributed",
    "nodeId": "worker-node-1",
    "leaderElection": true
  }
}
```

**3.2 智能调度**
基于历史执行时间预测最优调度：
```json
{
  "predictiveScheduling": {
    "enabled": true,
    "model": "linear-regression",
    "features": ["timeOfDay", "dayOfWeek", "codeChangeFrequency"]
  }
}
```

### 监控建议

```bash
# 1. 检查 Daemon 是否运行
if [ -f daemon.pid ] && ps -p $(cat daemon.pid) > /dev/null; then
  echo "Daemon is running"
else
  echo "Daemon is stopped"
fi

# 2. 监控 Worker 失败率
jq '.workers | to_entries | map({
  name: .key,
  failRate: (.value.failureCount / .value.runCount * 100)
})' daemon-state.json

# 3. 检查调度延迟
jq '.workers | to_entries | map({
  name: .key,
  nextRun: .value.nextRun,
  delay: (now - (.value.nextRun | fromdateiso8601))
})' daemon-state.json
```

---

## 总结

`daemon-state.json` 是 Claude Flow V3 的核心状态文件，负责 Daemon 和 Worker 的调度管理。当前配置显示：

1. **健康状态**: `map` 和 `consolidate` Worker 运行良好
2. **问题**: `audit`、`optimize`、`testgaps` Worker 全部失败，需要立即排查
3. **建议**: 
   - 立即检查失败 Worker 的日志
   - 考虑迁移到 SQLite 提高可靠性
   - 添加健康检查和告警机制
