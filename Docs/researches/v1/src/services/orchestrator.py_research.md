# v1/src/services/orchestrator.py 研究文档

## 场景与职责

`ServiceOrchestrator` 是 WiFi-DensePose 系统的核心服务编排器，负责管理所有应用服务的生命周期。作为系统的"大脑"，它协调核心服务（健康检查、指标）和应用服务（硬件、姿态、流）的初始化、启动、停止和监控，确保服务按正确顺序启动和优雅关闭。

**核心职责：**
- 服务生命周期管理（初始化、启动、停止）
- 后台任务调度与监控
- 服务依赖协调
- 优雅关闭与资源清理
- 服务状态查询与指标聚合

## 功能点目的

### 1. 服务分层管理

将服务分为核心层和应用层，确保依赖顺序：

```
核心层服务（先启动）
├── HealthCheckService    # 健康检查
└── MetricsService        # 指标收集

应用层服务（依赖核心层）
├── HardwareService       # 硬件接口
├── PoseService           # 姿态估计
├── StreamService         # 流处理
└── PoseStreamHandler     # 姿态流处理器
```

### 2. 后台任务管理

启动两类后台任务：

| 任务 | 间隔 | 职责 |
|------|------|------|
| 健康检查循环 | `settings.health_check_interval` (默认 30s) | 定期执行健康检查 |
| 指标收集循环 | 60s | 定期收集系统指标 |

### 3. 上下文管理器支持

提供异步上下文管理器，简化服务生命周期管理：

```python
async with orchestrator.service_context():
    # 服务已初始化并启动
    await run_application()
# 退出时自动关闭所有服务
```

### 4. 服务操作接口

提供统一的服务管理接口：

```python
# 重启单个服务
await orchestrator.restart_service("hardware")

# 重置所有服务
await orchestrator.reset_services()

# 获取服务状态
status = await orchestrator.get_service_status()

# 获取服务指标
metrics = await orchestrator.get_service_metrics()
```

## 具体技术实现

### 核心数据结构

```python
class ServiceOrchestrator:
    def __init__(self, settings: Settings):
        self.settings = settings
        self._services: Dict[str, Any] = {}           # 服务注册表
        self._background_tasks: List[asyncio.Task] = []  # 后台任务
        self._initialized = False
        self._started = False
        
        # 核心服务
        self.health_service = HealthCheckService(settings)
        self.metrics_service = MetricsService(settings)
        
        # 应用服务（延迟初始化）
        self.hardware_service = None
        self.pose_service = None
        self.stream_service = None
        self.pose_stream_handler = None
```

### 关键流程

#### 1. 初始化流程

```
initialize()
├── 初始化核心服务
│   ├── health_service.initialize()
│   └── metrics_service.initialize()
├── 初始化应用服务
│   └── _initialize_application_services()
│       ├── hardware_service = get_hardware_service()
│       │   └── hardware_service.initialize()
│       ├── pose_service = get_pose_service()
│       │   └── pose_service.initialize()
│       ├── stream_service = get_stream_service()
│       │   └── stream_service.initialize()
│       └── pose_stream_handler = PoseStreamHandler(...)
├── 注册到服务字典
│   └── _services = {
│       'health': health_service,
│       'metrics': metrics_service,
│       'hardware': hardware_service,
│       'pose': pose_service,
│       'stream': stream_service,
│       'pose_stream_handler': pose_stream_handler,
│       'connection_manager': connection_manager
│   }
└── _initialized = True
```

#### 2. 启动流程

```
start()
├── 检查初始化状态
│   └── 未初始化则调用 initialize()
├── 启动核心服务
│   ├── health_service.start()
│   └── metrics_service.start()
├── 启动应用服务
│   └── _start_application_services()
│       ├── hardware_service.start()
│       ├── pose_service.start()
│       └── stream_service.start()
├── 启动后台任务
│   └── _start_background_tasks()
│       ├── 健康检查任务（如果 interval > 0）
│       │   └── _health_check_loop()
│       ├── 指标收集任务（如果 enabled）
│       │   └── _metrics_collection_loop()
│       └── 启动姿态流（如果 enabled）
│           └── pose_stream_handler.start_streaming()
└── _started = True
```

#### 3. 关闭流程

```
shutdown()
├── 取消所有后台任务
│   ├── task.cancel()
│   └── await asyncio.gather(*tasks, return_exceptions=True)
├── 停止姿态流
│   └── pose_stream_handler.shutdown()
├── 关闭连接管理器
│   └── connection_manager.shutdown()
├── 关闭应用服务（逆序）
│   ├── stream_service.shutdown()
│   ├── pose_service.shutdown()
│   └── hardware_service.shutdown()
├── 关闭核心服务
│   ├── health_service.shutdown()
│   └── metrics_service.shutdown()
└── 重置状态标志
    ├── _started = False
    └── _initialized = False
```

