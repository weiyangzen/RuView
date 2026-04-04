# alerting-rules.yml 深度研究文档

## 1. 场景与职责

### 1.1 定位
`alerting-rules.yml` 是 WiFi-DensePose 系统的 Prometheus 告警规则配置文件，定义了系统运行时的监控告警策略。它是监控体系的核心组件，负责：
- 实时检测系统异常状态
- 触发分级告警（warning/critical）
- 指导运维人员通过 runbook 进行故障处理

### 1.2 适用场景
| 场景 | 描述 |
|------|------|
| 生产环境监控 | Kubernetes 集群中运行的 WiFi-DensePose 应用 |
| 基础设施监控 | 节点、Pod、数据库、Redis 等组件状态 |
| 安全监控 | 异常访问模式、证书过期检测 |
| 业务监控 | 数据处理速率、模型推理延迟等业务指标 |

### 1.3 告警分级体系
```yaml
severity: critical  # 需要立即响应，如服务完全不可用
severity: warning   # 需要关注，如资源使用率偏高
```

---

## 2. 功能点目的

### 2.1 应用层告警 (wifi-densepose.application)

| 告警名称 | 目的 | 触发条件 |
|----------|------|----------|
| `ApplicationDown` | 检测应用完全不可用 | `up{job="wifi-densepose-app"} == 0` 持续1分钟 |
| `HighErrorRate` | 发现异常错误率趋势 | 5xx错误率 > 5% 持续5分钟 |
| `CriticalErrorRate` | 严重错误率告警 | 5xx错误率 > 10% 持续2分钟 |
| `HighResponseTime` | 检测响应延迟问题 | P95响应时间 > 1秒 持续5分钟 |
| `LowRequestRate` | 检测流量异常下降 | 请求率 < 1 req/s 持续10分钟 |

### 2.2 基础设施告警 (wifi-densepose.infrastructure)

| 告警名称 | 目的 | 触发条件 |
|----------|------|----------|
| `HighCPUUsage` | 防止CPU资源耗尽 | Pod CPU使用率 > 80% 持续5分钟 |
| `HighMemoryUsage` | 防止内存溢出 | Pod 内存使用率 > 80% 持续5分钟 |
| `PodCrashLooping` | 检测Pod启动失败循环 | 重启率 > 0 持续5分钟 |
| `PodNotReady` | 检测Pod就绪状态异常 | Pod未就绪 持续5分钟 |
| `DeploymentReplicasMismatch` | 检测部署状态不一致 | 期望副本数 ≠ 可用副本数 持续10分钟 |

### 2.3 数据库告警 (wifi-densepose.database)

| 告警名称 | 目的 | 触发条件 |
|----------|------|----------|
| `DatabaseDown` | 检测PostgreSQL不可用 | `pg_up == 0` 持续1分钟 |
| `HighDatabaseConnections` | 防止连接池耗尽 | 连接使用率 > 80% 持续5分钟 |
| `DatabaseSlowQueries` | 检测慢查询问题 | 最长事务 > 300秒 持续2分钟 |
| `DatabaseDiskSpaceHigh` | 防止磁盘空间耗尽 | 磁盘使用率 > 85% 持续5分钟 |

### 2.4 Redis告警 (wifi-densepose.redis)

| 告警名称 | 目的 | 触发条件 |
|----------|------|----------|
| `RedisDown` | 检测Redis不可用 | `redis_up == 0` 持续1分钟 |
| `RedisHighMemoryUsage` | 防止Redis内存溢出 | 内存使用率 > 80% 持续5分钟 |
| `RedisHighConnections` | 检测连接数异常 | 连接数 > 100 持续5分钟 |

### 2.5 Kubernetes集群告警 (wifi-densepose.kubernetes)

| 告警名称 | 目的 | 触发条件 |
|----------|------|----------|
| `KubernetesNodeNotReady` | 检测节点故障 | 节点NotReady 持续5分钟 |
| `KubernetesNodeHighCPU` | 节点级CPU监控 | 节点CPU使用率 > 80% 持续5分钟 |
| `KubernetesNodeHighMemory` | 节点级内存监控 | 节点内存使用率 > 85% 持续5分钟 |
| `KubernetesNodeDiskSpaceHigh` | 节点磁盘监控 | 节点磁盘使用率 > 85% 持续5分钟 |
| `KubernetesPersistentVolumeClaimPending` | 检测PVC挂起 | PVC处于Pending状态 持续5分钟 |

### 2.6 安全告警 (wifi-densepose.security)

