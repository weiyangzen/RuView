# cors.py 研究文档

## 场景与职责

`cors.py` 是 WiFi-DensePose API 的跨域资源共享（CORS）中间件模块，负责处理浏览器跨域请求的安全策略。该模块在前后端分离架构中至关重要，确保 Web 前端应用能够安全地访问 API 资源。

**核心职责：**
1. 处理 CORS 预检请求（OPTIONS）
2. 验证和允许跨域来源（Origin）
3. 管理允许的 HTTP 方法和请求头
4. 控制凭证（Credentials）传输
5. 暴露特定的响应头给前端

**适用场景：**
- 前端应用（React/Vue/Angular）调用 API
- 第三方域名访问 API
- WebSocket 跨域连接
- API 文档（Swagger/ReDoc）浏览
- 开发环境跨域调试

---

## 功能点目的

### 1. CORSMiddleware - 增强型 CORS 中间件
- **目的**：提供比 FastAPI 内置更严格的 CORS 控制
- **特性**：
  - 生产环境严格来源检查
  - 通配符模式匹配支持（如 `*.example.com`）
  - 详细的 CORS 违规日志记录
  - 预检请求参数验证

### 2. setup_cors_middleware - 快速配置函数
- **目的**：简化 CORS 中间件集成
- **行为**：根据 settings 自动配置 FastAPI 内置 CORS

### 3. CORSConfig - 配置模板类
- **目的**：提供不同环境的预设配置
- **模板**：
  - `development_config()`: 开发环境（允许所有来源）
  - `production_config()`: 生产环境（严格白名单）
  - `api_only_config()`: API 专用（无凭证）
  - `websocket_config()`: WebSocket 专用配置

### 4. validate_cors_config - 配置验证
- **目的**：检查 CORS 配置安全性问题
- **检测项**：
  - 生产环境使用通配符 `*`
  - 凭证与通配符冲突
  - 无效的来源格式

---

## 具体技术实现

### CORS 协议实现

#### 1. 预检请求处理（`_handle_preflight`）
```
请求: OPTIONS /api/resource
Headers:
  Origin: https://frontend.example.com
  Access-Control-Request-Method: POST
  Access-Control-Request-Headers: Content-Type,Authorization

处理流程:
1. 提取 Origin、请求方法、请求头
2. 验证来源是否在白名单（_is_origin_allowed）
   └─ 不匹配 → 返回 403 Forbidden
3. 验证请求方法是否在允许列表
   └─ 不匹配 → 返回 405 Method Not Allowed
4. 验证请求头是否全部允许
   └─ 不匹配 → 返回 400 Bad Request
5. 构建预检响应头
   ├─ Access-Control-Allow-Origin: <origin>
   ├─ Access-Control-Allow-Methods: <methods>
   ├─ Access-Control-Allow-Headers: <headers>
   ├─ Access-Control-Max-Age: 600
   └─ Access-Control-Allow-Credentials: true（如启用）
6. 返回 200 OK
```

#### 2. 实际请求处理（`__call__`）
```
处理流程:
1. 检查是否为 HTTP 请求（跳过 WebSocket）
2. 判断是否为预检请求（OPTIONS + access-control-request-method）
3. 预检请求 → _handle_preflight
4. 实际请求 → 包装 send 函数添加 CORS 头
5. 调用下游中间件/处理器
6. 在响应头中添加 Access-Control-Allow-Origin 等
```

### 来源验证算法

#### 严格模式（生产环境）
```python
strict_origin_check = settings.is_production

# 验证逻辑:
if not origin:
    return not strict_origin_check  # 生产环境拒绝无 Origin 请求

if "*" in allow_origins and not is_production:
    return True  # 开发环境允许通配符

if origin in allow_origins:
    return True  # 精确匹配

# 通配符模式匹配
for pattern in allow_origins:
    if match_origin_pattern(origin, pattern):
        return True
```

#### 通配符匹配（`_match_origin_pattern`）
```python
# 支持模式: "*.example.com"
if pattern.startswith("*."):
    domain = pattern[2:]  # "example.com"
    parsed_origin = urlparse(origin)
    origin_host = parsed_origin.netloc  # "sub.example.com"
    
    # 检查后缀匹配
    return origin_host.endswith(domain)
```

### 数据结构

#### 默认允许头
```python
allow_headers = [
    "Accept",
    "Accept-Language",
    "Content-Language",
    "Content-Type",
    "Authorization",
    "X-Requested-With",
    "X-Request-ID",
    "X-User-Agent",
]
```

#### 默认暴露头
```python
expose_headers = [
    "X-Request-ID",
    "X-Response-Time",
    "X-Rate-Limit-Remaining",
    "X-Rate-Limit-Reset",
]
```

#### 默认允许方法
```python
allow_methods = ["GET", "POST", "PUT", "DELETE", "OPTIONS", "PATCH"]
```

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `v1/src/middleware/cors.py` (375 行)

