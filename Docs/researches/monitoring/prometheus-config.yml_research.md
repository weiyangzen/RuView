# prometheus-config.yml 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`prometheus-config.yml` 是 WiFi-DensePose 监控系统的 Prometheus 主配置文件，定义了监控目标、数据采集、告警规则和存储策略。

### 1.2 核心职责
- **服务发现**：自动发现 Kubernetes 中的监控目标
- **数据采集**：配置 scrape 间隔和超时
- **规则管理**：加载告警和记录规则
- **存储配置**：定义数据保留策略
- **远程写入**：支持长期存储集成

### 1.3 架构概览
```
Prometheus
├── Global Config (全局配置)
│   ├── scrape_interval: 15s
│   ├── evaluation_interval: 15s
│   └── external_labels
├── Alerting (告警配置)
│   └── alertmanagers:9093
├── Rule Files (规则文件)
│   ├── alerting-rules.yml
│   └── recording-rules.yml
├── Scrape Configs (采集配置)
│   ├── prometheus (自身监控)
│   ├── kubernetes-apiservers
│   ├── kubernetes-nodes
│   ├── kubernetes-pods
│   ├── wifi-densepose-app (核心应用)
│   ├── postgres-exporter
│   ├── redis-exporter
│   └── ... (共15个job)
├── Remote Write (远程写入)
│   └── long-term storage
└── Storage (存储配置)
    └── tsdb (15d/50GB)
```

---

## 2. 功能点目的

### 2.1 全局配置 (global)

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: 'wifi-densepose'
    environment: 'production'
```

| 参数 | 值 | 说明 |
|------|-----|------|
| scrape_interval | 15s | 默认采集间隔 |
| evaluation_interval | 15s | 规则评估间隔 |
| external_labels | cluster/environment | 附加到所有时序的标签 |

**设计考量**：
- 15秒间隔平衡实时性和资源消耗
- external_labels 用于多集群场景区分数据源

### 2.2 告警配置 (alerting)

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

- **目的**：将触发的告警发送到 Alertmanager
- **部署假设**：Alertmanager 运行在 K8s 集群内，DNS 名为 `alertmanager`
- **端口**：9093（Alertmanager 默认端口）

### 2.3 规则文件 (rule_files)

```yaml
rule_files:
  - "alerting-rules.yml"
  - "recording-rules.yml"
```

| 文件 | 用途 | 状态 |
|------|------|------|
| alerting-rules.yml | 告警规则 | 存在 |
| recording-rules.yml | 记录规则（预计算） | 引用但未找到文件 |

**风险**：recording-rules.yml 被引用但不存在，启动时会报错

### 2.4 采集配置 (scrape_configs)

#### 2.4.1 Prometheus 自身监控
```yaml
- job_name: 'prometheus'
  static_configs:
    - targets: ['localhost:9090']
  scrape_interval: 30s
```
- **目的**：监控 Prometheus 自身健康
- **特殊**：使用 static_configs 而非服务发现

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

**技术要点**：
- **服务发现角色**：endpoints（发现服务端点）
- **认证**：使用 ServiceAccount Token
- **TLS**：挂载 K8s CA 证书，跳过验证（insecure_skip_verify）
- **过滤**：只保留 default 命名空间的 kubernetes 服务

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

**重标记逻辑**：
1. `labelmap`：将节点标签复制到指标标签
2. 设置 `__address__` 为 K8s API Server
3. 通过 API Server 代理访问节点 metrics 端点

#### 2.4.4 Kubernetes Pods（通用）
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
    - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
      action: replace
      regex: ([^:]+)(?::\d+)?;(\d+)
      replacement: $1:$2
      target_label: __address__
```

**基于注解的发现**：
- Pod 需添加注解 `prometheus.io/scrape: "true"` 才会被采集
- 可选注解：
  - `prometheus.io/path`：metrics 路径（默认 /metrics）
  - `prometheus.io/port`：metrics 端口

#### 2.4.5 WiFi-DensePose 应用（核心）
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
    # ... 其他重标记配置
  scrape_interval: 10s
  metrics_path: /metrics
