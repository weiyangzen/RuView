# Prometheus 配置研究文档

## 文件信息
- **文件路径**: `monitoring/prometheus-config.yml`
- **文件大小**: 9,981 bytes
- **文件类型**: Prometheus Configuration (YAML)

---

## 一、场景与职责

### 1.1 使用场景

`prometheus-config.yml` 是 WiFi-DensePose 监控体系的核心配置文件，用于：

1. **Kubernetes 集群监控**: 在 K8s 环境中部署 Prometheus，收集集群和应用指标
2. **多层级指标采集**: 从应用层、基础设施层、数据库层、缓存层全面采集指标
3. **长期存储对接**: 通过 remote_write 将指标发送到长期存储系统
4. **告警规则评估**: 加载告警规则并周期性评估
5. **服务发现集成**: 利用 Kubernetes 服务发现自动发现监控目标

### 1.2 核心职责

- **指标采集**: 配置各类 exporter 和应用的抓取任务
- **服务发现**: 自动发现 Kubernetes 中的监控目标
- **规则评估**: 加载和评估告警规则、记录规则
- **告警通知**: 将触发的告警发送到 Alertmanager
- **数据持久化**: 配置本地存储和远程写入

---

## 二、功能点目的

### 2.1 全局配置 (global)

```yaml
global:
  scrape_interval: 15s      # 默认抓取间隔
  evaluation_interval: 15s  # 规则评估间隔
  external_labels:
    cluster: 'wifi-densepose'
    environment: 'production'
```

| 参数 | 值 | 用途 |
|-----|---|------|
| `scrape_interval` | 15s | 默认每 15 秒抓取一次指标 |
| `evaluation_interval` | 15s | 每 15 秒评估一次告警规则 |
| `external_labels` | cluster/environment | 附加到所有时间序列的外部标签 |

### 2.2 告警管理 (alerting)

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

**功能**: 配置 Alertmanager 地址，触发的告警将发送到该服务进行通知路由

### 2.3 规则文件 (rule_files)

```yaml
rule_files:
  - "alerting-rules.yml"
  - "recording-rules.yml"
```

| 文件 | 用途 |
|-----|------|
| `alerting-rules.yml` | 告警规则定义 |
| `recording-rules.yml` | 记录规则定义（预计算常用查询） |

### 2.4 抓取配置 (scrape_configs)

#### 2.4.1 抓取任务列表

| Job 名称 | 目标类型 | 采集内容 |
|---------|---------|---------|
| `prometheus` | Static | Prometheus 自身指标 |
| `kubernetes-apiservers` | K8s SD | Kubernetes API Server |
| `kubernetes-nodes` | K8s SD | K8s 节点指标 |
| `kubernetes-node-exporter` | K8s SD | 节点系统指标 |
| `kubernetes-pods` | K8s SD | 带注解的 Pod 指标 |
| `wifi-densepose-app` | K8s SD | WiFi-DensePose 应用指标 |
| `postgres-exporter` | K8s SD | PostgreSQL 指标 |
| `redis-exporter` | K8s SD | Redis 指标 |
| `nginx-ingress` | K8s SD | NGINX Ingress Controller |
| `kubernetes-services` | K8s SD | 带探针注解的服务 |
| `blackbox-http` | Static | 外部端点黑盒监控 |
| `kubernetes-cadvisor` | K8s SD | 容器指标 |
| `kube-state-metrics` | K8s SD | K8s 资源状态 |
| `coredns` | K8s SD | CoreDNS 指标 |
| `kubernetes-ingresses` | K8s SD | Ingress 探针 |

### 2.5 远程写入 (remote_write)

```yaml
remote_write:
  - url: "https://prometheus-remote-write.monitoring.svc.cluster.local/api/v1/write"
    queue_config:
      max_samples_per_send: 1000
      max_shards: 200
      capacity: 2500
```

**功能**: 将采集的指标异步发送到远程存储系统（如 Thanos、Cortex、VictoriaMetrics）

### 2.6 存储配置 (storage)

```yaml
storage:
  tsdb:
    retention.time: 15d      # 保留 15 天
    retention.size: 50GB     # 或最多 50GB
    wal-compression: true    # 启用 WAL 压缩
```

### 2.7 特性开关 (feature_flags)

```yaml
feature_flags:
  - promql-at-modifier       # 启用 @ 修饰符
  - remote-write-receiver    # 启用远程写入接收端点
```

---

## 三、具体技术实现

### 3.1 Kubernetes 服务发现机制

#### 3.1.1 服务发现角色 (role)

