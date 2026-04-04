# deploy.sh 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标
`deploy.sh` 是 WiFi-DensePose 项目的 **AWS 云原生部署编排脚本**，负责将整个系统从代码状态部署到生产级 AWS 基础设施上。它是项目 DevOps 流程的核心入口点。

### 1.2 使用场景
- **CI/CD 集成**: 作为 GitHub Actions/GitLab CI 的部署步骤
- **手动部署**: 运维人员手动执行完整或部分部署
- **环境初始化**: 新环境的首次基础设施搭建
- **监控栈部署**: 独立部署 Prometheus/Grafana/Fluentd 监控体系

### 1.3 目标环境
- **云平台**: AWS (默认 us-west-2)
- **容器编排**: Kubernetes (EKS)
- **基础设施即代码**: Terraform
- **镜像仓库**: AWS ECR
- **监控栈**: Prometheus + Grafana + Fluentd

---

## 2. 功能点目的

### 2.1 功能模块概览

| 功能模块 | 函数名 | 目的 |
|---------|--------|------|
| 前置检查 | `check_prerequisites()` | 验证部署所需的 CLI 工具和权限 |
| 基础设施部署 | `deploy_infrastructure()` | 使用 Terraform 创建 AWS 资源 |
| K8s 资源部署 | `deploy_kubernetes()` | 部署应用相关的 K8s 资源 |
| 监控栈部署 | `deploy_monitoring()` | 部署 Prometheus/Grafana/Fluentd |
| 镜像构建推送 | `build_and_push_images()` | 构建 Docker 镜像并推送到 ECR |
| 健康检查 | `run_health_checks()` | 验证部署后的服务状态 |
| CI/CD 配置 | `setup_cicd()` | 检查并提示配置 CI/CD secrets |
| 清理 | `cleanup()` | 清理临时文件 |

### 2.2 部署目标支持

脚本支持以下部署目标（通过命令行参数指定）：

```bash
./deploy.sh infrastructure  # 仅部署 Terraform 基础设施
./deploy.sh kubernetes      # 仅部署 K8s 资源
./deploy.sh monitoring      # 仅部署监控栈
./deploy.sh images          # 仅构建并推送镜像
./deploy.sh health          # 仅运行健康检查
./deploy.sh cicd            # 仅配置 CI/CD
./deploy.sh all             # 执行完整部署（默认）
```

---

## 3. 具体技术实现

### 3.1 前置检查实现 (`check_prerequisites`)

**检查项清单**:
```bash
# 必需 CLI 工具
- aws (AWS CLI)
- kubectl (Kubernetes CLI)
- helm (Kubernetes 包管理器)
- terraform (基础设施即代码)
- docker (容器运行时)

# 权限验证
- AWS STS GetCallerIdentity (验证 AWS 凭证)
- Docker daemon 运行状态
```

**关键代码路径**:
```bash
# 工具检查循环
for tool in aws kubectl helm terraform docker; do
    if ! command -v "$tool" &> /dev/null; then
        missing_tools+=("$tool")
    fi
done

# AWS 凭证检查
if ! aws sts get-caller-identity &> /dev/null; then
    log_error "AWS credentials not configured or invalid"
fi

# Docker daemon 检查
if ! docker info &> /dev/null; then
    log_error "Docker daemon is not running"
fi
```

### 3.2 Terraform 基础设施部署 (`deploy_infrastructure`)

**部署流程**:
1. `terraform init` - 初始化 Terraform 工作区
2. `terraform plan` - 生成执行计划并保存到 tfplan
3. `terraform apply tfplan` - 应用计划创建资源
4. `aws eks update-kubeconfig` - 更新本地 kubeconfig

**关键代码路径**:
```bash
cd "${SCRIPT_DIR}/terraform"

# Initialize Terraform
terraform init

# Plan deployment
terraform plan -var="environment=${ENVIRONMENT}" \
    -var="aws_region=${AWS_REGION}" -out=tfplan

# Apply deployment
terraform apply tfplan

# Update kubeconfig
aws eks update-kubeconfig --region "${AWS_REGION}" \
    --name "${PROJECT_NAME}-cluster"
```

**预期 Terraform 资源** (根据脚本推断):
- AWS EKS 集群 (`${PROJECT_NAME}-cluster`)
- VPC 网络配置
- IAM 角色和策略
- ECR 镜像仓库
- 安全组

### 3.3 Kubernetes 资源部署 (`deploy_kubernetes`)

