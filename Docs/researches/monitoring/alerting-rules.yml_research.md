# alerting-rules.yml 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`alerting-rules.yml` 是 WiFi-DensePose 监控系统的 Prometheus 告警规则配置文件，定义了从应用层到基础设施层的全方位告警策略。

### 1.2 核心职责
- **故障检测**：实时检测系统异常状态并触发告警
- **分级响应**：通过 severity 标签区分 critical/warning 级别
- **团队协作**：通过 team 标签路由到不同团队（platform/security/product/ml）
- **运维指导**：通过 runbook_url 提供故障处理手册链接

### 1.3 告警覆盖范围
| 层级 | 规则组 | 告警数量 | 监控对象 |
|------|--------|----------|----------|
| 应用层 | wifi-densepose.application | 5 | HTTP服务、响应时间、错误率 |
| 基础设施 | wifi-densepose.infrastructure | 5 | CPU、内存、Pod状态 |
| 数据库 | wifi-densepose.database | 4 | PostgreSQL连接、查询性能 |
| 缓存层 | wifi-densepose.redis | 3 | Redis连接、内存使用 |
| Kubernetes | wifi-densepose.kubernetes | 5 | 节点状态、PVC、磁盘 |
| 安全 | wifi-densepose.security | 3 | 未授权访问、证书过期 |
| 业务 | wifi-densepose.business | 3 | 数据处理速率、模型推理延迟 |

---

## 2. 功能点目的

### 2.1 应用层告警 (application)

#### ApplicationDown (Critical)
```yaml
expr: up{job="wifi-densepose-app"} == 0
for: 1m
```
- **目的**：检测应用实例是否存活
- **触发条件**：实例不可达持续1分钟
- **关联指标**：`up` 是 Prometheus 自动生成的黑盒探测指标

#### HighErrorRate / CriticalErrorRate (Warning/Critical)
```yaml
expr: |
  (
    sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
    sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
  ) * 100 > 5
```
- **目的**：检测 HTTP 5xx 错误率异常
- **技术实现**：使用 `rate()` 计算5分钟内的每秒请求率，过滤5xx状态码
- **双阈值策略**：>5% 警告，>10% 严重

#### HighResponseTime (Warning)
```yaml
expr: |
  histogram_quantile(0.95,
    sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)
  ) > 1
```
- **目的**：检测 P95 响应时间超过1秒
- **技术实现**：使用 `histogram_quantile` 从直方图计算百分位数

### 2.2 基础设施告警 (infrastructure)

#### HighCPUUsage / HighMemoryUsage (Warning)
```yaml
expr: |
  (
    sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*",container!="POD"}[5m])) by (pod) /
    sum(container_spec_cpu_quota{namespace=~"wifi-densepose.*",container!="POD"} / container_spec_cpu_period{namespace=~"wifi-densepose.*",container!="POD"}) by (pod)
  ) * 100 > 80
```
- **目的**：检测容器资源使用超过80%
- **技术实现**：使用 cAdvisor 指标计算容器实际 CPU 使用率
- **过滤条件**：`container!="POD"` 排除 Pod 沙箱容器

#### PodCrashLooping (Critical)
```yaml
expr: rate(kube_pod_container_status_restarts_total{namespace=~"wifi-densepose.*"}[5m]) > 0
```
- **目的**：检测 Pod 频繁重启（CrashLoopBackOff）
- **技术实现**：监控重启计数器的增长率

### 2.3 数据库告警 (database)

#### DatabaseDown (Critical)
```yaml
expr: pg_up == 0
```
- **目的**：检测 PostgreSQL 可用性
- **依赖**：需要部署 postgres_exporter

#### HighDatabaseConnections (Warning)
```yaml
expr: |
  (
    pg_stat_database_numbackends{datname="wifi_densepose"} /
    pg_settings_max_connections
  ) * 100 > 80
```
- **目的**：检测数据库连接池使用率
- **技术实现**：对比活跃连接数与最大连接数配置

#### DatabaseSlowQueries (Warning)
```yaml
expr: pg_stat_activity_max_tx_duration{datname="wifi_densepose"} > 300
```
- **目的**：检测长时间运行的查询（>5分钟）
- **业务影响**：可能导致连接池耗尽

### 2.4 Redis 告警 (redis)

#### RedisDown (Critical)
```yaml
expr: redis_up == 0
```
- **依赖**：需要部署 redis_exporter

#### RedisHighMemoryUsage (Warning)
```yaml
expr: |
  (
    redis_memory_used_bytes /
    redis_memory_max_bytes
  ) * 100 > 80
```
- **目的**：检测 Redis 内存使用接近上限
- **风险**：可能触发驱逐策略导致缓存失效

### 2.5 Kubernetes 集群告警 (kubernetes)

