# grafana-dashboard.json 深度研究文档

## 1. 场景与职责

### 1.1 定位
`grafana-dashboard.json` 是 WiFi-DensePose 系统的 Grafana 仪表板配置文件，提供了系统运行状态的可视化界面。它是监控体系的展示层，负责：
- 实时展示系统关键指标
- 提供交互式查询与过滤能力
- 支持多维度数据下钻分析
- 作为故障排查的第一入口

### 1.2 适用场景
| 场景 | 描述 |
|------|------|
| 运维监控 | 实时查看系统健康状态、资源使用率 |
| 故障排查 | 通过时间序列分析定位问题根因 |
| 性能分析 | 分析响应时间、吞吐量等性能指标 |
| 容量规划 | 观察资源使用趋势，指导扩容决策 |
| 业务监控 | 监控数据处理速率、模型推理质量 |

### 1.3 仪表板架构
```
WiFi-DensePose Monitoring Dashboard
├── System Overview (系统概览)
│   ├── Application Status (应用状态)
│   ├── Request Rate (请求速率)
│   ├── Error Rate (错误率)
│   └── Response Time (响应时间)
├── Application Metrics (应用指标)
│   ├── HTTP Request Rate (HTTP请求详情)
│   └── Response Time Distribution (延迟分布)
├── Infrastructure Metrics (基础设施指标)
│   ├── CPU Usage (CPU使用)
│   ├── Memory Usage (内存使用)
│   └── Network I/O (网络IO)
├── Database Metrics (数据库指标)
│   ├── Database Connections (连接数)
│   ├── Query Performance (查询性能)
│   └── Redis Metrics (Redis状态)
├── Kubernetes Metrics (K8s指标)
│   ├── Pod Status (Pod状态)
│   └── Node Resource Usage (节点资源)
└── Alerts and Logs (告警与日志)
    └── Active Alerts (活跃告警)
```

---

## 2. 功能点目的

### 2.1 系统概览面板 (System Overview)

| 面板 | 目的 | 关键指标 |
|------|------|----------|
| **Application Status** | 快速判断应用是否健康 | `up{job="wifi-densepose-app"}` |
| **Request Rate** | 监控流量水平 | `sum(rate(http_requests_total[5m]))` |
| **Error Rate** | 监控服务质量 | 5xx错误率百分比 |
| **Response Time** | 监控响应延迟 | P95响应时间 |

**设计特点**：
- 使用 Stat 面板类型，突出显示当前值
- 颜色阈值：绿色(正常) → 黄色(警告) → 红色(严重)
- 30秒自动刷新

### 2.2 应用指标面板 (Application Metrics)

| 面板 | 目的 | 技术细节 |
|------|------|----------|
| **HTTP Request Rate** | 分析流量模式 | 按 method 和 status 分组的时间序列图 |
| **Response Time Distribution** | 分析延迟分布 | 展示P50/P95/P99分位数 |

**查询示例**：
```promql
# P50延迟
histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# P95延迟
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# P99延迟
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
```

### 2.3 基础设施面板 (Infrastructure Metrics)

| 面板 | 目的 | 数据来源 |
|------|------|----------|
| **CPU Usage** | 监控计算资源 | `container_cpu_usage_seconds_total` |
| **Memory Usage** | 监控内存资源 | `container_memory_working_set_bytes` |
| **Network I/O** | 监控网络流量 | `container_network_receive/transmit_bytes_total` |

**变量支持**：
- `$namespace` - 命名空间过滤
- `$pod` - Pod名称过滤
- `$instance` - 实例过滤

### 2.4 数据库面板 (Database Metrics)

| 面板 | 目的 | 关键指标 |
|------|------|----------|
| **Database Connections** | 监控连接池使用 | `pg_stat_database_numbackends` vs `pg_settings_max_connections` |
| **Query Performance** | 监控查询吞吐量 | Tuples Fetched/Inserted/Updated per second |
| **Redis Metrics** | 监控缓存状态 | Connected Clients, Commands/sec |

