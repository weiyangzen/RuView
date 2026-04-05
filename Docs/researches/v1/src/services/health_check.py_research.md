# v1/src/services/health_check.py 研究文档

## 场景与职责

`HealthCheckService` 是 WiFi-DensePose 系统的健康检查服务，负责监控整个应用的健康状态。该服务实现了分层的健康检查机制，包括 API 服务、数据库、Redis、硬件服务、姿态服务和流服务的健康状态检测。

**核心职责：**
- 多服务健康状态监控：同时检查 6 个核心组件的健康状态
- 健康状态聚合：根据各组件状态计算整体系统健康状态
- 历史记录维护：保留最近 10 次健康检查结果
- 错误跟踪：记录错误次数和最后错误信息

**适用场景：**
- 生产环境监控：通过 `/health` 端点暴露系统健康状态
- 容器编排：为 Kubernetes/Docker Swarm 提供健康探针
- 告警触发：基于健康状态变化触发告警通知

## 功能点目的

| 功能点 | 目的 | 实现细节 |
|--------|------|----------|
| 健康状态枚举 | 标准化健康状态表示 | `HealthStatus` 枚举：HEALTHY/DEGRADED/UNHEALTHY/UNKNOWN |
| 健康检查结果 | 结构化存储单次检查结果 | `HealthCheck` dataclass：名称、状态、消息、耗时、详情 |
| 服务健康信息 | 跟踪单个服务的健康历史 | `ServiceHealth` dataclass：状态、检查历史、运行时间、错误计数 |
| 并发健康检查 | 并行执行多个健康检查 | `asyncio.gather()` 并发执行 6 个检查 |
| 整体健康聚合 | 根据各服务状态计算整体状态 | 优先级：UNHEALTHY > DEGRADED > UNKNOWN > HEALTHY |

## 具体技术实现

### 关键数据结构

```python
# 行 18-23: 健康状态枚举
class HealthStatus(Enum):
    HEALTHY = "healthy"
    DEGRADED = "degraded"
    UNHEALTHY = "unhealthy"
    UNKNOWN = "unknown"

# 行 26-34: 单次健康检查结果
@dataclass
class HealthCheck:
    name: str
    status: HealthStatus
    message: str
    timestamp: datetime = field(default_factory=datetime.utcnow)
    duration_ms: float = 0.0
    details: Dict[str, Any] = field(default_factory=dict)

# 行 37-46: 服务健康信息
@dataclass
class ServiceHealth:
    name: str
    status: HealthStatus
    last_check: Optional[datetime] = None
    checks: List[HealthCheck] = field(default_factory=list)
    uptime: float = 0.0
    error_count: int = 0
    last_error: Optional[str] = None
```

### 核心流程

#### 1. 初始化流程 (行 59-77)

```
initialize()
├── 创建 6 个服务的健康跟踪对象
│   ├── api: ServiceHealth("api", HealthStatus.UNKNOWN)
│   ├── database: ServiceHealth("database", HealthStatus.UNKNOWN)
│   ├── redis: ServiceHealth("redis", HealthStatus.UNKNOWN)
│   ├── hardware: ServiceHealth("hardware", HealthStatus.UNKNOWN)
│   ├── pose: ServiceHealth("pose", HealthStatus.UNKNOWN)
│   └── stream: ServiceHealth("stream", HealthStatus.UNKNOWN)
└── 设置 _initialized = True
```

#### 2. 健康检查执行流程 (行 92-130)

```
perform_health_checks()
├── 检查 _running 状态
├── 并发执行 6 个健康检查
│   ├── _check_api_health()
│   ├── _check_database_health()
│   ├── _check_redis_health()
│   ├── _check_hardware_health()
│   ├── _check_pose_health()
│   └── _check_stream_health()
├── 收集结果（处理异常）
├── 更新每个服务的健康信息
└── 返回检查结果字典
```

#### 3. 整体健康状态计算 (行 384-430)

```
get_overall_health()
├── 收集所有服务状态
├── 优先级判断
│   ├── 所有 HEALTHY → 整体 HEALTHY
│   ├── 任何 UNHEALTHY → 整体 UNHEALTHY
│   ├── 任何 DEGRADED → 整体 DEGRADED
│   └── 其他 → UNKNOWN
├── 生成状态消息
└── 返回包含服务详情的整体状态
```

### 关键代码路径

