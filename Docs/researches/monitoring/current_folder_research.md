# Monitoring 目录研究报告

## 执行摘要

本研究报告深入分析了 `/home/sansha/Github/RuView/monitoring` 目录及其相关监控系统的实现。该目录包含 WiFi-DensePose 项目的完整监控基础设施配置，涵盖 Prometheus 指标收集、Grafana 可视化仪表板和 Alertmanager 告警规则三大核心组件。

---

## 1. 场景与职责

### 1.1 业务场景

WiFi-DensePose 是一个基于 WiFi 信道状态信息(CSI)的人体姿态估计系统，需要 7x24 小时不间断运行。监控系统服务于以下核心场景：

| 场景 | 描述 | 关键指标 |
|------|------|----------|
| **生产环境运维** | 监控 Kubernetes 集群中的应用运行状态 | Pod 状态、资源使用率、错误率 |
| **性能优化** | 识别系统瓶颈和性能退化 | 响应时间、吞吐量、模型推理延迟 |
| **故障预警** | 在故障发生前主动发现异常 | CPU/内存/磁盘阈值告警 |
| **安全监控** | 检测未授权访问和可疑活动 | 401/403 HTTP 状态码统计 |
| **业务指标追踪** | 监控数据处理速率和质量 | CSI 数据处理量、姿态检测准确率 |

### 1.2 系统职责

```
┌─────────────────────────────────────────────────────────────────┐
│                    Monitoring System Architecture                │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Prometheus │  │    Grafana   │  │ Alertmanager │          │
│  │  (Metrics)   │  │(Dashboard)   │  │  (Alerts)    │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                 │                 │                   │
│         └─────────────────┼─────────────────┘                   │
│                           │                                     │
│              ┌────────────┴────────────┐                       │
│              │    WiFi-DensePose App    │                       │
│              │  ┌─────────────────────┐ │                       │
│              │  │  /metrics endpoint  │ │                       │
│              │  │  Health checks      │ │                       │
│              │  │  Application logs   │ │                       │
│              │  └─────────────────────┘ │                       │
│              └──────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────┘
```

**核心职责：**
1. **指标收集**：通过 Prometheus 拉取应用暴露的指标端点
2. **数据存储**：时序数据库存储 15 天历史数据（可配置）
3. **可视化**：Grafana 仪表板实时展示系统状态
4. **告警通知**：基于规则触发告警并路由到相应团队
5. **日志聚合**：Fluentd 收集并转发日志到 Elasticsearch

---

## 2. 功能点目的

### 2.1 配置文件功能矩阵

| 文件 | 功能 | 目标受众 | 关键配置 |
|------|------|----------|----------|
| `prometheus-config.yml` | 定义监控目标、抓取规则和存储策略 | DevOps/SRE | 抓取间隔、目标服务发现、告警规则加载 |
| `alerting-rules.yml` | 定义 6 大类 28 条告警规则 | 运维团队 | 阈值、持续时间、严重级别、通知路由 |
| `grafana-dashboard.json` | 可视化仪表板配置 | 开发人员/运维 | 面板布局、查询语句、阈值可视化 |

### 2.2 告警规则分类

```yaml
# 告警规则组织结构
groups:
  - wifi-densepose.application    # 应用层告警 (5条)
  - wifi-densepose.infrastructure # 基础设施告警 (5条)
  - wifi-densepose.database       # 数据库告警 (4条)
  - wifi-densepose.redis          # 缓存告警 (3条)
  - wifi-densepose.kubernetes     # K8s 集群告警 (5条)
  - wifi-densepose.security       # 安全告警 (3条)
  - wifi-densepose.business       # 业务逻辑告警 (3条)
```

### 2.3 关键告警规则详解

| 告警名称 | 表达式 | 阈值 | 持续时间 | 严重级别 |
|----------|--------|------|----------|----------|
| ApplicationDown | `up{job="wifi-densepose-app"} == 0` | 0 | 1m | Critical |
| HighErrorRate | 5xx错误率 > 5% | 5% | 5m | Warning |
| CriticalErrorRate | 5xx错误率 > 10% | 10% | 2m | Critical |
| HighResponseTime | P95 响应时间 | 1s | 5m | Warning |
| HighCPUUsage | 容器 CPU 使用率 | 80% | 5m | Warning |
| PodCrashLooping | Pod 重启率 | >0 | 5m | Critical |
| DatabaseDown | `pg_up == 0` | 0 | 1m | Critical |
| RedisHighMemoryUsage | 内存使用率 | 80% | 5m | Warning |
| UnauthorizedAPIAccess | 401 请求增长 | >10/5m | 1m | Warning |
| ModelInferenceLatencyHigh | 模型推理 P95 延迟 | 2s | 5m | Warning |

