# Monitoring 目录深度研究报告

**研究范围**: `/home/sansha/Github/RuView/monitoring/` 及其相关实现代码  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与目标

`monitoring/` 目录是 WiFi-DensePose 项目的**基础设施监控配置中心**，负责定义和配置生产环境的可观测性体系。它与应用内部的监控任务（`v1/src/tasks/monitoring.py`）形成互补：

| 层级 | 职责 | 实现位置 |
|------|------|----------|
| **基础设施监控** | Kubernetes、数据库、Redis、网络等底层资源监控 | `monitoring/` 目录 |
| **应用监控** | 业务指标、系统资源、性能指标收集 | `v1/src/tasks/monitoring.py` |
| **健康检查** | 服务存活状态、依赖可用性检查 | `v1/src/services/health_check.py` + `v1/src/api/routers/health.py` |

### 1.2 核心场景

1. **生产环境部署监控**: 通过 Prometheus + Grafana 堆栈监控 Kubernetes 集群中的应用状态
2. **告警响应**: 基于预定义规则触发告警（应用宕机、高错误率、资源耗尽等）
3. **容量规划**: 收集历史指标用于分析资源使用趋势
4. **故障排查**: 提供多维度视图（应用、基础设施、数据库、安全）辅助诊断

---

## 2. 功能点目的

### 2.1 配置文件功能矩阵

| 文件 | 功能目的 | 目标系统 |
|------|----------|----------|
| `prometheus-config.yml` | 定义 Prometheus 抓取配置、服务发现、告警规则加载、远程存储 | Prometheus Server |
| `alerting-rules.yml` | 定义 25+ 条告警规则，覆盖 6 大领域 | Prometheus Alertmanager |
| `grafana-dashboard.json` | 提供可视化仪表板，包含 21 个面板 | Grafana |

### 2.2 告警规则分类

```
wifi-densepose.application    # 应用层（5条）: 宕机、错误率、响应时间、请求量
wifi-densepose.infrastructure # 基础设施（5条）: CPU、内存、Pod 状态、副本不匹配
wifi-densepose.database       # 数据库（4条）: 连接数、慢查询、磁盘空间
wifi-densepose.redis          # Redis（3条）: 可用性、内存、连接数
wifi-densepose.kubernetes     # K8s 集群（5条）: 节点状态、资源使用、PVC
wifi-densepose.security       # 安全（3条）: 未授权访问、可疑活动、证书过期
wifi-densepose.business       # 业务逻辑（3条）: 数据处理率、推理延迟
```

### 2.3 应用内监控任务分类

| 监控任务类 | 目的 | 采集指标示例 |
|------------|------|--------------|
| `SystemResourceMonitoring` | 系统资源监控 | CPU、内存、磁盘、网络 I/O |
| `DatabaseMonitoring` | 数据库性能监控 | 连接池状态、表行数、Redis 连接 |
| `ApplicationMonitoring` | 业务指标监控 | 活跃会话、设备数、CSI 数据处理状态 |
| `PerformanceMonitoring` | 性能监控 | DB 查询耗时、API 响应时间、错误计数 |

---

## 3. 具体技术实现

### 3.1 Prometheus 配置架构

```yaml
# 核心配置结构（prometheus-config.yml）
global:
  scrape_interval: 15s        # 默认抓取间隔
  evaluation_interval: 15s    # 规则评估间隔

alerting:
  alertmanagers:
    - static_configs:
        - targets: [alertmanager:9093]  # 告警管理器地址

rule_files:
  - "alerting-rules.yml"     # 告警规则文件
  - "recording-rules.yml"    # 记录规则文件（预留）

scrape_configs:
  # 服务发现机制：kubernetes_sd_configs
  # 支持 role: endpoints/node/pod/service/ingress
```

#### 3.1.1 服务发现配置

| Job 名称 | 发现角色 | 命名空间过滤 | 用途 |
|----------|----------|--------------|------|
| `kubernetes-apiservers` | endpoints | default | API Server 监控 |
| `kubernetes-nodes` | node | - | 节点级指标 |
| `kubernetes-pods` | pod | - | Pod 级指标（基于注解筛选） |
| `wifi-densepose-app` | pod | wifi-densepose, wifi-densepose-staging | 应用指标 |
| `postgres-exporter` | service | wifi-densepose, wifi-densepose-staging | PostgreSQL 指标 |
| `redis-exporter` | service | wifi-densepose, wifi-densepose-staging | Redis 指标 |

