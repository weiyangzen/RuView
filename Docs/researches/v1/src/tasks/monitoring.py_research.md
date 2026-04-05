# monitoring.py 深度研究文档

## 1. 场景与职责

### 1.1 定位
`monitoring.py` 是 WiFi-DensePose API 的**系统监控任务模块**，负责收集、存储和上报系统运行状态指标。作为系统可观测性的核心组件，为运维人员提供系统健康状况的实时视图。

### 1.2 核心职责
- **系统资源监控**：CPU、内存、磁盘、网络使用情况
- **数据库监控**：连接池状态、表行数统计
- **应用监控**：活跃会话、设备数、数据处理速率
- **性能监控**：数据库查询延迟、API 响应时间

### 1.3 业务价值
- 系统健康度实时感知
- 性能瓶颈识别
- 容量规划数据支撑
- 故障预警基础

---

## 2. 功能点目的

### 2.1 监控任务类型对比

| 监控任务 | 类名 | 监控范围 | 指标类型 | 默认间隔 |
|---------|------|---------|---------|---------|
| 系统资源 | `SystemResourceMonitoring` | CPU、内存、磁盘、网络 | Gauge/Counter | `system_monitoring_interval` |
| 数据库 | `DatabaseMonitoring` | 连接池、表行数 | Gauge | `database_monitoring_interval` |
| 应用 | `ApplicationMonitoring` | 会话、设备、处理状态 | Gauge | `application_monitoring_interval` |
| 性能 | `PerformanceMonitoring` | 查询延迟、错误率 | Gauge/Counter | `performance_monitoring_interval` |

### 2.2 各功能点详细说明

#### 2.2.1 SystemResourceMonitoring (系统资源监控)
- **CPU 指标**：
  - `system_cpu_usage_percent` - 使用率
  - `system_cpu_count` - 核心数
  - `system_cpu_frequency_mhz` - 当前频率
- **内存指标**：
  - `system_memory_total/used/available_bytes`
  - `system_memory_usage_percent`
  - `system_swap_total/used_bytes`
- **磁盘指标**：
  - `system_disk_total/used/free_bytes`
  - `system_disk_usage_percent`
  - `system_disk_read/write_bytes_total` (IO 计数器)
- **网络指标**：
  - `system_network_bytes_sent/recv_total`
  - `system_network_packets_sent/recv_total`

#### 2.2.2 DatabaseMonitoring (数据库监控)
- **PostgreSQL 连接池**：
  - `database_connections_total` - 总连接数
  - `database_connections_active` - 活跃连接
  - `database_connections_available` - 可用连接
- **Redis 连接**：
  - `redis_connections_active` - 活跃客户端
  - `redis_connections_blocked` - 阻塞客户端
- **表行数统计**：
  - `database_table_rows_{devices|sessions|csi_data|pose_detections|system_metrics}`

#### 2.2.3 ApplicationMonitoring (应用监控)
- **运行时指标**：
  - `application_uptime_seconds` - 应用运行时间
  - `application_active_sessions` - 活跃会话数
  - `application_active_devices` - 活跃设备数
- **数据处理指标**（最近1小时）：
  - `application_csi_data_hourly` - CSI 数据产生速率
  - `application_pose_detections_hourly` - 姿态检测产生速率
- **处理状态分布**：
  - `application_csi_processing_{pending|processing|completed|failed}`

#### 2.2.4 PerformanceMonitoring (性能监控)
- **数据库性能**：
  - `performance_database_query_time_ms` - 测试查询耗时
- **API 性能**：
  - `performance_avg_response_time_ms` - 平均响应时间
- **错误统计**：
  - `performance_errors_{error_type}_total` - 各类错误计数
- **特点**：支持外部调用 `record_response_time()` 和 `record_error()` 记录数据

---

## 3. 具体技术实现

### 3.1 类层次结构

```
MonitoringTask (抽象基类)
├── SystemResourceMonitoring
├── DatabaseMonitoring
├── ApplicationMonitoring
└── PerformanceMonitoring
```

### 3.2 核心流程

#### 3.2.1 监控任务执行流程

```python
async def run(self, session: AsyncSession) -> Dict[str, Any]:
    start_time = datetime.utcnow()
    
    try:
        # 1. 采集指标
        metrics = await self.collect_metrics(session)
        
        # 2. 存储到数据库
        for metric_data in metrics:
            metric = SystemMetric(
                metric_name=metric_data["name"],
                metric_type=metric_data["type"],
                value=metric_data["value"],
                unit=metric_data.get("unit"),
                labels=metric_data.get("labels"),
                tags=metric_data.get("tags"),
                source=metric_data.get("source", self.name),
                component=metric_data.get("component"),
                description=metric_data.get("description"),
                meta_data=metric_data.get("metadata"),
            )
            session.add(metric)
        
        await session.commit()
        
        # 3. 更新统计
        self.last_run = start_time
        self.run_count += 1
        
        return {
            "task": self.name,
            "status": "success",
            "metrics_collected": len(metrics),
        }
        
    except Exception as e:
        self.error_count += 1
        return {"status": "error", "error": str(e), ...}
```