---

## 3. 具体技术实现

### 3.1 Prometheus 配置架构

```yaml
# 核心配置结构 (prometheus-config.yml)
global:
  scrape_interval: 15s           # 默认抓取间隔
  evaluation_interval: 15s       # 规则评估间隔
  external_labels:               # 全局标签
    cluster: 'wifi-densepose'
    environment: 'production'

alerting:
  alertmanagers:                 # Alertmanager 配置
    - static_configs:
        - targets: ['alertmanager:9093']

rule_files:                      # 加载的规则文件
  - "alerting-rules.yml"
  - "recording-rules.yml"

scrape_configs:                  # 抓取目标配置 (13个 job)
  - job_name: 'prometheus'       # 自身监控
  - job_name: 'kubernetes-apiservers'   # K8s API
  - job_name: 'kubernetes-nodes'        # 节点指标
  - job_name: 'kubernetes-pods'         # Pod 自动发现
  - job_name: 'wifi-densepose-app'      # 主应用
  - job_name: 'postgres-exporter'       # PostgreSQL
  - job_name: 'redis-exporter'          # Redis
  - job_name: 'blackbox-http'           # 外部端点探测
  # ... 更多配置

remote_write:                    # 远程存储配置
  - url: "https://prometheus-remote-write..."
    queue_config:
      max_samples_per_send: 1000
      max_shards: 200

storage:                         # 本地存储配置
  tsdb:
    retention.time: 15d          # 15天保留期
    retention.size: 50GB         # 最大50GB
    wal-compression: true        # WAL压缩
```

### 3.2 服务发现机制

Prometheus 使用 Kubernetes 服务发现自动发现监控目标：

```yaml
# Pod 服务发现配置示例
kubernetes_sd_configs:
  - role: pod
relabel_configs:
  # 只抓取带有 prometheus.io/scrape=true 注解的 Pod
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: true
  # 自定义指标路径
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
    action: replace
    target_label: __metrics_path__
  # 端口映射
  - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
    action: replace
    regex: ([^:]+)(?::\d+)?;(\d+)
    replacement: $1:$2
    target_label: __address__
```

### 3.3 Grafana 仪表板结构

```json
{
  "dashboard": {
    "title": "WiFi-DensePose Monitoring Dashboard",
    "refresh": "30s",           // 自动刷新间隔
    "time": { "from": "now-1h", "to": "now" },
    "templating": {             // 变量模板
      "list": [
        { "name": "namespace", "type": "query" },
        { "name": "pod", "type": "query" },
        { "name": "instance", "type": "query" }
      ]
    },
    "panels": [                 // 21个面板
      { "id": 1, "title": "System Overview", "type": "row" },
      { "id": 2, "title": "Application Status", "type": "stat" },
      { "id": 3, "title": "Request Rate", "type": "stat" },
      { "id": 4, "title": "Error Rate", "type": "stat" },
      { "id": 5, "title": "Response Time", "type": "stat" },
      { "id": 6, "title": "Application Metrics", "type": "row" },
      { "id": 7, "title": "HTTP Request Rate", "type": "graph" },
      // ... 更多面板
    ]
  }
}
```

### 3.4 告警规则表达式详解

```yaml
# 示例：高错误率告警
alert: HighErrorRate
expr: |
  (
    sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
    sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
  ) * 100 > 5
for: 5m
labels:
  severity: warning
  service: wifi-densepose
  team: platform
annotations:
  summary: "High error rate detected"
  description: "Error rate is {{ $value }}% for the last 5 minutes."
  runbook_url: "https://docs.wifi-densepose.com/runbooks/high-error-rate"
```

**PromQL 核心语法：**
- `rate(metric[5m])`：计算 5 分钟内的每秒变化率
- `histogram_quantile(0.95, ...)`：计算 95 分位数
- `sum(...) by (label)`：按标签聚合
- `increase(metric[5m])`：计算 5 分钟内的增量

### 3.5 应用层监控集成

Python 应用通过以下方式暴露指标：

