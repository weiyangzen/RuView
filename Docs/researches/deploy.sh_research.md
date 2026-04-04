# deploy.sh 研究文档

## 场景与职责

`deploy.sh` 是 WiFi-DensePose 项目的云原生部署编排脚本，负责将完整的应用基础设施部署到 AWS 云环境。该脚本实现了从基础设施到应用层的全栈自动化部署，支持多种部署目标（infrastructure/kubernetes/monitoring/images/health/cicd/all）。

**核心职责：**
- 云基础设施自动化部署（Terraform + AWS EKS）
- Kubernetes 资源编排（K8s manifests + Helm charts）
- 可观测性栈部署（Prometheus + Grafana + Fluentd）
- 容器镜像构建与推送（Docker + AWS ECR）
- 健康检查与验证
- CI/CD 流水线配置

## 功能点目的

### 1. 前置条件检查 (`check_prerequisites`)
**目的：** 确保部署环境具备所有必需工具和权限
- 检查 CLI 工具：aws, kubectl, helm, terraform, docker
- 验证 AWS 凭证有效性（`aws sts get-caller-identity`）
- 确认 Docker daemon 运行状态

### 2. 基础设施部署 (`deploy_infrastructure`)
**目的：** 使用 Terraform 创建 AWS 云资源
- 执行 `terraform init` 初始化工作区
- 运行 `terraform plan` 生成执行计划
- 应用部署计划 `terraform apply tfplan`
- 更新 kubeconfig 以连接 EKS 集群

### 3. Kubernetes 资源部署 (`deploy_kubernetes`)
**目的：** 在 EKS 集群上部署应用工作负载
- 创建命名空间（`k8s/namespace.yaml`）
- 部署 ConfigMap 和 Secrets
- 部署应用 Deployment、Service、Ingress、HPA
- 等待 Deployment 就绪（`kubectl wait`）

### 4. 监控栈部署 (`deploy_monitoring`)
**目的：** 建立完整的可观测性体系
- 添加 Helm 仓库（prometheus-community, grafana）
- 部署 kube-prometheus-stack
- 配置 Grafana Dashboard（ConfigMap 方式）
- 部署 Fluentd 日志收集器

### 5. 镜像构建与推送 (`build_and_push_images`)
**目的：** 构建应用镜像并推送到私有仓库
- 获取 ECR 登录凭证
- 构建 Docker 镜像
- 打标签（latest + git commit SHA）
- 推送到 AWS ECR

### 6. 健康检查 (`run_health_checks`)
**目的：** 验证部署成功和服务可用性
- 检查 Pod 状态
- 检查 Service Endpoints
- 检查 Ingress 配置
- 测试应用健康端点（HTTP /health）

### 7. CI/CD 配置 (`setup_cicd`)
**目的：** 集成持续交付流水线
- 检测 GitHub 仓库并提示配置 Secrets
- 验证 CI/CD 配置文件存在性

## 具体技术实现

### 关键流程

```
main()
├── check_prerequisites()          # 工具链验证
├── case $1:
│   ├── infrastructure)            # 仅基础设施
│   ├── kubernetes)                # 仅 K8s 资源
│   ├── monitoring)                # 仅监控栈
│   ├── images)                    # 仅镜像构建
│   ├── health)                    # 仅健康检查
│   ├── cicd)                      # 仅 CI/CD 配置
│   └── all)                       # 完整部署（默认）
│       ├── deploy_infrastructure()
│       ├── build_and_push_images()
│       ├── deploy_kubernetes()
│       ├── deploy_monitoring()
│       ├── setup_cicd()
│       └── run_health_checks()
└── cleanup()                      # 清理临时文件
```

### 数据结构

**环境变量配置：**
```bash
PROJECT_NAME="wifi-densepose"
ENVIRONMENT="${ENVIRONMENT:-production}"
AWS_REGION="${AWS_REGION:-us-west-2}"
KUBECONFIG_PATH="${KUBECONFIG_PATH:-~/.kube/config}"
```

**颜色输出定义：**
```bash
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'
```

### 命令与协议

**Terraform 工作流：**
```bash
cd "${SCRIPT_DIR}/terraform"
terraform init
terraform plan -var="environment=${ENVIRONMENT}" -var="aws_region=${AWS_REGION}" -out=tfplan
terraform apply tfplan
aws eks update-kubeconfig --region "${AWS_REGION}" --name "${PROJECT_NAME}-cluster"
```

**Helm 部署命令：**
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
    --namespace monitoring \
    --values monitoring/prometheus-values.yaml \
    --wait
