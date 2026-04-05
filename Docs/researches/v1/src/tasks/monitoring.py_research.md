# monitoring.py 深度研究报告

## 文件基本信息

- **文件路径**: `v1/src/tasks/monitoring.py`
- **文件大小**: 772 行
- **所属模块**: WiFi-DensePose API 后台任务系统
- **核心职责**: 系统监控与指标收集

---

## 一、场景与职责

### 1.1 业务场景

monitoring.py 是 WiFi-DensePose API 的可观测性核心组件，负责收集、存储和报告系统运行状态。该模块应对以下业务需求：

1. **系统健康监控**: 实时监控系统资源使用情况
2. **性能基准**: 建立性能基线，及时发现异常
3. **容量规划**: 基于历史数据预测资源需求
4. **故障诊断**: 提供详细的系统状态信息用于故障排查
5. **业务指标**: 跟踪业务层面的关键指标

### 1.2 核心职责

| 职责领域 | 具体描述 |
|---------|---------|
| 系统资源监控 | CPU、内存、磁盘、网络使用率 |
| 数据库监控 | 连接池状态、表行数、查询性能 |
| 应用监控 | 活跃会话、设备数、数据处理量 |
| 性能监控 | API 响应时间、错误率 |
| 指标存储 | 将收集的指标持久化到数据库 |

### 1.3 在架构中的位置

