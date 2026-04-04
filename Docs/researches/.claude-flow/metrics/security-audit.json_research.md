# security-audit.json 研究报告

## 文件基本信息

- **路径**: `.claude-flow/metrics/security-audit.json`
- **大小**: 291 bytes
- **格式**: JSON
- **所属系统**: Claude Flow V3 安全审计系统

---

## 场景与职责

### 核心场景
`security-audit.json` 是 Claude Flow V3 **安全审计模块**的核心指标文件，用于持续监控项目的安全状态。该文件由 **audit worker**（审计工作器）生成和维护，执行本地安全扫描，检测环境文件保护、Git 忽略配置和硬编码密钥等安全风险。

### 主要职责
1. **本地安全检查**: 无需外部工具即可执行的基础安全扫描
2. **环境文件保护验证**: 确保 `.env` 文件受 Git 忽略保护
3. **密钥泄露检测**: 扫描源代码中的硬编码密码、API 密钥等
4. **风险等级评估**: 综合评估项目安全风险级别（low/medium/high/critical）
5. **合规建议生成**: 提供针对性的安全改进建议

---

## 功能点目的

### 数据结构解析
```json
{
  "timestamp": "2026-03-06T13:17:27.368Z",  // 审计执行时间戳
  "mode": "local",                           // 审计模式（local/remote/ci）
  "checks": {                                  // 各项检查结果
    "envFilesProtected": true,                // .env 文件是否受保护
    "gitIgnoreExists": true,                  // .gitignore 是否存在
    "noHardcodedSecrets": true                // 是否无硬编码密钥
  },
  "riskLevel": "low",                        // 综合风险等级
  "recommendations": [],                      // 安全建议列表
  "note": "Install Claude Code CLI for AI-powered security analysis"  // 提示
}
```

### 各字段功能目的

| 字段 | 类型 | 目的 |
|------|------|------|
| `timestamp` | string | 最后一次安全审计的执行时间 |
| `mode` | string | 审计执行模式：`local`（本地）、`remote`（远程）、`ci`（CI/CD） |
| `checks.envFilesProtected` | boolean | 验证 `.env*` 文件是否被 `.gitignore` 排除 |
| `checks.gitIgnoreExists` | boolean | 验证 `.gitignore` 文件是否存在 |
| `checks.noHardcodedSecrets` | boolean | 扫描结果：是否发现硬编码密钥 |
| `riskLevel` | string | 综合评估：`low`/`medium`/`high`/`critical` |
| `recommendations` | array | 针对发现问题的具体改进建议 |
| `note` | string | 引导用户安装 Claude Code CLI 获取更强大的 AI 安全分析 |

---

## 具体技术实现

### 关键流程

#### 1. 安全审计触发流程
```
daemon-state.json 中的 audit worker
    ↓ 每 10 分钟触发（intervalMs: 600000），优先级 critical
worker-manager.sh → security-scanner.sh
    ↓
执行多层安全扫描
    ↓
更新 security-audit.json
```

#### 2. 密钥扫描详细流程（基于 security-scanner.sh）

**阶段 1: 密钥模式匹配**
```bash
scan_secrets() {
  local patterns=(
    "password\s*=\s*['\"][^'\"]+['\"]"      # 密码赋值
    "api[_-]?key\s*=\s*['\"][^'\"]+['\"]"   # API 密钥
    "secret\s*=\s*['\"][^'\"]+['\"]"       # 密钥赋值
    "token\s*=\s*['\"][^'\"]+['\"]"        # Token 赋值
    "private[_-]?key"                          # 私钥引用
  )
  
  for pattern in "${patterns[@]}"; do
    count=$(grep -riE "$pattern" "$PROJECT_ROOT/src" "$PROJECT_ROOT/v3" \
      | grep -v node_modules | grep -v ".git" | wc -l)
    secrets_found=$((secrets_found + count))
  done
}
```

**阶段 2: 漏洞模式检测**
```bash
scan_vulnerabilities() {
  # SQL 注入风险
  sql_count=$(grep -rE "execute\s*\(" "$PROJECT_ROOT/src" ...)
  
  # 命令注入风险
  cmd_count=$(grep -rE "exec\s*\(|spawn\s*\(" "$PROJECT_ROOT/src" ...)
  
  # 不安全的 eval
  eval_count=$(grep -rE "\beval\s*\(" "$PROJECT_ROOT/src" ...)
  
  vulns=$((sql_count + cmd_count + eval_count))
}
```

**阶段 3: 风险等级评估**
```bash
if [ "$total_issues" -gt 10 ]; then
  status="critical"
elif [ "$total_issues" -gt 0 ]; then
  status="warning"
else
  status="clean"
fi
```

