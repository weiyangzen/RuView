# prometheus-config.yml 深度研究文档

## 1. 场景与职责

### 1.1 定位
`prometheus-config.yml` 是 WiFi-DensePose 系统的 Prometheus 主配置文件，定义了监控系统的核心行为。它是监控体系的采集与评估引擎，负责：
- 配置指标采集目标（scrape targets）
- 定义服务发现机制（Kubernetes SD）
- 加载告警与记录规则
- 配置远程存储与数据保留策略
- 连接 Alertmanager 进行告警通知

### 1.2 适用场景
| 场景 | 描述 |
|------|------|
| Kubernetes 集群监控 | 自动发现 Pod、Service、Node、Ingress |
| 应用指标采集 | 通过 annotations 自动识别可监控应用 |
| 基础设施监控 | 采集节点、容器、数据库、缓存指标 |
| 外部端点监控 | Blackbox exporter 探测外部服务 |
| 长期存储 | Remote write 到集中存储系统 |

### 1.3 架构角色
```
监控体系架构
├── Prometheus (本配置)
│   ├── Scrape Jobs (指标采集)
│   ├── Service Discovery (服务发现)
│   ├── Rule Evaluation (规则评估)
│   ├── Alertmanager Integration (告警通知)
│   └── Remote Write (远程存储)
├── Grafana (可视化)
├── Alertmanager (告警路由)
└── Exporters (指标转换)
    ├── node-exporter
    ├── postgres-exporter
    ├── redis-exporter
    └── blackbox-exporter
```

---

## 2. 功能点目的

### 2.1 全局配置 (global)

```yaml
global:
  scrape_interval: 15s      # 默认采集间隔
  evaluation_interval: 15s  # 规则评估间隔
  external_labels:
    cluster: 'wifi-densepose'
    environment: 'production'
```

| 参数 | 目的 | 影响 |
|------|------|------|
| `scrape_interval` | 控制指标采集频率 | 频率越高数据越实时，但资源消耗越大 |
| `evaluation_interval` | 控制告警规则评估频率 | 与 scrape_interval 保持一致 |
| `external_labels` | 为所有指标添加元标签 | 用于多集群/多环境区分 |

### 2.2 告警管理 (alerting)

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

**目的**：将触发的告警发送到 Alertmanager 进行路由和通知。

### 2.3 规则文件 (rule_files)

```yaml
rule_files:
  - "alerting-rules.yml"    # 告警规则
  - "recording-rules.yml"   # 记录规则（预聚合）
```

| 文件 | 目的 |
|------|------|
| `alerting-rules.yml` | 定义告警条件（已存在） |
| `recording-rules.yml` | 预聚合常用查询（缺失） |

### 2.4 采集配置 (scrape_configs)

#### 2.4.1 自监控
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

**目的**：监控 K8s API Server 健康状态。

#### 2.4.3 Kubernetes Nodes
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

**目的**：通过 K8s API 代理采集节点指标。

#### 2.4.4 WiFi-DensePose 应用（核心配置）
```yaml
- job_name: 'wifi-densepose-app'
  kubernetes_sd_configs:
    - role: pod
      namespaces:
        names:
          - wifi-densepose
          - wifi-densepose-staging
  relabel_configs:
    # 只保留带有 app=wifi-densepose 标签的 Pod
    - source_labels: [__meta_kubernetes_pod_label_app]
      action: keep
      regex: wifi-densepose
    # 只保留带有 prometheus.io/scrape=true 注解的 Pod
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
    # 使用注解指定 metrics 路径
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
      action: replace
      target_label: __metrics_path__
      regex: (.+)
    # 使用注解指定端口
    - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
      action: replace
      regex: ([^:]+)(?::\d+)?;(\d+)
      replacement: $1:$2
      target_label: __address__
    # 复制标签
    - action: labelmap
      regex: __meta_kubernetes_pod_label_(.+)
    - source_labels: [__meta_kubernetes_namespace]
      action: replace
      target_label: kubernetes_namespace
    - source_labels: [__meta_kubernetes_pod_name]
      action: replace
      target_label: kubernetes_pod_name
  scrape_interval: 10s
  metrics_path: /metrics
```

**关键设计**：
- 同时监控生产和预发环境
- 依赖 Pod annotations 进行自动发现
- 支持自定义 metrics 路径和端口
- 较短的 10s 采集间隔确保实时性

#### 2.4.5 PostgreSQL 监控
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

#### 2.4.6 Redis 监控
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

#### 2.4.7 Blackbox 监控（外部端点）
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

**目的**：探测外部可访问性，监控 SSL 证书状态。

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

