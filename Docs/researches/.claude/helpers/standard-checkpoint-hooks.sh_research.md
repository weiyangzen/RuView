# standard-checkpoint-hooks.sh 深度研究文档

## 1. 场景与职责

`standard-checkpoint-hooks.sh` 是 Claude Flow 的标准检查点钩子脚本，为 Claude Code 的 `settings.json` 提供 Git 集成的检查点功能。在编辑前、编辑后、任务执行和会话结束时自动创建代码检查点。

**核心职责：**
- 编辑前检查点（pre-edit）：创建 stash + branch 检查点
- 编辑后检查点（post-edit）：提交修改并打标签
- 任务检查点（task）：任务开始时的状态记录
- 会话结束检查点（session-end）：会话总结和最终检查点

## 2. 功能点目的

### 2.1 编辑前检查点 (pre_edit_checkpoint)
- **目的**：在文件修改前保存原始状态
- **操作**：
  1. 暂存所有更改 (`git stash push`)
  2. 创建检查点分支 (`checkpoint/pre-edit-YYYYMMDD-HHMMSS`)
  3. 保存元数据到 `.claude/checkpoints/`
  4. 恢复工作目录 (`git stash pop`)

### 2.2 编辑后检查点 (post_edit_checkpoint)
- **目的**：保存文件修改后的状态
- **操作**：
  1. 检查文件是否已跟踪（未跟踪则添加）
  2. 检查是否有实际修改
  3. 提交修改（含详细提交信息）
  4. 创建带注释的标签
  5. 保存元数据和 diff 统计

### 2.3 任务检查点 (task_checkpoint)
- **目的**：记录任务开始时的状态
- **操作**：
  1. 提交当前状态
  2. 保存任务元数据（检查点名称、任务描述、提交哈希）

### 2.4 会话结束检查点 (session_end_checkpoint)
- **目的**：会话结束时的总结和归档
- **输出**：
  - 检查点列表（最近24小时）
  - 修改文件列表
  - 最近检查点提交
  - 回滚指令

## 3. 具体技术实现

### 3.1 输入解析
```bash
# 支持 JSON 和普通字符串两种输入
if echo "$tool_input" | jq -e . >/dev/null 2>&1; then
    local file=$(echo "$tool_input" | jq -r '.file_path // empty')
else
    local file="$tool_input"
fi
```

### 3.2 编辑前检查点实现
```bash
pre_edit_checkpoint() {
    local file="$1"
    
    local checkpoint_branch="checkpoint/pre-edit-$(date +%Y%m%d-%H%M%S)"
    local current_branch=$(git branch --show-current)
    
    # 创建检查点
    git add -A
    git stash push -m "Pre-edit checkpoint for $file" >/dev/null 2>&1
    git branch "$checkpoint_branch"
    
    # 存储元数据
    mkdir -p .claude/checkpoints
    cat > ".claude/checkpoints/$(date +%s).json" <<EOF
{
  "branch": "$checkpoint_branch",
  "file": "$file",
  "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "type": "pre-edit",
  "original_branch": "$current_branch"
}
EOF
    
    # 恢复工作目录
    git stash pop --quiet >/dev/null 2>&1 || true
}
```

### 3.3 编辑后检查点实现
```bash
post_edit_checkpoint() {
    local file="$1"
    
    # 检查文件是否已跟踪
    if ! git ls-files --error-unmatch "$file" >/dev/null 2>&1; then
        git add "$file"
    fi
    
    # 检查是否有修改
    if git diff --cached --quiet "$file" 2>/dev/null && \
       git diff --quiet "$file" 2>/dev/null; then
        echo "ℹ️  No changes to checkpoint for $file"
        return
    fi
    
    local tag_name="checkpoint-$(date +%Y%m%d-%H%M%S)"
    local current_branch=$(git branch --show-current)
    
    # 提交修改
    git add "$file"
    git commit -m "🔖 Checkpoint: Edit $file

Automatic checkpoint created by Claude
- File: $file
- Branch: $current_branch
- Timestamp: $(date -u +%Y-%m-%dT%H:%M:%SZ)

[Auto-checkpoint]" --quiet
    
    # 创建标签
    git tag -a "$tag_name" -m "Checkpoint after editing $file"
    
    # 保存元数据
    local diff_stats=$(git diff HEAD~1 --stat | tr '\n' ' ' | sed 's/"/\\"/g')
    cat > ".claude/checkpoints/$(date +%s).json" <<EOF
{
  "tag": "$tag_name",
  "file": "$file",
  "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "type": "post-edit",
  "branch": "$current_branch",
  "diff_summary": "$diff_stats"
}
EOF
}
```

