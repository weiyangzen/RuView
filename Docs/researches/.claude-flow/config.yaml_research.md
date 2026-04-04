# config.yaml 研究文档

## 文件信息
- **路径**: `.claude-flow/config.yaml`
- **大小**: 786 bytes
- **格式**: YAML 1.2
- **所属系统**: Claude Flow V3 运行时配置
- **生成时间**: 2026-02-28T16:04:10.837Z

---

## 场景与职责

### 使用场景
`config.yaml` 是 Claude Flow V3 的**核心运行时配置文件**，定义了多智能体协调系统的所有关键参数。该文件在系统初始化时生成，被 CLI 工具、守护进程、MCP Server 和各类 worker 读取，用于控制 Swarm 编排、内存管理、神经网络学习、Hooks 系统和 MCP 服务等子系统的行为。

### 核心职责
1. **Swarm 拓扑配置**: 定义多智能体系统的组织结构和协调策略
2. **内存系统配置**: 控制 AgentDB 内存后端、HNSW 索引、学习桥接和知识图谱
3. **神经网络配置**: 启用/禁用 SONA 自优化神经架构
4. **Hooks 系统配置**: 控制自学习钩子的自动执行
5. **MCP 服务配置**: 配置 Model Context Protocol 服务器参数

---

## 功能点目的

### 1. Swarm 配置 (`swarm`)

| 参数 | 值 | 说明 |
|------|-----|------|
| `topology` | `hierarchical-mesh` | 混合拓扑：Queen 控制 + 网状对等网络 |
| `maxAgents` | 15 | 最大智能体数量，与 `CLAUDE.md` 中配置一致 |
| `autoScale` | true | 根据负载自动扩展/收缩智能体 |
| `coordinationStrategy` | `consensus` | 使用共识机制进行协调 |

**设计意图**: hierarchical-mesh 拓扑结合了层次结构的抗漂移能力和网状网络的分布式优势，适合 10+ 智能体的复杂任务。

### 2. 内存配置 (`memory`)

#### 2.1 基础配置
| 参数 | 值 | 说明 |
|------|-----|------|
| `backend` | `hybrid` | 混合后端：内存 + 磁盘持久化 |
| `enableHNSW` | true | 启用 HNSW 近似最近邻搜索（150x-12,500x 加速） |
| `persistPath` | `.claude-flow/data` | 持久化数据存储路径 |
| `cacheSize` | 100 | 内存缓存条目数 |

#### 2.2 LearningBridge (ADR-049)
自学习记忆桥接配置，连接洞察与 SONA/ReasoningBank 神经管道：

| 参数 | 值 | 说明 |
|------|-----|------|
| `enabled` | true | 启用学习桥接 |
| `sonaMode` | `balanced` | SONA 模式：平衡学习与性能 |
| `confidenceDecayRate` | 0.005 | 置信度每小时衰减率（0.5%） |
| `accessBoostAmount` | 0.03 | 每次访问置信度提升量（3%） |
| `consolidationThreshold` | 10 | 触发整合的访问次数阈值 |

**置信度演化公式**: 
```
confidence_new = confidence_old + 0.03 (访问时)
confidence_new = confidence_old * (1 - 0.005) (每小时衰减)
```

#### 2.3 MemoryGraph
知识图谱配置，用于构建记忆关联网络：

| 参数 | 值 | 说明 |
|------|-----|------|
| `enabled` | true | 启用知识图谱 |
| `pageRankDamping` | 0.85 | PageRank 阻尼因子（标准值） |
| `maxNodes` | 5000 | 图谱最大节点数 |
| `similarityThreshold` | 0.8 | 节点相似度阈值（余弦相似度） |

#### 2.4 AgentScopes
智能体内存作用域配置：

| 参数 | 值 | 说明 |
|------|-----|------|
| `enabled` | true | 启用作用域隔离 |
| `defaultScope` | `project` | 默认作用域：项目级 |