| 参数 | 目的 |
|------|------|
| `max_samples_per_send` | 每批发送的最大样本数 |
| `max_shards` | 最大并发分片数 |
| `capacity` | 队列容量 |
| `write_relabel_configs` | 过滤掉 Go 运行时指标，减少传输量 |

### 2.6 存储配置 (storage)

```yaml
storage:
  tsdb:
    retention.time: 15d      # 数据保留15天
    retention.size: 50GB     # 或最多50GB
    wal-compression: true    # 启用WAL压缩
```

### 2.7 功能标志 (feature_flags)

```yaml
feature_flags:
  - promql-at-modifier      # 支持 @ 修饰符
  - remote-write-receiver   # 支持接收 remote write
```

---

## 3. 具体技术实现

### 3.1 Kubernetes 服务发现机制

```
Prometheus → Kubernetes API → 发现目标
    ↓
relabel_configs (过滤与转换)
    ↓
scrape targets
```

#### 服务发现角色 (role)

| Role | 发现对象 | 用途 |
|------|----------|------|
| `endpoints` | Service Endpoints | 监控 Service 后端 Pod |
| `node` | K8s Nodes | 监控节点指标 |
| `pod` | Pods | 监控应用 Pod |
| `service` | Services | 监控 Exporter Service |
| `ingress` | Ingresses | 监控 Ingress 端点 |

#### 元标签 (Meta Labels)

```yaml
# Pod 角色可用的元标签
__meta_kubernetes_pod_name
__meta_kubernetes_pod_namespace
__meta_kubernetes_pod_label_<labelname>
__meta_kubernetes_pod_annotation_<annotationname>
__meta_kubernetes_pod_container_name
__meta_kubernetes_pod_ready
```

### 3.2 Relabel 配置详解

#### 3.2.1 保留目标 (keep)
```yaml
- source_labels: [__meta_kubernetes_pod_label_app]
  action: keep
  regex: wifi-densepose
```
只保留带有 `app=wifi-densepose` 标签的 Pod。

#### 3.2.2 替换标签 (replace)
```yaml
- source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
  action: replace
  regex: ([^:]+)(?::\d+)?;(\d+)
  replacement: $1:$2
  target_label: __address__
```
使用注解指定的端口替换默认地址。

#### 3.2.3 标签映射 (labelmap)
```yaml
- action: labelmap
  regex: __meta_kubernetes_pod_label_(.+)
```
将所有 Pod 标签复制为指标标签。

### 3.3 应用注解约定

应用需要在 Pod 模板中添加以下注解才能被自动发现：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wifi-densepose
spec:
  template:
    metadata:
      annotations:
        prometheus.io/scrape: "true"      # 启用采集
        prometheus.io/port: "8080"        # 指标端口
        prometheus.io/path: "/metrics"    # 指标路径（可选，默认/metrics）
```

**参考实现**：logging/fluentd-config.yml (行469-472)
```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "24231"
  prometheus.io/path: "/metrics"
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置引用链

```
prometheus-config.yml
├── rule_files
│   ├── alerting-rules.yml      # 告警规则定义
│   └── recording-rules.yml     # 缺失文件
├── scrape_configs
│   ├── wifi-densepose-app      # 应用指标采集
│   ├── postgres-exporter       # 数据库监控
│   ├── redis-exporter          # 缓存监控
│   └── blackbox-http           # 外部探测
└── remote_write                # 长期存储

alerting-rules.yml              # 依赖 prometheus-config.yml 加载
grafana-dashboard.json          # 依赖 prometheus 作为数据源
deploy.sh                       # 部署 prometheus-values.yaml
```

### 4.2 部署配置

#### deploy.sh (行128-159)
```bash
deploy_monitoring() {
    # 添加 Helm 仓库
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    helm repo add grafana https://grafana.github.io/helm-charts
    helm repo update
    
    # 创建命名空间
    kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
    
    # 部署 Prometheus Stack
    helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
        --namespace monitoring \
        --values monitoring/prometheus-values.yaml \
        --wait
    
    # 部署 Grafana Dashboard
    kubectl create configmap grafana-dashboard \
        --from-file=monitoring/grafana-dashboard.json \
        --namespace monitoring \
        --dry-run=client -o yaml | kubectl apply -f -
}
```

**注意**：deploy.sh 引用了 `monitoring/prometheus-values.yaml`，但该文件在仓库中不存在。

### 4.3 应用指标暴露点

#### Python API (v1/src/api/main.py)
```python
# 行358-376: 应用指标端点
if settings.metrics_enabled:
    @app.get(f"{settings.api_prefix}/metrics")
    async def api_metrics(request: Request):
        """Get API metrics."""
        metrics = {
            "connections": await connection_manager.get_metrics(),
            "streaming": await pose_stream_handler.get_performance_metrics()
        }
        return metrics
```

