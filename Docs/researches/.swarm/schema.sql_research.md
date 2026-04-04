# .swarm/schema.sql 深度研究文档

## 文件信息
- **路径**: `.swarm/schema.sql`
- **大小**: 9,218 bytes
- **类型**: SQLite 数据库 Schema 定义文件
- **所属系统**: Claude Flow V3 Memory Database
- **版本**: 3.0.0

---

## 场景与职责

### 核心定位
`schema.sql` 是 **Claude Flow V3** 的内存数据库核心 Schema 定义文件，用于构建 AgentDB (Agent Database) 的持久化存储层。它是 V3 内存统一化架构 (ADR-006, ADR-009) 的基础数据结构定义，支持以下核心场景：

1. **多智能体记忆持久化**: 为 swarm 中的多个 agent 提供共享记忆存储
2. **向量语义搜索**: 支持基于 HNSW 索引的 150x-12,500x 加速向量检索
3. **模式学习 (Pattern Learning)**: 存储和追踪学习到的任务模式
4. **轨迹追踪 (Trajectory Tracking)**: 记录 SONA (Self-Optimizing Neural Architecture) 学习轨迹
5. **迁移状态管理**: 支持从 V2 到 V3 的数据迁移和断点续传

### 架构上下文
```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Flow V3                           │
├─────────────────────────────────────────────────────────────┤
│  .swarm/schema.sql  ←──  本文件 (数据结构定义)                │
│       ↓                                                     │
│  .claude/memory.db  ←──  SQLite 运行时数据库                  │
│       ↓                                                     │
│  AgentDB Adapter  ←──  TypeScript/JavaScript API 层          │
│       ↓                                                     │
│  HNSW Indexer  ←──  向量索引加速层 (150x-12,500x)             │
│       ↓                                                     │
│  Swarm Agents  ←──  多智能体协调层                           │
└─────────────────────────────────────────────────────────────┘
```

---

## 功能点目的

### 1. 核心记忆表 (memory_entries)
**目的**: 存储智能体的主要记忆条目，支持语义、情景、程序、工作、模式五种记忆类型

**关键字段设计**:
- `id` + `namespace` + `key`: 复合唯一键，支持命名空间隔离
- `embedding` + `embedding_model` + `embedding_dimensions`: 向量嵌入存储
- `access_count` + `last_accessed_at`: 热/冷数据检测
- `expires_at`: TTL 支持，自动过期清理
- `status`: 支持 active/archived/deleted 状态流转

### 2. 模式学习表 (patterns)
**目的**: 实现 SONA 自学习系统的模式存储，支持置信度评分和时序衰减

**关键字段设计**:
- `pattern_type`: 8 种模式类型 (task-routing, error-recovery, optimization, learning, coordination, prediction, code-pattern, workflow)
- `confidence` + `success_count` + `failure_count`: 贝叶斯置信度计算
- `decay_rate` + `half_life_days`: 时序置信度衰减机制
- `version` + `parent_id`: 模式版本演进追踪

### 3. 模式历史表 (pattern_history)
**目的**: 模式演化的审计追踪，支持回滚和因果分析

### 4. 学习轨迹表 (trajectories + trajectory_steps)
**目的**: SONA 强化学习的轨迹记录，支持 Decision Transformer、Q-Learning 等 9 种算法

### 5. 迁移状态表 (migration_state)
**目的**: 大规模数据迁移的断点续传和错误恢复

### 6. 会话管理表 (sessions)
**目的**: 跨会话的上下文持久化

### 7. 向量索引元数据表 (vector_indexes)
**目的**: HNSW 索引配置和统计信息

### 8. 系统元数据表 (metadata)
**目的**: Schema 版本和特性开关管理

---

## 具体技术实现

### 关键流程

