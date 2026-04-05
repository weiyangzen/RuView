# v1/src/services/orchestrator.py 研究文档

## 场景与职责

`ServiceOrchestrator` 是 WiFi-DensePose 系统的核心服务编排器，负责管理所有应用服务的生命周期。作为系统的"指挥者"，它协调核心服务（健康检查、指标）和应用服务（硬件、姿态、流）的初始化、启动、运行和关闭。

**核心职责：**
- 服务生命周期管理：初始化、启动、停止、重启所有服务
- 依赖管理：确保服务按正确顺序初始化和关闭
- 后台任务调度：启动健康检查和指标收集的后台循环
- 服务状态聚合：提供统一的服务状态查询接口
- 优雅关闭：确保所有资源正确释放

**适用场景：**
- 应用启动：按正确顺序初始化和启动所有服务
- 应用关闭：优雅地停止所有服务和后台任务
- 服务监控：获取所有服务的运行状态和指标
- 故障恢复：重启故障服务

## 功能点目的

| 功能点 | 目的 | 实现细节 |
|--------|------|----------|
| 服务注册表 | 统一管理所有服务实例 | `_services: Dict[str, Any]` |
| 后台任务管理 | 跟踪和管理异步任务 | `_background_tasks: List[asyncio.Task]` |
| 生命周期钩子 | 支持上下文管理器模式 | `service_context()` 异步上下文管理器 |
| 服务重启 | 支持单个服务重启 | `restart_service()` 方法 |
| 状态聚合 | 统一查询所有服务状态 | `get_service_status()`, `get_service_metrics()` |
| 优雅关闭 | 确保资源正确释放 | `shutdown()` 方法 |

## 具体技术实现

### 关键数据结构

```python
# 行 27-42: 服务编排器状态
class ServiceOrchestrator:
    def __init__(self, settings: Settings):
        self.settings = settings
        self._services: Dict[str, Any] = {}           # 服务注册表
        self._background_tasks: List[asyncio.Task] = []  # 后台任务列表
        self._initialized = False                      # 初始化状态
        self._started = False                          # 启动状态
        
        # 核心服务（直接初始化）
        self.health_service = HealthCheckService(settings)
        self.metrics_service = MetricsService(settings)
        
        # 应用服务（延迟初始化）
        self.hardware_service = None
        self.pose_service = None
        self.stream_service = None
        self.pose_stream_handler = None
```

### 服务初始化顺序

```
initialize()
├── 核心服务初始化
│   ├── health_service.initialize()
│   └── metrics_service.initialize()
├── 应用服务初始化 (_initialize_application_services)
│   ├── hardware_service = get_hardware_service()
│   │   └── hardware_service.initialize()
│   ├── pose_service = get_pose_service()
│   │   └── pose_service.initialize()
│   ├── stream_service = get_stream_service()
│   │   └── stream_service.initialize()
│   └── pose_stream_handler = PoseStreamHandler(...)
├── 注册到服务表
│   └── _services = {...}
└── _initialized = True
```

### 服务启动顺序

```
start()
├── 核心服务启动
│   ├── health_service.start()
│   └── metrics_service.start()
├── 应用服务启动 (_start_application_services)
│   ├── hardware_service.start()
│   ├── pose_service.start()
│   └── stream_service.start()
├── 后台任务启动 (_start_background_tasks)
│   ├── 健康检查循环任务
│   ├── 指标收集循环任务
│   └── 姿态流处理（如果启用）
└── _started = True
```

### 服务关闭顺序

```
shutdown()
├── 取消后台任务
│   └── asyncio.gather(*_background_tasks, return_exceptions=True)
├── 停止姿态流
│   └── pose_stream_handler.shutdown()
├── 关闭连接管理器
│   └── connection_manager.shutdown()
├── 应用服务关闭（反向顺序）
│   ├── stream_service.shutdown()
│   ├── pose_service.shutdown()
│   └── hardware_service.shutdown()
├── 核心服务关闭
│   ├── health_service.shutdown()
│   └── metrics_service.shutdown()
├── _started = False
└── _initialized = False
```

### 关键代码路径

**行 44-77: 初始化方法**
```python
async def initialize(self):
    if self._initialized:
        logger.warning("Services already initialized")
        return
    
    logger.info("Initializing services...")
    try:
        # 初始化核心服务
        await self.health_service.initialize()
        await self.metrics_service.initialize()
        
        # 初始化应用服务
        await self._initialize_application_services()
        
        # 存储服务在注册表中
        self._services = {
            'health': self.health_service,
            'metrics': self.metrics_service,
            'hardware': self.hardware_service,
            'pose': self.pose_service,
            'stream': self.stream_service,
            'pose_stream_handler': self.pose_stream_handler,
            'connection_manager': connection_manager
        }
        
        self._initialized = True
        logger.info("All services initialized successfully")
    except Exception as e:
        logger.error(f"Failed to initialize services: {e}")
        await self.shutdown()
        raise
```