**作用域层级**:
- `project`: `<gitRoot>/.claude/agent-memory/<agent>/`
- `local`: `<gitRoot>/.claude/agent-memory-local/<agent>/`
- `user`: `~/.claude/agent-memory/<agent>/`

### 3. 神经网络配置 (`neural`)

| 参数 | 值 | 说明 |
|------|-----|------|
| `enabled` | true | 启用 SONA 神经网络 |
| `modelPath` | `.claude-flow/neural` | 模型存储路径 |

**SONA (Self-Optimizing Neural Architecture)**: 自适应学习架构，目标适应时间 <0.05ms。

### 4. Hooks 配置 (`hooks`)

| 参数 | 值 | 说明 |
|------|-----|------|
| `enabled` | true | 启用 Hooks 系统 |
| `autoExecute` | true | 自动执行匹配的 Hooks |

**Hooks 系统**: 27 个可用 Hooks + 12 个后台 Worker，支持自学习和工作流自动化。

### 5. MCP 配置 (`mcp`)

| 参数 | 值 | 说明 |
|------|-----|------|
| `autoStart` | false | 不自动启动 MCP 服务器 |
| `port` | 3000 | MCP 服务器监听端口 |

---

## 具体技术实现

### 配置加载流程

```
1. CLI 工具启动
   ↓
2. 读取 .claude-flow/config.yaml
   ↓
3. 验证配置模式（Schema Validation）
   ↓
4. 合并环境变量覆盖（CLAUDE_FLOW_*）
   ↓
5. 初始化各子系统
   ├── Swarm Orchestrator
   ├── Memory Service (AgentDB)
   ├── Neural Engine (SONA)
   ├── Hooks Manager
   └── MCP Server (如启用)
```

### 环境变量覆盖
通过 `.mcp.json` 定义的环境变量可覆盖 YAML 配置：

| 环境变量 | 覆盖配置 | 当前值 |
|----------|----------|--------|
| `CLAUDE_FLOW_MODE` | version | v3 |
| `CLAUDE_FLOW_HOOKS_ENABLED` | hooks.enabled | true |
| `CLAUDE_FLOW_TOPOLOGY` | swarm.topology | hierarchical-mesh |
| `CLAUDE_FLOW_MAX_AGENTS` | swarm.maxAgents | 15 |
| `CLAUDE_FLOW_MEMORY_BACKEND` | memory.backend | hybrid |

### 配置验证规则

```yaml
# 伪代码：配置验证逻辑
validate:
  swarm:
    topology: enum[hierarchical, mesh, hierarchical-mesh, ring, star, adaptive]
    maxAgents: integer[1, 100]
    autoScale: boolean
    coordinationStrategy: enum[consensus, balanced, specialized]
  
  memory:
    backend: enum[memory, disk, hybrid]
    enableHNSW: boolean
    persistPath: string[required]
    cacheSize: integer[10, 10000]
    
  learningBridge:
    confidenceDecayRate: float[0, 1]
    accessBoostAmount: float[0, 1]
    consolidationThreshold: integer[1, 1000]
```

---

## 关键代码路径与文件引用

### 读取方

| 组件 | 用途 |
|------|------|
| Claude Flow CLI | 初始化子系统参数 |
| Daemon | Worker 调度配置 |
| MCP Server | 服务启动参数 |
| Swarm Orchestrator | 拓扑和协调策略 |
| Memory Service | 后端和索引配置 |

### 相关文件

```
.claude-flow/
├── config.yaml              # 本文件：运行时配置
├── .mcp.json               # MCP 配置（环境变量定义）
├── CAPABILITIES.md         # 能力文档（引用此配置）
├── daemon-state.json       # Worker 状态（依赖此配置）
└── metrics/                # 指标数据（受此配置影响）
    ├── learning.json
    ├── consolidation.json
    └── swarm-activity.json
```

### 配置生成
文件由 `npx @claude-flow/cli@latest init --wizard` 命令生成，基于用户选择和项目类型自动填充默认值。

---

## 依赖与外部交互

### 内部依赖