#### 1. 数据库初始化流程
```sql
-- WAL 模式配置 (写前日志，支持并发读写)
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA foreign_keys = ON;

-- 元数据初始化
INSERT OR REPLACE INTO metadata (key, value) VALUES
  ('schema_version', '3.0.0'),
  ('backend', 'hybrid'),
  ('hnsw_indexing', 'enabled'),
  ('pattern_learning', 'enabled');

-- 默认向量索引配置 (768 维，适配 sentence-transformers)
INSERT OR IGNORE INTO vector_indexes (id, name, dimensions) VALUES
  ('default', 'default', 768),
  ('patterns', 'patterns', 768);
```

#### 2. 记忆存储流程
```sql
-- 带冲突处理的插入
INSERT INTO memory_entries (id, key, namespace, content, type, embedding, ...)
VALUES (?, ?, ?, ?, ?, ?, ...)
ON CONFLICT(namespace, key) DO UPDATE SET
  content = excluded.content,
  embedding = excluded.embedding,
  updated_at = (strftime('%s', 'now') * 1000);
```

#### 3. 模式置信度更新流程
```sql
-- 成功时增加置信度
UPDATE patterns SET
  success_count = success_count + 1,
  confidence = (success_count + 1.0) / (success_count + failure_count + 2.0),
  last_success_at = (strftime('%s', 'now') * 1000),
  last_matched_at = (strftime('%s', 'now') * 1000)
WHERE id = ?;

-- 插入历史记录
INSERT INTO pattern_history (pattern_id, version, confidence, success_count, ...)
SELECT id, version, confidence, success_count, ... FROM patterns WHERE id = ?;
```

#### 4. 时序衰减计算
```sql
-- 基于半衰期的置信度衰减
UPDATE patterns SET
  confidence = confidence * POWER(0.5, 
    (strftime('%s', 'now') * 1000 - last_matched_at) / (half_life_days * 86400000.0)
  )
WHERE last_matched_at < (strftime('%s', 'now') * 1000 - half_life_days * 86400000);
```

### 数据结构详解

#### 时间戳统一格式
- 所有时间戳使用 **毫秒级 Unix 时间戳** (INTEGER)
- 默认值: `(strftime('%s', 'now') * 1000)`
- 时区: UTC

#### JSON 字段约定
- `embedding`: JSON 数组字符串 (如 `[0.1, 0.2, ...]`)
- `tags`: JSON 数组字符串 (如 `["auth", "api"]`)
- `metadata`: JSON 对象字符串 (如 `{"source": "github", "priority": 1}`)
- `context`: JSON 对象字符串 (轨迹上下文)
- `errors`: JSON 数组字符串 (迁移错误列表)

#### CHECK 约束枚举值
```sql
-- 记忆类型
CHECK(type IN ('semantic', 'episodic', 'procedural', 'working', 'pattern'))

-- 模式类型
CHECK(pattern_type IN (
  'task-routing', 'error-recovery', 'optimization', 'learning',
  'coordination', 'prediction', 'code-pattern', 'workflow'
))

-- 距离度量
CHECK(metric IN ('cosine', 'euclidean', 'dot'))

-- 量化类型
CHECK(quantization_type IN ('none', 'scalar', 'product'))
```

### 索引策略

| 索引名 | 字段 | 用途 |
|--------|------|------|
| `idx_memory_namespace` | namespace | 命名空间隔离查询 |
| `idx_memory_key` | key | 键查找加速 |
| `idx_memory_type` | type | 按类型过滤 |
| `idx_memory_status` | status | 状态过滤 (active/archived) |
| `idx_memory_created` | created_at | 时间范围查询 |
| `idx_memory_accessed` | last_accessed_at | LRU 淘汰策略 |
| `idx_memory_owner` | owner_id | 按所有者查询 |
| `idx_patterns_type` | pattern_type | 模式类型过滤 |
| `idx_patterns_confidence` | confidence DESC | 高置信度优先 |
| `idx_patterns_status` | status | 模式状态过滤 |
| `idx_patterns_last_matched` | last_matched_at | 活跃度排序 |
| `idx_pattern_history_pattern` | pattern_id | 模式历史关联 |
| `idx_steps_trajectory` | trajectory_id | 轨迹步骤关联 |

