# Research: v1/src/commands/status.py

## 场景与职责

`status.py` 是 WiFi-DensePose API 的服务器状态查询命令实现模块，提供全面的系统健康检查和监控信息收集。该模块在以下场景中使用：

1. **运维监控**: 管理员定期检查服务运行状态
2. **故障排查**: 服务异常时快速定位问题
3. **自动化监控**: 配合监控脚本或系统（如 Nagios、Zabbix）
4. **健康检查**: 负载均衡器后端健康检查
5. **CLI 交互**: 用户通过命令行查看服务状态

核心职责包括：
- 服务器进程状态检测（运行状态、PID、启动时间、资源使用）
- 系统信息收集（主机名、平台、Python 版本、运行时间）
- 配置状态展示（环境、调试模式、功能开关）
- 数据库连接和表统计（详细模式）
- 后台任务状态监控（详细模式）
- 系统资源使用监控（CPU、内存、磁盘、网络）
- 健康状态评估（多维度健康检查）
- 支持文本和 JSON 两种输出格式

## 功能点目的

### 1. 状态查询主入口 (`status_command`)
**目的**: 提供统一的异步状态查询接口

**参数**:
- `output_format`: 输出格式 ("text" | "json")
- `detailed`: 是否包含详细信息

### 2. 综合状态收集 (`_collect_status_data`)
**目的**: 聚合多维度状态信息

**数据结构**:
```python
{
    "timestamp": ISO8601 时间戳,
    "server": 服务器进程状态,
    "system": 系统信息,
    "configuration": 配置状态,
    "database": 数据库状态 (detailed),
    "background_tasks": 后台任务状态 (detailed),
    "resources": 资源使用 (detailed),
    "health": 健康评估 (detailed),
}
```

### 3. 服务器状态检测 (`_get_server_status`)
**目的**: 获取服务进程详细信息

**收集指标**:
| 指标 | 说明 |
|------|------|
| running | 是否运行中 |
| pid | 进程 ID |
| start_time | 进程启动时间 |
| uptime_seconds | 运行时长 |
| memory_usage_mb | 内存使用 (MB) |
| cpu_percent | CPU 使用率 |
| status | 进程状态 (sleeping/running) |
| num_threads | 线程数 |
| connections | 网络连接数 |

**依赖**: `psutil` 库获取进程信息

### 4. 系统信息收集 (`_get_system_status`)
**目的**: 收集主机环境和运行时信息

**信息项**:
- 主机名 (`os.uname().nodename`)
- 平台 (`os.uname().sysname`)
- 架构 (`os.uname().machine`)
- Python 版本
- 系统启动时间
- 系统运行时长

### 5. 配置状态展示 (`_get_configuration_status`)
**目的**: 展示当前运行的配置摘要

**展示项**:
- 环境 (development/staging/production)
- 调试模式
- 版本号
- 监听地址和端口
- 数据库配置状态
- Redis 启用状态
- 监控/清理/备份任务启用状态

### 6. 数据库状态检测 (`_get_database_status`)
**目的**: 详细检查数据库连接和表统计（详细模式）

**检查内容**:
- 连接状态测试
- 连接池统计
- 各表记录数统计

**涉及表**:
| 表名 | 模型 | 用途 |
|------|------|------|
| devices | Device | WiFi 设备信息 |
| sessions | Session | 数据采集会话 |
| csi_data | CSIData | CSI 原始数据 |
| pose_detections | PoseDetection | 姿态检测结果 |
| system_metrics | SystemMetric | 系统监控指标 |
| audit_logs | AuditLog | 审计日志 |

**安全注意**: 使用表名白名单防止 SQL 注入

### 7. 后台任务状态 (`_get_background_tasks_status`)
**目的**: 监控周期性任务的运行状态

**监控任务**:
- Cleanup (清理任务)
- Monitoring (监控任务)
- Backup (备份任务)

**统计信息**:
- 运行状态
- 上次执行时间
- 执行次数
- 错误次数

### 8. 资源使用监控 (`_get_resource_usage`)
**目的**: 收集系统级资源使用指标

**监控维度**:

**CPU**:
- 使用率百分比
- 核心数

**内存**:
- 总量/使用量/可用量 (MB)
- 使用百分比

**Swap**:
- 总量/使用量 (MB)
- 使用百分比

**磁盘**:
- 总量/使用量/剩余量 (GB)
- 使用百分比

**网络**:
- 发送/接收字节数
- 发送/接收数据包数

### 9. 健康状态评估 (`_get_health_status`)
**目的**: 综合评估系统健康状况并识别问题

**健康等级**:
- `healthy`: 健康
- `warning`: 警告
- `critical`: 严重
- `unhealthy`: 不健康