```
┌─────────────────────────────────────────────────────────┐
│                    WiFi-DensePose API                    │
├─────────────────────────────────────────────────────────┤
│                                                          │
│   ┌─────────────────────────────────────────────────┐   │
│   │              Monitoring System                   │   │
│   │              (monitoring.py)                     │   │
│   ├─────────────────────────────────────────────────┤   │
│   │                                                  │   │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────┐  │   │
│   │  │   System    │  │  Database   │  │   App   │  │   │
│   │  │  Resources  │  │   Metrics   │  │ Metrics │  │   │
│   │  └──────┬──────┘  └──────┬──────┘  └────┬────┘  │   │
│   │         │                │              │       │   │
│   │         └────────────────┼──────────────┘       │   │
│   │                          ▼                      │   │
│   │              ┌─────────────────────┐            │   │
│   │              │   SystemMetric DB   │            │   │
│   │              │   (models.py)       │            │   │
│   │              └─────────────────────┘            │   │
│   │                          │                      │   │
│   │                          ▼                      │   │
│   │              ┌─────────────────────┐            │   │
│   │              │  Metrics API /      │            │   │
│   │              │  Health Endpoint    │            │   │
│   │              └─────────────────────┘            │   │
│   │                                                  │   │
│   └─────────────────────────────────────────────────┘   │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能模块概览

| 功能模块 | 类名 | 目的 |
|---------|------|------|
| 基础监控框架 | `MonitoringTask` | 提供所有监控任务的抽象基类 |
| 系统资源监控 | `SystemResourceMonitoring` | 收集 CPU、内存、磁盘、网络指标 |
| 数据库监控 | `DatabaseMonitoring` | 监控数据库连接和表状态 |
| 应用监控 | `ApplicationMonitoring` | 收集业务层面指标 |
| 性能监控 | `PerformanceMonitoring` | 跟踪响应时间和错误率 |
| 监控管理 | `MonitoringManager` | 协调所有监控任务的执行 |

### 2.2 各功能点详细说明

#### 2.2.1 MonitoringTask 基类

**目的**: 定义监控任务的标准接口和通用行为

**核心功能**:
- 统一的指标收集接口 (`collect_metrics`)
- 指标持久化到数据库
- 错误处理和统计追踪

**指标数据结构**:
```python
{
    "name": str,           # 指标名称
    "type": str,           # 类型: counter, gauge, histogram
    "value": float,        # 指标值
    "unit": str,           # 单位
    "component": str,      # 所属组件
    "description": str,    # 描述
    "metadata": dict,      # 额外元数据
    "labels": dict,        # 标签
    "tags": list,          # 标签列表
    "source": str,         # 数据来源
}
```

#### 2.2.2 SystemResourceMonitoring

**目的**: 收集系统层面的资源使用指标

**收集指标**:

| 指标名称 | 类型 | 单位 | 说明 |
|---------|------|------|------|
| system_cpu_usage_percent | gauge | percent | CPU 使用率 |
| system_cpu_count | gauge | count | CPU 核心数 |
| system_cpu_frequency_mhz | gauge | mhz | CPU 频率 |
| system_memory_total_bytes | gauge | bytes | 总内存 |
| system_memory_used_bytes | gauge | bytes | 已用内存 |
| system_memory_available_bytes | gauge | bytes | 可用内存 |
| system_memory_usage_percent | gauge | percent | 内存使用率 |
| system_swap_total_bytes | gauge | bytes | 总交换空间 |
| system_swap_used_bytes | gauge | bytes | 已用交换空间 |
| system_disk_total_bytes | gauge | bytes | 总磁盘空间 |
| system_disk_used_bytes | gauge | bytes | 已用磁盘空间 |
| system_disk_free_bytes | gauge | bytes | 空闲磁盘空间 |
| system_disk_usage_percent | gauge | percent | 磁盘使用率 |
| system_disk_read_bytes_total | counter | bytes | 磁盘读取总量 |
| system_disk_write_bytes_total | counter | bytes | 磁盘写入总量 |
| system_network_bytes_sent_total | counter | bytes | 网络发送总量 |
| system_network_bytes_recv_total | counter | bytes | 网络接收总量 |
| system_network_packets_sent_total | counter | count | 发送包总数 |
| system_network_packets_recv_total | counter | count | 接收包总数 |

**依赖**: `psutil` 库

#### 2.2.3 DatabaseMonitoring

**目的**: 监控数据库运行状态和性能

**收集指标**:

| 指标名称 | 类型 | 单位 | 说明 |
|---------|------|------|------|
| database_connections_total | gauge | count | 总连接数 |
| database_connections_active | gauge | count | 活跃连接数 |
| database_connections_available | gauge | count | 可用连接数 |
| redis_connections_active | gauge | count | Redis 活跃连接 |
| redis_connections_blocked | gauge | count | Redis 阻塞连接 |
| database_table_rows_* | gauge | count | 各表行数 |

**表行数监控**:
- devices
- sessions
- csi_data
- pose_detections
- system_metrics

#### 2.2.4 ApplicationMonitoring

**目的**: 收集业务应用层面的指标

**收集指标**:

| 指标名称 | 类型 | 单位 | 说明 |
|---------|------|------|------|
| application_uptime_seconds | gauge | seconds | 应用运行时间 |
| application_active_sessions | gauge | count | 活跃会话数 |
| application_active_devices | gauge | count | 活跃设备数 |
| application_csi_data_hourly | gauge | count | 最近1小时 CSI 数据量 |
| application_pose_detections_hourly | gauge | count | 最近1小时检测数 |
| application_csi_processing_pending | gauge | count | 待处理 CSI 数 |
| application_csi_processing_processing | gauge | count | 处理中 CSI 数 |
| application_csi_processing_completed | gauge | count | 已完成 CSI 数 |
| application_csi_processing_failed | gauge | count | 失败 CSI 数 |

#### 2.2.5 PerformanceMonitoring

**目的**: 跟踪 API 性能和错误率

**收集指标**:

| 指标名称 | 类型 | 单位 | 说明 |
|---------|------|------|------|
| performance_database_query_time_ms | gauge | milliseconds | 数据库查询时间 |
| performance_avg_response_time_ms | gauge | milliseconds | 平均响应时间 |
| performance_errors_{type}_total | counter | count | 各类错误总数 |

**外部接口**:
```python
def record_response_time(self, response_time_ms: float):
    """记录 API 响应时间"""
    
def record_error(self, error_type: str):
    """记录错误发生"""
