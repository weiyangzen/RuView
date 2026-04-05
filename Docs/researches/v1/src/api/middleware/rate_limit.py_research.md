# v1/src/api/middleware/rate_limit.py 研究文档

## 场景与职责

该文件实现 WiFi-DensePose API 的速率限制中间件，基于 FastAPI 的 `BaseHTTPMiddleware` 构建。使用滑动窗口算法（Sliding Window）跟踪和限制客户端请求频率，防止 API 滥用和 DDoS 攻击。

**核心职责：**
- 拦截所有 HTTP 请求进行速率限制检查
- 基于用户类型（匿名/认证/管理员）应用不同的限制策略
- 对特定端点实施更严格的速率限制
- 临时阻止违规客户端（5分钟封禁）
- 在响应头中提供速率限制信息
- 记录违规事件用于监控

## 功能点目的

### 1. RateLimitMiddleware 类 - 主中间件

**目的：** 实现完整的请求速率限制流程

**关键设计：**
- 继承 `BaseHTTPMiddleware`，符合 FastAPI/Starlette 中间件规范
- 三层限制策略：匿名用户 < 认证用户 < 管理员
- 路径特定限制：对资源密集型端点（如 `/analyze`）实施更严格限制
- 渐进式惩罚：违规超过5次触发临时封禁

### 2. 滑动窗口算法

**目的：** 精确控制时间窗口内的请求数量

**实现方式：**
- 使用 `collections.deque` 存储请求时间戳
- 每次检查时移除窗口外的旧记录
- 计算当前窗口内请求数，判断是否超限

**优势：**
- 比固定窗口更公平（避免窗口边界突发）
- 实现简单，内存占用可控
- 支持精确的重试时间计算

### 3. 客户端识别策略

**目的：** 准确识别请求来源，防止绕过限制

**识别层级：**
1. 认证用户 ID（最可靠）
2. IP 地址 + User-Agent 哈希（匿名用户）

### 4. 违规处理机制

**目的：** 防止恶意客户端持续滥用 API

**策略：**
- 首次违规：返回 429 状态码
- 累计违规 > 5次：临时封禁 5分钟
- 封禁期间所有请求直接拒绝

## 具体技术实现

### 关键流程

#### 速率限制检查流程（dispatch 方法）

```
1. 检查是否为豁免路径 → 是则直接放行
2. 获取客户端标识符
3. 检查客户端是否处于封禁期
4. 确定用户类型（匿名/认证/管理员）
5. 检查通用速率限制
6. 检查路径特定限制（如有）
7. 记录请求时间戳
8. 添加速率限制响应头
```

#### 滑动窗口检查流程（_check_limit）

```
1. 获取客户端+限制类型的请求队列
2. 移除窗口时间外的旧请求
3. 检查当前请求数是否 >= 限制
4. 如超限，计算重试时间（最旧请求 + 窗口大小）
5. 如未超限，记录当前请求时间
```

### 数据结构

#### 速率限制配置
```python
self.rate_limits = {
    "anonymous": {
        "requests": settings.rate_limit_requests,      # 默认 100
        "window": settings.rate_limit_window,          # 默认 3600秒
        "burst": 10
    },
    "authenticated": {
        "requests": settings.rate_limit_authenticated_requests,  # 默认 1000
        "window": settings.rate_limit_window,
        "burst": 50
    },
    "admin": {
        "requests": 10000,  # 管理员几乎无限制
        "window": settings.rate_limit_window,
        "burst": 100
    }
}
```

#### 路径特定限制
```python
self.path_limits = {
    "/api/v1/pose/current": {"requests": 60, "window": 60},      # 1/秒
    "/api/v1/pose/analyze": {"requests": 10, "window": 60},     # 10/分钟
    "/api/v1/pose/calibrate": {"requests": 1, "window": 300},   # 1/5分钟
    "/api/v1/stream/start": {"requests": 5, "window": 60},      # 5/分钟
    "/api/v1/stream/stop": {"requests": 5, "window": 60},       # 5/分钟
}
```

#### 请求计数存储
```python
# 使用 defaultdict + deque 实现滑动窗口
self.request_counts: Dict[str, deque] = defaultdict(lambda: deque())

# 键格式: "{client_id}:{limit_type}"
# 如: "ip:192.168.1.1:abc12345:general"
# 如: "ip:192.168.1.1:abc12345:path:/api/v1/pose/analyze"
```

#### 封禁列表
```python
self.blocked_clients: Dict[str, float] = {}
# 键: 客户端ID
# 值: 解封时间戳
```

