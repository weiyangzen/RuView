# WiFi DensePose UI - start-ui.sh 研究文档

## 场景与职责

`start-ui.sh` 是 WiFi DensePose 前端应用的**启动脚本**，用于在开发环境中快速启动一个本地 HTTP 服务器来托管 UI 文件。该脚本解决了前端开发中常见的端口冲突问题，并提供了后端服务可用性检测功能。

### 核心职责
1. **端口冲突检测**：检查端口 3000 是否已被占用，避免启动失败
2. **后端服务检测**：检查 FastAPI 后端是否在端口 8000 运行
3. **用户引导**：提供清晰的配置信息和启动提示
4. **HTTP 服务器启动**：使用 Python 内置的 `http.server` 模块启动服务器

---

## 功能点目的

### 1. 端口管理

| 端口 | 服务 | 用途 |
|------|------|------|
| 3000 | UI 服务器 | 托管前端静态文件（HTML/CSS/JS）|
| 8000 | FastAPI 后端 | 提供 REST API 和 WebSocket 服务 |

**设计决策**：使用 3000 端口而非默认的 8000，避免与 FastAPI 后端冲突，实现前后端分离开发。

### 2. 后端可用性提示

脚本检测后端状态并给出相应提示：
- **后端运行中**：显示 ✅ 提示，确认连接正常
- **后端未运行**：显示 ⚠️ 警告，告知用户 Mock 服务器将作为备选

### 3. 测试入口暴露

脚本启动后会暴露以下测试页面：
- `http://localhost:3000/tests/test-runner.html` - 测试运行器
- `http://localhost:3000/tests/integration-test.html` - 集成测试页面

---

## 具体技术实现

### 关键命令与协议

```bash
# 端口占用检测（使用 lsof）
lsof -Pi :3000 -sTCP:LISTEN -t
# -P: 不解析端口号到服务名
# -i :3000: 指定端口
# -sTCP:LISTEN: 只显示监听状态的连接
# -t: 只输出进程 ID（静默模式，用于条件判断）

# HTTP 服务器启动
python -m http.server 3000
# 使用 Python 内置模块，无需额外依赖
```

### 脚本执行流程

```
┌─────────────────┐
│   显示启动信息   │
└────────┬────────┘
         ▼
┌─────────────────┐     是      ┌─────────────────┐
│ 端口 3000 占用?  │ ──────────→ │  显示错误并退出  │
└────────┬────────┘             └─────────────────┘
         │ 否
         ▼
┌─────────────────┐
│ 端口 8000 监听?  │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐  ┌────────┐
│  是   │  │   否   │
└───┬───┘  └───┬────┘
    │          │
    ▼          ▼
┌────────┐  ┌──────────────────┐
│显示 ✅  │  │ 显示 ⚠️ 和启动提示 │
└───┬────┘  └────────┬─────────┘
    │                │
    └────────┬───────┘
             ▼
    ┌─────────────────┐
    │ 启动 HTTP 服务器 │
    └─────────────────┘
```

### 关键代码分析

```bash
#!/bin/bash

# 端口占用检测
if lsof -Pi :3000 -sTCP:LISTEN -t >/dev/null ; then
    # 端口被占用时的处理
    echo "⚠️  Port 3000 is already in use..."
    exit 1
fi

# 后端检测
if lsof -Pi :8000 -sTCP:LISTEN -t >/dev/null ; then
    echo "✅ FastAPI backend detected on port 8000"
else
    echo "⚠️  FastAPI backend not detected on port 8000"
    # 提供备选方案提示
fi

# 启动服务器
python -m http.server 3000
```

---

## 关键代码路径与文件引用

### 脚本位置与调用关系

| 文件 | 路径 | 关系 |
|------|------|------|
| start-ui.sh | `/home/sansha/Github/RuView/ui/start-ui.sh` | 本脚本 |
| index.html | `/home/sansha/Github/RuView/ui/index.html` | 主入口页面 |
| app.js | `/home/sansha/Github/RuView/ui/app.js` | 前端应用逻辑 |
| test-runner.html | `/home/sansha/Github/RuView/ui/tests/test-runner.html` | 测试页面 |
| integration-test.html | `/home/sansha/Github/RuView/ui/tests/integration-test.html` | 集成测试页面 |

### 启动后的服务结构

```
http://localhost:3000/
├── index.html              # 主应用页面
├── app.js                  # ES6 模块主入口
├── style.css               # 样式表
├── components/             # UI 组件
├── services/               # 服务层
├── utils/                  # 工具函数
├── config/                 # 配置文件
├── tests/                  # 测试文件
│   ├── test-runner.html
│   └── integration-test.html
├── pose-fusion.html        # 姿态融合页面
├── observatory.html        # 观测站页面
└── viz.html                # 可视化页面
```

---

## 依赖与外部交互

### 系统依赖

| 依赖 | 用途 | 备选方案 |
|------|------|----------|
| `lsof` | 端口占用检测 | `netstat -tlnp`, `ss -tlnp` |
| `python` (3.x) | HTTP 服务器 | `python2 -m SimpleHTTPServer`, `npx serve` |
| `bash` | 脚本执行 | `sh`, `zsh` |

### 与后端服务的交互

