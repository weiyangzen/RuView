# swarm-hooks.sh 深度研究报告

## 文件信息
- **路径**: `.claude/helpers/swarm-hooks.sh`
- **大小**: 21,147 bytes
- **类型**: Bash 脚本
- **用途**: Claude Flow V3 Swarm 通信 Hooks 系统

---

## 场景与职责

### 核心场景
`swarm-hooks.sh` 是 Claude Flow V3 Swarm 集群的**高级通信协调层**，在以下场景发挥核心作用：

1. **Agent 间消息传递**: 支持一对一、一对多、广播消息
2. **模式共享**: Agent 学习到的策略模式广播给整个 Swarm
3. **分布式共识**: 多 Agent 投票决策机制
4. **任务交接**: Agent 间任务转移和上下文传递
5. **Hook 集成**: 与 Claude Code Hooks 系统深度集成

### 主要职责
- 管理 Agent 身份注册和心跳
- 提供消息发送/接收/广播 API
- 实现模式广播和导入机制
- 支持共识投票和解析
- 实现任务交接工作流
- 提供 Hook 集成接口 (pre-task/post-task)

---

## 功能点目的

### 1. Agent 身份管理 (register_agent)
**目的**: 维护 Swarm 中的 Agent 注册表
- Agent ID 生成: `agent_$(date +%s)_$(head -c 4 /dev/urandom | xxd -p)`
- Agent 名称: 从 `AGENTIC_FLOW_AGENT_NAME` 环境变量或默认 "claude-code"
- 注册表文件: `agents.json`
- 心跳更新: `lastSeen` 时间戳

### 2. 消息系统 (send_message/get_messages/broadcast_context)
**目的**: 实现 Agent 间可靠通信
- 消息格式: JSON 包含 id/from/to/type/content/priority/timestamp/read
- 消息类型: context、result、consensus、handoff
- 优先级: critical、high、normal、low
- 广播支持: `to: "*"` 表示所有 Agent
- 已读追踪: `read` 字段标记消息状态

### 3. 模式广播 (broadcast_pattern/get_pattern_broadcasts/import_pattern)
**目的**: 知识共享和集体学习
- 策略字符串存储
- 领域分类 (domain)
- 质量评分 (0.0-1.0)
- 确认追踪 (acknowledgments)
- 与 learning-hooks.sh 集成

### 4. 共识机制 (initiate_consensus/vote_consensus/resolve_consensus)
**目的**: 分布式决策制定
- 问题定义和选项设置
- 投票收集和验证
- 自动超时处理 (默认 30 秒)
- 结果统计和置信度计算
- 获胜选项确定

### 5. 任务交接 (initiate_handoff/accept_handoff/complete_handoff)
**目的**: 支持 Agent 间任务转移
- 交接文件包含: 描述、上下文、修改文件、决策、阻塞项、下一步
- 状态流转: pending → accepted → completed
- 上下文传递: filesModified、patternsUsed、decisions、blockers、nextSteps
- 通知机制: 自动发送 handoff 类型消息

### 6. 统计追踪 (init_stats/update_stat/get_stats)
**目的**: 监控 Swarm 活动指标
- 消息计数: sent/received
- 模式广播计数
- 共识: initiated/resolved
- 交接: initiated/completed

### 7. Hook 集成 (pre_task_swarm_context/post_task_swarm_update)
**目的**: 与 Claude Code Hooks 系统集成
- PreTask: 检查待处理交接、新消息、活跃共识
- PostTask: 广播任务完成通知
- 输出格式: JSON 符合 Claude Code Hook 规范

---

## 具体技术实现

### 关键数据结构

```bash
# 目录结构
.claude-flow/swarm/
├── messages/           # 消息存储
│   └── msg_${timestamp}_${random}.json
├── patterns/           # 模式广播
│   └── bc_${timestamp}_${random}.json
├── consensus/          # 共识记录
│   └── cons_${timestamp}_${random}.json
├── handoffs/           # 任务交接
│   └── ho_${timestamp}_${random}.json
├── agents.json         # Agent 注册表
└── stats.json          # 统计信息
```

### 消息格式

