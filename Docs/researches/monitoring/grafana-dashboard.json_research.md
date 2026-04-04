# Grafana Dashboard 配置研究文档

## 文件信息
- **文件路径**: `monitoring/grafana-dashboard.json`
- **文件大小**: 13,572 bytes
- **文件类型**: Grafana Dashboard JSON (Schema v30)

---

## 一、场景与职责

### 1.1 使用场景

`grafana-dashboard.json` 是 WiFi-DensePose 应用的 Grafana 仪表板配置，用于：

1. **实时监控可视化**: 在 Grafana 中展示应用和基础设施的实时指标
2. **运维值班监控**: 为 SRE/运维团队提供统一的可视化监控界面
3. **故障排查**: 通过多维度指标关联分析快速定位问题
4. **性能分析**: 分析历史趋势，识别性能瓶颈
5. **容量规划**: 基于资源使用趋势进行扩容决策

### 1.2 核心职责

- **指标可视化**: 将 Prometheus 采集的指标以图表形式展示
- **状态概览**: 提供系统整体健康状态的一览视图
- **钻取分析**: 支持从概览到详细指标的层层深入
- **告警展示**: 集成当前活动告警的展示
- **变量过滤**: 支持按命名空间、Pod、实例等维度过滤

---

## 二、功能点目的

### 2.1 仪表板结构

| 区域 (Row) | 面板数量 | 功能描述 |
|-----------|---------|---------|
| System Overview | 4 | 应用状态、请求率、错误率、响应时间概览 |
| Application Metrics | 2 | HTTP 请求详情、响应时间分布 |
| Infrastructure Metrics | 3 | CPU、内存、网络 I/O |
| Database Metrics | 3 | 数据库连接、查询性能、Redis 指标 |
| Kubernetes Metrics | 2 | Pod 状态、节点资源使用 |
| Alerts and Logs | 1 | 活动告警列表 |

### 2.2 变量模板 (Templating)

```json
{
  "templating": {
    "list": [
      {
        "name": "namespace",
        "type": "query",
        "query": "label_values(kube_namespace_info, namespace)"
      },
      {
        "name": "pod",
        "type": "query",
        "query": "label_values(kube_pod_info{namespace=~\"$namespace\"}, pod)"
      },
      {
        "name": "instance",
        "type": "query",
        "query": "label_values(up, instance)"
      }
    ]
  }
}
```

**变量用途**:
- `$namespace`: 过滤特定 Kubernetes 命名空间
- `$pod`: 过滤特定 Pod
- `$instance`: 过滤特定实例

### 2.3 各面板详细说明

#### 2.3.1 System Overview 区域

| 面板 ID | 标题 | 类型 | 用途 |
|--------|------|------|------|
| 2 | Application Status | Stat | 应用上下线状态（红/绿） |
| 3 | Request Rate | Stat | 当前请求速率 (reqps) |
| 4 | Error Rate | Stat | 当前错误率百分比 |
| 5 | Response Time | Stat | P95 响应时间 |

**阈值配置示例**:
```json
{
  "thresholds": {
    "steps": [
      {"color": "green", "value": 0},
      {"color": "yellow", "value": 1},
      {"color": "red", "value": 5}
    ]
  }
}
```

#### 2.3.2 Application Metrics 区域

| 面板 ID | 标题 | 类型 | 查询 |
|--------|------|------|------|
| 7 | HTTP Request Rate | Graph | `sum(rate(http_requests_total{job="wifi-densepose-app"}[5m])) by (method, status)` |
| 8 | Response Time Distribution | Graph | P50/P95/P99 延迟百分位 |

#### 2.3.3 Infrastructure Metrics 区域

| 面板 ID | 标题 | 类型 | 查询 |
|--------|------|------|------|
| 10 | CPU Usage | Graph | `sum(rate(container_cpu_usage_seconds_total{namespace=~"$namespace",pod=~"$pod"}[5m])) by (pod) * 100` |
| 11 | Memory Usage | Graph | `sum(container_memory_working_set_bytes{namespace=~"$namespace",pod=~"$pod"}) by (pod) / 1024 / 1024` |
| 12 | Network I/O | Graph | RX/TX 字节速率 |

