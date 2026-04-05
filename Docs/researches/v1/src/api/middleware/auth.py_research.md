# v1/src/api/middleware/auth.py 研究文档

## 场景与职责

`auth.py` 实现了 WiFi-DensePose API 的 JWT 认证中间件，负责处理所有 HTTP 请求的认证与授权。它是 API 安全体系的核心组件，确保只有合法用户能够访问受保护的资源。

**核心职责：**
- JWT 令牌的提取、验证和解码
- 请求路径的访问控制（公开路径 vs 受保护路径）
- 用户信息的注入与传递
- 认证失败时的错误响应

**应用场景：**
- WebSocket 连接认证（通过 query parameter 传递 token）
- REST API 请求认证（通过 Authorization header）
- 浏览器 Cookie 认证（通过 access_token cookie）
- 服务间 API Key 认证

## 功能点目的

### 1. AuthMiddleware 类 - 核心认证中间件

**功能定位：**
基于 Starlette 的 `BaseHTTPMiddleware` 实现，拦截所有进入的请求进行认证检查。

**关键属性：**
```python
self.public_paths = {
    "/", "/docs", "/redoc", "/openapi.json",
    "/health", "/ready", "/live", "/version", "/metrics"
}

self.protected_paths = {
    "/api/v1/pose/analyze", "/api/v1/pose/calibrate",
    "/api/v1/pose/historical", "/api/v1/stream/start",
    "/api/v1/stream/stop", "/api/v1/stream/clients",
    "/api/v1/stream/broadcast"
}
```

### 2. TokenBlacklist 类 - 令牌黑名单

**功能定位：**
实现简单的内存级令牌黑名单，用于处理用户登出场景。

**设计特点：**
- 基于 `set` 的 O(1) 查找性能
- 每小时自动清理过期令牌
- 非持久化，重启后丢失

### 3. SecurityHeaders 类 - 安全响应头

**功能定位：**
添加安全相关的 HTTP 响应头，防止常见的 Web 攻击。

**添加的头信息：**
- `X-Content-Type-Options: nosniff` - 防止 MIME 嗅探
- `X-Frame-Options: DENY` - 防止点击劫持
- `X-XSS-Protection: 1; mode=block` - XSS 防护
- `Referrer-Policy: strict-origin-when-cross-origin` - 控制 Referrer
- `Content-Security-Policy` - 内容安全策略

### 4. APIKeyAuth 类 - API Key 认证

**功能定位：**
为服务间通信提供替代认证方式，支持基于 API Key 的认证。

## 具体技术实现

### 关键流程

#### 1. 请求处理流程 (dispatch 方法)

```
请求进入
    ↓
检查是否为公开路径 (_is_public_path)
    ↓ 是 → 直接放行
    ↓ 否
提取 Token (_extract_token)
    ↓
验证 Token (_verify_token)
    ↓ 有效 → 注入用户信息到 request.state
    ↓ 无效 → 返回 401 错误
    ↓
调用下一个中间件/处理器
    ↓
添加认证响应头
```

**代码实现：**
```python
async def dispatch(self, request: Request, call_next):
    # 1. 跳过公开路径
    if self._is_public_path(request.url.path):
        return await call_next(request)
    
    # 2. 提取并验证 token
    token = self._extract_token(request)
    if token:
        try:
            user_data = await self._verify_token(token)
            request.state.user = user_data
            request.state.authenticated = True
        except Exception as e:
            # 受保护路径返回 401
            if self._is_protected_path(request.url.path):
                return JSONResponse(status_code=401, ...)
    
    # 3. 继续处理并添加响应头
    response = await call_next(request)
    # 添加 X-User-ID, X-Authenticated 等头
    return response
```

#### 2. Token 提取流程 (_extract_token)

支持三种 Token 传递方式：

| 来源 | 优先级 | 适用场景 |
|-----|-------|---------|
| Authorization Header | 1 | 标准 REST API 调用 |
| Query Parameter | 2 | WebSocket 连接 |
| Cookie | 3 | 浏览器应用 |

```python
def _extract_token(self, request: Request) -> Optional[str]:
    # 1. Authorization header
    auth_header = request.headers.get("authorization")
    if auth_header and auth_header.startswith("Bearer "):
        return auth_header.split(" ")[1]
    
    # 2. Query parameter (WebSocket)
    token = request.query_params.get("token")
    if token:
        return token
    
    # 3. Cookie
    token = request.cookies.get("access_token")
    if token:
        return token
    
    return None
```

#### 3. Token 验证流程 (_verify_token)

