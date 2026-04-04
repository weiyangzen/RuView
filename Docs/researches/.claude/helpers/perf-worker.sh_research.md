# perf-worker.sh 深度研究文档

## 1. 场景与职责

`perf-worker.sh` 是 Claude Flow V3 的性能基准测试工作器，负责定期运行性能测试并更新系统指标。通过测量搜索速度、内存效率和启动时间，为系统优化提供数据支持。

**核心职责：**
- 定期执行性能基准测试（默认5分钟节流）
- 测量代码搜索速度
- 监控 Node.js/agentic-flow 内存使用
- 测试 agentic-flow 启动响应时间
- 更新 performance.json 指标文件
- 支持深度分析模式（agentic-flow 代理）

## 2. 功能点目的

### 2.1 节流控制 (should_run)
- **目的**：控制测试频率
- **间隔**：300秒（5分钟）
- **机制**：`.perf-last-run` 时间戳文件

### 2.2 搜索基准 (benchmark_search)
- **目的**：测量代码库搜索性能
- **方法**：`find` + `grep` 遍历 v3 TypeScript 文件
- **基准**：100ms
- **输出**：相对改进倍数（如 "1.5x"）

### 2.3 内存基准 (benchmark_memory)
- **目的**：评估内存效率
- **方法**：`ps aux` 统计 node/agentic 进程 RSS
- **基准**：4GB
- **输出**：内存减少百分比

### 2.4 启动基准 (benchmark_startup)
- **目的**：测量 agentic-flow 响应速度
- **方法**：`npx agentic-flow@alpha --version`
- **超时**：5秒
- **输出**：启动时间（毫秒）

### 2.5 深度分析 (run_deep_benchmark)
- **目的**：触发 agentic-flow 性能分析代理
- **命令**：`npx agentic-flow@alpha --agent perf-analyzer`
- **模式**：后台异步执行

## 3. 具体技术实现

### 3.1 搜索测试实现
```bash
benchmark_search() {
  local start=$(date +%s%3N)  # 毫秒时间戳
  
  find "$PROJECT_ROOT/v3" -name "*.ts" -type f 2>/dev/null | \
    xargs grep -l "function\|class\|interface" 2>/dev/null | \
    wc -l > /dev/null
  
  local end=$(date +%s%3N)
  local duration=$((end - start))
  
  # 计算改进倍数
  local baseline=100
  local improvement=$(echo "scale=2; $baseline / $duration" | bc 2>/dev/null || echo "1.0")
  echo "${improvement}x"
}
```

### 3.2 内存计算
```bash
benchmark_memory() {
  # RSS 列（第6列），单位 KB
  local node_mem=$(ps aux 2>/dev/null | \
    grep -E "(node|agentic)" | \
    grep -v grep | \
    awk '{sum += $6} END {print int(sum/1024)}')  # 转换为 MB
  
  local baseline_mem=4000  # 4GB
  local reduction=$(echo "scale=0; 100 - ($node_mem * 100 / $baseline_mem)" | bc 2>/dev/null || echo "0")
  
  # 确保非负
  if [ "$reduction" -lt 0 ]; then reduction=0; fi
  echo "${reduction}%"
}
```

### 3.3 JSON 更新
```bash
jq --arg search "$search_speed" \
   --arg memory "$memory_reduction" \
   --arg startup "$startup_time" \
   --arg speedup "${speedup_num}x" \
   --arg updated "$(date -Iseconds)" \
   '.search.improvement = $search |
    .memory.reduction = $memory |
    .startupTime.current = $startup |
    .flashAttention.speedup = $speedup |
    ."last-updated" = $updated' \
   "$PERF_FILE" > "$PERF_FILE.tmp" && mv "$PERF_FILE.tmp" "$PERF_FILE"
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude-flow/metrics/performance.json` | 性能指标存储 |
| `.claude-flow/metrics/.perf-last-run` | 节流时间戳 |
| `v3/` | 搜索测试目标目录 |

