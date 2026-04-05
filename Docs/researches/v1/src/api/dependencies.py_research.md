# v1/src/api/dependencies.py 研究文档

## 场景与职责

`v1/src/api/dependencies.py` 是 WiFi-DensePose API 的核心依赖注入模块，基于 FastAPI 的依赖注入系统实现。该模块承担以下关键职责：

1. **服务实例管理**: 提供单例模式的服务实例（PoseService、StreamService、HardwareService）
2. **认证与授权**: 实现 JWT 认证、用户权限检查、区域/路由器访问控制
3. **请求参数处理**: 提供分页参数、查询过滤器的依赖
4. **WebSocket 认证**: 支持 WebSocket 连接的认证
5. **服务健康检查**: 提供服务健康状态检查依赖
6. **开发环境控制**: 限制某些端点仅在开发环境可用

## 功能点目的

### 1. 服务依赖注入
- 使用 `@lru_cache()` 装饰器确保服务实例单例
- 统一管理服务的创建和配置注入
- 支持从 `settings` 和 `domain_config` 获取配置

### 2. 认证授权体系
- **JWT Bearer Token 认证**: 通过 `HTTPBearer` 实现
- **多级权限控制**: 普通用户、活跃用户、管理员三级
- **细粒度权限**: 支持基于权限字符串的访问控制

### 3. 区域/设备访问控制
- 验证区域/路由器存在性
- 检查启用状态
- 用户级别的访问权限验证

### 4. 请求处理辅助
- 分页参数验证与处理
- 查询过滤器（时间范围、置信度、活动类型）
- 速率限制检查

## 具体技术实现

### 关键流程

#### 1. 服务实例获取流程
```python
@lru_cache()
def get_pose_service() -> PoseService:
    settings = get_settings()          # 获取应用配置
    domain_config = get_domain_config() # 获取域配置
    return PoseService(settings=settings, domain_config=domain_config)
```

#### 2. 用户认证流程
```python
async def get_current_user(request: Request, credentials: Optional[HTTPAuthorizationCredentials] = Depends(security)):
    # 1. 检查认证是否启用
    if not settings.enable_authentication:
        return None
    
    # 2. 检查中间件已设置的用户
    if hasattr(request.state, 'user') and request.state.user:
        return request.state.user
    
    # 3. 验证 JWT Token（开发/生产环境不同处理）
    # 开发环境：拒绝（要求配置 JWT 或禁用认证）
    # 生产环境：要求配置 JWT_SECRET 和 JWT_ALGORITHM
```

#### 3. 区域访问验证流程
```python
async def validate_zone_access(zone_id: str, current_user: Optional[Dict[str, Any]] = Depends(get_current_user)):
    # 1. 获取域配置
    domain_config = get_domain_config()
    
    # 2. 验证区域存在性
    zone = domain_config.get_zone(zone_id)
    if not zone:
        raise HTTPException(status_code=404, detail=f"Zone '{zone_id}' not found")
    
    # 3. 检查区域启用状态
    if not zone.enabled:
        raise HTTPException(status_code=403, detail=f"Zone '{zone_id}' is disabled")
    
    # 4. 验证用户权限（如启用认证）
    if current_user and not current_user.get("is_admin", False):
        user_zones = current_user.get("zones", [])
        if user_zones and zone_id not in user_zones:
            raise HTTPException(status_code=403, detail=f"Access denied to zone '{zone_id}'")
```

### 数据结构

#### PaginationParams 类
```python
class PaginationParams:
    page: int      # 页码（>= 1）
    size: int      # 每页大小（>= 1, <= max_size）
    offset: int    # 数据库偏移量 = (page - 1) * size
    limit: int     # 数据库限制 = size
```

#### QueryFilters 类
```python
class QueryFilters:
    start_time: Optional[str]      # 开始时间
    end_time: Optional[str]        # 结束时间
    min_confidence: Optional[float] # 最小置信度 [0.0, 1.0]
    activity: Optional[str]        # 活动类型过滤
```

### 关键配置项

| 配置项 | 来源 | 用途 |
|-------|------|------|
| `enable_authentication` | settings | 控制认证是否启用 |
| `is_development` | settings | 区分开发/生产环境处理 |
| `secret_key` | settings | JWT 验证密钥 |
| `jwt_algorithm` | settings | JWT 算法（默认 HS256）|

## 关键代码路径与文件引用

### 依赖关系图

```
dependencies.py
    ├── 上游依赖（被调用）
    │   ├── src.config.settings.get_settings
    │   ├── src.config.domains.get_domain_config
    │   ├── src.services.pose_service.PoseService
    │   ├── src.services.stream_service.StreamService
    │   └── src.services.hardware_service.HardwareService
    │
    └── 下游调用（调用方）
        ├── routers/pose.py (所有端点)
        ├── routers/stream.py (所有端点)
        ├── routers/health.py (部分端点)
        └── middleware/auth.py (认证中间件)
```

