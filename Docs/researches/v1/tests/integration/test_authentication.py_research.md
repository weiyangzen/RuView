# test_authentication.py 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`v1/tests/integration/test_authentication.py` 是WiFi-DensePose系统的**认证授权集成测试套件**，专注于JWT（JSON Web Token）认证流程、用户权限管理和访问控制。该测试文件采用London School TDD方法论，所有测试初始状态设计为失败，驱动开发者实现完整的认证系统。

### 1.2 核心职责
- **JWT Token生命周期测试**：创建、验证、刷新、过期处理
- **用户认证流程测试**：用户名/密码验证、用户状态检查
- **授权依赖测试**：当前用户获取、活跃用户检查、管理员权限
- **权限系统测试**：基于角色的访问控制（RBAC）
- **区域/路由器访问控制**：资源级别的权限验证

### 1.3 测试范围
| 测试类别 | 覆盖功能 | 测试类 |
|----------|----------|--------|
| JWT认证 | Token创建、验证、刷新、过期 | `TestJWTAuthentication` |
| 用户认证 | 登录验证、用户状态 | `TestUserAuthentication` |
| 授权依赖 | 依赖注入函数 | `TestAuthorizationDependencies` |
| 资源访问 | 区域/路由器访问控制 | `TestZoneAndRouterAccess` |

---

## 2. 功能点目的

### 2.1 JWT认证流程
```
┌─────────────────────────────────────────────────────────────────┐
│                     JWT认证流程                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    create_token()    ┌──────────────┐        │
│  │  User Data   │ ───────────────────> │  JWT Token   │        │
│  │  + Claims    │                      │  (HS256)     │        │
│  └──────────────┘                      └──────────────┘        │
│                                               │                  │
│                                               │ verify_token()   │
│                                               ▼                  │
│  ┌──────────────┐    refresh_token()   ┌──────────────┐        │
│  │  New Token   │ <─────────────────── │  Validate    │        │
│  │  (new iat)   │                      │  Signature   │        │
│  └──────────────┘                      └──────────────┘        │
│                                               │                  │
│                                               │ Expired?         │
│                                               ▼                  │
│                                       ┌──────────────┐        │
│                                       │  HTTP 401    │        │
│                                       │  Unauthorized│        │
│                                       └──────────────┘        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 权限模型
```
┌─────────────────────────────────────────────────────────────────┐
│                     权限层级模型                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Level 4: Admin (is_admin=True)                                 │
│           └── 所有权限，绕过所有检查                             │
│                                                                  │
│  Level 3: Authenticated (is_active=True)                        │
│           └── 基本API访问权限                                    │
│                                                                  │
│  Level 2: Permission-based (permissions=["read", "write"])      │
│           └── 特定操作权限                                       │
│                                                                  │
│  Level 1: Zone/Router Access (zones=["zone1"], routers=["r1"])  │
│           └── 资源级别访问控制                                   │
│                                                                  │
│  Level 0: Anonymous                                             │
│           └── 仅公开端点                                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 测试用例映射
| 测试方法 | 测试场景 | 期望行为 |
|----------|----------|----------|
| `test_jwt_token_creation` | 创建有效Token | 返回字符串Token，可解码 |
| `test_jwt_token_verification` | 验证有效Token | 返回payload，包含exp/iat |
| `test_expired_token_rejection` | 过期Token | 抛出HTTPException(401) |
| `test_invalid_token_rejection` | 无效Token | 抛出HTTPException(401) |
| `test_token_refresh` | 刷新Token | 新Token，新iat，相同sub |
| `test_user_authentication_success` | 正确密码登录 | 返回用户对象 |
| `test_user_authentication_failure` | 错误密码登录 | 返回None |
| `test_get_current_user_with_valid_token` | 有效Token获取用户 | 返回用户字典 |
| `test_require_active_user` | 活跃用户检查 | 活跃通过，非活跃403 |
| `test_require_admin_user` | 管理员检查 | 管理员通过，普通用户403 |
| `test_permission_checking` | 权限检查 | 有权限通过，无权限403 |
| `test_zone_access_validation` | 区域访问验证 | 有权限通过，无权限403 |

---

## 3. 具体技术实现

### 3.1 JWT Token结构
```python
# JWT Payload结构
{
    "sub": "user-001",                    # 主题（用户ID）
    "username": "testuser",               # 用户名
    "email": "test@example.com",          # 邮箱
    "is_admin": False,                    # 管理员标志
    "is_active": True,                    # 活跃状态
    "permissions": ["read", "write"],     # 权限列表
    "exp": 1699999999,                    # 过期时间（Unix时间戳）
    "iat": 1699993399                     # 签发时间（Unix时间戳）
}
```

