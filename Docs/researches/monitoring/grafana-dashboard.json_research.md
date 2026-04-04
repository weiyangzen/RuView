# grafana-dashboard.json 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`grafana-dashboard.json` 是 WiFi-DensePose 监控系统的 Grafana 仪表板配置，提供可视化的系统状态监控界面。

### 1.2 核心职责
- **可视化监控**：将 Prometheus 指标转换为图形化展示
- **实时洞察**：30秒自动刷新，提供近实时系统状态
- **多维分析**：支持命名空间、Pod、实例多维度筛选
- **告警联动**：展示活跃告警状态

### 1.3 仪表板架构
```
Dashboard
├── System Overview (行)
│   ├── Application Status (状态面板)
│   ├── Request Rate (统计面板)
│   ├── Error Rate (统计面板)
│   └── Response Time (统计面板)
├── Application Metrics (行)
│   ├── HTTP Request Rate (时序图)
│   └── Response Time Distribution (时序图)
├── Infrastructure Metrics (行)
│   ├── CPU Usage (时序图)
│   ├── Memory Usage (时序图)
│   └── Network I/O (时序图)
├── Database Metrics (行)
│   ├── Database Connections (时序图)
│   ├── Database Query Performance (时序图)
│   └── Redis Metrics (时序图)
├── Kubernetes Metrics (行)
│   ├── Pod Status (时序图)
│   └── Node Resource Usage (时序图)
└── Alerts and Logs (行)
    └── Active Alerts (表格)
```

---

## 2. 功能点目的

### 2.1 系统概览面板 (System Overview)