**检查项**:
| 检查项 | 阈值 | 状态判定 |
|--------|------|----------|
| database | 连接成功 | healthy/unhealthy |
| disk_space | >90% critical, >80% warning | 分级 |
| memory | >90% critical, >80% warning | 分级 |
| log_directory | 可访问 | healthy/unhealthy |
| backup_directory | 可访问 | healthy/unhealthy |

### 10. 文本格式化输出 (`_print_text_status`)
**目的**: 生成人类可读的状态报告

**输出特点**:
- 使用 Emoji 图标增强可读性
- 结构化分块展示
- 自动格式化时长、大小
- 颜色友好（通过日志系统）

### 11. 快速状态查询 (`get_quick_status`)
**目的**: 提供单行状态摘要，适合脚本解析

### 12. 健康检查 (`check_health`)
**目的**: 布尔型健康检查，适合自动化监控

## 具体技术实现

### 关键流程

```
status_command()
└── _collect_status_data()
    ├── _get_server_status()
    │   └── get_server_status() [from stop.py]
    │       └── psutil.Process()
    ├── _get_system_status()
    │   └── psutil.os.uname()
    ├── _get_configuration_status()
    ├── _get_database_status() [detailed]
    │   ├── DatabaseManager.test_connection()
    │   └── SQLAlchemy ORM 查询
    ├── _get_background_tasks_status() [detailed]
    │   ├── CleanupManager.get_stats()
    │   ├── MonitoringManager.get_stats()
    │   └── BackupManager.get_stats()
    ├── _get_resource_usage() [detailed]
    │   └── psutil 各模块
    └── _get_health_status() [detailed]
        ├── 数据库连接测试
        ├── psutil.disk_usage()
        └── psutil.virtual_memory()
```

### 数据结构

**服务器状态详情**:
```python
{
    "running": bool,
    "pid": int | None,
    "pid_file": str,
    "pid_file_exists": bool,
    "start_time": str | None,      # ISO8601
    "uptime_seconds": float | None,
    "memory_usage_mb": float | None,
    "cpu_percent": float | None,
    "status": str | None,          # process status
    "num_threads": int | None,
    "connections": int | None,
    "error": str | None,
}
```

**健康状态结构**:
```python
{
    "status": "healthy" | "warning" | "critical" | "unhealthy",
    "checks": {
        "database": str,
        "disk_space": str,
        "memory": str,
        "log_directory": str,
        "backup_directory": str,
    },
    "issues": [str],  # 问题描述列表
}
```

### 协议与命令

**进程信息获取** (psutil):
```python
process = psutil.Process(pid)
process.create_time()      # 启动时间
process.memory_info().rss  # 内存使用
process.cpu_percent()      # CPU 使用率
process.status()           # 进程状态
process.num_threads()      # 线程数
process.connections()      # 网络连接
```

**系统信息获取**:
```python
psutil.os.uname()          # 系统标识
psutil.boot_time()         # 系统启动时间
psutil.cpu_percent()       # CPU 使用率
psutil.virtual_memory()    # 内存信息
psutil.disk_usage('/')     # 磁盘使用
psutil.net_io_counters()   # 网络 IO
```

## 关键代码路径与文件引用

### 内部依赖

| 模块路径 | 用途 |
|---------|------|
| `src.config.settings.Settings` | 配置访问 |
| `src.logger.get_logger` | 日志记录 |
| `src.commands.stop.get_server_status` | 服务器状态检测 |
| `src.database.connection.get_database_manager` | 数据库连接 |
| `src.database.models.*` | ORM 模型 |
| `src.tasks.cleanup.get_cleanup_manager` | 清理任务管理器 |
| `src.tasks.monitoring.get_monitoring_manager` | 监控任务管理器 |
| `src.tasks.backup.get_backup_manager` | 备份任务管理器 |

### 外部依赖

| 包 | 用途 |
|---|------|
| `psutil` | 系统/进程信息收集 |
| `json` | JSON 序列化 |
| `datetime` | 时间处理 |

### 关键代码行

- **L19-40**: `status_command` 主入口
- **L43-61**: `_collect_status_data` 数据收集协调
- **L64-96**: `_get_server_status` 服务器状态
- **L99-110**: `_get_system_status` 系统信息
- **L113-127**: `_get_configuration_status` 配置状态
- **L130-190**: `_get_database_status` 数据库状态（含 SQL 注入防护）
- **L193-225**: `_get_background_tasks_status` 后台任务状态
- **L228-273**: `_get_resource_usage` 资源使用
- **L276-347**: `_get_health_status` 健康评估
- **L350-476**: `_print_text_status` 文本格式化输出
- **L478-490**: `get_quick_status` 快速状态
- **L493-511**: `check_health` 健康检查