```

#### 2.2.6 MonitoringManager

**目的**: 统一管理所有监控任务

**核心功能**:
- 任务初始化和调度
- 防止并发执行
- 统计信息收集
- 性能监控任务访问

---

## 三、具体技术实现

### 3.1 关键流程

#### 3.1.1 监控执行流程

```
┌─────────────────────────────────────────────────────────────┐
│                  Monitoring Task Execution                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐                                           │
│  │   run()      │ ◄─────────────────────────────────────┐   │
│  └──────┬───────┘                                     │   │
│         │                                             │   │
│         ▼                                             │   │
│  ┌─────────────────┐                                  │   │
│  │ Record start    │                                  │   │
│  │ time            │                                  │   │
│  └────────┬────────┘                                  │   │
│           │                                           │   │
│           ▼                                           │   │
│  ┌─────────────────┐    ┌─────────────┐              │   │
│  │ collect_metrics │───►│   Error     │──────────────┘   │
│  │ (abstract)      │    └─────────────┘                  │
│  └────────┬────────┘                                    │
│           │ Success                                      │
│           ▼                                              │
│  ┌─────────────────┐                                     │
│  │ For each metric │                                     │
│  │ create          │                                     │
│  │ SystemMetric    │                                     │
│  │ object          │                                     │
│  └────────┬────────┘                                     │
│           │                                              │
│           ▼                                              │
│  ┌─────────────────┐                                     │
│  │ session.add()   │                                     │
│  │ session.commit()│                                     │
│  └────────┬────────┘                                     │
│           │                                              │
│           ▼                                              │
│  ┌─────────────────┐                                     │
│  │ Update stats    │                                     │
│  │ Return result   │                                     │
│  └─────────────────┘                                     │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

#### 3.1.2 SystemResourceMonitoring 指标收集流程

```
┌─────────────────────────────────────────────────────────────┐
│              SystemResourceMonitoring.collect_metrics()      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐                                         │
│  │ psutil.cpu_     │────► CPU usage, count, frequency       │
│  │ percent/count/  │         │                              │
│  │ freq            │         │                              │
│  └─────────────────┘         ▼                              │
│  ┌─────────────────┐    ┌─────────────┐                     │
│  │ psutil.virtual_ │───►│ memory      │                     │
│  │ memory()        │    │ metrics     │                     │
│  └─────────────────┘    └─────────────┘                     │
│  ┌─────────────────┐         │                              │
│  │ psutil.swap_    │─────────┤                              │
│  │ memory()        │         │                              │
│  └─────────────────┘         ▼                              │
│  ┌─────────────────┐    ┌─────────────┐                     │
│  │ psutil.disk_    │───►│ disk usage  │                     │
│  │ usage('/')      │    │ metrics     │                     │
│  └─────────────────┘    └─────────────┘                     │
│  ┌─────────────────┐         │                              │
│  │ psutil.disk_io_ │─────────┤                              │
│  │ counters()      │         │                              │
│  └─────────────────┘         ▼                              │
│  ┌─────────────────┐    ┌─────────────┐                     │
│  │ psutil.net_io_  │───►│ network     │                     │
│  │ counters()      │    │ metrics     │                     │
│  └─────────────────┘    └─────────────┘                     │
│                                   │                         │
│                                   ▼                         │
│                          ┌─────────────┐                    │
│                          │ Return all  │                    │
│                          │ metrics     │                    │
│                          │ list        │                    │
│                          └─────────────┘                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### 3.1.3 DatabaseMonitoring 指标收集流程

```
┌─────────────────────────────────────────────────────────────┐
│                DatabaseMonitoring.collect_metrics()          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────┐                                │
│  │ get_connection_stats()  │                                │
│  │ from db_manager         │                                │
│  └───────────┬─────────────┘                                │
│              │                                               │
│              ▼                                               │
│  ┌─────────────────────────┐                                │
│  │ Extract PostgreSQL      │                                │
│  │ connection metrics      │                                │
│  │ (pool size, checked     │                                │
│  │ out, available)         │                                │
│  └───────────┬─────────────┘                                │
│              │                                               │
│              ▼                                               │
│  ┌─────────────────────────┐                                │
│  │ Extract Redis           │                                │
│  │ connection metrics      │                                │
│  │ (connected_clients,     │                                │
│  │ blocked_clients)        │                                │
│  └───────────┬─────────────┘                                │
│              │                                               │
│              ▼                                               │
│  ┌─────────────────────────┐                                │
│  │ _get_table_counts()     │                                │
│  │ - SELECT COUNT(*) FROM  │                                │
│  │   devices               │                                │
│  │ - SELECT COUNT(*) FROM  │                                │
│  │   sessions              │                                │
│  │ - SELECT COUNT(*) FROM  │                                │
│  │   csi_data              │                                │
│  │ - SELECT COUNT(*) FROM  │                                │
│  │   pose_detections       │                                │
│  │ - SELECT COUNT(*) FROM  │                                │
│  │   system_metrics        │                                │
│  └───────────┬─────────────┘                                │
│              │                                               │
│              ▼                                               │
│  ┌─────────────────────────┐                                │
│  │ Return combined         │                                │
│  │ metrics list            │                                │
│  └─────────────────────────┘                                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 数据结构

