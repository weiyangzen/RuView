# v1/src/config/settings.py 研究文档

## 场景与职责

`v1/src/config/settings.py` 是 WiFi-DensePose 项目的核心应用配置模块，负责管理整个系统的运行时配置。该模块基于 Pydantic Settings 构建，提供环境变量支持、`.env` 文件加载、配置验证和多种环境的配置适配（开发/测试/生产）。

### 核心职责

1. **统一配置管理**：集中管理应用的所有配置项，包括服务器、数据库、安全、硬件、日志等
2. **环境变量集成**：通过 Pydantic Settings 自动从环境变量和 `.env` 文件加载配置
3. **配置验证**：使用 Pydantic 的验证器确保配置值符合要求
4. **多环境支持**：支持 development、staging、production 三种环境的差异化配置
5. **动态配置生成**：提供数据库 URL、Redis URL、CORS 配置、日志配置的动态生成方法
6. **Failsafe 机制**：支持数据库和 Redis 的故障转移（SQLite fallback、Redis 可选）

---

## 功能点目的

### 1. 配置分类与字段

#### 应用基础配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `app_name` | str | "WiFi-DensePose API" | 应用名称 |
| `version` | str | "1.0.0" | 应用版本 |
| `environment` | str | "development" | 运行环境（development/staging/production） |
| `debug` | bool | False | 调试模式 |

#### 服务器配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `host` | str | "0.0.0.0" | 服务器监听地址 |
| `port` | int | 8000 | 服务器端口 |
| `reload` | bool | False | 代码变更自动重载 |
| `workers` | int | 1 | 工作进程数 |

#### 安全配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `secret_key` | str | 必填 | JWT 令牌密钥 |
| `jwt_algorithm` | str | "HS256" | JWT 算法 |
| `jwt_expire_hours` | int | 24 | JWT 过期时间（小时） |
| `allowed_hosts` | List[str] | ["*"] | 允许的 Host 列表 |
| `cors_origins` | List[str] | ["*"] | CORS 允许的来源 |

#### 限流配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `rate_limit_requests` | int | 100 | 默认限流（每窗口） |
| `rate_limit_authenticated_requests` | int | 1000 | 认证用户限流 |
| `rate_limit_window` | int | 3600 | 限流窗口（秒） |

#### 数据库配置（双命名支持）
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `database_url` | Optional[str] | None | 完整数据库 URL |
| `db_host/port/name/user/password` | - | - | 独立连接参数 |
| `db_pool_size` / `database_pool_size` | int | 10 | 连接池大小（双命名兼容） |
| `db_max_overflow` / `database_max_overflow` | int | 20 | 最大溢出连接 |
| `db_pool_timeout` | int | 30 | 连接池超时 |
| `db_pool_recycle` | int | 3600 | 连接回收时间 |
| `db_echo` | bool | False | SQL 日志开关 |

#### Failsafe 配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enable_database_failsafe` | bool | True | PostgreSQL 不可用时启用 SQLite |
| `enable_redis_failsafe` | bool | True | Redis 不可用时继续运行 |
| `sqlite_fallback_path` | str | "./data/wifi_densepose_fallback.db" | SQLite 回退路径 |

#### Redis 配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `redis_enabled` | bool | True | 是否启用 Redis |
| `redis_url` | Optional[str] | None | 完整 Redis URL |
| `redis_host` | str | "localhost" | Redis 主机 |
| `redis_port` | int | 6379 | Redis 端口 |
| `redis_password` | Optional[str] | None | Redis 密码 |
| `redis_db` | int | 0 | Redis 数据库号 |
| `redis_required` | bool | False | Redis 是否为必需 |
| `redis_max_connections` | int | 10 | 最大连接数 |
| `redis_socket_timeout` | int | 5 | Socket 超时 |
| `redis_connect_timeout` | int | 5 | 连接超时 |

#### 硬件/CSI 配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `wifi_interface` | str | "wlan0" | WiFi 接口名 |
| `csi_buffer_size` | int | 1000 | CSI 数据缓冲区大小 |
| `hardware_polling_interval` | float | 0.1 | 硬件轮询间隔（秒） |
| `router_ssh_username` | str | "admin" | 路由器 SSH 用户名 |
| `router_ssh_password` | str | "" | 路由器 SSH 密码 |
| `csi_sampling_rate` | int | 1000 | CSI 采样率 |
| `csi_window_size` | int | 512 | CSI 窗口大小 |
| `csi_overlap` | float | 0.5 | 窗口重叠率 |
| `csi_noise_threshold` | float | 0.1 | 噪声阈值 |
| `csi_human_detection_threshold` | float | 0.8 | 人体检测阈值 |
| `csi_smoothing_factor` | float | 0.9 | 平滑因子 |
| `csi_max_history_size` | int | 500 | 最大历史记录数 |

