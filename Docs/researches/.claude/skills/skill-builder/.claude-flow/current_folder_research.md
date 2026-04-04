# 研究文档: `.claude/skills/skill-builder/.claude-flow`

**研究范围**: `.claude/skills/skill-builder/.claude-flow/` 目录及其关联实现  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-04  

---

## 1. 场景与职责

### 1.1 目录定位

`.claude/skills/skill-builder/.claude-flow/` 是 `skill-builder` Skill 的 **Claude Flow 运行时状态目录**，用于存储该 Skill 在 Claude Flow V3 框架下的执行指标、性能数据和任务追踪信息。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **运行时指标收集** | 记录 Skill 执行期间的性能指标（performance metrics） |
| **Agent 活动追踪** | 追踪参与 Skill 执行的 Agent 数量和状态 |
| **任务执行记录** | 记录任务（hooks/commands）的执行结果和耗时 |
| **内存模式监控** | 监控 ReasoningBank 内存系统的操作统计 |

### 1.3 与 Skill Builder 的关系

`skill-builder` 是一个用于创建 Claude Code Skills 的 Skill，其 `.claude-flow` 子目录承载了该 Skill 被调用时的运行时数据：

```
.claude/skills/skill-builder/
├── SKILL.md                    # Skill 定义与使用指南
└── .claude-flow/              # ← 运行时状态目录
    └── metrics/               # 指标数据存储
        ├── agent-metrics.json # Agent 活动指标
        ├── performance.json   # 性能与内存统计
        └── task-metrics.json  # 任务执行记录
```

---

## 2. 功能点目的

### 2.1 Agent 指标追踪 (`agent-metrics.json`)

**文件路径**: `.claude/skills/skill-builder/.claude-flow/metrics/agent-metrics.json`

**当前状态**: 空对象 `{}`（未初始化或尚未有 Agent 活动）

**设计目的**: 
- 追踪参与 Skill Builder 执行的 Agent 数量和类型
- 记录 Agent 的成功/失败统计
- 支持 Swarm 协调时的 Agent 分配决策

### 2.2 性能与内存监控 (`performance.json`)

**文件路径**: `.claude/skills/skill-builder/.claude-flow/metrics/performance.json`

**数据结构分析**:

```json
{
  "startTime": 1760892801445,           // 会话启动时间戳（毫秒）
  "sessionId": "session-1760892801445", // 会话唯一标识
  "lastActivity": 1760892801445,        // 最后活动时间
  "sessionDuration": 0,                 // 会话持续时间
  "totalTasks": 1,                      // 总任务数
  "successfulTasks": 1,                 // 成功任务数
  "failedTasks": 0,                     // 失败任务数
  "totalAgents": 0,                     // 总 Agent 数
  "activeAgents": 0,                    // 活跃 Agent 数
  "neuralEvents": 0,                    // 神经事件数
  "memoryMode": {                       // 内存模式配置
    "reasoningbankOperations": 0,       // ReasoningBank 操作次数
    "basicOperations": 0,               // 基础内存操作次数
    "autoModeSelections": 0,            // 自动模式选择次数
    "modeOverrides": 0,                 // 模式覆盖次数
    "currentMode": "auto"               // 当前模式：auto/basic/reasoningbank
  },
  "operations": {                       // 操作类型统计
    "store": { "count": 0, "totalDuration": 0, "errors": 0 },
    "retrieve": { "count": 0, "totalDuration": 0, "errors": 0 },
    "query": { "count": 0, "totalDuration": 0, "errors": 0 },
    "list": { "count": 0, "totalDuration": 0, "errors": 0 },
    "delete": { "count": 0, "totalDuration": 0, "errors": 0 },
    "search": { "count": 0, "totalDuration": 0, "errors": 0 },
    "init": { "count": 0, "totalDuration": 0, "errors": 0 }
  },
  "performance": {                      // 性能指标
    "avgOperationDuration": 0,          // 平均操作耗时
    "minOperationDuration": null,       // 最小操作耗时
    "maxOperationDuration": null,       // 最大操作耗时
    "slowOperations": 0,                // 慢操作计数
    "fastOperations": 0,                // 快操作计数
    "totalOperationTime": 0             // 总操作时间
  },
  "storage": {                          // 存储统计
    "totalEntries": 0,                  // 总条目数
    "reasoningbankEntries": 0,          // ReasoningBank 条目数
    "basicEntries": 0,                  // 基础内存条目数
    "databaseSize": 0,                  // 数据库大小（字节）
    "lastBackup": null,                 // 最后备份时间
    "growthRate": 0                     // 增长率
  },
  "errors": {                           // 错误统计
    "total": 0,                         // 总错误数
    "byType": {},                       // 按类型分类
    "byOperation": {},                  // 按操作分类
    "recent": []                        // 最近错误列表
  },
  "reasoningbank": {                    // ReasoningBank 专用指标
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

**关键功能点**:

| 功能模块 | 目的 |
|---------|------|
| `memoryMode` | 支持三种内存模式：auto（自动选择）、basic（基础 SQL）、reasoningbank（向量语义搜索） |
| `operations` | 追踪 7 种核心内存操作：store/retrieve/query/list/delete/search/init |
| `performance` | 计算操作耗时分布，识别性能瓶颈 |
| `reasoningbank` | 监控 HNSW 向量搜索效率，统计缓存命中率 |

### 2.3 任务执行记录 (`task-metrics.json`)

**文件路径**: `.claude/skills/skill-builder/.claude-flow/metrics/task-metrics.json`

**数据结构分析**:

```json
[
  {
    "id": "cmd-hooks-1760892801573",    // 任务唯一 ID
    "type": "hooks",                     // 任务类型：hooks/command/agent
    "success": true,                     // 执行结果
    "duration": 77.53740999999997,       // 执行耗时（毫秒）
    "timestamp": 1760892801651,          // 完成时间戳
    "metadata": {}                       // 扩展元数据
  }
]
```

**设计目的**:
- 记录每次 Skill 调用的执行轨迹
- 支持性能分析和优化决策
- 为学习系统提供训练数据

---
## 3. 具体技术实现

### 3.1 数据持久化机制

**存储策略**:
- 使用 **JSON 文件** 作为轻量级存储
- 位于 Skill 目录下的 `.claude-flow/metrics/` 子目录
- 与项目根目录的 `.claude-flow/` 形成层级结构

**层级关系**:
```
<project-root>/.claude-flow/                    # 项目级运行时状态
├── metrics/                                    # 项目级指标
├── security/                                   # 安全审计状态
└── daemon-state.json                           # 守护进程状态

<project-root>/.claude/skills/<skill-name>/.claude-flow/  # Skill 级运行时状态
└── metrics/                                    # Skill 级指标
    ├── agent-metrics.json
    ├── performance.json
    └── task-metrics.json
```

### 3.2 内存模式系统

**三种内存模式**（由 `performance.json` 中的 `memoryMode.currentMode` 控制）：

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| `auto` | 自动选择最优模式 | 默认模式，根据查询类型自动切换 |
| `basic` | 基础 SQL 查询 | 简单键值检索，无需语义理解 |
| `reasoningbank` | 向量语义搜索（HNSW） | 需要语义相似度匹配的场景 |

**模式切换逻辑**（基于 `.claude/helpers/learning-service.mjs` 推断）:
1. 分析查询复杂度
2. 检查缓存命中率
3. 根据历史性能数据选择最优模式

### 3.3 指标收集流程

**Hook 驱动的指标收集**:

```
Skill 调用
    ↓
[Pre-Task Hook]  ← 初始化 metrics，记录 startTime
    ↓
Skill 执行（Agent 活动、内存操作）
    ↓
[Post-Task Hook] ← 更新 performance.json，记录 duration/success
    ↓