**行 132-160: API 健康检查**
```python
async def _check_api_health(self) -> HealthCheck:
    start_time = time.time()
    try:
        uptime = time.time() - self._start_time
        status = HealthStatus.HEALTHY
        message = "API is running normally"
        details = {
            "uptime_seconds": uptime,
            "uptime_formatted": str(timedelta(seconds=int(uptime)))
        }
    except Exception as e:
        status = HealthStatus.UNHEALTHY
        message = f"API health check failed: {e}"
        details = {"error": str(e)}
    duration_ms = (time.time() - start_time) * 1000
    return HealthCheck(name="api", status=status, message=message, 
                       duration_ms=duration_ms, details=details)
```

**行 162-201: 数据库健康检查**
```python
async def _check_database_health(self) -> HealthCheck:
    start_time = time.time()
    try:
        from src.database.connection import get_database_manager
        db_manager = get_database_manager()
        if not db_manager.is_connected():
            status = HealthStatus.UNHEALTHY
            message = "Database is not connected"
        else:
            await db_manager.test_connection()
            status = HealthStatus.HEALTHY
            message = "Database is connected and responsive"
            details = {
                "connected": True,
                "pool_size": db_manager.get_pool_size(),
                "active_connections": db_manager.get_active_connections()
            }
    except Exception as e:
        status = HealthStatus.UNHEALTHY
        message = f"Database health check failed: {e}"
    # ...
```

**行 241-280: 硬件服务健康检查**
```python
async def _check_hardware_health(self) -> HealthCheck:
    start_time = time.time()
    try:
        from src.api.dependencies import get_hardware_service
        hardware_service = get_hardware_service()
        if hasattr(hardware_service, 'get_status'):
            status_info = await hardware_service.get_status()
            if status_info.get("status") == "healthy":
                status = HealthStatus.HEALTHY
                message = "Hardware service is operational"
            else:
                status = HealthStatus.DEGRADED
                message = f"Hardware service status: {status_info.get('status', 'unknown')}"
    except Exception as e:
        status = HealthStatus.UNHEALTHY
        message = f"Hardware health check failed: {e}"
    # ...
```

**行 364-382: 服务健康信息更新**
```python
def _update_service_health(self, service_name: str, health_check: HealthCheck):
    if service_name not in self._services:
        self._services[service_name] = ServiceHealth(service_name, HealthStatus.UNKNOWN)
    service_health = self._services[service_name]
    service_health.status = health_check.status
    service_health.last_check = health_check.timestamp
    service_health.uptime = time.time() - self._start_time
    # 保留最近 10 次检查
    service_health.checks.append(health_check)
    if len(service_health.checks) > 10:
        service_health.checks.pop(0)
    # 错误跟踪
    if health_check.status == HealthStatus.UNHEALTHY:
        service_health.error_count += 1
        service_health.last_error = health_check.message
```

## 关键代码路径与文件引用

### 依赖的模块

| 模块路径 | 用途 | 导入位置 |
|----------|------|----------|
| `src.config.settings.Settings` | 应用配置 | 行 13 |
| `src.database.connection.get_database_manager` | 数据库连接检查 | 行 168（延迟导入） |
| `src.api.dependencies.get_hardware_service` | 硬件服务状态 | 行 247（延迟导入） |
| `src.api.dependencies.get_pose_service` | 姿态服务状态 | 行 288（延迟导入） |
| `src.api.dependencies.get_stream_service` | 流服务状态 | 行 329（延迟导入） |
| `redis.asyncio` | Redis 连接检查 | 行 216（延迟导入） |

### 调用方

| 文件路径 | 调用方法 | 用途 |
|----------|----------|------|
| `v1/src/services/orchestrator.py:35` | `HealthCheckService(settings)` | 编排器创建实例 |
| `v1/src/services/orchestrator.py:54` | `initialize()` | 初始化健康检查服务 |
| `v1/src/services/orchestrator.py:122` | `start()` | 启动健康检查服务 |
| `v1/src/services/orchestrator.py:189` | `perform_health_checks()` | 后台健康检查循环 |
| `v1/src/services/orchestrator.py:238` | `shutdown()` | 关闭健康检查服务 |

### 配置项依赖

| 配置项 | 类型 | 默认值 | 用途 |
|--------|------|--------|------|
| `health_check_interval` | int | 30 | 健康检查间隔（秒） |
| `redis_enabled` | bool | True | 是否启用 Redis 检查 |

## 依赖与外部交互

### 延迟导入模式

为避免循环导入，所有服务检查均采用延迟导入：

