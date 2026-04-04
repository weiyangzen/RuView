# alerting-rules.yml 深度研究文档

## 文件基本信息

- **文件路径**: `monitoring/alerting-rules.yml`
- **文件大小**: 15,899 bytes
- **文件类型**: Prometheus Alerting Rules (YAML)
- **所属系统**: WiFi-DensePose 监控告警系统

---

## 1. 场景与职责

### 1.1 核心场景

`alerting-rules.yml` 是 WiFi-DensePose 系统的 Prometheus 告警规则配置文件，定义了系统在不同层级（应用、基础设施、数据库、Redis、Kubernetes、安全、业务）的监控告警策略。该文件是系统可观测性的关键组成部分，确保运维团队能够及时发现并响应系统异常。

### 1.2 主要职责

1. **应用健康监控**: 监控 WiFi-DensePose 应用程序的运行状态、错误率、响应时间等关键指标
2. **基础设施监控**: 监控 Kubernetes 集群中 Pod、Deployment、Node 的资源使用和健康状况
3. **数据存储监控**: 监控 PostgreSQL 数据库和 Redis 缓存的连接数、性能、磁盘空间
4. **安全监控**: 监控未授权访问尝试、可疑活动、SSL 证书过期等安全事件
5. **业务指标监控**: 监控数据处理速率、模型推理延迟等业务层面的关键指标

### 1.3 告警分级体系

| 级别 | 颜色 | 响应时间 | 典型场景 |
|------|------|----------|----------|
| critical | 红色 | 立即 | 服务宕机、Pod 崩溃循环、数据库宕机 |
| warning | 黄色 | 30分钟内 | 高资源使用率、高错误率、性能下降 |

---

## 2. 功能点目的

### 2.1 应用层告警 (wifi-densepose.application)

#### 2.1.1 ApplicationDown
- **目的**: 检测应用程序实例是否宕机
- **触发条件**: `up{job="wifi-densepose-app"} == 0` 持续 1 分钟
- **严重程度**: critical
- **业务影响**: 服务完全不可用

#### 2.1.2 HighErrorRate / CriticalErrorRate
- **目的**: 检测 HTTP 5xx 错误率异常
- **触发条件**: 
  - Warning: 错误率 > 5% 持续 5 分钟
  - Critical: 错误率 > 10% 持续 2 分钟
- **PromQL 逻辑**: 
  ```promql
  sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
  sum(rate(http_requests_total{job="wifi-densepose-app"}[5m])) * 100
  ```

#### 2.1.3 HighResponseTime
- **目的**: 检测 API 响应时间异常
- **触发条件**: P95 响应时间 > 1 秒 持续 5 分钟
- **PromQL**: `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)) > 1`

#### 2.1.4 LowRequestRate
- **目的**: 检测流量异常下降（可能表示上游问题）
- **触发条件**: 请求率 < 1 req/s 持续 10 分钟

### 2.2 基础设施层告警 (wifi-densepose.infrastructure)

#### 2.2.1 HighCPUUsage / HighMemoryUsage
- **目的**: 监控容器资源使用率
- **触发条件**: CPU 或内存使用率 > 80% 持续 5 分钟
- **数据来源**: cAdvisor + kube-state-metrics
- **PromQL 示例**:
  ```promql
  sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*",container!="POD"}[5m])) by (pod) /
  sum(container_spec_cpu_quota / container_spec_cpu_period) by (pod) * 100 > 80
  ```

#### 2.2.2 PodCrashLooping
- **目的**: 检测 Pod 进入崩溃循环状态
- **触发条件**: 重启速率 > 0 持续 5 分钟
- **严重程度**: critical

#### 2.2.3 PodNotReady
- **目的**: 检测 Pod 就绪状态异常
- **触发条件**: Pod 处于 NotReady 状态超过 5 分钟

#### 2.2.4 DeploymentReplicasMismatch
- **目的**: 检测 Deployment 实际副本数与期望不符
- **触发条件**: 持续 10 分钟
- **可能原因**: 资源不足、镜像拉取失败、健康检查失败

### 2.3 数据库层告警 (wifi-densepose.database)

#### 2.3.1 DatabaseDown
- **目的**: 监控 PostgreSQL 可用性
- **触发条件**: `pg_up == 0` 持续 1 分钟
- **数据来源**: postgres_exporter

