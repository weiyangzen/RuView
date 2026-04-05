# v1/src/services/metrics.py 研究文档

## 场景与职责

`MetricsService` 是 WiFi-DensePose 系统的指标收集服务，负责收集、存储和提供系统和应用程序的运行指标。它为性能监控、容量规划和故障排查提供数据支持，是系统可观测性的重要组成部分。

**核心职责：**
1. **系统指标收集** - CPU、内存、磁盘、网络等系统级指标
2. **应用指标收集** - 请求数、连接数、处理时间等应用级指标
3. **指标存储管理** - 时间序列数据存储，支持滑动窗口
4. **统计分析** - 平均值、最大值、百分位数等统计计算
5. **性能摘要生成** - 生成系统性能摘要报告

## 功能点目的

### 1. 指标类型支持

服务支持四种标准指标类型：

| 类型 | 说明 | 使用场景 |
|------|------|----------|
| Counter | 单调递增计数器 | 请求总数、错误总数 |
| Gauge | 可增可减的瞬时值 | 当前连接数、CPU 使用率 |
| Histogram | 分布数据 | 请求延迟、处理时间 |
| MetricSeries | 时间序列 | 带时间戳的历史数据 |

### 2. 标准指标集合

**系统指标：**
- `system_cpu_usage` - CPU 使用率 (%)
- `system_memory_usage` - 内存使用率 (%)
- `system_disk_usage` - 磁盘使用率 (%)
- `system_network_bytes_sent` - 发送字节数
- `system_network_bytes_recv` - 接收字节数

**应用指标：**
- `app_requests_total` - HTTP 请求总数
- `app_request_duration` - 请求处理时间
- `app_active_connections` - 活跃 WebSocket 连接数
- `app_pose_detections` - 姿态检测次数
- `app_pose_processing_time` - 姿态处理时间
- `app_csi_data_points` - CSI 数据点处理数
- `app_stream_fps` - 流媒体帧率
- `app_errors_total` - 应用错误总数
- `app_http_errors` - HTTP 错误数

### 3. 时间序列管理

使用 `deque(maxlen=1000)` 实现滑动窗口，自动丢弃旧数据：

```python
@dataclass
class MetricSeries:
    name: str
    description: str
    unit: str
    points: deque = field(default_factory=lambda: deque(maxlen=1000))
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
```

### 指标存储

```python
class MetricsService:
    def __init__(self, settings: Settings):
        self._metrics: Dict[str, MetricSeries] = {}  # 时间序列指标
        self._counters: Dict[str, float] = defaultdict(float)  # 计数器
        self._gauges: Dict[str, float] = {}  # 仪表盘
        self._histograms: Dict[str, List[float]] = defaultdict(list)  # 直方图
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

#### 3. 时间序列查询

```python
def get_average(self, duration: timedelta) -> Optional[float]:
    """获取指定时间范围内的平均值"""
    cutoff = datetime.utcnow() - duration
    relevant_points = [
        point for point in self.points
        if point.timestamp >= cutoff
    ]
    return sum(point.value for point in relevant_points) / len(relevant_points)
```

### 装饰器模式

提供 `@time_function` 装饰器自动记录函数执行时间：

```python
def time_function(self, metric_name: str):
    def decorator(func):
        @functools.wraps(func)
        async def async_wrapper(*args, **kwargs):
            start_time = time.time()
            try:
                return await func(*args, **kwargs)
            finally:
                duration = time.time() - start_time
                self.record_histogram(metric_name, duration)
        return async_wrapper
    return decorator
```

## 关键代码路径与文件引用

### 依赖导入

```python
import psutil  # 系统指标采集
from src.config.settings import Settings
from src.api.websocket.connection_manager import connection_manager  # 延迟导入
```

### 被调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| `ServiceOrchestrator` | 直接实例化 | 服务编排，启动后台收集循环 |
| `api/routes/metrics.py` | 依赖注入 | 指标查询端点 |
| `api/middleware/logging.py` | 全局实例 | 请求时间记录 |

### 调用下游

| 被调用模块 | 用途 |
|------------|------|
| `psutil` | 系统资源监控 |
| `connection_manager` | WebSocket 连接统计 |

## 依赖与外部交互

### 核心依赖

1. **psutil**
   - CPU 使用率监控
   - 内存使用率监控
   - 磁盘使用率监控
   - 网络 I/O 统计

2. **Settings** (`src/config/settings.py`)
   - 指标启用开关
   - 收集间隔配置

3. **ConnectionManager** (`src/api/websocket/connection_manager.py`)
   - 活跃连接数统计

### 外部交互

```
┌─────────────────┐
│  MetricsService │
└────────┬────────┘
         │
    ┌────┴────┬────────┬────────┐
    ▼         ▼        ▼        ▼
