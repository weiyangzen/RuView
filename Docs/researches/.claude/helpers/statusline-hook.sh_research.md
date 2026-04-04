# statusline-hook.sh 深度研究文档

## 1. 场景与职责

`statusline-hook.sh` 是 Claude Flow V3 的状态栏钩子脚本，为 shell 集成提供状态栏显示功能。它包装了 `statusline.cjs` 脚本，使其易于集成到各种 shell 环境（Bash、Zsh、Starship）。

**核心职责：**
- 提供状态栏函数定义
- 检测并调用 statusline.cjs
- 提供多种 shell 的集成示例

## 2. 功能点目的

### 2.1 状态栏函数 (claude_flow_statusline)
- **目的**：获取 Claude Flow 状态字符串
- **实现**：调用 `statusline.cjs` 脚本
- **容错**：失败时返回空字符串

### 2.2 Shell 集成示例
提供三种常见 shell 的集成方式：
- **Bash PS1**：提示符前缀显示
- **Zsh RPROMPT**：右侧提示符显示
- **Starship**：外部命令配置

## 3. 具体技术实现

### 3.1 函数定义
```bash
claude_flow_statusline() {
  local statusline_script="${CLAUDE_FLOW_DIR:-.claude}/helpers/statusline.cjs"
  if [ -f "$statusline_script" ]; then
    node "$statusline_script" 2>/dev/null || echo ""
  fi
}
```

### 3.2 环境变量
- `CLAUDE_FLOW_DIR`: 自定义 Claude Flow 目录路径
- 默认值：`.claude`

### 3.3 集成示例

**Bash PS1：**
```bash
export PS1='$(claude_flow_statusline) \n\$ '
```

**Zsh RPROMPT：**
```bash
export RPROMPT='$(claude_flow_statusline)'
```

**Starship (starship.toml)：**
```toml
[custom.claude_flow]
command = "node .claude/helpers/statusline.cjs 2>/dev/null"
when = "test -f .claude/helpers/statusline.cjs"
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude/helpers/statusline.cjs` | 实际状态栏生成脚本 |

### 4.2 依赖文件
`statusline.cjs` 功能：
- Git 信息获取（分支、修改状态）
- V3 进度显示
- Swarm 状态
- 安全审计状态
- 性能指标
- 系统资源使用

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| node | 执行 statusline.cjs | 是 |
| statusline.cjs | 状态生成 | 是 |

### 5.2 调用方
- 用户 shell 配置（.bashrc, .zshrc）
- Starship 配置

### 5.3 被调用方
- `statusline.cjs`: 实际状态生成

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **Node 执行延迟**
   - 现状：每次提示符都执行 Node
   - 风险：大型项目中可能有明显延迟
   - 现状缓解：`statusline.cjs` 已优化（无递归读取）

2. **路径依赖**
   - 现状：依赖相对路径 `.claude/helpers/`
   - 风险：从子目录启动 shell 时路径错误

3. **无缓存机制**
   - 现状：每次调用都重新生成
   - 风险：频繁提示符更新时 CPU 占用

4. **错误静默**
   - 现状：`2>/dev/null` 丢弃所有错误
   - 风险：调试困难

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| statusline.cjs 不存在 | 返回空字符串 |
| Node 未安装 | 返回空字符串 |
| 脚本执行失败 | 返回空字符串 |
| CLAUDE_FLOW_DIR 未设置 | 使用默认 `.claude` |

### 6.3 改进建议

1. **添加缓存机制**
   ```bash
   claude_flow_statusline() {
     local cache_file="/tmp/claude-flow-statusline-$$"
     local cache_max_age=5  # 5秒缓存
     
     if [ -f "$cache_file" ]; then
       local age=$(($(date +%s) - $(stat -c %Y "$cache_file" 2>/dev/null || stat -f %m "$cache_file")))
       if [ "$age" -lt "$cache_max_age" ]; then
         cat "$cache_file"
         return
       fi
     fi
     
     local output=$(node "$statusline_script" 2>/dev/null)
     echo "$output" > "$cache_file"
     echo "$output"
   }
   ```

2. **绝对路径解析**
   ```bash
   # 尝试多种路径定位
   find_statusline_script() {
     local paths=(
       "${CLAUDE_FLOW_DIR}/helpers/statusline.cjs"
       "$HOME/.claude/helpers/statusline.cjs"
       "$(git rev-parse --show-toplevel 2>/dev/null)/.claude/helpers/statusline.cjs"
       "$(pwd)/.claude/helpers/statusline.cjs"
     )
     for path in "${paths[@]}"; do
       [ -f "$path" ] && echo "$path" && return
     done
   }
   ```

3. **异步更新**
   ```bash
   # 后台更新缓存
   claude_flow_statusline_async() {
     local cache_file="/tmp/claude-flow-statusline-$$"
     (node "$statusline_script" > "$cache_file" 2>/dev/null &)
     [ -f "$cache_file" ] && cat "$cache_file"
   }
   ```

4. **错误日志**
   ```bash
   # 错误记录到文件而非丢弃
   local error_log="$HOME/.claude/logs/statusline-errors.log"
   output=$(node "$statusline_script" 2>>"$error_log") || true
   ```

5. **条件执行**
   ```bash
   # 仅在特定目录显示
   claude_flow_statusline() {
     # 检查是否在项目目录
     if [ ! -f ".claude/settings.json" ] && \
        [ ! -d ".claude-flow" ] && \
        [ ! -d ".git" ]; then
       return
     fi
     # ... 原有逻辑
   }
   ```

6. **简化模式**
   ```bash
   # 提供快速模式选项
   claude_flow_statusline() {
     if [ "${CLAUDE_FLOW_STATUSLINE_SIMPLE:-false}" = "true" ]; then
       # 仅显示基本信息
       echo "[CF]"
     else
       # 完整状态
       node "$statusline_script" 2>/dev/null
     fi
   }
   ```