| Role | 用途 | 本配置使用 |
|-----|------|----------|
| `endpoints` | 发现服务端点 | kubernetes-apiservers, node-exporter |
| `node` | 发现集群节点 | kubernetes-nodes, cadvisor |
| `pod` | 发现 Pod | kubernetes-pods, wifi-densepose-app, nginx-ingress |
| `service` | 发现服务 | postgres-exporter, redis-exporter, kube-state-metrics |
| `ingress` | 发现 Ingress | kubernetes-ingresses |

#### 3.1.2 服务发现配置示例

```yaml
kubernetes_sd_configs:
  - role: pod
    namespaces:
      names:
        - wifi-densepose
        - wifi-densepose-staging
```

### 3.2 标签重写 (relabel_configs)

#### 3.2.1 标签重写操作类型

| 操作 | 用途 | 示例 |
|-----|------|------|
| `keep` | 保留匹配的目标 | 只保留带特定标签的 Pod |
| `drop` | 丢弃匹配的目标 | 排除特定容器 |
| `replace` | 替换标签值 | 修改指标路径 |
| `labelmap` | 映射标签名 | 将 K8s 标签映射为指标标签 |

#### 3.2.2 WiFi-DensePose 应用抓取配置详解

```yaml
- job_name: 'wifi-densepose-app'
  kubernetes_sd_configs:
    - role: pod
      namespaces:
        names: [wifi-densepose, wifi-densepose-staging]
  relabel_configs:
    # 只抓取 app=wifi-densepose 的 Pod
    - source_labels: [__meta_kubernetes_pod_label_app]
      action: keep
      regex: wifi-densepose
    
    # 只抓取带 prometheus.io/scrape: true 注解的 Pod
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
    
    # 使用 prometheus.io/path 注解覆盖指标路径
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
      action: replace
      target_label: __metrics_path__
      regex: (.+)
    
    # 使用 prometheus.io/port 注解覆盖端口
    - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
      action: replace
      regex: ([^:]+)(?::\d+)?;(\d+)
      replacement: $1:$2
      target_label: __address__
    
    # 将 Pod 标签映射为指标标签
    - action: labelmap
      regex: __meta_kubernetes_pod_label_(.+)
    
    # 添加 namespace 标签
    - source_labels: [__meta_kubernetes_namespace]
      action: replace
      target_label: kubernetes_namespace
    
    # 添加 pod_name 标签
    - source_labels: [__meta_kubernetes_pod_name]
      action: replace
      target_label: kubernetes_pod_name
```

### 3.3 Pod 注解规范

应用 Pod 需要添加以下注解才能被 Prometheus 自动发现：

```yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    prometheus.io/scrape: "true"      # 启用抓取
    prometheus.io/path: "/metrics"    # 指标路径（可选，默认 /metrics）
    prometheus.io/port: "8080"        # 指标端口（可选，默认容器端口）
  labels:
    app: wifi-densepose               # 用于 relabel 过滤
```

### 3.4 Blackbox 监控配置

```yaml
- job_name: 'blackbox-http'
  metrics_path: /probe
  params:
    module: [http_2xx]              # 使用 http_2xx 探测模块
  static_configs:
    - targets:
      - https://wifi-densepose.com
      - https://staging.wifi-densepose.com
  relabel_configs:
    # 将 target 地址作为参数
    - source_labels: [__address__]
      target_label: __param_target
    # 将 target 地址保存为 instance 标签
    - source_labels: [__param_target]
      target_label: instance
    # 将请求重定向到 blackbox-exporter
    - target_label: __address__
      replacement: blackbox-exporter:9115
```

### 3.5 远程写入队列配置

```yaml
remote_write:
  - url: "https://..."
    queue_config:
      max_samples_per_send: 1000    # 每批发送最大样本数
      max_shards: 200               # 最大分片数（并发连接）
      capacity: 2500                # 每个分片队列容量
    write_relabel_configs:
      # 丢弃 go_ 开头的指标（减少数据量）
      - source_labels: [__name__]
        regex: 'go_.*'
        action: drop
```

---

## 四、关键代码路径与文件引用

### 4.1 配置文件引用关系

```
prometheus-config.yml (本文件)
    ├── alerting-rules.yml        # 告警规则
    ├── recording-rules.yml       # 记录规则
    └── kubernetes_sd_configs     # K8s 服务发现
        └── Pod/Service 注解
```

### 4.2 应用代码中的指标暴露

**FastAPI 应用指标** (`v1/src/api/main.py`):
```python
# 请求处理时间中间件
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = asyncio.get_event_loop().time()
    response = await call_next(request)
    process_time = asyncio.get_event_loop().time() - start_time
    
    # 这些日志和响应头可被 Prometheus 客户端捕获
    response.headers["X-Process-Time"] = str(process_time)
    return response

# 指标端点
if settings.metrics_enabled:
    @app.get(f"{settings.api_prefix}/metrics")
    async def api_metrics(request: Request):
        metrics = {
            "connections": await connection_manager.get_metrics(),
            "streaming": await pose_stream_handler.get_performance_metrics()
        }
        return metrics
```

