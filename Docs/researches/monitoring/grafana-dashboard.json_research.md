# grafana-dashboard.json 研究文档

## 文件信息
- **路径**: `monitoring/grafana-dashboard.json`
- **大小**: 13,572 bytes
- **格式**: JSON (Grafana Dashboard Schema v30)

---

## 一、场景与职责

### 1.1 核心职责
`grafana-dashboard.json` 是 WiFi-DensePose 应用的 Grafana 监控仪表板配置，提供：

1. **可视化监控**: 将 Prometheus 采集的指标以图表、统计数字、表格形式展示
2. **多维度过滤**: 支持按命名空间（namespace）、Pod、实例（instance）动态筛选
3. **实时刷新**: 30 秒自动刷新，展示最新系统状态
4. **告警集成**: 展示当前活跃的告警状态

### 1.2 应用场景
- **运维值班**: 实时监控生产环境健康状态
- **故障排查**: 快速定位性能瓶颈（CPU、内存、响应时间）
- **容量规划**: 观察资源使用趋势，预测扩容需求
- **业务监控**: 监控数据处理速率、模型推理延迟等业务指标

### 1.3 目标用户
| 用户角色 | 使用场景 |
|----------|----------|
| SRE/运维工程师 | 系统健康监控、故障响应 |
| 开发工程师 | 应用性能分析、问题定位 |
| 产品经理 | 业务指标监控（数据处理量） |
| ML 工程师 | 模型推理延迟监控 |

---

## 二、功能点目的

### 2.1 仪表板结构

```
WiFi-DensePose Monitoring Dashboard
├── System Overview (Row)
│   ├── Application Status (Stat) - 应用可用性
│   ├── Request Rate (Stat) - 请求速率
│   ├── Error Rate (Stat) - 错误率
│   └── Response Time (Stat) - 响应时间
├── Application Metrics (Row)
│   ├── HTTP Request Rate (Graph) - HTTP 请求趋势
│   └── Response Time Distribution (Graph) - 响应时间分布
├── Infrastructure Metrics (Row)
│   ├── CPU Usage (Graph) - CPU 使用率
│   ├── Memory Usage (Graph) - 内存使用率
│   └── Network I/O (Graph) - 网络流量
├── Database Metrics (Row)
│   ├── Database Connections (Graph) - 数据库连接
│   ├── Database Query Performance (Graph) - 查询性能
│   └── Redis Metrics (Graph) - Redis 指标
├── Kubernetes Metrics (Row)
│   ├── Pod Status (Graph) - Pod 状态分布
│   └── Node Resource Usage (Graph) - 节点资源
└── Alerts and Logs (Row)
    └── Active Alerts (Table) - 活跃告警列表
```

### 2.2 Panel 类型说明

| Panel ID | 标题 | 类型 | 用途 |
|----------|------|------|------|
| 1 | System Overview | Row | 分组标题 |
| 2 | Application Status | Stat | 显示应用 up/down 状态 |
| 3 | Request Rate | Stat | 显示当前请求速率 |
| 4 | Error Rate | Stat | 显示错误百分比 |
| 5 | Response Time | Stat | 显示 P95 响应时间 |
| 6 | Application Metrics | Row | 分组标题 |
| 7 | HTTP Request Rate | Graph | 按方法和状态码展示请求趋势 |
| 8 | Response Time Distribution | Graph | P50/P95/P99 响应时间趋势 |
| 9 | Infrastructure Metrics | Row | 分组标题 |
| 10 | CPU Usage | Graph | 各 Pod CPU 使用率 |
| 11 | Memory Usage | Graph | 各 Pod 内存使用（MB） |
| 12 | Network I/O | Graph | 网络收发流量 |
| 13 | Database Metrics | Row | 分组标题 |
| 14 | Database Connections | Graph | 活跃连接数 vs 最大连接数 |
| 15 | Database Query Performance | Graph | 数据库操作速率 |
| 16 | Redis Metrics | Graph | 客户端连接数和命令速率 |
| 17 | Kubernetes Metrics | Row | 分组标题 |
| 18 | Pod Status | Graph | 各阶段 Pod 数量 |
| 19 | Node Resource Usage | Graph | 节点 CPU/内存使用率 |
| 20 | Alerts and Logs | Row | 分组标题 |
| 21 | Active Alerts | Table | 当前活跃告警列表 |

### 2.3 变量模板（Templating）

