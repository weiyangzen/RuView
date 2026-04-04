# update-v3-progress.sh 深度研究报告

## 文件信息
- **路径**: `.claude/helpers/update-v3-progress.sh`
- **大小**: 4,945 bytes
- **类型**: Bash 脚本
- **用途**: Claude Flow V3 进度指标更新工具

---

## 场景与职责

### 核心场景
`update-v3-progress.sh` 是 Claude Flow V3 开发环境的**进度指标手动更新工具**，主要用于：

1. **手动进度更新**: 开发者手动标记领域、Agent、安全等进度
2. **脚本集成**: 其他脚本调用更新特定指标
3. **状态查看**: 快速查看当前 V3 开发状态

### 主要职责
- 更新已完成领域数量 (0-5)
- 更新活跃 Agent 数量 (0-15)
- 更新已修复 CVE 数量 (0-3)
- 更新性能指标 (Flash Attention speedup)
- 更新内存优化百分比
- 更新 DDD 进度百分比
- 显示当前状态摘要

---

## 功能点目的

### 1. 领域更新 (domain)
**目的**: 标记 DDD 领域完成数量
- 更新 `v3-progress.json` 中的 `domains.completed`
- 范围: 0-5

### 2. Agent 更新 (agent)
**目的**: 设置活跃 Agent 数量
- 更新 `v3-progress.json` 中的 `swarm.activeAgents`
- 范围: 0-15
- 被 `swarm-monitor.sh` 调用

### 3. 安全更新 (security)
**目的**: 标记 CVE 修复进度
- 更新 `audit-status.json` 中的 `cvesFixed`
- 范围: 0-3
- 当值为 3 时自动设置 `status` 为 "CLEAN"

### 4. 性能更新 (performance)
**目的**: 记录 Flash Attention 加速比
- 更新 `performance.json` 中的 `flashAttention.speedup`
- 格式: 如 "2.5x"

### 5. 内存更新 (memory)
**目的**: 记录内存优化百分比
- 更新 `performance.json` 中的 `memory.reduction`
- 格式: 如 "45%"

### 6. DDD 更新 (ddd)
**目的**: 设置 DDD 实现进度百分比
- 更新 `v3-progress.json` 中的 `ddd.progress`
- 范围: 0-100

### 7. 状态查看 (status)
**目的**: 显示当前所有指标
- 读取 `v3-progress.json` 显示领域、Agent、DDD
- 读取 `audit-status.json` 显示安全状态
- 读取 `performance.json` 显示性能指标

---

## 具体技术实现

### 关键数据结构

```json
// v3-progress.json 结构 (部分)
{
  "domains": {
    "completed": 3,
    "total": 5
  },
  "ddd": {
    "progress": 65,
    "modules": 5,
    "totalFiles": 42,
    "totalLines": 3500
  },
  "swarm": {
    "activeAgents": 8,
    "totalAgents": 15,
    "topology": "hierarchical-mesh"
  }
}

// audit-status.json 结构 (部分)
{
  "status": "IN_PROGRESS",
  "cvesFixed": 2,
  "totalCves": 3
}

// performance.json 结构
{
  "flashAttention": {
    "speedup": "2.5x"
  },
  "memory": {
    "reduction": "45%"
  }
}
```

### 关键流程

#### 1. 领域更新流程
```bash
case "$1" in
  "domain")
    # 验证参数
    if [ -z "$2" ]; then
      echo "Usage: $0 domain <count>"
      exit 1
    fi
    
    # 使用 jq 更新 JSON
    jq --argjson count "$2" '.domains.completed = $count' \
      "$METRICS_DIR/v3-progress.json" > tmp.json && \
      mv tmp.json "$METRICS_DIR/v3-progress.json"
    
    echo "✅ Updated domain count to $2/5"
    ;;
```

