# v1/src/cli.py 深度研究文档

## 场景与职责

`v1/src/cli.py` 是 WiFi-DensePose API 的命令行接口（CLI）实现，基于 Click 框架构建。它提供：

1. **服务器生命周期管理**：启动、停止、状态查询命令
2. **数据库管理**：初始化、迁移、回滚操作
3. **后台任务管理**：清理、监控、备份任务控制
4. **配置管理**：查看、验证、故障转移状态检查
5. **版本信息**：应用版本和系统信息展示

该文件是用户与系统交互的主要入口，封装了复杂的异步操作，提供同步的 CLI 体验。

## 功能点目的

### 1. 全局 CLI 配置（cli 组）
根命令组，提供全局选项：
- `--config, -c`：指定配置文件路径
- `--verbose, -v`：启用详细日志
- `--debug`：启用调试模式

### 2. 服务器管理命令

#### start 命令
启动 API 服务器：
- `--host`：绑定主机（默认 0.0.0.0）
- `--port`：绑定端口（默认 8000）
- `--workers`：工作进程数（默认 1）
- `--reload`：开发模式自动重载
- `--daemon, -d`：后台守护进程模式

#### stop 命令
停止 API 服务器：
- `--force, -f`：强制停止（SIGKILL）
- `--timeout`：优雅关闭超时时间（默认 30 秒）

#### status 命令
查询服务器状态：
- `--format`：输出格式（text/json）
- `--detailed`：显示详细信息

### 3. 数据库管理命令组（db）

#### db init
初始化数据库：
- 创建数据库表结构
- 运行 Alembic 迁移（如果存在 alembic.ini）
- 支持 `--url` 覆盖配置中的数据库 URL

#### db migrate
运行数据库迁移：
- `--revision`：目标版本（默认 head）

#### db rollback
回滚数据库迁移：
- `--steps`：回退步数（默认 1）

### 4. 后台任务管理命令组（tasks）

#### tasks run
运行后台任务：
- `--task`：指定任务类型（cleanup/monitoring/backup）
- 不指定则运行所有任务

#### tasks status
查看后台任务状态：
- 输出 JSON 格式的任务统计信息

### 5. 配置管理命令组（config）

#### config show
显示当前配置：
- 排除敏感信息（密码、密钥等）
- 输出 JSON 格式

#### config validate
验证配置：
- 测试数据库连接
- 测试 Redis 连接
- 验证目录权限

#### config failsafe
查看故障转移状态：
- 数据库故障转移状态（SQLite 回退）
- Redis 可用性状态
- 整体系统健康状态

### 6. version 命令
显示版本信息：
- 应用版本
- 环境信息
- Python 版本

## 具体技术实现

### 关键流程

#### 1. CLI 初始化流程
```python
# 1. 加载默认配置
settings = get_settings()

# 2. 设置日志
setup_logging(settings)
logger = get_logger(__name__)

# 3. 定义命令组
@click.group()
@click.option('--config', '-c', ...)
@click.option('--verbose', '-v', ...)
@click.option('--debug', ...)
@click.pass_context
def cli(ctx, config, verbose, debug):
    ctx.ensure_object(dict)
    ctx.obj['config_file'] = config
    ctx.obj['verbose'] = verbose
    ctx.obj['debug'] = debug
    
    # 动态调整日志级别
    if debug:
        logging.getLogger().setLevel(logging.DEBUG)
    elif verbose:
        logging.getLogger().setLevel(logging.INFO)
```

#### 2. 配置加载流程
```python
def get_settings_with_config(config_file: Optional[str] = None):
    """获取配置，支持配置文件覆盖"""
    if config_file:
        return load_settings_from_file(config_file)
    else:
        return get_settings()

# 在命令中使用
@cli.command()
@click.pass_context
def start(ctx, ...):
    settings = get_settings_with_config(ctx.obj.get('config_file'))
    # ...
```

#### 3. 异步命令执行模式
```python
@cli.command()
@click.pass_context
def start(ctx, ...):
    try:
        settings = get_settings_with_config(ctx.obj.get('config_file'))
        
        # Click 是同步的，需要包装异步函数
        asyncio.run(start_command(
            settings=settings,
            host=host,
            port=port,
            ...
        ))
    except KeyboardInterrupt:
        logger.info("Received interrupt signal, shutting down...")
        sys.exit(0)
    except Exception as e:
        logger.error(f"Failed to start server: {e}")
        sys.exit(1)
```

#### 4. 数据库初始化流程
```python
@db.command()
@click.pass_context
def init(ctx, url: Optional[str]):
    # 1. 获取配置
    settings = get_settings_with_config(ctx.obj.get('config_file'))
    if url:
        settings.database_url = url
    
    # 2. 初始化数据库
    db_manager = get_database_manager(settings)
    
    async def init_db():
        await db_manager.initialize()
    
    asyncio.run(init_db())
    
    # 3. 运行迁移
    if os.path.exists("alembic.ini"):
        alembic_cfg = Config("alembic.ini")
        alembic_cfg.set_main_option("sqlalchemy.url", settings.get_database_url())
        command.upgrade(alembic_cfg, "head")
```