#### 姿态估计配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `pose_model_path` | Optional[str] | None | 模型文件路径 |
| `pose_confidence_threshold` | float | 0.5 | 置信度阈值 |
| `pose_processing_batch_size` | int | 32 | 批处理大小 |
| `pose_max_persons` | int | 10 | 最大检测人数 |

#### 流媒体配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `stream_fps` | int | 30 | 流帧率 |
| `stream_buffer_size` | int | 100 | 流缓冲区大小 |
| `websocket_ping_interval` | int | 60 | WebSocket ping 间隔 |
| `websocket_timeout` | int | 300 | WebSocket 超时 |

#### 日志配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `log_level` | str | "INFO" | 日志级别 |
| `log_format` | str | 默认格式 | 日志格式字符串 |
| `log_file` | Optional[str] | None | 日志文件路径 |
| `log_directory` | str | "./logs" | 日志目录 |
| `log_max_size` | int | 10485760 | 单文件最大大小（10MB） |
| `log_backup_count` | int | 5 | 备份文件数量 |

#### 存储配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `data_storage_path` | str | "./data" | 数据存储目录 |
| `model_storage_path` | str | "./models" | 模型存储目录 |
| `temp_storage_path` | str | "./temp" | 临时文件目录 |
| `backup_directory` | str | "./backups" | 备份目录 |
| `max_storage_size_gb` | int | 100 | 最大存储容量（GB） |

#### API 配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `api_prefix` | str | "/api/v1" | API 前缀 |
| `docs_url` | str | "/docs" | Swagger UI 路径 |
| `redoc_url` | str | "/redoc" | ReDoc 路径 |
| `openapi_url` | str | "/openapi.json" | OpenAPI 规范路径 |

#### Feature Flags
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enable_authentication` | bool | True | 启用认证 |
| `enable_rate_limiting` | bool | True | 启用限流 |
| `enable_websockets` | bool | True | 启用 WebSocket |
| `enable_historical_data` | bool | True | 启用历史数据 |
| `enable_real_time_processing` | bool | True | 启用实时处理 |
| `cors_enabled` | bool | True | 启用 CORS |
| `cors_allow_credentials` | bool | True | CORS 允许凭证 |

#### 开发配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `mock_hardware` | bool | False | 使用模拟硬件 |
| `mock_pose_data` | bool | False | 使用模拟姿态数据 |
| `enable_test_endpoints` | bool | False | 启用测试端点 |

#### 清理配置
| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `csi_data_retention_days` | int | 30 | CSI 数据保留天数 |
| `pose_detection_retention_days` | int | 30 | 姿态检测保留天数 |
| `metrics_retention_days` | int | 7 | 指标保留天数 |
| `audit_log_retention_days` | int | 90 | 审计日志保留天数 |
| `cleanup_batch_size` | int | 1000 | 清理批大小 |

### 2. Pydantic 配置

```python
model_config = SettingsConfigDict(
    env_file=".env",
    env_file_encoding="utf-8",
    case_sensitive=False  # 环境变量名大小写不敏感
)
```

### 3. 验证器方法

| 验证器 | 验证字段 | 验证规则 |
|--------|---------|---------|
| `validate_environment` | `environment` | 必须是 development/staging/production |
| `validate_log_level` | `log_level` | 必须是 DEBUG/INFO/WARNING/ERROR/CRITICAL |
| `validate_confidence_threshold` | `pose_confidence_threshold` | 必须在 [0.0, 1.0] |
| `validate_stream_fps` | `stream_fps` | 必须在 [1, 60] |
| `validate_port` | `port` | 必须在 [1, 65535] |
| `validate_workers` | `workers` | 必须 >= 1 |
| `validate_db_port` | `db_port` | 必须在 [1, 65535] |
| `validate_redis_port` | `redis_port` | 必须在 [1, 65535] |
| `validate_db_pool_size` | `db_pool_size` | 必须 >= 1 |
| `validate_interval_seconds` | `monitoring/cleanup/backup_interval_seconds` | 必须 >= 0 |

### 4. 属性方法

| 属性 | 返回类型 | 说明 |
|------|---------|------|
| `is_development` | bool | 是否为开发环境 |
| `is_production` | bool | 是否为生产环境 |
| `is_testing` | bool | 是否为测试环境 |

### 5. 动态配置生成方法

| 方法 | 返回类型 | 功能 |
|------|---------|------|
| `get_database_url()` | str | 动态生成数据库 URL，支持 PostgreSQL 和 SQLite fallback |
| `get_sqlite_fallback_url()` | str | 获取 SQLite 回退 URL |
| `get_redis_url()` | Optional[str] | 动态生成 Redis URL |
| `get_cors_config()` | Dict[str, Any] | 获取 CORS 配置字典 |
| `get_logging_config()` | Dict[str, Any] | 获取 Python logging 配置字典 |
| `create_directories()` | None | 创建必要的存储目录 |

---

## 具体技术实现

### 关键流程

#### 1. 数据库 URL 生成流程
```python
def get_database_url(self) -> str:
    # 优先级1：直接使用配置的 database_url
    if self.database_url:
        return self.database_url
    
    # 优先级2：从独立参数构建 PostgreSQL URL
    if self.db_host and self.db_name and self.db_user:
        password_part = f":{self.db_password}" if self.db_password else ""
        return f"postgresql://{self.db_user}{password_part}@{self.db_host}:{self.db_port}/{self.db_name}"
    
    # 优先级3：开发环境使用 SQLite
    if self.is_development:
        return f"sqlite:///{self.data_storage_path}/wifi_densepose.db"
    
    # 优先级4：生产环境启用 failsafe 时使用 SQLite
    if self.enable_database_failsafe:
        return f"sqlite:///{self.sqlite_fallback_path}"
    
    # 无可用配置，抛出异常
    raise ValueError("Database URL must be configured for non-development environments")
