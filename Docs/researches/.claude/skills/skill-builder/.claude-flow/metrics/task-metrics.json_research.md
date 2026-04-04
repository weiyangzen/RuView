# task-metrics.json 深度研究文档

## 文件基本信息

- **文件路径**: `.claude/skills/skill-builder/.claude-flow/metrics/task-metrics.json`
- **文件大小**: 176 bytes
- **文件类型**: JSON 数组文件
- **所属系统**: Claude Flow V3 任务追踪系统
- **数据格式**: 任务执行记录数组

---

## 场景与职责

### 使用场景

`task-metrics.json` 是 Claude Flow V3 **Skill 级任务执行历史记录文件**，采用**追加式数组结构**，记录 skill-builder Skill 执行的每个任务的详细指标。该文件用于：

1. **任务执行审计**: 完整记录每个任务的执行历史，支持事后分析
2. **性能趋势分析**: 通过历史数据识别性能退化或改进
3. **成功率统计**: 计算任务成功率，评估 Skill 稳定性
4. **调试支持**: 提供任务执行时间线，辅助问题定位
5. **学习数据**: 为 LearningBridge 提供任务级训练数据

### 职责定位

在 Claude Flow V3 指标体系中，该文件与 `performance.json` 形成**互补关系**：

```
┌─────────────────────────────────────────────────────────────┐
│                    Skill 级指标对比                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  performance.json              task-metrics.json            │
│  ─────────────────             ────────────────             │
│  • 聚合统计指标                 • 单条任务记录               │
│  • 实时计算值                   • 历史追加数组               │
│  • 内存操作维度                 • 任务执行维度               │
│  • 计数器/平均值                • 原始事件记录               │
│                                                             │
│  示例数据:                     示例数据:                     │
│  {                             [                            │
│    "totalTasks": 1,              {                          │
│    "operations": {                 "id": "cmd-hooks-...",   │
│      "store": {                    "type": "hooks",         │
│        "count": 5,                 "success": true,         │
│        "avgDuration": 100          "duration": 77.5,        │
│      }                             "timestamp": ...         │
│    }                             }                          │
│  }                           ]                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 功能点目的

### 核心功能

| 字段 | 类型 | 目的 |
|------|------|------|
| `id` | string | 任务唯一标识，格式 `{type}-{timestamp}` |
| `type` | string | 任务类型分类 (hooks/command/agent/...) |
| `success` | boolean | 任务执行结果状态 |
| `duration` | number | 任务执行耗时（毫秒，浮点精度） |
| `timestamp` | number | 任务完成时间戳（Unix 毫秒） |
| `metadata` | object | 扩展元数据（当前为空） |

### 任务类型体系

基于 `hooks-automation/SKILL.md` 和 `CAPABILITIES.md`，`type` 字段可能的取值：

| 类型 | 来源 | 说明 |
|------|------|------|
| `hooks` | hooks-automation | Hook 执行（本文件实际值） |
| `command` | CLI 执行 | 命令执行任务 |
| `agent` | Swarm 系统 | 代理执行任务 |
| `memory` | AgentDB | 内存操作任务 |
| `swarm` | Swarm 协调 | 集群协调任务 |
| `neural` | SONA | 神经网络训练任务 |

### 与 performance.json 的协作

```
task-metrics.json (原始记录)
         ↓ 聚合计算
performance.json (统计指标)
         ↓ 趋势分析
learning.json (学习数据)
```

---

## 具体技术实现

### 数据结构

**当前数据**:
```json
[
  {
    "id": "cmd-hooks-1760892801573",
    "type": "hooks",
    "success": true,
    "duration": 77.53740999999997,
    "timestamp": 1760892801651,
    "metadata": {}
  }
]
```

**字段详解**:

| 字段 | 示例值 | 解析 |
|------|--------|------|
| `id` | `cmd-hooks-1760892801573` | `cmd-` 前缀 + 类型 + 时间戳 |
| `type` | `hooks` | 属于 hooks 系统执行的任务 |
| `success` | `true` | 任务成功完成 |
| `duration` | `77.53740999999997` | 约 77.5 毫秒，使用 `process.hrtime()` 或 `performance.now()` 测量 |
| `timestamp` | `1760892801651` | 比 id 中的时间戳晚 78ms，表示完成时间 |
| `metadata` | `{}` | 保留字段，当前未使用 |

### 时间线分析

```
1760892801573  ms  → 任务开始（id 中的时间戳）
       + 77.5 ms  → 任务执行耗时
1760892801651  ms  → 任务完成（timestamp）
       ≈ 78 ms 差异 → 包含记录写入开销
```

### 关键流程

#### 1. 任务记录流程
```
任务开始执行
    ↓
记录 startTime = Date.now()
    ↓
