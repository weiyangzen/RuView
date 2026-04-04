# daemon-state.json 研究文档

## 文件信息
- **路径**: `.claude-flow/daemon-state.json`
- **大小**: 3,435 bytes
- **格式**: JSON
- **所属系统**: Claude Flow V3 守护进程状态
- **最后保存**: 2026-03-09T15:43:00.933Z

---

## 场景与职责

### 使用场景
`daemon-state.json` 是 Claude Flow V3 守护进程的**核心状态持久化文件**，记录了后台 Worker 系统的完整运行状态。该文件由守护进程在运行期间持续更新，用于：
1. Worker 执行统计追踪
2. 守护进程重启后的状态恢复
3. 系统健康监控和诊断
4. 任务调度决策

### 核心职责
1. **运行时状态记录**: 守护进程是否运行、启动时间
2. **Worker 统计**: 各 Worker 的执行次数、成功率、平均耗时
3. **调度信息**: 下次执行时间、是否正在运行
4. **配置持久化**: Worker 调度配置（间隔、优先级、启用状态）

---

## 功能点目的

### 1. 运行时状态 (`running`, `startedAt`)

| 字段 | 值 | 说明 |
|------|-----|------|
| `running` | true | 守护进程当前运行状态 |
| `startedAt` | 2026-03-09T15:26:00.921Z | 守护进程启动时间（ISO 8601） |

### 2. Worker 统计 (`workers`)

系统配置了 7 个 Worker，当前状态如下：

#### 2.1 map Worker（代码库映射）
```json
{
  "runCount": 49,
  "successCount": 49,
  "failureCount": 0,
  "averageDurationMs": 1.29,
  "lastRun": "2026-02-28T16:13:19.194Z",
  "nextRun": "2026-03-09T15:56:00.928Z",
  "isRunning": false
}
```
- **状态**: ✅ 健康（100% 成功率）
- **用途**: 代码库结构分析和映射

#### 2.2 audit Worker（安全分析）
```json
{
  "runCount": 45,
  "successCount": 0,
  "failureCount": 45,
  "averageDurationMs": 0,
  "lastRun": "2026-03-09T15:43:00.933Z",
  "nextRun": "2026-03-09T15:38:00.914Z",
  "isRunning": false
}
```
- **状态**: ❌ 异常（0% 成功率，45 次全部失败）
- **用途**: 安全审计和 CVE 扫描
- **问题**: 需要调查失败原因

#### 2.3 optimize Worker（性能优化）
```json
{
  "runCount": 34,
  "successCount": 0,
  "failureCount": 34,
  "averageDurationMs": 0,
  "lastRun": "2026-02-28T16:23:19.387Z",
  "nextRun": "2026-03-09T15:45:00.915Z",
  "isRunning": false
}
```
- **状态**: ❌ 异常（0% 成功率，34 次全部失败）
- **用途**: 性能分析和优化建议
- **问题**: 需要调查失败原因

#### 2.4 consolidate Worker（内存整合）
```json
{
  "runCount": 23,
  "successCount": 23,
  "failureCount": 0,
  "averageDurationMs": 0.65,
  "lastRun": "2026-02-28T16:05:19.091Z",
  "nextRun": "2026-03-09T16:02:00.918Z",
  "isRunning": false
}
```
- **状态**: ✅ 健康（100% 成功率）
- **用途**: 内存模式整合和清理

#### 2.5 testgaps Worker（测试覆盖分析）
```json
{
  "runCount": 27,
  "successCount": 0,
  "failureCount": 27,
  "averageDurationMs": 0,
  "lastRun": "2026-02-28T16:08:19.369Z",
  "nextRun": "2026-03-09T15:54:00.920Z",
  "isRunning": false
}
```
- **状态**: ❌ 异常（0% 成功率，27 次全部失败）
- **用途**: 测试覆盖率缺口分析
- **问题**: 需要调查失败原因

#### 2.6 predict Worker（预测预加载）
```json
{
  "runCount": 0,
  "successCount": 0,
  "failureCount": 0,
  "averageDurationMs": 0,
  "isRunning": false
}
```
- **状态**: ⏸️ 未启用（配置中 `enabled: false`）
- **用途**: 预测性资源预加载

#### 2.7 document Worker（自动文档）
```json
{
  "runCount": 0,
  "successCount": 0,
  "failureCount": 0,
  "averageDurationMs": 0,
  "isRunning": false
}
```
- **状态**: ⏸️ 未启用（配置中 `enabled: false`）
- **用途**: 自动生成代码文档

### 3. 配置 (`config`)

