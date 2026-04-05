# rate_limit.py 研究文档

## 场景与职责

`rate_limit.py` 是 WiFi-DensePose API 的速率限制中间件，负责控制客户端请求频率，防止 API 滥用和拒绝服务攻击（DoS）。该模块实现了多种限流算法，支持基于用户身份和端点的细粒度限流策略。

**核心职责：**
1. 请求频率限制和节流
2. 滑动窗口计数器算法实现
3. 令牌桶算法实现
4. 客户端身份识别（用户/IP）
5. 限流响应头生成（RFC 6585 标准）

**适用场景：**
- API 端点保护（防止滥用）
- 资源密集型操作限流（如分析端点）
- 未认证客户端的严格限流
- 认证用户的宽松配额
- 分布式环境下的速率控制

---

## 功能点目的

### 1. RateLimitInfo - 限流信息数据类
- **目的**：封装限流状态信息
- **属性**：
  - `requests`: 当前窗口内请求数
  - `window_start`: 窗口开始时间
  - `window_size`: 窗口大小（秒）
  - `limit`: 请求上限
  - `remaining`: 剩余请求数（计算属性）
  - `reset_time`: 窗口重置时间（计算属性）
  - `is_exceeded`: 是否超限（计算属性）

### 2. TokenBucket - 令牌桶算法
- **目的**：实现平滑的速率限制，允许突发流量
- **特性**：
  - 异步安全（asyncio.Lock）
  - 基于时间的令牌补充
  - 支持批量消费

### 3. SlidingWindowCounter - 滑动窗口计数器
- **目的**：实现精确的固定窗口限流
- **特性**：
  - 使用双端队列（deque）存储请求时间戳
  - 自动清理过期记录
  - 精确计算窗口内请求数

### 4. RateLimiter - 限流器核心
- **目的**：管理限流策略和状态
- **功能**：
  - 多算法支持（滑动窗口、令牌桶）
  - 客户端识别（用户ID/IP地址）
  - 差异化限流（认证 vs 未认证）
  - 后台清理任务

### 5. RateLimitMiddleware - 限流中间件
- **目的**：FastAPI 中间件集成
- **功能**：
  - 路径白名单
  - 限流检查
  - 429 响应生成
  - 限流头注入

### 6. RateLimitConfig - 配置模板
- **目的**：提供不同场景的预设配置
- **模板**：
  - `development_config()`: 开发环境（禁用限流）
  - `production_config()`: 生产环境（严格限流）
  - `api_config()`: API 专用（分钟级窗口）
  - `strict_config()`: 严格模式（低配额）

---

## 具体技术实现

### 限流算法实现

#### 1. 滑动窗口计数器（SlidingWindowCounter）
```python
class SlidingWindowCounter:
    def __init__(self, window_size: int, limit: int):
        self.window_size = window_size  # 窗口大小（秒）
        self.limit = limit              # 请求上限
        self.requests = deque()         # 请求时间戳队列
        self._lock = asyncio.Lock()     # 并发锁

    async def is_allowed(self) -> Tuple[bool, RateLimitInfo]:
        async with self._lock:
            now = time.time()
            window_start = now - self.window_size
            
            # 清理过期请求
            while self.requests and self.requests[0] < window_start:
                self.requests.popleft()
            
            # 检查限流
            current_requests = len(self.requests)
            allowed = current_requests < self.limit
            
            if allowed:
                self.requests.append(now)
            
            return allowed, RateLimitInfo(...)
```

**算法特点：**
- 精确统计窗口内请求数
- 内存占用与请求量成正比
- 适合精确限流场景

#### 2. 令牌桶算法（TokenBucket）
```python
class TokenBucket:
    def __init__(self, capacity: int, refill_rate: float):
        self.capacity = capacity        # 桶容量（最大令牌数）
        self.tokens = capacity          # 当前令牌数
        self.refill_rate = refill_rate  # 补充速率（令牌/秒）
        self.last_refill = time.time()  # 上次补充时间
        self._lock = asyncio.Lock()

    async def consume(self, tokens: int = 1) -> bool:
        async with self._lock:
            now = time.time()
            
            # 基于时间补充令牌
            time_passed = now - self.last_refill
            tokens_to_add = time_passed * self.refill_rate
            self.tokens = min(self.capacity, self.tokens + tokens_to_add)
            self.last_refill = now
            
            # 消费令牌
            if self.tokens >= tokens:
                self.tokens -= tokens
                return True
            return False
```

**算法特点：**
- 允许突发流量（桶内令牌）
- 平滑限制长期速率
- 适合需要弹性的场景

### 客户端识别策略

#### 识别优先级
```python
def _get_client_identifier(self, request: Request) -> str:
    # 1. 优先使用认证用户ID
    user = getattr(request.state, "user", None)
    if user:
        return f"user:{user.get('username', 'unknown')}"
    
    # 2. 回退到 IP 地址
    client_ip = self._get_client_ip(request)
    return f"ip:{client_ip}"
```