### 核心依赖函数使用矩阵

| 依赖函数 | 被使用位置 | 用途 |
|---------|-----------|------|
| `get_pose_service` | routers/pose.py | 姿态估计端点 |
| `get_stream_service` | routers/stream.py | 流处理端点 |
| `get_hardware_service` | routers/pose.py | 硬件服务（校准）|
| `get_current_user` | 所有路由 | 获取当前用户 |
| `require_auth` | 敏感端点 | 强制认证 |
| `get_admin_user` | 管理端点 | 管理员权限 |
| `validate_zone_access` | 区域相关端点 | 区域访问控制 |
| `get_pagination_params` | 列表端点 | 分页处理 |

## 依赖与外部交互

### 外部库依赖

| 库 | 用途 |
|---|------|
| `fastapi.Depends` | 依赖注入核心 |
| `fastapi.HTTPException` | HTTP 异常处理 |
| `fastapi.security.HTTPBearer` | JWT Bearer Token 认证 |
| `functools.lru_cache` | 服务实例缓存 |

### 内部模块依赖

```python
from src.config.settings import get_settings          # 应用配置
from src.config.domains import get_domain_config      # 域配置
from src.services.pose_service import PoseService     # 姿态服务
from src.services.stream_service import StreamService # 流服务
from src.services.hardware_service import HardwareService  # 硬件服务
```

## 风险、边界与改进建议

### 潜在风险

1. **JWT 验证未完整实现**
   - 当前代码在开发环境和生产环境都直接抛出 401 错误
   - 实际的 JWT 验证逻辑需要开发者自行实现
   - **风险等级**: 高
   - **建议**: 实现完整的 JWT 验证逻辑或集成身份提供商

2. **内存缓存限制**
   - `@lru_cache()` 在进程间不共享
   - 多 worker 部署时每个进程有独立的服务实例
   - **风险等级**: 中
   - **建议**: 考虑使用外部缓存（Redis）存储服务状态

3. **WebSocket Token 验证缺失**
   - `get_websocket_user` 函数始终返回 None
   - WebSocket 连接缺乏有效认证
   - **风险等级**: 高
   - **建议**: 实现 WebSocket Token 验证机制

4. **硬编码的权限逻辑**
   - 权限检查逻辑分散在各个依赖函数中
   - 缺乏统一的权限管理系统
   - **风险等级**: 中

### 边界条件

1. **认证禁用模式**
   - 当 `enable_authentication=False` 时，所有认证依赖返回 None
   - 需要确保下游代码正确处理 None 值

2. **开发环境特殊处理**
   - 开发环境拒绝 JWT 认证，强制要求配置或禁用
   - 防止开发者误以为有默认用户

3. **并发访问**
   - 服务实例使用 `@lru_cache()` 缓存，但内部状态需要线程安全
   - `PoseService` 等服务的内部状态修改需要考虑并发

### 改进建议

1. **实现完整的 JWT 验证**
   ```python
   async def get_current_user(credentials: Optional[HTTPAuthorizationCredentials] = Depends(security)):
       if not credentials:
           return None
       try:
           payload = jwt.decode(credentials.credentials, settings.secret_key, algorithms=[settings.jwt_algorithm])
           return payload
       except JWTError:
           raise HTTPException(status_code=401, detail="Invalid token")
   ```

2. **添加 RBAC 权限系统**
   ```python
   class PermissionChecker:
       def __init__(self, required_permissions: List[str]):
           self.required_permissions = required_permissions
       
       async def __call__(self, user: Dict = Depends(get_current_active_user)):
           user_permissions = user.get("permissions", [])
           if not all(p in user_permissions for p in self.required_permissions):
               raise HTTPException(status_code=403, detail="Insufficient permissions")
   ```

3. **实现 WebSocket Token 验证**
   ```python
   async def get_websocket_user(websocket_token: Optional[str] = None):
       if not settings.enable_authentication:
           return None
       if not websocket_token:
           return None
       try:
           payload = jwt.decode(websocket_token, settings.secret_key, algorithms=[settings.jwt_algorithm])
           return payload
       except JWTError:
           return None
   ```

4. **添加依赖注入测试工具**
   ```python
   def override_dependency(dependency, override):
       """测试时覆盖依赖"""
       app.dependency_overrides[dependency] = override
   ```

5. **优化服务生命周期管理**
   - 考虑使用上下文管理器管理服务的初始化和关闭
   - 添加服务健康检查依赖的缓存机制
