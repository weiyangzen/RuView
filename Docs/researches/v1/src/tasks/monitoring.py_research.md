# monitoring.py 深度研究文档

## 1. 场景与职责

### 1.1 定位
`monitoring.py` 是 WiFi-DensePose API 的**系统监控任务模块**，负责收集、存储和报告系统运行状态指标。作为后台任务体系的核心观测组件，它提供全方位的系统健康度视图，支持运维决策和故障排查。

### 1.2 核心职责
- **系统资源监控**：CPU、内存、磁盘、网络等基础设施指标
- **数据库监控**：连接池状态、表行数、查询性能
- **应用监控**：业务指标（活跃会话、设备数、数据处理量）
- **性能监控**：API 响应时间、错误率、数据库查询延迟

### 1.3 业务价值
- **可观测性**：提供系统运行状态的实时视图
- **故障预警**：通过指标趋势识别潜在问题
- **性能优化**：识别性能瓶颈，指导优化方向
- **容量规划**：基于历史指标进行资源规划

---

## 2. 功能点目的

### 2.1 监控任务对比

| 监控任务 | 类名 | 监控范围 | 指标类型 | 数据来源 |
|---------|------|---------|---------|---------|
| 系统资源监控 | `SystemResourceMonitoring` | CPU、内存、磁盘、网络 | Gauge/Counter | psutil |
| 数据库监控 | `DatabaseMonitoring` | 连接池、表行数 | Gauge | SQLAlchemy + Redis |
| 应用监控 | `ApplicationMonitoring` | 业务指标、处理状态 | Gauge | 业务数据库 |
| 性能监控 | `PerformanceMonitoring` | 响应时间、错误率 | Gauge/Counter | 运行时统计 |

### 2.2 各功能点详细说明

#### 2.2.1 SystemResourceMonitoring（系统资源监控）
- **目的**：监控服务器基础设施资源使用情况
- **CPU 指标**：
  - `system_cpu_usage_percent`：CPU 使用率
  - `system_cpu_count`：CPU 核心数
  - `system_cpu_frequency_mhz`：当前频率
- **内存指标**：
  - `system_memory_*_bytes`：总/已用/可用内存
  - `system_memory_usage_percent`：使用率
  - `system_swap_*_bytes`：交换空间统计
- **磁盘指标**：
  - `system_disk_*_bytes`：总/已用/空闲空间
  - `system_disk_usage_percent`：使用率
  - `system_disk_read/write_bytes_total`：IO 统计
- **网络指标**：
  - `system_network_bytes_*_total`：收发字节数
  - `system_network_packets_*_total`：收发包数

#### 2.2.2 DatabaseMonitoring（数据库监控）
- **目的**：监控数据库连接状态和表数据量
- **PostgreSQL 连接指标**：
  - `database_connections_total`：总连接数
  - `database_connections_active`：活跃连接数
  - `database_connections_available`：可用连接数
- **Redis 连接指标**：
  - `redis_connections_active`：活跃客户端数
  - `redis_connections_blocked`：阻塞客户端数
- **表行数指标**：
  - `database_table_rows_{table_name}`：各表记录数

#### 2.2.3 ApplicationMonitoring（应用监控）
- **目的**：监控业务层面的运行指标
- **应用状态指标**：
  - `application_uptime_seconds`：应用运行时间
  - `application_active_sessions`：活跃会话数
  - `application_active_devices`：活跃设备数
- **数据处理指标**：
  - `application_csi_data_hourly`：最近 1 小时 CSI 数据量
  - `application_pose_detections_hourly`：最近 1 小时姿态检测量
- **处理状态分布**：
  - `application_csi_processing_{pending/processing/completed/failed}`

#### 2.2.4 PerformanceMonitoring（性能监控）
- **目的**：监控 API 和数据库查询性能
- **数据库性能**：
  - `performance_database_query_time_ms`：测试查询响应时间
- **API 性能**：
  - `performance_avg_response_time_ms`：平均响应时间（最近 100 次）
- **错误统计**：
  - `performance_errors_{error_type}_total`：各类错误累计次数

---

## 3. 具体技术实现

### 3.1 类层次结构

```
MonitoringTask (抽象基类)
├── SystemResourceMonitoring
├── DatabaseMonitoring
├── ApplicationMonitoring
└── PerformanceMonitoring

MonitoringManager (任务管理器)
```

### 3.2 核心数据结构与状态

#### 3.2.1 MonitoringTask 基类状态
```python
{
    "name": str,                    # 任务名称
    "enabled": bool,                # 是否启用
    "interval_seconds": int,        # 采集间隔（默认 60 秒）
    "last_run": datetime | None,    # 上次运行时间
    "run_count": int,               # 运行次数
    "error_count": int              # 错误次数
}
```

