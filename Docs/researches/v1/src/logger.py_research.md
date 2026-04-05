# v1/src/logger.py 深度研究文档

## 场景与职责

`v1/src/logger.py` 是 WiFi-DensePose API 的日志系统核心模块，提供了全面的日志记录、格式化和上下文管理功能。其主要职责包括：

1. **日志格式化**：支持彩色控制台输出和结构化 JSON 日志
2. **请求上下文跟踪**：通过 contextvars 实现请求级别的日志关联
3. **日志配置管理**：基于 Settings 的灵活日志配置
4. **装饰器工具**：提供函数调用日志记录装饰器
5. **第三方库日志控制**：统一管理依赖库的日志级别

该模块是应用可观测性的基础，支持开发调试和生产环境监控。

## 功能点目的

### 1. 彩色格式化器（ColoredFormatter）
为控制台输出添加 ANSI 颜色编码：
- DEBUG：青色（Cyan）
- INFO：绿色（Green）
- WARNING：黄色（Yellow）
- ERROR：红色（Red）
- CRITICAL：洋红色（Magenta）

### 2. 结构化格式化器（StructuredFormatter）
生成 JSON 格式的结构化日志，便于日志聚合和分析：
```json
{
  "timestamp": "2024-01-15T10:30:00",
  "level": "INFO",
  "logger": "src.services.orchestrator",
  "message": "Service started",
  "module": "orchestrator",
  "function": "start",
  "line": 120,
  "exception": null
}
```

### 3. 请求上下文过滤器（RequestContextFilter）
通过 contextvars 自动添加请求上下文到日志记录：
- `request_id`：唯一请求标识
- `user_id`：当前用户标识

### 4. 日志配置设置（setup_logging）
基于 Settings 配置日志系统：
- 创建日志目录
- 构建日志配置字典
- 应用 dictConfig
- 为所有处理器添加请求上下文过滤器

### 5. 日志配置构建（build_logging_config）
构建完整的日志配置字典，包括：
- 格式化器（console、file、structured）
- 处理器（console、rotating file）
- 日志器（root、src、uvicorn、fastapi、sqlalchemy）

### 6. 日志装饰器
- `log_function_call`：同步函数调用日志
- `log_async_function_call`：异步函数调用日志

### 7. 请求上下文管理（setup_request_logging）
创建和管理请求上下文变量：
- `set_request_context`：设置请求上下文
- `get_request_context`：获取当前请求上下文

### 8. LoggerMixin 类
为类提供便捷的日志记录能力：
```python
class MyService(LoggerMixin):
    def do_something(self):
        self.logger.info("Doing something")
```

## 具体技术实现

### 关键流程

#### 1. 日志系统初始化流程
```python
def setup_logging(settings: Settings) -> None:
    # 1. 创建日志目录
    if settings.log_file:
        log_path = Path(settings.log_file)
        log_path.parent.mkdir(parents=True, exist_ok=True)
    
    # 2. 构建日志配置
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

#### 2. 彩色日志格式化流程
```python
class ColoredFormatter(logging.Formatter):
    COLORS = {
        'DEBUG': '\033[36m',      # Cyan
        'INFO': '\033[32m',       # Green
        'WARNING': '\033[33m',    # Yellow
        'ERROR': '\033[31m',      # Red
        'CRITICAL': '\033[35m',   # Magenta
        'RESET': '\033[0m'
    }
    
    def format(self, record):
        # 为 levelname 添加颜色
        if hasattr(record, 'levelname'):
            color = self.COLORS.get(record.levelname, self.COLORS['RESET'])
            record.levelname = f"{color}{record.levelname}{self.COLORS['RESET']}"
        return super().format(record)
```

#### 3. 结构化日志格式化流程
```python
class StructuredFormatter(logging.Formatter):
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
        
        # 添加异常信息
        if record.exc_info:
            log_entry['exception'] = self.formatException(record.exc_info)
        
        # 添加额外字段（排除标准字段）
        standard_fields = {'name', 'msg', 'args', 'levelname', ...}
        for key, value in record.__dict__.items():
            if key not in standard_fields:
                log_entry[key] = value
        
        return json.dumps(log_entry)
```

#### 4. 请求上下文过滤器流程
```python
class RequestContextFilter(logging.Filter):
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
        
        return True  # 总是允许记录
