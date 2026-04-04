# learning-service.mjs 深度研究文档

## 1. 场景与职责

`learning-service.mjs` 是 Claude Flow V3 的持久化学习服务核心模块，实现了 ReasoningBank 与 AgentDB 的集成，提供基于 HNSW 索引和 ONNX 嵌入的模式存储与检索能力。

**核心职责：**
- 持久化模式存储（短期/长期记忆分层）
- HNSW 向量索引实现 150x-12,500x 搜索加速
- ONNX 嵌入生成（通过 agentic-flow@alpha）
- 模式生命周期管理（存储、检索、晋升、合并）
- 会话级模式加载和整合

**性能目标：**
- 模式搜索：< 1ms（HNSW）
- 嵌入生成：< 10ms（ONNX）
- 模式存储：< 5ms

## 2. 功能点目的

### 2.1 HNSW 索引 (HNSWIndex 类)
- **目的**：实现高效的近似最近邻搜索
- **参数**：
  - M: 16（每层最大连接数）
  - efConstruction: 200（构建时准确度）
  - efSearch: 100（搜索时准确度）
  - metric: cosine（余弦相似度）

### 2.2 嵌入服务 (EmbeddingService 类)
- **目的**：将文本策略转换为向量表示
- **模型**：all-MiniLM-L6-v2（384维）
- **回退机制**：哈希-based 确定性嵌入
- **缓存**：LRU 缓存（最大1000条）

### 2.3 学习服务 (LearningService 类)
- **目的**：协调模式存储、检索和优化
- **分层存储**：
  - 短期模式：会话级，24小时过期
  - 长期模式：持久化，质量阈值晋升

### 2.4 模式晋升机制
- **条件**：usage_count ≥ 3 且 quality ≥ 0.6
- **过程**：从 short_term_patterns 迁移到 long_term_patterns
- **ID 转换**：`lt_${patternId}`

## 3. 具体技术实现

### 3.1 数据库 Schema

**short_term_patterns 表：**
```sql
CREATE TABLE short_term_patterns (
  id TEXT PRIMARY KEY,
  strategy TEXT NOT NULL,
  domain TEXT DEFAULT 'general',
  embedding BLOB NOT NULL,
  quality REAL DEFAULT 0.5,
  usage_count INTEGER DEFAULT 0,
  success_count INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  session_id TEXT,
  trajectory_id TEXT,
  metadata TEXT
);
```

**long_term_patterns 表：**
- 增加 `promoted_at`, `source_pattern_id`, `quality_history` 字段
- 记录晋升历史和质量变化

**trajectories 表：**
- 存储学习轨迹（session、domain、steps、verdict）
- 支持 ReasoningBank 集成

### 3.2 HNSW 实现细节

**图结构：**
```javascript
{
  vectors: Map<vectorId, Float32Array>,      // 向量存储
  idToVector: Map<patternId, vectorId>,      // 模式ID到向量ID映射
  vectorToId: Map<vectorId, patternId>,      // 反向映射
  layers: [Map<vectorId, Set<neighborId>>],  // 多层图结构
  entryPoint: vectorId,                      // 入口点
  maxLevel: number                           // 最大层数
}
```

**搜索算法：**
1. 从 entryPoint 开始贪婪搜索
2. 维护候选集和已访问集
3. 迭代探索邻居直到无改进或达到 maxIterations
4. 按距离排序返回 top-k

### 3.3 嵌入生成算法

**ONNX 路径（首选）：**
```javascript
const agenticFlowPath = join(PROJECT_ROOT, 
  'node_modules/agentic-flow/dist/embeddings/optimized-embedder.js');
const { getOptimizedEmbedder } = await import(agenticFlowPath);
```

**哈希回退（确定性）：**
```javascript
// 基于字符编码和位置的哈希
for (let i = 0; i < embedding.length; i++) {
  let hash = 0;
  for (let j = 0; j < normalized.length; j++) {
    hash = ((hash << 5) - hash + normalized.charCodeAt(j) * (i + 1)) | 0;
  }
  embedding[i] = (Math.sin(hash) + 1) / 2;
}
// L2 归一化
```