#### 2.3.2 HighDatabaseConnections
- **目的**: 防止连接池耗尽
- **触发条件**: 连接使用率 > 80% 持续 5 分钟
- **PromQL**: `pg_stat_database_numbackends{datname="wifi_densepose"} / pg_settings_max_connections * 100 > 80`

#### 2.3.3 DatabaseSlowQueries
- **目的**: 检测慢查询
- **触发条件**: 最长运行查询 > 300 秒 持续 2 分钟
- **数据来源**: `pg_stat_activity_max_tx_duration`

#### 2.3.4 DatabaseDiskSpaceHigh
- **目的**: 预防磁盘空间耗尽
- **触发条件**: 磁盘使用率 > 85% 持续 5 分钟

### 2.4 Redis 层告警 (wifi-densepose.redis)

#### 2.4.1 RedisDown
- **目的**: 监控 Redis 可用性
- **触发条件**: `redis_up == 0` 持续 1 分钟

#### 2.4.2 RedisHighMemoryUsage
- **目的**: 监控 Redis 内存使用
- **触发条件**: 内存使用率 > 80% 持续 5 分钟

#### 2.4.3 RedisHighConnections
- **目的**: 监控连接数
- **触发条件**: 连接数 > 100 持续 5 分钟

### 2.5 Kubernetes 集群层告警 (wifi-densepose.kubernetes)

#### 2.5.1 KubernetesNodeNotReady
- **目的**: 监控节点健康状况
- **触发条件**: 节点 NotReady 持续 5 分钟
- **严重程度**: critical

#### 2.5.2 KubernetesNodeHighCPU / KubernetesNodeHighMemory
- **目的**: 监控节点资源压力
- **触发条件**: CPU > 80% 或内存 > 85% 持续 5 分钟

#### 2.5.3 KubernetesNodeDiskSpaceHigh
- **目的**: 监控节点磁盘空间
- **触发条件**: 磁盘使用率 > 85% 持续 5 分钟

#### 2.5.4 KubernetesPersistentVolumeClaimPending
- **目的**: 检测 PVC 绑定问题
- **触发条件**: PVC 处于 Pending 状态超过 5 分钟

### 2.6 安全层告警 (wifi-densepose.security)

#### 2.6.1 UnauthorizedAPIAccess
- **目的**: 检测暴力破解或异常访问
- **触发条件**: 401 错误增长 > 10 次/5分钟
- **负责团队**: security

#### 2.6.2 SuspiciousActivity
- **目的**: 检测可疑活动（403 错误激增）
- **触发条件**: 403 错误增长 > 20 次/5分钟
- **严重程度**: critical

#### 2.6.3 CertificateExpiringSoon
- **目的**: 预防 SSL 证书过期
- **触发条件**: 证书有效期 < 30 天
- **PromQL**: `(probe_ssl_earliest_cert_expiry - time()) / 86400 < 30`

### 2.7 业务层告警 (wifi-densepose.business)

#### 2.7.1 LowDataProcessingRate
- **目的**: 监控数据处理流水线健康
- **触发条件**: 处理速率 < 10 items/s 持续 10 分钟
- **负责团队**: product
- **自定义指标**: `wifi_densepose_data_processed_total`

#### 2.7.2 HighDataProcessingErrors
- **目的**: 监控数据处理错误率
- **触发条件**: 错误率 > 5% 持续 5 分钟

#### 2.7.3 ModelInferenceLatencyHigh
- **目的**: 监控 AI 模型推理性能
- **触发条件**: P95 推理延迟 > 2 秒 持续 5 分钟
- **负责团队**: ml
- **自定义指标**: `wifi_densepose_model_inference_duration_seconds_bucket`

---

## 3. 具体技术实现

### 3.1 告警规则结构

```yaml
groups:
  - name: <group_name>
    rules:
      - alert: <AlertName>
        expr: <PromQL_expression>
        for: <duration>
        labels:
          severity: <critical|warning>
          service: <service_name>
          team: <team_name>
        annotations:
          summary: <short_description>
          description: <detailed_description>
          runbook_url: <documentation_link>
```

### 3.2 关键 PromQL 模式

#### 3.2.1 速率计算
```promql
# 计算 5 分钟内的请求速率
rate(http_requests_total{job="wifi-densepose-app"}[5m])

# 计算错误百分比
(
  sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
  sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
) * 100
```

