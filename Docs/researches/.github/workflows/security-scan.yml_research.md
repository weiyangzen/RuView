# GitHub Actions Workflow: security-scan.yml - Security Scanning

## 场景与职责

本工作流是项目的**综合安全扫描流水线**，实现了从代码到容器、从依赖到基础设施的全方位安全检测。它是WiFi-DensePose项目的安全门禁，确保所有代码和产物都经过严格的安全审查。

**核心职责：**
1. 静态应用安全测试（SAST）- Bandit、Semgrep
2. 依赖漏洞扫描 - Safety、pip-audit、Snyk
3. 容器安全扫描 - Trivy、Grype、Docker Scout
4. 基础设施即代码扫描 - Checkov、Terrascan、KICS
5. 密钥泄露检测 - TruffleHog、GitLeaks、detect-secrets
6. 许可证合规检查
7. 安全策略合规验证

## 功能点目的

### 1. SAST扫描（sast Job）
- **Bandit**：Python代码安全漏洞扫描（SARIF输出）
- **Semgrep**：多规则集安全扫描（security-audit、secrets、python、docker、kubernetes）
- **GitHub Security集成**：SARIF结果上传到Security标签页

### 2. 依赖漏洞扫描（dependency-scan Job）
- **Safety**：PyPI依赖已知漏洞检查
- **pip-audit**：Python包漏洞审计
- **Snyk**：商业级漏洞扫描（SARIF输出）
- **产物上传**：漏洞报告归档

### 3. 容器安全扫描（container-scan Job）
- **Trivy**：容器镜像漏洞扫描（SARIF）
- **Grype**：Anchore容器扫描（SARIF）
- **Docker Scout**：Docker官方扫描工具
- **多扫描器交叉验证**：提高检测覆盖率

### 4. IaC安全扫描（iac-scan Job）
- **Checkov**：多框架扫描（kubernetes、dockerfile、terraform、ansible）
- **Terrascan**：Kubernetes安全策略
- **KICS**：Checkmarx基础设施扫描

### 5. 密钥扫描（secret-scan Job）
- **TruffleHog**：深层密钥泄露检测（仅验证密钥）
- **GitLeaks**：Git历史密钥扫描
- **detect-secrets**：本地密钥检测和基线审计

### 6. 许可证扫描（license-scan Job）
- **pip-licenses**：生成依赖许可证清单
- **licensecheck**：许可证合规验证

### 7. 安全策略合规（compliance-check Job）
- **安全策略文件检查**：验证SECURITY.md存在
- **安全头检查**：检查代码中安全相关配置
- **Kubernetes安全上下文**：验证manifests安全配置

### 8. 安全报告汇总（security-report Job）
- **汇总报告**：生成Markdown格式安全摘要
- **Slack通知**：关键发现通知安全团队
- **自动Issue创建**：严重问题自动创建跟踪Issue

## 具体技术实现

### 关键流程

```
触发（push/PR/定时/手动）
    ↓
并行安全扫描
├── SAST（Bandit + Semgrep）
├── 依赖扫描（Safety + pip-audit + Snyk）
├── 容器扫描（Trivy + Grype + Docker Scout）
├── IaC扫描（Checkov + Terrascan + KICS）
├── 密钥扫描（TruffleHog + GitLeaks + detect-secrets）
├── 许可证扫描
└── 合规检查
    ↓
报告汇总和通知
```

### 数据结构

**Semgrep规则集：**
```yaml
config: >-
  p/security-audit
  p/secrets
  p/python
  p/docker
  p/kubernetes
```

