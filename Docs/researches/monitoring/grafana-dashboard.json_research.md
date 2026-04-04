# grafana-dashboard.json 深度研究文档

## 文件基本信息

- **文件路径**: `monitoring/grafana-dashboard.json`
- **文件大小**: 13,572 bytes
- **文件类型**: Grafana Dashboard JSON Model
- **所属系统**: WiFi-DensePose 监控可视化系统
- **Grafana 版本兼容**: SchemaVersion 30 (Grafana 8.x+)

---

## 1. 场景与职责

### 1.1 核心场景

`grafana-dashboard.json` 是 WiFi-DensePose 系统的 Grafana 仪表板配置文件，提供系统运行状态的实时可视化界面。该仪表板面向运维人员、开发人员和业务团队，提供从系统概览到详细指标的多层级监控视图。

### 1.2 主要职责

1. **系统健康概览**: 提供应用状态、请求速率、错误率、响应时间等关键指标的一目了然的视图
2. **基础设施监控**: 展示 CPU、内存、网络 I/O 等资源使用情况
3. **数据存储监控**: 展示数据库连接、查询性能、Redis 状态等
4. **Kubernetes 监控**: 展示 Pod 状态、节点资源使用等集群信息
5. **告警可视化**: 实时展示当前激活的告警列表

### 1.3 目标用户

| 用户角色 | 关注面板 | 使用场景 |
|----------|----------|----------|
| 运维工程师 | 全部 | 系统监控、故障排查 |
| 开发人员 | Application Metrics | 性能优化、问题定位 |
| 业务团队 | Business Logic | 数据处理状态监控 |
| 安全团队 | Security Alerts | 安全事件监控 |

---

## 2. 功能点目的

### 2.1 仪表板基础配置

#### 2.1.1 元数据配置
```json
{
  "title": "WiFi-DensePose Monitoring Dashboard",
  "tags": ["wifi-densepose", "monitoring", "kubernetes"],
  "style": "dark",
  "timezone": "browser",
  "refresh": "30s",
  "schemaVersion": 30
}
```

- **主题风格**: Dark 模式，适合监控室长时间观看
- **时区**: 跟随浏览器，支持全球化团队
- **自动刷新**: 30 秒间隔，平衡实时性与性能
- **时间范围**: 默认 `now-1h` 到 `now`，适合故障排查

#### 2.1.2 模板变量（Templating）

仪表板配置了 3 个动态模板变量，支持多维度数据筛选：

| 变量名 | 类型 | 查询来源 | 用途 |
|--------|------|----------|------|
| namespace | Query | `label_values(kube_namespace_info, namespace)` | 筛选命名空间 |
| pod | Query | `label_values(kube_pod_info{namespace=~"$namespace"}, pod)` | 筛选 Pod |
| instance | Query | `label_values(up, instance)` | 筛选实例 |

**级联筛选逻辑**: namespace → pod，实现从集群到实例的逐级下钻

### 2.2 面板组（Panel Groups）

#### 2.2.1 System Overview（系统概览）

包含 4 个 Stat 面板，展示最关键的系统指标：

**Application Status (ID: 2)**
- **类型**: Stat
- **指标**: `up{job="wifi-densepose-app"}`
- **可视化**: 背景色根据状态变化（0=红色/Down, 1=绿色/Up）
- **阈值**: 
  - 0: 红色 (Down)
  - 1: 绿色 (Up)
- **用途**: 快速识别服务可用性

**Request Rate (ID: 3)**
- **类型**: Stat
- **指标**: `sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))`
- **单位**: reqps (requests per second)
- **阈值**:
  - 0-100: 绿色
  - 100-1000: 黄色
  - >1000: 红色
- **用途**: 监控流量负载

**Error Rate (ID: 4)**
- **类型**: Stat
- **指标**: 5xx 错误率百分比
- **PromQL**:
  ```promql
  sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) / 
  sum(rate(http_requests_total{job="wifi-densepose-app"}[5m])) * 100
  ```
- **阈值**:
  - 0-1%: 绿色
  - 1-5%: 黄色
  - >5%: 红色
- **用途**: 监控服务质量

**Response Time (ID: 5)**
- **类型**: Stat
- **指标**: P95 响应时间
- **PromQL**:
  ```promql
  histogram_quantile(0.95, 
    sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)
  )
  ```
- **单位**: 秒
- **阈值**:
  - 0-0.5s: 绿色
  - 0.5-1s: 黄色
  - >1s: 红色
- **用途**: 监控响应性能

#### 2.2.2 Application Metrics（应用指标）

**HTTP Request Rate (ID: 7)**
- **类型**: Graph (时序图)
- **指标**: 按方法和状态码分组的请求速率
- **PromQL**:
  ```promql
  sum(rate(http_requests_total{job="wifi-densepose-app"}[5m])) by (method, status)
  ```
