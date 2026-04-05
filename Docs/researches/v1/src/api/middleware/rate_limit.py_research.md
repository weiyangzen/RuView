# v1/src/api/middleware/rate_limit.py 研究文档

## 场景与职责

`rate_limit.py` 实现了 WiFi-DensePose API 的速率限制中间件，基于滑动窗口算法控制客户端请求频率，防止 API 滥用和 DDoS 攻击。它是 API 防护体系的重要组成部分。

**核心职责：**
- 基于滑动窗口算法统计请求频率
- 区分匿名用户、认证用户和管理员的限流策略
- 路径特定的限流规则（如校准接口更严格）
- 临时封禁频繁违规的客户端
- 提供标准的 RateLimit 响应头

**应用场景：**
- 防止暴力破解攻击（登录接口）
- 保护计算密集型接口（姿态分析、校准）
- 控制 WebSocket 连接频率
- 资源公平分配（区分免费/付费用户）

## 功能点目的

### 1. RateLimitMiddleware 类 - 核心限流中间件

**功能定位：**
基于 Starlette 的 `BaseHTTPMiddleware` 实现，拦截所有请求进行频率检查。

**限流策略：**
```python
self.rate_limits = {
    "anonymous": {
        "requests": 100,      # 100 requests per hour
        "window": 3600,
        "burst": 10           # Allow burst of 10 requests
    },
    "authenticated": {
        "requests": 1000,     # 1000 requests per hour
        "window": 3600,
        "burst": 50
    },
    "admin": {
        "requests": 10000,    # Very high limit
        "window": 3600,
        "burst": 100
    }
}
```

### 2. 路径特定限流

针对特定接口设置更严格的限流规则：
```python
self.path_limits = {
    "/api/v1/pose/current": {"requests": 60, "window": 60},     # 1 per second
    "/api/v1/pose/analyze": {"requests": 10, "window": 60},     # 10 per minute
    "/api/v1/pose/calibrate": {"requests": 1, "window": 300},   # 1 per 5 minutes
    "/api/v1/stream/start": {"requests": 5, "window": 60},      # 5 per minute
    "/api/v1/stream/stop": {"requests": 5, "window": 60},       # 5 per minute
}
```

### 3. 客户端识别与封禁

**客户端识别策略：**
1. 优先使用认证用户 ID
2. 回退到 IP + User-Agent 哈希

**临时封禁机制：**
- 违规次数超过 5 次触发封禁
- 默认封禁时长 5 分钟
- 封禁状态存储在内存中

## 具体技术实现

### 关键流程

#### 1. 请求处理流程 (dispatch 方法)

```
请求进入
    ↓
检查是否为豁免路径 (_is_exempt_path)
    ↓ 是 → 直接放行
    ↓ 否
获取客户端标识 (_get_client_id)
    ↓
检查是否被封禁 (_is_client_blocked)
    ↓ 是 → 返回 429
    ↓ 否
获取用户类型 (_get_user_type)
    ↓
检查限流 (_check_rate_limits)
    ↓ 超限 → 记录违规 → 可能封禁 → 返回 429
    ↓ 未超限
记录请求 (_record_request)
    ↓
调用下一个中间件/处理器
    ↓
添加限流响应头 (_add_rate_limit_headers)
```

**代码实现：**
```python
async def dispatch(self, request: Request, call_next):
    # 1. 跳过豁免路径
    if self._is_exempt_path(request.url.path):
        return await call_next(request)
    
    # 2. 获取客户端标识
    client_id = self._get_client_id(request)
    
    # 3. 检查封禁状态
    if self._is_client_blocked(client_id):
        return self._create_rate_limit_response("Client temporarily blocked...")
    
    # 4. 检查限流
    user_type = self._get_user_type(request)
    rate_limit_result = self._check_rate_limits(client_id, request.url.path, user_type)
    
    if not rate_limit_result["allowed"]:
        # 记录违规，可能封禁
        if rate_limit_result.get("violations", 0) > 5:
            self._block_client(client_id, duration=300)
        return self._create_rate_limit_response(...)
    
    # 5. 记录请求并继续
    self._record_request(client_id, request.url.path)
    response = await call_next(request)
    self._add_rate_limit_headers(response, client_id, user_type)
    return response
```

#### 2. 滑动窗口限流算法 (_check_limit)

```python
def _check_limit(self, client_id: str, limit_type: str, 
                 max_requests: int, window: int, now: float) -> Dict:
    key = f"{client_id}:{limit_type}"
    requests = self.request_counts[key]  # deque of timestamps
    
    # 1. 移除窗口外的旧请求
    cutoff = now - window
    while requests and requests[0] <= cutoff:
        requests.popleft()
    
    # 2. 检查是否超限
    if len(requests) >= max_requests:
        oldest_request = requests[0] if requests else now
        retry_after = int(oldest_request + window - now) + 1
        
        return {
            "allowed": False,
            "message": f"Rate limit exceeded: {max_requests} requests per {window} seconds",
            "retry_after": retry_after,
            "current_count": len(requests),
            "limit": max_requests,
            "window": window
        }
    
    return {"allowed": True, ...}
```