#### 3.1.2 Relabel 配置模式

```yaml
# 典型 relabel 配置（Pod 监控）
relabel_configs:
  # 仅抓取带注解的 Pod
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: true
  # 自定义 metrics 路径
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
    action: replace
    target_label: __metrics_path__
  # 标签映射
  - action: labelmap
    regex: __meta_kubernetes_pod_label_(.+)
```

### 3.2 告警规则实现细节

#### 3.2.1 应用宕机检测

```yaml
- alert: ApplicationDown
  expr: up{job="wifi-densepose-app"} == 0
  for: 1m                    # 持续 1 分钟才触发
  labels:
    severity: critical
    service: wifi-densepose
    team: platform
  annotations:
    summary: "WiFi-DensePose application is down"
    runbook_url: "https://docs.wifi-densepose.com/runbooks/application-down"
```

#### 3.2.2 错误率计算（PromQL）

```promql
# 高错误率告警（5xx 占比 > 5%）
(
  sum(rate(http_requests_total{job="wifi-densepose-app",status=~"5.."}[5m])) /
  sum(rate(http_requests_total{job="wifi-densepose-app"}[5m]))
) * 100 > 5
```

#### 3.2.3 响应时间分位数

```promql
# P95 响应时间 > 1s
histogram_quantile(0.95,
  sum(rate(http_request_duration_seconds_bucket{job="wifi-densepose-app"}[5m])) by (le)
) > 1
```

### 3.3 Grafana 仪表板结构

```json
{
  "dashboard": {
    "title": "WiFi-DensePose Monitoring Dashboard",
    "refresh": "30s",
    "time": {"from": "now-1h", "to": "now"},
    "templating": {
      "list": [
        {"name": "namespace", "type": "query", "query": "label_values(kube_namespace_info, namespace)"},
        {"name": "pod", "type": "query", "query": "label_values(kube_pod_info{namespace=~\"$namespace\"}, pod)"},
        {"name": "instance", "type": "query", "query": "label_values(up, instance)"}
      ]
    },
    "panels": [
      {"id": 1, "title": "System Overview", "type": "row"},
      {"id": 2, "title": "Application Status", "type": "stat"},
      {"id": 7, "title": "HTTP Request Rate", "type": "graph"},
      {"id": 10, "title": "CPU Usage", "type": "graph"},
      {"id": 14, "title": "Database Connections", "type": "graph"},
      {"id": 21, "title": "Active Alerts", "type": "table"}
    ]
  }
}
```

### 3.4 应用内监控任务实现

#### 3.4.1 监控任务基类

```python
# v1/src/tasks/monitoring.py
class MonitoringTask:
    def __init__(self, name: str, settings: Settings):
        self.name = name
        self.enabled = True
        self.last_run = None
        self.run_count = 0
        self.error_count = 0
        self.interval_seconds = 60
    
    async def run(self, session: AsyncSession) -> Dict[str, Any]:
        # 统一错误处理、指标存储、统计更新
        start_time = datetime.utcnow()
        try:
            metrics = await self.collect_metrics(session)
            # 存储到 SystemMetric 表
            for metric_data in metrics:
                metric = SystemMetric(...)
                session.add(metric)
            await session.commit()
        except Exception as e:
            self.error_count += 1
```

#### 3.4.2 系统资源监控实现

```python
class SystemResourceMonitoring(MonitoringTask):
    async def collect_metrics(self, session: AsyncSession) -> List[Dict[str, Any]]:
        metrics = []
        
        # CPU 指标（psutil）
        cpu_percent = psutil.cpu_percent(interval=1)
        cpu_count = psutil.cpu_count()
        cpu_freq = psutil.cpu_freq()
        
        # 内存指标
        memory = psutil.virtual_memory()
        swap = psutil.swap_memory()
        
        # 磁盘指标
        disk_usage = psutil.disk_usage('/')
        disk_io = psutil.disk_io_counters()
        
        # 网络指标
        network_io = psutil.net_io_counters()
        
        return metrics  # 约 20+ 个指标
```

#### 3.4.3 数据库监控实现

```python
class DatabaseMonitoring(MonitoringTask):
    async def collect_metrics(self, session: AsyncSession) -> List[Dict[str, Any]]:
        # 连接池统计
        db_manager = get_database_manager(self.settings)
        connection_stats = await db_manager.get_connection_stats()
        
        # 表行数统计
        table_counts = await self._get_table_counts(session)
        # devices, sessions, csi_data, pose_detections, system_metrics
        
    async def _get_table_counts(self, session: AsyncSession) -> Dict[str, int]:
        # 使用 SQLAlchemy func.count() 查询各表行数
```

