# v1/src/config 深度研究报告

**研究范围**: `v1/src/config/` 目录及其所有依赖关系  
**研究对象**: WiFi-DensePose 配置管理系统  
**执行器**: kimi (k2p5)  
**日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与上下文

`v1/src/config/` 是 WiFi-DensePose 项目的**核心配置管理层**，负责整个系统的配置加载、验证、缓存和分发。该模块位于架构的底层基础设施层，被几乎所有上层模块依赖。

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────────┐   │
│  │   API   │ │ Services│ │  Tasks  │ │      CLI        │   │
│  │ Routers │ │(Pose/HW)│ │(Cleanup)│ │   Commands      │   │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────────┬────────┘   │
├───────┼───────────┼───────────┼───────────────┼────────────┤
│       │           │           │               │            │
│       ▼           ▼           ▼               ▼            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │              Dependency Injection Layer              │ │
│  │         (src/api/dependencies.py)                    │ │
│  └──────────────────────┬───────────────────────────────┘ │
├─────────────────────────┼──────────────────────────────────┤
│                         ▼                                  │
│  ┌──────────────────────────────────────────────────────┐ │
│  │              Config Management Layer                 │ │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────┐  │ │
│  │  │   settings  │◄──►│   domains   │◄──►│  config │  │ │
│  │  │  (.py)      │    │   (.py)     │    │  (.py)  │  │ │
│  │  └─────────────┘    └─────────────┘    └─────────┘  │ │
│  └──────────────────────────────────────────────────────┘ │
├────────────────────────────────────────────────────────────┤
│                    Infrastructure Layer                    │
│         (Database, Redis, Logging, Middleware)             │
└────────────────────────────────────────────────────────────┘
```

### 1.2 核心职责

1. **环境配置管理** (`settings.py`): 基于 Pydantic-Settings 的全局应用配置
2. **领域配置管理** (`domains.py`): WiFi-DensePose 业务领域特定配置
3. **统一配置门面** (`config.py`): 集中式配置管理器，提供统一的配置访问接口
4. **配置验证**: 多层次配置验证（字段级、业务级、环境级）
5. **配置缓存**: 使用 `@lru_cache` 实现配置单例模式

---

## 2. 功能点目的

### 2.1 Settings 配置 (`settings.py`)

| 配置类别 | 目的 | 关键字段 |
|---------|------|---------|
| **应用基础** | 定义应用身份和运行环境 | `app_name`, `version`, `environment`, `debug` |
| **服务器** | HTTP 服务器运行时参数 | `host`, `port`, `reload`, `workers` |
| **安全** | JWT 认证和安全策略 | `secret_key`, `jwt_algorithm`, `jwt_expire_hours`, `cors_origins` |
| **限流** | API 速率限制保护 | `rate_limit_requests`, `rate_limit_window` |
| **数据库** | PostgreSQL/SQLite 连接配置 | `database_url`, `db_pool_size`, `db_max_overflow` |
| **Redis** | 缓存和消息队列配置 | `redis_url`, `redis_host`, `redis_port`, `redis_enabled` |
| **故障转移** | 数据库/Redis 不可用时的降级策略 | `enable_database_failsafe`, `sqlite_fallback_path` |
| **硬件** | WiFi 设备和 CSI 采集参数 | `wifi_interface`, `csi_buffer_size`, `csi_sampling_rate` |
| **姿态估计** | 模型推理参数 | `pose_model_path`, `pose_confidence_threshold`, `pose_max_persons` |
| **流式传输** | WebSocket 实时数据流配置 | `stream_fps`, `stream_buffer_size`, `websocket_timeout` |
| **日志** | 日志级别和输出格式 | `log_level`, `log_format`, `log_file`, `log_max_size` |
| **监控** | 系统健康检查和指标收集 | `metrics_enabled`, `health_check_interval` |
| **存储** | 数据持久化路径 | `data_storage_path`, `model_storage_path`, `temp_storage_path` |
| **功能开关** | 模块化功能启用/禁用 | `enable_authentication`, `enable_websockets`, `mock_hardware` |
| **数据清理** | 历史数据保留策略 | `csi_data_retention_days`, `pose_detection_retention_days` |

### 2.2 Domain 配置 (`domains.py`)

| 配置类别 | 目的 | 关键数据结构 |
|---------|------|-------------|
| **区域配置** | 定义物理检测空间（房间、走廊等） | `ZoneConfig` (dataclass) |
| **路由器配置** | WiFi 设备网络参数和 CSI 设置 | `RouterConfig` (dataclass) |
| **姿态模型** | DensePose 模型加载和推理参数 | `PoseModelConfig` (Pydantic BaseModel) |
| **流式配置** | WebSocket 流质量与压缩设置 | `StreamingConfig` (Pydantic BaseModel) |
| **告警配置** | 异常活动检测与通知策略 | `AlertConfig` (Pydantic BaseModel) |
| **枚举类型** | 标准化类型定义 | `ZoneType`, `ActivityType`, `HardwareType` |

### 2.3 ConfigManager 门面 (`config.py`)

| 功能 | 目的 |
|-----|------|
| `get_database_config()` | 聚合数据库连接参数，支持 PostgreSQL/SQLite 切换 |
| `get_redis_config()` | 组装 Redis 连接配置，处理密码和超时设置 |
| `get_security_config()` | 提取安全相关配置，用于中间件初始化 |
| `get_hardware_config()` | 合并硬件设置和领域路由器配置 |
| `get_pose_config()` | 合并姿态估计设置和领域模型配置 |
| `get_streaming_config()` | 聚合流式传输参数 |
| `validate_configuration()` | 全量配置验证，返回问题列表 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 配置加载流程

```
┌─────────────────┐
│  应用启动        │
└────────┬────────┘
         │
         ▼