#### 3.2.1 指标数据结构

```python
# 指标数据字典
{
    "name": str,              # 指标名称 (snake_case)
    "type": str,              # counter | gauge | histogram
    "value": float,           # 指标值
    "unit": str,              # bytes, percent, count, seconds, etc.
    "component": str,         # cpu | memory | disk | network | postgresql | redis | application
    "description": str,       # 人类可读描述
    "metadata": dict,         # 额外元数据，如 timestamp
    "labels": dict,           # 标签键值对
    "tags": list,             # 标签列表
    "source": str,            # 数据来源任务名
}
```

#### 3.2.2 SystemMetric 模型映射

```python
# 数据库模型字段映射
SystemMetric(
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
```

#### 3.2.3 MonitoringTask 统计结构

```python
{
    "name": str,              # 任务名称
    "enabled": bool,          # 是否启用
    "interval_seconds": int,  # 执行间隔
    "last_run": str | None,   # ISO 格式时间戳
    "run_count": int,         # 总执行次数
    "error_count": int,       # 错误次数
}
```

#### 3.2.4 监控结果结构

```python
# 成功结果
{
    "task": str,              # 任务名称
    "status": "success",
    "start_time": str,        # ISO 格式
    "duration_ms": float,
    "metrics_collected": int, # 收集的指标数
}

# 失败结果
{
    "task": str,
    "status": "error",
    "start_time": str,
    "duration_ms": float,
    "error": str,
    "metrics_collected": 0,
}
```

### 3.3 关键代码路径

#### 3.3.1 文件组织

```
v1/src/tasks/monitoring.py
├── 导入依赖 (lines 1-20)
├── MonitoringTask 基类 (lines 23-101)
│   ├── __init__ (lines 26-33)
│   ├── collect_metrics (lines 35-37) [抽象方法]
│   ├── run (lines 39-90) [模板方法]
│   │   ├── 收集指标 (line 46)
│   │   ├── 创建 SystemMetric 对象 (lines 49-61)
│   │   ├── 添加到会话 (line 62)
│   │   └── 提交事务 (line 64)
│   └── get_stats (lines 92-101)
├── SystemResourceMonitoring (lines 104-322)
│   ├── __init__ (lines 107-109)
│   └── collect_metrics (lines 111-321)
│       ├── CPU 指标 (lines 116-151)
│       ├── 内存指标 (lines 153-212)
│       ├── 磁盘指标 (lines 214-277)
│       └── 网络指标 (lines 279-320)
├── DatabaseMonitoring (lines 325-437)
│   ├── __init__ (lines 328-330)
│   ├── collect_metrics (lines 332-410)
│   └── _get_table_counts (lines 413-436)
├── ApplicationMonitoring (lines 440-555)
│   ├── __init__ (lines 443-446)
│   └── collect_metrics (lines 448-554)
├── PerformanceMonitoring (lines 558-624)
│   ├── __init__ (lines 561-565)
│   ├── collect_metrics (lines 567-615)
│   ├── record_response_time (lines 618-620)
│   └── record_error (lines 622-624)
├── MonitoringManager (lines 627-741)
│   ├── __init__ (lines 630-637)
│   ├── _initialize_tasks (lines 639-651)
│   ├── run_all_tasks (lines 653-705)
│   ├── run_task (lines 707-725)
│   ├── get_stats (lines 727-736)
│   └── get_performance_task (lines 738-740)
└── 全局函数 (lines 744-772)
    ├── get_monitoring_manager (lines 747-752)
    └── run_periodic_monitoring (lines 755-772)
```

