# v1/src/services/health_check.py 研究文档

## 场景与职责

`HealthCheckService` 是 WiFi-DensePose 系统的健康检查服务，负责监控整个应用的健康状态。该服务实现了分层健康检查机制，对 API、数据库、Redis、硬件、姿态估计和流服务等关键组件进行定期检测，为运维人员提供系统运行状态的全面视图。

**核心职责：**
- 多维度健康检查（API、数据库、Redis、硬件、姿态、流服务）
- 健康状态聚合与整体评估
- 历史检查记录维护
- 错误追踪与统计

## 功能点目的

### 1. 分层健康检查

支持 6 个维度的独立健康检查：

| 检查项 | 检查内容 | 状态影响 |
|--------|----------|----------|
| API | 服务运行时间 | HEALTHY/UNHEALTHY |
| Database | 连接状态、连接池 | HEALTHY/UNHEALTHY |
| Redis | 连接可用性 | HEALTHY/UNHEALTHY/UNKNOWN |
| Hardware | 硬件服务状态 | HEALTHY/DEGRADED/UNHEALTHY |
| Pose | 姿态服务状态 | HEALTHY/DEGRADED/UNHEALTHY |
| Stream | 流服务状态 | HEALTHY/DEGRADED/UNHEALTHY |

### 2. 健康状态分级

```python
class HealthStatus(Enum):
    HEALTHY = "healthy"       # 完全健康
    DEGRADED = "degraded"     # 降级运行（部分功能受限）
    UNHEALTHY = "unhealthy"   # 不健康（服务不可用）
    UNKNOWN = "unknown"       # 状态未知（未初始化）
```

### 3. 并发检查执行

使用 `asyncio.gather` 并发执行所有健康检查，提高效率：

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

### 4. 历史记录追踪

每个服务维护最近 10 次检查记录，支持故障排查：

```python
@dataclass
class ServiceHealth:
    checks: List[HealthCheck] = field(default_factory=list)  # 最近10次
    error_count: int = 0
    last_error: Optional[str] = None
```

## 具体技术实现

### 核心数据结构

```python
@dataclass
class HealthCheck:
    """单次健康检查结果"""
    name: str                    # 检查项名称
    status: HealthStatus         # 健康状态
    message: str                 # 状态描述
    timestamp: datetime          # 检查时间
    duration_ms: float           # 检查耗时
    details: Dict[str, Any]      # 详细信息

@dataclass
class ServiceHealth:
    """服务健康追踪"""
    name: str
    status: HealthStatus
    last_check: Optional[datetime] = None
    checks: List[HealthCheck] = field(default_factory=list)
    uptime: float = 0.0
    error_count: int = 0
    last_error: Optional[str] = None
```

### 关键流程

#### 1. 初始化流程

```
initialize()
├── 创建 ServiceHealth 实例（6个服务）
│   ├── api: ServiceHealth("api", UNKNOWN)
│   ├── database: ServiceHealth("database", UNKNOWN)
│   ├── redis: ServiceHealth("redis", UNKNOWN)
│   ├── hardware: ServiceHealth("hardware", UNKNOWN)
│   ├── pose: ServiceHealth("pose", UNKNOWN)
│   └── stream: ServiceHealth("stream", UNKNOWN)
└── _initialized = True
```

#### 2. 健康检查执行流程

```
perform_health_checks()
├── 并发执行 6 个检查
│   ├── _check_api_health()
│   │   └── 计算 uptime，返回 HEALTHY
│   ├── _check_database_health()
│   │   ├── get_database_manager()
│   │   ├── db_manager.is_connected()
│   │   └── db_manager.test_connection()
│   ├── _check_redis_health()
│   │   ├── settings.get_redis_url()
│   │   ├── redis.from_url()
│   │   └── redis_client.ping()
│   ├── _check_hardware_health()
│   │   ├── get_hardware_service()
│   │   └── hardware_service.get_status()
│   ├── _check_pose_health()
│   │   ├── get_pose_service()
│   │   └── pose_service.get_status()
│   └── _check_stream_health()
│       ├── get_stream_service()
│       └── stream_service.get_status()
├── 处理检查结果（异常转换为 UNHEALTHY）
└── _update_service_health()  # 更新每个服务的状态
```

