# security-scanner.sh 深度研究文档

## 1. 场景与职责

`security-scanner.sh` 是 Claude Flow V3 的安全扫描工作器，负责定期扫描代码库中的安全漏洞、敏感信息泄露和已知危险模式。作为安全审计的核心组件，它帮助维护代码库的安全状态。

**核心职责：**
- 定期执行安全扫描（默认30分钟节流）
- 检测硬编码密钥和密码
- 识别 SQL 注入、命令注入等漏洞模式
- 检查不安全的 eval 使用
- 生成安全审计报告
- 更新 CVE 修复状态

## 2. 功能点目的

### 2.1 节流控制 (should_run)
- **目的**：控制扫描频率
- **间隔**：1800秒（30分钟）
- **机制**：`.scanner-last-run` 时间戳文件

### 2.2 密钥扫描 (scan_secrets)
- **目的**：检测硬编码敏感信息
- **扫描模式**：
  - `password\s*=\s*['"][^'"]+['"]`
  - `api[_-]?key\s*=\s*['"][^'"]+['"]`
  - `secret\s*=\s*['"][^'"]+['"]`
  - `token\s*=\s*['"][^'"]+['"]`
  - `private[_-]?key`
- **扫描目录**：`src/`, `v3/`
- **排除**：node_modules, .git

### 2.3 漏洞扫描 (scan_vulnerabilities)
- **目的**：识别危险代码模式
- **检测项**：
  - SQL 注入：`execute\s*\(`
  - 命令注入：`exec\s*\(|spawn\s*\(`
  - 不安全 eval：`\beval\s*\(`
- **排除**：测试文件（`.test.`）

### 2.4 NPM 审计 (check_npm_audit)
- **目的**：检查依赖漏洞
- **现状**：已禁用（返回 0）
- **原因**：性能考虑（npm audit 较慢）

### 2.5 状态评估
- **clean**：无问题（total_issues = 0）
- **warning**：少量问题（1-10）
- **critical**：大量问题（> 10）

## 3. 具体技术实现

### 3.1 密钥扫描实现
```bash
scan_secrets() {
  local secrets_found=0
  local patterns=(
    "password\s*=\s*['\"][^'\"]+['\"]"
    "api[_-]?key\s*=\s*['\"][^'\"]+['\"]"
    "secret\s*=\s*['\"][^'\"]+['\"]"
    "token\s*=\s*['\"][^'\"]+['\"]"
    "private[_-]?key"
  )
  
  for pattern in "${patterns[@]}"; do
    local count=$(grep -riE "$pattern" "$PROJECT_ROOT/src" "$PROJECT_ROOT/v3" 2>/dev/null | \
      grep -v node_modules | grep -v ".git" | wc -l | tr -d '[:space:]')
    count=${count:-0}
    secrets_found=$((secrets_found + count))
  done
  
  echo "$secrets_found"
}
```

### 3.2 漏洞扫描实现
```bash
scan_vulnerabilities() {
  local vulns=0
  
  # SQL 注入
  local sql_count=$(grep -rE "execute\s*\(" "$PROJECT_ROOT/src" "$PROJECT_ROOT/v3" 2>/dev/null | \
    grep -v node_modules | grep -v ".test." | wc -l | tr -d '[:space:]')
  vulns=$((vulns + ${sql_count:-0}))
  
  # 命令注入
  local cmd_count=$(grep -rE "exec\s*\(|spawn\s*\(" "$PROJECT_ROOT/src" "$PROJECT_ROOT/v3" 2>/dev/null | \
    grep -v node_modules | grep -v ".test." | wc -l | tr -d '[:space:]')
  vulns=$((vulns + ${cmd_count:-0}))
  
  # 不安全 eval
  local eval_count=$(grep -rE "\beval\s*\(" "$PROJECT_ROOT/src" "$PROJECT_ROOT/v3" 2>/dev/null | \
    grep -v node_modules | wc -l | tr -d '[:space:]')
  vulns=$((vulns + ${eval_count:-0}))
  
  echo "$vulns"
}
```