**行 160-181: 后台任务启动**
```python
async def _start_background_tasks(self):
    try:
        # 健康检查监控
        if self.settings.health_check_interval > 0:
            task = asyncio.create_task(self._health_check_loop())
            self._background_tasks.append(task)
        
        # 指标收集
        if self.settings.metrics_enabled:
            task = asyncio.create_task(self._metrics_collection_loop())
            self._background_tasks.append(task)
        
        # 姿态流处理
        if self.settings.enable_real_time_processing:
            await self.pose_stream_handler.start_streaming()
        
        logger.info(f"Started {len(self._background_tasks)} background tasks")
    except Exception as e:
        logger.error(f"Failed to start background tasks: {e}")
        raise
```

**行 183-211: 后台循环任务**
```python
async def _health_check_loop(self):
    logger.info("Starting health check loop")
    while True:
        try:
            await self.health_service.perform_health_checks()
            await asyncio.sleep(self.settings.health_check_interval)
        except asyncio.CancelledError:
            logger.info("Health check loop cancelled")
            break
        except Exception as e:
            logger.error(f"Error in health check loop: {e}")
            await asyncio.sleep(self.settings.health_check_interval)

async def _metrics_collection_loop(self):
    logger.info("Starting metrics collection loop")
    while True:
        try:
            await self.metrics_service.collect_metrics()
            await asyncio.sleep(60)  # 每分钟收集一次
        except asyncio.CancelledError:
            logger.info("Metrics collection loop cancelled")
            break
        except Exception as e:
            logger.error(f"Error in metrics collection loop: {e}")
            await asyncio.sleep(60)
```

**行 267-294: 服务重启**
```python
async def restart_service(self, service_name: str):
    logger.info(f"Restarting service: {service_name}")
    
    service = self._services.get(service_name)
    if not service:
        raise ValueError(f"Service not found: {service_name}")
    
    try:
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
        
        logger.info(f"Service restarted successfully: {service_name}")
    except Exception as e:
        logger.error(f"Failed to restart service {service_name}: {e}")
        raise
```

**行 387-395: 上下文管理器**
```python
@asynccontextmanager
async def service_context(self):
    """Context manager for service lifecycle."""
    try:
        await self.initialize()
        await self.start()
        yield self
    finally:
        await self.shutdown()
```

## 关键代码路径与文件引用

### 依赖的模块

| 模块路径 | 用途 | 导入位置 |
|----------|------|----------|
| `src.config.settings.Settings` | 应用配置 | 行 10 |
| `src.services.health_check.HealthCheckService` | 健康检查服务 | 行 11 |
| `src.services.metrics.MetricsService` | 指标服务 | 行 12 |
| `src.api.dependencies` | 获取应用服务实例 | 行 13-17 |
| `src.api.websocket.connection_manager` | WebSocket 连接管理 | 行 18 |
| `src.api.websocket.pose_stream.PoseStreamHandler` | 姿态流处理器 | 行 19 |

### 调用方

| 文件路径 | 调用方法 | 用途 |
|----------|----------|------|
| `v1/src/app.py:17` | `ServiceOrchestrator` | FastAPI 应用创建实例 |
| `v1/src/main.py:20` | `ServiceOrchestrator` | 主程序入口 |
| `v1/src/__init__.py:60` | `ServiceOrchestrator` | 包级别导出 |
| `v1/tests/integration/test_full_system_integration.py:54` | `get_service_orchestrator()` | 测试用例 |

### 配置项依赖

| 配置项 | 类型 | 默认值 | 用途 |
|--------|------|--------|------|
| `health_check_interval` | int | 30 | 健康检查间隔（秒） |
| `metrics_enabled` | bool | True | 是否启用指标收集 |
| `enable_real_time_processing` | bool | True | 是否启用实时处理/流式传输 |

## 依赖与外部交互

### 服务依赖关系图

```
ServiceOrchestrator
├── Core Services (直接依赖)
│   ├── HealthCheckService
│   │   └── 依赖: database, redis, hardware, pose, stream
│   └── MetricsService
│       └── 依赖: psutil, connection_manager
├── Application Services (通过 dependencies 获取)
│   ├── HardwareService
│   │   └── 依赖: RouterInterface, DomainConfig
│   ├── PoseService
│   │   └── 依赖: CSIProcessor, DensePoseHead, ModalityTranslationNetwork
│   └── StreamService
│       └── 依赖: WebSocket
└── Infrastructure
    ├── ConnectionManager (WebSocket)
    └── PoseStreamHandler
        └── 依赖: PoseService, StreamService, ConnectionManager
```

### 启动依赖顺序

```
1. HealthCheckService (无依赖)
2. MetricsService (无依赖)
3. HardwareService (依赖 Settings, DomainConfig)
4. PoseService (依赖 HardwareService 隐式通过 CSI 数据)
5. StreamService (依赖 PoseService 数据)
6. PoseStreamHandler (依赖 PoseService, StreamService, ConnectionManager)
```

### 关闭依赖顺序（反向）

