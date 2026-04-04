# GitHub Actions Workflow: cd.yml - Continuous Deployment

## 场景与职责

本工作流是项目的**持续部署（CD）流水线**，负责将经过CI验证的代码自动部署到staging和production环境。它是WiFi-DensePose项目的核心部署基础设施，实现了从代码提交到生产环境的自动化交付。

**核心职责：**
1. 自动触发部署（main分支→staging，tag→production）
2. 执行蓝绿部署（Blue-Green Deployment）实现零停机发布
3. 提供自动回滚能力保障部署安全
4. 执行部署后健康检查和监控
5. 集成Slack通知和GitHub Issue创建实现故障响应

## 功能点目的

### 1. 多触发器部署策略
- **Push触发**：main分支自动部署到staging，v*标签部署到production
- **workflow_run触发**：CI成功后自动触发部署
- **workflow_dispatch**：支持手动触发，可选择环境和强制部署选项

### 2. 环境感知部署
- 自动检测部署环境（staging/production）
- 动态确定镜像标签（commit SHA或version tag）
- 验证镜像在容器注册表中存在

### 3. 蓝绿部署（Production）
- 创建green版本部署
- 等待green部署就绪
- 直接测试green Pod健康状态
- 切换Service selector指向green
- 清理旧版本（blue）

### 4. 自动回滚
- 部署失败时自动执行kubectl rollout undo
- 支持staging和production环境的回滚
- 回滚后验证Pod状态

### 5. 部署后监控
- 5分钟持续健康检查（每30秒一次）
- 更新GitHub Deployment状态
- Slack成功/失败通知
- 生产部署失败自动创建Issue

## 具体技术实现

### 关键流程

```
触发条件 → 预部署检查 → 部署Staging → 部署Production → 后部署监控 → 通知
                ↓              ↓              ↓
           镜像验证      滚动更新      蓝绿部署
           环境确定      冒烟测试      流量切换
           标签确定      集成测试      备份清理
```

### 数据结构

**环境配置映射：**
| 环境 | 触发条件 | 命名空间 | URL | Kubeconfig Secret |
|------|----------|----------|-----|-------------------|
| staging | main分支 | wifi-densepose-staging | staging.wifi-densepose.com | KUBE_CONFIG_DATA_STAGING |
| production | v*标签 | wifi-densepose | wifi-densepose.com | KUBE_CONFIG_DATA_PRODUCTION |

**部署参数：**
- Registry: `ghcr.io`
- Image: `${{ github.repository }}`
- Timeout: 600s（滚动更新）
- Health check endpoints: `/health`, `/api/v1/info`, `/api/v1/status`

### 关键命令

**镜像验证：**
```bash
docker manifest inspect ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ steps.determine-tag.outputs.tag }}
```

**Staging部署：**
```bash
kubectl set image deployment/wifi-densepose wifi-densepose=<image> -n wifi-densepose-staging
kubectl rollout status deployment/wifi-densepose -n wifi-densepose-staging --timeout=600s
```

**蓝绿部署流程：**
```bash
# 1. 备份当前部署和数据库
kubectl get deployment wifi-densepose -n wifi-densepose -o yaml > backup-deployment.yaml
kubectl exec -n wifi-densepose deployment/postgres -- pg_dump -U wifi_user wifi_densepose > backup-db.sql

# 2. 创建green部署
kubectl patch deployment wifi-densepose -n wifi-densepose -p '{"spec":{"template":{"metadata":{"labels":{"version":"green"}}}}}'
kubectl set image deployment/wifi-densepose wifi-densepose=<new-image> -n wifi-densepose

# 3. 等待green就绪
kubectl rollout status deployment/wifi-densepose -n wifi-densepose --timeout=600s
kubectl wait --for=condition=ready pod -l app=wifi-densepose,version=green -n wifi-densepose --timeout=300s

# 4. 切换流量
kubectl patch service wifi-densepose-service -n wifi-densepose -p '{"spec":{"selector":{"version":"green"}}}'

# 5. 清理旧版本
kubectl label pods -n wifi-densepose -l app=wifi-densepose,version!=green version-
```

