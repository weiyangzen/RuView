# current.json 深度研究文档

## 文件基本信息

- **文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/.claude-flow/sessions/current.json`
- **文件大小**: 286 bytes
- **文件类型**: JSON 会话状态文件
- **所属系统**: Claude Flow V3 会话管理系统

---

## 1. 场景与职责

### 1.1 核心场景

`current.json` 是 Claude Flow V3 运行时系统的**当前活跃会话标识文件**，承担着以下核心场景：

1. **会话生命周期管理**: 标记当前正在进行的 Claude Code 交互会话
2. **状态持久化**: 在进程重启或中断后恢复会话上下文
3. **指标追踪**: 实时记录当前会话的编辑次数、命令执行次数、任务数和错误数
4. **跨调用状态保持**: 在多次 AI 助手调用之间维持一致的执行上下文

### 1.2 职责边界

- **不负责**存储历史会话数据（由 `session-{timestamp}.json` 归档文件承担）
- **不负责**存储用户级别的记忆数据（由 `.claude-flow/data/memory.json` 承担）
- **不负责**存储代码洞察数据（由 `.claude-flow/data/pending-insights.jsonl` 承担）

---

## 2. 功能点目的

### 2.1 会话标识与追踪

```json
{
  "id": "session-1773150558480",
  "startedAt": "2026-03-10T13:49:18.480Z",
  "cwd": "/Users/cohen/GitHub/ruvnet/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop"
}
```

- **id**: 使用 `session-${Date.now()}` 格式生成唯一标识符
- **startedAt**: ISO 8601 格式的时间戳，精确到毫秒
- **cwd**: 当前工作目录，用于验证会话执行环境的一致性

### 2.2 上下文存储

```json
"context": {}
```

- 提供可扩展的键值对存储空间
- 用于在会话期间传递临时状态数据
- 通过 `session.js` 的 `update(key, value)` 方法进行读写

### 2.3 实时指标收集

```json
"metrics": {
  "edits": 9,
  "commands": 0,
  "tasks": 0,
  "errors": 0
}
```

| 指标 | 类型 | 说明 |
|------|------|------|
| `edits` | integer | 文件编辑操作次数 |
| `commands` | integer | shell 命令执行次数 |
| `tasks` | integer | 子任务/子代理启动次数 |
| `errors` | integer | 错误发生次数 |

---

## 3. 具体技术实现

### 3.1 数据结构定义

```typescript
interface CurrentSession {
  id: string;              // 格式: session-{timestamp}
  startedAt: string;       // ISO 8601 datetime
  cwd: string;             // 绝对路径
  context: Record<string, any>;  // 可扩展上下文
  metrics: SessionMetrics; // 实时指标
}

interface SessionMetrics {
  edits: number;      // 文件修改计数
  commands: number;   // 命令执行计数
  tasks: number;      // 任务启动计数
  errors: number;     // 错误计数
}
```

### 3.2 关键流程

#### 3.2.1 会话启动流程 (session.js:start)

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

#### 3.2.2 会话恢复流程 (session.js:restore)

```javascript
const session = JSON.parse(fs.readFileSync(SESSION_FILE, 'utf-8'));
session.restoredAt = new Date().toISOString();
fs.writeFileSync(SESSION_FILE, JSON.stringify(session, null, 2));
```

#### 3.2.3 会话结束流程 (session.js:end)

```javascript
session.endedAt = new Date().toISOString();
session.duration = Date.now() - new Date(session.startedAt).getTime();
const archivePath = path.join(SESSION_DIR, `${session.id}.json`);
fs.writeFileSync(archivePath, JSON.stringify(session, null, 2));
fs.unlinkSync(SESSION_FILE);  // 删除 current.json
```

#### 3.2.4 指标更新流程 (session.js:metric)

```javascript
const session = JSON.parse(fs.readFileSync(SESSION_FILE, 'utf-8'));
if (session.metrics[name] !== undefined) {
  session.metrics[name]++;
  fs.writeFileSync(SESSION_FILE, JSON.stringify(session, null, 2));
}
```

### 3.3 文件协议

- **编码**: UTF-8
- **格式**: JSON with 2-space indentation
- **原子性**: 使用同步文件操作，无事务保护
- **并发**: 单进程访问假设，无文件锁机制

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 职责 |
|----------|------|
| `.claude/helpers/session.js` | 会话管理器 CLI 工具，提供 start/restore/end/status/update/metric/get 命令 |
| `.claude/helpers/memory.js` | 跨会话持久化存储，独立于 current.json |
| `.claude/helpers/statusline.js` | 读取会话统计信息用于状态栏展示 |

### 4.2 调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                      Claude Code CLI                        │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                 .claude/helpers/session.js                  │
│  ┌─────────┐ ┌──────────┐ ┌────────┐ ┌─────────┐ ┌────────┐ │
│  │  start  │ │ restore  │ │  end   │ │ status  │ │ metric │ │
│  └────┬────┘ └────┬─────┘ └───┬────┘ └────┬────┘ └────┬───┘ │
│       └────────────┴───────────┴───────────┴───────────┘     │
│                         │                                   │
│                         ▼                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  SESSION_FILE = .claude-flow/sessions/current.json  │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 4.3 会话文件转换流程

```
会话启动
    │
    ▼