```json
// 普通消息
{
  "id": "msg_1649088000_a1b2",
  "from": "agent_1649088000_c3d4",
  "fromName": "claude-code",
  "to": "*",
  "type": "context",
  "content": "...",
  "priority": "normal",
  "timestamp": 1649088000,
  "read": false
}

// 模式广播
{
  "id": "bc_1649088000_a1b2",
  "sourceAgent": "agent_1649088000_c3d4",
  "sourceAgentName": "claude-code",
  "pattern": {
    "strategy": "optimization",
    "domain": "performance",
    "quality": 0.85
  },
  "broadcastTime": 1649088000,
  "acknowledgments": ["agent_xxx"]
}

// 共识记录
{
  "id": "cons_1649088000_a1b2",
  "initiator": "agent_1649088000_c3d4",
  "initiatorName": "claude-code",
  "question": "Which approach?",
  "options": ["A", "B", "C"],
  "votes": {
    "agent_001": "A",
    "agent_002": "B"
  },
  "deadline": 1649088030,
  "status": "pending"
}

// 任务交接
{
  "id": "ho_1649088000_a1b2",
  "fromAgent": "agent_1649088000_c3d4",
  "fromAgentName": "claude-code",
  "toAgent": "agent_xxx",
  "description": "Implement feature X",
  "context": {
    "filesModified": ["src/file.ts"],
    "patternsUsed": ["ddd"],
    "decisions": ["Use approach A"],
    "blockers": [],
    "nextSteps": ["Add tests"]
  },
  "status": "pending",
  "timestamp": 1649088000
}

// Agent 注册
{
  "agents": [
    {
      "id": "agent_1649088000_c3d4",
      "name": "claude-code",
      "status": "active",
      "lastSeen": 1649088000
    }
  ]
}

// 统计
{
  "messagesSent": 100,
  "messagesReceived": 95,
  "patternsBroadcast": 10,
  "consensusInitiated": 5,
  "consensusResolved": 4,
  "handoffsInitiated": 3,
  "handoffsCompleted": 2,
  "lastUpdated": "2026-04-05T05:43:32"
}
```

### 关键流程

#### 1. 消息发送流程
```bash
send_message() {
  # 1. 生成消息 ID: msg_$(date +%s)_$(head -c 4 /dev/urandom | xxd -p)
  # 2. 使用 jq -Rs 转义内容
  # 3. 写入 $MESSAGES_DIR/$msg_id.json
  # 4. 更新 messagesSent 统计
  # 5. 输出消息 ID，exit 0
}
```

#### 2. 消息接收流程
```bash
get_messages() {
  # 1. 注册/更新 Agent 心跳
  # 2. 遍历消息文件 (ls -t 按时间排序)
  # 3. 过滤: to == AGENT_ID || to == "*" || to == AGENT_NAME
  # 4. 可选按 type 过滤
  # 5. 使用 jq 合并到 messages 数组
  # 6. 标记已读: jq '.read = true'
  # 7. 更新 messagesReceived 统计
  # 8. 输出 JSON: {count, messages}
}
```

#### 3. 共识流程
```bash
initiate_consensus() {
  # 1. 生成共识 ID
  # 2. 解析逗号分隔的选项
  # 3. 计算 deadline: timestamp + timeout/1000
  # 4. 写入共识文件
  # 5. 发送共识请求消息
  # 6. 输出共识信息
}

vote_consensus() {
  # 1. 检查共识存在
  # 2. 检查状态为 pending
  # 3. 验证选项有效
  # 4. 记录投票: jq ".votes[\"$AGENT_ID\"] = \"$vote\""
  # 5. 输出结果
}

resolve_consensus() {
  # 1. 统计投票: group_by(.value), sort_by(-.count)
  # 2. 计算置信度: count / total * 100
  # 3. 更新状态为 resolved
  # 4. 记录结果
  # 5. 更新统计
}
```

#### 4. 任务交接流程
```bash
initiate_handoff() {
  # 1. 解析并验证 context_json
  # 2. 使用 jq 确保字段存在，提供默认值
  # 3. 创建交接文件
  # 4. 发送 handoff 通知消息
  # 5. 更新统计
}

accept_handoff() {
  # 1. 更新状态为 accepted
  # 2. 生成人类可读的上下文摘要
  # 3. 输出 Markdown 格式交接信息
}

complete_handoff() {
  # 1. 更新状态为 completed
  # 2. 记录结果
  # 3. 更新统计
}
```