**自动回滚：**
```bash
kubectl rollout undo deployment/wifi-densepose -n ${{ env.NAMESPACE }}
kubectl rollout status deployment/wifi-densepose -n ${{ env.NAMESPACE }} --timeout=600s
```

## 关键代码路径与文件引用

### 工作流文件
- `.github/workflows/cd.yml` - 本工作流定义（352行）

### 依赖的CI工作流
- `.github/workflows/ci.yml` - 上游CI流水线，触发本工作流

### 部署目标
- Kubernetes Deployment: `wifi-densepose`（staging和production命名空间）
- Kubernetes Service: `wifi-densepose-service`
- Database: PostgreSQL（通过kubectl exec执行pg_dump备份）

### 健康检查端点
- `https://staging.wifi-densepose.com/health`
- `https://staging.wifi-densepose.com/api/v1/info`
- `https://wifi-densepose.com/health`
- `https://wifi-densepose.com/api/v1/info`

### 使用的GitHub Actions
- `actions/checkout@v4` - 代码检出
- `azure/setup-kubectl@v3` - kubectl安装
- `actions/upload-artifact@v3` - 备份文件上传
- `actions/github-script@v6` - GitHub API调用（Deployment状态更新、Issue创建）
- `8398a7/action-slack@v3` - Slack通知

## 依赖与外部交互

### Secrets依赖
| Secret | 用途 |
|--------|------|
| KUBE_CONFIG_DATA_STAGING | Staging环境kubeconfig（base64编码） |
| KUBE_CONFIG_DATA_PRODUCTION | Production环境kubeconfig（base64编码） |
| SLACK_WEBHOOK_URL | 部署通知 |
| SECURITY_SLACK_WEBHOOK_URL | 安全相关通知（预留） |

### 外部服务
- **GitHub Container Registry (ghcr.io)** - 镜像存储
- **Kubernetes集群** - 部署目标（staging和production）
- **PostgreSQL数据库** - 应用数据库（部署前备份）
- **Slack** - 通知渠道
- **GitHub API** - Deployment状态和Issue管理

### 网络依赖
- `https://staging.wifi-densepose.com` - Staging环境URL
- `https://wifi-densepose.com` - Production环境URL

## 风险、边界与改进建议

### 当前风险

1. **Secret管理风险**
   - kubeconfig以base64形式存储在Secrets中，权限管理不当可能导致集群被未授权访问
   - 建议：使用短期凭证（如IRSA、Workload Identity）替代长期kubeconfig

2. **数据库备份可靠性**
   - 备份通过kubectl exec执行，如果Pod不健康可能失败
   - 建议：使用专用备份Job或Velero等备份工具

3. **蓝绿部署局限性**
   - 当前实现依赖Pod标签切换，不支持数据库schema变更
   - 建议：增加数据库迁移Job和schema版本管理

4. **健康检查简单**
   - 仅检查HTTP 200，不验证业务功能
   - 建议：增加更全面的集成测试作为部署门控

5. **回滚粒度**
   - 回滚基于Deployment revision，不区分配置和数据
   - 建议：实现配置和数据的独立回滚机制

### 边界条件

1. **并发部署**：同一环境不支持并发部署（Kubernetes Deployment机制限制）
2. **镜像存在性**：部署前必须验证镜像存在，否则提前失败
3. **超时处理**：滚动更新600s超时，健康检查300s超时
4. **依赖关系**：production部署依赖staging部署成功

### 改进建议

1. **金丝雀部署**：在蓝绿部署前增加金丝雀阶段，逐步切换流量比例
2. **SLO监控**：集成Prometheus/Grafana验证部署后SLO指标
3. **自动化测试增强**：部署后执行端到端测试套件
4. **多区域部署**：支持多可用区/多区域的渐进式部署
5. **Feature Flag集成**：与LaunchDarkly等特性开关服务集成，实现更细粒度的发布控制
6. **混沌工程**：定期执行故障注入验证系统韧性
