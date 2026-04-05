# v1/src/main.py 深度研究文档

## 场景与职责

`v1/src/main.py` 是 WiFi-DensePose API 的主入口模块，负责应用程序的启动、初始化和运行。作为应用的 bootstrap 文件，它承担以下核心职责：

1. **路径配置**：将 `src` 目录添加到 Python 模块搜索路径
2. **配置加载**：加载并验证应用配置
3. **日志初始化**：设置日志系统
4. **服务编排**：创建并初始化 ServiceOrchestrator
5. **信号处理**：设置优雅关闭的信号处理器
6. **模式选择**：支持 CLI 模式和服务器模式
7. **错误处理**：统一的异常处理和退出码管理

该文件是应用启动流程的中央协调器，确保所有组件按正确顺序初始化和关闭。

## 功能点目的

### 1. 路径配置
```python
sys.path.insert(0, str(Path(__file__).parent))
```
确保 `src` 模块可以被正确导入，无论应用从哪个目录启动。

### 2. 信号处理（setup_signal_handlers）
设置 UNIX 信号处理器，实现优雅关闭：
- `SIGINT`（Ctrl+C）：中断信号
- `SIGTERM`：终止信号

收到信号时：
1. 记录信号接收日志
2. 触发 orchestrator 的异步关闭
3. 退出进程

### 3. 主入口函数（main）
异步主函数，执行完整的启动流程：

**启动阶段**：
1. 加载配置（`get_settings()`）
2. 设置日志（`setup_logging()`）
3. 验证配置（`validate_settings()`）
4. 创建服务编排器（`ServiceOrchestrator`）
5. 设置信号处理器
6. 初始化服务（`orchestrator.initialize()`）
7. 创建 FastAPI 应用（`create_app()`）
8. 启动服务器或 CLI

**运行阶段**：
- CLI 模式：解析命令行参数并执行
- 服务器模式：启动 Uvicorn 服务器

**关闭阶段**：
- 捕获键盘中断
- 关闭 orchestrator
- 记录关闭完成日志

### 4. 服务器模式
使用 Uvicorn 作为 ASGI 服务器：
```python
config = uvicorn.Config(
    app,
    host=settings.host,
    port=settings.port,
    reload=settings.reload and settings.is_development,
    workers=settings.workers if not settings.reload else 1,
    log_level=settings.log_level.lower(),
    access_log=True,
    use_colors=True
)
server = uvicorn.Server(config)
await server.serve()
```

### 5. CLI 模式
如果命令行参数存在，启动 CLI：
```python
if len(sys.argv) > 1:
    cli = create_cli(orchestrator)
    await cli.run(sys.argv[1:])
```

### 6. 入口函数（run）
同步入口函数，包装异步 main 函数：
```python
def run():
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        pass
```

## 具体技术实现

### 关键流程

#### 1. 完整启动流程
```
main.py 启动
    │
    ├── 1. 路径配置
    │      └── sys.path.insert(0, src_dir)
    │
    ├── 2. 配置加载
    │      ├── get_settings() → Settings 实例
    │      └── 自动创建必要目录
    │
    ├── 3. 日志初始化
    │      └── setup_logging(settings)
    │          ├── 创建日志目录
    │          ├── 配置处理器
    │          └── 设置日志级别
    │
    ├── 4. 配置验证
    │      └── validate_settings(settings)
    │          ├── 生产环境检查
    │          └── 返回问题列表
    │
    ├── 5. 服务编排器创建
    │      └── ServiceOrchestrator(settings)
    │          ├── HealthCheckService
    │          └── MetricsService
    │
    ├── 6. 信号处理设置
    │      └── setup_signal_handlers(orchestrator)
    │          ├── signal.signal(SIGINT, handler)
    │          └── signal.signal(SIGTERM, handler)
    │
    ├── 7. 服务初始化
    │      └── orchestrator.initialize()
    │          ├── 核心服务初始化
    │          └── 应用服务初始化
    │
    ├── 8. FastAPI 应用创建
    │      └── create_app(settings, orchestrator)
    │          ├── 中间件配置
    │          ├── 路由注册
    │          └── 异常处理
    │
    └── 9. 模式选择
           ├── CLI 模式（有参数）
           │      └── cli.run(sys.argv[1:])
           └── 服务器模式（无参数）
                  └── uvicorn.Server(config).serve()
```