**部署资源清单**:
```yaml
# 命名空间
k8s/namespace.yaml          # 创建 wifi-densepose namespace

# 配置和密钥
k8s/configmap.yaml          # 应用配置 ConfigMap
k8s/secrets.yaml            # 敏感信息 Secrets

# 应用工作负载
k8s/deployment.yaml         # 应用 Deployment
k8s/service.yaml            # 服务 Service
k8s/ingress.yaml            # 入口 Ingress
k8s/hpa.yaml                # 水平自动伸缩 HPA
```

**关键代码路径**:
```bash
# Create namespaces
kubectl apply -f k8s/namespace.yaml

# Deploy ConfigMaps and Secrets
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secrets.yaml

# Deploy application
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml
kubectl apply -f k8s/hpa.yaml

# Wait for deployment
kubectl wait --for=condition=available --timeout=300s \
    deployment/wifi-densepose -n wifi-densepose
```

### 3.4 监控栈部署 (`deploy_monitoring`)

**监控组件**:
1. **Prometheus** - 指标收集和存储
2. **Grafana** - 可视化仪表板
3. **Fluentd** - 日志收集

**关键代码路径**:
```bash
# Add Helm repositories
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Create monitoring namespace
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -

# Deploy Prometheus
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
    --namespace monitoring \
    --values monitoring/prometheus-values.yaml \
    --wait

# Deploy Grafana dashboard
kubectl create configmap grafana-dashboard \
    --from-file=monitoring/grafana-dashboard.json \
    --namespace monitoring \
    --dry-run=client -o yaml | kubectl apply -f -

# Deploy Fluentd
kubectl apply -f logging/fluentd-config.yml
```

### 3.5 镜像构建与推送 (`build_and_push_images`)

**流程**:
1. 获取 ECR 登录令牌
2. 构建 Docker 镜像
3. 打标签 (latest + git commit hash)
4. 推送到 ECR

**关键代码路径**:
```bash
# Get ECR login token
aws ecr get-login-password --region "${AWS_REGION}" | \
    docker login --username AWS --password-stdin \
    "$(aws sts get-caller-identity --query Account --output text).dkr.ecr.${AWS_REGION}.amazonaws.com"

# Build application image
docker build -t "${PROJECT_NAME}:latest" .

# Tag and push to ECR
local ecr_repo="$(aws sts get-caller-identity --query Account --output text).dkr.ecr.${AWS_REGION}.amazonaws.com/${PROJECT_NAME}"
docker tag "${PROJECT_NAME}:latest" "${ecr_repo}:latest"
docker tag "${PROJECT_NAME}:latest" "${ecr_repo}:$(git rev-parse --short HEAD)"

docker push "${ecr_repo}:latest"
docker push "${ecr_repo}:$(git rev-parse --short HEAD)"
```

### 3.6 健康检查 (`run_health_checks`)

**检查项**:
```bash
# Pod 状态
kubectl get pods -n wifi-densepose

# 服务端点
kubectl get endpoints -n wifi-densepose

# Ingress 状态
kubectl get ingress -n wifi-densepose

# 应用健康端点测试
curl -f "http://${app_url}/health"
```

### 3.7 主函数流程控制 (`main`)

```bash
main() {
    log_info "Starting WiFi-DensePose deployment..."
    
    # Set trap for cleanup
    trap cleanup EXIT
    
    # Run deployment steps
    check_prerequisites
    
    case "${1:-all}" in
        "infrastructure") deploy_infrastructure ;;
        "kubernetes")     deploy_kubernetes ;;
        "monitoring")     deploy_monitoring ;;
        "images")         build_and_push_images ;;
        "health")         run_health_checks ;;
        "cicd")           setup_cicd ;;
        "all")
            deploy_infrastructure
            build_and_push_images
            deploy_kubernetes
            deploy_monitoring
            setup_cicd
            run_health_checks
            ;;
        *)
            log_error "Unknown deployment target: $1"
            exit 1
            ;;
    esac
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 脚本内部结构

```
deploy.sh
├── 配置区域 (行 8-20)
│   ├── SCRIPT_DIR      # 脚本所在目录
│   ├── PROJECT_NAME    # 项目名称
│   ├── ENVIRONMENT     # 部署环境
│   ├── AWS_REGION      # AWS 区域
│   └── KUBECONFIG_PATH # kubeconfig 路径
│
├── 日志函数 (行 22-37)
│   ├── log_info()      # 蓝色信息日志
│   ├── log_success()   # 绿色成功日志
│   ├── log_warning()   # 黄色警告日志
│   └── log_error()     # 红色错误日志
│
├── 功能函数 (行 39-245)
│   ├── check_prerequisites()    # 行 39-73
│   ├── deploy_infrastructure()  # 行 75-99
│   ├── deploy_kubernetes()      # 行 101-126
│   ├── deploy_monitoring()      # 行 128-160
│   ├── build_and_push_images()  # 行 162-183
│   ├── run_health_checks()      # 行 185-215
│   ├── setup_cicd()             # 行 217-245
│   └── cleanup()                # 行 247-251
│
└── 主函数 (行 253-319)
    └── main()            # 入口函数
