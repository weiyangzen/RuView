# status.py 深度研究文档

## 1. 场景与职责

### 1.1 定位与用途
`status.py` 是 WiFi-DensePose API 的服务器状态查询与监控命令核心实现模块，负责：
- **服务器运行状态检测**：通过 PID 文件和进程检查判断服务是否运行
- **系统资源监控**：收集 CPU、内存、磁盘、网络等系统级指标
- **数据库健康检查**：验证数据库连接、查询表记录数、检查连接池状态
- **后台任务状态**：获取 cleanup、monitoring、backup 任务的运行统计
- **健康评估**：综合多项指标给出 healthy/warning/critical 健康评级
- **多格式输出**：支持文本（人类可读）和 JSON（机器解析）两种输出格式

### 1.2 使用场景

| 场景 | 命令示例 | 输出 |
|------|----------|------|
| 快速检查 | `wifi-densepose status` | 简洁文本状态 |
| 详细诊断 | `wifi-densepose status --detailed` | 完整系统信息 |
| 自动化监控 | `wifi-densepose status --format json` | JSON 格式供脚本解析 |
| 健康检查 | 调用 `check_health()` | 返回布尔值 |
| 单行状态 | 调用 `get_quick_status()` | 适合 shell 提示符 |

### 1.3 架构位置
```
CLI Entry (cli.py)
    ↓
status_command() ← 本模块主入口
    ↓
_collect_status_data() 状态数据收集器
    ├── _get_server_status()      服务器进程状态
    ├── _get_system_status()      系统信息
    ├── _get_configuration_status() 配置摘要
    ├── _get_database_status()    数据库状态（detailed）
    ├── _get_background_tasks_status() 任务状态（detailed）
    ├── _get_resource_usage()     资源使用（detailed）
    └── _get_health_status()      健康评估（detailed）
    ↓
_print_text_status() / json.dumps() 输出格式化
```

---

## 2. 功能点目的

### 2.1 核心功能清单

| 功能点 | 目的 | 触发条件 |
|--------|------|----------|
| 进程状态检测 | 判断服务器是否正在运行 | 始终执行 |
| 进程信息获取 | 获取 PID、启动时间、内存、CPU 使用率 | 进程存在时 |
| 系统信息收集 | 主机名、平台、Python 版本、运行时间 | 始终执行 |
| 配置状态摘要 | 显示关键配置项的启用状态 | 始终执行 |
| 数据库连接检查 | 验证数据库可连接性 | detailed=True |
| 表记录统计 | 查询各表记录数量 | detailed=True |
| 后台任务统计 | 获取任务管理器状态 | detailed=True |
| 系统资源监控 | CPU、内存、磁盘、网络使用率 | detailed=True |
| 健康评估 | 综合评分：healthy/warning/critical | detailed=True |

### 2.2 状态数据结构

```python
status_data = {
    "timestamp": "2024-01-15T08:30:00",  # ISO 格式时间戳
    "server": {                           # 服务器状态
        "running": True,
        "pid": 12345,
        "pid_file": "/path/to/pid",
        "pid_file_exists": True,
        "start_time": "2024-01-15T08:00:00",
        "uptime_seconds": 1800,
        "memory_usage_mb": 128.5,
        "cpu_percent": 2.3,
        "status": "running",
        "num_threads": 15,
    },
    "system": {                           # 系统信息
        "hostname": "server-01",
        "platform": "Linux",
        "architecture": "x86_64",
        "python_version": "3.11.0",
        "boot_time": "2024-01-15T06:00:00",
        "uptime_seconds": 9000,
    },
    "configuration": {                    # 配置摘要
        "environment": "production",
        "debug": False,
        "version": "1.0.0",
        "host": "0.0.0.0",
        "port": 8000,
        "database_configured": True,
        "redis_enabled": True,
        "monitoring_enabled": True,
    },
    "database": {...},        # detailed 模式
    "background_tasks": {...}, # detailed 模式
    "resources": {...},        # detailed 模式
    "health": {...},           # detailed 模式
}
```

### 2.3 健康评估逻辑