```

#### 2. 日志配置生成流程
```python
def get_logging_config(self) -> Dict[str, Any]:
    config = {
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {
            "default": {"format": self.log_format},
            "detailed": {"format": "%(asctime)s - %(name)s - %(levelname)s - %(module)s:%(lineno)d - %(message)s"},
        },
        "handlers": {
            "console": {
                "class": "logging.StreamHandler",
                "level": self.log_level,
                "formatter": "default",
                "stream": "ext://sys.stdout",
            },
        },
        "loggers": {
            "": {"level": self.log_level, "handlers": ["console"]},
            "uvicorn": {"level": "INFO", "handlers": ["console"], "propagate": False},
            "fastapi": {"level": "INFO", "handlers": ["console"], "propagate": False},
        },
    }
    
    # 如果配置了日志文件，添加 RotatingFileHandler
    if self.log_file:
        config["handlers"]["file"] = {
            "class": "logging.handlers.RotatingFileHandler",
            "level": self.log_level,
            "formatter": "detailed",
            "filename": self.log_file,
            "maxBytes": self.log_max_size,
            "backupCount": self.log_backup_count,
        }
        # 为所有 logger 添加 file handler
        for logger_config in config["loggers"].values():
            logger_config["handlers"].append("file")
    
    return config
```

#### 3. CORS 配置差异化
```python
def get_cors_config(self) -> Dict[str, Any]:
    if self.is_development:
        # 开发环境：允许所有来源和方法
        return {
            "allow_origins": ["*"],
            "allow_credentials": True,
            "allow_methods": ["*"],
            "allow_headers": ["*"],
        }
    
    # 生产环境：严格限制
    return {
        "allow_origins": self.cors_origins,
        "allow_credentials": True,
        "allow_methods": ["GET", "POST", "PUT", "DELETE", "OPTIONS"],
        "allow_headers": ["Authorization", "Content-Type"],
    }