**问题**：这是 JSON 格式的应用指标，不是 Prometheus 格式的 metrics。

#### Rust Sensing Server
```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs
// 未找到 Prometheus metrics 暴露代码
```

### 4.4 Fluentd 指标暴露示例

logging/fluentd-config.yml (行224-259)
```yaml
prometheus.conf: |
  # Prometheus metrics exposure
  <source>
    @type prometheus
    @id in_prometheus
    bind 0.0.0.0
    port 24231
    metrics_path /metrics
  </source>
  
  <source>
    @type prometheus_monitor
    @id in_prometheus_monitor
    interval 10
    <labels>
      hostname ${hostname}
    </labels>
  </source>
```

---

## 5. 依赖与外部交互

### 5.1 依赖组件

```
prometheus-config.yml
├── Kubernetes Cluster
│   ├── API Server (服务发现)
│   ├── ServiceAccount (权限)
│   └── RBAC (角色绑定)
├── Alertmanager (告警路由)
├── Remote Storage (长期存储)
│   └── prometheus-remote-write.monitoring.svc.cluster.local
└── Exporters
    ├── node-exporter (节点指标)
    ├── kube-state-metrics (K8s资源)
    ├── cAdvisor (容器指标)
    ├── postgres-exporter
    ├── redis-exporter
    └── blackbox-exporter
```

### 5.2 外部系统交互

| 系统 | 交互方式 | 用途 |
|------|----------|------|
| Kubernetes API | HTTPS + ServiceAccount Token | 服务发现、节点代理 |
| Alertmanager | HTTP | 告警通知 |
| Remote Storage | HTTP (remote_write) | 长期数据存储 |
| Application Pods | HTTP (/metrics) | 应用指标采集 |
| External Endpoints | HTTP (via blackbox) | 可用性探测 |

### 5.3 网络要求

```yaml
# Prometheus Pod 需要访问的网络
- 10.0.0.0/8 (Pod CIDR)           # 采集应用指标
- 172.16.0.0/12 (Service CIDR)    # 访问 K8s API、Exporters
- 0.0.0.0/0 (外部)                # Blackbox 探测外部端点
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 缺失文件
```yaml
rule_files:
  - "alerting-rules.yml"      # ✓ 存在
  - "recording-rules.yml"     # ✗ 不存在
```

**影响**：Prometheus 启动时会记录警告，但会继续运行。

#### 6.1.2 缺失 Helm Values 文件
```bash
# deploy.sh 引用
--values monitoring/prometheus-values.yaml  # ✗ 不存在
```

**影响**：Helm 部署将使用默认配置，可能与预期不符。

#### 6.1.3 应用未暴露 Prometheus 格式指标
当前应用代码暴露的是 JSON 格式的自定义指标，不是 Prometheus  exposition format。

**影响**：
- `wifi-densepose-app` job 无法采集到指标
- Dashboard 和告警规则依赖的指标不存在

#### 6.1.4 硬编码的远程存储地址
```yaml
remote_write:
  - url: "https://prometheus-remote-write.monitoring.svc.cluster.local/api/v1/write"
```

**风险**：该 Service 可能不存在，导致 remote write 失败。

### 6.2 边界条件

| 边界场景 | 当前处理 | 潜在问题 |
|----------|----------|----------|
| Pod 启动/停止 | 15s scrape_interval | 可能错过短生命周期 Pod |
| 大量 Pod | 自动发现 | 目标过多时性能下降 |
| 网络分区 | 指标采集失败 | 假阴性告警 |
| 证书过期 | insecure_skip_verify: true | 跳过验证，安全风险 |

### 6.3 改进建议

#### 6.3.1 创建缺失的 recording-rules.yml
```yaml
# monitoring/recording-rules.yml
groups:
  - name: wifi-densepose.rules
    interval: 15s
    rules:
      # 预聚合请求速率
      - record: job:wifi_densepose_http_requests_total:rate5m
        expr: sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
      
      # 预聚合错误率
      - record: job:wifi_densepose_http_errors_total:rate5m
        expr: sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m]))
      
      # 预聚合延迟分位数
      - record: job:wifi_densepose_http_request_duration_seconds:p95
        expr: histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le))
      
      # 资源使用率
      - record: pod:container_cpu_usage_seconds_total:rate5m
        expr: sum(rate(container_cpu_usage_seconds_total{container!="POD"}[5m])) by (pod, namespace)
      
      - record: pod:container_memory_working_set_bytes:avg
        expr: avg(container_memory_working_set_bytes{container!="POD"}) by (pod, namespace)