#### Application Status (ID: 2)
```json
{
  "type": "stat",
  "targets": [{
    "expr": "up{job=\"wifi-densepose-app\"}"
  }],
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
- **目的**：直观显示应用实例存活状态
- **视觉设计**：红/绿背景色，文本映射 Up/Down
- **阈值逻辑**：0=红色(Down)，1=绿色(Up)

#### Request Rate (ID: 3)
```json
{
  "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m]))",
  "fieldConfig": {
    "unit": "reqps",
    "thresholds": {
      "steps": [
        {"color": "green", "value": 0},
        {"color": "yellow", "value": 100},
        {"color": "red", "value": 1000}
      ]
    }
  }
}
```
- **目的**：显示每秒请求数（RPS）
- **单位**：reqps（requests per second）
- **阈值**：<100绿色，100-1000黄色，>1000红色

#### Error Rate (ID: 4)
```json
{
  "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\",status=~\"5..\"}[5m])) / sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m])) * 100"
}
```
- **目的**：计算 HTTP 5xx 错误率百分比
- **阈值**：<1%绿色，1-5%黄色，>5%红色

#### Response Time (ID: 5)
```json
{
  "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job=\"wifi-densepose-app\"}[5m])) by (le))"
}
```
- **目的**：显示 P95 响应时间
- **单位**：秒（s）
- **阈值**：<0.5s绿色，0.5-1s黄色，>1s红色

### 2.2 应用指标面板 (Application Metrics)

#### HTTP Request Rate (ID: 7)
```json
{
  "type": "graph",
  "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m])) by (method, status)",
  "legendFormat": "{{method}} {{status}}"
}
```
- **目的**：按 HTTP 方法和状态码分解请求量
- **可视化**：多线时序图
- **维度**：method (GET/POST), status (200/404/500等)

#### Response Time Distribution (ID: 8)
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
- **目的**：展示响应时间分布（P50/P95/P99）
- **用途**：识别长尾延迟问题

### 2.3 基础设施指标 (Infrastructure Metrics)

#### CPU Usage (ID: 10)
```json
{
  "expr": "sum(rate(container_cpu_usage_seconds_total{namespace=~\"$namespace\",pod=~\"$pod\"}[5m])) by (pod) * 100",
  "yAxes": [{"label": "CPU %", "min": 0, "max": 100}]
}
```
- **目的**：容器 CPU 使用率
- **变量依赖**：`$namespace`, `$pod` 模板变量

#### Memory Usage (ID: 11)
```json
{
  "expr": "sum(container_memory_working_set_bytes{namespace=~\"$namespace\",pod=~\"$pod\"}) by (pod) / 1024 / 1024",
  "yAxes": [{"label": "Memory (MB)", "min": 0}]
}
```
- **目的**：容器内存使用（MB）
- **指标说明**：working_set_bytes 包含缓存，比 rss 更全面

#### Network I/O (ID: 12)
```json
{
  "targets": [
    {
      "expr": "sum(rate(container_network_receive_bytes_total...))",
      "legendFormat": "{{pod}} RX"
    },
    {
      "expr": "sum(rate(container_network_transmit_bytes_total...))",
      "legendFormat": "{{pod}} TX"
    }
  ]
}
```
- **目的**：网络收发流量
- **单位**：Bytes/sec

### 2.4 数据库指标 (Database Metrics)

#### Database Connections (ID: 14)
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
- **目的**：监控数据库连接池使用
- **对比**：活跃连接 vs 最大连接限制

#### Database Query Performance (ID: 15)
```json
{
  "targets": [
    {"expr": "rate(pg_stat_database_tup_fetched{datname=\"wifi_densepose\"}[5m])"},
    {"expr": "rate(pg_stat_database_tup_inserted{datname=\"wifi_densepose\"}[5m])"},
    {"expr": "rate(pg_stat_database_tup_updated{datname=\"wifi_densepose\"}[5m])"}
  ]
}
```
- **目的**：数据库操作吞吐量
- **指标**：Tuple Fetch/Insert/Update 速率

#### Redis Metrics (ID: 16)
```json
{
  "targets": [
    {
      "expr": "redis_connected_clients",
      "legendFormat": "Connected Clients"
    },
    {
      "expr": "rate(redis_total_commands_processed_total[5m])",
      "legendFormat": "Commands/sec"
    }
  ]
}
```
- **目的**：Redis 连接和命令处理速率

### 2.5 Kubernetes 指标 (Kubernetes Metrics)

#### Pod Status (ID: 18)
```json
{
  "expr": "sum(kube_pod_status_phase{namespace=~\"$namespace\"}) by (phase)",
  "legendFormat": "{{phase}}"
}
```
- **目的**：按阶段统计 Pod 数量
- **阶段**：Running/Pending/Succeeded/Failed/Unknown

#### Node Resource Usage (ID: 19)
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
- **目的**：节点级资源使用率

### 2.6 告警面板 (Alerts and Logs)

#### Active Alerts (ID: 21)
```json
{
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
- **目的**：展示当前触发的告警
- **特殊指标**：`ALERTS` 是 Prometheus 内置指标
- **变换**：字段重命名和隐藏

---

## 3. 具体技术实现

### 3.1 模板变量 (Templating)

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
        "multi": true
      }
    ]
  }
}
```

#### 变量说明
| 变量 | 类型 | 查询 | 用途 |
|------|------|------|------|
| namespace | query | kube_namespace_info | 筛选 K8s 命名空间 |
| pod | query | kube_pod_info | 筛选 Pod 名称 |
| instance | query | up | 筛选实例地址 |

#### 级联筛选
- `pod` 变量依赖 `namespace`：`namespace=~"$namespace"`
- 实现动态下拉选项联动

### 3.2 面板配置详解

#### Grid 布局系统
```json
{
  "gridPos": {"h": 8, "w": 6, "x": 0, "y": 1}
}
```
- **h**: 高度（单位：行）
- **w**: 宽度（单位：列，总24列）
- **x**: 水平位置
- **y**: 垂直位置

#### 阈值配置
```json
{
  "fieldConfig": {
    "defaults": {
      "color": {"mode": "thresholds"},
      "thresholds": {
        "mode": "absolute",
        "steps": [
          {"color": "green", "value": null},
          {"color": "yellow", "value": 100},
          {"color": "red", "value": 1000}
        ]
      }
    }
  }
}
```

### 3.3 注释 (Annotations)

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
- **用途**：在图表上标记部署事件
- **触发条件**：Deployment 版本变更

---

## 4. 关键代码路径与文件引用

### 4.1 指标来源

| 面板 | 指标 | 来源 | 相关代码 |
|------|------|------|----------|
| Application Status | up | Prometheus | `v1/src/api/main.py` 健康端点 |
| Request Rate | http_requests_total | 应用/中间件 | `v1/src/api/main.py` 请求日志中间件 |
| CPU Usage | container_cpu_* | cAdvisor | K8s 自动收集 |
| DB Connections | pg_stat_* | postgres_exporter | 数据库自动暴露 |
| Pod Status | kube_pod_* | kube-state-metrics | K8s API |

### 4.2 应用代码关联

#### 请求中间件
```python
# v1/src/api/main.py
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
    # 此处应添加 Prometheus 指标记录
```

#### 健康检查
```python
# v1/src/api/routers/health.py
@router.get("/live")
async def liveness_check():
    return {"status": "alive"}  # 对应 up 指标探测
```

### 4.3 Prometheus 配置关联

```yaml
# monitoring/prometheus-config.yml
scrape_configs:
  - job_name: 'wifi-densepose-app'
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
            - wifi-densepose
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 组件 | 版本要求 | 用途 |
|------|----------|------|
| Grafana | >=8.0 | 仪表板渲染 |
| Prometheus | >=2.30 | 数据源 |
| Prometheus Data Source | - | Grafana 数据源插件 |

