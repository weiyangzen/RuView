# v1/src/services/metrics.py 研究文档

## 场景与职责

`MetricsService` 是 WiFi-DensePose 系统的指标收集服务，负责收集、存储和提供系统和应用级别的性能指标。该服务实现了多类型的指标收集机制，包括计数器（Counters）、 gauges（瞬时值）、直方图（Histograms）和时间序列（Time Series）。

**核心职责：**
- 系统指标收集：CPU、内存、磁盘、网络使用情况
- 应用指标收集：HTTP 请求、姿态检测、CSI 数据处理、WebSocket 连接
- 指标存储管理：维护时间序列数据，支持历史查询
- 统计计算：平均值、最大值、百分位数等

**适用场景：**
- 性能监控：跟踪系统资源使用趋势
- 容量规划：基于历史数据预测资源需求
- 告警触发：基于指标阈值触发告警
- 性能分析：识别性能瓶颈和异常

## 功能点目的

| 功能点 | 目的 | 实现细节 |
|--------|------|----------|
| MetricPoint | 单个指标数据点 | 时间戳、值、标签 |
| MetricSeries | 时间序列数据 | 名称、描述、单位、数据点队列（最大 1000） |
| 计数器 | 单调递增的累计值 | `increment_counter()` 方法 |
| Gauges | 可增可减的瞬时值 | `set_gauge()` 方法 |
| 直方图 | 分布统计 | `record_histogram()` + 百分位数计算 |
| 系统指标 | 通过 psutil 收集 | CPU、内存、磁盘、网络 |
| 应用指标 | 从连接管理器获取 | WebSocket 连接数 |
| 计时装饰器 | 自动记录函数执行时间 | `time_function()` 装饰器 |

## 具体技术实现

### 关键数据结构

```python
# 行 19-24: 单个指标数据点
@dataclass
class MetricPoint:
    timestamp: datetime
    value: float
    labels: Dict[str, str] = field(default_factory=dict)

# 行 27-72: 时间序列
@dataclass
class MetricSeries:
    name: str
    description: str
    unit: str
    points: deque = field(default_factory=lambda: deque(maxlen=1000))
    
    def add_point(self, value: float, labels: Optional[Dict[str, str]] = None):
        point = MetricPoint(
            timestamp=datetime.utcnow(),
            value=value,
            labels=labels or {}
        )
        self.points.append(point)
    
    def get_average(self, duration: timedelta) -> Optional[float]:
        cutoff = datetime.utcnow() - duration
        relevant_points = [p for p in self.points if p.timestamp >= cutoff]
        if not relevant_points:
            return None
        return sum(point.value for point in relevant_points) / len(relevant_points)
```

### 指标类型存储

```python
# 行 80-83: 不同类型指标的存储
self._metrics: Dict[str, MetricSeries] = {}      # 时间序列指标
self._counters: Dict[str, float] = defaultdict(float)  # 计数器
self._gauges: Dict[str, float] = {}              # Gauges
self._histograms: Dict[str, List[float]] = defaultdict(list)  # 直方图
```

### 标准指标定义

```python
# 行 91-141: 初始化标准指标
self._metrics.update({
    # 系统指标
    "system_cpu_usage": MetricSeries("system_cpu_usage", "System CPU usage percentage", "percent"),
    "system_memory_usage": MetricSeries(...),
    "system_disk_usage": MetricSeries(...),
    "system_network_bytes_sent": MetricSeries(...),
    "system_network_bytes_recv": MetricSeries(...),
    
    # 应用指标
    "app_requests_total": MetricSeries("app_requests_total", "Total HTTP requests", "count"),
    "app_request_duration": MetricSeries("app_request_duration", "HTTP request duration", "seconds"),
    "app_active_connections": MetricSeries("app_active_connections", "Active WebSocket connections", "count"),
    "app_pose_detections": MetricSeries("app_pose_detections", "Pose detections performed", "count"),
    "app_pose_processing_time": MetricSeries("app_pose_processing_time", "Pose processing time", "seconds"),
    "app_csi_data_points": MetricSeries("app_csi_data_points", "CSI data points processed", "count"),
    "app_stream_fps": MetricSeries("app_stream_fps", "Streaming frames per second", "fps"),
    
    # 错误指标
    "app_errors_total": MetricSeries("app_errors_total", "Total application errors", "count"),
    "app_http_errors": MetricSeries("app_http_errors", "HTTP errors", "count"),
})
```

### 核心流程

#### 1. 系统指标收集流程 (行 180-202)

```
_collect_system_metrics()
├── CPU 使用率
│   └── psutil.cpu_percent(interval=1)
├── 内存使用率
│   └── psutil.virtual_memory().percent
├── 磁盘使用率
│   └── psutil.disk_usage('/')
└── 网络 I/O
    └── psutil.net_io_counters()
```

