# GitHub Actions Workflow: update-submodules.yml - Update Vendor Submodules

## 场景与职责

本工作流是项目的**供应商子模块自动更新机制**，负责定期检查和更新`vendor/`目录下的Git子模块到最新上游版本。这是项目依赖管理的重要组成部分，确保第三方依赖保持最新同时通过PR流程进行审查。

**核心职责：**
1. 每6小时自动检查子模块更新
2. 手动触发更新（workflow_dispatch）
3. 自动创建PR提交子模块更新
4. 保持变更历史可追溯

## 功能点目的

### 1. 定时自动更新
- **频率**：每6小时执行一次（`0 */6 * * *`）
- **范围**：所有`vendor/`目录下的子模块
- **策略**：`--remote --merge`更新到上游最新main分支

### 2. 变更检测
- **Git diff检查**：检测是否有子模块变更
- **条件执行**：无变更时跳过PR创建
- **输出标记**：`changed=true/false`供后续步骤使用

### 3. 自动PR创建
- **分支命名**：`chore/update-submodules-YYYYMMDD-HHMMSS`
- **提交信息**：`chore: update vendor submodules to latest main`
- **PR模板**：标准化标题和描述
- **权限**：使用GITHUB_TOKEN创建PR

## 具体技术实现

### 关键流程

```
定时触发（每6小时）或手动触发
    ↓
检出代码（包含子模块）
    ↓
更新子模块到最新main
    ↓
检测变更
    ↓
[有变更] → 创建分支 → 提交变更 → 推送 → 创建PR
[无变更] → 跳过
```

### 数据结构

**触发配置：**
```yaml
on:
  schedule:
    - cron: '0 */6 * * *'  # 每6小时
  workflow_dispatch:        # 手动触发
```

**权限配置：**
```yaml
permissions:
  contents: write      # 推送分支和提交
  pull-requests: write # 创建PR
```

**检出配置：**
```yaml
- uses: actions/checkout@v4
  with:
    submodules: true      # 初始化子模块
    fetch-depth: 0        # 完整历史
    token: ${{ secrets.GITHUB_TOKEN }}
```

### 关键命令

**子模块更新：**
```bash
git submodule update --remote --merge
```

**变更检测：**
```bash
if git diff --quiet; then
    echo "changed=false" >> "$GITHUB_OUTPUT"
else
    echo "changed=true" >> "$GITHUB_OUTPUT"
fi
```

**分支创建和提交：**
```bash
git config user.name "github-actions[bot]"
git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
BRANCH="chore/update-submodules-$(date +%Y%m%d-%H%M%S)"
git checkout -b "$BRANCH"
git add vendor/
git commit -m "chore: update vendor submodules to latest main"
git push origin "$BRANCH"
```

**PR创建：**
```bash
gh pr create \
  --title "chore: update vendor submodules" \
  --body "Automated submodule update to latest upstream main." \
  --base main \
  --head "$BRANCH"
```

## 关键代码路径与文件引用

### 工作流文件
- `.github/workflows/update-submodules.yml` - 本工作流定义（50行）

### 子模块配置
- `.gitmodules` - Git子模块配置
- `vendor/` - 子模块存放目录

### 使用的GitHub Actions
- `actions/checkout@v4` - 代码检出（带子模块）

### GitHub CLI
- `gh pr create` - PR创建命令

## 依赖与外部交互

### Secrets依赖
| Secret | 用途 |
|--------|------|
| GITHUB_TOKEN | 代码检出、分支推送、PR创建 |

### 外部依赖
- **GitHub API** - PR创建和管理
- **上游仓库** - 子模块源仓库（需要网络访问）

### 触发条件
| 事件 | 说明 |
|------|------|
| schedule | 每6小时自动执行 |
| workflow_dispatch | 手动触发按钮 |

### 子模块更新策略
```bash
git submodule update --remote --merge
```
- `--remote`：从远程获取最新
- `--merge`：合并到当前分支（而非rebase）

## 风险、边界与改进建议

### 当前风险

1. **上游变更不可控**
   - 自动更新可能引入破坏性变更
   - 建议：增加CI检查，确保子模块更新后项目仍能构建

2. **PR堆积**
   - 每6小时可能产生多个PR，如果未及时合并
   - 建议：增加逻辑检查是否已有待处理的子模块更新PR

3. **网络依赖**
   - 依赖上游仓库可访问性
   - 建议：配置镜像或缓存机制

4. **无版本锁定**
   - 总是更新到latest main，非确定性构建
   - 建议：考虑使用特定tag或commit hash

5. **权限安全**
   - GITHUB_TOKEN有contents:write权限
   - 建议：使用最小权限原则，考虑使用GitHub App替代

### 边界条件

1. **子模块数量**：脚本假设所有子模块都在vendor/目录
2. **分支名称**：固定使用main作为目标分支
3. **上游分支**：假设上游默认分支名为main
4. **冲突处理**：如果本地有未合并变更，可能产生冲突

### 改进建议

1. **CI集成**：
   - 子模块更新PR必须通过CI检查才能合并
   - 自动运行构建和测试验证

2. **智能更新**：
   - 检查是否已有待处理的子模块PR
   - 合并到已有PR而非创建新PR
   - 支持批量更新多个子模块

3. **版本管理**：
   - 支持从特定tag更新（而非总是main）
   - 生成变更日志（对比子模块commit历史）
   - 支持回滚到特定版本

4. **通知机制**：
   - 更新失败时通知维护者
   - 重要更新（安全修复）高优先级通知
   - Slack/Email集成

5. **安全增强**：
   - 验证子模块签名（如果上游支持）
   - 扫描子模块安全漏洞
   - 检查许可证兼容性

6. **可观测性**：
   - 记录子模块更新历史
   - 生成更新频率报告
   - 跟踪更新后的构建成功率