#### 2.3.4 Database Metrics 区域

| 面板 ID | 标题 | 类型 | 查询 |
|--------|------|------|------|
| 14 | Database Connections | Graph | `pg_stat_database_numbackends{datname="wifi_densepose"}` |
| 15 | Database Query Performance | Graph | 元组操作速率 (Fetched/Inserted/Updated) |
| 16 | Redis Metrics | Graph | 连接数和命令速率 |

#### 2.3.5 Kubernetes Metrics 区域

| 面板 ID | 标题 | 类型 | 查询 |
|--------|------|------|------|
| 18 | Pod Status | Graph | `sum(kube_pod_status_phase{namespace=~"$namespace"}) by (phase)` |
| 19 | Node Resource Usage | Graph | CPU 和内存使用率 |

#### 2.3.6 Alerts and Logs 区域

| 面板 ID | 标题 | 类型 | 查询 |
|--------|------|------|------|
| 21 | Active Alerts | Table | `ALERTS{alertstate="firing"}` |

---

## 三、具体技术实现

### 3.1 Grafana 面板类型

| 类型 | 用途 | 本仪表板使用 |
|-----|------|------------|
| `row` | 分组/折叠区域 | System Overview, Application Metrics 等 |
| `stat` | 单值展示 | Application Status, Request Rate, Error Rate, Response Time |
| `graph` | 时序图表 | HTTP Request Rate, CPU Usage, Pod Status 等 |
| `table` | 表格展示 | Active Alerts |

### 3.2 网格布局系统

```json
{
  "gridPos": {
    "h": 8,    // 高度（行数）
    "w": 6,    // 宽度（列数，总 24 列）
    "x": 0,    // X 坐标
    "y": 1     // Y 坐标
  }
}
```

**布局策略**:
- 每行 24 列，可放置 4 个宽度为 6 的面板
- 行标题 (row) 高度为 1，内容面板高度为 8
- 通过 `y` 坐标控制垂直位置

### 3.3 数据源配置

```json
{
  "targets": [
    {
      "expr": "up{job=\"wifi-densepose-app\"}",
      "legendFormat": "{{instance}}",
      "refId": "A",
      "datasource": "Prometheus"
    }
  ]
}
```

**数据源**: 默认使用名为 "Prometheus" 的数据源

### 3.4 PromQL 查询模式

#### 3.4.1 速率计算
```json
{
  "expr": "sum(rate(http_requests_total{job=\"wifi-densepose-app\"}[5m]))"
}
```
- `rate()`: 计算每秒变化率
- `[5m]`: 5 分钟时间范围
- `sum()`: 聚合所有实例

#### 3.4.2 百分位计算
```json
{
  "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job=\"wifi-densepose-app\"}[5m])) by (le))"
}
```
- `histogram_quantile()`: 从直方图计算百分位
- `by (le)`: 按 less-than-or-equal 边界分组

#### 3.4.3 变量过滤
```json
{
  "expr": "sum(rate(container_cpu_usage_seconds_total{namespace=~\"$namespace\",pod=~\"$pod\"}[5m])) by (pod) * 100"
}
```
- `=~`: 正则匹配操作符
- `$namespace`: 模板变量替换

### 3.5 可视化配置

