# prometheus-config.yml 深度研究文档

## 文件基本信息

- **文件路径**: `monitoring/prometheus-config.yml`
- **文件大小**: 9,981 bytes
- **文件类型**: Prometheus Configuration (YAML)
- **所属系统**: WiFi-DensePose 监控采集系统
- **Prometheus 版本兼容**: v2.40+ (支持 feature_flags)

---

## 1. 场景与职责

### 1.1 核心场景

`promafana-config.yml` 是 WiFi-DensePose 系统的 Prometheus 主配置文件，定义了监控数据的采集、存储、告警和远程写入的全生命周期管理。该配置面向 Kubernetes 云原生环境，支持服务自动发现和多租户监控。

### 1.2 主要职责

1. **指标采集**: 配置 15+ 个抓取任务，覆盖应用、基础设施、数据库、Kubernetes 等全栈组件
2. **服务发现**: 通过 Kubernetes SD 自动发现 Pod、Service、Node、Ingress 等监控目标
3. **告警管理**: 集成 Alertmanager，加载告警规则文件
4. **数据存储**: 配置 TSDB 存储参数，支持数据压缩和保留策略
5. **远程写入**: 支持将指标写入远程存储系统

### 1.3 部署架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Prometheus Server                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Scrape     │  │    TSDB      │  │  Alertmanager│       │
│  │   Manager    │→ │   Storage    │  │   Integration│       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│         ↑                                                    │
│    ┌────┴────┬────────┬────────┬────────┐                   │
│    ↓         ↓        ↓        ↓        ↓                   │
│  K8s SD   App Pods  Exporters  Nodes   Blackbox             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 全局配置 (global)

```yaml
global:
  scrape_interval: 15s      # 默认抓取间隔
  evaluation_interval: 15s  # 规则评估间隔
  external_labels:
    cluster: 'wifi-densepose'
    environment: 'production'
```

**配置目的**:
- **scrape_interval**: 平衡采集精度与资源消耗（15s 是云原生标准）
- **evaluation_interval**: 告警规则评估频率，与抓取间隔保持一致
- **external_labels**: 为所有指标添加集群标识，支持联邦查询和多集群监控

### 2.2 告警管理 (alerting)

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

**配置目的**:
- 将触发的告警发送至 Alertmanager 进行路由、抑制和通知
- 使用 DNS 名称 `alertmanager`，假设部署在同一命名空间

### 2.3 规则文件 (rule_files)

```yaml
rule_files:
  - "alerting-rules.yml"
  - "recording-rules.yml"
```

**配置目的**:
- **alerting-rules.yml**: 告警规则定义（见 alerting-rules.yml 研究文档）
- **recording-rules.yml**: 记录规则（预计算复杂查询，当前文件不存在）

### 2.4 抓取配置 (scrape_configs)

#### 2.4.1 Prometheus 自身监控
```yaml
- job_name: 'prometheus'
  static_configs:
    - targets: ['localhost:9090']
  scrape_interval: 30s
```

**目的**: 监控 Prometheus 自身健康状态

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

**技术细节**:
- **服务发现角色**: `endpoints` - 发现服务端点
- **认证方式**: Service Account Token
- **TLS 配置**: 使用 Pod 内置的 CA 证书
- **Relabel**: 仅保留 `default/kubernetes:https` 端点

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

**技术细节**:
- **服务发现角色**: `node` - 发现集群节点
- **代理访问**: 通过 K8s API Server 代理访问节点指标
- **Labelmap**: 将节点标签映射为指标标签

#### 2.4.4 Node Exporter
```yaml
- job_name: 'kubernetes-node-exporter'
  kubernetes_sd_configs:
    - role: endpoints
  relabel_configs:
    - source_labels: [__meta_kubernetes_endpoints_name]
      action: keep
      regex: node-exporter
    - source_labels: [__meta_kubernetes_endpoint_address_target_name]
      target_label: node
    - action: labelmap
      regex: __meta_kubernetes_service_label_(.+)
```

