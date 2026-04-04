# Daemon Manager 深度研究

## 场景与职责

`daemon-manager.sh` 是 Claude Flow V3 的后台服务管理器，负责启动、停止和监控实时状态线更新所需的守护进程。该脚本管理 Swarm Monitor 和 Metrics Daemon 两个核心服务，为开发环境提供持续的系统状态监控和指标收集能力。

**核心职责：**
- 启动/停止 Swarm Monitor 守护进程(监控代理活动)
- 启动/停止 Metrics Daemon(基于 SQLite 的指标收集)
- 显示所有守护进程的实时状态
- 管理 PID 文件和日志文件
- 支持独立或批量管理服务

## 功能点目的

### 1. Swarm Monitor 管理 (start_swarm_monitor)
**目的：** 持续监控 agentic-flow 和相关进程的活动状态
**特性：**
- 可配置监控间隔(默认 30 秒)
- 通过 `swarm-monitor.sh` 脚本执行实际监控
- PID 文件管理防止重复启动

### 2. Metrics Daemon 管理 (start_metrics_daemon)
**目的：** 使用 SQLite 后端高效收集和存储指标
**特性：**
- 基于 Node.js 的守护进程
- 使用 `metrics-db.mjs` 实现
- 比 bash/JSON 方案快 10.5 倍
- 默认 60 秒更新间隔

### 3. 进程状态检测 (is_running)
**目的：** 可靠检测守护进程是否正在运行
**机制：**
- 检查 PID 文件存在性
- 验证进程 ID 是否活跃(`ps -p`)
- 防止僵尸 PID 文件

### 4. 服务状态显示 (show_status)
**目的：** 提供守护进程和系统状态的统一视图
**显示内容：**
- Swarm Monitor 运行状态
- Metrics Daemon 运行状态
- MCP Server 检测状态
- Agentic Flow 活动进程数
- 最新指标更新时间
- 活跃代理数量

## 具体技术实现

### 关键流程

```bash
# 启动所有守护进程
start_all(swarm_interval, metrics_interval)
  ├─ start_swarm_monitor(interval)
  │   ├─ 检查 is_running(SWARM_MONITOR_PID)
  │   ├─ nohup swarm-monitor.sh monitor interval &
  │   └─ 写入 PID 文件
  ├─ start_metrics_daemon(interval)
  │   ├─ 检查 is_running(METRICS_DAEMON_PID)
  │   ├─ nohup node metrics-db.mjs daemon interval &
  │   └─ 写入 PID 文件
  ├─ 执行初始检查
  └─ 显示状态

# 停止守护进程
stop_all()
  ├─ stop_daemon(SWARM_MONITOR_PID, "Swarm monitor")
  │   ├─ 读取 PID
  │   ├─ kill PID
  │   ├─ sleep 1，如仍运行则 kill -9
  │   └─ 删除 PID 文件
  └─ stop_daemon(METRICS_DAEMON_PID, "Metrics daemon")
```

### 目录和文件结构

```
.claude-flow/
├── pids/
│   ├── swarm-monitor.pid
│   └── metrics-daemon.pid
├── logs/
│   ├── daemon.log
│   ├── swarm-monitor.log
│   └── metrics-daemon.log
└── metrics/
    └── swarm-activity.json
```

### 核心命令

| 命令 | 用途 |
|------|------|
| `nohup ... &` | 后台启动守护进程 |
| `ps -p $pid` | 检查进程是否存在 |
| `kill $pid` | 优雅终止进程 |
| `kill -9 $pid` | 强制终止进程 |
| `ps aux \| grep agentic-flow` | 检测 Agentic Flow 进程 |

### 日志记录

```bash
log() {
    local msg="[$(date '+%Y-%m-%d %H:%M:%S')] $1"
    echo -e "${CYAN}$msg${RESET}"
    echo "$msg" >> "$DAEMON_LOG"  # 同时写入日志文件
}
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/daemon-manager.sh`
- **PID 目录：** `.claude-flow/pids/`
- **日志目录：** `.claude-flow/logs/`
- **指标目录：** `.claude-flow/metrics/`