```python
health = {
    "status": "healthy",  # 总体状态
    "checks": {},         # 各项检查详情
    "issues": [],         # 发现的问题列表
}
```

**评估规则**：

| 检查项 | healthy | warning | critical/unhealthy |
|--------|---------|---------|-------------------|
| database | 连接成功 | - | 连接失败 |
| disk_space | <80% | 80-90% | >90% |
| memory | <80% | 80-90% | >90% |
| log_directory | 存在且可访问 | - | 不存在 |
| backup_directory | 存在且可访问 | - | 不存在 |

**总体状态优先级**：critical > unhealthy > warning > healthy

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 服务器状态字典
```python
{
    "running": bool,           # 是否运行中
    "pid": Optional[int],      # 进程ID
    "pid_file": str,           # PID文件路径
    "pid_file_exists": bool,   # PID文件是否存在
    "start_time": str,         # ISO格式启动时间
    "uptime_seconds": float,   # 运行秒数
    "memory_usage_mb": float,  # 内存使用(MB)
    "cpu_percent": float,      # CPU使用率
    "status": str,             # 进程状态
    "num_threads": int,        # 线程数
    "connections": int,        # 连接数
}
```

#### 3.1.2 资源使用字典
```python
{
    "cpu": {
        "usage_percent": float,
        "count": int,
    },
    "memory": {
        "total_mb": float,
        "used_mb": float,
        "available_mb": float,
        "usage_percent": float,
    },
    "swap": {...},
    "disk": {
        "total_gb": float,
        "used_gb": float,
        "free_gb": float,
        "usage_percent": float,
    },
    "network": {
        "bytes_sent": int,
        "bytes_recv": int,
        "packets_sent": int,
        "packets_recv": int,
    },
}
```

### 3.2 核心流程详解

#### 3.2.1 服务器状态获取 (`_get_server_status`)

```python
async def _get_server_status(settings: Settings) -> Dict[str, Any]:
    # 1. 复用 stop.py 的 get_server_status() 获取基础状态
    from src.commands.stop import get_server_status
    status = get_server_status(settings)
    
    # 2. 如果进程运行中，使用 psutil 获取详细信息
    if status["running"] and status["pid"]:
        process = psutil.Process(status["pid"])
        
        server_info.update({
            "start_time": datetime.fromtimestamp(process.create_time()).isoformat(),
            "uptime_seconds": time.time() - process.create_time(),
            "memory_usage_mb": process.memory_info().rss / (1024 * 1024),
            "cpu_percent": process.cpu_percent(),
            "status": process.status(),
            "num_threads": process.num_threads(),
            "connections": len(process.connections()),
        })
```

**技术要点**：
- 复用 `stop.py` 的 `get_server_status()` 避免代码重复
- `psutil.Process()` 可能抛出 `NoSuchProcess` 或 `AccessDenied`
- `cpu_percent()` 需要间隔采样，首次调用返回 0.0

#### 3.2.2 数据库状态获取 (`_get_database_status`)

```python
async def _get_database_status(settings: Settings) -> Dict[str, Any]:
    db_status = {
        "connected": False,
        "connection_pool": None,
        "tables": {},
        "error": None,
    }
    
    try:
        # 1. 测试连接
        db_manager = get_database_manager(settings)
        await db_manager.test_connection()
        db_status["connected"] = True
        
        # 2. 获取连接池统计
        connection_stats = await db_manager.get_connection_stats()
        db_status["connection_pool"] = connection_stats
        
        # 3. 查询各表记录数
        async with db_manager.get_async_session() as session:
            tables = {
                "devices": Device,
                "sessions": Session,
                "csi_data": CSIData,
                "pose_detections": PoseDetection,
                "system_metrics": SystemMetric,
                "audit_logs": AuditLog,
            }
            
            # 白名单验证防止 SQL 注入
            allowed_table_names = set(tables.keys())
            
            for table_name, model in tables.items():
                if table_name not in allowed_table_names:
                    continue  # 安全检查
                
                # 使用 SQLAlchemy ORM 安全查询
                result = await session.execute(
                    select(func.count()).select_from(model)
                )
                count = result.scalar()
                db_status["tables"][table_name] = {"count": count}
    
    except Exception as e:
        db_status["error"] = str(e)
```

