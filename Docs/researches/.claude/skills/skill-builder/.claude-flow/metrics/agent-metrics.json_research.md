# agent-metrics.json 深度研究文档

## 文件基本信息

- **文件路径**: `.claude/skills/skill-builder/.claude-flow/metrics/agent-metrics.json`
- **文件大小**: 2 bytes
- **文件类型**: JSON 数据文件
- **所属系统**: Claude Flow V3 智能代理指标系统

---

## 场景与职责

### 使用场景

`agent-metrics.json` 是 Claude Flow V3 智能代理系统的**代理级指标存储文件**，位于特定 Skill（skill-builder）的 `.claude-flow/metrics/` 目录下。该文件用于：

1. **代理活动追踪**: 记录特定 Skill 在运行过程中代理（Agent）的创建、销毁、活动状态
2. **代理性能监控**: 追踪代理执行任务的性能指标
3. **代理资源管理**: 监控活跃代理数量，防止资源过度消耗
4. **跨会话状态保持**: 在会话之间保持代理状态的持久化

### 职责定位

在 Claude Flow V3 架构中，该文件属于**技能级（Skill-level）指标**，与全局 `.claude-flow/metrics/` 目录下的系统级指标形成层级关系：

```
.claude-flow/metrics/           # 系统级全局指标
├── codebase-map.json          # 代码库结构映射
├── consolidation.json         # 内存整合指标
├── learning.json              # 学习系统指标
├── swarm-activity.json        # 集群活动指标
└── ...

.claude/skills/[skill-name]/.claude-flow/metrics/  # 技能级指标
└── agent-metrics.json         # 本文件：技能代理指标
```

---

## 功能点目的

### 核心功能

| 功能点 | 目的 | 数据类型 |
|--------|------|----------|
| `totalAgents` | 追踪该 Skill 生命周期内创建的总代理数 | integer |
| `activeAgents` | 当前活跃的代理数量 | integer |
| `agentLifecycle` | 代理生命周期事件记录 | array/object |
| `agentTypes` | 按类型统计代理分布 | object |

### 与其他指标的协作

```
agent-metrics.json (本文件 - Skill级)
    ↓ 聚合
swarm-activity.json (系统级 - 全局集群活动)
    ↓ 关联
daemon-state.json (系统级 - 守护进程状态)
```

---

## 具体技术实现

### 数据结构

**当前状态（空对象）**:
```json
{}
```

**预期完整结构**（基于 Claude Flow V3 架构推断）:
```json
{
  "skillId": "skill-builder",
  "lastUpdated": 1760892801445,
  "agents": {
    "totalCreated": 0,
    "totalDestroyed": 0,
    "currentlyActive": 0,
    "byType": {
      "coder": 0,
      "reviewer": 0,
      "tester": 0,
      "researcher": 0
    }
  },
  "lifecycle": [
    {
      "agentId": "agent-xxx",
      "type": "coder",
      "spawnedAt": 1760892801445,
      "destroyedAt": null,
      "tasksCompleted": 0,
      "status": "active"
    }
  ],
  "performance": {
    "avgTaskDuration": 0,
    "successRate": 1.0,
    "totalTasks": 0
  }
}
```

### 关键流程

#### 1. 代理创建流程
```
用户触发 Skill
    ↓
Claude Flow 解析 Skill 需求
    ↓
根据需求计算所需代理类型/数量
    ↓
写入 agent-metrics.json (totalAgents++, activeAgents++)
    ↓
实际 spawn 代理进程
    ↓
更新 lifecycle 数组
```

#### 2. 代理销毁流程
```
任务完成 / 超时 / 错误
    ↓
标记代理状态为 "destroyed"
    ↓
更新 agent-metrics.json (activeAgents--)
    ↓
记录 destroyedAt 时间戳
    ↓
清理代理资源
```

#### 3. 指标聚合流程
```
Skill-level agent-metrics.json
    ↓ 定期聚合 (由 consolidate worker 执行)
Swarm-level swarm-activity.json
    ↓ 上报
global daemon-state.json
```

---

## 关键代码路径与文件引用

### 直接关联文件

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `.claude/skills/skill-builder/SKILL.md` | 父级定义 | 定义 Skill 的功能和代理需求 |
| `.claude-flow/metrics/swarm-activity.json` | 上游聚合目标 | 接收本文件的聚合数据 |
| `.claude-flow/daemon-state.json` | 系统状态 | 包含 worker 运行状态 |
| `.claude-flow/config.yaml` | 配置来源 | 定义代理数量限制等参数 |

### 引用路径

```
# 读取路径（推断）
.claude-flow/cli/src/metrics/skill-metrics.ts → agent-metrics.json
.claude-flow/cli/src/swarm/agent-manager.ts → agent-metrics.json

# 写入路径（推断）
.claude-flow/cli/src/hooks/agent-spawned.ts → agent-metrics.json
.claude-flow/cli/src/hooks/agent-destroyed.ts → agent-metrics.json
```