#### 3.2.2 指标数据结构
```python
{
    "name": str,                    # 指标名称（snake_case）
    "type": str,                    # 指标类型：counter/gauge/histogram
    "value": float,                 # 指标值
    "unit": str | None,             # 单位（bytes/percent/count/ms 等）
    "component": str | None,        # 组件（cpu/memory/disk/network/postgresql/redis/application）
    "description": str | None,      # 描述
    "metadata": dict | None,        # 附加元数据（timestamp 等）
    "labels": dict | None,          # 标签（用于多维指标）
    "tags": list | None             # 标签列表
}
```

#### 3.2.3 性能监控状态
```python
# PerformanceMonitoring 特有状态
{
    "response_times": List[float],      # 最近响应时间列表（最多 100 个）
    "error_counts": Dict[str, int]      # 错误类型计数器
}
```

### 3.3 关键流程

#### 3.3.1 通用监控流程
```
run(session)
├── 记录开始时间
├── 调用 collect_metrics(session) [子类实现]
├── 遍历指标列表：
│   ├── 创建 SystemMetric 模型实例
│   ├── 填充指标字段
│   └── session.add(metric)
├── 提交事务：await session.commit()
├── 更新统计信息
└── 返回结果
    └── 异常处理：回滚事务，记录错误
```

#### 3.3.2 系统资源采集流程
```
SystemResourceMonitoring.collect_metrics()
├── CPU 采集：
│   ├── psutil.cpu_percent(interval=1)
│   ├── psutil.cpu_count()
│   └── psutil.cpu_freq()
├── 内存采集：
│   ├── psutil.virtual_memory()
│   └── psutil.swap_memory()
├── 磁盘采集：
│   ├── psutil.disk_usage('/')
│   └── psutil.disk_io_counters()
├── 网络采集：
│   └── psutil.net_io_counters()
└── 返回指标列表
```

#### 3.3.3 数据库监控采集流程
```
DatabaseMonitoring.collect_metrics()
├── 获取连接统计：db_manager.get_connection_stats()
├── PostgreSQL 指标：
│   ├── total_connections = pool.size() + pool.overflow()
│   ├── checked_out = pool.checkedout()
│   └── available = pool.size() - pool.checkedout()
├── Redis 指标（如果可用）：
│   ├── connected_clients
│   └── blocked_clients
├── 表行数统计：
│   └── 对每个模型执行 SELECT COUNT(*)
└── 返回指标列表
```

#### 3.3.4 应用监控采集流程
```
ApplicationMonitoring.collect_metrics()
├── 计算运行时间：(now - start_time).total_seconds()
├── 活跃会话数：SELECT COUNT(*) WHERE status = 'active'
├── 活跃设备数：SELECT COUNT(*) WHERE status = 'active'
├── 最近 1 小时数据量：
│   ├── CSI 数据：created_at >= now - 1 hour
│   └── 姿态检测：created_at >= now - 1 hour
├── 处理状态分布：
│   └── 对每个 processing_status 统计数量
└── 返回指标列表
```

#### 3.3.5 性能监控采集流程
```
PerformanceMonitoring.collect_metrics()
├── 数据库查询性能测试：
│   ├── 记录开始时间
│   ├── 执行测试查询：SELECT COUNT(*) FROM devices
│   └── 计算耗时（毫秒）
├── 平均响应时间（如果有数据）：
│   └── avg = sum(response_times) / len(response_times)
├── 错误统计：
│   └── 遍历 error_counts 生成指标
├── 清理旧响应时间数据：
│   └── 只保留最近 100 个
└── 返回指标列表
```

### 3.4 关键代码路径

#### 3.4.1 指标存储实现（行 48-64）
```python
# 存储指标到数据库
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
```

#### 3.4.2 性能测试查询（行 573-576）
```python
# 数据库查询性能测试
start_time = time.time()
test_query = select(func.count(Device.id))
await session.execute(test_query)
db_response_time = (time.time() - start_time) * 1000  # 转换为毫秒
```

#### 3.4.3 响应时间记录（行 618-624）
```python
def record_response_time(self, response_time_ms: float):
    """Record an API response time."""
    self.response_times.append(response_time_ms)

def record_error(self, error_type: str):
    """Record an error occurrence."""
    self.error_counts[error_type] = self.error_counts.get(error_type, 0) + 1
```