**安全设计**：
- 使用白名单验证表名，防止 SQL 注入
- 使用 SQLAlchemy ORM 而非原始 SQL
- 每个表查询独立 try-except，单表失败不影响其他表

#### 3.2.3 健康状态评估 (`_get_health_status`)

```python
async def _get_health_status(settings: Settings) -> Dict[str, Any]:
    health = {
        "status": "healthy",
        "checks": {},
        "issues": [],
    }
    
    # 1. 数据库健康检查
    try:
        await db_manager.test_connection()
        health["checks"]["database"] = "healthy"
    except Exception as e:
        health["checks"]["database"] = "unhealthy"
        health["issues"].append(f"Database connection failed: {e}")
        health["status"] = "unhealthy"
    
    # 2. 磁盘空间检查
    disk = psutil.disk_usage('/')
    disk_usage_percent = (disk.used / disk.total) * 100
    
    if disk_usage_percent > 90:
        health["checks"]["disk_space"] = "critical"
        health["issues"].append(f"Disk usage critical: {disk_usage_percent:.1f}%")
        health["status"] = "critical"
    elif disk_usage_percent > 80:
        health["checks"]["disk_space"] = "warning"
        health["issues"].append(f"Disk usage high: {disk_usage_percent:.1f}%")
        if health["status"] == "healthy":
            health["status"] = "warning"
    else:
        health["checks"]["disk_space"] = "healthy"
    
    # 3. 内存检查（类似逻辑）
    # 4. 目录可访问性检查
    
    return health
```

### 3.3 输出格式化

#### 3.3.1 文本格式输出 (`_print_text_status`)

使用 emoji 和格式化提升可读性：

```python
def _print_text_status(status_data: Dict[str, Any], detailed: bool) -> None:
    print("=" * 60)
    print("WiFi-DensePose API Server Status")
    print("=" * 60)
    
    # 服务器状态使用 emoji
    if server["running"]:
        print(f"   ✅ Running (PID: {server['pid']})")
        print(f"   ⏱️  Uptime: {uptime}")
        print(f"   💾 Memory: {server['memory_usage_mb']:.1f} MB")
    else:
        print("   ❌ Not running")
    
    # 配置状态使用布尔 emoji
    print(f"   Database: {'✅' if config['database_configured'] else '❌'}")
    print(f"   Redis: {'✅' if config['redis_enabled'] else '❌'}")
```

#### 3.3.2 JSON 格式输出

```python
if output_format == "json":
    print(json.dumps(status_data, indent=2, default=str))
```

