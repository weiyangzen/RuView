# prometheus-config.yml 深度研究文档

## 文件信息
- **路径**: `/home/sansha/Github/RuView/monitoring/prometheus-config.yml`
- **大小**: 9,981 bytes
- **格式**: YAML (Prometheus Configuration)

---

## 1. 场景与职责

### 1.1 核心定位
`prometheus-config.yml` 是 WiFi-DensePose 系统的 Prometheus 主配置文件，定义了完整的监控采集体系。该配置支持 Kubernetes 服务发现、多目标采集、告警集成和远程存储，是系统可观测性的核心基础设施。

### 1.2 应用场景
- **Kubernetes 集群监控**: 自动发现 Pod、Service、Node 等目标
- **应用性能监控**: 采集 WiFi-DensePose 应用的自定义指标
- **基础设施监控**: 采集节点、容器、数据库、缓存等指标
- **告警集成**: 与 Alertmanager 联动实现告警通知
- **长期存储**: 通过 Remote Write 将数据写入外部存储

### 1.3 架构概览
```
┌─────────────────────────────────────────────────────────────────────┐
│                    Prometheus Configuration                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐    ┌─────────────────────────────────────────┐   │
│  │   Global     │    │         Scrape Configuration            │   │
│  │  Settings    │    │                                         │   │
│  │ - scrape:15s │    │  ┌─────────┐ ┌─────────┐ ┌─────────┐   │   │
│  │ - eval:15s   │    │  │ K8s API │ │ K8s Node│ │   App   │   │   │
│  │ - labels     │    │  │ Server  │ │Exporter │ │  Pods   │   │   │
│  └──────────────┘    │  └─────────┘ └─────────┘ └─────────┘   │   │
│                      │                                         │   │
│  ┌──────────────┐    │  ┌─────────┐ ┌─────────┐ ┌─────────┐   │   │
│  │   Alerting   │    │  │PostgreSQL│ │  Redis  │ │  NGINX  │   │   │
│  │  Alertmanager│    │  │Exporter │ │Exporter │ │ Ingress │   │   │
│  │  :9093       │    │  └─────────┘ └─────────┘ └─────────┘   │   │
│  └──────────────┘    │                                         │   │
│                      │  ┌─────────┐ ┌─────────┐ ┌─────────┐   │   │
│  ┌──────────────┐    │  │Blackbox │ │cAdvisor │ │Kube State│   │   │
│  │  Rule Files  │    │  │Exporter│ │         │ │ Metrics │   │   │
│  │ - alerting   │    │  └─────────┘ └─────────┘ └─────────┘   │   │
│  │ - recording  │    │                                         │   │
│  └──────────────┘    └─────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────┐    ┌─────────────────────────────────────────┐   │
│  │ Remote Write │    │           Storage Configuration         │   │
│  │  Long-term   │    │                                         │   │
│  │   Storage    │    │  - Retention: 15d / 50GB                │   │
│  └──────────────┘    │  - WAL Compression: enabled             │   │
│                      └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 全局配置 (global)

```yaml
global:
  scrape_interval: 15s      # 默认采集间隔
  evaluation_interval: 15s  # 告警规则评估间隔
  external_labels:
    cluster: 'wifi-densepose'
    environment: 'production'
```

**配置说明**:
- `scrape_interval: 15s`: 默认每 15 秒采集一次指标
- `evaluation_interval: 15s`: 每 15 秒评估一次告警规则
- `external_labels`: 添加到所有时间序列的外部标签，用于多集群区分

### 2.2 告警管理 (alerting)

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

**功能**: 将触发的告警发送到 Alertmanager 进行路由和通知。

### 2.3 规则文件 (rule_files)

```yaml
rule_files:
  - "alerting-rules.yml"
  - "recording-rules.yml"
```

**功能**:
- `alerting-rules.yml`: 告警规则定义（见同目录 alerting-rules.yml 研究文档）
- `recording-rules.yml`: 预聚合规则（当前文件不存在，需创建）

### 2.4 采集配置 (scrape_configs)

配置定义了 15 个采集任务 (job)，覆盖以下目标:

#### 2.4.1 Prometheus 自身监控
```yaml
- job_name: 'prometheus'
  static_configs:
    - targets: ['localhost:9090']
  scrape_interval: 30s