**目的**: 采集节点级系统指标（CPU、内存、磁盘、网络）

#### 2.4.5 Kubernetes Pods（通用）
```yaml
- job_name: 'kubernetes-pods'
  kubernetes_sd_configs:
    - role: pod
  relabel_configs:
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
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
```

**技术细节**:
- **注解驱动**: 通过 Pod 注解 `prometheus.io/scrape: "true"` 控制采集
- **路径配置**: 支持 `prometheus.io/path` 自定义指标路径
- **端口配置**: 支持 `prometheus.io/port` 自定义端口
- **标签映射**: 将 K8s 标签和元数据映射为指标标签

**标准注解**:
```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/path: "/metrics"
  prometheus.io/port: "8080"
```

#### 2.4.6 WiFi-DensePose 应用
```yaml
- job_name: 'wifi-densepose-app'
  kubernetes_sd_configs:
    - role: pod
      namespaces:
        names:
          - wifi-densepose
          - wifi-densepose-staging
  relabel_configs:
    - source_labels: [__meta_kubernetes_pod_label_app]
      action: keep
      regex: wifi-densepose
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
    # ... 标准 relabel 配置
  scrape_interval: 10s  # 更频繁的采集
```

**技术细节**:
- **命名空间**: 同时监控生产和预发布环境
- **标签筛选**: 仅采集 `app=wifi-densepose` 的 Pod
- **采集频率**: 10s（比默认更频繁，确保实时性）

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

**目的**: 采集 PostgreSQL 数据库指标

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

**目的**: 采集 Redis 缓存指标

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
      replacement: $1:10254
```

**目的**: 采集 Ingress 流量指标（端口 10254 是 NGINX Ingress 默认指标端口）

#### 2.4.10 Kubernetes Services（Blackbox 探测）
```yaml
- job_name: 'kubernetes-services'
  kubernetes_sd_configs:
    - role: service
  metrics_path: /probe
  params:
    module: [http_2xx]
  relabel_configs:
    - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_probe]
      action: keep
      regex: true
    - source_labels: [__address__]
      target_label: __param_target
    - target_label: __address__
      replacement: blackbox-exporter:9115
    - source_labels: [__param_target]
      target_label: instance
```

**技术细节**:
- **探测方式**: 通过 Blackbox Exporter 进行 HTTP 探测
- **注解控制**: `prometheus.io/probe: "true"`
- **指标重写**: 将目标地址重写为 Blackbox Exporter 地址

#### 2.4.11 Blackbox HTTP（外部端点）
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

**目的**: 监控外部可访问性（生产环境和预发布环境）

#### 2.4.12 cAdvisor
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

**目的**: 采集容器资源使用指标（CPU、内存、网络、磁盘 I/O）

#### 2.4.13 Kube State Metrics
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

**目的**: 采集 Kubernetes 对象状态指标（Deployment、Pod、Node 等）

#### 2.4.14 CoreDNS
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

**目的**: 监控集群 DNS 服务

#### 2.4.15 Kubernetes Ingresses
```yaml
- job_name: 'kubernetes-ingresses'
  kubernetes_sd_configs:
    - role: ingress
  relabel_configs:
    - source_labels: [__meta_kubernetes_ingress_annotation_prometheus_io_probe]
      action: keep
      regex: true
    - source_labels: [__meta_kubernetes_ingress_scheme,__address__,__meta_kubernetes_ingress_path]
      regex: (.+);(.+);(.+)
      replacement: ${1}://${2}${3}
      target_label: __param_target
    - target_label: __address__
      replacement: blackbox-exporter:9115