### 依赖文件
| 文件路径 | 用途 |
|---------|------|
| `v1/src/config/settings.py` | Settings 配置类，提供 cors_origins, cors_allow_credentials, cors_enabled, is_production |

### 被依赖文件
| 文件路径 | 用途 |
|---------|------|
| `v1/src/app.py` | 调用 setup_cors_middleware 或直接使用 CORSMiddleware |

### 配置项（来自 settings.py）
```python
cors_enabled: bool = True              # CORS 开关
cors_origins: List[str] = ["*"]        # 允许的来源列表
cors_allow_credentials: bool = True    # 允许携带凭证
is_production: bool                   # 生产环境标志（影响严格模式）
```

---

## 依赖与外部交互

### 外部库依赖
| 库 | 用途 |
|---|------|
| `fastapi` | Request, Response, CORSMiddleware（内置） |
| `starlette` | ASGIApp 类型定义 |
| `urllib.parse` | urlparse 用于来源解析 |

### 内部模块依赖
```python
from src.config.settings import Settings  # 配置管理
```

### 与 FastAPI 集成
- 通过 `setup_cors_middleware(app, settings)` 函数集成
- 使用 FastAPI 内置的 `CORSMiddleware` 作为底层实现
- 中间件执行顺序：在 AuthenticationMiddleware 之后

### 与日志系统集成
- 违规日志：`logger.warning(f"CORS preflight rejected for origin: {origin}")`
- 调试日志：`logger.debug(f"CORS preflight approved for origin: {origin}")`

---

## 风险、边界与改进建议

### 已知风险

#### 1. **通配符与凭证冲突（高危）**
- **问题**：`Access-Control-Allow-Credentials: true` 与 `Access-Control-Allow-Origin: *` 不能共存
- **现状**：代码已检测并记录警告，但不会阻止
- **建议**：在验证函数中强制拒绝这种配置

#### 2. **生产环境配置风险**
- **问题**：`validate_cors_config` 仅返回警告，不阻止启动
- **影响**：配置错误可能导致安全漏洞
- **建议**：生产环境配置错误应阻止应用启动

#### 3. **通配符模式匹配局限**
- **问题**：仅支持 `*.domain.com` 格式，不支持更复杂的模式
- **示例**：不支持 `https://*.example.com:8080`

### 边界情况

#### 1. **来源格式边界**
```python
# 有效格式
"https://example.com"
"http://localhost:3000"
"*"
"*.example.com"

# 无效格式（会被 validate_cors_config 检测）
"example.com"           # 缺少协议
"https://"              # 缺少主机
```

#### 2. **空 Origin 处理**
- 浏览器直接访问（非跨域）时 Origin 可能为空
- 生产环境（strict_origin_check=True）会拒绝空 Origin
- 开发环境允许空 Origin

#### 3. **预检缓存**
- `max_age=600`（10分钟）控制预检响应缓存
- 生产环境配置为 3600（1小时）以减少预检请求

### 改进建议

#### 1. **增强模式匹配**
```python
import fnmatch

def _match_origin_pattern(self, origin: str, pattern: str) -> bool:
    """支持 fnmatch 模式（Unix shell 风格）"""
    if fnmatch.fnmatch(origin, pattern):
        return True
    # 保持原有逻辑...
```

#### 2. **动态来源验证**
```python
# 支持数据库/配置中心动态加载来源
class DynamicCORSMiddleware(CORSMiddleware):
    async def _is_origin_allowed(self, origin: str) -> bool:
        # 从 Redis/数据库获取最新白名单
        allowed = await self.origin_cache.get_allowed_origins()
        return origin in allowed
```

#### 3. **CORS 报告端点**
```python
@app.get("/api/v1/cors/report")
async def cors_report():
    """返回当前 CORS 配置（仅管理员）"""
    return {
        "allowed_origins": settings.cors_origins,
        "allowed_methods": allow_methods,
        "allowed_headers": allow_headers,
        "credentials_enabled": settings.cors_allow_credentials
    }
```

#### 4. **安全头增强**
```python
# 添加额外的安全响应头
security_headers = {
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "Referrer-Policy": "strict-origin-when-cross-origin"
}
```

#### 5. **Vary 头处理**
```python
# 确保缓存正确性
if self.allow_credentials or len(self.allow_origins) > 1:
    headers["Vary"] = "Origin"
```

#### 6. **配置热重载**
```python
# 监听配置变化，无需重启应用
async def reload_cors_config(self):
    new_origins = await self.config_watcher.get_cors_origins()
    self.allow_origins = new_origins
```

### 生产环境检查清单

- [ ] 禁用通配符 `*`，使用明确的来源列表
- [ ] 启用 `strict_origin_check`
- [ ] 验证所有来源格式正确（包含协议）
- [ ] 确保凭证配置与来源配置一致
- [ ] 配置适当的 `max_age`（建议 3600）
- [ ] 启用 CORS 违规日志记录
- [ ] 定期审计允许的来源列表