### 算法实现

#### 滑动窗口算法
```python
def _check_limit(self, client_id: str, limit_type: str, 
                 max_requests: int, window: int, now: float) -> Dict:
    key = f"{client_id}:{limit_type}"
    requests = self.request_counts[key]
    
    # 移除旧请求
    cutoff = now - window
    while requests and requests[0] <= cutoff:
        requests.popleft()
    
    # 检查限制
    if len(requests) >= max_requests:
        oldest_request = requests[0] if requests else now
        retry_after = int(oldest_request + window - now) + 1
        return {"allowed": False, "retry_after": retry_after, ...}
    
    return {"allowed": True, ...}
```

#### 客户端标识生成
```python
def _get_client_id(self, request: Request) -> str:
    # 优先使用认证用户ID
    if hasattr(request.state, 'user') and request.state.user:
        return f"user:{request.state.user['id']}"
    
    # 匿名用户使用 IP + User-Agent 哈希
    client_ip = request.client.host if request.client else "unknown"
    user_agent = request.headers.get("user-agent", "")
    user_agent_hash = str(hash(user_agent))[:8]
    
    return f"ip:{client_ip}:{user_agent_hash}"
```

### 响应头规范

| 头名称 | 说明 | 示例 |
|--------|------|------|
| `X-RateLimit-Limit` | 请求限制数 | 100 |
| `X-RateLimit-Remaining` | 剩余请求数 | 87 |
| `X-RateLimit-Window` | 窗口大小（秒） | 3600 |
| `X-RateLimit-Reset` | 窗口重置时间戳 | 1712304000 |
| `Retry-After` | 重试等待时间（秒） | 60 |

## 关键代码路径与文件引用

### 调用方

```
v1/src/api/main.py (行22, 152-153)
├── from src.api.middleware.rate_limit import RateLimitMiddleware
└── app.add_middleware(RateLimitMiddleware)  # 条件添加
```

### 被调用方/依赖

```
v1/src/config/settings.py
├── rate_limit_requests (默认 100)
├── rate_limit_authenticated_requests (默认 1000)
├── rate_limit_window (默认 3600)
└── enable_rate_limiting (默认 True)
```

### 测试文件

```
v1/tests/integration/test_rate_limiting.py (565行)
├── MockRateLimiter 类 - 模拟速率限制器
├── TestRateLimitingBasic - 基础功能测试
├── TestRateLimitMiddleware - 中间件集成测试
├── TestRateLimitingStrategies - 算法策略测试
│   ├── sliding_window_limiter - 滑动窗口测试
│   └── token_bucket_limiter - 令牌桶测试
└── TestRateLimitingPerformance - 性能测试

v1/test_auth_rate_limit.py (164-251)
├── test_rate_limiting() - 异步速率限制测试
├── test_rate_limit_headers() - 响应头测试
└── 支持并发请求测试
```

### 平行实现（重复代码）

```
v1/src/middleware/rate_limit.py (465行)
├── RateLimiter 类 - 更完整的实现
├── TokenBucket 类 - 令牌桶算法
├── SlidingWindowCounter 类 - 滑动窗口计数器
├── RateLimitInfo dataclass - 类型化信息
└── 支持背景清理任务
```

## 依赖与外部交互

### 外部依赖

| 包 | 用途 | 版本约束 |
|----|------|----------|
| `fastapi` | Request/Response 类型，JSONResponse | >=0.100.0 |
| `starlette` | BaseHTTPMiddleware | 随 FastAPI |

### 内部依赖

```python
from src.config.settings import get_settings  # 配置获取
```

### 配置项

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `enable_rate_limiting` | True | 速率限制开关 |
| `rate_limit_requests` | 100 | 匿名用户每小时请求数 |
| `rate_limit_authenticated_requests` | 1000 | 认证用户每小时请求数 |
| `rate_limit_window` | 3600 | 限制窗口（秒） |

## 风险、边界与改进建议

### 当前风险

1. **内存存储限制**
   ```python
   self.request_counts = defaultdict(lambda: deque())
   self.blocked_clients = {}
   ```
   - 所有数据存储在内存中
   - 高并发或长时间运行可能导致内存泄漏
   - 多实例部署时限制不共享，客户端可绕过限制

2. **重复实现问题**
   - 与 `src/middleware/rate_limit.py` 功能重叠
   - 后者实现更完整（含 TokenBucket、SlidingWindowCounter）
   - 维护成本高

