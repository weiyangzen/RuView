# 研究文档: rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/.claude-flow/sessions

## 1. 场景与职责

### 1.1 目录定位
该目录位于 RuView 项目的 Rust 端口子模块中，具体路径为 `wifi-densepose-desktop/ui/.claude-flow/sessions/`。这是一个 Tauri + React 桌面应用的 UI 子项目，使用 Vite 作为构建工具。

### 1.2 核心职责
`sessions` 目录是 Claude Flow V3 运行时系统的会话状态持久化存储区，承担以下核心职责：

1. **会话生命周期管理**: 跟踪当前活跃的 Claude Code 会话状态（启动时间、工作目录、上下文数据）
2. **会话指标收集**: 记录会话期间的编辑次数、命令执行数、任务数、错误数等关键指标
3. **会话状态持久化**: 在会话恢复时提供状态还原能力，支持跨会话的连续性
4. **会话归档**: 会话结束时将状态归档保存，用于历史分析和趋势追踪

### 1.3 与父级 .claude-flow 的关系
```
.claude-flow/
├── sessions/           # 本研究目标：会话状态存储
│   └── current.json    # 当前活跃会话状态
├── daemon-state.json   # 守护进程状态（worker 调度、配置）
└── data/
    └── pending-insights.jsonl  # 待处理的编辑/任务洞察
```

`sessions` 目录与 `.claude-flow` 其他组件形成完整的智能代理运行时生态系统：
- `daemon-state.json`: 管理后台 worker（map/audit/optimize/consolidate/testgaps）的调度状态
- `data/pending-insights.jsonl`: 记录编辑和任务事件，供 Intelligence Layer 分析

---

## 2. 功能点目的

### 2.1 current.json - 活跃会话状态文件

**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/.claude-flow/sessions/current.json`

**数据结构**:
```json
{
  "id": "session-1773103750755",           // 会话唯一标识（时间戳格式）
  "startedAt": "2026-03-10T00:49:10.755Z", // ISO 8601 格式的会话启动时间
  "cwd": "/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui",
  "context": {},                            // 会话上下文数据（键值对存储）
  "metrics": {
    "edits": 14,      // 文件编辑次数
    "commands": 0,    // Shell 命令执行次数
    "tasks": 0,       // 任务完成次数
    "errors": 0       // 错误发生次数
  }
}
```

**功能目的**:
1. **会话标识**: 使用 `session-${Date.now()}` 格式生成唯一会话ID，确保可追溯性
2. **工作目录追踪**: 记录会话启动时的工作目录，用于上下文恢复
3. **指标聚合**: 实时聚合编辑、命令、任务、错误四类核心指标
4. **上下文存储**: 支持通过 `update` 命令存储任意键值对数据

### 2.2 pending-insights.jsonl - 待处理洞察日志

**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/.claude-flow/data/pending-insights.jsonl`

**数据结构**（每行一个 JSON 对象）:
```json
{"type":"edit","file":"unknown","timestamp":1772835768740,"sessionId":null}
```

**功能目的**:
1. **事件溯源**: 以追加方式记录所有编辑事件，形成不可变事件流
2. **智能分析输入**: 为 Intelligence Layer (ADR-050) 提供原始数据，用于：
   - 识别高频编辑文件（3次以上编辑自动生成洞察）
   - 计算文件热度（PageRank 算法）
   - 构建知识图谱的时序边（temporal edges）
3. **会话解耦**: 通过 `sessionId` 字段支持跨会话的事件关联

---

## 3. 具体技术实现

### 3.1 会话管理实现

**核心实现文件**: `.claude/helpers/session.js` (Node.js 模块)

**关键流程**:

#### 3.1.1 会话启动 (start)
```javascript
const sessionId = `session-${Date.now()}`;
const session = {
  id: sessionId,
  startedAt: new Date().toISOString(),
  cwd: process.cwd(),
  context: {},
  metrics: { edits: 0, commands: 0, tasks: 0, errors: 0 },
};
fs.mkdirSync(SESSION_DIR, { recursive: true });
fs.writeFileSync(SESSION_FILE, JSON.stringify(session, null, 2));
```

#### 3.1.2 会话恢复 (restore)
```javascript
const session = JSON.parse(fs.readFileSync(SESSION_FILE, 'utf-8'));
session.restoredAt = new Date().toISOString();
fs.writeFileSync(SESSION_FILE, JSON.stringify(session, null, 2));
```

#### 3.1.3 会话结束 (end)
```javascript
session.endedAt = new Date().toISOString();
session.duration = Date.now() - new Date(session.startedAt).getTime();
const archivePath = path.join(SESSION_DIR, `${session.id}.json`);
fs.writeFileSync(archivePath, JSON.stringify(session, null, 2));
fs.unlinkSync(SESSION_FILE);  // 删除 current.json
```

#### 3.1.4 指标更新 (metric)
```javascript
const session = JSON.parse(fs.readFileSync(SESSION_FILE, 'utf-8'));
if (session.metrics[name] !== undefined) {
  session.metrics[name]++;
  fs.writeFileSync(SESSION_FILE, JSON.stringify(session, null, 2));
}
```

### 3.2 Hook 系统集成

**核心实现文件**: `.claude/helpers/hook-handler.cjs`

**集成点**:

| Hook 事件 | 调用命令 | 功能 |
|-----------|----------|------|
| SessionStart | `session-restore` | 恢复或启动新会话 |
| SessionEnd | `session-end` | 归档会话并清理 |
| PostEdit | `post-edit` | 增加 edits 计数，记录到 pending-insights |
| PreTask | `pre-task` | 增加 tasks 计数 |
| PostTask | `post-task` | 反馈任务完成状态 |

**post-edit Hook 实现**:
```javascript
'post-edit': () => {
  // 更新会话指标
  if (session && session.metric) {
    try { session.metric('edits'); } catch (e) { /* no active session */ }
  }
  // 记录到 Intelligence Layer
  if (intelligence && intelligence.recordEdit) {
    const file = process.env.TOOL_INPUT_file_path || args[0] || '';
    intelligence.recordEdit(file);
  }
}
```

### 3.3 Intelligence Layer 集成 (ADR-050)

**核心实现文件**: `.claude/helpers/intelligence.cjs`

**数据流**:
```
编辑操作 → hook-handler.cjs:post-edit → intelligence.recordEdit() 
  → pending-insights.jsonl (追加)
  → 会话结束时 consolidate() 处理
    → 高频文件检测 (>=3次编辑)
    → 生成洞察条目存入 auto-memory-store.json
    → 重建知识图谱边
    → 重新计算 PageRank
```

**关键算法**:

1. **PageRank 计算** (`computePageRank`):
   - 阻尼系数: 0.85
   - 最大迭代: 30 次
   - 收敛阈值: 1e-6
   - 处理悬挂节点（dangling nodes）的秩重分配

2. **相似度边构建** (`buildEdges`):
   - 时序边: 同一文件的连续编辑建立权重 0.5 的边
   - 相似边: Jaccard 相似度 > 0.3 的条目建立边，权重为相似度值

3. **置信度调整**:
   - 成功反馈: +0.05
   - 失败反馈: -0.02
   - 访问提升: +0.03
   - 未访问衰减: -0.005/天（24小时后开始）

### 3.4 守护进程状态管理

**文件**: `daemon-state.json` (与 sessions 目录同级)

**Worker 调度配置**:
```json
{
  "type": "audit",
  "intervalMs": 600000,    // 10分钟
  "offsetMs": 120000,      // 2分钟偏移
  "priority": "critical",
  "description": "Security analysis",
  "enabled": true
}
```