#### 5. Hook 集成流程
```bash
pre_task_swarm_context() {
  # 1. 注册 Agent
  # 2. 获取待处理交接数量
  # 3. 获取新消息数量
  # 4. 获取活跃共识数量
  # 5. 如果有活动，输出 Claude Code Hook JSON 格式
}

post_task_swarm_update() {
  # 1. 如果成功，广播完成消息
  # 2. exit 0
}
```

---

## 关键代码路径与文件引用

### 操作文件路径
| 路径 | 用途 |
|-----|------|
| `.claude-flow/swarm/messages/` | 消息存储 |
| `.claude-flow/swarm/patterns/` | 模式广播存储 |
| `.claude-flow/swarm/consensus/` | 共识投票记录 |
| `.claude-flow/swarm/handoffs/` | 任务交接记录 |
| `.claude-flow/swarm/agents.json` | Agent 注册表 |
| `.claude-flow/swarm/stats.json` | 统计信息 |

### 外部脚本调用
| 脚本 | 用途 |
|-----|------|
| `learning-hooks.sh` | 模式存储和导入 |

### 命令行接口

```bash
# 消息
swarm-hooks.sh send <to> <content> [type] [priority]
swarm-hooks.sh messages [limit] [type]
swarm-hooks.sh broadcast <content>

# 模式
swarm-hooks.sh broadcast-pattern <strategy> [domain] [quality]
swarm-hooks.sh patterns [domain] [min-quality] [limit]
swarm-hooks.sh import-pattern <broadcast-id>

# 共识
swarm-hooks.sh consensus <question> <options> [timeout]
swarm-hooks.sh vote <consensus-id> <vote>
swarm-hooks.sh resolve-consensus <consensus-id>
swarm-hooks.sh consensus-status [consensus-id]

# 交接
swarm-hooks.sh handoff <to-agent> <description> [context-json]
swarm-hooks.sh accept-handoff <handoff-id>
swarm-hooks.sh complete-handoff <handoff-id> [result-json]
swarm-hooks.sh pending-handoffs

# 状态
swarm-hooks.sh agents
swarm-hooks.sh stats

# Hook 集成
swarm-hooks.sh pre-task <task>
swarm-hooks.sh post-task <task> [success]
```

---

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|-----|------|------|
| `bash` | 脚本执行 | 是 |
| `jq` | JSON 处理 | 是 |
| `date` | 时间戳 | 是 |
| `head/xxd` | 随机数生成 | 是 |
| `bc` | 浮点计算 | 否 |

### 环境变量
| 变量 | 用途 |
|-----|------|
| `AGENTIC_FLOW_AGENT_ID` | Agent 唯一标识 |
| `AGENTIC_FLOW_AGENT_NAME` | Agent 显示名称 |

### 被调用方
- Claude Code Hooks 系统
- 其他 Agent 脚本
- `swarm-comms.sh` (可能调用)

---

## 风险、边界与改进建议

### 潜在风险

1. **随机数生成依赖**
   - 使用 `/dev/urandom` + `xxd` 生成随机 ID
   - 在某些容器环境可能不可用
   - 建议: 添加回退到 `$RANDOM`

2. **JSON 注入风险**
   - `content` 使用 `jq -Rs` 转义，但需确保所有输入都经过处理
   - 建议: 添加输入验证

3. **文件句柄泄漏**
   - 大量消息文件可能导致目录遍历变慢
   - 建议: 添加归档/清理机制

4. **时钟依赖**
   - 依赖系统时钟生成 ID 和超时
   - 时钟跳变可能导致问题
   - 建议: 使用单调时钟或序列号

### 边界情况

1. **并发投票**: 多个 Agent 同时投票同一共识
2. **超时边缘**: 投票恰好在 deadline 时到达
3. **消息堆积**: 长期未读取消息导致性能下降

### 改进建议

1. **添加消息过期**: 自动清理 7 天前的消息
2. **实现压缩**: 归档旧消息到 gzip
3. **添加索引**: 使用 SQLite 加速查询
4. **支持加密**: 敏感消息内容加密存储
5. **添加审计日志**: 记录所有关键操作
6. **实现消息确认**: 添加 delivery receipt 机制