#### 2. 信号处理流程
```python
def setup_signal_handlers(orchestrator: ServiceOrchestrator):
    def signal_handler(signum, frame):
        logging.info(f"Received signal {signum}, initiating graceful shutdown...")
        # 创建异步任务执行关闭
        asyncio.create_task(orchestrator.shutdown())
        sys.exit(0)
    
    signal.signal(signal.SIGINT, signal_handler)
    signal.signal(signal.SIGTERM, signal_handler)
```

**注意**：信号处理器在同步上下文中运行，需要使用 `asyncio.create_task` 来调用异步关闭函数。

#### 3. 配置验证与处理
```python
# 验证配置
issues = validate_settings(settings)
if issues:
    logger.error("Configuration issues found:")
    for issue in issues:
        logger.error(f"  - {issue}")
    
    # 生产环境：配置错误直接退出
    if settings.is_production:
        sys.exit(1)
    else:
        # 开发环境：警告但继续
        logger.warning("Continuing with configuration issues in development mode")
```

#### 4. 错误处理流程
```python
try:
    # 启动流程...
except KeyboardInterrupt:
    logger.info("Received keyboard interrupt, shutting down...")
except Exception as e:
    logger.error(f"Application failed to start: {e}", exc_info=True)
    sys.exit(1)
finally:
    # 确保 orchestrator 被关闭
    if 'orchestrator' in locals():
        await orchestrator.shutdown()
    logger.info("Application shutdown complete")
```

#### 5. Uvicorn 配置
```python
config = uvicorn.Config(
    app,                                    # FastAPI 应用
    host=settings.host,                     # 绑定主机
    port=settings.port,                     # 绑定端口
    reload=settings.reload and settings.is_development,  # 开发模式热重载
    workers=settings.workers if not settings.reload else 1,  # 工作进程数
    log_level=settings.log_level.lower(),   # 日志级别
    access_log=True,                        # 访问日志
    use_colors=True                         # 彩色输出
)
```

**注意**：`reload` 和 `workers > 1` 不能同时使用，代码中已处理此限制。

### 数据结构

**启动状态跟踪**：
```python
{
    'settings': Settings,              # 配置对象
    'orchestrator': ServiceOrchestrator,  # 编排器实例
    'app': FastAPI,                    # FastAPI 应用
    'logger': Logger                   # 日志器
}
```

**Uvicorn 配置参数**：
```python
{
    'host': str,           # 默认 "0.0.0.0"
    'port': int,           # 默认 8000
    'reload': bool,        # 开发模式自动重载
    'workers': int,        # 工作进程数
    'log_level': str,      # debug/info/warning/error
    'access_log': bool,    # 是否记录访问日志
    'use_colors': bool     # 彩色终端输出
}
```

**配置验证结果**：
```python
List[str]  # 问题描述列表，空列表表示验证通过
```

## 关键代码路径与文件引用

### 导入依赖
```
v1/src/main.py
├── src.config.settings → get_settings, validate_settings
├── src.logger → setup_logging
├── src.app → create_app
├── src.services.orchestrator → ServiceOrchestrator
└── src.cli → create_cli
```

### 调用关系
```
main.py
├── setup_signal_handlers(orchestrator)
│     └── signal.signal(SIGINT/SIGTERM, handler)
│           └── asyncio.create_task(orchestrator.shutdown())
│
├── main() [async]
│     ├── get_settings()
│     ├── setup_logging(settings)
│     ├── validate_settings(settings)
│     ├── ServiceOrchestrator(settings)
│     ├── setup_signal_handlers(orchestrator)
│     ├── orchestrator.initialize()
│     ├── create_app(settings, orchestrator)
│     └── 模式选择
│           ├── CLI: create_cli(orchestrator).run()
│           └── Server: uvicorn.Server(config).serve()
│
└── run() [sync入口]
      └── asyncio.run(main())
```

