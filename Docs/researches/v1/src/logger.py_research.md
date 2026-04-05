# v1/src/logger.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`v1/src/logger.py` 是 WiFi-DensePose API 的日志系统核心模块，承担以下核心职责：

- **日志配置初始化**：根据 Settings 配置结构化日志系统
- **格式化器实现**：提供彩色控制台和结构化 JSON 两种格式
- **请求上下文追踪**：通过 ContextVar 实现请求级别的日志追踪
- **装饰器工具**：提供函数调用日志记录装饰器
- **第三方库日志控制**：统一管理依赖库的日志级别

### 1.2 使用场景
1. **应用启动**：`setup_logging(settings)` 初始化整个日志系统
2. **模块日志获取**：`get_logger(__name__)` 获取模块级日志记录器
3. **请求追踪**：`set_request_context(request_id, user_id)` 设置请求上下文
4. **函数调用追踪**：`@log_function_call` 装饰器自动记录函数调用
5. **类混入**：`LoggerMixin` 为类提供日志能力

---

## 2. 功能点目的

### 2.1 彩色格式化器 (行 17-36)
```python
class ColoredFormatter(logging.Formatter):
    """Colored log formatter for console output."""
    
    COLORS = {
        'DEBUG': '\033[36m',      # Cyan
        'INFO': '\033[32m',       # Green
        'WARNING': '\033[33m',    # Yellow
        'ERROR': '\033[31m',      # Red
        'CRITICAL': '\033[35m',   # Magenta
        'RESET': '\033[0m'
    }
```

**目的**：
- 在终端中通过颜色快速区分日志级别
- 提升开发调试体验
- ANSI 颜色码兼容大多数现代终端

### 2.2 结构化 JSON 格式化器 (行 39-69)
```python
class StructuredFormatter(logging.Formatter):
    """Structured JSON formatter for log files."""
    
    def format(self, record):
        log_entry = {
            'timestamp': datetime.utcnow().isoformat(),
            'level': record.levelname,
            'logger': record.name,
            'message': record.getMessage(),
            'module': record.module,
            'function': record.funcName,
            'line': record.lineno,
        }
        if record.exc_info:
            log_entry['exception'] = self.formatException(record.exc_info)
        return json.dumps(log_entry)
```

**目的**：
- 生成机器可解析的 JSON 格式日志
- 便于日志聚合和分析（如 ELK、Splunk）
- 包含完整的上下文信息（模块、函数、行号）

### 2.3 请求上下文过滤器 (行 72-91)
```python
class RequestContextFilter(logging.Filter):
    """Filter to add request context to log records."""
    
    def filter(self, record):
        try:
            import contextvars
            request_id = contextvars.ContextVar('request_id', default=None).get()
            user_id = contextvars.ContextVar('user_id', default=None).get()
            
            if request_id:
                record.request_id = request_id
            if user_id:
                record.user_id = user_id
        except (ImportError, LookupError):
            pass
        return True
```

**目的**：
- 将请求 ID 和用户 ID 注入每条日志记录
- 实现分布式追踪的基础能力
- 使用 ContextVar 实现线程/协程安全的上下文传递

### 2.4 日志配置构建 (行 122-217)
```python
def build_logging_config(settings: Settings) -> Dict[str, Any]:
    """Build logging configuration dictionary."""
    config = {
        'version': 1,
        'disable_existing_loggers': False,
        'formatters': {
            'console': {'()': ColoredFormatter, ...},
            'file': {...},
            'structured': {'()': StructuredFormatter}
        },
        'handlers': {...},
        'loggers': {...}
    }
```

**目的**：
- 构建符合 `logging.config.dictConfig` 标准的配置字典
- 支持控制台、文件、结构化三种输出方式
- 为不同模块配置不同的日志级别

### 2.5 函数调用装饰器 (行 258-295)
```python
def log_function_call(func):
    """Decorator to log function calls."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        logger = logging.getLogger(func.__module__)
        logger.debug(f"Calling {func.__name__} with args={args}, kwargs={kwargs}")
        try:
            result = func(*args, **kwargs)
            logger.debug(f"{func.__name__} completed successfully")
            return result
        except Exception as e:
            logger.error(f"{func.__name__} failed with error: {e}")
            raise
    return wrapper
```