#### KubernetesNodeNotReady (Critical)
```yaml
expr: kube_node_status_condition{condition="Ready",status="true"} == 0
```
- **目的**：检测 Kubernetes 节点不可用
- **依赖**：kube-state-metrics

#### KubernetesNodeHighCPU / HighMemory (Warning)
```yaml
expr: |
  (
    1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))) by (instance)
  ) * 100 > 80
```
- **目的**：检测节点级资源压力
- **技术实现**：通过空闲 CPU 时间计算使用率

### 2.6 安全告警 (security)

#### UnauthorizedAPIAccess (Warning)
```yaml
expr: increase(http_requests_total{job="wifi-densepose-app",status="401"}[5m]) > 10
```
- **目的**：检测暴力破解或令牌失效
- **技术实现**：使用 `increase()` 计算5分钟内401错误增量

#### SuspiciousActivity (Critical)
```yaml
expr: increase(http_requests_total{job="wifi-densepose-app",status="403"}[5m]) > 20
```
- **目的**：检测潜在的恶意访问尝试
- **阈值**：5分钟内超过20次403错误

#### CertificateExpiringSoon (Warning)
```yaml
expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 30
```
- **目的**：提前30天预警 SSL 证书过期
- **依赖**：Blackbox Exporter SSL 探测

### 2.7 业务告警 (business)

#### LowDataProcessingRate (Warning)
```yaml
expr: rate(wifi_densepose_data_processed_total[5m]) < 10
```
- **目的**：检测数据处理管道吞吐量下降
- **自定义指标**：`wifi_densepose_data_processed_total` 需应用代码暴露

#### ModelInferenceLatencyHigh (Warning)
```yaml
expr: |
  histogram_quantile(0.95,
    rate(wifi_densepose_model_inference_duration_seconds_bucket[5m])
  ) > 2
```
- **目的**：检测模型推理延迟异常
- **阈值**：P95 延迟超过2秒
- **关联团队**：ml（机器学习团队）

---

## 3. 具体技术实现

### 3.1 Prometheus 告警规则语法

#### 规则组结构
```yaml
groups:
  - name: <group_name>
    rules:
      - alert: <alert_name>
        expr: <promql_expression>
        for: <duration>
        labels:
          severity: <level>
          service: <service_name>
          team: <team_name>
        annotations:
          summary: <short_description>
          description: <detailed_description>
          runbook_url: <documentation_url>
```

#### 关键字段说明
| 字段 | 说明 |
|------|------|
| `for` | 告警持续触发时间（防止抖动） |
| `labels` | 用于告警路由和分组的元数据 |
| `annotations` | 告警通知中显示的详细信息 |
| `runbook_url` | 运维手册链接（当前指向虚构域名） |

### 3.2 PromQL 核心函数

#### rate() vs increase()
- `rate()`：计算每秒变化率，用于 counter 类型指标
- `increase()`：计算时间范围内的总增量

#### histogram_quantile()
```yaml
histogram_quantile(0.95, sum(rate(metric_bucket[5m])) by (le))
```
- 从直方图桶计算指定百分位数
- `le` 标签表示 bucket 上限（less than or equal）

### 3.3 标签匹配模式

#### 正则匹配
```yaml
status=~"5.."  # 匹配 5xx 状态码
namespace=~"wifi-densepose.*"  # 匹配命名空间前缀
```

#### 标签保留
```yaml
action: keep
regex: true  # 只保留匹配的标签
```

---

## 4. 关键代码路径与文件引用

### 4.1 应用指标暴露

#### 代码位置
| 文件 | 职责 |
|------|------|
| `v1/src/services/metrics.py` | 应用内部指标收集服务 |
| `v1/src/api/main.py` | FastAPI 应用，暴露 `/metrics` 端点 |
| `v1/src/tasks/monitoring.py` | 后台监控任务，收集系统指标 |

#### 指标生成代码示例
```python
# v1/src/services/metrics.py
class MetricsService:
    def increment_counter(self, name: str, value: float = 1.0):
        self._counters[name] += value
        if name in self._metrics:
            self._metrics[name].add_point(self._counters[name], labels)
```

### 4.2 Prometheus 配置关联

```yaml
# monitoring/prometheus-config.yml
rule_files:
  - "alerting-rules.yml"
  - "recording-rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

### 4.3 健康检查端点

```python
# v1/src/api/routers/health.py
@router.get("/health")
async def health_check(request: Request):
    # 返回组件健康状态
    # 与 ApplicationDown 告警关联