Metrics 持久化到 .claude-flow/metrics/
```

**关键 Hook 类型**（参考 `hooks-automation` Skill）:
- `pre-task`: 初始化会话，生成 sessionId
- `post-task`: 分析性能，存储决策到内存
- `post-edit`: 格式化代码，训练神经模式

### 3.4 ReasoningBank 集成

**向量搜索统计**:
- `semanticSearches`: 语义搜索调用次数
- `sqlFallbacks`: 当向量搜索失败时回退到 SQL 的次数
- `embeddingGenerated`: 生成的文本嵌入向量数量
- `cacheHits/cacheMisses`: HNSW 索引缓存命中率

**性能优化指标**:
- 目标：150x-12,500x 搜索速度提升（ADR-006）
- 监控：avgQueryTime 应 < 100ms

---

## 4. 关键代码路径与文件引用

### 4.1 指标写入路径

**写入操作由以下组件触发**:

| 组件 | 文件路径 | 作用 |
|------|---------|------|
| Learning Service | `.claude/helpers/learning-service.mjs` | 管理模式学习和内存操作统计 |
| Learning Hooks | `.claude/helpers/learning-hooks.sh` | Shell 脚本封装，session start/end 时更新指标 |
| Metrics DB | `.claude/helpers/metrics-db.mjs` | SQLite 数据库，导出 JSON 到 `.claude-flow/metrics/` |
| Sync Script | `.claude/helpers/sync-v3-metrics.sh` | 同步 V3 实现状态到指标文件 |

### 4.2 核心数据结构定义

**Performance Metrics Schema**（来源：`metrics-db.mjs` 第 73-79 行）:
```javascript
CREATE TABLE IF NOT EXISTS performance_metrics (
  id INTEGER PRIMARY KEY,
  flash_attention_speedup TEXT DEFAULT '1.0x',
  memory_reduction TEXT DEFAULT '0%',
  search_improvement TEXT DEFAULT '1x',
  last_updated TEXT
);
```

**Task Metrics Schema**（来源：`task-metrics.json` 推断）:
```typescript
interface TaskMetric {
  id: string;           // 格式: {type}-{timestamp}
  type: 'hooks' | 'command' | 'agent' | 'swarm';
  success: boolean;
  duration: number;     // 毫秒
  timestamp: number;    // Unix 毫秒时间戳
  metadata: Record<string, unknown>;
}
```

### 4.3 指标导出流程

**从 SQLite 到 JSON 的导出逻辑**（`metrics-db.mjs` 第 414-466 行）:

```javascript
function exportToJSON() {
  const metrics = getMetricsJSON();
  const metricsDir = join(PROJECT_ROOT, '.claude-flow/metrics');
  
  // 导出到 v3-progress.json
  writeFileSync(join(metricsDir, 'v3-progress.json'), JSON.stringify({...}));
  
  // 导出到 security/audit-status.json
  writeFileSync(join(securityDir, 'audit-status.json'), JSON.stringify({...}));
  
  // 导出到 swarm-activity.json
  writeFileSync(join(metricsDir, 'swarm-activity.json'), JSON.stringify({...}));
}
```

---

## 5. 依赖与外部交互

### 5.1 上游依赖（调用方）

| 调用方 | 交互方式 | 说明 |
|--------|---------|------|
| `skill-builder/SKILL.md` | 被调用 | 当用户使用 Skill Builder 创建新 Skill 时触发 |
| `hooks-automation` Skill | Hook 触发 | 通过 pre-task/post-task hooks 更新指标 |
| `swarm-orchestration` Skill | Agent 协调 | Swarm Agent 活动时更新 agent-metrics |

### 5.2 下游依赖（被调用方）

| 被调用方 | 交互方式 | 说明 |
|----------|---------|------|
| `learning-service.mjs` | Node.js 调用 | 存储/检索模式，更新内存统计 |
| `metrics-db.mjs` | Node.js 调用 | SQLite 数据库操作，导出 JSON |
| `sync-v3-metrics.sh` | Shell 调用 | 同步 V3 实现进度到指标文件 |

### 5.3 同级关联

**其他 Skill 的 `.claude-flow` 目录**:
```
.claude/skills/
├── skill-builder/.claude-flow/metrics/     # ← 本研究目标
├── hooks-automation/.claude-flow/          # 可能有自己的指标
├── swarm-orchestration/.claude-flow/       # Swarm 协调指标
└── ...
```

**项目级 `.claude-flow` 聚合**:
- 项目根目录的 `.claude-flow/metrics/` 聚合所有 Skill 的指标
- `daemon-state.json` 包含全局 worker 状态
- `config.yaml` 定义全局内存和 Swarm 配置

### 5.4 配置依赖

**`.claude-flow/config.yaml` 关键配置**:
```yaml
memory:
  backend: hybrid              # 混合内存后端
  enableHNSW: true             # 启用 HNSW 索引
  persistPath: .claude-flow/data
  cacheSize: 100
  learningBridge:
    enabled: true              # 启用学习桥接
    sonaMode: balanced
    confidenceDecayRate: 0.005
    accessBoostAmount: 0.03
    consolidationThreshold: 10
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 说明 |
|------|---------|------|
| **数据孤岛** | 中 | Skill 级指标与项目级指标分离，难以全局分析 |
| **空数据** | 低 | `agent-metrics.json` 为空，可能未正确初始化 |
| **单点写入** | 中 | JSON 文件无并发控制，多进程写入可能损坏 |
| **无过期清理** | 低 | `task-metrics.json` 会无限增长，无自动清理机制 |

