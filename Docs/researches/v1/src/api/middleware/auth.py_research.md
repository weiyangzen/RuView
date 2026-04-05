# v1/src/api/middleware/auth.py 研究文档

## 场景与职责

该文件实现 WiFi-DensePose API 的 JWT 认证中间件，基于 FastAPI 的 `BaseHTTPMiddleware` 构建。负责处理所有 HTTP 请求的认证流程，包括令牌提取、验证、用户状态注入，以及公开/受保护路径的访问控制。

**核心职责：**
- 拦截所有 HTTP 请求进行认证检查
- 从多来源（Header、Query、Cookie）提取 JWT Token
- 验证 Token 有效性和过期时间
- 将用户信息注入请求状态（`request.state.user`）
- 区分公开路径和受保护路径的访问策略
- 提供 Token 黑名单和 API Key 认证辅助类

## 功能点目的

### 1. AuthMiddleware 类 - 主中间件

**目的：** 实现完整的请求认证流程

**关键设计：**
- 继承 `BaseHTTPMiddleware`，符合 FastAPI/Starlette 中间件规范
- 硬编码公开路径集合，避免对静态资源和健康检查端点的认证开销
- 硬编码受保护路径集合，明确需要认证的 API 端点
- 支持三种 Token 提取方式，适配不同客户端场景

### 2. TokenBlacklist 类 - Token 黑名单

**目的：** 支持用户登出功能，使已颁发的 Token 失效

**设计特点：**
- 内存存储（`set()`），简单高效
- 定时清理机制（1小时），防止内存无限增长
- 注意：多实例部署时内存不共享，需改用 Redis 等分布式存储

### 3. SecurityHeaders 类 - 安全响应头

**目的：** 为所有响应添加安全相关的 HTTP 头

**覆盖的头：**
- `X-Content-Type-Options: nosniff` - 防止 MIME 类型嗅探
- `X-Frame-Options: DENY` - 防止点击劫持
- `X-XSS-Protection: 1; mode=block` - XSS 过滤
- `Referrer-Policy: strict-origin-when-cross-origin` - 控制 Referrer 信息
- `Content-Security-Policy` - 限制资源加载来源

### 4. APIKeyAuth 类 - API Key 认证

**目的：** 为服务间通信提供替代认证方式

**适用场景：**
- 微服务间内部调用
- 第三方服务集成
- 不需要用户上下文的自动化脚本

## 具体技术实现

### 关键流程

#### 认证流程（dispatch 方法）

```
1. 检查是否为公开路径 → 是则直接放行
2. 从请求中提取 Token
3. 验证 Token 有效性
4. 将用户信息注入 request.state
5. 调用下一个中间件/处理器
6. 添加认证相关响应头
```

#### Token 提取优先级（_extract_token）

```
1. Authorization Header (Bearer token)
2. Query Parameter (token=xxx) - 用于 WebSocket
3. Cookie (access_token)
```

#### Token 验证流程（_verify_token）

```
1. 使用 PyJWT (python-jose) 解码 Token
2. 验证签名（使用 settings.secret_key）
3. 检查过期时间（exp claim）
4. 提取用户 ID（sub claim）
5. 构建用户数据对象
```

### 数据结构

#### 公开路径集合
```python
self.public_paths = {
    "/", "/docs", "/redoc", "/openapi.json",
    "/health", "/ready", "/live", "/version", "/metrics"
}
```

#### 受保护路径集合
```python
self.protected_paths = {
    "/api/v1/pose/analyze",
    "/api/v1/pose/calibrate",
    "/api/v1/pose/historical",
    "/api/v1/stream/start",
    "/api/v1/stream/stop",
    "/api/v1/stream/clients",
    "/api/v1/stream/broadcast"
}
```

#### 用户数据结构
```python
user_data = {
    "id": user_id,
    "username": payload.get("username"),
    "email": payload.get("email"),
    "is_admin": payload.get("is_admin", False),
    "permissions": payload.get("permissions", []),
    "accessible_zones": payload.get("accessible_zones", []),
    "token_issued_at": payload.get("iat"),
    "token_expires_at": payload.get("exp"),
    "session_id": payload.get("session_id")
}
```

### 协议与算法

| 组件 | 技术 | 说明 |
|------|------|------|
| JWT 库 | `python-jose` | Token 编码/解码 |
| 算法 | HS256 (HMAC-SHA256) | 对称签名算法 |
| 中间件基类 | `starlette.middleware.base.BaseHTTPMiddleware` | ASGI 中间件规范 |

## 关键代码路径与文件引用

### 调用方

```
v1/src/api/main.py (行21-22, 152-156)
├── from src.api.middleware.auth import AuthMiddleware
└── app.add_middleware(AuthMiddleware)  # 条件添加
```

### 被调用方/依赖

```
v1/src/config/settings.py
├── get_settings() → 获取 secret_key, jwt_algorithm 等配置
```

### 测试文件

