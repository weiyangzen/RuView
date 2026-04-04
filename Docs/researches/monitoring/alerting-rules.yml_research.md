# alerting-rules.yml 深度研究文档

## 文件信息
- **路径**: `/home/sansha/Github/RuView/monitoring/alerting-rules.yml`
- **大小**: 15,899 bytes
- **格式**: YAML (Prometheus Alerting Rules)

---

## 1. 场景与职责

### 1.1 核心定位
`alerting-rules.yml` 是 WiFi-DensePose 系统的 Prometheus 告警规则配置文件，定义了 7 大类共 25 条告警规则，覆盖从应用层到基础设施层的全方位监控告警体系。

### 1.2 应用场景
- **生产环境监控**: 在 Kubernetes 集群中运行的 WiFi-DensePose 应用实时监控
- **SRE 运维支持**: 为平台团队提供自动化的故障检测和通知机制
- **业务连续性保障**: 通过分级告警（warning/critical）确保关键问题优先处理
- **安全事件响应**: 检测未授权访问和可疑活动

### 1.3 告警分层架构
```
┌─────────────────────────────────────────────────────────────┐
│                    Alerting Rules Hierarchy                  │
├─────────────────────────────────────────────────────────────┤
│  Layer 1: Application (wifi-densepose.application)          │
│           - 应用健康、错误率、响应时间、请求量                │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: Infrastructure (wifi-densepose.infrastructure)    │
│           - CPU、内存、Pod 状态、部署副本                     │
├─────────────────────────────────────────────────────────────┤
│  Layer 3: Database (wifi-densepose.database)                │
│           - PostgreSQL 连接、慢查询、磁盘空间                 │
├─────────────────────────────────────────────────────────────┤
│  Layer 4: Redis (wifi-densepose.redis)                      │
│           - Redis 可用性、内存、连接数                        │
├─────────────────────────────────────────────────────────────┤
│  Layer 5: Kubernetes (wifi-densepose.kubernetes)            │
│           - 节点状态、资源使用、PVC 状态                      │
├─────────────────────────────────────────────────────────────┤
│  Layer 6: Security (wifi-densepose.security)                │
│           - 未授权访问、可疑活动、证书过期                    │
├─────────────────────────────────────────────────────────────┤
│  Layer 7: Business (wifi-densepose.business)                │
│           - 数据处理速率、错误率、模型推理延迟                │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 应用层告警 (wifi-densepose.application)

| 告警名称 | 严重级别 | 触发条件 | 目的 |
|---------|---------|---------|------|
| `ApplicationDown` | critical | up{job="wifi-densepose-app"} == 0 | 检测应用完全不可用 |
| `HighErrorRate` | warning | 5xx 错误率 > 5% 持续 5 分钟 | 早期发现服务质量下降 |
| `CriticalErrorRate` | critical | 5xx 错误率 > 10% 持续 2 分钟 | 紧急故障响应 |
| `HighResponseTime` | warning | P95 响应时间 > 1s 持续 5 分钟 | 性能退化检测 |
| `LowRequestRate` | warning | 请求率 < 1 req/s 持续 10 分钟 | 流量异常检测 |

**关键 PromQL 解析**:
```promql
# 错误率计算 - 使用 rate() 计算每秒速率，5 分钟窗口
(
  sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
  sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
) * 100 > 5

# P95 响应时间 - 使用 histogram_quantile 计算百分位数
histogram_quantile(0.95,
  sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)
) > 1
```

### 2.2 基础设施告警 (wifi-densepose.infrastructure)

| 告警名称 | 严重级别 | 触发条件 | 目的 |
|---------|---------|---------|------|
| `HighCPUUsage` | warning | Pod CPU 使用率 > 80% | 资源瓶颈预警 |
| `HighMemoryUsage` | warning | Pod 内存使用率 > 80% | 内存不足预警 |
| `PodCrashLooping` | critical | Pod 重启率 > 0 持续 5 分钟 | 容器稳定性问题 |
| `PodNotReady` | warning | Pod 未就绪持续 5 分钟 | 服务就绪性问题 |
| `DeploymentReplicasMismatch` | warning | 期望副本数 ≠ 可用副本数 | 扩缩容异常 |

**容器指标计算逻辑**:
```promql
# CPU 使用率计算 - 比较实际使用与配额
(
  sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*",container!="POD"}[5m])) by (pod) /
  sum(container_spec_cpu_quota / container_spec_cpu_period) by (pod)
) * 100 > 80

