# deploy.sh 深度研究文档

## 文件信息
- **路径**: `/home/sansha/Github/RuView/deploy.sh`
- **大小**: 9,716 bytes
- **类型**: Bash 部署脚本
- **用途**: WiFi-DensePose 云原生基础设施部署编排

---

## 一、场景与职责

### 1.1 核心定位
`deploy.sh` 是 WiFi-DensePose 项目的**生产级云部署编排脚本**，负责将完整的 WiFi 人体姿态估计系统部署到 AWS 云基础设施。它是连接本地开发与云端生产的桥梁，实现了从代码到运行的全自动化部署流程。

### 1.2 部署目标场景
| 场景 | 说明 |
|------|------|
| **AWS EKS 集群部署** | 使用 Terraform 创建和管理 Kubernetes 集群 |
| **容器化应用部署** | 构建 Docker 镜像并推送到 AWS ECR |
| **监控栈部署** | 通过 Helm 部署 Prometheus + Grafana |
| **CI/CD 集成** | 检测并配置 GitHub Actions 工作流 |
| **健康检查** | 验证部署状态和服务可用性 |

### 1.3 执行模式
脚本支持**模块化部署**，可通过参数指定部署范围：
```bash
./deploy.sh infrastructure  # 仅部署基础设施
./deploy.sh kubernetes      # 仅部署 K8s 资源
./deploy.sh monitoring      # 仅部署监控栈
./deploy.sh images          # 仅构建推送镜像
./deploy.sh health          # 仅运行健康检查
./deploy.sh cicd            # 仅配置 CI/CD
./deploy.sh all             # 全量部署（默认）
```

---

## 二、功能点目的

### 2.1 功能模块分解

#### 2.1.1 前置检查 (`check_prerequisites`)
**目的**: 确保执行环境具备所有必要的工具和权限

**检查项**:
- 必需 CLI 工具: `aws`, `kubectl`, `helm`, `terraform`, `docker`
- AWS 凭证有效性: `aws sts get-caller-identity`
- Docker 守护进程运行状态

**失败处理**: 发现缺失工具时立即退出并提示安装命令

#### 2.1.2 基础设施部署 (`deploy_infrastructure`)
**目的**: 使用 Terraform 创建 AWS 云资源

**执行流程**:
1. `terraform init` - 初始化工作目录
2. `terraform plan` - 生成执行计划（输出到 `tfplan`）
3. `terraform apply` - 应用计划创建资源
4. `aws eks update-kubeconfig` - 更新本地 kubeconfig

**关键配置变量**:
- `ENVIRONMENT` (默认: production)
- `AWS_REGION` (默认: us-west-2)
- `PROJECT_NAME` (固定: wifi-densepose)

#### 2.1.3 Kubernetes 资源部署 (`deploy_kubernetes`)
**目的**: 在 EKS 集群上部署应用工作负载

**部署清单**:
| 资源类型 | 文件路径 | 用途 |
|---------|---------|------|
| Namespace | `k8s/namespace.yaml` | 创建 `wifi-densepose` 命名空间 |
| ConfigMap | `k8s/configmap.yaml` | 应用配置 |
| Secret | `k8s/secrets.yaml` | 敏感数据（如数据库密码）|
| Deployment | `k8s/deployment.yaml` | 应用 Pod 定义 |
| Service | `k8s/service.yaml` | 服务暴露 |
| Ingress | `k8s/ingress.yaml` | 外部流量入口 |
| HPA | `k8s/hpa.yaml` | 水平自动扩缩容 |

**等待策略**: `kubectl wait --for=condition=available --timeout=300s`

#### 2.1.4 监控栈部署 (`deploy_monitoring`)
**目的**: 部署可观测性基础设施

**组件**:
- **Prometheus**: 通过 Helm 安装 `kube-prometheus-stack`
- **Grafana**: 导入自定义仪表板 `monitoring/grafana-dashboard.json`
- **Fluentd**: 日志收集代理

**Helm 仓库**:
- `prometheus-community`
- `grafana`

#### 2.1.5 镜像构建与推送 (`build_and_push_images`)
**目的**: 构建应用容器镜像并推送到 AWS ECR

**流程**:
1. ECR 登录: `aws ecr get-login-password`
2. 构建镜像: `docker build -t wifi-densepose:latest`
3. 双标签推送:
   - `latest` - 最新版本
   - `$(git rev-parse --short HEAD)` - Git commit SHA