```

### 4. 辅助函数

| 函数 | 功能 |
|------|------|
| `get_settings()` | 获取缓存的 Settings 实例（LRU 缓存），自动创建目录 |
| `get_test_settings()` | 获取测试专用配置（内存 SQLite、模拟硬件等） |
| `load_settings_from_file(file_path)` | 从指定文件加载配置 |
| `validate_settings(settings)` | 验证配置，返回问题列表（生产环境强制检查） |

---

## 关键代码路径与文件引用

### 调用方分析

| 文件路径 | 使用方式 | 用途 |
|---------|---------|------|
| `v1/src/config/__init__.py` | `get_settings`, `Settings` | 包导出 |
| `v1/src/main.py` | `get_settings`, `validate_settings` | 应用入口，初始化并验证配置 |
| `v1/src/app.py` | `Settings` | FastAPI 应用工厂 |
| `v1/src/api/main.py` | `get_settings` | API 主模块 |
| `v1/src/api/dependencies.py` | `get_settings` | 依赖注入 |
| `v1/src/middleware/auth.py` | `Settings` | 认证中间件 |
| `v1/src/middleware/rate_limit.py` | `Settings` | 限流中间件 |
| `v1/src/database/connection.py` | `Settings` | 数据库连接管理 |
| `v1/src/services/pose_service.py` | `Settings` | 姿态估计服务 |
| `v1/src/services/hardware_service.py` | `Settings` | 硬件服务 |
| `v1/src/services/stream_service.py` | `Settings` | 流服务 |
| `v1/src/logger.py` | `Settings` | 日志设置 |
| `v1/src/tasks/monitoring.py` | `Settings` | 监控任务 |
| `v1/src/tasks/cleanup.py` | `Settings` | 清理任务 |
| `v1/src/tasks/backup.py` | `Settings` | 备份任务 |

### 被调用方分析

| 被调用模块/库 | 用途 |
|--------------|------|
| `pydantic_settings.BaseSettings` | 配置基类，支持环境变量 |
| `pydantic.Field` | 字段定义和元数据 |
| `pydantic.field_validator` | Pydantic v2 验证器装饰器 |
| `functools.lru_cache` | `get_settings()` 缓存 |

---

## 依赖与外部交互

### 第三方依赖

| 依赖包 | 版本要求 | 用途 |
|-------|---------|------|
| `pydantic` | >=2.5.0 | 数据验证 |
| `pydantic-settings` | >=2.1.0 | 环境变量和 `.env` 支持 |

### 环境变量示例

```bash
# 应用配置
APP_NAME="WiFi-DensePose API"
VERSION="1.0.0"
ENVIRONMENT="production"
DEBUG="false"

# 安全配置（生产环境必须设置）
SECRET_KEY="your-secret-key-here"
JWT_ALGORITHM="HS256"
JWT_EXPIRE_HOURS="24"

# 数据库配置
DATABASE_URL="postgresql://user:pass@localhost:5432/wifi_densepose"
# 或使用独立参数
DB_HOST="localhost"
DB_PORT="5432"
DB_NAME="wifi_densepose"
DB_USER="postgres"
DB_PASSWORD="password"

# Redis 配置
REDIS_URL="redis://localhost:6379/0"
REDIS_ENABLED="true"

