# prometheus-config.yml 研究文档

## 文件信息
- **路径**: `monitoring/prometheus-config.yml`
- **大小**: 9,981 bytes
- **格式**: YAML (Prometheus Configuration)

---

## 一、场景与职责

### 1.1 核心职责
`prometheus-config.yml` 是 WiFi-DensePose 应用的 Prometheus 监控服务器核心配置文件，负责：

1. **指标采集**: 定义从哪些目标（targets）采集指标，以及采集频率
2. **服务发现**: 通过 Kubernetes SD 自动发现 Pod、Service、Node 等目标
3. **告警集成**: 配置 Alertmanager 地址，加载告警规则文件
4. **数据存储**: 配置本地 TSDB 存储参数（保留时间、压缩等）
5. **远程写入**: 配置长期存储（remote_write）用于历史数据分析

### 1.2 应用场景
- **生产监控**: 7x24 小时采集 WiFi-DensePose 全栈指标
- **自动扩缩容**: 通过 K8s 服务发现自动适应应用实例变化
- **故障诊断**: 提供历史指标数据用于问题回溯
- **容量规划**: 长期存储指标用于趋势分析

### 1.3 监控范围

| 层级 | 监控目标 | Job 数量 |
|------|----------|----------|
| 基础设施 | Kubernetes API、Nodes、CoreDNS、Ingress | 7 |
| 容器 | cAdvisor、Node Exporter | 2 |
| 应用 | WiFi-DensePose App、NGINX Ingress | 2 |
| 数据层 | PostgreSQL、Redis | 2 |
| 黑盒监控 | External Endpoints、Services | 2 |
| 自身 | Prometheus Server | 1 |

---

## 二、功能点目的

### 2.1 全局配置

```yaml
global:
  scrape_interval: 15s      # 默认采集间隔
  evaluation_interval: 15s  # 告警规则评估间隔
  external_labels:
    cluster: 'wifi-densepose'
    environment: 'production'
```

**配置说明**:
- **scrape_interval**: 默认 15 秒采集一次指标
- **evaluation_interval**: 每 15 秒评估一次告警规则
- **external_labels**: 附加到所有时间序列的标签，用于区分多集群/环境

### 2.2 告警管理配置

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

rule_files:
  - "alerting-rules.yml"
  - "recording-rules.yml"
```

**功能**:
- 将触发的告警发送到 Alertmanager 进行路由和通知
- 加载告警规则（alerting-rules.yml）和记录规则（recording-rules.yml）

### 2.3 采集任务（Scrape Jobs）

#### 2.3.1 Kubernetes 服务发现

| Job 名称 | SD 角色 | 用途 |
|----------|---------|------|
| `kubernetes-apiservers` | endpoints | 监控 K8s API Server |
| `kubernetes-nodes` | node | 监控 K8s 节点 |
| `kubernetes-node-exporter` | endpoints | 发现 node-exporter |
| `kubernetes-pods` | pod | 自动发现带注解的 Pod |
| `kubernetes-services` | service | 黑盒探测服务 |
| `kubernetes-cadvisor` | node | 采集容器指标 |
| `kubernetes-ingresses` | ingress | 黑盒探测 Ingress |
| `kube-state-metrics` | service | 采集 K8s 对象状态 |

#### 2.3.2 应用特定采集

| Job 名称 | 目标 | 采集路径 | 间隔 |
|----------|------|----------|------|
| `wifi-densepose-app` | Pod (wifi-densepose namespace) | /metrics | 10s |
| `postgres-exporter` | Service | /metrics | 30s |
| `redis-exporter` | Service | /metrics | 30s |
| `nginx-ingress` | Pod (ingress-nginx namespace) | :10254/metrics | 30s |
| `blackbox-http` | External URLs | /probe | 60s |

### 2.4 数据存储配置

```yaml
storage:
  tsdb:
    retention.time: 15d      # 保留 15 天
    retention.size: 50GB     # 或最多 50GB
    wal-compression: true    # 启用 WAL 压缩