| 告警名称 | 目的 | 触发条件 |
|----------|------|----------|
| `UnauthorizedAPIAccess` | 检测暴力破解尝试 | 401错误增长 > 10次/5分钟 |
| `SuspiciousActivity` | 检测可疑访问模式 | 403错误增长 > 20次/5分钟 |
| `CertificateExpiringSoon` | SSL证书过期预警 | 证书将在30天内过期 |

### 2.7 业务逻辑告警 (wifi-densepose.business)

| 告警名称 | 目的 | 触发条件 |
|----------|------|----------|
| `LowDataProcessingRate` | 检测数据处理异常 | 处理速率 < 10 items/s 持续10分钟 |
| `HighDataProcessingErrors` | 检测数据处理错误 | 错误率 > 5% 持续5分钟 |
| `ModelInferenceLatencyHigh` | 检测模型推理延迟 | P95推理延迟 > 2秒 持续5分钟 |

---

## 3. 具体技术实现

### 3.1 Prometheus 告警规则语法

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
          runbook_url: <runbook_link>
```

### 3.2 关键 PromQL 表达式解析

#### 3.2.1 错误率计算
```yaml
expr: |
  (
    sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
    sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
  ) * 100 > 5
```
- 使用 `rate()` 计算5分钟内的请求速率
- `status=~"5.."` 正则匹配所有5xx状态码
- 百分比形式输出，便于设置阈值

#### 3.2.2 分位数延迟计算
```yaml
expr: |
  histogram_quantile(0.95,
    sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)
  ) > 1
```
- `histogram_quantile(0.95, ...)` 计算95分位数
- `by (le)` 按直方图桶边界分组
- 适用于评估尾部延迟

#### 3.2.3 CPU使用率计算
```yaml
expr: |
  (
    sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*",container!="POD"}[5m])) by (pod) /
    sum(container_spec_cpu_quota / container_spec_cpu_period) by (pod)
  ) * 100 > 80
```
- 使用 `container_cpu_usage_seconds_total` 计算CPU时间
- 除以配额计算实际使用率百分比
- `namespace=~"wifi-densepose.*"` 匹配所有相关命名空间

### 3.3 标签与路由

```yaml
labels:
  severity: critical|warning
  service: wifi-densepose|database|redis|kubernetes
  team: platform|security|product|ml
```

标签用于：
- **告警路由**：根据 `team` 路由到不同值班团队
- **抑制策略**：critical 告警抑制 warning 告警
- **分组聚合**：按 service/severity 分组通知

### 3.4 Runbook 集成

每个告警都关联了 runbook URL：
```yaml
runbook_url: "https://docs.wifi-densepose.com/runbooks/<alert-name>"
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置文件引用链

```
prometheus-config.yml
├── rule_files:
│   ├── "alerting-rules.yml"      # 本文件
│   └── "recording-rules.yml"     # 记录规则（未在仓库中提供）
```

### 4.2 应用指标暴露点

#### Python API (v1/src/api/main.py)
```python
# 行358-376: 应用指标端点
if settings.metrics_enabled:
    @app.get(f"{settings.api_prefix}/metrics")
    async def api_metrics(request: Request):
        metrics = {
            "connections": await connection_manager.get_metrics(),
            "streaming": await pose_stream_handler.get_performance_metrics()
        }
        return metrics
```

#### 应用启动状态暴露
```python
# 行8-9: up指标通过Prometheus的kubernetes-pods job自动发现
# 依赖Pod注解: prometheus.io/scrape: "true"
```

### 4.3 监控部署配置

#### deploy.sh (行128-159)
```bash
deploy_monitoring() {
    # 部署 Prometheus + Grafana
    helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
        --namespace monitoring \
        --values monitoring/prometheus-values.yaml \
        --wait
    
    # 部署Grafana dashboard
    kubectl create configmap grafana-dashboard \
        --from-file=monitoring/grafana-dashboard.json \
        --namespace monitoring
}
```

### 4.4 指标数据源

| 指标 | 数据源 | 采集方式 |
|------|--------|----------|
| `up` | Prometheus | 内置探活 |
| `http_requests_total` | Application | Prometheus client library |
| `http_request_duration_seconds_bucket` | Application | Prometheus histogram |
| `container_*` | cAdvisor | Kubernetes SD |
| `kube_*` | kube-state-metrics | Kubernetes SD |
| `pg_*` | postgres-exporter | Service discovery |
| `redis_*` | redis-exporter | Service discovery |
| `node_*` | node-exporter | Kubernetes SD |