```

**Docker ECR 操作：**
```bash
aws ecr get-login-password --region "${AWS_REGION}" | docker login --username AWS --password-stdin "${ECR_REPO}"
docker build -t "${PROJECT_NAME}:latest" .
docker tag "${PROJECT_NAME}:latest" "${ecr_repo}:latest"
docker tag "${PROJECT_NAME}:latest" "${ecr_repo}:$(git rev-parse --short HEAD)"
docker push "${ecr_repo}:latest"
docker push "${ecr_repo}:$(git rev-parse --short HEAD)"
```

## 关键代码路径与文件引用

### 脚本内部引用
| 函数 | 引用的外部文件/目录 |
|------|---------------------|
| `deploy_infrastructure` | `terraform/` 目录 |
| `deploy_kubernetes` | `k8s/*.yaml` (namespace, configmap, secrets, deployment, service, ingress, hpa) |
| `deploy_monitoring` | `monitoring/prometheus-values.yaml`, `monitoring/grafana-dashboard.json`, `logging/fluentd-config.yml` |
| `build_and_push_images` | `Dockerfile` (项目根目录) |
| `setup_cicd` | `.github/workflows/ci.yml`, `.github/workflows/cd.yml`, `.gitlab-ci.yml` |

### 相关文件清单
```
/home/sansha/Github/RuView/
├── deploy.sh                    # 本脚本
├── terraform/                   # Terraform 基础设施代码（被引用但未在仓库中）
├── k8s/                         # Kubernetes manifests（被引用但未在仓库中）
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secrets.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── hpa.yaml
├── monitoring/                  # 监控配置
│   ├── prometheus-values.yaml   # Prometheus Helm values（被引用）
│   ├── grafana-dashboard.json   # Grafana dashboard 定义
│   └── prometheus-config.yml    # Prometheus 配置
├── logging/                     # 日志配置
│   └── fluentd-config.yml       # Fluentd 配置
└── Dockerfile                   # 应用镜像构建定义（被引用）
```

## 依赖与外部交互

### 外部工具依赖
| 工具 | 用途 | 验证命令 |
|------|------|----------|
| AWS CLI | 云资源管理 | `aws sts get-caller-identity` |
| kubectl | K8s 集群操作 | `command -v kubectl` |
| Helm | K8s 包管理 | `command -v helm` |
| Terraform | 基础设施即代码 | `command -v terraform` |
| Docker | 容器构建 | `docker info` |

### 外部服务依赖
| 服务 | 用途 | 交互方式 |
|------|------|----------|
| AWS EKS | Kubernetes 集群 | `aws eks update-kubeconfig` |
| AWS ECR | 容器镜像仓库 | `docker login` + `docker push` |
| Prometheus Community Helm Repo | 监控栈 | `helm repo add` |
| Grafana Helm Repo | 可视化 | `helm repo add` |

### 环境变量依赖
```bash
ENVIRONMENT          # 部署环境（production/staging/dev）
AWS_REGION           # AWS 区域（默认 us-west-2）
KUBECONFIG_PATH      # kubeconfig 路径
```

## 风险、边界与改进建议

### 已知风险

1. **缺失的依赖文件**
   - `terraform/` 目录不存在于仓库中，会导致 `deploy_infrastructure` 失败
   - `k8s/*.yaml` 文件不存在，会导致 `deploy_kubernetes` 失败
   - `monitoring/prometheus-values.yaml` 被引用但未找到

2. **硬编码配置**
   - 项目名称硬编码为 "wifi-densepose"
   - AWS 区域默认 us-west-2，可能不适合所有用户
   - Ingress 主机名硬编码，缺乏灵活性

3. **权限要求**
   - 需要 AWS 管理员权限创建 EKS 集群
   - 需要 Docker daemon 访问权限
   - 需要 kubectl 配置权限

4. **错误处理局限**
   - `set -euo pipefail` 会在错误时立即退出，但某些命令失败时缺乏详细诊断信息
   - Terraform 失败时不会自动清理已创建的部分资源

### 边界条件

1. **网络要求**
   - 需要访问 AWS API（public internet）
   - 需要访问 Helm 仓库
   - 需要 Docker Hub 或 ECR 访问权限

2. **资源限制**
   - EKS 集群创建需要 VPC、子网、IAM 角色等前置资源
   - 镜像构建需要足够的本地磁盘空间

3. **时序依赖**
   - 必须等待基础设施创建完成才能部署 K8s 资源
   - 必须等待镜像推送完成才能更新 Deployment

### 改进建议

1. **文件完整性检查**
   ```bash
   # 建议在每个部署函数开头添加存在性检查
   if [ ! -d "${SCRIPT_DIR}/terraform" ]; then
       log_error "Terraform directory not found. Please create infrastructure code first."
       return 1
   fi
   ```

2. **配置外部化**
   - 使用 `deploy.conf` 或环境变量文件存储可配置项
   - 支持多环境配置（`terraform/workspace/${ENVIRONMENT}`）

3. **增强错误恢复**
   - 实现 Terraform state 备份和恢复机制
   - 添加 `--rollback` 选项支持部署回滚

4. **健康检查增强**
   - 添加更多的健康检查端点（/ready, /live）
   - 实现自动重试机制

5. **CI/CD 集成**
   - 自动生成 GitHub Actions workflow 文件
   - 支持 GitLab CI 自动配置

6. **文档补充**
   - 添加 `terraform/` 示例代码
   - 添加 `k8s/` 示例 manifests
   - 提供 AWS IAM 权限最小化策略文档
