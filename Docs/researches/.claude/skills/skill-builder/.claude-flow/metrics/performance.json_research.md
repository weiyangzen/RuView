# performance.json 深度研究文档

## 文件基本信息

- **文件路径**: `.claude/skills/skill-builder/.claude-flow/metrics/performance.json`
- **文件大小**: 1681 bytes
- **文件类型**: JSON 数据文件
- **所属系统**: Claude Flow V3 性能指标系统
- **会话ID**: `session-1760892801445`
- **生成时间**: 1760892801445 (Unix 毫秒时间戳)

---

## 场景与职责

### 使用场景

`performance.json` 是 Claude Flow V3 **Skill 级性能指标存储文件**，用于记录 skill-builder Skill 在特定会话中的详细性能数据。该文件是 **Self-Learning Memory (ADR-049)** 架构的核心组成部分，支持：

1. **操作性能监控**: 追踪 store/retrieve/query/list/delete/search/init 等操作的耗时和错误率
2. **内存系统性能**: 监控 ReasoningBank 和 Basic Memory 的操作统计
3. **存储健康度**: 记录数据库大小、条目数量、增长率等指标
4. **错误追踪**: 分类统计错误类型和操作失败情况
5. **神经网络学习**: 为 SONA (Self-Optimizing Neural Architecture) 提供训练数据

### 职责定位

在 Claude Flow V3 架构层级中：

```
┌─────────────────────────────────────────────────────────────┐
│                    性能指标层级架构                          │
├─────────────────────────────────────────────────────────────┤
│  Level 1: Global (.claude-flow/metrics/)                    │
│  ├── learning.json - 全局学习指标                            │
│  └── consolidation.json - 全局整合指标                       │
├─────────────────────────────────────────────────────────────┤
│  Level 2: Skill (.claude/skills/[name]/.claude-flow/)       │
│  ├── performance.json ← 本文件：Skill 级性能指标              │
│  ├── agent-metrics.json - Skill 代理指标                     │
│  └── task-metrics.json - Skill 任务指标                      │
├─────────────────────────────────────────────────────────────┤
│  Level 3: Session (.claude-flow/sessions/)                  │
│  └── [session-id]/metrics.json - 会话级详细指标              │
└─────────────────────────────────────────────────────────────┘
```

---

## 功能点目的

### 核心功能模块

| 模块 | 字段路径 | 目的 |
|------|----------|------|
| **会话元数据** | `startTime`, `sessionId`, `lastActivity` | 标识和追踪会话生命周期 |
| **任务统计** | `totalTasks`, `successfulTasks`, `failedTasks` | 宏观任务成功率监控 |
| **代理统计** | `totalAgents`, `activeAgents` | 资源使用追踪 |
| **内存模式** | `memoryMode` | 追踪 ReasoningBank vs Basic 模式选择 |
| **操作统计** | `operations.*` | 7 种核心操作的详细性能指标 |
| **性能指标** | `performance.*` | 聚合性能统计（平均/最小/最大耗时） |
| **存储统计** | `storage.*` | 数据库健康度和增长监控 |
| **错误追踪** | `errors.*` | 错误分类和最近错误记录 |
| **ReasoningBank** | `reasoningbank.*` | 语义搜索和缓存性能 |

### 与 ADR-049 Self-Learning Memory 的关联

```
┌────────────────────────────────────────────────────────────┐
│              ADR-049 Self-Learning Memory                   │
├────────────────────────────────────────────────────────────┤
│  LearningBridge ←── 使用 performance.json 数据              │
│  ├── confidenceDecayRate: 0.005                            │
│  ├── accessBoostAmount: 0.03                               │
│  └── consolidationThreshold: 10                            │
├────────────────────────────────────────────────────────────┤
│  performance.json 提供输入：                                │
│  ├── operations.*.totalDuration → 计算 avgOperationDuration │
│  ├── operations.*.errors → 错误模式识别                     │
│  └── reasoningbank.* → 语义搜索质量评估                      │
└────────────────────────────────────────────────────────────┘
```

---

## 具体技术实现

### 数据结构详解

