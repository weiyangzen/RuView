# Guidance Hooks (Full) 深度研究

## 场景与职责

`guidance-hooks.sh` 是 Claude Flow V3 的完整引导钩子实现，为 Claude Code 操作提供本地化的上下文指导和路由决策。与极简的 `guidance-hook.sh` 不同，该脚本不依赖外部 agentic-flow 包，独立实现所有检查逻辑。

**核心职责：**
- 编辑前安全检查(pre-edit)：识别敏感文件、V3 模块
- 编辑后记录(post-edit)：记录编辑历史
- 命令前验证(pre-command)：检测危险命令
- 智能路由(route)：基于关键词的任务路由
- 会话上下文提供(session-context)：输出 V3 开发规范

## 功能点目的

### 1. 编辑前检查 (pre-edit)
**目的：** 在修改文件前提供安全警告和架构提示
**检查规则：**
| 模式 | 警告 |
|------|------|
| `config\|secret\|credential\|password\|key\|auth` | Security-sensitive file |
| `^v3/` | V3 module - follow ADR guidelines |

### 2. 编辑后记录 (post-edit)
**目的：** 维护编辑历史日志
**输出：** `.claude-flow/edit-history.log`
**格式：** `ISO8601 edit <filepath>`

### 3. 命令前验证 (pre-command)
**目的：** 阻止或警告危险操作
**危险模式：**
- `rm -rf` - 递归强制删除
- `sudo` - 特权提升
- `chmod 777` - 完全开放权限

### 4. 智能路由 (route)
**目的：** 基于任务描述推荐专业代理
**路由规则：**
| 关键词 | 路由目标 |
|--------|----------|
| security, CVE, vulnerability | security-architect |
| memory, AgentDB, HNSW, vector | memory-specialist |
| performance, optimize, benchmark | performance-engineer |
| test, TDD, spec | test-architect |

### 5. 会话上下文 (session-context)
**目的：** 为 Claude Code 提供 V3 开发的背景知识
**包含内容：**
- 架构：DDD + 15 个 @claude-flow 模块
- 优先级：安全优先(CVE-1/2/3 修复)
- 性能目标：HNSW 150x-12,500x 加速等
- 活动模式：TDD London School、事件溯源
- 代码质量规则：文件<500行、无硬编码密钥等

## 具体技术实现

### 关键流程

```bash
# 命令分发
case "$COMMAND" in
  pre-edit)
    # 检查文件路径模式
    [[ "$FILE_PATH" =~ (config|secret|...) ]] && echo "[Guidance] Security-sensitive"
    [[ "$FILE_PATH" =~ ^v3/ ]] && echo "[Guidance] V3 module"
    ;;
  
  post-edit)
    # 追加到日志
    echo "$(date -Iseconds) edit $FILE_PATH" >> "$CACHE_DIR/edit-history.log"
    ;;
  
  pre-command)
    # 检查危险命令
    [[ "$COMMAND_STR" =~ (rm -rf|sudo|chmod 777) ]] && echo "[Guidance] High-risk"
    ;;
  
  route)
    # 关键词匹配路由
    [[ "$TASK" =~ (security|CVE|...) ]] && echo "[Route] security-architect"
    ...
    ;;
  
  session-context)
    # 输出 V3 上下文文档
    cat << 'EOF'
## V3 Development Context
...
EOF
    ;;
esac
```

### 正则表达式模式

```bash
# 安全敏感文件
(config|secret|credential|password|key|auth)

# V3 模块路径
^v3/

# 危险命令
(rm -rf|sudo|chmod 777)

# 路由关键词
(security|CVE|vulnerability)
(memory|AgentDB|HNSW|vector)
(performance|optimize|benchmark)
(test|TDD|spec)
```

### 输出格式

```bash
# 颜色代码
CYAN='\033[0;36m'    # 信息
GREEN='\033[0;32m'   # 成功
YELLOW='\033[1;33m'  # 警告
RED='\033[0;31m'     # 危险
DIM='\033[2m'        # 次要
RESET='\033[0m'      # 重置

# 输出示例
# [Guidance] Security-sensitive file
# [Route] security-architect
# [Guidance] High-risk command
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/guidance-hooks.sh`
- **日志文件：** `.claude-flow/edit-history.log`
- **缓存目录：** `.claude-flow/`

### 调用关系
```
Claude Code Hooks (settings.json):
  PreEdit: guidance-hooks.sh pre-edit <filepath>
  PostEdit: guidance-hooks.sh post-edit <filepath>
  PreCommand: guidance-hooks.sh pre-command <command>
  SessionStart: guidance-hooks.sh session-context

Manual Usage:
  ./guidance-hooks.sh route "task description"
  ./guidance-hooks.sh session-context
```