**Worker 类型**:
- `map`: 代码库映射 (15分钟间隔)
- `audit`: 安全审计 (10分钟间隔)
- `optimize`: 性能优化 (15分钟间隔)
- `consolidate`: 内存整合 (30分钟间隔)
- `testgaps`: 测试覆盖分析 (20分钟间隔)
- `predict`: 预测性预加载 (禁用)
- `document`: 自动文档 (禁用)

---

## 4. 关键代码路径与文件引用

### 4.1 会话管理相关

| 文件 | 路径 | 职责 |
|------|------|------|
| session.js | `.claude/helpers/session.js` | 会话生命周期管理 CLI 工具 |
| hook-handler.cjs | `.claude/helpers/hook-handler.cjs` | Hook 事件分发处理器 |
| current.json | `ui/.claude-flow/sessions/current.json` | 当前会话状态存储 |

### 4.2 智能分析相关

| 文件 | 路径 | 职责 |
|------|------|------|
| intelligence.cjs | `.claude/helpers/intelligence.cjs` | PageRank、知识图谱、置信度管理 |
| auto-memory-hook.mjs | `.claude/helpers/auto-memory-hook.mjs` | 自动内存桥接（导入/同步） |
| pending-insights.jsonl | `ui/.claude-flow/data/pending-insights.jsonl` | 原始事件日志 |

### 4.3 监控与指标相关

| 文件 | 路径 | 职责 |
|------|------|------|
| daemon-manager.sh | `.claude/helpers/daemon-manager.sh` | 守护进程生命周期管理 |
| swarm-monitor.sh | `.claude/helpers/swarm-monitor.sh` | Swarm 活动监控 |
| metrics-db.mjs | `.claude/helpers/metrics-db.mjs` | SQLite 指标数据库管理 |
| daemon-state.json | `ui/.claude-flow/daemon-state.json` | Worker 调度状态 |

### 4.4 配置相关

| 文件 | 路径 | 职责 |
|------|------|------|
| config.yaml | `.claude-flow/config.yaml` | 全局运行时配置 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
sessions/current.json
    ↑ 读取/写入
    ↓
session.js (CLI 工具)
    ↑ 被调用
    ↓
hook-handler.cjs (Hook 处理器)
    ↑ 分发事件
    ↓