```python
async def _verify_token(self, token: str) -> Dict[str, Any]:
    # 1. 解码 JWT
    payload = jwt.decode(
        token,
        self.settings.secret_key,
        algorithms=[self.settings.jwt_algorithm]
    )
    
    # 2. 提取用户信息
    user_id = payload.get("sub")
    if not user_id:
        raise ValueError("Token missing user ID")
    
    # 3. 检查过期时间
    exp = payload.get("exp")
    if exp and datetime.utcnow() > datetime.fromtimestamp(exp):
        raise ValueError("Token expired")
    
    # 4. 构建用户对象
    return {
        "id": user_id,
        "username": payload.get("username"),
        "email": payload.get("email"),
        "is_admin": payload.get("is_admin", False),
        "permissions": payload.get("permissions", []),
        "accessible_zones": payload.get("accessible_zones", []),
        ...
    }
```

### 数据结构

#### JWT Payload 结构

```python
{
    "sub": "user_id",           # 主题（用户ID）
    "username": "string",       # 用户名
    "email": "string",          # 邮箱
    "is_admin": bool,           # 是否管理员
    "permissions": [],          # 权限列表
    "accessible_zones": [],     # 可访问区域
    "iat": timestamp,           # 签发时间
    "exp": timestamp,           # 过期时间
    "session_id": "string"      # 会话ID
}
```

#### 路径匹配规则

```python
# 精确匹配
if path in self.public_paths:
    return True

# 前缀匹配
public_patterns = [
    "/health", "/metrics",
    "/api/v1/pose/current",      # 允许匿名访问当前姿态
    "/api/v1/pose/zones/",       # 允许匿名访问区域数据
    "/api/v1/pose/activities",   # 允许匿名访问活动
    "/api/v1/pose/stats",        # 允许匿名访问统计
    "/api/v1/stream/status"      # 允许匿名访问流状态
]
```

### 协议与算法

#### JWT 算法配置

| 配置项 | 默认值 | 说明 |
|-------|-------|------|
| `jwt_algorithm` | HS256 | HMAC-SHA256 对称加密 |
| `secret_key` | 必填 | 签名密钥 |
| `jwt_expire_hours` | 24 | 令牌有效期 |

**算法选择分析：**
- HS256：对称算法，速度快，适合单机部署
- 未支持 RS256/ES256：不支持公钥/私钥非对称加密

## 关键代码路径与文件引用

### 依赖关系图

```
auth.py
├── 外部依赖
│   ├── fastapi (Request, Response, JSONResponse)
│   ├── starlette (BaseHTTPMiddleware)
│   ├── jose (JWTError, jwt)
│   └── datetime
├── 内部依赖
│   └── src.config.settings (get_settings)
├── 被调用方
│   ├── src/api/main.py (中间件注册)
│   └── src/app.py (备用中间件注册)
└── 测试
    ├── tests/integration/test_authentication.py
    └── tests/fixtures/api_client.py
```

### 配置引用

**settings.py 关键配置：**
```python
# src/config/settings.py

# 安全设置 (line 28-32)
secret_key: str = Field(..., description="Secret key for JWT tokens")
jwt_algorithm: str = Field(default="HS256", description="JWT algorithm")
jwt_expire_hours: int = Field(default=24, description="JWT token expiration in hours")

# 功能开关 (line 137)
enable_authentication: bool = Field(default=True, description="Enable authentication")
```

### 中间件注册位置

**主应用 (src/api/main.py)：**
```python
# line 152-156
if settings.enable_rate_limiting:
    app.add_middleware(RateLimitMiddleware)

if settings.enable_authentication:
    app.add_middleware(AuthMiddleware)
```

> 注意：RateLimitMiddleware 先于 AuthMiddleware 注册，意味着 RateLimitMiddleware 更靠近请求入口

## 依赖与外部交互

### 依赖库

| 库名 | 版本要求 | 用途 |
|-----|---------|------|
| `python-jose[cryptography]` | >=3.3.0 | JWT 编码/解码 |
| `fastapi` | >=0.100.0 | 中间件基类、请求/响应对象 |
| `starlette` | 随 FastAPI | ASGI 中间件基础设施 |

### 与 RateLimitMiddleware 的协作

```
请求 → RateLimitMiddleware → AuthMiddleware → 路由处理器
         ↓                      ↓
    检查请求频率            验证用户身份
    基于 IP/用户            注入用户信息
```

**协作特点：**
- RateLimitMiddleware 在 AuthMiddleware 之前执行
- RateLimitMiddleware 可以基于 IP 进行初步限流
- AuthMiddleware 注入的用户信息可被后续中间件使用

### 与 WebSocket 的集成

WebSocket 连接通过 query parameter 传递 token：
```javascript
const ws = new WebSocket('ws://localhost:8000/ws/pose?token=<jwt_token>');
```

## 风险、边界与改进建议

### 当前风险

#### 1. 内存级黑名单的局限性

```python
class TokenBlacklist:
    def __init__(self):
        self._blacklisted_tokens = set()  # 内存存储
        self._cleanup_interval = 3600
```

**风险：**
- 服务重启后黑名单丢失
- 多实例部署时黑名单不共享
- 无持久化机制

#### 2. Token 验证的重复计算

```python
# 每次请求都进行 JWT 解码
payload = jwt.decode(token, self.settings.secret_key, ...)
```