#### 3.1 守护进程配置
| 参数 | 值 | 说明 |
|------|-----|------|
| `autoStart` | false | 不随系统启动自动启动 |
| `logDir` | `/Users/cohen/GitHub/ruvnet/RuView/.claude-flow/logs` | 日志目录（绝对路径） |
| `stateFile` | `/Users/cohen/GitHub/ruvnet/RuView/.claude-flow/daemon-state.json` | 本文件路径 |
| `maxConcurrent` | 2 | 最大并发 Worker 数 |
| `workerTimeoutMs` | 300000 | Worker 超时时间（5 分钟） |

#### 3.2 资源阈值
| 参数 | 值 | 说明 |
|------|-----|------|
| `maxCpuLoad` | 2 | 最大 CPU 负载（2 核） |
| `minFreeMemoryPercent` | 20 | 最小空闲内存百分比 |

#### 3.3 Worker 调度配置

| Worker | 间隔 | 偏移 | 优先级 | 描述 | 启用 |
|--------|------|------|--------|------|------|
| map | 15 分钟 | 0 | normal | 代码库映射 | ✅ |
| audit | 10 分钟 | 2 分钟 | critical | 安全分析 | ✅ |
| optimize | 15 分钟 | 4 分钟 | high | 性能优化 | ✅ |
| consolidate | 30 分钟 | 6 分钟 | low | 内存整合 | ✅ |
| testgaps | 20 分钟 | 8 分钟 | normal | 测试覆盖分析 | ✅ |
| predict | 10 分钟 | 0 | low | 预测预加载 | ❌ |
| document | 60 分钟 | 0 | low | 自动文档 | ❌ |

**调度策略**: 使用偏移量（offsetMs）错峰执行，避免资源争抢。

---

## 具体技术实现

### 数据结构

```typescript
interface DaemonState {
  running: boolean;
  startedAt: string;  // ISO 8601
  workers: {
    [workerType: string]: {
      runCount: number;
      successCount: number;
      failureCount: number;
      averageDurationMs: number;
      lastRun?: string;
      nextRun?: string;
      isRunning: boolean;
    }
  };
  config: {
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
  };
  savedAt: string;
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

#### Worker 执行流程
```
1. 调度器检查 nextRun 时间
   ↓
2. 时间到达，检查资源阈值
   ↓
3. 设置 isRunning = true
   ↓
4. 执行 Worker 任务
   ↓
5. 更新统计：runCount, successCount/failureCount
   ↓
6. 计算 averageDurationMs（滑动平均）
   ↓
7. 更新 lastRun = now
   ↓
8. 计算 nextRun = now + intervalMs
   ↓
9. 设置 isRunning = false
   ↓
10. 持久化到 daemon-state.json
```

#### 状态恢复流程
```
1. 守护进程启动
   ↓
2. 读取 daemon-state.json
   ↓
3. 检查 running 状态
   ↓
4. 验证 Worker 配置一致性
   ↓
5. 恢复调度队列（基于 nextRun）
   ↓
6. 启动调度循环
```

### 平均耗时计算
使用指数移动平均（EMA）：
```
avg_new = (duration + avg_old * (n-1)) / n
```
其中 n 为历史权重因子（通常取 runCount 或固定值如 10）。

### 时间计算
- **lastRun**: 上次实际执行时间
- **nextRun**: 下次计划执行时间 = lastRun + intervalMs
- **时间戳格式**: ISO 8601（带毫秒和时区）

---

## 关键代码路径与文件引用

### 读取方

| 组件 | 用途 |
|------|------|
| 守护进程 | 启动时恢复状态 |
| CLI (`status`) | 显示系统状态 |
| CLI (`doctor`) | 健康诊断 |
| Hooks 系统 | Worker 触发决策 |

### 写入方

| 组件 | 触发时机 |
|------|----------|
| Worker 执行器 | 每次 Worker 完成时 |
| 调度器 | 下次执行时间更新时 |
| 守护进程 | 启动/关闭时 |

### 相关文件

```
.claude-flow/
├── daemon-state.json        # 本文件：守护进程状态
├── config.yaml             # 配置：影响 Worker 行为
├── .trend-cache.json       # 缓存：intelligence 值（受 Worker 影响）
├── metrics/                # 指标：Worker 输出数据
│   ├── codebase-map.json   # map Worker 输出
│   ├── security-audit.json # audit Worker 输出
│   ├── consolidation.json  # consolidate Worker 输出
│   ├── learning.json       # 学习统计
│   ├── swarm-activity.json # Swarm 活动
│   └── v3-progress.json    # V3 进度
├── logs/                   # 日志：Worker 详细日志
└── security/
    └── audit-status.json   # 安全审计状态