```

#### 2.4.2 Kubernetes API Server
```yaml
- job_name: 'kubernetes-apiservers'
  kubernetes_sd_configs:
    - role: endpoints
      namespaces:
        names: [default]
  scheme: https
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    insecure_skip_verify: true
  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
  relabel_configs:
    - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_service_name, __meta_kubernetes_endpoint_port_name]
      action: keep
      regex: default;kubernetes;https
```

**技术要点**:
- 使用 `kubernetes_sd_configs` 自动发现 endpoints
- 通过 ServiceAccount Token 认证
- 使用 `relabel_configs` 过滤特定 endpoint

#### 2.4.3 Kubernetes 节点 (kubelet)
```yaml
- job_name: 'kubernetes-nodes'
  kubernetes_sd_configs:
    - role: node
  scheme: https
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    insecure_skip_verify: true
  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
  relabel_configs:
    - action: labelmap
      regex: __meta_kubernetes_node_label_(.+)
    - target_label: __address__
      replacement: kubernetes.default.svc:443
    - source_labels: [__meta_kubernetes_node_name]
      regex: (.+)
      target_label: __metrics_path__
      replacement: /api/v1/nodes/${1}/proxy/metrics
```

**重标记逻辑**:
1. `labelmap`: 将节点标签复制到指标标签
2. `replacement`: 将地址替换为 API Server 代理地址
3. 动态构建 metrics_path 代理到 kubelet

#### 2.4.4 Node Exporter
```yaml
- job_name: 'kubernetes-node-exporter'
  kubernetes_sd_configs:
    - role: endpoints
  relabel_configs:
    - source_labels: [__meta_kubernetes_endpoints_name]
      action: keep
      regex: node-exporter
```

#### 2.4.5 Pod 自动发现 (关键配置)
```yaml
- job_name: 'kubernetes-pods'
  kubernetes_sd_configs:
    - role: pod
  relabel_configs:
    # 只采集带 prometheus.io/scrape 注解的 Pod
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
    # 使用自定义 metrics 路径
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
      action: replace
      target_label: __metrics_path__
      regex: (.+)
    # 使用自定义端口
    - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
      action: replace
      regex: ([^:]+)(?::\d+)?;(\d+)
      replacement: $1:$2
      target_label: __address__
    # 复制 Pod 标签
    - action: labelmap
      regex: __meta_kubernetes_pod_label_(.+)
    # 添加命名空间和 Pod 名标签
    - source_labels: [__meta_kubernetes_namespace]
      action: replace
      target_label: kubernetes_namespace
    - source_labels: [__meta_kubernetes_pod_name]
      action: replace
      target_label: kubernetes_pod_name
```

**Pod 注解要求**:
```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/path: "/metrics"
  prometheus.io/port: "8000"
```

#### 2.4.6 WiFi-DensePose 应用 (核心配置)
```yaml
- job_name: 'wifi-densepose-app'
  kubernetes_sd_configs:
    - role: pod
      namespaces:
        names:
          - wifi-densepose
          - wifi-densepose-staging
  relabel_configs:
    # 只采集标签 app=wifi-densepose 的 Pod
    - source_labels: [__meta_kubernetes_pod_label_app]
      action: keep
      regex: wifi-densepose
    # 需要 prometheus.io/scrape 注解
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
    # 支持自定义路径和端口
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
      action: replace
      target_label: __metrics_path__
      regex: (.+)
    - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
      action: replace
      regex: ([^:]+)(?::\d+)?;(\d+)
      replacement: $1:$2
      target_label: __address__
    - action: labelmap
      regex: __meta_kubernetes_pod_label_(.+)
    - source_labels: [__meta_kubernetes_namespace]
      action: replace
      target_label: kubernetes_namespace
    - source_labels: [__meta_kubernetes_pod_name]
      action: replace
      target_label: kubernetes_pod_name
  scrape_interval: 10s  # 更频繁的采集
  metrics_path: /metrics