```

**关键配置**：
- **命名空间**：同时监控生产和预发环境
- **标签筛选**：`app=wifi-densepose`
- **采集间隔**：10s（比全局更频繁）
- **双重条件**：需同时满足标签和注解条件

#### 2.4.6 PostgreSQL Exporter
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

**服务发现角色**：service（发现 K8s Service）

#### 2.4.7 Blackbox Exporter（外部探测）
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

**探测机制**：
- 通过 Blackbox Exporter 探测外部端点
- `__param_target` 传递探测目标
- 支持 HTTP/TCP/ICMP/DNS 探测

#### 2.4.8 cAdvisor（容器指标）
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
```

**指标类型**：容器资源使用（CPU、内存、网络、磁盘 I/O）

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

**配置说明**：
| 参数 | 值 | 说明 |
|------|-----|------|
| max_samples_per_send | 1000 | 每批发送样本数 |
| max_shards | 200 | 最大并发分片 |
| capacity | 2500 | 队列容量 |

**过滤规则**：丢弃所有 `go_` 前缀的指标（Go 运行时指标）

### 2.6 存储配置 (storage)

```yaml
storage:
  tsdb:
    retention.time: 15d
    retention.size: 50GB
    wal-compression: true
```

**保留策略**：
- 时间：15天
- 大小：50GB（先达到者生效）
- WAL 压缩：启用（减少磁盘使用）

### 2.7 特性标志 (feature_flags)

```yaml
feature_flags:
  - promql-at-modifier
  - remote-write-receiver
```

| 标志 | 说明 |
|------|------|
| promql-at-modifier | 启用 @ 修饰符（指定时间点查询） |
| remote-write-receiver | 启用远程写入接收端点 |

---

## 3. 具体技术实现

### 3.1 Kubernetes 服务发现机制

#### 角色类型
| 角色 | 用途 | 配置示例 |
|------|------|----------|
| node | 发现 K8s 节点 | 节点级指标 |
| pod | 发现 Pod | 应用指标 |
| service | 发现 Service | Exporter 指标 |
| endpoints | 发现端点 | API Server |
| ingress | 发现 Ingress | 外部访问 |

#### 元标签 (Meta Labels)
| 标签 | 说明 |
|------|------|
| `__meta_kubernetes_node_name` | 节点名称 |
| `__meta_kubernetes_pod_name` | Pod 名称 |
| `__meta_kubernetes_namespace` | 命名空间 |
| `__meta_kubernetes_pod_label_*` | Pod 标签 |
| `__meta_kubernetes_pod_annotation_*` | Pod 注解 |

### 3.2 重标记 (Relabeling) 流程

```
服务发现 → 元标签 → relabel_configs → 最终目标
```

#### 常用操作
| 操作 | 用途 |
|------|------|
| keep | 保留匹配的目标 |
| drop | 丢弃匹配的目标 |
| replace | 替换标签值 |
| labelmap | 批量复制标签 |
| labeldrop | 删除标签 |

### 3.3 配置文件语法

```yaml
<global_config>
<alerting_config>
<rule_files>
<scrape_configs>
<remote_write>
<storage>
<feature_flags>
```

---

## 4. 关键代码路径与文件引用

### 4.1 应用代码关联

#### Pod 注解示例（需应用部署时添加）
```yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/path: "/metrics"
    prometheus.io/port: "8000"
spec:
  containers:
    - name: wifi-densepose
      ports:
        - containerPort: 8000
```

#### 应用指标端点（需实现）
```python
# v1/src/api/main.py
from fastapi import Response
from prometheus_client import generate_latest, CONTENT_TYPE_LATEST

@app.get("/metrics")
async def metrics():
    return Response(
        content=generate_latest(),
        media_type=CONTENT_TYPE_LATEST
    )
```

### 4.2 相关配置文件

| 文件 | 关系 |
|------|------|
| `monitoring/alerting-rules.yml` | 被 rule_files 引用 |
| `monitoring/grafana-dashboard.json` | 消费 Prometheus 数据 |
| `docker/docker-compose.yml` | 可能部署 Prometheus |

### 4.3 部署配置

```yaml
# docker/docker-compose.yml (节选)
services:
  sensing-server:
    ports:
      - "3000:3000"   # REST API
      - "3001:3001"   # WebSocket
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 组件 | 用途 | 必需性 |
|------|------|--------|
| Kubernetes | 服务发现 | 必需 |
| Alertmanager | 告警通知 | 可选 |
| Blackbox Exporter | 外部探测 | 可选 |
| postgres_exporter | PostgreSQL 指标 | 可选 |
| redis_exporter | Redis 指标 | 可选 |
| node-exporter | 节点指标 | 推荐 |
| kube-state-metrics | K8s 资源指标 | 必需 |

### 5.2 RBAC 要求

Prometheus 需要以下 K8s RBAC 权限：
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
```

