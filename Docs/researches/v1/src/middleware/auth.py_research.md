# auth.py 研究文档

## 场景与职责

`auth.py` 是 WiFi-DensePose API 的认证与授权中间件，负责处理 JWT 令牌管理、用户认证、权限控制和请求鉴权。该模块在 API 安全架构中处于核心位置，为所有受保护的端点提供统一的身份验证机制。

**核心职责：**
1. JWT 令牌的生成、验证和刷新
2. 用户身份认证（用户名/密码验证）
3. 基于角色的访问控制（RBAC）
4. 请求级别的认证中间件处理
5. 用户会话管理和上下文传递

**适用场景：**
- API 端点保护（`/api/*`, `/ws/*`）
- WebSocket 连接认证
- 用户登录/注册流程
- 权限敏感操作的访问控制

---

## 功能点目的

### 1. TokenManager - JWT 令牌管理
- **目的**：提供标准化的 JWT 令牌生命周期管理
- **功能**：
  - `create_access_token`: 创建带过期时间的访问令牌
  - `verify_token`: 验证令牌有效性和签名
  - `decode_token_claims`: 解码令牌声明（用于已验证令牌的检查）

### 2. UserManager - 用户管理
- **目的**：管理用户账户生命周期（内存存储，非持久化）
- **功能**：
  - `hash_password/verify_password`: 使用 bcrypt 进行密码哈希和验证
  - `authenticate_user`: 完整的用户认证流程
  - `create_user/update_user/deactivate_user`: 用户 CRUD 操作

### 3. AuthenticationMiddleware - 认证中间件
- **目的**：FastAPI 中间件实现，拦截请求进行认证检查
- **功能**：
  - 路径白名单跳过（健康检查、文档端点等）
  - 从 Header 或 Query 参数提取令牌
  - WebSocket 特殊处理（从 query params 获取 token）
  - 用户上下文注入到 request.state

### 4. 权限控制工具
- **目的**：提供装饰器和依赖函数进行细粒度权限控制
- **功能**：
  - `require_role`: 装饰器方式要求特定角色
  - `require_authentication`: FastAPI 依赖函数
  - `get_current_user`: 获取当前认证用户信息

---

## 具体技术实现

### JWT 令牌结构
```python
# Token 载荷结构
{
    "sub": "username",           # 主题（用户名）
    "email": "user@example.com", # 用户邮箱
    "roles": ["user", "admin"],  # 角色列表
    "exp": 1234567890,           # 过期时间
    "iat": 1234567800            # 签发时间
}
```

### 关键流程

#### 1. 请求认证流程（`_authenticate_request`）
```
1. 从 Authorization Header 提取令牌
   └─ 格式: "Bearer <token>"
2. WebSocket 回退：从 query_params 获取 token
3. 验证令牌格式（scheme 必须为 bearer）
4. 使用 TokenManager.verify_token 解码 JWT
5. 从 payload 提取 username (sub)
6. 查询 UserManager 获取用户信息
7. 检查用户是否激活 (is_active)
8. 返回净化后的用户信息（不含敏感数据）
```

#### 2. 中间件执行流程（`__call__`）
```
1. 检查是否跳过认证（_should_skip_auth）
   └─ 白名单: /health, /metrics, /docs, /auth/*, /static
2. 检查认证是否全局禁用
3. 执行认证流程
4. 将用户信息注入 request.state.user
5. 设置请求上下文（用于日志追踪）
6. 调用下一个中间件/处理器
7. 添加响应头（X-User, X-User-Roles）
8. 异常处理转换
   ├─ AuthenticationError → 401 Unauthorized
   ├─ AuthorizationError → 403 Forbidden
   └─ 其他异常 → 500 Internal Server Error
```

#### 3. 登录流程（`login`）
```
1. UserManager.authenticate_user 验证凭据
2. 构建 token_data（sub, email, roles）
3. TokenManager.create_access_token 生成 JWT
4. 返回令牌元数据（access_token, token_type, expires_in, user）
```

### 数据结构

#### 用户数据结构
```python
user = {
    "username": str,           # 用户名（唯一标识）
    "email": str,              # 邮箱
    "hashed_password": str,    # bcrypt 哈希密码
    "roles": List[str],        # 角色列表（默认 ["user"]）
    "is_active": bool,         # 激活状态
    "created_at": datetime,    # 创建时间
}
```

#### 受保护字段（更新时不可修改）
- `username`, `created_at`, `hashed_password`

### 密码安全
- **算法**：bcrypt（通过 passlib.CryptContext）
- **配置**：`schemes=["bcrypt"], deprecated="auto"`

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `v1/src/middleware/auth.py` (457 行)