#### 3.5.1 Stat 面板配置
```json
{
  "fieldConfig": {
    "defaults": {
      "color": {
        "mode": "thresholds"
      },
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

#### 3.5.2 Graph 面板配置
```json
{
  "yAxes": [
    {"label": "CPU %", "min": 0, "max": 100},
    {"show": false}
  ],
  "xAxis": {"show": true},
  "legend": {"show": true, "values": true, "current": true}
}
```

#### 3.5.3 Table 面板配置
```json
{
  "transformations": [
    {
      "id": "organize",
      "options": {
        "excludeByName": {
          "__name__": true,
          "Time": true
        },
        "renameByName": {
          "alertname": "Alert",
          "severity": "Severity"
        }
      }
    }
  ]
}
```

### 3.6 注释 (Annotations)

```json
{
  "annotations": {
    "list": [
      {
        "name": "Deployments",
        "datasource": "Prometheus",
        "expr": "increase(kube_deployment_status_observed_generation{namespace=~\"$namespace\"}[1m])",
        "iconColor": "green",
        "titleFormat": "Deployment: {{deployment}}"
      }
    ]
  }
}
```

**用途**: 在图表上标记部署事件，帮助关联版本变更与指标变化

---

## 四、关键代码路径与文件引用

### 4.1 配置引用关系

```
prometheus-config.yml (指标数据源)
    └── grafana-dashboard.json (可视化展示)
        └── Grafana Server
            └── 用户浏览器
```

### 4.2 应用代码中的指标暴露

**HTTP 请求中间件** (`v1/src/api/main.py`):
```python
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = asyncio.get_event_loop().time()
    response = await call_next(request)
    process_time = asyncio.get_event_loop().time() - start_time
    
    # 记录请求信息，被 Prometheus 客户端库捕获
    logger.info(
        f"{request.method} {request.url.path} - "
        f"Status: {response.status_code} - "
        f"Time: {process_time:.3f}s"
    )
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

**指标服务** (`v1/src/services/metrics.py`):
```python
class MetricsService:
    def _initialize_standard_metrics(self):
        self._metrics.update({
            "app_requests_total": MetricSeries(
                "app_requests_total", "Total HTTP requests", "count"
            ),
            "app_request_duration": MetricSeries(
                "app_request_duration", "HTTP request duration", "seconds"
            ),
            # ... 其他指标
        })
```

### 4.3 健康检查集成

**健康检查端点** (`v1/src/api/routers/health.py`):
```python
@router.get("/health", response_model=SystemHealth)
async def health_check(request: Request):
    # 返回组件健康状态
    # 被 Grafana 的 Application Status 面板使用
```

### 4.4 服务编排器指标

**服务编排器** (`v1/src/services/orchestrator.py`):
```python
async def get_service_metrics(self) -> Dict[str, Any]:
    """Get metrics from all services."""
    metrics = {}
    for name, service in self._services.items():
        if hasattr(service, 'get_metrics'):
            metrics[name] = await service.get_metrics()
    return metrics
```

---

## 五、依赖与外部交互

### 5.1 依赖组件

| 组件 | 版本要求 | 用途 |
|-----|---------|------|
| Grafana | v9.0+ | 仪表板展示 |
| Prometheus | v2.40+ | 指标数据源 |
| Prometheus Node Exporter | v1.5+ | 节点指标 |
| kube-state-metrics | v2.8+ | K8s 资源指标 |
| postgres-exporter | v0.12+ | 数据库指标 |
| redis-exporter | v1.48+ | Redis 指标 |

### 5.2 数据源配置

```yaml
# Grafana 数据源配置示例
datasources:
  - name: Prometheus
    type: prometheus
    url: http://prometheus:9090
    access: proxy
    isDefault: true
```

### 5.3 指标命名约定

| 指标类型 | 命名模式 | 示例 |
|---------|---------|------|
| Counter | `*_total` | `http_requests_total` |
| Gauge | `*_bytes`, `*_seconds` | `container_memory_working_set_bytes` |
| Histogram | `*_bucket`, `*_sum`, `*_count` | `http_request_duration_seconds_bucket` |
| Summary | `*_sum`, `*_count` | - |

### 5.4 仪表板部署方式

1. **ConfigMap 挂载** (Kubernetes):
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

2. **Grafana API 导入**:
```bash
curl -X POST \
  http://grafana:3000/api/dashboards/db \
  -H "Content-Type: application/json" \
  -d @grafana-dashboard.json
```