#### IP 地址提取
```python
def _get_client_ip(self, request: Request) -> str:
    # 1. X-Forwarded-For（代理链）
    forwarded_for = request.headers.get("X-Forwarded-For")
    if forwarded_for:
        return forwarded_for.split(",")[0].strip()
    
    # 2. X-Real-IP（单代理）
    real_ip = request.headers.get("X-Real-IP")
    if real_ip:
        return real_ip
    
    # 3. 直接连接
    return request.client.host if request.client else "unknown"
```

### 限流键生成
```python
def _get_rate_limit_key(self, request: Request) -> str:
    client_id = self._get_client_identifier(request)
    endpoint = f"{request.method}:{request.url.path}"
    return f"{client_id}:{endpoint}"
    # 示例: "user:alice:GET:/api/v1/pose/current"
```

### 差异化限流
```python
def _get_rate_limit(self, request: Request) -> int:
    user = getattr(request.state, "user", None)
    if user:
        return self.authenticated_limit  # 认证用户: 1000 req/hour
    return self.default_limit           # 未认证: 100 req/hour
```

### 限流响应头（RFC 6585）
```python
def get_rate_limit_headers(self, rate_limit_info: RateLimitInfo) -> Dict[str, str]:
    return {
        "X-RateLimit-Limit": str(rate_limit_info.limit),           # 配额上限
        "X-RateLimit-Remaining": str(rate_limit_info.remaining),   # 剩余请求
        "X-RateLimit-Reset": str(int(rate_limit_info.reset_time)), # 重置时间戳
        "X-RateLimit-Window": str(rate_limit_info.window_size),    # 窗口大小
    }

# 429 响应额外头
headers["Retry-After"] = str(int(rate_limit_info.reset_time - time.time()))
```

### 后台清理任务
```python
async def _cleanup_loop(self):
    """每 5 分钟清理一次过期数据"""
    while True:
        await asyncio.sleep(self._cleanup_interval)  # 300 秒
        await self._cleanup_old_data()

async def _cleanup_old_data(self):
    """清理超过 2 个窗口的过期数据"""
    cutoff = time.time() - (self.window_size * 2)
    
    for key, window in self._sliding_windows.items():
        # 清理过期时间戳
        while window.requests and window.requests[0] < cutoff:
            window.requests.popleft()
        
        # 删除空窗口
        if not window.requests:
            keys_to_remove.append(key)
```

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `v1/src/middleware/rate_limit.py` (465 行)

### 依赖文件
| 文件路径 | 用途 |
|---------|------|
| `v1/src/config/settings.py` | Settings 配置类，提供 enable_rate_limiting, rate_limit_requests, rate_limit_authenticated_requests, rate_limit_window |

### 被依赖文件
| 文件路径 | 用途 |
|---------|------|
| `v1/src/app.py` | 导入 RateLimitMiddleware 并添加到 FastAPI 应用 |

### 测试文件
| 文件路径 | 说明 |
|---------|------|
| `v1/tests/integration/test_rate_limiting.py` | 集成测试（565 行），测试限流策略、中间件、并发 |
| `v1/test_auth_rate_limit.py` | 认证和速率限制测试脚本（483 行） |

### 配置项（来自 settings.py）
```python
enable_rate_limiting: bool = True              # 限流开关
rate_limit_requests: int = 100                 # 默认限流（未认证）
rate_limit_authenticated_requests: int = 1000  # 认证用户限流
rate_limit_window: int = 3600                  # 限流窗口（秒）
```

---

## 依赖与外部交互

### 外部库依赖
| 库 | 用途 |
|---|------|
| `fastapi` | Request, Response, HTTPException, status |
| `starlette` | ASGIApp 类型定义 |
| `collections` | defaultdict, deque |
| `dataclasses` | @dataclass 装饰器 |

### 内部模块依赖
```python
from src.config.settings import Settings  # 配置管理
```

### 与 FastAPI 集成
- 中间件注册：`app.add_middleware(RateLimitMiddleware, settings=settings)`
- 执行顺序：最先执行（在其他中间件之前）

### 与认证中间件集成
- 从 `request.state.user` 获取认证信息
- 认证用户享受更高配额

---

## 风险、边界与改进建议

### 已知风险

#### 1. **内存增长风险（中危）**
- **问题**：`_sliding_windows` 和 `_token_buckets` 使用内存字典，无上限
- **影响**：大量不同客户端可能导致内存耗尽
- **现状**：有后台清理任务，但仅清理过期数据，不限制键数量

#### 2. **分布式环境局限（高危）**
- **问题**：限流状态存储在单进程内存中
- **影响**：多实例部署时，限流无法跨实例生效
- **示例**：用户在实例 A 达到限流，仍可访问实例 B

