# v1/src/main.py 深度研究文档

## 1. 场景与职责

### 1.2 文件定位
`v1/src/main.py` 是 WiFi-DensePose API 的主程序入口点，承担以下核心职责：

- **应用启动编排**：协调配置加载、日志初始化、服务启动的完整流程
- **信号处理**：注册 SIGINT/SIGTERM 信号处理器实现优雅关闭
- **双模式运行支持**：支持直接作为服务器运行或作为 CLI 入口
- **错误边界处理**：捕获并处理启动过程中的各类异常
- **Python 路径配置**：确保模块导入路径正确

### 1.2 使用场景
1. **开发运行**：`python -m src` 或 `python src/main.py`
2. **生产部署**：`python -m src`（配合进程管理器）
3. **包入口点**：`setup.py` 中定义的 `console_scripts` 入口
4. **Docker 容器**：作为容器启动命令

---

## 2. 功能点目的

### 2.1 Python 路径配置 (行 14-15)
```python
# Add src to Python path
sys.path.insert(0, str(Path(__file__).parent))
```

**目的**：
- 确保无论从哪里运行，都能正确导入 `src` 包
- 支持直接运行 `python src/main.py` 而不需要 `pip install -e .`
- 优先使用当前目录的 src，避免与已安装的包冲突

### 2.2 信号处理 (行 24-32)
```python
def setup_signal_handlers(orchestrator: ServiceOrchestrator):
    """Setup signal handlers for graceful shutdown."""
    def signal_handler(signum, frame):
        logging.info(f"Received signal {signum}, initiating graceful shutdown...")
        asyncio.create_task(orchestrator.shutdown())
        sys.exit(0)
    
    signal.signal(signal.SIGINT, signal_handler)
    signal.signal(signal.SIGTERM, signal_handler)
```

**目的**：
- 捕获中断信号（Ctrl+C）和终止信号
- 触发服务的优雅关闭流程
- 避免数据丢失或资源泄漏

### 2.3 主应用流程 (行 35-105)
```python
async def main():
    """Main application entry point."""
    # 1. 加载配置
    settings = get_settings()
    
    # 2. 初始化日志
    setup_logging(settings)
    
    # 3. 验证配置
    issues = validate_settings(settings)
    if issues and settings.is_production:
        sys.exit(1)
    
    # 4. 创建服务编排器
    orchestrator = ServiceOrchestrator(settings)
    
    # 5. 注册信号处理
    setup_signal_handlers(orchestrator)
    
    # 6. 初始化服务
    await orchestrator.initialize()
    
    # 7. 创建应用
    app = create_app(settings, orchestrator)
    
    # 8. 启动服务器或 CLI
    if len(sys.argv) > 1:
        cli = create_cli(orchestrator)
        await cli.run(sys.argv[1:])
    else:
        # 启动 uvicorn 服务器
        ...
```

**目的**：
- 定义清晰的启动时序
- 每个阶段都有错误处理
- 支持服务器模式和 CLI 模式

### 2.4 双模式启动逻辑 (行 72-94)
```python
# Start the application
if len(sys.argv) > 1:
    # CLI mode
    cli = create_cli(orchestrator)
    await cli.run(sys.argv[1:])
else:
    # Server mode
    import uvicorn
    config = uvicorn.Config(
        app,
        host=settings.host,
        port=settings.port,
        reload=settings.reload and settings.is_development,
        workers=settings.workers if not settings.reload else 1,
        ...
    )
    server = uvicorn.Server(config)
    await server.serve()
```

**目的**：
- 无参数时作为 ASGI 服务器运行
- 有参数时作为 CLI 工具运行
- 复用相同的服务初始化逻辑

### 2.5 入口点函数 (行 108-117)
```python
def run():
    """Entry point for package installation."""
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        pass

if __name__ == "__main__":
    run()
```

**目的**：
- `run()` 供 `setup.py` 的 `entry_points` 调用
- `if __name__ == "__main__"` 支持直接运行文件
- 统一处理键盘中断