```

#### 5. 日志配置构建流程
```python
def build_logging_config(settings: Settings) -> Dict[str, Any]:
    config = {
        'version': 1,
        'disable_existing_loggers': False,
        'formatters': {
            'console': {
                '()': ColoredFormatter,
                'format': '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            },
            'file': {
                'format': '%(asctime)s - %(name)s - %(levelname)s - %(module)s:%(lineno)d - %(message)s',
            },
            'structured': {
                '()': StructuredFormatter
            }
        },
        'handlers': {
            'console': {...},
            'file': {  # 条件添加
                'class': 'logging.handlers.RotatingFileHandler',
                'filename': settings.log_file,
                'maxBytes': settings.log_max_size,
                'backupCount': settings.log_backup_count,
            },
            'structured': {  # 条件添加
                'filename': str(Path(settings.log_file).with_suffix('.json')),
            }
        },
        'loggers': {
            '': {'level': settings.log_level, 'handlers': ['console']},
            'src': {'level': settings.log_level, 'handlers': ['console']},
            'uvicorn': {'level': 'INFO', 'handlers': ['console']},
            'sqlalchemy': {'level': 'WARNING', 'handlers': ['console']},
        }
    }
```

#### 6. 请求上下文设置流程
```python
def setup_request_logging():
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

# 模块级导出
set_request_context, get_request_context = setup_request_logging()
```

### 数据结构

**日志配置结构**：
```python
{
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'console': {'()': ColoredFormatter, 'format': str},
        'file': {'format': str},
        'structured': {'()': StructuredFormatter}
    },
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
            'level': str,
            'formatter': 'console',
            'stream': 'ext://sys.stdout'
        },
        'file': {
            'class': 'logging.handlers.RotatingFileHandler',
            'level': str,
            'formatter': 'file',
            'filename': str,
            'maxBytes': int,
            'backupCount': int
        },
        'structured': {...}
    },
    'loggers': {
        '': {'level': str, 'handlers': List[str]},
        'src': {'level': str, 'handlers': List[str]},
        'uvicorn': {'level': 'INFO', 'handlers': ['console']},
        'fastapi': {'level': 'INFO', 'handlers': ['console']},
        'sqlalchemy': {'level': 'WARNING', 'handlers': ['console']}
    }
}
```

**结构化日志条目结构**：
```python
{
    'timestamp': str,      # ISO 8601 格式
    'level': str,          # 日志级别
    'logger': str,         # 日志器名称
    'message': str,        # 日志消息
    'module': str,         # 模块名
    'function': str,       # 函数名
    'line': int,           # 行号
    'exception': Optional[str],  # 异常堆栈
    # 额外字段...
}
```

**请求上下文结构**：
```python
{
    'request_id': Optional[str],  # UUID 格式
    'user_id': Optional[str]      # 用户名或用户 ID
}
```

## 关键代码路径与文件引用

### 导入依赖
```
v1/src/logger.py
├── src.config.settings → Settings
├── logging → 标准日志库
├── logging.config → dictConfig
├── logging.handlers → RotatingFileHandler
└── datetime → datetime
```

### 被调用场景
```
应用启动
  └── main.py
        └── setup_logging(settings)
              ├── build_logging_config(settings)
              │     ├── ColoredFormatter
              │     ├── StructuredFormatter
              │     └── RotatingFileHandler
              └── RequestContextFilter

请求处理
  └── middleware/auth.py
        └── set_request_context(user_id=user_info.get("username"))
              └── 自动添加到后续日志记录