### 3.5 健康检查服务实现

#### 3.5.1 健康状态枚举

```python
# v1/src/services/health_check.py
class HealthStatus(Enum):
    HEALTHY = "healthy"
    DEGRADED = "degraded"
    UNHEALTHY = "unhealthy"
    UNKNOWN = "unknown"
```

#### 3.5.2 服务健康检查矩阵

| 服务 | 检查方法 | 依赖 |
|------|----------|------|
| API | 基础存活检查 | 无 |
| Database | 连接测试 + 查询测试 | DatabaseManager |
| Redis | Ping 测试 | redis.asyncio |
| Hardware | `hardware_service.get_status()` | HardwareService |
| Pose | `pose_service.get_status()` | PoseService |
| Stream | `stream_service.get_status()` | StreamService |

#### 3.5.3 并发健康检查

```python
async def perform_health_checks(self) -> Dict[str, HealthCheck]:
    checks = [
        self._check_api_health(),
        self._check_database_health(),
        self._check_redis_health(),
        self._check_hardware_health(),
        self._check_pose_health(),
        self._check_stream_health(),
    ]
    # 并发执行所有检查
    check_results = await asyncio.gather(*checks, return_exceptions=True)
```

### 3.6 数据模型

#### 3.6.1 SystemMetric 表结构

```python
# v1/src/database/models.py
class SystemMetric(Base, UUIDMixin, TimestampMixin):
    __tablename__ = "system_metrics"
    
    metric_name = Column(String(255), nullable=False)    # 指标名称
    metric_type = Column(String(50), nullable=False)     # counter/gauge/histogram
    value = Column(Float, nullable=False)                # 指标值
    unit = Column(String(50), nullable=True)             # 单位
    labels = Column(JSON, nullable=True)                 # 标签
    tags = Column(StringArray, nullable=True)            # 标签数组
    source = Column(String(255), nullable=True)          # 来源
    component = Column(String(100), nullable=True)       # 组件
    description = Column(Text, nullable=True)            # 描述
    meta_data = Column(JSON, nullable=True)              # 元数据
```

#### 3.6.2 索引设计

```python
__table_args__ = (
    Index("idx_metric_name", "metric_name"),
    Index("idx_metric_type", "metric_type"),
    Index("idx_metric_created_at", "created_at"),
    Index("idx_metric_source", "source"),
    Index("idx_metric_component", "component"),
)
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置文件

| 文件路径 | 行数 | 核心内容 |
|----------|------|----------|
| `/home/sansha/Github/RuView/monitoring/prometheus-config.yml` | 325 | Prometheus 全量配置 |
| `/home/sansha/Github/RuView/monitoring/alerting-rules.yml` | 410 | 28 条告警规则 |
| `/home/sansha/Github/RuView/monitoring/grafana-dashboard.json` | 472 | Grafana 仪表板定义 |

### 4.2 应用监控代码

| 文件路径 | 行数 | 核心类/函数 |
|----------|------|-------------|
| `/home/sansha/Github/RuView/v1/src/tasks/monitoring.py` | 772 | `MonitoringTask`, `SystemResourceMonitoring`, `DatabaseMonitoring`, `ApplicationMonitoring`, `PerformanceMonitoring`, `MonitoringManager` |
| `/home/sansha/Github/RuView/v1/src/services/health_check.py` | 465 | `HealthCheckService`, `HealthStatus`, `HealthCheck`, `ServiceHealth` |
| `/home/sansha/Github/RuView/v1/src/api/routers/health.py` | 421 | `/health`, `/ready`, `/live`, `/metrics`, `/version` 端点 |

### 4.3 数据模型

| 文件路径 | 行数 | 核心模型 |
|----------|------|----------|
| `/home/sansha/Github/RuView/v1/src/database/models.py` | 498 | `SystemMetric` (第 362-411 行) |

### 4.4 配置与启动

| 文件路径 | 行数 | 监控相关配置 |
|----------|------|--------------|
| `/home/sansha/Github/RuView/v1/src/config/settings.py` | 437 | `monitoring_interval_seconds`, `metrics_enabled`, `health_check_interval`, `performance_monitoring` |
| `/home/sansha/Github/RuView/v1/src/commands/start.py` | 359 | 启动 `run_periodic_monitoring` 后台任务 (第 166-171 行) |
| `/home/sansha/Github/RuView/v1/src/api/main.py` | 430 | 应用生命周期管理，服务状态暴露 |

### 4.5 测试脚本

| 文件路径 | 行数 | 测试内容 |
|----------|------|----------|
| `/home/sansha/Github/RuView/v1/scripts/test_monitoring.py` | 366 | 监控端点测试、负载测试、指标收集测试 |

### 4.6 数据清理

| 文件路径 | 行数 | 功能 |
|----------|------|------|
| `/home/sansha/Github/RuView/v1/src/tasks/cleanup.py` | 598 | `OldMetricsCleanup` 任务，清理过期 SystemMetric 数据 |

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

```
monitoring/
├── Prometheus (监控系统)
│   ├── 版本要求: v2.40+
│   ├── 配置热加载: SIGHUP 信号
│   └── 存储: TSDB (15天保留)
├── Grafana (可视化)
│   ├── 版本要求: v9.0+
│   └── 数据源: Prometheus
├── Alertmanager (告警管理)
│   └── 接收 Prometheus 告警
├── PostgreSQL Exporter
│   └── 暴露 pg_stat_* 指标
├── Redis Exporter
│   └── 暴露 Redis INFO 指标
├── Node Exporter
│   └── 暴露主机级指标
├── kube-state-metrics
│   └── 暴露 K8s 对象状态
└── Blackbox Exporter
    └── 外部端点探测