```

### 外部依赖

| 文件 | 关系 |
|------|------|
| `metrics/codebase-map.json` | map Worker 输出 |
| `metrics/security-audit.json` | audit Worker 输出 |
| `metrics/consolidation.json` | consolidate Worker 输出 |
| `security/audit-status.json` | audit Worker 详细状态 |

---

## 依赖与外部交互

### 内部依赖

| 依赖 | 说明 |
|------|------|
| Worker 调度器 | 基于本文件进行任务调度 |
| 资源监控器 | 检查 CPU/内存阈值 |
| 持久化层 | 定期保存状态到磁盘 |

### 外部交互

| 交互方 | 方式 | 用途 |
|--------|------|------|
| 文件系统 | 读写 JSON | 状态持久化 |
| CLI 工具 | 读取 | 状态查询和诊断 |
| MCP Server | 通过 CLI 读取 | AI 辅助诊断 |

### 环境变量

通过 `config.yaml` 和 `.mcp.json` 影响：
- `CLAUDE_FLOW_HOOKS_ENABLED`: 影响 Worker 触发
- `CLAUDE_FLOW_MODE`: 影响 Worker 行为模式

---

## 风险、边界与改进建议

### 潜在风险

#### 1. 数据丢失风险
- **问题**: 守护进程崩溃时，最后一次更新可能丢失
- **影响**: Worker 统计不准确，可能重复执行
- **缓解**: 
  - 使用写前日志（WAL）模式
  - 关键状态变更立即持久化

#### 2. 并发写入风险
- **问题**: 多个 Worker 同时完成，竞争写入状态文件
- **影响**: 数据竞争，统计丢失
- **缓解**: 
  - 使用文件锁（flock）
  - 内存中合并更新，定期批量写入

#### 3. 时间漂移风险
- **问题**: 系统时间调整导致 nextRun 不准确
- **影响**: Worker 调度异常
- **缓解**: 
  - 使用单调时钟（monotonic clock）计算间隔
  - 启动时重新计算 nextRun

#### 4. Worker 失败累积
- **问题**: audit、optimize、testgaps Worker 100% 失败
- **影响**: 系统功能缺失，资源浪费
- **建议**: 
  - 调查失败原因（查看 `logs/` 目录）
  - 考虑临时禁用失败 Worker
  - 添加失败告警机制

### 边界条件

| 边界 | 行为 |
|------|------|
| 文件不存在 | 创建默认配置，所有 Worker 从零开始 |
| JSON 损坏 | 备份损坏文件，创建新配置，记录错误 |
| nextRun 过期 | 立即触发执行，重新计算下次时间 |
| isRunning 为 true 但进程已死 | 超时后重置，允许重新调度 |
| runCount 溢出 | 使用 64 位整数，实际不会溢出 |
| 磁盘满 | 内存中继续运行，记录警告，尝试恢复写入 |

### 改进建议

#### 1. 健康检查增强
添加 Worker 健康评分：
```json
{
  "workers": {
    "audit": {
      "healthScore": 0,
      "lastError": "Connection timeout",
      "consecutiveFailures": 45
    }
  }
}
```

#### 2. 自动故障恢复
- 连续失败 10 次后自动禁用 Worker
- 发送告警通知
- 提供一键诊断命令

#### 3. 历史趋势
添加历史执行记录：
```json
{
  "history": {
    "audit": [
      {"time": "2026-03-09T15:33:00Z", "success": false, "error": "..."},
      {"time": "2026-03-09T15:43:00Z", "success": false, "error": "..."}
    ]
  }
}
```

#### 4. 配置热更新
支持不重启修改 Worker 配置：
```bash
npx @claude-flow/cli@latest daemon reload
```

#### 5. 分布式状态
对于多机部署，支持状态同步：
```json
{
  "nodeId": "worker-1",
  "cluster": {
    "nodes": ["worker-1", "worker-2"],
    "leader": "worker-1"
  }
}
```

#### 6. 失败诊断命令
```bash
npx @claude-flow/cli@latest daemon diagnose --worker audit
# 输出：
# - 最近失败原因
# - 建议修复步骤
# - 相关日志片段
```

### 相关 ADR
- **ADR-049**: Self-Learning Memory（consolidate Worker）
- **ADR-038**: Sublinear Goal-Oriented Action Planning（predict Worker）

---

## 总结

`daemon-state.json` 是 Claude Flow V3 守护进程的核心状态文件，记录了 7 个 Worker 的执行统计和调度信息。当前状态显示：
- **健康 Worker**: map (100%)、consolidate (100%)
- **异常 Worker**: audit (0%)、optimize (0%)、testgaps (0%) —— 需要立即调查
- **未启用 Worker**: predict、document

建议优先处理 audit、optimize、testgaps Worker 的失败问题，检查 `logs/` 目录获取详细错误信息。同时，考虑实施健康评分和自动故障恢复机制，提高系统可靠性。