```json
{
  // ===== 会话标识 =====
  "startTime": 1760892801445,           // 会话开始时间 (Unix ms)
  "sessionId": "session-1760892801445", // 唯一会话标识
  "lastActivity": 1760892801445,        // 最后活动时间
  "sessionDuration": 0,                 // 会话持续时间 (ms)
  
  // ===== 任务统计 =====
  "totalTasks": 1,                      // 总任务数
  "successfulTasks": 1,                 // 成功任务数
  "failedTasks": 0,                     // 失败任务数
  
  // ===== 代理统计 =====
  "totalAgents": 0,                     // 总代理数
  "activeAgents": 0,                    // 活跃代理数
  "neuralEvents": 0,                    // 神经网络事件数
  
  // ===== 内存模式追踪 (ADR-049) =====
  "memoryMode": {
    "reasoningbankOperations": 0,       // ReasoningBank 操作次数
    "basicOperations": 0,               // Basic Memory 操作次数
    "autoModeSelections": 0,            // 自动模式选择次数
    "modeOverrides": 0,                 // 手动模式覆盖次数
    "currentMode": "auto"               // 当前模式: auto|reasoningbank|basic
  },
  
  // ===== 操作级性能指标 =====
  "operations": {
    "store":    { "count": 0, "totalDuration": 0, "errors": 0 },
    "retrieve": { "count": 0, "totalDuration": 0, "errors": 0 },
    "query":    { "count": 0, "totalDuration": 0, "errors": 0 },
    "list":     { "count": 0, "totalDuration": 0, "errors": 0 },
    "delete":   { "count": 0, "totalDuration": 0, "errors": 0 },
    "search":   { "count": 0, "totalDuration": 0, "errors": 0 },
    "init":     { "count": 0, "totalDuration": 0, "errors": 0 }
  },
  
  // ===== 聚合性能指标 =====
  "performance": {
    "avgOperationDuration": 0,          // 平均操作耗时 (ms)
    "minOperationDuration": null,       // 最小操作耗时
    "maxOperationDuration": null,       // 最大操作耗时
    "slowOperations": 0,                // 慢操作计数 (>阈值)
    "fastOperations": 0,                // 快操作计数 (<阈值)
    "totalOperationTime": 0             // 总操作时间
  },
  
  // ===== 存储健康指标 =====
  "storage": {
    "totalEntries": 0,                  // 总条目数
    "reasoningbankEntries": 0,          // ReasoningBank 条目数
    "basicEntries": 0,                  // Basic Memory 条目数
    "databaseSize": 0,                  // 数据库大小 (bytes)
    "lastBackup": null,                 // 上次备份时间
    "growthRate": 0                     // 增长率 (entries/hour)
  },
  
  // ===== 错误追踪 =====
  "errors": {
    "total": 0,                         // 总错误数
    "byType": {},                       // 按类型分类
    "byOperation": {},                  // 按操作分类
    "recent": []                        // 最近错误记录
  },
  
  // ===== ReasoningBank 专项指标 =====
  "reasoningbank": {
    "semanticSearches": 0,              // 语义搜索次数
    "sqlFallbacks": 0,                  // SQL 回退次数
    "embeddingGenerated": 0,            // 生成嵌入向量数
    "consolidations": 0,                // 内存整合次数
    "avgQueryTime": 0,                  // 平均查询时间
    "cacheHits": 0,                     // 缓存命中
    "cacheMisses": 0                    // 缓存未命中
  }
}
```

### 关键流程

#### 1. 操作性能记录流程
```
用户执行内存操作 (store/retrieve/query/...)
    ↓
AgentDB 执行操作并返回结果
    ↓
Hooks 系统捕获 post-operation 事件
    ↓
计算 duration = Date.now() - startTime
    ↓
更新 performance.json:
    - operations[op].count++
    - operations[op].totalDuration += duration
    - operations[op].errors += (success ? 0 : 1)
    - performance.avgOperationDuration = totalDuration / totalCount
    ↓
触发 LearningBridge 更新 (如果启用)
```

#### 2. 内存模式自动选择流程
```
用户请求内存操作
    ↓
系统分析查询类型
    ↓
如果是语义查询 → 选择 ReasoningBank
    ↓
performance.json.memoryMode.reasoningbankOperations++
performance.json.memoryMode.autoModeSelections++
    ↓
如果是简单键值操作 → 选择 Basic Memory
    ↓
performance.json.memoryMode.basicOperations++
performance.json.memoryMode.autoModeSelections++
```