### 3.4 模式去重
- **阈值**：0.95 余弦相似度
- **策略**：更新现有模式而非创建新条目
- **质量更新**：加权平均

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude-flow/learning/patterns.db` | SQLite 数据库 |
| `.claude-flow/learning/learning-metrics.json` | 指标文件 |
| `node_modules/agentic-flow/dist/embeddings/optimized-embedder.js` | ONNX 嵌入器 |

### 4.2 CLI 接口
```bash
node learning-service.mjs <command> [args]
```

| 命令 | 功能 |
|------|------|
| init [sessionId] | 初始化服务 |
| store <strategy> [domain] | 存储模式 |
| search <query> [k] | 搜索相似模式 |
| consolidate | 整合和清理模式 |
| export | 导出会话数据 |
| stats | 获取统计信息 |
| benchmark | HNSW 性能测试 |

### 4.3 程序导出
```javascript
export { LearningService, HNSWIndex, EmbeddingService, CONFIG };
```

## 5. 依赖与外部交互

### 5.1 外部依赖
| 包名 | 用途 | 版本要求 |
|------|------|----------|
| better-sqlite3 | SQLite 数据库 | ^8.x |
| sql.js | 备选 SQLite（浏览器环境） | - |
| agentic-flow | ONNX 嵌入 | @alpha |

### 5.2 调用方
- `learning-hooks.sh`: 会话生命周期集成
- `learning-optimizer.sh`: 定期优化
- `pattern-consolidator.sh`: 模式整合
- 其他服务：直接 import 使用

### 5.3 被调用方
- `agentic-flow@alpha`: 嵌入生成
- SQLite: 数据持久化

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **字节对齐问题**
   - 位置：`_bufferToFloat32Array` 方法
   - 问题：SQLite Buffer 可能不是 4 字节对齐
   - 解决：手动复制到 Uint8Array 再创建 Float32Array

2. **HNSW 单层实现简化**
   - 现状：仅实现单层图（layers[0]）
   - 风险：高维数据搜索效率可能不如完整 HNSW
   - 影响：大数据集时搜索时间可能超过 1ms 目标

3. **嵌入服务初始化失败**
   - 现状：ONNX 失败时静默回退到哈希嵌入
   - 风险：语义相似性计算质量下降
   - 建议：添加降级警告日志

4. **长期模式去重 O(n²) 复杂度**
   - 位置：`consolidate()` 方法
   - 问题：双重循环比较所有长期模式
   - 风险：模式数量大时性能急剧下降

5. **内存泄漏风险**
   - 位置：HNSWIndex 的向量缓存
   - 现状：无自动清理机制
   - 建议：添加最大容量限制和 LRU 淘汰

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| agentic-flow 未安装 | 使用哈希回退嵌入 |
| patterns.db 损坏 | better-sqlite3 抛出异常 |
| 空查询搜索 | 返回空结果集 |
| 重复模式存储 | 更新 usage_count 和 quality |
| 短期模式超过 500 | 自动删除低质量模式 |

### 6.3 改进建议

1. **完整 HNSW 多层实现**
   ```javascript
   // 实现概率层选择
   _randomLevel() {
     let level = 0;
     while (Math.random() < 0.5 && level < this.maxLevel) {
       level++;
     }
     return level;
   }
   ```

2. **批量操作优化**
   - 当前：逐个插入模式
   - 建议：支持批量插入事务，减少磁盘 I/O

3. **增量索引更新**
   - 当前：整合时重建整个索引
   - 建议：支持单条删除/更新，避免全量重建

4. **相似度阈值自适应**
   - 当前：固定 0.95 去重阈值
   - 建议：根据领域动态调整

5. **模式质量预测**
   - 基于历史数据预测新模式潜在质量
   - 优先存储高预测质量模式

6. **分布式一致性**
   - 当前：单进程 SQLite
   - 未来：支持多进程/多节点共享

7. **查询缓存**
   - 缓存常见查询结果
   - 减少重复 HNSW 搜索