```

**目的**: 通过 Blackbox 探测 Ingress 端点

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

**技术细节**:
- **目标**: 远程存储系统（如 Thanos、Cortex、VictoriaMetrics）
- **队列配置**:
  - `max_samples_per_send`: 每批发送 1000 个样本
  - `max_shards`: 最大 200 个并发分片
  - `capacity`: 队列容量 2500
- **标签重写**: 丢弃所有 `go_*` 指标（Go 运行时指标，通常不需要长期存储）

### 2.6 存储配置 (storage)

```yaml
storage:
  tsdb:
    retention.time: 15d
    retention.size: 50GB
    wal-compression: true
```

**技术细节**:
- **时间保留**: 15 天（本地存储）
- **大小限制**: 50GB
- **WAL 压缩**: 启用，减少磁盘使用

### 2.7 特性标志 (feature_flags)

```yaml
feature_flags:
  - promql-at-modifier
  - remote-write-receiver
```

**技术细节**:
- **promql-at-modifier**: 启用 `@` 修饰符，支持在特定时间戳查询
- **remote-write-receiver**: 启用远程写入接收端点，支持接收其他 Prometheus 的数据

---

## 3. 具体技术实现

### 3.1 服务发现机制

Prometheus 支持多种服务发现机制，本配置主要使用 Kubernetes SD：

| 角色 | 发现目标 | 使用场景 |
|------|----------|----------|
| `node` | 集群节点 | 节点指标、kubelet、cAdvisor |
| `pod` | Pod 实例 | 应用指标、Sidecar |
| `service` | Service 端点 | Exporter、数据库 |
| `endpoints` | Endpoint 切片 | API Server、Node Exporter |
| `ingress` | Ingress 资源 | 外部端点探测 |

### 3.2 Relabel 配置模式

Relabel 是 Prometheus 强大的标签处理能力，本配置使用以下动作：

| 动作 | 用途 | 示例 |
|------|------|------|
| `keep` | 保留匹配的目标 | 仅保留特定标签的目标 |
| `drop` | 丢弃匹配的目标 | 过滤不需要的目标 |
| `replace` | 替换标签值 | 修改 `__address__` |
| `labelmap` | 批量映射标签 | 将元数据标签映射为指标标签 |

### 3.3 抓取流程

```
服务发现 → 目标列表 → Relabel (keep/drop/replace) → 抓取 → 存储
    ↑                                                    ↓
Kubernetes API ←←←←←←←←←←←←←←←←←←←←←←←←←←←←←←← 指标消费
```

### 3.4 配置文件结构

```yaml
global:           # 全局默认值
alerting:         # Alertmanager 配置
rule_files:       # 规则文件列表
scrape_configs:   # 抓取任务列表
remote_write:     # 远程写入配置
storage:          # 存储配置
feature_flags:    # 实验性功能
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `monitoring/alerting-rules.yml` | 引用 | 通过 `rule_files` 加载 |
| `monitoring/recording-rules.yml` | 引用 | 通过 `rule_files` 加载（可选） |

### 4.2 应用代码中的指标暴露

| 文件路径 | 指标类型 | 相关指标 |
|----------|----------|----------|
| `v1/src/api/main.py` | HTTP 指标 | `http_requests_total`, `http_request_duration_seconds` |
| `v1/src/services/metrics.py` | 应用指标 | `app_requests_total`, `app_active_connections` |
| `v1/src/tasks/monitoring.py` | 系统指标 | `system_cpu_usage`, `system_memory_usage` |

### 4.3 部署配置

| 资源类型 | 配置位置 | 说明 |
|----------|----------|------|
| Pod 注解 | K8s Deployment YAML | `prometheus.io/scrape` 等 |
| Service 标签 | K8s Service YAML | `app=postgres-exporter` 等 |
| RBAC | K8s RBAC YAML | Prometheus ServiceAccount 权限 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（被监控目标）

#### 5.1.1 WiFi-DensePose 应用
- **指标端点**: `/metrics`
- **暴露方式**: FastAPI 中间件或 prometheus_client
- **所需注解**:
  ```yaml
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8000"
  ```