**ECR 仓库格式**: `{ACCOUNT_ID}.dkr.ecr.{REGION}.amazonaws.com/wifi-densepose`

#### 2.1.6 健康检查 (`run_health_checks`)
**目的**: 验证部署成功和服务可用性

**检查项**:
- Pod 状态: `kubectl get pods`
- Service Endpoints: `kubectl get endpoints`
- Ingress 状态: `kubectl get ingress`
- HTTP 健康端点: `curl http://{INGRESS_URL}/health`

#### 2.1.7 CI/CD 配置 (`setup_cicd`)
**目的**: 检测并指导 CI/CD 配置

**检测内容**:
- GitHub 仓库检测: `git remote get-url origin | grep github.com`
- 必需 Secrets 提示: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `KUBE_CONFIG_DATA`, `ECR_REPOSITORY`
- 工作流文件检测: `.github/workflows/ci.yml`, `.github/workflows/cd.yml`

---

## 三、具体技术实现

### 3.1 脚本结构

```bash
#!/bin/bash
set -euo pipefail  # 严格模式：遇错退出、未定义变量报错、管道错误检测

# 配置区
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_NAME="wifi-densepose"
ENVIRONMENT="${ENVIRONMENT:-production}"  # 环境变量覆盖默认值
AWS_REGION="${AWS_REGION:-us-west-2}"
KUBECONFIG_PATH="${KUBECONFIG_PATH:-~/.kube/config}"

# 日志函数（颜色输出）
log_info() { echo -e "${BLUE}[INFO]${NC} $1"; }
log_success() { echo -e "${GREEN}[SUCCESS]${NC} $1"; }
log_warning() { echo -e "${YELLOW}[WARNING]${NC} $1"; }
log_error() { echo -e "${RED}[ERROR]${NC} $1"; }
```

### 3.2 关键命令与协议

#### Terraform 工作流
```bash
cd "${SCRIPT_DIR}/terraform"
terraform init
terraform plan -var="environment=${ENVIRONMENT}" -var="aws_region=${AWS_REGION}" -out=tfplan
terraform apply tfplan
aws eks update-kubeconfig --region "${AWS_REGION}" --name "${PROJECT_NAME}-cluster"
```

#### Helm 监控部署
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
    --namespace monitoring \
    --values monitoring/prometheus-values.yaml \
    --wait
```

#### ECR 镜像推送
```bash
aws ecr get-login-password --region "${AWS_REGION}" | \
    docker login --username AWS --password-stdin "${ECR_REPO}"