```

---

## 5. 依赖与外部交互

### 5.1 依赖组件

| 组件 | 版本/类型 | 用途 |
|------|-----------|------|
| Prometheus | 监控系统 | 执行告警规则，触发告警 |
| Alertmanager | 告警管理 | 接收告警，路由通知 |
| kube-state-metrics | K8s 指标 | 提供 Pod/Deployment 状态 |
| node-exporter | 节点指标 | 提供 CPU/内存/磁盘指标 |
| postgres_exporter | DB 指标 | 提供 PostgreSQL 指标 |
| redis_exporter | 缓存指标 | 提供 Redis 指标 |
| Blackbox Exporter | 黑盒探测 | SSL 证书过期检测 |
| cAdvisor | 容器指标 | 容器资源使用 |

### 5.2 指标来源矩阵

| 告警规则 | 指标来源 | Exporter |
|----------|----------|----------|
| ApplicationDown | up | Prometheus 自动生成 |
| HighErrorRate | http_requests_total | 应用代码暴露 |
| HighCPUUsage | container_cpu_usage_seconds_total | cAdvisor |
| PodCrashLooping | kube_pod_container_status_restarts_total | kube-state-metrics |
| DatabaseDown | pg_up | postgres_exporter |
| RedisDown | redis_up | redis_exporter |
| CertificateExpiringSoon | probe_ssl_earliest_cert_expiry | Blackbox Exporter |

### 5.3 通知路由

```yaml
# 标签路由示例
labels:
  severity: critical  # → PagerDuty/电话
  team: security      # → 安全团队 Slack
  service: database   # → DBA 邮件
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 虚构依赖
- **runbook_url** 指向 `https://docs.wifi-densepose.com/runbooks/*`，该域名不存在
- **影响**：告警触发时无法获取处理手册

#### 6.1.2 指标缺失
- `wifi_densepose_data_processed_total` 等自定义指标未在代码中找到实现
- **影响**：业务告警（LowDataProcessingRate 等）无法触发

#### 6.1.3 阈值硬编码
- 所有阈值（80%、5%、1秒等）直接写在配置中
- **影响**：不同环境（开发/生产）需要不同阈值时难以管理

#### 6.1.4 缺少 recording rules
- 复杂查询（如 error rate 计算）每次实时计算
- **影响**：Prometheus 查询性能开销

### 6.2 边界条件

#### 6.2.1 启动期告警抑制
- 应用启动时可能触发 HighErrorRate（瞬时错误率计算异常）
- **建议**：添加 `for: 5m` 或启动期抑制规则

#### 6.2.2 低流量场景
- LowRequestRate 在夜间低流量时可能误报
- **建议**：添加时间窗口限制或动态阈值

#### 6.2.3 多实例聚合
- 当前规则按实例聚合，可能掩盖单实例问题
- **建议**：添加实例级别告警

### 6.3 改进建议

#### 6.3.1 短期改进

1. **修复 runbook_url**
```yaml
annotations:
  runbook_url: "https://github.com/ruvnet/wifi-densepose/blob/main/docs/runbooks/{{ $labels.alert }}.md"
```

2. **添加抑制规则**
```yaml
# 维护期间抑制
inhibit_rules:
  - source_match:
      alertname: 'MaintenanceMode'
    target_match:
      severity: 'warning'
    equal: ['service']
```

3. **环境感知阈值**
```yaml
# 使用变量替代硬编码
expr: |
  (
    sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
    sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
  ) * 100 > {{ .Values.errorRateThreshold }}
```

#### 6.3.2 中期改进

1. **实现自定义指标**
```python
# 在 v1/src/services/pose_service.py 中添加
from prometheus_client import Counter, Histogram

wifi_densepose_data_processed_total = Counter(
    'wifi_densepose_data_processed_total',
    'Total CSI data points processed'
)

wifi_densepose_model_inference_duration_seconds = Histogram(
    'wifi_densepose_model_inference_duration_seconds',
    'Model inference latency'
)
```

2. **添加 SLO 告警**
```yaml
- alert: SLOErrorBudgetBurn
  expr: |
    (
      sum(rate(http_requests_total{status=~"5.."}[1h]))
      /
      sum(rate(http_requests_total[1h]))
    ) > (14.4 * 0.001)  # 99.9% SLO
```

3. **添加预测性告警**
```yaml
- alert: DiskSpacePredictedFull
  expr: |
    predict_linear(
      node_filesystem_free_bytes{mountpoint="/"}[6h],
      24 * 3600
    ) < 0
```

#### 6.3.3 长期改进

1. **集成 OpenTelemetry**
   - 将 Prometheus 指标迁移到 OTel 标准
   - 支持分布式追踪关联

2. **智能阈值**
   - 基于历史数据动态调整阈值
   - 使用 ML 检测异常模式

3. **混沌工程集成**
   - 告警规则与混沌实验联动验证
   - 确保告警在实际故障中有效

### 6.4 验证清单

- [ ] 所有 runbook_url 指向有效文档
- [ ] 自定义指标在应用代码中实现
- [ ] Alertmanager 配置完成并测试通知
- [ ] 告警抑制规则配置完成
- [ ] 告警分级（critical/warning）与响应流程匹配
- [ ] 生产环境阈值与开发环境分离
