# Alerting Rules 配置研究文档

## 文件信息
- **文件路径**: `monitoring/alerting-rules.yml`
- **文件大小**: 15,899 bytes
- **文件类型**: Prometheus Alerting Rules (YAML)

---

## 一、场景与职责

### 1.1 使用场景

`alerting-rules.yml` 是 WiFi-DensePose 应用的 Prometheus 告警规则配置文件，用于定义系统监控告警策略。该文件在以下场景发挥作用：

1. **生产环境监控**: 在 Kubernetes 集群中部署时，Prometheus 加载此文件进行持续监控
2. **多层级告警**: 覆盖应用层、基础设施层、数据库层、缓存层、Kubernetes 集群层、安全层和业务逻辑层
3. **故障快速响应**: 通过分级告警（warning/critical）实现故障的早期发现和快速响应
4. **SRE 运维支持**: 为平台团队、安全团队、产品团队、ML 团队提供各自领域的监控告警

### 1.2 核心职责

- **健康状态监测**: 监测应用和基础设施的健康状态
- **性能阈值告警**: 当关键指标超过预设阈值时触发告警
- **故障自动发现**: 自动检测服务宕机、Pod 崩溃、资源耗尽等问题
- **安全事件告警**: 监测异常访问模式和潜在安全威胁
- **业务指标监控**: 监控数据处理速率、模型推理延迟等业务关键指标

---

## 二、功能点目的

### 2.1 告警分组设计

| 分组名称 | 告警数量 | 负责团队 | 监控范围 |
|---------|---------|---------|---------|
| `wifi-densepose.application` | 5 | platform | 应用健康、HTTP 错误率、响应时间 |
| `wifi-densepose.infrastructure` | 5 | platform | CPU、内存、Pod 状态、Deployment |
| `wifi-densepose.database` | 4 | platform | PostgreSQL 连接数、慢查询、磁盘空间 |
| `wifi-densepose.redis` | 3 | platform | Redis 可用性、内存、连接数 |
| `wifi-densepose.kubernetes` | 5 | platform | 节点状态、资源使用、PVC |
| `wifi-densepose.security` | 3 | security/platform | 未授权访问、可疑活动、证书过期 |
| `wifi-densepose.business` | 3 | product/ml | 数据处理速率、错误率、模型延迟 |

### 2.2 告警级别定义

```yaml
severity: critical  # 关键告警 - 需要立即响应
severity: warning   # 警告告警 - 需要关注但非紧急
```

### 2.3 各功能点详细说明

#### 2.3.1 应用层告警 (Application)

| 告警名称 | 触发条件 | 持续时间 | 目的 |
|---------|---------|---------|------|
| `ApplicationDown` | `up{job="wifi-densepose-app"} == 0` | 1m | 检测应用完全不可用 |
| `HighErrorRate` | 5xx 错误率 > 5% | 5m | 检测高错误率 |
| `CriticalErrorRate` | 5xx 错误率 > 10% | 2m | 检测严重错误率 |
| `HighResponseTime` | P95 响应时间 > 1s | 5m | 检测响应延迟问题 |
| `LowRequestRate` | 请求率 < 1 req/s | 10m | 检测流量异常下降 |

#### 2.3.2 基础设施层告警 (Infrastructure)

| 告警名称 | 触发条件 | 持续时间 | 目的 |
|---------|---------|---------|------|
| `HighCPUUsage` | Pod CPU > 80% | 5m | 检测 CPU 资源压力 |
| `HighMemoryUsage` | Pod 内存 > 80% | 5m | 检测内存资源压力 |
| `PodCrashLooping` | Pod 重启率 > 0 | 5m | 检测 Pod 崩溃循环 |
| `PodNotReady` | Pod 未就绪 | 5m | 检测 Pod 就绪状态异常 |
| `DeploymentReplicasMismatch` | 期望/实际副本数不匹配 | 10m | 检测 Deployment 异常 |

#### 2.3.3 数据库层告警 (Database)

