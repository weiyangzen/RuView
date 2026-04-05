# v1/src/api/dependencies.py 研究文档

## 场景与职责

`v1/src/api/dependencies.py` 是 WiFi-DensePose API 的依赖注入核心模块，实现了 FastAPI 的依赖注入系统。该文件负责：

1. **服务实例管理**：通过 `@lru_cache()` 装饰器提供单例模式的服务实例（PoseService、StreamService、HardwareService）
2. **认证与授权**：实现 JWT Bearer Token 认证、用户权限检查、区域/路由器访问控制
3. **请求处理辅助**：提供分页参数、查询过滤器、速率限制检查等通用依赖
4. **WebSocket 认证**：支持 WebSocket 连接的用户认证

该模块是 API 层的核心基础设施，被所有 Router 模块广泛使用，确保请求处理的一致性、安全性和可测试性。

## 功能点目的

### 1. 服务依赖管理
- 提供缓存的服务实例，避免重复创建
- 统一管理服务的配置注入（Settings + DomainConfig）

### 2. 认证系统
- `get_current_user`: 获取当前认证用户（可选认证）
- `get_current_active_user`: 获取当前活跃用户（强制认证）
- `get_admin_user`: 获取管理员用户（强制管理员权限）
- `require_auth`: 强制认证装饰器

### 3. 权限控制
- `require_permission`: 权限检查工厂函数
- `validate_zone_access`: 区域访问验证
- `validate_router_access`: 路由器访问验证

### 4. 请求处理
- `PaginationParams`: 分页参数验证类
- `QueryFilters`: 查询过滤器类
- `check_rate_limit`: 速率限制检查

### 5. 开发与调试
- `development_only`: 仅开发环境访问限制

## 具体技术实现

### 关键数据结构

#### 1. HTTPBearer 安全方案
```python
security = HTTPBearer(auto_error=False)
```
- `auto_error=False`: 未提供凭证时不自动抛出异常，允许可选认证

#### 2. 分页参数类
```python
class PaginationParams:
    page: int = 1          # 当前页码
    size: int = 20         # 每页大小
    max_size: int = 100    # 最大每页大小
    offset: int           # 计算属性: (page - 1) * size
    limit: int            # 计算属性: 等于 size
```

#### 3. 查询过滤器类
```python
class QueryFilters:
    start_time: Optional[str] = None
    end_time: Optional[str] = None
    min_confidence: Optional[float] = None  # 范围验证: 0.0 ~ 1.0
    activity: Optional[str] = None
```

### 关键流程

#### 服务实例获取流程
```
get_pose_service()
    ├── 调用 get_settings() 获取配置
    ├── 调用 get_domain_config() 获取域配置
    └── 返回 PoseService(settings, domain_config) 单例
        └── @lru_cache() 确保实例缓存
```

#### 认证流程
```
get_current_user(request, credentials)
    ├── 检查 settings.enable_authentication
    │   └── False → 返回 None (跳过认证)
    ├── 检查 request.state.user (中间件已设置)
    │   └── 存在 → 返回缓存的用户
    ├── 检查 credentials
    │   └── None → 返回 None
    └── 验证 JWT Token
        ├── 开发环境 → 返回 401 (JWT未配置)
        └── 生产环境 → 返回 401 (JWT未配置)
```

**注意**：当前实现中 JWT 验证逻辑未完成，开发环境和生产环境都会返回 401 错误。

#### 区域访问验证流程
```
validate_zone_access(zone_id, current_user)
    ├── 调用 get_domain_config() 获取域配置
    ├── 检查 zone 是否存在
    │   └── 不存在 → 404 Not Found
    ├── 检查 zone 是否启用
    │   └── 禁用 → 403 Forbidden
    └── 检查用户权限 (如果认证启用)
        ├── 管理员 → 允许访问
        └── 普通用户 → 检查用户 zones 列表
            └── 无权限 → 403 Forbidden
```

### 核心函数详解