**风险：**
- 高频请求时 JWT 解码成为性能瓶颈
- 无缓存机制

#### 3. 路径匹配的维护成本

```python
# 硬编码的路径列表
self.public_paths = {...}
self.protected_paths = {...}
```

**风险：**
- 新增 API 时需手动更新列表
- 容易遗漏导致安全漏洞

#### 4. 缺乏审计日志

```python
# TODO 注释表明功能未实现
# TODO: Wire up authentication event logging in dispatch() for
# security monitoring (login failures, token expiry, etc.).
```

### 边界情况

#### 1. Token 来源冲突

当请求同时包含多个 Token 来源时（如 Header 和 Cookie），优先使用 Header：
```python
# 代码逻辑决定了优先级顺序
auth_header = request.headers.get("authorization")  # 优先
# ...
token = request.query_params.get("token")  # 次之
# ...
token = request.cookies.get("access_token")  # 最后
```

#### 2. 过期时间检查的双重性

JWT 库会自动检查 `exp` 声明，但代码中仍手动检查：
```python
# 手动检查（冗余）
exp = payload.get("exp")
if exp and datetime.utcnow() > datetime.fromtimestamp(exp):
    raise ValueError("Token expired")
```

实际上 `jwt.decode()` 已包含过期验证。

#### 3. 公开路径的宽松匹配

```python
# 前缀匹配可能导致意外放行
for pattern in public_patterns:
    if path.startswith(pattern):
        return True
```

例如 `/api/v1/pose/current/private` 也会匹配 `/api/v1/pose/current`

### 改进建议

#### 1. 引入 Redis 黑名单

```python
import redis

class TokenBlacklist:
    def __init__(self, redis_client: redis.Redis):
        self._redis = redis_client
    
    def add_token(self, token: str, expires_in: int):
        """Add token to blacklist with TTL."""
        self._redis.setex(f"blacklist:{token}", expires_in, "1")
    
    def is_blacklisted(self, token: str) -> bool:
        return self._redis.exists(f"blacklist:{token}") > 0
```

#### 2. 添加 Token 缓存

```python
from functools import lru_cache
import hashlib

class AuthMiddleware:
    def __init__(self, app):
        # ...
        self._token_cache = {}  # 或使用 Redis
    
    async def _verify_token(self, token: str) -> Dict[str, Any]:
        token_hash = hashlib.sha256(token.encode()).hexdigest()[:16]
        
        # 检查缓存
        if token_hash in self._token_cache:
            cached = self._token_cache[token_hash]
            if cached["exp"] > time.time():
                return cached["user_data"]
        
        # 解码并缓存
        payload = jwt.decode(...)
        self._token_cache[token_hash] = {
            "user_data": user_data,
            "exp": payload["exp"]
        }
        return user_data
```

#### 3. 基于装饰器的路径保护

```python
# 替代硬编码列表，使用装饰器标记
from functools import wraps

def require_auth(func):
    func._require_auth = True
    return func

class AuthMiddleware:
    async def dispatch(self, request, call_next):
        # 检查路由处理函数是否有标记
        route = request.scope.get("route")
        if route and getattr(route.endpoint, "_require_auth", False):
            # 需要认证
            ...
```

#### 4. 实现审计日志

```python
async def dispatch(self, request, call_next):
    # ... 认证逻辑 ...
    
    # 记录认证事件
    if hasattr(request.state, 'authenticated'):
        await self._log_auth_event(
            event_type="authentication",
            user_id=request.state.user.get("id") if request.state.user else None,
            success=request.state.authenticated,
            path=request.url.path,
            ip=request.client.host
        )

async def _log_auth_event(self, **kwargs):
    """Send auth events to security monitoring system."""
    logger.info(f"Auth event: {kwargs}")
    # 可扩展为发送到 SIEM 或消息队列
```

#### 5. 支持非对称加密算法

```python
# 支持 RS256，适合微服务架构
from jose import jwt

class AuthMiddleware:
    def __init__(self, app):
        # ...
        if self.settings.jwt_algorithm == "RS256":
            # 从文件或环境变量加载公钥
            self._public_key = self.settings.jwt_public_key
        else:
            self._secret_key = self.settings.secret_key
```

### 测试覆盖

**现有测试：**
- `tests/integration/test_authentication.py` (571 lines)
  - JWT Token 创建与验证
  - 用户认证场景
  - 授权依赖函数
  - 区域和路由器访问控制

**测试缺口：**
- TokenBlacklist 的并发测试
- SecurityHeaders 的响应头验证
- APIKeyAuth 的完整测试
- 高并发下的 Token 验证性能测试

### 相关文档

- `v1/docs/security-features.md` - 安全特性详细说明
- `v1/docs/api_reference.md` - API 认证方式说明
- `v1/docs/user-guide/api-reference.md` - 用户指南
- `v1/docs/developer/architecture-overview.md` - 架构概览
