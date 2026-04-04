# swarm-monitor.sh 深度研究报告

## 文件信息
- **路径**: `.claude/helpers/swarm-monitor.sh`
- **大小**: 6,725 bytes
- **类型**: Bash 脚本
- **用途**: Claude Flow V3 Swarm 实时活动监控器

---

## 场景与职责

### 核心场景
`swarm-monitor.sh` 是 Claude Flow V3 Swarm 集群的**进程级监控基础设施**，主要用于：

1. **实时活动检测**: 监控 agentic-flow 和 MCP 进程活动
2. **指标自动更新**: 根据检测到的进程更新 Swarm 活动指标
3. **持续监控模式**: 后台守护进程式监控
4. **性能基准触发**: 在检测到活动时触发性能检查

### 主要职责
- 检测 agentic-flow 相关进程
- 检测 MCP 服务器进程
- 估算活跃 Agent 数量
- 更新 `swarm-activity.json` 指标文件
- 调用 `update-v3-progress.sh` 同步 Agent 计数
- 支持单次检查和持续监控两种模式

---

## 功能点目的

### 1. 进程计数 (count_active_processes)
**目的**: 通过 `ps aux` 检测 Swarm 相关进程
- **agentic-flow 进程**: `grep -E "agentic-flow"`，排除自身和 monitor
- **MCP 进程**: `grep -E "mcp.*start"`
- **Agent 进程**: `grep -E "(agent|swarm|coordinator)"`
- **启发式计算**: 如果 agent_count 为 0 但有 agentic-flow 进程，使用 `agentic_flow_count / 2` 估算

### 2. 指标更新 (update_activity_metrics)
**目的**: 将进程检测转换为结构化指标
- 调用 `update-v3-progress.sh agent <count>` 更新进度
- 生成 `swarm-activity.json` 文件
- 数据结构包含:
  - `timestamp`: ISO 8601 格式时间戳
  - `processes`: agentic_flow、mcp_server、estimated_agents 计数
  - `swarm`: active、agent_count、coordination_active 布尔值
  - `integration`: agentic_flow_active、mcp_active 布尔值

### 3. 持续监控 (monitor_continuous)
**目的**: 后台实时监控 Swarm 活动
- 可配置监控间隔 (默认 5 秒)
- 状态变化时才更新 (避免冗余写入)
- 彩色日志输出
- 支持 Ctrl+C 优雅退出

### 4. 单次检查 (check_once)
**目的**: 快速获取当前 Swarm 状态
- 执行一次进程检测
- 更新指标文件
- 输出检测结果
- 触发性能检查 (调用 `perf-worker.sh`)

---

## 具体技术实现

### 关键数据结构

```bash
# 进程信息格式 (字符串)
"agentic:3 mcp:1 agents:2"
# 字段说明:
# - agentic: agentic-flow 进程数
# - mcp: MCP 服务器进程数
# - agents: 估算的活跃 Agent 数
```

```json
// swarm-activity.json 结构
{
  "timestamp": "2026-04-05T05:43:32+08:00",
  "processes": {
    "agentic_flow": 3,
    "mcp_server": 1,
    "estimated_agents": 2
  },
  "swarm": {
    "active": true,
    "agent_count": 2,
    "coordination_active": true
  },
  "integration": {
    "agentic_flow_active": true,
    "mcp_active": true
  }
}
```

### 关键流程

#### 1. 进程检测流程
```bash
count_active_processes() {
  # 1. 统计 agentic-flow 进程
  agentic_flow_count=$(ps aux | grep -E "agentic-flow" | grep -v grep | grep -v "swarm-monitor" | wc -l)
  
  # 2. 统计 MCP 进程
  mcp_count=$(ps aux | grep -E "mcp.*start" | grep -v grep | wc -l)
  
  # 3. 统计 Agent 进程
  agent_count=$(ps aux | grep -E "(agent|swarm|coordinator)" | grep -v grep | grep -v "swarm-monitor" | wc -l)
  
  # 4. 启发式计算总 Agent 数
  if [ "$agentic_flow_count" -gt 0 ]; then
    if [ "$agent_count" -gt 0 ]; then
      total_agents="$agent_count"
    else
      total_agents=$((agentic_flow_count / 2))
      # 确保至少为 1
      if [ "$total_agents" -eq 0 ]; then
        total_agents=1
      fi
    fi
  fi
  
  # 5. 输出格式: "agentic:N mcp:N agents:N"
  echo "agentic:$agentic_flow_count mcp:$mcp_count agents:$total_agents"
}
```