使用 `default=str` 处理 datetime 等非 JSON 序列化类型。

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
status.py
├── src.config.settings.Settings              # 配置类 [v1/src/config/settings.py]
├── src.logger.get_logger                     # 日志 [v1/src/logger.py]
├── src.commands.stop.get_server_status       # 进程状态 [v1/src/commands/stop.py]
├── src.database.connection.get_database_manager  # 数据库 [v1/src/database/connection.py]
├── src.database.models                       # 模型类 [v1/src/database/models.py]
│   ├── Device
│   ├── Session
│   ├── CSIData
│   ├── PoseDetection
│   ├── SystemMetric
│   └── AuditLog
├── src.tasks.cleanup.get_cleanup_manager     # 清理任务 [v1/src/tasks/cleanup.py]
├── src.tasks.monitoring.get_monitoring_manager  # 监控任务 [v1/src/tasks/monitoring.py]
└── src.tasks.backup.get_backup_manager       # 备份任务 [v1/src/tasks/backup.py]
```

### 4.2 外部依赖

| 包 | 用途 | 关键 API |
|----|------|----------|
| psutil | 系统/进程信息 | Process(), cpu_percent(), virtual_memory(), disk_usage() |
| json | JSON 序列化 | dumps() |
| datetime | 时间处理 | utcnow(), fromtimestamp() |
| sqlalchemy | 数据库查询 | select(), func.count() |

### 4.3 关键代码行引用

| 功能 | 行号 | 代码片段 |
|------|------|----------|
| 主入口 | 19-41 | `async def status_command(...)` |
| 数据收集 | 43-62 | `async def _collect_status_data(...)` |
| 服务器状态 | 64-97 | `async def _get_server_status(...)` |
| 系统状态 | 99-111 | `def _get_system_status(...)` |
| 配置状态 | 113-128 | `def _get_configuration_status(...)` |
| 数据库状态 | 130-191 | `async def _get_database_status(...)` |
| 后台任务状态 | 193-226 | `async def _get_background_tasks_status(...)` |
| 资源使用 | 228-274 | `def _get_resource_usage(...)` |
| 健康状态 | 276-348 | `async def _get_health_status(...)` |
| 文本输出 | 350-476 | `def _print_text_status(...)` |
| 快速状态 | 478-491 | `def get_quick_status(...)` |
| 健康检查 | 493-512 | `async def check_health(...)` |

---

## 5. 依赖与外部交互

### 5.1 配置依赖

**必需配置项**：
```python
log_directory: str      # PID 文件位置
database_url: str       # 或 db_host/db_name/db_user 组合
```

**可选配置项**：
```python
redis_enabled: bool = True
monitoring_interval_seconds: int = 60
cleanup_interval_seconds: int = 3600
backup_interval_seconds: int = 86400
```

### 5.2 数据库交互

```python
# 连接测试
from src.database.connection import get_database_manager
db_manager = get_database_manager(settings)
await db_manager.test_connection()

# 连接池统计
connection_stats = await db_manager.get_connection_stats()
# 返回: {"postgresql": {...}, "redis": {...}}

# 表记录数查询
async with db_manager.get_async_session() as session:
    result = await session.execute(select(func.count(Device.id)))
    count = result.scalar()
```

### 5.3 后台任务管理器交互

```python
# 获取各任务管理器统计
from src.tasks.cleanup import get_cleanup_manager
cleanup_manager = get_cleanup_manager(settings)
cleanup_stats = cleanup_manager.get_stats()
# 返回: {"manager": {...}, "tasks": [...]}

from src.tasks.monitoring import get_monitoring_manager
monitoring_manager = get_monitoring_manager(settings)
monitoring_stats = monitoring_manager.get_stats()

from src.tasks.backup import get_backup_manager
backup_manager = get_backup_manager(settings)
backup_stats = backup_manager.get_stats()
```

### 5.4 进程状态交互

```python
# 复用 stop.py 的进程状态检测
from src.commands.stop import get_server_status
status = get_server_status(settings)
# 返回: {"running": bool, "pid": int, "pid_file": str, "pid_file_exists": bool}

# 使用 psutil 获取详细进程信息
import psutil
process = psutil.Process(status["pid"])
process.create_time()      # 启动时间戳
process.memory_info().rss  # 常驻内存
process.cpu_percent()      # CPU 使用率
process.num_threads()      # 线程数
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| psutil 访问权限 | 中 | 非 root 用户可能无法访问某些进程信息 | try-except 捕获 AccessDenied |
| 数据库查询超时 | 中 | 大表 count(*) 可能耗时较长 | 考虑添加查询超时 |
| 并发状态修改 | 低 | 获取状态期间数据可能变化 | 状态是时间点快照，符合预期 |
| JSON 序列化失败 | 低 | 某些类型可能无法序列化 | 使用 default=str 处理 |
| PID 复用 | 低 | PID 被操作系统复用 | 结合启动时间验证 |

### 6.2 边界条件

```python
# 1. 进程不存在时 psutil 抛出异常
try:
    process = psutil.Process(status["pid"])
except (psutil.NoSuchProcess, psutil.AccessDenied) as e:
    server_info["error"] = f"Cannot access process info: {e}"

# 2. 网络接口可能不存在
network = psutil.net_io_counters()
if network:  # 检查是否为 None
    {...}

# 3. CPU 频率可能不可用
cpu_freq = psutil.cpu_freq()
if cpu_freq:  # 某些虚拟环境返回 None
    {...}

# 4. 表名白名单安全检查
allowed_table_names = set(tables.keys())
if table_name not in allowed_table_names:
    continue  # 防止 SQL 注入
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **异步数据库查询超时**
```python
# 当前无超时，大表可能阻塞
# 建议添加超时机制
await asyncio.wait_for(session.execute(query), timeout=5.0)
```

2. **缓存频繁查询**
```python
# 表记录数查询较昂贵，可考虑缓存
@lru_cache(maxsize=1)
async def get_cached_table_counts():
    # 缓存 30 秒
    pass