#### 3.4.4 表行数统计（行 413-437）
```python
async def _get_table_counts(self, session: AsyncSession) -> Dict[str, int]:
    counts = {}
    
    # 对每个模型执行计数查询
    result = await session.execute(select(func.count(Device.id)))
    counts["devices"] = result.scalar() or 0
    
    result = await session.execute(select(func.count(Session.id)))
    counts["sessions"] = result.scalar() or 0
    
    result = await session.execute(select(func.count(CSIData.id)))
    counts["csi_data"] = result.scalar() or 0
    
    result = await session.execute(select(func.count(PoseDetection.id)))
    counts["pose_detections"] = result.scalar() or 0
    
    result = await session.execute(select(func.count(SystemMetric.id)))
    counts["system_metrics"] = result.scalar() or 0
    
    return counts
```

### 3.5 指标命名规范

| 前缀 | 含义 | 示例 |
|------|------|------|
| `system_` | 系统资源指标 | `system_cpu_usage_percent` |
| `database_` | 数据库指标 | `database_connections_active` |
| `redis_` | Redis 指标 | `redis_connections_active` |
| `application_` | 应用业务指标 | `application_active_sessions` |
| `performance_` | 性能指标 | `performance_database_query_time_ms` |

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖模块 | 路径 | 用途 |
|---------|------|------|
| Settings | `src/config/settings.py` | 监控间隔配置 |
| DatabaseManager | `src/database/connection.py` | 连接统计获取 |
| Models | `src/database/models.py` | 业务数据查询、指标存储 |
| Logger | `src/logger.py` | 结构化日志 |

### 4.2 配置项映射

```python
# 监控执行配置
monitoring_interval_seconds: int = 60      # 监控执行间隔（默认 60 秒）
metrics_enabled: bool = True                # 是否启用指标收集
performance_monitoring: bool = True         # 是否启用性能监控

# 各监控任务间隔
system_monitoring_interval: int             # 系统资源监控间隔
database_monitoring_interval: int           # 数据库监控间隔
application_monitoring_interval: int        # 应用监控间隔
performance_monitoring_interval: int        # 性能监控间隔

# 保留策略（由 cleanup.py 处理）
metrics_retention_days: int = 7             # 监控指标保留天数
```

### 4.3 调用关系

```
调用方：
├── src/commands/start.py
│   └── _start_background_tasks() → run_periodic_monitoring()
│
├── src/commands/status.py
│   └── _get_background_tasks_status() → get_monitoring_manager()
│
├── API 中间件（潜在调用方）
│   └── 通过 get_performance_task() 记录响应时间
│       └── performance_monitoring.record_response_time()
│       └── performance_monitoring.record_error()
│
└── src/cli.py
    └── 可能的 CLI 命令调用

数据流向：
MonitoringTask → SystemMetric 模型 → PostgreSQL
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 依赖 | 类型 | 用途 | 失败处理 |
|------|------|------|---------|
| psutil | Python 库 | 系统资源采集 | 部分指标可能不可用 |
| PostgreSQL | 数据库 | 指标存储、业务查询 | 异常传播 |
| Redis | 缓存 | 连接统计 | 可选，失败时跳过 |

### 5.2 Python 依赖

```python
# 标准库
import asyncio
import logging
import time
from datetime import datetime, timedelta
from typing import Dict, Any, Optional, List

# 第三方库
import psutil                        # 系统资源采集
from sqlalchemy import select, func
from sqlalchemy.ext.asyncio import AsyncSession

# 项目内部
from src.config.settings import Settings
from src.database.connection import get_database_manager
from src.database.models import SystemMetric, Device, Session, CSIData, PoseDetection
from src.logger import get_logger
```

### 5.3 指标类型说明

| 类型 | 说明 | 适用场景 |
|------|------|---------|
| `gauge` | 瞬时值，可增可减 | CPU 使用率、内存使用量、连接数 |
| `counter` | 累计值，只增不减 | 网络收发字节数、错误次数、磁盘 IO |
| `histogram` | 分布统计 | （当前未使用）响应时间分布 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险 | 描述 | 影响 | 缓解措施 |
|------|------|------|---------|
| 高频写入 | 指标数据高频写入数据库 | 数据库负载增加 | 批量写入、调整采集间隔 |
| COUNT(*) 开销 | 大表行数统计慢 | 监控任务超时 | 使用近似统计或缓存 |
| psutil 阻塞 | 某些 psutil 调用可能阻塞 | 监控延迟 | 使用超时机制 |
| 指标数据膨胀 | 长期运行导致 metrics 表过大 | 存储成本、查询慢 | cleanup.py 定期清理 |

#### 6.1.2 准确性风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 响应时间采样 | 仅记录最近 100 次，可能丢失峰值 | 平均响应时间失真 |
| 计数器重置 | 应用重启后计数器归零 | 累计值不连续 |
| 时钟漂移 | 分布式部署时时间不一致 | 指标时间戳偏差 |

#### 6.1.3 可用性风险

```python
# 当前问题：性能监控需要外部调用才能记录
performance_task = monitoring_manager.get_performance_task()
if performance_task:
    performance_task.record_response_time(response_time)