### 代码引用模式

基于 `hooks-automation/SKILL.md` 中的定义：

```typescript
// 代理生成钩子（agent-spawned）触发写入
npx claude-flow hook agent-spawned --agent-id <id> --type <type>

// 内部实现（推断）
function updateAgentMetrics(skillId: string, agentInfo: AgentInfo) {
  const metricsPath = `.claude/skills/${skillId}/.claude-flow/metrics/agent-metrics.json`;
  const metrics = readJson(metricsPath) || {};
  
  metrics.totalAgents = (metrics.totalAgents || 0) + 1;
  metrics.activeAgents = (metrics.activeAgents || 0) + 1;
  metrics.lastUpdated = Date.now();
  
  writeJson(metricsPath, metrics);
}
```

---

## 依赖与外部交互

### 系统依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| Claude Flow CLI | 运行时 | 提供 `hook` 命令和指标收集能力 |
| Skill 系统 | 父级 | 本文件属于 skill-builder Skill |
| Swarm 协调器 | 平级 | 代理实际由 swarm 系统管理 |
| Daemon 进程 | 后台 | 定期执行 consolidate worker 进行聚合 |

### 外部交互

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Flow V3 系统                       │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │   Skill      │───→│  Agent       │───→│  Metrics     │  │
│  │   System     │    │  Manager     │    │  Collector   │  │
│  └──────────────┘    └──────────────┘    └──────┬───────┘  │
│         │                                        │          │
│         ↓                                        ↓          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         agent-metrics.json (Skill-level)             │  │
│  │              本文件                                   │  │
│  └──────────────────────────┬───────────────────────────┘  │
│                             │                               │
│                             ↓                               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         swarm-activity.json (System-level)           │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 配置关联

`.claude-flow/config.yaml` 中的相关配置：
```yaml
swarm:
  maxAgents: 15          # 影响本文件的 activeAgents 上限
  autoScale: true        # 决定是否自动调整代理数量
  coordinationStrategy: consensus
```

---

## 风险、边界与改进建议

### 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 空文件状态 | 低 | 当前文件为 `{}`，表示 skill-builder 尚未生成任何代理指标 |
| 数据丢失风险 | 中 | JSON 文件无事务保护，写入中断可能导致损坏 |
| 并发写入冲突 | 中 | 多个代理同时更新可能产生竞态条件 |
| 无版本控制 | 低 | 文件格式变更时缺乏迁移机制 |

### 边界条件

1. **代理数量上限**: 受 `config.yaml` 中 `swarm.maxAgents` 限制（默认 15）
2. **文件大小限制**: 无明确限制，但 lifecycle 数组可能无限增长
3. **时间戳精度**: 使用 Unix 毫秒时间戳（1760892801445 格式）
4. **空值处理**: 当前为空对象，读取代码需处理默认值

### 改进建议

#### 1. 数据结构优化
```json
{
  "_schema": "agent-metrics/v1",
  "_lastUpdated": 1760892801445,
  "summary": {
    "totalAgents": 0,
    "activeAgents": 0,
    "peakConcurrent": 0
  },
  "lifecycle": [],
  "_rotation": {
    "maxEntries": 1000,
    "rotateAt": 900
  }
}
```

#### 2. 添加数据轮转机制
- 当 lifecycle 数组超过 1000 条时，自动归档旧数据
- 防止文件无限增长影响性能

#### 3. 并发安全改进
- 使用文件锁（flock）保护写入操作
- 或改用 SQLite/LMDB 等嵌入式数据库

#### 4. 监控增强
- 添加 `peakConcurrent` 字段记录峰值并发
- 添加 `errorCount` 追踪代理错误

#### 5. 与全局指标对齐
- 当前 `.claude-flow/metrics/swarm-activity.json` 中 `agent_count` 为 0
- 建议建立自动同步机制，确保 Skill 级与系统级数据一致

---

## 总结

`agent-metrics.json` 是 Claude Flow V3 中 **Skill 级别的代理指标存储文件**，当前处于**未使用状态**（空对象）。它设计用于追踪特定 Skill 的代理生命周期和性能指标，与系统级的 `swarm-activity.json` 形成层级指标体系。

该文件由 Claude Flow CLI 的 hooks 系统自动维护，通过 `agent-spawned`、`agent-destroyed` 等钩子触发更新。当前 skill-builder Skill 尚未生成任何代理活动，因此文件保持为空。

**关键观察**: 该文件的存在表明 Claude Flow V3 支持**细粒度的 Skill 级指标收集**，但实际数据收集可能依赖于具体的 Skill 使用模式和配置。
