# Learning Hooks 深度研究

## 场景与职责

`learning-hooks.sh` 是 Claude Flow V3 的学习系统集成钩子，负责在会话生命周期中协调学习服务的初始化和数据整合。该脚本作为 bash 前端，与 Node.js 实现的 `learning-service.mjs` 配合，提供模式存储、搜索和会话管理功能。

**核心职责：**
- 会话开始时初始化学习服务
- 会话结束时导出和整合学习数据
- 存储新的学习模式
- 搜索相似模式
- 运行 HNSW 性能基准测试
- 获取学习统计信息

## 功能点目的

### 1. 会话开始 (session_start)
**目的：** 为新会话准备学习服务环境
**流程：**
1. 生成会话 ID(格式: `session_YYYYMMDD_HHMMSS_PID`)
2. 检查并安装 `better-sqlite3` 依赖
3. 调用 `learning-service.mjs init <session_id>`
4. 解析并显示短/长期模式数量
5. 保存会话 ID 供后续钩子使用
6. 更新 `learning-status.json` 指标文件

### 2. 会话结束 (session_end)
**目的：** 持久化会话学习数据并清理
**流程：**
1. 读取当前会话 ID
2. 导出会话数据到 JSON
3. 执行数据整合(去重、剪枝)
4. 获取最终统计信息
5. 清理会话 ID 文件

### 3. 模式存储 (store_pattern)
**目的：** 将新策略/模式持久化到学习系统
**参数：**
- `strategy`: 模式内容
- `domain`: 领域分类(默认 general)
- `quality`: 质量分数(默认 0.7)

### 4. 模式搜索 (search_patterns)
**目的：** 检索与查询相似的学习模式
**参数：**
- `query`: 搜索查询
- `k`: 返回结果数量(默认 3)

### 5. 基准测试 (run_benchmark)
**目的：** 评估 HNSW 索引性能
**输出：**
- 平均搜索时间
- P95 搜索时间
- 预估性能提升

## 具体技术实现

### 关键流程

```bash
# 会话开始流程
session_start(session_id)
  ├─ 生成 session_id (如未提供)
  ├─ 检查 better-sqlite3
  │   └─ npm list better-sqlite3 || npm install better-sqlite3
  ├─ node learning-service.mjs init "$session_id"
  │   └─ 返回 JSON: {sessionId, shortTermPatterns, longTermPatterns}
  ├─ 解析 JSON 输出
  │   └─ grep -o '"shortTermPatterns":[0-9]*' | cut -d: -f2
  ├─ 保存 session_id 到文件
  │   └─ echo "$session_id" > "$LEARNING_DIR/current-session-id"
  └─ 更新 learning-status.json

# 会话结束流程
session_end()
  ├─ 读取 current-session-id
  ├─ node learning-service.mjs export
  │   └─ 保存到 session-export-<timestamp>.json
  ├─ node learning-service.mjs consolidate
  │   └─ 返回: {duplicatesRemoved, patternsProned, durationMs}
  ├─ node learning-service.mjs stats
  │   └─ 保存到 learning-final-stats.json
  └─ 删除 current-session-id
```

### 目录结构

```
.claude-flow/
├── learning/
│   ├── current-session-id          # 当前会话标识
│   ├── patterns.db                 # SQLite 数据库
│   ├── session-export-*.json       # 会话导出文件
│   └── ...
└── metrics/
    ├── learning-status.json        # 实时状态
    └── learning-final-stats.json   # 最终统计
```

### 核心命令

| 命令 | 用途 |
|------|------|
| `npm list better-sqlite3` | 检查依赖 |
| `npm install better-sqlite3` | 安装依赖 |
| `node learning-service.mjs init <id>` | 初始化会话 |
| `node learning-service.mjs export` | 导出数据 |
| `node learning-service.mjs consolidate` | 整合数据 |
| `node learning-service.mjs stats` | 获取统计 |
| `node learning-service.mjs store <strategy> <domain>` | 存储模式 |
| `node learning-service.mjs search <query> <k>` | 搜索模式 |
| `node learning-service.mjs benchmark` | 性能测试 |

### 会话 ID 生成

```bash
generate_session_id() {
  echo "session_$(date +%Y%m%d_%H%M%S)_$$"
  # 格式: session_20240130_143022_12345
  # 组成部分:
  # - 日期: %Y%m%d (20240130)
  # - 时间: %H%M%S (143022)
  # - PID: $$ (当前 shell 进程ID)
}
```

### JSON 解析

