# v1/src/services/health_check.py 研究文档

## 场景与职责

`HealthCheckService` 是 WiFi-DensePose 系统的健康监控中心，负责定期检查系统各组件的运行状态，聚合健康信息，并提供统一的健康状态查询接口。该服务是系统可观测性的核心组件，为运维监控、负载均衡、故障恢复提供决策依据。

### 核心职责
1. **多维度健康检查**: 对 API、Database、Redis、Hardware、Pose、Stream 六大组件执行独立检查
2. **状态聚合**: 根据各组件状态计算整体系统健康状态（Healthy/Degraded/Unhealthy）
3. **历史追踪**: 维护最近 10 次检查记录，支持趋势分析
4. **性能监控**: 记录每次检查的耗时，检测性能退化

## 功能点目的

### 1. 健康状态枚举（`HealthStatus`，行 18-24）
```python
class HealthStatus(Enum):
    HEALTHY = "healthy"      # 完全健康
    DEGRADED = "degraded"    # 降级运行（部分功能受限）
    UNHEALTHY = "unhealthy"  # 不健康（服务不可用）
    UNKNOWN = "unknown"      # 状态未知（未初始化或检查失败）
```

### 2. 健康检查结果（`HealthCheck`，行 27-35）
- **目的**: 标准化单次健康检查的结果格式
- **字段**: 检查名称、状态、消息、时间戳、耗时、详情
- **用途**: 支持详细的诊断信息和性能追踪

### 3. 服务健康状态（`ServiceHealth`，行 38-47）
- **目的**: 追踪单个服务的长期健康趋势
- **字段**: 服务名、当前状态、最后检查时间、检查历史、运行时长、错误计数
- **用途**: 识别间歇性故障和慢性问题

### 4. 并发健康检查（`perform_health_checks()`，行 92-130）
- **目的**: 高效执行所有组件检查
- **实现**: 使用 `asyncio.gather()` 并行执行 6 个检查任务
- **容错**: 单个检查失败不影响其他检查，异常被捕获并转为 UNHEALTHY 状态

## 具体技术实现

### 关键数据结构

```python
# 行 67-74: 服务健康追踪初始化
self._services = {
    "api": ServiceHealth("api", HealthStatus.UNKNOWN),
    "database": ServiceHealth("database", HealthStatus.UNKNOWN),
    "redis": ServiceHealth("redis", HealthStatus.UNKNOWN),
    "hardware": ServiceHealth("hardware", HealthStatus.UNKNOWN),
    "pose": ServiceHealth("pose", HealthStatus.UNKNOWN),
    "stream": ServiceHealth("stream", HealthStatus.UNKNOWN),
}
```

### 核心流程

#### 1. 健康检查执行流程（`perform_health_checks()`）
```python
# 行 100-111: 定义检查任务列表
checks = [
    self._check_api_health(),
    self._check_database_health(),
    self._check_redis_health(),
    self._check_hardware_health(),
    self._check_pose_health(),
    self._check_stream_health(),
]

# 并行执行
check_results = await asyncio.gather(*checks, return_exceptions=True)
```

#### 2. 数据库健康检查（`_check_database_health()`，行 162-201）
```python
# 延迟导入避免循环依赖
from src.database.connection import get_database_manager

db_manager = get_database_manager()

if not db_manager.is_connected():
    status = HealthStatus.UNHEALTHY
else:
    # 执行测试查询
    await db_manager.test_connection()
    status = HealthStatus.HEALTHY
    details = {
        "pool_size": db_manager.get_pool_size(),
        "active_connections": db_manager.get_active_connections()
    }
```

#### 3. Redis 健康检查（`_check_redis_health()`，行 203-239）
```python
redis_config = self.settings.get_redis_url()

if not redis_config:
    status = HealthStatus.UNKNOWN  # 未配置不算故障
    message = "Redis is not configured"
else:
    import redis.asyncio as redis
    redis_client = redis.from_url(redis_config)
    await redis_client.ping()
    await redis_client.close()
    status = HealthStatus.HEALTHY
```

#### 4. 硬件服务检查（`_check_hardware_health()`，行 241-280）
```python
# 延迟导入避免循环依赖
from src.api.dependencies import get_hardware_service

hardware_service = get_hardware_service()
status_info = await hardware_service.get_status()

if status_info.get("status") == "healthy":
    status = HealthStatus.HEALTHY
else:
    status = HealthStatus.DEGRADED
```

#### 5. 整体状态计算（`get_overall_health()`，行 384-430）
```python
# 优先级: UNHEALTHY > DEGRADED > UNKNOWN > HEALTHY
if all(status == HealthStatus.HEALTHY for status in statuses):
    overall_status = HealthStatus.HEALTHY
elif any(status == HealthStatus.UNHEALTHY for status in statuses):
    overall_status = HealthStatus.UNHEALTHY
elif any(status == HealthStatus.DEGRADED for status in statuses):
    overall_status = HealthStatus.DEGRADED
else:
    overall_status = HealthStatus.UNKNOWN
```

### 服务健康更新（`_update_service_health()`，行 364-382）
```python
def _update_service_health(self, service_name: str, health_check: HealthCheck):
    service_health = self._services[service_name]
    service_health.status = health_check.status
    service_health.last_check = health_check.timestamp
    service_health.uptime = time.time() - self._start_time
    
    # 保留最近 10 次检查记录
    service_health.checks.append(health_check)
    if len(service_health.checks) > 10:
        service_health.checks.pop(0)
    
    # 错误追踪
    if health_check.status == HealthStatus.UNHEALTHY:
        service_health.error_count += 1
        service_health.last_error = health_check.message
```

## 关键代码路径与文件引用