### 5.3 网络要求

| 目标 | 端口 | 用途 |
|------|------|------|
| K8s API Server | 443 | 服务发现、代理访问 |
| Alertmanager | 9093 | 告警发送 |
| Pod metrics | 自定义 | 指标采集 |
| Remote write | 443 | 长期存储 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 缺失 recording-rules.yml
```yaml
rule_files:
  - "alerting-rules.yml"
  - "recording-rules.yml"  # 文件不存在
```
- **影响**：Prometheus 启动时警告，不影响运行
- **修复**：创建空文件或移除引用

#### 6.1.2 应用指标未实现
- `wifi-densepose-app` job 依赖应用暴露 `/metrics` 端点
- 当前代码未找到 Prometheus 客户端实现
- **影响**：应用指标面板为空

#### 6.1.3 TLS 跳过验证
```yaml
tls_config:
  insecure_skip_verify: true
```
- **风险**：中间人攻击
- **建议**：使用有效证书或正确配置 CA

#### 6.1.4 硬编码命名空间
```yaml
namespaces:
  names:
    - wifi-densepose
    - wifi-densepose-staging
```
- **限制**：新增环境需修改配置
- **建议**：使用标签选择器

### 6.2 边界条件

#### 6.2.1 大规模集群
- `max_shards: 200` 在超大规模集群可能不足
- **建议**：根据实际规模调整

#### 6.2.2 网络分区
- 如果 K8s API 不可达，服务发现失败
- **表现**：目标显示为 DOWN

#### 6.2.3 资源限制
- 15秒 scrape_interval 在大量目标时可能 CPU 密集
- **建议**：对非关键目标使用更长间隔

### 6.3 改进建议

#### 6.3.1 短期改进

1. **修复缺失文件**
```bash
# 创建空的 recording-rules.yml
touch monitoring/recording-rules.yml
```

2. **实现应用指标**
```python
# v1/requirements.txt
prometheus-client>=0.15.0

# v1/src/api/main.py
from prometheus_client import Counter, Histogram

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
```

3. **添加记录规则**
```yaml
# monitoring/recording-rules.yml
groups:
  - name: wifi-densepose.recording
    rules:
      - record: job:http_requests_total:rate5m
        expr: sum(rate(http_requests_total[5m])) by (job)
      
      - record: job:http_request_errors:rate5m
        expr: sum(rate(http_requests_total{status=~"5.."}[5m])) by (job)
      
      - record: job:error_rate:ratio5m
        expr: |
          (
            job:http_request_errors:rate5m
            /
            job:http_requests_total:rate5m
          ) * 100
```

#### 6.3.2 中期改进

1. **添加服务监控**
```yaml
- job_name: 'wifi-densepose-services'
  kubernetes_sd_configs:
    - role: service
  relabel_configs:
    - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
      action: keep
      regex: true
```

2. **优化存储**
```yaml
storage:
  tsdb:
    retention.time: 30d  # 延长保留期
    retention.size: 100GB
    wal-compression: true
    min-block-duration: 2h
    max-block-duration: 2h
```

3. **添加联邦**
```yaml
- job_name: 'federate'
  honor_labels: true
  metrics_path: '/federate'
  params:
    match[]:
      - '{__name__=~"job:.*"}'
  static_configs:
    - targets:
      - 'prometheus-cluster-2:9090'
```

#### 6.3.3 长期改进

1. **迁移到 Prometheus Operator**
   - 使用 ServiceMonitor/Probe CRD
   - 简化配置管理

2. **集成 Thanos/Cortex**
   - 全局查询视图
   - 无限存储

3. **添加追踪关联**
   - 集成 OpenTelemetry
   - 指标-追踪联动

### 6.4 验证清单

- [ ] Prometheus 正常启动无警告
- [ ] 所有 target 显示为 UP
- [ ] 应用指标正常采集
- [ ] 告警规则正常评估
- [ ] 远程写入正常工作
- [ ] 存储使用在预期范围
- [ ] 查询性能良好（<1s）
- [ ] 高可用配置完成