```
┌─────────────┐      HTTP      ┌─────────────┐
│  start-ui.sh │ ─────────────→ │  FastAPI    │
│  (端口检测)   │   :8000/health │  Backend    │
└─────────────┘                └─────────────┘
       │
       │ 启动
       ▼
┌─────────────┐      HTTP      ┌─────────────┐
│  Python     │ ←───────────── │   Browser   │
│  http.server│   :3000/index  │   Client    │
│  (UI 服务)   │                └─────────────┘
└─────────────┘
```

### 环境假设

1. **端口假设**：假设 3000 和 8000 是标准端口
2. **Python 假设**：假设系统安装了 Python 3（支持 `http.server`）
3. **网络假设**：假设 `localhost` 可解析为 127.0.0.1
4. **权限假设**：假设有权限绑定 3000 端口（非特权端口，通常无问题）

---

## 风险、边界与改进建议

### 已知风险

1. **lsof 命令不可用**
   - 风险：某些精简系统可能未安装 `lsof`
   - 影响：端口检测失败，脚本可能异常退出
   - 位置：第 16 行和第 23 行

2. **Python 版本兼容性问题**
   - 风险：`python` 命令可能指向 Python 2，而 `http.server` 是 Python 3 模块
   - 影响：在 Python 2 环境下启动失败
   - 位置：第 39 行

3. **端口硬编码**
   - 风险：3000 和 8000 端口被硬编码，无法通过环境变量配置
   - 影响：在端口冲突环境中使用不便
   - 位置：第 9-11 行、第 16 行、第 23 行、第 39 行

4. **无后台运行支持**
   - 风险：脚本在前台运行，关闭终端会停止服务
   - 影响：不适合生产环境部署
   - 说明：这是开发脚本，非生产部署方案

### 边界条件

| 场景 | 行为 |
|------|------|
| 端口 3000 被占用 | 显示错误信息并退出（exit 1）|
| 端口 8000 被占用 | 显示 ✅ 提示，继续启动 |
| 端口 8000 空闲 | 显示 ⚠️ 警告，提示使用 Mock 服务器 |
| Python 不可用 | 命令执行失败，显示错误 |
| lsof 不可用 | 条件判断失败，可能误报端口占用 |

### 改进建议

1. **添加 Python 版本检测**
   ```bash
   # 建议：检测 Python 版本并自动选择正确模块
   if command -v python3 &> /dev/null; then
       PYTHON_CMD="python3"
   elif command -v python &> /dev/null; then
       PYTHON_CMD="python"
   else
       echo "❌ Python not found. Please install Python 3."
       exit 1
   fi
   
   # 使用 $PYTHON_CMD 启动服务器
   $PYTHON_CMD -m http.server 3000
   ```

2. **支持端口配置**
   ```bash
   # 建议：通过环境变量配置端口
   UI_PORT=${WIFI_DENSEPOSE_UI_PORT:-3000}
   BACKEND_PORT=${WIFI_DENSEPOSE_BACKEND_PORT:-8000}
   
   # 使用变量替代硬编码
   if lsof -Pi :$UI_PORT -sTCP:LISTEN -t >/dev/null ; then
       echo "⚠️  Port $UI_PORT is already in use..."
       exit 1
   fi
   
   python -m http.server $UI_PORT
   ```

3. **添加 lsof 备选方案**
   ```bash
   # 建议：支持多种端口检测方式
   check_port() {
       local port=$1
       if command -v lsof &> /dev/null; then
           lsof -Pi :$port -sTCP:LISTEN -t >/dev/null
       elif command -v netstat &> /dev/null; then
           netstat -tlnp 2>/dev/null | grep -q ":$port "
       elif command -v ss &> /dev/null; then
           ss -tlnp | grep -q ":$port "
       else
           # 无法检测，假设端口可用
           return 1
       fi
   }
   ```

4. **添加后台运行选项**
   ```bash
   # 建议：支持后台运行模式
   if [ "$1" == "--daemon" ]; then
       nohup python -m http.server 3000 > /tmp/wifi-densepose-ui.log 2>&1 &
       echo "🚀 UI server started in background (PID: $!)"
       echo "   Logs: /tmp/wifi-densepose-ui.log"
   else
       python -m http.server 3000
   fi
   ```

5. **添加健康检查端点**
   ```bash
   # 建议：启动后验证服务可用性
   sleep 1
   if curl -s http://localhost:$UI_PORT/ > /dev/null; then
       echo "✅ UI server is ready at http://localhost:$UI_PORT"
   else
       echo "⚠️  UI server may not have started correctly"
   fi
   ```

6. **添加信号处理**
   ```bash
   # 建议：优雅处理 Ctrl+C
   cleanup() {
       echo ""
       echo "🛑 Stopping UI server..."
       exit 0
   }
   trap cleanup INT TERM
   ```

### 使用示例

```bash
# 基本使用
cd /home/sansha/Github/RuView/ui
./start-ui.sh

# 改进后的使用（假设已实现上述建议）
WIFI_DENSEPOSE_UI_PORT=8080 WIFI_DENSEPOSE_BACKEND_PORT=9000 ./start-ui.sh

# 后台运行
./start-ui.sh --daemon

# 停止后台服务
kill $(lsof -Pi :3000 -sTCP:LISTEN -t)
```