```
v1/tests/integration/test_authentication.py (571行)
├── MockJWTToken 类 - 模拟 JWT 令牌
├── TestJWTAuthentication - Token 创建/验证/过期测试
├── TestUserAuthentication - 用户认证场景测试
└── TestAuthorizationDependencies - 权限依赖测试

v1/test_auth_rate_limit.py (483行)
├── AuthRateLimitTester 类 - 集成测试工具
├── test_authentication_headers() - 认证头格式测试
└── test_authentication_states() - 认证开关状态测试
```

### 平行实现（重复代码）

```
v1/src/middleware/auth.py (457行)
├── AuthenticationMiddleware 类 - 功能更完整的实现
├── TokenManager 类 - Token 管理
├── UserManager 类 - 用户管理（含密码哈希）
└── 支持登录/注册/刷新 Token 等完整功能
```

## 依赖与外部交互

### 外部依赖

| 包 | 用途 | 版本约束 |
|----|------|----------|
| `fastapi` | Request/Response 类型，JSONResponse | >=0.100.0 |
| `starlette` | BaseHTTPMiddleware | 随 FastAPI |
| `python-jose` | JWT 编码/解码 | [jwt]  extras |

### 内部依赖

```python
from src.config.settings import get_settings  # 配置获取
```

### 配置项

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `secret_key` | 必填 | JWT 签名密钥 |
| `jwt_algorithm` | HS256 | JWT 算法 |
| `enable_authentication` | True | 认证开关 |

## 风险、边界与改进建议

### 当前风险

1. **重复实现问题**
   - 与 `src/middleware/auth.py` 功能重叠
   - 两个中间件类可能同时被添加，导致重复认证检查
   - 维护成本高，bug 修复需要同步两处

2. **内存黑名单限制**
   ```python
   # TokenBlacklist 使用内存存储
   self._blacklisted_tokens = set()
   ```
   - 多实例部署时黑名单不共享
   - 用户在一个实例登出，其他实例 Token 仍然有效
   - 建议：使用 Redis 等分布式存储

3. **硬编码路径维护困难**
   ```python
   # 公开路径和受保护路径硬编码
   self.public_paths = {...}
   self.protected_paths = {...}
   ```
   - 新增端点需要修改中间件代码
   - 容易遗漏，导致安全漏洞或不必要的认证开销
   - 建议：使用装饰器或配置驱动的方式

4. **TODO 未实现 - 安全监控**
   ```python
   # TODO: Wire up authentication event logging...
   ```
   - 登录失败、Token 过期等安全事件未记录
   - 无法检测暴力破解等攻击

### 边界情况

1. **Token 过期处理**
   ```python
   exp = payload.get("exp")
   if exp and datetime.utcnow() > datetime.fromtimestamp(exp):
       raise ValueError("Token expired")
   ```
   - 已正确处理过期检查
   - 但时区处理可能有问题（应使用 UTC）

2. **并发请求**
   - 中间件是异步的，支持并发
   - 但内存中的 `token_blacklist` 不是线程安全的

3. **大 Token 处理**
   - Cookie 有大小限制（4KB）
   - 如果用户数据过多，Token 可能超出限制

### 改进建议

1. **合并中间件实现**
   ```python
   # 建议统一使用 src/middleware/auth.py
   # 因其功能更完整（含 UserManager、TokenManager）
   ```

2. **使用 Redis 黑名单**
   ```python
   import redis
   
   class TokenBlacklist:
       def __init__(self, redis_client: redis.Redis):
           self._redis = redis_client
           
       def add_token(self, token: str, expires_in: int):
           # 使用 Token 的 exp 作为 Redis TTL
           self._redis.setex(f"blacklist:{token}", expires_in, "1")
           
       def is_blacklisted(self, token: str) -> bool:
           return self._redis.exists(f"blacklist:{token}") > 0
   ```

3. **配置化路径管理**
   ```python
   # settings.py
   class Settings(BaseSettings):
       public_paths: List[str] = Field(default=["/health", "/docs"])
       protected_paths: List[str] = Field(default=["/api/v1/*"])
   
   # 或使用装饰器
   @public
   @app.get("/health")
   async def health_check():
       pass
   ```

4. **实现安全事件日志**
   ```python
   async def dispatch(self, request: Request, call_next):
       # ... 现有代码 ...
       except Exception as e:
           logger.warning(f"Token validation failed: {e}")
           # 添加安全事件日志
           await self._log_security_event(
               event_type="auth_failure",
               client_ip=request.client.host,
               path=request.url.path,
               error=str(e)
           )
   ```

5. **添加 Token 刷新机制**
   ```python
   # 在响应中检查 Token 即将过期，自动刷新
   if user_data.get("token_expires_at"):
       expires_at = datetime.fromtimestamp(user_data["token_expires_at"])
       if expires_at - datetime.utcnow() < timedelta(minutes=5):
           # Token 即将过期，添加刷新头
           new_token = self._refresh_token(user_data)
           response.headers["X-Token-Refresh"] = new_token
   ```
