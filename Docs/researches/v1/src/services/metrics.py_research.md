# v1/src/services/metrics.py 研究文档

## 场景与职责

`MetricsService` 是 WiFi-DensePose 系统的指标收集与管理中心，负责采集系统级和应用级性能指标，提供多维度的数据统计和分析能力。该服务是系统可观测性的数据基础，支持性能监控、容量规划、故障诊断等运维需求。

### 核心职责
1. **系统指标采集**: 通过 `psutil` 采集 CPU、内存、磁盘、网络等系统级指标
2. **应用指标管理**: 维护请求计数、处理时间、连接数、检测次数等应用级指标
3. **时序数据存储**: 使用循环缓冲区存储指标时间序列，支持历史趋势分析
4. **统计计算**: 提供平均值、最大值、百分位数等统计功能
5. **性能追踪**: 通过装饰器支持函数执行时间自动记录

## 功能点目的

### 1. 指标点数据结构（`MetricPoint`，行 20-25）
```python
@dataclass
class MetricPoint:
    timestamp: datetime    # 采集时间戳
    value: float          # 指标值
    labels: Dict[str, str] = field(default_factory=dict)  # 标签（维度）
```

### 2. 指标序列（`MetricSeries`，行 28-73）
- **目的**: 管理单个指标的时间序列数据
- **核心功能**:
  - `add_point()`: 添加指标点
  - `get_latest()`: 获取最新值
  - `get_average(duration)`: 计算时间窗口内的平均值
  - `get_max(duration)`: 计算时间窗口内的最大值
- **存储策略**: 使用 `deque(maxlen=1000)` 限制内存占用

### 3. 指标类型支持
- **Counter（计数器）**: 单调递增的累计值（如总请求数）
- **Gauge（仪表盘）**: 可增可减的瞬时值（如当前连接数）
- **Histogram（直方图）**: 分布统计（如请求延迟分布）

## 具体技术实现

### 关键数据结构

```python
# 行 78-84: MetricsService 状态
self._metrics: Dict[str, MetricSeries] = {}      # 时序指标
self._counters: Dict[str, float] = defaultdict(float)  # 计数器
self._gauges: Dict[str, float] = {}              # 仪表盘
self._histograms: Dict[str, List[float]] = defaultdict(list)  # 直方图
self._start_time = time.time()
```

### 标准指标初始化（`_initialize_standard_metrics()`，行 91-141）

```python
# 系统指标（行 94-109）
"system_cpu_usage": MetricSeries(...),        # CPU 使用率
"system_memory_usage": MetricSeries(...),     # 内存使用率
"system_disk_usage": MetricSeries(...),       # 磁盘使用率
"system_network_bytes_sent": MetricSeries(...),  # 网络发送字节
"system_network_bytes_recv": MetricSeries(...),  # 网络接收字节

# 应用指标（行 112-132）
"app_requests_total": MetricSeries(...),      # HTTP 请求总数
"app_request_duration": MetricSeries(...),    # 请求处理时长
"app_active_connections": MetricSeries(...),  # WebSocket 活跃连接
"app_pose_detections": MetricSeries(...),     # 姿态检测次数
"app_pose_processing_time": MetricSeries(...), # 姿态处理时间
"app_csi_data_points": MetricSeries(...),     # CSI 数据点数
"app_stream_fps": MetricSeries(...),          # 流帧率

# 错误指标（行 135-141）
"app_errors_total": MetricSeries(...),        # 总错误数
"app_http_errors": MetricSeries(...),         # HTTP 错误数
```

### 核心流程

#### 1. 系统指标采集（`_collect_system_metrics()`，行 180-202）
```python
async def _collect_system_metrics(self):
    # CPU 使用率（1 秒采样间隔）
    cpu_percent = psutil.cpu_percent(interval=1)
    self._metrics["system_cpu_usage"].add_point(cpu_percent)
    
    # 内存使用率
    memory = psutil.virtual_memory()
    self._metrics["system_memory_usage"].add_point(memory.percent)
    
    # 磁盘使用率
    disk = psutil.disk_usage('/')
    disk_percent = (disk.used / disk.total) * 100
    self._metrics["system_disk_usage"].add_point(disk_percent)
    
    # 网络 I/O
    network = psutil.net_io_counters()
    self._metrics["system_network_bytes_sent"].add_point(network.bytes_sent)
    self._metrics["system_network_bytes_recv"].add_point(network.bytes_recv)
```