# 硬件配置
ROUTER_SSH_PASSWORD="router-password"
MOCK_HARDWARE="false"
MOCK_POSE_DATA="false"
```

---

## 风险、边界与改进建议

### 潜在风险

1. **敏感信息泄露**
   - `secret_key`、`db_password`、`redis_password`、`router_ssh_password` 等敏感字段以明文形式存储
   - 日志中可能意外输出这些字段
   - **建议**：
     - 添加 `__repr__` 和 `__str__` 方法，自动脱敏敏感字段
     - 使用 SecretStr 类型包装密码字段

2. **Pydantic v1/v2 混合使用**
   - 代码使用 `field_validator`（Pydantic v2 风格），但部分项目可能仍在 v1
   - `SettingsConfigDict` 也是 v2 特性
   - **建议**：确认项目 Pydantic 版本，或添加版本兼容性检查

3. **数据库连接信息泄露风险**
   - `get_database_url()` 可能返回包含密码的 URL
   - `dev_config` 端点会暴露配置，虽然做了脱敏但可能不完整
   - **建议**：
     ```python
     def get_safe_database_url(self) -> str:
         """返回脱敏的数据库 URL"""
         url = self.get_database_url()
         # 使用正则表达式移除密码
         import re
         return re.sub(r'://[^:]+:[^@]+@', '://***:***@', url)
     ```

4. **配置验证不完整**
   - `validate_settings()` 仅检查生产环境的关键配置
   - 未验证数据库连接是否真正可用
   - **建议**：添加连接测试选项

5. **路径安全问题**
   - `sqlite_fallback_path` 使用相对路径 `./data/...`
   - 可能被目录遍历攻击利用
   - **建议**：使用 Path 对象并验证路径在允许范围内

### 边界情况

1. **环境变量优先级**
   - Pydantic Settings 的优先级：环境变量 > `.env` 文件 > 默认值
   - 用户可能不清楚这一优先级顺序

2. **数据库 URL 构建歧义**
   - 同时设置 `database_url` 和 `db_host` 等参数时，`database_url` 优先
   - 可能导致配置困惑

3. **测试配置隔离**
   - `get_test_settings()` 创建独立配置，但可能与其他测试共享全局状态
   - LRU 缓存可能导致测试间配置泄漏
   - **建议**：测试时清除缓存
     ```python
     get_settings.cache_clear()
     ```

4. **多环境配置管理**
   - 当前仅支持通过环境变量切换环境
   - 复杂场景可能需要多个 `.env` 文件（`.env.development`, `.env.production`）

### 改进建议

1. **敏感信息保护**
   ```python
   from pydantic import SecretStr
   
   class Settings(BaseSettings):
       secret_key: SecretStr = Field(..., description="Secret key for JWT tokens")
       db_password: SecretStr = Field(default=None, description="Database password")
       redis_password: SecretStr = Field(default=None, description="Redis password")
       router_ssh_password: SecretStr = Field(default="", description="SSH password")
       
       def get_database_url(self) -> str:
           password = self.db_password.get_secret_value() if self.db_password else ""
           # ...
   ```

2. **配置文档自动生成**
   ```python
   @classmethod
   def generate_documentation(cls) -> str:
       """生成配置文档 Markdown"""
       lines = ["# Configuration Reference\n"]
       for name, field in cls.model_fields.items():
           lines.append(f"## {name}")
           lines.append(f"- Type: {field.annotation}")
           lines.append(f"- Default: {field.default}")
           lines.append(f"- Description: {field.description}\n")
       return "\n".join(lines)
   ```

3. **环境配置类继承**
   ```python
   class DevelopmentSettings(Settings):
       """开发环境专用配置"""
       model_config = SettingsConfigDict(env_file=".env.development")
       debug: bool = True
       mock_hardware: bool = True
   
   class ProductionSettings(Settings):
       """生产环境专用配置"""
       model_config = SettingsConfigDict(env_file=".env.production")
       debug: bool = False
       enable_database_failsafe: bool = True
   ```

4. **配置热重载支持**
   ```python
   def reload_settings() -> Settings:
       """清除缓存并重新加载配置"""
       get_settings.cache_clear()
       return get_settings()
   ```

5. **更严格的验证**
   ```python
   @field_validator("sqlite_fallback_path")
   @classmethod
   def validate_sqlite_path(cls, v):
       """验证 SQLite 路径安全"""
       from pathlib import Path
       path = Path(v).resolve()
       # 确保路径在项目目录下
       project_root = Path(__file__).parent.parent.parent
       if not str(path).startswith(str(project_root)):
           raise ValueError("SQLite path must be within project directory")
       return str(path)
   ```

6. **配置变更通知**
   ```python
   from typing import Callable, List
   
   _config_change_callbacks: List[Callable[[Settings], None]] = []
   
   def on_config_change(callback: Callable[[Settings], None]):
       _config_change_callbacks.append(callback)
   
   def reload_settings() -> Settings:
       get_settings.cache_clear()
       new_settings = get_settings()
       for callback in _config_change_callbacks:
           callback(new_settings)
       return new_settings
   ```

---

## 附录：配置验证规则汇总

| 配置项 | 规则 | 错误信息 |
|--------|------|---------|
| environment | ∈ {development, staging, production} | Environment must be one of: ... |
| log_level | ∈ {DEBUG, INFO, WARNING, ERROR, CRITICAL} | Log level must be one of: ... |
| pose_confidence_threshold | [0.0, 1.0] | Confidence threshold must be between 0.0 and 1.0 |
| stream_fps | [1, 60] | Stream FPS must be between 1 and 60 |
| port | [1, 65535] | Port must be between 1 and 65535 |
| workers | >= 1 | Workers must be at least 1 |
| db_port | [1, 65535] | Database port must be between 1 and 65535 |
| redis_port | [1, 65535] | Redis port must be between 1 and 65535 |
| db_pool_size | >= 1 | Database pool size must be at least 1 |
| *_interval_seconds | >= 0 | Interval seconds must be non-negative |

---

## 附录：生产环境强制检查项

`validate_settings()` 在生产环境检查：

1. `secret_key` 必须设置且不为 "change-me"
2. 必须配置 `database_url` 或数据库连接参数
3. `debug` 必须为 False
4. `allowed_hosts` 不能包含 "*"
5. `cors_origins` 不能包含 "*"
6. 存储目录必须可创建

---

*文档生成时间：2026-04-05*
*研究范围：v1/src/config/settings.py 及其调用方/被调用方*