#### 3. **时钟回拨风险（低危）**
- **问题**：依赖 `time.time()`，系统时钟回拨可能导致异常行为
- **影响**：令牌桶可能错误补充令牌，或滑动窗口清理失败

#### 4. **IP 伪造风险（中危）**
- **问题**：`X-Forwarded-For` 和 `X-Real-IP` 可被客户端伪造
- **影响**：恶意用户可伪装成不同客户端绕过限流
- **缓解**：仅在受信任代理后使用这些头

### 边界情况

#### 1. **路径跳过白名单**
```python
skip_paths = [
    "/health",      # 健康检查
    "/metrics",     # 监控指标
    "/docs",        # API 文档
    "/redoc",       # ReDoc 文档
    "/openapi.json", # OpenAPI 规范
    "/static",      # 静态资源
]
```

#### 2. **限流禁用模式**
```python
if not self.enabled:
    return True, RateLimitInfo(
        requests=0,
        window_start=time.time(),
        window_size=self.window_size,
        limit=float('inf')  # 无限配额
    )
```

#### 3. **异常降级**
```python
except Exception as e:
    logger.error(f"Rate limiting middleware error: {e}")
    # 限流异常时允许请求通过
    return await call_next(request)
```

### 改进建议

#### 1. **Redis 后端（高优先级）**
```python
import redis.asyncio as redis

class RedisRateLimiter(RateLimiter):
    def __init__(self, settings: Settings, redis_client: redis.Redis):
        self.redis = redis_client
    
    async def check_rate_limit(self, request: Request) -> Tuple[bool, RateLimitInfo]:
        key = self._get_rate_limit_key(request)
        
        # 使用 Redis + Lua 脚本实现原子操作
        allowed, remaining = await self.redis.eval(
            SLIDING_WINDOW_LUA,
            1, key, str(self.window_size), str(self.limit)
        )
        return allowed, RateLimitInfo(...)
```

#### 2. **固定窗口优化**
```python
class FixedWindowCounter:
    """内存效率更高的固定窗口"""
    def __init__(self, window_size: int, limit: int):
        self.window_size = window_size
        self.limit = limit
        self.current_window = int(time.time() / window_size)
        self.count = 0
    
    def is_allowed(self) -> bool:
        window = int(time.time() / self.window_size)
        if window != self.current_window:
            self.current_window = window
            self.count = 0
        
        if self.count < self.limit:
            self.count += 1
            return True
        return False
```

#### 3. **IP 信誉系统**
```python
class IPReputation:
    """基于行为的动态限流"""
    def __init__(self):
        self.reputation_scores: Dict[str, float] = {}
    
    def get_limit_multiplier(self, client_ip: str) -> float:
        score = self.reputation_scores.get(client_ip, 0.5)
        # 低信誉 = 更严格限流
        return max(0.1, score)
```

#### 4. **限流事件通知**
```python
async def on_rate_limit_exceeded(self, request: Request, rate_limit_info: RateLimitInfo):
    """限流触发时的回调"""
    client_id = self._get_client_identifier(request)
    
    # 记录安全日志
    await security_logger.log(
        event="rate_limit_exceeded",
        client_id=client_id,
        endpoint=request.url.path,
        limit=rate_limit_info.limit
    )
    
    # 触发告警（如果频率过高）
    if await self.is_abusive(client_id):
        await alert_manager.send(f"Potential abuse detected from {client_id}")
```

#### 5. **自适应限流**
```python
class AdaptiveRateLimiter(RateLimiter):
    """根据系统负载动态调整限流"""
    async def get_dynamic_limit(self, request: Request) -> int:
        base_limit = self._get_rate_limit(request)
        
        # 根据 CPU/内存使用率调整
        cpu_usage = await system_monitor.get_cpu_usage()
        if cpu_usage > 80:
            return int(base_limit * 0.5)  # 降载
        elif cpu_usage < 30:
            return int(base_limit * 1.2)  # 放宽
        
        return base_limit
```

#### 6. **限流策略配置**
```python
# 支持按端点配置不同策略
endpoint_policies = {
    "/api/v1/pose/analyze": {
        "algorithm": "token_bucket",
        "capacity": 10,
        "refill_rate": 0.1  # 6 per minute
    },
    "/api/v1/stream/start": {
        "algorithm": "sliding_window",
        "window": 3600,
        "limit": 100
    }
}
```

### 生产环境建议

1. **必须启用 Redis 后端**：多实例部署时确保限流一致性
2. **配置代理信任**：正确设置 `X-Forwarded-For` 处理
3. **监控限流指标**：
   - 限流触发率
   - 不同客户端的限流分布
   - 内存使用量
4. **渐进式限流**：
   - 首次超限：警告
   - 多次超限：临时封禁
   - 恶意行为：永久封禁