### 3.3 输出格式
生成 `scan-results.json`：
```json
{
  "status": "clean|warning|critical",
  "timestamp": "2024-01-01T00:00:00+00:00",
  "findings": {
    "secrets": 0,
    "vulnerabilities": 0,
    "npm_audit": 0,
    "total": 0
  },
  "cves": {
    "tracked": ["CVE-1", "CVE-2", "CVE-3"],
    "remediated": 3
  }
}
```

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用
| 路径 | 用途 |
|------|------|
| `.claude-flow/security/scan-results.json` | 扫描结果存储 |
| `.claude-flow/security/audit-status.json` | 审计状态 |
| `.claude-flow/security/.scanner-last-run` | 节流时间戳 |
| `src/`, `v3/` | 扫描目标目录 |

### 4.2 CLI 接口
```bash
./security-scanner.sh [run|check|force|status]
```

| 命令 | 功能 |
|------|------|
| run/scan | 立即执行扫描 |
| check | 检查节流后执行（默认） |
| force | 忽略节流强制执行 |
| status | 显示当前扫描状态 |

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 必需 |
|------|------|------|
| grep | 模式匹配 | 是 |
| wc | 计数 | 是 |
| jq | JSON 解析（status 命令） | 否 |
| npm audit | 依赖审计 | 否（已禁用） |

### 5.2 调用方
- `worker-manager.sh`: 定期调度（30分钟间隔）
- 用户/CI: 手动执行

### 5.3 被调用方
- 无

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **误报率高**
   - 现状：简单正则匹配
   - 问题：合法代码可能匹配（如注释中的示例密码）
   - 示例：`// password = "example"` 会被标记

2. **漏报风险**
   - 现状：固定模式列表
   - 问题：新型攻击模式无法检测
   - 示例：模板字符串注入 `${userInput}`

3. **无上下文分析**
   - 现状：纯文本匹配
   - 问题：无法区分测试代码和生产代码

4. **npm audit 已禁用**
   - 现状：始终返回 0
   - 风险：依赖漏洞无法检测

5. **硬编码 CVE 状态**
   - 现状：始终报告 3 个 CVE 已修复
   - 问题：与实际修复状态可能不符

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| src/ 或 v3/ 不存在 | grep 返回空，计数为 0 |
| 无匹配项 | 返回 0，状态为 clean |
| 权限不足 | 2>/dev/null 静默忽略 |
| jq 未安装 | status 命令输出原始文本 |

### 6.3 改进建议

1. **添加排除注释支持**
   ```bash
   # 跳过带有 security-scan-ignore 注释的行
   grep -riE "$pattern" ... | \
     grep -v "security-scan-ignore" | \
     wc -l
   ```

2. **上下文感知扫描**
   ```bash
   # 使用更复杂的模式排除注释
   grep -riE "$pattern" ... | \
     grep -vE "^\s*//|#.*$pattern" | \
     grep -vE "test|spec|mock" | \
     wc -l
   ```

3. **集成 Semgrep**
   ```bash
   # 使用 Semgrep 规则集进行更准确的扫描
   if command -v semgrep &>/dev/null; then
     semgrep --config=auto "$PROJECT_ROOT/src"
   fi
   ```

4. **启用 npm audit**
   ```bash
   check_npm_audit() {
     if [ -f "$PROJECT_ROOT/package-lock.json" ]; then
       npm audit --json 2>/dev/null | \
         jq '.metadata.vulnerabilities.total // 0'
     else
       echo "0"
     fi
   }
   ```

5. **动态 CVE 跟踪**
   ```bash
   # 从 metrics-db.mjs 读取实际 CVE 状态
   check_cve_status() {
     local db="$PROJECT_ROOT/.claude-flow/metrics.db"
     if [ -f "$db" ]; then
       sqlite3 "$db" "SELECT COUNT(*) FROM cve_status WHERE status='fixed'"
     else
       echo "0"
     fi
   }
   ```

6. **添加基线模式**
   ```bash
   # 创建已知安全问题的基线文件
   # 后续扫描只报告新问题
   if [ -f ".claude-flow/security/baseline.json" ]; then
     # 对比基线，仅输出增量
   fi
   ```

7. **多语言支持**
   ```bash
   # 针对不同语言使用特定规则
   case "$file" in
     *.py) patterns=PYTHON_PATTERNS ;;
     *.js) patterns=JS_PATTERNS ;;
     *.ts) patterns=TS_PATTERNS ;;
   esac
   ```