---

## 3. 具体技术实现

### 3.1 配置验证与启动决策
```python
# 验证设置
issues = validate_settings(settings)
if issues:
    logger.error("Configuration issues found:")
    for issue in issues:
        logger.error(f"  - {issue}")
    if settings.is_production:
        sys.exit(1)  # 生产环境配置错误直接退出
    else:
        logger.warning("Continuing with configuration issues in development mode")
```

**技术细节**：
- 开发环境允许配置问题，便于调试
- 生产环境严格检查，避免带问题运行
- 详细记录所有配置问题

### 3.2 信号处理实现
```python
def setup_signal_handlers(orchestrator: ServiceOrchestrator):
    def signal_handler(signum, frame):
        logging.info(f"Received signal {signum}, initiating graceful shutdown...")
        asyncio.create_task(orchestrator.shutdown())
        sys.exit(0)
    
    signal.signal(signal.SIGINT, signal_handler)   # Ctrl+C
    signal.signal(signal.SIGTERM, signal_handler)  # kill 命令
```

**技术细节**：
- 使用标准库 `signal` 模块
- 在信号处理器中创建异步任务执行关闭
- 立即 `sys.exit(0)` 确保进程退出

**潜在问题**：
- `asyncio.create_task()` 在信号处理器中可能无法立即执行
- 应该使用 `asyncio.run_coroutine_threadsafe()` 或事件循环的 `call_soon_threadsafe()`

### 3.3 uvicorn 配置
```python
config = uvicorn.Config(
    app,
    host=settings.host,
    port=settings.port,
    reload=settings.reload and settings.is_development,  # 仅开发环境可重载
    workers=settings.workers if not settings.reload else 1,  # 重载时不支持多 worker
    log_level=settings.log_level.lower(),
    access_log=True,
    use_colors=True
)
```

**技术细节**：
- `reload` 和 `workers` 互斥，重载时强制单 worker
- 日志级别转换为小写（uvicorn 要求）
- 启用访问日志和颜色输出

### 3.4 异常处理边界
```python
try:
    # 主逻辑...
except KeyboardInterrupt:
    logger.info("Received keyboard interrupt, shutting down...")
except Exception as e:
    logger.error(f"Application failed to start: {e}", exc_info=True)
    sys.exit(1)
finally:
    # 清理
    if 'orchestrator' in locals():
        await orchestrator.shutdown()
    logger.info("Application shutdown complete")
```

**技术细节**：
- 区分键盘中断（正常关闭）和其他异常
- `exc_info=True` 记录完整堆栈
- `finally` 确保清理逻辑执行
- 检查 `'orchestrator' in locals()` 避免 NameError

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图
```
v1/src/main.py
├── sys → 路径配置、退出码、参数
├── os → 信号处理
├── asyncio → 异步运行时
├── logging → 日志记录
├── signal → 信号处理
├── pathlib.Path → 路径处理
├── src.config.settings → v1/src/config/settings.py
│   ├── get_settings()
│   └── validate_settings()
├── src.logger → v1/src/logger.py
│   └── setup_logging()
├── src.app → v1/src/app.py
│   └── create_app()
├── src.services.orchestrator → v1/src/services/orchestrator.py
│   └── ServiceOrchestrator
└── src.cli → v1/src/cli.py
    └── create_cli()
```

### 4.2 启动时序图
```
main.py
  │
  ├─→ sys.path.insert() ──→ 配置 Python 路径
  │
  ├─→ get_settings() ──→ v1/src/config/settings.py
  │
  ├─→ setup_logging() ──→ v1/src/logger.py
  │
  ├─→ validate_settings() ──→ 配置验证
  │
  ├─→ ServiceOrchestrator(settings) ──→ v1/src/services/orchestrator.py
  │
  ├─→ setup_signal_handlers() ──→ 信号注册
  │
  ├─→ orchestrator.initialize() ──→ 服务初始化
  │
  ├─→ create_app(settings, orchestrator) ──→ v1/src/app.py
  │
  └─→ 分支:
      ├─→ CLI 模式 ──→ create_cli().run()
      └─→ Server 模式 ──→ uvicorn.Server().serve()
```