### 内部依赖
```
health_check.py
├── src.config.settings.Settings
├── src.database.connection.get_database_manager (延迟导入)
└── src.api.dependencies.get_hardware_service (延迟导入)
    get_pose_service (延迟导入)
    get_stream_service (延迟导入)
```

### 被调用路径
```
src/services/orchestrator.py
├── _health_check_loop()  # 后台定期执行
└── health_service 属性访问

src/api/routes/health.py (推测)
└── GET /health 端点调用
```

### 检查方法对照表

| 方法名 | 行号 | 检查目标 | 关键指标 |
|-------|------|---------|---------|
| `_check_api_health()` | 132 | API 服务 | 运行时长 |
| `_check_database_health()` | 162 | PostgreSQL/SQLite | 连接状态、连接池大小 |
| `_check_redis_health()` | 203 | Redis | Ping 响应 |
| `_check_hardware_health()` | 241 | HardwareService | 服务状态、路由器连接 |
| `_check_pose_health()` | 282 | PoseService | 服务状态、模型加载 |
| `_check_stream_health()` | 323 | StreamService | 服务状态、连接数 |

## 依赖与外部交互

### 延迟导入策略
为避免循环导入，所有服务依赖均采用函数内延迟导入：

```python
# 行 168: 数据库检查
from src.database.connection import get_database_manager

# 行 247: 硬件服务检查
from src.api.dependencies import get_hardware_service

# 行 288: 姿态服务检查
from src.api.dependencies import get_pose_service

# 行 329: 流服务检查
from src.api.dependencies import get_stream_service
```

### 配置依赖

| 配置项 | 来源 | 用途 |
|-------|------|------|
| `get_redis_url()` | `Settings` | Redis 连接配置 |
| `health_check_interval` | `Settings` | 检查间隔（由 Orchestrator 使用）|

### 异常处理

```python
# 行 117-126: 检查结果异常处理
if isinstance(result, Exception):
    health_check = HealthCheck(
        name=check_name,
        status=HealthStatus.UNHEALTHY,
        message=f"Health check failed: {result}"
    )
else:
    health_check = result
```

## 风险、边界与改进建议

### 当前风险

#### 1. **检查耗时累积**
- **风险**: 6 个检查并行执行，但总耗时取决于最慢的检查
- **当前**: 无超时控制，若某服务挂起，整体检查挂起
- **建议**: 为每个检查添加超时控制
  ```python
  await asyncio.wait_for(self._check_database_health(), timeout=5.0)
  ```

#### 2. **级联误判**
- **风险**: 若 `get_hardware_service()` 抛出异常，硬件状态为 UNHEALTHY，但可能是依赖注入问题而非硬件故障
- **缓解**: 异常捕获已存在，但需人工分析日志区分

#### 3. **Redis 配置模糊**
- **风险**: Redis 未配置时返回 UNKNOWN，但 UNKNOWN 在整体状态计算中视为非健康
- **当前行为**: 未配置 Redis 会导致整体状态降级
- **建议**: 添加 `redis_required` 配置判断

#### 4. **历史记录内存占用**
- **风险**: 每个服务保留 10 条检查记录，6 个服务共 60 条
- **计算**: 每条记录约 500 字节，总计约 30KB，可忽略

### 边界条件

| 边界条件 | 处理方式 |
|---------|---------|
| 服务未初始化 | 返回 UNKNOWN 状态 |
| 检查执行异常 | 捕获并转为 UNHEALTHY |
| Redis 未配置 | 返回 UNKNOWN（非错误）|
| 数据库连接池满 | 通过 test_connection 检测 |
| 检查耗时极长 | 无超时，可能阻塞 |

### 改进建议

#### 1. **检查超时控制**
```python
async def _check_with_timeout(self, check_func, timeout=5.0):
    try:
        return await asyncio.wait_for(check_func(), timeout=timeout)
    except asyncio.TimeoutError:
        return HealthCheck(
            name=check_func.__name__,
            status=HealthStatus.UNHEALTHY,
            message=f"Health check timed out after {timeout}s"
        )
```

#### 2. **健康检查依赖图**
```python
# 定义检查依赖关系，避免重复检查
# 例如: pose 依赖 hardware，若 hardware 不健康，pose 直接标记为 DEGRADED
self._check_dependencies = {
    "pose": ["hardware"],
    "stream": ["pose"]
}
```

#### 3. **检查频率差异化**
```python
# 不同组件采用不同检查频率
self._check_intervals = {
    "api": 30,      # API 每 30 秒
    "database": 30, # 数据库每 30 秒
    "hardware": 10, # 硬件每 10 秒（更频繁）
}
```

#### 4. **健康趋势分析**
```python
# 基于历史记录检测慢性故障
def _analyze_health_trend(self, service_name: str) -> str:
    checks = self._services[service_name].checks
    recent_statuses = [c.status for c in checks[-5:]]
    
    if recent_statuses.count(HealthStatus.UNHEALTHY) >= 3:
        return "flapping"  # 状态抖动
    elif all(s == HealthStatus.DEGRADED for s in recent_statuses):
        return "degraded_stable"  # 稳定降级
    return "stable"
```

#### 5. **外部健康端点检查**
```python
# 支持检查外部依赖（如第三方 API）
async def _check_external_dependency(self, name: str, url: str):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return response.status == 200
```

### 文件元数据
- **文件大小**: 16,422 bytes
- **行数**: 465 行
- **类数量**: 3（HealthStatus, HealthCheck, ServiceHealth, HealthCheckService）
- **方法数量**: 18 个
- **复杂度**: 中等（状态管理、并发控制、异常处理）
- **维护优先级**: 高（运维关键组件）
