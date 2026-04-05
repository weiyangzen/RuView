# v1/src/services/metrics.py 研究文档

## 场景与职责

`MetricsService` 是 WiFi-DensePose 系统的指标收集服务，负责收集、存储和提供应用程序的各类性能指标。该服务实现了多维度的指标追踪机制，包括系统级指标（CPU、内存、磁盘、网络）和应用级指标（请求数、连接数、姿态检测数等），为系统监控和性能优化提供数据支撑。

**核心职责：**
- 系统资源指标收集（CPU、内存、磁盘、网络）
- 应用程序指标管理（计数器、仪表盘、直方图）
- 时间序列数据存储与查询
- 性能统计与聚合计算

## 功能点目的

### 1. 指标类型支持

支持四种标准指标类型：

| 类型 | 用途 | 示例 |
|------|------|------|
| Counter（计数器） | 单调递增的累计值 | 总请求数、错误数 |
| Gauge（仪表盘） | 可增可减的瞬时值 | 活跃连接数、队列长度 |
| Histogram（直方图） | 数值分布统计 | 请求延迟、处理时间 |
| MetricSeries（时间序列） | 带时间戳的数据点序列 | CPU 使用率历史 |

### 2. 系统指标采集

使用 `psutil` 库采集系统级指标：

```python
async def _collect_system_metrics(self):
    # CPU 使用率
    cpu_percent = psutil.cpu_percent(interval=1)
    
    # 内存使用率
    memory = psutil.virtual_memory()
    
    # 磁盘使用率
    disk = psutil.disk_usage('/')
    
    # 网络 I/O
    network = psutil.net_io_counters()
```

### 3. 应用指标收集

通过 WebSocket 连接管理器获取应用状态：

```python
from src.api.websocket.connection_manager import connection_manager
connection_stats = await connection_manager.get_connection_stats()
active_connections = connection_stats.get("active_connections", 0)
```

### 4. 时间序列存储

使用 `deque` 实现固定大小的环形缓冲区：

```python
@dataclass
class MetricSeries:
    points: deque = field(default_factory=lambda: deque(maxlen=1000))
    
    def add_point(self, value: float, labels: Optional[Dict[str, str]] = None):
        point = MetricPoint(
            timestamp=datetime.utcnow(),
            value=value,
            labels=labels or {}
        )
        self.points.append(point)
```

## 具体技术实现

### 核心数据结构

```python
@dataclass
class MetricPoint:
    """单个指标数据点"""
    timestamp: datetime
    value: float
    labels: Dict[str, str] = field(default_factory=dict)

@dataclass
class MetricSeries:
    """指标时间序列"""
    name: str                    # 指标名称
    description: str             # 指标描述
    unit: str                    # 单位
    points: deque                # 数据点队列（最大1000条）
    
    def add_point(self, value: float, labels: Optional[Dict[str, str]] = None)
    def get_latest(self) -> Optional[MetricPoint]
    def get_average(self, duration: timedelta) -> Optional[float]
    def get_max(self, duration: timedelta) -> Optional[float]
```

### 指标存储结构

```python
self._metrics: Dict[str, MetricSeries] = {}      # 时间序列指标
self._counters: Dict[str, float] = defaultdict(float)  # 计数器
self._gauges: Dict[str, float] = {}              # 仪表盘
self._histograms: Dict[str, List[float]] = defaultdict(list)  # 直方图
```

### 标准指标定义

```python
def _initialize_standard_metrics(self):
    self._metrics.update({
        # 系统指标
        "system_cpu_usage": MetricSeries(..., "percent"),
        "system_memory_usage": MetricSeries(..., "percent"),
        "system_disk_usage": MetricSeries(..., "percent"),
        "system_network_bytes_sent": MetricSeries(..., "bytes"),
        "system_network_bytes_recv": MetricSeries(..., "bytes"),
        
        # 应用指标
        "app_requests_total": MetricSeries(..., "count"),
        "app_request_duration": MetricSeries(..., "seconds"),
        "app_active_connections": MetricSeries(..., "count"),
        "app_pose_detections": MetricSeries(..., "count"),
        "app_pose_processing_time": MetricSeries(..., "seconds"),
        "app_csi_data_points": MetricSeries(..., "count"),
        "app_stream_fps": MetricSeries(..., "fps"),
        
        # 错误指标
        "app_errors_total": MetricSeries(..., "count"),
        "app_http_errors": MetricSeries(..., "count"),
    })
```

