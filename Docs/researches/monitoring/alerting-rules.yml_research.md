# alerting-rules.yml 研究文档

## 文件信息
- **路径**: `monitoring/alerting-rules.yml`
- **大小**: 15,899 bytes
- **格式**: YAML (Prometheus Alerting Rules)

---

## 一、场景与职责

### 1.1 核心职责
`alerting-rules.yml` 是 WiFi-DensePose 应用的 Prometheus 告警规则配置文件，定义了系统在不同层级（应用、基础设施、数据库、缓存、Kubernetes、安全、业务）的监控告警策略。该文件负责：

1. **异常检测**: 通过 PromQL 表达式持续评估系统指标，识别潜在问题
2. **告警分级**: 根据严重程度（critical/warning）区分告警优先级
3. **团队路由**: 通过标签将告警路由到相应团队（platform/security/product/ml）
4. **运维指导**: 提供 runbook 链接，指导运维人员处理问题

### 1.2 应用场景
- **生产环境监控**: 7x24 小时不间断监控 WiFi-DensePose 应用健康状态
- **故障预警**: 在系统崩溃前提前发现问题（如磁盘空间不足、内存泄漏）
- **安全监控**: 检测异常访问模式（未授权访问、可疑活动）
- **业务监控**: 监控数据处理速率、模型推理延迟等业务指标

---

## 二、功能点目的

### 2.1 告警组分类

| 告警组 | 规则数量 | 目的 |
|--------|----------|------|
| `wifi-densepose.application` | 5 | 监控应用层健康状态（可用性、错误率、响应时间、请求量） |
| `wifi-densepose.infrastructure` | 5 | 监控容器/基础设施资源（CPU、内存、Pod 状态、Deployment 健康） |
| `wifi-densepose.database` | 4 | 监控 PostgreSQL 数据库健康（连接数、慢查询、磁盘空间） |
| `wifi-densepose.redis` | 3 | 监控 Redis 缓存服务（可用性、内存、连接数） |
| `wifi-densepose.kubernetes` | 5 | 监控 K8s 集群健康（节点状态、资源使用、PVC 状态） |
| `wifi-densepose.security` | 3 | 监控安全事件（未授权访问、可疑活动、证书过期） |
| `wifi-densepose.business` | 3 | 监控业务指标（数据处理速率、错误率、模型延迟） |

### 2.2 告警严重程度分级

#### Critical（关键）
- **ApplicationDown**: 应用宕机超过 1 分钟
- **CriticalErrorRate**: 错误率超过 10% 持续 2 分钟
- **PodCrashLooping**: Pod 崩溃循环
- **DatabaseDown**: 数据库宕机
- **RedisDown**: Redis 宕机
- **KubernetesNodeNotReady**: K8s 节点不可用
- **SuspiciousActivity**: 可疑活动（403 错误激增）

#### Warning（警告）
- **HighErrorRate**: 错误率超过 5% 持续 5 分钟
- **HighResponseTime**: P95 响应时间超过 1 秒
- **HighCPUUsage**: CPU 使用率超过 80%
- **HighMemoryUsage**: 内存使用率超过 80%
- **CertificateExpiringSoon**: SSL 证书 30 天内过期

---

## 三、具体技术实现

### 3.1 关键 PromQL 表达式解析

#### 3.1.1 应用可用性监控
```yaml
expr: up{job="wifi-densepose-app"} == 0
for: 1m
```
- **逻辑**: 监控 `wifi-densepose-app` job 的实例是否可达
- **触发条件**: 实例 down 状态持续 1 分钟
- **指标来源**: Prometheus 通过 HTTP 探测 `/metrics` 端点

#### 3.1.2 错误率计算
```yaml
expr: |
  (
    sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
    sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
  ) * 100 > 5
for: 5m
```
- **分子**: 5xx 错误请求的速率（每秒）
- **分母**: 总请求速率
- **计算**: 错误百分比 = (5xx 请求数 / 总请求数) × 100
- **触发条件**: 错误率 > 5% 持续 5 分钟

#### 3.1.3 响应时间百分位
```yaml
expr: |
  histogram_quantile(0.95,
    sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)
  ) > 1
for: 5m
```
- **histogram_quantile**: 从直方图计算百分位数
- **0.95**: 第 95 百分位（95% 的请求响应时间低于此值）
- **触发条件**: P95 响应时间 > 1 秒

#### 3.1.4 容器 CPU 使用率
```yaml
expr: |
  (
    sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*",container!="POD"}[5m])) by (pod) /
    sum(container_spec_cpu_quota{namespace=~"wifi-densepose.*",container!="POD"} / container_spec_cpu_period{namespace=~"wifi-densepose.*",container!="POD"}) by (pod)
  ) * 100 > 80
```
- **分子**: 容器 CPU 使用时间的增长率（秒/秒 = 使用率）
- **分母**: CPU 配额 / 周期 = 分配的 CPU 核心数
- **计算**: CPU 使用率百分比