| 告警名称 | 触发条件 | 持续时间 | 目的 |
|---------|---------|---------|------|
| `DatabaseDown` | `pg_up == 0` | 1m | 检测 PostgreSQL 不可用 |
| `HighDatabaseConnections` | 连接数使用率 > 80% | 5m | 检测连接池耗尽风险 |
| `DatabaseSlowQueries` | 最长查询 > 300s | 2m | 检测慢查询问题 |
| `DatabaseDiskSpaceHigh` | 磁盘使用率 > 85% | 5m | 检测磁盘空间不足 |

#### 2.3.4 Redis 层告警

| 告警名称 | 触发条件 | 持续时间 | 目的 |
|---------|---------|---------|------|
| `RedisDown` | `redis_up == 0` | 1m | 检测 Redis 不可用 |
| `RedisHighMemoryUsage` | 内存使用率 > 80% | 5m | 检测 Redis 内存压力 |
| `RedisHighConnections` | 连接数 > 100 | 5m | 检测连接数过多 |

#### 2.3.5 Kubernetes 集群告警

| 告警名称 | 触发条件 | 持续时间 | 目的 |
|---------|---------|---------|------|
| `KubernetesNodeNotReady` | 节点 NotReady | 5m | 检测节点故障 |
| `KubernetesNodeHighCPU` | 节点 CPU > 80% | 5m | 检测节点 CPU 压力 |
| `KubernetesNodeHighMemory` | 节点内存 > 85% | 5m | 检测节点内存压力 |
| `KubernetesNodeDiskSpaceHigh` | 节点磁盘 > 85% | 5m | 检测节点磁盘压力 |
| `KubernetesPersistentVolumeClaimPending` | PVC Pending | 5m | 检测存储挂载问题 |

#### 2.3.6 安全层告警

| 告警名称 | 触发条件 | 持续时间 | 目的 |
|---------|---------|---------|------|
| `UnauthorizedAPIAccess` | 401 错误增长 > 10/5m | 1m | 检测未授权访问尝试 |
| `SuspiciousActivity` | 403 错误增长 > 20/5m | 1m | 检测可疑活动 |
| `CertificateExpiringSoon` | 证书 < 30 天过期 | 1h | 检测证书即将过期 |

#### 2.3.7 业务逻辑层告警

| 告警名称 | 触发条件 | 持续时间 | 目的 |
|---------|---------|---------|------|
| `LowDataProcessingRate` | 数据处理率 < 10/s | 10m | 检测处理速率下降 |
| `HighDataProcessingErrors` | 处理错误率 > 5% | 5m | 检测处理错误增加 |
| `ModelInferenceLatencyHigh` | 模型推理 P95 > 2s | 5m | 检测模型延迟问题 |

---

## 三、具体技术实现

### 3.1 Prometheus 告警规则语法

告警规则使用 Prometheus 的 PromQL 查询语言定义：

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
- 使用 `rate()` 计算 5 分钟内的请求速率
- 正则匹配 `5..` 筛选 5xx 错误
- 计算错误请求占总请求的百分比

#### 3.2.2 百分位延迟计算
```yaml
expr: |
  histogram_quantile(0.95,
    sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)
  ) > 1
```
- 使用 `histogram_quantile()` 计算 P95 延迟
- 按 `le` (less than or equal) 标签聚合
- 基于 5 分钟滑动窗口

#### 3.2.3 CPU 使用率计算
```yaml
expr: |
  (
    sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*",container!="POD"}[5m])) by (pod) /
    sum(container_spec_cpu_quota{namespace=~"wifi-densepose.*",container!="POD"} / container_spec_cpu_period{namespace=~"wifi-densepose.*",container!="POD"}) by (pod)
  ) * 100 > 80
```
- 分子：容器 CPU 使用秒数的增长率
- 分母：容器 CPU 配额/周期 = 可用 CPU 核心数
- 结果：CPU 使用率百分比

### 3.3 告警评估流程

```
PromQL 查询 → 条件评估 → 持续时间检查 → 状态转换 → 通知发送
     ↑                                              ↓
     └──────────── 周期性评估 (evaluation_interval) ←┘
```

### 3.4 与 Alertmanager 的集成