### 3.2 Mock JWT服务实现
```python
@pytest.fixture
def mock_jwt_service(self):
    """Mock JWT服务实现"""
    class MockJWTService:
        def __init__(self):
            self.secret = "test-secret-key"
            self.algorithm = "HS256"
        
        def create_token(self, user_data: Dict[str, Any]) -> str:
            """创建JWT Token"""
            payload = {
                **user_data,
                "exp": datetime.utcnow() + timedelta(hours=1),
                "iat": datetime.utcnow()
            }
            return jwt.encode(payload, self.secret, algorithm=self.algorithm)
        
        def verify_token(self, token: str) -> Dict[str, Any]:
            """验证JWT Token"""
            try:
                payload = jwt.decode(token, self.secret, algorithms=[self.algorithm])
                return payload
            except jwt.ExpiredSignatureError:
                raise HTTPException(
                    status_code=status.HTTP_401_UNAUTHORIZED,
                    detail="Token has expired"
                )
            except jwt.InvalidTokenError:
                raise HTTPException(
                    status_code=status.HTTP_401_UNAUTHORIZED,
                    detail="Invalid token"
                )
        
        def refresh_token(self, token: str) -> str:
            """刷新JWT Token"""
            payload = self.verify_token(token)
            payload.pop("exp", None)
            payload.pop("iat", None)
            return self.create_token(payload)
    
    return MockJWTService()
```

### 3.3 用户服务Mock
```python
@pytest.fixture
def mock_user_service(self):
    """Mock用户服务"""
    class MockUserService:
        def __init__(self):
            self.users = {
                "testuser": {
                    "id": "user-001",
                    "username": "testuser",
                    "email": "test@example.com",
                    "password_hash": "hashed_password",
                    "is_admin": False,
                    "is_active": True,
                    "permissions": ["read", "write"],
                    "zones": ["zone1", "zone2"],
                    "created_at": datetime.utcnow()
                },
                "admin": {
                    "id": "admin-001",
                    "username": "admin",
                    "email": "admin@example.com",
                    "password_hash": "admin_hashed_password",
                    "is_admin": True,
                    "is_active": True,
                    "permissions": ["read", "write", "admin"],
                    "zones": [],  # 管理员访问所有区域
                    "created_at": datetime.utcnow()
                }
            }
        
        async def authenticate_user(self, username: str, password: str) -> Optional[Dict]:
            """用户名密码认证"""
            user = self.users.get(username)
            if not user:
                return None
            if password == "correct_password":
                return user
            return None
        
        async def get_user_by_id(self, user_id: str) -> Optional[Dict]:
            """通过ID获取用户"""
            for user in self.users.values():
                if user["id"] == user_id:
                    return user
            return None
```

### 3.4 授权依赖实现
```python
# get_current_active_user依赖
async def mock_get_current_active_user(current_user):
    if not current_user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Authentication required"
        )
    
    if not current_user.get("is_active", True):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Inactive user"
        )
    
    return current_user

# get_admin_user依赖
async def mock_get_admin_user(current_user):
    if not current_user.get("is_admin", False):
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Admin privileges required"
        )
    return current_user

# require_permission工厂函数
def require_permission(permission: str):
    async def check_permission(current_user):
        # 管理员拥有所有权限
        if current_user.get("is_admin", False):
            return current_user
        
        # 检查特定权限
        user_permissions = current_user.get("permissions", [])
        if permission not in user_permissions:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Permission '{permission}' required"
            )
        return current_user
    return check_permission
```

### 3.5 区域访问控制实现
```python
async def validate_zone_access(zone_id: str, current_user=None):
    """验证区域访问权限"""
    # 1. 检查区域是否存在
    zone = mock_domain_config.get_zone(zone_id)
    if not zone:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Zone '{zone_id}' not found"
        )
    
    # 2. 检查区域是否启用
    if not zone["enabled"]:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail=f"Zone '{zone_id}' is disabled"
        )
    
    # 3. 检查用户权限
    if current_user:
        # 管理员访问所有区域
        if current_user.get("is_admin", False):
            return zone_id
        
        # 检查用户区域权限
        user_zones = current_user.get("zones", [])
        if user_zones and zone_id not in user_zones:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access denied to zone '{zone_id}'"
            )
    
    return zone_id
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖关系图
```
test_authentication.py
├── JWT库
│   └── PyJWT (jwt.encode/decode)
├── FastAPI安全
│   ├── fastapi.security.HTTPBearer
│   ├── fastapi.security.HTTPAuthorizationCredentials
│   └── fastapi.HTTPException
├── 被测试的依赖函数
│   └── src.api.dependencies
│       ├── get_current_user
│       ├── get_current_active_user
│       ├── get_admin_user
│       ├── require_permission
│       ├── validate_zone_access
│       └── validate_router_access
└── Mock对象
    ├── MockJWTService
    ├── MockUserService
    └── MockDomainConfig