```python
# v1/src/services/metrics.py - 指标服务
class MetricsService:
    def __init__(self, settings: Settings):
        self._metrics: Dict[str, MetricSeries] = {}
        self._counters: Dict[str, float] = defaultdict(float)
        self._gauges: Dict[str, float] = {}
        self._histograms: Dict[str, List[float]] = defaultdict(list)
    
    def increment_counter(self, name: str, value: float = 1.0):
        """计数器递增"""
        self._counters[name] += value
    
    def set_gauge(self, name: str, value: float):
        """设置仪表盘值"""
        self._gauges[name] = value
    
    def record_histogram(self, name: str, value: float):
        """记录直方图值"""
        self._histograms[name].append(value)
```

```python
# v1/src/tasks/monitoring.py - 监控任务
class MonitoringTask:
    async def collect_metrics(self, session: AsyncSession) -> List[Dict[str, Any]]:
        # 收集系统资源指标
        cpu_percent = psutil.cpu_percent(interval=1)
        memory = psutil.virtual_memory()
        # ... 返回结构化指标数据
```

### 3.6 健康检查端点

```python
# v1/src/api/routers/health.py
@router.get("/health")
async def health_check(request: Request):
    """综合健康检查"""
    components = {}
    
    # 检查硬件服务
    if hardware_service:
        hw_health = await hardware_service.health_check()
        components["hardware"] = ComponentHealth(...)
    
    # 检查姿态服务
    if pose_service:
        pose_health = await pose_service.health_check()
        components["pose"] = ComponentHealth(...)
    
    # 检查流服务
    if stream_service:
        stream_health = await stream_service.health_check()
        components["stream"] = ComponentHealth(...)
    
    return SystemHealth(
        status=overall_status,
        components=components,
        system_metrics=get_system_metrics()
    )

@router.get("/ready")  # 就绪探针
@router.get("/live")   # 存活探针
@router.get("/metrics") # Prometheus 指标端点
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置文件目录结构

```
/home/sansha/Github/RuView/monitoring/
├── alerting-rules.yml      # 28条告警规则定义 (410行)
├── grafana-dashboard.json  # Grafana仪表板配置 (472行)
└── prometheus-config.yml   # Prometheus主配置 (325行)

/home/sansha/Github/RuView/logging/
└── fluentd-config.yml      # 日志聚合配置 (617行)

/home/sansha/Github/RuView/.claude/commands/monitoring/
├── README.md               # 命令文档
├── agent-metrics.md        # Agent指标查看
├── agents.md               # Agent列表
├── real-time-view.md       # 实时监控视图
├── status.md               # 状态检查
└── swarm-monitor.md        # Swarm监控
```

### 4.2 应用代码监控相关文件

| 文件路径 | 行数 | 核心功能 |
|----------|------|----------|
| `v1/src/tasks/monitoring.py` | 772 | 监控任务实现，包含4个监控任务类 |
| `v1/src/services/metrics.py` | 431 | 指标收集服务，支持Counter/Gauge/Histogram |
| `v1/src/services/health_check.py` | 465 | 健康检查服务，6个服务健康状态监控 |
| `v1/src/api/routers/health.py` | 421 | REST API健康端点实现 |
| `v1/src/commands/status.py` | 511 | CLI状态命令，综合系统状态展示 |
| `v1/src/commands/start.py` | 359 | 启动命令，后台任务初始化 |
| `v1/src/config/settings.py` | 437 | 配置管理，监控相关配置项 |
| `v1/src/database/models.py` | 498 | 数据模型，SystemMetric表定义 |
| `v1/scripts/test_monitoring.py` | 366 | 监控功能测试脚本 |

### 4.3 关键类与函数引用

**监控任务类层次：**
```python
# v1/src/tasks/monitoring.py
MonitoringTask (基类)
├── SystemResourceMonitoring  # 系统资源监控
├── DatabaseMonitoring        # 数据库监控
├── ApplicationMonitoring     # 应用监控
└── PerformanceMonitoring     # 性能监控
```

**健康检查类：**
```python
# v1/src/services/health_check.py
HealthCheckService
├── _check_api_health()       # API健康检查
├── _check_database_health()  # 数据库健康检查
├── _check_redis_health()     # Redis健康检查
├── _check_hardware_health()  # 硬件服务检查
├── _check_pose_health()      # 姿态服务检查
└── _check_stream_health()    # 流服务检查
```

### 4.4 配置项映射

```python
# v1/src/config/settings.py 中的监控配置
class Settings(BaseSettings):
    metrics_enabled: bool = True                    # 启用指标收集
    health_check_interval: int = 30               # 健康检查间隔(秒)
    performance_monitoring: bool = True           # 性能监控开关
    monitoring_interval_seconds: int = 60         # 监控任务间隔
    cleanup_interval_seconds: int = 3600          # 清理任务间隔
    backup_interval_seconds: int = 86400          # 备份任务间隔
    
    # 数据保留策略
    metrics_retention_days: int = 7               # 指标保留天数
    csi_data_retention_days: int = 30             # CSI数据保留天数
    pose_detection_retention_days: int = 30       # 姿态检测保留天数
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖系统