```

### 2.5 远程写入配置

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
- 将指标异步发送到远程存储（如 Thanos、Cortex、VictoriaMetrics）
- 队列配置：最大 200 个分片，每批 1000 个样本
- 过滤掉 Go 运行时指标（`go_.*`）以减少数据量

---

## 三、具体技术实现

### 3.1 Kubernetes 服务发现详解

#### 3.1.1 Pod 服务发现（wifi-densepose-app）

```yaml
- job_name: 'wifi-densepose-app'
  kubernetes_sd_configs:
    - role: pod
      namespaces:
        names:
          - wifi-densepose
          - wifi-densepose-staging
  relabel_configs:
    # 只保留带 app=wifi-densepose 标签的 Pod
    - source_labels: [__meta_kubernetes_pod_label_app]
      action: keep
      regex: wifi-densepose
    
    # 只保留带 prometheus.io/scrape=true 注解的 Pod
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
    
    # 使用注解中的路径（如果有）
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
      action: replace
      target_label: __metrics_path__
      regex: (.+)
    
    # 使用注解中的端口
    - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
      action: replace
      regex: ([^:]+)(?::\d+)?;(\d+)
      replacement: $1:$2
      target_label: __address__
    
    # 复制 Pod 标签
    - action: labelmap
      regex: __meta_kubernetes_pod_label_(.+)
    
    # 添加 namespace 和 pod_name 标签
    - source_labels: [__meta_kubernetes_namespace]
      action: replace
      target_label: kubernetes_namespace
    
    - source_labels: [__meta_kubernetes_pod_name]
      action: replace
      target_label: kubernetes_pod_name
```

**Relabel 流程**:
```
1. K8s SD 发现所有 Pod → 生成初始目标列表
2. keep: app=wifi-densepose → 过滤非应用 Pod
3. keep: prometheus.io/scrape=true → 过滤未启用监控的 Pod
4. replace: 设置 metrics_path（默认 /metrics）
5. replace: 设置采集地址和端口
6. labelmap: 复制所有 Pod 标签到指标标签
7. replace: 添加标准标签（namespace, pod_name）
```

#### 3.1.2 元标签（Meta Labels）

| 元标签 | 来源 | 用途 |
|--------|------|------|
| `__meta_kubernetes_pod_name` | Pod metadata | 标识 Pod |
| `__meta_kubernetes_pod_ip` | Pod status | 采集地址 |
| `__meta_kubernetes_pod_label_*` | Pod labels | 复制到指标标签 |
| `__meta_kubernetes_pod_annotation_*` | Pod annotations | 控制采集行为 |
| `__meta_kubernetes_namespace` | Pod namespace | 标识命名空间 |
| `__address__` | 组合生成 | 最终采集地址 |

#### 3.1.3 必需的 Pod 注解

应用 Pod 需要添加以下注解才能被 Prometheus 自动发现：

```yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    prometheus.io/scrape: "true"      # 启用采集
    prometheus.io/port: "8000"        # 指标端口
    prometheus.io/path: "/metrics"    # 指标路径（可选，默认 /metrics）
  labels:
    app: wifi-densepose               # 用于筛选的标签
spec:
  containers:
    - name: app
      ports:
        - containerPort: 8000
```

### 3.2 TLS 认证配置

#### 3.2.1 Kubernetes API 访问

```yaml
- job_name: 'kubernetes-nodes'
  scheme: https
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    insecure_skip_verify: true
  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
```

**说明**:
- 使用 ServiceAccount 的 CA 证书验证 API Server
- `insecure_skip_verify: true`: 跳过证书验证（开发环境）
- 使用 ServiceAccount Token 进行认证

#### 3.2.2 Relabel 重写路径

```yaml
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

**流程**:
1. 将目标地址改为 K8s API Server
2. 使用 `/proxy/metrics` 路径通过 API Server 代理访问节点指标