```

### 4.2 关键文件路径
| 文件 | 路径 | 用途 |
|------|------|------|
| 测试文件 | `v1/tests/integration/test_authentication.py` | 认证测试套件 |
| 依赖注入 | `v1/src/api/dependencies.py` | 认证依赖函数 |
| 域配置 | `v1/src/config/domains.py` | 区域/路由器配置 |
| 设置 | `v1/src/config/settings.py` | JWT密钥配置 |

### 4.3 实际依赖实现 (`v1/src/api/dependencies.py`)
```python
# Security scheme for JWT authentication
security = HTTPBearer(auto_error=False)

async def get_current_user(
    request: Request,
    credentials: Optional[HTTPAuthorizationCredentials] = Depends(security)
) -> Optional[Dict[str, Any]]:
    """获取当前认证用户"""
    settings = get_settings()
    
    # 认证禁用则跳过
    if not settings.enable_authentication:
        return None
    
    # 检查中间件设置的用户
    if hasattr(request.state, 'user') and request.state.user:
        return request.state.user
    
    # 无凭证
    if not credentials:
        return None
    
    # 开发模式JWT未配置
    if settings.is_development:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="JWT authentication is not configured..."
        )
    
    # 生产环境需要配置JWT
    raise HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="JWT authentication is not configured..."
    )

async def require_auth(
    current_user: Dict[str, Any] = Depends(get_current_active_user)
) -> Dict[str, Any]:
    """要求认证"""
    return current_user
```

---

## 5. 依赖与外部交互

### 5.1 Python依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| PyJWT | JWT编码/解码 | ^2.8.0 |
| pytest | 测试框架 | ^7.0 |
| pytest-asyncio | 异步测试 | ^0.21 |
| fastapi | HTTP异常/安全 | ^0.100 |

### 5.2 JWT算法
```python
# 当前使用HS256（HMAC-SHA256）
# Header: {"alg": "HS256", "typ": "JWT"}
# Payload: 用户数据 + exp + iat
# Signature: HMACSHA256(base64(header) + "." + base64(payload), secret)
```

### 5.3 HTTP状态码映射
| 场景 | 状态码 | 错误详情 |
|------|--------|----------|
| Token过期 | 401 | "Token has expired" |
| Token无效 | 401 | "Invalid token" |
| 未提供Token | 401 | "Authentication required" |
| 用户未激活 | 403 | "Inactive user" |
| 非管理员 | 403 | "Admin privileges required" |
| 无权限 | 403 | "Permission 'xxx' required" |
| 区域不存在 | 404 | "Zone 'xxx' not found" |
| 区域禁用 | 403 | "Zone 'xxx' is disabled" |
| 区域无权限 | 403 | "Access denied to zone 'xxx'" |

---

## 6. 风险、边界与改进建议

### 6.1 当前实现限制

#### 6.1.1 JWT实现限制
| 限制 | 说明 | 风险 |
|------|------|------|
| Mock实现 | 测试使用Mock而非真实JWT | 生产环境可能不兼容 |
| 硬编码密钥 | 测试使用"test-secret-key" | 安全风险 |
| 无Token黑名单 | 无法撤销已签发Token | 用户登出后Token仍有效 |
| 单算法支持 | 仅HS256 | 无法使用RS256等非对称算法 |

#### 6.1.2 权限系统限制
| 限制 | 说明 | 风险 |
|------|------|------|
| 简单RBAC | 仅角色和权限列表 | 无法实现复杂策略 |
| 无资源属性 | 权限不关联资源属性 | 无法实现细粒度控制 |
| 硬编码逻辑 | 权限检查逻辑分散 | 难以维护和审计 |

### 6.2 边界条件

#### 6.2.1 Token边界
```python
# 过期时间边界
expired_user_payload = {
    "exp": datetime.utcnow() - timedelta(hours=1),  # 已过期
    "iat": datetime.utcnow() - timedelta(hours=2)
}

# 刷新边界（确保时间差异）
time.sleep(0.1)  # 确保iat不同
```

#### 6.2.2 权限边界
```python
# 管理员绕过检查
admin_user = {"is_admin": True, "permissions": ["read"]}
# 即使permissions不包含"admin"，也能通过admin检查

# 空权限列表
user_no_permissions = {"is_admin": False, "permissions": []}
# 只能访问公开资源
```

### 6.3 改进建议

#### 6.3.1 JWT实现改进
```python
# 建议：使用python-jose替代PyJWT
from jose import jwt, JWTError, ExpiredSignatureError