**指标服务** (`v1/src/services/metrics.py`):
```python
class MetricsService:
    def _initialize_standard_metrics(self):
        self._metrics.update({
            "app_requests_total": MetricSeries(
                "app_requests_total", "Total HTTP requests", "count"
            ),
            "app_request_duration": MetricSeries(
                "app_request_duration", "HTTP request duration", "seconds"
            ),
            "app_active_connections": MetricSeries(
                "app_active_connections", "Active WebSocket connections", "count"
            ),
            # ... 其他指标
        })
```

### 4.3 健康检查与指标端点

**健康检查路由** (`v1/src/api/routers/health.py`):
```python
@router.get("/metrics")
async def get_health_metrics(request: Request):
    """Get detailed system metrics."""
    metrics = get_system_metrics()
    return {
        "timestamp": datetime.utcnow().isoformat(),
        "metrics": metrics
    }

def get_system_metrics() -> Dict[str, Any]:
    """Get basic system metrics using psutil."""
    return {
        "cpu": {"percent": psutil.cpu_percent(), "count": psutil.cpu_count()},
        "memory": {...},
        "disk": {...},
        "network": {...}
    }
```

### 4.4 配置管理

**配置设置** (`v1/src/config/settings.py`):
```python
class Settings(BaseSettings):
    # 监控相关配置
    metrics_enabled: bool = Field(default=True, description="Enable metrics collection")
    health_check_interval: int = Field(default=30, description="Health check interval")
    performance_monitoring: bool = Field(default=True, description="Enable performance monitoring")
    monitoring_interval_seconds: int = Field(default=60, description="Monitoring task interval")
```

### 4.5 服务编排器集成

**服务编排器** (`v1/src/services/orchestrator.py`):
```python
class ServiceOrchestrator:
    def __init__(self, settings: Settings):
        self.health_service = HealthCheckService(settings)
        self.metrics_service = MetricsService(settings)
    
    async def _start_background_tasks(self):
        # 启动指标收集循环
        if self.settings.metrics_enabled:
            task = asyncio.create_task(self._metrics_collection_loop())
    
    async def _metrics_collection_loop(self):
        """Background metrics collection loop."""
        while True:
            await self.metrics_service.collect_metrics()
            await asyncio.sleep(60)
```

---

## 五、依赖与外部交互

### 5.1 依赖组件

| 组件 | 版本要求 | 用途 | 配置位置 |
|-----|---------|------|---------|
| Prometheus | v2.40+ | 指标采集和存储 | 本文件 |
| Alertmanager | v0.25+ | 告警通知 | `alerting` 段 |
| kube-state-metrics | v2.8+ | K8s 资源指标 | `kube-state-metrics` job |
| node-exporter | v1.5+ | 节点系统指标 | `kubernetes-node-exporter` job |
| postgres-exporter | v0.12+ | PostgreSQL 指标 | `postgres-exporter` job |
| redis-exporter | v1.48+ | Redis 指标 | `redis-exporter` job |
| blackbox-exporter | v0.23+ | 黑盒监控 | `blackbox-http` job |
| cAdvisor | 内置 | 容器指标 | `kubernetes-cadvisor` job |

### 5.2 Kubernetes 权限要求

