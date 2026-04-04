# Claude Flow V3 Runtime 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/.claude-flow`  
**研究范围**: 代码、配置、运行时状态、指标数据  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 系统定位

`.claude-flow` 目录是 **Claude Flow V3** 运行时系统的本地状态存储与配置中心。它是 agentic-flow@alpha 框架在 Rust 项目 wifi-densepose-rs 中的具体部署实例，负责：

- **多智能体协调 (Swarm Orchestration)**: 管理 15-agent 分层网状拓扑的协调状态
- **内存持久化 (Memory Persistence)**: 存储 AgentDB 混合内存后端的数据
- **后台工作器调度 (Background Workers)**: 执行代码映射、安全审计、性能优化等定时任务
- **指标收集 (Metrics Collection)**: 记录代码库结构、学习进度、安全审计状态等运行时指标

### 1.2 与项目的关系

```
RuView (项目根目录)
├── .claude-flow/                    # 主项目运行时 (V3配置)
│   ├── config.yaml                  # 运行时配置
│   └── daemon-state.json            # 守护进程状态
│
└── rust-port/wifi-densepose-rs/     # Rust子项目
    └── .claude-flow/                # 本研究对象 (子项目运行时)
        ├── daemon-state.json        # 工作器执行统计
        ├── daemon.pid               # 进程ID
        ├── .trend-cache.json        # 智能趋势缓存
        └── metrics/                 # 运行时指标
            ├── codebase-map.json    # 代码库结构映射
            └── consolidation.json   # 内存整合指标
```

### 1.3 核心职责

| 职责域 | 说明 |
|--------|------|
| **Worker调度** | 管理7类后台工作器(map/audit/optimize/consolidate/testgaps/predict/document)的执行状态 |
| **状态持久化** | 保存daemon运行状态、执行计数、成功率、下次执行时间 |
| **趋势缓存** | 存储智能分数(intelligence)和时间戳，用于自适应学习 |
| **指标聚合** | 收集代码库结构、内存整合、安全审计等多维度指标 |

---

## 2. 功能点目的

### 2.1 后台工作器系统 (Background Workers)

系统配置7类工作器，各司其职：

| 工作器 | 优先级 | 间隔 | 目的 |
|--------|--------|------|------|
| `map` | normal | 15分钟 | 代码库结构映射，检测文件变化 |
| `audit` | critical | 10分钟 | 安全分析，扫描CVE和敏感信息 |
| `optimize` | high | 15分钟 | 性能优化建议生成 |
| `consolidate` | low | 30分钟 | 内存整合，去重和压缩 |
| `testgaps` | normal | 20分钟 | 测试覆盖率分析 |
| `predict` | low | 10分钟 | 预测性预加载 (当前禁用) |
| `document` | low | 60分钟 | 自动生成文档 (当前禁用) |

### 2.2 智能趋势追踪

`.trend-cache.json` 存储：
- `intelligence`: 智能分数 (当前值: 35)
- `timestamp`: 最后更新时间戳

该分数基于 SONA (Self-Optimizing Neural Architecture) 算法计算，反映系统对代码库的理解深度。

### 2.3 代码库结构映射

`metrics/codebase-map.json` 记录：
- 项目根路径
- 配置文件存在性检测 (package.json, tsconfig.json, claude config)
- 扫描时间戳

### 2.4 内存整合监控

`metrics/consolidation.json` 跟踪：
- 已整合模式数
- 已清理内存量
- 已删除重复项数

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 守护进程状态 (daemon-state.json)

```typescript
interface DaemonState {
  running: boolean;              // 运行状态
  startedAt: string;             // ISO 8601 启动时间
  workers: {
    [key: string]: {
      runCount: number;          // 执行次数
      successCount: number;      // 成功次数
      failureCount: number;      // 失败次数
      averageDurationMs: number; // 平均执行时长
      lastRun: string;           // 上次执行时间
      nextRun: string;           // 下次执行时间
      isRunning: boolean;        // 是否正在运行
    }
  };
  config: {
    autoStart: boolean;          // 是否自动启动
    logDir: string;              // 日志目录
    stateFile: string;           // 状态文件路径
    maxConcurrent: number;       // 最大并发数
    workerTimeoutMs: number;     // 工作器超时
    resourceThresholds: {
      maxCpuLoad: number;        // CPU负载阈值
      minFreeMemoryPercent: number; // 内存阈值
    };
    workers: WorkerConfig[];     // 工作器配置数组
  };
  savedAt: string;               // 保存时间
}
```