### 3.4 会话总结生成
```bash
cat > "$summary_file" <<EOF
# Session Summary - $(date +'%Y-%m-%d %H:%M:%S')

## Checkpoints Created
$(find .claude/checkpoints -name '*.json' -mtime -1 -exec basename {} \; | sort)

## Files Modified
$(git diff --name-only $(git log --format=%H -n 1 --before="1 hour ago" 2>/dev/null) 2>/dev/null || echo "No files tracked")

## Recent Commits
$(git log --oneline -10 --grep="Checkpoint" || echo "No checkpoint commits")

## Rollback Instructions
To rollback to a specific checkpoint:
\`\`\`bash
# List all checkpoints
git tag -l 'checkpoint-*' | sort -r

# Rollback to a checkpoint
git checkout checkpoint-YYYYMMDD-HHMMSS

# Or reset to a checkpoint (destructive)
git reset --hard checkpoint-YYYYMMDD-HHMMSS
\`\`\`
EOF
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude/checkpoints/` | 检查点元数据存储 |
| `.claude/checkpoints/*.json` | 单个检查点记录 |
| `.claude/checkpoints/summary-*.md` | 会话总结 |

### 4.2 CLI 接口
```bash
./standard-checkpoint-hooks.sh <command> [input]
```

| 命令 | 功能 | 示例 |
|------|------|------|
| pre-edit | 编辑前检查点 | `pre-edit '{"file_path":"src/index.ts"}'` |
| post-edit | 编辑后检查点 | `post-edit 'src/index.ts'` |
| task | 任务检查点 | `task "Implement feature"` |
| session-end | 会话结束 | `session-end` |

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| git | 版本控制操作 | 是 |
| jq | JSON 解析 | 否（输入为 JSON 时） |
| date | 时间戳 | 是 |
| find | 文件查找 | 是 |

### 5.2 调用方
- Claude Code `settings.json` 钩子配置
- 用户：手动创建检查点

### 5.3 被调用方
- Git：分支、标签、提交操作

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **Git 仓库必需**
   - 现状：假设在 Git 仓库中运行
   - 风险：非 Git 目录执行会失败

2. **stash 冲突**
   - 现状：`stash pop` 可能失败
   - 处理：`|| true` 静默忽略
   - 风险：工作目录可能未恢复

3. **标签名冲突**
   - 现状：基于时间戳命名
   - 风险：同一秒内多次编辑可能冲突

4. **元数据目录未清理**
   - 现状：JSON 文件累积
   - 风险：长期运行后目录臃肿

5. **无权限检查**
   - 现状：不检查 Git 写权限
   - 风险：只读仓库操作失败

6. **diff 统计转义不完整**
   - 现状：简单的 `"` 转义
   - 风险：特殊字符破坏 JSON

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 非 Git 目录 | 所有 Git 命令失败 |
| 文件无修改 | post-edit 跳过提交 |
| 文件未跟踪 | post-edit 自动添加 |
| 提交失败 | 标签不创建，输出提示 |
| 无检查点历史 | 总结中显示 "No files tracked" |

### 6.3 改进建议

1. **Git 仓库检测**
   ```bash
   if ! git rev-parse --git-dir >/dev/null 2>&1; then
     echo "⚠️  Not a git repository, skipping checkpoint"
     exit 0
   fi
   ```

2. **原子性标签创建**
   ```bash
   # 使用更精确的时间戳 + 随机数
   local tag_name="checkpoint-$(date +%Y%m%d-%H%M%S)-$(head -c 4 /dev/urandom | xxd -p)"
   ```

3. **元数据清理策略**
   ```bash
   # 保留最近 100 个检查点
   ls -t .claude/checkpoints/*.json | tail -n +101 | xargs rm -f
   ```

4. **JSON 安全转义**
   ```bash
   # 使用 jq 安全转义
   local diff_stats=$(git diff HEAD~1 --stat | jq -Rs '.[:-1]')
   ```

5. **检查点验证**
   ```bash
   # 验证标签创建成功
   if ! git tag -l "$tag_name" | grep -q "$tag_name"; then
     echo "❌ Failed to create checkpoint tag"
     return 1
   fi
   ```

6. **增量检查点（避免重复提交）**
   ```bash
   # 检查上次提交是否也是检查点且未修改
   if git log -1 --pretty=%B | grep -q "\[Auto-checkpoint\]" && \
      git diff --cached --quiet; then
     echo "ℹ️  No new changes since last checkpoint"
     return 0
   fi
   ```

7. **检查点压缩**
   ```bash
   # 将多个连续编辑检查点压缩为单个提交
   squash_checkpoints() {
     local last_checkpoint=$(git log --oneline --grep="Checkpoint" -1 | cut -d' ' -f1)
     git reset --soft "$last_checkpoint"
     git commit --amend -m "🔖 Checkpoint: Multiple edits"
   }
   ```

8. **远程同步选项**
   ```bash
   # 可选推送检查点到远程
   if [ "${CHECKPOINT_PUSH_REMOTE:-false}" = "true" ]; then
     git push origin "$tag_name"
   fi
   ```