```

3. **进程启动时间验证**
```python
# 防止 PID 复用导致误判
process = psutil.Process(pid)
start_time = process.create_time()
# 与 PID 文件记录的时间对比
```

#### 6.3.2 中优先级

4. **健康检查阈值可配置**
```python
# 当前阈值硬编码（80%/90%）
# 建议从配置读取
health_warning_threshold: float = 80.0
health_critical_threshold: float = 90.0
```

5. **添加更多健康检查项**
```python
# 可添加：
- Redis 延迟检查
- 磁盘 inode 使用率
- 文件描述符使用率
- 网络连接数
```

6. **历史趋势数据**
```python
# 保存历史状态数据，支持趋势分析
class StatusHistory:
    def record(self, status_data: dict): ...
    def get_trend(self, minutes: int = 60): ...
```

#### 6.3.3 低优先级

7. **WebSocket 连接统计**
```python
# 添加 WebSocket 连接数到状态
from src.api.websocket.connection_manager import connection_manager
ws_stats = await connection_manager.get_connection_stats()
```

8. **Prometheus 格式输出**
```python
# 支持 /metrics 端点格式
if output_format == "prometheus":
    print(format_prometheus_metrics(status_data))
```

### 6.4 测试建议

| 测试类型 | 测试内容 |
|----------|----------|
| 单元测试 | 各状态获取函数（mock psutil、数据库）|
| 集成测试 | 完整状态收集流程 |
| 异常测试 | 数据库断开、进程不存在、权限不足 |
| 性能测试 | 大表 count(*) 性能 |
| 输出测试 | 文本/JSON 格式验证 |

---

## 7. 附录

### 7.1 相关文件清单

| 文件路径 | 说明 |
|----------|------|
| v1/src/commands/status.py | 本文件 |
| v1/src/commands/start.py | 启动命令（互补）|
| v1/src/commands/stop.py | 停止命令（复用 get_server_status）|
| v1/src/cli.py | CLI 入口 |
| v1/src/config/settings.py | 配置定义 |
| v1/src/database/connection.py | 数据库连接 |
| v1/src/database/models.py | 数据模型 |
| v1/src/tasks/cleanup.py | 清理任务管理器 |
| v1/src/tasks/monitoring.py | 监控任务管理器 |
| v1/src/tasks/backup.py | 备份任务管理器 |

### 7.2 输出示例

#### 文本格式（简洁模式）
```
============================================================
WiFi-DensePose API Server Status
============================================================
Timestamp: 2024-01-15T08:30:00

🖥️  Server Status:
   ✅ Running (PID: 12345)
   ⏱️  Uptime: 0:30:00
   💾 Memory: 128.5 MB
   🔧 CPU: 2.3%
   🧵 Threads: 15

🖥️  System:
   Hostname: server-01
   Platform: Linux (x86_64)
   Python: 3.11.0
   Uptime: 2:30:00

⚙️  Configuration:
   Environment: production
   Debug: False
   API Version: 1.0.0
   Listen: 0.0.0.0:8000
   Database: ✅
   Redis: ✅
   Monitoring: ✅
   Cleanup: ✅
   Backup: ✅

============================================================
```

#### JSON 格式（详细模式）
```json
{
  "timestamp": "2024-01-15T08:30:00",
  "server": {
    "running": true,
    "pid": 12345,
    "memory_usage_mb": 128.5,
    "cpu_percent": 2.3
  },
  "health": {
    "status": "healthy",
    "checks": {
      "database": "healthy",
      "disk_space": "healthy",
      "memory": "healthy"
    },
    "issues": []
  }
}
```