Prometheus 需要以下 RBAC 权限进行服务发现：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
  - apiGroups: [""]
    resources: ["nodes", "nodes/proxy", "services", "endpoints", "pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["extensions", "networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch"]
```

### 5.3 网络访问要求

| 目标 | 端口 | 用途 |
|-----|------|------|
| Kubernetes API | 443 | 服务发现、节点代理访问 |
| Pod 指标端口 | 自定义 | 应用指标抓取 |
| Node Exporter | 9100 | 节点指标 |
| cAdvisor | 443 (via K8s API) | 容器指标 |
| Alertmanager | 9093 | 告警发送 |
| Remote Write | 443 | 远程存储写入 |

### 5.4 指标命名空间

| 命名空间 | 监控目标 |
|---------|---------|
| `wifi-densepose` | 生产环境应用 |
| `wifi-densepose-staging` | 预发布环境 |
| `kube-system` | 系统组件 (CoreDNS, kube-state-metrics) |
| `ingress-nginx` | Ingress Controller |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 服务发现延迟风险
- **风险**: Kubernetes 服务发现有一定的延迟，新 Pod 启动后可能需要时间才能被发现
- **影响**: 监控盲区，无法及时监控新启动的实例
- **缓解**: 使用 `scrape_interval: 10s` 较短的抓取间隔

#### 6.1.2 标签基数爆炸风险
- **风险**: `labelmap` 操作可能引入高基数标签（如 Pod 名称）
- **影响**: Prometheus 内存使用增加，查询性能下降
- **建议**: 监控 `prometheus_tsdb_head_series` 指标，设置基数限制

#### 6.1.3 远程写入失败风险
- **风险**: `remote_write` 配置如果后端不可用，可能导致本地存储压力
- **缓解**: 已配置 `queue_config` 限制内存使用
- **建议**: 增加远程写入失败告警

### 6.2 边界条件

#### 6.2.1 大规模集群限制
- 当前配置使用 `role: pod` 发现所有 Pod
- 在超大规模集群（>10k Pod）中，服务发现可能成为瓶颈
- **建议**: 使用 `selector` 限制发现的 Pod 范围

#### 6.2.2 跨命名空间监控
- 当前配置显式列出命名空间
- 新增命名空间需要修改配置
- **建议**: 使用正则匹配或标签选择器

### 6.3 改进建议

#### 6.3.1 增加 TLS 证书验证
```yaml
# 建议为 API Server 抓取启用证书验证
- job_name: 'kubernetes-apiservers'
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    insecure_skip_verify: false  # 改为 false
```

#### 6.3.2 增加抓取超时配置
```yaml
- job_name: 'wifi-densepose-app'
  scrape_timeout: 10s    # 增加超时配置
  scrape_interval: 10s
```

#### 6.3.3 增加指标限制
```yaml
# 建议增加采样限制
- job_name: 'wifi-densepose-app'
  sample_limit: 10000    # 限制每个目标的样本数
  label_limit: 50        # 限制标签数量
  label_name_length_limit: 1024
  label_value_length_limit: 2048
```

#### 6.3.4 增加记录规则
```yaml
# 建议增加常用查询的记录规则
# recording-rules.yml
groups:
  - name: wifi-densepose.rules
    rules:
      - record: job:wifi_densepose_request_rate:rate5m
        expr: sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
      
      - record: job:wifi_densepose_error_rate:rate5m
        expr: |
          sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
```

#### 6.3.5 增加抓取失败告警
```yaml
# 建议增加 Prometheus 自身监控
- alert: PrometheusTargetDown
  expr: up == 0
  for: 5m
  labels:
    severity: critical
```

#### 6.3.6 增加联邦集群配置
```yaml
# 建议为大规模部署配置联邦
- job_name: 'federate'
  scrape_interval: 15s
  honor_labels: true
  metrics_path: '/federate'
  params:
    'match[]':
      - '{job="wifi-densepose-app"}'
  static_configs:
    - targets:
      - 'prometheus-region-1:9090'
      - 'prometheus-region-2:9090'
```

### 6.4 监控盲区

| 盲区 | 影响 | 建议 |
|-----|------|------|
| 无 CSI 数据质量指标 | 无法监控 WiFi 信号采集质量 | 在应用中添加 CSI 质量指标 |
| 无模型推理精度指标 | 无法监控模型性能漂移 | 添加模型精度评估指标 |
| 无成本指标 | 无法监控资源成本 | 集成 Kubecost 或类似工具 |
| 无用户行为指标 | 无法分析用户使用模式 | 添加用户活跃度指标 |

---

## 七、相关文件索引

### 7.1 直接相关文件
- `monitoring/alerting-rules.yml` - 告警规则配置
- `monitoring/grafana-dashboard.json` - Grafana 仪表板配置
- `monitoring/recording-rules.yml` - 记录规则配置（引用但未提供）

### 7.2 应用代码相关文件
- `v1/src/services/metrics.py` - 应用指标服务
- `v1/src/api/routers/health.py` - 健康检查端点
- `v1/src/api/main.py` - API 主应用
- `v1/src/config/settings.py` - 配置管理

### 7.3 部署相关文件
- `docker/docker-compose.yml` - Docker 部署配置
- `logging/fluentd-config.yml` - 日志收集配置（含 Prometheus 注解示例）

---

## 八、总结

`prometheus-config.yml` 是 WiFi-DensePose 监控体系的数据采集核心，通过 15 个抓取任务实现了：

1. **全面覆盖**: 从应用到基础设施的全栈监控
2. **自动发现**: 利用 Kubernetes 服务发现自动识别监控目标
3. **灵活配置**: 通过注解实现应用监控的声明式配置
4. **扩展性强**: 支持远程写入和联邦集群

该配置与 Alertmanager、Grafana 形成完整的云原生监控解决方案，为生产环境的可观测性提供坚实基础。