#### 2. 应用指标采集（`_collect_application_metrics()`，行 204-226）
```python
async def _collect_application_metrics(self):
    # 从 WebSocket 连接管理器获取活跃连接数
    from src.api.websocket.connection_manager import connection_manager
    connection_stats = await connection_manager.get_connection_stats()
    active_connections = connection_stats.get("active_connections", 0)
    self._metrics["app_active_connections"].add_point(active_connections)
    
    # 同步计数器和仪表盘值到时序指标
    for name, value in self._counters.items():
        if name in self._metrics:
            self._metrics[name].add_point(value)
```

#### 3. 直方图统计计算（`get_histogram_stats()`，行 302-321）
```python
def get_histogram_stats(self, name: str) -> Dict[str, float]:
    values = self._histograms.get(name, [])
    sorted_values = sorted(values)
    count = len(sorted_values)
    
    return {
        "count": count,
        "sum": sum(sorted_values),
        "min": sorted_values[0],
        "max": sorted_values[-1],
        "mean": sum(sorted_values) / count,
        "p50": sorted_values[int(count * 0.5)],   # 中位数
        "p90": sorted_values[int(count * 0.9)],   # 90 分位
        "p95": sorted_values[int(count * 0.95)],  # 95 分位
        "p99": sorted_values[int(count * 0.99)],  # 99 分位
    }
```

#### 4. 函数执行时间装饰器（`time_function()`，行 253-280）
```python
def time_function(self, metric_name: str):
    """Decorator to time function execution."""
    def decorator(func):
        @functools.wraps(func)
        async def async_wrapper(*args, **kwargs):
            start_time = time.time()
            try:
                return await func(*args, **kwargs)
            finally:
                duration = time.time() - start_time
                self.record_histogram(metric_name, duration)
        
        @functools.wraps(func)
        def sync_wrapper(*args, **kwargs):
            start_time = time.time()
            try:
                return func(*args, **kwargs)
            finally:
                duration = time.time() - start_time
                self.record_histogram(metric_name, duration)
        
        return async_wrapper if asyncio.iscoroutinefunction(func) else sync_wrapper
    return decorator
```

### 指标操作方法

| 方法名 | 行号 | 功能 | 使用场景 |
|-------|------|------|---------|
| `increment_counter()` | 228 | 计数器递增 | 记录请求数、错误数 |
| `set_gauge()` | 235 | 设置仪表盘值 | 记录当前连接数 |
| `record_histogram()` | 242 | 记录直方图值 | 记录延迟分布 |
| `time_function()` | 253 | 函数计时装饰器 | 自动记录函数执行时间 |

## 关键代码路径与文件引用

### 内部依赖
```
metrics.py
├── src.config.settings.Settings
└── src.api.websocket.connection_manager (延迟导入)
```

### 被调用路径
```
src/services/orchestrator.py
├── _metrics_collection_loop()  # 后台定期采集
└── metrics_service 属性访问

src/api/middleware.py (推测)
└── 请求计数、延迟记录

src/services/pose_service.py (推测)
└── 检测次数、处理时间记录
```

### 指标使用模式

```python
# 计数器使用示例
metrics_service.increment_counter("app_requests_total")
metrics_service.increment_counter("app_errors_total", value=1)

# 仪表盘使用示例
metrics_service.set_gauge("active_users", current_user_count)

# 直方图使用示例
metrics_service.record_histogram("request_duration", duration_seconds)

# 装饰器使用示例
@metrics_service.time_function("function_execution_time")
async def my_function():
    pass
```

## 依赖与外部交互

### 外部库依赖

| 库 | 用途 | 版本要求 |
|---|------|---------|
| `psutil` | 系统指标采集 | >= 5.0 |
| `asyncio` | 异步支持 | 标准库 |

### 配置依赖

| 配置项 | 来源 | 用途 |
|-------|------|------|
| `metrics_enabled` | `Settings` | 是否启用指标采集 |

