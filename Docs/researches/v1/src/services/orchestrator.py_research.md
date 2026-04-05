# v1/src/services/orchestrator.py 研究文档

## 场景与职责

`ServiceOrchestrator` 是 WiFi-DensePose 系统的核心编排组件，负责管理所有服务的生命周期（初始化、启动、停止、重启），协调后台任务的执行，并提供统一的服务状态查询接口。该服务是系统的"总指挥"，确保各组件按正确顺序启动和关闭，维护系统整体的稳定性和一致性。

### 核心职责
1. **服务生命周期管理**: 控制所有服务的初始化、启动、停止、重启流程
2. **依赖顺序管理**: 确保服务按正确顺序启动（如 Hardware → Pose → Stream）
3. **后台任务调度**: 管理健康检查循环、指标采集循环等后台任务
4. **服务注册与发现**: 维护服务注册表，支持动态服务查询
5. **优雅关闭**: 确保服务按正确顺序关闭，避免资源泄漏

## 功能点目的

### 1. 服务分层架构
```
Core Services (核心服务)
├── HealthCheckService    # 健康检查
└── MetricsService        # 指标采集

Application Services (应用服务)
├── HardwareService       # 硬件接口
├── PoseService          # 姿态估计
├── StreamService        # 流服务
└── PoseStreamHandler    # 姿态流处理器

Infrastructure (基础设施)
└── ConnectionManager    # WebSocket 连接管理
```

### 2. 生命周期状态机
```
UNINITIALIZED → INITIALIZING → INITIALIZED → STARTING → STARTED
                                              ↓
STOPPING → STOPPED ← SHUTTING_DOWN ← RUNNING
```

### 3. 后台任务管理
- **健康检查循环**: 定期执行系统健康检查
- **指标采集循环**: 定期采集系统和应用指标
- **姿态流推送**: 实时推送姿态数据到 WebSocket 客户端

## 具体技术实现

### 关键数据结构

```python
# 行 27-42: ServiceOrchestrator 初始化
class ServiceOrchestrator:
    def __init__(self, settings: Settings):
        self.settings = settings
        self._services: Dict[str, Any] = {}        # 服务注册表
        self._background_tasks: List[asyncio.Task] = []  # 后台任务列表
        self._initialized = False
        self._started = False
        
        # 核心服务（立即初始化）
        self.health_service = HealthCheckService(settings)
        self.metrics_service = MetricsService(settings)
        
        # 应用服务（延迟初始化）
        self.hardware_service = None
        self.pose_service = None
        self.stream_service = None
        self.pose_stream_handler = None
```

### 核心流程

#### 1. 初始化流程（`initialize()`，行 44-77）
```python
async def initialize(self):
    if self._initialized:
        return  # 幂等性检查
    
    logger.info("Initializing services...")
    
    # 1. 初始化核心服务
    await self.health_service.initialize()
    await self.metrics_service.initialize()
    
    # 2. 初始化应用服务
    await self._initialize_application_services()
    
    # 3. 注册所有服务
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
```

#### 2. 应用服务初始化（`_initialize_application_services()`，行 79-107）
```python
async def _initialize_application_services(self):
    # 1. 硬件服务（数据输入层）
    self.hardware_service = get_hardware_service()
    await self.hardware_service.initialize()
    
    # 2. 姿态服务（处理层）
    self.pose_service = get_pose_service()
    await self.pose_service.initialize()
    
    # 3. 流服务（输出层）
    self.stream_service = get_stream_service()
    await self.stream_service.initialize()
    
    # 4. 姿态流处理器（组合服务）
    self.pose_stream_handler = PoseStreamHandler(
        connection_manager=connection_manager,
        pose_service=self.pose_service,
        stream_service=self.stream_service
    )
```

#### 3. 启动流程（`start()`，行 109-137）
```python
async def start(self):
    if not self._initialized:
        await self.initialize()
    
    if self._started:
        return  # 幂等性检查
    
    # 1. 启动核心服务
    await self.health_service.start()
    await self.metrics_service.start()
    
    # 2. 启动应用服务
    await self._start_application_services()
    
    # 3. 启动后台任务
    await self._start_background_tasks()
    
    self._started = True
```

#### 4. 后台任务启动（`_start_background_tasks()`，行 160-181）
```python
async def _start_background_tasks(self):
    # 1. 健康检查循环（条件启动）
    if self.settings.health_check_interval > 0:
        task = asyncio.create_task(self._health_check_loop())
        self._background_tasks.append(task)
    
    # 2. 指标采集循环（条件启动）
    if self.settings.metrics_enabled:
        task = asyncio.create_task(self._metrics_collection_loop())
        self._background_tasks.append(task)
    
    # 3. 姿态流推送（条件启动）
    if self.settings.enable_real_time_processing:
        await self.pose_stream_handler.start_streaming()
```