#### 3. 整体健康评估流程

```
get_overall_health()
├── 收集所有服务状态
├── 状态优先级判断：
│   ├── 全部 HEALTHY → overall = HEALTHY
│   ├── 任一 UNHEALTHY → overall = UNHEALTHY
│   ├── 任一 DEGRADED → overall = DEGRADED
│   └── 其他 → overall = UNKNOWN
└── 返回聚合结果
```

### 各检查项实现细节

#### API 健康检查

```python
async def _check_api_health(self) -> HealthCheck:
    start_time = time.time()
    uptime = time.time() - self._start_time
    
    return HealthCheck(
        name="api",
        status=HealthStatus.HEALTHY,
        message="API is running normally",
        duration_ms=(time.time() - start_time) * 1000,
        details={
            "uptime_seconds": uptime,
            "uptime_formatted": str(timedelta(seconds=int(uptime)))
        }
    )
```

#### 数据库健康检查

```python
async def _check_database_health(self) -> HealthCheck:
    from src.database.connection import get_database_manager
    
    db_manager = get_database_manager()
    
    if not db_manager.is_connected():
        return HealthCheck(..., status=UNHEALTHY, ...)
    
    await db_manager.test_connection()  # 实际测试连接
    
    return HealthCheck(
        status=HEALTHY,
        details={
            "connected": True,
            "pool_size": db_manager.get_pool_size(),
            "active_connections": db_manager.get_active_connections()
        }
    )
```

#### Redis 健康检查

```python
async def _check_redis_health(self) -> HealthCheck:
    redis_config = self.settings.get_redis_url()
    
    if not redis_config:
        return HealthCheck(..., status=UNKNOWN, message="Redis not configured")
    
    import redis.asyncio as redis
    redis_client = redis.from_url(redis_config)
    await redis_client.ping()
    await redis_client.close()
    
    return HealthCheck(..., status=HEALTHY, ...)
```

#### 服务健康检查（硬件/姿态/流）

```python
async def _check_hardware_health(self) -> HealthCheck:
    from src.api.dependencies import get_hardware_service
    
    hardware_service = get_hardware_service()
    status_info = await hardware_service.get_status()
    
    if status_info.get("status") == "healthy":
        status = HealthStatus.HEALTHY
    else:
        status = HealthStatus.DEGRADED
    
    return HealthCheck(..., status=status, details=status_info)
```

## 关键代码路径与文件引用

### 依赖关系

```
health_check.py
├── src.config.settings.Settings              # 配置管理
├── src.database.connection.get_database_manager  # 数据库管理
├── src.api.dependencies                      # 服务依赖
│   ├── get_hardware_service
│   ├── get_pose_service
│   └── get_stream_service
└── redis.asyncio                             # Redis 客户端
```

### 被调用方

| 模块 | 用途 |
|------|------|
| `src/services/orchestrator.py` | 编排器定期触发健康检查 |
| `src/api/routes/health.py` | 健康检查 API 端点 |
| `src/api/routes/system.py` | 系统状态查询 |

### 关键方法清单

| 方法 | 行号 | 职责 |
|------|------|------|
| `__init__` | 52 | 初始化服务追踪字典 |
| `initialize` | 59 | 初始化 6 个服务的健康追踪 |
| `perform_health_checks` | 92 | 执行所有健康检查 |
| `_check_api_health` | 132 | API 健康检查 |
| `_check_database_health` | 162 | 数据库健康检查 |
| `_check_redis_health` | 203 | Redis 健康检查 |
| `_check_hardware_health` | 241 | 硬件服务健康检查 |
| `_check_pose_health` | 282 | 姿态服务健康检查 |
| `_check_stream_health` | 323 | 流服务健康检查 |
| `_update_service_health` | 364 | 更新服务健康状态 |
| `get_overall_health` | 384 | 获取整体健康状态 |
| `get_service_health` | 432 | 获取单个服务健康详情 |