---

## 关键代码路径与文件引用

### 直接引用本 Schema 的代码

| 文件路径 | 引用方式 | 用途 |
|----------|----------|------|
| `.claude/memory.db` | 运行时实例化 | SQLite 数据库文件 (二进制) |
| `.claude-flow/config.yaml` | 配置引用 | 内存后端配置 |
| `.claude/skills/agentdb-memory-patterns/SKILL.md` | 文档引用 | AgentDB 内存模式文档 |
| `.claude/skills/v3-memory-unification/SKILL.md` | 文档引用 | V3 内存统一化技能 |
| `.claude/skills/agentdb-vector-search/SKILL.md` | 文档引用 | 向量搜索技能 |

### 相关配置

```yaml
# .claude-flow/config.yaml
memory:
  backend: hybrid
  enableHNSW: true
  persistPath: .claude-flow/data
  cacheSize: 100
  learningBridge:
    enabled: true
    sonaMode: balanced
    confidenceDecayRate: 0.005
    accessBoostAmount: 0.03
```

### 相关技能文档

| 技能 | 路径 | 关联点 |
|------|------|--------|
| AgentDB Memory Patterns | `.claude/skills/agentdb-memory-patterns/SKILL.md` | Session/Long-term/Pattern 内存模式 |
| V3 Memory Unification | `.claude/skills/v3-memory-unification/SKILL.md` | 6+ 内存系统统一 |
| AgentDB Vector Search | `.claude/skills/agentdb-vector-search/SKILL.md` | HNSW 向量搜索 |
| V3 Swarm Coordination | `.claude/skills/v3-swarm-coordination/SKILL.md` | 15-agent 协调 |

---

## 依赖与外部交互

### 上游依赖 (调用本 Schema)

1. **AgentDB CLI** (`npx agentdb@latest`)
   - `init` 命令: 使用本 Schema 初始化数据库
   - `migrate` 命令: 从 legacy ReasoningBank 迁移数据

2. **Claude Flow V3 Runtime**
   - 启动时读取 `.claude-flow/config.yaml`
   - 根据配置初始化 SQLite 连接

3. **MCP Server** (`npx agentdb@latest mcp`)
   - 为 Claude Code 提供 memory 工具
   - 工具: `agentdb_query`, `agentdb_store`, `agentdb_stats`

### 下游依赖 (本 Schema 调用)

1. **SQLite 3.x**
   - 要求: WAL 模式支持
   - 要求: FOREIGN KEYS 支持

2. **HNSW Index** (外部索引层)
   - Schema 中 `vector_indexes` 表存储配置
   - 实际索引由 AgentDB Adapter 在内存中维护

3. **Embedding Models**
   - 默认: 768 维 (sentence-transformers)
   - 可选: 1536 维 (OpenAI ada-002)
   - 可选: 384 维 (all-MiniLM-L6-v2)

### 数据流

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Claude Code    │────→│  MCP Server      │────→│  AgentDB CLI    │
│  (User Query)   │     │  (npx agentdb)   │     │  (SQL Execution)│
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                                                          ↓
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Swarm Agents   │←────│  AgentDB Adapter │←────│  SQLite Engine  │
│  (Context)      │     │  (TypeScript)    │     │  (memory.db)    │
└─────────────────┘     └──────────────────┘     └─────────────────┘
         ↑
         └──────────────────────────────────────────────────────────┐
                                                                    │
┌───────────────────────────────────────────────────────────────────┘
│
↓
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  HNSW Indexer   │←────│  Vector Search   │←────│  Embedding      │
│  (In-Memory)    │     │  (Similarity)    │     │  (Model)        │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 数据类型风险
- **风险**: `embedding` 字段使用 TEXT 存储 JSON 数组，非原生向量类型
- **影响**: 无法使用 SQLite 原生向量运算，依赖应用层解析
- **缓解**: AgentDB Adapter 层负责序列化/反序列化