**扫描触发条件：**
| 触发器 | 分支/条件 | 执行内容 |
|--------|-----------|----------|
| push | main, develop, feat/* | 完整扫描 |
| pull_request | main, develop | 完整扫描 |
| schedule | 每天2:00 UTC | 完整扫描 |
| workflow_dispatch | - | 手动触发 |

**权限配置：**
```yaml
permissions:
  security-events: write
  actions: read
  contents: read
```

### 关键命令

**Bandit扫描：**
```bash
bandit -r src/ -f sarif -o bandit-results.sarif
```

**Semgrep扫描：**
```bash
semgrep --config=p/security-audit --config=p/secrets --config=p/python --sarif --output=semgrep.sarif src/
```

**Safety检查：**
```bash
safety check --json --output safety-report.json
```

**pip-audit：**
```bash
pip-audit --format=json --output=pip-audit-report.json
```

**Trivy容器扫描：**
```bash
trivy image --format sarif --output trivy-results.sarif wifi-densepose:scan
```

**Grype扫描：**
```bash
grype wifi-densepose:scan --output sarif
```

**Checkov IaC扫描：**
```bash
checkov --directory . --framework kubernetes,dockerfile,terraform,ansible --output sarif
```

**TruffleHog：**
```bash
trufflehog --path ./ --base main --head HEAD --only-verified
```

**GitLeaks：**
```bash
gitleaks detect --source . --verbose
```

**detect-secrets：**
```bash
detect-secrets scan --all-files --baseline .secrets.baseline
detect-secrets audit .secrets.baseline
```

**许可证检查：**
```bash
pip-licenses --format=json --output-file=licenses.json
licensecheck --zero
```

## 关键代码路径与文件引用

### 工作流文件
- `.github/workflows/security-scan.yml` - 本工作流定义（449行）

### 应用代码
- `src/` - Python源代码（SAST扫描目标）
- `Dockerfile` - 容器镜像定义
- `k8s/` - Kubernetes manifests（IaC扫描目标）

### 安全相关文件
- `SECURITY.md` - 安全策略（合规检查）
- `.secrets.baseline` - detect-secrets基线

### 使用的GitHub Actions
- `actions/checkout@v4` - 代码检出
- `actions/setup-python@v5` - Python环境
- `actions/upload-artifact@v4` - 报告上传
- `actions/download-artifact@v4` - 报告下载
- `returntocorp/semgrep-action@v1` - Semgrep扫描
- `snyk/actions/python@master` - Snyk扫描
- `aquasecurity/trivy-action@master` - Trivy扫描
- `anchore/scan-action@v3` - Grype扫描
- `docker/scout-action@v1` - Docker Scout
- `bridgecrewio/checkov-action@master` - Checkov扫描
- `tenable/terrascan-action@main` - Terrascan
- `checkmarx/kics-github-action@master` - KICS
- `trufflesecurity/trufflehog@main` - TruffleHog
- `gitleaks/gitleaks-action@v2` - GitLeaks
- `github/codeql-action/upload-sarif@v3` - SARIF上传
- `8398a7/action-slack@v3` - Slack通知
- `actions/github-script@v6` - Issue创建

## 依赖与外部交互

### Secrets依赖
| Secret | 用途 |
|--------|------|
| SEMGREP_APP_TOKEN | Semgrep云扫描（可选） |
| SNYK_TOKEN | Snyk漏洞扫描 |
| GITLEAKS_LICENSE | GitLeaks商业功能（可选） |
| SECURITY_SLACK_WEBHOOK_URL | 安全通知（可选） |
| GITHUB_TOKEN | Issue创建、SARIF上传 |

### 外部服务
- **GitHub Security** - 漏洞展示和跟踪
- **Snyk** - 商业漏洞数据库
- **Semgrep Registry** - 规则集
- **Slack** - 安全通知

### 触发条件
| 事件 | 说明 |
|------|------|
| push | main, develop, feat/*分支 |
| pull_request | main, develop分支 |
| schedule | 每天2:00 UTC定时扫描 |
| workflow_dispatch | 手动触发 |

### 扫描产物
| 产物 | 格式 | 用途 |
|------|------|------|
| bandit-results.sarif | SARIF | GitHub Security |
| semgrep.sarif | SARIF | GitHub Security |
| snyk-results.sarif | SARIF | GitHub Security |
| trivy-results.sarif | SARIF | GitHub Security |
| grype-results.sarif | SARIF | GitHub Security |
| scout-results.sarif | SARIF | GitHub Security |
| checkov-results.sarif | SARIF | GitHub Security |
| kics-results.sarif | SARIF | GitHub Security |
| safety-report.json | JSON | 漏洞分析 |
| pip-audit-report.json | JSON | 漏洞分析 |
| licenses.json | JSON | 合规审计 |
| security-summary.md | Markdown | 人工审查 |

## 风险、边界与改进建议

### 当前风险

1. **误报处理**
   - 多个扫描器可能产生大量误报，使用continue-on-error掩盖
   - 建议：建立误报标记机制和基线管理

2. **扫描时间**
   - 多扫描器并行执行时间长，可能阻塞PR合并
   - 建议：分离快速扫描（PR）和完整扫描（main分支）

3. **Secret扫描局限**
   - detect-secrets使用continue-on-error，可能遗漏真实泄露
   - 建议：建立secret白名单和审核流程

4. **容器扫描时机**
   - 每次push都构建镜像扫描，资源消耗大
   - 建议：使用缓存或仅在Dockerfile变更时扫描

5. **Snyk依赖**
   - 依赖外部商业服务，存在可用性风险
   - 建议：配置备用扫描器或离线模式

### 边界条件

1. **权限要求**：security-events: write权限需要谨慎管理
2. **扫描范围**：某些扫描器仅检查特定文件类型
3. **网络依赖**：部分扫描器需要访问外部规则库
4. **资源限制**：大型仓库扫描可能超时

### 改进建议

1. **扫描优化**：
   - 实施增量扫描，仅检查变更文件
   - 使用更激进的缓存策略
   - 分离关键和非关键扫描

2. **误报管理**：
   - 建立统一的白名单机制
   - 定期审查和更新基线
   - 集成AI辅助的误报分类

3. **响应流程**：
   - 建立漏洞响应SLA
   - 自动化严重漏洞修复PR
   - 集成JIRA等工单系统

4. **覆盖增强**：
   - 增加模糊测试（AFL++、libFuzzer）
   - 集成DAST扫描（OWASP ZAP）
   - 增加供应链安全（SLSA、Sigstore）

5. **报告改进**：
   - 生成统一的安全仪表板
   - 趋势分析和历史对比
   - 团队/个人安全指标

6. **合规增强**：
   - 增加SOC2、ISO27001相关检查
   - 生成合规报告
   - 审计日志保留