执行任务逻辑 (hooks/command/...)
    ↓
任务完成
    ↓
计算 duration = (Date.now() - startTime) 或高精度计时
    ↓
生成任务记录:
    {
      id: `cmd-${type}-${startTime}`,
      type: type,
      success: success,
      duration: duration,
      timestamp: Date.now(),
      metadata: {}
    }
    ↓
追加到 task-metrics.json 数组
    ↓
可选: 触发 performance.json 更新
```

#### 2. 与 performance.json 同步流程
```
新任务记录追加到 task-metrics.json
    ↓
触发聚合更新
    ↓
更新 performance.json:
    - totalTasks++
    - successfulTasks += (success ? 1 : 0)
    - sessionDuration = latestTimestamp - startTime
    - lastActivity = Date.now()
```

#### 3. 数据消费流程
```
LearningBridge 请求任务历史
    ↓
读取 task-metrics.json
    ↓
分析成功率趋势
    ↓
调整相关模式 confidence
    ↓
生成学习报告
```

---

## 关键代码路径与文件引用

### 直接关联文件

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `.claude/skills/skill-builder/SKILL.md` | 父级定义 | Skill 定义 |
| `performance.json` | 下游聚合 | 消费本文件数据进行统计 |
| `.claude-flow/metrics/learning.json` | 最终消费 | 学习任务模式 |
| `agent-metrics.json` | 同级关联 | 代理级指标 |

### 引用路径（推断）

```typescript
// 写入路径
.claude-flow/cli/src/hooks/executor.ts
  → 执行 hook 任务
  → 记录 startTime
  → 执行完成
  → 调用 recordTaskMetrics()
  → 追加到 task-metrics.json