#### 5. 配置验证流程
```python
@config.command()
@click.pass_context
def validate(ctx):
    settings = get_settings_with_config(ctx.obj.get('config_file'))
    
    async def validate_config():
        # 1. 验证数据库连接
        db_manager = get_database_manager(settings)
        await db_manager.test_connection()
        
        # 2. 验证 Redis 连接
        redis_url = settings.get_redis_url()
        if redis_url:
            redis_client = redis.from_url(redis_url)
            await redis_client.ping()
        
        # 3. 验证目录
        for name, directory in directories:
            path = Path(directory)
            if not path.exists():
                path.mkdir(parents=True, exist_ok=True)
    
    result = asyncio.run(validate_config())
    if not result:
        sys.exit(1)
```

### 数据结构

**CLI 上下文对象结构**：
```python
{
    'config_file': Optional[str],  # --config 指定的配置文件路径
    'verbose': bool,               # --verbose 标志
    'debug': bool                  # --debug 标志
}
```

**配置验证结果结构**：
```python
{
    "app_name": str,
    "version": str,
    "environment": str,
    "debug": bool,
    "host": str,
    "port": int,
    "api_prefix": str,
    "features": {
        "authentication": bool,
        "rate_limiting": bool,
        "websockets": bool,
        "historical_data": bool,
        "real_time_processing": bool,
        "cors": bool
    }
}
```

**故障转移状态结构**：
```python
{
    "database": {
        "failsafe_enabled": bool,
        "using_sqlite_fallback": bool,
        "sqlite_fallback_path": str,
        "primary_database_url": Optional[str]
    },
    "redis": {
        "failsafe_enabled": bool,
        "redis_enabled": bool,
        "redis_required": bool,
        "redis_available": bool,
        "redis_url": Optional[str]
    },
    "overall_status": str  # "healthy" | "degraded"
}
```

## 关键代码路径与文件引用

### 导入依赖
```
v1/src/cli.py
├── src.config.settings → get_settings, load_settings_from_file
├── src.logger → setup_logging, get_logger
├── src.commands.start → start_command
├── src.commands.stop → stop_command
├── src.commands.status → status_command
├── src.database.connection → get_database_manager
├── src.tasks.cleanup → get_cleanup_manager
├── src.tasks.monitoring → get_monitoring_manager
└── src.tasks.backup → get_backup_manager
```

### 命令调用链
```
cli (入口)
├── start
│     └── asyncio.run(start_command(...))
│           └── src/commands/start.py
├── stop
│     └── asyncio.run(stop_command(...))
│           └── src/commands/stop.py
├── status
│     └── asyncio.run(status_command(...))
│           └── src/commands/status.py
├── db
│     ├── init → db_manager.initialize() + alembic
│     ├── migrate → alembic upgrade
│     └── rollback → alembic downgrade
├── tasks
│     ├── run → cleanup/monitoring/backup managers
│     └── status → get_stats() from managers
└── config
      ├── show → settings dict
      ├── validate → connection tests
      └── failsafe → db_manager.is_using_sqlite_fallback()
```

### 被调用场景
1. **直接执行**：`python -m src.cli`
2. **入口点调用**：`wifi-densepose`（通过 setup.py entry_points）
3. **开发调试**：`python src/cli.py start --debug`

## 依赖与外部交互

### 内部依赖
| 模块 | 用途 | 命令 |
|------|------|------|
| src.commands.start | 服务器启动逻辑 | start |
| src.commands.stop | 服务器停止逻辑 | stop |
| src.commands.status | 状态查询逻辑 | status |
| src.database.connection | 数据库管理 | db init |
| src.tasks.cleanup | 清理任务 | tasks run |
| src.tasks.monitoring | 监控任务 | tasks run |
| src.tasks.backup | 备份任务 | tasks run |

### 外部库
| 库 | 用途 | 版本要求 |
|----|------|----------|
| click | CLI 框架 | >=8.0 |
| asyncio | 异步执行 | 标准库 |
| alembic | 数据库迁移 | >=1.7 |
| redis | Redis 客户端 | >=4.0 |

### 配置文件交互
| 文件 | 用途 | 命令 |
|------|------|------|
| .env | 环境变量配置 | 全局 |
| alembic.ini | 迁移配置 | db init/migrate/rollback |
| 自定义配置 | --config 指定 | 全局 |

## 风险、边界与改进建议

### 风险点