### 调用关系
```
Manual Usage:
  daemon-manager.sh start [swarm_interval] [metrics_interval]
  daemon-manager.sh stop
  daemon-manager.sh restart [swarm_interval] [metrics_interval]
  daemon-manager.sh status
  daemon-manager.sh start-swarm [interval]
  daemon-manager.sh start-metrics [interval]

Integration:
  v3-quick-status.sh ──调用──> daemon-manager.sh status
  setup-mcp.sh ──可能──> daemon-manager.sh start
```

### 依赖脚本
- `swarm-monitor.sh` - 实际的 Swarm 监控逻辑
- `metrics-db.mjs` - SQLite 指标数据库守护进程

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `bash` | 脚本执行环境 | 是 |
| `nohup` | 后台进程守护 | 是 |
| `ps` | 进程查询 | 是 |
| `kill` | 进程终止 | 是 |
| `node` | Metrics Daemon 运行 | 是 |
| `date` | 日志时间戳 | 是 |

### 子进程依赖
- `swarm-monitor.sh` - 需要执行权限
- `metrics-db.mjs` - 需要 Node.js 环境和 sql.js 依赖

### 被依赖方
- 开发者手动管理
- 系统集成脚本
- 状态线显示组件

## 风险、边界与改进建议

### 已知风险

1. **PID 文件残留**
   - 系统崩溃或强制关机可能导致 PID 文件残留
   - 下次启动时误判为已在运行
   - **缓解：** `is_running()` 函数验证进程实际存在

2. **日志文件无限增长**
   - 长期运行的守护进程产生大量日志
   - **缓解：** 建议配合 logrotate 使用

3. **端口/资源冲突**
   - 多个项目同时运行可能产生资源冲突
   - **缓解：** 使用项目隔离的 PID/日志目录

4. **Node.js 版本兼容性**
   - `metrics-db.mjs` 使用 ESM，需要 Node.js 14+
   - **缓解：** 文档说明最低版本要求

### 边界条件

| 场景 | 行为 |
|------|------|
| 守护进程已在运行 | 输出 "already running"，返回 0 |
| PID 文件存在但进程死亡 | 检测为未运行，允许重新启动 |
| 停止时进程不存在 | 删除 PID 文件，输出 "not running" |
| 优雅终止失败 | 1秒后强制 kill -9 |
| 无活动进程 | 状态显示为 STOPPED/NOT DETECTED |

### 改进建议

1. **日志轮转**
   ```bash
   # 集成 logrotate 配置
   cat > /etc/logrotate.d/claude-flow << EOF
   $LOG_DIR/*.log {
       daily
       rotate 7
       compress
       delaycompress
       missingok
   }
   EOF
   ```

2. **systemd 集成**
   ```bash
   # 生成 systemd service 文件
   cat > ~/.config/systemd/user/claude-flow-daemon.service << EOF
   [Service]
   ExecStart=$SCRIPT_DIR/daemon-manager.sh start
   ExecStop=$SCRIPT_DIR/daemon-manager.sh stop
   Restart=on-failure
   EOF
   ```

3. **健康检查端点**
   ```bash
   # 添加健康检查命令
   daemon-manager.sh health
   # 返回: healthy/degraded/unhealthy
   ```

4. **资源限制**
   ```bash
   # 启动时设置资源限制
   ulimit -m 512000  # 内存限制 512MB
   nice -n 10 nohup ...  # 降低优先级
   ```

5. **自动恢复**
   ```bash
   # 检测到守护进程崩溃时自动重启
   if ! is_running "$PID_FILE"; then
       log "Daemon crashed, restarting..."
       start_xxx
   fi
   ```

6. **配置外部化**
   ```bash
   # 从配置文件读取默认间隔
   source .claude-flow/daemon.conf
   SWARM_INTERVAL=${SWARM_INTERVAL:-30}
   ```

### 性能特征

- **启动时间：** ~500ms (包括子进程启动)
- **内存占用：** ~20-50MB (Node.js 守护进程)
- **CPU 使用：** 低，主要在间隔检查时活跃
- **磁盘 I/O：** 定期写入日志和指标文件

### 使用示例

```bash
# 启动所有守护进程(默认间隔)
./daemon-manager.sh start

# 启动并自定义间隔
./daemon-manager.sh start 10 30  # 10s swarm, 30s metrics

# 查看状态
./daemon-manager.sh status

# 停止所有守护进程
./daemon-manager.sh stop

# 仅启动 Swarm Monitor
./daemon-manager.sh start-swarm 5  # 5秒间隔

# 重启
./daemon-manager.sh restart
```