#### 2. 指标更新流程
```bash
update_activity_metrics() {
  # 1. 解析进程信息
  agentic_count=$(echo "$1" | cut -d' ' -f1 | cut -d':' -f2)
  mcp_count=$(echo "$1" | cut -d' ' -f2 | cut -d':' -f2)
  agent_count=$(echo "$1" | cut -d' ' -f3 | cut -d':' -f2)
  
  # 2. 调用 update-v3-progress.sh 更新 Agent 计数
  "$UPDATE_SCRIPT" agent "$agent_count" >/dev/null 2>&1
  
  # 3. 确定集成状态
  integration_status=$([ "$agentic_count" -gt 0 ] || [ "$mcp_count" -gt 0 ] && echo "true" || echo "false")
  
  # 4. 生成 swarm-activity.json
  cat > "$activity_file" << EOF
{
  "timestamp": "$(date -Iseconds)",
  "processes": {
    "agentic_flow": $agentic_count,
    "mcp_server": $mcp_count,
    "estimated_agents": $agent_count
  },
  "swarm": {
    "active": $([ "$agent_count" -gt 0 ] && echo "true" || echo "false"),
    "agent_count": $agent_count,
    "coordination_active": $([ "$agentic_count" -gt 0 ] && echo "true" || echo "false")
  },
  "integration": {
    "agentic_flow_active": $integration_status,
    "mcp_active": $([ "$mcp_count" -gt 0 ] && echo "true" || echo "false")
  }
}
EOF
}
```

#### 3. 持续监控流程
```bash
monitor_continuous() {
  local monitor_interval="${1:-5}"
  local last_state=""
  local current_state=""
  
  log "Starting continuous swarm monitoring (interval: ${monitor_interval}s)"
  
  while true; do
    # 1. 获取当前状态
    current_state=$(count_active_processes)
    
    # 2. 状态变化时才更新
    if [ "$current_state" != "$last_state" ]; then
      update_activity_metrics "$current_state"
      
      # 3. 输出彩色日志
      if [ "$agent_count" -gt 0 ] || [ "$agentic_count" -gt 0 ]; then
        success "Swarm activity detected: $current_state"
      else
        warn "No swarm activity detected"
      fi
      
      last_state="$current_state"
    fi
    
    # 4. 休眠
    sleep "$monitor_interval"
  done
}
```

---

## 关键代码路径与文件引用

### 操作文件路径
| 路径 | 用途 |
|-----|------|
| `.claude-flow/metrics/swarm-activity.json` | 活动指标输出 |

### 调用脚本
| 脚本 | 用途 |
|-----|------|
| `update-v3-progress.sh` | 更新 Agent 计数 |
| `perf-worker.sh` | 性能基准检查 |

### 命令行接口

```bash
# 持续监控
swarm-monitor.sh monitor [interval_seconds]   # 默认 5 秒
swarm-monitor.sh continuous [interval_seconds]

# 单次检查
swarm-monitor.sh check
swarm-monitor.sh once

# 查看状态
swarm-monitor.sh status                       # 显示 swarm-activity.json

# 帮助
swarm-monitor.sh help
```

---

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|-----|------|------|
| `bash` | 脚本执行 | 是 |
| `ps` | 进程列表 | 是 |
| `grep` | 模式匹配 | 是 |
| `wc` | 计数 | 是 |
| `date` | 时间戳 | 是 |
| `cut` | 字符串解析 | 是 |
| `jq` | JSON 格式化 (可选) | 否 |

### 被调用方
- `statusline.cjs`: 读取 `swarm-activity.json` 显示 Swarm 状态
- 可能被守护进程或 CI/CD 调用

---

## 风险、边界与改进建议

### 潜在风险

1. **进程检测不可靠**
   - `grep -E "agentic-flow"` 可能匹配到日志文件查看器等非目标进程
   - `grep -v grep` 和 `grep -v "swarm-monitor"` 可能不足以排除所有干扰
   - 建议: 使用更精确的匹配，如 `pgrep -f "agentic-flow"` 或检查 PID 文件

2. **启发式估算不准确**
   - `agentic_flow_count / 2` 是经验值，可能不准确
   - 建议: 使用 Agent 自身的注册机制（如写入 PID 文件）

3. **ps 命令性能**
   - 高频调用 `ps aux` 在进程数多的系统上可能有性能开销
   - 建议: 使用 `/proc` 文件系统直接读取

4. **竞争条件**
   - 与 `update-v3-progress.sh` 同时写入 JSON 文件
   - 建议: 使用文件锁或原子写入

### 边界情况

1. **无进程**: 所有计数为 0，swarm.active = false
2. **仅 MCP**: agentic_flow = 0，但 integration.mcp_active = true
3. **大量进程**: 输出格式仍为字符串，不会溢出

### 改进建议

1. **使用 PID 文件**: Agent 启动时写入 PID，监控器读取 PID 文件
2. **添加健康检查**: 不仅检测存在，还检测响应性
3. **使用 netstat/ss**: 检测端口监听状态作为辅助指标
4. **集成 systemd**: 如果系统使用 systemd，使用 systemctl 状态
5. **添加阈值告警**: 当 Agent 数低于/高于阈值时告警
6. **历史趋势**: 记录活动历史，支持趋势分析