1. **异步/同步混合风险**
   ```python
   # 当前：每个命令都使用 asyncio.run()
   asyncio.run(start_command(...))
   
   # 风险：嵌套事件循环会报错
   # 如果 start_command 内部再调用 asyncio.run() 会失败
   ```
   **建议**：统一使用单个事件循环

2. **配置加载时序问题**
   ```python
   # 模块级加载配置
   settings = get_settings()
   setup_logging(settings)  # 在导入时执行
   
   # 问题：--config 选项在命令执行时才处理
   # 日志配置可能使用了错误的配置
   ```

3. **数据库迁移耦合**
   ```python
   # db init 命令硬编码 alembic.ini 路径
   alembic_ini_path = "alembic.ini"
   ```

4. **异常处理不一致**
   ```python
   # 某些命令捕获所有异常
   except Exception as e:
       logger.error(f"Failed: {e}")
       sys.exit(1)
   
   # 某些命令只捕获特定异常
   except KeyboardInterrupt:
       ...
   ```

### 边界条件

1. **配置文件不存在**
   ```python
   @click.option('--config', '-c', type=click.Path(exists=True))
   # Click 会自动验证文件存在性
   ```

2. **数据库 URL 未配置**
   ```python
   # db init 命令需要处理 database_url 为 None 的情况
   if url:
       settings.database_url = url
   # 如果 settings.database_url 仍为 None，会失败
   ```

3. **后台任务管理器未初始化**
   ```python
   # tasks status 命令
   cleanup_manager = get_cleanup_manager(settings)
   # 如果管理器初始化失败，会抛出异常
   ```

4. **信号处理**
   ```python
   # start 命令中
   except KeyboardInterrupt:
       logger.info("Received interrupt signal, shutting down...")
       sys.exit(0)
   # 但子进程可能仍在运行
   ```

### 改进建议

1. **统一事件循环管理**
   ```python
   def async_command(func):
       """装饰器：统一处理异步命令"""
       @functools.wraps(func)
       def wrapper(*args, **kwargs):
           try:
               return asyncio.run(func(*args, **kwargs))
           except KeyboardInterrupt:
               click.echo("\nOperation cancelled")
               sys.exit(130)
           except Exception as e:
               logger.error(f"Command failed: {e}")
               sys.exit(1)
       return wrapper
   
   @cli.command()
   @async_command
   async def start(...):
       # 直接写异步代码
       await start_command(...)
   ```

2. **延迟日志初始化**
   ```python
   # 避免模块级配置加载
   _logger = None
   
   def get_logger():
       global _logger
       if _logger is None:
           # 在第一次使用时初始化
           settings = get_settings_with_config(...)
           setup_logging(settings)
           _logger = logging.getLogger(__name__)
       return _logger
   ```

3. **增强配置验证**
   ```python
   @config.command()
   def validate():
       """增强版配置验证"""
       issues = []
       
       # 验证必需配置项
       required_settings = ['secret_key', 'database_url']
       for setting in required_settings:
           if not getattr(settings, setting):
               issues.append(f"Missing required setting: {setting}")
       
       # 验证端口范围
       if not (1 <= settings.port <= 65535):
           issues.append(f"Invalid port: {settings.port}")
       
       # 验证路径可写
       for path_name in ['log_directory', 'data_storage_path']:
           path = Path(getattr(settings, path_name))
           if not os.access(path.parent, os.W_OK):
               issues.append(f"Path not writable: {path}")
       
       if issues:
           for issue in issues:
               click.echo(f"❌ {issue}", err=True)
           sys.exit(1)
       else:
           click.echo("✅ All configuration checks passed")
   ```

4. **交互式命令支持**
   ```python
   @db.command()
   @click.option('--yes', '-y', is_flag=True, help='Skip confirmation')
   def reset(yes: bool):
       """重置数据库（危险操作）"""
       if not yes:
           click.confirm(
               "This will DELETE ALL DATA. Are you sure?",
               abort=True
           )
       # 执行重置...
   ```

5. **命令补全支持**
   ```python
   # 添加 shell 补全支持
   @cli.command()
   def shell_complete():
       """Generate shell completion script"""
       # 输出 bash/zsh/fish 补全脚本
   ```

6. **进度显示**
   ```python
   @db.command()
   def migrate():
       """带进度显示的数据库迁移"""
       with click.progressbar(length=100, label='Migrating') as bar:
           for revision in get_revisions():
               apply_revision(revision)
               bar.update(1)
   ```

7. **命令分组优化**
   ```python
   # 添加更多实用的命令组
   @cli.group()
   def logs():
       """Log management commands"""
       pass
   
   @logs.command()
   @click.option('--follow', '-f', is_flag=True)
   def view(follow: bool):
       """View application logs"""
       # 类似 tail -f 的功能
   
   @logs.command()
   def rotate():
       """Manually rotate log files"""
       # 触发日志轮转
   ```