#### 5. 后台任务循环

**健康检查循环**（`_health_check_loop()`，行 183-196）:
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

**指标采集循环**（`_metrics_collection_loop()`，行 198-211）:
```python
async def _metrics_collection_loop(self):
    while True:
        try:
            await self.metrics_service.collect_metrics()
            await asyncio.sleep(60)  # 每分钟采集一次
        except asyncio.CancelledError:
            break
        except Exception as e:
            logger.error(f"Error in metrics collection loop: {e}")
            await asyncio.sleep(60)
```

#### 6. 优雅关闭流程（`shutdown()`，行 213-247）
```python
async def shutdown(self):
    logger.info("Shutting down services...")
    
    # 1. 取消所有后台任务
    for task in self._background_tasks:
        if not task.done():
            task.cancel()
    await asyncio.gather(*self._background_tasks, return_exceptions=True)
    
    # 2. 停止姿态流推送
    if self.pose_stream_handler:
        await self.pose_stream_handler.shutdown()
    
    # 3. 关闭连接管理器
    await connection_manager.shutdown()
    
    # 4. 关闭应用服务（逆序）
    await self._shutdown_application_services()
    
    # 5. 关闭核心服务
    await self.health_service.shutdown()
    await self.metrics_service.shutdown()
```

#### 7. 应用服务关闭（`_shutdown_application_services()`，行 249-265）
```python
async def _shutdown_application_services(self):
    # 逆序关闭：Stream → Pose → Hardware
    if self.stream_service:
        await self.stream_service.shutdown()
    
    if self.pose_service:
        await self.pose_service.shutdown()
    
    if self.hardware_service:
        await self.hardware_service.shutdown()
```

### 服务管理操作

#### 服务重启（`restart_service()`，行 267-294）
```python
async def restart_service(self, service_name: str):
    service = self._services.get(service_name)
    if not service:
        raise ValueError(f"Service not found: {service_name}")
    
    # 1. 停止服务
    if hasattr(service, 'stop'):
        await service.stop()
    elif hasattr(service, 'shutdown'):
        await service.shutdown()
    
    # 2. 重新初始化
    if hasattr(service, 'initialize'):
        await service.initialize()
    
    # 3. 启动服务
    if hasattr(service, 'start'):
        await service.start()
```

#### 服务重置（`reset_services()`，行 296-318）
```python
async def reset_services(self):
    # 重置各服务状态
    if self.hardware_service:
        await self.hardware_service.reset()
    if self.pose_service:
        await self.pose_service.reset()
    if self.stream_service:
        await self.stream_service.reset()
    
    # 重置连接管理器
    await connection_manager.reset()
```

### 上下文管理器支持（行 387-395）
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

使用示例:
```python
async with orchestrator.service_context():
    # 服务已启动，执行业务逻辑
    pass
# 自动关闭服务
```

## 关键代码路径与文件引用

### 内部依赖
```
orchestrator.py
├── src.config.settings.Settings
├── src.services.health_check.HealthCheckService
├── src.services.metrics.MetricsService
├── src.api.dependencies.get_hardware_service
├── src.api.dependencies.get_pose_service
├── src.api.dependencies.get_stream_service
├── src.api.websocket.connection_manager
└── src.api.websocket.pose_stream.PoseStreamHandler
```

### 被调用路径
```
src/main.py (推测)
└── 应用入口创建 ServiceOrchestrator 并启动

src/api/routes/system.py (推测)
└── 系统管理端点调用 restart_service, reset_services
```

### 服务启动顺序

| 顺序 | 阶段 | 服务/任务 | 依赖 |
|-----|------|----------|------|
| 1 | 核心初始化 | HealthCheckService | 无 |
| 2 | 核心初始化 | MetricsService | 无 |
| 3 | 应用初始化 | HardwareService | 无 |
| 4 | 应用初始化 | PoseService | HardwareService |
| 5 | 应用初始化 | StreamService | 无 |
| 6 | 应用初始化 | PoseStreamHandler | PoseService, StreamService |
| 7 | 核心启动 | HealthCheckService | 初始化完成 |
| 8 | 核心启动 | MetricsService | 初始化完成 |
| 9 | 应用启动 | HardwareService | 初始化完成 |
| 10 | 应用启动 | PoseService | 初始化完成 |
| 11 | 应用启动 | StreamService | 初始化完成 |
| 12 | 后台任务 | Health Check Loop | HealthCheckService |
| 13 | 后台任务 | Metrics Collection Loop | MetricsService |
| 14 | 后台任务 | Pose Streaming | PoseStreamHandler |