```json
{
  "templating": {
    "list": [
      {
        "name": "namespace",
        "type": "query",
        "query": "label_values(kube_namespace_info, namespace)",
        "multi": true,
        "includeAll": true
      },
      {
        "name": "pod",
        "type": "query",
        "query": "label_values(kube_pod_info{namespace=~\"$namespace\"}, pod)",
        "multi": true,
        "includeAll": true
      },
      {
        "name": "instance",
        "type": "query",
        "query": "label_values(up, instance)",
        "multi": true,
        "includeAll": true
      }
    ]
  }
}
```

**变量用途**:
- `$namespace`: 选择要监控的 K8s 命名空间
- `$pod`: 选择特定的 Pod（基于选中的 namespace）
- `$instance`: 选择特定的实例地址

---

## 三、具体技术实现

### 3.1 核心 PromQL 查询

#### 3.1.1 应用状态统计 (Panel 2)
```json
{
  "expr": "up{job=\"wifi-densepose-app\"}",
  "legendFormat": "{{instance}}"
}
```
- **可视化**: Stat 面板，阈值 0=red, 1=green
- **映射**: 0 → "Down", 1 → "Up"

#### 3.1.2 错误率计算 (Panel 4)
```json
{
  "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\",status=~\"5..\"}[5m])) / sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m])) * 100",
  "legendFormat": "Error Rate %"
}
```
- **单位**: percent
- **阈值**: 0=green, 1=yellow, 5=red

#### 3.1.3 响应时间百分位 (Panel 5)
```json
{
  "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job=\"wifi-densepose-app\"}[5m])) by (le))",
  "legendFormat": "95th percentile"
}
```
- **单位**: seconds
- **阈值**: 0=green, 0.5=yellow, 1=red

#### 3.1.4 Pod CPU 使用率 (Panel 10)
```json
{
  "expr": "sum(rate(container_cpu_usage_seconds_total{namespace=~\"$namespace\",pod=~\"$pod\"}[5m])) by (pod) * 100",
  "legendFormat": "{{pod}}"
}
```
- **单位**: percent
- **Y 轴范围**: 0-100%

#### 3.1.5 数据库连接 (Panel 14)
```json
[
  {
    "expr": "pg_stat_database_numbackends{datname=\"wifi_densepose\"}",
    "legendFormat": "Active Connections"
  },
  {
    "expr": "pg_settings_max_connections",
    "legendFormat": "Max Connections"
  }
]
```
- **用途**: 监控连接池使用情况，预防连接耗尽

#### 3.1.6 Pod 状态分布 (Panel 18)
```json
{
  "expr": "sum(kube_pod_status_phase{namespace=~\"$namespace\"}) by (phase)",
  "legendFormat": "{{phase}}"
}
```
- **Phase 值**: Pending, Running, Succeeded, Failed, Unknown

#### 3.1.7 活跃告警列表 (Panel 21)
```json
{
  "expr": "ALERTS{alertstate=\"firing\"}",
  "format": "table",
  "instant": true
}
```
- **转换**: 排除 `__name__`, `Time`, `job` 列
- **重命名**: alertname → Alert, severity → Severity

### 3.2 布局配置

```json
{
  "gridPos": {"h": 8, "w": 6, "x": 0, "y": 1}
}
```

**布局参数**:
- `h`: 高度（单位：行，每行约 30px）
- `w`: 宽度（单位：列，总宽 24 列）
- `x`: X 坐标（从左到右）
- `y`: Y 坐标（从上到下）

**布局策略**:
- 顶部统计行：4 个面板，每个 6 列宽（6×4=24）
- 图表行：2 个面板，每个 12 列宽；或 3 个面板，每个 8 列宽
- 告警表格：全宽 24 列

### 3.3 时间配置

```json
{
  "time": {
    "from": "now-1h",
    "to": "now"
  },
  "refresh": "30s",
  "timezone": "browser"
}
```

**配置说明**:
- **默认时间范围**: 最近 1 小时
- **自动刷新**: 30 秒
- **时区**: 使用浏览器本地时区

---

## 四、关键代码路径与文件引用

### 4.1 指标来源映射

| 面板 | PromQL 指标 | 来源代码/Exporter |
|------|-------------|-------------------|
| Application Status | `up` | Prometheus blackbox probe |
| Request Rate | `http_requests_total` | `v1/src/api/main.py` (middleware) |
| Error Rate | `http_requests_total{status=~"5.."}` | `v1/src/api/main.py` (middleware) |
| Response Time | `http_request_duration_seconds_bucket` | `v1/src/api/main.py` (middleware) |
| CPU Usage | `container_cpu_usage_seconds_total` | cAdvisor (kubelet) |
| Memory Usage | `container_memory_working_set_bytes` | cAdvisor (kubelet) |
| Network I/O | `container_network_*_bytes_total` | cAdvisor (kubelet) |
| DB Connections | `pg_stat_database_numbackends` | postgres-exporter |
| Redis Metrics | `redis_connected_clients` | redis-exporter |
| Pod Status | `kube_pod_status_phase` | kube-state-metrics |
| Node Resources | `node_cpu_seconds_total` | node-exporter |
| Active Alerts | `ALERTS` | Prometheus (alerting rules) |