### 3.3 Blackbox 监控

```yaml
- job_name: 'blackbox-http'
  metrics_path: /probe
  params:
    module: [http_2xx]  # 使用 http_2xx 模块
  static_configs:
    - targets:
      - https://wifi-densepose.com
      - https://staging.wifi-densepose.com
  relabel_configs:
    # 将目标地址作为参数
    - source_labels: [__address__]
      target_label: __param_target
    
    # 将参数复制为 instance 标签
    - source_labels: [__param_target]
      target_label: instance
    
    # 指向 blackbox-exporter
    - target_label: __address__
      replacement: blackbox-exporter:9115
```

**工作原理**:
1. Prometheus 向 `blackbox-exporter:9115/probe` 发送请求
2. 参数 `target=https://wifi-densepose.com` 指定探测目标
3. Blackbox Exporter 执行 HTTP 探测，返回指标（状态码、响应时间、SSL 证书信息等）

---

## 四、关键代码路径与文件引用

### 4.1 应用指标端点实现

**文件**: `v1/src/api/main.py` (lines 358-376)
```python
# Metrics endpoint (if enabled)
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

**问题**: 当前 `/metrics` 端点返回 JSON 格式，不符合 Prometheus 期望的文本格式。

**修复建议**:
```python
from prometheus_client import generate_latest, CONTENT_TYPE_LATEST, REGISTRY

@app.get("/metrics")
async def metrics():
    return Response(
        content=generate_latest(REGISTRY),
        media_type=CONTENT_TYPE_LATEST
    )
```

### 4.2 配置关联

**文件**: `v1/src/config/settings.py` (lines 116)
```python
metrics_enabled: bool = Field(default=True, description="Enable metrics collection")
```

### 4.3 告警规则关联

**文件**: `monitoring/alerting-rules.yml`
```yaml
groups:
  - name: wifi-densepose.application
    rules:
      - alert: ApplicationDown
        expr: up{job="wifi-densepose-app"} == 0
```

**说明**: 告警规则使用 `job="wifi-densepose-app"` 选择器，与配置文件中的 job_name 对应。

### 4.4 仪表板关联

**文件**: `monitoring/grafana-dashboard.json`
```json
{
  "targets": [
    {
      "expr": "up{job=\"wifi-densepose-app\"}",
      "datasource": "Prometheus"
    }
  ]
}
```

---

## 五、依赖与外部交互

### 5.1 架构依赖图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Prometheus Server                               │
│                    (monitoring/prometheus-config.yml)                   │
├─────────────────────────────────────────────────────────────────────────┤
│  Scrape Jobs                                                            │
│  ├── kubernetes-apiservers ──► K8s API Server                          │
│  ├── kubernetes-nodes ────────► Kubelet (/metrics)                      │
│  ├── kubernetes-pods ─────────► App Pods (port 8000/metrics)            │
│  ├── wifi-densepose-app ──────► WiFi-DensePose Application              │
│  ├── postgres-exporter ───────► PostgreSQL Metrics                      │
│  ├── redis-exporter ──────────► Redis Metrics                           │
│  ├── blackbox-http ───────────► Blackbox Exporter ──► External URLs     │
│  └── ...                                                                │
├─────────────────────────────────────────────────────────────────────────┤
│  Alerting                                                               │
│  ├── rule_files: alerting-rules.yml ──► Alertmanager:9093               │
│  └── rule_files: recording-rules.yml                                    │
├─────────────────────────────────────────────────────────────────────────┤
│  Storage                                                                │
│  ├── Local TSDB (15d, 50GB)                                             │
│  └── Remote Write ────────────────────► Long-term Storage               │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 外部依赖

| 组件 | 地址 | 用途 | 必需 |
|------|------|------|------|
| Alertmanager | `alertmanager:9093` | 告警路由和通知 | 可选 |
| Blackbox Exporter | `blackbox-exporter:9115` | 外部端点探测 | 可选 |
| Postgres Exporter | K8s Service 发现 | PostgreSQL 指标 | 可选 |
| Redis Exporter | K8s Service 发现 | Redis 指标 | 可选 |
| Remote Write | `prometheus-remote-write.monitoring.svc` | 长期存储 | 可选 |

### 5.3 RBAC 要求

Prometheus 需要以下 K8s RBAC 权限进行服务发现：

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
  - apiGroups:
      - extensions
      - networking.k8s.io
    resources:
      - ingresses
    verbs: ["get", "list", "watch"]
```