┌─────────────┐
│ current.json │  ◄── 活跃会话期间
└──────┬──────┘
       │
       │ 会话结束
       ▼
┌─────────────────────────────┐
│ session-{timestamp}.json    │  ◄── 归档存储
└─────────────────────────────┘
```

---

## 5. 依赖与外部交互

### 5.1 系统依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| Node.js fs 模块 | 运行时 | 文件读写操作 |
| Node.js path 模块 | 运行时 | 路径拼接 |
| process.cwd() | 运行时 | 获取当前工作目录 |
| Date.now() | 运行时 | 生成时间戳 |

### 5.2 外部交互

#### 5.2.1 与 daemon-state.json 的关系

`daemon-state.json` 存储守护进程级别的配置和状态，与 `current.json` 形成互补：

- **current.json**: 用户会话级别状态（编辑次数、当前目录）
- **daemon-state.json**: 系统守护进程级别状态（worker 运行状态、调度配置）

#### 5.2.2 与 pending-insights.jsonl 的关系

`pending-insights.jsonl` 记录代码编辑事件，与 `current.json` 的 `metrics.edits` 存在逻辑关联：

```jsonl
// pending-insights.jsonl 中的记录
{"type":"edit","file":"unknown","timestamp":1773100520674,"sessionId":null}
```

注意：当前实现中 `sessionId` 字段为 null，存在改进空间。

### 5.3 目录结构依赖

```
.claude-flow/
├── sessions/
│   ├── current.json          # 当前会话（本文件）
│   └── session-*.json        # 历史会话归档
├── data/
│   ├── memory.json           # 跨会话记忆
│   └── pending-insights.jsonl # 代码洞察
└── daemon-state.json         # 守护进程状态
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数据丢失风险

| 风险场景 | 严重程度 | 说明 |
|----------|----------|------|
| 进程崩溃 | 中 | 未持久化的 metrics 可能丢失 |
| 并发写入 | 低 | 无文件锁，多进程同时写入可能损坏 JSON |
| 磁盘满 | 低 | 写入失败无错误处理 |

#### 6.1.2 数据不一致风险

- `pending-insights.jsonl` 中的 `sessionId` 为 null，无法关联到具体会话
- 手动删除 `current.json` 会导致会话状态丢失

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 文件不存在 | `session.js:restore()` 返回 null |
| JSON 损坏 | `JSON.parse` 抛出异常，需手动删除 |
| 目录不存在 | `start()` 自动创建 `sessions/` 目录 |
| 超长路径 | 受操作系统文件名长度限制 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **关联 sessionId 到 insights**
   ```javascript
   // pending-insights.jsonl 应包含 sessionId
   {"type":"edit","file":"unknown","timestamp":1773100520674,"sessionId":"session-1773150558480"}
   ```

2. **添加文件锁机制**
   ```javascript
   // 使用 proper-lockfile 等库防止并发写入
   const lockfile = require('proper-lockfile');
   ```

3. **添加写入错误处理**
   ```javascript
   try {
     fs.writeFileSync(SESSION_FILE, JSON.stringify(session, null, 2));
   } catch (err) {
     console.error('Failed to persist session:', err);
   }
   ```

#### 6.3.2 长期改进

1. **会话数据库存储**
   - 使用 SQLite 替代 JSON 文件，支持事务和查询
   - 参考 `.claude/helpers/metrics-db.mjs` 的实现

2. **会话同步机制**
   - 支持多设备会话同步
   - 与 `.claude-flow/config.yaml` 中的 `persistPath` 配置联动

3. **会话健康检查**
   - 定期验证 `cwd` 是否仍然有效
   - 检测僵尸会话（长时间无活动）

4. **增强上下文能力**
   - 支持存储更多运行时上下文（如 Git 分支、环境变量）
   - 与 `statusline.js` 的 `getUserInfo()` 功能集成

---

## 7. 相关文件索引

| 文件路径 | 关系类型 | 说明 |
|----------|----------|------|
| `.claude/helpers/session.js` | 核心实现 | 会话管理 CLI 工具 |
| `.claude/helpers/memory.js` | 功能互补 | 跨会话持久化存储 |
| `.claude/helpers/statusline.js` | 数据消费 | 读取会话统计 |
| `.claude-flow/sessions/session-*.json` | 数据下游 | 会话归档文件 |
| `.claude-flow/daemon-state.json` | 系统关联 | 守护进程状态 |
| `.claude-flow/data/pending-insights.jsonl` | 逻辑关联 | 代码编辑事件流 |
| `.claude-flow/config.yaml` | 配置关联 | 系统配置 |

---

*文档生成时间: 2026-04-05*
*研究范围: Claude Flow V3 会话管理系统*