```

### 4.2 外部依赖文件

| 文件路径 | 用途 | 必需 |
|---------|------|------|
| `terraform/` | Terraform 配置文件目录 | 是 (infrastructure 目标) |
| `k8s/namespace.yaml` | K8s 命名空间定义 | 是 (kubernetes 目标) |
| `k8s/configmap.yaml` | K8s ConfigMap 定义 | 是 (kubernetes 目标) |
| `k8s/secrets.yaml` | K8s Secrets 定义 | 是 (kubernetes 目标) |
| `k8s/deployment.yaml` | K8s Deployment 定义 | 是 (kubernetes 目标) |
| `k8s/service.yaml` | K8s Service 定义 | 是 (kubernetes 目标) |
| `k8s/ingress.yaml` | K8s Ingress 定义 | 是 (kubernetes 目标) |
| `k8s/hpa.yaml` | K8s HPA 定义 | 是 (kubernetes 目标) |
| `monitoring/prometheus-values.yaml` | Prometheus Helm values | 是 (monitoring 目标) |
| `monitoring/grafana-dashboard.json` | Grafana 仪表板配置 | 是 (monitoring 目标) |
| `logging/fluentd-config.yml` | Fluentd 配置 | 是 (monitoring 目标) |
| `Dockerfile` | Docker 镜像构建定义 | 是 (images 目标) |
| `.github/workflows/ci.yml` | GitHub Actions CI | 否 (cicd 目标检查) |
| `.github/workflows/cd.yml` | GitHub Actions CD | 否 (cicd 目标检查) |
| `.gitlab-ci.yml` | GitLab CI 配置 | 否 (cicd 目标检查) |

---

## 5. 依赖与外部交互

### 5.1 外部 CLI 工具依赖

| 工具 | 最低版本 | 用途 |
|------|---------|------|
| aws-cli | 未指定 | AWS API 调用 |
| kubectl | 未指定 | Kubernetes 集群操作 |
| helm | 未指定 | Kubernetes 包管理 |
| terraform | 未指定 | 基础设施即代码 |
| docker | 未指定 | 容器构建和推送 |

### 5.2 AWS 服务依赖

| 服务 | 用途 |
|------|------|
| EKS | Kubernetes 集群托管 |
| ECR | 容器镜像仓库 |
| STS | 身份验证验证 |
| VPC | 网络基础设施 |
| IAM | 权限管理 |

### 5.3 Helm Chart 依赖

| Chart | 仓库 | 用途 |
|-------|------|------|
| kube-prometheus-stack | prometheus-community | Prometheus + Grafana |

### 5.4 环境变量

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `ENVIRONMENT` | `production` | 部署环境 |
| `AWS_REGION` | `us-west-2` | AWS 区域 |
| `KUBECONFIG_PATH` | `~/.kube/config` | kubeconfig 路径 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 缺少 Terraform 和 K8s 配置文件
**描述**: 脚本引用了 `terraform/` 和 `k8s/` 目录下的文件，但这些文件在仓库中不存在。
**影响**: 部署会失败
**缓解措施**: 需要创建这些配置文件

#### 风险 2: 硬编码的项目名称和命名空间
**描述**: `PROJECT_NAME="wifi-densepose"` 和 `wifi-densepose` namespace 硬编码
**影响**: 难以支持多项目部署
**缓解措施**: 通过环境变量或配置文件参数化

#### 风险 3: 没有回滚机制
**描述**: 部署失败后没有自动回滚逻辑
**影响**: 可能导致环境处于不一致状态
**缓解措施**: 添加 `terraform destroy` 和 `kubectl delete` 回滚命令

#### 风险 4: ECR 仓库可能不存在
**描述**: 脚本假设 ECR 仓库已存在
**影响**: 首次部署时镜像推送会失败
**缓解措施**: 在脚本中添加 `aws ecr create-repository` 检查

#### 风险 5: 没有资源限制检查
**描述**: 没有检查 AWS 配额、磁盘空间等资源限制
**影响**: 部署可能因资源不足而失败
**缓解措施**: 添加前置资源检查

### 6.2 边界条件

| 边界条件 | 当前行为 | 建议 |
|---------|---------|------|
| 部分部署目标失败 | 脚本退出 (set -e) | 添加 `--continue-on-error` 选项 |
| Ingress 未就绪 | 健康检查警告 | 增加等待重试逻辑 |
| Git 仓库不存在 | CI/CD 配置跳过 | 添加明确错误提示 |
| 镜像构建失败 | 脚本退出 | 添加构建日志收集 |

### 6.3 改进建议

#### 建议 1: 添加配置验证
```bash
validate_configs() {
    # 验证 Terraform 配置存在
    if [ ! -d "${SCRIPT_DIR}/terraform" ]; then
        log_error "Terraform directory not found"
        exit 1
    fi
    
    # 验证 K8s 配置存在
    for file in namespace configmap secrets deployment service ingress hpa; do
        if [ ! -f "${SCRIPT_DIR}/k8s/${file}.yaml" ]; then
            log_warning "k8s/${file}.yaml not found"
        fi
    done
}
```

#### 建议 2: 添加部署状态保存
```bash
# 在部署前保存当前状态
save_deployment_state() {
    local state_file="${SCRIPT_DIR}/.deploy-state-$(date +%Y%m%d-%H%M%S).json"
    kubectl get all -n wifi-densepose -o json > "${state_file}" 2>/dev/null || true
    echo "State saved to ${state_file}"
}
```

#### 建议 3: 添加 ECR 仓库创建
```bash
create_ecr_repository_if_needed() {
    local repo_name="$1"
    local account_id=$(aws sts get-caller-identity --query Account --output text)
    local region="${AWS_REGION}"
    
    if ! aws ecr describe-repositories --repository-names "${repo_name}" &>/dev/null; then
        log_info "Creating ECR repository: ${repo_name}"
        aws ecr create-repository --repository-name "${repo_name}"
    fi
}
```

#### 建议 4: 添加详细的部署报告
```bash
generate_deployment_report() {
    local report_file="${SCRIPT_DIR}/deploy-report-$(date +%Y%m%d-%H%M%S).md"
    
    cat > "${report_file}" << EOF
# Deployment Report

- **Timestamp**: $(date -u +%Y-%m-%dT%H:%M:%SZ)
- **Environment**: ${ENVIRONMENT}
- **AWS Region**: ${AWS_REGION}
- **Git Commit**: $(git rev-parse --short HEAD 2>/dev/null || echo "N/A")

## Resources Deployed

### Kubernetes
$(kubectl get all -n wifi-densepose 2>/dev/null || echo "Failed to get resources")

### Ingress
$(kubectl get ingress -n wifi-densepose 2>/dev/null || echo "N/A")

## Health Check Results
$(curl -s "http://${app_url}/health" 2>/dev/null || echo "Health check failed")
EOF
    
    log_info "Deployment report saved to ${report_file}"
}
```

#### 建议 5: 支持 dry-run 模式
```bash
DRY_RUN=false