#### 3. 性能阈值监控流程
```
操作完成，duration 已计算
    ↓
与阈值比较 (假设阈值 = 100ms)
    ↓
if duration > 阈值:
    performance.slowOperations++
    可能触发警告/优化建议
else:
    performance.fastOperations++
    ↓
更新 min/max duration:
    performance.minOperationDuration = min(current, duration)
    performance.maxOperationDuration = max(current, duration)
```

---

## 关键代码路径与文件引用

### 直接关联文件

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `.claude/skills/skill-builder/SKILL.md` | 父级定义 | Skill 功能定义 |
| `.claude-flow/config.yaml` | 配置来源 | 内存模式、性能阈值配置 |
| `.claude-flow/metrics/learning.json` | 上游消费 | 使用本文件数据进行学习 |
| `.claude-flow/metrics/consolidation.json` | 关联指标 | 内存整合状态 |
| `task-metrics.json` | 同级关联 | 任务级指标互补 |

### 引用路径（推断）

```typescript
// 写入路径
.claude-flow/cli/src/memory/agentdb.ts 
  → 执行内存操作
  → 调用 metrics-collector.ts
  → 更新 performance.json

.claude-flow/cli/src/hooks/post-operation.ts
  → 捕获操作完成事件
  → 调用 updatePerformanceMetrics()
  → 更新 performance.json

// 读取路径
.claude-flow/cli/src/learning/learning-bridge.ts
  → 读取 performance.json
  → 计算性能趋势
  → 调整 confidence 值

.claude-flow/cli/src/daemon/workers/optimize.ts
  → 读取 performance.json
  → 识别性能瓶颈
  → 生成优化建议
```

### 关键代码模式

基于 `hooks-automation/SKILL.md` 中的 post-operation hooks：

```typescript
// post-operation hook 更新性能指标
interface PerformanceMetrics {
  operations: {
    [key: string]: {
      count: number;
      totalDuration: number;
      errors: number;
    }
  };
  performance: {
    avgOperationDuration: number;
    slowOperations: number;
    fastOperations: number;
  };
}

function recordOperation(
  skillId: string,
  operation: string,
  duration: number,
  success: boolean
) {
  const path = `.claude/skills/${skillId}/.claude-flow/metrics/performance.json`;
  const metrics = readJson(path);
  
  // 更新操作统计
  if (!metrics.operations[operation]) {
    metrics.operations[operation] = { count: 0, totalDuration: 0, errors: 0 };
  }
  metrics.operations[operation].count++;
  metrics.operations[operation].totalDuration += duration;
  if (!success) metrics.operations[operation].errors++;
  
  // 更新聚合性能
  const totalOps = Object.values(metrics.operations)
    .reduce((sum, op) => sum + op.count, 0);
  const totalDuration = Object.values(metrics.operations)
    .reduce((sum, op) => sum + op.totalDuration, 0);
  
  metrics.performance.avgOperationDuration = totalDuration / totalOps;
  
  // 快慢操作分类
  const threshold = 100; // ms
  if (duration > threshold) {
    metrics.performance.slowOperations++;
  } else {
    metrics.performance.fastOperations++;
  }
  
  writeJson(path, metrics);
}
```

---

## 依赖与外部交互

### 系统依赖

| 依赖项 | 类型 | 交互方式 |
|--------|------|----------|
| AgentDB | 数据源 | 内存操作事件 |
| LearningBridge | 数据消费 | 读取性能指标进行学习 |
| Hooks 系统 | 触发机制 | post-operation hooks |
| Optimize Worker | 数据消费 | 定期分析性能瓶颈 |
| SONA | 数据消费 | 神经网络训练数据 |

### 数据流图