**目的**：
- 自动记录函数入口、出口和异常
- 支持同步和异步函数
- 保留原始函数的元数据（`@functools.wraps`）

---

## 3. 具体技术实现

### 3.1 日志配置初始化流程
```python
def setup_logging(settings: Settings) -> None:
    # 1. 创建日志目录
    if settings.log_file:
        log_path = Path(settings.log_file)
        log_path.parent.mkdir(parents=True, exist_ok=True)
    
    # 2. 构建配置字典
    config = build_logging_config(settings)
    
    # 3. 应用配置
    logging.config.dictConfig(config)
    
    # 4. 设置根日志级别
    root_logger = logging.getLogger()
    root_logger.setLevel(settings.log_level)
    
    # 5. 添加请求上下文过滤器
    request_filter = RequestContextFilter()
    for handler in root_logger.handlers:
        handler.addFilter(request_filter)
```

### 3.2 文件日志轮转配置
```python
if settings.log_file:
    config['handlers']['file'] = {
        'class': 'logging.handlers.RotatingFileHandler',
        'level': settings.log_level,
        'formatter': 'file',
        'filename': settings.log_file,
        'maxBytes': settings.log_max_size,  # 默认 10MB
        'backupCount': settings.log_backup_count,  # 默认 5 个备份
        'encoding': 'utf-8'
    }
    
    # 结构化日志文件
    structured_log_file = str(Path(settings.log_file).with_suffix('.json'))
    config['handlers']['structured'] = {
        'class': 'logging.handlers.RotatingFileHandler',
        'formatter': 'structured',
        'filename': structured_log_file,
        ...
    }
```

**技术细节**：
- `RotatingFileHandler` 自动轮转，防止日志文件无限增长
- 结构化日志使用 `.json` 后缀，与文本日志分离
- UTF-8 编码支持国际化内容

### 3.3 请求上下文实现
```python
def setup_request_logging():
    """Setup request-specific logging context."""
    import contextvars
    import uuid
    
    # 创建上下文变量
    request_id_var = contextvars.ContextVar('request_id')
    user_id_var = contextvars.ContextVar('user_id')
    
    def set_request_context(request_id: Optional[str] = None, user_id: Optional[str] = None):
        if request_id is None:
            request_id = str(uuid.uuid4())
        request_id_var.set(request_id)
        if user_id:
            user_id_var.set(user_id)
    
    def get_request_context():
        try:
            return {
                'request_id': request_id_var.get(),
                'user_id': user_id_var.get(None)
            }
        except LookupError:
            return {}
    
    return set_request_context, get_request_context

# 模块级别导出
set_request_context, get_request_context = setup_request_logging()
```

**技术细节**：
- 使用 `contextvars` 实现协程安全的上下文存储
- 自动生成 UUID 作为默认请求 ID
- `get(None)` 提供默认值避免 `LookupError`

### 3.4 第三方库日志级别配置
```python
def configure_third_party_loggers(settings: Settings) -> None:
    if settings.is_production:
        logging.getLogger('urllib3').setLevel(logging.WARNING)
        logging.getLogger('requests').setLevel(logging.WARNING)
        logging.getLogger('asyncio').setLevel(logging.WARNING)
        logging.getLogger('multipart').setLevel(logging.WARNING)
    
    # SQLAlchemy 日志配置
    if settings.debug and settings.is_development:
        logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)
        logging.getLogger('sqlalchemy.pool').setLevel(logging.DEBUG)
    else:
        logging.getLogger('sqlalchemy').setLevel(logging.WARNING)
```

**技术细节**：
- 生产环境抑制 verbose 的第三方库日志
- 开发环境可启用 SQL 语句日志用于调试
- 统一配置避免日志噪音