### 被调用场景
1. **直接执行**：`python v1/src/main.py`
2. **模块执行**：`python -m src`
3. **入口点调用**：`wifi-densepose`（通过 setup.py）
4. **Uvicorn 直接启动**：`uvicorn src.main:app`（不推荐）

## 依赖与外部交互

### 内部依赖
| 模块 | 用途 | 生命周期 |
|------|------|----------|
| src.config.settings | 配置加载和验证 | 启动时 |
| src.logger | 日志系统初始化 | 启动时 |
| src.app | FastAPI 应用创建 | 启动时 |
| src.services.orchestrator | 服务生命周期管理 | 全程 |
| src.cli | 命令行接口 | CLI 模式 |

### 外部库
| 库 | 用途 |
|----|------|
| sys | 路径配置、退出处理 |
| os | 信号处理 |
| asyncio | 异步运行时 |
| signal | UNIX 信号处理 |
| pathlib | 路径操作 |
| typing | 类型注解 |
| uvicorn | ASGI 服务器 |

### 配置交互
| 配置项 | 用途 |
|--------|------|
| settings.host | 服务器绑定主机 |
| settings.port | 服务器绑定端口 |
| settings.reload | 开发模式热重载 |
| settings.workers | 工作进程数 |
| settings.log_level | 日志级别 |
| settings.is_production | 生产环境判断 |
| settings.is_development | 开发环境判断 |

## 风险、边界与改进建议

### 风险点

1. **信号处理器中的异步调用**
   ```python
   def signal_handler(signum, frame):
       asyncio.create_task(orchestrator.shutdown())
       sys.exit(0)
   
   # 风险：如果在事件循环未运行时收到信号，会报错
   # 风险：shutdown 可能未完成就 exit
   ```

2. **路径配置副作用**
   ```python
   sys.path.insert(0, str(Path(__file__).parent))
   # 修改全局 sys.path，可能影响其他模块导入
   ```

3. **配置验证时序**
   ```python
   # 先设置日志，后验证配置
   setup_logging(settings)
   issues = validate_settings(settings)
   # 如果配置验证失败，日志已经设置完成
   ```

4. **Orchestrator 关闭不确定性**
   ```python
   finally:
       if 'orchestrator' in locals():
           await orchestrator.shutdown()
   # 如果 orchestrator 初始化失败，可能部分服务已启动但未记录
   ```

5. **CLI 与服务器模式互斥**
   ```python
   if len(sys.argv) > 1:
       # CLI 模式
   else:
       # 服务器模式
   # 无法同时支持两种模式
   ```

### 边界条件

1. **空参数启动**
   ```python
   if len(sys.argv) > 1:
       # 有参数，进入 CLI 模式
   # 无参数，进入服务器模式
   ```

2. **配置验证失败**
   ```python
   if settings.is_production:
       sys.exit(1)  # 生产环境严格退出
   else:
       logger.warning("Continuing...")  # 开发环境继续
   ```

3. **信号重复接收**
   ```python
   # 如果关闭过程较慢，可能多次收到 SIGTERM
   # 需要确保关闭逻辑是幂等的
   ```

4. **Uvicorn 重载限制**
   ```python
   workers=settings.workers if not settings.reload else 1
   # reload 模式下强制单进程，但配置可能指定多进程
   ```

### 改进建议

1. **增强信号处理**
   ```python
   import signal
   import asyncio
   
   class GracefulShutdown:
       def __init__(self, orchestrator):
           self.orchestrator = orchestrator
           self.shutdown_event = asyncio.Event()
           self._shutdown_count = 0
       
       def handle_signal(self, signum, frame):
           self._shutdown_count += 1
           if self._shutdown_count == 1:
               logger.info(f"Received signal {signum}, initiating graceful shutdown...")
               asyncio.create_task(self._shutdown())
           else:
               logger.warning("Forced exit")
               sys.exit(1)
       
       async def _shutdown(self):
           await self.orchestrator.shutdown()
           self.shutdown_event.set()
   
   # 使用
   shutdown_handler = GracefulShutdown(orchestrator)
   signal.signal(signal.SIGINT, shutdown_handler.handle_signal)
   signal.signal(signal.SIGTERM, shutdown_handler.handle_signal)
   ```