```
┌─────────────────────────────────────────────────────────────────────┐
│                        性能指标数据流                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌──────────┐     ┌──────────┐     ┌──────────────────────────┐   │
│   │  User    │────→│ AgentDB  │────→│  Memory Operations       │   │
│   │ Request  │     │          │     │  (store/retrieve/...)    │   │
│   └──────────┘     └──────────┘     └───────────┬──────────────┘   │
│                                                  │                  │
│                                                  ↓                  │
│   ┌──────────────────────────────────────────────────────────┐     │
│   │              Hooks System (post-operation)                │     │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │     │
│   │  │ Record      │  │ Calculate   │  │ Update          │   │     │
│   │  │ Duration    │→ │ Avg/Min/Max │→ │ performance.json│   │     │
│   │  └─────────────┘  └─────────────┘  └─────────────────┘   │     │
│   └──────────────────────────┬───────────────────────────────┘     │
│                              │                                      │
│              ┌───────────────┼───────────────┐                     │
│              ↓               ↓               ↓                     │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│   │ Learning     │  │ Optimize     │  │ SONA         │             │
│   │ Bridge       │  │ Worker       │  │ Neural       │             │
│   │ (ADR-049)    │  │ (分析瓶颈)    │  │ Training     │             │
│   └──────────────┘  └──────────────┘  └──────────────┘             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 配置关联

`.claude-flow/config.yaml` 中的相关配置：

```yaml
memory:
  backend: hybrid
  enableHNSW: true                    # 影响 search 操作性能
  cacheSize: 100                      # 影响 cacheHits/cacheMisses
  
  learningBridge:
    enabled: true
    confidenceDecayRate: 0.005        # 影响 learning 数据
    accessBoostAmount: 0.03
    consolidationThreshold: 10
```

---

## 风险、边界与改进建议

### 当前状态分析

**观察到的数据特征**:
- `totalTasks: 1`, `successfulTasks: 1` - 刚完成初始化任务
- `sessionDuration: 0` - 会话刚开始或已重置
- 所有操作计数为 0 - 尚未执行任何内存操作
- `currentMode: "auto"` - 使用自动模式选择

### 风险点

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 数据原子性 | 中 | JSON 文件无法保证读写原子性 |
| 时间戳溢出 | 低 | Unix 毫秒时间戳在 2286 年前安全 |
| 空值处理 | 低 | `minOperationDuration: null` 需特殊处理 |
| 并发写入 | 中 | 多代理同时写入可能产生冲突 |
| 数据累积 | 低 | `recent` 错误数组可能无限增长 |

### 边界条件

1. **数值范围**: 所有计数器使用 JavaScript Number (IEEE 754)，理论上限 ~9e15
2. **文件大小**: 当前 1681 bytes，预计增长缓慢
3. **时间精度**: 毫秒级，适用于性能监控
4. **错误记录**: `recent` 数组建议限制为最近 100 条

### 改进建议

#### 1. 添加健康检查指标
```json
{
  "_health": {
    "lastUpdated": 1760892801445,
    "updateInterval": 60000,
    "staleThreshold": 300000
  },
  "alerts": [
    {
      "type": "slow_operation",
      "threshold": 100,
      "count": 0,
      "lastTriggered": null
    }
  ]
}
```

#### 2. 优化错误追踪
```json
{
  "errors": {
    "total": 0,
    "byType": {},
    "byOperation": {},
    "recent": [],
    "_maxRecent": 100,        // 添加限制
    "_autoPurge": true         // 自动清理旧记录
  }
}
```

#### 3. 添加趋势分析
```json
{
  "trends": {
    "hourly": {
      "operations": [],       // 最近 24 小时每小时操作数
      "avgDuration": []       // 最近 24 小时平均耗时
    },
    "daily": {
      "totalTasks": [],       // 最近 7 天任务数
      "successRate": []       // 最近 7 天成功率
    }
  }
}
```

#### 4. 与全局指标对齐
建议添加 `_syncedToGlobal` 字段，记录上次同步到全局 `learning.json` 的时间：
```json
{
  "_sync": {
    "lastSyncedToGlobal": 1760892801445,
    "syncInterval": 300000
  }
}
```

#### 5. 性能优化建议
基于当前数据（全为 0），建议：
- 延迟初始化：首次操作时再创建详细结构
- 批量更新：累积多个操作后一次性写入
- 内存缓存：热数据保持在内存，定期刷盘

---

## 总结

`performance.json` 是 Claude Flow V3 **ADR-049 Self-Learning Memory** 架构的核心指标文件，位于 skill-builder Skill 目录下。它采用**全维度性能监控**设计，覆盖操作级、聚合级、存储级、错误级四个层面的指标。

当前文件显示 skill-builder 处于**初始化完成但尚未执行内存操作**的状态（`totalTasks: 1`, 所有操作计数为 0）。文件结构完整，包含 87 行 JSON，定义了 7 种核心操作、9 个性能维度、以及 ReasoningBank 专项指标。

**关键洞察**: 该文件与 `config.yaml` 中的 `learningBridge` 配置紧密关联，是 SONA 神经网络学习的数据来源之一。其 `memoryMode` 字段直接反映 ADR-049 的自动模式选择策略。