---

## 5. 依赖与外部交互

### 5.1 依赖组件

```
alerting-rules.yml
├── Prometheus Server          # 规则评估引擎
│   └── kubernetes_sd_configs  # K8s服务发现
├── Alertmanager               # 告警路由与通知
│   └── 配置于 prometheus-config.yml 行12-16
├── Grafana                    # 可视化与告警展示
│   └── grafana-dashboard.json
└── 各类 Exporter              # 指标采集
    ├── postgres-exporter
    ├── redis-exporter
    ├── node-exporter
    └── kube-state-metrics
```

### 5.2 外部系统交互

| 系统 | 交互方式 | 用途 |
|------|----------|------|
| Kubernetes API | Service Account | Pod/Node/Deployment状态 |
| PostgreSQL | Exporter | 数据库监控 |
| Redis | Exporter | 缓存监控 |
| Alertmanager | HTTP | 告警通知 |
| Runbook Docs | URL | 故障处理指南 |

### 5.3 命名空间约定

```yaml
# 监控目标命名空间
namespace=~"wifi-densepose.*"    # 应用命名空间
namespace=~"wifi-densepose"      # 生产环境
namespace=~"wifi-densepose-staging"  # 预发环境
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 规则文件缺失
```yaml
# prometheus-config.yml 行19-22
rule_files:
  - "alerting-rules.yml"      # ✓ 存在
  - "recording-rules.yml"     # ✗ 仓库中不存在
```
**风险**：Prometheus启动时会报错，但会继续运行。

#### 6.1.2 Runbook URL 不可达
所有 runbook_url 指向 `https://docs.wifi-densepose.com/runbooks/...`，该域名可能未实际部署。

#### 6.1.3 业务指标依赖未实现的指标
```yaml
# 行369-379
- alert: LowDataProcessingRate
  expr: rate(wifi_densepose_data_processed_total[5m]) < 10
```
`wifi_densepose_data_processed_total` 是自定义业务指标，需要应用代码显式暴露。

### 6.2 边界条件

| 边界场景 | 当前处理 | 潜在问题 |
|----------|----------|----------|
| 新部署启动期 | `for: 1m` | 启动慢的应用可能误告警 |
| 流量低谷期 | `LowRequestRate` | 夜间低流量可能误触发 |
| 滚动更新 | `DeploymentReplicasMismatch` | 正常更新期间可能告警 |
| 单节点故障 | `KubernetesNodeNotReady` | 多节点集群中可能过度告警 |

### 6.3 改进建议

#### 6.3.1 增加抑制规则
```yaml
# 建议添加：部署期间抑制副本数告警
inhibit_rules:
  - source_match:
      alertname: DeploymentRollingUpdate
    target_match:
      alertname: DeploymentReplicasMismatch
    equal:
      - deployment
      - namespace
```

#### 6.3.2 增加时间窗口限制
```yaml
# 避免夜间低流量误告警
expr: |
  (
    sum(rate(http_requests_total{job="wifi-densepose-app"}[5m])) < 1
    and
    hour() >= 8 < 22  # 仅工作时间告警
  )
```

#### 6.3.3 自定义业务指标实现
在应用代码中添加 Prometheus Counter：
```python
from prometheus_client import Counter

# 在 v1/src/api/main.py 中添加
data_processed_total = Counter(
    'wifi_densepose_data_processed_total',
    'Total number of data items processed',
    ['status']  # status: success|error
)
```

#### 6.3.4 增加SLO-based告警
```yaml
# 建议添加：基于SLO的错误预算告警
- alert: ErrorBudgetBurn
  expr: |
    (
      sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[1h]))
      /
      sum(rate(http_requests_total{job="wifi-densepose-app"}[1h]))
    ) > 0.001  # 0.1% SLO
```

#### 6.3.5 创建缺失的 recording-rules.yml
```yaml
# monitoring/recording-rules.yml 建议内容
groups:
  - name: wifi-densepose.rules
    rules:
      - record: job:http_requests_total:rate5m
        expr: sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
      
      - record: job:http_errors_total:rate5m
        expr: sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m]))
```

### 6.4 验证清单

- [ ] 确认所有 runbook_url 可访问
- [ ] 创建 recording-rules.yml 文件
- [ ] 在应用代码中暴露业务自定义指标
- [ ] 配置 Alertmanager 路由规则
- [ ] 测试告警触发与恢复流程
- [ ] 设置告警通知渠道（PagerDuty/Slack/邮件）