#### 服务工厂函数（带缓存）
```python
@lru_cache()
def get_pose_service() -> PoseService:
    settings = get_settings()
    domain_config = get_domain_config()
    return PoseService(settings=settings, domain_config=domain_config)
```
- 使用 `functools.lru_cache()` 实现单例模式
- 三个服务（PoseService、StreamService、HardwareService）使用相同模式

#### 权限检查工厂
```python
def require_permission(permission: str):
    async def check_permission(current_user: Dict) -> Dict:
        # 管理员拥有所有权限
        if current_user.get("is_admin", False):
            return current_user
        # 检查特定权限
        if permission not in current_user.get("permissions", []):
            raise HTTPException(status_code=403, detail=f"Permission '{permission}' required")
        return current_user
    return check_permission
```
- 返回依赖函数，支持 FastAPI 的依赖注入系统
- 支持权限继承（管理员自动拥有所有权限）

## 关键代码路径与文件引用

### 被调用方（调用 dependencies.py 的文件）

| 文件路径 | 导入的依赖 | 用途 |
|---------|-----------|------|
| `v1/src/api/main.py` | `get_pose_service`, `get_stream_service`, `get_hardware_service` | 服务初始化 |
| `v1/src/api/routers/pose.py` | `get_pose_service`, `get_hardware_service`, `get_current_user`, `require_auth` | 姿态估计端点 |
| `v1/src/api/routers/stream.py` | `get_stream_service`, `get_pose_service`, `get_current_user_ws`, `require_auth` | 流处理端点 |
| `v1/src/api/routers/health.py` | `get_current_user` | 健康检查端点 |

### 依赖的外部模块

| 模块 | 用途 |
|-----|------|
| `src.config.settings.get_settings` | 获取应用配置 |
| `src.config.domains.get_domain_config` | 获取域配置 |
| `src.services.pose_service.PoseService` | 姿态估计服务 |
| `src.services.stream_service.StreamService` | 流处理服务 |
| `src.services.hardware_service.HardwareService` | 硬件接口服务 |

### 导入关系图

```
dependencies.py
    ├── imports:
    │   ├── src.config.settings.get_settings
    │   ├── src.config.domains.get_domain_config
    │   ├── src.services.pose_service.PoseService
    │   ├── src.services.stream_service.StreamService
    │   └── src.services.hardware_service.HardwareService
    └── used by:
        ├── src.api.main
        ├── src.api.routers.pose
        ├── src.api.routers.stream
        └── src.api.routers.health
```

## 依赖与外部交互

### FastAPI 集成

依赖函数遵循 FastAPI 的依赖注入协议：
```python
async def dependency_name(
    param: Type = Depends(another_dependency)
) -> ReturnType:
    ...
```

### 配置系统交互

```python
settings = get_settings()  # 获取全局配置
domain_config = get_domain_config()  # 获取域配置
```

配置项使用：
- `settings.enable_authentication`: 控制认证开关
- `settings.is_development`: 区分开发和生产环境
- `settings.enable_rate_limiting`: 控制限流开关

### 服务层交互

服务实例通过依赖注入传递给路由处理函数：
```python
@router.get("/current")
async def get_current_pose(
    pose_service: PoseService = Depends(get_pose_service)
):
    return await pose_service.estimate_poses()
```

## 风险、边界与改进建议

### 当前风险

#### 1. **JWT 认证未实现**
```python
# 当前代码 (line 83-109)
if settings.is_development:
    raise HTTPException(status_code=401, detail="JWT authentication is not configured...")
else:
    raise HTTPException(status_code=401, detail="JWT authentication is not configured...")
```
- **风险**：认证功能完全不可用，任何需要认证的端点都会返回 401
- **影响**：生产环境无法使用需要认证的 API

#### 2. **WebSocket 认证不完整**
```python
# line 437
logger.warning("WebSocket token validation requires JWT configuration. Rejecting token.")
return None
```
- WebSocket 连接无法完成认证流程

#### 3. **硬编码的验证逻辑**
- `validate_zone_access` 和 `validate_router_access` 中有重复的权限检查逻辑
- 区域和路由器的访问控制模式高度相似，存在代码重复