```

#### 6.3.2 创建 prometheus-values.yaml
```yaml
# monitoring/prometheus-values.yaml
prometheus:
  prometheusSpec:
    retention: 15d
    retentionSize: 50GB
    walCompression: true
    
    # 资源限制
    resources:
      requests:
        memory: 2Gi
        cpu: 500m
      limits:
        memory: 4Gi
        cpu: 1000m
    
    # 持久化存储
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp2
          resources:
            requests:
              storage: 50Gi
    
    # 加载自定义规则
    ruleFiles:
      - /etc/prometheus/rules/*.yml
    
    # 附加 scrape 配置
    additionalScrapeConfigs:
      - job_name: 'wifi-densepose-app-custom'
        kubernetes_sd_configs:
          - role: pod
            namespaces:
              names: [wifi-densepose]
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            action: keep
            regex: true

alertmanager:
  enabled: true
  config:
    global:
      smtp_smarthost: 'smtp.example.com:587'
      smtp_from: 'alerts@wifi-densepose.com'
    
    route:
      receiver: 'default'
      group_by: ['alertname', 'severity']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      
      routes:
        - match:
            severity: critical
          receiver: 'pagerduty'
          continue: true
        - match:
            team: security
          receiver: 'security-team'
    
    receivers:
      - name: 'default'
        slack_configs:
          - api_url: '${SLACK_WEBHOOK_URL}'
            channel: '#alerts'
      - name: 'pagerduty'
        pagerduty_configs:
          - service_key: '${PAGERDUTY_KEY}'
      - name: 'security-team'
        email_configs:
          - to: 'security@wifi-densepose.com'

grafana:
  enabled: true
  adminPassword: '${GRAFANA_ADMIN_PASSWORD}'
  dashboards:
    default:
      wifi-densepose:
        url: /etc/grafana/dashboards/grafana-dashboard.json
```

#### 6.3.3 应用添加 Prometheus 指标暴露

在 v1/src/api/main.py 中添加：

```python
from prometheus_client import Counter, Histogram, Gauge, generate_latest
from starlette.middleware.base import BaseHTTPMiddleware
import time

# 定义指标
http_requests_total = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'status_code', 'path']
)

http_request_duration_seconds = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration in seconds',
    ['method', 'status_code', 'path'],
    buckets=[.005, .01, .025, .05, .075, .1, .25, .5, .75, 1.0, 2.5, 5.0, 7.5, 10.0]
)

active_connections = Gauge(
    'wifi_densepose_active_connections',
    'Number of active WebSocket connections'
)

data_processed_total = Counter(
    'wifi_densepose_data_processed_total',
    'Total number of data items processed',
    ['status']
)

model_inference_duration_seconds = Histogram(
    'wifi_densepose_model_inference_duration_seconds',
    'Model inference duration in seconds',
    buckets=[.001, .005, .01, .025, .05, .1, .25, .5, 1.0]
)

# Prometheus 中间件
class PrometheusMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        start_time = time.time()
        response = await call_next(request)
        duration = time.time() - start_time
        
        http_requests_total.labels(
            method=request.method,
            status_code=response.status_code,
            path=request.url.path
        ).inc()
        
        http_request_duration_seconds.labels(
            method=request.method,
            status_code=response.status_code,
            path=request.url.path
        ).observe(duration)
        
        return response

# 添加 /metrics 端点
@app.get("/metrics", include_in_schema=False)
async def metrics():
    from fastapi.responses import PlainTextResponse
    return PlainTextResponse(generate_latest())

# 在应用启动时添加中间件
app.add_middleware(PrometheusMiddleware)
```

#### 6.3.4 优化 scrape 配置

```yaml
# 添加 scrape timeout 和重试
- job_name: 'wifi-densepose-app'
  scrape_interval: 10s
  scrape_timeout: 5s          # 添加超时
  kubernetes_sd_configs:
    - role: pod
  relabel_configs:
    # 现有配置...
    # 添加健康检查失败的处理
    - source_labels: [__meta_kubernetes_pod_ready]
      action: keep
      regex: true             # 只采集 Ready 的 Pod
```

#### 6.3.5 添加服务监控健康检查

```yaml
# 添加 Prometheus 自身健康检查
- job_name: 'prometheus-health'
  static_configs:
    - targets: ['localhost:9090']
  metrics_path: /-/healthy
  scrape_interval: 30s
```

### 6.4 验证清单

- [ ] 创建 recording-rules.yml 文件
- [ ] 创建 prometheus-values.yaml 文件
- [ ] 在应用中集成 prometheus_client 库
- [ ] 验证所有 scrape targets 状态为 UP
- [ ] 测试告警规则触发
- [ ] 验证 remote_write 数据到达
- [ ] 配置 Alertmanager 通知渠道
- [ ] 设置持久化存储
- [ ] 配置备份策略
