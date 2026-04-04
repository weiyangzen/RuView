# ui/start-ui.sh 深度研究文档

## 文件信息
- **路径**: `/home/sansha/Github/RuView/ui/start-ui.sh`
- **大小**: 1,343 bytes
- **类型**: Bash Shell 脚本
- **所属项目**: WiFi DensePose - 基于WiFi信号的人体姿态检测系统

---

## 一、场景与职责

### 1.1 核心定位
`start-ui.sh` 是 WiFi DensePose 前端 UI 的**启动脚本**，为开发者提供一键启动本地开发服务器的便捷方式。它负责端口冲突检测、后端服务状态检查，并启动Python内置HTTP服务器。

### 1.2 使用场景
- **本地开发**: 开发者修改前端代码后，快速启动服务器验证效果
- **演示准备**: 在会议/展示前快速启动UI进行功能演示
- **集成测试**: 配合测试页面 (`test-runner.html`, `integration-test.html`) 运行
- **Docker开发环境**: 作为容器启动命令的一部分

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────┐
│                    开发工作流                                │
├─────────────────────────────────────────────────────────────┤
│  开发者 → ./start-ui.sh → Python HTTP Server (port 3000)   │
│                              ↓                              │
│                         浏览器访问                          │
│                    http://localhost:3000                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ↓ 依赖检查
                    ┌─────────────────┐
                    │ FastAPI Backend │ (port 8000)
                    │  可选，非必须    │
                    └─────────────────┘
```

### 1.4 端口规划
| 服务 | 端口 | 用途 | 是否必须 |
|------|------|------|---------|
| UI Server | 3000 | 前端静态资源服务 | 是 |
| FastAPI Backend | 8000 | REST API + WebSocket | 否(有Mock降级) |
| Sensing Server | 8765 | CSI数据WebSocket | 否(有模拟数据) |

---

## 二、功能点目的

### 2.1 端口冲突检测 (行16-20)
```bash
if lsof -Pi :3000 -sTCP:LISTEN -t >/dev/null ; then
    echo "⚠️  Port 3000 is already in use..."
    exit 1
fi
```
**目的**: 避免多个实例冲突，提供清晰的错误提示和替代方案

### 2.2 后端服务状态检测 (行23-31)
```bash
if lsof -Pi :8000 -sTCP:LISTEN -t >/dev/null ; then
    echo "✅ FastAPI backend detected on port 8000"
else
    echo "⚠️  FastAPI backend not detected..."
    echo "   The UI will still work with the mock server for testing."
fi
```
**目的**: 
- 提醒开发者后端状态
- 明确告知Mock模式可用，降低使用门槛

### 2.3 服务器启动 (行38-39)
```bash
python -m http.server 3000
```
**目的**: 使用Python标准库启动简单HTTP服务器，无需额外依赖(如Node.js)

---

## 三、具体技术实现

### 3.1 端口检测技术
```bash
lsof -Pi :3000 -sTCP:LISTEN -t
```
| 参数 | 含义 |
|------|------|
| `-P` | 不解析端口号为服务名 |
| `-i :3000` | 仅显示指定端口 |
| `-sTCP:LISTEN` | 仅显示监听状态的TCP连接 |
| `-t` | 仅输出PID，便于脚本判断 |

### 3.2 条件执行逻辑
```bash
# 标准输出重定向到/dev/null，仅判断命令返回值
if lsof ... >/dev/null ; then
    # 端口被占用
else
    # 端口可用
fi
```

### 3.3 脚本执行流程
```
┌─────────────┐
│   开始      │
└──────┬──────┘
       ↓
┌─────────────┐     是     ┌─────────────┐
│ 检查3000端口 │ ────────→ │ 报错退出    │
│ 是否被占用   │           │ (exit 1)    │
└──────┬──────┘           └─────────────┘
       │ 否
       ↓
┌─────────────┐
│ 检查8000端口 │
│ 后端状态     │
└──────┬──────┘
       ↓
┌─────────────┐
│ 启动HTTP服务 │
│ port 3000   │
└──────┬──────┘
       ↓
┌─────────────┐
│  等待中断   │
│ (Ctrl+C)   │
└─────────────┘
```

---

## 四、关键代码路径与文件引用

### 4.1 脚本输出示例
```bash
$ ./start-ui.sh
🚀 Starting WiFi DensePose UI...

📋 Configuration:
   - UI Server: http://localhost:3000
   - Backend API: http://localhost:8000 (make sure it's running)
   - Test Runner: http://localhost:3000/tests/test-runner.html
   - Integration Tests: http://localhost:3000/tests/integration-test.html

✅ FastAPI backend detected on port 8000

🌐 Starting HTTP server on port 3000...
   Press Ctrl+C to stop