```yaml
# prometheus-config.yml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

告警触发后通过 Alertmanager 进行：
- 告警分组 (grouping)
- 告警抑制 (inhibition)
- 静默管理 (silencing)
- 通知路由 (routing) 到 PagerDuty/Slack/Email

---

## 四、关键代码路径与文件引用

### 4.1 配置文件引用关系

```
prometheus-config.yml
    ├── alerting-rules.yml (本文件)
    └── recording-rules.yml (记录规则)
```

### 4.2 应用代码中的指标暴露

| 指标名称 | 来源文件 | 用途 |
|---------|---------|------|
| `http_requests_total` | `v1/src/api/main.py` (中间件) | HTTP 请求计数 |
| `http_request_duration_seconds_bucket` | `v1/src/api/main.py` (中间件) | 请求延迟直方图 |
| `wifi_densepose_data_processed_total` | `v1/src/services/metrics.py` | 数据处理计数 |
| `wifi_densepose_data_processing_errors_total` | `v1/src/services/metrics.py` | 处理错误计数 |
| `wifi_densepose_model_inference_duration_seconds_bucket` | `v1/src/services/pose_service.py` | 模型推理延迟 |

### 4.3 应用指标服务实现

**文件**: `v1/src/services/metrics.py`

```python
class MetricsService:
    def increment_counter(self, name: str, value: float = 1.0, labels: Optional[Dict[str, str]] = None):
        """Increment a counter metric."""
        self._counters[name] += value
        if name in self._metrics:
            self._metrics[name].add_point(self._counters[name], labels)
    
    def record_histogram(self, name: str, value: float, labels: Optional[Dict[str, str]] = None):
        """Record a histogram value."""
        self._histograms[name].append(value)
```

### 4.4 健康检查端点

**文件**: `v1/src/api/routers/health.py`

```python
@router.get("/health", response_model=SystemHealth)
async def health_check(request: Request):
    """Comprehensive system health check."""
    # 检查 hardware_service, pose_service, stream_service
    # 返回组件健康状态和系统指标
```

### 4.5 服务编排器集成

**文件**: `v1/src/services/orchestrator.py`

```python
class ServiceOrchestrator:
    def __init__(self, settings: Settings):
        self.health_service = HealthCheckService(settings)
        self.metrics_service = MetricsService(settings)
    
    async def _start_background_tasks(self):
        # 启动健康检查循环
        if self.settings.health_check_interval > 0:
            task = asyncio.create_task(self._health_check_loop())
        # 启动指标收集循环
        if self.settings.metrics_enabled:
            task = asyncio.create_task(self._metrics_collection_loop())
```

---

## 五、依赖与外部交互

### 5.1 依赖组件

| 组件 | 版本要求 | 用途 |
|-----|---------|------|
| Prometheus | v2.40+ | 告警规则评估和存储 |
| Alertmanager | v0.25+ | 告警通知管理 |
| kube-state-metrics | v2.8+ | Kubernetes 资源指标 |
| node-exporter | v1.5+ | 节点级系统指标 |
| postgres-exporter | v0.12+ | PostgreSQL 指标 |
| redis-exporter | v1.48+ | Redis 指标 |
| cAdvisor | 内置 | 容器指标 |

### 5.2 外部服务依赖

```yaml
# 依赖的 Kubernetes 服务
- alertmanager:9093          # Alertmanager 服务
- prometheus:9090            # Prometheus 自身
- elasticsearch.logging.svc  # 日志存储 (通过 fluentd)
```

### 5.3 指标数据源

| 数据源 | 指标前缀 | 采集方式 |
|-------|---------|---------|
| WiFi-DensePose 应用 | `wifi_densepose_*` | Prometheus HTTP 抓取 |
| PostgreSQL | `pg_*` | postgres-exporter |
| Redis | `redis_*` | redis-exporter |
| Kubernetes API | `kube_*` | kube-state-metrics |
| Node 系统 | `node_*` | node-exporter |
| 容器 | `container_*` | cAdvisor |

### 5.4 配置加载流程

```
prometheus-config.yml
    └── rule_files:
        ├── alerting-rules.yml
        └── recording-rules.yml
            └── Prometheus Server (热重载)
                └── Alertmanager
                    └── Notification Channels
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 告警风暴风险
- **风险**: 当系统大规模故障时，可能触发大量告警导致告警疲劳
- **缓解**: 已配置 Alertmanager 的分组和抑制规则
- **建议**: 增加告警依赖关系配置（如节点故障时抑制 Pod 告警）