### 3.4 psutil 使用详解

#### 3.4.1 CPU 监控

```python
# CPU 使用率 (阻塞调用，等待1秒)
cpu_percent = psutil.cpu_percent(interval=1)

# CPU 核心数
cpu_count = psutil.cpu_count()

# CPU 频率
cpu_freq = psutil.cpu_freq()  # scurrent, min, max
```

#### 3.4.2 内存监控

```python
# 虚拟内存
memory = psutil.virtual_memory()
# total, available, percent, used, free, active, inactive, buffers, cached

# 交换内存
swap = psutil.swap_memory()
# total, used, free, percent, sin, sout
```

#### 3.4.3 磁盘监控

```python
# 磁盘使用率
disk_usage = psutil.disk_usage('/')
# total, used, free, percent

# 磁盘 IO
disk_io = psutil.disk_io_counters()
# read_bytes, write_bytes, read_count, write_count, read_time, write_time
```

#### 3.4.4 网络监控

```python
# 网络 IO
network_io = psutil.net_io_counters()
# bytes_sent, bytes_recv, packets_sent, packets_recv, errin, errout, dropin, dropout
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖

| 被依赖文件 | 用途 |
|-----------|------|
| `src.config.settings.Settings` | 获取监控配置参数 |
| `src.database.connection.get_database_manager` | 获取数据库连接管理器 |
| `src.database.models.SystemMetric` | 指标存储模型 |
| `src.database.models.Device` | 设备统计查询 |
| `src.database.models.Session` | 会话统计查询 |
| `src.database.models.CSIData` | CSI 数据统计查询 |
| `src.database.models.PoseDetection` | 检测结果统计查询 |
| `src.logger.get_logger` | 日志记录 |

### 4.2 配置参数映射

| 配置项 | 用途 | 默认值 |
|-------|------|--------|
| `system_monitoring_interval` | 系统资源监控间隔 | - |
| `database_monitoring_interval` | 数据库监控间隔 | - |
| `application_monitoring_interval` | 应用监控间隔 | - |
| `performance_monitoring_interval` | 性能监控间隔 | - |
| `monitoring_interval_seconds` | 监控任务执行间隔 | `60` (1分钟) |
| `metrics_enabled` | 是否启用指标收集 | `True` |

### 4.3 调用方引用

| 调用方文件 | 调用方式 | 用途 |
|-----------|---------|------|
| `src/cli.py` (line 317) | `get_monitoring_manager()` | CLI 任务执行 |
| `src/commands/start.py` (line 167) | `run_periodic_monitoring()` | 启动后台监控任务 |
| `tests/integration/test_full_system_integration.py` (line 20) | `get_monitoring_manager()` | 集成测试 |

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖类型 | 名称 | 用途 |
|---------|------|------|
| Python 标准库 | `asyncio` | 异步执行 |
| Python 标准库 | `time` | 性能计时 |
| Python 标准库 | `datetime` | 时间戳 |
| 第三方库 | `psutil` | 系统资源监控 |
| 第三方库 | `sqlalchemy` | 数据库查询和写入 |

### 5.2 psutil 详细说明

**psutil** (process and system utilities) 是一个跨平台的库，用于检索进程和系统利用率信息。

**安装**:
```bash
pip install psutil
```

**权限要求**:
- Linux: 通常不需要特殊权限
- macOS: 可能需要授权
- Windows: 需要管理员权限获取某些信息

### 5.3 数据库交互

#### 5.3.1 指标写入流程

```
MonitoringTask.run()
    │
    ├──► collect_metrics() ──► 返回指标列表
    │
    ├──► for metric in metrics:
    │       SystemMetric(...) ──► 创建 ORM 对象
    │       session.add(metric)
    │
    └──► session.commit() ──► 批量写入数据库
```

#### 5.3.2 统计查询

```python
# 活跃会话数
select(func.count(Session.id)).where(Session.status == "active")

# 活跃设备数
select(func.count(Device.id)).where(Device.status == "active")

# 最近1小时 CSI 数据
select(func.count(CSIData.id)).where(
    CSIData.created_at >= (now - 1 hour)
)

