# grafana-dashboard.json 深度研究文档

## 文件信息
- **路径**: `/home/sansha/Github/RuView/monitoring/grafana-dashboard.json`
- **大小**: 13,572 bytes
- **格式**: JSON (Grafana Dashboard Schema v30)

---

## 1. 场景与职责

### 1.1 核心定位
`grafana-dashboard.json` 是 WiFi-DensePose 系统的 Grafana 仪表板配置，提供了从系统概览到详细指标的多层级可视化界面。该仪表板设计为深色主题，支持 30 秒自动刷新，覆盖应用、基础设施、数据库、Redis 和 Kubernetes 五大监控域。

### 1.2 应用场景
- **运维监控中心**: 7x24 小时实时监控大屏展示
- **故障排查**: 通过多维度指标关联分析定位问题
- **性能调优**: 观察资源使用趋势，指导容量规划
- **业务分析**: 监控数据处理速率和模型推理性能

### 1.3 仪表板架构
```
┌─────────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Dashboard                         │
├─────────────────────────────────────────────────────────────────────┤
│  Row 1: System Overview (4 个 Stat 面板)                            │
│         ┌──────────┬──────────┬──────────┬──────────┐               │
│         │ App Status│ Req Rate │ Error %  │ Resp Time│               │
│         └──────────┴──────────┴──────────┴──────────┘               │
├─────────────────────────────────────────────────────────────────────┤
│  Row 2: Application Metrics (2 个 Graph 面板)                       │
│         ┌─────────────────────┬─────────────────────┐               │
│         │   HTTP Request Rate  │ Response Time Dist  │               │
│         └─────────────────────┴─────────────────────┘               │
├─────────────────────────────────────────────────────────────────────┤
│  Row 3: Infrastructure Metrics (3 个 Graph 面板)                    │
│         ┌────────────┬────────────┬────────────┐                    │
│         │  CPU Usage │ Memory Use │ Network I/O│                    │
│         └────────────┴────────────┴────────────┘                    │
├─────────────────────────────────────────────────────────────────────┤
│  Row 4: Database Metrics (3 个 Graph 面板)                          │
│         ┌────────────┬────────────┬────────────┐                    │
│         │ DB Conn    │ DB Query   │ Redis      │                    │
│         └────────────┴────────────┴────────────┘                    │
├─────────────────────────────────────────────────────────────────────┤
│  Row 5: Kubernetes Metrics (2 个 Graph 面板)                        │
│         ┌─────────────────────┬─────────────────────┐               │
│         │     Pod Status       │   Node Resources    │               │
│         └─────────────────────┴─────────────────────┘               │
├─────────────────────────────────────────────────────────────────────┤
│  Row 6: Alerts and Logs (1 个 Table 面板)                           │
│         ┌─────────────────────────────────────────────┐             │
│         │           Active Alerts Table                │             │
│         └─────────────────────────────────────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 全局配置

```json
{
  "dashboard": {
    "title": "WiFi-DensePose Monitoring Dashboard",
    "tags": ["wifi-densepose", "monitoring", "kubernetes"],
    "style": "dark",
    "timezone": "browser",
    "refresh": "30s",
    "schemaVersion": 30,
    "time": {"from": "now-1h", "to": "now"}
  }
}
```

**配置说明**:
- `style: dark`: 深色主题，适合监控大屏
- `refresh: 30s`: 自动刷新间隔，平衡实时性与性能
- `timezone: browser`: 使用用户本地时区
- `time: now-1h`: 默认显示最近 1 小时数据

### 2.2 变量模板 (Templating)

仪表板定义了 3 个模板变量，支持动态筛选:

| 变量名 | 类型 | 查询表达式 | 用途 |
|-------|------|-----------|------|
| `namespace` | query | `label_values(kube_namespace_info, namespace)` | 筛选命名空间 |
| `pod` | query | `label_values(kube_pod_info{namespace=~"$namespace"}, pod)` | 筛选 Pod |
| `instance` | query | `label_values(up, instance)` | 筛选实例 |

**变量级联关系**:
```
namespace (独立)
    ↓
pod (依赖 namespace)
    ↓