3. **Provisioning 配置**:
```yaml
# /etc/grafana/provisioning/dashboards/dashboards.yml
apiVersion: 1
providers:
  - name: 'default'
    folder: 'WiFi-DensePose'
    options:
      path: /var/lib/grafana/dashboards
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 查询性能风险
- **风险**: 某些 PromQL 查询（如 `histogram_quantile`）在大数据量时性能较差
- **影响**: 仪表板加载缓慢或超时
- **缓解**: 已使用 5m 时间范围限制数据量
- **建议**: 对高频指标启用 Prometheus Recording Rules

#### 6.1.2 变量依赖风险
- **风险**: `$pod` 变量依赖于 `$namespace` 变量
- **影响**: 如果 namespace 选择为空，pod 列表也为空
- **建议**: 增加变量默认值或 "All" 选项

#### 6.1.3 阈值硬编码风险
- **风险**: 阈值（如 Error Rate > 5%）在 JSON 中硬编码
- **影响**: 不同环境需要不同阈值时难以调整
- **建议**: 使用 Grafana 变量或文本面板说明阈值调整方法

### 6.2 边界条件

#### 6.2.1 数据缺失场景
- 新部署的 Pod 在前 5 分钟内 `rate()` 查询可能返回空值
- Pod 重启后历史数据中断

#### 6.2.2 高基数问题
- `http_requests_total` 按 `method` 和 `status` 分组
- 如果标签基数过高，可能导致查询缓慢

### 6.3 改进建议

#### 6.3.1 增加业务指标面板
```json
{
  "title": "Pose Detection Rate",
  "targets": [{
    "expr": "rate(wifi_densepose_pose_detections_total[5m])"
  }]
}
```

#### 6.3.2 增加日志关联
```json
{
  "title": "Recent Errors",
  "type": "logs",
  "datasource": "Loki",
  "targets": [{
    "expr": "{app=\"wifi-densepose\"} |= \"ERROR\""
  }]
}
```

#### 6.3.3 增加告警状态面板
```json
{
  "title": "Alert Status",
  "type": "alertlist",
  "options": {
    "show": "current",
    "stateFilter": ["alerting", "pending"]
  }
}
```

#### 6.3.4 增加链路追踪集成
```json
{
  "title": "Trace View",
  "type": "traces",
  "datasource": "Tempo",
  "query": "${__trace_id}"
}
```

#### 6.3.5 增加自定义时间范围
```json
{
  "time": {
    "from": "now-1h",
    "to": "now"
  },
  "timepicker": {
    "refresh_intervals": ["5s", "10s", "30s", "1m", "5m"]
  }
}
```

### 6.4 监控盲区

| 盲区 | 影响 | 建议 |
|-----|------|------|
| 无 CSI 信号质量面板 | 无法监控 WiFi 信号质量 | 增加 CSI SNR、RSSI 指标面板 |
| 无模型性能面板 | 无法监控模型推理精度 | 增加模型精度、置信度分布面板 |
| 无用户体验面板 | 无法监控端到端延迟 | 增加从请求到响应的完整链路延迟 |

---

## 七、相关文件索引

### 7.1 直接相关文件
- `monitoring/prometheus-config.yml` - Prometheus 配置（数据源）
- `monitoring/alerting-rules.yml` - 告警规则配置
- `logging/fluentd-config.yml` - 日志配置（可与 Loki 集成）

### 7.2 应用代码相关文件
- `v1/src/services/metrics.py` - 应用指标服务
- `v1/src/api/main.py` - API 主应用（中间件记录请求）
- `v1/src/api/routers/health.py` - 健康检查端点

### 7.3 部署相关文件
- `docker/docker-compose.yml` - 包含 Grafana 服务定义
- `v1/src/config/settings.py` - 监控配置开关

---

## 八、总结

`grafana-dashboard.json` 是 WiFi-DensePose 可观测性体系的可视化核心，通过 21 个精心设计的面板实现了：

1. **分层监控**: 从系统概览到详细指标的层次化展示
2. **多维过滤**: 支持命名空间、Pod、实例维度的灵活过滤
3. **实时反馈**: 30 秒自动刷新确保数据实时性
4. **告警集成**: 活动告警面板与 Prometheus Alertmanager 联动

该仪表板与 Prometheus、Alertmanager 形成完整的监控闭环，为运维团队提供直观的系统状态视图。
