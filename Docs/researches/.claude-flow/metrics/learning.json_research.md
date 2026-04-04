# learning.json 研究报告

## 文件基本信息

- **路径**: `.claude-flow/metrics/learning.json`
- **大小**: 295 bytes
- **格式**: JSON
- **所属系统**: Claude Flow V3 智能学习系统（SONA 架构）

---

## 场景与职责

### 核心场景
`learning.json` 是 Claude Flow V3 **自学习智能系统**的核心指标文件，基于 **SONA (Self-Optimizing Neural Architecture)** 架构实现。该文件记录 AI 代理的学习状态、模式积累质量和任务路由准确率，是评估系统"智能程度"的关键指标。

### 主要职责
1. **学习生命周期追踪**: 记录系统初始化时间和学习演进阶段
2. **路由准确率监控**: 追踪 AI 代理任务分配的准确性
3. **模式积累统计**: 区分短期记忆和长期记忆的模式数量
4. **会话管理**: 记录总会话数和当前活跃会话
5. **质量评估**: 监控学习模式的整体质量分数

---

## 功能点目的

### 数据结构解析
```json
{
  "initialized": "2026-02-28T16:04:10.843Z",  // 学习系统初始化时间
  "routing": {                                 // 任务路由性能
    "accuracy": 0,                             // 路由准确率 (0-100)
    "decisions": 0                             // 总路由决策次数
  },
  "patterns": {                                // 学习模式统计
    "shortTerm": 0,                            // 短期记忆模式数
    "longTerm": 0,                             // 长期记忆模式数
    "quality": 0                               // 平均质量分数 (0-1)
  },
  "sessions": {                                // 会话统计
    "total": 0,                                // 总会话数
    "current": null                            // 当前会话 ID
  },
  "_note": "Intelligence grows as you use Claude Flow"  // 友好提示
}
```

### 各字段功能目的

| 字段 | 类型 | 目的 |
|------|------|------|
| `initialized` | string | 学习系统首次启动时间，用于计算学习时长 |
| `routing.accuracy` | number | 任务路由到正确代理的准确率百分比 |
| `routing.decisions` | number | 累积的路由决策总数，用于计算准确率 |
| `patterns.shortTerm` | number | 短期记忆中的模式数量（临时学习） |
| `patterns.longTerm` | number | 长期记忆中的模式数量（固化知识） |
| `patterns.quality` | number | 所有模式的平均质量分数（0.0-1.0） |
| `sessions.total` | number | 自初始化以来的总会话数 |
| `sessions.current` | string/null | 当前活跃会话的标识符 |

---

## 具体技术实现

### 关键流程

#### 1. 学习系统初始化流程
```
Claude Flow V3 初始化
    ↓
生成 learning.json（默认值）
    ↓
启动 learning-optimizer worker（每 30 分钟）
    ↓
持续收集学习数据
```

#### 2. 路由准确率计算流程（基于 learning-optimizer.sh）
```bash
# 基于高质量模式比例计算准确率
calculate_routing_accuracy() {
  high_quality=$(sqlite3 "$PATTERNS_DB" 
    "SELECT COUNT(*) FROM short_term_patterns WHERE quality > 0.7")
  total=$(sqlite3 "$PATTERNS_DB" 
    "SELECT COUNT(*) FROM short_term_patterns")
  
  if [ "$total" -gt 0 ]; then
    accuracy=$((high_quality * 100 / total))
  else
    accuracy=0
  fi
}
```

#### 3. 模式质量评估流程
```bash
# 质量提升：成功模式质量 +5%
UPDATE short_term_patterns
SET quality = MIN(1.0, quality * 1.05)
WHERE quality > 0.5

# 跨域传播：高质量策略复制到 general domain
INSERT OR IGNORE INTO short_term_patterns 
  (strategy, domain, quality, source)
SELECT strategy, 'general', quality * 0.8, 'cross-pollinated'
FROM short_term_patterns
WHERE quality > 0.8
LIMIT 10
```

#### 4. 智能分数计算
```bash
# 模式分数 (0-100)
pattern_score = min(100, short_count + long_count * 2)

# 质量分数 (0-40)
quality_score = avg_quality * 40

# 总智能分数 (0-100)
intel_score = pattern_score * 60 / 100 + quality_score
```