#### 3. CVE 追踪流程（基于 sync-v3-metrics.sh）
```bash
check_security_status() {
  local cves_fixed=0
  
  # CVE-1: 输入验证绕过
  if [ -f "$security_dir/input-validator.ts" ]; then
    [ "$(wc -l < "$security_dir/input-validator.ts")" -gt 100 ] && ((cves_fixed++))
  fi
  
  # CVE-2: 路径遍历漏洞
  if [ -f "$security_dir/path-validator.ts" ]; then
    [ "$(wc -l < "$security_dir/path-validator.ts")" -gt 100 ] && ((cves_fixed++))
  fi
  
  # CVE-3: 命令注入漏洞
  if [ -f "$security_dir/safe-executor.ts" ]; then
    [ "$(wc -l < "$security_dir/safe-executor.ts")" -gt 100 ] && ((cves_fixed++))
  fi
  
  echo "$cves_fixed"
}
```

### 数据结构

#### 内部存储格式
```typescript
interface SecurityAudit {
  timestamp: string;           // ISO 8601
  mode: 'local' | 'remote' | 'ci';
  checks: {
    envFilesProtected: boolean;
    gitIgnoreExists: boolean;
    noHardcodedSecrets: boolean;
  };
  riskLevel: 'low' | 'medium' | 'high' | 'critical';
  recommendations: string[];
  note?: string;
}
```

#### 扩展格式（security-scanner.sh 生成）
```typescript
interface SecurityScanResults {
  status: 'clean' | 'warning' | 'critical';
  timestamp: string;
  findings: {
    secrets: number;
    vulnerabilities: number;
    npm_audit: number;
    total: number;
  };
  cves: {
    tracked: string[];         // ["CVE-1", "CVE-2", "CVE-3"]
    remediated: number;
  };
}
```

### 协议与命令

#### 读取命令
```bash
# 直接读取
cat .claude-flow/metrics/security-audit.json

# 使用 jq 解析
jq '.riskLevel' .claude-flow/metrics/security-audit.json
jq '.checks' .claude-flow/metrics/security-audit.json
```

#### 触发安全扫描
```bash
# 通过 worker-manager 触发（受节流控制，30 分钟间隔）
.claude/helpers/worker-manager.sh run

# 强制立即执行
.claude/helpers/security-scanner.sh force

# 查看扫描状态
.claude/helpers/security-scanner.sh status
```

---

## 关键代码路径与文件引用

### 生成/更新该文件的代码

| 文件 | 角色 | 相关逻辑 |
|------|------|----------|
| `.claude/helpers/security-scanner.sh` | 安全扫描器 | 执行密钥和漏洞扫描 |
| `.claude/helpers/sync-v3-metrics.sh` | 指标同步器 | 检查 CVE 修复状态 |
| `.claude/helpers/worker-manager.sh` | Worker 调度器 | 每 10 分钟调度 audit worker |

### 消费该文件的代码

| 文件 | 角色 | 消费方式 |
|------|------|----------|
| `.claude/helpers/v3-quick-status.sh` | 快速状态显示 | 显示风险等级和检查结果 |
| `.claude-flow/security/audit-status.json` | 审计状态 | 同步安全状态 |
| `CAPABILITIES.md` | 能力文档 | 引用安全扫描能力 |

### 依赖的配置和文件

| 文件 | 关联关系 |
|------|----------|
| `.gitignore` | 检查环境文件保护状态 |
| `.env` / `.env.*` | 验证是否受 Git 忽略保护 |
| `v3/@claude-flow/security/src/` | CVE 修复实现目录 |
| `.claude-flow/security/audit-status.json` | 关联的审计状态文件 |

---

## 依赖与外部交互

### 上游依赖（输入）

```
安全扫描源
    ├── 文件系统扫描
    │   ├── .gitignore 存在性检查
    │   ├── .env 文件保护验证
    │   └── 源代码文件枚举
    ├── 正则表达式匹配
    │   ├── 密钥模式（password, api_key, secret, token）
    │   ├── SQL 注入模式（execute()）
    │   ├── 命令注入模式（exec(), spawn()）
    │   └── 危险函数模式（eval()）
    └── CVE 修复检查
        ├── input-validator.ts（CVE-1）
        ├── path-validator.ts（CVE-2）
        └── safe-executor.ts（CVE-3）
```

### 下游消费（输出）

```
security-audit.json
    ├── CLI 状态显示
    │   └── "Security: low | Secrets: 0 | Vulns: 0"
    ├── 安全仪表盘
    │   └── 风险趋势图表
    ├── CI/CD 门禁
    │   └── riskLevel === "critical" 时阻断构建
    └── 安全报告生成
```

### 外部系统交互