- **图例**: `{{method}} {{status}}`
- **用途**: 分析流量模式和错误分布

**Response Time Distribution (ID: 8)**
- **类型**: Graph
- **指标**: P50、P95、P99 响应时间
- **PromQL**:
  ```promql
  # P50
  histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le))
  # P95
  histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le))
  # P99
  histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le))
  ```
- **用途**: 分析延迟分布和长尾问题

#### 2.2.3 Infrastructure Metrics（基础设施指标）

**CPU Usage (ID: 10)**
- **类型**: Graph
- **指标**: 容器 CPU 使用率
- **PromQL**:
  ```promql
  sum(rate(container_cpu_usage_seconds_total{namespace=~"$namespace",pod=~"$pod"}[5m])) by (pod) * 100
  ```
- **Y轴**: 0-100%
- **用途**: 监控计算资源消耗

**Memory Usage (ID: 11)**
- **类型**: Graph
- **指标**: 容器内存使用量
- **PromQL**:
  ```promql
  sum(container_memory_working_set_bytes{namespace=~"$namespace",pod=~"$pod"}) by (pod) / 1024 / 1024
  ```
- **单位**: MB
- **用途**: 监控内存消耗

**Network I/O (ID: 12)**
- **类型**: Graph
- **指标**: 网络接收/发送字节数
- **PromQL**:
  ```promql
  # RX
  sum(rate(container_network_receive_bytes_total{namespace=~"$namespace",pod=~"$pod"}[5m])) by (pod)
  # TX
  sum(rate(container_network_transmit_bytes_total{namespace=~"$namespace",pod=~"$pod"}[5m])) by (pod)
  ```
- **用途**: 监控网络流量

#### 2.2.4 Database Metrics（数据库指标）

**Database Connections (ID: 14)**
- **类型**: Graph
- **指标**: 活跃连接数和最大连接数
- **PromQL**:
  ```promql
  pg_stat_database_numbackends{datname="wifi_densepose"}
  pg_settings_max_connections
  ```
- **用途**: 监控连接池使用情况

**Database Query Performance (ID: 15)**
- **类型**: Graph
- **指标**: 元组操作速率
- **PromQL**:
  ```promql
  rate(pg_stat_database_tup_fetched{datname="wifi_densepose"}[5m])
  rate(pg_stat_database_tup_inserted{datname="wifi_densepose"}[5m])
  rate(pg_stat_database_tup_updated{datname="wifi_densepose"}[5m])
  ```
- **用途**: 监控数据库负载

**Redis Metrics (ID: 16)**
- **类型**: Graph
- **指标**: 连接数和命令处理速率
- **PromQL**:
  ```promql
  redis_connected_clients
  rate(redis_total_commands_processed_total[5m])
  ```
- **用途**: 监控缓存层健康

#### 2.2.5 Kubernetes Metrics（Kubernetes 指标）

**Pod Status (ID: 18)**
- **类型**: Graph
- **指标**: 按阶段分组的 Pod 数量
- **PromQL**:
  ```promql
  sum(kube_pod_status_phase{namespace=~"$namespace"}) by (phase)
  ```
- **用途**: 监控 Pod 分布和异常状态

**Node Resource Usage (ID: 19)**
- **类型**: Graph
- **指标**: 节点 CPU 和内存使用率
- **PromQL**:
  ```promql
  # CPU
  (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100
  # Memory
  (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
  ```
- **用途**: 监控节点资源压力

#### 2.2.6 Alerts and Logs（告警和日志）

**Active Alerts (ID: 21)**
- **类型**: Table
- **指标**: 当前激活的告警
- **PromQL**:
  ```promql
  ALERTS{alertstate="firing"}
  ```
- **格式**: Table
- **字段映射**:
  - alertname → Alert
  - severity → Severity
  - summary → Summary
  - description → Description
- **用途**: 实时告警列表

### 2.3 注释（Annotations）

**Deployments 注释**
- **数据源**: Prometheus
- **查询**:
  ```promql
  increase(kube_deployment_status_observed_generation{namespace=~"$namespace"}[1m])
  ```
- **图标颜色**: 绿色
- **标题格式**: `Deployment: {{deployment}}`
- **用途**: 在图表上标记部署时间点，便于关联性能变化与发布事件

---

## 3. 具体技术实现

### 3.1 仪表板 JSON 结构

```json
{
  "dashboard": {
    "id": null,                    // 新建仪表板时为 null
    "title": "...",
    "tags": [...],
    "style": "dark",
    "timezone": "browser",
    "refresh": "30s",
    "schemaVersion": 30,
    "version": 1,
    "time": {...},
    "timepicker": {...},
    "templating": {...},
    "panels": [...],
    "annotations": {...}
  },
  "overwrite": true               // 导入时覆盖现有仪表板
}
```