### 2.5 Kubernetes面板 (Kubernetes Metrics)

| 面板 | 目的 | 关键指标 |
|------|------|----------|
| **Pod Status** | 监控Pod分布 | `kube_pod_status_phase` 按 phase 分组 |
| **Node Resource Usage** | 监控节点健康 | CPU和内存使用率 |

### 2.6 告警面板 (Alerts and Logs)

| 面板 | 目的 | 实现方式 |
|------|------|----------|
| **Active Alerts** | 展示当前告警 | `ALERTS{alertstate="firing"}` 表格 |

---

## 3. 具体技术实现

### 3.1 仪表板配置结构

```json
{
  "dashboard": {
    "title": "WiFi-DensePose Monitoring Dashboard",
    "tags": ["wifi-densepose", "monitoring", "kubernetes"],
    "timezone": "browser",
    "refresh": "30s",
    "schemaVersion": 30,
    "templating": { ... },      // 变量定义
    "panels": [ ... ],          // 面板数组
    "annotations": { ... }      // 注释配置
  }
}
```

### 3.2 模板变量 (Templating)

```json
{
  "templating": {
    "list": [
      {
        "name": "namespace",
        "type": "query",
        "query": "label_values(kube_namespace_info, namespace)",
        "refresh": 1,
        "includeAll": true,
        "allValue": ".*",
        "multi": true,
        "datasource": "Prometheus"
      },
      {
        "name": "pod",
        "type": "query",
        "query": "label_values(kube_pod_info{namespace=~\"$namespace\"}, pod)",
        "refresh": 1,
        "includeAll": true,
        "allValue": ".*",
        "multi": true,
        "datasource": "Prometheus"
      },
      {
        "name": "instance",
        "type": "query",
        "query": "label_values(up, instance)",
        "refresh": 1,
        "includeAll": true,
        "allValue": ".*",
        "multi": true,
        "datasource": "Prometheus"
      }
    ]
  }
}
```

**变量级联关系**：
```
$namespace → 过滤 $pod 的可选值
$pod → 用于基础设施面板查询
$instance → 用于应用状态面板
```

### 3.3 面板类型与配置

#### 3.3.1 Stat 面板 (应用状态)
```json
{
  "id": 2,
  "title": "Application Status",
  "type": "stat",
  "gridPos": {"h": 8, "w": 6, "x": 0, "y": 1},
  "targets": [{
    "expr": "up{job=\"wifi-densepose-app\"}",
    "legendFormat": "{{instance}}"
  }],
  "fieldConfig": {
    "defaults": {
      "color": {"mode": "thresholds"},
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
  },
  "options": {
    "colorMode": "background",
    "textMode": "auto"
  }
}
```

#### 3.3.2 Graph 面板 (时序图)
```json
{
  "id": 7,
  "title": "HTTP Request Rate",
  "type": "graph",
  "targets": [{
    "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m])) by (method, status)",
    "legendFormat": "{{method}} {{status}}"
  }],
  "yAxes": [
    {"label": "Requests/sec", "min": 0},
    {"show": false}
  ]
}
```

#### 3.3.3 Table 面板 (告警列表)
```json
{
  "id": 21,
  "title": "Active Alerts",
  "type": "table",
  "targets": [{
    "expr": "ALERTS{alertstate=\"firing\"}",
    "format": "table",
    "instant": true
  }],
  "transformations": [{
    "id": "organize",
    "options": {
      "excludeByName": {"__name__": true, "Time": true},
      "renameByName": {
        "alertname": "Alert",
        "severity": "Severity",
        "summary": "Summary"
      }
    }
  }]
}
```

### 3.4 注释 (Annotations)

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

**作用**：在图表上标记部署时间点，便于关联指标变化与发布事件。

### 3.5 时间范围与刷新