#### 3.1.2 工作器配置

```typescript
interface WorkerConfig {
  type: 'map' | 'audit' | 'optimize' | 'consolidate' | 'testgaps' | 'predict' | 'document';
  intervalMs: number;            // 执行间隔(毫秒)
  offsetMs: number;              // 首次执行偏移(毫秒)
  priority: 'critical' | 'high' | 'normal' | 'low';
  description: string;           // 描述
  enabled: boolean;              // 是否启用
}
```

#### 3.1.3 趋势缓存

```typescript
interface TrendCache {
  intelligence: number;          // 智能分数 (0-100)
  timestamp: number;             // 毫秒时间戳
}
```

### 3.2 关键流程

#### 3.2.1 工作器调度流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Start     │────▶│ Load State  │────▶│ Check Time  │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                                │
                       ┌────────────────────────┘
                       ▼
              ┌─────────────────┐
              │  Due Workers?   │──No──▶ Sleep
              └────────┬────────┘
                       │Yes
                       ▼
              ┌─────────────────┐
              │ Sort by Priority│
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │ Check Resources │──No──▶ Queue
              └────────┬────────┘
                       │Yes
                       ▼
              ┌─────────────────┐
              │    Execute      │
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │ Update Metrics  │
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │ Persist State   │
              └─────────────────┘
```

#### 3.2.2 内存整合流程

```
consolidate worker 触发:
  1. 扫描内存条目
  2. 检测重复向量
  3. 计算相似度 (cosine similarity > 0.95)
  4. 合并重复项
  5. 应用 EWC++ 防止灾难性遗忘
  6. 更新 consolidation.json 指标