---

## 六、风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 指标格式不兼容风险
| 问题 | 影响 |
|------|------|
| 应用 `/metrics` 返回 JSON 而非 Prometheus 文本格式 | Prometheus 无法解析，应用指标采集失败 |

**验证**:
```bash
# 当前响应（JSON）
curl http://localhost:8000/api/v1/metrics
{"connections": {...}, "streaming": {...}}

# 期望响应（Prometheus 格式）
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",status="200"} 1024
```

#### 6.1.2 证书验证风险
```yaml
tls_config:
  insecure_skip_verify: true
```
- 跳过 TLS 证书验证存在中间人攻击风险
- 建议在生产环境使用有效证书并移除此配置

#### 6.1.3 命名空间硬编码风险
```yaml
kubernetes_sd_configs:
  - role: pod
    namespaces:
      names:
        - wifi-densepose
        - wifi-densepose-staging
```
- 新增环境需要修改配置文件
- 建议使用标签选择器而非命名空间列表

#### 6.1.4 远程写入单点故障
```yaml
remote_write:
  - url: "https://prometheus-remote-write.monitoring.svc.cluster.local/api/v1/write"
```
- 单 URL 配置，无故障转移
- 远程存储不可用时，本地队列可能填满

### 6.2 边界条件

#### 6.2.1 采集目标上限
- **默认目标限制**: 无限制
- **建议上限**: 单个 Prometheus 实例不超过 1000 个目标
- **当前配置**: 约 15 个 Job，预估目标数 < 100

#### 6.2.2 时间序列基数
- **高基数风险**: `http_requests_total{method, status, path}` 可能产生大量时间序列
- **估算**: 10 methods × 10 statuses × 100 paths = 10,000 时间序列

#### 6.2.3 存储边界
```yaml
storage:
  tsdb:
    retention.time: 15d
    retention.size: 50GB
```
- 先达到的限制生效（时间或大小）
- 需要监控磁盘使用率

### 6.3 改进建议

#### 6.3.1 高优先级（立即实施）

1. **修复应用指标端点**
   ```python
   # v1/src/api/main.py
   from prometheus_client import Counter, Histogram, generate_latest, CONTENT_TYPE_LATEST
   from fastapi import Response
   
   # 定义指标
   http_requests_total = Counter(
       'http_requests_total',
       'Total HTTP requests',
       ['method', 'status', 'path']
   )
   
   http_request_duration_seconds = Histogram(
       'http_request_duration_seconds',
       'HTTP request duration',
       ['method', 'path']
   )
   
   # 中间件自动记录
   @app.middleware("http")
   async def prometheus_middleware(request: Request, call_next):
       start = time.time()
       response = await call_next(request)
       duration = time.time() - start
       
       http_requests_total.labels(
           method=request.method,
           status=response.status_code,
           path=request.url.path
       ).inc()
       
       http_request_duration_seconds.labels(
           method=request.method,
           path=request.url.path
       ).observe(duration)
       
       return response
   
   # Prometheus 格式 /metrics
   @app.get("/metrics")
   async def metrics():
       return Response(
           content=generate_latest(),
           media_type=CONTENT_TYPE_LATEST
       )
   ```