┌─────────────────────────┐
│ get_settings()          │ ◄── @lru_cache() 保证单例
│  ├─ Settings()          │ ◄── Pydantic BaseSettings
│  │   ├─ 读取 .env 文件   │
│  │   ├─ 读取环境变量     │
│  │   └─ 应用默认值       │
│  └─ create_directories() │ ◄── 创建存储目录
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ get_domain_config()     │ ◄── @lru_cache() 保证单例
│  ├─ DomainConfig()      │
│  │   └─ _load_defaults() │ ◄── 加载示例配置
│  │       ├─ 默认姿态模型  │
│  │       ├─ 示例区域      │
│  │       └─ 示例路由器    │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ get_config_manager()    │ ◄── 可选，统一门面
│  └─ ConfigManager()     │
│      ├─ 懒加载 settings │
│      └─ 懒加载 domains  │
└─────────────────────────┘
```

**关键代码路径**:
- `v1/src/config/settings.py:383-388` - `get_settings()` 缓存实现
- `v1/src/config/domains.py:428-431` - `get_domain_config()` 缓存实现
- `v1/src/config/settings.py:158-162` - Pydantic SettingsConfigDict 配置

#### 3.1.2 配置验证流程

```
┌─────────────────────────────────────────┐
│ validate_settings(settings)             │
│  ├─ 生产环境检查 (is_production)         │
│  │   ├─ secret_key 必须设置             │
│  │   ├─ database_url 必须设置            │
│  │   ├─ debug 必须关闭                   │
│  │   ├─ allowed_hosts 不能为 *          │
│  │   └─ cors_origins 不能为 *           │
│  └─ 存储目录创建测试                      │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ DomainConfig.validate_configuration()   │
│  ├─ 验证区域引用的路由器存在性            │
│  ├─ 验证路由器网络参数完整性              │
│  └─ 验证姿态模型文件存在性                │
└─────────────────────────────────────────┘
```

**关键代码路径**:
- `v1/src/config/settings.py:410-437` - `validate_settings()` 函数
- `v1/src/config/domains.py:356-383` - `DomainConfig.validate_configuration()`

#### 3.1.3 数据库 URL 构建流程

```python
# v1/src/config/settings.py:260-278
def get_database_url(self) -> str:
    # 1. 优先使用完整 URL
    if self.database_url:
        return self.database_url
    
    # 2. 从组件构建 PostgreSQL URL
    if self.db_host and self.db_name and self.db_user:
        return f"postgresql://{self.db_user}:{password_part}@{self.db_host}:{self.db_port}/{self.db_name}"
    
    # 3. 开发环境使用 SQLite
    if self.is_development:
        return f"sqlite:///{self.data_storage_path}/wifi_densepose.db"
    
    # 4. 生产环境启用故障转移
    if self.enable_database_failsafe:
        return f"sqlite:///{self.sqlite_fallback_path}"
    
    raise ValueError("Database URL must be configured...")