#### 4. 后台任务循环

**健康检查循环：**
```python
async def _health_check_loop(self):
    while True:
        try:
            await self.health_service.perform_health_checks()
            await asyncio.sleep(self.settings.health_check_interval)
        except asyncio.CancelledError:
            break
        except Exception as e:
            logger.error(f"Error in health check loop: {e}")
            await asyncio.sleep(self.settings.health_check_interval)
```

**指标收集循环：**
```python
async def _metrics_collection_loop(self):
    while True:
        try:
            await self.metrics_service.collect_metrics()
            await asyncio.sleep(60)  # 每分钟收集一次
        except asyncio.CancelledError:
            break
        except Exception as e:
            logger.error(f"Error in metrics collection loop: {e}")
            await asyncio.sleep(60)
```

### 服务重启实现

```python
async def restart_service(self, service_name: str):
    service = self._services.get(service_name)
    if not service:
        raise ValueError(f"Service not found: {service_name}")
    
    # 停止服务
    if hasattr(service, 'stop'):
        await service.stop()
    elif hasattr(service, 'shutdown'):
        await service.shutdown()
    
    # 重新初始化
    if hasattr(service, 'initialize'):
        await service.initialize()
    
    # 启动服务
    if hasattr(service, 'start'):
        await service.start()
```

## 关键代码路径与文件引用

### 依赖关系

```
orchestrator.py
├── src.config.settings.Settings
├── src.services.health_check.HealthCheckService
├── src.services.metrics.MetricsService
├── src.api.dependencies
│   ├── get_hardware_service
│   ├── get_pose_service
│   └── get_stream_service
├── src.api.websocket.connection_manager
│   └── connection_manager
└── src.api.websocket.pose_stream.PoseStreamHandler
```

### 被调用方

| 模块 | 用途 |
|------|------|
| `src/main.py` | 应用启动入口 |
| `src/api/routes/system.py` | 系统管理 API |
| `src/api/lifespan.py` | FastAPI 生命周期管理 |

### 关键方法清单

| 方法 | 行号 | 职责 |
|------|------|------|
| `__init__` | 27 | 初始化服务引用和状态标志 |
| `initialize` | 44 | 初始化所有服务 |
| `_initialize_application_services` | 79 | 初始化应用层服务 |
| `start` | 109 | 启动所有服务和后台任务 |
| `_start_application_services` | 139 | 启动应用层服务 |
| `_start_background_tasks` | 160 | 启动后台任务循环 |
| `_health_check_loop` | 183 | 健康检查后台循环 |
| `_metrics_collection_loop` | 198 | 指标收集后台循环 |
| `shutdown` | 213 | 优雅关闭所有服务 |
| `_shutdown_application_services` | 249 | 关闭应用层服务 |
| `restart_service` | 267 | 重启单个服务 |
| `reset_services` | 296 | 重置所有服务状态 |
| `get_service_status` | 320 | 获取所有服务状态 |
| `get_service_metrics` | 335 | 获取所有服务指标 |
| `get_service_info` | 351 | 获取服务信息 |
| `service_context` | 387 | 异步上下文管理器 |

## 依赖与外部交互

### 依赖注入系统交互

```python
from src.api.dependencies import (
    get_hardware_service,
    get_pose_service,
    get_stream_service
)

# 延迟获取服务实例（单例模式）
self.hardware_service = get_hardware_service()
self.pose_service = get_pose_service()
self.stream_service = get_stream_service()
```

### WebSocket 组件交互

```python
from src.api.websocket.connection_manager import connection_manager
from src.api.websocket.pose_stream import PoseStreamHandler

# 创建姿态流处理器
self.pose_stream_handler = PoseStreamHandler(
    connection_manager=connection_manager,
    pose_service=self.pose_service,
    stream_service=self.stream_service
)

# 关闭时清理
await connection_manager.shutdown()
await self.pose_stream_handler.shutdown()
```

### 服务状态查询

```python
async def get_service_status(self) -> Dict[str, Any]:
    status = {}
    for name, service in self._services.items():
        try:
            if hasattr(service, 'get_status'):
                status[name] = await service.get_status()
            else:
                status[name] = {"status": "unknown"}
        except Exception as e:
            status[name] = {"status": "error", "error": str(e)}
    return status
```

## 风险、边界与改进建议

### 潜在风险

1. **启动顺序依赖**
   - 应用服务依赖核心服务，但代码中无显式依赖检查
   - 建议：添加依赖图验证，确保启动顺序正确

2. **后台任务异常处理**
   - 异常仅记录日志，任务继续运行
   - 可能导致无限错误循环
   - 建议：添加指数退避和熔断机制

3. **关闭顺序问题**
   - 服务关闭顺序固定，可能不满足某些场景
   - 建议：支持配置关闭优先级