#### 3.1.5 数据库连接使用率
```yaml
expr: |
  (
    pg_stat_database_numbackends{datname="wifi_densepose"} /
    pg_settings_max_connections
  ) * 100 > 80
```
- **pg_stat_database_numbackends**: 当前活跃连接数
- **pg_settings_max_connections**: 最大允许连接数
- **触发条件**: 连接使用率 > 80%

### 3.2 告警标签体系

```yaml
labels:
  severity: critical|warning
  service: wifi-densepose|database|redis|kubernetes
  team: platform|security|product|ml
```

**标签用途**:
- `severity`: 决定告警通知渠道（critical → PagerDuty/SMS, warning → Slack/Email）
- `service`: 用于告警分组和抑制
- `team`: 路由到负责团队

### 3.3 告警注释规范

```yaml
annotations:
  summary: "简短描述"
  description: "详细描述，支持模板变量 {{ $value }} {{ $labels.instance }}"
  runbook_url: "https://docs.wifi-densepose.com/runbooks/xxx"
```

**模板变量**:
- `$value`: 触发告警的指标值
- `$labels.<name>`: 指标标签值（如 instance, pod, namespace）

---

## 四、关键代码路径与文件引用

### 4.1 指标来源代码

| 指标名称 | 来源文件 | 产生方式 |
|----------|----------|----------|
| `up` | Prometheus 自身探测 | HTTP probe |
| `http_requests_total` | `v1/src/api/main.py` | 中间件记录 |
| `http_request_duration_seconds_bucket` | `v1/src/api/main.py` | 中间件记录 |
| `wifi_densepose_data_processed_total` | `v1/src/tasks/monitoring.py` | 应用代码埋点 |
| `wifi_densepose_model_inference_duration_seconds_bucket` | `v1/src/services/pose_service.py` | 模型推理计时 |

### 4.2 应用指标埋点示例

**文件**: `v1/src/api/main.py` (lines 223-244)
```python
@app.middleware("http")
async def log_requests(request: Request, call_next):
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

### 4.3 监控任务实现

**文件**: `v1/src/tasks/monitoring.py`
- `SystemResourceMonitoring`: 收集系统资源指标
- `DatabaseMonitoring`: 收集数据库指标
- `ApplicationMonitoring`: 收集应用业务指标
- `PerformanceMonitoring`: 收集性能指标

### 4.4 配置关联

**文件**: `v1/src/config/settings.py` (lines 115-121)
```python
# Monitoring settings
metrics_enabled: bool = Field(default=True, description="Enable metrics collection")
health_check_interval: int = Field(default=30, description="Health check interval in seconds")
performance_monitoring: bool = Field(default=True, description="Enable performance monitoring")
monitoring_interval_seconds: int = Field(default=60, description="Monitoring task interval in seconds")
```

---

## 五、依赖与外部交互

### 5.1 上游依赖（指标来源）

```
┌─────────────────────────────────────────────────────────────────┐
│                      Metrics Sources                            │
├─────────────────────────────────────────────────────────────────┤
│  Application Metrics    │  v1/src/api/main.py                   │
│  System Metrics         │  node-exporter (host)                 │
│  Container Metrics      │  cAdvisor (kubelet)                   │
│  Kubernetes Metrics     │  kube-state-metrics                   │
│  PostgreSQL Metrics     │  postgres-exporter                    │
│  Redis Metrics          │  redis-exporter                       │
│  Blackbox Monitoring    │  blackbox-exporter                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Prometheus Server                            │
│              (monitoring/prometheus-config.yml)                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              Alerting Rules (this file)                         │
│                    PromQL Evaluation                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Alertmanager                                  │
│              (alertmanager:9093)                                │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 下游消费（告警接收）

| 组件 | 地址 | 用途 |
|------|------|------|
| Alertmanager | `alertmanager:9093` | 告警路由、去重、抑制、通知 |
| Grafana | N/A | 可视化告警状态 |
| Runbook Docs | `https://docs.wifi-densepose.com/runbooks/*` | 运维指导 |

### 5.3 依赖的 Exporter 配置

**文件**: `monitoring/prometheus-config.yml`
```yaml
# PostgreSQL Exporter
- job_name: 'postgres-exporter'
  kubernetes_sd_configs:
    - role: service
      namespaces:
        names:
          - wifi-densepose
          - wifi-densepose-staging

# Redis Exporter
- job_name: 'redis-exporter'
  kubernetes_sd_configs:
    - role: service
      namespaces:
        names:
          - wifi-densepose
          - wifi-densepose-staging
```

---

