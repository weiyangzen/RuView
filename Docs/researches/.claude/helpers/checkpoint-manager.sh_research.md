# Checkpoint Manager 深度研究

## 场景与职责

`checkpoint-manager.sh` 是 Claude Flow V3 的检查点管理工具，提供基于 Git 标签和分支的代码状态快照、回滚和恢复能力。该脚本为开发会话提供"时光机"功能，允许开发者安全地实验代码，并在需要时精确回退到任意历史状态。

**核心职责：**
- 列出所有可用的检查点(Git 标签、分支、文件)
- 显示特定检查点的详细信息(提交、变更文件)
- 执行回滚操作(软回滚/硬回滚/分支回滚)
- 显示检查点之间的代码差异
- 清理过期检查点
- 显示会话摘要

## 功能点目的

### 1. 检查点列表 (list_checkpoints)
**目的：** 提供所有恢复点的统一视图
**包含：**
- Git 标签：匹配 `checkpoint-*`, `session-end-*`, `task-*` 模式
- 检查点分支：匹配 `checkpoint/` 前缀
- 检查点文件：`.claude/checkpoints/*.json`

### 2. 检查点详情 (show_checkpoint)
**目的：** 深入了解特定检查点的内容
**信息：**
- 检查点类型(标签/分支)
- 关联的 Git 提交哈希
- 提交时间和消息
- 变更文件列表

### 3. 回滚操作 (rollback_checkpoint)
**目的：** 恢复到历史状态，支持三种模式
**模式：**
- `--soft` (默认)：stash 当前变更，软重置到检查点
- `--hard`：强制重置，丢弃所有变更(破坏性)
- `--branch`：从检查点创建新分支，保留当前状态

### 4. 差异查看 (diff_checkpoint)
**目的：** 比较当前代码与检查点之间的差异
**用途：** 审查变更、确认回滚范围

### 5. 清理过期检查点 (clean_checkpoints)
**目的：** 防止检查点无限增长
**策略：**
- 删除超过 N 天的检查点文件(默认 7 天)
- 列出旧标签(需手动删除)

### 6. 会话摘要 (show_summary)
**目的：** 显示最近的会话总结
**来源：** `.claude/checkpoints/summary-*.md`

## 具体技术实现

### 关键流程

```bash
# 回滚流程
rollback_checkpoint(checkpoint_id, mode)
  ├─ 验证检查点存在性
  ├─ 创建备份标签 "backup-<timestamp>"
  ├─ 根据 mode 执行不同策略:
  │   ├─ --hard: git reset --hard <checkpoint>
  │   ├─ --branch: git checkout -b <new-branch> <checkpoint>
  │   └─ --soft: git stash + git reset --soft <checkpoint>
  └─ 输出回滚结果
```

### Git 操作命令

| 操作 | 命令 |
|------|------|
| 列出标签 | `git tag -l 'checkpoint-*' --sort=-creatordate` |
| 获取提交 | `git rev-list -n 1 <tag>` |
| 获取提交时间 | `git log -1 --format=%ai <tag>` |
| 获取变更文件 | `git diff-tree --no-commit-id --name-status -r <tag>` |
| 软回滚 | `git stash + git reset --soft` |
| 硬回滚 | `git reset --hard` |
| 分支回滚 | `git checkout -b <branch> <checkpoint>` |
| 创建备份 | `git tag <backup-name> -m "..."` |

### 目录结构

```
.claude/
├── checkpoints/
│   ├── checkpoint-<timestamp>.json
│   ├── summary-<timestamp>.md
│   └── ...
└── backups/
    └── (备份相关文件)
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/checkpoint-manager.sh`
- **检查点目录：** `.claude/checkpoints/`
- **备份目录：** `.claude/backups/`

### 调用关系
```
Manual Usage:
  checkpoint-manager.sh list
  checkpoint-manager.sh show <id>
  checkpoint-manager.sh rollback <id> [--hard|--soft|--branch]
  checkpoint-manager.sh diff <id>
  checkpoint-manager.sh clean [days]
  checkpoint-manager.sh summary

Integration:
  auto-commit.sh ──创建──> checkpoint tags
  session.js ────创建──> checkpoint files
```

### 依赖脚本
- `auto-commit.sh` - 创建带标签的检查点提交
- `standard-checkpoint-hooks.sh` - 标准检查点钩子

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `git` | 版本控制核心 | 是 |
| `find` | 文件查找 | 是 |
| `date` | 时间戳生成 | 是 |
| `basename` | 文件名提取 | 是 |
| `xargs` | 管道处理 | 是 |

### Git 仓库要求
- 有效的 Git 仓库
- 足够的提交历史
- 标签操作权限

### 被依赖方
- 开发者手动调用
- 其他脚本可能集成回滚功能

## 风险、边界与改进建议

### 已知风险

1. **硬回滚数据丢失**
   - `--hard` 模式会永久丢弃未提交的变更
   - **缓解：** 强制创建备份标签，明确警告提示

2. **标签命名冲突**
   - 备份标签使用简单时间戳，可能冲突
   - **缓解：** 添加随机后缀或微秒级时间戳

3. **大仓库性能**
   - `git diff-tree` 在大量文件时可能缓慢
   - **缓解：** 限制输出文件数量

4. **跨分支回滚**
   - 当前实现未处理跨分支场景
   - 可能导致复杂合并冲突

### 边界条件

| 场景 | 行为 |
|------|------|
| 检查点不存在 | 报错 "Checkpoint not found"，退出 1 |
| 非 Git 仓库 | Git 命令失败，脚本退出 |
| 无检查点文件 | 输出 "No checkpoint tags found" |
| 清理无文件 | 静默完成 |
| 无会话摘要 | 输出 "No session summaries found" |

### 改进建议

1. **交互式回滚确认**
   ```bash
   read -p "⚠️  This will discard uncommitted changes. Continue? [y/N] " confirm
   [[ $confirm =~ [yY] ]] || exit 0
   ```

2. **检查点注释**
   ```bash
   # 支持添加回滚原因
   checkpoint-manager.sh rollback <id> --reason "Revert experiment X"
   ```

3. **批量清理**
   ```bash
   # 自动删除旧标签
   git tag -l 'checkpoint-*' --sort=-creatordate | tail -n +50 | xargs git tag -d
   ```

4. **检查点比较**
   ```bash
   # 比较两个检查点
   checkpoint-manager.sh diff <id1> <id2>
   ```

5. **可视化支持**
   ```bash
   # 生成检查点时间线图
   checkpoint-manager.sh timeline > checkpoints.html
   ```

6. **自动清理策略**
   ```bash
   # 保留策略：最近30天每天1个，更早每周1个
   checkpoint-manager.sh clean --strategy "30d:1d,90d:1w"
   ```

### 性能特征

- **列表查询：** ~100ms (取决于标签数量)
- **详情查看：** ~200ms (取决于提交大小)
- **回滚操作：** ~500ms-2s (取决于仓库状态)
- **清理操作：** ~100ms (文件操作)

### 使用示例

```bash
# 查看所有检查点
./checkpoint-manager.sh list

# 查看特定检查点详情
./checkpoint-manager.sh show checkpoint-20240130-143022

# 安全回滚(保留变更)
./checkpoint-manager.sh rollback checkpoint-20240130-143022 --soft

# 危险回滚(丢弃变更)
./checkpoint-manager.sh rollback checkpoint-20240130-143022 --hard

# 创建回滚分支
./checkpoint-manager.sh rollback checkpoint-20240130-143022 --branch

# 清理7天前的检查点
./checkpoint-manager.sh clean 7
```