3. **哈希冲突风险**
   ```python
   user_agent_hash = str(hash(user_agent))[:8]
   ```
   - 使用 Python 内置 `hash()`，不同进程可能不同（Python 3.3+ 随机化）
   - 截断为8位增加冲突概率
   - 不同 User-Agent 可能映射到相同哈希

4. **封禁机制问题**
   ```python
   if rate_limit_result.get("violations", 0) > 5:
       self._block_client(client_id, duration=300)
   ```
   - `violations` 字段在 `_check_limit` 返回中不存在
   - 封禁逻辑实际上永远不会触发

5. **缺少数据清理**
   - 没有定期清理 `request_counts` 中的旧数据
   - 长时间运行后内存持续增长

### 边界情况

1. **时间回拨**
   - 依赖系统时间进行窗口计算
   - 如果系统时间回拨，可能导致错误限制

2. **并发请求**
   ```python
   # 非原子操作
   if len(requests) >= max_requests:
       return {"allowed": False, ...}
   # 另一个线程可能在此间隙添加请求
   ```
   - 多线程环境下存在竞态条件
   - 可能允许略超限制的请求通过

3. **时钟精度**
   - 使用 `time.time()`（秒级精度）
   - 极高并发时可能无法精确限制

4. **IPv6 处理**
   - 直接使用 `request.client.host` 作为 IP
   - IPv6 地址可能包含端口信息，需要规范化

### 改进建议

1. **使用 Redis 存储**
   ```python
   import redis
   from redis.asyncio import Redis
   
   class RedisRateLimiter:
       def __init__(self, redis: Redis):
           self._redis = redis
       
       async def is_allowed(self, key: str, max_requests: int, window: int) -> bool:
           pipe = self._redis.pipeline()
           now = time.time()
           
           # 移除旧记录
           pipe.zremrangebyscore(key, 0, now - window)
           # 添加当前请求
           pipe.zadd(key, {str(now): now})
           # 获取计数
           pipe.zcard(key)
           # 设置过期
           pipe.expire(key, window)
           
           _, _, count, _ = await pipe.execute()
           return count <= max_requests
   ```

2. **修复封禁逻辑**
   ```python
   def _check_rate_limits(self, client_id: str, path: str, user_type: str) -> Dict:
       # ... 现有代码 ...
       
       # 添加违规计数
       violations = self._get_violations(client_id)
       if not general_result["allowed"]:
           violations += 1
           self._record_violation(client_id)
           
           if violations > 5:
               self._block_client(client_id, duration=300)
       
       return {"allowed": general_result["allowed"], 
               "violations": violations, ...}
   ```

3. **添加定期清理**
   ```python
   async def _cleanup_task(self):
       """背景任务：定期清理旧数据"""
       while True:
           await asyncio.sleep(3600)  # 每小时
           now = time.time()
           cutoff = now - 7200  # 保留2小时
           
           for key in list(self.request_counts.keys()):
               requests = self.request_counts[key]
               while requests and requests[0] < cutoff:
                   requests.popleft()
               if not requests:
                   del self.request_counts[key]
   ```

4. **改进客户端标识**
   ```python
   import hashlib
   
   def _get_client_id(self, request: Request) -> str:
       # 优先使用认证用户ID
       if hasattr(request.state, 'user') and request.state.user:
           return f"user:{request.state.user['id']}"
       
       # 使用更可靠的哈希
       client_ip = self._get_client_ip(request)
       user_agent = request.headers.get("user-agent", "")
       
       # 使用 SHA256 并取前16位
       hash_input = f"{client_ip}:{user_agent}".encode()
       user_agent_hash = hashlib.sha256(hash_input).hexdigest()[:16]
       
       return f"ip:{client_ip}:{user_agent_hash}"
   
   def _get_client_ip(self, request: Request) -> str:
       """获取真实客户端 IP，处理代理"""
       forwarded = request.headers.get("X-Forwarded-For")
       if forwarded:
           return forwarded.split(",")[0].strip()
       
       real_ip = request.headers.get("X-Real-IP")
       if real_ip:
           return real_ip
       
       return request.client.host if request.client else "unknown"
   ```

5. **合并中间件实现**
   ```python
   # 建议统一使用 src/middleware/rate_limit.py
   # 因其功能更完整，包含：
   # - TokenBucket 算法（突发流量处理更好）
   # - SlidingWindowCounter（精确控制）
   # - 背景清理任务
   # - 更完善的类型注解
   ```

6. **添加分布式支持**
   ```python
   # 使用 Redis 作为后端，支持多实例
   # 或使用一致性哈希在实例间同步状态
   ```