#### 5.1.2 Exporters
| Exporter | 端口 | 指标类型 |
|----------|------|----------|
| node-exporter | 9100 | 节点系统指标 |
| postgres_exporter | 9187 | PostgreSQL 指标 |
| redis_exporter | 9121 | Redis 指标 |
| blackbox_exporter | 9115 | 探测指标 |
| kube-state-metrics | 8080 | K8s 对象状态 |

#### 5.1.3 Kubernetes 组件
- **Kubelet**: 10250/metrics, 10255/metrics
- **API Server**: /metrics
- **cAdvisor**: /metrics/cadvisor
- **CoreDNS**: 9153/metrics

### 5.2 下游依赖（数据消费）

#### 5.2.1 Alertmanager
- **地址**: `alertmanager:9093`
- **协议**: HTTP/gRPC
- **用途**: 告警路由和通知

#### 5.2.2 Grafana
- **数据源**: Prometheus
- **用途**: 指标可视化和仪表板

#### 5.2.3 远程存储
- **地址**: `prometheus-remote-write.monitoring.svc.cluster.local`
- **协议**: Remote Write API
- **用途**: 长期存储和全局查询视图

### 5.3 Kubernetes 集成

#### 5.3.1 RBAC 要求
Prometheus Pod 需要以下权限：
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
rules:
  - apiGroups: [""]
    resources: [nodes, nodes/proxy, services, endpoints, pods]
    verbs: [get, list, watch]
  - apiGroups: ["extensions", "networking.k8s.io"]
    resources: [ingresses]
    verbs: [get, list, watch]