服务类
  └── services/*.py
        └── class MyService(LoggerMixin)
              └── self.logger.info("message")

函数装饰
  └── @log_function_call
        └── 自动记录函数进入/退出/异常
```

### 模块导出
```python
__all__ = [
    'setup_logging',           # 日志系统初始化
    'get_logger',              # 获取日志器
    'ColoredFormatter',        # 彩色格式化器
    'StructuredFormatter',     # 结构化格式化器
    'RequestContextFilter',    # 请求上下文过滤器
    'LoggerMixin',             # 日志混入类
    'log_function_call',       # 同步函数装饰器
    'log_async_function_call', # 异步函数装饰器
    'set_request_context',     # 设置请求上下文
    'get_request_context',     # 获取请求上下文
    'configure_third_party_loggers',  # 第三方库配置
]
```

## 依赖与外部交互

### 内部依赖
| 模块 | 用途 |
|------|------|
| src.config.settings | 获取日志配置参数 |

### 外部库
| 库 | 用途 |
|----|------|
| logging | 标准日志框架 |
| logging.config | 配置管理 |
| logging.handlers | 文件轮转处理器 |
| contextvars | 请求上下文存储 |
| datetime | 时间戳生成 |
| json | 结构化日志序列化 |
| functools | 装饰器工具 |
| pathlib | 路径操作 |

### 第三方库日志控制
| 库 | 日志级别 | 说明 |
|----|----------|------|
| urllib3 | WARNING | 减少 HTTP 请求日志 |
| requests | WARNING | 减少 HTTP 请求日志 |
| asyncio | WARNING | 减少异步事件循环日志 |
| multipart | WARNING | 减少文件上传日志 |
| sqlalchemy | WARNING/INFO | 开发环境显示 SQL |
| redis | WARNING | 减少 Redis 日志 |
| websockets | INFO | WebSocket 连接日志 |

## 风险、边界与改进建议

### 风险点

1. **ContextVars 兼容性**
   ```python
   # 在旧版 Python（<3.7）或某些异步框架中可能不可用
   import contextvars
   request_id = contextvars.ContextVar('request_id', default=None).get()
   ```
   **缓解**：已使用 try-except 包裹

2. **日志文件权限**
   ```python
   log_path.parent.mkdir(parents=True, exist_ok=True)
   # 如果目录创建失败，后续文件日志会报错
   ```

3. **ANSI 颜色代码污染**
   ```python
   record.levelname = f"{color}{record.levelname}{self.COLORS['RESET']}"
   # 修改了 record 对象，可能影响其他处理器
   ```

4. **日志配置重复应用**
   ```python
   logging.config.dictConfig(config)
   # 多次调用可能导致处理器重复添加
   ```

5. **内存泄漏风险**
   ```python
   # RotatingFileHandler 在长时间运行中
   # 如果备份文件过多，可能占用大量磁盘空间
   ```

### 边界条件

1. **日志文件路径为 None**
   ```python
   if settings.log_file:
       # 如果 log_file 为 None，跳过文件日志配置
   ```

2. **请求上下文未设置**
   ```python
   try:
       request_id = contextvars.ContextVar(...).get()
   except LookupError:
       # 在非请求上下文中调用
       return {}
   ```

3. **异常信息序列化失败**
   ```python
   if record.exc_info:
       log_entry['exception'] = self.formatException(record.exc_info)
   # 某些异常可能无法被正确格式化
   ```

4. **日志级别动态调整**
   ```python
   # 运行时修改日志级别需要重新配置
   logging.getLogger().setLevel(new_level)
   # 不会自动同步到所有处理器
   ```

### 改进建议

1. **异步日志支持**
   ```python
   import asyncio
   from logging.handlers import QueueHandler, QueueListener
   
   def setup_async_logging(settings: Settings):
       """设置异步日志，避免 I/O 阻塞"""
       log_queue = asyncio.Queue()
       queue_handler = QueueHandler(log_queue)
       
       # 在后台线程中处理日志写入
       listener = QueueListener(log_queue, *handlers)
       listener.start()
       
       return listener
   ```

2. **日志采样**
   ```python
   class SamplingFilter(logging.Filter):
       """采样过滤器，减少高频日志"""
       def __init__(self, sample_rate: float = 0.1):
           self.sample_rate = sample_rate
           self.counter = 0
       
       def filter(self, record):
           self.counter += 1
           return (self.counter % int(1/self.sample_rate)) == 0
   ```

3. **结构化日志增强**
   ```python
   class EnhancedStructuredFormatter(logging.Formatter):
       """增强版结构化日志，支持更多字段"""
       def format(self, record):
           log_entry = {
               # 基础字段...
               'thread_id': record.thread,
               'process_id': record.process,
               'source': {
                   'file': record.pathname,
                   'line': record.lineno,
                   'function': record.funcName,
               },
               'context': get_request_context(),
           }
           
           # 添加性能指标
           if hasattr(record, 'duration_ms'):
               log_entry['performance'] = {
                   'duration_ms': record.duration_ms
               }
           
           return json.dumps(log_entry, default=str)
   ```

4. **日志脱敏**
   ```python
   class SensitiveDataFilter(logging.Filter):
       """敏感数据脱敏过滤器"""
       SENSITIVE_PATTERNS = [
           r'password[=:]\s*\S+',
           r'token[=:]\s*\S+',
           r'secret[=:]\s*\S+',
       ]
       
       def filter(self, record):
           import re
           message = record.getMessage()
           for pattern in self.SENSITIVE_PATTERNS:
               message = re.sub(pattern, r'\1***REDACTED***', message)
           record.msg = message
           record.args = ()
           return True
   ```

5. **日志指标收集**
   ```python
   class MetricsHandler(logging.Handler):
       """收集日志指标（用于监控）"""
       def __init__(self):
           super().__init__()
           self.log_counts = collections.Counter()
       
       def emit(self, record):
           self.log_counts[record.levelname] += 1
           # 可集成到 Prometheus 等指标系统
   ```

6. **配置热重载**
   ```python
   def reload_logging_config(settings: Settings):
       """运行时重载日志配置"""
       # 清除现有处理器
       root_logger = logging.getLogger()
       for handler in root_logger.handlers[:]:
           root_logger.removeHandler(handler)
           handler.close()
       
       # 重新应用配置
       setup_logging(settings)
   ```

7. **日志归档**
   ```python
   class ArchiveRotatingFileHandler(logging.handlers.RotatingFileHandler):
       """支持归档的日志处理器"""
       def doRollover(self):
           super().doRollover()
           # 将旧日志压缩归档
           import gzip
           if os.path.exists(self.baseFilename + '.1'):
               with open(self.baseFilename + '.1', 'rb') as f_in:
                   with gzip.open(self.baseFilename + '.1.gz', 'wb') as f_out:
                       f_out.writelines(f_in)
               os.remove(self.baseFilename + '.1')
   ```
