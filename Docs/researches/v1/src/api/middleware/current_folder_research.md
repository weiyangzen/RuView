# v1/src/api/middleware 深度研究文档

## 目录

1. [场景与职责](#场景与职责)
2. [功能点目的](#功能点目的)
3. [具体技术实现](#具体技术实现)
4. [关键代码路径与文件引用](#关键代码路径与文件引用)
5. [依赖与外部交互](#依赖与外部交互)
6. [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 1.1 模块定位

`v1/src/api/middleware` 是 WiFi-DensePose API 的核心中间件层，负责处理所有进入 API 的 HTTP/WebSocket 请求的横切关注点（Cross-Cutting Concerns）。该模块位于 FastAPI 应用的核心处理链中，在请求到达业务路由之前执行关键的安全和流量控制逻辑。

### 1.2 核心职责

| 职责领域 | 具体功能 | 业务价值 |
|---------|---------|---------|
| **身份认证** | JWT Token 验证、用户身份识别、权限上下文注入 | 保护敏感端点，确保只有授权用户可访问 |
| **流量控制** | 基于滑动窗口的速率限制、客户端识别、临时封禁 | 防止 API 滥用，保障服务可用性 |
| **安全加固** | 安全响应头注入、Token 黑名单、API Key 支持 | 防御常见 Web 攻击，支持服务间通信 |

### 1.3 部署场景

```
请求流向：
Client → Nginx/Load Balancer → FastAPI App → Middleware Chain → Router → Handler
                                    ↓
                              [RateLimitMiddleware]
                                    ↓
                              [AuthMiddleware]
                                    ↓
                              [CORSMiddleware]
                                    ↓
                              [TrustedHostMiddleware]
```

中间件执行顺序（由 FastAPI 的添加顺序决定）：
1. `RateLimitMiddleware` - 最先执行，防止资源耗尽
2. `AuthMiddleware` - 其次执行，建立用户上下文
3. `CORSMiddleware` - 处理跨域
4. `TrustedHostMiddleware` - 生产环境主机验证

---

## 功能点目的

### 2.1 AuthMiddleware - 身份认证中间件

**文件**: `v1/src/api/middleware/auth.py` (303 行)

#### 2.1.1 功能目标

实现基于 JWT（JSON Web Token）的无状态身份认证机制，支持多种 Token 传递方式，为下游路由提供统一的用户身份上下文。

#### 2.1.2 核心功能点

| 功能点 | 目的 | 实现细节 |
|-------|------|---------|
| **路径白名单** | 允许公开访问的端点无需认证 | 预定义 `/health`, `/docs`, `/metrics` 等 8 个公开路径 |
| **路径黑名单** | 强制要求认证的敏感端点 | 预定义 `/api/v1/pose/analyze`, `/api/v1/stream/start` 等 7 个受保护路径 |
| **Token 提取** | 支持多种 Token 传递方式 | Authorization Header、Query Param、Cookie |
| **JWT 验证** | 验证 Token 有效性和完整性 | 使用 `python-jose` 库，支持 HS256 算法 |
| **用户上下文注入** | 将用户信息附加到请求状态 | 通过 `request.state.user` 和 `request.state.authenticated` |
| **响应头增强** | 向客户端返回认证状态 | `X-User-ID`, `X-Authenticated` 响应头 |

#### 2.1.3 路径分类逻辑

```python
# 公开路径（无需认证）
public_paths = {
    "/", "/docs", "/redoc", "/openapi.json",
    "/health", "/ready", "/live", "/version", "/metrics"
}

# 额外公开路径模式（前缀匹配）
public_patterns = [
    "/health", "/metrics",
    "/api/v1/pose/current",      # 当前姿态数据
    "/api/v1/pose/zones/",       # 区域数据
    "/api/v1/pose/activities",   # 活动数据
    "/api/v1/pose/stats",        # 统计数据
    "/api/v1/stream/status"      # 流状态
]

# 受保护路径（必须认证）
protected_paths = {
    "/api/v1/pose/analyze",
    "/api/v1/pose/calibrate",
    "/api/v1/pose/historical",
    "/api/v1/stream/start",
    "/api/v1/stream/stop",
    "/api/v1/stream/clients",
    "/api/v1/stream/broadcast"
}
```

### 2.2 RateLimitMiddleware - 速率限制中间件

**文件**: `v1/src/api/middleware/rate_limit.py` (325 行)

#### 2.2.1 功能目标

实现基于滑动窗口算法的速率限制，防止 API 被恶意或意外滥用，保障服务稳定性和公平性。

#### 2.2.2 核心功能点

| 功能点 | 目的 | 实现细节 |
|-------|------|---------|
| **分层限流** | 根据用户类型应用不同限制 | 匿名用户(100/h)、认证用户(1000/h)、管理员(10000/h) |
| **路径特定限流** | 对昂贵操作设置更严格限制 | `/pose/analyze`(10/min), `/pose/calibrate`(1/5min) |
| **滑动窗口算法** | 精确控制请求速率 | 使用 `collections.deque` 存储时间戳，自动清理过期记录 |
| **客户端识别** | 准确识别请求来源 | 优先使用用户ID，其次使用 IP+UserAgent 哈希 |
| **临时封禁** | 对违规客户端实施惩罚 | 超过 5 次违规封禁 5 分钟 |
| **响应头信息** | 向客户端反馈限流状态 | `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` |

#### 2.2.3 限流配置

```python
# 用户类型限流配置
rate_limits = {
    "anonymous": {
        "requests": 100,      # 每小时请求数
        "window": 3600,       # 时间窗口（秒）
        "burst": 10           # 突发请求容忍
    },
    "authenticated": {
        "requests": 1000,
        "window": 3600,
        "burst": 50
    },
    "admin": {
        "requests": 10000,
        "window": 3600,
        "burst": 100
    }
}

# 路径特定限流（覆盖通用配置）
path_limits = {
    "/api/v1/pose/current": {"requests": 60, "window": 60},    # 1/秒
    "/api/v1/pose/analyze": {"requests": 10, "window": 60},   # 10/分钟
    "/api/v1/pose/calibrate": {"requests": 1, "window": 300}, # 1/5分钟
    "/api/v1/stream/start": {"requests": 5, "window": 60},    # 5/分钟
    "/api/v1/stream/stop": {"requests": 5, "window": 60},     # 5/分钟
}
```

### 2.3 辅助类功能

#### 2.3.1 TokenBlacklist - Token 黑名单

```python
class TokenBlacklist:
    """内存级 Token 黑名单，支持登出功能"""
    
    # 特性：
    # - 基于 set 的 O(1) 查找
    # - 每小时自动清理过期 Token
    # - 当前为单进程内存实现，多实例部署时不共享
```

#### 2.3.2 SecurityHeaders - 安全响应头

```python
class SecurityHeaders:
    """OWASP 推荐的安全响应头"""
    
    # 添加的响应头：
    # - X-Content-Type-Options: nosniff
    # - X-Frame-Options: DENY
    # - X-XSS-Protection: 1; mode=block
    # - Referrer-Policy: strict-origin-when-cross-origin
    # - Content-Security-Policy: 限制资源加载来源
```

#### 2.3.3 APIKeyAuth - API Key 认证

```python
class APIKeyAuth:
    """服务间通信的 API Key 认证机制"""
    
    # 用途：
    # - 微服务间内部通信
    # - 第三方系统集成
    # - 自动化脚本/CI/CD 访问
```

---

## 具体技术实现

### 3.1 关键流程

#### 3.1.1 AuthMiddleware 处理流程

```
┌─────────────────────────────────────────────────────────────────┐
│  dispatch(request, call_next)                                    │
├─────────────────────────────────────────────────────────────────┤
│  1. 检查公开路径 → _is_public_path(path)                         │
│     ├─ 是 → 直接执行 call_next                                  │
│     └─ 否 → 继续                                                │
│                                                                  │
│  2. 提取 Token → _extract_token(request)                         │
│     ├─ Authorization Header: "Bearer <token>"                   │
│     ├─ Query Param: "?token=<token>" (WebSocket 支持)           │
│     └─ Cookie: "access_token"                                   │
│                                                                  │
│  3. 验证 Token → _verify_token(token)                            │
│     ├─ 使用 python-jose 解码 JWT                                │
│     ├─ 验证签名 (HS256)                                         │
│     ├─ 检查过期时间 (exp)                                       │
│     └─ 构建用户数据对象                                         │
│                                                                  │
│  4. 注入用户上下文                                               │
│     ├─ request.state.user = user_data                           │
│     └─ request.state.authenticated = True/False                 │
│                                                                  │
│  5. 检查受保护路径 → _is_protected_path(path)                    │
│     ├─ 未认证 + 受保护路径 → 返回 401                           │
│     └─ 其他情况 → 继续                                          │
│                                                                  │
│  6. 执行请求 → call_next(request)                                │
│                                                                  │
│  7. 添加响应头                                                   │
│     ├─ X-User-ID: user_id                                       │
│     └─ X-Authenticated: true/false                              │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 RateLimitMiddleware 处理流程

```
┌─────────────────────────────────────────────────────────────────┐
│  dispatch(request, call_next)                                    │
├─────────────────────────────────────────────────────────────────┤
│  1. 检查豁免路径 → _is_exempt_path(path)                         │
│     ├─ /health, /ready, /live, /version, /metrics               │
│     └─ 是 → 直接执行 call_next                                  │
│                                                                  │
│  2. 获取客户端标识 → _get_client_id(request)                     │
│     ├─ 优先: request.state.user['id'] → "user:{id}"             │
│     └─ 回退: "ip:{ip}:{user_agent_hash}"                        │
│                                                                  │
│  3. 检查封禁状态 → _is_client_blocked(client_id)                 │
│     └─ 是 → 返回 429 (Client temporarily blocked)               │
│                                                                  │
│  4. 确定用户类型 → _get_user_type(request)                       │
│     ├─ admin: request.state.user.is_admin == True               │
│     ├─ authenticated: request.state.user 存在                   │
│     └─ anonymous: 默认                                          │
│                                                                  │
│  5. 检查限流 → _check_rate_limits(client_id, path, user_type)    │
│     ├─ 通用限流检查                                             │
│     └─ 路径特定限流检查                                         │
│                                                                  │
│  6. 滑动窗口检查 → _check_limit(key, max, window)                │
│     ├─ 清理过期时间戳 (deque.popleft)                           │
│     ├─ 检查请求数是否超过限制                                   │
│     └─ 计算 retry_after 时间                                    │
│                                                                  │
│  7. 限流决策                                                     │
│     ├─ 允许 → 记录请求 + 添加响应头                             │
│     └─ 拒绝 → 记录违规 + 可能封禁 + 返回 429                    │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 数据结构

#### 3.2.1 速率限制存储结构

```python
# 请求计数存储（内存中）
request_counts: Dict[str, deque] = {
    "user:123:general": deque([1712304000.0, 1712304001.5, ...]),  # 时间戳队列
    "user:123:path:/api/v1/pose/analyze": deque([...]),
    "ip:192.168.1.1:abc123:general": deque([...]),
}

# 封禁客户端存储
blocked_clients: Dict[str, float] = {
    "user:123": 1712307600.0,  # 解封时间戳
    "ip:10.0.0.1:def456": 1712305800.0,
}
```

#### 3.2.2 JWT Payload 结构

```python
# Token 解码后的用户数据结构
user_data = {
    "id": "user-001",                    # sub claim
    "username": "testuser",
    "email": "test@example.com",
    "is_admin": False,
    "permissions": ["read", "write"],
    "accessible_zones": ["zone1", "zone2"],
    "token_issued_at": 1712300400,       # iat claim
    "token_expires_at": 1712386800,      # exp claim
    "session_id": "sess-abc123"
}
```

### 3.3 协议与算法

#### 3.3.1 JWT 验证协议

```python
# 使用 python-jose 库
from jose import JWTError, jwt

payload = jwt.decode(
    token,
    settings.secret_key,           # 从配置获取
    algorithms=[settings.jwt_algorithm]  # 默认 HS256
)

# 验证字段：
# - sub: 用户ID（必需）
# - exp: 过期时间（必需，UTC 时间戳）
# - iat: 签发时间（可选）
```

#### 3.3.2 滑动窗口算法

```python
def _check_limit(self, client_id: str, limit_type: str, 
                 max_requests: int, window: int, now: float) -> Dict:
    key = f"{client_id}:{limit_type}"
    requests = self.request_counts[key]
    
    # 1. 清理窗口外的旧请求
    cutoff = now - window
    while requests and requests[0] <= cutoff:
        requests.popleft()
    
    # 2. 检查是否超过限制
    if len(requests) >= max_requests:
        oldest_request = requests[0]
        retry_after = int(oldest_request + window - now) + 1
        return {"allowed": False, "retry_after": retry_after, ...}
    
    return {"allowed": True, ...}
```

**算法复杂度**：
- 时间复杂度：O(n)，n 为窗口内请求数（deque popleft 均摊 O(1)）
- 空间复杂度：O(m × n)，m 为客户端数，n 为窗口内请求数

---

## 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 核心类/函数 | 职责 |
|---------|------|-----------|------|
| `v1/src/api/middleware/__init__.py` | 8 | `AuthMiddleware`, `RateLimitMiddleware` 导出 | 模块接口定义 |
| `v1/src/api/middleware/auth.py` | 303 | `AuthMiddleware`, `TokenBlacklist`, `SecurityHeaders`, `APIKeyAuth` | 认证相关实现 |
| `v1/src/api/middleware/rate_limit.py` | 325 | `RateLimitMiddleware` | 限流相关实现 |

### 4.2 调用方（上游依赖）

| 调用方 | 引用方式 | 用途 |
|-------|---------|------|
| `v1/src/api/main.py:21-22` | `from src.api.middleware.auth import AuthMiddleware` | 导入中间件类 |
| `v1/src/api/main.py:152-156` | `app.add_middleware(RateLimitMiddleware)` | 注册限流中间件 |
| `v1/src/api/main.py:155` | `app.add_middleware(AuthMiddleware)` | 注册认证中间件 |

### 4.3 被调用方（下游使用）

| 被调用方 | 使用方式 | 用途 |
|---------|---------|------|
| `v1/src/api/dependencies.py:74-75` | `request.state.user` | 依赖注入获取当前用户 |
| `v1/src/api/routers/pose.py:119` | `current_user: Optional[Dict] = Depends(get_current_user)` | 姿态端点用户识别 |
| `v1/src/api/routers/stream.py:304` | `current_user: Dict = Depends(require_auth)` | 流控制端点强制认证 |
| `v1/src/api/routers/stream.py:74` | `token: Optional[str] = Query(None)` | WebSocket Token 传递 |

### 4.4 配置依赖

| 配置项 | 配置来源 | 用途 |
|-------|---------|------|
| `secret_key` | `v1/src/config/settings.py:29` | JWT 签名密钥 |
| `jwt_algorithm` | `v1/src/config/settings.py:30` | JWT 算法（默认 HS256） |
| `enable_authentication` | `v1/src/config/settings.py:137` | 认证功能开关 |
| `enable_rate_limiting` | `v1/src/config/settings.py:138` | 限流功能开关 |
| `rate_limit_requests` | `v1/src/config/settings.py:36` | 匿名用户限流阈值 |
| `rate_limit_authenticated_requests` | `v1/src/config/settings.py:37` | 认证用户限流阈值 |
| `rate_limit_window` | `v1/src/config/settings.py:38` | 限流时间窗口 |

### 4.5 测试覆盖

| 测试文件 | 测试范围 | 测试类型 |
|---------|---------|---------|
| `v1/tests/integration/test_authentication.py` | JWT 认证、用户权限、区域访问控制 | 集成测试 |
| `v1/tests/integration/test_rate_limiting.py` | 限流算法、中间件行为、并发性能 | 集成测试 |
| `v1/test_auth_rate_limit.py` | 端到端认证和限流测试 | 功能测试脚本 |

---

## 依赖与外部交互

### 5.1 第三方库依赖

| 库名 | 版本要求 | 用途 |
|-----|---------|------|
| `fastapi` | ^0.104 | Web 框架，提供 `Request`, `Response`, `BaseHTTPMiddleware` |
| `python-jose` | ^3.3 | JWT Token 编码/解码 |
| `starlette` | (随 FastAPI) | ASGI 工具集，`BaseHTTPMiddleware` 基类 |
| `pydantic-settings` | ^2.0 | 配置管理 |

### 5.2 内部模块依赖

```
v1/src/api/middleware/
├── auth.py
│   └── from src.config.settings import get_settings
│
└── rate_limit.py
    └── from src.config.settings import get_settings
```

### 5.3 运行时依赖

| 依赖项 | 类型 | 说明 |
|-------|------|------|
| 配置系统 | 必需 | `get_settings()` 必须在中间件初始化时可用 |
| 时钟同步 | 建议 | JWT 过期验证依赖系统时间，NTP 同步很重要 |
| 内存 | 运行时 | 限流数据存储在内存，需要足够 RAM |

### 5.4 外部系统交互

当前中间件层**不直接**与以下系统交互：
- 数据库（通过配置系统间接读取）
- Redis（注释表明生产环境建议使用）
- 外部认证服务（OAuth/OIDC 等）

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高风险

| 风险 | 影响 | 当前状态 |
|-----|------|---------|
| **内存限流数据不共享** | 多实例部署时限流失效 | `request_counts` 和 `blocked_clients` 是进程内内存存储，多 worker 或多实例部署时每个实例独立计数，攻击者可绕过限流 |
| **Token 黑名单不共享** | 登出功能在多实例下失效 | `TokenBlacklist` 是全局单例但仅存在于单个进程，用户在一个实例登出后，其他实例仍认可该 Token |
| **无 JWT 刷新机制** | 用户体验差，长期操作可能中断 | 仅验证 Token 是否过期，无自动刷新或续期机制 |

#### 6.1.2 中风险

| 风险 | 影响 | 当前状态 |
|-----|------|---------|
| **硬编码路径配置** | 新增端点需修改中间件代码 | `public_paths`, `protected_paths`, `path_limits` 均为硬编码集合，违反开闭原则 |
| **限流数据无持久化** | 服务重启后限流状态丢失 | 历史违规记录无法追溯 |
| **缺少审计日志** | 安全事件无法追溯 | 代码注释 `TODO: Wire up authentication event logging` 表明此功能未完成 |

#### 6.1.3 低风险

| 风险 | 影响 | 当前状态 |
|-----|------|---------|
| **SecurityHeaders 未使用** | 安全响应头未实际添加 | `SecurityHeaders` 类已定义但未被中间件调用 |
| **APIKeyAuth 未使用** | API Key 认证功能未启用 | 类已定义但无中间件集成 |

### 6.2 边界条件

#### 6.2.1 认证边界

```python
# 1. Token 提取优先级
# Authorization Header > Query Param > Cookie
# 如果多个位置都有 Token，仅使用第一个找到的

# 2. 路径匹配逻辑
# 精确匹配 > 前缀匹配
# 公开路径检查先于受保护路径检查

# 3. 认证失败处理差异
# - 受保护路径 + 无/无效 Token → 401
# - 非受保护路径 + 无效 Token → 继续处理（匿名访问）
```

#### 6.2.2 限流边界

```python
# 1. 客户端识别边界
# - 认证用户：使用 user_id
# - 匿名用户：使用 IP + UserAgent 前8位哈希
# - 同一 IP 不同 UserAgent 被视为不同客户端

# 2. 限流检查顺序
# 1. 豁免路径检查
# 2. 封禁状态检查
# 3. 通用限流检查
# 4. 路径特定限流检查

# 3. 时间窗口边界
# - 滑动窗口基于请求时间戳
# - 窗口边界上的请求可能产生计数偏差
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **引入 Redis 作为分布式存储**
   ```python
   # 建议实现
   class RedisRateLimiter:
       def __init__(self, redis_client):
           self.redis = redis_client
       
       def check_limit(self, client_id: str, window: int, max_requests: int):
           key = f"rate_limit:{client_id}"
           now = time.time()
           # 使用 Redis Sorted Set 实现滑动窗口
           pipe = self.redis.pipeline()
           pipe.zremrangebyscore(key, 0, now - window)
           pipe.zcard(key)
           pipe.zadd(key, {str(now): now})
           pipe.expire(key, window)
           _, current_count, _, _ = pipe.execute()
           return current_count < max_requests
   ```

2. **实现 Token 刷新机制**
   ```python
   # 在 AuthMiddleware 中添加
   async def _refresh_token_if_needed(self, request: Request, token: str):
       payload = jwt.decode(token, verify=False)
       exp = payload.get("exp")
       if exp and datetime.utcnow() > datetime.fromtimestamp(exp - 300):  # 5分钟前
           # 触发刷新逻辑
           new_token = await self._refresh_token(token)
           request.state.new_token = new_token
   ```

3. **添加配置化路径管理**
   ```python
   # 在 settings.py 中添加
   class Settings:
       public_paths: List[str] = Field(default=[...])
       protected_paths: List[str] = Field(default=[...])
       rate_limit_overrides: Dict[str, Dict] = Field(default={...})
   ```

#### 6.3.2 中优先级

4. **完善审计日志**
   ```python
   # 在 AuthMiddleware.dispatch 中添加
   logger.info({
       "event": "authentication_attempt",
       "client_ip": request.client.host,
       "path": request.url.path,
       "success": request.state.authenticated,
       "user_id": request.state.user.get("id") if request.state.user else None,
       "timestamp": datetime.utcnow().isoformat()
   })
   ```

5. **启用 SecurityHeaders**
   ```python
   # 在 AuthMiddleware 响应处理中添加
   response = await call_next(request)
   SecurityHeaders.add_security_headers(response)
   ```

6. **实现 API Key 中间件**
   ```python
   class APIKeyMiddleware(BaseHTTPMiddleware):
       async def dispatch(self, request: Request, call_next):
           api_key = request.headers.get("X-API-Key")
           if api_key and api_key_auth.verify_api_key(api_key):
               request.state.api_key_auth = True
           return await call_next(request)
   ```

#### 6.3.3 低优先级

7. **限流数据持久化**
   - 定期将限流数据写入数据库
   - 服务启动时恢复历史数据

8. **限流策略插件化**
   - 支持配置选择限流算法（滑动窗口、令牌桶、漏桶）
   - 支持自定义限流规则

9. **性能优化**
   - 使用 LRU Cache 缓存频繁访问的限流数据
   - 异步批量写入限流日志

### 6.4 监控指标建议

| 指标名 | 类型 | 说明 |
|-------|------|------|
| `auth_requests_total` | Counter | 认证请求总数，按结果标签（success/failure） |
| `auth_latency_seconds` | Histogram | 认证处理耗时 |
| `rate_limit_hits_total` | Counter | 限流触发次数，按路径标签 |
| `rate_limit_active_clients` | Gauge | 当前活跃客户端数 |
| `rate_limit_blocked_clients` | Gauge | 当前被封禁客户端数 |

---

## 附录：代码引用索引

### A.1 关键类定义位置

```
v1/src/api/middleware/auth.py
├── Line 19: class AuthMiddleware(BaseHTTPMiddleware)
├── Line 50: async def dispatch(self, request: Request, call_next)
├── Line 118: def _is_public_path(self, path: str) -> bool
├── Line 141: def _is_protected_path(self, path: str) -> bool
├── Line 164: def _extract_token(self, request: Request) -> Optional[str]
├── Line 183: async def _verify_token(self, token: str) -> Dict[str, Any]
├── Line 227: class TokenBlacklist
├── Line 259: class SecurityHeaders
└── Line 280: class APIKeyAuth

v1/src/api/middleware/rate_limit.py
├── Line 20: class RateLimitMiddleware(BaseHTTPMiddleware)
├── Line 68: async def dispatch(self, request: Request, call_next)
├── Line 118: def _is_exempt_path(self, path: str) -> bool
├── Line 122: def _get_client_id(self, request: Request) -> str
├── Line 137: def _get_user_type(self, request: Request) -> str
├── Line 145: def _check_rate_limits(self, client_id: str, path: str, user_type: str) -> Dict
├── Line 180: def _check_limit(self, client_id: str, limit_type: str, max_requests: int, window: int, now: float) -> Dict
├── Line 212: def _record_request(self, client_id: str, path: str)
├── Line 225: def _is_client_blocked(self, client_id: str) -> bool
├── Line 236: def _block_client(self, client_id: str, duration: int)
└── Line 301: def cleanup_old_data(self)
```

### A.2 配置引用位置

```
v1/src/config/settings.py
├── Line 29: secret_key: str = Field(..., description="Secret key for JWT tokens")
├── Line 30: jwt_algorithm: str = Field(default="HS256", description="JWT algorithm")
├── Line 36: rate_limit_requests: int = Field(default=100, description="Rate limit requests per window")
├── Line 37: rate_limit_authenticated_requests: int = Field(default=1000, description="Rate limit for authenticated users")
├── Line 38: rate_limit_window: int = Field(default=3600, description="Rate limit window in seconds")
├── Line 137: enable_authentication: bool = Field(default=True, description="Enable authentication")
└── Line 138: enable_rate_limiting: bool = Field(default=True, description="Enable rate limiting")
```

---

*文档生成时间: 2026-04-05*  
*研究范围: v1/src/api/middleware 及其直接依赖*  
*执行器: kimi | 模型: k2p5*