## 依赖与外部交互

### 数据库交互

```python
# 连接测试
db_manager = get_database_manager(settings)
await db_manager.test_connection()

# 表统计（使用 ORM 防止 SQL 注入）
result = await session.execute(
    select(func.count()).select_from(model)
)
count = result.scalar()
```

**安全设计**: 
- 使用 SQLAlchemy ORM 而非原始 SQL
- 表名白名单验证
- 参数化查询

### 进程交互

```python
# 通过 psutil 获取进程信息
from src.commands.stop import get_server_status
status = get_server_status(settings)

if status["running"] and status["pid"]:
    process = psutil.Process(status["pid"])
    # 获取详细进程信息
```

### 任务管理器交互

```python
# 清理任务状态
cleanup_manager = get_cleanup_manager(settings)
tasks_status["cleanup"] = cleanup_manager.get_stats()

# 监控任务状态
monitoring_manager = get_monitoring_manager(settings)
tasks_status["monitoring"] = monitoring_manager.get_stats()

# 备份任务状态
backup_manager = get_backup_manager(settings)
tasks_status["backup"] = backup_manager.get_stats()
```

## 风险、边界与改进建议

### 已知风险

1. **psutil 访问权限**
   - 风险: 非特权用户可能无法访问某些进程信息
   - 位置: `_get_server_status` L93
   - 缓解: 已捕获 `psutil.NoSuchProcess` 和 `psutil.AccessDenied`

2. **数据库查询性能**
   - 风险: 大表 COUNT 查询可能耗时较长
   - 位置: `_get_database_status` L179
   - 影响: 状态查询响应延迟

3. **资源监控 CPU 开销**
   - 风险: `cpu_percent(interval=1)` 阻塞 1 秒
   - 位置: `_get_resource_usage` L232
   - 影响: 状态查询总耗时

4. **并发状态查询**
   - 风险: 多个监控脚本同时查询可能增加系统负载
   - 建议: 添加缓存机制

### 边界条件

| 场景 | 行为 |
|------|------|
| 服务未运行 | running=false, 其他字段为 None |
| PID 文件存在但进程不存在 | running=false, pid_file_exists=true |
| 数据库连接失败 | connected=false, error=异常信息 |
| 后台任务管理器未初始化 | 返回 error 字段 |
| 磁盘使用 100% | disk_space=critical, 加入 issues |
| 内存使用 100% | memory=critical, 加入 issues |

### 改进建议

1. **添加缓存机制**
```python
from functools import lru_cache
import time

class StatusCache:
    def __init__(self, ttl=10):
        self.ttl = ttl
        self._cache = {}
        self._timestamp = {}
    
    async def get(self, key, fetch_func):
        now = time.time()
        if key in self._cache and now - self._timestamp[key] < self.ttl:
            return self._cache[key]
        
        value = await fetch_func()
        self._cache[key] = value
        self._timestamp[key] = now
        return value
```

2. **异步资源监控**
```python
# 当前 cpu_percent(interval=1) 是阻塞的
# 建议使用线程池
import asyncio
from concurrent.futures import ThreadPoolExecutor

executor = ThreadPoolExecutor(max_workers=1)

async def get_cpu_percent_async():
    loop = asyncio.get_event_loop()
    return await loop.run_in_executor(executor, psutil.cpu_percent, 1)
```

3. **数据库查询优化**
```python
# 使用近似统计（PostgreSQL）
async def get_table_count_approx(session, table_name):
    query = text("""
        SELECT reltuples::BIGINT as estimate 
        FROM pg_class 
        WHERE relname = :table_name
    """)
    result = await session.execute(query, {"table_name": table_name})
    return result.scalar()
```

4. **健康检查阈值配置化**
```python
# 当前阈值硬编码，建议配置化
class HealthThresholds:
    disk_warning = 80  # 可配置
    disk_critical = 90
    memory_warning = 80
    memory_critical = 90
```

5. **添加 Prometheus 指标端点**
```python
# 将状态数据导出为 Prometheus 格式
async def metrics_endpoint():
    status_data = await _collect_status_data(settings, detailed=True)
    return format_prometheus_metrics(status_data)
```

6. **历史趋势数据**
```python
# 存储历史状态数据用于趋势分析
class StatusHistory:
    async def record(self, status_data):
        # 存储到数据库或时序数据库
        pass
    
    async def get_trends(self, hours=24):
        # 返回趋势数据
        pass
```

### 测试建议

1. 单元测试: 模拟 psutil 各种返回值
2. 集成测试: 验证数据库查询准确性
3. 性能测试: 大表 COUNT 查询性能
4. 并发测试: 多客户端同时查询
5. 边界测试: 100% 磁盘/内存使用情况