#### 6.1.2 阈值设置风险
- **风险**: 当前阈值基于经验值，可能不适合所有环境
- **示例**: `HighResponseTime` 阈值 1s 在高延迟网络环境下可能过于敏感
- **建议**: 根据实际环境基线动态调整阈值

#### 6.1.3 假阳性风险
- **风险**: `LowRequestRate` 在低流量时段可能误报
- **建议**: 增加时间窗口排除（如排除维护窗口）

### 6.2 边界条件

#### 6.2.1 指标缺失场景
- 当 Prometheus 无法抓取目标时，`up` 指标为 0
- 新部署的 Pod 在启动期间可能没有历史数据用于 `rate()` 计算

#### 6.2.2 评估间隔影响
```yaml
global:
  evaluation_interval: 15s  # 告警评估间隔
```
- 短间隔：更快发现故障，但增加资源消耗
- 长间隔：可能延迟告警发现

### 6.3 改进建议

#### 6.3.1 增加预测性告警
```yaml
# 建议增加磁盘空间预测告警
- alert: DatabaseDiskSpaceWillFill
  expr: predict_linear(node_filesystem_free_bytes{mountpoint="/var/lib/postgresql"}[6h], 24*3600) < 0
  for: 1h
  labels:
    severity: warning
```

#### 6.3.2 增加 SLO 基于的告警
```yaml
# 建议增加基于错误预算的告警
- alert: ErrorBudgetBurn
  expr: |
    (
      sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[1h]))
      /
      sum(rate(http_requests_total{job="wifi-densepose-app"}[1h]))
    ) > 14.4 * 0.001  # 基于 99.9% SLO
```

#### 6.3.3 增加多维标签支持
```yaml
# 建议增加更多标签用于路由
labels:
  severity: critical
  service: wifi-densepose
  team: platform
  environment: production  # 新增
  datacenter: us-west-2    # 新增
```

#### 6.3.4 增加自动化响应
- 对于 `PodCrashLooping` 告警，可配置自动重启或扩容
- 对于 `HighCPUUsage` 告警，可触发 HPA 自动扩容

#### 6.3.5 文档和 Runbook
- 当前 `runbook_url` 指向占位符 URL
- 建议为每个告警创建详细的故障排查手册

### 6.4 监控盲区

| 盲区 | 影响 | 建议 |
|-----|------|------|
| 无 CSI 数据质量监控 | 无法检测 CSI 数据异常 | 增加 `wifi_densepose_csi_data_quality` 指标 |
| 无模型精度监控 | 模型漂移无法及时发现 | 增加模型精度评估指标 |
| 无客户端体验监控 | 真实用户体验未知 | 增加 RUM (Real User Monitoring) |

---

## 七、相关文件索引

### 7.1 直接相关文件
- `monitoring/prometheus-config.yml` - Prometheus 主配置
- `monitoring/grafana-dashboard.json` - Grafana 仪表板配置
- `logging/fluentd-config.yml` - 日志收集配置

### 7.2 应用代码相关文件
- `v1/src/services/metrics.py` - 应用指标服务
- `v1/src/services/orchestrator.py` - 服务编排器
- `v1/src/api/routers/health.py` - 健康检查端点
- `v1/src/api/main.py` - API 主应用（中间件）

### 7.3 部署相关文件
- `docker/docker-compose.yml` - Docker 部署配置
- `docker/Dockerfile.python` - Python 服务镜像
- `v1/src/config/settings.py` - 应用配置（含监控开关）

---

## 八、总结

`alerting-rules.yml` 是 WiFi-DensePose 监控体系的核心组件，通过 28 条精心设计的告警规则实现了：

1. **全栈覆盖**: 从应用到基础设施的完整监控
2. **分级响应**: warning/critical 两级告警区分紧急程度
3. **多团队协作**: 通过 `team` 标签实现告警路由
4. **业务感知**: 包含业务指标（数据处理速率、模型延迟）监控

该配置与 Prometheus、Alertmanager、Grafana 形成完整的可观测性解决方案，为生产环境稳定运行提供保障。