### 4.3 调用关系
| 调用方 | 被调用函数 | 场景 |
|--------|-----------|------|
| 直接运行 | `run()` → `main()` | `python main.py` |
| 包入口 | `run()` → `main()` | `wifi-densepose` 命令 |
| 信号触发 | `signal_handler()` | Ctrl+C / kill |
| 模块导入 | 无 | 仅定义函数 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖
| 依赖 | 用途 |
|------|------|
| `sys` | 路径配置、退出码、命令行参数 |
| `os` | 信号处理（通过 `signal` 模块） |
| `asyncio` | 异步运行时 |
| `logging` | 日志记录 |
| `signal` | 信号注册 |
| `pathlib` | 路径处理 |

### 5.2 条件导入依赖
| 依赖 | 用途 | 导入位置 |
|------|------|----------|
| `uvicorn` | ASGI 服务器 | Server 模式分支（行 78） |

### 5.3 内部模块依赖
- **settings**：配置加载和验证
- **logger**：日志系统初始化
- **app**：FastAPI 应用创建
- **orchestrator**：服务生命周期管理
- **cli**：命令行接口

### 5.4 外部交互
- **操作系统**：信号注册、进程退出
- **uvicorn**：ASGI 服务器运行
- **文件系统**：通过各模块间接交互

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：信号处理器中的异步操作
**描述**：当前信号处理器直接使用 `asyncio.create_task()`，这在某些情况下可能不安全。

**代码**：
```python
def signal_handler(signum, frame):
    asyncio.create_task(orchestrator.shutdown())  # 可能不安全
    sys.exit(0)
```

**问题**：
- 信号处理器在主线程外执行
- `create_task()` 需要事件循环在运行
- 可能导致 `RuntimeError`

**建议修复**：
```python
def setup_signal_handlers(orchestrator: ServiceOrchestrator, loop: asyncio.AbstractEventLoop):
    def signal_handler(signum, frame):
        logging.info(f"Received signal {signum}")
        # 使用 call_soon_threadsafe 安全调度
        loop.call_soon_threadsafe(
            lambda: asyncio.create_task(orchestrator.shutdown())
        )
        sys.exit(0)
    
    signal.signal(signal.SIGINT, signal_handler)
    signal.signal(signal.SIGTERM, signal_handler)
```

#### 风险 2：CLI 模式未完整实现
**描述**：代码中有 CLI 模式分支，但 `cli.run()` 方法可能不存在。

**代码**：
```python
if len(sys.argv) > 1:
    cli = create_cli(orchestrator)
    await cli.run(sys.argv[1:])  # Click 的 Group 没有 run 方法
```

**问题**：
- Click 的 `Group` 对象没有 `run()` 方法
- 应该使用 `cli(sys.argv[1:])` 或 `cli.main()`

#### 风险 3：重复关闭风险
**描述**：`finally` 块中关闭 orchestrator，但信号处理器也会关闭。

**代码**：
```python
finally:
    if 'orchestrator' in locals():
        await orchestrator.shutdown()  # 可能重复关闭
```

**问题**：
- 信号处理器触发 `sys.exit(0)` 会抛出 `SystemExit`
- `finally` 块执行时 orchestrator 可能已关闭

#### 风险 4：uvicorn 重载模式配置
**描述**：重载模式下强制单 worker，但配置可能不一致。

**代码**：
```python
reload=settings.reload and settings.is_development,
workers=settings.workers if not settings.reload else 1,
```