```bash
# 使用 grep + cut 提取 JSON 字段
short_term=$(echo "$init_result" | grep -o '"shortTermPatterns":[0-9]*' | cut -d: -f2)

# 示例输出提取
# 输入: {"sessionId":"session_...","shortTermPatterns":5,"longTermPatterns":10}
# 输出: 5
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/learning-hooks.sh`
- **服务脚本：** `.claude/helpers/learning-service.mjs`
- **学习目录：** `.claude-flow/learning/`
- **指标目录：** `.claude-flow/metrics/`

### 调用关系
```
Claude Code Session Lifecycle:
  SessionStart: learning-hooks.sh session-start
  SessionEnd: learning-hooks.sh session-end

Manual Usage:
  learning-hooks.sh session-start [id]
  learning-hooks.sh session-end
  learning-hooks.sh store <strategy> [domain] [quality]
  learning-hooks.sh search <query> [k]
  learning-hooks.sh benchmark
  learning-hooks.sh stats

Integration:
  hook-handler.cjs ──可能调用──> learning-hooks.sh
  auto-memory-hook.mjs ──相关功能──> learning-service.mjs
```

### 依赖服务
- `learning-service.mjs` - 核心学习服务实现

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `bash` | 脚本执行环境 | 是 |
| `node` | 执行 learning-service | 是 |
| `npm` | 包管理 | 是(首次运行) |
| `date` | 时间戳生成 | 是 |
| `grep` | JSON 解析 | 是 |
| `cut` | 字段提取 | 是 |

### Node.js 依赖
| 包 | 用途 |
|----|------|
| `better-sqlite3` | SQLite 数据库访问 |
| `sql.js` | 备用 SQLite 实现 |

### 被依赖方
- Claude Code 会话钩子
- 手动学习管理

## 风险、边界与改进建议

### 已知风险

1. **npm 安装延迟**
   - 首次运行需要安装 better-sqlite3
   - 可能耗时数十秒
   - **缓解：** 预安装或延长超时

2. **JSON 解析脆弱**
   - 使用 grep/cut 解析 JSON 不可靠
   - 格式变化会导致解析失败
   - **缓解：** 使用 `jq` 或 Node.js 解析

3. **会话 ID 冲突**
   - 同一秒内启动多个会话可能产生相同 ID
   - **缓解：** 添加随机后缀

4. **错误处理不完整**
   - 部分错误仅显示警告，继续执行
   - 可能导致数据不一致

### 边界条件

| 场景 | 行为 |
|------|------|
| better-sqlite3 安装失败 | 显示警告，继续尝试初始化 |
| 学习服务初始化失败 | 显示警告，返回 1 |
| 无当前会话 ID | session_end 继续执行(空值) |
| 导出失败 | 显示警告，继续整合 |
| 整合失败 | 显示警告，继续获取统计 |

### 改进建议

1. **可靠 JSON 解析**
   ```bash
   # 使用 jq 替代 grep
   if command -v jq &> /dev/null; then
     short_term=$(echo "$init_result" | jq -r '.shortTermPatterns')
   else
     # 回退到 grep
   fi
   ```

2. **唯一会话 ID**
   ```bash
   generate_session_id() {
     echo "session_$(date +%Y%m%d_%H%M%S)_$$_$RANDOM"
   }
   ```

3. **重试机制**
   ```bash
   # npm 安装重试
   for i in {1..3}; do
     npm install ... && break
     sleep 1
   done
   ```

4. **事务性会话结束**
   ```bash
   session_end() {
     local temp_dir="$LEARNING_DIR/.session-end-$$"
     mkdir -p "$temp_dir"
     
     # 所有操作在 temp_dir 进行
     # 成功后原子性移动
     # 失败时回滚
   }
   ```

5. **配置化路径**
   ```bash
   LEARNING_DIR="${CLaude_FLOW_LEARNING_DIR:-$PROJECT_ROOT/.claude-flow/learning}"
   ```

6. **详细日志**
   ```bash
   log() { 
     echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$LEARNING_DIR/hooks.log"
   }
   ```

### 性能特征

- **session_start：** ~500ms-5s (取决于 npm 安装)
- **session_end：** ~200-1000ms
- **store/search：** ~50-200ms
- **benchmark：** ~1-5s

### 使用示例

```bash
# 初始化学习会话
./learning-hooks.sh session-start

# 存储新模式
./learning-hooks.sh store "Fix race condition in async code" "concurrency" 0.8

# 搜索相似模式
./learning-hooks.sh search "async bug" 5

# 运行性能基准
./learning-hooks.sh benchmark

# 查看统计
./learning-hooks.sh stats | jq

# 结束会话并整合
./learning-hooks.sh session-end
```