### 4.2 应用指标埋点代码

**文件**: `v1/src/api/main.py` (lines 223-244)
```python
@app.middleware("http")
async def log_requests(request: Request, call_next):
    """Log all requests with timing."""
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

**注意**: 当前应用使用标准日志记录请求，但未直接暴露 Prometheus 格式的 `http_requests_total` 和 `http_request_duration_seconds_bucket` 指标。需要通过以下方式之一实现：

1. **使用 prometheus-fastapi-instrumentator**
   ```python
   from prometheus_fastapi_instrumentator import Instrumentator
   
   Instrumentator().instrument(app).expose(app)
   ```

2. **自定义中间件埋点**
   ```python
   from prometheus_client import Counter, Histogram
   
   http_requests_total = Counter('http_requests_total', 'Total HTTP requests', ['method', 'status'])
   http_request_duration_seconds = Histogram('http_request_duration_seconds', 'HTTP request duration')
   ```

### 4.3 监控配置关联

**文件**: `monitoring/prometheus-config.yml`
```yaml
# WiFi-DensePose Application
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

### 4.4 告警规则关联

**文件**: `monitoring/alerting-rules.yml`
```yaml
- alert: HighErrorRate
  expr: |
    (
      sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
      sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
    ) * 100 > 5
```

**说明**: 告警规则与仪表板使用相同的 PromQL 表达式，确保监控和告警的一致性。

---

## 五、依赖与外部交互

### 5.1 上游依赖

```
┌─────────────────────────────────────────────────────────────────┐
│                      Data Sources                               │
├─────────────────────────────────────────────────────────────────┤
│  Prometheus              │  http://prometheus:9090              │
│  (primary datasource)    │  存储所有指标数据                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              Grafana Dashboard (this file)                      │
│                    Visualization Layer                          │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 外部交互

| 组件 | 交互方式 | 用途 |
|------|----------|------|
| Prometheus | HTTP API (`/api/v1/query`, `/api/v1/query_range`) | 查询指标数据 |
| Alertmanager | N/A (通过 Prometheus 集成) | 告警状态展示 |
| Browser | WebSocket (实时更新) | 自动刷新仪表板 |

### 5.3 导入配置

**方式 1: 通过 Grafana UI 导入**
1. 登录 Grafana → Create → Import
2. 上传 `grafana-dashboard.json` 文件
3. 选择 Prometheus 数据源

**方式 2: 通过 Grafana API**
```bash
curl -X POST \
  http://admin:admin@localhost:3000/api/dashboards/db \
  -H 'Content-Type: application/json' \
  -d @monitoring/grafana-dashboard.json
```

**方式 3: 通过 Kubernetes ConfigMap**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-dashboards
  labels:
    grafana_dashboard: "1"
data:
  wifi-densepose.json: |
    { ... dashboard JSON ... }
```

---

## 六、风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 指标缺失风险
| 面板 | 依赖指标 | 状态 |
|------|----------|------|
| Request Rate | `http_requests_total` | **未实现** - 应用未暴露该指标 |
| Error Rate | `http_requests_total{status=~"5.."}` | **未实现** |
| Response Time | `http_request_duration_seconds_bucket` | **未实现** |
| DB Query Performance | `pg_stat_database_tup_*` | 依赖 postgres-exporter |
| Redis Metrics | `redis_*` | 依赖 redis-exporter |

**影响**: 核心应用监控面板无法显示数据，只能看到基础设施指标。

#### 6.1.2 数据源配置风险
```json
{
  "targets": [
    {
      "expr": "...",
      "datasource": "Prometheus"
    }
  ]
}
```
- 硬编码数据源名称为 `"Prometheus"`
- 如果 Grafana 中配置的数据源名称不同，所有查询将失败

#### 6.1.3 性能风险
| 面板 | 查询 | 潜在问题 |
|------|------|----------|
| HTTP Request Rate | `sum(rate(...[5m])) by (method, status)` | 高基数标签（method × status）可能导致查询缓慢 |
| Active Alerts | `ALERTS{alertstate="firing"}` | 告警数量过多时表格渲染缓慢 |

### 6.2 边界条件