┌───────┐ ┌──────┐ ┌──────┐ ┌────────┐
│ psutil│ │Connection│ │API    │ │Internal│
│       │ │Manager   │ │Routes │ │Counters│
└───────┘ └──────┘ └──────┘ └────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **psutil 调用开销**
   - 问题：`cpu_percent(interval=1)` 会阻塞 1 秒
   - 影响：在事件循环中可能降低并发性能
   - 代码：
     ```python
     async def _collect_system_metrics(self):
         cpu_percent = psutil.cpu_percent(interval=1)  # 阻塞 1 秒
     ```
   - 建议：使用 `interval=None` 或在单独线程中执行

2. **内存使用增长**
   - 问题：直方图数据保留最近 1000 个值
   - 代码：`if len(self._histograms[name]) > 1000: self._histograms[name] = self._histograms[name][-1000:]`
   - 风险：如果指标名称动态生成，可能导致内存泄漏

3. **时间精度问题**
   - 问题：使用 `datetime.utcnow()`，在时区处理上可能有问题
   - 建议：使用带时区的 `datetime.now(timezone.utc)`

4. **并发修改风险**
   - 问题：`deque` 不是线程安全的，虽然 asyncio 是单线程，但需考虑其他并发场景

### 边界情况

1. **直方图数据为空**
   - 处理：`if not values: return {}`
   - 返回空字典

2. **时间范围内无数据**
   - 处理：`if not relevant_points: return None`
   - 返回 None 表示无数据

3. **百分位数计算边界**
   - 代码：`sorted_values[int(count * 0.99)]`
   - 风险：当 count * 0.99 为整数时可能越界
   - 建议：使用 `min(int(count * 0.99), count - 1)`

4. **服务未运行**
   - 处理：`if not self._running: return`
   - 直接返回不执行收集

### 改进建议

1. **异步 psutil 调用**
   ```python
   import asyncio
   from concurrent.futures import ThreadPoolExecutor
   
   async def _collect_system_metrics(self):
       loop = asyncio.get_event_loop()
       with ThreadPoolExecutor() as pool:
           cpu_percent = await loop.run_in_executor(
               pool, psutil.cpu_percent, 1
           )
   ```

2. **指标标签支持**
   ```python
   # 当前：简单指标名称
   self.increment_counter("app_requests_total")
   
   # 建议：支持标签的指标
   self.increment_counter("app_requests_total", 
                          labels={"method": "GET", "endpoint": "/api/v1/poses"})
   ```

3. **指标导出格式**
   ```python
   # 添加 Prometheus 格式导出
   def export_prometheus_format(self) -> str:
       output = []
       for name, series in self._metrics.items():
           output.append(f"# HELP {name} {series.description}")
           output.append(f"# TYPE {name} gauge")
           latest = series.get_latest()
           if latest:
               output.append(f"{name} {latest.value}")
       return "\n".join(output)
   ```

4. **指标持久化**
   ```python
   # 支持将指标写入时序数据库
   async def persist_metrics(self, backend: str = "influxdb"):
       if backend == "influxdb":
           await self._write_to_influxdb()
       elif backend == "prometheus":
           await self._expose_for_prometheus()
   ```

5. **动态指标注册**
   ```python
   # 允许运行时注册新指标
   def register_metric(self, name: str, metric_type: str, 
                       description: str, unit: str):
       if metric_type == "gauge":
           self._metrics[name] = MetricSeries(name, description, unit)
   ```

6. **指标采样率**
   ```python
   # 高频率指标支持采样
   def increment_counter(self, name: str, value: float = 1.0, 
                         sample_rate: float = 1.0):
       if random.random() <= sample_rate:
           self._counters[name] += value / sample_rate
   ```

7. **指标过期清理**
   ```python
   # 定期清理过期的指标数据
   async def _cleanup_old_metrics(self):
       cutoff = datetime.utcnow() - timedelta(hours=24)
       for series in self._metrics.values():
           while series.points and series.points[0].timestamp < cutoff:
               series.points.popleft()
   ```