```

**关键设计**:
- 监控两个命名空间: `wifi-densepose` (生产) 和 `wifi-densepose-staging` (预发)
- 使用 `app=wifi-densepose` 标签筛选
- 采集间隔缩短到 10s，适合实时性要求高的 AI 应用

#### 2.4.7 PostgreSQL Exporter
```yaml
- job_name: 'postgres-exporter'
  kubernetes_sd_configs:
    - role: service
      namespaces:
        names: [wifi-densepose, wifi-densepose-staging]
  relabel_configs:
    - source_labels: [__meta_kubernetes_service_label_app]
      action: keep
      regex: postgres-exporter
    - source_labels: [__meta_kubernetes_service_port_name]
      action: keep
      regex: metrics
  scrape_interval: 30s
```

#### 2.4.8 Redis Exporter
```yaml
- job_name: 'redis-exporter'
  kubernetes_sd_configs:
    - role: service
      namespaces:
        names: [wifi-densepose, wifi-densepose-staging]
  relabel_configs:
    - source_labels: [__meta_kubernetes_service_label_app]
      action: keep
      regex: redis-exporter
    - source_labels: [__meta_kubernetes_service_port_name]
      action: keep
      regex: metrics
  scrape_interval: 30s
```

#### 2.4.9 NGINX Ingress Controller
```yaml
- job_name: 'nginx-ingress'
  kubernetes_sd_configs:
    - role: pod
      namespaces:
        names: [ingress-nginx]
  relabel_configs:
    - source_labels: [__meta_kubernetes_pod_label_app_kubernetes_io_name]
      action: keep
      regex: ingress-nginx
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
      action: replace
      target_label: __address__
      regex: (.+)
      replacement: $1:10254  # NGINX metrics port
  scrape_interval: 30s
```

#### 2.4.10 Blackbox Exporter (外部端点监控)
```yaml
- job_name: 'blackbox-http'
  metrics_path: /probe
  params:
    module: [http_2xx]
  static_configs:
    - targets:
      - https://wifi-densepose.com
      - https://staging.wifi-densepose.com
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox-exporter:9115
  scrape_interval: 60s
```

**功能**: 探测外部 HTTPS 端点的可用性和响应时间。

#### 2.4.11 cAdvisor (容器指标)
```yaml
- job_name: 'kubernetes-cadvisor'
  kubernetes_sd_configs:
    - role: node
  scheme: https
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    insecure_skip_verify: true
  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
  relabel_configs:
    - action: labelmap
      regex: __meta_kubernetes_node_label_(.+)
    - target_label: __address__
      replacement: kubernetes.default.svc:443
    - source_labels: [__meta_kubernetes_node_name]
      regex: (.+)
      target_label: __metrics_path__
      replacement: /api/v1/nodes/${1}/proxy/metrics/cadvisor
  scrape_interval: 30s
```

**指标类型**: 容器资源使用、网络、文件系统指标。

#### 2.4.12 Kube State Metrics
```yaml
- job_name: 'kube-state-metrics'
  kubernetes_sd_configs:
    - role: service
      namespaces:
        names: [kube-system]
  relabel_configs:
    - source_labels: [__meta_kubernetes_service_label_app_kubernetes_io_name]
      action: keep
      regex: kube-state-metrics
  scrape_interval: 30s
```

**指标类型**: Deployment、Pod、Node 等 K8s 资源状态。

#### 2.4.13 CoreDNS
```yaml
- job_name: 'coredns'
  kubernetes_sd_configs:
    - role: pod
      namespaces:
        names: [kube-system]
  relabel_configs:
    - source_labels: [__meta_kubernetes_pod_label_k8s_app]
      action: keep
      regex: kube-dns
    - source_labels: [__meta_kubernetes_pod_container_port_name]
      action: keep
      regex: metrics
  scrape_interval: 30s