```

### 3.2 数据结构

#### 3.2.1 Settings 类结构

```python
class Settings(BaseSettings):
    # 使用 Field 定义字段元数据
    app_name: str = Field(default="WiFi-DensePose API", description="...")
    
    # 使用 field_validator 进行自定义验证
    @field_validator("environment")
    @classmethod
    def validate_environment(cls, v):
        allowed = ["development", "staging", "production"]
        if v not in allowed:
            raise ValueError(f"Environment must be one of: {allowed}")
        return v
    
    # 使用 SettingsConfigDict 配置加载行为
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False
    )
```

#### 3.2.2 DomainConfig 类结构

```python
class DomainConfig:
    def __init__(self):
        self.zones: Dict[str, ZoneConfig] = {}
        self.routers: Dict[str, RouterConfig] = {}
        self.pose_models: Dict[str, PoseModelConfig] = {}
        self.streaming = StreamingConfig()
        self.alerts = AlertConfig()
        self._load_defaults()
```

#### 3.2.3 ZoneConfig Dataclass

```python
@dataclass
class ZoneConfig:
    zone_id: str
    name: str
    zone_type: ZoneType
    # 物理边界 (米)
    x_min: float = 0.0
    x_max: float = 10.0
    y_min: float = 0.0
    y_max: float = 10.0
    z_min: float = 0.0
    z_max: float = 3.0
    # 检测设置
    confidence_threshold: float = 0.5
    max_persons: int = 5
    # 硬件分配
    primary_router: Optional[str] = None
    secondary_routers: List[str] = field(default_factory=list)
```

### 3.3 配置协议

#### 3.3.1 环境变量映射协议

Pydantic-Settings 自动将环境变量映射到字段：

| 环境变量 | 字段名 | 示例值 |
|---------|-------|-------|
| `APP_NAME` | `app_name` | `WiFi-DensePose API` |
| `SECRET_KEY` | `secret_key` | `your-secret-key` |
| `DATABASE_URL` | `database_url` | `postgresql://...` |
| `REDIS_URL` | `redis_url` | `redis://localhost:6379` |
| `LOG_LEVEL` | `log_level` | `INFO` |
| `MOCK_HARDWARE` | `mock_hardware` | `false` |

#### 3.3.2 配置文件加载协议

```python
# 支持从指定文件加载
settings = Settings(_env_file="production.env")

# 或通过 loader 函数
load_settings_from_file(file_path: str) -> Settings
```

#### 3.3.3 测试配置协议

```python
def get_test_settings() -> Settings:
    """返回隔离的测试配置"""
    return Settings(
        environment="testing",
        debug=True,
        secret_key="test-secret-key",
        database_url="sqlite:///:memory:",
        mock_hardware=True,
        mock_pose_data=True,
        enable_test_endpoints=True,
        log_level="DEBUG"
    )
```

### 3.4 命令/接口

#### 3.4.1 公共 API

```python
# v1/src/config/__init__.py
__all__ = ["get_settings", "Settings", "DomainConfig", "get_domain_config"]

# 主要导出函数
from .settings import get_settings, Settings
from .domains import DomainConfig, get_domain_config
```

#### 3.4.2 CLI 集成