2. **启动阶段追踪**
   ```python
   from enum import Enum, auto
   
   class StartupPhase(Enum):
       CONFIG_LOADED = auto()
       LOGGING_INITIALIZED = auto()
       VALIDATION_PASSED = auto()
       ORCHESTRATOR_CREATED = auto()
       SERVICES_INITIALIZED = auto()
       APP_CREATED = auto()
       SERVER_STARTED = auto()
   
   class StartupTracker:
       def __init__(self):
           self.phase = None
           self.errors = []
       
       def reached(self, phase: StartupPhase):
           self.phase = phase
           logger.debug(f"Startup phase: {phase.name}")
       
       def failed(self, phase: StartupPhase, error: Exception):
           self.errors.append((phase, error))
           logger.error(f"Startup failed at {phase.name}: {error}")
   ```

3. **配置预验证**
   ```python
   def pre_validate_settings():
       """在设置日志前进行基本验证"""
       minimal_required = ['host', 'port']
       for key in minimal_required:
           if not getattr(settings, key, None):
               print(f"FATAL: Missing required setting: {key}", file=sys.stderr)
               sys.exit(1)
   ```

4. **健康检查端点预启动**
   ```python
   async def main():
       # ... 初始化代码 ...
       
       # 在完整启动前，先启动一个最小化的健康检查服务
       # 这样负载均衡器可以尽早知道服务状态
       minimal_app = create_minimal_health_app()
       health_server = await start_minimal_server(minimal_app, settings.port + 1)
       
       try:
           # 完整启动
           await orchestrator.initialize()
           app = create_app(settings, orchestrator)
           
           # 关闭最小化服务，启动完整服务
           await health_server.shutdown()
           await uvicorn.Server(config).serve()
       except Exception:
           # 保持最小化服务运行，报告不健康状态
           await health_server.report_unhealthy()
           raise
   ```

5. **启动超时保护**
   ```python
   async def main():
       try:
           await asyncio.wait_for(_startup(), timeout=60)
       except asyncio.TimeoutError:
           logger.error("Startup timed out after 60 seconds")
           sys.exit(1)
   
   async def _startup():
       # 实际的启动逻辑
       pass
   ```

6. **资源限制检查**
   ```python
   def check_system_requirements():
       """检查系统资源是否满足最低要求"""
       import psutil
       
       # 内存检查
       memory = psutil.virtual_memory()
       if memory.available < 512 * 1024 * 1024:  # 512MB
           logger.warning("Low memory available")
       
       # 磁盘空间检查
       disk = psutil.disk_usage('.')
       if disk.free < 1024 * 1024 * 1024:  # 1GB
           logger.warning("Low disk space")
       
       # 端口占用检查
       import socket
       sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
       result = sock.connect_ex((settings.host, settings.port))
       if result == 0:
           logger.error(f"Port {settings.port} is already in use")
           sys.exit(1)
       sock.close()
   ```

7. **优雅关闭超时**
   ```python
   async def shutdown_with_timeout(orchestrator, timeout=30):
       """带超时的优雅关闭"""
       try:
           await asyncio.wait_for(orchestrator.shutdown(), timeout=timeout)
       except asyncio.TimeoutError:
           logger.warning(f"Shutdown timed out after {timeout}s, forcing exit")
           # 记录未关闭的资源
           sys.exit(1)
   ```

8. **启动报告生成**
   ```python
   def generate_startup_report(start_time, settings):
       """生成启动报告"""
       duration = time.time() - start_time
       report = {
           'timestamp': datetime.utcnow().isoformat(),
           'startup_duration_seconds': duration,
           'version': settings.version,
           'environment': settings.environment,
           'host': settings.host,
           'port': settings.port,
           'pid': os.getpid(),
       }
       logger.info(f"Startup report: {json.dumps(report)}")
   ```
