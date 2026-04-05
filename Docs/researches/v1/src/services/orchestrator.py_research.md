# v1/src/services/orchestrator.py 研究文档

## 场景与职责

`ServiceOrchestrator` 是 WiFi-DensePose 系统的核心服务编排器，负责管理所有应用服务的生命周期，包括初始化、启动、运行监控和优雅关闭。它是整个系统的"指挥中枢"，确保各服务按正确顺序启动和停止，协调服务间的依赖关系。

**核心职责：**
1. **服务生命周期管理** - 初始化、启动、停止、重启服务
2. **依赖协调** - 确保服务按正确顺序启动（如数据库先于业务服务）
3. **后台任务管理** - 健康检查循环、指标收集循环
4. **服务注册表** - 维护所有服务的统一访问入口
5. **优雅关闭** - 确保服务按正确顺序关闭，资源正确释放

## 功能点目的

### 1. 服务分层架构

服务按层次组织，确保依赖顺序：

```
Layer 1: Core Services (核心服务)
├── HealthCheckService    - 健康检查
└── MetricsService        - 指标收集

Layer 2: Application Services (应用服务)
├── HardwareService       - 硬件接口
├── PoseService           - 姿态估计
└── StreamService         - 流处理

Layer 3: WebSocket Handlers (WebSocket 处理器)
├── ConnectionManager     - 连接管理
└── PoseStreamHandler     - 姿态流处理
```

### 2. 后台任务调度

编排器启动两类后台任务：

| 任务 | 间隔 | 职责 |
|------|------|------|
| 健康检查循环 | `health_check_interval` (默认 30s) | 定期检查所有服务健康状态 |
| 指标收集循环 | 固定 60s | 定期收集系统和应用指标 |

### 3. 服务上下文管理

提供异步上下文管理器，确保服务正确初始化和关闭：

```python
async with orchestrator.service_context():
    # 服务已启动，执行业务逻辑
    await run_application()
# 自动关闭服务
```

## 具体技术实现

### 核心数据结构

```python
class ServiceOrchestrator:
    def __init__(self, settings: Settings):
        self.settings = settings
        self._services: Dict[str, Any] = {}  # 服务注册表
        self._background_tasks: List[asyncio.Task] = []
        self._initialized = False
        self._started = False
        
        # Core services
        self.health_service = HealthCheckService(settings)
        self.metrics_service = MetricsService(settings)
        
        # Application services (lazy initialization)
        self.hardware_service = None
        self.pose_service = None
        self.stream_service = None
        self.pose_stream_handler = None
```

### 服务初始化流程

```
initialize()
├── 检查 _initialized 标志
├── 初始化核心服务
│   ├── health_service.initialize()
│   └── metrics_service.initialize()
├── _initialize_application_services()
│   ├── get_hardware_service() → initialize()
│   ├── get_pose_service() → initialize()
│   ├── get_stream_service() → initialize()
│   └── PoseStreamHandler 初始化
├── 构建服务注册表 _services
└── _initialized = True
```

### 服务启动流程

```
start()
├── 检查 _started 标志
├── 启动核心服务
│   ├── health_service.start()
│   └── metrics_service.start()
├── _start_application_services()
│   ├── hardware_service.start()
│   ├── pose_service.start()
│   └── stream_service.start()
├── _start_background_tasks()
│   ├── 启动健康检查循环（如果启用）
│   ├── 启动指标收集循环（如果启用）
│   └── 启动姿态流（如果启用实时处理）
└── _started = True
```

### 后台任务实现

#### 健康检查循环

```python
async def _health_check_loop(self):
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
```

#### 指标收集循环

```python
async def _metrics_collection_loop(self):
    while True:
        try:
            await self.metrics_service.collect_metrics()
            await asyncio.sleep(60)  # 固定 60 秒
        except asyncio.CancelledError:
            logger.info("Metrics collection loop cancelled")
            break
        except Exception as e:
            logger.error(f"Error in metrics collection loop: {e}")
            await asyncio.sleep(60)
```

### 优雅关闭流程

```
shutdown()
├── 取消所有后台任务
│   ├── task.cancel()
│   └── await asyncio.gather(*tasks, return_exceptions=True)
├── 停止姿态流处理
├── 关闭连接管理器
├── _shutdown_application_services()（逆序关闭）
│   ├── stream_service.shutdown()
│   ├── pose_service.shutdown()
│   └── hardware_service.shutdown()
├── 关闭核心服务
│   ├── health_service.shutdown()
│   └── metrics_service.shutdown()
└── 重置状态标志
```

## 关键代码路径与文件引用

### 依赖导入

```python
from src.config.settings import Settings
from src.services.health_check import HealthCheckService
from src.services.metrics import MetricsService
from src.api.dependencies import (
    get_hardware_service,
    get_pose_service,
    get_stream_service
)
from src.api.websocket.connection_manager import connection_manager
from src.api.websocket.pose_stream import PoseStreamHandler
```

### 被调用方

| 调用方 | 调用方式 | 用途 |
|--------|----------|------|
| `main.py` | 直接实例化 | 应用入口，启动系统 |
| `api/routes/system.py` | 依赖注入 | 系统管理端点（重启、重置服务） |
| `api/routes/admin.py` | 依赖注入 | 管理服务状态 |

### 调用下游

| 被调用模块 | 用途 |
|------------|------|
| `HealthCheckService` | 健康检查服务管理 |
| `MetricsService` | 指标服务管理 |
| `HardwareService` | 硬件服务管理 |
| `PoseService` | 姿态服务管理 |
| `StreamService` | 流服务管理 |
| `PoseStreamHandler` | 姿态流处理管理 |
| `ConnectionManager` | WebSocket 连接管理 |

