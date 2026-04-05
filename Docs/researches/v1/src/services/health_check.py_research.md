# v1/src/services/health_check.py 研究文档

## 场景与职责

`HealthCheckService` 是 WiFi-DensePose 系统的健康监控服务，负责定期检查系统各组件的健康状态，汇总并报告整体系统健康状况。它是系统可观测性的核心组件，为运维监控、负载均衡和故障排查提供关键数据。

**核心职责：**
1. **组件健康检查** - 检查 API、数据库、Redis、硬件、姿态、流服务等组件
2. **健康状态聚合** - 汇总各组件状态，计算整体健康度
3. **历史记录维护** - 保留最近 10 次检查结果用于趋势分析
4. **错误跟踪** - 记录错误次数和最后错误信息

## 功能点目的

### 1. 多维度健康检查

服务监控 6 个关键组件：

| 组件 | 检查内容 | 关键指标 |
|------|----------|----------|
| API | 服务运行状态、运行时间 | uptime_seconds |
| Database | 连接状态、连接池状态 | pool_size, active_connections |
| Redis | 连接可用性、响应时间 | connected, response_time |
| Hardware | 硬件服务状态、路由器连接 | connected_routers, status |
| Pose | 姿态服务状态、处理统计 | status, total_processed |
| Stream | 流服务状态、连接数 | status, active_connections |

### 2. 健康状态分级

```python
class HealthStatus(Enum):
    HEALTHY = "healthy"      # 完全健康
    DEGRADED = "degraded"    # 性能下降但可用
    UNHEALTHY = "unhealthy"  # 不可用
    UNKNOWN = "unknown"      # 状态未知
```

### 3. 并发检查机制

使用 `asyncio.gather` 并发执行所有健康检查，减少总体检查时间：

```python
check_results = await asyncio.gather(*checks, return_exceptions=True)
```

## 具体技术实现

### 核心数据结构

```python
@dataclass
class HealthCheck:
    """单次健康检查结果"""
    name: str
    status: HealthStatus
    message: str
    timestamp: datetime = field(default_factory=datetime.utcnow)
    duration_ms: float = 0.0
    details: Dict[str, Any] = field(default_factory=dict)

@dataclass
class ServiceHealth:
    """服务健康跟踪（保留历史）"""
    name: str
    status: HealthStatus
    last_check: Optional[datetime] = None
    checks: List[HealthCheck] = field(default_factory=list)  # 最近10次
    uptime: float = 0.0
    error_count: int = 0
    last_error: Optional[str] = None
```

### 健康检查流程

```
perform_health_checks()
├── 创建检查任务列表
│   ├── _check_api_health()
│   ├── _check_database_health()
│   ├── _check_redis_health()
│   ├── _check_hardware_health()
│   ├── _check_pose_health()
│   └── _check_stream_health()
├── asyncio.gather(*checks, return_exceptions=True)
├── 处理检查结果
│   ├── 异常情况 → UNHEALTHY
│   └── 正常结果 → 保留
├── _update_service_health()  # 更新服务健康状态
│   ├── 更新状态
│   ├── 添加到历史（保留10次）
│   └── 错误计数
└── 返回检查结果字典
```

### 整体健康度计算逻辑

```python
async def get_overall_health(self) -> Dict[str, Any]:
    statuses = [service.status for service in self._services.values()]
    
    if all(status == HealthStatus.HEALTHY for status in statuses):
        overall_status = HealthStatus.HEALTHY
    elif any(status == HealthStatus.UNHEALTHY for status in statuses):
        overall_status = HealthStatus.UNHEALTHY
    elif any(status == HealthStatus.DEGRADED for status in statuses):
        overall_status = HealthStatus.DEGRADED
    else:
        overall_status = HealthStatus.UNKNOWN
```

### 各组件检查详情

#### API 健康检查
- 计算运行时间
- 格式化运行时间显示
- 无外部依赖，总是健康（只要服务在运行）

#### 数据库健康检查
```python
async def _check_database_health(self):
    from src.database.connection import get_database_manager
    db_manager = get_database_manager()
    
    if not db_manager.is_connected():
        return UNHEALTHY
    
    await db_manager.test_connection()  # 实际测试连接
    return HEALTHY with pool stats
```

#### Redis 健康检查
```python
async def _check_redis_health(self):
    redis_config = self.settings.get_redis_url()
    if not redis_config:
        return UNKNOWN  # 未配置
    
    redis_client = redis.from_url(redis_config)
    await redis_client.ping()  # 测试连接
    await redis_client.close()
    return HEALTHY
```

#### 服务健康检查（Hardware/Pose/Stream）
- 通过依赖注入获取服务实例
- 调用服务的 `get_status()` 方法
- 根据返回的 status 字段判断健康度

## 关键代码路径与文件引用

### 依赖导入