```

### 2.5 远程写入 (remote_write)

```yaml
remote_write:
  - url: "https://prometheus-remote-write.monitoring.svc.cluster.local/api/v1/write"
    queue_config:
      max_samples_per_send: 1000
      max_shards: 200
      capacity: 2500
    write_relabel_configs:
      - source_labels: [__name__]
        regex: 'go_.*'
        action: drop
```

**功能**:
- 将采集的指标写入远程长期存储（如 Thanos、Cortex、VictoriaMetrics）
- `queue_config`: 配置发送队列，避免阻塞本地采集
- `write_relabel_configs`: 过滤掉 Go 运行时指标，减少存储成本

### 2.6 存储配置 (storage)

```yaml
storage:
  tsdb:
    retention.time: 15d      # 保留 15 天数据
    retention.size: 50GB     # 或最多 50GB
    wal-compression: true    # 启用 WAL 压缩
```

**配置说明**:
- 本地存储作为缓存，长期数据通过 remote_write 存储
- WAL 压缩减少磁盘使用

### 2.7 功能标志 (feature_flags)

```yaml
feature_flags:
  - promql-at-modifier      # 启用 @ 修饰符
  - remote-write-receiver   # 启用 remote write 接收端点
```

---

## 3. 具体技术实现

### 3.1 服务发现机制

Prometheus 支持多种服务发现方式:

| 类型 | 配置 | 用途 |
|-----|------|------|
| `static_configs` | 静态 IP/端口列表 | 外部端点、Prometheus 自身 |
| `kubernetes_sd_configs` | K8s API | Pod、Service、Node、Endpoint、Ingress |
| `file_sd_configs` | 文件 | 动态目标列表 |
| `consul_sd_configs` | Consul | 服务注册中心 |

**Kubernetes SD 角色**:
- `node`: 发现所有节点
- `pod`: 发现所有 Pod
- `service`: 发现所有 Service
- `endpoints`: 发现所有 Endpoints
- `ingress`: 发现所有 Ingress

### 3.2 重标记 (Relabeling)

重标记是在采集前修改目标元数据的机制:

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│   Target    │───→│   Relabel    │───→│   Scrape    │
│  Discovery  │    │   Configs    │    │   Target    │
└─────────────┘    └──────────────┘    └─────────────┘
                          │
                    ┌─────┴─────┐
                    ▼           ▼
              ┌────────┐   ┌────────┐
              │  keep  │   │  drop  │
              │replace │   │ labelmap│
              └────────┘   └────────┘
```

**常用操作**:
- `keep`: 保留匹配的目标
- `drop`: 丢弃匹配的目标
- `replace`: 替换标签值
- `labelmap`: 批量复制标签

**元数据标签**:
- `__meta_kubernetes_pod_*`: Pod 元数据
- `__meta_kubernetes_service_*`: Service 元数据
- `__meta_kubernetes_node_*`: Node 元数据
- `__address__`: 采集地址
- `__metrics_path__`: 指标路径

### 3.3 采集流程

```
1. Service Discovery (每 5 分钟)
   └── 从 Kubernetes API 获取目标列表

2. Relabeling (每次采集前)
   └── 应用 relabel_configs 过滤和修改目标

3. Scraping (按 scrape_interval)
   └── HTTP GET 请求 /metrics 端点
   └── 解析 Prometheus 文本格式

4. Storage
   └── 写入本地 TSDB
   └── 异步发送到 remote_write

5. Rule Evaluation (按 evaluation_interval)
   └── 评估 recording rules
   └── 评估 alerting rules
   └── 发送触发的告警到 Alertmanager
```

---

## 4. 关键代码路径与文件引用

### 4.1 应用指标端点实现

**文件**: `v1/src/api/main.py` (第 358-376 行)
```python
if settings.metrics_enabled:
    @app.get(f"{settings.api_prefix}/metrics")
    async def api_metrics(request: Request):
        """Get API metrics."""
        try:
            pose_stream_handler = getattr(request.app.state, 'pose_stream_handler', None)
            metrics = {
                "connections": await connection_manager.get_metrics(),
                "streaming": await pose_stream_handler.get_performance_metrics() if pose_stream_handler else {}
            }
            return metrics
        except Exception as e:
            logger.error(f"Error getting metrics: {e}")
            return {"error": str(e)}
```