Claude Code 核心 (SessionStart/SessionEnd/PostEdit hooks)
```

### 5.2 外部交互

| 交互方 | 交互方式 | 数据流向 |
|--------|----------|----------|
| Claude Code | settings.json hooks | 接收 SessionStart/SessionEnd/PostEdit 事件 |
| Intelligence Layer | 文件系统 (pending-insights.jsonl) | 输出编辑事件 |
| Memory Graph | 文件系统 (graph-state.json) | 输出知识图谱状态 |
| Auto Memory Bridge | 文件系统 (auto-memory-store.json) | 双向同步 |

### 5.3 运行时依赖

- **Node.js**: session.js、hook-handler.cjs、intelligence.cjs 等模块的运行时
- **Bash**: daemon-manager.sh、swarm-monitor.sh 等脚本的执行环境
- **SQLite** (sql.js): metrics-db.mjs 的数据存储后端

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 数据一致性风险
- **问题**: `current.json` 文件在并发写入场景下可能出现竞态条件
- **场景**: 多个 Claude Code 实例同时操作同一会话文件
- **影响**: 指标数据丢失或损坏

#### 6.1.2 存储膨胀风险
- **问题**: `pending-insights.jsonl` 只追加不清理，长期运行可能无限增长
- **当前**: 28 条记录（约 1.5KB）
- **估算**: 1000 次编辑 ≈ 50KB，10000 次 ≈ 500KB

#### 6.1.3 会话泄漏风险
- **问题**: 异常退出时 `session-end` Hook 可能未执行，导致 `current.json` 残留
- **影响**: 下次启动时可能误恢复过期会话

#### 6.1.4 跨平台兼容性
- **问题**: `session.js` 使用 `Date.now()` 生成 ID，在分布式场景可能冲突
- **影响**: 极低概率的会话 ID 碰撞

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|----------|----------|----------|
| 磁盘空间不足 | 写入失败，静默忽略 | 会话状态丢失 |
| 文件权限错误 | 写入失败，静默忽略 | 指标无法更新 |
| 非常大的 context 对象 | 无大小限制 | 内存/磁盘压力 |
| 会话持续时间 > 24小时 | 无特殊处理 | 指标可能溢出 |

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **文件写入原子化**
   ```javascript
   // 建议实现
   const tempPath = SESSION_FILE + '.tmp';
   fs.writeFileSync(tempPath, JSON.stringify(session, null, 2));
   fs.renameSync(tempPath, SESSION_FILE);  // 原子替换
   ```

2. **pending-insights 轮转**
   ```javascript
   // 在 consolidate() 中清理已处理的洞察
   fs.writeFileSync(PENDING_PATH, '', 'utf-8');  // 已存在
   // 建议: 保留最近 N 条作为备份
   ```

3. **会话超时检测**
   ```javascript
   // 在 restore 时检查会话年龄
   const age = Date.now() - new Date(session.startedAt).getTime();
   if (age > 24 * 60 * 60 * 1000) {
     // 归档旧会话，启动新会话
   }
   ```

#### 6.3.2 中期改进（中优先级）

1. **会话数据压缩归档**
   - 对历史会话使用 gzip 压缩存储
   - 预期节省 70-80% 存储空间

2. **指标聚合视图**
   - 在 sessions 目录添加 `aggregated-metrics.json`
   - 按日/周/月聚合编辑、任务等指标

3. **会话健康检查**
   ```bash
   # 建议添加 CLI 命令
   node session.js health
   # 输出: 会话完整性、指标合理性、上下文大小等
   ```

#### 6.3.3 长期改进（低优先级）

1. **多会话支持**
   - 支持多个并发会话（如多窗口场景）
   - 会话间隔离与上下文共享机制

2. **会话同步**
   - 跨设备会话状态同步
   - 基于 CRDT 的冲突解决

3. **智能会话分割**
   - 基于空闲时间自动分割长会话
   - 基于任务类型自动分组

### 6.4 监控建议

建议为 sessions 目录添加以下监控指标：

```yaml
metrics:
  - name: session_duration_minutes
    type: gauge
    description: 当前会话持续时间
  
  - name: session_edits_rate
    type: rate
    description: 每分钟编辑次数
  
  - name: pending_insights_size_bytes
    type: gauge
    description: pending-insights.jsonl 文件大小
  
  - name: session_context_keys_count
    type: gauge
    description: 会话上下文键数量
```

---

## 附录：相关文件内容快照

### A.1 current.json (2026-03-10)
```json
{
  "id": "session-1773103750755",
  "startedAt": "2026-03-10T00:49:10.755Z",
  "cwd": "/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui",
  "context": {},
  "metrics": {
    "edits": 14,
    "commands": 0,
    "tasks": 0,
    "errors": 0
  }
}
```

### A.2 pending-insights.jsonl 样本
```jsonl
{"type":"edit","file":"unknown","timestamp":1772835768740,"sessionId":null}
{"type":"edit","file":"unknown","timestamp":1772835786050,"sessionId":null}
...
{"type":"edit","file":"unknown","timestamp":1773150688912,"sessionId":null}
```

### A.3 daemon-state.json Worker 状态
```json
{
  "map": {
    "runCount": 0,
    "successCount": 0,
    "failureCount": 0,
    "averageDurationMs": 0,
    "isRunning": false,
    "nextRun": "2026-03-10T00:49:11.921Z"
  },
  ...
}
```

---

*文档生成时间: 2026-04-05*
*研究范围: 代码、配置、脚本实现*
*排除范围: README、docs、Docs 目录下的文档文件*
