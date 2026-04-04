# swarm-activity.json 研究报告

## 文件基本信息

- **路径**: `.claude-flow/metrics/swarm-activity.json`
- **大小**: 337 bytes
- **格式**: JSON
- **所属系统**: Claude Flow V3 集群活动监控系统

---

## 场景与职责

### 核心场景
`swarm-activity.json` 是 Claude Flow V3 **集群活动监控模块**的实时指标文件，用于追踪多代理系统的运行时状态。该文件由 **swarm-monitor.sh** 守护进程持续更新，提供 agentic-flow 进程、MCP 服务器和估计代理数量的实时监控数据。

### 主要职责
1. **进程活动监控**: 实时检测 agentic-flow 和 MCP 服务器进程数量
2. **代理数量估计**: 基于进程信息估算活跃代理数量
3. **集群状态追踪**: 监控集群是否活跃、协调是否进行中
4. **集成状态报告**: 报告 agentic-flow 和 MCP 的活跃状态
5. **时间戳记录**: 记录数据更新时间，判断信息新鲜度

---

## 功能点目的

### 数据结构解析
```json
{
  "timestamp": "2026-02-28T16:04:10.842Z",  // 数据更新时间戳
  "processes": {                              // 进程统计
    "agentic_flow": 0,                        // agentic-flow 进程数
    "mcp_server": 0,                          // MCP 服务器进程数
    "estimated_agents": 0                     // 估计的代理数量
  },
  "swarm": {                                  // 集群状态
    "active": false,                          // 集群是否活跃
    "agent_count": 0,                         // 代理计数
    "coordination_active": false              // 协调是否进行中
  },
  "integration": {                            // 集成状态
    "agentic_flow_active": false,             // agentic-flow 是否活跃
    "mcp_active": false                       // MCP 是否活跃
  },
  "_initialized": true                        // 初始化标记
}
```

### 各字段功能目的

| 字段 | 类型 | 目的 |
|------|------|------|
| `timestamp` | string | 数据最后更新时间，用于判断信息新鲜度 |
| `processes.agentic_flow` | number | 检测到的 agentic-flow 相关进程数量 |
| `processes.mcp_server` | number | 检测到的 MCP 服务器进程数量 |
| `processes.estimated_agents` | number | 基于进程数估算的实际代理数量 |
| `swarm.active` | boolean | 集群整体活跃状态（有代理运行时为 true） |
| `swarm.agent_count` | number | 当前活跃代理数量（与 estimated_agents 一致） |
| `swarm.coordination_active` | boolean | 协调机制是否正在运行 |
| `integration.agentic_flow_active` | boolean | agentic-flow 集成是否活跃 |
| `integration.mcp_active` | boolean | MCP 服务器集成是否活跃 |
| `_initialized` | boolean | 文件已初始化标记，避免空文件误判 |

---

## 具体技术实现

### 关键流程

#### 1. 活动监控触发流程
```
用户执行 daemon-manager.sh start
    ↓
启动 swarm-monitor.sh monitor [interval]
    ↓
每 N 秒（默认 5 秒）执行 count_active_processes
    ↓
更新 swarm-activity.json
    ↓
状态变化时输出日志
```

#### 2. 进程检测详细流程（基于 swarm-monitor.sh）

**阶段 1: 进程计数**
```bash
count_active_processes() {
  # 统计 agentic-flow 进程（排除自身和监控进程）
  agentic_flow_count=$(ps aux 2>/dev/null | grep -E "agentic-flow" \
    | grep -v grep | grep -v "swarm-monitor" | wc -l)
  
  # 统计 MCP 服务器进程
  mcp_count=$(ps aux 2>/dev/null | grep -E "mcp.*start" \
    | grep -v grep | wc -l)
  
  # 统计代理进程
  agent_count=$(ps aux 2>/dev/null | grep -E "(agent|swarm|coordinator)" \
    | grep -v grep | grep -v "swarm-monitor" | wc -l)
}
```

**阶段 2: 代理数量估算**
```bash
# 启发式估算逻辑
if [ "$agentic_flow_count" -gt 0 ]; then
  if [ "$agent_count" -gt 0 ]; then
    total_agents="$agent_count"  # 使用实际计数
  else
    # 启发式：管理进程与代理进程比例约为 1:1
    total_agents=$((agentic_flow_count / 2))
    # 确保至少有 1 个代理
    if [ "$total_agents" -eq 0 ] && [ "$agentic_flow_count" -gt 0 ]; then
      total_agents=1
    fi
  fi
fi
```