instance (独立，但通常与 pod 对应)
```

### 2.3 面板详解

#### 2.3.1 System Overview 行 (ID: 1-5)

**面板 2: Application Status (Stat)**
```json
{
  "expr": "up{job=\"wifi-densepose-app\"}",
  "fieldConfig": {
    "thresholds": {
      "steps": [
        {"color": "red", "value": 0},
        {"color": "green", "value": 1}
      ]
    },
    "mappings": [
      {"options": {"0": {"text": "Down"}}, "type": "value"},
      {"options": {"1": {"text": "Up"}}, "type": "value"}
    ]
  }
}
```
- **类型**: Stat (单值统计)
- **指标**: `up` (Prometheus 探针状态)
- **阈值**: 0=红色(Down), 1=绿色(Up)

**面板 3: Request Rate (Stat)**
```json
{
  "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m]))",
  "unit": "reqps",
  "thresholds": {
    "steps": [
      {"color": "green", "value": 0},
      {"color": "yellow", "value": 100},
      {"color": "red", "value": 1000}
    ]
  }
}
```
- **单位**: reqps (requests per second)
- **阈值**: 0-100 绿色, 100-1000 黄色, >1000 红色

**面板 4: Error Rate (Stat)**
```json
{
  "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\",status=~\"5..\"}[5m])) / sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m])) * 100",
  "unit": "percent",
  "thresholds": {
    "steps": [
      {"color": "green", "value": 0},
      {"color": "yellow", "value": 1},
      {"color": "red", "value": 5}
    ]
  }
}
```
- **计算**: 5xx 错误数 / 总请求数 * 100
- **阈值**: 0-1% 绿色, 1-5% 黄色, >5% 红色

**面板 5: Response Time (Stat)**
```json
{
  "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job=\"wifi-densepose-app\"}[5m])) by (le))",
  "unit": "s",
  "thresholds": {
    "steps": [
      {"color": "green", "value": 0},
      {"color": "yellow", "value": 0.5},
      {"color": "red", "value": 1}
    ]
  }
}
```
- **计算**: P95 响应时间
- **阈值**: 0-0.5s 绿色, 0.5-1s 黄色, >1s 红色

#### 2.3.2 Application Metrics 行 (ID: 6-8)

**面板 7: HTTP Request Rate (Graph)**
```json
{
  "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m])) by (method, status)",
  "legendFormat": "{{method}} {{status}}"
}
```
- **分组**: 按 HTTP 方法和状态码分组
- **用途**: 分析流量模式和错误分布

**面板 8: Response Time Distribution (Graph)**
```json
{
  "targets": [
    {
      "expr": "histogram_quantile(0.50, ...)",
      "legendFormat": "50th percentile"
    },
    {
      "expr": "histogram_quantile(0.95, ...)",
      "legendFormat": "95th percentile"
    },
    {
      "expr": "histogram_quantile(0.99, ...)",
      "legendFormat": "99th percentile"
    }
  ]
}
```
- **展示**: P50/P95/P99 响应时间趋势
- **用途**: 识别长尾延迟问题

#### 2.3.3 Infrastructure Metrics 行 (ID: 9-12)

**面板 10: CPU Usage (Graph)**
```json
{
  "expr": "sum(rate(container_cpu_usage_seconds_total{namespace=~\"$namespace\",pod=~\"$pod\"}[5m])) by (pod) * 100",
  "yAxes": [{"label": "CPU %", "min": 0, "max": 100}]
}
```
- **过滤**: 使用 `$namespace` 和 `$pod` 变量
- **单位**: 百分比

**面板 11: Memory Usage (Graph)**
```json
{
  "expr": "sum(container_memory_working_set_bytes{namespace=~\"$namespace\",pod=~\"$pod\"}) by (pod) / 1024 / 1024",
  "yAxes": [{"label": "Memory (MB)", "min": 0}]
}
```
- **转换**: bytes → MB

**面板 12: Network I/O (Graph)**
```json
{
  "targets": [
    {
      "expr": "sum(rate(container_network_receive_bytes_total{namespace=~\"$namespace\",pod=~\"$pod\"}[5m])) by (pod)",
      "legendFormat": "{{pod}} RX"
    },
    {
      "expr": "sum(rate(container_network_transmit_bytes_total{namespace=~\"$namespace\",pod=~\"$pod\"}[5m])) by (pod)",
      "legendFormat": "{{pod}} TX"
    }
  ]
}
```
- **展示**: 接收(RX)和发送(TX)流量

#### 2.3.4 Database Metrics 行 (ID: 13-16)

**面板 14: Database Connections (Graph)**
```json
{
  "targets": [
    {
      "expr": "pg_stat_database_numbackends{datname=\"wifi_densepose\"}",
      "legendFormat": "Active Connections"
    },
    {
      "expr": "pg_settings_max_connections",
      "legendFormat": "Max Connections"
    }
  ]
}
```
- **数据库**: `wifi_densepose` (固定数据库名)

**面板 15: Database Query Performance (Graph)**
```json
{
  "targets": [
    {"expr": "rate(pg_stat_database_tup_fetched{datname=\"wifi_densepose\"}[5m])", "legendFormat": "Tuples Fetched/sec"},
    {"expr": "rate(pg_stat_database_tup_inserted{datname=\"wifi_densepose\"}[5m])", "legendFormat": "Tuples Inserted/sec"},
    {"expr": "rate(pg_stat_database_tup_updated{datname=\"wifi_densepose\"}[5m])", "legendFormat": "Tuples Updated/sec"}
  ]
}
```
- **指标**: 查询、插入、更新操作速率

**面板 16: Redis Metrics (Graph)**
```json
{
  "targets": [
    {"expr": "redis_connected_clients", "legendFormat": "Connected Clients"},
    {"expr": "rate(redis_total_commands_processed_total[5m])", "legendFormat": "Commands/sec"}
  ]
}
```

#### 2.3.5 Kubernetes Metrics 行 (ID: 17-19)

**面板 18: Pod Status (Graph)**
```json
{
  "expr": "sum(kube_pod_status_phase{namespace=~\"$namespace\"}) by (phase)",
  "legendFormat": "{{phase}}"
}
```
- **展示**: Running/Pending/Succeeded/Failed/Unknown 各阶段 Pod 数量

**面板 19: Node Resource Usage (Graph)**
```json
{
  "targets": [
    {
      "expr": "(1 - avg(rate(node_cpu_seconds_total{mode=\"idle\"}[5m]))) * 100",
      "legendFormat": "CPU Usage %"
    },
    {
      "expr": "(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100",
      "legendFormat": "Memory Usage %"
    }
  ]
}
```

#### 2.3.6 Alerts and Logs 行 (ID: 20-21)

**面板 21: Active Alerts (Table)**
```json
{
  "targets": [{
    "expr": "ALERTS{alertstate=\"firing\"}",
    "format": "table",
    "instant": true
  }],
  "transformations": [{
    "id": "organize",
    "options": {
      "excludeByName": {"__name__": true, "Time": true, "job": true},
      "renameByName": {
        "alertname": "Alert",
        "severity": "Severity",
        "summary": "Summary",
        "description": "Description"
      }
    }
  }]
}
```
- **特殊**: 使用 `instant: true` 只显示当前值
- **转换**: 重命名列以提高可读性

### 2.4 注释 (Annotations)

```json
{
  "annotations": {
    "list": [{
      "name": "Deployments",
      "datasource": "Prometheus",
      "expr": "increase(kube_deployment_status_observed_generation{namespace=~\"$namespace\"}[1m])",
      "iconColor": "green",
      "titleFormat": "Deployment: {{deployment}}"
    }]
  }
}
```
- **用途**: 在图表上标记部署事件
- **颜色**: 绿色竖线

---

## 3. 具体技术实现

### 3.1 Grafana Schema 结构

```json
{
  "dashboard": {
    "id": null,           // null 表示新仪表板
    "uid": null,          // 自动生成唯一标识
    "version": 1,         // 版本号
    "schemaVersion": 30,  // Grafana 8.x+ 兼容
    "overwrite": true     // 导入时覆盖现有仪表板
  }
}
```

### 3.2 面板布局系统

Grafana 使用 24 列网格系统:

```
Grid System (24 columns)
├─ Row: h=1, w=24 (全宽标题行)
├─ Stat Panel: h=8, w=6 (4 个并排)
├─ Graph Panel: h=8, w=12 (2 个并排)
├─ Graph Panel: h=8, w=8 (3 个并排)
└─ Table Panel: h=8, w=24 (全宽)
```

**坐标计算**:
```json
{
  "gridPos": {"h": 8, "w": 6, "x": 0, "y": 1}
  // h: 高度(行数)
  // w: 宽度(列数，最大24)
  // x: 水平位置(0-23)
  // y: 垂直位置(行号)
}
```

### 3.3 PromQL 在 Grafana 中的应用

**时间范围变量**:
```promql
# Grafana 自动注入 $__interval 用于降采样
rate(http_requests_total[$__interval])