## 依赖与外部交互

### 延迟导入机制

为避免循环导入，服务检查使用延迟导入：

```python
async def _check_database_health(self):
    # 延迟导入避免循环依赖
    from src.database.connection import get_database_manager
    ...

async def _check_hardware_health(self):
    from src.api.dependencies import get_hardware_service
    ...
```

### 数据库连接测试

```python
# 测试连接实际可用性
await db_manager.test_connection()

# 获取连接池统计
pool_size = db_manager.get_pool_size()
active_connections = db_manager.get_active_connections()
```

### Redis 连接测试

```python
# 创建临时客户端测试
redis_client = redis.from_url(redis_config)
await redis_client.ping()
await redis_client.close()  # 测试后关闭
```

## 风险、边界与改进建议

### 潜在风险

1. **检查超时风险**
   - 数据库连接测试可能阻塞较长时间
   - 建议：为每个检查添加超时控制
   ```python
   await asyncio.wait_for(db_manager.test_connection(), timeout=5.0)
   ```

2. **级联失败风险**
   - 依赖服务（如数据库）故障可能导致多个检查失败
   - 建议：添加依赖关系图，区分根因和受影响服务

3. **资源泄漏风险**
   - Redis 检查创建临时客户端但未使用连接池
   - 建议：复用现有连接或确保资源释放

4. **检查频率过高**
   - 默认 30 秒间隔可能对数据库造成压力
   - 建议：不同服务使用不同检查间隔

### 边界条件

| 场景 | 处理逻辑 |
|------|----------|
| 服务未初始化 | 返回 UNKNOWN 状态 |
| 检查异常 | 转换为 UNHEALTHY 状态 |
| Redis 未配置 | 返回 UNKNOWN（非失败） |
| 历史记录超过 10 条 | 移除最旧记录 |
| 服务未找到 | 返回 None |

### 性能考虑

1. **并发检查开销**
   - 6 个并发检查同时执行
   - 最慢的检查决定整体响应时间
   - 建议：添加检查超时和降级机制

2. **数据库连接开销**
   ```python
   # 每次检查都获取新的 session
   async with db_manager.get_async_session() as session:
       await session.execute(text("SELECT 1"))
   ```
   - 建议：使用轻量级 ping 代替完整查询

### 改进建议

1. **超时控制**
   ```python
   async def _check_with_timeout(self, check_func, timeout=5.0):
       try:
           return await asyncio.wait_for(check_func(), timeout=timeout)
       except asyncio.TimeoutError:
           return HealthCheck(
               status=HealthStatus.UNHEALTHY,
               message=f"Health check timed out after {timeout}s"
           )
   ```

2. **依赖关系建模**
   ```python
   DEPENDENCY_GRAPH = {
       "api": [],
       "pose": ["hardware"],
       "stream": ["pose"],
       "database": [],
       "redis": []
   }
   ```

3. **检查缓存**
   ```python
   @dataclass
   class CachedHealthCheck:
       check: HealthCheck
       cached_at: datetime
       ttl: timedelta
       
       def is_valid(self) -> bool:
           return datetime.utcnow() - self.cached_at < self.ttl
   ```

4. **健康检查钩子**
   ```python
   class HealthCheckHooks:
       async def on_status_change(self, service: str, old: HealthStatus, new: HealthStatus):
           """状态变更时触发告警"""
           if new == HealthStatus.UNHEALTHY:
               await self.alert_manager.send_alert(f"{service} is unhealthy")
   ```

5. **深度健康检查**
   ```python
   async def _deep_check_database(self):
       """执行更全面的数据库检查"""
       checks = [
           ("connection", self._check_connection),
           ("write", self._check_write),
           ("read", self._check_read),
           ("performance", self._check_query_performance),
       ]
       results = await asyncio.gather(*[c[1]() for c in checks])
       return {name: result for (name, _), result in zip(checks, results)}
   ```

---

**文档生成时间**: 2026-04-05  
**对应代码版本**: v1/src/services/health_check.py (465 lines)
