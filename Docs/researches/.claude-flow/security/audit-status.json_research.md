# 研究文档：`.claude-flow/security/audit-status.json`

> **研究对象**: `.claude-flow/security/audit-status.json`  
> **研究范围**: 代码、脚本、配置、测试及实现上下文  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 文件定位

`audit-status.json` 是 **Claude Flow V3** 安全审计子系统的核心状态文件，位于 `.claude-flow/security/` 目录下。它作为安全扫描结果的**单一事实来源（Single Source of Truth）**，记录了项目关键 CVE（Common Vulnerabilities and Exposures）的修复状态。

### 1.2 所属系统架构

```
.claude-flow/                          # Claude Flow V3 运行时目录
├── security/
│   ├── audit-status.json              # 【本文件】CVE 修复状态跟踪
│   └── scan-results.json              # 安全扫描详细结果（由 security-scanner.sh 生成）
├── metrics/
│   ├── security-audit.json            # 本地安全检查状态（envFilesProtected 等）
│   ├── v3-progress.json               # V3 实现进度（包含 domains/swarm 状态）
│   └── ...
├── config.yaml                        # V3 运行时配置
└── daemon-state.json                  # 守护进程状态（含 audit worker 统计）
```

### 1.3 核心职责

| 职责 | 说明 |
|------|------|
| **CVE 跟踪** | 追踪 3 个关键 CVE（CVE-1, CVE-2, CVE-3）的修复状态 |
| **安全状态聚合** | 汇总安全扫描结果，提供 `PENDING`/`IN_PROGRESS`/`CLEAN` 状态 |
| **进度同步** | 与 `sync-v3-metrics.sh` 和 `metrics-db.mjs` 双向同步 |
| **CLI 集成** | 为 `npx @claude-flow/cli@latest security scan` 提供数据支持 |

---

## 2. 功能点目的

### 2.1 数据结构演进

#### 当前版本（简化版）
```json
{
  "initialized": "2026-02-28T16:04:10.843Z",
  "status": "PENDING",
  "cvesFixed": 0,
  "totalCves": 3,
  "lastScan": null,
  "_note": "Run: npx @claude-flow/cli@latest security scan"
}
```

#### 完整版本（由 sync-v3-metrics.sh 生成）
```json
{
  "status": "PENDING",
  "cvesFixed": 0,
  "totalCves": 3,
  "criticalVulnerabilities": [
    {
      "id": "CVE-1",
      "description": "Input validation bypass",
      "severity": "critical",
      "status": "pending",
      "fixedBy": "input-validator.ts"
    },
    {
      "id": "CVE-2",
      "description": "Path traversal vulnerability",
      "severity": "critical",
      "status": "pending",
      "fixedBy": "path-validator.ts"
    },
    {
      "id": "CVE-3",
      "description": "Command injection vulnerability",
      "severity": "critical",
      "status": "pending",
      "fixedBy": "safe-executor.ts"
    }
  ],
  "lastAudit": "2026-04-05T...",
  "autoSynced": true
}
```

### 2.2 三个关键 CVE 定义

| CVE ID | 描述 | 修复文件 | 检测逻辑 |
|--------|------|----------|----------|
| **CVE-1** | 输入验证绕过 | `input-validator.ts` | 检查文件存在且行数 > 100 |
| **CVE-2** | 路径遍历漏洞 | `path-validator.ts` | 检查文件存在且行数 > 100 |
| **CVE-3** | 命令注入漏洞 | `safe-executor.ts` | 检查文件存在且行数 > 100 |

> 检测逻辑位于 `sync-v3-metrics.sh:74-96` 和 `metrics-db.mjs:223-246`

---

## 3. 具体技术实现

### 3.1 状态流转机制

```
┌─────────────┐     ┌─────────────────┐     ┌─────────────┐
│  PENDING    │────▶│  IN_PROGRESS    │────▶│    CLEAN    │
│  (cves=0)   │     │  (1≤cves<3)     │     │   (cves=3)  │
└─────────────┘     └─────────────────┘     └─────────────┘
       ▲                                            │
       └───────────── 回退/文件删除 ────────────────┘
```

### 3.2 关键流程