### 4.2 CLI 接口
```bash
./perf-worker.sh [run|deep|check|force|status]
```

| 命令 | 功能 |
|------|------|
| run/benchmark | 立即执行基准测试 |
| deep | 触发深度分析代理 |
| check | 检查节流后执行（默认） |
| force | 忽略节流强制执行 |
| status | 显示当前指标 |

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| find | 文件遍历 | 是 |
| grep | 内容搜索 | 是 |
| xargs | 参数传递 | 是 |
| ps | 进程统计 | 是 |
| awk | 数值计算 | 是 |
| bc | 浮点运算 | 否 |
| jq | JSON 更新 | 否 |
| npx | agentic-flow 调用 | 否 |

### 5.2 调用方
- `worker-manager.sh`: 定期调度（5分钟间隔）
- 用户/CI: 手动执行

### 5.3 被调用方
- `agentic-flow@alpha`: 深度分析代理

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **ps 命令解析不可靠**
   - 现状：基于列位置提取 RSS
   - 风险：不同系统 ps 输出格式差异
   - 示例：macOS 和 Linux 的列顺序不同

2. **find/grep 测试过于简单**
   - 现状：仅测试文件遍历和字符串匹配
   - 问题：不能代表实际工作负载
   - 建议：添加实际模式搜索测试

3. **内存计算不准确**
   - 现状：仅统计 node/agentic 进程
   - 遗漏：SQLite、系统缓存等
   - 建议：使用 cgroup 或容器统计

4. **agentic-flow 调用可能失败**
   - 现状：`timeout 5` 但失败时无处理
   - 风险：网络问题导致测试失败

5. **jq 依赖导致功能降级**
   - 现状：无 jq 时无法更新指标
   - 建议：添加纯 Bash JSON 更新回退

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| v3 目录不存在 | find 返回空，测试仍完成 |
| 无 node 进程 | node_mem 为空，返回 0% |
| bc 未安装 | 回退到 1.0x/0% |
| jq 未安装 | 输出警告，不更新文件 |
| performance.json 不存在 | jq 命令失败 |
| agentic-flow 超时 | timeout 返回 124，计入耗时 |

### 6.3 改进建议

1. **跨平台 ps 解析**
   ```bash
   case "$(uname -s)" in
     Linux*) ps aux ... ;;
     Darwin*) ps -ax -o rss,comm ... ;;
     CYGWIN*|MINGW*) tasklist ... ;;
   esac
   ```

2. **实际工作负载测试**
   ```bash
   benchmark_hnsw() {
     # 使用 learning-service.mjs 进行实际 HNSW 搜索
     node "$SCRIPT_DIR/learning-service.mjs" benchmark
   }
   ```

3. **更准确的内存统计**
   ```bash
   # 使用 /proc/pid/status 获取详细内存信息
   for pid in $(pgrep -f "node|agentic"); do
     cat /proc/$pid/status | grep -E "VmRSS|VmSize"
   done
   ```

4. **纯 Bash JSON 更新**
   ```bash
   # 当 jq 不可用时
   update_json_fallback() {
     # 使用 sed 或 awk 进行简单替换
     sed -i "s/\"improvement\": \"[^\"]*\"/\"improvement\": \"$search\"/" "$PERF_FILE"
   }
   ```

5. **历史趋势记录**
   ```bash
   # 添加时间序列数据点
   jq ".history += [{\"timestamp\": \"$updated\", \"search\": \"$search\"}]" "$PERF_FILE"
   ```

6. **异常检测**
   ```bash
   # 检测性能退化
   last_speedup=$(jq -r '.flashAttention.speedup' "$PERF_FILE" | tr -d 'x')
   current_speedup=$(echo "$search_speed" | tr -d 'x')
   if (( $(echo "$current_speedup < $last_speedup * 0.8" | bc -l) )); then
     echo "[WARN] Performance degradation detected!"
   fi
   ```