### 3.5 LoggerMixin 实现
```python
class LoggerMixin:
    """Mixin class to add logging capabilities to any class."""
    
    @property
    def logger(self) -> logging.Logger:
        """Get logger for this class."""
        return logging.getLogger(
            f"{self.__class__.__module__}.{self.__class__.__name__}"
        )
```

**使用示例**：
```python
class MyService(LoggerMixin):
    def do_something(self):
        self.logger.info("Doing something")
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图
```
v1/src/logger.py
├── logging → 标准日志库
├── logging.config → 配置支持
├── logging.handlers → 轮转文件处理器
├── sys → 标准输出
├── os → 环境相关
├── pathlib.Path → 路径处理
├── datetime.datetime → 时间戳
├── src.config.settings → v1/src/config/settings.py
│   └── Settings 配置类
└── functools → 装饰器包装
```

### 4.2 日志数据流
```
应用程序代码
    ↓
logging.getLogger(name) → Logger 实例
    ↓
RequestContextFilter → 添加上下文
    ↓
Handler
    ├── StreamHandler + ColoredFormatter → 控制台（彩色）
    ├── RotatingFileHandler + Formatter → 文件（文本）
    └── RotatingFileHandler + StructuredFormatter → 文件（JSON）
```

### 4.3 配置结构
```python
logging.config.dictConfig({
    'version': 1,
    'formatters': {
        'console': ColoredFormatter,      # 终端彩色输出
        'file': standard Formatter,       # 文件文本输出
        'structured': StructuredFormatter # 文件 JSON 输出
    },
    'handlers': {
        'console': StreamHandler,
        'file': RotatingFileHandler,      # 可选
        'structured': RotatingFileHandler # 可选
    },
    'loggers': {
        '': {  # Root logger
            'handlers': ['console', 'file', 'structured']
        },
        'src': {  # 应用日志
            'level': settings.log_level
        },
        'uvicorn': {'level': 'INFO'},
        'fastapi': {'level': 'INFO'},
        'sqlalchemy': {'level': 'WARNING'}
    }
})
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖
| 依赖 | 用途 |
|------|------|
| `logging` | 标准日志框架 |
| `logging.config` | 字典配置支持 |
| `logging.handlers` | 文件轮转处理器 |
| `sys` | 标准输出流 |
| `datetime` | ISO 格式时间戳 |
| `json` | 结构化日志序列化 |
| `contextvars` | 请求上下文存储 |
| `uuid` | 请求 ID 生成 |
| `functools` | 装饰器包装 |

### 5.2 内部模块依赖
- **settings 模块**：获取日志级别、文件路径等配置

### 5.3 外部交互
- **文件系统**：创建日志目录，写入日志文件
- **控制台**：输出彩色日志到 stdout/stderr
- **ContextVar**：与异步框架（FastAPI/Starlette）集成

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：ContextVar 兼容性
**描述**：`contextvars` 是 Python 3.7+ 特性，代码中已处理导入失败：
```python
try:
    import contextvars
    request_id = contextvars.ContextVar(...).get()
except (ImportError, LookupError):
    pass
```

**问题**：Python 3.6 及以下版本无法使用请求追踪功能

#### 风险 2：颜色代码兼容性
**描述**：ANSI 颜色代码在某些终端（Windows CMD、某些 CI 环境）可能显示为乱码。

**代码**：
```python
COLORS = {
    'DEBUG': '\033[36m',  # ANSI 转义序列
    ...
}
```

#### 风险 3：日志文件权限
**描述**：`setup_logging` 在配置阶段创建目录，但文件写入权限问题可能在首次记录时才发现。

#### 风险 4：循环日志配置
**描述**：如果某个模块在导入时记录日志，而日志配置尚未完成，可能导致：
- 使用默认配置
- 日志丢失
- 重复配置警告

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| 无日志文件配置 | 仅启用控制台处理器 |
| 日志目录已存在 | `exist_ok=True` 静默处理 |
| 日志目录创建失败 | 抛出 `OSError` |
| 上下文变量未设置 | `RequestContextFilter` 静默跳过 |
| 重复调用 `setup_logging` | `dictConfig` 重新应用配置 |
| 结构化日志字段冲突 | 额外字段被过滤或覆盖 |