#### 3.2.2 系统资源采集流程

```python
async def collect_metrics(self, session: AsyncSession) -> List[Dict[str, Any]]:
    metrics = []
    timestamp = datetime.utcnow()
    
    # CPU 指标
    cpu_percent = psutil.cpu_percent(interval=1)
    cpu_count = psutil.cpu_count()
    cpu_freq = psutil.cpu_freq()
    
    metrics.append({
        "name": "system_cpu_usage_percent",
        "type": "gauge",
        "value": cpu_percent,
        "unit": "percent",
        "component": "cpu",
        "metadata": {"timestamp": timestamp.isoformat()}
    })
    
    # 内存、磁盘、网络指标类似...
    
    return metrics
```

#### 3.2.3 性能监控特殊机制

```python
class PerformanceMonitoring(MonitoringTask):
    def __init__(self, settings: Settings):
        self.response_times = []  # 响应时间历史
        self.error_counts = {}    # 错误计数器
    
    def record_response_time(self, response_time_ms: float):
        """外部调用记录响应时间"""
        self.response_times.append(response_time_ms)
    
    def record_error(self, error_type: str):
        """外部调用记录错误"""
        self.error_counts[error_type] = self.error_counts.get(error_type, 0) + 1
    
    async def collect_metrics(self, session: AsyncSession):
        # 测试数据库查询性能
        start_time = time.time()
        await session.execute(select(func.count(Device.id)))
        db_response_time = (time.time() - start_time) * 1000
        
        # 计算平均响应时间
        if self.response_times:
            avg_response_time = sum(self.response_times) / len(self.response_times)
            self.response_times = self.response_times[-100:]  # 保留最近100条
        
        # 上报错误计数并清零
        for error_type, count in self.error_counts.items():
            metrics.append({...})
        self.error_counts.clear()
```

### 3.3 关键数据结构

#### 3.3.1 指标数据格式
```python
{
    "name": str,           # 指标名称（snake_case）
    "type": str,           # "counter" | "gauge" | "histogram"
    "value": float,        # 指标值
    "unit": str,           # "percent" | "bytes" | "count" | "seconds" | "milliseconds"
    "component": str,      # "cpu" | "memory" | "disk" | "network" | "postgresql" | "redis" | "application"
    "description": str,    # 指标描述
    "labels": Dict,        # 标签（可选）
    "tags": List[str],     # 标签列表（可选）
    "source": str,         # 指标来源
    "metadata": Dict,      # 附加元数据
}
```

#### 3.3.2 监控任务统计
```python
{
    "name": str,
    "enabled": bool,
    "interval_seconds": int,
    "last_run": str,       # ISO 格式
    "run_count": int,
    "error_count": int,
}
```

### 3.4 指标存储模型

指标数据通过 `SystemMetric` 模型存储到数据库：

```python
class SystemMetric(Base):
    __tablename__ = "system_metrics"
    
    metric_name = Column(String(255), nullable=False)
    metric_type = Column(String(50), nullable=False)  # counter, gauge, histogram
    value = Column(Float, nullable=False)
    unit = Column(String(50), nullable=True)
    labels = Column(JSON, nullable=True)
    tags = Column(StringArray, nullable=True)
    source = Column(String(255), nullable=True)
    component = Column(String(100), nullable=True)
    description = Column(Text, nullable=True)
    meta_data = Column(JSON, nullable=True)
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
monitoring.py
├── src.config.settings.Settings
├── src.database.connection.get_database_manager
├── src.database.models
│   ├── SystemMetric
│   ├── Device
│   ├── Session
│   ├── CSIData
│   └── PoseDetection
├── src.logger.get_logger
└── psutil
```

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|-----|---------|------|
| MonitoringTask 基类 | 23-101 | 抽象基类定义 |
| SystemResourceMonitoring | 104-322 | 系统资源监控 |
| DatabaseMonitoring | 325-437 | 数据库监控 |
| ApplicationMonitoring | 440-555 | 应用监控 |
| PerformanceMonitoring | 558-624 | 性能监控 |
| MonitoringManager | 627-740 | 监控管理器 |
| 全局实例管理 | 743-752 | 单例模式实现 |
| 周期执行入口 | 755-772 | run_periodic_monitoring |

### 4.3 调用方引用

| 调用方 | 路径 | 用途 |
|-------|------|------|
| CLI 任务命令 | `src/cli.py:317` | 手动触发监控 |
| CLI 状态命令 | `src/cli.py:362` | 获取监控状态 |
| 启动命令 | `src/commands/start.py:166-171` | 启动周期监控任务 |
| 测试脚本 | `scripts/test_monitoring.py` | 监控功能测试 |

---

## 5. 依赖与外部交互

### 5.1 Python 标准库
- `asyncio` - 异步执行
- `time` - 性能计时
- `datetime` - 时间戳