**注意**: 当前实现返回 JSON 格式，Prometheus 需要 `/metrics` 返回 Prometheus 文本格式。

**文件**: `v1/src/services/metrics.py` (第 75-431 行)
- 实现了 `MetricsService` 类
- 收集系统指标（CPU、内存、磁盘、网络）
- 收集应用指标（请求数、连接数、推理次数）
- 但缺少 Prometheus 格式的指标暴露端点

### 4.2 配置引用链

```
prometheus-config.yml
    ├── rule_files
    │   ├── alerting-rules.yml (告警规则)
    │   └── recording-rules.yml (预聚合规则 - 可选)
    │
    ├── alerting
    │   └── alertmanager:9093 (告警管理器)
    │
    ├── scrape_configs
    │   ├── wifi-densepose-app (应用指标)
    │   ├── postgres-exporter (数据库指标)
    │   ├── redis-exporter (缓存指标)
    │   └── ... (其他基础设施)
    │
    └── remote_write
        └── 长期存储 (Thanos/Cortex)
```

### 4.3 相关文件清单

| 文件路径 | 作用 | 关联方式 |
|---------|------|---------|
| `monitoring/alerting-rules.yml` | 告警规则 | `rule_files` 引用 |
| `monitoring/grafana-dashboard.json` | 可视化 | 使用相同 job 名称 |
| `v1/src/services/metrics.py` | 应用指标 | 指标来源 |
| `v1/src/tasks/monitoring.py` | 监控任务 | 指标来源 |
| `docker/docker-compose.yml` | 容器编排 | 可能部署 Prometheus |

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 系统 | 用途 | 配置位置 |
|-----|------|---------|
| Kubernetes API | 服务发现 | `kubernetes_sd_configs` |
| Alertmanager | 告警路由 | `alerting` 第 12-16 行 |
| Remote Storage | 长期存储 | `remote_write` 第 304-314 行 |
| Node Exporter | 节点指标 | `job_name: kubernetes-node-exporter` |
| kube-state-metrics | K8s 状态 | `job_name: kube-state-metrics` |
| postgres_exporter | 数据库指标 | `job_name: postgres-exporter` |
| redis_exporter | 缓存指标 | `job_name: redis-exporter` |
| blackbox_exporter | 外部探测 | `job_name: blackbox-http` |

### 5.2 RBAC 要求

Prometheus 需要以下 Kubernetes RBAC 权限:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
- apiGroups: [""]
  resources:
  - nodes
  - nodes/proxy
  - services
  - endpoints
  - pods
  verbs: ["get", "list", "watch"]
- apiGroups: ["extensions", "networking.k8s.io"]
  resources:
  - ingresses
  verbs: ["get", "list", "watch"]
```

### 5.3 网络要求

| 目标 | 端口 | 协议 | 用途 |
|-----|------|------|------|
| Kubernetes API | 443 | HTTPS | 服务发现、kubelet 代理 |
| App Pods | 8000/自定义 | HTTP | 应用指标采集 |
| Node Exporter | 9100 | HTTP | 节点指标 |
| postgres_exporter | 9187 | HTTP | 数据库指标 |
| redis_exporter | 9121 | HTTP | 缓存指标 |
| Alertmanager | 9093 | HTTP | 告警发送 |
| Remote Storage | 443 | HTTPS | 数据写入 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

**1. 应用指标端点格式不兼容 (HIGH)**
- 当前 `/metrics` 返回 JSON 格式
- Prometheus 需要 Prometheus 文本格式
- **解决**: 使用 `prometheus-client` Python 库暴露标准格式

**2. recording-rules.yml 不存在 (MEDIUM)**
- 配置中引用了该文件，但目录中不存在
- Prometheus 启动时会报错但继续运行
- **解决**: 创建空文件或删除引用

**3. Remote Write 端点可能不存在 (MEDIUM)**
```yaml
url: "https://prometheus-remote-write.monitoring.svc.cluster.local/api/v1/write"
```
- 该 Service 可能不存在
- **解决**: 确认长期存储方案或注释掉 remote_write

**4. 硬编码命名空间 (LOW)**
- `wifi-densepose` 和 `wifi-densepose-staging` 硬编码
- **建议**: 使用变量或正则匹配 `wifi-densepose.*`

**5. 缺少指标过滤 (MEDIUM)**
- 采集所有指标，包括大量 Go 运行时指标
- **建议**: 添加更多 `metric_relabel_configs` 过滤无用指标

### 6.2 边界条件

**1. 服务发现延迟**
- Pod 创建后需要 5 分钟（默认）才能被发现
- **建议**: 减小 `refresh_interval` 或使用 Watch 模式

**2. 采集超时**
- 默认 10 秒超时可能不足
- **建议**: 为慢速端点添加 `scrape_timeout` 配置

**3. 标签基数爆炸**
- `labelmap` 会复制所有 Pod 标签
- 如果 Pod 标签过多，可能导致高基数问题
- **建议**: 使用 `action: labeldrop` 过滤无用标签

### 6.3 改进建议

**1. 添加应用指标端点 (Prometheus 格式)**
```python
# v1/src/api/main.py
from prometheus_client import Counter, Histogram, generate_latest