### 关键流程

#### 1. 指标收集流程

```
collect_metrics()
├── _collect_system_metrics()
│   ├── psutil.cpu_percent(interval=1)
│   ├── psutil.virtual_memory()
│   ├── psutil.disk_usage('/')
│   └── psutil.net_io_counters()
└── _collect_application_metrics()
    ├── connection_manager.get_connection_stats()
    └── 更新计数器和仪表盘
```

#### 2. 直方图统计计算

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
        "p50": sorted_values[int(count * 0.5)],
        "p90": sorted_values[int(count * 0.9)],
        "p95": sorted_values[int(count * 0.95)],
        "p99": sorted_values[int(count * 0.99)],
    }
```

#### 3. 时间范围聚合

```python
def get_average(self, duration: timedelta) -> Optional[float]:
    cutoff = datetime.utcnow() - duration
    relevant_points = [
        point for point in self.points
        if point.timestamp >= cutoff
    ]
    return sum(point.value for point in relevant_points) / len(relevant_points)
```

### 装饰器实现

```python
def time_function(self, metric_name: str):
    """函数执行时间装饰器"""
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

## 关键代码路径与文件引用

### 依赖关系

```
metrics.py
├── src.config.settings.Settings              # 配置管理
├── src.api.websocket.connection_manager      # WebSocket 连接统计
│   └── connection_manager
└── psutil                                     # 系统资源采集
```

### 被调用方

| 模块 | 用途 |
|------|------|
| `src/services/orchestrator.py` | 编排器定期触发指标收集 |
| `src/api/routes/metrics.py` | 指标查询 API 端点 |
| `src/api/routes/system.py` | 系统状态查询 |
| `src/middleware/metrics.py` | HTTP 请求指标记录 |

### 关键方法清单

| 方法 | 行号 | 职责 |
|------|------|------|
| `__init__` | 78 | 初始化指标存储结构 |
| `_initialize_standard_metrics` | 91 | 定义标准指标 |
| `initialize` | 143 | 服务初始化 |
| `collect_metrics` | 165 | 收集所有指标 |
| `_collect_system_metrics` | 180 | 系统指标采集 |
| `_collect_application_metrics` | 204 | 应用指标采集 |
| `increment_counter` | 228 | 计数器递增 |
| `set_gauge` | 235 | 仪表盘设置 |
| `record_histogram` | 242 | 直方图记录 |
| `time_function` | 253 | 执行时间装饰器 |
| `get_histogram_stats` | 302 | 直方图统计计算 |
| `get_all_metrics` | 323 | 获取所有指标 |
| `get_performance_summary` | 382 | 性能摘要 |

## 依赖与外部交互

### psutil 交互

```python
import psutil

# CPU 使用率（阻塞 1 秒采样）
cpu_percent = psutil.cpu_percent(interval=1)

# 内存信息
memory = psutil.virtual_memory()
self._metrics["system_memory_usage"].add_point(memory.percent)

# 磁盘使用
disk = psutil.disk_usage('/')
disk_percent = (disk.used / disk.total) * 100

# 网络 I/O
network = psutil.net_io_counters()
```

### WebSocket 连接管理器交互

```python
from src.api.websocket.connection_manager import connection_manager

async def _collect_application_metrics(self):
    connection_stats = await connection_manager.get_connection_stats()
    active_connections = connection_stats.get("active_connections", 0)
    self._metrics["app_active_connections"].add_point(active_connections)
```

## 风险、边界与改进建议

### 潜在风险

1. **psutil CPU 采样阻塞**
   ```python
   cpu_percent = psutil.cpu_percent(interval=1)  # 阻塞 1 秒
   ```
   - 会阻塞事件循环 1 秒
   - 建议：使用非阻塞方式或在单独线程中执行
   ```python
   cpu_percent = await asyncio.to_thread(psutil.cpu_percent, interval=1)
   ```