**阶段 3: 状态判断**
```bash
# 集成状态
integration_status="false"
if [ "$agentic_count" -gt 0 ] || [ "$mcp_count" -gt 0 ]; then
  integration_status="true"
fi

# 集群活跃状态
swarm_active=$([ "$agent_count" -gt 0 ] && echo "true" || echo "false")

# 协调状态
coordination_active=$([ "$agentic_count" -gt 0 ] && echo "true" || echo "false")
```

#### 3. 状态变化检测
```bash
monitor_continuous() {
  local last_state=""
  local current_state=""
  
  while true; do
    current_state=$(count_active_processes)
    
    # 仅状态变化时更新（减少 I/O）
    if [ "$current_state" != "$last_state" ]; then
      update_activity_metrics "$current_state"
      last_state="$current_state"
    fi
    
    sleep "$monitor_interval"
  done
}
```

### 数据结构

#### 内部存储格式
```typescript
interface SwarmActivity {
  timestamp: string;           // ISO 8601
  processes: {
    agentic_flow: number;
    mcp_server: number;
    estimated_agents: number;
  };
  swarm: {
    active: boolean;
    agent_count: number;
    coordination_active: boolean;
  };
  integration: {
    agentic_flow_active: boolean;
    mcp_active: boolean;
  };
  _initialized?: boolean;
}
```

#### 进程信息格式（内部使用）
```bash
# count_active_processes 输出格式
"agentic:2 mcp:1 agents:1"
# 格式: agentic:<count> mcp:<count> agents:<count>
```

### 协议与命令

#### 读取命令
```bash
# 直接读取
cat .claude-flow/metrics/swarm-activity.json

# 使用 jq 解析
jq '.swarm.active' .claude-flow/metrics/swarm-activity.json
jq '.processes.estimated_agents' .claude-flow/metrics/swarm-activity.json
```

#### 启动监控
```bash
# 启动守护进程（默认 30 秒间隔）
.claude/helpers/daemon-manager.sh start

# 启动集群监控（自定义 5 秒间隔）
.claude/helpers/swarm-monitor.sh monitor 5

# 单次检查
.claude/helpers/swarm-monitor.sh check

# 查看状态
.claude/helpers/swarm-monitor.sh status
```

---

## 关键代码路径与文件引用

### 生成/更新该文件的代码

| 文件 | 角色 | 相关逻辑 |
|------|------|----------|
| `.claude/helpers/swarm-monitor.sh` | 集群监控器 | 检测进程，生成活动指标 |
| `.claude/helpers/daemon-manager.sh` | 守护进程管理 | 启动和管理监控进程 |
| `.claude/helpers/sync-v3-metrics.sh` | 指标同步器 | 更新集群相关指标 |

### 消费该文件的代码

| 文件 | 角色 | 消费方式 |
|------|------|----------|
| `.claude/helpers/v3-quick-status.sh` | 快速状态显示 | 显示集群活跃状态 |
| `.claude/helpers/daemon-manager.sh` | 守护进程管理 | 显示最后更新时间和代理数 |
| `CAPABILITIES.md` | 能力文档 | 引用集群监控能力 |

### 依赖的系统接口

| 接口 | 用途 |
|------|------|
| `ps aux` | 获取进程列表 |
| `grep -E` | 正则匹配进程名 |
| `wc -l` | 统计进程数量 |

---

## 依赖与外部交互

### 上游依赖（输入）

```
系统进程
    ├── agentic-flow 进程
    │   ├── 主进程
    │   ├── 工作进程
    │   └── 协调进程
    ├── MCP 服务器进程
    │   ├── MCP 主进程
    │   └── 工具提供者进程
    └── 代理进程
        ├── swarm 进程
        ├── agent 进程
        └── coordinator 进程
```

### 下游消费（输出）

```
swarm-activity.json
    ├── CLI 状态显示
    │   └── "Swarm: ACTIVE (3 agents) | MCP: RUNNING"
    ├── 监控仪表盘
    │   └── 实时集群拓扑图
    ├── 自动扩缩容决策
    │   └── agent_count < threshold 时触发扩容
    └── 健康检查
        └── active === false 时发出警报
```

### 外部系统交互

| 系统 | 交互方式 | 说明 |
|------|----------|------|
| OS Process API | 读取 | `ps aux` 获取进程信息 |
| Agentic Flow | 监控 | 检测 agentic-flow 进程存在 |
| MCP Server | 监控 | 检测 MCP 服务器进程存在 |
| perf-worker.sh | 调用 | 检测到活动时触发性能检查 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 进程名误判风险
- **问题**: `grep -E "agentic-flow"` 可能匹配到日志文件中的文本而非实际进程
- **影响**: 虚报活动状态，导致错误的状态显示
- **缓解**: 使用 `pgrep` 或检查 PID 存在性