## 六、风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 指标缺失风险
| 告警规则 | 依赖指标 | 风险 |
|----------|----------|------|
| `LowDataProcessingRate` | `wifi_densepose_data_processed_total` | **指标不存在** - 应用代码未实现该指标 |
| `HighDataProcessingErrors` | `wifi_densepose_data_processing_errors_total` | **指标不存在** |
| `ModelInferenceLatencyHigh` | `wifi_densepose_model_inference_duration_seconds_bucket` | **指标不存在** |

**影响**: 这些业务告警规则永远不会触发，因为底层指标未被应用代码暴露。

#### 6.1.2 阈值合理性风险
| 告警 | 当前阈值 | 潜在问题 |
|------|----------|----------|
| `LowRequestRate` | < 1 req/s | 对于内部系统可能过于敏感 |
| `RedisHighConnections` | > 100 | 未考虑 Redis 配置的最大连接数 |
| `DatabaseSlowQueries` | > 300s | 与 `pg_stat_activity_max_tx_duration` 定义可能不匹配 |

#### 6.1.3 命名空间硬编码风险
```yaml
expr: pg_up == 0  # 未限制命名空间
```
- 如果多个环境共享 Prometheus，可能误报其他环境的 PostgreSQL 实例

### 6.2 边界条件

#### 6.2.1 评估间隔边界
- Prometheus 默认 `evaluation_interval: 15s`
- 告警 `for` 持续时间必须大于评估间隔
- 最短有效 `for` 为 15s（当前最小为 1m，符合要求）

#### 6.2.2 数据保留边界
- Prometheus 默认保留 15 天（与 `prometheus-config.yml` 中 `retention.time: 15d` 一致）
- 长期趋势分析需要配置 `remote_write`（已配置）

### 6.3 改进建议

#### 6.3.1 高优先级（立即实施）

1. **实现缺失的业务指标**
   ```python
   # 在 v1/src/tasks/monitoring.py 中添加
   from prometheus_client import Counter, Histogram
   
   wifi_densepose_data_processed_total = Counter(
       'wifi_densepose_data_processed_total',
       'Total CSI data points processed',
       ['status']
   )
   
   wifi_densepose_model_inference_duration_seconds = Histogram(
       'wifi_densepose_model_inference_duration_seconds',
       'Model inference latency',
       buckets=[0.1, 0.25, 0.5, 1, 2.5, 5, 10]
   )
   ```

2. **修复数据库告警命名空间限制**
   ```yaml
   - alert: DatabaseDown
     expr: pg_up{namespace=~"wifi-densepose.*"} == 0
   ```

3. **添加告警抑制规则**
   ```yaml
   # 当整个集群不可用时，抑制单个 Pod 告警
   - alert: HighCPUUsage
     expr: |
       (
         sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*",container!="POD"}[5m])) by (pod) /
         sum(container_spec_cpu_quota{namespace=~"wifi-densepose.*",container!="POD"} / container_spec_cpu_period{namespace=~"wifi-densepose.*",container!="POD"}) by (pod)
       ) * 100 > 80
     unless on() (
       kube_node_status_condition{condition="Ready",status="true"} == 0
     )
   ```

#### 6.3.2 中优先级（近期实施）

1. **添加 SLO 基于的告警**
   ```yaml
   # 基于错误预算的告警
   - alert: ErrorBudgetBurn
     expr: |
       (
         sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[1h]))
         /
         sum(rate(http_requests_total{job="wifi-densepose-app"}[1h]))
       ) > 14.4 * 0.001  # 99.9% SLO
   ```

2. **添加预测性告警**
   ```yaml
   # 磁盘空间将在 4 小时内耗尽
   - alert: DiskSpaceWillFillIn4Hours
     expr: predict_linear(node_filesystem_free_bytes{mountpoint="/var/lib/postgresql"}[1h], 4*3600) < 0
   ```

3. **添加多窗口告警**
   ```yaml
   # 使用不同时间窗口减少误报
   - alert: HighErrorRate
     expr: |
       (
         sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
         sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
       ) > 5
     for: 5m
     and
       (
         sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[1h])) /
         sum(rate(http_requests_total{job="wifi-densepose-app"}[1h]))
       ) > 5
   ```

#### 6.3.3 低优先级（长期规划）

1. **添加机器学习异常检测**
   - 使用 Prometheus Anomaly Detector 或类似工具
   - 自动学习正常模式，减少静态阈值告警

2. **添加混沌工程验证**
   - 定期触发测试告警，验证告警链路
   - 使用 LitmusChaos 等工具进行故障注入

3. **添加告警可观测性**
   - 记录告警触发频率、响应时间
   - 分析告警有效性（是否真实故障）

### 6.4 验证清单

- [ ] 确认所有引用的指标在应用代码中存在
- [ ] 验证 PromQL 表达式在 Prometheus 控制台可正常执行
- [ ] 测试告警通知渠道（Slack/PagerDuty/Email）
- [ ] 验证 runbook_url 链接可访问
- [ ] 确认告警阈值符合 SLO 要求
- [ ] 测试告警抑制和静默功能