```json
{
  "time": {
    "from": "now-1h",
    "to": "now"
  },
  "timepicker": {
    "refresh_intervals": ["5s", "10s", "30s", "1m", "5m", "15m", "30m", "1h", "2h", "1d"]
  },
  "refresh": "30s"
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置引用链

```
deploy.sh (行148-153)
├── kubectl create configmap grafana-dashboard
│   └── --from-file=monitoring/grafana-dashboard.json
└── 挂载到 Grafana 容器

prometheus-config.yml
├── scrape_configs
│   └── 所有 metrics 数据源
└── 为 dashboard 提供数据

alerting-rules.yml
├── 告警规则
└── 在 dashboard 的 Active Alerts 面板展示
```

### 4.2 指标数据源映射

| Dashboard Panel | PromQL Query | Data Source |
|-----------------|--------------|-------------|
| Application Status | `up{job="wifi-densepose-app"}` | Prometheus blackbox |
| Request Rate | `rate(http_requests_total[5m])` | Application metrics |
| Error Rate | `http_requests_total{status=~"5.."}` | Application metrics |
| Response Time | `histogram_quantile(0.95, ...)` | Application histogram |
| CPU Usage | `container_cpu_usage_seconds_total` | cAdvisor |
| Memory Usage | `container_memory_working_set_bytes` | cAdvisor |
| Network I/O | `container_network_*_bytes_total` | cAdvisor |
| DB Connections | `pg_stat_database_numbackends` | postgres-exporter |
| Redis Metrics | `redis_connected_clients` | redis-exporter |
| Pod Status | `kube_pod_status_phase` | kube-state-metrics |
| Active Alerts | `ALERTS{alertstate="firing"}` | Prometheus rules |

### 4.3 应用指标暴露点

#### Python API (v1/src/api/main.py)
```python
# 行223-244: 请求日志中间件，记录处理时间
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

**注意**：当前应用使用自定义日志记录，需要集成 Prometheus client 库才能暴露 `http_requests_total` 和 `http_request_duration_seconds_bucket` 指标。

### 4.4 部署配置

#### docker/docker-compose.yml
```yaml
services:
  sensing-server:
    ports:
      - "3000:3000"   # REST API - 用于健康检查
      - "3001:3001"   # WebSocket
```

---

## 5. 依赖与外部交互

### 5.1 依赖组件

```
grafana-dashboard.json
├── Grafana Server
│   ├── Prometheus Data Source
│   │   ├── Prometheus Server
│   │   │   ├── Application Metrics (期望)
│   │   │   ├── cAdvisor (container metrics)
│   │   │   ├── kube-state-metrics (K8s资源)
│   │   │   ├── node-exporter (节点metrics)
│   │   │   ├── postgres-exporter
│   │   │   └── redis-exporter
│   │   └── Alertmanager (告警状态)
│   └── Dashboard Provisioning
└── ConfigMap (K8s部署时)
```

### 5.2 外部系统交互

| 系统 | 交互方式 | 数据流向 |
|------|----------|----------|
| Prometheus | HTTP API | Grafana → Prometheus (查询) |
| Alertmanager | HTTP API | Grafana → Alertmanager (告警状态) |
| Kubernetes | ConfigMap | Dashboard JSON → K8s → Grafana Pod |
| Browser | HTTP/WebSocket | 用户 ← Grafana UI |

### 5.3 数据源配置要求