## 依赖与外部交互

### 核心依赖

1. **Settings** (`src/config/settings.py`)
   - `health_check_interval` - 健康检查间隔
   - `metrics_enabled` - 指标收集开关
   - `enable_real_time_processing` - 实时处理开关

2. **各服务类**
   - `HealthCheckService`
   - `MetricsService`
   - `HardwareService`
   - `PoseService`
   - `StreamService`

3. **WebSocket 组件**
   - `ConnectionManager` - 全局连接管理器实例
   - `PoseStreamHandler` - 姿态流处理器

### 外部交互

```
                    ┌─────────────────────┐
                    │ ServiceOrchestrator │
                    └──────────┬──────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
┌───────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Core Services │    │ App Services    │    │ Background      │
│               │    │                 │    │ Tasks           │
│ • Health      │    │ • Hardware      │    │                 │
│ • Metrics     │    │ • Pose          │    │ • Health Loop   │
└───────────────┘    │ • Stream        │    │ • Metrics Loop  │
                     └─────────────────┘    └─────────────────┘
```

## 风险、边界与改进建议

### 潜在风险

1. **启动顺序依赖**
   - 风险：服务间存在隐式依赖，如果启动顺序错误可能导致失败
   - 当前：通过代码顺序硬编码依赖关系
   - 建议：实现依赖图和拓扑排序

2. **后台任务异常**
   - 风险：后台任务异常退出可能导致监控盲区
   - 当前：异常捕获后继续循环
   - 代码：
     ```python
     except Exception as e:
         logger.error(f"Error in health check loop: {e}")
         await asyncio.sleep(self.settings.health_check_interval)
     ```

3. **关闭顺序问题**
   - 风险：服务关闭时可能存在资源竞争
   - 当前：逆序关闭应用服务
   - 建议：添加关闭超时和强制终止机制

4. **服务注册表一致性**
   - 风险：`_services` 字典与实例属性可能不一致
   - 示例：`self._services['hardware']` vs `self.hardware_service`

### 边界情况

1. **重复初始化/启动**
   - 处理：通过 `_initialized` 和 `_started` 标志检查
   - 代码：`if self._initialized: logger.warning("Services already initialized"); return`

2. **初始化失败**
   - 处理：捕获异常，调用 `shutdown()` 清理，重新抛出
   - 代码：
     ```python
     except Exception as e:
         logger.error(f"Failed to initialize services: {e}")
         await self.shutdown()
         raise
     ```

3. **后台任务取消**
   - 处理：捕获 `CancelledError`，优雅退出
   - 代码：
     ```python
     except asyncio.CancelledError:
         logger.info("Health check loop cancelled")
         break
     ```

4. **部分服务启动失败**
   - 风险：某些服务启动失败后，其他服务可能处于不一致状态
   - 当前：失败后调用 `shutdown()` 清理所有服务

### 改进建议

1. **依赖图管理**
   ```python
   class ServiceDependencyGraph:
       def __init__(self):
           self.dependencies = {}
       
       def add_dependency(self, service: str, depends_on: List[str]):
           self.dependencies[service] = depends_on
       
       def get_startup_order(self) -> List[str]:
           # 拓扑排序
           return topological_sort(self.dependencies)
   ```

2. **服务状态机**
   ```python
   class ServiceState(Enum):
       CREATED = "created"
       INITIALIZING = "initializing"
       INITIALIZED = "initialized"
       STARTING = "starting"
       RUNNING = "running"
       STOPPING = "stopping"
       STOPPED = "stopped"
       ERROR = "error"
   ```

3. **健康检查自动恢复**
   ```python
   async def _health_check_loop(self):
       while True:
           try:
               results = await self.health_service.perform_health_checks()
               # 检查是否有服务不健康，尝试自动恢复
               for name, check in results.items():
                   if check.status == HealthStatus.UNHEALTHY:
                       await self._attempt_recovery(name)
               await asyncio.sleep(self.settings.health_check_interval)
           except asyncio.CancelledError:
               break
   ```

4. **启动超时控制**
   ```python
   async def initialize(self):
       try:
           async with asyncio.timeout(30):  # 30秒超时
               await self._initialize_application_services()
       except asyncio.TimeoutError:
           logger.error("Service initialization timed out")
           await self.shutdown()
           raise
   ```

5. **服务注册表动态化**
   ```python
   def register_service(self, name: str, service: Any, 
                        dependencies: List[str] = None):
       """动态注册服务"""
       self._services[name] = service
       if dependencies:
           self._dependency_graph.add_dependency(name, dependencies)
   ```

6. **优雅关闭超时**
   ```python
   async def shutdown(self):
       logger.info("Shutting down services...")
       try:
           async with asyncio.timeout(30):  # 30秒关闭超时
               await self._do_shutdown()
       except asyncio.TimeoutError:
           logger.error("Shutdown timed out, forcing exit")
           # 强制清理
   ```

7. **启动/关闭钩子**
   ```python
   async def start(self):
       await self._run_hooks("pre_start")
       await self._start_services()
       await self._run_hooks("post_start")
   
   def register_hook(self, phase: str, hook: Callable):
       self._hooks[phase].append(hook)
   ```

8. **服务健康状态缓存**
   ```python
   # 避免频繁查询服务状态
   @cached(ttl=5)
   async def get_service_status(self) -> Dict[str, Any]:
       # 缓存 5 秒
       ...
   ```
