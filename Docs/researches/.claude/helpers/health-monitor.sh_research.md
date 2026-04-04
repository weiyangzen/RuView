# Health Monitor Worker 深度研究

## 场景与职责

`health-monitor.sh` 是 Claude Flow V3 的健康监控工作器，负责定期检查系统资源使用情况和关键进程状态。该脚本作为系统稳定性的守护者，在资源紧张或系统异常时提供早期预警。

**核心职责：**
- 监控磁盘使用情况(使用率、剩余空间)
- 监控内存使用情况(总量、使用量、使用率)
- 监控进程数量(Node.js、agentic-flow)
- 监控 CPU 负载
- 监控文件描述符使用
- 生成健康报告并标记状态(healthy/warning/critical)

## 功能点目的

### 1. 磁盘监控
**目的：** 防止磁盘空间耗尽导致系统故障
**指标：**
- 使用率百分比(`df -h`)
- 剩余空间大小

**阈值：**
- >90%: critical 状态
- >80%: warning 状态

### 2. 内存监控
**目的：** 检测内存压力，预防 OOM
**指标：**
- 总内存(MB)
- 已用内存(MB)
- 使用率百分比

**阈值：**
- >90%: critical 状态
- >80%: warning 状态

### 3. 进程监控
**目的：** 了解系统负载和组件运行状态
**监控对象：**
- Node.js 进程数
- agentic-flow 进程数

### 4. CPU 负载监控
**目的：** 检测系统计算压力
**指标：** 1分钟平均负载(`/proc/loadavg`)

### 5. 文件描述符监控
**目的：** 防止 FD 耗尽
**指标：** 当前 shell 的 FD 使用数

## 具体技术实现

### 关键流程

```bash
# 健康检查流程
check_health()
  ├─ 获取磁盘使用率
  │   └─ df -h "$PROJECT_ROOT" | awk 'NR==2 {print $5}' | tr -d '%'
  ├─ 获取内存统计
  │   └─ free -m | awk '/Mem:/ {print $2,$3}'
  ├─ 计算内存使用率
  │   └─ mem_used * 100 / (mem_total + 1)
  ├─ 获取进程数
  │   ├─ pgrep -c node
  │   └─ ps aux | grep -c "agentic-flow"
  ├─ 获取 CPU 负载
  │   └─ cat /proc/loadavg | awk '{print $1}'
  ├─ 获取 FD 使用数
  │   └─ ls /proc/$$/fd | wc -l
  ├─ 评估健康状态
  │   ├─ 检查磁盘阈值
  │   ├─ 检查内存阈值
  │   └─ 设置 status/warnings
  ├─ 生成 JSON 报告
  │   └─ 写入 $HEALTH_FILE
  └─ 更新最后运行时间
```

### 数据结构

```json
{
  "status": "healthy|warning|critical",
  "timestamp": "2024-01-30T14:30:00+08:00",
  "disk": {
    "usage_pct": 45,
    "free": "120G"
  },
  "memory": {
    "total_mb": 16384,
    "used_mb": 8192,
    "usage_pct": 50
  },
  "processes": {
    "node": 5,
    "agentic_flow": 2
  },
  "load_avg": 1.23,
  "fd_used": 12,
  "warnings": "disk_high memory_high"
}
```

### 核心命令

| 命令 | 用途 |
|------|------|
| `df -h` | 磁盘空间统计 |
| `free -m` | 内存统计(MB) |
| `pgrep -c node` | Node 进程计数 |
| `ps aux \| grep agentic-flow` | agentic-flow 进程检测 |
| `cat /proc/loadavg` | CPU 负载 |
| `ls /proc/$$/fd` | 文件描述符列表 |

### 阈值逻辑

```bash
# 磁盘检查
if [ "$disk_usage" -gt 90 ]; then
  status="critical"
  warnings="$warnings disk_full"
elif [ "$disk_usage" -gt 80 ]; then
  status="warning"
  warnings="$warnings disk_high"
fi

# 内存检查
if [ "$mem_pct" -gt 90 ]; then
  status="critical"
  warnings="$warnings memory_full"
elif [ "$mem_pct" -gt 80 ]; then
  [ "$status" != "critical" ] && status="warning"
  warnings="$warnings memory_high"
fi
```

## 关键代码路径与文件引用

### 内部路径
- **脚本位置：** `.claude/helpers/health-monitor.sh`
- **输出文件：** `.claude-flow/metrics/health.json`
- **节流文件：** `.claude-flow/metrics/.health-last-run`