### 数据结构

#### 内部存储格式
```typescript
interface LearningMetrics {
  initialized: string;        // ISO 8601
  routing: {
    accuracy: number;         // 0-100
    decisions: number;
  };
  patterns: {
    shortTerm: number;
    longTerm: number;
    quality: number;          // 0.0-1.0
  };
  sessions: {
    total: number;
    current: string | null;
  };
  _note?: string;
}
```

#### 扩展格式（learning-optimizer.sh 生成）
```typescript
interface ExtendedLearningMetrics {
  timestamp: string;
  patterns: {
    shortTerm: number;
    longTerm: number;
    avgQuality: number;
  };
  routing: {
    accuracy: number;
  };
  intelligence: {
    score: number;            // 0-100
    level: "learning" | "developing" | "proficient" | "expert";
  };
  sona: {
    adaptationTime: string;   // 如 "0.05ms"
    microLoraEnabled: boolean;
  };
}
```

### 协议与命令

#### 读取命令
```bash
# 直接读取
cat .claude-flow/metrics/learning.json

# 使用 jq 解析特定字段
jq '.routing.accuracy' .claude-flow/metrics/learning.json
jq '.patterns.shortTerm' .claude-flow/metrics/learning.json
```

#### 触发学习优化
```bash
# 通过 worker-manager 触发（受节流控制）
.claude/helpers/worker-manager.sh run

# 强制立即执行
.claude/helpers/learning-optimizer.sh force

# 触发 SONA 深度训练
.claude/helpers/learning-optimizer.sh sona

# 查看学习状态
.claude/helpers/learning-optimizer.sh status
```

---

## 关键代码路径与文件引用

### 生成/更新该文件的代码

| 文件 | 角色 | 相关逻辑 |
|------|------|----------|
| `.claude/helpers/learning-optimizer.sh` | 学习优化器 | 计算指标，写入 learning.json |
| `.claude/helpers/worker-manager.sh` | Worker 调度器 | 每 30 分钟调度 learning worker |
| `.claude/helpers/pattern-consolidator.sh` | 模式整合器 | 更新模式数量和质量 |
| `.claude/helpers/router.js` | 任务路由器 | 生成路由决策，影响 accuracy |

### 消费该文件的代码

| 文件 | 角色 | 消费方式 |
|------|------|----------|
| `.claude/helpers/v3-quick-status.sh` | 快速状态显示 | 显示智能分数和模式统计 |
| `CAPABILITIES.md` | 能力文档 | 引用学习系统能力 |
| `.claude/helpers/swarm-monitor.sh` | 集群监控 | 综合显示学习指标 |

### 依赖的数据库和配置

| 文件 | 关联关系 |
|------|----------|
| `.claude-flow/learning/patterns.db` | SQLite 数据库，存储模式数据 |
| `.claude-flow/config.yaml` | 学习系统配置（LearningBridge 参数） |
| `.claude-flow/metrics/consolidation.json` | 关联的整合指标 |

---

## 依赖与外部交互

### 上游依赖（输入）

```
学习数据源
    ├── patterns.db (SQLite)
    │   ├── short_term_patterns 表（质量、使用频率）
    │   └── long_term_patterns 表
    ├── 任务路由结果（router.js）
    │   ├── 成功/失败反馈
    │   └── 决策时间戳
    └── 用户交互事件
        ├── 会话开始/结束
        └── 模式确认/拒绝
```

### 下游消费（输出）

```
learning.json
    ├── CLI 状态显示
    │   └── "Intel: 45% (developing) | Patterns: 12/3"
    ├── 智能等级评估
    │   ├── learning (0-25%)
    │   ├── developing (25-50%)
    │   ├── proficient (50-75%)
    │   └── expert (75-100%)
    └── 自适应行为调整
        └── 根据准确率调整路由策略
```

### 外部系统交互

