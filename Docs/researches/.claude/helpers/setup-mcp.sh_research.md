# setup-mcp.sh 深度研究文档

## 1. 场景与职责

`setup-mcp.sh` 是 Claude Flow 的 MCP (Model Context Protocol) 服务器设置脚本，简化 Claude Code CLI 的 MCP 服务器配置过程。通过一键配置，启用 `mcp__claude-flow__` 工具集。

**核心职责：**
- 检查 Claude Code CLI 安装状态
- 配置 Claude Flow MCP 服务器
- 提供设置完成确认

## 2. 功能点目的

### 2.1 环境检查
- **目的**：验证 Claude Code CLI 是否可用
- **检查命令**：`command -v claude`
- **失败处理**：显示安装提示并退出

### 2.2 MCP 服务器配置
- **目的**：将 Claude Flow 添加为 MCP 服务器
- **命令**：`claude mcp add claude-flow npx claude-flow mcp start`
- **效果**：Claude Code 会话中可使用 `mcp__claude-flow__*` 工具

## 3. 具体技术实现

### 3.1 实现方式
```bash
#!/bin/bash

# 检查 Claude Code CLI
if ! command -v claude &> /dev/null; then
    echo "❌ Error: Claude Code CLI not found"
    echo "Please install Claude Code first"
    exit 1
fi

# 添加 MCP 服务器
echo "📦 Adding Claude Flow MCP server..."
claude mcp add claude-flow npx claude-flow mcp start

# 完成确认
echo "✅ MCP server setup complete!"
echo "🎯 You can now use mcp__claude-flow__ tools in Claude Code"
```

### 3.2 输出格式
- 使用 emoji 增强可读性
- 清晰的步骤指示
- 错误时提供解决方案

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
无内部文件依赖。

### 4.2 CLI 接口
```bash
./setup-mcp.sh
```

无参数，直接执行设置流程。

### 4.3 配置影响
执行后在 Claude Code 配置中添加：
```json
{
  "mcpServers": {
    "claude-flow": {
      "command": "npx",
      "args": ["claude-flow", "mcp", "start"]
    }
  }
}
```

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| claude | Claude Code CLI | 是 |
| npx | 执行 claude-flow | 是（MCP 启动时） |

### 5.2 调用方
- 用户：首次设置 Claude Flow 时执行

### 5.3 被调用方
- `claude mcp add`: 配置 MCP 服务器
- `npx claude-flow mcp start`: MCP 服务器启动命令

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **Claude Code CLI 未安装**
   - 现状：检查并提示
   - 改进：提供安装命令链接

2. **MCP 服务器可能已存在**
   - 现状：直接执行 add 命令
   - 风险：`claude mcp add` 可能报错或重复添加

3. **无权限验证**
   - 现状：不检查 Claude Code 配置目录写权限
   - 风险：配置可能失败但脚本显示成功

4. **无版本检查**
   - 现状：不验证 claude-flow 版本
   - 风险：旧版本可能不兼容

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| claude 未安装 | 错误退出，提示安装 |
| MCP 已配置 | 依赖 claude mcp add 的行为 |
| npx 不可用 | MCP 启动时失败（设置阶段不检查） |

### 6.3 改进建议

1. **检查现有配置**
   ```bash
   # 检查是否已配置
   if claude mcp list 2>/dev/null | grep -q "claude-flow"; then
     echo "⚠️  Claude Flow MCP server already configured"
     read -p "Reconfigure? (y/N) " confirm
     [[ $confirm =~ ^[Yy]$ ]] || exit 0
     claude mcp remove claude-flow
   fi
   ```

2. **验证配置成功**
   ```bash
   claude mcp add claude-flow npx claude-flow mcp start
   
   # 验证
   if claude mcp list | grep -q "claude-flow"; then
     echo "✅ MCP server setup complete!"
   else
     echo "❌ Setup failed. Check Claude Code configuration."
     exit 1
   fi
   ```

3. **提供卸载选项**
   ```bash
   case "${1:-setup}" in
     setup)
       # 现有设置逻辑
       ;;
     remove)
       claude mcp remove claude-flow
       echo "✅ MCP server removed"
       ;;
     status)
       claude mcp list | grep -A5 "claude-flow" || echo "Not configured"
       ;;
   esac
   ```

4. **版本检查**
   ```bash
   # 检查 claude-flow 版本
   LATEST=$(npm view claude-flow version 2>/dev/null)
   INSTALLED=$(npm list -g claude-flow 2>/dev/null | grep claude-flow | cut -d@ -f2)
   
   if [ "$INSTALLED" != "$LATEST" ]; then
     echo "⚠️  New version available: $LATEST (installed: $INSTALLED)"
   fi
   ```

5. **交互式确认**
   ```bash
   echo "This will configure Claude Flow MCP server."
   read -p "Continue? (Y/n) " confirm
   [[ $confirm =~ ^[Nn]$ ]] && exit 0
   ```

6. **备份现有配置**
   ```bash
   CONFIG_DIR="${HOME}/.claude"
   if [ -f "$CONFIG_DIR/mcp.json" ]; then
     cp "$CONFIG_DIR/mcp.json" "$CONFIG_DIR/mcp.json.backup.$(date +%s)"
   fi
   ```