### 依赖文件
| 文件路径 | 用途 |
|---------|------|
| `v1/src/config/settings.py` | Settings 配置类，提供 secret_key, jwt_algorithm, jwt_expire_hours, enable_authentication |
| `v1/src/logger.py` | set_request_context 函数，用于设置请求上下文 |

### 被依赖文件
| 文件路径 | 用途 |
|---------|------|
| `v1/src/app.py` | 导入 AuthenticationMiddleware 并添加到 FastAPI 应用 |
| `v1/src/api/routers/*.py` | 使用 require_authentication, require_role, get_current_user 进行端点保护 |

### 测试文件
| 文件路径 | 说明 |
|---------|------|
| `v1/tests/integration/test_authentication.py` | 集成测试（571 行），测试 JWT、用户认证、权限依赖 |
| `v1/test_auth_rate_limit.py` | 认证和速率限制测试脚本（483 行） |

### 配置项（来自 settings.py）
```python
secret_key: str                    # JWT 签名密钥（必需）
jwt_algorithm: str = "HS256"       # JWT 算法
jwt_expire_hours: int = 24         # 令牌过期时间
enable_authentication: bool = True # 认证开关
```

---

## 依赖与外部交互

### 外部库依赖
| 库 | 用途 |
|---|------|
| `fastapi` | HTTPBearer, HTTPException, Request, Response, status |
| `python-jose` | JWT 编码/解码（jwt.encode, jwt.decode, JWTError） |
| `passlib` | bcrypt 密码哈希（CryptContext） |

### 内部模块依赖
```python
from src.config.settings import Settings      # 配置管理
from src.logger import set_request_context    # 请求上下文设置
```

### 与 FastAPI 集成
- 作为中间件通过 `app.add_middleware(AuthenticationMiddleware, settings=settings)` 注册
- 执行顺序：在 RateLimitMiddleware 之后，CORS 之前

### 与日志系统集成
- 使用 `set_request_context(user_id=...)` 将用户 ID 注入日志上下文
- 便于追踪用户行为和审计

---

## 风险、边界与改进建议

### 已知风险

#### 1. **内存存储风险（高危）**
- **问题**：UserManager 使用内存字典 `_users` 存储用户数据
- **影响**：应用重启后所有用户数据丢失，无法水平扩展
- **现状**：注释明确说明 "In a real application, this would connect to a database"

#### 2. **全局单例风险**
- **问题**：`_auth_middleware` 全局变量在模块级别缓存
- **影响**：测试隔离困难，可能导致状态泄漏

#### 3. **JWT 密钥管理**
- **问题**：依赖 settings.secret_key，如果配置为弱密钥或默认值存在风险
- **建议**：生产环境必须配置强密钥，定期轮换

#### 4. **时区处理**
- **问题**：使用 `datetime.utcnow()`，在 Python 3.12+ 中已弃用
- **建议**：迁移到 `datetime.now(timezone.utc)`

### 边界情况

#### 1. **令牌提取边界**
- WebSocket 路径以 `/ws` 开头时，支持从 query_params 获取 token
- 支持格式：`/ws/endpoint?token=<jwt>`

#### 2. **路径跳过白名单**
```python
skip_paths = [
    "/health", "/metrics", "/docs", "/redoc",
    "/openapi.json", "/auth/login", "/auth/register", "/static"
]
```

#### 3. **角色权限边界**
- `admin` 角色拥有所有权限（硬编码特权）
- 其他角色需要显式匹配

### 改进建议

#### 1. **持久化存储（高优先级）**
```python
# 建议实现
class DatabaseUserManager(UserManager):
    def __init__(self, db_session):
        self.db = db_session
    
    async def get_user(self, username: str) -> Optional[Dict]:
        # 查询数据库而非内存字典
        pass
```

#### 2. **Redis 令牌黑名单**
- 实现令牌撤销机制
- 支持用户登出后立即失效令牌

#### 3. **刷新令牌机制增强**
- 当前实现仅重新签发，无刷新令牌概念
- 建议实现双令牌策略（access + refresh token）

#### 4. **审计日志**
- 记录登录成功/失败事件
- 记录权限拒绝事件

#### 5. **速率限制集成**
- 对登录端点实施暴力破解保护
- 与 rate_limit.py 联动

#### 6. **类型安全增强**
```python
# 建议使用 TypedDict
from typing import TypedDict

class UserInfo(TypedDict):
    username: str
    email: str
    roles: List[str]
    is_active: bool
```

#### 7. **测试改进**
- 当前测试使用大量 mock，建议增加真实 JWT 测试
- 添加并发测试验证线程安全

### 安全加固建议

1. **密码策略**：增加最小长度、复杂度要求
2. **登录失败锁定**：多次失败后临时锁定账户
3. **设备指纹**：绑定令牌到设备特征
4. **敏感操作二次验证**：关键操作要求重新认证