# 内存使用率计算
(
  sum(container_memory_working_set_bytes) by (pod) /
  sum(container_spec_memory_limit_bytes) by (pod)
) * 100 > 80
```

### 2.3 数据库告警 (wifi-densepose.database)

| 告警名称 | 严重级别 | 触发条件 | 目的 |
|---------|---------|---------|------|
| `DatabaseDown` | critical | pg_up == 0 | PostgreSQL 可用性 |
| `HighDatabaseConnections` | warning | 连接使用率 > 80% | 连接池耗尽预警 |
| `DatabaseSlowQueries` | warning | 最慢查询 > 300s | 查询性能问题 |
| `DatabaseDiskSpaceHigh` | warning | 磁盘使用率 > 85% | 存储空间预警 |

**数据库指标来源**:
- `pg_up`: postgres_exporter 提供的基本健康指标
- `pg_stat_database_numbackends`: 活动连接数
- `pg_stat_activity_max_tx_duration`: 最长事务时间
- `node_filesystem_*`: 节点级磁盘指标

### 2.4 Redis 告警 (wifi-densepose.redis)

| 告警名称 | 严重级别 | 触发条件 | 目的 |
|---------|---------|---------|------|
| `RedisDown` | critical | redis_up == 0 | Redis 可用性 |
| `RedisHighMemoryUsage` | warning | 内存使用率 > 80% | 内存上限预警 |
| `RedisHighConnections` | warning | 连接数 > 100 | 连接数异常 |

### 2.5 Kubernetes 集群告警 (wifi-densepose.kubernetes)

| 告警名称 | 严重级别 | 触发条件 | 目的 |
|---------|---------|---------|------|
| `KubernetesNodeNotReady` | critical | 节点 NotReady 持续 5 分钟 | 节点故障 |
| `KubernetesNodeHighCPU` | warning | 节点 CPU > 80% | 节点资源压力 |
| `KubernetesNodeHighMemory` | warning | 节点内存 > 85% | 节点内存压力 |
| `KubernetesNodeDiskSpaceHigh` | warning | 节点磁盘 > 85% | 节点磁盘压力 |
| `KubernetesPersistentVolumeClaimPending` | warning | PVC Pending 持续 5 分钟 | 存储供给问题 |

### 2.6 安全告警 (wifi-densepose.security)

| 告警名称 | 严重级别 | 触发条件 | 目的 |
|---------|---------|---------|------|
| `UnauthorizedAPIAccess` | warning | 401 错误增长 > 10/5min | 未授权访问尝试 |
| `SuspiciousActivity` | critical | 403 错误增长 > 20/5min | 可疑活动/攻击 |
| `CertificateExpiringSoon` | warning | SSL 证书 < 30 天过期 | 证书续期提醒 |

**安全指标计算**:
```promql
# 未授权访问检测 - 使用 increase() 计算增量
increase(http_requests_total{job="wifi-densepose-app",status="401"}[5m]) > 10

# 证书过期检测 - 计算剩余天数
(probe_ssl_earliest_cert_expiry - time()) / 86400 < 30
```

### 2.7 业务逻辑告警 (wifi-densepose.business)

| 告警名称 | 严重级别 | 触发条件 | 目的 |
|---------|---------|---------|------|
| `LowDataProcessingRate` | warning | 数据处理率 < 10 items/s | 业务吞吐量下降 |
| `HighDataProcessingErrors` | warning | 处理错误率 > 5% | 数据质量问题 |
| `ModelInferenceLatencyHigh` | warning | 模型推理 P95 > 2s | AI 性能退化 |

**业务指标来源**:
- `wifi_densepose_data_processed_total`: 应用自定义指标（需在代码中实现）
- `wifi_densepose_data_processing_errors_total`: 错误计数器
- `wifi_densepose_model_inference_duration_seconds_bucket`: 推理延迟直方图

---

## 3. 具体技术实现

### 3.1 告警规则数据结构

```yaml
groups:
  - name: <group_name>           # 告警组名称，用于组织相关告警
    rules:
      - alert: <alert_name>      # 告警规则名称
        expr: <promql_expr>      # PromQL 表达式
        for: <duration>          # 持续触发时间（防止抖动）
        labels:                  # 告警标签（用于路由和分组）
          severity: <level>      # critical/warning
          service: <svc_name>    # 服务标识
          team: <team_name>      # 负责团队
        annotations:             # 告警详情
          summary: <short_desc>  # 简短描述
          description: <detail>  # 详细描述（支持模板变量）
          runbook_url: <url>     # 运维手册链接
```

### 3.2 标签系统与告警路由

**标签设计**:
- `severity`: 严重级别 (critical/warning)
- `service`: 服务归属 (wifi-densepose/database/redis/kubernetes)
- `team`: 负责团队 (platform/security/product/ml)

**路由策略示例**:
```yaml
# Alertmanager 配置中可基于这些标签路由
route:
  group_by: ['alertname', 'service']
  receiver: 'default'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty-critical'
    - match:
        team: security
      receiver: 'security-team'
    - match:
        team: ml
      receiver: 'ml-team'