```python
# v1/src/cli.py
from src.config.settings import get_settings, load_settings_from_file

@click.group()
@click.option('--config', '-c', type=click.Path(exists=True))
def cli(ctx, config):
    settings = load_settings_from_file(config) if config else get_settings()
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 职责 |
|---------|------|------|
| `v1/src/config/settings.py` | 437 | Pydantic 应用设置，环境变量管理 |
| `v1/src/config/domains.py` | 481 | 领域配置，业务实体定义 |
| `v1/src/config/config.py` | 310 | 统一配置门面，ConfigManager |
| `v1/src/config/__init__.py` | 8 | 包导出定义 |

### 4.2 调用方分析

#### 4.2.1 直接依赖模块

```
v1/src/main.py:17
    └── from src.config.settings import get_settings, validate_settings
    └── 应用入口，初始化时验证配置

v1/src/app.py:16
    └── from src.config.settings import Settings
    └── FastAPI 应用工厂，创建应用实例

v1/src/api/main.py:18-19
    └── from src.config.settings import get_settings
    └── from src.config.domains import get_domain_config
    └── API 层初始化服务

v1/src/api/dependencies.py:12-13
    └── from src.config.settings import get_settings
    └── from src.config.domains import get_domain_config
    └── 依赖注入容器，服务生命周期管理

v1/src/logger.py:14
    └── from src.config.settings import Settings
    └── 日志配置，格式化器和处理器设置

v1/src/database/connection.py:19
    └── from src.config.settings import Settings
    └── 数据库连接管理，连接池配置

v1/src/middleware/auth.py:15
    └── from src.config.settings import Settings
    └── JWT 认证中间件

v1/src/middleware/rate_limit.py:16
    └── from src.config.settings import Settings
    └── 速率限制中间件

v1/src/services/pose_service.py:17-18
    └── from src.config.settings import Settings
    └── from src.config.domains import DomainConfig
    └── 姿态估计服务

v1/src/services/hardware_service.py:13-14
    └── from src.config.settings import Settings
    └── from src.config.domains import DomainConfig
    └── 硬件接口服务

v1/src/services/stream_service.py:15-16
    └── from src.config.settings import Settings
    └── from src.config.domains import DomainConfig
    └── 流式传输服务
```

#### 4.2.2 调用热度统计

| 被导入对象 | 被导入次数 | 主要使用场景 |
|-----------|-----------|-------------|
| `get_settings` | 25+ | 全局配置访问 |
| `Settings` | 15+ | 类型注解、中间件初始化 |
| `get_domain_config` | 8+ | 领域配置访问 |
| `DomainConfig` | 5+ | 类型注解、服务初始化 |

### 4.3 关键代码片段

#### 4.3.1 缓存单例模式

```python
# v1/src/config/settings.py:383-388
@lru_cache()
def get_settings() -> Settings:
    """Get cached settings instance."""
    settings = Settings()
    settings.create_directories()
    return settings
```

#### 4.3.2 字段验证器

```python
# v1/src/config/settings.py:164-171
@field_validator("environment")
@classmethod
def validate_environment(cls, v):
    """Validate environment setting."""
    allowed_environments = ["development", "staging", "production"]
    if v not in allowed_environments:
        raise ValueError(f"Environment must be one of: {allowed_environments}")
    return v
```

#### 4.3.3 CORS 配置动态生成

```python
# v1/src/config/settings.py:296-311
def get_cors_config(self) -> Dict[str, Any]:
    """Get CORS configuration."""
    if self.is_development:
        return {
            "allow_origins": ["*"],
            "allow_credentials": True,
            "allow_methods": ["*"],
            "allow_headers": ["*"],
        }
    
    return {
        "allow_origins": self.cors_origins,
        "allow_credentials": True,
        "allow_methods": ["GET", "POST", "PUT", "DELETE", "OPTIONS"],
        "allow_headers": ["Authorization", "Content-Type"],
    }
```

#### 4.3.4 日志配置生成

```python
# v1/src/config/settings.py:313-367
def get_logging_config(self) -> Dict[str, Any]:
    """Get logging configuration."""
    config = {
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {...},
        "handlers": {...},
        "loggers": {...}
    }
    # 动态添加文件处理器
    if self.log_file:
        config["handlers"]["file"] = {...}
    return config
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖包 | 版本 | 用途 |
|-------|------|------|
| `pydantic` | >=2.5.0 | 数据验证和序列化 |
| `pydantic-settings` | >=2.1.0 | 环境变量和配置文件管理 |
| `python-jose` | - | JWT 令牌处理 (通过 middleware 使用) |
| `passlib` | - | 密码哈希 (通过 middleware 使用) |