#### 6.2.1 时间范围边界
- **最小有效范围**: 大于 Prometheus `scrape_interval` (10s)
- **推荐范围**: 1h-24h 用于实时监控，7d-30d 用于趋势分析
- **最大范围**: 受 Prometheus `retention.time` (15d) 限制

#### 6.2.2 变量选择边界
- **namespace**: 选择 `".*"` (All) 时查询范围过大
- **pod**: 多选所有 Pod 时，图表线条过多难以阅读

### 6.3 改进建议

#### 6.3.1 高优先级（立即实施）

1. **实现应用指标暴露**
   ```python
   # v1/src/api/main.py
   from prometheus_client import Counter, Histogram, generate_latest, CONTENT_TYPE_LATEST
   from fastapi import Response
   
   # 定义指标
   http_requests_total = Counter(
       'http_requests_total',
       'Total HTTP requests',
       ['method', 'status', 'path']
   )
   
   http_request_duration_seconds = Histogram(
       'http_request_duration_seconds',
       'HTTP request duration',
       ['method', 'path'],
       buckets=[0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]
   )
   
   # 中间件记录指标
   @app.middleware("http")
   async def metrics_middleware(request: Request, call_next):
       start_time = time.time()
       response = await call_next(request)
       duration = time.time() - start_time
       
       http_requests_total.labels(
           method=request.method,
           status=response.status_code,
           path=request.url.path
       ).inc()
       
       http_request_duration_seconds.labels(
           method=request.method,
           path=request.url.path
       ).observe(duration)
       
       return response
   
   # 暴露 /metrics 端点
   @app.get("/metrics")
   async def metrics():
       return Response(
           content=generate_latest(),
           media_type=CONTENT_TYPE_LATEST
       )
   ```

2. **使用变量数据源**
   ```json
   {
     "templating": {
       "list": [
         {
           "name": "datasource",
           "type": "datasource",
           "query": "prometheus"
         }
       ]
     }
   }
   ```
   然后在所有面板中使用 `"datasource": "${datasource}"`。

3. **添加业务指标面板**
   ```json
   {
     "id": 22,
     "title": "Data Processing Rate",
     "type": "graph",
     "targets": [
       {
         "expr": "rate(wifi_densepose_data_processed_total[5m])",
         "legendFormat": "Data points/sec"
       }
     ]
   }
   ```

#### 6.3.2 中优先级（近期实施）

1. **添加日志面板**
   ```json
   {
     "id": 23,
     "title": "Application Logs",
     "type": "logs",
     "datasource": "Loki",
     "targets": [
       {
         "expr": "{app=\"wifi-densepose\"} |= \"$search\""
       }
     ]
   }
   ```

2. **添加链路追踪面板**
   ```json
   {
     "id": 24,
     "title": "Request Traces",
     "type": "traces",
     "datasource": "Tempo",
     "targets": [
       {
         "query": "{service.name=\"wifi-densepose\"}"
       }
     ]
   }
   ```

3. **优化查询性能**
   - 对高基数查询添加 recording rules
   ```yaml
   # recording-rules.yml
   - record: job:http_requests_total:rate5m
     expr: sum(rate(http_requests_total[5m])) by (job, method, status)
   ```

4. **添加异常检测面板**
   ```json
   {
     "id": 25,
     "title": "Anomaly Detection",
     "type": "graph",
     "targets": [
       {
         "expr": "abs(rate(http_requests_total[5m]) - avg_over_time(rate(http_requests_total[5m])[1h:])) > 2 * stddev_over_time(rate(http_requests_total[5m])[1h:])"
       }
     ]
   }
   ```

#### 6.3.3 低优先级（长期规划）

1. **添加自定义插件**
   - 开发 WiFi-DensePose 专用的 Grafana 面板插件
   - 可视化 CSI 数据热力图
   - 3D 姿态估计结果展示

2. **添加告警管理面板**
   - 集成 Alertmanager 数据源
   - 支持告警静默和确认

3. **实现仪表板即代码**
   ```json
   // 使用 Grafonnet 库生成
   local grafana = import 'grafonnet/grafana.libsonnet';
   local dashboard = grafana.dashboard;
   
   dashboard.new('WiFi-DensePose')
     .addPanel(...)
   ```

### 6.4 验证清单

- [ ] 确认所有 PromQL 查询在 Prometheus 控制台可正常执行
- [ ] 验证数据源名称与 Grafana 配置匹配
- [ ] 测试变量筛选器功能（namespace、pod、instance）
- [ ] 验证自动刷新功能（30s）
- [ ] 测试不同时间范围下的图表渲染
- [ ] 验证阈值和颜色映射正确性
- [ ] 确认移动端访问体验
- [ ] 测试导出为 PDF/PNG 功能