**算法特点：**
- 使用 `collections.deque` 存储时间戳，O(1) 两端操作
- 动态清理过期记录，内存占用可控
- 精确计算 `Retry-After` 时间

#### 3. 客户端识别策略 (_get_client_id)

```python
def _get_client_id(self, request: Request) -> str:
    # 1. 优先使用认证用户 ID
    if hasattr(request.state, 'user') and request.state.user:
        return f"user:{request.state.user['id']}"
    
    # 2. 回退到 IP + User-Agent 哈希
    client_ip = request.client.host if request.client else "unknown"
    user_agent = request.headers.get("user-agent", "")
    user_agent_hash = str(hash(user_agent))[:8]
    
    return f"ip:{client_ip}:{user_agent_hash}"
```

**识别策略分析：**
- 认证用户：基于用户 ID，跨 IP 共享配额
- 匿名用户：IP + User-Agent，防止简单绕过
- 潜在问题：同一 NAT 后的多个用户共享 IP 配额

### 数据结构

#### 请求计数存储

```python
from collections import defaultdict, deque

# 存储结构：{ "client_id:limit_type": deque([timestamp1, timestamp2, ...]) }
self.request_counts = defaultdict(lambda: deque())

# 封禁列表：{ "client_id": block_until_timestamp }
self.blocked_clients = {}
```

#### Rate Limit 响应格式

```python
{
    "allowed": bool,
    "message": str,           # 错误信息（仅拒绝时）
    "retry_after": int,       # 建议重试时间（秒）
    "current_count": int,     # 当前窗口内请求数
    "limit": int,             # 限制数量
    "window": int             # 窗口大小（秒）
}
```

#### 响应头

```python
response.headers["X-RateLimit-Limit"] = str(general_limit["requests"])
response.headers["X-RateLimit-Remaining"] = str(remaining)
response.headers["X-RateLimit-Window"] = str(general_limit["window"])
response.headers["X-RateLimit-Reset"] = str(reset_time)  # Unix 时间戳
```

### 算法对比

| 算法 | 实现 | 优点 | 缺点 |
|-----|------|------|------|
| **滑动窗口** | 当前实现 | 精确、内存友好 | 需要清理过期数据 |
| 固定窗口 | 未实现 | 简单 | 窗口边界突发流量 |
| 令牌桶 | 未实现 | 平滑流量 | 实现复杂 |
| 漏桶 | 未实现 | 严格限速 | 不适合突发流量 |

## 关键代码路径与文件引用

### 依赖关系图

```
rate_limit.py
├── 外部依赖
│   ├── fastapi (Request, Response, JSONResponse)
│   ├── starlette (BaseHTTPMiddleware)
│   ├── collections (defaultdict, deque)
│   └── datetime, time
├── 内部依赖
│   └── src.config.settings (get_settings)
├── 被调用方
│   ├── src/api/main.py (中间件注册)
│   └── src/app.py (备用中间件注册)
└── 测试
    └── tests/integration/test_rate_limiting.py
```

### 配置引用

**settings.py 关键配置：**
```python
# src/config/settings.py

# 限流设置 (line 35-38)
rate_limit_requests: int = Field(default=100, description="Rate limit requests per window")
rate_limit_authenticated_requests: int = Field(default=1000, description="Rate limit for authenticated users")
rate_limit_window: int = Field(default=3600, description="Rate limit window in seconds")

# 功能开关 (line 138)
enable_rate_limiting: bool = Field(default=True, description="Enable rate limiting")
```

### 中间件注册位置

**主应用 (src/api/main.py)：**
```python
# line 152-153
if settings.enable_rate_limiting:
    app.add_middleware(RateLimitMiddleware)

if settings.enable_authentication:
    app.add_middleware(AuthMiddleware)
```

> 注意：RateLimitMiddleware 先于 AuthMiddleware 注册，执行顺序相反

## 依赖与外部交互

### 依赖库

| 库名 | 用途 |
|-----|------|
| `fastapi` | 中间件基类、请求/响应对象 |
| `starlette` | ASGI 中间件基础设施 |

### 与 AuthMiddleware 的协作

```
请求 → RateLimitMiddleware → AuthMiddleware → 路由处理器
              ↓                      ↓
         获取 client_id         注入 user
         (可能为 IP)            (认证后)
```

