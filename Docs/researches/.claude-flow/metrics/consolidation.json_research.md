# consolidation.json 研究报告

## 文件基本信息

- **路径**: `.claude-flow/metrics/consolidation.json`
- **大小**: 122 bytes
- **格式**: JSON
- **所属系统**: Claude Flow V3 学习优化系统

---

## 场景与职责

### 核心场景
`consolidation.json` 是 Claude Flow V3 **模式整合（Pattern Consolidation）** 模块的指标持久化文件。该文件由 **consolidate worker**（整合工作器）生成和维护，负责追踪学习系统中模式的去重、清理和优化操作的统计信息。

### 主要职责
1. **模式去重统计**: 记录被识别和合并的重复模式数量
2. **内存清理追踪**: 记录被清理的过期/低质量模式数量
3. **重复项移除**: 追踪从学习数据库中移除的重复条目
4. **整合操作时间戳**: 记录最后一次整合操作的时间

---

## 功能点目的

### 数据结构解析
```json
{
  "timestamp": "2026-02-28T16:05:19.091Z",  // ISO 8601 格式整合操作时间戳
  "patternsConsolidated": 0,                  // 已整合（去重）的模式数量
  "memoryCleaned": 0,                         // 已清理的内存/模式数量
  "duplicatesRemoved": 0                      // 已移除的重复项数量
}
```

### 各字段功能目的

| 字段 | 类型 | 目的 |
|------|------|------|
| `timestamp` | string | 最后一次整合操作的时间戳 |
| `patternsConsolidated` | number | 经过质量提升和去重处理的策略模式数量 |
| `memoryCleaned` | number | 被清理的低质量/过期模式数量 |
| `duplicatesRemoved` | number | 被识别并移除的完全重复条目数量 |

### 业务价值
- **学习质量监控**: 通过追踪模式整合情况，评估学习系统的健康度
- **存储优化度量**: 量化内存清理带来的存储空间节省
- **去重效果评估**: 衡量模式数据库的冗余程度

---

## 具体技术实现

### 关键流程

#### 1. 整合操作触发流程
```
daemon-state.json 中的 consolidate worker
    ↓ 每 30 分钟触发（intervalMs: 1800000）
worker-manager.sh → pattern-consolidator.sh
    ↓
SQLite 数据库操作 (patterns.db)
    ↓
更新 consolidation.json
```

#### 2. 模式整合详细流程（基于 pattern-consolidator.sh）

**阶段 1: 重复检测与移除**
```sql
-- 按 strategy 和 domain 分组，保留最高质量的记录
DELETE FROM short_term_patterns
WHERE rowid NOT IN (
  SELECT MIN(rowid) FROM short_term_patterns
  GROUP BY strategy, domain
)
```

**阶段 2: 低质量模式清理**
```sql
-- 清理 7 天以上且质量 < 0.3 的模式
DELETE FROM short_term_patterns
WHERE quality < 0.3
AND created_at < datetime('now', '-7 days')
```

**阶段 3: 高质量模式晋升**
```sql
-- 质量 > 0.8 的模式晋升到长期记忆
INSERT OR IGNORE INTO long_term_patterns (strategy, domain, quality, source)
SELECT strategy, domain, quality, 'consolidated'
FROM short_term_patterns
WHERE quality > 0.8
```

**阶段 4: 质量衰减**
```sql
-- 1 天未更新的模式质量衰减 5%
UPDATE short_term_patterns
SET quality = quality * 0.95
WHERE updated_at < datetime('now', '-1 day')
```

### 数据结构

#### 内部存储格式
```typescript
interface ConsolidationMetrics {
  timestamp: string;           // ISO 8601
  patternsConsolidated: number;
  memoryCleaned: number;
  duplicatesRemoved: number;
}
```

#### 关联数据库表结构
```sql
-- short_term_patterns 表
CREATE TABLE short_term_patterns (
  rowid INTEGER PRIMARY KEY,
  strategy TEXT,
  domain TEXT,
  quality REAL,
  created_at DATETIME,
  updated_at DATETIME
);

-- long_term_patterns 表
CREATE TABLE long_term_patterns (
  strategy TEXT,
  domain TEXT,
  quality REAL,
  source TEXT
);
```

### 协议与命令

#### 读取命令
```bash
# 直接读取
cat .claude-flow/metrics/consolidation.json

# 使用 jq 解析
jq '.patternsConsolidated' .claude-flow/metrics/consolidation.json
```

#### 触发整合操作
```bash
# 通过 worker-manager 触发（受节流控制）
.claude/helpers/worker-manager.sh run

# 强制立即执行（忽略节流）
.claude/helpers/pattern-consolidator.sh force

# 查看整合器状态
.claude/helpers/pattern-consolidator.sh status
```

---

## 关键代码路径与文件引用

### 生成/更新该文件的代码

| 文件 | 角色 | 相关逻辑 |
|------|------|----------|
| `.claude/helpers/pattern-consolidator.sh` | 整合工作器 | 执行 SQLite 操作，生成整合统计 |
| `.claude/helpers/worker-manager.sh` | Worker 调度器 | 每 30 分钟调度 consolidate worker |
| `.claude/helpers/learning-optimizer.sh` | 学习优化器 | 调用整合操作作为优化流程的一部分 |