```yaml
# Grafana Data Source 配置要求
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    url: http://prometheus-server.monitoring.svc.cluster.local
    access: proxy
    isDefault: true
    jsonData:
      timeInterval: "5s"
      httpMethod: POST
      manageAlerts: true
      alertmanagerUid: "alertmanager"
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 应用指标未实际暴露
Dashboard 中大量面板依赖 `http_requests_total` 和 `http_request_duration_seconds_bucket`，但当前应用代码（v1/src/api/main.py）未集成 Prometheus client 库。

**影响**：
- Application Metrics 面板将显示 "No Data"
- Error Rate、Response Time 面板无法工作
- 告警规则也无法触发

#### 6.1.2 硬编码 job 名称
```json
"expr": "up{job=\"wifi-densepose-app\"}"
```
如果 Prometheus 配置中 job 名称不同，面板将无法匹配数据。

#### 6.1.3 schemaVersion 兼容性
```json
"schemaVersion": 30
```
Grafana 版本过低时可能不支持某些面板类型。

### 6.2 边界条件

| 边界场景 | 当前处理 | 潜在问题 |
|----------|----------|----------|
| 多副本部署 | 按 instance 分组 | 副本数变化时图例会动态变化 |
| 命名空间切换 | 变量支持多选 | 选择 "All" 时查询可能变慢 |
| 无数据场景 | 显示 "No Data" | 新部署时用户体验不佳 |
| 高基数指标 | 按 method+status 分组 | 高流量时 cardinality 爆炸 |

### 6.3 改进建议

#### 6.3.1 应用指标集成
在 v1/src/api/main.py 中添加 Prometheus 中间件：

```python
from prometheus_client import Counter, Histogram, generate_latest
from starlette.middleware.base import BaseHTTPMiddleware

# 定义指标
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'status', 'path']
)

REQUEST_DURATION = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration',
    ['method', 'status', 'path'],
    buckets=[.005, .01, .025, .05, .075, .1, .25, .5, .75, 1.0, 2.5, 5.0, 7.5, 10.0]
)

class PrometheusMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        start_time = time.time()
        response = await call_next(request)
        duration = time.time() - start_time
        
        REQUEST_COUNT.labels(
            method=request.method,
            status=response.status_code,
            path=request.url.path
        ).inc()
        
        REQUEST_DURATION.labels(
            method=request.method,
            status=response.status_code,
            path=request.url.path
        ).observe(duration)
        
        return response

# 添加 /metrics 端点
@app.get("/metrics")
async def metrics():
    return Response(generate_latest(), media_type="text/plain")
```

#### 6.3.2 增加业务指标面板
```json
{
  "id": 22,
  "title": "Data Processing Rate",
  "type": "graph",
  "targets": [{
    "expr": "rate(wifi_densepose_data_processed_total[5m])",
    "legendFormat": "Items/sec"
  }]
}
```

#### 6.3.3 增加自定义指标面板
```json
{
  "id": 23,
  "title": "Model Inference Latency",
  "type": "graph",
  "targets": [
    {
      "expr": "histogram_quantile(0.50, rate(wifi_densepose_model_inference_duration_seconds_bucket[5m]))",
      "legendFormat": "P50"
    },
    {
      "expr": "histogram_quantile(0.95, rate(wifi_densepose_model_inference_duration_seconds_bucket[5m]))",
      "legendFormat": "P95"
    }
  ]
}
```

#### 6.3.4 增加日志关联面板
```json
{
  "id": 24,
  "title": "Recent Error Logs",
  "type": "logs",
  "datasource": "Loki",
  "targets": [{
    "expr": "{app=\"wifi-densepose\"} |= \"ERROR\""
  }]
}
```

#### 6.3.5 优化变量查询性能
```json
{
  "name": "pod",
  "query": "label_values(kube_pod_info{namespace=~\"$namespace\",pod=~\"wifi-densepose.*\"}, pod)",
  "refresh": 2  // 改为 on time range change，减少查询频率
}
```

#### 6.3.6 增加阈值与告警线
```json
{
  "fieldConfig": {
    "defaults": {
      "thresholds": {
        "steps": [
          {"color": "green", "value": null},
          {"color": "yellow", "value": 0.5},
          {"color": "red", "value": 1.0}
        ]
      }
    }
  },
  "options": {
    "alertThreshold": true  // 在图表上显示阈值线
  }
}
```

### 6.4 验证清单

- [ ] 在应用中集成 Prometheus client 库
- [ ] 验证所有面板数据正常显示
- [ ] 测试变量过滤功能
- [ ] 验证时间范围切换正常
- [ ] 测试告警注释显示
- [ ] 配置 Loki 数据源并添加日志面板
- [ ] 设置 dashboard 权限与访问控制
- [ ] 配置 dashboard 自动保存与版本控制