### 5.2 第三方依赖
- `psutil` - 系统资源采集
  - `cpu_percent()`, `cpu_count()`, `cpu_freq()`
  - `virtual_memory()`, `swap_memory()`
  - `disk_usage()`, `disk_io_counters()`
  - `net_io_counters()`
- `sqlalchemy` - 数据库查询

### 5.3 外部系统交互

| 系统 | 交互方式 | 用途 |
|-----|---------|------|
| 操作系统 | psutil | 采集系统资源指标 |
| PostgreSQL | SQLAlchemy | 存储指标、查询统计 |
| Redis | redis-py | 连接状态采集 |

### 5.4 配置依赖

```python
# 来自 Settings
metrics_enabled: bool = True
monitoring_interval_seconds: int = 60

# 各监控任务间隔
system_monitoring_interval: int      # 系统资源
database_monitoring_interval: int     # 数据库
application_monitoring_interval: int  # 应用
performance_monitoring_interval: int  # 性能

# 保留策略
metrics_retention_days: int = 7
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险
1. **psutil 阻塞问题**
   - 位置：`SystemResourceMonitoring.collect_metrics()` 第 117 行
   - 风险：`cpu_percent(interval=1)` 会阻塞 1 秒
   - 影响：降低监控任务并发性能
   - 建议：使用 `interval=None` 配合预先调用，或使用非阻塞方式

2. **指标数据爆炸**
   - 风险：高频监控产生大量 `system_metrics` 记录
   - 影响：存储成本、查询性能下降
   - 缓解：保留策略清理，但写入压力大
   - 建议：指标聚合、采样或外置时序数据库

3. **性能监控线程安全**
   - 位置：`PerformanceMonitoring.response_times` 列表
   - 风险：多线程/多协程调用 `record_response_time()` 可能产生竞争
   - 建议：使用 `asyncio.Queue` 或锁机制

#### 6.1.2 中优先级风险
1. **数据库连接池耗尽**
   - 风险：监控任务长时间占用连接
   - 影响：影响业务请求
   - 建议：使用独立连接池或只读副本

2. **指标精度丢失**
   - `SystemMetric.value` 为 Float 类型
   - 风险：大整数计数器可能丢失精度
   - 建议：大整数使用 Decimal 或字符串存储

### 6.2 边界情况

| 场景 | 当前行为 | 建议 |
|-----|---------|------|
| psutil 不可用 | 抛出异常 | 优雅降级，跳过系统指标 |
| 磁盘 IO 计数器为 None | 跳过该指标 | 行为正确 |
| 网络 IO 计数器为 None | 跳过该指标 | 行为正确 |
| 响应时间列表为空 | 不上报平均响应时间 | 应上报 0 或 null |
| 监控间隔为 0 | 无限循环（危险） | 添加校验 |

### 6.3 改进建议

#### 6.3.1 架构改进
1. **指标采集与存储分离**
   ```
   当前：采集 -> 直接写入数据库
   建议：采集 -> 内存队列 -> 批量写入 / 外置时序数据库
   ```

2. **支持 Prometheus 导出**
   - 添加 `/metrics` 端点输出 Prometheus 格式
   - 支持 Grafana 可视化

3. **分布式追踪集成**
   - 集成 OpenTelemetry
   - 追踪请求链路性能

#### 6.3.2 功能增强
1. **告警规则引擎**
   ```python
   # 示例告警规则
   alerts = [
       {
           "metric": "system_cpu_usage_percent",
           "condition": "> 80",
           "duration": "5m",
           "severity": "warning"
       }
   ]
   ```

2. **指标聚合降采样**
   - 原始数据保留 7 天
   - 小时聚合保留 30 天
   - 天级聚合保留 1 年

3. **健康检查端点增强**
   - 当前健康检查简单
   - 建议基于监控数据做智能健康判断

#### 6.3.3 代码优化
1. **异步 psutil**
   - 使用 `loop.run_in_executor()` 包装 psutil 调用
   - 避免阻塞事件循环

2. **指标缓存**
   - 系统资源指标在短时间内变化不大
   - 可缓存 5-10 秒减少 psutil 调用

3. **批量插入优化**
   ```python
   # 当前：逐条插入
   for metric_data in metrics:
       session.add(SystemMetric(...))
   
   # 建议：批量插入
   session.bulk_insert_mappings(SystemMetric, metrics)
   ```

### 6.4 配置建议

```python
# 生产环境推荐配置
monitoring_interval_seconds = 60  # 基础间隔

# 各任务间隔（秒）
system_monitoring_interval = 60
database_monitoring_interval = 300    # 5分钟
application_monitoring_interval = 60
performance_monitoring_interval = 60

# 保留策略
metrics_retention_days = 7  # 配合清理任务
```

### 6.5 监控指标命名规范

当前指标命名已较规范，建议统一前缀：

```
# 当前
system_cpu_usage_percent
application_active_sessions

# 建议（可选）
wifi_densepose_system_cpu_usage_percent
wifi_densepose_app_active_sessions
```