#### 2. 并发访问风险
- **风险**: WAL 模式虽支持读写并发，但写入仍为串行
- **影响**: 高并发写入可能成为瓶颈
- **缓解**: 使用连接池和批量操作 (batch insert 500x 加速)

#### 3. Schema 版本兼容性
- **风险**: `metadata` 表硬编码 schema_version = '3.0.0'
- **影响**: 未来版本升级需要迁移脚本
- **缓解**: `migration_state` 表支持断点续传

#### 4. 向量维度硬编码
- **风险**: 默认向量索引使用 768 维
- **影响**: 使用其他维度模型时需要手动调整
- **缓解**: `vector_indexes` 表支持多索引配置

### 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| 单表容量 | SQLite 限制 (~140TB) | 实际受文件系统限制 |
| 向量维度 | 无硬性限制 | 但 HNSW 内存消耗随维度线性增长 |
| 索引数量 | 无硬性限制 | 但每个索引增加内存开销 |
| 并发连接 | SQLite 限制 | WAL 模式下建议 <10 并发写入 |
| JSON 字段大小 | 1GB (SQLite limit) | 超大 embedding 可能受限 |

### 改进建议

#### 1. 性能优化
```sql
-- 建议: 添加复合索引优化常见查询
CREATE INDEX IF NOT EXISTS idx_memory_ns_type_status 
ON memory_entries(namespace, type, status);

-- 建议: 为轨迹查询添加复合索引
CREATE INDEX IF NOT EXISTS idx_trajectory_status_verdict 
ON trajectories(status, verdict, started_at);
```

#### 2. 数据完整性
```sql
-- 建议: 添加外键级联删除
-- 当前: ON DELETE 默认行为 (RESTRICT)
-- 建议: 轨迹删除时级联删除步骤
FOREIGN KEY (trajectory_id) REFERENCES trajectories(id) ON DELETE CASCADE
```

#### 3. 监控增强
```sql
-- 建议: 添加统计视图
CREATE VIEW IF NOT EXISTS memory_stats AS
SELECT 
  namespace,
  type,
  status,
  COUNT(*) as count,
  AVG(access_count) as avg_access,
  MAX(updated_at) as last_updated
FROM memory_entries
GROUP BY namespace, type, status;
```

#### 4. 安全加固
```sql
-- 建议: 敏感字段加密 (metadata, content)
-- 当前: 明文存储
-- 建议: 应用层加密后存储
```

#### 5. 扩展性考虑
- **分片**: 当单库过大时，按 namespace 分片
- **归档**: 定期将 `status='archived'` 数据迁移到冷存储
- **压缩**: 对历史 `pattern_history` 进行压缩存储

### 相关 ADR

| ADR | 标题 | 关联点 |
|-----|------|--------|
| ADR-006 | Unified Memory Service | 本 Schema 是统一内存服务的存储层 |
| ADR-009 | Hybrid Memory Backend | hybrid backend 配置 |
| ADR-049 | Self-Learning Memory | learningBridge 配置 |

---

## 总结

`.swarm/schema.sql` 是 Claude Flow V3 内存系统的核心数据架构，通过精心设计的表结构和索引策略，实现了：

1. **多模态记忆存储**: 支持语义、情景、程序、工作、模式五种记忆类型
2. **自学习系统**: SONA 模式学习和轨迹追踪
3. **高性能向量搜索**: HNSW 索引支持 150x-12,500x 加速
4. **可扩展架构**: 支持迁移、版本演进、多租户 (namespace)

该 Schema 与 `.claude/memory.db` (运行时数据库)、`.swarm/state.json` (swarm 状态) 共同构成了 V3 的内存基础设施。
