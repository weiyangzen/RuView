# v3-quick-status.sh 深度研究报告

## 文件信息
- **路径**: `.claude/helpers/v3-quick-status.sh`
- **大小**: 2,494 bytes
- **类型**: Bash 脚本
- **用途**: Claude Flow V3 快速状态概览

---

## 场景与职责

### 核心场景
`v3-quick-status.sh` 是 Claude Flow V3 开发环境的**快速状态查看工具**，主要用于：

1. **快速概览**: 一行命令查看所有关键指标
2. **开发辅助**: 在开发过程中快速检查进度
3. **轻量级监控**: 无需启动完整状态栏

### 主要职责
- 读取并显示 V3 核心指标
- 计算并显示进度百分比
- 使用颜色编码表示状态好坏
- 显示当前 Git 分支

---

## 功能点目的

### 1. 指标读取
**目的**: 从 JSON 文件获取当前状态
- `v3-progress.json`: 领域、Agent、DDD 进度
- `audit-status.json`: CVE 修复状态
- `performance.json`: 性能指标

### 2. 进度计算
**目的**: 将绝对值转换为百分比
- Domain 百分比: `domains * 20` (5 领域 = 100%)
- Agent 百分比: `agents * 100 / 15` (15 Agent = 100%)
- Security 百分比: `cves * 33` (3 CVE = 99%)

### 3. 颜色编码
**目的**: 直观表示状态
- **绿色**: 完成/良好 (domains=5, agents>=10, ddd>=75, cves=3)
- **黄色**: 进行中/警告 (domains>=3, agents>=5, ddd>=50, cves>=1)
- **红色**: 待开始/危险 (其他情况)

### 4. Git 分支显示
**目的**: 显示当前代码分支
- 使用 `git branch --show-current`
- 仅在 Git 仓库中显示

---

## 具体技术实现

### 关键数据结构

```bash
# 默认值
DOMAINS=0
AGENTS=0
DDD_PROGRESS=0
CVES_FIXED=0
SPEEDUP="1.0x"
MEMORY="0%"

# 颜色代码
GREEN='\033[0;32m'
YELLOW='\033[0;33m'
RED='\033[0;31m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
RESET='\033[0m'
```

### 关键流程

#### 1. 指标读取流程
```bash
# 从 v3-progress.json 读取
if [ -f ".claude-flow/metrics/v3-progress.json" ]; then
  DOMAINS=$(jq -r '.domains.completed // 0' ".claude-flow/metrics/v3-progress.json" 2>/dev/null || echo "0")
  AGENTS=$(jq -r '.swarm.activeAgents // 0' ".claude-flow/metrics/v3-progress.json" 2>/dev/null || echo "0")
  DDD_PROGRESS=$(jq -r '.ddd.progress // 0' ".claude-flow/metrics/v3-progress.json" 2>/dev/null || echo "0")
fi

# 从 audit-status.json 读取
if [ -f ".claude-flow/security/audit-status.json" ]; then
  CVES_FIXED=$(jq -r '.cvesFixed // 0' ".claude-flow/security/audit-status.json" 2>/dev/null || echo "0")
fi

# 从 performance.json 读取
if [ -f ".claude-flow/metrics/performance.json" ]; then
  SPEEDUP=$(jq -r '.flashAttention.speedup // "1.0x"' ".claude-flow/metrics/performance.json" 2>/dev/null || echo "1.0x")
  MEMORY=$(jq -r '.memory.reduction // "0%"' ".claude-flow/metrics/performance.json" 2>/dev/null || echo "0%")
fi
```

#### 2. 颜色计算流程
```bash
# Domain 颜色
if [ $DOMAINS -eq 5 ]; then
  DOMAIN_COLOR=$GREEN
elif [ $DOMAINS -ge 3 ]; then
  DOMAIN_COLOR=$YELLOW
else
  DOMAIN_COLOR=$RED
fi

# Agent 颜色
if [ $AGENTS -ge 10 ]; then
  AGENT_COLOR=$GREEN
elif [ $AGENTS -ge 5 ]; then
  AGENT_COLOR=$YELLOW
else
  AGENT_COLOR=$RED
fi

# DDD 颜色
if [ $DDD_PROGRESS -ge 75 ]; then
  DDD_COLOR=$GREEN
elif [ $DDD_PROGRESS -ge 50 ]; then
  DDD_COLOR=$YELLOW
else
  DDD_COLOR=$RED
fi

# Security 颜色
if [ $CVES_FIXED -eq 3 ]; then
  SEC_COLOR=$GREEN
elif [ $CVES_FIXED -ge 1 ]; then
  SEC_COLOR=$YELLOW
else
  SEC_COLOR=$RED
fi
```

#### 3. 输出流程
```bash
# 标题
echo -e "${PURPLE}⚡ Claude Flow V3 Quick Status${RESET}"

# 第一行: Domain | Agent | DDD
echo -e "${BLUE}Domains:${RESET} ${DOMAIN_COLOR}${DOMAINS}/5${RESET} (${DOMAIN_PERCENT}%) | \
${BLUE}Agents:${RESET} ${AGENT_COLOR}${AGENTS}/15${RESET} (${AGENT_PERCENT}%) | \
${BLUE}DDD:${RESET} ${DDD_COLOR}${DDD_PROGRESS}%${RESET}"

# 第二行: Security | Performance | Memory
echo -e "${BLUE}Security:${RESET} ${SEC_COLOR}${CVES_FIXED}/3${RESET} CVEs | \
${BLUE}Perf:${RESET} ${CYAN}${SPEEDUP}${RESET} | \
${BLUE}Memory:${RESET} ${CYAN}${MEMORY}${RESET}"

# Git 分支 (可选)
if git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
  echo -e "${BLUE}Branch:${RESET} ${CYAN}${BRANCH}${RESET}"
fi
```

---

## 关键代码路径与文件引用

### 读取文件
| 路径 | 用途 |
|-----|------|
| `.claude-flow/metrics/v3-progress.json` | 领域、Agent、DDD 进度 |
| `.claude-flow/security/audit-status.json` | CVE 修复状态 |
| `.claude-flow/metrics/performance.json` | 性能指标 |

### 输出示例
```
⚡ Claude Flow V3 Quick Status
Domains: 3/5 (60%) | Agents: 8/15 (53%) | DDD: 65%
Security: 2/3 CVEs | Perf: 2.5x | Memory: 45%
Branch: v3
```

---

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 | 必需 |
|-----|------|------|
| `bash` | 脚本执行 | 是 |
| `jq` | JSON 解析 | 是 |
| `git` | 分支显示 | 否 |

### 被调用方
- `v3.sh`: 作为 `v3 status` 命令的实现
- 开发者手动执行

---

## 风险、边界与改进建议

### 潜在风险

1. **无错误处理**
   - 假设 jq 总是成功
   - 建议: 添加更健壮的错误处理

2. **硬编码阈值**
   - 颜色阈值固定 (75%, 50% 等)
   - 建议: 可配置阈值

### 边界情况

1. **无 JSON 文件**: 所有值为默认值
2. **jq 失败**: 使用默认值
3. **非 Git 仓库**: 不显示分支行

### 改进建议

1. **添加趋势**: 显示与上次运行的差异
2. **配置阈值**: 允许自定义颜色阈值
3. **更多指标**: 添加测试覆盖率、代码行数等
4. **格式化选项**: 支持 `--json` 或 `--csv` 输出
5. **历史对比**: 与昨天/上周对比进度