### 3.2 面板布局系统

仪表板使用 24 列网格系统，面板通过 `gridPos` 定位：

```json
{
  "gridPos": {
    "h": 8,    // 高度（行数）
    "w": 6,    // 宽度（列数，24列制）
    "x": 0,    // X 坐标
    "y": 1     // Y 坐标
  }
}
```

**布局策略**:
- 概览面板: 6x8 (4个并排)
- 图表面板: 12x8 (2个并排) 或 8x8 (3个并排)
- 表格面板: 24x8 (全宽)
- 分组行: 24x1 (全宽，可折叠)

### 3.3 数据源配置

所有面板使用 `"datasource": "Prometheus"`，依赖 Grafana 中预配置的数据源名称。

### 3.4 阈值配置模式

**Stat 面板阈值**:
```json
{
  "fieldConfig": {
    "defaults": {
      "color": {"mode": "thresholds"},
      "thresholds": {
        "steps": [
          {"color": "green", "value": 0},
          {"color": "yellow", "value": 100},
          {"color": "red", "value": 1000}
        ]
      }
    }
  }
}
```

**颜色模式**:
- `mode: "thresholds"`: 基于阈值的颜色
- `mode: "palette-classic"`: 经典调色板

### 3.5 数据转换

**Active Alerts 面板使用数据转换**:
```json
{
  "transformations": [
    {
      "id": "organize",
      "options": {
        "excludeByName": {
          "__name__": true,
          "Time": true,
          "job": true
        },
        "renameByName": {
          "alertname": "Alert",
          "severity": "Severity",
          "summary": "Summary",
          "description": "Description"
        }
      }
    }
  ]
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 文件路径 | 关系 | 说明 |
|----------|------|------|
| `monitoring/prometheus-config.yml` | 数据源 | Grafana 查询 Prometheus 数据源 |
| `monitoring/alerting-rules.yml` | 指标来源 | 告警规则中定义的指标在此展示 |

### 4.2 指标来源代码

| 文件路径 | 指标类型 | 相关指标 |
|----------|----------|----------|
| `v1/src/api/main.py` | HTTP 指标 | `http_requests_total`, `http_request_duration_seconds_bucket` |
| `v1/src/services/metrics.py` | 应用指标 | 自定义应用指标 |
| `v1/src/tasks/monitoring.py` | 系统指标 | CPU、内存、磁盘指标 |

### 4.3 面板与告警对应关系

| 面板 | 相关告警 | 关联性 |
|------|----------|--------|
| Application Status | ApplicationDown | 直接对应 |
| Error Rate | HighErrorRate, CriticalErrorRate | 直接对应 |
| Response Time | HighResponseTime | 直接对应 |
| Request Rate | LowRequestRate | 直接对应 |
| CPU Usage | HighCPUUsage | 直接对应 |
| Memory Usage | HighMemoryUsage | 直接对应 |
| Pod Status | PodCrashLooping, PodNotReady | 直接对应 |
| Database Connections | HighDatabaseConnections | 直接对应 |
| Active Alerts | 所有告警 | 汇总展示 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖

#### 5.1.1 数据源
- **Prometheus**: 主要数据源，存储所有时序指标
- **配置要求**: Grafana 中需配置名为 "Prometheus" 的数据源

#### 5.1.2 Exporters
| Exporter | 指标来源 | 相关面板 |
|----------|----------|----------|
| node-exporter | 节点指标 | Node Resource Usage |
| kube-state-metrics | K8s 对象状态 | Pod Status |
| cAdvisor | 容器指标 | CPU Usage, Memory Usage, Network I/O |
| postgres_exporter | PostgreSQL | Database Connections, Query Performance |
| redis_exporter | Redis | Redis Metrics |

### 5.2 下游消费

#### 5.2.1 用户界面
- Grafana Web UI
- Grafana 移动端应用
- 嵌入到其他系统的 iframe

#### 5.2.2 导出功能
- PNG/PDF 导出
- 快照分享
- 链接分享

### 5.3 外部系统集成

| 系统 | 集成方式 | 用途 |
|------|----------|------|
| Prometheus | 数据源 | 指标查询 |
| Alertmanager | 注释 | 部署事件标记 |
| LDAP/OAuth | 认证 | 用户权限控制 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 高风险
1. **Graph 面板类型已弃用**: 
   - 当前使用 `"type": "graph"` (ID: 7,8,10-12,14-19)
   - Grafana 8+ 推荐使用 `"type": "timeseries"`
   - 未来版本可能移除支持

2. **硬编码数据源名称**:
   - 所有面板使用 `"datasource": "Prometheus"`
   - 如果数据源名称不同，导入后需要手动修复

#### 6.1.2 中风险
1. **缺少变量默认值**:
   - 模板变量没有配置默认值
   - 首次加载可能显示无数据

2. **缺少链接**:
   - 没有配置跳转到其他仪表板的链接
   - 缺少下钻能力

3. **固定刷新间隔**:
   - 全局 30s 刷新可能不适合所有面板
   - 数据库指标可以更低频率刷新

#### 6.1.3 低风险
1. **缺少描述**: 部分面板缺少详细描述
2. **单位不一致**: 某些面板单位可能不够精确

### 6.2 边界条件

#### 6.2.1 已知限制
1. **数据保留期**: 依赖 Prometheus 的数据保留策略（默认 15 天）
2. **查询性能**: 大范围时间查询可能导致超时
3. **标签基数**: 高基数标签可能导致图表过于密集

#### 6.2.2 适用场景边界
- 适用于 Kubernetes 部署环境
- 假设使用标准 Prometheus 指标命名
- 假设 Grafana 版本 >= 8.0

### 6.3 改进建议

#### 6.3.1 短期改进（高优先级）

1. **迁移到 Timeseries 面板**
   ```json
   // 旧
   "type": "graph"
   
   // 新
   "type": "timeseries",
   "fieldConfig": {
     "defaults": {
       "custom": {
         "drawStyle": "line",
         "lineInterpolation": "linear",
         "barAlignment": 0,
         "lineWidth": 1,
         "fillOpacity": 10
       }
     }
   }
   ```

2. **添加数据源变量**
   ```json
   {
     "templating": {
       "list": [
         {
           "name": "datasource",
           "type": "datasource",
           "query": "prometheus",
           "current": {"selected": true, "text": "Prometheus", "value": "Prometheus"}
         }
       ]
     }
   }
   ```

3. **配置变量默认值**
   ```json
   {
     "name": "namespace",
     "type": "query",
     "query": "label_values(kube_namespace_info, namespace)",
     "current": {"selected": true, "text": "wifi-densepose", "value": "wifi-densepose"}
   }
   ```

#### 6.3.2 中期改进

1. **添加链接和下钻**
   ```json
   {
     "links": [
       {
         "title": "Pod Details",
         "url": "/d/pod-details?var-pod=${__field.labels.pod}",
         "targetBlank": true
       }
     ]
   }
   ```

2. **添加更多业务指标面板**
   - 数据处理速率面板
   - 模型推理准确率面板
   - 用户活跃度面板

3. **配置面板级刷新间隔**
   ```json
   {
     "interval": "1m",  // 慢速刷新面板
     "options": {
       "refreshInterval": 60
     }
   }
   ```

#### 6.3.3 长期改进

1. **添加日志面板**
   - 集成 Loki 数据源
   - 在指标异常时查看相关日志

2. **添加追踪面板**
   - 集成 Jaeger/Tempo
   - 分布式追踪可视化

3. **添加告警面板**
   - 集成 Alertmanager 数据源
   - 告警管理和静默功能

4. **添加 SLO 面板**
   - 服务水平目标监控
   - 错误预算消耗

### 6.4 仪表板检查清单

- [ ] 所有面板正常显示数据
- [ ] 模板变量正常工作
- [ ] 阈值颜色正确显示
- [ ] 注释正确标记部署事件
- [ ] 数据源名称与 Grafana 配置匹配
- [ ] 移动端显示正常
- [ ] 导出功能正常

---

## 7. 附录

### 7.1 面板统计

| 类型 | 数量 | 面板 ID |
|------|------|---------|
| Row (分组行) | 6 | 1, 6, 9, 13, 17, 20 |
| Stat | 4 | 2, 3, 4, 5 |
| Graph | 12 | 7, 8, 10, 11, 12, 14, 15, 16, 18, 19 |
| Table | 1 | 21 |
| **总计** | **23** | - |

### 7.2 指标命名规范

仪表板遵循 Prometheus 指标命名最佳实践：

| 指标类型 | 命名模式 | 示例 |
|----------|----------|------|
| Counter | `_total` 后缀 | `http_requests_total` |
| Histogram | `_bucket`, `_sum`, `_count` | `http_request_duration_seconds_bucket` |
| Gauge | 无特殊后缀 | `up`, `redis_connected_clients` |

### 7.3 相关文档链接

- [Grafana Dashboard JSON Model](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/view-dashboard-json-model/)
- [Grafana Templating](https://grafana.com/docs/grafana/latest/dashboards/variables/)
- [Prometheus Querying](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Grafana Panel Types](https://grafana.com/docs/grafana/latest/panels-visualizations/)