```python
# 行 168: 数据库检查
from src.database.connection import get_database_manager

# 行 247: 硬件服务检查
from src.api.dependencies import get_hardware_service

# 行 288: 姿态服务检查
from src.api.dependencies import get_pose_service

# 行 329: 流服务检查
from src.api.dependencies import get_stream_service

# 行 216: Redis 检查
import redis.asyncio as redis
```

### 健康检查耗时统计

每个健康检查都记录执行耗时：
```python
start_time = time.time()
# ... 检查逻辑 ...
duration_ms = (time.time() - start_time) * 1000
```

### 并发执行机制

使用 `asyncio.gather` 并发执行所有检查：
```python
checks = [
    self._check_api_health(),
    self._check_database_health(),
    self._check_redis_health(),
    self._check_hardware_health(),
    self._check_pose_health(),
    self._check_stream_health(),
]
check_results = await asyncio.gather(*checks, return_exceptions=True)
```

## 风险、边界与改进建议

### 潜在风险

1. **循环导入风险**
   - 虽然使用了延迟导入，但如果依赖模块初始化时反向导入本模块，仍可能导致循环导入
   - 建议将健康检查逻辑抽取为独立的 checker 类

2. **健康检查超时**
   - 当前实现没有设置单个健康检查的超时时间
   - 如果某个服务检查挂起，可能导致整个健康检查流程阻塞

3. **Redis 检查过于简单**
   - 仅执行 `ping()` 命令，不验证实际功能
   - 建议增加更全面的 Redis 功能检查

4. **服务状态缓存**
   - 每次调用 `perform_health_checks()` 都执行实时检查
   - 高频调用可能导致服务压力增加

### 边界情况

1. **服务未初始化时调用**
   - 行 94-95: 如果 `_running` 为 False，返回空字典
   - 调用方可能误判为系统健康

2. **异常处理**
   - 行 117-126: 使用 `isinstance(result, Exception)` 判断异常
   - 如果检查返回非 Exception 的异常对象，可能无法正确处理

3. **Redis 未配置**
   - 行 210-213: 如果 Redis 未配置，返回 UNKNOWN 状态
   - 这可能掩盖实际的 Redis 配置问题

### 改进建议

1. **添加超时机制**
   ```python
   async def _check_with_timeout(self, check_func, timeout=5.0):
       try:
           return await asyncio.wait_for(check_func(), timeout=timeout)
       except asyncio.TimeoutError:
           return HealthCheck(
               name=check_func.__name__,
               status=HealthStatus.UNHEALTHY,
               message=f"Health check timed out after {timeout}s",
               duration_ms=timeout * 1000
           )
   ```

2. **实现健康检查缓存**
   ```python
   def __init__(self, settings: Settings):
       # ... 现有代码 ...
       self._cache_ttl = 5.0  # 5 秒缓存
       self._cached_results = {}
       self._cache_timestamp = 0
   
   async def perform_health_checks(self) -> Dict[str, HealthCheck]:
       if time.time() - self._cache_timestamp < self._cache_ttl:
           return self._cached_results
       # ... 执行检查 ...
       self._cached_results = results
       self._cache_timestamp = time.time()
       return results
   ```

3. **添加健康检查依赖关系**
   ```python
   # 如果数据库不健康，依赖数据库的服务自动标记为 DEGRADED
   service_dependencies = {
       "pose": ["database"],
       "stream": ["database", "pose"],
       "hardware": []
   }
   ```

4. **增强 Redis 检查**
   ```python
   async def _check_redis_health(self) -> HealthCheck:
       # ... 现有代码 ...
       else:
           redis_client = redis.from_url(redis_config)
           # 测试 ping
           await redis_client.ping()
           # 测试读写
           test_key = f"health_check:{uuid.uuid4()}"
           await redis_client.set(test_key, "test", ex=10)
           value = await redis_client.get(test_key)
           await redis_client.delete(test_key)
           if value != b"test":
               raise Exception("Redis read/write test failed")
           # ...
   ```

5. **添加健康检查指标导出**
   ```python
   async def get_health_metrics(self) -> Dict[str, Any]:
       return {
           "check_count": sum(len(s.checks) for s in self._services.values()),
           "error_rate": sum(s.error_count for s in self._services.values()) / max(1, total_checks),
           "avg_check_duration": self._calculate_avg_duration(),
           "services_by_status": self._group_by_status()
       }
   ```

6. **支持自定义健康检查**
   ```python
   def register_custom_check(self, name: str, check_func: Callable[[], HealthCheck]):
       """允许注册自定义健康检查"""
       self._custom_checks[name] = check_func
   ```