```

#### 5.3.2 ServiceAccount
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus
  namespace: monitoring
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高风险
1. **硬编码命名空间**:
   - `wifi-densepose` 和 `wifi-densepose-staging` 硬编码
   - 新增环境需要修改配置
   - 建议使用正则匹配：`namespace=~"wifi-densepose.*"`

2. **TLS 跳过验证**:
   - `insecure_skip_verify: true` 存在安全风险
   - 应配置正确的证书验证

3. **远程写入地址硬编码**:
   - `prometheus-remote-write.monitoring.svc.cluster.local` 可能不存在
   - 需要确保远程存储系统已部署

#### 6.1.2 中风险
1. **缺少抓取超时配置**:
   - 没有配置 `scrape_timeout`
   - 慢响应目标可能影响其他抓取

2. **静态配置过多**:
   - 外部端点硬编码在配置中
   - 建议使用文件 SD 或配置中心

3. **缺少限流配置**:
   - 没有配置 `sample_limit` 或 `label_limit`
   - 高基数目标可能影响性能

#### 6.1.3 低风险
1. **recording-rules.yml 不存在**:
   - 配置引用但文件可能不存在
   - Prometheus 启动时会警告但不失败

2. **feature_flags 为实验性**:
   - `remote-write-receiver` 可能不稳定

### 6.2 边界条件

#### 6.2.1 已知限制
1. **标签基数**: 高基数标签（如 `pod` 名称）可能导致内存问题
2. **抓取间隔**: 10s 的短间隔可能产生大量数据
3. **网络分区**: K8s API 不可用时服务发现失败

#### 6.2.2 适用场景边界
- 适用于 Kubernetes 1.20+ 集群
- 假设使用标准 CNI 和 CoreDNS
- 假设 Prometheus 以 Pod 形式运行在同一集群

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **添加抓取超时配置**
   ```yaml
   global:
     scrape_timeout: 10s  # 默认超时
   
   scrape_configs:
     - job_name: 'wifi-densepose-app'
       scrape_interval: 10s
       scrape_timeout: 5s   # 短超时，快速失败
   ```

2. **使用正则匹配命名空间**
   ```yaml
   kubernetes_sd_configs:
     - role: pod
       namespaces:
         names: []  # 空列表表示所有命名空间
   relabel_configs:
     - source_labels: [__meta_kubernetes_namespace]
       action: keep
       regex: wifi-densepose.*
   ```

3. **添加样本限制**
   ```yaml
   scrape_configs:
     - job_name: 'kubernetes-pods'
       sample_limit: 10000
       label_limit: 50
       label_name_length_limit: 1024
       label_value_length_limit: 2048
   ```

#### 6.3.2 中期改进

1. **配置外部标签动态化**
   ```yaml
   global:
     external_labels:
       cluster: '{{ .Values.clusterName }}'
       environment: '{{ .Values.environment }}'
       replica: '{{ .Pod.Name }}'
   ```

2. **添加告警规则验证**
   ```bash
   # CI/CD 中验证配置
   promtool check config prometheus-config.yml
   promtool check rules alerting-rules.yml
   promtool test rules alerting-rules_test.yml
   ```

3. **配置抓取历史记录**
   ```yaml
   global:
     scrape_failure_log_file: /var/log/prometheus/scrape_failures.log
   ```

#### 6.3.3 长期改进

1. **联邦配置**
   ```yaml
   # 用于多集群监控
   scrape_configs:
     - job_name: 'federation'
       honor_labels: true
       metrics_path: '/federate'
       params:
         'match[]':
           - '{job=~"wifi-densepose.*"}'
       static_configs:
         - targets: ['prometheus-cluster-2:9090']
   ```

2. **服务发现增强**
   - 集成 Consul SD（如果使用 Consul）
   - 集成 EC2/GCE SD（如果在云厂商）

3. **性能优化**
   - 启用内存映射 chunks
   - 配置查询并发限制
   - 添加查询统计

### 6.4 配置检查清单

- [ ] 所有 `__address__` 替换正确
- [ ] ServiceAccount 具有所需 RBAC 权限
- [ ] 所有注解名称正确（`prometheus.io/scrape`）
- [ ] Alertmanager 地址可访问
- [ ] 远程写入地址可访问（如使用）
- [ ] 配置文件通过 `promtool check` 验证
- [ ] 抓取间隔和超时合理
- [ ] 保留策略符合存储容量

---

## 7. 附录

### 7.1 抓取任务统计

| 任务名称 | 发现方式 | 采集频率 | 目标类型 |
|----------|----------|----------|----------|
| prometheus | Static | 30s | 自身 |
| kubernetes-apiservers | K8s SD | 15s | 控制平面 |
| kubernetes-nodes | K8s SD | 15s | 节点 |
| kubernetes-node-exporter | K8s SD | 15s | 系统指标 |
| kubernetes-pods | K8s SD | 15s | 通用 Pod |
| wifi-densepose-app | K8s SD | 10s | 应用 |
| postgres-exporter | K8s SD | 30s | 数据库 |
| redis-exporter | K8s SD | 30s | 缓存 |
| nginx-ingress | K8s SD | 30s | 入口 |
| kubernetes-services | K8s SD | 15s | 服务探测 |
| blackbox-http | Static | 60s | 外部端点 |
| kubernetes-cadvisor | K8s SD | 30s | 容器指标 |
| kube-state-metrics | K8s SD | 30s | K8s 状态 |
| coredns | K8s SD | 30s | DNS |
| kubernetes-ingresses | K8s SD | 15s | Ingress |
| **总计** | - | - | **15 个任务** |

### 7.2 常用 PromQL 查询

```promql
# 查看所有抓取目标状态
up

# 查看抓取持续时间
prometheus_target_interval_length_seconds

# 查看抓取错误
increase(prometheus_target_scrapes_exceeded_sample_limit_total[1h])

# 查看 TSDB 状态
prometheus_tsdb_head_series
prometheus_tsdb_storage_blocks_bytes
```

### 7.3 相关文档链接

- [Prometheus Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [Kubernetes SD](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config)
- [Relabel Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#relabel_config)
- [Remote Write](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#remote_write)
- [TSDB](https://prometheus.io/docs/prometheus/latest/storage/)