#### 3.2.2 分位数计算
```promql
# 计算 P95 响应时间
histogram_quantile(0.95,
  sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)
)
```

#### 3.2.3 Kubernetes 资源计算
```promql
# 容器 CPU 使用率百分比
(
  sum(rate(container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*",container!="POD"}[5m])) by (pod) /
  sum(container_spec_cpu_quota / container_spec_cpu_period) by (pod)
) * 100

# 容器内存使用率百分比
(
  sum(container_memory_working_set_bytes{namespace=~"wifi-densepose.*",container!="POD"}) by (pod) /
  sum(container_spec_memory_limit_bytes) by (pod)
) * 100
```

### 3.3 告警评估流程

```
Prometheus 抓取指标
       ↓
   规则评估 (evaluation_interval: 15s)
       ↓
   条件持续满足 (for 持续时间)
       ↓
   告警状态变为 FIRING
       ↓
   发送至 Alertmanager
       ↓
   路由 → 抑制 → 静默 → 通知
```

### 3.4 标签体系

| 标签 | 用途 | 示例值 |
|------|------|--------|
| severity | 告警优先级 | critical, warning |
| service | 所属服务 | wifi-densepose, database, redis |
| team | 负责团队 | platform, security, product, ml |
| instance | 实例标识 | pod-xxx, node-xxx |
| namespace | K8s 命名空间 | wifi-densepose, wifi-densepose-staging |

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖文件

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `monitoring/prometheus-config.yml` | 被引用 | 通过 `rule_files` 加载本文件 |
| `monitoring/recording-rules.yml` | 同级 | 记录规则（如存在） |

### 4.2 指标来源代码

| 文件路径 | 指标类型 | 相关指标 |
|----------|----------|----------|
| `v1/src/api/main.py` | HTTP 指标 | `http_requests_total`, `http_request_duration_seconds` |
| `v1/src/services/metrics.py` | 应用指标 | `app_requests_total`, `app_request_duration` |
| `v1/src/tasks/monitoring.py` | 系统指标 | `system_cpu_usage`, `system_memory_usage` |
| `rust-port/.../model_manager.rs` | 业务指标 | `wifi_densepose_data_processed_total`, `wifi_densepose_model_inference_duration_seconds` |

### 4.3 配置引用链

```
prometheus-config.yml
    ↓ (rule_files)
alerting-rules.yml
    ↓ (annotations.runbook_url)
https://docs.wifi-densepose.com/runbooks/*
```

---

## 5. 依赖与外部交互

### 5.1 上游依赖（指标来源）

#### 5.1.1 Prometheus 抓取目标
- **WiFi-DensePose 应用**: `job="wifi-densepose-app"`
- **PostgreSQL**: postgres_exporter (`pg_up`, `pg_stat_*`)
- **Redis**: redis_exporter (`redis_up`, `redis_memory_*`, `redis_connected_clients`)
- **Kubernetes**: kube-state-metrics, cAdvisor, node-exporter
- **Blackbox**: blackbox_exporter (SSL 证书监控)

#### 5.1.2 自定义指标暴露
应用通过以下方式暴露指标：
- FastAPI 中间件记录 HTTP 请求指标
- MetricsService 记录应用级指标
- 模型推理代码记录业务指标

### 5.2 下游依赖（告警消费）

#### 5.2.1 Alertmanager
```yaml
# prometheus-config.yml 中的配置
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093
```

#### 5.2.2 通知渠道（通过 Alertmanager 配置）
- PagerDuty / OpsGenie（critical 告警）
- Slack / 钉钉（warning 告警）
- Email
- Webhook

### 5.3 外部系统交互

| 系统 | 交互方式 | 用途 |
|------|----------|------|
| Kubernetes API | Service Discovery | 自动发现监控目标 |
| Grafana | 数据源 | 告警可视化 |
| Runbook 文档 | URL 链接 | 告警处理指南 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高风险
1. **Runbook URL 不可达**: 所有告警指向 `https://docs.wifi-densepose.com/runbooks/*`，如果文档站点不可用，运维人员无法获取处理指南
2. **缺乏告警抑制**: 没有配置 `alertmanager` 级别的告警抑制规则，可能导致告警风暴
3. **Critical 告警过多**: 17 个告警中有 7 个是 critical 级别，可能导致告警疲劳