```

### 5.2 应用内部依赖

```
v1/src/tasks/monitoring.py
├── psutil (系统资源采集)
├── sqlalchemy (数据库操作)
├── src.config.settings (配置)
├── src.database.connection (连接管理)
├── src.database.models (SystemMetric 模型)
└── src.logger (日志)

v1/src/services/health_check.py
├── src.config.settings
├── src.database.connection
├── src.api.dependencies (服务获取)
└── redis.asyncio (Redis 检查)
```

### 5.3 配置参数映射

| 配置项 | 默认值 | 用途 |
|--------|--------|------|
| `monitoring_interval_seconds` | 60 | 监控任务执行间隔 |
| `metrics_enabled` | True | 是否启用指标收集 |
| `health_check_interval` | 30 | 健康检查间隔 |
| `performance_monitoring` | True | 性能监控开关 |
| `metrics_retention_days` | 7 | 指标数据保留天数 |

### 5.4 API 端点暴露

| 端点 | 方法 | 功能 | 认证 |
|------|------|------|------|
| `/health` | GET | 综合健康检查 | 可选 |
| `/ready` | GET | 就绪检查 | 无 |
| `/live` | GET | 存活检查 | 无 |
| `/metrics` | GET | 系统指标 | 可选（详细指标需认证） |
| `/version` | GET | 版本信息 | 无 |
| `/api/v1/status` | GET | API 状态 | 可选 |
| `/api/v1/metrics` | GET | API 指标 | 可选 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 配置风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 硬编码告警阈值 | 中 | 错误率 5%/10%、CPU 80% 等阈值未与负载关联 |
| 缺失 recording-rules.yml | 低 | 配置文件中引用但目录不存在 |
| 远程写入端点硬编码 | 中 | `prometheus-remote-write.monitoring.svc.cluster.local` 可能不存在 |
| 证书过期监控依赖 probe_ssl | 中 | 需要 Blackbox Exporter 配置支持 |

#### 6.1.2 代码风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| psutil 阻塞调用 | 中 | `cpu_percent(interval=1)` 在异步任务中阻塞事件循环 1 秒 |
| 内存中的响应时间列表 | 低 | `PerformanceMonitoring.response_times` 无上限增长（当前限制 100） |
| 健康检查异常吞没 | 中 | `asyncio.gather(return_exceptions=True)` 可能隐藏严重错误 |
| 数据库连接泄漏风险 | 低 | 健康检查中创建 Redis 客户端但未确保关闭 |

#### 6.1.3 运维风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 告警风暴 | 中 | 无告警分组和抑制规则配置 |
| 存储容量 | 中 | TSDB 50GB 限制可能不足 |
| 单点故障 | 低 | Prometheus 单实例，无高可用配置 |

### 6.2 边界条件

#### 6.2.1 监控任务边界

```python
# 任务执行边界
- 最小间隔: 1 秒（受限于 psutil 采样）
- 数据库事务: 每个任务独立事务
- 失败重试: 30 秒固定间隔
- 并发控制: MonitoringManager.running 标志位防止并发执行
```

#### 6.2.2 健康检查边界

```python
# 健康检查边界
- 检查超时: 无显式超时控制（依赖底层超时）
- 历史保留: 每服务最近 10 次检查结果
- 状态判定: 所有服务健康=健康，任一不健康=不健康，任一降级=降级
```

#### 6.2.3 告警边界

```yaml
# 告警触发边界
- 评估间隔: 15s
- 持续时间: 1m-10m（按规则）
- 标签基数: 未限制（高基数标签可能导致内存问题）
```

### 6.3 改进建议

#### 6.3.1 短期改进（1-2 周）

1. **异步 psutil 调用**
   ```python
   # 使用 run_in_executor 避免阻塞
   cpu_percent = await asyncio.get_event_loop().run_in_executor(
       None, psutil.cpu_percent, 1
   )
   ```

2. **健康检查超时控制**
   ```python
   # 添加超时装饰器
   async with asyncio.timeout(5):
       await self._check_database_health()
   ```

3. **告警规则参数化**
   ```yaml
   # 使用变量替代硬编码
   - alert: HighCPUUsage
     expr: cpu_usage > {{ .Values.alerts.cpuThreshold }}
   ```

#### 6.3.2 中期改进（1-2 月）

1. **分布式追踪集成**
   - 集成 OpenTelemetry
   - 追踪 CSI 数据流全链路

2. **自定义业务指标暴露**
   ```python
   # 添加 Prometheus 客户端库
   from prometheus_client import Counter, Histogram
   
   csi_processed = Counter('wifi_densepose_data_processed_total', ...)
   inference_duration = Histogram('wifi_densepose_model_inference_duration_seconds', ...)
   ```

3. **动态阈值告警**
   - 基于历史数据的异常检测
   - 使用 Prometheus 的 `predict_linear` 函数

4. **监控数据聚合**
   ```python
   # 实现 recording rules 等效功能
   # 预聚合高频指标降低存储压力
   ```

#### 6.3.3 长期改进（3-6 月）

1. **可观测性统一平台**
   - 集成日志（Loki）+ 指标（Prometheus）+ 追踪（Tempo）
   - 实现三合一关联查询

2. **智能告警**
   - 集成 PagerDuty/OpsGenie
   - 实现告警分级和自动升级

3. **混沌工程**
   - 引入 Chaos Mesh
   - 验证监控和告警的可靠性

4. **多集群监控**
   - Thanos/Cortex 联邦架构
   - 跨集群统一视图

### 6.4 监控覆盖缺口

| 领域 | 当前状态 | 建议补充 |
|------|----------|----------|
| CSI 数据质量 | ❌ 无监控 | 添加异常值检测、信噪比趋势 |
| 模型推理精度 | ❌ 无监控 | 添加置信度分布、漂移检测 |
| 硬件设备状态 | ⚠️ 基础监控 | 添加路由器连接质量、固件版本 |
| 成本监控 | ❌ 无监控 | 添加云资源成本估算 |
| 用户体验 | ❌ 无监控 | 添加前端性能指标（如有） |

---

## 7. 附录

### 7.1 关键指标清单

#### 基础设施指标（Prometheus）

```
# 应用可用性
up{job="wifi-densepose-app"}

# 请求指标
http_requests_total{job="wifi-densepose-app", status=~"5.."}
http_request_duration_seconds_bucket{job="wifi-densepose-app"}

# 资源使用
container_cpu_usage_seconds_total{namespace=~"wifi-densepose.*"}
container_memory_working_set_bytes{namespace=~"wifi-densepose.*"}

# 数据库
pg_stat_database_numbackends{datname="wifi_densepose"}
pg_stat_activity_max_tx_duration{datname="wifi_densepose"}

# Redis
redis_connected_clients
redis_memory_used_bytes
```

#### 应用指标（SystemMetric 表）

```
system_cpu_usage_percent
system_memory_usage_percent
system_disk_usage_percent
database_connections_active
application_active_sessions
application_active_devices
application_csi_processing_{pending,processing,completed,failed}
performance_database_query_time_ms
```

### 7.2 调试命令

```bash
# 测试 Prometheus 规则
promtool check rules alerting-rules.yml
promtool test rules test.yml

# 检查指标暴露
curl http://localhost:8000/metrics

# 查看监控任务状态
# 通过 /api/v1/status 端点或日志

# 手动触发健康检查
curl http://localhost:8000/health
```

---

*文档结束*