2. **添加记录规则（Recording Rules）**
   ```yaml
   # recording-rules.yml
   groups:
     - name: wifi-densepose.rules
       rules:
         # 预聚合请求速率
         - record: job:wifi_densepose_http_requests_total:rate5m
           expr: sum(rate(http_requests_total{job="wifi-densepose-app"}[5m])) by (method, status)
         
         # 预聚合响应时间
         - record: job:wifi_densepose_http_request_duration_seconds:p95
           expr: histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le))
         
         # 预聚合资源使用
         - record: namespace:container_cpu_usage_seconds_total:rate5m
           expr: sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*"}[5m])) by (namespace, pod)
   ```

3. **使用标签选择器替代命名空间列表**
   ```yaml
   kubernetes_sd_configs:
     - role: pod
       selectors:
         - label: "app.kubernetes.io/part-of=wifi-densepose"
   ```

#### 6.3.2 中优先级（近期实施）

1. **启用 TLS 证书验证**
   ```yaml
   tls_config:
     ca_file: /etc/prometheus/certs/k8s-ca.crt
     # 移除 insecure_skip_verify
   ```

2. **添加远程写入故障转移**
   ```yaml
   remote_write:
     - url: "https://prometheus-primary.monitoring.svc/api/v1/write"
       queue_config:
         max_samples_per_send: 1000
     - url: "https://prometheus-backup.monitoring.svc/api/v1/write"
       queue_config:
         max_samples_per_send: 1000
   ```

3. **添加抓取限制**
   ```yaml
   global:
     scrape_timeout: 10s  # 单次抓取超时
     scrape_interval: 15s
   
   scrape_configs:
     - job_name: 'wifi-densepose-app'
       scrape_interval: 10s
       scrape_timeout: 5s
       sample_limit: 10000  # 单次抓取最大样本数
   ```

4. **添加指标丢弃规则**
   ```yaml
   scrape_configs:
     - job_name: 'wifi-densepose-app'
       metric_relabel_configs:
         # 丢弃高基数路径标签
         - source_labels: [__name__, path]
           regex: 'http_requests_total;/api/v1/.*'
           target_label: path
           replacement: '/api/v1/{id}'
   ```

#### 6.3.3 低优先级（长期规划）

1. **联邦集群架构**
   ```yaml
   # 边缘 Prometheus（每个集群）
   global:
     external_labels:
       cluster: us-east-1
       replica: prom-1
   
   # 全局 Prometheus（聚合视图）
   scrape_configs:
     - job_name: 'federate'
       honor_labels: true
       metrics_path: '/federate'
       params:
         match[]:
           - '{__name__=~"job:.*"}'
       static_configs:
         - targets:
           - 'edge-prometheus-1:9090'
           - 'edge-prometheus-2:9090'
   ```

2. **添加服务监控（ServiceMonitor）**
   ```yaml
   apiVersion: monitoring.coreos.com/v1
   kind: ServiceMonitor
   metadata:
     name: wifi-densepose
   spec:
     selector:
       matchLabels:
         app: wifi-densepose
     endpoints:
       - port: metrics
         interval: 10s
         path: /metrics
   ```

3. **启用 Exemplar 支持（链路追踪关联）**
   ```yaml
   global:
     external_labels:
       trace_id: "{{ .TraceID }}"
   
   storage:
     tsdb:
       exemplars:
         max_size: 10000000
   ```

### 6.4 验证清单

- [ ] 确认应用 `/metrics` 返回 Prometheus 文本格式
- [ ] 验证所有 scrape jobs 在 Prometheus UI（/targets）显示 UP
- [ ] 测试告警规则评估（/rules 页面）
- [ ] 验证 remote_write 数据到达远程存储
- [ ] 检查 TSDB 存储使用（/status/tsdb）
- [ ] 验证 ServiceAccount 具有足够 K8s 权限
- [ ] 测试 Blackbox Exporter 探测外部端点
- [ ] 验证 recording rules 计算结果正确
- [ ] 检查 scrape 持续时间（/targets 页面）
- [ ] 验证指标标签基数在合理范围
