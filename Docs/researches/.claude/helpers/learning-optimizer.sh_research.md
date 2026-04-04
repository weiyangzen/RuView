# learning-optimizer.sh 深度研究文档

## 1. 场景与职责

`learning-optimizer.sh` 是 Claude Flow V3 学习优化工作器，负责执行 SONA (Self-Optimizing Neural Architecture) 微 LoRA 优化。该脚本作为后台 worker 运行，定期优化学习模式数据库中的模式质量，实现智能体的持续学习和自我改进。

**核心职责：**
- 定期运行学习优化（默认30分钟节流）
- 提升成功模式的质量分数
- 跨领域交叉传播高质量策略
- 计算和输出智能体智能分数（Intelligence Score）
- 触发 SONA 深度学习优化

## 2. 功能点目的

### 2.1 节流控制 (should_run)
- **目的**：防止过度频繁的优化执行
- **机制**：通过 `.optimizer-last-run` 文件记录上次运行时间，确保最小间隔30分钟

### 2.2 路由准确率计算 (calculate_routing_accuracy)
- **目的**：评估模式路由系统的准确性
- **算法**：高质量模式（quality > 0.7）占总模式数的百分比
- **输出**：0-100 的整数百分比

### 2.3 模式优化 (optimize_patterns)
- **目的**：提升模式质量和跨领域传播
- **三大操作**：
  1. **质量提升**：将 quality > 0.5 的模式质量乘以 1.05（上限 1.0）
  2. **交叉传播**：将高质量模式（quality > 0.8）复制到 general 领域，质量衰减 20%
  3. **指标计算**：生成综合智能分数

### 2.4 智能分数计算
```
pattern_score = min(100, short_count + long_count * 2)
quality_score = avg_quality * 40
intel_score = min(100, pattern_score * 60 / 100 + quality_score)
```

智能等级划分：
- learning: < 25%
- developing: 25-49%
- proficient: 50-74%
- expert: ≥ 75%

### 2.5 SONA 训练触发 (run_sona_training)
- **目的**：调用 agentic-flow 进行深度学习优化
- **命令**：`npx agentic-flow@alpha hooks intelligence`

## 3. 具体技术实现

### 3.1 数据库操作
- **数据库路径**：`.claude-flow/learning/patterns.db`
- **依赖工具**：sqlite3 命令行工具
- **操作表**：`short_term_patterns`, `long_term_patterns`

### 3.2 关键 SQL 操作

**质量提升：**
```sql
UPDATE short_term_patterns
SET quality = MIN(1.0, quality * 1.05)
WHERE quality > 0.5
```

**交叉传播：**
```sql
INSERT OR IGNORE INTO short_term_patterns (strategy, domain, quality, source)
SELECT strategy, 'general', quality * 0.8, 'cross-pollinated'
FROM short_term_patterns
WHERE quality > 0.8
LIMIT 10
```

### 3.3 输出格式
生成 `learning.json` 文件，包含：
- timestamp: ISO 格式时间戳
- patterns: 短期/长期模式数量、平均质量
- routing: 路由准确率
- intelligence: 智能分数和等级
- sona: 适应时间和微 LoRA 状态

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude-flow/learning/patterns.db` | SQLite 模式数据库 |
| `.claude-flow/metrics/learning.json` | 学习指标输出 |
| `.claude-flow/metrics/.optimizer-last-run` | 节流时间戳 |

### 4.2 CLI 接口
```bash
./learning-optimizer.sh [run|check|force|sona|status]
```

- `run/optimize`: 立即执行优化
- `check`: 检查节流条件后执行（默认）
- `force`: 忽略节流强制执行
- `sona`: 触发 SONA 训练
- `status`: 显示当前学习状态

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| sqlite3 | 数据库操作 | 是 |
| jq | JSON 解析（status 命令） | 否 |
| bc | 浮点计算 | 否 |
| agentic-flow@alpha | SONA 训练 | 否 |

### 5.2 调用方
- `worker-manager.sh`: 作为后台 worker 定期调度（30分钟间隔）
- 用户/CI: 手动执行优化

### 5.3 被调用方
- 无直接下游调用

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **数据库不存在时的静默失败**
   - 现状：检查到数据库不存在时直接返回 0，无错误提示
   - 风险：用户可能误以为优化成功执行

2. **SQL 注入风险**
   - 现状：SQL 语句硬编码，无外部输入
   - 风险：低（无用户输入直接拼接到 SQL）

3. **浮点计算依赖 bc**
   - 现状：`quality_score` 计算使用 bc
   - 风险：bc 不存在时返回 0，可能导致智能分数计算不准确

4. **SONA 训练失败静默**
   - 现状：`npx agentic-flow@alpha` 失败时 `|| true`
   - 风险：训练失败无感知

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| patterns.db 不存在 | 输出 "No patterns to optimize"，正常退出 |
| sqlite3 未安装 | 输出 "No patterns to optimize"，正常退出 |
| 无短期模式 | 路由准确率返回 0，智能分数基于长期模式 |
| 总模式数为 0 | 除零保护，返回 0 |

### 6.3 改进建议

1. **增强错误报告**
   ```bash
   # 建议添加详细错误分类
   if [ ! -f "$PATTERNS_DB" ]; then
     echo "[WARN] Database not found at $PATTERNS_DB"
     return 0
   fi
   if ! command -v sqlite3 &>/dev/null; then
     echo "[ERROR] sqlite3 not installed"
     return 1
   fi
   ```

2. **添加模式质量分布统计**
   - 当前仅输出平均质量
   - 建议添加质量分布直方图（0-0.2, 0.2-0.4, ...）

3. **优化交叉传播策略**
   - 当前固定复制前10个高质量模式
   - 建议按领域需求动态选择目标领域

4. **添加优化历史记录**
   - 记录每次优化的改进幅度
   - 便于追踪学习进展

5. **SONA 训练结果反馈**
   - 捕获并记录 SONA 训练输出
   - 将训练结果整合到 learning.json