```

### 3.3 协议与命令

#### 3.3.1 文件系统协议

| 文件 | 格式 | 访问模式 | 说明 |
|------|------|----------|------|
| `daemon-state.json` | JSON | 读写 | 主状态文件，每次工作器执行后更新 |
| `daemon.pid` | 纯文本 | 只读 | 进程ID，用于信号发送 |
| `.trend-cache.json` | JSON | 读写 | 趋势数据，SONA算法更新 |
| `metrics/*.json` | JSON | 追加写 | 指标数据，工作器输出 |

#### 3.3.2 MCP 集成命令

通过 `.mcp.json` 配置，Claude Flow 作为 MCP Server 提供以下能力：

```json
{
  "mcpServers": {
    "claude-flow": {
      "command": "npx",
      "args": ["-y", "@claude-flow/cli@latest", "mcp", "start"],
      "env": {
        "CLAUDE_FLOW_MODE": "v3",
        "CLAUDE_FLOW_HOOKS_ENABLED": "true",
        "CLAUDE_FLOW_TOPOLOGY": "hierarchical-mesh",
        "CLAUDE_FLOW_MAX_AGENTS": "15",
        "CLAUDE_FLOW_MEMORY_BACKEND": "hybrid"
      }
    }
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 类型 | 大小 | 说明 |
|----------|------|------|------|
| `daemon-state.json` | 运行时状态 | 3.4KB | 工作器执行统计与配置 |
| `daemon.pid` | 进程标识 | 5B | 进程ID 26601 |
| `.trend-cache.json` | 趋势缓存 | 45B | 智能分数与时间戳 |
| `metrics/codebase-map.json` | 代码库映射 | 11行 | 项目结构快照 |
| `metrics/consolidation.json` | 整合指标 | 6行 | 内存整理统计 |

### 4.2 运行时状态分析

基于 `daemon-state.json` 的实际数据分析：

**工作器执行统计** (截至 2026-02-28):

| 工作器 | 执行次数 | 成功 | 失败 | 成功率 | 平均耗时 |
|--------|----------|------|------|--------|----------|
| map | 5 | 5 | 0 | 100% | 1.6ms |
| consolidate | 2 | 2 | 0 | 100% | 1.0ms |
| audit | 3 | 0 | 3 | 0% | 0ms |
| optimize | 2 | 0 | 2 | 0% | 0ms |
| testgaps | 1 | 0 | 1 | 0% | 0ms |

**关键发现**:
- `map` 和 `consolidate` 工作器运行正常
- `audit`, `optimize`, `testgaps` 存在 100% 失败率
- 失败工作器平均耗时为 0ms，表明可能是配置缺失或依赖未安装

### 4.3 配置参数

```yaml
# 从根目录 .claude-flow/config.yaml 继承的配置
version: "3.0.0"
swarm:
  topology: hierarchical-mesh    # 分层网状拓扑
  maxAgents: 15                  # 最大15个智能体
  autoScale: true                # 自动扩缩容
  coordinationStrategy: consensus # 共识协调策略

memory:
  backend: hybrid                # 混合内存后端
  enableHNSW: true               # 启用HNSW索引
  persistPath: .claude-flow/data # 持久化路径
  cacheSize: 100                 # 缓存大小
  learningBridge:
    enabled: true                # 启用学习桥接
    sonaMode: balanced           # SONA平衡模式
    confidenceDecayRate: 0.005   # 置信度衰减率
    accessBoostAmount: 0.03      # 访问提升量
    consolidationThreshold: 10   # 整合阈值
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 类型 | 用途 |
|------|------|------|
| `@claude-flow/cli@latest` | npm包 | CLI工具和MCP Server |
| `agentic-flow@3.0.0-alpha.1` | npm包 | 核心协调框架 |
| `agentdb@3.0.0-alpha.10` | npm包 | 向量数据库 |
| `@ruvector/attention@0.1.3` | npm包 | Flash Attention实现 |
| `@ruvector/sona@0.1.5` | npm包 | 神经学习架构 |

### 5.2 与项目其他部分的交互

```
┌─────────────────────────────────────────────────────────────┐
│                    wifi-densepose-rs                         │
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐   │
│  │   crates/    │    │  .claude-flow│    │    data/     │   │
│  │              │◄───┤              │───►│              │   │
│  │ - ruv-neural │    │ - workers    │    │ - models     │   │
│  │ - wifi-*     │    │ - metrics    │    │ - recordings │   │
│  └──────────────┘    └──────┬───────┘    └──────────────┘   │
│                             │                                │
│                             ▼                                │
│                    ┌──────────────┐                          │
│                    │  MCP Server  │                          │
│                    │  (claude-flow)│                         │
│                    └──────┬───────┘                          │
│                           │                                  │
└───────────────────────────┼──────────────────────────────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │  Claude Code │
                    │  (AI Agent)  │
                    └──────────────┘
```

### 5.3 数据流

1. **代码变更检测**: `map` 工作器扫描 `crates/` 目录，检测文件变化
2. **安全分析**: `audit` 工作器扫描代码中的潜在漏洞 (当前失败)
3. **性能优化**: `optimize` 工作器分析代码性能 (当前失败)
4. **内存整合**: `consolidate` 工作器整理 AgentDB 中的向量数据
5. **指标上报**: 所有工作器将结果写入 `metrics/` 目录

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高优先级风险

| 风险 | 影响 | 状态 |
|------|------|------|
| **工作器失败率 60%** | 安全审计和性能优化功能失效 | ⚠️ 需修复 |
| **audit 工作器 100% 失败** | 无法检测CVE和安全漏洞 | 🔴 严重 |
| **optimize 工作器 100% 失败** | 无法提供性能优化建议 | 🔴 严重 |

#### 6.1.2 失败原因分析

根据 `daemon-state.json` 数据：
- 失败工作器的 `averageDurationMs` 均为 0
- 这表明工作器可能在启动阶段就崩溃，或依赖未满足
- 可能原因：
  1. `CLAUDE_FLOW_MODE=v3` 需要特定环境变量
  2. `agentic-flow` npm包未安装
  3. Rust项目缺少必要的JavaScript/TypeScript依赖

### 6.2 边界条件

| 边界 | 限制 | 说明 |
|------|------|------|
| `maxConcurrent` | 2 | 同时运行的工作器数量上限 |
| `workerTimeoutMs` | 300000 (5分钟) | 工作器执行超时 |
| `maxCpuLoad` | 2 | CPU负载阈值 |
| `minFreeMemoryPercent` | 20% | 最小空闲内存百分比 |
| `cacheSize` | 100 | 内存缓存条目数 |

### 6.3 改进建议

#### 6.3.1 短期修复 (立即执行)

1. **修复工作器失败问题**
   ```bash
   # 检查依赖安装
   cd rust-port/wifi-densepose-rs
   npm install -g @claude-flow/cli@latest
   
   # 验证环境变量
   export CLAUDE_FLOW_MODE=v3
   export CLAUDE_FLOW_HOOKS_ENABLED=true
   ```

2. **添加错误日志记录**
   - 当前 `daemon-state.json` 只记录成功/失败计数
   - 建议添加 `lastError` 字段记录失败原因

#### 6.3.2 中期优化 (1-2周)

1. **调整工作器调度策略**
   ```json
   {
     "workers": [
       {
         "type": "audit",
         "intervalMs": 1800000,  // 从10分钟改为30分钟，减少失败重试
         "retryPolicy": {
           "maxRetries": 3,
           "backoffMultiplier": 2
         }
       }
     ]
   }
   ```

2. **集成 Rust 项目特性**
   - 添加 `cargo` 工作器：检测 `Cargo.toml` 变化
   - 添加 `rust-analyzer` 集成：代码质量分析
   - 添加 `clippy` 工作器：Lint检查

#### 6.3.3 长期架构改进 (1个月+)

1. **分层内存架构**
   ```
   .claude-flow/
   ├── memory/
   │   ├── short-term/     # 会话级缓存 (TTL: 1小时)
   │   ├── medium-term/    # 项目级缓存 (TTL: 24小时)
   │   └── long-term/      # 持久化知识图谱
   └── neural/
       ├── sona/           # SONA模型权重
       └── reasoningbank/  # 推理轨迹存储
   ```

2. **Rust-native 工作器**
   - 使用 `tokio` 实现异步工作器
   - 直接操作 `crates/` 目录的 AST 分析
   - 避免 Node.js 运行时依赖

3. **QUIC 协议支持**
   - 实现 `QuicSwarmBus` 用于多节点协调
   - 支持分布式代码分析

### 6.4 监控建议

建议添加以下监控指标：

```json
{
  "metrics": {
    "worker_failure_rate": {
      "threshold": 0.1,
      "alert": "工作器失败率超过10%"
    },
    "memory_usage_mb": {
      "threshold": 500,
      "alert": "内存使用超过500MB"
    },
    "disk_io_latency_ms": {
      "threshold": 100,
      "alert": "磁盘IO延迟过高"
    }
  }
}
```

---

## 7. 附录

### 7.1 相关文件引用

- **项目根配置**: `/.claude-flow/config.yaml`
- **MCP配置**: `/.mcp.json`
- **技能文档**: `/.claude/skills/v3-core-implementation/SKILL.md`
- **技能文档**: `/.claude/skills/v3-swarm-coordination/SKILL.md`
- **技能文档**: `/.claude/skills/hooks-automation/SKILL.md`

### 7.2 版本信息

| 组件 | 版本 |
|------|------|
| Claude Flow | 3.0.0 |
| agentic-flow | 3.0.0-alpha.1 |
| agentdb | 3.0.0-alpha.10 |
| @ruvector/attention | 0.1.3 |
| @ruvector/sona | 0.1.5 |

### 7.3 时间线

- **初始化时间**: 2026-02-28T14:10:51.128Z
- **最后保存**: 2026-02-28T14:40:51.152Z
- **研究时间**: 2026-04-05

---

*文档结束*