class JWTService:
    def __init__(self, secret: str, algorithm: str = "HS256"):
        self.secret = secret
        self.algorithm = algorithm
    
    def create_token(self, user: User, expires_delta: timedelta = None) -> str:
        """创建Token，支持自定义过期时间"""
        to_encode = {
            "sub": user.id,
            "username": user.username,
            "permissions": user.permissions,
            "exp": datetime.utcnow() + (expires_delta or timedelta(hours=24)),
            "iat": datetime.utcnow(),
            "jti": str(uuid.uuid4())  # JWT ID用于撤销
        }
        return jwt.encode(to_encode, self.secret, algorithm=self.algorithm)
    
    def revoke_token(self, jti: str):
        """撤销Token（需要Redis存储）"""
        redis.setex(f"revoked_token:{jti}", 86400, "1")
    
    def verify_token(self, token: str) -> Dict:
        """验证Token，检查撤销列表"""
        payload = jwt.decode(token, self.secret, algorithms=[self.algorithm])
        jti = payload.get("jti")
        if jti and redis.exists(f"revoked_token:{jti}"):
            raise HTTPException(401, "Token has been revoked")
        return payload
```

#### 6.3.2 权限系统改进
```python
# 建议：实现ABAC（基于属性的访问控制）
from functools import wraps

def require_access(resource_type: str, action: str):
    """资源访问控制装饰器"""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, current_user: Dict = Depends(get_current_user), **kwargs):
            # 构建访问请求
            request = AccessRequest(
                subject=current_user,
                resource_type=resource_type,
                action=action,
                resource_id=kwargs.get(f"{resource_type}_id")
            )
            
            # 策略引擎决策
            if not policy_engine.evaluate(request):
                raise HTTPException(403, "Access denied")
            
            return await func(*args, **kwargs)
        return wrapper
    return decorator

# 使用示例
@router.get("/zones/{zone_id}")
@require_access("zone", "read")
async def get_zone(zone_id: str, current_user: Dict = Depends(get_current_user)):
    pass
```

#### 6.3.3 OAuth2集成建议
```python
# 建议：支持OAuth2/OIDC
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/token")

async def get_current_user_oauth(token: str = Depends(oauth2_scheme)):
    """OAuth2 Token验证"""
    # 支持多种Provider
    providers = {
        "auth0": Auth0Validator(),
        "keycloak": KeycloakValidator(),
        "internal": InternalJWTValidator()
    }
    
    # 根据Token issuer选择验证器
    unverified = jwt.decode(token, options={"verify_signature": False})
    issuer = unverified.get("iss")
    
    validator = providers.get(issuer)
    if not validator:
        raise HTTPException(401, "Unknown token issuer")
    
    return await validator.validate(token)
```

#### 6.3.4 测试增强
```python
# 建议：添加安全测试
class TestAuthenticationSecurity:
    """认证安全测试"""
    
    def test_token_tampering_detection(self, mock_jwt_service):
        """测试Token篡改检测"""
        token = mock_jwt_service.create_token({"sub": "user-001"})
        # 篡改Token
        parts = token.split('.')
        tampered = parts[0] + '.' + parts[1] + '.tampered'
        
        with pytest.raises(HTTPException) as exc:
            mock_jwt_service.verify_token(tampered)
        assert exc.value.status_code == 401
    
    def test_timing_attack_resistance(self, mock_jwt_service):
        """测试时序攻击防护"""
        import time
        
        # 测量无效Token和过期Token的处理时间
        times = []
        for _ in range(100):
            start = time.time()
            try:
                mock_jwt_service.verify_token("invalid.token.here")
            except:
                pass
            times.append(time.time() - start)
        
        # 验证时间差异在合理范围内
        assert max(times) - min(times) < 0.01  # 10ms
    
    def test_brute_force_protection(self, mock_user_service):
        """测试暴力破解防护"""
        # 连续失败登录
        for _ in range(5):
            result = await mock_user_service.authenticate_user(
                "testuser", "wrong_password"
            )
            assert result is None
        
        # 第6次应被锁定
        with pytest.raises(HTTPException) as exc:
            await mock_user_service.authenticate_user("testuser", "correct_password")
        assert exc.value.status_code == 429  # Too Many Requests
```

### 6.4 生产环境建议
```python
# JWT密钥管理
JWT_SECRET_KEY = os.getenv("JWT_SECRET_KEY")  # 从环境变量读取
if not JWT_SECRET_KEY:
    raise ValueError("JWT_SECRET_KEY must be set")

# 使用密钥轮换
JWT_SECRET_KEYS = os.getenv("JWT_SECRET_KEYS", "").split(",")  # 支持多个密钥

# Token过期策略
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7

# 安全头部
SECURITY_HEADERS = {
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
}
```