docker build -t "${PROJECT_NAME}:latest" .
docker tag "${PROJECT_NAME}:latest" "${ecr_repo}:latest"
docker tag "${PROJECT_NAME}:latest" "${ecr_repo}:$(git rev-parse --short HEAD)"
docker push "${ecr_repo}:latest"
docker push "${ecr_repo}:$(git rev-parse --short HEAD)"
```

### 3.3 错误处理机制

| 机制 | 实现 |
|------|------|
| 严格模式 | `set -euo pipefail` |
| 清理陷阱 | `trap cleanup EXIT` |
| 错误日志 | 彩色分级日志输出 |
| 前置检查 | 工具、凭证、服务状态验证 |

---

## 四、关键代码路径与文件引用

### 4.1 外部依赖文件

| 文件路径 | 用途 | 是否必需 |
|---------|------|---------|
| `terraform/` | Terraform 配置目录 | 是（infrastructure 模式）|
| `k8s/namespace.yaml` | K8s 命名空间定义 | 是 |
| `k8s/configmap.yaml` | K8s 配置映射 | 是 |
| `k8s/secrets.yaml` | K8s 密钥 | 是 |
| `k8s/deployment.yaml` | K8s 部署定义 | 是 |
| `k8s/service.yaml` | K8s 服务定义 | 是 |
| `k8s/ingress.yaml` | K8s 入口定义 | 是 |
| `k8s/hpa.yaml` | K8s 自动扩缩容 | 是 |
| `monitoring/prometheus-values.yaml` | Prometheus 配置 | 是（monitoring 模式）|
| `monitoring/grafana-dashboard.json` | Grafana 仪表板 | 是（monitoring 模式）|
| `logging/fluentd-config.yml` | Fluentd 配置 | 是（monitoring 模式）|
| `Dockerfile` | 容器构建定义 | 是（images 模式）|

### 4.2 调用关系图

```
deploy.sh
├── check_prerequisites()
│   ├── aws (CLI)
│   ├── kubectl (CLI)
│   ├── helm (CLI)
│   ├── terraform (CLI)
│   └── docker (CLI)
├── deploy_infrastructure()
│   └── terraform/
├── deploy_kubernetes()
│   └── k8s/*.yaml
├── deploy_monitoring()
│   ├── helm -> prometheus-community/kube-prometheus-stack
│   ├── monitoring/grafana-dashboard.json
│   └── logging/fluentd-config.yml
├── build_and_push_images()
│   ├── Dockerfile
│   └── AWS ECR
├── run_health_checks()
│   └── kubectl -> Ingress/Service/Pod
└── setup_cicd()
    └── .github/workflows/
```

---

## 五、依赖与外部交互

### 5.1 外部系统依赖

| 系统 | 用途 | 认证方式 |
|------|------|---------|
| **AWS** | EKS、ECR、IAM | 环境变量 / `~/.aws/credentials` |
| **Docker Hub** | 基础镜像拉取 | 匿名或配置凭证 |
| **Helm Charts** | Prometheus/Grafana | HTTPS 公网访问 |
| **GitHub** | CI/CD 配置检测 | 本地 Git 配置 |

### 5.2 环境变量

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `ENVIRONMENT` | `production` | 部署环境标识 |
| `AWS_REGION` | `us-west-2` | AWS 区域 |
| `KUBECONFIG_PATH` | `~/.kube/config` | kubeconfig 路径 |

### 5.3 端口暴露

| 服务 | 端口 | 协议 |
|------|------|------|
| HTTP API | 80/443 | TCP |
| Grafana | 3000 | TCP |
| Prometheus | 9090 | TCP |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 高风险
| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| AWS 凭证泄露 | 云资源被恶意操作 | 使用 IAM Role / STS 临时凭证 |
| Terraform 状态冲突 | 基础设施损坏 | 使用远程状态后端（S3 + DynamoDB）|
| 生产环境误操作 | 服务中断 | 增加 `ENVIRONMENT` 二次确认 |

#### 中风险
| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 镜像标签冲突 | 版本回滚困难 | 强制使用 Git SHA 标签 |
| Helm Chart 版本漂移 | 配置不一致 | 锁定 Chart 版本号 |
| 健康检查假阳性 | 故障未及时发现 | 增加多维度探针 |

### 6.2 边界限制

1. **云平台锁定**: 当前仅支持 AWS，未抽象多云接口
2. **K8s 发行版锁定**: 针对 EKS 优化，其他发行版可能需要调整
3. **单区域部署**: 未实现多区域灾备
4. **无状态优先**: 有状态服务（数据库）需要额外配置

### 6.3 改进建议

#### 短期（1-2 周）
1. **增加 dry-run 模式**: `terraform plan` 仅预览不执行
2. **增加回滚功能**: 保存部署历史，支持快速回滚
3. **Secrets 管理**: 集成 AWS Secrets Manager 或 Vault

#### 中期（1-2 月）
1. **多云抽象**: 提取云厂商无关的接口层
2. **GitOps 集成**: 支持 ArgoCD / Flux 声明式部署
3. **蓝绿部署**: 实现零停机发布

#### 长期（3-6 月）
1. **IaC 模块化**: 将 Terraform 拆分为可复用模块
2. **成本优化**: 集成 Spot 实例、自动扩缩容策略
3. **安全加固**: 实现 Pod Security Standards、Network Policies

### 6.4 代码质量建议

```bash
# 当前: 缺少输入验证
# 建议: 增加参数校验
validate_environment() {
    local env="$1"
    case "$env" in
        development|staging|production) return 0 ;;
        *) log_error "Invalid environment: $env"; exit 1 ;;
    esac
}

# 当前: 硬编码超时
# 建议: 可配置化
KUBECTL_WAIT_TIMEOUT="${KUBECTL_WAIT_TIMEOUT:-300s}"

# 当前: 单点失败即退出
# 建议: 增加重试机制
retry_command() {
    local max_attempts="$1"
    local cmd="${@:2}"
    # 实现带退避的重试逻辑
}
```

---

## 七、相关文档链接

- [AWS EKS 文档](https://docs.aws.amazon.com/eks/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/)
- [Helm 官方文档](https://helm.sh/docs/)
- [Kubernetes 部署最佳实践](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/)