.claude-flow/cli/src/commands/*.ts
  → 执行 CLI 命令
  → 包装为任务
  → 记录到 task-metrics.json

// 读取路径
.claude-flow/cli/src/learning/learning-bridge.ts
  → 分析任务历史
  → 读取 task-metrics.json
  → 计算成功率趋势

.claude-flow/cli/src/daemon/workers/consolidate.ts
  → 定期归档旧任务
  → 读取 task-metrics.json
  → 压缩/迁移历史数据
```

### 关键代码模式

```typescript
// 任务记录接口
interface TaskMetric {
  id: string;           // 格式: cmd-{type}-{startTime}
  type: string;         // 任务类型
  success: boolean;     // 执行结果
  duration: number;     // 耗时(ms)
  timestamp: number;    // 完成时间戳
  metadata: Record<string, unknown>; // 扩展数据
}

// 记录任务执行
async function recordTask(
  skillId: string,
  type: string,
  taskFn: () => Promise<void>
): Promise<void> {
  const startTime = Date.now();
  const id = `cmd-${type}-${startTime}`;
  
  try {
    await taskFn();
    
    // 成功记录
    const metric: TaskMetric = {
      id,
      type,
      success: true,
      duration: Date.now() - startTime,
      timestamp: Date.now(),
      metadata: {}
    };
    
    await appendTaskMetric(skillId, metric);
    
  } catch (error) {
    // 失败记录
    const metric: TaskMetric = {
      id,
      type,
      success: false,
      duration: Date.now() - startTime,
      timestamp: Date.now(),
      metadata: { error: error.message }
    };
    
    await appendTaskMetric(skillId, metric);
    throw error;
  }
}

// 追加到文件
async function appendTaskMetric(
  skillId: string,
  metric: TaskMetric
): Promise<void> {
  const path = `.claude/skills/${skillId}/.claude-flow/metrics/task-metrics.json`;
  
  // 读取现有数据
  const tasks: TaskMetric[] = await readJson(path) || [];
  
  // 追加新记录
  tasks.push(metric);
  
  // 写回文件
  await writeJson(path, tasks);
  
  // 同步更新 performance.json
  await updatePerformanceMetrics(skillId, metric);
}
```

---

## 依赖与外部交互

### 系统依赖

| 依赖项 | 类型 | 交互 |
|--------|------|------|
| Hooks 系统 | 主要数据源 | 记录 hook 执行任务 |
| CLI 命令系统 | 数据源 | 记录命令执行任务 |
| Performance 系统 | 数据消费 | 聚合统计数据 |
| LearningBridge | 数据消费 | 学习任务模式 |
| Consolidate Worker | 数据维护 | 归档旧数据 |

### 数据流图

```
┌─────────────────────────────────────────────────────────────────┐
│                      任务指标数据流                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐    │
│   │   Hooks     │    │   CLI       │    │   Swarm         │    │
│   │   System    │    │   Commands  │    │   Tasks         │    │
│   └──────┬──────┘    └──────┬──────┘    └────────┬────────┘    │
│          │                  │                    │             │
│          └──────────────────┼────────────────────┘             │
│                             ↓                                  │
│   ┌────────────────────────────────────────────────────────┐  │
│   │              Task Executor Wrapper                      │  │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │  │
│   │  │ Record   │→ │ Execute  │→ │ Record Result        │  │  │
│   │  │ Start    │  │ Task     │  │ (success/duration)   │  │  │
│   │  └──────────┘  └──────────┘  └──────────┬───────────┘  │  │
│   └─────────────────────────────────────────┼──────────────┘  │
│                                             ↓                  │
│   ┌────────────────────────────────────────────────────────┐  │
│   │              task-metrics.json (本文件)                 │  │
│   │  [                                         ]           │  │
│   │    { "id": "cmd-hooks-...", ... },  ← 追加新记录       │  │
│   │  ]                                         ]           │  │
│   └──────────────────────────┬─────────────────────────────┘  │
│                              │                                 │
│              ┌───────────────┼───────────────┐                │
│              ↓               ↓               ↓                │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│   │ Performance  │  │ Learning     │  │ Consolidate  │       │
│   │ Aggregator   │  │ Bridge       │  │ Worker       │       │
│   │ (统计更新)    │  │ (模式学习)    │  │ (归档旧数据)  │       │
│   └──────────────┘  └──────────────┘  └──────────────┘       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 风险、边界与改进建议

### 当前状态分析

**观察到的数据**:
- 仅 1 条记录，表示 skill-builder 刚完成初始化
- 任务类型为 `hooks`，与 `hooks-automation` Skill 相关
- 执行耗时 77.5ms，属于正常范围
- `metadata` 为空，未记录额外上下文

### 风险点

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 文件无限增长 | 高 | 数组结构会随时间无限增长 |
| 并发写入冲突 | 中 | 多任务同时完成可能丢失数据 |
| 无数据保留策略 | 中 | 缺乏自动清理/归档机制 |
| JSON 解析开销 | 低 | 大文件读取时解析成本高 |
| 时间精度 | 低 | `Date.now()` 精度约 1ms |

### 边界条件

1. **数组长度**: 无限制，可能达到数万条
2. **文件大小**: 当前 176 bytes，单条记录约 150-200 bytes
3. **时间精度**: 毫秒级，适合大多数场景
4. **并发**: 无锁机制，依赖单进程假设

### 改进建议

#### 1. 添加数据轮转机制
```json
{
  "_config": {
    "maxEntries": 1000,
    "archiveThreshold": 900,
    "archivePath": ".claude-flow/archives/task-metrics/"
  },
  "tasks": [
    // 当前活跃任务记录
  ]
}
```

#### 2. 增强元数据记录
```json
{
  "id": "cmd-hooks-1760892801573",
  "type": "hooks",
  "success": true,
  "duration": 77.53740999999997,
  "timestamp": 1760892801651,
  "metadata": {
    "hookType": "post-task",
    "agentId": "agent-xxx",
    "memoryOperations": 2,
    "filesModified": ["file1.js"]
  }
}
```

#### 3. 添加统计摘要
```json
{
  "_summary": {
    "totalTasks": 1,
    "successRate": 1.0,
    "avgDuration": 77.5,
    "lastUpdated": 1760892801651
  },
  "tasks": [...]
}
```

#### 4. 按类型分组
```json
{
  "byType": {
    "hooks": {
      "count": 1,
      "successRate": 1.0,
      "avgDuration": 77.5
    },
    "command": {
      "count": 0,
      "successRate": 0,
      "avgDuration": 0
    }
  },
  "tasks": [...]
}
```

#### 5. 并发安全改进
- 使用写时复制（Copy-on-Write）模式
- 或改用追加日志（Append-only log）格式
- 或引入文件锁机制

#### 6. 与 performance.json 合并考虑
当前两个文件存在数据冗余：
- `task-metrics.json` 中的 `success` 可推导 `performance.json` 的 `successfulTasks`
- 考虑将 `task-metrics.json` 作为 `performance.json` 的子字段

---

## 总结

`task-metrics.json` 是 Claude Flow V3 **任务级审计日志文件**，采用**追加式数组结构**记录 skill-builder Skill 的每个任务执行详情。与 `performance.json` 的聚合统计形成互补，提供原始事件数据支持。

当前文件显示 skill-builder 完成了 **1 个 hooks 类型任务**，耗时 77.5ms，成功执行。这是 Skill 初始化后的首个任务，可能来自 `hooks-automation` 系统的 `post-task` hook。

**关键洞察**: 该文件的设计体现了 Claude Flow V3 的**可观测性优先**理念，通过细粒度的任务追踪支持调试、学习和优化。但需要注意**文件无限增长**的风险，建议实施数据轮转策略。