#### 流程 A: 安全扫描触发（security-scanner.sh）
```bash
# 1. 检查扫描间隔（30分钟节流）
should_run() {
  [ $((now - last_run)) -ge 1800 ]  # 30 minutes
}

# 2. 执行三类扫描
scan_secrets()      # 检测密码/API Key/Token 等硬编码
scan_vulnerabilities()  # SQL注入、命令注入、eval 检测
check_npm_audit()   # npm audit（当前跳过）

# 3. 生成 scan-results.json
{
  "status": "clean|warning|critical",
  "timestamp": "...",
  "findings": { "secrets": N, "vulnerabilities": N, "npm_audit": N },
  "cves": { "tracked": ["CVE-1","CVE-2","CVE-3"], "remediated": 3 }
}

# 4. 更新 audit-status.json
echo '{"status":"CLEAN","cvesFixed":3}' > "$SECURITY_DIR/audit-status.json"
```

#### 流程 B: V3 指标同步（sync-v3-metrics.sh）
```bash
# 1. 检查 V3 安全模块实现状态
check_security_status() {
    # CVE-1: input-validator.ts 存在且 >100 行
    # CVE-2: path-validator.ts 存在且 >100 行
    # CVE-3: safe-executor.ts 存在且 >100 行
}

# 2. 计算安全状态
if [ "$cves_fixed" -eq 3 ]; then
    security_status="CLEAN"
elif [ "$cves_fixed" -gt 0 ]; then
    security_status="IN_PROGRESS"
fi

# 3. 写入 audit-status.json（完整格式）
cat > "$SECURITY_DIR/audit-status.json" << EOF
{ "status": "...", "cvesFixed": N, "totalCves": 3, ... }
EOF
```

#### 流程 C: SQLite 数据库同步（metrics-db.mjs）
```javascript
// 1. 初始化数据库表
CREATE TABLE security_audit (
  id INTEGER PRIMARY KEY,
  status TEXT DEFAULT 'PENDING',
  cves_fixed INTEGER DEFAULT 0,
  total_cves INTEGER DEFAULT 3,
  last_audit TEXT
);

// 2. 检查 CVE 修复状态
const cve1Fixed = checkSecurityFile('input-validator.ts');
const cve2Fixed = checkSecurityFile('path-validator.ts');
const cve3Fixed = checkSecurityFile('safe-executor.ts');

// 3. 更新数据库
UPDATE security_audit SET status=?, cves_fixed=?, last_audit=? WHERE id=1

// 4. 导出到 JSON（exportToJSON 函数）
writeFileSync('audit-status.json', JSON.stringify({
  status: metrics.securityAudit.status,
  cvesFixed: metrics.securityAudit.cves_fixed,
  totalCves: metrics.securityAudit.total_cves,
  lastAudit: metrics.securityAudit.last_audit,
  source: 'metrics.db'
}));
```

### 3.3 数据结构定义

#### TypeScript 接口（从 security-auditor.md 提取）
```typescript
interface CVETracker {
  cve1: CVEEntry; // Arbitrary Code Execution via unsafe eval
  cve2: CVEEntry; // Command Injection via shell metacharacters
  cve3: CVEEntry; // Prototype Pollution in config merging
}

interface CVEEntry {
  id: string;              // e.g., "CVE-2024-001"
  title: string;
  severity: 'critical' | 'high' | 'medium' | 'low';
  cvss: number;            // CVSS score (0-10)
  affectedComponents: string[];
  detection: string;       // Regex patterns for detection
  remediation: string;     // Code fix example
  status: 'pending' | 'mitigated' | 'fixed';
  patchVersion: string;    // e.g., "3.0.0-alpha.15"
}
```

### 3.4 协议与命令

#### CLI 命令（来自 CAPABILITIES.md）
```bash
# 完整安全扫描
npx @claude-flow/cli@latest security scan --depth full

# 特定 CVE 检查
npx claude-flow@v3alpha security cve --check CVE-2024-001
npx claude-flow@v3alpha security cve --check CVE-2024-002
npx claude-flow@v3alpha security cve --check CVE-2024-003

# 生成报告
npx claude-flow@v3alpha security report --format detailed
npx claude-flow@v3alpha security audit --output-format markdown
```