#### 2. 应用指标收集流程 (行 204-226)

```
_collect_application_metrics()
├── 导入 connection_manager
├── 获取连接统计
│   └── connection_manager.get_connection_stats()
├── 更新活跃连接数指标
└── 同步计数器和 gauges 到时间序列
```

#### 3. 直方图统计计算 (行 302-321)

```
get_histogram_stats(name)
├── 获取数值列表
├── 排序
├── 计算统计量
│   ├── count: 样本数
│   ├── sum: 总和
│   ├── min/max: 最小/最大值
│   ├── mean: 平均值
│   ├── p50: 中位数
│   ├── p90: 90 分位数
│   ├── p95: 95 分位数
│   └── p99: 99 分位数
└── 返回统计字典
```

### 关键代码路径

**行 228-252: 指标记录方法**
```python
def increment_counter(self, name: str, value: float = 1.0, labels: Optional[Dict[str, str]] = None):
    """Increment a counter metric."""
    self._counters[name] += value
    if name in self._metrics:
        self._metrics[name].add_point(self._counters[name], labels)

def set_gauge(self, name: str, value: float, labels: Optional[Dict[str, str]] = None):
    """Set a gauge metric value."""
    self._gauges[name] = value
    if name in self._metrics:
        self._metrics[name].add_point(value, labels)

def record_histogram(self, name: str, value: float, labels: Optional[Dict[str, str]] = None):
    """Record a histogram value."""
    self._histograms[name].append(value)
    if len(self._histograms[name]) > 1000:
        self._histograms[name] = self._histograms[name][-1000:]
    if name in self._metrics:
        self._metrics[name].add_point(value, labels)
```

**行 253-280: 计时装饰器**
```python
def time_function(self, metric_name: str):
    """Decorator to time function execution."""
    def decorator(func):
        import functools
        
        @functools.wraps(func)
        async def async_wrapper(*args, **kwargs):
            start_time = time.time()
            try:
                result = await func(*args, **kwargs)
                return result
            finally:
                duration = time.time() - start_time
                self.record_histogram(metric_name, duration)
        
        @functools.wraps(func)
        def sync_wrapper(*args, **kwargs):
            start_time = time.time()
            try:
                result = func(*args, **kwargs)
                return result
            finally:
                duration = time.time() - start_time
                self.record_histogram(metric_name, duration)
        
        return async_wrapper if asyncio.iscoroutinefunction(func) else sync_wrapper
    return decorator
```

**行 323-357: 获取所有指标**
```python
async def get_all_metrics(self) -> Dict[str, Any]:
    metrics = {}
    # 当前指标值
    for name, metric_series in self._metrics.items():
        latest = metric_series.get_latest()
        if latest:
            metrics[name] = {
                "value": latest.value,
                "timestamp": latest.timestamp.isoformat(),
                "description": metric_series.description,
                "unit": metric_series.unit,
                "labels": latest.labels
            }
    # 计数器值
    metrics.update({f"counter_{name}": value for name, value in self._counters.items()})
    # Gauge 值
    metrics.update({f"gauge_{name}": value for name, value in self._gauges.items()})
    # 直方图统计
    for name, values in self._histograms.items():
        if values:
            stats = self.get_histogram_stats(name)
            metrics[f"histogram_{name}"] = stats
    return metrics
```

## 关键代码路径与文件引用

### 依赖的模块

| 模块路径 | 用途 | 导入位置 |
|----------|------|----------|
| `src.config.settings.Settings` | 应用配置 | 行 14 |
| `psutil` | 系统指标收集 | 行 8 |
| `src.api.websocket.connection_manager` | WebSocket 连接统计 | 行 208（延迟导入） |

### 调用方

| 文件路径 | 调用方法 | 用途 |
|----------|----------|------|
| `v1/src/services/orchestrator.py:36` | `MetricsService(settings)` | 编排器创建实例 |
| `v1/src/services/orchestrator.py:55` | `initialize()` | 初始化指标服务 |
| `v1/src/services/orchestrator.py:123` | `start()` | 启动指标服务 |
| `v1/src/services/orchestrator.py:204` | `collect_metrics()` | 后台指标收集循环 |
| `v1/src/services/orchestrator.py:239` | `shutdown()` | 关闭指标服务 |

### 配置项依赖

| 配置项 | 类型 | 默认值 | 用途 |
|--------|------|--------|------|
| `metrics_enabled` | bool | True | 是否启用指标收集 |

## 依赖与外部交互

### 系统指标收集（psutil）