### 调用关系
```
daemon-manager.sh (start-metrics)
  └── metrics-db.mjs daemon
       └── 可能触发 health-monitor.sh check

Manual Usage:
  health-monitor.sh [run|check|force|status]
```

### 集成点
- `metrics-db.mjs` - 可能读取 health.json
- 监控仪表板 - 显示健康状态
- 告警系统 - 基于 critical 状态触发

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| `bash` | 脚本执行环境 | 是 |
| `df` | 磁盘统计 | 是 |
| `free` | 内存统计 | 是 |
| `pgrep` | 进程查询 | 是 |
| `ps` | 进程列表 | 是 |
| `awk` | 文本处理 | 是 |
| `jq` | JSON 输出(仅 status) | 否 |
| `date` | 时间戳 | 是 |

### 被依赖方
- Metrics 守护进程定期调用
- 健康检查仪表板
- 自动化告警系统

## 风险、边界与改进建议

### 已知风险

1. **Linux 专用命令**
   - `free`, `/proc/loadavg` 是 Linux 特有
   - macOS/Windows 不兼容
   - **缓解：** 添加平台检测和适配

2. **容器环境限制**
   - 容器中 `/proc` 可能受限
   - `df` 可能显示宿主机信息
   - **缓解：** 检测容器环境，调整采集方式

3. **瞬时峰值遗漏**
   - 5分钟间隔可能遗漏短暂峰值
   - **缓解：** 缩短间隔或集成持续监控

4. **无历史趋势**
   - 仅保存当前状态，无历史数据
   - **缓解：** 追加模式写入时间序列数据

### 边界条件

| 场景 | 行为 |
|------|------|
| 首次运行 | 立即执行检查 |
| 5分钟内重复调用 | 跳过，输出 "Skipping (throttled)" |
| 命令不可用 | 返回 0 或空值(如 `free` 缺失) |
| 权限不足 | 部分指标可能失败，继续执行 |
| 非 Linux 系统 | 部分指标无法获取 |

### 改进建议

1. **跨平台支持**
   ```bash
   # 检测操作系统
   case "$(uname -s)" in
     Linux)
       mem_total=$(free -m | awk '/Mem:/ {print $2}')
       ;;
     Darwin)
       mem_total=$(vm_stat | grep "Pages free" | awk '{print $3}' | tr -d '.')
       mem_total=$((mem_total * 4096 / 1024 / 1024))
       ;;
   esac
   ```

2. **历史数据记录**
   ```bash
   # 追加到时间序列文件
   echo "$(date +%s),$disk_usage,$mem_pct,$load_avg" \
     >> .claude-flow/metrics/health-history.csv
   ```

3. **更细粒度监控**
   ```bash
   # 添加更多指标
   # - 网络 I/O
   # - GPU 使用率
   # - 温度传感器
   # - 电池状态
   ```

4. **告警集成**
   ```bash
   # critical 状态时发送通知
   if [ "$status" = "critical" ]; then
     notify-send "Claude Flow Alert" "System health critical: $warnings"
     # 或调用 webhook
     curl -X POST "$WEBHOOK_URL" -d "{\"status\":\"critical\"}"
   fi
   ```

5. **趋势分析**
   ```bash
   # 计算增长率
   if [ -f "$HEALTH_FILE" ]; then
     prev_disk=$(jq -r '.disk.usage_pct' "$HEALTH_FILE")
     disk_growth=$((disk_usage - prev_disk))
   fi
   ```

6. **配置化阈值**
   ```bash
   # 从配置文件读取
   DISK_WARNING=${DISK_WARNING:-80}
   DISK_CRITICAL=${DISK_CRITICAL:-90}
   MEM_WARNING=${MEM_WARNING:-80}
   MEM_CRITICAL=${MEM_CRITICAL:-90}
   ```

### 性能特征

- **执行时间：** ~50-200ms
- **资源消耗：** 极低
- **节流：** 5分钟冷却期
- **I/O：** 读取系统统计文件

### 使用示例

```bash
# 立即执行检查
./health-monitor.sh run

# 检查(带节流)
./health-monitor.sh check

# 查看状态
./health-monitor.sh status
# 输出: Status: healthy | Disk: 45% | Memory: 50% | Load: 1.23

# 强制重新检查
./health-monitor.sh force
```