#### Worker 调度（daemon-state.json）
```json
{
  "workers": {
    "audit": {
      "runCount": 45,
      "successCount": 0,
      "failureCount": 45,  // 当前全部失败（V3 未实现）
      "intervalMs": 600000,  // 10分钟间隔
      "priority": "critical"
    }
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 写入路径

| 文件 | 功能 | 写入字段 |
|------|------|----------|
| `.claude/helpers/security-scanner.sh:104-108` | 扫描结果写入 | `status`, `cvesFixed` |
| `.claude/helpers/sync-v3-metrics.sh:199-230` | V3 指标同步 | 完整格式（含 criticalVulnerabilities 数组） |
| `.claude/helpers/metrics-db.mjs:443-449` | SQLite 导出 | `status`, `cvesFixed`, `totalCves`, `lastAudit` |

### 4.2 读取路径

| 文件 | 功能 | 读取用途 |
|------|------|----------|
| `.claude/helpers/v3.sh:96` | CLI 帮助 | 示例：`v3 update security 2` |
| `.claude/helpers/worker-manager.sh:22` | Worker 定义 | security worker 调度（30分钟间隔） |

### 4.3 相关配置文件

```
.claude-flow/
├── config.yaml              # 未直接引用 audit-status，但定义了 swarm/memory 配置
├── daemon-state.json        # audit worker 运行统计
├── metrics/
│   ├── security-audit.json  # 本地安全检查（envFilesProtected 等）
│   └── v3-progress.json     # 包含 domains/swarm 状态
└── security/
    ├── audit-status.json    # 【本文件】
    └── scan-results.json    # 扫描详细结果
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
audit-status.json
    ├── 写入依赖 ──▶ security-scanner.sh (bash)
    ├── 写入依赖 ──▶ sync-v3-metrics.sh (bash)
    ├── 写入依赖 ──▶ metrics-db.mjs (Node.js + sql.js)
    ├── 数据依赖 ──▶ v3/@claude-flow/security/src/*.ts (实现文件)
    └── 配置依赖 ──▶ .claude-flow/config.yaml
```

### 5.2 外部依赖

| 依赖 | 用途 | 版本/来源 |
|------|------|-----------|
| `@claude-flow/cli` | CLI 安全扫描命令 | npm (v3alpha) |
| `sql.js` | SQLite 数据库（metrics-db.mjs） | npm |
| `jq` | JSON 处理（shell 脚本） | 系统包 |

### 5.3 CI/CD 集成

`.github/workflows/security-scan.yml` 定义了 7 类安全扫描：

1. **SAST**: Bandit, Semgrep
2. **Dependency**: Safety, pip-audit, Snyk
3. **Container**: Trivy, Grype, Docker Scout
4. **IaC**: Checkov, Terrascan, KICS
5. **Secret**: TruffleHog, GitLeaks, detect-secrets
6. **License**: pip-licenses, licensecheck
7. **Compliance**: SECURITY.md 检查、安全头验证

> **注意**: GitHub Actions 的扫描结果**不直接写入** `audit-status.json`，而是通过 SARIF 格式上传到 GitHub Security 标签页。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 风险 1: 数据不一致
```
问题: 存在两个独立的审计状态文件
  - .claude-flow/security/audit-status.json (本文件)
  - .claude-flow/metrics/security-audit.json (本地检查)

security-audit.json 内容:
{
  "checks": {
    "envFilesProtected": true,
    "gitIgnoreExists": true,
    "noHardcodedSecrets": true
  },
  "riskLevel": "low"
}

这两个文件的数据没有自动同步机制。
```

#### 风险 2: V3 实现缺失
```
问题: v3/@claude-flow/security/src/ 目录不存在
影响: 
  - sync-v3-metrics.sh 无法检测到 CVE 修复
  - cvesFixed 永远为 0
  - status 永远为 PENDING
```

#### 风险 3: Worker 失败率高
```
daemon-state.json 显示:
"audit": {
  "runCount": 45,
  "successCount": 0,
  "failureCount": 45  // 100% 失败率
}

原因: V3 CLI 未安装或命令格式不匹配
```

#### 风险 4: 硬编码 CVE 定义
```
问题: CVE-1/2/3 的定义分散在多个文件中
  - sync-v3-metrics.sh:74-96
  - metrics-db.mjs:123-130, 331-351
  - security-scanner.sh:97-99
  - security-architect.md:298-401

更新 CVE 定义需要修改多个位置，容易遗漏。
```

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| V3 目录不存在 | `cvesFixed` = 0, `status` = "PENDING" |
| 安全文件行数 < 100 | 视为未修复（`checkSecurityFile` 逻辑） |
| 文件名包含 `..` | 拒绝访问（路径遍历防护） |
| 扫描间隔 < 30 分钟 | 节流跳过（`should_run` 函数） |

### 6.3 改进建议

#### 建议 1: 统一状态管理
```typescript
// 建议创建单一状态源，消除重复文件
interface UnifiedSecurityState {
  // 来自 audit-status.json
  cves: {
    tracked: CVEEntry[];
    fixed: number;
    total: number;
  };
  
  // 来自 security-audit.json
  localChecks: {
    envFilesProtected: boolean;
    gitIgnoreExists: boolean;
    noHardcodedSecrets: boolean;
  };
  
  // 聚合状态
  overallStatus: 'PENDING' | 'IN_PROGRESS' | 'CLEAN' | 'CRITICAL';
  lastUpdated: string;
}
```

#### 建议 2: 动态 CVE 配置
```yaml
# 建议创建 cve-config.yaml，替代硬编码
 cves:
  - id: CVE-1
    name: "Input Validation Bypass"
    fixedBy: "input-validator.ts"
    minLines: 100
    severity: critical
  - id: CVE-2
    name: "Path Traversal"
    fixedBy: "path-validator.ts"
    minLines: 100
    severity: critical
  - id: CVE-3
    name: "Command Injection"
    fixedBy: "safe-executor.ts"
    minLines: 100
    severity: critical
```

#### 建议 3: 增强检测逻辑
```bash
# 当前：仅检查行数
[ "$(wc -l < "$file")" -gt 100 ]

# 建议：检查关键函数/类存在
grep -q "class InputValidator" "$file" &&
grep -q "validate\|sanitize" "$file"
```

#### 建议 4: 修复 Worker 失败
```bash
# 检查 CLI 可用性后再执行
if command -v npx &>/dev/null && npx @claude-flow/cli@latest --version &>/dev/null; then
    npx @claude-flow/cli@latest security scan
else
    echo "Claude Flow CLI not available, skipping..."
    # 回退到本地扫描
    ./.claude/helpers/security-scanner.sh force
fi
```

#### 建议 5: 与 GitHub Security API 集成
```typescript
// 建议：将 GitHub Actions 扫描结果同步到 audit-status
const githubFindings = await octokit.rest.codeScanning.listAlertsForRepo({
  owner, repo, state: 'open'
});

// 合并到 audit-status
auditStatus.githubFindings = githubFindings.data.map(...);
auditStatus.overallStatus = calculateOverallStatus(auditStatus);
```

---

## 7. 附录

### 7.1 相关 Agent 定义

| Agent | 文件 | 职责 |
|-------|------|------|
| security-auditor | `.claude/agents/v3/security-auditor.md` | 漏洞扫描、CVE 检测、合规审计 |
| security-architect | `.claude/agents/v3/security-architect.md` | 威胁建模、CVE 跟踪、零信任设计 |
| aidefence-guardian | `.claude/agents/v3/aidefence-guardian.md` | AI 防御 |
| injection-analyst | `.claude/agents/v3/injection-analyst.md` | 注入攻击分析 |

### 7.2 相关 Skill

| Skill | 文件 | 用途 |
|-------|------|------|
| V3 Security Overhaul | `.claude/skills/v3-security-overhaul/SKILL.md` | 安全架构整改指南 |
| Verification & QA | `.claude/skills/verification-quality/SKILL.md` | 代码质量验证 |

### 7.3 文件引用汇总

```
写入者:
  - .claude/helpers/security-scanner.sh (简化格式)
  - .claude/helpers/sync-v3-metrics.sh (完整格式)
  - .claude/helpers/metrics-db.mjs (SQLite 导出)

读取者:
  - 间接：v3.sh 帮助文档引用

相关状态文件:
  - .claude-flow/metrics/security-audit.json (本地检查)
  - .claude-flow/security/scan-results.json (扫描详情)
  - .claude-flow/daemon-state.json (worker 统计)
```

---

*文档结束*