```python
from src.config.settings import Settings
from src.database.connection import get_database_manager  # 延迟导入
from src.api.dependencies import (
    get_hardware_service,  # 延迟导入
    get_pose_service,      # 延迟导入
    get_stream_service     # 延迟导入
)
import redis.asyncio as redis  # 延迟导入
```

### 被调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| `ServiceOrchestrator` | 直接实例化 | 服务编排，启动后台检查循环 |
| `api/routes/health.py` | 依赖注入 | 健康检查端点 |
| `api/routes/system.py` | 依赖注入 | 系统状态端点 |

### 调用下游

| 被调用模块 | 用途 |
|------------|------|
| `DatabaseManager` | 测试数据库连接 |
| `HardwareService.get_status()` | 获取硬件服务状态 |
| `PoseService.get_status()` | 获取姿态服务状态 |
| `StreamService.get_status()` | 获取流服务状态 |
| `redis.asyncio` | 测试 Redis 连接 |

## 依赖与外部交互

### 核心依赖

1. **Settings** (`src/config/settings.py`)
   - Redis 连接 URL
   - 健康检查间隔配置

2. **DatabaseManager** (`src/database/connection.py`)
   - 连接状态查询
   - 连接池统计
   - 连接测试

3. **各服务实例**
   - `HardwareService`
   - `PoseService`
   - `StreamService`

### 外部交互

```
┌──────────────────┐
│ HealthCheckService │
└────────┬─────────┘
         │
    ┌────┴────┬────────┬────────┐
    ▼         ▼        ▼        ▼
┌───────┐ ┌──────┐ ┌──────┐ ┌────────┐
│Database│ │Redis │ │Hardware│ │  Pose  │
└───────┘ └──────┘ └──────┘ └────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **循环导入风险**
   - 问题：通过延迟导入避免循环导入，但代码结构复杂
   - 代码示例：
     ```python
     async def _check_database_health(self):
         from src.database.connection import get_database_manager  # 延迟导入
     ```
   - 风险：延迟导入掩盖了架构设计问题

2. **检查超时风险**
   - 问题：没有设置检查超时，如果某个组件卡死，整个健康检查会阻塞
   - 建议：
     ```python
     async with asyncio.timeout(5):  # 5秒超时
         await db_manager.test_connection()
     ```

3. **级联故障风险**
   - 问题：健康检查本身可能加重系统负担
   - 场景：数据库压力大时，健康检查查询可能进一步增加负载

4. **历史记录内存占用**
   - 问题：每个服务保留 10 次检查记录，信息可能累积
   - 当前：仅保留引用，数据量可控

### 边界情况

1. **服务未初始化**
   - 处理：`if not self._running: return {}`
   - 返回空字典表示未运行

2. **Redis 未配置**
   - 处理：返回 `UNKNOWN` 状态
   - 不视为错误，因为 Redis 是可选组件

3. **检查异常**
   - 处理：`return_exceptions=True` 捕获异常
   - 异常转换为 `UNHEALTHY` 状态

4. **服务实例获取失败**
   - 处理：try-except 捕获，返回 `UNHEALTHY`

### 改进建议

1. **检查超时控制**
   ```python
   async def _check_with_timeout(self, check_func, timeout=5):
       try:
           async with asyncio.timeout(timeout):
               return await check_func()
       except asyncio.TimeoutError:
           return HealthCheck(
               name=check_func.__name__,
               status=HealthStatus.UNHEALTHY,
               message="Health check timed out",
               duration_ms=timeout * 1000
           )
   ```

2. **检查频率自适应**
   ```python
   # 健康时降低检查频率，不健康时提高频率
   if all_healthy:
       interval = self.settings.health_check_interval
   else:
       interval = self.settings.health_check_interval // 2
   ```

3. **健康检查缓存**
   ```python
   # 避免频繁检查对系统造成压力
   @cached(ttl=5)  # 5秒内返回缓存结果
   async def perform_health_checks(self):
       ...
   ```

4. **详细诊断信息**
   ```python
   # 增加更多诊断指标
   details = {
       "pool_size": db_manager.get_pool_size(),
       "active_connections": db_manager.get_active_connections(),
       "queue_depth": db_manager.get_queue_depth(),  # 新增
       "slow_query_count": db_manager.get_slow_queries(),  # 新增
   }
   ```

5. **健康检查钩子**
   ```python
   # 允许其他组件注册自定义健康检查
   def register_health_check(self, name: str, check_func: Callable):
       self._custom_checks[name] = check_func
   ```

6. **健康趋势分析**
   ```python
   # 分析健康状态趋势，预测潜在问题
   def analyze_health_trend(self, service_name: str) -> Trend:
       checks = self._services[service_name].checks
       # 分析最近10次检查的趋势
       return Trend.IMPROVING | Trend.DEGRADING | Trend.STABLE
   ```
