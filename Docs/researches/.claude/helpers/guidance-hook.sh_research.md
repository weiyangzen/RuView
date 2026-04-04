# Guidance Hook (Legacy) 深度研究

## 场景与职责

`guidance-hook.sh` 是 Claude Flow V3 的轻量级引导钩子(旧版)，用于捕获和传递 Claude Code 的操作指导信息。该脚本作为 agentic-flow@alpha 钩子系统的前端，将路由和编辑前检查委托给 agentic-flow 处理。

**注意：** 这是一个极简的包装脚本，实际功能由 `npx agentic-flow@alpha hooks` 提供。

**核心职责：**
- 路由任务到合适的代理(route)
- 编辑前安全检查(pre-edit)
- 捕获并持久化指导信息到文件

## 功能点目的

### 1. 任务路由 (route)
**目的：** 将用户任务委托给 agentic-flow 进行智能路由
**实现：** `npx agentic-flow@alpha hooks route "$2"`

### 2. 编辑前检查 (pre-edit)
**目的：** 在编辑文件前执行安全检查
**实现：** `npx agentic-flow@alpha hooks pre-edit "$2"`

### 3. 指导信息持久化
**目的：** 保存最后的指导信息供后续查询
**文件：** `.claude-flow/last-guidance.txt`

## 具体技术实现

### 代码结构

```bash
#!/bin/bash
# 定义指导文件路径
GUIDANCE_FILE=".claude-flow/last-guidance.txt"

# 确保目录存在
mkdir -p .claude-flow

# 根据参数执行不同操作
case "$1" in
  "route")
    # 调用 agentic-flow 路由，同时输出到文件
    npx agentic-flow@alpha hooks route "$2" 2>&1 | tee "$GUIDANCE_FILE"
    ;;
  "pre-edit")
    # 调用 agentic-flow 编辑前检查，同时输出到文件
    npx agentic-flow@alpha hooks pre-edit "$2" 2>&1 | tee "$GUIDANCE_FILE"
    ;;
esac
```

### 核心命令

| 命令 | 用途 |
|------|------|
| `npx agentic-flow@alpha hooks route` | 任务路由 |
| `npx agentic-flow@alpha hooks pre-edit` | 编辑前检查 |
| `tee` | 同时输出到屏幕和文件 |

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/guidance-hook.sh`
- **输出文件：** `.claude-flow/last-guidance.txt`

### 调用关系
```
Claude Code Hooks:
  (可能通过 settings.json 配置)
    └── guidance-hook.sh route <task>
    └── guidance-hook.sh pre-edit <filepath>

Integration:
  agentic-flow@alpha hooks ──实际执行──> 路由/检查逻辑
```

### 对比 guidance-hooks.sh
| 特性 | guidance-hook.sh | guidance-hooks.sh |
|------|------------------|-------------------|
| 复杂度 | 极简(13行) | 完整(102行) |
| 功能 | 仅委托给 agentic-flow | 本地实现所有检查 |
| 依赖 | 必须安装 agentic-flow | 仅依赖 bash |
| 使用场景 | agentic-flow 可用时 | 独立运行 |

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `bash` | 脚本执行环境 | 是 |
| `npx` | 执行 node 包 | 是 |
| `agentic-flow@alpha` | 实际钩子逻辑 | 是 |
| `tee` | 输出分流 | 是 |
| `mkdir` | 目录创建 | 是 |

### 被依赖方
- Claude Code 钩子配置(如使用)
- 其他需要指导信息的脚本

## 风险、边界与改进建议

### 已知风险

1. **强依赖 agentic-flow**
   - 如果 agentic-flow 未安装或网络不可用，脚本失效
   - **缓解：** 使用 guidance-hooks.sh 作为备用

2. **无错误处理**
   - 未处理 npx 或 agentic-flow 失败的情况
   - **缓解：** 添加错误检测和回退

3. **功能受限**
   - 仅支持 route 和 pre-edit
   - 缺少 post-edit、pre-command 等钩子

### 边界条件

| 场景 | 行为 |
|------|------|
| agentic-flow 未安装 | npx 会尝试安装，可能超时 |
| 网络不可用 | npx/agentic-flow 失败，无输出 |
| 无参数 | 静默退出 |
| 未知参数 | 静默退出 |
| .claude-flow 目录不存在 | 自动创建 |

### 改进建议

1. **错误处理**
   ```bash
   if ! npx agentic-flow@alpha hooks route "$2" 2>&1 | tee "$GUIDANCE_FILE"; then
     echo "[guidance-hook] agentic-flow failed, using fallback" >&2
     ./guidance-hooks.sh "$@"
   fi
   ```

2. **参数验证**
   ```bash
   if [ -z "$2" ]; then
     echo "Usage: $0 {route|pre-edit} <argument>" >&2
     exit 1
   fi
   ```

3. **扩展钩子支持**
   ```bash
   "post-edit")
     npx agentic-flow@alpha hooks post-edit "$2" 2>&1 | tee "$GUIDANCE_FILE"
     ;;
   "pre-command")
     npx agentic-flow@alpha hooks pre-command "$2" 2>&1 | tee "$GUIDANCE_FILE"
     ;;
   ```

4. **超时控制**
   ```bash
   timeout 10 npx agentic-flow@alpha hooks route "$2" 2>&1 | tee "$GUIDANCE_FILE"
   ```

5. **本地缓存**
   ```bash
   # 缓存 agentic-flow 输出，避免重复调用
   CACHE_FILE=".claude-flow/guidance-cache.json"
   ```

### 性能特征

- **执行时间：** 取决于 agentic-flow 响应(通常 1-3s)
- **网络依赖：** 高(需要下载/执行 agentic-flow)
- **缓存：** 无

### 使用示例

```bash
# 路由任务
./guidance-hook.sh route "Implement authentication"

# 编辑前检查
./guidance-hook.sh pre-edit "src/auth/login.ts"

# 查看最后指导
cat .claude-flow/last-guidance.txt
```