### 对比 guidance-hook.sh
| 特性 | guidance-hooks.sh | guidance-hook.sh |
|------|-------------------|------------------|
| 依赖 | 仅 bash | agentic-flow@alpha |
| 离线可用 | 是 | 否(需网络) |
| 功能完整度 | 高 | 低 |
| 性能 | 快(<100ms) | 慢(需 npx) |
| 可定制性 | 高(本地修改) | 低(依赖外部包) |

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `bash` | 脚本执行环境 | 是 |
| `date` | ISO8601 时间戳 | 是 |
| `mkdir` | 目录创建 | 是 |

### 被依赖方
- Claude Code `settings.json` 钩子配置
- 其他需要路由决策的脚本
- 开发者手动查询会话上下文

## 风险、边界与改进建议

### 已知风险

1. **正则表达式误匹配**
   - 简单关键词匹配可能误触发
   - 例如 "key" 可能匹配 "monkey"
   - **缓解：** 使用单词边界 `\bkey\b`

2. **路由规则静态**
   - 路由规则硬编码，无法动态更新
   - **缓解：** 从配置文件加载规则

3. **无学习机制**
   - 不记录路由决策的效果
   - **缓解：** 集成 intelligence.cjs 的反馈机制

4. **编辑历史无限增长**
   - `edit-history.log` 无大小限制
   - **缓解：** 添加轮转机制

### 边界条件

| 场景 | 行为 |
|------|------|
| 无参数 | 默认执行 help(但未实现)，静默退出 |
| 未知命令 | 静默退出(exit 0) |
| 空文件路径 | 条件判断失败，无输出 |
| 日志文件不存在 | 自动创建目录和文件 |
| 目录不可写 | 编辑记录失败(静默) |

### 改进建议

1. **精确匹配**
   ```bash
   # 使用单词边界
   if [[ "$FILE_PATH" =~ \b(config|secret|credential)\b ]]; then
     echo -e "${YELLOW}[Guidance] Security-sensitive file${RESET}"
   fi
   ```

2. **配置化路由**
   ```bash
   # 从文件加载路由规则
   ROUTES_FILE=".claude-flow/routes.conf"
   if [ -f "$ROUTES_FILE" ]; then
     while IFS='=' read -r pattern agent; do
       [[ "$TASK" =~ $pattern ]] && echo "[Route] $agent"
     done < "$ROUTES_FILE"
   fi
   ```

3. **日志轮转**
   ```bash
   # 限制日志大小
   LOG_FILE="$CACHE_DIR/edit-history.log"
   if [ -f "$LOG_FILE" ] && [ $(wc -l < "$LOG_FILE") -gt 1000 ]; then
     tail -n 500 "$LOG_FILE" > "$LOG_FILE.tmp"
     mv "$LOG_FILE.tmp" "$LOG_FILE"
   fi
   ```

4. **集成 Intelligence**
   ```bash
   # 路由时查询 intelligence 层
   if [ -f "$SCRIPT_DIR/intelligence.cjs" ]; then
     context=$(node "$SCRIPT_DIR/intelligence.cjs" getContext "$TASK" 2>/dev/null)
     [ -n "$context" ] && echo "$context"
   fi
   ```

5. **扩展钩子**
   ```bash
   # 添加更多生命周期钩子
   pre-task)
     # 任务开始前的准备
     ;;
   post-task)
     # 任务结束后的清理
     ;;
   user-prompt)
     # 用户输入处理
     ;;
   ```

6. **帮助信息**
   ```bash
   help|--help|-h)
     cat << 'EOF'
   Guidance Hooks for Claude Flow V3
   
   Usage: $0 <command> [args]
   
   Commands:
     pre-edit <filepath>      Check file before editing
     post-edit <filepath>     Record edit after completion
     pre-command <command>    Validate command safety
     route <task>             Route task to optimal agent
     session-context          Output V3 development context
   EOF
     ;;
   ```

### 性能特征

- **执行时间：** <50ms (纯 bash，无外部调用)
- **内存占用：** 极低(<1MB)
- **磁盘 I/O：** 仅 post-edit 写入日志
- **网络依赖：** 无

### 使用示例

```bash
# 编辑前检查
./guidance-hooks.sh pre-edit "src/config/secrets.ts"
# 输出: [Guidance] Security-sensitive file

# 任务路由
./guidance-hooks.sh route "Fix CVE-2024-1234"
# 输出: [Route] security-architect

# 获取会话上下文
./guidance-hooks.sh session-context
# 输出完整的 V3 开发规范

# 查看编辑历史
cat .claude-flow/edit-history.log
```