2. **内存使用增长**
   - 每个 MetricSeries 最多存储 1000 个点
   - 大量指标时内存占用可观
   - 建议：实现数据压缩或持久化到时序数据库

3. **直方图数据无限增长**
   ```python
   self._histograms[name].append(value)
   if len(self._histograms[name]) > 1000:
       self._histograms[name] = self._histograms[name][-1000:]
   ```
   - 每次超限都创建新列表，效率低
   - 建议：使用 `collections.deque` 替代 list

4. **时间精度问题**
   - 使用 `datetime.utcnow()` 可能受系统时间调整影响
   - 建议：使用 `time.monotonic()` 计算持续时间

### 边界条件

| 场景 | 处理逻辑 |
|------|----------|
| 服务未运行 | 跳过指标收集 |
| psutil 不可用 | 捕获异常，记录错误日志 |
| 直方图为空 | 返回空字典 |
| 时间范围内无数据 | 返回 None |
| 指标不存在 | 返回 None 或 0 |

### 性能考虑

1. **指标收集频率**
   - 系统指标收集阻塞 1 秒（CPU 采样）
   - 建议：降低系统指标收集频率（如每 5 秒一次）

2. **直方图排序开销**
   ```python
   sorted_values = sorted(values)  # O(n log n)
   ```
   - 每次查询都排序
   - 建议：使用近似算法（如 t-digest）

3. **时间范围查询线性扫描**
   ```python
   relevant_points = [p for p in self.points if p.timestamp >= cutoff]
   ```
   - 时间复杂度 O(n)
   - 建议：使用有序索引或分层时间范围

### 改进建议

1. **异步 psutil 调用**
   ```python
   async def _collect_system_metrics(self):
       cpu_percent = await asyncio.to_thread(psutil.cpu_percent, interval=1)
       memory = await asyncio.to_thread(psutil.virtual_memory)
       ...
   ```

2. **指标持久化**
   ```python
   class MetricsPersistence:
       async def flush_to_database(self, metrics: Dict[str, MetricSeries]):
           """定期将指标刷写到时序数据库"""
           for name, series in metrics.items():
               await self.influxdb.write_points(series.points)
               series.points.clear()
   ```

3. **直方图优化**
   ```python
   from collections import deque
   
   class Histogram:
       def __init__(self, max_size=1000):
           self.values: deque = deque(maxlen=max_size)
       
       def add(self, value: float):
           self.values.append(value)
       
       def get_percentile(self, p: float) -> float:
           # 使用快速选择算法 O(n)
           return np.percentile(self.values, p * 100)
   ```

4. **指标标签支持**
   ```python
   def increment_counter(self, name: str, value: float = 1.0, 
                        labels: Optional[Dict[str, str]] = None):
       """支持标签的计数器，便于多维度分析"""
       label_key = ",".join(f"{k}={v}" for k, v in (labels or {}).items())
       full_name = f"{name}{{{label_key}}}"
       self._counters[full_name] += value
   ```

5. **指标导出格式**
   ```python
   def export_prometheus_format(self) -> str:
       """导出 Prometheus 格式的指标"""
       lines = []
       for name, series in self._metrics.items():
           lines.append(f"# HELP {name} {series.description}")
           lines.append(f"# TYPE {name} gauge")
           latest = series.get_latest()
           if latest:
               lines.append(f"{name} {latest.value}")
       return "\n".join(lines)
   ```

6. **自适应采样**
   ```python
   class AdaptiveSampler:
       """根据指标变化率自适应调整采样频率"""
       def should_sample(self, metric_name: str) -> bool:
           last_value = self._last_values.get(metric_name)
           current_value = self._get_current_value(metric_name)
           
           if last_value is None:
               return True
           
           change_rate = abs(current_value - last_value) / last_value
           return change_rate > self.threshold
   ```

---

**文档生成时间**: 2026-04-05  
**对应代码版本**: v1/src/services/metrics.py (431 lines)