#### 4. **缺少速率限制实现**
```python
async def check_rate_limit(request, current_user):
    if not settings.enable_rate_limiting:
        return True
    # Rate limiting is handled by middleware
    return True
```
- 该依赖实际上不做任何检查，完全依赖中间件

### 边界条件

1. **并发访问**：`@lru_cache()` 确保服务单例，但服务内部需要处理并发
2. **配置变更**：配置变更后需要重启服务才能生效（缓存不会自动刷新）
3. **认证禁用**：当 `enable_authentication=False` 时，所有用户相关依赖返回 `None`

### 改进建议

#### 1. 实现 JWT 验证
```python
from jose import jwt, JWTError

async def get_current_user(request: Request, credentials: Optional[HTTPAuthorizationCredentials] = Depends(security)):
    if not settings.enable_authentication:
        return None
    
    if not credentials:
        return None
    
    try:
        payload = jwt.decode(
            credentials.credentials,
            settings.secret_key,
            algorithms=[settings.jwt_algorithm]
        )
        user_id = payload.get("sub")
        if user_id is None:
            raise HTTPException(status_code=401, detail="Invalid token")
        return {
            "id": user_id,
            "is_admin": payload.get("is_admin", False),
            "permissions": payload.get("permissions", []),
            "zones": payload.get("zones", []),
            "routers": payload.get("routers", [])
        }
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")
```

#### 2. 抽象访问控制逻辑
```python
async def validate_resource_access(
    resource_id: str,
    resource_type: str,  # "zone" or "router"
    current_user: Optional[Dict],
    getter_func: Callable
) -> str:
    """通用资源访问验证"""
    resource = getter_func(resource_id)
    if not resource:
        raise HTTPException(status_code=404, detail=f"{resource_type} '{resource_id}' not found")
    if not resource.enabled:
        raise HTTPException(status_code=403, detail=f"{resource_type} '{resource_id}' is disabled")
    
    if current_user and not current_user.get("is_admin", False):
        user_resources = current_user.get(f"{resource_type}s", [])
        if user_resources and resource_id not in user_resources:
            raise HTTPException(status_code=403, detail=f"Access denied to {resource_type} '{resource_id}'")
    
    return resource_id
```

#### 3. 添加配置热重载支持
```python
from functools import lru_cache
import time

class CachedSettings:
    _instance = None
    _last_refresh = 0
    _refresh_interval = 60  # seconds
    
    @classmethod
    def get(cls):
        now = time.time()
        if cls._instance is None or (now - cls._last_refresh) > cls._refresh_interval:
            cls._instance = get_settings()
            cls._last_refresh = now
        return cls._instance
```

#### 4. 完善 WebSocket 认证
```python
async def get_websocket_user(websocket_token: Optional[str] = None) -> Optional[Dict[str, Any]]:
    settings = get_settings()
    
    if not settings.enable_authentication:
        return None
    
    if not websocket_token:
        return None
    
    try:
        payload = jwt.decode(
            websocket_token,
            settings.secret_key,
            algorithms=[settings.jwt_algorithm]
        )
        return {
            "id": payload.get("sub"),
            "is_admin": payload.get("is_admin", False),
            # ...
        }
    except JWTError:
        return None
```

#### 5. 添加依赖测试工具
```python
# 用于测试的 mock 依赖
async def mock_current_user():
    return {
        "id": "test-user",
        "is_admin": True,
        "permissions": ["*"],
        "zones": ["*"],
        "routers": ["*"]
    }

# 在测试中使用
app.dependency_overrides[get_current_active_user] = mock_current_user
```

### 维护注意事项

1. **配置变更同步**：修改配置字段后需要检查所有使用 `get_settings()` 的依赖函数
2. **服务接口变更**：服务类构造函数变更需要同步修改对应的工厂函数
3. **权限模型扩展**：新增权限类型需要在 `require_permission` 和相关验证函数中考虑
4. **认证方式扩展**：未来添加 OAuth、API Key 等认证方式时需要重构认证依赖