```python
# CPU 使用率（行 184）
cpu_percent = psutil.cpu_percent(interval=1)

# 内存使用率（行 188）
memory = psutil.virtual_memory()

# 磁盘使用率（行 192）
disk = psutil.disk_usage('/')

# 网络 I/O（行 197）
network = psutil.net_io_counters()
```

### WebSocket 连接统计

```python
# 行 208-213
from src.api.websocket.connection_manager import connection_manager
connection_stats = await connection_manager.get_connection_stats()
active_connections = connection_stats.get("active_connections", 0)
self._metrics["app_active_connections"].add_point(active_connections)
```

### 指标数据流

```
[系统/应用] → MetricsService
    ├── Counter → _counters dict → MetricSeries
    ├── Gauge → _gauges dict → MetricSeries
    ├── Histogram → _histograms dict → MetricSeries
    └── Time Series → _metrics dict
```

## 风险、边界与改进建议

### 潜在风险

1. **内存使用增长**
   - 每个 MetricSeries 最多存储 1000 个数据点
   - 标准指标有 14 个，最多占用 14,000 个数据点
   - 如果自定义指标过多，可能导致内存问题

2. **psutil 调用阻塞**
   - 行 184: `cpu_percent(interval=1)` 会阻塞 1 秒
   - 在异步环境中可能影响其他任务

3. **直方图数据无限增长**
   - 虽然限制了最多 1000 个值，但在高频率记录时仍可能占用大量内存
   - 排序操作（行 308）的时间复杂度为 O(n log n)

4. **时间精度问题**
   - 使用 `datetime.utcnow()` 获取时间戳
   - 在分布式环境中可能存在时钟同步问题

### 边界情况

1. **空数据查询**
   - `get_average()` 和 `get_max()` 在无可用的数据时返回 None
   - 调用方需要处理 None 值

2. **时间窗口查询**
   - 行 50-58: `get_average()` 使用 `datetime.utcnow() - duration`
   - 如果系统时间回拨，可能返回错误数据

3. **并发修改**
   - `deque` 是线程安全的，但 `list`（直方图）不是
   - 高并发场景下可能出现数据竞争

### 改进建议

1. **异步 psutil 调用**
   ```python
   import asyncio
   
   async def _collect_system_metrics(self):
       # 在线程池中执行阻塞调用
       loop = asyncio.get_event_loop()
       cpu_percent = await loop.run_in_executor(
           None, psutil.cpu_percent, 1
       )
       # ...
   ```

2. **添加指标过期机制**
   ```python
   def add_point(self, value: float, labels: Optional[Dict[str, str]] = None):
       # 清理过期数据
       cutoff = datetime.utcnow() - self.retention_period
       while self.points and self.points[0].timestamp < cutoff:
           self.points.popleft()
       # 添加新数据
       self.points.append(MetricPoint(...))
   ```

3. **实现指标导出格式**
   ```python
   def export_prometheus_format(self) -> str:
       """导出 Prometheus 格式的指标"""
       lines = []
       for name, series in self._metrics.items():
           lines.append(f"# HELP {name} {series.description}")
           lines.append(f"# TYPE {name} gauge")
           latest = series.get_latest()
           if latest:
               labels = ",".join(f'{k}="{v}"' for k, v in latest.labels.items())
               lines.append(f"{name}{{{labels}}} {latest.value}")
       return "\n".join(lines)
   ```

4. **添加指标聚合**
   ```python
   class MetricAggregator:
       """跨时间窗口的指标聚合"""
       
       def aggregate(self, series: MetricSeries, window: timedelta, 
                     aggregation: str = "avg") -> List[MetricPoint]:
           """按时间窗口聚合指标"""
           # 实现按分钟/小时/天聚合
   ```

5. **优化直方图实现**
   ```python
   class Histogram:
       """使用桶划分的直方图实现"""
       
       def __init__(self, buckets: List[float]):
           self.buckets = buckets
           self.counts = [0] * (len(buckets) + 1)
           self.sum = 0.0
           self.count = 0
       
       def observe(self, value: float):
           self.sum += value
           self.count += 1
           for i, bucket in enumerate(self.buckets):
               if value <= bucket:
                   self.counts[i] += 1
                   break
           else:
               self.counts[-1] += 1
   ```

6. **添加指标告警规则**
   ```python
   class MetricAlert:
       """基于指标的告警规则"""
       
       def __init__(self, metric_name: str, threshold: float, 
                    operator: str = "gt", duration: timedelta = timedelta(minutes=5)):
           self.metric_name = metric_name
           self.threshold = threshold
           self.operator = operator
           self.duration = duration
       
       def check(self, series: MetricSeries) -> bool:
           """检查是否触发告警"""
           avg = series.get_average(self.duration)
           if avg is None:
               return False
           if self.operator == "gt":
               return avg > self.threshold
           # ... 其他操作符
   ```