**问题**：
- 如果 `settings.workers > 1` 且 `reload=True`，实际只使用 1 个 worker
- 用户可能困惑为什么配置未生效

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 配置验证失败（生产） | 记录错误并 `sys.exit(1)` |
| 配置验证失败（开发） | 记录警告并继续启动 |
| 服务初始化失败 | 抛出异常，进入 `finally` 清理 |
| 信号触发关闭 | 调用 `orchestrator.shutdown()` 后退出 |
| 键盘中断 | 记录信息，正常退出 |
| 未预期异常 | 记录堆栈，返回退出码 1 |
| 无命令行参数 | 启动 uvicorn 服务器 |
| 有命令行参数 | 尝试 CLI 模式（当前实现有问题） |

### 6.3 改进建议

#### 建议 1：修复信号处理
```python
async def main():
    loop = asyncio.get_running_loop()
    
    # 获取事件循环后设置信号处理器
    orchestrator = ServiceOrchestrator(settings)
    setup_signal_handlers(orchestrator, loop)
    
    ...

def setup_signal_handlers(orchestrator: ServiceOrchestrator, loop: asyncio.AbstractEventLoop):
    def signal_handler(signum, frame):
        logging.info(f"Received signal {signum}")
        # 安全地调度关闭协程
        asyncio.run_coroutine_threadsafe(orchestrator.shutdown(), loop)
        sys.exit(0)
    
    for sig in (signal.SIGINT, signal.SIGTERM):
        signal.signal(sig, signal_handler)
```

#### 建议 2：修复 CLI 调用
```python
# 当前（有问题）
cli = create_cli(orchestrator)
await cli.run(sys.argv[1:])

# 建议修复
from src.cli import cli as cli_group
cli_group(sys.argv[1:])  # Click 的标准调用方式
```

#### 建议 3：添加启动超时
```python
async def main():
    try:
        # 服务初始化添加超时
        await asyncio.wait_for(
            orchestrator.initialize(),
            timeout=30.0
        )
    except asyncio.TimeoutError:
        logger.error("Service initialization timeout")
        sys.exit(1)
```

#### 建议 4：完善关闭流程
```python
async def main():
    orchestrator = None
    try:
        orchestrator = ServiceOrchestrator(settings)
        ...
    finally:
        if orchestrator and not orchestrator._shutting_down:
            await orchestrator.shutdown()
```

#### 建议 5：添加启动健康检查
```python
async def main():
    # 服务启动后执行健康检查
    await orchestrator.initialize()
    await orchestrator.start()
    
    # 等待服务就绪
    healthy = await asyncio.wait_for(
        wait_for_healthy(orchestrator),
        timeout=10.0
    )
    if not healthy:
        logger.error("Service failed health check")
        sys.exit(1)
```

#### 建议 6：支持配置文件热重载
```python
async def main():
    settings = get_settings()
    
    # 监听配置文件变化
    if settings.is_development:
        setup_config_watching(settings, on_config_change)

def on_config_change(new_settings):
    logger.info("Configuration changed, reloading...")
    # 部分配置支持热重载
    reload_logging_config(new_settings)
```

### 6.4 测试建议
1. **启动流程测试**：验证各阶段执行顺序
2. **信号处理测试**：验证 SIGINT/SIGTERM 正确处理
3. **配置验证测试**：验证各种配置错误的处理
4. **异常恢复测试**：验证启动失败时的清理
5. **双模式测试**：验证服务器模式和 CLI 模式切换
6. **并发启动测试**：验证多 worker 启动行为

---

## 7. 总结

`v1/src/main.py` 是 WiFi-DensePose 的入口点，负责协调整个应用的启动流程。其设计亮点包括：

1. **清晰的启动时序**：配置 → 日志 → 验证 → 服务 → 应用 → 运行
2. **双模式支持**：既可作为服务器，也可作为 CLI 工具
3. **优雅关闭**：信号处理确保资源正确释放

主要问题和改进方向：
- 修复信号处理器中的异步操作安全性
- 修复 CLI 模式调用方式
- 添加启动超时和健康检查
- 防止重复关闭