```

### 3.3 PromQL 技术要点

**1. 速率计算 (rate/increase)**:
```promql
# rate: 计算每秒变化率，适用于 counter 类型
rate(http_requests_total[5m])

# increase: 计算时间范围内的总增量
increase(http_requests_total[5m])
```

**2. 百分位数计算 (histogram_quantile)**:
```promql
# 计算 P95 响应时间
histogram_quantile(0.95,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
)
```

**3. 正则匹配**:
```promql
# 匹配所有 5xx 状态码
status=~"5.."

# 匹配多个命名空间
namespace=~"wifi-densepose.*"
```

**4. 聚合操作**:
```promql
# 按 pod 分组求和
sum(...) by (pod)

# 跨维度聚合
sum(rate(...)) / sum(rate(...))
```

### 3.4 告警抑制与依赖

**隐式依赖关系**:
```
ApplicationDown (critical)
    └── 可能由以下问题导致:
        ├── PodCrashLooping (critical)
        ├── DatabaseDown (critical)
        └── RedisDown (critical)
```

**建议的抑制规则** (需在 Alertmanager 中配置):
```yaml
inhibit_rules:
  # 当节点不可用时，抑制该节点上所有 Pod 的告警
  - source_match:
      alertname: 'KubernetesNodeNotReady'
    target_match_re:
      pod: '.+'
    equal: ['node']
  
  # 当应用不可用时，抑制应用级别的性能告警
  - source_match:
      alertname: 'ApplicationDown'
    target_match_re:
      alertname: '(HighErrorRate|HighResponseTime|LowRequestRate)'
```

---

## 4. 关键代码路径与文件引用

### 4.1 应用指标暴露代码

**文件**: `v1/src/api/main.py` (第 223-244 行)
```python
@app.middleware("http")
async def log_requests(request: Request, call_next):
    """Log all requests."""
    start_time = asyncio.get_event_loop().time()
    response = await call_next(request)
    process_time = asyncio.get_event_loop().time() - start_time
    
    logger.info(
        f"{request.method} {request.url.path} - "
        f"Status: {response.status_code} - "
        f"Time: {process_time:.3f}s"
    )
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

**说明**: 应用需要暴露 `http_requests_total` 和 `http_request_duration_seconds_bucket` 指标供 Prometheus 采集。

### 4.2 业务指标实现位置

**文件**: `v1/src/services/pose_service.py` (第 463-476 行)
```python
async def get_metrics(self) -> Dict[str, Any]:
    """Get service metrics."""
    return {
        "pose_service": {
            "total_processed": self.stats["total_processed"],
            "successful_detections": self.stats["successful_detections"],
            # ...
        }
    }
```

**文件**: `v1/src/tasks/monitoring.py` (第 627-772 行)
- 实现了 `MonitoringManager` 类，负责收集系统、数据库、应用、性能四类监控指标
- 指标存储到 PostgreSQL 的 `SystemMetric` 表中

### 4.3 监控配置引用链

```
monitoring/alerting-rules.yml
    ↑ 被引用
monitoring/prometheus-config.yml (第 20 行)
    rule_files:
      - "alerting-rules.yml"
      - "recording-rules.yml"

    ↑ 被加载
Prometheus Server (Kubernetes ConfigMap/Volume Mount)

    ↑ 评估告警
Alertmanager (第 12-16 行配置)
    alerting:
      alertmanagers:
        - static_configs:
            - targets:
              - alertmanager:9093
```

### 4.4 相关文件清单

| 文件路径 | 作用 | 关联方式 |
|---------|------|---------|
| `monitoring/prometheus-config.yml` | Prometheus 主配置 | 通过 `rule_files` 引用本文件 |
| `monitoring/grafana-dashboard.json` | 可视化仪表板 | 使用相同指标名称 |
| `v1/src/services/metrics.py` | 应用指标服务 | 需实现对应指标暴露 |
| `v1/src/tasks/monitoring.py` | 监控任务 | 收集并存储指标数据 |
| `v1/src/api/main.py` | API 主应用 | HTTP 指标中间件 |

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 系统 | 用途 | 配置位置 |
|-----|------|---------|
| Prometheus | 指标采集与告警评估 | `prometheus-config.yml` |
| Alertmanager | 告警路由与通知 | `prometheus-config.yml` 第 12-16 行 |
| Kubernetes | 容器/Pod/节点指标 | kube-state-metrics, cAdvisor |
| PostgreSQL | 应用数据库指标 | postgres_exporter |
| Redis | 缓存指标 | redis_exporter |
| Blackbox Exporter | SSL 证书监控 | `prometheus-config.yml` 第 217-233 行 |

### 5.2 指标来源矩阵