# 风险：如果 monitoring_manager 未初始化，数据丢失
```

### 6.2 边界条件

#### 6.2.1 配置边界
```python
# 间隔时间 <= 0 时禁用监控
# 由调用方控制，模块内不检查

# 性能监控响应时间列表上限
self.response_times = self.response_times[-100:]  # 只保留最近 100 个
```

#### 6.2.2 数据边界
- 表行数统计使用 `result.scalar() or 0` 处理 NULL
- psutil 某些指标可能返回 None（如 CPU 频率在容器中）
- Redis 连接信息可能不可用

### 6.3 改进建议

#### 6.3.1 高优先级

1. **指标导出格式支持**
   ```python
   # 建议：支持 Prometheus / OpenMetrics 格式
   # 实现：添加 /metrics 端点，暴露采集的指标
   ```

2. **分布式追踪集成**
   ```python
   # 建议：集成 OpenTelemetry，支持分布式追踪
   # 优势：更好的性能分析能力
   ```

3. **告警机制**
   ```python
   # 建议：内置告警规则引擎
   # 例如：CPU > 80% 持续 5 分钟触发告警
   ```

#### 6.3.2 中优先级

4. **指标聚合优化**
   ```python
   # 建议：实现指标预聚合
   # 例如：每分钟计算一次平均值，减少原始数据存储
   ```

5. **自定义指标支持**
   ```python
   # 建议：提供 API 供业务代码注册自定义指标
   # 实现：装饰器或上下文管理器
   ```

6. **健康检查增强**
   ```python
   # 建议：基于监控数据自动判断系统健康度
   # 实现：综合多个指标计算健康分数
   ```

#### 6.3.3 低优先级

7. **时序数据库支持**
   ```python
   # 建议：支持 InfluxDB / TimescaleDB
   # 优势：更好的时序数据查询性能
   ```

8. **监控 Dashboard**
   ```python
   # 建议：内置监控面板
   # 实现：基于采集数据生成图表
   ```

### 6.4 代码优化建议

#### 6.4.1 性能监控线程安全
```python
# 当前实现：列表操作非线程安全
self.response_times.append(response_time_ms)

# 建议：使用 collections.deque 或线程安全队列
from collections import deque
self.response_times = deque(maxlen=100)  # 自动维护大小
```

#### 6.4.2 批量指标写入
```python
# 当前：每个指标单独 INSERT
for metric_data in metrics:
    metric = SystemMetric(...)
    session.add(metric)

# 建议：使用 COPY 或批量 INSERT
# 对于大量指标，批量写入性能更好
```

#### 6.4.3 异步 psutil
```python
# 当前：psutil 调用是同步的，可能阻塞事件循环
# 建议：使用 run_in_executor 包装
loop = asyncio.get_event_loop()
cpu_percent = await loop.run_in_executor(None, psutil.cpu_percent, 1)
```

### 6.5 测试建议

```python
# 建议添加的测试用例
- test_system_resource_metrics          # 系统资源指标采集
- test_database_connection_metrics      # 数据库连接指标
- test_application_business_metrics     # 应用业务指标
- test_performance_response_time        # 性能响应时间记录
- test_metric_storage_format            # 指标存储格式验证
- test_monitoring_interval_compliance   # 采集间隔合规性
- test_error_handling_graceful          # 错误优雅处理
```

---

## 7. 总结

`monitoring.py` 实现了 WiFi-DensePose API 的全方位监控解决方案，通过四类监控任务覆盖基础设施、数据库、业务和性能四个维度。其设计特点包括：

1. **标准化指标模型**：统一的指标数据结构，支持多维度标签
2. **可扩展架构**：基于抽象基类的任务设计，易于添加新监控维度
3. **持久化存储**：指标数据持久化到数据库，支持历史查询
4. **性能意识**：性能监控任务支持外部调用集成，便于 API 性能追踪

主要关注点：
- 高频指标采集对数据库的写入压力
- psutil 同步调用对异步事件循环的影响
- 指标数据的长期存储和查询性能
- 与外部监控系统（如 Prometheus）的集成需求