# 固定时间范围
rate(http_requests_total[5m])
```

**模板变量语法**:
```promql
# =~ 用于正则匹配多选变量
{namespace=~"$namespace"}

# = 用于精确匹配单选变量
{pod="$pod"}
```

### 3.4 阈值可视化

**Stat 面板阈值**:
```json
{
  "fieldConfig": {
    "defaults": {
      "color": {"mode": "thresholds"},
      "thresholds": {
        "steps": [
          {"color": "green", "value": null},  // 默认值
          {"color": "yellow", "value": 100},
          {"color": "red", "value": 1000}
        ]
      }
    }
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 指标来源对应关系

| 面板 | 指标 | 来源代码 | 文件路径 |
|-----|------|---------|---------|
| Application Status | `up` | Prometheus 探针 | `prometheus-config.yml` 第 107-140 行 |
| Request Rate | `http_requests_total` | 应用中间件 | `v1/src/api/main.py` 第 223-244 行 |
| CPU/Memory | `container_*` | cAdvisor | Kubernetes 内置 |
| DB Connections | `pg_stat_*` | postgres_exporter | 外部 Exporter |
| Pod Status | `kube_pod_*` | kube-state-metrics | 外部 Exporter |

### 4.2 应用指标实现

**文件**: `v1/src/services/metrics.py`
```python
# 应用指标收集服务，负责收集以下指标:
# - app_requests_total (HTTP 请求总数)
# - app_request_duration (请求处理时间)
# - app_active_connections (WebSocket 连接数)
# - app_pose_detections (姿态检测次数)
```

**文件**: `v1/src/tasks/monitoring.py`
```python
# 监控任务，将指标存储到数据库:
# - system_cpu_usage
# - system_memory_usage
# - database_connections_total
# - application_uptime_seconds
```

### 4.3 相关文件清单

| 文件路径 | 作用 | 关联方式 |
|---------|------|---------|
| `monitoring/prometheus-config.yml` | Prometheus 配置 | 提供数据源 |
| `monitoring/alerting-rules.yml` | 告警规则 | 使用相同指标 |
| `v1/src/services/metrics.py` | 应用指标服务 | 指标来源 |
| `v1/src/tasks/monitoring.py` | 监控任务 | 指标来源 |
| `v1/src/api/main.py` | API 主应用 | HTTP 指标 |

---

## 5. 依赖与外部交互

### 5.1 数据源依赖

| 数据源 | 类型 | 必需 | 用途 |
|-------|------|------|------|
| Prometheus | 时序数据库 | 是 | 所有指标来源 |
| PostgreSQL | SQL | 否 | 可选的日志数据源 |

### 5.2 Exporter 依赖

| Exporter | 指标前缀 | 部署方式 |
|---------|---------|---------|
| node_exporter | `node_*` | DaemonSet |
| kube-state-metrics | `kube_*` | Deployment |
| cadvisor | `container_*` | Kubernetes 内置 |
| postgres_exporter | `pg_*` | Sidecar/独立 |
| redis_exporter | `redis_*` | Sidecar/独立 |

### 5.3 应用指标端点

根据 `prometheus-config.yml` 第 107-140 行:
```yaml
- job_name: 'wifi-densepose-app'
  kubernetes_sd_configs:
    - role: pod
      namespaces:
        names:
          - wifi-densepose
          - wifi-densepose-staging
  relabel_configs:
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
  scrape_interval: 10s
  metrics_path: /metrics
```

**要求**: 应用 Pod 必须添加注解:
```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "8000"
  prometheus.io/path: "/metrics"
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

**1. 硬编码数据库名 (MEDIUM)**
```json
"expr": "pg_stat_database_numbackends{datname=\"wifi_densepose\"}"
```
- 如果数据库名变更，面板将显示空数据
- **建议**: 使用变量 `$database` 或正则匹配 `{datname=~"wifi.*"}`

**2. 缺少业务指标面板 (HIGH)**
- 仪表板未包含 `wifi_densepose_*` 系列业务指标
- 无法监控数据处理速率和模型推理性能
- **建议**: 添加 Business Metrics 行

**3. 日志面板缺失 (MEDIUM)**
- 第 6 行标题为 "Alerts and Logs"，但只有 Alerts 面板
- 缺少日志查看面板
- **建议**: 添加 Loki 数据源日志面板

**4. 阈值可能不适合生产 (LOW)**
- Error Rate > 5% 标红，对于某些场景可能过于严格
- Response Time > 1s 标红，AI 推理可能需要更宽松阈值

### 6.2 边界条件

**1. 变量基数问题**
```
namespace 变量使用 label_values(kube_namespace_info, namespace)
```
- 如果集群有大量命名空间，下拉列表会很长
- **建议**: 添加命名空间过滤正则 `namespace=~"wifi.*"`

**2. 时间范围边界**
- 默认 `now-1h` 可能不足以分析趋势
- **建议**: 添加快速时间范围选择器（今天、本周、本月）

**3. 数据缺失显示**
- 当指标缺失时，面板显示 "No data" 而非 0
- **建议**: 使用 `or vector(0)` 提供默认值

### 6.3 改进建议

**1. 添加业务指标面板**
```json
{
  "id": 22,
  "title": "Data Processing Rate",
  "type": "graph",
  "targets": [{
    "expr": "rate(wifi_densepose_data_processed_total[5m])",
    "legendFormat": "Processed/sec"
  }]
}
```

**2. 添加 SLO 面板**
```json
{
  "id": 23,
  "title": "Error Budget",
  "type": "stat",
  "targets": [{
    "expr": "1 - (sum(rate(http_requests_total{status=~\"5..\"}[30d])) / sum(rate(http_requests_total[30d])))",
    "legendFormat": "Availability"
  }]
}
```

**3. 添加日志面板 (Loki)**
```json
{
  "id": 24,
  "title": "Application Logs",
  "type": "logs",
  "datasource": "Loki",
  "targets": [{
    "expr": "{namespace=~\"$namespace\", pod=~\"$pod\"}"
  }]
}
```

**4. 优化变量查询**
```json
{
  "query": "label_values(kube_namespace_info{namespace=~\"wifi.*\"}, namespace)"
}
```

**5. 添加健康评分面板**
```json
{
  "id": 25,
  "title": "System Health Score",
  "type": "gauge",
  "targets": [{
    "expr": "(up{job=\"wifi-densepose-app\"} + pg_up + redis_up) / 3 * 100"
  }]
}
```

### 6.4 实施优先级

| 优先级 | 改进项 | 工作量 | 影响 |
|-------|-------|-------|------|
| P0 | 实现业务指标暴露 | 1-2 天 | 高 |
| P1 | 添加业务指标面板 | 0.5 天 | 高 |
| P1 | 修复硬编码数据库名 | 0.5 天 | 中 |
| P2 | 添加 Loki 日志面板 | 1 天 | 中 |
| P2 | 优化变量查询 | 0.5 天 | 低 |
| P3 | 添加 SLO 面板 | 0.5 天 | 低 |

---

## 7. 总结

`grafana-dashboard.json` 是一个结构清晰、覆盖全面的 Grafana 仪表板配置，适合 WiFi-DensePose 系统的日常运维监控。

**主要优点**:
- 分层组织，从概览到详情
- 使用模板变量支持多环境
- 阈值设置合理，颜色编码清晰
- 包含部署事件注释

**主要不足**:
- 缺少业务指标面板
- 数据库名硬编码
- 缺少日志查看功能

**建议后续行动**:
1. 在应用代码中实现 `wifi_densepose_*` 业务指标
2. 添加业务指标面板到仪表板
3. 将数据库名改为变量
4. 集成 Loki 添加日志面板
5. 根据生产环境调整阈值