### 消费该文件的代码

| 文件 | 角色 | 消费方式 |
|------|------|----------|
| `.claude/helpers/v3-quick-status.sh` | 快速状态显示 | 显示整合统计摘要 |
| 学习系统仪表盘 | 可视化 | 展示模式质量趋势 |
| `CAPABILITIES.md` | 文档 | 引用整合能力说明 |

### 依赖的数据库文件

| 文件 | 关联关系 |
|------|----------|
| `.claude-flow/learning/patterns.db` | SQLite 数据库，存储实际的模式数据 |
| `.claude-flow/metrics/learning.json` | 关联的学习指标文件 |

---

## 依赖与外部交互

### 上游依赖（输入）

```
学习系统
    ├── patterns.db (SQLite)
    │   ├── short_term_patterns 表
    │   └── long_term_patterns 表
    └── 质量评分算法
        ├── 使用频率统计
        ├── 成功/失败反馈
        └── 时间衰减计算
```

### 下游消费（输出）

```
consolidation.json
    ├── 状态显示 (v3-quick-status.sh)
    ├── 学习质量报告
    ├── 存储优化分析
    └── 模式健康度监控
```

### 外部系统交互

| 系统 | 交互方式 | 说明 |
|------|----------|------|
| SQLite | 读写 | 查询和更新 patterns.db |
| Worker Manager | 被调用 | 接收定期执行信号 |
| Learning Optimizer | 协同 | 整合后触发优化流程 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 零值指标风险
- **问题**: 当前所有指标值为 0，表明整合功能可能尚未实际运行
- **影响**: 无法评估学习系统的真实健康度
- **缓解**: 检查 patterns.db 是否存在，以及 worker 是否正常调度

#### 2. 数据丢失风险
- **问题**: `DELETE` 操作会永久移除模式数据
- **影响**: 误删高质量模式会导致学习效果下降
- **缓解**: 当前实现使用 `MIN(rowid)` 保留策略，但无备份机制

#### 3. 节流机制导致的延迟
- **问题**: 15 分钟节流（`should_run` 检查）可能导致紧急清理延迟
- **影响**: 存储空间不足时无法立即释放

### 边界条件

| 边界条件 | 行为 |
|----------|------|
| patterns.db 不存在 | 工作器静默退出，记录 "No patterns database found" |
| SQLite 不可用 | 命令检测失败，跳过整合操作 |
| 所有模式质量 < 0.3 | 大规模清理，可能导致 `memoryCleaned` 激增 |
| 无重复模式 | `duplicatesRemoved` 保持为 0 |
| 数据库锁定 | SQLite 操作失败，记录到 worker 日志 |

### 改进建议

#### 1. 增强指标维度
```json
{
  "timestamp": "2026-02-28T16:05:19.091Z",
  "patternsConsolidated": 0,
  "memoryCleaned": 0,
  "duplicatesRemoved": 0,
  "metrics": {
    "beforeCount": 150,           // 整合前模式数量
    "afterCount": 120,            // 整合后模式数量
    "qualityImprovement": 0.15,   // 平均质量提升
    "promotedToLongTerm": 5       // 晋升到长期记忆的数量
  },
  "performance": {
    "durationMs": 45,             // 整合操作耗时
    "rowsProcessed": 150          // 处理的行数
  }
}
```

#### 2. 软删除机制
- 添加 `deleted_patterns` 表作为回收站
- 支持 7 天内恢复误删模式
- 定期清理回收站（硬删除）

#### 3. 增量统计
```json
{
  "timestamp": "2026-02-28T16:05:19.091Z",
  "cumulative": {
    "patternsConsolidated": 120,
    "memoryCleaned": 45,
    "duplicatesRemoved": 30
  },
  "thisRun": {
    "patternsConsolidated": 5,
    "memoryCleaned": 2,
    "duplicatesRemoved": 1
  }
}
```

#### 4. 配置化阈值
- 将质量阈值（0.3, 0.8）提取到 config.yaml
- 支持按 domain 配置不同阈值
- 动态调整衰减率（当前固定 0.95）

#### 5. 整合策略扩展
```bash
# 支持多种整合策略
pattern-consolidator.sh --strategy aggressive   # 激进清理
pattern-consolidator.sh --strategy conservative # 保守清理
pattern-consolidator.sh --strategy smart        # 智能决策（默认）
```

#### 6. 可视化集成
- 生成整合报告图表
- 展示模式质量分布变化
- 识别高频去重 domain

---

## 相关命令速查

```bash
# 查看整合指标
cat .claude-flow/metrics/consolidation.json | jq

# 强制运行整合器
.claude/helpers/pattern-consolidator.sh force

# 查看整合器状态
.claude/helpers/pattern-consolidator.sh status

# 查看 patterns 数据库统计
sqlite3 .claude-flow/learning/patterns.db "SELECT COUNT(*) FROM short_term_patterns;"
sqlite3 .claude-flow/learning/patterns.db "SELECT COUNT(*) FROM long_term_patterns;"

# 查看 worker 调度状态
.claude/helpers/worker-manager.sh status
```