```
1. Background Tasks (取消)
2. PoseStreamHandler (停止流)
3. ConnectionManager (关闭连接)
4. StreamService (关闭)
5. PoseService (关闭)
6. HardwareService (关闭)
7. MetricsService (关闭)
8. HealthCheckService (关闭)
```

## 风险、边界与改进建议

### 潜在风险

1. **服务启动失败处理**
   - 行 74-77: 如果初始化失败，调用 `shutdown()` 进行清理
   - 但如果 `shutdown()` 本身也失败，可能导致资源泄露
   - 建议添加更健壮的错误处理和清理机制

2. **后台任务异常**
   - 行 194-196: 健康检查循环捕获异常后继续运行
   - 如果异常频繁发生，可能导致日志风暴
   - 建议添加指数退避和熔断机制

3. **服务重启风险**
   - 行 267-294: `restart_service()` 使用 duck typing 检查方法存在性
   - 如果服务部分方法缺失，可能导致不一致状态
   - 建议定义统一的服务接口基类

4. **循环导入风险**
   - 行 13-17: 从 `api.dependencies` 导入服务
   - `dependencies` 可能反向导入 `orchestrator`
   - 当前通过函数内延迟导入缓解，但不够优雅

### 边界情况

1. **重复初始化/启动**
   - 行 46-48: 检查 `_initialized` 防止重复初始化
   - 行 114-116: 检查 `_started` 防止重复启动
   - 但没有检查是否正在初始化/启动中

2. **部分服务失败**
   - 如果某个应用服务初始化失败，整个初始化失败
   - 没有支持"优雅降级"模式（部分服务不可用但系统继续运行）

3. **后台任务取消**
   - 行 219-224: 取消任务后使用 `gather` 等待
   - 如果任务不响应取消，可能导致关闭挂起
   - 建议添加超时机制

### 改进建议

1. **添加服务接口基类**
   ```python
   from abc import ABC, abstractmethod
   
   class Service(ABC):
       @abstractmethod
       async def initialize(self): pass
       
       @abstractmethod
       async def start(self): pass
       
       @abstractmethod
       async def stop(self): pass
       
       @abstractmethod
       async def get_status(self) -> Dict[str, Any]: pass
   ```

2. **实现健康的服务关闭**
   ```python
   async def shutdown(self, timeout: float = 30.0):
       """Shutdown with timeout protection."""
       try:
           await asyncio.wait_for(self._do_shutdown(), timeout=timeout)
       except asyncio.TimeoutError:
           logger.error(f"Shutdown timed out after {timeout}s")
           # 强制取消剩余任务
           for task in self._background_tasks:
               if not task.done():
                   task.cancel()
   ```

3. **添加服务依赖声明**
   ```python
   service_dependencies = {
       'pose': ['hardware'],
       'stream': ['pose'],
       'pose_stream_handler': ['pose', 'stream', 'connection_manager']
   }
   
   async def _initialize_application_services(self):
       # 拓扑排序确保依赖顺序
       ordered = topological_sort(service_dependencies)
       for service_name in ordered:
           await self._initialize_service(service_name)
   ```

4. **实现优雅降级**
   ```python
   async def _initialize_application_services(self):
       for service_name, initializer in self._app_service_initializers.items():
           try:
               await initializer()
           except Exception as e:
               logger.error(f"Failed to initialize {service_name}: {e}")
               self._services[service_name] = FailedService(e)
               if not self.settings.allow_degraded_startup:
                   raise
   ```

5. **添加启动/关闭钩子**
   ```python
   class ServiceOrchestrator:
       def __init__(self, settings: Settings):
           # ... 现有代码 ...
           self._startup_hooks: List[Callable] = []
           self._shutdown_hooks: List[Callable] = []
       
       def on_startup(self, func: Callable):
           self._startup_hooks.append(func)
           return func
       
       def on_shutdown(self, func: Callable):
           self._shutdown_hooks.append(func)
           return func
   ```

6. **增强后台任务管理**
   ```python
   class BackgroundTaskManager:
       """管理后台任务，支持自动重启和错误统计"""
       
       def __init__(self):
           self._tasks: Dict[str, asyncio.Task] = {}
           self._error_counts: Dict[str, int] = {}
       
       def create_task(self, name: str, coro, restart_on_error: bool = True):
           async def wrapper():
               while True:
                   try:
                       await coro()
                   except asyncio.CancelledError:
                       raise
                   except Exception as e:
                       self._error_counts[name] = self._error_counts.get(name, 0) + 1
                       if not restart_on_error:
                           raise
                       await asyncio.sleep(min(2 ** self._error_counts[name], 60))
           
           self._tasks[name] = asyncio.create_task(wrapper())
   ```

7. **添加启动进度报告**
   ```python
   async def initialize(self, progress_callback: Optional[Callable[[str, float], None]] = None):
       services = ['health', 'metrics', 'hardware', 'pose', 'stream']
       for i, service_name in enumerate(services):
           if progress_callback:
               progress_callback(f"Initializing {service_name}", i / len(services))
           await self._initialize_service(service_name)
   ```