```
┌─────────────────────────────────────────────────────────────────┐
│                    External Dependencies                         │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │ Prometheus  │◄───│   WiFi-DP   │───►│  Grafana    │         │
│  │  (Port 9090)│    │   (App)     │    │  (Port 3000)│         │
│  └──────┬──────┘    └──────┬──────┘    └─────────────┘         │
│         │                  │                                     │
│         │           ┌──────┴──────┐                            │
│         │           │  Kubernetes │                            │
│         │           │   (K8s SD)  │                            │
│         │           └─────────────┘                            │
│         │                                                       │
│  ┌──────▼──────┐    ┌─────────────┐    ┌─────────────┐         │
│  │ Alertmanager│───►│  PagerDuty  │    │ Elasticsearch│         │
│  │  (Port 9093)│    │   /Slack    │    │  (日志存储)  │         │
│  └─────────────┘    └─────────────┘    └──────┬──────┘         │
│                                                │                │
│                                         ┌──────▼──────┐        │
│                                         │   Fluentd   │        │
│                                         │ (日志收集)  │        │
│                                         └─────────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 依赖组件版本

| 组件 | 用途 | 配置位置 |
|------|------|----------|
| Prometheus v2.x | 指标收集与存储 | `prometheus-config.yml` |
| Grafana v9.x | 可视化仪表板 | `grafana-dashboard.json` |
| Alertmanager v0.25+ | 告警路由 | `prometheus-config.yml` |
| Fluentd v1.16 | 日志收集 | `logging/fluentd-config.yml` |
| Elasticsearch 7.x | 日志存储 | `logging/fluentd-config.yml` |
| PostgreSQL Exporter | 数据库指标 | `prometheus-config.yml` |
| Redis Exporter | 缓存指标 | `prometheus-config.yml` |
| Blackbox Exporter | 端点探测 | `prometheus-config.yml` |

### 5.3 Python 依赖包

```python
# requirements.txt / pyproject.toml 中的监控相关依赖
psutil>=5.9.0          # 系统资源监控
prometheus-client>=0.17.0  # Prometheus Python客户端
redis>=4.5.0           # Redis连接
sqlalchemy[asyncio]>=2.0.0  # 数据库监控
```

### 5.4 网络端口映射

| 端口 | 服务 | 用途 |
|------|------|------|
| 9090 | Prometheus | 指标查询与UI |
| 9093 | Alertmanager | 告警管理 |
| 3000 | Grafana | 可视化仪表板 |
| 24231 | Fluentd | Prometheus 指标暴露 |
| 8000 | WiFi-DensePose API | 应用指标端点 `/metrics` |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险识别

| 风险类别 | 具体风险 | 影响级别 | 缓解措施 |
|----------|----------|----------|----------|
| **单点故障** | Prometheus 单实例运行 | 高 | 配置 Thanos/Cortex 实现高可用 |
| **数据丢失** | 15天本地存储限制 | 中 | 配置 remote_write 到长期存储 |
| **告警疲劳** | 28条规则可能产生噪音 | 中 | 优化告警阈值，添加抑制规则 |
| **安全暴露** | Prometheus/Grafana 默认无认证 | 高 | 配置反向代理和身份验证 |
| **资源竞争** | 监控任务与应用共享资源 | 低 | 设置资源限制和优先级 |

### 6.2 边界限制

```yaml
# 当前系统边界
性能边界:
  抓取间隔: 15s (最小)
  存储保留: 15天 / 50GB
  告警评估: 15s 周期
  最大分片: 200 (remote_write)

功能边界:
  - 不支持分布式追踪 (Jaeger/Zipkin)
  - 不支持日志到指标的自动转换
  - 不支持多租户隔离
  - 不支持自定义告警模板

网络边界:
  - 假设 Kubernetes 集群内运行
  - 外部端点探测依赖 Blackbox Exporter
  - 告警通知依赖外部 Alertmanager