Serving HTTP on 0.0.0.0 port 3000 (http://0.0.0.0:3000/) ...
```

### 4.2 相关文件关系
```
start-ui.sh
    ├── 启动服务 ──→ http://localhost:3000
    │                    ├── index.html (主应用)
    │                    ├── app.js (主入口)
    │                    ├── tests/
    │                    │   ├── test-runner.html
    │                    │   └── integration-test.html
    │                    └── ...
    └── 检测后端 ──→ http://localhost:8000
                         ├── /health/live
                         ├── /api/v1/pose/current
                         └── ...
```

### 4.3 调用链
```
开发者执行 ./start-ui.sh
    ↓
检测端口3000 (lsof)
    ↓
检测端口8000 (lsof) 
    ↓
python -m http.server 3000
    ↓
浏览器请求 → Python HTTP Server响应静态文件
```

---

## 五、依赖与外部交互

### 5.1 系统依赖
| 依赖 | 用途 | 检查方式 |
|------|------|---------|
| `lsof` | 端口占用检测 | `which lsof` |
| `python` | HTTP服务器 | `python --version` |
| `bash` | 脚本解释器 | `bash --version` |

### 5.2 Python HTTP Server特性
- **模块**: `http.server` (Python 3标准库)
- **默认行为**: 
  - 监听 `0.0.0.0:3000` (所有网络接口)
  - 服务当前目录(`ui/`)下的静态文件
  - 自动处理MIME类型
  - 支持目录索引

### 5.3 网络交互
```
┌──────────────┐         HTTP          ┌──────────────┐
│   浏览器     │ ◄───────────────────► │ Python HTTP  │
│              │    GET /index.html    │   Server     │
│              │    GET /app.js        │   :3000      │
│              │    GET /style.css     │              │
└──────────────┘                       └──────────────┘
       │
       │ WebSocket (ws://localhost:8765)
       ▼
┌──────────────┐
│ Sensing      │
│ WebSocket    │
│ Server       │
└──────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 位置 | 影响 | 缓解措施 |
|--------|------|------|---------|
| lsof不存在 | 行16 | 脚本执行失败 | 添加 `command -v lsof` 检查 |
| Python 2/3兼容 | 行39 | Python 2不支持`http.server` | 使用 `python3` 明确指定 |
| 绑定所有接口 | 行39 | 安全风险(开发环境) | 添加 `--bind 127.0.0.1` |
| 无HTTPS支持 | 行39 | 无法测试WebSocket wss | 开发环境可接受 |

### 6.2 边界条件

1. **端口3000被占用**: 脚本优雅退出，提示手动使用其他端口
2. **无Python环境**: 脚本执行失败，需要系统级依赖
3. **防火墙限制**: 端口3000可能被防火墙阻挡，仅本机可访问
4. **Windows环境**: `lsof` 命令不可用，需要替代方案

### 6.3 改进建议

#### 高优先级
1. **跨平台兼容**: 添加Windows支持(netstat替代lsof)
   ```bash
   # 建议修改
   check_port() {
     if command -v lsof >/dev/null; then
       lsof -Pi :$1 -sTCP:LISTEN -t >/dev/null
     elif command -v netstat >/dev/null; then
       netstat -tuln | grep ":$1 " >/dev/null
     else
       echo "Warning: Cannot check port availability"
       return 1
     fi
   }
   ```

2. **明确Python3**: 避免Python 2兼容问题
   ```bash
   # 建议修改
   python3 -m http.server 3000 --bind 127.0.0.1
   ```

3. **自动端口递增**: 当3000被占用时自动尝试3001、3002...
   ```bash
   # 建议添加
   PORT=3000
   while lsof -Pi :$PORT -sTCP:LISTEN -t >/dev/null 2>&1; do
     PORT=$((PORT + 1))
   done
   echo "Using port $PORT"
   ```

#### 中优先级
4. **后台运行支持**: 添加 `-d` 参数支持守护进程模式
5. **日志输出**: 添加 `--log` 参数记录访问日志
6. **热重载**: 集成 `watchdog` 实现文件变更自动刷新

#### 低优先级
7. **配置文件支持**: 从 `.env` 或 `config.json` 读取配置
8. **SSL/TLS支持**: 生成自签名证书支持HTTPS开发

### 6.4 测试建议

```bash
# 测试场景1: 正常启动
./start-ui.sh
# 期望: 正常启动，显示配置信息

# 测试场景2: 端口占用
cd /tmp && python -m http.server 3000 &
./start-ui.sh
# 期望: 检测到占用，优雅退出
kill %1

# 测试场景3: 后端检测
# 启动后端后执行脚本
wifi-densepose start &
./start-ui.sh
# 期望: 显示"✅ FastAPI backend detected"

# 测试场景4: 中断处理
./start-ui.sh
# 按Ctrl+C
# 期望: 服务器停止，返回shell
```

---

## 七、相关文件索引

| 文件路径 | 关系 | 说明 |
|---------|------|------|
| `ui/index.html` | 服务文件 | 主应用入口页面 |
| `ui/app.js` | 服务文件 | 主应用逻辑 |
| `ui/tests/test-runner.html` | 服务文件 | 测试运行器 |
| `ui/tests/integration-test.html` | 服务文件 | 集成测试页面 |
| `wifi_densepose/main.py` | 检测目标 | FastAPI后端入口 |
| `example.env` | 配置参考 | 环境变量配置模板 |

### 7.1 使用示例

```bash
# 基本使用
cd /home/sansha/Github/RuView/ui
./start-ui.sh

# 访问应用
open http://localhost:3000

# 访问测试页面
open http://localhost:3000/tests/test-runner.html
```

### 7.2 Makefile集成
项目根目录的 `Makefile` 可能包含相关目标:
```makefile
ui:
    cd ui && ./start-ui.sh

ui-stop:
    pkill -f "http.server 3000"
```