#### 2. 代理数量估算不准确
- **问题**: 启发式 `agentic_flow_count / 2` 可能严重偏离实际代理数
- **影响**: 扩缩容决策基于错误数据
- **缓解**: 实现代理注册表，直接查询活跃代理

#### 3. 跨平台兼容性
- **问题**: `ps aux` 在 Windows 上不可用
- **影响**: Windows 开发环境无法使用集群监控
- **缓解**: 使用 Node.js `process` API 或 PowerShell 命令

#### 4. 性能开销
- **问题**: 高频监控（如 1 秒间隔）持续执行 `ps aux`
- **影响**: CPU 使用率增加
- **缓解**: 使用事件驱动监控（如进程退出事件）

### 边界条件

| 边界条件 | 行为 |
|----------|------|
| 无 agentic-flow 进程 | `swarm.active: false`，`estimated_agents: 0` |
| 大量进程（>1000） | `ps aux` 可能变慢，但功能正常 |
| 权限不足 | 只能看到当前用户进程，可能漏报 |
| 进程快速启停 | 可能捕获不到短暂存在的代理 |
| 僵尸进程 | 可能被误计为活跃代理 |

### 改进建议

#### 1. 增强进程检测
```bash
# 使用 pgrep 替代 grep + ps
agentic_flow_count=$(pgrep -c "agentic-flow" 2>/dev/null || echo 0)

# 验证 PID 存在性
for pid in $(pgrep "agentic-flow"); do
  if kill -0 "$pid" 2>/dev/null; then
    ((valid_count++))
  fi
done
```

#### 2. 代理注册表机制
```json
{
  "timestamp": "2026-02-28T16:04:10.842Z",
  "processes": { ... },
  "registry": {
    "agents": [
      {"id": "agent-001", "type": "coder", "pid": 12345, "status": "busy"},
      {"id": "agent-002", "type": "tester", "pid": 12346, "status": "idle"}
    ],
    "lastHeartbeat": "2026-02-28T16:04:05.000Z"
  }
}
```

#### 3. 历史趋势记录
```json
{
  "timestamp": "2026-02-28T16:04:10.842Z",
  "history": {
    "agentCount": [
      {"time": "16:00", "count": 2},
      {"time": "16:05", "count": 5},
      {"time": "16:10", "count": 3}
    ],
    "uptimeSeconds": 3600
  }
}
```

#### 4. 平台兼容性
```javascript
// 使用 Node.js 实现跨平台监控
const { exec } = require('child_process');

function getProcessCount(pattern) {
  const cmd = process.platform === 'win32'
    ? `Get-Process | Where-Object {$_.Name -like "*${pattern}*"} | Measure-Object | Select-Object -ExpandProperty Count`
    : `ps aux | grep -E "${pattern}" | grep -v grep | wc -l`;
  
  return new Promise((resolve) => {
    exec(cmd, (err, stdout) => resolve(parseInt(stdout) || 0));
  });
}
```

#### 5. 事件驱动监控
```bash
# 使用 inotify 监控进程文件（Linux）
inotifywait -m /proc/ -e create -e delete |
  while read path action file; do
    if [[ "$file" =~ ^[0-9]+$ ]]; then
      update_swarm_activity
    fi
  done
```

#### 6. 健康评分
```json
{
  "health": {
    "score": 85,
    "checks": {
      "processesResponsive": true,
      "coordinationFunctional": true,
      "mcpConnected": true,
      "agentRatioHealthy": false  // agent/process 比例异常
    }
  }
}
```

#### 7. 资源使用监控
```json
{
  "resources": {
    "cpuPercent": 15.5,
    "memoryMb": 256,
    "agentEfficiency": 0.85  // 任务完成数 / 代理数 / 时间
  }
}
```

---

## 相关命令速查

```bash
# 查看集群活动状态
cat .claude-flow/metrics/swarm-activity.json | jq

# 启动集群监控
.claude/helpers/daemon-manager.sh start

# 单次检查
.claude/helpers/swarm-monitor.sh check

# 持续监控（每 3 秒）
.claude/helpers/swarm-monitor.sh monitor 3

# 查看监控状态
.claude/helpers/swarm-monitor.sh status

# 查看守护进程状态
.claude/helpers/daemon-manager.sh status

# 手动检查进程
ps aux | grep -E "agentic-flow|mcp" | grep -v grep

# 查看所有 worker 状态
.claude/helpers/worker-manager.sh status
```