#### 2. 安全更新流程
```bash
  "security")
    # 更新 CVE 计数
    jq --argjson count "$2" '.cvesFixed = $count' \
      "$SECURITY_DIR/audit-status.json" > tmp.json && \
      mv tmp.json "$SECURITY_DIR/audit-status.json"
    
    # 如果全部修复，自动更新状态
    if [ "$2" -eq 3 ]; then
      jq '.status = "CLEAN"' \
        "$SECURITY_DIR/audit-status.json" > tmp.json && \
        mv tmp.json "$SECURITY_DIR/audit-status.json"
    fi
    
    echo "✅ Updated security: $2/3 CVEs fixed"
    ;;
```

#### 3. 状态查看流程
```bash
  "status")
    echo "📊 V3 Development Status:"
    echo "========================"
    
    # 读取 v3-progress.json
    if [ -f "$METRICS_DIR/v3-progress.json" ]; then
      domains=$(jq -r '.domains.completed // 0' "$METRICS_DIR/v3-progress.json")
      agents=$(jq -r '.swarm.activeAgents // 0' "$METRICS_DIR/v3-progress.json")
      ddd=$(jq -r '.ddd.progress // 0' "$METRICS_DIR/v3-progress.json")
      echo "🏗️  Domains: $domains/5"
      echo "🤖 Agents: $agents/15"
      echo "📐 DDD: $ddd%"
    fi
    
    # 读取其他文件...
    ;;
```

---

## 关键代码路径与文件引用

### 操作文件
| 路径 | 用途 |
|-----|------|
| `.claude-flow/metrics/v3-progress.json` | V3 进度存储 |
| `.claude-flow/security/audit-status.json` | 安全状态存储 |
| `.claude-flow/metrics/performance.json` | 性能指标存储 |
| `tmp.json` | 临时文件 (原子更新) |

### 调用脚本
| 脚本 | 调用方式 |
|-----|---------|
| `swarm-monitor.sh` | `update-v3-progress.sh agent <count>` |
| `statusline.sh` | 更新后调用显示状态 |

### 命令行接口

```bash
# 更新命令
update-v3-progress.sh domain <0-5>        # 更新领域完成数
update-v3-progress.sh agent <0-15>        # 更新活跃 Agent 数
update-v3-progress.sh security <0-3>      # 更新 CVE 修复数
update-v3-progress.sh performance <x.x>x  # 更新 Flash Attention 加速比
update-v3-progress.sh memory <xx%>        # 更新内存优化百分比
update-v3-progress.sh ddd <0-100>         # 更新 DDD 进度百分比

# 查看状态
update-v3-progress.sh status              # 显示当前状态
```

---

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|-----|------|------|
| `bash` | 脚本执行 | 是 |
| `jq` | JSON 处理 | 是 |

### 被调用方
- `swarm-monitor.sh`: 更新 Agent 计数
- 开发者手动执行
- 可能被 CI/CD 调用

---

## 风险、边界与改进建议

### 潜在风险

1. **临时文件竞争**
   - 使用 `tmp.json` 进行原子更新
   - 多进程同时写入可能冲突
   - 建议: 使用 `mktemp` 生成唯一临时文件名

2. **JSON 文件不存在**
   - 脚本假设文件已存在
   - 首次运行可能失败
   - 建议: 添加文件初始化逻辑

3. **无验证范围检查**
   - 不验证输入值是否在合理范围
   - 可能写入 domain=999 等无效值
   - 建议: 添加范围验证

### 边界情况

1. **空参数**: 显示帮助信息
2. **无效命令**: 显示帮助信息
3. **jq 失败**: 临时文件可能残留

### 改进建议

1. **添加初始化**: 自动创建缺失的 JSON 文件
2. **范围验证**: 验证输入值在有效范围
3. **备份机制**: 更新前备份原文件
4. **批量更新**: 支持一次更新多个指标
5. **历史记录**: 记录更新历史
6. **撤销功能**: 支持撤销上次更新