| 系统 | 交互方式 | 说明 |
|------|----------|------|
| SQLite | 读取 | 查询 patterns.db 统计信息 |
| SONA | 协同 | 触发微 LoRA 优化训练 |
| Agentic Flow | 调用 | `npx agentic-flow@alpha hooks intelligence` |
| Router | 反馈 | 接收路由决策结果 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 冷启动问题
- **问题**: 所有指标初始值为 0，新用户无法感知学习系统存在
- **影响**: 用户体验下降，缺乏即时反馈
- **缓解**: 提供预训练模式种子，或显示学习进度条

#### 2. 准确率计算偏差
- **问题**: `routing.accuracy` 基于高质量模式比例，非真实准确率
- **影响**: 指标可能无法反映实际路由效果
- **缓解**: 实现真实反馈机制，追踪任务完成成功率

#### 3. 数据稀疏性
- **问题**: 当前 patterns 数量为 0，学习系统未实际积累数据
- **影响**: 智能分数永远为 0，系统无法进入更高级别
- **缓解**: 检查 patterns.db 初始化逻辑，确保数据正常写入

### 边界条件

| 边界条件 | 行为 |
|----------|------|
| patterns.db 不存在 | 学习优化器静默退出，指标保持为 0 |
| SQLite 不可用 | 跳过数据库操作，使用内存统计 |
| 模式质量全为 0 | accuracy 为 0，intelligence.level 为 "learning" |
| 会话数溢出 | 无上限，可能产生超大数字 |
| 并发更新 | 文件可能被覆盖，存在竞态条件 |

### 改进建议

#### 1. 增强学习指标
```json
{
  "initialized": "2026-02-28T16:04:10.843Z",
  "routing": {
    "accuracy": 0,
    "decisions": 0,
    "successRate": 0,           // 新增：任务成功完成率
    "avgDecisionTimeMs": 0     // 新增：平均路由决策时间
  },
  "patterns": {
    "shortTerm": 0,
    "longTerm": 0,
    "quality": 0,
    "coverage": {               // 新增：领域覆盖度
      "code": 0.8,
      "test": 0.6,
      "docs": 0.4
    }
  },
  "learning": {                 // 新增：学习速率指标
    "patternsPerHour": 2.5,
    "qualityImprovementRate": 0.05
  }
}
```

#### 2. 实现真实反馈循环
```javascript
// router.js 增强
function recordRoutingResult(taskId, agent, success) {
  const db = openPatternsDB();
  db.run(`
    INSERT INTO routing_feedback (task_id, agent, success, timestamp)
    VALUES (?, ?, ?, datetime('now'))
  `, [taskId, agent, success]);
  
  // 更新 agent 质量分数
  if (success) {
    boostAgentQuality(agent, 0.05);
  }
}
```

#### 3. 预训练模式种子
```bash
# 初始化时加载通用模式
learning-optimizer.sh init --seed common-patterns.json
```

#### 4. 学习可视化
```json
{
  "learningCurve": [
    {"date": "2026-02-28", "score": 10},
    {"date": "2026-03-01", "score": 25},
    {"date": "2026-03-02", "score": 45}
  ]
}
```

#### 5. 智能等级特权
| 等级 | 特权 |
|------|------|
| learning | 基础路由 |
| developing | 启用跨域模式传播 |
| proficient | 启用预测性预加载 |
| expert | 启用自主模式发现 |

#### 6. 学习系统健康检查
```bash
# 新增诊断命令
learning-optimizer.sh diagnose
# 输出：
# ✓ patterns.db 可访问
# ✓ 短期记忆正常 (12 patterns)
# ⚠ 长期记忆为空（建议运行整合）
# ✓ 路由准确率 78%
```

---

## 相关命令速查

```bash
# 查看学习指标
cat .claude-flow/metrics/learning.json | jq

# 强制运行学习优化
.claude/helpers/learning-optimizer.sh force

# 触发 SONA 训练
.claude/helpers/learning-optimizer.sh sona

# 查看学习状态
.claude/helpers/learning-optimizer.sh status

# 查看 patterns 统计
sqlite3 .claude-flow/learning/patterns.db \
  "SELECT domain, COUNT(*), AVG(quality) FROM short_term_patterns GROUP BY domain;"

# 查看所有 worker 状态
.claude/helpers/worker-manager.sh status
```