| 指标前缀 | 来源 | Exporter |
|---------|------|---------|
| `http_requests_*` | 应用代码 | 应用自身 `/metrics` 端点 |
| `up` | Prometheus | 内置探针 |
| `container_*` | Kubernetes | cAdvisor |
| `kube_*` | Kubernetes | kube-state-metrics |
| `pg_*` | PostgreSQL | postgres_exporter |
| `redis_*` | Redis | redis_exporter |
| `node_*` | 操作系统 | node_exporter |
| `wifi_densepose_*` | 应用代码 | 应用自身 (需实现) |

### 5.3 命名空间约定

```yaml
# Kubernetes 命名空间监控范围
namespaces:
  - wifi-densepose        # 生产环境
  - wifi-densepose-staging # 预发环境
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

**1. 业务指标未实现风险 (HIGH)**
```yaml
# 以下指标在告警规则中定义，但应用代码中未见实现:
- wifi_densepose_data_processed_total
- wifi_densepose_data_processing_errors_total
- wifi_densepose_model_inference_duration_seconds_bucket
```
**影响**: Business 层告警永远不会触发。
**解决**: 在 `v1/src/services/metrics.py` 或 `v1/src/tasks/monitoring.py` 中实现这些指标。

**2. 阈值可能过于敏感**
- `HighErrorRate`: 5% 错误率在某些场景下可能过于严格
- `HighResponseTime`: 1s P95 对于 AI 推理服务可能过低

**3. 缺少告警抑制配置**
- 当前只有告警规则，没有抑制规则
- 可能导致告警风暴（如节点故障时所有 Pod 都告警）

**4. Runbook URL 不可达**
- 所有告警指向 `https://docs.wifi-densepose.com/runbooks/*`
- 该域名可能不存在，需要替换为实际文档地址

### 6.2 边界条件

**1. 时间窗口边界**
```promql
# for: 1m 的告警可能在 Prometheus 重启后丢失状态
# for: 10m 的告警可能延迟发现严重问题
```

**2. 指标缺失边界**
- 如果某个指标从未被采集（如业务指标），告警静默失败
- 建议添加 `absent()` 告警检测指标缺失

**3. 标签基数边界**
- `by (pod)` 聚合在 Pod 数量很多时可能导致高基数
- 建议限制标签组合数量

### 6.3 改进建议

**1. 添加指标缺失告警**
```yaml
- alert: BusinessMetricsMissing
  expr: absent(wifi_densepose_data_processed_total)
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "Business metrics are not being reported"
```

**2. 优化阈值配置**
```yaml
# 建议将阈值提取为可配置变量
- alert: HighErrorRate
  expr: |
    (
      sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
      sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
    ) * 100 > {{ $values.error_rate_threshold | default 5 }}
```

**3. 添加 SLO 基于的告警**
```yaml
# 基于错误预算的告警
- alert: ErrorBudgetBurn
  expr: |
    (
      sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[1h])) /
      sum(rate(http_requests_total{job="wifi-densepose-app"}[1h]))
    ) > (1 - 0.999) * 14.4  # 2% 错误预算在 1 小时内耗尽
```

**4. 改进标签一致性**
```yaml
# 统一所有告警使用 namespace 标签
labels:
  namespace: {{ $labels.kubernetes_namespace | default "unknown" }}
```

**5. 添加测试验证**
```bash
# 使用 promtool 验证规则
promtool check rules monitoring/alerting-rules.yml

# 单元测试告警表达式
promtool test rules monitoring/alerting-tests.yml
```

### 6.4 实施优先级

| 优先级 | 改进项 | 工作量 | 影响 |
|-------|-------|-------|------|
| P0 | 实现业务指标暴露 | 1-2 天 | 高 |
| P1 | 添加 Alertmanager 抑制规则 | 0.5 天 | 高 |
| P1 | 修正 Runbook URL | 0.5 天 | 中 |
| P2 | 优化告警阈值 | 0.5 天 | 中 |
| P2 | 添加指标缺失检测 | 0.5 天 | 中 |
| P3 | SLO 错误预算告警 | 2-3 天 | 低 |

---

## 7. 总结

`alerting-rules.yml` 是一个结构完整、覆盖全面的告警规则配置文件，体现了云原生应用监控的最佳实践。其 7 层告警架构能够有效支撑 WiFi-DensePose 系统的运维需求。

**主要优点**:
- 分层清晰，覆盖全面
- 使用标准的 PromQL 表达式
- 标签系统完善，便于路由
- 包含业务层监控

**主要不足**:
- 部分业务指标尚未在代码中实现
- 缺少告警抑制配置
- 阈值可能需要根据实际负载调整

**建议后续行动**:
1. 在应用代码中实现 `wifi_densepose_*` 系列指标
2. 配置 Alertmanager 抑制规则
3. 根据生产环境实际负载调整阈值
4. 建立 Runbook 文档站点