# 处理状态统计
select(func.count(CSIData.id)).where(
    CSIData.processing_status == status
)
```

---

## 六、风险、边界与改进建议

### 6.1 潜在风险

#### 6.1.1 高风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 指标数据爆炸 | system_metrics 表持续增长 | 存储耗尽，查询变慢 |
| psutil 调用开销 | 某些 psutil 调用可能阻塞 | 影响监控任务执行 |
| 数据库连接压力 | 频繁写入监控数据 | 占用连接池资源 |

#### 6.1.2 中风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 时间精度问题 | 不同指标时间戳可能不一致 | 关联分析困难 |
| 指标丢失 | 监控任务失败导致数据缺失 | 监控盲区 |
| 权限问题 | psutil 某些功能需要特权 | 指标不完整 |

#### 6.1.3 低风险

| 风险 | 描述 | 影响 |
|-----|------|------|
| 时区混淆 | 使用 utcnow() 但显示可能混淆 | 时间理解错误 |
| 浮点精度 | 某些指标计算可能有精度问题 | 微小误差 |

### 6.2 边界情况

#### 6.2.1 已处理的边界

- **指标收集失败**: 异常捕获，返回错误状态
- **数据库写入失败**: 事务回滚，记录错误
- **psutil 返回 None**: 条件判断，跳过该指标
- **并发执行**: `MonitoringManager.running` 标志防止并发

#### 6.2.2 未处理的边界

- **psutil 调用超时**: 未设置超时机制
- **指标值溢出**: 未检查数值范围
- **标签/元数据过大**: 未限制 JSON 字段大小
- **数据库不可写**: 未处理只读数据库情况

### 6.3 改进建议

#### 6.3.1 高优先级

1. **指标采样和聚合**
   ```python
   # 原始指标保留短时间，聚合数据长期保留
   async def aggregate_metrics(self, session):
       # 按小时聚合
       # 删除原始数据，保留聚合值
   ```

2. **异步 psutil 调用**
   ```python
   # 将阻塞调用放入线程池
   loop = asyncio.get_event_loop()
   cpu_percent = await loop.run_in_executor(
       None, psutil.cpu_percent, 1
   )
   ```

3. **指标缓冲写入**
   ```python
   # 批量写入而非逐条
   class BufferedMetricWriter:
       def __init__(self, batch_size=100):
           self.buffer = []
           self.batch_size = batch_size
       
       async def add(self, metric):
           self.buffer.append(metric)
           if len(self.buffer) >= self.batch_size:
               await self.flush()
   ```

#### 6.3.2 中优先级

1. **指标导出**: 支持 Prometheus、InfluxDB 等格式
2. **告警机制**: 基于阈值触发告警
3. **分布式追踪**: 集成 OpenTelemetry
4. **自定义指标**: 支持业务自定义指标注册

#### 6.3.3 低优先级

1. **指标可视化**: 内置简单的图表展示
2. **预测分析**: 基于历史数据预测资源需求
3. **智能阈值**: 动态调整告警阈值

### 6.4 测试建议

```python
# 建议增加的测试用例

async def test_system_resource_metrics():
    """测试系统资源指标收集"""
    pass

async def test_database_connection_metrics():
    """测试数据库连接指标"""
    pass

async def test_application_metrics_accuracy():
    """测试应用指标准确性"""
    pass

async def test_performance_response_time_recording():
    """测试响应时间记录"""
    pass

async def test_metrics_persistence():
    """测试指标持久化"""
    pass

async def test_monitoring_task_error_handling():
    """测试监控任务错误处理"""
    pass
```

---

## 七、总结

monitoring.py 实现了 WiFi-DensePose API 的完整可观测性解决方案，通过多维度监控提供系统运行状态的全面视图。其设计特点包括：

1. **多维度监控**: 覆盖系统、数据库、应用、性能四个层面
2. **标准化指标**: 统一的指标格式和存储
3. **可扩展架构**: 基类设计便于添加新监控类型
4. **持久化存储**: 指标数据入库支持历史分析

主要改进方向应关注指标采样聚合、异步 psutil 调用和批量写入优化，以提升监控系统的性能和可扩展性。