### 6.2 边界限制

**功能边界**:
- 仅追踪内存操作指标，不追踪 CPU/网络指标
- 仅记录任务级数据，不记录细粒度操作（如单次搜索）
- 不支持分布式指标聚合（单节点限制）

**技术边界**:
- JSON 文件存储，不适合高频写入（>100 ops/sec）
- 无实时流式指标输出
- 无指标告警机制

### 6.3 改进建议

#### 短期改进（维护性）

1. **添加初始化检查**
   ```javascript
   // 在 skill-builder 初始化时创建默认 metrics
   if (!existsSync('agent-metrics.json')) {
     writeFileSync('agent-metrics.json', JSON.stringify({
       initialized: Date.now(),
       agents: [],
       stats: { spawned: 0, completed: 0, failed: 0 }
     }));
   }
   ```

2. **实现文件锁机制**
   ```bash
   # 写入前获取锁
   flock .claude-flow/metrics/performance.json -c \
     'cat performance.json | jq ".totalTasks += 1" > performance.json.tmp && mv performance.json.tmp performance.json'
   ```

3. **添加指标过期策略**
   ```javascript
   // 自动清理 30 天前的任务记录
   const THIRTY_DAYS = 30 * 24 * 60 * 60 * 1000;
   taskMetrics = taskMetrics.filter(t => Date.now() - t.timestamp < THIRTY_DAYS);
   ```

#### 中期改进（功能性）

4. **统一指标聚合**
   - 在项目级 `metrics-db.mjs` 中添加 Skill 级指标聚合
   - 支持跨 Skill 的 Agent 活动追踪

5. **实时指标流**
   ```javascript
   // 使用 EventEmitter 推送指标更新
   metricsEmitter.on('operation', (op) => {
     ws.send(JSON.stringify({ type: 'metric', data: op }));
   });
   ```

6. **性能告警**
   ```yaml
   # 在 config.yaml 中添加告警阈值
   alerts:
     slowOperationThreshold: 1000  # ms
     errorRateThreshold: 0.05      # 5%
     cacheHitThreshold: 0.80       # 80%
   ```

#### 长期改进（架构性）

7. **迁移到 Metrics DB**
   - 将 JSON 文件迁移到 SQLite（`metrics.db`）
   - 使用 `metrics-db.mjs` 统一接口
   - 保留 JSON 导出用于向后兼容

8. **分布式指标收集**
   - 支持多节点 Swarm 的指标聚合
   - 使用 CRDT 处理并发更新

9. **智能分析**
   - 基于历史指标预测性能瓶颈
   - 自动优化内存模式选择策略

---

## 7. 附录

### 7.1 文件清单

| 文件 | 类型 | 大小 | 说明 |
|------|------|------|------|
| `metrics/agent-metrics.json` | JSON | 2 bytes | Agent 活动指标（空） |
| `metrics/performance.json` | JSON | 2,847 bytes | 性能与内存统计 |
| `metrics/task-metrics.json` | JSON | 189 bytes | 任务执行记录 |

### 7.2 相关 ADR

- **ADR-006**: Unified Memory Service（统一内存服务）
- **ADR-009**: Hybrid Memory Backend（混合内存后端）
- **ADR-049**: Self-Learning Memory（自学习内存）

### 7.3 调试命令

```bash
# 查看 Skill Builder 指标
cat .claude/skills/skill-builder/.claude-flow/metrics/performance.json | jq

# 同步所有指标
node .claude/helpers/metrics-db.mjs sync

# 查看学习统计
node .claude/helpers/learning-service.mjs stats

# 运行性能基准测试
./.claude/helpers/learning-hooks.sh benchmark
```

---

**文档结束**