if [ "$DRY_RUN" = true ]; then
    TERRAFORM_OPTS="-dry-run"
    KUBECTL_OPTS="--dry-run=client"
else
    TERRAFORM_OPTS=""
    KUBECTL_OPTS=""
fi
```

### 6.4 安全建议

1. **Secrets 管理**: 当前使用 `k8s/secrets.yaml`，建议使用 AWS Secrets Manager 或 External Secrets Operator
2. **最小权限**: 确保 AWS IAM 角色遵循最小权限原则
3. **镜像扫描**: 在推送 ECR 前添加镜像安全扫描
4. **网络策略**: 添加 Kubernetes NetworkPolicy 限制 Pod 间通信

---

## 7. 相关文件索引

### 7.1 调用方
- `.github/workflows/cd.yml` (如果存在) - CI/CD 调用
- `.gitlab-ci.yml` (如果存在) - GitLab CI 调用
- 运维人员手动执行

### 7.2 被调用方/依赖
- `terraform/` 目录 - 基础设施定义
- `k8s/` 目录 - Kubernetes 资源定义
- `monitoring/` 目录 - 监控配置
- `logging/` 目录 - 日志配置
- `Dockerfile` - 容器构建定义

### 7.3 相关脚本
- `install.sh` - 本地安装脚本
- `verify` - 验证脚本
- `Makefile` - 构建编排

---

*文档生成时间: 2026-04-05*
*研究对象版本: deploy.sh (9716 bytes)*