**关键交互点：**
```python
# RateLimitMiddleware 检查 AuthMiddleware 注入的用户
if hasattr(request.state, 'user') and request.state.user:
    return f"user:{request.state.user['id']}"  # 基于用户限流
    
# 同时检查管理员权限
if request.state.user.get("is_admin", False):
    return "admin"  # 使用更高的限流配额
```

### 与配置系统的交互

```python
def __init__(self, app):
    super().__init__(app)
    self.settings = get_settings()
    
    # 从配置读取限流参数
    self.rate_limits = {
        "anonymous": {
            "requests": self.settings.rate_limit_requests,
            "window": self.settings.rate_limit_window,
            ...
        },
        "authenticated": {
            "requests": self.settings.rate_limit_authenticated_requests,
            ...
        }
    }
```

## 风险、边界与改进建议

### 当前风险

#### 1. 内存存储的局限性

```python
# 内存级存储，重启丢失
self.request_counts = defaultdict(lambda: deque())
self.blocked_clients = {}
```

**风险：**
- 服务重启后限流状态丢失
- 多实例部署时限流不共享（每个实例独立计数）
- 内存占用随客户端数量增长

**潜在问题场景：**
```
用户在一分钟内请求 90 次（限制 100）
服务重启
用户立即再请求 90 次
→ 实际上绕过了限流限制
```

#### 2. 缺乏持久化违规记录

```python
def _log_rate_limit_violation(self, request: Request, client_id: str, result: Dict):
    log_data = {
        "event_type": "rate_limit_violation",
        "timestamp": datetime.utcnow().isoformat(),
        ...
    }
    logger.warning(f"Rate limit violation: {log_data}")
```

仅记录日志，无持久化存储，无法进行长期分析和审计。

#### 3. 用户代理哈希的冲突风险

```python
user_agent_hash = str(hash(user_agent))[:8]
```

- Python 的 `hash()` 函数在每次进程启动时种子不同（Python 3.3+）
- 8 位截断增加哈希冲突概率
- 不同 User-Agent 可能映射到相同哈希

#### 4. 清理机制不完善

```python
def cleanup_old_data(self):
    """Clean up old rate limiting data (call periodically)."""
    now = time.time()
    cutoff = now - 3600  # Keep data for 1 hour
    # ...
```

- 需要外部调用 `cleanup_old_data()`
- 无自动定时清理机制
- 长时间运行可能导致内存泄漏

### 边界情况

#### 1. 时钟回拨问题

```python
now = time.time()
cutoff = now - window
while requests and requests[0] <= cutoff:
    requests.popleft()
```

如果系统时钟回拨，`cutoff` 变小，可能导致：
- 本应清理的记录被保留
- 限流判断错误

#### 2. 并发请求处理

```python
# 非线程安全/非异步安全操作
def _record_request(self, client_id: str, path: str):
    now = time.time()
    general_key = f"{client_id}:general"
    self.request_counts[general_key].append(now)  # 非原子操作
```

在高并发场景下，可能存在竞态条件。

#### 3. 路径匹配的精确性

```python
if path in self.exempt_paths:
    return True
```

仅支持精确匹配，不支持前缀匹配或正则匹配。

### 改进建议

#### 1. 引入 Redis 后端

```python
import redis
import json

class RedisRateLimiter:
    def __init__(self, redis_client: redis.Redis):
        self._redis = redis_client
    
    async def is_allowed(self, key: str, limit: int, window: int) -> tuple:
        """使用 Redis + Lua 脚本实现原子限流。"""
        lua_script = """
        local key = KEYS[1]
        local window = tonumber(ARGV[1])
        local limit = tonumber(ARGV[2])
        local now = tonumber(ARGV[3])
        
        -- 清理过期记录
        redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
        
        -- 获取当前计数
        local count = redis.call('ZCARD', key)
        
        if count < limit then
            -- 允许请求，记录当前时间
            redis.call('ZADD', key, now, now)
            redis.call('EXPIRE', key, window)
            return {1, limit - count - 1}
        else
            -- 拒绝请求
            local oldest = redis.call('ZRANGE', key, 0, 0, 'WITHSCORES')[2]
            return {0, tonumber(oldest) + window - now}
        end
        """
        now = time.time()
        result = self._redis.eval(
            lua_script, 1, key, window, limit, int(now * 1000)
        )
        return bool(result[0]), result[1]
```

**优势：**
- 多实例共享限流状态
- 服务重启后状态保持
- 原子操作，无竞态条件

#### 2. 改进客户端识别