### 5.2 数据源配置

```json
{
  "datasource": "Prometheus"
}
```
- 假设 Grafana 中已配置名为 "Prometheus" 的数据源
- 实际部署时需要确保数据源名称匹配

### 5.3 指标依赖矩阵

| 面板组 | 依赖 Exporter | 必需性 |
|--------|---------------|--------|
| System Overview | 应用内置 | 必需 |
| Infrastructure | cAdvisor | 必需 |
| Database | postgres_exporter | 可选 |
| Redis | redis_exporter | 可选 |
| Kubernetes | kube-state-metrics | 必需 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 指标缺失
- **http_requests_total** 和 **http_request_duration_seconds_bucket** 在代码中未找到 Prometheus 客户端实现
- **影响**：Request Rate、Error Rate、Response Time 面板显示为空

#### 6.1.2 硬编码数据源
```json
"datasource": "Prometheus"
```
- 如果 Grafana 中数据源名称不同，所有面板无法工作

#### 6.1.3 缺少单位转换
- Network I/O 使用 bytes/sec，大流量时数值过大难以阅读
- **建议**：使用 KB/s 或 MB/s

#### 6.1.4 无告警阈值可视化
- 面板阈值与 alerting-rules.yml 中的阈值不一致
- **风险**：监控显示绿色但实际已触发告警

### 6.2 边界条件

#### 6.2.1 变量无值时
- 如果命名空间没有 Pod，`pod` 变量为空列表
- **表现**：部分面板显示 "No data"

#### 6.2.2 多实例聚合
- 当前查询使用 `sum()` 聚合，可能掩盖单实例问题
- **建议**：添加实例级别面板

#### 6.2.3 时间范围
- 默认时间范围 `now-1h`，可能错过长期趋势
- **建议**：添加7天/30天视图链接

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加 Prometheus 指标暴露**
```python
# v1/src/api/main.py
from prometheus_client import Counter, Histogram, generate_latest

http_requests_total = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'status']
)

http_request_duration_seconds = Histogram(
    'http_request_duration_seconds',
    'HTTP request duration',
    ['method', 'path']
)

@app.middleware("http")
async def prometheus_metrics(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    duration = time.time() - start
    
    http_requests_total.labels(
        method=request.method,
        status=response.status_code
    ).inc()
    
    http_request_duration_seconds.labels(
        method=request.method,
        path=request.url.path
    ).observe(duration)
    
    return response

@app.get("/metrics")
async def metrics():
    return Response(generate_latest())
```

2. **使用变量数据源**
```json
{
  "templating": {
    "list": [{
      "name": "datasource",
      "type": "datasource",
      "query": "prometheus"
    }]
  }
}
```

3. **优化网络单位**
```json
{
  "fieldConfig": {
    "defaults": {
      "unit": "Bps"  // Grafana 自动转换为 KB/s, MB/s
    }
  }
}
```

#### 6.3.2 中期改进

1. **添加业务指标面板**
```json
{
  "title": "CSI Processing Rate",
  "targets": [{
    "expr": "rate(wifi_densepose_csi_processed_total[5m])"
  }]
}
```

2. **添加 SLO 面板**
```json
{
  "title": "Error Rate vs SLO",
  "targets": [
    {
      "expr": "sum(rate(http_requests_total{status=~\"5..\"}[5m])) / sum(rate(http_requests_total[5m]))",
      "legendFormat": "Actual Error Rate"
    },
    {
      "expr": "0.001",  // 99.9% SLO
      "legendFormat": "SLO Threshold"
    }
  ]
}
```

3. **添加日志关联**
```json
{
  "links": [{
    "title": "View Logs",
    "url": "/explore?orgId=1&left=${__url_time_range}&pane-type=logs&query={app=\"wifi-densepose\"}"
  }]
}
```

#### 6.3.3 长期改进

1. **统一阈值管理**
   - 创建共享阈值配置
   - 告警规则和仪表板使用相同阈值

2. **添加追踪关联**
   - 集成 Jaeger/Tempo
   - 从指标跳转到分布式追踪

3. **机器学习预测**
   - 集成 Grafana ML 插件
   - 预测资源使用趋势

### 6.4 验证清单

- [ ] 应用代码实现 Prometheus 指标暴露
- [ ] Grafana 数据源名称与配置匹配
- [ ] 所有面板显示有效数据
- [ ] 模板变量级联筛选正常
- [ ] 阈值与告警规则一致
- [ ] 移动端显示正常
- [ ] 导出/导入功能测试