4. **服务重启状态不一致**
   ```python
   # 重启时可能失败在中间状态
   await service.stop()      # 成功
   await service.initialize() # 失败！
   # 服务处于未初始化状态
   ```
   - 建议：实现事务性重启，失败时回滚

5. **全局连接管理器引用**
   ```python
   from src.api.websocket.connection_manager import connection_manager
   ```
   - 使用全局单例，难以测试和替换
   - 建议：通过依赖注入传入

### 边界条件

| 场景 | 处理逻辑 |
|------|----------|
| 重复初始化 | 记录警告，直接返回 |
| 重复启动 | 记录警告，直接返回 |
| 服务启动失败 | 调用 shutdown() 清理，然后抛出异常 |
| 后台任务取消 | 捕获 CancelledError，优雅退出 |
| 未知服务重启 | 抛出 ValueError |
| 服务无 get_status | 返回 {"status": "unknown"} |

### 性能考虑

1. **串行初始化**
   - 服务按顺序初始化，未利用并发
   - 建议：无依赖的服务并发初始化
   ```python
   await asyncio.gather(
       health_service.initialize(),
       metrics_service.initialize()
   )
   ```

2. **状态查询串行执行**
   ```python
   for name, service in self._services.items():
       status[name] = await service.get_status()  # 串行
   ```
   - 建议：并发查询所有服务状态

3. **后台任务数量**
   - 每个任务一个 asyncio.Task
   - 大量服务时任务数增加
   - 建议：使用任务池统一管理

### 改进建议

1. **依赖图管理**
   ```python
   class ServiceDependencyGraph:
       def __init__(self):
           self.dependencies = {
               'health': [],
               'metrics': [],
               'hardware': ['metrics'],
               'pose': ['hardware', 'metrics'],
               'stream': ['pose', 'metrics'],
           }
       
       def get_startup_order(self) -> List[str]:
           """拓扑排序获取启动顺序"""
           return topological_sort(self.dependencies)
   ```

2. **服务状态机**
   ```python
   class ServiceState(Enum):
       CREATED = auto()
       INITIALIZING = auto()
       INITIALIZED = auto()
       STARTING = auto()
       RUNNING = auto()
       STOPPING = auto()
       STOPPED = auto()
       ERROR = auto()
   
   class ManagedService:
       def __init__(self, service):
           self.service = service
           self.state = ServiceState.CREATED
           self._lock = asyncio.Lock()
       
       async def transition_to(self, new_state: ServiceState):
           async with self._lock:
               # 验证状态转换合法性
               if not self._is_valid_transition(self.state, new_state):
                   raise InvalidStateTransition()
               self.state = new_state
   ```

3. **健康检查熔断器**
   ```python
   class CircuitBreaker:
       def __init__(self, failure_threshold=5, recovery_timeout=60):
           self.failure_count = 0
           self.failure_threshold = failure_threshold
           self.recovery_timeout = recovery_timeout
           self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
       
       async def call(self, func):
           if self.state == "OPEN":
               if time.time() - self.last_failure_time > self.recovery_timeout:
                   self.state = "HALF_OPEN"
               else:
                   raise CircuitOpenError()
           
           try:
               result = await func()
               self._on_success()
               return result
           except Exception as e:
               self._on_failure()
               raise
   ```

4. **优雅关闭超时**
   ```python
   async def shutdown(self, timeout=30.0):
       try:
           await asyncio.wait_for(self._do_shutdown(), timeout=timeout)
       except asyncio.TimeoutError:
           logger.error(f"Shutdown timed out after {timeout}s, forcing exit")
           # 强制清理
           for task in self._background_tasks:
               if not task.done():
                   task.cancel()
   ```

5. **服务注册表**
   ```python
   class ServiceRegistry:
       def __init__(self):
           self._services: Dict[str, Any] = {}
           self._metadata: Dict[str, ServiceMetadata] = {}
       
       def register(self, name: str, service: Any, metadata: ServiceMetadata):
           self._services[name] = service
           self._metadata[name] = metadata
       
       def discover(self, capability: str) -> List[str]:
           """按能力发现服务"""
           return [
               name for name, meta in self._metadata.items()
               if capability in meta.capabilities
           ]
   ```

6. **启动/关闭钩子**
   ```python
   class ServiceOrchestrator:
       def __init__(self):
           self._startup_hooks: List[Callable] = []
           self._shutdown_hooks: List[Callable] = []
       
       def on_startup(self, func: Callable):
           self._startup_hooks.append(func)
       
       def on_shutdown(self, func: Callable):
           self._shutdown_hooks.append(func)
       
       async def start(self):
           # ... 现有启动逻辑
           for hook in self._startup_hooks:
               await hook()
   ```

---

**文档生成时间**: 2026-04-05  
**对应代码版本**: v1/src/services/orchestrator.py (395 lines)