| 依赖 | 说明 |
|------|------|
| AgentDB 3.0.0-alpha.10 | 向量数据库，依赖 `memory` 配置 |
| agentic-flow 3.0.0-alpha.1 | 核心协调库，依赖 `swarm` 配置 |
| @ruvector/sona 0.1.5 | 神经学习库，依赖 `neural` 配置 |
| @ruvector/attention 0.1.3 | Flash Attention，依赖内存配置 |

### 外部交互

| 交互方 | 方式 | 用途 |
|--------|------|------|
| 文件系统 | 读取/写入 | 持久化配置 |
| 环境变量 | 运行时注入 | 覆盖配置值 |
| CLI 参数 | 启动时传入 | 临时覆盖 |

### 配置热重载
当前配置**不支持热重载**，修改后需要重启守护进程：
```bash
npx @claude-flow/cli@latest daemon restart
```

---

## 风险、边界与改进建议

### 潜在风险

#### 1. 配置漂移风险
- **问题**: 团队多人修改配置，可能导致不一致
- **影响**: 不同开发者环境行为不一致
- **缓解**: 
  - 配置提交到 Git（当前已提交）
  - 使用 `npx @claude-flow/cli@latest config validate` 验证

#### 2. 敏感信息泄露
- **问题**: 配置中可能意外包含 API 密钥或密码
- **影响**: 安全漏洞
- **缓解**: 
  - 使用环境变量注入敏感信息
  - 配置文件中仅保留非敏感默认值

#### 3. 版本兼容性
- **问题**: 配置版本与 CLI 版本不匹配
- **影响**: 未知行为或崩溃
- **缓解**: 
  - 配置中包含 `version` 字段
  - CLI 启动时验证版本兼容性

### 边界条件

| 边界 | 行为 |
|------|------|
| 文件不存在 | CLI 使用默认配置，提示用户运行 `init` |
| YAML 语法错误 | CLI 报错，拒绝启动，提示修复 |
| 无效枚举值 | 使用默认值，记录警告日志 |
| 数值越界 | 裁剪到有效范围，记录警告日志 |
| 路径不存在 | 自动创建目录（如权限允许） |

### 改进建议

#### 1. 配置分层
支持多层级配置覆盖：
```
系统默认 → 用户全局 ~/.claude-flow/config.yaml → 项目级 .claude-flow/config.yaml → 环境变量 → CLI 参数
```

#### 2. 配置注释增强
添加更多内联文档：
```yaml
memory:
  # HNSW: Hierarchical Navigable Small World
  # 提供 150x-12,500x 的向量搜索加速
  # 内存开销：约 10-20% 额外内存
  enableHNSW: true
```

#### 3. 配置验证命令
添加验证子命令：
```bash
npx @claude-flow/cli@latest config validate
npx @claude-flow/cli@latest config diff  # 与默认配置对比
npx @claude-flow/cli@latest config migrate  # 版本升级
```

#### 4. 动态配置
支持部分配置热重载（如 `cacheSize`、`autoScale`）：
```bash
npx @claude-flow/cli@latest config reload
```

#### 5. 配置模板
提供针对不同场景的预设模板：
```bash
npx @claude-flow/cli@latest init --template high-performance
npx @claude-flow/cli@latest init --template low-memory
npx @claude-flow/cli@latest init --template development
```

### 相关 ADR
- **ADR-006**: Unified Memory Service（`memory.backend`）
- **ADR-009**: Hybrid Memory Backend（`memory.backend: hybrid`）
- **ADR-049**: Self-Learning Memory（`learningBridge`）

---

## 总结

`config.yaml` 是 Claude Flow V3 的核心配置文件，采用分层结构组织 Swarm、Memory、Neural、Hooks 和 MCP 五大子系统的参数。当前配置启用了 hierarchical-mesh 拓扑、混合内存后端、HNSW 索引、SONA 神经网络和自学习记忆桥接，代表了 V3 的完整功能配置。建议关注配置验证、分层覆盖和热重载能力的增强。