### 6.3 改进建议

#### 建议 1：Windows 颜色支持
```python
class ColoredFormatter(logging.Formatter):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Windows 启用 ANSI 支持
        if sys.platform == 'win32':
            import ctypes
            kernel32 = ctypes.windll.kernel32
            kernel32.SetConsoleMode(kernel32.GetStdHandle(-11), 7)
```

#### 建议 2：异步日志处理器
```python
# 当前：同步文件写入可能阻塞事件循环
# 建议：使用 QueueHandler 实现异步日志

import logging.handlers

def setup_async_logging(settings: Settings):
    queue = asyncio.Queue()
    queue_handler = logging.handlers.QueueHandler(queue)
    
    # 在单独线程中处理日志写入
    listener = logging.handlers.QueueListener(
        queue, *handlers, respect_handler_level=True
    )
    listener.start()
```

#### 建议 3：日志采样
```python
class SamplingFilter(logging.Filter):
    """高频日志采样，减少日志量"""
    
    def __init__(self, sample_rate=0.1):
        self.sample_rate = sample_rate
        self.counter = 0
    
    def filter(self, record):
        self.counter += 1
        return (self.counter % int(1/self.sample_rate)) == 0
```

#### 建议 4：敏感信息脱敏
```python
class SensitiveDataFilter(logging.Filter):
    """自动脱敏敏感信息"""
    
    SENSITIVE_PATTERNS = [
        (r'password[=:]\s*\S+', 'password=***'),
        (r'token[=:]\s*\S+', 'token=***'),
    ]
    
    def filter(self, record):
        message = record.getMessage()
        for pattern, replacement in self.SENSITIVE_PATTERNS:
            message = re.sub(pattern, replacement, message)
        record.msg = message
        return True
```

#### 建议 5：结构化日志增强
```python
class StructuredFormatter(logging.Formatter):
    def format(self, record):
        log_entry = {
            # 现有字段...
            'timestamp': datetime.utcnow().isoformat(),
            'level': record.levelname,
            # 新增字段
            'service': 'wifi-densepose',
            'version': os.getenv('APP_VERSION', 'unknown'),
            'environment': os.getenv('APP_ENV', 'development'),
            'thread': record.thread,
            'process': record.process,
        }
        
        # 添加自定义属性
        if hasattr(record, 'request_id'):
            log_entry['trace_id'] = record.request_id
        
        return json.dumps(log_entry, default=str)
```

#### 建议 6：日志配置热重载
```python
class ConfigurableLogging:
    def watch_config_changes(self, settings_file):
        """监听配置文件变化，热重载日志配置"""
        import watchdog
        
        class ConfigHandler(watchdog.events.FileSystemEventHandler):
            def on_modified(self, event):
                if event.src_path == settings_file:
                    new_settings = load_settings(settings_file)
                    setup_logging(new_settings)
        
        observer = watchdog.Observer()
        observer.schedule(ConfigHandler(), path=dirname(settings_file))
        observer.start()
```

### 6.4 测试建议
1. **格式化器测试**：验证彩色和 JSON 格式输出正确
2. **上下文测试**：验证请求 ID 正确传递到日志记录
3. **装饰器测试**：验证函数调用日志记录完整
4. **配置测试**：验证不同配置组合下的处理器设置
5. **性能测试**：验证高并发日志写入性能
6. **边界测试**：验证日志轮转和文件权限处理

---

## 7. 总结

`v1/src/logger.py` 是 WiFi-DensePose 的日志基础设施，提供了现代化、结构化的日志解决方案。其设计亮点包括：

1. **多格式输出**：彩色控制台 + 文本文件 + JSON 文件
2. **请求追踪**：基于 ContextVar 的分布式追踪基础
3. **自动轮转**：防止日志文件无限增长
4. **装饰器支持**：便捷的函数调用追踪

主要改进方向：
- Windows 颜色支持
- 异步日志处理器
- 敏感信息自动脱敏
- 日志采样减少量