```

### 6.3 改进建议

#### 6.3.1 短期优化（1-2周）

1. **告警规则优化**
   ```yaml
   # 建议添加告警抑制规则
   inhibit_rules:
     - source_match:
         severity: 'critical'
       target_match:
         severity: 'warning'
       equal: ['alertname', 'cluster', 'service']
   ```

2. **添加记录规则**
   ```yaml
   # recording-rules.yml (建议新增)
   groups:
     - name: wifi-densepose.rules
       rules:
         - record: instance:cpu_usage:rate5m
           expr: 100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
   ```

3. **健康检查增强**
   ```python
   # 建议添加就绪探针细化检查
   async def _check_dependencies_ready():
       checks = {
           "database": await check_db_connection(),
           "redis": await check_redis_connection(),
           "model_loaded": pose_service.is_model_loaded(),
           "csi_pipeline": csi_processor.is_ready()
       }
       return all(checks.values())
   ```

#### 6.3.2 中期改进（1-2月）

1. **引入分布式追踪**
   - 集成 OpenTelemetry
   - 追踪 CSI 数据采集到姿态估计的全链路

2. **自定义业务指标**
   ```python
   # 建议添加的指标
   wifi_densepose_data_processed_total  # 数据处理计数
   wifi_densepose_model_inference_duration_seconds  # 推理延迟
   wifi_densepose_csi_quality_score  # CSI 质量评分
   ```

3. **日志聚合优化**
   - 结构化日志输出 (JSON)
   - 日志级别动态调整
   - 错误日志自动告警

#### 6.3.3 长期演进（3-6月）

1. **可观测性平台升级**
   ```
   目标架构:
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │  OpenTelemetry Collector    │
   └──────┬──────┘     └──────┬──────┘     └──────┬──────┘
          │                   │                   │
          ▼                   ▼                   ▼
   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
   │  Prometheus │     │    Jaeger   │     │    Loki     │
   │  (Metrics)  │     │  (Traces)   │     │   (Logs)    │
   └─────────────┘     └─────────────┘     └─────────────┘
   ```

2. **智能告警**
   - 基于历史数据的动态阈值
   - 异常检测算法 (季节性分解)
   - 告警相关性分析

3. **多环境支持**
   - 开发/测试/生产环境隔离
   - 配置分离 (ConfigMap per env)
   - 跨集群联邦监控

### 6.4 监控 checklist

- [ ] Prometheus 高可用部署 (2+ 实例 + Thanos)
- [ ] 告警通知渠道配置 (Slack/PagerDuty/邮件)
- [ ] Grafana 仪表板权限控制
- [ ] 长期存储配置 (S3/Ceph)
- [ ] 备份与恢复策略
- [ ] 监控自身的监控 (meta-monitoring)
- [ ] 容量规划与预测
- [ ] 文档与运行手册 (Runbook)

---

## 7. 附录

### 7.1 关键指标清单

**系统指标 (System Metrics)**
- `system_cpu_usage_percent` - CPU 使用率
- `system_memory_usage_percent` - 内存使用率
- `system_disk_usage_percent` - 磁盘使用率
- `system_network_bytes_sent_total` - 网络发送字节数
- `system_network_bytes_recv_total` - 网络接收字节数

**应用指标 (Application Metrics)**
- `app_requests_total` - HTTP 请求总数
- `app_request_duration_seconds` - 请求处理时间
- `app_active_connections` - 活跃 WebSocket 连接数
- `app_pose_detections` - 姿态检测次数
- `app_csi_data_points` - CSI 数据点数量

**业务指标 (Business Metrics)**
- `wifi_densepose_data_processed_total` - 数据处理总量
- `wifi_densepose_data_processing_errors_total` - 处理错误数
- `wifi_densepose_model_inference_duration_seconds` - 模型推理时间

### 7.2 调试命令

```bash
# 检查 Prometheus 目标状态
curl http://localhost:9090/api/v1/targets

# 手动执行告警规则测试
curl -X POST http://localhost:9090/-/reload

# 查询指标
curl 'http://localhost:9090/api/v1/query?query=up'

# 查看应用指标端点
curl http://localhost:8000/metrics
```

### 7.3 参考资料

- [Prometheus Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)
- [Grafana Dashboard JSON](https://grafana.com/docs/grafana/latest/dashboards/json-model/)
- [Alertmanager Routing](https://prometheus.io/docs/alerting/latest/configuration/)
- [Kubernetes Service Discovery](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config)

---

*文档生成时间: 2026-04-05*  
*研究范围: /home/sansha/Github/RuView/monitoring/*  
*执行器: kimi (k2p5)*