```python
import hashlib

def _get_client_id(self, request: Request) -> str:
    # 1. 优先使用认证用户 ID
    if hasattr(request.state, 'user') and request.state.user:
        return f"user:{request.state.user['id']}"
    
    # 2. 使用更稳定的哈希算法
    client_ip = self._get_client_ip(request)
    user_agent = request.headers.get("user-agent", "")
    
    # 使用 SHA256 替代内置 hash()
    fingerprint = f"{client_ip}:{user_agent}"
    hash_value = hashlib.sha256(fingerprint.encode()).hexdigest()[:16]
    
    return f"ip:{hash_value}"

def _get_client_ip(self, request: Request) -> str:
    """支持代理后的真实 IP 获取。"""
    # 检查 X-Forwarded-For
    forwarded = request.headers.get("X-Forwarded-For")
    if forwarded:
        return forwarded.split(",")[0].strip()
    
    # 检查 X-Real-IP
    real_ip = request.headers.get("X-Real-IP")
    if real_ip:
        return real_ip
    
    return request.client.host if request.client else "unknown"
```

#### 3. 添加自动清理任务

```python
import asyncio

class RateLimitMiddleware(BaseHTTPMiddleware):
    def __init__(self, app):
        super().__init__(app)
        # ...
        self._cleanup_task = None
    
    async def startup(self):
        """启动后台清理任务。"""
        self._cleanup_task = asyncio.create_task(self._cleanup_loop())
    
    async def shutdown(self):
        """停止后台清理任务。"""
        if self._cleanup_task:
            self._cleanup_task.cancel()
            try:
                await self._cleanup_task
            except asyncio.CancelledError:
                pass
    
    async def _cleanup_loop(self):
        """定期清理过期数据。"""
        while True:
            try:
                await asyncio.sleep(300)  # 每 5 分钟
                self.cleanup_old_data()
            except asyncio.CancelledError:
                break
            except Exception as e:
                logger.error(f"Cleanup error: {e}")
```

#### 4. 支持动态限流配置

```python
from typing import Callable

class RateLimitMiddleware(BaseHTTPMiddleware):
    def __init__(self, app, config_provider: Callable = None):
        super().__init__(app)
        self._config_provider = config_provider or self._default_config
    
    def _get_rate_limits(self, user_type: str) -> dict:
        """支持动态获取配置。"""
        config = self._config_provider()
        return config.get(user_type, self.rate_limits[user_type])
    
    @staticmethod
    def _default_config() -> dict:
        """默认配置。"""
        return {
            "anonymous": {"requests": 100, "window": 3600, "burst": 10},
            "authenticated": {"requests": 1000, "window": 3600, "burst": 50},
            "admin": {"requests": 10000, "window": 3600, "burst": 100}
        }
```

#### 5. 添加限流事件持久化

```python
import aiohttp

async def _log_rate_limit_violation(self, request: Request, client_id: str, result: Dict):
    """记录限流违规事件到外部系统。"""
    event = {
        "event_type": "rate_limit_violation",
        "timestamp": datetime.utcnow().isoformat(),
        "client_id": client_id,
        "client_ip": request.client.host if request.client else "unknown",
        "user_agent": request.headers.get("user-agent", "unknown"),
        "path": request.url.path,
        "method": request.method,
        "current_count": result.get("current_count"),
        "limit": result.get("limit"),
        "window": result.get("window")
    }
    
    # 记录到日志
    logger.warning(f"Rate limit violation: {event}")
    
    # 发送到审计系统（可选）
    if self.settings.audit_webhook_url:
        try:
            async with aiohttp.ClientSession() as session:
                await session.post(
                    self.settings.audit_webhook_url,
                    json=event,
                    timeout=aiohttp.ClientTimeout(total=5)
                )
        except Exception as e:
            logger.error(f"Failed to send audit event: {e}")
```

### 测试覆盖

**现有测试：**
- `tests/integration/test_rate_limiting.py` (565 lines)
  - 基础限流功能测试
  - 中间件功能测试
  - 滑动窗口和令牌桶算法测试
  - 性能测试（并发、内存清理）

**测试缺口：**
- 多实例共享状态的测试
- 时钟回拨场景测试
- 高并发竞态条件测试
- 内存使用上限测试

### 相关文档

- `v1/docs/security-features.md` - 安全特性详细说明
- `v1/docs/developer/architecture-overview.md` - 架构概览
- `v1/docs/api_reference.md` - API 限流说明

### 与 src/middleware/rate_limit.py 的对比

项目存在两套限流中间件实现：

| 特性 | src/api/middleware/rate_limit.py | src/middleware/rate_limit.py |
|-----|----------------------------------|------------------------------|
| 算法 | 滑动窗口 | 滑动窗口 + 令牌桶 |
| 存储 | 内存 (deque) | 内存 (deque) |
| 配置 | 硬编码 + settings | 更灵活的配置类 |
| 清理 | 手动调用 | 自动后台任务 |
| 客户端识别 | IP + User-Agent | IP + 支持代理头 |
| 代码行数 | 325 | 465 |

**建议：** 统一使用 `src/middleware/rate_limit.py`，其功能更完善。