| 系统 | 交互方式 | 说明 |
|------|----------|------|
| Git | 读取 | 检查 `.gitignore` 配置 |
| Grep | 执行 | 正则匹配扫描源代码 |
| npm audit | 可选 | 检查依赖漏洞（当前禁用） |
| Claude Code CLI | 建议 | 引导安装以获取 AI 安全分析 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 扫描范围有限
- **问题**: 仅扫描 `src/` 和 `v3/` 目录，可能遗漏其他敏感位置
- **影响**: 配置文件、脚本目录中的密钥可能未被发现
- **缓解**: 扩展扫描路径，包含 `config/`、`scripts/`、`docs/` 等

#### 2. 正则误报/漏报
- **问题**: 简单的正则匹配可能产生误报（如示例代码中的密码字符串）或漏报（如编码后的密钥）
- **影响**: 用户可能对误报麻木，对漏报无感知
- **缓解**: 引入熵值检测、上下文分析等高级技术

#### 3. npm audit 禁用
- **问题**: 代码注释显示 "Skip npm audit for speed"
- **影响**: 依赖漏洞无法被检测
- **缓解**: 在 CI 环境中启用，或定期手动执行

#### 4. CVE 检查过于简单
- **问题**: 仅检查文件行数 > 100，不验证实际功能
- **影响**: 空文件或无效实现可能被误判为已修复
- **缓解**: 实现功能测试验证修复有效性

### 边界条件

| 边界条件 | 行为 |
|----------|------|
| `.gitignore` 不存在 | `gitIgnoreExists: false`，风险等级提升 |
| 无源代码目录 | 扫描范围为空，可能误判为安全 |
| 大规模代码库 | grep 扫描可能耗时较长 |
| 二进制文件 | grep 可能产生乱码，但不影响结果 |
| 权限不足 | 无法读取文件，可能导致漏报 |

### 改进建议

#### 1. 增强扫描覆盖
```json
{
  "checks": {
    "envFilesProtected": true,
    "gitIgnoreExists": true,
    "noHardcodedSecrets": true,
    "dependenciesScanned": true,      // 新增：依赖扫描
    "containerImagesScanned": false,  // 新增：容器镜像扫描
    "iacScanned": true                // 新增：基础设施即代码扫描
  },
  "coverage": {
    "scannedPaths": ["src/", "v3/", "config/", "scripts/"],
    "excludedPaths": ["node_modules/", ".git/"],
    "totalFilesScanned": 150
  }
}
```

#### 2. 密钥检测增强
```bash
# 引入 ent（熵值检测）识别高熵字符串
# 引入 git-secrets 模式
# 支持自定义模式配置

patterns=(
  "password\s*=\s*['\"][^'\"]+['\"]"
  "api[_-]?key\s*=\s*['\"][^'\"]+['\"]"
  # 新增：AWS 密钥 ID
  "AKIA[0-9A-Z]{16}"
  # 新增：GitHub Token
  "gh[pousr]_[A-Za-z0-9_]{36,}"
  # 新增：高熵字符串（>4.5 bits/char）
)
```

#### 3. 分层安全扫描
```json
{
  "scans": {
    "basic": {
      "status": "passed",
      "durationMs": 120
    },
    "advanced": {
      "status": "skipped",
      "reason": "Claude Code CLI not installed"
    },
    "dependency": {
      "status": "completed",
      "vulnerabilities": 2,
      "severity": {"critical": 0, "high": 1, "medium": 1}
    }
  }
}
```

#### 4. 实时密钥检测
```bash
# Git 预提交钩子
pre-commit install --hook-type pre-commit
# 自动扫描暂存区文件
# 发现密钥时阻断提交
```

#### 5. CVE 修复验证
```bash
# 不仅检查文件存在，还运行测试
check_cve_fix() {
  local cve=$1
  local validator=$2
  
  if [ -f "$validator" ]; then
    # 运行单元测试验证修复
    npm test -- --grep "$cve" && echo "verified" || echo "unverified"
  fi
}
```

#### 6. 安全评分系统
```json
{
  "score": 85,
  "maxScore": 100,
  "breakdown": {
    "secrets": 25,      // 25/25
    "vulnerabilities": 20,  // 20/25
    "dependencies": 20, // 20/25
    "compliance": 20    // 20/25
  },
  "grade": "A"  // A/B/C/D/F
}
```

---

## 相关命令速查

```bash
# 查看安全审计结果
cat .claude-flow/metrics/security-audit.json | jq

# 强制运行安全扫描
.claude/helpers/security-scanner.sh force

# 查看扫描状态
.claude/helpers/security-scanner.sh status

# 查看安全审计状态
cat .claude-flow/security/audit-status.json | jq

# 手动检查 .env 保护
grep -E "^\.env" .gitignore

# 手动扫描密钥
grep -riE "password\s*=\s*['\"][^'\"]+['\"]" src/ v3/

# 查看所有 worker 状态
.claude/helpers/worker-manager.sh status
```