## 依赖与外部交互

### 配置依赖

| 配置项 | 来源 | 用途 |
|-------|------|------|
| `health_check_interval` | `Settings` | 健康检查间隔 |
| `metrics_enabled` | `Settings` | 是否启用指标采集 |
| `enable_real_time_processing` | `Settings` | 是否启用实时处理/流推送 |

### 服务接口契约

各服务需实现以下接口以支持编排：

```python
class ServiceProtocol(Protocol):
    async def initialize(self) -> None: ...
    async def start(self) -> None: ...
    async def stop(self) -> None: ...  # 或 shutdown
    async def reset(self) -> None: ...  # 可选
    async def get_status(self) -> Dict[str, Any]: ...
```

## 风险、边界与改进建议

### 当前风险

#### 1. **启动失败级联**
- **风险**: 若 HardwareService 初始化失败，整个系统启动失败
- **当前缓解**: 启动异常时调用 `shutdown()` 清理已初始化资源
- **建议**: 支持"优雅降级"模式，非核心服务失败时继续启动

#### 2. **后台任务泄漏**
- **风险**: 若 `restart_service` 中停止服务时后台任务未正确取消，可能导致重复任务
- **当前**: 后台任务由 Orchestrator 统一管理，服务重启不涉及任务管理
- **建议**: 明确服务级后台任务的生命周期归属

#### 3. **循环依赖风险**
- **风险**: `pose_stream_handler` 依赖 `pose_service` 和 `stream_service`，若后者依赖前者可能形成循环
- **当前**: 依赖方向合理（Handler → Services），无循环

#### 4. **关闭顺序硬编码**
- **风险**: 关闭顺序与启动顺序相反，但硬编码在 `_shutdown_application_services` 中
- **建议**: 使用依赖图自动计算关闭顺序

### 边界条件

| 边界条件 | 处理方式 |
|---------|---------|
| 重复初始化 | 幂等性检查，直接返回 |
| 重复启动 | 幂等性检查，直接返回 |
| 未初始化即启动 | 自动调用 initialize() |
| 后台任务异常 | 捕获并记录，继续循环 |
| 服务不存在 | `restart_service` 抛出 ValueError |
| 关闭时任务已完成 | 检查 `task.done()` 避免重复取消 |

### 改进建议

#### 1. **依赖图自动管理**
```python
class ServiceDependencyGraph:
    def __init__(self):
        self.dependencies = {
            'health': [],
            'metrics': [],
            'hardware': [],
            'pose': ['hardware'],
            'stream': [],
            'pose_stream_handler': ['pose', 'stream']
        }
    
    def get_startup_order(self) -> List[str]:
        # 拓扑排序计算启动顺序
        return topological_sort(self.dependencies)
    
    def get_shutdown_order(self) -> List[str]:
        # 逆序关闭
        return reversed(self.get_startup_order())
```

#### 2. **健康启动检查**
```python
async def start(self):
    # ... 现有启动逻辑 ...
    
    # 启动后健康检查
    health = await self.health_service.get_overall_health()
    if health["status"] == "unhealthy":
        await self.shutdown()
        raise RuntimeError("System failed health check after startup")
```

#### 3. **启动超时控制**
```python
async def initialize(self):
    try:
        await asyncio.wait_for(self._do_initialize(), timeout=60.0)
    except asyncio.TimeoutError:
        await self.shutdown()
        raise RuntimeError("Service initialization timed out")
```

#### 4. **服务状态持久化**
```python
async def save_state(self):
    """保存服务状态到数据库，支持故障恢复"""
    state = {
        'initialized': self._initialized,
        'started': self._started,
        'service_statuses': await self.get_service_status()
    }
    await self.state_store.save(state)
```

#### 5. **动态服务注册**
```python
async def register_service(self, name: str, service: Any, 
                         dependencies: List[str] = None):
    """运行时动态注册新服务"""
    # 验证依赖已存在
    for dep in dependencies or []:
        if dep not in self._services:
            raise ValueError(f"Dependency {dep} not found")
    
    self._services[name] = service
    
    # 自动初始化并启动（如果系统已启动）
    if self._started:
        await service.initialize()
        await service.start()
```

#### 6. **启动进度报告**
```python
async def initialize(self):
    total_steps = 6
    for i, step in enumerate(self._get_init_steps()):
        await step()
        self._emit_progress(f"Initializing {step.name}", (i + 1) / total_steps)
```

### 文件元数据
- **文件大小**: 14,371 bytes
- **行数**: 395 行
- **类数量**: 1（ServiceOrchestrator）
- **方法数量**: 19 个
- **复杂度**: 高（协调多个服务，管理复杂状态机）
- **维护优先级**: 极高（系统核心组件）