REQUEST_COUNT = Counter('http_requests_total', 'Total requests', ['method', 'status'])
REQUEST_DURATION = Histogram('http_request_duration_seconds', 'Request duration')

@app.get("/metrics")
async def metrics():
    return Response(generate_latest(), media_type="text/plain")
```

**2. 创建 recording-rules.yml**
```yaml
groups:
  - name: wifi-densepose.rules
    rules:
      - record: job:http_requests_total:rate5m
        expr: sum(rate(http_requests_total[5m])) by (job)
      
      - record: job:http_request_duration_seconds:p95
        expr: histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (job, le))
```

**3. 添加指标过滤**
```yaml
metric_relabel_configs:
  # 丢弃高基数指标
  - source_labels: [__name__]
    regex: 'go_memstats_.*'
    action: drop
  # 只保留特定标签
  - regex: '^(container|pod|namespace)$'
    action: labelkeep
```

**4. 优化 scrape 配置**
```yaml
- job_name: 'wifi-densepose-app'
  scrape_interval: 10s
  scrape_timeout: 5s        # 添加超时
  sample_limit: 10000       # 限制样本数
  series_limit: 1000        # 限制时间序列数
```

**5. 添加 TLS 证书验证**
```yaml
# 移除 insecure_skip_verify: true
# 使用 cert_file 和 key_file 配置双向 TLS
tls_config:
  ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
  cert_file: /etc/prometheus/certs/client.crt
  key_file: /etc/prometheus/certs/client.key
```

### 6.4 实施优先级

| 优先级 | 改进项 | 工作量 | 影响 |
|-------|-------|-------|------|
| P0 | 实现 Prometheus 格式 /metrics | 0.5 天 | 高 |
| P0 | 创建 recording-rules.yml | 0.5 天 | 中 |
| P1 | 确认/配置 remote_write | 1 天 | 中 |
| P1 | 添加指标过滤 | 0.5 天 | 中 |
| P2 | 优化 scrape 配置 | 0.5 天 | 低 |
| P2 | 添加 TLS 验证 | 0.5 天 | 低 |

---

## 7. 总结

`prometheus-config.yml` 是一个功能完善的 Prometheus 配置，涵盖了 Kubernetes 环境下的完整监控体系。

**主要优点**:
- 完整的服务发现配置
- 多层级的监控覆盖（应用、基础设施、数据库、缓存）
- 支持远程长期存储
- 合理的采集间隔配置

**主要不足**:
- 应用指标端点格式不兼容
- recording-rules.yml 缺失
- 部分配置硬编码

**建议后续行动**:
1. 使用 `prometheus-client` 库实现标准 `/metrics` 端点
2. 创建 recording-rules.yml 文件
3. 确认并配置 remote_write 目标
4. 添加指标过滤减少存储成本
5. 根据实际环境调整命名空间配置