### 5.2 内部依赖关系

```
v1/src/config/
├── __init__.py
│   └── 导出: settings.get_settings, settings.Settings
│   └── 导出: domains.DomainConfig, domains.get_domain_config
│
├── settings.py
│   └── 依赖: pydantic, pydantic_settings
│   └── 被依赖: 几乎所有其他模块
│
├── domains.py
│   └── 依赖: pydantic, dataclasses, enum
│   └── 被依赖: api/dependencies, services/*, api/main
│
└── config.py (门面模式)
    └── 依赖: settings, domains
    └── 被依赖: 可选，用于统一配置访问
```

### 5.3 与基础设施的交互

#### 5.3.1 数据库连接初始化

```
src/config/settings.py
    │
    ├── get_database_url() ──► src/database/connection.py
    │                            └── DatabaseManager.initialize()
    │                                ├── create_async_engine(db_url)
    │                                └── 支持 PostgreSQL → SQLite 故障转移
    │
    └── get_redis_url() ─────► src/database/connection.py
                                 └── redis.asyncio.from_url(redis_url)
```

#### 5.3.2 中间件初始化

```
src/config/settings.py
    │
    ├── get_cors_config() ───► src/app.py
    │                            └── CORSMiddleware(**cors_config)
    │
    ├── Settings 实例 ───────► src/middleware/auth.py
    │                            └── TokenManager(settings)
    │
    └── Settings 实例 ───────► src/middleware/rate_limit.py
                                 └── RateLimitMiddleware(settings)
```

#### 5.3.3 服务初始化

```
src/config/settings.py + src/config/domains.py
    │
    └── src/api/dependencies.py
        ├── get_pose_service()
        │   └── PoseService(settings, domain_config)
        ├── get_stream_service()
        │   └── StreamService(settings, domain_config)
        └── get_hardware_service()
            └── HardwareService(settings, domain_config)
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 配置验证时序问题

**风险**: `get_settings()` 在首次调用时创建目录，如果在权限受限的环境中运行，可能在应用启动后期才暴露问题。

**代码位置**: `v1/src/config/settings.py:387`

```python
@lru_cache()
def get_settings() -> Settings:
    settings = Settings()
    settings.create_directories()  # 可能抛出 PermissionError
    return settings
```

**建议**: 将目录创建移到显式的初始化阶段，添加 try-except 包装。

#### 6.1.2 敏感信息泄露风险

**风险**: `Settings` 实例包含 `secret_key`, `db_password`, `redis_password` 等敏感字段，存在意外序列化泄露的风险。

**缓解措施**: 
- `v1/src/app.py:300-306` 已实现敏感字段过滤
- `v1/src/api/main.py:387-397` 开发端点已实现脱敏

**建议**: 在 `Settings` 类中添加 `model_config` 的 `json_encoders` 或自定义 `dict()` 方法，默认脱敏敏感字段。

#### 6.1.3 缓存失效问题

**风险**: `@lru_cache()` 装饰的配置获取函数在运行时不响应环境变量变化。

**代码位置**: `v1/src/config/settings.py:383`, `v1/src/config/domains.py:428`

**建议**: 
```python
# 添加显式缓存清除机制
def reload_settings() -> Settings:
    get_settings.cache_clear()
    return get_settings()