#### 6.1.2 中风险
1. **阈值硬编码**: 所有阈值（80%、5%、10% 等）都是硬编码，无法根据环境动态调整
2. **缺少依赖关系**: 没有配置告警依赖关系（如数据库宕机会导致应用告警，应抑制应用告警）
3. **评估间隔固定**: 所有告警使用相同的 `for` 持续时间，缺乏灵活性

#### 6.1.3 低风险
1. **缺少测试**: 没有告警规则测试机制
2. **注释信息有限**: 部分告警缺少详细的处理建议

### 6.2 边界条件

#### 6.2.1 已知限制
1. **指标丢失**: 如果 Prometheus 或 exporter 重启，历史数据丢失可能导致告警误报
2. **时间窗口**: 使用 5 分钟时间窗口，对于突发流量可能响应不够及时
3. **标签基数**: 高基数标签（如 `instance`）可能导致性能问题

#### 6.2.2 适用场景边界
- 适用于 Kubernetes 部署环境
- 假设使用 PostgreSQL 和 Redis
- 假设有标准的 HTTP API 接口

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **添加告警模板变量支持**
   ```yaml
   # 建议添加环境变量支持
   annotations:
     runbook_url: "https://docs.wifi-densepose.com/runbooks/{{ $labels.environment }}/application-down"
   ```

2. **优化 Critical 告警**
   - 将 `LowRequestRate`、`HighResponseTime` 降级为 warning
   - 仅保留真正需要立即响应的告警为 critical

3. **添加告警测试**
   ```yaml
   # 使用 promtool 测试
   # alerting-rules_test.yml
   rule_files:
     - alerting-rules.yml
   
   tests:
     - interval: 1m
       input_series:
         - series: 'up{job="wifi-densepose-app"}'
           values: '1 1 1 0 0 0'
       alert_rule_test:
         - eval_time: 5m
           alertname: ApplicationDown
           exp_alerts:
             - exp_labels:
                 severity: critical
   ```

#### 6.3.2 中期改进

1. **动态阈值支持**
   - 使用 Prometheus 记录规则计算基线
   - 基于历史数据动态调整阈值

2. **添加告警依赖**
   ```yaml
   # 在 Alertmanager 中配置
   inhibit_rules:
     - source_match:
         alertname: 'DatabaseDown'
       target_match:
         alertname: 'HighErrorRate'
       equal: ['instance']
   ```

3. **多环境支持**
   ```yaml
   # 按环境设置不同阈值
   groups:
     - name: wifi-densepose.production
       rules:
         - alert: HighErrorRate
           expr: |
             (
               sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
               sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
             ) * 100 > {{ .Values.errorRateThreshold }}
   ```

#### 6.3.3 长期改进

1. **AI 驱动的异常检测**
   - 使用机器学习模型预测异常
   - 减少静态阈值带来的误报

2. **告警相关性分析**
   - 自动识别相关告警
   - 根因分析

3. **自愈能力**
   - 集成 Kubernetes Operator
   - 自动执行预定义的修复操作

### 6.4 监控配置检查清单

- [ ] 所有 runbook_url 可访问
- [ ] Alertmanager 路由规则已配置
- [ ] 告警通知渠道已测试
- [ ] 告警抑制规则已配置
- [ ] 自定义指标已正确暴露
- [ ] 阈值已根据实际负载调整
- [ ] 告警规则已通过 promtool 验证

---

## 7. 附录

### 7.1 告警统计

| 分组 | 告警数量 | Critical | Warning |
|------|----------|----------|---------|
| wifi-densepose.application | 5 | 2 | 3 |
| wifi-densepose.infrastructure | 5 | 1 | 4 |
| wifi-densepose.database | 4 | 1 | 3 |
| wifi-densepose.redis | 3 | 1 | 2 |
| wifi-densepose.kubernetes | 5 | 1 | 4 |
| wifi-densepose.security | 3 | 1 | 2 |
| wifi-densepose.business | 3 | 0 | 3 |
| **总计** | **28** | **7** | **21** |

### 7.2 团队责任矩阵

| 团队 | 负责告警 |
|------|----------|
| platform | 基础设施、Kubernetes、数据库、Redis |
| security | 未授权访问、可疑活动 |
| product | 数据处理速率、业务错误率 |
| ml | 模型推理延迟 |

### 7.3 相关文档链接

- [Prometheus Alerting Rules 文档](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [PromQL 查询语言](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Alertmanager 配置](https://prometheus.io/docs/alerting/latest/configuration/)