### 延迟导入
```python
# 行 208: 应用指标采集
from src.api.websocket.connection_manager import connection_manager
```

## 风险、边界与改进建议

### 当前风险

#### 1. **内存使用无上限**
- **风险**: 直方图 `_histograms` 列表限制 1000 条，但计数器和仪表盘无限制
- **计算**: 假设 100 个计数器，每个名称 50 字节，总计约 5KB，可忽略
- **缓解**: 当前设计合理，内存占用可控

#### 2. **psutil 阻塞风险**
- **风险**: `psutil.cpu_percent(interval=1)` 会阻塞 1 秒
- **影响**: 在异步环境中可能阻塞事件循环
- **当前**: 在 `_collect_system_metrics()` 中直接调用，会阻塞
- **建议**: 使用 `run_in_executor` 移至线程池
  ```python
  cpu_percent = await asyncio.get_event_loop().run_in_executor(
      None, psutil.cpu_percent, 1
  )
  ```

#### 3. **指标名称硬编码**
- **风险**: 标准指标名称分散在代码各处，维护困难
- **建议**: 集中定义常量
  ```python
  class MetricNames:
      CPU_USAGE = "system_cpu_usage"
      MEMORY_USAGE = "system_memory_usage"
      # ...
  ```

#### 4. **时区处理不一致**
- **风险**: `MetricPoint` 使用 `datetime.utcnow()`，但系统其他部分可能使用本地时间
- **建议**: 统一使用带时区的 `datetime.now(timezone.utc)`

### 边界条件

| 边界条件 | 处理方式 |
|---------|---------|
| 指标序列不存在 | `get_metric()` 返回 None |
| 直方图为空 | `get_histogram_stats()` 返回空字典 |
| 时间窗口无数据 | `get_average()` / `get_max()` 返回 None |
| 服务未启动 | `collect_metrics()` 直接返回 |
| 采集异常 | 捕获并记录日志，不影响其他指标 |

### 改进建议

#### 1. **指标导出格式标准化**
```python
# 支持 Prometheus 格式导出
def export_prometheus_format(self) -> str:
    output = []
    for name, series in self._metrics.items():
        latest = series.get_latest()
        if latest:
            output.append(f"{name} {latest.value}")
    return "\n".join(output)
```

#### 2. **指标标签支持增强**
```python
# 当前仅 MetricPoint 支持标签，建议扩展到所有类型
def increment_counter(self, name: str, value: float = 1.0, 
                     labels: Optional[Dict[str, str]] = None):
    key = f"{name}" + "".join(f"{k}={v}" for k, v in (labels or {}).items())
    self._counters[key] += value
```

#### 3. **指标持久化**
```python
# 支持将指标写入时序数据库（如 InfluxDB）
async def persist_metrics(self):
    if self.settings.metrics_persistence_enabled:
        await self.influx_client.write_points(self._metrics)
```

#### 4. **动态指标注册**
```python
# 允许运行时注册新的指标类型
def register_metric(self, name: str, metric_type: str, 
                   description: str, unit: str):
    self._metrics[name] = MetricSeries(
        name=name, description=description, unit=unit
    )
```

#### 5. **指标采样率控制**
```python
# 高频指标支持采样，降低开销
class SampledMetric:
    def __init__(self, sample_rate: float = 0.1):
        self.sample_rate = sample_rate
    
    def record(self, value: float):
        if random.random() < self.sample_rate:
            self._record(value)
```

#### 6. **性能摘要增强**
```python
# 行 382-403: 现有性能摘要可扩展
async def get_performance_summary(self) -> Dict[str, Any]:
    # 添加更多维度
    return {
        "system": { ... },
        "application": { ... },
        "trends": {  # 新增趋势分析
            "cpu_trend": self._calculate_trend("system_cpu_usage"),
            "memory_trend": self._calculate_trend("system_memory_usage"),
        }
    }
```

### 文件元数据
- **文件大小**: 16,207 bytes
- **行数**: 431 行
- **类数量**: 3（MetricPoint, MetricSeries, MetricsService）
- **方法数量**: 24 个
- **复杂度**: 中等（数据统计、时序管理）
- **维护优先级**: 中（运维支持组件）