```

#### 6.1.4 循环导入风险

**风险**: `config.py` (门面) 导入 `settings` 和 `domains`，而它们可能被其他模块间接导入，存在潜在的循环导入风险。

**当前状态**: 目前未发现循环导入，但架构上存在风险。

### 6.2 边界条件

#### 6.2.1 数据库 URL 构建边界

```python
# v1/src/config/settings.py:260-278
# 边界条件测试:
# 1. database_url = "postgresql://user:pass@host/db" → 直接使用
# 2. db_host=None, db_name=None → 开发环境使用 SQLite
# 3. db_host=None, is_production=True, enable_database_failsafe=False → ValueError
```

#### 6.2.2 验证器边界

| 字段 | 有效范围 | 边界测试 |
|-----|---------|---------|
| `port` | 1-65535 | 0, 1, 65535, 65536 |
| `stream_fps` | 1-60 | 0, 1, 60, 61 |
| `confidence_threshold` | 0.0-1.0 | -0.1, 0.0, 1.0, 1.1 |
| `workers` | >=1 | 0, 1 |

### 6.3 改进建议

#### 6.3.1 配置分层架构

当前配置分散在 `settings.py` 和 `domains.py`，建议引入更清晰的层次：

```
config/
├── __init__.py
├── base.py          # 共享基类和工具
├── app/             # 应用级配置
│   ├── __init__.py
│   ├── server.py    # 服务器配置
│   ├── security.py  # 安全配置
│   └── database.py  # 数据库配置
├── domain/          # 领域级配置
│   ├── __init__.py
│   ├── zones.py     # 区域配置
│   ├── hardware.py  # 硬件配置
│   └── models.py    # 模型配置
└── manager.py       # ConfigManager 门面
```

#### 6.3.2 配置热重载支持

```python
# 建议添加
class ConfigManager:
    def __init__(self):
        self._settings: Optional[Settings] = None
        self._domain_config: Optional[DomainConfig] = None
        self._watchers: List[Callable] = []
    
    def reload(self):
        """热重载配置，通知所有观察者"""
        self._settings = None
        self._domain_config = None
        get_settings.cache_clear()
        get_domain_config.cache_clear()
        for watcher in self._watchers:
            watcher()
```

#### 6.3.3 配置文档自动生成

利用 Pydantic 的 schema 生成能力：

```python
# 添加 CLI 命令
@cli.command()
def config_schema():
    """Generate configuration JSON schema"""
    schema = Settings.model_json_schema()
    print(json.dumps(schema, indent=2))
```

#### 6.3.4 环境特定配置类

```python
# 建议添加
class DevelopmentSettings(Settings):
    model_config = SettingsConfigDict(env_file=".env.development")
    
class ProductionSettings(Settings):
    model_config = SettingsConfigDict(env_file=".env.production")
    
def get_settings_by_env() -> Settings:
    env = os.getenv("ENVIRONMENT", "development")
    settings_class = {
        "development": DevelopmentSettings,
        "production": ProductionSettings,
    }.get(env, Settings)
    return settings_class()
```

#### 6.3.5 配置加密支持

对于敏感字段，建议支持加密存储：

```python
from pydantic import SecretStr

class Settings(BaseSettings):
    secret_key: SecretStr = Field(..., description="Secret key")
    db_password: SecretStr = Field(default=None, description="Database password")
    # SecretStr 在打印和序列化时自动脱敏
```

### 6.4 测试覆盖建议

当前测试文件 `v1/tests/integration/test_full_system_integration.py` 包含配置管理集成测试，但建议增加：

1. **单元测试**: 各验证器的边界条件测试
2. **配置加载测试**: `.env` 文件解析优先级测试
3. **故障转移测试**: PostgreSQL 不可用时 SQLite 回退测试
4. **并发测试**: 多线程环境下 `@lru_cache` 行为测试

---

## 7. 总结

`v1/src/config/` 是 WiFi-DensePose 项目的**配置中枢**，采用分层架构设计：

1. **settings.py**: 基于 Pydantic-Settings 的应用级配置，支持环境变量、文件加载和自动验证
2. **domains.py**: 基于 dataclass/Pydantic 的领域配置，定义业务实体和规则
3. **config.py**: 门面模式封装，提供统一的配置访问和验证接口

**核心设计亮点**:
- `@lru_cache()` 实现配置单例，避免重复解析
- 分层验证（字段级、业务级、环境级）
- 故障转移支持（PostgreSQL → SQLite）
- 敏感信息脱敏机制

**主要风险点**:
- 缓存失效机制不完善
- 目录创建时序可能导致启动失败
- 敏感字段存在意外序列化风险

**改进方向**:
- 配置热重载支持
- 更细粒度的配置分层
- 配置文档自动生成
- 加密字段支持
