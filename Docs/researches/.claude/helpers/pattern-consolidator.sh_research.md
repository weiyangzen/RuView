# pattern-consolidator.sh 深度研究文档

## 1. 场景与职责

`pattern-consolidator.sh` 是 Claude Flow V3 的模式整合工作器，负责定期清理和优化学习模式数据库。通过去重、剪枝、晋升和衰减等操作，保持模式数据库的健康和高效。

**核心职责：**
- 定期整合模式数据库（默认15分钟节流）
- 删除重复模式（保留最高质量）
- 剪枝老旧低质量模式
- 晋升高质量模式到长期存储
- 衰减未使用模式的质量分数

## 2. 功能点目的

### 2.1 节流控制 (should_run)
- **目的**：控制整合频率
- **间隔**：900秒（15分钟）
- **机制**：`.consolidator-last-run` 时间戳文件

### 2.2 去重 (Deduplication)
- **目的**：消除策略和领域完全相同的重复条目
- **策略**：保留 rowid 最小的条目（通常是最早的）
- **SQL**：`GROUP BY strategy, domain` + `MIN(rowid)`

### 2.3 剪枝 (Pruning)
- **目的**：清理无价值的旧模式
- **条件**：quality < 0.3 且创建时间超过7天
- **风险**：可能误删潜在有价值的旧模式

### 2.4 晋升 (Promotion)
- **目的**：将高质量模式转移到长期存储
- **条件**：quality > 0.8
- **目标表**：`long_term_patterns`
- **来源标记**：'consolidated'

### 2.5 质量衰减 (Quality Decay)
- **目的**：降低长期未使用模式的重要性
- **衰减率**：5%（乘以 0.95）
- **触发条件**：超过1天未更新

## 3. 具体技术实现

### 3.1 数据库操作
- **数据库路径**：`.claude-flow/learning/patterns.db`
- **依赖工具**：sqlite3 命令行
- **操作表**：`short_term_patterns`, `long_term_patterns`

### 3.2 关键 SQL 操作

**去重（保留最早）：**
```sql
DELETE FROM short_term_patterns
WHERE rowid NOT IN (
  SELECT MIN(rowid) FROM short_term_patterns
  GROUP BY strategy, domain
)
```

**剪枝：**
```sql
DELETE FROM short_term_patterns
WHERE quality < 0.3
AND created_at < datetime('now', '-7 days')
```

**晋升：**
```sql
INSERT OR IGNORE INTO long_term_patterns (strategy, domain, quality, source)
SELECT strategy, domain, quality, 'consolidated'
FROM short_term_patterns
WHERE quality > 0.8
```

**衰减：**
```sql
UPDATE short_term_patterns
SET quality = quality * 0.95
WHERE updated_at < datetime('now', '-1 day')
```

### 3.3 统计输出
整合完成后输出：
```
[HH:MM:SS] ✓ Consolidated: {before} → {after} patterns (removed {removed})
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude-flow/learning/patterns.db` | SQLite 模式数据库 |
| `.claude-flow/metrics/.consolidator-last-run` | 节流时间戳 |

### 4.2 CLI 接口
```bash
./pattern-consolidator.sh [run|check|force|status]
```

| 命令 | 功能 |
|------|------|
| run/consolidate | 立即执行整合 |
| check | 检查节流后执行（默认） |
| force | 忽略节流强制执行 |
| status | 显示模式统计 |

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| sqlite3 | 数据库操作 | 是 |
| date | 时间戳 | 是 |

### 5.2 调用方
- `worker-manager.sh`: 定期调度（15分钟间隔）
- `learning-hooks.sh`: 会话结束时调用
- 用户/CI: 手动执行

### 5.3 被调用方
- 无直接下游调用

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **去重策略可能保留低质量副本**
   - 现状：保留 rowid 最小的（最早的）
   - 问题：早期模式可能质量较低
   - 建议：改为保留质量最高的

2. **硬编码阈值缺乏灵活性**
   - 剪枝阈值：0.3（固定）
   - 晋升阈值：0.8（固定）
   - 衰减率：0.95（固定）

3. **无事务保护**
   - 现状：每个操作独立执行
   - 风险：中断可能导致数据不一致

4. **晋升操作可能重复**
   - 现状：`INSERT OR IGNORE` 基于主键
   - 问题：同一策略不同领域可能冲突

5. **时间比较使用 SQLite 函数**
   - 现状：`datetime('now', '-7 days')`
   - 风险：created_at 存储格式可能不匹配

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| patterns.db 不存在 | 输出 "No patterns database found"，正常退出 |
| sqlite3 未安装 | 同上 |
| 无重复模式 | 去重无影响 |
| 所有模式质量 ≥ 0.3 | 剪枝无影响 |
| 无高质量模式 | 晋升无影响 |

### 6.3 改进建议

1. **质量优先去重**
   ```sql
   DELETE FROM short_term_patterns
   WHERE rowid NOT IN (
     SELECT rowid FROM (
       SELECT rowid, ROW_NUMBER() OVER (
         PARTITION BY strategy, domain ORDER BY quality DESC
       ) as rn
       FROM short_term_patterns
     ) WHERE rn = 1
   )
   ```

2. **配置外部化**
   ```json
   // consolidator-config.json
   {
     "prune": { "qualityThreshold": 0.3, "ageDays": 7 },
     "promote": { "qualityThreshold": 0.8 },
     "decay": { "factor": 0.95, "inactiveDays": 1 }
   }
   ```

3. **事务包装**
   ```bash
   sqlite3 "$PATTERNS_DB" <<EOF
   BEGIN TRANSACTION;
   -- 所有操作
   COMMIT;
   EOF
   ```

4. **领域感知晋升**
   - 考虑领域优先级
   - 通用领域（general）优先级较低

5. **整合报告增强**
   - 记录具体删除了哪些模式
   - 统计质量分布变化

6. **渐进式衰减**
   ```sql
   -- 根据未使用天数动态衰减
   UPDATE short_term_patterns
   SET quality = quality * POWER(0.95, 
     JULIANDAY('now') - JULIANDAY(updated_at)
   )
   WHERE updated_at < datetime('now', '-1 day')
   ```
